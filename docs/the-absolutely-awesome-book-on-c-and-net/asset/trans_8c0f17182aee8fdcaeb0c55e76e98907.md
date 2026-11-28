

LINQ 中的左外部联接（left outer join）语法相当复杂，如果只是匆匆一瞥，很容易让人困惑。然而，一旦你理解了处理过程中发生了什么，就不会再觉得它难以理解和记忆了。

## Q52. LINQ 中提供了哪些集合（Set）操作？

LINQ 为集合操作提供了一整套扩展方法。它们并不局限于实现了 `ISet<T>` 接口的类。与所有 LINQ 方法一样，它们可以用于任何实现了 `IEnumerable<T>` 接口的类。

所有集合操作都返回一个 `IEnumerable<T>`。

`Union` 方法的结果是出现在任一输入集合中的项所组成的序列。如果某项同时出现在两个集合中，它在结果中只包含一次：

```csharp
var list1 = new[] { 1, 2, 3 };
var list2 = new[] { 3, 4, 5 };

var query = list1.Union(list2); // = { 1, 2, 3, 4, 5 }
```

而 `Intersect` 方法只返回同时出现在两个输入集合中的项。同样，它们在结果中也只包含一次：

```csharp
var list1 = new[] { 1, 2, 3 };
var list2 = new[] { 3, 4, 5 };

var query = list1.Intersect(list2); // = { 3 }
```

与前两个方法不同，`Except` 方法不是对称的。它以第一个集合为基础，但会跳过其中也出现在第二个集合中的任何项：

```csharp
var list1 = new[] { 1, 2, 3 };
var list2 = new[] { 3, 4, 5 };

var query = list1.Except(list2); // = { 1, 2 }
```

最后一个返回 `IEnumerable<T>` 的方法只作用于单个输入集合。`Distinct` 方法会移除所有重复项。结果中每一项只包含一次，即使它在输入集合中出现了多次：

```csharp
var list = new[] { 1, 2, 1, 3, 1, 4, 1, 5 };

var query = list.Distinct(); // = { 1, 2, 3, 4, 5 }
```

到目前为止列出的所有方法都有带一个额外比较器（comparer）参数的重载。如果指定了该参数，它将被用来判断两项是否应被视为相等。当你不能或不想重写集合中类的 `Equals` 方法时，这会很有用。例如，你可能希望保留默认的 `Equals` 方法实现（它只把同一个实例视为相等），但又能根据一个或多个属性的值来比较实例。

比较器必须实现 `IEqualityComparer<T>` 接口：

```csharp
public class PersonComparer : IEqualityComparer<Person>
{
    public bool Equals(Person x, Person y)
    {
        return x.Id == y.Id;
    }

    public int GetHashCode(Person obj)
    {
        return obj.Id.GetHashCode();
    }
}
```

与重写 `Equals` 方法时一样，`GetHashCode` 方法必须与 `Equals` 方法中的逻辑相匹配，也就是说，对于被 `Equals` 方法视为相等的实例，它必须返回相同的值。

可以将这样一个比较器的实例传递给 `Distinct` 方法，例如：

```csharp
var persons = new[]
{
    new Person { Id = 1 },
    new Person { Id = 2 },
    new Person { Id = 1 }
};

var query = persons.Distinct(new PersonComparer()); // .Count() == 2
```

由于比较器的作用，两个 `Id` 属性值相同的实例被视为相等，结果中只包含了其中一个。如果我不传入我的比较器，那么三个项都将包含在结果中（假设没有重写 `Equals` 方法）：

```csharp
var query = persons.Distinct(); // .Count() == 3
```

作为 LINQ 扩展方法提供的集合操作并不能完全替代实现了 `ISet<T>` 接口的专用集合。当大多数时候需要另一种类型的集合（不实现 `ISet<T>`），但偶尔必须执行一次集合操作时，它们会非常有用。

然而，LINQ 扩展方法不会修改原始集合。如有必要，其结果只能保存在一个新的集合中。相比之下，实现了 `ISet<T>` 接口的类中的集合操作会修改现有集合。而且即使使用 `Add` 方法向该集合添加项，集合语义也会被保留，即任何项在集合中都不能出现一次以上。

## Q53. 如何聚合 LINQ 查询结果？

所有聚合方法都会处理一个项集合并返回单个值。LINQ 提供了一系列专用的聚合方法，以及一个非常灵活的、名称通用的 `Aggregate` 方法，你可以用它来实现自己的自定义聚合逻辑。

最简单的聚合方法是 `Count`。它将返回给定集合中项的数量：

```csharp
var list = new[] { 1, 2, 3, 4, 5 };
var count = list.Count(); // 5
```

有一个可接受谓词委托的重载。在这种情况下，只有匹配该谓词的项才会被计数：

```csharp
var count = list.Count(x => x % 2 == 0); // 2
```

`Count` 方法返回一个 `int` 值。如果结果超过该数据类型所支持的最大值（$2^{31} - 1 = 2,147,483,647$），则会抛出 `OverflowException`。为避免这种情况，可以改用 `LongCount` 方法，它返回一个 `long` 值。

其他内置的专用聚合方法执行常见的数值聚合操作。它们返回最小值、最大值，计算总和或计算集合中所有项的平均值：

```csharp
var list = new[] { 1, 2, 3, 4, 5 };

var min = list.Min(); // = 1
var max = list.Max(); // = 5
var sum = list.Sum(); // = 15
var average = list.Average(); // = 3
```

所有数值类型都有定义好的重载。对于非数值类型，必须使用带转换委托参数的重载。该委托从待聚合的项中提取或计算出数值：

```csharp
var persons = new[]
{
    new Person { FirstName = "John", LastName = "Doe", Age = 33 },
    new Person { FirstName = "Jane", LastName = "Roe", Age = 24 },
    new Person { FirstName = "Max", LastName = "Lane", Age = 42 }
};

var minAge = persons.Min(person => person.Age); // = 24
```

如果到目前为止描述的方法都无法满足你的聚合需求，你就需要使用 `Aggregate` 方法。它最重要的参数是用于聚合项的那个函数，该函数把迄今为止的聚合值与当前项结合起来：

```csharp
static T Aggregate<T>(this IEnumerable<T> source, Func<T, T, T> func);
```

还有带两个辅助参数的方法重载：

- 初始聚合值（也称为种子，seed）。
- 一个投影委托，用于把最终的聚合值转换为结果。

下面的代码使用了所有参数：

```csharp
var persons = new[]
{
    new Person { FirstName = "John", LastName = "Doe", Age = 33 },
    new Person { FirstName = "Jane", LastName = "Roe", Age = 24 },
    new Person { FirstName = "Max", LastName = "Lane", Age = 42 }
};

var youngestFullName = persons.Aggregate<Person, Person, string>(
    seed: null,
    (youngest, person) => youngest == null || person.Age < youngest.Age 
        ? person : youngest,
    youngest => youngest != null ? 
        $"{youngest.FirstName} {youngest.LastName}" : 
        null
); // = "Jane Roe"
```

上面的方法调用返回集合中最年轻那个人的全名。它把结果初始化为 null，表示尚未找到最年轻的人。第二个参数包含核心逻辑：

- 如果当前人是集合中的第一个，或者比迄今为止最年轻的人更年轻，则返回当前人。
- 否则，返回迄今为止已找到的最年轻的人，即如果当前人年龄相同或更大。

最后一个参数把已找到那个人的名和姓拼接成全名，并正确处理 null 值——对于空集合，null 值将是最终的聚合值。

## Q54. 如何对 LINQ 查询结果进行分组？

SQL 查询的一个重要部分就是能够按一个或多个列对查询结果进行分组。

LINQ 支持这一点，既支持查询语法也支持方法语法。作为额外的好处，结果在返回前不需要被扁平化。它们可以保持由分组创建的两级结构。

**在查询语法中**，使用 `group by` 子句对结果进行分组。生成的查询与 SQL 查询非常相似：

```csharp
var query = from word in words
            group word by word.Length;
```

**在方法语法中**，则改用 `GroupBy` 方法：

```csharp
var query = words.GroupBy(word => word.Length);
```

在这两种情况下，结果的类型都是 `IEnumerable<IGrouping<int, string>>`。`IGrouping<TKey, TSource>` 可能比较陌生，所以让我们看看如何遍历

