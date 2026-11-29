

## 右连接

之前的 SELECT 语句使用了 LEFT JOIN 关键字。关于右连接的好消息是，它们在概念上与左连接完全相同。左连接和右连接之间的唯一区别在于连接中两个表的列出顺序。

在左连接中，主表列在 LEFT JOIN 关键字的左侧。次要表（可能包含也可能不包含匹配的行）列在 LEFT JOIN 关键字的右侧。

在右连接中，主表列在 RIGHT JOIN 关键字的右侧。次要表列在 RIGHT JOIN 关键字的左侧。这就是唯一的区别。

之前 SELECT 语句中的 FROM 子句和连接如下：

```
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID
LEFT JOIN Refunds
ON Orders.OrderID = Refunds.OrderID
```

使用 RIGHT JOIN 关键字的等价逻辑是：

```
FROM Refunds
RIGHT JOIN Orders
ON Orders.OrderID = Refunds.OrderID
RIGHT JOIN Customers
ON Customers.CustomerID = Orders.CustomerID
```

请注意，只有表格在 RIGHT JOIN 前后列出的顺序才有意义。ON 关键字之后列出的列顺序没有意义。因此，上述代码也等价于：

```
FROM Refunds
RIGHT JOIN Orders
ON Refunds.OrderID = Orders.OrderID
RIGHT JOIN Customers
ON Orders.CustomerID = Customers.CustomerID
```

从本质上讲，如果你熟悉 LEFT JOIN，那么完全没必要使用 RIGHT JOIN 关键字。任何可以用 RIGHT JOIN 指定的内容都可以表示为 LEFT JOIN。因此，我们建议坚持使用 LEFT JOIN，因为它通常更直观。因为我们从左到右阅读，所以自然地会先列出更重要或主表。

### 外连接中的表顺序

我们之前指出，内连接中指定表的顺序并不重要。外连接则不然，因为左连接或右连接中列出表的顺序很重要。同时，在有三个或更多表的情况下，列出表也有一定灵活性。如果需要，可以互换 LEFT（或 RIGHT）JOIN 关键字的顺序。

让我们再次回顾之前 select 语句中的原始 FROM 子句和连接：

```
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID
LEFT JOIN Refunds
ON Orders.OrderID = Refunds.OrderID
```

我们已经看到，Refunds 表可以列在第一位，Customers 表列在最后一位，只要一切都转换为右连接，如下所示：

```
FROM Refunds
RIGHT JOIN Orders
ON Orders.OrderID = Refunds.OrderID
RIGHT JOIN Customers
ON Customers.CustomerID = Orders.CustomerID
```

是否可以首先列出 Customers 表，然后是 Refunds 表，最后列出 Orders 表？是的，只要你愿意混合使用左右连接并添加一些括号即可。以下代码与上述代码等价：

```
FROM Customers
LEFT JOIN (Refunds
RIGHT JOIN Orders
ON Orders.OrderID = Refunds.OrderID)
ON Customers.CustomerID = Orders.CustomerID
```

原本相当简单的语句现在变得不必要地复杂了。我们展示这种逻辑只是为了指示什么是不应该做的，而且因为你在审查代码时可能会遇到这种情况。我们的建议是坚持使用 LEFT JOIN 关键字，并在设计包含多个表的复杂 FROM 子句时避免使用括号。

### 全连接

除了左连接和右连接外，还有一种额外的外连接类型，称为全连接。我们已经看到，在左连接和右连接中，一个表是主表，另一个是次要表。或者可以说，一个表是必需的，另一个是可选的，这意味着在匹配两个表时，次要（或可选）表中的行不一定存在。

在内连接中，两个表都是主表（或必需的）。在匹配两个表时，必须有匹配项才能选中数据行。

在全连接中，两个表都是次要表（或可选的）。在这种情况下，如果我们正在匹配表 A 和表 B 中的行，那么我们将显示：1) 表 A 中的所有行，即使在表 B 中没有匹配的行，以及 2) 表 B 中的所有行，即使在表 A 中没有匹配的行。

> **数据库差异：MySQL**
>
> 与 SQL Server 或 Oracle 不同，MySQL 不支持全连接。

让我们看一个示例，其中我们正在匹配这两个表中的行。首先，我们有这个 Movies 表：

| MovieID | MovieTitle | Rating |
|---|---|---|
| 1 | Love Actually | R |
| 2 | North by Northwest | Not Rated |
| 3 | Love and Death | PG |
| 4 | The Truman Show | PG |
| 5 | Everyone Says I Love You | R |
| 6 | Down with Love | PG-13 |
| 7 | Finding Nemo | G |

其次，这里有一个 Ratings 表，包含来自美国电影协会（MPAA）的评级描述：

| RatingID | Rating | RatingDescription |
|---|---|---|
| 1 | G | General Audiences |
| 2 | PG | Parental Guidance Suggested |
| 3 | PG-13 | Parents Strongly Cautioned |
| 4 | R | Restricted |
| 5 | NC-17 | Under 17 Not Admitted |

Movies 表包含数据库中电影列表以及每部电影的 MPAA 评级。Ratings 表包含评级及其描述的列表。假设我们要找出这两个表之间的所有匹配。我们将使用 FULL JOIN 来显示 Movies 表中的所有行以及 Ratings 表中的所有行。全连接将显示所有行，即使未找到来自另一个表的匹配项。SELECT 语句如下所示：

```sql
SELECT
RatingDescription AS 'Rating Description',
MovieTitle AS 'Movie'
FROM Movies
FULL JOIN Ratings
ON Movies.Rating = Ratings.Rating
ORDER BY RatingDescription, MovieTitle
```

该语句的输出是：

| Rating Description | Movie |
|---|---|
| NULL | North by Northwest |
| General Audiences | Finding Nemo |
| Parental Guidance Suggested | Love and Death |
| Parental Guidance Suggested | The Truman Show |
| Parents Strongly Cautioned | Down with Love |
| Restricted | Everyone Says I Love You |
| Under 17 Not Admitted | NULL |

注意数据中有两个 NULL 单元格，这是使用 FULL JOIN 的直接结果。在第一种情况下，*North by Northwest* 没有显示评级，因为 Ratings 表中没有该电影的匹配行。在第二种情况下，"Under 17 Not Admitted" 评级描述没有显示电影，因为 Movies 表中没有匹配该评级的行。

顺便提一下，请注意我们选择不在 *column_list* 中使用表别名或指定表名。例如，我们原样列出了列 MovieTitle，没有使用完全限定名称（Movies.MovieTitle）。这是因为这些列仅存在于一个表中，因此指定列名时不会产生混淆。

全连接在实践中很少使用，简单的原因是这种表间关系相对少见。从本质上讲，全连接显示两个表之间双向都有不匹配的数据。我们通常只对两个表之间完全匹配（内连接）或可能单侧匹配（左连接或右连接）的数据感兴趣。

## 交叉连接

本章要讨论的最后一种连接类型是交叉连接，它既不是内连接也不是外连接。从本质上讲，交叉连接是一种在表明示两个表之间没有任何关系的情况下连接两个表的方法。由于未说明关系，交叉连接将生成表之间行的所有组合。在技术术语中，这被称为*笛卡尔积*。如果一个表有三行，第二个表有四行，并且这些表进行交叉连接，结果将有 12 行。由于这种连接的冷僻性质，它在实践中很少使用。

