

| 事件 | 描述 |
|---|---|
| PostRequestHandlerExecute | 所选 HTTP 处理程序执行完毕时发生。此时响应文本已生成。 |
| PreRequestHandlerExecute | 所选 HTTP 处理程序开始工作前立即发生。 |
| PreSendRequestContent | ASP.NET 运行时将响应文本发送到客户端前立即发生。 |
| PreSendRequestHeaders | ASP.NET 运行时将 HTTP 标头发送到客户端前立即发生。 |
| ReleaseRequestState, PostReleaseRequestState | 处理程序释放与当前请求关联的状态信息时发生。 |
| ResolveRequestCache, PostResolveRequestCache | ASP.NET 运行时通过输出缓存解析请求时发生。 |
| UpdateRequestCache, PostUpdateRequestCache | ASP.NET 运行时将当前请求的响应存储在输出缓存中，以供后续请求使用时发生。 |

要异步处理这些事件中的任何一个，应用程序将使用名称遵循常见模式的相应方法：AddOnXXXAsync，其中 XXX 代表事件名称。要以同步方式挂钩其中一些事件，应用程序将在 global.asax 中定义具有以下签名的事件处理程序过程：

```
public void Application_XXX(Object sender, EventArgs e)
{
    // Do something here
}
```

当然，XXX 占位符必须替换为表 16-4 中的事件名称。前面表格中的所有事件均不提供特定于事件的数据。你也可以使用以下更简单的语法，而不会丢失额外信息和编程能力：

```
public void Application_XXX()
{
    // Do something here
}
```

除了表 16-4 列出的事件之外，在 global.asax 中，应用程序还可以处理 Application_Start 和 Application_End。当 ASP.NET 即将在应用程序生命周期内首次触发 BeginRequest 时，它会使 Application_Start 在其之前发生。EndRequest 将在应用程序的每个请求结束时发生。Application_End 在请求上下文之外发生，即应用程序结束时。

如在第 2 章中所见，应用程序事件按以下顺序触发：

- 1. BeginRequest ASP.NET HTTP 管道开始处理请求。此事件在 Application_Start 之后到达应用程序。

- **2. AuthenticateRequest** 正在对请求进行身份验证。所有内部 ASP.NET 身份验证模块都订阅此事件并尝试生成标识。如果没有身份验证模块生成经过身份验证的用户，则会调用内部默认身份验证模块为未经过身份验证的用户生成标识。这样做是为了保持一致性，以便代码不需要担心空标识。

- **3. PostAuthenticateRequest** 请求已通过身份验证。所有可用信息均存储在 `HttpContext` 的 `User` 属性中。

- **4. AuthorizeRequest** 请求授权即将发生。此事件通常由应用程序代码处理，以便根据业务逻辑或其他应用程序要求执行自定义授权。

- **5. PostAuthorizeRequest** 请求已获授权。

- **6. ResolveRequestCache** ASP.NET 运行时验证是否可以通过返回先前缓存的页面来解析请求。如果找到有效的缓存表示形式，则请求将从缓存中提供，并且请求被短路，仅调用任何已注册的 `EndRequest` 处理程序。

- **7. PostResolveRequestCache** 请求无法从缓存中提供，过程继续。此时会创建与请求的 URL 对应的 HTTP 处理程序。如果请求的资源是 `.aspx` 页面，则会创建一个页面类的实例。

- **8. MapRequestHandler** 触发该事件以确定请求处理程序。

- **9. PostMapRequestHandler** 当与请求的 URL 对应的 HTTP 处理程序已创建时触发该事件。

- **10. AcquireRequestState** 挂钩此事件的模块愿意检索请求的任何状态信息。这里有许多相关因素：处理程序必须以某种形式支持会话状态，并且必须有有效的会话 ID。

- **11. PostAcquireRequestState** 状态信息（如 `Application`、`Session`）已获取。

- **12. PreRequestHandlerExecute** 在执行给定请求的处理程序之前立即触发此事件。处理程序执行其工作并为客户端生成输出。

- **13. ExecuteRequestHandler** 处理程序执行其工作并处理请求。

- **14. PostRequestHandlerExecute** 当处理程序已生成响应文本时引发此事件。

- **15. ReleaseRequestState** 当处理程序释放其状态信息并准备关闭时引发此事件。会话状态模块使用此事件在必要时更新脏会话状态。

- 16. PostReleaseRequestState 由页面执行修改后的状态已持久化。任何相关的响应筛选都在此点完成。（我稍后会详细介绍此主题。）

- 17. UpdateRequestCache ASP.NET 运行时确定生成的输出（现在也已由已注册模块正确筛选）是否应缓存，以便与即将到来的相同请求重复使用。

- 18. PostUpdateRequestCache 如果页面配置为如此，则页面已保存到输出缓存。

- 19. LogRequest 该事件指示运行时已准备好记录请求结果。即使发生错误，也保证会执行日志记录。

- 20. PostLogRequest 请求已记录。

- 21. EndRequest 此事件作为 HTTP 管道的最后一步触发。控制权传回 HttpRuntime 对象，该对象负责将响应实际转发到客户端。此时，文本尚未发送。

如果在处理过程中的任何点发生未处理的错误，则使用与 Error 事件关联的代码（如果有）对其进行处理。如前所述，事件可以在 HTTP 模块以及 global.asax 中进行处理。

> 注意 Error 事件提供了一个集中式控制台，用于捕获任何未处理的异常，以便优雅恢复或只是捕获应用程序状态并将其记录下来。通过编写仅拦截 Error 事件的 HTTP 模块，你将拥有一个简单但极其有效且可重用的错误处理和日志记录机制。归根结底，这就是 ASP.NET 错误处理、日志记录和报告的流行工具 ELMAH 引擎的核心。

## global.asax 文件

global.asax 文件由 Web 应用程序用于处理由 ASP.NET 运行时或已注册 HTTP 模块引发的某些应用程序级事件。global.asax 文件是可选的。如果缺失，ASP.NET 运行时环境会简单地假设你未定义任何应用程序或模块事件处理程序。要发挥作用，global.asax 文件必须位于应用程序的根目录中。每个应用程序只接受一个 global.asax 文件。放置在子目录中的任何 global.asax 文件都会被简单地忽略。请注意，如果项目中已有一个 global.asax，Microsoft Visual Studio 不会在可添加到项目的项中列出 global.asax。

## 编译 global.asax

启动应用程序时，如果存在 global.asax，它会被解析为源类并编译。生成的程序集将在临时目录中创建，就像任何其他动态生成的程序集一样。以下清单显示了 ASP.NET 为任何 global.asax 文件生成的 C# 代码骨架：

```
namespace ASP
{
    public class global_asax : System.Web.HttpApplication
    {
        // The source code of the "global.asax" file is flushed
        // here verbatim. For this reason, the following code
        // in global.asax would generate a compile error.
        int i;
        i = 2; // can't have statements outside methods
    }
}
```

该类名为 ASP.global_asax，并派生自 HttpApplication 基类。在大多数情况下，你将 global.asax 作为单独的文本文件部署；但是，你也可以将其编写为类，并将其编译在单独的程序集或项目的程序集中。类源代码必须遵循前面所示的大纲，并且最重要的是，必须派生自 HttpApplication。包含 global.asax 编译版本的程序集必须部署在应用程序的 Bin 子目录中。

不过请注意，即使你将 global.asax 文件的逻辑隔离在预编译程序集中，你仍然需要有一个（无代码的）global.asax 文件来引用该程序集，如以下代码所示：

```
<%@ Application Inherits="MyApp.Global" %>
```

你将在下一节“global.asax 的语法”中了解更多关于 global.asax 语法的信息。使用预编译的全局应用程序文件，你当然不会冒将源代码暴露在 Web 上以遭受恶意攻击的风险。但是，即使你将其作为源代码保留，你也相对安全。

事实上，global.asax 文件的配置方式是，任何针对它的直接 URL 请求都会被 Internet Information Services (IIS) 自动拒绝。这样，外部用户就无法下载或查看其包含的代码。实现此行为的技巧是从 machine.config 摘录的以下代码行：

```
<add verb="*" path="*.asax" type="System.Web.HttpForbiddenHandler" />
```

