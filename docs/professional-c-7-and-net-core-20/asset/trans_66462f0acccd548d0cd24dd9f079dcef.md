

## 多播委托

到目前为止，你使用过的每个委托都只封装一个方法调用。调用委托相当于调用该方法。如果你想调用多个方法，则需要通过委托多次进行显式调用。但是，委托可以封装多个方法。这样的委托称为 _多播委托_。当调用多播委托时，它会按顺序依次调用每个方法。要使其正常工作，委托签名应返回 void；否则，你只能获得委托调用的最后一个方法的结果。

使用 void 返回类型，可以使用 `Action<double>` 委托（代码文件 MulticastDelegates/Program.cs）：

```csharp
class Program
{
    static void Main()
    {
        Action<double> operations = MathOperations.MultiplyByTwo;
        operations += MathOperations.Square;
    }
}
```

在前面的示例中，你想要存储对两个方法的引用，因此实例化了一个委托数组。在这里，你只需将两个操作添加到同一个多播委托中。多播委托识别运算符 `+` 和 `+=`。或者，你可以展开前面代码的最后两行，如下片段所示：

```csharp
Action<double> operation1 = MathOperations.MultiplyByTwo;
Action<double> operation2 = MathOperations.Square;
Action<double> operations = operation1 + operation2;
```

多播委托还识别运算符 `-` 和 `-=`，用于从委托中移除方法调用。

> NOTE 从底层实现来看，多播委托是一个派生自 System.MulticastDelegate 的类，而 System.MulticastDelegate 本身又派生自 System.Delegate。System.MulticastDelegate 拥有额外的成员，用于将方法调用链接到列表中。

为了说明多播委托的用法，以下代码将 SimpleDelegate 示例重构为一个新示例：MulticastDelegate。由于现在需要委托引用返回 void 的方法，因此你重写了 MathOperations 类中的方法，使它们显示结果而不是返回结果（代码文件 MulticastDelegates/MathOperations.cs）：

```csharp
class MathOperations
{
    public static void MultiplyByTwo(double value)
    {
        double result = value * 2;
        Console.WriteLine($"Multiplying by 2: {value} gives {result}");
    }

    public static void Square(double value)
    {
        double result = value * value;
        Console.WriteLine($"Squaring: {value} gives {result}");
    }
}
```

为了适应这一变化，你还需要重写 ProcessAndDisplayNumber（代码文件 MulticastDelegates/Program.cs）：

```csharp
static void ProcessAndDisplayNumber(Action<double> action, double value)
{
    Console.WriteLine();
    Console.WriteLine($"ProcessAndDisplayNumber called with value = {value}");
    action(value);
}
```

现在你可以试用你的多播委托了：

```csharp
static void Main()
{
    Action<double> operations = MathOperations.MultiplyByTwo;
    operations += MathOperations.Square;
    ProcessAndDisplayNumber(operations, 2.0);
    ProcessAndDisplayNumber(operations, 7.94);
    ProcessAndDisplayNumber(operations, 1.414);
    Console.WriteLine();
}
```

每次调用 ProcessAndDisplayNumber 时，它都会显示一条消息，表明已被调用。然后，以下语句会导致 action 委托实例中的每个方法调用依次执行：

```csharp
action(value);
```

运行前面的代码会产生以下结果：

```
ProcessAndDisplayNumber called with value = 2
Multiplying by 2: 2 gives 4
Squaring: 2 gives 4

ProcessAndDisplayNumber called with value = 7.94
Multiplying by 2: 7.94 gives 15.88
Squaring: 7.94 gives 63.0436

ProcessAndDisplayNumber called with value = 1.414
Multiplying by 2: 1.414 gives 2.828
Squaring: 1.414 gives 1.999396
```

如果你使用多播委托，请注意，链接到同一委托的方法被调用的顺序在正式上是未定义的。因此，避免编写依赖于这些方法按特定顺序调用的代码。

通过一个委托调用多个方法可能会引发更大的问题。多播委托包含一个委托集合，用于依次调用。如果委托调用的某个方法抛出异常，完整的迭代将停止。请考虑以下 MulticastIteration 示例。这里使用了不带参数且返回 void 的简单委托 Action。该委托旨在调用方法 One 和 Two，这两个方法满足委托的前置条件和返回类型要求。请注意，方法 One 会抛出异常（代码文件 MulticastDelegateThrowingInvocationException/Program.cs）：

```csharp
using System;

namespace Wrox.ProCSharp.Delegates
{
    class Program
    {
        static void One()
        {
            Console.WriteLine("*One*");
            throw new Exception("Error in one");
        }
        static void Two()
        {
            Console.WriteLine("*Two*");
        }
```

在 Main 方法中，创建委托 d1 以引用方法 One；接着，将方法 Two 的地址添加到同一委托，然后调用 d1 来调用这两个方法。异常在 try/catch 块中捕获：

```csharp
static void Main()
{
    Action d1 = One;
    d1 += Two;
    try
    {
        d1();
    }
    catch (Exception)
    {
        Console.WriteLine("*Exception caught*");
    }
}
```

委托只调用第一个方法。因为第一个方法抛出异常，委托迭代在此停止，方法 Two 永远不会被调用。结果可能会有所不同，因为调用方法的顺序未定义：

```
*One*
*Exception caught*
```

> NOTE 错误和异常在第 14 章“错误和异常”中有详细说明。

在这种情况下，你可以通过自行迭代列表来避免该问题。Delegate 类定义了 GetInvocationList 方法，该方法返回一个 Delegate 对象数组。现在你可以使用此委托直接调用与其关联的方法，捕获异常，并继续下一次迭代（代码文件 MulticastDelegatesUsingInvocationList/Program.cs）：

```csharp
static void Main()
{
    Action d1 = One;
    d1 += Two;
    Delegate[] delegates = d1.GetInvocationList();
    foreach (Action d in delegates)
    {
        try
        {
            d();
        }
        catch (Exception)
        {
            Console.WriteLine("*Exception caught*");
        }
    }
}
```

使用代码更改运行应用程序时，你可以看到在捕获异常后，迭代会继续执行下一个方法：

```
*One*
*Exception caught*
*Two*
```

## 匿名方法

到目前为止，委托要工作必须已存在一个方法（即，委托的定义签名与其将要使用的方法相同）。但是，使用委托还有另一种方式——匿名方法。匿名方法是用作委托参数的代码块。

使用匿名方法定义委托的语法不会改变。变化发生在委托实例化时。以下简单的控制台应用程序展示了如何使用匿名方法（代码文件 AnonymousMethods/Program.cs）：

```csharp
class Program
{
    static void Main()
    {
        string mid = ", middle part,";
        Func<string, string> anonDel = delegate(string param)
        {
            param += mid;
            return param + " and this was added to the string.";
        };
        Console.WriteLine(anonDel("Start of string"));
    }
}
```

委托 Func<string, string> 接受单个字符串参数并返回一个字符串。anonDel 是此委托类型的变量。你不是将方法名赋给此变量，而是使用一个简单的代码块，前面加上 delegate 关键字，后面跟一个字符串参数。

如你所见，代码块使用了一个方法级字符串变量 mid，它在匿名方法外部定义，并将其添加到传入的参数中。然后代码返回字符串值。调用委托时，会将一个字符串作为参数传入，并将返回的字符串输出到控制台。

使用匿名方法的好处是减少了你需要编写的代码量。你不需要仅为了与委托一起使用而定义一个方法。在为事件定义委托时（本章后面将讨论事件），这一点显而易见，它有助于降低代码的复杂性，尤其是在定义多个事件时。使用匿名方法，代码执行速度并不会更快。编译器仍然会定义一个方法；该方法只是有一个自动分配的名称，你不需要知道。

使用匿名方法时必须遵循几条规则。你不能在匿名方法中使用跳转语句（break、goto 或 continue），且其目标位于匿名方法之外。反之亦然：匿名方法外部的跳转语句不能将目标指向匿名方法内部。

在匿名方法内部不能访问非安全代码，且不能访问在匿名方法外部使用的 ref 和 out 参数。在匿名方法外部定义的其他变量可以使用。

如果你需要多次编写相同的功能，请不要使用匿名方法。在这种情况下，不要重复代码，而是编写一个命名方法。你只需编写一次，并通过其名称引用它。

