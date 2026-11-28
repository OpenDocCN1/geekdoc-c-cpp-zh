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