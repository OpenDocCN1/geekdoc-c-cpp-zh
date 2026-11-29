
检索表的内容，而是检索由内部查询产生的所有行。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT     *
FROM       (SELECT `bluesky`.||.||.||.||.||.||.||.
FROM         dictionary_members
WHERE        memname like "ORDERS" and memtype = "DATA"
and          libname = 'BLUESKY' );
```

![](img/7f8c1489153dfbbd285318e55a852e80_244_0.png)

**提示：** 子查询从数据字典的*成员*（members）表中选择表名。第 7 章“构建交互式应用程序”将详细介绍数据字典，附录 B“字典表说明”中包含更多信息。

## 返回单个值的子查询

```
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

*一般形式：*

- **WHERE**
  - <table/alias>.<column/expression> =
  - (SUBQUERY EXPRESSION)
  - <LOGICAL OPERATOR condition...>
- **HAVING**
  - <table/alias>.<column/expression> =
  - (SUBQUERY EXPRESSION)
  - <LOGICAL OPERATOR condition...>

**提示：** 请注意，子查询中不允许使用 ORDER BY 和 INTO 子句。在子查询中包含 ORDER BY 子句会导致出现错误消息，查询处理将停止。但是，如果在子查询中包含 INTO 子句，则会生成以下警告消息，并且处理将继续：

```
WARNING: INTO clause that is not in the outermost query 
block will be ignored.
```

最简单的子查询形式涉及将一个表中每一行的值与另一个表进行比较。使用单独的 SELECT 语句从另一个表中检索单个特定值。这提供了最大的灵活性和程序可重用性。无需将某个值硬编码到 SELECT 语句中，而是根据需要检索特定的值。

下一个示例展示了一个查询，它生成某巴黎客户所下所有发票的报告。它假设必须先检索出该巴黎客户的客户编号，然后才能生成报告。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT invoice,prodcode,ord_date
FROM   bluesky.orders

WHERE  clientno = (SELECT clientno
                   FROM   bluesky.address
                   WHERE  city= 'Paris');
```

|  | 产品 |  |  |  |
|---|---|---|---|---|
|  | 发票 | 代码 | 订单日期 |  |
|  | 040310-01 | 100345 | 10MAR04 |  |
|  | 030411-01 | 400128 | 11APR03 |  |
|  | 041223-04 | 500116 | 23JUL04 |  |
|  | 040412-03 | 600489 | 12APR04 |  |

WHERE 子句中括号内包含的子查询部分确定该巴黎客户的客户编号。当处理外部 SELECT 语句时，子查询将被替换为检索到的客户编号（clientno）值。此时，在内部，外部 SELECT 语句将如下所示。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT invoice,prodcode,ord_date
FROM   bluesky.orders
WHERE  clientno = 7008;
```

|  | 发票 | 产品代码 | 订单日期 |  |
|---|---|---|---|---|
|  | 040310-01 | 100345 | 10MAR04 |  |
|  | 030411-01 | 400128 | 11APR03 |  |
|  | 041223-04 | 500116 | 23JUL04 |  |
|  | 040412-03 | 600489 | 12APR04 |  |

**提示：** WHERE 子句条件中与 EQUAL 运算符配合使用的子查询必须返回单个值。在上面的示例中，子查询只能检索出一个巴黎客户。如果子查询返回多个值，则会将以下错误消息打印到 SAS 日志中，并且不会处理该查询：

```
ERROR: Subquery evaluated to more than one row.
```

尽管子查询 SELECT 语句返回的值可能是单个特定值，但它往往是诸如 MAX 或 AVG 之类的汇总函数的结果。请考虑如何生成一份报告，详细列出所有高于所收全部图书订单平均规模或平均金额的客户订单。可以编写一个查询，先获取公司的平均图书订单规模和销售额，再用这些结果生成客户订单报告。生成该报告所需的查询集合以及每个查询的结果如下一个示例所示。

**步骤 1：计算现有订单的平均数量和总销售额。**

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT   round(avg(quantity)) "Average Order",
         round (avg(totsale)) "Average Total Sale"
FROM     bluesky.orders;
```

| 平均订单 | 平均总销售额 |
|---|---|
| 538 | 18770 |

**步骤 2：** 将所有订单与平均值进行比较。

```
SELECT clientno "Client", invoice "Invoice",
ord_date "Order Date" format=date10.,
quantity "Quantity" format=comma5.,
totsale "Total Sale" format=dollar12.2
FROM bluesky.orders
WHERE quantity GE 538 OR totsale GE 18770;
```

| 客户订单（美元） |  |  |  |  |
|---|---|---|---|---|
| 位于美国境外的客户 |  |  |  |  |
| 客户 | 发票 | 订单日期 | 数量 | 总销售额 |
| 1001 | 030506-01 | 06MAY2003 | 500 | $32,875.00 |
| 1001 | 030506-01 | 06MAY2003 | 600 | $20,700.00 |
| 4008 | 031110-01 | 10NOV2003 | 1,400 | $76,972.00 |
| 2010 | 031020-01 | 20OCT2003 | 2,900 | $3,390.00 |
| 8003 | 030109-01 | 09JAN2003 | 800 | $14,400.00 |
| 1001 | 030906-01 | 06SEP2003 | 1,000 | $34,500.00 |
| 6090 | 030927-01 | 27SEP2003 | 500 | $27,490.00 |
| 2010 | 040412-01 | 12APR2004 | 700 | $39,375.00 |
| 2010 | 040412-01 | 12APR2004 | 1,230 | $41,820.00 |
| 2010 | 040505-01 | 05MAY2004 | 600 | $8,580.00 |
| 3007 | 041212-02 | 12JUN2004 | 5,000 | $225,000.00 |
| 3007 | 041223-01 | 23JUL2004 | 590 | $15,487.50 |
| 5005 | 041223-02 | 23JUL2004 | 1,500 | $82,500.00 |

然而，图书订单会随时间变化，因此平均订单规模和平均总销售额也会变化。将上述两项任务合并到单个语句中的查询，可以方便地针对任何时间段生成报告。下一个示例包含一个 SELECT 语句，其中含有两个子查询，它们生成与上面示例中相同的报告。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE 'Order details for above-average sales and quantity';
SELECT client "Client", invoice "Invoice",
order_date "Order Date" format=date10.,
quantity "Quantity" format=comma5.,
totsale "Total Sale" format=dollar12.2
FROM bluesky.orders
WHERE quantity GE (SELECT round(avg(quantity))
FROM bluesky.orders)

OR totsale GE (SELECT round(avg(totsale))
FROM bluesky.orders);
```

| 高于平均销售额和数量的订单详情 |  |  |  |  |
|---|---|---|---|---|
| 1001 | 030506-01 | 06MAY2003 | 500 | $32,875.00 |
| 1001 | 030506-01 | 06MAY2003 | 600 | $20,700.00 |
| 4008 | 031110-01 | 10NOV2003 | 1,400 | $76,972.00 |
| 2010 | 031020-01 | 20OCT2003 | 2,900 | $3,390.00 |
| 8003 | 030109-01 | 09JAN2003 | 800 | $14,400.00 |
| 1001 | 030906-01 | 06SEP2003 | 1,000 | $34,500.00 |
| 6090 | 030927-01 | 27SEP2003 | 500 | $27,490.00 |
| 2010 | 040412-01 | 12APR2004 | 700 | $39,375.00 |
| 2010 | 040412-01 | 12APR2004 | 1,230 | $41,820.00 |
| 2010 | 040505-01 | 05MAY2004 | 600 | $8,580.00 |
| 3007 | 041212-02 | 12JUN2004 | 5,000 | $225,000.00 |
| 3007 | 041223-01 | 23JUL2004 | 590 | $15,487.50 |
| 5005 | 041223-02 | 23JUL2004 | 1,500 | $82,500.00 |

子查询绕过了对 SELECT 语句中包含汇总函数的许多限制。如果您还记得，汇总函数不能用作 WHERE 子句条件的一部分。然而，如上例所示，WHERE 子句中的两个子查询都包含汇总函数。先处理子查询，分别得到 505 和 21560 这两个单个值，随后再将 `orders` 表的数量值与它们进行比较。

**提示：** 诸如这里的 ROUND 函数之类的汇总函数只能包含在 SELECT 语句的 HAVING 和 SELECT 子句中，无论它属于外部查询还是内部子查询。在此示例中，先对子查询求值，返回一个单个值以代入 WHERE 子句条件中。当处理 WHERE 子句时，看到的是返回的值，而不是汇总函数。

尽管可以使用联接来实现这一结果，但带子查询的 SELECT 语句提供了更简单的解决方案。下一个示例给出了一个可能的查询，它会产生与上面的子查询相同的结果。请注意，该联接是通过关联发票和产品代码两列来实现的。这是必要的，因为只有这两列的组合才能唯一标识表中的每一行。该查询还包含一个 HAVING 子句，它允许在外部查询中包含汇总函数。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT   order1.clientno, order1.invoice,
         order1.ord_date,
         order1.quantity,order1.totsale format=dollar10.2
FROM     bluesky.orders order1,
         bluesky.orders order2
WHERE    order1.invoice = order2.invoice
and      order1.prodcode = order2.prodcode
HAVING   order1.quantity >= round(avg(order2.quantity))
OR       order1.quantity >= round(avg(order2.totsale));
```

