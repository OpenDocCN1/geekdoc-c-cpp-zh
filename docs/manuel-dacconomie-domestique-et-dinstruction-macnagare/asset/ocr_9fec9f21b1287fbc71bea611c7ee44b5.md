# Lesson Summary

+   - A database must use the full recovery model before it can be mirrored.
+   - Only one principal and one mirror instance can participate in a mirroring session.
+   - High-safety mode, also known as synchronous mode, commits transactions when they are synchronized on both partners. This mode has higher transaction latency.
+   - High-performance mode, also known as asynchronous mode, has lower transaction latency because transactions are committed before partner synchronization. This mode can lead to data loss if the principal fails.
+   - The principal, mirror, and witness instance must be running the same version of SQL Server when configuring a new mirroring session.
+   - If the SQL Server service is not associated with a domain-based account but a local account or virtual account, you must configure certificate-based authentication.
+   - Automatic failover is possible only if the mirroring session is in high-safety mode with a witness.

# Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

+   1. You are preparing an instance that will function as a mirror server. You must restore a backup of the database that will be mirrored to this instance. Which of the following restoration options must you use when performing this operation?
+   A. WITH RECOVERY
+   B. WITH NORECOVERY
+   C. WITH STANDBY
+   D. WITH KEEP_REPLICATION

+   2. In which of the following situations must you use certificate-based authentication when configuring database mirroring?
+   A. SQL Server Agent service accounts are members of an Active Directory domain.
+   B. You are configuring a witness server on a Server Core–host operating system.
+   C. SQL Server Agent service accounts are managed service accounts.
+   D. SQL Server Agent service accounts are virtual accounts.

+   3. Which of the following editions of SQL Server 2012 support high-performance mode for database mirroring?
+   A. Web edition
+   B. Standard edition