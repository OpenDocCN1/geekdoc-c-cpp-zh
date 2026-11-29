perform two queries with two tables: First, we need to make a query to the Faculty table to get the faculty_id based on the faculty name selected by the user, and second we can insert a new course record based on the faculty_id we obtained from our first query. These two queries can be combined into a single stored procedure.

Compared with the stored procedure, another solution to avoid performing two queries is to use a joined table query to combine these two queries together to complete a course query, as we did for the Course Form in Section 5.19.2.5 in Chapter 5. However, it is more flexible and convenient to use stored procedures to perform this kind of multiple queries, especially when the queries are performed to multiple different data tables.

Now let’s develop our stored procedures to combine these two queries to complete this data insertion. The stored procedure is named dbo_InsertFacultyCourse.

Open Visual Studio.NET and the Server Explorer window, click on the plus symbol icon that is next to CSE_DEPT database folder to connect to our database if this database was added into the Server Explorer before. Otherwise you need to right-click on the Data Connections folder to add and connect to our database. Refer to Section 5.19.2.7.3 in Chapter 5 for the detailed information of adding and connecting the database.

Right-click on the Stored Procedures folder and select the Add New Stored Procedure item to open the Add Procedures dialog box, and then enter the codes that are shown in Figure 6.70 into this new procedure. Do not forget to change the procedure’s name to dbo_InsertFacultyCourse, which is located at the top of this procedure.

The function of this stored procedure is:

+   A. All input parameters are listed in this part. The @FacultyName is selected by the user from the ComboName combobox, and all other input parameters should be entered by the user to the associated textbox in the Insert Course Form window.
+   
+   B. A local variable @FacultyID is declared, and it is used to hold the returned value from the execution of the first query to the Faculty table in step C.
+   
+   C. The first query is executed to pick up the matched faculty_id from the Faculty table based on the first input parameter, @FacultyName.

![](bbox=[0.19, 0.63, 0.9, 0.92])

Figure 6.70 Stored procedure dbo.InsertFacultyCourse.