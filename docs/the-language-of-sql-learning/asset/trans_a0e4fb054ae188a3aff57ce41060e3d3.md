
让我们从一个示例开始，该示例说明了如何显示 5 的二次方。这通常被称为“5 的平方”。该 SELECT 语句：

```sql
SELECT POWER(5,2) AS '5 Squared'
```

返回以下数据：

| 5 Squared |
| --- |
| 25 |

在此示例中，5 是要评估的数值，2 是指数的值。请记住，一个数的平方根可以表示为小于 1 的小数指数，因此我们可以按如下方式计算 25 的平方根。该语句：

```sql
SELECT POWER(25,.5) AS 'Square Root of 25'
```

返回以下数据：

| Square Root of 25 |
| --- |
| 5 |

用代数术语来说，该计算将 25 提升到 1/2（或 .5）次幂。这与对 25 开平方根是相同的。

## 转换函数

上述所有函数都涉及操纵字符、日期/时间或数值数据类型的特定方式。我们现在要讨论的是将数据从一种数据类型转换为另一种数据类型，或者将 NULL 值转换为有意义的值的需求。本章的其余部分将介绍两种可用于这些情况的特殊函数。

CAST 函数将数据从一种数据类型转换为另一种数据类型。该函数的一般格式为：

```sql
CAST(Expression AS DataType)
```

这个函数的格式与之前见过的其他函数略有不同，因为它使用关键字 AS 来分隔两个参数，而不是使用逗号。查看该函数的用法，结果表明在大多数情况下 CAST 函数并非必要。让我们考虑一下这种情况：我们想要执行这条语句，其中 Quantity 列被定义为字符数据类型：

```sql
SELECT
2 * Quantity
FROM table
```

你的第一印象可能是该语句会失败，因为 Quantity 未定义为数值列。然而，大多数 SQL 数据库都足够智能，能够自动将 Quantity 列转换为数值，以便它可以乘以 2。

这里有一个 CAST 函数变得必要的例子。假设我们在一个字符数据类型的列中存储日期。我们想要将这些日期转换为真正的日期/时间列。此语句说明了 CAST 函数如何处理这种转换：

```sql
SELECT
'2017-04-11' AS 'Original Date',
CAST('2017-04-11' AS DATETIME) AS 'Converted Date'
```

输出为：

| Original Date | Converted Date |
| :--- | :--- |
| 2017-04-11 | 2017-04-11 00:00:00 |

Original Date 列看起来像日期，但它实际上只是字符数据。相比之下，Converted Date 列是一个真正的日期/时间列，如现在显示的时间值所示。

第二个有用的转换函数是将 NULL 值转换为有意义的值。在 Microsoft SQL Server 中，该函数称为 ISNULL。如第 1 章“关系数据库和 SQL”中所提到的，NULL 值是指缺少数据的情况。NULL 值不等于空格或零。假设我们有这样一个产品表：

| ProductID | Description | Weight |
| :--- | :--- | :--- |
| 1 | Printer A | NULL |
| 2 | Printer B | 0 |
| 3 | Monitor C | 2 |
| 4 | Laptop D | 4 |

请注意，Printer A 在 Weight 列中的值为 NULL。这表明该打印机的重量尚未提供。假设我们想要生成所有产品的列表。当发出此 SELECT 时：

```sql
SELECT
Description,
Weight
FROM Products
```

它将显示：

| Description | Weight |
|---|---|
| Printer A | NULL |
| Printer B | 0 |
| Monitor C | 2 |
| Laptop D | 4 |

这种显示并不准确。然而，用户可能更希望看到诸如“Unknown”之类的文本，而不是缺失值的 NULL。以下是解决方案：

```sql
SELECT
Description,
ISNULL(CAST(Weight AS VARCHAR), 'Unknown') AS Weight
FROM Products
```

显示以下数据：

| Description | Weight |
|---|---|
| Printer A | Unknown |
| Printer B | 0 |
| Monitor C | 2 |
| Laptop D | 4 |

请注意，该解决方案需要同时使用 ISNULL 和 CAST 函数。ISNULL 函数在处理遇到 NULL 值时将重量显示为“Unknown”。假设 Weight 列定义为整数，则需要 CAST 函数将重量转换为 VARCHAR 数据类型，以便整数和字符值可以在同一列中显示。

### 数据库差异：MySQL 和 Oracle

ISNULL 函数在 MySQL 中称为 IFNULL。此外，在此示例中，MySQL 不需要使用 CAST 函数。上述语句在 MySQL 中的等价语句为：

```sql
SELECT
Description,
IFNULL(Weight, 'Unknown') AS Weight
FROM Products;
```

ISNULL 函数在 Oracle 中称为 NVL (Null Value)。等价的 Oracle 语句为：

```sql
SELECT
Description,
NVL(CAST(Weight AS CHAR), 'Unknown') AS Weight
FROM Products;
```

此外，与 Microsoft SQL Server 和 MySQL 不同，Oracle 在遇到 NULL 值时显示破折号，而不是单词 NULL。

## 展望

本章描述了大量不同种类的函数。函数基本上是将一组值转换为另一个值的预定义规则。正如电子表格提供用于操纵数据的内置函数一样，SQL 也提供了类似的功能。除了涵盖基本的字符、日期/时间、数值和转换函数外，我们还解释了如何由两个或更多这些函数创建复合函数。

由于可用的函数非常多且可能性各异，不可能讨论每个可用函数的每一个细节。需要记住的是，当需要使用函数时，可以轻松地在数据库的帮助系统或参考指南中查找函数。在线参考资料将提供有关每个函数如何工作以及正确语法的详细信息。

在下一章中，我们将暂停讨论*列列表*问题，转而讨论一些稍微有趣的话题：如何对数据进行排序。排序可以服务于许多有用的目的，并满足用户查看某种有序数据的 basic 需求。通过排序，我们将开始思考信息呈现的整体方式，而不仅仅是单个数据项的零散部分。

*此页有意留白*

## 5 数据排序

### 引入的关键字

- ORDER BY · ASC · DESC

以排序顺序呈现数据的能力通常对于当前任务至关重要。例如，如果分析师看到一个大客户列表，且顺序是随机的，他们可能很难找到某个特定客户。然而，如果同样的列表按字母顺序排序，则可以快速找到所需的客户。

对数据进行排序的理念适用于许多情况，即使数据本身不是字母性质的。例如，订单可以按订单日期排序，从而可以快速找到在特定日期和时间内下的订单。或者，订单可以按订单金额排序，从而可以按从小到大的顺序查看订单。无论排序采取何种特定形式，它都为向最终用户呈现的数据组织方式增加了有用的维度。

### 升序排序

到目前为止，数据并未按特定顺序返回。当发出 SELECT 时，你永远不知道哪一行会先出现。如果查询是从软件程序内部执行的，且此时没有人看到数据，那么这确实无关紧要。但如果数据将立即显示给用户，则行的顺序往往很重要。可以通过使用 ORDER BY 子句轻松地将排序添加到 SELECT 语句中。

带有 ORDER BY 子句的 SELECT 语句的一般格式如下：

```sql
SELECT columnlist
FROM tablelist
ORDER BY columnlist
```

ORDER BY 子句始终放在 FROM 子句之后，而 FROM 子句始终位于 SELECT 关键字之后。SELECT 和 ORDER BY 关键字后的斜体*列列表*表示可以列出任意数量的列。*列列表*中的列可以是单独的列，也可以是更复杂的表达式。此外，SELECT 和 ORDER BY 关键字后指定的列可以是完全不同的列。斜体的*表列表*表示

