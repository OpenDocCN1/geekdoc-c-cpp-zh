

| 列 | 类型 | 标签 |
|---|---|---|
| dataname | char(170) | label='数据表示名称' |
| encoding | char(256) | label='数据编码' |
| audit | char(3) | label='审计跟踪有效' |
| audit_before | char(3) | label='审计前镜像' |
| audit_admin | char(3) | label='审计管理员镜像' |
| audit_error | char(3) | label='审计错误镜像' |
| audit_data | char(3) | label='审计数据镜像' |

## SAS 帮助视图

```
title "SASHELP.VTABLE";
create view sashelp.vtable as
select *
from dictionary.tables;
```

## 表约束条件——SAS 9 版本新增

### 表描述

| 列 | 类型 | 标签 |
|---|---|---|
| table_catalog | char(8) | label='库名' |
| table_schema | char(8) | label='表模式' |
| table_name | char(32) | label='表' |
| constraint_catalog | char(32) | label='约束目录' |
| constraint_schema | char(8) | label='约束模式' |
| constraint_name | char(32) | label='约束名称' |
| constraint_type | char(8) | label='约束类型' |
| is_deferrable | char(1) | label='是否可延迟？' |
| initially_deferred | char(1) | label='初始是否延迟？' |

## SAS 帮助视图

```
title "SASHELP.VTABCON";
create view sashelp.vtabcon as
select *
from dictionary.table_constraints;
```

## 标题

### 表描述

| 列 | 类型 | 标签 |
|---|---|---|
| type | char(1) | label='标题位置' |
| number | num | label='标题编号' |
| text | char(256) | label='标题文本' |

## SAS 帮助视图

```
TITLE "SASHELP.VTITLE";
CREATE VIEW sashelp.vtitle AS
SELECT *
FROM dictionary.titles;
```

## 视图

### 表描述

| 列 | 类型 | 标签 |
|---|---|---|
| libname | char(8) | label="库名称" |
| memname | char(32) | label="成员名称" |
| memtype | char(8) | label="成员类型" |
| engine | char(8) | label="引擎名称" |

## SAS 帮助视图

```
TITLE "SASHELP.VVIEW";
CREATE VIEW sashelp.vview AS
SELECT *
FROM dictionary.views;
```

## 附录 C

### 数据库用户信息

### SQL 直通设施

SQL 直通设施允许通过熟悉的 SAS 接口访问数据库管理系统 (DBMS) 的强大功能。PROC SQL 语句被提交给 DBMS，查询驻留在数据库中的表。除了查询外，SQL 直通设施还可用于创建或修改数据库中的表和索引。还可以从 PROC SQL 发出数据库特定语句。

要使用直通设施，请在通过 PROC SQL 语句调用 SQL 过程后发出 CONNECT 语句。CONNECT 语句建立与数据库的通信，使后续 SQL 语句能够引用该数据库中的表和视图。

### CONNECT 语句

通用形式：

```
CONNECT TO dbms-name <AS alias>
            <connect-statement-arguments>
            <database-connection-arguments>>;
```

每当在 SAS 会话中遇到 CONNECT TO 语句时，都会建立会话与指定数据库之间的通信。单个 SAS 会话可以支持到一个或多个数据库的多个连接，这些数据库可以驻留在本地或远程。每个连接都被分配一个别名，用于在后续 SQL 语句中指定所需的数据库连接。

**提示：** 如果未指定别名，则应用对应于 DBMS 名称的默认别名（例如，ORACLE 或 SYBASE）。当在单个 SAS 会话中建立多个同时连接时，必须为每个连接指定别名。在这种情况下，默认别名仍可用于多个连接中的一个。不过，为了清晰起见，尤其是当处理到同一数据库的多个连接时，我建议在每个数据库连接中都指定别名。

在下一个示例中，使用 CONNECT TO 语句建立与 ORACLE 数据库的连接。外部查询返回从内部 SELECT 语句检索的所有行，该内部 SELECT 语句在数据库的 stock 表上执行。ORDER BY 子句在内部 SELECT 语句的闭合括号之后添加到外部 SELECT 语句中。类似地，还可以将 WHERE 和 GROUP BY 等额外可选子句添加到外部 SELECT 语句中。

```sql
PROC SQL;
CONNECT TO ORACLE AS orablue
   (user=scott password=tiger path=master);

SELECT *
FROM CONNECTION TO orablue
   (SELECT *
    FROM bluesky.stock
   )
ORDER BY title;

DISCONNECT FROM orablue;
```

**提示：** 可以将 ORDER BY、WHERE 和 GROUP BY 等可选子句添加到内部和外部 SELECT 语句中。

### EXECUTE 语句

*通用形式：*

```
EXECUTE (DBMS-specific-SQL-statement) BY dbms-name|alias
```

除 SELECT 以外的语句通过 EXECUTE 语句直接发出到 DBMS。EXECUTE 语句中包含的所有语句都使用数据库特定的 SQL 选项和语法编写。EXECUTE SQL 语句的处理完全由数据库处理。

EXECUTE 语句限于单个 SQL 语句，例如 SELECT、UPDATE 或 GRANT。在向现有表中输入新数据行时，每个 INSERT 语句都需要一个单独的 EXECUTE 语句。

**提示：** EXECUTE 语句提供了从 SAS 会话直接向数据库提交数据库特定 SQL 语句的能力。

### DISCONNECT 语句

*通用形式：*

```
DISCONNECT FROM <dbms-name | alias>
```

发出 DISCONNECT 语句以断开与数据库的连接。如果有多个数据库连接处于活动状态，则必须包含在 CONNECT 语句上分配的数据库别名，否则所有数据库连接都将被终止。

### SAS/ACCESS LIBNAME 语句

从 SAS 版本 8 开始，LIBNAME 语句可用于指定与 DBMS 或传统 SAS 库的连接。建立与数据库连接所需的参数被添加到 LIBNAME 语句或 USING 子句中。

通用形式：

```
LIBNAME libref dbms-name
            <connect-statement-arguments>
            <database-connection-arguments>>;
```

LIBNAME 语句将 libref 与数据库关联，并允许后续 SQL 语句针对该数据库进行操作。建立 SAS 会话与指定数据库之间通信所需的连接参数可以包含在 LIBNAME 语句中。

单个 SAS 会话可以支持多个 LIBNAME 语句，每个语句指定到驻留在本地或远程的数据库的连接。单个 SAS 会话中可以建立到同一数据库的多个连接，也可以建立到不同数据库的连接。

**提示：** LIBNAME 语句将 libref 与数据库关联，除非使用 LIBNAME libref CLEAR 语句清除，否则它在整个 SAS 会话期间保持活动状态。默认情况下，在执行 LIBNAME 语句时建立到 DBMS 的连接。如果设置了 DEFER=YES 选项，则当 SQL 语句包含 libref 和 DBMS 中的表时，才建立到数据库的连接。

遇到 CONNECT 语句时建立数据库连接。当遇到另一个 CONNECT 语句或发出 DISCONNECT 语句时，连接会自动关闭。

在下一个示例中，使用 LIBNAME 语句建立与 ORACLE 数据库的连接。无需像前一个示例中所示那样使用外部和内部查询。相反，SELECT 语句仅通过使用分配给数据库的 libref 作为两级名称的一部分，就在 ORACLE 数据库的 stock 表上执行。

```
LIBNAME orablue ORACLE
user=scott password=tiger path=master schema=bluesky;
```

```
PROC SQL;
SELECT *
FROM orablue.stock;
```

**警告：** 如果程序包含带有用户 ID 和密码的 CONNECT 或 LIBNAME 语句，能够访问您的 SAS 软件程序的人可能会连接到您的数据库。有一些操作系统和/或数据库会检查提交程序的个人用户 ID；然而，许多并不如此。应采用操作系统安全措施，以确保只有授权个人才能访问或提交您的 SAS 软件程序。

### 选定的连接选项

CONNECT 和 LIBNAME 语句有几种可用于处理数据库连接的选项。大多数选项可用于任一语句；然而，有些选项仅可用于 LIBNAME 语句。此外，并非所有数据库连接都支持或使用相同的选项。

您可以在 Base SAS 文档中找到有关 LIBNAME 和 CONNECT 语句所有可用选项的完整讨论。此处包含了特别重要的选项以供参考。

本附录的后续章节介绍了适用于几种常用数据库系统的重要特定连接选项。下面讨论的每个选项都可以添加到 CONNECT 或 LIBNAME 语句中。下表总结了每个选项的可用性。

| 选项 | CONNECT 语句 | LIBNAME 语句 | 不支持的数据库 |
|---|---|---|---|
| DBPROMPT | √ | √ | DB2 z/OS, OLE DB |
| DEFER | √ | √ | DB2 z/OS, OLE DB |
| READBUFF | √ | √ |  |
| DBCOMMIT |  | √ | DB2 z/OS, Teradata, Informix |
| DB_CREATE_TABLE_OPTS |  | √ |  |
| SCHEMA |  | √ | DB2 OS/390 |
| PRESERVE_COL_NAMES |  | √ | Teradata, Sybase |
| PRESERVE_TAB_NAMES |  | √ | Teradata, Sybase |
| PRESERVE_NAMES |  | √ | Teradata, Sybase |

有关 LIBNAME 和 CONNECT 语句所有可用选项的完整讨论，请参见 SAS 文档。

