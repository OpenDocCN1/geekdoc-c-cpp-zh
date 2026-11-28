```
public int GetHashCode(Person obj)
{
    return obj.Id.GetHashCode();
}
}
```

Just like when overriding the Equals method, the GetHashCode method must match the logic in the Equals method, i.e. it must return the same value for instances which are considered equal by the Equals method.

An instance of such a comparer can be passed to the Distinct method, for example:

```
var persons = new[]
{
    new Person { Id = 1 },
    new Person { Id = 2 },
    new Person { Id = 1 }
});
```

```
var query = persons.Distinct(new PersonComparer()); // .Count() == 2
```

Because of the comparer, the two instances having the same value of the Id property were considered equal, and only one of them was included in the result. If I don't pass in my comparer, all three items will be included in the result (assuming the Equals method is not overridden):

```
var query = persons.Distinct(); // .Count() == 3
```

Set operations available as LINQ extension methods aren't a full replacement for specialized collections implementing the ISet<T> interface. They can be very useful when a different type of collection (not implementing ISet<T>) is required most of the time, but occasionally a single set operation must be performed.

However, LINQ extension methods don't modify the original collection. Their result can only be persisted in a new collection if necessary. In contrast, set operations in classes implementing the ISet<T> interface modify the existing collection. And even when items are added to that collection using the Add method, the Set semantics are preserved, i.e. no item can appear more than once in the collection.