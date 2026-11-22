You can also use ORDER BY clauses in your DELETE statements; look at the basic DELETE syntax with the ORDER BY clause added to its structure:

```
DELETE FROM table_name
WHERE some_condition_is_true
[ORDER BY some_column [ASC | DESC]]
[LIMIT rows]
```

At first glance, you might wonder, “Why does it matter in what order I delete records?” But the ORDER BY clause isn’t for the deletion order, it’s for the sorting order of records.

In this example, a table called access_log shows access time and username:

| id | date_accessed | username |
|---|---|---|
| 1 | 2016-01-06 06:09:13 | johndoe |
| 2 | 2016-01-06 06:09:22 | janedoe |
| 3 | 2016-01-06 06:09:39 | jsmith |
| 4 | 2016-01-06 06:09:44 | mikey |
4 rows in set (0.00 sec)

To remove the oldest record, first use ORDER BY to sort the results appropriately, and then use LIMIT to remove just one record:

```
DELETE FROM access_log ORDER BY date_accessed DESC LIMIT 1;
```

Select all from access_log and verify that only three records exist:

```
SELECT * FROM access_log;
```

The results are as follows:

| id | date_accessed | username |
|---|---|---|
| 2 | 2016-01-06 06:09:22 | janedoe |
| 3 | 2016-01-06 06:09:39 | jsmith |
| 4 | 2016-01-06 06:09:44 | mikey |
3 rows in set (0.00 sec)

# # Frequently Used String Functions in MySQL

MySQL’s built-in string-related functions can be used in several ways within statements and queries. You can use functions in SELECT queries without specifying a table to retrieve a result of the function. Or you can use functions to enhance your SELECT query results by concatenating