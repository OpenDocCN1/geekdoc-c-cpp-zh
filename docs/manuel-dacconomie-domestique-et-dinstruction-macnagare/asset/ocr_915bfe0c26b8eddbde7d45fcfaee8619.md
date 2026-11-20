+   5. Use Transact-SQL to create a contained database user that uses SQL authentication. The username should be *contained_user_c* and the password should be set to *Pa$$w0rd*.

# Lesson Summary

+   - In uncontained databases, database user accounts map to existing SQL logins.
+   - In contained databases, database user accounts do not need to map to existing SQL logins.
+   - Orphaned users are users in uncontained databases in which there is no corresponding SQL Server login.
+   - There are nine fixed database-level roles. You cannot alter the permissions assigned to these roles.
+   - You can create flexible database-level roles and assign custom permissions to these roles so you can be more specific with the assignment of permissions rather than using the more general fixed database-level roles.
+   - An application role is a special role used by an application to access a database. Application roles are secured by passwords.

# Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

+   1. You have created a database instance security principal that maps to a domain-based user account. Which of the following should you create at the database level so that you can grant the database instance security principal the appropriate privileges to create and drop tables in the database?
+   A. Login
+   B. Server role
+   C. Credential
+   D. User

+   2. You want to create a security principal at the database level, add existing database users to this security principal, and assign permissions to it. Which of the following Transact-SQL statements would you use to accomplish this goal?
+   A. CREATE ROLE
+   B. CREATE SERVER ROLE
+   C. ALTER ROLE
+   D. ALTER SERVER ROLE