
![](img/b98a38c540857907ae1e7d5272514e49_248_0.png)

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

There are many different implementations of collection interfaces in the Base Class Library, differing in their memory representation or other implementation details. Additional implementations are provided by third party libraries distributed through NuGet (such as FSharp.Collections, OptimizedPriorityQueue and JB.Common.Collections). If necessary, you can even create your own implementation matching your specific requirements. None of that is possible if the code is using arrays directly.

## Q46. Why are there so many Collection classes and which one should I use?

The Base Class Library contains many different collection classes. Most of them are placed in the System.Collections and the System.Collections.Generic namespaces, but there are quite a few present in other namespaces too. This can make it difficult to decide when to use which collection.

In most cases, only collections in the System.Collections.Generic namespace should be considered.

The collections in System.Collections are all non-generic, originating from the time before Generics was added to C# with the release of the .NET framework 2.0 and C# 2.0. Except when maintaining legacy code, they should be avoided because they don't provide type safety, and when used with value types, display poor performance compared to their generic counterparts.

The collections in other namespaces are highly specialized for specific scenarios and are usually not applicable to code from other problem domains. E.g. the System.Dynamic.ExpandoObject class implements multiple collection interfaces but is primarily meant for implementing dynamic binding (you can read more about dynamic binding in Chapter 21 – “How can dynamic binding be implemented in C#?”).

Even when only looking at generic collections in the System.Collections.Generic namespace, the choice can still seem overwhelming.

Fortunately, the collections can easily be grouped into a few categories based on the interfaces they implement. These determine which operations are supported by a collection and consequently in which scenarios they can be used.

The common interface for collections is the ICollection<T> interface. It inherits from the IEnumerable<T> interface which provides the means for iterating through a collection of items:

```
IEnumerable<int> enumerable = new List<int>() { 1, 2, 3, 4, 5 };
foreach(var item in enumerable)
{
    // process items
}
```

The ICollection<T> interface has the Count property and methods for modifying the collection:

```
ICollection<int> collection = new List<int>() { 1, 2, 3, 4, 5 };
var count = collection.Count;
collection.Add(6);
collection.Remove(2);
collection.Clear();
```

These members should suffice for implementing a simple collection. Three interfaces extend this base interface in different ways to provide additional functionalities.

The IList<T> interface describes collections with items which can be accessed by their index. For this purpose, it adds an indexer for getting and setting a value:

```
IList<int> list = new List<int>() { 1, 2, 3, 4, 5 };
var item = list[2]; // item = 3
list[2] = 6; // list = { 1, 2, 6, 4, 5 }
```

It also includes methods for inserting and removing a value at a specific index:

```
list.Insert(2, 0); // list = { 1, 2, 0, 6, 4, 5 }
list.RemoveAt(2); // list = { 1, 2, 6, 4, 5 }
```

The most commonly used class implementing the IList<T> interface is List<T>. It will work great in most scenarios, but there are other implementations available for more specific requirements. For example, the SynchronizedCollection<T> class has a built-in synchronization object which can be used to make it thread-safe.

The ISet<T> interface describes a set, i.e. a collection of unique items that doesn't guarantee to preserve their order. It also provides an Add method for adding individual items to the collection:

```
ISet<int> set = new HashSet<int> { 1, 2, 3, 4, 5 };
```

```
var added = set.Add(0);
```

However, its Add method will only add the item to the collection if it's not already present in it. The return value will indicate whether the item was added or not.

The rest of the methods in the interface implement different standard set operations from set theory. The following methods modify the collection:

```
ISet<int> set = new HashSet<int> { 1, 2, 3, 4, 5 };
```

```
set.UnionWith(new[] { 5, 6 }); // set = { 1, 2, 3, 4, 5, 6 }
```

```
set.IntersectWith(new[] { 3, 4, 5, 6, 7 }); // set = { 3, 4, 5, 6 }
```

```
set.ExceptWith(new[] { 6, 7 }); // set = { 3, 4, 5 }
```

```
set.SymmetricExceptWith(new[] { 4, 5, 6 }); // set = { 3, 6 }
```

The others only perform tests on the collection and return a Boolean value:

```
ISet<int> set = new HashSet<int> { 1, 2, 3, 4, 5 };
```

```
var isSubset = set.IsSubsetOf(new[] { 1, 2, 3, 4, 5 }); // = true
```

```
var isProperSubset = set.IsProperSubsetOf(new[] { 1, 2, 3, 4, 5 }); // = false
```

```
var isSuperset = set.IsSupersetOf(new[] { 1, 2, 3, 4, 5 }); // = true
var isProperSuperset = set.IsProperSupersetOf(new[] { 1, 2, 3, 4, 5 }); // = false
var equals = set.SetEquals(new[] { 1, 2, 3, 4, 5 }); // = true
var overlaps = set.Overlaps(new[] { 5, 6 }); // = true
```

The most basic implementation of ISet<T> is the HashSet<T> class. If you want the items in the set to be sorted, you can use SortedSet<T> instead. Immutable versions of both are available as well.

IDictionary<TKey, TValue> is the third interface extending the ICollection<T> interface. In contrast to the previous two, this one is for storing key-value pairs instead of standalone values, i.e. it uses KeyValuePair<TKey, TValue> as the generic parameter in ICollection<T>. Its members are designed accordingly. The indexer allows getting and setting the values based on a key, instead of an index:

```
IDictionary<string, string> dictionary = new Dictionary<string, string>
{
    ["one"] = "ena",
    ["two"] = "dva",
    ["three"] = "tri",
    ["four"] = "štiri",
    ["five"] = "pet"
};
```

```
var value = dictionary["two"];
dictionary["zero"] = "nič";
```

The Add method can be used instead of the indexer to add a pair to the collection. Unlike the indexer, it will throw an exception if the key is already in the collection.

```
dictionary.Add("zero", "nič");
```

Of course, there are also methods for checking if a key is in the collection and for removing an existing pair based on its key value:

```
var contains = dictionary.ContainsKey("two");
var removed = dictionary.Remove("two");
```

The latter will return a value indicating whether the key was removed or not. If not, it is because it wasn't in the collection in the first place.

There are also properties available for retrieving separate collections of keys and values:

```
ICollection<string> keys = dictionary.Keys;
ICollection<string> values = dictionary.Values;
```

For scenarios with no special requirements, the Dictionary<TKey, TValue> class is the go-to implementation of the IDictionary<TKey, TValue> interface. Two different implementations are available if keys need to be sorted (SortedDictionary<TKey, TValue> and SortedList<TKey, TValue>), each with its own advantages and disadvantages. Many more implementations of the interface are available in the Base Class Library.

There are two collection classes worth mentioning which unlike the ones we discussed so far don't implement ICollection<T> or any specialized interface derived from it.

The first one is the Queue<T> class which implements a FIFO (first in, first out) collection. Only a single item in it is directly accessible, i.e. the one that's in it for the longest time. The methods for adding and removing an item have standard names for such a data structure.

```
var queue = new Queue<int>(new[] { 1, 2, 3, 4, 5 });
queue.Enqueue(6);
var dequeuedItem = queue.Dequeue();
```

There's also the Peek method which returns the same item as the Dequeue method but leaves it in the collection:

```
var peekedItem = queue.Peek();
```

The second one is the Stack<T> class which is similar to Queue<T>, but it implements a LIFO (last in, first out) collection. The single item that's available in this collection is the one that was most recently added. The methods are named accordingly:

```
var stack = new Stack<int>(new[] { 1, 2, 3, 4, 5 });
```
