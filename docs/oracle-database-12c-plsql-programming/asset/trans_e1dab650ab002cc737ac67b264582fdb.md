

在全局分区索引的情况下，请注意索引分区的数量可能与表分区的数量不同。

由于全局索引只能按范围或哈希分区，如果您希望使用列表或复合分区索引，则必须使用本地索引。本地索引将使用与底层表相同的方案进行分区。

## 本地索引与全局索引

根据我的经验，数据仓库系统中的大多数分区实现都使用本地索引。在OLTP系统中，全局索引要常见得多，我们稍后将了解原因。这与在索引结构上执行分区消除的需求有关，以便在分区后保持与分区前相同的查询响应时间。

注意：在过去几年中，在OLTP系统中看到使用本地索引的情况越来越常见，因为此类系统的规模迅速增长。

本地索引具有某些特性，使其成为大多数数据仓库实现的最佳选择。它们支持更高可用性的环境（停机时间更短），因为问题将被隔离到一个范围或哈希数据中。另一方面，由于全局索引可以指向许多表分区，它可能成为故障点，导致某些查询无法访问所有分区。

在分区维护操作方面，本地索引更加灵活。如果DBA决定移动表分区，则只需重建或维护关联的本地索引分区。使用全局索引时，所有索引分区都必须实时重建或维护。滑动窗口实现也是如此，旧数据会从分区中老化出去，新数据会老化进来。本地索引不需要重建，但在分区操作期间，所有全局索引都将被重建或维护。在某些情况下，Oracle可以利用索引与表本地分区的事实，并根据分区消除开发优化的查询计划。

本地索引还便于分区时间点恢复操作。如果出于某种原因，单个分区需要恢复到早于表其余部分的时间，则所有本地分区索引都可以恢复到同一时间点。此对象上的所有全局索引都需要重建。这并不意味着“避免使用全局索引”——事实上，出于性能原因，它们至关重要，您很快就会了解——您只需意识到使用它们的影响即可。

### 本地索引

Oracle区分以下两种类型的本地索引：

- 本地前缀索引：这些索引的分区键位于索引定义的前缀边缘。例如，如果表在名为LOAD_DATE的列上进行范围分区，则该表上的本地前缀索引将把LOAD_DATE作为其列列表中的第一列。
- 本地非前缀索引：这些索引的列列表前缀边缘没有分区键。索引可能包含分区键列，也可能不包含。

两种类型的索引都能利用分区消除，都可以支持唯一性（只要非前缀索引包含分区键），等等。使用本地前缀索引的查询总是允许索引分区消除，而使用本地非前缀索引的查询可能不允许。这就是为什么有些人说本地非前缀索引较慢——它们不强制执行分区消除（但支持它）。

当该索引在查询中用作访问表的初始路径时，本地前缀索引并不比本地非前缀索引本质上更好。我的意思是，如果查询可以以“扫描索引”作为第一步，那么前缀索引和非前缀索引之间差别不大。

### 分区消除行为

对于以索引访问开始的查询，是否可以从考虑中排除分区，这完全取决于查询中的谓词。一个小示例将有助于演示这一点。以下代码创建一个名为PARTITIONED_TABLE的表，该表按数值列A进行范围分区，使得小于2的值位于分区PART_1中，小于3的值位于分区PART_2中：

```
EODA@ORA12CR1> CREATE TABLE partitioned_table
  2  ( a int,
  3    b int,
  4    data char(20)
  5  )
  6  PARTITION BY RANGE (a)
  7  (
  8  PARTITION part_1 VALUES LESS THAN(2) tablespace p1,
  9  PARTITION part_2 VALUES LESS THAN(3) tablespace p2
 10  )
 11  /
Table created.
```

然后我们创建一个本地前缀索引LOCAL_PREFIXED和一个本地非前缀索引LOCAL_NONPREFIXED。请注意，非前缀索引的定义前缀边缘没有A，这就是使其成为非前缀索引的原因：

```
EODA@ORA12CR1> create index local_prefixed on partitioned_table (a,b) local;
Index created.
```

```
EODA@ORA12CR1> create index local_nonprefixed on partitioned_table (b) local;
Index created.
```

接下来，我们将向一个分区插入一些数据并收集统计信息：

```
EODA@ORA12CR1> insert into partitioned_table
  2  select mod(rownum,1,2)+1, rownum,'x'
  3  from dual connect by level <= 70000;
70000 rows created.
```

```
EODA@ORA12CR1> begin
  2  dbms_stats.gather_table_stats
  3  ( user,
  4  'PARTITIONED_TABLE',
  5  cascade=>TRUE );
  6  end;
  7  /
PL/SQL procedure successfully completed.
```

我们将表空间P2脱机，该表空间包含表和索引的PART_2分区：

```
EODA@ORA12CR1> alter tablespace p2 offline;
Tablespace altered.
```

将表空间P2脱机将阻止Oracle访问这些特定的索引分区。这就像我们遭受了介质故障，导致它们不可用。现在我们将查询表，以查看不同查询需要哪些索引分区。这个第一个查询是为了允许使用本地前缀索引而编写的：

```
EODA@ORA12CR1> select * from partitioned_table where a = 1 and b = 1;
```

| A | B | DATA |
|---|---|---|
| 1 | 1 | x |

该查询成功了，通过查看执行计划我们可以明白原因。我们将使用内置包DBMS_XPLAN来查看此查询访问哪些分区。输出中的PSTART（分区开始）和PSTOP（分区结束）列向我们显示了此查询成功所需的分区必须联机且可用：

```
EODA@ORA12CR1> explain plan for select * from partitioned_table where a = 1 and b = 1;
Explained.
```

现在访问DBMS_XPLAN.DISPLAY并指示它显示基本执行计划详细信息以及分区信息：

```
EODA@ORA12CR1> select * from table(dbms_xplan.display(null,null,'BASIC +PARTITION'));
```

| 编号 | 操作 | 名称 | 分区开始 | 分区结束 |
|---|---|---|---|---|
| 0 | SELECT STATEMENT | | | |
| 1 | PARTITION RANGE SINGLE | | 1 | 1 |
| 2 | TABLE ACCESS BY LOCAL INDEX ROWID BATCHED | PARTITIONED_TABLE | 1 | 1 |
| 3 | INDEX RANGE SCAN | LOCAL_PREFIXED | 1 | 1 |

因此，使用LOCAL_PREFIXED的查询成功了。优化器能够将LOCAL_PREFIXED的PART_2排除在考虑之外，因为我们在查询中指定了A=1，并且可以清楚地看到计划中PSTART和PSTOP都等于1。分区消除对我们起作用了。但是，第二个查询失败了：

```
EODA@ORA12CR1> select * from partitioned_table where b = 1;
```

```
ERROR:
ORA-00376: file 10 cannot be read at this time
ORA-01110: data file 10: '/u01/dbfiles/ORA12CR1/datafile/o1_mf_p2_9hstdql2_dbf'
no rows selected
```

使用相同的技术，我们可以看到原因：

```
EODA@ORA12CR1> explain plan for select * from partitioned_table where b = 1;
Explained.
```

```
EODA@ORA12CR1> select * from table(dbms_xplan.display(null,null,'BASIC +PARTITION'));
```

| 编号 | 操作 | 名称 | 分区开始 | 分区结束 |
|----|-----------|------|--------|-------|
| 0 | SELECT STATEMENT | | | |
| 1 | PARTITION RANGE ALL | | 1 | 2 |
| 2 | TABLE ACCESS BY LOCAL INDEX ROWID BATCHED | PARTITIONED_TABLE | 1 | 2 |
| 3 | INDEX RANGE SCAN | LOCAL_NONPREFIXED | 1 | 2 |

在这里，优化器无法将LOCAL_NONPREFIXED的PART_2排除在考虑之外——它需要查看索引的PART_1和PART_2分区，以查看B=1是否存在。本地非前缀索引的性能问题就在这里：它们不像前缀索引那样_强制_你在谓词中使用分区键。并非前缀索引更好；只是为了使用它们，你必须使用允许分区消除的查询。

如果我们删除LOCAL_PREFIXED索引并重新运行原先成功的查询，如下所示：

```
EODA@ORA12CR1> drop index local_prefixed;
Index dropped.
```

```
EODA@ORA12CR1> select * from partitioned_table where a = 1 and b = 1;
```

| A | B | DATA |
|---|---|---|
| 1 | 1 | x |

它成功了，但正如我们将看到的，它使用了刚才让我们失败的同一个索引。计划显示，Oracle在这里能够采用分区消除——谓词A=1为数据库提供了足够的信息，以将索引分区PART_2排除在考虑之外：

```
EODA@ORA12CR1> explain plan for select * from partitioned_table where a = 1 and b = 1;
Explained.
```

```
EODA@ORA12CR1> select * from table(dbms_xplan.display(null,null,'BASIC +PARTITION'));
```

| 编号 | 操作 | 名称 | 分区开始 | 分区结束 |
|----|-----------|------|--------|-------|
| 0 | SELECT STATEMENT | | | |
| 1 | PARTITION RANGE SINGLE | | 1 | 1 |
| 2 | TABLE ACCESS BY LOCAL INDEX ROWID BATCHED | PARTITIONED_TABLE | 1 | 1 |
| 3 | INDEX RANGE SCAN | LOCAL_NONPREFIXED | 1 | 1 |

请注意PSTART和PSTOP列的值均为1和1。这证明优化器即使对非前缀本地索引也能执行分区消除。

如果您经常使用以下查询查询前面的表，那么您可能会考虑在(b)上使用本地非前缀索引：

```
select ... from partitioned_table where a = :a and b = :b;
select ... from partitioned_table where b = :b;
```

