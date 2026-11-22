
```
EODA@ORA12CR1> exec dbms_stats.gather_table_stats( user, 'IOT_ADDRESSES' );
```

PL/SQL procedure successfully completed.

Now we are ready to see what measurable difference we could expect to see. Using AUTOTRACE, we'll get a feeling for the change:

```
EODA@ORA12CR1> set autotrace traceonly
EODA@ORA12CR1> select *
  2  from emp, heap_addresses
  3  where emp.empno = heap_addresses.empno
  4  and emp.empno = 42;
```

## Execution Plan

Plan hash value: 775524973

| Id | Operation | Name | Rows | Bytes | Cost (%CPU)| Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 4 | 292 | 8 (0)| 00:00:01 |
| 1 | NESTED LOOPS | | 4 | 292 | 8 (0)| 00:00:01 |
| 2 | TABLE ACCESS BY INDEX ROWID | EMP | 1 | 27 | 2 (0)| 00:00:01 |
| 3 | INDEX UNIQUE SCAN | EMP_PK | 1 | | 1 (0)| 00:00:01 |
| 4 | TABLE ACCESS BY INDEX ROWID BATCHED| HEAP_ADDRESSES | 4 | 184 | ... | 00:00:01 |
| 5 | INDEX RANGE SCAN | SYS_C0032863 | 4 | | 2 (0)| 00:00:01 |

### Predicate Information (identified by operation id):

- 3 - access("EMP"."EMPNO"=42)
- 5 - access("HEAP_ADDRESSES"."EMPNO"=42)

### Statistics

```
1 recursive calls
0 db block gets
11 consistent gets
0 physical reads
0 redo size
1361 bytes sent via SQL*Net to client
543 bytes received via SQL*Net from client
2 SQL*Net roundtrips to/from client
0 sorts (memory)
0 sorts (disk)
4 rows processed
```

That is a pretty common plan: go to the EMP table by primary key; get the row; then using that EMPNO, go to the address table; and using the index, pick up the child records. We did 11 I/Os to retrieve this data. Now run the same query, but use the IOT for the addresses:

```
EODA@ORA12CR1> select *
  2   from emp, iot_addresses
  3   where emp.empno = iot_addresses.empno
  4   and emp.empno = 42;
```

## Execution Plan

Plan hash value: 252066017

| Id | Operation | Name | Rows | Bytes | Cost (%CPU)| Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 4 | 292 | 4 (0)| 00:00:01 |
| 1 | NESTED LOOPS | | 4 | 292 | 4 (0)| 00:00:01 |
| 2 | TABLE ACCESS BY INDEX ROWID | EMP | 1 | 27 | 2 (0)| 00:00:01 |
| * 3 | INDEX UNIQUE SCAN | EMP_PK | 1 | | 1 (0)| 00:00:01 |
| * 4 | INDEX RANGE SCAN | SYS_IOT_TOP_182459 | 4 | 184 | 2 (0)| 00:00:01 |

### Predicate Information (identified by operation id):

```
3 - access("EMP"."EMPNO"=42)
4 - access("IOT_ADDRESSES"."EMPNO"=42)
```

### Statistics

```
1 recursive calls
0 db block gets
7 consistent gets
0 physical reads
0 redo size
1361 bytes sent via SQL*Net to client
543 bytes received via SQL*Net from client
2 SQL*Net roundtrips to/from client
0 sorts (memory)
0 sorts (disk)
4 rows processed
```

We did four fewer I/Os (the four should have been guessable); we skipped four TABLE ACCESS (BY INDEX ROWID BATCHED) steps. The more child records we have, the more I/Os we would anticipate skipping.

So, what is four I/Os? Well, in this case it was once per one-third of the I/O performed for the query, and if we execute this query repeatedly, it would add up. Each I/O and each consistent get requires an access to the buffer cache, and while it is true that reading data out of the buffer cache is faster than disk, it is also true that the buffer cache gets are not free and not truly cheap, each will require many matches of the buffer cache, and latches are serialization devices that will inhibit our ability to scale. We can measure both the I/O reduction as well as latching reduction by running a PL/SQL block such as this:

```
EODA@ORA12CR1> begin
  2   for x in ( select empno from emp )
  3   loop
  4     for y in ( select emp.ename, a.street, a.city, a.state, a.zip
from emp, heap_addresses a
where emp.empno = a.empno
and emp.empno = x.empno )
loop
null;
end loop;
end loop;
end;
/
```

PL/SQL procedure successfully completed.

Here, we are just emulating a busy period and running the query some 72,000 times, once for each EMPNO. If we run that for the HEAP_ADDRESSES and IOT_ADDRESSES tables, TKPROF shows us the following:

```
SELECT EMP.ENAME, A.STREET, A.CITY, A.STATE, A.ZIP
FROM EMP, HEAP_ADDRESSES A WHERE EMP.EMPNO = A.EMPNO AND EMP.EMPNO = :B1
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| Parse | 1 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| Execute | 72110 | 1.02 | 1.01 | 0 | 0 | 0 | 0 |
| Fetch | 72110 | 2.16 | 2.11 | 0 | 722532 | 0 | 288440 |
| total | 144221 | 3.18 | 3.12 | 0 | 722532 | 0 | 288440 |

| Rows (1st) | Rows (avg) | Rows (max) | Row Source Operation |
|---|---|---|---|
| 4 | 4 | 4 | NESTED LOOPS (cr=10 pr=0 pw=0 time=40 us cost=8 size=228 card=4) |
| 1 | 1 | 1 | TABLE ACCESS BY INDEX ROWID EMP (cr=3 pr=0 pw=0 time=1 us cost=1 size=2... |
| 1 | 1 | 1 | INDEX UNIQUE SCAN EMP_PK (cr=2 pr=0 pw=0 time=7 us cost=1 size=0... |
| 4 | 4 | 4 | TABLE ACCESS BY INDEX ROWID BATCHED HEAP_ADDRESSES (cr=7... |
| 4 | 4 | 4 | INDEX RANGE SCAN SYS_C0032863 (cr=3 pr=0 pw=0 time=10 us cost=2... |

```
SELECT EMP.ENAME, A.STREET, A.CITY, A.STATE, A.ZIP
FROM EMP, IOT_ADDRESSES A WHERE EMP.EMPNO = A.EMPNO AND EMP.EMPNO = :B1
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| Parse | 1 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| Execute | 72110 | 1.04 | 1.01 | 0 | 0 | 0 | 0 |
| Fetch | 72110 | 1.64 | 1.63 | 0 | 437360 | 0 | 288440 |
| total | 144221 | 2.69 | 2.64 | 0 | 437360 | 0 | 288440 |

| Rows (1st) | Rows (avg) | Rows (max) | Row Source Operation |
|---|---|---|---|
| 4 | 4 | 4 | NESTED LOOPS (cr=7 pr=0 pw=0 time=28 us cost=4 size=228 card=4) |
| 1 | 1 | 1 | TABLE ACCESS BY INDEX ROWID EMP (cr=3 pr=0 pw=0 time=11 us cost=2... |
| 1 | 1 | 1 | INDEX UNIQUE SCAN EMP_PK (cr=2 pr=0 pw=0 time=7 us cost=1 size=0... |
| 4 | 4 | 4 | INDEX RANGE SCAN SYS_IOT_TOP_82459 (cr=4 pr=0 pw=0 time=15 us... |

| Rows | Row Source Operation |
|---|---|
| 4 | NESTED LOOPS (cr=7 pr=3 pw=0 time=9 us cost=4 size=280 card=4) |
| 1 | TABLE ACCESS BY INDEX ROWID EMP (cr=3 pr=0 pw=0 time=0 us cost=2 size=30...) |
| 1 | INDEX UNIQUE SCAN EMP_PK (cr=2 pr=0 pw=0 time=0 us cost=1 ...) |
| 4 | INDEX RANGE SCAN SYS_IOT_TOP_93124 (cr=4 pr=3 pw=0 time=3 us cost=2 ...) |

Both queries fetched exactly the same number of rows, but the HEAP table performed considerably more logical I/O. As the degree of concurrency on the system goes up, we would likewise expect the CPU used by the HEAP table to go up more rapidly as well, while the query possibly waits for latches into the buffer cache. Using runstats (a utility of my own design; refer to the introductory section of this book “Setting Up Your Environment” for details), we can measure the difference in latching. On my system, I observed the following

| Name | Run1 | Run2 | Diff |
| :--- | :--- | :--- | :--- |
| STAT...Buffer is pinned count | 216,342 | 0 | -216,342 |
| STAT...consistent gets | 723,461 | 438,275 | -285,186 |
| STAT...consistent gets from ca | 723,461 | 438,275 | -285,186 |
| STAT...consistent gets pin (fa | 362,888 | 77,700 | -285,188 |
| STAT...consistent gets pin | 362,888 | 77,700 | -285,188 |
| STAT...no work - consistent re | 362,870 | 77,682 | -285,188 |
| STAT...session logical reads | 723,538 | 438,332 | -285,206 |
| STAT...table fetch by rowid | 360,570 | 72,114 | -288,456 |
| STAT...buffer is not pinned co | 649,026 | 288,456 | -360,570 |
| STAT...session pga memory | 393,216 | 0 | -393,216 |
| STAT...session pga memory max | 393,216 | 0 | -393,216 |
| LATCH.cache buffers chains | 1,091,314 | 518,788 | -572,526 |
| STAT...logical read bytes from | 5,927,223,296 | 3,590,815,744 | -2,336,407,552 |

| Run1 | Run2 | Diff | Pct |
| :--- | :--- | :--- | :--- |
| 1,235,153 | 620,581 | -614,572 | 199.03% |

where Run1 was the HEAP_ADDRESSES table and Run2 was the IOT_ADDRESSES table. As you can see, there was a dramatic and repeatable decrease in the latching taking place, mostly due to the cache buffers chains latch (the one that protects the buffer cache). The IOT in this case would provide the following benefits:

- Increased buffer cache efficiency, as any given query needs to have fewer blocks in the cache.
- Decreased buffer cache access, which increases scalability.
- Less overall work to retrieve our data, as it is faster.
- Less physical I/O per query possibly, as fewer distinct blocks are needed for any given query and a single physical I/O of the addresses most likely retrieves all of them (not just one of them, as the heap table implementation does).
