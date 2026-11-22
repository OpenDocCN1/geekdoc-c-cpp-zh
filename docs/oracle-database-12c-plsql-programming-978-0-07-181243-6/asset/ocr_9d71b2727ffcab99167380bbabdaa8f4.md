```
, waits    IN BOOLEAN DEFAULT TRUE
, binds    IN BOOLEAN DEFAULT FALSE
, plan_stat IN VARCHAR2 DEFAULT NULL);
```

> NOTE
> The PLAN_STAT parameter is only available from Oracle Database 11g forward.

The following shows a call to the SESSION_TRACE_ENABLE procedure in the DBMS_MONITOR package:

```
SQL> BEGIN
  2   FOR i IN (SELECT   s.sid
  3              , s.serial#
  4              FROM     v$session s
  5              WHERE    UPPER(s.program) LIKE '%SQLPLUS%') LOOP
  6   dbms_monitor.session_trace_enable( session_id => i.sid
  7                                    , serial_num => i.serial#
  8                                    , waits      => FALSE
  9                                    , binds      => TRUE );
 10  END LOOP;
 11 END;
```

You can also identify a specific SID and serial number. If you do so, you can enable tracing on only one other session.

# Convert Raw Trace Files to Readable Trace Files

You use the tkprof utility to convert a raw trace file from the user_dump_dest directory into a readable trace file. The general prototype for the utility is

```
tkprof trace_file output_file explain=connection waits=key sort=(keys)
```

The prototype contains a trace file, an example of which (orcl_ora_4856.trc) appeared in the preceding "Enabling Tracing in the Current Session" section. Raw trace files have a .trc file extension. The output file doesn't require a specific file extension, but the Oracle convention uses a .prf extension. The explain argument needs to be a user_name/password combination that applies to the schema where you captured the raw trace data. The waits= argument takes a yes or no string literal value. The sort= argument takes a parenthetical list of one to three sort keys delimited by commas, like (key1, key2, key3).

Each sort key has two parts. The first part sorts on parse, execute, or fetch operations, while the second part sorts on aspects of the statement, as qualified in Table A-8. The following sorts parse, fetch, and execute sorts by elapsed time:

```
tkprof orcl_ora_4856.trc output.prf explain=student/student waits=yes
sort=(prsela, fchela, exeela)
```