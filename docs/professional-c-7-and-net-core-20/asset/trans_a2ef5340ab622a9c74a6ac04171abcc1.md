

> NOTE 这里在术语方面存在一个不幸的问题。当你谈论类时，有两个不同的术语：class 表示更广泛的定义，object 表示类的实例。不幸的是，对于委托只有一个术语；delegate 既可以指类，也可以指对象。当你创建委托的实例时，所创建的内容也被称为委托。你需要意识到上下文，以便在讨论委托时知道使用的是哪种含义。

## Using Delegates

下面的代码片段演示了委托的使用。这是一种相当冗长的方式，用于在 int 上调用 ToString 方法（代码文件 GetAStringDemo/Program.cs）：

```
private delegate string GetAString();

public static void Main()
{
    int x = 40;
    GetAString firstStringMethod = new GetAString(x.ToString);
    Console.WriteLine($"x is {firstStringMethod()}");
    // firstStringMethod initialized to x.ToString(),
    // the above statement is equivalent to saying
    // Console.WriteLine($"x is {x.ToString()}");
}
```

这段代码实例化了类型为 GetAString 的委托，并对其进行初始化，使其引用整数变量 x 的 ToString 方法。在 C# 中，委托在语法上始终采用一个参数的构造函数，该参数是委托所引用的方法。此方法必须与最初定义委托时使用的签名匹配。在这种情况下，如果你尝试用一个不带任何参数且返回字符串的方法来初始化变量 firstStringMethod，则会出现编译错误。请注意，因为 int.ToString 是实例方法（与静态方法相对），你需要同时指定实例 (x) 和方法名才能正确初始化委托。

接下来的几行使用委托来显示字符串。在任何代码中，提供委托实例的名称，后跟包含任何参数的括号，其效果与调用委托所包装的方法相同。因此，在前面的代码片段中，Console.WriteLine 语句与被注释掉的行完全等效。

实际上，向委托实例提供括号与调用委托类的 Invoke 方法相同。因为 firstStringMethod 是委托类型的变量，C# 编译器会将 firstStringMethod 替换为 firstStringMethod.Invoke：

```
firstStringMethod();
firstStringMethod.Invoke();
```

为了减少输入，在每个需要委托实例的地方，你只需传递地址的名称即可。这被称为委托推断。只要编译器能够将委托实例解析为特定类型，此 C# 功能即可工作。该示例使用委托 GetAString 的新实例初始化了类型为 GetAString 的变量 firstStringMethod：

```
GetAString firstStringMethod = new GetAString(x.ToString);
```

你也可以只将带有变量 x 的方法名传递给变量 firstStringMethod 来写出相同的代码：

```
GetAString firstStringMethod = x.ToString;
```

C# 编译器生成的代码是相同的。编译器检测到 firstStringMethod 需要委托类型，因此它创建委托类型 GetAString 的实例，并将对象 x 的方法地址传递给构造函数。

> NOTE 请注意，你不能在方法名后加上括号（如 x.ToString()）并将其传递给委托变量。这将是对方法的调用。对 ToString 方法的调用返回一个字符串对象，无法赋值给委托变量。你只能将方法的地址赋值给委托变量。

委托推断可以在任何需要委托实例的地方使用。委托推断也可以与事件一起使用，因为事件基于委托（如本章后面所述）。

委托的一个特点是它们是类型安全的，因为它们确保被调用方法的签名正确。然而，有趣的是，它们不关心方法是针对哪种类型的对象调用的，甚至不关心该方法是静态方法还是实例方法。

> NOTE 给定委托的实例可以引用任何类型的任何对象上的任何实例方法或静态方法，前提是该方法的签名与委托的签名匹配。

为了演示这一点，下面的示例扩展了前面的代码片段，以便使用 firstStringMethod 委托在另一个对象上调用另外几个方法——一个实例方法和一个静态方法。为此，你使用 Currency 结构。Currency 结构有自己的 ToString 重载和一个与 GetCurrencyUnit 具有相同签名的静态方法。这样，同一个委托变量就可以用来调用这些方法（代码文件 GetAStringDemo/Currency.cs）：

```
struct Currency
{
    public ushort Dollars;
    public ushort Cents;
    public Currency(ushort dollars, ushort cents)
    {
        Dollars = dollars;
        Cents = cents;
    }
    public override string ToString() => $"{Dollars}.{Cents,2:00}";
    public static string GetCurrencyUnit() => "Dollar";
    public static explicit operator Currency(float value)
    {
        checked
        {
            uint dollars = (uint)value;
            ushort cents = (ushort)((value-dollars) * 100);
            return new Currency(dollars, cents);
        }
    }
    public static implicit operator float(Currency value) =>
        value.Dollars + (value.Cents / 100.0f);
    public static implicit operator Currency(uint value) =>
        new Currency(value, 0);

    public static implicit operator uint(Currency value) =>
        value.Dollars;
}
```

现在你可以按如下方式使用 GetAString 实例（代码文件 GetAStringDemo/Program.cs）：

```
private delegate string GetAString();
private static void Main()
{
    int x = 40;
    GetAString firstStringMethod = x.ToString;
    Console.WriteLine($"{firstStringMethod()}");
    var balance = new Currency(34, 50);
    // firstStringMethod references an instance method
    firstStringMethod = balance.ToString;
    Console.WriteLine($"{firstStringMethod()}");
    // firstStringMethod references a static method
    firstStringMethod = new GetAString(Currency.GetCurrencyUnit);
    Console.WriteLine($"{firstStringMethod()}");
}
```

这段代码展示了如何通过委托调用方法，随后将委托重新赋值以引用类不同实例上的不同方法，甚至是静态方法或针对不同类型类实例的方法，前提是每个方法的签名与委托定义匹配。

运行应用程序时，你会得到委托引用的不同方法的输出：

> String is 40
> String is 34.50
> String is Dollar

然而，你仍然没有看到将委托传递给另一个方法的过程，而且目前还没有实现任何特别有用的功能。与使用委托相比，有更直接的方式来调用 int 和 Currency 对象的 TestString 方法。不幸的是，委托的性质需要一个相当复杂的示例，你才能真正欣赏其有用性。下一节介绍了两个委托示例。第一个示例简单地使用委托来调用几个不同的操作。它说明了如何将方法作为参数传递给其他方法。第二个示例展示了在没有委托的情况下很难以更简单的方式完成的事情。第二个更复杂的示例介绍了一个 BubbleSorter 类，该类实现了一个方法，用于将对象数组按升序排序。如果不使用委托，编写这个类会比较困难。

## Simple Delegate Example

这个示例定义了一个 MathOperations 类，该类使用几个静态方法对 double 执行两个操作。然后你使用委托来调用这些方法。MathOperations 类如下所示（代码文件 SimpleDelegates/MathOperations）：

```
class MathOperations
{
    public static double MultiplyByTwo(double value) => value * 2;
    public static double Square(double value) => value * value;
}
```

你按如下方式调用这些方法（代码文件 SimpleDelegates/Program.cs）：

```
using System;
```

