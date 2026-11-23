

示例代码使用之前使用过的 GreetingService，并进行了修改以传递选项。服务所需的配置值通过类 GreetingServiceOptions 定义。示例代码需要一个带有 From 属性的字符串参数（代码文件 DIWithOptions/GreetingServiceOptions.cs）：

```csharp
public class GreetingServiceOptions
{
    public string From { get; set; }
}
```

服务的选项可以通过指定带有 IOptions<T> 参数的构造函数来传递。之前定义的类 GreetingServiceOptions 是与 IOptions 一起使用的泛型类型。传递给构造函数的值用于初始化字段 _from（代码文件 DIWithOptions/GreetingService.cs）：

```csharp
public class GreetingService : IGreetingService
{
    public GreetingService(IOptions<GreetingServiceOptions> options) =>
        _from = options.Value.From;

    private readonly string _from;

    public string Greet(string name) => $"Hello, {name}! Greetings from {_from}";
}
```

> NOTE IOptions 接口和与选项一起使用的服务在 NuGet 包 Microsoft.Extensions.Options 中实现。

为了方便将服务注册到 DI 容器，定义了扩展方法 AddGreetingService。该方法扩展了 IServiceCollection 接口，并允许通过委托传递 GreetingServiceOptions。在实现中，使用 Configure 方法来指定与 IOptions 接口一起的配置。Configure 方法是 Microsoft.Extensions.Options NuGet 包中 IServiceCollection 的扩展方法（代码文件 DIWithOptions/GreetingServiceExtensions.cs）：

```csharp
public static class GreetingServiceExtensions
{
    public static IServiceCollection AddGreetingService(
        this IServiceCollection collection,
        Action<GreetingServiceOptions> setupAction)
    {
        if (collection == null)
            throw new ArgumentNullException(nameof(collection));
        if (setupAction == null)
            throw new ArgumentNullException(nameof(setupAction));

        collection.Configure(setupAction);

        return collection.AddTransient<IGreetingService, GreetingService>();
    }
}
```

使用构造函数注入的 GreetingService 的 HomeController 不需要任何更改（代码文件 DIWithOptions/HomeController.cs）：

```csharp
public class HomeController
{
    private readonly IGreetingService _greetingService;

    public HomeController(IGreetingService greetingService)
    {
        _greetingService = greetingService;
    }

    public string Hello(string name) => _greetingService.Greet(name);
}
```

现在可以使用辅助方法 AddGreetingService 注册服务。这里通过传递所需选项来配置 GreetingService。还需要一个实现 IOptions 接口的服务。这里也可以使用扩展方法：AddOptions。该方法添加多个接口，并将其映射到与选项一起使用的实现（代码文件 DIWithOptions/Program.cs）：

```csharp
static IServiceProvider RegisterServices()
{
    var services = new ServiceCollection();
    services.AddOptions();
    services.AddGreetingService(options =>
    {
        options.From = "Christian";
    });
    services.AddTransient<HomeController>();
    return services.BuildServiceProvider();
}
```

现在可以像之前一样使用服务。HomeController 从容器中获取，并且在使用 IGreetingService 的 HomeController 中使用构造函数注入：

```csharp
static void Main()
{
    using (var container = RegisterServices())
    {
        var controller = container.GetService<HomeController>();
        string result = controller.Hello("Katharina");
        Console.WriteLine(result);
    }
}
```

运行应用程序时，现在使用了选项：
Hello, Katharina! Greetings from Christian

## 使用配置文件

如前一节所示的选项也可以在服务需要从配置文件配置时使用。但是，有一种更直接的方法：可以将 .NET 配置功能与选项的扩展结合使用。可以使用 NuGet 包 Microsoft.Extensions.Options.ConfigurationExtensions 将配置扩展到选项中。

示例 DIWithConfiguration 使用以下 NuGet 包和命名空间：

- 包：
  - Microsoft.Extensions.Configuration
  - Microsoft.Extensions.Configuration.Json
  - Microsoft.Extensions.DependencyInjection
  - Microsoft.Extensions.Options
  - Microsoft.Extensions.Options.ConfigurationExtensions

### 命名空间

- System
- Microsoft.Extensions.Configuration
- Microsoft.Extensions.DependencyInjection
- Microsoft.Extensions.Options

示例代码基于上一节的示例，但现在选项已扩展配置。GreetingService 类不需要更改；它仍然使用 IOptions 接口进行初始化。更改的是 AddGreetingService 扩展方法，该方法使使用服务更加容易。此方法的第二个参数现在是 IConfiguration 类型，用于接收配置值。config 参数用于将其传递给名为 GreetingServiceOptions 的 Configure 扩展方法，这与之前使用的不同；该方法定义在 NuGet 包 Microsoft.Extensions.Options.ConfigurationExtensions 中（代码文件 DIWithConfiguration/GreetingServiceExtensions.cs）：

```csharp
public static class GreetingServiceExtensions
{
    public static IServiceCollection AddGreetingService(
        this IServiceCollection collection, IConfiguration config)
    {
        if (collection == null)
            throw new ArgumentNullException(nameof(collection));
        if (config == null) throw new ArgumentNullException(nameof(config));
        collection.Configure<GreetingServiceOptions>(config);
        return collection.AddTransient<IGreetingService, GreetingService>();
    }
}
```

配置可以从环境变量、程序参数以及不同格式的文件（如 XML、INI 和 JSON 文件）中读取。这里，使用读取 JSON 配置的提供程序来添加 NuGet 包 Microsoft.Extensions.Configuration 和 Microsoft.Extensions.Json。在方法 DefineConfiguration 中，首先创建一个 ConfigurationBuilder，然后使用流式 API 配置可读取 JSON 文件的目录的基路径，并配置 JSON 文件本身。使用文件 appsettings.json 读取配置。在设置 ConfigurationBuilder 之后，调用 Build 方法返回一个实现 IConfiguration 的对象，可以在其中访问配置值（代码文件 DIWithConfiguration/Program.cs）：

```csharp
static void DefineConfiguration()
{
    IConfigurationBuilder configBuilder = new ConfigurationBuilder()
        .SetBasePath(Directory.GetCurrentDirectory())
        .AddJsonFile("appsettings.json");
    Configuration = configBuilder.Build();
}

public static IConfiguration Configuration { get; set; }
```

配置文件指定了 GreetingService 配置的 From 设置（配置文件 DIWithConfiguration/appsettings.json）：

```json
{
    "GreetingService": {
        "From": "Matthias"
    }
}
```

> NOTE 有关 .NET Configuration 的更多信息，请参阅第 30 章“ASP.NET Core”。

ServiceCollection 的配置与之前一样。还需要指定 IOptions 接口。不同之处在于，新版本的 AddGreetingService 扩展方法传递 IConfiguration 值。可以通过访问之前定义的 Configuration 属性来完成此操作，以读取 GreetingService 节，该节传递包含此节的值（代码文件 DIWithConfiguration/Program.cs）：

```csharp
static ServiceProvider RegisterServices()
{
    var services = new ServiceCollection();
    services.AddOptions();
    services.Configure<GreetingServiceOptions>(Configuration.GetSection("GreetingService"));
    services.AddGreetingService(Configuration);
    services.AddTransient<HomeController>();
    return services.BuildServiceProvider();
}
```

在注册服务之前，需要指定配置。如所示，在 Main 方法中执行此操作。运行应用程序时，其行为与之前一样，但配置来自文件：

```csharp
static void Main()
{
    DefineConfiguration();
    var container = RegisterServices();
    var controller = container.GetService<HomeController>();
    string result = controller.Hello("Katharina");
    Console.WriteLine(result);
}
```

## 创建平台独立性

依赖注入也可以用于从平台独立库中使用平台特定功能。例如，可以创建一个 .NET Standard 库，供 WPF、UWP 和 Xamarin 应用程序使用，并且它会调用平台特定的 API。调用 Web API 可以使其完全平台独立。执行诸如打开消息对话框之类的简单操作是平台特定的。

> NOTE 有关 MVVM 模式的更多信息，请参阅第 34 章“带 XAML 应用的模式”。UWP 应用程序编程在第 33 至 36 章中有详细介绍，Xamarin 应用程序编程在第 37 章“Xamarin Forms”中介绍。

下一个示例解决方案 PlatformIndependenceSample 包含以下表中的项目。

