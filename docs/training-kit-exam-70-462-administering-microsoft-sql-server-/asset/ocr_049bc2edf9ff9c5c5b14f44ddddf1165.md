The data that is logged into the msdb database is kept with the same retention period setting as the data collection sets to which it relates. The information that is returned can be viewed through the log file viewer or by querying the following objects:

+   - fn_syscollector_get_execution_details()
+   - fn_syscollector_get_execution_stats()
+   - syscollector_execution_log
+   - syscollector_execution_log_full
+   - syscollector_execution_stats

Three levels of logging are available and can be set by calling the sp_syscollector_update _collection_set system stored procedure. The lowest level of logging records the starts and stops of collector activity. The next level of logging adds execution statistics and progress reports. The highest level of logging adds detailed SSIS packages logging.

# Analyzing Collected Performance Data

After performance data has been collected from a number of server instances and has been consolidated into a management data warehouse, the data can be analyzed. You can write your own customized report by using SQL Server Reporting Services or the prebuilt reports.

The data collector provides a number of cross-linked reports on historical data. Its reports, shown in Table 9-6, are available from SQL Server Management Studio.

# TABLE 9-6 Data Collector Reports

| Report | Description |
|---|---|
| Server Activity History | CPU, memory, disk, and network I/O SQL Server waits and SQL Server activity |
| Disk Usage Summary | Trends and details of disk and file usage |
| Query Statistics History | Most expensive queries ranked by CPU, duration, reads, and writes |

The SQL Server data collector reports are accessed by using SQL Server Management Studio by right-clicking the management data warehouse database or, alternatively, by right-clicking Data Collector in the Management node and selecting Reports, as illustrated in Figure 9-13.

![](bbox=[0.133, 0.742, 0.667, 0.862])

# FIGURE 9-13 Opening the SQL Server data collector reports