
```
empTree.Insert(new Employee
{ Id = 5, FirstName = "David", LastName = "Liu", Department = "Marketing" });
// comment out the rest of the method
...
}
```

**Tip** You can comment out a block of code by selecting the entire block in the Code and Text Editor window and then clicking the Comment Out The Selected Lines button on the toolbar or by pressing Ctrl+E and then pressing C.

- **3.** Add the following statements to the `DoWork` method, after building the `empTree` binary tree:

```
Console.WriteLine("All employees");
var allEmployees = from e in empTree
select e;
foreach (var emp in allEmployees)
{
    Console.WriteLine(emp);
}
```

This code generates an enumerable collection of employees named `allEmployees` and then iterates through this collection, displaying the details of each employee.

- **4.** Add the following code immediately after the statements you typed in the preceding step:

```
empTree.Insert(new Employee
{
    Id = 7,
    FirstName = "Donald",
    LastName = "Blanton",
    Department = "IT"
});
Console.WriteLine("\nEmployee added");
Console.WriteLine("All employees");
foreach (var emp in allEmployees)
    Console.WriteLine(emp);
}
```

These statements add a new employee to the `empTree` tree and then iterate through the `allEmployees` collection again.

- **5.** On the Debug menu, click Start Without Debugging. Verify that the output of the application looks like this:

```
All employees
Id: 1, Name: Janet Gates, Dept: IT
Id: 2; Name: Orlando Gee, Dept: Marketing
Id: 3; Name: Eric Lang, Dept: Sales
Id: 4; Name: Keith Harris, Dept: IT
Id: 5; Name: David Liu, Dept: Marketing
Id: 6; Name: Lucy Harrington, Dept: Sales

Employee added
All employees
Id: 1; Name: Janet Gates, Dept: IT
Id: 2; Name: Orlando Gee, Dept: Marketing
Id: 3; Name: Eric Lang, Dept: Sales
Id: 4; Name: Keith Harris, Dept: IT
Id: 5; Name: David Liu, Dept: Marketing
Id: 6; Name: Lucy Harrington, Dept: Sales
```

Notice that the second time the application iterates through the allEmployees collection, the list displayed includes Donald Blanton, even though this employee was added only after the allEmployees collection was defined.

- **6.** Press Enter to return to Visual Studio 2010.

- **7.** In the DoWork method, change the statement that generates the allEmployees collection to identify and cache the data immediately, as shown here in bold:

```
var allEmployees = from e in empTree.ToList<Employee>()
select e;
```

LINQ provides generic and nongeneric versions of the ToList and ToArray methods. If possible, it is better to use the generic versions of these methods to ensure the type safety of the result. The data returned by the select operator is an Employee object, and the code shown in this step generates allEmployees as a generic List<Employee> collection. If you specify the nongeneric ToList method, the allEmployees collection will be a List of object types.

- **8.** On the Debug menu, click Start Without Debugging. Verify that the output of the application looks like this:

```
All employees
Id: 1; Name: Janet Gates, Dept: IT
Id: 2; Name: Orlando Gee, Dept: Marketing
Id: 3; Name: Eric Lang, Dept: Sales
Id: 4; Name: Keith Harris, Dept: IT
Id: 5; Name: David Liu, Dept: Marketing
Id: 6; Name: Lucy Harrington, Dept: Sales

Employee added
All employees
Id: 1; Name: Janet Gates, Dept: IT
Id: 2; Name: Orlando Gee, Dept: Marketing
Id: 3; Name: Eric Lang, Dept: Sales
Id: 4; Name: Keith Harris, Dept: IT
Id: 5; Name: David Liu, Dept: Marketing
Id: 6; Name: Lucy Harrington, Dept: Sales
```

Notice that this time, the second time the application iterates through the `allEmployees` collection, the list displayed does not include Donald Blanton. This is because the query is evaluated and the results are cached before Donald Blanton is added to the `empTree` binary tree.

- **9.** Press Enter to return to Visual Studio 2010.

In this chapter, you learned how LINQ uses the `IEnumerable<T>` interface and extension methods to provide a mechanism for querying data. You also saw how these features support the query expression syntax in C#.

- If you want to continue to the next chapter
  Keep Visual Studio 2010 running, and turn to Chapter 21.
- If you want to exit Visual Studio 2010 now
  On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

## Chapter 20 Quick Reference

| To | Do this |
|---|---|
| Project specified fields from an enumerable collection | Use the Select method, and specify a lambda expression that identifies the fields to project. For example:<br>`var customerFirstNames = customers.Select(cust => cust.FirstName);`<br>Or use the `from` and `select` query operators. For example:<br>`var customerFirstNames = from cust in customers select cust.FirstName;` |
| Filter rows from an enumerable collection | Use the `Where` method, and specify a lambda expression containing the criteria that rows should match. For example:<br>`var usCompanies = addresses.Where(addr => String.Equals(addr.Country, "United States")).Select(usComp => usComp.CompanyName);`<br>Or use the `where` query operator. For example:<br>`var usCompanies = from a in addresses where String.Equals(a.Country, "United States") select a.CompanyName;` |
| Enumerate data in a specific order | Use the OrderBy method, and specify a lambda expression identifying the field to use to order rows. For example:<br><br>var companyNames =<br>addresses.OrderBy(addr => addr.CompanyName)<br>.Select(comp => comp.CompanyName);<br><br>Or use the orderby query operator. For example:<br><br>var companyNames =<br>from a in addresses<br>orderby a.CompanyName<br>select a.CompanyName; |
| Group data by the values in a field | Use the GroupBy method, and specify a lambda expression identifying the field to use to group rows. For example:<br><br>var companiesGroupedByCountry =<br>addresses.GroupBy(addr => addr.Country);<br><br>Or use the group by query operator. For example:<br><br>var companiesGroupedByCountry =<br>from a in addresses<br>group a by a.Country; |
| Join data held in two different collections | Use the Join method specifying the collection to join with, the join criteria, and the fields for the result. For example:<br><br>var citiesAndCustomers =<br>customers.<br>.Select(c => new { c.FirstName, c.LastName, c.CompanyName }).<br>Join(addresses, custs => custs.CompanyName,<br>addr => addr.CompanyName,<br>(custs, addr) => new {custs.FirstName, custs.LastName,<br>addr.Country});<br><br>Or use the join query operator. For example:<br><br>var citiesAndCustomers =<br>from c in customers<br>join a in addresses<br>on c.CompanyName equals a.CompanyName<br>select new { c.FirstName, c.LastName, a.Country }; |
| Force immediate generation of the results for a LINQ query | Use the ToList or ToArray method to generate a list or an array containing the results. For example:<br><br>var allEmployees =<br>from e in empTree.ToList<Employee>()<br>select e; |

# Chapter 21
Operator Overloading

After completing this chapter, you will be able to:

- Implement binary operators for your own types.
- Implement unary operators for your own types.
- Write increment and decrement operators for your own types.
- Understand the need to implement some operators as pairs.
- Implement implicit conversion operators for your own types.
- Implement explicit conversion operators for your own types.

You have made a great deal of use of the standard operator symbols (such as + and ->) to perform standard operations (such as addition and subtraction) on types (such as int and double). Many of the built-in types come with their own predefined behaviors for each operator. You can also define how operators should behave for your own structures and classes, which is the subject of this chapter.

## Understanding Operators

It is worth recapping some of the fundamental aspects of operators before delving into the details of how they work and how you can overload them. In summary:

- You use operators to combine operands together into expressions. Each operator has its own semantics, dependent on the type it works with. For example, the + operator means ‘add’ when used with numeric types or ‘concatenate’ when used with strings.
- Each operator has a precedence. For example, the * operator has a higher precedence than the + operator. This means that the expression a + b * c is the same as a + (b * c).
- Each operator also has an associativity to define whether the operator evaluates from left to right or from right to left. For example, the = operator is right-associative (it evaluates from right to left), so a = b = c is the same as a = (b = c).
- A unary operator is an operator that has just one operand. For example, the increment operator (++) is a unary operator.
- A binary operator is an operator that has two operands. For example, the multiplication operator (*) is a binary operator.
