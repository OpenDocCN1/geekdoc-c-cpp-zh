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

efficient ways to do this is to use the try ... catch block to embed this Open() operation
to try to find and catch the typical possible errors caused by this connection. An example
coding of opening an OLEDB connection is shown in Figure 3.3.

The Microsoft.ACE.OLEDB.12.0 driver, which is a driver for the Microsoft Access
2007, is used as the data provider and the Microsoft Access 2007 database file CSE_
DEPT.accdb is located at the database\Access folder at our local computer. The Open()
method, which is embedded inside the try ... catch block, is executed after a new
OleDbConnection object is created to open this connection. Two possible typical errors,
either an OleDbException or an InvalidOperationException, could be happened after
this Open() method is executed. A related message would be displayed if any one of
those errors occurred and was caught.

To make sure that the connection is bug-free, one of the properties of the Connection
class, State, is used. This property has two possible values: Open or Closed. By checking
this property, we can inspect whether this connection is successful or not. The project
will be exited if this connection fails since we can do nothing without this connection
object being set up and our database connection being successful.

# 3.4.2.2 Close() Method of Connection Class

The Close() method is a partner of the Open() method, and it is used to close a connec-
tion between your database and your applications when you have finished your data
operations to the data source. You should close any connection object you connected to
your data source after you finished the data access to any data source, otherwise a pos-
sible error may be encountered when you try to reopen that connection the next time
you run your project.