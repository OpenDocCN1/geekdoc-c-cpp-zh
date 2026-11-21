Note If you are using Visual C# 2010 Express Edition, you can specify the location for saving your project when you click Save Suppliers on the File menu.

+   3. In Solution Explorer, right-click the Suppliers project, point to Add, and then click New Item.

+   4. In the Add New Item – Suppliers dialog box, in the left pane expand Visual C# if it is not already expanded. In the middle pane, scroll down and click the ADO.NET Entity Data Model template, type Northwind.edmx in the Name box, and then click Add.
+   
+   The Entity Data Model Wizard dialog box appears. You can use this window to specify the tables in the Northwind database for which you want to create entity classes, select the columns that you want to include, and define the relationships between them.

+   5. In the Entity Data Model Wizard dialog box, choose Generate from database and then click Next.
+   
+   The Entity Data Model Wizard requires you to configure a connection to a database, and the Choose Your Data Connection page appears.

+   6. If you are using Visual Studio 2010 Standard Edition or Visual Studio 2010 Professional Edition, perform the following tasks:

+   6.1. Click New Connection.
+   
+   If the Choose Data Source dialog box appears, in the Data source list box, click Microsoft SQL Server. In the Data provider drop-down list box, select .NET Framework Data Provider for SQL Server if it is not already selected and then click Continue.

Note If you have already created database connections previously, this dialog box might not appear and the Connection Properties dialog box will be displayed. In this case, click the Change button adjacent to the Data source text box. The Change Data Source dialog box appears, which is the same as the Choose Data Source dialog box except that the Continue button has the legend OK instead.

+   6.2. In the Connection Properties dialog box, in the Server name combo box type .\SQLExpress. In the Log on to the server section of the dialog box, choose the Use Windows Authentication radio button. In the Connect to a database section of the dialog box, in the Select or enter a database name combo box type Northwind, and then click OK.