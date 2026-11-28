+   Step 1: Start Visual Studio. Create a new Windows Forms Application project named Product Queries.

+   Step 2: Change the Form1 form's Text property to Product Queries.

+   Step 3: Perform the following steps to connect the application to the ProductDB.mdf database and select the Product table for the dataset:
+   • From the Project menu, select Add New Data Source....
+   • Select Database and click Next >.
+   • Select Dataset and click Next >.
+   • Click New Connection....
+   • In the Add Connection window, make sure Microsoft SQL Server Database File (SqlClient) is the selected data source.
+   • In the Add Connection window, click Browse and go to the Chap11 folder in the Student Sample Programs. Select the ProductDB.mdf file. Click OK.
+   • Click Next >, and when asked if you want to copy the file to the project, click Yes.
+   • Click Next >.
+   • Select the Product table as the database object, and change the name of the dataset to ProductDataSet. Click Finish.

> NOTE: This is the same procedure that you performed in Steps 3–11 in Tutorial 11-3. If you want more detailed guidance, go back to that tutorial to see the actual screens.

+   Step 4: Open the Data Sources window and drag a DataGridView control onto the form, bound to the Product table. After creating the DataGridView control, adjust the size of the form and the control, as shown in Figure 11-74.

# Figure 11-74 The application's form

![](bbox=[0.36, 0.6, 0.77, 0.84])

+   Step 5: Now you add the first query, which sorts the data in the dataset by price. In the Solution Explorer, double-click the ProduceDataSet.xsd entry. This opens the dataset schema description. Right-click the area that reads ProductTableAdapter. As shown in Figure 11-75, select Add, and then click Query...