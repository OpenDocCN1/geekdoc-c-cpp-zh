+   K
+   Keep pool, 155
+   L
+   LAG() analytic function, 101, 142
+   Large objects (LOB)
+     BasicFiles creation, 565
+     BFILEs, 513
+     FILENAME function, 578
+     DIRECTORY object creation, 577
+     INSERT statement, 578
+     usage, 577
+   CACHE clause, 576
+   CHUNK clause, 572-573
+   CLOB, 515
+   components, 566
+   data
+     DBMS_LOB package, 745
+     DIRECTORY object, 745
+     inline, 749
+     LoadClobFromFile, 748
+     object columns, 752
+     out of line, 750
+   define
+     out of line, 750
+   IN ROW clause
+     DBMS_MONITOR package, 569
+     INSERT statement, 572
+     LOBINDEX segment, 570
+     LOBSEGMENT, 568
+     monitor performance, 570
+     NOCACHE option, 568
+     TKPROF, 569
+   NCLB, 513
+   RETENTION clause
+     BasicFiles, 575
+     read consistency, 573
+     SecureFiles, 575
+   SecureFiles, 563
+   DBMS_METADATA, 564
+   STORE AS SECUREFILE clause, 564
+   STORAGE clause, 576
+   tablespace, 567
+   types, 562-567
+   Large pool, 149, 164
+   LARGE_POOL_SIZE parameter, 150
+   Latches, 225
+     with bind variables, 246
+     without bind variables, 244
+   definition, 240
+   performance/scalability, 249
+   SELECT FOR UPDATE NOWAIT, 240
+   spinning, 241
+   tuning setting up, 243

+   Latch Sleep Breakdown, 246
+   Leaf nodes/blocks, 442
+   Least Recently Used (LRU), 156
+   Lightweight Directory Access Protocol (LDAP), 68
+   List partitioning, 590, 599
+   LOBINDEX segment, 566, 570, 573, 577
+   LOBSEGMENT, 573-574, 577
+   Local index partition
+     definition, 621
+     vs. global index, 621
+     nonprefixed, 621-622
+     prefixed, 622
+   PRIMARY KEY constraint, 625
+   UNIQUE constraint, 625
+   Locally-managed tablespaces (LMT)
+     setting up, 676
+     types, 678-679
+   UNINDEXED vs. AUTOALLOCATE, 681
+   big_table.sql script, 679
+   direct path load, existing tables, 682-683
+   LMT_UNIFORM, 679
+   QCSID and QCSERIAL# identifiers, 680
+   SID and SERIAL# identifiers, 680
+   USER_SEGMENTS, 680
+   v$sql_session, 680
+   Local nonprefixed indexes, 622
+   Local prefixed indexes, 622
+   Locking
+     benchmark, 206
+     blocking
+       DBMS_LOCK package, 218-219
+       definition, 217
+       DML statements, 217
+       INSERT statement, 218-219
+       SELECT FOR UPDATE NOWAIT query, 220
+       SYS_GUID() function, 218
+     concurrency, 207
+     concurrency and consistency, 207
+     DDL locks (see Data Definition Language (DDL), locks)
+     deadlocks
+       B*Tree index, 224
+       CONS view, 223
+       foreign key, 222-223
+       primary key, 222
+       sample kill, 227
+       trace file, 220
+     DML locks (see Data Definition Language (DDL) locks)
+     Language (DML) locks
+       escalation, 224-225
+       internal (see Internal locks)
+       latches (see Latches)
+       lost update, 208
+       manual, 230
+       mutexes, 249