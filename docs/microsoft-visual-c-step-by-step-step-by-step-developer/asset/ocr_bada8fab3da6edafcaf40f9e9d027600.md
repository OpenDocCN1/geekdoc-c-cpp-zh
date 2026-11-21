```
```
foreach (string name in usCompanies)
{
    Console.WriteLine(name);
}
```
```

Syntactically, the Where method is similar to Select. It expects a parameter that defines a method that filters the data according to whatever criteria you specify. This example uses another lambda expression. The variable addr is an alias for a row in the addresses array, and the lambda expression returns all rows where the Country field matches the string United States. The Where method returns an enumerable collection of rows containing every field from the original collection. The Select method is then applied to these rows to project only the CompanyName field from this enumerable collection to return another enumerable collection of string objects. (The variable usComp is an alias for the type of each row in the enumerable collection returned by the Where method.) The type of the result of this complete expression is therefore IEnumerable<string>. It's important to understand this sequence of operations—the Where method is applied first to filter the rows, followed by the Select method to specify the fields. The foreach statement that iterates through this collection displays the following companies:

```
```
Coho Winery
Trey Research
```
```

# Ordering, grouping, and aggregating data

If you're familiar with SQL, you know that it makes it possible for you to perform a wide variety of relational operations beyond simple projection and filtering. For example, you can specify that you want data to be returned in a specific order, group the rows returned according to one or more key fields, and calculate summary values based on the rows in each group. LINQ provides the same functionality.

To retrieve data in a particular order, you can use the OrderBy method. Like the Select and Where methods, OrderBy expects a method as its argument. This method identifies the expressions that you want to use to sort the data. For example, you can display the name of each company in the addresses array in ascending order, like this:

```
```
IEnumerable<string> companyNames = addresses
    .OrderBy(addr => addr.CompanyName)
    .Select(comp => comp.CompanyName);
```
```

```
```
foreach (string name in companyNames)
{
    Console.WriteLine(name);
}
```
```

This block of code displays the companies in the addresses table in alphabetical order.

```
```
Alpine Ski House
Coho Winery
Trey Research
Wide World Importers
WingTip Toys
```
```

If you want to enumerate the data in descending order, you can use the OrderByDescending method instead. If you want to order by more than one key value, you can use the ThenBy or ThenByDescending method.