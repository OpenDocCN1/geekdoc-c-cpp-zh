Transact-SQL. For example, use the following Transact-SQL statement to enable Auto Close on the model database:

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

> **MORE INFO MODEL DATABASE**
> You can learn more about the model database at http://technet.microsoft.com/en-us/library/ms186388(SQL.110).aspx.

# # Distributed Transaction Coordinator

![](bbox=[0.08, 0.52, 0.11, 0.55])

Prior to deploying SQL Server 2012 on a failover cluster, you need to determine whether to create the Microsoft Distributed Transaction Coordinator (MSDTC) cluster resource. The MSDTC cluster resource is not required when you are installing only the Database Engine component, although it might be necessary if you are installing the Database Engine additional components, such as Integration Services, or if you intend to use distributed transactions. A distributed transaction is a transaction that runs across multiple servers. MSDTC is not required if transactions run across multiple instances hosted on the same server. You do not need MSDTC for instances that host only Analysis Services.

You configure MSDTC to function in a cluster by using Failover Cluster Manager, as shown in Figure 2-6. Failing to configure MSDTC by using the High Availability Wizard will not block you from installing SQL Server 2012 on a cluster, but application functionality might be impaired. You'll learn more about configuring clusters in Chapter 8, “Clustering and AlwaysOn.”

> **MORE INFO INSTALL MICROSOFT DISTRIBUTED TRANSACTION COORDINATOR**
> You can learn more about installing Microsoft Distributed Transaction Coordinator at http://msdn.microsoft.com/en-us/library/ms189910(v=sql.110).aspx.