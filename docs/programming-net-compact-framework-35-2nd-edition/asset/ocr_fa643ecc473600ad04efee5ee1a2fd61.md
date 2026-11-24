Typed data sets, like all data sets, call hold data that is retrieved from a data source or data that is created programmatically; but they are most commonly used for holding data that has been retrieved from a database, especially since the underlying database’s structure propagates into the application’s data structure. This common association between databases and typed data sets is the reason why we waited until we covered the System.Data.Data provider classes before beginning our discussion of typed data sets.

To illustrate the benefits of typed data sets we’ll write a simple program, one that retrieves sales data from five different tables, all located in Microsoft’s Northwind sample database.

We start by creating a new C# Smart Device application within Visual Studio. We then go to the Product menu and select Add New Item, giving us the Add New Item dialog shown in Figure 6.22. We specify the name for our typed data set class, SalesData.data, and choose Add.

Note that if we had added the data set by using the Data tab of the Tool-box, we would have created an untyped data set, which is not what we want. We must use the dialog shown in Figure 6.22 to have Visual Studio generate a typed data set class for us.

Visual Studio will add an .xsd file and some .cs files to our project. When we view the .xsd file in the Designer, we are given some choices. We choose to right-click and then pick Add | Table Adapter, and are presented with the first of a series of dialogs that will lead us through the definition of one

![](bbox=[0.22, 0.58, 0.76, 0.88])

Figure 6.22: Adding a New Typed Data Set