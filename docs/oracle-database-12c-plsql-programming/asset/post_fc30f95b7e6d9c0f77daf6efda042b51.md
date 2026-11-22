

```sql
EODA@ORA12CR1> alter table t_hashed add constraint
  2  t_hashed_pk primary key(object_id)
  3  /
Table altered.
```

```sql
EODA@ORA12CR1> begin
  2  dbms_stats.gather_table_stats( user, 'T_HASHED' );
  3  end;
  4  /
PL/SQL procedure successfully completed.
```

I created the hash cluster with a SIZE of 150 bytes. This is because I determined the average row size for a row in my table would be about 100 bytes, but could vary up and down based on the data with many rows coming in at around 150 bytes. I then created and populated a table in that cluster as a copy of ALL_OBJECTS. Next, I created the conventional clone of the table:

```sql
EODA@ORA12CR1> create table t_heap
  2  as
  3  select *
  4  from t_hashed
  5  /
Table created.
```

```sql
EODA@ORA12CR1> alter table t_heap add constraint
  2  t_heap_pk primary key(object_id)
  3  /
Table altered.
```

```sql
EODA@ORA12CR1> begin
  2  dbms_stats.gather_table_stats( user, 'T_HEAP' );
  3  end;
  4  /
PL/SQL procedure successfully completed.
```

Now, all I needed was some random data to pick rows from each of the tables with. To achieve that, I simply selected all of the OBJECT_IDs into an array and had them sorted randomly, to hit the table all over in a scattered fashion. I used a PL/SQL package to define and declare the array and a bit of PL/SQL code to prime the array, to fill it up:

```sql
EODA@ORA12CR1> create or replace package state_pkg
  2  as
  3  type array is table of t_hashed.object_id%type;
  4  g_data array;
  5  end;
  6  /
Package created.
```

```sql
EODA@ORA12CR1> begin
  2   select object_id bulk collect into state_pkg.g_data
  3   from t_hashed
  4   order by dbms_random.random;
  5  end;
  6  /
PL/SQL procedure successfully completed.
```

To see the work performed by each, I used the following block of code (if you replace occurrences of the word HEAP with HASHED, you have the other block of code you need to test against):

```sql
EODA@ORA12CR1> declare
  2    l_rec heap%rowtype;
  3    begin
  4    for i in 1 .. state_pkg.g_data.count
  5    loop
  6    select * into l_rec from t_heap
  7    where object_id = state_pkg.g_data(i);
  8    end loop;
  9    end;
 10  /
PL/SQL procedure successfully completed.
```

Next, I ran the preceding block of code three times (and the copy of that block of code where HEAP is replaced with HASHED as well). The first run was to warm up the system, to get any hard parses out of the way. The second time I ran the blocks of code, I used runstats to see the material differences between the two: running first the hashed implementation and then the heap. The third time I ran the blocks of code, I did so with SQL_TRACE enabled so I could see a TKPROF report. The runstats run reported the following:

```sql
EODA@ORA12CR1> exec runstats_pkg.rs_stop(10000);
```

- Run1 ran in 198 cpu hsecs
- Run2 ran in 206 cpu hsecs
- run 1 ran in 96.12% of the time

| Name | Run1 | Run2 | Diff |
|---|---|---|---|
| STAT...redo size | 21,896 | 23,716 | 1,820 |
| STAT...table scan rows gotten | 0 | 4,611 | 4,611 |
| LATCH.simulator hash latch | 4,326 | 9,114 | 4,788 |
| LATCH.cache buffers chains | 145,070 | 217,054 | 71,984 |
| STAT...Cached Commit SCN refer | 72,056 | 0 | -72,056 |
| STAT...consistent gets pin | 72,119 | 39 | -72,080 |
| STAT...consistent gets pin (fast) | 72,119 | 39 | -72,080 |
| STAT...no work - consistent re | 72,105 | 24 | -72,081 |
| STAT...cluster key scans | 72,105 | 1 | -72,104 |
| STAT...cluster key scan block | 72,105 | 1 | -72,104 |
| STAT...rows fetched via callba | 18 | 72,123 | 72,105 |
| STAT...table fetch by rowid | 18 | 72,123 | 72,105 |
| STAT...index fetch by key | 18 | 72,126 | 72,108 |
| STAT...buffer is not pinned co | 72,141 | 216,354 | 144,213 |
| STAT...session logical reads | 72,320 | 216,554 | 144,234 |
| STAT...consistent gets | 72,175 | 216,419 | 144,244 |
| STAT...consistent gets from ca | 72,175 | 216,419 | 144,244 |
| STAT...consistent gets examina | 56 | 216,380 | 216,324 |
| STAT...session pga memory | 262,144 | -65,536 | -327,680 |
| STAT...logical read bytes from | 592,445,440 | 1,774,010,368 | 1,181,564,928 |

| Run1 | Run2 | Diff | Pct |
|------|------|------|-----|
| 223,979 | 299,841 | 75,862 | 74.70% |

PL/SQL procedure successfully completed.

Now, these two simulations ran in about the same amount of time by the CPU clock. The material difference to note, however, is the large reduction in cache buffers chains latches. The first implementation (hashed) used significantly fewer, meaning the hashed implementation should scale better in a read-intensive environment, since it needs fewer resources that require some level of serialization. This was due entirely to the fact that the I/O needed by the hashed implementation was significantly reduced over the HEAP table—you can see the statistic consistent gets in that report bears this out. The TKPROF shows it even more clearly:

```sql
SELECT * FROM T_HASHED WHERE OBJECT_ID = :B1
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| Parse | 1 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| Execute | 72105 | 0.75 | 0.75 | 0 | 2 | 0 | 0 |
| Fetch | 72105 | 0.74 | 0.71 | 0 | 72105 | 0 | 72105 |
| total | 144211 | 1.50 | 1.47 | 0 | 72107 | 0 | 72105 |
| ... | | | | | | | |
| Rows (1st) | Rows (avg) | Rows (max) | Row Source Operation | | | | |
| 1 | 1 | 1 | TABLE ACCESS HASH T_HASHED (cr=1 pr=0 pw=0 time=19 us) | | | | |

```sql
SELECT * FROM T_HEAP WHERE OBJECT_ID = :B1
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| Parse | 1 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| Execute | 72105 | 0.81 | 0.81 | 0 | 0 | 0 | 0 |
| Fetch | 72105 | 0.75 | 0.74 | 0 | 216315 | 0 | 72105 |
| total | 144211 | 1.56 | 1.55 | 0 | 216315 | 0 | 72105 |
| ... | | | | | | | |
| Rows (1st) | Rows (avg) | Rows (max) | Row Source Operation | | | | |
| 1 | 1 | 1 | TABLE ACCESS BY INDEX ROWID T_HEAP (cr=3 pr=0 pw=0 ... | | | | |
| 1 | 1 | 1 | INDEX UNIQUE SCAN T_HEAP_PK (cr=2 pr=0 pw=0 time=14... | | | | |

The HASHED implementation simply converted the OBJECT_ID passed into the query into a FILE/BLOCK to be read and read it—no index. The HEAP, however, had to do two I/Os on the index for each row. The cr=2 in the TKPROF Row Source Operation line shows us exactly how many consistent reads were done against the index. Each time I looked up OBJECT_ID = :B1, Oracle had to get the root block of the index and then find the leaf block containing the location of that row. Then, I had to take the leaf block information, which included the ROWID of that row, and access that row in the table for a third I/O. The HEAP table did three times the I/O of the HASHED implementation.

The points of interest here are as follows:

- The hash cluster did significantly less I/O (query column). This is what we anticipated. The query simply took the random OBJECT_IDs, performed the hash on them, and went to the block. The hash cluster has to do at least one I/O to get the data. The conventional table with an index had to perform index scans followed by a table access by rowid to get the same answer. The indexed table has to do at least three I/Os in this case to get the data.
- The hash cluster query took the same amount of CPU for all intents and purposes, even though it went to the buffer cache one-third as many times. This, too, could be anticipated. The act of performing a hash is very CPU-intensive. The act of performing an index lookup is I/O-intensive. It was a tradeoff. However, as we scale up users, we would expect the hash cluster query to scale better, as it has to get in line to access the buffer cache less frequently.

This last point is the important one. When working with computers, it is all about resources and their utilization. If we are I/O bound and perform queries that do lots of keyed reads like I just did, a hash cluster may improve performance. If we are already CPU bound, a hash cluster may possibly decrease performance since it needs more CPU horsepower to hash. However, if the extra CPU we are burning is due to slowing on cache buffers chains latches, the hash cluster could significantly reduce the CPU needed. This is one of the major reasons why rules of thumb do not work on real-world systems: what works for you might not work for others in similar but different conditions.

There is a special case of a hash cluster called a single table hash cluster. This is an optimized version of the general hash cluster we’ve already looked at. It supports only one table in the cluster at a time (you have to DROP the existing table in a single table hash cluster before you can create another). Additionally, if there is a one-to-one mapping between hash keys and data rows, the access to the rows is somewhat faster as well. These hash clusters are designed for those occasions when you want to access a table by primary key and do not care to cluster other tables with it. If you need fast access to an employee record by EMPNO, a single table hash cluster might be called for. If I did the preceding test on a single table hash cluster as well and found the performance to be even better than just a hash cluster. You could even go a step further with this example and take advantage of the fact that Oracle will allow you to write your own specialized hash function (instead of using the default one provided by Oracle). You are limited to using only the columns available in the table, and you may use only the Oracle built-in functions (e.g., no PL/SQL code) when writing these hash functions. By taking advantage of the fact that OBJECT_ID is a number between 1 and 75,000 in the preceding example, I made my hash function simply be the OBJECT_ID column itself. In this fashion, I am guaranteed to never have a hash collision. Putting it all together, I’ll create a single table hash cluster with my own hash function via:

```sql
EODA@ORA12CR1> create cluster hash_cluster
  2  ( hash_key number(10) )
  3  hashkeys 75000
  4  size 150
  5  single table
  6  hash is HASH_KEY
  7  /
Cluster created.
```

I’ve simply added the key words SINGLE TABLE to make it a single table hash cluster. My HASH IS clause uses the HASH_KEY cluster key in this case. This is a SQL function, so I could have used trunc(mod(hash_key/324+278,555)/ abs(hash_key+1)) if I wanted (not that this is a good hash function—it just demonstrates that we can use a complex function there if we wish). I used a NUMBER(10) instead of just a number. Since the hash value must be an integer, it cannot have any fractional components. Then, I create the table in that cluster to build the hashed table:

```sql
EODA@ORA12CR1> create table t_hashed
  2  cluster hash_cluster(object_id)
  3  as
  4  select OWNER, OBJECT_NAME, SUBOBJECT_NAME,
  5       cast( OBJECT_ID as number(10) ) object_id,
```

