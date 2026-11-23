```
Racer r1 = racers[3];
```

Getting the number of elements with the `Count` property, you can do a `for` loop to iterate through every item in the collection, and use the indexer to access every item:

```
for (int i = 0; i < racers.Count; i++)
{
    Console.WriteLine(racers[i]);
}
```

> NOTE Indexed access to collection classes is available with `ArrayList`,
> `StringCollection`, and `List<T>`.

Because `List<T>` implements the interface `IEnumerable`, you can iterate through the items in the collection using the foreach statement as well:

```
foreach (Racer r in racers)
{
    Console.WriteLine(r);
}
```

> NOTE How the foreach statement is resolved by the compiler to make use of the
> `IEnumerable` and `IEnumerator` interfaces is explained in Chapter 6.

Instead of using the foreach statement, the `List<T>` class also offers a `ForEach` method that is declared
with an `Action<T>` parameter:

```
public void ForEach(Action<T> action);
```

The implementation of `ForEach` is shown next. `ForEach` iterates through every item of the collection and
invokes the method that is passed as parameter for every item:

```
public class List<T>: IList<T>
{
    private T[] items;

    //...

    public void ForEach(Action<T> action)
    {
        if (action == null) throw new ArgumentNullException("action");

        foreach (T item in items)
        {
            action(item);
        }
    }

    //...
}
```