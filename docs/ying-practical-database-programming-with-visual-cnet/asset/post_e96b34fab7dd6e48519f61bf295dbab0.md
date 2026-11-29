
```
[WebMethod]
public OracleBase GetOracleCourseDetail(string CourseID)
{
    string cmdString = "WebSelectCourseSP.SelectCourse";
    OracleConnection oraConnection = new OracleConnection();
    oraConnection.ConnectionString = OraDBConStr;
    OracleDataReader oraReader;
    OracleParameter paramCourseID = new OracleParameter();
    OracleParameter paramReturnInfo = new OracleParameter();
    OracleParameter oraParmOk = new OracleParameter();
    oraParmOk.Direction = ParameterDirection.Output;
    oraParmOk.OracleDbType = OracleDbType.Int32;
    oraParmOk.Size = 128;
    if (oraConnection == null)
    {
        OraResult.Error = "Database connection is failed";
        ReportError(OraResult);
        return null;
    }
    paramCourseID.ParameterName = "CourseID";
    paramCourseID.OracleType = OracleType.VarChar;
    paramCourseID.Value = CourseID;
    paramCourseID.Direction = ParameterDirection.Input;
    paramCourseID.OracleDbType = OracleType.Cursor;
    paramCourseID.Info.Direction = ParameterDirection.Output;    //this is very important
    OracleCommand oraCommand = new OracleCommand(cmdString, oraConnection);
    oraCommand.CommandType = CommandType.StoredProcedure;
    oraCommand.Parameters.Add(paramCourseID);
    oraCommand.Parameters.Add(paramReturnInfo);
    oraReader = oraCommand.ExecuteReader();
    if ((oraReader.HasRows == true))
    {
        FillCourseDetail(ref OraResult, oraReader);
    }
    else
    {
        OraResult.OracleError = "No matched course found";
        ReportError(OraResult);
    }
    oraReader.Close();
    oraConnection.Close();
    oraConnection.Dispose();
    return OraResult;
}
```

Figure 9.145 Modified Web method GetOracleCourseDetail.

- B. Modify the content of the query string and make it equal to the name of the Package we developed in the Section 9.10.7. Change this query string from dbo.WebSelectCourseSP to WebSelectCourseSP.SelectCourse. The prefix WebSelectCourseSP is a Package and the SelectCourse is a stored procedure.

- C. Change the prefix of all data classes from Sql to Oracle and from sql to ora for all data objects used in this method. Also change the name of the returned instance from SQLResult to OraResult. Change the first member data from SQLLOK to OraOK.

- D. Add two OracleParameter objects paramCourseID and paramCourseInfo. Because some differences exist between the SQL Server and Oracle databases, we need to use different ways to assign parameters to the Parameters collection of the Command object later.

- E. Change the name of the user-defined method from SQLConn to OracleConn. Change the second member data from SQLError to OracleError.

- E. Initialize two `OracleParameter` objects by assigning them with the appropriate values. The point is, for the second parameter `paramCourseInfo`, the data type of this parameter is `Cursor` and the Direction is `Output`. Both values are very important to this parameter and must be assigned exactly as we did here. Otherwise a running exception will be encountered when the project runs.

- G. Add two statements to add two `OracleParameter` objects to the Command object.

- H. Change the names of two passed arguments to the `FillCourseDetail()` method from `SQLResult` to `OracleResult` and from `sqlReader` to `oraReader`.

- I. Change the name of the returned instance from `SQLResult` to `OracleResult` and change the second member data from `SQLError` to `OracleError`.

The modifications to the related user-defined `FillErrorDetail()` method are simple. The only modifications are to change the data type of two passed arguments `rSResult` and `sReader`. Change the data type of the first argument from `SQLBase` to `OracleBase`, and change the data type for the second argument from `SqlDataReader` to `OracleDataReader`.

## 9.12.7 Modify Web Method SQLDeleteSP

As we discussed in Section 7.1.1 in Chapter 7, to delete a record from a relational database, one needs to follow the operation steps listed below:

- 1. Delete records that are related to the parent table using the foreign keys from child tables.
- 2. Delete records that are defined as primary keys from the parent table.

In other words, to delete one record from the parent table, all records that are related to that record as foreign keys and located at different child tables must be deleted first. In our case, in order to delete a record using the `course_id` as the primary key from the Course table (parent table), one must first delete those records using the `course_id` as a foreign key from the StudentCourse table (child table). Fortunately we have only one child table related to our parent table in our sample database. Refer to Section 2.5 and Figure 2.5 in Chapter 2 to get a clear relationship description among different data tables in our sample database.

From this discussion, it can be found that to delete a course record from our sample database two deleting queries should be performed: The first query is used to delete the related records from the child table or the StudentCourse table, and the second query is used to delete the target record from the parent table or the Course table. Of course, we can place these two queries into a stored procedure `WebDeleteCourseSP()`, which we will develop in the following section to perform this deleting action. However, recall that in Section 2.11.3.5 in Chapter 2, we set a one-to-many constraint relationship between the Course and the StudentCourse tables with an `On Delete Cascade` mode (refer to Figure 2.65). This mode means that all records with a `course_id` that is equal to a `course_id` in the Course (parent) table in the StudentCourse (child) table will be deleted if that `course_id` is deleted from the Course (parent) table. With this `On Delete Cascade` mode, we can use a single statement in this stored procedure to only delete a `course_id` from the Course (parent) table, and all related records in the StudentCourse (child) table will also be deleted automatically by the database engine.

```
[WebMethod]
public OracleBase OracleDeleteSP(string CourseID)
{
    string cmdString = "WebDeleteCourseSP";
    OracleConnection oraConnection = new OracleConnection();
    oraConnection = new OracleConnection();
    int intDelete = 0;
    OracleResult OracleOk = true;
    oraConnection = OracleConn();
    if (oraConnection == null)
    {
        OracleResult.OracleError = "Database connection is failed";
        ReportError(OracleResult);
        return null;
    }
    OracleCommand oraCommand = new OracleCommand(cmdString, oraConnection);
    oraCommand.CommandType = CommandType.StoredProcedure;
    oraCommand.Parameters.Add("CourseID", OracleType.VarChar).Value = CourseID;
    intDelete = oraCommand.ExecuteNonQuery();
    if (intDelete == 0)
    {
        OracleResult.OracleError = "Data deleting is failed";
        ReportError(OracleResult);
    }
    oraConnection.Close();
    oraConnection.Dispose();
    return OracleResult;
}
```

Figure 9.146 Modified Web method OracleDeleteSP.

A single input parameter course_id is passed into this stored procedure as the primary key. Now open this Web method and perform the modifications shown in Figure 9.146 to this Web method. All modified parts have been highlighted in bold. Let's take a closer look at this piece of modified code to see how it works.

- A. Change the name of this Web method from SQLDeleteSP to OracleDeleteSP and change the returned data type from SQLBase to OracleBase.

- B. The content of the query string is equal to the name of the stored procedure WebDeleteCourseSP we will develop in the next section. Change the name of the stored procedure from dbo.WebDeleteCourseSP to WebDeleteCourseSP.

- C. Change the prefix from Sql to Oracle for all data classes and from sql to ora for all data objects used in this method. Also change the name of the returned instance from SQLResult to OracleResult. Change the first member data from SQLLOK to OracleOK.

- D. Change the name of the user-defined method from SQLConn to OracleConn. Change the second member data from SQLERROR to OracleError.

- E. Modify the nominal name for the input parameter to the stored procedure by removing the @ symbol before the nominal name CourseID. Also change the data type of this input parameter from SqlDbType.Text to OracleType.VarChar.

- F. Change the name of the returned instance from SQLResult to OracleResult. Also change the second member data from SQLError to OracleError and the prefix from sql to ora for all data objects.
