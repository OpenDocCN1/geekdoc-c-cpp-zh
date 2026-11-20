6. On the Notifications page, shown in Figure 11-10, choose which actions to perform when the job completes. Actions include sending notifications, writing an event to the Windows Application Event Log, and automatically deleting the job.

![](bbox=[0.19, 0.13, 0.67, 0.47])

# FIGURE 11-10 Notification options

7. On the Targets page, specify the database instances that are targets for the job. Remote instances must already be configured as target servers.

You can execute the following stored procedures from the msdb databases to create jobs:

+   - **sp_add_job** Enables you to create jobs
+   - **sp_add_jobstep** Adds a job step to an existing job
+   - **sp_add_schedule** Creates a schedule that can be used by any job
+   - **sp_attach_schedule** Attaches an existing schedule to an existing job
+   - **sp_add_jobserver** Adds a job to a server

**MORE INFO CREATING JOBS**
You can learn more about creating jobs at http://msdn.microsoft.com/en-us/library/ms190268(SQL.110).aspx.