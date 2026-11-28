But the generated SQL query will be different:

```
SELECT [person].[Id], [person].[Age], [person].[Name], [person].
[Surname]
FROM [Persons] AS [person]
WHERE [person].[Age] > 21
```

Although the same value is returned by the repository method, it is declared to be
of a different type. Because of this, the compiler will bind it to the IEnumerable<T>
extension method instead of the IQueryable<T> extension method. As a result, the
predicate of the external where method is not accessible to the LINQ provider which
therefore cannot include it in the query.

In this specific case, the second example will in most cases perform worse because
more data will be retrieved from the database and the outer Where method will
filter it in-memory afterwards. But the same query could easily be achieved by simply
including the condition from the second predicate in the repository method parameter:

```
var query = GetPersonsEnumerable(person => person.Age > 21 &&
person.Name == "Jane");
```

At the first glance it might seem that returning IEnumerable<T> instead of
IQueryable<T> will reduce flexibility. However, the functionalities of any other
extension methods which could benefit performance if executed remotely (such as
OrderBy, Take, Select...) can also be exposed through the signature of the repository
method without having to declare the return value as IQueryable<T>:

```
public static IEnumerable<Person>
GetPersonsEnumerable(Expression<Func<Person, bool>> predicate, int
maxResults)
{
    return Context.Persons
    .Where(predicate)
    .Take(maxResults);
}
```

Such approach introduces a higher level of control over what the caller can do and
makes the generated queries sent to the data source much more predictable.