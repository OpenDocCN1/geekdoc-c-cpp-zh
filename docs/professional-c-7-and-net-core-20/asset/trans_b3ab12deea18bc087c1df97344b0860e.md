

旧元组也可以解构为特定字段。以下示例展示了将元组 t1 解构为字段 s、i 和 b：

```csharp
static void TupleCompatibility()
{
    //...
    (string s, int i, bool b, Person p) = t1; // Deconstruct
    Console.WriteLine($"new tuple - string: {s}, number: {i}, bool: {b},
        Person: {p}");
    //...
}
```

也可以反过来进行此操作。新的值元组可以使用 ToTuple 方法转换为元组。当然，此时需要使用 Item1、Item2、Item3 等来指定成员。

```csharp
static void TupleCompatibility()
{
    // convert ValueTuple to Tuple
    (string s, int i, bool b, Person) t1 = t2.ToTuple();
    Console.WriteLine($"old tuple - string: {t1.Item1}, number: {t1.Item2}, " +
        $"bool: {t1.Item3}, Person: {t1.Item4}");
}
```

## 推断元组名称

C# 7.1 的一项新功能是元组名称推断。先前声明的 Divide 方法返回一个带有 result 和 remainder 名称的元组。返回的元组写入变量 t1，其中使用这些名称来访问元组字段。当第二次调用 Divide 方法时，元组结果写入一个带有 res 和 rem 名称的元组。从返回的元组中，result 写入 res，remainder 写入 rem。t3 使用定义了 res 和 rem 字段的元组字面量创建，并相应地从元组 t1 分配值。本示例中的第四个元组使用了名称推断。t4 使用与元组 t1 中的名称相同的元组字面量创建。在不为元组成员命名的情况下访问 result 和 remainder 字段，将采用与来自 t1 相同的名称。t4 也具有名为 result 和 remainder 的成员（代码文件 Tuples/Program.cs）：

```csharp
private static void TupleNames()
{
    var t1 = Divide(9, 4);
    Console.WriteLine($"{t1.result}, {t1.remainder}");

    (int res, int rem) t2 = Divide(11, 3);
    Console.WriteLine($"{t2.res}, {t2.rem}");

    var t3 = (res: t1.result, rem: t1.remainder);

    // use inferred names
    var t4 = (t1.result, t1.remainder);
    Console.WriteLine($"{t4.result}, {t4.remainder}");
}
```

> 注意 元组名称推断至少需要 C# 7.1。你需要在 csproj 项目文件中使用 LangVersion 指定此版本，或通过 Visual Studio 中的项目设置指定。

## 带链表的元组

元组的一个实际用途是与链表一起使用。使用链表时，一个项（即 LinkedListNode）包含值和对下一项的引用。在以下代码片段中，你创建一个包含 10 个元素的 LinkedList。然后使用 do/while 语句遍历此列表。在循环中，使用元组字面量来访问 LinkedListNode 的 value 和 next 属性。通过解构，值写入变量 value，链表中的下一项写入变量 node，该变量再次保存在 LinkedListNode 中（代码文件 Tuples/Program.cs）：

```csharp
static void TuplesWithLinkedList()
{
    Console.WriteLine(nameof(TuplesWithLinkedList));
    var list = new LinkedList<int>(Enumerable.Range(0, 10));

    int value;
    LinkedListNode<int> node = list.First;
    do
    {
        (value, node) = (node.Value, node.Next);
        Console.WriteLine(value);
    } while (node != null);
    Console.WriteLine();
}
```

> 注意 链表在第 10 章“集合”中讨论。

## 带 LINQ 的元组

上一章演示了如何在 LINQ 语句中使用匿名类型和元组。让我们将一个 LINQ 查询从匿名类型更改为元组。以下 LINQ 查询在 Select 方法的参数中创建一个带有 LastName 和 Starts 属性的匿名类型（代码文件 Tuples/Program.cs）：

```csharp
static void UsingAnonymousTypes()
{
    var racerNamesAndStarts = Formula1.GetChampions()
        .Where(r => r.Country == "Italy")
        .OrderByDescending(r => r.Wins)
        .Select(r => new
        {
            r.LastName,
            r.Starts
        });

    foreach (var r in racerNamesAndStarts)
    {
        Console.WriteLine($"{r.LastName}, starts: {r.Starts}");
    }
}
```

将花括号更改为圆括号会创建一个带有 LastName 和 Starts 字段的元组：

```csharp
static void UsingTuples()
{
    var racerNamesAndStarts = Formula1.GetChampions()
        .Where(r => r.Country == "Italy")
        .OrderByDescending(r => r.Wins)
        .Select(r =>
    {
        r.LastName,
        r.Starts
    })
    foreach (var r in racerNamesAndStarts)
    {
        Console.WriteLine($"{r.LastName}, starts: {r.Starts}");
    }
}
```

> 注意 使用匿名类型时，会创建一个类，因此该类的实例分配在堆上并需要由垃圾回收器回收。相比之下，元组是值类型并存储在栈上。元组可能具有性能优势。

## 解构

你已经看到过元组的解构——将元组写入简单变量。解构也可以用于任何类型：将类或结构体解构为其各个部分。

例如，先前显示的 Person 类可以解构为名和姓（代码文件 Tuples/Program.cs）：

```csharp
private static void Deconstruct()
{
    var p1 = new Person("Katharina", "Nagel");
    (var first, var last) = p1;
    Console.WriteLine($"{first} {last}");
}
```

所需做的就是创建一个 Deconstruct 方法，将各个部分填充到 out 参数中（代码文件 Tuples/Person.cs）：

```csharp
public class Person
{
    public Person(string firstName, string lastName)
    {
        FirstName = firstName;
        LastName = lastName;
    }
    public string FirstName { get; }
    public string LastName { get; }
    public override string ToString() => $"{FirstName} {LastName}";
    public void Deconstruct(out string firstName, out string lastName)
    {
        firstName = FirstName;
        lastName = LastName;
    }
}
```

解构是通过名为 Deconstruct 的方法实现的。此方法始终为 void 类型，并使用 out 参数返回各个部分。你可能会疑惑，为什么创建元组的方法不能通过返回元组来实现。原因是允许重载。你可以使用不同的参数类型实现多个 Deconstruct 方法。在返回元组时，这不可能实现。在 C# 中，重载方法不能仅通过其返回类型来选择。

## 带扩展方法的解构

解构也可以在不向应被解构的类添加 Deconstruct 方法的情况下实现：通过使用扩展方法。以下代码示例为 Racer 类型定义了一个扩展方法，用于将 Racer 解构为 firstName、lastName、starts 和 wins（代码文件 Tuples/RacerExtensions.cs）：

```csharp
public static class RacerExtensions
{
    public static void Deconstruct(this Racer r, out string firstName,
        out string lastName, out int starts, out int wins)
    {
        firstName = r.FirstName;
        lastName = r.LastName;
        starts = r.Starts;
        wins = r.Wins;
    }
}
```

以下代码片段将 Racer 解构为变量 first 和 last。Starts 和 wins 被忽略（代码文件 Tuples/Program.cs）：

```csharp
static void DeconstructWithExtensionsMethods()
{
    var racer = Formula1.GetChampions().Where(
        r => r.LastName == "Lauda").First();
    (string first, string last, _, _) = racer;
    Console.WriteLine($"{first} {last}");
}
```

元组是 C# 7 最重要的改进之一（如果不是最重要的改进的话）。接下来，让我们进入模式匹配，这是 C# 7 的另一个出色功能。

## 模式匹配

从面向对象的角度来看，最好始终使用具体类型和接口来解决问题。然而，这通常并不容易做到。从数据库中，查询可能会给你不同的对象类型，这些类型与任何层次结构都无关。当你访问 API 服务时，可能会返回一个列表或一个单一对象——或者根本不返回任何内容。因此，方法通常应该能够处理多种类型。模式匹配可以提供帮助。

为本示例，创建了一个包含不同对象的数组。名为 data 的数组第一个元素包含 null，第二个元素是值为 42 的整数，接着是一个字符串、一个 Person 类型的对象，以及一个包含 Person 对象的数组（代码文件 PatternMatching/Program.cs）：

```csharp
static void Main()
{
    var p1 = new Person("Katharina", "Nagel");
    var p2 = new Person("Matthias", "Nagel");
    var p3 = new Person("Stephanie", "Nagel");
    object[] data = { null, 42, "string", p1, new Person[]{ p2, p3 } };
    foreach (var item in data)
    {
        IOperator(item);
    }
    foreach (var item in data)
    {
        SwitchStatement(item);
    }
}
```

