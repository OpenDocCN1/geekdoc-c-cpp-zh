

- 报表服务
- 集成服务

不能使用升级顾问检查桌面应用程序或加密存储过程的兼容性。只能在支持 SQL Server 2012 的主机操作系统上运行升级顾问。运行升级顾问时，选择要对实例上的哪些 SQL Server 组件进行检查，如图 4-1 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_183_0.png)

图 4-1 升级顾问

要运行升级顾问，请执行以下常规步骤：

1. 确保在要安装升级顾问的服务器上安装了 Microsoft .NET Framework 4.0 和 Transact-SQL ScriptDom。可以从 Microsoft 网站下载这些组件。
2. 从 SQL Server 安装中心的“规划”部分单击“安装升级顾问”来安装 SQL Server 2012 升级顾问。
3. 从“程序”菜单的 Microsoft SQL Server 2012 文件夹中运行 SQL Server 2012 升级顾问。
4. 在“欢迎使用 SQL Server 2012 升级顾问”页面上，单击“启动升级顾问分析向导”。在向导的第一页上，单击“下一步”。
5. 在“SQL Server 组件”页面上，单击“检测”以自动确定本地服务器上安装了哪些组件。
6. 在“连接参数”页面上，选择实例名和身份验证方法。使用下拉菜单选择实例名。MSSQLSERVER 表示默认实例。
7. 在“SQL Server 参数”页面上（如图 4-2 所示），选择要分析的数据库。还可以选择要分析的跟踪文件和 SQL 批处理文件。

![](img/59f8a99a90772f125fba7c8bc5614a94_184_0.png)

图 4-2 为升级顾问选择数据库

8. 在“确认升级顾问设置”页面上，查看所选设置，然后单击“运行”。
9. 分析完成后，单击“启动报表”以查看报表。图 4-3 显示了示例 Microsoft SQL Server 2012 升级顾问报表。

![](img/59f8a99a90772f125fba7c8bc5614a94_184_1.png)

图 4-3 升级顾问报表

**更多信息 升级顾问**
可以在 http://msdn.microsoft.com/en-us/library/ms144256(SQL.110).aspx 上了解有关 Microsoft SQL Server 2012 升级顾问的更多信息。

## 使用分布式重播实用程序进行升级准备

分布式重播实用程序使您能够模拟关键任务工作负载。可以在将测试服务器升级到 SQL Server 2012 之前使用它来确定其运行情况。还可以使用它来确定应用程序与 SQL Server 2012 之间是否可能出现任何不兼容情况。有关分布式重播实用程序的更多信息，请参阅第 9 章“排查 SQL Server 2012 问题”。

**更多信息 分布式重播实用程序**
可以在 http://msdn.microsoft.com/en-us/library/ff878702(SQL.110).aspx 上了解有关分布式重播实用程序的更多信息。

## 执行升级

升级将使用 SQL Server 2012 覆盖现有版本的 SQL Server。如果正在升级 SQL Server 2005、SQL Server 2008 或 SQL Server 2008 R2 的 64 位版本，则在升级数据库引擎之前有必要先升级分析服务。如果使用安装向导升级同时包含这两个组件的实例，此过程将自动发生。

在升级到 SQL Server 2012 之前，应执行以下步骤：

- 通过运行适当的数据库控制台命令 (DBCC) 确保数据库处于一致状态。
- 验证系统数据库已启用自动增长。
- 禁用启动存储过程和复制。
- 确保系统卷和将托管 SQL Server 程序文件的卷上有足够的磁盘空间以执行升级。

可以从 SQL Server 安装中心的“安装”页面单击“从 SQL Server 2005、SQL Server 2008 或 SQL Server 2008 R2 升级”来启动升级。也可以从命令行使用带有 /ACTION=UPGRADE 参数的 setup.exe 进行升级。

**更多信息 升级数据库引擎**
可以在 http://msdn.microsoft.com/en-us/library/bb933942(SQL.110).aspx 上了解有关升级数据库引擎的更多信息。

## 将数据库迁移到 SQL Server 2012 实例

迁移数据库时，数据库不再托管在原始实例上。如果在与 SQL Server 2005、SQL Server 2008 或 SQL Server 2008 R2 实例并行安装了 SQL Server 2012 实例，则可能会使用迁移。如果在以前版本的 SQL Server 上托管了大量数据库，则在同一主机上并行运行不同版本的 SQL Server 可让您有机会逐步将数据库从以前版本的 SQL Server 迁移到 SQL Server 2012。也可以使用此方法从 x86 版本迁移到 x64 版本的 SQL Server。

### 分离数据库

分离数据库会将其从原始 SQL Server 实例中删除，但保留数据库和事务日志文件完整。仅在以下情况下才能分离数据库：

- 数据库未复制和发布。如果要分离已复制的数据库，必须在尝试分离数据库之前取消发布该数据库。有关复制的更多信息，请参阅第 7 章“镜像和复制”。
- 数据库未镜像。如果要分离的数据库正在镜像，必须终止镜像会话。有关镜像数据库的更多信息，请参阅第 7 章。
- 数据库不能有快照。在分离数据库之前，必须删除所有现有的数据库快照。
- 不能分离系统数据库。

仅当所有数据文件都可用时，才可以附加数据库。在将数据库附加到新实例时，可以为文件指定备用位置。不能将在较新版本的 SQL Server 上创建的数据库附加到较早版本。例如，不能从 SQL Server 2012 实例分离数据库，然后将其附加到 SQL Server 2005 实例。

若要使用 SQL Server Management Studio 分离数据库，请右键单击数据库，选择“任务”，然后单击“分离”。这将打开“分离数据库”对话框，如图 4-4 所示。选择是否删除连接和更新统计信息，然后单击“确定”。

![](img/59f8a99a90772f125fba7c8bc5614a94_187_0.png)

图 4-4 分离数据库对话框

若要使用 Transact-SQL 分离数据库，请执行 sp_detach_db 存储过程。例如，要分离 Planets 数据库，请执行以下语句：

```
USE master;
GO
EXEC sp_detach_db @dbname = [SpaceElevator];
GO
```

分离数据库后，可以将数据库和日志文件复制到新位置。如果打算将数据库附加到同一服务器上的备用实例，可以保留文件在其原始位置。

### 附加数据库

若要将数据库附加到新实例，请在 SQL Server Management Studio 中右键单击“数据库”节点，然后单击“附加”。这将打开“附加数据库”对话框，如图 4-5 所示。单击“添加”以添加数据库文件。如果日志文件不在同一路径上，可以使用省略号按钮 (...) 指定备用路径。单击“确定”以附加数据库。

![](img/59f8a99a90772f125fba7c8bc5614a94_188_0.png)

图 4-5 附加数据库对话框

可以使用带有 FOR ATTACH 选项的 CREATE DATABASE 语句附加数据库。例如，要附加 SpaceElevator 数据库（其中 mdf 和日志文件位于 C:\SpaceElevator 目录中），请执行以下语句：

```
USE master;
GO
CREATE DATABASE SpaceElevator ON (Filename = 'C:\\SpaceElevator\\SpaceElevator.mdf'),
(FILENAME = 'C:\\SpaceElevator\\SpaceElevator_log.ldf') FOR ATTACH;
GO
```

从以前版本的 SQL Server 附加数据库时，全文索引将根据 upgrade_option 数据库引擎属性被导入、重置或重新生成。SQL Server 2012 数据库引擎实例的默认设置是导入全文目录。可以通过更改“服务器属性”对话框“高级”页上的“全文升级”选项，或使用 sp_fulltext_service 存储过程来更改此设置。

将数据库附加到 SQL Server 2012 数据库引擎实例时，如果升级前数据库兼容级别为 80 或更低，则会将其设置为 90。如果升级前数据库兼容级别设置为 90 或 100，则保持其原始级别。

> **更多信息** 分离和附加数据库
> 
> 可以在 http://msdn.microsoft.com/en-us/library/ms190794(SQL.110).aspx 上了解有关分离和附加数据库的更多信息。

