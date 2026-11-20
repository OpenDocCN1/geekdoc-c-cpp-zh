+   5. Correct Answer: C
+   A. Incorrect: Executing the sp_updatestats with the @resample parameter set to 20 will update the statistics of all tables and indexes at the default sampling rate.
+   B. Incorrect: Executing the UPDATE STATISTICS command on the table specifying the WITH SAMPLE 20 PERCENT option will not fix the out-of-data statistics.
+   C. Correct: Executing the UPDATE STATISTICS command on the table specifying the WITH FULLSCAN option will completely recalculate all statistics.
+   D. Incorrect: Executing the UPDATE STATISTICS command on the table specifying the WITH NORECOMPUTE option will turn off automatic statistics updating and will not solve the problem.

# Lesson 2

+   1. Correct Answer: B
+   A. Incorrect: The default transaction isolation level is not serializable.
+   B. Correct: The default transaction isolation level is read committed.
+   C. Incorrect: The default transaction isolation level is not repeatable read.
+   D. Incorrect: The default transaction isolation level is not snapshot.

+   2. Correct Answer: D
+   A. Incorrect: sys.dm_tran_session_transactions displays the current executing transactions by session.
+   B. Incorrect: sys.dm_tran_locks displays all locks currently held by transactions.
+   C. Incorrect: sys.dm_os_waiting_tasks displays the tasks that are waiting and the time that session has been waiting.
+   D. Correct: sys.dm_os_wait_stats displays the cumulative wait times for each SQL Server wait type.

+   3. Correct Answers: A, B, C, and D
+   A. Correct: The blocking_session_id column of sys.dm_os_waiting_tasks enables you to determine where blocking is occurring.
+   B. Correct: The blocking_session_id column of sys.dm_exec_requests enables you to determine where blocking is occurring.
+   C. Correct: The Processes Pane of Activity Monitor enables you to determine where blocking is occurring.
+   D. Correct: The blocked_process column of the system_health Extended Events Session enables you to determine where blocking is occurring.