![](bbox=[0.255, 0.065, 0.745, 0.335])

FIGURE 6.27: The Five Tables of Application Data

finding a row given its primary key value, such as ourEmployeeTable.FindByEmployeeId(); and others.

What neither the class itself, nor any other class in the project, contains is code to create an instance of our data set and code to fill that instance with data from the database. That code we must write ourselves. Fortunately, there is sufficient code already in the typed data set class to make our share relatively small and easy to write.

For the moment, we will put all the necessary code required to create and load the data set in the LoadDataset menu item's Click event handler, as shown in Listing 6.19.

# LISTING 6.19: Code to Create and Load a Typed Data Set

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

Order_DetailsTableAdapter daptDetail =
```