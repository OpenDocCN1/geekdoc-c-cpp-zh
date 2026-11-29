```
public SelectionForm()
{
    InitializeComponent();
    this.ComboSelection.Items.Add("Faculty Information");
    this.ComboSelection.Items.Add("Course Information");
    this.ComboSelection.Items.Add("Student Information");
    this.ComboSelection.SelectedIndex = 0;
}
```

Figure 5.79 Coding for the constructor of the SelectionForm class.

```
private void cmdOK_Click(object sender, EventArgs e)
{
    if (this.ComboSelection.Text == "Faculty Information")
        facultyForm.Show();
    else if (this.ComboSelection.Text == "Course Information")
        courseForm.Show();
    else if (this.ComboSelection.Text == "Student Information")
        studentForm.Show();
    else
        MessageBox.Show("Invalid Selection!");
}
```

Figure 5.80 Coding for the constructor of the SelectionForm class.

```
A private void cmdExit_Click(object sender, EventArgs e)
B {
C     LogInForm logForm = new LogInForm();
D     logForm = logForm.getLogInForm();
     if (logForm.accConnection.State == ConnectionState.Open)
         logForm.accConnection.Close();
     logForm.Close();
     facultyForm.Close();
     courseForm.Close();
     studentForm.Close();
     Application.Exit();
}
```

Figure 5.81 Coding for the cmdExit button's Click method.

Finally, we come to the coding for the third step, coding for the Exit button's Click method. Open the Exit button's Click method and enter the codes into this method shown in Figure 5.81.

Let's see how this piece of code works.

+   A. Since the Connection instance accConnection is created in the LogIn form window with the Public accessing mode, we need first to create a new instance of the LoginForm class. Then we can call the getLoginForm() method to obtain the original LogInForm instance and assign it to the new created LogInForm instance. In this way, we get the original LogInForm instance and can access any component located in that instance.