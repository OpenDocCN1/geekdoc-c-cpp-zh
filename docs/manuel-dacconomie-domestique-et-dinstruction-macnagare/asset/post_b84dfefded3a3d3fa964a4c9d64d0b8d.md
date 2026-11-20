
3. Which of the following features can you install if you are installing SQL Server 2012 Enterprise edition on a computer running Windows Server 2008 R2 SP1 Enterprise edition in the Server Core configuration? (Choose all that apply.)
- A. Database Engine Services
- B. SQL Server Replication
- C. Analysis Services
- D. Reporting Services

4. On which of the following operating systems can you deploy the 64-bit version of SQL Server 2012 Enterprise edition? (Choose all that apply.)
- A. Windows 7 Ultimate (x64) edition
- B. Windows Server 2008 R2 SP1 (x64) Standard edition
- C. Windows Server 2008 SP2 (x64) Enterprise edition
- D. Windows Server 2003 R2 (x64) Enterprise edition

5. You want to simulate read, write, checkpoint, backup, sort, and read-ahead activities for your organization's SQL Server 2012 deployment. Which of the following tools would you use to accomplish this goal?
- A. SQLIO
- B. SQLIOSim
- C. SQLIOStress
- D. chkdsk

## Lesson 2: Installing SQL Server and Related Services

This lesson covers the steps to consider when preparing an operating system disk for the deployment of SQL Server 2012. You'll also learn how to install the SQL Server Database Engine and SQL Server Integration Services and how to add and remove SQL Server features. You'll learn what steps we take to ensure that connectivity can be established from other computers to the SQL Server deployment.

After this lesson, you will be able to:

- Configure an operating system disk.
- Install SQL Server Database Engine.
- Install SQL Server Integration Services.
- Enable and disable SQL Server features.
- Verify connectivity to a SQL Server deployment.

Estimated lesson time: 60 minutes

### Configuring an Operating System Disk

Prior to installing SQL Server 2012, ensure that you properly configure the volume that hosts your operating system. When configuring the disk that hosts the operating system, consider the following factors:

- Even if you are not installing the SQL Server 2012 program files on the volume that hosts the operating system, you must ensure that at least 4 GB is free for the temporary files used during SQL Server 2012 setup.
- Mirror (RAID 1) the disk that hosts the operating system. This will protect the operating system in case the disk fails.
- You should ensure that the operating system is up to date with all necessary service packs and updates prior to installing SQL Server 2012.

All editions of SQL Server 2012 require .NET Framework 3.5.1 to be present prior to installation. To install .NET Framework 3.5.1, you can either use the Features node of the Server Manager console on Windows Server 2008 and Windows Server 2008 R2 or run the following command from an elevated Windows PowerShell session when the ServerManager module is loaded:

```
Add-WindowsFeature NET-Framework-Core
```

To install .NET Framework 3.5.1 on a computer running a client operating system such as Windows 7, you must use Programs And Features in Control Panel and select Turn Features On And Off.

You should use NTFS as the file system for the computer that will host SQL Server 2012. NTFS enables you to use directory access control lists (ACLs) and Encrypting File System (EFS). If you use EFS, database files are encrypted under the account identity of the SQL Server service account (NT Service\MSSQLSERVER on Windows Server 2008 R2). If you need to alter the account associated with the SQL Server Service, you must decrypt any encrypted files and then re-encrypt them to the new service account.

Although SQL Server 2012 does support encryption, for additional security you can configure BitLocker full-disk encryption to encrypt the volumes that host the operating system, database program, and data files. If the physical security of the computer running SQL Server 2012 is ever compromised, BitLocker ensures that unauthorized users will find it difficult to recover data.

### Installing the SQL Server Database Engine

The SQL Server Database Engine is the heart of SQL Server 2012 deployment. The Database Engine stores, processes, and secures data. SQL Server 2012 supports up to 50 instances of Database Engine on a single computer. You must run setup from a user account that is directly or indirectly a member of the local Administrators group. If you are running Setup.exe from a network share, ensure that the account you are using has Read and Execute permissions on that share.

> **EXAM TIP**
> Remember permissions required to install SQL Server.

As Figure 1-13 shows, when you choose to install the SQL Server Database Engine feature, you don't need to install other features on the server. Depending on your needs, you might only need to install SQL Server Database Engine on a server. For example, it is likely that you'll actually manage the server remotely from your desktop computer by using SQL Server Management Studio.

![](img/59f8a99a90772f125fba7c8bc5614a94_53_0.png)

FIGURE 1-13 Database Engine install

To install SQL Server Database Engine on a computer, perform the following steps:

- 1. Ensure that the .NET Framework 3.5.1 feature is installed on the computer on which you will install SQL Server 2012.
- 2. Navigate to the volume that hosts the SQL Server installation files. Double-click Setup.exe. Provide consent at the UAC prompt.
- 3. On the SQL Server Installation Center page, click Installation.
- 4. On the Installation page of SQL Server Installation Center, shown in Figure 1-14, click New SQL Server Stand-Alone Installation Or Add Features To An Existing Installation.

![](img/59f8a99a90772f125fba7c8bc5614a94_54_0.png)

FIGURE 1-14 New SQL Server installation

- 5. The setup support rules run. These rules identify possible problems; for example, if the server needs to perform a restart operation due to the installation of other software, such as a security update. You can click Show Details to see the status of the rules.

- 6. Setup checks to see the availability of any updates to SQL Server 2012 through the Windows Update service. If setup is unable to contact a Windows Update server, it provides a warning message. You can click Next to bypass this screen.

- 7. Setup next installs the installation files and runs the Setup Support. Results are shown in Figure 1-15. Windows Firewall displays a warning, reminding you that you will need to configure Windows Firewall rules after the installation if you want to connect remotely to the Database Engine and other installed SQL Server 2012 features.

![](img/59f8a99a90772f125fba7c8bc5614a94_55_0.png)

FIGURE 1-15 Setup Support Rules

- 8. On the Product Key page, you can enter a product key.

> **NOTE EVALUATION EDITION**
> If you do not provide a product key at this stage, SQL Server 2012 will be installed as an evaluation edition.

- 9. On the License Terms page, you must select I Accept The License Terms to proceed with setup.

- 10. On the Setup Role page, choose SQL Server Feature Installation.

- 11. On the Feature Selection page, select Database Engine Services and click Next. You can use this page to select an alternate location to install SQL Server shared features.

- 12. On the Installation Rules page, you see that the installation rules run and determine whether there are any blocking issues. If there are none, click Next.

- 13. On the Instance Configuration Rules page, choose Instance ID and Instance Root Directory, as shown in Figure 1-16. This page also lists existing instances on the computer.

![](img/59f8a99a90772f125fba7c8bc5614a94_56_0.png)

FIGURE 1-16 Instance Configuration

- 14. Review the Disk Space Requirements page and click Next.

- 15. On the Server Configuration page, you can accept the default service accounts or configure alternate service accounts. You can also configure collation settings. The default collation on computers with the United States regional setting is SQL_Latin1_General_CP1_CI_AS. You can use this dialog box to customize collation settings.

- 16. On the Database Engine Configuration page, shown in Figure 1-17, click Add Current User or Add and specify which User or Group accounts should be delegated the SQL Server Administrators right. You can use this page to choose between Windows Authentication Mode and Mixed Mode; you can also select the other tabs on this page to specify the Data Directories and whether FILESTREAM support is enabled for Transact-SQL access.
