| Collection | Description |
| :--- | :--- |
| List<T> | A list of objects that can be accessed by index, as with an array, but with additional methods with which to search the list and sort the contents of the list. |
| Queue<T> | A first-in, first-out data structure, with methods to add an item to one end of the queue, remove an item from the other end, and examine an item without removing it. |
| PriorityQueue<TElement, TPriority> | A queue that sorts data by priority. Elements of a higher priority are dequeued before those of a lower priority. Elements with the same priority are dequeued in the order in which they were enqueued. |
| Stack<T> | A first-in, last-out data structure with methods to push an item onto the top of the stack, pop an item from the top of the stack, and examine the item at the top of the stack without removing it. |
| LinkedList<T> | A double-ended ordered list, optimized to support insertion and removal at either end. This collection can act like a queue or a stack, but it also supports random access as a list does. |
| HashSet<T> | An unordered set of values that is optimized for fast retrieval of data. It provides set-oriented methods for determining whether the items it holds are a subset of those in another HashSet<T> object as well as computing the intersection and union of HashSet<T> objects. |
| Dictionary<TKey, TValue> | A collection of values that can be identified and retrieved by using keys rather than indexes. |
| SortedList<TKey, TValue> | A sorted list of key/value pairs. The keys must implement the IComparable<T> interfaces. |

The following sections provide a brief overview of these collection classes. Refer to the .NET class library documentation for more details on each class.

# .NET class library collection types

The .NET class library provides another set of collection types in the System.Collections namespace. These are non-generic collections, and they were designed before C# supported generic types. (Generics were added to the version of C# developed for .NET version 2.0) With one exception, these types all store object references, and you are required to perform the appropriate casts when you store and retrieve items. These classes are included for backward compatibility with existing applications, and it is not recommended that you use them when building new solutions. In fact, these classes are not available if you’re building Universal Windows Platform (UWP) apps.

The one class that does not store object references is the BitArray class. This class implements a compact array of Boolean values by using an int; each bit indicates true (1) or false (0). If this sounds familiar, it should; this is very similar to the IntBits struct that you saw in Chapter 16, “Handling binary data and using indexes.” The BitArray class is available to UWP apps.

One other important set of collections is available, which are defined in the System.Collections.Concurrent namespace. These are thread-safe collection classes that you can use when you’re building multithreaded applications. Chapter 24, “Improving response time by performing asynchronous operations,” provides more information on these classes.