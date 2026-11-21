

## 声明递增和递减运算符

C# 允许你声明自己的递增 (++) 和递减 (--) 运算符版本。声明这些运算符时适用常规规则：它们必须是 public，必须是 static，并且必须是一元运算符（只能接受单个参数）。以下是 Hour 结构体的递增运算符：

```csharp
struct Hour
{
    ...
    public static Hour operator ++(Hour arg)
    {
        arg.value++;
        return arg;
    }
    ...
    private int value;
}
```

递增和递减运算符的独特之处在于它们可以用于前缀和后缀形式。C# 巧妙地为前缀和后缀版本使用相同的运算符。后缀表达式的结果是表达式发生前运算符的值。换句话说，编译器实际上将代码

```csharp
Hour now = new Hour(9);
Hour postfix = now++;
```

转换为：

```csharp
Hour now = new Hour(9);
Hour postfix = now;
now = Hour.operator ++(now); // pseudocode, not valid C#
```

前缀表达式的结果是运算符的返回值。C# 编译器实际上将代码

```csharp
Hour now = new Hour(9);
Hour prefix = ++now;
```

转换为：

```csharp
Hour now = new Hour(9);
Hour prefix = Hour.operator ++(now); // pseudocode, not valid C#
```

这种等价性意味着递增和递减运算符的返回类型必须与参数类型相同。

### 比较结构体和类中的运算符

请注意，`Hour` 结构体中递增运算符的实现之所以有效，仅仅是因为 `Hour` 是一个结构体。如果将 `Hour` 改为类，但保留其递增运算符的实现不变，你会发现后缀转换无法给出正确答案。如果你记得类是引用类型，并重新审视前面解释的编译器转换，就能明白为什么会出现这种情况：

```csharp
Hour now = new Hour(9);
Hour postfix = now;
now = Hour.operator++(now); // pseudocode, not valid C#
```

如果 `Hour` 是类，赋值语句 `postfix = now` 会使变量 `postfix` 引用与 `now` 相同的对象。更新 `now` 会自动更新 `postfix`。如果 `Hour` 是结构体，赋值语句会在 `postfix` 中创建 `now` 的副本，对 `now` 的任何更改都不会影响 `postfix`，这正是我们想要的。

当 `Hour` 是类时，递增运算符的正确实现如下：

```csharp
class Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }
    ...
    public static Hour operator ++(Hour arg)
    {
        return new Hour(arg.value + 1);
    }
    ...
    private int value;
}
```

请注意，`operator ++` 现在基于原始数据创建一个新对象。新对象中的数据被递增，但原始数据保持不变。虽然这样可行，但递增运算符的编译器转换会导致每次使用时都创建一个新对象。这在内存使用和垃圾回收开销方面可能代价高昂。因此，建议在定义类型时限制运算符重载。此建议适用于所有运算符，而不仅仅是递增运算符。

### 定义运算符对

某些运算符天然成对出现。例如，如果你可以使用 `!=` 运算符比较两个 `Hour` 值，那么你会期望也能使用 `==` 运算符比较两个 `Hour` 值。C# 编译器强制执行这一非常合理的期望：如果你定义了 `operator ==` 或 `operator !=` 之一，则必须同时定义两者。这一“非此即彼”规则也适用于 < 和 > 运算符以及 <= 和 >= 运算符。C# 编译器不会为你编写这些运算符的任何对应项。无论它们看起来多么明显，你都必须亲自显式地编写它们。以下是 Hour 结构体的 == 和 != 运算符：

```csharp
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }

    ...

    public static bool operator ==(Hour lhs, Hour rhs)
    {
        return lhs.value == rhs.value;
    }

    public static bool operator !=(Hour lhs, Hour rhs)
    {
        return lhs.value != rhs.value;
    }

    ...

    private int value;
}
```

这些运算符的返回类型实际上不必是布尔值。但是，如果你使用其他类型，必须有非常充分的理由，否则这些运算符可能会非常令人困惑！

> **注意** 如果在类中定义 operator == 和 operator !=，并且你正在创建结构体，则还应重写从 System.Object 或 System.ValueType 继承的 Equals 和 GetHashCode 方法。Equals 方法应表现出与 operator == 完全相同的行为。（你应该以另一个为基础来定义其中一个。）GetHashCode 方法由 Microsoft .NET Framework 中的其他类使用。（例如，当你将对象用作哈希表中的键时，会在对象上调用 GetHashCode 方法来帮助计算哈希值。有关详细信息，请参阅随 Visual Studio 2010 提供的 .NET Framework 参考文档。）此方法只需返回一个区别性的整数值。（但是，不要从所有对象的 GetHashCode 方法返回相同的整数，因为这会使哈希算法失效。）

## 实现运算符

在以下练习中，你将开发一个模拟复数的类。

复数有两个元素：实部和虚部。通常，复数表示为 (x + yi) 的形式，其中 x 是实部，yi 是虚部。x 和 y 的值是普通整数，i 表示 –1 的平方根（这就是 yi 是虚部的原因）。尽管复数感觉相当晦涩和理论化，但在电子学、应用数学、物理学以及工程的许多方面都有大量用途。

> 注意 .NET Framework 4.0 现在在 System.Numerics 命名空间中包含一个名为 Complex 的类型，用于实现复数，因此不再真正需要定义自己的实现。但是，了解如何为该类型实现一些常见运算符仍然很有指导意义。

你将实现复数，表示为一对整数，分别代表实部和虚部的系数 x 和 y。你还将实现使用复数进行简单算术运算所需的运算符。下表总结了如何对一对复数 (a + bi) 和 (c + di) 执行四种主要算术运算。

| 操作 | 计算 |
|---|---|
| (a + bi) + (c + di) | ((a + c) + (b + d)i) |
| (a + bi) – (c + di) | ((a – c) + (b – d)i) |
| (a + bi) * (c + di) | ((a * c – b * d) + (b * c + a * d)i) |
| (a + bi) / (c + di) | (((a * c + b * d) / (c * c + d * d)) + (b * c – a * d) / (c * c + d * d))i) |

### 创建 Complex 类，并实现算术运算符

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。
- 2. 打开 ComplexNumbers 项目，位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter21\ComplexNumbers 文件夹中。这是一个控制台应用程序，你将使用它来生成和测试代码。Program.cs 文件包含熟悉的 DoWork 方法。
- 3. 在“项目”菜单上，单击“添加类”。在“添加新项 – 复数”对话框中，在“名称”文本框中键入 Complex.cs，然后单击“添加”。Visual Studio 将创建 Complex 类，并在“代码和文本编辑器”窗口中打开 Complex.cs 文件。
- 4. 将自动整数属性 Real 和 Imaginary 添加到 Complex 类中，如下面所示。你将使用这两个属性来保存复数的实部和虚部。

```csharp
class Complex
{
    public int Real { get; set; }
    public int Imaginary { get; set; }
}
```

