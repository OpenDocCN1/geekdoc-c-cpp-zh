

```
app.MapGet("/", () => "Welcome to ASP.NET Core!");
```

```
app.Run();
```

在此文件中，我们有一个 **builder** 变量，它允许我们为应用程序配置各种服务依赖项。配置完所需的所有内容后，我们在 **builder** 变量上调用 **Build** 方法，并从中创建 app 变量。该变量允许我们向请求处理中间件添加各种步骤。自 .NET6 起，我们也可以直接在 **Program.cs** 文件的 **app** 变量上配置应用程序的 HTTP 端点。例如，当调用应用程序的根地址时，我们正在调用 **MapGet** 来返回特定文本。

要查看其工作原理，我们可以更改此文本，启动应用程序，打开浏览器，并导航到 **launchSettings.json** 文件中定义的应用程序 URL。例如，如果将文本替换为 **欢迎使用 ASP.NET Core！**，则文件内容将如下所示：

```
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
```

```
app.MapGet("/", () => "Welcome to ASP.NET Core!");
```

```
app.Run();
```

要在 Kestrel 中启动应用程序，我们只需在 **application** 文件夹内执行 **dotnet run** 命令即可。然后，我们可以在浏览器中导航到其 URL，并验证它是否显示 **欢迎使用 ASP.NET Core！**。

现在，我们将转向更高级的 Web 应用程序模板，从 Web API 开始。

## Web API on ASP.NET Core

ASP.NET Core 上的 Web API 应用程序模板主要用于构建没有用户界面的应用程序。此类应用程序也称为 Web 服务，其目的是在应用请求时向其他授权应用程序提供数据。

ASP.NET Core 上的 Web API 主要依赖 **RE**presentative **S**tate **T**ransfer (**REST**) 作为其外部接口。它与 OpenAPI（也称为 Swagger）等工具集成，这些工具可帮助在浏览器中可视化应用程序的 REST 端点。

在 ASP.NET Core 7 版本中，有两种 Web API 应用程序：带控制器的 Web API 和最小化 API 应用程序。我们将分别查看这两者。

## Web API with controllers

带控制器的 Web API 依赖于所谓的控制器类来定义可通过 HTTP 访问的端点。为了演示其工作原理，我们将从 ASP.NET Core Web API 模板创建一个新应用程序。如果通过 IDE 创建应用程序，需要确保启用了 Use Controllers 选项。如果使用 .NET CLI，可以使用以下命令创建应用程序：

```
dotnet new webapi -o WebApiAppWithControllers
```

现在，我们有一个应用程序，其中 Program.cs 文件中添加了一些其他选项。例如，它有 builder.Services.AddControllers() 调用以添加控制器组件，builder.Services.AddSwaggerGen() 以启用 Swagger 支持，以及 app.MapControllers() 以将控制器类添加到请求处理管道并使其可用。

事实上，该模板展示了如何构建合适的请求处理中间件管道。app 变量上的大多数方法确保以调用这些方法的顺序将某些步骤添加到管道中。例如，在 UseAuthorization 之前调用 UseHttpsRedirection，并在之后调用 MapControllers，可确保如果原始请求使用了 HTTP 协议，则首先发生重定向到 HTTPS。然后，我们验证客户端是否有权继续。只有在此时，客户端才会根据 URL 中提供的路径被定向到特定资源。

现在让我们来看看位于 Controllers 文件夹内的 WeatherForecastController.cs 文件。我们知道该类是 API 控制器，因为它具有 ApiController 特性并继承自 ControllerBase。由于它将 [controller] 设置为默认路由，因此此控制器上任何端点的基路径都将与控制器类名称（去掉 Controller 后缀）匹配。它将如下所示：

```
{base URL}/WeatherForecast
```

为了演示 ASP.NET Core 的一些有用功能，我们将重构此代码。我们将创建一个服务，然后使用依赖注入将其注入到控制器中。这将使我们能够维护所谓的“瘦控制器”原则，该原则规定控制器应仅处理 HTTP 请求并向客户端返回响应。所有业务逻辑都需要在独立的服务中进行。

我们将首先将 WeatherForecastService.cs 文件添加到项目中，并向其中添加以下接口：

```
namespace WebApiAppWithControllers;

public interface IWeatherForecastService
{
    IEnumerable<WeatherForecast> GetFiveDayForecast();
}
```

然后，我们可以将实现此接口的类添加到同一文件中：

```
public class WeatherForecastService : IWeatherForecastService
{
    private static readonly string[] Summaries = new[]
    {
        "Freezing",
        "Bracing",
        "Chilly",
        "Cool",
        "Mild",
        "Warm",
        "Balmy",
        "Hot",
        "Sweltering",
        "Scorching"
    };

    public IEnumerable<WeatherForecast> GetFiveDayForecast()
    {
        return Enumerable.Range(1, 5).Select(index => new WeatherForecast
        {
            Date = DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
            TemperatureC = Random.Shared.Next(-20, 55),
            Summary = Summaries[Random.Shared.Next(Summaries.Length)]
        })
        .ToArray();
    }
}
```

本质上，我们创建了一个单独的类，它执行控制器过去所做的相同工作。现在，我们可以在依赖注入容器中注册此类。为此，我们只需在 Program.cs 文件中 builder 变量调用 Build 方法之前的任何位置添加以下行：

```
builder.Services.AddTransient<IWeatherForecastService, WeatherForecastService>();
```

这告诉底层框架，如果任何未直接从代码引用的文件（例如控制器）的构造函数中传入了 IWeatherForecastService 类型的参数，它将自动解析为 WeatherForecastService 类的新实例。

由于我们使用了 AddTransient，因此每个请求都会有此类的新实例。但是，如果我们希望在整个应用程序中使用 WeatherForecastService 类的同一实例，可以改用 AddSingleton。

在 Program.cs 文件中，我们还可以配置日志记录以输出到控制台。为此，我们将在调用 Build 方法之前添加以下两行：

```
builder.Logging.ClearProviders();
builder.Logging.AddConsole();
```

现在，我们将对控制器进行更改，使其如下所示：

```
using Microsoft.AspNetCore.Mvc;

namespace WebApiAppWithControllers.Controllers;

[ApiController]
[Route("[controller]")]
public class WeatherForecastController : ControllerBase
{
    private readonly IWeatherForecastService _weatherForecastService;

    private readonly ILogger<WeatherForecastController> _logger;

    public WeatherForecastController(
        ILogger<WeatherForecastController> logger,
        IWeatherForecastService weatherForecastService)
    {
        _logger = logger;
        _weatherForecastService = weatherForecastService;
    }
}
```

然后我们将添加以下方法，它将替换我们之前拥有的方法：

```
[HttpGet(Name = "GetWeatherForecast")]
public IActionResult Get()
{
    _logger.LogInformation("Obtaining 5-day weather forecast.");
    try
    {
        var forecast = _weatherForecastService.GetFiveDayForecast();
        return Ok(forecast);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error obtaining weather forecast.");
        throw;
    }
}
```

HttpGet 特性表示当客户端提交 GET HTTP 请求时会调用此方法。由于此方法未指定路径，因此在使用控制器的基路径时将触发该方法。

此方法依赖于注入到构造函数中的 IWeatherForecastService 实现。但您也可以将依赖注入应用到单个方法中。ASP.NET Core 7 版本会隐式执行此操作。要测试此功能，可以添加以下方法：

```
[HttpGet("injected-service")]
public IActionResult GetFromService(
    IWeatherForecastService weatherForecastService)
{
    _logger.LogInformation("Obtaining 5-day weather forecast.");
    try
    {
        var forecast = weatherForecastService.GetFiveDayForecast();
        return Ok(forecast);
    }
}
```

