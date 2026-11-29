# 13.2.4 Filtering Results with the WHERE Clause

So far our queries have returned all rows in the database table. More often you want only rows that meet certain conditions. This is achieved using a WHERE clause, which is made up of some number of predicates that specify conditions to limit which rows are returned. In SQL, predicates are logical expressions that evaluate to an answer of true, false, or unknown. The syntax of the WHERE clause is shown in Example 13.12.

predicate
A logical expression or condition. Composed of an operator and one or two arguments.

```
SELECT column1, column2, ..., columnN
FROM table
WHERE predicate(s)
```

# Example 13.12 Syntax template for WHERE clause

The query in Example 13.13 searches for movies that were released in 1995.

```
mysql> SELECT *
-> FROM movies
-> WHERE year = 1995;
```

| id | name | year | rank |
|---|---|---|---|
| 18979 | Apollo 13 | 1995 | 7.5 |
| 46169 | Braveheart | 1995 | 8.3 |

2 rows in set (0.00 sec)

# Example 13.13 WHERE clause

The example above uses the equality operator, =, to filter the rows returned from the query. This is much like the == or === operator in most programming languages. Table 13.2 summarizes other common operators. The MySQL Reference for functions and operators in this chapter's References section gives a full listing of available operators.