
The column in the newly created table will inherit the IDENTITY property of the column output by the query except under the following circumstances:

- The SELECT statement uses a join, GROUP BY clause, or an aggregate function.
- The UNION clause is used to join multiple SELECT statements.
- The identity column is from a remote data source, is part of an expression, or is used more than once.

You cannot use the INTO clause with the SELECT statement to create a partitioned table. If you want to create a partitioned table, it is necessary to create the partitioned table first and then insert rows into the table by using the INSERT INTO...SELECT FROM statement.

MORE INFO SELECT INTO
You can learn more about using the SELECT statement with the INTO clause at http://msdn.microsoft.com/en-us/library/ms188029(SQL.110).aspx.

## PRACTICE Bulk Export and Import of Data

In this practice, you use several SQL Server 2012 tools to transfer data, perform a bulk export, and perform a bulk import.

### EXERCISE 1 Export Data from AdventureWorks

In this exercise, use the SQL Server Import and Export Wizard to transfer data to another instance. You also use the SELECT...INTO statement to create a copy of the contents of a table. To complete this exercise, perform the following steps:

- 1. Create a new database on the SQL-CORE default instance named AdventureExport.
- 2. Use the SQL Server Import and Export Wizard to export data from all tables and views of the AdventureWorks2012 database hosted on the default instance of SQL-A to the AdventureExport database on SQL-CORE.
- 3. Use the SELECT...INTO statement to create a copy of the AdventureWorks2012 HumanResources.Employee table in the dbo schema of the AdventureExport database.

### EXERCISE 2 Use bcp to Transfer Data

In this exercise, you use bcp to export data from one table in one database and then use it to insert data into a table in another database. To complete this exercise, perform the following steps:

- 1. On the default instance of SQL-A, create a database named AdventureContacts.
- 2. Create two tables in the AdventureContacts database named TableAlpha and TableBeta. Both tables should have two columns named FirstName and LastName and should use the nvarchar(max) datatype.
- 3. Create the C:\Data directory on server SQL-A.
- 4. Share this directory.
- 5. Use the bcp utility to export data from the Person.Contact table in the AdventureWorks2012 database hosted on the default instance of SQL-A to a file named contacts.txt in the C:\Data directory. The exported data should contain a person's first name and last name and should be sorted on the basis of last name and then first name.
- 6. Use the BULK INSERT statement to import the data from the \\SQL-A\data\contacts.txt file into TableAlpha in the AdventureContacts database.
- 7. Use the bcp utility to perform a bulk insert of the data in the c:\data\contacts.txt file into the TableBeta table in the AdventureContacts database.

## Lesson Summary

- The bcp utility is a command-line utility you can use to export data from a database or to perform a bulk import of data into a preexisting table.
- The BULK INSERT Transact-SQL statement enables you to import data from a file into a preexisting table.
- You can use the OPENROWSET(BULK) function to import data from an OLE DB data source.
- You can use the Integration Services Import and Export Wizard to migrate data to and from OLE DB providers. The wizard enables you to save an import or an export task as an Integration Services package, which you can execute later according to a schedule.
- The SELECT INTO statement enables you to create a new table on a database hosted on the current instance based on the results of a SELECT query.
- You use a format file when you are performing a bulk import of data from a file that uses a fixed-length or fixed-width field.

## Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. You must create an XML format file based on a database table to use later when bulk importing data on other instances. Which of the following tools would you use to accomplish this goal?
  - A. bcp utility
  - B. Import and Export Wizard
  - C. BULK INSERT statement
  - D. OPENROWSET function

- 2. Which of the following tools can you use to create an Integration Services package that enables you to repeat a specific data import or export operation?
  - A. OPENROWSET function
  - B. BULK INSERT statement
  - C. Import and Export Wizard
  - D. bcp utility

- 3. You must copy the complete contents of a table in the Hovercraft database into a new table in the Watercraft database. The destination table does not currently exist in the Watercraft database. The Watercraft and Hovercraft databases are hosted on the same SQL Server 2012 instance. Which of the following tools can you use to accomplish this goal? (Each correct answer presents a complete solution. Choose all that apply.)
  - A. bcp utility
  - B. SELECT...INTO Transact-SQL statement.
  - C. Import and Export Wizard
  - D. Copy Database Wizard

- 4. You must connect to a remote OLE DB data source and import a substantial amount of data into a table hosted on a local database. Which of the following tools can you use to accomplish this goal? (Each correct answer presents a complete solution. Choose all that apply.)
  - A. Import and Export Wizard
  - B. Copy Database Wizard
  - C. bcp utility
  - D. OPENROWSET(BULK) function

- 5. You have a table that contains 20,000 customer records. Which of the following tools can you use to export these records to a file? (Each correct answer presents a complete solution. Choose all that apply.)
  - A. bcp utility
  - B. BULK INSERT Transact-SQL statement
  - C. Import and Export Wizard
  - D. Copy Database Wizard

## Case Scenarios

In the following case scenarios, apply what you have learned about planning server installs and upgrades. You can find answers to these questions in the “Answers” section at the end of this chapter.

### Case Scenario 1: Consolidation at Contoso

Contoso has 20 database servers running a mix of SQL Server 2005 and SQL Server 2008. All existing database servers are running x86 versions of SQL Server. Contoso has recently deployed 20 virtual machines that have the x64 version of SQL Server 2012 Enterprise edition in their private cloud. You want to start by deploying databases from 10 instances to an instance hosted in the private cloud used for development work. During the development phase of the project, these databases should also remain hosted on their original parent instances. Each database instance has between 10 and 100 SQL logins, which all use Windows authentication.

With this information in mind, answer the following questions:

- 1. What steps should you take to migrate the databases during the development phase of the project?

- 2. Describe the steps that you would take to migrate the SQL logins from the original instances to the new instances.

- 3. What factors will influence whether you perform a backup and restore method or a detach and attach method when it comes to migrating the databases prior to deploying them in the private cloud environment?

### Case Scenario 2: Tailspin Toys Bulk Data

Tailspin Toys has a number of SQL Server 2012 instances deployed on traditional hardware. It is necessary to export a substantial amount of data from the database on a regular basis. The data is the entire contents of specific tables and must be written to Excel format. It is also necessary on occasion to import a substantial amount of customer data from a specially prepared file into one of the databases.

With this information in mind, answer the following questions:

- 1. You have a file that contains customer names, phone numbers, and addresses. Which command-line utility would you use to import this data into a table on a database instance?

- 2. Every week, you must perform a bulk export of data from the database. What steps could you take to automate this process?

- 3. You must copy the contents of several large tables to new tables on a different database hosted on the same instance. Which method could you use to accomplish this goal?
