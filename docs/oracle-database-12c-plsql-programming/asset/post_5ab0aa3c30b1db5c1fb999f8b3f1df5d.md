
Just to wrap up this example, let's look at what happens when we full scan the DISORGANIZED table:

```
select * from disorganized where x between 20000 and 30000
```

```
call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch      668      0.01       0.03          0       1858          0       10001
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total      670      0.01       0.03          0       1858          0       10001

.......

Rows (1st) Rows (avg) Rows (max)  Row Source Operation
---------- -------- ----------  --------------------------------------------------
    10001    10001    10001  TABLE ACCESS FULL DISORGANIZED (cr=1858 pr=0 pw=0....
```

Thus, in this particular case, the full scan is very appropriate due to the way the data is physically stored on disk. So why didn't the optimizer full scan in the first place for this query? Well, it would have if left to its own design, but in the first example query against DISORGANIZED I purposely hinted the query and told the optimizer to construct a plan that used the index. In the second case, I let the optimizer pick the best overall plan.

## The Clustering Factor

Next, let's look at some of the information Oracle will use. We are specifically going to look at the CLUSTERING_FACTOR column found in the USER_INDEXES view. The Oracle Database Reference manual tells us this column has the following meaning:

Indicates the amount of order of the rows in the table based on the values of the index:

- If the value is near the number of blocks, then the table is very well ordered. In this case, the index entries in a single leaf block tend to point to rows in the same data blocks.
- If the value is near the number of rows, then the table is very randomly ordered. In this case, it is unlikely that index entries in the same leaf block point to rows in the same data blocks.

We could also view the clustering factor as a number that represents the number of logical I/Os against the table that would be performed to read the entire table via the index. That is, the CLUSTERING_FACTOR is an indication of how ordered the table is with respect to the index itself, and when we look at these indexes we find the following:

```
EODA@ORA12CR1> select a.index_name,
   2       b.num_rows,
   3       b.blocks,
   4       a.clustering_factor
   5  from user_indexes a, user_tables b
   6  where index_name in ( 'COLOCATED_PK', 'DISORGANIZED_PK' )
   7  and   a.table_name = b.table_name
   8  /
```

| INDEX_NAME | NUM_ROWS | BLOCKS | CLUSTERING_FACTOR |
|------------|----------|--------|-------------------|
| COLOCATED_PK | 1000000 | 1252 | 1190 |
| DISORGANIZED_PK | 1000000 | 1219 | 99929 |

Note: I used an ASSM managed tablespace for this section's example, which explains why the clustering factor for the COLOCATED table is less than the number of blocks in the table. There are unformatted blocks in the upcoming COLOCATED table the HWM that do not contain data, as well as blocks used by ASSM itself to manage space, and we will not read these blocks ever in an index range scan. Chapter 10 explains HWM and ASSM in more detail.

So the database is saying, “If we were to read every row in COLOCATED via the index COLOCATED_PK from start to finish, we would perform 1,190 I/Os. However, if we did the same to DISORGANIZED, we would perform 99,929 I/Os against the table.” The reason for the large difference is that Oracle range scans through the index structure, if it discovers the next row in the index is on the same database block as the prior row, it does not perform another I/O to get the table block from the buffer cache. It already has a handle to one and just uses it. However, if the next row is not on the same block, then it will release that block and perform another I/O into the buffer cache to retrieve the next block to be processed. Hence the COLOCATED PK index, as we range scan through it, will discover that the next row is almost always on the same block as the prior row. The DISORGANIZED_PK index will discover the opposite is true. In fact, we can actually see this measurement is very accurate. If we hint the optimizer to use an index full scan to read the entire table and just count the number of non-null Y values, we can see exactly how many I/Os it will take to read the entire table via the index:

```
select count(*) from
(select /*+ INDEX(COLLOCATED COLOCATED_PK) */ * from colocated)
```

```
call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        2      0.03       0.03          0       1399          0           1
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        4      0.03       0.03          0       1399          0           1

...

Rows (1st) Rows (avg) Rows (max)  Row Source Operation
---------- ---------- ----------  ---------------------------------------------------
         1          1          1  SORT AGGREGATE (cr=1399 pr=0 pw=0 time=34740 us)
   100000      100000      100000   TABLE ACCESS BY INDEX ROWID BATCHED
COLLOCATED (cr=1399 pr=0 pw=0 time=90620 us cost=1400 size=76000000...
   100000      100000      100000   INDEX FULL SCAN COLOCATED_PK (cr=209 pr=0 pw=0 ...
********************************************************************************
```

```
select count(*) from
(select /*+ INDEX(DISORGANIZED DISORGANIZED_PK) */ * from disorganized)
```

```
call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        2      0.11       0.11          0     100138          0           1
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        4      0.11       0.11          0     100138          0           1

...

| Rows (1st) | Rows (avg) | Rows (max) | Row Source Operation |
| :--- | :--- | :--- | :--- |
| 1 | 1 | 1 | SORT AGGREGATE (cr=100138 pr=0 pw=0 time=111897 us) |
| 10000 | 10000 | 10000 | TABLE ACCESS BY INDEX ROWID BATCHED DISORGANIZED (cr=100138 pr=0 pw=0 time=203332 us cost=100158 size=760000 card=100000) |
| 100000 | 100000 | 100000 | INDEX FULL SCAN DISORGANIZED_PK (cr=209 pr=0 pw=0... |
```

In both cases, the index needed to perform 209 logical I/Os (cr=209 in the Row Source Operation lines). If you subtract 209 from the total consistent reads and measure just the number of I/Os against the table, then you'll find that they are identical to the clustering factor for each respective index. The COLOCATED_PK is a classic “the table is well ordered” example, whereas the DISORGANIZED_PK is a classic “the table is interesting to see how this affects the optimizer now.” If we attempt to retrieve 25,000 rows, Oracle will now choose a full table scan for both queries (retrieving 25 percent of the rows via an index is not the optimal plan, even for the very ordered table). However, if we drop down to 10 percent (bear in mind that 10 percent is not a threshold value—it is just a number less than 25 percent that caused an index range scan to happen in this case) of the table data:

```
EODA@ORA12CR1> select autotrace traceonly explain
EODA@ORA12CR1> select * from colocated where x between 20000 and 30000;
```

### Execution Plan

Plan hash value: 2792740192

| Id | Operation | Name | Rows | Bytes | Cost ... |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | SELECT STATEMENT | | 10002 | 791K | 142 ... |
| 1 | TABLE ACCESS BY INDEX ROWID BATCHED | COLOCATED | 10002 | 791K | 142 ... |
| * 2 | INDEX RANGE SCAN | COLOCATED_PK | 10002 | | 22 ... |

### Predicate Information (identified by operation id):

2 - access("X">=20000 AND "X"<=30000)

```
EODA@ORA12CR1> select * from disorganized where x between 20000 and 30000;
```

### Execution Plan

Plan hash value: 2727546897

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | SELECT STATEMENT | | 10002 | 791K | 333 | (1) | 00:00:01 |
| * 1 | TABLE ACCESS FULL | DISORGANIZED | 10002 | 791K | 333 | (1) | 00:00:01 |
