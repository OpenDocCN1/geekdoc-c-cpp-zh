

## 处理回发页面

大多数 ASP.NET 页面都会执行回发。让我们来看看图 18-8 中的页面。该页面的缓存持续时间为，例如，30 秒，但其实际输出取决于用户每次显示页面时所做的选择。下拉列表（名为 Countries）具有自动回发功能，每当更改选择时，它都会针对同一页面发出 POST 请求。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_788_0.png)

图 18-8 要正确缓存会回发的页面，需要按一个或多个参数对其进行变化。

当 VaryByParam 设置为 None 时，你需要等待 30 秒（或无论缓存持续时间是多少）才能处理你的国家选择。这有点令人沮丧：无论你做出什么选择，它都会被欣然忽略，并且显示相同的页面。

从这场讨论中，两点显而易见。首先，与交互式页面相比，静态内容页面更适合缓存。其次，回发机制会返回一堆表单参数。你需要按其中最关键的参数对页面的缓存副本进行变化。按所选国家进行变化正是我们需要的。接下来的指令将每个特定于国家的页面存储 30 秒：

```
<%@ OutputCache VaryByParam="Countries" Duration="30" %>
```

归根结底，为交互式页面启用页面输出缓存可能并非毫无痛苦。对于描述产品、客户或新闻等相对静态的页面，则是免费且毫无痛苦的。

> **注意** 已缓存的 ASP.NET 页面比已处理的页面提供得更快，但不如静态 HTML 页面快。但是，如果 ASP.NET 页面在 IIS 中内核缓存，则响应时间几乎相同。不幸的是，IIS 不会在其内核级缓存中存储通过 POST 动词请求的 ASP.NET 页面，更重要的是，带有 VaryByParam 或 VaryByHeader 的页面。归根结底，回发页面在 IIS 内核中被缓存的机会非常少。它们在 ASP.NET 缓存、下游缓存服务器中缓存，或者两者都有。

## 按标头变化

VaryByHeader 属性和 HttpCachePolicy 的 VaryByHeaders 属性允许你根据指定的一个或多个 HTTP 标头的值缓存页面的多个版本。

如果要按多个标头缓存页面，请包含一个由分号分隔的标头名称列表。如果要为每个不同的标头值缓存页面的不同版本，请将 VaryByHeader 属性设置为星号（*）。例如，以下声明根据浏览器接受的语言缓存一分钟的页面。每种语言都会有页面输出的不同缓存副本。

```
<%@ OutputCache Duration="60" VaryByParam="None"
VaryByHeader="Accept-Language" %>
```

如果你选择以编程方式，以下是利用 HttpCachePolicy 类的 VaryByHeaders 属性的代码：

```
Response.Cache.VaryByHeaders["Accept-Language"] = true;
```

如果要以编程方式按所有 HTTP 标头名称对缓存中的页面进行变化，请使用 HttpCacheVaryByHeaders 类的 VaryByUnspecifiedParameters 方法：

```
HttpCacheVaryByHeaders.VaryByUnspecifiedParameters();
```

前面的代码等同于将星号与 VaryByHeader 属性一起使用。

## 按自定义字符串变化

@OutputCache 指令中的 VaryByCustom 属性允许你按自定义字符串的值变化页面输出版本。你分配给 VaryByCustom 属性的字符串仅表示用于变化页面输出的算法的描述。然后，该字符串会传递给 global.asax 文件中的 GetVaryByCustomString 方法（如果有）。该方法接受该字符串并返回特定于请求的另一个字符串。让我们来看一个具体示例——按请求页面的设备类型变化页面。例如，你将字符串 device 与 VaryByCustom 属性一起使用：

```
<%@ OutputCache Duration="60" VaryByParam="None" VaryByCustom="device" %>
```

接下来，你在 global.asax 文件中添加应用程序特定的 GetVaryByCustomString 方法。以下是可能的实现：

```
public override String GetVaryByCustomString(HttpContext context, String custom)
{
    if (custom == "device")
        return context.Request.Browser.Type;
    return base.GetVaryByCustomString(context, custom);
}
```

页面输出按用户代理字符串变化。只要信息可通过 HttpContext 类获取，你就可以使用任何其他自定义信息。你不能使用仅在页面加载时才知晓的信息，例如主题。如果自定义 HTTP 模块将信息存储在 HttpContext 对象的 Items 集合中，并且 HTTP 模块在解析页面输出缓存的请求之前触发，则可以使用自定义 HTTP 模块收集的自定义信息。

幸运的是，刚才描述的功能——按用户代理字符串变化页面——自 ASP.NET 1.0 起就原生可用。唯一的区别是它使用关键字 browser 而不是 device。换句话说，以下代码完全可接受，并利用基础 HttpApplication 类上的 GetVaryByCustomString 实现：

```
<%@ OutputCache Duration="60" VaryByParam="None" VaryByCustom="browser" %>
```

如果你不喜欢声明式方法，可以在 HttpCachePolicy 类上使用 SetVaryByCustom 方法：

```
Response.Cache.SetVaryByCustom("browser");
```

## 缓存 ASP.NET 页面的部分内容

缓存 Web 页面输出的功能为你的编程工具箱增添了大量功能，但有时缓存整个页面内容是不可能的，或者不切实际。事实上，有些页面由缓存能力截然不同的部分组成。在这些情况下，能够缓存页面的部分内容是一种令人难以置信的附加价值。

如果缓存整个页面不切实际，你始终可以选择部分缓存。部分缓存利用 ASP.NET 用户控件的概念——即继承页面多个功能的小型嵌套页面。特别是，用户控件可以根据浏览器、GET 和 POST 参数以及特定属性集的值单独缓存。

让我们先快速介绍一下用户控件。

## 用户控件到底是什么？

用户控件是保存为具有 .ascx 扩展名的独立文件的 Web 窗体。用户控件与页面之间的相似性并非巧合。创建用户控件的方式与创建 Web 窗体非常相似，用户控件由服务器和客户端控件的任意组合构成，并通过服务器和客户端脚本代码缝合在一起。创建后，用户控件可以像任何其他服务器控件一样插入 ASP.NET 页面。ASP.NET 页面将用户控件视为原子、封装的组件，并像使用任何其他内置 Web 控件一样使用它。

用户控件的内部内容对宿主页面是隐藏的。但是，用户控件可以定义公共编程接口，并通过属性、方法和事件过滤对其组成控件的访问。

用户控件和页面有太多共同点，因此将页面或其部分转换为用户控件并非什么大不了的事。你将感兴趣的页面部分复制到新的 .ascx 文件中，并确保用户控件不包含以下任何标记：<html>、<body> 或 <form>。你通过关联代码隐藏文件（或 <script runat="server"> 块）来编码用户控件的预期行为，从而完成工作。最后，你添加 @Control 指令来代替 @Page 指令。以下是用户控件的示例：

```
<%@ Control Language="C#" CodeBehind="Message.ascx.cs" Inherits="Message" %>
<span style="color:<%= ForeColor%>"><%= Text%></span>
```

以下是相关的代码隐藏类：

```
public partial class Message : System.Web.UI.UserControl
{
    public String ForeColor;
    public String Text;
}
```

要将用户控件插入 ASP.NET 页面，请在设计模式下将其从项目拖到 Web 窗体上。Visual Studio .NET 将用户控件注册到页面，并为你准备好环境以开始添加代码。

```
<%@ Page Language="C#" CodeBehind="Test.aspx.cs" Inherits="TestUserCtrl" %>
<%@ Register Src="Message.ascx" TagName="Message" TagPrefix="x" %>
<html><body>
<form id="form1" runat="server">
    <x:Message ID="Message1" runat="server" />
</form>
</body></html>
```

在页面代码隐藏类中，你像使用任何其他服务器控件一样使用 Message1 变量：

```
protected void Page_Load(Object sender, EventArgs e)
{
    Message1.ForeColor = "blue";
    Message1.Text = "Hello world";
}
```

