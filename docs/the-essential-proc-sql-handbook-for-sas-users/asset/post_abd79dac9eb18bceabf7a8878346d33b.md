
| procode | ord_date | clientno |
|---|---|---|
| 600125 | 01FEB04 | 8003 |
| 600780 | 01FEB04 | 4008 |
| 100406 | 07MAR04 | 3007 |
| 100345 | 10MAR04 | 7008 |

| clientno | company |
|---|---|
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Singapore |

| procode | title |
|---|---|
| 100340 | Geology: Volcanos |
| 100345 | Science of Biology |
| 100406 | Science and Technology |
| 100601 | Free Thinking in Mathematics |

| clientno | city |
|---|---|
| 2010 | Chicago |
| 3007 | Cambridge |
| 4008 | Singapore |
| 5005 | Adelaide |

Tip: The number of expressions required in a WHERE clause to form an equijoin between n tables is n-1.

## FROM-ON clause equijoins

```
SELECT
INTO
FROM
WHERE
GROUP BY
HAVING
ORDER BY
USING
```

```
General form:
FROM <libref>.<table alias> <INNER> JOIN <libref>.<table alias>
ON <table alias>.<column> | <expression> = <table alias>.<column> | <expression>
<, table JOIN KEYWORD table ON join condition...>
<LOGICAL OPERATOR condition...>
```

An equijoin can also be constructed using the FROM and ON clauses. Both of the tables are listed on the FROM clause, but they are separated by a JOIN keyword rather than the usual comma. The JOIN expression is immediately followed by an ON clause that indicates the columns to be linked or matched.

The next example shows a query that joins the stock and orders tables using an INNER JOIN keyword and an ON clause. A WHERE clause has also been added to the query, limiting the categories of books selected to those in the arts and general categories. The DISTINCT keyword is added to eliminate duplicate books from the result set; duplicates occur if a book has been ordered more than once. The query shown in the next example produces the same output as those in the example above.

```
TITLE1 "All general and arts books for which there are orders";
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
SELECT DISTINCT orders.prodcode "Product Code" FORMAT=$15.,
stock.category "Category" FORMAT=$10.,
stock.title "Title" FORMAT=$40.
FROM bluesky.stock INNER JOIN bluesky.orders
ON stock.prodcode=orders.prodcode
WHERE stock.category = 'arts' OR stock.category = 'general'
ORDER BY 2,3;
```

| Product Code | Category | Title |
|---|---|---|
| 300678 | arts | Decorative Arts |
| 300289 | arts | Democracy in America |
| 300456 | arts | The Ultimate Philosophy |
| 300680 | arts | The Underground Economy |
| 600489 | general | Mountaineering Skills |
| 600125 | general | The Maestro |
| 600780 | general | Women Writers |

Tip: There are two important rules to remember when using the ON clause:

- The ON clause is only allowed if a form of the JOIN keyword is included between two tables in a FROM clause.
- There must be one ON join criterion for every two tables linked by a JOIN keyword.

As with the WHERE clause version of a join, aliases can be used with the ON clause format. The next example contains a variation of the above SQL query, rewritten with aliases in place.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'All general and arts books';
SELECT o.prodcode "Product Code" FORMAT=$15.,
       s.category "Category" FORMAT=$10.,
       s.title "Title" FORMAT=$40.
FROM bluesky.stock s JOIN bluesky.orders o
ON s.prodcode = o.prodcode
WHERE s.category IN ('arts','general')
ORDER BY 2;
```

All general and arts books

| Product Code | Category | Title |
|---|---|---|
| 300680 | arts | The Underground Economy |
| 300678 | arts | Decorative Arts |
| 300456 | arts | The Ultimate Philosophy |
| 300680 | arts | The Underground Economy |
| 300456 | arts | The Ultimate Philosophy |
| 300289 | arts | Democracy in America |
| 300456 | arts | The Ultimate Philosophy |
| 600780 | general | Women Writers |
| 600489 | general | Mountaineering Skills |
| 600125 | general | The Maestro |
| 600125 | general | The Maestro |
| 600125 | general | The Maestro |
| 600125 | general | The Maestro |

The next example presents a simple SELECT statement that includes an equijoin based on an ON clause. The ON clause stipulates that the clientno column in the orders and client tables will be used to construct the join.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Product orders by company';

SELECT orders.prodcode label="Product Code" FORMAT=$8.,
orders.ord_date "Date Ordered" FORMAT=date9.,
client.company "Company" FORMAT=$40.

FROM bluesky.orders JOIN bluesky.client
ON orders.clientno = client.clientno
WHERE month(ord_date)=4
ORDER BY 1;
```

| Product Code | Date Ordered | Company |
|---|---|---|
| 200145 | 12APR2004 | Chicago State University |
| 200507 | 08APR2004 | National University of Singapore |
| 300456 | 10APR2004 | Heymann's |
| 400100 | 11APR2003 | University of Adelaide |
| 400128 | 11APR2003 | Cosmos 2000 |
| 400128 | 12APR2004 | Chicago State University |
| 500238 | 12APR2004 | University of Adelaide |
| 600489 | 12APR2004 | Cosmos 2000 |

> **Tip:** The keywords JOIN and INNER JOIN are synonymous; most programmers find the JOIN keyword sufficient.

When multiple tables are joined through an ON clause, special care must be taken. Recall that only two tables can be referenced in a FROM clause join expression, and the ON clause must immediately follow. Additional criteria must be added to one or more of the ON clauses to ensure that the joined tables from each step are joined together.

The next example shows a three-table join using the ON clause. In this example, the *stock* and *orders* tables are joined using the product code (prodcode) column. The *client* table and the *orders* tables are then joined using the client number (clientno) column. The results of the query are included in the example.

Notice that the second ON clause adds another join criterion to link the *orders* table in the second join to the *orders* table in the first join on both the *prodcode* and *clientno* columns. The *orders* table is assigned two different aliases because it is referenced more than once in the clause.

> **Tip:** All ON clause alias and table references must occur AFTER the table has appeared in a FROM clause. In the next example the additional criteria linking the *prodcode* column in *order1* to *prodcode* in *order2* cannot be included on the first ON clause because the *order2* alias has not yet been created.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'All General Book Orders - Order, Stock and Client tables';
SELECT    client.company "Company" FORMAT=$20.,
         order2.clientno "Client #" FORMAT=10.,
         order1.prodcode "Product Code" FORMAT=$15.,
         stock.title "Title" FORMAT=$20.
FROM      bluesky.stock JOIN bluesky.orders order1
ON stock.prodcode=order1.prodcode,

      bluesky.client JOIN bluesky.orders order2
ON order2.clientno = client.clientno
AND order1.prodcode = order2.prodcode
AND order1.clientno = order2.clientno
WHERE     stock.category = 'general';
```

All General Book Orders - Order, Stock and Client tables

| Company | Client # | Product Code | Title |
| --- | --- | --- | --- |
| Heffers Booksellers | 3007 | 600125 | The Maestro |
| Lawrence Books | 8003 | 600125 | The Maestro |
| National University | 4008 | 600125 | The Maestro |
| Chicago State Univer | 2010 | 600125 | The Maestro |
| Cosmos 2000 | 7008 | 600489 | Mountaineering Skill |
| National University | 4008 | 600780 | Women Writers |

## Chapter 5 Working with Two or More Tables

**Tip:** A `JOIN` expression must be immediately followed by an `ON` clause related to the expression. An implicit `AND` does not exist between `FROM-ON` join expressions, so additional criteria must be added to link the results of each join expression.

When more than two tables are joined, a *comma* is added to the end of the first `ON` clause, and the next two tables linked by a `JOIN` keyword are added with another `ON` clause.

A multitable join constructed using an `ON` clause is difficult both to write and understand. Specifying your join conditions for two or more tables in a `WHERE` clause results in a superior query for readability. You are also less likely to make an error in the construction of your joins.

In the next example the same query as above is presented using the `WHERE` clause to construct the join. It is both easier to understand and write. All of the tables from which data is drawn are included in a single `FROM` clause. Moreover, the set of criteria required to construct the joins are together in the `WHERE` clause, and each table is referenced only once.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT client.company "Company" FORMAT=$20.,
orders.clientno "Client #" FORMAT=10.,
orders.prodcode "Product Code" FORMAT=$15.,
stock.title "Title" FORMAT=$20.
FROM bluesky.stock, bluesky.orders,
bluesky.client
WHERE orders.clientno = client.clientno
and stock.prodcode=orders.prodcode
and stock.category = 'general';
```

| Company | Client # | Product Code | Title |
| --- | --- | --- | --- |
| Chicago State Univer | 2010 | 600125 | The Maestro |
| Cosmos 2000 | 7008 | 600489 | Mountaineering Skill |
| Heffers Booksellers | 3007 | 600125 | The Maestro |
| Lawrence Books | 8003 | 600125 | The Maestro |
| National University | 4008 | 600125 | The Maestro |
| National University | 4008 | 600780 | Women Writers |
