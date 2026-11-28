

```csharp
object IEnumerator.Current => Current;
public bool MoveNext()
{
    index++;
    return index < array.Length;
}
```

在这个实现中，当枚举器定位在第一个元素之前或最后一个元素之后时，Current 属性会返回该类型的默认值。接口规范并不要求这样做，因为在这些情况下该值是没有定义的，而且调用方代码甚至不应该访问 Current 属性。

还有另外两个方法需要实现：

```csharp
public void Reset()
{
    index = -1;
}
public void Dispose()
{ }
```

Reset 方法把位置重置回开头。不过，并不要求实现它，调用方代码也不应依赖它。该方法在被调用时可以直接抛出 NotSupportedException。

在我的例子中，Dispose 方法是空的，因为这个类不处理任何非托管资源。否则我就需要在它内部完成所有的清理工作（例如关闭数据库连接）。关于如何正确实现 Dispose 方法，你可以在第 30 章“IDisposable 接口有什么特别之处？”中了解更多内容。

有了所有这些代码之后，一个返回 IEnumerable 的方法现在只需创建一个 ArrayWrapper<T> 类的新实例即可：

```csharp
public static IEnumerable<T> GetArrayWrapper<T>(T[] array) => new ArrayWrapper<T>(array);
```

幸运的是，为了返回一个 IEnumerable，你通常并不需要去实现 IEnumerable 和 IEnumerator 接口。利用 C# 对迭代器的支持，你可以避免编写所有那些代码。使用 yield return 关键字，可以用少得多的代码实现相同的功能：

```csharp
public static IEnumerable<T> GetArrayWrapperWithYield<T>(T[] array)
{
    if (array == null)
    {
        throw new ArgumentNullException(nameof(array));
    }
    for (var index = 0; index < array.Length; index++)
    {
        yield return array[index];
    }
}
```

除了 null 检查之外，该方法只包含一个简单的循环，遍历数组中的元素，并用 yield return 语句逐个返回。每次执行到这一行时，方法的执行都会停下来，直到再次调用所用 IEnumerable 实例的 MoveNext() 方法。编译器会自动生成实现这种功能所需的代码。生成的代码实际上与我们刚才看到的手写的 IEnumerable 接口实现非常相似。

yield return 语法不仅适用于遍历存储在内存中的集合，也同样可以用于从涉及 I/O 操作的外部数据源（例如文件或数据库）中检索数据。

返回值也可以是即时计算出来的，如下例所示：

```csharp
public static IEnumerable<long> GetFibonacciSequence()
{
    yield return 1;
    yield return 1;
    long preprevious = 1;
    long previous = 1;
    while (true)
    {
        var current = preprevious + previous;
        preprevious = previous;
        previous = current;
        yield return current;
    }
}
```

这个方法返回的 IEnumerable 在遍历时会给出斐波那契数列（即每个数都是前两个数之和）。由于所有的值都不是存储在内存中，而是按需计算的，所以理论上这些数可以无限遍历下去（如果我们忽略计算值超过 long 数据类型所能支持的最大值时出现的数值溢出问题）。

尽管这样的实现看起来像是个好主意，但它会给那些不了解实现细节的调用方代码带来问题。当这个方法返回的 IEnumerable 被用在简单的 foreach 循环中时，循环将永远不会退出。如果对它调用 ToArray 或 ToList 这样的 LINQ 方法，也会出现同样的情况。如果 GetFibonacciSequence 方法能接受一个带有循环终止条件的参数（例如最大元素个数或返回的最大值），就会安全得多。

## Q45. 集合类相比数组有哪些优势？

数组在内存中表示为一块连续的内存，其中的各个值存储在彼此相邻的内存位置上。

![](img/b98a38c540857907ae1e7d5272514e49_244_0.png)

图 1：数组的内存表示

这样可以高效地访问各个值，因为数组中每个值的内存位置都可以根据索引轻松计算出来：

```csharp
var array = new[] { 1, 2, 3, 4, 5 };
var item = array[2];
```

该操作的时间复杂度为 O(1)。修改特定索引处的值同样高效：

```csharp
array[2] = 0;
```

另一方面，向数组中插入一个额外的值无法高效实现，其时间复杂度为 O(n)：

```csharp
public static T[] InsertIntoArray<T>(T[] array, int index, T item)
{
    var newArray = new T[array.Length + 1];
    for (int i = 0; i < index; i++)
    {
        newArray[i] = array[i];
    }
    newArray[index] = item;
    for (int i = index + 1; i < newArray.Length; i++)
    {
        newArray[i] = array[i - 1];
    }
    return newArray;
}
```

```csharp
var newArray = InsertIntoArray(array, 2, 0);
```

由于已分配的内存全部被值占满，因此需要分配一块更大的新内存。已有的值必须复制到其中，新值必须插入到正确的位置。由于必须创建一个新数组，任何先前使用该数组的代码仍然持有一个指向原数组（不含新值）的引用，必须更新它，使其指向包含所有元素的新数组。

![](img/b98a38c540857907ae1e7d5272514e49_245_0.png)

图 2：向数组中插入一个值

尽管 List<T> 集合的值同样存储在连续的内存块中，但它至少解决了其中一些不便之处：

它对使用方隐藏了实际的内存表示。即使需要分配新的内存块，仍然可以通过那个不变的、指向同一个 List<T> 实例的引用来访问它。

该类为其他常见操作（例如添加和移除值）实现了方法，使用这些方法时无需了解值在内存中如何存储的内部细节：

```csharp
var list = new List<int> { 1, 2, 3, 4, 5 };
list.Insert(2, 0);
```

为了避免每次向列表中插入元素时都进行新的内存分配，会预先分配一块更大的内存缓冲区。只要其中还有未使用的部分，插入操作就可以避免复制所有值，只需把位于插入值之后的值向后挪动，为它腾出位置：

![](img/b98a38c540857907ae1e7d5272514e49_246_0.png)

图 3：向列表中插入一个值

Insert 操作的时间复杂度仍然是 O(n)，但至少没有内存操作，这意味着垃圾回收器的工作量更少。

在大多数情况下，向列表末尾添加元素的时间复杂度为 O(1)：

```csharp
list.Add(6);
```

![](img/b98a38c540857907ae1e7d5272514e49_246_1.png)

图 4：向列表末尾添加一个元素

只有当已分配的内存全部被占用时，Add 操作的复杂度才会是 O(n)，因为所有元素都必须复制到新的内存缓冲区中：

![](img/b98a38c540857907ae1e7d5272514e49_247_0.png)

图 5：缓冲区已满时向列表末尾添加一个元素

每当发生这种情况时，内存缓冲区的大小都会翻倍。如果我们能够预先预估所需的容量，就可以在创建 List<T> 实例时指定它，从而完全避免内存重新分配：

```csharp
var list = new List<int>(25);
```

基类库中还提供了其他类型的集合。如果我们不需要按索引访问元素，但希望更高效地插入元素，就可以使用 LinkedList<T> 来代替 List<T>：

```csharp
var linkedList = new LinkedList<int>(new[] { 1, 2, 3, 4, 5 });
var secondNode = linkedList.First.Next;
linkedList.AddAfter(secondNode, 0);
```

顾名思义，这些值存储在一个双向链表中：

![](img/b98a38c540857907ae1e7d5272514e49_247_1.png)

图 6：链表的内存表示

要在列表中的任意位置插入一个新值，只需更新它两个相邻节点的引用。这使得时间复杂度为 O(1)：

