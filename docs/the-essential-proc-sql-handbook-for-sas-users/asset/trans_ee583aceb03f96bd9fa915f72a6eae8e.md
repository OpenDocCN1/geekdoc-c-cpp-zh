

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT stock.prodcode "Product Code" format=$15.,
       stock.auth_lst "Author" format=$15.,
       avg(orders.quantity) as mqty "Average Quantity"
              format=6.0,
       avg(stock.price) as mprice "Average Price"
              format=comma10.2,
       sum(orders.quantity*stock.price) as smprice
              "Quantity * Price" format=comma10.2
FROM   bluesky.orders, bluesky.stock
WHERE  orders.ord_date between '01JAN2004'd and
       '31MAY2004'd
       and stock.prodcode = orders.prodcode
GROUP BY stock.prodcode, stock.auth_lst
ORDER BY stock.auth_lst;
```

**按产品代码和作者统计的销售信息**

2004年1月1日至2004年5月31日

| 产品代码 | 作者 | 平均数量 | 平均价格 | 数量 * 价格 |
|---|---:|---:|---:|---:|
| 400345 | Barry | 25 | 86.00 | 2,150.00 |
| 200145 | Bishop | 700 | 56.25 | 39,375.00 |
| 200507 | Bole | 20 | 74.50 | 1,490.00 |
| 100890 | Clark | 260 | 69.00 | 17,940.00 |
| 100406 | Davis | 45 | 15.00 | 675.00 |
| 600125 | Dixon | 712 | 6.95 | 4,948.40 |
| 300456 | Johnson | 55 | 9.50 | 522.50 |
| 600489 | Lillard | 25 | 5.50 | 137.50 |
| 500500 | Marossy | 70 | 23.50 | 1,645.00 |
| 400100 | Miller | 350 | 43.75 | 15,312.50 |
| 600780 | Paul | 103 | 8.60 | 885.80 |
| 400128 | Perry | 1230 | 34.00 | 41,820.00 |
| 100345 | Sharp | 180 | 65.00 | 11,700.00 |
| 500238 | Wilson | 200 | 22.25 | 4,450.00 |

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

PROC sort data=bluesky.stock;
    by prodcode;

PROC sort data=bluesky.orders;
    by prodcode;

DATA mrdata;
    merge bluesky.stock bluesky.orders;
    by prodcode;
    keep prodcode auth_lst quantity price totprice;
    if ord_date >= '01JAN2004'd and ord_date <= '31MAY2004'd;
    Totprice = price*quantity;

PROC SUMMARY data=mrdata nway;
    class prodcode auth_lst;
    var quantity price totprice;
    output out=newstuff mean= mnqty mnprice mntprice
        sum=sqty sqprice sqtprice;

PROC sort data=newstuff;
    by auth_lst;

PROC print data=newstuff noobs label;
    var prodcode auth_lst mnqty mnprice sqtprice ;
    label prodcode = 'Product Code'
        auth_lst = 'Author'
        mnqty = 'Average Quantity'
        mnprice = 'Average Price'
        sqtprice = 'Quantity * Price';
    format prodcode auth_lst $15. mnqty 6. mnprice
        comma10.2 sqtprice comma10.2;
    TITLE1 "Sales Information by Product Code and Author";
    TITLE2 "January 1, 2004 to May 31, 2004";

RUN;
```

按产品代码和作者统计的销售信息

2004年1月1日至2004年5月31日

| 产品代码 | 作者 | 平均数量 | 平均价格 | 数量 * 价格 |
| --- | --- | --- | --- | --- |
| 400345 | Barry | 25 | 86.00 | 2,150.00 |
| 200145 | Bishop | 700 | 56.25 | 39,375.00 |
| 200507 | Bole | 20 | 74.50 | 1,490.00 |
| 100890 | Clark | 260 | 69.00 | 17,940.00 |
| 100406 | Davis | 45 | 15.00 | 675.00 |
| 600125 | Dixon | 712 | 6.95 | 4,948.40 |
| 300456 | Johnson | 55 | 9.50 | 522.50 |
| 600489 | Lillard | 25 | 5.50 | 137.50 |
| 500500 | Marossy | 70 | 23.50 | 1,645.00 |
| 400100 | Miller | 350 | 43.75 | 15,312.50 |
| 600780 | Paul | 103 | 8.60 | 885.80 |
| 400128 | Perry | 1230 | 34.00 | 41,820.00 |
| 100345 | Sharp | 180 | 65.00 | 11,700.00 |
| 500238 | Wilson | 200 | 22.25 | 4,450.00 |

**提示：** PROC SQL 是一个交互式过程或 RUN 组。一旦调用，它会保持活动状态，直到用 QUIT 语句终止或遇到步骤边界。在 SQL 过程中不需要 RUN 语句。

尽管报告相同，但上面显示的程序之间存在几个显著差异。注意，SQL 查询无需调用任何其他过程即可生成汇总且排序的报告。SELECT 语句会自动生成打印输出，从而无需 PRINT 过程。两个程序都对报告应用了格式，尽管方法不同。

**提示：** 简单的 SELECT 语句会生成打印报告，除非你指定 NOPRINT 选项。本章后面将包含有关选项的更多信息。

两个程序之间的另一个重要区别是它们对系统资源的使用。两个数据集或表都很小；orders 和 stock 表分别有 40 和 30 个观测。然而，如果你将下一个示例中显示的 SAS 日志部分与后面第二个示例中显示的部分进行比较，你会发现 SQL 过程使用了 0.03 秒的 CPU 时间，而 DATA 步骤和 SORT 过程总共使用了 0.27 秒。尽管性能差异并不总是明显，但编写良好的 SQL 查询应该需要更少的资源。

## SAS 日志：

```
NOTE: SQL Statement used (Total process time):
    real time    0.03 seconds
    cpu time     0.03 seconds

NOTE: There were 30 observations read from the data set
    BLUESKY.STOCK.
NOTE: The data set BLUESKY.STOCK has 30 observations and 10
    variables.
NOTE: PROCEDURE SORT used (Total process time):
    real time    0.04 seconds
    cpu time     0.04 seconds
```

## SAS 日志：

```
NOTE: There were 40 observations read from the data set
    BLUESKY.ORDERS.
NOTE: The data set BLUESKY.ORDERS has 40 observations and 8
    variables.
NOTE: PROCEDURE SORT used (Total process time):
    real time    0.04 seconds
    cpu time     0.04 seconds

NOTE: There were 30 observations read from the data set
    BLUESKY.STOCK.
NOTE: There were 40 observations read from the data set
    BLUESKY.ORDERS.
NOTE: The data set WORK.MRGDATA has 16 observations and 5
    variables.
NOTE: DATA statement used (Total process time):
    real time    0.07 seconds
    cpu time     0.06 seconds

NOTE: There were 16 observations read from the data set
    WORK.MRGDATA.
NOTE: The data set WORK.NEWSTUFF has 14 observations and 10
    variables.
NOTE: PROCEDURE SUMMARY used (Total process time):
    real time    0.05 seconds
    cpu time     0.06 seconds

NOTE: There were 14 observations read from the data set
      WORK.NEWSTUFF.
NOTE: The data set WORK.NEWSTUFF has 14 observations and 10
      variables.
NOTE: PROCEDURE SORT used (Total process time):
      real time           0.04 seconds
      cpu time            0.05 seconds

NOTE: There were 14 observations read from the data set
      WORK.NEWSTUFF.
NOTE: PROCEDURE PRINT used (Total process time):
      real time           0.02 seconds
      cpu time            0.02 seconds
```

## PROC SQL 命名约定

允许使用最长 32 个字符的表名、列名和别名。存储在关系数据库系统中的表中的列名受数据库限制，不会被 SAS 覆盖。

有效的 SAS 名称规则摘要如下：

- 名称中允许使用最多 32 个字母数字字符和下划线 (_)。
- 允许混合大小写。
- 名称必须以字符或下划线开头。

## 保留字

在 PROC SQL 语句中，有几个关键字具有特殊含义。在 ANSI 标准 SQL 中，这些关键字是保留的，这意味着它们不能用作列名或表名。

**SAS/ACCESS 和 SQL 直通功能用户：** ANSI 标准保留所有 SQL 关键字，无论上下文如何。然而，每个 RDBMS 对标准的遵循方式不同。有关使用 PROC SQL 访问数据库的更多信息，请参阅附录 C，“字典表描述”。

PROC SQL 对关键字采取更宽松的方法，保留的关键字很少，并允许在某些情况下使用，但在其他情况下不允许。以下总结了保留字：

- **CASE** 关键字用于启动 **CASE** 表达式。你不能在 **SELECT** 语句中用它来指示列名；但是，它可以作为 **SELECT** 子句中的列别名，或作为 **FROM** 子句中的表别名。可以使用 **CREATE** 语句创建名为 **CASE** 的列，但这存在问题。尽管表可能包含名为 *case* 的列，但只有在使用星号时才能在 **SELECT** 语句中引用它。有关 **CASE** 表达式的详细信息，请参阅第 3 章，“理解 **SELECT** 语句。”

- 下面列出的关键字通常不能用作 **FROM** 子句中的表别名；但是，它们可以用作表名以及列名和列或表达式别名：

|  |  |  |
|---|---|---|
| AS | INNER | OUTER |
| EXCEPT | INTERSECT | RIGHT |
| FROM | JOIN | UNION |
| FULL | LEFT | WHEN |
| GROUP | ON | WHERE |
| HAVING | ORDER |  |

**提示：** 本章后面提到的 DQUOTE=ANSI 选项可用于处理不符合 SAS 准则的名称。此选项还允许你在 SELECT 语句中包含诸如 CASE 之类的保留字。

**注意：** 将关键字用作列名和表名会使查询难以理解和调试。考虑使用 SAS RENAME= 选项替换列关键字名称，以便在 PROC SQL 中使用。请记住，你可以在报告中创建列标题或别名，以用另一个名称标识该列。

- **USER** 关键字保留用于当前用户 ID。如果在 **SELECT** 语句中引用它，则 **SELECT** 语句检索的每一行都会显示一次用户 ID。默认情况下，该列没有标签，但可以为其应用标签或标题。

**提示：** USER 关键字在创建审计跟踪记录时非常有用。可以创建一个程序，自动将发出某些语句的个人的用户 ID 添加到表或数据集中。

