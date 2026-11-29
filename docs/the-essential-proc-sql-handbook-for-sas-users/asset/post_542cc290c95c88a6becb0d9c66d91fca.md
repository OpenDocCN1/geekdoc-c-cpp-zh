
## Left and right outer joins

General form:

```
SELECT
INTO
FROM
ON
WHERE
GROUP BY
HAVING
ORDER BY
USING;
```

- `FROM <table><alias> LEFT JOIN | RIGHT JOIN`
  - `<table> <alias>`
- `ON <table[alias.]column | expression`
  - `OPERATOR <table[alias.]column | expression`
  - `<table[alias JOIN KEYWORD table[alias ON join condition]...>`
  - `<LOGICAL OPERATOR condition...>`

If a left or right join is specified, all records in one table will be retrieved. This is true regardless of whether a matching value for that record exists in the table to which it is joined. If a left join is specified, all rows in the table to the left of join keyword will be retrieved; if a right join is specified, all rows in the table to the right of the join keyword will be retrieved.

> **Tip:** What's the difference between a left join and a right join? They both retrieve rows that would otherwise be excluded from an equijoin. Rows in one table are retrieved even if there is not a corresponding entry in the second table.

The LEFT and RIGHT keywords indicate the position of the table from which all rows are to be retrieved, relative to the join keyword.

The next example shows a standard equijoin between the *stock* and *orders* tables of the Bluesky Publishing Company. The query limits the report to the Bluesky Publishing Company and to the general category of book titles for which orders have been placed by clients. The report includes details on the number of books sold and the total sale price.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\*";
TITLE1 'Sales of General Category Books';
SELECT stock.title "Title" format $40., sum(orders.quantity) "# Sold" format 8.0,
sum(orders.totsale) "Total Sale" format Dollar10.2
FROM bluesky.stock INNER join bluesky.orders
ON stock.prodcode= orders.prodcode
WHERE stock.category='general'
GROUP BY stock.title;
```

### Sales of General Category Books

| Title | # Sold | Total Sale |
| :--- | :--- | :--- |
| Mountaineering Skills | 25 | $137.50 |
| The Maestro | 1062 | $12,345.90 |
| Women Writers | 103 | $885.80 |

But what if you want your report to include all general category books, including those for which orders have not been placed? The equijoin in the previous example excludes all rows in the stock table that do not have a corresponding entry in the orders table. The equijoin criterion specifies that books must occur at least once in the orders table or they are not retrieved.

The general category books in the stock table are shown below together with a portion of the orders table showing the orders placed for general books. The highlighted rows in the stock table are book entries that do not have a corresponding entry in the orders table. As a result, they have not been included in the report shown in the preceding example. To correctly retrieve all books and report all orders, an outer-join is necessary.

**Table name: STOCK**

| prodcode | category | title |
| :--- | :--- | :--- |
| 600123 | general | Risks in Life - % Gain or Loss |
| 600780 | general | Women Writers |
| 600451 | general | Greece and Beyond |
| 600489 | general | Mountaineering Skills |
| 600125 | general | The Maestro |

**Table name: ORDERS**

| prodcode | quantity | totsale |
| :--- | :--- | :--- |
| 600125 | 350 | 2432.50 |
| 600125 | 12 | 83.40 |
| 600780 | 103 | 885.80 |
| 600125 | 100 | 1250.00 |
| 600489 | 25 | 137.50 |
| 600125 | 600 | 8580.00 |

The query has been rewritten to include a left outer join in the next example. The resulting report now shows all general category book titles that the BlueSky Publishing Company has in stock together with the sales details. The stock table may contain records that do not match a record in the orders table. The stock table is to the left of the join keyword; therefore a left join is required.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Sales of General Category Books';

SELECT stock.title "Title" format= $40.,
        sum(orders.quantity) "# Sold" format= 8.0,
        sum(orders.totsale) "Total Sale" format= Dollar10.2
FROM bluesky.stock LEFT JOIN bluesky.orders
     ON stock.prodcode = orders.prodcode
WHERE stock.category='general'
GROUP BY stock.title;
```

![](img/7f8c1489153dfbbd285318e55a852e80_218_0.png)

> **Tip:** All rows in the table that precede the LEFT JOIN keyword are reported even if they do not have a corresponding entry in the table to which they are joined. The query can be rewritten to use a right join if the position of the *stock* and *orders* tables are reversed in the FROM clause.

These forms of joins can be useful when checking the integrity of your tables. For example, if an accidental entry were made in the *orders* table for a book that is not listed in the *stock* table, an equijoin would not reveal the error. In the next example a right join between the *stock* and the *orders* tables allows us to check for orders that contain product codes that are not in the *stock* table. Notice that the results include a record with sale information but a missing title.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'All general and missing book category orders and stock';

SELECT   stock.title "Title" format= $40.,
         sum(orders.quantity) "# Sold" format= 8.0,
         sum(orders.totsale) "Total Sale" format= Dollar10.2

FROM     bluesky.stock RIGHT JOIN bluesky.orders
         ON stock.prodcode = orders.prodcode

WHERE    stock.category IN ('', 'general')
GROUP BY stock.title;
```

### All general and missing book category orders and stock

| Title | # Sold | Total Sale |
| :--- | :--- | :--- |
| Mountaineering Skills | 400 | $13,600.00 |
| The Maestro | 25 | $137.50 |
| Women Writers | 1062 | $12,345.90 |
| | 103 | $885.80 |

> **Caution:** If you add a WHERE clause to a query used to check for data integrity errors, you have to build your condition so that a missing or incorrect entry will meet the criteria. Without the addition of a blank category to the IN values in the previous example, books without entries in the *stock* table, the very ones we're looking for, would not meet the criteria. It is often easier when checking the integrity of your tables to exclude a WHERE clause criterion.

> **Tip:** To prevent an order for a nonexistent book from occurring, a foreign key relationship between the prodcode columns in the *stock* and the *orders* tables could be used. Refer to Chapter 6, “Creating and Managing Tables and Views,” for more information on the use of foreign keys for data integrity.

## Full outer join

![](img/7f8c1489153dfbbd285318e55a852e80_220_0.png)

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
