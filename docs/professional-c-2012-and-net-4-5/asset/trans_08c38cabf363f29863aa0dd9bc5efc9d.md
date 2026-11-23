

```
{
    number = int.Parse(id.Substring(1, numLength > 6 ? 6 : numLength));
}
catch (FormatException)
{
    throw new EmployeeIdException("Invalid EmployeeId format");
}
```

```
public override string ToString()
{
    return prefix.ToString() + string.Format("{0,6:000000}", number);
}

public override int GetHashCode()
{
    return (number ^ number << 16) * 0x15051505;
}

public bool Equals(EmployeeId other)
{
    if (other == null) return false;

    return (prefix == other.prefix && number == other.number);
}

public override bool Equals(object obj)
{
    return Equals((EmployeeId)obj);
}

public static bool operator ==(EmployeeId left, EmployeeId right)
{
    return left.Equals(right);
}

public static bool operator !=(EmployeeId left, EmployeeId right)
{
    return !(left == right);
}
```

IEquatable<T> 接口定义的 Equals 方法比较两个 EmployeeId 对象的值，如果两个值相同则返回 true。除了实现 IEquatable<T> 接口的 Equals 方法外，你还可以重写 Object 类的 Equals 方法：

```
public bool Equals(EmployeeId other)
{
    if (other == null) return false;

    return (prefix == other.prefix && number == other.number);
}
```

对于 number 变量，员工的预期值范围是 1 到大约 190,000。这并未填满整数的范围。GetHashCode 使用的算法将 number 左移 16 位，然后与原始数进行异或运算，最后将结果乘以十六进制值 15051505。哈希码在整数范围内分布相当均匀：

```
public override int GetHashCode()
{
    return (number ^ number << 16) * 0x15051505;
}
```

> **注意** 在互联网上，你可以找到更多在整数范围内分布更好的复杂算法。你也可以使用字符串的 GetHashCode 方法来返回哈希。

Employee 类是一个简单的实体类，包含员工的姓名、薪水和 ID。构造函数初始化所有值，ToString 方法返回实例的字符串表示形式。ToString 的实现使用格式字符串来创建字符串表示形式，理由是性能（代码文件 DictionarySample/Employee.cs）：

```
[Serializable]
public class Employee
{
    private string name;
    private decimal salary;
    private readonly EmployeeId id;

    public Employee(EmployeeId id, string name, decimal salary)
    {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    public override string ToString()
    {
        return String.Format("{0}: {1, -20} {2:C}",
            id.ToString(), name, salary);
    }
}
```

在示例应用程序的 Main 方法中，创建了一个新的 Dictionary<TKey, TValue> 实例，其中键的类型为 EmployeeId，值的类型为 Employee。构造函数分配 31 个元素的容量。请记住，容量基于素数。但是，当你分配一个不是素数的值时，无需担心。Dictionary<TKey, TValue> 类本身会为你处理此问题，并调整传递的整数以分配容量。员工对象的 ID 被创建并使用 Add 方法添加到字典中。除了使用 Add 方法，你还可以使用索引器向字典添加键和值，如下所示，员工 Matt 和 Brad（代码文件 DictionarySample/Program.cs）：

```
static void Main()
{
    var employees = new Dictionary<EmployeeId, Employee>(31);

    var idTony = new EmployeeId("C3755");
    var tony = new Employee(idTony, "Tony Stewart", 379025.00m);
    employees.Add(idTony, tony);
    Console.WriteLine(tony);

    var idCarl = new EmployeeId("F3547");
    var carl = new Employee(idCarl, "Carl Edwards", 403466.00m);
    employees.Add(idCarl, carl);
    Console.WriteLine(carl);

    var idKevin = new EmployeeId("C3386");
    var kevin = new Employee(idKevin, "Kevin Harvick", 415261.00m);
    employees.Add(idKevin, kevin);
    Console.WriteLine(kevin);

    var idMatt = new EmployeeId("P3323");
    var matt = new Employee(idMatt, "Matt Kenseth", 158930.00m);
    employees[idMatt] = matt;
    Console.WriteLine(matt);

    var idBrad = new EmployeeId("D3234");
    var brad = new Employee(idBrad, "Brad Keselowski", 322295.00m);
    employees[idBrad] = brad;
    Console.WriteLine(brad);

    while (true)
    {
        Console.Write("Enter employee id (X to exit) ");
        var userInput = Console.ReadLine();
        userInput = userInput.ToUpper();
        if (userInput == "X") break;

        EmployeeId id;
        try
        {
            id = new EmployeeId(userInput);
        }
        catch (EmployeeIdException ex)
        {
            Console.WriteLine(ex.Message);
        }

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
}
```

将条目添加到字典后，在 while 循环内从字典中读取员工。系统提示用户输入员工编号以存储在变量 userInput 中，用户可以通过输入 X 退出应用程序。如果键在字典中，则使用 Dictionary<TKey, TValue> 类的 TryGetValue 方法进行检查。如果找到键，TryGetValue 返回 true，否则返回 false。如果找到值，则与键关联的值存储在 employee 变量中。此值写入控制台。

> **注意** 你也可以使用 Dictionary<TKey, TValue> 类的索引器而不是 TryGetValue 来访问存储在字典中的值。但是，如果未找到键，索引器会抛出 KeyNotFoundException 类型的异常。

运行应用程序会产生以下输出：

```
Enter employee ID (x to exit)> C386
C00336: Kevin Harwick $415,261.00
Enter employee ID (x to exit)> P547
P003547: Carl Edwards $403,466.00
Enter employee ID (x to exit)> X
Press any key to continue...
```

## 查找

Dictionary<TKey, TValue> 每个键只支持一个值。类 Lookup<TKey, TElement>
类似于 Dictionary<TKey, TValue>，但将键映射到值的集合。此类在程序集 System.Core 中实现，并使用命名空间 System.Linq 定义。

Lookup<TKey, TElement> 不能像普通字典那样创建。相反，你必须调用
方法 ToLookup，它返回一个 Lookup<TKey, TElement> 对象。ToLookup 方法是一个
扩展方法，适用于每个实现 IEnumerable<T> 的类。在以下示例中，填充了一个 Racer 对象列表。因为 List<T> 实现 IEnumerable<T>，所以可以在 racers 列表上调用 ToLookup
方法。此方法需要一个 Func<TSource, TKey> 类型的委托，用于定义键的选择器。在这里，通过使用 lambda
表达式 r => r.Country 根据国家选择赛车手。foreach 循环仅使用索引器访问来自澳大利亚的赛车手（代码文件 LookupSample/Program.cs）：

```
var racers = new List<Racer>();
racers.Add(new Racer("Jacques", "Villeneuve", "Canada", 11));
racers.Add(new Racer("Alan", "Jones", "Australia", 12));
racers.Add(new Racer("Jackie", "Stewart", "United Kingdom", 27));
racers.Add(new Racer("James", "Hunt", "United Kingdom", 10));
racers.Add(new Racer("Jack", "Brabham", "Australia", 14));
var lookupRacers = racers.ToLookup(r => r.Country);
foreach (Racer r in lookupRacers["Australia"])
{
    Console.WriteLine(r);
}
```

> **注意** 你可以在第 11 章“语言集成查询”中阅读更多关于扩展方法的内容。lambda 表达式在第 8 章“委托、lambda 表达式和事件”中解释。

输出显示来自澳大利亚的赛车手：

- Alan Jones
- Jack Brabham

## 排序字典

SortedDictionary<TKey, TValue> 是一个二叉搜索树，其中项基于键进行排序。键类型必须实现接口 IComparable<TKey>。如果键类型不可排序，你也可以创建实现 IComparer<TKey> 的比较器，并将比较器作为构造函数参数分配给排序字典。

本章前面你读过 SortedList<TKey, TValue>。SortedDictionary<TKey, TValue> 和 SortedList<TKey, TValue> 具有类似的功能，但因为 SortedList<TKey, TValue> 是作为基于数组的列表实现的，而 SortedDictionary<TKey, TValue> 是作为字典实现的，所以这些类具有不同的特性：

- *SortedList<TKey, TValue> 使用的内存比 SortedDictionary<TKey, TValue> 少。*
- *SortedDictionary<TKey, TValue> 具有更快的元素插入和删除速度。*
- *当使用已排序数据填充集合且不需要容量更改时，SortedList<TKey, TValue> 更快。*

> **注意** SortedList 使用的内存比 SortedDictionary 少。SortedDictionary 在插入和删除未排序数据时更快。

## 集合

仅包含不同项的集合称为集合。.NET Framework 包含两个集合，HashSet<T> 和 SortedSet<T>，它们都实现接口 ISet<T>。HashSet<T> 包含一个无序的不同项列表；使用 SortedSet<T> 时，列表是有序的。

ISet<T> 接口提供方法来创建多个集合的并集、集合的交集，或提供一个集合是否是另一个集合的超集或子集的信息。

在以下示例代码中，创建并填充了三个 string 类型的新集合，填充内容为 Formula-1 赛车。HashSet<T> 类实现 ICollection<T> 接口。但是，Add 方法是显式实现的，并且类提供了一个不同的 Add 方法，如你在此处所见。Add 方法的不同之处在于返回类型；返回一个布尔值以提供元素是否已添加的信息。如果元素已在集合中，则不会添加，并返回 false（代码文件 SetSample/Program.cs）：

```
var companyTeams = new HashSet<string>() { "Ferrari", "McLaren" };
var traditionalTeams = new HashSet<string>() { "Ferrari", "McLaren" };
var publicTeams = new HashSet<string>()
{
    "Red Bull", "Toro Rosso", "Force India", "Sauber"
};
if (privateTeams.Add("Williams"))
Console.WriteLine("Williams added");
if (companyTeams.Add("McLaren"))
Console.WriteLine("McLaren was already in this set");
```

这两个 Add 方法的结果写入控制台：

Williams 已添加 McLaren 已在此集合中

方法 IsSubsetOf 和 IsSupersetOf 将一个集合与实现 IEnumerable<T> 接口的集合进行比较，并返回布尔结果。在此，IsSubsetOf 验证是否每个元素

