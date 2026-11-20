# Monitoring Jobs

You can use the Job Activity Monitor, shown in Figure 11-11, to start and stop jobs, view job properties, and view the history of particular jobs. You can use the Job Activity Monitor to determine which jobs are scheduled to run in the future and whether the job's last execution was successful.

![](bbox=[0.166, 0.175, 0.663, 0.523])

FIGURE 11-11 Job Activity Monitor

MORE INFO MONITORING JOBS
You can learn more about monitoring jobs at http://msdn.microsoft.com/en-us/library /ms188272(SQL.110).aspx.

# Managing Operators

Operators represent groups or individuals who can receive notifications from SQL Server Agent. For example, SQL Server Agent can notify an administrator that a job has completed executing through an operator that includes the administrator's email address.

You can use the following methods to transmit notifications to operators:

+   - **Email** Sends an email message through Database Mail.
+   - **Pager notification** Sends a message to a pager by using a special email-to-pager gateway. The pager gateway is provided by the pager provider and is usually present on an external network. Support for pager notifications will be removed in a future version of SQL Server.