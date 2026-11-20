
通知用户。你可以将 Reflection 与 C++-RTTI（运行时类型信息）进行评估，只不过它拥有强大得多的功能。当你编写想要使用 Reflection 的 C# 程序时，可以使用 typeof 运算符或 GetType() 方法来获取对象的 Type。

## A Simple Use Case

Reflection 还可以创建名为类型浏览器的应用程序，允许用户选择类型，然后读取所提供的数据。本示例详细说明了如何使用静态方法 GetType 来确定变量的类型：

```
// Using GetType to obtain type information:
int i = 42;
System.Type type = i.GetType();
System.Console.WriteLine(type);
```

上述示例将得到以下输出：

- System.Int32
- C# 中的 Reflection 示例
- 在 C# 中实现 Reflection 需要两个步骤。
- 首先获取“类型”对象，
- 使用 Type 浏览“属性”和“方法”等成员。

这是从系统程序集创建 DateTime 类实例的方式：

```
// create instance of class DateTime
DateTime dateTime = (DateTime)Activator.CreateInstance(typeof(DateTime));
```

要访问 Test.dll 程序集中的示例类 Calculator，Calculator 类必须定义如下：

```
namespace Test
{
    public class Calculator
    {
        public Calculator() { ... }
        private double __number;
        public double Number { get { ... } set { ... } }
        public void Clear() { ... }
        private void DoClear() { ... }
        public double Add(double number) {
        ... }
        public static double Pi { ... }
        public static double GetPi() { ... }
    }
}
```

然后，你就可以使用 Reflection 加载 Test.dll 程序集了：

```
// dynamically load an assembly from file
Assembly testAssembly = Assembly.LoadFile(@"c:\Test.dll");
```

要创建计算器类的实例：

```
// get type of class Calculator from just
// loaded assembly
Type calcType = testAssembly.GetType("Test.Calculator");
// create instance of class Calculator
object calcInstance = Activator.CreateInstance(calcType);
```

并获取其成员（以下示例详细说明如何获取 public double Number 属性的值）：

```
// get info about the property: public
double Number
PropertyInfo numberPropertyInfo = calcType.GetProperty("Number");
// get value of property: public double Number
double value = (double)numberPropertyInfo.GetValue(calcInstance, null);
// set value of property: public double Number
numberPropertyInfo.SetValue(calcInstance, 10.0, null);
```

## How Reflection in C# Works

Reflection 的关键类是 System.Type 类，这是一个表示公共类型系统 (CTS) 中类型的抽象类。每当你使用此类时，可以查找模块和命名空间中使用的类型，并确定给定类型是引用类型还是值类型。你可以分析相应的元数据表来浏览这些项目：

- 字段。
- 属性。
- 方法。
- 事件。

还可以通过 Reflection 实现后期绑定。具体来说，你在编译时不知道要加载哪个程序集。在这种情况下，可以要求用户在运行时输入程序集名称和 Type，以便应用程序加载相应的程序集。使用 System.Reflection.Assembly 类，可以使用三个静态方法直接加载程序集：

1. LoadFrom。
2. LoadFile。
3. LoadWithPartialName。

当你思考程序集是逻辑 DLL 或 EXE 且清单是程序集的全面概览时，那么 CTS 的可移植可执行 (PE) 文件扩展名为 .dll 或 .exe 就很合理了。PE 文件中主要是元数据，其中包含多种多样的表：

- 方法定义表。
- 字段定义表。
- 类型定义表。

当你分析这些表时，可以检索程序集的属性和类型。

## Uses for Reflection in C#

C# 中 Reflection 的用途非常多，这里列举了一些：

- 使用 Module 获取模块中定义的所有全局和非全局方法。
- 使用 MethodInfo 查看参数、名称、返回类型、访问修饰符和实现详细信息。
- 使用 EventInfo 确定事件处理程序数据类型、名称、声明 Type 和自定义属性。
- 使用 PropertyInfo 获取属性的声明 Type、反射 Type、数据类型、名称和可写状态，或获取和设置属性值。
- 使用 CustomAttributeData 了解自定义属性的信息，或在不创建更多实例的情况下查看属性。
- Reflection 的其他用途包括构建符号表以确定要持久化的字段，并通过序列化实现。
- 使用 ConstructorInfo 获取构造函数的参数、访问修饰符和实现详细信息。
- 使用 Assembly 加载程序集清单中列出的模块。

## Using Dynamic Type

动态数据类型是在 C# 4.0 中引入的。动态数据类型是动态的，声明时不需要初始化。这也意味着动态类型没有预定义的类型，可以存储任何数据。

### How Does Dynamic Type Work?

老实说，当你将变量声明为 dynamic 时，你指示编译器关闭编译时类型检查。dynamic 是 System.Object 类型，但使用前不需要显式转换值。我们稍后会讨论这个问题。

目前，让我们通过一些示例来说明 dynamic 类型的工作原理。

我们可以先创建一个动态变量：

```
dynamic testVariable = 5;
Console.WriteLine(testVariable.GetType());
```

你能想象 Console.WriteLine() 的输出吗？这不难想象——当然是 System.Int32。

那么如果我们将 testVariable 的值更改为完全不同的内容（例如 "Hello World"）会发生什么呢？

我们可以这样做吗？

让我们看看。

```
testVariable = "Hello World";
Console.WriteLine(testVariable.GetType());
```

现在我们得到的输出是 System.String。

但如果我们现在想对值进行递增等操作，将会得到一个异常：

```
Console.WriteLine(testVariable++);
```

代码会编译通过，但在运行应用程序时会得到一个异常：

RuntimeBinderException 是使用动态类型时你最常会看到的异常。正如异常消息所示，我们不能对字符串类型的变量使用 ++ 运算符，异常通知中已说明这一点。这意味着 dynamic 类型的行为就像我们最后赋给它的类型一样。

再举一个总结性的例子。

我们有一个类，它提供某个日志实现的实例：

```
public class Logger
{
    public void LogInfo(string message)
    {
        Console.WriteLine($"INFO: {message}");
    }
    public void LogWarning(string message)
    {
        Console.WriteLine($"WARNING: {message}");
    }
    public void LogError(string message)
    {
        Console.WriteLine($"ERROR: {message}");
    }
}

public class LoggerFactory
{
    public static Logger GetLogger()
    {
        return new Logger();
    }
}
```

```
}
dynamic logger = LoggerFactory.GetLogger();
logger.LogInfo("Hi");
logger.LogWarning("You are going to enter a time warp");
logger.LogError("System is malfunctioning");
logger.LogTrace("Communication lost");
```

从编译器的角度来看，一切都很舒适。但再次，我们得到了 RuntimeBinderException，因为未定义 LogTrace 方法。

## Short Overview of DLR

既然我们已经了解了动态类型的工作原理，让我们稍微讨论一下幕后的原理。

DLR（动态语言运行时）使动态类型在 C# 这种静态类型语言中易于使用。DLR 将一组执行动态工作的服务附加到 CLR 上。

正如我们所看到的，DLR 包含在 CLR 已有功能中的服务包括调用站点缓存、表达式树和动态对象互操作性。

## Call Site Caching

DLR 提供了一种缓存先前调用的操作的方法，以实现操作执行的最大效率。动态调用站点是你可以在动态对象上使用 a.b() 和 a+b 函数的位置。DLR 缓存执行这些操作时使用的对象类型，并存储
