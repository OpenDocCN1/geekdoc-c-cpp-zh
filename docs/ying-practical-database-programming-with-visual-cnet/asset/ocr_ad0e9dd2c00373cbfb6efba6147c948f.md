```
private void cmdSelect_Click(object sender, EventArgs e)
{
    LoginForm logonForm = new LoginForm();
    logForm = logon.getLoginForm();
    string strName = ShowFaculty(ComboBoxName.Text);
    if (strName == " No Match")
    {
        MessageBox.Show("No faculty matched Faculty Image found!");
    }
    else
    {
        ComboBoxName.Text = ""; LINQ to SQL Method");
        if (ComboBoxName.Text == "")
        {
            var f_info = from f in logonForm.cse_dept.Faculties
                         where f.faculty_name == ComboBoxName.Text
                         select f;
            foreach (var f in f_info)
            {
                TitleLabel.Text = f.title;
                OfficeLabel.Text = f.office;
                PhoneLabel.Text = f.phone;
                CollegeLabel.Text = f.college;
                EmailLabel.Text = f.email;
            }
        }
        else
        {
            Faculty faculty = logonForm.cse_dept.Faculties.Single(f1 => f1.faculty_name == ComboBoxName.Text);
            TitleLabel.Text = faculty.title;
            OfficeLabel.Text = faculty.office;
            PhoneLabel.Text = faculty.phone;
            CollegeLabel.Text = faculty.college;
            EmailLabel.Text = faculty.email;
        }
        logonForm.Close();
    }
}
```

Figure 5.150 Coding for the constructor of the FacultyForm.

+   1. Change the data type for the column faculty_name in the Faculty table from the *text* to NVARCHAR(50). To do that, open the Faculty table from our sample database CSE_DEPT using Microsoft SQL Server Management Studio Express and perform this data type change. Do not forget to save this change when it is done.

+   2. Open the Design File CSE_DEPT.designer.cs located under the folder CSE_DEPT.dbmll in the Solution Explorer window by double-clicking on this file. Then scroll down until you find the line: [Column(Storage = " faculty.name.....")]. Change the data type from DbType = "text" to DbType = "NVarchar(50)".

Now open the Select button's Click method by double-clicking on this button from the design view of the FacultyForm, and enter the code shown in Figure 5.150 into this method.

Let's take a closer look at this piece of code to see how it works.

+   A. An instance of the LoginForm is created and the getLoginForm() method is called to get the original LoginForm object we created in this project in Section 5.19.3.2, and assign it to this new instance. In this way, we can access and use the global connection object CSE_DEPTDataContext we created in that for.

+   B. The user-defined method ShowFaculty() is executed to find and display the selected faculty's image. An error message will be displayed if this search has failed.