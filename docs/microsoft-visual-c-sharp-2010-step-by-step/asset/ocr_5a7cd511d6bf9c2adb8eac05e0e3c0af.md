When the `foreach` statement runs, the `DataContext` object constructs a `SQL SELECT` statement that simply retrieves all the data from the `Products` table. If you want to retrieve a single row in the `Products` table, you can call the `Single` method of the `Products` entity class. `Single` is an extension method that itself takes a method that identifies the row you want to find and returns this row as an instance of the entity class (as opposed to a collection of rows in a `Table` collection). You can specify the method parameter as a lambda expression. If the lambda expression does not identify exactly one row, the `Single` method returns an `InvalidOperationException`. The following code example queries the Northwind database for the product with the `ProductID` value of 27. The value returned is an instance of the `Product` class, and the `Console.WriteLine` statement prints the name of the product. As before, the database connection is opened and closed automatically by the `DataContext` object.

```
Product singleProduct = products.Single(p => p.ProductID == 27);
Console.WriteLine("Name: {0}", singleProduct.ProductName);
```

# Deferred and Immediate Fetching

An important point to emphasize is that by default, LINQ to SQL retrieves the data from the database only when you request it and not when you define a LINQ to SQL query or create a `Table` collection. This is known as *deferred fetching*. In the example shown earlier that displays all of the products from the `Products` table, the `productsQuery` collection is populated only when the `foreach` loop runs. This mode of operation matches that of LINQ when querying in-memory objects; you will always see the most up-to-date version of the data, even if the data changes after you have run the statement that creates the `productsQuery` enumerable collection.

When the `foreach` loop starts, LINQ to SQL creates and runs a SQL `SELECT` statement derived from the LINQ to SQL query to create an ADO.NET `DataReader` object. Each iteration of the `foreach` loop performs the necessary `GetXXX` methods to fetch the data for that row. After the final row has been fetched and processed by the `foreach` loop, LINQ to SQL closes the database connection.

Deferred fetching ensures that only the data an application actually uses is retrieved from the database. However, if you are accessing a database running on a remote instance of SQL Server, fetching data row by row does not make the best use of network bandwidth. In this scenario, you can fetch and cache all the data in a single network request by forcing immediate evaluation of the LINQ to SQL query. You can do this by calling the `ToList` or `ToArray` extension methods, which fetch the data into a list or array when you define the LINQ to SQL query, like this:

```
var productsQuery = from p in products.ToList()
                      select p;
```