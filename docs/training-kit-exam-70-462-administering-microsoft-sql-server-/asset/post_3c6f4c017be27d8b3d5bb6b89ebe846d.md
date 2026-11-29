
![](img/05f0b38c2e0ae151aa45ed17b07ef887_135_0.png)

FIGURE 3-3 Install and configure Reporting Services

- 17. On the Error Reporting page, click Next twice and then choose Install. Click Close to dismiss the Setup Wizard.

> **EXAM TIP**
> You can choose the Install And Configure option only if you have installed the web server role prior to attempting to install the Report Server instance and you are also installing the Database Engine on the same instance.

To install Reporting Services in the default configuration for native mode from the command line from the command prompt, by using the NetworkService account for both the Reporting Services service account and the SQL Server service account and assigning members of BUILTIN\ADMINISTRATORS SQL Server system administrator access, and by using the instance named RSPSV, use the following command:

```
setup /q /AcceptSQLServerLicenseTerms= /action=install /FEATURES=SQL,RS,TOOLS
/INSTANCENAME=RSPSV /SQLSYSADMINACCOUNTS="BUILTIN\ADMINISTRATORS"
/RSSVCACCOUNT="NetworkService" /SQLSVCACCOUNT="NetworkService" /AGTSVCACCOUNT="NetworkService"
/RSSVCSTARTUPTYPE="Manual" /RSINSTALLMODE="DefaultNativeMode"
```

> **MORE INFO REPORTING SERVICES**
> You can learn more about installing Reporting Services at http://msdn.microsoft.com/en-us/library/ms143711(SQL.110).aspx.

If you install Reporting Services Configuration Manager by using the Install And Configure option, Reporting Services is already configured for you. If you install Reporting Services by using the files-only installation option, you must run Reporting Services Configuration Manager, shown in Figure 3-4, to configure Reporting Services.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_136_0.png)

FIGURE 3-4 Reporting Services Configuration Manager

Using Reporting Services Configuration Manager, which you can launch from the Configuration menu, you can perform the following tasks:

- Configure the Reporting Services service account.
- Configure the Web Service URL, including Virtual directory, IP Address, TCP Port, SSL Certificate, and SSL Port.
- Configure the Report Server Database and database credential.
- Configure the Report Manager URL.
- Configure email settings, including Sender Address, Current SMTP Delivery Method, and SMTP Server.
- Configure the Execution Account. This is usually a domain account with minimal permissions that is used for retrieving external report data sources that do not require authentication and for unattended report processing.
- Configure Backup And Restore and update Reporting Services encryption keys.
- Configure Scale-out Deployment.

> MORE INFO REPORTING SERVICES CONFIGURATION
> You can learn more about Reporting Services Configuration at http://msdn.microsoft.com/en-us/library/ms157412(SQL.110).aspx.

## Deploying and Configuring SharePoint Integration

You can deploy Analysis Services and Reporting Services as shared services in a SharePoint farm. Deploying Analysis Services and Reporting Services enables you to use features such as PowerPivot for Microsoft SharePoint and Power View, a Reporting Services interactive report designer.

To deploy Reporting Services, Power View, and PowerPivot for SharePoint, you must install the following products:

- SharePoint Server 2010 Enterprise edition with Service Pack 1
- SQL Server 2012 Database Engine
- SQL Server 2012 Reporting Services and Reporting Services Add-in
- SQL Server 2012 PowerPivot for SharePoint

The host computer must be joined to the domain, and you must configure domain user accounts for the following services:

- SharePoint Web Services and Administrative Services
- Reporting Services
- Analysis Services
- Microsoft Excel Services
- Secure Store Services
- PowerPivot System Service

The SQL Server 2012 Database Engine can use a Virtual or Managed service account. To configure SharePoint 2010 and SQL Server 2012 integration, perform the following general steps:

- 1. Install a SharePoint Server 2010 SP1 Enterprise edition farm. Choose to configure the farm later by not running the SharePoint 2010 Product Configuration Wizard. This enables you to use the SQL Server 2012 Database Engine as the farm's database server.
- 2. Install the SQL Server 2012 Database Engine and PowerPivot for SharePoint, as shown in Figure 3-5.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_138_0.png)

FIGURE 3-5 Install SQL Server PowerPivot for SharePoint

- 3. Accept the default instance ID of PowerPivot and complete the SQL Server 2012 Installation Wizard.
- 4. Use the PowerPivot Configuration tool, available from the Configuration Tools folder and shown in Figure 3-6, to create the farm, a default web application, and a root site collection.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_138_1.png)

FIGURE 3-6 PowerPivot Configuration Tool

- 5. Verify that the farm is operational by navigating to Central Administration.
- 6. Run SQL Server 2012 setup again to install and configure Reporting Services and the Reporting Services Add-in.

- 7. SharePoint Site Administrators can extend SharePoint document libraries to use Business Intelligence (BI) content types. This can be done by performing the following steps:
- A. In Shared Documents or another document library, on the Library tab, click Library Settings. Under General Settings, click Advanced Settings. In Content Types, click Yes to enable management of content types.
- B. On the Library tab, click Library Settings. Under Content Types, click Add From Existing Site Content Types. Locate the Business Intelligence content type group and add BI Semantic Model Connection File and Report Data Source.

- 8. SharePoint Site Administrators create data connection files to launch Power View. This involves creating a BI semantic model connection (.bism) or a Reporting Services shared data source (.rds) as a data source for Power View.

> **MORE INFO SHAREPOINT INTEGRATION**
>
> You can learn more about SharePoint 2010 integration with SQL Server 2012 at http://msdn.microsoft.com/en-us/library/hh231671(SQL.110).aspx.

> ### Quick Check
>
> - Which mode should you select during the installation of Analysis Services if you want to support OLAP databases?

> ### Quick Check Answer
>
> - You should install Analysis Services in multidimensional and data mining mode if you want to use OLAP databases.

## Configuring SQL Server Integration Services Security

Integration Services enables you to run and schedule Integration Services packages in SQL Server Management Studio. You can install Integration Services only once on a computer, even if that computer hosts multiple instances. You can install Integration Services as a shared feature in the SQL Server Setup Wizard or install it from the command line by issuing the following command:

```
Setup.exe /q /iAcceptSQLServerLicenseTerms /Action=Install /Features=IS
```

In previous versions of SQL Server, all users in the Users group could access the Integration services. In SQL Server 2012, the service is secure by default, and, by default, only the built-in Administrators group can run Integration Services. You must use the DCOM Configuration tool (dcomcnfg.exe) to grant specific users access to SQL Server Integration Services (SSIS). To do this, perform the following steps:

- 1. Run Dcomcnfg.exe from the Search Programs and Files text box.
- 2. Expand the Component Services, Computers, My Computer, and DCOM Config nodes.
- 3. Right-click Microsoft SQL Server Integration Services 11.0 and choose Properties.
- 4. On the Security tab, shown in Figure 3-7, click Edit in Launch And Activation Permissions.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_140_0.png)

FIGURE 3-7 Use Dcomcnfg.exe for Integration Services permissions

- 5. Add users and assign permissions. You can assign the following permissions:
  - Local Launch
  - Remote Launch
  - Local Activation
  - Remote Activation

> MORE INFO INTEGRATION SERVICES
>
> You can learn more about Integration Services at http://msdn.microsoft.com/en-us/library/ms143731(SQL.110).aspx.
