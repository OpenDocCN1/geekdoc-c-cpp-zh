# Identifying Blocking

When one transaction is holding locks on a resource, other transactions that are waiting for that resource must queue up until the first transaction releases its locks. If the locks are being held for long periods, you see what is known as a *blocking chain*. Being able to determine that blocking is occurring and identify the transaction at the head of the blocking chain is an important skill. You can examine the request_status column of the sys.dm_tran_locks DMV for a value of Wait. Alternatively, if the blocking_session_id column of sys.dm_waiting_tasks or sys.dm_exec_requests has a value greater than zero, this indicates blocking and also indicates which session is blocking.

In addition to blocking caused by locks, compiling or recompiling query execution plans can cause blocking. You can identify this type of blocking by examining the wait_resource column of sys.dm_exec_requests DMV for a value of 'COMPILE' or by examining the resource_subtype column of the sys.dm_tran_locks DMV for a value of 'COMPILE'. If you are running a SQL Server Trace, you see SP:Recompile Events.

# Avoiding Blocking

Be aware that design patterns can lead to blocking. Techniques that can help avoid blocking include:

+   - Keeping the transaction scope as short as possible and in the same batch.
+   - Not allowing user interaction during transactions. Don't display data to a user and wait for the user to perform an action before completing your transaction; the user might have just left for lunch!
+   - Practicing proper indexing to help limit locks acquired and reduce the chance of blocking.
+   - Elevating the transaction isolation level above the default only for a good reason.
+   - Examining the T-SQL code to see whether developers have added locking hints, index hints, or join hints.

# Using AlwaysOn Replicas to Improve Concurrency

In many cases, queries that are used to support reporting can reduce concurrency in online transaction processing (OLTP) systems. Reporting must often read large amounts of data and perform aggregate operations on the results. When this happens in an OLTP system, the users trying to INSERT, UPDATE, or DELETE data are often blocked, waiting for the reporting process to complete. In SQL Server 2012, the capability now exists to offload this reporting load to a read-only replica. This is accomplished by adding a new clause to the connection string for the reporting application, indicating that it's ApplicationIntent=ReadOnly. AlwaysOn Availability Groups replicas are discussed fully in Chapter 8, “Clustering and AlwaysOn.”