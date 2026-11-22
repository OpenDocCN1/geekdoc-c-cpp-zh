
| PN | EMPNO | JOB | LOC |
|---|---|---|---|
| p2 | 7499 | SALESMAN | CHICAGO |
| | 7521 | SALESMAN | CHICAGO |
| | 7654 | SALESMAN | CHICAGO |
| | 7698 | MANAGER | CHICAGO |
| | 7844 | SALESMAN | CHICAGO |
| | 7900 | CLERK | CHICAGO |
| p3 | 7369 | CLERK | DALLAS |
| | 7566 | MANAGER | DALLAS |
| | 7788 | ANALYST | DALLAS |
| | 7876 | CLERK | DALLAS |
| | 7902 | ANALYST | DALLAS |
| p4 | 7782 | MANAGER | NEW YORK |
| | 7839 | PRESIDENT | NEW YORK |
| | 7934 | CLERK | NEW YORK |

14 rows selected.

This shows the distribution of data, by location, into the individual partitions. We can now review some query plans to see what we could expect performance-wise:

```
EODA@ORA12CR1> variable x varchar2(30);
EODA@ORA12CR1> begin
 2    dbms_stats.set_table_stats
 3       ( user, 'EMP', numrows=>100000, numblks => 10000 );
 4   end;
 5  /
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> explain plan for select empno, job, loc from emp where empno = :x;
Explained.
```

```
EODA@ORA12CR1> select * from table(dbms_xplan.display(null,null,'BASIC +PARTITION')));
```

| Id | Operation | Name | Pstart | Pstop |
|---|---|---|---|---|
| 0 | SELECT STATEMENT | | | |
| 1 | TABLE ACCESS BY GLOBAL INDEX ROWID | EMP | ROWID | ROWID |
| 2 | INDEX UNIQUE SCAN | EMP_PK | | |

The plan here shows an INDEX UNIQUE SCAN of the nonpartitioned index EMP, PK that was created in support of our primary key. Then there is a TABLE ACCESS BY GLOBAL INDEX ROWID, with a PSTART and PSTOP of ROWID/ROWID, meaning that when we get the ROWID from the index, it will tell us precisely which index partition to read to get this row. This index access will be as effective as on a nonpartitioned table and perform the same amount of I/O to do so. It is just a simple, single index unique scan followed by “get this row by rowid.” Now, let’s look at one of the other global indexes, the one on JOB:

```
EODA@ORA12CR1> explain plan for select empno, job, loc from emp where job = :x;
```

```
Explained.
```

```
EODA@ORA12CR1> select * from table(dbms_xplan.display);
```

| Id | Operation | Name | Pstart | Pstop |
|---|---|---|---|---|
| 0 | SELECT STATEMENT | | | |
| 1 | TABLE ACCESS BY GLOBAL INDEX ROWID BATCHED | EMP | ROWID | ROWID |
| 2 | INDEX RANGE SCAN | EMP_JOB_IDX | | |

Sure enough, we see a similar effect for the INDEX RANGE SCAN. Our indexes are used and can provide high-speed OLTP access to the underlying data. If they were partitioned, they would have to be prefixed and enforce index partition elimination; hence, they are scalable as well, meaning we can partition them and observe the same behavior. In a moment, we’ll look at what would happen if we used LOCAL indexes only:

Lastly, let’s look at the area of availability. The Oracle documentation claims that globally partitioned indexes make for less availability than locally partitioned indexes. I don’t fully agree with this blanket characterization. I believe that in an OLTP system they are as highly available as a locally partitioned index. Consider the following:

```
EODA@ORA12CR1> alter tablespace p1 offline;
Tablespace altered.
```

```
EODA@ORA12CR1> alter tablespace p2 offline;
Tablespace altered.
```

```
EODA@ORA12CR1> alter tablespace p3 offline;
Tablespace altered.
```

```
EODA@ORA12CR1> select empno, job, loc from emp where empno = 7782;
```

| EMPNO | JOB | LOC |
|-------|-----|-----|
| 7782 | MANAGER | NEW YORK |

Here, even though most of the underlying data is unavailable in the table, we can still gain access to any bit of data available via that index. As long as the EMPNO we want is in a tablespace that is available, and our GLOBAL index is available, our GLOBAL index works for us. On the other hand, if we had been using the highly available local index in the preceding case, we might have been prevented from accessing the data! This is a side effect of the fact that we partitioned on LOC but needed to query by EMPNO. We would have had to probe each local index partition and would have failed on the index partitions that were not available.

Other types of queries, however, will not (and cannot) function at this point in time:

```
EODA@ORA12CR1> select empno, job, loc from emp where job = 'CLERK';
select empno, job, loc from emp where job = 'CLERK'
*
```

```
ERROR at line 1:
ORA-00376: file 10 cannot be read at this time
ORA-01110: data file 10: '/u01/dbf1/ORA12CR1/datafile/o1_mf_p2_9hx10fqv_.dbf'
```

The CLERK data is in all of the partitions, and the fact that three of the tablespaces are offline does affect us. This is unavoidable unless we had partitioned on JOB, but then we would have had the same issues with queries that needed data by LOC. Anytime you need to access the data from many different keys, you will have this issue. Oracle will give you the data whenever it can.

Note, however, that if the query can be answered from the index, avoiding the TABLE ACCESS BY ROWID, the fact that the data is unavailable is not as meaningful:

```
EODA@ORA12CR1> select count(*) from emp where job = 'CLERK';
```

| COUNT(*) |
|----------|
| 4 |

Since Oracle didn't need the table in this case, the fact that most of the partitions were offline doesn't affect this query (assuming the index isn't in one of the offline tablespaces of course). As this type of optimization (i.e., answer the query using just the index) is common in an OLTP system, there will be many applications that are not affected by the data that is offline. All we need to do now is make the offline data available as fast as possible (restore it and recover it).

## Partial Indexes

Starting with Oracle 12c, you can create either local or global indexes on a subset of partitions in a table. You may want to do this if you've pre-created partitions and don't yet have data for range partitions that map to future dates—the idea being that you'll build the index after the partitions have been loaded (at some future date).

You set up the use of a partial index by first specifying INDEXING ON/OFF for each partition in the table. In this next example, PART_1 has indexing turned on and PART_2 has indexing turned off:

```
EODA@ORA12CR1> CREATE TABLE p_table (a int)
2 PARTITION BY RANGE (a)
3 (PARTITION part_1 VALUES LESS THAN(1000) INDEXING ON,
4 PARTITION part_2 VALUES LESS THAN(2000) INDEXING OFF);
```

```
Table created.
```

Next, a partial local index is created:

```
EODA@ORA12CR1> create index p1 on p_table(a) local indexing partial;
```

```
Index created.
```

In this scenario, the INDEXING PARTIAL clause instructs Oracle to only build and make usable local index partitions that point to partitions in the table that were defined with INDEXING ON. In this case, one usable local index partition will be created with index entries pointing to data in the PART_1 table partition:

```
EODA@ORA12CR1> select a.index_name, a.partition_name, a.status
  2  from user_ind_partitions a, user_indexes b
  3  where b.table_name = 'P_TABLE'
  4  and a.index_name = b.index_name;
```

| INDEX_NAME | PARTITION_NAME | STATUS |
| :--- | :--- | :--- |
| PI1 | PART_2 | UNUSABLE |
| PI1 | PART_1 | USABLE |

Next we'll insert some test data, generate statistics, set autotrace on, and run a query that should locate data in the PART_1 partition:

```
EODA@ORA12CR1> insert into p_table select rownum from dual connect by level < 2000;
1999 rows created.

EODA@ORA12CR1> exec dbms_stats.gather_table_stats(user,'P_TABLE');
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> explain plan for select * from p_table where a = 20;
Explained.
EODA@ORA12CR1> select * from table(dbms_xplan.display(null,null,'BASIC +PARTITION'));

```

| Id | Operation | Name | Pstart | Pstop |
| :--- | :--- | :--- | :--- | :--- |
| 0 | SELECT STATEMENT | | | |
| 1 | PARTITION RANGE SINGLE | | 1 | 1 |
| 2 | INDEX RANGE SCAN | PI1 | 1 | 1 |

As expected, the optimizer was able to generate an execution plan utilizing the index. Next, a query is issued that selects data from the partition defined with INDEXING OFF:

```
EODA@ORA12CR1> explain plan for select * from p_table where a = 1500;
Explained.
EODA@ORA12CR1> select * from table(dbms_xplan.display(null,null,'BASIC +PARTITION'));

```

| Id | Operation | Name | Pstart | Pstop |
| :--- | :--- | :--- | :--- | :--- |
| 0 | SELECT STATEMENT | | | |
| 1 | PARTITION RANGE SINGLE | | 2 | 2 |
| 2 | TABLE ACCESS FULL | P_TABLE | 2 | 2 |
