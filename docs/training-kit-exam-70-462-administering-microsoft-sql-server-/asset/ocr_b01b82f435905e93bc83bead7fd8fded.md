| /AGTSVCSTARTUPTYPE | SQL Server Agent Startup mode \n Automatic \n Disabled \n Manual |
| --- | --- |
| /SQLSYSADMINACCOUNTS | Provision logons to be members of the sysadmin role |
| /SQLSVCACCOUNT | SQL Server service account |
| /SQLSVCPASSWORD | SQL Server service account password |
| /ISSVCACCOUNT | Integration Services service account |
| /ISSVCPASSWORD | Integration Services service account password |
| /ASSVCACCOUNT | Analysis Services service account |
| /ASSVCPASSWORD | Analysis Services service account password |
| /ASSYSADMINACCOUNTS | Administrator credentials for Analysis Services |
| /RSSVCACCOUNT | Reporting Services service account |
| /RSSVCPASSWORD | Reporting Services service account password |

For example, to install the SQL Server Database Engine, Replication, and Full-Text Search features, use the following syntax:

```
Setup.exe /q /ACTION=Install /FEATURES=SQL /INSTANCENAME=MSSQLSERVER
/SQLSVCACCOUNT="DomainName\UserName" /SQLSVCPASSWORD="<strongPassword>"
/SQLSYSADMINACCOUNTS="DomainName\UserName" /AGTSVCACCOUNT="NT AUTHORITY\Network Service" /IACCEPTSQLSERVERLICENSETERMS
```

> **MORE INFO INSTALL SQL SERVER 2012 FROM THE COMMAND PROMPT**
> 
> You can learn more about command-line installations at http://msdn.microsoft.com/en-us/library/ms144259(v=SQL.110).aspx#Install.

# Installing SQL Server Integration Services

You use SQL Server setup to install SQL Server Integration Services (SSIS) as part of the normal installation process, but you can install only one instance of SSIS on a computer. You make remote connections to SSIS by specifying the target computer name, as shown in Figure 1-18.