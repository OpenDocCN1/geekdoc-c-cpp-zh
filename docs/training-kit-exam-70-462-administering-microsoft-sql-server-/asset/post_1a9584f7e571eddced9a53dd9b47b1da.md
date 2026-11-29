
In this practice, you configure SQL Server Agent and create a job, an operator, and an alert.

## EXERCISE 1 Configure SQL Server Agent

In this exercise, you prepare an account to be used with the SQL Server Agent service on SQL-A. You also configure the SQL Server Agent service. To complete this exercise, perform the following steps:

- 1. Log on to DC with the Kim_Akers user account.
- 2. Create a special domain account named SQL-A-AGNT that uses the password Pa$$w0rd.
- 3. Add this account to the appropriate domain group to ensure that users who are not members of the local administrators group can run jobs.
- 4. Configure SQL-POLICY GPO so that the SQL-A-AGNT account can log on as a service.
- 5. Log on to SQL-A with the Kim_Akers user account.
- 6. Run gpupdate /force on SQL-A.
- 7. Configure SQL Server Agent to use the SQL-A-AGNT account.
- 8. Configure SQL Server Agent to start automatically.
- 9. Configure SQL Server Agent to restart automatically if the agent service fails and if the SQL Server service fails.
- 10. Start SQL Server Agent on SQL-A.

## EXERCISE 2 Create a Job

In this exercise, you create a job that runs several stored procedures on a weekly basis. To complete this exercise, perform the following steps:

- 1. Create a job that has the following properties:
  - Name: Job_Alpha
  - Owner: Contoso\Kim_Akers
  - Category: [Uncategorized (Local)]
  - Job Step 1: Execute the following stored procedure:
    exec sp_clean_db_free_space @dbname = [AdventureWorks2012];
  - Job Step 2: Execute the following stored procedure:
    exec sp_server_diagnostics;
  - Schedule: Recurring, Once A Week On Sunday At 1:00:00AM. No End Date.
  - Write to the Windows Application Event Log: When The Job Completes
  - Target: Local Server
- 2. Run the job. Check the Application Event Log to verify that the job has completed successfully.

## EXERCISE 3 Create an Operator

In this exercise, you create an operator for SQL Server Agent and designate this operator as the fail-safe operator. To complete this exercise, perform the following steps:

- 1. Create an operator that has the following properties:
  - Name: Hazem Abolrous
  - Email Name: hazem.abolrous@contoso.com
- 2. Configure Hazem Abolrous as the fail-safe operator.

## EXERCISE 4 Create an Alert

In this exercise, you create a performance condition alert that notifies an operator when a particular performance benchmark has been reached. To complete this exercise, perform the following steps:

- 1. Create an alert that has the following properties:
  - Name: Transaction Alert
  - Type: SQL Server Performance Condition Alert
  - Object: Databases
  - Counter: Transactions/sec
  - Instance: AdventureWorks2012
  - Alert If Counter: Rises Above
  - Value: 10
  - Response: Notify operator Hazem Abolrous through email.

## Lesson Summary

- SQL Server Agent is disabled by default.
- Each Database Engine instance has a separate SQL Server Agent service.
- The account used for the SQL Server Agent service must be a member of the sysadmin fixed server role.
- SQLAgentUserRole enables members to have permissions on jobs they own; SQLAgentReaderRole enables members to view the properties and history of jobs; and SQLAgentOperatorRole enables members to execute and modify the schedule of all local jobs.
- Operators can be notified by email, net send, or pager; the fail-safe operator is contacted if the configured operator cannot be contacted.
- A job is a collection of job steps, which are independent tasks and can include command-line commands, Transact-SQL statements, and Windows PowerShell scripts.
- You can configure schedules for jobs.
- Jobs can be triggered by performance conditions.
- You can monitor job status and history by using the Job Activity Monitor.
- Multi-server environments enable you to run jobs across multiple servers.
- In multi-server environments, target servers report to master servers.

## Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. Scheduled jobs owned by users who are not members of the local administrators group on server SYD-SQL-A fail. These users can create jobs. Jobs that are owned by administrators who are members of this group run normally. The SQL Server service on SQL-A uses a domain account named syd-sql-a-agent. To which of the following domain groups should you add the syd-sql-a-agent account to ensure that jobs owned by users who are not members of the local administrators group on server SYD-SQL-A do not fail?
  - A. Backup Operators
  - B. Cryptographic Operators
  - C. Performance Monitor Users
  - D. Pre-Windows 2000 Compatible Access
- 2. Rooslan needs to be able to create SQL Server Agent jobs and to manage the schedules of jobs that he has created. Rooslan should not have any permissions on the jobs of other users and should not be able to create or use multi-server jobs. To which of the following roles should you add Rooslan's account?
  - A. SQLAgentUserRole
  - B. SQLAgentReaderRole
  - C. SQLAgentOperatorRole
  - D. sysadmin
- 3. You want a specific job to run when the number of transactions per second on a particular database exceeds 20. You have created the job. Which of the following must you also create to accomplish this goal?
  - A. Alert
  - B. Operator
  - C. Maintenance plan
  - D. Proxy
- 4. You must automate the process of running a Windows PowerShell script followed by an Integration Services package and then a system stored procedure. These items should run every day at 2 A.M. Which of the following would you configure to accomplish this goal?
  - A. Operator
  - B. Alert
  - C. Job
  - D. Proxy

## Lesson 2: Configuring and Maintaining a Backup Strategy

This lesson discusses backing up SQL Server 2012 databases. You can use several methods to accomplish this goal, and the one you choose often depends on the specifics of the situation.

- After this lesson, you will be able to:
  - Manage different backup models.
  - Know when to use full, differential, transaction log, and copy backups.
  - Enable backup compression.
  - Back up large databases.
  - View backup history.

Estimated lesson time: 60 minutes

## Understanding Backup Types

SQL Server 2012 supports several backup types, each of which is appropriate for certain circumstances. Several backup types can be used in conjunction with one another as part of a database backup strategy. SQL Server 2012 supports the following backup types:

- **Full database backups** A full database backup includes all database objects, system tables, and data. Transactions that occur during the backup are also recorded. Full database backups allow you to perform a complete restoration of the database as it existed at the time the backup operation is performed.

- **Differential backups** A differential backup backs up data that has altered since the last full backup. Differential backups require less time than full database backups. Differential backups record transactions that occur during the differential backup process. You use differential backups in conjunction with the last full backup.

> **EXAM TIP** Do not confuse differential backups with incremental backups. Incremental backups back up data that changed since the last full or incremental backup. Differential backups back up data that changed since the last full backup, even if there has been a subsequent differential backup.

- **Transaction log backups** A transaction log backup records the changes that have occurred since the previous transaction log backup and then truncates the transaction log. A truncation removes transactions from the log that have been committed to the database or cancelled. Transaction log backups represent the state of the transaction
