Studio, and add all pieces of course information shown in Table 9.6 in Section 9.5.3.2 in this chapter for the deleted course CSE-526 into our Course table.

You can remove all message box methods MessageBox() from this Web Service project to speed up the execution of this Web Service if you like. A completed Web Service project WebServiceSQLUpdateDelete can be found at the folder DBProjects\Chapter 9 located at the accompanying ftp site (see Chapter 1).

Next let's take care of building some Windows-based and Web-based client projects to use this Web Service.

# 9.6 BUILD WINDOWS-BASED WEB SERVICE CLIENTS TO USE WEB SERVICES

In order to save space, Section 9.6, which provided a detailed discussion in how to build a Windows-based client project WinClientSQLUpdateDelete to consume our Web Service project WebServiceSQLUpdateDelete, has been moved to the accompanying ftp site with a file named WinClientSQLUpdateDelete.pdf that can be found from the folder DBProjects\Chapter 9Doc that is located at the site ftp://ftp.wiley.com/public/sci_tech_med/practical_database/. For your convenience, a completed Windows-based client project, WinClientSQLUpdateDelete, has also been developed and debugged, which can be found from the folder DBProjects\Chapter 9 at the same ftp site.

# 9.7 BUILD WEB-BASED WEB SERVICE CLIENTS TO USE WEB SERVICES

There is no significant difference between building a Windows-based and a Web-based client project to use a Web Service. To save time and space, we try to modify an existing Web-based client project WebClientSQLInsert we developed in the previous section to make it our new Web-based client project WebClientSQLUpdateDelete.

Actually we can copy and rename that entire project as our new Web-based client project. However, we prefer to create a new ASP.NET website project, and then copy and modify the Course page.

This section can be developed in the following sequences:

+   1. Create a new ASP.NET website project WebClientSQLUpdateDelete and add an existing website page Course.aspx from the project WebClientSQLInsert into our new project.

+   2. Add a Web Service reference to our new project and modify the Web form window of the Course.aspx to meet our data updating and deleting requirements.

+   3. Modify the codes in the related methods of the Course.aspx.cs file to call the associated Web method to perform our data updating and deleting. The code modifications include the following sections:

+   a. Remove the Insert button's Click method cmdInsert_Click() since we do not need any data insertion in this application.

+   b. Remove the user-defined FillCourseDataSet() method since no DataSet method will be used in this application.