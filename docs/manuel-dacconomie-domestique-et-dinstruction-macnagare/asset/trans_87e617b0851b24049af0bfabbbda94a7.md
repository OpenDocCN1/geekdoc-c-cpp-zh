

例如，要安装数据库引擎、复制、集成服务和连接功能，同时为 MSSQLServer 实例指定 Kim Akers Contoso 域帐户，请使用以下命令：

```
Setup.exe /qs /Action=install /Features=SQLEngine,Replication,IS,Conn /InstanceName=MSSQLSERVER /SQLSYSADMINACCOUNTS="Contoso\kim_akers" /IAcceptSQLServerLicenseTerms
```

> **有关在服务器核心上安装的更多信息**
> 
> 您可以在运行 Windows Server 2008 R2 服务器核心版本的计算机上了解有关安装 SQL Server 2012 的更多信息，网址为 http://msdn.microsoft.com/en-us/library/hh231669(v=sql.110).aspx。

## 服务器基准测试

在部署 SQL Server 2012 之前，您应确定 I/O 子系统的容量。SQLIO 是您可用于确定此容量的工具。SQLIO 的一个优点是，它允许您在部署 SQL Server 2012 之前识别硬件或 I/O 配置问题。SQLIO 允许您在一个或多个测试文件上测量 I/O，以测量每秒 I/O 次数 (IOPS)、吞吐量 (MB/s) 和延迟。SQLIO 通过读取和写入不同大小的文件来实现此目的。您可以增大文件大小以模拟数据库的预计大小。您可以通过逐渐增加负载来确定 I/O 子系统的饱和点。饱和点是 I/O 子系统容量的上限。

> **有关 SQLIO 教学视频的更多信息**
> 
> SQLIO 是一个需要复杂配置的复杂实用程序。您可以在 http://sqlserverpedia.com/blog/sql-server-performance-tuning/sqlio-tutorial/ 处的教学视频中了解有关 SQLIO 的更多信息。

如果在 Windows 7 或 Windows Server 2008 R2 上运行 SQLIO，则应在数据执行防护 (DEP) 中为 SQLIO 创建例外。为此，请转到控制面板中的系统属性，单击“高级”，然后单击“性能选项”，并选择“数据执行保护”选项卡。单击“添加”并指定 SQLIO.EXE 的路径，如图 1-8 所示。

> **有关 SQLIO 故障排除的更多信息**
> 
> 若要了解有关 SQLIO 故障排除的更多信息，请转到 TechNet 文章 http://social.technet.microsoft.com/wiki/contents/articles/1263.aspx。

![](img/59f8a99a90772f125fba7c8bc5614a94_45_0.png)

图 1-8 为 SQLIO 在 DEP 中创建例外

SQLIOSim 实用程序随 SQL Server 2012 产品安装一起提供，您可以在 SQL Server 2012 部署的 BINN 目录中找到它。SQLIOSim 执行类似任务，并取代了早期版本 SQL Server 中可用的 SQLIOStress 实用程序。您可以使用 SQLIOSim 对磁盘子系统执行可读性和完整性测试。它使您能够为 SQL Server 2012 部署模拟读取、写入、检查点、备份、排序和读取提前活动。如果您只想执行基准测试并确定存储系统的 I/O 容量，请使用 SQLIO。SQLIOSim 界面如图 1-9 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_45_1.png)

图 1-9 SQLIOSim

**有关 SQLIOSIM 的更多信息**
若要了解有关使用 SQLIOSim 的更多信息，请参阅 http://support.microsoft.com/kb/231619 处的知识库文章。

使用与您打算部署的数据库大小相似的测试文件。确保测试文件的总大小超过存储阵列中的缓存大小非常重要，使用小型测试文件可能会导致数据不准确，因为小文件的全部内容可能会在阵列中缓存。您还应运行足够长时间的测试以确保其有效性。与运行短时间测试相比，运行长时间测试更有可能检测到配置问题。许多企业存储系统使用自动调整的缓存。运行更长时间的测试有助于实现最佳缓存性能，从而让您更好地了解容量。

**有关 SQL Server 基准测试的更多信息**
若要了解有关 SQL Server 基准测试的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/ee410782.aspx 处的文档。

## 练习：为 SQL Server 2012 安装做准备

在本练习中，您将运行系统配置检查器并准备组策略，以支持启用数据库引擎远程管理的防火墙规则。

## 练习 1 系统配置检查器

在本练习中，请从 SQL Server 2012 安装介质运行系统配置检查器。要完成本练习，请执行以下步骤：

- 1. 使用 Kim Akers 域帐户登录到服务器 SQL-A。
- 2. 使用 Windows 资源管理器导航到托管 SQL Server 2012 安装文件的文件夹并打开 Setup.exe，同意 UAC 提示。
- 3. 在“规划”页上，打开系统配置检查器。
- 4. 安装支持规则后，单击“显示详细信息”以验证未发生任何失败或警告，如图 1-10 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_47_0.png)

图 1-10 系统配置检查器

## 练习 2 配置防火墙规则

在本练习中，请配置防火墙规则和连接安全规则，以启用对本培训套件练习中将使用的 SQL 服务器的远程管理。要完成本练习，请执行以下步骤：

- 1. 使用 Kim Akers 域帐户登录到服务器 DC。
- 2. 使用 Active Directory 用户和计算机创建名为 SQL-Servers 的新组织单位 (OU)。
- 3. 将计算机帐户 SQL-A、SQL-B 和 SQL-CORE 移动到该 OU，如图 1-11 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_47_1.png)

图 1-11 OU 配置

- 4. 使用组策略管理控制台在域中创建名为 SQL-POLICY 的组策略对象 (GPO)，并将其链接到 SQL-Servers OU。
- 5. 编辑 SQL-POLICY GPO。在“计算机配置\策略\Windows 设置\安全设置”节点下的“带高级安全性的 Windows 防火墙”中创建入站规则。此入站规则应具有以下属性：
  - 程序规则
  - 程序路径：C:\Program Files\Microsoft SQL Server\MSSQL11.MSSQLSERVER\MSSQL\Binn\sqlservr.exe
  - 允许连接
  - 域、专用和公用配置文件
  - 名称：SQL-RemoteManagement-Inbound
- 6. 右键单击 SQL-RemoteManagement-Inbound 规则并选择“属性”。在“范围”选项卡上的“远程 IP 地址”部分中，选择“这些 IP 地址”并输入 10.10.10.0/24 子网。验证对话框是否与图 1-12 匹配。

![](img/59f8a99a90772f125fba7c8bc5614a94_48_0.png)

图 1-12 防火墙范围配置

## 课程摘要

- 除 Express 版外，SQL Server 2012 的所有版本的最小 RAM 要求均为 1 GB，Express 版的最小 RAM 要求为 512 MB。
- SQL Server 2012 企业版、商业智能版和 Web 版只能在运行 SQL Server 2012 数据中心版、企业版、标准版和 Web 版的 Windows Server 2008 R2 SP1 和 Windows Server 2008 SP2 操作系统上运行。您可以在 Windows Server 2008 SP2 的 x86 版本上运行这些 SQL Server 2012 版本的 x86 版本，但不能在 x64 版本上运行。
- SQL Server 2012 的 x64 版本需要 AMD Opteron、AMD Athlon 64、支持 Intel EM64T 的 Intel Xeon 或支持 EM64T 的 Intel Pentium IV，最小处理器速度为 1.4 GHz，推荐速度为 2.0 GHz 或更高。SQL Server 2012 的 x86 版本需要 Pentium III 兼容或更新的处理器，最小速度为 1.0 GHz，推荐速度为 2.0 GHz 或更高。
- 纵向扩展涉及添加更好的硬件；横向扩展涉及添加更多 SQL 实例。
- 数据库默认配置为自动增长。您可以配置数据库以自动收缩，但这可能会导致索引碎片。
- 数据库使用主文件 (.mdf)、辅助文件 (.ndf) 和事务日志文件 (.ldf)。
- 当 SQL Server 2012 部署在 Windows Server 2008 R2 上时，默认情况下它使用虚拟帐户（即本地托管帐户）。您可以配置 SQL Server 2012 以使用现有的托管服务帐户。
- SQL Server 2012 可以安装在 Windows Server 2008 R2 SP1 的服务器核心配置中，尽管并非所有功能都受支持。
- 您可以使用 SQLIO 在 SQL Server 2012 部署之前对 I/O 子系统进行基准测试，并可以使用 SQLIOSim 模拟读取、写入、检查点、备份、排序和读取提前活动。

## 课程复习

回答以下问题以测试您对本课信息的掌握情况。您可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的原因说明。

- 1. SQL Server 2012 企业版的最小推荐 RAM 容量是多少？
  - A. 512 MB
  - B. 1 GB
  - C. 2 GB
  - D. 4 GB
  - E. 8 GB

- 2. 您可以在运行 Windows 7 Professional (x64) 操作系统的计算机上运行以下哪些 SQL Server 2012 版本？（全部选出。）
  - A. SQL Server 2012 (x64) 开发者版
  - B. SQL Server 2012 (x64) Web 版
  - C. SQL Server 2012 (x64) 企业版
  - D. SQL Server 2012 (x64) 标准版

