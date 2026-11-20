

![](img/59f8a99a90772f125fba7c8bc5614a94_75_0.png)

### 图 1-31 向现有实例添加功能

- 7. 在“功能选择”页面上，添加集成服务功能。
- 8. 查看磁盘空间要求，并接受 SQL Server Integration Services 服务帐户的默认设置。执行安装，然后从服务器 SQL-B 注销。

## 练习 5 验证连接并安装 AdventureWorks

在此练习中，通过从服务器 SQL-A 远程连接到服务器 SQL-B 和 SQL-CORE 上的 SQL Server 2012 实例来验证远程连接，并安装 AdventureWorks 示例数据库。要完成此练习，请执行以下步骤：

- 1. 使用 Kim Akers 域帐户登录到计算机 SQL-A。
- 2. 打开 SQL Server Management Studio，并使用 Windows 身份验证连接到服务器 SQL-A 上的数据库引擎。
- 3. 在对象资源管理器中单击“连接”按钮。选择数据库引擎，然后连接到服务器 SQL-B 上的数据库引擎。
- 4. 在对象资源管理器中单击“连接”按钮。选择数据库引擎，然后连接到服务器 SQL-CORE 上的数据库引擎。
- 5. 验证对象资源管理器是否已连接到所有三台服务器上的数据库引擎，如图 1-32 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_76_0.png)

### 图 1-32 具有与三台服务器连接的对象资源管理器

- 6. 从以下位置将 AdventureWorks 示例数据库文件下载到服务器 SQL-A：http://go.microsoft.com/FWLink/?LinkId=251256。
- 7. 将 AdventureWorks2012_Data.mdf 文件复制到 C:\adventureworks2012 目录。
- 8. 在对象资源管理器中，右键单击“数据库”节点。单击“附加”，并指定 AdventureWorks2012_Data.mdf 的位置。
- 9. 在“附加数据库”页面上，单击日志文件的位置，然后单击“删除”。验证“附加数据库”对话框与图 1-33 相符，然后单击“确定”。

![](img/59f8a99a90772f125fba7c8bc5614a94_77_0.png)

### 图 1-33 附加 AdventureWorks 数据库

## 课程总结

- 承载操作系统的卷需要至少 4 GB 的可用空间来承载临时 SQL Server 2012 安装文件。
- 如果不输入产品密钥，SQL Server 2012 将作为评估版安装。
- 可以在单个服务器上安装最多 50 个数据库引擎实例。
- 可以在服务器上安装一个 SSIS 实例。
- 可以使用 Windows 资源管理器、通过命令行使用 Setup.exe 或通过 SQL Server 安装中心调用 SQL Server 安装程序，向现有安装添加功能。
- 可以通过命令行使用 Setup.exe 或使用控制面板中的“程序和功能”，从现有安装中删除功能。
- 必须创建防火墙规则以启用到 SQL Server 2012 功能的远程连接。
- 可以使用 SQL Server Management Studio 或 SQLCMD 验证到远程 SQL Server 2012 功能实例的连接。

## 课程复习

回答以下问题以测试您对本课信息的掌握情况。可以在本章末尾的“答案”部分找到这些问题的答案以及每个选项正确或错误的原因说明。

- 1. 你计划部署一台专用于 ETL（提取、转换和加载）进程的服务器。你希望确保 SSIS（SQL Server Integration Services）包将在该专用 ETL 服务器上运行，而不是在启动它们的任何其他服务器上运行。为了实现此目标，除了 SSIS 之外，必须在 ETL 服务器上安装以下哪个功能？
- A. 数据库引擎
- B. SQL Server 报表服务
- C. SQL Server 分析服务
- D. 客户端工具 SDK

- 2. 你已在运行 Windows Server 2008 R2 SP1 的服务器上安装了 SQL Server Integration Services (SSIS) 功能。如果要确保可以以 32 位模式运行包，必须安装以下哪个功能？
- A. 客户端工具 SDK
- B. 数据质量客户端
- C. SQL Server 数据工具
- D. 客户端工具向后兼容性

- 3. 你希望允许运行 Windows 7 的客户端上的 SQL Server Management Studio 访问运行 Windows Server 2008 R2 的服务器上的 SQL Server 分析服务。你已在默认位置安装了 SQL Server 分析服务。使用“带高级安全性的 Windows 防火墙”创建防火墙规则时，应使用以下哪个路径？
- A. C:\Program Files\Microsoft SQL Server\MSSQL11.MSSQLSERVER\MSSQL\Binn\sqlservr.exe
- B. C:\Program Files\Microsoft SQL Server\MSAS11.MSSQLSERVER\OLAP\bin\msmdsrv.exe
- C. C:\Program Files\Microsoft SQL Server\110\DTS\Binn\MsDtsSrvr.exe
- D. C:\Program Files\Microsoft SQL Server\MSRS11.MSSQLSERVER\Reporting Services\ReportServer\bin\ReportingServicesService.exe

- 4. 你想要从运行 Windows Server 2008 R2 操作系统且已安装数据库引擎和 SQL Server 分析服务的服务器中删除 SQL Server Integration Services。可以使用以下哪个工具来实现此目标？
- A. SQL Server Management Studio
- B. SQL Server Configuration Manager
- C. 控制面板中的“添加/删除程序”
- D. SQL Server 安装中心

- 5. 你希望在五台服务器上复制相同的 SQL Server 2012 安装配置。使用 SQL Server 安装程序生成以下哪个文件来实现此目标？
- A. Configuration.xml
- B. Setup.ini
- C. Setup.xml
- D. ConfigurationFile.ini

## 案例场景

在以下案例场景中，你将应用有关规划服务器安装和升级的知识。可以在本章末尾的“答案”部分找到这些问题的答案。

### 案例场景 1：规划 SQL Server 2012 部署

你的组织计划在多台服务器上部署 SQL Server 2012 Enterprise (x64) 作为生产数据库解决方案。Sam 在你的组织中担任数据库开发人员。作为其职责的一部分，Sam 需要测试生产 SQL Server 2012 实例上将提供的所有功能。Sam 有一台安装了 Windows 7 Enterprise (x64) 的笔记本电脑。

- 1. 可以在哪些操作系统上安装生产数据库？
- 2. 应在 Sam 的计算机上部署哪个版本的 SQL Server 2012？

### 案例场景 2：SQL Server 部署

你在 Contoso 的澳大利亚子公司工作。你需要部署六台 SQL Server 2012 服务器，分别在悉尼、珀斯和阿德莱德各两台，并且必须确保这些服务器的配置相同。

- 1. 在尝试安装 SQL Server 2012 之前，应确保每台服务器的操作系统磁盘上有多少可用空间？
- 2. 如果仅使用 SQL Server 安装介质，可以采取哪些步骤来确保悉尼、珀斯和阿德莱德的 SQL 服务器配置相同？

## 建议的实践

为了帮助你成功掌握本章中介绍的考试目标，请完成以下任务。

### 配置其他防火墙规则并生成功能发现报告

在尝试完成以下实践中的每个任务之前，列出你将采取的步骤来完成任务。完成任务后，评估你预测必要步骤的准确性。

- 实践 1 为 SQL Server Integration Services 配置和测试基于程序的防火墙规则，以便可以从服务器 SQL-A 管理服务器 SQL-CORE 上的 SSIS 实例。
- 实践 2 通过生成 HTML 格式的报告来验证服务器 SQL-A 上安装的功能。

### 在运行 Server Core 操作系统的计算机上向 SQL Server 2012 添加和删除功能以及添加数据库

在尝试完成以下实践中的每个任务之前，列出你将采取的步骤来完成任务。完成任务后，评估你预测必要步骤的准确性。

- 实践 1 从服务器 SQL-CORE 删除然后重新安装 SQL Server Integration Services 功能。
- 实践 2 在服务器 SQL-CORE 上安装 AdventureWorks 数据库。

