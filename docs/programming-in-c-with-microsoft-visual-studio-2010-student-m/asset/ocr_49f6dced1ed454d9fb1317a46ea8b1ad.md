```
foreach (string name in usCompanies)
{
    Console.Writeline(name);
}
```

If you modify the data in the **companies** array after you define the **usCompanies** collection, but before you iterate through the collection (for example, if you add a new company that is based in the United States), you will see this new data. This strategy is referred to as deferred evaluation.

You can also force evaluation of a LINQ query early and generate a static, cached collection. This collection is a copy of the original data and will not change if the data in the collection changes. LINQ provides the **ToList** method to build a static **List** object that contains a cached copy of the data, as the following code example shows.

```
var usCompanies = from a in companies.ToList()
    where String.Equals(a.Country, "United States")
    select a.CompanyName;
```

This time, the list of companies is fixed when you define the query. If you add more U.S. companies to the **companies** array, you will not see them when you iterate through the **usCompanies** collection. LINQ also provides the **ToArray** method that stores the cached collection as an array.

**Question:** In your application, you construct a LINQ query to retrieve all of the employee records from a database. In your code, after the LINQ query, you add a **foreach** statement to iterate through each record. You start to debug and step over the LINQ query and then pause before you enter the **foreach** statement. You then make a change to one of the employee records in the database. Finally, you return to the Microsoft Visual Studio® debugger and continue to step into the **foreach** statement. Will the change that you made to the employee record be visible when you iterate through the results?

# Additional Reading

For more information about LINQ queries and deferred evaluation, see the Introduction to LINQ Queries (C#) page at http://go.microsoft.com/fwlink/?LinkId=129281.