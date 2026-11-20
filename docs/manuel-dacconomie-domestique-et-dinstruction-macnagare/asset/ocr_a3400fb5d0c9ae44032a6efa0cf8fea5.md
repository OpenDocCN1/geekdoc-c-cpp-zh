![](bbox=[0.214, 0.053, 0.755, 0.382])

# FIGURE 1-23 Create ConfigurationFile.ini

> **MORE INFO CONFIGURATION FILES**
> 
> You can learn more about installing SQL Server 2012 by using a configuration file at http://msdn.microsoft.com/en-us/library/dd239405(v=SQL.110).aspx.

# Testing Connectivity

After SQL Server 2012 is installed, you must verify that it is possible for remote clients to interact with the server. The simplest way of doing this is to attempt a connection by using the SQL Server 2012 client tools. For example, Figure 1-24 illustrates making a connection to a remote instance running on server SQL-CORE.

Installing SQL Server 2012 does not automatically configure firewall rules for the appropriate services installed; you must configure firewall rules manually on each server or configure them through the application of Group Policy. You can create firewall rules on each server by using the Netsh.exe command-line utility in the advfirewall firewall context. You can choose one of two approaches when configuring firewall rules for SQL Server 2012. The first approach is to configure program rules. The second is to configure port rules.