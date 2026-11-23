Had we wanted to sort on the concatenated field that we generated within the execution of the statement, we would have done the sort after the select, as shown in the example code in Listing7.6. In this example, the Text property of the on-the-fly defined class, the anonymous class as it is known, is used as the sort key.

# LISTING 7.6: Sorting Anonymous Objects

```
cboxOrders.DataSource =
(
    employee.Orders
    .Select(sorted =>
    new
    {
        Id = sorted.OrderID,
        Text = sorted.parentCustomer.CustomerID
        + " - "
        + sorted.NetValue.ToString("c")
        + " - "
        + PadRight(9).Substring(0, 9)
        + sorted.OrderDate.ToString("dd-MMM-yy")
    })
    .OrderBy(item => item.Text)
).ToList();
```

One comment about these anonymous classes that LINQ statements generate for you: They are truly anonymous. If you set a break point and drill down into the bound object, you'll see that objects within it are objects of a certain structure but not of any name. This means that no object of another class can be cast as an object of an anonymous type.

It also means that it is sometimes impossible to use LINQ's Union method with anonymous classes. Since Union can be used only to connect two sets of the same class, and since Union cannot base that determination on class name when anonymous classes are involved, it must examine the metadata of the two anonymous classes that are to be Unioned and ascertain that they match perfectly.

The authors have occasionally been surprised at what they could and could not Union. For instance, the form that is displayed before FormEmployee, FormStart, also has a combo box. It is used to display a list of employee IDs. Just to experiment, we decided to use a Union and to place an additional entry at the start of the list, an entry containing the following instruction to the user: “Select your Employee No”. You must use Union in this scenario because you cannot add any entries to a combo box after it has been data-bound. You must merge the additional entries into the set