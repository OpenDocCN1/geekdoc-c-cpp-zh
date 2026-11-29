delayed until the time of query. Also, given this behavior, each iteration of results will result in a new database query being executed.

In the following example, the entire contents of the `Products` table is returned twice, once for each `foreach` statement:

```
WroxDataContext dataContext = new WroxDataContext();
var result = from p in dataContext.Products select p;
foreach (var v in result)
{
    Console.WriteLine(v.Name);
}
foreach (var v in result)
{
    Console.WriteLine(v.Name);
}
```

You can get around this limitation by converting the results to a list or an array. This will execute the query and put the results in memory. The following example only executes the query once:

```
WroxDataContext dataContext = new WroxDataContext();
var result = from p in dataContext.Products select p;
var list = result.ToList();
foreach (var v in list)
{
    Console.WriteLine(v.Name);
}
foreach (var v in list)
{
    Console.WriteLine(v.Name);
}
```

The final thing to note here is that, because of the deferred execution model of LINQ to SQL, it is possible to perform a complex, conditional query, and ensure that the actual execution contains the proper data.

For example, consider the following:

```
var result = from p in dataContext.Products select p;
if(orderbyProduct) //Variable declared elsewhere
    result = from r in result orderby r.ProductName select r;
if(orderbyActive) //Variable declared elsewhere
    result = from r in result where r.Active select r;
foreach(var item in result)
    Console.WriteLine(item.Name);
```

If you did not consider deferred execution when looking at this example, it would be assumed that three different database queries would be completed. However, given the way that LINQ filters, the database query is executed once, during the `foreach` loop. This allows you to actually build out a dynamic filter/order condition. This can be especially helpful when working with an advanced search or other configurable search process.

# PARALLEL LINQ (PLINQ)

Parallel LINQ (PLINQ), which is part of the Parallel Extensions Library, is a concurrency execution engine that is used to execute LINQ queries. It was previously known as Parallel Framework Extensions (PFX), and is a managed concurrency library. According to MSDN (http://msdn .microsoft.com/en-us/magazine/cc163329.aspx), “PLINQ is a query execution engine