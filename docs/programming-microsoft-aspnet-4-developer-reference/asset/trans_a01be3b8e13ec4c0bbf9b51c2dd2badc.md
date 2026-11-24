

| 成员 | 说明 |
| :--- | :--- |
| IsReusable | 此属性提供一个布尔值，指示 HTTP 运行时在处理另一个请求时是否可以重用当前的 HTTP 处理程序实例。 |
| ProcessRequest | 此方法从头到尾处理 HTTP 请求，负责处理任何输入并生成任何输出。 |

System.Web.UI.Page 类（ASP.NET 中最常见的 HTTP 处理程序）上的 IsReusable 属性返回 false，这意味着每个新页面请求都需要一个新的 HTTP 请求实例。在所有需要依赖请求负载进行大量处理的情况下，通常都会让 IsReusable 返回 false。用作过滤特殊请求的简单屏障的处理程序可以将 IsReusable 设置为 true，以节省一些 CPU 周期。我将稍后通过一个具体示例回到这个主题。

ProcessRequest 方法具有以下签名：

```
void ProcessRequest(HttpContext context);
```

它将请求的上下文作为输入，并确保请求得到服务。对于同步处理程序，当 ProcessRequest 返回时，输出已准备好转发到客户端。

## 非常简单的 HTTP 处理程序

请求的输出在 ProcessRequest 方法中构建，如以下代码所示：

```
using System.Web;
namespace AspNetGallery.Extensions.Handlers
{
    public class SimpleHandler : IHttpHandler
    {
        public void ProcessRequest(HttpContext context)
        {
            const String htmlTemplate = "<html><head><title>{0}</title></head><body>" +
                "<h1>Hello I'm " + "{0}" + "<span style="color:blue">{1}</span></h1>" +
                "</body></html>";

            var response = String.Format(htmlTemplate,
                "HTTP Handlers", context.Request.Path);
            context.Response.Write(response);
        }
        public Boolean IsReusable
        {
            get { return false; }
        }
    }
}
```

您需要一个入口点才能调用处理程序。在此上下文中，处理程序代码的入口点只不过是一个 HTTP 端点，即一个公共 URL。该 URL 必须是 IIS 和 ASP.NET 运行时可以映射到此代码的唯一名称。注册后，HTTP 处理程序与 Web 服务器资源之间的映射通过 web.config 文件建立：

```
<configuration>
  <system.web>
    <httpHandlers>
      <add
        verb="*"
        path="hello.axd"
        type="Samples.Components.SimpleHandler" />
    </httpHandlers>
  </system.web>
  <system.webServer>
    <validation validateIntegratedModeConfiguration="false" />
    <handlers>
      <add name="Hello"
        preCondition="integratedMode"
        verb="*"
        path="hello.axd"
        type="Samples.Components.SimpleHandler" />
    </handlers>
  </system.webServer>
</configuration>
```

<httpHandlers> 部分列出了当前应用程序可用的处理程序。这些设置指示 SimpleHandler 负责处理任何针对名为 hello.axd 的端点的传入请求。请注意，URL hello.axd 不必是服务器上的物理资源；它只是一个公共资源标识符。type 属性引用包含处理程序的类和程序集。其规范格式为 type,assembly。如果组件定义在 App_Code 或其他保留文件夹中，则省略程序集信息。

重要 如第 3 章所述，您通常不需要在 <system.web> 和 <system.webServer> 中同时声明 HTTP 处理程序的两种形式。只有当您的应用程序在 IIS 6（Windows Server 2003）下运行，或在 IIS 7.x 下运行但配置为经典模式时，才需要前者。只有当您的应用程序在 IIS 7.x 的集成模式下运行时，才需要后者。如果同时拥有这两个部分，则可以使用单个 web.config 文件适用于两种不同的部署场景。在此情况下，validation=" 元素键是因为它防止 IIS 7.x 严格解析配置文件的内容。此外，如第 3 章所述，<httpHandlers> 和 <httpModules> 部分有助于在 Visual Studio 中测试处理程序和模块，前提是您使用的是内嵌的 ASP.NET 开发服务器（也称为 Cassini）。

如果您调用 hello.axd URL，将获得图 4-1 所示的结果。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_146_0.png)

图 4-1 响应 hello.axd 请求的示例 HTTP 处理程序。

此处讨论的技术是让 HTTP 处理程序投入工作的最快、最简单的方法，但关于 HTTP 处理程序注册还有更多需要了解的内容，还有更多可供利用的选项。

> **注意** 对于处理程序映射，更常见的是使用 ASHX 扩展名。AXD 扩展名通常保留用于注入嵌入式内容（例如图像、脚本等）的资源处理程序。

### 注册处理程序

HTTP 处理程序是一个类，在使用前必须编译为程序集。该程序集必须部署到应用程序的 *Bin* 目录中。如果您计划使此处理程序对所有应用程序可用，可以将其复制到全局程序集缓存 (GAC)。下一步是将处理程序注册到单个应用程序或 Web 服务器上运行的所有应用程序。

您已经看到了注册 HTTP 处理程序所需的脚本。表 4-2 进一步介绍了您可以设置的属性。

| 属性 | 说明 |
|---|---|
| path | 通配符字符串或单个 URL，指示处理程序将处理的资源，例如 *.aspx。 |
| type | 指定逗号分隔的类/程序集组合。ASP.NET 首先在应用程序的专用 *Bin* 目录中搜索程序集 DLL，然后在系统全局程序集缓存中搜索。 |
| validate | 如果将此属性设置为 *false*，ASP.NET 将按需加载带有处理程序的程序集。默认值为 *true*。 |
| verb | 指示支持的 HTTP 动词列表，例如 GET、PUT 和 POST。通配符字符 (*) 是可接受的值，表示所有动词。 |

除了 validate 之外，所有属性都是必需的。当 validate 设置为 false 时，ASP.NET 会尽可能延迟加载带有 HTTP 处理程序的程序集。换句话说，只有在收到请求时才会加载该程序集。ASP.NET 不会尝试预加载程序集，从而更早地捕获任何错误或问题。

如果在 <system.webServer> 中注册处理程序，则还有其他属性可用。它们列于表 4-3 中。

| 属性 | 说明 |
| :--- | :--- |
| allowPathInfo | 如果将此属性设置为 true，处理程序将处理 URL 中的完整路径信息或仅最后一部分。默认值为 false。 |
| modules | 指示当前处理程序允许拦截请求的 HTTP 模块列表（逗号分隔的名称列表）。标准列表仅包含 ManagedPipelineHandler 模块。 |
| name | 处理程序的唯一名称。 |
| path | 通配符字符串或单个 URL，指示处理程序将处理的资源，例如 *.aspx。 |
| preCondition | 指定处理程序将在其下运行的条件。（本节稍后将提供更多信息。） |
| requireAccess | 指示处理程序访问资源所需的访问类型，可以是 read、write、script、execute 或 none。默认值为 script。 |
| resourceType | 指示处理程序映射适用的资源类型：file、directory 或 both。但是，默认选项是 Unspecified，这意味着处理程序可以处理映射到文件系统中的物理条目以及纯命令的资源请求。 |
| responseBufferLimit | 指定响应缓冲区的最大大小（以字节为单位）。默认值为 4 MB。 |
| scriptProcessor | 指定处理请求的 ISAPI 扩展或 CGI 可执行文件的物理路径。托管处理程序不需要此项。 |
| type | 指定逗号分隔的类/程序集组合。ASP.NET 首先在应用程序的专用 Bin 目录中搜索程序集 DLL，然后在系统全局程序集缓存中搜索。 |
| verb | 指示支持的 HTTP 动词列表，例如 GET、PUT 和 POST。通配符字符 (*) 是可接受的值，表示所有动词。 |

HTTP 处理程序配置在 IIS 中可能涉及更多属性的原因是，<handlers> 部分同时用于托管和非托管处理程序。如果您配置使用 ASP.NET API 编写的托管处理程序，则除了在 <httpHandlers> 部分中指定的属性外，只需 preCondition 和 name。

