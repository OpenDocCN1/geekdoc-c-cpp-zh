CommandText property of the Command object to indicate to the Visual C#.NET where to find this stored procedure.

+   F. The user-defined InsertParameters() method, whose detailed coding is shown in Figure 6.76, is executed to fill all input parameters into the Parameters collection of the Command object to finish the initialization of the Command object. A passing-by-reference mode is used for this method parameter passing since we want to make sure that all modifications to the passed parameters are permanent.
+   
+   G. The ExecuteNonQuery() method of the Command class is executed to call the stored procedure to perform the new data insertion.
+   
+   H. The Command object is cleaned up after the data insertion.
+   
+   I. The ExecuteNonQuery() method will return an integer to indicate whether this calling is successful or not. The returned value equals the number of rows or records that have been successfully inserted into the database. A zero means that no row or record has been inserted into the database, and this data insertion has failed. In that case, a warning message is displayed.
+   
+   J. Finally, after one data insertion, the information stored in all textboxes, except the Course ID, are cleared up to make it ready for the next data insertion. Also the Insert button disabled to avoid multiple insertions of the same data into the database.

The detailed coding for the user-defined InsertParameters() method is shown in Figure 6.76.

The function of this method is to assign each piece of information stored in each textbox to the associated input parameter we defined in the stored procedure dbo.InsertFacultyCourse. One key point is that the name of each passed parameter, which is represented as a string and located at the first argument's position, must be identical with the name of each input parameter we defined in the stored procedure. For example, the name of the parameter @FacultyName used here must be identical with the input parameter's name @FacultyName that exists in the input parameter's list we defined at the beginning of the stored procedure dbo.InsertFacultyCourse. A run time error would be encountered if a name of parameter is not matched with the associated parameter's name in the stored procedure as the project runs. Refer to Figure 6.70 for the detailed list of all parameters' names defined in the stored procedure.

Now we have finished coding for this data insertion operation. Before we can run the project to test the functionality of this data insertion, we need to figure out how to open and start the Insert Course Form to perform this new course insertion. There are

```
private void InsertParameters(ref SqlCommand cmd)
{
    cmd.Parameters.Add("@FacultyName", SqlDbType.Char, Value = ComboName.Text;
    cmd.Parameters.Add("@CourseID", SqlDbType.Char, Value = txtCourseID.Text;
    cmd.Parameters.Add("@Credits", SqlDbType.Char, Value = txtCourse.Text;
    cmd.Parameters.Add("@Schedule", SqlDbType.Char, Value = txtSchedule.Text;
    cmd.Parameters.Add("@Classroom", SqlDbType.Char, Value = txtClassRoom.Text;
    cmd.Parameters.Add("@Credits", SqlDbType.Char, Value = txtCreditsRoom.Text;
    cmd.Parameters.Add("@Enroll", SqlDbType.Char, Value = txtEnroll.Text;
}
```

Figure 6.76 Coding for the InsertParameters method.