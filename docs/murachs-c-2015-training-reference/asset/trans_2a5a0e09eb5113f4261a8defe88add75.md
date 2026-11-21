

## 如何使用接口

在某些面向对象编程语言中，例如 C++ 和 Perl，一个类可以继承多个类。这被称为 *多重继承*。然而，在 C# 中，一个类只能继承一个类。

尽管 C# 不支持多重继承，但它确实支持一种称为 *接口* 的特殊编码元素。接口提供了多重继承的许多优势，而没有与之相关的一些问题。在接下来的主题中，你将学习如何使用接口。

### 接口简介

在某些方面，接口与抽象类相似。这就是为什么图 15-1 将接口与抽象类进行比较。首先，抽象类和接口都可以包含一个或多个未实现的成员。对于抽象类，这些成员的实现必须由继承抽象类的任何子类提供。同样，接口的成员实现必须包含在任何 *实现* 该接口的类中。区别在于，接口不能包含其任何成员的实现，但抽象类可以。

抽象类和接口之间的一个重要区别是，C# 类只能继承一个类（无论是抽象类还是非抽象类），但它可以实现多个接口。这就是 C# 接口可以用来提供多重继承某些功能的方式。

此图中的示例展示了如何声明和实现一个简单的接口。第一个示例显示了名为 IDisplayable 的自定义接口的声明。该接口包含一个名为 GetDisplayText 的单一方法，允许对象返回可用于显示该对象的字符串。任何实现 IDisplayable 接口的类都必须提供 GetDisplayText 方法的实现。

第二个示例显示了实现 IDisplayable 接口的 Product 类的简化版本。在这里，你可以看到 Product 类的类语句将 IDisplayable 列为类实现的接口。然后，该类提供了 GetDisplayText 方法的实现，该方法返回包含 Product 类所有三个属性的字符串。

第三个示例显示，实现 IDisplayable 接口的 Product 对象可以存储在 IDisplayable 类型的变量中。换句话说，从实现 IDisplayable 接口的 Product 类创建的对象既是 Product 对象也是 IDisplayable 对象。因此，你可以在任何需要 IDisplayable 对象的地方使用此对象。

在此图中，接口名称以大写字母 I 开头。虽然这不是强制要求，但这是 .NET Framework 中所有接口遵循的编码约定，并有助于你区分接口和类。因此，当你创建自己的接口时，我们建议你遵循此编码约定。

### IDisplayable 接口

```
interface IDisplayable
{
    string GetDisplayText(string sep);
}
```

### 实现 IDisplayable 接口的 Product 类

```
public class Product : IDisplayable
{
    public string Code { get; set; }
    public string Description { get; set; }
    public decimal Price { get; set; }

    public Product(string Code, string Description, decimal Price)
    {
        this.Code = Code;
        this.Description = Description;
        this.Price = Price;
    }

    public string GetDisplayText(string sep) =>
        this.Code + sep + this.Description + sep + this.Price.ToString("c");
}
```

### 使用 IDisplayable 接口的代码

```
IDisplayable product = new Product("CS15", "Murach's C# 2015", 56.50m);
Console.WriteLine(product.GetDisplayText("\\n"));
```

### 接口与抽象类的比较

- 接口和抽象类都为类必须实现的属性和方法提供签名。
- 接口的所有成员都是抽象的。相比之下，抽象类可以实现其部分或全部成员。
- 一个类只能继承一个类（包括抽象类），但一个类可以实现多个接口。
- 接口不能声明静态成员，但抽象类可以。

### 描述

- *接口* 由一个或多个方法、属性、索引器或事件的签名集组成。接口不为其任何成员提供实现。相反，它指示任何 *实现* 该接口的类必须定义哪些成员。
- 按照约定，接口名称以字母 I 开头，以便与类区分。
- 要实现接口，类必须在类声明中命名该接口，并必须为接口的每个成员提供实现。

### .NET Framework 定义的一些接口

.NET Framework 定义了数百个接口。幸运的是，其中大部分旨在供其他 Framework 类使用。因此，你不需要全部学习它们。不过，为了让你了解这些接口的一些功能，图 15-2 列出了其中几个。

此图中的第一个表列出了四个通用 .NET 接口：ICloneable、IComparable、IConvertible 和 IDisposable。在这四个接口中，你最有可能实现的是 ICloneable。此接口允许你创建可以生成自身副本的对象。它由一个单一方法（Clone）组成，该方法返回对象的副本。你将在图 15-5 中看到实现此接口的 Product 类示例。

虽然第一个表中的其他三个接口通常由 .NET 接口使用，但你通常不需要为自己编写的类实现其中任何一个。例如，IComparable 接口为对象与另一个对象进行比较提供了一种标准方式。然而，大多数业务类没有任何真正的依据来确定类的一个实例是大于、等于还是小于另一个实例。

此图中的第二个表列出了 System.Collections 命名空间中集合类使用的几个接口。其中最重要的是 IEnumerable 和 IEnumerator，它们提供了遍历集合项的标准机制。如果在类中实现这些接口，则可以在 foreach 语句中使用该类。事实上，这是实现 IEnumerable 和 IEnumerator 接口的主要好处。

第二个表中列出的其他三个接口提供了实现集合功能的标准方式。ICollection 接口定义了一个基本集合，它维护项计数，可以同步，并可以将集合项复制到数组中。IList 接口添加了索引器以及添加、清除和删除项的方法。而 IDictionary 接口实现了字典，可用于维护键/值对。

在回顾此图中的接口时，请记住，这些是泛型引入之前 .NET Framework 使用的接口。因此，它们不被 System.Collections.Generic 命名空间中的泛型集合类使用。相反，泛型集合类使用你将在本章后面学习的泛型接口。

### 常用 .NET 接口

| 接口 | 成员 | 描述 |
|---|---|---|
| ICloneable | object Clone() | 创建对象的副本。 |
| IComparable | int CompareTo(object) | 比较对象。 |
| IConvertible | TypeCode GetTypeCode() decimal ToDecimal() int ToInt32() ... | 将对象转换为公共语言运行时类型之一，例如 Int32、Decimal 或 Boolean。 |
| IDisposable | void Dispose() | 释放非托管资源。 |

### 集合常用 .NET 接口

| 接口 | 成员 | 描述 |
|---|---|---|
| IEnumerable | IEnumerator GetEnumerator() | 获取集合的枚举数。 |
| IEnumerator | object Current bool MoveNext() void Reset() | 定义一个枚举数，该枚举数提供对集合的只读、前向访问。 |
| ICollection | int Count bool IsSynchronized object SyncRoot void CopyTo(array, int) | 为可枚举集合提供基本属性。此接口继承 IEnumerable。 |
| IList | [int] int Add(object) void Clear() void Remove(object) void RemoveAt(int) | 管理对象的基本列表。此接口继承 ICollection 和 IEnumerable。 |
| IDictionary | [int] ICollection Keys ICollection Values int Add(object) void Remove(object) void Clear() | 管理键/值对的集合。此接口继承 ICollection 和 IEnumerable。 |

### 描述

- .NET Framework 定义了许多你可以在类中实现的接口。但是，其中许多接口已由本章后面介绍的泛型接口更新。
- ICollection 接口继承 IEnumerable 接口，这意味着任何实现 ICollection 的类也必须实现 IEnumerable。同样，IList 和 IDictionary 接口继承 ICollection 和 IEnumerable。
- 此表仅列出了每个接口的最重要成员。有关这些接口及其成员列表的完整说明，请参阅在线文档。
- 用于处理集合的接口存储在 System.Collections 命名空间中。

