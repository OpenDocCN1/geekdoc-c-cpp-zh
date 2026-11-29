```
using System.Data.SqlClient;
public partial class Faculty : System.Web.UI.Page
private TextBox[] FacultyTextBox = new TextBox[7];
protected void Page_Load(object sender, EventArgs e)
{
    if ((!IsPostBack) && (Session["ConnectionState"].State == ConnectionState.Open)
    ((SqlConnection)Application["sqlConnection"]).Open();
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

+   A. An SQL Server Data Provider-related namespace is added into this namespace area since we need to use some SQL Server data components located in that namespace.
+   B. A field-level textbox array is created first since we need this array to hold six pieces of faculty information and display them in these six textboxes later.
+   C. Before we can perform the data actions against the database, we need to make sure that a valid database connection is set to allow us to transfer data between our project and the database. An Application state, which is used to hold our global connection object variable, is utilized to perform this checking and connecting to our database if it has not been connected.
+   D. As the project runs, each time as the user clicks on the Select button to perform a data query, a request is sent to the database server and the Web server (it can be the same server as the database server). Then the Web server will post back a refreshed Faculty page to the client when it received this request (IsPostBack = true). Each time this happens, the Page_Load() method will be activated again, and the duplicated eight faculty members are attached to the end of the combobox control ComboName again. To avoid this duplication, we need to check the IsPostBack property of the page and add eight faculty members into the combobox control only one time when the project starts (IsPostBack = false). Refer to Section 8.3.8.1 for more detailed discussion about the AutoPostBack property.

Next we need to develop the coding for the Select button's Click method to perform the data query actions against the database.

# 8.3.7.2 Develop Codes for Select Button Method

The function of this coding is to make queries to the database to retrieve the faculty information based on the selected faculty member by the user from the combobox control