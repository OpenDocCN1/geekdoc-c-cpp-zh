![](bbox=[0.12, 0.08, 0.88, 0.21])

Figure 7: Linked list after inserting a new value

While iterating through a linked list in either direction is just as efficient as in the list, accessing an item at a specific index has the time complexity O(n) instead of O(1), because it can't be accessed directly. The list must be iterated through, until the requested index is reached.

Another important aspect of collections in the .NET framework is that they implement interfaces describing the operations they support. Therefore, a lot of code can be written without explicitly specifying a particular implementation of the interface:

```
ICollection<int> collection = new List<int> { 1, 2, 3, 4, 5 };
foreach (var item in collection)
{
    // process items
}
```

This makes it easy to replace one implementation of the interface with another one that better matches the requirements (performance or otherwise). Only an instance of a different type needs to be assigned to the variable and nothing else needs to be changed in the code:

```
ICollection<int> collection = new LinkedList<int>(new[] { 1, 2, 3, 4, 5 });
foreach (var item in collection)
{
    // process items
}
```

There are many different implementations of collection interfaces in the Base Class