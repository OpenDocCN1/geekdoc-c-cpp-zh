
You use the where operator to filter data. The following example shows how to return the names of the companies based in the United States from the addresses array:

```
var usCompanies = from a in addresses
where String.Equals(a.Country, "United States")
select a.CompanyName;
```

To order data, use the orderby operator, like this:

```
var companyNames = from a in addresses
orderby a.CompanyName
select a.CompanyName;
```

You can group data by using the group operator:

```
var companiesGroupedByCountry = from a in addresses
group a by a.Country;
```

Notice that, as with the earlier example showing how to group data, you do not provide the select operator, and you can iterate through the results by using exactly the same code as the earlier example, like this:

```
foreach (var companiesPerCountry in companiesGroupedByCountry)
{
 Console.WriteLine("Country: {0}\t{1} companies",
 companiesPerCountry.Key, companiesPerCountry.Count());
 foreach (var companies in companiesPerCountry)
 {
 Console.WriteLine("\t{0}", companies.CompanyName);
 }
}
```

You can invoke the summary functions, such as Count, over the collection returned by an enumerable collection, like this:

```
int numberOfCompanies = (from a in addresses
select a.CompanyName).Count();
```

Notice that you wrap the expression in parentheses. If you want to ignore duplicate values, use the Distinct method, like this:

```
int numberOfCountries = (from a in addresses
select a.Country).Distinct().Count();
```

Tip In many cases, you probably want to count just the number of rows in a collection rather than the number of values in a field across all the rows in the collection. In this case, you can invoke the Count method directly over the original collection, like this:

```
int numberOfCompanies = addresses.Count();
```

You can use the join operator to combine two collections across a common key. The following example shows the query returning customers and addresses over the CompanyName column in each collection, this time rephrased using the join operator. You use the on clause with the equals operator to specify how the two collections are related. (LINQ currently supports equi-joins only.)

```
var citiesAndCustomers = from a in addresses
join c in customers
on a.CompanyName equals c.CompanyName
select new { c.FirstName, c.LastName, a.Country };
```

> Note: In contrast with SQL, the order of the expressions in the on clause of a LINQ expression is important. You must place the item you are joining from (referencing the data in the collection in the from clause) to the left of the equals operator and the item you are joining with (referencing the data in the collection in the join clause) to the right.

LINQ provides a large number of other methods for summarizing information, joining, grouping, and searching through data; this section has covered just the most common features. For example, LINQ provides the Intersect and Union methods, which you can use to perform setwise operations. It also provides methods such as Any and All that you can use to determine whether at least one item in a collection or every item in a collection matches a specified predicate. You can partition the values in an enumerable collection by using the Take and Skip methods. For more information, see the documentation provided with Visual Studio 2010.

## Querying Data in Tree<TItem> Objects

The examples you've seen so far in this chapter have shown how to query the data in an array. You can use exactly the same techniques for any collection class that implements the IEnumerable interface. In the following exercise, you will define a new class for modeling employees for a company. You will create a BinaryTree object containing a collection of Employee objects, and then you will use LINQ to query this information. You will initially call the LINQ extension methods directly, but then you will modify your code to use query operators.

### Retrieve data from a BinaryTree by using the extension methods

- 1. Start Visual Studio 2010 if it is not already running.
- 2. Open the QueryBinaryTree solution, located in the \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 20\\QueryBinaryTree folder in your Documents folder. The project contains the Program.cs file, which defines the Program class with the Main and DoWork methods that you saw in previous exercises.

- 3. In Solution Explorer, right-click the QueryBinaryTree project, point to Add, and then click Class. In the Add New Item—Query BinaryTree dialog box, type Employee.cs in the Name box and then click Add.

- 4. Add the automatic properties shown here in bold to the Employee class:

```
class Employee
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Department { get; set; }
    public int Id { get; set; }
}
```

- 5. Add the ToString method shown here in bold to the Employee class. Classes in the .NET Framework use this method when converting the object to a string representation, such as when displaying it by using the Console.WriteLine statement.

```
class Employee
{
    ...
    public override string ToString()
    {
        return String.Format("Id: {0}, Name: {1} {2}, Dept: {3}",
            this.Id, this.FirstName, this.LastName,
            this.Department);
    }
}
```

- 6. Modify the definition of the Employee class in the Employee.cs file to implement the IComparable<Employee> interface, as shown here:

```
class Employee : IComparable<Employee>
{
}
```

This step is necessary because the BinaryTree class specifies that its elements must be “comparable.”

- 7. Right-click the IComparable<Employee> interface in the class definition, point to Implement Interface, and then click Implement Interface Explicitly.

This action generates a default implementation of the CompareTo method. Remember that the BinaryTree class calls this method when it needs to compare elements when inserting them into the tree.

- 8. Replace the body of the CompareTo method with the code shown here in bold. This implementation of the CompareTo method compares Employee objects based on the value of the Id field.

```
int IComparable<Employee>.CompareTo(Employee other)
{
    if (other == null)
        return 1;
    if (this.Id > other.Id)
        return 1;

    if (this.Id < other.Id)
        return -1;

    return 0;
}
```

**Note** For a description of the `IComparable` interface, refer to Chapter 18, “Introducing Generics.”

- 9. In Solution Explorer, right-click the QueryBinaryTree solution, point to Add, and then click Existing Project. In the Add Existing Project dialog box, move to the folder Microsoft Press\Visual CSharp Step By Step\Chapter 20\BinaryTree in your Documents folder, click the BinaryTree project, and then click Open.

The BinaryTree project contains a copy of the enumerable BinaryTree class that you implemented in Chapter 19.

- 10. In Solution Explorer, right-click the QueryBinaryTree project and then click Add Reference. In the Add Reference dialog box, click the Projects tab, select the BinaryTree project, and then click OK.

- 11. Display the Program.cs file for the QueryBinaryTree project in the Code and Text Editor window, and verify that the list of using statements at the top of the file includes the following line of code:

```
using System.Linq;
```

- 12. Add the following using statement to the list at the top of the Program.cs file to bring the BinaryTree namespace into scope:

```
using BinaryTree;
```

- 13. In the DoWork method in the Program class, add the following statements shown in bold type to construct and populate an instance of the BinaryTree class:

```
static void DoWork()
{
    Tree<Employee> empTree = new Tree<Employee>(new Employee
    { Id = 1, FirstName = "Janet", LastName = "Gates", Department = "IT"});
    empTree.Insert(new Employee
    { Id = 2, FirstName = "Orlando", LastName = "Gee", Department = "Marketing"});
    empTree.Insert(new Employee
    { Id = 4, FirstName = "Keith", LastName = "Harris", Department = "IT" });
    empTree.Insert(new Employee
    { Id = 6, FirstName = "Lucy", LastName = "Harrington", Department = "Sales" });
}
```
