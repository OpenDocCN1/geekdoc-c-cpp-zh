
You're now ready to execute the AddressBook application in Section 28.11. MySQL or any other database that supports JDBC PreparedStatements could also be used.

## 28.11 PreparedStatements

A PreparedStatement enables you to create compiled SQL statements that execute more efficiently than Statements. PreparedStatements can also specify parameters, making them more flexible than Statements—you can execute the same query repeatedly with different parameter values. For example, in the books database, you might want to locate all book titles for an author with a specific last and first name, and you might want to execute that query for several authors. With a PreparedStatement, that query is defined as follows:

```
PreparedStatement authorBooks = connection.prepareStatement(
    "SELECT LastName, FirstName, Title " +
    "FROM Authors INNER JOIN AuthorISBN " +
    "ON Authors.AuthorID=AuthorISBN.AuthorID " +
    "INNER JOIN Titles " +
    "ON AuthorISBN.ISBN=Titles.ISBN " +
    "WHERE LastName = ? AND FirstName = ?" );
```

The two question marks (?) in the preceding SQL statement's last line are placeholders for values that will be passed as part of the query to the database. Before executing a PreparedStatement, the program must specify the parameter values by using the PreparedStatement interface's set methods.

For the preceding query, both parameters are strings that can be set with PreparedStatement method setString as follows:

```
authorBooks.setString( 1, "Deitel" );
authorBooks.setString( 2, "Paul" );
```

Method setString's first argument represents the parameter number being set, and the second argument is that parameter's value. Parameter numbers are counted from 1, starting with the first question mark (?). When the program executes the preceding PreparedStatement with the parameter values set above, the SQL passed to the database is

```
SELECT LastName, FirstName, Title
FROM Authors INNER JOIN AuthorISBN
ON Authors.AuthorID=AuthorISBN.AuthorID
INNER JOIN Titles
ON AuthorISBN.ISBN=Titles.ISBN
WHERE LastName = 'Deitel' AND FirstName = 'Paul'
```

Method setString automatically escapes String parameter values as necessary. For example, if the last name is O'Brien, the statement

```
authorBooks.setString( 1, "O'Brien" );
```

escapes the ' character in O'Brien by replacing it with two single-quote characters, so that the ' appears correctly in the database.

### Performance Tip 28.2
PreparedStatements are more efficient than Statements when executing SQL statements multiple times and with different parameter values.

### Error-Prevention Tip 28.2
Use PreparedStatements with parameters for queries that receive String values as arguments to ensure that the Strings are quoted properly in the SQL statement.

Interface PreparedStatement provides set methods for each supported SQL type. It’s important to use the set method that is appropriate for the parameter’s SQL type in the database—SQLExceptions occur when a program attempts to convert a parameter value to an incorrect type.

## Address Book Application that Uses PreparedStatements

We now present an address book application that enables you to browse existing entries, add new entries and search for entries with a specific last name. Our AddressBook Java DB database contains an Addresses table with the columns addressID, FirstName, LastName, Email and PhoneNumber. The column addressID is a so-called identity column. This is the SQL standard way to represent an autoincremented column. The SQL script we provide for this database uses the SQL IDENTITY keyword to mark the addressID column as an identity column. For more information on using the IDENTITY keyword and creating databases, see the Java DB Developer’s Guide at download.oracle.com/javadb/10.6.1.0/devguide/devguide-single.html.

## Class Person

Our address book application consists of three classes—Person (Fig. 28.30), PersonQuery (Fig. 28.31) and AddressBookDisplay (Fig. 28.32). Class Person is a simple class that represents one person in the address book. The class contains fields for the address ID, first name, last name, email address and phone number, as well as set and get methods for manipulating these fields.

```
1 // Fig. 28.30: Person.java
2 // Person class that represents an entry in an address book.
3 public class Person
4 {
5 private int addressID;
6 private String firstName;
7 private String lastName;
8 private String email;
9 private String phoneNumber;
10
11 // no-argument constructor
12 public Person()
13 {
14 } // end no-argument Person constructor
15
16 // constructor
17 public Person( int id, String first, String last,
18 String emailAddress, String phone )
19 {
20 setAddressID( id );
21 setFirstName( first );
setLastName( last );
setEmail( emailAddress );
setPhoneNumber( phone );
} // end five-number Person constructor

// sets the addressID
public void setAddressID( int id )
{
	addressID = id;
} // end method setAddressID

// returns the addressID
public int getAddressID()
{
	return addressID;
} // end method getAddressID

// sets the firstName
public void setFirstName( String first )
{
	firstName = first;
} // end method setFirstName

// returns the first name
public String getFirstName()
{
	return firstName;
} // end method getFirstName

// sets the lastName
public void setLastName( String last )
{
	lastName = last;
} // end method setLastName

// returns the last name
public String getLastName()
{
	return lastName;
} // end method getLastName

// sets the email address
public void setEmail( String emailAddress )
{
	email = emailAddress;
} // end method setEmail

// returns the email address
public String getEmail()
{
	return email;
} // end method getEmail
// sets the phone number
public void setPhoneNumber( String phone )
{
   phoneNumber = phone;
} // end method setPhoneNumber

// return the phone number
public String getPhoneNumber()
{
   return phoneNumber;
} // end method getPhoneNumber
} // end class Person
```

Fig. 28.30 | Person class that represents an entry in an AddressBook. (Part 3 of 3.)

## Class PersonQueries

Class PersonQueries (Fig. 28.31) manages the address book application’s database connection and creates the PreparedStatements that the application uses to interact with the database. Lines 18–20 declare three PreparedStatement variables. The constructor (lines 23–49) connects to the database at lines 27–28.

```
// Fig. 28.31: PersonQueries.java
// Database queries used by the Address Book application.
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

public class PersonQueries
{
   private static final String URL = "jdbc:derby:AddressBook";
   private static final String USERNAME = "deitel";
   private static final String PASSWORD = "deitel";

   private Connection connection = null; // manages connection
   private PreparedStatement selectAllPeople = null;
   private PreparedStatement selectPeopleByLastName = null;
   private PreparedStatement insertNewPerson = null;

   // constructor
   public PersonQueries()
   {
      try
      {
         connection =
            DriverManager.getConnection( URL, USERNAME, PASSWORD );
// create query that selects all entries in the AddressBook
selectAllPeople =
connection.prepareStatement( "SELECT * FROM Addresses" );

// create query that selects entries with a specific last name
selectPeopleByLastName = connection.prepareStatement(
"SELECT * FROM Addresses WHERE LastName = ?" );

// insert statement that adds a new entry into the database
insertNewPerson = connection.prepareStatement(
"INSERT INTO Addresses " +
"( FirstName, LastName, Email, PhoneNumber ) " +
"VALUES ( ?, ?, ?, ? )" );
} // end try
catch ( SQLException sqlException )
{
sqlException.printStackTrace();
System.exit( 1 );
} // end catch
} // end PersonQueries constructor

// select all of the addresses in the database
public List< Person > getAllPeople()
{
List< Person > results = null;
ResultSet resultSet = null;

try
{
// executeQuery returns ResultSet containing matching entries
resultSet = selectAllPeople.executeQuery();
results = new ArrayList< Person >();

while ( resultSet.next() )
{
results.add( new Person(
resultSet.getInt( "addressID" ),
resultSet.getString( "FirstName" ),
resultSet.getString( "LastName" ),
resultSet.getString( "Email" ),
resultSet.getString( "PhoneNumber" ) ) );
} // end while
} // end try
catch ( SQLException sqlException )
{
sqlException.printStackTrace();
} // end catch
finally
{
try
{
resultSet.close();
} // end try
```

Fig. 28.31 | PreparedStatements used by the Address Book application. (Part 1 of 4.)
