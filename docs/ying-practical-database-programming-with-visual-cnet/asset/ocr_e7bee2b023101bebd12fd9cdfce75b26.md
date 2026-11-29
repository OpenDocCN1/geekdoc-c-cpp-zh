using the stored procedures. Recall that we did not discuss this for the Microsoft Access database in Section 6.2 since the Microsoft Access database does not allow users to use stored procedures to access it using the Visual Studio.NET design tools and wizards such as the TableAdapter Query Configuration Wizard and Query Builder. However, for the SQL Server database, it does allow users to use stored procedures to access it to perform different data actions.

# 6.3.9 Insert Data into Database Using Stored Procedures

In this section, we want to discuss how to insert new records into the database using the stored procedures. To make it simple, we still use the Course and the Insert Course Form windows to show readers how to insert a new course record into the Course table in the database using the stored procedure. To do that, first we need to create a stored procedure named InsertCourseSP under the Course table using the TableAdapter Query Configuration Wizard, and then we need to make little modifications to the coding of the Insert button's Click method and the coding for the constructor of the Insert Course Form. The modifications include the following steps:

+   1. Open the constructor of the Insert Course Form window and add one more item “Stored Procedure” into the combobox ComboMethod to allow users to select this method to perform the data insertion.
+   
+   2. In the Insert button’s Click method, change the else clause to the else if clause for the if clause for the if block to allow users to select the second method, TableAdapter.Update(), and add one more else clause for the third method, “Stored Procedure”, to allow users to select this method.
+   
+   3. In the Insert button’s Click method, add the associated codes to call the built stored procedure to perform the data insertion.

Let's first create a stored procedure under the Course table using the TableAdapter Query Configuration Wizard.

# 6.3.9.1 Create Stored Procedure Using TableAdapter Query Configuration Wizard

Open the Data Source window by clicking the Data|Show Data Sources menu item, and then right-click on any location inside the Data Source window and select the Edit the DataSet with Designer Item from the pop-up menu to open this window. Right-click on the last item from the Course table and select the Add Query item from the pop-up menu to open the TableAdapter Query Configuration Wizard. Check the Create new stored procedure radio button since we want to create a new stored procedure to do the data insertion, and click on the Next button to go to the next window. Check the INSERT radio button and click on Next to continue. Click on the Query Builder button on the opened window since we need to build a new query. The opened Query Builder dialog box is shown in Figure 6.38.

You may note that the order of the inserted columns in this stored procedure is different from the order of columns in the InsertCourse() query function we built in Figure 6.30. Of course, you can modify this order to make it identical with the order in the