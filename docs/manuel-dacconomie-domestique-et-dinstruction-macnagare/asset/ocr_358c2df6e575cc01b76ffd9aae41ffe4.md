# Lesson 2: Working with SQL Server Profiler

When a performance issue with SQL Server is identified, the issue can often be improved through a process of tuning poor performing queries. However, with this continual improvement, you must be able to identify where you should focus the performance tuning efforts. SQL Server Profiler and Extended Events Profiler capture activity against SQL Server to assist in this process.

+   After this lesson, you will be able to:
+   - Capture activity by using SQL Server Profiler and Extended Events Profiler.
+   Estimated lesson time: 30 minutes

# Capturing Activity with SQL Server Profiler

SQL Server Profiler and Extended Events Profiler both provide the ability to trace the activity that is occurring in the SQL Server Database Engine. SQL Server Profiler can also trace SQL Server Analysis Services activity. The traces captured by the Profiler utilities can be used for diagnosing performance issues and for replaying workloads. SQL Server Profiler captures SQL Server events when they occur, as shown in Figure 9-3. Unlike Extended Events, when filtering is applied for SQL Server Profiler, the events are captured, examined for filtering, and then discarded based on the applied filters. This process uses additional overhead.

![](bbox=[0.13, 0.52, 0.68, 0.81])

FIGURE 9-3 SQL Server Profiler event selection