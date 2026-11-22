

对临时表执行DML操作时，唯一被记录的元素是undo，我们实际上观察到DELETE产生的undo最多。INSERT产生的需要记录的undo非常少。UPDATE产生的undo量等于被更改数据的前影像，而DELETE产生的则是写入undo段的整个数据集。

如前所述，你还必须考虑对索引执行的工作。你会发现，更新未索引列不仅执行速度快得多，而且产生的undo也比更新索引列少得多。例如，我们将创建一个包含两列的表，两列包含相同的信息，并对其中一列建立索引：

```
EODA@ORA12CR1> create table t
2   as
3   select object_name unindexed,
4          object_name indexed
5   from all_objects
6   /
Table created.
```

```
EODA@ORA12CR1> create index t_idx on t(indexed);
Index created.
```

```
EODA@ORA12CR1> exec dbms_stats.gather_table_stats(user,'T');
PL/SQL procedure successfully completed.
```

现在我们将更新表，先更新未索引列，再更新索引列。我们需要一个新的V$查询来衡量每种情况下产生的undo量。以下查询可为我们完成此任务。它通过从V$MYSTAT获取我们的会话ID（SID），利用该ID在V$SESSION视图中查找我们的记录，并检索事务地址（TADDR）。它使用TADDR来提取我们的V$TRANSACTION记录（如果有），并选择USED_UBLK列——即已使用的undo块数。由于我们当前不在事务中，我们预期它现在会返回零行：

```
EODA@ORA12CR1> select used_ublk
2   from v$transaction
3   where addr = (select taddr
4                   from v$session
5                   where sid = (select sid
6                                  from v$mystat
7                                  where rownum = 1
8                                )
9                 )
10  /
no rows selected
```

但UPDATE启动事务后，该查询将返回一行：

```
EODA@ORA12CR1> update t set unindexed = lower(unindexed);
72077 rows updated.
```

```
EODA@ORA12CR1> select used_ublk
2 from v$transaction
3 where addr = (select taddr
4 from v$session
5 where sid = (select sid
6 from v$mystat
7 where rownum = 1
8 )
9 )
10 /

USED_UBLK
---------
151
```

```
EODA@ORA12CR1> commit;
Commit complete.
```

该UPDATE使用了151个块来存储其undo。提交会释放这些块，因此如果我们重新针对V$TRANSACTION运行该查询，它将再次显示没有选定的行。当我们再次更新相同的数据——但这次仅更新索引列——我们将观察到以下情况：

```
EODA@ORA12CR1> update t set indexed = lower(indexed);
72077 rows updated.
```

```
EODA@ORA12CR1> select used_ublk
2 from v$transaction
3 where addr = (select taddr
4 from v$session
5 where sid = (select sid
6 from v$mystat
7 where rownum = 1
8 )
9 )
10 /

USED_UBLK
---------
854
```

如你所见，在本示例中更新该索引列产生的undo是原来的好几倍。这归因于索引结构本身固有的复杂性，以及我们更新了表中的每一行——在该结构中移动了每一个索引键值。

## ORA-01555: 快照过旧错误

在上一章中，我们简要调查了ORA-01555错误，并探讨了其一个原因：提交过于频繁。在这里，我们将更详细地探讨ORA-01555错误的原因和解决方案。ORA-01555是那些让人困惑的错误之一。它是许多神话、不准确之处和假设的基础。

> **注意** ORA-01555与数据损坏或数据丢失完全无关。在这方面，它是一个“安全”的错误；唯一的结果是，收到此错误的查询无法继续处理。

该错误实际上很简单，只有两个真正的原因，但由于其中一个原因的特殊情况发生得非常频繁，我将说有三个原因：

- 用于执行系统工作的undo段太小。
- 你的程序在COMMIT之间提取数据（实际上是前一点的变体）。我们在第8章中介绍过这一点。
- 块清理。

前两点与Oracle的读一致性模型直接相关。如你从第7章中回忆的那样，你的查询结果是预先确定的，这意味着它们在Oracle开始检索第一行之前就已明确定义。Oracle通过使用undo段回滚自查询开始以来已更改的块，来提供数据库的这种一致时间点“快照”。你执行的每条语句，例如以下语句：

```
update t set x = 5 where x = 2;
insert into t select * from t where x = 2;
delete from t where x = 2;
select * from t where x = 2;
```

将看到T及其X=2行集的读一致性视图，无论数据库中有任何其他并发活动。

> **注意** 此处展示的四条语句只是示例，说明哪些类型的语句会看到T的读一致性视图。它们不打算在数据库中作为单个事务运行，因为第一条更新会导致后面三条语句看不到任何记录。它们纯粹用于说明。

所有“读取”表的语句都利用了这种读一致性。在刚才展示的示例中，UPDATE读取表以查找x=2的行（然后更新它们）。INSERT读取表以查找X=2的行，然后插入它们，以此类推。正是undo段的这种双重用途——既用于回滚失败的事务，又用于提供读一致性——导致了ORA-01555错误。

前面列表中的第三项是ORA-01555的一个更隐蔽的原因，因为它可能发生在只有一个会话的数据库中，并且当引发ORA-01555错误时，该会话并未修改正在查询的表！这似乎不可能——为什么我们需要一个我们可以保证未被修改的表的undo数据？我们很快就会发现。

在通过示例查看所有三种情况之前，我想先与你分享ORA-01555错误的一般解决方案：

- 设置参数UNDO_RETENTION（大于执行最长运行事务所需的时间）。可以使用V$UNDOSTAT来确定长时间运行查询的持续时间。此外，请确保磁盘上预留了足够的空间，以便undo段可以根据请求的UNDO_RETENTION增长到所需的大小。
- 在使用手动undo管理时，增加undo段的大小或添加更多undo段。这会降低在长时间运行查询过程中undo数据被覆盖的可能性。这种方法有助于解决前面提到的所有三点。请注意，这绝对不是首选方法；强烈建议使用自动undo管理。
- 减少查询的运行时间（对其进行调优）。如果可能，这始终是一件好事，因此可能是你首先尝试的事情。它减少了对更大undo段的需求。这种方法有助于解决前面提到的所有三点。
- 对相关对象收集统计信息。这有助于避免前面列出的第三点。由于块清理是非常大的批量UPDATE或INSERT的结果，因此在批量更新或大量加载后无论如何都需要进行统计信息收集。

我们将回到这些情况，因为了解它们很重要。在开始之前，将它们突出显示似乎很合适。

## undo段实际上确实太小

场景是这样的：你有一个系统，其中的事务都很小。因此，你只需要分配很少的undo段空间。例如，假设以下情况成立：

- 每个事务平均产生8KB的undo。
- 你平均每秒执行五个此类事务（每秒40KB的undo，每分钟2,400KB）。
- 你有一个事务平均每分钟发生一次，产生1MB的undo。总计，你每分钟产生约3.5MB的undo。
- 你为系统配置了15MB的undo。

在处理事务时，这对于该数据库来说是足够的undo。平均而言，undo段大约每三到四分钟就会循环并重复使用空间一次。如果你根据执行修改的事务来调整undo段的大小，那么你做得很好。

然而，在同一环境中，你有一些报告需求。其中一些查询运行时间非常长——也许需要五分钟。问题就出在这里。如果这些查询执行需要五分钟，并且它们需要查看查询开始时数据的状态，那么ORA-01555错误发生的可能性非常大。由于你的undo段在查询执行期间会循环，你知道自查询开始以来生成的一些undo信息已经不存在了——它已被覆盖。如果你命中一个在查询开始时附近被修改的块，该块的undo信息将缺失，你将收到ORA-01555错误。

下面是一个小示例。假设我们有一个包含块1、2、3、... 1,000,000的表。表9-2显示了可能发生的一系列事件。

