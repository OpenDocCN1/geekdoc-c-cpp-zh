
要使用 partial 关键字，只需在 class、struct 或 interface 之前放置 partial。在以下示例中，类 TheBigClass 位于两个单独的源文件 BigClassPart1.cs 和 BigClassPart2.cs 中：

```
//BigClassPart1.cs
partial class TheBigClass
{
    public void MethodOne()
    {
    }
}
```

```
//BigClassPart2.cs
partial class TheBigClass
{
    public void MethodTwo()
    {
    }
}
```

当包含这两个源文件的项目被编译时，将创建一个名为 TheBigClass 的单一类型，包含两个方法 MethodOne() 和 MethodTwo()。

如果在描述类时使用了以下任何关键字，则必须对同一类型的所有 partial 应用相同的关键字：

- public
- private
- protected
- internal
- abstract
- sealed
- new
- 泛型约束

只要在嵌套类型中 partial 关键字位于 class 关键字之前，就允许嵌套 partial。当 partial 类型被编译为类型时，特性、XML 注释、接口、泛型类型参数特性和成员将被合并。给定以下两个源文件：

```
//BigClassPart1.cs
[CustomAttribute]
partial class TheBigClass: TheBigBaseClass, IBigClass
{
    public void MethodOne()
    {
    }
}
```

```
//BigClassPart2.cs
[AnotherAttribute]
partial class TheBigClass: IOtherBigClass
{
    public void MethodTwo()
    {
    }
}
```

编译后，等效的源文件如下：

```
[CustomAttribute]
[AnotherAttribute]
partial class TheBigClass: TheBigBaseClass, IBigClass, IOtherBigClass
{
    public void MethodOne()
    {
    }

    public void MethodTwo()
    {
    }
}
```

## 静态类

本章前面讨论了静态构造函数及其如何允许初始化静态成员变量。如果一个类仅包含静态方法和属性，则该类本身可以变为静态。从功能上讲，静态类与带有私有静态构造函数的类相同：类的实例永远无法创建。通过使用 static 关键字，编译器可以验证实例成员永远不会意外添加到类中。如果发生这种情况，将出现编译错误。这有助于保证永远不会创建实例。静态类的语法如下：

```
static class StaticUtilities
{
    public static void HelperMethod()
    {
    }
}
```

调用 HelperMethod() 不需要 StaticUtilities 类型的对象。使用类型名进行调用：

```
StaticUtilities.HelperMethod();
```

## Object 类

如前所述，所有 .NET 类最终都派生自 System.Object。事实上，如果在定义类时未指定基类，编译器会自动假设它派生自 Object。由于本章未使用继承，此处看到的每个类实际上都派生自 System.Object。（如前所述，对于结构体，这种派生是间接的——结构体始终派生自 System.ValueType，而 System.ValueType 又派生自 System.Object。）

这在实际中的意义在于，除了你定义的方法、属性等之外，你还可以访问为 Object 类定义的许多公共和受保护的成员方法。这些方法在你定义的所有其他类中都可用。

## System.Object 方法

目前，以下列表总结了每个方法的用途；下一节将详细介绍 ToString() 方法：

- ToString() — 一个相当基本、快速简便的字符串表示形式。当你只想快速了解对象的内容（可能是为了调试目的）时使用它。它关于如何格式化数据的选择非常少。例如，日期原则上可以以大量不同的格式表示，但 DateTime.ToString() 在这方面不提供任何选择。如果你需要更复杂的字符串表示形式——例如，考虑格式偏好或区域性（区域设置）的表示形式——则应实现 IFormattable 接口（参见第 9 章）。

- GetHashCode() — 如果对象被放置在称为映射（也称为哈希表或字典）的数据结构中，则操作这些结构的类会使用它来确定对象在结构中的位置。如果你打算将类用作字典的键，则需要重写 GetHashCode()。关于如何实现重载存在一些相当严格的要求，你将在检查第 10 章“集合”中的字典时了解这些要求。

- Equals()（两个版本）和 ReferenceEquals() — 正如你从存在三种不同的用于比较对象相等性的方法中所注意到的，.NET Framework 有一套相当复杂的方案来测量相等性。这三种方法（连同比较运算符 ==）的预期用法之间存在细微差别。此外，如果你选择重写虚拟的单参数 Equals() 版本，则存在关于如何重写的限制，因为 System.Collections 命名空间中的某些基类会调用该方法并期望其以特定方式行为。你将在检查运算符时在第 7 章中探讨这些方法的使用。

- Finalize() — 此方法在第 13 章“异步编程”中介绍，旨在作为 C# 最接近 C++ 风格析构函数的方法。当引用对象被垃圾回收时调用它，以清理资源。Finalize() 的对象实现实际上不执行任何操作，并且会被垃圾回收器忽略。如果对象消耗需要在对象删除时移除的资源，则需要重写 Finalize()。垃圾回收器无法直接执行此操作，因为它只了解托管资源，因此依赖于你提供的任何终结器。

- GetType() — 此方法返回派生自 System.Type 的类的实例，因此可以提供关于你的对象所属类的广泛信息，包括基类型、方法、属性等。System.Type 还提供进入 .NET 反射技术的入口点。第 15 章将探讨此主题。

- MemberwiseClone() — System.Object 中唯一在本书任何地方都未详细探讨的成员。这是因为它在概念上相当简单。它只是复制对象并返回对副本的引用（对于值类型，则是装箱引用）。请注意，所制作的副本是浅表副本，意味着它复制类中的所有值类型。如果类包含任何嵌入的引用，则仅复制引用，而不复制引用的对象。此方法是受保护的，不能用于复制外部对象。它也不是虚拟的，因此你无法重写其实现。

## ToString() 方法

你已经在第 2 章中遇到过 ToString()。它提供了获取对象快速字符串表示形式的最便捷方式。

例如：

```
int i = 50;
string str = i.ToString(); // returns "50"
```

这里有另一个示例：

```
enum Colors { Red, Orange, Yellow };
// later on in code...
Colors favoriteColor = Colors.Orange;
string str = favoriteColor.ToString(); // returns "Orange"
```

Object.ToString() 实际上被声明为虚拟方法，所有这些示例都利用了这样一个事实：C# 预定义数据类型中的其实现已被重写，以便为这些类型返回正确的字符串表示形式。你可能不认为 Colors 枚举算作预定义数据类型。它实际上被实现为派生自 System.Enum 的结构体，而 System.Enum 对 ToString() 有一个相当巧妙的重写，用于处理你定义的所有枚举。

如果你在定义的类中不重写 ToString()，则你的类将简单地继承 System.Object 的实现，该实现显示类名。如果你希望 ToString() 返回包含你的类对象值信息的字符串，则需要重写它。为了说明这一点，以下示例 Money 定义了一个非常简单的类，也称为 Money，用于表示美元
