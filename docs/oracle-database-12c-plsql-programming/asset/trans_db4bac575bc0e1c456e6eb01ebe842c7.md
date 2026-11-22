

```sql
EODA@ORA12CR1> create table big_table2
 2  ( ID, OWNER, OBJECT_NAME, SUBOBJECT_NAME,
 3  OBJECT_ID, DATA_OBJECT_ID,
 4  OBJECT_TYPE, CREATED, LAST_DDL_TIME,
 5  TIMESTAMP, STATUS, TEMPORARY,
 6  GENERATED, SECONDARY )
 7  partition by hash(id)
 8  ( partition part_1 tablespace big2,
 9  partition part_2 tablespace big2,
 10 partition part_3 tablespace big2,
 11 partition part_4 tablespace big2,
 12 partition part_5 tablespace big2,
 13 partition part_6 tablespace big2,
 14 partition part_7 tablespace big2,
 15 partition part_8 tablespace big2
 16 )
 17 as
 18 select ID, OWNER, OBJECT_NAME, SUBOBJECT_NAME,
 19 OBJECT_ID, DATA_OBJECT_ID,
 20 OBJECT_TYPE, CREATED, LAST_DDL_TIME,
 21 TIMESTAMP, STATUS, TEMPORARY,
 22 GENERATED, SECONDARY
 23 from big_table;
Table created.
```

现在，每个表都在其自己的表空间中，因此我们可以轻松查询数据字典，以查看每个表空间中已分配和可用的空间：

```sql
EODA@ORA12CR1> select b.tablespace_name,
 2  mbytes_alloc,
 3  mbytes_free
 4  from ( select round(sum(bytes)/1024/1024) mbytes_free,
 5  tablespace_name
 6  from dba_free_space
 7  group by tablespace_name ) a,
 8  ( select round(sum(bytes)/1024/1024) mbytes_alloc,
 9  tablespace_name
 10 from dba_data_files
 11 group by tablespace_name ) b
 12 where a.tablespace_name (+) = b.tablespace_name
 13 and b.tablespace_name in ( 'BIG1', 'BIG2' )
 14 /
```

| 表空间名称 | 已分配 MB | 可用 MB |
| :--- | :--- | :--- |
| BIG2 | 1200 | 175 |
| BIG1 | 1200 | 223 |

BIG1 和 BIG2 的大小均为 1200 MB，每个表空间都有大约 200M 的可用空间。我们将尝试重建第一个表 BIG_TABLE1：

```sql
EODA@ORA12CR1> alter table big_table1 move;
alter table big_table1 move
*
```

```
ERROR at line 1:
ORA-01652: unable to extend temp segment by 1024 in tablespace BIG1
```

这失败了——我们需要在表空间 BIG1 中有足够的可用空间，以便在旧副本仍存在的同时容纳 BIG_TABLE1 的完整副本；简而言之，我们需要大约两倍的存储空间，持续一小段时间（可能更多，也可能更少——这取决于重建后的表的大小）。我们现在对 BIG_TABLE2 尝试相同的操作：

```sql
EODA@ORA12CR1> alter table big_table2 move;
alter table big_table2 move
*
```

```
ERROR at line 1:
ORA-14511: cannot perform operation on a partitioned object
```

这是 Oracle 在告诉我们，不能对表执行 MOVE 操作；相反，我们必须对表的每个分区执行该操作。我们可以逐个重建和重组每个分区：

```sql
EODA@ORA12CR1> alter table big_table2 move partition part_1;
Table altered.
EODA@ORA12CR1> alter table big_table2 move partition part_2;
Table altered.
EODA@ORA12CR1> alter table big_table2 move partition part_3;
Table altered.
EODA@ORA12CR1> alter table big_table2 move partition part_4;
Table altered.
EODA@ORA12CR1> alter table big_table2 move partition part_5;
Table altered.
EODA@ORA12CR1> alter table big_table2 move partition part_6;
Table altered.
EODA@ORA12CR1> alter table big_table2 move partition part_7;
Table altered.
EODA@ORA12CR1> alter table big_table2 move partition part_8;
Table altered.
```

每个单独的移动只需要足够的可用空间来容纳八分之一数据的副本。因此，在拥有与之前相同数量的可用空间的情况下，这些命令成功了。我们需要的临时资源显著减少，并且，如果在移动 PART_4 之后但 PART_5 移动完成之前系统失败（例如由于停电），我们也不会丢失所有已完成的工作：系统恢复后，前四个分区仍会被移动，我们可以从 PART_5 恢复处理。

有人可能会看到这个并说：“哇，八条语句——这可太费敲了”，确实，如果你有成百上千个分区（或更多），这种做法是不合理的。幸运的是，编写脚本实现这个方案非常简单，之前的内容将变成如下简单形式：

```sql
EODA@ORA12CR1> begin
2    for x in ( select partition_name
3        from user_tab_partitions
4        where table_name = 'BIG_TABLE2' )
5   loop
6      execute immediate
7         'alter table big_table2 move partition ' ||
8         x.partition_name;
9      end loop;
10   end;
11   /
PL/SQL procedure successfully completed.
```

你需要的所有信息都在 Oracle 数据字典中，大多数实现了分区的站点也都有一系列存储过程，用于轻松管理大量分区。此外，许多 GUI 工具（如 Enterprise Manager）也内置了执行这些操作的功能，无需手动输入单个命令。

关于分区和管理需要考虑的另一个因素是数据仓库和归档中滑动窗口数据的使用。在许多情况下，你需要保留跨越最近 N 个时间单位的在线数据。例如，假设你需要保留最近 12 个月或最近 5 年的数据。如果没有分区，这通常是一个大规模的 INSERT 后跟一个大规模的 DELETE，即两个大型事务。会产生大量 DML，以及大量重做和撤销。现在有了分区，你可以简单地执行以下操作：

- 1. 将新月份（或年份等）的数据加载到单独的表中。
- 2. 为表创建完整索引。（这些步骤甚至可以在另一个实例中完成，然后传输到此数据库）。
- 3. 使用快速 DDL 命令 ALTER TABLE EXCHANGE PARTITION 将新加载并索引的表附加到分区表的末尾。
- 4. 从分区表的另一端分离最旧的分区。

因此，你现在可以非常轻松地支持包含时效性信息的超大对象。旧数据可以轻松地从分区表中删除，如果不需要，可以直接丢弃，或者将其归档到其他位置。新数据可以加载到单独的表中，以便在加载、索引等完成之前不影响分区表。我们将在后面查看滑动窗口的完整示例。

简而言之，分区可以使那些原本令人望而生畏，或者在某些情况下无法实现的操作，变得像在小型数据库中一样容易。

## 增强的语句性能

分区的第三个一般（潜在）好处在于增强语句（SELECT、INSERT、UPDATE、DELETE、MERGE）性能。我们将查看两类语句——修改信息的语句和仅读取信息的语句——并讨论在每种情况下分区可能带来的好处。

## 并行 DML

修改数据库中数据的语句可能有潜力执行并行 DML（PDML）。在 PDML 期间，Oracle 使用多个线程或进程来执行你的 INSERT、UPDATE、DELETE 或 MERGE，而不是单个串行进程。在多 CPU 机器且 I/O 带宽充足的情况下，大规模 DML 操作的潜在速度提升可能非常大。在 Oracle 9i 之前的版本中，PDML 需要分区。如果你的表未分区，则在早期版本中无法并行执行这些操作。如果表已分区，Oracle 会根据其物理分区的数量为对象分配最大并行度。这一限制在 Oracle9i 及以后版本中大部分已放宽，但有两个显著例外。如果你要在其上执行 PDML 的表具有位图索引或 LONG 列，则该表必须分区才能并行执行该操作，并且并行度将限制为分区的数量。

话虽如此，我们也应该注意，从 Oracle 12c 开始，你现在可以在 SecureFiles LOB 上执行 PDML，而无需分区。一般来说，你不再需要分区来使用 PDML。

注 我们将在第 14 章中更详细地介绍并行操作。

## 查询性能

在纯读取查询性能（SELECT 语句）方面，分区涉及两种专门操作：

- 分区消除：查询处理过程中不会考虑某些数据分区。我们已经见过分区消除的示例。
- 并行操作：示例包括并行全表扫描和并行索引范围扫描。

然而，你能从中获得的益处很大程度上取决于你使用的系统类型。

## OLTP 系统

不应将分区视为在 OLTP 系统中大幅提升查询性能的方法。事实上，在传统 OLTP 系统中，必须谨慎应用分区，以免对运行时性能产生负面影响。在传统 OLTP 系统中，大多数查询预计能立即返回，且大多数数据库检索预计通过非常小的索引范围扫描完成。因此，先前列出的分区的主要性能优势不会发挥作用。分区消除在对大型对象进行全表扫描时很有用，因为它允许你避免全表扫描对象的大部分。然而，在 OLTP 环境中，你不会对大型对象进行全表扫描（如果你这样做，就存在严重的设计缺陷）。即使你对索引进行分区，扫描较小索引所带来的性能提升也微乎其微——如果你真的能获得速度提升的话。如果你的一些查询使用索引，但无法排除除一个分区外的所有分区，那么分区后你可能会发现查询运行速度反而变慢了，因为现在要探测 5、10 或 20 个小索引，而不是一个较大的索引。我们将在稍后查看可用的分区索引类型时，更详细地探讨这一点。

至于并行操作，正如我们将在下一章中更详细地探讨的那样，你不希望在 OLTP 系统中执行并行查询。你会将并行操作的使用保留给 DBA 执行重建、创建索引、收集统计信息等操作。在 OLTP 系统中，你的查询本应以非常快速的索引访问为特征，分区对此提升不大，甚至没有提升。这并不意味着你应该避免在 OLTP 中使用分区；而意味着你不应指望分区能带来性能上的巨大提升。大多数 OLTP 应用程序无法利用分区能够提升查询性能的场景，但你仍可以从分区的其他潜在优势中受益：管理便捷、更高可用性和减少竞争。

## 数据仓库系统

在数据仓库/决策支持系统中，分区不仅是一个出色的管理工具，还能加速处理。例如，你可能有一个大表，需要对其执行临时查询。你始终按销售季度进行临时查询，因为每个销售季度包含数十万条记录，而你有数百万条在线记录。因此，你想要查询整个数据集中相对较小的切片，但按销售季度建立索引并不太可行。该索引将指向数十万条记录，

