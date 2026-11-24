# Joining Data from Different Data Sets

LINQ provides the **Join** extension method to join the data held in different sources together to perform composite queries

![](bbox=[0.29, 0.21, 0.75, 0.36])

```
var customersAndCompanies = customers.Join(
    companies,
    custs => custs.CompanyName,
    comps => comps.CompanyName,
    (custs, comps) =>
    new { custs.FirstName, custs.LastName, comps.Country});
```

# Key Points

You can join together data that is held in different collections to perform composite queries as long as there is a logical key field that is common to both collections. LINQ provides the Join extension method for this purpose.

For example, the following code example declares two arrays. The first array contains several customers and includes their first name, last name, age, and the name of the company that employs them. The second array contains several companies and includes the company name and the country where the company is based.

```
IEnumerable<Customer> customers = new[]
{
    new Customer{ FirstName = "Luka", LastName="Abrus", Age = 41,
    CompanyName = "Contoso"},
    new Customer{ FirstName = "Syed", LastName="Abbas", Age = 23,
    CompanyName = "Fabrikam"},
    new Customer{ FirstName = "Keith", LastName="Harris", Age = 59,
    CompanyName = "Contoso"},
    new Customer{ FirstName = "David", LastName="Pelton", Age = 41,
```