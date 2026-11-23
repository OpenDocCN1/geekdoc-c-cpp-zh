

## 文化提供程序

让我们深入了解这些文化提供程序的更多细节。QueryStringRequestCultureProvider 使用查询字符串来检索文化。默认情况下，此提供程序使用查询参数 culture 和 ui-culture，如以下 URL 所示：

http://localhost:5000/?culture=de&ui-culture=en-US
http://localhost:5000/?culture=de&ui-culture=en-US

你也可以通过设置 QueryStringRequestCultureProvider 的 QueryStringKey 和 UIQueryStringKey 属性来更改查询参数。

CookieRequestCultureProvider 定义名为 ASP.NET_CULTURE 的 cookie（可使用 CookieName 属性设置）。从 cookie 中检索的值用于设置文化。要创建 cookie 并将其发送到客户端，可以使用静态方法 MakeCookieValue 从 RequestCulture 创建 cookie 并将其发送到客户端。CookieRequestCultureProvider 使用静态方法 ParseCookieValue 来获取 RequestCulture。

使用第三种文化设置选项，可以使用浏览器发送的 HTTP 标头信息。浏览器发送的 HTTP 标头如下所示：

```
Accept-Language: en-us, de-at;q=0.8, it;q=0.7
```

AcceptLanguageHeaderRequestCultureProvider 使用此信息来设置文化。你可以使用最多三个语言值，按质量值定义的顺序，与支持的文化查找第一个匹配项。

以下代码片段现在使用请求文化来生成 HTML 输出。首先，使用 IRequestCultureFeature 接口访问请求的文化。实现 IRequestCultureFeature 接口的 RequestCultureFeature 使用与文化设置匹配的第一个文化提供程序。如果 URL 定义的查询字符串与文化参数匹配，则使用 QueryStringRequestCultureProvider 来返回请求的文化。如果 URL 不匹配，但收到名为 ASP.NET_CULTURE 的 cookie，则使用 CookieRequestCultureProvider，否则使用 AcceptLanguageRequestCultureProvider。使用的结果文化通过返回的 RequestCulture 的属性写入响应流。然后，在下一个示例中讨论了今天的日期（代码文件 WebApp/Startup.cs）。

```
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
    IStringLocalizer<Startup> sr)
{
    //...
    app.Run(async context =>
    {
        IRequestCultureFeature requestCultureFeature =
            context.Features.Get<IRequestCultureFeature>();
        RequestCulture requestCulture = requestCultureFeature.RequestCulture;
        await context.Response.WriteAsync(
            $"<h1>Sample Localization</h1>");
        await context.Response.WriteAsync(
            $"<div>{requestCulture.UICulture}</div>");
        await context.Response.WriteAsync(
            $"<div>{today:D}</div>");
    });
}
```

## 从 ASP.NET Core 使用资源

如你在本章的资源部分所见，资源文件可以与 ASP.NET Core 一起使用。示例项目添加了 CustomResources 文件夹和其中的 Startup.resx 文件。资源的本地化版本通过 Startup.de.resx 和 Startup.de-AT.resx 提供。

资源所在的文件夹名称是在注入本地化服务时使用选项定义的（代码文件 WebApplicationSample/Startup.cs）：

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddLocalization(options => options.ResourcesPath = "CustomResources");
}
```

通过依赖注入，IStringLocalizer<Startup> 作为 Configure 方法的参数注入。泛型类型 Startup 参数用于在资源目录中查找同名资源文件；这与 Startup.resx 匹配。

```
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
    IStringLocalizer<Startup> sr)
{
    //...
}
```

> 注意 有关依赖注入的更多信息，请参阅第 20 章，“依赖注入。”

以下代码片段使用类型为 IStringLocalizer<Startup> 的 sr 变量，通过索引器和 GetString 方法访问名为 message1 的资源。资源 message2 使用字符串格式占位符，这些占位符通过 GetString 方法的重载注入，该重载可以传递任意数量的参数：

```
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
    IStringLocalizer<Startup> sr)
{
    //...
    app.Run(async context =>
    {
        //...
        await context.Response.WriteAsync(
            $"<div>HtmlEncoder.Default.Encode(sr["message1"])</div>");
        await context.Response.WriteAsync(
            $"<div>HtmlEncoder.Default.Encode(sr.GetString("message1"))</div>");
        await context.Response.WriteAsync(
            $"<div>HtmlEncoder.Default.Encode(sr.GetString("message2",
                requestCulture.Culture, requestCulture.UICulture))</div>");
    });
}
```

> 注意 使用示例代码时，HtmlEncoder 用于在将资源传递给 HttpResponse 的 WriteAsync 方法之前更改其输出。使用此编码器，资源值将转换为 HTML 格式，以正确显示特殊字符，例如德语 ä 和 ü。使用 HTML 编码时，这些字符将转换为 HTML 格式 &auml; 和 &uuml;。

message1 的资源是一个简单字符串；message2 的资源使用字符串格式占位符定义：
使用文化 {0} 和 UI 文化 {1}

> 注意 在资源中使用格式化字符串时，此情况下不能使用带插值字符串的新语法。插值字符串中占位符所用的变量或表达式无法从资源中获取。

运行 Web 应用程序会生成图 27-7 所示的视图。

![](img/f39ef1cbdb002552be11a83e02969baf_922_0.png)

图 27-7

将 ?culture=de-AT 添加到 URL 请求（使用 QueryStringRequestCultureProvider），你可以看到如图 27-8 所示的输出。当你通过 URL 请求传递不受支持的文化时，可以看到默认文化的输出。

![](img/f39ef1cbdb002552be11a83e02969baf_922_1.png)

图 27-8

## 使用控制器和视图进行本地化

使用 ASP.NET Core MVC，有针对本地化的特殊支持。你可以为控制器和视图创建特定的资源文件，可以向模型数据添加注释，这些注释用于从资源中检索值。

> 注意 ASP.NET Core MVC 在第 31 章“ASP.NET Core MVC”中详细讨论。注释在第 16 章“反射、元数据和动态编程”中讨论。

本节使用的名为 ASPNETCoreMVCSample 的 ASP.NET Core Web 应用程序基于 Web 应用程序（模型 - 视图 - 控制器）模板，并使用以下依赖项和命名空间：

### 依赖项

- Microsoft.AspNetCore.All

### 命名空间

- Microsoft.AspNetCore
- Microsoft.AspNetCore.Builder
- Microsoft.AspNetCore.Hosting
- Microsoft.AspNetCore.Localization
- Microsoft.AspNetCore.Mvc.Localization
- Microsoft.AspNetCore.Mvc.Razor
- Microsoft.Extensions.Configuration
- Microsoft.Extensions.DependencyInjection
- Microsoft.Extensions.Localization
- System
- System.ComponentModel
- System.Diagnostics
- System.Globalization

让我们从创建资源开始。资源现在存储在 Resources 文件夹中。文件夹名称通过 AddLocalization 辅助方法的选项指定（代码文件 ASPNETCoreMVCSample/Startup.cs）：

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddLocalization(options => options.ResourcesPath = "Resources");
    //...
}
```

你可以将控制器、视图和模型的资源放入子文件夹，也可以在文件名中使用点表示法。例如，你可以将 HomeController 的资源放入子目录 Resources\Controllers 中——例如，名为 HomeController.resx 的资源文件，带有默认

