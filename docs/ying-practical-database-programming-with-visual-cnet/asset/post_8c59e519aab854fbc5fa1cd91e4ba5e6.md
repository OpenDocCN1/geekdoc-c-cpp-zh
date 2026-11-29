
```
namespace SQLInsertRToObjectSP
{
    public partial class CourseForm : Form
    {
        private TextBox[] CourseTextBox = new TextBox[6];
        InsertCourseForm InsertCourse = new InsertCourseForm(); // added in Nov. 26, 2008
        -------
        private void cmdInsert_Click(object sender, EventArgs e)
        {
            InsertCourse.Show(); // added in Nov. 26, 2008
        }
    }
}
```

Figure 6.77 Modifications to the codes in the Course Form window.

two methods to open the Insert Course Form as the project runs; one method directly starts this form and inserts data, and another method is to use the Course Form to trigger this form. We prefer to use the second method since we need to use the Course Form to perform the data validation after a new record is inserted in the Course table.

Let's make two modifications to the Course Form to trigger the Insert Course Form.

- The first modification is to add a field-level object of the Insert Course Form class, and this object is used to start the Insert Course Form window as the Insert button in the Course Form is clicked. To do that, add the following command under the class header, which is shown in step A in Figure 6.77.
- The second modification is to call the Show() method of the Insert Course Form object to display that form when the Insert button in the Course Form is clicked. To do that, open the Insert button's Click method in the Course Form and add the command shown in step B in Figure 6.77 into this method.

Now let's run the project to test the new data insertion using the stored procedures. Click on the Start Debugging button to start the project, enter the suitable username and password, such as jhenry and test to the Login form, and select the Course Information item from the Selection form to open the Course Form window. Click on the Insert button to open the Insert Course Form window to perform the new course insertion.

Enter the following data into the associated textbox as the information for a new course and leave the Faculty ID textbox empty since we don't know that piece of information at this moment, and this information can be retrieved by the stored procedure:

- Ying Bai: Selected from the Faculty Name combobox
- CSE-668: Course ID textbox
- Modern Controls: Course Title textbox
- M-W-F: 9:00-9:55 AM: Schedule textbox
- TC-309: Classroom textbox
- 3: Credits textbox
- 30: Enrollment textbox

Your finished information window should match the one shown in Figure 6.78.

![](img/11be9e4dde15044cb2e8250d8afd8922_565_0.png)

Figure 6.78 Running status of the Insert Course Form window.

Click on the Insert button to call the stored procedure to insert this new course record into the database. Immediately the Insert button is disabled after this data insertion. Is our data insertion successful? To answer this question, we need to perform the data validation in the next section.

### 6.10.1.3.3 Validate Data After Data Insertion

Click on the drop-down arrow of the combobox control ComboName and select the faculty member Ying Bai from the list since we have just inserted a new course for this faculty in the last section. Click on the Select button to try to retrieve all courses, including the new inserted course, taught by this faculty and display them in the CourseListBox in this form window. All courses taught by the selected faculty are displayed in the CourseList box. The last item is just the course we added into the Course table in the last section. Click on that item and all information related to that new course is displayed in this form, which is shown in Figure 6.79. This is the evidence that our data insertion using the stored procedure is successful.

A completed project SQLInsertRToObjectSP that includes the data insertion using the stored procedure can be found from the folder DBProjects (Chapter 6) located at the accompanying ftp site (see Chapter 1).

## 6.10.2 Insert Data into Oracle Database Using Stored Procedures

There is no significant difference between inserting data into the SQL Server database and Oracle database using the stored procedures. One of the most important differences is the prototype of the stored procedure defined in two different databases. In Oracle database, a package component must be used to contain the stored procedure if the stored procedure needs to return any data item.

In this section, we still want to use the Course Form and Course table to show readers how to insert a new course record into the Course table using the stored procedure in the Oracle database environment.

![](img/11be9e4dde15044cb2e8250d8afd8922_566_0.png)

Figure 6.79 Data validation process.

To illustrate how to insert data into the Oracle database using stored procedures or packages, we will utilize the following three steps:

- 1. Develop a user interface—Insert Course Form window.
- 2. Develop a package to contain stored procedures to perform inserting data into the Oracle database.
- 3. Develop the codes to call the package developed in step 2 to complete the data insertion function.
- 4. Validate the data insertion using the Course Form window.

Step 1 is similar to the step we did in the last project SQLInsertRToObjectSP, and the only difference is that the Faculty ID textbox should be removed from this form window since it does not contain any input information. Steps 3 and 4 are very similar to those steps we developed for the same project in the last project. We will emphasize and highlight the different coding when we develop those steps below.

To save time and space, we modify the project OracleInsertRToObject we developed in Section 6.8 and create a new project named OracleInsertRToObjectSP. Refer to Section 6.8 to get more detailed information on how to modify a current project to create a new project.

Now let's start from step 2, develop the stored procedure in the Oracle databases.

### 6.10.2.1 Develop Stored Procedures in Oracle Database

A very detailed discussion of creating and manipulating packages and stored procedures in the Oracle database is provided in Section 5.20.3.6 in Chapter 5. Refer to that section to get more detailed information for creating Oracle's stored procedures.

The topic we are discussing in this section is the insertion of data into the database. Thus no returned data is needed for this section. Therefore we only need to create stored procedures in the Oracle database, not package, to perform the data insertion function.

As discussed in Section 5.20.3.6 in Chapter 5, different methods can be used to create Oracle's stored procedures. In this section, we will use the Object Browser page provided by Oracle Database 10g XE to create our stored procedures.

Open the Oracle Database 10g XE home page by going to Start\All Programs\Oracle Database 10g Express Edition\Go To Database Home Page items. Finish the login process by entering the correct username and password (in our case, the username is our database name CSE_DEPT and the password is rebak). Click on the Object Browser and select the CreateProcedures item to open the Create Procedure window. Click the Create button and select Procedure icon from the list to open this window. The opened window is shown in Figure 6.80.

Enter InsertFacultyCourse into the Procedure Name box and keep the Include Argument checkbox checked, and click on the Next button to go to the next page.

The next window is used to enter all input parameters. For this stored procedure we need to perform two queries; therefore, we have seven input parameters. The first query is to get the faculty_id from the Faculty table based on the faculty name that is input and selected by the user from the ComboName combobox control from the Course Form window, and the second query is to insert a new course record that contains six pieces of information related to a new course into the Course table based on the faculty_id that is obtained from the first query. The seven input parameters are Faculty Name, Course ID, Course Title, Credit, Classroom, Schedule, and Enrollment. The first input parameter Faculty Name is used by the first query, and the following six input parameters are used by the second query.

Enter those input parameters one by one into the argument box. The point is that the data type of each input parameter must be identical with the data type of each data column in the Course table. Refer to Section 2.11.2.3 to get a detailed list of data types used for those data columns in the Course data table.

For the Input/Output type of the parameters, select IN for all seven parameters since no output is needed for this data insertion query. Your finished argument list should match the one shown in Figure 6.81.

![](img/11be9e4dde15044cb2e8250d8afd8922_567_0.png)

Figure 6.80 Opened Create Procedure window.
