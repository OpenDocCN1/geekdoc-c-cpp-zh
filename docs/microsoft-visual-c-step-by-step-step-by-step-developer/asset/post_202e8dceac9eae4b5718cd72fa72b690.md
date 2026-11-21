
Notice that the result of these methods is a single scalar value rather than an enumerable collection. The output from the preceding block of code looks like this:

Number of companies: 5

I should utter a word of caution at this point. These summary methods do not distinguish between rows in the underlying set that contain duplicate values in the fields you are projecting. This means that strictly speaking, the preceding example shows you only how many rows in the addresses array contain a value in the CompanyName field. If you wanted to find out how many different countries are mentioned in this table, you might be tempted to try this:

```
int numberOfCountries = addresses
    .Select(addr => addr.Country).Count();
Console.WriteLine($"Number of countries: {numberOfCountries}");
```

The output looks like this:

Number of countries: 5

In fact, the addresses array includes only three different countries; it just so happens that United States and United Kingdom both occur twice. You can eliminate duplicates from the calculation by using the Distinct method, like this:

```
int numberOfDistinctCountries = addresses
    .Select(addr => addr.Country).Distinct().Count();
Console.WriteLine($"Number of distinct countries: {numberOfDistinctCountries}");
```

The Console.WriteLine statement now outputs the expected result:

Number of countries: 3

## Joining data

Just like SQL, LINQ gives you the ability to join multiple sets of data over one or more common key fields. The following example shows how to display the first and last names of each customer, with the name of the country where the customer is located:

```
var companiesAndCustomers = customers
    .Select(c => new { c.FirstName, c.LastName, c.CompanyName })
    .Join(addresses, custs => custs.CompanyName, addrs => addrs.CompanyName,
    (custs, addrs) => new { custs.FirstName, custs.LastName, addrs.Country });
foreach (var row in companiesAndCustomers)
{
    Console.WriteLine(row);
}
```

The customers' first and last names are available in the customers array, but the country for each company that customers work for is stored in the addresses array. The common key between the customers array and the addresses array is the company name (CompanyName). The Select method specifies the fields of interest in the customers array (FirstName and LastName) and the field containing the common key (CompanyName).

You use the Join method to join the data identified by the Select method with another enumerable collection. The parameters to the Join method are as follows:

- The enumerable collection to join with
- A method that identifies the common key fields from the data identified by the Select method
- A method that identifies the common key fields to join the selected data on
- A method that specifies the columns you require in the enumerable result set returned by the Join method

In this example, the Join method joins the enumerable collection containing the FirstName, LastName, and CompanyName fields from the customers array with the rows in the addresses array. The two sets of data are joined where the value in the CompanyName field in the customers array matches the value in the CompanyName field in the addresses array. The result set includes rows containing the FirstName and LastName fields from the customers array with the Country field from the addresses array. The code that outputs the data from the companiesAndCustomers collection displays the following information:

```
{ FirstName = Kim, LastName = Abercrombie, Country = Switzerland }
{ FirstName = Jeff, LastName = Hay, Country = United States }
{ FirstName = Charlie, LastName = Herb, Country = Switzerland }
{ FirstName = Chris, LastName = Preston, Country = United States }
{ FirstName = Dave, LastName = Barnett, Country = United Kingdom }
{ FirstName = Ann, LastName = Beebe, Country = United States }
{ FirstName = John, LastName = Kane, Country = United Kingdom }
{ FirstName = David, LastName = Simpson, Country = United States }
{ FirstName = Greg, LastName = Chapman, Country = United Kingdom }
{ FirstName = Tim, LastName = Litton, Country = United Kingdom }
```

> **Note** Collections in memory are not the same as tables in a relational database, and the data they contain is not subject to the same data-integrity constraints. In a relational database, it could be acceptable to assume that every customer has a corresponding company and that each company has its own unique address. Collections don't enforce the same level of data integrity, meaning that you can quite easily have a customer referencing a company that does not exist in the addresses array, and you might even have the same company occurring more than once in the addresses array. In these situations, the results that you obtain might be accurate but unexpected. Join operations work best when you fully understand the relationships between the data you are joining.

## Using query operators

The preceding sections have shown you many of the features available for querying in-memory data by using the extension methods for the Enumerable class defined in the System.Linq namespace. The syntax uses several advanced C# language features, and the resultant code can sometimes be quite hard to understand and maintain. To relieve you of some of this burden, the designers of C# added query operators to the language with which you can employ LINQ features by using a syntax more akin to SQL.

As you saw in the examples earlier in this chapter, you can retrieve the first name for each customer like this:

```
IEnumerable<string> customerFirstNames = customers
    .Select(cust => cust.FirstName);
```

You can rephrase this statement by using the From and select query operators, like this:

```
var customerFirstNames = from cust in customers
    select cust.FirstName;
```

At compile time, the C# compiler resolves this expression into the corresponding Select method. The from operator defines an alias for the source collection, and the select operator specifies the fields to retrieve using this alias. The result is an enumerable collection of customer first names. If you're familiar with SQL, notice that the from operator occurs before the select operator.

Continuing in the same vein, to retrieve the first and last names for each customer, you can use the following statement. (You might want to refer to the earlier example of the same statement based on the Select extension method.)

```
var customerNames = from cust in customers
    select new { cust.FirstName, cust.LastName };
```

You use the where operator to filter data. The following example shows how to return the names of the companies based in the United States from the addresses array:

```
var usCompanies = from a in addresses
    where String.Equals(a.Country,"United States")
    select a.CompanyName;
```

To order data, you use the orderby operator, like this:

```
var companyNames = from a in addresses
    orderby a.CompanyName
    select a.CompanyName;
```

You can group data by using the group operator in the following manner:

```
var companiesGroupedByCountry = from a in addresses
    group a by a.Country;
```

Notice that, as with the earlier example showing how to group data, you do not provide the select operator. You can iterate through the results by using the same code as the earlier example, like this:

```
foreach (var companiesPerCountry in companiesGroupedByCountry)
{
    Console.WriteLine(
        $"Country: {companiesPerCountry.Key}\t({companiesPerCountry.Count()} companies)");
    foreach (var companies in companiesPerCountry)
    {
        Console.WriteLine($"\"{companies.CompanyName}\"");
    }
}
```

You can invoke summary functions such as Count over the collection returned by an enumerable collection like this:

```
int numberOfCompanies = (from a in addresses
    select a.CompanyName).Count();
```

Notice that you wrap the expression in parentheses. If you want to ignore duplicate values, use the Distinct method:

```
int numberOfCountries = (from a in addresses
    select a.Country).Distinct().Count();
```

![](img/9e8943a8ec32fe260d556824a524bdf0_550_0.png)

> Tip In many cases, you probably want to count just the number of rows in a collection rather than the number of values in a field across all the rows in the collection. In this case, you can invoke the Count method directly over the original collection, like this:
> int numberOfCompanies = addresses.Count();

You can use the join operator to combine two collections across a common key. The following example shows the query returning customers and addresses over the CompanyName column in each collection, this time rephrased by using the join operator. You use the on clause with the equals operator to specify how the two collections are related.

![](img/9e8943a8ec32fe260d556824a524bdf0_550_1.png)

> Note LINQ currently supports equi-joins (joins based on equality) only. If you're a database developer accustomed to SQL, you might be familiar with joins based on other operators, such as > and <, but LINQ does not provide these features.

```
var countriesAndCustomers = from a in addresses
    join c in customers
    on a.CompanyName equals c.CompanyName
    select new { c.FirstName, c.LastName, a.Country };
```

![](img/9e8943a8ec32fe260d556824a524bdf0_550_2.png)

> Note In contrast with SQL, the order of the expressions in the on clause of a LINQ expression is important. You must place the item you're joining from (referencing the data in the collection in the from clause) to the left of the equals operator and the item you are joining with (referencing the data in the collection in the join clause) to the right.

LINQ provides numerous other methods for summarizing information and joining, grouping, and searching through data. This section has covered just the most common features. For example, LINQ provides the Intersect and Union methods, which you can use to perform set-wide operations. It also provides methods such as Any and All that you can use to determine whether at least one item in a collection or every item in a collection matches a specified predicate. You can partition the values in an enumerable collection by using the Take and Skip methods. For more information, see the material in the LINQ section of the documentation provided with Visual Studio 2022.
