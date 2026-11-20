
You can't configure I/O affinity by using the ALTER SERVER CONFIGURATION statement and must instead use sp_configure with the affinity I/O mask option. Microsoft recommends that you do not modify affinity I/O mask from the default setting.

> **MORE INFO AFFINITY I/O MASK OPTION**
>
> You can learn more about the affinity I/O mask option at http://msdn.microsoft.com/en-us/library/ms189629(v=SQL.110).aspx.

> **EXAM TIP**
>
> Understand the difference between processor affinity and I/O affinity.

## Configuring Fill Factor

Fill factor determines the percentage of space on each leaf-level page that is filled with data when an index is created or rebuilt. The remaining space is used for future growth. Fill factor is configured as a percentage value between 1 and 100. The server-wide default is 0. Fill factor can be configured at the individual index level and at the server level. You will learn more about configuring indexes in Chapter 10, "Indexes and Concurrency."

> **NOTE FILL FACTOR**
>
> Fill factor values of 100 and 0 are functionally the same.

You can configure the default index fill factor on the Database Settings page of Server Properties, as shown in Figure 2-4. This configures the fill factor for that instance but not for other instances installed on the same computer.

You can set the instance-wide fill factor value by using the sp_configure stored procedure. You can change the fill factor only on an instance-wide basis when the advanced options value is set to 1. For example, to set the instance-wide fill factor configuration option to 90, use the following code:

```
sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
sp_configure 'fill factor', 90;
GO
RECONFIGURE;
GO
```

![](img/59f8a99a90772f125fba7c8bc5614a94_93_0.png)

FIGURE 2-4 Default index fill factor

## Database Configuration and Standardization

The model database serves as the template for all new databases that you create on an instance of SQL Server 2012. This includes the tempdb database, which the instance creates each time it starts. Creating a new database involves making a complete copy of the contents of the model database, including all database options such as recovery model, Auto Close, and Auto Shrink. Any modifications you make to the model database will apply to databases you create in the future.

> **EXAM TIP**
>
> Remember the purpose of each of the system databases.

The model database has the default options listed in Table 2-1.

TABLE 2-1 Model Database Default Settings

| Database Option | Default Value |
|---|---|
| ALLOW_SNAPSHOT_ISOLATION | OFF |
| ANSI_NULL_DEFAULT | OFF |
| ANSI_NULLS | OFF |
| ANSI_PADDING | OFF |
| ANSI_WARNINGS | OFF |
| ARITHABORT | OFF |
| AUTO_CLOSE | OFF |
| AUTO_CREATE_STATISTICS | ON |
| AUTO_SHRINK | OFF |
| AUTO_UPDATE_STATISTICS | ON |
| AUTO_UPDATE_STATISTICS_ASYNC | OFF |
| CHANGE_TRACKING | OFF |
| CONCAT_NULL_YIELDS_NULL | OFF |
| CURSOR_CLOSE_ON_COMMIT | OFF |
| CURSOR_DEFAULT | GLOBAL |
| Database Availability Options | ONLINE MULTI_USER READ_WRITE |
| DATE_CORRELATION_OPTIMIZATION | OFF |
| DB_CHAINING | OFF |
| ENCRYPTION | OFF |
| NUMERIC_ROUNDABORT | OFF |
| PAGE_VERIFY | CHECKSUM |
| PARAMETERIZATION | SIMPLE |
| QUOTED_IDENTIFIER | OFF |
| READ_COMMITTED_SNAPSHOT | OFF |
| RECOVERY | FULL |
| RECURSIVE_TRIGGERS | OFF |
| Service Broker Options | DISABLE_BROKER |
| TRUSTWORTHY | OFF |

You cannot alter the properties of the model database by:

- Adding files or filegroups or removing a primary filegroup, data file, or log file.
- Modifying the collation. The model database uses the server collation.
- Modifying the database owner. The model database is owned by dbo.
- Dropping the database.
- Dropping the guest user.
- Enabling change capture.
- Creating a database mirror.
- Renaming the model database or primary file group.
- Setting the model database to OFFLINE.
- Setting the database or primary filegroup to READ_ONLY.
- Creating procedures, view, or triggers by using the WITH ENCRYPTION option.

You can configure the Recovery Model, Auto Close, Auto Shrink, and other options for all future databases that you create on an instance on the Options page of the model database in SQL Server Management Studio, as shown in Figure 2-5.

![](img/59f8a99a90772f125fba7c8bc5614a94_95_0.png)

FIGURE 2-5 Model database properties

You can use the ALTER DATABASE statement with the SET RECOVERY option to configure the recovery option for the model database. For example, use the following Transact-SQL statement to modify the recovery model of the model database to FULL:

```
USE [master]
GO
ALTER DATABASE [model] SET RECOVERY FULL WITH NO_WAIT
GO
```

You can also configure the database recovery option to SIMPLE or BULK_LOGGED. You'll learn more about database recovery options in Chapter 3, “Configuring SQL Server 2012 Components.”

Auto Close determines whether a database is automatically closed and its resources freed when there are no connections to the database. You can use the ALTER DATABASE statement with the SET AUTO_CLOSE option to configure Auto Close for the model database by using Transact-SQL. For example, use the following Transact-SQL statement to enable Auto Close on the model database:

```
USE [master]
GO
ALTER DATABASE [model] SET AUTO_CLOSE ON WITH NO_WAIT
GO
```

When you enable Auto Shrink, the Database Engine automatically shrinks databases that have free space. You can use the ALTER DATABASE statement with the SET AUTO_SHRINK option to configure Auto Shrink settings on the model database by using Transact-SQL. For example, use the following Transact-SQL statement to enable Auto Shrink on the model database:

```
USE [master]
GO
ALTER DATABASE [model] SET AUTO_SHRINK ON WITH NO_WAIT
GO
```

**MORE INFO MODEL DATABASE**

You can learn more about the model database at http://technet.microsoft.com/en-us/library/ms186388(SQL.110).aspx.

## Distributed Transaction Coordinator

Prior to deploying SQL Server 2012 on a failover cluster, you need to determine whether to create the Microsoft Distributed Transaction Coordinator (MSDTC) cluster resource. The MSDTC cluster resource is not required when you are installing only the Database Engine component, although it might be necessary if you are installing the Database Engine additional components, such as Integration Services, or if you intend to use distributed transactions. A distributed transaction is a transaction that runs across multiple servers. MSDTC is not required if transactions run across multiple instances hosted on the same server. You do not need MSDTC for instances that host only Analysis Services.

You configure MSDTC to function in a cluster by using Failover Cluster Manager, as shown in Figure 2-6. Failing to configure MSDTC by using the High Availability Wizard will not block you from installing SQL Server 2012 on a cluster, but application functionality might be impaired. You'll learn more about configuring clusters in Chapter 8, “Clustering and AlwaysOn.”

**MORE INFO INSTALL MICROSOFT DISTRIBUTED TRANSACTION COORDINATOR**

You can learn more about installing Microsoft Distributed Transaction Coordinator at http://msdn.microsoft.com/en-us/library/ms189910(v=sql.110).aspx.

![](img/59f8a99a90772f125fba7c8bc5614a94_97_0.png)

FIGURE 2-6 Configuring MSDTC by using Failover Cluster Manager

> > **Quick Check**
> >
> > - Which system database must you modify if you want all future databases to use the Full recovery model?
> >
> > **Quick Check Answer**
> >
> > - You must modify the model database because all new databases created on an instance inherit settings from the model database.

## Configuring Database Mail

Database Mail enables the SQL Server Database Engine to send email messages. Developers can use Database Mail to create database applications that can send email. Database Mail uses the SMTP protocol, so any compatible SMTP server can receive messages. Database Mail on SQL Server 2012 has the following properties:

- The Database Mail process is isolated from the SQL Server Database Engine. If the Database Mail process fails, SQL Server queues messages until it becomes available.
- Database Mail can use more than one target SMTP server. If one SMTP server is unavailable, Database Mail routes mail through another server.
- Database Mail is cluster aware and can be installed on failover clusters.
- You can configure multiple mail profiles within a SQL Server instance. SQL application developers choose an appropriate profile when sending messages.
