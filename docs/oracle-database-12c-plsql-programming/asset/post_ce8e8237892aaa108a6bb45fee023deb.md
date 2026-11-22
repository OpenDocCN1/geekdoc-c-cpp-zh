
This sounds contradictory: we use parallel query to scale up, so how could it not be scalable? When applied to an OLTP system, the statement is quite accurate. Parallel query is not something that scales up as the number of concurrent users increases. Parallel query was designed to allow a single session to generate as much work as 100 concurrent sessions would. In our OLTP system, we really do not want a single user to generate the work of 100 users.

PDML is useful in a large data warehousing environment to facilitate bulk updates to massive amounts of data. The PDML operation is executed in much the same way as a distributed query would be executed by Oracle, with each parallel execution server acting like a process in a separate database instance. Each slice of the table is modified by a separate thread with its own independent transaction (and hence its own undo segment, hopefully). After they are all done, the equivalent of a fast two-phase commit is performed to commit the separate, independent transactions. Figure 14-2 depicts a parallel update using four parallel execution servers. Each of the parallel execution servers has its own independent transaction, in which either all are committed with the PDML coordinating session or none commits.

```
Update big_table set status='done';
```

![](img/2b8389b81912e22221587e2bf29b93f3_674_0.png)

Figure 14-2. Parallel update (PDML) depiction

We can actually observe the fact that there are separate independent transactions created for the parallel execution servers. We'll use two sessions again. In the session with SID=258, we explicitly enable parallel DML. PDML differs from parallel query in that regard; unless you explicitly ask for it, you will not get it:

```
EODA@ORA12CR1> alter session enable parallel dml;
Session altered.
```

You can verify that parallel DML has been enabled for your session via:

```
EODA@ORA12CR1> select pml_enabled from v$session where sid = sys_context('userenv','sid');
```

```
PDM
---
YES
```

The fact that the table is “parallel” is not sufficient, as it was for parallel query. The reasoning behind the need to explicitly enable PDML in your session is the fact that PDML has certain limitations associated with it, which I list after this example.

In the same session, we do a bulk UPDATE that, because the table is “parallel enabled,” will in fact be done in parallel:

```
EODA@ORA12CR1> update big_table set status = 'done';
```

In the other session, we’ll join V$SESSION to V$TRANSACTION to show the active sessions for our PDML operation, as well as their independent transaction information:

```
EODA@ORA12CR1> select a.sid, a.program, b.start_time, b.used_ublk,
2  b.xidusn || '|' || b.xidslot || '|' || b.xidsqn trans_id
3  from v$session a, v$transaction b
4  where a.taddr = b.addr
5  and a.sid in ( select sid
6              from v$px_session
7              where qcsid = 258)
8  order by sid
9  /
```

| SID | PROGRAM | START_TIME | USED_UBLK | TRANS_ID |
|---|---|---|---|---|
| 11 | oracle@hera07 (P00B) | 02/25/14 14:10:17 | 13985 | 26.32.15 |
| 12 | oracle@hera07 (P00D) | 02/25/14 14:10:17 | 1 | 70.16.6 |
| 21 | oracle@hera07 (P00F) | 02/25/14 14:10:17 | 13559 | 20.18.37 |
| 23 | oracle@hera07 (P007) | 02/25/14 14:10:17 | 1 | 12.3.62 |
| 26 | oracle@hera07 (P004) | 02/25/14 14:10:17 | 1 | 33.4.11 |
| 95 | oracle@hera07 (P005) | 02/25/14 14:10:17 | 1 | 48.15.10 |
| 97 | oracle@hera07 (P00C) | 02/25/14 14:10:17 | 12676 | 9.5.1730 |
| 103 | oracle@hera07 (P008) | 02/25/14 14:10:17 | 14434 | 44.32.10 |
| 105 | oracle@hera07 (P001) | 02/25/14 14:10:17 | 1 | 64.0.9 |
| 169 | oracle@hera07 (P002) | 02/25/14 14:10:17 | 1 | 34.19.11 |
| 176 | oracle@hera07 (P00D) | 02/25/14 14:10:17 | 14621 | 4.22.1739 |
| 177 | oracle@hera07 (P006) | 02/25/14 14:10:17 | 1 | 74.14.6 |
| 191 | oracle@hera07 (P009) | 02/25/14 14:10:17 | 13070 | 54.11.10 |
| 258 | sqlplus@hera07 (TMS V1->V3) | 02/25/14 14:10:17 | 1 | 59.8.12 |
| 261 | oracle@hera07 (P00A) | 02/25/14 14:10:17 | 13521 | 7.13.1748 |
| 263 | oracle@hera07 (P00E) | 02/25/14 14:10:17 | 12186 | 14.23.76 |
| 267 | oracle@hera07 (P003) | 02/25/14 14:10:17 | 1 | 28.23.19 |

17 rows selected.

As you can see, there is more happening here than when we simply queried the table in parallel. We have 17 processes working on this operation, not just 9 as before. This is because the plan that was developed includes a step to update the table and independent steps to update the index entries. Look at a BASIC plus PARALLEL-enabled explain plan output from DBMS_XPLAN:

```
EODA@ORA12CR1> explain plan for update big_table set status = 'done';
Explained.
EODA@ORA12CR1> select * from table(dbms_xplan.display(null,null,'BASIC +PARALLEL'));

```

We see the following:

| Id | Operation | Name | TQ | IN-OUT | PQ Distrib |
|---|---|---|---|---|---|
| 0 | UPDATE STATEMENT | | | | |
| 1 | PX COORDINATOR | | | | |
| 2 | PX SEND QC (RANDOM) | :TQ10001 | Q1,01 | P->S | QC (RAND) |
| 3 | INDEX MAINTENANCE | BIG_TABLE | Q1,01 | PCWP | |
| 4 | PX RECEIVE | | Q1,01 | PCWP | |
| 5 | PX SEND RANGE | :TQ10000 | Q1,00 | P->P | RANGE |
| 6 | UPDATE | BIG_TABLE | Q1,00 | PCWP | |
| 7 | PX BLOCK ITERATOR | | Q1,00 | PCWC | |
| 8 | TABLE ACCESS FULL | BIG_TABLE | Q1,00 | PCWP | |

As a result of the pseudo-distributed implementation of PDML, certain limitations are associated with it:

- Triggers are not supported during a PDML operation. This is a reasonable limitation in my opinion, since triggers tend to add a large amount of overhead to the update, and you are using PDML to go fast—the two features don’t go together.
- There are certain declarative RI constraints that are not supported during the PDML, since each slice of the table is modified as a separate transaction in the separate session. Self-referential integrity is not supported, for example. Consider the deadlocks and other locking issues that would occur if it were supported.
- You cannot access the table you’ve modified with PDML until you commit or roll back.
- Advanced replication is not supported with PDML (because the implementation of advanced replication is trigger-based).
- Deferred constraints (i.e., constraints that are in the deferred mode) are not supported.
- PDML may only be performed on tables that have bitmap indexes or LOB columns if the table is partitioned, and then the degree of parallelism would be capped at the number of partitions. You cannot parallelize an operation within partitions in this case, as each partition would get a single parallel execution server to operate on it. We should note that starting with Oracle 12c, you can run PDML on SecureFiles LOBs without partitioning.
- Distributed transactions are not supported when performing PDML.
- Clustered tables are not supported with PDML.

If you violate any of those restrictions, one of two things will happen: either the statement will be performed serially (no parallelism will be invoked) or an error will be raised. For example, if you already performed the PDML against table T and then attempted to query table T before ending your transaction, then you will receive the error ORA-12838: cannot read/modify an object after modifying it in parallel.

It is also worth noting in the prior example in this section, that had you *not* enabled parallel DML for the UPDATE statement, then the explain plan output would look quite different, for example:

| Id | Operation | Name | TQ | IN-OUT | PQ Distrib |
|---|---|---|---|---|---|
| 0 | UPDATE STATEMENT | | | | |
| 1 | UPDATE | BIG_TABLE | | | |
| 2 | PX COORDINATOR | | | | |
| 3 | PX SEND QC (RANDOM) | :TQ10000 | Q1,00 | P->S | QC (RAND) |
| 4 | PX BLOCK ITERATOR | | Q1,00 | PCWC | |
| 5 | TABLE ACCESS FULL | BIG_TABLE | Q1,00 | PCWP | |

To the untrained eye it may look like the UPDATE happened in parallel, but in fact it did not. What the prior output shows is that the UPDATE is serial and that the full scan (read) of the table was parallel. So there was parallel query involved, but not PDML.

## VERIFYING PARALLEL OPERATIONS

You can quickly verify the parallel operations that have occurred in a session by querying the data dictionary. For example, here's a parallel DML operation:

```
EODA@ORA12CR1> alter session enable parallel dml;
EODA@ORA12CR1> update big_table set status='GAIN';
```

Next verify the type and number of parallel activities via:

```
EODA@ORA12CR1> select name, value from v$statname a, v$mystat b
2 where a.statistic# = b.statistic# and name like '%parallel%';
```

Here is some sample output for this session:

| NAME | VALUE |
|---|---|
| DBWR parallel query checkpoint buffers written | 0 |
| queries parallelized | 0 |
| DML statements parallelized | 1 |
| DDL statements parallelized | 0 |
| DFO trees parallelized | 1 |

The prior output verifies that one parallel DML statement has executed in this session.

## Parallel DDL

I believe that parallel DDL is the real sweet spot of Oracle's parallel technology. As we've discussed, parallel execution is generally not appropriate for OLTP systems. In fact, for many data warehouses, parallel query is becoming less and less of an option. It used to be that a data warehouse was built for a very small, focused user community—sometimes comprised of just one or two analysts. However, over the last decade or so, I've watched them grow from small user
