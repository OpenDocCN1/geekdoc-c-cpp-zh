

配置防火墙规则时，请确保限制防火墙规则范围，以便您向网络提供的功能只能由特定网络段上的主机访问。例如，您可以配置防火墙规则，使入站流量仅从您组织的内部网络或仅从您组织内部网络上的特定主机接受。您可以在 Windows 防火墙高级安全中规则属性的“范围”页面上配置防火墙规则范围，或使用 advfirewall 防火墙上下文中的 Netsh.exe 命令。

## 更多信息：配置防火墙以允许 SQL Server 访问

您可以在 http://msdn.microsoft.com/en-us/library/cc646023(v=SQL.110).aspx 上了解有关配置 Windows 防火墙以支持 SQL Server 2012 的更多信息。

连接问题可能比 Windows 防火墙高级安全阻止流量更基本。有时，连接问题是由您组织的网络基础设施发生故障（例如 DNS 服务器、路由器或交换机离线）引起的。如果您怀疑连接问题不在于远程 SQL 服务器，而在于网络基础设施，请执行以下测试以确定问题所在：

- 使用 Ipconfig.exe 命令行实用程序验证 IP 地址配置。您的客户端或目标 SQL Server 可能配置了错误的地址、子网掩码、默认网关或 DNS 服务器。
- 使用 Nslookup.exe 命令查询目标 SQL 服务器名称的 DNS 解析。在尝试此诊断步骤之前，请运行 ipconfig /flushdns 命令刷新 DNS 缓存，以确保查询是针对当前 DNS 区域数据运行的。
- 使用 Ping.exe 命令验证本地主机与服务器 IP 地址之间的网络连接。同时使用 IP 地址和完全限定域名 (FQDN) Ping 服务器。
- 尝试使用 telnet 实用程序连接到端口 1433 以建立连接。
- 使用 Sqlcmd.exe 连接到服务器。例如，要连接到服务器 SQL-B，请发出命令：
  `Sqlcmd.exe -S SQL-B`

## 更多信息：检查远程服务器连接选项

您可以在 http://msdn.microsoft.com/en-us/library/ms179383(v=SQL.110).aspx 上了解有关检查远程服务器连接选项的更多信息。

## 练习：准备并安装 SQL Server 2012

在本练习中，您将为 SQL Server 2012 的安装准备计算机，安装 SQL Server 数据库引擎，在运行 Server Core 安装选项的计算机上安装 SQL Server 2012，向现有 SQL Server 2012 部署添加功能，并验证客户端连接。

## 练习 1 为 SQL Server 2012 安装准备计算机

在本练习中，安装支持 SQL Server 2012 数据库引擎所需的角色和功能。要完成本练习，请执行以下步骤：

1. 使用 Kim Akers 域帐户登录到计算机 SQL-A。
2. 使用服务器管理器控制台安装 .NET Framework 3.5.1 功能。
3. 使用 Kim Akers 域帐户登录到计算机 SQL-B。
4. 从提升的 Windows PowerShell 会话中安装 .NET Framework 3.5.1 功能。

## 练习 2 安装 SQL Server 数据库引擎

在本练习中，在服务器 SQL-A 和 SQL-B 上安装 SQL Server 数据库引擎功能。要完成本练习，请执行以下步骤：

1. 使用 Kim Akers 域帐户登录到计算机 SQL-A 后，使用 Windows 资源管理器导航到托管 SQL Server 2012 安装文件的位置并运行 Setup.exe。当 UAC 提示时，提供同意。
2. 在 SQL Server 安装中心中，选择“安装”。选择“新的 SQL Server 独立安装”或“向现有安装添加功能”。
3. 安装设置支持文件后，在“产品密钥”页面上，将“评估”选为“指定免费版”选项。
4. 接受许可条款。当收到 SQL Server 安装程序无法搜索更新的警告时，单击“下一步”。
5. 在“设置支持规则”页面上，单击“下一步”。选择“SQL Server 功能安装”，如图 1-27 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_71_0.png)

图 1-27 安装角色

6. 在图 1-28 所示的“功能选择”页面上，选择安装以下功能和共享功能：
   - 数据库引擎服务
   - SQL Server 复制
   - 用于搜索的全文和语义提取
   - 数据质量服务
   - SQL Server 数据工具
   - 客户端工具连接
   - 集成服务
   - 管理工具 - 基础
   - 管理工具 - 完整

![](img/59f8a99a90772f125fba7c8bc5614a94_72_0.png)

图 1-28 功能选择

7. 在“实例配置”页面上，选择“默认实例”。
8. 在“服务器配置”页面上，接受默认的服务帐户设置。
9. 在图 1-29 所示的“数据库引擎配置”页面上，单击“添加当前用户”并确保选择了“Windows 身份验证模式”。

![](img/59f8a99a90772f125fba7c8bc5614a94_72_1.png)

图 1-29 默认服务帐户

10. 继续 SQL Server 2012 安装向导并安装 SQL Server 2012。
11. 安装完成后，重启计算机并使用 Kim Akers 域帐户登录。
12. 使用 Kim Akers 域帐户登录到计算机 SQL-B 后，重复本练习的步骤 1 到 5，然后继续下一步。
13. 在图 1-30 所示的“功能选择”页面上，选择安装以下功能和共享功能：
   - 数据库引擎服务
   - 客户端工具连接

![](img/59f8a99a90772f125fba7c8bc5614a94_73_0.png)

图 1-30 SQL-B 上的功能

14. 在“实例配置”页面上，选择“默认实例”。
15. 在“服务器配置”页面上，接受默认的服务帐户设置。
16. 在“数据库引擎配置”页面上，单击“添加当前用户”并确保选择了“Windows 身份验证模式”。
17. 继续 SQL Server 2012 安装向导并安装 SQL Server 2012。
18. 安装完成后，重启计算机并使用 Kim Akers 域帐户登录。

## 练习 3 在运行 Server Core 的计算机上安装 SQL Server 2012

在本练习中，在运行 Windows Server 2008 R2 Server Core SP1 的 Server Core 安装选项的计算机上安装 SQL Server 2012 数据库引擎、集成服务和连接功能。要完成本练习，请执行以下步骤：

1. 使用 Kim Akers 域帐户登录到计算机 SQL-CORE。
2. 确保可以访问 SQL Server 2012 安装介质。
3. 在命令提示符窗口中，切换到托管 SQL Server 2012 安装介质的卷。
4. 在命令提示符窗口中，键入以下命令：
   ```
   Setup.exe /qs /Action:Install /Features:SQLEngine,IS,Conn /InstanceName:MSSQLSERVER /SQLSYSADMINACCOUNTS="contoso\kim_akers" /IAcceptSQLServerLicenseTerms
   ```
5. 安装完成后，从计算机 SQL-CORE 注销。

## 练习 4 向 SQL-B 添加功能

在本练习中，您将向服务器 SQL-A 和 SQL-B 上的现有 SQL Server 2012 实例添加功能。要完成本练习，请执行以下步骤：

1. 使用 Kim Akers 域帐户登录到计算机 SQL-B。
2. 从“开始”菜单的 Microsoft SQL Server 2012 \配置工具文件夹中打开 SQL Server 安装中心。
3. 在“安装”页面上，选择“新的 SQL Server 独立安装”或“向现有安装添加功能”。
4. 指定 SQL Server 2012 安装介质的位置。
5. 设置支持规则运行后，在“产品更新”页面上单击“下一步”。
6. 在如图 1-31 所示的“安装类型”页面上，选择“向 SQL Server 2012 的现有实例添加功能”并选择 MSSQLSERVER 实例。

