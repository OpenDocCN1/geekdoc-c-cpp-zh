

| 算术运算符 | 含义 |
|---|---|
| + | 加法 |
| - | 减法 |
| * | 乘法 |
| / | 除法 |

一个在 Microsoft SQL Server 或 MySQL 中不可用但常用的算术运算符是幂运算。为了在 SQL 中使用指数，必须使用 POWER 函数。这将在下一章中演示。

> **数据库差异：Oracle**
>
> 与 SQL Server 和 MySQL 不同，Oracle 提供用于幂运算的算术运算符。这由两个星号 (**) 表示。

## 连接字段

连接（Concatenation）是一个高级的计算机术语，意思是合并或连接字符数据。就像可以对数值数据执行算术运算一样，字符数据也可以被合并或连接。连接的语法因你正在使用的数据库而异。以下是来自 Microsoft SQL Server 的一个示例：

```sql
SELECT
SalesID,
FirstName,
LastName,
FirstName + ' ' + LastName
FROM Sales
```

检索到的数据是：

| SalesID | FirstName | LastName | (无列名) |
|---|---|---|---|
| 1 | Andrew | Li | Andrew Li |
| 2 | Carol | White | Carol White |
| 3 | James | Carpenter | James Carpenter |

再次说明，前三列并不新鲜。第四列源自 SQL 语句中的此表达式：

```sql
FirstName + ' ' + LastName
```

加号表示连接。因为操作涉及字符而不是数值数据，SQL 足够智能，知道加号意味着连接而不是加法。在这种情况下，连接由三个术语组成：FirstName 列、一个字面空格 (' ')，以及 LastName 列。字面空格是必要的，这样 William Smith 就不会显示为 WilliamSmith。

> **数据库差异：MySQL 和 Oracle**
>
> MySQL 不使用符号（如加号 (+)）来表示连接。相反，它要求你使用名为 CONCAT 的函数。我们将在下一章介绍函数，但现在，让我们看看相同的语句在 MySQL 中是什么样的：
>
> ```sql
> SELECT
> SalesID,
> FirstName,
> LastName,
> CONCAT(FirstName, ' ', LastName)
> FROM Sales;
> ```
>
> 本质上，CONCAT 指定将括号内提到的三个术语组合为一个表达式。
>
> Oracle 使用两个垂直线 (||) 而不是加号 (+) 来表示连接。Oracle 中的等效语句是：
>
> ```sql
> SELECT
> SalesID,
> FirstName,
> LastName,
> FirstName || ' ' || LastName
> FROM Sales;
> ```

## 列别名

在本章前面的所有示例中，计算字段都带有不具描述性（未标记）的标题。Microsoft SQL Server 在遇到计算字段时显示“（无列名）”。现在我们要讨论如何为这些类型的列指定描述性标题。简而言之，解决方案是利用列别名。术语 *alias* 意味着替代名称。以下是如何为之前的 SELECT 语句指定列别名的示例：

```sql
SELECT
SalesID,
FirstName,
LastName,
FirstName + ' ' + LastName AS 'Name'
FROM Sales
```

关键字 AS 用于指示列别名，它紧跟在关键字之后。请注意，列别名被单引号包围。输出如下：

| SalesID | FirstName | LastName | Name |
| --- | --- | --- | --- |
| 1 | Andrew | Li | Andrew Li |
| 2 | Carol | White | Carol White |
| 3 | James | Carpenter | James Carpenter |

第四列现在有了标题。在这个示例中，我们将列别名放在单引号内。除非列别名包含嵌入的空格，否则这些引号并不是严格必要的。此外，关键字 AS 也不是必需的。然而，为了清楚表明这是一个列别名，我们将在本书中坚持使用 AS 关键字。如果没有单引号或 AS 关键字，之前的 SELECT 语句将如下所示，结果相同：

```sql
SELECT
SalesID,
FirstName,
LastName,
FirstName + ' ' + LastName Name
FROM Sales
```

除了为计算字段提供标题外，当表中的列具有晦涩难懂的名称且你希望更改该名称时，列别名也非常有用。例如，如果表中有一个名为 "Qty" 的列，你可以发出以下语句来将该列显示为 "Quantity Purchased"：

```sql
SELECT
Qty AS 'Quantity Purchased'
FROM table
```

> **数据库差异：Oracle**
>
> Oracle 使用双引号来界定列别名。之前的语句在 Oracle 中应编写如下：
>
> ```sql
> SELECT
> SalesID,
> FirstName,
> LastName,
> FirstName || ' ' || LastName AS "Name"
> FROM Sales;
> ```

## 表别名

除了为列提供替代名称外，还可以使用相同的 AS 关键字为表指定别名。使用表别名有三个一般原因。第一个原因与名称晦涩或复杂的表有关。例如，如果表名为 Sales123，你可以使用以下 SELECT 语句为表指定别名 Sales。

```sql
SELECT
LastName
FROM Sales123 AS Sales
```

与列别名一样，AS 关键字是可选的。然而，与列别名不同，表别名不放在引号内。使用表别名的第二个原因是允许你将该别名用作任何所选列的前缀。例如，上述语句也可以写成：

```sql
SELECT
Sales.LastName
FROM Sales123 Sales
```

单词 Sales 现在已添加为 LastName 列的前缀，使用点号将前缀与列名分隔开。在这种情况下，前缀的使用是严格可选且有些冗余的。因为此查询中只有一个表，所以不需要将表名作为列的前缀。然而，当从多个表中选择数据时，前缀通常很有帮助，有时甚至必需。当涉及多个表时，添加表名作为前缀可以帮助查看查询的人快速理解每个列来自哪个表。此外，当多个表中的列具有相同名称时，实际上需要使用表别名。列别名的这种用法将在第 11 章“内连接”中说明。

使用表别名的第三个原因与子查询中表的使用有关。这将在第 14 章“子查询”中讨论。

> **数据库差异：Oracle**
>
> 虽然 AS 关键字可用于列别名，但 Oracle 不允许使用 AS 关键字来表示表别名。上述 SELECT 在 Oracle 中应编写为：
>
> ```sql
> SELECT
> Sales.LastName
> FROM Sales123 Sales;
> ```

## 展望

在本章中，我们讨论了在 SELECT 语句中创建计算字段的三种一般方法。首先，可以使用字面值来选择特定的单词或值。其次，可以在单个表达式中对一个或多个列应用算术计算。第三，可以使用连接来合并列和字面值。我们还讨论了相关主题列别名，它在使用计算字段时经常被使用。最后，我们简要介绍了表别名，该主题将在后续章节中详细讨论。

在下一章中，我们将转向函数主题，函数提供了更复杂和有趣的方式来执行计算。如前所述，我们还没有到达可以将选择条件应用于 SQL 语句的阶段。我们仍在建立关于在 SELECT 中 *columnlist* 所能执行操作的基础。你对这种系统化方法的耐心将在第 6 章中回报你，那时我们将讨论选择逻辑的主题。

## 4 使用函数

### 引入的关键字

- LEFT
- RIGHT
- SUBSTRING
- LTRIM
- RTRIM
- UPPER
- LOWER
- GETDATE
- DATEPART
- DATEDIFF
- ROUND
- PI
- POWER
- ISNULL

任何熟悉 Microsoft Excel 的人都可能意识到，函数为典型的电子表格用户提供了大量的功能。如果没有使用函数的能力，电子表格中可用的大多数数据价值有限。SQL 世界也是如此。熟悉 SQL 函数将极大地增强你为查看由 SQL 生成的数据或报告的人生成动态结果的能力。

本章涵盖了四种不同类别中一些最常用的函数的广泛种类：字符函数、日期/时间函数、数值函数和转换函数。此外，我们还将讨论复合函数——一种将多个函数组合为单个表达式的方法。

## 什么是函数？

与前一章中介绍的计算类似，函数提供了另一种操纵数据的方式。正如所见，计算可以涉及多个字段，要么使用乘法等算术运算符，要么通过连接。同样，函数可以涉及来自多个值的数据，但函数的最终结果始终是一个单一的值。

什么是函数？函数只是一个将任意数量的输入值转换为一个输出值的规则。规则定义在函数内部，不能被改变。然而，函数的用户被允许为函数的输入指定任何期望的值。某些函数可能允许某些输入为可选。这意味着指定该特定输入不是必需的。函数也可以被设计为没有输入。然而，无论输入值的类型或数量如何，当调用函数时，函数始终精确返回一个输出值。

