SaveChanges method in the database are undone, although the changes still remain in the cache in your application.

When an OptimisticConcurrencyException exception arises, you can determine which entity caused the conflict by examining the StateEntries property of the exception object. This property holds a collection of ObjectStateEntry objects. The ObjectStateEntry class itself contains a number of properties. The most important are the Entity property, which contains a reference to the entity that caused the conflict; the CurrentValues property, which contains the modified data for the entity; and the OriginalValues property, which contains the data for the entity originally retrieved from the database.

The recommended approach to resolving conflicts is to use the Refresh method to reload the cache from the database and call SaveChanges again. The Refresh method repopulates the original values for a specified entity (passed as the second parameter) with up-to-date values from the database. If the user has made a large number of changes, you might not want to force the user to rekey them. Fortunately, the RefreshMode parameter of the Refresh method enables you to handle this situation. The RefreshMode enumeration defines two values:

+   - **StoreWins** The current values for the entity will be overwritten with the up-to-date values from the database. Any changes made to the entity by the user are lost.
+   - **ClientWins** The current values for the entity will not be overwritten with the values from the database. Any changes made to the entity by the user are retained in the cache and will be propagated to the database the next time SaveChanges is called.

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