
## Table 4-3 Get Methods of the ResultSet Interface

| Method | Description |
| --- | --- |
| BigDecimal getBigDecimal(String columnName) | Gets the value of the specified column as a BigDecimal. |
| BigDecimal getBigDecimal(int columnIndex) | Gets the value of the specified column as a BigDecimal. |
| boolean getBoolean(String columnName) | Gets the value of the specified column as a boolean. |
| boolean getBoolean(int columnIndex) | Gets the value of the specified column as a boolean. |
| Date getDate(String columnName) | Gets the value of the specified column as a Date. |
| Date getDate(int columnIndex) | Gets the value of the specified column as a Date. |
| double getDouble(String columnName) | Gets the value of the specified column as a double. |
| double getDouble(int columnIndex) | Gets the value of the specified column as a double. |
| float getFloat(String columnName) | Gets the value of the specified column as a float. |
| float getFloat(int columnIndex) | Gets the value of the specified column as a float. |
| int getInt(String columnName) | Gets the value of the specified column as an int. |
| int getInt(int columnIndex) | Gets the value of the specified column as an int. |
| long getLong(String columnName) | Gets the value of the specified column as a long. |
| long getLong(int columnIndex) | Gets the value of the specified column as a long. |
| short getShort(String columnName) | Gets the value of the specified column as a short. |
| short getShort(int columnIndex) | Gets the value of the specified column as a short. |
| String getString(String columnName) | Gets the value of the specified column as a String. |
| String getString(int columnIndex) | Gets the value of the specified column as a String. |

Here's a bit of code that gets the title, year, and price for the current row:

```
String title = row.getString("title");
int year = row.getInt("year");
double price = row.getDouble("price");
```

The following code does the same thing, assuming the columns appear in order:

```
String title = row.getString(1);
int year = row.getInt(2);
double price = row.getDouble(3);
```

Note that unlike almost every other index in Java, column indexes start with 1, not 0.

## Putting it all together: A program that reads from a database

Now that you've seen the various elements that make up a program that uses JDBC to query a database, Listing 4-1 shows a program that reads data from the movies database and lists it on the console. When you run this program, the following appears on the console:

```
1946: It's a Wonderful Life ($16.45)
1974: Young Frankenstein ($18.65)
1977: Star Wars ($19.75)
1987: The Princess Bride ($18.65)
1989: Glory ($16.45)
1997: The Game ($16.45)
1998: Shakespeare in Love ($21.95)
2009: Zombieland ($20.85)
2010: The King's Speech ($19.64)
2013: Star Trek Into Darkness ($21.95)
```

## Listing 4-1: The Movie Listing Program

```
import java.sql.*;
import java.text.NumberFormat;

public class ListMovies
{
    public static void main(String[] args)
    {
        NumberFormat cf = NumberFormat.getCurrencyInstance();
        ResultSet movies = getMovies();
        try
        {
            while (movies.next())
```

### Listing 4-1 (continued)

```
{
    Movie m = getMovie(movies);
    String msg = Integer.toString(m.year);
    msg += "\n" + m.title;
    msg += " (" + m.format + " " + m.price + ")";
    System.out.println(msg);
}
catch (SQLException e)
{
    System.out.println(e.getMessage());
}
}
```

```
private static ResultSet getMovies()
{
    Connection con = getConnection();
    try
    {
        Statement s = con.createStatement();
        String select = "Select title, year, price "
            + "From movie order by year";
        ResultSet rows = s.executeQuery(select);
        return rows;
    }
    catch (SQLException e)
    {
        System.out.println(e.getMessage());
    }
    return null;
}
```

```
private static Connection getConnection()
{
    Connection con = null;
    try
    {
        Class.forName("com.mysql.jdbc.Driver");
        String url = "jdbc:mysql://localhost/Movies";
        String user = "root";
        String pw = "PassWord";
        con = DriverManager.getConnection(url, user, pw);
    }
    catch (ClassNotFoundException e)
    {
        System.out.println(e.getMessage());
        System.exit(0);
    }
    catch (SQLException e)
    {
        System.out.println(e.getMessage());
        System.exit(0);
    }
}
```

```
return con;
}
```

```
private static Movie getMovie(ResultSet movies)
{
    try
    {
        String title = movies.getString("Title");
        int year = movies.getInt("Year");
        double price = movies.getDouble("Price");
        return new Movie(title, year, price);
    }
    catch (SQLException e)
    {
        System.out.println(e.getMessage());
    }
    return null;
}
```

```
private static class Movie
{
    public String title;
    public int year;
    public double price;
    public Movie(String title, int year, double price)
    {
        this.title = title;
        this.year = year;
        this.price = price;
    }
}
```

The following paragraphs describe the basics of how this program works:

- The main method begins by calling the getMovies method to get a ResultSet object that contains the movies to be listed. Then a while loop reads each row of the result set. The getMovie method is called to create a Movie object from the data in the current row. Then an output string is created and sent to the console. The loop is contained in a try/catch statement because the next method may throw SQLException.

- The getMovies method is responsible for getting a database connection, and then querying the database to get the movies. The first task is delegated to the getConnection method. Then a Statement is created and executed with the following select statement:
  - select title, year, price from movie order by year
  - Then the result set is returned to the main method.

- The getConnection method creates a Connection object to the database. Note that the user ID and password are hard-coded into this method. In a real application, you get this information from the user or from a configuration file.

- The getMovie method extracts the title, year, and price from the current row and uses these values to create a Movie object.

- The Movie class is created as an inner class. To keep this application simple, this class uses public fields and a single constructor that initializes the fields with the values passed as parameters.

## Updating SQL Data

Besides executing select statements, you can also use a Statement object to execute insert, update, or delete statements as well. To do that, call the executeUpdate method instead of the executeQuery method. This method returns an int value that indicates how many rows were updated. You can test the return value to determine whether the data was properly updated.

Here's a method that accepts a movie ID, a last name, and a first name, and then inserts a row into the friend table:

```
private static void loanMovie(int id, String lastName,
String firstName)
{
Connection con = getConnection();
try
{
Statement stmt = con.createStatement();
String insert = "insert into friend "
+ "(lastname, firstname, movieid) "
+ "values ("
+ "\"" + lastName + "\", \""
+ firstName + "\", \"" + id
+ "\")";
int i = stmt.executeUpdate(insert);
if (i == 1)
System.out.println("Loan recorded.");
else
System.out.println("Loan not recorded.");
}
catch (SQLException e)
{
System.out.println(e.getMessage());
System.exit(0);
}
}
```

The getConnection method called at the start of this method is the same getConnection method in Listing 4-1. After a connection is created, a Statement object is created, and an insert statement is constructed using the values passed via the parameters. For example, if you pass id 3, last name Haskell, and first name Eddie, the following insert statement is built:

```
Insert into friend (lastname, firstname, movieid)
Values ("Haskell", "Eddie", 3)
```

Then the executeUpdate method is called to execute the insert statement. An if statement is used to determine whether the row is inserted.

You can execute update or delete statements in the same manner.

![](img/a7a3ea72276c112c1453bb006c12f3e8_816_0.png)

While you're testing database code that executes SQL statements constructed from strings like this, throw a System.out.println call to print the statement to the console. That way, you can verify that the statement is being created properly.

## Using an Updatable RowSet Object

If you're using a newer JDBC driver (one that supports JDBC 2.0 or later), you have another option for updating data: with an updatable result set. With an updatable result set, you can change data in a result set row, add a row to the result set, or delete a row from the result set. When you do, the updates are automatically written back to the underlying database.

To create an updatable result set, you must specify the ResultSet.CONCUR_UPDATABLE field on the createStatement method when you create the Statement object, like this:

```
Statement stmt = con.createStatement(
 ResultSet.TYPE_SCROLL_SENSITIVE,
 ResultSet.CONCUR_UPDATABLE);
```

The first parameter indicates that the result set is scrollable, which means you can move the cursor backward and forward through the result set. You can use the methods listed in Table 4-4 to scroll the result set. This parameter also indicates that the result set can be synchronized with the database so that any changes made by other users are reflected in the result set.
