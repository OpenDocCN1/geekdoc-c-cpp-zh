

事件创建时生效的 sql_mode 系统变量的值会被保存，并在事件执行时使用。

事件不接受输入也不产生输出。也就是说，你不能向事件传递参数，并且对于产生通常会返回给客户端的结果集的语句（如 SELECT），其输出会被丢弃。

CREATE EVENT 引入于 MySQL 5.1.6。DEFINER 子句引入于 5.1.17。

## CREATE FUNCTION、CREATE PROCEDURE

```
CREATE
[DEFINER = definer_name]
FUNCTION routine_name ([func_param [, func_param] ...])
RETURNS type
[characteristic] ...
routine_stmt
```

```
CREATE
[DEFINER = definer_name]
PROCEDURE routine_name ([proc_param [, proc_param] ...])
[characteristic] ...
routine_stmt
```

func_param:
param_name type

proc_param:
[IN | OUT | INOUT] param_name type

characteristic:
{NOT DETERMINISTIC
| LANGUAGE SQL
| SQL SECURITY {DEFINER | INVOKER}
| COMMENT 'str'}

这些语句用于创建新的存储函数和存储过程。从 MySQL 5.0.3 开始，你必须拥有给定例程的 CREATE ROUTINE 权限。

默认情况下，例程在默认数据库中创建。要在特定数据库中创建例程，请使用 db_name.routine_name 格式指定名称。同一数据库中不能有两个同名的函数或两个同名的存储过程。但是，函数和存储过程可以同名。

函数的参数通过给出函数名及其类型来定义。类型可以是任何有效的 MySQL 数据类型。参数在调用函数时为其提供值，但函数返回时对参数的更改对调用者不可见。（也就是说，它们被视为 IN 参数。）

对于函数，RETURNS 语句必须紧跟在参数列表之后，以指示返回值的数据类型。

存储过程的参数也通过名称和类型来定义，但名称前可以加上 IN、OUT 或 INOUT，以指示参数仅用于输入、仅用于输出，或同时用于输入和输出：

- IN 参数为存储过程提供一个值。该参数可以在存储过程内部修改，但在存储过程终止后，在调用程序中保持不变。

- OUT 参数不为存储过程提供值。其在存储过程内部的初始值为 NULL，并且可以在存储过程内部修改。其最终值在存储过程终止后对调用程序可见。

- INOUT 参数为存储过程提供一个值，并且在存储过程内部对其值的任何更改都会对调用者可见。

如果未给出这些关键字中的任何一个，则默认值为 IN。

可以给出一个或多个特征值，用空格分隔：

- **确定性，非确定性**

确定性 表示函数在使用相同参数值调用时始终产生相同的结果。非确定性 表示可能不会。从 MySQL 5.0.44/5.1.21 开始，查询优化器使用确定性。在此之前，则不使用。

- **SQL 语言**

指示例程的语言。目前，此项被解析并忽略。在 MySQL 中，SQL 是唯一支持的存储例程语言，因此无需此指令。但是，如果你考虑将存储例程移植到支持多种语言的其他数据库系统，你可能希望包含 LANGUAGE 指令以显式指定 SQL。

- **SQL 安全**

此特征连同 DEFINER 子句一起，确定例程执行时的安全上下文（用于访问检查的账户），如第 4.5 节“存储程序和视图的安全性”中所述。如果省略 DEFINER，则默认使用执行 CREATE 语句的用户的账户。（这也是在 MySQL 5.0.20/5.1.8 引入 DEFINER 之前的策略。）从 MySQL 5.0.3 开始，检查权限的账户必须拥有例程的 EXECUTE 权限才能调用它。EXECUTE 和 ALTER ROUTINE 权限会自动授予例程创建者。（可以通过禁用 automatic_sp_privileges 系统变量来关闭此行为。）

- 注释

对例程的描述性注释。SHOW CREATE FUNCTION、SHOW CREATE PROCEDURE、SHOW FUNCTION STATUS 和 SHOW PROCEDURE STATUS 语句会显示该注释。

routine_stmt 是表示例程主体的 SQL 语句。它应为单个 SQL 语句。如果需要使用多个语句，请将它们括在 BEGIN 和 END 之间以形成复合语句。（参见第 E.2 节，“复合语句语法”。）

函数向调用者返回值，因此主体中必须至少包含一个 RETURN 语句。但是，函数不能执行产生结果集的语句。

例程创建时生效的 sql_mode 系统变量的值会被保存，并在例程执行时使用。

## CREATE INDEX

```
CREATE [UNIQUE | FULLTEXT | SPATIAL] INDEX
index_name [index_type]
ON tbl_name (index_column) (index_option) ...
```

```
index_type: USING {BTREE | HASH | RTREE}
```

```
index_option:
| COMMENT 'str'
| KEY_BLOCK_SIZE [=] n
| WITH PARSER parser_name
```

向表 tbl_name 添加名为 index_name 的索引。该索引基于 index_columns 中命名的列，后者是表中用逗号分隔的一列或多列的列表。该语句在内部作为 ALTER TABLE 语句处理。有关详细信息，请参见 ALTER TABLE 条目。（在表上创建多个索引时，最好使用 ALTER TABLE；你可以用单个语句添加所有索引，这比逐个添加更快。）

可以指定 UNIQUE、FULLTEXT 或 SPATIAL 关键字以指示特定类型的索引。如果未指定任何关键字，则创建非唯一索引。CREATE INDEX 不可用于创建 PRIMARY KEY；请改用 ALTER TABLE。

FULLTEXT 和 SPATIAL 索引仅适用于 MyISAM 表。FULLTEXT 索引仅适用于非二进制字符串列（CHAR、VARCHAR、TEXT），而 SPATIAL 索引仅适用于 NOT NULL 空间列。

某些存储引擎允许通过 index_type 指定索引算法。算法值可用于 MyISAM 和 InnoDB 表的 BTREE，MEMORY 表的 HASH 或 BTREE，以及 MyISAM 表中 SPATIAL 索引的 RTREE。

在 MySQL 5.0.60/5.1.10 之前，如果给出了 index_type 子句，则必须出现在 ON tbl_name 之前。之后，该位置已弃用，index_type 应作为 index_option 值给出在索引定义的末尾。

在 MySQL 5.0（从 5.0.60 开始）中，索引定义末尾唯一允许的 index_option 值是 index_type（如前所述）。在 MySQL 5.1（从 5.1.10 开始）中，允许的 index_option 值为 index_type 或以下各项：

- COMMENT 'str' 为索引提供描述性注释（最多 1024 个字符）。该选项可从 MySQL 5.2.4 开始使用。

- KEY_BLOCK_SIZE [=] n 建议存储引擎用于索引中键块的字节大小。值为 0 表示使用默认大小。

- WITH PARSER parser_name 仅适用于 FULLTEXT 索引。它命名用于索引的解析器插件。有关解析器插件的详细信息，请参见 MySQL 参考手册。

有关索引创建的更多信息，请参见第 2.6.4 节，“索引表。”

## CREATE SERVER

```
CREATE SERVER server_name
FOREIGN DATA WRAPPER wrapper_name
OPTIONS (option [, option] ...)

option:
    { USER 'str'
    | PASSWORD 'str'
    | HOST 'str'
    | PORT n
    | DATABASE 'str'
    | SOCKET 'str'
    | OWNER 'str' }
```

访问远程 MySQL 表的 FEDERATED 表定义必须指定如何连接到远程服务器。一种方法是使用表 CONNECTION 选项，使用此语法显式列出连接参数：

```
CONNECTION = 'mysql://user_name[:password]@host_name[:port_num]/db_name/tbl_name'
```

另一种方法是使用 CREATE SERVER 语句，该语句在 mysql.servers 表中创建包含连接参数的服务器定义行。CREATE SERVER 需要 SUPER 权限。创建后，可以在 FEDERATED 表的 CONNECTION 选项中引用该定义，而无需使用连接字符串。如果多个 FEDERATED 表共享相同参数，服务器定义可以简化表创建过程。

