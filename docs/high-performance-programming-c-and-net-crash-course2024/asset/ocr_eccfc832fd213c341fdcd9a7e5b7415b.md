# - Batch Processing for Database Queries:

```
'''csharp
// Example 4: Batch Processing Database Queries

public void ProcessBatchOfData(List<DataItem> data)
{
    using (var dbContext = new MyDbContext())
    {

        dbContext.DataItems.AddRange(data); // Batch insert

        dbContext.SaveChanges(); // Commit changes in batch
    }
}
...
```

Batch processing reduces database round-trips by inserting or updating multiple records in a single operation, improving data access performance.