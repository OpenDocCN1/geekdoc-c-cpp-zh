

| 用户名 |
|---|
| ADAMS |
| BLAKE |
| CLARK |
| CTXSYS |
| DBSNMP |
| JONES |
| KATHY |
| MDSYS |
| MTSSYS |
| ORDPLUGINS |
| ORDSYS |
| OUTLN |
| SCOTT |
| SYS |
| SYSTEM |

**提示：** 对数据库中的表发出 SELECT 语句不需要使用 EXECUTE 语句。而是使用 `*SELECT... FROM CONNECTION TO*` 数据库别名来查询数据字典表。`*CREATE TABLE AS SELECT ... FROM CONNECTION TO*` 数据库别名也可用于捕获这些表中包含的信息。

## 数据库权限

### 用户创建和权限

可以使用 SQL Pass-Through Facility 的 EXECUTE 语句创建用户并为其分配权限。通过 EXECUTE 语句发出的所有语句都受数据库安全规则约束。

**提示：** GRANT 语句在 PROC SQL 中不受支持。必须通过 EXECUTE 语句将其提交给数据库。

在下一个示例中，由 `*system*` 用户发出 CREATE 和 GRANT 语句，创建一个新用户 `*taylor*`，并赋予其基本连接权限。以 `*scott*` 用户身份建立一个新的数据库连接，并授予新用户访问 Scott 其中一个表的 SELECT 权限。最后，以新用户身份建立连接，并对 `*emp*` 表执行查询。

```
PROC SQL;

CONNECT to oracle as orablue
        (user=system password=manager path=master);
EXECUTE  (create user taylor identified by tim) by orablue;
EXECUTE  (grant connect, resource to taylor) by orablue;


CONNECT to oracle as ora_scott
        (user=scott password=tiger path=master);
EXECUTE  (grant select on emp to taylor) by ora_scott;


CONNECT to oracle as ora_taylor
        (user=taylor password=tim path=bluesky);

SELECT   *
FROM     connection to ora_taylor
         (SELECT  *
          FROM    scott.emp);

DISCONNECT from orablue;
```

**提示：** 在使用 SQL Pass-Through Facility 时，对象模式（object schema）作为内部 SELECT 语句 FROM 子句中的表限定符进行指定。

使用 SAS/ACCESS LIBNAME 语句时，除非在连接参数中添加 SCHEMA 选项，否则访问的是该用户的默认模式中的对象。

每遇到一个 CONNECT 语句，都会执行一个隐含的 DISCONNECT 语句，关闭到数据库的所有打开的连接。如果遇到类似以下内容的错误消息，请重新发出 CONNECT 语句。

### SAS 日志：

```
70   PROC SQL;
71   EXECUTE(grant select on scott.emp to taylor) by orablue;
ERROR: The ORABLUE engine cannot be found.
ERROR: A connection to the orablue DBMS is not currently
        supported, or is not installed at your site.
```

**提示：** 使用 SQL Pass-Through Facility 时，在 CONNECT 语句后添加 `%PUT &SQLXMSG;` 可以查看在连接尝试失败时返回的更详细的错误消息。

在下一个示例中，向名为 `*northwind*` 的 Microsoft SQL Server 数据库中添加了一个新用户，随后授予该用户访问数据库的权限。然后对 sysusers 表发出 SELECT 语句，以确认新用户已添加到数据库中。请注意，EXECUTE 语句括号中的 SQL 语句与上一个示例中的有很大不同。

```
PROC SQL;

CONNECT to ODBC as sqlsrvr
        (datasrc='bluesky' user=kathy password=kathy);
EXECUTE   (exec sp_addlogin 'wayne', 'john', 'bluesky' ) by sqlsrvr;
EXECUTE   (exec sp_grantdbaccess 'wayne') by sqlsrvr;

SELECT    *
FROM      connection to sqlsrvr
          (SELECT name
           FROM sysusers)
ORDER BY  name;

DISCONNECT from sqlsrvr;
```

**提示：** EXECUTE 语句括号中的所有 SQL 语句都是数据库特定的，用户必须具有执行该语句所需的权限。

## PROC SQL 与 ANSI SQL 92

### ANSI 标准命名约定

ANSI 标准在任何情况下都保留关键字，而 PROC SQL 仅完全保留 CASE 关键字。下表总结了 ANSI 标准下保留的关键字。在 DBMS 中创建表时，这些关键字都不能用作表名或列名。

|   |   |   |
|---|---|---|
| AS | INNER | RIGHT |
| CASE | INTERSECT | UNION |
| EXCEPT | JOIN | USER |
| FROM | LEFT | WHEN |
| FULL | ON | WHERE |
| GROUP | ORDER |   |
| HAVING | OUTER |   |

**提示：** DQUOTE=ANSI 选项允许对数据库中存在的非 SAS 允许列名和表名进行字面解释。双引号字符串内允许所有字符。或者，可以使用 RENAME 选项临时重命名违规的列或表。

### ANSI 标准数据类型

SAS 支持以下表中列出的所有 ANSI 标准数据类型。

|   |   |   |
|---|---|---|
| Bit | Integer | Time |
| Character | Interval | Varbit |
| Date | Numeric | Varchar |
| Decimal | Real |   |
| Double Precision | Smallint |   |
| Float | Timestamp |   |

### SELECT 语句

当使用 SAS/ACCESS LIBNAME 语句连接数据库时，PROC SQL SELECT 语句的写法与对存储在原生 SAS 库中的表发出 SELECT 语句的方式相同。在使用 SQL Pass-Through Facility 时，请记住内部的 SELECT 语句会传递给数据库进行处理，并且必须使用数据库特定的 SQL 编写。外部的 SELECT 语句由 SAS 处理。

### 空值或缺失值

当用于 WHERE 子句中的列存在空值或缺失值时，结果可能会因由 SAS 还是 DBMS 处理该子句而有所不同。ANSI 兼容的 SQL 采用三值逻辑，即包含 NULL 值的比较具有特殊处理规则。任何与 NULL 值比较的值都评估为 NULL。

PROC SQL 遵循 SAS 系统处理缺失值的约定：当数值型 NULL 值与非 NULL 数字比较时，NULL 值小于所有非 NULL 值；当字符型 NULL 值与非 NULL 字符比较时，字符型 NULL 值被视为空格字符串。

下方讨论的 DIRECT_SQL_LIBNAME 选项可用于将处理工作定向到 SAS 或 DBMS（任选其一）。

> **提示：** 在传递给 DBMS 的查询中，必须使用 IS NULL 和 IS NOT NULL 运算符代替 IS MISSING 和 IS NOT MISSING。

### 处理

### 排序

在升序排序中，空值或缺失值始终包含在列表的开头；在降序排序中，空值或缺失值始终包含在排序结果的末尾。如果使用 SQL Pass-Through 设施，排序过程中对空值或缺失值的处理取决于 DBMS。空值可能放置在排序结果的开头或末尾。

### 函数和运算符

SQL 过程允许在 WHERE、HAVING 和 SELECT 子句中使用几个非 ANSI 标准的 SAS 函数和运算符。以下列表总结了 SAS 和 ANSI 函数及运算符之间的差异和限制：

- 近似匹配运算符（=*）、CONTAINS 和 SAS 幂运算符（**）不是 ANSI 标准的一部分。
- 在 ANSI 标准中，使用 <> 运算符而非 NE 或 != 来表示“不等于”（NOT EQUAL）。
- SQL 过程支持不属于 ANSI 标准的汇总函数。
- 自动重新合并汇总函数在 ANSI 标准中不可用。

**提示：** 数组函数以及 DIF 和 LAG 函数不受 PROC SQL 支持。关于 PROC SQL 中单变量函数和汇总函数的完整讨论，请参阅第 4 章“函数”。

以下表格总结了属于 ANSI SQL 92 标准的函数和运算符。列出的每个 ANSI 元素均受 Oracle、DB2、SQL Server 和 Sybase 支持。每个表格中还包括在 PROC SQL 中可用的 ANSI 元素的附加或替代形式。

| ANSI 函数 | 在 PROC SQL 中可用 |
|---|---|
| AVG | AVG, MEAN |
| BIT_LENGTH |  |
| CHARACTER_LENGTH | LENGTH |
| CONVERT |  |
| COUNT | N, COUNT, FREQ |
| EXTRACT | 类似于 SAS 日期和时间函数 |
| LOWER | √ |
| UPPER | √ |
| MAX | √ |
| MIN | √ |
| OCTET_LENGTH |  |
| POSITION | SCAN |
| SUBSTRING | SUBSTR, SUBSTRN ¹ |
| SUM | √ |
| TABLE_NAME |  |
| TABLE_SCHEMA |  |
| TRIM | TRIM, LEFT |
| TRANSLATE |  |

¹ SAS 版本 9。

