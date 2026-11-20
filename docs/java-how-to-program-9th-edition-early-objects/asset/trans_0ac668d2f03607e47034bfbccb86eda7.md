

ON 子句 (p. 1183) 指定来自每个表的列，这些列被比较以确定哪些行被连接。如果 SQL 语句使用来自多个表的同名列，则列名必须通过用表名和一个点（. ）作为前缀来完全限定 (p. 1183)。

## Section 28.4.5 INSERT Statement

- An INSERT statement (p. 1184) inserts a new row into a table. The basic form of this statement is

```sql
INSERT INTO tableName ( columnName1, columnName2, ..., columnNameN )
VALUES ( value1, value2, ..., valueN )
```

where tableName is the table in which to insert. The tableName is followed by a comma-separated list of column names in parentheses. The list of column names is followed by the SQL keyword VALUES (p. 1184) and a comma-separated list of values in parentheses.

- SQL uses single quotes ( ' ) to delimit strings. To specify a string containing a single quote in SQL, escape the single quote with another single quote (i.e., ' ' ).

## Section 28.4.6 UPDATE Statement

- An UPDATE statement (p. 1185) modifies data in a table. The basic form of an UPDATE statement is

```sql
UPDATE tableName
SET columnName1 = value1, columnName2 = value2, ..., columnNameN = valueN
WHERE criteria
```

where tableName is the table to update. Keyword SET (p. 1185) is followed by a comma-separated list of columnName = value pairs. The optional WHERE clause determines which rows to update.

## Section 28.4.7 DELETE Statement

- A DELETE statement (p. 1186) removes rows from a table. The simplest form for a DELETE statement is

```sql
DELETE FROM tableName WHERE criteria
```

where tableName is the table from which to delete a row (or rows). The optional WHERE criteria determines which rows to delete. If this clause is omitted, all the table's rows are deleted.

## Section 28.8.1 Connecting to and Querying a Database

- Package java.sql contains classes and interfaces for accessing relational databases in Java.

- A Connection object (p. 1191) manages the connection between a Java program and a database. Connection objects enable programs to create SQL statements that access data.

- DriverManager (p. 1191) method getConnection (p. 1191) attempts to connect to a database at a URL that specifies the protocol for communication, the subprotocol (p. 1191) for communication and the database name.

- Connection method createStatement (p. 1192) creates a Statement object (p. 1192), which can be used to submit SQL statements to the database.

- Statement method executeQuery (p. 1192) executes a query and returns a ResultSet object (p. 1192). ResultSet methods enable a program to manipulate query results.

- A ResultSetMetaData object (p. 1192) describes a ResultSet's contents. Programs can use meta-data programmatically to obtain information about the ResultSet's column names and types.

- ResultSetMetaData method getColumnCount (p. 1192) retrieves the number of ResultSet columns.

- ResultSet method next (p. 1193) positions the ResultSet cursor to the next row and returns true if the row exists; otherwise, it returns false. This method must be called to begin processing a ResultSet because the cursor is initially positioned before the first row.

- It's possible to extract each ResultSet column as a specific Java type. ResultSetMetaData method getColumnType (p. 1193) returns a Types (p. 1193) constant (package java.sql) indicating the column's type.

- ResultSet get methods typically receive as an argument either a column number (as an int) or a column name (as a String) indicating which column's value to obtain.

- ResultSet row and column numbers start at 1.

- Each Statement object can open only one ResultSet at a time. When a Statement returns a new ResultSet, the Statement closes the prior ResultSet.

- Connection method createStatement has an overloaded version that receives the result type and concurrency. The result type specifies whether the ResultSet's cursor is able to scroll in both directions or forward only and whether the ResultSet is sensitive to changes. The result concurrency (p. 1199) specifies whether the ResultSet can be updated.

- Some JDBC drivers (p. 1172) do not support scrollable or updatable ResultSets.

## Section 28.8.2 Querying the books Database

- TableModel (p. 1194) method getColumnClass (p. 1194) returns a Class object that represents the superclass of all objects in a particular column. A JTable (p. 1194) uses this information to set up the default cell renderer and cell editor for that column in a JTable.

- ResultSetMetaData method getColumnClassName (p. 1200) obtains a column's fully qualified class name (p. 1183).

- TableModel method getColumnCount (p. 1194) returns the number of columns in the ResultSet.

- TableModel method getColumnName (p. 1194) returns the column name in the ResultSet.

- ResultSetMetaData method getColumnName (p. 1200) obtains a column's name from the ResultSet.

- TableModel method getRowCount (p. 1194) returns the number of rows in the model's ResultSet.

- TableModel method getValueAt (p. 1194) returns the object at a particular row and column of the model's underlying ResultSet.

- ResultSet method absolute (p. 1200) positions the ResultSet cursor at a specific row.

- AbstractTableModel (p. 1194) method fireTableStructureChanged (p. 1200) notifies any JTable using a particular TableModel object as its model that the data in the model has changed.

## Section 28.9 RowSet Interface

- Interface RowSet (p. 1207) configures a database connection and executes a query automatically.

- A connected RowSet (p. 1207) remains connected to the database while the object is in use. A disconnected RowSet (p. 1207) connects, executes a query, then closes the connection.

- JdbcRowSet (p. 1207), a connected RowSet, wraps a ResultSet object and allows you to scroll and update its rows. Unlike a ResultSet object, a JdbcRowSet object is scrollable and updatable by default.

- CachedRowSet (p. 1207), a disconnected RowSet, caches a ResultSet's data in memory. A CachedRowSet is scrollable and updatable. A CachedRowSet also is serializable.

## Section 28.10 Data/Apache Derby

- Java DB (p. 1209) has both an embedded version and a network version.

## Section 28.11 PreparedStatements

- PreparedStatements (p. 1211) are compiled, so they execute more efficiently than Statements.

- PreparedStatements can have parameters, so the same query can execute with different arguments.

- A parameter is specified with a question mark (?) in the SQL statement. Before executing a PreparedStatement, you must use PreparedStatement's set methods to specify the arguments.

- PreparedStatement method setString's (p. 1211) first argument represents the parameter number being set and the second argument is that parameter's value.

- Parameter numbers are counted from 1, starting with the first question mark (?).

- Method setString automatically escapes String parameter values as necessary.

- Interface PreparedStatement provides set methods for each supported SQL type.

- An identity column is the SQL standard way to represent an autoincremented column (p. 1174) column. The SQL IDENTITY keyword (p. 1121) marks a column as an identity column.

## Section 28.12 Stored Procedures

- JDBC enables programs to invoke stored procedures (p. 1226) using CallableStatement (p. 1226) objects.

- CallableStatement can specify input parameters. CallableStatement can specify output parameters (p. 1226) in which a stored procedure can place return values.

## Section 28.13 Transaction Processing

- Transaction processing (p. 1227) enables a program that interacts with a database to treat a database operation (or set of operations) as a single operation—known as an atomic operation (p. 1227) or a transaction (p. 1227).

- At the end of a transaction, a decision can be made to either commit or roll back the transaction.

- Committing a transaction (p. 1227) finalizes the database operation(s)—inserts, updates and deletes cannot be reversed without performing a new database operation.

- Rolling back a transaction (p. 1227) leaves the database in its state prior to the database operation.

- Java provides transaction processing via methods of interface Connection.

- Method setAutoCommit (p. 1227) specifies whether each SQL statement commits after it completes (a true argument) or whether several SQL statements should be grouped as a transaction.

- When autocommit is disabled, the program must follow the last SQL statement in the transaction with a call to Connection method commit (to commit the changes to the database; p. 1227) or Connection method rollback (to return the database to its state prior to the transaction; p. 1227).

- Method getAutoCommit (p. 1227) determines the autocommit state for the Connection.

## Self-Review Exercise

### 28.1 Fill in the blanks in each of the following statements:

- a) The international standard database language is ______.
- b) A table in a database consists of ______ and ______.
- c) Statement objects return SQL query results as ______ objects.
- d) The ______ uniquely identifies each row in a table.
- e) SQL keyword ______ is followed by the selection criteria that specify the rows to select in a query.
- f) SQL keywords ______ specify the order in which rows are sorted in a query.
- g) Merging rows from multiple database tables is called ______ the tables.
- h) A(n) ______ is an organized collection of data.
- i) A(n) ______ is a set of columns whose values match the primary-key values of another table.

