
## Case Scenario 2

1. Use the following command-line command to install the MELBOURNE instance and set the account ADATUM\sam_abrolous as the SQL Server Administrator:

```
Setup.exe /qs /ACTION="Install" /FEATURES=SQL /InstanceName=Melbourne /SQLSYSADMINACCOUNTS="adatum\sam_abrolous" /IAcceptSQLServerLicenseTerms
```

2. You should use the following statement, remembering that the stored procedure needs to be executed from the msdb system database, to cycle the agent error log:

```
USE msdb;
GO
EXEC dbo.sp_cycle_agent_errorlog;
GO
```

3. You should use the following statement to cycle the SQL Server error log:

```
EXEC sp_cycle_errorlog;
GO
```

## Configuring SQL Server 2012 Components

### Exam objectives in this chapter:

- Configure additional SQL Server components.
- Manage and configure databases.

Microsoft SQL Server 2012 database administrators (DBAs) must be able to deploy not only the Database Engine but also Analysis Services and Reporting Services in either Native or SharePoint integrated mode. In this chapter, you learn about the new FileTable feature and configuring Integration Services security and support for FILESTREAM. As a DBA, you must also know how to create full-text indexes, design filegroups, partition tables and indexes, and how to configure transparent data encryption and data compression.

### Lessons in this chapter:

- Lesson 1: Configuring Additional SQL Server Components 106
- Lesson 2: Managing and Configuring Databases 125

### Before You Begin

To complete the practice exercises in this chapter, you must have:

- Completed the setup tasks for installing computers DC, SQL-A, SQL-B, and SQL-CORE as outlined in the introduction of this book.
- Completed the setup tasks outlined in the end-of-lesson practice exercises in Chapter 1, “Planning and Installing SQL Server 2012,” and Chapter 2, “Configuring and Managing SQL Server Instances.”

No additional configuration is required for this chapter.

### Lesson 1: Configuring Additional SQL Server Components

SQL Server 2012 is more than just the Database Engine. In this lesson, you learn how to deploy SQL Server 2012 Analysis Services, Reporting Services, SharePoint integration, full-text indexing, and SQL Server Integration Services and how to configure the FILESTREAM and FileTable features.

- Deploy and configure Analysis Services.
- Deploy and configure Reporting Services.
- Deploy and configure SharePoint integration.
- Manage full-text indexing.
- Configure SQL Server Integration Services security.
- Configure FILESTREAM and FileTable.

### Deploying and Configuring Analysis Services

When installing Analysis Services, you can choose whether to install it in multidimensional mode and data mining mode or in tabular mode, as shown in Figure 3-1. Mode is specific to an instance, and if you want to use more than one mode, it is necessary to install more than one Analysis Services instance. The difference between these modes is as follows:

- **Multidimensional and data mining mode** The default Analysis Services mode. Supports online analytical processing (OLAP) databases and data mining models.
- **Tabular mode** Supports new tabular modeling features. When installed using this mode, Analysis Services can host solutions built in the tabular model designer. Analysis Services in tabular mode is necessary when you want tabular model data access over a network.

You can install Analysis Services from the command line by using the /FEATURES=AS option. The /ASSERVERMODE can be set to MULTIDIMENSIONAL, TABULAR, or POWERPIVOT. For example, to create an instance named ASMulti with Analysis Services installed in multi-dimensional and data mining mode and configuring the Analysis Services service account as contoso\asaccount, and with contoso\kim_akers as the Analysis Services Administrator account, use the following command:

```
Setup.exe /q /IAcceptSQLServerLicenseTerms /Action=install /Features=AS
/ASSERVERMODE=MULTIDIMENSIONAL /INSTANCENAME=ASMulti /ASSVCACCOUNT=NetworkService
/ASSYSADMINACCOUNTS=contoso\kim_akers
```

![](img/05f0b38c2e0ae151aa45ed17b07ef887_132_0.png)

FIGURE 3-1 Multidimensional and data mining mode or tabular mode

To create an instance named ASTabular with Analysis Services installed in tabular mode, with the Analysis Services service account as NetworkService, and with contoso\kim_akers as the Analysis Services Administrator account, use the following command:

```
Setup.exe /q /IAcceptSQLServerLicenseTerms /Action=install /Features=AS /ASSERVERMODE=TABULAR /INSTANCENAME=ASTabular /ASSVCACCOUNT=NetworkService /ASSYSADMINACCOUNTS=contoso\kim_akers
```

Although the option isn't available in the dialog box displayed in Figure 3-1, you can also deploy Analysis Services in PowerPivot for SharePoint mode by using the /ASSERVERMODE=POWERPIVOT installation option.

> **MORE INFO INSTALLING ANALYSIS SERVICES**
>
> You can learn more about installing Analysis Services at http://msdn.microsoft.com/en-us/library/hh231722(SQL.110).aspx.

Analysis Services uses a managed service account when installed by default. You can also configure Analysis Services to use a domain or local user account:

- If Analysis Services will connect to network resources in the security context of the logon account, create a specific domain user account for use with Analysis Services. You can also use the NetworkService account. When you use this account, the account presents the local computer's credentials to remote servers. To grant access to this account, use the Computer account of the Analysis Server host.

If Analysis Services will not connect to external network resources, Analysis Services can be run using a local user account, a domain user account, a virtual account, or a managed service account.

Best practice is to run Analysis Services by using an account assigned the fewest possible privileges. You should avoid using the LocalService and NetworkService accounts in high-security environments because Analysis Services connection strings and passwords can be decrypted and are accessible to the Analysis Services logon account.

MORE INFO ANALYSIS SERVICES ACCOUNTS
You can learn more about Analysis Services accounts at http://msdn.microsoft.com/en-us/library/ms174905(SQL.110).aspx.

### Deploying and Configuring Reporting Services

To install a SQL Server Reporting Services (SSRS) Native Mode Report Server–only instance by using SQL Server Installation Center, perform the following general steps:

1. Open SQL Server Installation Center from the Configuration Tools folder.
2. Click Installation and then choose New SQL Server Stand-Alone Installation Or Add Features To An Existing Installation. Specify the location of the SQL Server 2012 installation files.
3. Click OK after the Setup Support Rules check runs.
4. Click Next on the Product Updates page.
5. Click Next on the Setup Support Rule page.
6. On the Installation Type page, choose Perform A New Installation Of SQL Server 2012.
7. On the Product Key page, enter the product key.
8. On the License Terms page, choose I Accept The License Terms.
9. On the Setup Role page, choose SQL Server Feature Installation.
10. On the Feature Selection page, choose Reporting Services - Native And Database Engine Services shown in Figure 3-2, and then click Next.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_134_0.png)

FIGURE 3-3 Install Reporting Services

11. On the Installation Rules page, click Next.
12. On the Instance Configuration page, provide a name for the Reporting Services instance.
13. On the Disk Space Requirements page, click Next.
14. On the Service Accounts page, review the Service Account configuration and then click Next.
15. On the Database Engine Configuration page, add the users who will hold the SQL Server Administrative role and then click Next.
16. On the Reporting Services Configuration page, shown in Figure 3-3, choose Install And Configure. You'll use this option only if you have already installed the necessary Web Server components.
