```
{
  return Context.Persons.Where(predicate);
}
```

Because the IQueryable<T> interface extends the IEnumerable<T> interface, it would be just as easy to return the latter instead:

```
public static IEnumerable<Person>
GetPersonsEnumerable(Expression<Func<Person, bool>> predicate)
{
  return Context.Persons.Where(predicate);
}
```

Although it might not be obvious, this choice has a few important implications.

It determines to what extent the calling code can affect the generated queries for the remote data source. When an instance of IQueryable<T> is returned by the repository method, the caller has almost full control over the generated query by calling additional IQueryable<T> extension methods on the returned value:

```
var query = GetPersonsQueryable(person => person.Age > 21)
  .Where(person => person.Name == "Jane");
```

The above call would generate the following SQL query if the SQL Server LINQ provider for Entity Framework was used:

```
SELECT [person].[Id], [person].[Age], [person].[Name], [person].
[Surname]
FROM [Persons] AS [person]
WHERE ([person].[Age] > 21) AND ([person].[Name] = N'Jane')
```

The generated SQL query does not only incorporate the predicate argument passed to the repository method, but also the predicate from the additional external Where method call. If you want to prevent that from happening, you should return an instance of IEnumerable<T> instead of the IQueryable<T>. The calling code might look the same:

```
var query = GetPersonsEnumerable(person => person.Age > 21)
  .Where(person => person.Name == "Jane");
```