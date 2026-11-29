```
[WebMethod]
public SqlResult SQLDeleteSP(string CourseID)
{
    string cmdString = "dbo.WebDeleteCourseSP";
    SqlConnection sqlConnection = new SqlConnection();
    SqlCommand cmdSQL = new SqlCommand();
    int intDelete = 0;
    SqlResult.SQLOK = true;
    sqlConnection = SQLConn();
    if (sqlConnection == null)
    {
        SqlResult.SQLError = "Database connection is failed";
        ReportError(SqlResult);
        return null;
    }
    sqlCommand = new SqlCommand(cmdString, sqlConnection);
    sqlCommand.CommandType = CommandType.StoredProcedure;
    sqlCommand.Parameters.Add("@CourseID", SqlDbType.Text).Value = CourseID;
    intDelete = sqlCommand.ExecuteNonQuery();
    if (intDelete == 0)
    {
        SqlResult.SQLError = "Data deleting is failed";
        ReportError(SqlResult);
    }
    sqlConnection.Close();
    sqlConnection.Dispose();
    return SqlResult;
}
```

Figure 9.75 Codes for the Web method SQLDeleteSP.

+   C. An instance of our modified base class SQLBase, SQLResult, is created. This instance contains the running status of this Web method and will be returned to the calling procedure when this method is done. Also a local integer variable intDelete is declared, and this variable is used to hold the returned value from calling the ExecuteNonQuery() method after this method runs.

+   D. First, we preset a good running status of this Web method to the member data SQL0K to indicate that so far our Web method is running fine.

+   E. If any error is encountered during the database connection process, the error information is stored into the member data SQLError and reported using the user-defined ReportError() method.

+   F. The Command object is created with a constructor that includes two arguments: Command string and Connection object. Then the Command object is initialized with associated data objects and properties such as Command Type. The point is that the Command Type property must be set to the value of StoredProcedure since this command will call a stored procedure to perform this data deleting later.

+   G. Also the dynamic parameter @CourseID is assigned with the actual CourseID that is an input parameter to this Web method.

+   H. The ExecuteNonQuery() method is executed to call our stored procedure to perform this data deleting action. This method returns an integer value to indicate the running status of this method, and the returned value is assigned to the local integer variable intDelete.