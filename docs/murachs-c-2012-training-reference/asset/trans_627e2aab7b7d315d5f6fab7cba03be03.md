

## 如何使用泛型

在第 8 章中，你学习了如何使用泛型集合，例如由 List<>、SortedList<>、Stack<> 和 Queue<> 类定义的集合。大多数时候，当你需要处理对象集合时，可以使用 .NET Framework 中的这些或其他集合。但是，有时你可能需要使用泛型来定义自己的泛型集合，以添加 .NET Framework 泛型集合中不可用的某些功能。如果是这种情况，接下来的主题将向你展示如何操作。此外，它们还揭示了 .NET Framework 中可用泛型集合的内部工作原理。

## 如何编写定义泛型集合的类

图 15-7 的第 1 部分显示了一个名为 CustomList<> 的类，该类定义了一个泛型集合。虽然这个类很简单，并且没有提供任何改进 List<> 类的额外功能，但它说明了定义泛型集合所需的所有基本原理。

首先，在类名后的尖括号内声明一个名为 T 的数据类型变量。该变量表示从类创建对象时为类指定的数据类型。例如，如果你像这样创建自定义列表类：

```
CustomList<Product> products = new CustomList<Product>();
```

编译器会在每次编写 T 变量时用 Product 类型替换它。因此，在编写 CustomList 类时，你可以使用 T 变量来表示为类指定的数据类型。

首先，这个类声明一个类型为 T 的私有 List<> 变量。因此，这个私有列表可以存储任何数据类型。然后，Add 方法将类型为 T 的对象添加到私有列表中。接下来，这个类的只读索引器返回指定索引处的类型为 T 的对象，Count 属性返回列表中的项目数。最后，这个类声明一个标准的 ToString 方法，该方法返回表示列表中存储的类型为 T 的对象的字符串。

虽然这个 CustomList 类使用 T 作为类的类型参数名，但你可以在此处使用任何参数名。例如，你可以使用较长的名称，如 DocumentType。但是，大多数泛型类使用 T 作为类型参数的名称。此规则的主要例外是使用包含键和值的字典的泛型集合。这些泛型集合通常使用 K 作为键类型，V 作为值类型，如下所示：

```
public class CustomDictionary<K, V>
```

顺便说一句，这展示了如何定义接受两个类型参数的泛型类，这是可能的，但很少见。

## 使用泛型的 CustomList<> 类

```
public class CustomList<T>
{
    private List<T> list = new List<T>();

    // an Add method
    public void Add(T item)
    {
        list.Add(item);
    }

    // a read-only indexer
    public T this[int i]
    {
        get
        {
            return list[i];
        }
    }

    // a read-only property
    public int Count
    {
        get
        {
            return list.Count;
        }
    }

    // the ToString method
    public override string ToString()
    {
        string listString = "";
        for (int i = 0; i < list.Count; i++)
            listString += list[i].ToString() + "\n";
        return listString;
    }
}
```

### 说明

- 你可以使用泛型来定义类型安全的集合，该集合可以接受任何类型的元素。
- 要为泛型集合定义类，请在类名后编写尖括号，并在括号内指定类型参数。然后，在类中，你可以在可能使用数据类型的任何位置使用类型参数。例如，你可以将其用作方法的返回类型或参数类型。
- 按照惯例，大多数程序员将字母 T 用作大多数类的类型参数。但是，你可以在此处使用任何参数名。

图 15-7 的第 2 部分显示了一些使用第 1 部分中定义的 CustomList<> 类的代码。首先，第一个测试创建一个可以存储 int 类型的 CustomList<> 类，将两个 int 值添加到列表中，并将这些值打印到控制台。然后，第二个测试创建一个可以存储 Product 类型的 CustomList<> 类，将两个 Product 对象添加到列表中，并将这些对象打印到控制台。

此示例表明 CustomList<> 类可以存储值类型（如 int 类型）或引用类型（如 Product 类型）。更重要的是，它表明 CustomList<> 类的工作方式与 .NET Framework 定义的其他泛型类类似，尽管它尚未提供与这些类一样多的功能。请注意，此示例的输出假设 Product 类包含一个 ToString 方法，该方法返回包含产品代码、描述和价格（由制表符分隔）的字符串。

## 使用 CustomList<> 类的代码

```
// Test 1
Console.WriteLine("List 1 - ints");
CustomList<int> list1 = new CustomList<int>();
int i1 = 11;
int i2 = 7;
list1.Add(i1);
list1.Add(i2);
Console.WriteLine(list1.ToString());

// Test 2
Console.WriteLine("List 2 - Products");
CustomList<Product> list2 = new CustomList<Product>();
Product p1 = new Product("VB12", "Murach's Visual Basic 2012", 54.50m);
Product p2 = new Product("CS12", "Murach's C# 2012", 54.50m);
list2.Add(p1);
list2.Add(p2);
Console.WriteLine(list2.ToString());
```

## 生成的输出

列表 1 - ints
11
7

列表 2 - 产品
VB12   Murach's Visual Basic 2012      $54.50
CS12   Murach's C# 2012                $54.50

### 说明

- 泛型 CustomList<> 类的工作方式与第 8 章中描述的 .NET Framework 泛型集合类类似。
- 上面显示的输出假设 Product 类包含一个 ToString 方法，该方法显示由制表符分隔的产品代码、描述和价格。

## .NET Framework 定义的一些泛型接口

.NET Framework 的泛型集合与图 15-8 中描述的泛型接口配合使用。如果将这些接口与图 15-2 中介绍的接口进行比较，你会发现大多数泛型接口都有对应的常规接口。但是，泛型接口使用尖括号来指定接口的数据类型，就像泛型类使用尖括号来指定类的数据类型一样。此外，泛型接口存储在 System.Collections.Generic 命名空间中，并旨在与该命名空间中存储的泛型集合配合使用。

如果你决定定义自己的泛型集合，例如前一图中显示的 CustomList<> 类，你可能需要实现其中一些接口。例如，如果你想能够使用 foreach 循环遍历泛型集合，则需要实现 IEnumerable<> 接口。你将在图 15-11 中学习如何操作。但是，首先，你将在下一图中学习如何实现 IComparable<> 接口。

## 常用的泛型 .NET 接口

| 接口 | 成员 | 说明 |
| :--- | :--- | :--- |
| `IComparable<>` | `int CompareTo(T)` | 比较类型 T 的对象。 |

## 泛型集合常用的 .NET 接口

| 接口 | 成员 | 说明 |
| :--- | :--- | :--- |
| `IEnumerable<>` | `IEnumerator<T> GetEnumerator()` | 为集合获取类型 T 的枚举数。 |
| `ICollection<>` | `int Count`<br>`bool IsReadOnly`<br>`T SyncRoot`<br>`Add(T)`<br>`void Clear()`<br>`bool Contains(T)`<br>`bool CopyTo(array, int)`<br>`bool Remove(T)` | 为可枚举集合提供基本属性。此接口继承 `IEnumerable<>`。 |
| `IList<>` | `[int]`<br>`int IndexOf(T)`<br>`void Insert(int, T)`<br>`bool RemoveAt(int)` | 管理基本对象列表。此接口继承 `ICollection<>` 和 `IEnumerable<>`。 |
| `IDictionary<>` | `[int]`<br>`ICollection<> Keys`<br>`ICollection<> Values`<br>`void Add(K, V)`<br>`bool ContainsKey(K)`<br>`bool Remove(K)`<br>`bool TryGetValue(K, V)` | 管理键/值对集合。此接口继承 `ICollection<>` 和 `IEnumerable<>`。 |

### 说明

- .NET Framework 定义了许多泛型接口。这些接口对于使用定义泛型集合的类特别有用，并且与图 15-2 中描述的大多数常规接口相对应。
- `ICollection<>` 接口继承 `IEnumerable<>` 接口，这意味着任何实现 `ICollection<>` 的类也必须实现 `IEnumerable<>`。同样，`IList<>` 和 `IDictionary<>` 接口继承 `ICollection<>` 和 `IEnumerable<>`
- 用于处理泛型集合的接口存储在 System.Collections.Generic 命名空间中。
- 此表仅列出了每个接口的最重要成员。有关这些接口及其成员列表的完整说明，请参阅在线文档。

