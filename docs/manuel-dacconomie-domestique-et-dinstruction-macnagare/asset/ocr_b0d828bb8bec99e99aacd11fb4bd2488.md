# ## Server Activity Report

The Server Activity Report is based on the Server Activity System Data Collection Set and is made up of the DMV snapshot and performance counter collector types. The collector runs every 60 seconds, and the data is uploaded every 15 minutes and retained for 14 days by default.

The Server Activity System Data Collection Set gathers information from a number of SQL Server–related statistics such as waits, locks, latches, and memory statistics from DMVs. In addition, the collection set gathers Windows Server and SQL Server performance counters to retrieve information such as CPU and memory usage from the system and from the processes that are running on the system.

# ## Disk Usage Report

The Disk Usage Report is based on the Disk Usage System Data Collection Set. By default, the collection set gathers disk usage data every six hours and keeps the data for two years.

By default, the Disk Usage System Data Collection Set retains data for longer than other system data collection sets. The amount of data collected by the Disk Usage System Data Collection Set is minimal, and the longer retention enables tracking file space usage over time for capacity planning purposes.

# ## Query Statistics Report

The Query Statistics Report is based on the Query Statics System Data Collection Set. This collection set runs every 10 seconds, and the data is uploaded every 15 minutes and retained for two weeks by default. This collection set is the most intensive. To avoid the constant overhead of uploading the data collected by this collection set, the data is cached on the local file system and uploaded by SSIS every 15 minutes.

SQL Server determines the most expensive queries to display in the Query Statistics Report based on the following factors:

+   - Elapsed time
+   - Worker time
+   - Logical reads
+   - Logical writes
+   - Physical reads
+   - Execution count