

这样做可以让你以不同的方式处理不同类型的异常。你只需要确保将更具体的类型——即派生类型——放在更通用的基类型之前。如果你的第一个块是 catch(Exception e) 块，它会捕获一切，任何东西都永远不会进入 FormatException 或 OverflowException 块。所以顺序很重要。

还值得指出的是，你不需要捕获所有可能出现的异常。你可以构建 catch 块，使一些异常得到处理，而其他异常则被允许继续向上传播到调用栈，可能传播到另一个方法中的 catch 块，或者传播到导致程序崩溃的地点。如果你不想，就不需要捕获所有异常。

## 抛出异常

是时候来看看这个方程的另一面了：自己创建和抛出异常。不要滥用抛出异常。如果发现问题的方法知道问题的解决方案，就不要费心抛出任何东西。直接处理问题并继续。概括这句话，越靠近错误被检测到的地方处理错误越好。

```
public void CauseTrouble() // Always up to good...
{
    throw new Exception("Just doing my job!");
}
```

它有点像 return 语句，但它抛出异常而不是返回值。你创建 Exception 对象，就像创建任何其他对象一样，使用 new 关键字，然后它就出发了。

你不局限于使用 Exception 类。（最好不要。）还有其他已定义的选项。例如，下面是一些常见异常及其用途的简短列表：

- **NotImplementedException**: 如果方法已定义但尚未实现，可以使用此异常。当 Visual Studio 自动生成某些内容时，它会将此放在方法体中。
- **IndexOutOfRangeException**: 你尝试访问数组或其他内容，索引超出了数组的大小。
- **InvalidCastException**: 你尝试将某物转换为另一种类型，但你尝试转换的类型不是正确的对象类型。
- **FormatException**: 你拥有的文本不适合转换为其他格式（例如，字符串中本应转换为数字的字母）。
- **NotSupportedException**: 你尝试执行不支持的操作。例如，在不允许的时间进行方法调用。
- **NullReferenceException**: 引用类型包含 null 而不是实际对象。
- **StackOverflowException**: 当你因为调用太多方法而耗尽堆栈空间时，经常会看到这个异常。这通常是递归出错的结果。
- **DivideByZeroException**: 你尝试除以零并被捕获。
- **ArgumentNullException**: 你传递给方法的参数之一是 null，但该方法需要非 null 的内容。
- **ArgumentOutOfRangeException**: 参数包含一个方法无法明智处理的值（例如，它要求 1 到 10 之间的数字，但你给了它 13）。

当然，如果找不到合适的现有异常类型，你可以创建自己的。你只需要创建一个从 Exception 类或另一个异常类派生的类即可。

## 第 29 章 错误处理和异常

这看起来会像这样：

```csharp
// For all of you on the other side of the pond, if it makes you feel any better, you
// can still call them “beef burgers”.
public class AteTooManyHamburgersException : Exception
{
    public int HamburgersEaten { get; set; }

    public AteTooManyHamburgersException(int hamburgersEaten)
    {
        HamburgersEaten = hamburgersEaten;
    }
}
```

有了这个类，你现在可以说：

```csharp
throw new AteTooManyHamburgersException(125);
```

以及：

```csharp
try
{
    EatSomeHamburgers(32);
}
catch(AteTooManyHamburgersException e)
{
    Console.WriteLine($"{e.HamburgersEaten} is too many hamburgers.");
}
```

一般来说，只要调用代码希望以不同方式处理错误，你就应该抛出不同的异常类型。如果你的方法可能以两种不同的方式失败，你应该抛出两种不同的异常类型。这允许人们使用不同的 catch 块以不同方式处理它们。如果没有合适的现成异常类型可用，就自己创建一个。

我提到这一点是因为很容易变得懒惰，总是抛出普通的旧 Exception 类型。不要懒惰；使用正确的异常类型，即使这意味着要创建自己的。

## finally 关键字

还记得当你抛出异常时，执行流会立即停止通过该方法吗？那么，如果你做了诸如打开文件之类的事情呢？如果一切按计划进行，你本可以以明智的方式关闭文件，但由于出现了问题并且正在抛出异常，那段代码永远不会被执行，导致文件保持打开状态。finally 关键字允许我们解决这个问题。

在 try-catch 块的末尾，你可以有一个 finally 块（从而构成 try-catch-finally 块）。finally 部分中的代码无论发生什么都会被执行。如果它没有错误地通过 try 块，它会被执行。如果它遇到了 return 语句，它会被执行。如果有异常，它会被执行（在带着异常跳转到调用方法之前）。以下是其工作原理的示例：

```csharp
try
{
    // Do some stuff that might throw an exception here
}
catch (Exception)
{
    // Handle the exception here
}
finally
{
    // This code will always gets executed, regardless of what
    // happens in the try-catch block.
}
```

这很重要，所以让我重复一遍：无论你以何种方式离开 try-catch 块，finally 块中的内容都会被执行。错误、return 语句、到达末尾。都没关系。

与此相关，你不允许在 finally 块中放置 return 语句。当我们到达 finally 块时，可能已经在返回，或者可能正在处理异常。在这里允许 return 语句根本说不通，所以被禁止了。

不过，这引出了一件有趣的事情。在许多人心中，finally 块与异常处理联系在一起。（也许是因为它总是在关于异常处理的章节中讨论，就像本章一样。）人们开始将其视为一种确保一段代码始终被执行的方式，无论是否有错误。

这倒是真的，但有趣的是，你可以单独使用 try-finally 块，与异常或捕获异常无关：

```csharp
private static int numberOfTimesMethodHasBeenCalled = 0;

public static int RandomMethod(int input)
{
    try
    {
        if(input == 0) return 17;
        if(input == 1) return -2;
        if(input == 2) return -11;

        return 5;
    }
    finally
    {
        numberOfTimesMethodHasBeenCalled++;
    }
}
```

在这种情况下，无论我们如何从方法返回，finally 块中的代码都会始终被执行。（编写这段特定代码有更好的方法，但它说明了这一点。）

## 异常筛选器

有时，你只想在某些特定情况下捕获异常。例如，某些库使用一组错误代码、自定义异常类型属性中的特定值，或者仅使用异常 Message 属性中的不同文本来确定出了什么问题。

在这种情况下，你很可能不希望以完全相同的方式处理每个错误状态。你甚至可能根本不想处理某些错误，或者将其留给调用栈中更高层的代码来处理。现实是，你并不总是希望以完全相同的方式或在完全相同的时间处理同一类型的所有异常。

