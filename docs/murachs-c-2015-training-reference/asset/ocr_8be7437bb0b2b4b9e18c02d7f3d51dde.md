# # How to use the database with SQL Server 2014 Express LocalDB

+   * The MMABooks database files (MMABooks.mdf and MMABooks_log.ldf) are included in each application for this book that uses this database.
+   * To use the MMABooks database in your own applications, you can add a connection to the database file as described in figure 18-3 of chapter 18. Then, you can click the Yes button when you’re asked if you want to add the database to your project.
+   * If you’re writing your own data access code for an application, you can create a connection string like the ones shown in chapter 20.
+   * The MMABooks.mdf and MMABooks_log.ldf files are stored in the C:\Murach\C# 2015\Database and C:\C# 2015\Database directories when you download and install the files for this book as described in figure A-1.

# # How to use the database with SQL Server 2014 Express

+   * To use the MMABooks database with SQL Server Express, you must first create it. To do that, you can use Windows Explorer to navigate to the C:\Murach\C# 2015\Database directory and double-click the create_database.bat file. This runs the create_database.sql file that creates the database objects and inserts the rows into each table.
+   * The create_database.sql file starts by deleting the MMABooks database if it already exists. That way, you can use it to recreate the database and restore the original data if you ever need to do that.
+   * When you create the MMABooks database, the MMABooks.mdf and MMABooks_log.ldf files are created and stored in the default data directory for your instance of SQL Server. For SQL Server 2014, that directory is C:\Program files\Microsoft SQL Server\MSSQL12.SQLEXPRESS\MSSQL\DATA.
+   * To define a connection to the MMABooks database, you can use the server name localhost\SqlExpress or a name that consists of your computer name followed by \SqlExpress.

# # How to install and work with SQL Server 2014 Express

+   * To install SQL Server 2014 Express, you can download its setup file from Microsoft’s website for free and then run that file.
+   * When you install SQL Server Express, you can indicate whether you want it to start automatically each time you start your PC. To start or stop this service or change its start mode, start the SQL Server Configuration Manager (Start→All Programs→Microsoft SQL Server 2014→Configuration Tools→SQL Server 2014 Configuration Manager), select the server in the right pane, and use the buttons in the toolbar.

# # Note

+   * SQL Server 2014 Express LocalDB is automatically installed with Visual Studio 2015, so no setup is required to use it.