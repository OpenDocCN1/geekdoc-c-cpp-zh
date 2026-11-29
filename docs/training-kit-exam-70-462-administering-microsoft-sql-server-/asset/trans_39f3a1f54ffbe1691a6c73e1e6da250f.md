

- 每个分配单元的碎片级别、索引深度和级别。
- 可用空闲空间。
- 压缩级别。
- 转发的记录。

可以向 sys.dm_db_index_physical_stats 提供不同的参数（“SAMPLED”；“LIMITED”；和“DETAILED”）。‘SAMPLED’ 参数检查 1% 的数据页。如果索引或堆的页数少于 10,000 页，SQL Server 会自动将 ‘SAMPLED’ 参数转换为 ‘DETAILED’ 选项。‘LIMITED’ 参数是最快的模式，因为它仅扫描非叶子级页。‘DETAILED’ 参数扫描所有页和所有统计信息，这可能是一项资源密集型操作。

以下示例查询索引统计信息并返回索引结构的详细信息：

```
T-SQL
DECLARE @db_id SMALLINT, @object_id INT;
SET @db_id = DB_ID(N'AdventureWorks2012');
SET @object_id = OBJECT_ID(N'AdventureWorks2012.Person.Person');
SELECT
    index_id, index_type_desc, alloc_unit_type_desc,
    index_level, index_depth,
    record_count, forwarded_record_count,
    page_count, compressed_page_count,
    avg_page_space_used_in_percent, avg_fragmentation_in_percent
FROM sys.dm_db_index_physical_stats
(@db_id, @object_id, NULL, NULL , 'Detailed');
```

## 移动行外溢数据

可变长度数据的最大限制为 8,060 字节。如果超过此限制，则必须将一些数据移出行。数据引擎会识别宽度最大的列，将该列移动到 ROW_OVERFLOW_DATA 分配单元，然后在数据移出的原始页上放置一个 24 字节的指针。这是一个动态过程，数据在更新时可以移出行并移回行。

## 创建和修改索引

在 SQL Server Management Studio (SSMS) 中，可以使用以下过程创建或修改索引：

1. 打开对象资源管理器窗格。
2. 展开数据库节点。
3. 选择数据库。
4. 选择表。
5. 展开并右键单击索引文件夹以打开新建索引菜单（请参见图 10-4），然后选择要创建的索引类型。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_456_0.png)

图 10-4 索引菜单（对象资源管理器）

索引向导将打开。菜单选项取决于所选对象可用的内容和现有要求；例如，在存在主 XML 索引之前，辅助 XML 索引不可用。

或者，通过右键单击所需表并选择设计，表设计器将显示用于创建和修改索引的菜单选项，如图 10-5 所示。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_456_1.png)

图 10-5 表设计器菜单

还可以通过编写 T-SQL 语句来创建和修改索引。T-SQL 提供了一组更丰富的选项，其中一些选项无法通过 GUI 版本指定。以下 T-SQL 示例中的多个示例提供了 CREATE INDEX 语句的一般语法：

```
T-SQL

USE AdventureWorks2012
GO
CREATE NONCLUSTERED INDEX IX_SalesPerson_SalesQuota_SalesYTD
    ON Sales.SalesPerson (SalesQuota, SalesYTD);
GO
CREATE CLUSTERED INDEX IX_PartTab2Col1
    ON PartitionTable1 (Col1)
    WITH (DATA_COMPRESSION = PAGE ON PARTITIONS(1),
    DATA_COMPRESSION = ROW ON PARTITIONS (2 TO 4 ) ) ;
GO
```

**仅语法示例**

AdventureWorks2012 数据库不包含任何分区表。此创建分区索引的示例仅用于语法目的。它在 AdventureWorks2012 数据库的上下文中无法正确执行。

**有关 CREATE INDEX 语句的详细信息**

可以在 http://msdn.microsoft.com/en-us/library/ms188783.aspx 上了解有关创建索引的完整语法的详细信息。

## 选择填充因子

创建索引时，CREATE 语句的可选子句之一是 FILLFACTOR。这决定了叶级数据页上将留出多少空闲空间。默认情况下，SQL Server 会完全填充索引的叶页。（这对应于默认 FILLFACTOR 为 0。）

在考虑非默认填充因子时，数据库管理员必须了解给定表的数据访问模式。例如，如果聚集索引键是 IDENTITY 列（即始终递增），则使用非默认填充因子会在索引的叶级页上留出未使用空间，因为新条目始终写入最后一页。但是，如果聚集索引键是随机值，则选择非默认填充因子可能有意义，以限制页拆分（这将影响性能）。新行插入的频率会进一步加剧这种情况。当选择了非默认填充因子时，如果 INSERT 的频率较低，部分填充页（需要更多磁盘 I/O）的开销可能比不频繁的页拆分产生更不利的影响。

若要使用指定的填充因子重新生成索引，请使用带有参数 FILLFACTOR = <Value> 的 ALTER INDEX REBUILD 语句，如以下示例所示：

```
T-SQL
USE [AdventureWorks2012]
GO
ALTER INDEX ALL ON [Production].[Product] REBUILD
WITH (FILLFACTOR = 80);
GO
```

## 确定碎片

碎片被定义为基于键值的逻辑顺序与数据文件中的物理顺序不匹配的索引页。首次创建索引时，它不存在碎片。随着时间的推移，随着数据的修改，索引可能会变得碎片化。

确定哪些索引存在碎片相对容易。此信息可在 sys.dm_db_index_physical_stats DMV 中找到，该 DMV 跟踪索引的当前碎片级别。然后可以采取适当措施，通过重新组织或重新生成符合组织碎片标准的索引来减少碎片。

以下脚本提供数据库中存在的碎片级别的详细信息。维护操作的决策通常基于结果。图 10-6 显示了带有碎片级别的典型结果页。

```
T-SQL
USE [AdventureWorks2012]
GO
SELECT SCHEMA_NAME(schema_id) AS [SchemaName],
OBJECT_NAME(ix.OBJECT_ID) AS [TableName],
ix.name AS [IndexName],
ixstats.index_type_desc AS [Index_Type_Desc],
CAST(ixstats.avg_fragmentation_in_percent AS decimal(5,2)) AS [Frag_Pct],
ixstats.fragment_count,
ixstats.avg_page_depth,
ix.fill_factor
FROM sys.dm_db_index_physical_stats (DB_ID(), NULL, NULL, NULL, 'DETAILED') ixstats
INNER JOIN sys.indexes ix ON ix.OBJECT_ID = ixstats.OBJECT_ID
AND ix.index_id = ixstats.index_id
INNER JOIN sys.objects so ON so.object_id = ixstats.object_id
WHERE ixstats.avg_fragmentation_in_percent > 20
ORDER BY ixstats.avg_fragmentation_in_percent DESC
```

![](img/05f0b38c2e0ae151aa45ed17b07ef887_458_0.png)

图 10-6 碎片级别

一些行业指南表明，当碎片级别高于 30% 时应重新生成索引。对于 10% 到 30% 之间的级别，指南建议运行较不密集的重新组织过程。对于低于 10% 的级别，可以忽略该索引，直到其超过 10% 的碎片级别。这类建议是通用的，应纯粹视其本身：指南。应建立适合您环境和数据使用模式的适当阈值。

页数较少的小型索引可能会因页数较少而轻易返回高碎片值。这些索引通常足够小，不会受到可能存在的碎片的不利影响，并且在索引维护例程中通常可以忽略，直到它们变得更大。

## 删除索引碎片

可以通过执行重新生成或重新组织操作来减少索引碎片。这些操作中的每一个都是 ALTER INDEX 语句的选项。在决定使用 REBUILD 还是 REORGANIZE 时，请考虑以下因素：

- 碎片级别
  - 使用前一节“确定碎片”中显示的 T-SQL 脚本，确定对象中的碎片级别。请参阅 sys.dm_db_index_physical_stats DMV 输出中的 avg_fragmentation_in_percent 列。
  - REORGANIZE 适用于处理轻度到中度的碎片级别；这些级别通常低于 20% 到 30%。但是，此阈值必须基于您的数据访问模式，并且只有在确定碎片正在降低性能后才应执行此操作。在某些情况下，不重新整理索引是合适的。REORGANIZE 不会更新对象的统计信息直方图。此操作可中断，如果中断，可以重新启动该过程。
  - 当存在较重的碎片级别，或确定乱序区正在限制读取提前操作时，更有可能使用 REBUILD。重新生成索引时，会计算采样统计信息。REBUILD 是完全事务性操作，如果取消 REBUILD，则必须回滚事务。
- 联机 | 脱机
  - REORGANIZE 始终是联机的，且不持有任何阻塞锁。
  - REBUILD 通常需要长期锁。除非作为联机重新生成执行，否则这可能会影响并发级别并在过程中导致阻塞。下一课将详细讨论并发。
- 可用空间
  - REORGANIZE 要求数据库中有 8 KB 的空闲空间。
  - REBUILD 会构建索引的第二个副本，因此需要空间来保存此副本。这可能会导致数据库文件增长。如果是联机重新生成，则该要求适用于 tempdb。

