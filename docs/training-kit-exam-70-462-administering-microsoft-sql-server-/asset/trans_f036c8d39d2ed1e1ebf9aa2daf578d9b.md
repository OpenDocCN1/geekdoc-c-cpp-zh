

**考试提示**

在 2012 年，SQL Server 2012 和 Windows Server 2012 都将发布。SQL Server 2012 将率先发布。届时，Microsoft 将更新 70-462 考试，以反映产品与这些操作系统的配合使用情况。请关注本章中引用的 MSDN 页面链接，因为它们会定期更新，以反映 SQL Server 2012 在服务器和客户端操作系统上当前支持的操作系统配置。

## 处理器和 RAM 要求

了解处理器和 RAM 要求在为 SQL Server 配置硬件时很有帮助。在配置具有适当资源级别的虚拟机时也很有用。虽然可以使用最低处理器和 RAM 部署 SQL Server 2012，但这样做很可能会导致性能问题。SQL Server 2012 的 64 位版本和 32 位版本在最低要求方面的主要区别在于它们支持的处理器。SQL Server 2012 Enterprise、SQL Server 2012 Business Intelligence、SQL Server 2012 Standard、SQL Server 2012 Developer 和 SQL Server 2012 Web (64 位) 的 64 位版本都具有以下硬件要求：

- **处理器** 需要 AMD Opteron、AMD Athlon 64、支持 Intel EM64T 的 Intel Xeon 或支持 EM64T 的 Intel Pentium IV。
- **最低处理器速度** 最低为 1.4 GHz；推荐的处理器速度为 2.0 GHz 或更快。
- **最低 RAM** 最低为 1 GB；推荐的 RAM 为 4 GB 或更多。

SQL Server 2012 Express、Express with Tools 和 Express with Advanced Services 版的 64 位版本与其他 64 位版本具有相同的处理器要求，但要求最低 512 MB RAM，推荐 RAM 为 1 GB 或更多。

SQL Server 2012 Enterprise、SQL Server 2012 Business Intelligence、SQL Server 2012 Standard、SQL Server 2012 Developer 和 SQL Server 2012 Web 版的 32 位版本具有以下硬件要求：

- **处理器** 需要 Pentium III 兼容处理器或更新版本。
- **最低处理器速度** 最低为 1.0 GHz；推荐的处理器速度为 2.0 GHz 或更快。
- **最低 RAM** 最低为 1 GB；推荐的 RAM 为 4 GB 或更多。

在内存超过 3 GB 的 32 位系统上，应使用 /3GB 或 /PAE 启动开关。

SQL Server 2012 Express、Express with Tools 和 Express with Advanced Services 版的 32 位版本与其他 32 位版本具有相同的处理器要求，但要求最低 512 MB RAM，推荐 RAM 为 1 GB 或更多。

## 硬盘要求

SQL Server 2012 程序文件所需的存储空间取决于您安装的功能。如果完全安装，功能将占用表 1-2 中列出的磁盘空间。

### 表 1-2 功能硬盘要求

| 功能 | 使用的磁盘空间 |
|---|---|
| Analysis Services 和数据文件 | 345 MB |
| 客户端组件 | 1823 MB |
| 数据库引擎和数据文件、复制、全文搜索和数据质量服务 | 811 MB |
| Integration Services | 591 MB |
| Master Data Services | 243 MB |
| Reporting Services 和 Report Manager | 304 MB |

Windows Installer 在安装过程中会在系统驱动器上使用临时文件。安装过程在设置期间至少会占用系统驱动器 4 GB 的空间，即使 SQL Server 功能安装在不同的卷上。SQL Server 联机丛书 (BOL) 不包含在 SQL Server 2012 安装介质中，可以从 Microsoft 网站下载。下载后，BOL 将占用约 200 MB 的磁盘空间。

您可以在设置过程中配置存储功能的位置。图 1-1 显示了可在其中配置数据库引擎使用的目录和文件位置的对话框。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_30_0.png)

### 图 1-1 数据库引擎目录配置

## 在域控制器上安装 SQL Server 2012

虽然 Microsoft 不建议在充当域控制器的计算机上安装 SQL Server 2012，但在以下限制条件下，可以部署 SQL 2012：

- 域控制器上的 SQL 服务帐户不能在本地服务帐户下运行。
- 不能将安装了 SQL Server 2012 的成员服务器提升为域控制器。
- 不能将安装了 SQL Server 2012 的域控制器降级为成员服务器。
- SQL Server 安装程序无法在只读域控制器 (RODC) 上创建安全组或预配 SQL Server 服务帐户。在这种情况下，安装将失败。

## 软件要求

SQL Server 安装程序会安装某些先决条件软件功能。您必须获取并安装其他功能才能部署 SQL Server 2012。SQL Server 2012 具有以下软件要求：

- .NET 3.5 SP1 数据库引擎、Reporting Services、复制、Master Data Services、Data Quality Services 和 SQL Server Management Studio 所必需。SQL Server 安装程序不会安装它。
- .NET 4.0 SQL Server 2012 所必需。SQL Server 安装程序会为除 SQL Server Express 以外的所有版本安装它，SQL Server Express 将尝试从 Microsoft 网站下载安装文件。
- Windows PowerShell 2.0 SQL Server 2012 所必需。SQL Server 安装程序不会安装或启用它。
- Internet Explorer 7 或更高版本 Microsoft Management Console (MMC)、SQL Server Data Tools (SSDT)、Reporting Services 的报表设计器功能和 HTML 帮助所必需。它随 Windows Server 2008、Windows Server 2008 R2、Windows Vista 和 Windows 7 操作系统提供。

**更多信息 硬件和软件要求**

您可以在 http://msdn.microsoft.com/library/ms143506(v=SQL.110).aspx 上了解有关 SQL Server 2012 硬件和软件要求的更多信息。

## 虚拟化要求

当 Hyper-V 在以下操作系统上运行时，Microsoft 完全支持在 Hyper-V 下作为虚拟机运行的 SQL Server 2012：

- Windows Server 2008 SP2 (标准版、企业版、数据中心版)
- Windows Server 2008 R2 SP1 (标准版、企业版、数据中心版)

在传统部署上运行 SQL Server 2012 与在虚拟机中运行它的主要区别在于，Microsoft 建议在关闭虚拟机之前关闭在虚拟机中运行的 SQL 2012 实例。

**更多信息 虚拟化最佳实践**

您可以在 http://sqlcat.com/sqlcat/b/whitepapers/archive/2008/10/03/running-sql-server-2008-in-a-hyper-v-environment-best-practices-and-performance-recommendations.aspx 上了解有关 SQL Server 虚拟化最佳实践的更多信息。

## 设计安装

在安装 SQL Server 2012 之前，您需要知道要安装哪些组件（称为功能）才能实现您的目标。安装 SQL Server 2012 时有两种类型的功能可用：实例功能和共享功能。实例功能可以并行运行，并且是 SQL Server 2012 每个实例单独的。SQL Server 2012 Enterprise 版中提供以下实例功能：

- 数据库引擎服务 提供用于存储、处理和保护数据的核心服务；提供受控访问、快速事务处理和高可用性
- SQL Server 复制 允许将数据和数据库对象从一个数据库复制和分发到另一个数据库；支持数据库同步以保持一致性
- 全文和语义提取用于搜索 支持用于快速文本搜索的全文提取；支持用于关键短语和相似性搜索的语义提取
- 数据质量服务 便于使用计算机辅助和交互式方法来管理数据源质量和完整性
- Analysis Services 支持联机分析处理 (OLAP) 和数据挖掘
- Reporting Services – 本机 便于通过电子邮件和交互式 Web 格式创建、管理和交付报表

共享功能只需安装一次，即可在单个服务器上的所有实例中（在适当情况下）使用。共享功能如下：

- Reporting Services – SharePoint 通过 SharePoint 集成报表查看和管理。
- SharePoint 产品的 Reporting Services 外接程序 提供管理和用户界面，允许 SharePoint 与 SQL Server Reporting Services (SSRS) 之间进行集成。
- 数据质量客户端 与数据源质量和完整性服务进行交互。

