
The data that is logged into the msdb database is kept with the same retention period setting as the data collection sets to which it relates. The information that is returned can be viewed through the log file viewer or by querying the following objects:

- fn_syscollector_get_execution_details()
- fn_syscollector_get_execution_stats()
- syscollector_execution_log
- syscollector_execution_log_full
- syscollector_execution_stats

Three levels of logging are available and can be set by calling the sp_syscollector_update_collection_set system stored procedure. The lowest level of logging records the starts and stops of collector activity. The next level of logging adds execution statistics and progress reports. The highest level of logging adds detailed SSIS packages logging.

## Analyzing Collected Performance Data

After performance data has been collected from a number of server instances and has been consolidated into a management data warehouse, the data can be analyzed. You can write your own customized report by using SQL Server Reporting Services or the prebuilt reports.

The data collector provides a number of cross-linked reports on historical data. Its reports, shown in Table 9-6, are available from SQL Server Management Studio.

### TABLE 9-6 Data Collector Reports

| Report | Description |
| :--- | :--- |
| Server Activity History | CPU, memory, disk, and network I/O SQL Server waits and SQL Server activity |
| Disk Usage Summary | Trends and details of disk and file usage |
| Query Statistics History | Most expensive queries ranked by CPU, duration, reads, and writes |

The SQL Server data collector reports are accessed by using SQL Server Management Studio by right-clicking the management data warehouse database or, alternatively, by right-clicking Data Collector in the Management node and selecting Reports, as illustrated in Figure 9-13.

![](img/59f8a99a90772f125fba7c8bc5614a94_424_0.png)

### FIGURE 9-13 Opening the SQL Server data collector reports

### Server Activity Report

The Server Activity Report is based on the Server Activity System Data Collection Set and is made up of the DMV snapshot and performance counter collector types. The collector runs every 60 seconds, and the data is uploaded every 15 minutes and retained for 14 days by default.

The Server Activity System Data Collection Set gathers information from a number of SQL Server–related statistics such as waits, locks, latches, and memory statistics from DMVs. In addition, the collection set gathers Windows Server and SQL Server performance counters to retrieve information such as CPU and memory usage from the system and from the processes that are running on the system.

### Disk Usage Report

The Disk Usage Report is based on the Disk Usage System Data Collection Set. By default, the collection set gathers disk usage data every six hours and keeps the data for two years.

By default, the Disk Usage System Data Collection Set retains data for longer than other system data collection sets. The amount of data collected by the Disk Usage System Data Collection Set is minimal, and the longer retention enables tracking file space usage over time for capacity planning purposes.

### Query Statistics Report

The Query Statistics Report is based on the Query Statistics System Data Collection Set. This collection set runs every 10 seconds, and the data is uploaded every 15 minutes and retained for two weeks by default. This collection set is the most intensive. To avoid the constant overhead of uploading the data collected by this collection set, the data is cached on the local file system and uploaded by SSIS every 15 minutes.

SQL Server determines the most expensive queries to display in the Query Statistics Report based on the following factors:

- Elapsed time
- Worker time
- Logical reads
- Logical writes
- Physical reads
- Execution count

## PRACTICE Configuring the Management Data Warehouse

In this practice, you configure the Performance Data Warehouse, set up the built-in collection sets, and analyze the data collection results.

### EXERCISE 1 Configure the Management Data Warehouse

In this exercise, you configure the management data warehouse and configure data collection for the newly created management data warehouse. You also explore reviewing the result for the collection. To complete this exercise, perform the following steps:

- 1. Start SQL Server Management Studio, connect to your instance, expand the Management node, right-click Data Collection, and select Configure Management Data Warehouse.
- 2. Click Next and select Create Or Upgrade A Management Data Warehouse.
- 3. Create a new database named PerfData with all the default settings. Click Next.
- 4. Select the login corresponding to your SQL Server service account and the mdw_admin role.
- 5. Click Finish to create the management data warehouse.
- 6. Review the objects that have been created in the PerfData database.
- 7. Right-click the Data Collection node, select Configure Management Data Warehouse, and click Next.
- 8. Select Set Up Data Collection and click Next.
- 9. Select the PerfData database for your management data warehouse and click Next.
- 10. Click Finish.
- 11. Right-click the Data Collection node, select Reports, Management Data Warehouse, and Disk Usage Summary.
- 12. Review the results.

### Lesson Summary

- The data collector can query DMVs and DMFs to retrieve detailed information about the operation of the system.
- The data collector can retrieve performance counters that provide metrics about the performance of both SQL Server and the server.
- The data collector can capture SQL Trace events that have occurred.
- Use a central management data warehouse to capture historical performance information.
- Use a data collection to gather performance data for SQL Server instances.

## Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. You must centralize your SQL Server capacity management tasks and evaluate the performance against a known baseline by implementing a solution that incurs minimal cost and requires the least effort to configure and maintain. Which solution should you implement?
- A. Install a SQL Server 2012 instance and collect data from the dynamic management objects.
- B. Install a SQL Server 2012 instance and implement a management data warehouse.
- C. Configure Windows Performance Monitor.
- D. Implement Microsoft System Center Operations Manager.

- 2. You need to grant a user access to the management data warehouse reports. To which role should you add the user?
- A. mdw_admin
- B. mdw_reader
- C. dc_operator
- D. dc_proxy

- 3. What does the Server Activity report include? (Each answer presents a complete solution. Choose two.)
- A. CPU, memory, disk, and network I/O
- B. Trends and details of disk and file usage
- C. Most expensive queries ranked by CPU, duration, reads, and writes
- D. SQL Server waits and SQL Server activity

## Lesson 5: Identifying Bottlenecks

When a performance issue with SQL Server is identified, the issue often can be attributed to resource bottlenecks. In this lesson, you learn how to identify common bottlenecks and the impact they can have on the performance of SQL Server.

- After this lesson, you will be able to:
- Identify I/O bottlenecks.
- Identify memory bottlenecks.
- Identify CPU bottlenecks.
- Estimated lesson time: 30 minutes

### Monitoring Disk Usage

SQL Server uses the Microsoft Windows operating system I/O services to perform read and write operations on your disk. Although SQL Server makes the I/O requests, the operating system coordinates the actual disk I/O. The I/O subsystem includes the system bus, disk controller cards, disks, and other I/O devices. Disk I/O is frequently the cause of bottlenecks in a system.

Monitoring disk activity involves the following two areas of focus:

- Monitoring disk I/O and detecting excess paging
- Isolating disk activity that SQL Server creates

### Monitoring Disk I/O and Detecting Excess Paging

Two counters that can be monitored to determine disk activity are:

- PhysicalDisk: % Disk Time
- PhysicalDisk: Avg. Disk Queue Length

In System Monitor, the PhysicalDisk: % Disk Time counter monitors the percentage of time that the disk is busy with read and write activity. If the PhysicalDisk: % Disk Time counter is high (more than 90 percent), check the PhysicalDisk: Current Disk Queue Length counter to see how many requests are waiting for disk access. The number of waiting I/O requests should be sustained at no more than 1.5 to 2 times the number of spindles that make up the physical disk. Most disks have one spindle, although redundant array of independent disk (RAID) devices usually have more than one spindle. A hardware RAID device appears as one physical disk in System Monitor.
