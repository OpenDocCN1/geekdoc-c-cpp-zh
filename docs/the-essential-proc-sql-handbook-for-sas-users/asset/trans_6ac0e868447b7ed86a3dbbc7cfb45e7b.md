

请注意，在上面的示例中，FROM 子句中列出的每个表都分配了一个别名，并且每个列都使用了适当的别名作为前缀。出现在多个表中的列必须包含限定符，通过名称或别名来标识源表。此查询还为 SELECT 子句中的每个列添加了限定符，尽管 orders 表和 client 表中没有一个列是同时存在的。添加限定符是为了提高查询的可读性；它使人们清楚地知道，产品代码和订单日期列存储在 orders 表中，而公司名称存储在 client 表中。

**提示：** 在多个表中出现的同名列必须加以限定。通过为列名添加前缀来引用列的源表，该前缀可以是别名或表名。否则，类似如下的错误消息将被写入您的 SAS 日志：

```
ERROR: Ambiguous reference, column procode is in more than one table.
```

虽然这并非严格必要，但在包含两个或更多连接表的 SQL 查询中，建议将表名或别名作为每个列的前缀。这样可以使查询更具可读性，也更容易调试。为每个表选择一个简单的单字符或双字符别名，以便使语句易于阅读并减少输入量。

下一个示例给出了前一个示例中 SELECT 语句处理步骤的图形表示。图中展示了 orders 表中选定的列，包括四月下单的订单详情，并按产品代码 (procode) 排序。图中还包含了 client 表中每个客户的客户编号 (clientno) 和公司列。当基于 orders 表和 client 表中 clientno 列的值构建连接时，行将按所示方式连接在一起。

**提示：** 虽然 clientno 列名在 orders 表和 client 表中相同，但这并不是连接表所必需的。连接的列必须具有相同的数据类型，但它们的名称和其他列修饰符可以不同。此外，可以对接住列中的一个或多个应用 SUBSTR 或 MAX 等函数。有关函数的信息包含在第 4 章“函数”中。

| clientno | address | country |
|---|---|---|
| 1001 | 6015 Pine Street | USA |
| 2010 | 951 South King Drive | USA |
| 3007 | 200 Trinity St. | UK |
| 4008 | 6D Lor L Amps | Singapore |
| 5005 | 1025 North Terrace | Australia |
| 6090 | Flemmingstr. 270 | Germany |
| 7008 | 190 rue do l' Arc de Triomphe | France |
| 8003 | 359 T 41" at Dunbar | Canada |

| clientno | company |
|---|---|
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Sydney |
| 5005 | University of Adelaide |
| 6090 | Heymann's |
| 7008 | Cosmos 2000 |
| 8003 | Lawrence Books |

![](img/7f8c1489153dfbbd285318e55a852e80_182_0.png)

| | clientno | company | country | address |
|---|---|---|---|---|
| First Result Set | 1001 | University of Texas | USA | 6015 Pine Street |
| | 2010 | Chicago State University | USA | 951 South King Drive |
| Second Result Set | 1001 | University of Texas | USA | 200 Trinity St. |
| | 2010 | Chicago State University | USA | 200 Trinity St. |
| | 3007 | Heffers Booksellers | UK | 200 Trinity St. |
| | 4008 | National University of Sydney | Singapore | 200 Trinity St. |
| | 5005 | University of Adelaide | Australia | 200 Trinity St. |
| | 6090 | Heymann's | Germany | 200 Trinity St. |
| | 7008 | Cosmos 2000 | France | 200 Trinity St. |
| | 8003 | Lawrence Books | Canada | 200 Trinity St. |

**提示：** 连接产品通常基于构建连接的列进行排序。使用 ORDER BY 子句来控制报告中的排序。

表中可能有多行与另一表中的行匹配或连接。如果您查看示例中高亮的行，会注意到 *orders* 表中有两行的客户编号 (clientno) 值为 5005。当基于 clientno 列连接表时，其中每一行都与 *client* 表中具有相同值的行组合。SQL 查询的结果显示在下一个示例中。

| Product Code | Date Ordered | Company |
| :--- | :--- | :--- |
| 200145 | 12APR04 | Chicago State University |
| 400128 | 12APR04 | Chicago State University |
| 200507 | 08APR04 | National University of Singapore |
| 400100 | 11APR03 | University of Adelaide |
| 500238 | 12APR04 | University of Adelaide |
| 300456 | 10APR04 | Heymann's |
| 400128 | 11APR03 | Cosmos 2000 |
| 600489 | 12APR04 | Cosmos 2000 |

**提示：** 用于构建连接的列或表达式不必包含在报告中。在上面的示例中，客户编号 (clientno) 列用于连接表，但报告中包含的是公司名称而非客户编号。此技术还可用于将存储在一个表中的格式化标签或其他详细信息与另一个表中的值或代码相关联。

部署在数据仓库中的雪花模式和星型模式通常通过连接维度表来翻译事实表中的代码。事实表存储按一个或多个代码或维度分组的度量值。代码的字段描述存储在维度表中。

在 SAS DATA 步骤中，与 MERGE 语句一起使用的 BY 语句会产生相同的结果。

下一个示例给出了一个等效的 DATA 步骤，以实现上述相同的等值连接。这些语句的处理与上面的 SELECT 语句不同。首先使用 PROC SORT 按连接列 clientno 对每个表中的数据排序。在 DATA 步骤中，每个表中具有相同列编号的所有行将被连接或合并。然后使用 IF 语句将数据集限制为四月订单的记录。

**提示：** 当表未预先排序时，PROC SQL 连接可能优于 DATA 步骤合并操作。SQL 优化器具有一个哈希连接选项，该选项使用一种算法，消除了连接操作前对表排序的需求。有关优化查询性能的更多信息包含在第 6 章“创建和管理表和视图”中。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

PROC SORT data=bluesky.client;
  by clientno;
RUN;

PROC SORT data=bluesky.order;
  by clientno;
RUN;

DATA MERGEALL;
  MERGE bluesky.client
        bluesky.order
  BY clientno;
  IF month(ord_date) = 4;

LABEL prodcode = 'Product Code'
      company = 'Company'
      ord_date = 'Date Ordered';
RUN;

PROC PRINT noobs label;
  var prodcode ord_date company;
RUN;
```

| Product Code | Date Ordered | Company |
| :--- | :--- | :--- |
| 200145 | 12APR04 | Chicago State University |
| 400128 | 12APR04 | Chicago State University |
| 200507 | 08APR04 | National University of Singapore |
| 400100 | 11APR03 | University of Adelaide |
| 500238 | 12APR04 | University of Adelaide |
| 300456 | 10APR04 | Heymann's |
| 400128 | 11APR03 | Cosmos 2000 |
| 600489 | 12APR04 | Cosmos 2000 |

上述示例使用 AND 运算符将结果限制为两个表中客户编号匹配且订单放置在四月的行。但如果使用 OR 运算符会怎样？

在下一个示例中，一个连接条件与包含 OR 运算符的子集条件相结合。您可能预期只看到匹配的行（client 表中的客户编号与 address 表中的客户编号匹配），对应居住在美国或英国的客户。相反，该查询生成了 client 表中每个客户与 address 表中每个美国或英国地址的笛卡尔积。

**警告：** 在包含连接条件的 WHERE 子句中包含 OR 逻辑运算符可能会产生意外结果。除非精心构建，否则满足任一条件的行之间将生成笛卡尔积。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
SELECT c.company, a.address
FROM bluesky.client c, bluesky.address a
WHERE c.clientno = a.clientno
  AND (country = 'USA' OR country = 'UK');
```

| company | address |
|---|---|
| University of Texas | 6015 Pine Street |
| University of Texas | 200 Trinity St. |
| Chicago State University | 951 South King Drive |
| Chicago State University | 200 Trinity St. |
| Heffers Booksellers | 200 Trinity St. |
| National University of Singapore | 200 Trinity St. |
| University of Adelaide | 200 Trinity St. |
| Heymann's | 200 Trinity St. |
| Cosmos 2000 | 200 Trinity St. |
| Lawrence Books | 200 Trinity St. |

上述查询在生成上述示例结果时处理了两个表连接。address 表和 client 表中客户编号匹配的行被连接，并选择了位于美国的客户。然而，client 表中的所有行随后与位于英国的单个地址连接，生成了所有可能唯一组合的笛卡尔积。

