+   C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (BACKUP_RESTORE_GROUP)

+   D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (AUDIT_CHANGE_GROUP)

# QUESTION 15

You have enabled contained authentication on a database. You want to track failed logins for database users. Which of the following audit action groups should you add to an existing database audit specification to accomplish this goal?

+   A. FAILED_DATABASE_AUTHENTICATION_GROUP

+   B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP

+   C. DBCC_GROUP

+   D. DATABASE_OWNERSHIP_CHANGE_GROUP

# QUESTION 16

You want to track changes to the membership of fixed server roles. Which of the following audit action groups should you configure as part of a server audit specification?

+   A. DATABASE_ROLE_MEMBER_CHANGE_GROUP

+   B. SERVER_ROLE_MEMBER_CHANGE_GROUP

+   C. SERVER_PRINCIPAL_CHANGE_GROUP

+   D. DATABASE_PRINCIPAL_CHANGE_GROUP

# QUESTION 17

You configure a server audit specification to include the SERVER_PRINCIPAL_CHANGE_GROUP audit action group. Which of the following events will be recorded due to the inclusion of this audit action group in the server audit specification? (Choose all that apply.)

+   A. Use of the CREATE LOGIN statement

+   B. Use of the CREATE USER statement

+   C. Use of the CREATE SERVER ROLE statement

+   D. Use of the CREATE ROLE statement

# QUESTION 18

You execute the case study code. After reviewing the audit logs, you determine that you no longer want to audit successful contained database user authentication. Which of the following statements should you execute to modify SQL Server auditing so these events are no longer audited?

+   A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_CHANGE_GROUP)

+   B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (USER_CHANGE_PASSWORD_GROUP)