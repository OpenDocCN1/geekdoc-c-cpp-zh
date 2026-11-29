```
DELETE
FROM table
WHERE condition(s)
```

# Example 13.32 Syntax template for DELETE FROM statement

Example 13.33 deletes the row that we inserted and modified, because we lowly authors are just wannabe movie stars and shouldn't be in the real data set.

```
mysql> DELETE
-> FROM actors
-> WHERE actor_id = 723208;
Query OK, 1 row affected (0.00 sec)
```

# Example 13.33 DELETE FROM statement

The optional WHERE clause of the UPDATE and DELETE statements is used to filter which rows are updated or deleted just as it is used in the SELECT statement. If you don't include a WHERE clause in the UPDATE and DELETE statements, all rows of the table are modified or deleted. This is probably not what you want, so be sure to include a WHERE clause with the appropriate predicates.

The UPDATE and DELETE statements are seriously permanent; once you update or delete data it is a hassle to undo. Moreover, there is no confirmation message that asks you whether or not you are sure you want to update or delete before the changes are committed. So it bears repeating that before using the UPDATE and DELETE statements make sure you have filtered the rows you want to modify or delete properly in the WHERE clause. You may want to SELECT those rows first with a test query before you manipulate or delete them.

# Self-Check

+   6. Explain the difference between declarative and an imperative programming language. Give examples of each.
+   7. Describe the structure of a SQL statement.
+   8. What SQL statement allows you to view the databases you can query?
+   9. What SQL statement allows you to view the tables within a database?
+   10. Describe in English what the following query will return:
+   mysql> SELECT last_name
+   -> FROM actors
+   -> WHERE first_name = 'Ed';
+   11. Describe in English what the following query will return:
+   mysql> SELECT year
+   -> FROM movies
+   -> WHERE name LIKE '%star%'
+   -> ORDER BY year ASC;
+   12. Write the query that will return all movies that have a two letter name.
+   13. Write a query that returns the first name of all actresses whose last names begin with W.
+   14. Write a query that returns all movies made after 2000 that had a rating between 7 and 8.
+   15. Write the query that would update Brad Pitt to have the same first name as yours.