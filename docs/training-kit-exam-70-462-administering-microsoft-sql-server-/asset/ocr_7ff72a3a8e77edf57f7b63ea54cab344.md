information, which of the following statements will provide the greatest reduction in
the amount of space required to store data for the STUDENTS table?
A. ALTER TABLE STUDENTS REBUILD WITH (DATA_COMPRESSION=ROW)
B. ALTER TABLE STUDENTS REBUILD WITH (DATA_COMPRESSION=PAGE)
C. ALTER INDEX IDX1 ON STUDENTS REBUILD PARTITION ALL WITH
(DATA_COMPRESSION=ROW)
D. ALTER INDEX IDX1 ON STUDENTS REBUILD PARTITION ALL WITH
(DATA_COMPRESSION=PAGE)

3. Which of the following must you do before enabling Transparent Data Encryption for a
database? (Each correct answer presents part of the complete solution. Choose three.)
A. Create a master encryption key.
B. Create a certificate.
C. Create a database encryption key.
D. Enable page-level compression.

4. Which command would you run if you wanted to check the physical and logical integ-
rity of all objects within a specific database?
A. DBCC CHECKFILEGROUP
B. DBCC CHECKDB
C. DBCC SQLPERF
D. DBCC SHRINKDATABASE

# Case Scenarios

In the following case scenarios, apply what you have learned about configuring additional
SQL Server components and managing and configuring databases. You can find answers to
these questions in the “Answers” section at the end of this chapter.

# Case Scenario 1: Configuring FILESTREAM and FileTable

You have recently deployed SQL Server 2012 on a server named SYDNEY-DB. You want to use
this server to store a large number of image files, most of which are between 10 MB and 20
MB in size. In view of this goal, you want to configure the default instance on SQL Server-DB to
support FILESTREAM. You also want to configure FileTables to simplify the process of adding
image files to the database. With this information in mind, answer the following:

+   1. What general steps must you take to enable FILESTREAM on the default instance of
+   server SYDNEY-DB?

+   2. After FILESTREAM is enabled on the default instance of server SYDNEY-DB, what gen-
+   eral steps must you take to create a FileTable?