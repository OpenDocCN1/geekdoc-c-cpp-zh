
## How to use the downloadable files

Throughout this book, you'll see complete applications that illustrate the skills that are presented in each chapter. To help you understand how these applications work, you can download these applications from our web site. Then, you can open these applications in Visual Studio, view the source code, and run them.

These applications come in a single download that also includes the starting points and solutions for the exercises that are at the end of each chapter. Figure A-1 describes how you can download, install, and use these files. When you download the single setup file and execute it, it will install all of the files for this book in the C:\Murach\C# 2012 directory.

The Book Applications directory contains all of the Windows applications that are presented in this book. If you like, you can use Visual Studio to open these applications. Then, you can view the source code for these applications, and you can run them to see how they work.

The Exercise Starts directory contains all of the starting points for the exercises presented in this book. When you execute the setup file, the subdirectories of this directory are copied to the C:\C# 2012 directory (creating this directory if necessary). This makes it easy to locate the exercise starts as you work through the exercises. For example, you can find the exercise start for chapter 1 in the C:\C# 2012\Chapter 01 directory. In addition, if you make a mistake and want to restore a file to its original state, you can do that by copying it from the directory where it was originally installed.

The Exercise Starts directory also contains Database and Files subdirectories that are copied to C:\C# 2012. The Database subdirectory contains the files for the MMABooks database that are used by the exercises for the chapters in section 4 of this book. The Files subdirectory contains all the text, binary, and XML files used by the book applications and exercises for the chapters in sections 3 and 5.

The Exercise Solutions directory contains the source code for the solutions to the exercises. If you have trouble doing the exercises, you can use Visual Studio to open these applications. Then, you can compare the solutions to your applications to solve any problems that you encountered while attempting to do the exercises.

The Database directory contains another copy of the files for the MMABooks database that's used in section 4. In addition, it contains two files that you can use to create the MMABooks database if you want to use SQL Server Express instead of SQL Server Express LocalDB. You'll learn more about using all of these files in figure A-3.

## What the downloadable files for this book contain

- All of the applications presented in this book
- The starting points for all of the exercises in this book
- The solutions for all of the exercises in this book
- The data files and database for the applications and exercises

## How to download and install the files for this book

- Go to www.murach.com, and go to the page for Murach's C# 2012.
- Click the link for "FREE download of the book applications." Then, select the "All book files" link and respond to the resulting pages and dialog boxes. This will download a setup file named cs12_allfiles.exe onto your hard drive.
- Use Windows Explorer to find the setup file on your hard drive. Then, double-click this file and respond to the dialog boxes that follow. This installs the files in directories that start with C:\Murach\C# 2012.

## How your system is prepared for doing the exercises

- Some of the exercises have you start from existing projects. The source code for these projects is in the C:\Murach\C# 2012\Exercise Starts directory. After the setup file installs the files in the download, it runs a batch file named exercise_starts_setup.bat that copies all of the subdirectories of the Exercise Starts directory to the C:\C# 2012 directory. Then, you can find all of the starting points for the exercises in directories like C:\C# 2012\Chapter 01 and C:\C# 2012\Chapter 04.

## How to view the source code for the applications

- The source code for the applications presented in this book can be found in the C:\Murach\C# 2012\Book Applications directory. You can view this source code by opening the project or solution in the appropriate directory.

## How to view the solutions to the exercises

- The exercise solutions can be found in the C:\Murach\C# 2012\Exercise Solutions directory. You can view these applications by opening the project or solution in the appropriate directory.

## How to prepare your system for using the database

- If you will be using SQL Server 2012 Express LocalDB, no preparation is required. If you will be using SQL Server 2012 Express, however, you will need to install this product and then run the batch file we provide to create the database and attach it to the database server as described in figure A-3.

## How to install Visual Studio 2012

If you’ve installed Windows applications before, you shouldn’t have any trouble installing Visual Studio 2012. You simply insert the DVD and the setup program starts automatically. This setup program will lead you through the steps for installing Visual Studio as summarized in figure A-2.

After you accept the license terms and click the Next button on the first page of the setup program, the program lets you select the optional features you want to install. This includes features like Blend for Visual Studio, LightSwitch, and developer tools for Microsoft Office, Microsoft SharePoint, and Microsoft Web. If you’re sure you won’t need some of these features, you can uncheck them. Then, when you click the Install button, all the features you selected, along with the .NET Framework 4.5 and SQL Server 2012 Express LocalDB, are installed.

The procedure for installing Visual Studio Express 2012 for Windows Desktop is similar. Before you can install this edition, though, you have to download the setup program from Microsoft’s web site. Then, when you run the setup program, no optional features are installed.

## The Visual Studio 2012 setup program

![](img/02fb839fef7d0d6dbcc9389ed7c298da_846_0.png)

## How to install Visual Studio 2012

- 1. Insert the DVD and the setup program will start automatically.
- 2. Review and then agree to the license terms by checking the appropriate box. Then, click the Next button.
- 3. When the Optional Features page is displayed, you can uncheck any features you don’t need and then click the Install button.
- 4. When the Setup Successful page is displayed, you can click the Restart Now button to restart your computer and finish the installation.

## How to install Visual Studio Express 2012 for Windows Desktop

- 1. Go to the page on Microsoft’s web site for the download of the Visual Studio Express 2012 editions, and follow the directions to download the setup program for the Windows Desktop edition.
- 2. Run the setup program. It works similarly to the setup program for Visual Studio 2012, but no optional features are available.

## Note

- The Visual Studio 2012 setup program installs not only Visual Studio, but also the .NET Framework 4.5 and SQL Server 2012 Express LocalDB.

## How to use the MMABooks database

In section 4 of this book, you learned how to develop applications that work with the data in a database. The book applications in that section use a database named MMABooks with an edition of SQL Server 2012 called SQL Server 2012 Express LocalDB. This edition of SQL Server is designed specifically for developers and doesn't require any management. It lets you create applications that automatically start the database engine and attach the database to the server when an application is run. In addition, it is automatically installed with Visual Studio 2012.

Figure A-3 summarizes the techniques for using the MMABooks database with SQL Server Express LocalDB. To do that, you can simply add the MMABooks.mdf file to a project. Then, when the Data Source Configuration Wizard starts, you can complete the wizard to create a data source with a connection string that points to the included database as shown in chapter 18. Or, you can cancel out of this wizard if you're writing your own data access code as shown in chapter 20.

Of course, you can also use the MMABooks database with other editions of SQL Server 2012. If you already have SQL Server 2012 Express installed on your PC, for example, you can use the database with that server. Otherwise, you can install and work with SQL Server Express as described in this figure. The Express Edition of SQL Server 2012 is free, and it provides all of the features of the full editions of SQL Server 2012.

Although you don't need to know much about how SQL Server Express works to use it, you should know that when you run the setup program, it creates an instance of SQL Server with the same name as your computer appended with SQLEXPRESS. For example, the copy of SQL Server on my system is named JOEL2\SQLEXPRESS. After this server is installed and started, you can create databases that are managed by the server. Then, you can connect to those databases from your C# applications using the generated server name or the name localhost\SqlExpress. Here, localhost indicates that the database server is running on the same PC as the application.

To create the MMABooks database, you can run the batch file named create_database.bat that's stored in the C:\Murach\C# 2012\Database directory when you download and install the files for this book as described in figure A-1. This batch file runs a SQL Server script named create_database.sql that creates the MMABooks database and attaches it to the SQL Server Express database server that's running on your computer.

Note, however, that if the database server on your system has a name other than the computer name appended with SQLEXPRESS, the batch file we provide won't work. But you can easily change it so it will work. To do that, just open the file in a text editor such as NotePad. When you do, you'll see a single command with this server specification:

```
sqlcmd -S localhost\SqlExpress -E -i create_database.sql
```

Then, you can just change this specification to the name of your server.
