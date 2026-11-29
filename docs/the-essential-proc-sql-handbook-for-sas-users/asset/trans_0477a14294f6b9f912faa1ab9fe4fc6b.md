
## SQL 直通功能 SELECT 语句

如果你使用的是 SQL 直通功能，语法会略有变化。直通功能包含一个外层 SELECT 语句，用于控制从数据库返回的结果中，哪些列和行可在 SAS 会话中使用或报告。外层 SELECT 语句中包含的子句和选项特定于 PROC SQL。

内层 SELECT 语句会直接传递给关系数据库进行处理。内层 SELECT 语句中包含的子句和选项特定于所连接的关系数据库管理系统（RDBMS）。

*一般形式：*

```sql
PROC SQL;
CONNECT TO dbms-name <AS alias>
    (dbms-argument = value
     <dbms-argument=value ...>);

SELECT clause
FROM CONNECTION TO
    dbms-name | alias
(SELECT clause
 FROM <owner>.table <alias>
     <JOIN operator>
     <owner>.table <alias>
     <optional inner SELECT statement clauses>)
    <optional outer SELECT statement clauses>;

DISCONNECT FROM dbms-name | alias;
<QUIT>;
```

**提示：** 内层 SELECT 语句会直接传递给数据库进行处理。因此，它们可能包含 SAS 中不可用的子句，语法也可能不同。详情请参阅你的 RDBMS SQL 文档。

内层和外层 SELECT 语句都可以包含可选子句，例如 WHERE、GROUP BY 和 ORDER BY。外层 SELECT 语句中的可选子句放在内层 SELECT 语句的右括号之后。

下一个示例基于上一个示例中的 SQL 查询。这里显示的内层 SELECT 语句与前面“SELECT 语句”一节中的第三个示例几乎相同。不过，Oracle 专用的 SQL 语言使用关键字 avg 而不是 mean 来计算一列值的平均值。外层 SELECT 子句上的星号会使 SAS 报告执行内层 SELECT 语句后从数据库表返回的所有列。由于外层 SELECT 语句缺少 WHERE 子句，内层 SELECT 语句返回的所有行都会包含在报告中。外层 SELECT 语句中的 ORDER BY 子句由 SAS 在从数据库检索行之后处理。

```sql
PROC SQL;

CONNECT TO ORACLE
(user=scott password=tiger path=master);

SELECT    *
FROM      CONNECTION TO ORACLE

(SELECT   currency "Currency", avg(exchrate) "Average",
          max(exchrate) "Maximum", min(exchrate) "Minimum"
 FROM     bluesky.currency
 WHERE    currency IN ('CAD','GBP','DEM')
 GROUP BY currency
)
ORDER BY currency;

DISCONNECT FROM ORACLE;

QUIT;
```

## SELECT 和 FROM 子句

- SELECT
- INTO
- FROM
- ON
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- USING

一般形式：

```sql
SELECT        <DISTINCT> * | <table qualifier>.<column | expression
              <AS alias> <column-modifier> | constant
              , ...>

FROM          <libref>.<table <alias> <JOIN operator> <libref>.<table
              <alias> , ...>
```

**注意：** 只有在 SELECT 子句中显式命名列时，才能使用列修饰符。如果在 SELECT 子句中使用表示所有列的星号，则无法使用列修饰符。

SELECT 子句包含一个或多个要从表中检索的数据值列的列表。算术、统计和字符函数可以应用于任何列。关于函数用法的讨论见第4章“函数”。

FROM 子句标识包含 SELECT 子句中列出的列的表或多个表。每个 SELECT 语句都必须包含这两个子句，才能从表或数据集生成结果集或报告。下一个示例包含一个查询，该查询在 SELECT 子句中指定产品代码（procode）、订单日期（ord_date）、数量以及总销售价格（totsale）列。尽管表中还有其他列，生成的报告仅包含 orders 表中的这些列。请注意，报告中列的顺序与 SELECT 子句中的列顺序一致。

**提示：** 仅当 SELECT 语句中包含 ON 子句时，才会将连接运算符添加到 FROM 子句中。有关 ON 子句的信息见本章后面部分。

此查询中添加了 WHERE 子句，以限制报告的行数。本章后面将详细介绍 WHERE 子句。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT prodcode, ord_date, quantity, totsale
FROM bluesky.orders
WHERE ord_date > '01JUL2004'd;
```

| 产品代码 | 订单日期 | 数量 | 总销售额 |
|---|---|---|---|
| 500168 | 20JUL04 | 335 | 11390 |
| 100601 | 23JUL04 | 590 | 15487.5 |
| 400102 | 23JUL04 | 1500 | 82500 |
| 400178 | 23JUL04 | 10 | 657.5 |
| 500116 | 23JUL04 | 400 | 13600 |

**提示：** 也可以在 SELECT 子句中指定字符值和数值。例如，如果需要分隔文件，可以在输出文件中的每一列后面添加逗号。也可以添加常量值，包括数值和字符：

```sql
PROC SQL;
SELECT "Bluesky Publishing Company" ,
".", 2004 , "." ,
ord_date , "." , totsale
FROM bluesky.orders;
```

或者，可以通过在 SELECT 关键字后指定星号（*）来检索表中的所有列，如下例所示。

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT *
FROM bluesky.orders
WHERE ord_date > '01JUL2004'd;
```

| 产品代码 | 订单日期 | 数量 | 总销售额 | 货币 | 代码 | 客户编号 | 发票 |
|---|---|---|---|---|---|---|---|
| 500168 | 20JUL04 | 335 | 11390 | AUD | EXP | 5005 | 040720-01 |
| 100601 | 23JUL04 | 590 | 15487.5 | EUR | EXP | 3007 | 041223-01 |
| 400102 | 23JUL04 | 1500 | 82500 | AUD | EXP | 5005 | 041223-02 |
| 400178 | 23JUL04 | 10 | 657.5 | EUR | EXP | 6090 | 041223-03 |
| 500116 | 23JUL04 | 400 | 13600 | EUR | EXP | 7008 | 041223-04 |

**提示：** 在 SELECT 子句中使用星号选项时，无法为表列指定别名、标签和格式。但是，创建表时与每一列关联的标签和格式将会应用。有关创建表的更多信息，请参见第5章“使用两个或多个表”。

### SELECT 子句

![](img/7f8c1489153dfbbd285318e55a852e80_65_0.png)

*一般形式：*

```sql
SELECT         <DISTINCT> * | <table qualifier>column | expression
               <AS alias> <column-modifier> | constant
               <, ...>
```

SELECT 子句控制传递给结果集的列或表达式。SELECT 子句有多个可用选项。如果将 DISTINCT 关键字添加到 SELECT 子句，它只报告子句中包含的列的唯一值。其处理方式与带 NODUP 选项的 PROC SORT 语句相同。以下代码中的 SELECT 语句生成 Bluesky Publishing Company 的 orders 表中唯一订单日期（ord_date）的报告。

**提示：** PROC SORT 的 NODUP 和 NODUPKEY 选项与 DISTINCT 关键字的工作方式相同。本节包含有关每个推荐用法的讨论。

```sql
LIBNAME    bluesky "C:\mydata\bluesky bookstore\";

SELECT     DISTINCT ord_date
FROM       bluesky.orders
WHERE      ord_date > '01JUL2004'd;
```

| 订单日期 |
|---|
| 20JUL04 |
| 23JUL04 |

如果将多个不同的列或表达式与 DISTINCT 关键字一起包含，则报告将显示列或表达式的所有唯一组合。请注意，下面示例中显示的输出包含 2004 年 7 月 23 日的多个条目。但是，此日期的每个条目都与不同的客户编号关联，从而使订单日期和客户编号的组合是唯一的。

```sql
LIBNAME    bluesky "C:\mydata\bluesky bookstore\";

SELECT     DISTINCT ord_date, clientno
FROM       bluesky.orders
WHERE      ord_date > '01JUL2004'd;
```

| 订单日期 | 客户编号 |
|---|---|
| 20JUL04 | 5005 |
| 23JUL04 | 3007 |
| 23JUL04 | 5005 |
| 23JUL04 | 6090 |
| 23JUL04 | 7008 |
