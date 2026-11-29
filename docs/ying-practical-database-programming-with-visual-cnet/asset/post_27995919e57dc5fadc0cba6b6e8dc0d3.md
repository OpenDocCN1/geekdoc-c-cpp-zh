
## Table 3.3 Connection Classes and Databases

| Connection Class | Associated Database |
|---|---|
| OdbcConnection | ODBC Data Source |
| OleDbConnection | OLE DB Database |
| SqlConnection | SQL Server Database |
| OracleConnection | Oracle Database |

quite a few parameters to define a connection, but only five of them are popularly utilized for most data-driven applications:

- 1. Provider
- 2. Data source
- 3. Database
- 4. User ID
- 5. Password

For different databases, the parameters contained in the connection string may have little difference. For example, both OLE DB and ODBC databases need all of these five parameters to be included in a connection string to connect to an OleDb or Odbc data source. But for the SQL Server database connection, you may need to use the Server to replace the Provider parameter, and for the Oracle database connection, you do not need the Provider and Database parameters at all for your connection string. You can find these differences in Section 5.20.2.

The parameter names in a connection string are case insensitive, but some of parameters such as the Password or PWD may be case sensitive. Many of the connection string properties can be read out separately. For example, one of properties, state, is one of the most useful property for your data-driven applications. By checking this property, you can get to know what is the current connection status between your database and your project, and this checking is necessary for you to make the decision about which way your program is supposed to go. Also you can avoid the unnecessary errors related to the data source connection by checking this property. For example, you cannot perform any data operation if your database has not been connected to your application. By checking this property, you can get a clear picture whether your application is connected to your database or not.

A typical data connection instance with a general connection string can be expressed by the following codes:

```
xxxxConnection Connection
= new xxxxConnection("Provider=MyProvider;" +
"Data Source=MyServer;" +
"Database=MyDatabase;" +
"User ID=MyUserID;" +
"Password=MyPassWord;")
```

where xxx should be replaced by the selected Data Provider in your real application, such as OleDb, Sql, or Oracle. You need to use the real parameter values implemented in your applications to replace those nominal values such as MyServer, MyDatabase, MyUserID, and MyPassWord in your application.

The Provider parameter indicates the database driver you selected. If you installed a local SQL server and client such as the SQL Server 2005 Express on your computer, the Provider should be localhost. If you are using a remote SQL Server instance, you need to use that remote server's network name. If you are using the default named instance of SQLX on your computer, you need to use .\SQLXPRESS as the value for your Provider parameter. For the Oracle server database, you do not need to use this parameter.

The Data Source parameter indicates the name of the network computer on which your SQL server or Oracle server is installed and running. The Database parameter identifies your database name. The User ID and Password parameters are used for the security issue for your database. In most cases, the default Windows NT Security Authentication is utilized. Some typical Connection instances used for the different databases are listed below:

```
**OLE DB Data Provider for Microsoft Access Database:**
OleDbConnection Connection
= new OleDbConnection("Provider=Microsoft.Jet.OLEDB.4.0;" +
"Data Source=C:\database\CSE_DEPT.mdb;" +
"User ID=MyUserID;" +
"Password=MyPassWord;")
```

```
**SQL Server Data Provider for SQL Server Database:**
SqlConnection Connection
= new SqlConnection("Server=localhost;" +
"Data Source=YBATI\SQLXPRESS;" +
"Database=CSE_DEPT;" +
"Integrated Security=SSPI")
```

```
**Oracle Data Provider for Oracle Database:**
OracleConnection Connection
= new OracleConnection("Data Source=XE;" +
"User Id=system;" +
"Password=rebacK")
```

Besides these important properties such as the connection string and state, the Connection class contains some important methods, such as the Open() and Close() methods. To make a real connection between your data source and your application, the Open() method is needed, and the Close() method is also needed when you finished the data operations and you want to exit your application.

### 3.4.2.1 Open() Method of Connection Class

To create a real connection between your database and your applications, the Open() method of the Connection class is called, and it is used to open a connection to a data source with the property settings specified by the connection string. An important issue for this connection is that you must make sure that this connection is a bug-free connection, in other words, the connection is successful and you can use this connection to access data from your application to your desired data source without any problem. One of the

```
string strConnectionString = "Provider=Microsoft.ACE.OLEDB.12.0;" +
"Data Source=C:\\Database\\Access\\CSE_DEPT.accdb;";
accConnection = new OleDbConnection(strConnectionString);
try
{
accConnection.Open();
}
catch (OleDbException e)
{
MessageBox.Show("Access Error");
MessageBox.Show("Error Code = " + e.ErrorCode);
MessageBox.Show("Error Message = " + e.Message);
}
catch (InvalidOperationException e)
{
MessageBox.Show("Invalid Message = " + e.Message);
}
if (accConnection.State != ConnectionState.Open)
{
MessageBox.Show("Database connection is Failed");
Application.Exit();
}
}
```

Figure 3.3 Example coding of the opening a connection.

The Microsoft.ACE.OLEDB.12.0 driver, which is a driver for the Microsoft Access 2007, is used as the data provider and the Microsoft Access 2007 database file CSE_DEPT.accdb is located at the database\Access folder at our local computer. The Open() method, which is embedded inside the try ... catch block, is executed after a new OleDbConnection object is created to open this connection. Two possible typical errors, either an OleDbException or an InvalidOperationException, could be happened after this Open() method is executed. A related message would be displayed if any one of those errors occurred and was caught.

To make sure that the connection is bug-free, one of the properties of the Connection class, State, is used. This property has two possible values: Open or Closed. By checking this property, we can inspect whether this connection is successful or not. The project will be exited if this connection fails since we can do nothing without this connection object being set up and our database connection being successful.

### 3.4.2.2 Close() Method of Connection Class

The Close() method is a partner of the Open() method, and it is used to close a connection between your database and your applications when you have finished your data operations to the data source. You should close any connection object you connected to your data source after you finished the data access to any data source, otherwise a possible error may be encountered when you try to reopen that connection the next time you run your project.

```
' clean up the objects used
accConnection.Close()
accConnection.Dispose()
```

Figure 3.4 Example coding for the cleanup of resources.

Unlike the Open() method, which is a key to your data access and operation to your data source, the Close() method does not throw any exceptions when you try to close a connection that has already been closed. So you do not need to use a try ... catch block to catch any error for this method.

## 3.4.2 Dispose() Method of Connection Class

The Dispose() method of the Connection class is an overloaded method and it is used to release the resources used by the Connection object. You need to call this method after the Close() method is executed to perform a cleanup job to release all resources used by the Connection object during your data access and operations to your data source. Although it is unnecessary for you to have to call this Dispose() method to do the cleanup job since one of system tools, Garbage Collection, can periodically check and clean all resources used by unused objects in your computer, it is highly recommended for you to make this kind of coding to make your program more professional and efficient. A piece of example code is shown in Figure 3.4.

Now that we finished the discussion for the first component defined in a Data Provider, the Connection object, let's take a look at the next object, the Command object. Since a close relationship exists between the Command and the Parameter object, we discuss these two objects in one section.

## 3.4.3 Command and Parameter Classes

Command objects are used to execute commands against your database such as a data query, an action query, and even a stored procedure. In fact, all data accesses and data operations between your data source and your applications are achieved by executing the Command object with a set of parameters.

Command class can be divided into different categories, and these categories are based on the different Data Providers. For the popular Data Providers, such as OLE DB, ODBC, SQL Server, and Oracle, each one has its own Command class. Each Command class is identified by a different prefix such as OleDbCommand, OdbcCommand, SqlCommand, and OracleCommand. Although these different Command objects belong to the different Data Providers, they have similar properties and methods, and they are equivalent in functionalities.

Depending on the architecture of the ADO.NET, the Command object can have two different roles when you are using it to perform a data query or a data action. Refer to Figures 3.1 and 3.2. In Figure 3.1, if a TableAdapter is utilized to perform a data query and all data tables are embedded into the DataSet as a data-caching unit, the Command object is embedded into the different query methods of the TableAdapter, such as SelectCommand, InsertCommand, UpdateCommand, and DeleteCommand, and is ex
