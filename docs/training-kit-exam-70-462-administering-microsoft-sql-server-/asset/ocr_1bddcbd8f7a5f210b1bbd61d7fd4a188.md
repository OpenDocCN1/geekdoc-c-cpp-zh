+   B. Incorrect. You cannot use the sys.database_permissions catalog view to determine which authentication type a database principal uses.
+   C. Incorrect. You cannot use the sys.server_principals catalog view to determine which authentication type a database principal uses.
+   D. Incorrect. You cannot use the sys.sql_logins catalog view to determine which authentication type a database principal uses.

# Lesson 3

+   1. Correct Answers: A and C
+   A. Correct. If you want to use the local Security log as a target, you must add the SQL Server service account to the Generate Security Audits policy.
+   B. Incorrect. You must add the SQL Server service account, not the agent account, to this policy.
+   C. Correct. You must enable success and failure audits on the audit object access policy when using the local Security log as a target.
+   D. Incorrect. You must enable success and failure audits for the Audit Object Access policy but not the Audit Privilege Use policy when using the Security log as a target.

+   2. Correct Answer: A
+   A. Correct. Only the Enterprise edition of SQL Server 2012 supports database-level audits in a production environment.
+   B. Incorrect. The Business Intelligence edition of SQL Server 2012 does not support database-level audits in a production environment.
+   C. Incorrect. The Standard edition of SQL Server 2012 does not support database-level audits in a production environment.
+   D. Incorrect. The Web edition of SQL Server 2012 does not support database-level audits in a production environment.

+   3. Correct Answers: B and C
+   A. Incorrect. Restarting the Agent service will not enable you to resolve server audit issues when an audit failure has caused shutdown.
+   B. Correct. You can restart the Database Engine by using the -f option so that you can resolve server audit issues when an audit failure has caused shutdown.
+   C. Correct. You can restart the Database Engine in single-user mode to resolve server audit issues when an audit failure has caused shutdown.
+   D. Incorrect. Restarting the browser service will not enable you to resolve server audit issues when an audit failure has caused shutdown.