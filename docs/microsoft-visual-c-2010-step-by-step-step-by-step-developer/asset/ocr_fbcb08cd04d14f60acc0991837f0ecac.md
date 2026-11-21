string is exactly the same as the connection string that you would use when connecting through an ADO.NET Connection object. (The DataContext class actually creates an ADO.NET connection behind the scenes.)

The generic GetTable<TEntity> method of the DataContext class expects an entity class as its TEntity type parameter. This method constructs an enumerable collection based on this type and returns the collection as a Table<TEntity> type. You can perform LINQ to SQL queries over this collection. The query shown in this example simply retrieves every object from the Products table.

> Note If you need to recap your knowledge of LINQ query expressions, turn back to Chapter 20.

The foreach statement iterates through the results of this query and displays the details of each product. The following image shows the results of running this code. (The prices shown are per case, not per individual item.)

![](bbox=[0.16, 0.4, 0.73, 0.65])

The DataContext object controls the database connection automatically; it opens the connection immediately prior to fetching the first row of data in the foreach statement and then closes the connection after the last row has been retrieved.

The LINQ to SQL query shown in the preceding example retrieves every column for every row in the Products table. In this case, you can actually iterate through the products collection directly, like this:

```
Table<Product> products = db.GetTable<Product>();
foreach (Product product in products)
{
    ...
}
```