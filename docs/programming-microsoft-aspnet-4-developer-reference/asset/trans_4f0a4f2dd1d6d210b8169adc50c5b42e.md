

下面是一个快速示例，展示如何将请求的 URL 重写为另一个 URL：

```
protected void Application_BeginRequest(object sender, EventArgs e)
{
    // Get the current request context
    var context = HttpContext.Current;

    // Get the URL to the handler that will physically handle the request
    var newURL = ParseOriginalUrl(context);

    // Overwrite the target URL of the current request
    context.RewritePath(newURL);
}
```

HttpContext 的 RewritePath 方法允许你即时更改当前请求的 URL，从而执行一种内部重定向。结果是，用户将获得通过 RewritePath 设置的 URL 生成的内容。同时，地址栏中显示的 URL 仍保持为最初请求的 URL。

简而言之，URL 重写的存在是为了让你将 URL 与处理请求的物理 Web 窗体解耦。

> 注意 最终 URL 的更改发生在服务器上，更重要的是，发生在同一次调用的上下文中。RewritePath 应谨慎使用，并且主要在 global.asax 文件中使用。例如，在 Web Forms 中，如果在回发事件的上下文中使用 RewritePath，可能会遇到一些视图状态问题。

URL 重写 API 的一个缺点是，由于该 API 更改了请求的目标 URL，任何回发都将定向到重写后的 URL。例如，如果将 news.aspx?id=1234 重写为 1234.aspx，那么来自 1234.aspx 的任何回发都将定向到同一个 1234.aspx，而不是原始 URL。

这对你来说可能是个问题，也可能不是，但可以肯定的是，它不会破坏任何页面行为。然而，原始 URL 已被完全替换，而你可能希望使用相同的原始 URL 作为前端。如果是这种情况（大多数时候，情况正是如此），URL 重写就制造了一个新问题。

此外，URL 重写逻辑本质上是单向的，因为它不提供任何内置机制来从原始 URL 转到重写后的 URL，然后再返回。

## URL 模式和路由

URL 路由模块是一个系统组件，它拦截任何请求，并尝试将 URL 与预定义模式匹配。所有与给定模式匹配的请求 URL 都会以独特的方式处理；通常，它们会被重写为其他 URL。

你定义的 URL 模式称为路由。

路由包含占位符，可以用从 URL 中提取的值来填充。占位符通常称为路由参数，是一个用花括号 {} 括起来的名称。只要占位符之间由常量或分隔符分隔，路由中就可以有多个占位符。正斜杠 (/) 字符充当路由各部分之间的分隔符。下面是一个示例路由：

```
Category/{action}/{categoryName}
```

与前面路由匹配的 URL 以单词“Category”开头，后跟两个段。第一个段将映射到 action 路由参数；第二个段将映射到 categoryName 路由参数。如你所料，action 和 categoryName 只是参数的任意名称。与前面路由匹配的 URL 如下：

/Category/Edit/Beverages

路由只不过是一个模式，本身不关联任何逻辑。由路由模块调用，最终决定如何重写匹配 URL 的组件是完全不同的一个组件。确切地说，它是路由处理程序。

从技术角度来说，路由处理程序是实现 IRouteHandler 接口的类。该接口定义如下：

```
public interface IRouteHandler
{
    IHttpHandler GetHttpHandler(RequestContext requestContext);
}
```

在其 GetHttpHandler 方法中，路由处理程序通常会查看路由参数，以确定是否有任何可用信息需要传递给将处理请求的 HTTP 处理程序（例如 ASP.NET 页面）。如果是这种情况，路由处理程序会将此信息添加到 HTTP 上下文的 Items 集合中。最后，路由处理程序获取实现 IHttpHandler 接口的类的实例并返回该实例。

对于 Web Forms 请求，路由处理程序（PageRouteHandler 类的实例）会求助于 ASP.NET 生成管理器，以识别请求的页面资源的动态类，并即时创建处理程序。

> 重要 普通 URL 重写与 ASP.NET 路由之间的重大区别在于，使用 ASP.NET 路由时，系统开始处理请求时不会更改 URL。相反，它会在生命周期的后期更改。这样一来，运行时环境可以在原始 URL 上执行大部分常规任务，这种方法可以保持一致且强健的解决方案。此外，对 URL 的后期干预也为开发人员提供了从 URL 和请求上下文中提取值的绝佳机会。这样一来，路由机制可以由一组重写规则或模式驱动。如果原始 URL 匹配特定模式，则将其重写为关联的 URL。URL 模式是外部资源，并保存在一个位置，这使得整体解决方案更易于维护。

## Web Forms 中的路由

要在 Web Forms 应用程序中引入 URL 路由，首先要定义路由。路由放在 `global.asax` 文件中，以便在应用程序启动时立即处理。要定义路由，需通过指定 URL 模式、处理程序以及可选的路由名称来创建 `Route` 类的实例。不过，你通常会使用辅助方法，这些方法可以省去许多细节，并且永远不会直接让你接触 `Route` 类的 API。下一节将展示一些注册路由的代码。

> 注意 绝大多数在 ASP.NET MVC 和 Web Forms 中说明路由的示例都会在 `global.asax` 内显式注册路由。不过，从外部文件加载路由信息也不是个坏主意，这会让你的应用程序对变更更具韧性。

## 为特定页面定义路由

在 `Application_Start` 中，你会调用一个辅助方法，在其中创建新路由并将其添加到静态路由集合对象。下面是一个 `global.asax` 类示例：

```
public class Global : System.Web.HttpApplication
{
    void Application_Start(object sender, EventArgs e)
    {
        RegisterRoutes(RouteTable.Routes);
    }
}
public static void RegisterRoutes(RouteCollection routes)
{
    routes.MapPageRoute("Categories",
        "Category/{action}/{categoryName}",
        "~/Categories.aspx",
        true,
        new RouteValueDictionary
        {
            { "categoryName", "beverages" },
            { "action", "edit" }
        });
}
}
```

应用程序的所有路由都存储在一个全局容器中：`RouteTable` 类的静态 `Routes` 属性。对该属性的引用会传递给应用程序启动时调用的辅助方法 `RegisterRoutes`。

你刚才看到的代码结构经过优化，以便于测试；没有什么能阻止你将所有代码都放在 `Application_Start` 的主体中。

MapPageRoute 方法是一个辅助方法，用于创建 `Route` 对象并将其添加到 `Routes` 集合。下面是其内部实现的概览：

```
public Route MapPageRoute(String routeName,
    String routeUrl,
    String physicalFile,
    Boolean checkPhysicalUrlAccess,
    RouteValueDictionary defaults,
    RouteValueDictionary constraints,
    RouteValueDictionary dataTokens)
{
    if (routeUrl == null)
    {
        throw new ArgumentNullException("routeUrl");
    }

    // Create the new route
    var route = new Route(routeUrl,
        defaults, constraints, dataTokens,
        new PageRouteHandler(physicalFile, checkPhysicalUrlAccess));

    // Add the new route to the global collection
    this.Add(routeName, route);
    return route;
}
```

MapPageRoute 方法为创建 `Route` 对象提供了简化的接口。特别是，它要求你指定路由名称、路由的 URL 模式以及 URL 将映射到的物理 ASP.NET Web Forms 页面。此外，你可以指定一个布尔标志，以强制对实际页面应用当前的授权规则。例如，假设用户请求的 URL 如 `customers/edit/aliki`。再假设该 URL 映射到 `customers.aspx`，并且该页面仅限管理员角色访问。如果上述布尔参数为 false，则所有用户都可以查看 URL 背后的页面。如果布尔值为 `true`，则只有管理员才被允许访问。

最后，`MapPageRoute` 方法可以接受三个字典：URL 参数的默认值、URL 参数的其他约束，以及要传递给路由处理程序的自定义数据值。

在前面的示例中，我们没有使用约束和数据标记。相反，我们为 `categoryName` 和 `action` 参数指定了默认值。结果，传入的 URL 如 `/category/edit/beverages` 将自动解析，就好像它是 `/category/edit/beverages` 一样。

## 以编程方式访问路由值

`MapPageRoute` 方法只是配置应用程序识别的路由。它的工作在应用程序启动时结束。随后，URL 路由 HTTP 模块会针对每个请求启动，并尝试将请求 URL 与任何已定义的路由匹配。

