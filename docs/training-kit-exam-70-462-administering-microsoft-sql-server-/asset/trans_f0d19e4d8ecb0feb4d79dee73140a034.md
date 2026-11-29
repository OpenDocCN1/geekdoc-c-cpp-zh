

## 列存储索引

SQL Server 2012 引入了一种非 B 树类型的索引：列存储索引。列存储索引基于 PowerPivot 使用的 VertiPaq 引擎技术。添加列存储索引是为了针对典型的数据仓库类型查询提供性能改进，这些查询会对大型数据集执行聚合操作。使用传统索引处理这些查询通常需要数分钟或数小时。联机事务处理 (OLAP) 立方体常被用于提供企业所需的性能水平。

数据仓库类型的查询通常在每个查询中只使用表中的少数几列。在这些场景下，使用基于列的索引结构而不是基于行的索引可以提升性能。

由于列存储索引按列而非按行组织数据，SQL Server 可以通过压缩重复的数据值来优化存储。这种更高的压缩率（大约是 PAGE 压缩率的两倍）使这种索引类型成为非常有效的索引工具。

以下 T-SQL 示例是数据仓库查询的典型示例，该查询可以从在其事实表上添加列存储索引中受益。通常，这些数据仓库查询包含多个聚合（AVG 和 SUM）、多个列的 GROUP BY 以及使用 ORDER BY 子句进行的排序。

```sql
T-SQL
USE [AdventureWorksDW2012]
GO
SET STATISTICS TIME ON
SELECT Dp.EnglishProductName, Dd.WeekNumberOfYear, Dd.CalendarYear,
AVG(Fpi.UnitCost), SUM(Fpi.UnitsOut)
FROM dbo.FactProductInventory as fpi
INNER JOIN dbo.DimProduct as Dp ON fpi.ProductKey = dp.ProductKey
INNER JOIN dbo.DimDate as Dd ON fpi.DateKey = Dd.DateKey
WHERE Dd.CalendarYear >= 2000
GROUP BY Dp.EnglishProductName, Dd.WeekNumberOfYear, Dd.CalendarYear
ORDER BY Dp.EnglishProductName, Dd.CalendarYear, Dd.WeekNumberOfYear
SET STATISTICS TIME OFF
```

请记录所用时间（消息选项卡），结果大致如下：

(93744 row(s) affected)
SQL Server Execution Times:
CPU time = 5870 ms, elapsed time = 4525 ms.

以下脚本向示例数据库 AdventureWorksDW2012 添加了以下列存储索引。这进一步演示了列存储索引可以提供的性能优势：

```sql
T-SQL
USE [AdventureWorksDW2012]
GO
CREATE NONCLUSTERED COLUMNSTORE INDEX [IX_CS_FactProductInventory]
ON dbo.FactProductInventory
(ProductKey, DateKey, UnitCost, UnitsIn, UnitsOut, UnitsBalance)
GO
```

添加列存储索引并重新运行相同查询后，执行统计信息显著加快：

(93744 row(s) affected)
SQL Server Execution Times:
CPU time = 1015 ms, elapsed time = 1730 ms.

通过检查图 10-3 中显示的查询计划，可以看到它使用了批处理模式下的列存储索引扫描。它也可以在行模式下运行；但是，这更慢，并会削弱列存储索引带来的许多性能优势。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_452_0.png)

图 10-3 批处理模式下的列存储索引扫描

虽然这显示为并行操作，但此示例仅使用一个线程来执行 2,050 个批处理。针对更大数据集的类似查询将使用多个线程。列存储索引被分段为大约 100 万行，内部元数据存在以跟踪各段的最小值和最大值，并且在必要时也会使用段消除。

> **NOTE 列存储索引限制**
>
> 列存储索引存在限制。许多初始限制可能会在后续版本中删除。当前：
>
> - 列存储索引中不允许使用以下数据类型：
>   text, ntext, image, varchar(max), nvarchar(max), rowversion, binary, varbinary, sql_variant, uniqueidentifier, spatial, xml,
>   timestamp, hierarchyid, datetimeoffset (scale > 2), decimal (precision > 18), numeric (precision > 18)

- 存在列存储索引时，不允许更新基表。如果必须将数据加载到带有列存储索引的表中，必须设计适当的数据加载策略。有三种策略可供考虑，但随着列存储索引的广泛使用，可能会出现更新的策略：

- 禁用列存储索引、在基表上执行数据加载，然后重新生成列存储索引，是当今最常用的策略之一。

- 将新数据加载到表中，然后使用分区切换将新数据引入基表，这可能很有效。

- 如果大部分数据是静态的，一种有趣的策略是使用 UNION ALL 语句编写查询，以将静态的列存储索引数据与活动数据集合并。虽然不如完整的列存储索引理想，但当活动数据仅占总数据的一小部分时，这可能很有用。然后，在维护窗口期间，可以删除并重新创建整个数据集的列存储索引。

## 了解统计信息

统计信息是数据库中的对象，包含关于列中值分布的统计信息。查询优化器使用这些统计信息来确定行的基数。基数是指给定值存在的行数。

例如，在包含销售订单头信息的表中，销售订单号的基数将为 1。这告诉优化器该列具有高度选择性，并将限制查询返回的行数。因此，查询优化器将选择索引查找运算符而不是索引扫描运算符。创建索引时，SQL Server 会创建索引主列中值分布的直方图。当索引中主列和第二列的组合使该列非常具有选择性时，手动创建多列统计信息可能很有用。但是，最佳实践是允许 SQL Server 自动计算和自动更新这些统计对象。只有在极少数情况下，才应考虑关闭此功能并手动更新统计信息。

以下是每个数据库可以打开或关闭的自动选项：

- AUTO_UPDATE_STATISTICS 当此设置打开时，过时的现有统计信息会在查询优化需要时自动更新。这可能导致获取编译锁并发生执行计划重新编译。

- AUTO_UPDATE_STATISTICS_ASYNC 查询执行不会因统计信息的更新而被阻塞。统计信息将由后台线程更新，并在优化器下次需要时可用。

- **AUTO_CREATE_STATISTICS** 当此设置打开时，在查询优化阶段所需的缺失统计信息将根据需要自动创建。要确定 SQL Server 是否正在自动为你创建统计信息，请运行以下查询：

```sql
T-SQL
-- Note set the context to your database as each database
-- Maintains its own sys.stats system table
USE [AdventureWorksDW2012]
GO
SELECT OBJECT_NAME(object_id),name, auto_created
FROM sys.stats
WHERE auto_created = 1
```

> **NOTE 一个有趣的事实** 一个有趣的历史旁注：当你运行前面的查询时，你会注意到所有自动创建的统计信息都以 _WA_Sys_ 前缀开头。这是一种命名约定，可追溯到最初从 Sybase 移植的代码库。与普遍看法相反，WA 并不指华盛顿（SQL Server 的所在地），而是指加拿大滑铁卢，Sybase 产品在那里开发。

统计信息可以是行的采样，也可以是完整的（即所有行），这取决于它们的创建或更新方式以及表中的行数。当达到以下任何阈值时，会发生自动统计信息更新：

- 行数为零的表中添加了一行或多行。
- 行数少于 500 行的表中添加了超过 500 行。
- 行数超过 500 行的表中添加了超过 500 行，并且累积的行修改超过表中总行数的 20%。

这对于在 tempdb 中创建的临时表可能会带来问题。按定义，这些表始终为空，并且由于有行被添加、更新和删除，可能会导致多个语句重新编译。

SQL Server 2012 现在允许通过在辅助服务器的 tempdb 中放置临时统计对象，在快照和可读辅助服务器上刷新或更新统计信息。

## 使用索引内部机制

有几个特定的动态管理视图 (DMV) 可用于检索有关索引的信息。其中一个 DMV 是 sys.dm_db_index_physical_stats。

可用的信息类型包括：

- 记录和页计数。
- 三种分配单元类型的明细：IN_ROW_DATA、ROW_OVERFLOW_DATA 和 LOB_DATA。

