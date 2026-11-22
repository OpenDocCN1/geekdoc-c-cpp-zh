

##################################
# 主键 = 表名 . ID
# 主键始终是第一个字段
# 所有主键自动编号
# 所有字段名使用驼峰命名
# 仅关联表使用下划线
# 外键已标明，尽管 mySQL 不一定总是强制执行
# 每个用作外键引用的表都有一个 name 字段
##################################

##################################
# 维护
##################################

```
use ph_6;
DROP TABLE IF EXISTS badSpy;
DROP TABLE IF EXISTS agent;
DROP TABLE IF EXISTS operation;
DROP TABLE IF EXISTS specialty;
DROP TABLE IF EXISTS agent_specialty;
DROP TABLE IF EXISTS spyFirst;
```

请注意，我指定了一系列约定。这些自我施加的规则有助于使我的数据库更易于管理。有些规则目前可能还不太明白（例如，我还没有说明什么是外键），但重要的是，我已经明确列出了一些日后有帮助的规则。

然后，代码指定数据库，如果表已存在则将其删除。这种行为确保我从全新的数据版本开始。这也非常适合测试，因为你可以使用处于已知状态的数据库开始每个测试。

## 创建 agent 表

规范化的 agent 表非常简单。实际表格如表 11.5 所示。

agent 表中仅保留的数据是代理人的姓名和一个用于操作的数值字段。operationID 字段用作将 agent 表和 operation 表粘合在一起的粘合剂。

我添加了一些内容来改进创建 agent 表的 SQL 代码。

### 表 11.5 代理人表

| 代理人ID | 姓名 | 操作ID | 生日 |
|---|---|---|---|
| 1 | Bond | 1 | 1961-08-30 |
| 2 | Falcon | 1 | 1975-05-23 |
| 3 | Cardinal | 2 | 1979-01-27 |
| 4 | Blackford | 2 | 1956-10-16 |
| 5 | Rahab | 3 | 1981-09-14 |

这些改进增强了 agent 表的行为，并极大地简化了表格。

```
############################
# build agent table
############################

CREATE TABLE agent (
    agentID int(11) NOT NULL AUTO_INCREMENT,
    name varchar(50) default NULL,
    operationID int(11) default NULL,
    birthday date,
    PRIMARY KEY (agentID),
    FOREIGN KEY (operationID) REFERENCES operation (operationID)
);
```

请回顾，表中的第一个字段通常称为主键。主键必须是唯一的，并且每条记录都必须有一个主键。

- 我按照特殊约定为每个主键命名。主键名称始终以表名开头，以 ID 结尾。我添加此约定是因为在编写处理此数据的程序时，这能让事情变得更容易。
- NOT NULL 修饰符要求你在字段中填入一个值。在实践中，这确保了该表的所有记录都必须有一个主键。
- AUTO_INCREMENT 标识符是一种特殊工具，如果未指定值，它允许 MySQL 为该字段选择一个新值。这将确保所有条目都是唯一的。事实上，当设置 AUTO_INCREMENT 时，你无法手动向该字段添加值。
- 我在 CREATE TABLE 语句末尾添加了一个指示符，以表明 agentID 是 agent 表的主键。

![](img/0491b556bd59d854a92ff3f00714cc3a_424_0.png)

并非所有数据库都以与 MySQL 相同的方式使用 AUTO_INCREMENT 功能，但大多数都提供替代方案。如果你不使用 MySQL，可能需要查找其他自动生成键的方法。请查看你所使用的 DBMS 的帮助系统，以了解任何特定的特性。

- FOREIGN KEY 引用表明 operationID 字段充当对 operation 表的引用。某些数据库使用此信息来加强关系。即使数据库不使用此信息，它也可以作为字段用途的有用文档。

### 向 agent 表插入值

agent 表的 INSERT 语句有一个新技巧，这得益于主键的 AUTO_INCREMENT 属性。

```
INSERT INTO agent VALUES(
 NULL, 'Bond', 1, '1961-08-30'
);
```

主键使用 NULL 值进行初始化。这可能令人惊讶，因为主键被明确设计为永远不包含空值。由于 agentID 字段设置为 AUTO_INCREMENT，空值会自动替换为未使用的整数。此技巧确保每个主键值都是唯一的。

### 将 BIRTHDAY 转换为 AGE

agent 数据中一个明显的变化是包含生日，而不是代理人的年龄。这反映了数据设计中的另一个重要理念：不要存储应该计算的数据。代理人的年龄是动态的，这会导致问题。但是，你可以存储代理人的生日（不会改变），并从这些基本信息中计算代理人的年龄（以及其他潜在有用的详细信息）。

### 介绍 SQL 函数

SQL 内置了许多函数，允许你以各种方式操作数据。表 11.6 说明了一些常用的 SQL 函数。

其中许多函数用于处理日期和时间，这（如你稍后将看到）非常有用。

生日值存储在 agent 表中，但你需要确定代理人的年龄，可能以年和月为单位。

| 函数 | 描述 |
| :--- | :--- |
| CONCAT(A, B) | 将两个字符串值连接起来以创建单个字符串输出。通常用于将两个或多个字段合并为一个 |
| FORMAT(X, D) | 将数字 X 格式化为 D 位有效数字 |
| CURDATE(), CURTIME() | 返回当前日期或时间 |
| NOW() | 将当前日期和时间作为一个值返回 |
| MONTH(), DAY(), YEAR(), WEEK(), WEEKDAY() | 从日期值中提取给定部分 |
| HOUR(), MINUTE(), SECOND() | 从时间值中提取给定部分 |
| DATEDIFF(A, B) | 确定两个日期之间的差异，通常用于计算年龄 |
| SUBTIME(A, B) | 确定两个时间之间的差异 |
| FROM_DAYS(INT) | 将整数天数转换为日期值 |

### 查找当前日期

首先使用 NOW() 函数检索当前日期和时间。

```
SELECT NOW()
NOW()
2008-07-11 21:55:51
```

### 使用 DATEDIFF() 确定年龄

这些值本身并不十分有用，但你可以将 NOW() 返回的日期与代理人的生日进行比较，以确定代理人的年龄。

```
SELECT
    name,
    NOW(),
    birthday,
    DATEDIFF(NOW(),birthday)
FROM agent;
```

DATEDIFF() 函数接受两个日期值，并以天数返回它们之间的差异。（参见表 11.7。）

| 姓名 | 当前日期 | 生日 | DATEDIFF(NOW(),birthday) |
|---|---|---|---|
| Bond | 2008-07-11 21:53:42 | 1961-08-30 | 17117 |
| Falcon | 2008-07-11 21:53:42 | 1975-05-23 | 12103 |
| Cardinal | 2008-07-11 21:53:42 | 1979-01-27 | 10758 |
| Blackford | 2008-07-11 21:53:42 | 1956-10-16 | 18896 |
| Rahab | 2008-07-11 21:53:42 | 1981-09-14 | 9797 |

### 对函数结果进行数学运算

当然，这只算有点意思。你可以对结果进行一些数学运算，以按年计算年龄，如表 11.8 所示：

```
SELECT
    name,
    NOW(),
    birthday,
    DATEDIFF(NOW(),birthday) / 365 AS age
FROM agent;
```

| 姓名 | 当前日期 | 生日 | 年龄 |
|---|---|---|---|
| Bond | 2008-07-11 21:59:27 | 1961-08-30 | 46.8959 |
| Falcon | 2008-07-11 21:59:27 | 1975-05-23 | 33.1589 |
| Cardinal | 2008-07-11 21:59:27 | 1979-01-27 | 29.4740 |
| Blackford | 2008-07-11 21:59:27 | 1956-10-16 | 51.7699 |
| Rahab | 2008-07-11 21:59:27 | 1981-09-14 | 26.8411 |

![](img/0491b556bd59d854a92ff3f00714cc3a_426_0.png)

请注意，有时闰年可能会让 DATEDIFF 函数感到困惑，这可能导致计算相差几天。

### 将天数转换为日期

大多数标准数学运算在 SQL 中都有效，但有一种更好的方法。你可以使用 FROM_DAYS() 函数将天数转换回日期，如表 11.9 所示。

```
SELECT
name,
NOW(),
birthday,
DATEDIFF(NOW(), birthday) as daysOld,
FROM_DAYS(DATEDIFF(NOW(), birthday))
FROM agent;
```

| 姓名 | 当前日期 | 生日 | 天数 | FROM_DAYS(DATEDIFF(NOW(), birthday)) |
|---|---|---|---|---|
| Bond | 2008-07-11 22:02:01 | 1961-08-30 | 17117 | 0046-11-12 |
| Falcon | 2008-07-11 22:02:01 | 1975-05-23 | 12103 | 0033-02-19 |
| Cardinal | 2008-07-11 22:02:01 | 1979-01-27 | 10758 | 0029-06-15 |
| Blackford | 2008-07-11 22:02:01 | 1956-10-16 | 18896 | 0051-09-26 |
| Rahab | 2008-07-11 22:02:01 | 1981-09-14 | 9797 | 0026-10-28 |

### 从日期中提取年和月

FROM_DAYS() 计算将年龄返回为仿佛是古代世界的日期，但现在你可以使用适当的函数提取年和月，如表 11.10 所示：

```
SELECT
name,
NOW(),
birthday,
FROM_DAYS(DATEDIFF(NOW(), birthday)) as age,
YEAR(FROM_DAYS(DATEDIFF(NOW(), birthday))) as years,
MONTH(FROM_DAYS(DATEDIFF(NOW(), birthday))) as months
FROM agent;
```

