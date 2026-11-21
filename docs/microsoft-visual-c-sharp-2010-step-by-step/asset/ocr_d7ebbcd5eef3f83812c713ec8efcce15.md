You can use the join operator to combine two collections across a common key. The following example shows the query returning customers and addresses over the CompanyName column in each collection, this time rephrased using the join operator. You use the on clause with the equals operator to specify how the two collections are related. (LINQ currently supports equi-joins only)

```
var citiesAndCustomers = from c in addresses
join c in customers
on c.CompanyName equals c.CompanyName
select new { c.FirstName, c.LastName, a.Country };
```

Note: In contrast with SQL, the order of the expressions in the on clause of a LINQ expression is important. You must place the item you are joining from (referencing the data in the collection in the from clause) to the left of the equals operator and the item you are joining with (referencing the data in the collection in the join clause) to the right.

LINQ provides a large number of other methods for summarizing information, joining, grouping, and searching through data; this section has covered just the most common features. For example, LINQ provides the Intersect and Union methods, which you can use to perform setwise operations. It also provides methods such as Any and All that you can use to determine whether at least one item in a collection or every item in a collection matches a specified predicate. You can partition the values in an enumerable collection by using the Take and Skip methods. For more information, see the documentation provided with Visual Studio 2010.

# Querying Data in Tree<TItem> Objects

The examples you've seen so far in this chapter have shown how to query the data in an array. You can use exactly the same techniques for any collection class that implements the IEnumerable interface. In the following exercise, you will define a new class for modeling employees for a company. You will create a BinaryTree object containing a collection of Employee objects, and then you will use LINQ to query this information. You will initially call the LINQ extension methods directly, but then you will modify your code to use query operators.

# Retrieve data from a BinaryTree by using the extension methods

+   1. Start Visual Studio 2010 if it is not already running.

+   2. Open the QueryBinaryTree solution, located in the \Microsoft Press\Visual CSharp Step By Step\Chapter 20\QueryBinaryTree folder in your Documents folder. The project contains the Program.cs file, which defines the Program class with the Main and DoWork methods that you saw in previous exercises.