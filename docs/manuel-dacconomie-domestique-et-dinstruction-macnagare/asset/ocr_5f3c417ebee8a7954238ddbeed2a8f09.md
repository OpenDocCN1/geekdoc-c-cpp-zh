Microsoft does not recommend configuring Auto Shrink and Auto Close on databases, especially on the model database. Auto Shrink will cause fragmentation issues unless a database is read-only, and Auto Close will cause performance issues in medium and heavy load scenarios.

# Lesson Summary

+   - You can configure instance-level settings such as fill factor, minimum memory use, maximum memory use, processor, and I/O affinity through the Server Properties dialog box.
+   - You can use the sp_configure stored procedure to configure minimum server memory, maximum server memory, fill factor, and I/O affinity. You can configure processor affinity by using sp_configure, although ALTER SERVER CONFIGURATION is the preferred method.
+   - Processor affinity ties an instance to specific processors rather than to all processors on the host server.
+   - A maximum memory strategy assigns each instance a maximum amount of memory. A minimum memory strategy assigns each instance a minimum amount of memory and allows instances to use available extra free memory as necessary.
+   - The model database serves as a template for all new databases. Use the ALTER DATABASE statement to modify the model database.
+   - MSDTC is required when transactions run across multiple servers. You should configure it as a cluster resource prior to installing the Database Engine on a cluster.
+   - Database Mail enables an instance to send email messages. You can enable Database Mail by using the sp_configure stored procedure.

# Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

+   1. You have recently removed a SQL 2012 Database Engine instance from a computer running the Windows Server 2008 R2 operating system. Prior to the removal of the instance, you had configured affinity so that the default instance used CPU 0 and 1 and the second instance used CPU 2 and 3. You want to ensure that the default instance can use all processors available to the host. Which of the following commands would you use to accomplish this goal?