
在执行插入操作时，可以使用类似的技术。添加行时，可以在一个特殊列中标记插入的确切日期和时间。如果后来确定该行是错误添加的，你可以查找在指定时间范围内添加的所有行并删除它们。

更新数据时问题会更复杂。通常，建议维护一个单独的表，用于保存预期更新事务的数据。如果发生任何类型的错误，你可以回到事务表，查找被修改数据的前后值，并利用这些值撤销之前的错误。

上述策略只是你可以采用的众多方法中的几种。该主题远远超出了本书的范围。底线是：更新数据时要谨慎。与许多用户友好的桌面应用程序不同，SQL 没有撤销命令。

## 插入数据

SQL 提供了 INSERT 关键字，用于向表中添加数据。执行 INSERT 有两种基本方式：

- 插入 INSERT 语句中列出的特定数据
- 插入从 SELECT 语句获得的数据

我们先从一个示例开始，展示如何插入数据，其中数据值在 INSERT 语句中指定。假设我们有一个 Clients 表，其中已经包含以下数据：

| 客户ID | 名 | 姓 | 州 |
|---|---|---|---|
| 1 | Joyce | Bentley | TN |
| 2 | Miguel | Ramirez | PA |
| 3 | Ellen | Baker | OR |

还假设第一列 ClientID 是该表的主键。在第 1 章和第 2 章中，我们谈到主键强制要求表中的每一行都必须能够被唯一标识。我们还提到，主键列通常被指定为自增列。这意味着，当向表中添加行时，它们会被自动分配一个数字。

假设 ClientID 被定义为自增列，这意味着当我们向 Clients 表添加行时，不需要为 ClientID 列指定值。每向表中添加一行，它都会被自动确定。我们只需要为其他三列指定值。

接下来，我们执行一个过程，向表中添加两个新客户：来自俄亥俄州的 Claudia Davis 和来自加利福尼亚州的 Ingrid Krause。以下语句执行插入：

```
INSERT INTO Clients
(FirstName, LastName, State)
VALUES
('Claudia', 'Davis', 'OH'),
('Ingrid', 'Krause', 'CA')
```

插入后，表中包含：

| 客户ID | 名 | 姓 | 州 |
|----------|-----------|----------|-------|
| 1        | Joyce     | Bentley  | TN    |
| 2        | Miguel    | Ramirez  | PA    |
| 3        | Ellen     | Baker    | OR    |
| 4        | Claudia   | Davis    | OH    |
| 5        | Ingrid    | Krause   | CA    |

需要作几点解释。首先，请注意 VALUES 关键字用作要插入表中的值列表的前缀。该语句将每一行数据列在单独的一组括号中。来自俄亥俄州的 Claudia Davis 位于一组括号中；Ingrid Krause 位于另一组括号中。两组之间用逗号分隔。如果我们只需要添加一行，那么只需要一组括号。

### 数据库差异：Oracle

Oracle 不支持自增列。

此外，Oracle 不允许在 VALUES 关键字后指定多行。前面的示例需要拆分为两条语句，如下所示：

```
INSERT INTO Clients
(FirstName, LastName, State)
VALUES
('Claudia', 'Davis', 'OH');
INSERT INTO Clients
(FirstName, LastName, State)
VALUES
('Ingrid', 'Krause', 'CA');
```

另请注意，VALUES 关键字之后的数据元素顺序与 INSERT INTO 之后列列表中列出的列顺序相对应。列本身列出的顺序不必与数据库中的顺序相同。换句话说，上面的插入也可以用以下语句同样轻松地完成：

```
INSERT INTO Clients
(State, LastName, FirstName)
VALUES
('OH', 'Davis', 'Claudia'),
('CA', 'Krause', 'Ingrid')
```

在这次 INSERT 中，我们将 State 列列在第一位，而不是最后一位。同样，列出的列顺序并不重要。

总之，INSERT INTO 语句的一般格式为：

```
INSERT INTO table
(columnlist)
VALUES
(RowValues1),
(RowValues2)
[repeat any number of times]
```

columnlist 中的列必须与 RowValues 中的列相对应。

此外，如果 columnlist 中的所有列都按照它们在数据库中实际存在的相同顺序列出，并且表中没有自增列，那么可以不指定 columnlist 而执行 INSERT INTO 语句。然而，强烈不建议这样做，因为它容易出错。

也可以使用不指定所有列的 INSERT 语句。在这种情况下，未指定的列会被赋予 NULL 值。例如，假设我们想向 Clients 表中为名为 Deepak Gupta 的客户再插入一行。但是，我们不知道 Deepak 所在的州。以下是该 INSERT：

```
INSERT INTO Clients
(FirstName, LastName)
VALUES
('Deepak', 'Gupta')
```

之后，他在表中的行将显示为：

| 客户ID | 名 | 姓 | 州 |
| --- | --- | --- | --- |
| 6 | Deepak | Gupta | NULL |

因为我们没有为这一新行的 State 列指定值，所以它被赋予了 NULL 值。

INSERT INTO 语句有两种变体。第二种格式适用于插入从 SELECT 语句获得的数据的情况。这意味着，不是在 VALUES 关键字后列出数据元素，而是用一条获取所需值的 SELECT 语句来代替。

举例来说，假设我们有另一个名为 NewClients 的表，其中保存着我们想插入 Clients 表的数据。NewClients 表可能如下所示：

| 州 | 姓名1 | 姓名2 |
| --- | --- | --- |
| RI | Roberto | Harris |
| PA | Beata | Kowalski |
| RI | Galina | Melnyk |

如果我们想把 NewClients 表中来自罗德岛州（RI）的所有客户添加到 Clients 表，以下语句可以实现该目标：

```
INSERT INTO Clients
(FirstName, LastName, State)
SELECT
Name1,
Name2,
State
FROM NewClients
WHERE State = 'RI'
```

执行此 INSERT 后，Clients 表包含：

| 客户ID | 名 | 姓 | 州 |
| --- | --- | --- | --- |
| 1 | Joyce | Bentley | TN |
| 2 | Miguel | Ramirez | PA |
| 3 | Ellen | Baker | OR |
| 4 | Claudia | Davis | OH |
| 5 | Ingrid | Krause | CA |
| 6 | Deepak | Gupta | NULL |
| 7 | Roberto | Harris | RI |
| 8 | Galina | Melnyk | RI |

上面的 INSERT 只是用 SELECT 语句替代了 VALUES 子句。正如预期的那样，Beata Kowalski 没有被添加到 Clients 表，因为她不在罗德岛州。另请注意，Clients 表和 NewClients 表中的列名并不完全相同。只要列按正确的对应顺序列出，列名并不重要。

## 删除数据

删除数据比添加数据简单得多。DELETE 语句用于处理删除。执行 DELETE 时，它删除整行，而不是行中的单个列。一般格式为：

```
DELETE
FROM table
WHERE condition
```

下面是一个简单示例。假设我们想从前面提到的 Clients 表中删除客户位于罗德岛州的行。实现此操作的语句是：

```
DELETE
FROM Clients
WHERE State = 'RI'
```

就这么简单。如果你想在执行前面的 DELETE 之前测试其结果，可以简单地用 SELECT 替代 DELETE，如下所示：

```
SELECT
COUNT(*)
FROM Clients
WHERE State = 'RI'
```

这会提供即将被删除的行数，从而为删除操作提供一定程度的验证。

还有一种值得提及的删除数据选项。如果你想删除单个表中的所有数据，可以使用 TRUNCATE TABLE 语句删除所有内容。与 DELETE 语句相比，TRUNCATE TABLE 的优点是速度快得多。与 DELETE 不同，TRUNCATE TABLE 不会记录事务结果。我们还没有讨论数据日志过程，但这是大多数数据库提供的一项功能，使数据库管理员能够在系统崩溃和其他类似问题发生时恢复数据库。

如果你想删除 Clients 表中的所有行，可以执行以下语句：

```
TRUNCATE TABLE Clients
```

这与以下语句的结果相同：

```
DELETE
FROM Clients
```

DELETE 和 TRUNCATE TABLE 之间的另一个细微差别是，TRUNCATE TABLE 会重置用于自增列的值。DELETE 不会影响这些值。

## 更新数据

更新数据的过程包括指定要更新哪些列，以及选择行的逻辑。UPDATE 语句的一般格式为：

```
UPDATE table
SET Column1 = Expression1,
Column2 = Expression2
[repeat any number of times]
WHERE condition
```

该语句与基本 SELECT 类似，不同之处在于使用 SET 关键字为指定列分配新值。WHERE 条件指定要更新哪些行，但 UPDATE 语句可以同时更新多个列。如果要更新多个列，SET 关键字只列出一次，但所有更新表达式之间必须用逗号分隔。
