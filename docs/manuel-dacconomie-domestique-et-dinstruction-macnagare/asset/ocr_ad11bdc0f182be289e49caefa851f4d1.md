You can alter the frequency of database checkpoints at the instance level by configuring the recovery interval setting, as shown in Figure 11-19. You can also configure the recovery interval by using the sp_configure stored procedure and the recovery interval (min) option. You can alter the frequency of checkpoints at the database level by using the ALTER DATABASE statement with the SET TARGET_RECOVERY_TIME parameter.

![](bbox=[0.136, 0.166, 0.62, 0.513])

FIGURE 11-19 Recovery interval

> MORE INFO DATABASE CHECKPOINTS
> You can learn more about database checkpoints at http://msdn.microsoft.com/en-us/library/ms189573.aspx.

# Using Backup Devices

SQL Server supports writing backups to local volumes, network shares, and compatible tape drives. You can create a backup device by performing the following steps:

+   1. In SQL Server Management Studio, expand the Server Objects folder.
+   2. Right-click the Backup Devices node and then choose New Backup Device.
+   3. On the Backup Device page, shown in Figure 11-20, provide a device name. If backing up to a file location, provide the filename and path.