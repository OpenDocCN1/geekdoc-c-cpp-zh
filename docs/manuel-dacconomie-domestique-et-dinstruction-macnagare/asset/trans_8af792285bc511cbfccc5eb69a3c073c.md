

![](img/59f8a99a90772f125fba7c8bc5614a94_57_0.png)

图 1-17 数据库引擎配置页面

- 17. 在“错误报告”页面上，您可以选择是否将 Windows 和 SQL Server 错误报告同时发送到 Microsoft 和您组织的企业报告服务器。

- 18. “安装配置规则”配置将运行，并确定是否存在可能阻止配置安装的阻塞问题。

- 19. 在“准备安装”页面上，您可以查看安装选择的摘要。将保存一个名为 ConfigurationFile.ini 的文本文件。您可以在安装其他数据库引擎实例时使用此文件来复制所选配置。单击“安装”以安装数据库引擎。安装完成后，您可能需要重新启动服务器。

**更多信息** 安装 SQL Server 数据库引擎

您可以在 http://msdn.microsoft.com/en-us/library/ms144269(v=SQL.110).aspx 上找到有关安装 SQL Server 数据库引擎的更多信息。

## 从命令提示符安装 SQL Server 2012

如您在第 1 课中所学，您也可以通过从提升的命令提示符执行 Setup.exe 来从命令提示符安装 SQL Server 2012。您通过命令行选项指定要安装的功能和其他配置设置。您可以在以下情况下使用命令提示符安装：

- 在本地计算机上安装、升级或删除 SQL Server 2012 的实例和共享功能。
- 安装、升级或删除故障转移群集实例。
- 从一个 SQL Server 2012 版本升级到另一个版本。
- 通过使用配置文件中的参数在计算机上安装 SQL Server 2012 实例。这样您可以将相同的配置部署到多台计算机。在故障转移群集的多个节点上安装 SQL Server 2012 时，这也很有用。

您可以在安装 SQL Server 2012 时将表 1-3 中列出的参数与 Setup.exe 一起使用。

| 参数 | 功能 |
|---|---|
| /ACTION | 值: INSTALL, UNINSTALL |
| /IACCEPTSQLSERVERLICENSETERMS | 接受 SQL 许可条件所必需 |
| /CONFIGURATIONFILE | 您可以指定要使用的配置文件。 |
| /FEATURES | 您可以指定要安装的功能。可用功能包括：<br>- SQL 安装 SQL Server 数据库引擎、复制、全文和数据质量服务器<br>- IS 集成服务功能<br>- AS 分析服务功能<br>- RS 报表服务功能<br>- DQC 数据质量客户端 |
| /ROLE | 您可以选择特定的设置角色。可用角色包括：<br>- AllFeaturesWithDefaults 将安装与 SQL Server 当前版本一起提供的所有功能<br>- SPI_AS_Existing 在现有 SharePoint Server 2010 场上将 Analysis Services 安装为 PowerPivot 命名实例<br>- SPI_AS_NewFarm 在新的 SharePoint Server 2010 场上将 Analysis Services 和数据库引擎安装为 PowerPivot 命名实例 |
| /INSTANCENAME | 您可以指定实例名称。 |
| /PID | 您可以指定产品密钥。如果未指定产品密钥，SQL Server 2012 将作为评估版安装。 |
| /QS | 安装以静默模式运行，没有用户界面；用于在 Server Core 操作系统上安装。 |
| /AGTSVCSTARTUPTYPE | SQL Server Agent 启动模式<br>自动<br>已禁用<br>手动 |
| /SQLSYSADMINACCOUNTS | 预配作为 sysadmin 角色成员的登录名 |
| /SQLSVCACCOUNT | SQL Server 服务帐户 |
| /SQLSVCPASSWORD | SQL Server 服务帐户密码 |
| /ISSVCACCOUNT | 集成服务服务帐户 |
| /ISSVCPASSWORD | 集成服务服务帐户密码 |
| /ASSVCACCOUNT | 分析服务服务帐户 |
| /ASSVCPASSWORD | 分析服务服务帐户密码 |
| /ASSYSADMINACCOUNTS | 分析服务的管理员凭据 |
| /RSSVCACCOUNT | 报表服务服务帐户 |
| /RSSVCPASSWORD | 报表服务服务帐户密码 |

例如，要安装 SQL Server 数据库引擎、复制和全文搜索功能，请使用以下语法：

```
Setup.exe /q /ACTION=Install /FEATURES=SQL /INSTANCENAME=MSSQLSERVER
/SQLSVCACCOUNT="<DomainName\UserName>" /SQLSVCPASSWORD="<StrongPassword>"
/SQLSYSADMINACCOUNTS="<DomainName\UserName>" /AGTSVCACCOUNT="NT AUTHORITY\Network Service" /IACCEPTSQLSERVERLICENSETERMS
```

> **更多信息** 从命令提示符安装 SQL Server 2012
> 您可以在 http://msdn.microsoft.com/en-us/library/ms144259(v=SQL.110).aspx#Install 上了解有关命令行安装的更多信息。

## 安装 SQL Server 集成服务

您使用 SQL Server 安装程序作为正常安装过程的一部分来安装 SQL Server 集成服务 (SSIS)，但只能在计算机上安装一个 SSIS 实例。您通过指定目标计算机名称来建立到 SSIS 的远程连接，如图 1-18 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_60_0.png)

图 1-18 到 SSIS 的远程连接

您还可以在以下情况下安装 SSIS：

- 您可以将 SSIS 添加到没有现有 SQL Server 2012 安装的计算机上，只要其满足必要的硬件和软件要求。
- 您可以在托管 SQL Server 2005 或 SQL Server 2008 的 SSIS 现有部署的计算机上安装 SQL Server 2012 的 SSIS。这是关于计算机上只能有一个 SSIS 实例的规则的唯一例外。
- 您可以将 SQL Server 2005 或 SQL Server 2008 的 SSIS 升级到 SQL Server 2012 的 SSIS。您将在第 4 章“迁移、导入和导出”中了解有关从早期版本的 SQL Server 升级的更多信息。

SSIS 的完整安装涉及添加以下共享功能：

- **SQL Server Data Tools** 安装您用于设计包的工具
- **管理工具 – 完整** 安装 SQL Server Management Studio，您使用它来管理包
- **客户端工具 SDK** 使您能够安装用于集成服务编程的托管程序集

当您在运行 64 位操作系统（例如 Windows Server 2008 R2）的计算机上安装 SSIS 时，它将仅安装 64 位运行时和工具，因此如果您需要以 32 位模式运行包，则必须选择安装 32 位运行时和工具。您可以通过在 64 位部署上安装 SQL Server Data Tools 共享功能来实现此目的。

您可以使用 Setup.exe 命令行实用工具，在 SQL Server 2012 的传统部署和 Server Core 部署中将 SSIS 添加到现有安装。例如，要将 SSIS 功能添加到默认 MSSQLSERVER 实例，请运行以下命令：

```
Setup.exe /qs /Action=Install /Features=IS /InstanceName=MSSQLServer /IAcceptSQLServerLicenseTerms
```

如果您的部署计划涉及设立专用于 ETL（提取、转换和加载）流程的服务器，则还应部署数据库引擎的本地实例，因为集成服务将包存储在 msdb 数据库中，并使用 SQL Server Agent 对这些包进行计划。如果您选择不安装数据库引擎的本地实例，SSIS 包将在启动它们的服务器上运行，而不是在专用 ETL 服务器上运行。

更多信息 安装集成服务
您可以在 http://msdn.microsoft.com/en-us/library/ms143731(v=SQL.110).aspx 上找到有关安装 SQL Server 集成服务的更多信息。

## 启用和禁用功能

您可以通过运行 SQL Server 安装中心来向现有 SQL Server 2012 部署添加功能，该中心位于 Microsoft SQL Server 2012 文件夹的配置工具文件夹中。您选择安装部分，然后选择“新 SQL Server 独立安装”或“向现有安装添加功能”。在指定 SQL Server 2012 安装介质的位置后，您将经历一个与安装新实例时使用的过程类似的过程。

运行安装程序以启用新功能时，请确保选择“向 SQL Server 2012 的现有实例添加功能”，如图 1-19 所示，而不是默认的“执行 SQL Server 2012 的新安装”。

![](img/59f8a99a90772f125fba7c8bc5614a94_61_0.png)

图 1-19 向 SQL Server 2012 的现有实例添加功能

