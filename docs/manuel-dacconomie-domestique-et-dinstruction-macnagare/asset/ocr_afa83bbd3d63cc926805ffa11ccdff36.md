+   C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD
+   (BACKUP_RESTORE_GROUP)
+   
+   D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD
+   (AUDIT_CHANGE_GROUP)

# QUESTION 8

You want to audit the use of DBCC commands on a specific database. Which of the following audit action groups should you add to a database audit specification?

+   A. FAILED_DATABASE_AUTHENTICATION_GROUP
+   B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP
+   C. DBCC_GROUP
+   D. DATABASE_OWNERSHIP_CHANGE_GROUP

# QUESTION 9

You run the statements in the case study code. After reviewing the audit logs, you determine that you no longer want to audit logout events for contained database users. Which of the following statements should you execute to accomplish this goal?

+   A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP
+   (DATABASE_CHANGE_GROUP)
+   B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP
+   (USER_CHANGE_PASSWORD_GROUP)
+   C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP
+   (DATABASE_LOGOUT_GROUP)
+   D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP
+   (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)

# QUESTION 10

The Database Engine instance is configured to shut down on audit failure. Recovery involves starting the Database Engine instance in a special mode. You want to allow the Database Engine instance to continue running if there is an auditing failure. Which line of code would you change in the case study code to accomplish this goal?

+   A. 04
+   B. 02
+   C. 05
+   D. 01