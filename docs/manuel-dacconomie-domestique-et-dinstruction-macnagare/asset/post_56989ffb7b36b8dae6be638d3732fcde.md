
![](img/59f8a99a90772f125fba7c8bc5614a94_501_0.png)

### FIGURE 11-9 Example schedule

## Creating a Job

To create a job in SQL Server Management Studio, perform the following general steps:

- 1. Using an account that has the appropriate permissions, expand SQL Server Agent in SQL Server Management Studio, right-click the Jobs folder, and then choose New Job.
- 2. On the General page, provide the following information:
  - **Job Name** This is a meaningful name for the job that indicates its function to others.
  - **Job Owner** By default, this is the job creator. The owner can execute the job. If you must change which security principal owns a job, change this setting.
  - **Category** This is the type of job. This enables you to organize jobs into folders. You can create new categories and delete existing categories by using the Manage Job Categories dialog box.
  - **Description** This is a description providing information about the job's function.
  - **Enabled** This indicates whether the job is enabled.
- 3. On the Steps page, click New to add a step.
  You can add, remove, and adjust step order by using this page.
- 4. On the Schedules page, either create a new schedule or choose an existing execution schedule for the job.
- 5. On the Alerts page, specify the alerts associated with the job.

- 6. On the Notifications page, shown in Figure 11-10, choose which actions to perform when the job completes. Actions include sending notifications, writing an event to the Windows Application Event Log, and automatically deleting the job.

![](img/59f8a99a90772f125fba7c8bc5614a94_502_0.png)

### FIGURE 11-10 Notification options

- 7. On the Targets page, specify the database instances that are targets for the job. Remote instances must already be configured as target servers.

You can execute the following stored procedures from the msdb databases to create jobs:

- **sp_add_job** Enables you to create jobs
- **sp_add_jobstep** Adds a job step to an existing job
- **sp_add_schedule** Creates a schedule that can be used by any job
- **sp_attach_schedule** Attaches an existing schedule to an existing job
- **sp_add_jobserver** Adds a job to a server

### MORE INFO CREATING JOBS
You can learn more about creating jobs at http://msdn.microsoft.com/en-us/library/ms190268(SQL.110).aspx.

## Monitoring Jobs

You can use the Job Activity Monitor, shown in Figure 11-11, to start and stop jobs, view job properties, and view the history of particular jobs. You can use the Job Activity Monitor to determine which jobs are scheduled to run in the future and whether the job's last execution was successful.

![](img/59f8a99a90772f125fba7c8bc5614a94_503_0.png)

### FIGURE 11-11 Job Activity Monitor

### MORE INFO MONITORING JOBS
You can learn more about monitoring jobs at http://msdn.microsoft.com/en-us/library/ms188272(SQL.110).aspx.

## Managing Operators

Operators represent groups or individuals who can receive notifications from SQL Server Agent. For example, SQL Server Agent can notify an administrator that a job has completed executing through an operator that includes the administrator's email address.

You can use the following methods to transmit notifications to operators:

- **Email** Sends an email message through Database Mail.
- **Pager notification** Sends a message to a pager by using a special email-to-pager gateway. The pager gateway is provided by the pager provider and is usually present on an external network. Support for pager notifications will be removed in a future version of SQL Server.
- **Net send** Uses the net send command by using the Microsoft Windows Messenger service, which is different from the Windows Live Messenger Instant Messaging Client. Support for using net send for notifications will be removed in a future version of SQL Server.

A fail-safe operator is an operator that receives a notification if the designated operator is unavailable. You can configure the fail-safe operator on the Alert System page of the SQL Server Agent Properties dialog box, as shown in Figure 11-12.

![](img/59f8a99a90772f125fba7c8bc5614a94_504_0.png)

### FIGURE 11-12 Fail-safe operator

You can create an operator by executing the sp_add_operator stored procedure from the msdb database. To create an operator by using SQL Server Management Studio, perform the following steps:

- 1. In SQL Server Management Studio, expand the SQL Server Agent node. Right-click the Operators node and then click New Operators.
- 2. In the New Operator dialog box, shown in Figure 11-13, specify the name and address details of the new operator.

![](img/59f8a99a90772f125fba7c8bc5614a94_505_0.png)

### FIGURE 11-13 New Operator dialog box

You can use the Notifications page of the Operator Properties dialog box, shown in Figure 11-14, to view all alerts and jobs that are configured to send notifications to a specific operator. You can also use this page to change how notifications are sent to a particular operator.

![](img/59f8a99a90772f125fba7c8bc5614a94_505_1.png)

### FIGURE 11-14 Operator notifications

## Monitoring Multi-Server Environments

When properly configured, you can use SQL Server Agent to manage jobs across multiple servers. Multi-server environments use master servers and target servers. Target servers report to master servers, and a target server can report to only a single master server. You should use a domain-based account when choosing the SQL Server Agent service account for a multi-server environment. You can use local accounts for the SQL Server Agent service in multi-server configuration only if all instances are hosted on the same computer.

To configure an instance as a master server, perform the following steps:

- 1. In SQL Server Management Studio, right-click SQL Server Agent, choose Multi Server Administration, and then choose Make This A Master.
- 2. On the Master Server Operator page, provide the email address and, if necessary, pager and net send address of the Multi Server Operator.
- 3. On the Target Servers page, shown in Figure 11-15, click Add Connection. Use the Connect To Server dialog box to specify a server to function as a target server. You can configure a server to function as a target server only if Agent XPs is enabled and the SQL Server Agent service is running. If you are not using a Secure Sockets Layer (SSL) certificate, you can disable encryption by configuring the MsxEncryptChannelOptions registry key for the target instance. You can find this key at the following path: \\HKEY_LOCAL_MACHINE\\SOFTWARE\\Microsoft\\Microsoft SQL Server\\<instance_name>\\SQLServerAgent\\.

![](img/59f8a99a90772f125fba7c8bc5614a94_507_0.png)

### FIGURE 11-15 The Target Servers page

- 4. On the Master Server Login Credentials page, ensure that Create A New Login If Necessary And Assign It Rights To The MSX is selected.

> > **NOTE SQL SERVER AGENT SERVICE ACCOUNTS**
> >
> > If you enlist a target server to a master server when the SQL Server Agent service account is not a member of the local Administrators group on the target, you receive an error informing you that "The enlistment operation has failed." You can resolve this error by restarting SQL Server and the SQL Server Agent service. Microsoft does not recommend adding the SQL Server Agent service account to the local Administrators group on the host service.

You can use the sp_msx_enlist stored procedure on a target server to enlist the target server in a master server. If you must switch master servers for a specific target server, you must defect from the original master server before you can enlist in a new master server. If you must change the name of a target server, you must defect prior to performing the name change. You can reenlist the target server after you have changed the name. If you must remove an existing multi-server configuration, you must first defect all target servers. To defect a server, you can right-click SQL Server Agent, choose Multi Server Administration, and then click Defect, or you can use the sp_msx_defect stored procedure on the target server.

> > **MORE INFO CONFIGURING MULTI-SERVER ENVIRONMENTS**
> >
> > You can learn more about configuring multi-server environments at http://msdn.microsoft.com/en-us/library/ms191305(SQL.110).aspx.
