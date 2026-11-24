

dapt.TableMappings.Add("Table4", "Details");
dapt.Fill(dsEmployee);

When the preceding Fill statement has completed its execution, we have our fully loaded, five-table data set, loaded within a single round trip to the server machine.

With the completion of our discussion of multistatement result sets, we come to the last aspect of data set programming that we will cover in this book, and that is the subject of typed data sets.

## 6.4.7 使用类型化数据集

All the data sets we have worked with thus far have been undefined until runtime. That is, not only are their instances not created until runtime, which is true of any class, but their very structure—what tables constitute the data set, what columns constitute the tables—is not specified until runtime. Yet in several cases that structure was known at design time. The multi-SELECT example that we just saw is such a case. The five tables and their selected columns could be determined by examining the underlying database. In fact, if the stored procedure’s SELECT statements had been specific in their column lists, the resulting data set structure would be even more apparent.

Typed data sets allow us to provide this structure specification at design time; enabling us to define a class that inherits from DataSet and that specifies the structure of our specific data set. Defining the class is quite easy to do. Instead of our writing the entire class, Visual Studio lets us connect to a source database; specify the desired tables, columns, and relationships; and have the class code generated for us. We get the benefits of a strongly typed data set, such as IntelliSense help and structure-specific routines. For instance,

```
OurDataSet.Tables["Products"]
```

becomes

```
OurDataSet.Products
```

And in coding the second line, the moment we enter “OurDataSet.”, the Products table, being a property of the typed data set, shows in the IntelliSense drop-down list.

Typed data sets, like all data sets, can hold data that is retrieved from a data source or data that is created programmatically; but they are most commonly used for holding data that has been retrieved from a database, especially since the underlying database’s structure propagates into the application’s data structure. This common association between databases and typed data sets is the reason why we waited until we covered the System.Data.Data provider classes before beginning our discussion of typed data sets.

To illustrate the benefits of typed data sets we’ll write a simple program, one that retrieves sales data from five different tables, all located in Microsoft’s Northwind sample database.

We start by creating a new C# Smart Device application within Visual Studio. We then go to the Project menu and select Add New Item, giving us the Add New Item dialog shown in Figure 6.22. We specify the name for our typed data set class, SalesData.data, and choose Add.

Note that if we had added the data set by using the Data tab of the Tool-box, we would have created an untyped data set, which is not what we want. We must use the dialog shown in Figure 6.22 to have Visual Studio generate a typed data set class for us.

Visual Studio will add an .xsd file and some .cs files to our project. When we view the .xsd file in the Designer, we are given some choices. We choose to right-click and then pick Add | Table Adapter, and are presented with the first of a series of dialogs that will lead us through the definition of one data table and its associated data adapter, connection, and command objects. Since our data set will contain five data tables, we will pass through this series of dialogs five times.

The first of these dialogs is shown in Figure 6.23 and lets us specify the underlying database. The next few let us write the command that will retrieve the database data into the data table. In our case, with the Designer’s help, we write the command shown in Figure 6.24. We then accept all defaults for the remaining dialogs and arrive at the situation shown in Figure 6.25: a data set that contains one table, a five-column Employee table. Note that Visual Studio has detected the presence of a primary key constraint in the database table and has included that constraint in the definition of the data table.

We'll define four more data tables but show the dialogs for only one of them, as the one aspect left to be illustrated is relationships. When we complete the definition of the first of our four remaining data tables, the Orders data table, Visual Studio detects a foreign key relationship between Employees and Orders and adds it to the typed data set, as shown in Figure 6.26.

We add three more table adapters, generating three more data tables and their respective data adapters, and arrive at the typed data set shown in Figure 6.27: a data set that we will use in this sample and again in Chapter 7.

The code for our typed data set class, written by Visual Studio, is in the SalesData.Designer.cs file, which appears in the Solution Explorer when you expand the SalesData.xsd file icon. It contains the code that exposes the data tables as properties of the data set; routines for navigating relationships, such as ourEmployeeRow.GetOrdersRows(); routines for finding a row given its primary key value, such as ourEmployeeTable.FindByEmployeeId(); and others.

What neither the class itself, nor any other class in the project, contains is code to create an instance of our data set and code to fill that instance with data from the database. That code we must write ourselves. Fortunately, there is sufficient code already in the typed data set class to make our share relatively small and easy to write.

For the moment, we will put all the necessary code required to create and load the data set in the LoadDataset menu item's Click event handler, as shown in Listing 6.19.

### LISTING 6.19: Code to Create and Load a Typed Data Set

```
SalesData dsSales = new SalesData();

EmployeesTableAdapter daptEmployee = new EmployeesTableAdapter();
daptEmployee.Fill(dsSales.Employees);

CustomersTableAdapter daptCustomer = new CustomersTableAdapter();
daptCustomer.Fill(dsSales.Customers);

ProductsTableAdapter daptProduct = new ProductsTableAdapter();
daptProduct.Fill(dsSales.Products);

OrdersTableAdapter daptOrder = new OrdersTableAdapter();
daptOrder.Fill(dsSales.Orders);

Order_DetailsTableAdapter daptDetail = new Order_DetailsTableAdapter();
daptDetail.Fill(dsSales.Order_Details);

dgrdOrders.DataSource =
    dsSales.Employees
    .FindByEmployeeID(1).GetOrdersRows();
```

This code creates a data set containing five empty tables, creates five table adapters and uses them to fill the five tables, and then selects all orders for the employee whose Employee ID is 1 and binds those orders to a data grid, resulting in the display shown in Figure 6.28.

When Visual Studio wrote the code for the data set class, it defined a class for each table adapter, which it placed inside a namespace named SalesDataTableAdapters; that is, the name of the data set suffixed by TableAdapters. That namespace was placed inside the project's default namespace, in our case, TypedDataSet. Thus, the code shown in Listing 6.19 requires the following line at the start of the code file:

```
using TypedDataSet.SalesDataTableAdapters;
```

Now let us consider a small enhancement and more flexibility that will make our data set class more functional and more flexible. The added functionality will be a Load method in the data set class that will pull the data in from the database, allowing us to remove all knowledge of, and dependence upon, the table adapters from the form class's code. The added flexibility will be the option to specify the source database at runtime rather than being bound to the database that was specified at design time. This database designation will

Figure 6.22: Adding a New Typed Data Set

FIGURE 6.23: Specifying the Data Connection

FIGURE 6.24: Coding the Query

FIGURE 6.25: The Resulting DataTable and Its TableAdapter

FIGURE 6.26: Two DataTables and Their DataRelation

FIGURE 6.27: The Five Tables of Application Data

FIGURE 6.28: A Display of One Employee's Orders

![](img/bf92d391bea708e23aaa0fb3cdafba5b_350_0.png)

![](img/bf92d391bea708e23aaa0fb3cdafba5b_351_0.png)

![](img/bf92d391bea708e23aaa0fb3cdafba5b_351_1.png)

![](img/bf92d391bea708e23aaa0fb3cdafba5b_352_0.png)

![](img/bf92d391bea708e23aaa0fb3cdafba5b_352_1.png)

![](img/bf92d391bea708e23aaa0fb3cdafba5b_353_0.png)

![](img/bf92d391bea708e23aaa0fb3cdafba5b_354_0.png)

