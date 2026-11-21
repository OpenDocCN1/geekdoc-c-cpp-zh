

- 如果要继续学习下一章
  - 保持 Visual Studio 2010 运行，转到第 20 章。
- 如果要立即退出 Visual Studio 2010
  - 在“文件”菜单上，单击“退出”。如果看到保存对话框，单击“是”并保存项目。

## 第 19 章 快速参考

| 要 | 执行以下操作 |
|:---|:---|
| 使类可枚举，以便支持 foreach 构造 | 实现 `IEnumerable` 接口，并提供返回 `IEnumerator` 对象的 `GetEnumerator` 方法。例如：<br>public class Tree<TItem> : IEnumerable<TItem><br>{<br>    ...<br>    IEnumerator<TItem> GetEnumerator()<br>    {<br>        ...<br>    }<br>} |
| 而不使用迭代器实现枚举器 | 定义实现 `IEnumerator` 接口的枚举器类，并提供 `Current` 属性和 `MoveNext` 方法（以及可选的 `Reset` 方法）。例如：<br>public class TreeEnumerator<TItem> : IEnumerator<TItem><br>{<br>    ...<br>    TItem Current<br>    {<br>        get<br>        {<br>            ...<br>        }<br>    }<br><br>    bool MoveNext()<br>    {<br>        ...<br>    }<br>} |
| 使用迭代器定义枚举器 | 实现枚举器以指示应返回哪些项（使用 `yield` 语句）以及返回顺序。例如：<br>IEnumerator<TItem> GetEnumerator()<br>{<br>    for (...)<br>    yield return ...<br>} |

## 使用查询表达式查询内存中的数据

完成本章后，您将能够：

- 定义语言集成查询 (LINQ) 查询以检查可枚举集合的内容。
- 使用 LINQ 扩展方法和查询运算符。
- 解释 LINQ 如何延迟查询求值，以及如何强制立即执行并缓存 LINQ 查询的结果。

您现在已经了解了 C# 语言的大部分功能。但是，我们略过了语言的一个重要方面——许多应用程序可能会用到的方面，即 C# 提供的用于查询数据的支持。您已了解可以定义结构和类来建模数据，并可以使用集合和数组临时将数据存储在内存中。但是，如何执行常见任务，例如搜索集合中与特定条件集匹配的项？例如，如果您有一组 Customer 对象，如何查找位于 London 的所有客户，或者如何找出哪个城镇为您的服务提供了最多的客户？您可以编写自己的代码来遍历集合并检查每个对象中的字段，但这类任务出现频率如此之高，以至于 C# 设计人员决定包含功能以最大限度地减少您需要编写的代码量。在本章中，您将学习如何使用这些高级 C# 语言功能来查询和操作数据。

### 什么是语言集成查询？

除最简单的应用程序外，所有应用程序都需要处理数据。从历史上看，大多数应用程序都提供了执行这些操作的自身逻辑。但是，这种策略可能导致应用程序中的代码与其处理的数据结构高度耦合；如果数据结构发生更改，您可能需要对处理数据的代码进行大量更改。Microsoft .NET Framework 的设计人员长期仔细考虑了这些问题，并决定通过提供功能来简化应用程序开发人员的工作，这些功能将应用程序用于查询数据的机制与应用程序代码本身抽象分离。这些功能称为语言集成查询，或 LINQ。

LINQ 的设计人员毫不掩饰地审视了关系数据库管理系统（例如 Microsoft SQL Server）将用于查询数据库的语言与数据库中数据的内部格式分离的方式。访问 SQL Server 数据库的开发人员向数据库管理系统发出结构化查询语言 (SQL) 语句。SQL 提供开发人员想要检索的数据的高级描述，但不指示数据库管理系统应如何检索这些数据。这些细节由数据库管理系统本身控制。因此，调用 SQL 语句的应用程序不关心数据库管理系统如何物理存储或检索数据。数据库管理系统使用的格式可以更改（例如，如果发布新版本），而无需应用程序开发人员修改应用程序使用的 SQL 语句。

LINQ 提供了非常类似于 SQL 的语法和语义，并具有许多相同的优势。您可以更改正在查询的数据的底层结构，而无需更改实际执行查询的代码。您应该知道，尽管 LINQ 看起来与 SQL 相似，但它要灵活得多，可以处理更广泛的逻辑数据结构。例如，LINQ 可以处理以层次结构组织的数据，例如 XML 文档中所包含的数据。但是，本章专注于以关系方式使用 LINQ。

### 在 C# 应用程序中使用 LINQ

解释如何使用支持 LINQ 的 C# 功能的最简单方法可能是基于以下客户和地址信息集合进行一些简单示例：

| 客户 ID | 名 | 姓 | 公司名称 |
|:---|:---|:---|:---|
| 1 | Orlando | Gee | A Bike Store |
| 2 | Keith | Harris | Bike World |
| 3 | Donna | Carreras | A Bike Store |
| 4 | Janet | Gates | Fitness Hotel |
| 5 | Lucy | Harrington | Grand Industries |
| 6 | David | Liu | Bike World |
| 7 | Donald | Blanton | Grand Industries |
| 8 | Jackie | Blackwell | Fitness Hotel |
| 9 | Elsa | Leavitt | Grand Industries |
| 10 | Eric | Lang | Distant Inn |

### 地址信息

| 公司名称 | 城市 | 国家/地区 |
|:---|:---|:---|
| A Bike Store | New York | United States |
| Bike World | Chicago | United States |
| Fitness Hotel | Ottawa | Canada |
| Grand Industries | London | United Kingdom |
| Distant Inn | Tetbury | United Kingdom |

LINQ 要求数据存储在实现 `IEnumerable` 接口的数据结构中，如第 19 章“枚举集合”中所述。您使用的结构无关紧要（数组、`HashTable`、`Queue` 或其他任何集合类型，甚至是您自己定义的类型），只要它是可枚举的即可。但是，为了保持简单，本章中的示例假设客户和地址信息存储在以下代码示例中显示的 `customers` 和 `addresses` 数组中。

> 注意 在实际应用程序中，您将通过从文件或数据库读取数据来填充这些数组。您将在本书第 V 部分“管理数据”中了解有关 .NET Framework 提供的用于从数据库检索信息的功能的更多信息。

```
var customers = new[] {
    new { CustomerID = 1, FirstName = "Orlando", LastName = "Gee",
        CompanyName = "A Bike Store" },
    new { CustomerID = 2, FirstName = "Keith", LastName = "Harris",
        CompanyName = "Bike World" },
    new { CustomerID = 3, FirstName = "Donna", LastName = "Carreras",
        CompanyName = "A Bike Store" },
    new { CustomerID = 4, FirstName = "Janet", LastName = "Gates",
        CompanyName = "Fitness Hotel" },
    new { CustomerID = 5, FirstName = "Lucy", LastName = "Harrington",
        CompanyName = "Grand Industries" },
    new { CustomerID = 6, FirstName = "David", LastName = "Liu",
        CompanyName = "Bike World" },
    new { CustomerID = 7, FirstName = "Donald", LastName = "Blanton",
        CompanyName = "Grand Industries" },
    new { CustomerID = 8, FirstName = "Jackie", LastName = "Blackwell",
        CompanyName = "Grand Industries" },
    new { CustomerID = 9, FirstName = "Elisa", LastName = "Leavitt",
        CompanyName = "Fitness Hotel" },
    new { CustomerID = 10, FirstName = "Eric", LastName = "Lang",
        CompanyName = "Distant Inn" }
};
var addresses = new[] {
    new { CompanyName = "A Bike Store", City = "New York", Country = "United States" },
    new { CompanyName = "Bike World", City = "Chicago", Country = "United States" },
    new { CompanyName = "Fitness Hotel", City = "Ottawa", Country = "Canada" },
```

