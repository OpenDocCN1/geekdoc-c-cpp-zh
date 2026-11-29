
![](img/11be9e4dde15044cb2e8250d8afd8922_791_0.png)

Figure 9.34 Adding a Web reference.

The only modification to the Web form of the Faculty.aspx is to add one more DropDownList control and the associated label at the top of the faculty image box control. Name this DropDownList as ComboMethod and the label as Method. This DropDownList control is used to store three Web methods developed in our Web Service. Allow users to select one of them to perform the associated data query as the project runs. Also reduce the size of the faculty image box to allow us to add this new DropDownList control. Your modified Faculty.aspx Web form window should match the one shown in Figure 9.35. Go to the File|Save All menu item to save these modifications.

## 9.3.11.3 Modify Codes for Related Methods

The first modification is to change the codes in the Page_Load() method and some global variables.

### 9.3.11.3.1 Modify Codes in Page_Load Method

Perform the following changes to complete the modification:

- 1. Remove the namespace directive using System.Data.SqlClient; from the top of this page since we do not need it in this application.
- 2. Remove the field-level variable FacultyTextBox that is a textbox array.
- 3. Remove the <form block and the associated global connection object that is stored in the Application state function Application["sqlConnection"].
- 4. Add codes to display three Web methods in the combobox control ComboMethod by using the system method Add().

![](img/11be9e4dde15044cb2e8250d8afd8922_792_0.png)

Figure 9.35 Modified Faculty Web page.

```
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        ComboName.Items.Add("Ying Bai");
        ComboName.Items.Add("Satish Bhalla");
        ComboName.Items.Add("Black Anderson");
        ComboName.Items.Add("David Cameron");
        ComboName.Items.Add("Jenny King");
        ComboName.Items.Add("Alice Brown");
        ComboName.Items.Add("Debby Angles");
        ComboName.Items.Add("Judy Wood");
        ComboMethod.Items.Add("Object Method");
        ComboMethod.Items.Add("Stored Procedure Method");
        ComboMethod.Items.Add("DataSet Method");
    }
}
```

Figure 9.36 Modified Page_Load method.

Your finished coding modification to the Page_Load() method should match the one shown in Figure 9.36. The new adding codes have been highlighted in bold. The next modification is to change the codes inside the Select button's Click method to access our Web Service to perform the data query actions against our sample database via the Web server.

### 9.3.11.3.2 Modify Codes in Select Button Click Method

Replace all codes in this method with the following modified codes in the following sequence:

- A. Create three new instances:
  - 1. wsSQLSelect for the proxy class of our Web Service
  - 2. wsSQLResult for the child class of our Web Service
  - 3. wsDataSet for our DataSet class

- B. Call a local string variable errMsg and used it to store the possible error message.

- C. Call the user-defined method ShowFaculty() to display the selected faculty photo.

- D. If the user selected the Web Object method, a try ... catch block is used to call the first Web method GetSQLSelect() that we developed in our Web Service project with the selected faculty name as the input parameter. The returned object that contains our queried faculty information is assigned to our local mapping object wsSQLResult if this calling is successful. Otherwise an error message is displayed using the Write() method of the Response object of the server.

- E. The user-defined method ProcessObject() is executed to assign the retrieved faculty information to the associated textbox in our Web page to display them.

- F. If the user selected the Stored Procedure Method, the associated Web method GetSQLSelectSP(), which is developed in our Web Service, is called via the instance of the Web Reference class to perform the data query. The catch statement is used to collect any possible exceptions if any error occurred for this calling, and the error message is displayed using the Write() method of the Response object of the server. Similarly the user-defined method ProcessObject() is executed to pick up all pieces of returned information from the returned object and displays them on this form page.

- G. If users selected the DataSet Method, the Web method GetSQLSelectDataSet() is called through the instance of the Web reference class, and the method returns a DataSet that contains our desired faculty information. The catch statement is used to collect any possible exceptions if any error occurred for this calling, and the error message is displayed using the Write() method of the Response object of the server.

- H. The method FillFacultyDataSet() is called to pick up all pieces of retrieved information from the returned DataSet and display them on this form page.

All of these modification steps are shown in Figure 9.37.

### 9.3.11.3.3 Add Three User-Defined Methods

We need to add three user-defined methods—ProcessObject(), FillFacultyObject(), and FillFacultyDataSet()—into this project. The codes for these three methods are basically identical with those we developed in the last Windows-based Web Service client project WinClientSQLSelect, and one can copy and paste them into our new project with little modification.

Open our Windows-based Web Service client project WinClientSQLSelect, copy these three methods from that project, and paste them into the code page of our current Faculty page. The only modification we need to make is the MessageBox() method used in the ProcessObject() method. In the website project, we need to use the Write() method provided by the Response object of the server class to replace the Windows-based method MessageBox() to display an error message. Create a local string variable in this method to hold the possible error message. Your modified codes for this method should match one that is shown in Figure 9.38. The modified parts have been highlighted in bold.

```
protected void cmdSelect_Click(object sender, EventArgs e)
{
    WS_SQLSelect.WebServiceSQLSelect wsSQLSelect = new WS_SQLSelect.WebServiceSQLSelect();
    WS_SQLSelect.SQLResultResult wsSQLResult = new WS_SQLSelect.SQLResultResult();
    DataSet wsDataSet = new DataSet();
    string errMsg;
    string ComboName;
    if (ComboMethod.Text == "Object Method")
    {
        try {wsSQLResult = wsSQLSelect.GetSQLSelect(ComboName.Text);}
        catch (Exception err)
        {
            errMsg = "Web service is wrong: " + err.Message;
            Response.Write("<script>alert('" + errMsg + "')</script>");
        }
        ProcessObject(wsSQLResult);
    }
    else if (ComboMethod.Text == "Stored Procedure Method")
    {
        try { wsSQLResult = wsSQLSelect.GetSQLSelectSP(ComboName.Text); }
        catch (Exception err)
        {
            errMsg = "Web service is wrong: " + err.Message;
            Response.Write("<script>alert('" + errMsg + "')</script>");
        }
        ProcessObject(wsSQLResult);
    }
    else
    {
        try { wsDataSet = wsSQLSelect.GetSQLSelectDataSet(ComboName.Text); }
        catch (Exception err)
        {
            errMsg = "Web service is wrong: " + err.Message;
            Response.Write("<script>alert('" + errMsg + "')</script>");
        }
        FillFacultyDataSet(wsDataSet);
    }
}
```

Figure 9.37 Modified codes for the Select button's Click method.

```
private void ProcessObject(ref WS_SQLSelect.SQLResultResult wsResult)
{
    string errMsg;
    errMsg = "Faculty information cannot be retrieved. " + wsResult.SQLRequestError;
    if (wsResult.SQLRequestOK == true)
        FillFacultyObject(ref wsResult);
    else
        Response.Write("<script>alert('" + errMsg + "')</script>");
}
```

Figure 9.38 Modified codes for the ProcessObject method.

![](img/11be9e4dde15044cb2e8250d8afd8922_795_0.png)

Figure 9.39 Modified coding for the Back button's Click method.

There is no other modification needed for the other two user-defined methods FillFacultyObject() and FillFacultyDataSet().

### 9.3.11.3.4 Modify Coding for Back Button Click Method

The modification to the Back button's Click method is to use the Web-based Close() method to replace the Response.Redirect() method to terminate our Web client page project. Your modified Back button's Click method should match the one shown in Figure 9.39. The modified parts have been highlighted in bold. Next let's perform the last modification to the coding part on this project.

### 9.3.11.3.5 Remove Unused User-Defined Methods

Two user-defined methods—FillFacultyReader() and MapFacultyTable()—will not be used in this current application. Therefore we can remove the two methods from this project. Highlight the codes of these two methods and remove them by going to the menu item Edit|Delete.

Now it is time for us to run our Web-based Web Service client project to test the functionality of our data query and our Web Service. However, before we can run our project, we need to make sure that the following two things have been done:

- 1. Make sure that the starting page is our Faculty.aspx page as the project runs. To confirm that, right-click on our Faculty.aspx page from the Solution Explorer window and select the item Set As Start Page from the pop-up menu.
- 2. Make sure that our Web Service WebServiceSQLSelect has been run at least once and that Web Service status is opening, which can be identified by a small white icon located in the task bar at the bottom of the screen.

Now click on the Start Debugging button to run our project. The Faculty page is displayed and it is shown in Figure 9.40.

Keep the default Web method in the combobox control ComboMethod and select the faculty member Steve Johnson from the combobox control ComboName. Then click on the Select button to call the associated Web method developed in our Web Service to retrieve the selected faculty information from our sample database via the Web server. The query result is shown in Figure 9.40.

You can try to select different Web methods with different faculty members to test this project. Our Web-based Web Service client project is very successful.

A complete Web-based Web Service client project WebClientSQLSelect can be found at the folder DBProjects/Chapter 9 at the accompanying ftp site (see Chapter 1).
