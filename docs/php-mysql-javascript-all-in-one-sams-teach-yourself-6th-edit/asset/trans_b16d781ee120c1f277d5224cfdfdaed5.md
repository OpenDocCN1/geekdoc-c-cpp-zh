

请注意，DELETE 语句中未指定列——当你使用 DELETE 时，整条记录都会被删除。你可能还记得本章前面关于水果表中葡萄的那次失误：在更新表时未指定条件，导致所有记录都被更新。使用 DELETE 时也必须同样小心。

下面的语句

```
DELETE FROM fruit;
```

会删除表中的所有记录，假设名为 fruit 的表具有以下结构和数据：

| id | fruit_name | status |
|---|---|---|
| 1 | 苹果 | 成熟 |
| 2 | 梨 | 腐烂 |
| 3 | 香蕉 | 成熟 |
| 4 | 葡萄 | 腐烂 |

你始终可以通过尝试从表中 SELECT 数据来验证删除操作。如果在删除所有记录后执行查询

```
SELECT * FROM fruit;
```

你将看到所有水果都不见了：

```
Empty set (0.00 sec)
```

## 条件 DELETE

条件 DELETE 语句（就像条件 SELECT 查询或 UPDATE 语句一样）意味着你正在使用 WHERE 子句来匹配特定记录。你可以使用全部比较运算符和逻辑运算符，因此可以自行选择要删除的记录。

一个典型的示例是从 fruit 表中删除所有腐烂水果的记录：

```
DELETE FROM fruit WHERE status = 'rotten';
```

已删除两条记录：

```
Query OK, 2 rows affected (0.00 sec)
```

仅剩成熟水果：

| id | fruit_name | status |
|---|---|---|
| 1 | 苹果 | 成熟 |
| 3 | 香蕉 | 成熟 |

你也可以在 DELETE 语句中使用 ORDER BY 子句；请查看添加了 ORDER BY 子句的基本 DELETE 语法：

```
DELETE FROM table_name
WHERE some_condition_is_true
[ORDER BY some_column [ASC | DESC]]
[LIMIT rows]
```

乍一看，你可能会疑问：“我以什么顺序删除记录有什么关系？”但 ORDER BY 子句并非用于删除顺序，而是用于记录的排序顺序。

在此示例中，名为 access_log 的表显示访问时间和用户名：

| id | date_accessed | username |
|---|---|---|
| 1 | 2016-01-06 06:09:13 | johndoe |
| 2 | 2016-01-06 06:09:22 | janedoe |
| 3 | 2016-01-06 06:09:39 | jsmith |
| 4 | 2016-01-06 06:09:44 | mikey |

4 rows in set (0.00 sec)

要删除最旧的记录，请先使用 ORDER BY 对结果进行适当排序，然后使用 LIMIT 仅删除一条记录：

```
DELETE FROM access_log ORDER BY date_accessed DESC LIMIT 1;
```

从 access_log 中选择所有记录并验证仅存在三条记录：

```
SELECT * FROM access_log;
```

结果如下：

| id | date_accessed | username |
|---|---|---|
| 2 | 2016-01-06 06:09:22 | janedoe |
| 3 | 2016-01-06 06:09:39 | jsmith |
| 4 | 2016-01-06 06:09:44 | mikey |

3 rows in set (0.00 sec)

## MySQL 中常用的字符串函数

MySQL 的内置字符串相关函数可在语句和查询中以多种方式使用。你可以在不指定表的情况下在 SELECT 查询中使用函数来获取函数结果。或者，你可以使用函数通过连接两个字段来形成新字符串，从而增强 SELECT 查询结果。以下示例绝非 MySQL 字符串相关函数的完整库，而是一些有趣且常用的函数。有关更多信息，请参阅 [MySQL 手册](http://dev.mysql.com/doc/refman/5.7/en/string-functions.html)。

### 长度和连接函数

长度和连接函数组关注字符串的长度以及将字符串连接在一起。与长度相关的函数包括 LENGTH()、OCTET_LENGTH()、CHAR_LENGTH() 和 CHARACTER_LENGTH()，它们几乎作用相同：计算字符串中的字符数。

```
SELECT LENGTH('This is cool!');
```

结果如下：

| LENGTH('This is cool!') |
|-------------------------|
| 13                      |

1 row in set (0.00 sec)

有趣的部分从 CONCAT() 函数开始，该函数用于连接两个或多个字符串：

```
SELECT CONCAT('My', 'S', 'QL');
```

该查询的结果如下：

| CONCAT('My', 'S', 'QL') |
|-------------------------|
| MySQL                   |

1 row in set (0.00 sec)

想象将此函数与包含姓名的表一起使用，姓名被拆分为 firstname 和 lastname 字段。与其使用两个字符串，不如使用两个字段名来连接 firstname 和 lastname 字段。通过连接字段，你可以减少在应用程序中实现相同结果所需的代码行数：

```
SELECT CONCAT(firstname, lastname) FROM master_name;
```

该查询的结果如下：

| CONCAT(firstname, lastname) |
|-----------------------------|
| JohnSmith                   |
| JaneSmith                   |
| JimboJones                  |
| AndySmith                   |
| ChrisJones                  |
| AnnaBell                    |
| JimmyCarr                   |
| AlbertSmith                 |
| JohnDoe                     |

9 rows in set (0.00 sec)

### 提示

如果在函数中使用的是字段名而不是字符串，请不要将字段名放在引号内。如果这样做，MySQL 会将字符串按字面意思解释。在如下的 `CONCAT()` 示例中

```
SELECT CONCAT('firstname', 'lastname') FROM master_name;
```

你将得到以下结果：

| CONCAT('firstname', 'lastname') |
|---------------------------------|
| firstnamelastname               |
| firstnamelastname               |
| firstnamelastname               |
| firstnamelastname               |
| firstnamelastname               |
| firstnamelastname               |
| firstnamelastname               |
| firstnamelastname               |
| firstnamelastname               |

9 rows in set (0.00 sec)

如果名字之间有某种分隔符，CONCAT() 函数会更有用，而下一个函数正是为此而来：CONCAT_WS()。

如你所料，CONCAT_WS() 代表 "concatenate with separator"（带分隔符的连接）。分隔符可以是你选择的任何内容，但以下示例使用空格：

```
SELECT CONCAT_WS(' ', firstname, lastname) FROM master_name;
```

该查询的结果如下：

| CONCAT_WS(' ', firstname, lastname) |
|-------------------------------------|
| John Smith                          |
| Jane Smith                          |
| Jimbo Jones                         |
| Andy Smith                          |
| Chris Jones                         |
| Anna Bell                           |
| Jimmy Carr                          |
| Albert Smith                        |
| John Doe                            |

9 rows in set (0.00 sec)

如果要缩短结果表的宽度，可以使用 AS 来命名自定义结果字段：

```
SELECT CONCAT_WS ( ' ', firstname, lastname) AS fullname FROM master_name;
```

这样，你将得到以下结果：

| fullname |
|----------|
| John Smith |
| Jane Smith |
| Jimbo Jones |
| Andy Smith |
| Chris Jones |
| Anna Bell |
| Jimmy Carr |
| Albert Smith |
| John Doe |

9 rows in set (0.00 sec)

### 修剪和填充函数

MySQL 提供了多种用于从字符串中添加和删除额外字符（包括空格）的函数。RTRIM() 和 LTRIM() 函数用于删除字符串右侧或左侧的空格：

```
SELECT RTRIM('stringstring ');
```

该查询的结果如下，尽管更改难以察觉：

| RTRIM('stringstring ') |
|------------------------|
| stringstring           |

1 row in set (0.00 sec)

LTRIM() 函数的结果更容易看到：

```
SELECT LTRIM(' stringstring');
```

该查询的结果如下，空格已被明确删除：

| LTRIM(' stringstring') |
|------------------------|
| stringstring           |

1 row in set (0.00 sec)

如果字符串来自固定宽度字段，且不需要携带额外填充，或正在被插入到 varchar 或其他非固定宽度字段，你可能需要修剪填充过的字符串。如果字符串是用空格以外的字符填充的，请使用 TRIM() 函数指定要删除的字符。例如，要从字符串 XXXneedleXXX 中删除前导 X 字符，请使用

```
SELECT TRIM(LEADING 'X' FROM 'XXXneedleXXX');
```

此查询的结果如下：

| TRIM(LEADING 'X' FROM 'XXXneedleXXX') |
|---------------------------------------|
| needleXXX                             |

1 row in set (0.00 sec)

可以使用 TRAILING 删除字符串末尾的字符：

```
SELECT TRIM(TRAILING 'X' FROM 'XXXneedleXXX');
```

此查询的结果如下：

| TRIM(TRAILING 'X' FROM 'XXXneedleXXX') |
|----------------------------------------|
| XXXneedle                              |

1 row in set (0.00 sec)

如果未指定 LEADING 或 TRAILING，则默认两者都适用：

```
SELECT TRIM('X' FROM 'XXXneedleXXX');
```

此查询的结果如下：

| TRIM('X' FROM 'XXXneedleXXX') |
|-------------------------------|
| needle                        |

1 row in set (0.00 sec)

