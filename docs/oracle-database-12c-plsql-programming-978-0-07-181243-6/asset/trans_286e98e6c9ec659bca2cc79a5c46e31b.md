

```
9 FROM item i
10 OFFSET cv_offset ROWS FETCH FIRST cv_size ROWS ONLY;
11 BEGIN
12 NULL;
13 END;
14 /
```

第 10 行使用 cv_offset 和 cv_size 游标参数设置 top-n 查询限制。第 12 行在执行块中提供一条语句，从而引发解析错误。该块无法解析，引发异常，并随以下错误堆栈断开与活动会话的连接：

```
ERROR:
ORA-03114: not connected to ORACLE
DECLARE
*
ERROR at line 1:
ORA-03113: end-of-file on communication channel
Process ID: 4148
Session ID: 31 Serial number: 3187
```

此类异常是未处理的异常。这类异常通常不会长期存在。此类错误让我印象深刻，认为 Oracle 会适时修复它。当然，也有可能它仅仅被记录为一种限制。无论如何，在本书出版时，它应该已经得到解决。

## 面向 MySQL 应用程序的 Oracle 数据库驱动程序

Oracle Database 12c 为 MySQL 应用程序提供了一个数据库驱动程序。它是 MySQL 5.5 客户端库的即插即用替代品。它使得基于利用 MySQL C API 的语言（如 PHP、Ruby、Perl 和 Python）构建的应用程序和工具得以实现。其优势在于，用户可以将其 MySQL 应用程序同时用于 MySQL 和 Oracle 数据库。这提高了这些脚本语言解决方案的跨平台可移植性。

## SQL CROSS APPLY、OUTER APPLY 和 LATERAL

APPLY SQL 语法允许你为查询外部表表达式返回的每一行调用表值函数。连接将表值函数视为右操作数，将外部表表达式视为左操作数。连接针对左侧的每一行评估右侧的每一行，并将结果合并为最终结果集。

此类操作有两种变体。CROSS APPLY 执行内连接的一种变体。它返回 CROSS APPLY 操作左侧表或表集中的行，这些行与左侧匹配的行在右侧内联视图的 WHERE 子句中被发现匹配。

以下示例实现了 CROSS APPLY 连接：

```
SQL> SELECT i.item_title
2 FROM item i CROSS APPLY
3 (SELECT *
4 FROM rental_item ri
5 WHERE i.item_id = ri.item_id
6 OFFSET 0 ROWS FETCH FIRST 1 ROWS ONLY);
```

OUTER APPLY 是左连接操作的一种变体。OUTER APPLY 用于在表或连接表集与内联视图之间创建外连接。内联视图必须包含一个 WHERE 子句，以解析左侧结果集与右侧内联视图之间的关系。连接左侧表的所有行都将返回，并附带来自集合的匹配结果或 null 值。

以下示例实现了 OUTER APPLY 连接：

```
SQL> SELECT i.item_title
  2  FROM item i OUTER APPLY
  3         (SELECT *
  4          FROM rental_item ri
  5          WHERE i.item_id = ri.item_id
  6          OFFSET 0 ROWS FETCH FIRST 1 ROWS ONLY );
```

LATERAL 子句将子查询指定为横向内联视图。你可以在查询的 FROM 子句中指定出现在横向内联视图左侧的表。使用横向内联视图时会遇到一些限制，例如：

- 不能使用 PIVOT 子句、UNPIVOT 子句或表引用子句。
- 当横向内联视图包含查询分区子句并出现在连接子句右侧时，不能使用左侧相关性。
- 不能在横向视图中对右外连接或全外连接中的第一个表使用左侧相关性。

LATERAL 子句是 ANSI SQL 标准的一部分，扩展了 Oracle 的内联视图语法。虽然以下查询可以轻松重写为 INNER JOIN，但它演示了 Oracle Database 12c 的 LATERAL 子句所修复的限制：

```
SQL> SELECT *
  2  FROM contact c CROSS JOIN
  3         (SELECT *
  4          FROM member m
  5          WHERE c.member_id = m.member_id );
```

前面的查询尝试编写包含相关子查询的内联视图。它生成以下错误消息：

```
WHERE c.member_id = m.member_id
*
ERROR at line 5:
ORA-00904: "C"."MEMBER_ID": invalid identifier
```

该错误意味着无法找到 contact 表的别名 c。内联视图无法找到表的别名，因为在 FROM 子句完全解析之前该别名不可用。这就是 Oracle 引发无效标识符错误的原因（如果你对标识符不熟悉，请查看第 4 章了解详细信息）。CROSS APPLY 或 OUTER APPLY 连接操作也可能出现同类错误。LATERAL 子句允许内联视图解析 CROSS JOIN 操作左侧的表。它通过单独解析 LATERAL 关键字之前的所有内容来实现这一点。将解析操作分为两部分，使得 LATERAL 关键字右侧的内联视图能够解析标识符。这意味着内联视图现在可以包含相关行为，如下所示：

```
SQL> SELECT *
  2  FROM        contact c CROSS JOIN
  3               LATERAL(SELECT *
  4                       FROM        member m
  5                       WHERE       c.member_id = m.member_id);
```

第 3 行的 LATERAL 关键字允许子查询查找 CROSS JOIN 操作左侧的任何表。当未解析的标识符在右侧时，它不起作用，因为横向操作的操作顺序是从左到右。

## 继承 CURRENT_USER 视图

在 Oracle Database 12c 之前，视图始终表现得像定义者权限单元。定义者权限是函数、过程、包和类型的默认权限。虽然由于它是默认值而非必需，但在定义存储程序单元时，你会使用 AUTHID DEFINER 子句。

Oracle Database 12c 增加了定义视图行为权限的功能。默认行为是 BEQUEATH DEFINER，它对存储程序单元的行为类似于 AUTHID DEFINER。你可以通过创建具有 BEQUEATH CURRENT_USER 权限的视图来覆盖默认权限。

## 复习部分

本节介绍了 Oracle Database 12c 新 SQL 功能的以下要点：

- Oracle Database 12c 不再仅仅在 LIBRARY 路径语句中引用环境变量，还允许你使用虚拟 DIRECTORY。
- Oracle Database 12c 允许你定义显式和隐式的有效时间（VT）维度，以改进 DBA 的闪回控制。
- Oracle Database 12c 扩展了 LEFT OUTER JOIN 的角色，以包含连接左侧的多个表。
- Oracle Database 12c 引入了 CROSS APPLY、OUTER APPLY 和 LATERAL 语法，用于处理嵌套表。
- Oracle Database 12c 支持默认列，可用于存储命名序列的 .nextval 和 .currval 伪列。
- Oracle Database 12c 引入标识列，用于为代理键维护自动递增序列。
- Oracle Database 12c 为默认值添加了 ON NULL 子句，在插入或更新表时消除了使用显式 null 值进行手动覆盖的需求。
- Oracle Database 12c 允许你设置参数，将 VARCHAR2、NVARCHAR2 和 RAW 数据类型的长度增加到 32,767 字节，这与它们在 PL/SQL 中的大小等效。
- Oracle Database 12c 通过 BEQUEATH 关键字为视图启用定义者或调用者权限模型。

## 新 PL/SQL 功能

Oracle Database 12c 为 PL/SQL 增加了许多新功能：

- 它允许你缓存调用者权限函数。
- 一项关键的新增功能允许你为存储函数、过程、包和类型设置调用者白名单。
- 它提供对将 PL/SQL 包和布尔数据类型绑定为参数的原生支持。它还为 PL/SQL 数据类型提供原生客户端 API 支持。
- 它添加了 utl_call_stack 包。
- 它向 dbms_utility 包添加了新的 expand_sql_text 过程。
- parse 过程具有新的正式架构，用于解析非限定对象名。
- 你现在可以在 SQL WITH 子句中添加 PL/SQL 函数。
- 现在可以定义本地 PL/SQL 类型并在嵌入式 SQL 语句中使用它们。
- Oracle Data Provider for .NET (ODP.NET) 现在可以为存储过程绑定 REF CURSOR 参数。

以下部分将逐一介绍这些新的 PL/SQL 功能。

### 调用者权限函数的缓存

Oracle Database 12c 允许你缓存调用者权限函数的结果。它通过将当前用户身份添加到缓存结果中来支持此功能。这样一来，它会存储来自单个调用者权限程序的不同结果。这意味着你可以缓存确定性的调用者权限函数，即依赖于 CURRENT_USER 数据库中值的函数。

调用者权限函数的引入改变了你处理问题的方式。它使你能够在分布式环境（如可插拔数据库）中使用调用者权限函数来实现更高的吞吐量。

### 设置 PL/SQL 程序单元调用者白名单的功能

Oracle Database 12c 使你能够维护一个拥有调用你的函数、过程、包或对象类型权限的用户白名单。将用户列入白名单即授权该用户调用存储例程。这补充了你的安全选项。在架构中被授予执行存储例程权限的用户也必须在授权用户列表中。

Oracle Database 12c 文档引入了一种描述存储例程的新方式。它使用通用 unit_kind 来描述函数、过程、包和对象类型。ACCESSIBLE BY 子句是在创建或替换存储程序时设置白名单的关键。

Oracle 文档提供了以下类型的原型：

```
[ACCESSIBLE BY {unit_kind [schema.]unit_name
unit_kind [schema.]unit_name
[,... ]]]
```

