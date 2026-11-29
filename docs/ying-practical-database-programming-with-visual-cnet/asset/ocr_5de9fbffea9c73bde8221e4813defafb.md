Before you can begin querying a typed DataSet, you must generate the class by using the DataSet Designer in Visual Studio 2008.

In this section, we show readers how to use LINQ to DataSet to query a typed DataSet. In fact, it is very easy to perform this kind of query as long as a typed DataSet has been created. There are two ways to create a typed DataSet: using the Data Source Configuration Wizard or using the DataSet Designer. Both belong to the Design Tools and Wizards provided by Visual Studio.NET 2008.

We will use the second method, DataSet Designer, to create a typed DataSet. The database we will use is our sample database CSE_DEPT.accdb developed in Microsoft Access 2007.

Create a new C# console project and name it TypedDataSetLINQ. Now let's first create our typed DataSet. On the opened new project, right-click on our new project from the Solution Explorer window, Select the AddNew Item from the pop-up menu to open the Add New Item dialog box, which is shown in Figure 4.35.

Click on the DataSet from the Template list and enter CSE_DEPTDataSet.xsd into the Name box as the name for this DataSet. Click on the Add button to add this DataSet into our project. Your finished Add New Item dialog box should match the one shown in Figure 4.35.

Next we need to select our data source for our new DataSet. Open the Server Explorer window and right-click on the first folder Data Connections if you have not connected any data source. Then click on the Add Connection item from the pop-up menu, and the Add Connection dialog box appears, which is shown in Figure 4.36a.

Make sure that the Data source box contains Microsoft Access Database File and click on the Browse button to locate the folder in which our sample database file CSE_DEPT.accdb is located. In this application, it is C:\database\Access. Browse to this folder and select our sample database file CSE_DEPT.accdb and click the Open button. Your finished Add Connection dialog box should match the one that is shown in Figure 4.36a.

You can click on the Test Connection button to test this connection. Click on the OK button to finish this process if the connection test is successful.

![](bbox=[0.1, 0.64, 0.8, 0.91])

Figure 4.35 Opened Add New Item dialog box.