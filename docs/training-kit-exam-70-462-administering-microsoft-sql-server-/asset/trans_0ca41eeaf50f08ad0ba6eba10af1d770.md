

![](img/05f0b38c2e0ae151aa45ed17b07ef887_91_0.png)

图 2-3 服务器属性处理器页

通过 SQL Server Management Studio 配置亲和性时，不能为同一处理器同时配置处理器亲和性和 I/O 亲和性。可以使用 Transact-SQL 为同一处理器配置处理器亲和性和 I/O 亲和性，但不推荐这样做，并且会降低性能。

要根据服务器工作负载将 SQL 辅助角色线程分布到 CPU 2 和 CPU 3，请使用以下 Transact-SQL 语句：

```
ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 2, 3
```

要根据服务器工作负载将 SQL 辅助角色线程分布到所有 CPU，请使用以下命令：

```
ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = AUTO
```

> **更多信息：亲和性**
> 您可以在 http://technet.microsoft.com/en-us/library/ms186255(SQL.110).aspx 上了解有关处理器亲和性的更多信息。

您也可以在 Transact-SQL 中将 sp_configure 与 affinity mask 选项结合使用来配置处理器亲和性。当处理器数量超过 32 个时使用的 affinity mask 选项和 affinity64 mask 选项将在未来版本的 SQL Server 中删除，应尽可能避免使用，因为它们只能用于最多拥有 64 个处理器的服务器。

不能使用 ALTER SERVER CONFIGURATION 语句配置 I/O 亲和性，而必须改用 sp_configure 和 affinity I/O mask 选项。Microsoft 建议您不要修改 affinity I/O mask 的默认设置。

> **更多信息：AFFINITY I/O MASK 选项**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms189629(v=SQL.110).aspx 上了解有关 affinity I/O mask 选项的更多信息。

> **考试提示**
> 了解处理器亲和性和 I/O 亲和性之间的区别。

## 配置填充因子

填充因子决定在创建或重建索引时，每个叶级页面上用于存储数据的空间百分比。剩余空间用于未来增长。填充因子配置为 1 到 100 之间的百分比值。服务器范围的默认值为 0。填充因子可以在单个索引级别和服务器级别进行配置。您将在第 10 章“索引和并发”中了解有关配置索引的更多信息。

> **注意：填充因子**
> 填充因子值 100 和 0 在功能上相同。

您可以在服务器属性的数据库设置页面上配置默认索引填充因子，如图 2-4 所示。这会为该实例配置填充因子，但不会为安装在同一台计算机上的其他实例配置。

您可以使用 sp_configure 存储过程设置实例范围的填充因子值。只有在高级选项值设置为 1 时，才能在实例范围内更改填充因子。例如，要将实例范围的填充因子配置选项设置为 90，请使用以下代码：

```
sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
sp_configure 'fill factor', 90;
GO
RECONFIGURE;
GO
```

![](img/05f0b38c2e0ae151aa45ed17b07ef887_93_0.png)

图 2-4 默认索引填充因子

## 数据库配置和标准化

模型数据库是您在 SQL Server 2012 实例上创建的所有新数据库的模板。这包括 tempdb 数据库，实例在每次启动时都会创建该数据库。创建新数据库涉及对模型数据库的内容进行完整副本，包括所有数据库选项，例如恢复模型、自动关闭和自动收缩。您对模型数据库所做的任何修改都将应用于您将来创建的数据库。

> 请记住每个系统数据库的用途。

模型数据库具有表 2-1 中列出的默认选项。

表 2-1 模型数据库默认设置

| 数据库选项 | 默认值 |
| --- | --- |
| ALLOW_SNAPSHOT_ISOLATION | OFF |
| ANSI_NULL_DEFAULT | OFF |
| ANSI_NULLS | OFF |
| ANSI_PADDING | OFF |
| ANSI_WARNINGS | OFF |
| ARITHABORT | OFF |
| AUTO_CLOSE | OFF |
| AUTO_CREATE_STATISTICS | ON |
| AUTO_SHRINK | OFF |
| AUTO_UPDATE_STATISTICS | ON |
| AUTO_UPDATE_STATISTICS_ASYNC | OFF |
| CHANGE_TRACKING | OFF |
| CONCAT_NULL_YIELDS_NULL | OFF |
| CURSOR_CLOSE_ON_COMMIT | OFF |
| CURSOR_DEFAULT | GLOBAL |
| Database Availability Options | ONLINE MULTI_USER READ_WRITE |
| DATE_CORRELATION_OPTIMIZATION | OFF |
| DB_CHAINING | OFF |
| ENCRYPTION | OFF |
| NUMERIC_ROUNDABORT | OFF |
| PAGE_VERIFY | CHECKSUM |
| PARAMETERIZATION | SIMPLE |
| QUOTED_IDENTIFIER | OFF |
| READ_COMMITTED_SNAPSHOT | OFF |
| RECOVERY | FULL |
| RECURSIVE_TRIGGERS | OFF |
| Service Broker Options | DISABLE_BROKER |
| TRUSTWORTHY | OFF |

您不能通过以下方式更改模型数据库的属性：

- 添加文件或文件组，或删除主文件组、数据文件或日志文件。
- 修改排序规则。模型数据库使用服务器排序规则。
- 修改数据库所有者。模型数据库由 dbo 拥有。
- 删除数据库。
- 删除来宾用户。
- 启用更改捕获。
- 创建数据库镜像。
- 重命名模型数据库或主文件组。
- 将模型数据库设置为 OFFLINE。
- 将数据库或主文件组设置为 READ_ONLY。
- 使用 WITH ENCRYPTION 选项创建过程、视图或触发器。

您可以在 SQL Server Management Studio 中模型数据库的选项页面上，为在实例上创建的所有未来数据库配置恢复模型、自动关闭、自动收缩和其他选项，如图 2-5 所示。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_95_0.png)

图 2-5 模型数据库属性

您可以使用带有 SET RECOVERY 选项的 ALTER DATABASE 语句来配置模型数据库的恢复选项。例如，使用以下 Transact-SQL 语句将模型数据库的恢复模型修改为 FULL：

```
USE [master]
GO
ALTER DATABASE [model] SET RECOVERY FULL WITH NO_WAIT
GO
```

您还可以将数据库恢复选项配置为 SIMPLE 或 BULK_LOGGED。您将在第 3 章“配置 SQL Server 2012 组件”中了解有关数据库恢复选项的更多信息。

自动关闭决定在没有数据库连接时是否自动关闭数据库并释放其资源。您可以使用带有 SET AUTO_CLOSE 选项的 ALTER DATABASE 语句，通过 Transact-SQL 为模型数据库配置自动关闭。例如，使用以下 Transact-SQL 语句在模型数据库上启用自动关闭：

```
USE [master]
GO
ALTER DATABASE [model] SET AUTO_CLOSE ON WITH NO_WAIT
GO
```

启用自动收缩时，数据库引擎会自动收缩具有空闲空间的数据库。您可以使用带有 SET AUTO_SHRINK 选项的 ALTER DATABASE 语句，通过 Transact-SQL 在模型数据库上配置自动收缩设置。例如，使用以下 Transact-SQL 语句在模型数据库上启用自动收缩：

```
USE [master]
GO
ALTER DATABASE [model] SET AUTO_SHRINK ON WITH NO_WAIT
GO
```

> **更多信息：模型数据库**
> 您可以在 http://technet.microsoft.com/en-us/library/ms186388(SQL.110).aspx 上了解有关模型数据库的更多信息。

## 分布式事务协调器

![](img/05f0b38c2e0ae151aa45ed17b07ef887_96_0.png)

在故障转移群集上部署 SQL Server 2012 之前，您需要确定是否创建 Microsoft 分布式事务协调器 (MSDTC) 群集资源。仅安装数据库引擎组件时不需要 MSDTC 群集资源，但如果您要安装数据库引擎的其他组件（例如集成服务），或打算使用分布式事务，则可能需要它。分布式事务是运行于多个服务器之间的事务。如果事务在同一服务器上托管的多个实例之间运行，则不需要 MSDTC。对于仅托管分析服务的实例，不需要 MSDTC。

您使用故障转移群集管理器配置 MSDTC 以在群集中运行，如图 2-6 所示。未使用高可用性向导配置 MSDTC 不会阻止您在群集上安装 SQL Server 2012，但应用程序功能可能会受到影响。您将在第 8 章“群集和 AlwaysOn”中了解有关配置群集的更多信息。

> **更多信息：安装 Microsoft 分布式事务协调器**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms189910(v=sql.110).aspx 上了解有关安装 Microsoft 分布式事务协调器的更多信息。

