```
[WebMethod]
Public SQLInsertBase GetSQLInsert(string Faculty_Name)
{
    string cmdString = "SELECT Course.course_id FROM Course JOIN Faculty " +
    "ON (Course.faculty_id LIKE Faculty.faculty_id) AND (Faculty.faculty_name LIKE @name)";
    SqlConnection sqlConnection = new SqlConnection();
    SqlInsertBase GetSQLResult = new SqlInsertBase();
    SqlCommand cmdSql = new SqlCommand();
    SqlDataReader sqlReader;

    GetsQLResult.SQLInsertOK = true;
    GetsQLResult.SQLInsertError = null;

    try
    {
        GetsQLResult.SQLInsertResult =
        ReportError(GetSQLResult);
        return null;
    }
    SqlCommand.Connection = sqlConnection;
    sqlCommand.CommandType = CommandType.Text;
    sqlCommand.CommandText = cmdString;
    sqlCommand.Parameters.Add("@name", SqlDbType.Text).Value = Faculty_Name;
    sqlReader = cmdSql.ExecuteReader();

    if (sqlReader.HasRows == true)
    {
        FillCourseReader(ref GetsQLResult, sqlReader);
    }
    else
    {
        GetsQLResult.SQLInsertError = "No matched course found";
        ReportError(GetSQLResult);
    }

    sqlReader.Close();
    sqlConnection.Close();
    sqlCommand.Dispose();
    return GetSQLResult;
}
```

# Figure 9.47 Codes for our second Web GetSQLInsert method.

up-to-date standard is recommended. Refer to Section 5.19.2.5 to get more detailed discussions for this topic. The nominal name of the input dynamic parameter to this query is @name.

+   C. All used data objects are declared here, such as the Connection, Command, and DataReader objects A returned object GetSQLResult that is instantiated from our base class SQLInsertBase is also created, and it will be returned to the calling procedure to send back the queried course information.

+   D. Initially we set the running status of our Web method to OK.

+   E. The user-defined method SQLConn() is called to connect to our sample database. A warning message is assigned to the member data in our returned object and the user-defined method ReportError() is executed to report this error if an error occurs for this connection.

+   F. The Command object is initialized with appropriate properties such as the Connection object, Command type, and Command text.

+   G. The real input parameter type FacultyName is assigned to the dynamic parameter @name using the Add() method.