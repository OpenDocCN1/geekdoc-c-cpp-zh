

collection 以生成一个新集合，该集合要么与指定的 HashSet<T> 集合相交，要么与其并集，要么不包含其中的项。这些操作具有破坏性，因为它们会用新数据集覆盖原始 HashSet<T> 对象的内容。

你还可以使用 IsSubsetOf、IsSupersetOf、IsProperSubsetOf 和 IsProperSupersetOf 方法，确定一个 HashSet<T> 集合中的数据是否是另一个集合的超集或子集。这些方法返回一个布尔值，并且是非破坏性的。

在内部，HashSet<T> 集合作为哈希表存储，从而实现对项的快速查找。但是，大型 HashSet<T> 集合可能需要大量内存才能快速运行。

以下示例演示了如何填充 HashSet<T> 集合，并说明了如何使用 IntersectWith 方法查找两个集合中重叠的数据：

```
using System;
using System.Collections.Generic;
...
HashSet<string> employees = new HashSet<string>(new string[] { "Fred", "Bert", "Harry", "John" });
HashSet<string> customers = new HashSet<string>(new string[] { "John", "Sid", "Harry", "Diana" });

employees.Add("James");
customers.Add("Francesca");

Console.WriteLine("Employees:");
foreach (string name in employees)
{
    Console.WriteLine(name);
}

Console.WriteLine("");
Console.WriteLine("Customers:");
foreach (string name in customers)
{
    Console.WriteLine(name);
}

Console.WriteLine("\nCustomers who are also employees:");
customers.IntersectWith(employees);
foreach (string name in customers)
{
    Console.WriteLine(name);
}
}
```

此代码生成以下输出：

Employees:
Fred
Bert
Harry
John
James

Customers:
John
Sid
Harry
Diana
Francesca
Customers who are also employees:
John
Harry

注意 System.Collections.Generic 命名空间还提供 SortedSet<T> 集合类型，其操作方式与 HashSet<T> 类类似。正如名称所暗示的，主要区别在于数据按排序顺序维护。SortedSet<T> 和 HashSet<T> 类可以互操作；例如，你可以对 SortedSet<T> 集合与 HashSet<T> 集合取并集。

## 使用集合初始化器

前一部分的示例已向你展示了如何使用最适合该集合的方法向集合中添加单个元素（List<T> 集合的 Add、Queue<T> 集合的 Enqueue、Stack<T> 集合的 Push，等等）。你还可以在声明集合类型时使用类似于数组支持的语法对其进行初始化。例如，以下语句创建并初始化前面所示的 numbers List<int> 对象，演示了反复调用 Add 方法的替代方案：

```
List<int> numbers = new List<int>(){10, 9, 8, 7, 7, 6, 5, 10, 4, 3, 2, 1};
```

在内部，C# 编译器将此初始化转换为对 Add 方法的一系列调用。因此，你只能对实际支持 Add 方法的集合使用此语法。（Stack<T> 和 Queue<T> 类不支持。）

对于采用键/值对的更复杂集合（例如 Dictionary<TKey, TValue> 类），你可以使用索引器表示法为每个键指定一个值，如下所示：

```
Dictionary<string, int> ages = new Dictionary<string, int>()
{
    ["John"] = 53,
    ["Diana"] = 53,
    ["James"] = 26,
    ["Francesca"] = 23
};
```

如果你愿意，也可以在初始化器列表中将每个键/值对指定为匿名类型，如下所示：

```
Dictionary<string, int> ages = new Dictionary<string, int>()
{
    {"John", 53},
    {"Diana", 53},
    {"James", 26},
    {"Francesca", 23}
};
```

在这种情况下，每对中的第一项是键，第二项是值。为了使代码尽可能易读，我建议在初始化字典类型时尽可能使用索引器表示法。

## 查找方法、谓词和 Lambda 表达式

使用面向字典的集合（Dictionary<TKey, TValue>、SortedDictionary<TKey, TValue> 和 SortedList<TKey, TValue>），你可以通过指定要查找的键来快速查找值，并可以使用数组表示法访问该值，如前面的示例所示。其他支持非键随机访问的集合（例如 List<T> 和 LinkedList<T> 类）不支持数组表示法，而是提供 Find 方法来定位项。

对于这些类，Find 方法的参数是一个谓词，用于指定要使用的搜索条件。谓词的形式是一个方法，它检查集合中的每个项，并返回一个布尔值，指示该项是否匹配。在 Find 方法的情况下，一旦找到第一个匹配项，就会返回相应的项。请注意，List<T> 和 LinkedList<T> 类还支持其他方法，例如 FindLast（返回最后一个匹配对象），而 List<T> 类还提供 FindAll 方法（返回所有匹配对象的 List<T> 集合）。

指定谓词的最简单方法是使用 Lambda 表达式。Lambda 表达式是返回方法的表达式。这听起来有点奇怪，因为迄今为止你在 C# 中遇到的大多数表达式实际上都返回一个值。如果你熟悉 Haskell 等函数式编程语言，那么你可能对这个概念很熟悉。如果你不熟悉，也不用担心。Lambda 表达式并不特别复杂，在你习惯了新的语法后，你会发现它们非常有用。

> 注意 如果你想了解有关使用 Haskell 进行函数式编程的更多信息，请访问 Haskell 编程语言网站 http://www.haskell.org/haskellwiki/Haskell。

第 3 章“编写方法和应用作用域”解释了，典型的方法由四个元素组成：返回类型、方法名、参数列表和方法体。Lambda 表达式包含其中两个元素：参数列表和方法体。Lambda 表达式不定义方法名，返回类型（如果有）是根据使用 Lambda 表达式的上下文推断的。在 Find 方法的情况下，谓词依次处理集合中的每个项；谓词的主体必须检查该项，并根据其是否匹配搜索条件返回 true 或 false。以下示例演示了 List<Person> 集合上的 Find 方法（以粗体突出显示），其中 Person 是一个结构体。Find 方法返回列表中 ID 属性设置为 3 的第一个项：

```
struct Person
{
    public int ID { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}
...
// Create and populate the personnel list
List<Person> personnel = new List<Person>()
{
    new Person() { ID = 1, Name = "John", Age = 53 },
    new Person() { ID = 2, Name = "Sid", Age = 28 },
    new Person() { ID = 3, Name = "Fred", Age = 34 },
    new Person() { ID = 4, Name = "Paul", Age = 22 },
};
```

```
// Find the member of the list that has an ID of 3
Person match = personnel.Find((Person p) => { return p.ID == 3; });
Console.WriteLine("ID: {0}; Name: {1}; Age: {2}", match.ID, match.Name, match.Age);
```

此代码生成的输出如下：

ID: 3
Name: Fred
Age: 34

在对 Find 方法的调用中，`(Person p) => { return p.ID == 3; }` 参数是实际执行工作的 Lambda 表达式。它包含以下语法项：

- **用括号括起来的参数列表** 与常规方法一样，如果你定义的方法（如前面的示例所示）不接受参数，仍然必须提供括号。在 Find 方法的情况下，谓词会依次获得集合中的每个项，并将该项作为参数传递给 Lambda 表达式。
- **=> 运算符** 这向 C# 编译器指示这是一个 Lambda 表达式。
- **方法体** 此处所示的示例非常简单，只包含一条语句，该语句返回一个布尔值，指示参数中指定的项是否匹配搜索条件。但是，Lambda 表达式可以包含多条语句，你可以按照自己觉得最易读的方式对其进行格式化。只需记住在每条语句后添加分号，就像在普通方法中一样。

> **重要** 你还在第 3 章中了解到，`=>` 运算符用于定义表达式体方法。令人困惑的是，这是 `=>` 运算符的一种重载用法。尽管存在一些概念上的相似之处，但表达式体方法和 Lambda 表达式在语义（和功能）上截然不同；你不应将它们混淆。

严格来说，Lambda 表达式的主体可以是包含多条语句的方法体，也可以是单个表达式。如果 Lambda 表达式的主体仅包含单个表达式，则可以省略大括号和分号（但仍需要分号来完成整个语句）。此外，如果表达式只接受一个参数，则可以省略围绕参数的括号。最后，在许多情况下，你实际上可以省略参数的类型

