

## SQL 优化器

SQL 优化器会在执行 PROC SQL 时自动调用，它用于确定处理查询的最具成本效益的方法。SQL 优化器会评估对文件进行顺序搜索与使用索引相比，哪种方式在成本上更高效。它还会评估多种连接选项，包括散列连接、索引连接和合并连接。系统会存储与表内值分布相关的统计信息，从而能够更准确地评估最具成本效益的数据访问方法。

SAS/ACCESS 和 SQL 直通功能（SQL Pass-Through Facility）用户：为优化性能，SQL 优化器可能会将连接处理转移到查询所涉及的数据库。附录 C“数据库用户须知”包含有关使用数据库和 PROC SQL 的更多信息。

## MSGLEVEL=

MSGLEVEL= 选项控制写入 SAS 日志的信息级别。当你设置 MSGLEVEL=1 时，更多有关索引使用情况的信息会被写入 SAS 日志，包括是否使用了索引以及选择了哪个索引。在尝试优化性能时，这些信息非常宝贵。

在下一个示例中，给出了一个查询的 SAS 日志，该查询用于检索具有特定重印截止代码的艺术类和科学类图书。由于已设置 MSGLEVEL，日志中指明了 SQL 优化器所选的索引。

```
LIBNAME bluesky "C:\mydata\\bluesky bookstore";

PROC SQL;

CREATE    INDEX reprint on bluesky.stock(reprint);
CREATE    INDEX category on bluesky.stock(category);

OPTIONS msglevel=1;

SELECT    *
FROM      bluesky.stock
WHERE     category in ('arts', 'science') and reprint='A';
```

## SAS 日志：

```
INFO: Index reprint selected for WHERE clause optimization.
NOTE: No rows were selected.
```

## _METHOD

SQL 优化器会制定一个执行计划，其中概述了处理查询的每个步骤，并包含所使用的索引和连接方法。要检查查询的执行计划，可在 PROC SQL 语句中指定 _METHOD。执行计划使用下表所示的代码来指示与每个步骤相关联的操作。

| 模块代码 | 含义 |
|:------------|:--------------------------|
| sqxcta | 创建表并作为 Select 查询 |
| sqxfil | 筛选行 |
| sqxsl | 步骤循环连接（笛卡尔积） |
| sqxjm | 合并连接 |
| sqxjndx | 索引连接 |
| sqxjhash | 散列连接 |
| sqxnstc | 嵌套查询 |
| sqxslt | 选择 |
| sqxsort | 排序 |
| sqxsrc | 来自表的源行 |
| sqxsxbq | 子查询 |
| sqxsxm | 汇总统计（带 Group BY） |
| sqxsxmm | 汇总统计（未分组） |
| sqxuniq | 仅去重行 |

还有另一个选项 _TREE，它可以替代 _METHOD 使用，也可以与 _METHOD 一起使用。_TREE 选项以图形格式生成执行计划。_METHOD 和 _TREE 这两个选项都是 PROC SQL 中未公开文档说明的选项。

在下一个示例中，给出了一个复杂查询及其执行计划。请注意，每个子查询都提供了单独的执行计划。尽管这是一个复杂查询，该计划只包含主要的处理步骤。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL _METHOD;
SELECT clientno "Client", invoice "Invoice*",
ord_date "Date", quantity "Quantity",
totalsale "Sale_Total" format dollar10.2
FROM bluesky.orders ord1
WHERE quantity GE (SELECT avg(quantity)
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
AND ord2.clientno = ord1.clientno
)
AND clientno IN (SELECT address.clientno
FROM bluesky.address JOIN bluesky.client
ON address.clientno = client.clientno
WHERE country = 'USA'
AND company like '%University%'
)
;
```

## SAS 日志：

```
NOTE: SQL execution methods chosen are:

    sqxslt
        sqxfil
            sqxsrc( BLUESKY.ORDERS(alias = ORD1) )

NOTE: SQL subquery execution methods chosen are:

    sqxsubq
        sqxsumm
            sqxfil
                sqxsrc( BLUESKY.ORDERS(alias = ORD2) )

NOTE: SQL subquery execution methods chosen are:

    sqxsubq
        sqxnstc
            sqxuniq
                sqxsrc( BLUESKY.ADDRESS )
            sqxuniq
                sqxsrc( BLUESKY.CLIENT )
```

乍看之下，_METHOD 选项生成的输出由于使用了代码而显得难以理解。然而，即使是复杂查询，计划中只包含少数几个代码。此外，当包含子查询时，计划会被划分为逻辑分组。

## WHERE 子句处理

如果 SQL 优化器判定使用索引大约只会从表内选出 15% 或更少的行，那么在 WHERE 子句的处理中就会使用该索引。如果有多个可用索引，SAS 系统将使用能选出最少观测的索引。优化器在评估索引使用情况时所使用的算法，在索引列内的值均匀分布时其预测最为准确。SQL 优化器在 SQL 语句被解析时自动调用；它不需要任何用户干预。

如果某个索引无法提供表中满足 WHERE 子句一组条件的所有行，则该索引不能被使用。如果索引的使用可能会排除掉满足 WHERE 子句中指定条件的行，SAS 系统将拒绝使用该索引。

在下一个示例中，已为 *orders* 表建立了两个索引——一个建立在订单日期列上，另一个建立在客户编号列上。ord_date 索引可用于快速识别满足日期条件的行。然而，通过将表中访问的行限制在指定日期范围内的行，可能会排除掉满足客户编号条件的行。如果使用 clientno 索引来识别具有指定客户编号的行，也会存在同样的问题。因此，此查询不会使用任何一个索引。

```
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";
PROC SQL _METHOD;
OPTIONS msglevel=1;

CREATE INDEX ORD_DATE ON BLUESKY.ORDERS(ORD_DATE);
CREATE INDEX clientno ON bluesky.orders(clientno);

SELECT *
FROM bluesky.orders
WHERE (ord_date between '01MAY04'D and '30DEC04'D)
      OR clientno in (1001, 2010);
```

## SAS 日志：

```
NOTE: SQL execution methods chosen are:

    sqxslct
        sqxsrc( BLUESKY.ORDERS )
```

**提示：** 如果你经常使用星号选择表中的所有行，可以考虑在创建表时为每一列添加格式和标签。这样可以避免为了生成更完善的报表而必须在 SELECT 语句中逐一指定各列的问题。

下一个示例展示了会使用索引的多个 WHERE 子句条件。在这种情况下，所有条件都必须为真，因此通过每个索引识别特定行并不会排除掉行。

```
LIBNAME bluesky "C:\Mydata\bluesky bookstore";
PROC SQL _METHOD;
OPTIONS msglevel=1;

CREATE INDEX ORD_DATE ON BLUESKY.ORDERS(ORD_DATE);
CREATE INDEX currency on bluesky.orders(currency);
CREATE INDEX totalsale on bluesky.orders(totalsale);

SELECT    ord_date "Order Date", clientno "Client",
          totalsale "Total Sale" Format=comma8.2
  FROM    bluesky.orders
 WHERE    (ord_date between '01MAY04'D and '30DEC04'D)
          AND totalsale > 300 and currency = 'USD';
```

## SAS 日志：

```
NOTE: SQL execution methods chosen are:

    sqxslct
        sqxsrc( BLUESKY.ORDERS )
    INFO: Index currency selected for WHERE clause optimization.
```

当 WHERE 子句中包含多个条件时，复合索引可能会带来优势。在上面的示例中，为 WHERE 子句条件中使用的列创建了三个索引。运行查询时，SQL 优化器只会选择其中一个索引。然而，由这三列创建的复合索引将允许在所有列内进行索引搜索。复合索引包含所含列的所有可能组合，因此可用于快速识别表中满足 WHERE 子句条件的行。

**提示：** 只有当 WHERE 子句中基于索引所含列的多个条件由 AND 运算符连接时，才能使用复合索引。

复合索引的第一列必须包含在 SQL 查询的条件中，该索引才会被使用。例如，如果复合索引建立在发票号和日期上，那么条件中必须包含发票号。如果 WHERE 子句中只包含日期，那么该索引将不会被使用。

**提示：** 尽管复合索引中的第一列必须包含在 WHERE 条件中，但复合索引中的所有列并非都必须包含在条件中。

