If I excluded the Age property from the anonymous type, the code wouldn't compile anymore because subsequent method calls couldn't access that property:

```
var query = persons
.Select(person => new { person.FirstName, person.LastName })
.OrderByDescending(person => person.Age) // won't compile
.Where(person => person.Age > 21);
```

Also, when using method calls, the Select method is of course not required at all if the unchanged source type is to be returned. In the query syntax, such a query must still include the select part:

```
var query =
from person in persons
where person.Age > 21
select person;
```

Direct conversion to method calls would result in the following code:

```
var query = persons
.where(person => person.Age > 21)
.Select(person => person);
```

But since this Select call simply returns each item unmodified, it can be omitted without affecting the result:

```
var query = persons.Where(person => person.Age > 21 );
```

Each LINQ syntax has its own advantages and disadvantages:

+   The query syntax is shorter and often easier to understand.

+   The method syntax is standard C# code. This makes it easier to see what operations will be performed.

However, not all of the LINQ API is available through the query syntax. Many methods must be invoked directly because they don't have an equivalent in the query syntax.

For example, the Take method can be called to limit the maximum number of items returned by a query: