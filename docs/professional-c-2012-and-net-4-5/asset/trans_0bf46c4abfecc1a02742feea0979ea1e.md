

NOTE Dictionary<TKey, TValue> 类仅支持每个键一个值。使用来自 System.Linq 命名空间的 Lookup<TKey, TElement> 类，可以为单个键设置多个值。这些类在第 10 章“集合”中有详细介绍。

使用复合 from 查询，车手和汽车的序列会被展平，并创建带有 Car 和 Racer 属性的匿名类型。使用返回的 Lookup，键应为引用汽车的 string 类型，值应为 Racer 类型。要进行此选择，可以将键和元素选择器传递给 ToLookup 方法的一个重载。键选择器引用 Car 属性，元素选择器引用 Racer 属性：

```
var racers = from r in Formula1.GetChampions()
             from c in r.Cars
             select new
             {
                 Car = c,
                 Racer = r
             }).ToLookup(car => car.Car, car => car.Racer);

if (racers.Contains("Williams"))
{
    foreach (var williamsRacer in racers["Williams"])
    {
        Console.WriteLine(williamsRacer);
    }
}
```

此处显示了使用 Lookup 类的索引器访问的所有“Williams”冠军的结果：

Alan Jones
Keke Rosberg
Nigel Mansell
Alain Prost
Damon Hill
Jacques Villeneuve

如果需要对未类型化集合（例如 ArrayList）使用 LINQ 查询，可以使用 Cast 方法。在以下示例中，基于 Object 类型的 ArrayList 集合被填充为 Racer 对象。为了能够定义强类型化查询，可以使用 Cast 方法：

```
var list = new System.Collections.ArrayList(Formula1.GetChampions())
           as System.Collections.ICollection;

var query = from r in list.Cast<Racer>()
            where r.Country == "USA"
            orderby r.Wins descending
            select r;

foreach (var racer in query)
{
    Console.WriteLine("{0:D}", racer);
}
```

## 生成运算符

生成运算符 Range、Empty 和 Repeat 不是扩展方法，而是返回序列的普通静态方法。在 LINQ to Objects 中，这些方法可通过 Enumerable 类使用。

你是否需要填充一个数字范围？使用 Range 方法再简单不过了。该方法的第一个参数接收起始值，第二个参数接收项数：

```
var values = Enumerable.Range(1, 20);
foreach (var item in values)
{
    Console.Write("{0} ", item);
}
Console.WriteLine();
```

> NOTE Range 方法不返回按定义填充了值的集合。
> 该方法执行延迟查询，类似于其他方法。它返回一个 RangeEnumerator，该枚举器仅对递增的值执行 yield return。

当然，结果现在如下所示：

1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20

可以将结果与其他扩展方法组合以获得不同的结果——例如，使用 Select 扩展方法：

```
var values = Enumerable.Range(1, 20).Select(n => n * 3);
```

Empty 方法返回一个不返回值的迭代器。这可用于需要集合的参数，此时可以传递一个空集合。

Repeat 方法返回一个迭代器，该迭代器返回相同值指定的次数。

## 并行 LINQ

System.Linq 命名空间中的 ParallelEnumerable 类用于将查询工作拆分到多个线程。虽然 Enumerable 类为 IEnumerable<T> 接口定义了扩展方法，但 ParallelEnumerable 类的大多数扩展方法都是针对 ParallelQuery<TSource> 的。一个重要的例外是 AsParallel 方法，它扩展 IEnumerable<TSource> 并返回 ParallelQuery<TSource>，因此普通集合类可以以并行方式进行查询。

### 并行查询

要演示并行 LINQ (PLINQ)，需要一个大型集合。对于小型集合，如果集合适合 CPU 缓存，则看不到任何效果。在以下代码中，一个大型 int 集合被填充随机值（代码文件 ParallelLinqSample/Program.cs）：

```
static IEnumerable<int> SampleData()
{
    const int arraySize = 10000000;
    var r = new Random();
    return Enumerable.Range(0, arraySize).Select(x => r.Next(100)).ToList();
}
```

现在可以使用 LINQ 查询来筛选数据、执行一些计算并获取筛选数据的平均值。该查询使用 where 子句定义筛选器，仅汇总值小于 20 的项，然后调用聚合函数 sum。与迄今看到的 LINQ 查询的唯一区别是对 AsParallel 方法的调用：

```csharp
var res = (from x in data.AsParallel()
           where Math.Log(x) < 4
           select x).Average();
```

与已显示的 LINQ 查询一样，编译器会更改语法以调用 AsParallel、Where、Select 和 Average 方法。AsParallel 由 ParallelEnumerable 类定义，用于扩展 IEnumerable<T> 接口，因此可以用简单数组调用它。AsParallel 返回 ParallelQuery<TSource>。由于返回类型，编译器选择的 Where 方法是 ParallelEnumerable.Where，而不是 Enumerable.Where。在以下代码中，Select 和 Average 方法也来自 ParallelEnumerable。与 Enumerable 类的实现不同，使用 ParallelEnumerable 类时，查询会被分区，以便多个线程可以处理查询。集合可以拆分为多个部分，不同线程处理每个部分以筛选剩余项。分区工作完成后，必须进行合并才能获得所有部分的汇总结果：

```csharp
var res = data.AsParallel().Where(x => Math.Log(x) < 4).
           Select(x => x).Average();
```

运行此代码会启动任务管理器，以便您可以确认系统的所有 CPU 都在忙碌。如果删除 AsParallel 方法，则可能不会使用多个 CPU。当然，如果系统上没有多个 CPU，则不要指望并行版本有任何改进。

### 分区

AsParallel 方法不仅是 IEnumerable<T> 接口的扩展，也是 Partitioner 类的扩展。通过此方法，可以影响要创建的分区。

Partitioner 类定义于 System.Collections.Concurrent 命名空间，并有不同的变体。Create 方法接受数组或实现 IList<T> 的对象。根据此条件以及参数 loadBalance（类型为 Boolean，且在该方法的某些重载中可用），会返回不同的分区器类型。对于数组，.NET 4 包含 DynamicPartitionerForArray<TSource> 和 StaticPartitionerForArray<TSource>，两者都派生自抽象基类 OrderablePartitioner<TSource>。

在以下示例中，“并行查询”部分的代码已更改为手动创建分区器，而不是依赖默认分区器：

```csharp
var result = (from x in Partitioner.Create(data, true).AsParallel()
              where Math.Log(x) < 4
              select x).Average();
```

还可以通过调用 WithExecutionMode 和 WithDegreeOfParallelism 方法来影响并行度。使用 WithExecutionMode 可以传递 ParallelExecutionMode 的值，可以是 Default 或 ForceParallelism。默认情况下，并行 LINQ 避免开销高的并行度。使用 WithDegreeOfParallelism 方法可以传递一个整数值，以指定应并行运行的任务的最大数量。如果查询不应使用所有 CPU 核心，这很有用。

### 取消

.NET 提供了一种取消长时间运行任务的标准方法，这也适用于并行 LINQ。

要取消长时间运行的查询，可以将 WithCancellation 方法添加到查询并向参数传递 CancellationToken。CancellationToken 是从
