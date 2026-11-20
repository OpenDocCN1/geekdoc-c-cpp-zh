+   - The primary key can be composed of more than one column.
+   - Every column in a primary key must have a value, and the value of the primary key must be unique. This is known as the Rule of Entity Integrity (p. 1177).
+   - A one-to-many relationship (p. 1177) between tables indicates that a row in one table can have many related rows in a separate table.
+   - A foreign key (p. 1175) is a column in a table that must match the primary-key column in another table. This is known as the Rule of Referential Integrity (p. 1175).
+   - Foreign keys enable information from multiple tables to be joined together. There’s a one-to-many relationship between a primary key and its corresponding foreign key.

# Section 28.4.1 Basic SELECT Query

+   - The basic form of a query (p. 1172) is
+     ```
+     * FROM tableName
+     ```
+     where the asterisk (* : p. 1178) indicates that all columns from `tableName` should be selected, and `tableName` specifies the table in the database from which rows will be retrieved.
+   - To retrieve specific columns, replace the * with a comma-separated list of column names.

# Section 28.4.2 WHERE Clause

+   The optional WHERE clause (p. 1179) in a query specifies the selection criteria for the query. The basic form of a query with selection criteria (p. 1178) is
+   ```
+   SELECT columnName1, columnName2, ... FROM tableName WHERE criteria
+   ```
+   - The WHERE clause can contain operators <, >, <=, >=, <> and LIKE (p. 1179) is used for string pattern matching (p. 1179) with wildcard characters percent (%) and underscore (_).
+   - A percent character (%; p. 1179) in a pattern indicates that a string matching the pattern can have zero or more characters at the percent character’s location in the pattern.
+   - An underscore (_ ; p. 1179) in the pattern string indicates a single character at that position in the pattern.

# Section 28.4.3 ORDER BY Clause

+   A query’s result can be sorted with the ORDER BY clause (p. 1181). The simplest form of an ORDER BY clause is
+   ```
+   SELECT columnName1, columnName2, ... FROM tableName ORDER BY column ASC
+   SELECT columnName1, columnName2, ... FROM tableName ORDER BY column DESC
+   ```
+   where ASC specifies ascending order, DESC specifies descending order and column specifies the column on which the sort is based. The default sorting order is ascending, so ASC is optional.
+   - Multiple columns can be used for ordering purposes with an ORDER BY clause of the form
+   ```
+   ORDER BY column1 sortingOrder, column2 sortingOrder, ...
+   ```
+   - The WHERE and ORDER BY clauses can be combined in one query. If used, ORDER BY must be the last clause in the query.

# Section 28.4.4 Merging Data from Multiple Tables: INNER JOIN

+   - An INNER JOIN (p. 1183) merges rows from two tables by matching values in columns that are common to the tables. The basic form for the INNER JOIN operator is:
+   ```
+   SELECT columnName1, columnName2, ...
+   FROM table1
+   INNER JOIN table2
+   ON table1.columnName = table2.columnName
+   ```