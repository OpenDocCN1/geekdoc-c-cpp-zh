
## Case Study 3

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
12 CREATE DATABASE AUDIT SPECIFICATION [DATABASE_SPEC]
13 FOR SERVER AUDIT [INSTANCE_AUDIT]
14 ADD (USER_CHANGE_PASSWORD_GROUP)
15 ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC]
16 ADD (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)
```

## Questions

Answer the following questions to test your knowledge of the information in this case study. Refer to the code sample as necessary. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

### QUESTION 13

After executing the case study code, you want to add two users to the Beta-Role role. Which of the following statements or stored procedures could you use to accomplish this goal? (Choose all that apply.)

- A. ALTER ROLE
- B. sp_addrolemember
- C. CREATE ROLE
- D. ALTER SERVER ROLE

### QUESTION 14

Which statement would you use to modify the membership of the Modify_Databases role?

- A. CREATE ROLE
- B. ALTER ROLE
- C. ALTER SERVER ROLE
- D. CREATE SERVER ROLE

### QUESTION 15

Which of the following principals could you add to the Beta-Role role? (Choose all that apply.)

- A. TableCreator
- B. ModifyDatabases
- C. contoso\Account_Two
- D. sql_user_a

### QUESTION 16

Which of the following principals could you add to the Modify_Databases role? (Choose all that apply.)

- A. sql_user_a
- B. TableCreator
- C. sql_user_e
- D. Beta-Role

### QUESTION 17

Which of the following statements would you use to assign the ALTER ANY LOGIN statement to the Modify_Databases role?

- A. ALTER SERVER ROLE
- B. GRANT
- C. DENY
- D. REVOKE

### QUESTION 18

You want to remove the DENY INSERT ON permission assigned to the Beta-Role role on line 28. Which statement would you use to accomplish this goal?

- A. ALTER ROLE
- B. GRANT
- C. DENY
- D. REVOKE

### QUESTION 19

You have created a new role named Role_Beta by using the CREATE SERVER ROLE statement. Members of this role should be able to unlock locked SQL Server logins. Which of the following statements would you use to assign the appropriate permission?

- A. GRANT ALTER ANY CREDENTIAL TO Role_Beta
- B. GRANT ALTER ANY LOGIN TO Role_Beta
- C. DENY ALTER ANY CREDENTIAL TO Role_Beta
- D. REVOKE ALTER ANY CREDENTIAL TO Role_Beta

### QUESTION 20

You want to create a database role that enables users to view data in a table but not to modify that data, remove that data, or insert new data. Which of the following database-level permissions should you assign to this database role on the table?

- A. ALTER
- B. SELECT
- C. INSERT
- D. DELETE

### QUESTION 1

Which line of code would you change if you wanted events to be written to the Security log?

- A. 04
- B. 02
- C. 05
- D. 01

### QUESTION 2

If you are using a domain account for the SQL Server service account, which of the following must you ensure prior to configuring audit events to be written to the Security log? (Choose all that apply.)

- A. Add the service account to the Generate Security Audits policy.
- B. Configure the Audit Privilege Use policy for Success and Failure.
- C. Configure the Audit Object Access policy for Success and Failure.
- D. Add the service account to the Manage Auditing And Security Log policy.

### QUESTION 3

After executing the case study code, you determine that you want to audit backup and restore operations at the instance level. Which of the following statements would you execute to accomplish this goal?

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (AUDIT_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (AUDIT_CHANGE_GROUP)

### QUESTION 4

You execute the statements in the case study code. You then determine that you do not want to audit password change events on contained databases. Which of the following Transact-SQL statements should you execute to modify the appropriate audit specification so these events are no longer audited?

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (USER_CHANGE_PASSWORD_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_LOGOUT_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)

### QUESTION 5

Which line of code would you modify if you wanted to increase the amount of time that elapses before audit actions must be processed?

- A. 04
- B. 02
- C. 05
- D. 01

### QUESTION 6

You start SQL Server Management Studio, connect to an instance, and run the case study code. In which database is the database audit specification created?

- A. master
- B. model
- C. msdb
- D. tempdb

### QUESTION 7

After executing the statements in the case study code, you want to configure additional auditing at the database level. Specifically, you want to audit changes to auditing settings. Which of the following statements would you execute to accomplish this goal?

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (AUDIT_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (AUDIT_CHANGE_GROUP)

### QUESTION 8

You want to audit the use of DBCC commands on a specific database. Which of the following audit action groups should you add to a database audit specification?

- A. FAILED_DATABASE_AUTHENTICATION_GROUP
- B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP
- C. DBCC_GROUP
- D. DATABASE_OWNERSHIP_CHANGE_GROUP

### QUESTION 9

You run the statements in the case study code. After reviewing the audit logs, you determine that you no longer want to audit logout events for contained database users. Which of the following statements should you execute to accomplish this goal?

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (USER_CHANGE_PASSWORD_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_LOGOUT_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)

### QUESTION 10

The Database Engine instance is configured to shut down on audit failure. Recovery involves starting the Database Engine instance in a special mode. You want to allow the Database Engine instance to continue running if there is an auditing failure. Which line of code would you change in the case study code to accomplish this goal?

- A. 04
- B. 02
- C. 05
- D. 01

### QUESTION 11

You want to audit changes to database ownership for a specific database. Which of the following audit action groups should you add to a database audit specification?

- A. FAILED_DATABASE_AUTHENTICATION_GROUP
- B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP
- C. DBCC_GROUP
- D. DATABASE_OWNERSHIP_CHANGE_GROUP

### QUESTION 12

You configure a server audit specification to include the DATABASE_PRINCIPAL_CHANGE_GROUP audit action group. Which of the following events will be recorded due to the inclusion of this audit action group in a database audit specification? (Choose all that apply.)

- A. Use of the CREATE LOGIN statement
- B. Use of the CREATE USER statement
- C. Use of the CREATE SERVER ROLE statement
- D. Use of the CREATE ROLE statement

### QUESTION 13

You execute the case study code. After reviewing the audit logs, you determine that you no longer want to audit database creation, modification, or deletion events. Which of the following statements would you execute to accomplish this goal?

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (USER_CHANGE_PASSWORD_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_LOGOUT_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)

### QUESTION 14

After executing the statements in the case study code, you want to configure additional auditing at the instance level. You want to track changes made to auditing settings. Which of the following statements would you execute to accomplish this goal?

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (AUDIT_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (BACKUP_RESTORE_GROUP)
