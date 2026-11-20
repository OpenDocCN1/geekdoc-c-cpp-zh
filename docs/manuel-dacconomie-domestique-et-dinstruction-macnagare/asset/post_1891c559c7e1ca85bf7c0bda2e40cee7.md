
> **MORE INFO SQL SERVER AGENT ACCOUNT PERMISSIONS**
> You can learn more about the necessary permissions for the SQL Server Agent service account at http://msdn.microsoft.com/en-us/library/ms191543.aspx.

## Setting SQL Server Agent Security

If a user is not a member of the sysadmin fixed server role, he or she must be a member of one or more of the following fixed database roles in the msdb database to use SQL Server Agent:

- **SQLAgentUserRole** This is the least privileged SQL Server Agent role. Role members have permissions only on the local jobs and job schedules they own. This role does not allow use of multi-server jobs.
- **SQLAgentReaderRole** This role includes all the permissions assigned to the SQLAgentUserRole. In addition, members of this role can view the properties and history of all available jobs and job schedules, including multi-server jobs.
- **SQLAgentOperatorRole** This role includes all the permissions assigned to the SQLAgentReaderRole. In addition, members of this role can execute, stop, or start all local jobs and delete job history for any local job. Members can also enable and disable all local jobs and schedules.

> **MORE INFO SQL SERVER AGENT SECURITY**
> You can learn more about SQL Server Agent security at http://msdn.microsoft.com/en-us/library/ms190926.aspx.

**Quick Check**
Of which fixed server role must the SQL Server Agent service account be a member?

**Quick Check Answer**
The SQL Server Agent service account must be a member of the sysadmin fixed server role.

**EXAM TIP**
Remember the fixed database role to which you add a principal to if the principal needs to be able to stop, start, or execute any local job.

## Configuring SQL Server Agent Mail Profile

SQL Server Agent uses Database Mail to transmit alerts as email messages. You learned about configuring Database Mail in Chapter 2, “Configuring and Managing SQL Server Instances.” To configure SQL Server Agent to use Database Mail when there is an existing mail profile, perform the following steps:

1. In SQL Server Management Studio, right-click SQL Server Agent and then choose Properties.
2. Click Alert System in the left pane under Select A Page.
3. On the Alert System page, shown in Figure 11-3, select the Enable Mail Profile check box. In the Mail System drop-down list, select Database Mail and then select an existing Mail Agent Profile.

![](img/59f8a99a90772f125fba7c8bc5614a94_495_0.png)

**FIGURE 11-3** SQL Server Agent mail

4. Click OK and then restart the SQL Server Agent service.

> **MORE INFO USING SQL SERVER AGENT WITH DATABASE MAIL**
> You can learn more about configuring Database Mail and SQL Server Agent at http://msdn.microsoft.com/en-us/library/ms186358(v=SQL.110).aspx.

## Setting Up the SQL Server Agent Error Log

The SQL Server Agent error log stores warnings and error messages from SQL Server Agent, as shown in Figure 11-4. You can also configure the SQL Server Agent error log to store informational events by choosing Information in the Agent log-level category in the error log properties. Up to nine error logs are maintained. You can cycle the error log by right-clicking the Error logs node under SQL Server Agent and then choosing Recycle. If you cycle the error log when there are nine logs, the oldest log will be deleted.

![](img/59f8a99a90772f125fba7c8bc5614a94_496_0.png)

**FIGURE 11-4** SQL Server Agent error log properties

> **MORE INFO SQL SERVER AGENT ERROR LOG**
> You can learn more about the SQL Server Agent error log at http://msdn.microsoft.com/en-us/library/ms175488.aspx.

## Managing Alerts

Alerts can be triggered by event log events, WMI events, or performance conditions. You can configure SQL Server Agent to look for a specific event or performance condition; when SQL Server Agent detects that event or performance condition, it triggers an alert. When you configure replication, a series of replication-related alerts are automatically created to inform you about the progress of the process.

You can create an alert by right-clicking the Alerts node under SQL Server Agent in SQL Server Management Studio and choosing New Alert. You can also create alerts by executing the sp_add_alert stored procedure from the msdb database. Creating an alert involves the following steps:

1. Create an alert name.
2. Specify an alert trigger.
3. Specify an alert action.

For example, to create an alert that is triggered when the number of transactions per second on the AdventureWorks2012 database exceeds 10 and that runs an existing job, perform the following steps:

1. In SQL Server Management Studio, right-click the Alerts node under SQL Server Agent and select New Alert.
2. On the General page of the New Alert dialog box, shown in Figure 11-5, provide the following details:
   - Name: AdventureWorks-TransactionAlert
   - Type: SQL Server Performance Condition Alert
   - Object: Databases
   - Counter: Transactions/sec
   - Instance: AdventureWorks2012
   - Alert If Counter: Rises Above
   - Value: 10

![](img/59f8a99a90772f125fba7c8bc5614a94_497_0.png)

**FIGURE 11-5** Alert properties, General page

3. On the Response page, choose Execute Job.
You can choose an existing job or create a new job. You can also choose to notify an operator from this page.

4. On the Options page, you can choose to include the alert text in an email, pager, or net send message.

If you want to create an alert based on a SQL Server event, as shown in Figure 11-6, you must choose to generate an alert based on:

- A specific error number You can view all possible error numbers by querying sys.messages view in the master database.
- A specific error severity You can choose from 25 error severities.
- Message text When choosing error number or severity, you can also configure an alert to be raised only if the event message contains a specific text string.

![](img/59f8a99a90772f125fba7c8bc5614a94_498_0.png)

**FIGURE 11-6** Alert generated by specific error message

> **MORE INFO ALERTS**
> You can learn more about alerts at http://msdn.microsoft.com/en-us/library/ms180982.aspx.

## Managing Jobs

Database administrators use _jobs_ to automate routine tasks such as index maintenance or database backup. Jobs can involve a single Transact-SQL statement or a large number of tasks. When you configure a job, you build a collection of job steps, add a schedule, and choose appropriate alerts and notifications.

Each job step can include one of the following execution types:

- Operating system command
- PowerShell command or script
- Integration Services package
- Transact-SQL statement
- Replication Distributor, Merge, Queue Reader, Snapshot, or Transaction-Log Reader
- Analysis Services command or query
- ActiveX script

You can use only a single execution type in a job step, but each job step can use a different execution type. For example, the first job step might run a Microsoft Windows PowerShell script, the second a Transact-SQL statement (as shown in Figure 11-7), and the third an Integration Services package.

![](img/59f8a99a90772f125fba7c8bc5614a94_499_0.png)

**FIGURE 11-7** Transact-SQL job step

When configuring a job step, you define what happens if the step completes successfully and what happens if the step fails. You do this on the Advanced page of the Job Step Properties dialog box, as shown in Figure 11-8. You can configure the following options for the On Success Action and On Failure Action:

- Go To The Next Step
- Quit The Job Reporting Success
- Quit The Job Reporting Failure

You can also configure the number of retry attempts for the step and the interval, in minutes, between retry attempts.

![](img/59f8a99a90772f125fba7c8bc5614a94_500_0.png)

**FIGURE 11-8** Configuring job step actions on success and failure

Schedules enable you to configure when a job executes. You configure the schedule for a job on the Schedules page of the job properties. You can create a new schedule or choose an existing schedule. When creating a new schedule, you can configure jobs to occur according to a recurring frequency, as shown in Figure 11-9; configure jobs to execute once; configure jobs to start automatically when SQL Server Agent starts; or configure jobs to start whenever the CPU falls below the idle threshold value.

> **MORE INFO JOBS**
> You can learn more about jobs at http://msdn.microsoft.com/en-us/library/ms187880.aspx.
