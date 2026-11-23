

如果是这样，则会调用此接口的 Equals 方法，以查找集合中与传递给该方法的项相同的项。如果未实现此接口，则使用 Object 类的 Equals 方法来比较项。Object 类中 Equals 方法的默认实现对值类型执行按位比较，但仅对引用类型比较引用。

> 注意 第 6 章，“运算符和强制转换”，解释了如何重写 Equals 方法。

在以下示例中，变量 graham 引用的赛车手将从集合中移除。变量 graham 在集合填充时之前已创建。由于 Racer 类未重写接口 IEquatable<T> 和 Object.Equals 方法，因此你无法创建与应移除项内容相同的新对象并将其传递给 Remove 方法（代码文件 ListSamples/Program.cs）：

```csharp
if (!racers.Remove(graham))
{
    Console.WriteLine("object not found in collection");
}
```

RemoveRange 方法从集合中移除若干项。第一个参数指定应开始移除项的索引；第二个参数指定要移除的项数：

```csharp
int index = 3;
int count = 5;
racers.RemoveRange(index, count);
```

要从集合中移除具有特定特征的所有项，可以使用 RemoveAll 方法。该方法在搜索元素时使用 Predicate<T> 参数（将在下一节讨论）。要移除集合中的所有元素，请使用 ICollection<T> 接口定义的 Clear 方法。

## 搜索

在集合中搜索元素有多种方式。你可以获取找到的项的索引，或项本身。你可以使用 IndexOf、LastIndexOf、FindIndex、FindLastIndex、Find 和 FindLast 等方法。若只需检查某项是否存在，List<T> 类提供了 Exists 方法。

IndexOf 方法需要一个对象作为参数，如果在集合中找到该项，则返回其索引。如果未找到该项，则返回 -1。请记住，IndexOf 使用 IEquatable<T> 接口来比较元素（代码文件 ListSamples/Program.cs）：

```csharp
int index1 = racers.IndexOf(mario);
```

使用 IndexOf 方法时，还可以指定不搜索完整集合，而是指定搜索应开始的索引以及用于比较而应迭代的元素数量。

与其使用 IndexOf 方法搜索特定项，不如使用 FindIndex 方法搜索具有你可定义的特定特征的项。FindIndex 需要一个 Delegate 类型的参数：

```csharp
public int FindIndex(Predicate<T> match);
```

Predicate<T> 类型是一个返回布尔值的委托，并要求类型 T 作为参数。如果谓词返回 true，则表示匹配，找到了该元素。如果返回 false，则未找到该元素，搜索将继续。

```csharp
public delegate bool Predicate<T>(T obj);
```

使用将 `Racer` 对象用于类型 `T` 的 `List<T>` 类时，你可以将返回 `bool` 且定义 `Racer` 类型参数的方法地址传递给 `FindIndex` 方法。要查找特定国家的第一个赛车手，可以按如下所示创建 `FindCountry` 类。`FindCountryPredicate` 方法具有由 `Predicate<T>` 委托定义的签名和返回类型。`Find` 方法使用变量 `country` 来搜索国家，你可以通过类的构造函数传递该国家（代码文件 `ListSamples/FindCountry.cs`）：

```csharp
public class FindCountry
{
    public FindCountry(string country) => _country = country;
    private string _country;
    public bool FindCountryPredicate(Racer racer) =>
        racer.Country == _country;
}
```

使用 `FindIndex` 方法，你可以创建 `FindCountry` 类的新实例，将国家字符串传递给构造函数，并传递 `Find` 方法的地址。在以下示例中，`FindIndex` 成功完成后，`index2` 包含第一个项的索引，其中赛车手的 `Country` 属性设置为 `Finland`（代码文件 `ListSamples/Program.cs`）：

```csharp
int index2 = racers.FindIndex(new FindCountry("Finland").FindCountryPredicate);
```

与其创建带处理程序方法的类，不如在此处也使用 lambda 表达式。结果与之前相同。现在 lambda 表达式定义了查找 `Country` 属性设置为 `Finland` 的项的实现：

```csharp
int index3 = racers.FindIndex(r => r.Country == "Finland");
```

与 `IndexOf` 方法类似，使用 `FindIndex` 方法时，你也可以指定搜索应开始的索引以及应迭代的项数。要从集合中的最后一个元素开始搜索索引，可以使用 `FindLastIndex` 方法。

`FindIndex` 方法返回找到的项的索引。与其获取索引，你也可以直接访问集合中的项。`Find` 方法需要一个 `Predicate<T>` 类型的参数，与 `FindIndex` 方法类似。以下示例中的 `Find` 方法搜索列表中 `FirstName` 属性设置为 `Niki` 的第一个赛车手。当然，你也可以执行 `FindLast` 搜索以查找满足谓词的最后一项：

```csharp
Racer racer = racers.Find(r => r.FirstName == "Niki");
```

要获取不仅一个而且所有满足谓词要求的项，可以使用 `FindAll` 方法。`FindAll` 方法使用与 `Find` 和 `FindIndex` 方法相同的 `Predicate<T>` 委托。`FindAll` 方法在找到第一个项时不会停止；相反，`FindAll` 方法会遍历集合中的每一项，并返回谓词返回 true 的所有项。

在下一示例中调用 `FindAll` 方法后，将返回所有 `Wins` 属性设置为大于 20 的赛车手项。所有赢得超过 20 场比赛的赛车手都从 `bigWinners` 列表中引用：

```csharp
List<Racer> bigWinners = racers.FindAll(r => r.Wins > 20);
```

使用 `foreach` 语句遍历变量 `bigWinners` 会给出以下结果：

```csharp
foreach (Racer r in bigWinners)
{
    Console.WriteLine($"{r.FirstName} {r.LastName}, {r.Country} Wins: {r.Wins}");
}
```

```
Michael Schumacher, Germany Wins: 91
Niki Lauda, Austria Wins: 25
Alain Prost, France Wins: 51
```

结果未排序，但你将在下一节看到排序操作。

> 注意 格式说明符和 IFormattable 接口在第 9 章“字符串和正则表达式”中有详细讨论。

## 排序

List<T> 类通过使用 Sort 方法来对其元素进行排序。Sort 使用快速排序算法，对所有元素进行比较，直到整个列表排序完成。

你可以使用 Sort 方法的多个重载。可传递的参数包括泛型委托 Comparer<T>、泛型接口 IComparer<T>，以及与泛型接口 IComparer<T> 结合的范围：

```csharp
public void List<T>.Sort();
public void List<T>.Sort(Comparison<T>);
public void List<T>.Sort(IComparer<T>);
public void List<T>.Sort(Int32, Int32, IComparer<T>);
```

仅当集合中的元素实现了 IComparable 接口时，才可以不带参数使用 Sort 方法。

在此，Racer 类实现了 IComparable<T> 接口，以按姓氏对赛车手进行排序：

```csharp
racers.Sort();
```

如果需要执行项类型默认不支持的排序，则需要使用其他技术，例如传递实现 IComparer<T> 接口的对象。

RacerComparer 类为 Racer 类型实现了 IComparer<T> 接口。此类使你可以按姓氏、名字、国家或获胜次数进行排序。应执行的排序类型由内部枚举类型 ComparerType 定义。CompareMethod 由 RacerComparer 类的构造函数设置。IComparer<T> 接口定义了排序所需的 Compare 方法。在此方法的实现中，使用了 string 和 int 类型的 Compare 和 CompareTo 方法（代码文件 ListSamples/RacerComparer.cs）：

```csharp
public class RacerComparer : IComparer<Racer>
{
    public enum CompareType
    {
        FirstName,
        LastName,
        Country,
        Wins
    }

    private CompareType _compareType;

    public RacerComparer(CompareType compareType)
    {
        _compareType = compareType;
    }

    public int Compare(Racer x, Racer y)
    {
        if (x == null && y == null) return 0;
        if (x == null) return -1;
        if (y == null) return 1;

        switch (_compareType)
        {
            case CompareType.FirstName:
                return string.Compare(x.FirstName, y.FirstName);
```

