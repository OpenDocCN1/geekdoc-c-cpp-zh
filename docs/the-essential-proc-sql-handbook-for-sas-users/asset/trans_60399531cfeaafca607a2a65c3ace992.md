
```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
* The names data set would contain only those clients whose first name begins with A;
```

```
DATA names;
SET bluesky.client;
IF cont_fst = 'A';
RUN;
* The following substring function would give the same results;
```

```
PROC SQL;
SELECT *
FROM bluesky.client
WHERE SUBSTR(cont_fst,1,1) = 'A';
```

**提示：** SAS 9 中引入了新的子字符串函数 SUBSTRN。它处理非正数和缺失的长度与位置值的方式不同于其前身 SUBSTR 函数。SUBSTR 函数仍然可用。有关版本 9 中引入的功能的更多信息，请参见第 8 章“版本 9 中的 PROC SQL 增强”。

## 逻辑（布尔）运算符

逻辑或布尔运算符可用于将一系列条件连接在一起。有两个主要运算符，AND 和 OR，并且每个运算符都可以与 NOT 运算符组合。运算符符号及其助记符等价形式如下表所示：

| 符号 | 助记符等价形式 |
| :--- | :--- |
| & | 与 |
| \|, \|\| | 或 |
| ! | 非 |
| ^ | 非 |
| ~ | 非 |

![](img/7f8c1489153dfbbd285318e55a852e80_87_0.png)

这些运算符会使表达式求值为 TRUE 或 FALSE。当使用 AND 运算符连接两个条件时，只有两个条件都为 TRUE，该观测或行才会包含在报告中。下一个示例展示了一个 WHERE 子句，用于限制从 orders 表中检索的行。只有同时满足涉及数量和订购日期的两个条件，才能在 SAS 输出中报告该行。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT prodcode 'Product Code',
       ord_date 'Date Ordered' format=date9.,
       quantity 'Quantity' format=comma8.0,
       totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity > 200 and ord_date = '10MAR2004'd;
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 400100 | 10MAR2004 | 350 | 15,312.50 |

然而，如果 WHERE 子句中包含两个由 OR 运算符连接的条件，则只需两个条件中的一个为真。在下一个示例中，订购数量必须大于 1000，或者订购日期必须为 2004 年 3 月 10 日。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT prodcode 'Product Code',
       ord_date 'Date Ordered' format=date9.,
       quantity 'Quantity' format=comma8.0,
       totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity > 1000 or ord_date = '10MAR2004'd;
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 200345 | 10NOV2003 | 1,400 | 76,972.00 |
| 300680 | 20OCT2003 | 2,900 | 3,390.00 |
| 100345 | 10MAR2004 | 180 | 11,700.00 |
| 400100 | 10MAR2004 | 350 | 15,312.50 |
| 500500 | 10MAR2004 | 70 | 1,645.00 |
| 600125 | 10MAR2004 | 100 | 1,250.00 |
| 400128 | 12APR2004 | 1,230 | 41,820.00 |
| 200678 | 12JUN2004 | 5,000 | 225,000.00 |
| 400102 | 23JUL2004 | 1,500 | 82,500.00 |

由 AND 运算符连接的条件会在由 OR 运算符连接的条件之前求值。使用括号时，括号内的表达式或条件会先求值。

使用逻辑运算符连接两个以上的条件可能会导致非常复杂的条件集。特别是在复杂条件集中使用 OR 或 NOT 运算符时，查询可能难以正确编写，结果也可能难以解释。在这些情况下，强烈建议使用括号，以确保条件的正确处理顺序。

提示：如果要检查某列是否匹配多个值，下一节介绍的 IN 运算符比 OR 运算符是更好的选择。

接下来两个示例展示了使用括号时 SQL 查询结果可能有何不同。在以下示例中，行必须满足以下条件之一才能包含在报告中：

- 1. 数量大于 1000，且订购日期为 2004 年 3 月 10 日。
- 2. 订购日期为 2004 年 7 月 23 日。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT    prodcode 'Product Code' ,
          ord_date 'Date Ordered' format=date9.,
          quantity 'Quantity' format=comma8.0,
          totsale 'Order Total' format=comma10.2
FROM      bluesky.orders
WHERE     quantity > 1000 and ord_date = '10MAR2004'd
          or ord_date = '23JUL2004'd;
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 100601 | 23JUL2004 | 590 | 15,487.50 |
| 400102 | 23JUL2004 | 1,500 | 82,500.00 |
| 400178 | 23JUL2004 | 10 | 657.50 |
| 500116 | 23JUL2004 | 400 | 13,600.00 |

在 ord_date 条件周围添加括号后，运算符的处理顺序被覆盖。在下一个示例中，行必须同时满足以下两个条件才能包含在报告中：

- 1. 订购日期为 2004 年 3 月 10 日或 2004 年 7 月 23 日。
- 2. 数量必须大于 1000。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT prodcode 'Product Code',
       ord_date 'Date Ordered' format=date9.,
       quantity 'Quantity' format=comma8.0,
       totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity > 1000
      and (ord_date = '10MAR2004'd
      or ord_date = '23JUL2004'd);
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
|---|---|---|---|
| 400102 | 23JUL2004 | 1,500 | 82,500.00 |

下一个示例展示了一个可能出现的问题。请注意，尽管 WHERE 子句中列出的条件旨在将结果限制为仅两个日期下的订单，但报告了所有行。原因是什么？WHERE 子句中的一个条件中省略了 ord_date 列名。

**警告：** 为同一列创建使用多个 OR 运算符的 WHERE 子句时要小心。如果忘记包含列名，WHERE 子句中的值将作为字符或数字字面量求值。由于这始终为真，因此每一行都满足条件。

更糟的是，由于语句的语法正确，SAS 日志不会记录错误或警告消息。

```
PROC SQL;
OPTIONS obs=10;
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT prodcode 'Product Code',
       ord_date 'Date Ordered' format=date9.,
       quantity 'Quantity' format=comma8.0,
       totsale 'Order Total' format=comma10.2
FROM bluesky.orders
WHERE quantity > 1000 and
      ord_date = '10MAR2004'd or '23JUL2004'd;

QUIT;
```

| 产品代码 | 订购日期 | 数量 | 订单总额 |
| :--- | :--- | :--- | :--- |
| 300456 | 07FEB2003 | 300 | 2,850.00 |
| 300680 | 06MAY2003 | 150 | 2,175.00 |
| 400178 | 06MAY2003 | 500 | 32,875.00 |
| 500120 | 06MAY2003 | 600 | 20,700.00 |
| 200345 | 10NOV2003 | 1,400 | 76,972.00 |
| 300680 | 20OCT2003 | 2,900 | 3,390.00 |
| 400100 | 15MAR2003 | 125 | 5,468.75 |
| 400128 | 11APR2003 | 200 | 6,800.00 |
| 400100 | 11APR2003 | 200 | 8,750.00 |
| 600125 | 24JUN2003 | 350 | 2,432.50 |

**提示：** 在上面的示例中添加了 OPTIONS OBS=10 语句，以将报告的结果限制为 10 行。此查询返回 `orders` 表中的每一行。

该选项在整个 SAS 会话中保持有效，无论您运行的是 PROC SQL 还是其他 DATA 步或过程。要重置该选项以便返回所有行，请在 SELECT 语句之前添加语句 OPTIONS OBS=MAX。

您可能想知道为什么第一个条件“quantity > 1000”被忽略了。回想一下，AND 运算符会在 OR 运算符之前处理。省略 ord_date 列名会导致对字面量（'23JUL2004'd）求值。由于此条件对每一行都为 TRUE，并且它通过 OR 与数量条件相连，因此报告每一行。

下一个示例展示了一个 WHERE 子句，其中某个条件中省略了列名。但是，在这种情况下，订购日期条件被括在括号中。尽管对于每一行，括号内的条件仍然得到 TRUE 结果，但括号会覆盖 AND 和 OR 运算符的正常处理顺序，只有同时满足第一个条件的行才会包含在报告中。
