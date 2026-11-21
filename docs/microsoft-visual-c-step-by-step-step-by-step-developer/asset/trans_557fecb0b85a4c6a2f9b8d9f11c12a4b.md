

## List<T> 集合类

泛型 `List<T>` 类是集合类中最简单的一种。你可以像使用数组一样使用它。你可以使用普通的数组表示法（即方括号和元素索引）来引用 `List<T>` 集合中的现有元素，但不能使用数组表示法添加新元素。不过，总体而言，`List<T>` 类比数组提供了更多灵活性，旨在克服数组表现出的以下限制：

- 如果要调整数组大小，必须创建一个新数组，复制元素（如果新数组更小，则省略一些元素），然后更新对原始数组的所有引用，使其指向新数组。
- 如果要从数组中删除一个元素，必须将所有后续元素向前移动一位。即使这样做也并不完全可行，因为最终会得到最后一个元素的两个副本。
- 如果要向数组中插入一个元素，必须将元素向后移动一位以腾出空位。不过，这样会丢失数组的最后一个元素！

`List<T>` 集合类的以下功能解决了这些限制：

- 创建 `List<T>` 集合时无需指定其容量；它会随元素的添加而动态增长和缩小。这种动态行为会带来一定的开销，如果需要，可以指定初始大小。不过，如果超出此大小，`List<T>` 集合会根据需要自行增长。
- 可以使用 Remove 方法从 `List<T>` 集合中删除指定元素。`List<T>` 集合会自动重新排序其元素并关闭空隙。你也可以使用 RemoveAt 方法删除 `List<T>` 集合中指定位置的项。
- 可以使用 Add 方法将元素添加到 `List<T>` 集合的末尾。你需要提供要添加的元素。`List<T>` 集合会自动调整自身大小。
- 可以使用 Insert 方法将元素插入 `List<T>` 集合的中间。同样，`List<T>` 集合会自动调整自身大小。
- 可以通过调用 Sort 方法轻松对 `List<T>` 对象中的数据进行排序。

> **注意** 与数组一样，如果使用 foreach 遍历 `List<T>` 集合，则不能使用迭代变量修改集合的内容。此外，不能在遍历 `List<T>` 集合的 foreach 循环中调用 Remove、Add 或 Insert 方法；任何此类尝试都会导致 `InvalidOperationException` 异常。

下面的示例展示了如何创建、操作和遍历 `List<int>` 集合的内容：

```
using System;
using System.Collections.Generic;
...
List<int> numbers = new List<int>();
// Fill the List<int> by using the Add method
foreach (int number in new int[]{10, 9, 8, 7, 6, 5, 4, 3, 2, 1})
{
    numbers.Add(number);
}

// Insert an element in the penultimate position in the list, and move the last item up
// The first parameter is the position; the second parameter is the value being inserted
numbers.Insert(numbers.Count-1, 99);

// Remove the first element whose value is 7 (the 4th element, index 3)
numbers.Remove(7);

// Remove the element that's now the 7th element
numbers.RemoveAt(6);

// Iterate the remaining 11 elements using a for statement
Console.WriteLine("Iterating using a for statement:");
for (int i = 0; i < numbers.Count; i++)
{
    int number = numbers[i]; // Note the use of array syntax
    Console.WriteLine(number);
}

// Iterate the same 11 elements using a foreach statement
Console.WriteLine("\nIterating using a foreach statement:");
foreach (int number in numbers)
{
    Console.WriteLine(number);
}
```

此代码的输出如下：

```
Iterating using a for statement:
10
9
8
7
6
5
4
3
2
99
1
Iterating using a foreach statement:
10
9
8
7
6
5
4
3
2
99
1
```

> 注意 确定 `List<T>` 集合中元素数量的方式与查询数组中的项数不同。使用 `List<T>` 集合时，检查 `Count` 属性；使用数组时，检查 `Length` 属性。

## LinkedList<T> 集合类

`LinkedList<T>` 集合类实现了双向链表。列表中的每个项都保存该项的值，以及对列表中下一项（`Next` 属性）和前一项（`Previous` 属性）的引用。列表开头的项的 `Previous` 属性设置为 `null`，列表末尾的项的 `Next` 属性设置为 `null`。

与 `List<T>` 类不同，`LinkedList<T>` 不支持使用数组表示法来插入或检查元素。相反，你可以使用 `AddFirst` 方法在列表开头插入元素，将之前的第一个项向后移动，并将其 `Previous` 属性设置为引用新项。同样，你可以使用 `AddLast` 方法在列表末尾插入元素，将之前最后一个项的 `Next` 属性设置为引用新项。你还可以使用 `AddBefore` 和 `AddAfter` 方法在列表中指定项之前或之后插入元素。（必须先检索该项。）

可以通过查询 `First` 属性来查找 `LinkedList<T>` 集合中的第一个项，查询 `Last` 属性将返回列表中最后一项的引用。要遍历链表，可以从一端开始，逐个检查 `Next` 或 `Previous` 引用，直到找到该属性值为 `null` 的项为止。或者，可以使用 `foreach` 语句，它会正向遍历 `LinkedList<T>` 对象并在末尾自动停止。可以使用 `Remove`、`RemoveFirst` 和 `RemoveLast` 方法从 `LinkedList<T>` 集合中删除项。

下面的示例展示了 `LinkedList<T>` 集合的实际运行情况。请注意，使用 `for` 语句遍历列表的代码会逐个检查 `Next`（或 `Previous`）引用，仅在到达表示列表末尾的 `null` 引用时停止：

```
using System;
using System.Collections.Generic;
...
LinkedList<int> numbers = new LinkedList<int>();
// Fill the List<int> by using the AddFirst method
foreach (int number in new int[] { 10, 8, 6, 4, 2 })
{
    numbers.AddFirst(number);
}
// Iterate using a for statement
Console.WriteLine("Iterating using a for statement:");
for (LinkedListNode<int> node = numbers.First; node is not null; node = node.Next)
{
    int number = node.Value;
    Console.WriteLine(number);
}
// Iterate using a foreach statement
Console.WriteLine("\nIterating using a foreach statement:");
foreach (int number in numbers)
{
    Console.WriteLine(number);
}

// Iterate backward
Console.WriteLine("\nIterating list in reverse order:");
for (LinkedListNode<int> node = numbers.Last; node is not null; node = node.Previous)
{
    int number = node.Value;
    Console.WriteLine(number);
}
```

此代码生成的输出如下：

```
Iterating using a for statement:
2
4
6
8
10
Iterating using a foreach statement:
2
4
6
8
10
Iterating list in reverse order:
10
8
6
4
2
```

## Queue<T> 集合类

`Queue<T>` 类实现了先进先出（FIFO）机制。元素在队列尾部插入（Enqueue 操作），并在队列头部移除（Dequeue 操作）。

下面的代码展示了 `Queue<int>` 集合及其常见操作的示例：

```
using System;
using System.Collections.Generic;
...
// fill the queue
Console.WriteLine("Populating the queue:");
foreach (int number in new int[]{9, 3, 7, 2})
{
    numbers.Enqueue(number);
    Console.WriteLine($"{number} has joined the queue");
}
// iterate through the queue
Console.WriteLine("\n The queue contains the following items:");
foreach (int number in numbers)
{
    Console.WriteLine(number);
}

// empty the queue
Console.WriteLine("\n Draining the queue:");
while (numbers.Count > 0)
{
    int number = numbers.Dequeue();
    Console.WriteLine($"{number} has left the queue");
}
```

此代码的输出如下：

Populating the queue:
9 已加入队列
3 已加入队列
7 已加入队列
2 已加入队列
The queue contains the following items:
9
3
7
2
Draining the queue:
9 已离开队列
3 已离开队列
7 已离开队列
2 已离开队列

## PriorityQueue<TElement, TPriority> 集合类

`PriorityQueue<TElement, TPriority>` 类扩展了 `Queue<T>` 类的概念，为每个排队元素关联一个优先级。该类接受两个类型参数：第一个是排队元素的类型，第二个指示优先级的类型（通常是 int，但可以是任何可比较类型）。元素在队列尾部入队，但如果其优先级高于那些元素，则可以比存活时间更长的元素更早出队。所有具有相同优先级的元素都按与普通队列相同的顺序入队和出队。

下面的代码展示了一个示例，说明不同优先级的元素如何入队和出队。优先级值较低的元素具有更高的优先级（优先级为 1 的元素会在优先级为 2 的元素之前出队）：

```
using System;
using System.Collections.Generic;
...
// Create the queue
// The data items are strings. The second type parameter (an int) indicates the priority
// PriorityQueue<string, int> messages = new PriorityQueue<string, int>();

// Add messages with different priorities to the queue
messages.Enqueue("Twos", 1);
```

