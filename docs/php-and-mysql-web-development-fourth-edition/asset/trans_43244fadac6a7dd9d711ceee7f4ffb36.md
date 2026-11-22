

## 2.14.1 创建和使用外键

以下语法显示如何在子表中定义外键：

```
[CONSTRAINT constraint_name]
FOREIGN KEY [index_name] (index_columns)
REFERENCES tbl_name (index_columns)
[ON DELETE action]
[ON UPDATE action]
[MATCH FULL | MATCH PARTIAL | MATCH SIMPLE]
```

虽然此语法的所有部分都会被解析，但 InnoDB 不会为所有子句实现语义：MATCH 子句不受支持，如果指定它，则会被忽略。此外，某些操作值会被识别但没有效果。（对于除 InnoDB 以外的存储引擎，整个 FOREIGN KEY 定义会被解析但忽略。）

InnoDB 关注定义的以下部分：

- CONSTRAINT 子句（如果给出）为外键约束提供名称。如果省略，InnoDB 会创建一个名称。
- FOREIGN KEY 指示子表中必须与父表索引值匹配的索引列。fk_name 是外键 ID。如果给出，除非 InnoDB 为外键自动创建索引，否则会被忽略；在这种情况下，fk_name 将成为索引名称。
- REFERENCES 指定父表以及子表中的外键所引用的该表中的索引列。REFERENCES 子句的 index_columns 部分必须与 FOREIGN KEY 关键字后面的 index_columns 具有相同数量的列。
- ON DELETE 允许您指定删除父表行时子表会发生什么。如果没有 ON DELETE 子句，默认行为是拒绝任何尝试删除具有指向它们的子行的父表行。要显式指定操作值，请使用以下子句之一：
  - ON DELETE NO ACTION 和 ON DELETE RESTRICT 与省略 ON DELETE 子句相同。（某些数据库系统有延迟检查，无操作是延迟检查。在 MySQL 中，外键约束会立即检查，因此 NO ACTION 和 RESTRICT 相同。）
  - ON DELETE CASCADE 会在删除相应的父行时删除匹配的子行。本质上，删除的效果会从父表级联到子表。这样，您可以仅从父表删除行并让 InnoDB 负责删除子表中相应的行，从而执行多表删除。
  - ON DELETE SET NULL 会在删除父行时将匹配子行中的索引列设置为 NULL。如果使用此选项，外键定义中命名的所有索引子表列都必须定义为允许 NULL 值。（使用此操作的一个含义是，您不能将外键定义为 PRIMARY KEY，因为主键不允许空值。）
  - ON DELETE SET DEFAULT 被识别但未实现，InnoDB 会发出错误。
- ON UPDATE 允许您指定更新父表行时子表会发生什么。如果没有 ON UPDATE 子句，默认行为是拒绝任何导致外键值在父表索引中没有匹配项的子表插入或更新，并防止更新子行所指向的父表索引值。可能的操作值与 ON DELETE 相同，并具有类似效果。

要设置外键关系，请遵循以下准则：

- 子表必须有一个索引，其中外键列列为其第一列。父表也必须有一个索引，其中 REFERENCES 子句中的列列为其第一列。（换句话说，外键关系两端表中的键列必须被索引。）您必须在定义外键关系之前显式创建父表索引。如果 CREATE TABLE 语句不包含此类索引，InnoDB 会自动在子表的外键列（引用列）上创建索引。在某些情况下，这使得编写 CREATE TABLE 语句更容易。但是，自动创建的索引将是非唯一索引，并且仅包含外键列。如果您希望它是 PRIMARY KEY 或 UNIQUE 索引，或者它应该包含外键列以外的其他列，则应显式定义子表中的索引。
- 父表和子表索引中的对应列必须具有兼容类型。例如，您无法将 INT 列与 CHAR 列匹配。对应的字符列必须长度相同。对应的整数列必须大小相同，并且都必须是有符号或都必须是 UNSIGNED。
- 您无法在外键关系中索引字符串列的前缀。（也就是说，对于字符串列，您必须索引整个列，而不仅仅是其前导前缀。）

在第 1 章中，我们为成绩管理项目创建了具有简单外键关系的表。现在让我们处理一个更复杂的示例。首先创建名为 parent 和 child 的表，使子表包含引用父表 par_id 列的外键：

```
CREATE TABLE parent
(
    par_id INT NOT NULL,
    PRIMARY KEY (par_id)
) ENGINE = INNODB;
```

```
CREATE TABLE child
(
    par_id INT NOT NULL,
    child_id INT NOT NULL,
    PRIMARY KEY (par_id, child_id),
    FOREIGN KEY (par_id) REFERENCES parent (par_id)
    ON DELETE CASCADE
    ON UPDATE CASCADE
) ENGINE = INNODB;
```

在这种情况下，外键使用 ON DELETE CASCADE 来指定当从父表删除行时，MySQL 也应自动删除具有匹配 par_id 值的子行。ON UPDATE CASCADE 表示如果父行 par_id 值更改，MySQL 也应将子表中任何匹配的 par_id 值更改为新值。

现在向父表插入几行，然后向子表添加一些具有相关键值的行：

```
mysql> INSERT INTO parent (par_id) VALUES(1),(2),(3);
mysql> INSERT INTO child (par_id,child_id) VALUES(1,1),(1,2);
mysql> INSERT INTO child (par_id,child_id) VALUES(2,1),(2,2),(2,3);
mysql> INSERT INTO child (par_id,child_id) VALUES(3,1);
```

这些语句会产生以下表内容，其中子表中的每个 par_id 值都与父表中的 par_id 值匹配：

```
mysql> SELECT * FROM parent;
```

| par_id |
|--------|
| 1 |
| 2 |
| 3 |

```
mysql> SELECT * FROM child;
```

| par_id | child_id |
|--------|----------|
| 1 | 1 |
| 1 | 2 |
| 2 | 1 |
| 2 | 2 |
| 2 | 3 |
| 3 | 1 |

要验证 InnoDB 是否对插入强制执行键关系，请尝试向子表添加一个 par_id 值在父表中找不到的行：

```
mysql> INSERT INTO child (par_id,child_id) VALUES(4,1);
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails ('sampdb', 'child', CONSTRAINT 'child_ibfk_1' FOREIGN KEY ('par_id') REFERENCES 'parent' ('par_id') ON DELETE CASCADE ON UPDATE CASCADE)
```

要测试级联删除，请看删除父行时会发生什么：

```
mysql> DELETE FROM parent WHERE par_id = 1;
```

MySQL 从父表中删除该行：

```
mysql> SELECT * FROM parent;
```

| par_id |
|--------|
| 2 |
| 3 |

此外，它将 DELETE 语句的效果级联到子表：

```
mysql> SELECT * FROM child;
```

| par_id | child_id |
|--------|----------|
| 2 | 1 |
| 2 | 2 |
| 2 | 3 |
| 3 | 1 |

要测试级联更新，请看更新父行时会发生什么：

```
mysql> UPDATE parent SET par_id = 100 WHERE par_id = 2;
```

```
mysql> SELECT * FROM parent;
```

| par_id |
|--------|
| 3 |
| 100 |

```
mysql> SELECT * FROM child;
```

| par_id | child_id |
|--------|----------|
| 3 | 1 |
| 100 | 1 |
| 100 | 2 |
| 100 | 3 |

前面的示例显示如何安排父行的删除或更新以导致任何相应子行的级联删除或更新。ON DELETE 和 ON UPDATE 子句允许其他操作。例如，一种可能性是让子行保留在表中，但将其外键列设置为 NULL。要做到这一点，需要对子表的定义进行几处更改：

- 使用 ON DELETE SET NULL 而不是 ON DELETE CASCADE。这告诉 InnoDB 将外键列（par_id）设置为 NULL，而不是删除行。
- 使用 ON UPDATE SET NULL 而不是 ON UPDATE CASCADE。这告诉 InnoDB 在更新匹配的父行时将外键列（par_id）设置为 NULL。
- 子表的原始定义将 par_id 定义为 NOT NULL。这与 ON DELETE SET NULL 或 ON UPDATE SET NULL 不兼容，因此必须更改列定义以允许 NULL。
- 子表的原始定义还将 par_id 定义为 PRIMARY KEY 的一部分。但是，PRIMARY KEY 不能包含 NULL 值。因此，将 par_id 更改为允许 NULL 还需要将 PRIMARY KEY 更改为唯一索引。UNIQUE 索引强制执行唯一性，但 NULL 值除外，NULL 值可以在索引中多次出现。

要查看这些更改的效果，请使用原始定义重新创建父表，并向其中加载相同的初始行。然后使用此处显示的新定义创建子表：

```
CREATE TABLE child
(
    par_id INT NULL,
    child_id INT NOT NULL,
    UNIQUE (par_id, child_id),
    FOREIGN KEY (par_id) REFERENCES parent (par_id)
    ON DELETE SET NULL
    ON UPDATE SET NULL
) ENGINE = INNODB;
```

就插入新行而言，子表的行为与原始定义类似。也就是说，它允许插入父表中存在的 par_id 值的行，但不允许输入未列出的值：

```
mysql> INSERT INTO child (par_id,child_id) VALUES(1,1),(1,2);
mysql> INSERT INTO child (par_id,child_id) VALUES(2,1),(2,2),(2,3);
mysql> INSERT INTO child (par_id,child_id) VALUES(3,1);
mysql> INSERT INTO child (par_id,child_id) VALUES(4,1);
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails ('sampdb', 'child', CONSTRAINT 'child_ibfk_1' FOREIGN KEY ('par_id') REFERENCES 'parent' ('par_id') ON DELETE SET NULL ON UPDATE SET NULL)
```

