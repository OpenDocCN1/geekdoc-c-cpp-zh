

```
<asp:Label runat="server" ID="ResultLabel" />
<br />
<asp:Label
    runat="server"
    Text="Panel render time: <%=DateTime.Now.ToLongTimeString() %>"
    />
</small>
</ContentTemplate>
<asp:UpdatePanel runat="server" ID="UpdateProgress1">
<ProgressTemplate>
<div style="position: absolute; left: 100px; top: 200px;
    padding: 40px 60px 40px 60px; background-color: lightyellow;
    border: black 1px solid; font-weight: bold; font-size: larger;
    filter: alpha(opacity=90); opacity: .90;"></div>
</ProgressTemplate>
</asp:UpdateProgress>
<asp:UpdateProgress>
<small><%=DateTime.Now.ToLongTimeString() %></small>
</form>
</body>
</html>
```

代码片段 PCSAjaxWebSite1/Default.aspx

切换到设计视图（请注意，UpdatePanel 和 UpdateProgress 等 ASP.NET AJAX 控件拥有可视设计器组件），双击 Calculate 按钮以添加事件处理程序。按如下所示修改代码：

```
protected void GoButton_Click(object sender, EventArgs e)
{
    int maxValue = 0;
    System.Text.StringBuilder resultText = new System.Text.StringBuilder();
    if (int.TryParse(MaxValue.Text, out maxValue))
    {
        for (int trial = 2; trial <= maxValue; trial++)
        {
            bool isPrime = true;
            for (int divisor = 2; divisor <= Math.Sqrt(trial); divisor++)
            {
                if (trial % divisor == 0)
                {
                    isPrime = false;
                    break;
                }
            }
            if (isPrime)
            {
                resultText.AppendFormat("{0} ", trial);
            }
        }
    }
    else
    {
        resultText.Append("Unable to parse maximum value.");
    }
    ResultLabel.Text = resultText.ToString();
}
```

代码片段 PCSAjaxWebSite1/Default.aspx.cs

保存修改并按 F5 运行项目。如果出现提示，请在 web.config 中启用调试。

当网页如图 41-14 所示出现时，请注意显示的两个呈现时间相同。

单击 Calculate 按钮以显示小于或等于 2500 的素数。除非您在运行缓慢的机器，否则这应该几乎是瞬间完成的。请注意，呈现时间现在不同了——只有 UpdatePanel 中的时间发生了变化。

最后，在最大值后添加一些零以引入处理延迟（在快速 PC 上大约添加三个零即可），然后再次单击 Calculate 按钮。这一次，在显示结果之前，请注意 UpdateProgress 控件显示一个半透明的反馈消息，如图 41-15 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1287_0.png)

## 图 41-14

![](img/70ec1e507fa16a933b9a183760a019c9_1287_1.png)

## 图 41-15

在应用程序更新期间，页面保持响应。例如，您可以滚动页面。

> 请注意，当更新完成时，浏览器的滚动位置会设置为单击 Calculate 之前的位置。在大多数情况下，当部分页面更新执行速度很快时，这对可用性非常有利。

关闭浏览器以返回到 Visual Studio。

## ASP.NET AJAX 启用的网站配置

ASP.NET AJAX 所需的大部分配置默认已为您提供，只有在您想要更改这些默认设置时，才真的需要向 web.config 添加内容。例如，您可以添加 <system.web.extensions> 节以提供其他配置。使用此节可添加的大部分配置都涉及 Web 服务，并包含在名为 <webServices> 的元素中，而该元素又放置在 <scripting> 元素内。首先，您可以添加一个节以通过 Web 服务启用对 ASP.NET 身份验证服务的访问（如果需要，可以在此处选择强制使用 SSL）：

```xml
<system.web.extensions>
    <scripting>
        <webServices>
            <authenticationService enabled="true" requireSSL="true" />
        </webServices>
    </scripting>
</system.web.extensions>
```

接下来，您可以启用并配置通过配置文件 Web 服务访问 ASP.NET 个性化功能：

```xml
<profileService enabled="true"
    readAccessProperties="propertyname1,propertyname2"
    writeAccessProperties="propertyname1,propertyname2" />
```

最后一个与 Web 服务相关的设置是用于启用和配置通过角色 Web 服务访问 ASP.NET 角色功能：

```xml
<roleService enabled="true" />
</webServices>
```

最后，<system.web.extensions> 节可以包含一个元素，用于为异步通信配置压缩和缓存：

```xml
<scriptResourceHandler enableCompression="true" enableCaching="true" />
</scripting>
</system.web.extensions>
```

## AJAX 控件工具包的其他配置

要使用 AJAX 控件工具包中的控件，可以将以下配置添加到 web.config：

```xml
<controls>
    ...
    <add namespace="AjaxControlToolkit" assembly="AjaxControlToolkit" />
    <tagPrefix="ajaxToolkit" />
</controls>
```

这将工具包控件映射到 ajaxToolkit 标记前缀。这些控件包含在 AjaxControlToolkit.dll 程序集中，该程序集应位于 Web 应用程序的 /bin 目录中。

或者，您可以使用 <%@ Register %> 指令在单个网页上单独注册控件：

```xml
<%@ Register Assembly="AjaxControlToolkit" Namespace="AjaxControlToolkit"
    TagPrefix="ajaxToolkit" %>
```

## 添加 ASP.NET AJAX 功能

向网站添加 Ajax 功能的第一步是在网页中添加 ScriptManager 控件。接下来，添加 UpdatePanel 等服务器控件以启用部分页面呈现，并添加 AJAX 控件工具包中提供的动态控件等，为您的应用程序增加易用性和炫目效果。您还可以添加客户端代码，并可以使用 AJAX 库来进一步协助自定义和增强应用程序的功能。

在本节中，您将了解可以使用服务器控件添加的功能。本章后面将介绍客户端技术。

## ScriptManager 控件

如前所述，使用部分页面回发和 ASP.NET AJAX 功能的其他几个方面的所有页面都必须包含 ScriptManager 控件。

> 确保 Web 应用程序中的所有页面都包含 ScriptManager 控件的一个好方法是将此控件添加到应用程序使用的母版页（或母版页）中。

除了启用 ASP.NET AJAX 功能外，您还可以使用属性来配置此控件。其中最简单的属性是 EnablePartialRendering，默认值为 true。如果将此属性设置为 false，则将禁用所有异步回发处理（例如 UpdatePanel 控件提供的处理）。例如，如果您想将 AJAX 启用的网站与传统网站进行比较（也许您正在向经理演示），这会很有用。

您可以出于多种原因使用 ScriptManager 控件，例如以下常见情况：

- 确定服务器端代码是否作为部分页面回发的结果被调用
- 添加对其他客户端 JavaScript 文件的引用
- 返回 Web 服务
- 将错误消息返回到客户端

以下各节将介绍这些配置选项。

## 检测部分页面回发

ScriptManager 控件包含一个名为 IsInAsyncPostBack 的布尔属性。您可以在服务器端代码中使用此属性来检测部分页面回发是否正在进行。请注意，页面的 ScriptManager 实际上可能位于母版页上。与其通过母版页访问此控件，不如使用静态 GetCurrent() 方法获取当前 ScriptManager 实例的引用，例如：

```
ScriptManager scriptManager = ScriptManager.GetCurrent(this);
if (ScriptManager == null || scriptManager.IsInAsyncPostBack)
{
    // Code to execute for partial-page postbacks.
}
```

您必须向 GetCurrent() 方法传递对 Page 控件的引用。例如，如果在 ASP.NET 网页的 Page_Load() 事件处理程序中使用此方法，可以将 this 用作 Page 引用。另外，请记住检查 null 引用以避免异常。

## 客户端 JavaScript 引用

与其将代码添加到 HTML 页面标题或页面上的 <script> 元素中，不如使用 ScriptManager 类的 Scripts 属性。这将集中管理您的脚本引用，并使其更易于维护。您可以通过向 <UpdatePanel> 控件元素添加子 <Scripts> 元素，然后向 <Scripts> 添加 <asp:ScriptReference> 子控件元素来以声明方式执行此操作。您使用 ScriptReference 控件的 Path 属性来引用自定义脚本。

以下示例演示如何向 Web 应用程序根文件夹中的名为 MyScript.js 的自定义脚本文件添加引用：

```xml
<asp:ScriptManager runat="server" ID="ScriptManager1">
    <Scripts>
        <asp:ScriptReference Path="~/MyScript.js" />
    </Scripts>
</asp:ScriptManager>
```

