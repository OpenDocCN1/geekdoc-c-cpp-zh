

## 2.7.2 使用 INFORMATION_SCHEMA 获取元数据

获取数据库信息的另一种方法是访问 INFORMATION_SCHEMA 数据库。INFORMATION_SCHEMA 基于 SQL 标准。也就是说，访问机制是标准的，即使其中一些内容是 MySQL 特有的。这使得 INFORMATION_SCHEMA 比各种 SHOW 语句更具可移植性，后者完全是 MySQL 特有的。

INFORMATION_SCHEMA 通过 SELECT 语句访问，并可以灵活使用。SHOW 语句始终显示固定的一组列，并且无法将输出捕获到表中。使用 INFORMATION_SCHEMA 时，SELECT 语句可以指定特定的输出列，WHERE 子句可以指定选择所需信息所需的任何表达式。此外，您可以使用连接和子查询，并可以使用 CREATE TABLE ... SELECT 或 INSERT INTO ... SELECT 将检索结果保存到另一个表中以供进一步处理。

您可以将 INFORMATION_SCHEMA 视为一个虚拟数据库，其中的表是不同类型的数据库元数据的视图。要查看 INFORMATION_SCHEMA 包含哪些表，请使用 SHOW TABLES。此处显示的输出来自 MySQL 5.1（5.0 的表较少）：

```
mysql> SHOW TABLES IN INFORMATION_SCHEMA;
+-------------------------------------+
| Tables_in_information_schema        |
+-------------------------------------+
| CHARACTER_SETS                      |
| COLLATIONS                          |
| COLLATION_CHARACTER_SET_APPLICABILITY |
| COLUMNS                             |
| COLUMN_PRIVILEGES                   |
| ENGINES                             |
| EVENTS                              |
| FILES                               |
| GLOBAL_STATUS                       |
| GLOBAL_VARIABLES                    |
| KEY_COLUMN_USAGE                    |
| PARTITIONS                          |
| PLUGINS                             |
| PROCESSLIST                         |
| REFERENTIAL_CONSTRAINTS             |
| ROUTINES                            |
| SCHEMATA                            |
| SCHEMA_PRIVILEGES                   |
| SESSION_STATUS                      |
| SESSION_VARIABLES                   |
| STATISTICS                          |
| TABLES                              |
| TABLE_CONSTRAINTS                   |
+-------------------------------------+
```

- TABLE_PRIVILEGES
- TRIGGERS
- USER_PRIVILEGES
- VIEWS

以下列表简要描述了刚刚显示的 INFORMATION_SCHEMA 表：

- SCHEMATA, TABLES, VIEWS, ROUTINES, TRIGGERS, EVENTS, PARTITIONS, COLUMNS
  关于数据库的信息；数据库中的表、视图、存储例程、触发器和事件；表分区；以及表中的列
- FILES
  关于 NDB 磁盘数据文件的信息
- TABLE_CONSTRAINTS, KEY_COLUMN_USAGE
  关于具有约束（如唯一值索引或外键）的表和列的信息
- STATISTICS
  关于表索引特性的信息
- REFERENTIAL_CONSTRAINTS
  关于外键的信息
- CHARACTER_SETS, COLLATIONS, COLLATION_CHARACTER_SET_APPLICABILITY
  关于支持的字符集、每个字符集的排序规则以及从每个排序规则到其字符集的映射的信息
- ENGINES, PLUGINS
  关于存储引擎和服务器插件的信息
- USER_PRIVILEGES, SCHEMA_PRIVILEGES, TABLE_PRIVILEGES, COLUMN_PRIVILEGES
  来自 mysql 数据库中的 user、db、tables_priv、columns_priv 表的全局、数据库、表和列权限信息
- GLOBAL_VARIABLES, SESSION_VARIABLES, GLOBAL_STATUS, SESSION_STATUS
  系统变量和状态变量的全局值和会话值
- PROCESSLIST
  关于服务器中执行的线程的信息

各个存储引擎可以将自己的表添加到 INFORMATION_SCHEMA 中。例如，如果启用了 Falcon，它就会这样做。

要确定给定 INFORMATION_SCHEMA 表中包含的列，请使用 SHOW COLUMNS 或 DESCRIBE：

```
mysql> DESCRIBE INFORMATION_SCHEMA.CHARACTER_SETS;
```

| Field | Type | Null | Key | Default | Extra |
|---|---|---|---|---|---|
| CHARACTER_SET_NAME | varchar(64) | NO | | | |
| DEFAULT_COLLATE_NAME | varchar(64) | NO | | | |
| DESCRIPTION | varchar(60) | NO | | | |
| MAXLEN | bigint(3) | NO | 0 | | |

要显示表中的信息，请使用 SELECT 语句（INFORMATION_SCHEMA 及其任何表都不区分大小写。）查看任何给定 INFORMATION_SCHEMA 表中所有列的通用查询如下：

```
SELECT * FROM INFORMATION_SCHEMA.tbl_name;
```

包含 WHERE 子句以明确要查看的内容。
前一节描述了使用 SHOW 语句来确定表是否存在或其使用的存储引擎。INFORMATION_SCHEMA 表可以提供相同的信息。此查询使用 INFORMATION_SCHEMA 来测试特定表的存在性，如果表存在则返回 1，如果不存在则返回 0：

```
mysql> SELECT COUNT(*) FROM INFORMATION_SCHEMA.TABLES
-> WHERE TABLE_SCHEMA='sampdb' AND TABLE_NAME='member';
+----------+
| COUNT(*) |
+----------+
| 1 |
+----------+
```

使用此查询来检查表使用的存储引擎：

```
mysql> SELECT ENGINE FROM INFORMATION_SCHEMA.TABLES
-> WHERE TABLE_SCHEMA='sampdb' AND TABLE_NAME='student';
+--------+
| ENGINE |
+--------+
| InnoDB |
+--------+
```

## 2.7.3 从命令行获取元数据

mysqlshow 命令提供与某些 SHOW 语句相同的部分信息，使您可以在命令提示符下获取数据库和表信息。

列出服务器管理的数据库：

```
% mysqlshow
```

列出数据库中的表：

```
% mysqlshow db_name
```

显示表中列的信息：

```
% mysqlshow db_name tbl_name
```

显示表中索引的信息：

```
% mysqlshow --keys db_name tbl_name
```

显示数据库中表的描述性信息：

```
% mysqlshow --status db_name
```

mysqlshow 客户端程序使您可以以 CREATE TABLE 语句的形式查看表的结构（类似于 SHOW CREATE TABLE）。如果使用 mysqldump 审查表结构，请务必使用 --no-data 选项调用它，以免被表数据淹没！

```
% mysqldump --no-data db_name [tbl_name] ...
```

如果只指定数据库名称而不指定任何表名，mysqldump 将显示数据库中所有表的结构。否则，它仅显示指定表的信息。

对于 mysqlshow 和 mysqldump，请根据需要指定常用的连接参数选项，例如 --host、--user 或 --password。

## 2.8 使用连接执行多表检索

将记录放入数据库如果最终不检索它们并对其进行操作，则毫无益处。这就是 SELECT 语句的目的：帮助您访问数据。SELECT 可能是 SQL 语言中使用频率最高的语句，但也可能是最棘手的；用于选择行的条件可以任意复杂，并可能涉及许多表中列之间的比较。

SELECT 语句的基本语法如下：

| SELECT select_list | # 要选择的列 |
|---|---|
| FROM table_list | # 选择行的表 |
| WHERE row_constraint | # 行必须满足的条件 |
| GROUP BY grouping_columns | # 如何分组结果 |
| ORDER BY sorting_columns | # 如何排序结果 |
| HAVING group_constraint | # 组必须满足的条件 |
| LIMIT count; | # 结果的行数限制 |

此语法中的所有内容都是可选的，除了 SELECT 关键字和指定要作为输出生成的内容的 select_list 部分。某些数据库还要求 FROM 子句。MySQL 不要求，这使您可以在不引用任何表的情况下计算表达式：

```
SELECT SQRT(POW(3,2)+POW(4,2));
```

