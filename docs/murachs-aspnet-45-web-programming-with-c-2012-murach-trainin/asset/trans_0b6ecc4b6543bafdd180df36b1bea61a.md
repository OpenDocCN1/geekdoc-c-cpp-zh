

## 如何使用 SQL 处理关系数据库中的数据

要访问或更新关系数据库中的数据，您使用一种称为 SQL（结构化查询语言）的标准语言。在实际应用中，SQL 的发音要么按字母 S-Q-L 读，要么读作 sequel，本节中的写法假设采用 sequel 发音。在接下来的主题中，您将学习用于检索和更新数据的四条 SQL 语句：Select、Insert、Update 和 Delete 语句。

虽然 SQL 是一种标准语言，但每个 DBMS 都可能拥有自己的 SQL 方言，其中包含对标准语言的扩展。因此，使用 SQL 时，需要确保所使用的方言是您的 DBMS 支持的。在本章及全书中，所有 SQL 示例均针对 Microsoft SQL Server 的方言，该方言称为 Transact-SQL。

## 如何查询单个表

图 12-5 展示了如何使用 Select 语句查询数据库中的单个表。在此图顶部的语法摘要中，您可以看到 Select 子句命名要检索的列，而 From 子句命名包含这些列的表。您还可以编写 Where 子句，为要选择的行提供条件。并且可以编写 Order By 子句，指定结果应按其排序的一个或多个列，并说明每个列应按升序还是降序排列。

如果您研究语法摘要下方的 Select 语句，可以了解其工作原理。在此处，Select 语句从 Products 表中检索三列。只有当行的 CategoryID 列的值为 "props" 时，它才会选择该行。并且它按 UnitPrice 对返回的行进行排序，因此最便宜的产品排在最前面。

此图还显示了 Select 语句返回的结果表，或结果集。结果集是在数据库中临时创建的逻辑表。当应用程序从数据库请求数据时，它会接收到一个结果集。

尽管此处未显示，但您应该意识到，结果集可以包含从表中其他列计算得出的列。例如，您可以通过将该表中的 OnHand 列乘以 UnitPrice 列，在 Products 表中为每个产品创建一个总值列。这种类型的列称为计算列，仅存在于查询结果中。

## Select 语句的简化语法

```
Select column-1 [, column-2]...
From table-1
[Where selection-criteria]
[Order By column-1 [Asc|Desc] [, column-2 [Asc|Desc]]...]
```

## 从 Products 表中检索并排序所选列和行的 Select 语句

```
Select ProductID, Name, UnitPrice
From Products
Where CategoryID = 'props'
Order By UnitPrice
```

## Select 语句定义的结果集

| ProductID | Name | UnitPrice |
|---|---|---|
| ske101 | 等身骷髅 | 14.95 |
| rat01 | 丑陋的老鼠 | 14.99 |
| rat02 | 更丑陋的老鼠 | 19.99 |
| cat01 | 精神错乱的猫 | 19.99 |
| am01 | 弗雷迪手臂 | 20.95 |
| head01 | 迈克尔头 | 29.99 |
| head02 | 锯头 | 29.99 |
| bat01 | 飞蝙蝠 | 69.99 |

## 概念

- 要访问和更新关系数据库中的数据，您使用结构化查询语言，即 SQL（读作 sequel 或字母 S-Q-L）。
- Select 语句是一种 SQL 语句，用于从数据库获取数据，并在结果表（或结果集）中返回它。结果集是由 Select 语句请求的所有列和行组成的逻辑行集。
- 结果集可以包含从表中其他列计算得出的计算列。
- 要选择表中的所有列，可以使用星号 (*) 代替列名。例如，此语句将选择 Products 表中的所有列：
  `Select * From Products`

但是，此技术通常不用于生产应用程序，因为它可能会检索比所需更多的数据，或者在表结构更改时引入错误。

## 如何连接两个或多个表中的数据

图 12-6 展示了用于从两个表中检索数据的 Select 语句语法。这种操作称为连接，因为两个表的数据被连接到一个单一的结果集中。例如，此图中的 Select 语句将 Categories 和 Products 表中的数据连接到一个单一的结果集中。

内连接是最常见的连接类型。使用内连接时，只有当连接中两个表的相关列匹配时，这些表中的行才会包含在结果集中。这些匹配列在 Select 语句的 From 子句中指定。例如，在此图的 Select 语句中，只有当 Categories 表中 CategoryID 列的值与 Products 表中一个或多个行的 CategoryID 列的值匹配时，Categories 和 Products 表中的行才会包含在内。如果某个特定类别没有任何产品，则该类别不会包含在结果集中。

请注意，此语句的 Select 子句未指示每个列包含在哪个表中。这是因为每个列仅存在于其中一个表中。但是，如果某个列同时存在于两个表中，则需要指示要从哪个表中检索该列。例如，如果要从 Categories 表中检索 CategoryID 列，则需要将该列编码如下：

```
Categories.CategoryID
```

尽管此图展示了如何连接两个表的数据，但您应该知道，可以扩展此语法以连接更多表的数据。例如，如果要将 LineItems 表中的数据包含在此图所示的结果中，可以将 Select 语句的 From 子句编码如下：

```
From Categories
    Inner Join Products
        On Categories.CategoryID = Products.CategoryID
    Inner Join LineItems
        On Products.ProductID = LineItems.ProductID
```

然后，在 Select 语句的列列表中，可以包含 LineItems 表中的任何列。

## 用于连接两个表的 Select 语句语法

```
Select column-list
From table-1
[Inner] Join table-2
On table-1.column-1 {=|<|>|<>|>=|<=} table-2.column-2
[Where selection-criteria]
[Order By column-list]
```

## 连接 Products 和 Categories 表数据的 Select 语句

```
Select ShortName, ProductID, Name, UnitPrice
From Categories Inner Join Products
On Categories.CategoryID = Products.CategoryID
Order By Categories.CategoryID
```

## Select 语句定义的结果集

| | 简称 | 产品ID | 名称 | 单价 |
|---|---|---|---|---|
| 1 | 服装 | franck01 | 弗兰肯斯坦 | 39.99 |
| 2 | 服装 | hippie01 | 嬉皮士 | 79.99 |
| 3 | 服装 | jar01 | 贾贾 | 53.99 |
| 4 | 服装 | martian01 | 马丁 | 63.99 |
| 5 | 服装 | pow01 | 奥斯汀·鲍尔斯 | 75.99 |
| 6 | 服装 | super01 | 超人 | 39.99 |
| 7 | 特效 | tim01 | T&L 机器 | 99.99 |
| 8 | 特效 | fog01 | 雾机 | 34.99 |
| 9 | 特效 | fogJu01 | 雾液 (1qt) | 9.99 |
| 10 | 特效 | skullFog01 | 头骨雾机 | 39.95 |
| 11 | 特效 | str01 | 迷你频闪灯 | 13.99 |
| 12 | 特效 | bl01 | 黑光灯 | 19.99 |
| 13 | 面具 | fred01 | 弗雷迪 | 29.99 |
| 14 | 面具 | mum01 | 木乃伊 | 39.99 |
| 15 | 面具 | vader01 | 达斯·维德... | 19.99 |
| 16 | 道具 | rat01 | 丑陋的老鼠 | 14.99 |
| 17 | 道具 | rat02 | 更丑陋的老鼠 | 19.99 |
| 18 | 道具 | skel01 | 等身骷髅... | 14.95 |
| 19 | 道具 | head01 | 迈克尔头 | 29.99 |
| 20 | 道具 | head02 | 锯头 | 29.99 |
| 21 | 道具 | cat01 | 精神错乱的猫 | 19.99 |
| 22 | 道具 | am01 | 弗雷迪手臂 | 20.95 |
| 23 | 道具 | bas01 | 飞蝙蝠 | 63.99 |

## 概念

- 连接允许您将两个或多个表的数据合并到一个单一的结果集中。
- 最常见的连接类型是内连接。这种连接仅在相关列匹配时才返回两个表中的行。

