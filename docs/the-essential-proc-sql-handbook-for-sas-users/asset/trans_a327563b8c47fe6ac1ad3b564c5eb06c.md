

表名：ADDRESS

| clientno | address | country |
| --- | --- | --- |
| 1001 | 6015 Pine Street | USA |
| 2010 | 951 South King Drive | USA |
| 3007 | 200 Trinity St. | UK |
| 4008 | 6D Lor Ampas | Singapore |
| 5005 | 102S North Terrace | Australia |
| 6090 | Flemmingstr. 270 | Germany |
| 7008 | 190 rue de l'Arc de Triomphe | France |
| 8003 | 359 T 41st at Dunbar | Canada |

表名：CLIENT

| clientno | company |
| --- | --- |
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Singapore |
| 5005 | University of Adelaide |
| 6090 | Heymann's |
| 7008 | Cosmos 2000 |
| 8003 | Lawrence Books |

生成笛卡尔积或交叉联接

|  | clientno | company | country | address |
| --- | --- | --- | --- | --- |
| 第一个结果集 | 1001 | University of Texas | USA | 6015 Pine Street |
|  | 2010 | Chicago State University | USA | 951 South King Drive |
| 第二个结果集 | 1001 | University of Texas | USA | 200 Trinity St. |
|  | 2010 | Chicago State University | USA | 200 Trinity St. |
|  | 3007 | Heffers Booksellers | UK | 200 Trinity St. |
|  | 4008 | National University of Singapore | Singapore | 200 Trinity St. |
|  | 5005 | University of Adelaide | Australia | 200 Trinity St. |
|  | 6090 | Heymann's | Germany | 200 Trinity St. |
|  | 7008 | Cosmos 2000 | France | 200 Trinity St. |
|  | 8003 | Lawrence Books | Canada | 200 Trinity St. |

如果按照下一个示例所示的两种写法之一改写该查询，那么运行查询时只报告三行。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\*";
SELECT c.company, a.address
FROM bluesky.client c, bluesky.address a
WHERE c.clientno = a.clientno and country = 'USA'
or c.clientno=a.clientno and country = 'UK';

SELECT c.company, a.address
FROM bluesky.client c, bluesky.address a
WHERE c.clientno = a.clientno and (country = 'USA' or country = 'UK');
```

| company | address |
| --- | --- |
| University of Texas | 6015 Pine Street |
| Chicago State University | 951 South King Drive |
| Heffers Booksellers | 200 Trinity St. |

作为对比，下一个示例中还将该查询改写为一个 DATA 步。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\*";
PROC sort data=bluesky.address;
by clientno;

DATA MERGEALL;
MERGE bluesky.client (in=in1)
bluesky.address (in=in2);
BY clientno;
if (country='USA' or country='UK') and (in1 and in2);

PROC print noobs;
var company address;
RUN;
```

下一个示例说明了一个等值联接。**WHERE** 子句包含一个联接表达式，将 *stock* 表中的产品代码列与 *orders* 表中的产品代码列关联起来。在此查询中，**WHERE** 子句还添加了另一个条件，将检索到的行限制为类别为 arts 或 general 的行。报告中包含重复的书，因为 *stock* 表中的产品代码可能会针对 *orders* 表中不同的日期或客户而重复出现。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 "All general and arts books for which there are orders";

SELECT orders.prodcode "Product Code" format= $15.,
stock.category "Category" format= $10.,
stock.title "Title" format= $40.
FROM bluesky.stock, bluesky.orders
WHERE stock.prodcode = orders.prodcode
AND stock.category IN ('arts', 'general')
ORDER BY stock.category, stock.title;
```

所有有订单的 general 类和 arts 类图书

| Product Code | Category | Title |
| --- | --- | --- |

**提示：** 在包含表联接的查询中，允许使用 GROUP BY、HAVING、INTO 和 ORDER BY 子句。

在下面的示例中，我们使用了相同的查询，但格式略有不同。在这个 SELECT 语句中，为 FROM 子句中列出的每个表都指定了别名。使用别名是可选的，但它可以让查询更易于编写。注意，我们的 WHERE 子句使用 OR 逻辑运算符来构建类别条件。SELECT 子句已被修改为包含 DISTINCT 关键字，这样被订购多次的书在结果集中只会出现一次。最后，ORDER BY 子句采用了位置形式，而不是列名。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'All general and arts books for which there are orders';
SELECT DISTINCT o.prodcode "Product Code" format=$15.,
       s.category "Category" format=$10.,
       s.title "Title" format=$40.
FROM bluesky.stock s, bluesky.orders o
WHERE s.prodcode = o.prodcode
  AND (s.category = 'arts' OR s.category = 'general')
ORDER BY 2, 3;
```

| Product Code | Category | Title |
| :--- | :--- | :--- |
| 300678 | arts | Decorative Arts |
| 300289 | arts | Democracy in America |
| 300456 | arts | The Ultimate Philosophy |
| 300680 | arts | The Underground Economy |
| 600489 | general | Mountaineering Skills |
| 600125 | general | The Maestro |
| 600780 | general | Women Writers |

**提示：** 当 WHERE 子句中同时存在联接表达式和其他条件时，建议使用括号。当条件中包含 AND 和 OR 逻辑运算符的组合时尤其如此。

在上述每个示例中，都只联接了两个表。PROC SQL 和 DATA 步的 MERGE 语句都支持多表联接。然而，要创建这样的语句需要多个 DATA 步，并且每个 DATA 步之前都要有相应的 PROC SORT。

下一个示例展示了 PROC SQL 中四个表之间的等值联接。请仔细注意联接条件。联接中使用了 orders 表的两列。stock 表和 orders 表通过产品代码（prodcode）联接，而 orders 表和 client 表在同一个语句中通过客户编号（clientno）联接。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Book Orders - First Quarter 2004';

SELECT client.company "Company" format= $30.,
address.city "City" format= $15.,
orders.ord_date "Order Date" ,
stock.title "Title" format= $30.

FROM bluesky.client, bluesky.address,
bluesky.orders, bluesky.stock

WHERE stock.prodcode=orders.prodcode
AND client.clientno=address.clientno
AND orders.clientno=client.clientno
AND ord_date between '01JAN2004'd and '30MAR2004'd

ORDER BY client.company, orders.ord_date;
```

图书订单 - 2004 年第一季度

| Company | City | Order Date | Title |
| --- | --- | --- | --- |
| Cosmos 2000 | Paris | 10MAR04 | Science of Biology |
| Heffers Booksellers | Cambridge | 07MAR04 | Science and Technology |
| Lawrence Books | Vancouver | 01FEB04 | The Maestro |
| Lawrence Books | Vancouver | 10MAR04 | Medical Education in School |
| Lawrence Books | Vancouver | 10MAR04 | Computer: Beginners Guide |
| National University of Singapo | Singapore | 01FEB04 | Women Writers |
| National University of Singapo | Singapore | 10MAR04 | The Maestro |

**提示：** 如果在 SELECT 语句的各个子句之间留出空格，复杂查询会更容易理解。

请将上面的 PROC SQL 示例与下一个示例中所示的、完成相同任务所需的 DATA 步语句和过程进行比较。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

PROC sort data=bluesky.client;
by clientno;

PROC sort data=bluesky.address;
by clientno;

DATA clntadd (keep=clientno company city);
MERGE bluesky.client (in=in1)
bluesky.address (in=in2);
BY clientno;
if in1 and in2;

PROC SORT data=bluesky.stock;
by prodcode;

PROC SORT data=bluesky.orders;
by prodcode;

DATA stkorder(keep=ord_date clientno title);
MERGE bluesky.stock (in=in1)
bluesky.orders (in=in2);
BY prodcode;
if in1 and in2;
if ord_date >= '01JUN2004'd and ord_date <= '30MAR2004'd;

PROC SORT data=stkorder;
by clientno;

PROC SORT data=clntadd;
by clientno;

DATA final;
MERGE stkorder (in=in1)
clntadd (in=in2);
BY clientno;
if in1 and in2;

PROC SORT data=final;
by company ord_date;

PROC print noobs;
var company city ord_date title;
RUN;
```

让我们更仔细地看一看上面示例中所示的联接机制。下图所示的表表示联接中所使用的各个表的部分选定内容。客户编号（clientno）为 *orders*、*client* 和 *address* 表所共有，可用于联接这些表。产品代码（prodcode）为 *orders* 和 *stock* 表所共有，用于联接 *orders* 表和 *stock* 表。注意，*orders* 表被联接了两次，使用两个不同的列 prodcode 和 clientno 将 *orders* 表与 *stock* 表和 *client* 表关联起来。

SQL 优化器为查询确定一个执行计划，该计划基于成本效益规定联接的处理顺序以及每个联接所采用的方法。联接过程中会发生以下情况；不过，SQL 优化器选择处理它们的顺序可能与此处描述的顺序不同：

-   *client* 表 clientno 列中的每个值都与 *address* 表 clientno 列中的值进行核对。匹配的行被组合起来，形成一个同时包含 *address* 表和 *client* 表各列的内部表。在下表中，只有客户编号为 2010、3007 和 4008 的行被联接起来。

-   *orders* 表 clientno 列中的每个值都与 *client* 表 clientno 列中的值进行核对。匹配的行被组合起来，形成一个同时包含 *client* 表和 *orders* 表各列的内部表。在下表中，只有客户编号为 4008 和 3007 的行被联接起来。

-   *orders* 表中的 prodcode 列值与 *stock* 表中的每个 prodcode 值进行比较，将值匹配的行联接在一起。在下表中，只有产品代码为 100345 和 100406 的行被联接起来。

-   最后，将组合后的 *stock-orders* 表与组合后的 *client-orders-address* 表进行比较，联接 clientno 值匹配的行。只报告所有表中满足全部联接条件的那些行。在下表中，只有一行满足所有联接条件：客户编号 3007，剑桥的 Heffers Booksellers，订购产品 100406。

SQL 优化器会评估 MERGE、INDEX 或 HASH 联接方法是否为每个联接提供最佳性能。优化器会制定一个执行计划，其中指定联接的顺序、联接方法以及联接过程的其他方面。要查看执行计划，请在调用 PROC SQL 时使用 _METHOD 选项。有关 SQL 优化器以及执行计划解读的信息见第 6 章“创建和管理表与视图”。

