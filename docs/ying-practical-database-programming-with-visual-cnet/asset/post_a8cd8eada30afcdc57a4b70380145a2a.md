
Before we can close the SQL Server Management Studio, it is highly recommended to recover all records that have been deleted from our sample database. To do this recovering operation, you need to take the following actions in the following order:

- 1. Recover the Faculty table by adding the deleted faculty record into the Faculty table, which is shown in Table 8.7.
- 2. Recover the LogIn table by adding the deleted login record into the LogIn table, as shown in Table 8.8.
- 3. Recover the Course table by adding the deleted courses taught by the deleted faculty member into the Course table, which is shown in Table 8.9.
- 4. Recover the StudentCourse table by adding the deleted courses taken by the associated students into the StudentCourse table, as shown in Table 8.10.

Some readers may have noticed the following interesting point: Although we have developed the codes to clean up all seven textboxes' contents after this deletion action, however, it looks like those pieces of code do not work and the deleted faculty information stored in those seven textboxes are still in there. What is the reason for that? Does our code have something wrong? Try to think about this and find the solution yourself. Yes, the answer is simple. This is a significant difference that exists between the Windows-based and Web-based applications since our project SQLWebUpdateDelete will run at the server side, and each time the server sends back a refreshed Faculty page as an action is performed from the client side. After a deletion action is performed, the server still sends back a refreshed page that contains the original faculty information in seven textboxes to the client.

A complete Web application project SQLWebUpdateDelete can be found at the folder DBProjects/Chapter 8 located at the accompanying ftp site (see Chapter 1).

## 8.6 DEVELOP ASP.NET WEB APPLICATIONS WITH LINQ TO SQL QUERY

In this section, we provide a fundamental end-to-end LINQ to SQL scenario for adding, modifying, and deleting data against our sample database via a Web page. As you know, LINQ to SQL queries can perform not only the data selections, but also the data insertion, updating, and deletion. The standard LINQ to SQL queries include:

- Select
- Insert
- Update
- Delete

To perform any of these operations or queries, we need to use entity classes and DataContext, which we discussed in Section 4.6.1, in Chapter 4 to do LINQ to SQL actions in our sample database. We already created a Console Project QueryLINQSQL in that section to illustrate how to use LINQ to SQL to perform data queries, such as data selection, insertion, updating, and deleting, in our sample database CSE_DEPT.mdf. However, in this section, we want to create a Web-based project SQLWebLINQ by adding a graphic user interface to perform the data selection, and data insertion, and data updating and deleting actions in our sample database CSE_DEPT.mdf using the LINQ to SQL query via Web pages. Now let's perform the following steps to create our new project SQLWebLINQ:

- 1. Create a new Visual C# Web-based project and name it SQLWebLINQ.
- 2. Create a new Web form page with (1) five button controls: Select, Insert, Update, Delete, and Exit; (2) eight TextBox controls, (3) one DropDownList control, and (4) one Image Box control.
- 3. Add a System.Data.Linq reference to this new project by right-clicking on our new project from the Solution Explorer window, selecting the Add Reference item and scroll down the list, and selecting the item System.Data.Linq from the list and clicking on the OK button.
- 4. Add the following directives at the top of the Faculty page file:
  - a. Using System.Data.Linq;
  - b. Using System.Data.Linq.Mapping;
- 5. Follow the steps listed in Section 4.6.1 in Chapter 4 to create entity classes using the Object Relational Designer. The database used in this project is CSE_DEPT.mdf, and it is located at the folder C:\database\SQLServer. Open the Server Explorer window and add this database by right-clicking on the Data Connections item and select Add Connection if it has not been added into our project.
- 6. We need to create five entity classes, and each of them is associated with a data table in our sample database. Drag each table from the Server Explorer window and place it on the Object Relational Designer canvas. The mapping file's name is CSE_DEPT.dbml. Make sure that you enter this name into the Name box in the Object Relational Designer.

Now let's begin the coding process for this project. Since we need to use the Select button Click method to validate our data insertion and data updating and deleting actions, we need to divide our coding process into the following four parts:

- 1. Create a new object of the DataContext class and do some initializing coding.
- 2. Develop the codes for the Select button's Click method to retrieve the selected faculty information using the LINQ to SQL query.
- 3. Develop the codes for the Insert button's Click method to insert new faculty member using the LINQ to SQL query.
- 4. Develop the codes for the Update button's Click method to update the selected faculty member using the LINQ to SQL query.
- 5. Develop the codes for the Delete button's Click method to delete the selected faculty member using the LINQ to SQL query.

Before we can start the coding process, first let's create a new Web form page as our graphic user interface to perform those data actions.

## 8.6.1 Create New Web Form Page

In the newly created Web site project SQLWebLINQ, click on the View Designer button to open the default Web page, Default.aspx, and add the components listed in Table 8.11 into this Web page. Your finished Web page should match the one shown in Figure 8.50.

## Table 8.11 Controls on the Faculty Web Page

| Type | ID | Text | TabIndex | BackColor | Font |
|---|---|---|---|---|---|
| Label | Label1 | CSE DEPT Faculty Page | 0 | | Bold/Large |
| Image | PhotoBox | | 22 | | |
| Label | Label2 | Faculty Photo | 1 | | Bold/Smaller |
| TextBox | txtPhoto | | 2 | | |
| Label | Label3 | Faculty Name | 3 | | Bold/Smaller |
| DropDownList | ComboName | | 4 | | |
| Label | Label3 | Faculty ID | 5 | | Bold/Smaller |
| TextBox | txtID | | 6 | | |
| Label | Label4 | Name | 7 | | Bold/Smaller |
| TextBox | txtName | | 8 | | |
| Label | Label5 | Title | 9 | | Bold/Smaller |
| TextBox | txtTitle | | 10 | | |
| Label | Label6 | Office | 11 | | Bold/Smaller |
| TextBox | txtOffice | | 12 | | |
| Label | Label7 | Phone | 13 | | Bold/Smaller |
| TextBox | txtPhone | | 14 | | |
| Label | Label8 | College | 15 | | Bold/Smaller |
| TextBox | txtCollege | | 16 | | |
| Label | Label9 | Email | 17 | | Bold/Smaller |
| TextBox | txtEmail | | 18 | | |
| Button | cmdSelect | Select | 19 | | Bold/Smaller |
| Button | cmdInsert | Insert | 20 | | Bold/Smaller |
| Button | cmdUpdate | Update | 21 | | Bold/Smaller |
| Button | cmdDelete | Delete | 22 | | Bold/Smaller |
| Button | cmdExit | Exit | 23 | | Bold/Smaller |

A key point in developing this Web page is that you have to set most controls’ Position property to Absolute using the FormatPosition menu item after you finish dragging each control from the Tool box window and placing it on the Web form page. These controls include all TextBoxes, DropDownList, Image control, and button controls. You also need to set the line-height size in the StyleBlock property to 5 px for this Web page to align each label to make them vertically equal.

Another point is that you should not use the Copy/Paste menu items to create those buttons. Instead, you need to create those buttons one by one by dragging each of them from the Toolbox window and placing them on this page. Otherwise, the relationship between each button and its event method may be missed.

Finally, you need to set the Font size of the Text property of all label controls to smaller using the FormatFont menu item. Now let's start our coding process.

## 8.6.2 Create New Object of DataContext Class

We need to create this new object of the DataContext class since we need to use this object to connect to our sample database to perform data queries. We have connected
