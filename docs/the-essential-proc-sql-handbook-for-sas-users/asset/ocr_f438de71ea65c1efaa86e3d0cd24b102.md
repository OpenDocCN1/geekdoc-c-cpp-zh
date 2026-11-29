# Left and right outer joins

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

FROM		<table><alias> LEFT JOIN | RIGHT JOIN
		<table> <alias>
ON		<table[alias.]column | expression
		OPERATOR <table[alias.]column | expression
		<table[alias JOIN KEYWORD table[alias ON join condition]...>
		<LOGICAL OPERATOR condition...>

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