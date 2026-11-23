

作为 lambda 表达式实现，用于调用 ProcessTaskAsync 方法（代码文件 ClientApp/Program.cs）：

```
private static void ParallelRequestSample()
{
    SampleEventSource.Log.RequestStart();
    Parallel.For(0, 20, async x =>
    {
        await ProcessTaskAsync(x);
    });
    SampleEventSource.Log.RequestStop();
    Console.WriteLine("Activity complete");
}
```

注意：Parallel 类在第 21 章“任务和并行编程”中有详细介绍。

方法 ProcessTaskAsync 使用 ProcessingStart 和 ProcessingStop 写入跟踪。在此，一个活动在另一个活动内启动。从分析日志的输出可以看出，活动可以是层级结构的（代码文件 ClientApp/Program.cs）：

```
private static async Task ProcessTaskAsync(int x)
{
    SampleEventSource.Log.ProcessingStart(x);
    var r = new Random();
    await Task.Delay(r.Next(500));
    using (var client = new HttpClient())
    {
        var response = await client.GetAsync("http://www.bing.com");
    }
    SampleEventSource.Log.ProcessingStop(x);
}
```

此前，你已使用 PerfView 工具打开 ETL 日志文件。PerfView 也可以分析正在运行的应用程序。你可以使用以下选项运行 PerfView：

```
> PerfView /onlyproviders=*Wrox-SampleEventSource collect
```

选项 collect 启动数据收集。使用限定符 /onlyproviders 会关闭内核和 CLR 提供程序，仅记录列出的提供程序的消息。使用限定符 -r 可以查看 PerfView 的可能选项和限定符。以这种方式启动 PerfView 时，数据收集会立即开始，并持续到你单击“停止收集”按钮为止（参见图 29-2）。

![](img/f39ef1cbdb002552be11a83e02969baf_977_0.png)

图 29-2

在启动跟踪收集后运行应用程序，随后停止收集，你可以看到使用事件类型 Wrox-SampleEventSource/ProcessingStart/Start 生成的活动 ID。这些 ID 允许层级结构，例如带有一个父活动和一个子活动的 //1/2。对于每次循环迭代，你都会看到不同的活动 ID（参见图 29-3）。使用事件类型 Wrox-SampleEventSource/ProcessingStop/Stop，你可以看到与同一活动相关的相同活动 ID。

![](img/f39ef1cbdb002552be11a83e02969baf_978_0.png)

使用 PerfView，你可以在左侧选择多个事件类型，并添加筛选器——例如 //1/1/4——以便查看属于此活动的所有事件（参见图 29-4）。在这里，你可以看到活动 ID 可以跨越多个线程。同一活动的启动和停止事件使用不同的线程。

![](img/f39ef1cbdb002552be11a83e02969baf_978_1.png)

## 创建自定义侦听器

在编写跟踪消息后，你已了解如何使用 logman、tracerpt 和 PerfView 等工具读取它们。你还可以创建自定义进程内事件侦听器，将事件写入你想要的位置。

你通过创建从基类 EventListener 派生的类来创建自定义事件侦听器。你只需重写 OnEventWritten 方法。使用此方法，跟踪消息将传递给类型为 EventWrittenEventArgs 的参数。示例实现会发送有关事件的信息，包括有效载荷，即传递给 EventSource 的 WriteEvent 方法的其他数据（代码文件 ClientApp/MyEventListener.cs）：

```
public class MyEventListener : EventListener
{
    protected override void OnEventSourceCreated(EventSource eventSource)
    {
        Console.WriteLine($"created {eventSource.Name} {eventSource.Guid}");
    }

    protected override void OnEventWritten(EventWrittenEventArgs eventData)
    {
        Console.WriteLine($"event id: {eventData.EventId} source: " +
            $"{eventData.EventSource.Name}");
        foreach (var payload in eventData.Payload)
        {
            Console.WriteLine($"\t{payload}");
        }
    }
}
```

侦听器在 Program 类的 Main 方法中激活。你可以通过调用 EventSource 类的静态方法 GetSources 来访问事件源（代码文件 ClientApp/Program.cs）：

InitListener 方法调用自定义侦听器的 EnableEvents 方法并传递每个事件源。示例代码注册 EventLevel.LogAlways 设置以侦听写入的每条日志消息。你也可以指定仅写入信息消息（其中也包括错误），或仅写入错误。

```
private static void InitListener(IEnumerable<EventSource> sources)
{
    listener = new MyEventListener();
    foreach (var source in sources)
    {
        listener.EnableEvents(source, EventLevel.LogAlways);
    }
}
```

运行应用程序时，你会看到 FrameworkEventSource 和 Wrox-SampleEventSource 的事件写入控制台。使用这样的自定义事件侦听器，你可以轻松将事件写入 Application Insights，这是下一节将介绍的基于云的遥测服务。

## 使用 ILogger 接口编写日志

多年来，.NET 中存在多种不同的日志记录和跟踪设施，还有许多不同的第三方日志记录器。尝试将应用程序从一种日志技术更改为另一种并非易事，因为日志 API 的使用遍布整个源代码。为了使日志记录独立于任何日志技术，可以使用接口。

.NET Core 在 NuGet 包 Microsoft.Extensions.Logging 中定义了泛型 ILogger 接口。此接口定义了 Log 方法。Log 方法定义了用于指定 LogLevel（枚举值）、事件 ID（使用结构 EventId）、泛型状态信息、用于记录异常信息的 Exception 类型以及定义输出格式的格式化程序的参数，并使用字符串：

```
void Log<TState>(LogLevel logLevel, EventId eventId, TState state,
    Exception exception, Func<TState, Exception, string> formatter);
```

除了 Log 方法，ILogger 接口还定义了 IsEnabled 方法，用于根据 LogLevel 检查当前是否启用了日志记录，以及 BeginScope 方法，用于返回日志记录的可释放作用域。ILogger 接口的成员确实是日志记录所需的全部内容。Log 方法只是有许多需要填写的参数。为了使日志记录更加容易，LoggerExtensions 类中定义了 ILogger 接口的扩展方法。你将看到诸如 LogDebug、LogTrace、LogInformation、LogWarning、LogError、LogCritical 和 BeginScope 等扩展方法，它们具有多个重载和更易于使用的参数。

让我们使用依赖注入，并使用包含的类 SampleController 作为泛型参数来注入 ILogger 接口。泛型参数定义了日志记录器的类别。使用泛型参数时，类别由类名（包括命名空间）组成（代码文件 LoggingSample/SampleController.cs）：

```
class SampleController
{
    private readonly ILogger<SampleController> _logger;

    public SampleController(ILogger<SampleController> logger)
    {
        _logger = logger;
    }
    // ...
}
```

在“筛选”部分，你可以了解如何使用类别名称来筛选日志。

> 注意：依赖注入在第 20 章“依赖注入”中有详细介绍。

日志示例使用以下依赖项和命名空间：

### 依赖项
- Microsoft.Extensions.DependencyInjection
- Microsoft.Extensions.Logging
- Microsoft.Extensions.Logging.Configuration
- Microsoft.Extensions.Logging.Console
- Microsoft.Extensions.Logging.Debug
- Microsoft.Extensions.Logging.EventSource
- Microsoft.Extensions.Logging.Filter

### 命名空间
- Microsoft.Extensions.DependencyInjection
- Microsoft.Extensions.Logging
- Microsoft.Extensions.Logging.Console
- System
- System.Net.Http
- System.Threading.Tasks

ILogger 接口可以简单地用于调用诸如 LogInformation 之类的扩展方法：

```
_logger.LogInformation("NetworkRequestSample started");
```

扩展方法提供重载，用于传递其他参数、异常信息和事件 ID。为了使用事件 ID，应用程序中定义了一组常量值（代码文件 LoggingSample/LoggingEvents.cs）：

```
class LoggingEvents
{
    public const int Injection = 2000;
    public const int Network = 2002;
}
```

接下来，使用 LogInformation 和 LogError 扩展方法来显示 NetworkRequestSampleAsync 方法的启动、完成情况以及抛出异常时的错误信息（代码文件 LoggingSample/SampleController.cs）：

```
public async Task NetworkRequestSampleAsync(string url)
{
    try
    {
        _logger.LogInformation(LoggingEvents.Networking,
            "*NetworkRequestSampleAsync started with url {0}/*", url);
        var client = new HttpClient();

        string result = await client.GetStringAsync(url);
        _logger.LogInformation(LoggingEvents.Networking,
            "NetworkRequestSampleAsync completed, received {0} characters*",
            result.Length);
    }
    catch (Exception ex)
    {
        _logger.LogError(LoggingEvents.Networking, ex,
            "*Error in NetworkRequestSampleAsync, error message: {0}, HResult: {1}*",
            ex.Message, ex.HResult);
    }
}
```

> 注意：一个重载的 ILogger 扩展方法要求将 EventId 作为第一个参数。在示例代码中，传递了一个 int。之所以可能，是因为 EventId 结构实现了将 int 转换为 EventId 的隐式运算符。运算符重载在第 6 章“运算符和强制转换”中讨论。
>
> 当你将消息传递给 LogX 方法时，可以提供任意数量的对象，这些对象将被放入格式消息字符串中。此格式字符串使用位置参数来传递以下对象。未使用可格式化字符串，因为格式字符串通常来自资源，这些资源允许对这些消息进行本地化。本地化在第 27 章“本地化”中讨论。

接下来，需要配置日志提供程序，以便提供日志信息。

### 配置提供程序

需要使用 ILoggingBuilder 定义配置日志的位置。可以在调用 AddLogging 扩展方法时配置 ILoggingBuilder。

