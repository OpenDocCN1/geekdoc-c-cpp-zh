
下一个示例说明了使用 SQL Pass-Through Facility 在名为 *master* 的 Oracle 数据库中进行 *orders* 表和 *stock* 表之间的等值连接。内部 Pass-Through SQL 语句中 WHERE 子句的条件将连接这些表，并限制从 FROM 子句中引用的数据库表中检索的行。然后，这些行会被传递到 SAS 会话，由外部 SELECT 语句进行处理。

内部特定于数据库的 SELECT 语句与 SAS 解释的外部 SELECT 语句之间存在几个重要差异。请注意，WHERE 子句中的日期是以 Oracle 能理解的格式呈现的，而不是 SAS 格式。此外，用于报告格式化的 SAS 选项包含在外部 SELECT 语句中，而不是内部语句中。

**SQL Pass-Through Facility 用户：** 尽管在使用 SQL Pass-Through Facility 时，内部和外部 SELECT 语句都可以包含 WHERE 子句来筛选数据，但应在数据库端进行筛选。

内部 SELECT 语句中的 WHERE 子句限制了可供 SAS 会话使用的行数。外部 SELECT 语句中 WHERE 子句的条件应用于内部 SELECT 语句返回给 SAS 会话的数据库表行。如果数据库非常大，这可能会导致您的 SAS 会话产生大量的资源需求且性能低下。

```
PROC SQL;
    CONNECT to oracle (user=scott password=tiger path=master);

    TITLE1 "Sales Information by Product Code and Author";
    TITLE2 "January 1, 2004 to May 31, 2004";

    SELECT prodcode "Product Code" format=$15.,
    auth_lst "Author" format=$15.,
    mqty "Average Quantity" format=comma8.2,
    mprice "Average Price" format=comma10.2,
    smprice "Quantity * Price" format=comma10.2
    FROM connection to oracle /* determines records returned to the SAS session*/
    (SELECT stock.prodcode,
    stock.auth_lst,
    avg(orders.quantity) as mqty,
    avg(stock.price) as mprice,
    sum(orders.quantity*stock.price) as smprice
    FROM bluesky.orders, bluesky.stock
    WHERE orders.ord_date between '01-JAN-2004' and '31-MAY-2004'
    and stock.prodcode = orders.prodcode
    GROUP BY stock.prodcode, stock.auth_lst
    ORDER BY stock.auth_lst);

DISCONNECT from oracle;
QUIT;
```

**提示：** 您会注意到内部 SELECT 语句中的语法与下一个示例中所示的 PROC SQL SELECT 语句语法不同。传递给 DBMS 的查询必须与该 DBMS 原生的 SQL 保持一致。在许多情况下，差异很小；如果收到错误消息，请检查是否使用了正确的语法。

在下一个示例中，上面 SQL Pass-Through Facility 示例中显示的相同查询使用 SAS/ACCESS LIBNAME 语句展示。

```
LIBNAME oralib ORACLE
   user=scott password=tiger path=master schema=bluesky;
   TITLE1 "Sales Information by Product Code and Author";
   TITLE2 "January 1, 2004 to May 31, 2004";
   SELECT stock.prodcode "Product Code" format=$15.,
            stock.auth_lst "Author" format=$15.,
            avg(orders.quantity) as mqty "Average Quantity"
            format=comma8.,
            avg(stock.price) as mprice "Average Price" format=comma10.2,
            sum(orders.quantity*stock.price) as smprice "Quantity *
            Price" format=comma10.2
   FROM oralib.orders, oralib.stock
   WHERE orders.ord_date between '01JAN2004'd and '31MAY2004'd
      and stock.prodcode = orders.prodcode
   GROUP BY stock.prodcode, stock.auth_lst
   ORDER BY stock.auth_lst;
```

**提示：** 将此查询与最后一个示例进行比较。请注意，WHERE 子句中的日期现在以 SAS 格式呈现，并且报告的 SAS 格式化选项包含在 SELECT 语句中。尽管数据是从存储在 Oracle 数据库中的两个表检索的，但查询本身由 SAS 解释和处理。

LIBNAME 语句在连接存储在不同位置中的表时提供了灵活性。在下一个示例中，存储在原生 SAS 库中的 *stock* 表连接到 Oracle 数据库中的当前 *orders* 表和存储在 Microsoft SQL Server 数据库中的归档 *orders* 表。针对 Oracle 和 SQL Server 数据库的 LIBNAME 语句包含适合每个数据库系统的连接参数。SELECT 语句使用在每个 LIBNAME 语句中分配的库引用来指示 FROM 子句中表的位置。

```
LIBNAME oralib ORACLE
   user=scott password=tiger path=master schema=bluesky;

LIBNAME bluesky "C:\mydata\bluesky bookstore\*";

LIBNAME sqlsrv ODBC
   datasrc='bluesky' user=wayne password=john;
```

```
TITLE1 "Sales Information by Product Code and Author";
TITLE2 "January 1, 2004 to May 31, 2004";
TITLE3 "Compared to same period in 2002";

SELECT stock.prodcode "Product Code" format=$15.,
   stock.auth_lst "Author" format=$15.,
   avg(orders.quantity) as mngty2004
   "Average Quantity (2004)" format=comma8.,
   avg(order_2001_2002.quantity) as mngty2002
   "Average Quantity (2002)" format=comma8.,
   avg(stock.price) as mprice "Average Price" format=comma10.2,
   sum(orders.quantity*stock.price) as mprice2004
   "Quantity * Price (2004)" format=comma10.2,
   sum(order_2001_2002.quantity*stock.price) as mprice2002
   "Quantity * Price (2002)" format=comma10.2
FROM oralib.orders, bluesky.stock, sqlsrv.order_2001_2002
WHERE orders.ord_date between '01JAN2004'd and '31MAY2004'd
   and order_2001_2002.ord_date between '01JAN2002'd and
   '31MAY2002'd
   and stock.prodcode = orders.prodcode
   and stock.prodcode = order_2001_2002.prodcode
GROUP BY stock.prodcode, stock.auth_lst;
ORDER BY stock.auth_lst;
```

按产品代码和作者划分的销售信息

2004 年 1 月 1 日至 2004 年 5 月 31 日

与 2002 年同期相比

| 产品代码 | 作者 | 平均数量 (2004) | 平均数量 (2002) | 平均价格 | 数量 * 价格 (2004) | 数量 * 价格 (2002) |
|---|---|---|---|---|---|---|
| 200145 | Bishop | 700 | 363 | 56.25 | 78,750.00 | 40,781.25 |
| 600125 | Dixon | 237 | 100 | 6.95 | 4,948.40 | 2,085.00 |
| 600780 | Paul | 103 | 100 | 8.60 | 885.80 | 860.00 |

**提示：** 本章中讨论的每个连接都可以应用于存储在数据库中的表以及存储在 SAS 原生库中的表。有关连接存储在一个或多个数据库中的表的详细信息，将在附录 C “数据库用户信息” 中更详细地介绍。

## 非等值连接

可以使用比较过程而不是链接相等值来连接两个表。这些类型的连接被称为非等值连接，因为它们使用除等号以外的数学或比较运算符。

**注意：** SQL 优化器在等值连接上表现最好。使用非等值连接时，您会发现处理时间通常会增加。建议改用稍后在本章中介绍的子查询。

WHERE 子句和 ON 子句都可以与 FROM 子句一起使用来构建非等值连接。

### FROM-WHERE 子句非等值连接

![](img/7f8c1489153dfbbd285318e55a852e80_203_0.png)

下一个示例说明了一个简单的非等值连接。在此查询中，检索一个表中所有库存数量（stock）小于或等于该产品重印类别（cutoff）截止值的行。除了非等值连接外，WHERE 子句中还包含了一个等值连接。该等值连接用于将两个表中的重印代码匹配在一起，以确定特定书籍的重印截止值。然后，*stock* 表中的当前库存数量（stock）与 *reprint* 表中的重印截止值（cutoff）进行比较。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Book Titles to be Reprinted';
SELECT stock.title "Title" format=$40.
FROM bluesky.stock, bluesky.reprint
WHERE stock.reprint = reprint.reprint
AND stock.stock LE reprint.cutoff;
```

| 将要重印的书籍标题 |
|---|
| 标题 |
| Book of Science and Nature |
| Materials Science |
| Start a Business Using a Computer |
| Computer: Beginners Guide |
| Risks in Life - % Gain or Loss? |

