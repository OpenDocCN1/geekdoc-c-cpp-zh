# Adding Secondary Replicas

You can add secondary replicas to an existing availability group under the following conditions:

+   - The availability group has fewer than four secondary replicas.
+   - The primary replica of the availability group is online.
+   - You are connected to the Database Engine instance that will host the secondary replica.
+   - The Database Engine instance that will host the secondary replica can connect to the mirroring endpoint on the primary replica.
+   - You have enabled AlwaysOn Availability Groups on the Database Engine instance that will host the secondary replica.

To join a secondary replica to an availability group by using SQL Server Management Studio, perform the following steps:

+   1. On the Database Engine instance that hosts the secondary replica, right-click the secondary replica under the AlwaysOn High Availability\Availability Groups node and click Join To Availability Group.
+   2. In the Join Replica To Availability Group dialog box, verify the details and click OK.

You can use the ALTER AVAILABILITY GROUP Transact-SQL statement to join a secondary replica to an availability group. For example, to join the AG-Delta availability group, execute the following Transact-SQL statement on the Database Engine instance that hosts the secondary replica:

```
ALTER AVAILABILITY GROUP AG-Delta JOIN;
```

You can also use the Join-SqlAvailabilityGroup cmdlet to join a secondary replica to an availability group. For example, to join the SQL-E\AlwaysOn instance to the AG-Delta availability group, execute the command:

```
Join-SqlAvailabilityGroup -Path SERVER\SQL\SQL-E\AlwaysOn -Name 'AG-Delta'
```

> **MORE INFO SECONDARY REPLICAS**
> You can learn more about adding secondary replicas to availability groups at http://msdn.microsoft.com/en-us/library/ff878473.aspx.

# Using Availability Groups on Failover Cluster Instances

Although you must deploy availability groups on a host server that is a member of a Windows Server failover cluster, the instance on which you deploy availability groups is not usually a failover cluster instance. You can use availability groups with SQL Server failover cluster