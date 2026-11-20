

## 部署和配置 SharePoint 集成

你可以在 SharePoint 场中将 Analysis Services 和 Reporting Services 部署为共享服务。部署 Analysis Services 和 Reporting Services 可让你使用诸如适用于 Microsoft SharePoint 的 PowerPivot 和 Power View（Reporting Services 交互式报表设计器）等功能。

若要部署 Reporting Services、Power View 和适用于 SharePoint 的 PowerPivot，必须安装以下产品：

- SharePoint Server 2010 Enterprise 版 Service Pack 1
- SQL Server 2012 数据库引擎
- SQL Server 2012 Reporting Services 和 Reporting Services 外接程序
- SQL Server 2012 适用于 SharePoint 的 PowerPivot

主机计算机必须加入域，并且必须为以下服务配置域用户帐户：

- SharePoint Web 服务和管理服务
- Reporting Services
- Analysis Services
- Microsoft Excel Services
- 安全存储服务
- PowerPivot 系统服务

SQL Server 2012 数据库引擎可以使用虚拟服务帐户或托管服务帐户。要配置 SharePoint 2010 和 SQL Server 2012 集成，请执行以下常规步骤：

- 1. 安装 SharePoint Server 2010 SP1 Enterprise 版场。选择稍后配置场（即不运行 SharePoint 2010 产品配置向导）。这样你就可以使用 SQL Server 2012 数据库引擎作为场的数据库服务器。
- 2. 安装 SQL Server 2012 数据库引擎和适用于 SharePoint 的 PowerPivot，如图 3-5 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_138_0.png)

图 3-5 安装适用于 SharePoint 的 SQL Server PowerPivot

- 3. 接受 PowerPivot 的默认实例 ID 并完成 SQL Server 2012 安装向导。

- 4. 使用 PowerPivot 配置工具（可从“配置工具”文件夹获取，如图 3-6 所示）创建场、默认 Web 应用程序和根站点集合。

![](img/59f8a99a90772f125fba7c8bc5614a94_138_1.png)

图 3-6 PowerPivot 配置工具

- 5. 通过导航到“中央管理”验证场是否正在运行。

- 6. 再次运行 SQL Server 2012 安装程序以安装和配置 Reporting Services 和 Reporting Services 外接程序。

- 7. SharePoint 站点管理员可以扩展 SharePoint 文档库以使用商业智能 (BI) 内容类型。可以通过执行以下步骤完成此操作：

  - A. 在“共享文档”或其他文档库中，在“库”选项卡上，单击“库设置”。在“常规设置”下，单击“高级设置”。在“内容类型”中，单击“是”以启用内容类型管理。

  - B. 在“库”选项卡上，单击“库设置”。在“内容类型”下，单击“从现有站点内容类型添加”。找到商业智能内容类型组并添加 BI 语义模型连接文件和报表数据源。

- 8. SharePoint 站点管理员创建数据连接文件以启动 Power View。这涉及创建 BI 语义模型连接 (.bism) 或 Reporting Services 共享数据源 (.rsds) 作为 Power View 的数据源。

> **详细信息** SharePoint 集成
>
> 可以在 http://msdn.microsoft.com/en-us/library/hh231671(SQL.110).aspx 上了解有关 SharePoint 2010 与 SQL Server 2012 集成的详细信息。

> **快速检查**
>
> - 如果要支持 OLAP 数据库，在安装 Analysis Services 时应选择哪种模式？

> **快速检查答案**
>
> - 如果要使用 OLAP 数据库，应以多维和数据挖掘模式安装 Analysis Services。

## 配置 SQL Server Integration Services 安全性

Integration Services 使你能够在 SQL Server Management Studio 中运行和计划 Integration Services 包。即使计算机托管多个实例，也只能在计算机上安装一次 Integration Services。可以在 SQL Server 安装向导中将 Integration Services 安装为共享功能，也可以通过发出以下命令从命令行安装它：

```
Setup.exe /q /iAcceptSQLServerLicenseTerms /Action=Install /Features=IS
```

在早期版本的 SQL Server 中，Users 组中的所有用户都可以访问 Integration Services。在 SQL Server 2012 中，该服务默认安全；并且，默认情况下，只有内置的 Administrators 组可以运行 Integration Services。必须使用 DCOM 配置工具 (dcomcnfg.exe) 授予特定用户访问 SQL Server Integration Services (SSIS) 的权限。为此，请执行以下步骤：

- 1. 从“搜索程序和文件”文本框运行 Dcomcnfg.exe。
- 2. 展开“组件服务”、“计算机”、“我的电脑”和“DCOM 配置”节点。
- 3. 右键单击“Microsoft SQL Server Integration Services 11.0”，然后选择“属性”。
- 4. 在“安全”选项卡上（如图 3-7 所示），在“启动和激活权限”中单击“编辑”。

![](img/59f8a99a90772f125fba7c8bc5614a94_140_0.png)

图 3-7 使用 Dcomcnfg.exe 设置 Integration Services 权限

- 5. 添加用户并分配权限。可以分配以下权限：

  - 本地启动
  - 远程启动
  - 本地激活
  - 远程激活

> **详细信息** Integration Services
> 可以在 http://msdn.microsoft.com/en-us/library/ms143731(SQL.110).aspx 上了解有关 Integration Services 的详细信息。

## 管理全文索引

全文索引存储有关数据库表列中重要单词及其位置的信息。在 SQL Server 2012 中，全文引擎是 SQL Server 进程的一部分，而不是单独的数据库。每个表或索引视图只能创建一个全文索引。全文索引最多可包含 1,024 个列。

若要使用 SQL Server Management Studio 创建全文索引，请执行以下步骤：

- 1. 右键单击要在其上创建新全文索引的表，然后选择“设计”。
- 2. 从“表设计器”菜单中，单击“全文索引”以打开“全文索引”对话框。单击“添加”。按图 3-8 所示配置索引属性。

![](img/59f8a99a90772f125fba7c8bc5614a94_141_0.png)

图 3-8 全文索引

作为使用表设计器的替代方法，可以通过执行以下步骤运行全文索引向导：

- 1. 右键单击要为其配置全文索引的表，选择“全文索引”，然后选择“定义全文索引”。这将启动全文索引向导。
- 2. 在“选择索引”页上，为表选择唯一索引。
- 3. 在“选择表列”页上，选择要有资格进行全文查询的列，如图 3-9 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_142_0.png)

图 3-9 全文索引列

- 4. 在“选择更改跟踪”页上，选择是跟踪发生的更改、手动跟踪更改还是不跟踪更改。

- 5. 在“选择目录、索引文件组和停用词列表”页上，可以选择使用现有全文目录或创建新目录。还可以选择索引文件组和全文停用词列表。图 3-10 显示创建名为 NEWCATALOG 的新目录。

![](img/59f8a99a90772f125fba7c8bc5614a94_142_1.png)

图 3-10 新建全文目录

- 6. 在“定义填充计划”页上，可以为全文目录指定填充计划。

- 7. 在“摘要”页上，单击“完成”以完成新全文索引的创建。

可以使用 CREATE FULLTEXT INDEX 语句在表上创建全文索引。例如，若要在 AdventureWorks2012 数据库的 Production.ProductReview 表上创建 FULLTEXT 索引，并使用现有唯一索引 PK_ProductReview_ProductReviewID 中的 ReviewerName、EmailAddress 和 Comments 列，同时创建名为 production_catalog 的 FULLTEXT 目录，请使用以下语句：

```
USE AdventureWorks2012;
GO
CREATE FULLTEXT CATALOG production_catalog;
GO
CREATE FULLTEXT INDEX ON Production.ProductReview
(
ReviewerName, EmailAddress, Comments
)
KEY INDEX PK_ProductReview_ProductReviewID
ON production_catalog;
GO
```

若要删除全文索引，请右键单击托管全文索引的表，选择“全文索引”，然后选择“删除全文索引”。也可以使用 DROP FULLTEXT INDEX 语句删除全文索引。例如，若要删除前面示例中创建的索引，请使用以下查询：

```
DROP FULLTEXT INDEX ON Production.ProductReview
```

> **详细信息** 全文索引
> 可以在 http://msdn.microsoft.com/en-us/library/cc879306(v=SQL.110).aspx 上了解有关全文索引的详细信息。

## 配置 FILESTREAM

FILESTREAM 使基于 SQL Server 的应用程序能够将非结构化数据（例如图像和文档）存储在主机计算机的文件系统上。若要使用 FILESTREAM，必须创建或修改数据库以托管特殊类型的文件组，然后才能创建或修改表，以便它们可以使用带有 FILESTREAM 属性的 varbinary(max) 列。

应在以下条件下使用 FILESTREAM：

- 要存储的对象大于 1 MB。传统的 varbinary(max) 2 GB 限制不适用于存储在文件系统中的 BLOB（二进制大型对象）。
- 快速读取访问很重要。

