# How to join related data from two or more tables

Figure 12-6 presents the syntax of the SELECT statement for retrieving related data from two tables. This type of operation is called a join because the data from the two tables is joined together into a single result set. For example, the SELECT statement in this figure joins data from the Categories and Products tables into a single result set.

An inner join is one of the most common types of joins. When you use an inner join, rows from the two tables in the join are included in the result set only if their related columns match. These matching columns are specified in the FROM clause of the SELECT statement. In the SELECT statement in this figure, for example, rows from the Categories and Products tables are included only if the value of the CategoryID column in the Categories table matches the value of the CategoryID column in one or more rows in the Products table. If there aren’t any products for a particular category, that category won’t be included in the result set.

Notice that the SELECT clause in this statement doesn’t indicate which table contains each column. That’s because each of the columns exists in only one of the tables. If a column existed in both tables, however, you would need to indicate which table you wanted to retrieve the column from. If you wanted to retrieve the CategoryID column from the Categories table, for example, you would need to code that column like this:

```
Categories.CategoryID
```

Although this figure shows how to join data from two tables, you should know that you can extend this syntax to join data from additional tables. If, for example, you want to include data from the LineItems table in the results shown in this figure, you can code the FROM clause of the SELECT statement like this:

```
FROM Categories
    INNER JOIN Products
    ON Categories.CategoryID = Products.CategoryID
    INNER JOIN LineItems
    ON Products.ProductID = LineItems.ProductID
```

Then, in the column list of the SELECT clause, you can include any of the columns in the LineItems table.