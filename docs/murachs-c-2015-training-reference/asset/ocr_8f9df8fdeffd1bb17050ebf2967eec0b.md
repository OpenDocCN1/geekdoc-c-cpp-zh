# How to add a single row

# The syntax of the Insert statement for adding a single row

```
Insert [Into] table-name [(column-list)]
Values (value-list)
```

# A statement that adds a single row to the Products table

```
Insert Into Products (ProductCode, Description, UnitPrice, OnHandQuantity)
Values ('CS15', 'Murach's C# 2015', 56.50, 3000)
```

# How to update rows

# The syntax of the Update statement

```
Update table-name
Set expression-1 [, expression-2]...
[Where selection-criteria]
```

# A statement that updates the UnitPrice column for a specified product

```
Update Products
Set UnitPrice = 54.00
Where ProductCode = 'MCCP'
```

# How to delete rows

# The syntax of the Delete statement

```
Delete [From] table-name
[Where selection-criteria]
```

# A statement that deletes a specified customer

```
Delete From Customers
Where CustomerID = 558
```

# Description

+   - You use the Insert, Update, and Delete statements to maintain the data in a database table.
+   - The Insert statement can be used to add one or more rows to a table. Although the syntax shown above is for adding just one row, there is another syntax for adding more than one row.
+   - The Update and Delete statements can be used to update or delete one or more rows in a table using the syntax shown above.