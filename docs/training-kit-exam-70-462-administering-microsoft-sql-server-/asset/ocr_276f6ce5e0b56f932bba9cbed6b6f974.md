# 2. Correct Answer: A

A. Correct: You use the CREATE ROLE statement to create a flexible database role. You can add existing database users to a flexible database role and assign permissions to that role.

B. Incorrect: You should not use the CREATE SERVER ROLE statement because this creates a user-defined server role at the instance rather than at the database level.

C. Incorrect: You use the ALTER ROLE statement to rename an existing flexible server role.

D. Incorrect: You use the ALTER SERVER ROLE statement to alter user-defined server roles at the instance rather than at the database level.

# 3. Correct Answer: C

A. Incorrect: The ALTER SERVER ROLE statement enables you to add security principals at the instance level to a user-defined server role rather than to a flexible database role.

B. Correct: The ALTER ROLE statement enables you to change the name of a flexible database role but does not enable you to alter the membership of a flexible database role.

C. Correct: You use the sp_addrolemember stored procedure to add members to a flexible database role.

D. Incorrect: You use the CREATE ROLE statement to create flexible database roles. You can't use this statement to modify the membership of a flexible database role.

# 4. Correct Answer: B

A. Incorrect: You should not add the user to the db_owner role. This role is granted all permissions at the database level.

B. Correct: You should add the user to the db_accessadmin role because this will grant the ability to manage database access for logins without conferring unnecessary privileges.

C. Incorrect: You should not add the user to the db_securityadmin role because members of this role can manage the membership of other roles and can grant themselves almost any privilege at the database level.

D. Incorrect: You should not add the user to the db_ddladmin role because members of this role can run any Data Definition Language (DDL) command in the database.

# 5. Correct Answer: A

A. Correct: You must enable contained database authentication at the instance level before you can create a database that allows database logins that do not map to a SQL Server login.

B. Incorrect: You can use database logins that do not map to a SQL Server login only if contained database authentication is enabled at the instance level.