
依赖注入将服务契约与服务实现分离。无需了解具体实现即可使用服务——只需要一个契约。这允许在单一位置替换服务（例如日志记录），适用于所有使用该服务的地方。

让我们通过创建自定义服务来更详细地了解依赖注入。

## 定义服务

首先，声明示例服务的契约。通过接口定义契约，使您能够将服务实现与其使用分离——例如，为单元测试使用不同的实现（代码文件 WebSampleApp/Services/ISampleService.cs）：

```csharp
public interface ISampleService
{
    IEnumerable<string> GetSampleStrings();
}
```

您使用类 DefaultSampleService 实现接口 ISampleService（代码文件 WebSampleApp/Services/DefaultSampleService.cs）：

```csharp
public class DefaultSampleService : ISampleService
{
    private List<string> _strings = new List<string> { "one", "two", "three" };
    public IEnumerable<string> GetSampleStrings() => _strings;
}
```

## 注册服务

使用 AddTransient 方法（这是定义在程序集 Microsoft.Extensions.DependencyInjection.Abstractions、命名空间 Microsoft.Extensions.DependencyInjection 中的 IServiceCollection 扩展方法），将类型 DefaultSampleService 映射到 ISampleService。当您使用 ISampleService 接口时，将实例化 DefaultSampleService 类型（代码文件 WebSampleApp/Startup.cs）：

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddTransient<ISampleService, DefaultSampleService>();
    //...
}
```

内置依赖注入服务定义了多个生存期选项。使用 AddTransient 方法，每次注入服务时都会重新实例化该服务。

使用 AddSingleton 方法，服务仅实例化一次。每次注入都使用同一个实例：

services.AddSingleton<ISampleService, DefaultSampleService>();

AddInstance 方法要求您实例化服务并将实例传递给此方法。这样您就定义了服务的生存期：

```csharp
var sampleService = new DefaultSampleService();
services.AddInstance<ISampleService>(sampleService);
```

第四个选项中，服务的生存期基于当前上下文。在 ASP.NET MVC 中，当前上下文基于 HTTP 请求。只要为同一请求调用操作，不同注入都会使用相同的上下文。对于新请求，将创建新实例。要定义基于上下文的生存期，AddScoped 方法将服务契约映射到服务：

services.AddScoped<ISampleService>();

## 注入服务

服务注册后，即可将其注入。在 Controllers 目录中创建了一个名为 HomeController 的控制器类型。内置依赖注入框架使用构造函数注入；因此，定义了一个接收 ISampleService 接口的构造函数。Index 方法接收 HttpContext，并可使用它来读取请求信息。在实现中，使用 ISampleService 从服务获取字符串。控制器在字符串周围添加一些 HTML 装饰并设置状态代码（代码文件 NetSampleApp/Controllers/HomeController.cs）：

```csharp
public class HomeController
{
    private readonly ISampleService _service;
    public HomeController(ISampleService service) =>
        _service = service;

    public async Task Index(HttpContext context)
    {
        var sb = new StringBuilder();
        sb.Append("<ul>");
        sb.Append(string.Join(string.Empty,
            service.GetSampleStrings().Select(s => s.Li()).ToArray()));
        sb.Append("</ul>");
        context.Response.StatusCode = 200;
        await context.Response.WriteAsync(sb.ToString());
    }
}
```

> 注意 此示例控制器直接返回 HTML 代码。最好将功能与用户界面分离，并从另一个类（视图）中创建 HTML 代码。为了实现这种分离，最好使用框架：ASP.NET MVC。本框架在第 31 章中介绍。

## 调用控制器

要通过依赖注入实例化控制器，需将 HomeController 类注册到 IServiceCollection services。这次您不使用接口；因此，只需使用 AddTransient 方法调用服务类型的具体实现（代码文件 WebSampleApp/Startup.cs）：

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddTransient<ISampleService, DefaultSampleService>();
    services.AddTransient<HomeController>();
    //...
}
```

包含路由信息的 Configure 方法现已更改，以添加对 /Home 路径的映射。如果该表达式返回 true，则通过对已注册的应用程序服务调用 GetService 方法来通过依赖注入实例化 HomeController。IApplicationBuilder 接口定义了一个 ApplicationServices 属性，该属性返回实现 IServiceProvider 的对象。在此，您可以访问所有已注册的服务。使用此控制器，通过传递 HttpContext 来调用 Index 方法：

```csharp
public void Configure(IApplicationBuilder app, ILoggerFactory loggerFactory)
{
    //...
    app.Map("/Home", homeApp =>
    {
        homeApp.Run(async (context) =>
        {
            HomeController controller =
                homeApp.ApplicationServices.GetService<HomeController>();
            await controller.Index(context);
        });
    });
    //...
}
```

图 30-12 显示了使用指向主页地址的 URL 运行应用程序时无序列表的输出。

![](img/f39ef1cbdb002552be11a83e02969baf_1021_0.png)

图 30-12

## 简单路由

前面的代码示例中使用了 Map 方法——这是 IApplicationBuilder 接口的一个扩展方法，用于创建简单路由。Map 方法为 ASP.NET Core 提供了简单的路由功能。定义每个映射时，ASP.NET Core 都会指定一个基于 URL 路径以 Run 方法结束的新中间件管道。

如果收到请求且 Map 的路径匹配成功，则分配给 Action 参数的方法定义了请求处于活动状态的其余管道。代码块实现中的 Run 方法指定了管道的最后一步。

以下代码片段定义了对 /Home 路径的映射，并在收到请求时运行 HomeController 的 Invoke 方法（代码文件 WebSampleApp/Startup.cs）：

```csharp
public void Configure(IApplicationBuilder app, ILoggerFactory loggerFactory)
{
    //...
    app.Map("/Home", homeApp =>
    {
        homeApp.Run(async context =>
        {
            HomeController controller =
                app.ApplicationServices.GetService<HomeController>();
            await controller.Index(context);
        });
    });
    //...
}
```

除了使用 Map 方法，还可以使用 MapWhen。使用以下代码片段，当路径包含字符串 hello 时，MapWhen 管理的映射适用。hello 是否位于开头或结尾，或是否带前缀或后缀均无所谓（代码文件 WebSampleApp/Startup.cs）：

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
    //...
    app.MapWhen(context => context.Request.Path.Value.Contains("hello"),
        helloApp =>
        {
            helloApp.Run(async context =>
            {
                await context.Response.WriteAsync("hello in the path.");
            });
        });
    //...
}
```

除了仅使用路径，还可以访问 HttpContext 的任何其他信息，例如客户端的主机信息（context.Request.Host）或经过身份验证的用户（context.User.Identity.IsAuthenticated）。

## 创建自定义中间件

ASP.NET Core 使创建在调用 Run 方法之前调用的模块变得容易。这可用于添加标头信息、验证令牌、构建缓存、创建日志跟踪等等。一个中间件模块接在另一个之后，直到所有连接的中间件类型都已被调用。

您可以使用 Visual Studio 项目模板“中间件类”创建中间件类。使用此中间件类型，您可以创建一个接收下一个中间件类型引用的构造函数。RequestDelegate 是一个委托，它接收 HttpContext 作为参数并返回 Task。这正是 Invoke 方法的签名。在此方法中，您可以访问请求和响应信息。类型 HeaderMiddleware 向 HttpContext 的响应添加一个示例标头。作为最后一个操作，Invoke 方法调用下一个中间件模块（代码文件 WebSampleApp/Middleware/HeaderMiddleware.cs）：

```csharp
public class HeaderMiddleware
{
   private readonly RequestDelegate _next;
   public HeaderMiddleware(RequestDelegate next) =>
      _next = next;
   public Task Invoke(HttpContext httpContext)
   {
      httpContext.Response.Headers.Add("sampleheader",
         new[] { "addHeaderMiddleware" });
      return _next(httpContext);
   }
}
```

为了方便配置中间件类型，扩展方法 UseHeaderMiddleware 扩展了 IApplicationBuilder 接口，在其中调用 UseMiddleware 方法：

```csharp
public static class HeaderMiddlewareExtensions
{
   public static IApplicationBuilder UseHeaderMiddleware(
      this IApplicationBuilder builder) =>
      builder.UseMiddleware<HeaderMiddleware>();
}
```

现在，Startup 类和 Configure 方法的任务是配置所有中间件类型。扩展方法已准备好供调用（代码文件 WebSampleApp/Startup.cs）：

```csharp
public void Configure(IApplicationBuilder app, ILoggerFactory loggerFactory)
{
   //...
   app.UseHeaderMiddleware();
   //...
}
```

运行应用程序时，您可以看到返回到客户端的标头（使用浏览器的开发者工具），并且无论使用之前创建的哪个链接，标题都会出现在每个页面上（参见图 30-13）。
