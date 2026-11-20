> **EXAM TIP**
> 
> You cannot perform a cross-architecture upgrade, so you cannot upgrade an x86 instance of SQL Server to an x64 instance, and you cannot upgrade an x64 instance to an x86 instance.

# # Upgrading from SQL Server 2005

The key to upgrading from SQL Server 2005 to SQL Server 2012 is ensuring that the host operating system supports SQL Server 2012. For example, you can't deploy SQL Server 2012 on Microsoft Windows Server 2003 or Windows Server 2003 R2, which are supported platforms for SQL Server 2005. The only operating systems that support both SQL Server 2005 and SQL Server 2012 are Windows Server 2008 and Windows Vista. Although it is possible to upgrade a Windows Server 2003 host to Windows Server 2008 and then perform an upgrade of SQL Server 2005 to SQL Server 2012, it takes substantially less effort to migrate databases hosted on a SQL Server 2005 on Windows Server 2003 instance to SQL Server 2012 running on a different host operating system.

Prior to performing an upgrade, ensure that SQL Server 2005 Service Pack 4 has been applied to the SQL Server 2005 instance. When planning an upgrade, keep in mind that the edition from which you are upgrading limits the edition to which you can upgrade. These limitations are as follows:

+   - SQL Server 2005 SP4 Enterprise Can upgrade to SQL Server 2012 Enterprise and Business Intelligence editions
+   - SQL Server 2005 SP4 Developer Can upgrade to SQL Server 2012 Developer edition
+   - SQL Server 2005 SP4 Standard Can upgrade to SQL Server 2012 Enterprise, Business Intelligence, and Standard editions
+   - SQL Server 2005 SP4 Workgroup Can upgrade to SQL Server 2012 Enterprise, Business Intelligence, Standard, and Web editions
+   - SQL Server 2005 SP4 Express (Express with Tools, Express with Advanced Services) Can upgrade to SQL Server 2012 Enterprise, Business Intelligence, Standard, Web, and Express editions

> **EXAM TIP**
> 
> Ensure that the host operating system of the instance you want to upgrade is running Windows Server 2008 or later because Windows Server 2003 and Windows Server 2003 R2 are not supported platforms for SQL Server 2012.