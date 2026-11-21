
## Granting Access to a SQL Server 2008 Database File—Visual C# 2010 Express Edition

If you are using Microsoft Visual C# 2010 Express Edition, when you define a Microsoft SQL Server database connection for the entity wizard, you connect directly to the SQL Server database file. Visual C# 2010 Express Edition starts its own instance of SQL Server Express, called a user instance for accessing the database. The user instance runs using the credentials of the user executing the application. If you are using Visual C# 2010 Express Edition, you must detach the database from the SQL Server Express default instance because it will not allow a user instance to connect to a database that it is currently using. The following procedures describe how to perform these tasks.

## Detach the Northwind database

- 1. On the Windows Start menu, click All Programs, click Accessories, and then click Command Prompt to open a command prompt window.
- 2. In the command prompt window, type the following command to move to the Microsoft Press\Visual CSharp Step By Step\Chapter 26 folder under your Documents folder. Replace Name with your user name.

```
cd "C:\Users\Name\Documents\Microsoft Press\Visual CSharp Step By Step\Chapter 26"
```

- 3. In the command prompt window, type the following command:

```
sqlcmd -S.\SQLExpress -E -idetach.sql
```

> Note The detach.sql script contains the following SQL Server command, which detaches the Northwind database from the SQL Server instance:
> sp_detach_db 'Northwind'

- 4. When the script finishes running, close the command prompt window.

> Note If you need to rebuild the Northwind database, you can run the instnwnd.sql script as described in Chapter 25. However, if you have detached the Northwind database, you must first delete the Northwind.mdf and Northwind_log.ldf files in the C:\Program Files\Microsoft SQL Server\MSSQL10.SQLEXPRESS\MSSQL\DATA folder. Otherwise, the script will fail.

After you have detached the database from SQL Server, you must grant your login account access to the folder holding the database and grant Full Control over the database files themselves. The next procedure shows how to do this.

## Grant access to the Northwind database file

- 1. Log on to your computer using an account that has administrator access.
- 2. Using Windows Explorer, move to the folder C:\Program Files\Microsoft SQL Server\MSSQL10.SQLEXPRESS\MSSQL.

> Note If you are using a 64-bit version of Windows Vista or Windows 7, replace all references to the C:\Program Files folder in these instructions with C:\Program Files (x86).

- 3. If a message box appears displaying the message "You don't currently have permission to access this folder," click Continue. In the User Account Control message that follows, click Continue again.
- 4. Move to the DATA folder, right-click the Northwind file, and then click Properties.
- 5. In the Northwind Properties dialog box, click the Security tab.
- 6. If the Security page contains the message "Do you want to continue?", click Continue. In the User Account Control message box, click Continue. If the Security page contains the message "To change permissions, click Edit", click Edit. If a User Account Control message box appears, click Continue.
- 7. If your user account is not listed in the Group or user names list box, in the Permissions for Northwind dialog box, click Add. In the Select Users or Groups dialog box, enter the name of your user account, and then click OK.
- 8. In the Permissions for Northwind dialog box, in the Group or user names list box, click your user account.
- 9. In the Permissions for Account list box (where Account is your user account name), select the Allow check box for the Full Control entry, and then click OK.
- 10. In the Northwind Properties dialog box, click OK.
- 11. Repeat steps 4 through 10 for the Northwind_Log file in the DATA folder.

## Generate an Entity Data Model for the Suppliers and Products tables

- 1. Start Visual Studio 2010 if it is not already running.
- 2. Create a new project by using the WPF Application template. Name the project Suppliers, and save it in the \Microsoft Press\Visual CSharp Step By Step\Chapter 26 folder in your Documents folder.

> Note If you are using Visual C# 2010 Express Edition, you can specify the location for saving your project when you click Save Suppliers on the File menu.

- 3. In Solution Explorer, right-click the Suppliers project, point to Add, and then click New Item.
- 4. In the Add New Item – Suppliers dialog box, in the left pane expand Visual C# if it is not already expanded. In the middle pane, scroll down and click the ADO.NET Entity Data Model template, type Northwind.edmx in the Name box, and then click Add.

The Entity Data Model Wizard dialog box appears. You can use this window to specify the tables in the Northwind database for which you want to create entity classes, select the columns that you want to include, and define the relationships between them.

- 5. In the Entity Data Model Wizard dialog box, choose Generate from database and then click Next.

The Entity Data Model Wizard requires you to configure a connection to a database, and the Choose Your Data Connection page appears.

- 6. If you are using Visual Studio 2010 Standard Edition or Visual Studio 2010 Professional Edition, perform the following tasks:

  - 6.1. Click New Connection.

If the Choose Data Source dialog box appears, in the Data source list box, click Microsoft SQL Server. In the Data provider drop-down list box, select .NET Framework Data Provider for SQL Server if it is not already selected and then click Continue.

> Note If you have already created database connections previously, this dialog box might not appear and the Connection Properties dialog box will be displayed. In this case, click the Change button adjacent to the Data source text box. The Change Data Source dialog box appears, which is the same as the Choose Data Source dialog box except that the Continue button has the legend OK instead.

  - 6.2. In the Connection Properties dialog box, in the Server name combo box type .\SQLExpress. In the Log on to the server section of the dialog box, choose the Use Windows Authentication radio button. In the Connect to a database section of the dialog box, in the Select or enter a database name combo box type Northwind, and then click OK.

- 7. If you are using Visual C# 2010 Express Edition, perform the following tasks:

  - 7.1. Click New Connection.

If the Choose Data Source dialog box appears, in the Data source list box, click Microsoft SQL Server Database File. In the Data provider drop-down list box, select .NET Framework Data Provider for SQL Server if it is not already selected and then click Continue.

> Note If you have already created database connections previously, this dialog box might not appear and the Connection Properties dialog box will be displayed. In this case, click the Change button adjacent to the Data source text box. The Change Data Source dialog box appears, which is the same as the Choose Data Source dialog box except that the Continue button has the legend OK instead.

  - 7.2. In the Connection Properties dialog box, in the Database file name text box click Browse.
  - 7.3. In the Select SQL Server Database File dialog box, move to the folder C:\Program Files\Microsoft SQL Server\MSSQL10.SQLEXPRESS\MSSQL\DATA, click the Northwind database file, and then click Open.
  - 7.4. In the Log on to the server section of the dialog box, choose the Use Windows Authentication radio button and then click OK.

- 8. On the Choose Your Data Connection page of the Entity Data Model Wizard, select the Save entity connection settings in App.Config as check box, type NorthwindEntities (this is the default name), and then click Next.

If you are using Visual C# 2010 Express Edition, a message box appears asking whether you want to add the database file to your project. Click No.

- 9. On the Choose Your Database Objects page, verify that the Pluralize or singularize generated object names and Include foreign key columns in the model check boxes are both selected. In the Which database objects do you want to include in your model? list box, expand Tables and then click the Products (dbo) and Suppliers (dbo) tables. In the Model Namespace text box, type NorthwindModel (this is the default namespace). The following image shows the completed page.
