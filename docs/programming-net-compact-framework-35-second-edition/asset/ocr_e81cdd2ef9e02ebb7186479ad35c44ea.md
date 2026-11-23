```
New Order_DetailsTableAdapter();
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

Now let us consider a small enhancement that will make our data set class more functional and more flexible. The added functionality will be a Load method in the data set class that will pull the data in from the database, allowing us to remove all knowledge of, and dependence upon, the table adapters from the form class's code. The added flexibility will be the option to specify the source database at runtime rather than being bound to the database that was specified at design time. This database designation will

![](bbox=[0.395, 0.645, 0.605, 0.885])

Figure 6.28: A Display of One Employee's Orders