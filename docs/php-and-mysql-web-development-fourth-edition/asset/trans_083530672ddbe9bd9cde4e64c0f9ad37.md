

到 CONNECTION 选项中的服务器名称。要将服务器命名为 corn_sampdb_server，请使用以下语句：

```
CREATE SERVER corn_sampdb_server
FOREIGN DATA WRAPPER mysql
OPTIONS (
    USER 'sampadm',
    PASSWORD 'secret',
    HOST 'corn.snake.net',
    DATABASE 'sampdb'
);
```

MySQL 服务器将此定义存储为 mysql 数据库中 servers 表的一行。要创建引用服务器定义的表，请在 CONNECTION 选项中指定服务器名称，语句如下：

```
CREATE TABLE federated_student2
(
    name    VARCHAR(20) NOT NULL,
    sex     ENUM('F', 'M') NOT NULL,
    student_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
    PRIMARY KEY (student_id)
)
ENGINE = FEDERATED
CONNECTION = 'corn_sampdb_server/student';
```

使用服务器定义比在 CONNECTION 选项中列出连接参数更安全，因为该定义仅对有权访问 mysql 数据库的用户可见。此外，服务器定义可以简化表设置，因为多个共享相同连接参数的 FEDERATED 表可以使用同一定义。

## 2.6.3 删除表

删除表比创建表容易得多，因为您无需指定其内容的任何格式。只需命名表即可：

```
DROP TABLE tbl_name;
```

MySQL 以多种有用的方式扩展了 DROP TABLE 语句。要删除多个表，请在同一语句中全部指定：

```
DROP TABLE tbl_name1, tbl_name2, ... ;
```

如果您不确定表是否存在，但如果存在则希望将其删除，请在语句中包含 IF EXISTS：

```
DROP TABLE IF EXISTS tbl_name;
```

IF EXISTS 子句会抑制不存在表时的错误。（对于每个这样的表，服务器都会生成一个警告，您可以使用 SHOW WARNINGS 查看。）

IF EXISTS 在与 mysql 客户端一起使用的脚本中特别有用。默认情况下，mysql 在发生错误时会退出，尝试删除不存在的表会导致错误。例如，您可能有一个设置脚本，用于创建在其他脚本中用作进一步处理基础的表。在这种情况下，您希望确保设置脚本在开始时是一个干净的起点。如果在脚本开头使用常规 DROP TABLE，第一次运行会失败，因为表从未被创建过。如果使用 IF EXISTS，则没有问题。如果表存在，则将其删除。如果表不存在，则不会发生错误，脚本将继续执行。

```
DROP TEMPORARY TABLE tbl_name;
```

## 2.6.4 为表建立索引

索引是加快访问表内容速度的主要手段，特别是对于涉及多表连接的查询。这是一个重要到足以有整章专门讨论的主题，该章讨论了为何使用索引、索引的工作原理，以及如何最好地利用索引来优化查询（第 5 章“查询优化”）。本节介绍了各种表类型的索引特性以及创建和删除索引的语法。

### 2.6.4.1 存储引擎索引特性

MySQL 在构建索引的方式上提供了相当大的灵活性：

- 您可以对单列建立索引，或构建包含多列的复合索引。
- 索引可以限制为仅包含唯一值，也可以允许包含重复值。
- 您可以在一个表上创建多个索引，以帮助优化基于不同列的不同查询。
- 对于 ENUM 或 SET 以外的字符串数据类型，您可以选择对列的前缀建立索引；即仅对最左侧的 n 个字符（或二进制字符串类型的 n 个字节）建立索引。（对于 BLOB 和 TEXT 列，只有在指定前缀长度时才能建立索引。）如果列在前缀长度内大多是唯一的，则通常不会牺牲性能，反而可能提升性能：对列前缀而非整列建立索引，可以使索引更小、访问更快。

并非所有存储引擎都提供所有索引特性。表 2.3 总结了 MySQL 某些存储引擎的索引属性。该表未包含 MERGE 存储引擎，因为 MERGE 表是从 MyISAM 表创建的，具有相似的索引特性。同样，它也不包含 ARCHIVE、BLACKHOLE、CSV 或 EXAMPLE 引擎，因为这些引擎根本不支持索引，或仅在有限范围内支持索引。

### 表 2.3 存储引擎索引特性

| 索引特性 | MyISAM | MEMORY | InnoDB | Falcon |
| :--- | :--- | :--- | :--- | :--- |
| 允许 NULL 值 | 是 | 是 | 是 | 是 |
| 每个索引的列数 | 16 | 16 | 16 | 16 |
| 每个表的索引数 | 64 | 64 | 64 | 64 |
| 最大索引行大小（字节） | 1000 | 1024/3072 | 1024/3072 | 1100 |
| 索引列前缀 | 是 | 是 | 是 | 是 |
| 最大前缀大小（字节） | 1000 | 1024/3072 | 767 | 1100 |
| BLOB/TEXT 索引 | 是 | 否 | 是 | 否 |
| FULLTEXT 索引 | 是 | 否 | 否 | 否 |
| SPATIAL 索引 | 是 | 否 | 否 | 否 |
| HASH 索引 | 否 | 是 | 否 | 否 |

对于 MEMORY 和 InnoDB 存储引擎，在 MySQL 5.0.17/5.1.4 之前，索引大小限制为 1024 字节；从 5.0.17/5.1.4 开始，限制为 3072 字节。MEMORY 索引前缀大小限制也是如此。

各种存储引擎在索引特性上的差异有一个含义：如果您要求索引具有某些属性，可能无法使用某些类型的表。例如，要使用 FULLTEXT 或 SPATIAL 索引，必须使用 MyISAM 表。要对 TEXT 列建立索引，必须使用 MyISAM 或 InnoDB。

如果您有一个现有表，希望将其转换为具有更合适索引特性的不同存储引擎，请使用 ALTER TABLE 更改引擎。假设您正在使用 MyISAM 表，但需要 InnoDB 或 Falcon 提供的事务功能。使用以下任一语句转换表：

```
ALTER TABLE tbl_name ENGINE = InnoDB;
ALTER TABLE tbl_name ENGINE = Falcon;
```

### 2.6.4.2 创建索引

MySQL 可以创建多种类型的索引：

- 唯一索引。不允许重复值。对于单列索引，这确保列中不包含重复值。对于多列（复合）索引，这确保表行中不存在列值组合的重复。
- 普通（非唯一）索引。这提供索引优势，但允许重复值。
- FULLTEXT 索引，用于执行全文搜索。此索引类型仅支持 MyISAM 表。有关更多信息，请参见第 2.15 节“使用 FULLTEXT 搜索”。
- SPATIAL 索引。这些索引仅可与 MyISAM 表一起用于空间数据类型（在第 3 章中描述）。（对于支持空间数据类型的其他存储引擎，您可以创建非 SPATIAL 索引。）
- HASH 索引。这是 MEMORY 表的默认索引类型，尽管您可以覆盖默认设置来改为创建 BTREE 索引。

使用 CREATE TABLE 时，可以为新表创建索引。示例见第 1.4.6 节“创建表”。要向现有表添加索引，请使用 ALTER TABLE 或 CREATE INDEX。（MySQL 在内部将 CREATE INDEX 语句映射为 ALTER TABLE 操作。）

ALTER TABLE 比 CREATE INDEX 更通用，因为它可以创建 MySQL 支持的任何类型的索引。例如：

```
ALTER TABLE tbl_name ADD INDEX index_name (index_columns);
ALTER TABLE tbl_name ADD UNIQUE index_name (index_columns);
ALTER TABLE tbl_name ADD PRIMARY KEY (index_columns);
ALTER TABLE tbl_name ADD FULLTEXT index_name (index_columns);
ALTER TABLE tbl_name ADD SPATIAL index_name (index_columns);
```

tbl_name 是应向其添加索引的表的名称，index_columns 指示要索引的列。如果索引包含多个列，请用逗号分隔列名。索引名称 index_name 是可选的。如果省略，MySQL 将根据第一个索引列的名称选择一个名称。

如果索引是 PRIMARY KEY 或 SPATIAL 索引，则索引列必须不是 NULL。否则，它们可以包含 NULL 值。

单个 ALTER TABLE 语句可以包含多个表更改（用逗号分隔）。这样您可以同时创建多个索引，这比使用单独的 ALTER TABLE 语句逐个添加更快。

要对索引施加仅包含唯一值的约束，请将索引创建为 PRIMARY KEY 或 UNIQUE 索引。这两种索引非常相似，但有两个不同之处：

- 一个表只能包含一个 PRIMARY KEY。（这是因为 PRIMARY KEY 的名称始终为 PRIMARY，且表不能有两个同名索引。）您可以在表上放置多个唯一索引。
- PRIMARY KEY 不能包含 NULL 值，而 UNIQUE 索引可以。如果 UNIQUE 索引可以包含 NULL 值，则它可以包含多个 NULL 值。原因是无法知道一个 NULL 是否表示与另一个相同的值，因此它们不能被视为相等。

CREATE INDEX 可以添加大多数类型的索引，PRIMARY KEY 除外：

```
CREATE INDEX index_name ON tbl_name (index_columns);
CREATE UNIQUE INDEX index_name ON tbl_name (index_columns);
```

