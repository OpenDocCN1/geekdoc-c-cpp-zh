The Console.WriteLine statement reads the value in the ProductName property of the product entity as before, but it also accesses the Supplier entity and displays the CompanyName property from this entity. If you run this code, the output looks like this:

![](bbox=[0.18, 0.15, 0.76, 0.39])

As the code fetches each Supplier entity, LINQ to SQL executes a second, deferred, query to retrieve the details of the supplier for that product so that it can populate the Supplier property, based on the relationship specified by the Association attribute of this property in the Product entity class.

When you have defined the Product and Supplier entities as having a one-to-many relationship, similar logic applies if you execute a LINQ to SQL query over the Table<Supplier> collection, like this:

```
DataContext db = new DataContext(...);
Table<Supplier> suppliers = db.GetTable<Supplier>();
var suppliersAndProducts = from s in suppliers
                           select s;

foreach (var supplier in suppliersAndProducts)
{
    Console.WriteLine("Supplier name: {0}", supplier.CompanyName);
    Console.WriteLine("Products supplied");
    foreach (var product in supplier.Products)
    {
        Console.WriteLine("\t{0}", product.ProductName);
    }
    Console.WriteLine();
}
```

In this case, when the foreach loop fetches a supplier, it runs a second query (again deferred) to retrieve all the products for that supplier and populate the Products property. This time, however, the property is a collection (an EntitySet<Product>), so you can code a nested