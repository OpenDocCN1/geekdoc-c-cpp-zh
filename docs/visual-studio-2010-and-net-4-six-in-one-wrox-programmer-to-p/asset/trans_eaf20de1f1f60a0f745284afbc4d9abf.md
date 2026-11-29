

## SUMMARY

WF 4.0 不仅仅是对 WF 3.5 的简单增强。它已被彻底重新设计和重写。它现在使用工作流的 XAML 描述，并提供基于 WPF 的设计器，可以处理比其前身更大的工作流。

WF 4.0 采用了一种新架构，其中工作流和活动具有共同的根对象（System.Activities.Activity）。使用此模型，您可以描述顺序和流程图式工作流，甚至可以将两者混合。.NET Framework 4.0 随附的活动库包含约 40 个新活动，您还可以轻松开发自己的自定义活动。

WF 4.0 对补偿事务模型提供了强大支持，并允许您在几分钟内创建工作流服务。工作流模型是可扩展的。您可以为工作流持久性和跟踪创建扩展，还可以将自定义扩展注入工作流中。

第 12 章重点介绍了 .NET 数据框架的增强功能，包括语言集成查询 (LINQ)、实体框架和实体数据源控件。

## Enhancements to the .NET Data Framework

## .NET 数据框架的增强功能

本章重点介绍 .NET 数据框架的增强功能。.NET 数据框架是 .NET Framework 的重要组成部分，因为它提供了从各种数据持久性存储区获取、操作和更新数据的关键功能。Microsoft 从 .NET 3.0 版本开始，随着语言集成查询 (LINQ) 的引入，在此领域添加了大量功能。在本章中，您将了解以下内容：

- Language Integrated Query (LINQ)
- Parallel LINQ (PLINQ)
- Entity Framework
- Entity Data Source Control

- 语言集成查询 (LINQ)
- 并行 LINQ (PLINQ)
- 实体框架
- 实体数据源控件

### LANGUAGE INTEGRATED QUERY (LINQ)

### 语言集成查询 (LINQ)

如前所述，LINQ 是作为 .NET Framework 3.0 的一部分引入的查询转换管道。

根据 Microsoft 的说法，“LINQ 项目是 .NET Framework 一组扩展的代号，这些扩展涵盖语言集成查询、集和转换操作。它为 C# 和 Visual Basic 添加了用于查询的本机语言语法，并提供类库以利用这些功能。”

LINQ 在应用程序的业务对象与底层数据源之间提供对象关系映射 (ORM)。LINQ 允许您将查询直接集成到对象模型中。本质上，它提供了一个简化的框架，以面向对象的方式访问关系数据。LINQ 查询是强类型的，您可以在编译时本身检测查询中的错误。您还可以轻松调试 LINQ 查询。

除了将 LINQ 用作 ORM 工具的优势之外，LINQ 在使用任何内存操作（使用数组或集合进行记录搜索、筛选和排序）时也很有帮助。

> 注意，任何面向公共语言运行时 (CLR) 的语言都内置支持 LINQ。因此，您可以使用 C#、F# 和 Visual Basic (VB) 9 编写 LINQ 查询。

### LINQ Operators

### LINQ 运算符

运算符是作用于操作数以执行特定操作的符号。LINQ 中有许多运算符用于便于查询操作。

System.Query 命名空间中的 System.Query.Sequence 静态类由一组静态方法组成。这些方法通常称为标准查询运算符，分为以下两种类型：

- Standard query operators for IEnumerable<T> operate on objects that implement the IEnumerable<T> interface
- Standard query operators for IQueryable<T> operate on objects that implement the IQueryable<T> interface

- 针对 IEnumerable<T> 的标准查询运算符作用于实现 IEnumerable<T> 接口的对象
- 针对 IQueryable<T> 的标准查询运算符作用于实现 IQueryable<T> 接口的对象

TABLE 12-1: LINQ Operators

表 12-1：LINQ 运算符

| OPERATOR TYPE | OPERATORS |
|---|---|
| Aggregation | Aggregate<br>Average<br>Count<br>LongCount<br>Max<br>Min<br>Sum |
| Conversion | Cast<br>OfType<br>ToArray<br>ToDictionary<br>ToList<br>ToLookup<br>ToSequence |
| Element | DefaultIfEmpty<br>ElementAt<br>ElementAtOrDefault<br>First<br>FirstOrDefault<br>Last<br>LastOrDefault<br>Single<br>SingleOrDefault |
| Equality | EqualsAll |
| Generation | Empty<br>Range<br>Repeat |
| Grouping | GroupBy |
| Joining | GroupJoin<br>Join |
| Ordering | OrderBy<br>ThenBy<br>OrderByDescending<br>ThenByDescending<br>Reverse |
| Partitioning | Skip<br>SkipWhile<br>Take<br>TakeWhile |
| Quantifying | All<br>Any<br>Contains |
| Restriction | Where |
| Selection | Select<br>SelectMany |
| Set | Concat |
| | Distinct |
| | Except |
| | Intersect |
| | Union |

| 运算符类型 | 运算符 |
|---|---|
| 聚合 | Aggregate<br>Average<br>Count<br>LongCount<br>Max<br>Min<br>Sum |
| 转换 | Cast<br>OfType<br>ToArray<br>ToDictionary<br>ToList<br>ToLookup<br>ToSequence |
| 元素 | DefaultIfEmpty<br>ElementAt<br>ElementAtOrDefault<br>First<br>FirstOrDefault<br>Last<br>LastOrDefault<br>Single<br>SingleOrDefault |
| 相等 | EqualsAll |
| 生成 | Empty<br>Range<br>Repeat |
| 分组 | GroupBy |
| 连接 | GroupJoin<br>Join |
| 排序 | OrderBy<br>ThenBy<br>OrderByDescending<br>ThenByDescending<br>Reverse |
| 分区 | Skip<br>SkipWhile<br>Take<br>TakeWhile |
| 量化 | All<br>Any<br>Contains |
| 限制 | Where |
| 选择 | Select<br>SelectMany |
| 集合 | Concat |
| | Distinct |
| | Except |
| | Intersect |
| | Union |

使用 LINQ，您可以轻松查询和组织列表中的项目，筛选特定的列表项或多个项，甚至可以将对象转换为其他对象。以下示例展示了其中的一些概念：

```
String[] cities = ("London", "New York", "New Delhi", "Tokyo", "Paris");
//Sort items by name
var sortedResults =
    from x in cities
    orderby x
    select x;
//Find cities that start with New
var newCities = from x in cities
    where x.StartsWith("New")
    select x;
//output results
Console.WriteLine("Sorted");
foreach (var city in sortedResults)
    Console.WriteLine(city);
Console.WriteLine();
Console.WriteLine("Filtered");
foreach (var city in newCities)
    Console.WriteLine(city);
```

从这些示例中，您可以看到 LINQ 查询的基本结构以 from __ in __ 开头。您定义一个别名来表示正在查询的集合中的项。在这些示例中，x 用于表示单个城市。对于 LINQ 查询的其余部分，Visual Studio 为查询对象提供的属性和方法提供了完整的 IntelliSense 支持。示例查询的下一部分要么是限制性 where 子句，要么是用于重新排序列表的 orderby 子句。

这只是 LINQ 强大功能的一个小小尝鲜，以及它如何简化在内存中处理对象时的操作。

### LINQ Implementations

### LINQ 实现

LINQ 已实现为可针对多种数据和对象源工作。最常见的实现包括以下内容。

- LINQ to Objects
- LINQ to XML
- LINQ to DataSet
- LINQ to SQL
- LINQ to Entities

- LINQ to Objects
- LINQ to XML
- LINQ to DataSet
- LINQ to SQL
- LINQ to Entities

### LINQ to Objects

### LINQ to Objects

LINQ to Objects 是 LINQ 的一种实现，可用于查询内存中的对象或内存中的对象集合。请注意，此类对象或此类对象的集合应为 T:System.Collections.IEnumerable 或 T:System.Collections.Generic 类型。

让我们看看如何使用 LINQ to Objects 查询内存中的对象集合。请考虑以下类：

```csharp
public class Product
{
    public int ProductID { get; set; }
    public string ProductName { get; set; }
    public string ProductType { get; set; }
    public int Quantity { get; set; }
}
```

以下代码片段说明了如何填充 Product 类型的泛型 List 并返回它：

```csharp
static List<Product> PopulateData()
{
    List<Product> products = new List<Product>();
    products.Add(new Product { ProductID = 1,
    ProductName = "Laptop", Quantity = 100 });
    products.Add(new Product { ProductID = 2, ProductName = "Laptop", Quantity = 100 });
    products.Add(new Product { ProductID = 3, ProductName = "Laptop", Quantity = 150 });
    products.Add(new Product { ProductID = 4, ProductName = "Laptop", Quantity = 200 });
    products.Add(new Product { ProductID = 5, ProductName = "Laptop", Quantity = 150 });
    products.Add(new Product { ProductID = 5, ProductName = "Laptop", Quantity = 200 });
    return products;
}
```

然后，您可以使用 LINQ to Objects 根据产品名称对该列表进行排序，然后输出列表以供审阅：

```csharp
List<Product> products = PopulateData();
var sortedResults = from x in products
                    orderby x.ProductName
                    select x;
foreach (var p in sortedResults)
{
    Console.WriteLine(p.ProductName);
}
```

如您所见，这是对前面示例的简单扩展，该示例针对字符串数组使用 LINQ。这次，x 的别名允许访问类的各个属性，然后可以使用这些属性来筛选、排序或以其他方式处理集合。

