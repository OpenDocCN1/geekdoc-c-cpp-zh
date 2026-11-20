# QUESTION 18 Correct Answer: D

A. Incorrect. You use the ALTER ROLE statement to modify the membership of a role. You cannot use this statement to revoke an assigned permission.

B. Incorrect. You cannot use the GRANT permission to revoke an assigned permission.

C. Incorrect. You cannot use the DENY statement to revoke an assigned permission.

D. Correct. You use the REVOKE statement to revoke an assigned permission.

# QUESTION 19 Correct Answer: B

A. Incorrect. Executing the GRANT ALTER ANY CREDENTIAL statement enables you to alter credentials rather than logins.

B. Correct. Executing the GRANT ALTER ANY LOGIN statement enables members of this role to unlock locked SQL Server logins.

C. Incorrect. Executing the GRANT ALTER ANY LOGIN TO Role_Beta statement enables members of the role to unlock locked SQL Server logins. The DENY ALTER ANY CREDENTIAL statement blocks the modification of credentials.

D. Incorrect. Executing the GRANT ALTER ANY LOGIN TO Role_Beta statement enables members of the role to unlock locked SQL Server logins. The REVOKE ALTER ANY CREDENTIAL statement revokes the ability to modify credentials.

# QUESTION 20 Correct Answer: B

A. Incorrect. The ALTER permission allows data to be modified in the securable.

B. Correct. The SELECT permission allows data to be read but not modified on the securable, in this case a table, on which the permission is applied.

C. Incorrect. The INSERT permission allows data to be inserted into the securable.

D. Incorrect. The DELETE permission allows the securable to be deleted.

# Case Study 3

# QUESTION 1 Correct Answer: B

A. Incorrect. Line 04 configures the queue delay. This is the maximum amount of time in milliseconds that can pass before audit actions must be processed.

B. Correct. Line 02 specifies where audit events are written. You would modify this line if you wanted events written to the Security log.

C. Incorrect. Line 05 determines what happens to the Database Engine instance if an audit event cannot be written.

D. Incorrect. Line 01 specifies the name of the server audit.

# QUESTION 2 Correct Answers: A and C

A. Correct. The service account must be added to the Generate Security Audits policy if the Security log is used as a destination for SQL Server audit events.