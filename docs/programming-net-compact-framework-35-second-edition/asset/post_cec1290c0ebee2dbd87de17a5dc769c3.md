
internal static string
regexpCustomerID = @"^[^-(A-Z]{5})$";
regexpUserName =
@"^[a-zA-Z]+(([ \\_\\.\\-]?[a-zA-Z0-9])?[a-zA-Z0-9])*$";

We are indebted to www.RegExpLib.com and one of its contributors, Hayk A, for providing the source of these expressions. Setting a read-write property value is now a matter of calling the appropriate helper routine, as illustrated by the code excerpt from the Order class shown in Listing 7.11.

## LISTING 7.11: Calling Our Helper Routine to Set CustomerID Values

```
private string _CustomerID, _originalCustomerID;
public string CustomerID
{
    get
    {
        return _CustomerID;
    }
    set
    {
        OrderEntryData.SetStringProperty("CustomerID",
            value.Trim(),
            OrderEntryData.regexpCustomerID,
            ref this._CustomerID,
            ref this._originalCustomerID,
            ref this.objectState);
    }
}

private DateTime _OrderDate, _originalOrderDate;
public DateTime OrderDate
{
    get
    {
        return _OrderDate;
    }
    set
    {
        OrderEntryData.SetValueProperty("OrderDate",
            value,
            DateTime.Today.AddYears(-20),
            DateTime.Today,
            ref this._OrderDate,
            ref this._originalOrderDate,
            ref this.objectState);
    }
}
}
```

We suggest you keep two things in mind regarding property value validation. First, data that is pulled from the database will be validated as the objects containing that data are created, and that data might be able to pass validation. For instance, our allowable OrderDate range might seem a little generous, but the Northwind database is well more than ten years old with many of its orders dating back to the mid-1990s. Those orders must successfully download into our application, hence the resulting looseness of our validation criteria. If different validation rules are to apply for new data vis-à-vis downloaded data, the validation rule will need the ability to differentiate between the two.

Second, few things make a developer feel more foolish than providing a default value that fails validation. It’s an easy mistake to make, such as requiring a transaction amount to be a positive measurable amount and then supplying a default value of $0.00.

## 7.2.3.2 Read-Only Properties

Our second set of properties, the read-only properties, provides references to related objects and calculated values. For instance, Order.NetValue uses LINQ to iterate through the Details dictionary, selecting the details of a specific order and returning the sum of their values, whereas Order.parentCustomer returns a reference to the order’s customer object, an object that is located in the Customers dictionary within our application data object. Customer.Orders returns not a single reference but rather a List of all of the customer’s order objects from the Orders dictionary, using LINQ to do so.

Remember from an earlier discussion that our business objects do not store references to other objects, for doing so would lead to unserializable objects. Rather, they use the object’s primary key and foreign key value properties, such as CustomerId, to obtain the related object references from the Dictionary.

The Order class has four read-only properties: parentEmployee, parentCustomer, Details, and NetValue. Listing 7.12 shows the three that are related to exposing object references.

## LISTING 7.12: Accessors for Three Read-Only Properties

```
[XmlIgnore()]
public Customer parentCustomer
{
    get
    {
        return
    OrderEntryData.Current.Customers[this.CustomerID];
    }
}
[XmlIgnore()]
public Employee parentEmployee
{
    get
    {
        return
        OrderEntryData.Current.Employees[this.EmployeeID];
    }
}
[XmlIgnore()]
public List<Detail> Details
{
    get
    {
        return
        (OrderEntryData.Current.Details
        .Where(detail =>
        OrderEntryData.IsActive(detail.objectState))
        .Where(detail =>
        detail.OrderID == this.OrderID)
        .ToList();
    }
}
```

Again, a comment on alternative syntax: If you prefer the query expression syntax, you could write the Details' get accessor as shown here:

```
return (from d in OrderEntryData.Current.Details
where OrderEntryData.IsActive(d.objectState) &&
d.OrderID == this.OrderID
select d)
.ToList();
```

The XmlIgnore attribute that is applied to each property is necessary to prevent the property from serializing. We want our object's read-write properties to serialize, for they contain actual data. But our read-only reference-exposing properties are, as mentioned earlier, circular in nature. XML-serializing them is something that we must avoid.

The two parent... properties are so simple that they do not need any LINQ code. The LINQ code in the Details property accesses the Details dictionary in the application data object, retrieving all active details for this order.

LINQ code is also used in calculating the read-only NetValue property of the order, summing the net values of the order's details and returning the total, as shown here:

```
return
    this.Details
        .Where(od => (OrderEntryData.IsActive(od.objectState)))
        .Sum(detail => detail.NetValue);
```

Note that this is an example of a LINQ expression that returns a single value, not a collection of objects.

Properties comprise most of the code contained within our business objects, with a few constructors and default value literals (neither of which require any LINQ code) thrown in.

LINQ also appears in our UI code. The most complex LINQ statement in our application was the one, presented at the start of this section and repeated in Listing 7.13, that displays information in a combo box. It is nearly identical to the one used in the LINQ to Datasets example except that it accesses a dictionary rather than a data table and uses a where clause to filter out any inactive orders.

## Listing 7.13: LINQ in Support of User Interface Code

```
cbxOrders.DisplayMember = "Text";
cbxOrders.ValueMember = "Id";
cbxOrders.DataSource =
    (
        employee.Orders
        .Where(od =>
            (OrderEntryData.IsActive(od.objectState)))
        .OrderBy(active =>
            active.activeCustomer.CompanyName)
        .ThenByDescending(active => active.NetValue)
        .ThenByDescending(active => active.OrderDate)
        .Select(sorted =>
            new
            {
                Id = sorted.OrderID,
                Text =
                    sorted.parentCustomer.CustomerID
                    + " - "
                    + sorted.NetValue.ToString("c")
                    .PadLeft(9).Substring(0, 9)
                    + " - "
                    + sorted.OrderDate
                    .ToString("dd-MMM-yy")
            }
    )
    )
    .ToList();
```

The code, in summary, does the following:

- 1. Extracts all the active orders from the Orders read-only property of the Employee object
- 2. Sorts them into descending order date within descending net value within customer sequence
- 3. Converts each order into an object of an anonymous class containing
  - a. An order ID property named Id
  - b. A new property, named Text, that is the concatenation of the customer ID / net value / order date property
- 4. Converts that collection into a List
- 5. Assigns that List to the data source property of a ComboBox, specifying that the Id property of the newly created objects will be treated as the key value, and that the Text property value will be displayed in the ComboBox

The results of this code are shown in Figure 7.10. As we would expect, it looks identical to Figure 7.5, for although we are using LINQ against a generic collection instead of a data table, the LINQ expression is essentially the same.

![](img/2f1aa64dd495785f02701c4a6de4cd61_410_0.png)

Figure 7.10: Display of LINQ Assembled Data

As before, had we wanted to sort on a property of the newly created anonymous objects, such as the Id or Text property, our sort would need to occur after the anonymous objects were constructed, and the code would have resembled the code shown in Listing 7.14.

## LISTING 7.14: Sorting on Anonymous Objects

```
cbxOrders.DataSource =
(Program.appData.Employees[testEmployeeID].Orders
.Where(order =>
(OrderEntryData.IsActive(order.objectState)))
.Select(sorted =>
new
{
Id = sorted.OrderID,
Text = sorted.parentCustomer.CustomerID
+ " - "
+ sorted.NetValue.ToString("c")
.PadRight(9).Substring(0, 9)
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
