

```csharp
private readonly EmployeeId id;

public Employee(EmployeeId id, string name, decimal salary)
{
    this.id = id;
    this.name = name;
    this.salary = salary;
}

public override string ToString()
{
    return String.Format("{0}: (1, -20) {2:C}",
        id.ToString(), name, salary);
}
}
```

代码片段 DictionarySample/Employee.cs

在示例应用程序的 Main() 方法中，创建了一个新的 Dictionary<TKey, TValue> 实例，其中键的类型是 EmployeeId，值的类型是 Employee。构造函数分配了 31 个元素的容量。请记住，容量基于素数。但是，当你分配一个不是素数的值时，你不需要担心。Dictionary<TKey, TValue> 类本身会获取构造函数中传入的整数之后的下一个素数来分配容量。员工对象和 ID 被创建并使用 Add() 方法添加到字典中。除了使用 Add() 方法，你也可以使用索引器向字典添加键和值，如员工 Dale 和 Jeff 所示：

```csharp
static void Main()
{
    var employees = new Dictionary<EmployeeId, Employee>(31);

    var idKyle = new EmployeeId("T3755");
    var kyle = new Employee(idKyle, "Kyle Bush", 5443890.00m);
    employees.Add(idKyle, kyle);
    Console.WriteLine(kyle);

    var idCarl = new EmployeeId("F3547");
    var carl = new Employee(idCarl, "Carl Edwards", 5597120.00m);
    employees.Add(idCarl, carl);
    Console.WriteLine(carl);

    var idJimmie = new EmployeeId("C3386");
    var jimmie = new Employee(idJimmie, "Jimmie Johnson", 5024710.00m);
    employees.Add(idJimmie, jimmie);
    Console.WriteLine(jimmie);

    var idDale = new EmployeeId("C3323");
    var dale = new Employee(idDale, "Dale Earnhardt Jr.", 3522740.00m);
    employees[idDale] = dale;
    Console.WriteLine(dale);

    var idJeff = new EmployeeId("C3234");
    var jeff = new Employee(idJeff, "Jeff Burton", 3879540.00m);
    employees[idJeff] = jeff;
    Console.WriteLine(jeff);
}
```

代码片段 DictionarySample/Program.cs

将条目添加到字典后，在 while 循环内从字典中读取员工。系统提示用户输入员工编号以存储在变量 userInput 中。用户可以通过输入 X 退出应用程序。如果键在字典中，则使用 Dictionary<TKey, TValue> 类的 TryGetValue() 方法进行检查。如果找到键，TryGetValue() 返回 true，否则返回 false。如果找到值，与键关联的值将存储在 employee 变量中。此值将写入控制台。

你也可以使用 Dictionary<TKey, TValue> 类的索引器而不是 TryGetValue() 来访问存储在字典中的值。但是，如果找不到键，索引器将抛出类型为 KeyNotFoundException 的异常。

```csharp
while (true)
{
    Console.Write("Enter employee id (X to exit)> ");
    var userInput = Console.ReadLine();
    userInput = userInput.ToUpper();
    if (userInput == "X") break;

    EmployeeId id;
    try
    {
        id = new EmployeeId(userInput);

        Employee employee;
        if (!employees.TryGetValue(id, out employee))
        {
            Console.WriteLine("Employee with id {0} does not exist", id);
        }
        else
        {
            Console.WriteLine(employee);
        }
    }
    catch (EmployeeIdException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
}
```

运行应用程序会产生以下输出：

```
Enter employee id (X to exit)> C1846
C00284: Jimmie Johnson, $ 5,024,710.00
Enter employee id (X to exit)> F5947
F003547: Carl Edwards $ 5,597,120.00
Enter employee id (X to exit)> X
Press any key to continue . . .
```

## Lookup

Dictionary<TKey, TValue> 仅支持每个键一个值。类 Lookup<TKey, TElement> 类似于 Dictionary<TKey, TValue>，但将键映射到值的集合。此类在程序集 System.Core 中实现，并使用命名空间 System.Linq 定义。

Lookup<TKey, TElement> 不能像普通字典一样创建。相反，你必须调用 ToLookup() 方法，该方法返回一个 Lookup<TKey, TElement> 对象。ToLookup() 方法是一个扩展方法，可用于每个实现 IEnumerable<T> 的类。在以下示例中，一组 Racer 对象被填充。因为 `List<T>` 实现 `IEnumerable<T>`，所以可以在 racers 列表上调用 `ToLookup()` 方法。此方法需要一个 `Func<TSource, TKey>` 类型的委托，用于定义键的选择器。这里使用 Lambda 表达式 `r => r.Country` 根据国家选择车手。`foreach` 循环仅使用索引器访问来自澳大利亚的车手。

你可以在第 11 章“语言集成查询”中阅读更多关于扩展方法的内容。Lambda 表达式在第 8 章中解释。

```csharp
var racers = new List<Racer>();
racers.Add(new Racer("Vettel", "Germany", 27));
racers.Add(new Racer("Alonso", "Spain", 31));
racers.Add(new Racer("Rosberg", "Germany", 27));
racers.Add(new Racer("Hamilton", "United Kingdom", 27));
racers.Add(new Racer("Button", "United Kingdom", 32));
racers.Add(new Racer("Massa", "Brazil", 30));
racers.Add(new Racer("Raikkonen", "Finland", 32));
var lookupRacers = racers.ToLookup(r => r.Country);
foreach (Racer r in lookupRacers["Australia"])
{
    Console.WriteLine(r);
}
```

代码片段 LookupSample/Program.cs

输出显示来自澳大利亚的车手：

Alan Jones
Jack Brabham

## Sorted Dictionary

SortedDictionary<TKey, TValue> 是一个二叉搜索树，其中项基于键进行排序。键类型必须实现接口 IComparable<TKey>。如果键类型不可排序，你也可以创建一个实现 IComparer<TKey> 的比较器，并将比较器作为构造函数参数分配给排序字典。

本章前面你读过 SortedList<TKey, TValue>，SortedDictionary<TKey, TValue> 和 SortedList<TKey, TValue> 具有类似的功能。但是，因为 SortedList<TKey, TValue> 是作为基于数组的列表实现的，而 SortedDictionary<TKey, TValue> 是作为字典实现的，因此这些类具有不同的特性：

- SortedList<TKey, TValue> 使用的内存比 SortedDictionary<TKey, TValue> 少。
- SortedDictionary<TKey, TValue> 具有更快的元素插入和删除速度。
- 当使用已排序数据填充集合时，如果不需要容量更改，SortedList<TKey, TValue> 更快。

SortedList 使用的内存比 SortedDictionary 少。SortedDictionary 在插入和删除未排序数据时更快。

## SETS

仅包含不同项的集合称为集合。.NET 4 包含两个集合，HashSet<T> 和 SortedSet<T>，它们都实现接口 ISet<T>。HashSet<T> 包含一个无序的不同项列表；使用 SortedSet<T> 时，列表是有序的。

ISet<T> 接口提供方法来创建多个集合的并集、集合的交集，或提供一个集合是否是另一个集合的超集或子集的信息。

使用示例代码，创建三个新的 string 类型集合并用 Formula-1 汽车填充。HashSet<T> 类实现 ICollection<T> 接口。但是，Add() 方法是显式实现的，并且类提供不同的 Add() 方法，如你所见。Add() 方法的不同之处在于返回类型；返回一个布尔值以告知你元素是否已经在集合中，如果已存在则不添加，并返回 false。

```csharp
var companyTeams = new HashSet<string>()
{
    "Ferrari", "McLaren", "Toyota", "BMW", "Renault"
};
var traditionalTeams = new HashSet<string>()
{
    "Williams", "McLaren", "Ferrari"
};
var privateTeams = new HashSet<string>()
{
    "Red Bull", "Toro Rosso", "Force India", "Brawn GP"
};

if (privateTeams.Add("Williams"))
    Console.WriteLine("Williams added");
if (!companyTeams.Add("McLaren"))
    Console.WriteLine("McLaren was already in this set");
```

这两个 Add() 方法的结果写入控制台：

Williams added

McLaren was already in this set

方法 IsSubsetOf() 和 IsSupersetOf() 将一个集合与实现 IEnumerable<T> 接口的集合进行比较并返回布尔结果。这里，IsSubsetOf() 验证 traditionalTeams 中的每个元素是否包含在 companyTeams 中，情况正是如此；IsSupersetOf() 验证 traditionalTeams 相比 companyTeams 是否有任何额外元素：

```csharp
if (traditionalTeams.IsSubsetOf(companyTeams))
{
    Console.WriteLine("traditionalTeams is subset of companyTeams");
}
if (companyTeams.IsSupersetOf(traditionalTeams))
{
    Console.WriteLine("companyTeams is a superset of traditionalTeams");
}
```

此验证的输出如下所示：

traditionalTeams is a subset of companyTeams

companyTeams is a superset of traditionalTeams

Williams 也是一支传统车队，这就是为什么该车队被添加到 traditionalTeams 集合中：

```csharp
traditionalTeams.Add("Williams");
if (privateTeams.Overlap(traditionalTeams))
{
    Console.WriteLine("At least one team is the same with the " +
    "traditional and private teams");
}
```

