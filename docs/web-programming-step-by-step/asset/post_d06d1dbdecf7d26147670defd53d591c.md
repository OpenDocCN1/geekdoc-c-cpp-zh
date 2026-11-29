
## The HAVING Clause

One oddity of aggregate columns such as the ones shown in the previous queries is that they cannot be used to filter the results in a WHERE clause. For example, suppose we want to restrict our previous average yearly movie rankings to show only the years with averages above 8.0. Using a WHERE clause that tries to incorporate the average column fails with a syntax error.

```
mysql> SELECT year, AVG(rank) average FROM movies
-> WHERE year >= 2000 AND average >= 8.0
-> GROUP BY year;
ERROR 1054 (42S22): Unknown column 'average' in 'where clause'
```

The workaround for this is another SQL clause called HAVING. The HAVING clause functions essentially the same as the WHERE clause except that it accepts aggregate functions and columns. A correct version of the previous query that uses the HAVING clause is shown in Example 13.27.

```
mysql> SELECT year, AVG(rank) average FROM movies
-> WHERE year >= 2000
-> GROUP BY year
-> HAVING average >= 8.0;
+------+------------------+
| year | average          |
+------+------------------+
| 2003 | 8.16666666666667 |
| 2004 | 8.25             |
+------+------------------+
```

### Example 13.27 Using HAVING clause to filter aggregate data

MySQL is somewhat picky about the order in which various clauses are included in a query. The accepted order is SELECT, then FROM, then WHERE, then GROUP BY, then HAVING, then ORDER BY or LIMIT. Other orders may result in syntax errors.

## 13.2.7 Modifying Data: INSERT, UPDATE, and DELETE

In addition to using SQL to write queries, you can also use SQL for data manipulation like adding, updating, and deleting data via the INSERT, UPDATE, and DELETE statements. Your database administrator may have turned off these capabilities for your MySQL user account as your changes affect others if many people are sharing the same database. However, we'll talk briefly about data manipulation in SQL to give you a flavor of what it is like.

The INSERT statement is used to add new rows to a database table. The syntax to add a single row to a database table is shown in Example 13.28. The column names listed in [] are optional; if omitted, the command will assume that the first value listed goes into the first column, and so on.

```
INSERT INTO table [(column1, column2, ..., columnN)]
VALUES (value1, value2, ..., valueN)
```

### Example 13.28 Syntax table for INSERT INTO statement

The values listed in the VALUES clause must match the order and data type of the columns listed in the INSERT INTO clause. Example 13.29 adds a row in the actors database and then queries for the newly inserted row.

```
mysql> INSERT INTO actors (id, first_name, last_name, gender)
-> VALUES (723208, 'Jessica', 'Miller', 'F');
Query OK, 1 row affected (0.00 sec)
```

```
mysql> SELECT *
-> FROM actors
-> WHERE first_name = 'Jessica';
```

| id | first_name | last_name | gender |
|---|---|---|---|
| 723208 | Jessica | Miller | F |
| 789764 | Jessica | Shepherd | F |
| 791422 | Jessica | Siemens | F |

1 row in set (0.00 sec)

### Example 13.29 INSERT statement

If you like, you can omit the names of the columns when doing an INSERT, in which case the values you write will be implicitly mapped to the table columns in their order of declaration:

```
mysql> INSERT INTO actors
-> VALUES (723208, 'Jessica', 'Miller', 'F');
```

The UPDATE statement shown in Example 13.30 is used to modify the data in a database table.

```
UPDATE table
SET column1 = value1, column2 = value2, ..., columnN = valueN
WHERE predicate(s)
```

### Example 13.30 Syntax template for UPDATE statement

Example 13.31 modifies the row we inserted previously to contain a male actor with the name of 'Marty Stepp' and then queries for the updated row.

```
mysql> UPDATE actors
-> SET first_name = 'Marty', last_name = 'Stepp', gender = 'M'
-> WHERE id = 723208;
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

```
mysql> SELECT *
-> FROM actors
-> WHERE id = 723208;
```

| id | first_name | last_name | gender |
|---|---|---|---|
| 723208 | Marty | Stepp | M |

1 row in set (0.00 sec)

### Example 13.31 UPDATE statement

The DELETE statement shown in Example 13.32 is used to delete rows from a database table.

```
DELETE
FROM table
WHERE condition(s)
```

### Example 13.32 Syntax template for DELETE FROM statement

Example 13.33 deletes the row that we inserted and modified, because we lowly authors are just wannabe movie stars and shouldn't be in the real data set.

```
mysql> DELETE
-> FROM actors
-> WHERE id = 723208;
Query OK, 1 row affected (0.00 sec)
```

### Example 13.33 DELETE FROM statement

The optional WHERE clause of the UPDATE and DELETE statements is used to filter which rows are updated or deleted just as it is used in the SELECT statement. If you don't include a WHERE clause in the UPDATE and DELETE statements, all rows of the table are modified or deleted. This is probably not what you want, so be sure to include a WHERE clause with the appropriate predicates.

The UPDATE and DELETE statements are seriously permanent; once you update or delete data it is a hassle to undo. Moreover, there is no confirmation message that asks you whether or not you are sure you want to update or delete before the changes are committed. So it bears repeating that before using the UPDATE and DELETE statements make sure you have filtered the rows you want to modify or delete properly in the WHERE clause. You may want to SELECT those rows first with a test query before you manipulate or delete them.

## Self-Check

- 6. Explain the difference between declarative and an imperative programming language. Give examples of each.
- 7. Describe the structure of a SQL statement.
- 8. What SQL statement allows you to view the databases you can query?
- 9. What SQL statement allows you to view the tables within a database?
- 10. Describe in English what the following query will return:
- mysql> SELECT last_name
- -> FROM actors
- -> WHERE first_name = 'Ed';
- 11. Describe in English what the following query will return:
- mysql> SELECT year
- -> FROM movies
- -> WHERE name LIKE '%star%'
- -> ORDER BY year ASC;
- 12. Write the query that will return all movies that have a two letter name.
- 13. Write a query that returns the first name of all actresses whose last names begin with W.
- 14. Write a query that returns all movies made after 2000 that had a rating between 7 and 8.
- 15. Write the query that would update Brad Pitt to have the same first name as yours.

## 13.3 Multi-table Queries

So far our queries have selected from a single table to answer simple questions, but where database queries really get interesting is when you have queries that involve many tables. We will want to use the imdb database to answer queries like: “Show all actors that have been in a horror movie,” or, “Who played Neil Armstrong in Apollo 13?” or, “Who directed Pi?” All of these can be answered using our imdb_small database, but we’ll need to connect the data from multiple tables. For example, if we want to know which actors have been in a horror movie, we need to connect actors to their roles, and connect roles to movies and genres, and so on.

### 13.3.1 Cartesian Product

The SQL JOIN keyword connects two or more tables into a larger combined result. Example 13.34 shows a query with the actors and movies tables joined together. This isn’t quite what we want, because it includes all possible combinations of rows between all of the tables listed, otherwise known as the Cartesian product of the tables. This is usually very large because the number of rows returned will be the product of the number of rows of each table included (1907 actors x 36 movies = over 68,000 rows in our example).

```
mysql> SELECT * FROM actors JOIN movies;
```

| id | first_name | last_name | gender | id | name | year | rank |
|---|---|---|---|---|---|---|---|
| 933 | Lewis | Abernathy | M | 10920 | Aliens | 1986 | 8.2 |
| 933 | Lewis | Abernathy | M | 17173 | Animal House | 1978 | 7.5 |
| 933 | Lewis | Abernathy | M | 18979 | Apollo 13 | 1995 | 7.5 |
| 933 | Lewis | Abernathy | M | 30959 | Batman Begins | 2005 | NULL |
| 933 | Lewis | Abernathy | M | 46169 | Braveheart | 1995 | 8.3 |
| 933 | Lewis | Abernathy | M | 109093 | Fargo | 1996 | 8.2 |
| ... | ... | ... | ... | ... | ... | ... | ... |

68652 rows in set (0.45 sec)

Example 13.34 Cartesian product

The result output is trimmed in our example, but the complete output would list every actor paired with every movie, regardless of whether the actor appeared in that movie. In the output shown, the first actor in the actors table, Lewis Abernathy, is getting coupled with all the movies in the database (even though the only movie he appeared in is “Titanic”).

One way you could deal with the large size of results is to filter it in your code (i.e. your PHP script) using if statements. But filtering results in code is an inefficient solution that would waste lots of time and memory. RDBMS software is specifically optimized to handle filtering multi-table joins, which we’ll learn about in the next section.

### 13.3.2 Joins

A join between tables is a subset of the Cartesian product of the tables, where the records are connected to each other only if they meet certain conditions, specified by the ON keyword. The conditions capture relationships and how values in each table relate to those in other tables. The proper syntax of a JOIN in a query is shown in Example 13.35.

> join
> A SQL operation that relates two or more tables, usually by means of values that are common between them.
