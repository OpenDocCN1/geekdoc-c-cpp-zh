

## 结果

## 变量和属性的字母列表

| # | 变量 | 类型 | 长度 | 标签 |
|---|---|---|---|---|
| 3 | manucity | Char | 15 | 制造商城市 |
| 2 | manuname | Char | 25 | 制造商名称 |
| 1 | manunum | Num | 4 | 制造商编号 |
| 4 | manustat | Char | 2 | 制造商州 |

## 按创建顺序排列的变量

| # | 变量 | 类型 | 长度 | 标签 |
|---|---|---|---|---|
| 1 | manunum | Num | 4 | 制造商编号 |
| 2 | manuname | Char | 25 | 制造商名称 |
| 3 | manucity | Char | 15 | 制造商城市 |
| 4 | manustat | Char | 2 | 制造商州 |

在下一个示例中，数值列 MANUNUM 的长度通过 DATA 步中的 LENGTH 语句从 3 字节更改（或重新定义）为 4 字节。为避免截断或数据问题，您应验证长度较短的列是否能处理现有数据。因为如果数值被截断，PROC SQL 不会生成任何注释或警告，因此您需要了解您的数据。

## DATA 步代码

```
DATA MANUFACTURERS;
LENGTH MANUNUM 4.;
SET MANUFACTURERS;
RUN;
```

## SAS 日志结果

```
DATA MANUFACTURERS;
LENGTH MANUNUM 4.;
SET MANUFACTURERS;
RUN;
NOTE: There were 6 observations read from the dataset WORK.MANUFACTURERS.
NOTE: The data set WORK.MANUFACTURERS has 6 observations and 4 variables.
NOTE: DATA statement used:
real time 0.44 seconds
```

以下 PROC CONTENTS 输出说明了分配给 MANUFACTURERS 表中数值 MANUNUM 列的更改后的列长度。

## 结果

| # | 变量 | 类型 | 长度 | 标签 |
|---|---|---|---|---|
| 1 | MANUNUM | Num | 4 | 制造商编号 |
| 3 | manucity | Char | 15 | 制造商城市 |
| 2 | manuname | Char | 25 | 制造商名称 |
| 4 | manustat | Char | 2 | 制造商州 |

| # | 变量 | 类型 | 长度 | 标签 |
|---|---|---|---|---|
| 1 | MANUNUM | Num | 4 | 制造商编号 |
| 2 | manuname | Char | 25 | 制造商名称 |
| 3 | manucity | Char | 15 | 制造商城市 |
| 4 | manustat | Char | 2 | 制造商州 |

## 更改列的格式

您可以使用 ALTER TABLE 语句的 MODIFY 子句永久更改列的格式——而不仅仅是针对步骤的持续时间。假设您想将 DOLLARw.d 格式的大小从 DOLLAR9.2 增加到 DOLLAR12.2，以便 PRODUCTS 表中较大的产品成本（PRODCOST）值能正确打印。

## SQL 代码

```
PROC SQL;
ALTER TABLE PRODUCTS
MODIFY PRODCOST FORMAT=DOLLAR12.2;
QUIT;
```

## SAS 日志结果

```
PROC SQL;
ALTER TABLE PRODUCTS
MODIFY PRODCOST FORMAT=DOLLAR12.2;
NOTE: Table WORK.PRODUCTS has been modified, with 5 columns.
QUIT;
NOTE: PROCEDURE SQL used:
real time 0.33 seconds
```

## 更改列的标签

您可以使用 ALTER TABLE 语句的 MODIFY 子句修改列的标签信息。由于标签信息是描述符记录的一部分，对该值的更改不会影响数据本身。假设您想更改 PRODUCTS 表中与产品成本（PRODCOST）列对应的标签，以便打印时显示 "Retail Product Cost"。

## SQL 代码

```
PROC SQL;
ALTER TABLE PRODUCTS
MODIFY PRODCOST LABEL="Retail Product Cost";
QUIT;
```

## SAS 日志结果

```
PROC SQL;
ALTER TABLE PRODUCTS
MODIFY PRODCOST LABEL="Retail Product Cost";
NOTE: Table WORK.PRODUCTS has been modified, with 5 columns.
QUIT;
NOTE: PROCEDURE SQL used:
real time 0.00 seconds
```

## 重命名列

SQL 过程提供了一种重命名表中列的 ANSI 方法。通过在 CREATE TABLE 语句中指定 SELECT 子句，您可以重命名列，尽管如果表中存在大量列，这可能会很繁琐。下一个示例说明了在 CREATE TABLE 语句的 SELECT 子句中用于将 PURCHASES 表中的 ITEM 列重命名为 ITEM_PURCHASED。如以下示例所示，您应避免在 CREATE TABLE 语句中指定与 FROM 子句中相同的表名。对目标表的递归引用可能导致数据完整性问题。

## SQL 代码

```
PROC SQL;
CREATE TABLE PURCHASES AS
SELECT CUSTNUM, ITEM AS ITEM_PURCHASED, UNITS, UNITCOST
FROM PURCHASES;
QUIT;
```

## SAS 日志结果

```
PROC SQL;
CREATE TABLE PURCHASES AS
SELECT CUSTNUM, ITEM AS ITEM_PURCHASED, UNITS, UNITCOST
FROM PURCHASES;
WARNING: This CREATE TABLE statement recursively references the
target table. A consequence of this is a possible data integrity
problem.
NOTE: Table WORK.PURCHASES created, with 7 rows and 4 columns.
QUIT;
NOTE: PROCEDURE SQL used (Total process time):
real time 0.41 seconds
cpu time 0.02 seconds
```

重命名表中列的另一种方法是在 SELECT 语句的 FROM 子句中使用 RENAME= SAS 数据集选项。假设您想将 PURCHASES 表中的 ITEM 重命名为 ITEM_PURCHASED。在下一个示例中，RENAME= SAS 数据集选项可以以以下两种方式之一指定，如下所示。这两种方法在语法上都是正确的。

## SQL 代码

```
PROC SQL;
SELECT *
FROM PURCHASES (RENAME=ITEM=ITEM_PURCHASED);
QUIT;
or
PROC SQL;
SELECT *
FROM PURCHASES (RENAME=(ITEM=ITEM_PURCHASED));
QUIT;
```

## SAS 日志结果

```
PROC SQL;
  SELECT *
  FROM PURCHASES (RENAME=ITEM=ITEM_PURCHASED);
  QUIT;
NOTE: PROCEDURE SQL used:
      real time           0.31 seconds
      cpu time            0.02 seconds
```

## 重命名表

SQL 过程不提供在 SAS 库中重命名表的标准 ANSI 方法。因此，DATASETS 过程是完成此相对简单任务的推荐方法。假设您想将 WORK 库中的 PRODUCTS 表重命名为 MANUFACTURED_PRODUCTS。

## SAS 代码

```
PROC DATASETS LIBRARY=WORK DETAILS;
  CHANGE PRODUCTS = MANUFACTURED_PRODUCTS;
QUIT;
```

## SAS 结果

| | 目录 |
|---|---|
| 库引用 | WORK |
| 引擎 | V9 |
| 物理名称 | C:\Users\KPL\AppData\Local\Temp\SAS Temporary Files\_TD3004_KPL-PC_ |
| 文件名 | C:\Users\KPL\AppData\Local\Temp\SAS Temporary Files\_TD3004_KPL-PC_ |

| # | 名称 | 成员类型 | 观测数或索引 | 变量数 | 标签 | 文件大小 | 上次修改 |
|---|---|---|---|---|---|---|---|
| 1 | CUSTOMERS | DATA | 18 | 3 | | 5120 | 01Sep13:20:09:10 |
| 2 | INVENTORY | DATA | 7 | 5 | | 5120 | 01Sep13:20:09:10 |
| 3 | INVOICE | DATA | 7 | 6 | | 5120 | 01Sep13:20:09:10 |
| 4 | MANUFACTURED_PRODUCTS | DATA | 10 | 5 | | 17408 | 01Sep13:20:09:10 |
| | MANUFACTURED_PRODUCTS | INDEX | 2 | | | 13312 | 01Sep13:20:09:10 |
| 5 | MANUFACTURERS | DATA | 6 | 4 | | 5120 | 01Sep13:20:09:10 |
| 6 | PURCHASES | DATA | 57 | 4 | | 5120 | 01Sep13:20:09:10 |

已使用各种新颖的方法来重命名表。下面所示的一种方法是使用带有 SELECT 查询的 CREATE TABLE 语句创建具有所需表名的新表，然后使用 DROP TABLE 语句删除旧表。但是，您应该意识到，这不是重命名表的高效方法。

## SQL 代码

```
PROC SQL;
CREATE TABLE MANUFACTURED_PRODUCTS AS
SELECT *
FROM PRODUCTS;
DROP TABLE PRODUCTS;
QUIT;
```

## 索引

在数据库系统中，索引是一种用于定位表中特定数据行的数据结构。索引使用关键字或其他标识符来搜索感兴趣的特定行。为了更好地理解什么是索引，想象一本书末尾的索引很有用。在最纯粹的形式中，书的索引包含按字母顺序列出的关键字，以及按升序显示的相应页码，如图 6.1 所示。索引通常可供使用，以便读者可以在书中跳转到不同的页面或位置。值得注意的是，为了使索引保持其固有价值，关键字和页码必须正确访问感兴趣的所需页面。读书的一种更传统方法是逐页顺序阅读。这些不同的方法通常分别称为直接访问与顺序访问。

## 图 6.1：书中的关键字索引

![](img/35fc29006f7296688c128c185681e324_244_0.png)

