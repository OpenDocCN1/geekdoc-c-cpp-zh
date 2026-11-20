To perform forced failover by using SQL Server Management Studio, perform the following steps:

+   1. Connect to the server instance that hosts the secondary replica of the availability group you will make the primary replica.
+   2. Right-click the availability group and click Failover. This starts the Fail Over Availability Group Wizard.
+   3. On the Select New Primary Replica page, select the instance on which to perform failover.
+   4. On the Confirm Potential Data Loss page, shown in Figure 8-18, select Click Here To Confirm Failover With Potential Data Loss and click Next.

![](bbox=[0.19, 0.28, 0.68, 0.65])

FIGURE 8-18 Confirming potential data loss

You can use the ALTER AVAILABILITY GROUP statement with the FORCE_FAILOVER_ALLOW_DATA_LOSS option on the replica instance that you will make the primary instance to force failover. For example, to force failover of the AG-Alpha availability group, execute the following statement:

```
ALTER AVAILABILITY GROUP AG-Alpha FORCE_FAILOVER_ALLOW_DATA_LOSS;
```

You can use the Switch-SqlAvailabilityGroup PowerShell cmdlet with the AllowDataLoss option to force failover. For example, to force failover of availability group AG-Alpha to the SQL-D\AlwaysOn instance, execute the command:

```
Switch-SqlAvailabilityGroup -Path SQLSERVER:\SQL-D\AlwaysOn\AvailabilityGroups\AG-Alpha -AllowDataLoss
```