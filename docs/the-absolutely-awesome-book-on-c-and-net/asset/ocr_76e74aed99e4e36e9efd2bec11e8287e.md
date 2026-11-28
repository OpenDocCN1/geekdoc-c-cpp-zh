```
var query = persons
    .Where(person => person.Age > 21)
    .OrderByDescending(person => person.Age)
    .Take(1)
    .Select(person => new { person.FirstName, person.LastName });
```

The Skip method is often used in combination with the Take method. It causes a specified number of items at the beginning of the sequence to be skipped. Together with the Take method, it can be used to implement pagination:

```
var query = persons
    .Where(person => person.Age > 21)
    .OrderByDescending(person => person.Age)
    .Skip(10)
    .Take(10)
    .Select(person => new { person.FirstName, person.LastName });
```

With 10 items per page, the above example would return the results for the second page (it would skip the first 10 items and return the second 10).

Although there is no equivalent keyword to be used in the query syntax, it is possible to combine the query syntax with method calls:

```
var query = (
    from person in persons
    where person.Age > 21
    orderby person.Age descending
    select new { person.FirstName, person.LastName }
).Skip(10).Take(10);
```

There are other commonly useful LINQ operations that are only available as extension methods.

+   • The Any method returns true when at least one item in the collection matches the given predicate:

```
var any = persons.Any(person => person.Age > 21);
```

When used without a predicate, the Any method will return true if the collection