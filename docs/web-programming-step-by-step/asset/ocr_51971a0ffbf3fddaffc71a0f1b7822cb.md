```
mysql> USE imdb_small;
Database changed
mysql> SHOW TABLES;
+----------------------+
| Tables_in_imdb_small |
+----------------------+
| actors               |
| directors            |
| directors_genres     |
| movies               |
| movies_directors     |
| movies_genres        |
| roles                |
+----------------------+
7 rows in set (0.00 sec)
```

# Example 13.4 SHOW TABLES command

If you want to get information about a particular table's columns, you can use the DESCRIBE command. The output of this command for the directors table is shown in Example 13.5.

```
mysql> DESCRIBE directors;
+-------------+---------------+------+-----+---------+-------+
| Field       | Type          | Null | Key | Default | Extra |
+-------------+---------------+------+-----+---------+-------+
| id          | int(11)       | NO   | PRI | 0       |       |
| first_name  | varchar(100)  | YES  |     | NULL    |       |
| last_name   | varchar(100)  | YES  |     | NULL    |       |
+-------------+---------------+------+-----+---------+-------+
3 rows in set (0.03 sec)
```

# Example 13.5 DESCRIBE command

The DESCRIBE output has six columns, but for now we'll only focus on the first two. The Field column lists the names of the columns. The second column, Type, tells the type of data found in each column. In the example, id is an integer of up to 11 bytes, and first_name is a string of up to 100 characters. We discuss SQL data types in more detail in our appendix on Database Design.

# 13.2.3 The SELECT Statement

The query is the most commonly performed SQL operation. To perform a query, you use the SELECT statement, which retrieves information from a specified table and returns the result of the query in another table. The basic syntax of the SELECT statement is shown in Example 13.6.

```
SELECT column1, column2, ..., columnN
FROM        table
```

# Example 13.6 Syntax template for SELECT statement

In the SELECT clause you designate which table columns you want to see in the query results. In the FROM clause you designate the table to query. Example 13.7 shows a query that retrieves the first and last names of all of directors in the directors table of the imdb_small database.