
## Getting Started with Microsoft SQL Server

The following describes the procedure for installing the free version of Microsoft SQL Server on a computer running Windows. Note that the procedure may vary, depending on what is already installed on your computer. There are two main steps:

- 1. Install SQL Server 2016 Express.
- 2. Install SQL Server 2016 Management Studio Express.

Microsoft SQL Server 2016 Express allows you to create databases. SQL Server 2016 Management Studio Express is a graphical interface that allows you to issue SQL commands to interact with the server and any databases you create.

### Installing SQL Server 2016 Express

The steps for installing SQL Server 2016 Express are as follows.

- 1. Go to microsoft.com/en-us/server-cloud/products/sql-server-editions.
- 2. Under EXPRESS, select DOWNLOAD.
- 3. Sign in to your Microsoft account. Create an account if you don’t have one.
- 4. Select your language, and then DOWNLOAD.
- 5. After the download completes, run the downloaded file. Accept the suggested download location, and then click OK.
- 6. Select installation type BASIC.
- 7. Select ACCEPT to accept the license terms.
- 8. Accept the install location, and click NEXT.
- 9. When the download completes, installation will automatically begin.
- 10. After installation completes, select CLOSE.

After this has completed, you will have SQL Server 2016 Installation Center installed.

### Installing SQL Server 2016 Management Studio Express

The steps for installing SQL Server 2016 Management Studio Express are as follows:

- 1. Open the SQL SERVER 2016 INSTALLATION CENTER application that was installed with SQL Server 2016 Express.
- 2. Select INSTALLATION on the left pane, then INSTALL SQL SERVER MANAGEMENT TOOLS.
- 3. Select DOWNLOAD SQL SERVER MANAGEMENT STUDIO (SSMS).
- 4. After the download completes, click RUN, then INSTALL.
- 5. When installation completes, click CLOSE.

After this has completed, you will have several new software apps installed, including SQL Server 2016 Management Studio.

### Using SQL Server 2016 Management Studio Express

When you open the SQL Server 2016 Management Studio application, you'll first see a Connect to Server window. This window allows you to establish a connection with the SQL Server 2016 Express instance that you already installed.

The Server Name will show the SQLEXPRESS instance you installed, and the Authentication will show Windows Authentication. The Server Type is Database Engine.

Click the CONNECT button.

After connecting, you'll need to create a database to work with. To do this, find the Object Explorer pane on the left side of the window, right-click the DATABASES line, and then select NEW DATABASE. In the New Database window, enter a name in the Database Name box (for example, FirstDatabase). Click the OK button. You will now see your new database under Databases.

To execute any desired SQL code, highlight your database and then click the NEW QUERY button. A new query window will open. You can enter any SQL code and then click the EXECUTE button. If you enter multiple SQL statements in the query window, you can highlight any number of individual statements and execute only the highlighted portion. The results of your query will be shown in either a Results pane or a Message pane after the query is executed. If there is data to be displayed, it will appear in a Results pane; otherwise, a status message will appear in a Message pane.

## Getting Started with MySQL

The following describes the procedure for installing the free version of MySQL on a Windows or Mac computer. Note that the procedure may vary, depending on what is already installed on your computer. There are two main pieces of software to install:

- 1. Install MySQL Community Server.
- 2. Install MySQL Workbench, version 5.2 or higher.

MySQL Community Server allows you to create databases. The MySQL Workbench is a graphical interface that allows you to issue SQL commands to interact with the server and any databases you create. At the time of this writing, MySQL Community Server is at version 5.7. MySQL Workbench is at version 6.3.

### Installing MySQL on Windows

This procedure will install MySQL Community Server and MySQL Workbench on a Windows computer.

The steps for installing are as follows:

- 1. Go to dev.mysql.com/downloads.
- 2. Under the MySQL Community Server heading, click DOWNLOAD.
- 3. Select the MICROSOFT WINDOWS platform, click the DOWNLOAD button next to WINDOWS (x86, 64-bit) MSI INSTALLER, and then click DOWNLOAD again.
- 4. If desired, log in to an Oracle web account, or create a new account. Otherwise, click JUST START MY DOWNLOAD. After the download completes, select the RUN button. The install setup wizard will start.
- 5. On the License Agreement pane, accept the terms and click NEXT.
- 6. On the Choosing a Setup Type pane, select the DEVELOPER DEFAULT option, and then click NEXT. This will install both MySQL Server and MySQL Workbench. Click NEXT.
- 7. If the Check Requirements pane appears, it may note additional installs necessary to meet requirements. Click EXECUTE to install the missing software. When installation of any missing software is complete, click NEXT.
- 8. On the Installation pane, click EXECUTE. When installation of all software completes, click NEXT.
- 9. On the Product Configuration pane, click NEXT.
- 10. On the Type and Networking pane, accept all defaults and click NEXT.
- 11. On the Accounts and Roles pane, enter a password, and then click NEXT.
- 12. On the Windows Service pane, accept all defaults and click NEXT.
- 13. On the Plugins and Extensions pane, accept all defaults and click NEXT.
- 14. On the Apply Server Configuration pane, click EXECUTE, and then click FINISH when done.
- 15. On the Product Configuration pane, click NEXT.
- 16. On the Connect to Server pane, click CHECK to verify the root user password, and then click NEXT.
- 17. On the Apply Server Configuration pane, click EXECUTE. When configuration completes, click FINISH.
- 18. On the Product Configuration pane, click NEXT.
- 19. On the Installation Complete pane, click FINISH.

After the above has completed, you will have MySQL Community Server and MySQL Workbench installed.

### Installing MySQL on a Mac

This procedure will install MySQL Community Server and MySQL Workbench on a Mac computer.

- 1. Go to dev.mysql.com/downloads.
- 2. Under the MySQL Community Server heading, click DOWNLOAD.
- 3. Select the MAC OS X platform, and then click the DOWNLOAD button next to the DMG ARCHIVE file.
- 4. If desired, log in to an Oracle web account, or create a new account. Otherwise, click JUST START MY DOWNLOAD. After the download completes, open the downloaded DMG file, and then open the PKG file it creates. The Install setup wizard for MySQL Community Server will start. On the Introduction pane, click CONTINUE.
- 5. On the License pane, click CONTINUE, and then AGREE.
- 6. On the Installation Type pane, click INSTALL. Make note of any temporary passwords you are given.
- 7. On the Summary pane, you'll see a message that installation is complete. MySQL Community Server has now been installed. Click Close. If desired, this service can be stopped or restarted at any time by selecting the MySQL icon in the Mac System Preferences app.
- 8. Return to dev.mysql.com/downloads.
- 9. Under the MySQL Workbench heading, click DOWNLOAD.
- 10. Select the MAC OS X platform, and then click the DOWNLOAD button next to the DMG ARCHIVE file. Click again to start the download. After the download completes, open the downloaded DMG file. In the window that pops up, drag the MySQLWorkbench.app icon to the Applications folder. Wait for the copy to complete.
- 11. Open the Mac System Preferences app and click the MySQL icon. Click the button to start MySQL Server if it is not already running.

### Using MySQL Workbench

When you first open MySQL Workbench after the initial install, you will need to establish a connection to the MySQL Server instance that you already installed.

To create a connection, select Connect to Database under the Database menu. On the Stored Connection dropdown, select the instance you installed, and then enter the password you created previously for your user.

After creating the connection, you'll need to create a database to work with. To do this, click the icon under the menu bar that says CREATE A NEW SCHEMA IN THE CONNECTED SERVER. Enter a desired database name, and then click APPLY. This will generate a script to create a new schema. Click APPLY to run the script. You will then see your new database under the list of schemas in the Navigator pane. You should then return to Manage Connections under the Database menu and enter the database you just created as the default schema. You can then highlight that database and create a new query to run any desired SQL against that database.

After entering a SQL statement in the Query pane, click the EXECUTE button, which looks like a lightning bolt. If you enter multiple statements in the window, you can highlight one individual statement and execute only the highlighted portion.

The results of your query will be shown under an Output or Result pane after the query is executed. If there is data to be shown, it will appear in a Result pane; otherwise, a status message will appear under an Output pane.
