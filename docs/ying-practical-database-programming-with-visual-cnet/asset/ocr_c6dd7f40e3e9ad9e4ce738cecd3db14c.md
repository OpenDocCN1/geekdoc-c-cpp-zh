```
[WebMethod]
public DataSet OracleInsertDataSet(string FacultyName, string CourseID, string Course, string Schedule,
    string Classroom, int Credit, int Enroll)
{
    string cmdString = "INSERT INTO COURSE VALUES (course_id, course, credit, classroom, * +
    "schedule, enrollment, faculty_id)";
    OracleConnection oraConnection = new OracleConnection();
    OracleInsertBase.SetOraResult = new OracleInsertBase();
    OracleConnection oraCommand = new OracleCommand();
    OracleDataAdapter oraDataAdapter = new OracleDataAdapter();
    DataSet dsCourse = new DataSet();
    int intResult = 0;
    string FacultyID();
    SetOraResult.OracleInsertOK = true;
    if (oraConnection == OracleConn());
    {
        if (oraConnection == null)
        {
            SetOraResult.OraInsertError = "Database connection is failed";
            ReportError(SetOraResult);
            return null;
        }
    }
    oraConnection.Connection = oraConnection;
    oraCommand.CommandText = cmdString;
    oraCommand.CommandText = "SELECT faculty_id FROM Faculty WHERE faculty_name = '" + FacultyName + "'";
    oraCommand.Parameters.Add("FacultyName", OracleType.VarChar).Value = FacultyName;
    FacultyID = (string)oraCommand.ExecuteScalar();
    oraCommand.Parameters.Clear();
    oraCommand.CommandText = cmdString;
    oraCommand.Parameters.Add("@facultyID", OracleType.VarChar).Value = FacultyID;
    oraCommand.Parameters.Add("@courseID", OracleType.VarChar).Value = CourseID;
    oraCommand.Parameters.Add("@course", OracleType.VarChar).Value = Course;
    oraCommand.Parameters.Add("@schedule", OracleType.VarChar).Value = Schedule;
    oraCommand.Parameters.Add("@classroom", OracleType.VarChar).Value = Classroom;
    oraCommand.Parameters.Add("@credit", OracleType.Int32).Value = Credit;
    oraCommand.Parameters.Add("@enroll", OracleType.Int32).Value = Enroll;
    CourseAdapter.InsertCommand = oraCommand;
    intResult = CourseAdapter.InsertCommand.ExecuteNonQuery();
    if (intResult == 0)
    {
        SetOraResult.OracleInsertError = "No matched course found";
        ReportError(SetOraResult);
    }
    oraCommand.Parameters.Clear();
    oraCommand.CommandText = "SELECT * FROM Course WHERE faculty_id = FacultyID";
    oraCommand.Parameters.Add("@facultyID", OracleType.VarChar).Value = FacultyID;
    CourseAdapter.SelectCommand = oraCommand;
    CourseAdapter.Fill(dsCourse, "Course");
    CourseAdapter.Dispose();
    oraCommand.Dispose();
    oraConnection.Close();
    return dsCourse;
}
```

Figure 9.124 Modified Web method OracleInsertDataSet.

+   A. Change the name of this method from SQLInsertDataSet to OracleInsertDataSet.
+   B. Change the query string by replacing the @ symbol before each input parameter with the colon operator :, and this is required by the Oracle database operation.
+   C. Change the prefix from Sql to Oracle for all data classes and from sql to ora for all data objects used in this method. Also change the name of the returned instance from