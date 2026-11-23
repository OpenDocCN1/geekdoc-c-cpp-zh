

## AJAX Extensions

ASP.NET AJAX 功能包含在安装在 GAC 中的两个程序集中：

- System.Web.Extensions.dll — 此程序集包含 ASP.NET AJAX 功能，包括 AJAX 扩展和 AJAX 库 JavaScript 文件，这些文件可通过 ScriptManager 组件（稍后将介绍）使用。

- System.Web.Extensions.Design.dll — 此程序集包含 AJAX 扩展服务器控件的 ASP.NET 设计器组件。这由 Visual Studio 或 Visual Web Developer 中的 ASP.NET 设计器使用。

ASP.NET AJAX 中的 AJAX 扩展组件大部分涉及启用部分页面回发和 Web 服务的 JSON 序列化。这包括各种 HTTP 处理程序组件以及对现有 ASP.NET 框架的扩展。所有这些功能都可以通过网站的 web.config 文件进行配置。还有可用于其他配置的类和属性。但是，大部分配置都是透明的，您很少需要更改默认值。

您与 AJAX 扩展的主要交互将是使用服务器控件向 Web 应用程序添加 AJAX 功能。有几个这样的控件，您可以用它们以各种方式增强应用程序。下表显示了服务器端组件的选择。您将在本章后面看到这些组件的实际应用。

| 控件 | 说明 |
| :--- | :--- |
| ScriptManager | 此控件是 ASP.NET AJAX 功能的核心，并且是每个使用部分页面回发的页面所必需的。其主要目的是管理对 AJAX 库 JavaScript 文件的客户端引用，这些文件由 ASP.NET AJAX 程序集提供。AJAX 库被 AJAX 扩展服务器控件广泛使用，这些控件都会生成自己的客户端代码。此控件还负责配置您打算从客户端代码访问的 Web 服务。通过向 ScriptManager 控件提供 Web 服务信息，您可以生成客户端和服务器端类，以透明地管理与 Web 服务的异步通信。您还可以使用 ScriptManager 控件维护对您自己的 JavaScript 文件的引用。 |
| UpdatePanel | UpdatePanel 控件是一个非常有用的控件，可能是您最常使用的 ASP.NET AJAX 控件。此控件充当标准 ASP.NET 占位符，可以包含任何其他控件。更重要的是，它还将页面的一部分标记为可以独立于页面其余部分更新的区域，在部分页面回发中。由 UpdatePanel 控件包含且会导致回发的任何控件（例如 Button 控件）都不会导致完整页面回发。相反，它们会启动部分页面回发，只会更新 UpdatePanel 的内容。在许多情况下，此控件就是您实现 Ajax 功能所需的全部内容。例如，您可以将 GridView 控件放在 UpdatePanel 控件中，该控件的任何分页、排序和其他回发功能都将在部分页面回发中进行。 |
| UpdateProgress | 此控件使您能够在部分页面回发进行时向用户提供反馈。您可以为该控件提供一个模板，当 UpdatePanel 正在更新时将显示该模板。例如，您可以使用浮动 <div> 控件显示诸如“正在更新...”之类的消息，以便用户知道应用程序正忙。请注意，部分页面回发不会干扰网页的其余部分，网页其余部分将保持响应。 |
| Timer | ASP.NET AJAX Timer 控件是一种有用的方法，可导致 UpdatePanel 控件定期更新。您可以配置此控件以定期间隔触发回发。如果此控件包含在 UpdatePanel 控件中，则每次触发 Timer 控件时都会更新 UpdatePanel。此控件还具有关联事件，以便您可以执行定期的服务器端处理。 |
| AsyncPostBackTrigger | 您可以使用此控件从不包含在 UpdatePanel 中的控件触发 UpdatePanel 更新。例如，您可以启用网页其他位置的下拉列表，以导致包含 GridView 控件的 UpdatePanel 更新。 |

AJAX 扩展还包括用于扩展现有 ASP.NET 服务器控件的 ExtenderControl 抽象基类。例如，这由 ASP.NET AJAX 控件工具包中的各种类使用，您将很快看到。

## AJAX 库

AJAX 库由 ASP.NET AJAX 启用的 Web 应用程序中客户端代码使用的 JavaScript 文件组成。这些 JavaScript 文件中包含了大量功能，其中一些是增强 JavaScript 语言的通用代码，另一些则特定于 AJAX 功能。AJAX 库包含相互构建的功能层，如下表所示。

| 层 | 说明 |
|---|---|
| 浏览器兼容性 | AJAX 库中最低级别的代码由根据客户端 Web 浏览器映射各种 JavaScript 功能的代码组成。这是必要的，因为不同浏览器中 JavaScript 的实现存在差异。通过提供此层，其他层中的 JavaScript 代码不必担心浏览器兼容性，您可以编写在所有客户端环境中都能工作的浏览器中立代码。 |
| 核心服务 | 此层包含对 JavaScript 语言的增强，特别是 OOP 功能。通过使用此层中的代码，您可以使用 JavaScript 脚本文件定义命名空间、类、接口和枚举。这对 C# 开发人员特别感兴趣，因为它使编写 JavaScript 代码更像编写 .NET 代码（通过使用 C# 并鼓励可重用性）。 |
| 基类库 | 客户端基类库 (BCL) 包含许多 JavaScript 类，为 AJAX 库层次结构中更下层的类提供低级功能。这些类中的大多数不打算直接使用。 |
| 网络 | 网络层中的类使客户端代码能够异步调用服务器端代码。此层包括对 URL 进行调用并在回调函数中响应结果的基本框架。在大多数情况下，这也是您不会直接使用的功能；相反，您将使用封装此功能的类。此层还包含用于 JSON 序列化和反序列化的类。您会在客户端 Sys.net 命名空间中找到大多数网络类。 |
| 用户界面 | 此层包含抽象用户界面元素（例如 HTML 元素和 DOM 事件）的类。您可以使用此层的属性和方法编写浏览器中立的 JavaScript 代码，从客户端操作网页。用户界面类包含在 Sys.UI 命名空间中。 |
| 控件 | AJAX 库的最后一层包含最高级别的代码，提供 Ajax 行为和服务器控件功能。这包括您可以使用的动态生成的代码，例如，从客户端 JavaScript 代码调用 Web 服务。 |

您可以使用 AJAX 库来扩展和自定义 ASP.NET AJAX 启用的 Web 应用程序的行为，但请注意，您不必这样做。您可以在不使用任何其他 JavaScript 的情况下走得很远——只有在需要更高级功能时才会成为要求。但是，如果您确实编写了其他客户端代码，您会发现使用 AJAX 库提供的功能要容易得多。

## ASP.NET AJAX 控件工具包

AJAX 控件工具包是由 ASP.NET AJAX 社区编写的其他服务器控件的集合，包括扩展器控件。扩展器控件是使您能够向现有 ASP.NET 服务器控件添加功能的控件，通常是通过将客户端行为与其关联。例如，AJAX 控件工具包中的一个扩展器通过在 TextBox 中放置“水印”文本来扩展 TextBox 控件，当用户尚未向文本框添加任何内容时，该文本会出现。此扩展器控件在名为 TextBoxWatermark 的服务器控件中实现。

您可以使用 AJAX 控件工具包为网站添加比核心下载中更多的功能。这些控件仅供浏览也很有趣，可能会为您提供大量关于增强 Web 应用程序的想法。但是，由于 AJAX 控件工具包与核心下载是分开的，您不应期望对这些控件获得相同级别的支持。

## ASP.NET AJAX 网站示例

现在您已经了解了 ASP.NET AJAX 的组成部分，是时候开始了解如何使用它们来增强您的网站了。在本节中，您将了解使用 ASP.NET AJAX 的 Web 应用程序的工作原理，以及如何使用 ASP.NET AJAX 包含的各种功能方面。您将从检查一个简单的应用程序开始，然后在后续部分中添加功能。

ASP.NET 网站模板包含所有 ASP.NET AJAX 核心功能。您还可以使用 AJAX 控件工具包网站模板（安装后）来包含 AJAX 控件工具包中的控件。为此示例，您可以在 C:\ProSharp\Chapter41 目录中创建一个使用空网站模板的新网站，名为 C5AjaxWebSite1。

添加名为 Default.aspx 的 Web 窗体，并按如下修改其代码：

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Untitled ASP.NET AJAX Sample</title>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ScriptManager ID="ScriptManager1" runat="server" />
        <div>
            <h1>Pro C# ASP.NET AJAX Sample</h1>
            <p>This sample provides a list of primes up to a maximum value.</p>
            <asp:TextBox ID="MaxValueTextBox" runat="server" />
            <asp:TextBox runat="server" ID="MaxValue" Text="2500" />
            <br />
            <asp:UpdatePanel runat="server" ID="ResultPanel">
                <ContentTemplate>
                    <asp:Button runat="server" ID="GoButton" Text="Calculate " />
                    <br />
```

