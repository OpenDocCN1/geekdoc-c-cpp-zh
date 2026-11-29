# 9.4.5 Build Web-Based Web Service Clients to Use Web Services

As we discussed in Section 9.3.11, there is no significant difference between developing a Web-based client application and a Windows-based client project to use a Web Service. As long as the Web Service is referenced by the Web-based client project, one can access and call any Web method developed in that Web Service to perform the desired data queries via the Web-based client project without any problem. Visual Studio.NET will create the same document files such as the Discovery Map file, the WDSL file, and the DISCO file for the client project no matter if this Web Service is used by a Windows-based or a Web-based client application.

To save time and space, we can modify an existing ASP.NET Web application SQLWebInsert we developed in Chapter 8 to make it our new Web-based Web Service client project named WebClientSQLInsert; that is, we can copy and rename that entire project as our new Web-based client project. However, we prefer to create a new ASP.NET Web site project and only copy and modify the Course page.

This section can be developed in the following sequences:

+   1. Create a new ASPNET website project WebClientSQLInsert and add an existing website page Course.aspx from the project SQLWebInsert into our new project with a few modifications.

+   2. Add a Web Service reference to our new project and modify the Web form window of the Course.aspx to meet our data insertion requirements.

+   3. Modify codes in the related methods of the Course.aspx.cs file to call the associated Web method to perform our data insertion. The code modifications include the following sections:
+   a. Modify the codes in the Page_Load() method of the CourseForm class.
+   b. Develop the codes for the Insert button's Click method.
+   c. Develop the codes for the TextChanged event method of the Course ID textbox.
+   d. Modify the codes in the Select button's Click method. Also add four user-defined methods: ProcessObject(), FillCourseListBox(), FillCourseDataSet(), and FillCourse Detail(). These four methods are basically identical with those we developed in the last Windows-based Web Service client project WinClientSQLInsert. One can copy and paste them into our new project with a few modifications.
+   e. Modify the codes in the SelectedIndexChanged event method.
+   f. Modify the codes in the Back button's Click method.

Now let's start with the first step listed above.

# 9.4.5.1 Create a New Website Project and Add Existing Web Page

Open Visual Studio.NET and go to the File|New Web Site menu item to create a new website project. Enter C:\Chapter 9\WebClientSQLInsert into the name box that is next to the Location box, and click on OK to create this new project.

On the opened new project window, right-click on our new project icon WebClientSQLInsert from the Solution Explorer window, and select the item Add Existing Item from the pop-up menu to open the Add Existing Item dialog. Browse to