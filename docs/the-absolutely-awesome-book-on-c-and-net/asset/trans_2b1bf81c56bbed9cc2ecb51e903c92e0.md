

```
stack.Push(6);
var poppedItem = stack.Pop();
var peekedItem = stack.Peek();
```

尽管这份概览并未涵盖所有可用的集合类，但它仍能为最常见的场景选择合适的集合类提供很好的指导。

## Q47. 并发集合解决了什么问题？

如果你需要在多线程应用程序中使用基类库中的常规泛型类，它们有一个非常重要的缺陷：它们不是线程安全的。

至少，不是完全线程安全的。

虽然它们大多数支持多个并发读取，但不允许并发写入访问。因此，即使是读取操作也不能被认为是线程安全的，因为总有可能有消费者正在执行写操作。

一旦需要修改集合，来自多个线程的任何访问都必须进行同步。实现这种同步最简单的方法就是使用 lock 语句配合一个公共的同步对象：

```
public class DictionaryWithLock<TKey, TValue>
{
    private readonly object syncObject;
    private readonly Dictionary<TKey, TValue> dictionary;

    public DictionaryWithLock()
    {
        syncObject = new object();
        dictionary = new Dictionary<TKey, TValue>();
    }
```

```
public TValue this[TKey key]
{
    get
    {
        lock (syncObject)
        {
            return dictionary[key];
        }
    }
    set
    {
        lock (syncObject)
        {
            dictionary[key] = value;
        }
    }
}
```

```
public void Add(TKey key, TValue value)
{
    lock (syncObject)
    {
        dictionary.Add(key, value);
    }
}
```

尽管这种方法可行，但它远非最优。

对内部字典的所有访问都被完全串行化了，也就是说，只有前一个操作完成后，下一个操作才能开始。由于该集合允许多个并发读取者，如果考虑这一点并仅对写操作限制并发访问，性能可以显著提升。

幸运的是，无需从头实现这一功能。基类库自带 ReaderWriterLockSlim 类，可以用相对简单的方式实现这一特定功能：

```
public class DictionaryWithReaderWriterLock<TKey, TValue>
{
    private readonly ReaderWriterLockSlim dictionaryLock = new ReaderWriterLockSlim();
    private readonly Dictionary<TKey, TValue> dictionary;

    public DictionaryWithReaderWriterLock()
    {
        dictionaryLock = new ReaderWriterLockSlim();
        dictionary = new Dictionary<TKey, TValue>();
    }

    public TValue this[TKey key]
    {
        get
        {
            dictionaryLock.EnterReadLock();
            try
            {
                return dictionary[key];
            }
            finally
            {
                dictionaryLock.ExitReadLock();
            }
        }
        set
        {
            dictionaryLock.EnterWriteLock();
            try
            {
                dictionary[key] = value;
            }
            finally
            {
                dictionaryLock.ExitWriteLock();
            }
        }
    }
}
public void Add(TKey key, TValue value)
{
    dictionaryLock.EnterWriteLock();
    try
    {
        dictionary.Add(key, value);
    }
    finally
    {
        dictionaryLock.ExitWriteLock();
    }
}
```

根据所同步的操作类型，会使用两种不同的锁模式：读取或写入。该类允许任意数量的并发读取操作。另一方面，写锁是独占的，不允许同时有任何其他读取或写入访问。

即使使用 C# 和 .NET 框架提供的同步原语，编写生产级别的同步代码也绝非易事。我的这两个包装类只为少部分操作实现了同步。你至少应该实现完整的 IDictionary<TKey, TValue> 接口，如果不是被包装的 Dictionary<TKey, TValue> 类的所有成员的话。

这与 System.Collections.Concurrent 命名空间中的并发集合所做的事情有些类似。它们提供了集合接口的线程安全实现。然而，线程安全也带来了一些限制：

-   由于同步代码的开销，并发集合在单线程场景下的性能不如其非并发对应集合。因此，只有在需要线程安全时才应该使用它们。
-   除了实现了 IDictionary<TKey, TValue> 接口的 ConcurrentDictionary<TKey, TValue> 之外，并发集合不能直接替代类似的非并发集合。

ConcurrentBag<T> 类是 List<T> 和 HashSet<T> 最接近的替代方案。而且，尽管名称相似，ConcurrentQueue<T> 和 ConcurrentStack<T> 类也没有提供与其非并发对应类 Queue<T> 和 Stack<T> 相同的方法。

并发集合类可以在多线程应用程序中安全使用。除了所实现的集合接口中的成员外，它们还有额外的成员，这些成员在多线程场景中可能很有用：TryAdd、TryGetValue、TryPeek、TryRemove、TryPop、TryTake 等。

不过，使用这些集合时仍有一些小注意事项。例如，ConcurrentDictionary<TKey, TValue> 类包含并非完全原子的方法。接受委托作为参数的 GetOrAdd 和 AddOrUpdate 方法的重载会在同步锁之外调用这些委托。

让我们检查下面这行代码，以理解其影响：

```
var resource = concurrentDictionary.GetOrAdd(newKey, key => ExpensiveResource.Create(key));
```

当字典用作可能创建成本较高、但可以从多个线程安全使用的类的实例的缓存时，这样的方法调用很常见。在不了解 ConcurrentDictionary<TKey, TValue> 实现细节的情况下，人们会假设这行代码要么从缓存中返回一个实例，要么在字典中尚无匹配实例时使用提供的委托创建单个新实例。然后它应在所有后续请求中返回该实例。

然而，由于委托是在同步锁之外被调用的，当键尚未在字典中时，可能有多个不同的线程到达这行代码并调用它。

尽管最终只有一个创建的实例会被存入字典，但创建了多个实例这一事实可能是个问题。至少，如果创建过程耗时较长，就会影响性能。

如果工厂方法对于某个特定的键只应被调用一次，你就需要自己编写额外的同步代码。最简单的方法（但不是性能最好的方法）是使用 lock 语句来防止同时创建多个资源，无论键是什么：

```
var success = concurrentDictionary.TryGetValue(newKey, out var resource);
if (!success)
{
    lock (syncObject)
    {
        // was the resource created by another thread after the check
        // outside of lock?
        if (!concurrentDictionary.TryGetValue(newKey, out resource))
        {
            resource = ExpensiveResource.Create(newKey);
            concurrentDictionary.TryAdd(newKey, resource);
        }
    }
}
```

务必始终仔细阅读所有并发集合类的文档，以了解此类实现细节，这一点很重要。

## Q48. 不可变集合与其他集合有何不同？

不可变集合不包含在基类库中。要使用它们，必须在项目中安装 System.Collections.Immutable NuGet 包。

不可变集合在创建后无法更改。这自动使它们可以在多线程场景中安全使用而无需任何同步代码，因为其他线程无法修改它们并使其内部状态不一致。你可以在即将到来的一章——'C# 支持哪些函数式编程特性？'——中了解不可变类型的其他优点。

这一根本性的设计决策当然会影响不可变集合类的 API。它们没有公共构造函数。不过，仍有两种方法可以创建新实例：

-   可以使用扩展方法将常规集合转换为不可变集合：

```
var immutableList = new[] { 1, 2, 3, 4, 5 }.ToImmutableList();
```

-   一个作为静态属性公开的空集合可以通过

