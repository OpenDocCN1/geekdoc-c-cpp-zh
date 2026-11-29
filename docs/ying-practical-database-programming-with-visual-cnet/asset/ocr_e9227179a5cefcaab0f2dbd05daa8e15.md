```
```c#
private void cmdInsert_Click(Object sender, EventArgs e)
{
    int check = 0, intInsert = 0;
    InitCourseInfo();
    check = CheckCourseInfo();
    if (check == 0)
    {
        facultyTableAdapter.ClearBeforeFill = true;
        string strFacultyID = facultyTableAdapter.FindFacultyIDByName(ComboName.Text);
        txtFacultyID.Text = strFacultyID;
        if (ComboMethod.Text == "TableAdapter Insert")
        {
            intInsert = courseTableAdapter.InsertCourse(txtCourseID.Text, txtCourse.Text, txtClassRoom.Text,
            txtSchedule.Text, int.Parse(txtEnroll.Text), txtFacultyID.Text, double.Parse(txtCredits.Text));
        }
        else
        { // insert new course using the TableAdapter:Update() method....
        }
        if (intInsert == 0) // data insertion is successful
        {
            cmdCancel.PerformClick(); // clear up all faculty information
            cmdInsert.Enabled = false; // disable the insert button
        }
        else
        {
            MessageBox.Show("The course insertion is failed");
            cmdInsert.Enabled = true;
        }
    }
    else
    MessageBox.Show("Fill all Course Information box, enter a NULL for blank column");
}
```
```

Figure 6.31 Coding for the Insert button Click method.

codes we developed in the previous section for this method have been highlighted with shading.

Let's take a look at this piece of code to see how it works.

+   A. A local integer variable intInsert is created, and it is used to hold the returning status of calling the second query function InsertCourse().

+   B. After the methods InitCourseInfo() and CheckCourseInfo() are executed, the validation result for all textbooks is returned and stored in the local variable check. A returned value of zero means that this validation is successful and no textbox is empty. Then the ClearBeforeFill property of the TableAdapter is set to true to clean up the TableAdapter's associated data table, the Faculty table in the DataSet, to make it ready to be filled with new records.

+   C. The first query function FindFacultyIDByName(), which we built in Section 5.14, in Chapter 5, is used to return a single value — faculty_id — from the Faculty table based on the faculty name selected by the user from the combobox ComboName as the project runs. A string variable strFacultyID is created, and it will be used to hold the returned faculty_id obtained from the first query function.

+   D. The returned faculty_id value is assigned to the Faculty ID textbox. This step is necessary. Later you will find that as the project runs, only the faculty name appears and can