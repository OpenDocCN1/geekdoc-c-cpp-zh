# Lesson 2: Installing SQL Server and Related Services

This lesson covers the steps to consider when preparing an operating system disk for the deployment of SQL Server 2012. You'll also learn how to install the SQL Server Database Engine and SQL Server Integration Services and how to add and remove SQL Server features. You'll learn what steps we take to ensure that connectivity can be established from other computers to the SQL Server deployment.

After this lesson, you be able to:

+   - Configure an operating system disk.
+   - Install SQL Server Database Engine.
+   - Install SQL Server Integration Services.
+   - Enable and disable SQL Server features.
+   - Verify connectivity to a SQL Server deployment.

Estimated lesson time: 60 minutes

# Configuring an Operating System Disk

Prior to installing SQL Server 2012, ensure that you properly configure the volume that hosts your operating system. When configuring the disk that hosts the operating system, consider the following factors:

+   - Even if you are not installing the SQL Server 2012 program files on the volume that hosts the operating system, you must ensure that at least 4 GB is free for the temporary files used during SQL Server 2012 setup.
+   - Mirror (RAID 1) the disk that hosts the operating system. This will protect the operating system in case the disk fails.
+   - You should ensure that the operating system is up to date with all necessary service packs and updates prior to installing SQL Server 2012.

All editions of SQL Server 2012 require .NET Framework 3.5.1 to be present prior to installation. To install .NET Framework 3.5.1, you can either use the Features node of the Server Manager console on Windows Server 2008 and Windows Server 2008 R2 or run the following command from an elevated Windows PowerShell session when the ServerManager module is loaded:

```
Add-WindowsFeature NET-Framework-Core
```