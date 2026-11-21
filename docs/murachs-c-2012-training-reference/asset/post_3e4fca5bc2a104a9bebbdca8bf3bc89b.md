
## How to use ADO.NET to write your own data access code

In the last two chapters, you learned how to use data sources to develop database applications. When you do that, Visual Studio generates the ADO.NET objects you need. That lets you develop database applications with a minimum of code.

Now, you'll learn how to create and work with ADO.NET objects through code. That lets you separate the data access code from the presentation code by placing the ADO.NET code in database classes. These classes are often reusable and can make your applications easier to read and maintain.

- How to work with connections and commands ............ 622
- How to create and work with connections ............ 622
- How to create and work with commands ............ 624
- How to create and work with parameters ............ 626
- How to use parameters in SQL statements ............ 626
- How to create parameters ............ 628
- How to work with parameters ............ 630
- How to execute commands ............ 632
- How to create and work with a data reader ............ 632
- How to execute queries that return a single value ............ 634
- How to execute action queries ............ 634
- A Customer Maintenance application that uses commands ............ 636
- The user interface ............ 636
- The class diagram for the business and database classes ............ 638
- The code for the CustomerDB class ............ 640
- The code for the StateDB class ............ 646
- The code for the MMABooksDB class ............ 646
- The code for the Customer Maintenance form ............ 648
- The code for the Add/Modify Customer form ............ 654
- Perspective ............ 658

### How to work with connections and commands

Before you can access the data in a database, you must create a connection object. Then, you must create one or more command objects that contain the SQL statements you want to execute against the database.

### How to create and work with connections

Figure 20-1 shows how you create and use a connection to access a SQL Server database. As you can see from the syntax at the top of this figure, you can specify a connection string when you create the connection. If you do, this string is assigned to the ConnectionString property. That’s the case in the code example shown in this figure. If you don’t specify a connection string when you create the connection, you have to assign a value to the ConnectionString property after you create the connection object.

Before you can use a command to access a database, you need to open the database connection. And when you’re done working with a database, you should close the connection. To open and close a connection, you use the Open and Close methods shown in this figure.

This figure also shows some of the common values that you specify in a connection string for a SQL Server database. Then, the first two examples show connection strings for a SQL Server Express LocalDB database and a SQL Server Express database. The connection string for the LocalDB database uses (LocalDB)\v11.0 for the server name, as you saw in chapter 18. In addition, it specifies the name and location of the .mdf file for the database and the type of security to be used.

The connection string for the SQL Server Express database specifies the name of the server where the database resides, the name of the database, and the type of security to be used. Here, the localhost keyword indicates that the SqlExpress database server is running on the same machine as the application. However, if you’re accessing a SQL Server database that resides on a remote server, you’ll need to modify this connection string to point to that server.

Because the requirements for each provider differ, you may need to consult the documentation for that provider to determine what values to specify. The second connection string shown in this figure, for example, is for an Access database, which uses the Jet OLE DB provider. As you can see, this connection string includes the name of the provider and the name and location of the database.

Notice in both the SQL Server and the Jet OLE DB connection strings that you must code two backslash characters (\\) for each backslash you want to include. As you may recall from chapter 4, the backslash identifies an escape sequence when coded within a string. Because of that, you have to code the \\ escape sequence to include a single backslash character.

### Two constructors for the SqlConnection class

```
new SqlConnection()
new SqlConnection(connectionString)
```

### Common properties and methods of the SqlConnection class

| Property | Description |
|---|---|
| ConnectionString | Provides information for accessing a SQL Server database. |
| Method | Description |
| Open() | Opens the connection using the specified connection string. |
| Close() | Closes the connection. |

### Common values used in the ConnectionString property for SQL Server

| Name | Description |
|---|---|
| Data source/Server | The name of the instance of SQL Server you want to connect to. |
| Initial catalog/Database | The name of the database you want to access. |
| AttachDbFilename | The path and file name for the database's .mdf file. |
| Integrated security | Determines whether the connection is secure. Valid values are True, False, and SSPI. SSPI uses Windows integrated security and is equivalent to True. |
| User ID | The user ID that's used to log in to SQL Server. |
| Password/Pwd | The password that's used to log in to SQL Server. |

### Two connection strings for the SQL Server provider

### A connection string for a SQL Server Express LocalDB database

```
Data Source=(LocalDB)\\v11.0;AttachDbFilename=C:\\Databases\\MMABooks.mdf;
Integrated Security=True
```

### A connection string for a SQL Server Express database

```
Data Source=localhost\\SqlExpress;Initial Catalog=MMABooks;Integrated Security=True
```

### A connection string for the Jet OLE DB provider

```
Provider=Microsoft.Jet.OLEDB.4.0;Data Source=C:\\Databases\\MMABooks.mdb
```

### Code that creates, opens, and closes a SQL connection

```
string connectionString =
   "Data Source=localhost\\SqlExpress;Initial Catalog=MMABooks;" +
   "Integrated Security=True";
SqlConnection connection = new SqlConnection(connectionString);
connection.Open();
...
connection.Close();
```

### Description

- You can set the ConnectionString property after you create a connection or as you create it by passing the string to the constructor of the connection class.
- The values you specify for the ConnectionString property depend on the type of database you're connecting to.

Before I go on, you should realize that the connection strings for production applications are frequently stored in configuration files outside the application. That way, they can be accessed by any application that needs them, and they can be modified without having to modify and recompile each application. How an application actually retrieves the connection string depends on how it’s stored. If it’s stored in a text file, for example, the application can use a text reader as shown in chapter 21; if it’s stored in an XML file, the application can use an XML reader as shown in chapter 22.

### How to create and work with commands

After you define the connection to the database, you create the command objects that contain the SQL statements you want to execute against the database. Figure 20-2 shows three constructors for the SqlCommand class. The first one doesn’t require arguments. When you use this constructor, you must set the Connection property to the connection to be used by the command and the CommandText property to the text of the SQL statement before you execute the command.

The second constructor accepts the SQL command text as an argument. Then, you just have to set the Connection property before you can execute the command. The third constructor accepts both the connection and the command text as arguments. The code example in the figure uses this constructor.

Another property you may need to set is the CommandType property. This property determines how the value of the CommandText property is interpreted. The values you can specify for this property are members of the CommandType enumeration that’s shown in this figure. The default value is Text, which causes the value of the CommandText property to be interpreted as a SQL statement. If the CommandText property contains the name of a stored procedure, however, you’ll need to set this property to StoredProcedure. And if the CommandText property contains the name of a table, you’ll need to set this property to TableDirect. Then, all the rows and columns will be retrieved from the table. Note that this setting is only available for the OLE DB data provider.

The last property that is shown in this figure, Parameters, lets you work with the collection of parameters for a command. You’ll see how to use this property in the next three topics.

To execute a query that a command contains, you use the Execute methods of the command shown in this figure. To execute a command that returns a result set, you use the ExecuteReader method of the command. In contrast, you use the ExecuteScalar method to execute a query that returns a single value, and you use the ExecuteNonQuery method to execute an action query. You’ll learn how to use all three of these methods later in this chapter.
