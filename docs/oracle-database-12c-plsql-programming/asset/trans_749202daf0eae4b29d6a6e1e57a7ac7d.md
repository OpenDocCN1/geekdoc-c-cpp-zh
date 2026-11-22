

然而，需要注意的是，哈希分区索引不能进行范围扫描；一般来说，它最适合精确等值查询（等于或 IN 列表）。如果你使用前面的索引查询“WHERE OWNER > :X”，它将无法使用分区消除执行简单的范围扫描。你将不得不检查所有 16 个哈希分区。

## 使用 ORDER BY

这个例子让我想起一个不相关但非常重要的事实。在查看哈希分区索引时，我们面临另一种情况：使用索引检索数据不会自动按排序顺序检索数据。许多人假设，如果查询计划显示使用索引检索数据，那么数据将按排序顺序检索。这从来都不是真的。我们以任何排序顺序检索数据的唯一方法是在查询中使用 ORDER BY 子句。如果你的查询不包含 ORDER BY 语句，则不能对数据的排序顺序做任何假设。

下面的快速示例演示了这一点。我们创建一个 ALL_USERS 的副本作为小表，并在 USER_ID 列上创建一个带有四个分区的哈希分区索引：

```
EODA@ORA12C1> create table t
  2  as
  3  select *
  4  from all_users
  5  /
Table created.
EODA@ORA12C1> create index t_idx
  2  on t(user_id)
  3  global
  4  partition by hash(user_id)
  5  partitions 4
  6  /
Index created.
```

现在，我们将查询该表并使用提示让 Oracle 使用该索引。请注意数据的顺序（实际上是缺乏顺序）：

```
EODA@ORA12C1> set autotrace on explain
EODA@ORA12C1> select /*+ index( t t_idx ) */ user_id
  2  from t
  3  where user_id > 0
  4  /
```

| USER_ID |
|---------|
| ...     |
| 13      |
| ...     |
| 97      |
| 22      |
| ...     |
| 104     |
| 8       |
| ...     |
| 93      |
| ...     |
| 7       |
| ...     |
| 96      |

43 行已选中。

| ID | 操作 | 名称 | 行数 | 字节 | 成本 (%CPU) | 时间 | 起始分区 | 结束分区 |
|---|---|---|---|---|---|---|---|---|
| 0 | SELECT 语句 | | 43 | 172 | 4 (0) | 00:00:01 | | |
| 1 | 分区哈希全部 | | 43 | 172 | 4 (0) | 00:00:01 | 1 | 4 |
| * 2 | 索引范围扫描 | T_IDX | 43 | 172 | 4 (0) | 00:00:01 | 1 | 4 |

```
EODA@ORA12C1> set autotrace off
```

因此，尽管 Oracle 在范围扫描中使用了索引，但数据显然未排序。事实上，你可能会在此数据中观察到一种模式。这里有四个排序结果：... 替换了递增的值；并且在 USER_ID = 13 和 97 的行之间，输出中的值是递增的。然后出现了 USER_ID = 22 的行。我们观察到的是，Oracle 从每个哈希分区依次返回“已排序的数据”。

这只是一个警告：除非你的查询包含 ORDER BY，否则你没有理由期望以任何排序顺序返回数据。（而且，GROUP BY 也不一定会排序！没有任何东西可以替代 ORDER BY。）

这意味着分区对 OLTP 性能完全没有正面影响吗？不，并非完全如此——你只需要换个角度来看。一般来说，它不会对 OLTP 中的数据检索性能产生积极影响；相反，必须小心确保数据检索不受负面影响。但在数据修改方面，分区在高并发环境下可能会提供显著的好处。

并发是考虑使用单个索引并添加主键的另一个原因。当你分区表时，只有一个表：所有分区都进入这个单一表中。此表上的空闲列表可能存在争用。此外，OBJECT_ID 列上的主键索引将是一个重型右侧索引，如第 11 章所讨论。推测它将由序列填充；因此，所有插入都将发生在最右侧块之后，导致缓冲区忙等待。此外，人们将争用单个索引结构 T_IDX。到目前为止，有很多单一项目。

进入分区。按 OBJECT_ID 将表哈希分区为 16 个分区。现在有 16 个表可供争用，每个表同时访问的用户数只有原来的十六分之一。你在 OBJECT_ID 上将主键索引本地分区为 16 个分区。你现在有 16 个右侧，每个索引结构接收的工作量只有之前的十六分之一。以此类推。也就是说，你可以在高并发环境下使用分区来减少争用，就像我们在第 11 章中使用反向键索引来减少缓冲区忙等待一样。但是，你必须意识到，分区数据的过程本身比不分区消耗更多 CPU。也就是说，确定数据放置位置所需的 CPU 比数据只有一个去处时更多。

因此，与所有事情一样，在将分区应用于系统以提高性能之前，请确保了解该系统的需求。如果你的系统当前是 CPU 瓶颈，但该 CPU 使用率不是由于争用和闩锁等待引起的，那么引入分区可能会使问题变得更糟，而不是更好！

## 维护便利性特性

在本章开头，我陈述了目标是提供一个使用分区实现应用程序的实用指南，并且我不会过多关注管理。但是，从 Oracle 12c 开始有几个新的管理功能值得讨论，即：

- 多个分区维护操作
- 级联交换
- 级联删除

这些功能在维护便利性、数据完整性和性能方面产生积极影响。因此，在实现分区时了解这些功能非常重要。

### 多个分区维护操作

此功能简化了分区管理，并在某些场景下减少了执行维护操作所需的数据库资源。在 Oracle 12c 之前，执行添加分区等分区操作时，你只能一次处理一个分区。例如，请看以下范围分区表：

```
EODA@ORA12C1> create table p_table
2  (a int)
3  partition by range (a)
4  (partition p1 values less than (1000),
5   partition p2 values less than (2000));
Table created.
```

在 12c 之前，如果你想向表添加两个分区，需要使用两条独立的 SQL 语句：

```
EODA@ORA12C1> alter table p_table add partition p3 values less than (3000);
Table altered.

EODA@ORA12C1> alter table p_table add partition p4 values less than (4000);
Table altered.
```

从 Oracle 12c 开始，你可以在一条语句中执行多个分区操作。前面的代码可以按如下方式运行：

```
EODA@ORA12C1> alter table p_table add
2  partition p3 values less than (3000),
3  partition p4 values less than (4000);
Table altered.
```

> **注意** 除了添加分区外，多个分区维护操作还可应用于删除、合并、拆分和截断。

在一条 DDL 语句中执行多个维护分区操作对于拆分分区尤其有利，因此值得更多讨论。考虑一下在 Oracle 11g 中，如果你需要将 P2014 年度分区拆分为四个季度分区：Q1、Q2、Q3 和 Q4，会发生什么情况。你将不得不使用三条独立的 DDL 语句拆分 P2014；每个操作都需要扫描正在拆分的分区中的所有行。Oracle 确定行应插入到哪个分区，然后插入。不得不多次拆分和重新拆分消耗的资源比将多个分区作为单个操作拆分要多。一个小示例将说明这一点。让我们通过创建表并加载数据来设置此场景：

```
EODA@ORA12C1> create table sales(
2 sales_id int
3 ,s_date date)
4 PARTITION BY RANGE (s_date)
5 (PARTITION P2014 VALUES LESS THAN (to_date('01-jan-2015' , 'dd-mon-yyyy')));
Table created.
```

```
EODA@ORA12C1> insert into sales
2 select level, to_date('01-jan-2014','dd-mon-yyyy') + ceil(dbms_random.value(1,364))
3 from dual connect by level < 100000;
99999 rows created.
```

接下来，我们创建一个小实用函数，以帮助测量执行操作时消耗的资源：

```
EODA@ORA12C1> create or replace function get_stat_val( p_name in varchar2 ) return number
2 as
3 l_val number;
4 begin
5 select b.value
6 into l_val
7 from v$statname a, v$mystat b
8 where a.statistic# = b.statistic#
9 and a.name = p_name;
10 return l_val;
11 end;
12 /
Function created.
```

现在我们将使用 12c 之前的方法将分区拆分为多个分区，并测量我们会话生成的重做量。使用 GET_STAT_VAL，我们获取重做统计信息的当前值：

```
EODA@ORA12C1> var r1 number
EODA@ORA12C1> exec :r1 := get_stat_val('redo size');
PL/SQL procedure successfully completed.
```

使用 DBMS_UTILITY，我们将记录当前 CPU 时间：

```
EODA@ORA12C1> var c1 number
EODA@ORA12C1> exec :c1 := dbms_utility.get_cpu_time;
PL/SQL procedure successfully completed.
```

