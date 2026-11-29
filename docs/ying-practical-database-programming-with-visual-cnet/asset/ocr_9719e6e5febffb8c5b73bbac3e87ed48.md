```
```vb
Private CSE_DEPTDataSet.CourseRow InsertCourseRow(ref CSE_DEPTDataSet.CourseRow courseRow)
{
    courseRow.faculty_id = txtFacultyID.Text;
    courseRow.course_id = txtCourseID.Text;
    courseRow.course = txtCourse.Text;
    courseRow.schedule = txtSchedule.Text;
    courseRow.credits = txtClassCredits.Text;
    courseRow.credit = double.Parse(txtCredits.Text);
    courseRow.enrollment = int.Parse(txtEnroll.Text);
    return courseRow;
}
```
```

Figure 6.35 Coding for the user-defined InsertCourseRow method.

```
```vb
private void txtCourseID_TextChanged(object sender, EventArgs e)
{
    cmdInsert.Enabled = true;
}
```
```

Figure 6.36 Coding for the TextChanged method of the Course ID textbox.

associated column in the Course table. The Parse() method is utilized to perform the conversion between the string and different other built-in data types for columns credit and enrollment.

C. Finally, this completed DataRow object is returned to the calling method. Another advantage of using this reference value is that we do not need to create another local variable as the returned variable; instead we can directly use this passed argument as the returned data.

We have one more step to go to finish this data insertion process. As we mentioned, after one new data is inserted into the database, the Insert button will be disabled to avoid the multiple insertions of the same data. In order to reenable this button, you have to change the content of the Course ID textbox, and this means that you want to insert a new course record. To make this happen, we need to use the TextChanged event of the Course ID textbox to trigger its TextChanged method to enable the Insert button. To do that, open the Insert Course Form window and double-click on the Insert ID textbox to open its TextChanged method. Enter one line of code into this method, as shown in Figure 6.36.

Now we have completed developing two methods to perform the data insertion operation. You can run the project to test the second data insertion method with the following new course information (the selected Faculty Name is Ying Bai):

+   * Faculty ID NULL
+   * Course ID CSE-566
+   * Course Title Introduction to Fuzzy Logic
+   * Schedule TH: 1:30-2:45 PM