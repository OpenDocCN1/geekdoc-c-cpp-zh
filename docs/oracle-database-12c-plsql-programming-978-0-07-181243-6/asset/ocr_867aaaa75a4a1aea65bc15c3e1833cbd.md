In addition to using literal values in the WHERE clause, you can use ordinary subqueries. Ordinary subqueries aren't joined to the target table of the outer DELETE statement. These subqueries do have a restriction: they can return only a single-row when you use an equality comparison operator, such as the equal (=) operator. You can also use multiple-row subqueries, but they require a lookup operator. SQL has four lookup operators you can use: IN, =ANY, =SOME, and =ALL. The IN, =ANY, and =SOME operators behave similarly. They allow you to compare a column value in a row against a list of column values, and they return true if one value matches—this is like an OR logical operator in a procedural IP statement. The =ALL operator also allows you to compare a column value in a row against a list of column values, and it returns true when all values in the list match the single column value. The =ALL operator performs like an AND logical operator in a procedural IP statement. For reference, there is no standard exclusive OR operator in SQL.

Inside the WHERE clause, you can use AND or OR logical operators. The order of precedence requires that a group of logical comparisons connected by the AND logical operator be processed as a block before anything connected later by an OR logical operator.

Modifying the preceding example, let's add an OR logical comparison based on the release date. The following statement uses the default order of operation in the WHERE clause:

```
SQL> DELETE FROM item
2   WHERE item_title = 'Pirates of the Caribbean: On Stranger Tides'
3   AND   item_rating = 'PG-13'
4   OR    TRUNC(item_release_date) < TRUNC(SYSDATE,'YY');
```

This removes all rows where the literal values match the item_title and item_rating or all rows where the item_release_date precedes the first day of the year. You must use parentheses to change the order of operation.

Let's say the business rule changes and now requires that the item_title match the literal value and that either the item_rating match the literal value or the item_release_date be less than the first day of the current year. A modified statement would look like this:

```
SQL> DELETE FROM item
2   WHERE item_title = 'Pirates of the Caribbean: On Stranger Tides'
3   AND   item_rating = 'PG-13'
4   OR    TRUNC(item_release_date) < TRUNC(SYSDATE,'YY'));

```

The parentheses on lines 3 and 4 change the order of operation and remove only rows with matching item_title and matches in other criteria.

Alternatives to values in the WHERE clause can be subqueries that return one or more column values. You can write a DELETE statement when the query returns only one row, like this:

```
SQL> DELETE FROM item
2   WHERE (item_title,item_rating) =
3   (SELECT 'Pirates of the Caribbean: On Stranger Tides',
4   ,'PG-13'
5   FROM dual);
```

Line 2 contains an equal (=) comparison operator that works only when a single-row is returned by the subquery. All queries from the dual pseudo-table return one row unless a UNION or UNION ALL set operator fabricates a multiple-row set.