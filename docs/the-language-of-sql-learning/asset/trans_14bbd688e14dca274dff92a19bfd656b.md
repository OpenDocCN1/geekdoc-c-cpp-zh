

## 聚合函数

第 4 章“使用函数”中讨论的函数都是标量函数。这些函数都是针对单个数值进行操作的。相比之下，聚合函数旨在用于数据组。最常用的聚合函数包括 COUNT、SUM、AVG、MIN 和 MAX。这些函数提供数据组的计数、总和、平均值以及最小值和最大值。

我们所有的聚合函数示例都将取自以下两个关于学生费用和成绩的数据表。费用（Fees）表包含：

| FeeID | Student | FeeType | Fee |
| --- | --- | --- | --- |
| 1 | Jose | Gym | 30 |
| 2 | Jose | Lunch | 10 |
| 3 | Jose | Trip | 8 |
| 4 | Rama | Gym | 30 |
| 5 | Julie | Lunch | 10 |

这是成绩（Grades）表：

| GradeID | Student | GradeType | Grade | YearInSchool |
| --- | --- | --- | --- | --- |
| 1 | Isabella | Quiz | 92 | 7 |
| 2 | Isabella | Quiz | 95 | 7 |
| 3 | Isabella | Homework | 84 | 7 |
| 4 | Hailey | Quiz | 62 | 8 |
| 5 | Hailey | Quiz | 81 | 8 |
| 6 | Hailey | Homework | NULL | 8 |
| 7 | Peter | Quiz | 58 | 7 |
| 8 | Peter | Quiz | 74 | 7 |
| 9 | Peter | Homework | 88 | 7 |

从 SUM 函数开始，假设我们想查看所有学生支付的就体育馆费用总额。可以使用以下语句实现：

```sql
SELECT
SUM(Fee) AS 'Total Gym Fees'
FROM Fees
WHERE FeeType = 'Gym'
```

 resulting 数据如下：

| Total Gym Fees |
| --- |
| 60 |

正如你所见，SUM 函数根据 WHERE 子句中指定的选择逻辑，对 Fee 列的总值进行求和。由于列列表中的唯一表达式是聚合函数，该查询仅返回包含聚合金额的一列和一列数据行。

AVG、MIN 和 MAX 函数与 SUM 函数非常相似。下面是 AVG 函数的一个示例。在这种情况下，我们试图获取成绩表中所有测验的平均分数：

```sql
SELECT
AVG(Grade) AS 'Average Quiz Score'
FROM Grades
WHERE GradeType = 'Quiz'
```

结果如下：

| Average Quiz Score |
| --- |
| 77 |

可以在单个语句中使用多个聚合函数。下面是一个 SELECT 语句示例，展示了如何在同一语句中利用 AVG、MIN 和 MAX：

```sql
SELECT
AVG(Grade) AS 'Average Quiz Score',
MIN(Grade) AS 'Minimum Quiz Score',
MAX(Grade) AS 'Maximum Quiz Score'
FROM Grades
WHERE GradeType = 'Quiz'
```

结果如下：

| Average Quiz Score | Minimum Quiz Score | Maximum Quiz Score |
| --- | --- | --- |
| 77 | 58 | 95 |

### COUNT 函数

COUNT 函数比之前讨论的聚合函数稍微复杂一些，因为它可以以三种不同的方式使用。首先，COUNT 函数可用于返回所选行的计数，而不管任何特定列中的值如何。例如，以下语句返回具有作业成绩的所有行的计数：

```sql
SELECT
COUNT(*) AS 'Count of Homework Rows'
FROM Grades
WHERE GradeType = 'Homework'
```

结果如下：

| Count of Homework Rows |
| --- |
| 3 |

括号内的星号表示“所有列”。在幕后，SQL 实际上检索所选行所有列中的数据，然后返回行数计数。

在 COUNT 函数的第二种格式中，括号内指定了特定列。示例如下：

```sql
SELECT
COUNT(Grade) AS 'Count of Homework Scores'
FROM Grades
WHERE GradeType = 'Homework'
```

结果如下：

| Count of Homework Scores |
| --- |
| 2 |

请注意前面两个 SELECT 语句之间的细微差别。在第一个语句中，我们只是统计 GradeType 等于 Homework 的行。其中有三行。在第二个语句中，我们统计 GradeType 列值为 Homework 时 Grade 列的出现次数。在这种情况下，三行中有一行的 Grade 列值为 NULL，而 SQL 足够智能，不会计算这种行。如前所述，NULL 表示数据不存在。

COUNT 函数的第三种变体允许我们除了列名外还使用 DISTINCT 关键字。示例如下：

```sql
SELECT
COUNT(DISTINCT FeeType) AS 'Number of Fee Types'
FROM Fees
```

请注意，DISTINCT 关键字放在括号内部。DISTINCT 关键字表示我们只希望包含 FeeType 的不同值。外部的 COUNT 函数计算这些值的数量。此语句的结果是：

| Number of Fee Types |
| --- |
| 3 |

这意味着 FeeType 列中发现了三个不同的值。

## 数据分组

前面提到的聚合函数示例很有趣，但价值有限。在引入数据分组的概念后，聚合函数的真正威力将显而易见。

GROUP BY 关键字用于将 SELECT 语句返回的数据分成任意数量的组。例如，在查看成绩表时，我们可能希望根据成绩类型分析测试分数。换句话说，我们希望将数据分为两个独立的组：测验和作业。GradeType 列的值可用于确定每行属于哪个组。一旦数据被分成组，就可以使用聚合函数，从而计算并比较每个组的摘要统计信息。

让我们通过一个介绍 GROUP BY 关键字的示例继续：

```sql
SELECT
GradeType AS 'Grade Type',
AVG(Grade) AS 'Average Grade'
FROM Grades
GROUP BY GradeType
ORDER BY GradeType
```

此语句的结果是：

| Grade Type | Average Grade |
| --- | --- |
| Homework | 86 |
| Quiz | 77 |

在这个示例中，GROUP BY 关键字指定基于 GradeType 列的值创建组。SELECT *列列表* 中的两列是 GradeType 和一个使用 AVG 函数计算的字段。GradeType 列被包含在*列列表*中，因为当创建组时，通常是一个好主意包含作为分组基础的列。“Average Grade”计算字段根据每组中的行聚合值。

请注意，作业的平均分数被计算为 86。与之前一样，尽管有一行 Homework GradeType 的值为 NULL，但 SQL 足够智能，在计算平均值时会忽略包含 NULL 值的行。如果我们希望 NULL 值被计为 0，那么可以使用 ISNULL 函数将 NULL 转换为 0，如下所示：

```sql
AVG(ISNULL(Grade, 0)) AS 'Average Grade'
```

需要注意的是，当使用 GROUP BY 关键字时，*列列表* 中的所有列必须要么列在 GROUP BY 子句中，要么被用于聚合函数。其他任何做法都没有意义。例如，以下 SELECT 语句将产生语法错误：

```sql
SELECT
GradeType AS 'Grade Type',
AVG(Grade) AS 'Average Grade',
Student AS 'Student'
FROM Grades
GROUP BY GradeType
ORDER BY GradeType
```

此语句的问题在于，Student 列既不在 GROUP BY 中，也没有以任何方式被聚合。由于所有内容都以汇总组的形式呈现，SQL 不知道该如何处理上述语句中的 Student 列。因此，此语句无法执行。

> **数据库差异：MySQL**
>
> 与 Microsoft SQL Server 和 Oracle 不同，上述语句在 MySQL 中不会产生错误。然而，它会生成错误的结果。

## 多列和排序

组的概念可以扩展，使组基于多于一列。让我们回到最后一个 SELECT 语句，并将 Student 列添加到 GROUP BY 子句和列列表中。现在它看起来像：

```sql
SELECT
GradeType AS 'Grade Type',
Student AS 'Student',
AVG(Grade) AS 'Average Grade'
FROM Grades
GROUP BY GradeType, Student
ORDER BY GradeType, Student
```

 resulting 数据如下：

| Grade Type | Student | Average Grade |
| --- | --- | --- |
| Homework | Hailey | NULL |
| Homework | Isabella | 84 |
| Homework | Peter | 88 |
| Quiz | Hailey | 71.5 |
| Quiz | Isabella | 93.5 |
| Quiz | Peter | 66 |

我们现在看到的不仅是成绩类型的分解，还有学生的分解。平均分数是根据每组计算的。请注意，Hailey 的 Homework 行显示 NULL 值，因为她只有一个作业行，且该行的成绩值为 NULL。

