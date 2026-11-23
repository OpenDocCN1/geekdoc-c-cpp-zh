

现在你可以使用 Intersect 扩展方法来获取所有与法拉利和迈凯伦一起赢得冠军的车手：

```csharp
Console.WriteLine("World champion with Ferrari and McLaren");
foreach (var racer in racersByCar["Ferrari"].Intersect(
    racersByCar["McLaren"]))
{
    Console.WriteLine(racer);
}
```

结果只有一位车手，Niki Lauda：

法拉利和迈凯伦的世界冠军
Niki Lauda

> 注意 集合操作通过调用实体类的 GetHashCode 和 Equals 方法来比较对象。对于自定义比较，你也可以传递实现 IEqualityComparer<T> 接口的对象。在前面的示例中，GetHashCode 方法始终返回相同的对象，因此默认比较可以正常工作。如果不是这种情况，集合方法提供了可以定义比较的重载。

## Zip

Zip 方法自 .NET 4 起推出，可让你使用谓词函数将两个相关序列合并为一个。

首先，创建两个相关序列，两者都使用相同的筛选条件（国家：意大利）和排序。对于合并而言，这一点很重要，因为第一个集合的第 1 个项与第二个集合的第 1 个项合并，第 2 个与第 2 个，以此类推。如果两个序列的数量不同，Zip 会在到达较小集合的末尾时停止。

第一个集合中的项具有 Name 属性，第二个集合中的项具有 LastName 和 Starts 属性。

在 racerNames 集合上使用 Zip 方法需要将第二个集合 racerNamesAndStarts 作为第一个参数。第二个参数的类型为 Func<TFirst, TSecond, TResult>。该参数作为 lambda 表达式实现，使用参数 first 接收第一个集合的元素，使用参数 second 接收第二个集合的元素。该实现创建并返回一个字符串，该字符串包含第一个元素的 Name 属性和第二个元素的 Starts 属性（代码文件 EnumerableSample/Program.cs）：

```csharp
var racerNames = from r in Formula1.GetChampions()
                 where r.Country == "Italy"
                 orderby r.Wins descending
                 select new
                 {
                     Name = r.FirstName + " " + r.LastName
                 };

var racerNamesAndStarts = from r in Formula1.GetChampions()
                          where r.Country == "Italy"
                          orderby r.Wins descending
                          select new
                          {
                              LastName = r.LastName,
                              Starts = r.Starts
                          };

var racers = racerNames.Zip(racerNamesAndStarts,
    (first, second) => first.Name + ", starts: " + second.Starts);
foreach (var r in racers)
{
    Console.WriteLine(r);
}
```

此合并的结果如下所示：

- Alberto Ascari, starts: 32
- Mino Parina, starts: 33

## 分区

分区操作（例如扩展方法 Take 和 Skip）可用于轻松实现分页——例如，在第一页仅显示 5 位车手，并在后续页面继续显示接下来的 5 位。

使用此处所示的 LINQ 查询，将扩展方法 Skip 和 Take 添加到查询的末尾。Skip 方法首先根据页面大小和实际页码忽略若干项；然后 Take 方法根据页面大小获取若干项（代码文件 EnumerableSample/Program.cs）：

```csharp
int pageSize = 5;

int numberPages = (int)Math.Ceiling(Formula1.GetChampions().Count() /
    (double)pageSize);

for (int page = 0; page < numberPages; page++)
{
    Console.WriteLine("Page {0}", page);

    var racers =
        (from r in Formula1.GetChampions()
         orderby r.LastName, r.FirstName
         select r.FirstName + " " + r.LastName)
        .Skip(page * pageSize)
        .Take(pageSize);

    foreach (var name in racers)
    {
        Console.WriteLine(name);
    }
    Console.WriteLine();
}
```

以下是前三页的输出：

- 第 0 页
- Fernando Alonso
- Mario Andretti
- Alberto Ascari
- Jack Brabham
- Jenson Button

- 第 1 页
- Jim Clark
- Juan Manuel Fangio
- Mino Parina
- Emerson Fittipaldi
- Mika Hakkinen

- 第 2 页
- Lewis Hamilton
- Mike Hawthorn
- Damon Hill
- Graham Hill
- Phil Hill

分页在 Windows 或 Web 应用程序中非常有用，它只向用户显示部分数据。

> 注意 请注意此分页机制的一个重要行为：由于每页都会执行查询，更改基础数据会影响结果。随着分页的继续，将显示新对象。具体取决于你的场景，这对你的应用程序可能有利。如果这种行为不是你所需要的，你可以不在原始数据源上进行分页，而是使用映射到原始数据的缓存。

使用 TakeWhile 和 SkipWhile 扩展方法，你还可以传递一个谓词，以根据谓词的结果检索或跳过项。

## 聚合运算符

聚合运算符（例如 Count、Sum、Min、Max、Average 和 Aggregate）不返回序列，而是返回单个值。

Count 扩展方法返回集合中的项数。在以下示例中，Count 方法应用于 Racer 的 Years 属性，以筛选车手并仅返回赢得超过三次冠军的车手。由于在同一查询中多次需要相同的计数，因此通过使用 let 子句定义了变量 numberYears（代码文件 EnumerableSample/Program.cs）：

```csharp
var query = from r in Formula1.GetChampions()
            let numberYears = r.Years.Count()
            where numberYears >= 3
            orderby numberYears descending, r.LastName
            select new
            {
                Name = r.FirstName + " " + r.LastName,
                TimesChampion = numberYears
            };

foreach (var r in query)
{
    Console.WriteLine("{0} {1}", r.Name, r.TimesChampion);
}
```

结果如下所示：

- Michael Schumacher 7
- Juan Manuel Fangio 5
- Alain Prost 4
- Sebastian Vettel 3
- Niki Lauda 3
- Nelson Piquet 3
- Ayrton Senna 3
- Jackie Stewart 3

Sum 方法汇总序列中的所有数字并返回结果。在下一个示例中，Sum 用于计算某个国家的所有比赛获胜次数之和。首先根据国家对车手进行分组；然后，使用新创建的匿名类型，将 Wins 属性分配为单个国家的所有获胜次数之和：

```csharp
var countries =
    from r in Formula1.GetChampions()
    group r by r.Country into c
    select new
    {
        Country = c.Key,
        Wins = c.Sum(r1 => r1.Wins)
    } into g
    orderby g.Wins descending, g.Country
    select g;

foreach (var country in countries.Take(5))
{
    Console.WriteLine("{0} {1}", country.Country, country.Wins);
}
```

根据一级方程式赛车冠军，最成功的国家如下：

| 国家 | 获胜次数 |
|---------|------|
| 英国 | 167 |
| 德国 | 112 |
| 巴西 | 78 |
| 法国 | 51 |
| 芬兰 | 42 |

Min、Max、Average 和 Aggregate 方法的使用方式与 Count 和 Sum 相同。Min 返回集合值中的最小值，Max 返回最大值。Average 计算平均值。使用 Aggregate 方法，你可以传递一个 lambda 表达式来对所有值执行聚合。

## 转换运算符

在本章中，你已经看到查询执行会被推迟，直到访问项为止。在迭代中使用查询时，会执行查询。使用转换运算符，查询会立即执行，并以数组、列表或字典的形式返回结果。

在下一个示例中，调用 ToList 扩展方法以立即执行查询并将结果放入 List<T> 中（代码文件 EnumerableSample/Program.cs）：

```csharp
List<Racer> racers = (from r in Formula1.GetChampions()
                      where r.Starts > 150
                      orderby r.Starts descending
                      select r).ToList();

foreach (var racer in racers)
{
    Console.WriteLine("{0} {0:D}", racer);
}
```

将返回的对象放入列表中并非那么简单。例如，为了在集合类中快速从车辆访问车手，你可以使用新类 Lookup<TKey, TElement>。

