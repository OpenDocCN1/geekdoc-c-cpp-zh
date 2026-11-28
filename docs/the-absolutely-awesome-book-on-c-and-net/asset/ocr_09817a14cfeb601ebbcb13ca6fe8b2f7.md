If we try to use an anonymous method instead, the code will still compile:

```
var query = context.Persons.Where(delegate(Person person)
{
    return person.Age > 21;
});
```

It will also compile with a named method:

```
private bool OlderThan21(Person person)
{
    return person.Age > 21;
}
```

```
var query = context.Persons.Where(OlderThan21);
```

However, **the behavior will not be the same.** If we inspect the code in Visual Studio in more detail, we will notice that only in the first example (with the lambda expression argument), the extension method on the `IQueryable<T>` interface is invoked:

```
var query = context.Persons.Where(person => person.Age > 21);
```

![](bbox=[0.3, 0.52, 0.9, 0.58])

Figure 1: `IQueryable<T>.Where` will be invoked

In the latter two examples, the extension method on the `IEnumerable<T>` interface will be invoked instead:

```
var query = context.Persons.Where(delegate(Person person)
{
    return person.Age > 21;
});
```

![](bbox=[0.3, 0.75, 0.9, 0.8])

Figure 2: `IEnumerable<T>.Where` will be invoked

This happens because the compiler treats lambda expressions differently from anonymous and named methods. It can convert them into a special data structure describing the expression (`Expression<Func<T, bool>>`, as visible in the Figure 1). They can then be traversed from code using the expression trees API.

The compiler can't do the same with anonymous and named methods. It can only treat