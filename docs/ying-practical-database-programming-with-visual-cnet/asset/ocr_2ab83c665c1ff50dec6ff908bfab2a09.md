```
```csharp
protected void cmdSelect_Click(object sender, EventArgs e)
{
    string cmdString = "SELECT faculty_id, faculty_name, office, phone, college, title, email FROM Faculty ";
    cmdString += "WHERE faculty_name LIKE @name";
    SqlCommand cmdSelect = new SqlCommand(cmdString);
    SqlDataReader sqlDataReader;
    sqlDataReader.Connection = (SqlConnection)Application["SqlConnection1"];
    sqlDataReader.CommandType = CommandType.Text;
    sqlDataReader.CommandText = cmdString;
    sqlDataReader.Parameters.Add("@name", SqlDbType.Char).Value = ComboName.Text;
    sqlDataReader.CommandBehavior = CommandBehavior.CloseConnection;
    FillFacultyReader(sqlDataReader);
    if (sqlDataReader.HasRows == true)
    {
        FillFacultyReader(sqlDataReader);
    }
    else
    {
        Response.Write("<script>alert('No matched faculty found!')</script>");
    }
    sqlDataReader.Close();
    sqlCommand.Dispose();
}
```
```

Figure 8.18 Coding for the Select button's Click method.

ComboName, and then display that retrieved information in the six textbox controls on the Faculty page.

Open this Select button's Click method by double-clicking on this button from the Design View of the Faculty Form, and enter the codes shown in Figure 8.18 into this method.

Let's take a look at this piece of code to see how it works.

+   A. The query string that contains a SELECT statement is declared here since we need to use this string as our command text. The dynamic parameter of this query is the @name, which is the selected faculty name by the user as the project runs.
+   B. All data components such as the Command and DataReader objects are declared here since we need to use them to perform the data query later.
+   C. The Command object is initialized by assigning the associated components to it. These components include the global Connection object that is stored in the Application state function, the CommandType, and the CommandText properties.
+   D. The Parameter object is initialized by assigning the dynamic parameter's name and value to it.
+   E. The user-defined ShowFaculty() method is called to display the selected faculty photo in the Image control on the Faculty page. We will develop this method in the next section.
+   F. The ExecuteReader() method of the Command object is called to execute the query command to retrieve the selected faculty information, and assign it to the DataReader object.
+   G. By checking the HasRows property of the DataReader, we can determine whether this query is successful or not. If this property is greater than zero, which means that at least one row is retrieved from the Faculty table in the database and therefore the query is successful, a user-defined method FillFacultyReader(), which we will develop in the next part, is called to fill the six textboxes on the Faculty page with the retrieved faculty information.