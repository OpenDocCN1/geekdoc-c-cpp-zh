

foreach (int number in AlternatingPattern())
Console.WriteLine(number);

## 异步可枚举

异步可枚举让我们可以将迭代器方法与在第 44 级中学习过的任务结合起来。假设你有一个返回网站内容的方法，例如：

```
public async Task<string> GetSiteContents(string url) { ... }
```

通过创建返回类型为 IAsyncEnumerable<T>（位于 System.Collections.Generic 命名空间）的迭代器方法，你可以 yield return 一个 awaited 任务：

```
public async IAsyncEnumerable<string> GetManySiteContents(string[] manyUrls)
{
    foreach (string url in manyUrls)
        yield return await GetSiteContents(url);
}
```

当你将 IAsyncEnumerable<T> 与 foreach 循环一起使用时，奇迹就发生了：

```
string[] urls = new string[] { "http://google.com", "http://amazon.com",
    "http://microsoft.com" };
await foreach (string url in GetManySiteContents(urls))
    Console.WriteLine(url);
```

这段代码结合了任务、迭代器和 foreach 循环的复杂性，但它允许你在结果开始返回时进行处理，而无需等待整个集合。

## 常量

常量（简称 const）是一种类似变量的构造，允许你为特定值命名。也许最典型的示例是 Math 类中定义的常量 PI，其定义大致如下：

```
public static class Math
{
    public const double PI = 3.1415926535897931;
}
```

常量使用 const 关键字定义，包含一个类型、一个名称和一个值。常量的值必须可由编译器计算，这意味着大多数常量将使用文字值，如上述 PI 所示。但你也可以这样定义常量：

```
public const double TwoPi = Math.PI * 2;
```

由于 Math.PI 是常量，编译器可以在编译时计算 TwoPi 时使用它。

常量通常使用 UpperCamelCase 命名，但少数人喜欢 CAPS_WITH_UNDERSCORES。PI 是第二种命名方式的示例。基类库的大部分内容使用第一种约定，因此 PI 是一个不一致之处。

尽管外观如此，常量并不是变量。除了编译器赋予的值外，你不能为其赋值。它们本质上是静态的，因此你不应也无法自行将其标记为 static。

### 常量与 static readonly 变量相比如何？

编译器在编译代码时会将常量的使用替换为常量的值。这意味着 `double x = PI;` 会被编译器转换为 `double x = 3.1415926535897931;`。变量与原始常量的关联将丢失。通常这不是什么大问题。不过，在少数场景中，这最终会导致问题。一般规则是仅将常量用于永远不会更改的事物。`Math.PI` 是一个很好的示例，因为圆周率的数值永远不会改变。在其他场景中，`static readonly` 变量通常更可取。由于常量在程序运行时不需要查找，常量可能稍快一些，这在罕见情况下也可能是决定性因素。

总的来说，`readonly` 的灵活性超过了常量的任何其他优势。例如，你可以静态定义 `readonly` 变量，或每个实例定义一个。你还可以分配必须在运行时计算的值，例如分配一个新实例，而常量无法做到这一点。

## 特性

编译后的 C# 代码保留了关于代码本身的大量丰富信息。你可以通过使用 `attributes` 来增加这种丰富性，它们将元数据附加到代码的不同部分。检查或分析代码的工具（包括编译器和运行时）可以访问此元数据并相应调整其行为。例如：

- 通过应用特性将方法标记为过时。执行此操作后，编译器会看到它，并在有人使用过时代码时发出警告或错误。
- 你可以将方法标记为测试方法，测试框架可以运行这些方法以确保你的代码仍然按预期工作。
- 你可以将特性应用于类的属性，以便文件写入库能够自动遍历内存中的对象并将其保存，而无需为每个对象手动编写自定义文件代码。

让我们用第一个示例来展示如何应用特性。`Obsolete` 特性表示方法已过时且不应再使用。在小型程序中，你只需删除该方法并修复任何使用它的代码。在大型程序中，清理一切可能需要一段时间，因此将其标记为过时可以是消除它的漫长旅程中的一个步骤。

要将 `Obsolete` 特性应用于过时的方法，请将特性放在方括号内的方法上方：

```
[Obsolete]
public void OldDeadMethod() { }
```

特性就像在代码的不同部分贴上小便签。它们会经历编译过程，因此处理你代码的工具可以看到这些特性并使用它们。编译器会注意到 `Obsolete` 特性，并在任何调用 `OldDeadMethod` 的位置生成编译器警告。

许多特性都有可设置的参数。`Obsolete` 特性有两个参数：一个 `string` 用于显示错误消息，以及一个 `bool` 用于指示是将其视为错误（`true`）还是警告（`false`）。

```
[Obsolete("Use NewDeadMethod instead.", true)]
public void OldDeadMethod() { }
```

这样配置后，你将看到一条消息为“使用 NewDeadMethod 代替。”的错误。

你可以使用以下两种方式之一使用多个特性：

```
[Attribute1]
[Attribute2]
public void OldDeadMethod() { }
```

或：

```
[Attribute1, Attribute2]
public void OldDeadMethod() { }
```

### 所有内容上的特性

上面的特性应用于方法，但你可以将它们用于几乎任何代码元素。它们经常应用于类或其他类型定义。

```
[Obsolete]
public class SomeClass { }
```

在大多数情况下，特性放置在它们所针对的代码元素之前，但在某些情况下，没有明显的“之前”位置，或者该位置存在歧义。你可以在特性前放置特殊关键字，以在这些情况下明确说明。例如，这明确指出 `Obsolete` 特性是针对方法的（默认情况）：

```
[method: Obsolete]
public void OldDeadMethod() { }
```

这个示例将（虚构的）特性应用于方法的返回值：

```
[return: Tasty]
private int MakeTastyNumbers() { /* What even is a tasty number? */ }
```

每个特性决定它可以附加到哪种类型的代码元素。并非每个特性都可以附加到每种类型的代码元素。例如，`Obsolete` 特性不能应用于参数或返回值，但可以用于几乎所有其他内容。

### 特性即类

特性只是派生自 `Attribute` 类的类。它们的名称通常也以单词 `Attribute` 结尾。例如，我们上面使用的 `Obsolete` 特性官方名称为 `ObsoleteAttribute`。你可以使用特性的全名（`[ObsoleteAttribute]`），或者如果它以该词结尾，可以省略 `Attribute` 部分（即 `[Obsolete]`）。

你提供的参数会直接转换为特性类中定义的构造函数。以下示例使用两参数构造函数：

```
[Obsolete("Use NewDeadMethod instead.", true)]
```

如果特性具有公共属性，你也可以按名称设置这些属性：

```
[Sample(Number = 2)]
```

特性通常由希望处理你编译后代码的人创建，包括编译器制作人员、.NET 运行时人员和其他开发工具人员。他们决定需要哪些元数据，设计将提供这些元数据的特性类，然后向你提供说明如何使用它们的文档。

但创建特性也不难：基于 System.Attribute 创建一个新类：

```
[AttributeUsage(AttributeTargets.Constructor, AllowMultiple = true)]
public class SampleAttribute : Attribute
{
    public int Number { get; set; }
}
```

请注意，在定义特性时也使用了特性！现在你可以将此 Sample 特性应用于构造函数：

```
[Sample(Number = 2)]
[Sample(Number = 3)]
public Point(double a, double b) { ... }
```

## 反射

编译后的 C# 代码保留了关于代码的大量丰富信息。这些丰富信息允许程序在运行时分析其自身结构。这种能力称为反射。

这有很多用途。例如，你可以使用反射搜索一组 DLL 以查找实现 IPlugin 接口的内容，然后创建每个内容的实例以添加到你的程序中。或者，你可以使用反射查找对象的所有公共属性并全部显示它们，而无需事先知道对象的类型。

反射是一个广泛的主题，我们无法在此深入探讨，但可以探索一些可能引起你兴趣的实际示例。

反射涉及的大多数类型都位于 System.Reflection 命名空间中。如果你要大量使用反射，可能需要添加 using 指令（第 33 级）来简化你的工作。

Type 类是反射的核心。它表示系统中的已编译类型。Type 类的实例表示你程序中特定类型的元数据。获取 Type 实例有几种方法。一种是使用 typeof 运算符：

```
Type type = typeof(int);
Type typeOfClass = typeof(MyClass);
```

或者，如果你有一个对象并想要表示其类型的 Type 实例，可以使用 GetType() 方法：

```
MyClass myObject = new MyClass();
Type type = myObject.GetType();
```

Type 类具有用于查询类型以查看其具有哪些成员的方法。例如：

```
ConstructorInfo[] constructors = type.GetConstructors();
MethodInfo[] methods = type.GetMethods();
```

这些方法返回表示类型中每个构造函数或方法的对象。如果你想要特定的构造函数或方法，可以使用 GetConstructor 和 GetMethod 方法，传入参数类型（以及 GetMethod 的方法名）：

```
ConstructorInfo? constructor = type.GetConstructor(new Type[] { typeof(int) });
```

