You can view the size of the database and the space available for the database on the General page of the Database Properties dialog box, shown in Figure 1-2. You can use the sp_spaceused stored procedure to determine the database size and free space available on a database and to display the number of rows, disk space reserved, and disk space used by table, indexed view, or Service Broker queue.

![](bbox=[0.165, 0.165, 0.645, 0.515])

FIGURE 1-2 Database free space

# Increasing Database Size

By default, database files automatically grow as they approach capacity. You can change this setting by editing the properties of a database and configuring the autogrowth settings shown in Figure 1-3. The drawback of allowing databases to grow automatically is that growth can lead to file fragmentation. File fragmentation can lead to degraded performance. A better technique when configuring a database is allocating more space to the database files because this will minimize fragmentation.

You can increase the size of database files manually on the Files page of Database Properties and use this page to increase the database’s initial size. You can also use ALTER DATABASE to increase the size of a database manually. For example, to increase the size of the AdventureWorks2012 database, use the following code:

```
USE [master]
GO
ALTER DATABASE [AdventureWorks2012] MODIFY FILE
( NAME = N'AdventureWorks2012_Data' , SIZE = 256000KB )
GO
```