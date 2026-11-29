
空值或缺失值始终位于升序排序列表的开头，以及降序排序结果的末尾。如果使用 SQL Pass-Through 功能，排序过程中对空值或缺失值的处理会根据 RDBMS 的不同而变化。空值可能位于排序结果的开头或末尾。

**提示：** 许多人很难记住 NULL 值在排序序列中出现的位置。将 NULL 值想象为负无穷可能有所帮助。虽然这并不完全准确，但在 SAS 的大多数领域中都适用。

## GROUP BY 子句

```text
SELECT
INTO
FROM
ON
WHERE
GROUP BY
HAVING
ORDER BY
USING;
```

```text
通用形式：

GROUP BY    列 | 表达式 | 别名
            <,...>
```

GROUP BY 子句允许计算在 SELECT 语句中检索的数据类别或数据组的汇总统计量。汇总统计量会为一整列数据生成单个值。汇总统计量的示例包括 SUM、AVG、MIN 和 MAX。

在 SELECT 语句中添加 GROUP BY 子句，其结果类似于带有 BY 语句的 SAS MEANS 和 UNIVARIATE 过程，或 PROC SUMMARY 和 PROC TABULATE 中的类变量。GROUP BY 子句会导致 SELECT 语句的结果按子句中列出的变量或变量的每个不同出现值进行汇总或汇总。

仅当 SELECT 或 HAVING 子句中包含一个或多个汇总函数时，GROUP BY 子句才会被添加到 SELECT 语句中。下一个示例展示了一个 GROUP BY 子句的例子。在这里，显示了每个日期的订单数量以及订单数量的平均值。

**SAS/ACCESS SQL Pass-Through 功能用户注意：** 某些 DBMS 要求，SELECT 子句中列出的未与汇总函数关联的每一列都必须包含在 GROUP BY 子句中。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT    ord_date "Date",
          count(procode) "Count",
          mean(quantity) "Avg Quantity" format=6.1
   FROM   bluesky.orders
   WHERE  ord_date > '01JAN2004'd
   GROUP BY ord_date;
```

| 日期 | 计数 | 平均数量 |
|---|---:|---:|
| 01FEB04 | 2 | 57.5 |
| 07MAR04 | 1 | 45.0 |
| 10MAR04 | 4 | 175.0 |
| 08APR04 | 1 | 20.0 |
| 10APR04 | 1 | 55.0 |
| 12APR04 | 4 | 538.8 |
| 05MAY04 | 1 | 600.0 |
| 11MAY04 | 1 | 25.0 |
| 12MAY04 | 1 | 260.0 |
| 07JUN04 | 1 | 324.0 |
| 12JUN04 | 3 | 1683.3 |
| 20JUL04 | 1 | 335.0 |
| 23JUL04 | 4 | 625.0 |

如果你在 SELECT 或 HAVING 子句中未指定至少一个汇总函数，PROC SQL 将把 GROUP BY 子句解释为 ORDER BY 子句。一条通知此转换的消息将被写入 SAS 日志。下一个示例展示了一个这样的 SELECT 子句以及相应的 SAS 日志消息。

```sas
LIBNAME   bluesky "C:\mydata\bluesky bookstore\";

SELECT    ord_date, clientno, procode, quantity
   FROM   bluesky.orders
   GROUP BY ord_date, clientno;
```

## SAS 日志：

```text
警告：由于相关表表达式中的 SELECT 子句或可选的 HAVING
子句均未引用汇总函数，GROUP BY 子句已被转换
为 ORDER BY 子句。
```

在 SELECT 子句中定义的单一函数表达式可以在 GROUP BY 子句中使用，但如果目标是根据函数的结果进行汇总，则必须通过别名引用它们。如果 GROUP BY 子句中包含的是单一函数或其操作的列，而不是别名，则报表并不总是生成预期的结果。

**提示：** GROUP BY 子句可以包含 SELECT 子句中单一函数表达式的别名。另一方面，汇总函数不能包含在 GROUP BY 子句中。

以下示例显示了 Bluesky Publishing Company 的 *orders* 表的一部分。在 *orders* 表中，2004 年 1 月 1 日至 2004 年 5 月 31 日期间有四个不同月份的相关订单。

| ord_date | clientNo | prodCode | quantity |
|---|---|---|---|
| 01FEB04 | 8003 | 600125 | 12 |
| 01FEB04 | 4008 | 600780 | 103 |
| 07MAR04 | 3007 | 100406 | 45 |
| 10MAR04 | 7008 | 100345 | 180 |
| 10MAR04 | 8003 | 400100 | 350 |
| 10MAR04 | 8003 | 500500 | 70 |
| 10MAR04 | 4008 | 600125 | 100 |
| 08APR04 | 4008 | 200507 | 20 |
| 10APR04 | 6090 | 300456 | 55 |
| 12APR04 | 2010 | 200145 | 700 |
| 12APR04 | 2010 | 400128 | 1230 |
| 12APR04 | 5005 | 500238 | 200 |
| 12APR04 | 7008 | 600489 | 25 |
| 05MAY04 | 2010 | 600125 | 600 |
| 11MAY04 | 4008 | 400345 | 25 |
| 12MAY04 | 3007 | 100890 | 260 |

在下一个示例中，使用 SELECT 子句中的 month 函数从订单日期中提取月份，并为该表达式定义了别名 order_months。分配了一个在 PROC FORMAT 中创建的格式，为每个生成的数字月份值提供标签。order_months 别名包含在 GROUP BY 子句中，结果生成了订单表中每个月的总销售额和平均数量报表。

```sas
/* 创建格式以为报表中的每个月份分配名称*/

PROC FORMAT;
    value monthChar
    1='January'
    2='February'
    3='March'
    4='April'
    5='May'
    ;
```

```sas
/* 运行查询*/
TITLE1   'Average Monthly quantity sold and total sales';
TITLE2   'Between Jan 1, 2004 and May 31, 2004';
```

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT  month(ord_date) as month "Month" format monthChar.,
        sum(totsale) format= comma10.2 "Total Sale" as total,
        mean(quantity) format= comma10.2 "Avg Quantity" as avgqty
FROM    bluesky.orders
WHERE   ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY month;
```

平均每月销量和总销售额  
2004 年 1 月 1 日至 2004 年 5 月 31 日

| 月份 | 总销售额 | 平均数量 |
|---|---:|---:|
| February | 969.20 | 57.50 |
| March | 30,582.50 | 149.00 |
| April | 88,070.00 | 371.67 |
| May | 28,670.00 | 295.00 |

**提示：** 上一个示例显示了一个通过 SAS 重合并操作生成的报表。如果检查 SAS 日志，你会发现一条注明发生了重合并的注释。

> 注意：该查询需要将汇总统计量重新合并回原始数据。

当需要两次遍历表或视图时，系统会自动执行重合并操作。按指定分组或整个表或视图计算的汇总函数值在第一次遍历中计算并存储。然后，在第二次遍历中，这些值被合并回原始表或视图。有关重合并的更多信息将在本章后面介绍。

以下示例显示在 GROUP BY 子句中包含单一函数。虽然该函数书写正确，且 SELECT 子句中也包含了相同的函数，但结果并非预期。每个月份的平均数量和总销售额值在该表中对应订单月份的每一行中重复出现。如果你将此报表与前面显示的 Bluesky Publishing Company 部分订单表中的原始数据进行比较，你会发现每个月的平均数量和总销售额值是正确的。

```sas
TITLE1 'Average Monthly quantity sold and total sales';
TITLE2 'Between Jan 1, 2004 and May 31, 2004';

LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT month(ord_date) as month "Month" format monthChar.,
       sum(totsale) format= comma10.2 "Total Sale" as total,
       mean(quantity) format= comma10.2 "Avg Quantity" as avgqty
FROM bluesky.orders
WHERE ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY month(ord_date);
```

平均每月销量和总销售额  
2004 年 1 月 1 日至 2004 年 5 月 31 日

| 月份 | 总销售额 | 平均数量 |
|---|---:|---:|
| February | 969.20 | 57.50 |
| February | 969.20 | 57.50 |
| March | 30,582.50 | 149.00 |
| March | 30,582.50 | 149.00 |
| March | 30,582.50 | 149.00 |
| March | 30,582.50 | 149.00 |
| March | 30,582.50 | 149.00 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| April | 88,070.00 | 371.67 |
| May | 28,670.00 | 295.00 |
| May | 28,670.00 | 295.00 |
| May | 28,670.00 | 295.00 |

**提示：** 为每个数字月份值分配标签的格式 *monthChar* 是在第 62 页示例的 PROC FORMAT 语句中创建的。然而，使用 PROC FORMAT 定义的格式不能指定在 GROUP BY 子句中，GROUP BY 子句也不识别格式化后的值。

一种选择是创建一个小型查找表，将每个数字月份值与标签关联，并将此表连接到订单表。连接将在第 5 章“处理两个或更多表”中讨论。

下一个示例显示了订单日期 (ord_date) 列包含在 GROUP BY 子句中。在这种情况下，报表为表中每个不同的订单日期生成一行。SELECT 子句中的月份函数仅起到修改报表中订单日期显示的作用。由于分组不明显，该报表很难甚至无法解释。
