![](bbox=[0.08, 0.1, 0.83, 0.37])

Figure 6.81 Finished argument list.

Click on the Next button to go to the procedure-defining page. Enter the codes shown in Figure 6.82a into this new procedure as the body of the procedure, using the language called Procedural Language Extension for SQL or PL-SQL. Then click on the Next and the Finish buttons to confirm creating this procedure. Your finished stored procedure should match the one that is shown in Figure 6.82b.

Seven input parameters are listed at the beginning of this procedure with the keyword IN to indicate that these parameters are inputs to the procedure. The intermediate parameter faculty_id is obtained from the first query in this procedure from the Faculty table. The data type of each parameter is indicated after the keyword IN, and it must be identical with the data type of the associated data column in the Course table. An IS command is attached after the procedure header to indicate that an intermediate query result, faculty_id, will be held by a local variable facultyID declared later.

Two queries are included in this procedure. The first query is used to get the faculty_id from the Faculty table based on the input parameter FacultyName, and the second query is to insert seven input parameters into the Course table based on the faculty_id obtained from the first query. A semicolon must be attached after each PL-SQL statement and command end.

One important issue is that you need to create one local variable facultyID and attach it after the IS command as shown in Figure 6.83, and this coding has been highlighted with a shading. Click on the Edit button to add this local variable. This local variable is used to hold the returned faculty_id from the execution of the first query.

Another important issue in distributing the input parameters or arguments in an INSERT command is that the order of those parameters or arguments must be identical with the order of the data columns in the associated data table. For example, in the Course table, the order of the data columns is course_id, credit, classroom, schedule, enrollment, and faculty_id. Accordingly, the order of input parameters placed in the INSERT argument list must be identical with the data columns’ order displayed in above.