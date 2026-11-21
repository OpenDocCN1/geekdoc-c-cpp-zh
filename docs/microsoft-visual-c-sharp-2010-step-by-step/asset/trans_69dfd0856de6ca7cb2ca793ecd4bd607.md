

## 运算符约束

在本书中，你已经看到 C# 允许你在定义自己的类型时重载方法。C# 还允许你为自己的类型重载许多现有的运算符符号，尽管语法略有不同。当你这样做时，你实现的运算符会自动归入一个定义明确的框架，遵循以下规则：

- 你不能更改运算符的优先级和结合性。优先级和结合性基于运算符符号（例如 +），而不是基于使用运算符符号的类型（例如 int）。因此，表达式 a + b * c 始终等同于 a + (b * c)，无论 a、b 和 c 的类型如何。

- 你不能更改运算符的多重性（操作数的数量）。例如，*（乘法符号）是一个二元运算符。如果你为自己的类型声明 * 运算符，它必须是一个二元运算符。

- 你不能发明新的运算符符号。例如，你不能创建一个新的运算符符号，例如 ** 用于将一个数字提升到另一个数字的幂。你必须为此创建一个方法。

- 你不能更改运算符应用于内置类型时的含义。例如，表达式 1 + 2 具有预定义的含义，你不允许覆盖此含义。如果你能这样做，事情就会太复杂了！

- 有些运算符符号你无法重载。例如，你不能重载点（.）运算符，它表示访问类成员。同样，如果你能这样做，会导致不必要的复杂性。

> **提示** 你可以使用索引器来模拟 [] 作为运算符。同样，你可以使用属性来模拟赋值（=）作为运算符，并可以使用委托来模拟函数调用作为运算符。

## 重载的运算符

要定义自己的运算符行为，必须重载所选运算符。你使用类似方法的语法，带有返回类型和参数，但方法的名称是关键字 operator 与你正在声明的运算符符号组合在一起。例如，以下代码显示了一个名为 Hour 的用户定义结构，它定义了一个二元 + 运算符来相加两个 Hour 实例：

```
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }
    public static Hour operator +(Hour lhs, Hour rhs)
    {
        return new Hour(lhs.value + rhs.value);
    }
    ...
    private int value;
}
```

请注意以下几点：

- 运算符是 public 的。所有运算符都必须是 public。
- 运算符是 static 的。所有运算符都必须是 static。运算符从来不是多态的，不能使用 virtual、abstract、override 或 sealed 修饰符。
- 二元运算符（如前面所示的 + 运算符）有两个显式参数，一元运算符有一个显式参数。（C++ 程序员应注意，运算符从来没有隐藏的 this 参数。）

> **提示** 在声明高度样式化的功能（例如运算符）时，为参数采用命名约定很有用。例如，开发人员通常为二元运算符使用 `lhs` 和 `rhs`（分别是 left-hand side 和 right-hand side 的缩写）。

当你对两个 Hour 类型的表达式使用 + 运算符时，C# 编译器会自动将你的代码转换为对 operator+ 方法的调用。C# 编译器将代码

```
Hour Example(Hour a, Hour b)
{
    return a + b;
}
```

转换为：

```
Hour Example(Hour a, Hour b)
{
    return Hour.operator +(a, b); // pseudocode
}
```

但是请注意，此语法是伪代码，不是有效的 C#。你只能在标准的中缀表示法中使用二元运算符（符号位于操作数之间）。

在声明运算符时，还有一条最终规则必须遵守（否则，你的代码将无法编译）：至少一个参数必须始终是包含类型。在前面针对 Hour 类的 operator+ 示例中，参数 a 或 b 中至少一个必须是 Hour 对象。在此示例中，两个参数都是 Hour 对象。但是，有时你可能希望定义 `operator+` 的其他实现，例如将整数（小时数）添加到 `Hour` 对象——第一个参数可以是 `Hour`，第二个参数可以是整数。这条规则使编译器在尝试解析运算符调用时更容易知道在哪里查找，并且还确保你不能更改内置运算符的含义。

## 创建对称运算符

在前一节中，你学习了如何声明二元 `+` 运算符来相加两个 `Hour` 类型的实例。`Hour` 结构还有一个构造函数，可从 `int` 创建 `Hour`。这意味着你可以将 `Hour` 和 `int` 相加——你只需先使用 `Hour` 构造函数将 `int` 转换为 `Hour`。例如：

```
Hour a = ...;
int b = ...;
Hour sum = a + new Hour(b);
```

这当然是有效的代码，但不如直接将 `Hour` 和 `int` 相加那样清晰简洁，例如：

```
Hour a = ...;
int b = ...;
Hour sum = a + b;
```

要使表达式 `(a + b)` 有效，你必须指定将 `Hour`（`a`，在左侧）和 `int`（`b`，在右侧）相加的含义。换句话说，你必须声明一个二元 `+` 运算符，其第一个参数是 `Hour`，第二个参数是 `int`。以下代码显示了推荐的方法：

```
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }
    ...
    public static Hour operator +(Hour lhs, Hour rhs)
    {
        return new Hour(lhs.value + rhs.value);
    }

    public static Hour operator +(Hour lhs, int rhs)
    {
        return lhs + new Hour(rhs);
    }
    ...
    private int value;
}
```

请注意，运算符的第二个版本所做的只是从其 int 参数构造一个 Hour，然后调用第一个版本。这样一来，运算符背后的真实逻辑就保存在一个地方。要点是，额外的 operator + 只是让现有功能更易于使用。另外，请注意，你不应该为该运算符提供许多不同的版本，每个版本都有不同的第二个参数类型——相反，只处理常见且有意义的情况，如果需要不寻常的情况，让类的用户自行采取额外步骤。

此 operator+ 声明了如何将 Hour 作为左操作数和 int 作为右操作数相加。它不声明如何将 int 作为左操作数和 Hour 作为右操作数相加：

```
int a = ...;
Hour b = ...;
Hour sum = a + b; // compile-time error
```

这违反直觉。如果你可以写出表达式 a + b，你也期望能写出 b + a。因此，你应该提供 operator+ 的另一个重载：

```
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }
    ...
    public static Hour operator +(Hour lhs, int rhs)
    {
        return lhs + new Hour(rhs);
    }

    public static Hour operator +(int lhs, Hour rhs)
    {
        return new Hour(lhs) + rhs;
    }
    ...
    private int value;
}
```

> **注意** C++ 程序员应注意，你必须自己提供重载。编译器不会为你编写重载，也不会悄悄交换两个操作数的顺序来查找匹配的运算符。

## 运算符与语言互操作性

并非所有使用公共语言运行时 (CLR) 执行的语言都支持或理解运算符重载。如果你正在创建希望从其他语言使用的类，如果你重载了运算符，则应提供支持相同功能的替代机制。例如，假设你为 Hour 结构实现了 operator+：

```
public static Hour operator +(Hour lhs, int rhs)
{
    ...
}
```

如果你需要从 Visual Basic 应用程序使用你的类，还应提供一个实现相同功能的 Add 方法：

```
public static Hour Add(Hour lhs, int rhs)
{
    ...
}
```

## 理解复合赋值求值

复合赋值运算符（例如 +=）始终根据其关联运算符（例如 +）进行求值。换句话说，语句

```
a += b;
```

会自动求值为：

```
a = a + b;
```

一般来说，表达式 a @= b（其中 @ 表示任何有效运算符）始终求值为 a = a @ b。如果你重载了适当的简单运算符，那么在使用其关联复合赋值运算符时，会自动调用重载版本。例如：

```
Hour a = ...;
int b = ...;
a += b; // same as a = a + b
a = a + b; // same as a = a + b
```

第一个复合赋值表达式（a += a）是有效的，因为 a 是 Hour 类型，而 Hour 类型声明了一个二元 operator+，其两个参数都是 Hour。同样，第二个复合赋值表达式（a += b）也是有效的，因为 a 是 Hour 类型且 b 是 int 类型。Hour 类型还声明了一个二元 operator+，其第一个参数是 Hour，第二个参数是 int。但是请注意，你不能写出表达式 b += a，因为这等同于 b = b + a。虽然加法是有效的，但赋值无效，因为无法将 Hour 赋值给内置的 int 类型。

