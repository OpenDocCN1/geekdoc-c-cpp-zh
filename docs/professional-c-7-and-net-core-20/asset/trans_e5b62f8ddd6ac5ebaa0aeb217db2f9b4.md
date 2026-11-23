

IServiceCollection—此方法的一个重载接受 Action<ILoggingBuilder> 参数。当你使用 ILoggingBuilder 时，可以添加提供程序。示例代码为控制台、调试（在 Visual Studio 的“输出”窗口中显示）以及事件源添加了提供程序（代码文件 LoggingSample/Program.cs）：

```
static void RegisterServices()
{
    var services = new ServiceCollection();
    services.AddLogging(builder =>
    {
        builder.AddEventSourceLogger();
        builder.AddConsole();
#if DEBUG
        builder.AddDebug();
#endif
    });
    services.AddScoped<SampleController>();
    AppServices = services.BuildServiceProvider();
}
public static IServiceProvider AppServices { get; private set; }
```

```
private static string s_url = "https://csharp.christiannagel.com";
static async Task Main(string[] args)
{
    if (args.Length == 1)
    {
        s_url = args[0];
    }
    RegisterServices();
    await RunSampleAsync();
    Console.ReadLine();
}
static async Task RunSampleAsync()
{
    var controller = AppServices.GetService<SampleController>();
    await controller.NetworkRequestSampleAsync(s_url);
}
```

成功运行应用程序后，你可以在控制台输出中看到这些信息日志：

> info: LoggingSample.SampleController(2002)
> NetworkRequestSampleAsync 已启动，URL 为 https://csharp.christiannagel.com
> info: LoggingSample.SampleController(2002)
> NetworkRequestSampleAsync 已完成，接收了 76318 个字符

传递无效主机名会导致显示此处的错误信息：

> info: LoggingSample.SampleController(2002)
> NetworkRequestSampleAsync 已启动，URL 为 https://csharp.christiannagel.com
> fail: LoggingSample.SampleController(2002)
> NetworkRequestSampleAsync 出错，错误消息：发送请求时发生错误。HResult: -2147012889

## 使用作用域

可以通过调用 BeginScope 方法并向作用域传递消息来定义作用域。该消息将在作用域内定义的每条日志消息的输出中显示。BeginScope 返回一个 IDisposable 对象。调用 Dispose 方法（代码示例中通过 using 语句执行）将结束作用域（代码文件 LoggingScopeSample/SampleController.cs）：

```
public async Task NetworkRequestSampleAsync(string url)
{
    using (_logger.BeginScope("NetworkRequestSampleAsync url: {0}", url))
    {
        try
        {
            _logger.LogInformation(LoggingEvents.Networking, "Started");
            var client = new HttpClient();

            string result = await client.GetStringAsync(url);
            _logger.LogInformation(LoggingEvents.Networking,
                "Completed with characters {0} received", result.Length);
        }
        catch (Exception ex)
        {
            _logger.LogError(LoggingEvents.Networking, ex,
                "Error, error message: {0}, HResult: {1}", ex.Message, ex.HResult);
        }
    }
}
```

使用提供程序时，需要启用作用域才能显示它。你可以更改 AddConsole 方法的配置以设置 IncludeScopes 属性（代码文件 LoggingScopeSample/Program.cs）：

```
static void RegisterServices()
{
    var services = new ServiceCollection();
    services.AddLogging(builder =>
    {
        builder.AddEventSourceLogger();
        builder.AddConsole(options => options.IncludeScopes = true);
        builder.AddDebug();
    });
    services.AddScoped<SampleController>();
    AppServices = services.BuildServiceProvider();
}
```

现在运行应用程序时，你可以看到传递给作用域的信息显示在 => 之后，如以下代码片段所示：

```
info: LoggingScopeSample.SyncController[2002]
=> NetworkRequestSampleAsync url: https://csharp.christiannagel.com
Started
info: LoggingScopeSample.SyncController[2002]
=> NetworkRequestSampleAsync url: https://csharp.christiannagel.com
Completed with characters 76395 received
```

## 筛选

你不需要随时查看所有日志消息。当应用程序在生产环境中运行时，错误和关键信息是关注的重点。在调试应用程序时，你可能会更改配置以显示特定跟踪源的跟踪消息，以了解应用程序中发生的所有事情。你可以为自己的日志需求定义筛选器。

可以根据日志提供程序和日志类别进行筛选。

以下代码片段为 ConsoleLoggerProvider 和类别名称 LoggingSample 定义了一个筛选器，以仅筛选日志级别为 Error 及更高级别的错误（代码文件 LoggingSample/Program.cs）：

```
static void RegisterServices()
{
    var services = new ServiceCollection();
    services.AddLogging(builder =>
    {
        builder.AddEventSourceLogger();
        builder.AddConsole();
#if DEBUG
        builder.AddDebug();
#endif
        builder.AddFilter<ConsoleLoggerProvider>("LoggingSample", LogLevel.Error);
        //...
    });
}
```

除了仅指定类别名称和 LogLevel 之外，你还可以传递带有 category 和 logLevel 参数的委托。以下代码片段在类别名称包含 SampleController 且接收到的 LogLevel 至少为 Information 时返回筛选值 true。对于所有其他类别，如果 LogLevel 至少为 Error，则筛选器返回 true：

```
builder.AddFilter<ConsoleLoggerProvider>((category, logLevel) =>
{
    if (category.Contains("SampleController") &&
        logLevel >= LogLevel.Information) return true;
    else if (logLevel >= LogLevel.Error) return true;
    else return false;
});
```

## 配置日志记录

筛选也可以通过使用配置文件来定义。

使用 .NET Core 时，可以使用配置文件的提供程序，例如从 JSON 或 XML 文件、环境变量或命令行参数读取配置。你只需从 NuGet 包 Microsoft.Extensions.Configuration 创建一个 ConfigurationBuilder，并向此生成器添加一个提供程序。要添加 JSON 提供程序，需要调用扩展方法 AddJsonFile。生成器的 Build 方法返回一个实现 IConfiguration 的对象。你可以使用此接口通过任何配置的提供程序访问配置的值。在示例代码中，LoggingConfigurationSample/Program.cs 部分

```
var configurationBuilder = new ConfigurationBuilder();
configurationBuilder.AddJsonFile("appsettings.json");
IConfiguration configuration = configurationBuilder.Build();
RegisterServices(configuration);
```

示例应用程序的配置文件根据提供程序和类别配置不同的配置值。对于 Debug 提供程序，LogLevel 设置为 Information。这样一来，对于所有类别，Information 及更高级别都会记录到 Visual Studio 的“输出”窗口中。对于 Console 提供程序，LogLevel 根据类别而有所不同。在 Console 提供程序的配置下，为所有其他提供程序定义了默认配置，并根据类别指定特定的日志级别（配置文件 LoggingConfigurationSample/appsettings.json）：

```
{
    "Logging": {
        "Debug": {
            "LogLevel": "Information"
        },
        "Console": {
            "LogLevel": {
                "LoggingConfigurationSample.SampleController": "Information",
                "Default": "Warning"
            }
        },
        "LogLevel": {
            "Default": "Warning",
            "System": "Information",
            "LoggingConfigurationSample.SampleController": "Warning"
        }
    }
}
```

日志记录配置就绪后，现在会调用 AddConfiguration 方法以传递对 IConfiguration 对象的引用。AddConfiguration 方法期望来自配置文件的 Logging 部分的内容（代码文件 LoggingConfigurationSample/Program.cs）：

```
static void RegisterServices(IConfiguration configuration)
{
    var services = new ServiceCollection();
    services.AddLogging(builder =>
    {
        builder.AddConfiguration(configuration.GetSection("Logging"));
#if DEBUG
        builder.AddDebug();
#endif
    });
    services.AddScoped<SampleController>();
    AppServices = services.BuildServiceProvider();
}
```

无需更改任何代码，你现在在定义日志记录配置方面具有灵活性。

> 注意 有关 Microsoft.Extensions.Configuration 的架构以及使用不同配置提供程序的详细信息，请参阅第 30 章“ASP.NET Core”。

## 在不使用依赖注入的情况下使用 ILogger

依赖注入有很大优势。但是，你也可以不使用 DI 来使用日志记录 API。你只需创建一个 LoggerFactory，并使用 CreateLogger 方法创建一个日志记录器。可以将配置提供程序添加到日志记录器工厂中——类似于它们为 ILoggingBuilder 接口提供扩展方法，也为 ILoggerFactory 提供扩展方法（代码文件 LoggingWithoutDI/Program.cs）：

```
var loggerFactory = new LoggerFactory();
loggerFactory.AddDebug();
ILogger<Program> logger = loggerFactory.CreateLogger<Program>();
logger.LogInformation("Info Message");
```

## 使用 Visual Studio App Center 进行分析

Visual Studio App Center (https://appcenter.ms) 是 Microsoft 构建 Windows 和移动应用、将应用分发给 beta 测试人员、测试应用、通过推送通知扩展应用以及获取应用用户分析的入口点。

