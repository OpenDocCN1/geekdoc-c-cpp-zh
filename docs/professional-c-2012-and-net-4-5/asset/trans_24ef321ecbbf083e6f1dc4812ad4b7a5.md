

现在，方法 CheckCollectionContract 可以在方法内使用，用于检查参数是否为 null 以及集合中的值：

```
private static void Abbreviate(int[] data)
{
    CheckCollectionContract(data);
}
```

## 合约与旧版代码

在大量旧版代码中，参数通常通过 if 语句进行检查，如果条件不满足则抛出异常。使用代码合约，无需重写验证逻辑；只需添加一行代码：

```
static void PreconditionsWithLegacyCode(object o)
{
    if (o == null) throw new ArgumentNullException("o");
    Contract.EndContractBlock();
}
```

EndContractBlock 定义前面的代码应作为合约处理。如果还使用了其他合约语句，则不需要 EndContractBlock。

> 注意 使用包含旧版代码的程序集时，在代码合约配置中，程序集模式必须设置为“自定义参数验证”。

## 跟踪

跟踪使你能够查看有关运行中应用程序的信息性消息。要获取有关运行中应用程序的信息，可以在调试器中启动应用程序。调试期间，你可以逐步执行应用程序，并在特定行和达到特定条件时设置断点。调试的问题在于，使用发布代码的程序可能与使用调试代码的程序表现不同。例如，当程序在断点处停止时，应用程序的其他线程也会被挂起。另外，当程序在断点处停止时，应用程序的其他线程也会被挂起。使用发布版本时，编译器生成的输出会被优化并内联。因此，编写调试代码可能会改变程序的行为，并且比调试代码更具侵略性。方法内的调用顺序可能会改变，某些方法可能会被完全删除并就地调用。同样需要获取程序发布版本的运行时信息。跟踪消息在调试代码和发布代码中都会写入。

这里描述了一个跟踪如何提供帮助的场景。应用程序部署后，在一个系统上运行无问题，而在另一个系统上会出现间歇性问题。当启用详细跟踪时，出现问题的系统会提供有关应用程序内部发生情况的详细信息。运行无问题的系统将跟踪配置为仅将错误消息重定向到 Windows 事件日志系统。系统管理员可以看到关键错误。跟踪的开销非常小，因为仅在需要时才配置跟踪级别。

跟踪架构包含四个主要部分：

- **源** — 跟踪信息的发起者。你使用源来发送跟踪消息。
- **开关** — 定义要记录的信息级别。例如，你可以请求仅错误信息或详细的详细信息。
- **侦听器** — 跟踪侦听器定义应写入跟踪消息的位置。
- **筛选器** — 侦听器可以附加筛选器。筛选器定义侦听器应写入哪些跟踪消息。这样，你可以为同一源配置不同的侦听器，以写入不同级别的信息。

图 20-2 显示了一个 Visual Studio 类图，说明了跟踪的主要类及其连接方式。TraceSource 使用开关来定义要记录的信息。它有一个关联的 TraceListenerCollection，跟踪消息会被转发到该集合。该集合由 TraceListener 对象组成，每个侦听器都有一个连接的 TraceFilter。

> 注意。多个 .NET 技术使用跟踪源，你只需启用它们即可查看正在发生的情况。例如，WPF 定义了 System.Windows.Data、System.Windows.RoutedEvent、System.Windows.Media.Animation、System.Media.Animation、System.Windows.Media.Animation 等源。但是，使用 WPF 时，你不仅需要通过配置侦听器来启用跟踪，还需要在注册表项 HKEY_CURRENT_USER\Software\Microsoft\Tracing\WPF 中设置一个名为 ManagedTracing 的新 DWORD 值为 1，或者以编程方式启用它。System.Net 命名空间中的类使用跟踪源 System.Net；WCF 使用跟踪源 System.ServiceModel 和 System.ServiceModel.MessageLogging。WCF 跟踪在第 43 章“Windows Communication Foundation”中讨论。

![](img/9fdff676649c44eb6299d9627f96c2c3_588_0.png)

## 图 20-2

## 跟踪源

你可以使用 TraceSource 类编写跟踪消息。跟踪需要编译器设置中的 Trace 标志。在 Visual Studio 项目中，调试和发布版本默认都会设置 Trace 标志，但你可以通过项目的生成属性更改它。

> 注意。与 Trace 类相比，使用 TraceSource 类编写跟踪消息更加困难，但它提供了更多选项。

要编写跟踪消息，需要创建一个新的 TraceSource 实例。在构造函数中，定义跟踪源的名称。TraceInformation 方法将信息性消息写入跟踪输出。与仅编写信息性消息不同，TraceEvent 方法需要一个 TraceEventType 类型的枚举值来定义跟踪消息的类型。TraceEventType.Error 将消息指定为错误消息。你可以使用跟踪开关来仅查看错误消息。

TraceEvent 方法的第二个参数需要一个标识符。该 ID 可以在应用程序本身中使用。例如，你可以使用 ID 1 表示进入方法，使用 ID 2 表示退出方法。TraceEvent 方法是重载的，因此 TraceEventType 和 ID 是唯一所需的参数。使用重载方法的第三个参数，你可以传递要写入跟踪的消息。TraceEvent 还支持以与 Console.WriteLine 相同的方式传递带有任意数量参数的格式字符串。TraceInformation 只不过是使用标识符 0 调用 TraceEvent。TraceInformation 只是 TraceEvent 的简化版本。使用 TraceData 方法，你可以传递任何对象（例如异常实例），而不是消息。

为确保数据由侦听器写入而不留在内存中，需要执行 Flush。如果不再需要源，可以调用 Close 方法，该方法关闭与跟踪源关联的所有侦听器。Close 也会执行 Flush（代码文件 TracingDemo/Program.cs）。

```
public class Program
{
    internal static TraceSource trace =
        new TraceSource("Wrox.ProCSharp.Instrumentation");

    static void TraceDemo1()
    {
        trace.TraceInformation("Info message");
        trace.TraceEvent(TraceEventType.Error, 3, "Error message");
        trace.TraceData(TraceEventType.Information, 2, "detail", 4, 5);
        trace.Close();
    }
}
```

> 注意 你可以在应用程序中使用不同的跟踪源。为不同的库定义不同的源是有意义的，这样你可以为应用程序的不同部分启用不同的跟踪级别。要使用跟踪源，需要知道其名称。常见的命名约定是使用与程序集名称相同的名称。

作为参数传递给 TraceEvent 方法的 TraceEventType 枚举定义了以下级别，以指示问题的严重性：Verbose、Information、Warning、Error 和 Critical。Critical 定义致命错误或应用程序崩溃。Error 定义可恢复错误。Verbose 级别的跟踪消息提供详细的调试信息。TraceEventType 还定义操作级别 Start、Stop、Suspend 和 Resume，这些级别定义逻辑操作内的及时事件。按当前编写的代码，它不会显示任何跟踪消息，因为与跟踪源关联的开关已关闭。

## 跟踪开关

要启用或禁用跟踪消息，可以配置跟踪开关。跟踪开关是派生自抽象基类 Switch 的类。派生类包括 BooleanSwitch、TraceSwitch 和 SourceSwitch。BooleanSwitch 类可以打开和关闭，其他两个类提供范围级别。一个范围由 SourceLevels 枚举定义。要配置跟踪开关，必须了解与 SourceLevels 枚举关联的值。SourceLevels 定义了 Off、Error、Warning、Info 和 Verbose 值。

