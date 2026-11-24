

## 鲁棒错误处理

构建鲁棒且有效的 ASP.NET 错误处理策略，应基于以下三种策略：

- 通过将可能失败的所有代码块包装在 try/catch/finally 块中来预判问题。仅凭这一点不能保证永远不会出现异常，但至少你能正确处理最常见的异常。

- 不要让任何异常未经处理。遵循此准则，即使你没有预判到问题，至少用户也不会看到异常页面。你可以在页面级和应用级都这样做。不言而喻，应用级错误处理程序优先于页面级处理程序。至少，在应用级处理的异常应被记录下来，以供报告使用，并帮助团队了解出了什么问题以及是否存在需要修复的 bug。

- 确保错误页面不会泄露任何敏感信息。如有必要，区分本地用户和远程用户，仅向前者显示详细消息。本地用户定义为从 Web 服务器计算机访问应用程序的用户。

按此方式概述，错误处理大多是将正确代码写在正确位置的问题。不过，ASP.NET 为开发人员提供了一种内置机制，可自动将用户重定向到特定的错误页面。该机制完全是声明式的，可通过 web.config 文件进行控制。

## 将错误映射到页面

ASP.NET 开发人员还可以利用声明式 API，在未处理异常后对向用户提供的页面进行一定控制。此类声明式 API 依赖于存储在应用程序 web.config 文件 <customErrors> 节中的信息。

## <customErrors> 节

要为 ASP.NET 应用程序启用自定义错误消息，需对 <customErrors> 节进行操作。示例如下：

```
<configuration>
    <system.web>
        ...
        <customErrors mode="RemoteOnly" />
        ...
    </system.web>
</configuration>
```

mode 属性指定是启用、禁用自定义错误页面，还是仅向远程客户端显示。该属性为必需。当 mode 属性设置为 RemoteOnly（默认设置）时，远程用户会收到一个通用错误页面，告知服务器出了问题。（参见图 7-2。）相比之下，本地用户会收到显示大量 ASP.NET 错误详细信息的页面。（参见图 7-1。）

错误处理策略可随意更改。特别是，可以指示 ASP.NET 向本地和远程用户都显示详细页面。要激活此功能，请将 mode 属性的值更改为 Off。出于明显的安全原因，Off 不应在生产环境中使用——它可能会向潜在攻击者泄露关键信息。

## 使用自定义错误页面

总的来说，无论你为 mode 属性选择什么值，所有用户都有很大机会收到一个相当缺乏表现力且不具信息量的错误页面。要显示一个更专业、更友好、更具歉意且与网站外观一致的页面，请按如下方式设置 web.config。图 7-4 展示了你可以获得的效果示例。

```
<configuration>
<system.web>
<customErrors mode="On"
defaultRedirect="GenericErrorPage.aspx" />
</system.web>
</configuration>
```

![](img/d5885b58b7e505fdf2c39c12f41dce6f_301_0.png)

图 7-4 更友好的错误页面。

无论发生什么错误，ASP.NET 现在都会将用户重定向到 GenericErrorPage.aspx 页面，其内容和布局完全由你控制。这种外观是通过添加 defaultRedirect 等可选属性实现的，该属性指示用于通知用户的错误页面。如果 mode 设置为 On，默认重定向适用于所有本地和远程用户的标准错误页面。如果 mode 设置为 RemoteOnly，远程用户将收到自定义错误页面，而本地用户（通常是开发人员）仍会收到带有 ASP.NET 错误信息的默认页面。

在大多数情况下，自定义错误页面由纯 HTML 组成，以免递归引发错误。不过，如果错误页面本身又引发另一个错误，将显示 ASP.NET 的默认通用页面。

> **注意** 使用默认重定向时，浏览器会收到 HTTP 302 状态码，并被邀请向指定的错误页面发出新请求。这一事实有一个关键后果：关于原始异常的任何信息都会丢失，而从自定义错误页面内部调用的 GetLastError 将返回 null。

## 处理常见 HTTP 错误

为每个未处理异常调用的通用错误页面很难做到上下文相关——尤其是考虑到页面作者无法立即访问原始异常。我们稍后将回到这一点。

除了将用户重定向到所有错误的通用页面外，ASP.NET 还允许你自定义在发生特定 HTTP 错误时显示的页面。错误页面与特定 HTTP 状态码之间的映射在 web.config 文件中定义。<customErrors> 节支持内部 <error> 标记，你可以使用它将 HTTP 状态码与自定义错误页面关联起来。

```
<configuration>
<system.web>
<customErrors mode="On" defaultRedirect="GenericErrorPage.aspx">
<error statusCode="404" redirect="ErrorPages/Error404.aspx" />
<error statusCode="401" redirect="ErrorPages/Error401.aspx" />
...
</customErrors>
</system.web>
</configuration>
```

<error> 元素指示在发生指定 HTTP 错误时将用户重定向到的页面。statusCode 属性表示 HTTP 错误。图 7-5 显示了当用户输入错误的 URL 名称并生成 HTTP 404（资源未找到）错误时会发生什么。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_303_0.png)

图 7-5 针对常见 HTTP 404 错误的自定义页面。

当由 ASP.NET 基础结构调用时，页面会通过查询字符串接收导致错误的 URL。以下代码显示示例 HTTP 404 错误页面的代码隐藏：

```
public partial class Error404 : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        var errPath = "<i>No error path information is available.</i>";
        var o = Request.QueryString["AspxErrorPath"];
        if (o != null)
            errPath = o;
        // Update the UI
        ErrorPath.InnerHtml = errPath;
    }
}
```

如果已设置自定义错误处理和全局应用程序处理程序，则不应清除服务器错误。处理程序被调用的顺序如下：页面、应用程序、带有配置重定向的 ASP.NET 运行时。

> **重要** 鉴于最近发现的一些安全漏洞，针对不同的 HTTP 错误返回不同输出可能会帮助攻击者发现系统的重要信息。出于此原因，建议设置默认重定向页面，避免添加特定于错误的页面。

## 获取异常信息

如前所述，当你将 ASP.NET 配置为重定向到特定错误页面集时，你会丢失可能导致错误的内部异常的任何信息。不言而喻，HTTP 404 或 HTTP 302 错误不涉及任何内部异常。未处理的异常是 HTTP 500 内部错误的典型原因。你如何让页面至少向本地用户显示上下文相关信息？

你可以在页面级和应用级的 Error 事件中访问异常。你可以做的一件事是：编写页面级错误处理程序，捕获异常，并将异常（或仅你感兴趣的属性）存储到会话状态中。默认重定向随后将从会话状态中检索任何上下文信息。

```
protected void Page_Error(object sender, EventArgs e)
{
    // Captures the error and stores exception data
    // var exception = Server.GetLastError();

    // Distinguish local and remote users
    if (Request.UserHostAddress == "127.0.0.1")
    Session["LastErrorMessage"] = exception.Message;
    else
    Session["LastErrorMessage"] = "Internal error.";

    // Clear the error (if required)
    Server.ClearError();
}
```

前面的代码检查主机地址，并仅为本地用户存储与异常相关的信息（为简单起见仅限于消息）。以下代码应添加到处理 HTTP 500 错误的页面的 Page_Load 方法中：

```
var msg = "No additional information available.";
var extraInfo = Session["lastErrorMessage"];
if (extraInfo != null)
msg = (string) extraInfo;
Session["LastErrorMessage"] = null;

// Update the UI here
ExtraInfo.InnerHtml = msg;
...
```

编写上下文相关的错误页面需要页面级 Error 处理程序来缓存原始异常。这意味着，你应该为每个需要上下文相关错误的页面编写相同的处理程序。你可以使用全局错误处理程序，或者编写一个新的 Page 派生类，将默认 Error 处理程序合并其中。所有需要该功能的页面都将从该类而不是 Page 派生其代码文件。

