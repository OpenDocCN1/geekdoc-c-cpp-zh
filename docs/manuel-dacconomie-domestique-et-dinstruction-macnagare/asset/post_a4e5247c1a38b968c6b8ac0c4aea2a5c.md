
## Suggested Practices

To help you successfully master the exam objectives presented in this chapter, complete the following tasks.

### Implement a Migration Strategy

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- **Practice 1** On the default instance of SQL-A, create a database named **Neptune**. Use the backup and restore method to copy this database to the default instance of SQL-B.

- **Practice 2** On the default instance of SQL-A, create three SQL-authenticated logins. Use the script published in Knowledge Base article KB918992 to migrate these logins from the default instance of SQL-A to the default instance on SQL-B.

### Import and Export Data

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- **Practice 1** Use the bcp utility to export the contents of the Production.Document table in the AdventureWorks2012 database to a file named proddocs.txt. Ensure that the data in the file is sorted by the document title.

- **Practice 2** Use the SQL Server Import and Export Wizard to export the Person.Address table to a newly created database on the default instance of SQL-CORE.

## Answers

This section contains the answers to the lesson review questions and solutions to the case scenarios in this chapter.

### Lesson 1

- 1. Correct Answers: A and D
  - A. Correct: You can upgrade SQL Server 2005 SP4 to SQL Server 2012 if the host operating system is running Windows Server 2008 with Service Pack 2.
  - B. Incorrect: You cannot install SQL Server 2012 on a computer running the Windows Server 2003 R2 operating system.
  - C. Incorrect: You cannot upgrade the Enterprise edition of SQL Server 2008 with Service Pack 2 to the Standard edition of SQL Server 2012. You can upgrade it to the Enterprise or Business Intelligence editions.
  - D. Correct: You can upgrade SQL Server 2008 R2 SP1 Standard edition to SQL Server 2012 Standard edition on a host running Windows Server 2008 R2 SP1.

- 2. Correct Answers: B and C
  - A. Incorrect: You cannot upgrade an x64 version of SQL Server 2008 R2 to an x86 version of SQL Server 2012.
  - B. Correct: You can upgrade the Datacenter edition of SQL Server 2008 R2 to the Enterprise edition of SQL Server 2012 if they share the same processor architecture.
  - C. Correct: You can upgrade the Datacenter edition of SQL Server 2008 R2 to the Business Intelligence edition of SQL Server 2012 if they share the same processor architecture.
  - D. Incorrect: You cannot upgrade the Datacenter edition of SQL Server 2008 R2 to the Standard edition of SQL Server 2012.

- 3. Correct Answers: A and D
  - A. Correct: You can use the Copy Database Wizard to migrate SQL logins from an x86 instance of SQL Server 2012 to a x64 instance of SQL Server 2012; however, this will also copy the entire database, not just the logins.
  - B. Incorrect: You cannot use the Import and Export Wizard to copy logins from one SQL Server instance to another.
  - C. Incorrect: Backing up and restoring a database does not copy login data because this is stored outside the database. Contained databases are the exception to this.
  - D. Correct: You can use the Generate A Script option to create a script that enables you to re-create a Windows-authenticated SQL login on another instance.

- 4. Correct Answer: A
  - A. Correct: You can use the Copy Database Wizard to migrate a database, including logins and user-defined error messages, from one SQL Server 2012 instance to another.
  - B. Incorrect: You can use this statement to back up a database, but it will not back up logins and user-defined error messages, which are stored outside the database.
  - C. Incorrect: You cannot use the Import and Export Wizard to migrate a database including logins and user-defined error messages.
  - D. Incorrect: You use the sp_detach_db stored procedure to detach a database. You cannot use this stored procedure to migrate logins and user-defined error messages.

- 5. Correct Answer: A and B
  - A. Correct: You must drop any database snapshots prior to detaching the database.
  - B. Correct: You must unpublish the database from replication prior to detaching the database.
  - C. Incorrect: Format files are used when performing bulk imports of data. You do not need to create a format file prior to detaching a database.
  - D. Incorrect: You must remove database snapshots prior to detaching a database, not create additional snapshots.

### Lesson 2

- 1. Correct Answer: A
  - A. Correct: You use the bcp utility to create XML format files. These files are used when importing files that used fixed-width fields.
  - B. Incorrect: You cannot use the Import and Export Wizard to create an XML format file. You use the bcp utility to create this type of file.
  - C. Incorrect: You cannot use the BULK INSERT statement to create an XML format file. You use the bcp utility to create this type of file.
  - D. Incorrect: You cannot use the OPENROWSET function to create an XML format file. You use the bcp utility to create this type of file.

- 2. Correct Answer: C
  - A. Incorrect: You cannot use the OPENROWSET function to save an export or import configuration as an Integration Services package for later use.
  - B. Incorrect: You cannot use the BULK INSERT statement to save an export or import configuration as an Integration Services package for later use.
  - C. Correct: When you use the Import and Export Wizard to import or export data, you can save the import or export configuration as an Integration Services package that you can use later.
  - D. Incorrect: You cannot use the bcp utility to save an export or import configuration as an Integration Services package for later use.

- 3. Correct Answers: B and C
  - A. Incorrect: Although the bcp utility can export the contents of an entire table and then insert that data into another table, the destination table must already exist.
  - B. Correct: You can use the SELECT...INTO Transact-SQL statement to copy the contents of one table to another table in a separate database on the same instance while having the destination table automatically created during the process.
  - C. Correct: You can use the Import and Export Wizard to copy the contents of one table to another table in a separate database on the same instance while having the destination table automatically created during the process.
  - D. Incorrect: Although you can use the Copy Database Wizard to copy an entire database, you cannot use this wizard to copy a single table.

- 4. Correct Answers: A and D
  - A. Correct: You can use the Import and Export Wizard to connect to a remote OLE DB data source when you need to import a substantial amount of data.
  - B. Incorrect: Although you can use the Copy Database Wizard to copy an entire SQL Server database, you do not use this tool to import data from an OLE DB data source.
  - C. Incorrect: You can use the bcp utility only to import and export data from a local SQL Server instance.
  - D. Correct: You can use the OPENROWSET(BULK) function as part of a statement that imports a substantial amount of data from a remote OLE DB data source.

- 5. Correct Answers: A and C
  - A. Correct: You can use the bcp utility to perform a bulk export of data from a table to a file.
  - B. Incorrect: You can use the BULK INSERT Transact-SQL statement only to import data from a file. You cannot use this statement to export data to a file.
  - C. Correct: You can use the Import and Export Wizard to export all the data hosted in a table to a file.
  - D. Incorrect: You can use the Copy Database Wizard to copy a database from one instance to another. You cannot use this wizard to export data from a table to a file.

### Case Scenario 1

- 1. You should copy the databases from the production hosts to the virtual machines in the development private cloud. You could use the backup and restore method of copying the databases or the Copy Database Wizard by using the object model to
