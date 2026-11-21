# How to use the database with SQL Server 2014 Express LocalDB

+   - The Halloween database files (Halloween.mdf and Halloween_Log.ldf) are included in the App_Data folder of each application for this book that uses this database.
+   - To use the Halloween database in your own applications, you can add the Halloween.mdf file to the App_Data folder of your project. This will automatically add the Halloween_Log.ldf file. Then, you can work with the database using a SQL data source as described in chapter 13, an object data source as described in chapter 17, or an Entity Data Model and model binding as described in chapter 18.

# How to use the database with SQL Server 2014 Express

+   - To use the Halloween database with SQL Server Express, you must first create it. To do that, you can use Windows Explorer to navigate to the C:\Murach\aspnet46_cs\Database directory and double-click the create_database.bat file. This runs the create_database.sql file that creates the database objects and inserts the rows into each table.
+   - The create_database.sql file starts by deleting the Halloween database if it already exists. That way, you can use it to recreate the database and restore the original data if you ever need to do that.
+   - When you create the database, the Halloween.mdf and Halloween_Log.ldf files are created and stored in the default data directory for your instance of SQL Server. For SQL Server 2014, that directory is C:\Program files\Microsoft SQL Server\MSSQL12.SQLEXPRESS\ MSSQL\DATA for the 64-bit version of SQL Server. If you’re using the 32-bit version instead, they’ll be stored in the Program files (x86) directory.
+   - To define a connection to the Halloween database, you can use the server name localhost\SqlExpress or a name that consists of your computer name followed by \SqlExpress.

# How to install and work with SQL Server 2014 Express

+   - To install SQL Server 2014 Express, you can download its setup file from Microsoft’s website for free and then run that file.
+   - After you install SQL Server Express, it will start automatically each time you start your PC. To start or stop this service or change its start mode, start the SQL Server Configuration Manager, select the server in the right pane, and use the buttons in the toolbar.
+   - To start the Configuration Manager from Windows 7 or Windows 10, use the Start→All Programs→Microsoft SQL Server 2014→Configuration Tools→SQL Server Configuration Manager command. From Windows 8, enter SQL Server Configuration Manager in the Search bar and then double-click the shortcut when it’s displayed.

# Notes

+   - SQL Server 2014 Express LocalDB is automatically installed with Visual Studio 2015, so no setup is required to use it.
+   - If you’re using Windows 8 or later, you can also install and use SQL Server 2016 Express. The procedures for doing that are similar to those shown above.