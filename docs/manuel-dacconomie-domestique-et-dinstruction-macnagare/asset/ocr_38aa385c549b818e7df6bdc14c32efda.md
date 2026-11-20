+   - When a task is runnable, it has the resources it needs and is waiting for a scheduler to execute it.

> > **NOTE IDENTIFYING CPU BOTTLENECKS WITH SIGNAL WAIT TIME**
> 
> SQL Server keeps track of how long a task has been waiting for a CPU; this wait time is known as *signal wait time*. It is the amount of time a task waits to be signaled that a CPU is available to perform its work. If you see high values for signal wait time, this might be an indication of a CPU bottleneck.

+   - A task that is in the *suspended* state is waiting for a resource such as I/O, locks, and so on.

You can monitor the states of the active tasks by viewing the output of the sys.dm_os_waiting_tasks DMV. Examine the wait_duration_ms column for high values. The wait_type column will tell you what the wait type is for that session. The following T-SQL script lists each session that is waiting, the wait type, the status, and whether another session is blocking this session:

```
```
T-SQL
SELECT wt.session_id,wt.wait_duration_ms,wait_type, blocking_session_id, status
FROM sys.dm_os_waiting_tasks AS wt
GO
JOIN sys.dm_exec_sessions AS s ON wt.session_id = s.session_id
GO
```
```

# # Using Reports for Performance Analysis

Performance analysis of SQL Server is a wide topic that is well outside the scope of this chapter; however, one common approach can be covered here. This approach is to gather reporting information about the performance of the database by using the standard and custom reporting capabilities in SSMS.

# ## Using Standard Reports

SQL Server 2012 has a standard set of reports that can be used effectively to gain insight into the usage patterns of the database server’s resources. These reports can identify high-cost queries, identify transactions by locking and blocking, chronicle database health, list schema and configuration changes that have occurred, and generate other performance reports. Note that these reports consume many of the DMVs described in this chapter and provide an easy-to-use graphical representation of that information.

Figure 10-13 shows the Reports menu, which provides quick access to 23 standard reports and links to custom reports. To access this menu, in Object Explorer, right-click the instance and select Reports.