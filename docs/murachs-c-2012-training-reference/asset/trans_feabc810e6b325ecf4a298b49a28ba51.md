

## 如何使用接口和泛型

本章首先向你展示如何使用接口。接口与抽象类相似，但具有多项优势，使其更易于创建且使用更灵活。随后，本章将展示如何使用泛型，以便你可以编写自己的集合，这些集合的工作方式与第 8 章中介绍的 .NET Framework 泛型集合相同。在此过程中，你将学习如何使用与泛型集合配合使用的泛型接口。

- 如何使用接口 ........................ 462
- 接口简介 ...................... 462
- .NET Framework 定义的部分接口 ... 464
- 如何创建接口 ......................... 466
- 如何实现接口 ...................... 468
- 实现 ICloneable 接口的 Product 类 ... 470
- 如何将接口用作参数 ............. 472
- 如何使用泛型 ........................ 474
- 如何编写定义泛型集合的类 ... 474
- .NET Framework 定义的部分泛型接口 ... 478
- 如何实现 IComparable<> 接口 ....... 480
- 如何实现约束 ....................... 482
- 如何实现 IEnumerator<> 接口 ....... 484
- 如何编写使用泛型的接口 ........ 486
- 展望 ...................................... 488

### 如何使用接口

在某些面向对象编程语言中，例如 C++ 和 Perl，一个类可以继承多个类。这被称为多重继承。然而，在 C# 中，一个类只能继承一个类。

尽管 C# 不支持多重继承，但它确实支持一种称为接口的特殊编码元素。接口提供了多重继承的许多优势，而没有与之相关的一些问题。在接下来的主题中，你将学习如何使用接口。

### 接口简介

在某些方面，接口与抽象类相似。这就是为什么图 15-1 将接口与抽象类进行比较。首先，抽象类和接口都可以包含一个或多个未实现的成员。对于抽象类，这些成员的实现必须由继承抽象类的任何子类提供。同样，接口成员的实现必须包含在实现接口的任何类中。区别在于，接口不能包含其任何成员的实现，但抽象类可以。

抽象类和接口之间的一个重要区别是，C# 类只能继承一个类（无论是抽象类还是非抽象类），但它可以实现多个接口。这就是 C# 接口可以用来提供多重继承某些功能的方式。

此图中的示例展示了如何声明和实现一个简单的接口。第一个示例显示了名为 IDisplayable 的自定义接口的声明。该接口包含一个名为 GetDisplayText 的方法，允许对象返回可用于显示该对象的字符串。任何实现 IDisplayable 接口的类都必须提供 GetDisplayText 方法的实现。

第二个示例显示了实现 IDisplayable 接口的 Product 类的简化版本。在这里，你可以看到 Product 类的类语句将 IDisplayable 列为类实现的接口。然后，该类提供了 GetDisplayText 方法的实现，该方法返回包含 Product 类所有三个属性的字符串。

第三个示例显示，实现 IDisplayable 接口的 Product 对象可以存储在 IDisplayable 类型的变量中。换句话说，从实现 IDisplayable 接口的 Product 类创建的对象既是 Product 对象也是 IDisplayable 对象。因此，你可以在任何需要 IDisplayable 对象的地方使用此对象。

在此图中，接口名称以大写字母 I 开头。虽然这不是强制要求，但这是 .NET Framework 中所有接口遵循的编码约定，有助于你区分接口和类。因此，在创建自己的接口时，我们建议你遵循此编码约定。

### IDisplayable 接口

```csharp
interface IDisplayable
{
    string GetDisplayText(string sep);
}
```

### 实现 IDisplayable 接口的 Product 类

```csharp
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

    public string GetDisplayText(string sep)
    {
        return this.Code + sep + this.Description
            + sep + this.Price.ToString("c");
    }
}
```

### 使用 IDisplayable 接口的代码

```csharp
IDisplayable product = new Product("CS12", "Murach's C# 2012", 54.5m);
Console.WriteLine(product.GetDisplayText("\n"));
```

### 接口与抽象类的比较

- 接口和抽象类都为类必须实现的属性和方法提供签名。
- 接口的所有成员都是抽象的。相比之下，抽象类可以实现其部分或全部成员。
- 一个类只能继承一个类（包括抽象类），但一个类可以实现多个接口。
- 接口不能声明静态成员，但抽象类可以。

### 描述

- 一个 *接口* 由一个或多个方法、属性、索引器或事件的签名集组成。接口不为其任何成员提供实现。相反，它指示任何 *实现* 该接口的类必须定义哪些成员。
- 按照约定，接口名称以字母 I 开头，以便与类区分开来。
- 要实现接口，类必须在类声明中命名该接口，并必须为接口的每个成员提供实现。

### .NET Framework 定义的部分接口

.NET Framework 定义了数百个接口。幸运的是，其中大部分旨在供其他 Framework 类使用。因此，你不需要全部学习它们。然而，为了让你了解这些接口的一些功能，图 15-2 列出了其中几个。

此图中的第一个表列出了四个通用 .NET 接口：ICloneable、IComparable、IConvertible 和 IDisposable。在这四个接口中，你最有可能实现的是 ICloneable。此接口允许你创建可以生成自身副本的对象。它由一个名为 Clone 的单一方法组成，该方法返回对象的副本。你将在图 15-5 中看到一个实现此接口的 Product 类示例。

虽然后一个表中的其他三个接口通常由 .NET 接口使用，但你通常不需要为自己编写的类实现其中任何一个。例如，IComparable 接口为对象与另一个对象进行比较提供了一种标准方式。然而，大多数业务类都没有真正的依据来确定类的一个实例是大于、等于还是小于另一个实例。

此图中的第二个表列出了 System.Collections 命名空间中集合类使用的几个接口。其中最重要的是 IEnumerable 和 IEnumerator，它们提供了一种遍历集合项的标准机制。如果在类中实现这些接口，则可以在 foreach 语句中使用该类。事实上，这是实现 IEnumerable 和 IEnumerator 接口的主要好处。

第二个表中列出的其他三个接口提供了实现集合功能的标准方式。ICollection 接口定义了一个基本集合，它维护项计数、可以同步，并可以将集合项复制到数组中。IList 接口添加了索引器以及用于添加、清除和删除项的方法。而 IDictionary 接口实现了字典，可用于维护键/值对。

在回顾此图中的接口时，请记住，这些是泛型引入之前 .NET Framework 使用的接口。因此，它们不被 System.Collections.Generic 命名空间中的泛型集合类使用。相反，泛型集合类使用你将在本章后面学习的泛型接口。

