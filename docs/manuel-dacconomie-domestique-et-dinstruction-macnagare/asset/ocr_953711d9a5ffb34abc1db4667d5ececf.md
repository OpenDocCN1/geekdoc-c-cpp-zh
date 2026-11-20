**MORE INFO UPGRADE ADVISOR**
You can learn more about Microsoft SQL Server 2012 Upgrade Advisor at http://msdn.microsoft.com/en-us/library/ms144256(SQL.110).aspx.

# ## Preparing for Upgrade with Distributed Replay Utility

The Distributed Replay utility enables you to simulate mission-critical workloads. You can use it to determine how a test server will function before upgrading it to SQL Server 2012. You can also use it to determine whether any incompatibilities might occur between the application and SQL Server 2012. You learn more about the Distributed Replay utility in Chapter 9, “Troubleshooting SQL Server 2012.”

**MORE INFO DISTRIBUTED REPLAY UTILITY**
You can find out more about the Distributed Replay utility at http://msdn.microsoft.com/en-us/library/ff878702(SQL.110).aspx.

# ## Performing an Upgrade

An upgrade overwrites the existing version of SQL Server with SQL Server 2012. If you are upgrading a 64-bit version of SQL Server 2005, SQL Server 2008, or SQL Server 2008 R2, it is necessary to upgrade Analysis Services before upgrading the Database Engine. If you are upgrading an instance that has both these components by using the setup wizard, this will happen automatically.

You should take the following steps prior to upgrading to SQL Server 2012:

+   - Ensure that databases are in a consistent state by running appropriate database console commands (DBCC).
+   - Verify that the system databases are configured with AutoGrow enabled.
+   - Disable startup stored procedures and replication.
+   - Ensure that enough disk space exists on the system volume and on the volume that will host the SQL Server program files to perform the upgrade.

You can launch an upgrade from the Installation page of SQL Server Installation Center by clicking Upgrade From SQL Server 2005, SQL Server 2008, Or SQL Server 2008 R2. You can upgrade from the command line by using setup.exe with the /ACTION=UPGRADE parameter.

**MORE INFO UPGRADING THE DATABASE ENGINE**
You can learn more about upgrading the Database Engine at http://msdn.microsoft.com/en-us/library/bb933942(SQL.110).aspx.