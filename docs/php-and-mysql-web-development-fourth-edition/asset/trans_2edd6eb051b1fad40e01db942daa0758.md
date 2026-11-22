

使用 CHANGE 的关键在于，你需要指定要更改的列名，然后指定该列的新名称和定义。因此，如果你不想重命名列，就必须指定两次名称。

要在不更改数据类型的情况下重命名列，请使用 CHANGE old_name new_name，后跟该列的当前定义。

你可以为单个列分配字符集，因此可以在列定义中使用 CHARACTER SET 属性来更改其字符集：

```
ALTER TABLE t MODIFY c CHAR(20) CHARACTER SET utf2;
```

更改数据类型的一个重要原因是提高连接查询的效率，此类查询会比较两个表中的列。索引通常可用于类似列类型之间的连接比较，但当两个列的类型完全相同时，比较速度更快。假设你正在运行如下查询：

```
SELECT ... FROM t1 INNER JOIN t2 WHERE t1.name = t2.name;
```

如果 t1.name 是 CHAR(10) 而 t2.name 是 CHAR(15)，查询运行速度不会像两者都是 CHAR(15) 时那么快。你可以通过更改 t1.name 使它们相同，使用以下任一命令：

```
ALTER TABLE t1 MODIFY name CHAR(15);
ALTER TABLE t1 CHANGE name name CHAR(15);
```

将表转换为使用不同的存储引擎。要将表从一个存储引擎转换为另一个，请使用指定新引擎名称的 ALTER 子句：

```
ALTER TABLE tbl_name ENGINE = engine_name;
```

engine_name 是诸如 MyISAM、MEMORY 或 InnoDB 这样的名称。字母大小写不重要。更改存储引擎的一个原因是使其支持事务。假设你有一个 MyISAM 表，并发现使用它的应用程序需要执行事务操作，包括在发生故障时回滚。MyISAM 表不支持事务，但你可以通过将其转换为 InnoDB 或 Falcon 表来使其支持事务：

```
ALTER TABLE tbl_name ENGINE = InnoDB;
ALTER TABLE tbl_name ENGINE = Falcon;
```

当你将表转换为使用不同的引擎时，允许或合理的转换可能取决于旧引擎和新引擎的功能兼容性。例如，以下转换不被允许：

- 如果你有一个包含 BLOB 列的表，则不能将该表转换为使用 MEMORY 引擎，因为 MEMORY 表不支持 BLOB 列。

- 如果你有一个包含 FULLTEXT 或 SPATIAL 索引的 MyISAM 表，则不能将其转换为其他引擎，因为只有 MyISAM 支持这些类型的索引。

在某些情况下，你不应使用 ALTER TABLE 将表转换为使用不同的存储引擎：

- MEMORY 表保存在内存中，服务器退出时会消失。如果你要求表内容在服务器重启后仍然保留，则不宜将表转换为 MEMORY 类型。

- 如果你使用 MERGE 表将一组 MyISAM 表分组在一起，则除非对所有 MyISAM 表以及 MERGE 表本身都做出相同的更改，否则应避免使用 ALTER TABLE 修改其中任何一个 MyISAM 表。MERGE 表的正常运行取决于它与所有组成 MyISAM 表具有相同的结构。

- InnoDB 表可以转换为使用其他存储引擎。但是，如果表具有外键约束，它们将丢失，因为只有 InnoDB 支持外键。

### 重命名表

使用指定新表名的 RENAME 子句：

```
ALTER TABLE tbl_name RENAME TO new_tbl_name;
```

重命名表的另一种方法是使用 RENAME TABLE。语法如下：

```
RENAME TABLE old_name TO new_name;
```

RENAME TABLE 能够做而 ALTER TABLE 不能做的一件事是在同一语句中重命名多个表。例如，你可以这样交换两个表的名称：

```
RENAME TABLE t1 TO tmp, t2 TO t1, tmp TO t2;
```

如果用数据库名称限定表名，你可以通过重命名将表从一个数据库移动到另一个数据库。以下任一语句都将表 t 从 sampdb 数据库移动到 test 数据库：

```
ALTER TABLE sampdb.t RENAME TO test.t;
```

```
RENAME TABLE sampdb.t TO test.t;
```

你不能将表重命名为已存在的名称。

如果你重命名属于 MERGE 表的 MyISAM 表，则必须重新定义 MERGE 表以引用新名称。

## 2.7 获取数据库元数据

MySQL 提供了多种方式来获取关于数据库及其中对象（即数据库元数据）的信息：

- 诸如 SHOW DATABASES 或 SHOW TABLES 之类的 SHOW 语句

- INFORMATION_SCHEMA 数据库中的表

- 诸如 mysqlshow 或 mysqldump 之类的命令行程序

以下各节将描述如何使用每种信息源来访问元数据。

### 2.7.1 使用 SHOW 获取元数据

MySQL 提供了一条 SHOW 语句，以多种形式显示数据库元数据。SHOW 有助于跟踪数据库的内容，并提醒你表的结构。以下示例演示了 SHOW 语句的几种用法。

列出服务器管理的数据库：

```
SHOW DATABASES;
```

显示数据库的 CREATE DATABASE 语句：

```
SHOW CREATE DATABASE db_name;
```

列出默认数据库或指定数据库中的表：

```
SHOW TABLES;
```

```
SHOW TABLES FROM db_name;
```

SHOW TABLES 不显示 TEMPORARY 表。

显示表的 CREATE TABLE 语句：

```
SHOW CREATE TABLE tbl_name;
```

显示表中列或索引的信息：

```
SHOW COLUMNS FROM tbl_name;
```

```
SHOW INDEX FROM tbl_name;
```

DESCRIBE tbl_name 和 EXPLAIN tbl_name 语句与 SHOW COLUMNS FROM tbl_name 同义。

显示默认数据库或指定数据库中表的描述性信息：

```
SHOW TABLE STATUS;
```

```
SHOW TABLE STATUS FROM db_name;
```

SHOW 语句的多种形式支持 LIKE 'pattern' 子句，允许给出一个模式来限制输出范围。MySQL 将 'pattern' 解释为可能包含 '%' 和 '_' 通配符的 SQL 模式。例如，此语句显示 student 表中以 's' 开头的列名：

```
mysql> SHOW COLUMNS FROM student LIKE 's%';
```

| Field | Type | Null | Key | Default | Extra |
|---|---|---|---|---|---|
| sex | enum('F','M') | NO | | | |
| student_id | int(10) unsigned | NO | PRI | NULL | auto_increment |

要在 LIKE 模式中匹配通配符的字面实例，请在其前加上反斜杠。通常，这样做是为了匹配字面 '\_', 它经常出现在数据库名、表名和列名中。

任何支持 LIKE 子句的 SHOW 语句也可以改写为使用 WHERE 子句。SHOW 语句仍然显示固定的一组列，但 WHERE 在指定要返回哪些行方面提供了更多灵活性。WHERE 子句应引用 SHOW 语句显示的列。如果列名是保留字（如 KEY），请将其指定为带引号的标识符：此语句确定 student 表中哪个列是主键：

```
mysql> SHOW COLUMNS FROM student WHERE 'Key' = 'PRI';
```

| Field | Type | Null | Key | Default | Extra |
|---|---|---|---|---|---|
| student_id | int(10) unsigned | NO | PRI | NULL | auto_increment |

有时，从应用程序内部判断给定表是否存在很有用。你可以使用 SHOW TABLES 来查明（但请记住，SHOW TABLES 不列出 TEMPORARY 表）：

```
SHOW TABLES LIKE 'tbl_name';
SHOW TABLES FROM db_name LIKE 'tbl_name';
```

如果 SHOW TABLES 语句列出了表的信息，则该表存在。还可以使用以下任一语句来确定表是否存在，即使是 TEMPORARY 表：

```
SELECT COUNT(*) FROM tbl_name;
SELECT * FROM tbl_name WHERE FALSE;
```

如果表存在，每条语句都会成功；如果不存在，则会失败。第一条语句最适合 MyISAM 表，因为没有 WHERE 子句的 COUNT(*) 对其进行了高度优化。对于 InnoDB 表则不太理想，因为它们需要全表扫描来计算行数。第二条语句更通用，因为它对任何存储引擎都运行迅速。这些语句最适合在 Perl 或 PHP 等应用程序编程语言中使用，因为你可以测试查询的成功或失败并相应地采取行动。它们在从 mysql 运行的批处理脚本中并不特别有用，因为如果发生错误，除了终止（或忽略错误，但那样运行查询也就毫无意义）之外，你无法做任何事情。

要确定单个表的存储引擎，可以使用 SHOW TABLE STATUS 或 SHOW CREATE TABLE。任一语句的输出都包含存储引擎指示符。

