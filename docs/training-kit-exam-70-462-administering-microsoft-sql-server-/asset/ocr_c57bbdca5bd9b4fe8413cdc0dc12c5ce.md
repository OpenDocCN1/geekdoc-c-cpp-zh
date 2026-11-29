# QUESTION 18

Which of the following statements would you use to make the Tertiary filegroup read-only?

+   - A. ALTER DATABASE
+   - B. ALTER ENDPOINT
+   - C. ALTER SCHEMA
+   - D. ALTER TABLE

# QUESTION 19

You have executed the code presented in the case scenario, but you want to change the database master key password. Which of the following statements would you use to accomplish this goal?

+   - A. OPEN MASTER KEY
+   - B. ALTER MASTER KEY
+   - C. DROP MASTER KEY
+   - D. CLOSE MASTER KEY

# QUESTION 20

After which line of code is executed against the instance is it possible to create a server certificate?

+   - A. 24
+   - B. 09
+   - C. 30
+   - D. 35

# Case Study 2

You are creating users, logins, and roles to secure the AdventureWorks2012 database. With this in mind, you have developed the following code:

```
01 USE [master]
02 GO
03 CREATE LOGIN "CONTOSO\Account_Two" FROM WINDOWS;
04 CREATE LOGIN "CONTOSO\Group_Two" FROM WINDOWS;
05 CREATE LOGIN sql_user_a WITH PASSWORD = 'Pa$$w0rd';
06 CREATE CERTIFICATE Dan_Bacon
07 WITH SUBJECT = 'Dan Bacon certificate in master database',
08 EXPIRY_DATE = '01/01/2018';
09 CREATE LOGIN Dan_Bacon FROM CERTIFICATE Dan_Bacon;
10 CREATE ASYMMETRIC KEY sql_user_e WITH ALGORITHM = RSA_2048;
11 CREATE LOGIN sql_user_e FROM ASYMMETRIC KEY sql_user_e;
12 ALTER LOGIN sql_user_a DISABLE;
```