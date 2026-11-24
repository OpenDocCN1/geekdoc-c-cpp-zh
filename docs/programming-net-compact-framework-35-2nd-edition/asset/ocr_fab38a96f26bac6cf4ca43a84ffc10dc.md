![](bbox=[0.306, 0.063, 0.646, 0.192])

# FIGURE 6.25: The Resulting DataTable and Its TableAdapter

Employee table. Note that Visual Studio has detected the presence of a primary key constraint in the database table and has included that constraint in the definition of the data table.

We'll define four more data tables but show the dialogs for only one of them, as the one aspect left to be illustrated is relationships. When we complete the definition of the first of our four remaining data tables, the Orders data table, Visual Studio detects a foreign key relationship between Employees and Orders and adds it to the typed data set, as shown in Figure 6.26.

We add three more table adapters, generating three more data tables and their respective data adapters, and arrive at the typed data set shown in Figure 6.27: a data set that we will use in this sample and again in Chapter 7.

The code for our typed data set class, written by Visual Studio, is in the SalesData.Designer.cs file, which appears in the Solution Explorer when you expand the SalesData.xsd file icon. It contains the code that exposes the data tables as properties of the data set; routines for navigating relationships, such as ourEmployeeRow.GetOrdersRows(); routines for

![](bbox=[0.28, 0.673, 0.67, 0.893])

# FIGURE 6.26: Two DataTables and Their DataRelation