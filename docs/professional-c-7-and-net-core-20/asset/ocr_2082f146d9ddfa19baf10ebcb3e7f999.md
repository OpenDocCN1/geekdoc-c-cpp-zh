# Inserting Elements

You can insert elements at a specified position with the Insert method (code file ListSamples/
Program.cs):

```
racers.Insert(3, new Racer(6, "Phil", "Hill", "USA", 3));
```

The method InsertRange offers the capability to insert a number of elements, similar to the AddRange
method shown earlier.

If the index set is larger than the number of elements in the collection, an exception of type
ArgumentOutOfRangeException is thrown.

# Accessing Elements

All classes that implement the IList and IList<T> interface offer an indexer, so you can access the ele-
ments by using an indexer and passing the item number. The first item can be accessed with an index value
0. By specifying racers[3], for example, you access the fourth element of the list:

```
Racer r1 = racers[3];
```

When you use the Count property to get the number of elements, you can do a for loop to iterate through
every item in the collection, and you can use the indexer to access every item (code file ListSamples/
Program.cs):

```
for (int i = 0; i < racers.Count; i++)
{
    Console.WriteLine(racers[i]);
}
```

> NOTE Indexed access to collection classes is available with ArrayList,
> StringCollection, and List<T>.

Because List<T> implements the interface IEnumerable, you can iterate through the items in the collection
using the foreach statement as well (code file ListSamples/Program.cs):

```
foreach (var r in racers)
{
    Console.WriteLine(r);
}
```

> NOTE Chapter 7 explains how the foreach statement is resolved by the compiler to
> make use of the IEnumerable and IEnumerator interfaces.

# Removing Elements

You can remove elements by index or pass the item that should be removed. Here, the fourth element is
removed from the collection:

```
racers.RemoveAt(3);
```

You can also directly pass a Racer object to the Remove method to remove this element. Removing by index
is faster, because here the collection must be searched for the item to remove. The Remove method first
searches in the collection to get the index of the item with the IndexOf method and then uses the index to
remove the item. IndexOf first checks whether the item type implements the interface IEquatable<T>. If