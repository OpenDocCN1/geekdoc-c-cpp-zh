# EXERCISE 2 Install Reporting Services

In this exercise, you use Windows PowerShell to install the web server role that Reporting Services uses and then deploy a new Reporting Services instance from the command line. To complete this exercise, perform the following steps:

+   1. Open an elevated PowerShell prompt and run the following command:

```
Import-module ServerManager
```

+   2. Run the following command:

```
Add-WindowsFeature Web-Server -IncludeAllSubFeature
```

+   3. Install a new instance of Reporting Services from the command line. Use the following options so that you don't have to perform post-installation configuration by using Reporting Services Configuration Manager.

+   - Install the SQL Server, Reporting Services, and Tools features.
+   - Use RPTVSR as the name of the instance.
+   - Use the NetworkService account for the Reporting Services, SQL Server, and SQL Server Agent service accounts.
+   - Set the Reporting Services startup type to Manual.
+   - Use the Default Native Mode Reporting Services installation mode.
+   - Configure the BUILTIN\\ADMINISTRATORS group for the SQL sysadmin accounts.

+   4. When the installation has finished, open Reporting Services Configuration Manager and verify that Reporting Services has deployed correctly and the service has started.

# Lesson Summary

+   - An Analysis Services instance in multidimensional and data mining mode supports OLAP databases.
+   - An Analysis Services instance in tabular mode supports the new tabular modeling feature.
+   - If you perform a file-only Reporting Services deployment, you must run the Reporting Services Configuration Manager.
+   - FILESTREAM enables you to store BLOB objects in the file system.
+   - FileTables are special types of tables that enable you to store files and directories directly in the database. These files and directories can be accessed through the Windows file system.
+   - Analysis Services and Reporting Services can be enhanced with SharePoint integration.
+   - You configure Integration Services security with the DCOM Configuration Tool.