
AJAX 控件工具包不属于 Visual Studio 2012 安装的一部分。该工具包可以通过 NuGet 包安装。在撰写本文时，最新版本是 4.1.60623，示例中使用的就是该版本。该工具包含许多服务器控件，这些控件以共享源代码的形式提供。

这些下载共同提供了一个功能丰富的框架，你可以使用它将 AJAX 功能添加到 ASP.NET Web 应用程序中。在接下来的章节中，你将了解 ASP.NET AJAX 的各个组件部分。其核心功能包含在两个部分中：AJAX 扩展和 AJAX 库。

## ASP.NET AJAX 扩展

ASP.NET AJAX 扩展包含在安装到 GAC 中的两个程序集中：

- System.Web.Extensions.dll — 该程序集包含 ASP.NET AJAX 功能，包括 AJAX 扩展和 AJAX 库 JavaScript 文件，这些文件可通过 ScriptManager 组件（稍后介绍）获得。
- System.Web.Extensions.Design.dll — 该程序集包含用于 AJAX 扩展服务器控件的 ASP.NET 设计器组件。此程序集由 Visual Studio 或 Visual Web Developer 中的 ASP.NET 设计器使用。

ASP.NET AJAX 的 AJAX 扩展组件大部分涉及启用部分页面回发和 Web 服务的 JSON 序列化。这包括各种 HTTP 处理程序组件和对现有 ASP.NET Framework 的扩展。所有这些功能都可以通过站点的 web.config 文件进行配置。还有一些类和特性可用于额外配置。但是，大多数配置是透明的，你很少需要更改默认值。

你与 AJAX 扩展的主要交互方式是使用服务器控件来为 Web 应用程序添加 Ajax 功能。其中有几个控件，你可以用它们以各种方式增强应用程序。下表展示了部分服务器端组件。这些组件将在本章后面演示。

| 控件 | 描述 |
|---|---|
| ScriptManager | 此控件是 ASP.NET AJAX 功能的核心，每个使用部分页面回发的页面都需要它。其主要目的是管理对 AJAX 库 JavaScript 文件的客户端引用，这些文件由 ASP.NET AJAX 程序集提供。AJAX 扩展服务器控件广泛使用 AJAX 库，这些控件都会生成自己的客户端代码。此控件还负责配置你要从客户端脚本调用的 Web 服务。默认情况下，通过 ScriptManager 控件，你可以生成客户端和服务器端类来透明地管理与 Web 服务的异步通信。你还可以使用 ScriptManager 控件来维护对你自己的 JavaScript 文件的引用。 |
| UpdatePanel | 这个极其有用的控件可能是你最常使用的 ASP.NET AJAX 控件。它类似于标准的 ASP.NET 占位符，可以包含任何其他控件。更重要的是，它还将页面的某个部分标记为可在部分页面回发中独立于页面其余部分更新的区域。UpdatePanel 控件中包含的任何导致回发的控件（例如 Button 控件）都不会导致整页回发。相反，它们会导致仅更新 UpdatePanel 内容的部分页面回发。在许多情况下，此控件就是你实现 AJAX 功能所需的全部。例如，你可以将 GridView 控件放在 UpdatePanel 控件中，该控件的任何分页、排序和其他回发功能都将在部分页面回发中发生。 |
| UpdateProgress | 此控件使您能够在部分页面回发进行时向用户提供反馈。你可以为此控件提供一个模板，该模板将在 UpdatePanel 更新时显示。例如，你可以使用浮动的 `<div>` 控件来显示“正在更新...”之类的消息，以便用户知道应用程序正在忙。请注意，部分页面回发不会使整个网页失效，页面将保持响应。 |
| Timer | ASP.NET AJAX Timer 控件提供了一种定期触发 UpdatePanel 更新的方法。你可以将此控件视为基于服务器的定时间隔。（如果 Timer 控件包含在 UpdatePanel 控件中，则每次触发 Timer 控件时都会更新 UpdatePanel。此控件还有一个关联事件，以便你可以执行定期的服务器端处理。） |
| AsyncPostBackTrigger | 你可以使用此控件从 UpdatePanel 之外的控件触发 UpdatePanel 更新。例如，你可以启用网页其他位置的下拉列表，使包含 GridView 控件的 UpdatePanel 进行更新。 |

AJAX 扩展还包含用于扩展现有 ASP.NET 服务器控件的 ExtenderControl 抽象基类。例如，ASP.NET AJAX 控件工具包中的各种类就使用它，你稍后将看到。

## AJAX 库

AJAX 库由 JavaScript 文件组成，这些文件用于启用 ASP.NET AJAX 的 Web 应用程序中的客户端代码。这些 JavaScript 文件包含许多功能，其中一些是增强 JavaScript 语言的通用代码，另一些则是特定于 Ajax 功能。AJAX 库包含相互构建的功能层，如下表所述。

| 层 | 描述 |
|---|---|
| 浏览器兼容性 | AJAX 库中最低级别的代码包含根据客户端 Web 浏览器映射各种 JavaScript 功能的代码。这是必要的，因为浏览器在实现 JavaScript 的方式上有所不同。通过提供此层，其他层中的 JavaScript 代码不会出现任何浏览器兼容性问题，你可以编写与浏览器无关的代码，这些代码将在所有客户端环境中运行。 |
| 核心服务 | 此层包含对 JavaScript 语言的增强，特别是使用 JavaScript 1.5 中的扩展的 OOP 功能。提供了命名空间、类、接口、继承和其他功能。这对于 C# 开发人员尤其重要，因为它使编写 JavaScript 代码更接近编写 .NET 代码（通过使用 C# 并鼓励可重用性）。 |
| 基类库 | 客户端基类库 (BCL) 包含许多 JavaScript 类，这些类为 AJAX 库层次结构中更远的类提供低级功能。这些类中的大多数并非设计为直接使用。 |
| 网络 | 网络层中的类使客户端代码能够异步调用服务器端代码。此层包含用于调用 URL 并在回调函数中响应结果的基本框架。在大多数情况下，这是你不会直接使用的功能；相反，你将使用包装此功能的类。此层还包含用于 JSON 序列化和反序列化的类。你将在客户端 Sys.Net 命名空间中找到大多数网络类。 |
| 用户界面 | 此层包含抽象化用户界面元素（如 HTML 元素和 DOM 事件）的类。你可以使用此层的属性和方法编写语言中立的 JavaScript 代码，以从客户端操作网页。用户界面类包含在 Sys.UI 命名空间中。 |
| 控件 | AJAX 库的最后一层包含最高级别的代码，提供 Ajax 行为和服务器控件功能。其中包括动态生成的代码，例如，你可以使用这些代码从客户端 JavaScript 代码调用 Web 服务。 |

你可以使用 AJAX 库来扩展和自定义启用 ASP.NET AJAX 的 Web 应用程序的行为，但务必注意，这不是必需的。即使不在应用程序中使用任何额外的 JavaScript，你也可以完成很多工作——只有当你需要更高级的功能时，它才成为必需。但是，如果你确实编写额外的客户端代码，你会发现自己使用 AJAX 库提供的功能会容易得多。

## ASP.NET AJAX 控件工具包

AJAX 控件工具包是附加服务器控件的集合，包括扩展程序控件，这些控件由 ASP.NET AJAX 社区编写。扩展程序控件使您能够向现有 ASP.NET 服务器控件添加功能，通常是通过将客户端行为与其关联。例如，AJAX 控件工具包中的一个扩展程序通过将“水印”文本放置在 TextBox 中来扩展 TextBox 控件，当用户尚未向文本框添加任何内容时，该文本会出现。此扩展程序控件在名为 TextBoxWatermark 的服务器控件中实现。

使用 AJAX 控件工具包，你可以为站点添加比核心下载中提供的功能多得多的功能。这些控件浏览起来也很有趣，它们很可能会为你提供大量有关增强 Web 应用程序的想法。但是，由于 AJAX 控件工具包与核心下载是分开的，因此你不应期望这些控件获得同等水平的支持。

## ASP.NET AJAX 网站示例

既然你已经了解了 ASP.NET AJAX 的组件部分，是时候开始研究如何使用它们来增强你的网站了。本节演示使用 ASP.NET AJAX 的 Web 应用程序如何工作，以及如何使用 ASP.NET AJAX 包含的各个功能方面。你从检查一个简单的应用程序开始，然后在后续部分中添加功能。

ASP.NET 网站模板包含所有 ASP.NET AJAX 核心功能。你还可以使用 AJAX 控件工具包网站模板（安装后）来包含 AJAX 控件工具包中的控件。就本示例而言，你可以创建一个名为 ProCSharpAjaxSample 的新 ASP.NET 空 Web 应用程序模板。

添加一个名为 Default.aspx 的 Web 窗体，并按如下所示修改其代码：

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="ProCSharpAjaxSample.Default" %>

<!DOCTYPE html>

<html>
<head runat="server">
    <title>Pro C# ASP.NET AJAX Sample</title>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ScriptManager ID="ScriptManager1" runat="server" />
        <div>
```

