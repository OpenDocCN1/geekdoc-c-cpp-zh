
- You use the setEmbeddedCP.bat or setEmbeddedCP file (depending on your OS platform) to configure the CLASSPATH for working with Java DB embedded databases.
- The Java DB ij tool allows you to interact with Java DB from the command line. You can use it to create databases, run SQL scripts and perform SQL queries. Each command you enter at the ij> prompt must be terminated with a semicolon (;).

## Section 24.6 Connecting to and Querying a Database

- Package java.sql contains classes and interfaces for accessing relational databases in Java.
- A Connection object (p. 1122) manages the connection between a Java program and a database. Connection objects enable programs to create SQL statements that access data.
- DriverManager (p. 1122) method getConnection (p. 1122) attempts to connect to a database at a URL that specifies the protocol for communication, the subprotocol (p. 1123) for communication and the database name.
- Connection method createStatement (p. 1123) creates a Statement object (p. 1123), which can be used to submit SQL statements to the database.
- Statement method executeQuery (p. 1123) executes a query and returns a ResultSet object (p. 1123). ResultSet methods enable a program to manipulate query results.
- A ResultSetMetaData object (p. 1124) describes a ResultSet’s contents. Programs can use meta-data programmatically to obtain information about the ResultSet’s column names and types.
- ResultSetMetaData method getColumnCount (p. 1124) retrieves the number of ResultSet columns.
- ResultSet method next (p. 1124) positions the ResultSet cursor to the next row and returns true if the row exists; otherwise, it returns false. This method must be called to begin processing a ResultSet because the cursor is initially positioned before the first row.
- It’s possible to extract each ResultSet column as a specific Java type. ResultSetMetaData method getColumnType (p. 1124) returns a Types (p. 1124) constant (package java.sql) indicating the column’s type.
- ResultSet get methods typically receive as an argument either a column number (as an int) or a column name (as a String) indicating which column’s value to obtain.
- ResultSet row and column numbers start at 1.
- Each Statement object can open only one ResultSet at a time. When a Statement returns a new ResultSet, the Statement closes the prior ResultSet.

## Section 24.7 Querying the books Database

- TableModel (p. 1125) method getColumnClass (p. 1125) returns a Class object that represents the superclass of all objects in a particular column. A JTable (p. 1125) uses this information to set up the default cell renderer and cell editor for that column in a JTable.
- Connection method createStatement has an overloaded version that receives the result type and concurrency. The result type specifies whether the ResultSet’s cursor is able to scroll in both directions or forward only and whether the ResultSet is sensitive to changes. The result concurrency (p. 1130) specifies whether the ResultSet can be updated.
- Some JDBC drivers (p. 1130) do not support scrollable or updatable ResultSets.
- ResultSetMetaData method getColumnClassName (p. 1130) obtains a column’s fully qualified class name.
- TableModel method getColumnCount (p. 1130) returns the number of columns in the ResultSet.
- TableModel method getColumnName (p. 1130) returns a column name in the ResultSet.
- ResultSetMetaData method getColumnName (p. 1131) obtains a ResultSet column's name.
- TableModel method getRowCount (p. 1130) returns the number of rows in the model.
- TableModel method getValueAt (p. 1130) returns the Object at a particular row and column of the model's underlying ResultSet.
- ResultSet method absolute (p. 1131) positions the ResultSet cursor at a specific row.
- AbstractTableModel method fireTableStructureChanged (p. 1131) notifies a JTable that its model has changed and the JTable needs updating.
- A TableRowSorter (from package javax.swing.table) provides row-sorting capabilities for a JTable.
- A SwingNode enables you to embed Swing GUI controls in JavaFX GUIs.
- The argument to SwingNode method setContent is a JComponent—the superclass of all Swing GUI controls.
- A JScrollPane provides scrollbars for Swing GUI components that have more content to display than can fit in their area on the screen.
- JTables can show subsets of the data from the underlying TableModel—this is known as filtering the data.
- JTable method setRowFilter specifies a RowFilter (from package javax.swing), which provides several methods for creating filters. The static method regexFilter receives a String containing a regular expression pattern as its argument and an optional set of indices that specify which columns to filter. If no indices are specified, then all the columns are searched.

## Section 24.8 RowSet Interface

- Interface RowSet (p. 1137) configures a database connection and executes a query automatically.
- A connected RowSet (p. 1137) remains connected to the database while the object is in use. A disconnected RowSet (p. 1137) connects, executes a query, then closes the connection.
- JdbcRowSet (p. 1137) (a connected RowSet) wraps a ResultSet object and allows you to scroll and update its rows. Unlike a ResultSet object, a JdbcRowSet is scrollable and updatable by default.
- CachedRowSet (p. 1138), a disconnected RowSet, caches a ResultSet's data in memory. A CachedRowSet is scrollable and updatable. A CachedRowSet is also serializable.
- Class RowSetProvider (package javax.sql.rowset; p. 1139) provides static method newFactory which returns an object that implements interface RowSetFactory (package javax.sql.rowset) that can be used to create various types of RowSets.
- RowSetFactory (p. 1139) method createJdbcRowSet returns a JdbcRowSet object.
- JdbcRowSet method setURL specifies the database URL.
- JdbcRowSet method setUserName specifies the username.
- JdbcRowSet method setPassword specifies the password.
- JdbcRowSet method setCommand specifies the SQL query that will be used to populate a RowSet.
- JdbcRowSet method execute executes the SQL query. Method execute establishes a Connection to the database, prepares the query Statement, executes the query and stores the ResultSet returned by query. The Connection, Statement and ResultSet are encapsulated in the JdbcRowSet object.

## Section 24.9 PreparedStatements

- PreparedStatements (p. 1140) are compiled, so they execute more efficiently than Statements.
- PreparedStatements can have parameters, so the same query can execute with different arguments.
- A parameter is specified with a question mark (?) in the SQL statement. Before executing a PreparedStatement, you must use PreparedStatement's set methods to specify the arguments.
- PreparedStatement method setString's (p. 1140) first argument represents the parameter number being set, and the second argument is that parameter's value.
- Parameter numbers are counted from 1, starting with the first question mark (?).
- Method setString automatically escapes String parameter values as necessary.
- Interface PreparedStatement provides set methods for each supported SQL type.

## Section 24.10 Stored Procedures

- JDBC enables programs to invoke stored procedures (p. 1152) using CallableStatement (p. 1152) objects.
- CallableStatement can specify input parameters. CallableStatement can specify output parameters (p. 1152) in which a stored procedure can place return values.

## Section 24.11 Transaction Processing

- Transaction processing (p. 1152) enables a program that interacts with a database to treat a database operation (or set of operations) as a single operation—known as an atomic operation (p. 1152) or a transaction (p. 1152).
- At the end of a transaction, a decision can be made to either commit or roll back the transaction.
- Committing a transaction (p. 1152) finalizes the database operation(s)—inserts, updates and deletes cannot be reversed without performing a new database operation.
- Rolling back a transaction (p. 1152) leaves the database in its state prior to the database operation.
- Java provides transaction processing via methods of interface Connection.
- Method setAutoCommit (p. 1153) specifies whether each SQL statement commits after it completes (a true argument) or whether several SQL statements should be grouped as a transaction.
- When autocommit is disabled, the program must follow the last SQL statement in the transaction with a call to Connection method commit (to commit the changes to the database; p. 1153) or Connection method rollback (to return the database to its state prior to the transaction; p. 1153).
- Method getAutoCommit (p. 1153) determines the autocommit state for the Connection.

## Self-Review Exercise

### 24.1 Fill in the blanks in each of the following statements:

- a) The international standard database language is ____.
- b) A table in a database consists of ____ and ____.
- c) Statement objects return SQL query results as ____ objects.
- d) The ____ uniquely identifies each row in a table.
- e) SQL keyword ____ is followed by the selection criteria that specify the rows to select in a query.
- f) SQL keywords ____ specify the order in which rows are sorted in a query.
- g) Merging rows from multiple database tables is called ____ the tables.
- h) A(n) ____ is an organized collection of data.
- i) A(n) ____ is a set of columns whose values match the primary-key values of another table.
- j) Interface ____ method ____ is used to obtain a Connection to a database.
- k) Interface ____ helps manage the connection between a Java program and a database.
