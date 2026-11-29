# EXERCISE 2 Import a .trc File

In this exercise, you import a trace file into a table for further analysis. To complete this exercise, perform the following steps:

+   1. Open a query window and execute the following command:

```
SELECT * INTO #baseline
FROM fn_trace_gettable('c:\temp\70462.trc', default);
GO
```

+   2. Execute the following query and inspect the results:

```
SELECT * FROM #baseline
ORDER BY Duration DESC
```

# Lesson Summary

+   - Profiler is the utility that enables you to interact graphically with the SQL Trace application programming interface (API).
+   - SQL Trace exposes events that can be captured to audit actions, monitor an instance, examine baseline queries, and troubleshoot performance issues.
+   - You can specify the columns of data you want to capture for a given event.
+   - Trace output can be limited by applying filters.
+   - Use SQL Trace for large and long-running traces.
+   - Use SQL Server Profiler to define traces and then script them for SQL Trace.

# Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

+   1. You are troubleshooting a performance issue with a SQL Server instance. Query performance declines every Monday morning from 9 A.M. to 10 A.M. Which tools can you use to diagnose the cause of the performance problems? (Choose all that apply.)

+   A. Extended Events Profiler
+   B. Database Engine Tuning Advisor
+   C. Resource Governor
+   D. SQL Server Profiler

+   2. Which trace event would you use to determine when a T-SQL statement has completed?

+   A. SQL:StmtCompleted
+   B. SQL:StmtStarting