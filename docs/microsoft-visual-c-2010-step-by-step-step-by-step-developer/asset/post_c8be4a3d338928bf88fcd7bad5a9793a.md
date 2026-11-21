
```
[Column]
public int? SupplierID { get; set; }

[Column(DbType = "money")]
public decimal? UnitPrice { get; set; }
}
```

The Product class contains a property for each of the columns in which you are interested in the Products table. You don't have to specify every column from the underlying table, but any columns that you omit will not be retrieved when you execute a query based on this entity class. The important points to note are the Table and Column attributes.

The Table attribute identifies this class as an entity class. The Name parameter specifies the name of the corresponding table in the database. If you omit the Name parameter, LINQ to SQL assumes that the entity class name is the same as the name of the corresponding table in the database.

The Column attribute describes how a column in the Products table maps to a property in the Product class. The Column attribute can take a number of parameters. The ones shown in this example and described in the following list are the most common:

- The IsPrimaryKey parameter specifies that the property makes up part of the primary key. (If the table has a composite primary key spanning multiple columns, you should specify the IsPrimaryKey parameter for each corresponding property in the entity class.)

- The DbType parameter specifies the type of the underlying column in the database. In many cases, LINQ to SQL can detect and convert data in a column in the database to the type of the corresponding property in the entity class, but in some situations you need to specify the data type mapping yourself. For example, the UnitPrice column in the Products table uses the SQL Server money type. The entity class specifies the corresponding property as a decimal value.

**Note** The default mapping of money data in SQL Server is to the decimal type in an entity class, so the DbType parameter shown here is actually redundant. However, I wanted to show you the syntax.

- The CanBeNull parameter indicates whether the column in the database can contain a null value. The default value for the CanBeNull parameter is true. Notice that the two properties in the Product class that correspond to columns that permit null values in the database (SupplierID and UnitPrice) are defined as nullable types in the entity class.

> **Note** You can also use LINQ to SQL to create new databases and tables based on the definitions of your entity classes by using the `CreateDatabase` method of the `DataContext` object. LINQ to SQL uses the definition of the `DbType` parameter to specify whether a column should allow null values. If you are using LINQ to SQL to create a new database, you should specify the nullability of each column in each table in the `DbType` parameter, like this:

```
[Column(DbType = "NVarChar(40) NOT NULL", CanBeNull = false)]
public string ProductName { get; set; }

[Column(DbType = "Int NULL", CanBeNull = true)]
public int? SupplierID { get; set; }
```

Like the `Table` attribute, the `Column` attribute provides a `Name` parameter that you can use to specify the name of the underlying column in the database. If you omit this parameter, LINQ to SQL assumes that the name of the column is the same as the name of the property in the entity class.

## Creating and Running a LINQ to SQL Query

After you have defined an entity class, you can use it to fetch and display data from the Products table. The following code shows the basic steps for performing this task:

```
SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
builder.DataSource = @".\SQLEXPRESS";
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

> **Note** Remember that the keywords `from`, `in`, and `select` in this context are C# identifiers and are not elements of SQL syntax. You must type them in lowercase.

The DataContext class is responsible for managing the relationship between your entity classes and the tables in the database. You use it to establish a connection to the database and create collections of the entity classes. The DataContext constructor expects a connection string as a parameter, specifying the database that you want to use. This connection string is exactly the same as the connection string that you would use when connecting through an ADO.NET Connection object. (The DataContext class actually creates an ADO.NET connection behind the scenes.)

The generic GetTable<TEntity> method of the DataContext class expects an entity class as its TEntity type parameter. This method constructs an enumerable collection based on this type and returns the collection as a Table<TEntity> type. You can perform LINQ to SQL queries over this collection. The query shown in this example simply retrieves every object from the Products table.

> Note If you need to recap your knowledge of LINQ query expressions, turn back to Chapter 20.

The foreach statement iterates through the results of this query and displays the details of each product. The following image shows the results of running this code. (The prices shown are per case, not per individual item.)

![](img/d9ef2aad03011fc9c19e1bfdac39751d_582_0.png)

The DataContext object controls the database connection automatically; it opens the connection immediately prior to fetching the first row of data in the foreach statement and then closes the connection after the last row has been retrieved.

The LINQ to SQL query shown in the preceding example retrieves every column for every row in the Products table. In this case, you can actually iterate through the products collection directly, like this:

```
Table<Product> products = db.GetTable<Product>();
foreach (Product product in products)
{
    ...
}
```

When the **foreach** statement runs, the **DataContext** object constructs a SQL SELECT statement that simply retrieves all the data from the **Products** table. If you want to retrieve a single row in the **Products** table, you can call the **Single** method of the **Products** entity class. **Single** is an extension method that itself takes a method that identifies the row you want to find and returns this row as an instance of the entity class (as opposed to a collection of rows in a **Table** collection). You can specify the method parameter as a lambda expression. If the lambda expression does not identify exactly one row, the **Single** method returns an **InvalidOperationException**. The following code example queries the Northwind database for the product with the **ProductID** value of 27. The value returned is an instance of the **Product** class, and the **Console.WriteLine** statement prints the name of the product. As before, the database connection is opened and closed automatically by the **DataContext** object.

```
Product singleProduct = products.Single(p => p.ProductID == 27);
Console.WriteLine("Name: {0}", singleProduct.ProductName);
```

## Deferred and Immediate Fetching

An important point to emphasize is that by default, LINQ to SQL retrieves the data from the database only when you request it and not when you define a LINQ to SQL query or create a **Table** collection. This is known as **deferred fetching**. In the example shown earlier that displays all of the products from the **Products** table, the **productsQuery** collection is populated only when the **foreach** loop runs. This mode of operation matches that of LINQ when querying in-memory objects; you will always see the most up-to-date version of the data, even if the data changes after you have run the statement that creates the **productsQuery** enumerable collection.

When the **foreach** loop starts, LINQ to SQL creates and runs a SQL SELECT statement derived from the LINQ to SQL query to create an ADO.NET **DataReader** object. Each iteration of the **foreach** loop performs the necessary **GetXXX** methods to fetch the data for that row. After the final row has been fetched and processed by the **foreach** loop, LINQ to SQL closes the database connection.

Deferred fetching ensures that only the data an application actually uses is retrieved from the database. However, if you are accessing a database running on a remote instance of SQL Server, fetching data row by row does not make the best use of network bandwidth. In this scenario, you can fetch and cache all the data in a single network request by forcing immediate evaluation of the LINQ to SQL query. You can do this by calling the **ToList** or **ToArray** extension methods, which fetch the data into a list or array when you define the LINQ to SQL query, like this:

```
var productsQuery = from p in products.ToList()
select p;
```
