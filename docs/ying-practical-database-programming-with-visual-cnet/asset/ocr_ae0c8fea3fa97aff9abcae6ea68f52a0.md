```
protected void cmdLogin_Click(object sender, EventArgs e)
{
    string strCmdString = "SELECT user_name, pass_word, faculty_id, student_id FROM Login ";
    cmdString += "WHERE (user_names=:name) AND (pass_word=:word)";
    OracleCommand oraCommand = new OracleCommand();
    OracleDataReader oraReader;
    oraCommand.Connection = oraConnection;
    oraCommand.CommandText = CommandType.Text;
    oraCommand.Parameters.Add(":name", OracleType.Char).Value = txtUserName.Text;
    oraCommand.Parameters.Add(":name", OracleType.Char).Value = txtPass.Text;
    oraReader = oraCommand.ExecuteReader();
    if (oraReader.HasRows == true)
    {
        Response.Redirect("Selection.aspx");
    }
    else
    {
        Response.Write("<script>alert('No matched username/password found!')</script>");
    }
    oraCommand.Dispose();
    oraReader.Close();
}
```

Figure 8.59 Modifications to codes in Login button method.

Go to the File/Save All menu item to save these modifications. Now let's continue our modifications to the next page, the Faculty page.

# 8.7.3 Modify Query String in Faculty Page

The modifications to this page include the following contents:

+   1. Adding an Oracle Data Provider-related namespace to the top of this page
+   2. Modifications to the global connection object stored in the Application state function in the Page_Load() method
+   3. Modifications to the codes in the Select button's Click method
+   4. Modifications to the data type of the passed argument in the user-defined method FillFacultyReader()

Let's first add an Oracle Data Provider-related namespace to the namespace area located at the top of this page:

```
using System.Data.OracleClient;
```

Open the Page_Load() method and change the connection object stored in the Application state from sqlConnection to oraConnection. Your finished modifications to this method should match the one shown in Figure 8.60. The finished parts have been highlighted in bold.

Now open the Select button's Click method and perform the following modifications: