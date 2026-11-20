B. Incorrect. You do not need to configure the audit privilege use policy when using SQL Server audit.

C. Correct. You must configure this policy when configuring SQL Server audit.

D. Incorrect. The service account does not need to manage this log; it needs only to be able to write events to this log. You do not need to add the service account to this policy.

QUESTION 3 Correct Answer: B

A. Incorrect. The ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] statement configures auditing for changes to auditing at the instance level.

B. Correct. The ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] statement configures auditing for backup and restore operations at the instance level.

C. Incorrect. The ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] statement configures auditing for backup and restore operations at the instance level.

D. Incorrect. The ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] statement configures auditing for changes to auditing at the database level.

QUESTION 4 Correct Answer: B

A. Incorrect. This statement drops the database change group audit action type from the INSTANCE_SPEC server audit specification. This audit action group records the creation, modification, and deletion of databases.

B. Correct. This statement drops the user change password group audit action type from the DATABASE_SPEC audit specification. This audit action group records password change events on contained databases.

C. Incorrect. This statement drops the database logout group audit action type from the INSTANCE_SPEC server audit specification. This audit action group records the logouts of contained database users.

D. Incorrect. This statement drops the successful database authentication group audit action type from the DATABASE_SPEC audit specification. This audit action group records successful contained database user logins.

QUESTION 5 Correct Answer: A

A. Correct. Line 04 configures the queue delay. This is the maximum amount of time in milliseconds that can pass before audit actions must be processed. Modify this line to accomplish your goal.

B. Incorrect. Line 02 specifies where audit events are written. You would modify this line if you wanted events written to the Security log.

C. Incorrect. Line 05 determines what happens to the Database Engine instance if an audit event cannot be written.

D. Incorrect. Line 01 specifies the name of the server audit.