# Adding New Filegroups

To add a new filegroup to a database by using SQL Server Management Studio, perform the following steps:

+   1. In SQL Server Management Studio, right-click the database to which you want to add the filegroup and then choose Properties.

+   2. On the Filegroups page, click Add and then enter the name of the new filegroup, as shown in Figure 3-13.

![](bbox=[0.21, 0.22, 0.7, 0.59])

+   3. You can add new files to a filegroup on the Files page in the Database Properties dialog box.

You can use the ALTER DATABASE statement with the ADD FILEGROUP option to add filegroups to a database. For example, to add a new filegroup named Tertiary to the AdventureWorks2012 database, use the following query:

```
USE [master]
GO
ALTER DATABASE [AdventureWorks2012] ADD FILEGROUP [Tertiary]
GO
```