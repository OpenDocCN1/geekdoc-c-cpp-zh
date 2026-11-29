```
private void cmdDelete_Click(object sender, EventArgs e)
{
    string cmdString = "DELETE FROM Faculty WHERE (faculty_name LIKE @Param1)";
    MessageBoxButtons vButton = MessageBoxButtons.YesNo;
    LogInForm logForm = new LogInForm();
    logForm = logForm.getLogInForm();
    SqlCommand sqlCommand = new SqlCommand();
    DialogResult Answer;
    int intDelete = 0;
    Answer = MessageBox.Show("Do you want to delete this record?", "Delete", vButton);
    if (Answer == System.Windows.Forms.DialogResult.Yes)
    {
        sqlCommand.Connection = logForm.SqlConnection;
        sqlCommand.CommandType = CommandType.Text;
        sqlCommand.CommandText = cmdString;
        sqlCommand.Parameters.Add("@Param1", SqlDbType.Char).Value = ComboName.Text;
        intDelete = sqlCommand.ExecuteNonQuery();
        sqlCommand.Dispose();
    }
    if (intDelete == 0)
        MessageBox.Show("The data deleting is failed.");
    for (int i = 0; intDelete < 7; intDelete += i)
        ; // clean up the Faculty textbox array
    FacultyTextBox[intDelete].Text = String.Empty;
}
```

# Figure 7.16 Coding for the data deleting query.

in the Faculty table. A solution to this potential problem is that we can use the faculty_id as the criterion for the data deleting query in the future.

+   B. A MessageBox button's object is created, and this object is used to display both buttons in the MessageBox. Yes and No, when the project runs.

+   C. All data components and local variables used in this method are declared here, too. The data type of the variable Answer is DialogResult. However, one can use an integer variable to replace it. The LogInForm object and the getLogInForm() method are used to access the Connection object we built in the LogIn Form object and initialize the Command object with that Connection object below. The integer variable intDelete is used to hold the returned data from calling the ExecuteNonQuery() method to delete a record from the Faculty table.

+   D. As the Delete button is clicked when the project runs, first a MessageBox is displayed to confirm that the user wants to delete the selected member from the Faculty table.

+   E. If the user's answer to the MessageBox is Yes, then the deleting operation begins to be processed. The Command object is initialized and built by using the Connection object and the Command string we defined at the beginning of this procedure.

+   F. The dynamic parameter @Param1 is replaced by the real parameter, the faculty name stored in the combobox ComboName. A key point to note is that you must use the faculty name stored in the combobox control, which is an existing faculty name. However, you cannot use the faculty name stored in the Faculty Name textbox since that is an updating faculty name.

+   G. The ExecuteNonQuery() method of the Command class is called to execute the data deleting query to the Faculty table. The running result of calling this method is stored in the local variable intDelete.