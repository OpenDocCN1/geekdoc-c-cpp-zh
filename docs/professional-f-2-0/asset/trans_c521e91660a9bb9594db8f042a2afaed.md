

## For 操作

最后一个操作名为 For，因为它在可视化可能读取 /Forecast/For?someQuery 的 URL 时很有帮助。For 的工作是实际渲染用户感兴趣的预报。事实证明，实现此目的的方法其实相当简单：

```
member forecastController.For(locationQuery:string) =
    locationQuery
    |> YahooForecastRepository.GetForecastByLocation
    |> YahooForecastController.View
```

同样，预期 locationQuery 将作为参数从视图传递。仓库知道如何根据查询检索单个预报，因此最简单的做法是将查询管道传入仓库，从而提供预报。然后将该结果管道传入 View，该 View 大概以这种方式构建来渲染领域对象。

当然，关于直接在视图上渲染领域对象，存在几种观点。对于像本例这样简单的情况（对象并不十分复杂），这种做法工作良好。然而，有时，人们可能希望将比完整领域对象更不复杂的对象发送到视图。在这些情况下，表示对象、ViewModel 或其他抽象可以派上用场。但是，即使存在这些对象之一，它也应当明确位于 MVC 框架的领域模型部分，而不是控制器中，以免你不小心最终得到一个“臃肿控制器”，这通常是一种代码异味，发生在混合了领域和控制器关注点时。

## 创建一些视图帮助程序

需要注意的是，视图尚未完全准备好实现。需要做一些事情才能让领域对象在视图中很好地渲染。Attire 和 SkyType 对象虽然确实处于对领域逻辑有用的良好形式中，但没有可靠的方法将其转换为字符串。当然，我们可以检查它们的类型并基于此输出字符串，但即便如此，仍然需要一种方法将类似“Partly Cloudy”的内容转换为，比如说，“Partly Cloudy”，或者如果网站需要以西班牙语渲染，则转换为“Parcialmente Nublado”。

将此类视图特定关注点放在主控制器或模型的同一位置是不良做法，因此为了保持关注点分离，请将这些内容放在项目名为 ViewHelpers 的单独区域中。第一个新文件将帮助我们渲染各种 SkyType 值：

![](img/1a8325e3442402ea66a50047eacf6e46_342_0.png)

```
module SkyTypeRenderer
    open FSharpBook.Models

let ToWeatherString sky =
    match sky with
    | Sunny -> "Sunny"
    | Overcast -> "Overcast"
    | PartlyCloudy -> "Partly Cloudy"
    | Snow -> "Snow"
    | Rain -> "Rain"
    | Hurricane -> "Hurricane"
    | Zombies -> "Oh NO! ZOMBIES!!!"

let ToImageFileName sky =
    match sky with
    | PartlyCloudy -> "PartlyCloudy"
    | Zombies -> "Zombies"
    | _ -> "ToWeatherString sky"
```

代码片段 SkyTypeRenderer.fs

第一个文件允许我们完成两项视图特定的操作。它为 `sky` 的每个状态创建一个 `string`（以便在特定视图中渲染），并将天气类型映射到文件名，在处理特定视图时，这些文件名又是已知的。

第二个文件将帮助将各种 `Attire` 定义映射到字符串：

```
module AttireRenderer
open FSharpBook.Models

let ToAttireString attire =
    match attire with
    | Bikini -> "Bikini"
    | Normal -> "Normal"
    | LightJacket -> "Light Jacket"
    | Coat -> "Coat"
    | Raincoat -> "Raincoat"
    | Parka -> "Parka"
    | BodyArmor -> "Body Armor"
```

代码片段 AttireRenderer.fs

当然，在生产系统中，这里使用这些渲染器所做的工作，最好是使用特定于区域设置的资源文件来完成，这样在系统国际化时，通过替换适当的资源，国际化工作会更容易完成。

## 创建视图

如果一切做得正确，视图中几乎不应该有代码，除非是少数非常简单的绑定帮助程序。这种系统的圣杯是一个完全没有代码的视图。也就是说，视图应由用户界面设计师负责的标记组成，而任何此类设计师难以理解的内容都应放在其他类型的组件中。

示例站点有两个视图。当用户访问默认页面时呈现的 Index 视图，以及显示结果的结果视图（在此例中为 for.aspx）。Index 视图（Index.aspx）非常简单：

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage" %>

<asp:Content ID="titleContent" ContentPlaceHolderID="TitleContent" runat="server">
    Forecast The simplest weather forecast system in the Universe!
</asp:Content>

<asp:Content ID="mainContent" ContentPlaceHolderID="MainContent" runat="server">
<div id="queryText">
<% using (Html.BeginForm("DoQuery", "forecast", FormMethod.Post)) { %>
    I want to know the weather forecast for:
    <%= Html.TextBox("LocationQuery") %>
    <input type="submit" value="Get Forecast" />
<% } %>
</div>
</asp:Content>
```

*代码片段 Views/Forecast/Index.aspx*

值得注意的是，此处少量代码是用 C# 编写的，而不是 F#。虽然可能可以让标记在 F# 中工作，但这需要大量使用 `web.config` 文件的工作，并且在撰写本文时，当然并不开箱即用。鉴于本意就是要尽量减少视图中的代码，在此情况下，决定将仅限视图的代码保留在 C# 中——但尽可能少写。

坦率地说，此处的代码做的事情很少。正在使用框架中的简单帮助程序来生成一些 HTML 代码。`Html.BeginForm` 是用于输出表单元素的框架帮助程序函数；`Html.TextBox` 对表示文本框的 Input 元素做同样的事情。此处真正需要做的只是指定要提交到的控制器以及预期的操作。我们也可以同样轻松地编写：

```
<form action="/forecast/DoQuery" method="post">
```

当然，使用帮助程序的好处是，它可以帮助确保输出正确，因为如果我们处于从虚拟目录运行网站的情况，前面的代码可能不正确。话虽如此，也可能存在设计师希望对输出有更多控制并选择编写原始 HTML 的情况。鉴于 HTML 帮助程序的唯一职责是输出格式适当的 HTML，让 HTML 设计师手动编码它不会破坏网站。

预报视图的代码稍微复杂一些，但并不糟糕：

![](img/1a8325e3442402ea66a50047eacf6e46_344_0.png)

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage" %>

<%@ Import Namespace="FSharpBook" %>
<%@ Import Namespace="FSharpBook.Models" %>

<asp:Content ID="titleContent" ContentPlaceHolderID="TitleContent" runat="server">
    <%
        var forecastModel = (Forecast) ViewData.Model;
    %>
    Forecast for <%= forecastModel.Location %>
</asp:Content>

<asp:Content ID="mainContent" ContentPlaceHolderID="MainContent" runat="server">
    <%
        var forecastModel = (Forecast) ViewData.Model;
    %>
    <table><tr>
    <td>
<div id="weatherIcon">
    <img src="../../Content/<%= 
    SkyTypeRenderer.ToImageFileName(forecastModel.Skies) %>.gif" alt="<%= 
    SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %> Graphic" />
</div>
<div id="weatherText">
    <%= SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %>
</div>
<td>
<td>
<td>
<div id="weatherIntroText">We are forecasting that the weather in <%= 
forecastModel.Location %> will be:</div>
<div id="averageTemperatureDisplay">
    <%= forecastModel.AverageTemperature %> degrees with <%= 
    SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %>
</div>
<div>
    Consider wearing <%= AttireRenderer.ToAttireString(forecastModel.ToAttire()) %>
</div>
<tr>
</tr>
<%= Html.ActionLink("Back to Index","Index","Forecast") %>
</asp:Content>
```

代码片段 Views/Forecast/For.aspx

同样，这是用 C# 完成的，但使用了最少量的可执行代码。页面的标题部分以用户友好的标题开头，以便当最终用户打开多个浏览器窗口时，他们会知道哪个是预报页面。ViewData.Model 携带一个对象，表示页面应绑定到的内容。在此情况下，为了使其正常工作，对模型的强类型引用很有用：

```
<% var forecastModel = (Forecast) ViewData.Model; %>
```

这允许编写以下设置标题文本的片段：

```
Forecast for <%= forecastModel.Location %>
```

页面主体需要稍微多一些工作。请注意，每个页面内容区域（由 <asp:Content> 标记分隔）都有独立的作用域，因此有必要再次为 forecastModel 放入强类型声明：

```
<% var forecastModel = (Forecast) ViewData.Model; %>
```

遇到的第一段代码是用于显示天气图标的。视图帮助程序有一个提供文件名的例程。页面将利用它来提供用于显示图像的 HTML：

```
<div id="weatherIcon">
    <img src="../../Content/<%= 
    SkyTypeRenderer.ToImageFileName(forecastModel.Skies) %>.gif" alt="<%= 
    SkyTypeRenderer.ToWeatherString(forecastModel.Skies) %> Graphic" />
</div>
```

