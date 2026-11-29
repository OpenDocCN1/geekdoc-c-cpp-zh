# # Entity Client

Entity Client is a provider that acts as a gateway to entity-level queries in the Entity Framework. You can use this provider to write your queries using Entity SQL, and perform CRUD (Create, Read, Update, Delete) operations on the data exposed by the EDM.

# # Entity SQL

Like T-SQL, Entity SQL is a data store-independent, text-based query language that you can use to perform CRUD operations on data exposed by the EDM. It is not strongly typed like LINQ, but you can use it to compose or build your own dynamic queries, and then execute them.

The following code snippet illustrates how you can use Entity SQL in your application:

```
```csharp
using {EntityConnection entityConnection =
    new EntityConnection("Name=WroxEntities")
    {
        try
        {
            entityConnection.Open();
            EntityCommand entityCommand = entityConnection.CreateCommand();
            entityCommand.CommandText = "WroxEntities.AddNewProduct";
            entityCommand.CommandType = CommandType.StoredProcedure;
            entityCommand.Parameters.AddWithValue("ProductID", 2);
            entityCommand.Parameters.AddWithValue("ProductName", "DELL");
            entityCommand.Parameters.AddWithValue("ProductType", "Laptop");
            entityCommand.Parameters.AddWithValue("Quantity", 150);
            entityCommand.ExecuteNonQuery();
        }
        catch (Exception ex)
        {
            Console.WriteLine("Error: " + ex.ToString());
        }
    }
```
```

# # Object Services

Object Services is an API that allows you to work with your entities exposed by the EDM as in-memory objects, or a collection of in-memory objects. You can use this API to query data from any data source. Also, the Object Services Layer provides the following features:

+   - Change tracking and identity resolution
+   - Lazy loading
+   - Inheritance
+   - Optimistic concurrency

You can also use the Object Services API to query data exposed by the EDM using Entity SQL or LINQ to Entities.