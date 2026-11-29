

protected void cmdExit_Click(object sender, EventArgs e)
{
    if (((SqlConnection)Application["sqlConnection"]).State == ConnectionState.Open)
    {
    ((SqlConnection)Application["sqlConnection"]).Close();
    }
    Response.Write("<script>window.close()</script>");
}

Figure 8.14 Coding for the Exit button's Click method.

Now we have finished the coding for the Selection page. Before we can run the project to test this page, we need to do some modifications to the coding in the LogIn button's Click method in the LogIn page to allow the application to switch from the LogIn page to the Selection page as the LogIn process is successful.

Open the LogIn page and the LogIn button's Click method, and replace the code body located inside the if block:

```
Response.Write("<script>alert('Login is successful!')</script>");
```

with the following code:

```
Response.Redirect("Selection.aspx");
```

In this way, as long as the logon process is successful, the next page, the Selection page, will be opened by executing the Redirect() method of the server Response object. The argument of this method is the URL address of the Selection page. Since the Selection page is located at the same application as the LogIn page, a direct page name is used.

Now let's run the application to test two pages. Make sure that the LogIn page is the starting page for our application. To do that, right-click on the Login.aspx from the Solution Explorer window and select the item Set As Start Page from the pop-up menu. Click the Start Debugging button to run our project. Enter the suitable username and password such as ybai and rebak to the username and password boxes; then click on the LogIn button. The Selection page is displayed if the logon process is successful, as shown in Figure 8.15. Click on the Exit button to close our application. Now let's begin to develop our next page, the Faculty page.

## 8.3.6 Create Third User Interface—Faculty Page

Right-click on our project folder from the Solution Explorer window and select the Add New Item from the pop-up menu. On the opened dialog box, keep the default Template Web Form selected, and then enter Faculty.aspx into the Name box as the name for this new page, and click on the Add button to add this new page into our project. On the opened Web form, add the controls shown in Table 8.4 into this page.

As we mentioned in the last section, before you can drag those controls from the Toolbox window and place them into the page, you must first use the Space or the Enter keys on the keyboard to locate the positions on the page for those controls. You cannot just place a control in a random position on the form as you did in the Windows-based applications since the Web-based applications have special layout requirements.

![](img/11be9e4dde15044cb2e8250d8afd8922_671_0.png)

Figure 8.15 Running status of the second page–Selection page.

Table 8.4 Controls for the Faculty Form

| Type | ID | Text | TabIndex | BackColor | Font |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Label | Label1 | CSE DEPT Faculty Page | 0 | #EDEDE0 | Bold / Large |
| Image | PhotoBox | | 22 | | |
| Label | Label2 | Faculty Name | 1 | | Bold / Small |
| DropDownList | ComboName | | 2 | | |
| Label | Label3 | Faculty ID | 3 | | Bold / Small |
| TextBox | txtID | | 4 | | |
| Label | Label4 | Name | 5 | | Bold / Small |
| TextBox | txtName | | 6 | | |
| Label | Label5 | Title | 7 | | Bold / Small |
| TextBox | txtTitle | | 8 | | |
| Label | Label6 | Office | 9 | | Bold / Small |
| TextBox | txtOffice | | 10 | | Bold / Small |
| Label | Label7 | Phone | 11 | | |
| TextBox | txtPhone | | 12 | | |
| Label | Label8 | College | 13 | | Bold / Small |
| TextBox | txtCollege | | 14 | | |
| Label | Label9 | Email | 15 | | Bold / Small |
| TextBox | txtEmail | | 16 | | |
| Button | cmdSelect | Select | 17 | | Bold / Small |
| Button | cmdInsert | Insert | 18 | | Bold / Small |
| Button | cmdUpdate | Update | 19 | | Bold / Small |
| Button | cmdDelete | Delete | 20 | | Bold / Small |
| Button | cmdBack | Back | 21 | | Bold / Small |

One important point to note is the position of the Image control on the page form. After you drag an Image control from the Toolbox window and place it into the page window, you should set the ImageAlign property to Left. In this way, we can continue to add all other controls such as labels and textboxes to this Web page without any overlapping problem.

Now you can enlarge this Image and place it on the left side of this Web page. Your finished Faculty page should match the one shown in Figure 8.16.

![](img/11be9e4dde15044cb2e8250d8afd8922_672_0.png)

Figure 8.16 Finished Faculty page.

Although we have added five buttons into this Figure page, in this section we only take care of the Select and the Back buttons, that is, two buttons’ Click methods, since we want to discuss how to retrieve the queried data from our database and display them in this Faculty page. Other buttons will be used in the following sections later. Now let's begin to develop the codes for the Faculty page.

## 8.3.7 Develop Codes to Select Desired Faculty Information

First, let's run the project to build the configuration file web.config to configure all controls we just added into the Faculty page. Click on the Start Debugging button to run the project, and enter the suitable username and password to open the Selection page. Select the Faculty Information item from this page to open the Faculty page. Click on the Close button located at the upper-right corner of this page to close the project.

Open the code page of the Faculty form, and, as we did before, let's first add an SQL Data Provider-related namespaces to the top of this page to provide a reference to all data components of the SQL Data Provider:

```
using System.Data.SqlClient;
```

The coding for this page can be divided into three parts: Coding for the Page_Load() method, coding for the Select button's Click method, and coding for other methods. First, let's take care of the coding for the Page_Load() method.

### 8.3.7.1 Develop Codes for Page_Load Method

In the opened code page, open the Page_Load() method and enter the codes shown in Figure 8.17 into this method. Let's take a closer look at this piece of code to see how it works.

```
using System.Data.SqlClient;
public partial class Faculty : System.Web.UI.Page {
private TextBox[] FacultyTextBox = new TextBox[7];
protected void Page_Load(object sender, EventArgs e)
{
    if ((!IsPostBack) && (Session["ConnectionState"].State == ConnectionState.Open))
    {
    ((SqlConnection)Application["sqlConnection"]).Open();
    }
    if (!IsPostBack)
    {
        ComboBox1.Items.Add("Ying Bai");
        ComboBox1.Items.Add("Sushil Bhardwaj");
        ComboBox1.Items.Add("Blake Harrison");
        ComboBox1.Items.Add("Steve Johnson");
        ComboBox1.Items.Add("Jenny King");
        ComboBox1.Items.Add("Alice Brown");
        ComboBox1.Items.Add("Cathy Anger");
        ComboBox1.Items.Add("Jeff Henry");
    }
}
```

Figure 8.17 Coding for the Page_Load method.

- A. An SQL Server Data Provider-related namespace is added into this namespace area since we need to use some SQL Server data components located in that namespace.
- B. A field-level textbox array is created first since we need this array to hold six pieces of faculty information and display them in these six textboxes later.
- C. Before we can perform the data actions against the database, we need to make sure that a valid database connection is set to allow us to transfer data between our project and the database. An Application state, which is used to hold our global connection object variable, is utilized to perform this checking and connecting to our database if it has not been connected.
- D. As the project runs, each time as the user clicks on the Select button to perform a data query, a request is sent to the database server and the Web server (it can be the same server as the database server). Then the Web server will post back a refreshed Faculty page to the client when it received this request (IsPostBack = true). Each time this happens, the Page_Load() method will be activated again, and the duplicated eight faculty members are attached to the end of the combobox control ComboName again. To avoid this duplication, we need to check the IsPostBack property of the page and add eight faculty members into the combobox control only one time when the project starts (IsPostBack = false). Refer to Section 8.3.8.1 for more detailed discussion about the AutoPostBack property.

Next we need to develop the coding for the Select button's Click method to perform the data query actions against the database.

### 8.3.7.2 Develop Codes for Select Button Method

The function of this coding is to make queries to the database to retrieve the faculty information based on the selected faculty member by the user from the combobox control

