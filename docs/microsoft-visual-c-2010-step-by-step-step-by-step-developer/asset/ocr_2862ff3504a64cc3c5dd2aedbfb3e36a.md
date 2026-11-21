The data in the *addresses* array is not retrieved, and any conditions specified in the *Where* filter are not evaluated until you iterate through the *usCompanies* collection:

```
foreach (string name in usCompanies)
{
    Console.WriteLine(name);
}
```

If you modify the data in the *addresses* array between defining the *usCompanies* collection and iterating through the collection (for example, if you add a new company based in the United States), you will see this new data. This strategy is referred to as *deferred evaluation*.

You can force evaluation of a LINQ query and generate a static, cached collection. This collection is a copy of the original data and will not change if the data in the collection changes. LINQ provides the *ToList* method to build a static *List* object containing a cached copy of the data. You use it like this:

```
var usCompanies = from a in addresses.ToList()
                    where String.Equals(a.Country, "United States")
                    select a.CompanyName;
```

This time, the list of companies is fixed when you define the query. If you add more U.S. companies to the *addresses* array, you will not see them when you iterate through the *usCompanies* collection. LINQ also provides the *ToArray* method that stores the cached collection as an array.

In the final exercise in this chapter, you will compare the effects of using deferred evaluation of a LINQ query to generating a cached collection.

# Examine the effects of deferred and cached evaluation of a LINQ query

+   1. Return to Visual Studio 2010, displaying the *QueryBinaryTree* project, and edit the *Program.cs* file.

+   2. Comment out the contents of the *DoWork* method apart from the statements that construct the *empTree* binary tree, as shown here:

```
static void DoWork()
{
    Tree<Employee> empTree = new Tree<Employee>(new Employee
    {
        Id = 1, FirstName = "Janet", LastName = "Gates", Department = "IT" });
    empTree.Insert(new Employee
    {
        Id = 2, FirstName = "Orlando", LastName = "Gee", Department = "Marketing" });
    empTree.Insert(new Employee
    {
        Id = 4, FirstName = "Keith", LastName = "Harris", Department = "IT" });
    empTree.Insert(new Employee
    {
        Id = 6, FirstName = "Lucy", LastName = "Harrington", Department = "Sales" });
    empTree.Insert(new Employee
    {
        Id = 3, FirstName = "Eric", LastName = "Lang", Department = "Sales" });
}
```