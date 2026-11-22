

- 一个或多个以下选项，用于要求建立具有特定特性的连接：
  - CIPHER 'str': 连接必须使用 'str' 作为其加密密码建立。
  - ISSUER 'str': 客户端证书必须将 'str' 作为证书颁发者值。
  - SUBJECT 'str': 客户端证书必须将 'str' 作为证书主题值。

如果给出多个这些选项，它们可以可选地用 AND 分隔。选项的顺序无关紧要。

如果给出 WITH 子句，则用于指定该账户能够将其自身拥有的权限授予其他账户，并对账户的资源消耗设置限制。允许的选项如下列表所示。您可以指定多个选项；它们的顺序无关紧要。

- GRANT OPTION: 该账户可以将其自身的权限授予其他账户，包括授予权限的权利。
- MAX_CONNECTIONS_PER_HOUR n: 该账户每小时可以向服务器建立 n 个连接。
- MAX_QUERIES_PER_HOUR n: 该账户每小时可以发出 n 条语句。
- MAX_UPDATES_PER_HOUR n: 该账户每小时可以发出 n 条修改数据的语句。
- MAX_USER_CONNECTIONS n: 该账户可以向服务器建立最多 n 个同时连接。该选项在 MySQL 5.0.3 中引入。

对于 MAX_CONNECTIONS_PER_HOUR、MAX_QUERIES_PER_HOUR 和 MAX_UPDATES_PER_HOUR，值为 0 表示“无限制”。对于 MAX_USER_CONNECTIONS，值为 0 表示应用 max_user_connections 系统变量的值。

以下语句演示了 GRANT 语句的一些用法。有关其他示例，请参见第 12.4.2 节，“授予权限”。有关启用 SSL 的信息，请参见第 13.3 节，“设置安全连接”。在每种情况下，均未给出 IDENTIFIER 子句，因为假设该账户已使用 CREATE USER 创建并分配了密码。

- 允许 paul 从任何主机访问 sampdb 数据库中的所有表。以下两条语句等效，因为省略账户标识符的主机名部分等同于将主机名指定为 %：
  - GRANT ALL ON sampdb.* TO 'paul';
  - GRANT ALL ON sampdb.* TO 'paul'@'%';

- 为账户授予 menagerie 数据库中表的只读权限。lookonly 用户可以从 xyz.com 域中的任何主机连接：
  `GRANT SELECT ON menagerie.* TO 'lookonly'@'%.xyz.com';`

- 为账户授予 sampdb 数据库中 member 表的全部权限，但仅限该表。member_mgr 用户只能从单个主机连接：
  `GRANT ALL ON sampdb.member TO 'member_mgr'@'boa.snake.net';`

- 为账户授予超级用户权限，包括向其他用户授予权限的能力。用户必须从本地主机连接：
  `GRANT ALL ON *.* TO 'superuser'@'localhost' WITH GRANT OPTION;`

- 为匿名用户授予 menagerie 数据库的完全访问权限：
  `GRANT ALL ON menagerie.* TO ''@'localhost';`

- 为账户授予 privatedb 数据库的完全访问权限，但要求通过带有有效 X509 证书的 SSL 进行连接：
  `GRANT ALL ON privatedb.* TO 'paranoid'@'%.mydomain.com' REQUIRE X509;`

- 为账户授予受限访问权限，使其每小时只能发出 100 条语句，其中最多 10 条可以是更新：
  `GRANT ALL ON test.* TO 'caleb'@'localhost' WITH MAX_QUERIES_PER_HOUR 100 MAX_UPDATES_PER_HOUR 10;`

## HANDLER

```
HANDLER tbl_name OPEN [[AS] alias_name]
HANDLER tbl_name READ
{FIRST | NEXT}
[WHERE where_condition] [limit_clause]
HANDLER tbl_name READ index_name
{FIRST | NEXT | PREV | LAST | < | <= | = | >= | >} (expr_list)
[WHERE where_condition] [limit_clause]
HANDLER tbl_name CLOSE
```

HANDLER 提供了一个低级接口，用于访问 MyISAM 和 InnoDB 存储引擎，绕过优化器并直接访问表内容。要通过 HANDLER 接口访问表，首先使用 HANDLER ... OPEN 打开它。表将保持可用状态，直到您发出 HANDLER ... CLOSE 语句显式关闭它，或者连接终止。在表打开期间，使用 HANDLER ... READ 访问表的内容。

HANDLER 不提供对并发更新的保护。它不锁定表，因此在 HANDLER 打开表时，表可能会被修改，并且无法保证修改会反映在您从表中读取的行中。

## INSERT

```
INSERT [DELAYED | LOW_PRIORITY | HIGH_PRIORITY] [IGNORE] [INTO]
tbl_name [(col_list)]
VALUES (values_list) [, (...)] ...
[ON DUPLICATE KEY UPDATE col_name=expr [, col_name=expr] ...]
```

```
INSERT [DELAYED | LOW_PRIORITY | HIGH_PRIORITY] [IGNORE] [INTO]
tbl_name SET col_name=expr [, col_name=expr] ...
[ON DUPLICATE KEY UPDATE col_name=expr [, col_name=expr] ...]
```

```
INSERT [LOW_PRIORITY | HIGH_PRIORITY] [IGNORE] [INTO]
tbl_name [(col_list)]
SELECT ...
[ON DUPLICATE KEY UPDATE col_name=expr [, col_name=expr] ...]
```

将行插入现有表 tbl_name 并返回插入的行数。INSERT 语法有三种形式。

INSERT 的第一种形式需要一个 VALUES() 列表，用于指定要插入的所有值。如果未给出 col_list，则 VALUES() 列表必须为表中的每一列指定一个值。如果给出了由一个或多个逗号分隔的列名组成的 col_list，则 VALUES() 列表中必须为每一列指定一个值。列表中未命名的列将设置为其默认值。可以指定多个值列表，从而允许使用单个 INSERT 语句插入多行。

```
INSERT INTO absence (student_id, date) VALUES(14, '2008-11-03'),(34,NOW());
```

col_list 和 VALUES() 列表可以为空，可按如下方式用于创建所有列均设置为默认值的行：

```
INSERT INTO t () VALUES();
```

INSERT 的第二种形式将 SET 子句中命名的列插入到相应表达式给出的值中。未命名的列将设置为其默认值。

```
INSERT INTO absence SET student_id = 14, date = '2008-11-03';
INSERT INTO absence SET student_id = 34, date = NOW();
```

单词 DEFAULT 可用于 VALUES() 列表或 SET 子句中，以显式将列设置为其默认值，而无需知道默认值是什么。更一般地，要在表达式中引用列的默认值，可以使用 DEFAULT(col_name)。以下语句将列 i 设置为 0（如果其默认值为 NULL），否则设置为 1：

```
INSERT INTO t SET i = IF(DEFAULT(i) IS NULL, 1, 0);
```

INSERT 的第三种形式将 SELECT 语句检索到的行插入到 tbl_name 中。行必须包含与 tbl_name 中一样多的列，或者如果指定了列列表，则包含 col_list 中命名的同样多的列。当指定列列表时，列表中未命名的任何列都将设置为其默认值。

```
INSERT INTO score (student_id, score, event_id)
SELECT student_id, 100 AS score, 15 AS event_id FROM student;
```

您不能使用子查询从同一表中选择行并将其插入到该表中。

如果在执行 INSERT 时启用了严格 SQL 模式，则省略定义中没有 DEFAULT 子句的列或使用 DEFAULT 指定其值是错误的。如果插入行会导致唯一索引中出现重复键值，则 INSERT 会终止并出错，且不再插入更多行。添加 IGNORE 会导致不插入此类行且不发生错误。在严格 SQL 模式下，IGNORE 还会导致原本会终止语句的数据转换错误被视为非致命警告。在这种情况下，列将设置为最接近的合法值。

ON DUPLICATE KEY UPDATE 子句适用于会导致唯一值索引出现重复键违规的行。使用此子句，INSERT 将转换为 UPDATE，使用 UPDATE 关键字后面的列赋值修改现有行的列。如果发生了更新，则 INSERT 返回的受影响行数为 2 而不是 1。

DELAYED、LOW_PRIORITY 和 HIGH_PRIORITY 选项影响执行调度：

- DELAYED 导致行被放入队列以供稍后插入，语句立即返回，以便客户端可以继续而无需等待。但是，在这种情况下，LAST_INSERT_ID() 不会返回表中任何 auto_increment 列的自增值。DELAYED 插入适用于 MyISAM、MEMORY、ARCHIVE 和（从 MySQL 5.1.19 开始）BLACKHOLE 表。对于 INSERT INTO ... ON DUPLICATE KEY UPDATE，DELAYED 被忽略。从 MySQL 5.0.42/5.1.19 开始，如果 DELAYED 与存储函数或触发器混用（例如 INSERT 引用访问表或触发器的存储函数，或 INSERT 在存储函数或触发器内被调用），则 DELAYED 被忽略。
- LOW_PRIORITY 导致语句被推迟，直到没有客户端正在从表中读取。
- HIGH_PRIORITY 会为单条语句取消 --low-priority-updates 服务器选项的效果。（如果服务器使用此选项启动，它会降低 INSERT 和其他更新语句的优先级。）HIGH_PRIORITY 还会阻止 INSERT 与 SELECT 语句并发执行（如果原本会并发执行的话）。

LOW_PRIORITY 和 HIGH_PRIORITY 选项仅对使用表级锁定的存储引擎有效，例如 MyISAM、MEMORY 和 MERGE。

