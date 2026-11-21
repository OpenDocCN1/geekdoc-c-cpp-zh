

## Select 语句的简化语法

```
Select column-1 [, column-2]...
From table-1
[Where selection-criteria]
[Order By column-1 [Asc|Desc] [, column-2 [Asc|Desc]]...]
```

## 从 Customers 表中检索并排序选定列和行的 Select 语句

```
Select Name, City
From Customers
Where State = 'WA'
Order By Name
```

## Select 语句定义的结果集

| 姓名 | 城市 |
| :--- | :--- |
| Allen, Craig | Pullman |
| Artalco, S. | Seattle |
| Cassara, Glenn | Van |
| Graka, Eric | Seattle |
| Hester, Maurice | Kennewick |
| Howell, Kim | Renton |
| McMillen, G. | Kirkland |
| Millard, Dwayne | Seattle |
| Oneil, RI | Olympia |
| Seaver, Glenda | Mountlake Terrace |
| Smith, Lloyd | Pullman |
| Sundaram, Kelly | Oregon |

## 概念

- Select 语句的结果是一个结果表，即结果集，如上所示。结果集是由 Select 语句请求的所有列和行组成的逻辑行集。
- Select 子句列出要包含在结果集中的列。该列表可以包含从其他列计算得出的计算列。
- From 子句指定将从中检索数据的表。
- Where 子句提供一个条件，用于指定应检索哪些行。要检索表中的所有行，请省略 Where 子句。
- Order By 子句列出用于对结果排序的列，并指示每个列是按升序还是降序排序。
- 要选择表中的所有列，可以使用星号 (*) 代替列名。例如，此语句将选择 Customers 表中的所有列：
  `Select * From Customers`

## 如何连接两个或多个表中的数据

图 17-8 展示了用于从两个表中检索数据的 Select 语句语法。这种操作称为连接，因为两个表的数据被连接到一个结果集中。例如，此图中的 Select 语句将 InvoiceLineItems 和 Products 表的数据连接到一个结果集中。

内部连接是最常见的连接类型。使用内部连接时，只有当连接中两个表的相关列匹配时，这些行才会包含在结果集中。这些匹配列在 Select 语句的 From 子句中指定。例如，在此图的 Select 语句中，只有当 Products 表中 ProductCode 列的值与 InvoiceLineItems 表中一行或多行的 ProductCode 列的值匹配时，InvoiceLineItems 和 Products 表的行才会包含在内。

请注意，Select 子句中的每个列都有限定词，以指示该列将从哪个表中检索。例如，InvoiceID、ProductCode、UnitPrice 和 Quantity 列从 InvoiceLineItems 表中检索，但 Description 列来自 Products 表。仅对同时存在于两个表中的列需要限定词。在此例中，只有 ProductCode 列需要限定词，因为 InvoiceLineItems 和 Products 表都有一个名为 ProductCode 的列。但是，我建议您限定所有列，以清楚每个列将从哪个表中检索。

虽然此图展示了如何连接两个表的数据，但您应该知道，可以扩展此语法以连接更多表的数据。例如，如果您想将 Invoices 表的数据与 InvoiceLineItems 和 Products 数据一起包含在内，可以编写如下 From 子句：

```
From Invoices
    Inner Join InvoiceLineItems
        On Invoices.InvoiceID = InvoiceLineItems.InvoiceID
    Inner Join Products
        On InvoiceLineItems.ProductCode =
            Products.ProductCode
```

然后，在 Select 语句的列列表中，可以包含 Invoices、InvoiceLineItems 和 Products 表中的任何列。

## 连接两个表的 Select 语句语法

```
Select column-list
From table-1
   [Inner] Join table-2
   On table-1.column-1 [=|<|>|<>|>=|<=] table-2.column-2
   [Where selection-criteria]
   [Order By column-list]
```

## 连接 InvoiceLineItems 和 Products 表数据的语句

```
Select InvoiceLineItems.InvoiceID, InvoiceLineItems.ProductCode,
   Products.Description, InvoiceLineItems.UnitPrice,
   InvoiceLineItems.Quantity
From InvoiceLineItems
   Inner Join Products
   On Products.ProductCode = InvoiceLineItems.ProductCode
Where InvoiceID = 46
```

## Select 语句定义的结果集

| 发票 ID | 产品代码 | 描述 | 单价 | 数量 |
|---|---|---|---|---|
| 46 | A4VB | Murach's ASP.NET 4 Web Programming with VB 2010 | 56.50 | 1 |
| 46 | DB2R | DB2 for the COBOL Programmer, Part 2 (2nd Edition) | 45.00 | 1 |
| 46 | SO12 | Murach's SQL Server 2012 | 57.50 | 1 |
| 46 | VB10 | Murach's Visual Basic 2010 | 56.50 | 1 |

## 概念

- 连接允许您将两个或多个表的数据合并到一个结果集中。
- 最常见的连接类型是 *内部连接*。这种连接仅在相关列匹配时才返回两个表的行。

## 如何在表中添加、更新和删除数据

图 17-9 展示了 SQL Insert、Update 和 Delete 语句的基本语法。使用这些语句可以向表中添加新行，更新现有行中的数据，并删除现有行。

要向表中添加单行，请指定要向其添加行的表名、要为其提供数据的列名以及这些列的值。例如，此图中的语句向 Products 表添加一行。如果要为表中的所有列提供值，可以省略列名。但是，如果这样做，必须确保以表中列出现的相同顺序指定值。为避免错误，我建议您始终编写列列表。

请注意，如果表包含标识列，则不应在 Insert 语句中为该列提供值。相反，SQL Server 在插入行时会为标识列生成一个值。

另请注意，可以使用单引号来标识字符串。例如，ProductCode 列的字符串用单引号括起来。但是，如果字符串值包含单引号，可以编写两个单引号。例如，Description 列的字符串使用两个单引号来标识 Murach's 中的单引号。

要更改表中一个或多个列的值，请使用 Update 语句。在此语句中，指定要更新的表名、指示要更改哪些列以及如何更改的表达式，以及标识要更改的行的条件。在此图的示例中，Update 语句将产品代码为 MCCP 的产品的 UnitPrice 列更改为 54.00。

要从表中删除行，请使用 Delete 语句。在此语句中，指定要从中删除行的表以及指示要删除的行的条件。此图中的 Delete 语句删除 Customers 表中客户 558 的所有行。

### 如何添加单行

添加单行的 Insert 语句语法

```
Insert [Into] table-name [(column-list)]
Values (value-list)
```

向 Products 表添加单行的语句

```
Insert Into Products (ProductCode, Description, UnitPrice, OnHandQuantity)
Values ('CSE2', 'Murach's C# 2012', 58.50, 3000)
```

### 如何更新行

Update 语句语法

```
Update table-name
Set expression-1 [, expression-2]...
[Where selection-criteria]
```

更新指定产品 UnitPrice 列的语句

```
Update Products
Set UnitPrice = 54.00
Where ProductCode = 'MCCP'
```

### 如何删除行

Delete 语句语法

```
Delete [From] table-name
[Where selection-criteria]
```

删除指定客户的语句

```
Delete From Customers
Where CustomerID = 558
```

### 说明

- 使用 Insert、Update 和 Delete 语句来维护数据库表中的数据。
- Insert 语句可用于向表中添加一行或多行。虽然上面显示的语法仅用于添加单行，但还有另一种语法用于添加多行。
- Update 和 Delete 语句可使用上面显示的语法来更新或删除表中的一行或多行。

