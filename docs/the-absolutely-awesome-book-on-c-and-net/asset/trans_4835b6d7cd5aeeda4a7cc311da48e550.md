

性能。如果你能估算出最终字符串的大小，就可以利用这一信息预先指定 StringBuilder 的容量（即其缓冲区的大小）：

```
var stringBuilder = new StringBuilder(50000);
```

如果你不这样做，初始大小将是 16 字节。每当字符串增长超过该大小时，容量就会翻倍。为了避免数据复制和垃圾回收，额外的容量会作为独立的块进行分配。这种做法的缺点是内存不会被连续分配，这会影响 StringBuilder 的某些操作（如 Insert、Replace 和 Remove）的性能。

StringBuilder 类的另一个潜在缺点是它不支持搜索操作，例如 IndexOf 和 LastIndexOf。要执行搜索，你需要先使用 ToString 方法将 StringBuilder 实例转换为字符串，然后使用 string 类上的方法。如果你需要经常这样做，就会失去 StringBuilder 的大部分优势。在这种情况下，你应该测试两种方法（使用字符串连接和使用 StringBuilder）的性能，看看哪一种更适合你的需求。

## 第五节

## 泛型与集合

### Q39. 泛型如何改进代码？

泛型是在 C# 和 .NET Framework 的 2.0 版本中引入的。在此之前，实现可与不同数据类型配合使用的数据结构的唯一方法是使用公共基类型：object。System.Collections 命名空间中仍然包含来自 .NET Framework 1.0 和 1.1 时代的这类集合类。它们可以与任何类型一起使用，但同时也无法加以限制，使得某个集合的单个实例只能用于单一类型的项：

```
var list = new ArrayList();
list.Add("one");
list.Add(2); // will compile
```

从集合中检索存储的项时，必须先将其强制转换为正确的类型才能完全使用。由于不同类型的项可以存储在同一个集合实例中，我们可以将检索到的项强制转换为错误的类型而不会在编译时出错。只有在运行时才会抛出异常：

```
string first = (string)list[0];
```

```
string second = (string)list[1]; // throws InvalidCastException
```

为了提供类型安全，可以改用一种特殊的集合类型，它限制了存储其中的项的类型。这类集合位于 System.Collections.Specialized 命名空间中。

```
var list = new StringCollection();
list.Add("one");
//list.Add(2); // will not compile
```

```
string first = list[0]; // no cast necessary
```

这种方法的可扩展性不好，因为必须为每种要存储的项类型实现不同的集合类型。这些不同的集合会有大量相似甚至完全相同的代码。

泛型解决了这些问题，因为：

-   它们允许代码复用，因为同一个集合类型可用于存储任何类型的项。
-   它们提供类型安全，因为一个实例被限制为只能存储单一类型的项。

为了实现这一点，泛型类型定义具有泛型类型参数（例如 List<T> 或 Dictionary<TKey, TValue>）。创建泛型类型的实例时，必须为每个泛型类型参数指定一个泛型类型实参。这会限制该泛型类型，使其只能与作为泛型类型实参给出的类型一起使用：

```
var list = new List<string>();
list.Add("one");
//list.Add(2); // will not compile
```

```
string first = list[0]; // no cast necessary
```

泛型集合不仅比其非泛型等价物更安全，性能也更好。我在我的机器上测量了以下两段代码的执行时间：

```
var list = new ArrayList(values);
list.Sort();

var genericlist = new List<int>(values);
genericlist.Sort();
```

第二个始终表现更好：

ArrayList: 0.1142 ms
List<T>: 0.0110 ms

为了提高性能，公共语言运行时（CLR）在泛型类型首次以特定的一组泛型类型实参实例化时，会在运行时创建一个专用类型：

-   对于值类型，会为每个值类型创建一个新的专用类型，这样值就可以直接存储，无需装箱到 object 以及从 object 拆箱。你可以在第 13 章“什么是装箱和拆箱？”中了解更多内容。
-   对于引用类型，所有不同的引用类型只创建一个专用类型，因为引用的大小始终相同，而实际的实例存储在堆上。

然而，泛型并不局限于类。其他类型也可以是泛型的，方法同样如此。

LINQ（语言集成查询）大量使用泛型。下面这一行代码就高度依赖泛型：

```
var numbers = new[] { 1, 2, 3 };
var asStrings = numbers.Select(number => number.ToString()); // { "1", "2", "3" }
```

Select 方法是一个泛型方法，具有两个泛型类型参数（TSource 和 TResult）：

```
IEnumerable<TResult> Select<TSource, TResult>(this
IEnumerable<TSource> source, Func<TSource, TResult> selector);
```

它将集合中的所有项从一种类型转换为另一种类型。这是通过为每个项调用以如下泛型委托为类型的实参方法来实现的：

```
delegate TResult Func<in T, out TResult>(T arg);
```

此外，输入集合和输出集合都是泛型接口（IEnumerable<T>）。

尽管涉及了这么多泛型，我并不需要显式指定任何泛型类型实参。得益于类型推断，编译器能够根据输入集合和 lambda 表达式自行推断出所有这些类型实参。

考虑到所有这些，我们可以有把握地认为，没有泛型，LINQ 甚至不可能实现。

### Q40. 如何实现泛型方法或泛型类？

泛型方法与普通的非泛型方法并没有太大区别。区别在于，选定的参数类型和返回值类型可以被参数化。

通常，你会先编写一个非泛型方法，之后再将其转换为泛型方法。例如，我们从下面的方法开始：

```
public static int CountDifferentInts(IEnumerable<int> numbers, int
compareWith)
{
    return numbers.Count(number => number != compareWith);
}
```

在其当前实现中，该方法会统计作为第一个实参传入的 IEnumerable<int> 值中有多少个数字与作为第二个实参传入的 int 值不同：

```
var numbers = new[] { -1, 0, 1, 0, -2, 0, 2 };
var different = CountDifferentInts(numbers, 0); // = 4
```

然而，它只能用于 int。如果我们需要为不同的数据类型（例如 double）提供相同的功能，就必须再写一个方法。

与其简单地为 double 重新实现这个方法，我们可以将其转换为泛型方法。这样，我们就能用同一个方法处理 int 和 double 值。

我们首先将参数中的 int 类型替换为参数化类型 T。这使该方法成为泛型方法。尖括号内的泛型参数 T 紧跟在方法名之后，以此表明这一点：

```
public static int CountDifferentGeneric<T>(IEnumerable<T> vals, T compareWith)
{
    // won't compile: Operator '!=' cannot be applied to operands of
    // type 'T' and 'T'
    return vals.Count(val => val != compareWith);
}
```

注意，返回值的类型仍然是 int。这是因为我们返回的是匹配值的计数，即使我们统计的是 double 类型的值，该计数也会被定型为 int。

遗憾的是，上述方法无法编译，因为 != 运算符并非适用于所有类型。由于无论为 T 指定什么类型，该方法都必须能够工作，所以我们不能使用这个运算符。在不改变方法语义的前提下，我们可以用 object.Equals 静态方法替换 != 运算符，它同样用于测试相等性（当然，还要用 ! 运算符对结果取反）：

```
public static int CountDifferentGeneric<T>(IEnumerable<T> vals, T compareWith)
{
    return vals.Count(val => !object.Equals(val, compareWith));
}
```

现在，在调用该方法时，我们需要为 T 类型参数指定一个类型：

