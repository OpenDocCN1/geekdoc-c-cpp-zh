
open the Add Reference dialog box. Browse down along the list until you find the item System.Data.OracleClient, click to select it and then click on the OK button to add it into our project.

Now double-click on our code-behind page WebServiceOracleSelect.cs to open it. On the opened page, add one more namespace line to the top of this page:

```
using System.Data.OracleClient;
```

Also change the name of our Web Service class, which is located after the accessing mode public class, and the constructor of this class from WebServiceSQLSelect to WebServiceOracleSelect.

Next we will perform the necessary modifications to three Web methods combined with those five differences listed above.

## 9.8.4 Modify Web Method GetSQLSelect and Related Methods

The following issues are related to this modification:

- 1. The name of this Web method and the name of the returned data type class
- 2. The query string used in this Web method
- 3. The names of the data components used in this Web method
- 4. The user-defined SQLConn() and ReportError() methods
- 5. The name of the dynamic parameter

Let's perform those modifications step by step according to this sequence.

Open the Web method GetSQLSelect() and perform the modifications shown in Figure 9.104 to this method.

- A. Rename this Web method to GetOracleSelect and the name of the returned class to OracleSelectResult.
- B. Change the prefix of all data classes from Sql to Oracle and the prefix of all data objects from sql to ora, respectively.
- C. Modify the query string by replacing the LIKE @ symbol before the dynamic parameter facultyName with the symbol =, which is an assignment operator used in the Oracle database.
- D. Change the returned instance name from SQLResult to OracleResult and the member data from SQLRequestOK to OracleRequestOK.
- E. Change the name of the user-defined method from SQLConn() to OracleConn().
- F. Change the prefix from sql to ora for all data objects.
- G. Modify the nominal name of the dynamic parameter by removing the @ symbol before the nominal name facultyName. Also change its data type from SqlDbType.Text to OracleType.VarChar.
- H. Change the name of the returned instance from SQLResult to OracleResult and Change the prefix from sql to ora for all data objects.

Your modified Web method GetOracleSelect() should match that shown in Figure 9.104. All modified parts have been highlighted in bold.

```
[WebMethod]
public OracleSelectResult GetOracleSelect(string FacultyName)
{
    OracleConnection oraConnection = new OracleConnection();
    OracleSelectResult OracleResult = new OracleSelectResult();
    OracleDataReader oraReader = null;
    OracleDataAdapter oraAdapter = null;
    OracleCommand oraCommand = null;
    string cmdString = "SELECT faculty_id, office, phone, college, title, email FROM Faculty " +
    "WHERE faculty_name = :facultyName";
    OracleResult.OracleRequestOK = true;
    oraConnection = OracleConn();
    if (oraConnection == null)
    {
        OracleResult.OracleResultError = "Database connection is failed";
        ReportError(OracleResult);
        return null;
    }
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.Text;
    oraCommand.CommandText = cmdString;
    oraCommand.Parameters.Add("FacultyName", OracleType.VarChar).Value = FacultyName;
    oraReader = oraCommand.ExecuteReader();
    if (oraReader.Read())
    {
        FillFacultyReader(oraReader, OracleResult);
    }
    else
    {
        OracleResult.OracleResultError = "No matched faculty found";
        ReportError(OracleResult);
    }
    oraConnection.Close();
    oraCommand.Close();
    oraCommand.Dispose();
    return OracleResult;
}
```

Figure 9.104 Modified Web method GetOracleSelect.

Next let's modify three user-defined methods: SQLConn(), FillFacultyReader(), and ReportError(), which are related to the GetOracleSelect() method. Open these methods and perform the modifications shown in Figure 9.105. Let's talk a closer look at these modifications to see how they work:

- A. Change the name of this method from SQLConn() to OracleConn() and the returning class name from SqlConnection to OracleConnection. Also change the connection string from sql_conn to ora_conn.
- B. Change the data type of the returned connection object to OracleConnection.
- C. Change the data type of the first passed argument from SqlSelectResult to OracleSelectResult. Also change the data type of the second passed argument from SqlDataReader to OracleDataReader.
- D. Change the data type of the passed argument from SqlSelectResult to OracleSelectResult.
- E. Change the name of the first member data from SQLRequestOK to OracleRequestOK.
- F. Change the name of the second member data from SQLRequestError to OracleRequestError.

```
protected OracleConnection OracleConn()
{
    string cmdString = ConfigurationManager.ConnectionStrings["ora_conn"].ConnectionString;
    OracleConnection conn = new OracleConnection();
    conn.ConnectionString = cmdString;
    conn.Open();
    if (conn.State == System.Data.ConnectionState.Open)
    {
        MessageBox.Show("Database Open is failed");
    }
    conn = null;
    return conn;
}
protected void FillFacultyReader(ref OracleSelectResult sResult, OracleDataReader sReader)
{
    if (sReader.Read() == true)
    {
        sResult.FacultyID = Convert.ToString(sReader["faculty_id"]);
        sResult.FacultyOffice = Convert.ToString(sReader["office"]);
        sResult.FacultyPhone = Convert.ToString(sReader["phone"]);
        sResult.FacultyCollege = Convert.ToString(sReader["college"]);
        sResult.FacultyTitle = Convert.ToString(sReader["title"]);
        sResult.FacultyEmail = Convert.ToString(sReader["email"]);
    }
}
protected void ReportError(OracleSelectResult ErrSource)
{
    ErrSource.OracleRequestOK = false;
    MessageBox.Show(ErrSource.OracleRequestError);
}
```

Figure 9.105 Modified methods OracleConn, FillFacultyReader, and ReportError.

Your modified methods OracleConn(), FillFacultyReader(), and ReportError() should match that shown in Figure 9.105. All modified parts have been highlighted in bold.

## 9.8.5 Modified Web Method GetSQLSelectSP and Related Methods

A stored procedure WebSelectFacultySP is called when this Web method is executed to perform the faculty data query against our sample database. The modifications to this Web method include the following two parts:

- 1. Modifications to the stored procedure since the prototype of a stored procedure in the SQL Server is different from that of a stored procedure in the Oracle database
- 2. Modifications to the codes in this Web method

Now let's perform the modifications to the stored procedure first.

### 9.8.5.1 Modifications to Stored Procedure WebSelectFacultySP

Basically, the modifications to this stored procedure is to develop a similar procedure in the Oracle database environment. As you know, to develop a stored procedure that returns data in the Oracle database, one must build a Package in the Oracle database since a stored procedure developed in Oracle database won't return any data. Refer to Section 5.20.3.7 in Chapter 5 to get more detailed information on building and developing a Package in the Oracle database.

Many different methods can be used to build a Package in Oracle database. In this section we want to use the Object Browser page in Oracle Database 10g Express Edition (XE) to build this Package.

Open the Oracle Database 10g XE home page by going to Start|All Programs |Oracle Database 10g Express Edition|Go To Database Home Page| Enter the correct username CSE DEPT and password reback to complete the Login process. Then click on the Object Browser and select CreatePackage item to open the Create Package window, which is shown in Figure 9.106.

Each package has two parts: the definition or specification part and the body part. First, let's create the specification part by checking the Specification radio button and click on the Next button to open the Name page, which is shown in figure 9.107.

![](img/11be9e4dde15044cb2e8250d8afd8922_871_0.png)

Figure 9.106. Opened Create Package window.

![](img/11be9e4dde15044cb2e8250d8afd8922_871_1.png)

Figure 9.107. Name page of the Package window.
