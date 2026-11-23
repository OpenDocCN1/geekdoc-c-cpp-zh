

在下一个示例中，从PRODUCTS表中同时选择电话和软件产品。为了避免指定两个OR条件，指定了IN谓词。

## SQL 代码

```sql
PROC SQL;
SELECT PRODNAME,
       PRODTYPE,
       PRODCOST
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) IN ('PHONE', 'SOFTWARE');
QUIT;
```

## 结果

| 产品名称 | 产品类型 | 产品成本 |
|---|---|---|
| AnalogPhone | 电话 | $35.00 |
| DigitalPhone | 电话 | $175.00 |
| OfficePhone | 电话 | $130.00 |
| SpreadsheetSoftware | 软件 | $299.00 |
| DatabaseSoftware | 软件 | $399.00 |
| WordprocessorSoftware | 软件 | $299.00 |
| GraphicsSoftware | 软件 | $299.00 |

## 测试NULL或缺失值

IS NULL谓词是ANSI方法，用于通过评估列值是否缺失或为null来选择一行或多行（请参阅“缺失值和Null”部分）。下一个示例从INVENTORY表中选择库存缺货的产品。

## SQL 代码

```sql
PROC SQL;
SELECT PRODNUM,
       PRODQTY,
       INVENCST
FROM INVENTORY
WHERE INVENQTY IS NULL;
QUIT;
```

## SAS日志结果

```sql
PROC SQL;
SELECT PRODNUM,
       INVENQTY,
       INVENCST
FROM INVENTORY
WHERE INVENQTY IS NULL;
NOTE: No rows were selected.
NOTE: QUIT;
NOTE: Procedure SQL used:
      real time           0.05 seconds
```

下一个示例从INVENTORY表中选择当前库存中有货的产品。请注意，可以指定NOT IS NULL或IS NOT NULL谓词以产生相同的结果。

## SQL 代码

```sql
PROC SQL;
SELECT PRODNUM,
       INVENQTY,
       INVENCST
FROM INVENTORY
WHERE INVENQTY IS NOT NULL;
QUIT;
```

## 结果

| 产品编号 | 库存数量 | 库存成本 |
|---|---|---|
| 1110 | 20 | $45,000.00 |
| 1700 | 10 | $28,000.00 |
| 5001 | 5 | $1,000.00 |
| 5002 | 3 | $900.00 |
| 5003 | 10 | $2,000.00 |
| 5004 | 20 | $1,400.00 |
| 5001 | 2 | $1,200.00 |

IS MISSING谓词与IS NULL谓词的作用相同，用于选择包含缺失值（null）的一行或多行。唯一的区别是，指定IS NULL是表达该谓词的ANSI标准方式，而IS MISSING通常用于SAS。下一个示例将IS MISSING与NOT谓词结合使用，以从INVENTORY表中选择库存中有货的产品。

## SQL 代码

```sql
PROC SQL;
   SELECT PRODNUM,
          INVENQTY,
          INVENCST
   FROM INVENTORY
   WHERE INVENQTY IS NOT MISSING;
QUIT;
```

## 在字符串中查找模式（模式匹配%和_）

使用LIKE谓词在字符串表达式中构建特定搜索模式是一个简单的过程。%（百分号）充当通配符，代表任意数量的字符，包括大写或小写字符的任何组合。将LIKE谓词与%结合使用允许区分大小写的搜索，这是精通SQL的程序员用于在数据中查找模式的流行技术。

将LIKE运算符与%结合使用提供了通配符功能，可用于选择与特定模式匹配的表行。LIKE谓词区分大小写，应谨慎使用。要查找产品名称（PRODNAME）中第一个字符为大写字符“A”后跟任意数量字符的模式，请使用以下WHERE子句。

## SQL 代码

```sql
PROC SQL;
   SELECT PRODNAME
   FROM PRODUCTS
   WHERE PRODNAME LIKE 'A%';
QUIT;
```

## 结果

| 产品名称 |
| Analog Cell Phone |

下一个示例说明了通配符字符“%”在搜索单词之前和之后的用法，以选择名称中包含单词“Soft”的所有产品。结果输出包含“Software”等产品类型以及任何其他包含单词“Soft”的产品。

## SQL 代码

```sql
PROC SQL;
SELECT PRODNAME,
       PRODTYPE,
       PRODCOST
FROM PRODUCTS
WHERE PRODTYPE LIKE '%Soft%';
QUIT;
```

## 结果

| 产品名称 | 产品类型 | 产品成本 |
|---|---|---|
| SpreadsheetSoftware | 软件 | $299.00 |
| DatabaseSoftware | 软件 | $399.00 |
| WordprocessorSoftware | 软件 | $299.00 |
| GraphicsSoftware | 软件 | $299.00 |

在下一个示例中，LIKE谓词用于检查列是否存在尾随空格。通配符%后跟一个空格被指定为搜索参数。

## SQL 代码

```sql
PROC SQL;
SELECT PRODNAME
FROM PRODUCTS
WHERE PRODNAME LIKE '% ';
QUIT;
```

## 结果

| 产品名称 |
|---|
| DreamWorkstation |
| BusinessWorkstation |
| TravelLaptop |
| AnalogPhone |
| DigitalPhone |
| OfficePhone |
| SpreadsheetSoftware |
| DatabaseSoftware |
| WordprocessorSoftware |
| GraphicsSoftware |

当需要搜索特定数量字符的模式时，使用带下划线（_）的LIKE谓词提供了一种逐字符模式匹配的方法。因此，特定位置中的单个下划线（_）仅作为该位置的通配符占位符。两个连续下划线（__）作为这两个位置的通配符占位符。三个连续下划线作为这三个位置的通配符占位符。以此类推。在下一个示例中，用于搜索产品类型的第一个位置包含字符“P”，接下来的五个位置（由五个下划线表示）充当任何值的占位符。

## SQL 代码

```sql
PROC SQL;
SELECT PRODNAME,
       PRODTYPE,
       PRODCOST
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) LIKE 'P____';
QUIT;
```

## 结果

| 产品名称 | 产品类型 | 产品成本 |
|---|---|---|
| AnalogPhone | 电话 | $35.00 |
| DigitalPhone | 电话 | $175.00 |
| OfficePhone | 电话 | $130.00 |

下一个示例说明了产品名称（PRODNAME）的模式搜索，其中前三个位置表示为通配符；第四个位置包含小写字符“a”，后跟大写或小写字符的任何组合。

## SQL 代码

```sql
PROC SQL;
SELECT PRODNAME
FROM PRODUCTS
WHERE PRODNAME LIKE '__a%';
QUIT;
```

## 结果

| 产品名称 |
|---|
| Dream Machine |
| Database Software |

## 测试值的存在性

EXISTS谓词用于测试一组值的存在性。在下一个示例中，子查询用于检查CUSTOMERS表中是否存在从PURCHASES表有购买的客户。关于子查询的更多细节将在第7章，“编写复杂查询”中介绍。

## SQL 代码

```sql
PROC SQL;
SELECT CUSTOMNUM,
       CUSTOMNAME,
       CUSTCITY
FROM CUSTOMERS C
WHERE EXISTS
(SELECT *
 FROM PURCHASES P
 WHERE C.CUSTNUM = P.CUSTNUM);
QUIT;
```

## 结果

| 客户编号 | 客户名称 | 客户所在城市 |
|---|---|---|
| 101 | La Mesa Computer Land | La Mesa |
| 201 | Vista Tech Center | Vista |
| 301 | Coronado Internet Zone | Coronado |
| 401 | La Jolla Computing | La Jolla |
| 501 | Alpine Technical Center | Alpine |
| 701 | San Diego Byte Store | San Diego |
| 801 | Jamul Hardware & Software | Jamul |
| 901 | Del Mar Tech Center | Del Mar |
| 1001 | Lakeside Software Center | Lakeside |
| 1101 | Bonsall Network Store | Bonsali |
| 1201 | Rancho Santa Fe Tech | Rancho Santa Fe |
| 1301 | Spring Valley Byte Center | Spring Valley |
| 1401 | Poway Central | Poway |
| 1601 | Fairbanks Tech USA | Fairbanks Ranch |
| 1701 | Blossom Valley Tech | Blossom Valley |
| 1801 | Chula Vista Networks | |

## 字典表

SAS生成并维护关于SAS库、数据集、目录、索引、宏、系统选项、标题、视图和其他内容的宝贵运行时信息（元数据），这些信息存储在一组名为*字典表*的只读表中。尽管被称为表，字典表根本不是真正的表。字典表及其内容允许轻松访问和监控SAS会话的活动。信息会自动生成，表内容在SAS会话开始时即可用。

## 表2.1：可用的字典表及其内容

| 字典表名称 | 内容 |
| :--- | :--- |
| DICTIONARY.CATALOGS | SAS目录 |
| DICTIONARY.COLUMNS | 数据集列和属性 |
| DICTIONARY.EXTFILES | 已分配的fileref和外部物理路径 |
| DICTIONARY.INDEXES | 数据集索引 |
| DICTIONARY.MACROS | 全局和自动宏变量 |
| DICTIONARY.MEMBERS | SAS数据集和其他成员类型 |
| DICTIONARY.OPTIONS | 当前SAS系统选项设置 |
| DICTIONARY.TABLES | SAS数据集和视图 |
| DICTIONARY.TITLES | 标题和脚注定义 |
| DICTIONARY.VIEWS | SAS数据视图 |

## 字典表和元数据

SAS收集并填充关于SAS库、数据集（表）、目录、索引、宏、系统选项、标题、视图以及一组其他名为*字典表*的只读表的宝贵信息（“元数据”或关于数据的数据）。字典表通过提供当前SAS会话的SAS数据库和应用程序的系统相关信息来服务于特殊目的。当针对字典表请求查询时，SAS会在运行时自动启动发现过程以收集与该表相关的信息。SAS会话启动后，任何时候都可以使用这些信息。

早期版本的SAS软件拥有22个字典表和SASHELP视图，而SAS 9.2中有29个“已知”字典表和SASHELP视图，SAS 9.3中有30个“已知”字典表和SASHELP视图，下面列出了每个DICTIONARY表和SASHELP视图的名称。

