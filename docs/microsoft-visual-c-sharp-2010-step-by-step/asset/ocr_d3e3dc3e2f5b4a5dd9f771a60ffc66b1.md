> Note You can also use LINQ to SQL to create new databases and tables based on the definitions of your entity classes by using the CreateDatabase method of the DataContext object. LINQ to SQL uses the definition of the DbType parameter to specify whether a column should allow null values. If you are using LINQ to SQL to create a new database, you should specify the nullability of each column in each table in the DbType parameter, like this:
> 
> [Column(DbType = "NVarChar(40) NOT NULL", CanBeNull = false)]
> public string ProductName { get; set; }
> ...
> [Column(DbType = "Int NULL", CanBeNull = true)]
> public int? SupplierID { get; set; }
> 
> Like the Table attribute, the Column attribute provides a Name parameter that you can use to specify the name of the underlying column in the database. If you omit this parameter, LINQ to SQL assumes that the name of the column is the same as the name of the property in the entity class.

# Creating and Running a LINQ to SQL Query

After you have defined an entity class, you can use it to fetch and display data from the Products table. The following code shows the basic steps for performing this task:

```
SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
builder.DataSource = ".\\SQLEXPRESS";
builder.InitialCatalog = "Northwind";
builder.IntegratedSecurity = true;

DataContext db = new DataContext(builder.ConnectionString);

Table<Product> products = db.GetTable<Product>();
var productsQuery = from p in products
                    select p;

foreach (var product in productsQuery)
{
    Console.WriteLine("ID: {0}, Name: {1}, Price: {3:C}",
        product.ProductID, product.ProductName,
        product.SupplierID, product.UnitPrice);
}
```

> Note Remember that the keywords from, in, and select in this context are C# identifiers and are not elements of SQL syntax. You must type them in lowercase.

The DataContext class is responsible for managing the relationship between your entity classes and the tables in the database. You use it to establish a connection to the database and create collections of the entity classes. The DataContext constructor expects a connection string as a parameter, specifying the database that you want to use. This connection