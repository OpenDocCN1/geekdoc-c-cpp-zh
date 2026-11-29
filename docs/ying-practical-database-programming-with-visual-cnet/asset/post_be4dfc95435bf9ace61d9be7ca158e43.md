
```csharp
SQLSelectROObject.StudentForm cmdSelect_Click()
private void cmdSelect_Click(object sender, EventArgs e)
{
    string strStudent = "dbo.StudentInfo";
    string strStudentCourse = "dbo.StudentCourseInfo";
    SqlDataAdapter StudentDataAdapter = new SqlDataAdapter();
    SqlDataAdapter StudentCourseDataAdapter = new SqlDataAdapter();
    SqlCommand sqlCommand = new SqlCommand();
    SqlCommand sqlCommandStudentCourse = new SqlCommand();
    DataTable sqlStudentTable = new DataTable();
    DataTable sqlStudentCourseTable = new DataTable();
    SqlDataReader sqlStudentReader;
    SqlDataReader sqlStudentCourseReader;
    string strName = string.Empty;

    if (FindName(ComboName.Text))
    {
        MessageBox.Show("No Matched Student's Image Found!");
    }
    BuildCommand(ref sqlCommand, strStudent);
    sqlCommand.Parameters.Add("@StudentName", SqlDbType.Char).Value = ComboName.Text;
    StudentDataAdapter.SelectCommand = sqlCommand;
    FillMethod(TableName == "DataTable" ? sqlStudentTable : sqlStudentCourseTable);
    if (TableName == "DataTable")
    {
        StudentDataAdapter.Fill(sqlStudentTable);
        if (sqlStudentTable.Rows.Count > 0)
        {
            FillTextBox(sqlStudentTable);
        }
        else
        {
            MessageBox.Show("No matched student found!");
            BuildCommand(ref sqlCommandStudentCourse, strStudentCourse);
            sqlCommandStudentCourse.Parameters.Add("@StudentID", SqlDbType.Char).Value = txtID.Text;
            StudentCourseDataAdapter.SelectCommand = sqlCommandStudentCourse;
            sqlStudentCourseTable.Fill(sqlStudentCourseTable);
            if (FillList(sqlStudentCourseTable) == 0)
            {
                MessageBox.Show("No matched course_id found!");
            }
        }
    }
    else //DataReader Method is selected
    {
        sqlStudentReader = sqlCommand.ExecuteReader();
        if (sqlStudentReader.HasRows == true)
        {
            FillStudentReader(sqlStudentReader);
        }
        else
        {
            MessageBox.Show("No matched student found!");
            BuildCommand(ref sqlCommandStudentCourse, strStudentCourse);
            sqlCommandStudentCourse.Parameters.Add("@StudentID", SqlDbType.Char).Value = txtID.Text;
            StudentCourseDataAdapter.SelectCommand = sqlCommandStudentCourse;
            if (sqlStudentCourseReader.HasRows == true)
            {
                FillCourseReader(sqlStudentCourseReader);
            }
            else
            {
                MessageBox.Show("No matched course_id found!");
                sqlStudentReader.Close();
                sqlStudentCourseReader.Close();
            }
        }
    }
    sqlStudentTable.Dispose();
    sqlStudentCourseTable.Dispose();
    StudentDataAdapter.Dispose();
    StudentCourseDataAdapter.Dispose();
    sqlCommand.Dispose();
    sqlCommandStudentCourse.Dispose();
}
```

that is the property of the Command class by using the Add() method before the stored procedure can be executed. The initialized Command object sqlCmdStudent is assigned to the SelectCommand property of the DataAdapter to make it ready to be used in the next step.

- E. If the user selected the DataAdapter Method, the Fill() method of the DataAdapter is called to fill the Student table, which actually calls our first stored procedure to fill the Student table.

- G. If this calling is successful, the Count property should be greater than 0, which means that at least one row is filled into the Student table, and the user-defined method FillStudentTextBox() is called to fill six textboxes in the Student form with six pieces of retrieved columns from the stored procedure. Otherwise, an error message is displayed if this call has failed.

- H. The user-defined method BuildCommand() is called again to initialize our second Command object sqlCmdStudentCourse. The values to be assigned to the properties of the Command object are:

  - • CommandType = CommandType.StoredProcedure

  - • CommandText = "dbo.StudentCourseInfo"

The content of the CommandText must be equal to the name of the stored procedure we developed above.

- I. The unique input parameter to the stored procedure dbo.StudentCourseInfo is the StudentID, which is obtained from the calling of the first stored procedure and stored in the student ID textbox txtID. This dynamic parameter must be added into the Parameters collection that is the property of the Command class by using the Add() method before the stored procedure can be executed. The initialized Command object sqlCmdStudentCourse is assigned to the SelectCommand property of the another DataAdapter to make it ready to be used in the next step.

- J. The Fill() method of the DataAdapter is called to fill the StudentCourse table, which calls our second stored procedure to fill the StudentCourse table.

- K. If this calling is successful, the Count property should be greater than 0, which means that at least one row is filled into the StudentCourse table, and the user-defined method FillCourseList() is called to fill the CourseList box in the Student form with all courses (course_id) retrieved from the stored procedure. Otherwise, an error message is displayed if this call has failed.

- L. If the user selected the DataReader method, the ExecuteReader() method is called to retrieve back all information related to the selected student and assign it to the sqlStudentReader object.

- M. If this method is executed successfully, which means that at least one row of data is read out and assigned to the DataReader, the HasRows property should be true, and the user-defined method FillStudentReader() is executed to fill the related information to six textboxes in the Student form.

- N. Otherwise, an error message is displayed to indicate this situation.

- O. The BuildCommand() method is called to build the StudentCourse Command object with our second stored procedure. The unique input parameter to this stored procedure is the StudentID that is added to the Parameters collection that is a property of the Command object. The finished Command object is assigned to the SelectCommand property of the StudentCourse DataAdapter.

- P. The ExecuteReader() method is called to run our second stored procedure to read out all courses taken by the selected student, and assign them to the StudentCourse DataReader object.

- Q. If the method ExecuteReader() runs successfully, the HasRows property of the DataReader object should be true, the user-defined method FillCourseReader() is executed to fill all courses (course_id) into the CourseList listbox. Otherwise if this method has failed, an error message is displayed.

- R. Two student DataReader objects are released before we can exit this method.

- S. The cleaning job is performed to release all other data objects used in this method.

The code for the method FillName() is identical to what we developed for the same method in Section 5.18.5.2. Refer to Figure 5.99 to get detailed information for this coding.

In order to pick up the correct student's image file from this subroutine, note that you must store all students' image files in the folder in which your Visual C# 2008 project's executable file is located. In our application, this folder is C:\\Book\\Chapter 5\\SQLSelectROObject\\bin\\Debug. If you place those students' image files in another folder, you must provide a full name, which includes the drive name, path, and the image file name, for that student's image file to be accessed, and assign it to the returning string variable strName in this method. The coding for the BuildCommand() method is shown in Figure 5.131.

This coding is straightforward and easy to be understood. First, a new LogInForm instance is created, and the getLogInForm() method is called to pick up the global connection object and assign it to the Connection property of the Connection object. Then the Command object is initialized by assigning the related properties such as the CommandType and CommandText to it. The point that the value assigned to the CommandType must be StoredProcedure, and the value assigned to the CommandText must be equal to the name of the stored procedure we developed in the last section.

The codes for the methods FillStudentTextBox(), MapStudentTextBox(), and FillCourseList() are shown in Figure 5.132. In total we need six pieces of information for the selected student, so a six-dimension textbox array StudentTextBox[5] is used (the index is based on 0).

In the method FillStudentTextBox(), a double foreach loop is used to retrieve each queried column from the returned row. The outer loop is only executed one time since we have only retrieved back one data row from the Student table. Each fetched column is assigned to the associated textbox to be displayed in the Student form. The method

![](img/11be9e4dde15044cb2e8250d8afd8922_403_0.png)

Figure 5.131 Coding for the BuildCommand method.
