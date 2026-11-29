
- **SQL Server Data Tools** SQL Server Development Environment, formerly known as the Business Intelligence Development Studio, is a Visual Studio 2010 shell that enables you to create Analysis Services, Integration Services, and Report Server projects.

- **Client Tools Connectivity** Includes additional components for communication between servers and clients.

- **Integration Services** Facilitates the movement, integration, and transformation of data between data stores.

- **Client Tools Backward Compatibility** Includes SQL Distributed Management Objects, Decision Support Objects, and Data Transformation Services, all of which are discontinued or deprecated features that might be needed for backward compatibility.

- **Client Tools Software Development Kit (SDK)** Includes resources that developers can use.

- **Documentation Components** Installs the Help viewer, which can connect to the online library. You can also configure the Help viewer to download BOL from the Microsoft website, but BOL is not included as part of the SQL Server 2012 installation media.

- **Management Tools - Basic** Includes SQL Server Management Studio support for Database Engine, SQLCMD, SQL Server PowerShell, and Distributed Replay Administration Tool.

- **Management Tools - Complete** Includes SQL Server Management Studio support for Reporting Services, Analysis Services, Integration Services, SQL Server Profiler, Database Tuning Advisor, and SQL Server Utility Manager.

- **Distributed Replay Controller** Manages the actions of distributed replay clients.

- **Distributed Replay Client** Enables Multiple Distributed Replay clients to function in concert to simulate workloads against SQL Server instances.

- **SQL Client Connectivity SDK** Includes the SQL Server Native Client (ODBC/OLE DB) software development kit (SDK) for developing database applications.

- **Master Data Services** Provides the platform for integrating data from separate systems across an organization.

> **MORE INFO SQL SERVER 2012 FEATURES**
> You can find more about the features supported by each edition at http://msdn.microsoft.com/en-us/library/cc645993(v=SQL.110).aspx.

## Planning Scale Up versus Scale Out Basics

Scalability determines how well an application uses increased resources to increase capacity. For example, an application that comfortably handles the workload of 10 concurrent users on a dual-processor system might be able to handle the workload of more than 100 concurrent users comfortably on a 20-processor system if it scales well. Some applications do not scale well, and running those applications on increasingly powerful platforms might lead to only minor improvements in performance. Whether an application scales well is often a result of how it has been created, and in some cases, database administrators are unable to increase capacity by increasing hardware resources. There are two basic methods of increasing capacity of applications running on SQL Server 2012—scaling up and scaling out:

- ■ Scaling Up Involves increasing the system resources on the current server. For example, you might add additional and faster processors and more RAM as a method of improving capacity. As an Alternative, you might migrate the existing database to a newer, more powerful server.

- ■ Scaling Out Enables you to increase capacity by using multiple SQL servers. There are several ways in which you can scale out, including configuring peer-to-peer replication and AlwaysOn with readable secondaries.

There are many factors to consider when determining whether you should plan to scale up or scale out to increase capacity. In some situations, a single very powerful server might be more expensive than several less powerful servers. If the argument is purely financial, it might be better to scale out than to upgrade to very expensive, high-performance components. The drawbacks to scaling out include increased operating system and SQL Server licensing costs. Using multiple, less powerful, and less expensive servers is also likely to cost you more in electricity costs and costs associated with hosting an increased number of servers.

**MORE INFO SCALING OUT SQL SERVER**
You can learn more about scaling out SQL Server at http://msdn.microsoft.com/en-us/library/ms345392.aspx.

## Quick Check

- ■ What is the main difference between scaling up and scaling out?

## Quick Check Answer

- ■ Scaling up involves increasing capacity by upgrading the current hardware to more powerful hardware. Scaling out involves increasing capacity by deploying additional servers.

## Shrinking and Growing Databases

When configuring database size, you can choose to create a small database that grows as necessary or to create a fixed database size. The advantage of using a fixed database size is that you minimize file fragmentation. The disadvantage of using a fixed database size is that you might run into problems if the database grows in size over time and the space allocated to the database is filled.

You can view the size of the database and the space available for the database on the General page of the Database Properties dialog box, shown in Figure 1-2. You can use the sp_spaceused stored procedure to determine the database size and free space available on a database and to display the number of rows, disk space reserved, and disk space used by table, indexed view, or Service Broker queue.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_35_0.png)

FIGURE 1-2 Database free space

## Increasing Database Size

By default, database files automatically grow as they approach capacity. You can change this setting by editing the properties of a database and configuring the autogrowth settings shown in Figure 1-3. The drawback of allowing databases to grow automatically is that growth can lead to file fragmentation. File fragmentation can lead to degraded performance. A better technique when configuring a database is allocating more space to the database files because this will minimize fragmentation.

You can increase the size of database files manually on the Files page of Database Properties and use this page to increase the database's initial size. You can also use ALTER DATABASE to increase the size of a database manually. For example, to increase the size of the AdventureWorks2012 database, use the following code:

```
USE [master]
GO
ALTER DATABASE [AdventureWorks2012] MODIFY FILE
( NAME = N'AdventureWorks2012_Data' , SIZE = 256000KB )
GO
```

![](img/05f0b38c2e0ae151aa45ed17b07ef887_36_0.png)

FIGURE 1-3 Enable Autogrowth

## Decreasing Database Size

When a database is configured to autoshrink, Database Engine automatically shrinks databases that have free space. You configure the AUTO_SHRINK database option either by using the ALTER DATABASE statement or by configuring the database options, as shown in Figure 1-4. Autoshrink will cause indexes to become fragmented. If you remove a lot of data from database and want to reclaim space, it is often better from a performance perspective to shrink the database manually and then rebuild the indexes than it is to leave autoshrink on.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_36_1.png)

FIGURE 1-4 Configure Auto Shrink on a database

Shrinking data files enables you to recover space by moving data pages from the end of the file to the unused space closer to the front of the file. When the process has reclaimed enough free space at the file's end, the unallocated pages at the end of the file can be returned to the file system. You cannot make a database smaller than the size specified when it was originally created or smaller than the last specified size setting using a file-size-changing operation such as DBCC SHRINKFILE. For example, if you originally created a database that was 500 MB in size and it grew to 1000 MB, you cannot shrink the database to smaller than 500 MB even if you delete all data in the database.

To shrink a database, you must have membership in either the sysadmin fixed server role or the db_owner fixed database role. To shrink a database by using SQL Server Management Studio, perform the following steps:

- 1. Expand the Databases node and right-click the database you want to shrink.
- 2. Click Tasks, Shrink, and then Database. This opens the Shrink Database dialog box shown in Figure 1-5. This dialog box displays the available free space and the currently allocated space.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_37_0.png)

FIGURE 1-5 Shrink Database dialog box

You can use DBCC SHRINKDATABASE to shrink a database. For example, to shrink the AdventureWorks2012 database, you would use the following code:

```
USE [AdventureWorks2012]
GO
DBCC SHRINKDATABASE(N'AdventureWorks2012')
GO
```
