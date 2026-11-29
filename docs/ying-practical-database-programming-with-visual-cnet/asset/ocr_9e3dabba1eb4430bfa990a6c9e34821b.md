```
[WebMethod]
public DataSet GetSQLSelectDataSet(string FacultyName)
{
    SqlConnection sqlConnection = new SqlConnection();
    SqlSelectResult.SQLResult = new SqlSelectResult();
    SqlSelectResult.SQLRequestOK = false;
    SqlDataAdapter FacultyAdapter = new SqlDataAdapter();
    DataSet dsFaculty = new DataSet();
    int intResult = 0;
    string cmdString = "SELECT Faculty_id, office, phone, college, title, email FROM Faculty " +
    "WHERE Faculty_name LIKE @facultyName";
    SqlResult.SQLRequestOK = true;
    sqlConnection = SqlConn();
    if (sqlConnection == null)
    {
        SqlSelectResult.SQLRequestError = "Database connection is failed";
        ReportError(SqlResult);
        return null;
    }
    sqlCommand.Connection = sqlConnection;
    sqlCommand.CommandType = CommandType.Text;
    sqlCommand.CommandText = cmdString;
    sqlCommand.Parameters.Add("@facultyName", SqlDbType.Text).Value = FacultyName;
    FacultyAdapter.SelectCommand = sqlCommand;
    intResult = FacultyAdapter.Fill(dsFaculty, "Faculty");
    if (intResult == 0)
    {
        SqlSelectResult.SQLRequestError = "No matched faculty found";
        ReportError(SqlResult);
    }
    sqlConnection.Close();
    sqlCommand.Dispose();
    FacultyAdapter.Dispose();
    return dsFaculty;
}
```

Figure 9.23 Modified Web method—GetSQLSelectDataSet.

and we do not need to create multiple member data in our application class to hold those
data items. Finally the size of our coding body will be greatly reduced when a DataSet
is used, especially for a large block of data that is queried via a Web Service project.

To distinguish the Web methods we developed before, we can add another new Web
method named GetSQLSelectDataSet into our Web Service project. To do that, open
our code-based page if it is not opened, highlight and select the whole coding body of
our first Web method GetSQLSelect, including the method header and coding body.
Then copy and paste it at the bottom of our page (must be inside our Web service class).
Perform the modifications shown in Figure 9.23 to this copied Web method to make it
our third Web method. The modified parts have been highlighted in bold.

Let's take a closer look at this modified Web method to see how it works.

+   A. The Web method's name is modified by attaching "DataSet" to the end of the original
+   method name. Also the nominal name of the returning object is changed to DataSet, which
+   means that this Web method will return a DataSet.

+   B. Two new data objects, FacultyAdapter and dsFaculty, are created, and these two objects
+   work as a DataAdapter and a DataSet, respectively. A local integer variable intResult is