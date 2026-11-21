

```
new { CompanyName = "Grand Industries", City = "London",
 Country = "United Kingdom" },
 new { CompanyName = "Distant Inn", City = "Tetbury", Country = "United Kingdom" }
 };
```

> **注意** 以下部分——“选择数据”、“筛选数据”、“排序、分组和聚合数据”以及“联接数据”——将向你展示使用 LINQ 方法查询数据的基本功能和语法。语法有时会变得有些复杂，当你到达“使用查询运算符”部分时，你会发现其实不需要记住语法的所有工作原理。不过，至少浏览一下以下部分是有用的，这样你才能充分理解 C# 提供的查询运算符如何执行它们的任务。

## 选择数据

假设你想显示一个列表，其中包含 customers 数组中每个客户的名。你可以使用以下代码来完成此任务：

```
IEnumerable<string> customerFirstNames =
 customers.Select(cust => cust.FirstName);
 foreach (string name in customerFirstNames)
 {
 Console.WriteLine(name);
 }
```

尽管这段代码相当简短，但它完成了大量工作，并且需要一定的解释，从使用 customers 数组的 Select 方法开始。

Select 方法使你能够从数组中检索特定数据——在这里，只是数组中每个项的 FirstName 字段的值。它是如何工作的？传递给 Select 方法的参数实际上是另一个方法，它从 customers 数组中获取一行，并返回该行中选定的数据。你可以定义自己的自定义方法来执行此任务，但最简单的机制是使用 lambda 表达式来定义匿名方法，如前面的示例所示。此时，你需要了解三个重要事项：

- 变量 cust 是传递给方法的参数。你可以将 cust 视为 customers 数组中每一行的别名。编译器根据你在 customers 数组上调用 Select 方法这一事实推断出这一点。你可以使用任何 C# 标识符来替代 cust。

- Select 方法并不会在此刻实际检索数据；它只是返回一个可枚举对象，当你稍后对其进行迭代时，该对象将获取 Select 方法所标识的数据。我们将在本章后面的“LINQ 和延迟求值”部分再次讨论 LINQ 的这一方面。

Select 方法实际上并不是 Array 类型的方法。它是 Enumerable 类的扩展方法。Enumerable 类位于 System.Linq 命名空间中，并为查询实现泛型 IEnumerable<T> 接口的对象提供了一组大量的静态方法。

前面的示例使用 customers 数组的 Select 方法生成一个名为 customerFirstNames 的 IEnumerable<string> 对象。（它是 IEnumerable<string> 类型，因为 Select 方法返回一个包含客户名的可枚举集合，这些名是字符串。）foreach 语句遍历此字符串集合，按以下顺序打印每个客户的名：

- Orlando
- Keith
- Donna
- Janet
- Lucy
- David
- Donald
- Jackie
- Elsa
- Eric

现在你可以显示每个客户的名了。如何获取每个客户的名和姓？这项任务稍微棘手一些。如果你查看随 Microsoft Visual Studio 2010 提供的文档中 System.Linq 命名空间内 Enumerable.Select 方法的定义，你会发现它如下所示：

```
public static IEnumerable<TResult> Select<TSource, TResult>(
    IEnumerable<TSource> source,
    Func<TSource, TResult> selector
)
```

这实际上表明，Select 是一个泛型方法，接受两个名为 TSource 和 TResult 的类型参数，以及两个名为 source 和 selector 的普通参数。TSource 是你为其生成可枚举结果集的集合的类型（在我们的示例中是客户对象），TResult 是可枚举结果集中数据的类型（在我们的示例中是字符串对象）。请记住，Select 是一个扩展方法，因此 source 参数实际上是对被扩展类型的引用（在我们的示例中是实现 IEnumerable 接口的客户对象的泛型集合）。selector 参数指定一个泛型方法，用于标识要检索的字段。（Func 是 .NET Framework 中泛型委托的名称，你可以使用它来封装泛型方法。）selector 参数所引用的方法接受一个 TSource（在此例中为 customer）参数，并生成一个 TResult（在此例中为 string）对象的集合。Select 方法返回的值是一个 TResult（再次为 string）对象的可枚举集合。

> 注意 如果你需要回顾扩展方法的工作原理以及扩展方法中第一个参数的作用，请重新阅读第 12 章“使用继承”。

从前一段需要理解的重要一点是，Select 方法基于单一类型返回一个可枚举集合。如果你希望枚举器返回多个数据项，例如每个客户的名和姓，你至少有两种选择：

- 你可以在 Select 方法中将名和姓连接成一个字符串，如下所示：

```
IEnumerable<string> customerFullName = customers.Select(cust => cust.FirstName + " " + cust.LastName);
```

- 你可以定义一个新类型来封装名和姓，并使用 Select 方法构造此类型的实例，如下所示：

```
class Names
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
...
IEnumerable<Names> customerNames = customers.Select(cust => new Names
{
    FirstName = cust.FirstName,
    LastName = cust.LastName
});
```

第二种选择或许更可取，但如果你的应用程序仅在此处使用 Names 类型，你可能更愿意使用匿名类型，而不是专门为单一操作定义一个新类型，如下所示：

```
var customerName = customers.Select(cust => new { FirstName = cust.FirstName, LastName = cust.LastName });
```

请注意此处使用 var 关键字来定义可枚举集合的类型。集合中对象的类型是匿名的，因此你不知道集合中对象的具体类型。

## 筛选数据

Select 方法使你能够指定（或投影）要包含在可枚举集合中的字段。但是，你可能还想限制可枚举集合包含的行。例如，假设你想列出 addresses 数组中仅位于美国的所有公司的名称。为此，你可以使用 Where 方法，如下所示：

```
IEnumerable<string> usCompanies =
    addresses.Where(addr => String.Equals(addr.Country, "United States"))
    .Select(comp => comp.CompanyName);
```

```
foreach (string name in usCompanies)
{
    Console.WriteLine(name);
}
```

从语法上讲，Where 方法与 Select 类似。它期望一个参数，该参数定义一个根据你指定的任何条件筛选数据的方法。此示例使用了另一个 lambda 表达式。类型 addr 是 addresses 数组中一行的别名，lambda 表达式返回 Country 字段与字符串“United States”匹配的所有行。Where 方法返回一个包含原始集合中每个字段的行的可枚举集合。然后将 Select 方法应用于这些行，从该可枚举集合中仅投影 CompanyName 字段，以返回另一个字符串对象的可枚举集合。（类型 usComp 是 Where 方法返回的可枚举集合中每一行的类型别名。）因此，此完整表达式的结果类型是 IEnumerable<string>。理解这一操作序列非常重要——先应用 Where 方法来筛选行，然后应用 Select 方法来指定字段。遍历此集合的 foreach 语句显示以下公司：

A Bike Store
Bike World

## 排序、分组和聚合数据

如果你熟悉 SQL，那么你就会知道，除了简单的投影和筛选之外，SQL 还使你能够执行各种关系操作。例如，你可以指定希望按特定顺序返回数据，可以根据一个或多个键字段对返回的行进行分组，并可以根据每个组中的行计算汇总值。LINQ 提供了相同的功能。

若要按特定顺序检索数据，可以使用 OrderBy 方法。与 Select 和 Where 方法类似，OrderBy 期望一个方法作为其参数。此方法标识你想要用于对数据进行排序的表达式。例如，你可以按升序显示 addresses 数组中每个公司的名称，如下所示：

```
IEnumerable<string> companyNames =
    addresses.OrderBy(addr => addr.CompanyName).Select(comp => comp.CompanyName);
```

```
foreach (string name in companyNames)
{
    Console.WriteLine(name);
}
```

