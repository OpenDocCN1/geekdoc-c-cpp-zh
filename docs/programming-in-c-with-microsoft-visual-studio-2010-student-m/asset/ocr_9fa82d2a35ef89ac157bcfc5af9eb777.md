# # Using C# LINQ Query Operators

The LINQ query operators provide simple shorthand syntax reminiscent of SQL clauses

```
IEnumerable<string> customerLastNames =
    customers.Select(cust => cust.LastName);
```

```
IEnumerable<string> customerLastNames =
    from cust in customers
    select cust.LastName;
```

There are equivalent query operators for each LINQ extension method

```
var customersOver25 = from cust in customers
    where cust.Age > 25 select cust;
...
var sortedCustomers = from cust in customers
    orderby cust.FirstName select cust;
...
var customersGroupedByAge = from cust in customers
    group cust by cust.Age;
```

# ## Key Points

The LINQ extension methods and types that are defined in the System.Linq namespace are very powerful, but the syntax can be quite cumbersome, and it is easy to introduce subtle errors that are difficult to spot and correct.

The designers of C# recognized this fact and have provided an alternative approach to the use of LINQ through a series of LINQ query operators that are part of the C# language. The LINQ query operators provide simple shorthand syntax that is reminiscent of SQL clauses; these operators expose the same functionality as the equivalent extension methods. At compile time, the shorthand syntax is compiled into the equivalent code that uses the LINQ extension methods.

For example, you have seen how to use the Select extension method to project a list of last names from an array of Customer objects, as the following code example shows.

```
IEnumerable<string> customerLastNames =
    customers.Select(cust => cust.LastName);
```