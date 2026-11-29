```
private void cmdTabLogin_Click(object sender, EventArgs e)
{
    string cmdString = "SELECT user_name, pass_word, faculty_id, student_id FROM LogIn ";
    cmdString += "WHERE (user_name = :name ) AND (pass_word = :word)";
    OracleDataAdapter LoginDataAdapter = new OracleDataAdapter();
    DataTable dataTable = new DataTable();
    OracleCommand oraCommand = new OracleCommand(cmdString);
    SelectionForm selfForm = new SelectionForm();
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.Text;
    oraCommand.CommandText = cmdString;
    oraCommand.Parameters.Add("@name", OracleType.VarChar).Value = txtUserName.Text;
    oraCommand.Parameters.Add("@word", OracleType.Char, 8).Value = txtPassWord.Text;
    LoginDataAdapter.SelectCommand = oraCommand;
    LoginDataAdapter.Fill(dataTable);
    if (oraDataTable.Rows.Count > 0)
    {
        //MessageBox.Show("Login is successful");
        selfForm.Show();
        this.Hide();
    }
    else
    {
        MessageBox.Show("No matched username/password found!");
        oraCommand.Dispose();
        LoginDataAdapter.Dispose();
    }
}
```

Figure 6.67 Modifications to the login query string in the LogIn form.

Let's take a look at these modifications to see how they work.

+   A. Most parts of this query string work with the Oracle database, and the only modifications are the LIKE symbol used in the WHERE clause. Change these two LIKE symbols to the assignment operator (=) before two parameters name and word, respectively. This is the syntax used in the Oracle database.

+   B. Starting from step B, change the prefix for all Oracle classes used in this method from Sql to Oracle. All modifications have been highlighted in bold.

+   C. Starting from step C, change the prefix for all Oracle objects used in this method from sql to ora. All modifications have been highlighted in bold.

+   D. Modify the first nominal argument @name and @word in the Add() method by removing the @ symbol before these two arguments since this is the query syntax of the Oracle database. Also change the nominal data type for these two arguments from SqlDbType to OracleType.

You can perform the similar modifications to the codes in the ReadLogIn and the Cancel button methods.

Now let's go to the Faculty Form to modify the Faculty table query string.

# 6.8.5 Modify Faculty Query String

First, make sure that the namespace System.Data.OracleClient, which contains all data components related to the Oracle database, has been added into the namespace