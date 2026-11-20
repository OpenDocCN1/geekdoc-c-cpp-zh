
**Portability Tip 28.7** According to the Java API documentation for interface `CallableStatement`, for *maximum portability between database systems*, programs should process the update counts (which indicate how many rows were updated) or `ResultSets` returned from a `CallableStatement` before obtaining the values of any output parameters.

## 28.13 Transaction Processing

Many database applications require guarantees that a series of database insertions, updates and deletions executes properly before the application continues processing the next database operation. For example, when you transfer money electronically between bank accounts, several factors determine if the transaction is successful. You begin by specifying the source account and the amount you wish to transfer from that account to a destination account. Next, you specify the destination account. The bank checks the source account to determine whether its funds are sufficient to complete the transfer. If so, the bank withdraws the specified amount and, if all goes well, deposits it into the destination account to complete the transfer. What happens if the transfer fails after the bank withdraws the money from the source account? In a proper banking system, the bank redeposits the money in the source account. How would you feel if the money was subtracted from your source account and the bank *did not* deposit the money in the destination account?

Transaction processing enables a program that interacts with a database to *treat a database operation (or set of operations) as a single operation*. Such an operation also is known as an *atomic operation* or a *transaction*. At the end of a transaction, a decision can be made either to **commit the transaction** or **roll back the transaction**. Committing the transaction finalizes the database operation(s); all insertions, updates and deletions performed as part of the transaction cannot be reversed without performing a new database operation. Rolling back the transaction leaves the database in its state prior to the database operation. This is useful when a portion of a transaction fails to complete properly. In our bank-account-to-account discussion, the transaction would be rolled back if the deposit could not be made into the destination account.

Java provides transaction processing via methods of interface `Connection`. Method `setAutoCommit` specifies whether each SQL statement commits after it completes (a `true` argument) or whether several SQL statements should be grouped as a transaction (a `false` argument). If the argument to `setAutoCommit` is `false`, the program must follow the last SQL statement in the transaction with a call to `Connection` method `commit` (to commit the changes to the database) or `Connection` method `rollback` (to return the database to its state prior to the transaction). Interface `Connection` also provides method `getAutoCommit` to determine the autocommit state for the `Connection`.

## 28.14 Wrap-Up

In this chapter, you learned basic database concepts, how to query and manipulate data in a database using SQL and how to use JDBC to allow Java applications to interact with MySQL and Java DB databases. You learned about the SQL commands SELECT, INSERT, UPDATE and DELETE, as well as clauses such as WHERE, ORDER BY and INNER JOIN. You learned the steps for obtaining a Connection to the database, creating a Statement to interact with the database’s data, executing the statement and processing the results. Then you used a RowSet to simplify the process of connecting to a database and creating statements. You used PreparedStatements to create precompiled SQL statements. You also learned how to create and configure databases in both MySQL and Java DB by using predefined SQL scripts. We also provided overviews of CallableStatements and transaction processing. In the next chapter, you’ll learn about web application development with JavaServer Faces.

## 28.15 Web Resources

- www.oracle.com/technetwork/java/javase/overview/index.html
- Oracle Java DB home page.
- db.apache.org/derby/papers/DerbyTut/index.html
- Apache Derby tutorial. Includes Linux installation instructions.
- download.oracle.com/javase/tutorial/jdbc/index.html
- The Java Tutorials’ JDBC track.
- www.sql.org
- This SQL portal provides links to many resources, including SQL syntax, tips, tutorials, books, magazines, discussion groups, companies with SQL services, SQL consultants and free software.
- download.oracle.com/javase/6/docs/technotes/guides/jdbc/index.html
- Oracle JDBC API documentation.
- www.mysql.com
- This site is the MySQL database home page. You can download the latest versions of MySQL and MySQL Connector/J and access their online documentation.
- dev.mysql.com/doc/refman/5.5/en/index.html
- MySQL reference manual.
- download.oracle.com/javaee/6/docs/technotes/guides/jdbc/getstart/rowsetImpl.html
- Overviews of the RowSet interface and its subinterfaces. This site also discusses the reference implementations of these interfaces from Sun and their usage.

## Summary

## Section 28.1 Introduction

- A database (p. 1172) is an integrated collection of data. A database management system (DBMS; p. 1172) provides mechanisms for storing, organizing, retrieving and modifying data.
- Today’s most popular database management systems are relational database (p. 1173) systems.
- SQL (p. 1172) is the international standard language used to query (p. 1172) and manipulate relational data.
- Programs connect to, and interact with, relational databases via an interface—software that facilitates communications between a database management system and a program.
- A JDBC driver (p. 1172) enables Java applications to connect to a database in a particular DBMS and allows you to retrieve and manipulate database data.

## Section 28.2 Relational Databases

- A relational database (p. 1173) stores data in tables (p. 1173). Tables are composed of rows (p. 1173), and rows are composed of columns in which values are stored.
- A table’s primary key (p. 1173) provides a unique value that cannot be duplicated among rows.
- Each column (p. 1173) of a table represents a different attribute.
- The primary key can be composed of more than one column.
- Every column in a primary key must have a value, and the value of the primary key must be unique. This is known as the Rule of Entity Integrity (p. 1177).
- A one-to-many relationship (p. 1177) between tables indicates that a row in one table can have many related rows in a separate table.
- A foreign key (p. 1175) is a column in a table that must match the primary-key column in another table. This is known as the Rule of Referential Integrity (p. 1175).
- Foreign keys enable information from multiple tables to be joined together. There’s a one-to-many relationship between a primary key and its corresponding foreign key.

## Section 28.4.1 Basic SELECT Query

- The basic form of a query (p. 1172) is
  ```
  * FROM tableName
  ```
  where the asterisk (* : p. 1178) indicates that all columns from `tableName` should be selected, and `tableName` specifies the table in the database from which rows will be retrieved.
- To retrieve specific columns, replace the * with a comma-separated list of column names.

## Section 28.4.2 WHERE Clause

- The optional WHERE clause (p. 1179) in a query specifies the selection criteria for the query. The basic form of a query with selection criteria (p. 1178) is
  ```
  SELECT columnName1, columnName2, ... FROM tableName WHERE criteria
  ```
- The WHERE clause can contain operators <, >, <=, >=, <> and LIKE (p. 1179) is used for string pattern matching (p. 1179) with wildcard characters percent (%) and underscore (_).
- A percent character (%; p. 1179) in a pattern indicates that a string matching the pattern can have zero or more characters at the percent character’s location in the pattern.
- An underscore (_ ; p. 1179) in the pattern string indicates a single character at that position in the pattern.

## Section 28.4.3 ORDER BY Clause

- A query’s result can be sorted with the ORDER BY clause (p. 1181). The simplest form of an ORDER BY clause is
  ```
  SELECT columnName1, columnName2, ... FROM tableName ORDER BY column ASC
  SELECT columnName1, columnName2, ... FROM tableName ORDER BY column DESC
  ```
  where ASC specifies ascending order, DESC specifies descending order and column specifies the column on which the sort is based. The default sorting order is ascending, so ASC is optional.
- Multiple columns can be used for ordering purposes with an ORDER BY clause of the form
  ```
  ORDER BY column1 sortingOrder, column2 sortingOrder, ...
  ```
- The WHERE and ORDER BY clauses can be combined in one query. If used, ORDER BY must be the last clause in the query.

## Section 28.4.4 Merging Data from Multiple Tables: INNER JOIN

- An INNER JOIN (p. 1183) merges rows from two tables by matching values in columns that are common to the tables. The basic form for the INNER JOIN operator is:
  ```
  SELECT columnName1, columnName2, ...
  FROM table1
  INNER JOIN table2
  ON table1.columnName = table2.columnName
  ```
