if asynchronous-commit mode is used on the primary, or if the only available replica uses asynchronous-commit mode.

To perform manual failover by using SQL Server Management Studio, perform the following steps:

+   1. Connect to the server instance that hosts the secondary replica of the availability group that you will make the primary replica.
+   2. Right-click the availability group and click Failover. This starts the Fail Over Availability Group Wizard.
+   3. On the Select New Primary Replica page, shown in Figure 8-17, select the instance on which to perform failover and then click Next.

![](bbox=[0.22, 0.28, 0.7, 0.65])

# FIGURE 8-17 Manual failover

You can use the ALTER AVAILABILITY GROUP statement with the FAILOVER option on the replica instance that you will make the primary instance. For example, to perform manual failover of the AG-Alpha availability group, execute the following statement:

```
ALTER AVAILABILITY GROUP AG-Alpha FAILOVER;
```

You can use the Switch-SqlAvailabilityGroup PowerShell cmdlet to perform manual failover. For example, to perform manual failover of availability group AG-Alpha to the SQL-D\AlwaysOn instance, execute the command:

```
Switch-SqlAvailabilityGroup -Path SQLSERVER:\SQL\<SQL-D>\AlwaysOn\AvailabilityGroups\AG-Alpha
```