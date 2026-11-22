

- 电子邮件地址。发布电子邮件地址将使拥有电子邮件地址的成员之间能够更轻松地相互沟通。作为联盟秘书，这些地址将使您能够以电子方式而非邮寄方式发送会员续期通知。这比去邮局更容易，而且成本也更低。您还可以使用电子邮件向成员发送其目录条目的当前内容，并要求他们根据需要更新信息。

- 邮寄地址。这是用于联系没有电子邮件（或不回复电子邮件）的成员所必需的。我们将使用街道地址、城市、州和邮政编码列。我假设所有联盟成员都居住在美国。对于成员范围国际化的组织，这一假设过于简单化。如果您想处理来自多个国家的地址，将会遇到一些棘手问题，涉及不同国家使用的不同地址格式。例如，邮政编码不是国际标准，有些国家有省份而不是州。

- 电话号码。与地址列一样，这对于联系成员很有用。

- 特殊兴趣关键字。假设每个成员都对美国历史有普遍兴趣，但成员可能也有一些特殊兴趣领域。此列记录这些兴趣。成员可以使用它来查找有相似兴趣的其他成员。（严格来说，最好有一个单独的关键字表，其行由一个关键字和关联成员的 ID 组成。但这是我不想在此处处理的复杂问题。）

### 1.4.6.1.3 创建历史联盟表

现在我们准备好创建历史联盟表了。为此，我们使用 CREATE TABLE 语句，其一般形式如下：

```
CREATE TABLE tbl_name (column_specs);
```

tbl_name 表示您要为表指定的名称；column_specs 提供表中列的规范。它还包括索引的定义（如果有的话）。索引可以加快查找速度；我们将在第 5 章“查询优化”中进一步讨论它们。

对于 president 表，按如下方式编写 CREATE TABLE 语句：

```
CREATE TABLE president
(
    last_name   VARCHAR(15) NOT NULL,
    first_name  VARCHAR(15) NOT NULL,
    suffix      VARCHAR(5) NULL,
    city        VARCHAR(20) NOT NULL,
    state       VARCHAR(2) NOT NULL,
    birth       DATE NOT NULL,
    death       DATE NULL
);
```

您可以通过几种方式执行此语句。要么手动输入，要么使用 sampdb 发行版中 create_president.sql 文件所包含的预写语句。

如果您想自己输入该语句，请调用 mysql，并将 sampdb 设为默认数据库：

```
% mysql sampdb
```

然后输入刚才所示的 CREATE TABLE 语句，包括末尾的分号，以便 mysql 知道语句在哪里结束。缩进无关紧要，您也不必在相同的位置换行。例如，如果愿意，您可以将语句作为一行长文本输入。

要使用预写描述创建 president 表，请使用 sampdb 发行版中的 create_president.sql 文件。该文件位于解压发行版时创建的 sampdb 目录中。切换到该目录，然后运行以下命令：

```
% mysql sampdb < create_president.sql
```

无论以何种方式调用 mysql，都在命令名称后的命令行上指定可能需要的任何连接参数（主机名、用户名或密码）。

现在让我们更仔细地看一下 CREATE TABLE 语句。语句中的每个列规范由列名、数据类型（列将保存的值的类型）以及可能的一些列属性组成。

president 表中使用的两种数据类型是 VARCHAR 和 DATE。VARCHAR(n) 表示列包含可变长度字符值，每个最长为 n 个字符。也就是说，它们包含大小可能变化但长度有上限的字符串。您根据预期值的长度来选择 n 的值。state 定义为 VARCHAR(2)；使用两个字符的缩写输入州只需要这个。其他字符串值列需要更宽以容纳更长的值。

我们使用的另一种数据类型是 DATE。不出所料，此类型表示列保存日期值。然而，可能会让您惊讶的是日期的表示格式。MySQL 期望日期以 'CCYY-MM-DD' 格式编写，其中 CC、YY、MM 和 DD 分别表示世纪、世纪内的年份、月份和日期。这是日期表示的 SQL 标准（也称为 'ISO 8601 格式'）。例如，要在 MySQL 中指定 '2005 年 7 月 18 日'，您使用 '2005-07-18'，而不是 '07-18-2005' 或 '18-07-2005'。

我们为 president 表中的列使用的唯一属性是 NULL（值可以缺失）和 NOT NULL（值必须填写）。大多数列都是 NOT NULL，因为我们始终要求为它们提供值。可以有 NULL 值的两个列是 suffix（大多数名字没有后缀）和 death（对于在世总统，没有死亡日期）。

对于 member 表，CREATE TABLE 语句如下：

```
CREATE TABLE member
(
member_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
PRIMARY KEY (member_id),
last_name VARCHAR(20) NOT NULL,
first_name VARCHAR(20) NOT NULL,
suffix VARCHAR(5) NULL,
expiration DATE NULL,
email VARCHAR(100) NULL,
street VARCHAR(50) NULL,
city VARCHAR(50) NULL,
state VARCHAR(2) NULL,
zip VARCHAR(10) NULL,
phone VARCHAR(20) NULL,
interests VARCHAR(255) NULL
);
```

与之前一样，您可以手动将该语句输入 mysql，也可以使用预写文件。sampdb 发行版中包含 member 表 CREATE TABLE 语句的文件是 create_member.sql。要使用它，请执行此命令：

```
% mysql sampdb < create_member.sql
```

从数据类型角度来看，member 表中除两列外的大多数列并不十分有趣，因为它们被创建为可变长度字符串。例外是 member_id 和 expiration，它们分别用于保存序列号和日期。

member_id 会员编号列的主要考虑是其每个值都应是唯一的，以避免成员之间的混淆。AUTO_INCREMENT 列在这里很有用，因为这样我们可以在添加新成员时让 MySQL 自动为我们生成唯一编号。尽管它只包含数字，但 member_id 的定义有几个部分：

- INT 表示列保存整数（没有小数部分的数值）。
- UNSIGNED 不允许负值。
- NOT NULL 要求列值必须填写。这防止在没有 ID 号的情况下创建成员。
- AUTO_INCREMENT 是 MySQL 中的一个特殊属性。它表示列保存序列号。AUTO_INCREMENT 机制的工作原理如下：如果在创建新成员表行时未为 member_id 列提供值，MySQL 会自动生成下一个序列号并将其分配给该列。如果显式将 NULL 值分配给该列，也会发生这种特殊行为。AUTO_INCREMENT 功能使为每个新成员分配唯一 ID 变得容易，因为 MySQL 为我们生成这些值。

PRIMARY KEY 子句表示 member_id 列已编入索引以允许快速查找。它还设置了列中每个值必须是唯一的约束。后一个属性对于成员 ID 值很有用，因为它防止我们错误地两次使用相同的 ID。此外，MySQL 要求每个 AUTO_INCREMENT 列都有某种索引，因此没有索引的表定义将是非法的。（任何 PRIMARY KEY 列也必须是 NOT NULL，因此如果我们从 member_id 定义中省略 NOT NULL，MySQL 会自动添加它。）

如果您不理解关于 AUTO_INCREMENT 和 PRIMARY KEY 的那些内容，只需将其视为一种生成索引 ID 号的神奇方式。值具体是什么并不特别重要，只要它们对每个成员都是唯一的即可。（当您准备好了解有关如何使用 AUTO_INCREMENT 列的更多信息时，第 3 章“数据类型”将详细介绍它们。）

expiration 列是 DATE 类型。它允许 NULL 值，因此其默认值也是 NULL。NULL 表示未输入日期。这样做的原因是，如前所述，我们使用约定，即 expiration 可以为 NULL 以指示哪些成员拥有终身会员资格。

既然您已要求 MySQL 创建几个表，请检查以确保它按预期完成。在 mysql 中，发出以下语句以查看 president 表的结构：

```
mysql> DESCRIBE president;
```

| Field | Type | Null | Key | Default | Extra |
|---|---|---|---|---|---|
| last_name | varchar(15) | NO | | | |
| first_name | varchar(15) | NO | | | |
| suffix | varchar(5) | YES | | NULL | |
| city | varchar(20) | NO | | | |
| state | varchar(2) | NO | | | |
| birth | date | NO | | | |
| death | date | YES | | NULL | |

如果发出 DESCRIBE member 语句，mysql 将为您显示 member 表的类似信息。

当您忘记表中某个列的名称，或需要知道其数据类型或宽度等信息时，DESCRIBE 很有用。它还可用于查找 MySQL 在表行中存储列的顺序。当您发出期望列值按默认列顺序列出的 INSERT 或 LOAD DATA 语句时，该顺序很重要。

DESCRIBE 生成的信息可以通过不同方式获取。它可以缩写为 DESC，或写成 EXPLAIN 或 SHOW 语句。以下语句均为同义语：

```
DESCRIBE president;
DESC president;
EXPLAIN president;
SHOW COLUMNS FROM president;
SHOW FIELDS FROM president;
```

