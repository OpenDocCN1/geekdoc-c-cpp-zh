
## 插入单个新行

一般形式：

```
INSERT INTO 表名 [列1, 列2 ...]
VALUES      (值1, 值2...)
<VALUES...>;
```

此形式的 INSERT 语句向现有表添加一个或多个新的数据值行。VALUES 关键字后括号内包含的数据值将被添加到对应新行的各列中。

## 指南

- 每个 VALUES 子句为表中的单个新行提供数据。
- 除非在表名后的括号中列出列，否则 VALUES 子句必须包含表中每列的值，且值的顺序须与表中列的顺序一致。可发出 DESCRIBE 语句以确定表内的列顺序。
- 如果在表名后的括号中包含一个或多个列，则值仅插入到指定的列中。VALUES 关键字后括号中的值按顺序插入到所列出的每个列中，其他所有列则填入空值。
- 字符值必须用引号括起来。
- 日期值必须遵循 SAS 日期格式指南。
- 字符型定义列的空值用一对引号或引号内的空白表示。可通过 MISSING 语句指定替代字符。
- 数值型定义列的缺失值用句点表示。可通过 SAS MISSING 语句指定替代字符。

INSERT 语句不适合使用流内记录图像来填充表。下一个示例展示了一条 PROC SQL 建表语句，随后插入了 2 行。请将该 PROC SQL 语句与下面第二个示例中的 SAS DATA 步示例进行比较。

请注意，PROC SQL 的 INSERT 语句需要一个 VALUES 关键字，并且完整记录必须括在一组括号内。此外，所有字符变量都必须用引号括起来。由于大多数导入的文件充其量仅包含字段之间的分隔符，INSERT 语句所要求的额外语法可能会显著增加数据导入的工作量。SAS DATA 步不需要在数据中任何额外的语法或关键字。它提供了数据文件中常见的一系列分隔符和其他格式选项。

**提示：** 在以下示例中，PROC SQL 和 DATA 步用于在 SAS WORK 库中创建同名 *customer* 的相同表或数据集。

```
PROC SQL;
CREATE table customer
     (name char(25),
      address char(20),
      city char(10),
      phone num);

INSERT into customer
     VALUES ('John Smith', '123 West Link Road', 'Seattle',2068701453)
     VALUES('Jane Doe','999 Garden Boulevard','Miami',8134209143);

QUIT;
```

```
DATA customer;
   infile cards DLM = ',' DSD;
        Input name : $25.
              Address : $20.
              City : $10.
              phone
              ;
cards;
John Smith, 123 West Link Road, Seattle, 2068701453
Jane Doe, 999 Garden Boulevard, Miami, 8134209143
;
RUN;
```

使用 PROC SQL INSERT 语句时，缺失值可能会带来一些困难。请注意，在下一个示例中，第一条记录缺失的地址需要一组引号，而第二条记录中缺失的电话号码用句点表示。

```
CREATE table customer
     (name char(25),
      address char(20),
      city char(10),
      phone num);

INSERT into customer
VALUES ('John Smith','','Seattle',2068701453)
VALUES ('Jane Doe','999 Garden Boulevard','Miami',.);
```

下一个示例展示了一种替代形式，允许您指定要插入的变量或列。

```
CREATE table customer
( name char(25),
address char(20),
city char(10),
phone num);

INSERT into customer
SET name='John Smith', city='Seattle', phone=2068701453
SET name='Jane Doe', address='999 Garden Boulevard',
city='Miami';
```

SAS DATA 步处理缺失值更为方便；只需一个空格和一个逗号分隔符即可表示缺失值，如下一个示例所示。由于这是来自电子表格等其他来源的典型输出，DATA 步提供了更大的灵活性。SAS INPUT 语句还允许命名输入，如下方第二个示例所示。

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
```

```
DATA customer;
Infile cards DSD DLM=',', MISSOVER;
Input name : $25.
Address : $20.
City : $10.
phone
;
cards;
John Smith, , Seattle, 2068701453
Jane Doe, 999 Garden Boulevard, Miami,
;
RUN;
```

```
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
```

```
DATA customer;
    Input name= $25.
       Address= $20.
       City= $10.
       phone =
        ;
cards;
name=John Smith, city=Seattle phone=2068701453
name=Jane Doe address=999 Garden Boulevard city=Miami
       ;
RUN;
```

无论使用 DATA 步还是 INSERT 语句，当向表中插入新行时，表上的所有索引都会被更新。如果存在唯一索引或主键，在添加该行之前，会将传入的数据与该列中的所有其他值进行检查。

下一个示例包含几条用于向蓝天出版公司客户端 7008 的 `orders` 表中添加三条新条目的 INSERT 语句。示例中还包括 DESCRIBE 语句及其输出以供参考。第一条 INSERT 语句中的数量和交付代码缺失，而第二条和第三条语句中所有列都分配了值。

**提示：** 针对视图发出的 INSERT 语句会向底层表添加行，并且必须满足这些表中施加的所有约束。

与 INSERT 语句相关的消息将写入 SAS 日志。虽然前两条 INSERT 语句成功执行，但第三条失败了。表中存在一个针对订单日期、产品代码和发票号的唯一复合索引。第三条 INSERT 语句试图为这些列输入与上一条 INSERT 语句相同的值。这两条语句的订单日期均为 2004 年 11 月 23 日，产品代码为 300678，发票号为 041123-02。

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

CREATE UNIQUE INDEX ordprodc on
bluesky.orders(ord_date, productcode, invoice);
CREATE INDEX clientno on bluesky.orders(clientno);
CREATE INDEX ord_date on bluesky.orders(ord_date);

DESCRIBE table bluesky.orders;

INSERT into bluesky.orders
VALUES('508990','23Nov2004'D,.,13000,'EUR','','7008','041123-01');

INSERT into bluesky.orders
VALUES('300678','23Nov2004'D,300,7000,'EUR','UPS',7008,'041123-02');

INSERT into bluesky.orders (prodcode, ord_date, invoice)
VALUES('300678','23Nov2004'D,'041123-02');
```

## SAS 日志：

```
1984
1985  INSERT into bluesky.orders
1986  VALUES('500890','23Nov2004'D,,13000,'FRF','',7008,'041123-01');
NOTE: 1 row was inserted into BLUESKY.ORDERS.

1987
1988  INSERT into bluesky.orders
1989  VALUES('300678','23Nov2004'D,300,7000,'FRF','UPS',7008,'041123-02');
NOTE: 1 row was inserted into BLUESKY.ORDERS.

1990
1991  INSERT into bluesky.orders (prodcode, ord_date, invoice)
1992  VALUES('300678','23Nov2004'D,'041123-02');
ERROR: Duplicate values not allowed on index ORDROD for file ORDERS.
NOTE: This insert failed while attempting to add data from VALUES
      clause 1 to the data set.
NOTE: Deleting the successful inserts before error noted above to
      restore table to a consistent state.
```

**提示：** 如果任何传入数据遇到问题，该行所有数据都将被删除，新行将从表中移除。日志中会写入一条关于该操作的消息。上述 SAS 日志中提到的成功插入指的是在针对索引检查之前，已插入到当前行列中的数据。

要确认 *orders* 表中已添加新条目，必须发出 SELECT 语句。下一个示例包含该查询以及客户端 7008 所有订单的结果报告。

```
LIBNAME  bluesky  "c:\mydata\bluesky bookstore\";
SELECT  *
FROM    bluesky.orders
WHERE   clientno = 7008;
```
