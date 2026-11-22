

这是一个常见的误解，认为 undo 用于将数据库物理地恢复到语句或事务执行前的状态，但事实并非如此。数据库在逻辑上被恢复到原来的状态——任何更改都在逻辑上被撤销——但数据结构，即数据库块本身，在回滚后可能会有所不同。其原因在于，在任何多用户系统中，都会有几十个、几百个或几千个并发事务。数据库的主要功能之一是协调对其数据的并发访问。我们的事务修改的块，通常也正被许多其他事务修改。因此，我们不能只是把一个块放回到事务开始时的样子——那可能会撤销别人的工作！例如，假设我们的事务执行了一个 INSERT 语句，导致分配了一个新的 extent（即，导致表增长）。我们的 INSERT 会使我们获取一个新块，为其格式化以供使用，并向其中写入一些数据。此时，另一个事务可能会过来向这个块插入数据。如果我们回滚事务，显然我们无法取消格式化和取消分配这个块。因此，当 Oracle 回滚时，它实际上是在做与我们最初所做的相反的逻辑等价操作。对于每个 INSERT，Oracle 都会执行一个 DELETE。对于每个 DELETE，Oracle 都会执行一个 INSERT。对于每个 UPDATE，Oracle 都会执行一个“anti-UPDATE”，即一个将行恢复到我们修改前状态的 UPDATE。

> 注意 这种 undo 生成对 direct-path 操作不适用，这类操作能够绕过表上的 undo 生成。我们稍后将更详细地讨论这些操作。

我们如何看到这一点？也许最简单的方法是按照以下步骤操作：

- 1. 创建一个空表。
- 2. 对表进行全表扫描，并观察读取它所执行的 I/O 量。
- 3. 向表中填充许多行（不提交）。
- 4. 回滚该工作并撤销它。
- 5. 第二次对表进行全表扫描，并观察所执行的 I/O 量。

So, let's create an empty table:

```
EODA@ORA12CR1> create table t
2   as
3   select *
4   from all_objects
5   where 1=0;
Table created.
```

现在，我们将在 SQL*Plus 中启用 AUTOTRACE 来查询它，以测量 I/O。

> 注意 在本示例中，我们每次都会对表进行两次全表扫描。目标是仅测量每次第二次执行的 I/O。这样可以避免计算优化器在可能发生的任何解析和优化期间执行的额外 I/O。

查询最初对表进行全表扫描不需要任何 I/O：

```
EODA@ORA12CR1> select * from t;
no rows selected
```

```
EODA@ORA12CR1> set autotrace traceonly statistics
EODA@ORA12CR1> select * from t;
no rows selected
```

### 统计信息

- 0 个递归调用
- 0 个数据块读取
- 0 个一致性读取
- 0 个物理读取

```
EODA@ORA12CR1> set autotrace off
```

起初，这可能会让你感到惊讶——特别是如果你是从 Oracle 11g Release 2 之前的版本就开始使用 Oracle 的用户——表上竟然有零个 I/O。这是由于 Oracle 11g Release 2 的一个新功能——延迟段创建。

> 注意 延迟段创建功能仅适用于 Oracle 的 Enterprise Edition。此功能在 Oracle 11g Release 2 及更高版本中默认启用。创建表时可以覆盖此默认行为。有关详细信息，请参见第 10 章。

如果你在旧版本中运行此示例，可能会看到大约三个 I/O。我们稍后会讨论这一点，但现在让我们继续这个示例。接下来，我们将向表中添加大量数据。我们将使其“增长”，然后全部回滚：

```
EODA@ORA12CR1> insert into t select * from all_objects;
18371 rows created.
```

```
EODA@ORA12CR1> rollback;
Rollback complete.
```

现在，如果我们再次查询表，我们会发现这次读取表需要大量 I/O：

```
EODA@ORA12CR1> select * from t;
no rows selected
```

```
EODA@ORA12CR1> set autotrace traceonly statistics
EODA@ORA12CR1> select * from t;
no rows selected
Statistics
----------------------------------------
0 recursive calls
0 db block gets
317 consistent gets
0 physical reads
```

```
EODA@ORA12CR1> set autotrace off
```

我们的 INSERT 在表的高水位标记（HWM）下添加的块仍然存在——已格式化，但为空。我们的全表扫描必须读取它们，以查看它们是否包含任何行。此外，第一次运行查询时，我们观察到零个 I/O。这是由于 Oracle 11g Release 2 中表创建的默认模式——使用延迟段创建。当我们发出 CREATE TABLE 时，没有分配任何存储，连一个 extent 都没有。段创建被推迟到 INSERT 发生时，当我们回滚时，段仍然存在。你可以通过一个更小的示例轻松看到这一点。这次我将显式请求延迟段创建，尽管它在 11g Release 2 中默认启用：

```
EODA@ORA12CR1> drop table t purge;
Table dropped.
EODA@ORA12CR1> create table t ( x int )
2 segment creation deferred;
Table created.
```

```
EODA@ORA12CR1> select extent_id, bytes, blocks
2 from user_extents
3 where segment_name = 'T'
4 order by extent_id;
no rows selected
```

```
EODA@ORA12CR1> insert into t(x) values (1);
1 row created.
```

```
EODA@ORA12CR1> rollback;
Rollback complete.
```

```
EODA@ORA12CR1> select extent_id, bytes, blocks
2 from user_extents
3 where segment_name = 'T'
4 order by extent_id;
```

| 扩展 ID | 字节 | 块 |
|---|---|---|
| 0 | 65536 | 8 |

如你所见，表最初创建时没有分配任何存储——该表未使用任何 extent。执行 INSERT 后紧跟 ROLLBACK，我们可以看到 INSERT 分配了存储——但 ROLLBACK 不会“释放”它。

这两点合在一起——段实际上是由 INSERT 创建的，但没有被 ROLLBACK“取消创建”，而且 INSERT 创建的新格式化块在第二次扫描时被读取——表明回滚是一个逻辑上的“将数据库恢复到原来状态”的操作。数据库不会完全恢复到原来的样子，只是在逻辑上相同。

## Redo 和 Undo 如何协同工作

现在让我们来看看 redo 和 undo 在各种场景下如何协同工作。例如，我们将讨论在处理 INSERT 时 redo 和 undo 生成的情况，以及 Oracle 在不同时间点发生故障时如何使用这些信息。

值得注意的是，undo 信息（存储在 undo 表空间或 undo 段中）也受到 redo 的保护。换句话说，undo 数据就像表数据或索引数据一样被处理——对 undo 的更改会生成一些 redo，这些 redo 会被记录（到日志缓冲区，然后到重做日志文件）。当我们讨论系统崩溃时会发生什么时，这将变得清晰。Undo 数据被添加到 undo 段中，并缓存在缓冲区缓存中，就像任何其他数据一样。

## 示例 INSERT-UPDATE-DELETE-COMMIT 场景

For this example, assume we've created a table with an index as follows:

```
create table t(x int, y int);
create index ti on t(x);
```

And then we will investigate what might happen with a set of statements like this:

```
insert into t (x,y) values (1,1);
update t set x = x+1 where x = 1;
delete from t where x = 2;
```

我们将沿着不同的路径跟踪此事务，并找出以下问题的答案：

- 如果在处理这些语句的不同时间点发生系统故障，会发生什么？
- 如果缓冲区缓存填满，会发生什么？
- 如果在任何时间点执行 ROLLBACK，会发生什么？
- 如果成功并执行 COMMIT，会发生什么？

## INSERT

初始的 INSERT INTO T 语句会生成 redo 和 undo。生成的 undo 包含足够的信息来使 INSERT“消失”。INSERT INTO T 生成的 redo 包含足够的信息来使 INSERT 再次发生。

INSERT 发生后，我们将面临图 9-1 所示的场景。

