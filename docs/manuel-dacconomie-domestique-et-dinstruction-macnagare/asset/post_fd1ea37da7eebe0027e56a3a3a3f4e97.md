
- 2. To which of the following editions and versions of SQL Server 2012 can you upgrade SQL Server 2008 R2 Datacenter edition (x64)? (Each correct answer presents a complete solution. Choose all that apply.)
  - A. SQL Server 2012 Enterprise edition (x86)
  - B. SQL Server 2012 Enterprise edition (x64)
  - C. SQL Server 2012 Business Intelligence edition (x64)
  - D. SQL Server 2012 Standard edition (x64)

- 3. Which of the following tools can you use to migrate Windows-authenticated SQL logins from an x86 instance of SQL Server 2012 to an x64 instance of SQL Server 2012 if contained databases are not in use? (Each correct answer presents a complete solution. Choose all that apply.)
  - A. Copy Database Wizard
  - B. Import and Export Wizard
  - C. Backup and Restore Database
  - D. Generate A Script

- 4. You want to migrate a database, including logins and user-defined error messages, from one SQL Server 2012 instance to another. Which of the following tools can you use to accomplish this goal?
  - A. Copy Database Wizard
  - B. BACKUP DATABASE Transact-SQL statement
  - C. Import and Export Wizard
  - D. sp_detach_db stored procedure

- 5. You want to use the detach and attach method of migrating a database to another SQL Server 2012 Database Engine instance. The database is currently published and replicated. Which of the following steps must you take prior to detaching the database from the source instance? (Each correct answer presents part of a complete solution. Choose all that apply.)
  - A. Drop database snapshots.
  - B. Unpublish the database.
  - C. Create a format file.
  - D. Create a database snapshot.

## Lesson 2: Exporting and Importing Data

At times, it is necessary to import or export large amounts of data into or out of a database. Large-scale import and export operations are termed bulk import and export operations. In this lesson, you learn about the tools you can use to import data from and export data to databases hosted in a SQL Server 2012 instance.

After this lesson, you will be able to:

- Transfer data.
- Perform a bulk copy operation.
- Perform a bulk insert operation.

Estimated lesson time: 60 minutes

## Copying and Exporting Data

SQL Server 2012 provides several tools that you can use to perform bulk copy and bulk export and import operations. These tools are as follows:

- Use the bcp command to export data to or import data from files. The bcp command is a command-line utility.
- Use the BULK INSERT Transact-SQL statement to import data from a file stored on the file system. You can execute this statement from within the Database Engine.
- Use the OPENROWSET(BULK) function to import data from an OLE DB data source.
- Use the Integration Services Import And Export Wizard to migrate data from SQL Server and OLE DB providers such as Microsoft Access and Microsoft Excel.
- Use the SELECT INTO statement to create a new table and populate it with data based on the results of a SELECT query.

You learn more about each of these tools throughout the rest of the lesson.

> **MORE INFO COPYING DATA BETWEEN SERVERS**
> You can learn more about copying data between servers at http://msdn.microsoft.com/en-us/library/ms190923(SQL.110).aspx.

### Using the SQL Server Import and Export Wizard

The SQL Server Import and Export Wizard (DTSWizard.exe) is a component of Integration Services. The SQL Server Import and Export Wizard enables you to migrate data to and from the following sources:

- .NET Framework Data Provider for SQL Server
- Flat File Source
- Microsoft Access
- Microsoft Excel
- Microsoft OLE DB Provider for Analysis Services 11.0
- Microsoft OLE DB Provider for Oracle
- Microsoft OLE DB Provider for SQL Server
- SQL Server Native Client 11.0

The Import and Export Wizard works by creating an Integration Services package. Integration Services enables you to perform complex data transformation tasks that are beyond the scope of the 70-462 exam. The benefit of an Integration Services package, though, is that you can schedule it to run on a regular basis and modify it as necessary by using SQL Server Data Tools.

The following permissions are required to use the SQL Server Import and Export Wizard:

- Permission to read from the source database or file.
- Permission to write data to the destination database or file.
- To save the Integration Services package created by the wizard, the security principal requires INSERT permission on the msdb database.
- If it is necessary to create a new database or table to complete the wizard, the appropriate permissions are required on the destination database instance.

When you deploy Integration Services on a computer that has a 64-bit operating system, Integration Services installs an x64 version of the SQL Server Import and Export Wizard. In some cases, this might cause problems when connections are made to data sources that use 32-bit providers, such as a 32-bit version of Microsoft Access. To resolve this issue, choose to install either the Client Tools or SQL Server Data Tools (SSDT) shared features during the SQL Server setup process.

To use the SQL Server Import and Export Wizard to export data from a database hosted on a SQL Server 2012 Database Engine instance, perform the following steps:

1. In SQL Server Management Studio, right-click the database from which you want to export data. Choose Tasks and then select Export Data. This launches the SQL Server Import and Export Wizard.
2. On the Choose A Data Source page, shown in Figure 4-12, choose the data source from which you want to export data. If necessary, provide alternate authentication credentials.

![](img/59f8a99a90772f125fba7c8bc5614a94_202_0.png)

FIGURE 4-12 Choose A Data Source page

3. On the Destination page, choose the destination type, server name, authentication credentials, and, if the destination type supports it, a target database or a new database.

4. On the Specify Table Copy Or Query page, shown in Figure 4-13, choose whether you want to copy data from one or more tables or views within the source database or want to create a custom query to limit the source data that you export by using the wizard. You can choose all tables and views in the source database.

![](img/59f8a99a90772f125fba7c8bc5614a94_202_1.png)

FIGURE 4-13 Specify Table Copy Or Query page

5. You can select a table or view and click Edit Mappings to modify the properties of the destination table on a per-column basis, as shown in Figure 4-14. Note that you cannot perform column transformations by using the Import and Export Wizard. If you must perform transformations when exporting data, you should create an Integration Services package.

![](img/59f8a99a90772f125fba7c8bc5614a94_203_0.png)

FIGURE 4-14 Column mappings

6. On the Save And Run Package page, choose whether to run the package immediately. You can also save the Integration Services package generated by the wizard to either the SQL Server instance or the file system.

> **MORE INFO SQL SERVER IMPORT AND EXPORT WIZARD**
> You can learn more about the SQL Server Import and Export Wizard at http://msdn.microsoft.com/en-us/library/ms141209(SQL.110).aspx.

### Using BCP to Import and Export Data

The bcp utility is a command-line utility that enables you to bulk export data from a database to a file or bulk import data from a file into tables in a database. You can use bcp with XML format files only if you have installed the SQL Server Native Client feature. To use bcp to perform a bulk export operation, the security principal using the utility must have SELECT permission on the source table. When you use bcp to export data to a file, the utility either creates a new file by using the specified filename or overwrites the contents of an existing file.

> **EXAM TIP**
> The bcp utility can export data to a file or import data from a file. It cannot transfer data directly from one database to another.
