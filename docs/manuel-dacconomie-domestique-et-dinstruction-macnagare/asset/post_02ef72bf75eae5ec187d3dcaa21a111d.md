
## Identifying Blocking

When one transaction is holding locks on a resource, other transactions that are waiting for that resource must queue up until the first transaction releases its locks. If the locks are being held for long periods, you see what is known as a *blocking chain*. Being able to determine that blocking is occurring and identify the transaction at the head of the blocking chain is an important skill. You can examine the request_status column of the sys.dm_tran_locks DMV for a value of Wait. Alternatively, if the blocking_session_id column of sys.dm_waiting_tasks or sys.dm_exec_requests has a value greater than zero, this indicates blocking and also indicates which session is blocking.

In addition to blocking caused by locks, compiling or recompiling query execution plans can cause blocking. You can identify this type of blocking by examining the wait_resource column of sys.dm_exec_requests DMV for a value of COMPILE or by examining the resource_subtype column of the sys.dm_tran_locks DMV for a value of COMPILE. If you are running a SQL Server Trace, you see SP:Recompile Events.

## Avoiding Blocking

Be aware that design patterns can lead to blocking. Techniques that can help avoid blocking include:

- Keeping the transaction scope as short as possible and in the same batch.
- Not allowing user interaction during transactions. Don't display data to a user and wait for the user to perform an action before completing your transaction; the user might have just left for lunch!
- Practicing proper indexing to help limit locks acquired and reduce the chance of blocking.
- Elevating the transaction isolation level above the default only for a good reason.
- Examining the T-SQL code to see whether developers have added locking hints, index hints, or join hints.

## Using AlwaysOn Replicas to Improve Concurrency

In many cases, queries that are used to support reporting can reduce concurrency in online transaction processing (OLTP) systems. Reporting must often read large amounts of data and perform aggregate operations on the results. When this happens in an OLTP system, the users trying to INSERT, UPDATE, or DELETE data are often blocked, waiting for the reporting process to complete. In SQL Server 2012, the capability now exists to offload this reporting load to a read-only replica. This is accomplished by adding a new clause to the connection string for the reporting application, indicating that it's ApplicationIntent=ReadOnly. AlwaysOn Availability Groups replicas are discussed fully in Chapter 8, “Clustering and AlwaysOn.”

### MORE INFO READABLE SECONDARY REPLICAS
You can learn more about readable secondary replicas at http://msdn.microsoft.com/en-us/library/ff878253.aspx.

### MORE INFO CONFIGURING READ-ONLY ACCESS ON AN AVAILABILITY REPLICA
You can learn more about read-only routing at http://msdn.microsoft.com/en-us/library/hh213002.aspx.

## Detecting and Correcting Deadlocks

A deadlock occurs when two or more tasks permanently block each other because each task has a lock on a resource that the other task(s) are trying to lock. Each user session might have one or more tasks running on its behalf, and each task might acquire or wait to acquire a variety of resources. The following types of resources can cause blocking that could result in a deadlock:

- Locks
- Worker threads
- Memory
- Parallel query execution-related resources
- Multiple active result sets (MARS) resources

The most common types of deadlocks are conversion, writer-writer, reader-writer, and cascading. Conversion deadlocks occur when two connections both own shared locks on a resource (which are compatible) and they both try to convert their locks to exclusive locks. Writer-writer deadlocks are caused by resource ordering, so ensuring that all code accesses resources in the same order will remove that specific type of deadlock. Reader-writer deadlocks are the most common. These occur when both connections hold exclusive locks on different resources, and each tries to request a shared lock on the other connection's resource.

One of the more difficult types of deadlocks is cascading deadlocks. These occur when there are more than two connections involved in the deadlock. Even after SQL Server chooses a deadlock victim, another deadlock still exists. SQL Server tries to choose deadlock victims until all the deadlocks in the chain have been resolved.

SQL Server has a thread dedicated solely to looking for deadlocks. By default, this thread executes every five seconds. If SQL Server encounters a deadlock, the deadlock monitor thread executes more frequently and, in systems with heavy deadlocking, it might execute as often as every 100 milliseconds. When no more deadlocks are detected, the default interval of five seconds is used.

Deadlocks raise a 1205 error. When a deadlock is encountered, one of the processes is selected by the deadlock monitor to be terminated and rolled back. The selected process is called the _deadlock victim_. The deadlock victim is usually the process that has generated the fewest transaction log records. You can override this default behavior by setting DEADLOCK_PRIORITY on the connection involved.

## Capturing Deadlock Information

When you are notified that deadlocks are occurring (either by users of the application or by the developers of the application), you can take several steps to capture diagnostic information to help in troubleshooting the deadlock condition. You can enable two trace flags.

- Trace flag 1204 exists for backward compatibility and writes deadlock information into the SQL Server Activity log in a text-based format.
- Trace flag 1222 is the newer version of the information capture; it is an XML-based output and is often easier to read.

If you need more detailed information about deadlocks that are occurring, you can configure a SQL trace to capture the Lock:Deadlock Chain, the Deadlock Graph Event, and the Lock:Deadlock Event. In SQL Server 2012, SQL Trace has been marked as deprecated; you now have a lower-overhead method of capturing deadlock information by using a feature known as Extended Events. One of the standard Extended Events sessions that is always running is the system_health session. This session has the xml_deadlock_report event that you can view in the Extended Events viewer in SSMS. To view this session information:

1. Open SSMS and, in Object Explorer, expand the Management node.
2. Expand the Extended Events node and the Sessions node.
3. Right-click the system_health session and select Properties to view the events captured by the session. An example of this dialog box can be seen in Figure 10-10.

![](img/59f8a99a90772f125fba7c8bc5614a94_476_0.png)

FIGURE 10-10 xml_deadlock_report in the default system_health extended events

## Using Activity Monitor

One of your daily duties is to monitor the health of your SQL Server. By using proactive monitoring, you can often correct issues before they become database outages. The Activity Monitor (see Figure 10-11) is a tool in SSMS that you use to perform this monitoring. To display the Activity Monitor, either select the instance in Object Explorer and then select the Activity Monitor from the toolbar or right-click the instance and select Activity Monitor from the Context menu.

> NOTE REQUIRED PERMISSION FOR ACTIVITY MONITOR
> Use of Activity Monitor requires VIEW SERVER STATE permission.

![](img/59f8a99a90772f125fba7c8bc5614a94_477_0.png)

FIGURE 10-11 Activity Monitor – Resource Waits categories

The Activity Monitor has four graphical views that show key metrics in real time for the following: %Processor Time, Waiting Tasks, Database I/O, and Batch Requests per second.

Below the graphical views are four expandable panes:

- Processes This pane shows all current sessions. Select a server process id (SPID) and right-click Details to view the last T-SQL command batch for an active connection, as shown in Figure 10-12.

![](img/59f8a99a90772f125fba7c8bc5614a94_477_1.png)

FIGURE 10-12 Details of the last T-SQL command batch
