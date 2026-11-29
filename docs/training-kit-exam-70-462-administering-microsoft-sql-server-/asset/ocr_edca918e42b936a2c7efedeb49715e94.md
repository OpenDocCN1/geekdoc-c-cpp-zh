```
26 RECONFIGURE;
27 GO
28 USE [master]
29 ALTER DATABASE [Litware2012] SET CONTAINMENT = PARTIAL
30 GO
31 ALTER DATABASE [Litware2012]
32 CREATE USER contained user WITH PASSWORD = 'Pa$$w0rd';
33 USE master;
34 GO
35 CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'Pa$$w0rd';
36 GO
37 CREATE CERTIFICATE ServerCertificate WITH SUBJECT = 'Server Certificate';
38 GO
39 USE [LitWare2012];
40 GO
41 CREATE DATABASE ENCRYPTION KEY
42 WITH ALGORITHM = AES_128
43 ENCRYPTION BY SERVER CERTIFICATE ServerCertificate;
44 GO
45 ALTER DATABASE Litware2012
46 SET ENCRYPTION ON;
47 GO
```

# Questions

Answer the following questions to test your knowledge of the information in this case study. Refer to the code sample as necessary. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

# QUESTION 1

Prior to which line of code is it necessary to reconfigure and restart the Microsoft SQL Server service?

+   A. 01
+   B. 03
+   C. 13
+   D. 09

# QUESTION 2

Which tool would you use to enable FILESTREAM on the SQL Server service?

+   A. SQL Server Management Studio
+   B. SQL Server Installation Center
+   C. SQL Server Configuration Manager
+   D. SQL Server Profiler