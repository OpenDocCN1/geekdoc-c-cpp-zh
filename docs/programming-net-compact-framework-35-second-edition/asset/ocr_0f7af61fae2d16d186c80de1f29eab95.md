As before, had we wanted to sort on a property of the newly created anonymous objects, such as the Id or Text property, our sort would need to occur after the anonymous objects were constructed, and the code would have resembled the code shown in Listing 7.14.

# LISTING 7.14: Sorting on Anonymous Objects

```
cbxOrders.DataSource =
(Program.appData.Employees[testEmployeeID].Orders
.Where(order =>
(DataOrderEntry.IsActive(order.objectState)))
.Select(sorted =>
new
{
Id = sorted.OrderID,
Text = sorted.parentCustomer.CustomerID
+ " - "
+ sorted.NetValue.ToString("c")
+ ".PadRight(9).Substring(0, 9)
+ " - "
+ sorted.OrderDate.ToString("dd-MMM-yy")
})
.OrderBy(item => item.Text)
.ToList();
```

It is interesting to note that the source collection for the LINQ queries shown in Listings 7.13 and 7.14, the Employee object’s Orders property, is itself a LINQ expression. In that regard, it is similar to the Order object’s Details property shown in Listing 7.12. Thus, the code shown in Listing 7.14 is an example of a LINQ expression whose complete definition is divided between two separate C# statements.

Even the code used to submit changes back to the remote database benefits from LINQ, if only slightly. For example, the code that loops through all the orders looking for deleted ones and then sets a parameter value and submits the “execute delete stored procedure” command, goes from

```
foreach (Order order in context.Orders.Values)
{
if (order.objectState == ObjectState.Deleted)
{
cmd.Parameters.AddWithValue("@OrderID",
order.OrderID);
cmd.ExecuteNonQuery();
}
}
```