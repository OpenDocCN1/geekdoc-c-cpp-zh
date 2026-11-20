+   - SQL-C\AlwaysOn uses the automatic failover mode.
+   - SQL-D\AlwaysOn is a Readable Secondary.

+   2. Perform manual failover from the primary to the replica instance.

# Lesson Summary

+   - The AlwaysOn Availability Groups feature is an alternative to database mirroring.
+   - Availability groups are supported in production on SQL Server 2012 Enterprise edition only.
+   - An AlwaysOn availability group can have one primary and four secondary replicas.
+   - You must create mirroring endpoints either before or during the availability group creation process.
+   - An availability group replica can contain multiple databases.
+   - You can configure secondary replicas to be available to read-only queries.
+   - Failover occurs on a per-replica basis.
+   - Synchronous-commit mode involves higher transaction latency but allows manual and automatic failover.
+   - Asynchronous-commit mode minimizes transaction latency, is suitable for geographically dispersed clusters, but only supports forced failover.
+   - You can perform availability group failover by using SQL Server Management Studio, the ALTER AVAILABILITY GROUP Transact-SQL statement, or the Switch-SqlAvailabilityGroup PowerShell cmdlet.
+   - You can have only one listener per availability group.

# Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

+   1. Which tool can you use to enable AlwaysOn Availability Groups on a SQL Server 2012 instance?
+   A. SQL Server Management Studio
+   B. SQL Server Installation Center
+   C. SQL Server Configuration Manager
+   D. SQL Server Data Tools

+   2. Which Windows PowerShell cmdlet can you use to perform manual availability group failover?
+   A. Switch-SqlAvailabilityGroup
+   B. New-SqlHadrEndpoint