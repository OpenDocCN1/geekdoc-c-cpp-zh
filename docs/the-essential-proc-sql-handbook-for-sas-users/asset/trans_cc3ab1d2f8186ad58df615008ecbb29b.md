
| 产品代码 | 订购日期 | 客户编号 |
|---|---|---|
| 600125 | 01FEB04 | 8003 |
| 600780 | 01FEB04 | 4008 |
| 100406 | 07MAR04 | 3007 |
| 100345 | 10MAR04 | 7008 |

| 客户编号 | 公司 |
|---|---|
| 1001 | 德克萨斯大学 |
| 2010 | 芝加哥州立大学 |
| 3007 | 赫弗斯书店 |
| 4008 | 新加坡国立大学 |

| 产品代码 | 书名 |
|---|---|
| 100340 | 地质学：火山 |
| 100345 | 生物学 |
| 100406 | 科学与技术 |
| 100601 | 数学中的自由思考 |

| 客户编号 | 城市 |
|---|---|
| 2010 | 芝加哥 |
| 3007 | 剑桥 |
| 4008 | 新加坡 |
| 5005 | 阿德莱德 |

提示：在 WHERE 子句中，要在 n 个表之间形成等值连接，所需的表达式数量为 n-1。

## FROM-ON 子句等值连接

```
SELECT
INTO
FROM
WHERE
GROUP BY
HAVING
ORDER BY
USING
```

```
General form:
FROM <libref>.<table alias> <INNER> JOIN <libref>.<table alias>
ON <table alias>.<column> | <expression> = <table alias>.<column> | <expression>
<, table JOIN KEYWORD table ON join condition...>
<LOGICAL OPERATOR condition...>
```

也可以使用 FROM 和 ON 子句构造等值连接。两个表都列在 FROM 子句中，但它们由 JOIN 关键字而不是通常的逗号分隔。JOIN 表达式后面紧跟一个 ON 子句，用于指示要链接或匹配的列。

下一个示例展示了一个查询，它使用 INNER JOIN 关键字和 ON 子句连接 stock 和 orders 表。查询中还添加了一个 WHERE 子句，将所选图书的类别限制为 arts 和 general 类别。添加 DISTINCT 关键字是为了从结果集中消除重复的图书；如果一本书被订购多次，就会出现重复。下一个示例中所示的查询产生的输出与上面示例中的输出相同。

```
TITLE1 "All general and arts books for which there are orders";
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT DISTINCT orders.prodcode "Product Code" FORMAT=$15.,
stock.category "Category" FORMAT=$10.,
stock.title "Title" FORMAT=$40.
FROM bluesky.stock INNER JOIN bluesky.orders
ON stock.prodcode=orders.prodcode
WHERE stock.category = 'arts' OR stock.category = 'general'
ORDER BY 2,3;
```

| 产品代码 | 类别 | 书名 |
|---|---|---|
| 300678 | 艺术 | 装饰艺术 |
| 300289 | 艺术 | 美国的民主 |
| 300456 | 艺术 | 终极哲学 |
| 300680 | 艺术 | 地下经济 |
| 600489 | 综合 | 登山技巧 |
| 600125 | 综合 | 大师 |
| 600780 | 综合 | 女性作家 |

提示：使用 ON 子句时，有两条重要规则需要记住：

- 只有在 FROM 子句中的两个表之间包含某种形式的 JOIN 关键字时，才允许使用 ON 子句。
- 对于由 JOIN 关键字链接的每两个表，必须有一个 ON 连接条件。

与 WHERE 子句形式的连接一样，ON 子句格式中也可以使用别名。下一个示例包含上述 SQL 查询的一个变体，已改写为使用别名。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'All general and arts books';
SELECT o.prodcode "Product Code" FORMAT=$15.,
       s.category "Category" FORMAT=$10.,
       s.title "Title" FORMAT=$40.
FROM bluesky.stock s JOIN bluesky.orders o
ON s.prodcode = o.prodcode
WHERE s.category IN ('arts','general')
ORDER BY 2;
```

所有综合类和艺术类图书

| 产品代码 | 类别 | 书名 |
|---|---|---|
| 300680 | 艺术 | 地下经济 |
| 300678 | 艺术 | 装饰艺术 |
| 300456 | 艺术 | 终极哲学 |
| 300680 | 艺术 | 地下经济 |
| 300456 | 艺术 | 终极哲学 |
| 300289 | 艺术 | 美国的民主 |
| 300456 | 艺术 | 终极哲学 |
| 600780 | 综合 | 女性作家 |
| 600489 | 综合 | 登山技巧 |
| 600125 | 综合 | 大师 |
| 600125 | 综合 | 大师 |
| 600125 | 综合 | 大师 |
| 600125 | 综合 | 大师 |

下一个示例给出一个简单的 SELECT 语句，其中包含基于 ON 子句的等值连接。ON 子句规定，将使用 orders 表和 client 表中的 clientno 列来构造连接。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Product orders by company';

SELECT orders.prodcode label="Product Code" FORMAT=$8.,
orders.ord_date "Date Ordered" FORMAT=date9.,
client.company "Company" FORMAT=$40.

FROM bluesky.orders JOIN bluesky.client
ON orders.clientno = client.clientno
WHERE month(ord_date)=4
ORDER BY 1;
```

| 产品代码 | 订购日期 | 公司 |
|---|---|---|
| 200145 | 12APR2004 | 芝加哥州立大学 |
| 200507 | 08APR2004 | 新加坡国立大学 |
| 300456 | 10APR2004 | 海曼书店 |
| 400100 | 11APR2003 | 阿德莱德大学 |
| 400128 | 11APR2003 | 宇宙2000 |
| 400128 | 12APR2004 | 芝加哥州立大学 |
| 500238 | 12APR2004 | 阿德莱德大学 |
| 600489 | 12APR2004 | 宇宙2000 |

> **提示：** 关键字 JOIN 和 INNER JOIN 是同义的；大多数程序员认为使用 JOIN 关键字就足够了。

当通过 ON 子句连接多个表时，必须特别小心。请记住，FROM 子句连接表达式中只能引用两个表，并且 ON 子句必须紧随其后。必须将一个或多个附加条件添加到 ON 子句中，以确保每一步连接得到的表能够连接在一起。

下一个示例展示了一个使用 ON 子句的三表连接。在此示例中，*库存* 和 *订单* 表使用产品代码（prodcode）列进行连接。然后，*客户* 表和 *订单* 表使用客户编号（clientno）列进行连接。示例中包含了查询结果。

请注意，第二个 ON 子句添加了另一个连接条件，通过 *prodcode* 和 *clientno* 两列，将第二次连接中的 *订单* 表与第一次连接中的 *订单* 表链接起来。由于 *订单* 表在该子句中被多次引用，因此为其分配了两个不同的别名。

> **提示：** 所有 ON 子句别名和表引用必须在该表出现在 FROM 子句之后才能使用。在下一个示例中，将 *order1* 中的 *prodcode* 列与 *order2* 中的 *prodcode* 链接起来的附加条件不能包含在第一个 ON 子句中，因为 *order2* 别名尚未创建。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'All General Book Orders - Order, Stock and Client tables';
SELECT    client.company "Company" FORMAT=$20.,
         order2.clientno "Client #" FORMAT=10.,
         order1.prodcode "Product Code" FORMAT=$15.,
         stock.title "Title" FORMAT=$20.
FROM      bluesky.stock JOIN bluesky.orders order1
ON stock.prodcode=order1.prodcode,

      bluesky.client JOIN bluesky.orders order2
ON order2.clientno = client.clientno
AND order1.prodcode = order2.prodcode
AND order1.clientno = order2.clientno
WHERE     stock.category = 'general';
```

所有综合类图书订单 - 订单、库存和客户表

| 公司 | 客户编号 | 产品代码 | 书名 |
| --- | --- | --- | --- |
| 赫弗斯书店 | 3007 | 600125 | 大师 |
| 劳伦斯书店 | 8003 | 600125 | 大师 |
| 国立大学 | 4008 | 600125 | 大师 |
| 芝加哥州立大学 | 2010 | 600125 | 大师 |
| 宇宙2000 | 7008 | 600489 | 登山技巧 |
| 国立大学 | 4008 | 600780 | 女性作家 |

## 第 5 章 使用两个或更多表

**提示：** `JOIN` 表达式必须紧跟一个与该表达式相关的 `ON` 子句。`FROM-ON` 连接表达式之间不存在隐式的 `AND`，因此必须添加附加条件来链接每个连接表达式的结果。

当连接两个以上的表时，会在第一个 `ON` 子句末尾添加一个*逗号*，然后通过另一个 `ON` 子句添加由 `JOIN` 关键字链接的接下来的两个表。

使用 `ON` 子句构造的多表连接既难以编写，也难以理解。在 `WHERE` 子句中指定两个或更多表的连接条件，可以生成可读性更好的查询。你在构造连接时也更不容易出错。

在下一个示例中，使用 `WHERE` 子句构造连接的与上述相同的查询被给出。它既更容易理解，也更容易编写。所有从中提取数据的表都包含在单个 `FROM` 子句中。此外，构造连接所需的全部条件都集中在 `WHERE` 子句中，并且每个表只被引用一次。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT client.company "Company" FORMAT=$20.,
orders.clientno "Client #" FORMAT=10.,
orders.prodcode "Product Code" FORMAT=$15.,
stock.title "Title" FORMAT=$20.
FROM bluesky.stock, bluesky.orders,
bluesky.client
WHERE orders.clientno = client.clientno
and stock.prodcode=orders.prodcode
and stock.category = 'general';
```

| 公司 | 客户编号 | 产品代码 | 书名 |
| --- | --- | --- | --- |
| 芝加哥州立大学 | 2010 | 600125 | 大师 |
| 宇宙2000 | 7008 | 600489 | 登山技巧 |
| 赫弗斯书店 | 3007 | 600125 | 大师 |
| 劳伦斯书店 | 8003 | 600125 | 大师 |
| 国立大学 | 4008 | 600125 | 大师 |
| 国立大学 | 4008 | 600780 | 女性作家 |
