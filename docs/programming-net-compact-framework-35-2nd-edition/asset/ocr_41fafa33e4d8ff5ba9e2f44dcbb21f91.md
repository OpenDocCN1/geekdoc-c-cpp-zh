will serve as the identifying key of the item and the text value to be displayed to the user.

Unfortunately, the Orders data table has no single column that we wish to display, for no single column contains all of the information we want the user to see. We want to display a composite of fields to the user. This is a common need. How many times has a developer needed to display a drop-down list listing people from a table that had a FirstName and LastName column but no FullName column—or in this case, the need to combine customer ID, order date, and net value into the list?

Thanks to LINQ—with the help of Visual Studio’s IntelliSense—we write the code shown in Listing 7.5 to bind rows from the Orders data table to the combo box. The result appears in Figure 7.5.

# LISTING 7.5: Client-Side User Interface Code

```
cbxOrders.DisplayMember = "Text";
cbxOrders.ValueMember = "Id";
cbxOrders.DataSource =
(
    employee.Orders
    .OrderBy(order => order.parentCustomer.CompanyName)
    .ThenByDescending(order => order.NetValue)
    .ThenByDescending(order => order.OrderDate)
    .Select(sorted =>
    new
    {
    Id = sorted.OrderID,
    Text = sorted.parentCustomer.CustomerID
    + " - "
    + sorted.NetValue.ToString("c")
    + " - " .PadLeft(9).Substring(0, 9)
    + sorted.OrderDate
    .ToString("dd-MMM-yy")
    }
    })
.ToList();
```

Again, we remind readers that an alternative syntax, the query expression syntax, was shown in Listing 7.2.

In the code, in one statement, we produced a sorted list of objects from a data table, objects of a class that did not exist when the statement began. We defined that class, a class containing Id and Text properties, within the statement itself. Every row in the data table was used to create an object of