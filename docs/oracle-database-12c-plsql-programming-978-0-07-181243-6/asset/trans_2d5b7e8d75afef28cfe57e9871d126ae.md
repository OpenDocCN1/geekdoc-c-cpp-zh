

引发以下异常：

```
RENAME student.calendar TO student.monthly_calendar
```

```
ERROR at line 1:
ORA-01765: specifying owner's name of the table is not allowed
```

这是一个有用的命令，用于说明数据库确实通过对象标识符而非名称来跟踪所有对象。表、视图和同义词名称就像别名一样，可以在不更改底层结构的情况下更改。

## DROP 语句

Oracle 提供了删除用户、表空间、表、索引、视图、函数、过程、包和对象类型的功能。

## DROP USER 语句

删除用户是一项重大操作，通常只有开发人员在开发数据库中才会执行此任务。除非之前已将权限和特权扩展到其他数据库用户，否则语法很简单。

使用以下语法删除自包含用户（即未将权限授予其他用户的用户）：

```
DROP USER user_name;
```

使用 CASCADE 关键字删除将权限授予其他用户的用户，例如：

```
DROP USER user_name CASCADE;
```

应当注意，删除用户时，会删除分配的工作区，但不会删除空间。这需要删除表空间及其附加文件。

## DROP TABLESPACE 语句

表空间是映射到一个或多个物理数据文件的逻辑存储库。如前所述，您有本地管理的表空间和字典管理的表空间。在将表空间脱机后，可以按如下方式删除表空间：

```
DROP TABLESPACE tablespace_name;
```

删除表空间后，需要从操作系统中删除与该表空间关联的物理文件。

## DROP TABLE 语句

使用 DROP TABLE 语句从数据库中删除表。当其他表或视图对表或视图具有参照完整性（外键）依赖关系时，DROP TABLE 语句可能会失败。

Oracle 允许您使用 DROP TABLE 语句一次只删除一个表。无论表中包含数据还是为空，都可以删除表。该语句还会删除全局临时表。

可以使用 CASCADE CONSTRAINTS 子句来移除参照完整性约束。

DROP TABLE 语句的原型如下所示：

```
DROP TABLE [schema_name.]table_name [CASCADE CONSTRAINTS] [PURGE];
```

针对被外键引用的表执行 DROP TABLE 语句会引发异常：

```
DROP TABLE parent
*
ERROR at line 1:
ORA-02449: unique/primary keys in table referenced by foreign keys
```

CASCADE CONSTRAINTS 子句会删除其他表的依赖关系，例如引用该表的外键约束。它不会删除其他表中先前外键列的数据，如果您计划重新创建表并重新导入数据，这一点很重要。任何重新导入的数据都需要确保主键值映射到现有的外键值。

PURGE 关键字对表来说是可选的，但在删除分区表时是必需的。PURGE 关键字启动一系列子事务，用于删除表的所有分区。第一个成功的子事务会在数据目录中将表标记为 UNUSABLE。数据目录中的此标志确保只有 DROP TABLE 语句可以针对表的残余部分工作。如果您在尝试访问表时遇到问题，可以查询状态列的值以查看其是否不可用。UNUSABLE 列位于 CDB_DBA_ALL_ 和 USER_TABLES 管理视图中，以及 USER_PART_TABLES、USER_ALL_TABLES、USER_OBJECT_TABLES 和 USER_OBJECTS 管理视图中。

## DROP INDEX 语句

有时会删除索引，因为它们不再适用，或者因为删除并重新创建索引的成本低于修改索引的成本。使用以下语法删除索引：

```
DROP INDEX index_name;
```

删除过时索引后，最好通过测试先前使用该索引的 SQL 语句来验证删除索引的影响。

## DROP VIEW 语句

删除视图与删除表类似。语法很简单：

```
DROP VIEW view_name;
```

## DROP FUNCTION 语句

删除函数也与删除表类似。语法很简单：

```
DROP FUNCTION function_name;
```

## DROP PROCEDURE 语句

删除过程也与删除表类似。语法很简单：

```
DROP PROCEDURE procedure_name;
```

## DROP PACKAGE 语句

删除包有两种变体。您可以删除包和包体，也可以只删除包体。删除两者的语法是：

```
DROP PACKAGE package_name;
```

您可以删除实现，这意味着对包规范的所有依赖关系都不会失效。在不更改规范的情况下对包体实现进行更改时，这很方便。只删除包体的语法是：

```
DROP PACKAGE BODY package_name;
```

## DROP TYPE 语句

删除对象类型有两个版本：一种是类型没有依赖项，另一种是类型有依赖项。Oracle Database 12c 通过向 DROP TYPE 语句添加 FORCE 关键字简化了类型的删除。

使用以下语法删除没有类型依赖项的类型：

```
DROP TYPE type_name;
```

使用 FORCE 关键字删除带有类型依赖项的类型，这反过来会删除使用该类型或其任何依赖项的表中的依赖类型和列。因此，在尝试使用 FORCE 选项执行此命令之前，您应当绝对确定了解其后果。

```
DROP TYPE type_name FORCE;
```

有关演变对象类型的更多信息，请查看本附录前面的“演变对象类型”部分。

## TRUNCATE 语句

TRUNCATE 语句使您能够从任何表中删除数据，而无需将更改写入重做日志文件或归档日志文件。TRUNCATE 语句会释放字典管理表空间中表已删除行之前使用的所有空间。TRUNCATE 语句保留 MINEXTENTS 存储参数，并将 NEXT 存储参数重置为从存储数据的段中删除的最后一个区的大小。TRUNCATE 语句不会缩小表空间的大小，表空间是存储管理数据的内部段和区的地方。有关逻辑存储结构或 Oracle Database 12c 的更多信息，请参阅 Oracle Database Concepts 12c 手册。

TRUNCATE 语句使用以下方式删除 item 表中的所有数据：

```
TRUNCATE TABLE item;
```

当您希望在没有恢复点的情况下删除数据时，应使用 TRUNCATE 语句。它非常快速，DBA 通常在已将数据复制到其他位置时使用它。然后 DBA 使用 TRUNCATE 语句删除数据，并重构表的 STORAGE 子句。

## COMMENT 语句

COMMENT 语句使您能够在表、列、操作符、索引类型、物化视图和挖掘模型上放置注释。COMMENT 命令的原型是：

```
COMMENT ON
({TABLE schema_name.({table_name | view_name}
| COLUMN schema_name.({table_name | view_name |
materialized_view_name).column_name}
| OPERATOR schema_name.operator
| INDEXTYPE schema_name.indextype
| MATERIALIZED VIEW materialized_view_name
| MINING MODEL schema_name.model) IS 'comment';
```

使用以下语法向 item 表添加注释：

```
SQL> COMMENT ON TABLE item
2 IS 'Video Store Items.';
```

使用以下方式向 item 表的 item_title 列添加注释：

```
SQL> COMMENT ON COLUMN item.item_title IS 'A Video Item Title.';
```

通常提供注释很有帮助，但在列或表在数据模型上下文中具有特殊含义或目的时，这一点至关重要。操作符、索引类型、物化视图（例如刷新周期性）和挖掘模型也是如此。我强烈建议使用注释来记录您的数据模型。

## 数据操纵语言 (DML)

DML 语句向表中添加数据、更改表中的数据以及从表中删除数据。本节将考察四个 DML 语句——INSERT、UPDATE、DELETE 和 MERGE 语句——并基于附录 A 中“数据事务”部分的概念。INSERT 语句添加新数据，UPDATE 语句更改数据，DELETE 语句从数据库中删除数据，MERGE 语句要么添加新数据，要么更改现有数据。

如前所述，在附录 A 的“数据事务”部分中，任何向表中添加、更新或删除行的 INSERT、UPDATE、MERGE 或 DELETE SQL 语句都会锁定表中的行，并在更改提交或撤销（即回滚）之前隐藏信息。这是符合 ACID 的 SQL 语句的特性。锁防止其他会话在当前会话处理数据时进行更改。锁还限制其他会话在更改永久化之前查看任何更改。数据库保留正在更改的行的两个副本。带有待处理更改的一行副本对当前会话可见，而另一个副本仅显示已提交的更改。

## 符合 ACID 的事务

ACID 合规性依赖于两阶段提交 (2PC) 协议，并确保当前会话是唯一可以查看新插入、更新的列值以及已删除行不存在的会话。由同一用户或不同用户运行的其他会话在您提交更改之前无法查看这些更改。

