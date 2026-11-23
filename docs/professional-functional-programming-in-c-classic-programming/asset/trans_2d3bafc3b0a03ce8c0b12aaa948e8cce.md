
即使是处理序列中值平方的示例，也可以从 Apply 调用的语法中受益，尽管在这里性能或开销考虑并不重要，因为 Map 只有两个参数。

```csharp
var squareList = Functional.Apply(
    Functional.MapDelegate<int, int>(), x => x * x);
```

## 结合方法

在纯函数式编程中，两种函数构造方法——组合和偏函数应用——通常用于在现有函数的基础上创建新函数。这并非唯一可能的方法；始终可以定义一个调用一个或多个现有函数的新函数。请看此示例：

```csharp
Func<int, Func<int, int>> add = x => y => x + y;
```

```csharp
var add5PA = add(5);
```

```csharp
Func<int, int> add5 = x => add(5)(x);
```

add5PA 和 add5 函数都利用了现有的 add 函数，并定义了一个新函数，该函数将向其剩余的一个参数添加 5。在函数复用方面，这始终是一个可选方案，并且没有一般性指导原则说明何时应选择其中一种方法而非另一种。

主要区别在于，使用函数构造技术时，通常会创建若干执行当前任务部分工作的中间函数。当函数是为了在单个函数内复用而构造时，这可能无关紧要，但当它们作为更大型函数框架的一部分创建时，这些中间函数本身可能也可直接使用。这相较于完全重新定义的方法是一个优势，因为声明中没有冗余。

以下段落描述了一个函数构造的用例，特意选择它是因为它比您通常在 C# 中想要做的要复杂一些。不过，它确实涵盖了一些有趣的场景，深入理解这些技术对于理解用纯函数式语言编写的代码很有价值。

任务相当简单。将构造一个函数，它接受两个参数：Customer 对象序列和一个 int 值 n。该函数将从每个 Customer 对象中提取名为 SalesVolume 的字段。得到的序列将按降序排序，然后截断为前 n 个元素。对剩余值计算的平均值将作为函数的结果。

首先，这里有一个迭代器函数，它返回示例中将使用的 Customer 序列：

```csharp
private static IEnumerable<Customer> GetCustomers() {
    yield return new Customer { Name = "Harry", SalesVolume = 3462.74m };
    yield return new Customer { Name = "Anna", SalesVolume = 112.9m };
    yield return new Customer { Name = "James", SalesVolume = 1269m };
    yield return new Customer { Name = "July", SalesVolume = 634.86m };
    yield return new Customer { Name = "Pete", SalesVolume = 17764.29m };
}
internal class Customer {
    public string Name { get; set; }
    public decimal SalesVolume { get; set; }
}
```

需要构造一些辅助函数。提取 SalesVolume 的任务可以通过调用 Map 来实现：

```csharp
var salesVolumes = Functional.Map(c => c.SalesVolume, GetCustomers());
```

为了创建一个可以对任何给定的客户序列执行此任务的函数，提取算法通过偏函数应用固定，如下所示，使用投影：

```csharp
var salesVolumeExtractor = Functional.Apply(
    Functional.MapDelegate<Customer, decimal>(), c => c.SalesVolume);
```

此时，salesVolumeExtractor 是一个函数，它接受 Customer 对象序列，并返回表示 Customer 中 SalesVolume 字段的 decimal 值序列。

为了按降序对值进行排序，必须构造一个接受 decimal 序列并返回相同类型的函数。FCSlib 本身没有任何排序功能，因此改用 LINQ 函数 Enumerable.OrderByDescending。此排序函数接受一个提取键值的参数，但在此例中并不真正需要。因此，这里是所需的 orderer 函数：

```csharp
Func<IEnumerable<decimal>, IEnumerable<decimal>> orderer =
    l => Enumerable.OrderByDescending(l, v => v);
```

本来可以使用柯里化和偏函数应用来创建 orderer 函数，但那样则需要一个中间步骤来交换参数顺序。这种实现似乎是更好的方法，代码更加简洁。

下一部分是对 decimal 值序列计算平均值。序列中的值需要求和，然后除以值的数量。可以使用序列的长度作为除数，但这需要单独遍历序列。使用数据类型为 Tuple<decimal, decimal> 的 Foldl 调用，可以同时计算这两个值。由于 Tuple 是不可变数据类型，该方法的性能特征也不是最优的，但性能优化并非本示例的目标，因此实现仍将使用元组。在函数式编程中，您通常会关注高效创建代码的技术——本示例中的函数构造技术，以及不可变数据结构——以及使用这些技术所带来的可取的技术后果，例如并行化的选项。

平均值计算可以这样执行：

```csharp
var resultTuple = Functional.Foldl(
    (r, v) =>
    Tuple.Create(r.Item1 + v, r.Item2 + v), // Accumulation
    Tuple.Create(0m, 0m), // Starting value
    sequence); // Source sequence
var avg = resultTuple.Item2 / resultTuple.Item1;
```

将前两个参数应用于 Foldl 后，会创建一个函数，该函数在其剩余的一个参数中接受一个序列，并返回一个包含值的总和和值的数量的元组。然后可以将此函数与第二个函数组合，第二个函数接受元组作为参数，并返回 Item2 除以 Item1 的结果。下面是完整的函数：

```csharp
var avgCalculator = Functional.Compose(Functional.Apply(
    Functional.FoldDelegate<decimal, Tuple<decimal, decimal>>(
    (r, v) => Tuple.Create(r.Item1 + v, r.Item2 + v), Tuple.Create(0m, 0m)),
    t => t.Item2 / t.Item1));
```

avgCalculator 现在是一个函数，它接受 decimal 值序列并返回这些值的平均值。

使用所有这些辅助函数，再加上 Functional.Take，您可以链接在一起一个测试调用，以计算 Customer 序列中前 n 个 SalesVolume 的平均值。其形式如下：

```csharp
var avg = avgCalculator(Functional.Take(3, orderer(
    salesVolumeExtractor(GetCustomers()))));
```

在示例行中，值 n 固定为 3，而本应成为参数的客户序列在调用中被深度嵌套。这是尚未完成的任务：将嵌套结构塑造为一个易于调用并自身可复用的函数。对生成的函数的调用应如下所示：

```csharp
var avg = salesVolumeAverage(GetCustomers(), 3);
```

简单的组合处理了提取 SalesVolume 后的排序步骤：

```csharp
var getOrderedSalesVolumes = Functional.Compose(salesVolumeExtractor, orderer);
```

getOrderedSalesVolumes 现在是一个函数，它接受 Customer 对象序列，并返回按降序排序的 SalesVolume 序列。

将序列限制为 n 个值是下一步，Functional.Take 可以执行此操作。不幸的是，该函数的参数顺序不正确，因此无法与 getOrderedSalesVolumes 组合。使用该函数的柯里化版本，Functional.Swap 可以颠倒参数顺序，使其更适合此目的。

```csharp
var take = Functional.Swap(Functional.Curry(Functional.TakeDelegate<decimal>()));
```

此时，take 是一个函数，它接受一个序列并返回一个函数，该函数接受一个 int n，并返回包含原始序列前 n 个元素（最多）的序列。前一句确实讲得通；之所以这样写，是为了表示 take 是一个柯里化函数。其第一个参数是一个序列，因此现在可以将返回序列的 getOrderedSalesVolumes 与接受序列的 take 进行组合。
