```
CONSTRAINT FKProductCategory_foreign key (CategoryID)
references Categories(CategoryID)
)
```

# Constraints

There are two primary constraints for databases: primary key and foreign key. The primary key constraint specifies the column or columns of a table in which duplicate values are prohibited and a non-null value is required. The product ID in a product table and the order number in an order table are both examples of primary keys. Foreign keys are values that exist as primary keys elsewhere in the database. For instance, the customer number column in an order table is an example of a foreign key because its value must exist in the customer table also.

Column names can be aliased within a SELECT statement. These aliases propagate into the data objects and onto the bound controls by default. Thus, the following SELECT statement, used to fill a DataTable object bound to a DataGrid control, would provide the results shown in Figure 6.8:

```
SELECT P.ProductID as ID
, P.ProductName as Name
, C.CategoryName as Category
FROM Products P
JOIN Categories C on C.CategoryID = P.CategoryID
```

The primary reason to use column aliases is to provide column names for calculated columns and literals or to resolve ambiguous names; it is not the preferred way to specify a column title of a DataGrid column. Rather, using the DataGridColumnStyle object, covered in Chapter 4, is the preferred way to set DataGrid column names because it is independent of the underlying SELECT statement.

# 6.3.3 SQL Server CE Query Analyzer

The primary utility tool for viewing and querying a SQL Server CE database is the SQL Server CE Query Analyzer. Like its counterpart for SQL Server, the SQL Server CE Query Analyzer provides a convenient way to create and submit ad hoc queries.