
## 6 筛选条件

**引入的关键词**

WHERE · TOP · LIKE

到目前为止，我们看到的 SELECT 语句总是返回表中的每一行。在现实情况中，这种情况很少发生。人们通常只对检索符合特定条件的数据感兴趣。例如，如果你正在选择订单，你可能只想看到满足某些条件的订单。在查看产品时，通常只想查看特定类型的产品。很少有人希望简单地看到所有内容。你对数据的兴趣通常指向该数据的一个小子集，以便分析或查看某个特定方面。

### 应用筛选条件

SQL 中的筛选条件以 WHERE 子句开始。WHERE 关键词完成了选择行子集的任务。这是 SELECT 语句的一般格式，包括 WHERE 子句和之前讨论过的其他子句：

```sql
SELECT columnlist
FROM tablelist
WHERE condition
ORDER BY columnlist
```

如图所示，WHERE 子句必须始终位于 FROM 和 ORDER BY 子句之间。事实上，如果使用任何子句，它都必须按照上面所示的顺序出现。

让我们看一个例子，取自本 Sales 表中的数据：

| SalesID | FirstName | LastName | QuantityPurchased | PricePerItem |
|---|---|---|---|---|
| 1 | Andrew | Li | 4 | 2.50 |
| 2 | Carol | White | 10 | 1.25 |
| 3 | James | Carpenter | 5 | 4.00 |

我们从一条带有简单 WHERE 子句的语句开始：

```sql
SELECT
FirstName,
LastName,
QuantityPurchased
FROM Sales
WHERE LastName = 'Carpenter'
```

输出是：

| FirstName | LastName | QuantityPurchased |
|---|---|---|
| James | Carpenter | 5 |

因为 WHERE 子句规定只选择 LastName 等于 'Carpenter' 的行，所以表中三行中只返回了一行。请注意，LastName 列的期望值被引号包围，因为 LastName 是一个字符列。对于数字字段，不需要引号。例如，以下 SELECT 同样有效并返回相同的数据：

```sql
SELECT
FirstName,
LastName,
QuantityPurchased
FROM Sales
WHERE QuantityPurchased = 5
```

### WHERE 子句运算符

在上面的语句中，WHERE 子句中使用等号 (=) 作为运算符。等号表示相等测试。上面显示的一般格式要求 WHERE 子句后面跟一个条件。这个条件由运算符及其两侧的表达式组成。

以下是可用于 WHERE 子句中的基本运算符列表：

| WHERE 运算符 | 含义 |
|---|---|
| = | 等于 |
| <> | 不等于 |
| > | 大于 |
| < | 小于 |
| >= | 大于或等于 |
| <= | 小于或等于 |

更高级的运算符将在下一章介绍。

等于 (=) 和不等于 (<>) 运算符的含义应该是很明显的。这里有一个使用“大于”运算符的 WHERE 子句示例，取自相同的 Sales 表：

```sql
SELECT
FirstName,
LastName,
QuantityPurchased
FROM Sales
WHERE QuantityPurchased > 6
```

结果是：

| FirstName | LastName | QuantityPurchased |
| --- | --- | --- |
| Carol | White | 10 |

在这个例子中，只有一行满足 QuantityPurchased 列大于 6 的条件。尽管不太常用，但使用“大于”运算符与文本列也是可能的。这个例子：

```sql
SELECT
FirstName,
LastName
FROM Sales
WHERE LastName > 'K'
```

返回：

| FirstName | LastName |
| --- | --- |
| Andrew | Li |
| Carol | White |

因为测试的是姓氏大于 K，所以它只返回 Li 和 White，而不包括 Carpenter。当应用于文本字段时，大于和小于运算符表示按值的字母顺序进行选择。在这种情况下，返回 Li 和 White，因为字母表中 L 和 W 位于 K 之后。

### 限制行数

有时我们可能想选择表中行的一小个子集，但不关心返回哪些行。假设我们有一个包含 50,000 行的表，只想查看几行数据以了解其外观。为此目的使用 WHERE 子句没有意义，因为我们不关心返回哪些特定行。

对于这种情况，解决方案是使用特殊关键词来指定返回的行数限制。这是另一种语法因数据库而异的情况。在 Microsoft SQL Server 中，完成此限制的关键词是 TOP。一般格式是：

```sql
SELECT
TOP number columnlist
FROM tablelist
```

#### 数据库差异：MySQL 和 Oracle

MySQL 使用关键词 LIMIT 而不是 TOP。一般格式是：

```sql
SELECT columnlist
FROM tablelist
LIMIT number
```

Oracle 使用关键词 ROWNUM 而不是 TOP。ROWNUM 关键词必须在 WHERE 子句中指定，如下所示：

```sql
SELECT columnlist
FROM tablelist
WHERE ROWNUM <= number
```

假设我们想查看表的前 10 行。完成此操作的 SELECT 看起来像这样：

```sql
SELECT
TOP 10 *
FROM table
```

此语句返回表中前 10 行的所有列。与任何没有 ORDER BY 子句的 SELECT 语句一样，无法预测将返回哪 10 行行。这取决于数据在表中的物理存储方式。

类似地，我们可以列出要返回的具体列：

```sql
SELECT
TOP 10
column1,
column2
FROM table
```

本质上，TOP 关键词实现了与 WHERE 子句类似的功能，因为它返回指定表中的一个小行子集。但是，请记住，使用 TOP 关键词返回的行在统计意义上并不是真正的随机样本。它们只是根据数据在数据库中的物理存储方式而符合资格的前几行。

### 带有排序的行限制

TOP 关键词的另一个用途是与 ORDER BY 子句结合使用，以根据指定条件获取具有最高值的指定数量的行。这种类型的数据选择通常被称为 Top N 选择。这是一个例子，取自这个 Books 表：

| BookID | Title | Author | CurrentMonthSales |
|---|---|---|---|
| 1 | Pride and Prejudice | Austen | 15 |
| 2 | Animal Farm | Orwell | 7 |
| 3 | Merchant of Venice | Shakespeare | 5 |
| 4 | Romeo and Juliet | Shakespeare | 8 |
| 5 | Oliver Twist | Dickens | 3 |
| 6 | Candide | Voltaire | 9 |
| 7 | The Scarlet Letter | Hawthorne | 12 |
| 8 | Hamlet | Shakespeare | 2 |

假设我们想查看当前月份销量最高的三本书。实现此操作的 SELECT 是：

```sql
SELECT
TOP 3
Title AS 'Book Title',
CurrentMonthSales AS 'Quantity Sold'
FROM Books
ORDER BY CurrentMonthSales DESC
```

输出是：

| Book Title | Quantity Sold |
|---|---|
| Pride and Prejudice | 15 |
| The Scarlet Letter | 12 |
| Candide | 9 |

让我们详细检查此语句。第二行的 TOP 3 表示只返回三行数据。要问的主要问题是它如何确定要显示哪三行。答案在于 ORDER BY 子句。如果没有 ORDER BY 子句，SELECT 将简单地返回任意三行数据。然而，这不是我们想要的。我们要找的是销量最高的三行。为此，我们需要按 CurrentMonthSales 列降序排列。为什么是降序？当数据按降序排列时，最大的数字最先出现。如果我们按升序排列，我们会得到销量最少的书，而不是最多的书。

现在让我们给这个场景再增加一点曲折。假设我们只想查看莎士比亚的哪本书卖得最多。为了实现这一点，我们需要添加一个 WHERE 子句，如下所示：

```sql
SELECT
TOP 1
Title AS 'Book Title',
CurrentMonthSales AS 'Quantity Sold'
FROM Books
WHERE Author = 'Shakespeare'
ORDER BY CurrentMonthSales DESC
```

这将返回以下数据：

| Book Title | Quantity Sold |
| --- | --- |
| Romeo and Juliet | 8 |

WHERE 子句添加了只看莎士比亚书籍的资格。我们还修改了 TOP 关键词以指定 TOP 1，表示我们只想看一行数据。

### 模式匹配

现在我们转向一种数据检索未精确定义的情况。我们经常想基于与单词或短语的不精确匹配来查看数据。例如，你可能对查找名称中包含“bank”一词的公司感兴趣。通过短语内的不精确匹配选择数据通常被称为*模式匹配*。在 SQL 中，LIKE 运算符在 WHERE 子句中使用，使我们能够找到列值的一部分的匹配。LIKE 运算符需要使用特殊的通配符来指定匹配应如何工作。让我们从以下 Movies 表开始一个例子。

| MovieID | MovieTitle | Rating |
| --- | --- | --- |
| 1 | Love Actually | R |
| 2 | North by Northwest | Not Rated |
| 3 | Love and Death | PG |
| 4 | The Truman Show | PG |
| 5 | Everyone Says I Love You | R |
| 6 | Down with Love | PG-13 |
| 7 | Finding Nemo | G |

我们第一个使用 LIKE 运算符的例子是：

```sql
SELECT
MovieTitle AS 'Movie'
FROM Movies
WHERE MovieTitle LIKE '%LOVE%'
```

