# Querying a Database by Using LINQ to SQL

In Chapter 20, “Querying In-Memory Data by Using Query Expressions,” you saw how to use LINQ to examine the contents of enumerable collections held in memory. LINQ provides query expressions, which use SQL-like syntax for performing queries and generating a result set that you can then step through. It should come as no surprise that you can use an extended form of LINQ, called LINQ to SQL, for querying and manipulating the contents of a database. LINQ to SQL is built on top of ADO.NET. LINQ to SQL provides a high level of abstraction, removing the need for you to worry about the details of constructing an ADO.NET Command object, iterating through a result set returned by a DataReader object, or fetching data column by column using the various GetXXX methods.

# Defining an Entity Class

You saw in Chapter 20 that using LINQ requires the objects that you are querying to be enumerable; they must be collections that implement the IEnumerable interface. LINQ to SQL can create its own enumerable collections of objects based on classes you define and that map directly to tables in a database. These classes are called entity classes. When you connect to a database and perform a query, LINQ to SQL can retrieve the data identified by your query and create an instance of an entity class for each row fetched.

The best way to explain LINQ to SQL is to see an example. The Products table in the Northwind database consists of columns that contain information about the different aspects of the various products that Northwind Traders sells. The instnwnd.sql script that you ran in the first exercise in this chapter includes a CREATE TABLE statement that looks similar to this (some of the columns, constraints, and other details have been omitted):

```
```sql
CREATE TABLE "Products" (
"ProductID" "int" NOT NULL ,
"ProductName" nvarchar (40 ) NOT NULL ,
"SupplierID" "int" NULL ,
"UnitPrice" "money" NULL,
CONSTRAINT "PK_Products" PRIMARY KEY CLUSTERED ("ProductID"),
CONSTRAINT "FK_Products_Suppliers" FOREIGN KEY ("SupplierID")
REFERENCES "dbo"."Suppliers" ("SupplierID")
)
```
```

You can define an entity class that corresponds to the Products table like this:

```
```csharp
[Table(Name = "Products")]
public class Product
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int ProductID { get; set; }
    [Column(CanBeNull = false)]
    public string ProductName { get; set; }
```
```