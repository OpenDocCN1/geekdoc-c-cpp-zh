

..ThenBy(g => g.Key)
.Where(g => g.Count() >= 2)
.Select(g => new
{
    Country = g.Key,
    Count = g.Count(),
});

## LINQ 查询中的变量

使用编写用于分组的 LINQ 查询时，Count 方法会被多次调用。你可以通过使用 let 子句来更改此情况，即允许在 LINQ 查询中定义变量（代码文件 EnumerableSample/GroupingSamples.cs）：

```csharp
static void GroupingWithVariables()
{
    var countries = from r in Formula1.GetChampions()
                    group r by r.Country into g
                    let count = g.Count()
                    orderby count descending, g.Key
                    where count > 2
                    select new
                    {
                        Country = g.Key,
                        Count = count,
                    };
    // ...
}
```

使用方法语法时，Count 方法也被多次调用。要定义要传递给下一个方法的额外数据（let 子句实际所做的），可以使用 Select 方法创建匿名类型。这里创建了一个带有 Group 和 Count 属性的匿名类型。带有这些属性的项集合被传递给 OrderByDescending 方法，其中排序基于此匿名类型的 Count 属性：

```csharp
static void GroupingWithAnonymousTypes()
{
    var countries = Formula1.GetChampions()
        .GroupBy(r => r.Country)
        .Select(g => new { Group = g, Count = g.Count() })
        .OrderByDescending(g => g.Count)
        .Where(g => g.Count > 2)
        .ThenBy(g => g.Group.Key)
        .Select(g => new
        {
            Country = g.Group.Key,
            Count = g.Count
        });
    // ...
}
```

请注意基于 let 子句或 Select 方法创建的临时对象的数量。当查询大型列表时，创建的需要稍后进行垃圾回收的对象数量会对性能产生巨大影响。

## 带嵌套对象的分组

如果分组的对象应包含嵌套序列，可以通过更改 select 子句创建的匿名类型来实现。在此示例中，返回的国家不仅应包含国家名称和车手数量的属性，还应包含车手名称的序列。

此序列通过将内部 from 子句分配给 Racers 属性来赋值。内部 from 子句使用 g 分组来获取组中的所有车手，按姓氏对其排序，并基于名和姓创建一个新字符串（代码文件 EnumerableSample/GroupingSamples.cs）：

```csharp
static void GroupingAndNestedObjects()
{
    var countries = from r in Formula1.GetChampions()
                    group r by r.Country into g
                    let count = g.Count()
                    orderby count descending, g.Key
                    where count == 2
                    select new
                    {
                        Country = g.Key,
                        Count = count,
                        Racers = from r1 in g
                                 orderby r1.LastName
                                 select r1.FirstName + " " + r1.LastName
                    };

    foreach (var item in countries)
    {
        Console.WriteLine("{0} - {1}", item.Country, item.Count);
        foreach (var name in item.Racers)
        {
            Console.Write("{0} ", name);
        }
        Console.WriteLine();
    }
}
```

使用扩展方法时，内部车手对象是使用类型为 IGrouping 的组变量 g 创建的，其中 Key 属性是分组的键（在此示例中为国家），并且可以使用组属性访问组中的项：

```csharp
static void GroupingAndNestedObjectsWithMethods()
{
    var countries = Formula1.GetChampions()
        .GroupBy(r => r.Country)
        .Select(g => new
        {
            Group = g,
            Key = g.Key,
            Count = g.Count()
        })
        .OrderByDescending(g => g.Count)
        .ThenBy(g => g.Key)
        .Where(g => g.Count > 2)
        .Select(g => new
        {
            Country = g.Key,
            Count = g.Count,
            Racers = g.GroupBy(r => r.LastName)
                .Select(r => r.FirstName + " " + r.LastName)
        });
    // ... 
}
```

输出现在列出了指定国家的所有冠军：

```
UK 10
Jenson Button; Jim Clark; Lewis Hamilton; Mike Hawthorn; Graham Hill;
Damon Hill; James Hunt; Nigel Mansell; Jackie Stewart; John Surtees;

- Brazil 3
  Emerson Fittipaldi; Nelson Piquet; Ayrton Senna;
- Finland 3
  Mika Hakkinen; Kimi Raikkonen; Keke Rosberg;
- Germany 3
  Nico Rosberg; Michael Schumacher; Sebastian Vettel;
- Australia 2
  Mark Webber; Alan Jones;
- Austria 2
  Niki Lauda; Jochen Rindt;
- Italy 2
  Alberto Ascari; Nino Farina;
  Mario Andretti; Phil Hill;
```

## 内部连接

你可以使用 `join` 子句根据特定条件合并两个数据源。不过，首先让我们获取两个应连接的列表。在 Formula1 中，有车手和制造商冠军。车手由方法 GetChampions 返回，而制造商由方法 GetConstructorChampions 返回。按年份获取一个列表，其中每年列出车手和制造商冠军，这将很有趣。

为此，定义了用于车手和车队的前两个查询（代码文件 EnumerableSample/JoinsSamples.cs）：

```csharp
static void InnerJoin()
{
    var racers = from r in Formula1.GetChampions()
                 from y in r.Years
                 select new
                 {
                     Year = y,
                     Name = r.FirstName + " " + r.LastName
                 };

    var teams = from t in Formula1.GetConstructorChampions()
                from y in t.Years
                select new
                {
                    Year = y,
                    Name = t.Name
                };
    // ...
}
```

使用这两个查询，通过 join 子句根据车手冠军的年份和车队冠军的年份进行连接。select 子句定义了一个包含 Year、Racer 和 Team 属性的新匿名类型：

```csharp
var racersAndTeams = (from r in racers
                     join t in teams on r.Year equals t.Year
                     select new
                     {
                         r.Year,
                         Champion = r.Name,
                         Constructor = t.Name
                     }).Take(10);

Console.WriteLine("Year World Champion\tConstructor Title");
```

当然，你也可以将其合并为一个 LINQ 查询，但这取决于个人喜好：

```csharp
var racersAndTeams =
    (from r in
    from yr in Formula1.GetChampions()
    from yr in r.Years
    select new
    {
        Year = yr,
        Name = r.FirstName + " " + r.LastName
    }
    join t in
    from t in Formula1.GetConstructorChampions()
    from yr in t.Years
    select new
    {
        Year = yr,
        Name = t.Name
    }
    on r.Year equals t.Year
    orderby t.Year
    select new
    {
        Year = r.Year,
        Racer = r.Name,
        Team = t.Name
    }).Take(10);
```

使用扩展方法时，可以通过调用 Join 方法来连接车手和车队，将车队作为第一个参数传递以与车手连接，指定外部集合和内部集合的键选择器，并用最后一个参数定义结果选择器（代码文件 EnumerableSample/JoinSamples.cs）：

```csharp
static void InnerJoinWithMethods()
{
    var racers = Formula1.GetChampions()
    .SelectMany(r => r.Years, (r, year) =>
    new
    {
        Year = year,
        Name = $"{r.FirstName} {r.LastName}"
    });

    var teams = Formula1.GetConstructorChampions()
    .SelectMany(t => t.Years, (t, year) =>
    new
    {
        Year = year,
        Name = t.Name
    });

    var racersAndTeams = racers.Join(
    teams,
    r => r.Year,
    t => t.Year,
    (r, t) =>
    new
```

