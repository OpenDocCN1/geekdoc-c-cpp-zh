

Oracle数据库还包含国家语言字符类型。它们旨在在同一数据库中存储Unicode和不同字符集。NCHAR或NVARCHAR2的语法使用相同的定义模式。您在括号内指定字符串的最大大小（以字节或字符为单位）。定义Unicode列时应使用CHAR。

固定长度CHAR变量的最大大小为2,000字节，而VARCHAR2的最大长度为4,000或32,767字节（前提是Oracle Database 12c数据库）。是4,000还是32,767字节取决于MAX_STRING_SIZE变量的设置。除此之外，您可以实现LONG数据类型，其大小为32,767（2^31的正部分）字节，但它即将被弃用。对于非常长的字符串，最后也是最佳的选择是字符大对象（CLOB），当块大小为8千字节时其最大大小为8太字节，当块大小为32千字节时最大大小为32太字节。Oracle通过内置API提供这些大对象类型，处理这些数据类型时必须使用该API。

## 大字符串

您可以定义带有CLOB或NCLOB列的表，类似于以下示例，但它缺少物理最大大小和存储子句的名称。CLOB的物理大小由数据库配置设置。如前所述，最大大小由块大小设置，通常为8太字节。Oracle数据库分配系统生成的名称，这可能会使DBA难以计算和维护存储。每当您将某事留给隐式行为时（例如命名约束或内部存储），情况都是如此。

未指定LOB存储可能会造成巨大问题，您通常应始终将LOB列存储在单独的表空间中。在创建LOB列时忘记指定DEDUPLICATE时，这一点尤为重要。DEDUPLICATE关键字指示数据库消除LOB的副本。数据库使用安全哈希索引检测重复项，将内容相同的LOB合并为单个副本，从而减少存储消耗并简化存储管理。您可以像这样定义允许重复的通用CLOB列（没有特定表空间）：

```
SQL> CREATE TABLE clob_table
  2  ( column_id   NUMBER
  3  , column_name CLOB DEFAULT '' );
```

DEFAULT关键字向column_name列分配空字符串，这相当于INSERT或UPDATE语句将empty_clob的调用作为列的值。DEFAULT值仅在INSERT语句使用排除column_name列的重写签名时才将默认值放入列中，如下所示：

```
SQL> INSERT INTO clob_table (column_id) VALUES (1);
```

您可以通过使用dbms_metadata包和get_ddl函数来发现该存储子句。get_ddl函数读取数据目录并提供创建表的完整语法。获取此信息的最简单方法是从SQL*Plus提示符运行命令。在运行查询之前，您需要扩展用于显示LONG数据类型的默认80个字符空间。此外，您需要记住Oracle将所有元数据字符串存储为大写，这意味着get_ddl函数的实际参数（或参数）必须为大写才能工作。

以下是SQL*Plus和SQL命令：

```
-- Reset the display value for a large string.
SET LONG 300000
-- Query the data catalog for the full create statement.
SELECT dbms_metadata.get_ddl('TABLE', 'CLOB_TABLE') FROM dual;
```

为增加本书的可读性，对输出进行了重新格式化，但以下是查询返回的内容：

```
CREATE TABLE "STUDENT"."CLOB_TABLE"
( "COLUMN_NAME" CLOB DEFAULT '' )
PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255
NOCOMPRESS NOLOGGING
STORAGE( INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT )
TABLESPACE "USERS"
LOB ("COLUMN_NAME") STORE AS BASICFILE
( TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION
NOCACHE LOGGING
STORAGE( INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT ) )
```

定义CLOB或BLOB列的更好方法包括一些显式语法和BASICFILE的名称。BASICFILE表示CLOB未加密。此语法中的另一个选项使用SECUREFILE关键字创建加密文件。您应该注意，SECUREFILE子句要求您将CLOB或BLOB列存储在具有自动段空间管理的表空间中。安全文件还提供加密和重复数据删除功能。重复数据删除避免在存储中创建两个LOB副本。

## 查找和修复重复的LOB

《星际迷航》宇宙中有一种名为Tribble的虚构动物，它会不断繁殖直到耗尽所有食物供应。当DBA管理不当LOB存储时，情况可能与此非常相似：随着LOB索引和LOB段的数量在没有用户定义的STORAGE子句名称的情况下增长，管理LOB存储变得更加困难。本侧边栏向您展示如何查找LOB列的系统生成名称和存储要求，然后向您展示如何迁移和修复这些列。

我欣赏Tom Kyte关于如何查找并匹配LOB索引到LOB段的示例（《Oracle数据库专家架构：9i和10g编程技术与解决方案》，第542页）。我注意到它的变体在各种位置发布。虽然它适用于只有一个LOB的示例架构，但以下方法适用于任何架构中任意数量的LOB。这简化了使用系统定义和用户定义的段名称的工作。第一个CASE语句确保用户命名的段名称之间的连接是可能的。第二个CASE语句确保两点：

- 在DBA_或ALL_SEGMENTS视图中匹配不相关的系统生成返回值时，系统生成段名称之间的连接不会抛出错误。
- 命名段之间的连接是可能的，且不会抛出错误。

前提是您已将数据插入LOB列，您可以从具有读取DBA_SEGMENTS视图权限的任何架构运行以下脚本：

```
SQL> COL owner      FORMAT A5   HEADING "Owner"
SQL> COL TABLE_NAME FORMAT A5   HEADING "Table|Name"
SQL> COL column_name FORMAT A10 HEADING "Column|Name"
SQL> COL segment_name FORMAT A26 HEADING "Segment Name"
SQL> COL segment_type FORMAT A10 HEADING "Segment|Type"
SQL> COL bytes      HEADING "Segment|Bytes"
SQL> SELECT l.owner
  2  , l.table_name
  3  , l.column_name
  4  , s.segment_name
  5  , s.segment_type
  6  ,
  7  FROM dba_lobs l
  8  , dba_segments s
  9  WHERE REGEXP_INSTR(s.segment_name,'[[:alnum:]]|[[:punct:]]') =
 10 , CASE
 11 WHEN REGEXP_INSTR(s.segment_name,'[[:digit:]]',1) > 0
 12 THEN REGEXP_INSTR(s.segment_name,'[[:digit:]]',1)
 13 ELSE 1
 14 END) =
 15 REGEXP_SUBSTR(s.segment_name,'[[:alnum:]]|[[:punct:]]') =
 16 , CASE
 17 WHEN REGEXP_INSTR(s.segment_name,'[[:digit:]]',1) > 0
 18 THEN REGEXP_INSTR(s.segment_name,'[[:digit:]]',1)
 19 ELSE 1
 20 END
 21 AND l.TABLE_NAME = UPPER('&table_name')
 22 AND owner = UPPER('&owner')
 23 ORDER BY l.column_name, s.segment_name;
```

第21行和第22行会提示SQL*Plus输入表名和架构所有者。然后脚本查找该表的所有存储。对于具有两个LOB列的项目表，它将返回类似以下的输出：

| 表名 | 列名 | 段名称 | 段类型 | 段字节 |
|---|---|---|---|---|
| PLSQL | ITEM_BLOB | SYS_IL0000074435C00007$$ | LOBINDEX | 65,536 |
| PLSQL | ITEM_BLOB | SYS_LOB000074435C00007$$ | LOBSEGMENT | 2,097,152 |
| PLSQL | ITEM_DESC | SYS_IL0000074435C00006$$ | LOBINDEX | 65,536 |
| PLSQL | ITEM_DESC | SYS_LOB000074435C00006$$ | LOBSEGMENT | 720,896 |

不幸的是，当LOB列配置不当时，您无法简单地修改它。您必须创建一个临时列，将数据从原始列移动到临时

