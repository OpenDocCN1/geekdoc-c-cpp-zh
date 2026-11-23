Because of this state, the SaveChanges method creates SQL Insert statements to write every object to the database.

# Object Tracking

You've seen the context knows about added objects. However, the context also needs to know about changes. To know about changes, every object retrieved needs its state in the context. For seeing this in action let's create two different queries that return the same object. The following code snippet defines two different queries where each query returns the same object with the menus as they are stored in the database. Indeed, only one object gets materialized, as with the second query result it is detected that the record returned has the same primary key value as an object already referenced from the context. Verifying whether the references of the variables m1 and m2 are the same results in returning the same object (code file MenuSample/Program.cs):

```
private static void ObjectTracking()
{
    using (var context = new MenuContext())
    {
        var m1 = (from m in context.Menus
                  where m.Text.StartsWith("Con")
                  select m).FirstOrDefault();
        var m2 = (from m in context.Menus
                  where m.Text.StartsWith("Con")
                  select m).FirstOrDefault();
        if (object.ReferenceEquals(m1, m2))
        {
            Console.WriteLine("the same object");
        }
        else
        {
            Console.WriteLine("not the same");
        }
        Console.WriteLine(context);
    }
}
```

The first LINQ query results in a SQL SELECT statement with a LIKE comparison to compare for the string to start with the value Con:

```
SELECT TOP(1) [m].[MenuId], [m].[MenuCardId], [m].[Price], [m].[Text]
FROM [mc].[Menus] AS [m]
WHERE [m].[Text] LIKE 'Con%'
```

With the second LINQ query, the database needs to be consulted as well. Here, a LIKE comparison is done to compare for a in the middle of the text:

```
SELECT TOP(1) [m].[MenuId], [m].[MenuCardId], [m].[Price], [m].[Text]
FROM [mc].[Menus] AS [m]
WHERE [m].[Text] LIKE '%' + 'i' + '%'
```

When you run the application, the same object is written to the console, and only one object is kept with the ChangeTracker. The state is Unchanged:

The same object
type: Menu, state: Unchanged, Consommé Célestine (with shredded pancake)

To not track the objects using queries from the database, you can invoke the AsNoTracking method with the DbSet:

```
var m1 = (from m in context.Menus.AsNoTracking()
          where m.Text.StartsWith("Con")
          select m).FirstOrDefault();
```