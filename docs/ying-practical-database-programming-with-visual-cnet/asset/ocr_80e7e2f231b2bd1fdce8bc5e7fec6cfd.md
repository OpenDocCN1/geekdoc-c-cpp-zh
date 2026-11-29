| Column Name | Column Value |
|---|---|
| course_id | CSE-665 |
| course | Neural Network Systems |
| crn | 3 |
| classroom | T-C315 |
| schedule | T/H: 1:00-2:25 PM |
| enrollment | 26 |
| faculty_id | B78880 |

It is highly recommended to recover the deleted course CSE-665 for our Course table since we want to keep our database neat and complete. You can recover this data by using one of the following five methods:

+   1. Use the Server Explorer window in Visual Studio.NET to open our sample database CSE_DEPT.mdf and our course data table.
+   2. Use the Microsoft SQL Server Management Studio or Studio Express to open our sample database CSE_DEPT.mdf and our Course data table.
+   3. Use our Web Service project WebServiceSQLInsert to insert a new course to perform this course recovering.
+   4. Use our Windows-based Web Service client project WinClientSQLInsert to perform this course recovering.
+   5. Use our Web-based Web Service client project WebClientSQLInsert to insert a new course to recover this course record.

Relatively speaking, using the last three methods to recover this course information is relatively speaking normally no one wants to access and change the content of a database directly by opening the database to do modifications.

Refer to Table 9.7 to recover the deleted course CSE-665.

A complete Web-based Web Service client project WebClientSQLUpdateDelete can be found at the folder DBProjects/Chapter 9 at the accompanying ftp site (see Chapter 1).

At this point, we have finished the discussion about how to access and manipulate data in the SQL Server database via ASP.NET Web Services. In the next section, we will discuss how to access and manipulate data in the Oracle database via ASP.NET Web Services.

# 9.8 BUILD ASP.NET WEB SERVICE PROJECT TO ACCESS ORACLE DATABASE

Basically, the procedure to build an ASP.NET Web Service to access the Oracle database is very similar to the procedure to build an ASP.NET Web Service to access the SQL Server database. The main differences are:

+   1. The connection string defined in the Web configuration file web.config
+   2. The namespace directories listed at the top of each Web Service page
+   3. The stored procedures used by each Web Service page