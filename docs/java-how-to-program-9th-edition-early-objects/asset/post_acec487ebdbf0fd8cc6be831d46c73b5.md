
Authors Table of Books Database:

| AuthorID | FirstName | LastName |
|---|---|---|
| 1 | Harvey | Deitel |
| 2 | Paul | Deitel |
| 3 | Andrew | Goldberg |
| 4 | David | Choffnes |

Fig. 28.23 | Displaying the contents of the Authors table. (Part 3 of 3).

Lines 3–8 import the JDBC interfaces and classes from package java.sql used in this program. Line 13 declares a string constant for the database URL. This identifies the name of the database to connect to, as well as information about the protocol used by the JDBC driver (discussed shortly). Method main (lines 16–69) connects to the books database, queries the database, displays the result of the query and closes the database connection.

In past versions of Java, programs were required to load an appropriate database driver before connecting to a database. JDBC 4.0 and higher support automatic driver discovery—you’re no longer required to load the database driver in advance. To ensure that the program can locate the database driver class, you must include the class’s location in the program’s classpath when you execute the program. For MySQL, we include the file mysql-connector-java-5.1.14-bin.jar (in the C:\mysql\connector-java-5.1.14 directory) in your program’s classpath, as in:

```
java -classpath .;c:\mysql\connector-java-5.1.14\mysql-connector-java-5.1.14-bin.jar DisplayAuthors
```

If the period (.) at the beginning of the classpath information is missing, the JVM will not look for classes in the current directory and thus will not find the DisplayAuthors class file. You may also copy the mysql-connector-java-5.1.14-bin.jar file to your JDK’s \jre\lib\ext folder. After doing so, you can run the application simply using the command

```
java DisplayAuthors
```

## Connecting to the Database

Lines 26–27 of Fig. 28.23 create a Connection object (package java.sql) referenced by connection. An object that implements interface Connection manages the connection between the Java program and the database. Connection objects enable programs to create SQL statements that manipulate databases. The program initializes connection with the result of a call to static method getConnection of class DriverManager (package java.sql), which attempts to connect to the database specified by its URL. Method getConnection takes three arguments—a String that specifies the database URL, a String that specifies the username and a String that specifies the password. The username and password are set in Section 28.6. If you used a different username and password, you need to replace the username (second argument) and password (third argument) passed to method getConnection in line 27. The URL locates the database (possibly on a network or in the local file system of the computer). The URL jdbc:mysql://localhost/books specifies the protocol for communication (jdbc), the subprotocol for communication (mysql) and the location of the database (/localhost/books, where localhost is the host running the MySQL server and books is the database name). The subprotocol mysql indicates that the program uses a MySQL-specific subprotocol to connect to the MySQL database. If the DriverManager cannot connect to the database, method getConnection throws a SQLException (package java.sql). Figure 28.24 lists the JDBC driver names and database URL formats of several popular RDBMSs.

| RDBMS | Database URL format |
| :--- | :--- |
| MySQL | jdbc:mysql://hostname:portNumber/databaseName |
| ORACLE | jdbc:oracle:thin:@hostname:portNumber:databaseName |
| DB2 | jdbc:db2://hostname:portNumber/databaseName |
| PostgreSQL | jdbc:postgresql://hostname:portNumber/databaseName |
| Java DB/Apache Derby | jdbc:derby:dataBaseName (embedded) |
| Derby | jdbc:derby://hostname:portNumber/databaseName (network) |
| Microsoft SQL Server | jdbc:sqlserver://hostname:portNumber;databaseName=dataBaseName |
| Sybase | jdbc:sybase:Tds:hostname:portNumber/databaseName |

## Fig. 28.24 | Popular JDBC database URL formats.

> Software Engineering Observation 28.5
> Most database management systems require the user to log in before accessing the database contents. DriverManager method getConnection is overloaded with versions that enable the program to supply the user name and password to gain access.

## Creating a Statement for Executing Queries

Line 30 invokes Connection method createStatement to obtain an object that implements interface Statement (package java.sql). The program uses the Statement object to submit SQL statements to the database.

## Executing a Query

Lines 33–34 use the Statement object's executeQuery method to submit a query that selects all the author information from table Authors. This method returns an object that implements interface ResultSet and contains the query results. The ResultSet methods enable the program to manipulate the query result.

## Processing a Query's ResultSet

Lines 37–50 process the ResultSet. Line 37 obtains the metadata for the ResultSet as a ResultSetMetaData (package java.sql) object. The metadata describes the ResultSet's contents. Programs can use metadata programmatically to obtain information about the ResultSet's column names and types. Line 38 uses ResultSetMetaData method getColumnCount to retrieve the number of columns in the ResultSet. Lines 41–42 display the column names.

> Software Engineering Observation 28.6
> Metadata enables programs to process ResultSet contents dynamically when detailed information about the ResultSet is not known in advance.

Lines 45–50 display the data in each ResultSet. First, the program positions the ResultSet cursor (which points to the row being processed) to the first row in the ResultSet with method next (line 45). Method next returns boolean value true if it’s able to position to the next row; otherwise, the method returns false.

> **Common Programming Error 28.8**
> Initially, a ResultSet cursor is positioned before the first row. A SQLException occurs if you attempt to access a ResultSet’s contents before positioning the ResultSet cursor to the first row with method next.

If there are rows in the ResultSet, lines 47–48 extract and display the contents of each column in the current row. When a ResultSet is processed, each column can be extracted as a specific Java type. In fact, ResultSetMetaData method getColumnType returns a constant from class Types (package java.sql) indicating the type of a specified column. Programs can use these values in a switch statement to invoke ResultSet methods that return the column values as appropriate Java types. If the type of a column is Types.INTEGER, ResultSet method getInt returns the column value as an int. ResultSet get methods typically receive as an argument either a column number (as an int) or a column name (as a String) indicating which column’s value to obtain. Visit

```
java.sun.com/javase/6/docs/technotes/guides/jdbc/getstart/
GettingStartedTOC.fm.html
```

for detailed mappings of SQL data types to Java types and to determine the appropriate ResultSet method to call for each SQL data type.

> **Performance Tip 28.1**
> If a query specifies the exact columns to select from the database, the ResultSet contains the columns in the specified order. In this case, using the column number to obtain the column’s value is more efficient than using the column name. The column number provides direct access to the specified column. Using the column name requires a search of the column names to locate the appropriate column.

> **Error-Prevention Tip 28.1**
> Using column names to obtain values from a ResultSet produces code that is less error prone than obtaining values by column number—you don’t need to remember the column order. Also, if the column order changes, your code does not have to change.

For simplicity, this example treats each value as an Object. We retrieve each column value with ResultSet method getObject (line 48) then print the Object’s String representation. Unlike array indices, ResultSet column numbers start at 1. The finally block (lines 56–68) closes the ResultSet, the Statement and the database Connection. [Note: Lines 60–62 will throw NullPointerExceptions if the ResultSet, Statement or Connection objects were not created properly. For code used in industry, you should check the variables that refer to these objects to see if they’re null before you call close.]

> **Common Programming Error 28.9**
> Specifying column 0 when obtaining values from a ResultSet causes a SQLException.
