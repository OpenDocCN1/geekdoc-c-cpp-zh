Notice that we added values from v$mystat, v$statname, v$latch, and some pseudocolumns created via the built-in sys_context and systimestamp functions. Latches are important because they represent the locking of memory structures during query operations. You will never be able to completely eliminate latching, but it is vital that you reduce these values as much as possible; otherwise, your applications will not scale well.
The last table we add before creating the package is a log table to store any errors that our program may encounter:

![](bbox=[0.05, 0.245, 0.09, 0.265])

```
CREATE TABLE rts_log
(
   program        varchar2(65)
  ,error_message  clob
  ,update_ts      timestamp
);
```

The next step lets us create a package specification. The package includes a printt procedure for basic error logging, and a snap procedure for gathering point-in-time metrics. It also includes a procedure that runs our stored queries from the rts_query table.
The package specification is

![](bbox=[0.05, 0.445, 0.09, 0.465])

```
SQL> CREATE OR REPLACE PACKAGE sql_stats AS
2   -- ERROR HANDLING PROCEDURES
3
4  PROCEDURE printt
5  ( pi_program_name   IN VARCHAR2
6  , pi_log_level      IN VARCHAR2
7  , pi_status         IN NUMBER
8  , pi_error_message  IN VARCHAR2);
9
10 -- SNAP STATS BY SID
11
12 PROCEDURE snap
13 ( pi_sid   IN NUMBER
14 , pi_job   IN VARCHAR2
15 , pi_prt   IN VARCHAR2);
16
17 -- RUN_QUERIES procedure.
18
19 PROCEDURE run_queries;
20
21 END sql_stats;
22 /
```

I've opted to display the sql_stats package body in pieces to highlight how it works. The following is the package header and the first printt procedure:

![](bbox=[0.05, 0.855, 0.09, 0.875])

```
SQL> CREATE OR REPLACE PACKAGE BODY sql_stats AS
2   -- PRINTT
3
4  PROCEDURE print
```