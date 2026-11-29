

## SAS 日志：

```
NOTE: SQL table BLUESKY.PRODSMRY was created like:

create table BLUESKY.PRODSMRY( bufsize=8192 )
(
  TITLE char(50),
  CODE num,
  STOCK num,
  QTYMEAN num,
  QTYCNT num
);
```

提示：在 CREATE TABLE 语句中使用的 SELECT 语句里指定的数据类型转换，同时适用于列定义和从源表添加到该列的值。

## 创建视图

一般形式：

```
CREATE VIEW <libref>.name
AS (query)
<ORDER BY clause>
<USING LIBNAME libref 'path' | RDBMS connection parameters>
;
```

注意：SELECT 语句或查询周围的括号是可选的。

视图是通过 CREATE 语句的单一形式生成的，该形式同时从现有表获取结构和数据。但是，无论是存储在 WORK 或 USER 库中，还是存储在 LIBNAME 语句中指定的 libref 关联的存储位置中，存储的只是 CREATE 语句，而不是视图本身。视图本质上是动态的，因此，每次引用视图时都会创建它。

视图始终反映其构建所基于的一个或多个表中的当前数据。此外，由于只存储了查询，视图不需要像表那样的存储空间。然而，这些优势是有代价的；每次访问视图时都会涉及处理。如果你的视图是由非常大的表或复杂的查询构建的，你可能会考虑使用表而不是视图，特别是当视图将被频繁访问时。

## 准则

- 尽管视图可以分配给库，但只有 CREATE 语句而不是数据本身是永久存储的。
- 视图仅包含查询的 SELECT 子句中列出的列。
- 如果视图构建所基于的基础表中的列被删除，当访问视图时将报告错误消息。
- 分配给视图源表中列的列修饰符会传递给视图。从视图生成的所有报告都将使用列修饰符，除非在 SELECT 子句中为列分配了新的属性。
- CREATE VIEW 语句中允许使用 ORDER BY 子句。
- 可以添加 USING 子句到 CREATE VIEW 语句中，将 LIBNAME 语句嵌入到视图中。
- 所有有效的 SELECT 语句或查询都可以使用，但以下例外情况适用：
  - 允许使用 GROUP BY 子句；但是，GROUP BY 子句中的变量不会作为列包含在视图中，除非它们也在 SELECT 子句中。
  - 查询中不允许使用 ORDER BY 子句。但是，它可以包含在 CREATE VIEW 语句中。

提示：在第 6 版中创建的视图会在 SAS 程序或 SQL Pass-Through Facility 中引用该视图时，自动转换为在第 7、8 或 9 版中使用。

下一个示例展示了一个用于生成过去 30 天内 Blue Sky 出版公司订单的视图。与该视图关联的查询永久存储在 bluesky 库中；因此，可以在未来的会话中访问它。该视图连接了 *orders* 和 *stock* 表，并将视图中的行限制在当前日期和 30 天前之间。

```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore';

CREATE VIEW bluesky.ordrpt AS
   (SELECT stock.prodcode 'Product Code', stock.title 'Title',
           orders.invoice 'Invoice', orders.ord_date 'Order Date'
    FROM   bluesky.stock, bluesky.orders
    WHERE  ord_date between DATE() and DATE()-30
          AND stock.prodcode=orders.prodcode
   )
ORDER BY orders.ord_date;
```

**提示**：请记住，用于构建视图的查询周围的括号是可选的。在上面的示例中，它们用于明确表明 ORDER BY 子句是 CREATE VIEW 语句的一部分，而不是查询的一部分。

在 CREATE VIEW 语句中包含 ORDER BY 子句时需要仔细考虑。每次创建视图时，都必须处理排序，从而增加所需的资源和处理时间。

对 *ordrpt* 视图发出的 DESCRIBE 语句包含在下一个示例中。请注意，报告的是用于生成视图的查询，而不是视图的结构。只有在 CREATE 语句中的 SELECT 子句包含特定列而不是星号时，视图中的列名才显而易见。虽然显示了列名，但没有显示数据类型；数据类型与底层表相关联，只有在对底层 *stock* 和 *orders* 表发出 DESCRIBE 语句时才能查看。

**提示**：对视图发出 DESCRIBE 语句时，使用的是关键字 VIEW 而不是 TABLE。字典表可用于根据表或视图的名称提供正确的关键字，为交互式应用程序构建正确形式的 DESCRIBE 语句。有关 SAS 字典表的信息包含在第 7 章“构建交互式应用程序”中。

```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore';

DESCRIBE VIEW BLUESKY.ORDRPT;
```

## SAS 日志：

```
NOTE: SQL view BLUESKY.ORDRPT is defined as:

   select stock.prodcode label='Product Code', stock.title label='Title',
          orders.invoice label='Invoice', orders.ord_date label='Order
          Date'
   from BLUESKY.STOCK, BLUESKY.ORDERS
   where ord_date between DATE() and DATE()-30 and
         (stock.prodcode=orders.prodcode)
   order by orders.ord_date asc;
```

**提示：** 如果你将上述 SAS 日志中的 SELECT 语句与前一示例中 *ordrpt* 的 CREATE VIEW 语句进行比较，你会注意到语法上的细微差异。SAS 会自动为所有列名添加表限定符，并为包含多个条件的 WHERE 或 HAVING 子句添加括号。

当需要来自视图的报告时，用户输入一个简单的 SELECT 语句。视图在查询时生成；因此，报告中仅包含当前日期前 30 天内的订单。下一个示例展示了 SELECT 语句和生成的报告。

```
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

TITLE1 'Orders placed in the last 30 days';
TITLE2 'Report Date: ' &SYSDATE;

SELECT *
FROM bluesky.ordrpt;
```

过去 30 天内下达的订单
报告日期：11JUL04

| 产品代码 | 标题 | 发票 | 订单日期 |
|---|---|---|---|
| 100340 | Geology: Volcanos | 041212-01 | 12JUN04 |
| 300289 | Democracy in America | 041212-03 | 12JUN04 |
| 200678 | Managing Water Resources | 041212-02 | 12JUN04 |

**提示：** 与 DESCRIBE 语句不同，SELECT 语句不区分视图和表。

当需要复杂的或动态的查询来生成所需的报告时，使用视图会非常有帮助。下一个示例包含一个更复杂的查询，并据此构建了一个视图。此视图包括美国大学订购的平均数量以上书籍的订单详细信息。

```sql
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore';

CREATE VIEW univrpt as
    (SELECT clientno "Client", invoice "Invoice#",
            ord_date "Date", quantity "Quantity",
            totsale "Sale Total" format dollar10.2
     FROM bluesky.orders ord1
     WHERE quantity GE
           (SELECT round(avg(quantity))
            FROM bluesky.orders ord2
            WHERE ord2.clientno =ANY
                  (SELECT clientno
                   FROM bluesky.address
                   WHERE country = 'USA'
                   INTERSECT
                   SELECT clientno
                   FROM bluesky.client
                   WHERE company like '%University%'
                  )
           )
           AND ord2.clientno = ord1.client
    )
    AND clientno IN (SELECT address.clientno
                     FROM bluesky.address JOIN bluesky.client
                     ON address.clientno = client.clientno
                     WHERE country = 'USA'
                     AND company like '%University%'
                    )
;
```

提示：创建视图时，SAS 不会生成任何输出。相反，日志中会报告一条简单消息，表明视图已定义。此消息确认语法正确，底层表存在，并且变量使用正确。

注意：SQL 视图 WORK.UNIVRPT 已定义。

