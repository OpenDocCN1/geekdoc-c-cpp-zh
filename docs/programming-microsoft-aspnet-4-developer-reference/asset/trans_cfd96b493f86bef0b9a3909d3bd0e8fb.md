

通过处理 AsyncPostBackError 事件，您可以在部分呈现操作期间编辑返回到客户端的错误消息。示例如下：

```
protected void AsyncPostBackError(object sender, AsyncPostBackErrorEventArgs e)
{
    ScriptManager sm = sender as ScriptManager;
    if (Request.UserHostAddress == "127.0.0.1")
    {
        sm.AsyncPostBackErrorMessage = String.Format(
            "<br>An error occurred. <br/>{0}<br>",
            e.Exception.Message);
    }
    else
    {
        sm.AsyncPostBackErrorMessage = String.Format(
            "<br>An error occurred. <br/>{0}<br>",
            "Please contact your Web master.");
    }
}
```

如果您想改为将用户重定向到错误页面，该怎么办？

在这种情况下，您需要将页面配置为使用 ASP.NET 页面的传统错误处理机制。您需要在 web.config 文件中配置 <customErrors> 节，并指示在发生特定错误时应转到的 HTML 错误页面。可以通过将 ScriptManager 对象的 AllowCustomErrorRedirects 属性设置为 false 来禁用此行为。

> 注意 当在部分呈现操作期间引发异常时，HTTP 请求会返回常规的 HTTP 200 状态码，但不包含更新后的标记，而是包含一条消息，其中的标志指示操作是否成功。此外，该消息包含错误的完整描述或更新后的标记。在发生错误时，客户端默认错误处理程序会引发一个 JavaScript 异常，并将错误消息作为参数传递。

## ScriptManagerProxy 控件

ASP.NET AJAX 页面中只能添加一个 ScriptManager 控件实例。不过，有两种方法可以实现这一点。您可以使用 <asp:ScriptManager> 标签直接在页面上添加它，也可以通过导入已包含脚本管理器的组件间接添加。通常，您可以通过导入用户控件、为母版页创建内容页或编写嵌套母版页来实现第二种方法。

如果内容页需要向管理器添加新的脚本引用，该怎么办？在这种情况下，您需要对脚本管理器的引用。尽管它在母版页（或用户控件）中定义，但脚本管理器可能不会公开地暴露给内容页。您可以使用 ScriptManager 类上的静态方法 GetCurrent 来获取正确的实例：

```
// Retrieve the instance of the ScriptManager active on the page
var manager = ScriptManager.GetCurrent(this.Page);
```

ScriptManagerProxy 类可让您免于进行此类编码。通常，在需要 ScriptManager 控件的功能但又没有对其直接引用的情况下，您可以在内容页中改为包含 ScriptManagerProxy 控件。

在同一页面的上下文中，您不能拥有两个脚本管理器；但是，您可以拥有一个脚本管理器和一个用于检索它的代理。ScriptManagerProxy 控件使您能够向嵌套组件添加脚本和服务，并使其能够在用户控件和嵌套母版页中执行部分页面更新。当使用代理时，ScriptManager 和 ScriptManagerProxy 控件上的 Scripts 和 Services 集合将在运行时合并。

> 注意 ScriptManagerProxy 类是围绕 ScriptManager 类的 GetCurrent 方法的简单包装器，其编程接口并非 ScriptManager 的精确克隆。从代理中，您只能访问有限数量的属性，包括 Scripts、Services、AuthenticationService、RoleService 和 ProfileService。如果需要修改其他内容，请参阅 ScriptManager 类的 GetCurrent 静态方法。

## 脚本绑定和加载

Ajax 页面在很大程度上依赖客户端功能，因此需要大量脚本代码。框架本身会链接大量代码，自定义控件和实际用户页面也是如此。链接脚本文件的唯一 HTML 支持方式是 <script> 标签及其 src 属性。ScriptManager 控件可让您免于直接操作大量 <script> 标签，并可获得更丰富的功能，例如本地化脚本的内置管理。

您使用 Scripts 集合来告诉 ScriptManager 您想要添加到页面的脚本。该集合可以以声明方式或以编程方式访问。除了用户请求的脚本之外，ScriptManager 控件还会在客户端页面中自动发出任何必需的 ASP.NET AJAX 脚本。以下示例说明了您可以用来加载可选和自定义脚本的脚本加载模型，即使脚本嵌入在程序集中也是如此：

```
<asp:ScriptManager runat="server" ID="ScriptManager1">
    <Scripts>
        <asp:ScriptReference
            Name="YourCompany.ScriptLibrary.CoolUI.js"
            Assembly="YourCompany.ScriptLib" />
        <asp:ScriptReference
            Path="~/Scripts/MyLib.js" />
    </Scripts>
</asp:ScriptManager>
```

表 20-4 列出了 ScriptReference 类的属性，您可以使用这些属性控制脚本的加载。

## 表 20-4 用于控制脚本加载的属性

| 属性 | 说明 |
| :--- | :--- |
| Assembly | 指示包含要下载到客户端的脚本的程序集（该脚本位于其资源中）。 |
| IgnoreScriptPath | 布尔值，指示是否忽略在顶级 ScriptManager 级别可选设置的 ScriptPath 值。此属性默认设置为 false。 |
| Name | 要下载到客户端的脚本的名称。 |

您可以从程序集或磁盘文件引用脚本文件。使用磁盘文件有一个好处。从文件直接将脚本加载到内存中所需的工作较少，因此在性能方面有所提升。

从嵌入式 Web 资源获得的脚本引用由 ScriptResource.axd HTTP 处理程序提供服务。在 ASP.NET 中，此处理程序取代了一个老相识，即 WebResource.axd 处理程序——ASP.NET 的本机组件。有什么区别？除了提供脚本引用之外，ScriptResource.axd 处理程序还会为文件追加任何本地化的 JavaScript 资源类型，并支持复合脚本。

ScriptManager 允许您通过控件标记中的 <compositescript> 节，将多个注册的 JavaScript 文件合并为一次下载：

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
    <CompositeScript>
        <Scripts>
            <asp:ScriptReference Path="~/Scripts/Script1.js" />
            <asp:ScriptReference Path="~/Scripts/Script2.js" />
            <asp:ScriptReference Path="~/Scripts/Script3.js" />
        </Scripts>
    </CompositeScript>
</asp:ScriptManager>
```

复合脚本减少了浏览器请求的数量，从而缩短下载时间并减轻 Web 服务器的工作负载。

## 处理调试和发布脚本文件

ScriptManager 提供的一种额外免费服务（经典 <script> 标签不提供）是能够根据需要自动链接调试或发布脚本文件。ASP.NET 使用特殊的命名约定来区分调试和发布脚本文件。给定名为 script1.js 的发布脚本文件，其调试版本预期将作为 script1.debug.js 存储。

通常，调试脚本和发布脚本之间的主要区别在于，发布脚本会删除不必要的空白字符、注释、跟踪语句和断言。通常，在调试脚本和发布脚本之间切换链接的负担留给开发人员。ScriptManager 控件承担了这一负担，并基于上述命名约定区分调试和发布脚本。当 web.config 文件中 <compilation> 节的 debug 属性为 true 时，ScriptManager 控件会选择调试脚本。

## 脚本全球化

全球化是一种编程功能，指代码支持多种区域性的能力。服务器上处理的请求有多种方式来获取和设置当前区域性设置。例如，您可以使用 @Page 指令上的 Culture 属性、Page 类上的 Culture 属性，或者 web.config 文件中的 <globalization> 节。如何从 JavaScript 访问客户端上的相同信息？

当 EnableScriptGlobalization 属性为 true 时，ScriptManager 会发出适当的脚本代码，以设置客户端全局 Sys.CultureInfo 对象，JavaScript 类可以使用该对象以基于区域性的方式显示其内容。只有少数方法和少数 JavaScript 对象支持全球化。特别是，它适用于 Date、String 和 Number 类型的 localeFormat 方法。不过，自定义 JavaScript 类可以通过简单地调用这些方法或在其签名中接受 Sys.CultureInfo 对象来实现全球化。

## UpdatePanel 控件

部分呈现是围绕 UpdatePanel 控件的编程技术。在 ASP.NET 中，UpdatePanel 控件代表了 Ajax 的最短路径。它允许您向按照 ASP.NET Web Forms 经典编程模型编写的网站添加有效的 Ajax 功能。作为开发人员，您无需学习新技能，只需了解 UpdatePanel 控件的语法和语义即可。对现有页面的影响非常有限，对 JavaScript 的暴露也非常有限——在大多数常见情况下甚至为零。

您可能想知道部分呈现与经典回发有何不同。区别在于回发的实现方式——UpdatePanel 控件会拦截任何回发请求，并向同一页面 URL 发送带外请求以获取新的标记，而不是让浏览器执行完整页面刷新。接下来，当响应准备就绪时，它会更新 DOM 树。让我们来探讨该控件的编程接口。

## UpdatePanel 控件概览

UpdatePanel 控件是在 System.Web.Extensions 程序集中定义的容器控件。它专门属于 System.Web.UI 命名空间。虽然它在逻辑上与经典 ASP.NET Panel 控件相似，但 UpdatePanel 控件与经典面板控件在多个方面有所不同。特别是，它不继承自 Panel 且，

