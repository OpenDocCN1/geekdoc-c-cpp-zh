```
CompanyName = "Contoso"),
new Customer{ FirstName = "John", LastName="Peoples", Age = 23,
CompanyName = "Contoso"},
new Customer{ FirstName = "Toni", LastName="Poe", Age = 29,
CompanyName = "Fabrikam"},
new Customer{ FirstName = "Jeff", LastName="Price", Age = 23,
CompanyName = "Fabrikam"
};
IEnumerable<Company> companies = new[]
{
    new Company{CompanyName = "Contoso", Country = "United Kingdom"},
    new Company{CompanyName = "Fabrikam", Country = "United States"}
};
```

With the **Join** extension method, you can derive an enumerable collection that contains data from both the **customers** and **companies** arrays, joined across the **CompanyName** field.

# Using the Join Extension Method to Join Multiple Data Sets

To use the **Join** extension method, you provide the following parameters:

+   • The enumerable collection with which you want to join.
+   • A method that identifies the common fields that the **Select** extension method identifies.
+   • A method that identifies the common key fields on which to join the different data sets.
+   • A method that identifies the fields that you require from the enumerable result set that the **Join** extension method returns.

The following code example shows how you can use the **Join** extension method to join the **customers** and **companies** arrays over the **CompanyName** field and display a customer's first and last name and the country in which the customer resides.

```
var customersAndCompanies = customers.Join(
companies, custs => custs.CompanyName, comps => comps.CompanyName,
(custs, comps) =>
new { custs.FirstName, custs.LastName, comps.Country});
foreach (var item in customersAndCompanies)
{
Console.WriteLine(item);
}
```