
![](img/05f0b38c2e0ae151aa45ed17b07ef887_119_0.png)

FIGURE 2-19 Error logs stored

Members of the sysadmin fixed server role are able to trigger the error log to cycle by running the sp_cycle_errorlog stored procedure. For example, you can force the error log to cycle without restarting the Database Engine instance by running the following Transact-SQL code:

```
EXEC sp_cycle_errorlog;
GO
```

A similar stored procedure exists that enables you to cycle the SQL Server Agent error log file. You must run the sp_cycle_agent_errorlog stored procedure from the msdb database. You can accomplish this by using the following Transact-SQL code:

```
USE msdb;
GO
EXEC dbo.sp_cycle_agent_errorlog;
GO
```

MORE INFO SP_CYCLE_ERRORLOG
You can learn more about sp_cycle_errorlog at http://msdn.microsoft.com/en-us/library/ms188512(v=SQL.110).aspx.

## PRACTICE Deploy and Configure Additional SQL Server 2012 Instances

In this practice, apply what you learned about deploying an instance.

## EXERCISE 1 Deploy Additional Instances on Computers SQL-A, SQL-B, and SQL-CORE

In this exercise, you install additional instances of the SQL Server Database Engine on computers SQL-A, SQL-B, and SQL-CORE. To complete this exercise, perform the following steps:

- 1. Log on to computer SQL-A with the Kim_Akers user account.
- 2. Use SQL Server Installation Center to install a new Database Engine instance named ALTERNATE with the default settings.
- 3. Log on to computer SQL-B with the Kim_Akers user account.
- 4. From an elevated command prompt, install a new Database Engine instance named ALTERNATE with the default settings.
- 5. Log on to computer SQL-CORE with the Kim_Akers user account.
- 6. From the command prompt, install a new Database Engine instance named ALTERNATE with the default settings.
- 7. Log on to server DC. Edit the SQL-POLICY GPO. Create an inbound rule in the Windows Firewall with Advanced Security node in the Computer Configuration\Windows Settings\Security Settings node. This inbound rule should have the following properties:
  - Program Rule
  - Program Path: C:\Program Files\Microsoft SQL Server\MSSQL11.ALTERNATE\MSSQL\Binn\sqlservr.exe
  - Allow the connection
  - Domain, Private, and Public profiles
  - Name: SQL-AlternateManagement-Inbound
- 8. Right-click the SQL-AlternateManagement-Inbound rule. On the Scope tab, in the Remote IP Address section, select These IP Addresses and enter the 10.10.10.0/24 subnet.

## EXERCISE 2 Resource Governor Configuration

In this exercise, you will configure Resource Governor on instance SQL-A\Alternate. To complete this exercise, perform the following steps:

- 1. Log on to server SQL-A and use SQL Server Management Studio to connect to instance ALTERNATE.
- 2. Enable Resource Governor on instance ALTERNATE.
- 3. Use appropriate Transact-SQL code to create a resource pool named poolAlpha. Set the minimum CPU allocation for this pool to 5%.
- 4. Use appropriate Transact-SQL code to create a Workload Group named workAlpha associated with pool poolAlpha.

## EXERCISE 3 Error Log Configuration

In this exercise, you reconfigure the properties of the SQL Server error log so that the last 20 error logs are kept and then you cycle the log. To complete this exercise, perform the following steps:

- 1. Connect to the SQL-A\ALTERNATE instance by using SQL Server Management Studio.
- 2. Configure the SQL Server error log so that 20 error log files will be kept before being recycled.
- 3. Use Transact-SQL to cycle the SQL Server error log.

## Lesson Summary

- SQL Server 2012 supports up to 50 instances on a single host and up to 25 instances on a failover cluster.
- You must update all features associated with a SQL Server 2012 instance at the same time.
- Shared features must be updated to the most recent update.
- Run a software update with the /InstanceName parameter to update a specific instance; run the update with the /AllInstances parameter to update all instances.
- Resource Governor enables you to manage processing and memory resources within a Database Engine instance.
- You cannot use Resource Governor to manage Analysis Services, Integration Services, or Reporting Services.
- Resource pools host workload groups. The categorizer assigns particular sessions to workload groups.
- You assign resources to a resource pool by specifying either a minimum or maximum value for both the processor and memory resources.
- Windows System Resource Manager enables you to manage and allocate processor and memory resources across instances.
- You can use the sp_cycle_errorlog stored procedure to cycle the SQL Server error log.
- You can use sp_cycle_agent_errorlog from the msdb system database to cycle the SQL Server Agent error log.

## Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. You want to cycle the SQL Server Agent error log. From which of the following system databases must you run the sp_cycle_agent_errorlog stored procedure to accomplish this goal?

- A. master
- B. msdb
- C. model
- D. tempdb

2. Which feature should you enable and configure so session requests addressed to a specific instance can be allocated different processor resources based on session request properties?

- A. Resource Governor
- B. Windows System Resource Manager
- C. Processor affinity
- D. I/O affinity

3. What is the maximum number of SQL Server 2012 Enterprise edition Database Engine instances that you can deploy on a non-clustered server running Windows Server 2008 R2 Enterprise edition?

- A. 10
- B. 25
- C. 50
- D. 100

4. You have configured Resource Governor with three resource pools. You have assigned the first resource pool a minimum CPU and memory value of 20%. You have assigned the second resource pool a minimum CPU and memory value of 30%. You want to assign maximum CPU and memory values to the third resource pool. What is the maximum CPU and memory value you can assign to this resource pool?

- A. 30%
- B. 50%
- C. 70%
- D. 100%

5. A server that has four processors has three SQL Server 2012 Database Engine instances installed. Which feature should you configure to assign 60% of a host server's processor resource to the first instance, 20% to the second instance, and 15% to the third instance?

- A. Resource Governor
- B. Windows System Resource Manager
- C. Processor affinity
- D. I/O affinity

## Case Scenarios

In the following case scenarios, apply what you have learned about planning server installs and upgrades. You can find answers to these questions in the “Answers” section at the end of this chapter.

## Case Scenario 1: Instance Configuration

You are preparing a server running Windows Server 2008 R2 on which you have installed three SQL 2012 Database Engine instances. These are the default instance, Instance-A, and Instance-B. The host server has 32 GB of RAM. The host server has eight processor cores.

You want to ensure that Instance-A is configured in the following way:

- Minimum server memory: 512 MB
- Maximum server memory: 8,192 MB
- Affinity for CPUs 0 and 1
- Default fill factor of 95%

With this information in mind, answer the following questions:

- 1. What Transact-SQL code should you use to configure the minimum and maximum memory settings when connected to Instance-A in SQL Server Management Studio?
- 2. What Transact-SQL code should you use to configure the appropriate processor affinity when connected to Instance-A in SQL Server Management Studio?
- 3. What Transact-SQL code should you use to configure the appropriate fill factor when connected to Instance-A in SQL Server Management Studio?

## Case Scenario 2: Additional Instances and Error Log Cycling

You are updating a computer hosting a SQL Server 2012 instance at a remote branch office. You want to add a new instance to the server and name this instance MELBOURNE. You also want to cycle the SQL Server error log and SQL Server Agent error log manually. With this in mind, answer the following questions:

- 1. Which command-line command would you use to add the new instance if you wanted to configure the account ADATUM\sam_abolrous as a SQL Server Administrator?
- 2. Which Transact-SQL statement should you use to cycle the SQL Server Agent error log?
- 3. Which Transact-SQL statement should you use to cycle the SQL Server error log?
