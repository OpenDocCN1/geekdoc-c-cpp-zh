![](bbox=[0.19, 0.1, 0.9, 0.37])

Figure 5.125 First stored procedure: dbo.StudentInfo.

![](bbox=[0.19, 0.43, 0.9, 0.65])

Figure 5.126 Second stored procedure: dbo.StudentCourseInfo.

The default name for a new stored procedure is dboStoredProcedure1, which is located immediately after the keyword CREATE PROCEDURE. The top green-color coding, which is commented out by the comment symbol ('/*...*/'), is used to create the parameters or parameter list. The bottom green-color code is used to create the SQL statements under the keyword AS. To create our first stored procedure, remove the comment-out symbols and enter the codes into our procedure shown in Figure 5.125.

The @StudentName is our only input parameter to this stored procedure, and this stored procedure will return six pieces of information related to the selected student based on the input student name parameter. Don't forget to modify the stored procedure's name to dbo.StudentInfo. Now click the File|Save StoredProcedure1 item to save our first stored procedure.

In a similar way, we can create our second stored procedure named dboStudent CourseInfo, which is shown in Figure 5.126.