
C. Correct. You must run the sp_configure filestream_access_level, X, with a non-zero value of X to enable FILESTREAM.

D. Incorrect. Running sp_configure filestream_access_level, 0, disables FILESTREAM.

## Lesson 2

- 1. Correct Answer: A

- A. Correct. You can add a filegroup to an existing database by using the ALTER DATABASE statement.

- B. Incorrect. The CREATE DATABASE statement enables you to create a new database but not to alter an existing database.

- C. Incorrect. The ALTER TABLE statement enables you to modify a table but not a database.

- D. Incorrect. The CREATE TABLE statement enables you to create a table but not to modify a database.

- 2. Correct Answer: B

- A. Incorrect. Implementing page-level compression will provide a greater reduction in the amount of space used than implementing row-level compression will, given the properties of the table.

- B. Correct. Unless the table data is unique, page-level compression provides the greatest compression but has a cost in CPU usage.

- C. Incorrect. In this case, compressing the index using row compression will not provide the space savings that compressing the entire table will.

- D. Incorrect. In this case, compressing the index using page compression will not provide the space savings that compressing the entire table will.

- 3. Correct Answers: A, B, and C

- A. Correct. You must create a master encryption key prior to enabling TDE on a database.

- B. Correct. You must create a certificate prior to enabling TDE on a database.

- C. Correct. You must create a database encryption key prior to enabling TDE on a database.

- D. Incorrect. You do not need to enable page-level compression prior to enabling TDE on a database.

- 4. Correct Answer: B

- A. Incorrect. DBCC CHECKFILEGROUP verifies the allocation and structural integrity of indexed views and tables for a specific filegroup but not for the entire database.

- B. Correct. DBCC CHECKDB checks the physical and logical integrity of all objects within a specific database.

- C. Incorrect. DBCC SQLPERF provides transaction log space statistics.

- D. Incorrect. DBCC SHRINKDATABASE shrinks the size of all data and log files for the specified database.

## Case Scenario 1

- 1. To enable FILESTREAM on the default instance of server SYDNEY-DB, you must perform the following general steps:

- A. Edit the properties of the SQL Server Service to enable FILESTREAM.

- B. Run the sp_configure filestream_access_level, X stored procedure, where X is 1 or 2.

- C. Restart SQL Server Services.

- D. Create a FILESTREAM filegroup.

- E. Add a file to the FILESTREAM filegroup.

- 2. After FILESTREAM is enabled on the default instance of server SYDNEY-DB, you must take the following general steps to deploy a FileTable:

- A. Enable Non-Transactional Access at the database level.

- B. Specify a directory for FileTables at the database level.

- C. Create a table as a FileTable.

## Case Scenario 2

- 1. Use the following query to create a master encryption key with the password P@ssw0rd:

```
USE master;
GO
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'P@ssw0rd';
GO
```

- 2. Use the following query to create the certificate ServerCertA with the subject name 'Server Certificate A':

```
CREATE CERTIFICATE ServerCertA WITH SUBJECT = 'Server Certificate A';
GO
```

- 3. Use the following query to create a DEK for database ContosoCars2012 by using the AES_128 encryption algorithm and certificate ServerCertA:

```
USE ContosoCars2012;
GO
CREATE DATABASE ENCRYPTION KEY
WITH ALGORITHM = AES_128
ENCRYPTION BY SERVER CERTIFICATE ServerCertA;
GO
```

- 4. Use the following statement to encrypt the ContosoCars2012 database:

```
ALTER DATABASE ContosoCars2012
SET ENCRYPTION ON;
GO
```

- 5. Use the following statement to back up the server certificate to a file named CertExport with a private key file named PrivateKey with the password P@ssw0rd:

```
BACKUP CERTIFICATE ServerCertA
TO FILE = 'CertExport'
WITH PRIVATE KEY
(
 FILE = 'PrivateKeyFile',
 ENCRYPTION BY PASSWORD = 'P@ssw0rd'
);
GO
```

## Migrating, Importing, and Exporting

### Exam objectives in this chapter:

- Implement a migration strategy.
- Import and export data.

In this chapter, you learn about the methods you can use to upgrade a Database Engine instance from a previous version of Microsoft SQL Server to SQL Server 2012. To cover those situations when a Database Engine upgrade is not possible or desirable, you learn how to migrate an existing database to a new instance, located on either the same or a different host system. You learn how to copy large amounts of data from one table or set of tables to other databases on the same and on different instances, and about the different techniques you can use to perform bulk import and export operations.

### Lessons in this chapter:

- Lesson 1: Migrating to SQL Server 2012 142
- Lesson 2: Importing and Exporting Data 162

### Before You Begin

To complete the lessons in this chapter, make sure that you have:

- Completed the setup tasks outlined in the introduction.
- Completed the end-of-lesson exercises for Chapter 1, “Planning and Installing SQL Server 2012,” through Chapter 3, “Configuring SQL Server 2012 Components.”

## Lesson 1: Migrating to SQL Server 2012

This lesson covers migrating to SQL Server 2012 from previous versions of SQL Server, including other SQL Server 2012 instances. Migration includes not only moving or copying databases but also moving security principals such as SQL logins. You also learn about the circumstances under which you can upgrade an instance of SQL Server 2005, SQL Server 2008, or SQL Server 2008 R2 to SQL Server 2012.

### After this lesson, you will be able to:

- Upgrade an instance to SQL Server 2012.
- Copy a database from one instance to another.
- Migrate SQL logins to SQL Server 2012.
- Migrate to SQL Server 2012 from a previous version.
- Migrate data to SQL Server 2012 from other sources.

**Estimated lesson time: 60 minutes**

### Upgrading an Instance to SQL Server 2012

Upgrading an instance is the process by which you upgrade the SQL Server program files from a previous version of SQL Server to SQL Server 2012. The upgrade process can minimize the complexity of transitioning to SQL Server 2012 because all databases and security settings are moved to the new platform when you perform an upgrade. Whether you are able to perform an upgrade depends on the answers to the following questions.

- From which edition of SQL Server are you upgrading? This will limit the editions of SQL Server 2012 to which you can upgrade.
- From which SQL instance processor architecture are you upgrading? You can upgrade only to a SQL Server 2012 instance that uses the same processor architecture.
- The host operating system, including processor architecture (x86 or x64), will influence whether the desired upgrade is possible.

Previous versions of SQL Server support the *Itanium* architecture, a special 64-bit processor architecture that is different from the x64 architecture supported by SQL Server 2012. The Itanium architecture is not supported by SQL Server 2012, and you cannot upgrade any Itanium edition of a previous version of SQL Server to SQL Server 2012. If you have a database hosted on an Itanium-architecture SQL Server 2012 instance, you must perform a migration rather than an upgrade to SQL Server 2012.

### EXAM TIP

You cannot perform a cross-architecture upgrade, so you cannot upgrade an x86 instance of SQL Server to an x64 instance, and you cannot upgrade an x64 instance to an x86 instance.

### Upgrading from SQL Server 2005

The key to upgrading from SQL Server 2005 to SQL Server 2012 is ensuring that the host operating system supports SQL Server 2012. For example, you can't deploy SQL Server 2012 on Microsoft Windows Server 2003 or Windows Server 2003 R2, which are supported platforms for SQL Server 2005. The only operating systems that support both SQL Server 2005 and SQL Server 2012 are Windows Server 2008 and Windows Vista. Although it is possible to upgrade a Windows Server 2003 host to Windows Server 2008 and then perform an upgrade of SQL Server 2005 to SQL Server 2012, it takes substantially less effort to migrate databases hosted on a SQL Server 2005 on Windows Server 2003 instance to SQL Server 2012 running on a different host operating system.

Prior to performing an upgrade, ensure that SQL Server 2005 Service Pack 4 has been applied to the SQL Server 2005 instance. When planning an upgrade, keep in mind that the edition from which you are upgrading limits the edition to which you can upgrade. These limitations are as follows:

- SQL Server 2005 SP4 Enterprise Can upgrade to SQL Server 2012 Enterprise and Business Intelligence editions
- SQL Server 2005 SP4 Developer Can upgrade to SQL Server 2012 Developer edition
- SQL Server 2005 SP4 Standard Can upgrade to SQL Server 2012 Enterprise, Business Intelligence, and Standard editions
- SQL Server 2005 SP4 Workgroup Can upgrade to SQL Server 2012 Enterprise, Business Intelligence, Standard, and Web editions
- SQL Server 2005 SP4 Express (Express with Tools, Express with Advanced Services) Can upgrade to SQL Server 2012 Enterprise, Business Intelligence, Standard, Web, and Express editions

### EXAM TIP

Ensure that the host operating system of the instance you want to upgrade is running Windows Server 2008 or later because Windows Server 2003 and Windows Server 2003 R2 are not supported platforms for SQL Server 2012.
