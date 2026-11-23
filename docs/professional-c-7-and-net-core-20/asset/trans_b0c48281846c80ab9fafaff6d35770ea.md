

要了解如何使用 ResourceManager 类加载资源文件，请创建一个控制台应用(.NET Core)并将其命名为 ResourcesDemo。本示例使用以下命名空间：

- System
- System.Globalization
- System.Reflection
- System.Resources

创建一个 Resources 文件夹，并向该文件夹添加 Messages.resx 文件。Messages.resx 文件中填充了英语(美国)内容的键和值——例如，键 GoodMorning 和值 Good Morning。这将是默认语言。您可以使用命名约定向资源文件添加区域性来添加其他语言资源文件，例如，Messages.de.resx 用于德语，Messages.de-AT.resx 用于奥地利变体。

要访问嵌入的资源，请使用 System.Resources 命名空间中的 ResourceManager 类和 System.Resources.ResourceManager NuGet 包。在实例化 ResourceManager 时，构造函数的一个重载需要资源名称和程序集。应用程序的命名空间是 ResourcesDemo；资源文件位于 Resources 文件夹中，该文件夹定义子命名空间 Resources，且文件名为 Messages.resx。这定义了名称 ResourcesDemo.Resources.Messages。您可以使用从 Main 方法传递的 Program 类型的 GetTypeInfo 方法来检索资源的程序集。传递资源实例后，ResourceManager 的 GetString 方法返回资源文件中传递的键的值。向 GetString 方法参数传递区域性时，会在 de-AT 资源文件中查找资源。如果未在那里找到，则采用 de 的中性语言，即 de 资源文件。如果仍未在那里找到，则不带区域性命名的默认资源文件将成功返回该值（代码文件：ResourcesDemo/Program.cs）：

```csharp
var resources = new ResourceManager("ResourcesDemo.Resources.Messages",
    typeof(Program).GetTypeInfo().Assembly);
string goodMorning = resources.GetString("GoodMorning",
    new CultureInfo("de-AT"));
Console.WriteLine(goodMorning);
```

ResourceManager 构造函数的另一个重载只需要类的类型。此 ResourceManager 会查找名为 Program.resx 的资源文件：

```csharp
var programResources = new ResourceManager(typeof(Program));
Console.WriteLine(programResources.GetString("Resource1"));
```

### System.Resources 命名空间

在进入下一个主题之前，本节回顾了 System.Resources 命名空间中处理资源的类：

- ResourceManager—可用于从程序集或资源文件中获取当前区域性的资源。使用 ResourceManager，还可以为某个区域性获取 ResourceSet。
- ResourceSet—表示某个区域性的资源。创建 ResourceSet 实例时，它会枚举实现 IResourceReader 接口的类，并将所有资源存储在 Hashtable 中。
- IResourceReader—由 ResourceSet 用于枚举资源。ResourceReader 类实现此接口。
- ResourceWriter—用于创建资源文件。ResourceWriter 实现 IResourceWriter 接口。

## 使用 ASP.NET Core 进行本地化

> 注意 要将本地化与 ASP.NET Core 一起使用，您需要了解本章中讨论的区域性和资源以及创建 ASP.NET Core 应用程序。如果您之前未使用 .NET Core 创建过 ASP.NET Core Web 应用程序，则在继续本章的这一部分之前，应先阅读第 30 章“ASP.NET Core”。

对于 ASP.NET Core Web 应用程序的本地化，您可以使用 CultureInfo 类和资源，就像本章前面所见的那样，但还有一些需要解决的额外问题。为整个应用程序设置区域性无法满足常规需求，因为用户来自不同的区域性。因此，有必要对每个发送到服务器的请求设置区域性。

如何了解用户的区域性？有不同的选项。浏览器会在每个请求的 HTTP 标头中发送首选语言。浏览器的这些信息可能来自浏览器设置，也可能来自浏览器本身检查已安装语言时的结果。另一个选项是定义 URL 参数或为不同语言使用不同的域名。在某些场景中，您可以使用不同的域名，例如，www.cnninovation.com 用于网站的英文版本，www.cnninovation.de 用于德文版本。但是 www.cnninovation.ch 呢？这应该同时提供德语、法语，可能还有意大利语。URL 参数（例如 www.cnninovation.com/culture=de）在此处可能有所帮助。使用 www.cnninovation.com/de 通过定义特定路由，其工作方式类似于 URL 参数。另一个选项是允许用户选择语言，并定义 cookie 以记住此选项。

ASP.NET Core 原生支持所有这些场景。

### 注册本地化服务

要开始查看此功能的实际效果，请使用空 ASP.NET Core 项目模板创建一个新的 ASP.NET Core Web 应用程序。此示例项目使用以下依赖项和命名空间：

- Dependency
- Microsoft.AspNetCore.All
- Namespaces
- Microsoft.AspNetCore
- Microsoft.AspNetCore.Builder
- Microsoft.AspNetCore.Hosting
- Microsoft.AspNetCore.Http
- Microsoft.AspNetCore.Localization
- Microsoft.Extensions.DependencyInjection
- Microsoft.Extensions.Localization
- System
- System.Globalization
- System.Text.Encodings.Web

在 Startup 类中，您需要调用 AddLocalization 扩展方法来注册本地化服务（代码文件：WebApplicationSample/Startup.cs）：

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddLocalization(options => options.ResourcesPath =
        "CustomResources");
}
```

AddLocalization 方法为 IStringLocalizerFactory 和 IStringLocalizer 接口注册服务。使用注册代码时，类型 ResourceManagerStringLocalizerFactory 注册为单例，StringLocalizer 注册为瞬时生存期。类 ResourceManagerStringLocalizerFactory 是 ResourceManagerStringLocalizer 的工厂。该类反过来使用前面所示的 ResourceManager 类从资源文件中检索字符串。

### 注入本地化服务

将本地化添加到服务集合后，您可以在 Startup 类的 Configure 方法中请求本地化。UseRequestLocalization 方法定义了一个重载，您可以在其中传递 RequestLocalizationOptions。RequestLocalizationOptions 使您能够自定义应支持哪些区域性并设置默认区域性。此处，DefaultRequestCulture 设置为 en-US。RequestCulture 类只是围绕用于格式设置的区域性（可通过 Culture 属性访问）和用于资源的区域性（UICulture 属性）的一个小型包装器。示例代码为 SupportedCultures 和 SupportedUICultures 接受 en-US、de-AT 和 de 区域性（代码文件：WebApplicationSample/Startup.cs）：

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
    IStringLocalizer<Startup> as)
{
    //...
    // supportedCultures = new[]
    {
        new CultureInfo("en-US"),
        new CultureInfo("en"),
        new CultureInfo("de-AT"),
        new CultureInfo("de")
    };
    var options = new RequestLocalizationOptions
    {
        DefaultRequestCulture = new RequestCulture(new CultureInfo("en-US")),
        SupportedCultures = supportedCultures,
        SupportedUICultures = supportedCultures
    };
    app.UseRequestLocalization(options);
    //...
}
```

使用 RequestLocalizationOptions 设置时，还会设置 RequestCultureProvider 属性。默认情况下，配置了三个提供程序：QueryStringRequestCultureProvider、CookieRequestCultureProvider 和 AcceptLanguageHeaderRequestCultureProvider。

