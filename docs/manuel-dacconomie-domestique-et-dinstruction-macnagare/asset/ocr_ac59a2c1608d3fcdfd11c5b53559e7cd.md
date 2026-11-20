# Lesson 2: Managing Users and Database Roles

This lesson covers managing security principals at the database level, including database user accounts and fixed and flexible database roles. You learn about configuring contained users, a new feature of SQL Server 2012 granting database access with least privilege, and application roles.

# After this lesson, you will be able to:

+   - Administer database user accounts.
+   - Manage database roles.
+   - Configure contained users.
+   - Grant database access with least privilege.

Estimated lesson time: 60 minutes

# Database Users

Database users represent the identity of a SQL Server login when connected to a database. Each database user maps to a SQL Server login except in the special case of contained databases. You learn more about contained databases later in this lesson. You can configure a database user to use the same name as a login to simplify the process of quickly identifying the relationship between a database user and a SQL Server login. You can map a SQL Server login to only one database user in each database. You can map a single login to different users in different databases if you follow the “one database user per SQL Server login per database” rule. You can assign database-level permissions directly to database users. It is best practice to assign database-level permissions to database-level roles and then add database users to those roles.

A security principal requires the ALTER ANY USER permission on the database to be able to create database users. To create a database user by using SQL Server Management Studio when there is an existing SQL Server login, perform the following steps:

+   1. In SQL Server Management Studio, expand the Security node under the database in which you want to create the database user.
+   2. Right-click the Users node and click New User.
+   3. On the User Type drop-down menu, ensure that SQL User With Login is selected. Click the ellipsis (...) button next to Login Name and then click Browse. In the Browse For Objects dialog box, select the SQL login that you want to map to the database user and then click OK. Click OK again to close the Select Login dialog box.
+   4. In the Database User - New dialog box, shown in Figure 5-7, enter a user name and then click OK.