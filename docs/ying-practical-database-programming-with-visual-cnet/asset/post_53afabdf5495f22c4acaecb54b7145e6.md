
![](img/11be9e4dde15044cb2e8250d8afd8922_872_0.png)

Figure 9.108 Opened Specification page.

Enter the package name WebSelectFaculty into the name box and click on the Next button to go to the specification page, which is shown in Figure 9.108.

A default package specification prototype, which includes a procedure and a function, is provided on this page, and you need to use your real specifications to replace those default items. Since we don't need any function for our application, remove the default function prototype, and change the default procedure name from `test` to our procedure name `SelectFaculty`. Your finished codes for the specification page should match that shown in Figure 9.109.

The coding language we used in this section is called Procedural Language Extension, for SQL or PL-SQL, which is a popular language and widely used in the Oracle database programming.

In line 2, we defined the returned data type as a CURSOR_TYPE by using:

```
TYPE CURSOR_TYPE IS REF CURSOR;
```

since we must use a cursor to return a group of data and the IS operator is equivalent to an equal operator.

The prototype of the procedure SelectFaculty() is declared in line 3. Two arguments are used for this procedure: input parameter FacultyName, which is indicated as an input by using the keyword `in` followed by the data type of `VARCHAR2`. The output parameter is a cursor named FacultyInfo followed by a keyword `out`. Each PL-SQL statement must end with a semicolon, and this rule also applies to the `end` statement.

You can click on the Compile button to compile this specification block if you like. Next we need to create the body block of this package. Click on the Finish button to complete this step. Click on the Body tab to open the Body page, which is shown in Figure 9.110.

![](img/11be9e4dde15044cb2e8250d8afd8922_873_0.png)

Figure 9.109 Codes for the Specification page.

![](img/11be9e4dde15044cb2e8250d8afd8922_873_1.png)

Figure 9.110 Opened Body page of the package.

Click on the Edit button to begin to create our body part. Enter the PL-SQL codes shown in Figure 9.111 into this body.

The procedure prototype is redeclared in line 2. Starting from the begin, our real SQL statements are included in lines 6 and 7. The OPEN FacultyInfo FOR command is used to assign the returned faculty data columns from the following query to the cursor variable FacultyInfo. Recall that we used a SET command to perform this assignment in the SQL Server stored procedure in Section 5.19.2.7.4 in Chapter 5. There are two end commands applied at the end of this Package. The first one is used to end the stored procedure and the second one is for the Package.

Fine. Now let's compile our package by clicking on the Compile button. A successful compiling information.

```
create or replace package body WebSelectFaculty AS
procedure SelectFaculty (FacultyName in VARCHAR2,
FacultyInfo out CURSOR_TYPE) AS
begin
OPEN FacultyInfo FOR
SELECT faculty_id, office, phone, college, title, email FROM Faculty
WHERE faculty_name = FacultyName;
end where;
end;
```

Figure 9.111 Codes for the Body part of the package.

![](img/11be9e4dde15044cb2e8250d8afd8922_874_0.png)

Figure 9.112 Compiled codes for the body part of the package.

PL/SQL code successfully compiled (10:56:11) is displayed if this package is bug free, which is shown in Figure 9.112.
The development of our Oracle package is completed and now let's go to the Visual Studio.NET to call this package to perform our faculty data query via our Web Service project.

## 9.8.5.2 Modifications to Codes in Web Method GetSQLSelectSP

The following issues are related to this modification:

- 1. The name of this Web method and the name of the returned data type class
- 2. The content of the query string used in this Web method
- 3. The names of the data components used in this Web method
- 4. The name of the dynamic parameter
- 5. The names of the data classes and components used in this Web method

Open this Web method and perform those modifications step by step according to this sequence.

- A. Rename this Web method to GetOracleSelectSP and change the name of the returned class to OracleSelectResult.
- B. Change the prefix from Sql to Oracle for all data classes and from sql to ora for all data objects. Change the returned instance name from SQLResult to OracleResult; change the derived class name from SQLSelectResult to OracleSelectResult.
- C. Two Oracle Parameter objects are created here, and they are used to hold the properties of the dynamic parameters FacultyName and FacultyInfo for the stored procedure. Because the second parameter is an output parameter with a data type of Cursor, some special processing steps on this parameter are needed.
- D. Modify the query string by replacing the content of this string with the name of the Package we developed in the Oracle database in the last section. The point is that both the Package's name (WebSelectFaculty) and the stored procedure's name (SelectFaculty) must be used together with the dot operator to tell the Web service that an Oracle stored procedure embedded in an Oracle Package will be called to perform this faculty data query as the project runs.
- E. Change the name of the returned instance from SQLResult to OracleResult and member data from SQLRequestOK to OracleRequestOK.
- E. Change the name of the method from SQLConn to OracleConn.
- G. Two Oracle Parameter objects are initialized with the appropriate properties and values. In fact, for the first parameter FacultyName, we can initialize and assign properties to it with one command line by using the Add() method as we did before. However, the second parameter, as we mentioned in step C, is an output parameter with a data type of Cursor. This makes our initialization a little complicated. Two points must be noted for this initialization: First, the data type of this parameter must be assigned to OracleType.Cursor, which is identical to the data type we defined in our stored procedure SelectFaculty(). Second, the direction of this parameter must be assigned to the Output, which is a value of the ParameterDirection property.
- H. This direction assignment is very important; otherwise, the stored procedure cannot be executed correctly if this property were not set up correctly.
- I. Change the prefix from sql to ora for all data objects.
- J. The Add() method is executed to add two initialized Parameter objects to the Command object and make the latter ready to be called.
- K. Change the name of the returned instance from SQLResult to OracleResult and change the prefix from sql to ora for all data objects.

Your modified Web method GetOracleSelectSP() should match that shown in Figure 9.113. All modified parts have been highlighted in bold.

## 9.8.6 Modify Web Method GetSQLSelectDataSet

The function of this Web method is to use a DataSet to store the queried faculty information and return that DataSet to the calling procedure. The following issues are related to this modification:

```
[WebMethod]
public OracleSelectResult GetOracleSelectSP(string FacultyName)
{
    OracleConnection oraConnection = new OracleConnection();
    OracleSelectResult oraResult = new OracleSelectResult();
    OracleDataReader oraReader;
    OracleParameter paramFacultyName = new OracleParameter();
    OracleParameter paramFacultyInfo = new OracleParameter();
    string cmdString = "WebServiceFaculty.SelectFaculty";
    oraConnection = OracleConnection.GetOraConnection();
    if (oraConnection == null)
    {
        OracleResult.OraRequestError = "Database connection is failed";
        ReportError(OraRequest.Result);
        return null;
    }
    paramFacultyName.ParameterName = "FacultyName";
    paramFacultyName.OracleType = OracleType.VarChar;
    paramFacultyName.Value = FacultyName;
    paramFacultyInfo.ParameterName = "FacultyInfo";
    paramFacultyInfo.OracleType = OracleType.Cursor;
    paramFacultyInfo.Direction = ParameterDirection.Output; //this is very important
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.StoredProcedure;
    oraCommand.CommandText = cmdString;
    oraCommand.Parameters.Add(paramFacultyName);
    oraCommand.Parameters.Add(paramFacultyInfo);
    oraReader = oraCommand.ExecuteReader();
    if (oraReader.HasRows == true)
        FillFaculty(ref oraResult, oraReader);
    else
    {
        OracleResult.OraRequestError = "No matched faculty found";
        ReportError(OraRequest.Result);
    }
    oraConnection.Close();
    oraCommand.Dispose();
    oraConnection.Dispose();
    return OracleResult;
}
```

Figure 9.113 Modified Web method GetOracleSelectSP.

- 1. The name of this Web method
- 2. The content of the query string used in this Web method
- 3. The names of the data components used in this Web method
- 4. The name of the user-defined SQLComm() method
- 5. The name of the dynamic parameter
- 6. The names of the data classes and components used in this Web method

Open this Web method and perform those modifications step by step according to this sequence. Your modified Web method GetOracleSelectDataSet() should match one shown in Figure 9.114. All modified parts have been highlighted in bold.
