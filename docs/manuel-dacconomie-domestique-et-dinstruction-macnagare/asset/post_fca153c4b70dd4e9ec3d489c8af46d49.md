
## Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. Which counters would you use to determine whether CPU usage rates for SQL Server are within normal ranges? (Each correct answer presents a complete solution. Choose all that apply.)

- A. Processor: % Privileged Time

- B. Processor: % User Time

- C. SQL Server: Buffer Manager: Page reads/sec

- D. SQL Server: Buffer Manager: Page writes/sec

- 2. What does PhysicalDisk: % Disk Time measure?

- A. The percentage of time that the disk is busy with read/write activity

- B. The number of physical database page writes issued

- C. The number of pages used to store compiled queries

- D. The percentage of time that the disk system was not processing requests and no work was queued

- 3. By using Windows Performance Monitor, you have identified a large number of threads waiting for processor time. What should you do to resolve the performance issue?

- A. Add RAM.

- B. Add spindles to the storage subsystem.

- C. Disable Hyper-Threading.

- D. Install a faster processor.

## Case Scenarios

In the following case scenarios, apply what you have learned about troubleshooting SQL Server 2012. You can find answers to these questions in the “Answers” section at the end of this chapter.

### Case Scenario 1: Identifying Poor Query Performance

You have recently deployed SQL Server 2012 Enterprise edition to a new server with 128 GB of memory. The Sales application was also upgraded as part of this deployment. The sales team has identified that the performance of the end-of-month report is no longer satisfactory after the upgrade. With this information in mind, answer the following questions:

- 1. Which tool would you use to identify the query that this report is using?

- 2. How would you identify whether the unsatisfactory performance is caused by a missing index?

### Case Scenario 2: Deploying Auditing

You have upgraded the SQL Server for the Payroll database from SQL Server 2008 to SQL Server 2012. Due to new regulatory requirements, you need to audit when any updates are made to the Employee table in the database. The regulation specifies that the audit information must be stored in the Application Event Log and that all events must be audited. With this information in mind, answer the following questions:

- 1. Which query would you use to create the server audit?

- 2. How would you enable the server audit?

- 3. Which query would you use to audit the Employee table?

## Suggested Practices

To help you successfully master the exam objectives presented in this chapter, complete the following tasks.

### Create a Trace by Using SQL Server Profiler

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- Practice 1 Create a trace to capture deadlock graphs and set the trace to start automatically when SQL Server starts.

- Practice 2 Create a trace to capture query performance statistics that can be used as a performance baseline for your instance.

### Capture a Performance Baseline by Using Performance Monitor

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- Practice 1 Create a data collector set that captures operating system and SQL Server counters to produce a performance baseline.

## Answers

### Lesson 1

- 1. Correct Answer: A

- A. Correct: The System: Processor Queue Length indicates the number of processes at a machine level that are waiting for a processor to be allocated.

- B. Incorrect: The System: Processor Queue Length includes all SQL Server requests that are waiting for processor resources to be allocated. The counter also includes requests from any other applications and the operating system that are waiting on processor resources.

- C. Incorrect: You can derive the number of processors actively performing work by using the Processor: % Processor Time counter with all associated instances.

- D. Incorrect: The amount of time a given processor is in use is retrieved from an instance of the Processor: % Processor Time counter.

- 2. Correct Answer: D

- A. Incorrect: Free pages is the total number of pages on all free lists.

- B. Incorrect: Page lookups/sec is the number of requests to find a page in the buffer pool.

- C. Incorrect: Page reads/sec is the number of physical database page reads that are issued per second.

- D. Correct: Page Life Expectancy is the number of seconds a page will stay in the buffer pool without references.

- 3. Correct Answer: A

- A. Correct: Physical Disk: Avg. Disk Queue Length counter determines how many system requests, on average, are waiting for disk access.

- B. Incorrect: PhysicalDisk: % Disk Time counter monitors the percentage of time that the disk is busy with read/write activity.

- C. Incorrect: SQL Server: Buffer Manager: Page reads/sec is the number of physical database page reads that are issued per second.

- D. Correct: SQL Server: Buffer Manager: Page writes/sec is the number of physical database page writes that are issued per second.

### Lesson 2

- 1. Correct Answers: A and D

- A. Correct: Extended Events has a highly scalable and highly configurable architecture that enables users to collect as much or as little information as is necessary to troubleshoot or identify a performance problem.

- B. Incorrect: Database Engine Tuning Advisor suggests indexes and partitions that can optimize the performance of a query.

- C. Incorrect: Resource Governor enables you to limit the resources available to one or more connections.

- D. Correct: Profiler enables you to capture the query activity on the instance and then correlate the queries with performance counters captured by using System Monitor.

- 2. Correct Answers: C and D

- A. Incorrect: SQL:BatchComplete indicates a SQL Server batch completed.

- B. Incorrect: SQL:StmtStarting indicates that a Transact-SQL statement has started.

- C. Correct: SQL:StmtCompleted indicates that a T-SQL statement completed.

- D. Correct: RPC:Completed indicates a remote procedure call (stored procedure) completed.

- 3. Correct Answers: A and B

- A. Correct: The Lock:Deadlock Chain event class is produced for each participant in a deadlock.

- B. Correct: The Lock:Deadlock event class is produced when an attempt to acquire a lock is canceled because the attempt was part of a deadlock and was chosen as the deadlock victim.

- C. Incorrect: There is no Process Event in SQL Server Profiler.

- D. Incorrect: There is no Chain Event in SQL Server Profiler.

### Lesson 3

- 1. Correct Answer: C

- A. Incorrect: The view returns information about all the waits encountered by threads that executed. You can use this aggregated view to diagnose performance issues with SQL Server and with specific queries and batches.

- B. Incorrect: The sys.dm_exec_sessions view gives information about each connection to the instance but does not contain information about any actively running requests.

- C. Correct: The blocking_session_id column lists the SPID that is blocking the connection.

- D. Incorrect: Although the sys.dm_os_waiting_tasks view lists processes that are waiting on a resource to become available, you cannot locate blocked processes by using this view.

- 2. Correct Answer: D

- A. Incorrect: sys.dm_db_missing_index_columns returns information about database table columns that are missing an index.

- B. Incorrect: sys.dm_db_missing_index_groups returns information about what missing indexes are contained in a specific missing index group.

- C. Incorrect: sys.dm_db_missing_index_group_stats returns summary information about groups of missing indexes.

- D. Correct: sys.dm_db_missing_index_details returns detailed information about missing indexes, including the table name.

### Lesson 4

- 1. Correct Answer: B

- A. Incorrect: The policy-based management feature is used to check rules against instances, not to gather space and performance information.

- B. Correct: The Performance Data Warehouse in SQL Server 2012 enables you to configure data collection quickly against SQL Server instances to consolidate all capacity management and performance baseline analysis.

- C. Incorrect: Although you could rewrite all the code by using SSIS packages, it requires more effort than using the built-in capabilities of the Performance Data Warehouse.

- D. Incorrect: System Center Operations Manager 2007 cannot capture performance data to evaluate against a baseline.

- 2. Correct Answer: B

- A. Incorrect: The mdw_admindim role provides full access to the management data warehouse.

- B. Correct: The mdw_reader role provides read access, which is required by users accessing reports.

- C. Incorrect: The dc_operator data collector role provides read and update access to configurations.

- D. Incorrect: The dc_proxy data collector role provides read access to configurations.

- 3. Correct Answers: A and D

- A. Correct: The Server Activity History report includes CPU, memory, disk, and network I/O.
