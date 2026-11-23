
Because this class implements the interface IProducerConsumerCollection<T>, the methods TryAdd() and TryTake() just invoke Enqueue() and TryDequeue().

- ConcurrentStack<T>— Very similar to ConcurrentQueue<T>, just with other item access methods, ConcurrentStack<T> defines the methods Push(), PushRange(), TryPeek(), TryPop(), and TryPopRange(). Internally this class uses a linked list of its items.

- ConcurrentBag<T>— This doesn't define any order to add or take items. This class uses a concept to map threads to arrays used internally and thus tries to reduce locks. The methods to access elements are Add(), TryPeek(), and TryTake().

- ConcurrentDictionary<TKey, TValue>— This is a thread-safe collection of keys and values. TryAdd(), TryGetValue(), TryRemove(), and TryUpdate() are methods to access the members in a non-blocking fashion. Because the items are based on keys and values, ConcurrentDictionary<TKey, TValue> does not implement IProducerConsumerCollection<T>.

- The ConcurrentXXX— These collections are thread-safe in a way to return false if an action is not possible with the current state of threads. You always have to check if adding or taking the item was successful before moving on. You can't trust the collection to fulfill the task.

- BlockingCollection<T>— A collection that blocks and waits until it is possible to do the task by adding or taking the item, BlockingCollection<T> offers an interface to add and remove items with the Add() and Take() methods. These methods block the thread and wait until the task becomes possible.

The Add() method has an overload where you also can pass a CancellationToken. This token allows cancelling a blocking call.

If you do not want the thread to wait for an endless time, and do not want to cancel the call from the outside, the methods TryAdd() and TryTake() are offered as well, where you can also specify a timeout value for the maximum amount of time you would like to block the thread and wait before the call should fail.

- BlockingCollection<T>— This is a decorator to any class implementing the IProducerConsumerCollection<T> interface and by default uses ConcurrentQueue<T>. With the constructor you can also pass any other class that implements IProducerConsumerCollection<T>.

The following code example is a simple demonstration of using the BlockingCollection<T> class with multiple threads. One thread is the producer to write items in the collection with the Add() method, the other thread is the consumer to take items from the collection with the Take() method:

```csharp
var sharedCollection = new BlockingCollection<int>();
var events = new ManualResetEventSlim[2];
var waits = new WaitHandle[2];
for (int i = 0; i < 2; i++)
{
    events[i] = new ManualResetEventSlim(false);
    waits[i] = events[i].WaitHandle;
}

var producer = new Thread(obj =>
{
    var state =
        (Tuple<BlockingCollection<int>, ManualResetEventSlim>)obj;
    var coll = state.Item1;
    var ev = state.Item2;
    var r = new Random();
    for (int i = 0; i < 300; i++)
    {
        coll.Add(r.Next(3000));
    }
    ev.Set();
});
producer.Start(
    Tuple.Create<BlockingCollection<int>, ManualResetEventSlim>(
        sharedCollection, events[0]));
var consumer = new Thread(obj =>
{
    var state =
        (Tuple<BlockingCollection<int>, ManualResetEventSlim>)obj;
    var coll = state.Item1;
    var ev = state.Item2;
    for (int i = 0; i < 300; i++)
    {
        int result = coll.Take();
        ev.Set();
    }
});
consumer.Start(
    Tuple.Create<BlockingCollection<int>, ManualResetEventSlim>(
        sharedCollection, events[1]));
if (!WaitHandle.WaitAll(waits))
    Console.WriteLine("wait failed");
else
    Console.WriteLine("reading/writing finished");
```

code snippet ConcurrentSample/Program.cs

> Using the concurrent collections really gets interesting as soon as multiple threads come into play. This as well as the use of the CancellationToken is shown in Chapter 20. The next chapter also gives information about using the concurrent collections with Parallel LINQ.

## PERFORMANCE

Many collection classes offer the same functionality as others; for example, SortedList offers nearly the same features as SortedDictionary. However, often there’s a big difference in performance. Whereas one collection consumes less memory, the other collection class is faster with retrieval of elements. In the MSDN documentation, you often find performance hints with methods of the collection giving you information about the time the operation represents in big-O notation:

- O(1)
- O(log n)
- O(n)

O(1) means that the time this operation needs is constant no matter how many items are in the collection. For example, the ArrayList has an Add() method with O(1) behavior. No matter how many elements are in the list, it always takes the same time when adding a new element to the end of the list. The Count property gives the number of items, so it is easy to find the end of the list.

O(n) means that for every element in the collection the same amount of additional time is needed.
The Add() method of ArrayList can be an O(n) operation if a reallocation of the collection is required.
Changing the capacity causes the copying of the list, and the time for the copy increases linearly with
every element.

O(log n) means that the time needed for the operation increases with every element in the collection. But
the increase of time for every element is not linear but logarithmic. SortedDictionary<TKey, TValue>
has O(log n) behavior for inserting operations inside the collection; SortedList<TKey, TValue> has O(n)
behavior for the same functionality. Here, SortedDictionary<TKey, TValue> is a lot faster because it is
more efficient to insert elements into a tree structure than into a list.

The following table lists collection classes and their performance for different actions such as adding, inserting,
and removing items. Using this table you can select the best collection class for the purpose of your use.
The left column lists the collection class. The Add column gives timing information about adding items to
the collection. The List<T> and the HashSet<T> classes define Add methods to add items to the collection.
With other collection classes, there's a different method to add elements to the collection; for example, the
Stack<T> class defines a Push() method, and the Queue<T> class defines an Enqueue() method. You can
find this information in the table as well.

If there are multiple big-O values in a cell, the reason is that if a collection needs to be resized, resizing takes
a while. For example, with the List<T> class, adding items needs O(1). If the capacity of the collection is
not large enough and the collection needs to be resized, the resize requires O(n) time. The larger the collection
is, the longer the resize operation takes. It's best to avoid resizes by setting the capacity of the collection
to a value that can hold all elements.

If the cell content is na, this means that this operation is not applicable with this collection type.

| COLLECTION | ADD | INSERT | REMOVE | ITEM | SORT | FIND |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| List<T> | O(1) or O(n) if the collection must be resized | O(n) | O(n) | O(1) | O(n log n), worst case O(n^2) | O(n) |
| Stack<T> | Push(), O(1) or O(n) if the stack must be resized | na | Pop(), O(1) | na | na | na |
| Queue<T> | Enqueue(), O(1) or O(n) if the queue must be resized | na | Dequeue(), O(1) | na | na | na |
| HashSet<T> | O(1) or O(n) if the set must be resized | Add() O(1) or O(n) | O(1) | na | na | na |
| SortedSet<T> | O(1) or O(n) if the set must be resized | Add() O(1) or O(n) | O(1) | na | na | na |
| LinkedList<T> | AddLast() O(1) | AddAfter() O(1) | O(1) | na | na | O(n) |
| Dictionary<TKey, TValue> | O(1) or O(n) | na | O(1) | O(1) | na | na |
| SortedDictionary<TKey, TValue> | O(log n) | na | O(log n) | O(log n) | na | na |
| SortedList<TKey, TValue> | O(n) for unsorted data, O(log n) for end of list, O(n) if resize is needed | na | O(n) | O(log n) to read/write, O(1) if the key is in the list, O(n) if the key is not in the list | na | na |

## SUMMARY

This chapter took a look at working with different kinds of collections. Arrays are fixed in size, but you can use lists for dynamically growing collections. For accessing elements on a first-in, first-out basis, there’s a queue, and there’s a stack for last-in, first-out operations. Linked lists allow for fast inserting and removing of elements but are slow for searching. With keys and value, you can use dictionaries, which are fast for searching and inserting elements. Sets are for unique items and can be ordered (`SortedSet<T>`) or not ordered (`HashSet<T>`). ObservableCollection<T> gives events when items change in the list.

In this chapter, you’ve seen a lot of interfaces and classes and their use for accessing and sorting collections. You’ve also seen some specialized collections, such as `BitArray` and `BitVector32`, which are optimized for working with a collection of bits.

Chapter 11 gives you details about Language Integrated Query (LINQ).
