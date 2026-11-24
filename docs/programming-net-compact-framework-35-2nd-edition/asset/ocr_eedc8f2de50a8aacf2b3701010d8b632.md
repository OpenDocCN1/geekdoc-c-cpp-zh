Return to the SQL Server Connectivity Management program and check the properties and spellings of your configuration.

If local access succeeds, the problem lies in configuring your device. From your device, try to browse to a known site, such as www.microsoft.com. If that fails, you have a general network connectivity problem. If it succeeds, the problem lies in connecting your device specifically to your server.

![](bbox=[0.33, 0.26, 0.64, 0.55])

FIGURE 8-4: Configuration Test Showing Successful Site Installation

# 8.2.2 Configuring Additional Components

The IIS authentication configuration that you specify determines the user-name that the SQL Server CE Server Agent uses when it connects to SQL Server and when it accesses the shared directory required by Merge Replication. This user must be able to log on to SQL Server and access the directory, which in turn must be shared. Your application is ready to connect when you have accomplished all of the following tasks.

+   - All operating system users and groups, if any, have been added.
+   - All SQL Server logons and groups have been added.
+   - The directory has been shared.
+   - Share permissions have been granted.