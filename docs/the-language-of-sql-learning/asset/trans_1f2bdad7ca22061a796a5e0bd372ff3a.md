
## 分区

上一节讨论的排名函数的一种有用变体，是在应用排名函数之前将数据划分为*分区*的能力。我们之前指出，包含排名函数的*列列表*元素的一般格式是：

```sql
Rank_Function() OVER (ORDER BY expression [[ASC]|DESC])
```

数据分区涉及 PARTITION BY 关键字。使用分区时，包含排名函数的*列列表*元素的一般格式是：

```sql
Rank_Function() OVER (PARTITION BY expression_1
ORDER BY expression_2 [[ASC]|DESC])
```

在前面的示例中，我们忽略了 Exchange 列的值。使用分区，我们可以根据 Exchange 列的值（NYSE 或 NASDAQ）将数据分隔或*分区*为两个独立的组。数据分隔后，按前面所示应用排名函数。

为了说明，让我们修改上一节中使用 ROW_NUMBER 函数对数据进行排名、并根据市盈率给每一行分配行号的第一个查询。原始 SQL 语句是：

```sql
SELECT
ROW_NUMBER() OVER (ORDER BY PriceEarningsRatio) AS 'Row',
StockSymbol AS 'Symbol',
StockName AS 'Name',
Exchange AS 'Exchange',
PriceEarningsRatio AS 'PE Ratio'
FROM Stocks
ORDER BY PriceEarningsRatio
```

在我们的修改中，我们将在带有 ROW_NUMBER 函数的*列列表*元素中添加 PARTITION BY 关键字。我们还将重新排列列和 ORDER BY 子句的顺序，使数据以更易懂的布局呈现。新语句是：

```sql
SELECT
Exchange AS 'Exchange',
ROW_NUMBER() OVER (PARTITION BY Exchange ORDER BY PriceEarningsRatio)
AS 'Exchange Rank',
StockSymbol AS 'Symbol',
StockName AS 'Name',
PriceEarningsRatio AS 'PE Ratio'
FROM Stocks
ORDER BY Exchange, PriceEarningsRatio
```

结果是：

| 交易所 | 交易所排名 | 代码 | 市盈率 |
| :--- | :--- | :--- | :--- |
| NASDAQ | 1 | AAPL | 14 |
| NASDAQ | 2 | MSFT | 15 |
| NASDAQ | 3 | ORCL | 17 |
| NASDAQ | 4 | GOOG | 30 |
| NASDAQ | 5 | SBUX | 357 |
| NASDAQ | 6 | AMZN | 489 |
| NYSE | 1 | KRFT | 12 |
| NYSE | 2 | WMT | 15 |
| NYSE | 3 | GE | 18 |
| NYSE | 4 | MCD | 18 |
| NYSE | 5 | MMM | 20 |
| NYSE | 6 | DIS | 21 |
| NYSE | 7 | KO | 21 |
| NYSE | 8 | WBA | 24 |
| NYSE | 9 | HSY | 26 |

注意，我们将 ROW_NUMBER 函数的列别名从“Row”改为了“Exchange Rank”。这样做是因为我们现在有两组数据。将这一列称为行号没有意义，因为我们有两组连续编号。注意，ORDER BY 子句必须与排名函数中的 PARTITION BY 和 RANKING BY 表达式相对应。如果数据以一种方式分区和排名，却以另一种方式排序，结果可能难以理解。

请记住，分区与本章前面看到的 GROUP BY 子句不同。GROUP BY 子句的通常目的是对数据进行分组，然后对每个组应用聚合函数。例如，你可能希望按 Exchange 列分组，然后获取每个组的平均市盈率。这将提供 NASDAQ 和 NYSE 交易所的平均市盈率。相比之下，分区的概念会保持详细数据不变。创建分区只是为了对每个分区内的各个行应用排名。尽管为了排名将数据划分为组，但细节仍然保留，且不涉及聚合。

前面的示例说明了如何将分区与 ROW_NUMBER 排名函数一起使用。将分区应用于其他三个排名函数的方式完全相同。例如，如果我们想根据 Exchange 对数据进行分区，然后显示每个分区的四分位数，语句将是：

```sql
SELECT
Exchange AS 'Exchange',
NTILE(4) OVER (PARTITION BY Exchange ORDER BY PriceEarningsRatio)
AS 'Quartile',
StockSymbol AS 'Symbol',
PriceEarningsRatio AS 'PE Ratio'
FROM StockRankings
ORDER BY Exchange, PriceEarningsRatio
```

该语句的输出是：

| 交易所 | 四分位数 | 代码 | 市盈率 |
|---|---|---|---|
| NASDAQ | 1 | AAPL | 14 |
| NASDAQ | 1 | MSFT | 15 |
| NASDAQ | 2 | ORCL | 17 |
| NASDAQ | 2 | GOOG | 30 |
| NASDAQ | 3 | SBUX | 357 |
| NASDAQ | 4 | AMZN | 489 |
| NYSE | 1 | KRFT | 12 |
| NYSE | 1 | WMT | 15 |
| NYSE | 1 | GE | 18 |
| NYSE | 2 | MCD | 18 |
| NYSE | 2 | MMM | 20 |
| NYSE | 3 | DIS | 21 |
| NYSE | 3 | KO | 21 |
| NYSE | 4 | WBA | 24 |
| NYSE | 4 | HSY | 26 |

正如预期，现在数据按四分位数对 NASDAQ 和 NYSE 股票的行进行了排名。

到目前为止给出的排名函数和分区示例很有趣，但这些技术更有用的应用将在第 14 章“子查询”中看到。将数据划分为分区然后对每个分区应用排名的能力意味着，我们可以为数据集中的每个分区指定 top n 类型的选择。例如，假设我们想为每个客户选择最大的订单。我们可以按客户编号对数据进行分区，然后按订单金额对每一行进行排名。最终，我们希望每个客户只选择一个订单。这可以通过在查询中包含如下一行来实现：

```sql
ROW_NUMBER() OVER
(PARTITION BY CustomerNumber ORDER BY OrderAmount) AS TheRow
```

这将创建一个名为 TheRow 的计算字段，按 OrderAmount 对每个客户的订单进行排名。值最高的订单将被分配值 1。正如你将在第 14 章中看到的，然后可以从初始查询的结果中进行选择，只选择 TheRow 等于 1 的那些行。这将为我们提供每个客户的最大订单。这项技术可以应用于许多类似的情况。例如，我们可能想查看每个客户最近的订单，或者每个城市中最赚钱的客户。

## 展望未来

在本章中，我们介绍了几种聚合形式，从最简单的形式开始——消除重复项。然后我们介绍了一些聚合函数，它们与第 4 章中看到的标量函数属于不同类别的函数。当聚合函数与 GROUP BY 关键字结合使用时，其真正威力就会显现出来，GROUP BY 允许将数据分隔为组。我们还查看了 HAVING 子句的使用，它允许你将组级别的选择条件应用于聚合函数中的值。

我们以两个与求和相关的附加主题结束了本章。在 GROUP BY 和 HAVING 子句中使用 CASE 表达式，可以应用条件逻辑分组和组选择条件。最后，我们介绍了排名函数和分区，它们是组织详细数据的有用方式。通过使用 PARTITION BY 关键字，可以将数据分隔为组，并与排名函数结合使用。

我们的下一章关于小计和交叉表，为聚合值提供了额外的格式化选项。小计允许你将汇总信息添加到详细数据的展示中。交叉表提供了一种以更有利于清晰显示聚合数据的格式布局数据的新方法。

## 10 小计和交叉表

### 引入的关键字

- ROLLUP · GROUPING · CUBE · PIVOT · FOR

上一章提供了多种向查询添加聚合的方法。我们现在希望扩展该讨论，涵盖提供小计的附加选项。当我们聚合数据时，我们也移除了位于汇总总计下方的详细数据。聚合的全部意义在于用汇总替换详细数据。然而，用户有时希望看到详细数据，以及偶尔的汇总。这就是小计发挥作用的地方。小计通常通过添加到详细数据中的额外行来提供，这些行汇总关键列。

本章我们将涵盖的第二个主题与汇总数据如何显示给用户有关。在上一章中，数据被分组在一起，然后显示给用户。每一行数据表示被分组的值以及汇总值。这通常是显示数据的足够方式。但有时用户更喜欢交叉表格式的数据。交叉表格式是将组拆分为多列的格式。这会减少用户需要浏览的行数。许多报表工具通常采用交叉表布局。交叉表布局的一个典型示例是 Excel 数据透视表，它允许你在行和列中布局数据。在本章中，我们将展示如何使用 SQL 命令创建这种效果。
