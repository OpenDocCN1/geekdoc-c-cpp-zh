# Case Scenarios

In the following case scenarios, you apply what you have learned about SQL Server Agent and backup and restore options. You can find answers to these questions in the “Answers” section at the end of this chapter.

# Case Scenario 1: SQL Server Agent at Contoso

You are configuring automation at Contoso. Over the next week, a developer will be performing maintenance on the Hovercraft database. You have a number of alerts configured that trigger specific jobs and don’t want these jobs running while maintenance is being performed on the database. You’ve also been investigating running a Windows PowerShell script on a regular basis to perform system maintenance tasks. This Windows PowerShell script should run only if the results of a Transact-SQL query are successful. Finally, you want to ensure that your colleague, Kim, is contacted if other operators are unavailable. With these facts in mind, answer the following questions:

+   1. How can you ensure that the Windows PowerShell script runs only after the Transact-SQL statement executes successfully?
+   
+   2. How can you ensure that alerts are not triggered for the next week but can be triggered after the maintenance is complete?
+   
+   3. How can you ensure that Kim is contacted if other operators are not available?

# Case Scenario 2: Fabrikam Backup Strategy

You are developing a backup strategy at Fabrikam, which uses AlwaysOn Availability Groups as a high-availability solution. A large number of user databases are hosted on servers that are not members of availability groups. You have the following requirements:

+   ■ Backups should be taken of secondary instances for the Victoria availability group only.
+   
+   ■ You want to create a backup device named file_backup on each server that uses the local file e:\store\file_backup.bak.
+   
+   ■ You should be able to perform a point-in-time recovery on any user database at Fabrikam.

With these facts in mind, answer the following questions:

+   1. Which command should you issue to configure the Victoria availability group so that backups are taken only on the appropriate replicas?
+   
+   2. Which command should you issue to create the appropriate backup device on each server?
+   
+   3. Which recovery model should all the databases at Fabrikam use?