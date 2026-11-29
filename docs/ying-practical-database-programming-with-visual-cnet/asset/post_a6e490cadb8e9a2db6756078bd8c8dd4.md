
```csharp
private void cmdInsert_Click(object sender, EventArgs e)
{
    int check = 0, intInsert = 0;
    CSE_DEPTDataSet.CourseRow newCourseRow;
    InitCourseInfo();
    check = CheckCourseInfo();
    if (check == 0)
    {
        facultyTableAdapter.ClearBeforeFill = true;
        string strFacultyID = defaultTableAdapter.FindFacultyDBName(ComboName.Text);
        txtFacultyID.Text = strFacultyID;
        if (ComboBoxed.Text == "TableAdapter Insert")
        {
            intInsert = courseTableAdapter.InsertCourse(txtCourseID.Text, txtCourse.Text, txtClassRoom.Text,
            txtSchedule.Text, int.Parse(txtCredits.Text), txtFacultyID.Text, double.Parse(txtCredits.Text));
        }
        else
        {
            newCourseRow = CSE_DEPTDataSet.Course.NewCourseRow();
            newCourseRow = InsertCourseRow(ref newCourseRow);
            CSE_DEPTDataSet.Course.Rows.Add(newCourseRow);
            intInsert = courseTableAdapter.Update(CSE_DEPTDataSet.Course);
        }
        if (intInsert != 0)
        {
            // data insertion is successful
            cmdCancel.PerformClick(); // clean up all faculty information
            cmdInsert.Enabled = false; // disable the Insert button
        }
        else
        {
            MessageBox.Show("The course insertion is failed.");
            cmdInsert.Enabled = true;
        }
    }
    else
    {
        MessageBox.Show("Fill all Course Information box, enter a NULL for blank column");
    }
}
```

Figure 6.34 Modified coding for the Insert button's Click method.

The codes for the user-defined method InsertCourseRow() are shown in Figure 6.35. Open the code window of the Insert Course Form and enter the codes shown in Figure 6.35 into this method. Let's see how this piece of codes works.

- A. The method InsertCourseRow() needs to return a completed DataRow object, and the returned data type is indicated at the beginning of the method header after the accessing mode private. The argument is also a DataRow object, but it is a new created blank DataRow object. The data type of the argument is very important. Here we used a reference mode for this argument. The advantage of using this mode is that the passed variable is an address of the DataRow object. Any modification to this object, such as adding new elements to this DataRow, is permanent, and the modified object can be completely returned to the calling method.

- B. Seven pieces of new course information stored in the associated textboxes are added into this new DataRow object, that is added into a new row of the Course table in the DataSet. Note that the data type of each inserted item must be identical with the data type of each

```csharp
private CSE_DEPTDataSet.CourseRow InsertCourseRow(ref CSE_DEPTDataSet.CourseRow courseRow)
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

Figure 6.35 Coding for the user-defined InsertCourseRow method.

```csharp
private void txtCourseID_TextChanged(object sender, EventArgs e)
{
    cmdInsert.Enabled = true;
}
```

Figure 6.36 Coding for the TextChanged method of the Course ID textbox.

associated column in the Course table. The Parse() method is utilized to perform the conversion between the string and different other built-in data types for columns credit and enrollment.

- C. Finally, this completed DataRow object is returned to the calling method. Another advantage of using this reference value is that we do not need to create another local variable as the returned variable; instead we can directly use this passed argument as the returned data.

We have one more step to go to finish this data insertion process. As we mentioned, after one new data is inserted into the database, the Insert button will be disabled to avoid the multiple insertions of the same data. In order to reenable this button, you have to change the content of the Course ID textbox, and this means that you want to insert a new course record. To make this happen, we need to use the TextChanged event of the Course ID textbox to trigger its TextChanged method to enable the Insert button. To do that, open the Insert Course Form window and double-click on the Insert ID textbox to open its TextChanged method. Enter one line of code into this method, as shown in Figure 6.36.

Now we have completed developing two methods to perform the data insertion operation. You can run the project to test the second data insertion method with the following new course information (the selected Faculty Name is Ying Bai):

- * Faculty ID NULL
- * Course ID CSE-566
- * Course Title Introduction to Fuzzy Logic
- * Schedule TH: 1:30-2:45 PM
- * Classroom TC-309
- * Credits 3
- * Enrollment 20

Next, we need to discuss how to validate these data insertions to confirm that these new course record insertions are successful.

## 6.3.8 Use Select Button in Course Form to Perform Data Validation

Using this method to validate the new inserted data is very simple and efficient. The basic idea of this method is to use the query function FillByFacultyID(), which we developed in Figure 5.59, to retrieve new inserted records from the Course table and display them in a CourseList box in the Course Form window. Since that query function has been developed, we can directly use it. The Select button’s Click method contains two query functions: FindFacultyIDByName() and FillByFacultyID(). We need both functions to validate our new inserted record.

To use this method to validate the new inserted data, run the project and go to the Course Form window. To validate new inserted records, select the desired faculty from the Faculty Name combobox (such as Ying Bai) and click on the Select button to retrieve all course records and display them in the CourseList box. You can find that two new inserted courses, CSE-538 and CSE-566, have been successfully inserted into our database and displayed in the Course Listbox, which is shown in Figure 6.37. By clicking on each of these new records, all pieces of course-related information are displayed in the associated textboxes, as shown in Figure 6.37.

At this point, we completed inserting new data into the SQL Server database using the two methods. Next, we want to discuss how to insert new records into the database using the stored procedures. Recall that we did not discuss this for the Microsoft Access database in Section 6.2 since the Microsoft Access database does not allow users to use stored procedures to access it using the Visual Studio.NET design tools and wizards such as the TableAdapter Query Configuration Wizard and Query Builder. However, for the SQL Server database, it does allow users to use stored procedures to access it to perform different data actions.

![](img/11be9e4dde15044cb2e8250d8afd8922_511_0.png)

Figure 6.37 Data validation using the Course Form window.

## 6.3.9 Insert Data into Database Using Stored Procedures

In this section, we want to discuss how to insert new records into the database using the stored procedures. To make it simple, we still use the Course and the Insert Course Form windows to show readers how to insert a new course record into the Course table in the database using the stored procedure. To do that, first we need to create a stored procedure named InsertCourseSP under the Course table using the TableAdapter Query Configuration Wizard, and then we need to make little modifications to the coding of the Insert button's Click method and the coding for the constructor of the Insert Course Form. The modifications include the following steps:

- 1. Open the constructor of the Insert Course Form window and add one more item “Stored Procedure” into the combobox ComboMethod to allow users to select this method to perform the data insertion.
- 2. In the Insert button’s Click method, change the else clause to the else if clause for the if clause for the if block to allow users to select the second method, TableAdapter.Update(), and add one more else clause for the third method, “Stored Procedure”, to allow users to select this method.
- 3. In the Insert button’s Click method, add the associated codes to call the built stored procedure to perform the data insertion.

Let's first create a stored procedure under the Course table using the TableAdapter Query Configuration Wizard.

### 6.3.9.1 Create Stored Procedure Using TableAdapter Query Configuration Wizard

Open the Data Source window by clicking the Data|Show Data Sources menu item, and then right-click on any location inside the Data Source window and select the Edit the DataSet with Designer Item from the pop-up menu to open this window. Right-click on the last item from the Course table and select the Add Query item from the pop-up menu to open the TableAdapter Query Configuration Wizard. Check the Create new stored procedure radio button since we want to create a new stored procedure to do the data insertion, and click on the Next button to go to the next window. Check the INSERT radio button and click on Next to continue. Click on the Query Builder button on the opened window since we need to build a new query. The opened Query Builder dialog box is shown in Figure 6.38.

You may note that the order of the inserted columns in this stored procedure is different from the order of columns in the InsertCourse() query function we built in Figure 6.30. Of course, you can modify this order to make it identical with the order in the
