```
SQLInsertRToObject.FacultyForm
namespace SQLInsertRToObject
{
    public partial class FacultyForm : Form
    {
        private label[] FacultyLabel = new label[7];
        InsertFacultyForm InsertFaculty = new InsertFacultyForm();
        ......
    }
    private void cmdInsert_Click(object sender, EventArgs e)
    {
        InsertFaculty.Show();
    }
    private void cmdBack_Click(object sender, EventArgs e)
    {
        InsertFaculty.Close();
        this.Hide();
    }
}
```

Figure 6.51 Added codes to the Faculty Form window.

![](bbox=[0.1, 0.43, 0.59, 0.67])

Figure 6.52 Running status of the Insert Faculty Form window.

display the Insert Faculty Form window. Finally double-click on the Back button on the Faculty Form window to open its Click method and add the code shown in step C in Figure 6.51 with that method. The codes we developed in the previous section have been indicated with shading.

Now we are ready to run our project to test the data insertion function. Start the project by clicking on the Start Debugging button, and enter the correct username and password to the LogIn form, and then select the Faculty Information from the Selection Form window to open the Faculty Form. Click on the Insert button from the Faculty Form to open the Insert Faculty Form window, which is shown in Figure 6.52.

Enter the following information to the associated textbox as the new information for a new faculty: