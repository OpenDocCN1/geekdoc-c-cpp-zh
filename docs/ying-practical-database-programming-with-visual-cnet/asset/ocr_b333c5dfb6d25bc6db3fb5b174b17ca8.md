```
SqlDataAdapter StudentDataAdapter = new SqlDataAdapter();
SqlCommand sqlCmdStudent = New SqlCommand();
DataTable sqlStudentTable = new DataTable();
sqlCmdStudent.Connection = LogInForm.sqlConnection;
sqlCmdStudent.CommandType = CommandType.StoredProcedure;
sqlCmdStudent.CommandText = "dbo.StudentInfo";
sqlCmdStudent.Parameters.Add("@StudentName", SqlDbType.Char, Value = ComboName.Text;
StudentDataAdapter.SelectCommand = sqlCmdStudent;
StudentDataAdapter.Fill(sqlStudentTable);
if (sqlStudentTable.Rows.Count > 0)
Collect the retrieve data columns......
else
MessageBox.Show("No matched student found");
```

Figure 5.123 Example of calling the stored procedure.

Figure 5.123 shows example code that illustrates how to call a stored procedure named dbo.StudentInfo (assuming a Connection object has been created).

+   A. Some useful data components are declared here such as the DataAdapter, Command, and DataTable.
+   B. The Command object is initialized by assigning the associated components to it. The first component is the Connection object.
+   C. In order to execute a stored procedure, the keyword StoredProcedure must be used here and assigned to the CommandType property of the Command object to indicate that a stored procedure will be called when this Command object is executed.
+   D. The name of the stored procedure must be assigned to the CommandText property of the Command object. This name must be identical with the name you used when you created the stored procedure.
+   E. The stored procedure dbo.StudentInfo needs one input parameter StudentName. Thus, a real parameter will be obtained from the Student Name combobox as the project runs and added into the Parameters collection, which is a property of the Command object. The initialized Command object is assigned to the SelectCommand property of the DataAdapter and it will be used later.
+   F. The Fill() method is executed to call the stored procedure and fill the Student table. If this calling is successful, the returned data columns will be available, otherwise, an error message is displayed.

In the next section, we use our Student form to illustrate how to create two stored procedures and how to call them from Visual C# 2008 project.

# 5.19.2.7.3 Query Data Using Stored Procedures for Student Form

First let's create two stored procedures for this Student form. The first stored procedure is used to get the student_id from the Student table based on the selected student name. The second one is used to obtain the courses taken by the selected student based on the student_id. We need to use two queries because we want to query all courses taken by the selected student based on the student's name, not the student_id, from the StudentCourse table. But there is only one student_id column available in the StudentCourse table and no student name in that table. The student name can only be obtained from the Student