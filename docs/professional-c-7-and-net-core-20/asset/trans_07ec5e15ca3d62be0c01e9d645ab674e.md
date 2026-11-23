

```
@using RazorPagesSample.Models

@{
    ViewData["Title"] = "Inline";
}

@functions
{
    public class InlinePageModel : PageModel
    {
        private readonly BooksContext _context;
        public InlinePageModel(BooksContext context) => _context = context;
        public void OnGet()
        {
            bool created = _context.Database.EnsureCreated();
            if (created) SeedBooks();
            Books = _context.Books.ToList();
        }
        public IEnumerable<Books> Books { get; set; }
    }
}
/*...*/
@* ... *@
```

需要对带有 Razor 代码的 HTML 部分进行小幅度更改。由于 Books 和 Message 属性无法直接访问，因此需要使用 Model 属性（即由 @model 指令创建的属性）（代码文件 RazorPagesSample/Pages/InlineWithClasses.cshtml）：

```
@foreach (var book in Model.Books)
{
    <tr>
        <td>@book.Title</td>
        <td>@book.Publisher</td>
    </tr>
}
```

经过此更改，在 CSHTML 文件中定义 InlinePageModel，与之前的示例相比，C# 代码量有所增加。不过，现在只需一个小步骤即可将此代码移至代码隐藏文件，如下一节所示。

## 使用代码隐藏

创建 Razor 页面时，可以选择生成 PageModel 类选项。这将与 CodeBehind.cshtml 一起创建代码隐藏文件 CodeBehind.cshtml.cs。CSHTML 文件使用 @model 指令引用代码隐藏文件中的类型。此文件中没有 @functions 声明（代码文件 RazorPagesSample/Pages/CodeBehind.cshtml）：

```
@page
@model RazorPagesSample.Pages.CodeBehindModel
@{
    ViewData["Title"] = "Code Behind";
}
<h2>Code Behind Razor Page Sample</h2>
@* ... *@
```

代码隐藏文件包含与内联类相同的代码；除了类名之外，不需要进行代码更改（代码文件 RazorPagesSample/Pages/CodeBehind.cshtml.cs）：

```
public class CodeBehindModel : PageModel
{
    private readonly BooksContext _context;
    public CodeBehindModel(BooksContext context) => _context = context;
    public void OnGet()
    {
        bool created = _context.Database.EnsureCreated();
        if (created) SeedBooks();
        Books = _context.Books.ToList();
    }
    //...
}
```

通过这种拆分为两个文件，C# 代码和 HTML 代码被分离。不再需要一个调用多个视图的控制器，而是将页面功能放在附近。

## 页面参数

借助 Razor Pages 的简单路由功能，你需要一种传递参数的方法。这就是 @page 指令提供的功能：你可以在以下代码片段中将参数添加为类型为 int 的可选 id 参数（代码文件 RazorPagesSample/Pages/WithParameter.cshtml）：

```
@page "{id:int}"
```

若要检索参数，可以修改 OnGet 方法以接收此数值（代码文件 RazorPagesSample/Pages/PageWithParameter.cshtml.cs）：

```
public class PageWithParameterModel : PageModel
{
    public void OnGet(int id = 0)
    {
        Id = id;
    }
    public int Id { get; set; }
}
```

在页面指令中定义路由后，可以通过在路由中直接传递值来访问该页面：

```
http://localhost:24095/PageWithParameter/42
```

或通过将其作为 URL 参数传递：

```
http://localhost:24095/PageWithParameter?id=42
```

与其修改 OnGet 方法以接收参数，不如直接使用 BindProperty 特性将其绑定到属性。请记住设置此特性的 SupportsGet 属性（代码文件 RazorPagesSample/Pages/PageWithParameterAndBinding.cshtml.cs）：

```
public class PageWithParameterAndBindingModel : PageModel
{
    public void OnGet()
    {
    }
    [BindProperty(SupportsGet = true)]
    public int Id { get; set; }
}
```

学习 Razor Pages 的基础知识后，你可以轻松使用 Visual Studio 中的 Razor Pages 项模板创建用于列出、创建、编辑或删除对象的页面（包括使用先前创建的 BooksContext 类的代码隐藏）。查看文件夹 RazorPagesSample/Pages/Books 中的可下载源代码，了解包含 HTML 辅助程序、标记辅助程序和 EF Core 访问代码的生成源文件。

## 摘要

在本章中，你探索了用于利用 ASP.NET Core MVC 框架的最新 Web 技术。你了解了该框架如何提供一个强大的结构供你使用，非常适合需要进行适当单元测试的大型应用程序。你了解了以最小努力提供高级功能是多么容易，以及该框架提供的逻辑结构和功能分离如何使代码易于理解和易于维护。

你还了解了 Razor Pages，这是 ASP.NET Core 2.0 的一项新技术，以及它与 ASP.NET Core MVC 的区别。Razor Pages 不仅提供了一种轻松入门 ASP.NET Core 的方式，而且可能正是创建主要使用 HTML 和 JavaScript 的网页所需的内容。

这里重要的是，Razor Pages 可以轻松与 ASP.NET Core MVC 混合使用，因为 ASP.NET Core MVC 用于开发 Web API——即用于客户端和服务器之间通信的 API，而客户端可以是网页，也可以是 WPF、UWP 和 Xamarin 客户端。创建 Web API 是下一章的主题。

## Web API

## 本章内容

- ASP.NET Web API 概述
- 创建 Web API 控制器
- 将依赖注入与仓库一起使用
- 创建调用 REST API 的 .NET 客户端
- 从服务中使用 Entity Framework Core
- 使用 Swagger 创建元数据
- 使用 OData
- 实现 Azure Functions

## 本章的 WROX.COM 代码下载

本章的 Wrox.com 代码下载位于 www.wrox.com 的“下载代码”选项卡中。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7 的 API 目录中找到。本章的代码分为以下几个主要示例：

- 图书服务示例
- 图书服务异步示例
- 图书服务客户端应用
- 图书服务 OData
- 图书服务 Azure Functions

## 概述

当 Windows Communication Foundation (WCF) 随 .NET 3.0 发布时，它是通信技术，并取代了 .NET 堆栈中的几种其他技术（此处提到的有 .NET Remoting 和 ASP.NET Web Services 等）。其目标是拥有一种非常灵活且能满足所有需求的通信技术。然而，WCF 最初基于 SOAP（简单对象访问协议）。如今，我们有许多场景不需要强大的 SOAP 增强功能。对于返回 JSON 的 HTTP 请求等更简单的场景，WCF 过于复杂。这就是为什么在 2012 年引入了另一种技术：ASP.NET Web API。随着 ASP.NET Core 的发布，使用 ASP.NET 技术的 Web API 的第三个主要版本也随之发布。

ASP.NET MVC 和 ASP.NET Web API 之前具有不同的类型和配置（之前的版本是 ASP.NET MVC 5 和 ASP.NET Web API 2），但 ASP.NET Core 的 Web API 与 ASP.NET Core MVC 中的 Web API 相同。

Web API 提供了一种基于表述性状态转移 (REST) 的简单通信技术。REST 是一种基于某些约束的架构风格。让我们比较一下基于 REST 架构风格的服务和使用 SOAP 的服务，以了解这些约束。

REST 服务和使用 SOAP 协议的服务都使用客户端-服务器技术。SOAP 服务可以是有状态的或无状态的；REST 服务始终是无状态的。SOAP 定义了带有标头和正文的自身消息格式，以选择服务的方法。在 REST 中，使用 GET、POST、PUT 和 DELETE 等 HTTP 动词。GET 用于检索资源，POST 用于添加新资源，PUT 用于更新资源，DELETE 用于删除资源。

本章将带你了解使用 ASP.NET Core MVC 的 Web API 的各个重要方面——创建服务、使用不同的路由方法、创建客户端、使用 OData、保护服务以及使用自定义主机。本章将向你展示如何将为使用 ASP.NET Core 托管而创建的相同服务用于 Microsoft Azure Functions，这是使用 C# 和 .NET 创建 Web API 的另一种选择。

## 创建服务

让我们从创建服务开始。使用 .NET Core 时，需要从 ASP.NET Core Web 应用程序开始，并在以下对话框中选择 Web API（参见图 32-1）。此模板添加 Web API 所需的文件夹和引用。如果你需要同时拥有网页和服务，也可以使用 Web 应用程序 (模型-视图-控制器) 模板。在示例代码中，此项目在 BooksServiceSample 解决方案中名为 BooksServiceSampleHost。

> 注意 ASP.NET Core MVC 在第 31 章“ASP.NET Core MVC”中讨论，而 ASP.NET Core MVC 的基础核心技术在第 30 章“ASP.NET Core”中介绍。

此模板创建的目录结构包含创建服务所需的文件夹。controllers 目录包含 Web API 控制器。你在第 31 章中已经见过此类控制器，的确，Web API 和 ASP.NET Core MVC 使用相同的基础结构。.NET Framework 版本的 ASP.NET 并非如此。使用默认模板时，会创建带有简单示例实现的 ValuesController。在较大的应用程序中，将代码拆分为多个库是个好主意。如果你创建一个包含服务和模型的库，那么从不同技术（例如，从 Web API 项目以及 Azure Functions）使用相同的类型就很容易。Web API（控制器）的实现也可以位于与托管应用程序分离的库中。从 Web 应用程序，你可以使用在应用程序自己的库中实现的控制器。.NET Standard 2.0 库和 .NET Core 2.0 库 (ASP.NET Core) 都是 Microsoft.AspNetCore.Mvc 和 Microsoft.AspNetCore.Mvc.Core。Microsoft.AspNetCore.Mvc.Core 用于添加以实现控制器。使用你在之前章节中使用过的元数据包 Microsoft.AspNetCore.All，在 .NET Standard 2.0 库中是不可能的。这需要 .NET Core 2.0 库。

