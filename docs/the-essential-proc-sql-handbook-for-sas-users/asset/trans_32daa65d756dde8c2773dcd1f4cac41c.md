

SAS 日志：

```
create table BLUESKY.ORD2004( bufsize=8192 )
(
   prodCode char(6),
   ord_date num format=DATE. informat=DATE.,
   quantity num,
   totsale num,
   clientNo num
);
1656
1657   SELECT *
1658   FROM     bluesky.ord2004;
NOTE: No rows were selected.
```

如果在表上建立了视图，随后表中又被删除了行，那么该视图仍然有效。不过，当执行该视图时，将不会检索到任何行。如果您对视图发出 DELETE 语句，则底层表中的行会被删除。在下面的示例中，基于 *stock* 表中包含一个列和 30 行的数据创建了名为 *myview* 的视图。当对视图发出 DELETE 语句时，SAS 日志确认已从 *myview* 视图中删除了 30 行。请注意，日志中并未提及对 *stock* 表执行了任何操作。但是，当对 *stock* 表运行 SELECT 语句时，不会找到任何行。

```
PROC SQL;

CREATE VIEW myview AS
       (SELECT category
        FROM bluesky.stock);

DELETE
FROM   myview;

SELECT *
FROM   bluesky.stock;

SELECT *
FROM   myview;
```

SAS 日志：

```
13897  DELETE FROM myview;
NOTE: 30 rows were deleted from WORK.MYVIEW.

13898
13900  SELECT *
13900  FROM bluesky.stock;
NOTE: No rows were selected.

13901  SELECT *
13902  FROM myview;
NOTE: No rows were selected.
```

**注意：** 如果通过 USING 子句中的嵌入式 LIBNAME 语句创建视图，则底层表的位置并不总是显而易见的。建议限制对底层表的访问，以避免意外删除表中的行。

## 压缩与重用选项

需要注意，当从表中删除一行或多行时，这些行所占用的空间可能仍被分配给该表。对于频繁删除的大型表，这些未使用的空间可能特别成问题。

**提示：** 虽然 COMPRESS 和 REUSE 可以控制浪费的空间，但经常执行 DELETE 语句的表仍会产生浪费空间。定期重建这类表是避免浪费空间的最好办法。

默认情况下，REUSE 和 COMPRESS 选项均设为 NO；被后续删除的行所占用的空间不会被重用，且会为进入的新行向表中增加空间。在下表中（这是蓝天出版社运输表的一部分），显示了 5 条观测值。表中高亮的行代表之前被删除的观测值。虽然这些观测值已不再关联任何数值，但其占用的空间仍被该表使用。

**SAS/ACCESS 与 SQL 直通设施用户：** 每个 RDBMS 都有一种压缩表以回收未使用空间并去碎片化表相关存储空间的方法。这些命令或步骤更多见于 DBA 手册而非 SQL 参考文档中。

**表名：SHIPPING**

| delcode | deltype | charge |
|---|---|---|
| EXE | 2 day Express shipping | 15 |
| UPS | US postal service | 10 |
| EXP | express mail | 10 |
| EXA | express air delivery | 15 |
| GRN | ground delivery | 10 |

如果在创建表时将 REUSE 选项设为 YES 且 COMPRESS 选项设为 YES，则新传入的观测值可以被插入到已删除行释放出的空间中。

提示：只有当表的大小因压缩而减小时，才会发生压缩。在某些情况下，压缩反而会导致表变大。根据我的经验，这种情况最常出现在损坏的表或碎片化的存储中。如果您发现压缩未发生，最好使用类似 `CREATE TABLE <newtable> AS SELECT * from <oldtable>` 形式的语句从旧表创建新表。

## DROP 语句

*一般形式：*

```
    DROP        TABLE | VIEW
                <libref.>table-name | view-name ;

    DROP        INDEX index-name ON|FROM <libref.>table-name;
```

DROP 语句用于永久或临时删除表、视图或索引。对该成员的所有引用都会从数据字典中移除。数据字典在第 7 章“构建交互式应用程序”中详细论述，更多信息见附录 B“字典表描述”。

与表中列相关的索引会在表被删除时自动移除。但是，引用已删除表的视图仍可能继续存在。删除表时，SAS 不会报告表与视图之间的依赖关系。当对视图执行 SELECT 语句时，会出现错误消息，提示该表不存在。

**提示：** 提示表不存在的错误消息可能是由 DROP 语句引起的。但是，此类消息也可能出现在表名拼写错误或指定了错误的 libref 时。在得出最坏结论之前，请仔细检查您的表名和 LIBNAME 语句。

下一个示例展示了针对作为视图源表发出的 DROP 语句的结果。使用 DESCRIBE 语句报告了创建 ordrpt 视图所用的查询。该视图部分构建于蓝天出版社的 stock 表上。删除 stock 表后，重新发出 DESCRIBE 语句。视图仍然存在，并继续引用已删除的表。只有当对视图发出 SELECT 语句时，才会报告错误消息。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE VIEW bluesky.ordrpt as
    SELECT s.prodcode, s.title, o.invoice, o.ord_date
    FROM   bluesky.orders o JOIN bluesky.stock s
    ON     s.prodcode=o.prodcode
    WHERE  ord_date between DATE() and DATE()-356;

DROP TABLE bluesky.stock;

SELECT *
FROM   bluesky.ordrpt;
```

**SAS 日志：**

```
513  DROP TABLE bluesky.stock;
NOTE: Table BLUESKY.STOCK has been dropped.

514  select *
515 FROM   bluesky.ordrpt;
ERROR: File BLUESKY.STOCK.DATA does not exist.
```

**提示：** 为防止出现问题，最好在删除表后立即删除与该表关联的所有视图。

由于报告要求的变化，经常需要删除并重新创建索引和视图。用于删除视图的 DROP 语句与用于删除表的语句相同。然而，用于删除索引的 DROP 语句必须包含关联表的名称以及索引的名称。与特定表相关的每个索引都必须分配唯一名称，但没有要求在库或 SAS 会话中索引名称必须唯一。

在下一个示例中，针对 *orders* 表发出的 DESCRIBE 语句表明该表关联有一个基于订单日期、产品代码和发票的复合索引。如果我们决定需要基于相同列但列顺序不同的新复合索引，则可以删除现有索引。列顺序很重要，因为只有在 WHERE 子句条件中包含索引的第一列时，才会使用复合索引。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

DESCRIBE table bluesky.orders;
```

SAS 日志：

```
create table BLUESKY.ORDERS( bufsize=8192 )
   (
   PRODCODE char(6),
   ORD_DATE num format=DATE. informat=DATE.,
   QUANTITY num,
   TOTSALE num,
   CURRENCY char(3),
   DELCODE char(3),
   CLIENTNO num,
   INVOICE char(10)
   );

create unique index ORDPROD on
   BLUESKY.ORDERS(ORD_DATE, PRODCODE, INVOICE);
create index CLIENTNO on BLUESKY.ORDERS(CLIENTNO);
create index ORD_DATE on BLUESKY.ORDERS(ORD_DATE);
```

在下一个示例中，原始的 *ordprod* 索引被删除，并使用不同顺序的相同列创建新索引。DESCRIBE 语句确认原复合索引已被删除且新索引已创建。

> **提示：** 在 DROP INDEX 语句中可以使用 ON 或 FROM 关键字。我倾向于使用 ON 关键字，因为它与 CREATE INDEX 语句保持一致。

