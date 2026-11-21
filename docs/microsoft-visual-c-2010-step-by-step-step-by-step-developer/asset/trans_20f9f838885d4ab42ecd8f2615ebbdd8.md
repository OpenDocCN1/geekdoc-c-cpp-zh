

| 类 | 描述 |
| :--- | :--- |
| ConcurrentBag<T> | 这是一个用于保存无序项集合的通用类。它包括用于插入 (Add)、移除 (TryTake) 和检查 (TryPeek) 集合中项的方法。这些方法是线程安全的。该集合也是可枚举的，因此你可以使用 foreach 语句遍历其内容。 |
| ConcurrentDictionary<TKey, TValue> | 此类实现了第 18 章“泛型介绍”中描述的泛型 Dictionary<TKey, TValue> 集合类的线程安全版本。它提供了 TryAdd、ContainsKey、TryGetValue、TryRemove 和 TryUpdate 方法，你可以使用这些方法在字典中添加、查询、移除和修改项。 |
| ConcurrentQueue<T> | 此类提供了第 18 章中描述的泛型 Queue<T> 类的线程安全版本。它包括 Enqueue、TryDequeue 和 TryPeek 方法，你可以使用这些方法在队列中添加、移除和查询项。 |
| ConcurrentStack<T> | 这是泛型 Stack<T> 类的线程安全实现，也在第 18 章中描述。它提供了 Push、TryPop 和 TryPeek 等方法，你可以使用这些方法在堆栈中压入、弹出和查询项。 |
| IProducerConsumerCollection<T> | 此接口定义了用于实现表现出生产者/消费者行为的类的方法。生产者向集合添加项，消费者从同一集合读取（并可能移除）项。它常用于定义与本表中接下来描述的 BlockingCollection<T> 类协同工作的类型。IProducerConsumerCollection 接口定义了用于向集合添加 (TryAdd) 项、从集合移除 (TryTake) 项以及获取枚举器 (GetEnumerator) 以使应用程序能够遍历集合的方法。（该接口还定义其他方法和属性。）你可以实现此接口并创建自己的自定义并发集合类。ConcurrentBag<T>、ConcurrentQueue<T> 和 ConcurrentStack<T> 类均实现此接口。 |
| BlockingCollection<T> | 此类对于基于生产者和消费者访问同一集合来构建应用程序非常有用。类型参数引用实现 IProducerConsumerCollection<T> 接口并向其添加阻塞功能的类型。它通过充当线程安全适配器来实现这一功能；它提供 Add 和 Take 等方法，这些方法使用创建和使用前面描述的同步基元的代码来包装对基础集合中 TryAdd 和 TryTake 方法的调用。BlockingCollection<T> 类还可以限制保存在基础集合中的项数。 |

以下代码演示了如何使用 BlockingCollection<T> 对象包装实现 IProducerConsumerCollection 接口的名为 MyCollection<T> 的用户定义类型的实例。它将基础集合中的项数限制为 1000。

```
class MyCollection<T> : IProducerConsumerCollection<T>
{
    // Implementation details not shown
}
...
// Create an instance of MyCollection<T>,
// and wrap it in a BlockingCollection<T> object
MyCollection<int> intCollection = new MyCollection<int>();
BlockingCollection<int> collection = new BlockingCollection<int>(myCollection, 1000);
```

![](img/d9ef2aad03011fc9c19e1bfdac39751d_700_0.png)

> **注意** 你也可以在不指定集合类的情况下实例化 BlockingCollection<T> 对象。在这种情况下，BlockingCollection<T> 对象会在内部创建一个 ConcurrentQueue<T> 对象。

向集合类中的方法添加线程安全性会带来额外的运行时开销，因此这些类不如常规集合类快。在决定是否并行化一组需要访问共享集合的操作时，你需要牢记这一事实。

# 使用并发集合和锁实现线程安全的数据访问

在接下来的一组练习中，你将实现一个使用几何近似法计算圆周率 Pi 的应用程序。最初，你将以单线程方式执行计算；然后你将更改代码以使用并行任务执行计算。在此过程中，你将发现一些需要解决的数据同步问题，并将使用并发集合类和锁来解决这些问题，以确保任务正确协调其活动。

你将实现的算法基于一些简单的数学和统计采样来计算圆周率。如果你绘制一个半径为 r 的圆和一个与圆相切的正方形，则正方形的边长为 2 * r，如下图所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_701_0.png)

正方形的面积 S 计算如下：

(2 * r) * (2 * r)

or

4 * r * r

圆的面积 C 计算如下：

PI * r * r

使用这些面积，你可以按以下方式计算 PI：

4 * C / S

关键在于确定比率 C / S 的值。统计采样就派上用场了。

为此，生成一组位于正方形内的随机点，并计算这些点中有多少个也落在圆内。如果你生成了足够大且随机的样本，则位于圆内的点与位于正方形内（且也在圆内）的点的比率近似于两个图形面积的比率 C / S。你只需计算它们即可。

如何确定一个点是否位于圆内？为了帮助可视化解决方案，在方格纸上绘制正方形，使正方形中心位于原点 (0, 0)。然后你可以生成位于范围 (-r, r) 到 (+r, +r) 内的值对或坐标。你可以通过应用毕达哥拉斯定理来确定这些坐标距原点的距离 d，从而判断任何一组坐标 (x, y) 是否位于圆内。

你可以将 d 计算为 ((x * x) + (y * y)) 的平方根。如果 d 小于或等于圆的半径 r，则坐标 (x, y) 指定圆内的一个点，如下图所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_702_0.png)

你可以进一步简化问题，只生成位于图表右上象限的坐标，这样你只需生成 0 到 r 之间的随机数对。这就是你在练习中将采用的方法。

> > **注意** 本章中的练习旨在运行在具有多核处理器的计算机上。如果你只有单核 CPU，将不会观察到相同的效果。此外，在练习之间不应启动任何其他程序或服务，因为这些可能会影响你看到的结果。

## 使用单线程计算圆周率

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。
- 2. 打开 CalculatePI 解决方案，位于你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 28\\CalculatePI 文件夹中。
- 3. 在解决方案资源管理器中，双击 Program.cs 在代码和文本编辑器窗口中显示该文件。

这是一个控制台应用程序。应用程序的骨架结构已为你创建。

- 4. 向下滚动到文件底部，并检查 Main 方法。它如下所示：

```
static void Main(string[] args)
{
    double pi = SerialPI();
    Console.WriteLine("Geometric approximation of PI calculated serially: {0}", pi);
    Console.WriteLine();
    Console.WriteLine();
    pi = ParallelPI();
    Console.WriteLine("Geometric approximation of PI calculated in parallel: {0}", pi);
}
```

此代码调用 SerialPI 方法，该方法将使用本练习之前描述的几何算法计算 PI。该值作为 double 返回并显示。然后代码调用 ParallelPI 方法，该方法将执行相同的计算，但使用并发任务。显示的结果应与 SerialPI 方法返回的结果完全相同。

- 5. 检查 SerialPI 方法。

```
static double SerialPI()
{
    List<double> pointsList = new List<double>();
    Random random = new Random(SEED);
    int numPointsInCircle = 0;
    Stopwatch timer = new Stopwatch();
    timer.Start();
    try
    {
        // TO DO: Implement the geometric approximation of PI
        return 0;
    }
    finally
    {
        long milliseconds = timer.ElapsedMilliseconds;
        Console.WriteLine("SerialPI complete: Duration: {0} ms", milliseconds);
        Console.WriteLine("Points in pointsList: {0}. Points within circle: {1}", pointsList.Count, numPointsInCircle);
    }
}
```

此方法将生成一大组坐标，并计算每组坐标距原点的距离。集合的大小由 Program 类顶部的常量 NUMPOINTS 指定。此值越大，坐标集合越大，此方法计算的 PI 值就越准确。如果你有足够的内存，可以增加 NUMPOINTS 的值。同样，如果你发现运行应用程序时抛出 OutOfMemoryException 异常，可以降低此值。

