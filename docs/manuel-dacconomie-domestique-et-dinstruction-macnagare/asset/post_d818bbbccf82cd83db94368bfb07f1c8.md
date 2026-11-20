
This section contains the answers to the lesson review questions and solutions to the case scenarios in this chapter.

## Lesson 1

### 1. Correct Answer: C

- A. Incorrect: Windows 7 Enterprise edition cannot be used as the host operating system for a multi-site failover cluster instance.
- B. Correct: Windows Server 2008 Enterprise edition does support failover clustering but does not support multi-site failover clusters.
- C. Correct: Windows Server 2008 R2 Enterprise edition supports multi-site failover clustering.
- D. Incorrect: Windows Vista Ultimate edition cannot be used as the host operating system for a multi-site failover cluster instance.

### 2. Correct Answer: A

- A. Correct: The Move-ClusterGroup cmdlet enables you to move a clustered service or application from one node to another in a failover cluster. You can use this cmdlet to perform manual failover of a SQL Server clustered instance from one node to another.
- B. Incorrect: The Move-ClusterResource cmdlet enables you to move a clustered resource from one clustered application to another but not to move a clustered service or application from one node to another.
- C. Correct: The Move-ClusterSharedVolume cmdlet enables you to move the ownership of a clustered shared volume from one node to another. You cannot use this cmdlet to perform failover on a SQL Server clustered instance.
- D. Incorrect: The Move-ClusterVirtualMachineRole cmdlet enables you to move a clustered virtual machine to a different cluster node. You cannot use this cmdlet to perform failover on a SQL Server clustered instance.

### 3. Correct Answer: A

- A. Correct: You should evict the failed node. After this is done, you can repair the server, join it back to the cluster, and then reinstall SQL Server.
- B. Incorrect: You should not evict the new primary node; you should instead evict the failed node from the cluster.
- C. Incorrect: You should not reinstall SQL Server on the failed node until you have evicted the node, repaired the failure, and joined the node back to the cluster.
- D. Incorrect: You should not join the failed node back to the cluster until you have evicted and repaired the node.

### 4. Correct Answers: A, B, and D

- A. Correct: You must run advanced cluster preparation on all nodes that will participate in the failover cluster instance.
- B. Correct: You must run advanced cluster preparation on all nodes that will participate in the failover cluster instance.
- C. Incorrect: You run advanced cluster completion only on the node that has control of the shared disk resource. Because SQL-B has control of this resource, you should not run this process on SYD-A.
- D. Correct: You run advanced cluster completion only on the node that has control of the shared disk resource.

## Lesson 2

### 1. Correct Answer: C

- A. Incorrect: You can enable AlwaysOn Availability Groups by using either SQL Server Configuration Manager or PowerShell. You cannot perform this task by using SQL Server Management Studio.
- B. Incorrect: You can enable AlwaysOn Availability Groups by using either SQL Server Configuration Manager or PowerShell. You cannot perform this task by using SQL Server Installation Center.
- C. Correct: You can enable AlwaysOn Availability Groups by using either SQL Server Configuration Manager or PowerShell.
- D. Incorrect: You can enable AlwaysOn Availability Groups by using either SQL Server Configuration Manager or PowerShell. You cannot perform this task by using SQL Server Data Tools.

### 2. Correct Answer: A

- A. Correct: You use the Switch-SqlAvailabilityGroup cmdlet to perform manual availability group failover.
- B. Incorrect: You use the New-SqlHadrEndpoint cmdlet to create a mirroring endpoint for AlwaysOn Availability Groups. You use the Switch-SqlAvailabilityGroup cmdlet to perform manual availability group failover.
- C. Incorrect: You use the New-SqlAvailabilityGroupListener cmdlet to create a new availability group listener. You use the Switch-SqlAvailabilityGroup cmdlet to perform manual availability group failover.
- D. Incorrect: You use the Enable-SqlAlwaysOn cmdlet to enable AlwaysOn an instance. You use the Switch-SqlAvailabilityGroup cmdlet to perform manual availability group failover.

### 3. Correct Answer: D

- A. Incorrect: You use the New-SqlAvailabilityGroupListener cmdlet to create a new availability group listener.
- B. Incorrect: You use the Switch-SqlAvailabilityGroup cmdlet to perform manual availability group failover.
- C. Incorrect: You use the Enable-SqlAlwaysOn cmdlet to enable AlwaysOn on an instance.
- D. Correct: You use the New-SqlHadrEndpoint cmdlet to create a mirroring endpoint for AlwaysOn Availability Groups.

### 4. Correct Answers: B and D

- A. Incorrect: To support automatic failover to any available secondary replica, all replicas must use synchronous-commit mode. Automatic failover cannot occur if the primary replica uses asynchronous-commit mode.
- B. Correct: To support automatic failover to any available secondary replica, all replicas must use synchronous-commit mode. Automatic failover cannot occur if the primary replica uses asynchronous-commit mode.
- C. Incorrect: To support automatic failover to any available secondary replica, all replicas must use synchronous-commit mode. Automatic failover cannot occur if the primary replica uses asynchronous-commit mode.
- D. Correct: To support automatic failover to any available secondary replica, all replicas must use synchronous-commit mode. Automatic failover cannot occur if the primary replica uses asynchronous-commit mode.

### Case Scenario 1

1. You must deploy SQL Server 2012 Enterprise edition to support the proposed cluster configuration because this is the only edition that supports four nodes.
2. You must support multi-subnet failover clustering, which requires either Windows Server 2008 R2 Enterprise or Datacenter editions. Windows Server 2008 does not support multi-subnet failover clustering.
3. You can use either the Failover Cluster manager or the Move-ClusterGroup PowerShell cmdlet to perform manual failover.

### Case Scenario 2

1. You can use the Enterprise or Datacenter editions of Windows Server 2008 R2 to support the proposed configuration.
2. Because the SQL Server service uses local accounts, you must use certificate-based authentication for the endpoints.
3. You must configure the synchronous-commit availability mode, given the requirement for automatic failover.

## Troubleshooting SQL Server 2012

### Exam objectives in this chapter:

- Collect and analyze troubleshooting data.

In a perfect world, you would be able to install Microsoft SQL Server and there would be nothing more to do. However, we do not live in a perfect world and, like any system, SQL Server needs ongoing administration and management. In this chapter, you learn how to monitor your SQL Server environment and diagnose problems that are identified.

### Lessons in this chapter:

- Lesson 1: Working with Performance Monitor 372
- Lesson 2: Working with SQL Server Profiler 379
- Lesson 3: Monitoring SQL Server 389
- Lesson 4: Using the Data Collector Tool 395
- Lesson 5: Identifying Bottlenecks 403

### Before You Begin

To complete the lessons in this chapter, make sure that you have completed the setup tasks for installing computers DC, SQL-A, SQL-B, and SQL-CORE as outlined in the introduction to this book.

No additional configuration is required for this chapter.

### Lesson 1: Working with Performance Monitor

Performance Monitor, often referred to as PerfMon, is a Microsoft Windows utility that captures statistical information about the hardware environment, operating system, and any applications that expose properties and counters. It can collect and display real-time performance data in the form of counters for server resources such as processor and memory use and for many SQL Server–specific resources such as locks and transactions.

In this lesson, you learn how to use Performance Monitor to gather counters into counter logs, which can be used to troubleshoot system and performance issues.

> **After this lesson, you will be able to:**
> 
> - Use Performance Monitor.
> - Select performance counters.
> 
> **Estimated lesson time:** 30 minutes

### Getting Started with Performance Monitor

Performance Monitor can be used to collect and view system metrics so administrators can gather information to aid in diagnosing performance issues. It provides real-time monitoring of health and performance counters. Performance Monitor also provides the ability to capture data from different data collectors either on demand or on a scheduled basis.

Windows Server 2008 introduced the concept of data collector sets for Performance Monitor. A data collector set provides the ability to group data collectors into reusable elements for different performance-monitoring scenarios.

The following is the basic terminology for Windows Performance Monitor:

- An object is a resource that can be monitored.
- An object exposes one or more counters.
- A counter might have several instances if more than one resource of that type exists.

For example, an object called Processor consists of a number of counters. The Processor object provides metrics related to the processors that are available for the server. One of the most commonly used counters for the Processor object is the % Processor Time counter, which offers a set of instances that represent the individual processor cores that exist on the system. In addition, the _Total value represents all the instances combined.

Many applications expose application-related statistical data to Performance Monitor. SQL Server exposes a large number of objects and counters. The SQL Server objects have the naming convention shown in Table 9-1.
