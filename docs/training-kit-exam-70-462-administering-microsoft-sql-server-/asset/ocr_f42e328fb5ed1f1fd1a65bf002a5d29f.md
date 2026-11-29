+   - Setting the model database to OFFLINE.
+   - Setting the database or primary filegroup to READ_ONLY.
+   - Creating procedures, view, or triggers by using the WITH ENCRYPTION option.

You can configure the Recovery Model, Auto Close, Auto Shrink, and other options for all future databases that you create on an instance on the Options page of the model database in SQL Server Management Studio, as shown in Figure 2-5.

![](bbox=[0.18, 0.2, 0.64, 0.55])

# FIGURE 2-5 Model database properties

You can use the ALTER DATABASE statement with the SET RECOVERY option to configure the recovery option for the model database. For example, use the following Transact-SQL statement to modify the recovery model of the model database to FULL:

```
USE [master]
GO
ALTER DATABASE [model] SET RECOVERY FULL WITH NO_WAIT
GO
```

You can also configure the database recovery option to SIMPLE or BULK_LOGGED. You'll learn more about database recovery options in Chapter 3, “Configuring SQL Server 2012 Components.”

Auto Close determines whether a database is automatically closed and its resources freed when there are no connections to the database. You can use the ALTER DATABASE statement with the SET AUTO_CLOSE option to configure Auto Close for the model database by using