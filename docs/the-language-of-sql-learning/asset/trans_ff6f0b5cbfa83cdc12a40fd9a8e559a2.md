
## 复合函数

函数的一个重要特性是，无论是字符函数、数学函数还是日期/时间函数，都可以将两个或多个函数组合起来创建复合函数。包含两个函数的复合函数可以说是一个函数的函数。让我们回到乔治·华盛顿的查询来说明。我们仍使用以下数据：

| 总统 |
| --- |
| 乔治·华盛顿 |

请记住，President 列长 20 个字符。换句话说，值“乔治·华盛顿”右侧有三个空格。除了说明复合函数外，下一个示例还将介绍上一节提到的 RTRIM 函数。语句：

```sql
SELECT
RIGHT(RTRIM(President),10) AS 'Last Name'
FROM table1
```

返回以下数据：

| 姓氏 |
| --- |
| 华盛顿 |

为什么现在能生成正确的值？让我们看看这个复合函数是如何工作的。这里涉及两个函数：RIGHT 和 RTRIM。计算复合函数时，总是从最内层开始，逐步向外计算。在这个示例中，最内层的函数是：

```sql
RTRIM(President)
```

该函数获取 President 列中的值，并删除右侧的所有空格。完成此操作后，RIGHT 函数会应用于结果，以返回所需的值。因为 `RTRIM(President)` 等于“乔治·华盛顿”，所以我们可以说：

```sql
SELECT
RIGHT(RTRIM(President),10)
```

等同于：

```sql
SELECT
RIGHT('George Washington',10)
```

换句话说，我们可以先对输入数据应用 RTRIM 函数，然后向表达式添加 RIGHT 函数，从而生成最终结果。

## 日期/时间函数

日期/时间函数允许对日期和时间值进行操作。这些函数的名称因所使用的数据库而异。在 Microsoft SQL Server 中，我们将介绍的函数称为 GETDATE、DATEPART 和 DATEDIFF。

最简单的日期/时间函数是返回当前日期和时间的函数。在 Microsoft SQL Server 中，该函数名为 GETDATE。此函数没有参数。它只是返回当前日期和时间。例如：

```sql
SELECT GETDATE()
```

返回一个包含当前日期和时间的表达式。由于 GETDATE 函数没有参数，因此括号中没有指定任何内容。请记住，日期/时间字段是一种特殊的数据类型，它在一个字段中同时包含日期和时间。此类值的一个示例是：

```
2017-05-15 08:48:30
```

该值指的是 2017 年 5 月 15 日上午 8 点 48 分 30 秒。

### 数据库差异：MySQL 和 Oracle

在 MySQL 中，GETDATE 的等效函数是 NOW。上述语句将写为：

```sql
SELECT NOW()
```

Oracle 中 GETDATE 的等效函数是 CURRENT_DATE。语句写为：

```sql
SELECT CURRENT_DATE
```

下一个日期/时间函数使我们能够分析任何指定的日期，并返回值来表示该日期的日或周等元素。同样，此函数的名称因数据库而异。在 Microsoft SQL Server 中，此函数称为 DATEPART。通用格式为：

```
DATEPART(DatePart, DateValue)
```

*DateValue* 参数是任意日期。*DatePart* 参数可以有许多不同的值，包括 year、quarter、month、dayofyear、day、week、weekday、hour、minute 和 second。

下图显示了 DATEPART 函数如何使用不同的 *DatePart* 参数值来评估日期 '5/6/2017'：

| DATEPART 函数表达式 | 结果值 |
|---|---|
| DATEPART(month, '5/6/2017') | 5 |
| DATEPART(day, '5/6/2017') | 6 |
| DATEPART(week, '5/6/2017') | 18 |
| DATEPART(weekday, '5/6/2017') | 7 |

查看上一张表中的**值**，可以看到 5/6/2017 的月份是 5（五月）。日期是 6（星期一）。周是 18，因为 5/6/2017 位于该年的第 18 周。星期几是 7，因为 5/6/2017 是星期六，星期六是一周中的第七天。

### 数据库差异：MySQL 和 Oracle

在 MySQL 中，DATEPART 函数的等效函数名为 DATE_FORMAT，并且它对 DateValue 参数使用不同的值。例如，要选择日期 ‘5/6/2017’ 的日，可以在 MySQL 中执行以下 SELECT：

```sql
SELECT DATE_FORMAT('2017-05-06', '%d');
```

Oracle 没有与 DATEPART 相当的函数。

我们将介绍的最后一种日期/时间函数是 DATEDIFF，它使你能够确定诸如任意两个日期之间的天数等数量。通用格式为：

```
DATEDIFF(DatePart, StartDate, EndDate)
```

此函数的 DatePart 参数的有效值包括 year、quarter、month、dayofyear、day、hour、minute 和 second。下面这张表显示了 DATEDIFF 函数如何使用不同的 DatePart 参数值来评估日期 7/8/2017 和 8/14/2017 之间的差异：

| DATEDIFF 函数表达式 | 结果值 |
| --- | --- |
| DATEDIFF(day, '7/8/2017', '8/14/2017') | 37 |
| DATEDIFF(week, '7/8/2017', '8/14/2017') | 6 |
| DATEDIFF(month, '7/8/2017', '8/14/2017') | 1 |
| DATEDIFF(year, '7/8/2017', '8/14/2017') | 0 |

上图表明，这两个日期之间有 37 天，或 6 周，或 1 个月，或 0 年。

### 数据库差异：MySQL 和 Oracle

在 MySQL 中，DATEDIFF 函数只允许你计算两个日期之间的天数，并且必须首先列出结束日期才能返回正值。通用格式为：

```
DATEDIFF(EndDate, StartDate)
```

Oracle 没有与 DATEDIFF 相当的函数。

## 数值函数

数值函数允许对数值进行操作。数值函数有时称为*数学函数*。我们将介绍的函数是 ROUND、RAND、PI 和 POWER。

ROUND 函数允许你对任意数值进行舍入。通用格式为：

```
ROUND(NumericValue, DecimalPlaces)
```

*NumericValue* 参数可以是任意正数或负数，可以带或不带小数位，例如 712.863 或 –42。*DecimalPlaces* 参数比较棘手。它可以包含正整数、负整数或零。如果 *DecimalPlaces* 是正整数，则表示舍入到该数量的小数位。如果 *DecimalPlaces* 是负整数，则表示舍入到小数点左侧该数量的位置。下图显示了数字 712.863 如何使用不同的 *DecimalPlaces* 参数值进行舍入。

| ROUND 函数表达式 | 结果值 |
|---|---|
| ROUND(712.863, 3) | 712.863 |
| ROUND(712.863, 2) | 712.860 |
| ROUND(712.863, 1) | 712.900 |
| ROUND(712.863, 0) | 713.000 |
| ROUND(712.863, -1) | 710.000 |
| ROUND(712.863, -2) | 700.000 |

PI 函数只是返回数学数字 pi 的值。正如你可能从高中几何中记得的那样，数字 pi 是一个无理数，近似值为 3.14。此函数很少使用，但很好地说明了数值函数不需要任何参数这一点。例如，语句：

```sql
SELECT PI()
```

返回值 3.14159265358979。再进一步说，假设我们想要将 pi 的值舍入到两位小数。这可以通过使用 PI 和 ROUND 函数创建复合函数来完成。PI 函数用于获取初始值，然后添加 ROUND 函数将其舍入到两位小数。以下语句返回值为 3.14：

```sql
SELECT ROUND(PI(),2)
```

### 数据库差异：Oracle

与 Microsoft SQL Server 和 MySQL 不同，Oracle 没有 PI 函数。

我们将介绍的最后一种数值函数是 POWER，它比 PI 使用得更为常见。POWER 函数用于指定包含指数的数值。该函数的通用形式为：

```
POWER(NumericValue, Exponent)
```

