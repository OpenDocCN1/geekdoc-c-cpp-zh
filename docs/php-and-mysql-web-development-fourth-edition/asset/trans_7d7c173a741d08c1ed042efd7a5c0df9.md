
以这种方式对值进行分组计数时，GROUP BY 子句是必需的；它告诉 MySQL 在计数之前如何对值进行聚类。如果省略它，你只会得到一个错误。

将 COUNT(*) 与 GROUP BY 一起用于计数值，相比单独计算每个不同列值的出现次数，具有多个优势：

- 你不必事先知道汇总列中存在哪些值。
- 你只需要一个查询，而不是多个。
- 你可以用一个查询获得所有结果，因此可以对输出进行排序。

前两个优势对于更轻松地表达查询很重要。第三个优势很重要，因为它在显示结果时提供了更多灵活性。默认情况下，MySQL 使用 GROUP BY 子句中命名的列对结果进行排序，但你可以指定 ORDER BY 子句以不同的顺序进行排序。例如，如果你想按出生州对总统人数进行分组，但按代表性最强的州优先排序，你可以按如下方式使用 ORDER BY 子句：

```
mysql> SELECT state, COUNT(*) AS count FROM president
    -> GROUP BY state ORDER BY count DESC;
```

| 州 | 计数 |
|-------|-------|
| VA | 8 |
| OH | 7 |
| MA | 4 |
| NY | 4 |
| NC | 2 |
| VT | 2 |
| TX | 2 |
| SC | 1 |
| NH | 1 |
| PA | 1 |
| KY | 1 |
| NJ | 1 |
| IA | 1 |
| MO | 1 |
| CA | 1 |
| NE | 1 |
| GA | 1 |
| IL | 1 |
| AR | 1 |
| CT | 1 |

当你想要用于排序的列由汇总函数生成时，不能在 ORDER BY 子句中直接引用该函数。相反，为该列指定一个别名并按该方式引用它。前面的查询演示了这一点，其中 COUNT(*) 列被别名为 count。在 ORDER BY 子句中引用此类列的另一种方法是按其在输出中的位置。前面的查询可以改写如下：

```
SELECT state, COUNT(*) FROM president
GROUP BY state ORDER BY 2 DESC;
```

在 MySQL 中按位置引用列是允许的，但存在问题：

- 使用列位置会导致查询难以理解，因为数字不如名称有意义。
- 如果添加、删除或重新排序输出列，你必须记住检查 ORDER BY 子句，并在列号发生变化时修复它。
- 在 ORDER BY 子句中引用列位置的语法不再是标准 SQL 的一部分，应被视为已弃用。

别名没有这些问题。

如果你想使用 GROUP BY 对计算列的结果进行分组，可以使用别名或组位置来引用它，就像使用 ORDER BY 一样。以下查询确定每年每个月出生了多少位总统：

```
mysql> SELECT MONTH(birth) AS Month, MONTHNAME(birth) AS Name,
-> COUNT(*) AS count
-> FROM president GROUP BY Name ORDER BY Month;
```

| 月份 | 名称 | 计数 |
|---|---|---|
| 1 | 一月 | 4 |
| 2 | 二月 | 4 |
| 3 | 三月 | 4 |
| 4 | 四月 | 4 |
| 5 | 五月 | 2 |
| 6 | 六月 | 1 |
| 7 | 七月 | 4 |
| 8 | 八月 | 4 |
| 9 | 九月 | 1 |
| 10 | 十月 | 6 |
| 11 | 十一月 | 5 |
| 12 | 十二月 | 3 |

COUNT() 可以与 ORDER BY 和 LIMIT 结合使用。例如，要查找 president 表中代表性最强的四个州，请使用此语句：

```
mysql> SELECT state, COUNT(*) AS count FROM president
    -> GROUP BY state ORDER BY count DESC LIMIT 4;
```

| 州 | 计数 |
|-------|-------|
| VA | 8 |
| OH | 7 |
| MA | 4 |
| NY | 4 |

如果你不想使用 `LIMIT` 子句来限制查询输出，而是想查找 `COUNT()` 的特定值，请使用 `HAVING` 子句。`HAVING` 与 `WHERE` 类似，因为它指定输出行必须满足的条件。它与 `WHERE` 的区别在于，它可以引用 `COUNT()` 等汇总函数的结果。以下查询将告诉你哪些州由两位或更多总统代表：

```
mysql> SELECT state, COUNT(*) AS count FROM president
    -> GROUP BY state HAVING count > 1 ORDER BY count DESC;
```

| 州 | 计数 |
|-------|-------|
| VA | 8 |
| OH | 7 |
| MA | 4 |
| NY | 4 |
| WY | 2 |
| NC | 2 |
| VT | 2 |
| TX | 2 |

更一般地说，当你想要查找列中的重复值时，这是要运行的查询类型。或者，要查找非重复值，请使用 `HAVING count = 1`。

除了 `COUNT()` 之外，还有几个汇总函数。`MIN()`、`MAX()`、`SUM()` 和 `AVG()` 函数有助于确定列中的最小值、最大值、总和和平均值。你甚至可以同时使用它们全部。以下查询显示你所给的每次测验和考试的各种数值特征。它还显示计算每个值所包含的分数数量。（有些学生可能缺席且未被计入。）

```
mysql> SELECT
    -> event_id,
    -> MIN(score) AS minimum,
    -> MAX(score) AS maximum,
    -> MAX(score)-MIN(score)+1 AS span,
    -> SUM(score) AS total,
    -> AVG(score) AS average,
    -> COUNT(score) AS count
    -> FROM score
-> GROUP BY event_id;
```

当然，如果清楚 event_id 值代表的是测验还是考试，这些信息可能更有意义。但是，为了生成该信息，我们还需要查询 grade_event 表；我们将在第 1.4.9.10 节，“从多个表中检索信息”中重新讨论此查询。

如果你想生成提供“汇总的汇总”的额外输出行，请添加 WITH ROLLUP 子句。这告诉 MySQL 为分组行计算“超级聚合”值。以下是基于先前按性别统计学生数量的语句的一个简单示例。WITH ROLLUP 子句生成另一行，汇总两种性别的计数：

```
mysql> SELECT sex, COUNT(*) FROM student GROUP BY sex WITH ROLLUP;
```

| 性别 | 计数 |
|---|---|
| F | 15 |
| M | 16 |
| NULL | 31 |

分组列中的 NULL 表示相应的计数是前面各组的汇总值。

WITH ROLLUP 也可以与其他聚合函数一起使用。以下语句计算如前几段所示的成绩汇总，但也生成一行额外的超级聚合行：

```
mysql> SELECT
-> event_id,
-> MIN(score) AS minimum,
-> MAX(score) AS maximum,
-> MAX(score)-MIN(score)+1 AS span,
-> SUM(score) AS total,
-> AVG(score) AS average,
-> COUNT(score) AS count
-> FROM score
-> GROUP BY event_id
-> WITH ROLLUP;
```

| 事件ID | 最小值 | 最大值 | 跨度 | 总计 | 平均值 | 计数 |
|---|---|---|---|---|---|---|
| 1 | 9 | 20 | 12 | 439 | 15.1379 | 29 |
| 2 | 8 | 19 | 12 | 425 | 14.1667 | 30 |
| 3 | 60 | 97 | 38 | 2425 | 78.2258 | 31 |
| 4 | 7 | 20 | 14 | 379 | 14.0370 | 27 |
| 5 | 8 | 20 | 13 | 383 | 14.1852 | 27 |
| 6 | 62 | 100 | 39 | 2325 | 80.1724 | 29 |
| NULL | 7 | 100 | 94 | 6376 | 36.8555 | 173 |

在此输出中，最后一行显示基于所有前面的组汇总值计算的聚合值。

WITH ROLLUP 很有用，因为它提供了否则需要通过运行另一个查询才能获得的额外信息。使用单个查询更高效，因为服务器不需要检查两次数据。如果 GROUP BY 子句命名多个列，WITH ROLLUP 会生成包含更高级别汇总值的额外超级聚合行。

汇总函数很强大，玩起来很有趣，但很容易过度使用它们。考虑以下查询：

```
mysql> SELECT
    -> state AS State,
    -> AVG(TIMESTAMPDIFF(YEAR, birth, death)) AS Age
    -> FROM president WHERE death IS NOT NULL
    -> GROUP BY state ORDER BY Age;
```

| 州 | 年龄 |
|---|---|
| KY | 56.0000 |
| VT | 58.5000 |
| NC | 59.5000 |
| OH | 62.2857 |
| NH | 64.0000 |
| NY | 69.0000 |
| NJ | 71.0000 |
| TX | 71.0000 |
| MA | 72.0000 |
| VA | 72.3750 |
| PA | 77.0000 |
| SC | 78.0000 |
| CA | 81.0000 |
| MO | 88.0000 |
| IA | 90.0000 |
| NE | 93.0000 |
| IL | 93.0000 |
