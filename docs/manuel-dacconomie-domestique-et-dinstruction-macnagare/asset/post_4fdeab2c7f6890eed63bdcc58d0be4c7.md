
4. Correct Answer: A

- A. Correct: The WITH STATUSONLY clause provides progress reports.
- B. Incorrect: The KILL 57; command kills the process but does not provide progress messages.
- C. Incorrect: The ROLLBACK TRANSACTION command does not kill the process, nor does it provide progress messages.
- D. Incorrect: KILL 'D5499C66-E398-45CA-BF7B-CD9CD1048BFD' is used to kill a unit of work, not a specific SPID, and it does not return progress messages.

## Case Scenario 1

Because your application will be deployed on SQL Server 2012, you perform many aggregate operations, and the table contains a large number of rows, you can create a columnstore index on the table to improve query performance for the aggregate operations.

- 1. Examine the Missing Indexes DMVs to see whether an appropriate index exists that will remove the table scan from the execution plans.
- 2. Manually create statistics on the two columns. This will enable the optimizer to determine that the combination of the two columns is highly selective and choose a more optimum query plan.
- 3. Implement Readable Secondary Replicas and have the reporting application set its connection string to include the ApplicationIntent=ReadOnly clause.

## Case Scenario 2

Because you are experiencing reader-writer blocking, you can set the Read Committed Snapshot Isolation database option to improve concurrency.

- 1. You can enable deadlock information capture to the SQL Server activity log by executing the DBCC TRACEON(1222,-1) command. This captures the information without the overhead of a SQL Server Profiler trace and does not require a service restart such as setting this trace flag as a start-up parameter.
- 2. The maintenance job might have its transaction set to SERIALIZABLE, effectively blocking all access to the Status table. Because only read access is required, you can remove the TRANSACTION ISOLATION LEVEL SERIALIZABLE statement. This will allow all connections access to the table while the maintenance job is being executed. Also, if correct, you can add a WITH NOLOCK hint to the maintenance job to improve concurrency as long as you are aware that you might get dirty reads.

## SQL Server Agent, Backup, and Restore

### Exam objectives in this chapter:

- Manage SQL Server Agent.
- Configure and maintain a back up strategy.
- Restore databases.

Any task you must perform more than a few times is a task that you can automate. Automating tasks minimizes the amount of time you have to spend performing repetitive work and ensures that repetitive tasks are carried out in a consistent manner. SQL Server Agent is the key to automating Microsoft SQL Server administration tasks.

As a database administrator, it is your responsibility to ensure that the databases you are responsible for managing are properly backed up. When developing a data protection strategy, you must understand all the backup options that are available with SQL Server 2012, how to use each of those options, and what methods you use to restore that data.

### Lessons in this chapter:

- Lesson 1: Managing SQL Server Agent 466
- Lesson 2: Configuring and Maintaining a Backup Strategy 487
- Lesson 3: Restoring SQL Server Databases 504

### Before You Begin

To complete the practice exercises in this chapter, make sure that you have:

- Completed the setup tasks for installing computers DC, SQL-A, SQL-B, and SQL-CORE as outlined in the introduction of this book.
- Completed the setup tasks outlined in the end-of-lesson practice exercises in Chapter 1, “Planning and Installing SQL Server 2012,” through Chapter 10, “Indexes and Concurrency.”

No additional configuration is required for this chapter.

### Lesson 1: Managing SQL Server Agent

SQL Server Agent enables you to execute scheduled or event-driven administrative jobs, automating many processes you would otherwise have to execute manually. Each Database Engine instance has a separate SQL Server Agent. In this lesson, you learn how to create SQL Server Agent jobs, monitor job execution, manage alerts, and automate SQL Server Agent jobs across multiple databases and instances.

After this lesson, you will be able to:

- Create, maintain, and monitor jobs.
- Manage jobs and alerts.
- Automate setup, maintenance, and monitoring across multiple instances.
- Manage operator and notification methods.

Estimated lesson time: 60 minutes

#### Executing Jobs by Using SQL Server Agent

SQL Server Agent enables you to automate the execution of jobs. SQL Server Agent jobs are collections of tasks known as job steps. A step might be an activity such as taking a transaction log backup or copying data from one location to another. You can use SQL Server Agent to configure jobs to run according to a schedule. You can also configure SQL Server Agent so that specific events trigger the execution of jobs.

The SQL Server Agent service is disabled by default on SQL Server 2012 Database Engine instances. You can start SQL Server Agent by right-clicking SQL Server Agent in SQL Server Management Studio and then choosing Start. You are prompted to confirm this action by a User Account Control dialog box. You are then presented with an additional dialog box asking you whether you want to start the SQL Server Agent on this particular instance.

By editing the properties of SQL Server Agent within SQL Server Management Studio, as shown in Figure 11-1, you can configure the restart behavior if the SQL Server service fails or if the SQL Server Agent service fails. You configure the SQL Server Agent service startup type, rather than the restart on failure settings, by using SQL Server Configuration Manager.

> **MORE INFO SQL SERVER AGENT**
>
> You can learn more about SQL Server Agent at http://msdn.microsoft.com/en-us/library/ms189237(SQL.110).aspx.

![](img/59f8a99a90772f125fba7c8bc5614a94_492_0.png)

FIGURE 11-1 SQL Server Agent restart on fail settings

#### Configuring SQL Server Agent Account

You configure the account used by the SQL Server Agent service during setup or through SQL Server Configuration Manager. Although you can use the Local System or a local virtual account for the SQL Server Agent, this limits how the account can interact with resources external to the host server. The SQL Server Agent service account should not be a member of the local Administrators group on the host computer.

When choosing to use a domain-based security account, ensure that the account has the following permissions:

- The logon as a service right. You assign this right by using Group Policy.
- Membership of the Pre-Windows 2000 Compatible Access security group at the domain level. If you do not add the domain-based security account used for the SQL Server Agent service to this group, any jobs owned by domain users who are not members of the local Administrators group on the host computer will fail.

If you want to support SQL Server Agent proxies, you must assign the SQL Server Agent service account additional permissions. If these permissions are not assigned, only members of the sysadmin fixed server role will be able to create jobs. You can assign these permissions by using the following policies, found in the Computer Configuration\Policies\Windows Settings\Security Settings\Local Policies\User Rights Assignment node of a Group Policy Object:

- Bypass Traverse Checking
- Replace A Process-Level Token
- Adjust Memory Quotas For A Process
- Log On As A Batch Job

The account used for the SQL Server Agent service must be a member of the sysadmin fixed server role. The account you assign for the SQL Server Agent service during installation is added automatically to the sysadmin fixed server role during installation. If you modify the account used by the SQL Server Agent service at a later point, SQL Server Configuration Manager does not automatically add the account to this role.

If you need to support multi-server job processing, you must add the account used for the SQL Server Agent service to the TargetServersRole in the msdb database on the master server.

To configure the account used by the SQL Server Agent service, perform the following steps:

- 1. Open SQL Server Configuration Manager.
- 2. Expand the SQL Server Services node.
- 3. Right-click the SQL Server Agent service for the instance you want to configure and then choose Properties.
- 4. On the Log On tab, provide the details of the account, as shown in Figure 11-2.

![](img/59f8a99a90772f125fba7c8bc5614a94_493_0.png)

FIGURE 11-2 SQL Server Agent service account

- 5. You can configure the start mode for the agent by configuring the Start Mode item on the Service tab of the SQL Server Agent service account properties. The options are Manual, Automatic, and Disabled.
- 6. Restart the SQL Server Agent service to apply the changes.
