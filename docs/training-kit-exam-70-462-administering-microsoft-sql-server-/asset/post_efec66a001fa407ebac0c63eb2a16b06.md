
## EXERCISE 3 Manage Transaction Log Files

In this exercise, you manage transaction log files. To complete this exercise, perform the following steps:

- 1. On the default instance on SQL-A, add a file to the transaction log in the WingTipToys2012 database.
- 2. Trigger a transaction log file checkpoint in the WingTipToys2012 database.
- 3. Use the appropriate Transact-SQL code to determine how much free space is available in transaction logs.

## Lesson Summary

- Filegroups are collections of database files that enable you to implement partitioning of tables and indexes.
- Configure the model system database as a template when standardizing databases on an instance.
- Contained databases are databases that have no dependencies on the Database Engine. This makes it easy to move databases between instances and to cloud-based deployments such as SQL Azure.
- Row-level compression modifies data types to reduce the amount of storage space used. Page-level compression uses dictionary compression techniques and provides greater space savings, but at the cost of CPU usage.
- Transparent Data Encryption (TDE) enables you to encrypt an entire database. The database will remain encrypted even when backed up.
- Transaction log truncation depends on the configured recovery model. You can force a checkpoint by using the CHECKPOINT statement.

## Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. Which statement would you use to add a filegroup to an existing database?
  - A. ALTER DATABASE
  - B. CREATE DATABASE
  - C. ALTER TABLE
  - D. CREATE TABLE
- 2. The STUDENTS table contains name, address, and contact information for students at a local college. Columns include Student_Name, DOB, Telephone, Email, Street_Address, Town, State, and Zip Code. IDX1 is an index on the Student_Name column. Given this information, which of the following statements will provide the greatest reduction in the amount of space required to store data for the STUDENTS table?
  - A. ALTER TABLE STUDENTS REBUILD WITH (DATA_COMPRESSION=ROW)
  - B. ALTER TABLE STUDENTS REBUILD WITH (DATA_COMPRESSION=PAGE)
  - C. ALTER INDEX IDX1 ON STUDENTS REBUILD PARTITION ALL WITH (DATA_COMPRESSION=ROW)
  - D. ALTER INDEX IDX1 ON STUDENTS REBUILD PARTITION ALL WITH (DATA_COMPRESSION=PAGE)
- 3. Which of the following must you do before enabling Transparent Data Encryption for a database? (Each correct answer presents part of the complete solution. Choose three.)
  - A. Create a master encryption key.
  - B. Create a certificate.
  - C. Create a database encryption key.
  - D. Enable page-level compression.
- 4. Which command would you run if you wanted to check the physical and logical integrity of all objects within a specific database?
  - A. DBCC CHECKFILEGROUP
  - B. DBCC CHECKDB
  - C. DBCC SQLPERF
  - D. DBCC SHRINKDATABASE

## Case Scenarios

In the following case scenarios, apply what you have learned about configuring additional SQL Server components and managing and configuring databases. You can find answers to these questions in the “Answers” section at the end of this chapter.

## Case Scenario 1: Configuring FILESTREAM and FileTable

You have recently deployed SQL Server 2012 on a server named SYDNEY-DB. You want to use this server to store a large number of image files, most of which are between 10 MB and 20 MB in size. In view of this goal, you want to configure the default instance on SYDNEY-DB to support FILESTREAM. You also want to configure FileTables to simplify the process of adding image files to the database. With this information in mind, answer the following:

- 1. What general steps must you take to enable FILESTREAM on the default instance of server SYDNEY-DB?
- 2. After FILESTREAM is enabled on the default instance of server SYDNEY-DB, what general steps must you take to create a FileTable?

## Case Scenario 2: Deploying Transparent Data Encryption

You want to deploy Transparent Data Encryption (TDE) to protect the ContosoCars2012 database hosted on one of your organization's SQL Server 2012 Database Engine instances. With that in mind, answer the following questions:

- 1. Which query would you use to create a master encryption key with the password P@ssw0rd?
- 2. Which query would you use to create the certificate that encrypts the database if the certificate name is ServerCertA and the subject name is Server Certificate A?
- 3. Which query would you use to create a Database Encryption Key (DEK) for the ContosoCars2012 database if you were using the AES_128 encryption algorithm and ServerCertA?
- 4. Which query would you use to encrypt the ContosoCars2012 database?
- 5. Which query would you use to back up the server certificate to a file named CertExport and the private key to a file named PrivateKey with the password P@ssw0rd?

## Suggested Practices

To help you successfully master the exam objectives presented in this chapter, complete the following tasks.

### FILESTREAM and FileTable

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- Practice 1 Enable FILESTREAM on the ALTERNATE instance hosted on server SQL-A.
- Practice 2 Create a new custom database on the ALTERNATE instance on server SQL-A. Create and populate a FileTable in this database.

### Transparent Data Encryption and Table Partitioning

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- Practice 1 Encrypt the new database on the ALTERNATE instance of SQL-A by using TDE.
- Practice 2 Add a second filegroup and files to the new custom database. Create a partitioned table that uses the primary and second filegroup.

## Answers

This section contains the answers to the lesson review questions and solutions to the case scenarios in this chapter.

## Lesson 1

- 1. Correct Answer: D
  - A. Incorrect. You cannot use SQL Server Management Studio to give a user access to Integration Services.
  - B. Incorrect. You cannot use SQL Server Configuration Manager to give a user access to Integration Services.
  - C. Incorrect. SQL Server Data Tools enables you to create Analysis Services, Integration Services, and Report Server projects, but it cannot be used to give a user access to Integration Services.
  - D. Correct. Dcomcnfg.exe is the tool you can use to give non-administrative users access to Integration Services.

- 2. Correct Answer: B
  - A. Incorrect. You cannot use SQL Server Management Studio to change the Reporting Services execution account.
  - B. Correct. You use Reporting Services Configuration Manager to change the Reporting Services execution account.
  - C. Incorrect. You cannot use SQL Server Configuration Manager to change the Reporting Services execution account.
  - D. Incorrect. You cannot use SQL Server Installation Center to change the Reporting Services execution account.

- 3. Correct Answer: A
  - A. Correct. The maximum number of full-text indexes for a table is 1.
  - B. Incorrect. The maximum number of full-text indexes for a table is 1. You cannot have 32 full-text indexes for a partitioned table.
  - C. Incorrect. The maximum number of full-text indexes for a table is 1. You cannot have 1,024 full-text indexes for a partitioned table.
  - D. Incorrect. The maximum number of full-text indexes for a table is 1. You cannot have 2,048 full-text indexes for a partitioned table.

- 4. Correct Answers: A and C
  - A. Correct. To enable FILESTREAM, you must edit the properties of the SQL Server service in SQL Server Configuration Manager.
  - B. Incorrect. You do not have to edit the properties of the Analysis Services service in SQL Server Configuration Manager to enable FILESTREAM.
