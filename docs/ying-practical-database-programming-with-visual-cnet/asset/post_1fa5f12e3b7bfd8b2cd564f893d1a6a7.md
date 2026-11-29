
```
[WebMethod]
public DataSet GetOracleSelectDataSet(string FacultyName)
{
    OracleConnection oraConnection = new OracleConnection();
    OracleSelectResult oraResult = new OracleSelectResult();
    OracleDataAdapter oraAdapter = new OracleDataAdapter();
    DataSet dsFaculty = new DataSet();
    int intResult = 0;
    string strmString = "SELECT faculty_id, office, phone, college, title, email FROM Faculty " +
    "WHERE faculty_name = :facultyName";
    oraResult.OracleConnection = oraConnection;
    oraResult.OracleCommand = oraCommand;
    if (oraConnection == null)
    {
        oraResult.OracleRequestError = "Database connection is failed";
        ReportError(oraResult);
        return null;
    }
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.Text;
    oraCommand.CommandText = strmString;
    oraCommand.Parameters.Add("FacultyName", OracleType.VarChar).Value = FacultyName;
    oraAdapter.SelectCommand = oraCommand;
    intResult = oraAdapter.Fill(dsFaculty, "Faculty");
    if (intResult == 0)
    {
        oraResult.OracleRequestError = "No matched faculty found";
        ReportError(oraResult);
    }
    oraCommand.Close();
    oraCommand.Dispose();
    oraAdapter.Dispose();
    return dsFaculty;
}
```

### Figure 9.114 Modified Web method GetOracleSelectDataSet.

Let's take a closer look at this modified Web method to see how it works.

- A. Rename this Web method GetOracleSelectDataSet.
- B. Change the prefix from Sql to Oracle for all data classes and from sql to ora for all data objects. Also change the returned instance name from SQLResult to OracleResult; change the derived class name from SQLSelectResult to OracleSelectResult.
- C. Modify the query string by replacing the LIKE @ symbol before the dynamic parameter facultyName with the symbol :=, which is an assignment operator used in the Oracle database.
- D. Change the name of the returned instance from SQLResult to OracleResult, and change the member data from SQLRequestOK to OracleRequestOK.
- E. Change the name of the method for SQLConn to OracleConn.
- F. Change the prefix from sql to ora for all data objects.
- G. Modify the nominal name of the dynamic parameter by removing the @ symbol before the nominal name facultyName. Also change its data type from SqlDbType.Text to OracleType.VarChar.
- H. Change the name of the returned instance from SQLResult to OracleResult and change the prefix from sql to ora for all data objects.

At this point, we have finished all modifications to our new Web Service project. It is the time for us to run our project to test the data query functions. Click on the Start Debugging button to run our Web Service project. Click on Yes to the message box to allow the project to run in the Debug mode. The running status of the Web Service project is shown in Figure 9.115.

First, let's test the functionality of the Web method GetOracleSelect() to pick up the detailed information for the selected faculty member. Click on this method to open the parameter-input page shown in Figure 9.116, and enter the selected faculty name Ying Bai into the Value box. Then click on the Invoke button to execute this method.

The running result of this Web method is shown in Figure 9.117. The detailed information for the selected faculty is displayed in the XML tag format in this built-in Web interface page, as shown in Figure 9.117.

Now let's test the next Web method GetOracleSelectSP(). To do that, close the current running result page by clicking on the Close button located at the upper-right corner of this page, and click on the Back button to return to the initial page. Then click on the Web method GetOracleSelectSP to open its parameter-input page. Enter selected faculty name such as Satish Bhalla into the Value box and click on the Invoke button to execute this Web method.

This Web method will call an Oracle Package WebSelectFaculty that contains a stored procedure SelectFaculty() we developed in the previous section to access our sample Oracle database to retrieve back the detailed information for the selected faculty. The running result is shown in Figure 9.118. The detailed information for the selected faculty Satish Bhalla is displayed in this built-in Web interface with XML tags.

![](img/11be9e4dde15044cb2e8250d8afd8922_878_0.png)

### Figure 9.115 Running status of the Web service project.

![](img/11be9e4dde15044cb2e8250d8afd8922_879_0.png)

### Figure 9.116 Parameter-input page.

```
<?xml version="1.0" encoding="utf-8" ?>
<College xmlns="http://tempuri.org/WebServiceOracleSelect.xsd">
  <Faculty>
    <FacultyID>B798B00</FacultyID>
    <FacultyName>Ying Bai</FacultyName>
    <FacultyPhone>750-778-1148</FacultyPhone>
    <FacultyEmail>ybai@college.edu</FacultyEmail>
  </Faculty>
  <Faculty>
    <FacultyID>MTC-211</FacultyID>
    <FacultyName>Associate Professor</FacultyName>
    <FacultyPhone>750-778-1148</FacultyPhone>
    <FacultyEmail>jsmith@college.edu</FacultyEmail>
  </Faculty>
</College>
<WebServiceOracleSelectResult>
```

### Figure 9.117 Running result of the Web method GetOracleSelect.

Finally let's test the Web method GetOracleSelectDataSet(). Close the current running result page and click on the Back button to return to the initial page. Click on the Web method GetOracleSelectDataSet to open its parameter-input built-in Web interface. Enter the selected faculty name Ying Bai and click on the Invoke button to run this method. The running result of this Web method is shown in Figure 9.119.

![](img/11be9e4dde15044cb2e8250d8afd8922_880_0.png)

![](img/11be9e4dde15044cb2e8250d8afd8922_880_1.png)

As shown in Figure 9.119, the detailed information contained in a DataSet for the selected faculty Ying Bai is retrieved and displayed in the XML tag format in this built-in Web interface. Our Web service project is very successful. Click on the Close button for both built-in Web interfaces to terminate our Web Service project. A complete Web Service project WebServiceOracleSelect can be found at the folder DBProjects\Chapter 9 at the accompanying ftp site (see Chapter 1).

## 9.9 BUILD WEB SERVICE CLIENTS TO USE THE WEB SERVICE WEBSERVICEORACLESELECT

To use this Web Service project, one can develop either a Windows-based or a Web-based Web Service client project. In fact, there is no significant difference between building a client project to use a Web Service to access an SQL Server database or to access an Oracle database. For example, you can use any client projects, such as either WinClientSQLSelect or WebClientSQLSelect, which we developed in the previous sections, to consume this Web Service project WebServiceOracleSelect with small modifications. The main modification is to replace the Web reference with a new Web reference class, which is our new developed Web Service WebServiceOracleSelect. Follow the modification steps below to complete these changes.

- 1. Remove the old web reference from the Windows-based or Web-based client project. You need to first delete the Web reference object and then you can delete the Web_Reference folder from the current project.
- 2. Add a new Web reference using the Add Web Reference dialog box, run the desired Web Service project, copy the URL from that running Web Service project, and paste it to the URL box in the Add Web Reference dialog box in the client project.
- 3. Change the Web reference name for all data components used in the client project.
- 4. Change the names of the base class and derived class located in the Web reference.
- 5. Change the names of all Web methods located in the Web reference.

Two completed client projects, WinClientOracleSelect, which is Windows based, and WebClientOracleSelect, which is Web based, can be found at the folder DBProjects\Chapter 9 located at the accompanying ftp site (see Chapter 1). Next let's develop a Web Service project to perform the data insertion to the Oracle database.

## 9.10 BUILD ASP.NET WEB SERVICE PROJECT TO INSERT DATA INTO ORACLE DATABASE

Basically, the procedure to build an ASP.NET Web Service to insert data into the SQL Server database is very similar to the procedure to build an ASP.NET Web Service to insert data into the Oracle database. The main differences are listed below:

- 1. The connection string defined in the Web configuration file web.config
- 2. The namespace directories listed at the top of each Web Service page
- 3. The stored procedures used by each Web Service page
- 4. The protocol of the data query string used by each Web Service page
- 5. The nominal names of dynamic parameters for the Parameters collection object

These five distinct points exists between the procedures to build a Web Service to insert data into two kinds of databases.

Based on the discussion and analysis we made in Section 9.8 as well as the similarity between the SQL Server and the Oracle databases, we can develop our Web Service projects to insert data into the Oracle database by modifying some existing Web Service
