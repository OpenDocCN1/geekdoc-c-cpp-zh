

姓氏以字母A开头的车手有Alberto Ascari、Mario Andretti和Fernando Alonso。由于Mario Andretti位于奇数索引中，因此他不在结果中：

Alberto Ascari, 意大利; starts: 32, wins: 10
Fernando Alonso, 西班牙; starts: 279, wins: 33

## 类型筛选

基于类型进行筛选时，可以使用OfType扩展方法。此处数组数据同时包含string和int对象。使用OfType扩展方法，将string类传递给泛型参数，将仅从集合中返回字符串（代码文件EnumerableSample/FilteringSamples.cs）：

```
static void TypeFiltering()
{
    object[] data = { "one", 2, 3, "four", "five", 6 };
    var query = data.OfType<string>();
    foreach (var s in query)
    {
        Console.WriteLine(s);
    }
}
```

运行此代码，将显示字符串one、four和five：

- one
- four
- five

## 复合from

如果需要基于对象本身是序列的成员进行筛选，可以使用复合from。Racer类定义了一个Cars属性，其中Cars是一个字符串数组。要筛选所有驾驶法拉利夺冠的车手，可以使用下一节所示的LINQ查询。第一个from子句访问Formula1.GetChampions返回的Racer对象。第二个from子句访问Racer类的Cars属性，以返回所有类型为string的汽车。接下来，汽车与where子句一起用于筛选仅驾驶法拉利夺冠的车手（代码文件EnumerableSample/CompoundFromSamples.cs）：

```
static void CompoundFrom()
{
    var ferrariDrivers = from r in Formula1.GetChampions()
        from c in r.Cars
        where c == "Ferrari"
        orderby r.LastName
        select r.FirstName + " " + r.LastName;
    //...
}
```

如果想了解此查询的结果，以下是所有驾驶法拉利的F1冠军：

- Alberto Ascari
- Juan Manuel Fangio
- Mike Hawthorn
- Phil Hill
- Niki Lauda
- Kimi Räikkönen
- Jody Scheckter
- Michael Schumacher
- John Surtees

C#编译器将带有LINQ查询的复合from子句转换为SelectMany扩展方法。SelectMany可用于迭代序列的序列。示例中使用的SelectMany方法重载如下：

```
public static IEnumerable<TResult> SelectMany<TSource, TCollection, TResult> (
 this IEnumerable<TSource> source,
 Func<TSource,
 IEnumerable<TCollection>> collectionSelector,
 Func<TSource, TCollection, TResult> resultSelector);
```

第一个参数是隐式参数，用于接收来自GetRacers方法的Racer对象序列。第二个参数是collectionSelector委托，其中定义了内部序列。使用lambda表达式r => r.Cars，应返回汽车集合。第三个参数是一个委托，现在针对每辆汽车调用，并接收车手和汽车对象。由于此SelectMany方法，带有车手和Car属性的车手对象层次结构（因为为每辆汽车返回了一个匿名类型）被扁平化，并返回了一个针对每辆汽车的此匿名类型的新对象集合。

此新集合被传递给Where方法，以筛选驾驶法拉利的车手。最后，调用OrderBy和Select方法（代码文件EnumerableSample/CompoundFromSamples.cs）：

```
static void CompoundFromWithMethods()
{
    var ferrariDrivers = Formula1.GetChampions()
        .SelectMany(r => r.Cars, (r, c) => new { Racer = r, Car = c })
        .Where(r => r.Car == "Ferrari")
        .OrderBy(r => r.Racer.LastName)
        .Select(r => r.Racer.FirstName + " " + r.Racer.LastName);
    // ...
}
```

将泛型SelectMany方法解析为此处使用的类型，类型解析如下。在此示例中，source的类型为Racer，筛选后的集合是字符串数组，当然，如下所示。返回的匿名类型未知，此处显示为TResult：

```
public static IEnumerable<TResult> SelectMany<Racer, string, TResult> (
 this IEnumerable<Racer> source,
 Func<Racer, IEnumerable<string>> collectionSelector,
 Func<Racer, string, TResult> resultSelector);
```

由于查询刚刚从LINQ查询转换为扩展方法，结果与之前相同。

## 排序

要对序列进行排序，已使用了orderby子句。本节回顾之前的示例，现在使用orderby descending子句。此处根据键选择器指定的获胜次数按降序对车手进行排序（代码文件EnumerableSample/SortingSamples.cs）：

```
static void SortDescending()
{
    var racers = from r in Formula1.GetChampions()
        where r.Country == "Brazil"
        orderby r.Wins descending
        select r;
    // ...
}
```

orderby子句解析为OrderBy方法，orderby descending子句解析为OrderByDescending方法（代码文件EnumerableSample/SortingSamples.cs）：

```
static void SortDescendingWithMethods()
{
    var racers = Formula1.GetChampions()
        .Where(r => r.Country == "Brazil")
        .OrderByDescending(r => r.Wins)
        .Select(r => r);
    //...
}
```

OrderBy和OrderByDescending方法返回IOrderedEnumerable<TSource>。此接口派生自IEnumerable<TSource>接口，但包含一个额外方法CreateOrderedEnumerable<TSource>。此方法用于对序列进行进一步排序。如果两个项目基于键选择器相同，则排序可以使用ThenBy和ThenByDescending方法继续。这些方法需要IOrderedEnumerable<TSource>来操作，但也返回此接口。因此，可以添加任意数量的ThenBy和ThenByDescending方法来对集合进行排序。

使用LINQ查询时，只需将所有不同的键（用逗号分隔）添加到orderby子句中进行排序。在下一示例中，所有车手的排序首先基于国家，其次基于姓氏，最后基于名字。添加到LINQ查询结果的Take扩展方法用于返回前10个结果（代码文件EnumerableSample/SortingSamples.cs）：

```
static void SortMultiple()
{
    var racers = (from r in Formula1.GetChampions()
                 orderby r.Country, r.LastName, r.FirstName
                 select r).Take(10);
    //...
}
```

| 国家 | 车手 |
|---------|-------|
| 阿根廷 | Fangio, Juan Manuel |
| 澳大利亚 | Brabham, Jack |
| 澳大利亚 | Jones, Alan |
| 澳大利亚 | Lauda, Niki |
| 澳大利亚 | McLaren, Bruce |
| 巴西 | Fittipaldi, Emerson |
| 巴西 | Piquet, Nelson |
| 巴西 | Senna, Ayrton |
| 加拿大 | Villeneuve, Jacques |
| 芬兰 | Hakkinen, Mika |

使用扩展方法执行相同操作会使用OrderBy和ThenBy方法（代码文件EnumerableSample/SortingSamples.cs）：

```
static void SortMultipleWithMethods()
{
    var racers = Formula1.GetChampions()
        .OrderBy(r => r.Country)
        .ThenBy(r => r.LastName)
        .ThenBy(r => r.FirstName)
        .Take(10);
    //...
}
```

## 分组

要根据键值对查询结果进行分组，可以使用group子句。现在应按国家对F1冠军进行分组，并列出每个国家的冠军数量。子句`group r by r.Country into g`根据Country属性对所有车手进行分组，并定义一个新标识符`g`，以后可用于访问分组结果信息。group子句的结果随后根据应用于分组结果的扩展方法`Count`进行排序，如果计数相同，则根据键进行排序。where子句根据至少包含两个项目的组筛选结果，select子句创建一个带有Country和Count属性的匿名类型（代码文件EnumerableSample/GroupingSamples.cs）：

```
static void Grouping()
{
    var countries = from r in Formula1.GetChampions()
                    group r by r.Country into g
                    orderby g.Count() descending, g.Key
                    where g.Count() > 2
                    select new
                    {
                        Country = g.Key,
                        Count = g.Count()
                    };

    foreach (var item in countries)
    {
        Console.WriteLine("{0}. {1}", item.Count, item.Country);
    }
}
```

结果显示带有Country和Count属性的对象集合：

| 国家 | 数量 |
|---------|-------|
| 英国 | 10 |
| 巴西 | 3 |
| 芬兰 | 3 |
| 德国 | 3 |
| 澳大利亚 | 2 |
| 奥地利 | 2 |
| 意大利 | 2 |
| 美国 | 2 |

使用扩展方法执行相同操作时，groupby子句解析为GroupBy方法。GroupBy方法声明中有趣的是，它返回实现IGrouping接口的对象的枚举。IGrouping接口定义了Key属性，因此在定义对此方法的调用后，可以访问组的键。

```
public interface IGrouping<TKey, TSource> : IEnumerable<TSource>
{
    TKey Key { get; }
}
```

子句`group r by r.Country into g`解析为`GroupBy(r => r.Country)`并返回分组序列。分组序列首先按orderbyDescending方法排序，然后按ThenBy方法排序。接下来，调用已知的where和Select方法（代码文件EnumerableSample/GroupingSamples.cs）：

```
static void GroupingWithMethods()
{
    var countries = Formula1.GetChampions()
        .GroupBy(r => r.Country)
        .OrderByDescending(g => g.Count()
```

