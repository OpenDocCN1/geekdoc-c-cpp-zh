# How to use the MMABooks database

In section 4 of this book, you learned how to develop applications that work with the data in a database. The book applications in that section use a database named MMABooks with an edition of SQL Server 2014 called SQL Server 2014 Express LocalDB. This edition of SQL Server is designed specifically for developers and doesn't require any management. It lets you create applications that automatically start the database engine and attach the database to the server when an application is run. In addition, it is automatically installed with Visual Studio 2015.

Figure A-3 summarizes the techniques for using the MMABooks database with SQL Server Express LocalDB. To do that, you can start the Data Source Configuration Wizard and create a connection that points to the database file that's included in the download as shown in chapter 18. Then, when you're asked if you want to add the database file to your project, you can click the Yes button and the connection string will be adjusted accordingly. Or, if you're writing your own data access code, you can create a connection string as shown in chapter 20.

Of course, you can also use the MMABooks database with other editions of SQL Server 2014. If you already have SQL Server 2014 Express installed on your PC, for example, you can use the database with that server. Otherwise, you can install and work with SQL Server Express as described in this figure. The Express Edition of SQL Server 2014 is free, and it provides all of the features of the full editions of SQL Server 2014.

Although you don't need to know much about how SQL Server Express works to use it, you should know that when you run the setup program, it creates an instance of SQL Server with the same name as your computer appended with SQLEXPRESS. For example, the copy of SQL Server on my system is named ANNE-PC-2014\SQLEXPRESS. After this server is installed and started, you can create databases that are managed by the server. Then, you can connect to those databases from your C# applications using the generated server name or the name localhost\SqlExpress. Here, localhost indicates that the database server is running on the same PC as the application.

To create the MMABooks database, you can run the batch file named create_database.bat that's stored in the C:\Murach\C# 2015\Database directory when you download and install the files for this book as described in figure A-1. This batch file runs a SQL Server script named create_database.sql that creates the MMABooks database and attaches it to the SQL Server Express database server that's running on your computer.

Note, however, that if the database server on your system has a name other than the computer name appended with SQLEXPRESS, the batch file we provide won't work. But you can easily change it so it will work. To do that, just open the file in a text editor such as NotePad. When you do, you'll see a single command with this server specification:

```
sqlcmd -S localhost\SqlExpress -E /i create_database.sql
```

Then, you can just change this specification to the name of your server.