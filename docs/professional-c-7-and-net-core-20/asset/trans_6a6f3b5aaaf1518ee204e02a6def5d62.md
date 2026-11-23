

```
public string Settings4 { get; set; }
}

public class AppSettings
{
    public string Settings2 { get; set; }
    public string Settings3 { get; set; }
    public SubSettings1 SubSettings1 { get; set; }
}
```

用于映射自定义配置类型的自定义类，是通过调用泛型 Get 方法并将 AppSettings 类作为泛型参数传递来填充的。

```
public async Task ShowApplicationSettingsStronglyTyped(HttpContext context)
{
    AppSettings settings = _configuration.GetSection("AppSettings")
        .Get<AppSettings>()!;
    await context.Response.WriteAsync($"Setting 2: {settings.Settings2}, *" +
    $"settings: {settings.Settings3}, " +
    $"settings: {settings.SubSettings1.Settings4}.Div()");
}
```

为运行应用程序并调用 ConfigurationSample 类的不同成员，MapWhen 定义了一个到 /Configuration 链接的映射，并将剩余路径传递给 remainingPath 变量。根据剩余部分，会调用 ConfigurationSample 类的不同方法（代码文件 WebSampleApp/Startup.cs）：

```
PathString remainingPath;
// MapWhen continues with lambda following in next parameter
app.MapWhen(context =>
    context.Request.Path.StartsWithSegments("/Configuration", out remainingPath),
    configurationApp =>
    {
        configurationApp.Run(async context =>
        {
            var configSample = app.ApplicationServices
                .GetService<ConfigurationSamples>();
            if (remainingPath.StartsWithSegments("/appsettings"))
            {
                await configSample.ShowApplicationSettingsAsync(context);
            }
            else if (remainingPath.StartsWithSegments("/colons"))
            {
                await configSample.ShowApplicationSettingsUsingColonsAsync(context);
            }
            else if (remainingPath.StartsWithSegments("/database"))
            {
                await configSample.ShowConnectionStringSettingsAsync(context);
            }
            else if (remainingPath.StartsWithSegments("/stronglytyped"))
            {
                await configSample.ShowApplicationSettingsStronglyTyped(context);
            }
        });
    });
```

## 更改配置提供程序

你已经看到，默认主机生成器配置了五个配置提供程序。这些提供程序的顺序很重要。如果同一个键多次指定了不同的值，则返回最后配置的值。例如，当你从命令行传递值时，会使用这些值，而不是 JSON 文件中配置的值。使用 .NET Core 控制台应用程序创建完整的自定义配置，并向此应用程序添加以下 NuGet 包：

```
Microsoft.Extensions.Configuration
Microsoft.Extensions.Configuration.CommandLine
Microsoft.Extensions.Configuration.EnvironmentVariables
Microsoft.Extensions.Configuration.Json
```

控制台应用程序的配置是使用 ConfigurationBuilder 完成的。ConfigurationBuilder 类实现了 IConfigurationBuilder 接口。对于此接口，在 NuGet 包 Microsoft.Extensions.Configuration.* 中定义了各种扩展方法。SetupConfiguration 方法为 JSON、环境变量和命令行添加提供程序（代码文件 CustomConfiguration/Program.cs）：

```
static void SetupConfiguration(string[] args)
{
    var builder = new ConfigurationBuilder()
        .SetBasePath(Directory.GetCurrentDirectory())
        .AddJsonFile("appsettings.json")
        .AddEnvironmentVariables()
        .AddCommandLine(args);

    Configuration = builder.Build();
}
public static IConfigurationRoot Configuration { get; private set; }
```

配置是使用 GetSection 方法和 IConfiguration 接口的索引器读取的，如前面各节所讨论：

```
private static void ReadConfiguration()
{
    string val1 = Configuration.GetSection("section1")["key1"];
    Console.WriteLine(val1);
    string val2 = Configuration.GetSection("section1")["key2"];
    Console.WriteLine(val2);
}
```

JSON 配置文件定义了这些设置（配置文件 CustomConfiguration/appsettings.json）：

```
{
    "section1": {
    "key1": "value 1",
    "key2": "value 2"
    }
}
```

因为环境变量和命令行提供程序是在 JSON 提供程序之后添加的，所以这些提供程序定义的设置会覆盖其他设置。当你使用 dotnet 命令的命令行时，应用程序的参数在 -- 之后指定，以将应用程序的参数与 dotnet 命令的参数分开。层次结构配置部分用冒号分隔：

```
> dotnet run -- section1:key1="settings from command line"
```

命令行参数和环境变量可以在 Visual Studio 的调试设置中配置，如图 30-14 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_1029_0.png)

### 图 30-14

调试设置写入到文件 LaunchSettings.json：

```
{
  "profiles": {
    "CustomConfiguration": {
      "commandName": "Project",
      "commandlineArgs": "",
      "environmentVariables": {
        "section1:key2": "app argument",
        "section1:key1": "env variable"
      }
    }
  }
}
```

使用 ASP.NET Core Web 应用程序，你可以定义配置提供程序，如前面使用控制台应用程序时所见。但是，ASP.NET Core 2 提供了一种更简单的方法，即使用 IWebHostBuilder 的扩展方法（例如 ConfigureAppConfiguration 方法）来添加额外配置。以下代码片段使用 AddXmlFile 扩展方法添加 XML 文件 appsettings.xml。当文件不存在时不应发生运行时异常，因此该文件标记为可选（代码文件 WebSampleApp/Program.cs）：

```
public static IWebHost BuildWebHost(string[] args) =>
    WebHost.CreateDefaultBuilder(args)
        .UseStartup<Startup>()
        .ConfigureAppConfiguration(configure =>
        {
            configure.AddXmlFile("appsettings.xml", optional: true);
        })
        .Build();
```

## 基于环境的不同配置

在不同环境下运行 Web 应用程序时（例如开发、测试和生产环境），你可能还会使用暂存服务器，因为很可能使用了一些不同的配置。你不希望将测试数据添加到生产数据库中。对于应该不同的配置值，可以使用不同的配置文件。

WebHost 的默认生成器添加了两个 JSON 配置文件，appsettings.json 和 appsettings.{env.EnvironmentName}.json。第二个文件配置为可选，就像上一节中的 XML 文件配置一样。环境名称根据调试和发布生成以不同方式配置。

你可以通过在 Visual Studio 项目属性中设置名为 ASPNETCORE_ENVIRONMENT 的环境变量来配置环境，如图 30-15 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_1030_0.png)

### 图 30-15

要以编程方式验证托管环境，为 IHostingEnvironment 接口定义了扩展方法，例如 IsDevelopment、IsStaging 和 IsProduction。你可以使用这些方法，或者要测试任何环境名称，可以将验证字符串传递给 IsEnvironment：

```
if (env.IsDevelopment())
{
    //...
}
```

## 摘要

在本章中，你探索了 ASP.NET Core 和 Web 应用程序的基础。你已经看到来自浏览器的请求以及在读取请求信息后返回简单响应。你已经看到带有依赖注入和服务的 ASP.NET Core 基础，并且已经看到使用依赖注入的具体实现，例如会话状态。你还看到配置信息可以以不同方式存储，例如针对开发和生产等不同环境的 JSON 配置。

下一章展示了如何使用本章讨论的基础的 ASP.NET Core MVC 来创建 Web 应用程序。

