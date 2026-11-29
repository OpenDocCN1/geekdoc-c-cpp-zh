This section contains the answers to the lesson review questions and solutions to the case scenarios in this chapter.

# Lesson 1

+   1. Correct Answer: A
+   
+   A. Correct: A security principal must have the ALTER ANY LOGIN permission to be able to create SQL Server logins.
+   
+   B. Incorrect: The ALTER ANY CREDENTIAL permission allows for the creation of credentials rather than logins.
+   
+   C. Incorrect: The ALTER ANY ENDPOINT permission allows for the creation of endpoints rather than logins.
+   
+   D. Incorrect: The ALTER SETTINGS permission allows for the modification of Database Engine settings rather than creation of SQL Server logins.

+   2. Correct Answer: C
+   
+   A. Incorrect: The CREATE LOGIN [Research] WITH PASSWORD = 'Pa$$w0rd' statement creates a SQL-authenticated login rather than one mapped to a domain security group.
+   
+   B. Incorrect: You would use the CREATE USER [Research] WITH PASSWORD = 'Pa$$w0rd' statement to create a contained user rather than a SQL Server login.
+   
+   C. Correct: You use the CREATE LOGIN "CONTOSO\Research" FROM WINDOWS statement to create a SQL Server login that is mapped to the Research security group in the CONTOSO domain.
+   
+   D. Incorrect: You would use the CREATE USER "Contoso\Research" statement to create a contained database user who uses the Research security group in the Contoso domain. This will not create a login that uses this security group at the database-instance level.

+   3. Correct Answer: C
+   
+   A. Incorrect: You should not execute the CREATE LOGIN "SQL-A\Development" FROM WINDOWS statement. This statement will create a Windows-authenticated login based on a local account named Development.
+   
+   B. Incorrect: You should not execute the CREATE USER "SQL-A\Development" statement. This statement creates a contained user based on a local account named Development.
+   
+   C. Correct: You should execute the statement "CREATE LOGIN [Development] WITH PASSWORD = 'Pa$$w0rd'" because this will create a SQL Server-authenticated login named Development that uses the password Pa$$w0rd.