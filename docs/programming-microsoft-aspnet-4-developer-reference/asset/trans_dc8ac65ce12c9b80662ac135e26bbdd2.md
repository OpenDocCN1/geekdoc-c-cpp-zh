

对 ASP.NET 开发者来说，好消息是，除了 @OutputCache 指令外，无需任何代码更改即可从内核缓存中受益。你可以在 IIS 管理器中以管理方式启用内核缓存。当输出缓存和 IIS 内核缓存都启用时，IIS 中的内核级驱动程序会拦截任何传入请求，如果响应之前已被缓存，它会通过直接从正在使用的输出提供程序存储的位置刷新缓存数据来提供这些请求。由于此操作在内核级别发生，无需进行任何切换到用户模式的上下文切换，从而带来显著的性能提升——大约只需经典用户模式所需时间的十分之一。

对于高流量网站，输出缓存持续时间仅几秒钟就能对 Web 服务器的整体吞吐量产生巨大影响。不过，关于内核缓存还有更多需要了解的地方。首先，内核缓存仅适用于通过 GET 动词请求的页面。回发不支持内核缓存。此外，设置了 VaryByParam 和 VaryByHeader 属性的页面也不会存储在内核缓存中。最后，请注意，由内核缓存提供服务的页面不会更新 ASP.NET 请求/缓存性能计数器。

## 为页面输出添加数据库依赖项

SqlDependency 属性是 @OutputCache 指令与我们之前讨论过的 SqlCacheDependency 类之间的接口。当 SqlDependency 属性设置为 DatabaseTable 字符串时，会创建一个 SQL Server 缓存依赖项对象。当依赖项被打破时，页面输出将失效，下一个请求将通过常规方式将请求推送到管道中来提供服务。生成的输出将再次被缓存。

```
<%@ OutputCache Duration="15" VaryByParam="none" SqlDependency="Northwind:Employees" %>
```

包含此代码片段的页面的输出将缓存 15 秒，或者直到 Northwind 数据库中 Employees 表中的某条记录发生更改。请注意，此处的 Northwind 字符串不是数据库名称，而是配置文件中 <databases> 部分内的一个条目名称。该条目包含用于连接数据库的连接字符串的详细信息。你可以通过在 SqlDependency 属性的值中用分号分隔多个 Database:Table 对来指定多个依赖项。

> **重要** 你在 ASP.NET 解决方案中越是倾向于使用分层（如第 14 章所述），就越不需要像 SQL 依赖项这样的功能，这些功能的有效性建立在 ASP.NET 页面与数据库详细信息之间紧密耦合的基础之上。ASP.NET 页面与存储内容之间存在依赖关系的需求依然存在，但你可以使用对缓存项的依赖来处理它。这是商业分布式缓存相对于大多数开源解决方案提供的额外功能之一。

## HttpCachePolicy 类

HttpCachePolicy 类是使用 @OutputCache 指令的一种编程接口替代方案。它提供直接方法来设置与缓存相关的 HTTP 标头，你也可以在一定程度上使用 HttpResponse 对象的成员来控制这些标头。

### HttpCachePolicy 类的属性

表 18-10 显示了 HttpCachePolicy 类的属性。

| 属性 | 说明 |
| :--- | :--- |
| VaryByHeaders | 获取 HttpCacheVaryByHeaders 类型的对象，表示将用于更改缓存输出的所有 HTTP 标头列表 |
| VaryByParams | 获取 HttpCacheVaryByParams 类型的对象，表示影响缓存的 GET 或 POST 请求接收的参数列表 |

当缓存的页面有多个 vary-by 标头或参数时，每个 HTTP 标头类型或参数名称都有一个单独的页面版本可用。

### HttpCachePolicy 类的方法

表 18-11 显示了 HttpCachePolicy 类的方法。

| 方法 | 说明 |
| :--- | :--- |
| AddValidationCallback | 注册一个回调函数，用于在将页面输出从服务器缓存返回之前对其进行验证。 |
| AppendCacheExtension | 将指定文本追加到 Cache-Control HTTP 标头。现有文本不会被覆盖。 |
| SetAllowResponseInBrowserHistory | 当此设置为 true 时，无论服务器上设置的 HttpCacheability 选项如何，响应都可在浏览器的历史记录缓存中使用。 |
| SetCacheability | 将 Cache-Control HTTP 标头设置为 HttpCacheability 枚举类型中的任何值。 |
| SetETag | 将 ETag 标头设置为指定字符串。ETag 标头是特定文档版本的唯一标识符。 |
| SetETagFromFileDependencies | 将 ETag 标头设置为由页面依赖的所有文件的最后修改日期组合并哈希后生成的字符串。 |
| SetExpires | 将 Expires 标头设置为绝对日期和时间。 |
| SetLastModified | 将 Last-Modified HTTP 标头设置为特定的日期和时间。 |
| SetLastModifiedFromFileDependencies | 将 Last-Modified HTTP 标头设置为页面依赖的文件的最新时间戳。 |
| SetMaxAge | 将 Cache-Control 标头上的 max-age 属性设置为指定值。滑动期不能超过一年。 |
| SetNoServerCaching | 禁用当前响应的服务器输出缓存。 |
| SetNoStore | 设置 Cache-Control: no-store 指令。 |
| SetNoTransforms | 设置 Cache-Control: no-transforms 指令。 |
| SetOmitVaryStar | 如果设置为 true，则导致 HttpCachePolicy 忽略 Vary:Headers 中的 * 值。 |
| SetProxyMaxAge | 设置 Cache-Control: s-maxage 标头。 |
| SetRevalidation | 将 Cache-Control 标头设置为 must-revalidate 或 proxy-revalidate。 |
| SetSlidingExpiration | 将缓存过期设置为滑动过期。当缓存过期设置为滑动过期时，Cache-Control 标头会在每次响应时更新。 |
| SetValidUntilExpires | 指定 ASP.NET 缓存是否应忽略某些浏览器发送的用于从缓存中逐出页面的 HTTP Cache-Control 标头。如果此设置为 true，页面将保留在缓存中直到过期。 |
| SetVaryByCustom | 将 Vary HTTP 标头设置为指定的文本字符串。 |

HttpCachePolicy 类的大多数方法允许你控制与浏览器缓存相关的某些 HTTP 标头的值。另一方面，AddValidationCallback 方法提供了一种机制，用于在从缓存返回之前以编程方式检查服务器缓存中页面输出的有效性。

## 服务器缓存验证回调

在从 ASP.NET 缓存提供响应之前，所有已注册的处理程序都有机会验证缓存页面的有效性。如果至少有一个处理程序将缓存页面标记为无效，则该条目将从缓存中删除，请求将像从未缓存过一样提供服务。回调函数的签名如下：

```
public delegate void HttpCacheValidateHandler(
    HttpContext context,
    Object data,
    ref HttpValidationStatus validationStatus
);
```

第一个参数表示当前请求的上下文，而第二个参数是应用程序需要传递给处理程序的任何用户定义数据。最后，第三个参数是对 HttpValidationStatus 枚举中某个值的引用。回调设置此值以指示验证结果。可接受的值为 IgnoreThisRequest、Invalid 和 Valid。在 IgnoreThisRequest 的情况下，缓存资源不会失效，但请求将像从未缓存过任何响应一样提供服务。如果返回值为 Invalid，则不会使用缓存页面，并且会将其失效。最后，如果返回值为 Valid，则将使用缓存的响应来提供请求。

## 缓存页面的多个版本

根据调用某个页面的应用程序上下文，该页面可能会生成不同的结果。同一页面可以使用不同的参数进行调用，可以使用不同的 HTTP 标头进行配置，可以根据请求的浏览器生成不同的输出，等等。

ASP.NET 允许你缓存页面响应的多个版本；你可以按 GET 和 POST 参数、HTTP 标头、浏览器类型、自定义字符串和控件属性来区分版本。

### 按参数变化

若要按参数变化输出缓存，可以使用 @OutputCache 指令的 VaryByParam 属性或 HttpCachePolicy 类的 VaryByParams 属性。如果以声明方式进行，请使用以下语法：

```
<%@ OutputCache Duration="60" VaryByParam="employeeID" %>
```

请注意，VaryByParam 属性是必需的；如果你不想指定用于更改缓存内容的参数，请将值设置为 None。如果你想按所有参数更改输出，请将属性设置为星号 (*)。当 VaryByParam 属性设置为多个参数时，输出缓存中包含每个指定参数的请求文档的不同版本。多个参数之间用分号分隔。可使用的有效参数是 GET 查询字符串中指定的项或 POST 命令正文中设置的参数。

如果你想使用 HttpCachePolicy 类来定义缓存参数，请先使用 SetExpires 和 SetCacheability 方法设置页面的过期时间和缓存性。接下来，按如下所示设置 VaryByParams 属性：

```
Response.Cache.SetExpires(DateTime.Now.AddSeconds(60)); Response.Cache.SetCacheability(HttpCacheability.Public); Response.Cache.VaryByParams["employeeid;lastname"] = true;
```

此代码片段演示了如何根据员工 ID 和姓氏属性更改页面输出。请注意，HttpResponse 类上的 Cache 属性只是 HttpCachePolicy 类型的一个实例。

