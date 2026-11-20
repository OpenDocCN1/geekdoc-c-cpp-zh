# Installing SQL Server 2012 on a Domain Controller

Although Microsoft does not recommend that you install SQL Server 2012 on a computer that functions as a domain controller, it is possible to deploy SQL 2012, given the following restrictions:

+   - SQL Service accounts on a domain controller cannot run under a local service account.
+   - You cannot promote a member server that has SQL Server 2012 installed to become a domain controller.
+   - You cannot demote a domain controller that has SQL Server 2012 installed to become a member server.
+   - SQL Server Setup is unable to create security groups or provision SQL Server service accounts on a read-only domain controller (RODC). Setup fails in this situation.

# Software Requirements

SQL Server Setup installs some prerequisite software features. You must obtain and install other features for deploying SQL Server 2012. SQL Server 2012 has the following software requirements:

+   - **.NET 3.5 SP1** Required for the Database Engine, Reporting Services, Replication, Master Data Services, Data Quality Services, and SQL Server Management Studio. It is not installed by SQL Server Setup.
+   - **.NET 4.0** Required for SQL Server 2012. It is installed by SQL Server Setup for all editions except SQL Server Express, which will attempt to download the installation files from the Microsoft website.
+   - **Windows PowerShell 2.0** Required for SQL Server 2012. It is not installed or enabled by SQL Server Setup.
+   - **Internet Explorer 7 or later** Required for Microsoft Management Console (MMC), SQL Server Data Tools (SSDT), Report Designer feature of Reporting Services, and HTML help. It is included with the Windows Server 2008, Windows Server 2008 R2, Windows Vista, and Windows 7 operating systems.

MORE INFO HARDWARE AND SOFTWARE REQUIREMENTS You can learn more about SQL Server 2012 hardware and software requirements at http://msdn.microsoft.com/library/ms143506(v=SQL.110).aspx.

# Virtualization Requirements

Microsoft fully supports SQL Server 2012 when it is run as a virtual machine under Hyper-V when Hyper-V is run on the following operating systems:

+   - Windows Server 2008 SP2 (Standard, Enterprise, Datacenter)
+   - Windows Server 2008 R2 SP1 (Standard, Enterprise, Datacenter)