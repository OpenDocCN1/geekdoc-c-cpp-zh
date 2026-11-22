# Queries that Aggregate

Aggregation means adding, and grouping results of COUNT, SUM, AVERAGE, MIN, and MAX functions. Aggregation queries add one or two more clauses than those presented in Figure B-8. Figure B-12 shows the GROUP BY and HAVING clauses.

The GROUP BY clause must refer to all nonaggregated columns in the SELECT list, because they're not unique, and there's no sense in returning all the rows when you need only one row with the nonunique columns and the aggregated result. The GROUP BY clause instructs the database to do exactly that: return only distinct versions of nonunique columns with the aggregated result columns. As you can see in Figure B-12, the GROUP BY clause runs after the query has identified all rows and columns. The COUNT function takes an asterisk (*) as its single argument. The * represents an indirection operator that points to rows returned by the query. The * is equivalent to the ROWID pseudocolumn in Oracle. It counts rows whether a row contain any values or not.

> NOTE
> The asterisk (*) is one of the places where the concept of indirection and a pointer shows itself in databases.

After the database returns the aggregated result set, the HAVING clause filters the result set. In the example, it returns only those aggregated results that have two or more rows in the table. The ORDER BY clause then sorts the return set.

The following list qualifies the ANSI SQL pattern for processing a single table query with aggregation and a GROUP BY and HAVING clause:

+   1. It finds a table in the FROM clause.
+   2. It optionally assigns a table alias as a runtime placeholder for the table name.
+   3. It gets the table definition from the data catalog to determine the valid column names.

```
The GROUP BY must refer to all non-aggregated columns returned by
the SELECT clause, and it must exclude column aliases.

SELECT i.item_title AS title
       , i.item_rating AS rating
       , COUNT(*) AS copies
FROM item
WHERE item_rating = 'PG'
  AND i.item_title LIKE 'Star Wars%'
GROUP BY i.item_title
       , i.item_rating
HAVING COUNT(*) > 1
ORDER BY 1, 2;

The HAVING clause acts like the WHERE
Clause but applies to aggregated result sets.
```

FIGURE B-12. Order of operation on aggregate queries