

- 它们不能位于任何类型的簇中。
- 它们不能被分区。
- 它们不能通过 ANALYZE 表命令生成统计信息。

任何数据库中临时表的一个缺点是，优化器通常无法获取其真实的统计信息。在使用 *基于代价的优化器*（CBO）时，有效的统计信息对优化器的成功（或失败）至关重要。在没有统计信息的情况下，优化器会对数据分布、数据量以及索引的选择性进行猜测。当这些猜测错误时，为大量使用临时表的查询生成的查询计划可能远非最优。在许多情况下，正确的做法是根本不使用临时表，而是使用 INLINE VIEW（有关 INLINE VIEW 的示例，请参阅刚刚运行的最后一个 SELECT 语句——它在该位置包含两个 INLINE VIEW）。这样一来，Oracle 将能够访问表的所有相关统计信息，并制定出最优计划。

我发现许多人使用临时表，是因为他们在其他数据库中学到，在单个查询中连接太多表是不好的做法。对于 Oracle 开发，这是一种必须摒弃的做法。与其试图智胜优化器，将本应是单个查询的操作拆分成三四个查询，将子结果存储到临时表中，然后再合并临时表，不如直接编写一个能回答原始问题的单个查询。在单个查询中引用多个表是可以的；为此目的，Oracle 中不需要临时表这一拐杖。

然而，在其他情况下，在进程中使用临时表是正确的方法。例如，我曾编写过一个 Palm 同步应用程序，用于同步 Palm Pilot 中的日期簿与存储在 Oracle 中的日历信息。Palm 会提供自上次热同步以来被修改的所有记录列表。我必须获取这些记录，将其与数据库中的实时数据进行比较，更新数据库记录，然后生成要应用到 Palm 的更改列表。这是临时表非常有用的完美示例。我使用临时表在数据库中存储来自 Palm 的更改。然后，我运行了一个存储过程，将 Palm 生成的更改与实时（且非常大）的永久表进行比对，以发现需要对 Oracle 数据进行哪些更改，并找出需要从 Oracle 同步回 Palm 的更改。我需要对这些数据进行几轮处理。首先，我找出仅在 Palm 上被修改的所有记录，并在 Oracle 中做出相应更改。接下来，我找出自上次同步以来在 Palm 和我的数据库上都被修改的所有记录并将其协调一致。然后，我找出仅在数据库上被修改的所有记录，并将其更改放入临时表中。最后，Palm 同步应用程序从临时表中提取更改，并将其应用到 Palm 设备本身。断开连接后，临时数据将消失。

然而，我遇到的问题是，由于永久表已被分析，因此正在使用 CBO。临时表上没有统计信息（你可以分析临时表，但不会收集统计信息），CBO 会对其进行许多猜测，而开发者知道我可能期望的平均行数、数据分布、索引的选择性等等。我需要一种方式来告知优化器这些 *更好* 的猜测。这是通过为临时表生成统计信息来完成的。这引出了下一个主题：如何为临时表生成统计信息。

注意 由于 Oracle 12c 引入了收集临时表统计信息的重大增强功能，我将把收集临时表统计信息的主题分为两个部分：“12c 之前的统计信息”和“从 12c 开始的统计信息”。

## 12c 之前的统计信息

收集全局临时表优化器统计信息有三种方法。一种是通过动态采样（从 Oracle9i Release 2 及以上版本开始），另一种是使用 DBMS_STATS 包，它有两种方法来完成此操作。首先，让我们看看动态采样。

动态采样是优化器在硬解析查询时的一种能力，即扫描数据库中的段（对其进行采样）以收集有助于优化特定查询的统计信息。这类似于在硬解析期间执行一个微型的收集统计信息命令。在 Oracle 10g 及以上版本中，动态采样开箱即用，因为默认设置已从 1 提高到 2；在第 2 级，优化器在评估查询计划之前，会动态采样查询中引用的任何未分析对象。在 9i Release 2 中，设置为 1 会导致动态采样的使用频率大大降低。我们可以在 Oracle9i Release 2 中使用 ALTER SESSION 或 SYSTEM 命令，使其表现得像 Oracle 10g 的默认行为一样，也可以按如下方式使用动态采样提示：

```
ops$tkyte@ORA9IR2> create global temporary table gtt
  2  as
  3  select * from scott.emp where 1=0;

Table created.
```

```
ops$tkyte@ORA9IR2> insert into gtt select * from scott.emp;
14 rows created.
```

```
ops$tkyte@ORA9IR2> set autotrace traceonly explain
ops$tkyte@ORA9IR2> select /*+ first_rows */ * from gtt;
```

### 执行计划

```
------------------------------------------------------------
   0     SELECT STATEMENT Optimizer=HINT: FIRST_ROWS (Cost=17 Card=8168 Bytes=...
   1   0   TABLE ACCESS (FULL) OF 'GTT' (Cost=17 Card=8168 Bytes=710616)
```

```
ops$tkyte@ORA9IR2> select /*+ first_rows dynamic_sampling(gtt 2) */ * from gtt;
```

### 执行计划

```
------------------------------------------------------------
   0     SELECT STATEMENT Optimizer=HINT: FIRST_ROWS (Cost=17 Card=14 Bytes=1218)
   1   0   TABLE ACCESS (FULL) OF 'GTT' (Cost=17 Card=14 Bytes=1218)
```

```
ops$tkyte@ORA9IR2> set autotrace off
```

在此示例中，我们为查询中的表 GTT 将动态采样设置为第 2 级。如果不加干预，优化器猜测从表 GTT 返回 8,168 行。

注意 8,168 的默认值实际上是默认块大小的一个函数。在具有 4KB 块大小的数据库中，估计的行数会更小；使用 16KB 块时，则会更大。

使用动态采样，估计的基数将更接近实际情况（从而总体上带来更好的查询计划）。使用第 2 级设置，优化器会快速扫描表，以得出对该表真实大小的更现实估计。在 Oracle 10g 及更高版本中，这应该不再是问题，因为默认设置会触发动态采样：

```
EDOA@ORA11GR2> create global temporary table gtt
  2  as
  3  select * from scott.emp where 1=0;
Table created.
```

```
EDOA@ORA11GR2> insert into gtt select * from scott.emp;
14 rows created.
```

```
EDOA@ORA11GR2> set autotrace traceonly explain
EDOA@ORA11GR2> select * from gtt;
```

| ID | 操作 | 名称 | 行数 | 字节数 | 代价 (%CPU) | 时间 |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 14 | 1218 | 2 (0) | 00:00:01 |
| 1 | TABLE ACCESS FULL | GTT | 14 | 1218 | 2 (0) | 00:00:01 |

### 注意

- 本语句使用了动态采样（级别=2）

```
EDOA@ORA11GR2> set autotrace off
```

我们无需请求即可获得正确的基数。然而，动态采样并非没有代价——在查询解析时执行它会带来开销。如果我们事先收集了适当的代表性统计信息，就可以在硬解析时避免这种情况。这引出了 DBMS_STATS。

使用 DBMS_STATS 收集代表性统计信息有三种方法。第一种方法是使用带有 GATHER_SCHEMA_STATS 或 GATHER_DATABASE_STATS 调用的 DBMS_STATS。这些过程允许你传入一个名为 GATHER_TEMP 的参数，它是布尔类型且默认为 FALSE。当设置为 TRUE 时，任何 ON COMMIT PRESERVE ROWS 全局临时表都会收集并存储统计信息（此技术不适用于 ON COMMIT DELETE ROWS 表）。请考虑以下示例（注意，这是在空架构中完成的；唯一的对象是你所看到的创建对象）：

```
EDOA@ORA11GR2> create table emp as select * from scott.emp;
Table created.
```

```
EDOA@ORA11GR2> create global temporary table gtt1 ( x number )
  2 on commit preserve rows;
Table created.
```

```
EDOA@ORA11GR2> insert into gtt1 select user_id from all_users;
49 rows created.
```

```
EDOA@ORA11GR2> insert into gtt2 select user_id from all_users;
49 rows created.
```

```
EDOA@ORA11GR2> exec dbms_stats.gather_schema_stats( user );
PL/SQL procedure successfully completed.

