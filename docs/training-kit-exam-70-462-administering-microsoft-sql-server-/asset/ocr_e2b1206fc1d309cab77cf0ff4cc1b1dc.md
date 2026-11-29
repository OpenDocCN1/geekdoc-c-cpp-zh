# Executing the KILL Process

There are times when, despite your proactive monitoring, performance tuning, and bottleneck analysis, you have a session that is not responsive or is the head blocker in a long blocker chain. To restore your database to a functional state, you must end the execution of that session. You can end the session by performing the following steps:

+   1. Open Activity Monitor.

+   2. Locate the row for the session you need to stop, right-click that row, and select Kill Process from the Context menu, as shown in Figure 10-14.

![](bbox=[0.21, 0.24, 0.76, 0.39])

FIGURE 10-14 Activity Monitor - Kill Process

There are times when the server is not responsive enough to use the Activity Monitor to kill the process. In this case, you can use one of the following three KILL commands in T-SQL to end the session:

+   ■ KILL (session ID | UOW) [WITH STATUSONLY]
+   ■ KILL STATS JOB
+   ■ KILL QUERY NOTIFICATION

Executing the KILL User-Process as shown in Figure 10-14 requires the ALTER ANY CONNECTION permission. The KILL STATS JOB requires the VIEW SERVER STATE permission. An example of killing the process with the SPID of 57 is demonstrated in the following T-SQL code:

```
T-SQL
/* KILL { session ID | UOW } [ WITH STATUSONLY ] */
KILL 57;
-- Determine the progress status of the KILL operation
KILL 57 WITH STATUSONLY;
--This is the progress report.
spid 57: Transaction rollback in progress.
Estimated rollback completion: 70% Estimated time left: 20 seconds.
```

When SQL Server kills a process, it must lengthy remain transactionally consistent and might have to roll back its transaction. This can be a lengthy process, so adding the WITH STATUSONLY