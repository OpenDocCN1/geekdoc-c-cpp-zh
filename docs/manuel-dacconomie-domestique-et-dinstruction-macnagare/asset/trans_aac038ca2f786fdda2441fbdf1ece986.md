

你可以使用 Setup.exe 命令行实用工具，在 SQL Server 2012 的传统部署和 Server Core 部署中向现有安装添加功能。例如，要向默认 MSSQLSERVER 实例添加 Integration Services 功能，请运行以下命令：

```
Setup.exe /qs /Action=Install /Features=IS /InstanceName=MSSQLServer
/IAcceptSQLServerLicenseTerms
```

从 SQL Server 2012 删除功能与添加功能不同。不使用 SQL Server 安装中心，而是使用操作系统控制面板中的“程序和功能”。要从现有的 SQL Server 2012 安装中删除功能，请执行以下步骤:

- 1. 从控制面板打开“程序和功能”。
- 2. 右键单击 Microsoft SQL Server 2012，然后单击“卸载/更改”。
- 3. 在 SQL Server 2012 对话框中，选择“删除”。
- 4. 安装设置支持文件后，单击“确定”。
- 5. 在“选择实例”页面上，选择要从中删除功能的实例。
- 6. “选择功能”页面显示计算机上当前安装的所有功能。选择要删除的功能。图 1-20 显示了选定要删除的 Integration Services 和 SQL Server Data Tools 功能。

![](img/59f8a99a90772f125fba7c8bc5614a94_62_0.png)

### 图 1-20 从 SQL Server 2012 安装中删除功能

- 7. 删除规则将运行并确定是否存在任何阻止问题。如果没有阻止问题，则可以继续并删除功能。

你可以使用带有 /Action=Uninstall 选项的 Setup.com 命令行实用工具，从 SQL Server 2012 中删除功能。这适用于传统安装和运行 Server Core 的安装。例如，要从运行传统版或 Server Core 版 Windows Server 2008 R2 的计算机上的默认 MSSQLSERVER 实例中删除 Integration Services 功能，请使用以下命令：

```
Setup.exe /qs /Action=Uninstall /Features=TS /InstanceName=MSSQLSERVER
```

你可以通过运行“已安装的 SQL 功能发现报告”来确定 SQL Server 2012 上安装了哪些功能。可以通过 SQL Server 安装中心的“工具”菜单访问此报告。输出是写入 \Microsoft SQL Server\110\Setup Bootstrap\Log\<last setup session> 文件夹的 HTML 文件。SQL 功能发现报告如图 1-21 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_63_0.png)

### 图 1-21 功能发现报告

> **更多信息 向 SQL Server 2012 实例添加功能**
> 有关向 SQL Server 2012 实例添加功能的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/cc281940(v=SQL.110).aspx。

- 快速检查
  - 当 SQL Server 2012 安装在 Windows Server 2008 R2 的 Server Core 版本上时，你使用哪个命令来删除功能？

**快速检查答案**

- 当 SQL Server 2012 安装在 Windows Server 2008 R2 的 Server Core 版本上时，你使用带有 /Action=Uninstall 选项的 Setup.exe 命令来删除功能。

## 使用配置文件安装 SQL Server 2012

通过从配置文件安装 SQL Server 2012，可以标准化部署并创建启动 Setup.exe 的批处理文件。Configuration.ini 是一个文本文件。当从命令行执行 Setup.exe，或在 SQL Server 安装中心的“高级”部分中单击“基于配置文件安装”时，可以使用配置文件，如图 1-22 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_64_0.png)

### 图 1-22 基于配置文件安装

可以执行以下步骤生成配置文件:

- 1. 启动 Setup.exe。
- 2. 使用安装向导选择所有适当的功能和配置选项。这些设置将写入 Configuration.ini 文件，其路径将在 SQL Server 安装的“准备安装”页面上显示，如图 1-23 所示。此时可以单击“取消”，然后将 Configuration.ini 文件复制到其他位置，而无需执行实际安装。

![](img/59f8a99a90772f125fba7c8bc5614a94_65_0.png)

### 图 1-23 创建 ConfigurationFile.ini

> **更多信息 配置文件**
> 有关使用配置文件安装 SQL Server 2012 的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/dd239405(v=SQL.110).aspx。

## 测试连接

安装 SQL Server 2012 后，必须验证远程客户端是否可以与服务器交互。最简单的方法是使用 SQL Server 2012 客户端工具尝试建立连接。例如，图 1-24 说明了连接到运行在服务器 SQL-CORE 上的远程实例。

安装 SQL Server 2012 不会自动为已安装的相应服务配置防火墙规则；你必须在每个服务器上手动配置防火墙规则，或通过应用组策略来配置它们。可以在每个服务器上使用 advfirewall 防火墙上下文中的 Netsh.exe 命令行实用工具创建防火墙规则。在为 SQL Server 2012 配置防火墙规则时，可以选择两种方法之一。第一种方法是配置程序规则。第二种是配置端口规则。

![](img/59f8a99a90772f125fba7c8bc5614a94_66_0.png)

### 图 1-24 使用 SQL 客户端工具进行远程连接

配置程序规则时，你指定要允许访问的程序。例如，图 1-25 显示了一个针对数据库引擎的防火墙规则，其中包含 Sqlservr.exe 二进制文件的路径。

![](img/59f8a99a90772f125fba7c8bc5614a94_66_1.png)

### 图 1-25 数据库引擎防火墙规则

要为默认实例中默认位置安装的数据库引擎、分析服务、报表服务和集成服务配置程序规则:

- 数据库引擎: C:\Program Files\Microsoft SQL Server\MSSQL11.MSSQLSERVER\MSSQL\Binn\sqlservr.exe
- 分析服务: C:\Program Files\Microsoft SQL Server\MSAS11.MSSQLSERVER\OLAP\bin\msmdsrv.exe
- 集成服务: C:\Program Files\Microsoft SQL Server\110\DTS\Binn\MsDtsSrvr.exe
- 报表服务: C:\Program Files\Microsoft SQL Server\MSRS11.MSSQLSERVER\Reporting Services\ReportServer\bin\ReportingServicesService.exe

默认情况下，SQL Server 2012 名称实例使用动态端口。因为名称实例使用的端口每次启动数据库引擎时都可能更改，因此配置基于端口的规则可能具有挑战性。要解决此情况，你可以创建端口规则，或为实例配置数据库引擎以使用固定端口。

要将数据库引擎配置为使用固定端口，请执行以下步骤:

- 1. 打开 SQL Server 配置管理器。展开“SQL Server 网络配置”。展开要配置的数据库引擎实例的“协议”。双击 TCP/IP。
- 2. 在“IP 地址”选项卡上（如图 1-26 所示），找到要为其配置端口的 IP 地址。删除该 IP 地址的“TCP 动态端口”文本框中的任何值。在“TCP 端口”文本框中指定要使用的 TCP 端口。重启 SQL Server 实例以应用更改。

![](img/59f8a99a90772f125fba7c8bc5614a94_67_0.png)

### 图 1-26 配置数据库引擎端口

> **更多信息** 将数据库引擎配置为使用特定端口
> 有关在特定端口上使用数据库引擎的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/ms174440(v=SQL.110).aspx。

SQL 数据库引擎使用表 1-4 中列出的端口。

| 项目 | 端口 |
| :--- | :--- |
| 默认实例 | TCP 端口 1433。 |
| 默认配置中的名称实例 | 动态端口。可以将名称实例配置为使用固定 TCP 端口。 |
| 专用管理员连接 | TCP 端口 1434。 |
| SQL Server Browser 服务 | UDP 端口 1434。 |
| 通过 HTTP 终结点运行的 SQL Server 实例 | 用于 CLEAR_PORT 流量的 TCP 端口 80。用于 SSL_PORT 流量的 TCP 端口 443。 |
| Service Broker | TCP 端口 4022。 |
| 数据库镜像 | 由管理员选择。要确定端口，请执行以下查询: SELECT name, protocol_desc, port, state_desc FROM sys.tcp_endpoints WHERE type_desc = "DATABASE_MIRRORING"。 |
| 复制 | 默认实例的 TCP 端口 1433。 |
| Transact-SQL 调试器 | TCP 端口 135。 |

**考试提示**
请记住 TCP 端口 1433 和 1434 的用途。

报表服务、分析服务、集成服务和其他 SQL 功能使用的端口列于表 1-5 中。

| 项目 | 端口 |
| :--- | :--- |
| 分析服务 | 默认实例的 TCP 端口 2383 |
| SQL Server Browser 服务 | TCP 端口 2382: 仅用于分析服务名称实例 |
| 报表服务 Web 服务 | TCP 端口 80 |
| 配置为通过 HTTPS 使用的报表服务 | TCP 端口 443 |
| 集成服务: Microsoft 远程过程调用 | TCP 端口 135 |
| 集成服务运行时 | TCP 端口 135 |
| Microsoft 分布式事务协调器 (MS DTC) | TCP 端口 135 |
| SQL Server Management Studio 浏览到浏览器服务的连接 | UDP 端口 1434 |

