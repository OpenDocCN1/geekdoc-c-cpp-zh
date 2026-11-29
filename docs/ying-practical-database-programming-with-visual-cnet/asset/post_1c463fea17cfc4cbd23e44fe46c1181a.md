
projects in the following sections. In this section, we concentrate on the modifications to the Web Service project WebServiceSQLInsert and make it our new Web Service project WebServiceOracleInsert.

## 9.10.1 Build Web Service Project WebServiceOracleInsert

In this section, we try to modify an existing Web Service project WebServiceSQLInsert to make it our new Web Service project WebServiceOracleInsert and enable it to insert data into the Oracle database.

Open Windows Explorer and create a new folder Chapter 9 under the root directory if you have not done that, and then open Internet Explorer and browse to our desired source Web Service project WebServiceSQLInsert at the folder DBProjects\Chapter 9 at the accompanying ftp site (see Chapter 1). Copy and paste it into our new folder Chapter 9. Rename it WebServiceOracleInsert and perform the following modifications to this project in the Windows Explorer window:

- 1. Change the main Web Service page from WebServiceSQLInsert.asmx to WebServiceOracleInsert.asmx.
- 2. Open the App_Code folder and change the name of our base class file from SQLInsertBase.cs to OracleInsertBase.cs.
- 3. Open the App_Code folder and change the name of our code-behind page from WebServiceSQLInsert.cs to WebServiceOracleInsert.cs.

Now open the Visual Studio.NET 2008 and our new Web Service project WebServiceOracleInsert to perform the associated modifications to the contents of the files we renamed above. First, let's perform the modifications to our main Web Service page WebServiceOracleInsert.asmx. Open this page by double-clicking on it from the Solution Explorer window and perform the following modifications:

- Change CodeBehind=".../App_Code/WebServiceSQLInsert.cs" to CodeBehind=".../App_Code/WebServiceOracleInsert.cs".
- Change Class="WebServiceSQLInsert" to Class="WebServiceOracleInsert".

Second, open the base class file OracleInsertBase.cs and perform the following modifications:

- Change the class name and the constructor's name from SQLInsertBase to OracleInsertBase.
- Change the name of the first member data from SQLInsertOK to OracleInsertOK.
- Change the name of the second member data from SQLInsertError to OracleInsertError.

Go to the File|Save All menu item to save these modifications.

## 9.10.2 Modify Connection String

Double-click on our Web configuration file web.config from the Solution Explorer window to open it. Change the content of the connection string that is under the tag <connectionStrings> to:

```
<add name="ora_conn" connectionString="Server=XE;User ID=CSE_DEPT;Password=rebak;"/>
```

The Oracle database server XE is used for the server name, the user ID is our sample database CSE_DEPT, and the password is determined by the user when adding a new account to create a new user database.

## 9.10.3 Modify Namespace Directories

First, we need to add an Oracle Data Provider Reference to our Web Service project. To do that, right-click on our new project icon WebServiceOracleInsert from the Solution Explorer window, and then select the item Add Reference from the pop-up menu to open the Add Reference dialog box. Browse down along the list until you find the item System.Data.OracleClient, click to select it, and then click on the OK button to add it into our project.

Now double-click on our code-behind page WebServiceOracleInsert.cs to open it. On the opened page, add the following namespace line to the namespace area on this page:

```
using System.Data.OracleClient;
```

Change the name of our Web Service class, which is located after the accessing mode public class, and the constructor from WebServiceSQLInsert to WebServiceOracleInsert. Next we will perform some necessary modifications to four Web methods developed in this Web Service project combined with those five differences listed above.

## 9.10.4 Modify Web Method SetSQLInsertSP and Related Methods

The following issues are related to this modification:

- 1. The name of this Web method and the name of the returned data type class
- 2. The content of the query string used in this Web method
- 3. The names of the data components used in this Web method
- 4. The user-defined SQLConn() and ReportError() methods
- 5. The names of the dynamic parameters

Let's perform those modifications step by step according to this sequence. Your modified Web method SetOracleInsertSP is shown in Figure 9.120. All modified parts have been highlighted in bold.

Let's take a closer look at this piece of codes to see how it works.

- A. Rename our Web Service class and the constructor to WebServiceOracleInsert.
- B. Rename this Web method to SetOracleInsertSP and change the name of returned class to OracleInsertBase.
- C. Modify the content of the query string by changing the name of the stored procedure from dbo.InsertFacultyCourse to InsertFacultyCourse. The former is an SQL Server stored procedure and the latter is an Oracle stored procedure.

```csharp
public class WebServiceOracleInsert : System.Web.Services.WebService
{
    public WebServiceOracleInsert()
    {
        //Uncomment the following line if using designed components
        //InitializeComponent();
    }

    [WebMethod]
    public OracleInsertBase SetOracleInsertSP(string FacultyName, string CourseID, string Course,
        string Schedule, string Classroom, int Credit, int Enroll)
    {
        string cmdStr = "Insert_FacultyCourse";
        OracleConnection oraConnection = new OracleConnection();
        OracleInsertBase SetOracleResult = new OracleInsertBase();
        OracleCommand oraCommand = new OracleCommand();
        int intRet = 0;

        try
        {
            oraConnection = OraConn();
            oraConnection.Open();
            if (oraConnection == null)
            {
                SetOracleResult.OracleInsertError = "Database connection is failed";
                ReportError(SetOracleResult);
                return null;
            }

            oraCommand.Connection = oraConnection;
            oraCommand.CommandType = CommandType.StoredProcedure;
            oraCommand.CommandText = cmdStr;
            oraCommand.Parameters.Add("FacultyName", OracleType.VarChar).Value = FacultyName;
            oraCommand.Parameters.Add("CourseID", OracleType.VarChar).Value = CourseID;
            oraCommand.Parameters.Add("Course", OracleType.VarChar).Value = Course;
            oraCommand.Parameters.Add("Schedule", OracleType.VarChar).Value = Schedule;
            oraCommand.Parameters.Add("Classroom", OracleType.VarChar).Value = Classroom;
            oraCommand.Parameters.Add("Credit", OracleType.Int32).Value = Credit;
            oraCommand.Parameters.Add("Enroll", OracleType.Int32).Value = Enroll;
            intRet = oraCommand.ExecuteNonQuery();
            oraCommand.Dispose();
            if (intRet == 0)
            {
                SetOracleResult.OracleInsertError = "Data insertion is failed";
                ReportError(SetOracleResult);
            }
            return SetOracleResult;
        }
    }
}
```

Figure 9.120 Modified Web method SetOracleInsertSP.

- D. Change the prefix from Sql to Oracle for all data classes and from sql to ora for all data objects. Also change the returned instance name from SetSQLResult to SetOracleResult.
- E. Change the name of the returned instance from SetSQLResult to SetOracleResult and member data from SQLInsertOK to OracleInsertOK.
- F. Change the name of the method from SQLConn() to OraConn().
- G. Change the prefix from sql to ora for all data objects.
- H. Modify nominal names for all seven input parameters to the stored procedure by removing the @ symbol before each nominal name. Also change the data type of the top five input

```
WebServiceOracleInsert   v   OracleConn()   v
A protected OracleConnection OracleConn()
{
    string strCmdString = ConfigurationManager.ConnectionStrings["ora_conn"].ConnectionString;
    OracleConnection conn = new OracleConnection();
    conn.ConnectionString = cmdString;
    try
    {
    if (conn.State == System.Data.ConnectionState.Open)
    {
    MessageBox.Show("Database Open is failed");
    conn = null;
    }
    return conn;
    }
C protected void ReportError()
{
D    ErrSource.OracleInsertOK = false;
E    MessageBox.Show(ErrSource.OracleInsertError);
}
```

Figure 9.121 Modified methods OracleConn and ReportError.

parameters from SqlDbType.Text to OracleType.VarChar. Change the data type for the last two input parameters from SqlDbType.Int to OracleType.Int32.

- I. Change the name of the returned instance from SetSqlResult to SetOracleResult and change the prefix from sql to ora for all data objects.

Now let's perform modifications to two related methods SQLConn() and ReportError(). Perform the following modifications to the SQLConn() method:

- A. Change the name of this method from SQLConn to OracleConn, and change the return class name from SqlConnection to OracleConnection. Also change the connection string from sql_conn to ora_conn.

- B. Change the data type of the returned connection object to OracleConnection.

Perform the following modifications to the ReportError() method:

- C. Change the data type of the passed argument from SqlInsertBase to OracleInsertBase.

- D. Change the name of the first member data from SqlInsertOK to OracleInsertOK.

- E. Change the name of the second member data from SqlInsertError to OracleInsertError.

Your modified methods OracleConn() and ReportError() should match that shown in Figure 9.121. All modified parts have been highlighted in bold.

For the stored procedure InsertFacultyCourse, we do not need to perform any modification to this one since we successfully developed this Oracle stored procedure in Section 6.10.2.1 in Chapter 6. Therefore we can directly use this procedure without any problem. Refer to Section 6.10.2.1 in Chapter 6 to get more detailed information and discussion about the development issues for this stored procedure.

## 9.10.5 Modify Web Method GetSQLInsert and Related Methods

The function of this Web method is to retrieve all course_id, which includes the original and the new inserted course_id, from the Course table based on the input faculty
