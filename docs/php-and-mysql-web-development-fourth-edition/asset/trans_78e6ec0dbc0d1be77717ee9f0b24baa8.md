

具体地，那里的讨论使用了以下三个逻辑等价的 WHERE 子句的示例，其中只有第三个能够使用索引：

```
WHERE TO_DAYS(date_col) - TO_DAYS(CURDATE()) <= cutoff
WHERE TO_DAYS(date_col) <= cutoff + TO_DAYS(CURDATE())
WHERE date_col < DATE_ADD(CURDATE(), INTERVAL cutoff DAY)
```

EXPLAIN 使你能够检查一种表达式的写法是否优于另一种。为了看清这一点，让我们尝试每个 WHERE 子句来搜索 member 表中 expiration 列的值，使用 30 天的截止值。但是，正如最初创建时那样，member 表在 expiration 列上没有索引。为了能够看到索引使用与表达式写法之间的关系，首先为 expiration 列建立索引：

```
mysql> ALTER TABLE member ADD INDEX (expiration);
```

然后尝试对每种表达式形式使用 EXPLAIN，以查看优化器得出的执行计划：

```
mysql> EXPLAIN SELECT * FROM MEMBER
-> WHERE TO_DAYS(expiration) - TO_DAYS(CURDATE()) < 30\G
```

```
*************************** 1. row ***************************
           id: 1
      select_type: SIMPLE
            table: MEMBER
            type: ALL
   possible_keys: NULL
            key: NULL
        key_len: NULL
            ref: NULL
           rows: NULL
          Extra: Using where
```

```
mysql> EXPLAIN SELECT * FROM MEMBER
-> WHERE TO_DAYS(expiration) < 30 + TO_DAYS(CURDATE())\G
```

```
*************************** 1. row ***************************
           id: 1
      select_type: SIMPLE
            table: MEMBER
            type: ALL
   possible_keys: NULL
            key: NULL
        key_len: NULL
            ref: NULL
           rows: 102
          Extra: Using where
```

```
mysql> EXPLAIN SELECT * FROM MEMBER
-> WHERE expiration < DATE_ADD(CURDATE(), INTERVAL 30 DAY)\G
```

```
*************************** 1. row ***************************
           id: 1
      select_type: SIMPLE
            table: MEMBER
            type: range
   possible_keys: expiration
            key: expiration
        key_len: 4
            ref: NULL
           rows: 6
          Extra: Using where
```

前两个语句的结果表明未使用索引。type 值指示如何从表中读取值。ALL 表示“将检查所有行”。也就是说，将执行全表扫描，而无法从索引中获益。每个与键相关的列中的 NULL 也表明不会使用任何索引。

相比之下，第三个语句的结果表明 WHERE 子句的写法使优化器能够使用 expiration 列上的索引：

- type 值指示它可以使用索引来搜索特定范围的值（即小于表达式右侧给定日期的值）。
- possible_keys 和 key 值表明 expiration 上的索引被视为候选索引，并且也是实际将要使用的索引。
- rows 值表明优化器估计需要检查 6 行来处理查询。这比前两个执行计划中的 102 更好。

EXPLAIN 的第二个用途是找出添加索引是否有助于优化器更高效地执行语句。在本示例中，我将使用两个最初未建立索引的表。这足以展示创建索引的效果。相同的原则也适用于涉及多个表的更复杂的连接。

假设我们有两个表 t1 和 t2，每个表都有 1,000 行，包含 1 到 1000 的值。我们将要检查的查询查找两个表中对应值相同的行：

```
mysql> SELECT t1.i1, t2.i2 FROM t1 INNER JOIN t2
-> WHERE t1.i1 = t2.i2;
```

| i1 | i2 |
|----|----|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 4 |
| 5 | 5 |
| ... | ... |

当两个表上都没有索引时，EXPLAIN 产生以下结果：

```
mysql> EXPLAIN SELECT t1.i1, t2.i2 FROM t1 INNER JOIN t2
-> WHERE t1.i1 = t2.i2\G
*************************** 1. row ***************************
           id: 1
  select_type: SIMPLE
        table: t1
         type: ALL
possible_keys: NULL
          key: NULL
      key_len: NULL
          ref: NULL
         rows: 1000
        Extra:
*************************** 2. row ***************************
           id: 1
  select_type: SIMPLE
        table: t2
         type: ALL
possible_keys: NULL
          key: NULL
      key_len: NULL
          ref: NULL
         rows: 1000
        Extra: Using where
```

在这里，type 列中的 ALL 表示检查所有行的全表扫描。possible_keys 列中的 NULL 表示未找到可用于加速查询的候选索引。（由于缺乏合适的索引，key、key_len 和 ref 列也全为 NULL。）Using where 表示使用 WHERE 子句中的信息来识别符合条件的行。

这些信息告诉我们，优化器未找到用于更高效执行查询的有用信息，并将按以下方式进行：

- 它将对 t1 执行全表扫描。
- 对于来自 t1 的每一行，它将对 t2 执行全表扫描，使用 WHERE 子句中的信息来识别符合条件的行。

rows 值显示优化器关于查询每个阶段需要检查多少行的估计。t1 的估计为 1000，因为将执行全表扫描。同样，t2 的估计为 1000，但这是针对 t1 中的每一行。换句话说，优化器估计处理查询将检查的行组合数为 1,000 × 1,000，即一百万。这非常浪费精力，因为只有 1,000 个组合实际上满足 WHERE 子句中的条件。

为了使此查询更高效，在连接列之一上添加索引，然后再次尝试 EXPLAIN 语句：

```
mysql> ALTER TABLE t2 ADD INDEX (i2);
mysql> EXPLAIN SELECT t1.i1, t2.i2 FROM t1 INNER JOIN t2
-> WHERE t1.i1 = t2.i2\G
*************************** 1. row ***************************
       id: 1
 select_type: SIMPLE
       table: t1
          type: ALL
possible_keys: NULL
        key: NULL
    key_len: NULL
        ref: NULL
       rows: 1000
      Extra:
*************************** 2. row ***************************
       id: 1
 select_type: SIMPLE
       table: t2
          type: ref
possible_keys: i2
        key: i2
    key_len: 5
        ref: sampdb.t1.i1
       rows: 10
      Extra: Using where
```

这是一种改进。t1 的输出保持不变（表示表上仍将执行全表扫描），但优化器可以以不同方式处理 t2：

- type 已从 ALL 更改为 ref，这意味着可以使用引用值（来自 t1.i1 的值）执行索引查找，以定位 t2 中的符合条件的行。
- 引用值在 ref 字段中给出：sampdb.t1.i1
- rows 值已从 1000 下降到 10，这表明优化器认为对于 t1 中的每一行，只需检查 t2 中的 10 行。（这是一个略显悲观的估计。实际上，t2 中只有一行会与 t1 中的每一行匹配。我们稍后将看到如何帮助优化器改进此估计。）估计的行组合总数为 1,000 × 10 = 10,000。这比没有任何索引时之前的一百万的估计要好得多。

为 t1.i1 建立索引有任何价值吗？毕竟，对于这个特定的连接，有必要扫描其中一个表，并且不需要索引来执行此操作。为了看看是否有任何效果，为 t1.i1 建立索引并再次运行 EXPLAIN：

```
mysql> ALTER TABLE t1 ADD INDEX (i1);
mysql> EXPLAIN SELECT t1.i1, t2.i2 FROM t1 INNER JOIN t2
-> WHERE t1.i1 = t2.i2\G
```

```
*************************** 1. row ***************************
id: 1
select_type: SIMPLE
table: t1
type: index
possible_keys: i1
key: i1
key_len: 5
ref: NULL
rows: 1000
Extra: Using index
```

```
*************************** 2. row ***************************
id: 1
select_type: SIMPLE
table: t2
type: ref
possible_keys: i2
key: i2
key_len: 5
ref: sampdb.t1.i1
rows: 10
Extra: Using where; Using index
```

此输出与之前的 EXPLAIN 类似，但添加索引确实对 t1 的输出产生了一些差异。type 已从 NULL 更改为 index，Extra 已从空白更改为 Using index。这些变化表明，尽管仍将对索引值执行全表扫描，但优化器现在可以直接从索引中读取它们，而根本不需要访问数据文件。当优化器知道可以仅通过查询索引文件来获取所需的所有信息时，你会看到 MyISAM 表的这种结果。当优化器可以仅使用来自索引的信息而无需再次查找来获取数据行时，你也会看到 InnoDB 表的这种结果。

我们可以采取的进一步步骤来帮助优化器做出更好的成本估计是运行 ANALYZE TABLE。这会导致服务器生成关于键值分布的统计信息。分析表并再次运行 EXPLAIN 会产生更好的 rows 估计：

```
mysql> ANALYZE TABLE t1, t2;
mysql> EXPLAIN SELECT t1.i1, t2.i2 FROM t1 INNER JOIN t2
-> WHERE t1.i1 = t2.i2\G
```

```
*************************** 1. row ***************************
id: 1
select_type: SIMPLE
table: t1
type: index
possible_keys: i1
```

