

当你创建委托类型时，C# 编译器生成的类将派生自 MulticastDelegate。例如，我们在上一节中创建的 MathDelegate 委托会被转换成类似这样的东西：

```csharp
public class MathDelegate : System.MulticastDelegate
{
    // Constructor
    public MathDelegate(Object object, IntPtr method);

    // This key method matches the definition of the delegate.
    public virtual int Invoke(int a, int b);

    // Two methods to allow the code to be called asynchronously.
    public virtual IAsyncResult BeginInvoke(int a, int b);
    public virtual void EndInvoke(IAsyncResult result);
}
```

该构造函数允许系统创建此委托类的新实例。构造函数的第二个参数（类型为 IntPtr）引用了你试图放入委托的方法。如果该方法是实例方法（非静态），object 参数将包含调用时使用的实例。如果你从静态方法创建委托，则该参数为 null。

此前，我们有如下代码：

```csharp
MathDelegate mathOperation = Add;
```

编译器会将其大致翻译成类似这样的东西：

```csharp
MathDelegate mathOperation = new MathDelegate(null, Add);
```

这只是一个近似，其中包含大量省略。我完全跳过了编译器将 Add 方法名称转换为实际 IntPtr 的部分，但该信息在 C# 语言级别根本不可用。只有编译器知道。

此前，我们通过简单地使用括号并将参数放在其中来调用委托方法：

```csharp
int result = mathOperation(3, 4);
```

在这种情况下，C# 编译器会将其转换为对其创建的 Invoke 方法的调用：

```csharp
int result = mathOperation.Invoke(3, 4);
```

这样写后，你更容易理解为什么在调用方法之前可能需要检查 null，以防 mathOperation 变量为 null。

虽然大多数 C# 程序员喜欢第一种调用委托的方式（不带 Invoke），但第二种方式也是合法的（如果你愿意，C# 编译器会允许你直接调用 Invoke），并且也受到一些 C# 程序员的青睐。因此，如果你觉得它更可取或更易读，请随意使用。

在下一节中，当我们探讨链式调用时，会看到更多这种语法糖。

## 委托链式调用

听到“多播”这样的名字，你可能会想象有一种方法可以让委托与多个方法一起工作。而你是对的！

当我们的委托返回值时，事情会变得有点复杂，所以让我们想一个不同于之前 MathDelegate 的例子。这次，使用一个不返回值的委托。它只是对某些输入执行某些操作。

让我们设计一个非常基础的日志框架。我们可以从一个简单的 LogEvent 类开始，它只有一个 Text 属性。显然，真正的日志框架可能会比这复杂得多，但让我们保持简单。我们只是想在这里做一些委托相关的事情。

```csharp
public class LogEvent
{
    public string Text { get; }
    public LogEvent(string text)
    {
        Text = text;
    }
}
```

我们还将定义另一个简单的委托类型，它将使用自己选择的任何策略来处理或处理这些 LogEvents：

```csharp
public delegate void LogEventHandler(LogEvent logEvent);
```

我们很容易想象事件处理程序方法可以做各种事情。将内容写入控制台是一个显而易见的首选。我们也可以将它们写入文件或数据库。如果我们向 LogEvent 类添加一个 Severity 属性，我们甚至可以设置某种机制，以便当收到 Fatal 级别的日志事件时，向某个地方发送电子邮件。

让我们就此打住，选择最简单的方法，编写一个可以将 LogEvent 写入控制台的方法，以及另一个可以将其写入文件的方法：

```csharp
private static void LogToConsole(LogEvent logEvent)
{
    Console.WriteLine(logEvent.Text);
}

private static void LogToFile(LogEvent logEvent)
{
    File.AppendAllText("log.txt", logEvent.Text + "\n");
}
```

当然，这些方法不必是静态的，但由于它们不依赖任何实例变量或方法，我将它们设为静态。

第一个方法只是将内容写入控制台，我们已经做过无数次了。

第二个方法使用 File 类上的静态 AppendAllText 方法将内容写入文件。它写入名为 log.txt 的文件，由于这是相对路径，你会在应用程序的 .exe 文件旁边找到它。我还在末尾加上了一个换行符（“\n”），这样每个日志事件都会显示在自己的行上。对于控制台版本，WriteLine 默认总是在末尾追加换行符，所以我们不需要在那里这样做。

好了，进入正题。多播委托。

此前，当我们希望委托只使用单个方法时，我们是这样分配方法的：

```csharp
LogEventHandler logHandlers = LogToConsole;
```

那么，如何再添加一个方法呢？

最简单的方法是使用 += 运算符：

```csharp
LogEventHandler logHandlers = LogToConsole;
logHandlers += LogToFile;
```

现在，当我们调用委托时，委托中的两个方法都会被调用：

```csharp
logHandlers(new LogEvent("Message"));
```

由于 LogToConsole 方法和 LogToFile 方法都已添加到委托中，两者都会发生，消息会同时输出到控制台和文件。

从委托中移除特定方法，只需使用 -= 运算符即可：

```csharp
logHandlers -= LogToFile;
```

值得注意的是，我们在这里使用 += 和 -= 运算符所做的事情是语法糖，它围绕 Delegate 类的一些静态方法构建。这些方法分别是 Combine 和 Remove 方法。以下两行代码在功能上是等价的：

```csharp
logHandlers += LogToFile;
```

```csharp
logHandlers = (LogEventHandler)Delegate.Combine(logHandlers, new LogEventHandler(LogToFile));
```

同样，以下两行代码在从委托链中移除特定方法时也是功能等价的：

```csharp
logHandlers -= LogToFile;
```

```csharp
logHandlers = (LogEventHandler)Delegate.Remove(logHandlers, new LogEventHandler(LogToFile));
```

一般来说，使用 += 或 -= 的简化版本更清晰、更简单，因此更受青睐。

## 委托链式调用的副作用

向委托添加多个方法实际上会创建一个对象链，这些对象通过引用相互连接。（如果你熟悉链表的概念，那基本上就是其实现方式。）这有一些值得注意的副作用。

第一点是调用多播委托的返回值。此前，我们通过仅使用 void 返回类型的委托来回避这个问题，但应该指出，多播委托的返回值是最后一个方法的结果。所有其他结果都会被完全忽略。这使得多播委托对于非 void 返回值来说有些不那么有用，但在实践中，多播委托通常仅用于具有 void 返回类型的签名。因此，这里几乎没有功能损失。（从技术上讲，你可以深入委托的调用列表并收集返回值，但没有简单的语法糖来做到这一点，而且很少这样做。）

第二个问题是异常处理。如果委托调用的方法抛出异常，链中后面的任何处理程序都不会有机会被调用。因此，你应该尽一切努力避免在附加到委托的方法中抛出异常。

## Action 和 Func 委托

你可以随时在 C# 中创建自己的委托，但你可能实际上不需要经常创建自己的委托。.NET Framework 包含一组已经为你定义好的委托。这些委托使用泛型，因此非常灵活。这些就是 Action 和 Func 委托。

Action 委托都具有 void 返回类型，而 Func 委托具有泛型返回类型。有一整套这样的委托，每个都略有不同。例如，有一个普通的简单 Action 委托，如下所示：

```csharp
public delegate void Action();
```

然后有一个具有一个泛型参数、两个泛型参数、三个泛型参数，等等，最多 16 个的版本。（这听起来有点疯狂！）

```csharp
public delegate void Action<T>(T obj);
public delegate void Action<T1, T2>(T1 arg1, T2 arg2);
public delegate void Action<T1, T2, T3>(T1 arg1, T2 arg2, T3 arg3);
public delegate void Action<T1, T2, T3, T4>(T1 arg1, T2 arg2, T3 arg3, T4 arg4);
```

例如，如果你的方法具有 void 返回类型，并且需要两个 int 作为参数，你可以使用带有两个参数的 Action 委托，将两个类型参数都设为 int：

```csharp
Action<int, int> myDelegate = MethodThatRequiresTwoInts;
myDelegate(3, 4);
```

如果你需要返回某个值，可以改用其中一个 Func 委托。它们遵循类似的模式，但返回一个值（泛型类型）：

```csharp
public delegate TResult Func<TResult>();
public delegate TResult Func<T, Result>();
public delegate TResult Func<T1, T2, Result>();
```

同样，这最多支持 16 个输入类型参数，加上泛型结果参数。因此，我们可以不用自己创建的小 MathDelegate，而是使用 Func<int, int, int>：

```csharp
Func<int, int, int> mathOperation = Add;
int a = 5;
int b = 7;
int result = mathOperation(a, b);
```

