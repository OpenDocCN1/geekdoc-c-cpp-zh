# Cross join

A cross join in SQL produces a Cartesian product, which is the rows of one table matched against all the rows of another table. It is equivalent to a FOR loop reading one row from one collection and then a nested FOR loop appending all rows from another collection to copies of that one row. The operation is repeated for every row in the outer FOR loop.

A Venn diagram for a cross join is shown in the following illustration. The discrete math represents that one set is multiplied by the other. For example, a cross join between a customer table and an address table would return 32 rows when the customer table holds 4 rows and the address table holds 8 rows.

![](bbox=[0.452, 0.285, 0.652, 0.355])

Cross joins are useful when you want to perform a non-equijoin match, such as looking up transaction amounts based on their written dates within a calendar month. In this case, you’d be filtering a Cartesian product to see when one column in a table holds a value between two columns in the other table. This is also known as a filtered cross join statement.

The difference between ANSI SQL-89 and ANSI SQL-92 syntax for a cross join is that the tables are comma-delimited in the FROM clause for ANSI SQL-89, whereas they’re bridged by a CROSS JOIN operator in ANSI SQL-92.

# ANSI SQL-89 Cross join

The following shows a filtered cross join between the transaction and calendar tables:

```
SQL> SELECT c.month_short_name
  2  , t.transaction_amount
  3  FROM    calendar c, transaction t
  4  WHERE   t.transaction_date BETWEEN c.start_date AND c.end_date
  5  ORDER BY EXTRACT(MONTH FROM t.transaction_date);
```

Notice that the FROM clause on line 3 lists comma-delimited tables, and the WHERE clause on line 4 doesn’t have an equality-based join between the primary and foreign key columns.

It would display the following type of result set:

| Month | Name | Amount |
|---|---|---|
| JAN | 32.87 | |
| JAN | 38.99 | |
| MAR | 9.99 | |
| APR | 43.19 | |

A GROUP BY clause on a line 5 combined with a SUM aggregation formula on line 2 would return three rows of aggregated data, one row for each distinct month:

```
SQL> SELECT c.month_short_name
  2  , SUM(t.transaction_amount)
  3  FROM    calendar c, transaction t
```