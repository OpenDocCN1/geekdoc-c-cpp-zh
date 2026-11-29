+   C. If the user selected the first method, LINQ to SQL method, a standard LINQ query structure is adopted with an implicit typed local variable f_info with a data type var. The Visual C# 2008 can automatically convert this var to any suitable data type; in this case, it is a collection. An iteration variable fi is used to iterate over the result of this query from the Faculty table. Then a similar SQL SELECT statement is executed with the WHERE clause.

+   D. The foreach loop is utilized to pick up each column from the selected data row f, which is obtained from the f_info we get from the LINQ query. Then, assign each column to the associated label control in the FacultyForm window to display them. Since we are using a typed database, we do not have to indicate each column clearly with the field<string> and the column's name as the position for each of them. Instead we can directly use each column name to access each of them.

+   E. If the user selected the LINQ-Single Record method, a single LINQ query method is adopted and executed by calling the Single() method. The implicit variable fi is an IQueryable<Faculty> variable, and the queried result is assigned to the faculty that is a typed Faculty variable. Each column of the returned data is then assigned to the associated label in the FacultyForm to display each of them one by one.

+   F. Finally the newly created instance logForm is closed. The point is that this object has nothing to do with the original object we created in Section 5.19.3.2.

While it looks like quite simple for this piece of code, it is indeed much simpler and shorter than those codes we did for the same method using the regular SQL Server database queries. No Connection string, Command object, Connection object, or even DataAdapter and DataReader used for this query. That is the reason the LINQ to SQL is implemented more often to replace the old-style SQL Server queries.

The coding for the user-defined method ShowFaculty() is identical with what we did for the same method in the project AccessSelectRTOObject. Refer to Figure 5.87 for the detailed codes of this method. You can copy the codes from that method and paste them into this FacultyForm code window.

The code for the Back button Click method is easy. Just put the code line this.Hide(); into this method.

Before you can test this coding, do not forget to copy all faculty image files from the folder Images located at the accompanying ftp site (see Chapter 1) and paste them to any folder on your computer. In order to avoid providing the full name for these image files, it is recommended that you paste these image files into the folder in which your project executable file is located. In this application, this folder is C:\Book 6\Chapter 5\SQLSelectRTOObjectLINQ\bin\Debug.

Now let's run the project to test our coding for this form. Click on the Start Debugging button (or F5 key) to run the project. Enter the suitable username and password, such as jenny and test AND CLICK on Faculty Information from the Selection form to open the Faculty window, which is shown in Figure 5.151. The information about default faculty has been queried and displayed in five labels and PhotoBox. You can try to perform this query using the second method, LINQ-Single Record, with the different faculty members. A sample of queried faculty information for the faculty member Jenny King is shown in Figure 5.151.

Our coding for the LINQ to SQL is successful. Click on the Back button to close this form and on the Exit button to exit the project.

Next let's take care of the coding for the CourseForm window.