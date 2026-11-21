# Two constructors for the SqlConnection class

```
new SqlConnection()
new SqlConnection(connectionString)
```

# Common properties and methods of the SqlConnection class

| Property | Description |
|---|---|
| ConnectionString | Provides information for accessing a SQL Server database. |
| Method | Description |
| Open() | Opens the connection using the specified connection string. |
| Close() | Closes the connection. |

# Common values used in the ConnectionString property for SQL Server

| Name | Description |
|---|---|
| Data source/Server | The name of the instance of SQL Server you want to connect to. |
| Initial catalog/Database | The name of the database you want to access. |
| AttachDbFilename | The path and file name for the database's .mdf file. |
| Integrated security | Determines whether the connection is secure. Valid values are True, False, and SSPI. SSPI uses Windows integrated security and is equivalent to True. |
| User ID | The user ID that's used to log in to SQL Server. |
| Password/Pwd | The password that's used to log in to SQL Server. |

# Two connection strings for the SQL Server provider

# A connection string for a SQL Server Express LocalDB database

```
Data Source=(LocalDB)\\MSSQLLocalDB;AttachDbFilename=C:\\Databases\\MMABooks.mdf;Integrated Security=True
```

# A connection string for a SQL Server Express database

```
Data Source=localhost\\SqlExpress;Initial Catalog=MMABooks;Integrated Security=True
```

# A connection string for the Jet OLE DB provider

```
Provider=Microsoft.Jet.OLEDB.4.0;Data Source=C:\\Databases\\MMABooks.mdb
```

# Code that creates, opens, and closes a SQL connection

```
string connectionString = "Data Source=localhost\\SqlExpress;" +
"Initial Catalog=MMABooks;Integrated Security=True";
SqlConnection connection = new SqlConnection(connectionString);
connection.Open();
...
connection.Close();
```

# Description

+   * You can set the ConnectionString property after you create a connection or as you create it by passing the string to the constructor of the connection class.
+   * The values you specify for the ConnectionString property depend on the type of database you're connecting to.