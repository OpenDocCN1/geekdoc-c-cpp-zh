

因为此类实现了接口 IProducerConsumerCollection<T>，所以方法 TryAdd() 和 TryTake() 仅调用 Enqueue() 和 TryDequeue()。

- ConcurrentStack<T>— 与 ConcurrentQueue<T> 非常相似，只是具有其他项访问方法，ConcurrentStack<T> 定义了方法 Push()、PushRange()、TryPeek()、TryPop() 和 TryPopRange()。此类在内部使用其项的链表。

- ConcurrentBag<T>— 此类不定义添加或获取项的任何顺序。此类使用一种概念将线程映射到内部使用的数组，从而尝试减少锁。访问元素的方法是 Add()、TryPeek() 和 TryTake()。

- ConcurrentDictionary<TKey, TValue>— 这是一个线程安全的键值对集合。TryAdd()、TryGetValue()、TryRemove() 和 TryUpdate() 是以非阻塞方式访问成员的方法。因为项基于键和值，ConcurrentDictionary<TKey, TValue> 不实现 IProducerConsumerCollection<T>。

- ConcurrentXXX 系列集合— 这些集合的线程安全方式是：如果当前线程状态无法执行操作，则返回 false。在继续之前，你始终需要检查添加或获取项是否成功。你不能信任集合来完成任务。

- BlockingCollection<T>— 一个阻塞并等待直到可以通过添加或获取项来完成任务的集合，BlockingCollection<T> 提供了一个使用 Add() 和 Take() 方法添加和移除项的接口。这些方法阻塞线程并等待直到任务成为可能。

Add() 方法具有一个重载，你也可以传递一个 CancellationToken。此令牌允许取消阻塞调用。

如果你不希望线程无限期等待，并且不希望从外部取消调用，还提供了 TryAdd() 和 TryTake() 方法，你可以在其中指定超时值，即在调用失败前希望阻塞线程并等待的最长时间。

- BlockingCollection<T>— 这是对任何实现 IProducerConsumerCollection<T> 接口的类的装饰器，默认使用 ConcurrentQueue<T>。通过构造函数，你也可以传递任何其他实现 IProducerConsumerCollection<T> 的类。

以下代码示例演示了使用多个线程的 BlockingCollection<T> 类。一个线程是生产者，使用 Add() 方法向集合中写入项，另一个线程是消费者，使用 Take() 方法从集合中获取项：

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

代码片段 ConcurrentSample/Program.cs

> 当多个线程参与时，使用并发集合才变得真正有趣。第 20 章还展示了 CancellationToken 的用法。下一章还介绍了如何将并发集合与并行 LINQ 一起使用。

## 性能

许多集合类提供与其他类相同的功能；例如，SortedList 提供与 SortedDictionary 几乎相同的功能。但是，性能通常存在很大差异。一个集合占用内存较少，而另一个集合类在检索元素时更快。在 MSDN 文档中，你经常会在集合的方法中找到性能提示，这些方法会以大 O 表示法告诉你操作所需的时间：

- O(1)
- O(log n)
- O(n)

O(1) 表示无论集合中有多少项，此操作所需的时间都是恒定的。例如，ArrayList 具有一个具有 O(1) 行为的 Add() 方法。无论列表中有多少元素，在列表末尾添加新元素始终需要相同的时间。Count 属性给出项数，因此很容易找到列表的末尾。

O(n) 表示集合中的每个元素都需要相同的额外时间。
如果需要重新分配集合，ArrayList 的 Add() 方法可能是 O(n) 操作。
更改容量会导致列表复制，复制所需时间随每个元素线性增加。

O(log n) 表示操作所需时间随集合中每个元素而增加。但是，每个元素的时间增加不是线性的，而是对数的。SortedDictionary<TKey, TValue> 对集合内的插入操作具有 O(log n) 行为；SortedList<TKey, TValue> 对相同功能具有 O(n) 行为。在这里，SortedDictionary<TKey, TValue> 要快得多，因为将元素插入树结构比插入列表更高效。

下表列出了集合类及其在添加、插入和移除项等不同操作上的性能。使用此表，你可以为自己的用途选择最佳的集合类。左列列出集合类。Add 列提供关于向集合添加项的时序信息。List<T> 和 HashSet<T> 类定义 Add 方法以向集合添加项。对于其他集合类，添加元素的方法不同；例如，Stack<T> 类定义 Push() 方法，Queue<T> 类定义 Enqueue() 方法。你也可以在表中找到此信息。

如果单元格中有多个大 O 值，原因是如果集合需要调整大小，调整大小需要一段时间。例如，对于 List<T> 类，添加项需要 O(1)。如果集合的容量不够大且集合需要调整大小，则调整大小需要 O(n) 时间。集合越大，调整大小操作所需时间越长。最好通过将集合的容量设置为可以容纳所有元素的值来避免调整大小。

如果单元格内容是 na，则表示此操作不适用于此集合类型。

| 集合 | 添加 | 插入 | 移除 | 项 | 排序 | 查找 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| List<T> | O(1) 或如果集合必须调整大小则为 O(n) | O(n) | O(n) | O(1) | O(n log n)，最坏情况 O(n^2) | O(n) |
| Stack<T> | Push()，O(1) 或如果堆栈必须调整大小则为 O(n) | na | Pop()，O(1) | na | na | na |
| Queue<T> | Enqueue()，O(1) 或如果队列必须调整大小则为 O(n) | na | Dequeue()，O(1) | na | na | na |
| HashSet<T> | O(1) 或如果集合必须调整大小则为 O(n) | Add() O(1) 或 O(n) | O(1) | na | na | na |
| SortedSet<T> | O(1) 或如果集合必须调整大小则为 O(n) | Add() O(1) 或 O(n) | O(1) | na | na | na |
| LinkedList<T> | AddLast() O(1) | AddAfter() O(1) | O(1) | na | na | O(n) |
| Dictionary<TKey, TValue> | O(1) 或 O(n) | na | O(1) | O(1) | na | na |
| SortedDictionary<TKey, TValue> | O(log n) | na | O(log n) | O(log n) | na | na |
| SortedList<TKey, TValue> | 对于未排序数据为 O(n)，对于列表末尾为 O(log n)，如果需要调整大小则为 O(n) | na | O(n) | O(log n) 用于读/写，如果键在列表中则为 O(1)，如果键不在列表中则为 O(n) | na | na |

## 摘要

本章介绍了使用不同类型的集合。数组的大小是固定的，但你可以使用列表来创建动态增长的集合。对于先进先出的元素访问，有队列；对于后进先出的操作，有栈。链表允许快速插入和移除元素，但搜索速度慢。使用键和值，可以使用字典，字典在搜索和插入元素方面很快。集合用于唯一项，可以是有序的（`SortedSet<T>`）或无序的（`HashSet<T>`）。ObservableCollection<T> 在列表中的项更改时提供事件。

在本章中，你已经了解了大量用于访问和排序集合的接口和类。你还了解了一些专用集合，例如 `BitArray` 和 `BitVector32`，它们针对处理位集合进行了优化。

第 11 章将介绍语言集成查询 (LINQ) 的详细信息。

