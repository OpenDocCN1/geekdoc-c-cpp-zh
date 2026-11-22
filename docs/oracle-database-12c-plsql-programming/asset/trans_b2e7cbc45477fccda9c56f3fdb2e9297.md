

输出显示，对 PART_2 进行了全表扫描，因为没有可用索引包含指向 PART_2 中数据的条目。我们可以指示 Oracle 通过重建与 PART_2 分区关联的索引分区，来创建指向 PART_2 中数据的索引条目：

```
EODA@ORA12CR1> alter index pi1 rebuild partition part_2;
Index altered.
```

重新运行之前的 select 查询显示，优化器现在正在使用指向 PART_2 表分区的局部分区索引：

| Id | 操作 | 名称 | Pstart | Pstop |
|---|---|---|---|---|
| 0 | SELECT STATEMENT | | | |
| 1 | PARTITION RANGE SINGLE | | 2 | 2 |
| 2 | INDEX RANGE SCAN | PI1 | 2 | 2 |

这样一来，部分索引允许你在加载表分区时禁用索引（从而提高加载速度），随后可以重建部分索引使其可用。

## 分区与性能，再探

我多次听到有人说：“我对分区非常失望。我们对最大的表进行了分区，_它变得慢得多_。分区是提升性能的功能，这话也不尽然！”

分区对整体查询性能可能产生以下三种影响之一：

- 使你的查询运行得更快
- 对你的查询性能毫无影响
- 使你的查询运行得慢得多，并消耗比未分区实现多得多的资源

在数据仓库中，如果了解对数据提出的问题，第一条要点是非常可行的。分区可以通过排除大量数据来积极影响那些经常全表扫描大型数据库表的查询。假设你有一张包含 10 亿行数据的表。其中有一个时间戳属性。你的查询将从该表中检索一年的数据（而该表有 10 年的数据）。你的查询使用全表扫描来检索这些数据。如果按此时间戳条目进行了分区——例如，每月一个分区——那么你就可以只全表扫描十分之一的数据（假设数据多年来分布均匀）。分区消除将把其他 90% 的数据排除在考虑之外。你的查询可能会运行得更快。

现在，考虑 OLTP 系统中的类似表。在这种类型的应用程序中，你绝不会检索 10 亿行表中 10% 的数据。因此，数据仓库中看到的巨大速度提升在事务系统中是无法实现的。你所做的工作不同，同样的可能改进也不现实。因此，一般来说，在你的 OLTP 系统中，第一条要点无法实现，你也不会主要为了提升性能而应用分区。提高可用性——绝对会。管理便利性——非常有用。但在 OLTP 系统中，我要说你必须努力确保实现第二条要点：即对你的查询性能毫无影响，无论是正面还是负面。很多时候，你的目标是在不影响查询响应时间的前提下应用分区。

在许多场合，我看到实施团队发现自己有一张中等大小的表，比如 1 亿行。现在，1 亿听起来是个非常大的数字（五年或十年前确实如此，但时间会改变一切）。于是团队决定对数据进行分区。但在查看数据时，没有逻辑属性适合用于范围分区。也没有合适的属性。同样，列表分区也不合适。这张表中没有任何东西凸显出来作为分区的正确依据。因此，团队选择对主键进行哈希分区，而主键恰好由 Oracle 序列号填充。它看起来很完美，是唯一的且易于哈希，许多查询的形式是 SELECT * FROM T WHERE PRIMARY_KEY = :X。但问题是，针对该对象还有许多其他查询不是这种形式。为了说明问题，假设所讨论的表实际上是 ALL_OBJECTS 数据字典视图，虽然内部许多查询的形式是 WHERE OBJECT_ID = :X，但最终用户经常向应用程序提出以下请求：

- 显示 SCOTT 的 EMP 表详细信息（where owner = :o and object_type = :t and object_name = :n）。
- 显示 SCOTT 拥有的所有表（where owner = :o and object_type = :t）。
- 显示 SCOTT 拥有的所有对象（where owner = :o）。

为了支持这些查询，你在 (OWNER, OBJECT_TYPE, OBJECT_NAME) 上有一个索引。但你还读到本地索引更可用，并且你希望系统更可用，因此你实现了它们。你最终以 16 个哈希分区重新创建了表，如下所示：

```
EODA@ORA12CR1> create table t
  2  ( OWNER, OBJECT_NAME, SUBOBJECT_NAME, OBJECT_ID, DATA_OBJECT_ID,
  3        OBJECT_TYPE, CREATED, LAST_DDL_TIME, TIMESTAMP, STATUS,
  4        TEMPORARY, GENERATED, SECONDARY )
  5    partition by hash(object_id)
  6    partitions 16
  7    as
  8    select OWNER, OBJECT_NAME, SUBOBJECT_NAME, OBJECT_ID, DATA_OBJECT_ID,
  9        OBJECT_TYPE, CREATED, LAST_DDL_TIME, TIMESTAMP, STATUS,
 10        TEMPORARY, GENERATED, SECONDARY
 11    from all_objects;
Table created.
```

```
EODA@ORA12CR1> create index t_idx
  2  on t(owner,object_type,object_name)
  3  LOCAL
  4  /
Index created.
```

```
EODA@ORA12CR1> exec dbms_stats.gather_table_stats( user, 'T' );
PL/SQL procedure successfully completed.
```

然后你执行你知道会频繁运行的典型 OLTP 查询：

```
variable o varchar2(30)
variable t varchar2(30)
variable n varchar2(30)

exec :o := 'SCOTT'; :t := 'TABLE'; :n := 'EMP';
```

```
select *
from t
where owner = :o
and object_type = :t
and object_name = :n
/
select *
from t
where owner = :o
and object_type = :t
/
select *
from t
where owner = :o
/
```

但是，当你使用 SQL_TRACE=TRUE 运行并查看生成的 TKPROF 报告时，你会注意到以下性能特征：

```
select * from t where owner = :o and object_type = :t and object_name = :n
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| total | 4 | 0.00 | 0.01 | 0 | 34 | 0 | 1 |
| ... | | | | | | | |
| Rows (1st) | Rows (avg) | Rows (max) | Row Source Operation | | | | |
| 1 | 1 | 1 | PARTITION HASH ALL PARTITION: 1 16 (cr=34 pr=0 pw=0 time=95.... | | | | |
| 1 | 1 | 1 | TABLE ACCESS BY LOCAL INDEX ROWID BATCHED T PARTITION: .... | | | | |
| 1 | 1 | 1 | INDEX RANGE SCAN T_IDX PARTITION: 1 16 (cr=33 pr=0 pw=0.... | | | | |

你将其与未实现分区的同一表进行比较，发现如下情况：

```
select * from t where owner = :o and object_type = :t and object_name = :n
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| total | 4 | 0.00 | 0.00 | 0 | 4 | 0 | 1 |
| ... | | | | | | | |
| Rows (1st) | Rows (avg) | Rows (max) | Row Source Operation | | | | |
| 1 | 1 | 1 | TABLE ACCESS BY INDEX ROWID BATCHED T (cr=4 pr=0 pw=0.... | | | | |
| 1 | 1 | 1 | INDEX RANGE SCAN T_IDX (cr=3 pr=0 pw=0 time=14 us cost=1.... | | | | |

你可能会立即（错误地）得出结论：分区导致 I/O 增加了八倍：未分区时 4 次查询模式获取，分区后 34 次。如果你的系统之前存在高一致性读（逻辑 I/O）的问题，现在情况更糟。如果之前没有，现在可能会出现。其他两个查询也可以观察到同样的情况。在下面，第一行标题对应分区表，第二行对应未分区表：

```
select * from t where owner = :o and object_type = :t
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| total | 5 | 0.00 | 0.00 | 0 | 49 | 0 | 20 |
| total | 5 | 0.00 | 0.00 | 0 | 11 | 0 | 20 |

```
select * from t where owner = :o
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| total | 5 | 0.00 | 0.00 | 0 | 665 | 0 | 26 |
| total | 5 | 0.00 | 0.00 | 0 | 628 | 0 | 26 |

每个查询的结果相同，但消耗了显著更多的 I/O 来完成——这不好。根本原因是什么？索引分区方案。请注意前面的执行计划中最后一行列出的分区：1 到 16。

```
1     1     1     1  PARTITION HASH ALL PARTITION: 1 :16 (cr=34 pr=0 pw=0 time=95 ....
1     1     1     1   TABLE ACCESS BY LOCAL INDEX ROWID BATCHED T PARTITION: ....
1     1     1     1    INDEX RANGE SCAN T_IDX PARTITION: 1 :16 (cr=33 pr=0 pw=0....
```

此查询必须查看每一个索引分区。原因是 SCOTT 的条目可能存在于 _每一个_ 索引分区中，而且很可能确实如此。索引按 OBJECT_ID 逻辑哈希分区；任何使用此索引且谓词中不引用 OBJECT_ID 的查询都必须考虑 _每一个_ 索引分区！那么，解决方案是什么？你应该对索引进行全局分区。以之前的情况为例，我们可以选择对索引进行哈希分区：

> **注意** 索引的哈希分区是 Oracle 10g 中添加的功能，Oracle9i 中不可用。关于哈希分区索引的范围扫描，有一些需要考虑的事项，我们将在本节后面讨论。

```
EODA@ORA12CR1> create index t_idx
  2  on t(owner,object_type,object_name)
  3  global
  4  partition by hash(owner)
  5  partitions 16
  6  /
Index created.
```

与我们之前调查的哈希分区表类似，Oracle 将获取 OWNER 值，将其哈希到 1 到 16 之间的分区，并将索引条目放入其中。现在当我们再次查看这三个查询的 TKPROF 信息时，如下所示，我们可以看到我们与之前未分区表执行的工作非常接近——也就是说，我们没有对查询执行的工作产生负面影响：

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| total | 4 | 0.00 | 0.00 | 0 | 4 | 0 | 1 |
| total | 5 | 0.00 | 0.00 | 0 | 11 | 0 | 20 |
| total | 5 | 0.00 | 0.00 | 0 | 628 | 0 | 26 |

