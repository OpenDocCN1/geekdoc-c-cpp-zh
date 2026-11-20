
### QUESTION 3

Which line configures the instance so that it supports use by database users who have no corresponding instance login?

- A. 30
- B. 24
- C. 20
- D. 32

### QUESTION 4

Which Transact-SQL statement would you use to back up the database encryption key created on line 35?

- A. BACKUP MASTER KEY
- B. ALTER MASTER KEY
- C. DROP MASTER KEY
- D. CREATE MASTER KEY

### QUESTION 5

Which line of code would you modify if you wanted to increase the database encryption key length to 256 bits?

- A. 35
- B. 37
- C. 42
- D. 46

### QUESTION 6

Which of the following substitutions on line 42 would give you the strongest database encryption key?

- A. WITH ALGORITHM = AES_128
- B. WITH ALGORITHM = AES_192
- C. WITH ALGORITHM = AES_256
- D. WITH ALGORITHM = TRIPLE_DES_3KEY

### QUESTION 7

This code creates a table mapped to a directory on the file system. You can add files to the database by copying them to this directory on the file system. What is the name of this table?

- A. FILESTREAM
- B. FTBLE
- C. FSTRM
- D. DocStore

### QUESTION 8

Which line of code would you alter if you wanted to select a different directory to associate with file tables in the Litware2012 database?

- A. 20
- B. 22
- C. 30
- D. 17

### QUESTION 9

After which line of code are you able to create contained users in the Litware2012 database?

- A. 24
- B. 09
- C. 30
- D. 35

### QUESTION 10

Which of the following statements could you use to create a contained user mapped to the contoso\contained_user_b user in the Litware2012 database after all the code in the case study has been executed?

- A. CREATE USER contained_user_b WITH PASSWORD 'P@ssw0rd';
- B. CREATE LOGIN [contoso\contained_user_b];
- C. CREATE USER [contoso\contained_user_b] FOR LOGIN [contoso\contained_user_b];
- D. CREATE USER [contoso\contained_user_b];

### QUESTION 11

After this statement has been executed, which of the following filegroups are associated with the Litware2012 database? (Choose all that apply.)

- A. Tertiary
- B. Secondary
- C. DocStore
- D. FileStreamFileGroup

### QUESTION 12

Which of the following Transact-SQL statements would you use to remove the Tertiary filegroup?

- A. ALTER DATABASE
- B. ALTER SCHEMA
- C. DROP DATABASE
- D. DROP SCHEMA

### QUESTION 13

After which line of code are you able to create databases that use contained authentication?

- A. 24
- B. 09
- C. 30
- D. 35

### QUESTION 14

After you execute the code in the case study, you create a database named TailspinToys.
Which of the following statements must you execute to apply transparent data encryption to
this new database? (Choose all that apply.)

- A. CREATE MASTER KEY
- B. CREATE CERTIFICATE
- C. CREATE DATABASE ENCRYPTION KEY
- D. ALTER DATABASE

### QUESTION 15

Which of the following Transact-SQL statements would you use to add a file named
newfile.ndf in the c:\DBFILES to the Tertiary filegroup?

- A. ALTER DATABASE
- B. ALTER ENDPOINT
- C. ALTER SCHEMA
- D. ALTER TABLE

### QUESTION 16

Which statement must be executed before it is possible to configure a database hosted on
the instance to use FILESTREAM?

- A. 24
- B. 09
- C. 30
- D. 35

### QUESTION 17

Which line of code would you modify if you wanted to alter the folder that hosts the
FILESTREAM file?

- A. 22
- B. 30
- C. 17
- D. 20

### QUESTION 18

Which of the following statements would you use to make the Tertiary filegroup read-only?

- A. ALTER DATABASE
- B. ALTER ENDPOINT
- C. ALTER SCHEMA
- D. ALTER TABLE

### QUESTION 19

You have executed the code presented in the case scenario, but you want to change the database master key password. Which of the following statements would you use to accomplish this goal?

- A. OPEN MASTER KEY
- B. ALTER MASTER KEY
- C. DROP MASTER KEY
- D. CLOSE MASTER KEY

### QUESTION 20

After which line of code is executed against the instance is it possible to create a server certificate?

- A. 24
- B. 09
- C. 30
- D. 35

## Case Study 2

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
13 DENY CONNECT SQL TO [contoso\Account_Two];
14 ALTER SERVER ROLE serveradmin ADD MEMBER "contoso\Group_Two";
15 CREATE SERVER ROLE ModifyDatabases;
16 GRANT ALTER ANY DATABASE TO ModifyDatabases;
17 CREATE CREDENTIAL RemoteFTP WITH IDENTITY = 'FTP_Login', SECRET = 'Pa$$w0rd';
18 USE [AdventureWorks2012];
19 GO
20 CREATE USER "contoso\Group_Two" FOR LOGIN "contoso\Group_Two";
21 CREATE ROLE TableCreator AUTHORIZATION "contoso\administrator";
22 CREATE ROLE [Alpha-Role] AUTHORIZATION "contoso\administrator";
23 CREATE ROLE [Beta-Role] AUTHORIZATION "contoso\administrator";
24 GRANT CREATE TABLE TO TableCreator;
25 EXEC sp_addrolemember 'TableCreator', "contoso\Account_Two";
26 EXEC sp_addrolemember 'Alpha-Role', [Dan.Bacon]
27 GRANT INSERT ON [Person].[Address] TO [Alpha-Role]
28 DENY INSERT ON [Person].[Address] TO [Beta-Role]
```

### Questions

Answer the following questions to test your knowledge of the information in this case study. Refer to the code sample as necessary. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

### QUESTION 1

Which step must you take prior to creating the Dan Bacon account?

- A. Enable contained database authentication.
- B. Execute the CREATE MASTER KEY statement.
- C. Execute the CREATE CERTIFICATE statement.
- D. Execute the CREATE DATABASE ENCRYPTION KEY statement.

### QUESTION 2

What must you do before executing the CREATE ROLE TableCreator AUTHORIZATION "contoso\administrator" statement? (Choose all that apply)

- A. You must create the "contoso\administrator" user by using the CREATE USER "contoso\administrator" for LOGIN "contoso\administrator" statement.
- B. You must create the "contoso\administrator" login by using the CREATE LOGIN "contoso\administrator" FROM WINDOWS statement.
- C. You must create the login Administrator by using the CREATE LOGIN [Administrator] WITH PASSWORD 'P@ssw0rd' statement.
- D. You must create the user Administrator by using the CREATE USER [Administrator] for LOGIN [Administrator] statement.

### QUESTION 3

Which step must you take before adding Dan Bacon to the Alpha-Role role in line 26?

- A. Create a user for Dan Bacon in the AdventureWorks2012 database.
- B. Create a user for Dan Bacon in the msdb database.
- C. Create a login for Dan Bacon in the msdb database.
- D. Create a login for Dan Bacon in the AdventureWorks2012 database.

### QUESTION 4

Which statement would you use to enable the sql_user_a login?

- A. ALTER LOGIN
- B. DROP LOGIN
- C. ALTER USER
- D. DROP USER

### QUESTION 5

Which line of code would you change if you wanted to ensure that Dan Bacon could not authenticate after the first of January 2017?

- A. 09
- B. 10
- C. 08
- D. 11

### QUESTION 6

Which login authenticates by using an asymmetric key?

- A. contoso\Account_Two
- B. sql_user_a
- C. sql_user_e
- D. Dan_Bacon

### QUESTION 7

After the case study code has been executed, which of the following logins are members of the TableCreator role?

- A. contoso\Account_Two
- B. contoso\Group_Two
- C. sql_user_a
- D. Dan_Bacon

### QUESTION 8

Which of the following logins is disabled after the case study code has been executed?

- A. contoso\Account_Two
- B. sql_user_a
- C. sql_user_e
- D. Dan_Bacon

### QUESTION 9

After executing the code, you determine that one login was inadvertently added to the serveradmin role. Which of the following Transact-SQL statements would you execute to remedy this situation?

- A. sp_addrolemember
- B. DROP ROLE
- C. ALTER ROLE
- D. ALTER SERVER ROLE

### QUESTION 10

Which of the following logins has not been disabled but has been denied the ability to connect to the instance?

- A. contoso\Account_Two
- B. sql_user_a
- C. Dan_Bacon
- D. sql_user_e

### QUESTION 11

You have discovered that the password assigned to the FTP credential is incorrect. Which line of the case study code would you modify to correct this error?

- A. 12
- B. 21
- C. 17
- D. 28

### QUESTION 12

After running the case study code, to which Active Directory group could you add an Active Directory user account to grant access to the instance?

- A. Dan_Bacon
- B. Alpha-Role
- C. contoso\Group_Two
- D. Beta-Role
