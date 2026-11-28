

```
{
    if (predicate(item))
    {
        yield return item;
    }
}
```

对于 Where 方法，我们只需要使用 foreach 循环遍历所有项，并返回满足所提供谓词的那些项。

为实现延迟执行，该方法被实现为迭代器，即使用 yield return 语句返回值（你可以在第 44 章——“如何实现返回 IEnumerable 的方法？”中了解更多）。每当执行到该语句时，代码执行控制权会转回执行迭代的调用方，直到请求返回的 IEnumerable<T> 中的下一项。

返回标量值的方法在某种程度上甚至更简单，因为它们会立即执行：

```
var list = new List<int> { 1, 2, 3, 4, 5 };
var sum = list.Sum(); // executes immediately
```

这样的扩展方法甚至不需要是迭代器：

```
public static int Sum(this IEnumerable<int> list)
{
    var sum = 0;
    foreach (var item in list)
    {
        sum += item;
    }
    return sum;
}
```

对于 Sum 方法，我们需要使用 foreach 循环遍历各项，以计算最终返回的总和。

LINQ to Objects 扩展方法接受 IEnumerable<T> 作为其第一个参数这一事实，使它们不仅可用于查询集合类，也可用于其他场景。一个这样的例子是查询 XML 文档，也称为 LINQ to XML。

查询 XML 文档时，它们仍必须加载到内存中，但不会用标准集合类来建模。相反，会使用根 XDocument 类来表示 XML 文档。通常，XML 文档会从文件读取或从 XML 字符串解析：

```
var xmlDoc = XDocument.Parse(xmlString);
```

Root 属性将包含一个 XElement 实例，对应于 XML 文档的根元素。此类提供了许多用于访问文档中其他元素和属性的方法。其中最常用的可能是：

-   Elements，返回直接子元素，作为 `IEnumerable<XElement>` 实例
-   Descendants，返回直接和间接子元素，作为 `IEnumerable<XElement>` 实例
-   Attributes，返回该元素的属性，作为 `IEnumerable<XAttribute>` 实例

由于它们都返回 IEnumerable<T>，因此可以使用 LINQ 轻松查询它们。不过，它们不为元素和属性名称提供强类型检查。而是使用字符串：

```
var elements = xmlDoc.Root.Elements()
    .Where(element => int.Parse(element.Attribute("age").Value) > 21);
```

对于某种结构的 XML，上述查询将返回所有 age 属性高于特定值的 person 元素。以下是一个此类文档的示例：

```
<persons>
<person name="John" surname="Doe" age="33" />
<person name="Jane" surname="Doe" age="42" />
<person name="Johnny" surname="Doe" age="13" />
</persons>
```

要使用 LINQ to XML，我们不需要关心 XML 文档的解析。由于元素和属性以 IEnumerable<T> 实例的形式公开，我们可以在它们上使用 LINQ 扩展方法，并与 XElement 和 XAttribute 类上可用的属性结合使用。

对底层数据源的抽象也延伸到了 LINQ to Entities。该术语表示使用 Entity Framework 或 Entity Framework Core 查询外部数据库。尽管在这种情况下数据不是本地查询的，但查询体验几乎相同。

从本节开始的示例代码将基于 Entity Framework Core。要将其与 Microsoft SQL Server 一起使用，必须在项目中安装 Microsoft.EntityFrameworkCore.SqlServer NuGet 包。

要指定代码与数据库表之间的映射，必须在派生自 DbContext 类的类中定义相应的属性。Entity Framework 将负责与远程数据库的连接：

```csharp
public class PersonContext : DbContext
{
    public PersonContext(DbContextOptions<PersonContext> options)
        : base(options)
    {
    }

    // maps to the Persons table in database
    public DbSet<Person> Persons { get; set; }
}
```

每个数据库表中的行由与表结构匹配的简单 DTO（数据传输对象）表示：

```csharp
public class Person
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Surname { get; set; }
    public int Age { get; set; }
}
```

数据库的连接字符串可以在 DbContextOptions<T> 实例中指定：

```
var optionsBuilder = new DbContextOptionsBuilder<PersonContext>();
optionsBuilder.UseSqlServer(connectionString);
var options = optionsBuilder.Options;
```

完成此设置后，可以非常类似于查询 XML 文档或本地集合的方式查询数据库表：

```
using (var context = new PersonContext(options))
{
    var query = context.Persons.Where(person => person.Age > 21);
}
```

由于 DbSet<T> 集合实现的是 IQueryable<T>，而不仅仅是 IEnumerable<T>；因此使用的是前一个接口上的扩展方法。IQueryable<T> 接口使得可以实现一个 LINQ 查询提供程序，由它负责远程查询数据。在我们的例子中，该提供程序是 Entity Framework Core 的一部分。

编写查询时，大多数时候我们不会意识到这两个接口之间的差异，因为两者都可用同一组扩展方法。它们只是实现方式不同。

对于上述查询，SQL Server 的 LINQ 查询提供程序将向服务器发送以下 SQL 查询：

```
SELECT [person].[Id], [person].[Age], [person].[Name], [person].[Surname]
FROM [Persons] AS [person]
WHERE [person].[Age] > 21
```

至少在我们查询数据的简单情况下，生成什么 SQL 查询以及如何生成并不重要。我们可以放心地假设数据将被正确且高效地检索。我们甚至可以在查询谓词中使用某些常见的 .NET 方法：

```
var query = context.Persons.Where(person => Math.Abs(person.Age) > 21);
```

LINQ 提供程序仍将生成匹配的 SQL 查询：

```
SELECT [person].[Id], [person].[Age], [person].[Name], [person].[Surname]
FROM [Persons] AS [person]
WHERE ABS([person].[Age]) > 21
```

然而，这仅适用于在目标数据库中具有内置等效项、因此 LINQ 提供程序可以以这种方式实现的函数。如果我们开始使用自己的自定义方法，它们当然将不再被正确转换：

```
private static int CustomFunction(int val)
{
    return val + 1;
}
```

```
var query = context.Persons.Where(person => CustomFunction(person.Age) > 21);
```

在这种情况下，将向数据库发送以下 SQL 查询：

```
SELECT [person].[Id], [person].[Age], [person].[Name], [person].[Surname]
FROM [Persons] AS [person]
```

尽管将检索 Persons 表中的所有行，但 LINQ 查询仍将返回正确的结果。过滤将在检索数据后在本地完成。结果仍然正确，但当表中的行数增加时，性能会受到影响。因此，我们应在开发期间始终进行必要的测试，以发现此类问题。

还有许多其他类型的数据源可以使用 LINQ 查询。NuGet 上发布有大量第三方 LINQ 提供程序，用于查询不同类型的关系型（NHibernate）和非关系型（MongoDB.Driver）数据库、REST 服务（Linq2Rest）等。

根据它们的实现方式，查询中有多少部分在远程执行，以及数据接收后哪些部分在本地处理，可能存在差异。因此，始终阅读文档并测试最终代码的功能和性能非常重要。

