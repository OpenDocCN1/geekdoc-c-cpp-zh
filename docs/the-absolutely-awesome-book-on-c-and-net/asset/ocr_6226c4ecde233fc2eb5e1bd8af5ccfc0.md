```
var list2 = new[] { 3, 4, 5 };
```

```
var query = list1.Intersect(list2); // = { 3 }
```

Unlike the previous two methods, the Except method is not symmetric. It takes the first collection as the basis, but skips any items in it which also appear in the second collection:

```
var list1 = new[] { 1, 2, 3 };
```

```
var list2 = new[] { 3, 4, 5 };
```

```
var query = list1.Except(list2); // = { 1, 2 }
```

The last method returning an IEnumerable<T> operates only on a single input collection. The Distinct method removes all duplicates. The result includes each item only once, even if it appears multiple times in the input collection:

```
var list = new[] { 1, 2, 1, 3, 1, 4, 1, 5 };
```

```
var query = list.Distinct(); // = { 1, 2, 3, 4, 5 }
```

All of the methods listed so far have overloads with an additional comparer parameter. If specified, it is used to determine if two items should be considered equal. This can be useful when you can't or don't want to override the Equals method of the class in the collection. For example, you might want to keep the default Equals method implementation (which only treats the same instance as equal) but be able to compare the instances based on the value of one or more properties.

The comparer must implement the IEqualityComparer<T> interface:

```
public class PersonComparer : IEqualityComparer<Person>
{
    public bool Equals(Person x, Person y)
    {
        return x.Id == y.Id;
    }
}
```