# ## Full outer join

![](bbox=[0.04, 0.15, 0.16, 0.29])

General form:

```
FROM <libref>table<alias> FULL JOIN <libref>table<alias>
ON <table/alias.column> expression
OPERATOR <table/alias.column| expression
<, table/alias JOIN KEYWORD table/alias ON join condition...>
<LOGICAL OPERATOR condition...>
```

A full outer join includes rows from each of two tables that do not have matching rows. Essentially, it is a complete record of the rows in each table with column values where available. If we use our modified orders table as part of a full join, we can easily see what happens. Notice in the next example that both books without an entry in the stock table and books without an entry in the orders table are included in this report.

> **Tip:** What is the difference between a full outer join and a Cartesian product? A Cartesian product matches each row in one table to every row in the other table. The number of rows returned by the query will always equal the number of rows in the first table multiplied by the number of rows in the second table.

A full outer join matches rows in the two tables based on the join criteria and includes extra entries for those rows without a match. The number of rows returned by the query cannot be predicted without detailed information on the values stored in the columns used to construct the join.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1 'All general and missing book category orders and stock';

SELECT stock.title "Title" format=$40.,
 sum(orders.quantity) "# Sold" format=8.0,
 sum(orders.totsale) "Total Sale" format=Dollar10.2
FROM bluesky.stock FULL JOIN bluesky.orders
 ON stock.prodcode = orders.prodcode
WHERE stock.category IN ('', 'general')
GROUP BY stock.title;
```