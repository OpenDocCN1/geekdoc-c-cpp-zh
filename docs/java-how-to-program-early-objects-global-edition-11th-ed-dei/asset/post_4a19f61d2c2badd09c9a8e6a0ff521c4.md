
Installed the JDK if it differs from those listed above). See the Before You Begin section of this book for information on setting environment variables.

### 24.5.1 Creating the Chapter's Databases on Windows

After setting the JAVA_HOME environment variable, perform the following steps:

- 1. Run Notepad as an administrator. To do this on Windows 7, select Start > All Programs > Accessories, right click Notepad and select Run as administrator. On Windows 10, search for Notepad, right click it in the search results and select Advanced in the app bar, then select Run as administrator.

- 2. From Notepad, open the batch file setEmbeddedCP.bat that is located in the JDK installation folder's db\bin folder.

- 3. Locate the line

```
@rem set DERBY_INSTALL=
and change it to
@set DERBY_INSTALL=%JAVA_HOME%\db
```

Save your changes and close this file.

- 4. Open a Command Prompt window and change to the JDK installation folder's db\bin folder. Then, type setEmbeddedCP.bat and press Enter to set the environment variables required by Java DB.

- 5. Use the cd command to change to this chapter's examples folder, then to the subfolder books\examples. This folder contains a SQL script books.sql that builds the books database.

- 6. Execute the following command (with the quote marks) to start the Java DB command-line tool—the double quotes are necessary because the path that the environment variable %JAVA_HOME% represents contains a space.

```
"%JAVA_HOME%\db\bin\ij"
```

- 7. At the ij> prompt type the following command and press Enter to create the books database in the current directory and create the user deitel with the password deitel for accessing the database:

```
connect 'jdbc:derby:books;create=true;user=deitel;
password=deitel';
```

- 8. To create the database table and insert sample data in it, we've provided the file books.sql in this example's directory. To execute this SQL script, type

```
run 'books.sql';
```

Once you create the database, you can execute the SQL statements presented in Section 24.4 to confirm their execution. Each command you enter at the ij> prompt must be terminated with a semicolon (;).

- 9. Change directories to the addressbook_example subfolder of the ch24 examples folder, which contains the SQL script addressbook.sql that builds the addressbook database. Repeat Steps 6–9. In each step, replace books with addressbook.

- 10. To terminate the Java DB command-line tool, type

```
exit;
```

You're now ready to execute this chapter's examples.

### 24.5.2 Creating the Chapter's Databases on macOS

After setting the JAVA_HOME environment variable, perform the following steps:

- 1. Open a Terminal, then type:

```
DERBY_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_112/Contents/Home/db
```

and press Enter. Then type

```
export DERBY_HOME
```

and press Enter. This specifies where Java DB is located on your Mac.

- 2. In the Terminal window, change directories to the JDK installation folder's db/bin folder. Then, type ./setEmbeddedCP and press Enter to set the environment variables required by Java DB.

- 3. In the Terminal window, use the cd command to change to the books_examples directory. This directory contains a SQL script books.sql that builds the books database.

- 4. Execute the following command to start the command-line tool for interacting with Java DB:

```
$JAVA_HOME/db/bin/ij
```

- 5. Perform Steps 7–9 of Section 24.5.1 to create the books database.

You're now ready to execute this chapter's examples.

### 24.5.3 Creating the Chapter's Databases on Linux

After setting the JAVA_HOME environment variable, perform the following steps:

- 1. Open a shell window.

- 2. Perform the steps in Section 24.5.2, but in Step 1, set DERBY_HOME to

```
DERBY_HOME=YourLinuxJDKInstallationFolder/db
```

On our Ubuntu Linux system, this was:

```
DERBY_HOME=/usr/lib/jvm/java-7-oracle/db
```

You're now ready to execute this chapter's examples.

## 24.6 Connecting to and Querying a Database

The example of Fig. 24.23 performs a simple query on the books database that retrieves the entire Authors table and displays the data. The program illustrates connecting to the database, querying the database and processing the result. The discussion that follows presents the key JDBC aspects of the program.

```
// Fig. 24.23: DisplayAuthors.java
// Displaying the contents of the Authors table.
import java.sql.Connection;
import java.sql.Statement;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.ResultSetMetaData;
import java.sql.SQLException;

public class DisplayAuthors {
public static void main( String args[] ) {
final String DATABASE_URL = "jdbc:derby:books";
final String SELECT_QUERY =
"SELECT authorID, FirstName, LastName FROM authors";

// use try-with-resources to connect to and query the database
try (
Connection connection = DriverManager.getConnection(
DATABASE_URL, "deitel", "deitel");
Statement statement = connection.createStatement();
ResultSet resultSet = statement.executeQuery( SELECT_QUERY ) ) {

// get ResultSet's meta data
ResultSetMetaData metaData = resultSet.getMetaData();
int numberOfColumns = metaData.getColumnCount();

System.out.printf( "Authors Table of Books Database:%n%n" );

// display the names of the columns in the ResultSet
for ( int i = 1; i <= numberOfColumns; i++ )
System.out.printf( "%-8s\t", metaData.getColumnName( i ) );

System.out.println();

// display query results
while ( resultSet.next() )
for ( int i = 1; i <= numberOfColumns; i++ )
System.out.printf( "%-8s\t", resultSet.getObject( i ) );

System.out.println();
}

catch ( SQLException sqlException ) {
sqlException.printStackTrace();
}
}
}
```

Fig. 24.23 | Displaying the contents of the Authors table. (Part 1 of 2.)

| AUTHORID | FIRSTNAME | LASTNAME |
| :--- | :--- | :--- |
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 4 | Dan | Quirk |
| 5 | Michael | Morgano |

Fig. 24.23 | Displaying the contents of the Authors table. (Part 2 of 2)

Lines 3–8 import the JDBC interfaces and classes from package java.sql used in this program. Method main connects to the books database, queries the database, displays the query result and closes the database connection. Line 12 declares a String constant for the database URL. This identifies the name of the database to connect to, as well as information about the protocol used by the JDBC driver (discussed shortly). Lines 13–14 declare a String constant representing the SQL query that will select the authorID, firstName and lastName columns from the database’s authors table.

### 24.6.1 Automatic Driver Discovery

JDBC supports automatic driver discovery—it loads the database driver into memory for you. To ensure that the program can locate the driver class, you must include the class’s location in the program’s classpath when you execute the program. You did this for Java DB in Section 24.5 when you executed the setEmbeddedCP.bat or setEmbeddedCP file on your system—that step configured a CLASSPATH environment variable in the command window for your platform. After doing so, you can run this application simply using the command

```
java DisplayAuthors
```

### 24.6.2 Connecting to the Database

The JDBC interfaces we use in this example extend the AutoCloseable interface, so you can use objects that implement these interfaces with the try-with-resources statement (lines 17–45). Lines 18–21 create this example’s AutoCloseable objects, which are closed when the try block terminates (line 42) or if an exception occurs during the try block’s execution. Each object created in the parentheses following keyword try must be separated from the next by a semicolon (;).

Lines 18–19 create a Connection object that manages the connection between the Java program and the database. Connection objects enable programs to create SQL statements that manipulate databases. The program initializes connection with the result of a call to the DriverManager class’s static method getConnection. The method’s arguments are:

- a String that specifies the database URL,
- a String that specifies the username, and
- a String that specifies the password.
