foreach statement to iterate through the set, displaying the name of each product. The output of this code looks like this:

![](bbox=[0.156, 0.133, 0.73, 0.37])

# Deferred and Immediate Fetching Revisited

Earlier in this chapter, I mentioned that LINQ to SQL defers fetching data until the data is actually requested but that you could apply the ToList or ToArray extension method to retrieve data immediately. This technique does not apply to data referenced as EntitySet<TEntity> or EntityRef<TEntity> properties; even if you use ToList or ToArray, the data will still be fetched only when accessed. If you want to force LINQ to SQL to query and fetch referenced data immediately, you can set the LoadOptions property of the DataContext object as follows:

```
DataContext db = new DataContext(...);
Table<Suppliers> suppliers = db.GetTable<Suppliers>();
DataLoadOptions loadOptions = new DataLoadOptions();
loadOptions.LoadWith<Supplier>(s => s.Products);
db.LoadOptions = loadOptions;
var suppliersAndProducts = from s in suppliers
                           select s;
```

The DataLoadOptions class provides the generic LoadWith method. By using this method, you can specify whether an EntitySet<TEntity> property in an instance should be loaded when the instance is populated. The parameter to the LoadWith method is a lambda expression that identifies the related data to retrieve when the data for a table is fetched. The example shown here causes the Products property of each Supplier entity to be populated as soon as the data for each Product entity is fetched rather than being deferred. If you specify the LoadOptions property of the DataContext object together with the ToList or ToArray extension method of a Table collection, LINQ to SQL will load the entire collection as well as the data for the referenced properties for the entities in that collection into memory as soon as the LINQ to SQL query is evaluated.