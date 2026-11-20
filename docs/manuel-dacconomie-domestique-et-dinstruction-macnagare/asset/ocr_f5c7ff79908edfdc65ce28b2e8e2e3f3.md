# QUESTION 18

You want to remove the DENY INSERT ON permission assigned to the Beta-Role role on line 28. Which statement would you use to accomplish this goal?

+   A. ALTER ROLE
+   B. GRANT
+   C. DENY
+   D. REVOKE

# QUESTION 19

You have created a new role named Role_Beta by using the CREATE SERVER ROLE statement. Members of this role should be able to unlock locked SQL Server logins. Which of the following statements would you use to assign the appropriate permission?

+   A. GRANT ALTER ANY CREDENTIAL TO Role_Beta
+   B. GRANT ALTER ANY LOGIN TO Role_Beta
+   C. DENY ALTER ANY CREDENTIAL TO Role_Beta
+   D. REVOKE ALTER ANY CREDENTIAL TO Role_Beta

# QUESTION 20

You want to create a database role that enables users to view data in a table but not to modify that data, remove that data, or insert new data. Which of the following database-level permissions should you assign to this database role on the table?

+   A. ALTER
+   B. SELECT
+   C. INSERT
+   D. DELETE

# Case Study 3

You are planning the configuration of server-level and database-level audits. With this in mind, you have prepared the following code:

```
01 CREATE SERVER AUDIT [INSTANCE_AUDIT]
02 TO APPLICATION_LOG
03 WITH
04 ( QUEUE_DELAY = 1000
05 ,ON_FAILURE = SHUTDOWN
06 )
07 CREATE SERVER AUDIT SPECIFICATION [INSTANCE_SPEC]
08 FOR SERVER AUDIT [INSTANCE_AUDIT]
09 ADD (DATABASE_CHANGE_GROUP)
10 ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC]
11 ADD (DATABASE_LOGOUT_GROUP)
```