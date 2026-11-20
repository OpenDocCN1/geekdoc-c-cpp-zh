+   - PreparedStatements can have parameters, so the same query can execute with different arguments.
+   - A parameter is specified with a question mark (?) in the SQL statement. Before executing a PreparedStatement, you must use PreparedStatement’s set methods to specify the arguments.
+   - PreparedStatement method setString’s (p. 1211) first argument represents the parameter number being set and the second argument is that parameter’s value.
+   - Parameter numbers are counted from 1, starting with the first question mark (?).
+   - Method setString automatically escapes String parameter values as necessary.
+   - Interface PreparedStatement provides set methods for each supported SQL type.
+   - An identity column is the SQL standard way to represent an autoincremented column (p. 1174) column. The SQL IDENTITY keyword (p. 1121) marks a column as an identity column.

# Section 28.12 Stored Procedures

+   - JDBC enables programs to invoke stored procedures (p. 1226) using CallableStatement (p. 1226) objects (p. 1226) objects.
+   - CallableStatement can specify input parameters. CallableStatement can specify output parameters (p. 1226) in which a stored procedure can place return values.

# Section 28.13 Transaction Processing

+   - Transaction processing (p. 1227) enables a program that interacts with a database to treat a database operation (or set of operations) as a single operation—known as an atomic operation (p. 1227) or a transaction (p. 1227).
+   - At the end of a transaction, a decision can be made to either commit or roll back the transaction.
+   - Committing a transaction (p. 1227) finalizes the database operation(s)—inserts, updates and deletes cannot be reversed without performing a new database operation.
+   - Rolling back a transaction (p. 1227) leaves the database in its state prior to the database operation.
+   - Java provides transaction processing via methods of interface Connection.
+   - Method setAutoCommit (p. 1227) specifies whether each SQL statement commits after it completes (a true argument) or whether several SQL statements should be grouped as a transaction.
+   - When autocommit is disabled, the program must follow the last SQL statement in the transaction with a call to Connection method commit (to commit the changes to the database; p. 1227) or Connection method rollback (to return the database to its state prior to the transaction; p. 1227).
+   - Method getAutoCommit (p. 1227) determines the autocommit state for the Connection.

# Self-Review Exercise

# 28.1 Fill in the blanks in each of the following statements:

+   a) The international standard database language is ______.
+   b) A table in a database consists of ______ and ______.
+   c) Statement objects return SQL query results as ______ objects.
+   d) The ______ uniquely identifies each row in a table.
+   e) SQL keyword ______ is followed by the selection criteria that specify the rows to select in a query.
+   f) SQL keywords ______ specify the order in which rows are sorted in a query.
+   g) Merging rows from multiple database tables is called ______ the tables.
+   h) A(n) ______ is an organized collection of data.
+   i) A(n) ______ is a set of columns whose values match the primary-key values of another table.