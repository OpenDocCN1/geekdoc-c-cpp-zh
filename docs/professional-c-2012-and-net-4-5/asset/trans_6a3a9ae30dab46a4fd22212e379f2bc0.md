

## 定义用户定义的异常类

最后，你需要定义自己的三个异常类。定义自己的异常非常简单，因为实际上没有任何额外方法需要添加。只需实现一个构造函数，以确保正确调用基类构造函数即可。以下是 SalesSpyFoundException 的完整实现（代码文件 SolicitColdCall/SalesSpyFoundException.cs）：

```
public class SalesSpyFoundException: Exception
{
    public SalesSpyFoundException(string spyName)
        : base("Sales spy found, with name " + spyName)
    {
    }

    public SalesSpyFoundException(string spyName, Exception innerException)
        : base("Sales spy found with name " + spyName, innerException)
    {
    }
}
```

请注意，它派生自 Exception，这与自定义异常的预期一致。实际上，在实践中，你可能会添加一个中间类，例如 ColdCallFileException，它派生自 Exception，然后让两个异常类都从此类派生。这样可以确保处理代码对哪个异常处理程序处理每个异常拥有更精细的控制。但是，为了保持示例简单，你不会这样做。

在 SalesSpyFoundException 中，你已经完成了一部分处理。你假设传递给其构造函数的消息只是找到的间谍的名称，因此将此字符串转换为更有意义的错误消息。你还提供了两个构造函数：一个仅接受消息，另一个还接受内部异常作为参数。定义自己的异常类时，最好同时包含这两个构造函数（尽管在本示例中，你实际上不会使用第二个 SalesSpyFoundException 构造函数）。

现在来看 ColdCallFileFormatException。它遵循与前一个异常相同的原则，但不对消息进行任何处理（代码文件 SolicitColdCall/ColdCallFileFormatException.cs）：

```
public class ColdCallFileFormatException: Exception
{
    public ColdCallFileFormatException(string message)
        : base(message)
    {
    }

    public ColdCallFileFormatException(string message, Exception innerException)
        : base(message, innerException)
    {
    }
}
```

最后是 UnexpectedException，它与 ColdCallFileFormatException 非常相似（代码文件 SolicitColdCall/UnexpectedException.cs）：

```
public class UnexpectedException: Exception
{
    public UnexpectedException(string message)
        : base(message)
    {
    }

    public UnexpectedException(string message, Exception innerException)
        : base(message, innerException)
    {
    }
}
```

现在你可以测试程序了。首先，尝试 people.txt 文件。其内容定义如下：

```
4
George Washington
Benedict Arnold
John Adams
Thomas Jefferson
```

这里有四个名字（与文件第一行给出的数字匹配），包括一个间谍。然后尝试以下 people2.txt 文件，其中存在明显的格式错误：

```
49
George Washington
Benedict Arnold
John Adams
Thomas Jefferson
```

最后，尝试示例，但指定一个不存在的文件名，例如 people3.txt。针对三个文件名分别运行程序三次，返回以下结果：

```
SolicitColdCall
Please type in the name of the file containing the names of the people to be cold
called > people.txt
George Washington
Sales spy found, with name Benedict Arnold
John Adams
Thomas Jefferson
All callers processed correctly
```

```
SolicitColdCall
Please type in the name of the file containing the names of the people to be cold
called > people2.txt
George Washington
Sales spy found, with name Benedict Arnold
John Adams
Thomas Jefferson
The file people2.txt appears to have been corrupted.
Details of the problem are: Not enough names
```

```
SolicitColdCall
Please type in the name of the file containing the names of the people to be cold
called > people3.txt
The file people3.txt does not exist.
```

此应用程序演示了多种不同的方式，用于处理你在自己的应用程序中可能遇到的错误和异常。

## 调用方信息

在处理错误时，获取错误发生位置的信息通常很有帮助。C# 5 提供了一项新功能，可借助特性和可选参数获取此信息。特性 CallerLineNumber、CallerFilePath 和 CallerMemberName 定义于命名空间 System.Runtime.CompilerServices 中，可应用于参数。通常情况下，使用可选参数时，如果在方法调用中未提供这些参数，编译器会在方法调用时分配默认值。使用调用方信息特性时，编译器不会填充默认值，而是填充行号、文件路径和成员名称。

以下代码片段中的 Log 方法演示了如何使用这些特性。通过该实现，信息将写入控制台（代码文件 CallerInformation/Program.cs）：

```
public void Log([CallerLineNumber] int line = -1,
    [CallerFilePath] string path = null,
    [CallerMemberName] string name = null)
{
    Console.WriteLine(line < 0 ? "No line" : "line " + line);
    Console.WriteLine(path == null ? "No file path" : path);
    Console.WriteLine(name == null ? "No member name" : name);
    Console.WriteLine();
}
```

让我们在不同场景下调用此方法。在以下 Main 方法中，Log 方法通过 Program 类的实例、在属性的 set 访问器中以及在 lambda 表达式中被调用。未为方法分配参数值，从而使编译器能够填充它们：

```
static void Main()
{
    var p = new Program();
    p.Log();
    p.SomeProperty = 33;

    Action a1 = () => p.Log();
    a1();
}

private int someProperty;
public int SomeProperty
{
    get { return someProperty; }
    set
    {
        this.Log();
        someProperty = value;
    }
}
```

运行程序的结果如下所示。在调用 Log 方法的位置，你可以看到行号、文件名和调用方成员名称。在 Main 方法内部的 Log 中，成员名称为 Main。在属性 SomeProperty 的 set 访问器内部调用 Log 方法显示 SomeProperty。lambda 表达式内部的 Log 方法不显示生成方法的名称，而是显示调用 lambda 表达式的方法的名称（Main），这当然更有用。

```
Line 11
c:\ProgSharp\ErrorsAndExceptions\CallerInformation\Program.cs
Main

Line 24
c:\ProgSharp\ErrorsAndExceptions\CallerInformation\Program.cs
SomeProperty

Line 14
c:\ProgSharp\ErrorsAndExceptions\CallerInformation\Program.cs
Main
```

在构造函数中使用 Log 方法时，调用方成员名称显示为 ctor。在析构函数中，调用方成员名称为 Finalize，因为这是生成的方法名称。

注意 CallerMemberName 特性的一个绝佳用途是实现接口 INotifyPropertyChanged。该接口要求在方法实现中传递属性名称。你可以在本书的多个章节中看到此接口的实现——例如，第 36 章“使用 WPF 的业务应用程序”。

## 摘要

本章探讨了 C# 通过异常处理错误条件所提供的丰富机制。你不局限于代码可能输出的通用错误代码；相反，你有能力深入处理并针对最细粒度的错误条件进行独特处理。有时，这些错误条件由 .NET Framework 本身提供，但其他时候，你可能希望像本章所示那样编码自己的错误条件。无论哪种情况，你都有多种方式来保护应用程序的工作流免受不必要和危险的故障。

下一章将使你能够在 .NET 开发者的 IDE —— Visual Studio 2012 中实现迄今在本书中学到的大量内容。

