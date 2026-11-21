
In this code example, productsQuery is now an enumerable list, populated with information from the Products table. When you iterate over the data, LINQ to SQL retrieves it from this list rather than sending fetch requests to the database.

## Joining Tables and Creating Relationships

LINQ to SQL supports the join query operator for combining and retrieving related data held in multiple tables. For example, the Products table in the Northwind database holds the ID of the supplier for each product. If you want to know the name of each supplier, you have to query the Suppliers table. The Suppliers table contains the CompanyName column, which specifies the name of the supplier company, and the ContactName column, which contains the name of the person in the supplier company that handles orders from Northwind Traders. You can define an entity class containing the relevant order information like this (the SupplierName column in the database is mandatory, but the ContactName allows null values):

```
[Table(Name = "Suppliers")]
public class Supplier
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int SupplierID { get; set; }

    [Column(CanBeNull = false)]
    public string CompanyName { get; set; }

    [Column]
    public string ContactName { get; set; }
}
```

You can then instantiate Table<Product> and Table<Supplier> collections and define a LINQ to SQL query to join these tables together, like this:

```
DataContext db = new DataContext(...);
Table<Product> products = db.GetTable<Product>();
Table<Supplier> suppliers = db.GetTable<Supplier>();
var productsAndSuppliers =
    from p in products
    join s in suppliers
    on p.SupplierID equals s.SupplierID
    select new { p.ProductName, s.CompanyName, s.ContactName };
```

When you iterate through the productsAndSuppliers collection, LINQ to SQL will execute a SQL SELECT statement that joins the Products and Suppliers tables in the database over the SupplierID column in both tables and fetches the data.

However, with LINQ to SQL you can specify the relationships between tables as part of the definition of the entity classes. LINQ to SQL can then fetch the supplier information for each product automatically without requiring that you construct a potentially complex and error-prone join statement. Returning to the products and suppliers example, these tables have a many-to-one relationship in the Northwind database, each product is supplied by a single supplier, but a single supplier can supply several products. Phrasing this relationship slightly differently, a row in the Products table can reference a single row in the Suppliers table through the SupplierID columns in both tables, but a row in the Suppliers table can reference a whole set of rows in the Products table. LINQ to SQL provides the EntityRef<TEntity> and EntitySet<TEntity> generic types to model this type of relationship. Taking the Product entity class first, you can define the “one” side of the relationship with the Supplier entity class by using the EntityRef<Supplier> type, as shown here in bold:

```
[Table(Name = "Products")]
public class Product
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int ProductID { get; set; }
    ...
    [Column]
    public int? SupplierID { get; set; }
    ...
    private EntityRef<Supplier> supplier;
    [Association(Storage = "supplier", ThisKey = "SupplierID", OtherKey = "SupplierID")]
    public Supplier Supplier
    {
        get { return this.supplier.Entity; }
        set { this.supplier.Entity = value; }
    }
}
```

The private supplier field is a reference to an instance of the Supplier entity class. The public Supplier property provides access to this reference. The Association attribute specifies how LINQ to SQL locates and populates the data for this property. The Storage parameter identifies the private field used to store the reference to the Supplier object. The ThisKey parameter indicates which property in the Product entity class LINQ to SQL should use to locate the Supplier to reference for this product, and the OtherKey parameter specifies which property in the Supplier table LINQ to SQL should match against the value for the ThisKey parameter. In this example, the Product and Supplier tables are joined across the SupplierID property in both entities.

> Note The Storage parameter is actually optional. If you specify it, LINQ to SQL accesses the corresponding data member directly when populating it rather than going through the set accessor. The set accessor is required for applications that manually fill or change the entity object referenced by the EntityRef<TEntity> property. Although the Storage parameter is actually redundant in this example, it is recommended practice to include it.

The get accessor in the Supplier property returns a reference to the Supplier entity by using the Entity property of the EntityRef<Supplier> type. The set accessor populates this property with a reference to a Supplier entity.

You can define the "many" side of the relationship in the Supplier class with the EntitySet<Product> type, like this:

```
[Table(Name = "Suppliers")]
public class Supplier
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int SupplierID { get; set; }
    ...
    private EntitySet<Product> products = null;
    [Association(Storage = "products", OtherKey = "SupplierID", ThisKey = "SupplierID")]
    public EntitySet<Product> Products
    {
        get { return this.products; }
        set { this.products.Assign(value); }
    }
}
```

Tip It is conventional to use a singular noun for the name of an entity class and its properties. The exception to this rule is that EntitySet<TEntity> properties typically take the plural form because they represent a collection rather than a single entity.

This time, notice that the Storage parameter of the Association attribute specifies the private EntitySet<Product> field. An EntitySet<TEntity> object holds a collection of references to entities. The get accessor of the public Products property returns this collection. The set accessor uses the Assign method of the EntitySet<Product> class to populate this collection.

So, by using the EntityRef<TEntity> and EntitySet<TEntity> types you can define properties that can model a one-to-many relationship, but how do you actually fill these properties with data? The answer is that LINQ to SQL fills them for you when it fetches the data. The following code creates an instance of the Table<Product> class and issues a LINQ to SQL query to fetch the details of all products. This code is similar to the first LINQ to SQL example you saw earlier. The difference is in the foreach loop that displays the data.

```
DataContext db = new DataContext(...);
Table<Product> products = db.GetTable<Product>();
var productsAndSuppliers = from p in products
                           select p;
foreach (var product in productsAndSuppliers)
{
    Console.WriteLine("{0} supplied by {1}",
        product.ProductName, product.Supplier.CompanyName);
}
```

The Console.WriteLine statement reads the value in the ProductName property of the product entity as before, but it also accesses the Supplier entity and displays the CompanyName property from this entity. If you run this code, the output looks like this:

![](img/463ad6792591f4a313df4fe3bda5f9d3_587_0.png)

As the code fetches each supplier entity, LINQ to SQL executes a second, deferred, query to retrieve the details of the supplier for that product so that it can populate the Supplier property, based on the relationship specified by the Association attribute of this property in the Product entity class.

When you have defined the Product and Supplier entities as having a one-to-many relationship, similar logic applies if you execute a LINQ to SQL query over the Table<Supplier> collection, like this:

```
DataContext db = new DataContext(...);
Table<Supplier> suppliers = db.GetTable<Supplier>();
var suppliersAndProducts = from s in suppliers
                           select s;
foreach (var supplier in suppliersAndProducts)
{
    Console.WriteLine("Supplier name: {0}", supplier.CompanyName);
    Console.WriteLine("Products supplied:");
    foreach (var product in supplier.Products)
    {
        Console.WriteLine("\t{0}", product.ProductName);
    }
    Console.WriteLine();
}
```

In this case, when the foreach loop fetches a supplier, it runs a second query (again deferred) to retrieve all the products for that supplier and populate the Products property. This time, however, the property is a collection (an EntitySet<Product>), so you can code a nested
