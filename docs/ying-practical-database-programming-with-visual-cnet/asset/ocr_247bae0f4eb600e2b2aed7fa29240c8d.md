```
private void cmdSelect_Click(object sender, EventArgs e)
{
    LoginForm logForm = new LoginForm();
    logForm = logForm.getLoginForm();
    string strName = string.Empty;
    strName = logForm.getLoginName();
    if (strName == String.Empty)
    {
        MessageBox.Show("No Matched Student's Image Found!");
    }
    var sinfo = logForm.cs_dept.StudentInfo(ComboName.Text);
    foreach (var s in sinfo)
    {
        txtID.Text = s.student_id;
        txtSchoolYear.Text = s.schoolYear;
        txtGPA.Text = s.gpa.ToString();
        txtMajor.Text = s.major;
        txtBirthday.Text = s.birthday.ToString();
        txtEmail.Text = s.email;
    }
    CourseList.Items.Clear();
    var scinfo = logForm.cs_dept.StudentCourseInfo(txtID.Text);
    foreach (var sc in scinfo)
    {
        CourseList.Items.Add(sc.course_id);
    }
}
```

Figure 5.158 Coding for the Select button's Click method.

E. The CourseList box is cleaned up before we can add any queried course_id into this control.

F. The stored procedure StudentCourseInfo() is called to query the detailed course information for the selected student. The returned queried collection is assigned to an implicit local variable scinfo. The argument of this stored procedure is the student_id we obtained from calling the first stored procedure, and it is stored in the txtID textbox.

G. A foreach loop is utilized to pick up each course_id from the selected data rows sc, which is obtained from the scinfo we get from the LINQ query above. Then, each course_id is added into the CourseList box control in the StudentForm window to display them.

The coding for the user-defined method FindName() is identical to one we did for the same method in Section 5.18.5.2. Refer to Figure 5.99 to get the detailed codes for this method.

The coding for the Back button's Click method is easy. Just open that method and enter the code this.Hide(); into this method. At this point, we have finished all code development for this project. Let's run this project to test our coding. Click the Start Debugging button to run the project, complete the login process and select the item Student Information from the SelectionForm to open the StudentForm, which is shown in Figure 5.159.

Select the detailed student information by first choosing the desired student name from the Student Name combobox and then clicking on the Select button. All information related to the selected student is displayed in six textboxes, and all courses taken by that student are displayed in the CourseList box, which is shown in Figure 5.159.

Click on the Back and then on the Exit button to close our project. Our project is successful!