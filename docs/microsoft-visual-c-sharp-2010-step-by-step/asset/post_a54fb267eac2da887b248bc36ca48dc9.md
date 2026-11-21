
LINQ to Entities supports most of the standard LINQ query operators, although there are a few exceptions described in the documentation supplied with Visual Studio 2010. You can join data from multiple tables, order the results, and perform operations such as grouping data and calculating aggregate values. For more information, refer back to Chapter 20, “Querying In-Memory Data by Using Query Expressions.”

The next step in the Suppliers application is to provide functionality enabling the user to modify the details of products, remove products, and create new products. Before you can do that, you need to learn how to use the Entity Framework to update data.

## Using Data Binding to Modify Data

The Entity Framework provides a two-way communication channel with a database. You have seen how to use data binding with the Entity Framework to fetch data, but you can also modify the information you have retrieved and send these changes back to the database.

### Updating Existing Data

When you retrieve data by using an ObjectContext object, the objects created from this data are held in an in-memory cache within the application. You can change the values of objects held in this cache in exactly the same way that you change the values in any ordinary object—by setting their properties. However, updating an object in memory does not update the database. To persist changes to the database, you need to generate the appropriate SQL UPDATE commands and arrange for them to be executed by the database server. You can do this quite easily with the Entity Framework. The following code fragment shows a LINQ to Entities query that fetches product number 14. The code then changes the name of the product to “Bean Curd” (product 14 was originally named “Tofu” in the Northwind database) and sends the change back to the database:

```
NorthwindEntities northwindContext = new NorthwindEntities();
Product product = northwindContext.Products.Single(p => p.ProductID == 14);
product.ProductName = "Bean Curd";
northwindContext.SaveChanges();
```

The key statement in this code example is the call to the SaveChanges method of the ObjectContext object. (Remember that NorthwindEntities inherits from ObjectContext.) When you modify the information in an entity object that was populated by running a query, the ObjectContext object managing the connection that was used to run the original query tracks the changes you make to the data. The SaveChanges method propagates these changes back to the database. Behind the scenes, the ObjectContext object constructs and executes a SQL UPDATE statement.

If you fetch and modify several products, you need to call SaveChanges only once, after the final modification. The SaveChanges method batches all of the updates together. The ObjectContext object creates a database transaction and performs all of the SQL UPDATE statements within this transaction. If any of the updates fail, the transaction is aborted, all the changes made by the SaveChanges method are rolled back in the database, and the SaveChanges method throws an exception. If all the updates succeed, the transaction is committed, and the changes become permanent in the database. You should note that if the SaveChanges method fails, only the database is rolled back; your changes are still present in the entity objects in memory. The exception thrown when the SaveChanges method fails provides some information on the reason for the failure. You can attempt to rectify the problem and call SaveChanges again.

The ObjectContext class also provides the Refresh method. With this method, you can repopulate EntityObject collections in the cache from the database and discard any changes you have made. You use it like this:

```
northwindContext.Refresh(RefreshMode.StoreWins, northwindContext.Products);
```

The first parameter is a member of the System.Data.Objects.RefreshMode enumeration. Specifying the value RefreshMode.StoreWins forces the data to be refreshed from the database. The second parameter is the entity in the cache to be refreshed.

> Tip: Change tracking is a potentially expensive operation for an ObjectContext object to perform. If you know that you are not going to modify data (if for example your application generates a read-only report), you can disable change tracking for an EntityObject object by setting the MergeOption property to MergeOption.NoTracking, like this:
> northwindContext.Suppliers.MergeOption = MergeOption.NoTracking;
> You can make changes to an entity that has change tracking disabled, but these changes will not be saved when you call SaveChanges, and they will be lost when the application exits.

## Handling Conflicting Updates

There could be any number of reasons why an update operation fails, but one of the most common causes is conflicts occurring when two users attempt to update the same data simultaneously. If you think about what happens when you run an application that uses the Entity Framework, you can see that there is plenty of scope for conflict. When you retrieve data through an ObjectContext object, it is cached in the memory of your application. Another user could perform the same query and retrieve the same data. If you both modify the data and then you both call the SaveChanges method, one of you will overwrite changes made by the other in the database. This phenomenon is known as a lost update.

This phenomenon occurs because the Entity Framework implements optimistic concurrency. In other words, when it fetches data from a database it does not lock that data in the database. This form of concurrency enables other users to access the same data at the same time, but it assumes that the probability of two users changing the same data is small (hence the term optimistic concurrency)

The opposite of optimistic concurrency is pessimistic concurrency. In this scheme, all data is locked in the database as it is fetched and no other concurrent users can access it. This approach guarantees that you will not lose any changes, but it is somewhat extreme.

The Entity Framework does not directly support pessimistic concurrency. Instead, it provides a middle ground. Each item in an EntityObject class has a property called Concurrency Mode. By default, the Concurrency Mode is set to None, but you can change it to Fixed by using the Entity Framework designer. The following image shows the entity model you built earlier. The user has clicked the ProductName item in the Product entity and has changed the Concurrency Mode property to Fixed in the Properties window.

![](img/463ad6792591f4a313df4fe3bda5f9d3_615_0.png)

When an application modifies the value in the ProductName property in an instance of the Products EntityObject class, the Entity Framework keeps a copy of the original value of this property in the cache. When you set the Concurrency Mode for a property, when the application calls the SaveChanges method of the ObjectContext object, the Entity Framework uses the cached copy of the original value to verify that the column in the corresponding row in the database has not been changed by another user since it was fetched. If it has not, the row is updated. If the column has changed, the SaveChanges method stops and throws an OptimisticConcurrencyException exception. When this happens, all changes made by the SaveChanges method in the database are undone, although the changes still remain in the cache in your application.

When an OptimisticConcurrencyException exception arises, you can determine which entity caused the conflict by examining the StateEntries property of the exception object. This property holds a collection of ObjectStateEntry objects. The ObjectStateEntry class itself contains a number of properties. The most important are the Entity property, which contains a reference to the entity that caused the conflict; the CurrentValues property, which contains the modified data for the entity; and the OriginalValues property, which contains the data for the entity originally retrieved from the database.

The recommended approach to resolving conflicts is to use the Refresh method to reload the cache from the database and call SaveChanges again. The Refresh method repopulates the original values for a specified entity (passed as the second parameter) with up-to-date values from the database. If the user has made a large number of changes, you might not want to force the user to rekey them. Fortunately, the RefreshMode parameter of the Refresh method enables you to handle this situation. The RefreshMode enumeration defines two values:

- **StoreWins** The current values for the entity will be overwritten with the up-to-date values from the database. Any changes made to the entity by the user are lost.
- **ClientWins** The current values for the entity will not be overwritten with the values from the database. Any changes made to the entity by the user are retained in the cache and will be propagated to the database the next time SaveChanges is called.

The following code shows an example that attempts to modify the name of the product in the Products ObjectSet with the ProductID of 14, and then save this change to the database. If another user has already modified this same data, the OptimisticConcurrencyException handler refreshes the original values in the cache, but it retains the modified data in the current values in the cache, and then calls SaveChanges again.

```
NorthwindEntities northwindContext = new NorthwindEntities();

try
{
    Product product = northwindContext.Products.Single(p => p.ProductID == 14);
    product.ProductName = "Bean Curd";
    northwindContext.SaveChanges();
}
catch (OptimisticConcurrencyException ex)
{
    northwindContext.Refresh(RefreshMode.ClientWins, northwindContext.Products);
    northwindContext.SaveChanges();
}
```
