

D. Incorrect. The ALTER SERVER ROLE statement enables you to modify membership of a server role. You cannot use this statement to modify the membership of a database-level role.

### QUESTION 14 Correct Answer: C

- A. Incorrect. You use the CREATE ROLE statement to create new database roles. You cannot use this statement to modify the membership of an existing server-level role.
- B. Incorrect. You use the ALTER SERVER ROLE statement to modify the membership of a database role. You cannot use this statement to modify the membership of an existing server-level role.
- C. Correct. You use the ALTER SERVER ROLE statement to modify the membership of an existing server-level role.
- D. Incorrect. You use the CREATE SERVER ROLE statement to create new server-level roles. You cannot use this statement to modify the membership of an existing server-level role.

### QUESTION 15 Correct Answers: A and B

- A. Correct. You can add a flexible database role to another flexible database role.
- B. Correct. You can add a flexible database role to another flexible database role.
- C. Incorrect. There is no user in the AdventureWorks2012 database that maps to the contoso\Account_Two login.
- D. Incorrect. There is no user in the AdventureWorks2012 database that maps to the sql_user_a login.

### QUESTION 16 Correct Answers: A and C

- A. Correct. You can add a server login to a database-level role.
- B. Incorrect. You cannot add a database-level role to a server-level role.
- C. Correct. You can add a server login to a database-level role.
- D. Incorrect. You cannot add a database-level role to a server-level role.

### QUESTION 17 Correct Answer: B

- A. Incorrect. Use the ALTER SERVER ROLE statement to modify the membership of a server role.
- B. Correct. Use the GRANT ALTER ANY LOGIN TO Modify_Databases statement to grant this permission to this server-level role.
- C. Incorrect. The DENY statement blocks use of a particular permission. You must use the GRANT statement.
- D. Incorrect. The REVOKE statement revokes an existing permission. You must use the GRANT statement.

### QUESTION 18 Correct Answer: D

- A. Incorrect. You use the ALTER ROLE statement to modify the membership of a role. You cannot use this statement to revoke an assigned permission.
- B. Incorrect. You cannot use the GRANT permission to revoke an assigned permission.
- C. Incorrect. You cannot use the DENY statement to revoke an assigned permission.
- D. Correct. You use the REVOKE statement to revoke an assigned permission.

### QUESTION 19 Correct Answer: B

- A. Incorrect. Executing the GRANT ALTER ANY CREDENTIAL statement enables you to alter credentials rather than logins.
- B. Correct. Executing the GRANT ALTER ANY LOGIN statement enables members of this role to unlock locked SQL Server logins.
- C. Incorrect. Executing the GRANT ALTER ANY LOGIN TO Role_Beta statement enables members of the role to unlock locked SQL Server logins. The DENY ALTER ANY CREDENTIAL statement blocks the modification of credentials.
- D. Incorrect. Executing the GRANT ALTER ANY LOGIN TO Role_Beta statement enables members of the role to unlock locked SQL Server logins. The REVOKE ALTER ANY CREDENTIAL statement revokes the ability to modify credentials.

### QUESTION 20 Correct Answer: B

- A. Incorrect. The ALTER permission allows data to be modified in the securable.
- B. Correct. The SELECT permission allows data to be read but not modified on the securable, in this case a table, on which the permission is applied.
- C. Incorrect. The INSERT permission allows data to be inserted into the securable.
- D. Incorrect. The DELETE permission allows the securable to be deleted.

## Case Study 3

### QUESTION 1 Correct Answer: B

- A. Incorrect. Line 04 configures the queue delay. This is the maximum amount of time in milliseconds that can pass before audit actions must be processed.
- B. Correct. Line 02 specifies where audit events are written. You would modify this line if you wanted events written to the Security log.
- C. Incorrect. Line 05 determines what happens to the Database Engine instance if an audit event cannot be written.
- D. Incorrect. Line 01 specifies the name of the server audit.

### QUESTION 2 Correct Answers: A and C

- A. Correct. The service account must be added to the Generate Security Audits policy if the Security log is used as a destination for SQL Server audit events.
- B. Incorrect. You do not need to configure the audit privilege use policy when using SQL Server audit.
- C. Correct. You must configure this policy when configuring SQL Server audit.
- D. Incorrect. The service account does not need to manage this log; it needs only to be able to write events to this log. You do not need to add the service account to this policy.

### QUESTION 3 Correct Answer: B

- A. Incorrect. The ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] statement configures auditing for changes to auditing at the instance level.
- B. Correct. The ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] statement configures auditing for backup and restore operations at the instance level.
- C. Incorrect. The ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] statement configures auditing for backup and restore operations at the instance level.
- D. Incorrect. The ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] statement configures auditing for changes to auditing at the database level.

### QUESTION 4 Correct Answer: B

- A. Incorrect. This statement drops the database change group audit action type from the INSTANCE_SPEC server audit specification. This audit action group records the creation, modification, and deletion of databases.
- B. Correct. This statement drops the user change password group audit action type from the DATABASE_SPEC audit specification. This audit action group records password change events on contained databases.
- C. Incorrect. This statement drops the database logout group audit action type from the INSTANCE_SPEC server audit specification. This audit action group records the logouts of contained database users.
- D. Incorrect. This statement drops the successful database authentication group audit action type from the DATABASE_SPEC audit specification. This audit action group records successful contained database user logins.

### QUESTION 5 Correct Answer: A

- A. Correct. Line 04 configures the queue delay. This is the maximum amount of time in milliseconds that can pass before audit actions must be processed. Modify this line to accomplish your goal.
- B. Incorrect. Line 02 specifies where audit events are written. You would modify this line if you wanted events written to the Security log.
- C. Incorrect. Line 05 determines what happens to the Database Engine instance if an audit event cannot be written.
- D. Incorrect. Line 01 specifies the name of the server audit.

### QUESTION 6 Correct Answer: A

- A. Correct. The case study code does not specify a database in which to create the database audit specification. This means that the database audit specification will be created in the master database.
- B. Incorrect. Because no database is specified, the database audit specification is created in the master database. This database audit specification is not created in the model database.
- C. Incorrect. Because no database is specified, the database audit specification is created in the master database. This database audit specification is not created in the msdb database.
- D. Incorrect. Because no database is specified, the database audit specification is created in the master database. This database audit specification is not created in the tempdb database.

### QUESTION 7 Correct Answer: D

- A. Incorrect. This statement configures auditing for changes to auditing at the instance level.
- B. Incorrect. This statement configures auditing for backup and restore operations at the instance level.
- C. Incorrect. This statement configures auditing for backup and restore operations at the database level.
- D. Correct. This statement configures auditing for changes to auditing at the database level.

### QUESTION 8 Correct Answer: C

- A. Incorrect. Auditing the FAILED_DATABASE_AUTHENTICATION_GROUP action group means that failed contained database user logins are recorded.
- B. Incorrect. Auditing the DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP action group means that changes to database object ownership are recorded.
- C. Correct. Auditing the DBCC_GROUP action group means that the use of DBCC commands is recorded.
- D. Incorrect. Auditing the DATABASE_OWNERSHIP_CHANGE_GROUP action group means that changes to database ownership are recorded.

### QUESTION 9 Correct Answer: C

- A. Incorrect. This statement drops the database change group audit action type from the INSTANCE_SPECIFIC server audit specification. This audit action group records the creation, modification, and deletion of databases.
- B. Incorrect. This statement drops the user change password group audit action type from the DATABASE_SPEC audit specification. This audit action group records password change events on contained databases.

