
![](img/bf92d391bea708e23aaa0fb3cdafba5b_391_0.png)

FIGURE 7.5: Results from LINQ Query Displayed on Smart-Device Screen

the new class and that object was placed into a new collection, which in turn was converted into a System.Collections.Generic.List object and bound to the combo box.

Like anything related to programming, the placement of parentheses is critical. Had the parenthesis that appeared just before ToList appeared after it, the statement would not have compiled. The steps involved in the creation of the new collection of new objects had to be specified in its entirety before that collection could be converted into a List.

Another point must be made regarding the ToList operator; namely that it exists in this LINQ statement to satisfy a DataSource need, not a LINQ need. That is, the Select operator generates a collection that implements IEnumerable. If an enumerable collection were all that we needed, ToList would not have been part of the statement. But a ComboBox DataSource requires a collection that implements IList, not IEnumerable, thus the need for the final step of converting an enumerable collection into a listable collection.

We also sorted the rows, not within the data table but for output. Some developers might say, “No big deal. Arrays and many collection classes have always been able to sort the objects contained within them.” This is true, but there is a huge difference between that kind of sorting and LINQ sorting. Previous sets sorting required that the determination of the fields to be used for the comparison be made by the objects being sorted or by a third, supporting object and that those objects implement the IComparer or IComparable interface. In LINQ sorting, we specify the sort criteria in the statement itself; criteria that, as we mentioned earlier in the chapter, can be defined and modified at runtime.

Had we wanted to sort on the concatenated field that we generated within the execution of the statement, we would have done the sort after the select, as shown in the example code in Listing 7.6. In this example, the Text property of the on-the-fly defined class, the anonymous class as it is known, is used as the sort key.

## LISTING 7.6: Sorting Anonymous Objects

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
        + " - ".PadRight(9).Substring(0, 9)
        + sorted.OrderDate.ToString("dd-MMM-yy")
    })
    .OrderBy(item => item.Text)
).ToList();
```

One comment about these anonymous classes that LINQ statements generate for you: They are truly anonymous. If you set a break point and drill down into the bound object, you'll see that objects within it are objects of a certain structure but not of any name. This means that no object of another class can be cast as an object of an anonymous type.

It also means that it is sometimes impossible to use LINQ's Union method with anonymous classes. Since Union can be used only to connect two sets of the same class, and since Union cannot base that determination on class name when anonymous classes are involved, it must examine the metadata of the two anonymous classes that are to be Unioned and ascertain that they match perfectly.

The authors have occasionally been surprised at what they could and could not Union. For instance, the form that is displayed before FormEmployee, FormStart, also has a combo box. It is used to display a list of employee IDs. Just to experiment, we decided to use a Union and to place an additional entry at the start of the list, an entry containing the following instruction to the user: “Select your Employee No.” You must use Union in this scenario because you cannot add any entries to a combo box after it has been data-bound. You must merge the additional entries into the set before data binding. The code, which appears in Listing 7.7, works just fine, producing the result shown in Figure 7.6. When we tried to add the same user instruction to the top of the combo box in FormEmployee, using the same Union clause to do so, it failed. However, if we Unioned the user instruction to the end of this list, by swapping the two sides of the Union, the code succeeded.

## Listing 7.7: Unioning Two Lists

```
private List<string> topOfList =
    new List<string>()
    (new string[] { "<Select your Employee No>" });
private List<int> EmployeeIDs =
    new List<int>()
    new int[]{ 1, 2, 3, 4, 5, 6, 7, 8, 9 });
cbxEmployeeID.DisplayMember = "Text";
cbxEmployeeID.ValueMember = "ID";
cbxEmployeeID.DataSource =
(
    {
    topOfList
    .Select(instruction =>
    new
    {
    Id = 0,
    Text = instruction
    }))
.Union(
    (
    EmployeeIDs
    .Select(item =>
    new
    {
    Id = item,
    Text = item.ToString()
    }))
)
.ToList();
```

The moral of the story is that we should expect that one anonymous class would be different from another anonymous class and that any attempt to cast from one type to another, however implicit it may be, may fail regardless of how similar their definitions may appear.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_394_0.png)

As we just saw, in our LINQ to Datasets application, we use LINQ to extract data from our data set tables, transform it, and bind it to controls. Regarding the non-LINQ functionality of our application, the DataSet class was a great help. As we mentioned in Chapter 6, the data set allows us to persist application data to local storage through its ReadXML and WriteXML methods; and it assists us in delivering changes back to the remote database by providing the data adapter’s Update method, a method that relies on the DataRow class’s change tracking and primary key capabilities to build the necessary data modification statements.

What data sets do not provide is a central location for business logic. We cannot make the data set validate user input, for there is no way to tell a data set that “WA state driver’s license numbers must be one letter, followed by six letters or “s, followed by three digits, followed by two letters” or “No one is allowed to have more than four books checked out of this lending library at a time.”

Providing a central location for business logic is a job for business objects. Who better to validate customer ID than the Customer class itself? Who better to specify the calculation of an order’s net value than the Order class? So, let us transition our application to use business objects, for doing so will provide us with a way to illustrate the use of LINQ to Objects.

### 7.2.2 LINQ to Objects

To cover LINQ to Objects, we will modify the sample application. The new version will

- 1. Still use ADO.NET classes to retrieve data from a SQL Server database
- 2. Convert the retrieved data into business objects of our own class design; classes that could be ported without change to a Web or desktop version of the application
- 3. Use LINQ to Objects, both (1) in the binding of data between our business objects and our UI controls and (2) in the definition of our business objects
- 4. Place all business objects within a single application data object
- 5. Use XML serialization to persist the application data object to the device’s object store
- 6. Provide data validation within our business objects
- 7. Provide change tracking within our business objects
- 8. Upload changes to the SQL Server database by examining the business objects

In the end, we will be using LINQ to Objects for data binding, for property definitions, and to help with XML serialization.

Figure 7.7 shows the schematic diagram for this version of the application.

If you think this version of the application will require more code than the previous version, you are correct; in fact, it will require significantly more code. This is why there will be a third version later in this chapter, one that attempts to combine the best aspects of the first two in the least amount

## Application Diagram

![](img/bf92d391bea708e23aaa0fb3cdafba5b_395_0.png)

Figure 7.7: Sample Application Diagram: LINQ to Objects
