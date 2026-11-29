

（续）

| | | | | | |
|---|---|---|---|---|---|
| Heffers Booksellers | 24JUN2003 | Marge Wallace | $2,432.50 | EUR | 0.8534 |
| Heffers Booksellers | 12JUN2004 | Marge Wallace | $225000.00 | EUR | 0.8534 |
| Heymann's | 12JUN2004 | Gary Smith | $1,080.00 | EUR | 0.8534 |
| Lawrence Books | 12JUN2004 | Alan Caston | $360.00 | CAD | 1.3530 |
| Heffers Booksellers | 23JUL2004 | Marge Wallace | $15,487.50 | EUR | 0.8756 |
| Heymann's | 23JUL2004 | Gary Smith | $657.50 | EUR | 0.8756 |
| Cosmos 2000 | 23JUL2004 | Curtis Jennings | $13,600.00 | EUR | 0.8756 |
| University of Adelaide | 20JUL2004 | Emily Baird | $11,390.00 | AUD | 1.5306 |
| University of Adelaide | 23JUL2004 | Emily Baird | $82,500.00 | AUD | 1.5306 |

如果为表定义了完整性约束，则每个传入行都会根据这些约束进行检查，以确保数据值不会违反约束。

在下一个示例中，使用 INSERT 语句从现有的 *Bluesky reprint* 表填充 *newreprint* 表，并显示 SAS 日志消息。传入的六行中的每个 reprint 值都会根据 *newreprint* 表的主键约束进行检查，以确保该值不是表中已存在的值的重复项。SAS 日志报告说，六行已顺利添加到表中。

**提示：** 我经常使用 DATA 步导入数据，然后使用 PROC SQL 对数据进行操作、子集化和报告。可以使用复杂的选择条件，从一个数据集有选择地检索记录，以插入到另一个数据集或表中。此外，两个或更多数据集或表可以为新记录提供信息。

```sas
PROC SQL;
LIBNAME bluesky "C:\mydata\bluesky bookstore";

/* Newreprint and newstock tables were created earlier in this
   chapter. The CREATE statements are repeated here for easy reference */
CREATE table newreprint
           (reprint char(1) primary key,
            cutoff    num
           );
```

```sas
CREATE table newstock
(isbn char(13) primary key,
title char(50),
auth_fst char(10),
auth_lst char(15),
category char(20),
reprint char(1) references work.newreprint
on update cascade on delete set null
message="Violates Foreign Key - check reprint
value. "
msgtype=user,
stock num check ((yrpubl > 1990 and stock >=25)
or (yrpubl <= 1990 and stock
>=10)),
yrpubl num check (yrpubl > 1900),
procode char(6) unique,
price num not null
);

/* Insert new rows into the newreprint table */

INSERT into work.newreprint
SELECT *
FROM bluesky.reprint;
```

## SAS 日志：

```
WARNING: The SQL option UNDO_POLICY=REQUIRED is not in effect. If an error is detected when processing this INSERT statement, that error will not cause the entire statement to fail.
WARNING: PROC SQL was unable to honor the REQUIRED UNDO policy because the data set contains a primary key having one or more foreign keys referencing it that have the SET NULL or CASCADE referential action set. UNDO_POLICY=NONE will be used instead and will override the specified policy in this situation.
NOTE: 6 rows were inserted into WORK.REPRINT.
```

**提示：** *newstock* 表和 *newreprint* 表之间的外键关系要求：添加到 *newstock* 表 reprint 列中的每个值都必须存在于 *newreprint* 表的相应列中。因此，会先向 *newreprint* 表添加值，以避免在向 *newstock* 表添加数据时违反 FOREIGN KEY 约束。

有关创建和填充关联表的完整示例，请参阅本章末尾“综合应用”部分的第一个示例。

前一个示例中 SAS 日志里关于 UNDO_POLICY 的警告，是由于 *newstock* 表中为 *newreprint* 表的 reprint 列定义的外键所关联的引用动作导致的。按照当前设置，如果 *newreprint* 表中的某个再版代码发生更改或被删除，引用动作会导致 *newstock* 表自动更新。我们回想第 2 章，“使用 PROC SQL”，UNDO_POLICY=REQUIRED 选项设置意味着所有在出错点之前已完成的插入或更新都会被撤销。因为这可能与参照完整性动作冲突，所以此表的 UNDO_POLICY 会自动重置为 NONE。

> **提示：** 如果外键与参照完整性动作关联，并且某个表的主键链接到另一张表中定义的 FOREIGN KEY 约束，那么针对该表发出的每个 INSERT 和 UPDATE 语句都会自动将 UNDO_POLICY 设置为 NONE。

在尝试将 BlueSky *stock* 表的行插入 *newstock* 表时，违反了在 ISBN 列上强制唯一性的主键。遇到错误时，整个 INSERT 语句都会回滚，使 *newstock* 表为空。对 BlueSky *stock* 表的检查发现存在重复的 ISBN 号；修改 SELECT 语句以消除具有重复 ISBN 的记录，然后 28 行成功输入表中。

```sas
/* The first insert statement violates the primary key constraint */
INSERT into work.newstock
   SELECT *
   FROM bluesky.newstock;

/* All of the successful inserts are deleted or rolled-back when
the error is encountered */
SELECT *
FROM    work.newstock;

/* If the offending record is eliminated from the incoming rows,
the insert is successful */
INSERT into work.newstock
   SELECT *
   FROM bluesky.stock
   WHERE isbn ne '1-7890-4578-9';
```

## SAS 日志：

```
13328 INSERT into work.newstock
13329 SELECT *
13330 FROM bluesky.stock;
ERROR: Add/Update failed for data set WORK.NEWSTOCK because data
value(s) do not comply with integrity constraint _PK0001_.
NOTE: The deleting the successful inserts before error noted above to
restore table to a consistent state.

13331 SELECT *
13332 FROM work.newstock;
NOTE: No rows were selected.

13333 INSERT into work.newstock
13334 SELECT *
13335 FROM bluesky.stock
13336 WHERE isbn ne '1-7890-4578-9';
NOTE: 28 rows were inserted into WORK.NEWSTOCK.
```

SAS/ACCESS 和 SQL Pass-Through Facility 用户：您必须具有向表中 INSERT 行的适当授权。对表所做的更改必须提交后才会永久生效。操作提交后，其他用户才能看到表中的新行。更多信息请参阅附录 C，“数据库用户信息”。

## UPDATE 语句

UPDATE 语句用于输入或修改表中现有行中一个或多个列的值。UPDATE 语句与 INSERT 语句的不同之处在于，它不会向表中添加新行。

提示：当表被更新时，基于该表创建的视图也会更新。视图在需要时创建。因此，视图报告的数据值始终是最新的。当索引列中的值发生变化时，索引也会自动更新。

*一般形式：*

```
UPDATE <libref.>table-name
SET column = value|column|expression|query | CASE expression
<column>=...
<WHERE condition <LOGICAL OPERATOR condition ...>>;
```

提示：有关 CASE 表达式的详细信息，请参见第 3 章，“理解 SELECT 语句”。

此版本的 UPDATE 语句根据列、值或表达式，将表中一行或多行中的列值重置为新值。可以根据 CASE 表达式中设置的条件的结果，有条件地为列分配新值。可选的 WHERE 子句用于限制数据更改所操作的行。

**SAS/ACCESS 和 SQL Pass-Through Facility 用户：** 您必须具有更新表的适当授权。对表所做的更改必须提交后才会永久生效。操作提交后，其他用户才能看到表中的新行。更多信息请参阅附录 C，“数据库用户信息”。

在下一个示例中，Bluesky 出版公司的 *reprint* 表被修改，以包含一个名为 maximum 的新列。然后发出一个 UPDATE 语句，使用表中现有的 cutoff 列通过表达式为新列生成值。表中每一行都已更新，如示例中包含的报告所示。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

UPDATE BLUESKY.REPRINT
   SET maximum = cutoff*1.50;

SELECT *
FROM bluesky.reprint;
```

| 再版 | 截止值 | 最大值 |
|---|---|---|
| A | 0 | 0 |
| B | 10 | 15 |
| C | 50 | 75 |
| D | 100 | 150 |
| E | 500 | 750 |
| F | 1000 | 1500 |

在上面的示例中，maximum 列对表中的每一行都进行了更新。添加 WHERE 子句可将修改限制在表中的特定行。在下一个示例中，UPDATE 语句用于更新芝加哥州立大学的传真号码。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
```

