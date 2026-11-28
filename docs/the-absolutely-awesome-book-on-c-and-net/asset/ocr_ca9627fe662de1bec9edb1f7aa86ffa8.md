# Q50. How is LINQ query syntax translated to C# method calls?

LINQ query syntax is much more similar to SQL queries when compared to regular C# code.

Although this might not be obvious at first sight, it still compiles down to regular method calls. They are all implemented as extension methods for the `IEnumerable<T>` and `IQueryable<T>` interface.

Let's look at how individual query parts are translated to corresponding method calls.

Projection is implemented by the `Select` method. The mapping is defined with a delegate, usually implemented as a lambda function:

```
var query = persons.Select(person => new { person.FirstName, person.LastName });
```

The above call is equivalent to the following query syntax:

```
var query =
from person in persons
```