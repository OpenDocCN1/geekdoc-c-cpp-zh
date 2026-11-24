```
new Customer{ FirstName = "John", LastName="Peoples", Age = 37},
new Customer{ FirstName = "Toni", LastName="Poe", Age = 29},
new Customer{ FirstName = "Jeff", LastName="Price", Age = 74}
};
Console.WriteLine(
"Count:{0}\\tAverage age:{1}\\tLowest:{2}\\tHighest:{3}",
customers.Count(), customers.Average(cust => cust.Age),
customers.Min(cust => cust.Age), customers.Max(cust => cust.Age));
```

# Grouping Data

You can perform aggregate calculations directly against an enumerable collection, but you may often want to calculate an aggregate value for different groups of data; for example, you may want to determine how many customers are inside specific age ranges. You can divide an enumerable collection into groups by using the **GroupBy** extension method. The **GroupBy** method expects a delegate that indicates how to group the data; the delegated method returns a selector, and all of the items that have the same value for this selector are placed in the same group. You can then perform the aggregate methods over each group.

The value that the **GroupBy** method returns is an enumerable collection of objects that implement the **IGrouping** interface. The **IGrouping** interface represents a collection of items that have a common key value, and you can access this key by using the **Key** property.

The following code example uses the **GroupBy** method to split customers into groups that are determined by their age. The example then displays the total number of customers in each group and the selector that identifies the group. Note that the value of the selector is available through the **Key** property of the group. The code example orders the groups by using this key and also displays the key as part of the output.

```
var customersGroupedByAgeRange = customers.GroupBy(cust =>
{
if (cust.Age < 20)
return "age < 20";

if (cust.Age >= 20 && cust.Age < 40)
return "age >= 20 and < 40";

if (cust.Age >= 40 && cust.Age < 60)
return "age >= 40 and < 60";
if (cust.Age >= 60)
return "age >= 60";

return "Error";
```