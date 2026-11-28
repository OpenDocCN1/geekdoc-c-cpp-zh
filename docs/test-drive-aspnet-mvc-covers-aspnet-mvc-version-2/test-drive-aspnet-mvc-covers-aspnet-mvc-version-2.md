# ASP.NET MVC 测试驱动：涵盖 ASP.NET MVC 2 版






## 第一部分

### 基础篇

> 认识一个对象，就是通过世界提供的上下文来引导至该对象。
>
> > 威廉·詹姆斯

## 第 1 章

## ASP.NET MVC 入门

在本章中，您将通过探索 ASP.NET MVC 框架的基础知识来初次涉足。您将了解 ASP.NET MVC 与传统 ASP.NET 的工作方式有何不同。您还将学习如何安装 MVC 以及本书其余部分所需的相关软件。最后，您将动手构建一个名为 Quote-O-Matic 的单页 Web 应用程序。

让我们先来探讨一下是什么让 ASP.NET MVC 成为如此强大的 Web 开发工具。

### 1.1 ASP.NET MVC 的工作原理

ASP.NET MVC 是一个用于在 Microsoft .NET 中开发 Web 应用程序的更简单、更易于测试的框架。

当人们提到 MVC 这个缩写时，他们最可能是指软件设计模式。模型-视图-控制器（Model-View-Controller）是一种用户界面设计模式，它将显示、数据和控制流分离到不同的对象中（MVC 在《设计模式：可复用面向对象软件的基础》[GHJV95] 中以观察者之名被记录）。视图代表屏幕和用户输入，控制器用于协调来自视图的输入/输出，模型则是在两者之间传递的数据结构。该模式有助于分离显示、交互和数据逻辑。

#### Joe 问道...

#### 什么是持久化框架？

一般来说，持久化框架是一种用于简化访问和存储信息的库。在实践中，这意味着我们编写代码来与关系数据库管理系统（RDBMS）进行通信的方式。当前行业的趋势是使用对象关系映射（ORM）持久化框架。这些框架将表、列和行等抽象事物，并允许我们主要使用对象进行操作。.NET 流行的开源 ORM 包括 NHibernate 和 iBATIS.NET。Microsoft 还提供 Entity Framework 和 LINQ to SQL 作为受支持的 ORM，可以轻松与 MVC 配合使用。在本书中，我们将使用 NHibernate，因为它是 .NET 最成熟的 ORM之一。

在 ASP.NET MVC 中，模式略有不同。每个请求都由控制器处理；例如，http://localhost/ShoppingCart 将被定向到 ShoppingCartController。然后控制器对模型进行一些更改并选择要显示的视图。示例中的模型就是 ShoppingCart 本身，它包含您想要购买的物品的信息。然后视图使用模型的内容进行渲染。在 ASP.NET MVC 中，视图是包含 HTML 标记和服务器端代码的 .aspx 页面。在我们的示例中，购物车示例的默认视图是 Index.aspx。

在第 1.3 节“五分钟 MVC：构建 Quote-O-Matic”（第 24 页）中，我们将为示例应用程序实现此基本流程。请参阅下一页的图 1.1，它展示了当用户访问 Quote-O-Matic 主页时，典型的 MVC 流程如何协同工作。

从现在开始，我们将在本书其余部分使用 MVC 简称来指代 ASP.NET MVC。如果我们需要专门讨论设计模式本身，我们会明确说明——否则，请假设我们谈论的是 ASP.NET MVC。

首先，用户在浏览器中输入 URL 并按下 Enter 键。这会向 Web 服务器发送请求，调用 HomeController 的默认操作 Index()。然后控制器调用其中的逻辑



![](img/320cd084e0bdaf97366e27906718bb67_8_0.png)

图 1.1: ASP.NET MVC 请求由控制器处理。控制器与模型交互，然后呈现视图。

Quote 类，它是本示例中的模型。Quote 将向 HomeController 返回一个随机引语。最后，控制器呈现默认视图，即 Index.aspx 文件。用户在浏览器中看到页面显示。

对于熟悉 ASP.NET Web Forms 的人来说，在 MVC 的编程模型工作方式方面存在一定的学习曲线。例如，ASP.NET Web Forms 试图掩盖我们正在处理 HTTP（一种无状态通信协议）这一事实。它通过称为 Web 控制器和代码隐藏的抽象来实现这一点。这导致有状态信息存储在称为视图状态的东西中。MVC 摒弃了视图状态，并采用更无状态的架构。

牢记这些 MVC 基础知识，让我们继续安装 MVC，以便您可以看到它的实际运行情况。

#### Web 上的 MVC

MVC 设计模式被 Rails、J2EE、Struts、Waffle、Django 和 ErlyWeb 等其他 Web 框架广泛使用，仅举几例。Microsoft 的 ASP.NET MVC 框架是对开源 MonoRail 项目的逻辑性重大改进，该项目也使用 MVC 设计模式。- ASP.NET MVC 改进了 MonoRail 的视图引擎，提供了更多持久层选项，并拥有官方 Microsoft 支持。Phil Haack（帮助原型化 ASP.NET MVC 的人）及其团队借鉴了这些框架的最佳之处，并将其应用于 ASP.NET MVC 的开发中。

- http://www.castleproject.org/MonoRail/

### 1.2 安装 MVC

您需要以下软件来在 MVC 中开发应用程序：

- .NET Framework 3.5 with Service Pack 1 或更高版本
- Microsoft Visual Studio 2008 Service Pack 1 或更高版本
- ASP.NET MVC 2.0

以下软件虽然不是必需的，但对于高效的 MVC 开发强烈推荐：

- Microsoft SQL Server 2005 Express 或更高版本
- JetBrains ReSharper 4.5 或更高版本

先前列表中的几乎所有项目都是商业软件。但是，所有软件都附带至少三十天（在某些情况下为九十天）的试用期，以便您快速上手。也可以使用免费的 Visual Studio Express 版本进行开发。如果您这样做，将无法使用 ReSharper，这意味着您必须依赖 Visual Studio Express 自带的工具。不幸的是，没有 ReSharper 的开源替代品，但一些重构工具现在已成为 Visual Studio 的一部分，TestDriven.Net 等工具可以帮助您运行单元测试。

如果您已安装 Visual Studio 2010 或计划安装它，那么您很幸运，因为 MVC 2.0 随其随附安装。如果您已安装大部分软件但缺少 ASP.NET MVC，可以获取最新版本 1 并运行安装向导。否则，如果您尚未安装大部分软件，最快的方法是使用 Microsoft Web Platform Installer。

#### Microsoft Web Platform Installer

此工具简化了 .NET、Visual Studio Express、SQL Server Express 和 ASP.NET MVC 最新版本的安装。首先下载安装程序 2 并运行设置。安装程序运行后，您可以在选择屏幕上选择要安装的组件（图 1.2，见下一页）。在“新 Web 平台扩展”下，选择 ASP.NET MVC 2.0。在“Web 平台”及其子部分“数据库”下，您可以安装 SQL Server 2008 Express 版。最后，在同一 Web 平台选项卡下的“工具”中，您可以安装 Visual Studio 2008 Express 版。完成所有选择后，只需单击 Install 并准备好几杯咖啡，因为这将需要很长时间，具体取决于您选择了多少组件。

我强烈建议您从 Visual Studio Professional 版本开始。如果您想先试用再购买，可以从 Microsoft 下载中心下载完整版 Visual Studio 的九十天试用版。3 如果您想使用最新版本的 Visual Studio 2010，在撰写本文时，候选版本可供下载。4 商业版本使您能够安装 ReSharper 等插件。本书经常引用 ReSharper 的节省时间的工具。另一个流行的插件是 Visual SVN。5 此插件每次您将代码签入 Subversion（一个版本控制系统）时都会为您节省时间和烦恼。最好每十到十五分钟将代码签入存储库，因此 Visual SVN 将迅速成为您最好的朋友。本书不涵盖 Subversion，但 Mike Mason 的《使用 Subversion 进行实用版本控制》[Mas06] 将帮助您快速上手。

安装核心软件后，剩下的就是 ReSharper。

1. http://asp.net/mvc
2. http://www.microsoft.com/web/downloads/platform.aspx
3. http://msdn.microsoft.com/en-us/vcsharp/dd708831.aspx
4. http://msdn.microsoft.com/en-us/vstudio/dd582936.aspx
5. http://www.visualsvn.com/

![](img/320cd084e0bdaf97366e27906718bb67_11_0.png)

图 1.2: Microsoft Web 安装程序平台使 ASP.NET MVC 及相关组件更易于安装并保持最新。

#### 插入 ReSharper

虽然开发 MVC 应用程序不需要 ReSharper，但它可以为您节省大量时间。JetBrains 提供 ReSharper 的三十天评估版。6 安装 ReSharper 后，您将能够使用重要的导航快捷键。例如，按 Ctrl+N 会打开代码导航窗口，您可以在其中键入类名。在进行 Web 开发时，我们还将经常使用 Ctrl+Alt+N 搜索文件。这有助于找到要编辑的网页或配置文件。需要清理和格式化代码吗？那么尝试按 Ctrl+Alt+F，看着您的代码立即变得更易读。ReSharper 还拥有丰富的重构和代码生成工具。我将在后续介绍这些节省时间的工具。该产品的价格起初可能看起来不菲，但该工具在导航、格式化、重构和生成代码时为您节省的时间会迅速收回成本。

6. http://www.jetbrains.com/resharper/download/

既然您已经了解了 MVC 的工作原理并已安装它，是时候试驾一下了。接下来，我们将仅用五分钟快速构建一个 ASP.NET MVC 应用程序。

### 1.3 五分钟 MVC：构建 Quote-O-Matic

快速展示 ASP.NET MVC 的最简单方法是构建一个在屏幕上显示模型的应用程序。Quote-O-Matic 正是这样做的。每次访问其主页时，它都会随机显示一句名言。首先，我们将在 Visual Studio 中创建一个新的 MVC 项目。我们可以在图 1.3 中看到此项目向导的外观。对于此项目，我们不打算费心进行单元测试。目前我们只想亲身体验事物的工作原理。

为了帮助巩固 MVC 的工作原理，我们现在将逐步演示相同的步骤，并展示涉及的代码。控制器由操作组成，这些操作是通过特定 URL 访问的 C# 方法。在本示例中，控制器执行单个操作：Index()。此操作从 Quote 类获取一个随机 Quote 对象。它的样子如下：

```csharp
[HandleError]
public class HomeController : Controller
{
    public ActionResult Index()
    {
        ViewData.Model = Quote.ChooseRandomQuote();
        return View();
    }
}
```

操作根据用户输入的 URL 执行。Index() 也是默认操作，以防 URL 未指定操作（有关这些交互的更多信息，请参见第 5 章，使用控制器管理状态和文件，第 93 页）。Index() 在第 6 行使用 Quote 类获取随机引语。它将一个名为 ViewData.Model 的特殊控制器属性赋值。当我们开始编码 Index.aspx 文件时，我们将使用此属性。

控制器做的最后一件事是返回一个要呈现的视图。当不带任何参数调用 View() 方法时，MVC 将搜索与该操作匹配的视图。在此示例中，操作 Index() 查找文件 /View/Home/Index.aspx。这是约定优于配置的一个示例，因为 MVC 完成了所有魔法，将 URL 转换为特定控制器上的正确方法。此 URL 约定使搜索引擎能够正确索引您的网站，也使用户易于记住他们喜欢的 URL——所有这些都无需配置单个 XML 文件。这就是约定优于配置的要义。在进入视图之前，我们的操作引用 Quote 对象。让我们现在看一下：

```csharp
public class Quote
{
    private static Random randomizer = new Random();

    private static List<Quote> FamousQuotes =
    new List<Quote>()
    {
        new Quote(Author="Andy Warhol",
        Contents="In the future everyone " +
```





"will be world-famous for fifteen minutes.",
new Quote{Author="Louis Hector Berlioz",
Contents="Time is a great teacher, " +
"but unfortunately it kills all its pupils."
};
public string Contents { get; set; }
public string Author { get; set; }
public static Quote ChooseRandomQuote()
{
int randomIndex = randomizer.Next(FamousQuotes.Count);
return FamousQuotes[randomIndex];
}
}

这是一个基本模型，具有 Contents 和 Author 属性。因为我们希望网站能随机生成大量引语，所以在第 5 行创建了一个名为 FamousQuotes 的静态列表。此外，我们在第 19 行添加了一个简单的随机化函数，每次请求引语时它都会返回一个随机的 Quote。这将使我们的控制器代码正常工作。

最后，我们需要编写视图。我们将视图存储为以控制器命名的目录中的 ASPX 文件。在此示例中，我们正在处理的 Index() 操作的视图位于 Index.aspx 文件中。该文件主要是纯 HTML，并包含一些来自 MVC 的辅助方法，以便更轻松地生成文本字段和按钮。我们将在第 6 章“增强视图：HTML 辅助方法和母版页”第 127 页中介绍更多相关内容。Index.aspx 的初步版本如下所示：

```
Download gettingstarted/index.aspx
<%@ Page Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
Inherits="System.Web.Mvc.ViewPage<Quote>" %>
<%@ Import Namespace="Quoteomatic.Models"%>
<asp:Content ID="indexTitle"
ContentPlaceHolderID="TitleContent" runat="server">
Quote-o-matic
</asp:Content>
<asp:Content ID="indexContent"
ContentPlaceHolderID="MainContent" runat="server">
<h2>Random Quote</h2>
<%= Html.DisplayFor(m => m) %>
</asp:Content>
```

当我们在视图文件内部时，使用 **<%= 和 %>** 语法包装 C# 代码。这是运行呈现 HTML 代码的方式。这与传统的 ASP.NET 类似，但在 MVC 中我们更频繁地使用此语法，因为我们从不使用 Web 控件。所有 MVC 视图都通过视图引擎呈现。MVC 视图引擎将视图文件中的标记和语法转换为浏览器可用的 HTML。默认视图引擎称为 _Web Forms_，它使用我们在此处使用的语法。这也是本书中我们将使用的唯一视图引擎。

MVC 确实允许你更改或创建自己的视图引擎，如果 Web Forms 视图引擎无法满足你的需求。现有的替代视图引擎包括 NHaml,⁷ NVelocity,⁸ 和 StringTemplate.⁹，它们使用不同于此的约定和语法。如果你的团队发现默认引擎无法满足需求，请尝试探索这些现有的替代方案。

在第 2 行，我们指定此视图强类型化为 `Quote` 类。当我们在第 14 行使用 `Html.DisplayFor()` 方法时，这为我们提供了编译时检查。该方法会遍历模型的所有属性——在本例中为 `Author` 和 `Contents`——并打印它们的名称和值。虽然这为我们提供了一个不错的起点，但我们可能希望进一步完善它：

```
Download gettingstarted/index.aspx

<h2>Random Quote</h2>
<blockquote>
  &quot;<%= Html.Encode(Model.Contents) %>&quot;</b>
  <br />
  <span style="padding-left: 100px">
    <%= Html.Encode(Model.Author) %>
  </span>
</blockquote>
```

在此，我们用几行独立的代码替换 `DisplayFor()` 方法，以正确格式化引语。我们在第 3 行使用 `Html.Encode()` 逐个显示各个属性。该方法还可以通过将属性编码为文本而非 HTML 标记来帮助防止跨站点脚本（XSS）攻击（参见第 11.1 节“防止跨站点脚本”，第 231 页）。我们使用 HTML `span` 标签包围 `Author` 的名称。这样我们就可以将 `Author` 的名称移动到

- 7. http://code.google.com/p/nhaml/
- 8. http://sourceforge.net/projects/castleproject/files/NVelocity/1.1/CastleNVelocity-1.1.0.zip/download
- 9. http://code.google.com/p/string-template-view-engine-mvc/

右侧，在第 6 行通过向其应用 **样式** 属性来实现。此外，我们添加 &quot; 来在 Content 周围添加引号。

HomeController、Quote（模型）和 /View/Home/Index.aspx（视图）共同构成了这个简单的 MVC 示例。查看图 1.4 中的最终结果。接下来，让我们看看在 MVC 中 Quote-O-Matic 内部发生了什么。

#### 控制流

MVC 以类似的方式处理每个 Web 请求（图 1.5，见下页）。进入 Web 应用程序的所有请求都将由名为 aspnet_isapi.dll 的 Internet 服务器应用程序接口（ISAPI）扩展捕获。框架当前的一个缺点是，配置 Internet Information Services（IIS，微软的主要 Web 服务器）的步骤因运行的版本而异。我们将在第 12 章“构建与部署”第 247 页中介绍这些及其他部署问题。

在 ISAPI 过滤器中处理后，请求将移入我们的 MVC 应用程序。请求的处理方式与传统 ASP.NET 完全相同，即通过 Global.asax 事件 BeginRequest()。这会捕获 URL、POST 信息、Cookie 等所有信息，以允许名为 RouteTable 的特殊类解析并将控制权委托给相应的控制器（见下一页的侧边栏）。

路由器将请求导向 URL 中描述的控制器和操作。默认匹配模式为 /{controller}/{action}/{id}?{querystring}。例如，用户导航到 http://localhost:2259/Home/Index。这是 MVC 关键约定之一。这通过 RouteTable 将控制权导向 HomeController 和 Index() 操作。操作随后进行一些处理并分配一个模型。控制器然后决定渲染哪个视图。约定是将操作名称与视图名称匹配。HomeController 的 Index() 操作将在 /View/Home 目录中查找并选择 Index.aspx 文件。视图呈现后，页面将显示给用户。用户现在可以发起下一个请求。此控制流在第 5.1 节“IControllerFactory：控制器的诞生”第 98 页中有更详细的说明。

#### 定义自定义路由

MVC 能够定义自定义路由，以便更轻松地进行导航、创建永久链接、书签以及搜索引擎优化。自定义路由适用于将操作参数声明到 URL 中。你在 Global.asax 中通过 MapRoute() 方法向 RouteTable 添加路由。例如，需要月、日、年的操作如下所示：

```
Download gettingstarted/Global.asax.cs
routes.MapRoute(
    "DateRoute",
    "{controller}/{action}/{month}/{day}/{year}/{id}"
);
```

MapRoute() 的第一个参数是路由的唯一名称。第二个参数定义了一系列变量，这些变量将与输入 URL 匹配。{controller} 和 {action} 分别与相应的控制器和操作匹配。其他变量需要与操作的参数匹配。

在此示例中，操作的签名需要为 ActionForDateRoute(int month, int day, int year, int id)。MapRoute() 有一个可选的第三个参数，用于定义默认参数。我们可以扩展日期路由示例，使用户无需输入月、日或年，而默认为当天日期。

我们将在第 5.3 节“在 MVC 中测试路由”第 109 页中讨论如何测试这些路由。

#### 接下来

MVC 与传统 ASP.NET 有重要区别。在我们的第一个 MVC 应用程序完成后，是时候学习一些 NUnit 以及如何进行测试驱动开发了。MVC 与良好的测试框架相结合，堪称完美搭档。

![](img/320cd084e0bdaf97366e27906718bb67_16_0.png)

图 1.4：最终产品：Quote-O-Matic

![](img/320cd084e0bdaf97366e27906718bb67_17_0.png)

图 1.5：MVC 的请求管道与 ASP.NET 类似，只不过它将 URL 转换为控制器的操作。根据操作的内容，它通常会呈现一个视图。





> 一流智力的测试在于能够同时在头脑中持有两个相互对立的观点，并仍能保持正常运作的能力。
>
> > F. Scott Fitzgerald

## 第 2 章

## 测试驱动开发

在深入探讨 MVC 的工作原理之前，我们先了解 TDD 的基础知识。理解和使用这种技术有助于我们利用 MVC 最重要的设计特性之一：可测试性。在本章中，我们将通过将 TDD 应用于经典的 "Hello World" 示例来介绍 TDD 的一个简单示例。如果您已经很好地理解了 TDD，可以随意浏览或完全跳过本章。

### 2.1 TDD 详解

测试驱动开发是由 Kent Beck 开发的一种方法，他是 *极限编程解释：拥抱变化* [Bec00] 的作者。它是一种快速反馈一段代码是否有效的方法。在 TDD 出现之前，行业标准是在应用程序代码完成很久之后再编写单元测试。更常见的是，你会看到大量根本没有单元测试的应用程序。随着时间的推移，这会导致许多错误，因为无法知道新代码是否破坏了现有功能。Beck 引入的区别在于颠倒这种顺序：先编写单元测试，然后再编写实现。这种方法被称为 TDD。短语 *测试优先* 用于描述 TDD 流程中的第一步，即先编写一个能够编译但会失败的单元测试。*测试优先* 方法论可以帮助驱动我们的代码设计，并减少未使用代码（即 *死代码*）的出现。养成先编写测试的纪律可以减少完全忘记编写测试的可能性。这也是我们在本书其余部分所采用的方法。

- 1. 对于希望深入了解使用 Microsoft .NET 进行 TDD 的读者，我强烈推荐 *C# 与 NUnit 实用单元测试* [HT04]。

编写测试可以加速你的开发。乍一看这可能反直觉。增加一整套需要维护的测试代码似乎是更多工作，但事实恰恰相反。通过为所有生产代码编写测试，你正在建立信心，相信事情正按预期运行。你还能快速获得关于对象设计的反馈，因为测试充当代码的消费者。请记住，每个测试都很小——短至一两行代码。让测试编译通过并快速失败，是实践 TDD 的关键。

当所有测试都通过时，你不需要花那么多时间调试。此外，这意味着减少手动测试，以确保在更改看似无关的函数时没有破坏旧页面。如果测试通过，你可以自信地进入下一个功能。单元测试的三种不同方法在下一页的图 2.1 中有所说明。²

让我们用一个类比来说明 TDD 循环。假设你读了一篇关于 F# 的文章，F# 是一种运行在 .NET 公共语言运行时 (CLR) 上的函数式编程语言，这引起了你的兴趣。你想了解更多关于 F# 的信息，但不知道从何入手。你可以买一本关于它的书，参加有关 F# 演讲的会议，甚至考虑上一堂关于它的课。虽然这些都是好主意，但大多数人忽略了一个重要步骤：设定目标。哈佛商学院进行了一项研究，发现成功与失败之间最大的区别很大程度上受到人们定义明确目标的影响。³ 你想能够使用 F# 编码吗？了解何时使用函数式语言？能够知道 F# 如何改变你的应用程序架构？没有目标，很难衡量你何时取得了成功。明确的目标是你可以为其定义成功标准的东西。假设你说：“我想能够使用 F# 编程。”我将通过构建一个示例应用程序来学习它。”这定义了目标和成功标准。你很容易知道何时达到了目标。

设定和实现目标就像 TDD 一样：

- 1. 编写测试——定义目标。
- 2. 使其编译通过——理解成功标准。

2. 该图最初由 Paulo Caroli (http://www.caroli.org/) 设计，并为本书进行了改编。

3. http://www.lifemasters.com/en/harvard_school.html

| 方式 | 描述 | 图片 |
| --- | --- | --- |
| 无单元测试 | 编码时间较短，代码生命周期内错误更多 | ![](img/320cd084e0bdaf97366e27906718bb67_21_0.png) |
| 测试后 | 修复错误的时间较少，但总时间基本相同 | ![](img/320cd084e0bdaf97366e27906718bb67_21_1.png) |
| 测试优先 | 效率最高，因为调试时间较少 | ![](img/320cd084e0bdaf97366e27906718bb67_21_2.png) |

图 2.1：先编写测试是开发应用程序最高效的方式。在测试中编写的代码称为测试代码，而在应用程序中编写的代码称为功能代码。

- 3. 运行测试并确保其失败——观察目标尚未实现。
- 4. 编写功能代码——尝试实现目标。
- 5. 再次运行测试并观察其通过——观察目标现已实现。

TDD 循环在下一页的图 2.2 中有所说明。首先，我们编写测试并使其编译通过。接下来，我们运行该测试并观察其失败。第三步是通过实现一些功能代码来使测试通过。循环中的第四步是重构：回头改进现有功能代码的可读性，而不改变现有功能。确保你没有更改功能的唯一方法之一是拥有一个完整的单元测试套件。如果更改代码的过程更改了功能，那么这不叫重构——这就是我们所说的添加新功能或未计划的功能！

![](img/320cd084e0bdaf97366e27906718bb67_22_0.png)

图 2.2：每次 TDD 循环重复需要五到十分钟。

执行任何重构后，你可以重新运行测试以确保其仍然通过，然后再次开始整个过程。

重构的一个原则是遵循不要重复自己（DRY）原则。DRY（由 Dave Thomas 和 Andy Hunt 在 *实用程序员* [HT00] 中提出）提醒我们查找重复代码或表达代码意图的更简单方式。我们将在本书中详细介绍重构，但我们第一次接触将在第 105 页的第 5.2 节 *授权测试* 中。应用 DRY 有助于我们编写更易读、更易维护的代码，但如果没有一套完整的通过的单元测试，重构非常危险。

在看到 TDD 的实际应用之前，我们需要安装 NUnit，这是一个用于 .NET 的开源单元测试框架。

#### Joe 问道...

#### 如何向项目经理证明 TDD 的合理性？

Microsoft 最近发表了一项研究，量化了使用 TDD 的积极影响。* 该研究表明，错误和缺陷减少了 40% 到 90%。如果你的项目经理关注低错误数量并希望获得实证数据，与该人分享这项研究可能会有帮助。关于这项研究的另一个有趣事实是，Microsoft 发现开发时间增加了 15% 到 35%。虽然这看起来很多，但请考虑来回修复错误的成本，更不用说让客户感到沮丧了。请记住，每次客户发现缺陷时，都会影响他们对你的应用程序的整体信心。

从管理角度来看，TDD 的另一个主要卖点是它自然地提高了软件的灵活性。使用过 TDD 的代码库具有更松耦合的架构和全面的自动化测试套件。出于这些原因，添加新功能更容易。

最后，由于管理层通常关注识别和降低风险，TDD 可以是救星。由于 TDD 通常会产生缺陷更少的高质量代码，因此它也降低了项目风险。

* http://research.microsoft.com/en-us/projects/em/nagappan_tdd.pdf

#### 安装 NUnit

NUnit 是 .NET 中最流行的测试框架之一。它使用 C# 特性来标记单元测试，并使用各种简单的断言命令来使测试失败然后通过。

NUnit 不是你可以用于 MVC 的唯一测试框架。Visual Studio 单元测试框架、mbUnit、⁴ 和 xUnit⁵ 都是可接受的替代方案。本书使用 NUnit 语法，但将测试翻译成不同的 .NET 测试框架相当简单。

4. mbUnit 是单元测试框架，可于 http://www.mbunit.com/ 获取。
5. xUnit 是 NUnit 的替代方案，由 NUnit 的原始作者之一 Jim Newkirk 编写，可于 http://xunit.codeplex.com/ 获取。




NUnit可以作为ZIP文件或Microsoft Installer (MSI)文件下载。⁶ MSI将NUnit安装到全局程序集缓存(GAC)中，这样在Visual Studio中创建新的单元测试项目时，可以更轻松地引用它。但是，ZIP是推荐的下载方式，因为对于每个项目，你希望所有人都使用相同版本的NUnit。因此，在解决方案中创建一个Lib目录（Library的缩写）来存储nunit.framework.dll等重要库，并将其检入源代码管理(SCM)。

在本书中，我们将引用Lib文件夹作为存储解决方案使用的.dll库的方式。作为第二部分和第三部分中完整解决方案的一部分，你将能够看到Lib文件夹如何存储nunit.framework.dll等文件。解压缩后，你可以在GetOrganized-Final文件夹中找到最终解决方案。

NUnit 2.5有一些不错的新增功能。它包含PNUnit的副本，允许我们在远程计算机上运行测试。这将使我们能够将NUnit用作性能测试的一部分。（其作者网站⁷上有一个有趣的PNUnit同时在六台不同机器上运行的视频演示）

这就涵盖了概念。现在让我们通过一个简单的TDD示例来学习。

### 2.2 测试驱动“Hello World”

TDD是一种可以应用于复杂系统的简单实践。TDD从一个测试开始，该测试对功能代码应该做什么提出断言。编写良好的测试会让你问自己，我需要做什么才能让这个测试通过？概括来说，答案是创建满足测试条件的最简单实现——既不多也不少。让我们从一个示例开始，这样你就可以在实践中看到这一点。

NUnit测试位于测试夹具类中，框架允许你使用特性[TestFixture]将类标记为夹具。测试本身是一个返回类型为void的常规方法，但标记有[Test]特性。

6. 你可以从 http://nunit.org 获取最新副本。

7. http://www.codesoftware.com/opdownloads2/oppnunit.aspx.

我们首先要处理的代码是经典的“Hello World”示例，带有一个小变化。我们不是将信息输出到屏幕，而是让类的方法返回这些神奇的词语。我们将把这分解为几个步骤。

#### 编写测试

首先，我们需要创建一个名为HelloWorld的Visual Studio类库项目。通常，我们会将测试和功能代码分开，但对于这个第一个示例，我们就把两者都放在同一个解决方案中。其次，我们将创建第一个单元测试夹具：

```csharp
Download Hello/WelcomeTest.cs
using NUnit.Framework;

[TestFixture]
public class WelcomerTest
{
}
```

在这里，我们创建了一个名为WelcomerTest.cs的新类文件，它引用nunit.framework.dll。然后我们将特性[TestFixture]添加到了类中。测试夹具包含许多测试，重要的是要注意，由于我们将测试类Welcomer，因此我们将文件命名为WelcomerTest.cs。现在我们需要添加第一个测试：

```csharp
Download Hello/WelcomeTest.cs
[TestFixture]
public class WelcomerTest
{
    [Test]
    public void Should_Say_Hello_World()
    {
        // your testing happens here
    }
}
```

在这里，我们将[Test]特性应用到测试方法上。通常，做法是让测试以"Should..."开头，因为这迫使我们思考我们正在测试的类的行为。在这个示例中，就是Welcomer Should Say Hello World。注意，我们如何通过用下划线分隔每个单词来打破.NET使用大写字母命名方法的惯例。我们这样做是为了让测试更易于阅读。

接下来，我们将添加一个测试条件：

```csharp
Download Hello/WelcomeTest.cs

using NUnit.Framework;

[TestFixture]
public class WelcomerTest
{
    [Test]
    public void Should_Say_Hello_World()
    {
        Assert.AreEqual("Hello World", Welcomer.SayHello());
    }
}
```

现在需要对断言进行一些处理。NUnit有多种不同类型的断言，我们将在本书中使用。在这种情况下，我们使用AreEqual()方法。左侧参数始终是我们期望的，而右侧是实际输出。或者，你可以使用较新的语法来编写断言，使用That()方法。相同的断言读作如下：

```csharp
Assert.That("Hello World", Is.EqualTo(new Welcomer().SayHello()))
```

这种较新的断言风格从左到右阅读可能更自然。请随意使用你最熟悉的风格；但是，在本书的其余部分，我们将使用较旧的Assert.AreEqual()风格，因为它更简洁。

无论我们如何编写断言，测试都无法编译。这是因为我们没有Welcomer类，也没有名为SayHello()的静态方法。我们的下一步是添加该代码：

```csharp
Download Hello/Welcomer.cs

public class Welcomer
{
    public static string SayHello()
    {
        return string.Empty;
    }
}
```

通过添加返回空字符串的方法，我们的代码现在可以编译了。代码可以编译后，我们就完成了循环的第一步——我们编写了第一个测试。现在我们想确保当我们执行测试时，它会失败，因为我们还没有编写使其通过的功能代码。

![](img/320cd084e0bdaf97366e27906718bb67_27_0.png)

图2.3：ReSharper单元测试运行器显示哪些测试失败了。在你的屏幕上，你会看到这个进度条变为红色。

#### 观察测试失败

如果你使用的是Visual Studio 2008 Professional，那么使用插件来运行测试是你的最佳选择。我强烈推荐使用JetBrains的ReSharper。在第1.2节“插入ReSharper”（第23页）中，我们回顾了它的功能和主要优势。这个工具在许多方面帮助我们；它还拥有自己的NUnit测试运行器。如果你安装了ReSharper，你可以看到测试现在失败了（图2.3）。否则，你可以使用TestDriven.Net：一个免费插件，允许你运行和调试单元测试。⁸ 或者，nunit-gui.exe随NUnit一起打包，是运行测试的另一种可视化方式。如果你熟悉命令行，你也可以使用nunit-console.exe实用程序像这样运行测试：

```
C:\Program Files\NUnit 2.5.5\bin\net-2.0>
nunit-console "C:\Projects\HelloWorldTDD\HelloWorldTDD.csproj"
```

上一节假设你已在目录Projects\HelloWorldTDD中创建了HelloWorld解决方案。它还假设你已使用MSI安装了NUnit。命令行实用程序nunit-console.exe可以直接针对Visual Studio项目文件运行，在此例中为HelloWorldTDD.csproj。从命令行运行测试在构建和部署应用程序时也很有用。我们将在第12.2节“将单元测试添加到构建中”（第254页）讨论此问题。

如预期，测试失败，单元测试运行器显示测试正在失败。这完成了TDD循环的第二步。

8. http://www.testdriven.net/

![](img/320cd084e0bdaf97366e27906718bb67_28_0.png)

图2.4：成功消息表示所有测试都通过了。在彩色屏幕上，你会看到一个绿色条。

#### 使测试通过

现在我们将切换到_功能代码_以使此测试通过：

```csharp
Download Hello/Welcomer.cs

public class Welcomer
{
    public static string SayHello()
    {
        return "Hello World";
    }
}
```

太好了，测试通过了（图2.4）！我们不得不将SayHello()返回的字符串更改为Hello World。我们现在可以重构代码，看看是否可以清理它或减少重复，但它目前看起来不错。现在我们可以重新开始整个循环，为下一个需求编写另一个测试。

TDD不仅仅是一种测试代码的方法。它是一种通过小步增量来驱动设计的方法。一些开发者说TDD代表“测试驱动设计”，因为先编写测试会强烈影响你的应用程序架构，使其更松耦合和模块化。这种设计方法产生更多灵活性和更易于理解的代码。

掌握TDD需要大量实践，在本书中你将获得大量实践。但是，如果你想了解更多关于TDD的内容，我强烈推荐Kent Beck的书_测试驱动开发：通过示例_ [Bec02]。虽然本书使用Java和Python来讲解示例，但这些原则适用于C#和ASP.NET MVC。




#### 接下来

掌握 TDD 的基础知识后，是时候开始使用 ASP.NET MVC 了。在下一章中，我们将学习如何在 MVC 中创建、读取、更新和删除模型。

## 第二部分

### 构建应用程序

## 第 3 章

## 使用 MVC 进行组织管理

现在我们了解了 TDD 和 MVC 的基础知识，可以开始实现本书第二部分和第三部分中将贯穿始终的示例时间管理应用程序：GetOrganized。该应用程序将提高我们处理事情的速度和优先级——它将帮助我们井井有条。

第二部分的前几章重点介绍如何使用和测试 MVC 控制器；后面几章将介绍如何使用视图和 Ajax 让网站看起来更好。

本章首先概述了在即将到来的章节中我们将使用 GetOrganized 做什么，然后我们将深入测试驱动 MVC 的创建、读取、更新和删除（CRUD）操作，以创建一个简单的待办事项列表。

### 3.1 使用 GetOrganized 进行时间管理

GetOrganized 是一个基于 Web 的时间管理系统，其灵感来源于 ThinkingRock，这是由 Jeremy Moore 开发的开源 Java Swing 应用程序。它可以帮助你组织思路并设置行动事项。1 GetOrganized 和 ThinkingRock 均汲取了时间管理大师 David Allen 的著作《搞定》（Getting Things Done）[All02] 的灵感。

ThinkingRock 的主屏幕展示了搞定（Getting Things Done）系统的三个步骤（图 3.1，见下一页）。

![](img/320cd084e0bdaf97366e27906718bb67_32_0.png)

图 3.1：ThinkingRock 通过三步流程帮助你管理时间：收集思路、处理思路、实施行动。

- 1. 写下脑海中所有的想法。
- 2. 处理这些想法，要么将其丢弃，要么将其转化为行动事项。
- 3. 对行动事项进行优先级排序并完成。

为了让系统产生效果，你每天都要抽出时间并输入你的想法。这些想法可以是随机的，不应有大小概念，例如“为潜在客户完成提案”或“学习 jQuery”。接下来，你将这些想法分类为可操作或不可操作的事项。最后，你以待办事项列表的形式处理这些行动事项。

让我们从添加对构建简单待办事项列表的支持开始，以便我们可以查看所有需要处理的事项。

### 3.2 读取数据

刚开始使用 TDD 时，最难做的事情往往是编写第一个测试。当我们对一种语言或框架不熟悉时，情况尤其如此；先编写功能代码的旧模式会重新出现，在我们意识到之前，我们就已经在编写零测试覆盖率的代码了。TDD 需要自律，但随着我们掌握它，最终会学到更多并建立更大的信心。

就 ASP.NET MVC 而言，一个好的起点是测试驱动控制器，因为应用程序逻辑的大部分都位于控制器中。或者，你可以先测试驱动你的模型，我们将在第 4.1 节“为 Topic 实现 Equals”（第 73 页）中这样做。最终，你需要独立测试模型和控制器。

在开始测试控制器之前，我们需要创建 MVC 项目 GetOrganized。

#### MVC 项目结构

我们在第 1.2 节“安装 MVC”（第 21 页）中安装了 MVC，在创建新的 MVC 项目之前需要执行此步骤。安装完成后，我们将能够创建名为 GetOrganized 的解决方案，MVC 项目名为 Web。

虽然项目名 Web 比较通用，但你希望保持项目名称简单，以节省 Visual Studio 解决方案资源管理器中的屏幕空间。但是，你希望通过右键单击项目属性来修改项目属性以添加自定义命名空间。然后将默认命名空间更改为 GetOrganized.Web。

这是我们第一次查看 MVC 项目的项目结构，所以让我们快速浏览一下（图 3.2，见下一页）。

默认情况下，Visual Studio 生成 AccountController 和 HomeController。你可以删除并用自己的代码替换它们，但它们为大多数 Web 应用程序提供了起点。AccountController 处理用户登录，HomeController 提供默认的 MVC 启动页。我们将在第 5.2 节“登录”（第 100 页）中更多地介绍 AccountController。

以下是其余结构：

- Content 存储所有图像、CSS 和其他静态文件。
- Controllers 存储所有控制器类。

![](img/320cd084e0bdaf97366e27906718bb67_34_0.png)

图 3.2：MVC 项目结构为所有文件提供了明确定义的位置。

![](img/320cd084e0bdaf97366e27906718bb67_35_0.png)

图 3.3：添加对 NUnit 的引用是单元测试所必需的。

- Models 存储所有模型类。
- Views 为你创建的每个控制器存储一个子目录，以及用于常见组件的 Shared 文件夹。
- Scripts 包含 jQuery 和 Microsoft Ajax 支持的副本，或你创建的任何其他 JavaScript。
- Global.asax 包含应用程序的路由和启动信息。

#### 我们的第一个测试

让我们开始编写第一个控制器测试的工作。

创建测试时，我们通常会创建一个新项目，从而生成一个独立的 .NET 程序集。我们将测试放在该项目中，以便测试代码永远不会进入生产环境。我们将遵循此约定，创建一个类库类型的项目，并将其命名为 Test.Unit。创建后，请务必添加对 nunit.framework.dll 的引用，如图 3.3 所示。

这个控制器“应该显示一些待办事项列表。”嘿，这听起来像是一个很好的测试名称！

#### ReSharper 提示：类导航

通过将所有测试类的名称以 `Test` 结尾（而不是以 `Test` 开头），可以更轻松地找到与测试代码关联的功能代码。ReSharper 具有代码导航快捷键 `[Ctrl]+[N]`，可帮助我们在解决方案中查找类。当我们输入 TodoController 时，它会显示实际控制器以及测试 TodoControllerTest。ReSharper 的代码导航允许更短的形式，只需输入 `TC` 即可获得相同的结果。

首先，我们需要添加一个测试类 TodoControllerTest：

```
Download gettingorganized/TodoControllerTest.cs

using NUnit.Framework;

namespace Test.Unit
{
    [TestFixture]
    public class TodoControllerTest
    {
        [Test]
        public void Should_Display_A_List_Of_Todo_Items()
        {
        }
    }
}
```

我们有了测试骨架，类似于我们在第 2.2 节 *测试驱动“Hello World”*（第 36 页）中所做的。现在我们将用断言填充它。控制器应该显示待办事项，因此我们的断言需要验证待办事项是否加载。但是，由于 `Todo` 类和 `todoController` 都不存在，这将生成几个编译器错误。在返回此测试之前，让我们先着手创建这些类，从创建 `Todo` 模型开始。

模型是一个普通类。不像视图和控制器那样有特殊的模板或向导。要创建新模型，请右键单击解决方案资源管理器，选择“添加新项”，然后选择“类”模板。

解决编译器问题的另一种方法是使用 ReSharper 生成类。当我们的鼠标悬停在编译器错误上时

#### ReSharper 提示：创建新类

当鼠标悬停在解决方案资源管理器上时，按 [ctrl+Alt+Ins]，即可创建并命名新类。

在第 5 行的 Todo 上，我们可以使用 ReSharper 快捷键 [Alt+Enter] 来生成缺失的 Todo 类（参见第 57 页的侧边栏）。这也适用于控制器，但我们不会获得 MVC 提供的生成模板。

对于这个新模型，首先添加两个属性 Title 和 Completed，然后添加一个默认的待办事项列表。这为我们提供了一种原始的列表保存方式。在实际应用程序中，静态列表绝不是存储信息的好方法。我们将在第 8 章“持久化你的模型”（第 172 页）中引入 NHibernate 时，最终替换这些静态列表。

测试模型至关重要，因为它们最终将保存关于系统行为的重要逻辑。由于我们目前专注于控制器测试，让我们稍后再处理模型测试。

Download gettingorganized/Todo.cs

```
namespace GetOrganized.Models
{
    public class Todo
    {
        public static List<Todo> ThingsToBeDone = new List<Todo>
        {
            new Todo {Title = "Get Milk", Completed = false},
            new Todo {Title = "Bring Home Bacon", Completed = false}
        };

        public bool Completed { get; set; }
        public string Title { get; set; }
    }
}
```

我们的第一个模型有一个 List<Todo> 和几个自动属性。自动设置器是 C# 3.0 的新功能，用于减少实现简单 getter 和 setter 所需的代码量。与编写 public bool Completed {get {return completed;}} 然后创建私有布尔字段 completed 不同，自动设置器属性更短，如第 11 行所示。





```
TodoControllerTest.cs
Test.Unit.TodoControllerTest
using GetOrganized.Models;
using NUnit.Framework;
namespace Test.Unit
{
    [TestFixture]
    public class TodoControllerTest
    {
        [Test]
        public void Should_Display_A_List_Of_Todo_Items()
        {
            Assert.AreEqual(Todo.ThingsToBeDone, new TodoController());
        }
    }
}
```

图 3.4：编写测试时会出现不存在的类。这是 TDD 的正常部分。

有了模型后，我们消除了一个编译器错误。但是，我们仍然会遇到另一个错误，因为不存在 TodoController（图 3.4）。别担心，这是实践 TDD 的常规部分。你会发现自己经常会为了满足测试而发明新类。最终，你会达到编译并失败的测试的地步。

要消除编译器错误，我们将创建 TodoController。创建控制器包括右键单击 Controller 文件夹，选择 Add Controller，并输入控制器名称。请务必勾选“Add action methods for Create, Update, Delete, and Details Scenarios”复选框，因为我们稍后会使用这些存根。为 TodoController 生成的代码如下：

下载 gettingorganized/TodoControllers.cs

```
namespace GetOrganized.Controllers
{
    public class TodoController : Controller
    {
        //
        // GET: /Todo/

        public ActionResult Index()
        {
            return View();
        }
    }
}
```

![](img/320cd084e0bdaf97366e27906718bb67_39_0.png)

图 3.5：Should_Display_A_List_of_Todo_Items() 失败，因为 Index() 操作未达到我们的预期。

第 6 行的有用代码注释告诉我们，当我们键入 URL http://localhost/todo 时，就会得到我们想要的方法。请注意，Index() 具有默认路由。URL http://localhost/todo/Index 等同于 http://localhost/todo，因为这是在 Global.asax.cs 中指定的。请注意，控制器方法的返回值是 ActionResult 对象。视图使用这些对象进行渲染，但最重要的是，它们包含我们将附加以使此测试通过的模型。ActionResults 在第 5.1 节“使用 ActionResults 指向不同内容类型”中有详细介绍，第 96 页。

要完成我们的断言语句，我们需要同类比较，在这里就是比较待办事项列表。为此，我们需要将 ActionResult 转换为 ViewResult 对象。ViewResult 类是 ActionResult 的子类，具有一个名为 ViewData 的属性：此属性是在控制器和视图之间传递模型的关键。

ViewData 是对象的集合。它有一个名为 Model 的特殊属性，模型在控制器中通过此属性设置和访问。我们期望控制器将 ViewData.Model 设置为我们的待办事项列表。为了使代码编译，我们需要在 Test.Unit 项目的引用中添加 System.Web.Mvc。代码如下：

下载 getting_organized/TodoControllerTests.cs

```
[Test]
public void Should_Display_A_List_Of_Todo_Items()
{
    var viewResult = (ViewResult) new TodoController().Index();
    Assert.AreEqual(Todo.ThingsToBeDone, viewResult.ViewData.Model);
}
```

![](img/320cd084e0bdaf97366e27906718bb67_40_0.png)

图 3.6：向控制器添加模型使我们的测试通过。

我们的代码正在编译，是时候运行测试并查看它是否失败了。运行测试时我们的比较失败了（前一页的图 3.5）。这意味着我们已经达到了 TDD 循环的第 2 步——“观看测试失败”（第 34 页的图 2.2）。要达到第 3 步——“使测试通过”——我们需要实现 Index() 操作方法以满足我们的断言。

目前我们的 Index() 操作只是返回一个 ViewResult，因此会失败。让我们连接模型并使测试通过（图 3.6）：

下载 gettingorganized/TodoController.cs

```
public class TodoController : Controller
{
    // GET: /Todo/

    public ActionResult Index()
    {
        ViewData.Model = Todo.ThingsToBeDone;
        return View();
    }
}
```

#### 添加视图

太棒了，我们有了第一个通过的测试。但用户仍然看不到任何内容。我们需要添加视图来完成循环。添加视图与添加控制器的过程类似。只需在控制器操作代码的任何位置右键单击，然后选择 Add View（第 54 页的图 3.7）。我们将创建一个使用名为 List 的模板的强类型视图，以生成为我们列出 List<Todo> 的 HTML。对话框底部是我们可以指定使用母版页的地方，母版页是整个网站的布局模板（我们将在第 6 章“使用 HTML 辅助程序和母版页增强视图”中介绍母版页，第 127 页）。

以下是视图向导生成的代码片段：

```
<table>
<tr>
<th></th>
<td>
Completed
</td>
</tr>
<tr>
<th>
Title
</th>
</tr>
</tr>
<% foreach (var item in Model) { %>
<tr>
<td>
<%= Html.ActionLink("Edit", "Edit", new { /* id=item.PrimaryKey / */ }) %> |
<%= Html.ActionLink("Details", "Details", new { /* id=item.PrimaryKey / */ }) %> |
<%= Html.ActionLink("Delete", "Delete", new { /* id=item.PrimaryKey / */ }) %>
</td>
<td>
<%= Html.Encode(item.Completed) %>
</td>
<td>
<%= Html.Encode(item.Title) %>
</td>
</tr>
<% } %>
</table>
```

此处的视图只是遍历模型（在这里是 List<todo>）并呈现其内容。请注意，MVC 会为你构建所有正确的标题和属性，但在此版本中，它永远不会自动确定你的 ID 键。在下一个示例中，我们需要调整注释掉的代码才能使其工作。不过，目前这足以满足我们显示待办事项的目的。如果你使用的是 Visual Studio 2010 和 .NET 4.0，则视图中用于封装 HTML 辅助程序的语法有所不同：

```
<%= // .NET 3.5 syntax %>
<%: // .NET 4.0 syntax %>
```

此新语法适用于 .NET 4.0 应用程序，会自动将内容编码为 HTML，从而保护你的网站免受跨站点脚本攻击。我们将在第 11.1 节“防止跨站点脚本”中详细讨论此问题，第 231 页。

```
using System.Web.Mvc;
using GetOrganized.Models;

namespace GetOrganized.Controllers
{
    public class TodoController : Controller
    {
        //
        // GET: /Todo/

        public ActionResult Index()
        {
            ViewData.Model = Todo.ThingsToBeDone();
            return View();
        }
    }
}
```

- 生成
- 运行测试
- 使用...测试
- 重复测试运行
- 添加视图...
- 转到视图...
- 组织 using 语句...
- 创建单元测试...
- 插入代码片段...
- 包围...
- 转到定义

![](img/320cd084e0bdaf97366e27906718bb67_42_0.png)

图 3.7：添加视图向导允许你选择要生成的模型和视图模板。

#### 视图的零单元测试

我们没有视图的单元测试。这是因为我们需要针对 HTML 文档对象模型 (DOM) 进行断言，这使得单元测试变得困难。通常，测试视图需要浏览器或无头浏览器，例如 Celerity。2 对单个视图进行单元测试需要投入更大的精力，因此我们将 UI 元素留给其他框架（如 Watir（或 .NET 中的 Watir）和 Selenium RC）3 进行测试。

这些是有价值的工具，是应用程序开发最佳实践的关键组成部分，但它们不是测试驱动代码所必需的。在自定义视图并向其中添加逻辑时，请牢记这一点，因为你的单元测试永远不会覆盖它们。

我们视图的设计目标是“愚蠢”（即逻辑简单）。如果我们开始在其中看到大量 if/else 语句，那么是时候提取一个我们可以更轻松地测试驱动的 HTML 辅助程序类了。我们还可以考虑将逻辑移动到控制器中，如果它与交互有关而不仅仅是显示（我们将在第 6.2 节“为下拉列表着色”中深入介绍 HTML 辅助程序，第 135 页，并将在第 6.5 节“使用高级 HTML 辅助程序替换 Web 控件”中展示一个开源网格 HTML 辅助程序示例，第 146 页）。如果你真的想强制视图具有最少逻辑，请考虑使用替代的 StringTemplate 视图引擎。4

让我们按 [F5] 或单击播放图标（下一页的图 3.8）来查看我们的成果。默认情况下，你将看到的第一个页面是 HomeController 的 Index() 操作。要查看 TodoController 的操作，你需要键入 URL http://localhost:4586/todo。端口号 4586 将根据你的 Visual Studio 设置而有所不同，因此请将该端口号替换为你看到的端口号。浏览器现在将向你显示一个可用的待办事项列表。

接下来，我们将了解如何添加新的待办事项。

2. Celerity 是一个基于 Ruby 的浏览器，不进行图形渲染。了解更多信息，请访问 http://celerity.rubyforge.org。

3. Watir、Watir 和 Selenium RC 都是 UI/验收级测试框架的示例。Watir 可在 http://wtr.rubyforge.org/ 上找到。Watir 可在 http://watir.sourceforge.net/ 下载，Selenium RC 在 http://seleniumhq.org/projects/remote-control/。

4. http://code.google.com/p/string-template-view-engine-mvc/





![](img/320cd084e0bdaf97366e27906718bb67_44_0.png)

图 3.8: 待办事项现在以列表形式显示在 Index.aspx 页面上。

### 3.3 创建待办事项

我们的列表中已有几个待办事项，但若要让列表有用，我们需要能够向其中添加项目。与列出模型不同，创建是一个两步过程。第一步是发送 HTTP GET 请求以加载创建页面。第二步是发送 HTTP POST 请求，将填写好的模型发送回服务器以保存。

将用户带到创建页面是第一步。我们需要编写一个测试，以断言当请求 Create() 操作时，它会加载 Create.aspx 视图：

```
Download gettingorganized/TodoControllerTest.cs
[Test]
public void Should_Load_Create_View()
{
    var viewResult = (ViewResult) new TodoController().Create();
    Assert.AreEqual(string.Empty, viewResult.ViewName);
}
```

由于这是一个 ViewResult 且没有模型，我们只需检查该操作是否调用了正确的视图。在第 6 行，我们断言视图名称已正确重定向到 View/Todo/Create.aspx。

#### ReSharper 技巧：神奇按键

如果你只想学习一个 ReSharper 快捷键，那非 Alt+Enter 莫属。Alt+Enter 不仅用于修复编译器错误。这个被亲切地称为“神奇按键”的快捷键能提高工作效率。使用该快捷键时，ReSharper 会弹出一个下拉列表，列出你可能想要执行的常见操作，例如将方法从 public 改为 private，或为变量生成 null 检查。你还可以用它来提示代码约定，例如将局部强类型变量定义替换为 var 关键字。

通常情况下，这类测试帮助不大，因为它在测试一个 MVC 约定。这个约定奇怪的地方在于，当遵循约定时，MVC 的 viewResult.ViewName 属性显示的是空字符串，而不是 View/Todo/Create.aspx 视图的实际路径。如果我们要指向一个像 CreateTodoWithOtherBits.aspx 这样毫无意义的视图，那么这个测试就更有意义了。我们在这里进行测试是为了完整性，并展示如何操作。现在让我们让测试通过：

Download gettingorganized/TodoController.cs

```
// GET: /Todo/Create

public ActionResult Create()
{
    return View();
}
```

由于我们使用 MVC 模板向导自动生成了方法存根，此实现非常简单。默认情况下它将通过我们的测试。此操作仅将结果定向到 Create.aspx 视图。它通过约定来实现，即发送与控制器和操作同名的视图。如果我们要将其发送到我们虚构的 CreateTodoWithOtherBits.aspx，则可以通过调用 View("CreateTodoWithOtherBits") 来实现。

进入第 2 步，让我们编写一个测试，以断言我们可以向列表中添加项目。请记住：我们的第一个任务是让代码能够编译且测试失败。

```
[Setup]
public void setup()
{
    Todo.ThingsToBeDone = new List<Todo>
    {
        new Todo {Title = "Get Milk"},
        new Todo {Title = "Bring Home Bacon"}
    };
}

[Test]
public void Should_Add_Todo_Item()
{
    var todo = new Todo {
        Title = "Learn more about ASP.NET MVC Controllers" };
    var redirectToRouteResult =
        (RedirectToRouteResult) new TodoController().Create(todo);

    Assert.Contains(todo, Todo.ThingsToBeDone);
    Assert.AreEqual("Index",
        redirectToRouteResult.RouteValues["action"]);
}
```

在这里，我们创建一个新的 Todo 模型，并调用控制器上的 Create() 方法。测试第 22 行断言集合 ThingsToBeDone 现在包含新项目。编译器报错，称签名 Create(Todo item) 不存在。让我们继续创建一个。我们还需要将 System.Web.Routing 添加到项目引用中，才能让这段代码编译通过。

我们目前使用一个静态的 Todo 项列表（关于 NHibernate 我们要等到第 8 章“持久化你的模型”，第 172 页才会学到）。这意味着我们需要在第 1 行引入带有 [Setup] 特性的设置夹具。该特性告诉 NUnit 在每个 [Test] 之前运行一个方法。我们希望此设置在每个测试之前运行，因为它会将静态列表重置为初始状态。

同样，另一个名为 [TearDown] 的特性会在每个 [Test] 之后运行。[Setup] 和 [TearDown] 都能帮助我们确保单元测试不受前一个测试的副作用影响，例如在创建、更新或删除的情况下。我们通过将 ActionResult 转换为 RedirectToRouteResult 并检查其集合内容（在第 22 行）来断言操作重定向已发生。

RedirectToRouteResult 对象包含一组用于路由请求的值。请记住，MVC 使用的格式是 http://localhost/controller/action。RouteValues 集合以键值对关系包含所有这些信息。RouteValues["action"] 为我们提供 URL 的 (action) 段。MVC 框架使用这些信息将浏览器重定向（这将在第 5.1 节“IControllerFactory：控制器诞生之地”，第 98 页中详细说明）。

现在我们有一个失败的测试，并且需要让它编译通过。我们将通过在 TodoController 中添加一个名为 Create() 的新操作来实现这一点：

```
// POST: /Todo/Create

[HttpPost]
public ActionResult Create(Todo todo)
{
    try
    {
        // TODO: Add insert logic here

        return RedirectToAction("Index");
    }
    catch
    {
        return View();
    }
}
```

我们已将 Create(FormCollection collection) 签名的实现复制到我们的 Todo 签名中。在此版本中，MVC 默认生成带有 FormCollection 参数的控制器，用于检索模型对象。相反，我们将使用模型绑定，这是 MVC 的一个酷炫功能，它直接使用模型本身作为方法参数。你将在稍后的第 4.2 节“使用 FormCollection 和 TempData 对象”，第 77 页中看到 FormCollection 签名的示例。

为了让应用程序正常工作，我们需要删除 Create() 方法的 FormCollection 签名。否则，MVC 会报告引用不明确的错误。你还会注意到，MVC 生成了一个 try-catch 块来吞掉所有异常。请不要在生产代码中这样做，因为当抛出异常时，这会使得很难找出出了什么问题（参见对页的 Joe Asks...）。

请注意，我们在第 3 行添加了一个特殊的特性 [HttpPost]。这是一个操作筛选器，在第 5.1 节“使用操作筛选器扩展操作”，第 94 页中有介绍。这个操作筛选器告诉 MVC 框架仅允许 HTTP POST 方法（我们将在第 10 章“构建 RESTful Web 服务”，第 210 页中详细讨论其他 HTTP 方法）。这将消除

#### 为什么吞掉异常是不好的？

如果抛出任何错误（例如数据库错误），带有全能捕获的 try-catch 块会隐藏该错误，并假装一切正常。Create、Edit 和 Delete 的生成存根在抛出任何错误时都会渲染一个视图。这很糟糕，因为在这些操作中，当模型可能未正确加载时，它会尝试渲染 Index.aspx 页面。这会导致难以理解的堆栈跟踪，例如视图中某处出现 NullPointerException，而错误实际上早在那之前就已发生。

```
try
{
    // TODO: Add insert logic here
    return RedirectToAction("Index");
}
catch
{
    return View();
}
```

捕获异常是件好事；只是不要吞掉所有异常。最佳实践是为所有 catch 块配备一个类型化的异常，如下所示：

```
catch(SomeException e)
{
    //do something with exception
}
```

稍后在第 6.4 节“使用 ModelStateDictionary 添加验证”，第 143 页中，你将学习如何使用 if-else 而不是 try-catch 块。

歧义，因为存在多个 Create() 方法签名。没有任何参数的签名——即 Create()——是映射到首次加载创建页面的操作。测试可以编译但会失败。这完成了 TDD 循环的第二步：编写一个失败的测试。

让测试通过很简单，只需在控制器的集合中添加变量 todo：

Download gettingorganized/TodoController.cs

```
// POST: /Todo/Create

[HttpPost]
public ActionResult Create(Todo todo)
{
    try
    {
        Todo.ThingsToBeDone.Add(todo);
        return RedirectToAction("Index");
    }
    catch
    {
        return View();
    }
}
```

这里我们只是在第 8 行将参数添加到 Todo.ThingsToBeDone。你将在单元测试运行器输出中看到前面代码的积极影响。测试现在通过了。

现在是检查我们成果的好时机。但是，我们还没有生成视图来查看它。让我们右键单击控制器代码并选择“添加视图”。这次我们将使用 Create 模板创建一个类型为 Todo 的视图。该模板生成以下代码：

Download gettingorganized/Create.aspx

<h2>Create</h2>

<% Html.ValidationSummary("Create was unsuccessful.
Please correct the errors and try again") %>

<% using (Html.BeginForm()) {%>
<fieldset>
<legend>Fields</legend>
<div class="editor-label">
<% = Html.LabelFor(model => model.Completed) %>
</div>




```
<div class="editor-field">
    <%= Html.TextBoxFor(model => model.Completed) %>
    <%= Html.ValidationMessageFor(model => model.Completed) %>
</div>
<div class="editor-label">
    <%= Html.LabelFor(model => model.Title) %>
</div>
<div class="editor-field">
    <%= Html.TextBoxFor(model => model.Title) %>
    <%= Html.ValidationMessageFor(model => model.Title) %>
</div>
<div>
    <input type="submit" value="Create" />
</div>
</fieldset>
<% } %>
```

第20行，我们使用Html.TextBoxFor(model => model.Title)创建一个HTML输入标签。当我们向Create()操作发送HTTP POST请求时，这些标签将通过模型绑定绑定回模型。

请注意，第4行我们返回了一个Html.ValidationSummary。只有在模型验证失败时，此属性才会被填充。例如，如果我们的Todo缺少标题，将显示一条消息指导用户填写标题（我们将在第6.4节“使用ModelStateDictionary添加验证”中介绍模型验证，第143页）。

为这个视图添加Completed字段没有意义，因此让我们将其删除，并查看目前为止我们所做的工作（图3.9，见下一页）。现在我们可以创建Todo项目，一旦添加成功，就会被送回之前显示的Todo列表。

现在我们将了解如何删除模型。对于GetOrganized，我们想要删除一个Todo。

### 3.4 删除：创建不带视图的操作

不使用HTTP POST删除记录是一件非常糟糕的事情。这违反了协议约定，即使用HTTP GET来修改或删除信息（参见第64页的Joe Asks...）。但是，目前我们只想在索引页面上放置一个删除链接。对此的正确做法是使用HTTP POST和Ajax执行异步调用。我们将在第7.1节“使用HTTP POST删除”中介绍这一点，第153页。

#### My MVC Application

#### Create

字段

标题：

学习MVC控制器

创建

#### My MVC Application

#### Index

| | 完成 | 标题 |
|---|---|---|
| 编辑 \| 详情 | False | 买牛奶 |
| 编辑 \| 详情 | False | 带回家培根 |
| 编辑 \| 详情 | False | 学习MVC控制器 |

新建

图3.9：添加一个Todo将我们带回索引页面。

#### 为什么只使用 HTTP POST 或 DELETE 删除？

正如我们在第10章_构建RESTful Web服务_中讨论的那样（第210页），遵循语义可以使其他程序员更容易使用您的应用程序。

另一个充分的理由是防止搜索引擎修改您网站上的内容。想象一下，如果您让删除链接对Google可访问，结果周一早上发现所有数据都被搜索引擎删除了。大多数搜索引擎专门使用HTTP GET来爬取Web，因此拥有一个删除内容的HTTP GET将不会留下太多可供浏览的网站！

因此，修改内容时请使用HTTP POST，以避免这种尴尬。我们将在第7.1节_使用HTTP POST删除_中详细介绍这一点，第153页。

与此同时，为了简化事情，我们将暂时打破这一约定。我们将使用HTTP GET执行删除。我们需要做的第一件事是为删除Todo添加另一个测试。

```
Download getting_organized/TodoControllerTest.cs

[Test]
public void Should_Delete_Todo_Item()
{
    var mistakeTodo = Todo.ThingsToBeDone[0];

    var redirectToRouteResult = (RedirectToRouteResult)
        new TodoController().Delete(mistakeTodo.Title);

    Assert.IsFalse(Todo.ThingsToBeDone.Contains(mistakeTodo));
    Assert.AreEqual("Index",
        redirectToRouteResult.RouteValues["action"]);
}
```

此操作测试与Create()中使用的测试类似，只不过我们将在第9行断言错误的Todo _不在_ 列表中。成功后，我们还将重定向到Index()操作。关于Delete()有趣的是，我们没有要重定向的Delete.aspx视图。删除某项内容后，我们将重定向到待办事项列表。

以下是使测试通过的控制器代码：

```
Download gettingorganized/TodoController.cs
// GET: /Todo/Delete/{name of todo}
public ActionResult Delete(string title)
{
    Todo.ThingsToBeDone.
    RemoveAll(todo => todo.Title == title);
    return RedirectToAction("Index");
}
```

请注意，MVC中Delete()操作的默认签名带有[HttpPost]属性——您需要将其删除才能使页面正常工作。您还需要将FormCollection替换为待办事项的标题。最后，您需要修改Index.aspx视图中指向Delete()操作的链接。我们可以通过更改以下行来实现：

```
Download gettingorganized/Index.aspx
<%= Html.ActionLink("Delete", "Delete", new { item.Title },
new { onclick="return confirm('Are you sure you want to delete this?');" }) %>
```

在这里，我们使用HTML上的ActionLink()方法生成指向Delete()操作的链接。ActionLink()的最后一个参数允许我们在元素上设置HTML属性，例如style和class。

请注意，链接的最后一个参数传递了一个new { item.Title }。这使用了一个名为匿名类型的.NET 3.0功能。本质上，您传入了一个带有Title属性的新类，其值为item.Title。匿名类型提供了一种简单的方法来创建我们只使用一次的对象。我们将在整本书中使用匿名类型，尤其是在使用HTML帮助器方法时。

因为我们不希望人们意外删除，所以我们添加了onclick属性。这会在提交HTTP GET请求之前，通过添加代码new { onclick="return confirm("Are you sure?");" }向用户显示一个确认框。以下是修改后的Index.aspx代码：

```
Download gettingorganized/Index.aspx
<% foreach (var item in Model) { %>
    <tr>
        <td>
            <%= Html.ActionLink("Delete", "Delete", new { item.Title },
                new { onclick = "return confirm('Are you sure?');" }) %> |
            <%= Html.ActionLink("Edit", "Edit",
                new { item.Title }) %> |
            <%= Html.ActionLink("Details", "Details",
                new { item.Title })%>
        </td>
        <td>
            <%= Html.Encode(item.Completed) %>
        </td>
        <td>
            <%= Html.Encode(item.Title) %>
        </td>
    </tr>
<% } %>
</table>
```

现在我们可以浏览应用程序并删除不应该存在的项目。在第13行，我们看到List页面的默认MVC模板是带有被注释掉的Id/主键。我们很少这样命名主键字段——通常它只是Id。对于Todo，我们改用Title作为主键。我们这样做是为了让您在下一节中看到MVC有多么可扩展。

稍后我们将讨论添加防伪造令牌（参见第11.1节“防范跨站请求伪造攻击”，第233页），以帮助防止未经授权的用户删除记录。既然我们已经了解了如何删除记录，现在将继续学习如何将Todo项目标记为完成。

### 3.5 更新：将待办事项标记为完成

与Create()类似，Edit()由两部分组成。第一部分加载带有模型详细信息的编辑屏幕。第二部分提交要保存的修改。因此，我们需要编写两个测试，因为Edit()不像Create()那样只加载一个空白页面——它加载一个现有项目。

获取模型详细信息或编辑模型的惯例是传入一个Id，即唯一整数。例如，编辑的常规URL是http://localhost/Todo/Edit/1，其中1是Todo的Id。

我们将不得不偏离惯例，因为我们的Todo没有Id字段。为了避免引用歧义，我们将删除现有的Edit(int id)签名并用我们自己的签名替换它。我们不想按Id加载，而是想按Title加载我们的模型。让我们为此编写一个测试：

```
Download gettingorganized/TodoControllerTests.cs

[Test]
public void Should_Load_A_Todo_Item_For_Editing()
{
    var editTodo = Todo.ThingsToBeDone[0];

    var viewResult = (ViewResult) new TodoController().Edit(editTodo.Title);
    Assert.AreEqual(editTodo, viewResult.ViewData.Model);
}
```

此测试与Index()测试更有共同之处，因为我们正在将数据放入视图中以供显示。通过将结果强制转换为ViewResult，我们确保永远不会重定向到另一个页面或操作。现在让我们实现代码以使其通过：

```
Download gettingorganized/TodoController.cs

//
// GET: /Todo/Edit/somethingToDo
public ActionResult Edit(string title)
{
    ViewData.Model =
        Todo.ThingsToBeDone.Find(todo => todo.Title == title);
    return View();
}
```

测试通过，我们只需要使用传入的Todo标题对ThingsToBeDone集合进行一次快速的Find()操作。

现在我们将为该操作生成视图。我们使用向导添加一个基于Edit模板的强类型视图。编辑页面将显示，如图3.10所示（见下一页）。让我们继续编辑Index.aspx页面上的ActionLink()，以便我们可以访问这个新的Edit.aspx视图，如下所示：

```
Download gettingorganized/Index.aspx

<%= Html.ActionLink("Edit", "Edit", new { item.Title }) %> |
```

链接就位后，我们现在将创建编辑Todo的测试。该测试将与Create()测试类似，只不过这次我们将从模型中加载“买牛奶”然后对其进行编辑。





![](img/320cd084e0bdaf97366e27906718bb67_56_0.png)

图 3.10: Edit.aspx，由 MVC 生成

```
Download gettingorganized/TodoControllerTest.cs

[Test]
public void Should_Edit_Todo_Item()
{
    var editedTodo = new Todo { Title = "Get A LOT MORE milk" };

    var redirectToRouteResult =
        (RedirectToRouteResult)
        new TodoController().Edit("Get Milk", editedTodo);

    Assert.Contains(editedTodo, Todo.ThingsToBeDone);
    Assert.AreEqual("Index",
        redirectToRouteResult.RouteValues["action"]);
}
```

这与 Create() 测试非常相似，只是有些字符串名称的变化。接下来，让我们为 Edit(string oldTitle, Todo todo) 创建一个签名。我们使用变量名 oldTitle 而不是仅用 title 的原因，将在下一步修改 Edit.aspx 以使其正常工作时变得明显。目前，我们只需让测试通过即可。

```
Download gettingorganized/TodoController.cs
```

```
// POST: /Todo/Edit/somethingToDo
```

```
[HttpPost]
public ActionResult Edit(string oldTitle, Todo item)
{
 try
 {
 Todo.ThingsToBeDone.RemoveAll(aTodo => aTodo.Title == oldTitle);
 Todo.ThingsToBeDone.Add(item);

 return RedirectToAction("Index");
 }
 catch
 {
 return View();
 }
}
```

这里并无什么革命性之处——我们只是在列表中找到 Todo，将其移除，然后添加编辑后的项目。诀窍在于 Edit.aspx 视图，我们现在需要定义另一个属性来用于 oldTitle 参数。它看起来大致如下：

```
Download gettingorganized/Edit.aspx
```

```
<%= Html.Hidden("oldTitle", Model.Title) %>
```

此行会在 HTML 中生成一个 <input type="hidden" title="oldTitle" value="Bring Home Bacon" />，让我们能够保留 Todo 项目的原始标题。这样可以避免与新编辑后的标题混淆，当我们点击提交时，新标题将作为操作参数发布。只要 oldTitle 与 Edit() 方法签名中的变量名匹配，我们就确保了正在编辑正确的模型。让我们在浏览器中查看这一组测试的结果。

这就完成了我们首次使用 TDD 进行的 MVC 之旅。我们涵盖了 CRUD 操作的基础知识，并做了一些小修改，在此过程中打破了 int id 的约定，并使用 HTTP GET 进行删除（参见第 64 页的 Joe Asks...）。现在我们有了一个基本的 GetOrganized 应用程序，可以用来列出所有需要完成的事项！

#### 接下来

我们将 TDD 和 MVC 的基础知识交织在一起，以完成 CRUD 操作。TDD 增强了我们对应用程序按预期运行的信心。它还通过将 MVC 分解为更小的部分来帮助我们学习 MVC。

接下来，我们将在介绍更多关于 GetOrganized 应用程序的上下文的同时，练习更多的 TDD 和 MVC。我们将使用 JavaScript 库 jQuery 来增强网站的外观，并学习如何使用 TempData 处理请求之间的临时数据。

## 第 4 章

## 使用控制器

我们已经学习了 MVC 中的基本 CRUD 操作，现在是时候超越这些了。一旦你掌握了简单的用例，你就会开始注意到需要更多的测试，以及理解框架的其他部分来完成它们。在本章中，我们将提升水平，介绍几种新的 TDD 技术和 MVC 功能。我们将扩展控制器的使用方式，并加强与创建新控制器相关的测试覆盖率。

我们将从实践 TDD 的必要部分开始学习：如何为模型对象实现 Equals()。我们还将致力于集成流行的 JavaScript 库 jQuery，以使我们的网页更加炫酷。

说到控制器，我们将讲解如何同时使用 FormCollection 和 TempData 来创建更复杂的模型。为了帮助原型化网站的部分内容，你将了解一种名为“模板化视图”的新 MVC 2.0 功能。此功能将允许我们为所有控制器创建一个默认视图，最终可以将其替换为自定义视图。最后，我们将讨论如何让一个控制器将控制权传递给另一个控制器。

在上一章中，我们创建了一个 Todo 列表。现在我们将致力于构建 GetOrganized 的“收集想法”功能。记录一个想法还涉及为其分配一个 Topic，以帮助组织你需要完成的事情。因此，在创建想法之前，我们首先需要一种创建主题的方法。

### 4.1 创建主题

每个想法都有一个与其相关的类别。示例可能是工作、个人、商业创意或专业发展。这有助于我们在忙碌的生活中跟踪所有需要完成的事情。

Topic 模型将由主题名称和颜色组成。颜色将在视觉上区分不同的主题。我们的第一个测试将是验证在呈现视图时可以显示主题列表：

```
[TestFixture]
public class TopicControllerTest
{
    [Test]
    public void Should_Have_List_Of_Topics_With_Name_And_Color()
    {
        var topic = new Topic { Id = 1, Color = Color.Red, Name = "Work" };
        var model =
            ((ViewResult) new TopicController().Index()).ViewData.Model;
        Assert.AreEqual(topic, ( (List<Topic>) model)[0]);
    }
}
```

这里的代码与我们在第 3.2 节“我们的第一个测试”（第 47 页）中列出 TodoController 的方式类似。我们在第 9 行调用 Index() 操作时设置了模型将被赋值的预期。下一行则断言 Topic 与我们预期的相同。

此测试尚未编译通过。我们需要实现 TopicController 和 Topic 类。如果我们尝试采用与 TodoController 相同的实现方式，就会遇到问题。以相同方式实现 TopicController 和 TodoController 并没有错，因为真正的问题在于 Topic 类。

测试将失败，因为我们正在断言一个 Topic 等于另一个 Topic。默认情况下，所有类（包括 Topic）都不知道如何做到这一点。如果你之前实现过 Equals() 方法，那么这个概念可能对你并不陌生。重写 Equals() 是在 .NET 中使用 TDD 时的常见副作用。

可以将我们的应用程序想象成洋葱，控制器代码在最外层。你为洋葱的第一层编写测试，但这让你意识到你需要第二层，在这里就是模型。然而，为了让第二层的测试正常工作，你需要注释掉第一层，因为所有代码都在同一程序集中，并且你需要让测试编译通过。这意味着此时注释掉第一个测试是可以的。让我们先处理模型测试。

为了让我们的 TopicController 测试通过，我们需要在 Topic 上实现 Equals() 方法。

#### 为 Topic 实现 Equals

C# 对象都继承自基类 Object。Object 有一个名为 Equals() 的重要方法，用于比较两个对象是否占据内存中的同一位置。大多数时候，就像我们的 Topic 对象一样，我们更关心两个对象的值是否相同。

例如，如果两个 Topics 的名称都是 Work，颜色都是红色，那么我们期望它们相等。属性或字段需要匹配——这称为值相等性——这也是 TopicController 会失败的原因之一（如果我们还没有注释掉它的话）。Topic 缺少值相等性实现。

目前，Topic 只关心它是否共享计算机内存中的同一位置。这称为引用相等性。引用和值是实现 equals 的两个方面。总共有四个：

- Null check. 你正在比较的对象是否已初始化？
- Reference check. 它是否占据内存中的同一位置？
- Type check. 它是否由同一类创建？
- Value check. 所有属性或字段是否匹配？

为了简洁起见，我们将只对值组件进行测试驱动开发。但是，为生产代码实现所有四个组件很重要，因为你想确保上述四个问题都有答案。想象一下，如果你正在比较一只名字相同的 Cat 和 Dog。如果你只依赖值相等性，你的程序会说它们是相同的。但是，如果你实现类型检查，你的代码就会知道这两者是不同的。另外，请记住，在大多数项目中，我们最终大部分时间都会生成 equals 方法（参见第 76 页的侧边栏）。

为了创建我们的第一个模型测试，我们将添加一个名为 Models 的新文件夹来存放文件。让我们为值相等性编写一个测试。





```
Download workingWithControllers/TopicTest.cs

[TestFixture]
public class TopicTest
{
    private Topic workTopic;

    [SetUp]
    public void Setup()
    {
        workTopic = new Topic { Id = 1,
            Color = Color.White, Name = "Work" };
    }

    [Test]
    public void Should_Be_Equal_By_Value()
    {
        var anotherWorkTopic = new Topic { Id = 1,
            Color = Color.White, Name = "Work" };
        Assert.AreEqual(workTopic, anotherWorkTopic);
    }

    [Test]
    public void Should_Not_Be_Equal_By_Value()
    {
        var personalTopic = new Topic { Id = 2,
            Color = Color.Red, Name = "Personal" };
        Assert.AreNotEqual(workTopic, personalTopic);
    }
}
```

TopicTest 包含两个独立的测试，一个是两个对象相同，另一个是两个对象不同。这里，我们在第 6 行使用了 [Setup] 特性。我们在每个 [Test] 之前运行 [Setup]；我们用它来重构测试以共享公共代码。在此例中，我们希望在两个测试之间共享主题 Work。这是将 DRY 原则应用于测试代码的一个好示例。第一个测试 Should_Be_Equal_By_Value() 比较两个值相同的对象。第二个测试 Should_Not_Be_Equal_By_Value() 断言两个值不同的 Topics 不相等。让我们使这些测试通过：

```
Download workingWithControllers/Topic.cs

public class Topic
{
    public static List<Topic> Topics = new List<Topic>
    {
        new Topic { Id = 1, Color = Color.Red, Name = "Work" },
        new Topic { Id = 2, Color = Color.Blue, Name = "Home" }
    };

    public int Id { get; set; }
    public Color Color { get; set; }
    public string Name { get; set; }

    public override bool Equals(object obj)
    {
        // reference equality check
        // if (ReferenceEquals(this, obj)) return true;
        // type equality check
        if (obj.GetType() != typeof(Topic)) return false;

        var other = obj as Topic;

        return other.Id == Id
            && other.Color.Equals(Color)
            && Equals(other.Name, Name);
    }

    public override int GetHashCode()
    {
        return Id; // required for assisting with collections
    }
}
```

在 Equals() 内部，我们在第 20 行将传入的对象强制转换为 Topic。我们这样做是为了能在第 22 行比较所有字段。这使得我们的两个测试都通过。我们没有测试 null 或引用检查，但实现已在注释中提供。我们还需要重写 GetHashCode() 以帮助支持集合，例如 `List<Topic>`。实现 Equals() 的另一种方法是使用 ReSharper 快捷方式（参见下一页的侧边栏）。让我们回到让控制器测试通过。

#### 让 TopicController 通过

我们已经有了可用的 Equals()，因此可以回到实现控制器，通过让 TopicControllerTest 通过来实现。

![](img/320cd084e0bdaf97366e27906718bb67_63_0.png)

```
public class TopicController : Controller
{
    // GET: /Topic/

    public ActionResult Index()
    {
        ViewData.Model = Topic.Topics;
        return View();
    }
}
```

#### ReSharper 提示：生成 Equals

ReSharper 可以以多种方式生成代码。在类文本编辑器内部使用快捷方式 [Alt+Ins] 会打开一个对话框，其中包含你想要生成的代码类型选项。ReSharper 最有用的生成器之一是相等性生成器。生成器对话框会询问你希望在 Equals() 和 GetHashCode() 方法中包含哪些字段。

因为 ReSharper 使用良好的算法，而且这不是你自己编写的代码，如果你使用此功能，可以跳过对 Equals() 的测试驱动。如果测试代码覆盖率是问题且你使用 NCover，*请在 Equals() 和 GetHashCode() 方法上应用 [IgnoreFromCoverage] 特性。

* http://nocover.sourceforge.net/

这段代码类似于第 3.2 节“我们的第一个测试”第 47 页中的 TodoController。我们将模型分配给 Topics 列表，然后呈现视图。

在为该操作生成视图之前，让我们回到我们的 Topic。目前我们使用 System.Color 来存储想要显示的确切颜色。HTML 使用十六进制值来呈现颜色，因此我们需要转换它。让我们编写一个测试来验证我们的模型是否能够做到这一点：

Download workingWithControllers/TopicTest.cs

```
[Test]
public void Should_Convert_Color_To_Hex_Value()
{
    var aShadeOfRedTopic =
        new Topic { Color = Color.FromArgb(0, 208, 0, 0)};
    Assert.AreEqual("#D00000",
        aShadeOfRedTopic.ColorInWebHex());
}
```

我们想要断言我们创建的红色阴影被转换为浏览器可以读取的等效红色。现在让我们使其通过：

Download workingWithControllers/Topic.cs

```
using System.Drawing;

// omit class definition

public string ColorInWebHex()
{
    return ColorTranslator.ToHtml(Color);
}
```

#### ReSharper 提示：使用 using 语句

“魔法键” [Alt+Enter] 的另一个有用功能是能够为我们引入 using 语句。只需将光标放在导致错误的文本上，然后按 [Alt+Enter] 即可引入适当的 using 语句。

为了使此代码工作，我们将使用 ColorTranslator 类，它将颜色转换为浏览器可以使用的十六进制值。该类来自 .NET 标准库，可以通过包含 System.Drawing 来引用（参见当前页的侧边栏）。我们的测试现在已通过，我们已准备好视图。

在此例中，我们需要的不仅仅是默认生成的视图。由于我们正在处理 Color 属性，我们实际上可以显示颜色，而不仅仅是颜色的名称。默认视图模板不适用于非原始类型，例如 System.Color。这意味着你通常需要修改视图文件，以使其呈现模型中的所有信息。

生成视图时，请记住将其设为类型为 Topic 的强类型视图，并将 View Content 设置为 List。这将创建视图文件 Views/Topic/Index.aspx，我们将按如下方式修改它：

```
<td style="color: white;
background-color: <%= item.Color.InWebHex() %>">
<%= Html.Encode(item.Name) %>
</td>
```

在第 2 行，我们将主题 Name 的背景设置为与其 Color 匹配。

这就处理了显示 Topics 的问题，但现在我们需要能够创建它们。

### 4.2 使用 FormCollection 和 TempData 对象

到目前为止，我们一直依赖 MVC 的模型绑定来将诸如 todo 之类的复杂对象从视图转换回控制器。有时，如我们的 Topic 模型的情况，默认绑定对我们不起作用。这是因为 Topic 内部有一个 System.Color。这是一种非原始类型，不像 string 或 int 那样容易映射回去。

幸运的是，MVC 有一个名为 FormCollection 的类，可以帮助我们将 Topic 的颜色映射到新对象。我们还将第一次使用 TempData；它允许我们在会话中存储信息一个往返（参见下一页的 Joe Asks...）。

```
[Test]
public void Should_Create_Topic_And_Notify_The_User()
{
    var professionalDevelopment = new Topic { Id = 3,
        Color = ColorTranslator.FromHtml("#000000"),
        Name = "Professional Development" };

    var formValues = new FormCollection();
    formValues.Add("Id", professionalDevelopment.Id.ToString());
    formValues.Add("Name", professionalDevelopment.Name);
    formValues.Add("Color",
        professionalDevelopment.Color.InWebHex().Trim('#'));

    var controller = new TopicController();
    var result = (RedirectToRouteResult) controller.Create(formValues);
    Assert.Contains(professionalDevelopment, Topic.Topics);
    Assert.AreEqual("Index", result.RouteValues["action"]);
    Assert.AreEqual("Your topic has been added successfully.",
        controller.TempData["message"]);
}
```

FormCollection 类表示页面请求中传入的键值对集合。默认情况下，当我们生成控制器时，Create 和 Edit 操作方法使用这些而不是模型绑定（此绑定在第 10.2 节“使用模型绑定在请求中发送 XML”第 217 页中有更详细的讨论）。因为我们有一个非原始类型，例如 Color，它没有用于十六进制值（如 #FFFFFFF）的 setter，我们可以使用 FormCollection 来确保其被正确翻译。我们借助 System.Drawing 中的 ColorTranslator 来实现这一点。我们还需要 Trim() 掉 #，因为我们将在 Create 视图中使用的颜色选择器小部件不会将该字符添加到输出中。

- 这里我们确保 Topic 实际上已添加到模型的静态列表中。
- 控制器成功重定向到 Index() 操作。
- 这是我们第一次使用 TempData。它是一组对象，由一个称为 temp- 的唯一字符串访问和存储。




> **Joe 问道...**
> **什么是会话？**
> 
> 会话几乎存在于所有 Web 框架中。它们是同一用户在请求之间存储信息的一种方式。通常，由于伴随而来的技术成本，信息倾向于是临时且较小的。购物车是存储在会话中的数据的一个好示例。

DataDictionary。此集合仅在当前请求和下一个请求中将信息存储在用户的会话中（参见本页上的 Joe 问道...）。由于我们在 Web 环境之外测试控制器，控制器不会调用此机制来在 Web 会话中存储信息。

我们需要确保成功消息能正确显示。我们只是将其放入 TempData，以便在重定向后仍然拥有它。TempData 是向下一个请求传递信息的强大机制，例如成功消息。

为了使此测试通过，我们将实现以下代码：

```
// POST: /Topic/Create
[HttpPost]
public ActionResult Create(FormCollection collection)
{
    var newTopic = new Topic();
    newTopic.Id = Convert.ToInt32(collection["Id"]);
    newTopic.Name = collection["Name"];
    newTopic.Color =
        ColorTranslator.FromHtml("#" + collection["Color"]);
    Topic.Topics.Add(newTopic);
    TempData["message"] = "Your topic has been added successfully.";
    return RedirectToAction("Index");
}
```

在第 5 行，我们有一个带有 FormCollection 的方法签名。这从第 8 行开始派上用场，我们将 FormCollection 中的所有值分配给一个新的 Topic。构建完成后，我们在第 14 行向 TempData 添加一条消息，表明主题已成功添加。测试现在已通过。

接下来，我们将了解如何为此创建视图。这个视图会有所不同：我们将使用名为 jQuery 的 JavaScript 库，让我们的颜色选择器比仅仅是一个下拉列表更具视觉吸引力。

### 4.3 使用 jQuery 添加一点色彩

创建一个包含一千种颜色的下拉列表似乎不是一个好选择，让用户指定任何他们想要的颜色也不是（因为有些颜色可能不存在）。所以，是时候引入一点 jQuery 来帮助我们解决这个问题了。

jQuery 是一个流行的开源 JavaScript 库，随 ASP.NET MVC 预打包提供。它帮助我们创建更漂亮、更具交互性的网页。jQuery 还非常有助于为我们的网站添加 Ajax 支持。jQuery 得到多个 Web 框架的支持。

如果您以前从未使用过或听说过 jQuery，我建议查看 http://jquery.com，因为网上有很多教程可用。如需更深入的参考，jQuery in Action [BK10] 是一个很好的资源。不过，我们的用法将非常简单，具备基本的 JavaScript 知识就足以继续。

jQuery 拥有大量插件，可让我们利用他人的工作。有一个名为 ColorPicker 的简单易用的颜色轮插件。1 下载并将 colorpicker.js 文件添加到您的 /Scripts/ 目录。接下来，将 colorpicker.css 添加到您的 Content 目录以添加样式。另外，将 images 文件夹及其内容添加到您的 Content 目录。

您需要在 colorpicker.css 文件中进行查找和替换，以更改图片所在的目录。将 ../images/ 替换为 ../content/images/。

在生成 Create 视图（/Views/Topic/Create.aspx）之前，我们将在站点的母版布局文件 Site.Master 中添加一些代码来连接颜色选择器。

- http://www.eyecon.ro/colorpicker/

#### 使用 jQuery 加速您的页面

最近微软宣布了内容分发网络（CDN），它允许您将站点的 jQuery 文件直接链接到其边缘网络。这可以提高站点的速度，尤其是当流量来自世界各地时。将 jQuery 引用添加到 CDN 如下所示：

```
<script src="http://ajax.microsoft.com/ajax/jQuery/jquery-1.4.1.min.js" type="text/javascript"></script>
```

```
Download workingWithControllers/Site.Master
Line 1
<head>
    <!-- omitted other scripts -->
    <link href="<%=ResolveUrl("~/Content/colorpicker.css") %>" rel="Stylesheet" type="text/css" />
5
    <script type="text/javascript" src="<%=ResolveUrl("~/Scripts/jquery-1.4.1.js") %>" ></script>
10    <asp:ContentPlaceHolder ID="Head" runat="server" />
</head>
```

这是我们第一次接触 Site.Master 文件。您可以在 Views/Shared 目录中找到它。它负责站点的一般布局。在第 7 行，我们在此处添加对 JavaScript 和 CSS 文件的引用，以便所有视图都能继承并访问它们。我们添加到 Site.Master 的代码适合文档的 head 部分，CSS 文件必须在此处引用（有关替代方法，请参见当前页的侧边栏）。ResolveUrl() 方法与 ~ 符号配合使用，以正确解析这些静态资源的 URL。例如，如果您在本地部署到 http://localhost/GetOrganized 虚拟目录，即使您位于 http://localhost，代码也仍然有效。我们将在第 6.3 节“使用母版页简化页面布局”（第 139 页）中更详细地讨论母版页。目前，重要的是在第 12 行添加一个 ContentPlaceHolder 元素，以便我们可以将所需的其他脚本注入到 HTML 文档的 head 元素中。

现在生成 /Views/Topic/Create.aspx 视图，并在 ContentPlaceHolder 内添加以下行：

```
Download workingWithControllers/Create.aspx
Line 1
<asp:Content ID="Content1" ContentPlaceHolderID="Head"
 runat="server">
 <script type="text/javascript">
 $(document).ready(function()
 {
  $("#Color").ColorPicker(
  {
   onSubmit: function(hsb, hex, rgb)
   {
    $("#Color").val(hex);
   },
   onBeforeShow: function()
   {
    $(this).ColorPickerSetColor(this.value);
   }
  })
  .bind('keyup', function()
  {
   $(this).ColorPickerSetColor(this.value);
  });
 });
 </script>
</asp:Content>
<asp:Content ID="Content1" ContentPlaceHolderID="MainContent"
 runat="server">
 <div class="editor-label">
  <%= Html.LabelFor(model => model.Color) %>
 </div>
 <div class="editor-field">
  <%= Html.TextBoxFor(model => model.Color) %>
  <%= Html.ValidationMessageFor(model => model.Color) %>
 </div>
</asp:Content>
```

第 3 到 22 行包含随 Color-Picker 插件提供的代码片段，用于使其与特定文本框字段配合使用。我们将此放置在与名为 head 的 ContentPlaceHolder 匹配的 asp:Content 元素内。HTML 辅助程序根据 HTML 变量的名称生成 HTML id 属性。在我们的情况中，我们将颜色选择器连接到 id 为 Color 的元素。这将使颜色选择器工作，允许您选择光谱中的任何颜色。

因此，我们使用了一个花哨的颜色选择器来管理您的 Topic，同时也实现了 Equals()。现在是时候介绍 MVC 2.0 的另一个功能了：模板视图，它们有助于在应用程序开发的原型阶段减少需要实现的视图数量。

#### 使用模板视图添加想法

我们现在已经设置好了主题。我们的下一个功能是收集想法。我们希望将想法显示为列表。既然我们已经介绍了如何列出模型，我们将在视图中引入一种呈现它们的新方式。

在 MVC 2.0 中，模板视图让我们定义一种通用的数据显示方式，而无需为其生成自定义视图。但在进入模板视图之前，我们需要先对控制器进行测试驱动开发：

```
Download workingWithControllers/ThoughtControllerTest.cs

[TestFixture]
public class ThoughtControllerTest
{
    [Test]
    public void Should_List_Thoughts_When_Index_Is_Called()
    {
        var result = (ViewResult) new ThoughtController().Index();
        Assert.AreEqual(Thought.Thoughts, result.ViewData.Model);
    }
}
```

到现在，这类控制器测试看起来已经很熟悉了。我们期望模型的类型是 List<Thought>，要呈现的视图名称为 Index。为了使测试通过，我们需要实现我们的 Thought 模型。

```
Download workingWithControllers/Thought.cs

public class Thought
{
    public static List<Thought> Thoughts = new List<Thought>
    {
        new Thought{
            Id = 1,
            Name = "Learn C# 3.5",
            Topic = Topic.Topics.
                Find(topic => topic.Name == "Work"),
        },
        new Thought{
            Id = 2,
            Name = "Build a Killer Web Application",
            Topic = Topic.Topics.
                Find(topic => topic.Name == "Home")
    };
}
```





```csharp
public int Id { get; set; }
public Topic Topic { get; set; }
public string Name { get; set; }
}
```

Thought 模型具有三个属性：Id、Topic 和 Name。它还有一个填充了一些示例数据的静态 Thoughts 列表。定义了 Thought 后，我们现在可以尝试使测试通过：

> 下载 workingWithControllers/ThoughtController.cs

```csharp
public class ThoughtController : Controller
{
    // GET: /Thought/
    public ActionResult Index()
    {
        ViewData.Model = Thought.Thoughts;
        return View();
    }
}
```

与之前的列表（例如 Topic 和 Todo）类似，我们将集合 List<Thought> 分配给 ViewData.Model。接下来是为该操作渲染视图。这次我们将使用模板视图，而不是生成另一个强类型视图。

模板视图被添加到 Views/Shared 目录中。如果你熟悉 Rails，它们充当一种脚手架，允许我们使用基本信息快速搭建页面。在我们的示例中，我们将在 Shared 目录中创建一个 Index.aspx，供 Index() 操作使用。如果我们以后想构建强类型视图，MVC 将简单地忽略 Shared 目录中的文件。

让我们来看看 Index.aspx 模板视图的片段：

> 下载 workingWithControllers/Shared/Index.aspx

```
Line 1
<h2>Index</h2>
<table>
    <% var modelList = (IEnumerable) Model; %>
    <% foreach (var item in modelList) { %>
5   <tr>
    <td>
        <% ViewData["item"] = item; %>
        <%= Html.Display("item") %>
    </td>
</tr>
10  <% } %>
</table>
```

在第 3 行，我们将 Model 转换为 IEnumerable。这确保我们处理的是一个列表，然后遍历列表中的每个项目。

一旦进入 foreach 循环，我们在第 7 行将 item 分配给 ViewData。我们将在第 8 行使用 Display() 方法来呈现 item 的内容，或者在这里呈现 Thought。我们不能在模板视图中使用强类型方法，因为它们要求模型也必须是类型化的。使用非泛型辅助方法 Display() 让我们可以呈现传递给它的任何模型。

使用模板视图来原型化页面，使我们能够专注于获取关于应用程序的早期反馈。稍后你可以重新访问这些页面以改进设计并使其更易于使用。

在显示 Thoughts 列表之后，现在是时候着手创建它们了。

#### 填充下拉列表

对 Thoughts 进行头脑风暴是完成事情的重要步骤。要创建 Thought 模型，我们需要一个 Topics 列表。这最容易通过下拉菜单完成。

让我们先编写一个测试，断言当我们尝试创建 Thought 时，可以访问 Topics 列表：

```csharp
[Test]
public void Should_Provide_A_List_Of_Topics_For_Creating_New_Thoughts()
{
    var expectedListItems =
        Topic.Topics.ConvertAll(topic =>
            new SelectListItem
            {
                Text = topic.Name, Value = topic.Id.ToString()
            });
    var result = (ViewResult)new ThoughtController().Create();

    var firstTopic =
        ((List<SelectListItem>) result.ViewData["Topics"])[0];
    Assert.AreEqual(expectedListItems[0].Value, firstTopic.Value);
    Assert.AreEqual(expectedListItems[0].Text, firstTopic.Text);
}
```

值得注意的是，ViewData 可以填充模型以外的内容。在此示例中，我们添加了一个名为 ViewData["Topics"] 的新键。不幸的是，SelectListItem 未实现 Equals，因此我们无法比较实际列表，而不得不在第 12 行比较单个值。在这里，我们使用 ConvertAll() 方法将 Topic 类转换为 SelectListItem 类。

为了使此测试通过，我们可以按如下方式实现 ThoughtController：

```csharp
public ActionResult Create()
{
    ViewData["Topics"] = Topic.Topics.ConvertAll(topic =>
        new SelectListItem {
            Text = topic.Name, Value = topic.Id.ToString()
        });
    return View();
}
```

在第 3 行，我们将 Topics 转换为 SelectListItems 并将其分配给 ViewData。这使我们的测试通过。

现在我们将生成 Views/Thought/Create.aspx 视图。Thought 的 Create.aspx 视图与 Topic 有点不同，因为我们不是随机选择一种颜色，而是选择一组 Topics 本身。HTML 辅助类具有一个名为 DropDownList() 的方法，用于创建要显示的项目下拉列表。我们需要用 Topics 列表填充 ViewData，以便视图可以使用。

以下是与下拉列表相关的文件片段：

```
<label for="Topic">Topic:</label>
<%= Html.DropDownList("Topic.Id",
    (List<SelectListItem>)ViewData["Topics"]) %>
</p>
```

首先要注意的是，DropDownList 的一个参数是 Topic.Id。使用此表示法来引用其他属性的属性，例如 Thought 有一个名为 Topic 的属性，而 Topic 又有一个名为 Id 的属性。我们还看到，我们必须将 ViewData["Topics"] 转换为 List<SelectListItem> 集合。

这就处理好了视图，并允许我们的下拉列表填充我们之前输入的主题。

由于我们之前已经多次介绍了如何为 Todo 和 Topic 创建模型，现在是时候让你独立尝试了。试着为 ThoughtController 的创建操作的第二部分编写测试驱动代码。也许可以尝试为 Thought 添加另一个属性，例如它让你多么烦恼。你可以将答案与可下载代码中 GetOrganizedFinal 目录下的 GetOrganized 最终解决方案进行对比。

现在我们可以继续学习如何让控制器将控制权直接传递给另一个控制器。这是本章的最后一个功能：将想法转化为行动。

### 4.4 控制器之间的通信

完成 Thoughts 的头脑风暴后，你需要制定行动计划。根据 David Allen 的说法，Getting Things Done [All02] 的过程是决定一个 Thought 是否可操作。如果某事是可操作的，那么它必须有一个明确的结果，并且完成它需要超过五分钟。一个动作还必须能在近期完成。

如果 Thought 是可操作的，我们将把它转换为 Todo 项目。否则，我们将要么删除它，要么将其保存以供将来参考，要么将其设置为某个未来日期的提醒，届时我们或许可以完成它。

目前，我们将着手处理可操作的 Thought。在第 6.1 节“处理 Thoughts 第二部分：可操作或也许将来某天”（第 128 页）中，我们将处理其他路径。

#### 显示要处理的 Thought

我们需要显示单个 Thought，以便决定是否对其采取行动。其理念不是按任何顺序进行。这意味着要避免查看 Thoughts 列表并挑选要处理的一个。相反，我们将从最旧的 Thought 开始，这可以减少拖延。不再回避诸如“上周填写工时表”之类的 Thoughts。第一个测试是获取一个 Thought 以供显示。

```csharp
using System.Linq;

public class ThoughtControllerTest
{
    [Test]
    public void Should_Display_First_Thought_when_Processing_Thoughts()
    {
        var expectedThought = Thought.Thoughts.First();
        var result = (ViewResult)new ThoughtController().Process();
        Assert.AreEqual(expectedThought, result.ViewData.Model);
    }
}
```

因为我们在测试代码中使用了语言集成查询（LINQ），所以在第 1 行添加了引用。LINQ 使用扩展方法来增强 IEnumerable 类的功能。我们在此处使用的 LINQ 属性是第 8 行的 First。这从 Thoughts 列表中提取第一个项目（参见第 90 页的侧边栏）。测试的其余部分应该很熟悉。为了使测试通过，我们将尝试以下方法：

> 下载 workingWithControllers/ThoughtController.cs

```csharp
//
// GET: /Thought/Process

public ActionResult Process()
{
    ViewData.Model = Thought.Thoughts.First();
    return View();
}
```

在这里，我们将模型分配为 Thought 集合的第一个元素。这意味着我们需要一个视图。此视图将从 MVC 为我们生成的模板中自定义。我们可以从默认的 Details 模板开始。以下是您的页面可能的样子：

> 下载 workingWithControllers/Process.aspx

```
Line 1
<h2>Process Thoughts</h2>
<fieldset>
<legend>Thought</legend>
<p>
<b><%= Html.Encode(Model.Name) %></b>
</p>
<p>
Topic:
<%= Html.Encode(Model.Topic.Name) %>
</p>
</fieldset>
<% using (Html.BeginForm("Convert", "Todo")) { %>
<fieldset>
<legend>Actionable</legend>
<p>
<%= Html.Hidden("Name", Model.Name) %>
<%= Html.Hidden("Topic.Id", Model.Topic.Id) %>
Well Defined Outcome: <%= Html.TextBox("Outcome") %>
</p>
</p>
<input type="submit" value="Create Action" />
</p>
</fieldset>
<% } %>
```

在第 2 行，我们为页面创建一个标题，包含 Thought 的名称及其关联的 Topic。在页面的第二部分，我们在第 12 行创建一个新的 HTML 表单标签。HTML 表单将提交



到 URL http://localhost/Todo/Convert。此操作将从 Thought 创建一个新的 Todo。信息通过第 16 行上的 Hidden() 方法作为隐藏字段发布。文本字段 Outcome 作为常规参数传递，而其他两个字段将绑定到 Todo 模型。

现在来看转换本身。

#### 将 Thought 转换为待办事项

一旦找到了可执行的 Thought，我们就需要将其转换为 Todo。创建新 Todo 的大部分工作已经完成。但是，我们需要考虑刚刚添加的新属性，例如 Outcome 和 Topic。我们的下一个测试将是处理 TodoController 中的转换操作。转换完成后，我们将重定向到 ThoughtController 的 Process() 操作，而不是转到 Convert.aspx 视图。这是我们在 MVC 中第一次看到一个控制器与另一个控制器通信。

```
Download workingWithControllers/TodoControllerTest.cs
Line 1 [Test]
public void Should_Convert_A_Thought_To_A_Todo()
{
    var expectedTodo = new Todo
    {
        Title = "Build a killer web site",
        Outcome = "Site has 100 visitors per day",
        Topic = Topic.Topics[0]
    };

    var thought = new Thought
    {
        Name = "Build a killer web site", Topic = Topic.Topics[0]};

    var result = (RedirectToRouteResult) new TodoController().
        Convert(thought, "Site has 100 visitors per day");

    Assert.Contains(expectedTodo, Todo.ThingsToBeDone);
    Assert.IsFalse(Thoughts.Contains(thought));
    Assert.AreEqual("Process", result.RouteValues["action"]);
    Assert.AreEqual("Thought", result.RouteValues["controller"]);
}
```

我们正在测试新的 Convert() 操作是否接受一个 Thought 以及一个 Outcome。在第 4 行，我们定义期望的 Todo。在第 15 行执行转换。之后，第 17 行的断言确保旧的 Thought 被删除，并且新的 Todo 存在。

#### 边界情况和单元测试

在编写这段代码时，你可能会想，当 Thought 用完且列表为空时会发生什么？在这种情况下，我们会编写另一个测试来指定该条件，并使代码能够处理它。例如，你可以将用户重定向到应用程序的主页，并向 TempData 发布一条警告，说明没有更多的 Thought 需要处理。我们称之为边界情况。使用 TDD 可以帮助你一次处理一个此类情况。拥有一个涵盖所有边界情况的完整测试套件，可确保你的代码在不产生过多缺陷的情况下不断演进。

为了处理新属性，我们首先需要修改 Todo 类：

```
Download workingWithControllers/Todo.cs

public class Todo
{
    // ...
    // add new fields
    public string Outcome { get; set; }
    public Thought Topic { get; set; }
    // ... implement equals
}
```

我们需要修改原始的 Todo 以允许新字段，并实现 Equals() 方法（前面的代码中省略了）。在这里，我们向 todo 类添加了两个字段：Outcome（字符串）和 Topic（Thought）。这样我们就可以将字段从 Thought 映射过来。

现在，来看看 TodoController 的 Convert() 操作：

```
Download workingWithControllers/TodoController.cs

public ActionResult Convert(Thought thought, string outcome)
{
    var newTodo = new Todo
    {
        Title = thought.Name,
        Outcome = outcome,
        Topic = Topic,
        Topics.Find(topic =>
        topic.Id == thought.Topic.Id)
    };
}
```

#### 什么是重构？

回到第 2 章“测试驱动开发”第 31 页，我们介绍了 TDD 循环“红、绿、重构”。直到现在，我们才真正接触重构。重构是一种改变代码的方式，旨在减少重复、提高可读性并增强可扩展性。遵循 DRY 原则，我们尽量避免重复编写相同的代码。但是，如果没有单元测试，你怎么知道重构没有改变行为或引入错误？

大多数重构都是可逆的。例如，提取方法（ReSharper 快捷键 [Ctrl+Alt+M]）可以通过内联方法（ReSharper 快捷键 [Ctrl+Alt+N]）来逆转。《重构：改善既有代码的设计》（FBB+99）是此主题的优秀参考书，适用于你使用的任何语言。

```
CreateTodo(newTodo);
Thought.Thoughts.RemoveAll(thoughtToRemove =>
thoughtToRemove.Name == thought.Name);
return RedirectToAction("Process", "Thought");
}
private void CreateTodo(Todo todo)
{
Todo.ThingsToBeDone.Add(todo);
}
```

将传入的 Thought 转换为 todo 意味着映射属性。我们在第 20 行创建了一个名为 CreateTodo() 的私有方法，因为这会与 TodoController 的 Create() 方法产生重复行。这是重构的一个很好示例（当前页的侧边栏）。使用 DRY 原则，我们在 Convert() 和 Create() 操作中重用相同的创建逻辑。我们在第 15 行删除已转换的 Thought。

最后，在第 17 行，我们有一个控制器与另一个控制器通信。神奇的方法 RedirectToAction() 有一个额外参数，指定我们要转到不同的控制器。现在我们可以将 Thoughts 转换为 Todos 了。在第 6.1 节“处理 Thoughts 第二轮：可执行或将来某天”第 128 页，我们将在学习自定义视图的新方法的同时，添加更多处理 Thoughts 的方式。

#### 接下来

我们已经学习了如何超越 CRUD 操作，并开始推动我们的 GetOrganized 示例应用程序。我们还练习了测试驱动控制器，并了解了测试 Equals() 方法。在下一章中，我们将继续关注控制器，并了解它们是 ASP.NET MVC 的核心。我们将学习如何使用 HttpSession 对象管理状态和传输信息，以及上传和下载文件。

> 你生命中最美好的岁月，是你决定问题由你自己承担的那些年。你不再将问题归咎于你的母亲、生态环境或总统。你意识到自己掌控着自己的命运。
> » Albert Ellis

## 第 5 章

## 使用控制器管理状态和文件

控制器是 MVC 框架的中坚力量。我们使用它们来协调用户与模型之间的所有活动。到目前为止，我们已经实现了控制器，但尚未涵盖它们的所有功能。还有几个我们尚未学习的技巧，将帮助我们更高效地开发 Web 应用程序。在本章中，我们将了解控制器的其他功能：操作筛选器、HttpSessionState 和文件操作。

GetOrganized 需要限制对某些页面的访问。操作筛选器将帮助我们实现这一点。我们还需要使用 HttpSessionState 来跟踪用户登录期间的活动，并了解如何将文件附加到我们的 Thoughts。我们将使用 MVCContrib（一个为 MVC 框架提供许多增强功能的开源项目）来帮助提高控制器测试的可读性。

我们已经了解控制器将模型导向视图，但现在我们将探讨它们如何帮助我们管理状态和其他外部资源（如文件）。让我们先来看看控制器如何融入 MVC 框架的整体图景。

### 5.1 使用控制器启用筛选器和结果

了解操作筛选器和结果的工作原理，将帮助你了解控制器是如何创建的，以及控制权在 MVC 中是如何传递给它们的。

- http://www.codeplex.com/mvccontrib

控制器是程序的入口点，充当模型与一个或多个视图之间的协调者。从浏览器的请求输入中，控制器采取适当的操作。每个操作与模型交互，并确定将响应发送到哪个视图或其他控制器。由于操作是我们花费大量时间进行测试和编码的地方，MVC 在框架中以操作结果和筛选器的形式内置扩展点，这不足为奇。

在本节中，我们将了解筛选器如何帮助我们将常见功能（例如安全性）封装成易于应用于操作的标签。我们还将学习操作筛选器如何使返回非 HTML 资源（例如文件）变得前所未有的简单。最后，我们将简要介绍如何利用 HttpContext 并在请求之间存储信息。

#### 使用操作筛选器扩展操作

操作筛选器是可以应用于控制器或其操作的 C# 特性。这些筛选器在执行操作之前执行一个操作。操作筛选器是声明式编程的一个示例，其名称恰如其分，源于预先声明我们想要完成的目标。

我们在第 3.3 节“创建待办事项”第 56 页中见到了第一个操作筛选器 [HttpPost]。我们现在将深入了解它们的工作原理以及使用时机。例如，[HttpPost] 的替代方案如下：

```
Download controllers/ActionFilters.cs
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Create(Todo item)
{
    // create Todo here
}
```

在这种情况下，操作筛选器是 [AcceptVerbs] 特性，它应用于 Create(Todo todo) 操作。操作筛选器的另一个示例是 [Authorize] 特性。你将此筛选器添加到控制器以限制访问，以便只有登录的用户才能使用它。示例如下：

```
Download controllers/ActionFilters.cs
[Authorize]
public ActionResult SecureMe()
{
    // users cannot get here unless they are logged in
}
```





#### 什么时候使用输出缓存？

输出级别的缓存通常用于诸如 Web 应用程序主页之类的内容。主页通常不会基于单个用户信息而更改，因此可以安全地进行输出缓存。缓存保留了首次请求生成的输出副本。这使得第二次请求的渲染速度快得多。但是，你不希望为每个操作都使用缓存。例如，如果你有一个操作使用了用户个人资料中的特定信息，那么缓存就会向其他用户显示他们的信息。

输出缓存不是唯一的缓存形式。缓存数据是加快页面加载时间的另一种方法。一旦我们在第 8 章《持久化你的模型》第 172 页开始使用 NHibernate，我们将默认自动获得一定程度的数据缓存。如果你想认真对待数据缓存，应该了解更多关于 NHibernate 可用的开源服务器 memcached 提供的二级缓存。

* http://www.cmblogs.com/Ricc/archive/2007/10/13/NHibernate-Memcached.html

操作筛选器包含可在多个操作中重用的通用行为。例如，另一个值得了解的有用操作筛选器是 [HandleError]，它会在发生异常时将用户重定向。我们将在第 11.2 节《使用操作筛选器处理错误》第 238 页详细讨论这一点。

操作筛选器 [OutputCache]（参见本页的 Joe Asks...）缓存请求并提高频繁请求操作的性能。在第 11 章《安全性、错误处理和日志记录》第 229 页，我们将通过继承 ActionFilter 类来创建自己的操作筛选器。在本章中，我们将在第 5.2 节《登录》第 100 页学习如何应用 [Authorize] 特性。

我们还可以编写自己的操作筛选器。我们将在第 9.4 节《创建自定义操作筛选器》第 200 页完成此操作。编写自定义操作筛选器是 MVC 如此可扩展的框架的又一原因。

操作筛选器只是拼图中的一块。为了完善我们对控制器的理解，你需要了解 ActionResults。

#### 使用 ActionResults 指向不同的内容类型

如我们在第 3.2 节《我们的第一个测试》第 47 页所学，操作结果是控制器的返回类型。到目前为止，我们已经学习了如何呈现视图和重定向到另一个操作。这涵盖了 ActionResult 的两个子类型，即所有控制器用作其返回类型的抽象类。

ViewResult 是我们用来指向显示信息的视图的子类型，例如 todoController 上的 Index() 操作。以下是返回 ViewResult 的操作示例：

```
Download controllers/ActionResults.cs

public ActionResult Display()
{
    return View(ModelToDisplay);
}
```

这里有趣的是，我们引入了一种设置模型的快捷方式，这与前几章介绍的不同。我们不使用 ViewData.Model = ModelToDisplay，而是可以使用 View(ModelToDisplay) 完成同样的事情。

ActionResult 的第二个子类型是 RedirectToRouteResult。此结果将控制重定向到另一个操作或完全不同的控制器。以下是使用 RedirectToAction() 的示例：

```
Download controllers/ActionResults.cs

public ActionResult Redirector()
{
    return RedirectToAction("DifferentAction", "DifferentController");
}
```

请注意，RedirectToAction(string action, string controller) 的第一个参数是我们要将控制发送到的操作，第二个参数是控制器。如果我们希望停留在同一控制器中（例如，在成功创建模型后从 Create() 转到 Index()），可以省略第二个参数。在这两种情况下，我们都不会直接使用 return new RedirectToRouteResult (...) 来创建操作结果。相反，我们使用所有控制器继承的基础 Controller 中可用的方法。

MVC 提供了许多其他类型的操作结果。最有用的操作结果如下：

- JsonResult：以 JavaScript 对象表示法 (JSON) 返回模型
- ContentResult：返回纯文本
- FilePathResult：返回服务器路径上的文件
- FileStreamResult：从流返回文件

#### Joe 问道...
#### 什么时候使用 JSON？

JSON 是一种有用的格式，允许 jQuery 等 JavaScript 库操作对象，而不是使用 XML 或 HTML。使用 JSON 使我们能够专注于精通 JavaScript，而不是必须掌握 XPath。像 Thought 这样的对象在 JSON 中呈现如下：

```
var thought = {
    "Id": 0,
    "Topic": {
        "Id": 1,
        "Color": {
            "R": 255,
            "G": 0,
            "B": 0,
            "A": 255,
            "IsKnownColor": true,
            "IsEmpty": false,
            "IsNamedColor": true,
            "IsSystemColor": false,
            "Name": "Red"
        },
        "Name": "Work"
    },
    "Name": "Learn C# 3.5"
}
```

使用 JSON 在 JavaScript 中访问对象变得更加容易，例如 thought.topic.Color。不必使用 XPath 来访问同一字段，如下所示：

```
document.evaluate("thought/Topic/Color", document, null,
XPathResult.ANY_TYPE, null)
```

JsonResult 对 Ajax 请求很有用，并且通常与 ContentResult 配合使用（这些操作结果将在第 7 章《使用 Ajax 和局部视图组合视图》第 151 页介绍）。大多数 Internet 应用程序都需要允许用户下载文件，MVC 使用 FilePathResult 和 FileStreamResult 来实现这一点。FilePathResult 使用 Web 服务器文件系统上的文件；我们将在第 5.5 节《操作文件》第 119 页使用它们。FileStreamResult 接受任何输出流，例如从数据库流式传输文件。

某些操作结果在特定情况下很有用，但使用频率不高：

- JavaScriptResult：返回 JavaScript 文件
- FileContentResult：以二进制数据返回文件
- EmptyResult：不返回任何内容

JavaScriptResult 可以将应用程序的所有 JavaScript 聚合到一个简单的文件引用中。如果有很多 jQuery 插件，每个插件都有单独的 JavaScript 文件，这很方便。不必在 HTML 文件中添加大型 head 部分，只需借助此操作结果使用一个即可。

FileContentResult 是一种专门的文件返回类型，你必须返回一个字节数组，可能用于图形处理。通常，我们最好使用 FileStreamResult，因为它更快且对 Web 服务器的内存使用更友好。

EmptyResult 用于罕见情况，例如你希望直接向 HttpResponse 返回内容，例如提供某个静态 HTML 片段。这样做会绕过 MVC 的正常模式，除非万不得已，否则不建议这样做。

虽然这些是 MVC 自带的默认操作结果，但框架设计者将 ActionResult 创建为抽象类的原因是为了像我们这样的开发人员的可扩展性。在第 10 章《构建 RESTful Web 服务》第 210 页，我们将看到如何使用 MVCContrib 的 XmlResult 从操作返回 XML。

#### IControllerFactory：控制器诞生之处

了解 Web 请求的处理方式很有帮助，因为这将 IControllerFactory 放在请求管道的上下文中。当来自浏览器的请求到达时，它会被移交给 Web 服务器并通过 UrlRoutingModule 传递。

此模块创建一个 MVCRouteHandler，请求在 ProcessRequest() 方法中执行。该方法获取对 IControllerFactory 接口的引用，该接口负责创建控制器实例并调用控制器的 Execute() 方法。Execute() 是调用我们操作的地方。

MVCRouteHandler 的另一个主要功能是它会连接 HttpSessionState，以便我们可以在请求之间使用它来存储每个用户特有的信息。控制器会填充和操作 HttpSessionState。控制器与 HttpSessionState 之间的这种交互将在第 5.4 节《在内存中存储信息》第 109 页介绍（参见图 5.1）。

#### UrlRoutingModule
将 URL 读入 **RouteData**

#### MVCRouteHandler
检索控制器工厂

#### IControllerFactory
根据 **RouteData** 中找到的名称创建新控制器

#### 控制器

图 5.1：控制器由 IControllerFactory 根据 URL 中的名称创建。





控制器的诞生地是 DefaultControllerFactory，它实现了 IControllerFactory 接口。工厂使用 RouteData 类来知道要创建哪种类型的控制器，该类是在 UrlRoutingModule 早先运行时设置的。例如，http://localhost/Todo 解析 Todo 以创建 TodoController 类型的新实例。

此工厂接口允许我们扩展控制器的构建方式；这种可扩展性帮助我们实现依赖注入。我们将在第 9.2 节“使用 IControllerFactory 的控制反转”中介绍此主题，页码为 192，届时我们将使用 MVCContrib 将数据库层注入控制器。

控制反转（Inversion of Control，IoC）这个术语近来被频繁提及；它已成为依赖注入的同义词。我们将行为传递给构造函数，实际上将其“注入”到对象中，如 new SomeController(DatabaseConnector connector)。数据库的实际逻辑被注入到 SomeController 中。这有助于我们分别测试每个类。

让我们看看动作过滤器如何帮助我们向应用程序添加用户登录。

### 5.2 登录

我们将把其中一些理论应用回代码中。每个 Web 应用程序都有一个登录页面，除非您有 Active Directory 之类的中央授权服务来为您处理此事。对于 GetOrganized，我们不希望其他用户访问我们的想法和待办事项列表（比如老板发现我们正计划申请一份应得的加薪）。对于接下来的几个功能，我们将使用动作过滤器以及标准的 Microsoft Membership API 来实现登录功能。

#### 开箱即用的身份验证

MVC 在 AccountController 中默认安装了基本的安全功能。我们可以从 ASP.NET 网站管理工具管理所有这些内容。我们将设置数据库，以便永久保存用户信息，还将学习如何使用动作过滤器 [Authorize] 在受保护页面上提示用户登录。

![](img/320cd084e0bdaf97366e27906718bb67_89_0.png)

图 5.2：右键单击“数据连接”将允许您创建新数据库。

#### 为成员提供程序设置 SQL Server

我们将暂时偏离控制器工作来设置数据库。这不是 MVC 特有的要求，而是 ASP.NET 的一个功能，只需几个步骤即可配置。

如果您已安装 SQL Server Express，MVC 框架将创建一个存储用户凭据以及角色和组的数据库。只需将数据库文件从 aspnetdb.mdf 重命名为 GetOrganized.mdf 即可。

如果您已安装 SQL Server 的完整版本，则需要执行本节中概述的额外步骤。即使您只有 Express 版本，介绍接下来的步骤也很重要，因为大多数生产环境将使用 SQL Server 的企业版。因此，您应该了解如何正确配置应用程序以与其协同工作。

首先，我们需要为应用程序创建一个名为 GetOrganized 的新数据库。这可以通过 Visual Studio 中的“服务器工具”选项卡，或通过 SQL Server Management Studio 完成。在图 5.2 中，我们可以看到如何从 Visual Studio 执行此操作。这将打开一个向导，询问 SQL Server 的名称（localhost）、身份验证类型（Windows）和数据库名称（GetOrganized）。

我们还需要使用正确的连接字符串修改 Web.config 文件。² 以下是 Web.config 的摘录，其中连接字符串已被我们的新字符串替换：

```
<connectionStrings>
    <add name="ApplicationServices"
         connectionString="data source=localhost;
         Initial Catalog=GetOrganized;Integrated Security=SSPI;"
         providerName="System.Data.SqlClient"/>
</connectionStrings>
```

连接字符串中更值得注意的部分是 data source 和 Initial Catalog。data source 是 SQL Server 的网络位置，在此情况下为 localhost。Initial Catalog 是数据库名称，我们已将其设置为 GetOrganized。接下来，我们需要生成成员 API 工作所需的表和（哎呀！）存储过程。在第 11.1 节“自定义 ASP.NET 成员提供程序”中，第 234 页，我们将使用 NHibernate 替换这些存储过程。

测试驱动开发人员对存储过程最大的抱怨是，它们妨碍测试，因为业务逻辑最终会进入数据层。测试大型存储过程以及模拟数据库特定功能（例如触发器）也很困难。有时，由于其他限制，我们无法避免它们，并且它们在许多项目中已被成功使用。但是，如果您使用常规 SQL 查询和命令，开发速度会更快，因为这些内容更容易测试。更好的做法是，使用 NHibernate 之类的框架，完全避免编写 SQL。

如果这是您安装 SQL Server 后第一次使用它，则需要启用命名管道通信配置。这是因为我们使用 Windows 身份验证连接到数据库，而 TCP/IP 不允许这样做。我们使用一个名为 Configuration Manager 的程序来执行此操作（参见下一页的图 5.3）。它位于 Windows“开始”菜单和 SQL Server 选项卡下。

现在是时候使用表和存储过程填充数据库，以支持登录以及用户角色。

我们需要使用命令行程序 aspnet_regsql.exe，因此请使用 Visual Studio 命令提示符快捷方式打开命令窗口。

2. 查找正确连接字符串的有用资源是 http://www.connectionstrings.com。

![](img/320cd084e0bdaf97366e27906718bb67_91_0.png)

图 5.3：使用命令行 SQL 需要配置命名管道。

这个有用的实用程序可以修复 ASP.NET，还可以管理 ASP.NET 身份验证数据库。此命令有多个选项，但我们将只使用三个来完成这项工作。-A m 将成员资格（m）和角色（r）架构都添加到数据库中。-d GetOrganized 指定要使用的数据库；-E 使用当前 Windows 帐户进行身份验证。

为使用 Microsoft Visual Studio 2008 x86 工具设置环境。

```
C:\Program Files\Microsoft Visual Studio 9.0\VC>
cd C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727

C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727>
aspnet_regsql -A m -d GetOrganized -E
```

- 成员资格
- 角色管理器
- ......
- 完成。

```
C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727>
```

如果您不熟悉使用命令行工具，请不要担心。我们将首先运行一个名为 cd 的命令，以更改目录到框架 2.0 版本的 .NET 运行时。aspnet_regsql.exe 就位于此处。然后我们需要执行 aspnet_regsql.exe 来构建数据库和存储过程，以便身份验证正常工作。

![](img/320cd084e0bdaf97366e27906718bb67_92_0.png)

图 5.4：单击地球和锤子图标将启动管理网站。

aspnet_regsql.exe 还有其他用途，例如修复损坏的 ASP.NET 安装。如果出于某种原因您在安装 Internet Information Services (IIS) 之前安装了 Visual Studio，此实用程序也可以修复此问题。

它还可用于生成 SQL 脚本，我们可以在不同环境中运行该脚本，方法是将 -d 选项替换为 -sqlexportonly 文件名.sql。

数据库正确配置后，请通过单击 Visual Studio 中解决方案资源管理器里的图标启动 ASP.NET 网站管理工具（参见图 5.4）。您将使用此网站来管理您的 ASP.NET MVC 应用程序。

启动后，导航到“安全”选项卡。此选项卡是我们管理用户和角色的地方。该网站不仅用于管理安全，因为它还允许我们修改其他应用程序设置，例如连接字符串。但是，大多数时候直接修改 Web.config 文件同样容易。

请记住，我们在此处修改的任何数据仅适用于本地数据库。如果我们正在为应用程序设置角色和用户，SQL 脚本是存储这些项目的正确位置。这确保了我们安装应用程序的每个数据库都保持一致。





#### 身份验证与授权有什么区别？

身份验证是确认某人就是其声称的那个人的过程。例如，jonathan19 真的是 Jonathan McCracken 吗？身份验证通常以登录屏幕或令牌的形式出现，常见的是浏览器 Cookie，并在每个请求中传回。

授权是指谁可以看到或做什么。jonathan19 是否属于允许编辑网站主页的 Administrators 组？授权以组或角色的形式存在，用于控制向其成员公开哪些操作和数据。

#### 添加 [Authorize] 特性

让我们通过向 TodoController 添加 [Authorize] 操作筛选器来保护我们的页面。我们将 [Authorize] 特性应用于控制器或其操作。这里我们将其应用于整个控制器：

```csharp
[Authorize]
public class TodoController : Controller
{
    //rest of class goes here
}
```

当我们尝试访问任何以 todo 开头的 URL（例如 /todo/Create）时，会被重定向到登录屏幕。网站的注册可通过网站本身或通过 ASP.NET 网站管理工具完成。随每个新 MVC 应用程序生成的 AccountController 被设置为处理注册、登录、“记住我”功能和密码重置。回到第 3.2 节“我们的第一个测试”（第 47 页），我们讨论过为这些功能生成单元测试。

#### 测试授权

虽然只在想要保护的控制器上应用 [Authorize] 特性很诱人，但最佳实践仍然是使用单元测试来覆盖这一点。更好的做法是，我们将从单元测试来驱动它。测试 C# 特性需要使用 System.Reflection 命名空间，因为只有通过这种方式才能访问它们。反射对于在运行时通过检查成员的 Type 来访问类的方法、字段和特性很有用。要编写我们的第一个测试，我们需要使用 TodoController 类型并读取其所有特性，查找 System.Web.Mvc.AuthorizeAttribute。

```csharp
[Test]
public void Should_Be_Logged_In_To_Do_Anything_With_Todos()
{
    typeof (TodoController).GetCustomAttributes(false).
    ToList().ForEach(Console.WriteLine);
}
//Output is:
//System.Web.Mvc.AuthorizeAttribute
```

如示例所示，反射的秘诀在于 typeof() 关键字，或者是 C# 中每个对象实例上的 GetType() 方法。这两者都会给我们相同的操作列表，以访问该类型的成员，在这里即 TodoController。获取类的类型后，我们使用方法 GetCustomAttributes(bool searchBaseClasses) 返回一个列表，并将其转换为我们要查找的特性的 List<object>：

让我们继续在同一个测试中为其编写断言，并删除 Console.WriteLine()。

```csharp
[Test]
public void Should_Be_Logged_In_To_Do_Anything_With_Todos()
{
    Assert.IsTrue(typeof (TodoController).
    GetCustomAttributes(false).
    Any(o => o.GetType() == typeof (AuthorizeAttribute)));
}
```

测试通过，因为我们已经将特性添加到了 TodoController。我们不得不使用一点 LINQ 来使用 Any() 方法按特性过滤列表。请注意，我们使用 GetType() 方法，因为我们有一个对象实例而不是类（在类中我们使用 typeof()）。

这个断言看起来是重用的绝佳候选者，因此属于我们将命名为 TestHelper 的新辅助测试类。使用 ReSharper 提取方法（[Ctrl]+[Alt+M]），我们将方法整理成可本地重用的形式。

```csharp
[Test]
public void Should_Be_Logged_In_To_Do_Anything_With_Todos()
{
    AssertIsAuthorized(typeof (TodoController));
}

private static void AssertIsAuthorized(ICustomAttributeProvider type)
{
    Assert.IsTrue(type.GetCustomAttributes(false).
        Any(o => o.GetType() == typeof (AuthorizeAttribute)));
}
```

在将断言重构为方法时，我们引入了一个参数来替换 typeof(TodoController)，并使其可用于其他控制器。我们为其指定了 ICustomAttributeProvider 类型，以确保只传入分配了特性的类型。

下一步是将方法移动到其自己的类中。我们在名为 Helper 的新文件夹中创建类 TestHelper。然后我们将使用 ReSharper 将方法移动到那里。ReSharper 为 Move 重构提供了快捷键 F6。ReSharper Move 重构的一个陷阱是，成员必须是静态的。

```csharp
// Inside TodoControllerTest.cs
[Test]
public void Should_Be_Logged_In_To_Do_Anything_With_Todos()
{
    TestHelper.AssertIsAuthorized(typeof (TodoController));
}

// Inside TestHelper.cs
namespace Test.Unit.Helper
{
    public class TestHelper
    {
        public static void AssertIsAuthorized(ICustomAttributeProvider type)
        {
            Assert.IsTrue(type.GetCustomAttributes(false).
                Any(o => o.GetType() == typeof (AuthorizeAttribute)));
        }
    }
}
```

注意在 5 中我们如何调用新 TestHelper 的静态方法 AssertIsAuthorized(ICustomAttributeProvider type)。得益于此重构，我们现在可以将其用于所有未来的控制器授权测试。

进一步深入，我们可以复用为操作所做的工作。我们将编写一个测试，涵盖 Create() 和 Create(Todo todo)，并将它们限制为仅登录用户：

```csharp
// Inside controllers/TodoControllerTest.cs
[Test]
public void Should_Be_Logged_In_To_Create()
{
    TestHelper.AssertIsAuthorized(
        typeof(TodoController), "Create");
    TestHelper.AssertIsAuthorized(
        typeof(TodoController), "Create", typeof(Todo));
}
```

//...在 TodoController.cs 中，我们向两个方法添加 [Authorize]

```csharp
[Authorize]
public ActionResult Create() { // omitted }

[Authorize]
[HttpPost]
public ActionResult Create(Todo todo) { // omitted }
```

测试中的两个断言现在都会产生编译错误。为了使代码能够编译，我们重载了 AssertIsAuthorized(ICustomAttributeProvider type, string action, params Type[]) 以接受操作名称及其参数。C# 关键字 params 允许我们传递零个或多个相同的对象，并生成一个对象数组。在这里是一个 Type 数组。还值得注意的是，当向第二个 Create(Todo todo) 添加 [Authorize] 时，我们现在有多个特性。这完全可以接受，但如果超过两个，可能会变得难以阅读。在这种情况下，最佳实践是将它们都放在同一行上。

现在让我们让这个测试通过：

```csharp
// Inside controllers/TodoControllerTest.cs
public static void AssertIsAuthorized(Type type, string action,
    params Type[] parameters)
{
    AssertIsAuthorized(type.GetMethod(action, parameters));
}
```

测试通过，只需使用反射的另一个方法 GetMethod() 即可。我们能够复用第一个 TestHelper 方法并避免进一步的代码重复。我们现在有一个可以测试控制器及其操作的类。

现在我们了解了一点 MVCContrib，让我们看看它如何帮助我们测试 MVC 路由。

### 5.3 在 MVC 中测试路由

路由是 MVC 的支柱。我们已经看到友好 URL 如何映射到控制器操作，并使搜索引擎易于索引、用户易于记住他们喜欢的页面。由于我们正在努力用单元测试覆盖整个应用程序，因此我们需要专注于测试这些 URL。借助 MVCContrib 的一点帮助，这变得轻而易举。

让我们简要回顾一下我们的 TodoController 及其 Edit() 操作。要测试此路由，我们想要发送要编辑的 Todo 的 Title。

```csharp
[Test]
public void Should_Route_To_Edit_Page_With_Title()
{
    "~/Todo/Edit?title=Get-A-LOT-MORE-milk".
    ShouldMapTo<TodoController>(x => x.Edit("Get-A-LOT-MORE-milk"));
}
```

MVCContrib 允许我们像前面一样编写简单的路由测试。我们可以使用 URL 字符串和扩展方法 ShouldMapTo() 来测试字符串应如何解析。控制器在 ShouldMapTo() 签名中指定，然后我们使用 lambda 表达式指定需要映射到的操作和参数。

使用此方法测试路由是一种有用的方式，可以确保每次签入时它们都能正常工作。当我们开始在第 10 章“构建 RESTful Web 服务”（第 210 页）中构建 Web 服务时，路由测试也会发挥作用。Web 服务的路由很重要，因为你会有其他开发人员在使用它们，这是确保它们不会出错的另一个好理由。

路由测试完成后，我们可以继续学习如何通过 HttpContext 在页面中显示用户的凭据。

### 5.4 在内存中存储信息

控制器不仅与视图和模型交互，还与一个名为 HttpContext 的对象协作。这个重要对象是存储每个请求的原始输入和输出的地方。借助 HttpContext，



你可以直接操作 HttpRequest 和 HttpResponse 类，从而介入 Web 请求的输入和输出。

例如，假设我们想要输出一个 HTML 片段，如第 5.1 节“使用 ActionResults 指向不同的内容类型”中所示，第 96 页，作为 EmptyResult。我们在控制器的操作中访问 HttpResponse 类，如 Response.Write("<p>HTML fragment</p>")。因为 MVC 在抽象请求和响应方面做得很好，我们大多数时候不会在控制器中直接操作它们。我们将学习使用的 HttpContext 中的重要类是 HttpSessionState 和 IPrincipal 用户。

在上一节中，我们甚至在不知不觉中使用了 IPrincipal。每次用户进行身份验证时，他们的信息都会放在 HttpContext 的 User 属性下。用户存储在实现 IPrincipal 的类中，在表单身份验证的情况下存储为 GenericPrincipal。这个类保存用户的名称以及用户所属的所有角色。通过 User 在控制器中访问用户信息如下所示：

```
Download controllers/SomeController.cs

public class SomeController : Controller
{
    public ActionResult DisplayUserInfo()
    {
        ViewData["UserName"] = User.Identity.Name;
        return View();
    }
}
```

注意，我们必须深入 UserIdentity 一级才能获取用户的登录名。这是因为所有 IPrincipal 都内部嵌入了一个 Identity。Identity 是你是谁。你的 IPrincipal 是你可以访问的内容（参见第 105 页的“Joe Asks...”）。

现在让我们来测试驱动访问 User 属性。

#### 测试驱动授权

我们想要在待办事项页面上显示 "<username>'s Todos"。在上一节中，我们将 User.Identity.Name 设置为 ViewData("UserName")，以便可以显示登录用户的名称。让我们来测试驱动这一点。

我们首先需要编写一个测试来验证用户名是否设置为登录用户，然后检查 ViewData("UserName") 是否分配给该用户的名称。

#### 表单身份验证与 Windows 身份验证

在上一节中，我们介绍了表单身份验证，这是 MVC 应用程序的默认身份验证方式。另一种流行的身份验证是 Windows 身份验证，它使用你登录到 Windows 机器的用户身份，而不是在网站上输入信息。大多数 .NET 内联网应用程序使用 Windows 来处理身份验证，因为它可以节省员工重新输入凭据的时间。你可以通过将 Web.config 文件从以下内容更改来启用 Windows 身份验证：

```
<authentication mode="Forms"/>
```

到以下内容：

```
<authentication mode="Windows"/>
```

我们的单元测试如下所示：

```
[Test]
public void Should_Set_Logged_In_User_To_ViewData()
{
    var todoController = new TodoController();
    todoController.HttpContext.User = new GenericPrincipal(new GenericIdentity("Jonathan"), null);
    var result = (ViewResult) todoController.Index();
    Assert.AreEqual("Jonathan", result.ViewData["UserName"]);
}
```

测试可以编译，但运行测试时会出现一个大问题。我们在第 7 行遇到 NullReferenceException，因为 HttpContext 为 null。尝试设置 HttpContext 会遇到另一个障碍：它没有 setter 属性。我们唯一的选择是为这个对象创建存根，但与其自己动手，不如利用 MVCContrib 的朋友们已经为我们完成的繁重工作。

#### 使用 MVCContrib 的 TestControllerBuilder 测试控制器

在改进测试之前，我们需要安装 MVCContrib。从下载中，我们需要在项目中引用两个动态链接库 (DLL)：MVCContrib.TestHelper.dll 和 RhinoMocks.dll。Rhino Mocks 是一个开源的模拟和存根框架，它

#### Joe 问道...
#### 为什么要为对象创建存根？

存根对象，也称为存根，是真实对象的非生产模仿。在隔离测试组件时很有用——在这里，将 HttpContext 与 TodoController 分离，当我们无法轻松创建依赖类时。由于 HttpContext 仅存在于 Web 服务器容器中，我们使用一个充当它的存根。这样我们就可以在不启动 Web 服务器的情况下测试 TodoController。

在 .NET 中很受欢迎。MVCContrib 的 TestHelper 库在编写断言时提供了一些快捷方式。它有自己的 ActionResult 扩展方法，允许我们测试结果而无需进行迄今为止所做的强制转换。例如，一旦导入这些库，我们迄今为止使用的断言—var result = (ViewResult) todoController.Index()—可以替换为 todoController.Index().AssertViewRendered()。

MVCContrib 最重要的组件之一是能够访问 HttpContext 的存根。要实现测试，我们将不得不使用关键类 TestControllerBuilder，它对我们的控制器进行插装，以便我们可以访问 HttpContext。我们通过以下方式将 TestControllerBuilder 添加到失败的测试中：

```
[Test]
public void Should_Set_Logged_In_User_To_ViewData()
{
    var todoController = new TodoController();
    var builder = new TestControllerBuilder();
    builder.InitializeController(todoController);
    builder.HttpContext.User =
        new GenericPrincipal(
        new GenericIdentity("Jonathan"), null);
    Assert.AreEqual("Jonathan",
        todoController.Index().
        AssertViewRendered().ViewData["UserName"]);
}
```

注意，在第 6 行，我们调用 InitializeController(Controller controller) 来在 HttpContext 上设置存根。我们不是在 TodoController 本身上设置上下文，而是在生成器上设置。这消除了 null 异常，并允许我们向控制器代码添加内容以使其通过：

```
Download controllers/TodoController.cs

public ActionResult Index()
{
    ViewData["UserName"] = User.Identity.Name;
    ViewData.Model = Todo.ThingsToBeDone;

    return View();
}
```

在这里，我们从 HttpContext 将用户名添加到 ViewData 中。

现在断言通过了，因为这段代码使其工作。使用 AssertViewRendered()（MVCContrib TestHelper 库的扩展方法）可以避免我们进行强制转换。还有其他有用的扩展，包括 AssertActionRedirect()，它替代了我们将 ActionResult 强制转换为 RedirectToRouteResult 的用法。这两者都使我们的测试更加清晰，并最终使其更容易编写。

测试通过后，现在是时候向 /View/Todo/Index.aspx 添加一些代码来完成此功能了。以下是代码片段：

```
Download controllers/New_Todo.aspx

<%@ Content ID="Content2"
    ContentPlaceHolderID="MainContent" runat="server" %>

<h2><%= ViewData["UserName"] %>'s Todos</h2>

// ... rest of file remains the same
```

视图代码稍作修改，将用户名直接呈现在页面标题中。更好的做法是仅检索 ViewData 而不是直接访问 Session，因为这可以将其他组件排除在视图之外。

现在可以使用 MVCContrib 完全测试 HttpContext。我们可以继续使用它来实现应用程序中需要使用 HttpSessionState 的一些新功能。

#### 使用 Session 添加活动摘要

你可以在任何控制器中通过 Session 属性访问 HttpSessionState。会话对于在同一用户的请求之间存储信息很有用。例如，购物车中包含

#### 当开源不适用时

有时我们会遇到公司政策或特定法律要求，这些要求阻止我们使用开源软件。虽然从开发者的角度来看这可能令人沮丧，但我们必须尝试理解业务原因。并非所有开源项目在认可度方面都相等。例如，NUnit 被广泛接受，而 MVCContrib 相对较新。

许多开源项目没有官方供应商支持。通常只是几个开发者在业余时间编写代码，公司为软件支付许可费是因为它有支持保障。公司觉得在支付支持费用时，可以找人来修复错误或获得工具使用帮助。这就是为什么到目前为止，我们没有使用 MVCContrib 来解决所有测试问题。但现在我们已经介绍了测试控制器的更困难方法，我们将介绍一种更简单的方法。

其中的产品数量是存储在 HttpSessionState 中的信息的经典示例。你可以通过赋值将任何对象添加到 Session 中，例如 Session["key"] = "someValue";，或者通过键入 var someVariable = Session["key"] 来检索它。但是，请注意，在 Session 中存储对象在内存和应用程序性能方面都很昂贵。适合存储在 Session 中的信息既小又会在用户注销后被丢弃。否则，你可以考虑将其存储在数据库中。

与 User 类似，Session 可以通过 HttpContext 访问，并且需要使用我们的新工具 TestControllerBuilder。我们想要向应用程序添加一个页面，向我们显示登录以来添加了哪些待办事项。类似于网上银行显示会话期间的账单或转账，GetOrganized 将告诉我们登录以来添加了哪些待办事项。

首先我们将学习如何使用 Session 来跟踪用户的待办事项活动。





#### 将待办事项添加到 SessionSummary 中

我们将创建一个名为 SessionSummary 的新类，用于跟踪已添加的待办事项。该类将附加到 Session。我们将在 Model 目录下创建 SessionSummary，因为它最终将拥有自己的控制器和视图。SessionSummary 的代码如下：

```
Download controllers/SessionSummary.cs
public class SessionSummary
{
    public List<Todo> AddedTodos { get; private set; }

    public SessionSummary()
    {
        AddedTodos = new List<Todo>();
    }

    public bool Equals(SessionSummary other)
    {
        if (ReferenceEquals(null, other)) return false;
        if (ReferenceEquals(this, other)) return true;

        //This Equals makes sure what's in the lists is
        // compared, not the reference equality
        if (other.AddedTodos.Count != other.AddedTodos.Count)
            return false;

        for (int i = 0; i < other.AddedTodos.Count; i++)
        {
            if (!(other.AddedTodos[i].Equals(AddedTodos[i])))
                return false;
        }

        return true;
    }

    public override bool Equals(object obj)
    {
        if (ReferenceEquals(null, obj)) return false;
        if (ReferenceEquals(this, obj)) return true;
        if (obj.GetType() != typeof (SessionSummary))
            return false;

        return Equals((SessionSummary) obj);
    }

    public override int GetHashCode()
    {
        return (AddedTodos != null ? AddedTodos.GetHashCode() : 0);
    }
}
```

此类包含一个 Todo 项列表，但由于对象创建时列表未初始化，我们在构造函数中初始化 AddedTodos。你会注意到第 17 行，Equals() 方法检查的是列表的内容，而不是列表本身的引用。

下一步是为 TodoController 的 Create(Todo todo) 编写测试，以验证在创建 Todo 后，我们也将其放入 Session。这意味着回头修改第 3.3 节“创建待办事项”（第 56 页）中的旧测试 Should_Add_Todo_Item()，使其如下所示：

```
[Test]
public void Should_Add_Todo_Item()
{
    var todo = new Todo
    {
        Title = "Learn more about ASP.NET MVC Controllers";
    };

    var sessionSummary = new SessionSummary();
    sessionSummary.AddedTodos.Add(todo);

    var todoController = new TodoController();
    var builder = new TestControllerBuilder();
    builder.InitializeController(todoController);

    todoController.Create(todo).AssertActionRedirect().ToAction("Index"));

    Assert.Contains(todo, Todo.ThingsToBeDone);
    Assert.AreEqual(sessionSummary, todoController.Session["SessionSummary"]);
}
```

与测试 User 类似，我们需要初始化 TestControllerBuilder，以确保在尝试访问 Session 时不会出现 NullReferenceException。

请注意，我们使用 AssertActionRedirect() 方法配合 ToAction(string actionName)，而不是使用 Assert.AreEqual()。这是 MvcContrib 的另一个便捷方法，有助于缩短并澄清我们的控制器测试。

此测试目前失败，要使其通过，我们需要修改私有方法 CreateTodo()。我们希望在那里进行更改，以便当 Thought 转换为 Todo 时，它也会被添加到 SessionSummary 中。

将 SessionSummary 添加到 Session 的代码如下：

```
private void CreateTodo(Todo todo)
{
    Todo.ThingsToBeDone.Add(todo);
    if (Session["SessionSummary"] == null)
        Session["SessionSummary"] = new SessionSummary();

    var summary = ((SessionSummary) Session["SessionSummary"]);
    summary.AddedTodos.Add(todo);
}
```

这样测试就通过了！查看这段代码，我们会发现，我们首先在第 4 行检查是否已在键 SessionSummary 中存储了 Session。此检查很重要，可防止用户首次添加待办事项时出现空对象。

值得注意的其他代码在第 7 行，我们将从 Session 中获取的结果转换为我们期望的 SessionSummary。这就是从 Session 中检索对象的方法。修改 SessionSummary 后，我们不需要重新分配 Session，因为它是按引用更新的。现在我们已将所需信息填充到 Session 中，可以将其显示给用户了。

#### 显示 Session 信息

将所有这些信息存储在 Session 中是第一步。第二步是将信息显示给 GetOrganized 的用户。在这里，我们讨论的是待办事项，但通常我们会有需要多个屏幕才能完全填写的对象。例如，如果用户注册需要大量信息，可能会拆分为多个屏幕。使用 Session 存储信息，直到所有步骤完成，可以防止过早的数据库调用。

现在让我们显示这些待办事项。我们需要一个新控制器来显示 SessionSummary。通过测试驱动的代码如下：

```
[Test]
public void Should_Display_SessionSummary_On_Index()
{
    var summary = new SessionSummary {
        AddedTodos = {
            new Todo { Title = "Complete Management Report" }
        };
    };

    var sessionController = new SessionController();
    var builder = new TestControllerBuilder();
    builder.InitializeController(sessionController);
    builder.Session["SessionSummary"] = summary;

    Assert.AreEqual(summary,
        sessionController.Index().AssertViewRendered().ViewData.Model);
}
```

此测试失败，因为我们在 SessionController 的模型中没有设置任何内容。此测试中不同的一点在第 13 行。我们正在设置预期，即会话中存在来自先前请求的信息。让我们使测试通过：

```
public class SessionController : Controller
{
    public ActionResult Index()
    {
        if (Session["SessionSummary"] == null)
            Session["SessionSummary"] = new SessionSummary();

        return View(Session["SessionSummary"]);
    }
}
```

测试现在已通过，我们还在第 8 行使用了之前学到的快捷方式，将模型传递给 View()。如果 Session 为空，我们会执行类似的检查，就像在 TodoController 的私有方法 CreateTodo() 中所做的那样。

拥有一个可正常工作并设置模型的控制器，意味着我们可以使用简单的类型化视图来显示内容，如下所示：

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Views/Shared/Site.Master" Inherits="System.Web.Mvc.ViewPage<GetOrganized.Models.SessionSummary>" %>

<asp:Content ID="Content1" ContentPlaceHolderID="MainContent" runat="server">
<h2>New Things You Have to Do</h2>
<ul>
<% foreach (var todo in Model.AddedTodos) { %>
<li><%= Html.Encode(todo.Title) %></li>
<% } %>
</ul>
</asp:Content>
```

![](img/320cd084e0bdaf97366e27906718bb67_107_0.png)

图 5.5：使用 HttpSessionStore 显示短期信息，例如登录后新添加的待办事项。

视图代码遍历 AddedTodos，以无序列表的形式显示项目。这满足了我们的需求，现在我们知道本次会话中添加了哪些新待办事项，如图 5.5 所示。

HttpContext 不仅可用于会话信息，还可用于上传和下载文件。为此，它与操作结果 FilePathResult 协作。

### 5.5 操作文件

一图胜千言，在我们的应用程序中创建新 Thought 时上传草图、图表和照片，还有什么比这更能说明这一点的方法呢。我们还需要借助 FilePathResult（一种从 Web 服务器向桌面流式传输文件的操作结果）来查看和下载这些图像。在本节中，我们将处理上传图像并将其下载以保存到计算机上。

由于安全问题，以下代码尚未准备好用于生产环境。当允许用户向网站上传文件时，最佳实践是让 Web 应用程序将其保存到 Web 无法访问的目录中。这样，您可以在将文件提供给其他人查看之前执行一些验证，例如病毒扫描。为了简化此处的学习，这些预防措施已被故意跳过。





#### 将图片上传到我们的想法中

在创建页面中，我们将添加一个字段来上传图片，以便日后查看。在修改 /View/Thought/Create.aspx 之前，我们将扩展 ThoughtController 中 Create(Thought thought) 方法的测试。在更改之前，我们应该先回顾旧测试当前的功能：

```
Download controllers/ThoughtControllerTest.cs

[Test]
public void Should_Add_A_Thought_On_Create()
{
    Thought newThought = new Thought
    {
        Id = 3,
        Name = "Research big screen TVs",
        Topic = Topic.Topics.Find(topic => topic.Name == "Home"),
    };

    var result = (RedirectToRouteResult)
    new ThoughtController().Create(newThought);

    Assert.Contains(newThought, Thought.Thoughts);
    Assert.AreEqual("Index", result.RouteValues["Action"]);
}
```

该测试将一个 Thought 添加到 ThoughtController，确保它被添加到集合 Thought.Thoughts 中，并重定向到 Index() 操作。

现在我们将引入比之前更多的 Rhino Mocks 用法。由于上传的文件通过 HttpContext.Request.Files 访问，我们需要对 TestControllerBuilder 无法处理的文件进行存根。当我们添加新文件并将其存储在目录中（在即将展示的示例中是 UserContent 目录）时，需要确保文件名唯一。一种简单的方法是随机生成一个数字并添加到文件名前面；例如，picture.jpg 变为 12345-picture.jpg。因此，修改后的测试如下所示：

```
Download controllers/ThoughtControllerTest.cs

[Test]
public void Should_Add_A_Thought_And_Upload_An_Image_On_Create()
{
    Thought newThought = new Thought
    {
        Id = 3,
        Name = "Research big screen TVs",
        Topic = Topic.Topics.Find(topic => topic.Name == "Home"),
    };
    MockRepository mocks = new MockRepository();
    var file = mocks.Stub<HttpPostedFileBase>();
    Expect.Call(file.FileName).Return("bigscreen.jpg");
    Expect.Call(file.ContentLength).Return(12);
    mocks.Replay(file);
    var thoughtController = new ThoughtController();
    var builder = new TestControllerBuilder();
    builder.InitializeController(thoughtController);
    builder.Files["ImageAttachment"] = file;
    thoughtController.Create(newThought).
    AssertActionRedirect().ToAction("Index");
    Assert.Contains(newThought, Thought.Thoughts);
    Assert.IsTrue(newThought.
    ImageAttachment.Contains("UserContent/"));
    Assert.IsTrue(newThought.
    ImageAttachment.Contains("~bigscreen.jpg"));
}
```

在第 11 行，我们引入了 Rhino Mocks 的 MockRepository。该类生成新的存根或模拟对象。由于 Request.Files 的接口是只读的，我们从 MockRepository 创建一个存根，用于模拟对 HttpPostedFile 的调用，即我们假装上传的文件。

我们需要接收回一个文件名，因此在第 13 行，我们使用 Rhino Mocks 的 Expect() 方法将属性 FileName 存根为返回 bigscreen.jpg。为了完成存根，我们使用 HttpPostedFile 调用 Replay(object obj)。Replay(object obj) 告诉 Rhino 执行最后一条 Expect() 语句中包含的命令。

配置好存根 HttpPostedFile 后，我们在第 20 行使用 TestControllerBuilder 调用实际附件。这意味着我们期望在上传文件的页面上有一个名为 ImageAttachment 的 input 标签。为了测试添加到文件名中的随机数字，我们在第 28 行需要进行两次单独的 AreEquals() 调用。测试随机数字的另一种方法是通过我们可以存根的提供程序注入行为，但在这种情况下，这种简单的权宜之计已经足够了。

测试现在失败了。让我们使其通过：

```
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Create(Thought newThought)
{
    newThought.Topic =
    Topic.Topics.
    Find(topic => topic.Id == newThought.Topic.Id);

    HttpPostedFileBase file = Request.Files["ImageAttachment"];
    if (file.ContentLength != 0)
    {
        int randomNumber =
            new Random().Next(100000, Int32.MaxValue);
        string imgUrl =
            "UserContent/" + randomNumber
            + "." + file.FileName;
        file.SaveAs(
            Server.MapPath("~/UserContent/") + "/" +
            randomNumber + "." + file.FileName);
        newThought.ImageAttachment = imgUrl;
    }

    Thought.Thoughts.Add(newThought);
    return RedirectToAction("Index");
}
```

在第 8 行，我们从 Request.Files 中提取文件，并确保有人实际附加了文件，然后再准备将其保存到 Web 服务器。Random 类在第 13 行将一个六到十位的数字添加到我们保存的文件名中。这有助于防止名称冲突，但为了保险起见，我们可能在第 19 行实际保存文件并将其附加回 Thought 之前先执行 File.Exists。

一旦将 ImageAttachment 添加到 Thought，测试就会通过。我们可以看看如何将其与我们的 /View/Thought/Create.aspx 连接起来：

```
Download controller/Thought/Create.aspx

<form action="Create" method="post" enctype="multipart/form-data">
<fieldset>
<legend>Fields</legend>
<p>
<label for="Id">Id:</label>
<%= Html.TextBox("Id") %>
<%= Html.ValidationMessage("Id", "*") %>
</p>

<p>
<label for="Name">Name:</label>
<%= Html.TextBox("Name") %>
<%= Html.ValidationMessage("Name", "*") %>
</p>

<p>
<label for="Topic">Topic:</label>
<%= Html.DropDownList("Topic.Id",
    (List<SelectListItem>) ViewData["Topics"]) %>
</p>
```

![](img/320cd084e0bdaf97366e27906718bb67_111_0.png)

图 5.6：添加类型为 File 的 input 标签会添加用于附加文件的浏览选项。

```
<p>
Attachment: <input type="file" name="ImageAttachment" />
</p>
<p>
<input type="submit" value="Create" />
</p>
</fieldset>
</form>
```

向网站上传文件涉及修改页面的 HTML 以接受 multipart 表单数据。这意味着我们需要移除 HTML 的 BeginForm()，改为编写自己的表单，使其编码 enctype 为 multipart/form-data。我们还必须添加名为 ImageAttachment 且类型为 file 的输入字段，以便与控制器端查找的字符串匹配。我们可以在图 5.6 中看到代码的实际效果。接下来，我们将下载并查看我们的图片。

#### 使用 FilePathResult 进行下载

保存或显示文件内容与上传文件同样重要。GetOrganized 需要能够在查看 Thought 时显示附加的图片或下载它们。既然上传功能现已可用，我们现在可以继续实现下载功能。

我们希望为名为 Download(int id) 的新操作编写一个测试，该操作将返回 FilePathResult。我们的测试如下所示：

```
[Test]
public void Should_Download_File_With_Random_Number_Removed_From_Name()
{
    var expectedThought = Thought.Thoughts.First();
    expectedThought.ImageAttachment =
        "UserContent/232923-picture.jpg";

    var fileresult = new ThoughtController().
        Download(expectedThought.Id);
    AssertResults<FilePathResult>();

    //actual filename on web server
    Assert.AreEqual("UserContent/232923-picture.jpg",
        fileresult.FileName);

    //file name that user downloads
    Assert.AreEqual("picture.jpg", fileresult.FileDownloadName);
}
```

此测试的关键在于，我们使用另一个 MVCContrib 方法 AssertResults<FilePathResult>() 来验证我们正在向输出返回一个文件。我们将断言的另外两个字段是 FileName，它表示 Web 服务器上的文件本身，以及 FileDownloadName，即保存在用户计算机上的文件名。在此测试中，我们希望确保随机数字被排除在下载名称之外，因为它们对用户来说毫无意义。

让我们继续使测试通过：

```
// GET: /Thought/Download/5
public FilePathResult Download(int id)
{
    Thought thought = Thought.Thoughts.Find(x => x.Id == id);

    return File("~/" +
        thought.ImageAttachment, "application/octet-stream",
        thought.GetFileName(thought.ImageAttachment)
        .Split(new[] { '~' }, 2)[1];
}
```



要返回 FilePathResult，我们使用 File() 方法。我们指定 Web 服务器上文件的物理路径，该路径从 ImageAttachment 获取，内容类型为 application/octet-stream，以及我们希望在用户机器上保存文件的名称。要获取文件的物理路径，我们必须在路径前添加 ~/，因为此标记表示 Web 应用程序的根目录。

多用途互联网邮件扩展（MIME）类型设置为 application/octet-stream，以提示用户下载文件，而不是在浏览器中查看图像。例如，MIME 类型 image/jpg 会在浏览器中将同一文件呈现为图像。在 File() 的最终版本中，我们对文件名调用 Split() 以删除随机数。

这会导致测试通过，但现在我们需要在 /View/Thought/Index.aspx 视图中添加一个下载附加图像的链接：

```
Download controllers/Thought_Index.aspx

<%@ Page View/Thought/Index.aspx %>
<td>
<% = item.ImageAttachment != null ?
Html.ActionLink("Download Image", "Download", new { item.Id })
: MvcHtmlString.Empty %>
</td>
```

由于并非每个 Thought 都附带图像，因此我们在 Index.aspx 页面上放置的链接需要取决于是否已设置 ImageAttachment 属性（图 5.7，见下一页）。经过该检查后，我们需要生成指向 Download() 操作的操作链接，并传递 Thought 的 Id。

现在我们可以在 GetOrganized 中上传和下载图像了。当今大多数商务用户都非常熟悉电子邮件附件，并期望上传和下载是其应用程序的一部分。

#### 接下来

我们已使用操作筛选器构建安全性，并学习了如何使用操作结果下载文件。我们还知道如何让控制器使用 HttpSessionState 存储某些类型的信息。在整个 GetOrganized 的开发过程中，以及在本书第三部分“与其他框架集成”中，我们将继续利用这些功能。

接下来，我们将重点介绍如何借助母版页使我们的视图更具视觉吸引力和可重用性，并将看到一些更有用的 HTML 辅助程序。

![](img/320cd084e0bdaf97366e27906718bb67_114_0.png)

图 5.7：将 MIME 类型更改为 application/octet-stream 会提示用户下载或打开文件。

## 第 6 章

## 使用 HTML 辅助程序和母版页增强视图

构建成功的 Web 应用程序需要出色的设计和可用性，而不仅仅是强大的功能。以 Facebook 为例。当 Facebook 首次推出时，其功能与 MySpace 几乎相同，但它更简洁、更易于使用。Facebook 的设计侧重于简单的三列布局，而 MySpace 则有多个磁贴，允许用户在主页上放置他们想要的任何 HTML 标记。Facebook 之所以获得部分人气，是因为 MySpace 的设计不够易用。¹ 因此，让我们不要忽视设计：在本章中，我们将致力于让我们的示例应用程序看起来更好。

到目前为止，我们已使用 HTML 辅助程序通过文本框和下拉列表等常见标记来呈现、创建和编辑模型数据。GetOrganized 在样式方面目前还有很大改进空间。在本章中，我们将使用层叠样式表 (CSS) 和母页的实现来改进网站的外观。我们还将致力于构建自己的 HTML 辅助程序，以将表现逻辑从视图移至可测试的类。这将有助于验证用户输入并显示友好、信息丰富的验证消息。最后，我们将讨论高级视图辅助程序，它是传统 ASP.NET Web 控件的 MVC 对应物。所有这些都将使 GetOrganized 成为一个更加用户友好的应用程序。

首先，我们将学习一种新的 HTML 辅助程序方法来呈现单选按钮（图 6.1，见下一页）。

你打算什么时候完成？
- 立即完成
- 稍后
- 也许永远不会
- 永远不会

图 6.1：与下拉列表相比，单选按钮以更直观的方式显示选项。

### 6.1 使用 HTML 辅助程序使我们的网站更具呈现性

有时，我们希望向用户显示一个比下拉列表强调更大后果的选项。单选按钮非常适合此目的，因为它们清楚地向用户显示他们正在不同路径之间进行选择。对于 GetOrganized，我们希望强调在 Thought 和 Todo 之间进行选择，这些是我们稍后要处理的内容。在我们在第 4.4 节“控制器之间的对话”（第 87 页）中离开 ThoughtController 类时，我们正在将 Thought 转换为 Todo。这对于可以轻松映射到单个任务的 Thought 来说效果很好，但我们还希望能够处理大想法以及我们想在未来处理的想法。例如，将 Thought“构建一个复杂系统”转换为单个 Todo 并不太合理。那是一个将花费我们大量时间的项目，而现在我们已经忙于学习 MVC 了。但是，如果我们认为该想法在未来仍会引起我们的兴趣，我们希望将其放入新的 Someday 类别中。要构建此功能，我们需要修改 Process.aspx 视图，添加将 Thought 转换为 Todo 或 Someday 的选项。

#### 再次处理 Thought：可操作还是也许有一天

首先，让我们通过测试来驱动 Thought 的转换。为此，我们需要稍微修改 Thought 模型：

```
Download LoadThoughts.cs

public class Thought
{
    public static List<Thought> Somedays = new List<Thought>()
    {
        new Thought(Name = "Learn Smalltalk",
            Topic = Topic.Topics.Find(topic => topic.Name == "Work"))
    };
}

public static List<Thought> CurrentThoughts = new List<Thought>
{
    new Thought{Name = "Learn C# 3.5.",
        Topic = Topic.Topics.Find(topic => topic.Name == "Work")},
    new Thought{Name = "Build a Killer Web Application",
        Topic = Topic.Topics.Find(topic => topic.Name == "Home")}
};

public int Id { get; set; }
public Topic Topic { get; set; }
public string Name { get; set; }
public string ImageAttachment { get; set; }
}
```

与其创建一个名为 Someday 的类，不如在第 3 行添加一个列表来存储我们的 Somedays。我们在这里没有创建新类，因为 Someday 与 Thought 完全一样，只是我们不会在很长一段时间内将其付诸行动。面向对象编程的单一职责原则（参见下一页的 Joe Asks...）告诉我们，每个类只有一个工作或功能。为 Someday 定义一个与 Thought 不同的新工作将很困难；因此，我们不会创建新类。

变量名 Thoughts 现在具有歧义，因此将其重命名为 CurrentThoughts 有助于澄清这一点。我们在第 9 行将集合 Thoughts 重命名为 CurrentThoughts。重命名是一种常见的重构。使用 Re-Sharper 时，我们使用快捷键 [F2] 来帮助我们澄清类的意图。在任何重构之后，运行整个测试套件是一种良好的做法。

这样可以确保在继续之前一切仍然正常；还记得图 2.2（第 34 页）中的“红、绿、重构”吗？

让我们在 ThoughtControllerTest 中编写一个测试，如下所示：

```
[Test]
public void ShouldConvert_A_Thought_To_A_Someday()
{
    Thought writeACompiler = new Thought { Name = "Write a Compiler" };
    new ThoughtController().MakeASomeday(writeACompiler).
    AssertActionRedirected().ToAction("Process");
    Assert.Contains(writeACompiler, Thought.Somedays);
    Assert.IsFalse(Thought.CurrentThoughts.Contains(writeACompiler));
}
```

#### Joe 问道...

#### 什么是单一职责原则？

单一职责原则通常缩写为 SRP，是 SOLID 面向对象设计的五项原则之一。“SRP 表示每个类只有一个职责。这是判断一个类是否需要拆分为两个类，或者是否应该存在的一个测试。例如，如果你有一个类，你描述为‘此类管理用户的地址、他们的登录方式以及他们最近购买的内容……’，那么它做的事情就太多了。在描述类时使用‘和’一词是一种代码异味。请记住 SRP，因为它有助于保持类的简洁。

- * http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod

在这里，我们做出两个断言，以确保 Thought 从 CurrentThoughts 中移除并移入 Somedays。然后，我们使用 MVCContrib 扩展方法 AssertActionRedirect.ToAction(string actionName) 断言重定向到 Process() 操作。

让我们通过在 ThoughtController 中实现新方法来使此测试通过：

```
Download Views/ThoughtController.cs

// POST: /Thought/MakeASomeday

[HttpPost]
public ActionResult MakeASomeday(Thought aThoughtToDoSomeday)
{
    Thought.Somedays.Add(aThoughtToDoSomeday);
    Thought.CurrentThoughts.Remove(aThoughtToDoSomeday);
    return RedirectToAction("Process");
}
```

MakeASomeday() 方法的实现遵循测试中列出的断言。我们从 CurrentThoughts 集合中移除新的 Thought，并将其添加到 Somedays 集合中。我们重定向到 Process() 操作，以提示用户处理下一个 Thought。





我们需要让此功能在视图中正常工作，因此我们将修改 Process.aspx 中的代码，并引入此处所示的单选按钮选择器：

```
ActionLink: <%= Html.RadioButton("IsActionable",
    "Action", true, new { id = "actionRadio" }) %>
    Maybe Someday: <%= Html.RadioButton("IsActionable",
    "MaybeSomeday", false, new { id = "someDayRadio" }) %>
<div id="actionDiv">
<fieldset>
<legend>Actionable</legend>
<% /... convert Todo form removed to shorten %>
</fieldset>
<div id="someDayDiv">
<% using (Html.BeginForm("MakeASomeday", "Thought")) { %>
<fieldset>
<legend>Maybe Someday</legend>
<%
    <%= Html.Hidden("Id", Model.Id) %>
    <%= Html.Hidden("Name", Model.Name) %>
    <%= Html.Hidden("Topic.Id", Model.Topic.Id) %>
    <input type="submit" value="Do it Someday" />
</fieldset>
<% } %>
</div>
```

首先要注意引入的单选按钮 HTML 助手方法 RadioButton(string propertyName, string valueOfSelection, bool isSelected)。在第 2 行，我们添加了两个单选按钮：一个用于用户认为该 Thought 是可执行的情况，另一个用于它是“也许/将来”活动的情况。在这些行中，我们向 HTML 助手引入了另一个重要组件，即将 new (id = "actionRadio") 传入参数。使用此语法在页面呈现时会创建唯一的 id 属性。这不仅限于单选按钮。我们可以使用 HTML 的最后一个参数来传入任何想要呈现的 HTML 属性。另一个示例是传入 CSS 类属性，我们将在第 6.1 节“为 HTML 助手添加一点 CSS”（第 133 页）中这样做。如果您不熟悉 CSS，Patrick Griffith 的网站上有一个快速教程。2

2. http://www.htmldog.com/guides/cssbeginner/

![](img/320cd084e0bdaf97366e27906718bb67_120_0.png)

图 6.2：在此处同时显示两个 div 是糟糕的用户设计。让我们使用 jQuery 仅显示所选内容。

在第 6 行和第 12 行，我们创建了两个不同的 HTML div 标签，为两种场景构建独立的 HTML 表单。在 doItSomedayDiv 的第 13 行，我们将表单连接到 ThoughtController 的 MakeActionSomeday() 操作。添加此内容后，我们可以启动应用程序，然后将 Thoughts 移动到我们将来要处理的活动集合中（图 6.2）。

现在我们有了一个新问题：无论用户选择哪个单选按钮，都会显示两个 div。为了解决这个问题，我们使用了一点 jQuery 来使页面更易于使用。

#### 使用 jQuery 隐藏和显示 Div

回到第 4.3 节“使用 jQuery 添加一点颜色”（第 80 页），我们向 GetOrganized 插入了一个颜色选择器。这次，我们将使用 jQuery 根据所选单选按钮来显示“可执行”或“也许/将来”部分。如果您对 jQuery 完全陌生，阅读 http://jquery.com 上的教程，了解选择器、事件和效果的基础知识将很有帮助。

目前，当用户单击“可执行”或“也许/将来”按钮时，我们希望隐藏正确的 div。以下是我们在 Process.aspx 中的实现方式：

```
Download View/Process.aspx
Line 1
1
<asp:Content ID="Content2" ContentPlaceHolderID="Head"
   runat="server">
   <script type="text/javascript">
   $(document).ready(function(){
5
   $("#actionRadio").click(function(){
      $("#actionDiv").slideDown();
      $("#someDayDiv").slideUp();
   });
10
   $("#someDayRadio").click(function(){
      $("#actionDiv").slideUp();
      $("#someDayDiv").slideDown();
   });
15
   });
   </script>
</asp:Content>
```

在第 2 行，我们通过内容占位符将 JavaScript 添加到页面的 head 部分。我们将在本章后面的第 6.3 节“使用母版页简化页面布局”（第 139 页）中详细介绍内容占位符。接下来，我们定义标准的 jQuery 块，JavaScript 代码将在其中执行：

```
$(document).ready(function() { ... })
```

第 6 行和第 11 行本质上是同一函数的反向操作。它们各自首先将单击事件绑定到各自的单选按钮。接下来，我们将使用 slideUp 隐藏一个 div，并使用 slideDown 显示另一个 div。当我们加载页面并单击单选按钮时，现在可以根据需要显示或隐藏正确的 div 了。

效果好多了，但页面首次加载时，我们仍然看到两个框。让我们使用一点 CSS 在页面首次加载时隐藏这两个 div。

#### 为 HTML 助手添加一点 CSS

在上一节中，我们最初编写 Process.aspx 代码时，为这些 div 赋予了特定名称，并可以通过 jQuery 访问它们。

为了在页面加载时隐藏这些 div，我们将在 CSS 中定义两个样式，如下所示：

```
<asp:Content ID="Content2" ContentPlaceHolderID="Head"
runat="server">
<style type="text/css">
#actionDiv {
	display: none;
}
#someDayDiv {
	display: none;
}
</style>
// ... omitted javascript ...
</asp:Content>
```

我们不是使用 script 标签，而是创建一个 style 标签来为这两个 div 设置 CSS 样式。jQuery 允许我们按 ID 选择元素；CSS 也具有相同的功能。我们定义了两个样式：一个用于 #actionDiv，另一个用于 #someDayDiv。每个的 display 属性都设置为 none。请注意，大多数时候我们会将样式和 JavaScript 提取到单独的文件中。要将 CSS 提取到单独的文件，我们只需插入以下代码：

```
<link rel="stylesheet" type="text/css" href="FileName.css" />
```

然后删除 style 标签，并将内容粘贴到新文件中。同样，对于 JavaScript，我们只需插入以下 HTML：

```
<script type="text/javascript" src="FileName.js"></script>
```

现在将我们的脚本内容放入该文件中，搞定！将 CSS 和 JavaScript 分离到文件中大多数时候会使它们更易于阅读。

在本章开始时，我们说过要改善网站的外观和感觉。这最容易通过 CSS 来实现。在编程视图时，通过使用 id 和 class HTML 属性，我们可以在单独的文件中为整个网站应用样式。这不仅确保了一致性，而且当所有样式都在一个地方时，也使调整视觉外观变得容易。

我们已经讨论了通过 id 属性应用样式，但我们也需要知道如何使用 class 属性。CSS 类作用于 HTML 文档中应用了 class="nameOfClass" 属性的每个元素。在我们的 HTML 助手上使用 CSS 类，使我们能够自定义网站的外观和感觉。在上一节中，我们学习了如何通过 new (id = "nameOf") 为单选按钮添加参数。同样，如果我们想添加 CSS 类，则使用 new (@class = "className")。请注意，我们必须应用特殊字符 @，因为在 C# 中，class 是一个关键字，表示新对象定义，这会导致编译器错误。

了解更多关于如何使用 HTML 助手的知识后，我们现在可以致力于扩展 HTML 助手，以构建我们自己的颜色下拉框。当我们创建 Thought 并选择其 Topic 时，我们会在视觉上将颜色与其关联。

### 6.2 构建自定义 HTML 助手

在开发应用程序时，标准 HTML 助手可以满足我们的大部分需求。但是，我们经常需要扩展它们，例如当我们希望在多个页面上以略有不同的方式显示标准输入标签时。传统的 ASP.NET 会通过 Web 控件或用户控件来实现这一点。而在 MVC 中，我们通过自定义 HTML 助手来实现。我们还将在第 6.5 节“使用高级 HTML 助手替换 Web 控件”（第 146 页）中讨论高级 HTML 助手。

回到第 4.2 节“使用 FormCollection 和 TempData 对象”（第 77 页），我们在视图中直接使用了 ColorTranslator 上的 ToHtml() 方法。由于没有单元测试覆盖视图，这从来都不是好做法。我们希望使视图代码尽可能简单，因此将此类逻辑封装到单独的视图助手中。在本节中，我们将扩展普通下拉列表，以显示其包含的 Topic 的颜色。

#### 为下拉列表着色

与其使用扩展方法将功能附加到 Html 类上，不如创建我们自己的类以避免混淆。这种有益的方法使对象保持小巧和特定。随着应用程序代码库变得越来越大，让所有内容都扩展 Html 可能会令人困惑。首先，我们创建一个目录来保存视图助手。按照惯例，我们可以添加 ViewHelpers 目录来为它们提供一个家。我们可以


现在通过创建名为 ColorDropDownHelperTest 的测试夹具来试驾 ColorDropDownHelper：

下载 Views/ColorDropDownHelperTest.cs

```
using GetOrganized.ViewHelpers;

[Test]
public void Should_Render_Colored_Drop_Markup()
{
    var workTopic = new List<Topic> { new Topic {Id=1,
    Name="Work", Color = Color.Red }};
    Assert.AreEqual(
        "select id=\"Topic_Id\" " +
        "name=\"Topic.Id\" style=\"background-color: transparent;\">"+
        "<option style=\"color: white; background-color: Red\" " +
        "value=\"1\">Work</option></select>",
        ColorDropDownHelper.Topic("Topic.Id", workTopic));
}
```

此测试给出了我们希望 HTML 辅助程序生成的实际 HTML 输出。在此示例中，我们将生成包含我们想要的 Topic 信息的 select 和 option 标签。我们预期对 Topic(string propertyName, List<Topic> topics) 的调用将修改 HTML 中的 style 属性，使其成为该 Topic 的特定背景颜色。如果我们传入颜色为红色的 workTopic，我们将看到 option 标签以红色呈现。此测试目前失败，因此让我们使其通过：

下载 Views/ColorDropDownHelper.cs

```
public static class ColorDropDownHelper
{
    public static string Topic(string name, List<Topic> options)
    {
        var select = new TagBuilder("select");
        select.MergeAttribute("style", "background-color: transparent;");
        select.MergeAttribute("name", name);
        select.GenerateId(name);

        var optionBuilder = new StringBuilder();
        foreach (var option in options)
        {
            var optionTag = new TagBuilder("option");
            optionTag.MergeAttribute("value", option.Id.ToString());
            optionTag.MergeAttribute("style", "color: white; background-color: " +
            ColorTranslator.ToHtml(option.Color));
            optionTag.SetInnerText(option.Name);
            optionBuilder.Append(optionTag.ToString(TagRenderMode.Normal));
        }
        select.InnerHtml = optionBuilder.ToString();
        return select.ToString(TagRenderMode.Normal);
    }
}
```

这是一段相当大的代码块，因此我们将使用之前的标记来指导我们。首先，我们将在标记 6 处使用 TagBuilder 类。该类生成我们正在使用的标签相关的 HTML，并包含一些其他有用方法。这将我们带到标记 7，我们在其中使用 MergeAttribute() 来添加透明背景颜色。Firefox 以及 Opera 和 Safari 等其他标准兼容浏览器要求将此设置为 transparent，以允许用户看到我们在单个下拉选项上设置的颜色。然而，此辅助程序仍存在一个问题，即当前选定的选项不会显示正确的颜色。这可以使用 JavaScript 来解决，但目前我们将其留待以后修复。我们还使用 MergeAttribute() 方法来添加标签的 name 属性，以便它与下一次 HTTP POST 关联。这是因为表单按名称提交内容，而非按 ID。该方法还将诸如 TopicId 之类的属性呈现为 Topic_Id，将点替换为下划线。

让我们继续在标记 8 中构建下拉列表的选项。我们想要创建一个 StringBuilder，因为 MVC 随附的当前 TagBuilder 目前不支持将它们相互嵌套。我们需要遍历列表中的每个 Topic 来呈现 option 标签。这与我们在 name 属性上创建 select 标签时所做的类似。我们在标记 9 中将 value 属性设置为 option 标签的 Id。然后，我们在标记 10 中使用转换器方法 ToHtml() 将每个选项设置为其 Topic 的背景颜色。之后，我们在标记 11 中添加适当的 TagRenderMode。我们使用的输出设置为 Normal 模式，该模式呈现带有完整开始和结束标签的标签。例如，在 Normal 模式下，select 标签看起来像 <select></select>。其他呈现模式在不同情况下很有用。例如，如果我们正在制作像图像标签那样自闭合的标签，可以使用 SelfClose。如果我们有一个像 div 这样跨越页面较大部分的标签，可以使用 StartTag 和 EndTag 呈现选项。最后，我们将构建的选项与 Select 标签连接起来。使用 Select 标签中的 InnerHtml，我们在标记 12 中将所有选项分配为在其内部呈现。

这使我们的测试通过，但我们需要对 ThoughtController 的 Create() 进行一些更改，以确保不再返回 SelectItems 列表。

我们将修改现有测试：

下载 Views/ThoughtControllerTest.cs

```
[Test]
public void Should_List_Topics_When_Creating_New_Thoughts()
{
    var expectedList = Topic.Topics;
    var viewDataOfTopics = new ThoughtController().
        Create().AssertViewRendered().ViewData["Topics"];
    Assert.AreEqual(expectedList, viewDataOfTopics);
}
```

在 MVCContrib 的帮助下，此代码已简化，逻辑已移至视图辅助程序。我们现在调用 AssertViewRendered() 并返回 viewDataOfTopics 以与加载的列表进行断言。由于我们现在不再需要 SelectItems，因此以下实现代码也已减少：

下载 Views/ThoughtController.cs

```
public ActionResult Create()
{
    ViewData["RealTopics"] = Topic.Topics;
    return View();
}
```

测试不仅现在通过了，而且 Create() 方法也更加精简。我们在这里所做的只是将 Topics 列表加载到 ViewData 中。让我们现在继续将我们的 HTML 辅助程序添加到 /Thought/Create.aspx 视图中：

下载 Views/Create.aspx

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Views/Shared/Site.Master" Inherits="System.Web.Mvc.ViewPage<GetOrganized.Models.Thought>" %>
<%@ Import Namespace="GetOrganized.Models" %>
<%@ Import Namespace="GetOrganized.ViewHelpers"%>
<asp:Content ID="Content1"
ContentPlaceHolderID="MainContent" runat="server">
    <!-- form setup and the rest of the form omitted -->
    <label for="Topic">Topic: </label>
    <%= ColorDropDownHelper.Topic("Topic.Id", (List<Topic>) ViewData["RealTopics"]) %>
    </p>
</asp:Content>
```

在第 5 行添加 import 语句引用了我们的新视图辅助程序，并允许我们在第 12 行使用它。下拉列表完成后，GetOrganized 的用户将能够更好地将 Thoughts 分类到不同的 Topics 中。

让我们继续更改网站的布局，使其看起来好得多。

### 6.3 使用母版页简化页面布局

我们在第 4.3 节“使用 jQuery 添加一些色彩”（第 80 页）中首次使用了母版页，当时我们将 jQuery JavaScript 文件添加到 HTML 页面的 head 部分。母版页是一组视图的通用模板。我们可以将其视为包含所有视图通用布局信息的超类。母版页自 ASP.NET 2.0 起就是一项功能，在 MVC 中也可用。ContentPlaceHolder 标签是母版页的关键元素。它们是特定于每个视图的页面定义区域。占位符存在于我们迄今处理的所有视图代码中；我们只是没有详细介绍它们的工作原理。首先，我们将借助 Microsoft ASP.NET Design Gallery 美化 GetOrganized 的主页。

#### 使用 ASP.NET 设计库

ASP.NET 设计库是一组免费的网站设计集合，可让您超越蓝灰色 MVC 布局。3 每个布局至少包含一个 Site.Master 母版页和一个 Site.css CSS 文件。大多数布局还包含其他图像、视图辅助程序和 JavaScript，帮助网站看起来更好。对于 GetOrganized，我们将使用名为 Gray Round 的布局，以获得圆角和简单菜单。尽管模板包含一个说明安装过程的 readme.txt 文件，但让我们一起完成此过程。

首先，我们需要下载此布局并解压缩。4 这些模板的结构包含 C# 和 Visual Basic 两个版本，但我们只对 DesignTemplateCS 文件夹中的 C# 版本感兴趣。此模板有一个 Site.Master 文件、一个 Site.css 文件、三个图像和一个名为 MenuItemHelper 的自定义 HTML 辅助程序。在复制 Site.Master 文件之前，我们需要提取我们添加的三行代码，以包含 jQuery 和 ColorPicker 插件。

3. http://www.asp.net/mvc/gallery
4. http://www.asp.net/80/mvc/gallery/View.aspx?ItemId=21




<head>
<!-- omitted other scripts -->
<link href=".../Content/colorpicker.css"
rel="Stylesheet" type="text/css" />
<script type="text/javascript"
src="<%=ResolveUrl("~/Scripts/jquery-1.4.1.js") %>"
</script>
<script type="text/javascript"
src="<%=ResolveUrl("~/Scripts/colorpicker.js") %>"
</script>
<asp:ContentPlaceHolder ID="Head" runat="server" />
</head>

暂时将它们复制到剪贴板。几分钟后，当我们将整个模板移过来后，你会把它们粘贴回来。移过模板意味着覆盖以下文件：

- Site.Master 放入 Views/Shared 目录。
- Site.css 和三个图片文件放入 Content 目录。
- MenuItemHelper 放入 ViewHelpers 目录。

将所有文件复制并包含到我们的 Visual Studio 解决方案中后，我们将旧母版页的内容粘贴回新的 Site.master。我们还对其进行微调，使其能与我们的应用程序配合使用：

```
<%@ Master Language="C#"
Inherits="System.Web.Mvc.ViewMasterPage" %>
<%@ Import Namespace="Helpers" %>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type"
content="text/html; charset=iso-8859-1" />
<link href="<%=ResolveUrl("~/Content/colorpicker.css") %>"
rel="Stylesheet" type="text/css" />
<link href="<%=ResolveUrl("~/Content/Site.css") %>"
rel="Stylesheet" type="text/css" />
<link href="<%=ResolveUrl("~/Content/colorpicker.css") %>"
rel="Stylesheet" type="text/css" />
<script type="text/javascript"
src="<%=ResolveUrl("~/Scripts/jquery-1.4.1.js") %>"></script>
<script type="text/javascript"
src="<%=ResolveUrl("~/Scripts/colorpicker.js") %>"></script>
<asp:ContentPlaceHolder ID="Head" runat="server" />
</head>

<body>
<div class="page">
<div id="header">
<div id="title">
<h1>Get Organized</h1>
</div>

<div id="logindisplay">
<% Html.RenderPartial("LogonUserControl"); %>
</div>

<div id="menucontainer">
<ul id="menu">
<li>Html.MenuItem("Home", "Index", "Home")%</li>
<li>Html.MenuItem("My Todos", "Index", "Todo")%</li>
<li>Html.MenuItem("Thoughts", "Index", "Thought")%</li>
<li>Html.MenuItem("Process Thoughts", "Process Thoughts", "Thought")%</li>
</ul>
</div>

<div id="main">
<asp:ContentPlaceHolder ID="MainContent" runat="server" />

<div id="footer">
GetOrganized &copy; Copyright 2010
</div>
</div>
</div>
</body>
</html>
```

首先，我们要确保将内容粘贴在第 16 行 ID 为 TitleContent 的 ContentPlaceHolder _上方_。将其放在上方，以便放在 head ContentPlaceHolder 中的任何 jQuery 都能正确执行。然后，在第 21 行将此占位符重命名为 head，以确保我们现有的视图继续正常工作。我们在第 29 行用 GetOrganized 替换每个页面的默认标题。MenuItemHelper（生成链接菜单）是我们从该模板中获得的另一个酷功能。我们可以在第 38 行将现有控制器的所有链接添加到菜单中。网站现在看起来很漂亮，如下一页的图 6.3 所示。

![](img/320cd084e0bdaf97366e27906718bb67_130_0.png)

图 6.3：应用 ASP.NET 设计大约需要五到十分钟，效果显著。

在继续之前，让我们通过修改 View/Home/Index.aspx 来美化我们网站的主页。我们希望在页面上添加一些更明显的链接，以便用户可以快速链接到他们的待办事项列表、想法创建或处理想法页面。为此，我们将介绍 ActionLink() HTML 辅助方法。要在主页上呈现链接，我们执行以下操作：

```
Download views/index.aspx
Line 1
<asp:Content ID="indexContent"
ContentPlaceHolderID="MainContent" runat="server">
<h2>Quick Links</h2>
<ul>
<li><%= Html.ActionLink("My Todos",
"Index", "Todo") %></li>
<li><%= Html.ActionLink("Input Your Thoughts",
"Create", "Thought") %></li>
<li><%= Html.ActionLink("Process Thoughts into Todos",
"Process", "Thought") %></li>
</ul>
</asp:Content>
```

请注意，我们如何使用 ContentPlaceHolderID="MainContent" 来封装整个视图。它将在定义 ContentPlaceHolder 的母版页内呈现。在第 5 行，我们使用方法 Html.ActionLink(string linkText, string actionName, string controllerName) 来呈现三个指向 GetOrganized 常用功能的链接。我们还删除了指向 http://asp.net/mvc 的链接，以使网站看起来更完整（下一页的图 6.4）。

![](img/320cd084e0bdaf97366e27906718bb67_131_0.png)

图 6.4：视图可以在 Html.ActionLink 的帮助下呈现链接。

现在我们来处理每个 Web 应用程序的一个关键功能：字段验证。我们需要确保最终用户正确地将待办事项输入到 GetOrganized 中。有效的数据至关重要，但在 Web 应用程序开发中常常被低估。幸运的是，MVC 在这方面为我们提供了帮助。

### 6.4 使用 ModelStateDictionary 添加验证

验证最终用户输入几乎发生在 Web 应用程序的每个页面上。有时我们希望确保密码不包含特殊字符。其他时候，我们希望确保电话号码符合特定格式（例如 xxx-xxxx）。由于这是一项非常常见的操作，MVC 通过 ModelStateDictionary 类提供了一种简单的方法来验证模型对象。任何不符合我们定义的规则的条目都会将特定错误添加到字典中。然后，该字典可供视图呈现。我们最初在第 3.3 节“创建待办事项”（第 56 页）的视图中见过验证，在那里我们看到了 Html.ValidationSummary 标记。该标记显示存储在 ModelStateDictionary 中的所有验证错误的摘要。让我们通过在我们的 Todo 中应用验证逻辑来学习如何使用这个类。我们将确保 Title 最多可以为二十五个字符长。

验证逻辑存在于模型中。在此示例中，Todo 的 Title 需要简洁。我们创建 Validatable 接口，并将其应用于任何需要验证的模型。

```
// a marker for Models that can be validated
public interface IValidatable
{
    void Validate(ModelStateDictionary state);
}
```

该接口只有一个方法，Validate(ModelStateDictionary state)，当我们将其应用于 Todo 类时，其中包含特定的验证。我们将此类保存到 Web 项目的 Models/Validation 目录中，以便将其与实际模型类分开。让我们编写一个测试来检查 Todo 上的验证逻辑：

```
[TestFixture]
public class TodoTest
{
    [Test]
    public void Title_length_Should_Be_To_Maximum_Of_25_Characters()
    {
        Todo longTodo = new Todo { Title="123456789ABCDEF123456789ABCDEF" };
        Todo twentyFiveCharacterTodo =
            new Todo { Title="123456789ABCDEF1234567" };
        Todo shortTodo = new Todo { Title="1234" };

        Assert.IsFalse(IsValid(longTodo));
        Assert.IsTrue(IsValid(twentyFiveCharacterTodo));
        Assert.IsTrue(IsValid(shortTodo));
    }

    private bool IsValid(IValidatable toValidate)
    {
        ModelStateDictionary state = new ModelStateDictionary();
        toValidate.Validate(state);
        return state.IsValid;
    }
}
```

此测试涵盖三种场景：太大（longTodo）、刚好（twentyFiveCharacterTodo）和较小（shortTodo）。设置数据后，我们在第 13 行运行第一个断言，它会调用第 18 行上的私有方法 IsValid(IValidatable toValidate)。然后，我们在第 22 行调用 ModelStateDictionary 属性 IsValid()，以查看我们刚刚验证的模型中是否有任何错误。一旦我们将 IValidatable 添加到 Todo，这将为我们提供一个适当的失败测试。

现在让我们使其通过：

```
Download Views/Todo.cs

public class Todo : IValidatable
{
    public string Title { get; set; }

    public void Validate(ModelStateDictionary state)
    {
        if (Title.Length > 25)
            state.AddModelError("Title",
                "Name must not exceed 25 characters");
    }
}
... omitted rest of class ...
```

首先，我们在第 5 行实现 IValidatable 接口并执行我们的验证。我们只有一个验证，即检查 Title 的长度不超过二十五个字符。如果此验证失败，我们在第 9 行通过其 AddModelError(string propertyThatIsValidated, string errorMessage) 向 ModelStateDictionary 添加一个错误。当我们开始添加更多验证时，我们可以不依赖 IsValid，而是检查我们期望抛出的错误消息是否存在。此测试现在已通过，我们准备继续修改 TodoController 以检查模型是否有效。我们向 TodoControllerTest 测试夹具添加一个测试来以测试驱动的方式实现此功能：

```
Download Views/TodoControllerTest.cs

[Test]
public void Should_Display_Errors_When_Todo_Is_Not_Valid()
{
    var invalidTodo =
        new Todo { Title = "123456789ABCDEF123456789ABCDEF" };

    var modelState = todoController.Create(invalidTodo).
        AssertViewRendered().ViewData.ModelState;

    Assert.IsTrue(
        modelState.ContainsKey("Title length must be between 0 and 25"));
}
```

这里我们只是希望在验证失败时，Create() 操作再次呈现 Create.aspx 页面。我们断言带有键 Title 的错误在 ModelState 中。这种在 ModelState 中搜索键是否存在的风格在我们独立单元测试其他验证时很有帮助，例如，当我们检查 Color 只输入十六进制值时。





让我们来看看控制器代码：

```
// POST: /Todo/Create
[Authorize]
[HttpPost]
public ActionResult Create(Todo todo)
{
    todo.Validate(ModelState);

    if (ModelState.IsValid)
    {
        CreateTodo(todo);
        return RedirectToAction("Index");
    }
    else
    {
        return View();
    }
}
```

我们需要在第 6 行通过调用我们的 `IValidatable` 接口来验证模型。请注意，我们传入了 ModelState，它是每个控制器中都存在的 ModelStateDictionary。此对象也将传递到视图，以便显示验证错误消息。

我们通过调用 ModelState.IsValid，在第 8 行和第 13 行用 if/else 块替换了 try/catch 块。这是一大胜利，因为吞噬异常从来都不是个好主意（参见第 60 页的 *Joe 问道...*）。这样做会使确定是哪段代码抛出了异常变得困难。

我们的 Create.aspx 视图已经设置好，可使用 Html.ValidationSummary 和多个 Html.ValidationMessage 标签来显示验证错误。这些是在我们使用创建视图模板时生成的，因此无需任何更改。在下一页的图 6.5 中，我们看到验证错误消息，提示 Todo 的 Title 太长。

这涵盖了一种简单的验证类型，但在实际应用中会出现更复杂的示例。我们将在第 203 页的第 9.5 节 *Linking NHibernate and MVC Validations* 中介绍更复杂的验证。目前，我们可以继续了解 MVCContrib 自带的一种更高级的 HTML 帮助程序：Grid。

### 6.5 用高级 HTML 帮助程序替换 Web 控件

在过去八年中，对 ASP.NET Web 控件进行了巨大的投入。MVC 的入门门槛将在很大程度上被消除

![](img/320cd084e0bdaf97366e27906718bb67_135_0.png)

图 6.5: Html.ValidationSummary 在页面顶部显示所有错误。Html.ValidationMessage 在未通过验证的字段旁放置一个指示器。

将它们替换为更复杂的 HTML 帮助程序，或我们称之为高级 HTML 帮助程序的东西。高级帮助程序功能丰富且可跨不同应用程序重用，不像标准 HTML 帮助程序那样。自定义 HTML 视图帮助程序特定于一个应用程序，比如我们的 Color 下拉列表，但高级帮助程序对许多 MVC 应用程序都很有用。高级帮助程序最初是自定义 HTML 帮助程序，但随着其功能变得更加复杂，会演变成可重用组件。开源高级视图帮助程序的一个示例是 MVCContrib Grid，位于 MvcContrib.UI.Grid 命名空间中。此组件类似于传统的 ASP.NET GridView，但扩展了 HTML 帮助程序来呈现它。Grid 为我们提供了一种以表格格式列出数据的方法，这是大多数 Web 应用程序中的常见操作。为了演示此组件的工作原理，我们将使用 Grid 重新实现我们的 /View/Todo/Index.aspx 视图。

作者 Jeremy Skinner 的博客上有一个简短的 Grid 教程。5 我们使用的示例与 Jeremy 在其博客中解释的示例类似。Grid 使用一种称为方法链的概念，这在领域特定语言（DSL）中很常见。你以前可能见过这个

5. http://www.jeremyskinner.co.uk/2009/02/08/rewriting-the-mvccontrib-grid/

在使用 jQuery 选择器时，每个选择器都会返回一个数组以便再次操作：
$("tr:gt(0)").(".hidden")

此 jQuery 返回一个列表元素数组，然后选择该数组中具有 CSS 类 hidden 的元素。链式调用允许我们将其他属性或功能添加到现有语句上，从而消除了对多个语句的需求。起初使用可能会感到别扭，但你会很快通过减少冗长代码来认识到其优势。

在调用 Html.Grid 之前，我们需要在项目中引用 MvcContrib 程序集。只需将 MvcContrib.dll 文件添加到 GetOrganized 中的 Jump 项目。既然我们已经有了引用，就可以直接进入 /View/Todo/Index.aspx。我们删除现有表格，并通过单次调用 Html.Grid 遍历 foreach 循环：

```
Download Views/Todo/Index.aspx
Line 1
<%@ Import Namespace="GetOrganized.Models"%>
<%@ Import Namespace="MvcContrib.UI.Grid"%>

<asp:Content ID="Content1" ContentPlaceHolderID="Head" runat="server">
    <title>My Todos</title>
</asp:Content>

<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
    <h2><%= ViewData["UserName"] %>'s Todos</h2>

    <%= Html.Grid(Model).Columns(column => {
        column.For(todo => Html.ActionLink("Delete", "Delete", new { todo.Title })).Named("Delete").DoNotEncode();
        column.For(todo => Html.ActionLink("Edit", "Edit", new { todo.Title })).Named("Edit").DoNotEncode();
        column.For(todo => todo.Title).Attributes(style => "text-align: center;");
    }).Empty("You have completed everything. Congrats!") %>

    <p><%= Html.ActionLink("Create New", "Create") %></p>
</asp:Content>
```

由于视图没有单元测试，我们无法对其进行测试驱动开发。不过，我们仍然有信心，因为 MVCContrib 的 Grid 已经由其作者进行了良好的单元测试。请注意此视图的行数减少了。我们从几页代码变成了一段简短的代码，实现了相同的功能。我们还在定义 Grid 列时大量使用了 lambda 表达式。我们将在第 177 页的第 8.3 节 Mapping with Fluent NHibernate 中看到更多此类内容。

在调用 Grid 之前，我们在第 2 行添加一个导入语句。这使我们能够在第 13 行调用 Grid 并将模型传递给它。模型必须是 IEnumerable<> 类型，Grid 才能工作。然后我们使用 Columns() 方法定义列。此方法接受一个 lambda 表达式来构建我们想要的所有列。在这里，我们想要定义三个列：删除链接、编辑链接和 Todo 的 Title。

对于每个列，我们在第 14 行使用 column().For() 方法来定义要呈现的内容。在第 16 行，我们像以前一样呈现一个 HTML 链接，只不过我们使用在 column.For() 方法中定义的变量 todo。我们确保为操作链接生成的 HTML 不会被编码，这是 Grid 的默认行为。第 17 行使用名为 DoNotEncode() 的方法覆盖编码。其他两列遵循类似的模式。

我们还可以在第 24 行向列添加 HTML 属性，在那里我们设置样式以将列文本居中对齐。Grid 的另一个有用功能是在列表中没有数据时显示一条消息。在第 25 行，我们调用 Empty() 方法并传入希望在列表为空时显示的消息。Grid 呈现两种场景：一组待办事项（下一页的图 6.6）和没有任何待办事项（下一页的图 6.7）。

像 Grid 这样的高级 HTML 帮助程序简化了显示重复数据的任务。在不久的将来，更多开源和商业高级 HTML 帮助程序将变得可用。

#### 接下来

我们通过母版页了解了更多关于如何让网站看起来更好的知识。我们还学习了如何将视图本身的逻辑移动到自定义 HTML 帮助程序或高级 HTML 帮助程序中。我们涉及了向模型添加验证并在视图上显示错误。在下一章中，我们将继续学习视图，了解如何使用 Ajax 和部分视图。部分视图在减少重复代码的同时，继续改善我们网站的设计和可用性。

![](img/320cd084e0bdaf97366e27906718bb67_138_0.png)

图 6.6: MVCContrib Grid 在视图中以最少的标记显示表格数据。

![](img/320cd084e0bdaf97366e27906718bb67_138_1.png)

图 6.7: 使用 Empty() 方法处理列表中没有内容的情况。

## 第 7 章

## 使用 Ajax 和部分视图组合视图

Ajax 和嵌入式应用程序（如 Flash）正在改变用户的浏览体验。在 Microsoft 技术栈中，你将使用 Silverlight、Ajax 和大量 JavaScript 等技术来开发富互联网应用程序（RIA），其代码在用户的浏览器上执行。例如，Firefox 3.5 的最新版本支持工作线程的概念。这让你可以在后台运行 JavaScript，类似于桌面应用程序的运行方式。

首先，我们将重点放在通过 Ajax 改善可用性上。MVC 有几个控制器 ActionResults 帮助处理 Ajax 调用。MVC 还捆绑了 jQuery，它具有易于使用的 Ajax 支持。然后我们将介绍部分视图，它允许我们生成 HTML 片段。部分视图减少重复的视图代码，我们将在第 161 页的第 7.3 节 Using Partials to Reduce Duplication 中了解这一点。GetOrganized 目前缺少某些功能。为了让应用程序感觉更加响应迅速，我们将在那里添加一些新功能。我们还将介绍如何执行许多应用程序（包括 GetOrganized）所需的常见 Ajax 操作。我们将学习如何使用 HTTP POST 方法删除模型，而无需单击提交按钮。另外，最常用的 Ajax 功能之一是执行自动完成功能搜索，就像 Google Suggest 所做的那样。我们将学习如何使用 jQuery 插件与 MVC 一起实现这一点。1





### 7.1 使用 Ajax

在使用 HTTP POST 删除 Todo 之前，我们将先了解 Ajax 开发的几个原则。这包括让 Visual Studio 显示 jQuery API 以帮助我们编写语法。

简而言之，Ajax 是一种使用 JavaScript 调用的浏览器技术。它通常用于在无需导航到新页面或刷新现有页面的情况下更新网页。Ajax 通过减少用户刷新页面并导航到多个页面以完成任务的次数，丰富了用户对网站的体验。然而，有些浏览器不支持 JavaScript，或出于安全原因禁用了它。一些移动设备尚未内置对 jQuery 等 JavaScript 库的支持。这就是为什么我们需要小心确保有 Ajax 的替代方案来完成工作。对功能较“弱”的客户端的支持通常被称为优雅降级。简单来说，网页在可能不支持 JavaScript 或 Ajax 的浏览器上仍然可以工作。稍后在第 7.2 节“使用自动完成功能一键查找”，第 157 页中，我们将深入探讨这一点。

大多数最终用户都会使用 Ajax，因此处理优雅降级会带来重复编程工作的问题。为了避免维护两套独立的实现，我们需要保持代码通用。幸运的是，MVC 在每个控制器中都提供了 IsAjaxRequest() 方法，可帮助你创建单一实现。这样可以避免创建 CreateWithAJAX() 之类的控制器操作，它与 Create() 几乎做同样的事情。

使用 Ajax 涉及的 JavaScript 和 jQuery 比我们迄今所做的更多。帮助我们掌握语法的一种方法是为 jQuery 启用 IntelliSense。这可以通过下载 Visual Studio 2008 的修补程序来完成。启用 IntelliSense 有助于我们在 C# 和 JavaScript 之间切换，减轻大脑负担。如果你对 jQuery 完全陌生，可以访问 http://jquery.com 查看教程和简单的演示。如果你使用的是 Visual Studio 2010，则无需应用修补程序。

- 2. http://code.msdn.microsoft.com/KB958502/Release/ProjectReleases.aspx?ReleaseId=1736

牢记优雅降级并启用 IntelliSense 后，我们可以开始在 GetOrganized 中实现第一个 Ajax 功能。我们将使用 HTTP POST 删除一个 Todo。

#### 使用 HTTP POST 删除

我们将执行的第一个 Ajax 操作将回顾在第 3.4 节 _删除：创建不带视图的操作_（第 62 页）中删除 Todos 的方式。我们现在将限制该控制器操作仅允许 HTTP POST。首先，我们将只修改此处显示的操作方法：

下载 ajax/TodoController.cs

```csharp
1 // GET: /Todo/Delete/Title/{name of todo}
2 [AcceptVerbs(HttpVerb.Delete)]
3 public ActionResult Delete(string title)
4 {
5     Todo.ThingsToBeDone.
6         Remove(
7         Todo.ThingsToBeDone.Find(todo => todo.Title == title));
8
9     if (Request.IsAjaxRequest())
10         return new EmptyResult();

    return RedirectToAction("Index");
}
```

在第 2 行，我们将 Delete() 操作限制为 HTTP POST。这很简单，但现在我们的视图 /View/todo/Index.aspx 会出现问题，因为它当前尝试通过 HTTP GET 进行删除。我们还需要在第 9 行检测调用是否使用 Ajax。这样可以防止我们向实际上不需要任何响应的请求发送重定向。在这种情况下，我们要返回 EmptyResult，因为 Ajax 请求不需要任何数据来完成其操作。

在实现 jQuery 之前，我们需要创建另一个 HTML 辅助程序。这是因为在 View/todo/Index.aspx 视图中，我们使用 Grid 视图组件。Grid 仅接受每个表格列的函数，而不接受手写的 HTML。我们的新 HTML 辅助程序将创建链接，即带有特定 id 和 class 属性的锚标签。锻炼 NUnit 技能的一个练习是为 LinkHelper 编写自己的测试，看看是否可以驱动自己的实现。我们将把此辅助程序与其他辅助程序一起放在 ViewHelpers 中：

下载 ajax/LinkHelpers.cs

```csharp
using System.Web.Mvc;
using System.Web.Routing;

namespace GetOrganized.ViewHelpers
{
    public static class LinkHelper
    {
        public static string Link(this HtmlHelper helper,
            string linkText, string url, object htmlAttributes)
        {
            var builder = new TagBuilder("a");

            builder.MergeAttributes(
                new RouteValueDictionary(htmlAttributes));
            builder.Attributes.Add("href", url);
            builder.SetInnerText(linkText);

            return builder.ToString();
        }
    }
}
```

此 HTML 辅助程序与我们在第 6.2 节“为下拉列表着色”（第 135 页）中创建的类似。辅助程序在第 9 行的最后一个参数允许我们从视图传递匿名对象。回到第 6.1 节“为 HTML 辅助程序添加 CSS 装饰”（第 133 页），我们向 HTML 辅助程序添加了 class 或 id 属性。这使我们可以调用辅助程序并添加自己的样式：

Html.ActionLink("name", "action", new {@class = "someCssClass"})

这使我们免于为辅助程序编写许多重载签名。这样，我们可以将所需的任何其他属性传递到标记中。要将此属性对象转换为 TagBuilder 可以处理的内容，我们在第 14 行将其转换为 RouteDictionary。转换为 IDictionary<string, object> 后，它会被合并到标记中并呈现到视图。既然我们已编码 HTML 辅助程序，就可以进行主要事件了——向视图添加 jQuery 以允许删除 Todo：

```html
<head>
    <meta http-equiv="Content-Type"
        content="text/html; charset=iso-8859-1" />
    <link href=".../Content/colorpicker.css"
        rel="stylesheet" type="text/css" />
    <link href=".../Content/site.css"
        rel="stylesheet" type="text/css" />
    <link href=".../Content/colorpicker.css"
        rel="stylesheet" type="text/css" />
    <script type="text/javascript"
        src=".../Scripts/jquery-1.4.1.js"></script>
    <script type="text/javascript"
        src=".../Scripts/colorpicker.js"></script>
15 <script type="text/javascript"
   src=".../Scripts/jquery.autocomplete.js"></script>
   <link href=".../Content/jquery.autocomplete.css"
   rel="stylesheet" type="text/css" />

20 <script type="text/javascript"
   src=".../Scripts/jquery-ui-1.8rc3.min.js"></script>
   <script type="text/javascript"
   src=".../Scripts/jquery.livequery.js"></script>

25 <asp:ContentPlaceHolder ID="Head" runat="server" />
   </head>
```

我们将使用几个其他 jQuery 插件来使本章代码工作。我们已将它们添加到 Site.Master，以便所有视图都可用。在第 16 行，我们添加了三个 jQuery 插件：Autocomplete、jQuery-UI 和 Live Query。某些插件（如 Autocomplete）附带 CSS 文件，以在使用时添加适当的外观。在引用必要的 JavaScript 和 CSS 文件后，我们可以在 View/Todo/Index.aspx 文件中添加执行 HTTP POST 删除所需的 jQuery：

- 3. http://www.pengoworks.com/workshop/jquery/outcomplete.htm
- 4. http://jquery.com/download
- 5. http://plugins.jquery.com/project/livequery

![](img/320cd084e0bdaf97366e27906718bb67_143_0.png)

```html
1 <%@ Page Title="" Language="C#"
   MasterPageFile="~/Views/Shared/Site.Master"
   Inherits="System.Web.Mvc.ViewPage<IEnumerable<Todo>>" %>
   <% Import Namespace="System.Drawing"%>

5 <% Import Namespace="GetOrganized.Models"%>
   <% Import Namespace="GetOrganized.ViewHelpers"%>
   <% Import Namespace="MvcContrib.UI.Grid"%>

   <asp:Content ID="Content1"
   ContentPlaceHolderID="head" runat="server">
   <title>Index</title>

   <script type="text/javascript" language="javascript">
   $(document).ready(function() {
   $(".deleteTodoLink").click(function() {

15   var element = $(this);
   var todoId = element.attr("id");

   $.post(
   "Todo/Delete",
   { title: todoId },

20
function() {
    element.closest("tr").
        fadeOut("slow", function()
        { $(this).remove(); });
    });
});
</script>
</asp:Content>
<asp:Content ID="Content2"
    ContentPlaceHolderID="MainContent" runat="server">
<h2><%= ViewData["UserName"] %>’s Todos</h2>
<%= Html.Grid(Model).Columns(column => {
    column.For(
        x => Html.Link("Delete", "#", new { id = x.Title,
            @class = "deleteTodoLink" }).DoNotEncode();
    )
    column.For(
        x => Html.ActionLink("Edit", "Edit", new { x.Title }).
            Named("Edit").DoNotEncode();
    )
    column.For(x => x.Title);
})
    .Attributes(style => "text-align: center;")
    .Empty("You have completed everything. Congrats!")
%>
<p>
    <%= Html.ActionLink("Create New", "Create") %>
</p>
</asp:Content>
```

首先要注意的是，我们所有的 jQuery 代码都位于文件顶部的 ContentPlaceHolder head 中。这样可以更清晰地分离代码，如果 jQuery 代码变得过大，也更容易将其拆分到单独的文件中。

我们需要在第 6 行添加对 GetOrganized.ViewHelpers 的引用。这样我们就可以在第 39 行的 Grid 中使用新的 LinkHelper。请注意，我们在此处使用匿名对象初始化来传递 class 和 id 属性。这些属性使使用 jQuery 选择器来确定单击了哪个删除链接变得更加容易。让我们来看看 jQuery 代码本身。

在第 22 行，我们通过使用关键字 this 的 jQuery 选择器选择被单击的元素。jQuery 选择器返回 HTML 元素数组，因此在此情况下我们选择的是锚标签。这使我们能够



获取 id 属性，它是我们要删除的 Todo 的标题。我们现在准备好执行 Ajax 调用了。第 18 行上的 $.post() 是我们指示 jQuery 向控制器发出 HTTP POST 调用的方式。此方法采用三个参数。前两个是它将用于发出请求的 URL 和查询字符串参数。最后一个参数采用一个函数，用于指示 HTTP POST 成功完成后要执行的操作。这里它通过让 Todo 行从表格中慢慢淡出将其删除。要选择要删除的元素，我们在第 22 行调用 element.closest("tr")。我们获取链接最近的表格行——tr 标签——以及列的父级。这会选择我们要删除的整行。在第 24 行，我们使用 remove() 方法和 jQuery fade() 效果从 HTML 文档中删除该行。

使用 [F5] 运行程序现在将显示 Todos 带有良好的淡出效果被删除。这有助于直观地向用户指示哪些项目已被删除。既然我们工具箱里有了更多 Ajax 技巧，是时候添加最流行的 Ajax 函数之一：自动补全了。

### 7.2 借助自动补全，一搜即得

如今，当客户想要在网站中构建搜索功能时，他们可能需要自动补全。搜索过去需要在屏幕之间来回切换或多次点击才能获得所需结果。使用自动补全，搜索结果就摆在你面前，供你阅读，并在你输入时提供即时反馈。

对于 GetOrganized，通过搜索我们输入的所有 Things 来帮助唤起记忆，那肯定很好。也许你曾写下一个包含大量细节的想法，但记不起想要查找的确切标题。搜索不仅是一个有用的功能，也是我们学习如何使用 jQuery 和 MVC 实现自动补全的一种方式。

使用 jQuery 的好处之一是可以下载和使用大量高质量的插件。在第 7.1 节“使用 HTTP POST 删除”中（第 153 页），我们将 jQuery Autocomplete 插件添加到了站点母版页中，以便可供使用。jQuery 有众多自动补全插件，其中一些比我们使用的更高级。例如，你可能希望处理返回 JSON 而非纯文本数据的回调。在这种情况下，JQ Autocomplete 可能更适合你的需求。6

6. http://www.devbridge.com/projects/autocomplete/jquery/

在使用 jQuery 实现自动补全之前，我们必须在 ThoughtController 中实现搜索。这意味着从编写测试开始。

```
Download jqxix/ThoughtControllerTest.cs

Line 1
[Test]
public void Should_Find_Thoughts_By_Text_Match_Case_Insensitive()
{
    var learnCSharp = Thought.CurrentThoughts[0];
    var contentResult = (ContentResult)
    new ThoughtController().Search("learn");
}

Assert.AreEqual(learnCSharp.Name, contentResult.Content);
}
```

此测试设定了预期：根据用户输入 learn，我们将找到名为 Learn C# 3.5 的 Thought。这意味着我们的搜索算法应不区分大小写。另一个需要注意的是，因为我们将使用 Ajax（具体来说是 jQuery 自动补全插件）来使用此操作，所以需要向响应返回纯文本内容。我们在第 6 行测试 ContentResult 的存在。让我们使此测试通过：

```
Download jqxix/ThoughtController.cs

Line 1
public ActionResult Search(string q)
{
    var searchResults = Thought.CurrentThoughts.FindAll(
    thought => thought.Name.ToLower().Contains(q.ToLower()));
}

var autocompleteResults =
String.Join("\n",
searchResults.ConvertAll(g => g.Name).ToArray());
}

return Content(autocompleteResults);
}
```

在第 1 行，我们将搜索参数命名为 q。这是因为 jQuery 插件期望参数以这种方式命名。通常，用单个字符命名参数不是个好主意，因为这会让开发者（包括你自己）更难理解变量或方法的意图。我们还在第 4 行使搜索不区分大小写。实现此目的的一个简单方法是使用 ToLower() 方法将所有内容转换为小写。我们的搜索算法非常原始；如需更高级的文本搜索，请参见第 163 页的侧边栏。下一步是在第 8 行将结果格式化为行分隔的形式。Autocomplete 插件要求每个结果占一行，因此我们使用 String.Join() 方法将所有 Thought 的名称连接起来。我们将所有这些结果通过 Content(object result) 方法发送回响应。测试通过，但我们需要一种方法将用户发送到他们选择的实际 Thought。目前我们只能通过 Id 查看 Thought。下一个测试将允许我们重定向按名称请求 Thought 的请求，并将其发送到 /View/Thought/Details/Id 页面。

```
Download qjax/ThoughtControllerFeels.cs

[Test]
public void Should_Find_Thought_By_Name_And_Redirect_To_Details_View()
{
    var routeValueDictionary = new ThoughtController().
        FindDetails("Learn C# 3.5").
        AssertActionRedirect().RouteValues;

    Assert.AreEqual("Details", routeValueDictionary["action"]);
    Assert.AreEqual(1, routeValueDictionary["id"]);
}
```

这测试了 ThoughtController 操作 FindDetails()。在第 4 行，我们使用 RouteValueDictionary，这是一种专用的 Dictionary<string, object>。我们正在测试重定向到详细信息视图是否带有与 Thought 关联的相应 Id。FindDetails() 的实现如下：

```
Download qjax/ThoughtController.cs

// GET: /Thought/FindDetails?nameOfThought={name}

public ActionResult FindDetails(string nameOfThought)
{
    var thought = Thought.CurrentThoughts.
        Find(x => x.Name == nameOfThought);

    return RedirectToAction("Details",
        new { id = thought.Id });
}
```

通过简单的 Lambda 表达式，我们可以找到 Thought 关联的 Id。在第 10 行，我们重定向到详细信息视图。请注意，我们在此处使用匿名对象表示法将 id 传递给方法。这种表示法在整个 MVC 中都用于简化传递 RouteValueDictionary 数据，就像我们为 LinkHelper 所做的那样。测试现在已通过，是时候实现我们的 jQuery 自动补全了。

```
Download gdx/Home_Index.aspx
Line 1
<asp:Content ID="indexHead" ContentPlaceHolderID="head"
    runat="server">
    <title>Home Page</title>
    <script type="text/javascript" language="javascript">
    $(document).ready(function() {
        $("#searchThoughtsTextBox").autocomplete("Thought/Search", { minChars: 1 });
        $("#searchButton").click(function() {
            window.location = "Thought/FindDetails?nameOfThought=" +
                escape($("#searchThoughtsTextBox")[0].value);
        });
    });
    </script>
</asp:Content>
<asp:Content ID="indexContent" ContentPlaceHolderID="MainContent"
    runat="server">
    <!-- omitted quick link code -->
    <h2>Search Thoughts</h2>
    <input id="searchThoughtsTextBox" name="title" type="text" />
    <input id="searchButton" type="submit" value="Find" />
</asp:Content>
```

我们需要做的第一件事是在第 21 行实际添加文本框和提交按钮以支持搜索。我们之前讨论过使用优雅降级。在这里，我们部分满足了非 JavaScript 浏览器的需求，因为我们可以传递 Thought 的名称。要完全支持搜索功能的优雅降级，我们需要做的工作比这更多，但这是生产 Web 应用程序中需要牢记的重要原则。

在页面上放置文本框将允许我们在第 7 行挂钩 jQuery 自动补全插件。该插件有许多其他选项，但我们只关心基本用法。我们将提供 URL 供其执行 HTTP GET，并设置 (minChars: 1)，以便在用户输入第一个字符后开始“自动补全”。这是自动补全部分，但我们还希望能够挂钩提交按钮，将浏览器重定向到 Thought 详细信息页面。这个不需要 jQuery 或第 9 行上的老式 JavaScript window.location 属性。我们不使用 JavaScript getElementsById()，而是在第 10 行使用 jQuery 选择器。由于所有 jQuery 选择器都返回对象数组，我们使用数组的第一个元素 $("#searchThoughtsTextBox")[0] 来获取元素。另一个 JavaScript 方法 escape() 将字符串编码为 URL。这就是一搜即得的自动补全（参见下一页的图 7.1）！





![](img/320cd084e0bdaf97366e27906718bb67_149_0.png)

图 7.1: 自动补全使搜索更具交互性。

#### 其他有用的 jQuery 插件

自动补全、jQuery-UI 和 颜色选择器（第 4.3 节，使用 jQuery 添加一点色彩，第 80 页）只是数百种有用 jQuery 插件中的三个。你可以使用插件来完成从创建 Ajax 请求到创建视觉效果惊人的特效等各种工作（参见下一页的图 7.2）。

插件很不错，但 MVC 还有更多功能也能帮我们节省时间和减少重复。欢迎来到 MVC 部分视图的世界。

### 7.3 使用部分视图减少重复

由于优雅降级的概念，我们最终会在两个不同的页面上拥有完全相同的视图代码。部分视图有助于使用 Ajax 解决这个问题。

部分视图就像是视图片段。对于来自传统 ASP.NET 背景的开发人员来说，部分视图可比拟于用户控件。它们允许我们编写一段视图一次，并在多个视图中重复使用。我们已经在使用一个部分视图，即 View/Shared 目录下的 LogOnUserControl.ascx。该部分视图渲染用户的名字或注册和登录链接，并且由于它在每个页面上都被使用，因此在 Site.Master 中引用。所有这些都减少了重复，并使维护我们的代码变得容易得多。

| 功能 | 插件名称 | URL |
| --- | --- | --- |
| 多文件上传 | Uploadify | http://www.uploadify.com/ |
| 无需单击提交即可编辑字段 | In-Line Text Edit | http://www.codenothing.com/archives/jquery/inline-text-edit/ |
| 拖放 | $.event.special.drag | http://blog.threedubmedia.com/2008/08/eventspecialdrag.html |
| 客户端验证 | jQuery Validation | http://bassistance.de/jquery-plugins/jquery-plugin-validation/ |

图 7.2: 按功能分类的 jQuery 插件

让我们来看看部分视图的实际应用。GetOrganized 的下一个功能是实际创建待办事项，而无需离开主 /View/Todo/Index.aspx 页面。如果我们不想重复自己（记住 DRY 原则！），最好从 /View/Todo/Create.aspx 的一部分创建一个新的部分视图。

#### 重构以使用部分视图

要执行此重构，我们将把 Create.aspx 视图中的大部分视图代码移动到一个新的部分视图中。然后我们将在 Create.aspx 视图中渲染这个部分视图，一切看起来和工作方式都将与之前一样。

我们使用添加视图向导创建一个部分视图（图 7.3，第 164 页）。在向导中，你将选择第一个复选框，指示你想要

#### 更强大的文本搜索

文本搜索可以说是企业对消费者（B2C）网站最重要的功能之一。想象一下亚马逊在让最终用户更容易找到书籍方面投入了多少。虽然在文本搜索方面我们可能永远不会拥有亚马逊或谷歌的资源，但我们可以使用几种工具来让我们更接近目标。

第一种，也是更传统使用的，是大多数关系型数据库（包括 Microsoft SQL Server）都有的全文索引。虽然结果相当不错，但这会对数据库造成很大的需求来管理这些索引。一个流行的替代方案是使用开源项目 Lucene。* Lucene 作为独立服务器管理文本搜索，因此从基础架构角度来看，这允许你随着基于文本的搜索增加而扩展更多 Lucene 服务器。Oren Eini 撰写了一篇关于如何将 NHibernate 与 Lucene 集成的文章，使我们同时拥有数据库和出色的文本搜索引擎的能力。†

- * http://lucene.apache.org/java/docs/index.html
- † http://ayende.com/Blog/archive/2007/03/18/Googling-your-entities-NHibernate+-Lucene-NET-Integration.aspx

来创建一个部分视图。值得注意的是，你也可以创建强类型的部分视图，但在此示例中，我们只是将它们从 Create.aspx 复制粘贴到我们新创建的 CreateElements.aspx 中。

```
Download ajax/CreateElements.aspx

Line 1 <%@ Control Language="C#" Inherits="System.Web.Mvc.ViewUserControl" %>
    <% using (Html.BeginForm()) { %>
    <fieldset>
        <legend>Fields</legend>
5    <div class="editor-label">
        <% = Html.LabelFor(model => model.Title) %>
    </div>
    <div class="editor-field">
        <% = Html.TextBoxFor(model => model.Title) %>
10    <% = Html.ValidationMessageFor(model => model.Title) %>
    </div>
    <input type="submit" value="Create" />
    </fieldset>
15 <% } %>
```

![](img/320cd084e0bdaf97366e27906718bb67_152_0.png)

图 7.3: 创建部分视图可帮助你减少重复标记。

在这里，我们将整个 HTML 标签移动到部分视图中，包括所有文本框、验证和提交按钮。部分视图的第 1 行指示它继承自 System.Web.Mvc.ViewUserControl。这是所有部分视图的基类。除了将 HTML 表单标签扩展为 id 为 CreateTodo 之外，我们没有更改任何其他代码。这允许我们使用 jQuery 拦截提交按钮单击事件，而是执行 Ajax 调用。但是，现在我们想要将 Create.aspx 恢复到以前的状态。

```
Download ajax/Create.aspx
Line 1
<asp:Content ID="Content2"
 ContentPlaceHolderID="MainContent" runat="server">

 <h2>Create Todo</h2>
 <%= Html.ValidationSummary() %>
 <% Html.RenderPartial("CreateElements"); %>

 <div>
 <%=Html.ActionLink("Back to List", "Index") %>
 </div>
</asp:Content>
```

渲染部分视图是通过 HTML 辅助方法 RenderPartial(指定 partialName) 在第 7 行完成的。请注意，我们没有指定部分视图的目录，例如 /View/Todo/CreateElements.ascx。相反，我们依赖 MVC 框架的视图引擎来代表我们执行此搜索。默认的 WebFormViewEngine 查找两个虚拟目录。第一个是调用视图的位置，在此例中为 /View/Todo，另一个是 /View/Shared。视图引擎是 MVC 框架中的另一个关键扩展点（下一页的 Joe Asks...）。

部分视图还可以将模型或其他视图数据作为参数，但在此示例中我们不需要这样做。如果你要渲染模型的详细信息部分（例如客户的地址），这很有用。这就是让我们的部分视图工作所需的全部内容。你可以按 F5 验证原始的 Create.aspx 仍然可以正常工作。接下来，让我们添加一些 Ajax。

#### 使用 Ajax 创建新模型

由于我们已经提取了 CreateElements.ascx 部分视图，现在可以通过直接从 /View/Todo/Index.aspx 添加新待办事项来改善用户体验。你可以通过将部分视图添加到 /View/Todo/Index.aspx 的隐藏 div 标签中来实现这一点。

#### Joe 问道...

#### 何时使用不同的视图引擎？

有时转向 NHaml 或 StringTemplate 之类的东西只是个人偏好；但是，使用它们有一些明显的优势。首先，它们在代码行数上可以更加简洁。NHaml 中的相同视图可能会占用更少的空间，因为它提供了诸如自动终止标签末尾之类的约定。另一个优势是在视图中强制执行更少的逻辑。对于 StringTemplate，你没有可用的 if 或 else 语法，因此这迫使你将所有条件逻辑放在视图辅助方法中。

使用这些替代视图引擎之一或扩展它们来创建自己的视图引擎的最大缺点是支持。大多数主流 ASP.NET 开发人员对 Web Forms 视图引擎的熟悉程度远高于更奇特的 NHaml 或 StringTemplate。如果你的团队经验更丰富，并且你有信心为最终将支持你的应用程序的人员提供支持文档，那么使用自定义视图引擎可能是一个非常好的主意。

- + http://code.google.com/p/nhaml/
- ‡ http://code.google.com/p/string-template-view-engine-mvc/

我们将使用更多 jQuery 来根据用户的需要显示和隐藏部分视图：

Download: jqAjax/index.aspx

```
<asp:Content ID="Content1"
    ContentPlaceHolderID="head" runat="server">
<script type="text/javascript" language="javascript">
$(document).ready(function() {
    // omitted jQuery code from previous step
    $("#Create_Link").click(function() {
        $("#Create_Div").slideToggle("slow");
    });
    $("#Create_Link")[0].href = "#";
});
</script>
<asp:Content ID="Content2"
    ContentPlaceHolderID="MainContent" runat="server">
```





```
<!-- omitted grid code -->
<p>
<%= Html.ActionLink("Create New", "Create",
    null, new { id="Create_Link" }) %>
</p>
<div id="Create_Div" style="display:none">
<%= Html.RenderPartial("CreateElements"); %>
</div>
</asp:Content>
```

我们在第 22 行添加了该部分视图，并通过将 **display** 属性设置为 none 来隐藏它。这样，当屏幕首次加载时，我们的表单不会占用所有页面空间。然后在第 19 行添加一个链接，用户可以点击它来显示或隐藏 **div**。我们在链接和 **div** 上都添加了 **id** 属性，以便可以使用 jQuery 操作它们。

第 8 行的第一个选择器将页面上的链接绑定到 click 事件。这会调用 slideToggle(var speed) 来以动画滑动效果隐藏或显示 **div**。此方法有用之处在于它同时处理显示和隐藏两种场景。另一个选择器在第 10 行，通过将链接设置为引用自身来实现优雅降级。这样，没有 JavaScript 的用户仍然可以使用旧的 Create.aspx 视图。如下一页的图 7.4 所示，我们可以看到完成的滑块如何在 View/Todo/index.aspx 视图中为我们节省空间。

在不离开屏幕的情况下添加效果不错，但你会发现每次添加新 Todo 时页面仍会刷新。在添加 jQuery post() 之前，你需要修改 TodoController 以返回一些 JSON。

```
// POST: /Todo/Create
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Create(Todo todo)
{
    todo.Validate(ModelState);

    if (ModelState.IsValid)
    {
        CreateTodo(todo);
        if (Request.IsAjaxRequest())
            return Json(todo);
        return RedirectToAction("Index");
    }
    else
        return View();
}
```

![](img/320cd084e0bdaf97366e27906718bb67_156_0.png)

图 7.4：jQuery 切换可以帮助释放页面空间。

在第 10 行，我们使用 IsAjaxRequest() 方法检查请求是否通过 Ajax 发送。我们之前在第 152 页的第 7.1 节“使用 Ajax”中讨论过此方法，但未解释其工作原理。当通过 Ajax 发送 Web 请求时，它会添加 HTTP 标头 X-Requested-With: XMLHttpRequest，以告知 Web 服务器这是一种不同类型的请求。IsAjaxRequest() 检查该标头是否存在，如果存在则返回 true。在我们的情况中，Ajax 请求需要将我们的 Todo 作为 JSON 返回。

我们需要做的最后一件事是在 Index.aspx 页面上添加一些 jQuery，这样我们就可以在不刷新屏幕的情况下拥有一个新创建的 Todo。

```
Download ajax/index.aspx
Line 1
<asp:Content ID="Content1"
ContentPlaceHolderID="head" runat="server">
<script type="text/javascript" language="javascript">
$(document).ready(function() {
$("#CreateTodo").submit(function() {
$.post(
$(this).attr("action"),
$("#CreateTodo").serialize(),
);
function(data, textStatus) {
    var html =
        "<tr><td>= id="" + data.Title + """" +
        "<class=\"deleteTodoLink\" href=\"#\"></a>" +
        "<Delete></a></td>" +
        "<td><a href=\"/Todo/Edit/Title=""
        + data.Title + "\"</a></td>" +
        "<td>" + data.Title + "</td></tr>";
    $("html").appendTo($("#main table")).
        effect("highlight", {}, 3000);
    // Return type
    "json"
    );
    return false;
});
```

我们想要创建一个新 Todo，并将其动态添加到 HTML 文档对象模型（DOM）中，这样页面就不必刷新了。

首先，我们需要在第 5 行拦截提交按钮的点击事件。我们使用常规的 jQuery post() 命令，并从 HTML 表单的 action 属性中获取 URL。有一个名为 serialize() 的特殊方法，它将表单输入标签转换为查询字符串。我们在第 8 行这样做，作为 POST 的第六个参数。

此 post() 的用法与删除 Todo 时略有不同。在这里，我们在第 11 行希望从服务器获得回调。该方法获取 JSON 化的 Todo 并将其插入到新行中。该行在第 20 行附加到 DOM，并带有一个 jQuery UI 效果来高亮显示新行。因为我们期望 JSON，所以我们还将其指定为 post() 在第 23 行上的最后一个参数。

现在我们可以在不刷新页面的情况下添加了。高亮显示新行清楚地向用户展示了他们创建了什么。但是，有一个问题。当你点击任何新创建的 Todo 上的删除时，什么都不会发生。这是因为我们编写的用于处理删除事件的 jQuery 只绑定了文档加载时已存在的事件。幸运的是，jQuery 有一个非常流行的插件，名为 Live Query，可以毫不费力地为我们解决这个问题。

```
<script type="text/javascript" language="javascript">
$(document).ready(function() {
  $("deleteTodoLink").livequery('click', function() {
    var element = $(this);
    var todoId = element.attr("id");
    
    $.post(
      "Todo/Delete",
      { title: todoTitle },
      function() {
        element.closest("tr").
          fadeOut("slow", function()
          { $(this).remove(); });
      }
    );
  });
});
</script>
</asp:Content>
```

在第 3 行，我们将 click(function()) 替换为 livequery('click', function()。Live Query 通过观察 jQuery DOM 操作方法（如 append() 和 closest()）来检测 DOM 的变化，并根据需要重新绑定事件。只要 DOM 通过有效的 jQuery 方法或插件进行修改，Live Query 就是你的救星。

有了这个更改，我们的 Ajax 创建和删除功能就完成且可用了。Web 2.0 万岁！

#### 接下来

在本章中，我们学习了如何使用 jQuery Ajax 方法 $.post()。我们还了解到 jQuery 插件如何为自动完成功能等常见功能节省宝贵的开发时间。我们了解到使用部分视图在添加 Ajax 时减少代码重复。请记住，部分视图类似于传统的 ASP.NET 用户控件，只是它们不包含任何状态或应用程序逻辑。

接下来，你将了解我们将用来替换这些丑陋静态列表的 ORM。无需拂去那些 SQL 技能上的灰尘，因为我们即将学习使用 NHibernate。

## 第三部分

### 与其他框架集成

> 一个常见的经验是：晚上困难的问题，在睡眠委员会夜间工作后，早上就能解决。
> 
> 约翰·斯坦贝克

## 第 8 章

## 持久化你的模型

到目前为止，我们大多是在单独使用 MVC。然而，没有哪个框架是孤岛，MVC 也不例外。要完成一个从头到尾的 MVC 应用程序，我们需要使其与其他框架协同工作。本书的这一部分将介绍如何使用几个框架来实现这一点，具体是 NHibernate 和 Castle Windsor。在这一部分中，我们还将设置 Web 服务以与其他应用程序集成。

虽然我们将通过这些特定的框架进行讲解，但集成的方法对于其他框架也是类似的。因此，即使你选择使用不同的持久化框架，这些章节也将提供集成的参考。

本章介绍 NHibernate。我们使用静态列表来存储模型已经够久了。是时候用 NHibernate 持久化框架来替换它们了，该框架通过处理从数据库持久化和检索对象的琐事，为我们节省了宝贵的时间。它抽象了结构化查询语言（SQL），让我们能够专注于对象。NHibernate 在我们的模型与数据库中的列和行之间进行转换。

我们将在 NHibernate 上涵盖大量内容，因此将信息分为接下来的两章。本章涉及设置 NHibernate 并为 Todo 模型启动 CRUD 操作。你将看到如何使用仓库模式通过创建 TodoRepository 类将 MVC 模型映射为可持久化对象。你还将看到如何在 FluentNHibernate 的帮助下配置 NHibernate。

在第 9 章“将仓库与控制器集成”中（第 188 页），我们将把 TodoRepository 重新集成到 MVC 框架中。到本章结束时



在这两个章节中，GetOrganized 将负责保存和检索数据库中的所有信息。在你自己的 MVC 项目中使用 NHibernate 时，你将拥有坚实的基础。

在深入设置 NHibernate 之前，了解将 ORM 与 MVC 配合使用的不同方法非常重要。本书采用的方法将覆盖大量场景，但了解适用于其他情况的替代设计模式和框架也是件好事。

### 8.1 MVC 的下一个顶层模型：NHibernate

MVC 允许你为项目选择最佳的方式来存储和检索模型数据。我们使用 NHibernate 是因为它是 .NET 中最成熟的 ORM，并且基于一个更成熟的 Java 项目：Hibernate。NHibernate 有大量免费的在线文档，其性能和可靠性无出其右。

NHibernate 不是你的唯一选择。LINQ to SQL 也常与 MVC 配合使用。它是一个快速上手的框架，作为 .NET Framework 3.5 的一部分捆绑提供。虽然初始使用 NHibernate 要求稍高，但学习一个更强大的 ORM 所带来的权衡利弊将很快超过这项初始投入。

NHibernate 非常灵活，但在本书中我们只会使用其功能的一小部分。如需更深入的覆盖，我建议阅读《NHibernate in Action》[KBKH09]，因为它讨论了缓存、批处理以及使用 Hibernate 查询语言 (HQL) 进行高级查询。1 由于 NHibernate 非常灵活，我们需要在 GetOrganized 中选择一种使用方式。

#### 何时使用 Active Record、Query Object 或 Repository 模式

应用程序实现持久化的方式有很多种。Active Record、Query Object 和 Repository 是企业软件开发中最常用的设计模式之一。

1. http://sourceforge.net/projects/nhibernate/files

所有这些模式在 Martin Fowler 的《企业应用架构模式》[Fow03] 中有更详细的描述。Repository 模式通过创建一层类来将数据转换回应用程序代码，从而隔离数据访问代码。Repository 的优势在于应用程序逻辑与 ORM/数据库访问代码之间有清晰的关注点分离。Active Record 最近由 Ruby on Rails 推广。它不使用 Repository 类来封装 ORM 代码，而是使用模型类本身来管理数据访问。NHibernate 也可以配置为使用 Active Record 模式。2 Query Object 是一种传播多个包含复杂查询的小型轻量级类的模式。这可以防止你的 Repository 或 Active Record 对象变得过大，更重要的是，可以鼓励查询复用。

2. http://www.castleproject.org/ActiveRecord

对于 GetOrganized，我们将使用 Repository 模式，因为它最容易理解和上手。它也是 .NET Web 应用程序中最常见的模式。Repository 模式通过创建一层类来将数据转换回应用程序代码，从而隔离数据访问代码。它为你提供了一个位置，用于放置处理在使用 ORM 时可能出现的任何数据访问优化或特性的代码。在 ASP.NET MVC 中，repository 类操作数据访问，controller 类协调用户请求。

关于哪一个是最佳使用方式，并没有简单直接的答案。虽然不如“独立一行的尖括号”那样在开发者社区中引发激烈争论，但它仍然是许多讨论的来源。请记住，任何设计模式实现不佳都会给自己带来坏名声。

### 8.2 使用 Repository 模式

该模式将我们的数据访问代码保存在一组独立的对象中。这样我们就可以独立于控制器代码来测试 ORM 代码。由于 GetOrganized 已经有许多模型对象，我们只会将 Todo 静态列表转换为 TodoRepository。其余对象代码将被转换，并随解决方案的其余部分供下载。在 GetOrganized 中试驾新的 repository 之前，我们需要配置 NHibernate 以与我们的数据库协同工作。为此，我们将使用 Fluent NHibernate，这是一个帮助简化 NHibernate 配置和类映射的项目。

#### 以 Fluent 方式配置 NHibernate

首先，我们将创建第二个数据库实例来运行 repository 测试。这样可以在运行 repository 测试时保护另一个实例不被覆盖。如果你不记得如何操作，请回顾第 5.2 节“为成员提供程序设置 SQL Server”，第 101 页。我们将把这个数据库实例命名为 test_GetOrganized。接下来要做的是创建一个名为 Test.Persistence 的新测试项目来保存持久化测试，就像我们创建 Test.Unit 一样。为持久化测试设置独立项目，可以让我们更轻松地监控 Test.Unit 中的测试是否错误地访问了数据库。你需要下载并添加对最新 Fluent NHibernate 二进制文件的引用。本书中，我们使用 Build #636。3 将这些文件放在 Library 文件夹中，即存放 NUnit 和 Rhino Mocks 的同一位置。不要忘记添加对 Web 项目的引用，因为 repository 和配置代码将位于此处。

3. http://fluentnhibernate.org/downloads/fluentnhibernate-binary-1.0.0.636.zip

在我们的 Web 项目中，我们需要添加一个名为 Persistence 的目录。这是用于存储与 NHibernate 连接和配置相关的类的地方。我们还将创建子目录 Repositories 来保存项目的 repository 类。我们将再添加一个名为 ClassMaps 的子目录，用于保存数据库到类的映射文件，第 8.3 节“使用 Fluent NHibernate 进行映射”，第 177 页。这将是我们对新目录的基本整理工作。让我们创建类 NHibernateConfiguration 来保存配置信息：

```csharp
using System;
using FluentNHibernate.Cfg;
using FluentNHibernate.Cfg.Db;
using NHibernate;
using NHibernate.Cfg;
using NHibernate.Dialect;
using NHibernate.Tool.hbm2ddl;

namespace GetOrganized.Persistence
{
    public class NHibernateConfiguration
    {
        public static ISessionFactory SessionFactory { get; private set; }

        public static void Init(IPersistenceConfigurer databaseConfig,
            Action<Configuration> schemaConfiguration)
        {
            SessionFactory = Fluently.Configure()
                .Database(databaseConfig)
                .Mappings(m => m.FluentMappings.
                    AddFromAssemblyOf<NHibernateConfiguration>())
                .ExposeConfiguration(schemaConfiguration)
                .BuildSessionFactory();
        }

        public static ISession CreateAndOpenSession()
        {
            return SessionFactory.OpenSession();
        }
    }
}
```

在第 13 行，我们声明了 NHibernate SessionFactory，它充当我们连接到数据库的连接管理器。它还支持数据缓存和其他 NHibernate 功能。该工厂提供一个 ISession，类使用它来调用数据库。创建 ISession 代价高昂，因为它正在获取数据库连接。你每个请求只想使用一个。我们将使用第 29 行的方法 CreateAndOpenSession() 来包装 SessionFactory，并提供一个打开并准备好的 ISession，我们的 repository 可以访问它。

配置 NHibernate 是通过第 16 行的 Init(IPersistenceConfigurer databaseConfig, Action<Configuration> schemaConfiguration) 完成的。第一个参数是数据库配置；例如，MsSqlConfiguration.MsSql2005 指定与 SQL Server 2005 的连接。第二个参数允许我们传入一些特别有用的 NHibernate 对象，SchemaUpdate 或 SchemaExport。SchemaUpdate 将当前数据库架构与你在 NHibernate 映射中定义的架构进行比较。SchemaExport 只是用你定义的 NHibernate 映射擦除现有架构。从测试角度来看，这很有用；但是，你绝不会对生产数据库这样做！第二个参数在第 23 行使用，在那里 NHibernate 配置被公开，允许执行架构更新或导出。

Init() 的核心是配置 SessionFactory。这是基于第 19 行的数据库信息以及模型类映射信息完成的。我们将在下一页的第 8.3 节“使用 Fluent NHibernate 进行映射”中介绍类映射，但在第 21 行，我们



告诉 NHibernate 我们的映射文件都与 NHibernateConfiguration 在同一个程序集中。Fluent NHibernate 会将所有类映射加载到配置中，而不是每次创建新映射时都手动向配置文件添加一行。这与我们在第 9.2 节“使用 IControllerFactory 的控制反转”中介绍如何使用 Windsor Container 注册控制器和仓库时所用的技术类似，第 192 页。

NHibernateConfiguration 将被测试代码和生产代码同时使用，但在初始化有用的 SessionFactory 之前，我们需要将一些类映射到数据库。

### 8.3 使用 Fluent NHibernate 进行映射

要让 ORM 发挥作用，它需要知道你的对象如何映射到数据库表。最简单的方法是使用自动映射。自动映射可以配置为查找特定的命名空间，这样只有实际的模型类才会被映射。例如，这可以防止控制器类被映射到数据库。自动映射通过将 .NET 数据类型与数据库中的等效数据类型进行匹配来工作。例如，.NET 的 Integer Int32 将转换为 SQL Server 中的 Int 数据类型。将自动映射添加到 Fluent NHibernate 配置中，只需将以下代码追加到 NHibernateConfiguration 中的 FluentNHibernate() 即可：

```
Download persistingModels/NHibernateConfig.cs
var model = AutoMap.AddFromAssemblyOf<NHibernateConfiguration>()
    .Where(t => t.Namespace == "GetOrganized.Models");

var configuration = Fluently.Configure()
    .Database(DatabaseConfig)
    .Mappings(m => m.AutoMappings.Add(model));

configuration.BuildSessionFactory();
```

但是，自动映射只能帮你走这么远，例如当你需要指定特定的关系和数据类型时。这就是为什么我们将使用类映射。传统上，这些映射以 XML 文件的形式存在，每个类一个文件。我们的 Todo 类会有一个名为 Todo-mapping.xml 的嵌入式 XML 文件。Fluent NHibernate 允许我们通过继承 ClassMap 类来使用 C# 类映射类。使用 C# 类进行映射可以更轻松地检查语法错误，也更容易浏览类映射文件。

我们将把所有映射都存储在 Persistence/ClassMaps 目录中。

让我们使用 Fluent NHibernate 映射 Todo：

```
using FluentNHibernate.Mapping;
using GetOrganized.Models;

namespace GetOrganized.Persistence.ClassMaps
{
    public class TodoMap : ClassMap<Todo>
    {
        public TodoMap()
        {
            Id(x => x.Title);
            Map(x => x.Completed);
            Map(x => x.Outcome);
            References(x => x.Topic).ForeignKey().Not.LazyLoad();
        }
    }
}
```

该类继承自 ClassMap 并使用 Todo 作为泛型类型。对象到数据库的映射发生在 TodoMap 的构造函数中。第 10 行，我们使用 Id() 将 Title 映射为主键。其他字段在第 11 行使用 Map() 方法进行映射。我们还可以通过添加 Map(x => x.Outcome).Length(250) 来指定该字符串在数据库中的长度，此时 Outcome 将成为数据库中的 nvarchar(250) 列。

当涉及引用另一种类型（例如我们有一个多对一关系的 Topic）时，我们在第 13 行使用 References() 方法。我们还添加 ForeignKey() 方法，以确保数据库架构生成实际的外键约束。

Not.LazyLoad() 让 NHibernate 知道它应该完全加载每个 Todo 关联的 Topic。NHibernate（如同大多数 ORM 一样）的默认行为是懒加载对象——也就是说，只获取第一层信息。像 topic 这样的对象的详细信息仅在需要时才获取。这可以防止底层数据库在不需要时拉取过多信息而导致性能问题。当我们需要将此对象序列化为 XML 时，这在第 10.2 节“将模型列为 XML”（第 216 页）中将会很有用。

现在轮到你了。为了完成这个项目，我们需要一个 topicMap；请继续创建一个。如果你卡住了，完整的解决方案在下载代码的 GetOrganizedFinal/ 文件夹中，解压后即可找到。

正如你所见，Fluent NHibernate 让映射变得简单。你将在第 8.7 节“其他 ORM 数据关系”（第 186 页）了解其他关系，例如多对一和多对多。目前，我们可以开始测试驱动我们的第一个仓库了。

### 8.4 创建和读取记录

我们希望 GetOrganized 的创建、读取、更新和删除功能现在能与数据库协同工作。这意味着要对 TodoRepository 进行测试驱动开发。第一个测试将是从数据库中读取一个 Todo。但是，如果一开始里面没有任何内容，我们要读什么呢？如果我们先测试创建功能，如何在不将数据读回的情况下验证创建是否成功？因为我们不能只测试其中一个而不测试另一个，所以我们必须将读取和创建一起测试。

由于我们将为每个模型创建一个仓库，将 NHibernate 的 ISession 配置和设置放在一个地方是个好主意。我们将创建一个基类测试夹具 RepositoryTestBase，所有仓库测试夹具都将继承自它：

```
public class RepositoryTestBase
{
    protected ISession session;

    [SetUp]
    public void setup()
    {
        NHibernateConfiguration.Init(
            MsSqlConfiguration.MsSql2005.ConnectionString(
                builder =>
                builder.Server("localhost").
                Database("test_GetOrganized").
                TrustedConnection()),
            RebuildDatabase());

        session = NHibernateConfiguration.CreateAndOpenSession();
    }

    [TearDown]
    public void teardown()
    {
        if (session != null) session.Dispose();
    }

    private Action<Configuration> RebuildDatabase()
    {
        return config => new SchemaExport(config).Create(false, true);
    }
}
```

第 8 行，我们指定了在第 8.2 节*流畅配置 NHibernate*（第 175 页）中创建的测试数据库。如果你有很多持久化测试并且发现运行太慢，可以考虑连接到内存数据库，例如 SQLite。要连接到 SQLite，只需在数据库部分使用以下代码：

```
SQLiteConfiguration.Standard.InMemory()
```

要使 SQLite 工作，你需要下载 .NET 驱动程序，⁴ 但请注意 SchemaExport 目前无法正常工作。第 16 行，我们确保每个测试都有一个新的 ISession 可用。在配置中，我们还在第 27 行指定要擦除数据库并使用最新架构（基于我们的类映射）。SchemaExport 上的 Create(bool createScript, bool dropExistingSchema) 方法为我们执行此操作。如果你想要 NHibernate 的数据定义语言 (DDL)，可以将第一个参数 bool createScript 指定为 **true**。

我们需要在第 22 行小心清理会话，通过调用 Dispose()（如果尚未调用的话）。我们这样做是为了明确释放到数据库的连接。每当使用数据库连接等外部资源时，都要注意良好的资源管理，并确保它们被回收。

现在我们来看看 TodoRepositoryTest，它继承自我们的 RepositoryTestBase。

![](img/320cd084e0bdaf97366e27906718bb67_168_0.png)

```
[TestFixture]
public class TodoRepositoryTest : RepositoryTestBase
{
    private TodoRepository repository;
}

[SetUp]
public void Setup()
{
    //remove this call to setup once ReSharper
    //unit test runner supports NUnit 2.5
    setup();
    repository = new TodoRepository(session);
}

[Test]
public void Should_Create_And_Read()
{
    Todo todo = CreateTodo();
    var actual = (IList) repository.GetAll();
    Assert.Contains(todo, actual);
    Assert.AreEqual(1, actual.Count);
}
private Todo CreateTodo()
{
    var todo = new Todo {Title = "Build Repositories",
        Outcome = "Database is working"};
    repository.SaveOrUpdate(todo);
    session.Flush();
    return todo;
}
```

第 12 行，我们在测试夹具的设置部分使用 NHibernate ISession 创建 TodoRepository。这样可以确保每个测试都有一个新的仓库可供测试。在创建和读取测试中，我们首先在第 28 行执行创建 Todo 操作。我们将其提取为一个名为 CreateTodo() 的私有方法，因为我们的每个测试（包括编辑和删除）都需要一些数据来验证这些操作是否有效。请注意方法名为 SaveOrUpdate()，因为 NHibernate 会根据我们已经设置的映射为我们确定这一点。

创建 Todo 后，我们需要通过会话上的 Flush() 方法强制连接到数据库。NHibernate 知道连接数据库代价高昂，因此会尽量减少这样做的次数。保证对数据库进行调用的一种方法是在代码中调用 Flush()。对于测试来说，这样做没问题，因为我们在模拟多个请求，但在大多数生产代码中，我们可以将此留给 NHibernate 决定何时调用数据库。

创建 Todo 后，我们现在可以在第 19 行执行读取操作。这是我们需要处理的第二个方法 GetAll()，以使此测试通过。我们将断言实际的 Todo 在集合中，并且集合中只有一个项目。为了使此测试通过，我们需要创建一个基仓库类以及实际的 TodoRepository，因为我们不想一遍又一遍地重复相同的 CRUD 操作。让我们通过在 Web 项目的 Persistence/Repositories 中创建 BaseRepository 来使部分测试通过。





#### 指定其他条件

你可以通过指定 Expression 类及其一个或多个方法来添加其他条件。例如，如果你想返回所有主题为 "Work" 的 Todo，可以使用 Expression.Eq( x => x.Topic.Title == "Work") 来实现。或者，NHibernate 有其自身的完整查询语言，称为 Hibernate 查询语言（HQL）。HQL 提供了更强大的查询语法。对于更复杂的查询和运行时间更长的查询，这是推荐的方法。CreateCriteria() 更适合某些动态查询。* NHibernate 的 LINQ 提供者是表达查询条件的另一种方式，它允许你使用 LINQ 语法来查询 NHibernate。

```
Download persistingmodels/BaseRepository.cs

Line 1
public abstract class BaseRepository<T>
{
    protected readonly ISession session;

    protected BaseRepository(ISession session)
    {
        this.session = session;
    }

    public virtual void SaveOrUpdate(T model)
    {
        session.SaveOrUpdate(model);
    }
}
```

首先，我们需要处理第 5 行上的构造函数。这简化了每个仓库的构造函数，因为所有仓库都使用 ISession。通过将其声明为受保护成员，我们允许继承基类的仓库访问它。接下来，我们将通过委托给 NHibernate 处理创建或更新的方法（第 10 行）来实现创建方法。使用带有 T 的泛型可以防止我们从一种类型强制转换为另一种类型。将此放在 BaseRepository 中可以使其子类更加简洁。所有公共方法都需要使用 virtual 关键字。这是因为最终我们将使用 Rhino Mocks 来模拟仓库，而它要求方法是 virtual 的。同样，当我们有一个类，例如 Todo，其方法和属性也必须是 virtual。Rhino Mocks 和 NHibernate 都使用一种称为动态代理（dynamic proxy）的技术，它允许在运行时生成与常规类行为不同的 C# 类。现在让我们进入 TodoRepository，它将继承自 BaseRepository。

```
Download persistingmodels/TodoRepository.cs
public class TodoRepository : BaseRepository<Todo>
{
    public TodoRepository(ISession session) : base(session) { }

    public virtual IList<Todo> GetAll()
    {
        return session.CreateCriteria(typeof (Todo)).List<Todo>();
    }
}
```

由于大部分内容都抽象到了基类中，我们只需要在 TodoRepository 中实现一个方法。在第 7 行，我们使用 NHibernate 方法 CreateCriteria(type typeOfModel) 来指定我们想要返回的 Todo 类型的约束。在此示例中，我们感兴趣的是所有 Todo，因此不添加任何其他限制。调用 List<Todo>() 将结果转换为 Todo 列表。这段代码使测试的两个条件都通过。既然这行得通了，让我们继续编辑现有的 Todo 以进行持久化。

### 8.5 编辑模型

由于我们的 TodoRepository 已经通过 SaveOrUpdate() 处理编辑，我们只需要确保它基于我们的映射正常工作。

```
Download persistingmodels/TodoRepositoryTest.cs
[Test]
public void Should_Edit()
{
    var originalTodo = CreateTodo();
    session.Clear();

    var toModify = repository.Get(originalTodo.Title);
    toModify.Outcome = "Get Update working";
    repository.SaveOrUpdate(toModify);

    session.Flush();
    session.Clear();

    var actual = (IList)repository.GetAll();
```

#### Joe 问道...

#### 你的接口在哪里？

大多数时候，当你看到仓库模式的实现时，你会看到大量匹配的接口。例如，TodoRepository 将实现 ITodoRepository。这会导致代码导航混乱，因为当你在 IDE 中跟踪代码时，你会被带到接口，而不是具体实现。拥有所有这些接口也违背了我们将接口作为语言特性的真正原因。接口用于当你对常见问题有多个实现时。说到仓库模式，大多数应用程序使用单一 ORM。

你会看到每个仓库都有一个接口的原因源于旧模拟框架的局限性。像 NMock* 这样的模拟框架只能模拟接口。幸运的是，我们使用的是 Rhino Mocks，它允许你模拟任何带有 virtual 方法的东西。这就是为什么对于 GetOrganized，我们不会继续这种无用接口的泛滥。

- http://www.nmock.org

```
Assert.Contains(toModify, actual);
Assert.IsFalse(actual.Contains(originalTodo));
}
```

要测试编辑是否有效，我们需要创建一个新的 Todo。然后我们从数据库重新加载它，对其进行一些修改，并再次保存。我们将验证这些更改是否已提交到数据库。在第 4 行，我们创建测试 Todo。创建模型后，我们需要在第 6 行清除 NHibernate Session 缓存。Clear() 方法移除缓存中的所有项目，允许我们模拟更改正在被持久化到数据库。从数据库重新加载 Todo 后，我们修改其 Outcome 并在第 10 行保存更改。我们显式刷新并清除会话，以确保编辑被写回数据库。然后我们重新加载它们并断言我们所做的更改已发生。我们还检查原始 Todo 不再存在，以排除创建两个 Todo 而不是更新现有 Todo 的情况。测试需要在第 8 行添加一个新方法 GetAll()，我们需要在 BaseRepository 中实现它才能使测试编译通过。

```
Download persistingmodels/BaseRepository.cs
public virtual T Get(object primaryKey)
{
    return (T) session.Get(typeof (T), primaryKey);
}
```

与我们实现 SaveOrUpdate() 类似，Get() 将其工作委托给 NHibernate ISession 的方法，以根据主键检索单个对象。该方法正常工作后，我们的测试现在已通过。我们的最后一个操作是处理删除 Todo。

### 8.6 删除记录

我们测试删除的方式与测试编辑相同。我们需要创建一个新的 Todo，但这次删除它并验证它不再存在。

```
Download persistingmodels/TodoRepositoryTest.cs
[Test]
public void Should_Delete()
{
    var originalTodo = CreateTodo();
    repository.Delete(originalTodo);
    session.Flush();
    session.Clear();
    Assert.IsEmpty((ICollection) repository.GetAll());
}
```

在第 5 行，我们尝试删除新创建的 Todo。快速刷新并清除会话后，我们调用仓库的 GetAll() 并检查数据库中是否没有项目。为了使此测试通过，我们需要在 BaseRepository 中实现 Delete() 方法。

```
Download persistingmodels/BaseRepository.cs
public virtual void Delete(T model)
{
    session.Delete(model);
}
```

由于这是一个适合泛型操作的候选项，我们将其放在基类中。该方法将删除的责任交给 ISession 来完成从数据库中删除项目的实际工作。仅需这几行代码，我们现在就有一个完全功能的仓库，可以在第 9 章“将仓库与控制器集成”（第 188 页）中使用。

在将 NHibernate 集成到 MVC 之前，让我们先介绍几种在映射类时可能会遇到的其他类型的关系，例如一对多和多对多。

### 8.7 其他 ORM 数据关系

我们已经演示了多对一，即每个 Topic 有许多 Todo。我们将介绍 Web 应用程序中常建模的另外两种重要关系类型。

#### 一对多

这是指一个模型拥有另一个模型的集合。例如，如果我们说一个 Todo 可以有多个 Topic，那将是一对多关系。要在 Fluent NHibernate 中表达这一点，我们在类映射构造函数中使用 HasMany() 方法。因此，我们假设的带有多个 Topic 的 Todo 类映射将类似于 HasMany(x => x.Topics)。我们还需要将集合本身添加到 Todo 中才能使其工作。

#### 多对多

偶尔，我们需要表达一种双向关系，其中两个模型各自持有另一个模型的集合。一个经典示例是用户和角色。系统中有许多用户，每个用户有一个或多个角色。同样，角色有许多不同的用户。在 Fluent NHibernate 中映射此关系会给我们 HasManyToMany() 方法。用户到角色关系的代码将类似于 HasManyToMany(x => x.Roles)。多对多关系需要创建一个单独的中间数据库表。如果需要，Fluent NHibernate 允许我们通过添加 .WithTableName("UserRoles") 显式命名该表。

NHibernate 的内容远比这里所能涵盖的多，否则会让我们偏离 MVC 太远。我强烈推荐 Fluent NHibernate 网站，以获取其他示例和关于常见数据库设置及高级映射支持的操作指南。5

#### 接下来

既然 NHibernate 已设置完毕且我们的仓库已构建，是时候让它们与解决方案的其余部分协同工作了。下一章全部关于



将我们的仓库与控制器集成。这样，每当我们关闭 Web 服务器时，GetOrganized 就会记住所有待办事项。告别静态列表！

## 第 9 章
将仓库与控制器集成

在上一章中，我们构建了第一个仓库来访问和修改数据库。不过，仓库本身无法发挥作用，除非将其与 MVC 关联起来。这意味着要让仓库与控制器协同工作。对于 GetOrganized，我们将使用 TodoController，让它直接从 TodoRepository 检索信息。这将最终让我们摆脱静态列表 Todo.ThingsToBeDone。

为此，我们将使用一个名为 Castle Windsor 容器的开源产品，它将帮助创建带有各自仓库的控制器。这将使我们处于一个良好的位置，开始通过模拟仓库来对控制器进行测试驱动开发。

一旦我们将仓库与控制器集成，就可以简化验证模型的方式。我们将把 NHibernate 的内置验证框架应用到 MVC 模型中。这使得验证更易于阅读和实现。

最后，我们将了解 NHProfiler，这是一个商业的 NHibernate 性能分析器，可以帮助你轻松识别使用 NHibernate 时的性能问题。了解像 NHProfiler 这样的分析器的基础知识是有价值的，有助于尽早发现性能问题。

本章中的一些代码改编自开源项目 Sharp-Architecture。Sharp-Architecture 为 ASP.NET MVC 应用程序提供了高度可测试的架构。在这里，它帮助设置了 NHibernate 会话并处理了数据库事务。

将 NHibernate 集成到 MVC 中需要做的第一件事是启动 NHibernate 会话。

### 9.1 修复 MVC 内部的 NHibernate 会话

为了让 NHibernate 与 MVC 协同工作，我们需要一个地方来存储 NHibernate ISession。为此，我们将在 Web 项目的 Persistence 文件夹中创建一个名为 NHibernateSessionStorage 的类，位于 NHibernateConfiguration 类旁边。它将负责在每个进入的 Web 请求的 HttpContext 中检索和打开 NHibernate ISession。

```
public class NHibernateSessionStorage
{
    private const string CURRENT_SESSION_KEY =
        "nhibernate.current_session";

    public static ISession RetrieveSession()
    {
        HttpContext context = HttpContext.Current;
        if (!context.Items.Contains(CURRENT_SESSION_KEY))
            var session = context.Items[CURRENT_SESSION_KEY] as ISession;
        return session;
    }

    private static void OpenCurrent()
    {
        ISession session = NHibernateConfiguration.CreateAndOpenSession();
        HttpContext context = HttpContext.Current;
        context.Items[CURRENT_SESSION_KEY] = session;
    }

    public static void DisposeCurrent()
    {
        if (!HttpContext.Current.Items.Contains(CURRENT_SESSION_KEY))
            return;
        ISession session = RetrieveSession();
        if (session != null && session.IsOpen)
            session.Close();
        HttpContext context = HttpContext.Current;
        context.Items.Remove(CURRENT_SESSION_KEY);
    }
}
```

公共方法 RetrieveSession() 返回一个 NHibernate ISession。在第 8 行，我们获取当前的 HttpContext，它被用作存储设备。然后我们检查在键 CURRENT_SESSION_KEY 下的项集合中是否存在一个 ISession。这使得方法 RetrieveSession() 可以安全地多次调用，要么在第 14 行打开一个新的 ISession，要么返回已经为当前 Web 请求打开的那个 ISession。如果请求没有 ISession，则会调用 OpenSession() 并请求 NHibernateConfiguration 创建一个新的 ISession。然后它将 ISession 存回 HttpContext 中。

另一个公共方法 DisposeCurrent() 从 HttpContext 中关闭并释放 NHibernate ISession。在第 24 行，我们确保 HttpContext 中存在一个 ISession，因为只有使用 NHibernate 的请求才会有一个。如果没有 ISession，则我们不想调用 RetrieveSession()，因为那会打开一个新的 ISession。

现在我们将让 NHibernateSessionStorage 和 NHibernateConfiguration 发挥作用。我们需要修改 Global.asax.cs 来初始化 NHibernate，并确保每个 Web 请求都有一个 ISession。此外，Global.asax.cs 还负责在 Web 请求完成后安全地释放 NHibernate ISession。

```
public class MvcApplication : HttpApplication
{
    private readonly object lockObject = new object();
    private bool wasNHibernateInitialized;

    private void Application_BeginRequest(object sender, EventArgs e)
    {
        InitializeNHibernate();
    }

    private void Application_EndRequest(object sender, EventArgs e)
    {
        NHibernateSessionStorage.DisposeCurrent();
    }

    private void InitializeNHibernate()
    {
        if (!wasNHibernateInitialized)
        {
            lock (lockObject)
            {
                if (!wasNHibernateInitialized)
                {
                    NHibernateConfiguration.Init(
                        MsSqlConfiguration.MsSql2005.
                        ConnectionString(builder => builder.
                            FromConnectionStringWithKey("ApplicationServices")),
                        UpdateDatabase());
                    wasNHibernateInitialized = true;
                }
            }
        }
    }
}
}
}
}
private Action<Configuration> UpdateDatabase()
{
    return config => new SchemaUpdate(config).Execute(false, true);
}
}
```

每个进入 MVC 的 Web 请求都会触发方法 Application_BeginRequest()。或者，你可以创建一个运行相同代码的 HttpModule，并在 Web.config 中将其连接起来。这里我们将直接在 Global.asax.cs 中修改 ASP.NET 生命周期事件，以便于阅读。

Application_BeginRequest() 检查 NHibernate 是否已初始化。它永远不会像你可能预期的那样调用 RetrieveSession()。这是因为有些控制器可能不需要数据库连接，因此永远不会使用会话。相反，只有当仓库需要会话时才会检索 ISession。这将在稍后的第 9.2 节“在 Castle Windsor 中使用工厂方法检索会话”中介绍，第 196 页。

私有方法 InitializeNHibernate() 以线程安全的方式调用 NHibernateConfiguration。它使用两个私有成员 lockObject 和 wasNHibernateInitialized 来确保线程安全。在第 18 行，我们快速检查 NHibernate 是否已经初始化，因为我们只想执行一次。接下来在第 20 行，我们使用关键字 lock 指示程序对 lockObject 获取独占锁。这可以防止任何其他线程（传入的 Web 请求）在当前线程执行期间运行此代码的其余部分。为了更加安全，我们将在第 22 行对 wasNHibernateInitialized 进行第二次检查，以确保在我们获取锁之前的几毫秒内，另一个线程没有已经初始化 NHibernate。

一旦确定了初始化 NHibernate 的第一个线程，我们就调用 NHibernateConfiguration 来完成这项工作。我们在第 27 行将 Web.Config 中的连接字符串传递给它。这是我们在第 5.2 节“为成员提供程序设置 SQL Server”中设置的同一连接字符串，第 101 页。此外，在第 28 行通过调用 Execute(bool generateSQLScript, bool performUpgradeOnDatabase) 将数据库架构设置为升级。

正如我们希望确保每个 Web 请求只创建一个 NHibernate 会话一样，我们也希望在请求完成后安全地释放它们。方法 Application_EndRequest() 由 ASP.NET 在请求完成后调用。在这里，我们调用 NHibernateSessionStorage 的 DisposeCurrent() 方法来清理此资源。

这就是每个请求拥有一个 NHibernate ISession 所需的全部设置。我们现在可以继续使用控制反转（IoC）容器来初始化我们的仓库和 ISession 了。

### 9.2 使用 IControllerFactory 实现控制反转

随着 Web 应用程序变得越来越大和复杂，代码重复往往会增多。当你有一个开发人员团队，而他们对如何做某事（例如创建仓库）的看法不一致时，就会发生这种情况。例如，创建新仓库最简单的方法是直接调用 new 关键字。最简单的方法并不总是最聪明的。过一段时间，你会发现自己一遍又一遍地重复这一行代码。

避免这种重复的一种方法是创建一个 RepositoryFactory 类。工厂会为你提供一个已配置并可直接使用的特定仓库。现在，特定仓库的所有配置都在一个地方。因此，RepositoryFactory 有助于减少重复，并允许团队中的开发人员以一致的方式创建对象。然而，它们确实有一个缺点。如果仓库开始对其他对象有自己的依赖，那么你最终会让 RepositoryFactory 变得比需要的更复杂。

幸运的是，使用控制反转容器可以解决这些依赖和对象创建的麻烦。IoC 容器管理并解决对象之间的依赖关系。它们还集中化对象创建，类似于 RepositoryFactory，只不过它们为应用程序中的所有对象类执行此操作。

对于我们的 IoC 容器，我们将使用开源的 Castle Windsor 容器。.NET 空间中有许多 IoC 容器，除了


Castle Windsor、StructureMap²、Ninject³、Unity⁴ 和 Spring.NET⁵ 都以大致相同的方式完成相同的工作。我们将使用 Castle Windsor 容器，因为它是最流行的容器之一，并且有大量关于使用 MVC 和 NHibernate 的文档。

现在让我们将 Castle Windsor 容器与 MVC 集成。

#### 在 Castle Windsor 中将您的对象视如皇室成员

回到第 5.1 节“IControllerFactory：控制器的诞生”（第 98 页），您了解到 IControllerFactory 是创建所有控制器的入口接口。自然而然，这是创建并将仓库注入控制器的最合理位置。

首先，下载 Castle Windsor 2.0，⁶ 并将以下 DLL 添加到您的 lib 文件夹中：

- Castle.Core.dll
- Castle.DynamicProxy2.dll
- Castle.MicroKernel.dll
- Castle.Windsor.dll

在 Castle Windsor 中创建对象非常简单。您首先需要向 Castle Windsor 容器注册类类型，然后向容器请求该类型的对象：

```
Download repositoriesAndControllers/WindsorSample.cs
IWindsorContainer container = new WindsorContainer();
container.Register.Foo();
Foo newFoo = container.Resolve<Foo>();
```

在这里，我们创建一个新的 Castle Windsor 容器，注册一个 Foo，然后获取一个新的 Foo。您使用 Register() 方法注册类型，并调用 Resolve() 来获取新对象。Castle Windsor 的默认行为是返回注册的完全相同的对象。在 Castle Windsor 术语中，这称为具有 Singleton 的 LifestyleType，这意味着系统中只有一个此类对象。大多数时候我们需要一个新对象，因此我们将 LifestyleType 设置为 Transient。您可以像这样注册具有特定生命周期的对象：

- 2. http://structuremap.sourceforge.net/Default.htm
- 3. http://ninject.org
- 4. http://www.microsoft.com/downloads/details.aspx?displaylang=en&FamilyID=ab5f32166-1eab-41ec-4b24c-7867d99dbb0a
- 5. http://www.springframework.net/
- 6. http://sourceforge.net/projects/castleproject/files/InversionOfControl/2.0/Castle-Windsor-2.0.zip/download

```
Download repositoriesAndControllers/WindsorSample.cs
container.Register<Foo>(LifestyleType.Transient);
```

这就是以最简单的方式使用 Castle Windsor 的方法。现在是时候使用 Castle Windsor 来注册控制器和仓库了。为了获取这些控制器，我们需要更改 DefaultControllerFactory 来完成此操作。幸运的是，MvcContrib 已经编写了代码来为我们处理此问题。

MvcContrib 有两个与此功能相关的类：WindsorControllerFactory 和 WindsorExtensions。Extensions 向 WindsorContainer 添加了 RegisterControllers() 方法，允许我们注册 Web 项目中的所有控制器。为了演示工厂代码的工作原理，我们将在此处包含一段代码片段。以防您将来有一天要构建自己的控制器工厂，了解这一点会很有好处：

```
Download repositoriesAndControllers/WindsorControllerFactory.cs
public class WindsorControllerFactory : DefaultControllerFactory
{
    private IWindsorContainer _container;
    protected override IController GetControllerInstance(
        RequestContext context, Type controllerType)
    {
        if(controllerType == null)
        {
            throw new HttpException(404,
                string.Format("The controller for path '{0}' could not be found or it does not implement IController.",
                context.HttpContext.Request.Path));
        }
        return (IController)_container.Resolve(controllerType);
    }
}
```

WindsorControllerFactory 扩展 DefaultControllerFactory 并重写 GetControllerInstance()。这会检查空类型，然后使用 Resolve(Type typeToReturn) 方法的重载来返回相应的控制器。

这将处理控制器创建，但我们需要在 Global.asax.cs 中用新的 WindsorControllerFactory 替换 DefaultControllerFactory。

```
Download repositoriesAndControllers/Global.asax.cs
public class MvcApplication : HttpApplication
{
    //omit NHibernateConfiguration code...

    protected void Application_Start()
    {
        SetupWindsorContainer();
        RegisterRoutes(RouteTable.Routes);
    }

    private void SetupWindsorContainer()
    {
        IWindsorContainer container = new WindsorContainer();

        RegisterControllers(container);
        RegisterNHibernateSessionFactory(container);
        RegisterRepositories(container);
    }

    private void RegisterControllers(IWindsorContainer container)
    {
        ControllerBuilder.Current.SetControllerFactory(new WindsorControllerFactory(container));
        container.RegisterControllers(typeof (HomeController).Assembly);
    }
}
```

我们只希望注册一次 Castle Windsor，因此 Application_Start() 方法是完成此工作的正确位置。当第一个 Web 请求到达时，应用程序启动时只调用一次此方法。在此方法中，我们将调用 SetupWindsorContainer()，它包含三个私有方法来设置容器。

我们在 RegisterControllers(IWindsorContainer container) 方法中注册 WindsorControllerFactory。我们将在下一页的第 9.2 节“在 Castle Windsor 中使用工厂方法检索会话”中讨论 RegisterNHibernateSessionFactory() 和 RegisterRepositories()。要注册控制器，我们在第 22 行访问 ControllerBuilder。此对象允许我们将带有 Castle Windsor 容器的 WindsorControllerFactory 分配为新的 IControllerFactory。在第 24 行，我们使用 WindsorExtension 类的扩展方法来注册与 HomeController 在同一程序集中的所有控制器。

这解决了使用 Castle Windsor 注册控制器的问题，但我们还需要注册其他组件，例如我们的仓库和 NHibernate ISession。

#### 在 Castle Windsor 中使用工厂方法检索会话

返回新创建对象的静态方法称为工厂方法。NHibernateSessionStorage 有一个名为 RetrieveSession() 的非传统工厂方法。之所以非传统，是因为该方法每次创建时都返回相同的对象，而真正的工厂每次都会生成新对象。在此情况下，我们希望在单个 Web 请求的生命周期内使用相同的 ISession。这是因为创建 NHibernate ISession 成本很高。

Castle Windsor 注册工厂方法有一种特殊的方式。这将为我们注册的仓库提供获取 ISession 的途径。

```csharp
private void RegisterNHibernateSessionFactory(
    IWindsorContainer container)
{
    container.AddFacility<FactorySupportFacility>();
    container.Register(Component.For<ISession>().
        UsingFactoryMethod(() =>
        NHibernateSessionStorage.RetrieveSession()).
        LifeStyle.Is(LifestyleType.Transient));
}
```

设施是 Castle Windsor 框架的扩展点。在这里，我们在第 4 行使用 FactorySupportFacility。设施为提供程序提供了一种注册工厂方法的方式，我们在第 5 行为 ISession 类型执行此操作。我们调用 UsingFactoryMethod() 方法，并在第 6 行向其传递一个 lambda 表达式，以指定 ISession 的来源是工厂方法 RetrieveSession()。最后，我们在第 8 行指示 Castle Windsor ISession 是 Transient 的，以便每次请求时都能获得一个新实例。

使用工厂方法注册 ISession 后，最后一步是注册仓库本身。

```csharp
private void RegisterRepositories(IWindsorContainer container)
{
    IEnumerable<Type> repositories = Assembly.GetExecutingAssembly().
        GetTypes().Where(IsRepository);
    foreach (Type repository in repositories)
    {
        container.AddComponentLifeStyle(repository.Name, repository,
            LifestyleType.Transient);
    }
}
```

```csharp
private bool IsRepository(Type type)
{
    return type.Namespace != null && type.IsClass && !type.IsAbstract &&
           type.Namespace.Contains("GetOrganized.Persistence.Repositories");
}
```

在第 4 行，我们从执行的程序集 (GetOrganized.dll) 中获取仓库列表。我们使用 LINQ 方法 Where() 和第 15 行的表达式 IsRepository() 来限制返回的类类型。此方法筛选出具体类（非抽象类或接口）且位于命名空间 GetOrganized.Persistence.Repositories 中的类。对于每个仓库，我们在第 9 行将其注册为瞬态，以便每个请求都有自己的副本。

我们已完成控制器、仓库和 NHibernate ISession 的注册。我们的 Castle Windsor 容器现在已准备好为您服务 Web 请求。我们现在可以使用新注册的仓库来测试驱动我们的控制器。

### 9.3 将仓库注入控制器

所有这些注册都是使用仓库替换静态列表的背景工作。我们在回到第 8.4 节“创建和读取记录”（第 179 页）时学习了如何测试驱动仓库。现在是时候测试驱动包含一个或多个仓库的控制器了。我们通过使用 Rhino Mocks 模拟仓库来实现这一点。

一旦您对模拟仓库感到自如，这将成为测试驱动代码的首选顺序。通过从控制器测试开始，您可以根据操作执行的内容更好地了解需要哪些数据。

例如，在测试驱动控制器操作 ProcessOrder() 时，您会发现需要同时修改 Order 和 Customer 模型。如果您先从 OrderRepository 开始测试驱动，您可能直到稍后才发现需要修改 Customer。通过更早地了解编码要求，您将减少这种返工。

让我们将此付诸实践。我们将修改 TodoController，我们上次在第 5.4 节“测试驱动授权”（第 110 页）中将其搁置。对于此测试，我们将处理 Index() 操作。让我们通过模拟 TodoRepository 来测试驱动此操作。




```
[TestFixture]
public class TodoControllerTest
{
    private TestControllerBuilder builder;
    private TodoController todoController;
    private MockRepository mocks;
    private ISession session;
    private TodoRepository todoRepository;

    [SetUp]
    public void setup()
    {
        mocks = new MockRepository();
        builder = new TestControllerBuilder();
        session = mocks.DynamicMock<ISession>();
        todoRepository = mocks.StrictMock<TodoRepository>(session);
        todoController = new TodoController(todoRepository);
        builder.InitializeController(todoController);
    }

    [Test]
    public void Should_Display_Todo_List_And_Logged_In_Users_Name()
    {
        const string userName = "Jonathan";
        var todoList = new List<Todo>
        {
            new Todo { Title = "Refactor to NHibernate" }
        };

        builder.HttpContext.User =
            new GenericPrincipal(new GenericIdentity(userName), null);

        Expect.Call(todoRepository.GetAll()).Return(todoList);
        mocks.ReplayAll();

        var viewData = todoController.Index().
            AssertViewRendered().ViewData;

        Assert.AreEqual(todoList, viewData.Model);
        Assert.AreEqual(userName, viewData["UserName"]);
        mocks.VerifyAll();
    }
}
```

要添加模拟对象，我们在 Setup() 部分对其进行设置，以便它可用于 fixture 中的所有测试。在第 16 行，我们使用 StrictMock<TodoRepository>() 来创建模拟对象。然后我们将该模拟对象注入到 TodoController 构造函数中，在第 17 行。

测试本身将使用 Expect 对象，它是 Rhino Mocks 的一部分，我们已在第 5.4 节“使用 MVC Contrib 的 TestControllerBuilder 测试控制器”中下载并安装了它，第 111 页。此对象用于向模拟仓库添加预期行为。在第 31 行，我们设置预期：TodoRepository 的方法 GetAll() 将被调用并返回 todoList。该预期需要在模拟集合本身中重放，因此在第 32 行，我们使用 ReplayAll() 方法。或者，您可以使用 Replay(object mockObject) 显式调用模拟对象。

Rhino Mocks 对象需要被重放，以便模拟所需的行为。其他模拟框架（如 NMock，7）本质上会为您自动完成此操作，但代价是必须在字符串中硬编码要模拟的方法名称。

模拟对象只有在被不当调用或从未调用时才会导致测试失败。为了实现这一点，我们需要一个验证步骤。所有模拟框架（包括 Rhino Mocks 和 NMock）都内置了此功能。在常规断言之后，我们在第 40 行调用 VerifyAll() 来结束测试。同样，还有一种 Verify(object mockObject) 的变体，它仅验证单个 mockObject。在为 todoController 创建接受 TodoRepository 的新构造函数之前，此测试无法编译。让我们使此测试通过：

Download repositoriesAndControllers/TodoController.cs

```
[Authorize]
public class TodoController : Controller
{
    private readonly TodoRepository repository;

    public TodoController(TodoRepository repository)
    {
        this.repository = repository;
    }

    // GET: /Todo/
    public ActionResult Index()
    {
        ViewData["UserName"] = User.Identity.Name;
        ViewData.Model = repository.GetAll();

        return View();
    }
}
```

- 7. http://rhomock.org

首先，我们在第 6 行添加新构造函数。将 repository 设置为 private readonly 成员，以确保构造后永不修改。在 Index() 操作本身中，我们只需移除对静态列表的调用。现在不再使用 Todo.ThingsToBeDone，而是在第 18 行调用 todoRepository.GetAll() 方法。这使测试通过。我们最终移除了静态列表，并用更易于测试的仓库替换了它。

GetOrganized 解决方案的其余部分需以类似方式转换。每当您调用静态列表时，都将改为调用仓库。完整的转换可在可下载代码中找到，位于 GetOrganizedFinal/ 文件夹中。

确保控制器与仓库协同工作的另一个重要方面，是让它们管理 NHibernate 事务。

### 9.4 创建自定义操作筛选器：(Transaction) 特性

事务是一种编程边界，用于标记一个或多个数据库操作的开始和结束。它们是一种“全部或不做”的保证：要么提交所有操作，要么在出错时全部回滚。

大多数更新或保存模型的操作都应当是事务性的。例如，如果正在修改多个模型，但其中一次更新出错，而我们不希望保存任何更改。否则，很难知道哪些模型被修改了，哪些失败了。假设是因为其中一个模型包含无效信息。在这种情况下，您不希望系统已更新并保存了一半或四分之三的模型。

事务正是可以让您免于担心这些场景的地方。它们能让您免受应用程序导致的数据不一致噩梦的困扰。相信我，您可不想向老板解释，是您的代码制造了“数据库乱炖”。

事务无法做到的是防止数据过时。例如，如果一个人正在编辑界面，而另一个人先点击了保存按钮，那么事务也无法帮您摆脱这个麻烦。一种技术是对数据进行校验和，并在保存数据之前检查数据是否与您进行更改前的数据一致。或者，您可以比较记录上的时间戳。

熟悉 ADO.NET 事务的人会知道，需要在 System.Transactions.Transaction 对象周围创建 using 块。该对象会封装您的数据库操作，如果一切顺利则提交它们；否则，会回滚这些操作。这段代码会变得重复，因此对于 MVC 和 NHibernate，我们将创建一个自定义操作筛选器来处理它。首先，我们需要构建访问 NHibernate ITransaction 对象的功能，该对象可通过 ISession 获得：

Download repositoriesAndControllers/NHibernateSessionStorage.cs

```
public class NHibernateSessionStorage
{
    //omit start of class...

    public static ITransaction Transaction
    {
        get { return RetrieveSession().Transaction; }
    }
}
```

我们创建了一个名为 Transaction 的新 getter 属性，它公开了当前 Web 请求的 ISession。有了这个，我们就可以创建我们的 TransactionAttribute 操作筛选器：

Download repositoriesAndControllers/TransactionAttribute.cs

```
public class TransactionAttribute : ActionFilterAttribute
{
    public override void OnActionExecuting(
        ActionExecutingContext filterContext)
    {
        NHibernateSessionStorage.Transaction.Begin();
    }

    public override void OnActionExecuted(
        ActionExecutedContext filterContext)
    {
        ITransaction currentTransaction =
            NHibernateSessionStorage.Transaction;

        if (currentTransaction.IsActive)
        {
            if (filterContext.Exception == null)
            {
                currentTransaction.Commit();
            }
            else
            {
                currentTransaction.Rollback();
            }
        }
    }
}
```

此代码是 Sharp Architecture 中可用代码的修改版本。8 在控制器操作开始时发生的 OnActionExecuting() 期间，我们在第 6 行开始 NHibernate 事务。在操作结束时，会调用操作筛选器方法 OnActionExecuted() 来检查是提交还是回滚事务。

如果 [Transaction] 已经由程序显式提交或回滚，我们不希望再次执行此操作。在第 15 行，我们检查 IsActive 属性以防范这种情况。要使事务有资格提交，它不得包含任何异常。我们在第 17 行检查这一点。

为了展示 [Transaction] 特性的实际效果，我们将创建一个示例。假设我们要打开 1,000 条数据库记录并更新时间戳：

Download repositoriesAndControllers/MassModificationController.cs

```
public class MassModificationController : Controller
{
    [Transaction]
    public ActionResult UpdateTimeStamp()
    {
        for (int i = 1; i < 1000; i++)
        {
            var model = repository.Get(i);
            model.LastUpdated = DateTime.Now;
            repository.SaveOrUpdate(model);
        }
    }
}
```

此示例说明了在 MVC 中使用事务的一种方式。如果在更新模型期间发生故障，您不希望只有部分记录被修改。由于我们应用了 [Transaction] 特性，因此可以避免这种情况。

UpdateTimeStamp() 内部的代码都封装在一个 NHibernate ITransaction 中，因此如果抛出异常，TransactionAttribute 类将检测到它并调用 Rollback()。这将回滚所有更改，保持数据完整性，并允许稍后重试该操作。

我们现在已将仓库集成到控制器中，并有相应的测试支持。我们还可以将控制器操作与

- 8. http://github.com/codai/Sharp-Architecture/blob/master/src/SharpArch/SharpArch.Web/NHibernate/TransactionAttribute.cs



transactions. 现在我们将利用 NHibernate 的模型验证框架来节省执行验证的时间。

### 9.5 将 NHibernate 与 MVC 验证关联

如前所述，在第 6.4 节“使用 ModelStateDictionary 添加验证”（第 143 页）中，我们使用 ModelStateDictionary 确保 Todo 的 Title 不超过二十五个字符。NHibernate 有自己的验证框架，与新的 ASP.NET 验证框架非常相似（讨论见第 15 页）。基于我们实现验证的方式，添加 NHibernate 支持只需几个步骤。

与其在每个模型上实现 IValidatable 接口，不如使用扩展方法。扩展方法允许我们在不修改类代码的情况下向类添加新方法。我们之前已经用过它们了，因为所有 HTML 辅助方法都是 Html 类的扩展方法。

这种 NHibernate 验证与 MVC 的方法源自 David Hayden 的一篇博客文章。9 我们将修改现有的 IValidatable 接口，并在新的 ValidationExtension 类中添加一个扩展方法。这两个类都将位于 Models/Validation 目录中。首先让我们修改现有的接口：

```
Download RepositoriesAndControllers/Validatable.cs
using System.Web.Mvc;
namespace GetOrganized.Models.Validator
{
    /// <summary>
    /// Marker for Models that can run
    /// ValidationExtension.Validatable(ModelState state)
    /// </summary>
    public interface IValidatable { }
}
```

9. http://www.pnpguidance.net/post/NHibernateValidatorTutorialValidateBusinessObjectsInMVC.aspx

现在我们将添加一个新的扩展方法：

```
Download repositoriesAndControllers/ValidationExtension.cs
public static class ValidationExtension
{
    public static void Validate(this IValidatable model,
        ModelStateDictionary state)
    {
        InvalidValue[] invalidValues =
            new ValidatorEngine().Validate(model);
        foreach (var error in invalidValues)
        {
            var errorMessage = error.PropertyName + " " + error.Message;
            state.AddModelError(errorMessage, errorMessage);
        }
    }
}
```

要使 NHibernate 验证正常工作，您需要下载 NHibernate Contrib Validator 包：本书中我们使用的是 1.2.0.CR1。10 您需要将 NHibernate.Validator.dll（包含在 NHibernate Contrib 下载中）添加到 Lib 目录。另外，将此引用添加到 Web 项目中。遍历 InvalidArgs 集合，并在出现错误时将其添加到 ModelStateDictionary 中。

请注意，我们通过连接 PropertyName 和 Message 创建了变量 errorMessage。这样做是为了在对同一字段进行多次验证时，使 ModelStateDictionary 中的键保持唯一。例如，如果我们对 Name 属性的长度和允许的字符类型都添加了限制，那么如果两条规则都被触发，我们希望显示两条错误消息。

在代码可以工作之前，我们需要修改 Todo 类以支持 NHibernate 验证：

```
Download repositoriesAndControllers/Todo.cs
public class Todo : IValidatable
{
    [Length(0,25)]
    public string Title { get; set; }
    //... omitted rest of class ...
}
```

10. http://sourceforge.net/projects/nhcontrib/files/NHibernate.Validator/1.2.0.30CR1/NHibernate.Validator-1.2.0.CR1-bin.zip/download

#### Joe 问道……Ajax 验证怎么办？

自从在第 7 章“使用 Ajax 和局部视图组合视图”（第 151 页）中引入 Ajax 函数以来，我们就弄坏了 Todo/Index.aspx 页面。目前，验证逻辑仅在 Todo/Create.aspx 页面上有效，因为我们的 jQuery 不处理错误。保留 Ajax 和验证逻辑的一种方法是使用名为 xVal 的开源工具。*

xVal 将 NHibernate 验证桥接回任何客户端验证技术，包括 jQuery 验证（图 7.2，第 162 页）和 ASP.NET JavaScript 验证。它由 Steve Sanderson 编写，他在自己的博客上提供了易于遵循的教程。†

- * http://xval.codeplex.com
- † http://blog.codeville.net/2009/02/27/xval-08-beta-now-released/

我们用 NHibernate 验证特性 [Length(0,25)] 替换了 Validate() 方法。还有其他验证特性，例如用于电子邮件的 [Email] 或用于正则表达式的 [Pattern("regularExpression")]。您还可以扩展并创建自己的验证器。应用 [ValidatorClass] 特性，并将其指向实现 NHibernate.Validator.Engine.IValidator 的类。这使得重用验证逻辑变得容易，当然，也可测试。

修改了 Todo 之后，我们现在可以让控制器执行实际验证。代码无需修改即可工作。因为我们用扩展方法替换了接口方法，所以根本不需要更改 TodoController 代码。该控制器的代码在第 6.4 节“使用 ModelStateDictionary 添加验证”（第 143 页）中有所描述。但是，在使用 Ajax 时，这些验证不会返回友好的消息（参见当前页的 Joe Asks...）。

NHibernate 验证全部配置完毕后，我们可以简要介绍如何通过分析 NHibernate 来帮助解决性能问题。

### 9.6 通过分析防止性能问题

本章介绍的架构的好处在于，每个 Web 请求只有一个 NHibernate ISession。这意味着您不会遇到拥有多个 ISession 的常见性能问题。但是，您仍然可以编写 NHibernate 代码来加载大量数据，例如整个客户数据库。或者，您可能最终会在同一个控制器中修改和保存数百个模型。

此类场景可能会让您的应用程序陷入停滞。有时找到性能杀手很容易。其他时候则可能是令人抓狂的经历。幸运的是，有 NHProf 之类的工具可以帮助您定位 NHibernate 代码走错路径的位置。

从 NHProf 网站下载最新版本。¹¹ 您需要通过电子邮件注册以获取三十天试用版。激活试用版后，需要将 HibernateRhinos.NHibernateProfiler.Appender.dll 复制到 lib 目录。另外，将其添加为 GetOrganized Web 项目的引用，并将以下代码添加到 Global.asax.cs 中：

```
protected void Application_Start()
{
    SetupWindsorContainer();
    RegisterRoutes(RouteTable.Routes);

    HibernatingRhinos.NHibernate.Profiler.
        Append.NHibernateProfiler.Initialize();
}
```

在应用程序中激活分析在第 7 行完成。您不希望此行进入生产代码，因为它会减慢系统速度。现在您可以启动 NHProf 客户端 HibernateRhinos.NHibernate.Profiler.Client.exe，搞定！您正在进行分析！当您访问 http://localhost/Todo/Index URL 时，您将在下一页的 NHProfiler 屏幕上看到图 9.1 中的以下输出。

NHProfiler 将为您提供有关数据库和 NHibernate 代码运行情况的详细信息。它将指出运行特定查询所需的时间，并提供有关 NHibernate 会话工厂的统计信息。

![](img/320cd084e0bdaf97366e27906718bb67_195_0.png)

图 9.1：NHProf 揭示了正在发生的精确 SQL 以及 NHibernate 统计信息，例如会话数量。

例如，在编写本章并对 GetOrganized 中的一个页面进行分析时，NHProfiler 发现了一个大问题。NHibernateSessionStorage 中的 DisposeCurrent() 方法正在为每个请求打开多个 NHibernate ISession。它正在为每个 HTTP GET 调用创建一个 ISession，包括每个 CSS、图像和 JavaScript 文件。通过在 HttpContext 中添加对现有 ISession 的检查，代码开始按预期运行。它为每个使用存储库的请求创建一个 ISession。如果没有分析器，很难发现这个问题。

分析经常会揭示其他问题，例如反复读取大量数据。解决此问题的一个方案是使用二级缓存。在本书中，我们不会介绍如何在 NHibernate 中使用二级缓存，但网上有许多有用的文章介绍了此方法。12 二级缓存的一个流行选项是使用 Memcached 13 服务器。Memcached 是一个开源的内存缓存服务器，它

12. http://ayende.com/Blog/archive/2009/04/24/nhibernate-2nd-level-cache.aspx
13. http://www.cnblogs.com/RSCC/archive/2007/10/13/NHibernate-Memcached.html




临时存储数据以实现更快的检索。这是解决性能问题的众多方案之一。

每天运行性能分析器将帮助你发现性能问题。它将帮助你了解如何最佳地使用 NHibernate。NHProfiler 还会提供关于你的 NHibernate 代码的提示和警告，这也能节省你的时间。

如果你不想为 NHProfiler 掏钱，也有免费的选项可用。

#### 免费替代方案：NHibernate 拦截器

使用此商业产品的替代方案之一是创建你自己的 NHibernate 拦截器。拦截器是 NHibernate 的架构扩展点，其原理类似于 MVC 动作过滤器。它们在对数据库进行调用之前、期间和之后挂钩 NHibernate 事件。我曾参加过一次演示，NHibernate 贡献者 Oren Eini 在其中展示了 NHibernate 拦截器的一种相当新颖的用法。让我们将拦截器命名为 LocalMachineProdSimulatorInterceptor，并让它为每个 NHibernate 数据库调用添加一秒钟的延迟：

```
Download repositoriesAndControllers/LocalMachineProdSimulatorInterceptor.cs

public class LocalMachineProdSimulatorInterceptor : IInterceptor
{
    public void PreFlush(ICollection entities)
    {
        Thread.Sleep(1000);
    }
}
```

该类实现了 NHibernate.IInterceptor，它包含所有可挂钩的事件。在我们的例子中，我们关注 PreFlush()，因为这是在数据库连接之前发生的事件。我们告诉应用程序休眠（以毫秒为单位）1,000 毫秒以模拟网络调用。

这迫使在本地机器上工作的开发人员感受到生产环境的痛苦。在生产环境中，Web 服务器和数据库服务器是独立的物理机器。每个数据库调用都需要在网络上往返一次，这导致页面加载速度比在本地开发机器上更慢。Oren 的拦截器提供了一种在你的机器上模拟此情况的简便方法。NHibernate 拦截器的另一个良好用途是帮助为所有模型创建审计跟踪。14

这完成了我们对 NHibernate 及其与 MVC 的关键集成的介绍。NHibernate 提供了一种在关系数据库中存储和检索模型的方法，而无需使用 SQL。

GetOrganized 中的其他存储库和控制器已转换为使用 NHibernate，并可随本书源代码一起下载。解压缩后，你可以在 GetOrganizedFinal/ 文件夹中找到完整的解决方案。

#### 接下来

存储库与控制器的结合之所以成为可能，得益于 MVC 的 IControllerFactory 接口和 Castle Windsor 容器。我们还知道如何在 MVC 中更好地利用 NHibernate 的验证框架。如果遇到性能问题，可以使用 NHProfiler 来帮助突出问题。

为了对 MVC 应用程序进行最终润色，我们将介绍如何使用和发布 Web 服务。接下来，我们将创建自己的 Web 服务，以允许其他应用程序添加待办事项，并将其发布到 Blogger 的 Web 服务。

> 我之所以写了这么长的一封信，只是因为我没有时间把它写短。
> Blaise Pascal

## 第 10 章

## 构建 RESTful Web 服务

听 Pascal 的；用更少的语言表达观点需要更多的努力。Web 服务已成为应用程序间通信的事实标准，但传统上它们很冗长，并且需要生成代码才能正确设置通信。MVC 本身并未预包装任何 Web 服务框架。然而，通过使用 MVCContrib 中的几个对象并依赖 REST 风格的语法，我们可以发布甚至连 Pascal 都会引以为豪的 Web 服务。

我们将基于待办事项模型构建几个 Web 服务。你将看到如何为其他程序员暴露模型。我们将以普通旧 XML (POX) 形式返回待办事项列表，并暴露一个用于添加新模型的 Web 服务。当今企业开发工作的大部分涉及系统集成。像这样设置 Web 服务将使你更容易与其他应用程序集成。

当然，通信需要双向进行。我们还将学习如何与他人的 Web 服务进行通信。对于 GetOrganized，这意味着将待办事项作为博客条目发布到 Blogger 上。1

让我们先了解一下 Web 服务本身的背景，以及该技术在行业内的现状。

### 10.1 使用 SOAP 还是改用 REST？

Web 服务——通过 HTTP 的可编程接口——是 Web 应用程序相互通信的一种方式。Microsoft 于 1998 年引入了简单对象访问协议 (SOAP)，它迅速成为

![](img/320cd084e0bdaf97366e27906718bb67_199_0.png)

Figure 10.1: 发送 SOAP 消息需要额外处理。

使不同语言编写的应用程序能够相互通信的标准。

这个想法本身很好，但行业开始意识到 SOAP 笨重且难以使用（参见 Figure 10.1）。例如，使用 SOAP 编写 .NET ASMX Web 服务时，很难自动生成可与之协作的 Java 客户端。互操作性的承诺并未真正实现，因此创建了一种更简单的解决方案。

表述性状态转移 (REST) 被引入作为 Web 应用程序通信的更简单方式（参见下一页的 Figure 10.2）。REST 依赖于 HTTP 中内置的基本动词，如 GET、POST、DELETE 和 PUT，来描述正在执行的操作类型。此外，REST 依赖于命名良好的 URL 来描述正在操作的资源。ASP.NET MVC 默认使用 RESTful URL，例如

![](img/320cd084e0bdaf97366e27906718bb67_200_0.png)

Figure 10.2: REST 比 SOAP 更简单。

as http://localhost/Todo/Create 来创建新的待办事项。这与使用大量 XML 来描述同一事物的 SOAP 定义形成对比。

大多数 Web 服务供应商现在都在转向同时支持 SOAP 和 REST，但本章我们将专注于 REST，因为它更易于使用。Microsoft 标准 Web 服务包 Windows Communication Foundation (WCF) 现在同时支持 SOAP 和 REST。MVC 团队也正在努力在未来版本中实现与 WCF 的更好集成（参见下一页的 *Joe Asks...*）。

虽然 WCF 似乎是大多数 .NET 开发人员构建 Web 服务时最常见的选择，但我们在这里不会使用它。这主要是因为对于大多数实际场景来说，它不必要地复杂。就像 REST 比 SOAP 更简单一样，我们可以利用 MVC 中已有的内容来生成比 WCF 提供的更简单的服务。有关更多信息，MSDN 上有关于 WCF 的不错资源可供你入门。²

有了关于 RESTful Web 服务的背景知识，让我们深入创建第一个 Web 服务。

2. http://msdn.microsoft.com/en-us/netframework/aa663324.aspx

#### Joe 问道...

#### MVC REST 扩展怎么样？

此扩展依赖于用能够识别不同格式的 ControllerFactory 来替换现有的 ControllerFactory。现在采用还为时过早，但随着其成熟，值得关注。这种形式的某个版本很可能会进入 MVC 3.0。你可以在 CodePlex 上下载代码预览版。*

* http://aspnet.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=24471#DownloadId=79561

### 10.2 创建 Web 服务

要对 Web 服务进行测试驱动，需要我们创建第三个测试项目 Test.Integration，之所以这样命名，是因为我们要测试的类需要外部资源。在我们的例子中，我们将依赖于我们的 Web 项目和 Google 的 Blogger Web 服务都在运行。

创建 Web 服务是一个三步过程。首先，我们对服务进行身份验证。这类似于我们登录网站时所做的操作。其次，我们准备请求中的参数并发送它。最后，我们接收响应并将其转换为可用的对象。

让我们从第一步开始：身份验证。

#### 将表单身份验证与 HttpWebRequest 配合使用

生产 Web 服务通常通过 SSL 使用基本身份验证。这意味着每个请求都会随带发送用户名和密码。不幸的是，这意味着你提供给将使用你的服务的其他开发人员的凭据需要是 Windows 身份验证的一部分，在大多数情况下，这意味着需要在 Active Directory 中。

GetOrganized 与你将编写的许多应用程序一样，使用表单身份验证，我们在第 111 页的侧边栏中介绍过。这意味着系统用户存储在其他地方——或者在我们的例子中，存储在数据库中。绕过此问题的最简单方法是让你的 Web 服务消费者像其他人一样使用表单身份验证进行身份验证。

在 .NET 中发出 Web 请求时，我们使用 System.Net.HttpWebRequest 对象。在该对象上，我们设置完成我们所需的 URL 和参数


请求。连接成功后，它将返回一个 System.Net.HttpWebResponse，我们将使用它来提取接收到的数据。

首先，我们将创建一个名为 TodoWebServiceTest 的新测试夹具，用于处理本节的测试。第一个测试将验证身份验证是否正常工作：

```
[TestFixture]
public class TodoWebServiceTest
{
    [Test]
    public void Should_Authenticate_Against_Form()
    {
        HttpWebResponse response =
            WebServiceUtil.AuthenticateWithForms("jonathan", "password",
                "http://localhost:1901/Account/LogOn");

        Assert.AreEqual(1, response.Cookies.Count);
        Assert.AreEqual(".ASPXAUTH", response.Cookies[0].Name);
    }
}
```

在这里，我们创建一个 Web 请求，它将返回一个名为 WebServiceUtil 的新类的 HttpWebResponse。方法 AuthenticateWithForms() 接受用户名、密码以及 AccountController 的操作 LogOn() 的 URL。

如果身份验证成功，响应将恰好包含一个 Cookie。该 Cookie 将具有默认名称 .AUTH，并包含用于未来请求的身份验证令牌。您可以在 Web.config 文件的身份验证部分中更改 ASP.NET 为此 Cookie 赋予的名称，但就我们在此处的目的而言，默认名称即可。

为了使测试通过，我们需要在 Web 项目的新 Common 目录中创建 WebServiceUtil。

```
public class WebServiceUtil
{
    public static HttpWebResponse AuthenticateWithForms(string username,
        string password, string url)
    {
        string parameters = "__userName=" + username +
            "&__password=" + password + "&__rememberMe=true";

        return SendWebRequest(url, parameters,
            "application/x-www-form-urlencoded");
    }
}
```

```
public static HttpWebResponse SendWebRequest(string uri,
string parameters, string contentType, params Cookie[] cookies)
{
    var request = (HttpWebRequest) WebRequest.Create(uri);
    request.CookieContainer = new CookieContainer();
    if (cookies != null)
        cookies.ToList().ForEach(cookie =>
        request.CookieContainer.Add(cookie));

    request.AllowAutoRedirect = false;
    request.Method = "POST";
    request.ContentType = contentType;
    request.ContentLength = parameters.Length;

    using (var requestWriter = new StreamWriter(
        request.GetRequestStream(), System.Text.Encoding.ASCII))
    {
        requestWriter.Write(parameters);
    }

    return (HttpWebResponse) request.GetResponse();
}
```

在第 7 行，我们将传入的参数转换为 Web 服务将接受的查询字符串。然后我们指定请求的内容类型为 application/x-www-form-urlencoded。这会让服务知道这是一个表单请求。

对方法 SendWebRequest(string uri, string parameters, string contentType, params Cookie[] cookies) 的调用将创建 HttpWebRequest。新请求是通过 WebRequest 的静态方法 Create(string uri) 创建的。我们还在第 21 行构建了该方法以接受 Cookie。这样我们就可以重用此方法来进行身份验证请求。此外，它可用于 GET 和 POST 请求。我们在第 24 行将其硬编码为 POST，因为我们发送的所有请求都将接受此方法。

为了将参数写入请求流，我们在第 31 行使用 HttpWebRequest 的 GetRequestStream() 上的 StreamWriter。此示例将参数编码为 ASCII 格式。然后我们的方法通过调用 GetResponse() 方法返回一个 HttpWebResponse。

您需要启动 Web 浏览器，然后运行测试，测试现在将通过。或者，如果重新启动网站变得令人烦恼，您可以将网站本地部署到 Internet Information Services (IIS)。这在第 12.2 节“将网站本地部署到 IIS”中介绍，在第 256 页。

既然身份验证已正常工作，我们可以着手以 XML 形式获取 Todo 列表了。

#### 将模型列为 XML

在下一个测试中，我们需要创建两个请求：一个用于身份验证，另一个用于通过 Index() 操作调用 Todo 列表。目标是返回一个 XML 文档，而不是 Todo 的 HTML 表示。虽然这是作为测试编写的，但这段代码将与其他开发者（如果使用 .NET）访问此服务时使用的代码类似。

```
[Test]
public void Should_Get_List_Of_Todos_As_XML()
{
    var authenticateResponse =
        WebServiceUtil.AuthenticateWithForms("jonathan", "password",
            "http://localhost:1901/Account/LogOn");

    var responseWithXML =
        WebServiceUtil.SendWebRequest("http://localhost:1901/Todo/",
            string.Empty, "text/xml", authenticateResponse.Cookies[0]);

    var xmlReader = XmlReader.Create(
        responseWithXML.GetResponseStream());

    XDocument todoDoc = XDocument.Load(xmlReader);

    Assert.AreEqual("ArrayOfTodo", todoDoc.Root.Name.ToString());
    Assert.AreEqual("Todo",
        todoDoc.Root.Elements("Todo").First().Name.ToString());
    Assert.AreEqual("Title", todoDoc.Root.Elements("Todo").
        Elements("Title").First().Name.ToString());
    Assert.AreEqual("Id", todoDoc.Root.Elements("Todo").
        Elements("Id").First().Name.ToString());
}
```

首先，我们在第 6 行通过身份验证获取一个 Cookie。然后，一旦获得令牌，我们就可以将其传递给第 10 行的第二个请求。然后，我们必须将请求标头设置为 text/xml，以便我们的控制器操作意识到这是一个 Web 服务请求。

从这个请求中，我们期望一个 XML 文档，其根节点为 list-todo，并包含两个 todo 元素。每个元素都将有一个 title 和 id。

要从响应中获取此 XML，我们使用 XmlReader，它提供了一种简单的方法来解析我们要断言的元素。现在我们将使此测试通过：

```
Download webServices/todoController.cs

public ActionResult Index()
{
    ViewData["UserName"] = User.Identity.Name;

    ViewData.Model = repository.GetAll();

    if (Request.Headers["Content-Type"] == "text/xml")
        return new XmlResult(ViewData.Model);
    else
        return View();
}
```

我们在此操作中只做了很少的修改。我们只是添加一个检查，以查看 Request.Header["Content-Type"] 是否为 text/xml 类型。如果是，我们返回一个 XmlResult。这个类来自 MVC Contrib，并将自动将您的模型序列化为 XML。

您可以使用类似的模式将结果作为 JSON 返回。只需将 HTTP 的 accept 标头设置为 text/json，并在控制器操作中检查该标头即可。

因此，我们现在知道如何从 Web 服务返回 XML，但我们还需要向服务发送 XML。接下来，我们将把 XML 作为请求的一部分来创建一个 Todo。

#### 使用模型绑定在请求中发送 XML

一些开发者可能不习惯向您的 Web 服务发送参数查询字符串。这是因为如果您更改模型中任何成员的名称，就会破坏他们的代码。例如，如果我们将 todo 的 Title 属性更改为 Name，将迫使其他开发者修改他们的代码。破坏您自己的单元测试是可以接受的；通过更改接口来破坏他人的代码就是自找麻烦。

幸运的是，MVC 还有一个名为模型绑定的扩展点，它让我们能够创建程序员可以依赖的、不易变动的接口。

我们将为我们的 Todo 类创建一个自定义模型绑定器。我们将称其为 TopicXmlBinder。MVC 允许我们使用 ModelBinderAttribute 将模型绑定器应用于操作参数旁边。这将重写 DefaultModelBinder，后者将表单请求转换为模型。

这意味着我们可以安全地更改 Todo 模型，并使用此自定义绑定器类将其映射回 XML。让我们编写测试来驱动绑定器的代码：

下载 webservices/WebServiceTests.cs

```csharp
[Test]
public void Should_Send_Xml_To_Create_Todo()
{
    var xdoc = new XDocument(
        new XDeclaration("1.0", "utf-8", "yes"),
        new XElement("todo", new XElement("title", "foo")));

    string xml = xdoc.Declaration + xdoc.ToString(SaveOptions.None);

    var authRequest =
        WebServiceUtil.AuthenticateWithForms("jonathan", "password",
            "http://localhost:1901/Account/LogOn");

    var xmlRequest =
        WebServiceUtil.SendWebRequest(
            "http://localhost:1901/Todo/CreateWithXml",
            xml, "text/xml", authRequest.Cookies[0]);

    var xmlReader =
        XmlReader.Create(xmlRequest.GetResponseStream());
    XDocument todoDoc = XDocument.Load(xmlReader);

    Assert.AreEqual("Todo", todoDoc.Root.Name.ToString());
    Assert.AreEqual("foo",
        todoDoc.Root.Element(XName.Get("Title")).Value);
}
```

我们使用一个名为 XDocument 的新 LINQ 类，它比使用较旧的 Microsoft System.Xml 命名空间更容易构建 XML 文档。使用 XDocument，我们将构建一个格式正确的 Todo XML。为了同时发送 XML 声明和文档内容，我们在第 8 行将它们连接在一起。

与之前的测试类似，我们发出一个身份验证请求以获取 Cookie。

我们使用 RESTful 名称来表示我们正在使用 XML 进行创建，因此该操作称为 CreateWithXml()。但是，如果您发布的接口可能有多个版本，最好在 URL 中体现这一点。做到这一点的最简单方法是部署一个


为任何受支持版本的 Web 服务创建单独的网站。你将在第 12 章“构建与部署”（第 247 页）中了解更多关于创建自动化部署的内容。否则，当你对服务进行更改时，可能会破坏其他开发人员的代码。

最后，我们收到响应并使用 XmlReader 解析 XML。然后我们可以针对不同的元素进行断言，并验证信息是否正确。现在让我们让测试通过。

在 Models/Binders 目录中创建一个新的绑定器：

下载 webServices/todoXmlBinders

```
public class TodoXmlBinder : IModelBinder
{
    public object BindModel(ControllerContext controllerContext,
        ModelBindingContext bindingContext)
    {
        using (var reader = new StreamReader(
            controllerContext.RequestContext.
            HttpContext.Request.InputStream)
        {
            var rawXml = XmlReader.Create(reader);
            XDocument doc = XDocument.Load(rawXml);
            var todoTitle = doc.Root.Element(XName.Get("title")).Value;

            var todo = new Todo();
            todo.Title = todoTitle;

            return todo;
        }
    }
}
```

模型绑定器都实现 IModelBinder 接口。该接口公开了 BindModel() 方法，该方法同时包含 ControllerContext 和 ModelBindingContext。ControllerContext 让我们可以访问 HttpContext。我们使用它在第 8 行获取原始 InputStream。

从流中我们创建一个 XmlReader，它允许我们解析 XML 文档。在第 14 行，我们创建新的 Todo 并从请求中为其赋值。为了完成绑定，我们将 bindingContext.Model 设置为新的 Todo，并在第 16 行返回模型。

测试尚未通过，因为我们需要在控制器上创建新的操作：

下载 webServices/todoControllers

```
[Authorize]
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult CreateWithXml(
[ModelBinder(typeof(TodoXmlBinder))] Todo todo)
{
    Create(todo);
    return new XmlResult(todo);
}
```

该操作委托给现有的 Create() 来完成工作。由于模型绑定器已将 XML 映射到模型，这里没什么可做的。我们只需调用 XmlResult，以便将新创建的 Todo 的 XML 版本返回给提交请求的应用程序。测试现在已通过，我们可以休息一下。

现在我们有一个完全发布的 RESTful Web 服务了！以这种方式公开服务，不仅使我们能够与其他应用程序进行简单集成，还通过重用 Create() 操作应用了 DRY 原则。

既然我们已经学习了如何发布自己的 Web 服务，现在可以着手使用其他人的服务了。

### 10.3 发布到 Blogger

假设你要通过在 http://www.blogger.com/ 上创建帐户来开始写博客。Blogger 是一个免费网站，允许你将想法和观点发布给任何想要阅读的人。

写一篇像样的博客文章需要时间和精力。为 GetOrganized 添加一个将 Todo 转换为草稿博客文章的功能，可以在发布过程中节省宝贵的时间。

我们将演示如何使用 Blogger 完成此操作；然后你可以使用相同的知识与其他服务集成。对于 Blogger，这是一个两步过程，如下一页的图 10.3 所示。

Google 一直致力于让开发人员能够访问其服务。其 GData 接口允许对大多数服务（包括 Blogger）进行授权和发布。要访问其服务，我们首先需要使用 AuthSub 接口进行身份验证。3

![](img/320cd084e0bdaf97366e27906718bb67_208_0.png)

```
[TestFixture]
public class BloggerGatewayTest
{
```

3. http://code.google.com/apis/accounts/docs/AuthSub.html#AuthSubRequest

![](img/320cd084e0bdaf97366e27906718bb67_209_0.png)

图 10.3：首先进行身份验证，然后发布你的博客文章。

```
[Test]
public void Should_Authenticate_With_Blogger()
{
    var gateway = new BloggerGateway();
    var googleURL = gateway.AuthenticateURL("foo");

    Assert.AreEqual(
        "https://www.google.com/accounts/AuthSubRequest?" +
        "next=http://10.1.0.12:12901/Todo/BloggerAuthorized" +
        "?title=Foo&scope=" +
        "http://www.blogger.com/feeds/2580952471083668495/" +
        "posts/default", googleURL);
}
```

我们创建 BloggerGateway 的实例来封装与 Blogger 通信所需的逻辑。Google 的 Web 服务需要人工交互才能允许我们的网站访问其 Google 帐户（请参阅下一页的侧边栏）。因此，我们需要发送其他信息，例如 Todo 的文件，因为 Google 会将我们重定向到我们提供的 URL。

#### 桩 + Web 服务 = 更少的头疼

模拟框架的另一种有效用途是为你交互的 Web 服务创建桩。这样在本地开发时就不需要这些服务可用了。为此，只需在 Castle Windsor 中注册一个桩，而不是调用真实 Web 服务的类。

要验证所有这些都已发生，我们只需检查响应 URL 中是否存在 google，并检查我们的参数是否存在。让我们让这个测试通过：

下载 WebServices/BloggerGateway.cs

```
public class BloggerGateway
{
    const string ipAddressOfSite = "10.1.10.12";
    const long blogId = 2580952471083668495;

    public string AuthenticateURL(string todoTitle)
    {
        return string.Format(
            "https://www.google.com/accounts/AuthSubRequest" +
            "?next=http://[0]/Todo/BloggerAuthorized?title=[1]" +
            "&scope=http://www.blogger.com/feeds/[2]/posts/default"
            , ipAddressOfSite, todoTitle, blogId);
    }
}
```

我们将使用我的博客作为测试用例。4 让我们对我们网站的 IP 地址以及我们想要修改的博客的唯一标识符进行硬编码。我们还传入 Todo 的标题。Google 要求向其服务传递两个参数以进行授权。第一个是 next，它指示 Google 在授权成功后重定向到我们网站的 URL。在此示例中，我们将其设置为我们计算机的 IP 地址。接下来是 scope 参数，它指定我们正在请求信息的 Google 服务的 URL。在这里，我们想要填入我们想要访问的唯一博客地址。

同样，由于身份验证需要人工交互，如果不向 Google 注册我们的网站，我们就无法在此之后实现自动化。因此，目前我们将切换到手动测试来验证网关的其余部分。在用户输入其 Google 帐户凭据后，他们将被重定向到控制器的操作 `BloggerAuthorized()`。

在处理该控制器操作之前，我们首先需要将 `BloggerGateway` 注入构造函数：

下载 webServices/TodoController.cs

```
private readonly TodoRepository repository;
private readonly BloggerGateway gateway;

public TodoController(TodoRepository repository,
    BloggerGateway gateway)
{
    this.repository = repository;
    this.gateway = gateway;
}
```

这正是我们对 Repository 模式所做的；我们在构建对象时传入 `BloggerGateway`。这允许我们为测试目的模拟网关。构造函数修复后，我们现在可以处理 `BloggerAuthorized()` 操作了：

下载 webServices/TodoController.cs

```
public ActionResult BloggerAuthorized(string title, string token)
{
    var todo = repository.GetAll().Where(x => x.Title == title);
    gateway.PublishAsDraft(todo, token);

    return Redirect("http://jonathanmcracken.blogspot.com");
}
```

这是将由 Google 的 Web 服务调用的操作。它将包含由 Google 生成的唯一安全令牌，并且还包含我们的 Todo 标题。此时，我们被授权向 Google API 发出单个请求。

接下来，我们将使用存储库查找适当的模型，然后调用 `BloggerGateway` 的 `PublishAsDraft()` 方法。在成功发布后，我们还将把用户重定向到博客本身以开始撰写。在实际应用程序中，博客地址不会被硬编码。

控制器准备就绪后，我们需要完成网关代码：


```
Download webServices/BloggerGateway.cs

public void PublishAsDraft(Todo todo, string token)
{
    string xml = string.Format(
        @"<entry xmlns='http://www.w3.org/2005/Atom'>
        <title type='text'>{0}</title>
        <content type='xhtml'>
        <div xmlns='http://www.w3.org/1999/xhtml'>
        <content>
        </content>
        <app:control xmlns:app='http://purl.org/atom/app#'>
        <app:draft>yes</app:draft>
        </app:control>
        </entry>", todo.Title);

    string blogFeedUri = "http://www.blogger.com/feeds/" +
        blogId + "/posts/default";

    var response =
        WebServiceUtil.SendWebRequestWithAuthToken(blogFeedUri, xml,
            "application/atom+xml", token);

    if (response.StatusCode != HttpStatusCode.Created)
        throw new WebException(response.StatusCode.ToString());
}
```

将内容发布到 Google 服务与我们在上一节中为自己的服务构建 XML 文档的方式类似。在此情况下，Google 期望一个根元素为 entry 的 XML 文档。此 XML 的完整 Blogger 规范已在线上记录。⁵

5. http://code.google.com/apis/blogger/docs/2.0/developers_guide_protocol.html

为了让 XML 更易读，我们将其包含在格式化字符串中。我们用 Todo 的标题替换博客条目的标题。然后我们传入博客 feed 的唯一 URL，以及 Google 给我们的安全令牌。最后，我们会检查收到的响应是否为 CREATED（HTTP 201），否则我们会抛出一个 WebException，并附带 HttpStatusCode 以指示出了问题。

因为我们发送的是另一种 Web 请求，我们需要在 WebServiceUtil 上添加一个新方法，以便将我们从 Google 接收到的令牌随请求一起发送：

```
Download webServices/WebServiceUtil.cs

public static HttpWebResponse SendWebRequestWithAuthToken(
    string uri, string parameters, string contentType, string token,
    params Cookie[] cookies)
{
    HttpWebRequest request =
        CreateRequest(uri, cookies, contentType, parameters);
    if (token != null)
    {
        request.Headers.Add("Authorization",
            "AuthSub token=\"" + token + "\"");
        WriteResponse(parameters, request);
    }
    return (HttpWebResponse)request.GetResponse();
}
}
```

此处我们添加了几行代码，在第 8 行附加带有授权令牌的 HTTP 标头。我们还重构了该类以同时支持两种 Web 请求方法。在第 6 行，我们确保安全请求不对参数进行编码，因为 Google 的服务期望以 XML 格式接收内容。同样，在第 10 行，我们确保两个实用工具方法共享相同的逻辑来写入请求的输出。有关完整重构类，请查看可下载代码中的 GetOrganizedFinal。

既然我们的网关将发布草稿，我们需要将 View/To-do/Index.aspx 页面挂钩，以便用户可以将他们的 Todo 发布到博客：

```
public ActionResult PublishToBlogger(string title)
{
    Todo todo = repository.GetAll().Where(x => x.Title == title).First();
    return Redirect(gateway.AuthenticateURL(todo.Title));
}
```

此操作会调用 BloggerGateway 以与 Google 进行身份验证。我们获取包含标题和我们要发布到的博客的正确 URL。只需使用 Redirect() 将用户发送到身份验证页面即可（参见下一页的图 10.4）。

在该控制器运行之前，我们需要使用 Castle Windsor 容器为 BloggerGateway 添加定义。

![](img/320cd084e0bdaf97366e27906718bb67_214_0.png)

#### 图 10.4：Google 数据 AuthSub 的实际应用

```
Download webservices/Global.asax.cs

private void SetupWindsorContainer()
{
    IWindsorContainer container = new WindsorContainer();

    //register other components

    RegisterGateways(container);
}

private void RegisterGateways(IWindsorContainer container)
{
    container.AddComponentLifeStyle("BloggerGateway",
        typeof(BloggerGateway), LifestyleType.Transient);
}
```

由于我们只有一个网关，可以手动将其连接起来。因为网关具有一些状态（blogId 和 IPAddress），我们需要确保其生命周期为 Transient。

既然该组件已在 Castle Windsor 中注册，我们需要执行最后一步。我们将在 Index.aspx 视图的网格中添加另一列：

```
Download webservices/index.aspx
<%= Html.Grid(Model, Columns(column => {
    column.For(
        x => %>
        <%= Html.ActionLink("Blog it!", "PublishToBlogger",
            new { x.Title })
            .DoNotEncode();
    });
%>
//omitted rest of Grid
```

Grid 视图助手让我们轻松添加列。我们使用 ActionLink() 方法添加一个新链接，并确保传递 Todo 的标题。

至此，我们与 Blogger 的集成已完成。我们现在可以将普通的 Todo 发布为获奖博客文章的开篇！请记住，Google 需要能够访问您的 Web 服务器才能使此功能正常工作，因此请确保打开了适当的防火墙端口。

通过这些示例，您将了解一种公开自己的 Web 服务以及向其他 Web 服务发布内容的方法。无论您是在与 Google 等公共网站通信，还是与私有公司内部门户通信，您现在都知道如何与他人的 Web 服务对话，并让它们回复您。

#### 接下来

我们通过为模型发布自己的 Web 服务完成了 GetOrganized。我们还已成功集成了 Blogger 的公共 Web 服务。您会发现，发布和使用 RESTful Web 服务可以为您及需要与您集成的开发人员节省大量时间。

现在是时候为应用程序添加更多安全性、日志记录和错误处理了。

## 第四部分

### 安全性与部署

## 安全性、错误处理和日志记录

我们的 MVC 应用程序已接近可发布的阶段。在本部分中，我们将专注于有助于使应用程序万无一失的基本概念。部署应用程序，并频繁部署，是成功软件开发的关键之一。在第 12 章“构建与部署”（第 247 页）中，我们将学习如何自动设置此功能。我们还将学习如何在 MVC 应用程序中构建安全性、错误处理和日志记录。这将确保，正如本杰明·富兰克林所提醒我们的那样，我们能够修复或检测 Web 应用程序中的任何漏洞。

在编写代码时，我们通常专注于尽快推出最关键的功能。在截止日期和发布日期的压力下，我们有时会忽略系统中不那么明显的部分，通常称为非功能性需求。非功能性需求包括安全性、日志记录和错误处理等内容。在没有这些元素的情况下将代码投入生产，后果可能是灾难性的。

重要的是要与新功能同步处理非功能性需求。不要将这些留到项目结束；否则，您的代码中将到处都是安全漏洞和未处理的异常。此外，如果您在整个代码库中没有日志记录，当发生生产问题时，您对代码的可见性将非常低。

本章的重点是学习如何降低这种情况发生的风险。我们将了解如何通过防止脚本攻击来保护我们的应用程序。然后，我们将实施一些强大的错误处理解决方案来处理未处理的异常。最后，我们将设置一个日志框架，以帮助我们在发生生产问题时进行诊断。

### 11.1 应用其他安全措施

迄今为止，本书已介绍如何处理授权和身份验证（参见第 5.2 节“登录”，第 100 页）。虽然这些构成了安全性的基础，但保护网站不仅仅是登录和为用户分配角色。为了保护网站，我们还需要处理敏感信息的加密并修补安全漏洞。

虽然并不全面，因为 .NET 安全性本身就可以写一整本书，但接下来的几个部分将涵盖主要的漏洞领域以及如何使用 MVC 修复它们。我们将学习添加网站加密以及各种客户端脚本攻击。我们还将简要介绍如何实现自定义 ASP.NET Membership 提供程序，这能更好地控制用户信息和身份验证。

让我们先从使用 HTTPS 保护传输层开始。

#### 使用 SSL 加密流量

保护敏感信息的第一种方法是强制用户的浏览器使用安全套接层（SSL）。SSL 是一种通信协议，可加密 Web 服务器和浏览器之间的所有流量。这可以保护信息免受外部查看或篡改。您可以通过 Web 地址是以 https:// 而不是 http:// 开头来判断网站是否使用 SSL 来保护您的信息。这就是 SSL 通常被称为 HTTPS 的原因。

在 MVC 中，自动将用户切换到 HTTPS 非常简单。操作筛选器 RequireHttpsAttribute 可以完成这项工作。此筛选器会检测传入请求是否使用 SSL，如果没有，则强制启用 HTTPS 的重定向。

```
Download security/ErrorHandlingAndLogging/SecuredController.cs
public class SecuredController : Controller
{
    [RequireHttps]
    public ActionResult Secured()
    {
        return View();
    }
}
```





你可以将过滤器应用到控制器级别或单个操作上，就像我们在这里所做的那样。添加 SSL 会带来性能开销，因此请谨慎使用。大多数商业电子商务网站仅在登录和账户管理页面上使用 SSL，而网站的其余部分保持不安全。但是，如果您正在处理敏感信息，那么除了为整个网站使用 SSL 之外别无选择。

在本地测试此功能时，Visual Studio 自带的 Web 服务器不支持 SSL，因此您必须切换到 IIS 才能完成此操作。您可以在“项目属性”的“Web”选项卡中更改此设置。

此外，您还需要为自己的机器生成一个自签名 SSL 证书。具体做法取决于您使用的 IIS 版本。如果您使用的是随 Windows XP 提供的 IIS 5.1，最好的方法是下载 OpenSSL，并按照 Dylan Beattie 博客中详细介绍的步骤操作。如果您使用的是随 Windows 2003 提供的 IIS 6.0，那么使用 IIS 资源工具包是最简单的方法。您可以在 Jonathan Maltet 的网站上找到 IIS 6.0 的说明。如果您使用的是 Vista 或 Windows 7，那么您拥有 IIS 7 或 7.5，Scott Guthrie 的博客上有一个关于如何设置 SSL 证书的教程。

仅为安全页面添加 SSL 并非万能药。还有其他类型的攻击我们需要防范，跨站点脚本（XSS）就是其中之一。

#### 防止跨站点脚本攻击

最危险的攻击类型之一广为人知的是 XSS。它是将恶意客户端脚本注入到 Web 应用程序中，以危害或操纵其他用户。大多数 XSS 漏洞的发生是因为 Web 应用程序作者未能对显示给用户的 HTML 进行消毒处理。这会导致用户的浏览器中执行本不该执行的 JavaScript。

乍一看，XSS 漏洞似乎无害。如果您的网站不像社交网站那样发布其他用户可以查看的内容，这一点尤其明显。在这种情况下，有人将 JavaScript 提交回自己的浏览器又有什么关系呢，因为这只会危害发送者本人。然而，攻击者一直在使用钓鱼电子邮件来利用易受 XSS 攻击的网站，从而危害他人的信息。

- 1. http://www.diyaubt.net/docs/openssl_ssl_howto.html
- 2. http://www.visualwin.com/SSL/
- 3. http://weblogs.asp.net/scottgu/archive/2007/04/06/tip-trick-enabling-ssl-on-iis7-using-self-signed-certificates.aspx

例如，假设您收到来自自己喜欢的爱好网站的一封电子邮件。不幸的是，该网站存在 XSS 漏洞，且电子邮件中的链接还包含会访问所有热门银行网站并将您的会话信息发送给攻击者的脚本。如果您在点击钓鱼电子邮件链接前的十五分钟内登录过银行网站，那么您可能会面临他人完全访问您账户的风险！

当允许用户发布其他用户可以看到的信息时，XSS 攻击也是一个问题。对于这类攻击，不需要钓鱼电子邮件。用户仅仅访问一个页面就会面临注入脚本的威胁。例如，假设攻击者在留言板上发布一个类似的脚本，用于访问您的银行网站。另一位用户正在浏览留言帖子，偶然看到包含隐藏恶意脚本的消息。突然间，您就和电子邮件攻击处于同样的境地，因为您的浏览器会在您阅读该留言帖子时立即执行该脚本。

防止 XSS 攻击的最佳方法是对显示给用户的所有信息进行编码。在 MVC 中，我们可以使用 HTML 辅助方法 Encode()，它会抵消攻击者提交的任何脚本。

```
Download security/front/handling/AndLogging/Encode.html.aspx
<%= Html.Encode("<SCRIPT>alert(\"attacked!\")</SCRIPT>") %>
```

在这里，我们使用 Encode() 来使潜在的 XSS 攻击无害。该方法将引号和尖括号等特殊字符转换为 HTML 安全的表示形式。如果您加载以下代码的页面并查看源代码，它将如下所示：

```
&lt;SCRIPT&gt;alert(&quot;attacked!&quot;)&lt;/SCRIPT&gt;;
```

虽然这可能不太美观，但对用户的浏览器来说实际上是无害的。对显示给用户的所有信息进行编码是一种良好的做法。有关不同类型攻击的更多信息，公共黑客网站 4 包含数百种您可以针对自己的网站进行测试的攻击，以确保其安全。

- 4. http://ha.ckers.org/xss.html

随着 ASP.NET 4.0（随 Visual Studio 2010 一起提供）的发布，您还可以在视图中使用一种特殊语法：

```
<%: //do stuff here :%>
```

这些尖括号会自动对所有输出进行 HTML 编码，并且您还会注意到，如果使用 Visual Studio 2010，生成的视图模板默认会使用这些尖括号。

我们还需要担心的另一种攻击称为 *跨站点请求伪造*（CSRF）。

#### 防御跨站点请求伪造攻击

与依赖用户信任网站安全的 XSS 攻击不同，CSRF 攻击是由于网站代表未授权这些命令的可信用户接收命令而引起的。流行的攻击曾使用电子邮件方案，通过创建可点击的链接或伪装成图像标签的链接来访问人们的银行账户，这些链接会执行受害者从未打算执行的命令。

这些攻击依赖于身份验证 Cookie 处于活动状态，因此如果没有额外的措施，很难防范。

幸运的是，MVC 提供了一种防范此类伪造的方法。通过在视图中添加防伪令牌，并使用操作筛选器检查该令牌，您可以防止 CSRF 攻击。首先，将防伪令牌应用到将提交敏感命令或事务的页面：

```
Download security/ErrorHandlingAndLogging/WireMoney.aspx

1 <form action="Wire" method="post">
2
3 <%= Html.AntiForgeryToken() %>
4
5 Wire Money: <%= Html.TextBox("money") %>
6
7 <input type="submit" value="Wire" />
8 </form>
```

在第 3 行，我们使用 HTML 辅助方法 AntiForgeryToken() 在表单上生成一个隐藏字段。此外，它还会生成一个特定于下一个请求的 Cookie。下一步是在用户提交操作时检查该令牌：

```
Download security/ErrorHandlingAndLogging/MoneyController.cs

public class MoneyController : Controller
{
    [ValidateAntiForgeryToken]
    public ActionResult Wire(decimal money)
    {
        //transfer money
    }
}
```

我们将操作筛选器 ValidateAntiForgeryToken 应用到 Wire() 操作，以检查 Cookie 和隐藏字段的存在。如果不知道这个额外的令牌，电汇攻击将无法奏效，因为如果不存在该令牌，MVC 会抛出错误。

将此逻辑添加到所有视图和操作中似乎很麻烦，但目前这是确保关键事务受到保护的唯一方法。将来，MVC 团队正在研究将其集成到每个请求中的方法，但目前您应该考虑将其应用到攻击者可能针对的每个命令上。

关于安全的最后一点，我们还想了解如何通过涉及 ASP.NET 成员身份 API 来自定义身份验证和授权。

#### 自定义 ASP.NET 成员身份提供程序

回顾在第 100 页的第 5.2 节“登录”中，我们介绍了如何使用默认的 ASP.NET 成员身份提供程序。该提供程序使用存储过程来实现其所有功能。由于这与我们其余架构使用 NHibernate 的方式不同，因此用我们自己的提供程序替换它是合理的。

自定义成员身份 API 的另一个优势是，它能让您更好地控制与 Google 和 Microsoft 等第三方身份验证服务的集成（请参见下一页的侧边栏）。

实现自定义成员身份提供程序意味着继承 System.Web.MembershipProvider 类并重写其方法和属性。我们还需要实现 System.Web.RoleProvider 的角色提供程序。角色提供程序处理创建、删除和将用户添加到角色，而成员身份提供程序创建和管理用户帐户。

请参见第 179 页的第 8.4 节“创建和读取记录”，以回顾如何构建 UserRepository 类和 UserMap 类。完成后，您可以直接开始编写自己的 NHibernateMembershipProvider，它将把任何数据库工作委托给 UserRepository。




#### Facebook、Google 和 Microsoft Live 身份验证

要求访问您网站的用户创建新用户名和密码，是您常常强迫初次访问者经历的那些烦人步骤之一。幸运的是，一家名为 RPXNow 的软件公司正在为您简化这一过程。它允许您使用用户在 Google、Facebook 和 Microsoft Live 等主要提供商处已有的账户，在您的网站上注册新用户。最棒的是，RPXNow 免费提供此服务，如果您需要，还可获得商业支持。

要开始使用，请从 Google Code 下载开源的 rpxlib 项目。向您的 IoC 容器添加自定义提供程序只需几个简单步骤。很快，您就能让人们使用其 Facebook 账户进行注册。RPXNow 还支持 Google、Microsoft Live、Twitter、Yahoo、MySpaceID、OpenID、AOL、VeriSign 和 myOpenID。

- http://code.google.com/p/rpxlib/wiki/GettingStartedWithMVC

下载 security/ErrorHandlingAndLogging/NHibernateMembershipProvider.cs

```csharp
public class NHibernateMembershipProvider : MembershipProvider
{
    private UserRepository userRepository;

    public NHibernateMembershipProvider()
    {
        userRepository = new UserRepository();
    }

    public NHibernateMembershipProvider(UserRepository userRepository)
    {
        this.userRepository = userRepository;
    }

    public override MembershipUser CreateUser(
        string username, string password,
        string email, string passwordQuestion,
        string passwordAnswer, bool isApproved,
        Object providerUserKey,
        out MembershipCreateStatus status)
    {
        userRepository.Create(username, password, email);
        status = MembershipCreateStatus.Success;
    }
}
//omit rest of the implementation of the class
}
```

由于提供程序在 ASP.NET 生命周期中创建的时间远早于 Castle Windsor 容器存在的时间（第 9.2 节，在 Castle Windsor 中将您的对象视如皇室，第 193 页），我们需要自行添加 UserRepository。这意味着在编写 UserRepository 时，我们无法注入 NHibernate ISession，而是需要为每个方法调用手动从 HttpContext 中获取它。

出于测试目的，我们还支持一个带有 UserRepository 依赖注入的构造函数。提供程序中重写方法的实现委托给 UserRepository。

在实现 CreateUser() 等方法并处理密码等参数时，至关重要的是不要以明文存储此信息。存储密码的最佳方式是使用单向哈希。具体来说，我们将使用 System.Security.Cryptography 中的 SHA-256 算法。如果管理员或潜在入侵者访问您的数据库，该算法可防止他们获知密码。此外，添加所谓的盐值可进一步模糊加密后的密码。盐值是随机信息位，有助于进一步改进加密。例如，如果您对密码 foo 进行哈希处理，将得到 32 字节的数据。通过向密码添加盐值（如 salty），您现在将两个字符串一起哈希，从而得到完全不同的结果。加盐可通过进一步模糊数据库中密码来提高安全性，防止他人窥探。

如果您的应用程序不需要所有提供程序方法，则无需全部实现。但是，必须重写 ValidateUser(string userName, string password)，否则登录将无法工作。

对于 NHibernateRoleProvider，我们将遵循相同的模式，将操作委托给 RoleRepository。

```csharp
public class NHibernateRoleProvider : RoleProvider
{
    private RoleRepository roleRepository;

    public NHibernateRoleProvider()
    {
        roleRepository = new RoleRepository();
    }

    public NHibernateRoleProvider(RoleRepository roleRepository)
    {
        this.roleRepository = roleRepository;
    }

    public override void AddUsersToRoles(
        string[] usernames, string[] roleNames)
    {
        roleRepository.AddUsersToRoles(usernames, roleNames);
    }

    //omit rest of class implementation
}
```

该提供程序管理用户的角色。我们已实现 AddUsersToRoles()，它接受用户和角色列表作为参数。您还需要确保实现 GetRolesForUser(string userName)，以便填充用户的角色。

最后，您需要使用以下代码更改 Web.config 以包含提供程序：

```xml
<system.web>
    <membership defaultProvider="NHibernateMembershipProvider" >
    <providers>
    <clear/>
    <add
        name="NHibernateMembershipProvider"
        type="GetOrganized.Membership.NHibernateMembershipProvider"
        enablePasswordRetrieval="false"
        enablePasswordReset="false" />
    </providers>
</membership>
    <roleManager defaultProvider="NHibernateRoleProvider">
  <providers>
    <clear />
    <add
      name="NHibernateRoleProvider"
      type="GetOrganized.Membership.NHibernateRoleProvider"/>
  </providers>
</roleManager>
</system.web>
```

在第 2 行，我们指定成员身份的默认提供程序为 NHibernateMembershipProvider。定义该提供程序需要添加类的名称和完全限定命名空间。您也可以在此处打开或关闭提供程序的功能。由于我们只实现了最基本的功能，目前将关闭密码重置和检索功能。

在第 12 行，我们以类似方式定义角色提供程序。在两种情况下，我们都从 clear 元素开始，它会移除任何已安装的默认提供程序。

您的应用程序现在摆脱了存储过程，您可以随时开始添加第三方身份验证方案。

因此，您的应用程序现在非常安全。但是，仅仅实现了安全性并不意味着您就不会遇到生产问题。未处理的异常可能会破坏即使是最安全的网站。

### 11.2 使用操作筛选器处理错误

大多数时候，我们会尝试通过用 `try` 和 `catch` 块包围代码来捕获代码中发生的异常。并非所有代码都被这些块包围，因此未处理的异常会传递下去。MVC 提供了一个名为 HandleErrorAttribute 的实用操作筛选器，帮助我们捕获这些未处理的异常。通过捕获未处理的异常，您本质上是在 *处理* 它们，而不让系统用户以原始形式看到它们。当与有效的日志记录技术结合使用时，处理异常可让您在用户报告之前了解生产问题。

以下是将其应用于整个控制器的简单示例：

```csharp
[HandleError]
public class ErrorHandlingController : Controller
{
}
```

应用此操作筛选器将捕获此控制器中抛出的所有未处理异常。当控制器的某个操作抛出未处理异常时，此筛选器会将用户重定向到 /View/Shared/Error.aspx 视图。但是，如果您在控制器的视图文件夹中创建自己的 Error.aspx，则它将使用该文件。这样，您在需要时可以为控制器编写自定义错误页面。

#### 使用 MVC 处理自定义 HTTP 错误代码

还有其他错误是 *在 Web 应用程序之外* 生成的。例如，当您尝试访问不存在的页面或资源时，Web 服务器会生成 404 页面未找到错误。默认情况下，IIS 会将您发送到通用的页面未找到页面，但这可能会让用户感到困惑，因为它不符合您网站的样式。自定义处理此类 HTTP 错误的方式与设置有关，我们将使用 [HandleError] 操作筛选器，现在来逐步讲解。

要处理这些错误代码并启用 [HandleError] 操作筛选器，您需要在 Web.config 文件中启用一个设置：

下载 securityHandlingAndLogging/Web.Config

```xml
<system.web>
    <customErrors mode="On" />
</system.web>
```

通过启用自定义日志记录，HandleError 筛选器将开始工作。在修改 Web.config 文件的这一部分时，我们还可以根据 HTTP 状态错误代码将用户定向到特定的网页。

下载 securityHandlingAndLogging/Web.Config

```xml
<customErrors mode="On" defaultRedirect="DefaultErrorPage.html">
    <error statusCode="404" redirect="PageNotFound.html" />
    <error statusCode="500" redirect="InternalError.html" />
</customErrors>
```

例如，此处我们将所有 404 页面未找到错误发送到 Page-NotFound.html 页面。同样，如果请求出现内部服务器错误（即 500 错误），我们将浏览器重定向到 InternalError.html 页面。否则，将显示的默认页面是 DefaultErrorPage.html。有关 HTTP 状态代码的完整列表，请查看 Wikipedia。5

5. http://en.wikipedia.org/wiki/List_of_HTTP_status_codes




如果你希望由 MVC 生成错误页面以符合网站其余部分的样式，而不是之前的纯 HTML，你可以将 URL 更改为指向自定义 ErrorController。只需创建一个标准控制器，包含你希望支持的所有错误代码即可：

```
Download securityErrorHandlingAndLogging/ErrorControllers.cs
public class ErrorController : Controller
{
    public ActionResult Index()
    {
        return View();
    }
    public ActionResult PageNotFound()
    {
        Response.StatusCode = (int)HttpStatusCode.NotFound;
        return View();
    }
    public ActionResult InternalError()
    {
        Response.StatusCode = (int)HttpStatusCode.InternalServerError;
        return View();
    }
}
```

我们必须在每个操作中向响应指定返回代码，以便用户的浏览器能够识别返回的错误类型。此外，我们还需要在 /View/Error/ 目录中为每个操作创建视图，例如 /View/Error/NotFound.aspx。现在，我们不再使用 Web.config 中的 DefaultErrorPage.html、PageNotFound.html 和 InternalError.html 页面，而是像下面这样为 ErrorController 指定 URL 路由：

```
Download securityErrorHandlingAndLogging/Web.Config
<customErrors mode="On" defaultRedirect="~/Error/">
    <error statusCode="404" redirect="~/Error/PageNotFound"/>
    <error statusCode="500" redirect="~/Error/InternalError"/>
</customErrors>
```

我们抛出的大多数异常都不是 HTTP 状态码错误。例如，抛出 SqlException 时不会触发 500 错误。这时 MVC 的 [HandleError] 就会为我们捕获这些异常。你也可以将 [HandleError] 应用于单个操作：

```
Download securityErrorHandlingAndLogging/ErrorHandlingController.cs
[HandleError]
public ActionResult HandleError()
{
    throw new Exception();
}
```

示例操作 HandleError() 将始终抛出一个新的通用异常。然后它会将其重定向到共享错误视图。你还可以指定要捕获的异常类型以及要将其定向到的相应视图。

```
Download security/ErrorHandlingAndLogging/ErrorHandlingController.cs
[HandleError(ExceptionType = typeof(SqlException),
View = "DatabaseError")]
public ActionResult CallDatabase()
{
    throw new SqlException();
}
```

在此示例中，我们使用带有额外参数的 HandleError。我们希望捕获所有抛出的 SqlException，并将其重定向到视图 /Shared/DatabaseError.aspx。这将为用户提供更多有关出了什么问题的信息。例如，如果你正在与他人的 Web 服务集成，你可能希望让人们知道该服务当前不可用。

错误处理也可以在 Global.asax.cs 中以更通用的方式处理。这是通过在 Application_Error() 方法中捕获事件来完成的。以下是一个示例：

```
Download security/ErrorHandlingAndLogging/Global.asax.cs
protected void Application_Error()
{
    Exception error = Server.GetLastError();
    // log something using this exception
}
```

使用 Server 对象的 GetLastError() 方法，它会检索抛出的最后一个异常。有了可用的异常，下一步是将其记录下来，以便你能够看到用户遇到的错误。

### 11.3 使用日志查看出了什么问题

没有日志的错误处理就像没有镜片的眼镜框。没有它，你将永远无法在出现问题时了解应用程序的运行情况。

日志和监控有助于在被用户请求淹没之前报告生产问题和趋势。据说，只有 50% 的负面体验客户会实际报告问题，因此部署强大的日志记录将有助于解决这个问题。6

在本节中，我们将介绍日志记录的基础知识。我们将介绍两个用于 .NET 日志记录的开源日志框架，它们使写入错误日志变得容易。我们还将简要介绍 ASP.NET 提供的应用程序监控，以帮助你跟踪网站的整体健康状况。

#### .NET 中的日志记录

.NET 中存在许多日志框架，但由于 NHibernate 使用 Log4Net，并且它是支持最好的开源 .NET 日志框架之一，因此我们将使用它。只需将 Log4Net 的库下载到 Lib 文件夹，并将 log4net.dll 添加到项目引用中。7

#### 使用 Log4Net

Log4Net 可以根据你的需求采用简单或更复杂的配置。出于我们的目的，我们将使用基本配置。

Log4Net 有一个称为 appender 的概念，可以将其配置为将日志发布到不同的介质，例如电子邮件或 RSS。你可以添加 FileAppender 以将消息写入 Web 服务器的文件系统。添加 appender 要求你在 Web.config 文件中创建一个 Log4Net 配置节，或在 Web 应用程序启动时以编程方式添加它：

![](img/320cd084e0bdaf97366e27906718bb67_230_0.png)

```
public void Application_Start()
{
    // omitted code
    FileAppender appender = new FileAppender();
    appender.File = "GetOrganized.log";
    log4net.Config.BasicConfigurator.Configure(appender);
}
```

在这里，我们添加了 FileAppender 以及日志文件的名称 GetOrganized.log。使用 BasicConfigurator 简化了 Log4Net 的配置。随着日志记录需求变得更加复杂，最好还是使用单独的配置文件。

为了使所有控制器和仓库都能使用日志记录，我们需要将其添加到 Windsor 容器中。

- 6. http://www.newtoncomputing.com/zips/basicfacts.pdf
- 7. http://logging.apache.org/log4net/

#### 将 Log4Net 添加到 Windsor

回顾在第 9.2 节“使用 Castle Windsor 工厂方法检索会话”（第 196 页）中，我们使用了一个 Windsor 设施来为我们提供 NHibernate ISession 对象。在这里，我们将使用 Windsor 自带的 Log4Net 集成设施 Castle.Services.Logging.Log4NetIntegration.dll 来与 Log4Net 集成。该设施会将 Logger 注入到需要它们的类中，例如仓库和控制器。

首先，让我们创建一个示例控制器，它将接受一个 ILogger：

```
Download security/ErrorHandlingAndLogging/LoggingController.cs
public class LoggingController : Controller
{
    private ILogger logger;

    public LoggingController(ILogger logger)
    {
        this.logger = logger;
    }
}
```

该接口需要是 Logger，设施才能正确工作。注入 Log4Net 后，我们可以创建一个执行不同类型日志记录的操作：

```
Download security/ErrorHandlingAndLogging/LoggingController.cs
public ActionResult LoggingTest()
{
    logger.Debug("debugging");
    logger.Info("application started up");
    logger.Warn("something bad may happen");
    logger.Error("something bad happened");
    logger.Fatal("something really bad happened");
}
```

我们使用了可用的所有五个日志级别。这些消息的严重性和频率应作为在特定情况下使用哪个级别的指标。例如，如果服务器内存资源即将耗尽，你可能会选择记录 Fatal()。如果你要记录某人登录尝试失败，你可以改用 Info()。

根据你配置 Log4Net 的方式，消息将被定向到相应的目标。在我们的例子中，所有消息都将记录到文件 GetOrganized 中。但是，你可以让所有 Error() 和 Fatal() 日志通过电子邮件或发送到 Windows 事件日志。所有这些都可以通过更改 Log4Net 的配置来完成，而无需触碰我们的日志代码。

#### 记录所有未处理的错误

回顾我们在 Global.asax.cs 中的全能错误处理程序，我们现在有使用 Log4Net 记录它的方法：

```
Download securityErrorHandlingAndLogging/Global.asax.cs
protected void Application_Error()
{
    Exception error = Server.GetLastError();
    container.Get<ILogger>().Fatal(error);
}
```

首先，你需要将 WindsorContainer 移动到成员变量中，以便在此处引用它。之后，只需使用 Get() 获取 Logger 来执行日志记录。

或者，你可以使用一个名为 ELMAH 的更可插拔的选项来显示未处理的错误。

#### ELMAH：日志记录的替代方案

有一个名为 Error Logging Modules and Handlers (ELMAH) 的开源可插拔日志框架，它可以轻松与 ASP.NET 和 MVC 一起使用。ELMAH 成为如此好的替代方案的原因在于，它提供了一个用于查看消息的友好 Web 界面。另一个优势是，它能够在出错时包含内存中表单和会话数据的额外转储。最后，它开箱即用支持向 Twitter 和 RSS 发送通知。如果你需要 Twitter 或 RSS 支持，可能最好选择 ELMAH；否则，你可以继续使用更流行的 Log4Net。

下载并包含 DLL 引用后，你需要将以下代码添加到 Web.config 文件中进行设置：

```
Download securityErrorHandlingAndLogging/Web.Config
<sectionGroup name="elmah">
    <section name="security" requirePermission="false"
        type="Elmah.SecuritySectionHandler, Elmah" />
    <section name="errorLog" requirePermission="false"
        type="Elmah.ErrorLogSectionHandler, Elmah" />
    <section name="errorMail" requirePermission="false"
        type="Elmah.ErrorMailSectionHandler, Elmah" />
    <section name="errorFilter" requirePermission="false"
        type="Elmah.ErrorFilterSectionHandler, Elmah" />
</sectionGroup>
```

- 8. http://code.google.com/p/elmah/wiki/MVC





```xml
<elmah>
  <errorLog type="Elmah.XmlFileErrorLog, Elmah"
    logPath="~/App_Data" />
</elmah>
<system.web>
  <httpModules>
    <add verb="POST,GET,HEAD" path="elmah.axd"
      type="Elmah.ErrorLogPageFactory, Elmah" />
  </httpModules>
</system.web>
<location path="elmah.axd">
  <system.web>
    <authorization>
      <deny users="jonathan" />
    </authorization>
  </system.web>
</location>
```

第 13 行，我们将所有内容配置为 Web 应用程序 App_Data 目录下的一组 XML 文件。ELMAH 通过名为 HttpModules 的 ASP.NET 功能工作，该功能作为 ASP.NET 请求生命周期的一部分运行。我们在第 19 行将 ELMAH 模块添加到请求管道中。ELMAH 的好处是，您可以通过 Web 地址 http://yourapplication/elmah.axd 查看所有错误。

因为我们不希望任何人都能查看这些日志，所以在第 24 行添加了一个 Location 元素来保护 URL。

在涵盖基本日志记录后，我们接下来将深入探讨应用程序运行状况监控。这将完善我们对如何领先于生产问题的理解。

### 11.4 使用 ASP.NET 运行状况监控检查脉搏

运行状况监控与日志记录略有不同，因为它指的是应用程序的整体可用性。此定义可能因您实现日志记录的方式而异。例如，如果您最终在代码中创建日志事件来每五分钟检查一次数据库连接是否正常，那么您就是使用日志框架实现了自己的运行状况监控。这不一定是一件坏事，但已经有独立的框架和产品可以完成同样的工作。您可以将应用程序运行状况监控视为心率监视器，不断显示应用程序运行情况的数据。监控网站是否正常运行非常重要，以便在网站宕机时能够快速响应。

ASP.NET 内置了运行状况监控解决方案，涵盖启动和关闭等特定事件。监控这类事件很有用，因为在支持应用程序时，了解有多少台服务器可用非常重要。与日志记录框架类似，监控也可以配置为发送到多种不同的来源。ASP.NET 应用程序运行状况监控的好处在于，只需一行代码即可配置：

```
Download security/cr0HandlingAndLogging/Web.Config
```

```
<system.web>
  <healthMonitoring Enabled="true" />
</system.web>
```

在 Web.config 文件中，添加运行状况监控配置节。默认情况下，这会将 ASP.NET 错误定向到 Windows 事件日志。它还可以设置为发送电子邮件通知或写入数据库。如果您想将这些事件发送到其他来源（例如 Twitter），则始终可以实现自己的 System.Web.Management.WebEventProvider。

#### 接下来

我们已经学习了如何为应用程序应用额外的安全性并防范恶意用户。我们还学习了如何设置更强大的错误处理和日志记录，以便更轻松地监控我们的应用程序。

我们已经从头到尾构建了 ASP.NET MVC 应用程序。只剩下一件事要做：将其部署到生产环境。

## 第 12 章

## 构建与部署

将软件投入生产是最常见的故障点。至少这是 Roy Singham 在其文章《解决商业软件最后一英里》中提出的观点，该文章出自《ThoughtWorks 文集》[Tho08]。Singham 认为，降低这种失败风险的唯一方法是培养持续部署的纪律。这正是我们在本章中要着手做的事情——培养频繁部署 ASP.NET MVC 应用程序的纪律。

在本章中，我们将学习如何自动化部署流程。首先，我们将创建一个可在所有机器上移植的自动化构建。接下来，我们将扩展该构建以远程管理部署到其他服务器。

### 12.1 自动化构建

考虑一下您的日常开发活动。您编写一个测试，观察它失败，使测试通过，然后将代码检入版本控制。在每个步骤中，您都需要编译代码。您还会发现自己正在部署到本地 Web 服务器，以模拟更接近生产的环境。您可能还会通过运行报告来检查应用程序的代码覆盖率。

手动完成所有这些工作很快就会变得乏味。此外，当流程中的步骤被遗忘或执行不当时，也可能会出现错误。我们都遇到过这种情况：明明认为已经修复了 bug，但它却出现在客户的机器上。那时，我们会找一个毫无用处的借口：“但它在我机器上能运行。”

修复这类问题需要一种称为构建自动化的方法。它是将这些任务委派给不介意重复的东西的一种方式：您的计算机。Mike Clark 在《Pragmatic Project Automation》[Cla04] 中解释说，有效的自动化构建应具备 CRISP 特性：完整性、可重复性、信息性、可调度性和可移植性。

完整的构建包含部署软件所需的所有内容列表。可重复性意味着构建可以在另一台机器上重现，通常与版本控制配合使用。信息性构建会将相关信息（例如测试是否失败）广播到多种格式，如控制台和 XML。如果您安排频繁部署，这会使系统更可靠。要调度构建，它需要既完整又可重复。完整的构建从空白状态开始，然后编译和部署代码。可重复的构建依赖于完整性；否则，您将无法重复该过程。最后，如果构建是可移植的，它可以在不同的机器上运行。在本章中，我们将专注于创建一个涵盖所有这些标准（版本控制除外）的构建（参见当前页面的侧边栏）。

幸运的是，有很多工具可以帮助 .NET 中的构建自动化，例如 NAnt、MSBuild，以及最近的 Psake（它使用 PowerShell）。还有其他工具，例如持续集成服务器，我们不会在此介绍，但它们可以增强您的自动化（参见下一页的侧边栏）。我们将使用 MSBuild

#### 版本控制与自动化构建

将版本控制添加到自动化构建中有助于确保为正确的环境拥有正确的版本。大多数构建系统都可以配置为与版本控制系统交互。常见任务包括使用版本号自动标记成功的构建，或检索并构建特定版本的应用程序。

使您的构建具备版本控制感知能力，有助于让团队就需要将什么提升到哪个环境达成一致，并减少人为错误的风险。有关将 MSBuild 与常见版本控制系统（如 Team System 和 Subversion）集成的更多信息，您可以阅读有关 Tigris MSBuild 任务的内容。*

* http://msbuildtasks.tigris.org

#### 持续集成

拥有自动化构建的另一个优势是，它让您可以利用持续集成（CI）服务器。这些服务器会在每次检入版本控制后运行您的构建。最流行的 CI 服务器之一是 Cruise Control .NET*。我们不会在此介绍 CI，但一旦您有了自动化构建，这将是一个相当简单（且有回报）的过程。您可以通过阅读 Martin Fowler 关于 CI 的博客文章来了解更多信息。†

* http://sourceforge.net/projects/ccnet/

† http://martinfowler.com/articles/continuousIntegration.html

因为它随 .NET Framework 的其余部分一起提供，并且已经在本地和生产机器上安装。

### 12.2 使用 MSBuild 自动化构建

介绍 MSBuild 的最简单方法是针对 Visual Studio 项目文件使用它。所有 Visual Studio 项目文件（.sln、.proj 或 .targets）都是 MSBuild 文件。针对 GetOrganized 解决方案文件执行 MSBuild 将编译整个项目，如下所示：

```
C:\Development\GetOrganized>
C:\Windows\Microsoft.NET\Framework\v3.5\MSBuild.exe GetOrganized.sln
...
compilation output omitted
...
Build succeeded.
0 Error(s)

Time Elapsed 00:00:36.51
```

每个 .NET Framework 版本的 Windows\Microsoft.NET\Framework\vX.X 下都有一个 MSBuild.exe 副本。要运行 MSBuild，我们将构建文件作为参数传递给它。MSBuild 将执行默认指令（称为目标），在此情况下，目标是编译整个解决方案。

构建输出相当详细，此处已截断以节省篇幅。它会告知您编译器警告或错误以及执行整个构建所需的时间。





让我们先创建自己的构建文件。首先，我们将让构建文件编译解决方案。这与 GetOrganized.sln 文件已经做的事情相同，但这将作为了解 MSBuild 和构建文件工作原理的入门。MSBuild 文件的文件名将是 Build.msbuild，我们将把它放在解决方案的根目录中，与解决方案文件 GetOrganized.sln 放在一起。

```
<Project DefaultTargets="All"
         xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
<Target Name="All" DependsOnTargets="Compile" />
<Target Name="Compile" >
</Target>
</Project>
```

这是我们第一次看到 MSBuild 文件。构建文件是以 Project 为根节点的 XML。还需要引用 XML 命名空间，如第 2 行所示。还需要定义一个默认目标，我们将其定义为 All。目标定义构建过程中的阶段。构建文件有许多目标，例如 Compile、Clean、Documentation 和 Deploy。

我们的第一个目标 All 定义在第 4 行。这个目标完全为空，但使用了 DependsOnTargets 属性，该属性指示 MSBuild 在运行前调用这些目标。该属性用于将目标链接在一起。在此示例中，我们将 Compile 作为默认构建过程的第一步。

目标由单个任务组成。任务执行某种工作，例如复制文件、连接到远程计算机或编译源代码。在第 7 行，我们添加 Compile 目标。我们暂时将其留空，但下一步是添加编译任务。

```
<Target Name="Compile" >
    <MSBuild Projects="GetOrganized.sln" Targets="Build" />
</Target>
```

在这里，我们在第 2 行使用 MSBuild 任务来编译解决方案。这个任务执行的操作与我们在命令行中针对 GetOrganized.sln 解决方案文件运行 MSBuild 时所做的相同。

现在让我们针对构建文件执行：

```
C:\Development\GetOrganized>
C:\Windows\Microsoft.NET\Framework\v3.5\MSBuild.exe
Build.msbuild /t:Compile
...
compilation output omitted
...
Build succeeded.
0 Error(s)
Time Elapsed 00:00:30.43
```

MSBuild 现在正在执行所有编译工作。我们传入了一个名为 /t:Compile 的可选参数，指示 MSBuild 仅执行该目标。由于我们在构建文件中指定了默认目标 All，在此示例中这是多余的。但是，了解如何专门调用构建目标非常重要。这是因为随着项目的增长，每个目标的运行时间都会变长。如果可以通过仅调用所需的特定目标来跳过目标，您将节省时间。接下来，我们需要将数据库添加到构建中。

#### 以增量方式部署数据库

将数据库设置为架构的最新版本是构建中值得自动化的事情。它可以节省手动重新创建数据库以反映当前代码库的工作。

有几种方法可以做到这一点。您可以使用 dbDeploy.NET 等工具生成 SQL 脚本并将其存储在 DatabaseDeployScripts 等特定文件夹中（参见第 253 页的侧边栏）。然而，目前的趋势是使用 C# 等现代语言而不是 SQL 来构建数据库迁移。这种方法之所以流行，是因为它利用面向对象语言的特性来减少重复并使迁移更易于阅读。我们将使用这种方法。为了帮助构建 C# 迁移，我们将使用 Migrator.NET，这是一个开源的数据库迁移框架。

要开始使用，您需要下载 DLL（Migrator.Framework.dll、Migrator.Providers.dll、Migrator.dll 和 Migrator.MSBuild.dll）并将它们放在 Lib 文件夹中。还有一个 Migrator.Targets 文件需要复制到 Lib 文件夹中以供 MSBuild 任务使用。接下来，在 Web 项目中添加对 Migrator.Framework.dll 的引用，您就可以创建第一个迁移文件了。为了保持代码井井有条，最好在项目中创建一个名为 Migrations 的单独文件夹。
- http://code.google.com/p/migratordotnet/

为了演示迁移的工作原理，我们将添加一个添加 Todo 和 Topic 表的迁移：

```
[Download BuildAndDeploy/AddTopicAndTodoTables.cs]
Line 1
[Migration(20100101081010)]
public class AddTopicAndTodoTables : Migration
{
    public override void Up()
    {
        Database.AddTable("Topic",
            new Column("Id", DbType.Int32, ColumnProperty.PrimaryKey),
            new Column("Name", DbType.String, 100),
            new Column("ColorHtml", DbType.String, 255)
        );

        Database.AddTable("Todo",
            new Column("Id", DbType.Int32, ColumnProperty.PrimaryKey),
            new Column("Title", DbType.String, 25),
            new Column("Outcome", DbType.String, 100),
            new Column("Complete", DbType.Boolean),
            new Column("Topic_Id", DbType.Int32)
        );

        Database.AddForeignKey("FK_Todo_Topic",
            "Todo", "Topic_Id", "Topic", "Id");
    }

    public override void Down()
    {
        Database.RemoveForeignKey("Todo", "FK_Todo_Topic");
        Database.RemoveTable("Todo");
        Database.RemoveTable("Topic");
    }
}
```

所有迁移类都有两个共同点。首先，它们都继承 Migration 类，这强制类重写 Up() 和 Down() 方法。迁移类还具有 [Migration] 属性，该属性表示迁移所属的序列。这可以通过从 1 开始并为每个迁移递增来完成；但是，更好的做法是使用时间戳。这可以确保在多个开发人员同时编写迁移时保持唯一性。

#### 另一种选择：dbDeploy.NET

dbDeploy.NET 获取 SQL 脚本并按顺序针对数据库运行它们，以将其更新到当前版本。使用 NHibernate 的 SchemaUpdate 对象生成 SQL 脚本是生成增量脚本的一种方法。或者，它们可以手动创建。

使用 dbDeploy.NET 可以避免编写类来执行迁移。然而，这在开发人员中越来越不受欢迎。现代开发工作正在将更多时间投入到 C# 等面向对象语言，而不是 SQL。

Up() 方法是升级数据库的数据库逻辑。其补充方法是 Down() 方法，它将数据库降级到以前的版本。两种方法都使用关键对象 Database 来针对数据库执行操作。

在 Up() 中，我们从第 6 行开始添加表。这个 AddTable() 接受多个 Column 对象，它们代表数据库表中的列。我们先添加 Topic 表，然后再添加 Todo 表，因为其中一个列引用了 Topic。在第 17 行，我们添加这个列，它被称为外键。外键是引用另一个表中列出的信息的一种方式。为了强制执行外键的完整性，我们在第 21 行向数据库添加一个约束。这个约束确保 Todo 表中的行引用有效的 TopicId。

说到 Down() 方法，我们按相反的顺序删除内容。我们从第 26 行开始删除外键约束。我们在开始删除表之前这样做，因为如果不先删除外键约束，数据库会报错。接下来，我们使用 RemoveTable(string nameOfTable) 方法删除两个表。

两种方法都实现后，此迁移就完成了。如您所见，阅读迁移比深入 SQL 查看表的作用要容易得多。它们也是可逆的，如果需要降级数据库，这很有用。

让我们针对数据库运行迁移。

#### 使用 Migrator.NET 任务

Migrator 有一个 MSBuild 任务可以为我们执行迁移。因此，让我们在构建文件中创建一个新目标，将数据库升级到最新版本：

```
<UsingTask AssemblyFile="lib\Migrator.MSBuild.dll"
TaskName="Migrator.MSBuild.Migrate" />
...omit other targets...
<Target Name="Migrate" DependsOnTargets="Compile">
    <Migrate Provider="SqlServer"
        Connectionstring="Database=GetOrganized;Data Source=localhost;
        User Id=User;Password=password;"
        Migrations="GetOrganized\bin\GetOrganized.dll"/>
</Target>
```

要在构建中包含其他 MSBuild 文件，请使用 UsingTask 元素。在第 2 行，我们在 lib 目录中包含 Migrator.NET DLL。这启用了 migrate 任务，我们在第 7 行使用它。该任务将数据库的 Connectionstring 作为其属性之一。此外，您需要为数据库类型指定 Provider。最后，您需要使用 Migrations 属性提供包含迁移的程序集。

执行此目标将把数据库升级到最新版本。有了最新的数据库，我们现在可以针对它运行持久性测试和单元测试。

#### 将单元测试添加到构建中

将测试作为构建的一部分是持续集成的重要步骤。它还使在签入代码之前运行完整的测试套件变得更加容易。由于 MSBuild 没有运行 NUnit 测试的任务，我们需要从其他地方获取。

如前一节所示，我们可以使用自定义任务扩展 MSBuild。Tigris 是一个开源联盟，提供了一个带有 85 多个有用任务的 MSBuild 项目扩展，其中包括一个 NUnit 任务。要在构建文件中使用它，您需要从 Tigris 下载 MSBuild 任务。有两个文件需要添加到解决方案的 lib 文件夹中，即 MSBuild.Community.Tasks.dll 和
- http://msbuildtasks.tigris.org/





MSBuild.Community.Tasks.Targets。后者是一个导入所有自定义任务的 MSBuild 文件。

NUnit 任务使用 nunit-console.exe。我们在第 2.2 节“观看测试失败”（第 39 页）中介绍了如何使用此命令行实用程序。要使此 MSBuild 任务正常工作，您还需要从 NUnit 将以下文件添加到 Lib 文件夹：nunit-console.exe、nunit.core.dll、nunit-console-runner.dll、nunit.util.dll 和 nunit.core.interfaces.dll。

准备好这些文件后，我们可以在构建文件中引用自定义任务：

```
Download BuildAndDeploy.Build.msbuild

<PropertyGroup>
  <MSBuildCommunityTasksPath>..\MSBuildCommunityTasksPath</MSBuildCommunityTasksPath>
</PropertyGroup>
<Import Project="Lib\MSBuild.Community.Tasks.Targets" />
```

这里我们使用 import 元素来引用 MSBuild.Community.Tasks.Targets 以获取其他任务。我们还必须添加一个属性，将这些目标任务指向正确的目录。此处指定的目录是 .，因为我们要导入的文件 MSBuild.Community.Tasks.Targets 与所有社区任务 DLL 和 NUnit 二进制文件位于同一目录中。现在我们将添加 NUnit 目标和任务。

```
Download BuildAndDeploy.Build.msbuild

<Target Name="Test" DependsOnTargets="Compile;Migrate">
  <NUnit Assemblies="Test.Unit\bin\Debug\Test.Unit.dll;
    Test.Persistence\bin\Debug\Test.Persistence.dll"
    ToolPath="lib" />
</Target>
```

NUnit 任务接受包含单元测试的程序集。在此示例中，我们使用两个项目，并用分号将它们分隔开。这将运行所有 NUnit 测试并将结果输出到屏幕。此任务还有其他选项，可让您将结果作为 XML 输出，这对于持续集成服务器报告很有用。请注意，我们需要添加 ToolPath 属性，将任务指向包含 nunit-console.exe 和其他 NUnit 文件的 lib 目录。

数据库迁移和测试都已就绪，是时候将网站部署到本地 IIS，以便将其更接近生产环境了。

#### 将网站本地部署到 IIS

网站已编译、测试，数据库也已就绪，是时候将其部署到 IIS 了。部署到 IIS 而不是 Visual Studio Cassini Web 服务器非常重要，因为生产环境将使用 IIS。

我们已经安装了 Tigris 社区 MSBuild 任务，其中包含我们需要的所有任务。让我们将这些任务添加到部署目标中：

```
<Target Name="LocalDeploy" DependsOnTargets="Compile;Migrate">
  <PropertyGroup>
    <VirtualDirectory>C:\inetpub\GetOrganized</VirtualDirectory>
    <VirtualDirectoryName>GetOrganized</VirtualDirectoryName>
  </PropertyGroup>
  <WebDirectoryDelete VirtualDirectoryName="$(VirtualDirectoryName)"
    ContinueOnError="true" />
  <RemoveDir Directories="$(VirtualDirectory)" />
  <ItemGroup>
    <WebFiles Include="GetOrganized\*.*" Exclude="*.svn\*.*" />
  </ItemGroup>
  <Copy SourceFiles="@(WebFiles)"
    DestinationFolder="$(VirtualDirectory)\%(RecursiveDir)" />
  <WebDirectoryCreate VirtualDirectoryName="$(VirtualDirectoryName)"
    VirtualDirectoryPhysicalPath="$(VirtualDirectory)" />
</Target>
```

这里我们使用 PropertyGroup 元素定义几个属性。属性类似于成员变量。我们首先创建的是 VirtualDirectory，它是网站所在的物理目录。VirtualDirectoryName 是我们通过 IIS 访问的虚拟目录的名称。在此示例中，我们将访问 URL http://localhost/GetOrganized。

目标应当可重复执行，因此我们需要先删除网站（如果存在）。在第 9 行，我们使用 WebDirectoryDelete 任务。我们还使用 RemoveDir 任务删除物理目录的内容。我们还将 ContinueOnError 属性设置为 true，因为第一次运行此任务时，没有目录可删除，我们不希望它在其余任务中失败。

最后，我们在第 15 行使用 Copy 任务将新网站移动过去。这也会重新创建目录结构。我们需要添加一个带有通配符 **/* 的 ItemGroup，以递归复制所有文件。我们还希望排除特殊文件，例如源代码控制文件（在此示例中为 Subversion），方法是将 *.svn* 添加到 Exclude 属性中。这在复制命令中引用为 @(WebFiles)。请注意对 Copy 任务使用 %(RecursiveDir)。这会让 Copy 任务知道您希望保留从中复制的源目录结构。然后我们使用 WebDirectoryCreate 任务来构建虚拟目录。

这会将网站本地部署。但是，您可能会收到错误消息“用户‘(MACHINE NAME)\ASPNET’登录失败”，因为某些 IIS 版本会尝试以用户 ASPNET 运行，而该用户无权访问数据库。要纠正此问题，请通过 SQL Server Management Studio 将 ASPNET 添加为数据库用户。只需在“用户映射”选项卡下添加 db_owner 即可。

现在我们将完善 All 目标，以完成迄今为止创建的所有目标：

```
Download BuildAndDeploy\Build.msbuild
<Target Name="All"
        DependsOnTargets="Compile;Migrate;Test;LocalDeploy" />
```

按此顺序指定默认目标，使我们可以在不指定任何参数的情况下调用 MSBuild。重要的是要注意，我们会在运行测试之前迁移数据库。这是因为我们要确保数据库处于持久性测试所需的正确状态。

为了更轻松地运行命令行构建，您可能会发现将 MSBuild 包装在 bat 文件中很有用。例如，您可以有一个名为 build.bat 的文件，内容如下：

```
Download BuildAndDeploy\build.bat
C:\Windows\Microsoft.NET\Framework\v3.5\MSBuild.exe Build.msbuild /t:%1
```

这样，您可以避免输入 MSBuild 和构建文件本身的路径。%1 是批处理文件中传递给 build.bat 的第一个参数的表示法。这样，您可以传递任何要运行的目标，例如 Deploy，如果您不想运行完整的测试套件。

既然我们已经有了一个功能齐全的构建文件，那么根据您使用的 IIS 版本，使部署正常工作会有一些细微差别。接下来的几个部分将介绍每个 Windows 操作系统版本及其对应的 IIS 版本。

#### Microsoft Web 部署工具

此工具是将网站部署到多个服务器的另一种方式。它可从 Microsoft 网站或使用 Web 平台安装程序下载。* 虽然它无法通过 MSBuild 自动化，但它确实使过程比通过命令提示符手动操作更简单。此工具的一个有用之处是，1.1 版支持针对远程数据库运行 SQL 脚本。

- 4. http://www.iis.net/expand/WebDeploymentTool

#### Windows XP Pro 上的 IIS 5.1

如果您使用 IIS 5.1，则需要在 IIS 中添加通配符映射。这将确保 URL 被 aspnet_isapi.dll ISAPI 筛选器捕获。要添加映射，您需要打开 IIS 控制面板。接下来，右键单击“默认网站”，然后单击“配置”按钮。在新窗口打开后，单击“添加新映射”按钮。将扩展名设置为 .*，并将可执行文件设置为 aspnet_isapi.dll，该文件通常安装在 C:\Windows\Microsoft.NET\Framework\v2.0.50727。不要勾选“验证文件是否存在”复选框，因为 MVC 的 URL 不引用物理文件。

#### Windows Server 2003 或 XP Pro x64 上的 IIS 6.0

您也可以为 IIS 6.0 使用通配符执行相同操作，但对于生产环境，这会带来性能损失。基本上，所有请求（包括图像、CSS 和 JavaScript 文件）都将通过 ASP.NET 筛选器进行处理。Steve Sanderson 改进了一种使用 Helicon 重写引擎的流程。3

安装此重写器后，4 您需要添加重写规则。此规则将向大多数请求添加 .aspx 扩展名，以便 aspnet_isapi.dll 可以捕获它们。以下是重写规则：

```
Download BuildAndDeploy.html
1 # Add extensions to this rule to avoid them being processed by ASP.NET
2 RewriteRule ^(.*).(css|gif|png|jpeg|jpg|js|zip) $1.$2 [I,L]
3
```

- 3. http://blog.codeville.net/2008/07/04/options-for-deploying-aspnet-mvc-to-iis-6/

- 4. http://www.isapirewrite.com/





#### 将 URL 前缀为 “rewritten.aspx/”，以便 ASP.NET 处理它们
RewriteRule (.*/) /rewritten.aspx/$1 [I]

在第2行，我们排除所有不希望由ASP.NET处理的文件。
我们已列出CSS、图像文件和ZIP文件。对于其他所有请求，我们
希望在第5行追加.aspx。

在请求被处理之前，我们将一些逻辑添加到Global.asax.cs中的Application_BeginRequest()，以从URL中剥离.aspx。

```
protected void Application_BeginRequest(Object sender, EventArgs e)
{
    if (app != null)
    {
        AppRelativeCurrentExecutionFilePath == "~/rewritten.aspx"
        app.Context.RewritePath(
            app.Request.Url.PathAndQuery.Replace("/rewritten.aspx", "")
        );
    }
}
```

该代码检查Request.AppRelativeCurrentExecutionFilePath中的rewritten.aspx文件，并使用String.Replace()将其删除。
现在，IIS 6.0可以在没有性能限制的情况下与ASP.NET MVC一起工作了。

#### Windows Server 2008 R2、Windows 7 和 Vista 上的 IIS 7.0 或 7.5

这是所有配置中最简单的一个。运行“打开或关闭Windows功能”程序，并确保已选择ASP.NET、ISAPI扩展和ISAPI筛选器。你只需要确保网站的应用程序池选项设置为集成模式，然后就完成了！

在完成所有本地部署步骤后，我们可以利用所有这些自动化并开始生产部署。

### 12.3 部署到生产环境

将代码部署到生产环境涉及几个步骤。首先，我们需要通过FTP上传网站，然后将网站部署到IIS。有多种方法可以做到这一点（参见上一页的侧边栏），但我们将设置自动化部署。通过自动化这些步骤，我们将避免为每次部署手动执行此操作。这将使部署变得更加愉快。

#### 使用 FTP 上传网站

远程文件上传可以通过Tigris社区任务中的FTP任务完成。为了更轻松地上传整个解决方案，我们还将文件压缩成zip文件。

```
Download BuildAndDeploy.Build.msbuild

<Target Name="Ftp" DependsOnTargets="Compile">

<ItemGroup>
<WebFiles Include="GetOrganized\*.*.*" />
</ItemGroup>

<Zip Files="@(WebFiles)" ZipFileName="GetOrganized.zip" />
<FtpUpload LocalFile="GetOrganized.zip"
RemoteUri="ftp://localhost/" RemoteFiles="GetOrganized.zip" />
</Target>
```

Zip任务接受要压缩的文件列表或匹配文件的模式。它还指定ZipFileName作为要创建的存档名称。创建存档后，我们使用FtpUpload任务上传它。它使用LocalFile属性上传单个文件。要连接的FTP站点使用RemoteUri属性指定。此示例连接到不安全的站点，因为未提供凭据。

要连接到安全站点，可以添加UserName和Password属性。

运行此任务将把网站上传到远程计算机。如果远程服务器上未安装MVC，则需要对Web项目文件完成额外步骤（参见下一页的侧边栏）。

上传网站后，我们需要远程执行一些MSBuild任务以完成部署。为此，我们将使用Microsoft提供的一个方便的命令行实用程序。

#### 在命令行中执行远程管理

我们将使用一个名为PSTools的包，其中包含可执行文件psexec.exe，这是Microsoft TechNet提供的免费实用程序。5 此命令行实用程序允许你执行远程命令。

5. http://technet.microsoft.com/en-us/sysinternals/bb897553.aspx

#### 在不安装 MVC 的情况下使用 MVC

可以在未安装MVC的计算机上运行MVC应用程序。如果你在托管环境中运行，可能就是这种情况。在这些情况下，你需要采取一些额外步骤。将所有MVC库——System.Web.Mvc.dll、System.Web.Routing.dll和System.Web.Abstractions.dll——添加到lib目录。接下来，使用MSBuild或Visual Studio的解决方案资源管理器将这些文件复制到bin目录。这将确保你的应用程序运行不需要安装MVC。

psexec.exe利用远程计算机的$Admin共享，消除了手动安装服务器端程序的需要。

首先，尝试连接到本地计算机以确保一切正常，然后再连接到远程计算机。因此，在下面的示例中，只需指定计算机的IP地址即可开始。

下载zip文件后，将psexec.exe可执行文件放在Lib文件夹中。

首先，重要的是要测试本地计算机和远程服务器之间的连接是否正常。为此，我们将使用Windows net命令。以下是连接到远程文件共享的示例：

```
C:\Development\GetOrganized\Lib>
net use Z: \\192.168.0.100\$Admin /user:Administrator password
...
Drive Mounted Successfully.
```

在这里，我们使用net命令挂载IP地址为192.168.0.100的远程计算机上的$Admin文件共享。要传递凭据，我们指定用户名Administrator和密码password。驱动器成功挂载，因此我们可以使用psexec.exe。

有时会因为防火墙限制而出现问题。在这种情况下，请确保文件共享端口已打开，并且没有中间防火墙阻止文件共享发生。通常，如果你在同一域或网络上，这样效果最好，但也可以通过Internet完成。

接下来，我们可以调用psexec.exe来运行hostname之类的简单命令，它将输出计算机的友好名称。

```
C:\Development\GetOrganized\Lib> psexec \\192.168.0.100 -u Administrator -p password hostname ... hostname production_server_A
```

我们指示psexec连接到192.168.0.100并传递适当的凭据。最后一个参数是我们要在远程计算机上指定的命令。输出是我们发送的命令的回显以及远程计算机的主机名输出，即production_server_A。

现在让我们进入实际操作，开始远程执行MSBuild。我们将让远程服务器针对上一节中上传的FTP文件夹执行MSBuild：

```
C:\Development\GetOrganized\Lib> psexec \\192.168.0.100 -u Administrator -p password C:\Windows\Microsoft.NET\Framework\v3.5\MSBuild.exe ... C:\ftp\upload\Build.msbuild /t:Compile ... Error: C:\ftp\upload\Build.msbuild file not found
```

此示例使用psexec.exe在远程服务器上执行MSBuild目标Compile。与执行hostname的方式类似，这里我们执行MSBuild.exe，并同时传递构建文件Build.msbuild和目标Compile。

虽然MSBuild执行了，但它找不到我们的构建文件。这是因为它仍在zip文件中。要解压缩它，我们将分别上传构建文件，这是我们将在下一节中做的一部分。我们现在有远程调用MSBuild，但不得不手动执行命令。接下来，我们将使此命令与我们自己的MSBuild自定义任务一起工作。

#### 构建用于远程执行的自定义 MSBuild 任务

为所需的任何自动化任务创建自定义MSBuild任务都很容易。在此示例中，我们将使用一个来封装psexec.exe，并允许我们在构建文件中包含其用法。

用于封装MSBuild任务的接口是Microsoft.Build.Framework.ITask。为了从日志记录角度简化工作，Microsoft还提供了一个名为Microsoft.Build.Utilities.Task的具体类。

要使用它们，需要将Microsoft.Build.Framework.dll和Microsoft.Build.Utilities.dll的引用添加到项目中。

只有一个方法需要**重写**，即Execute()。让我们来编写自定义任务：

```
public class RemoteTask : Task
{
    public string ExecutableLocation {get;set;}
    public string RemoteIP {get;set;}
    public string UserName {get;set;}
    public string Password {get;set;}
    public string WorkingDirectory {get;set;}
    public string RemoteCommand {get;set;}
    public string Parameters {get;set;}

    public override bool Execute()
    {
        string psExecCommand = ExecutableLocation + "\\\""
            + "psexec.exe";

        string psExecArguments = "\\\\" + RemoteIP
            + " -u " + UserName + " -p " + Password;

        string remoteCommand = "-w " + WorkingDirectory +
            "\\" + RemoteCommand + "\\" + Parameters;
        try
        {
            Process p = Process.Start(
                psExecCommand, psExecArguments + " " + remoteCommand);
            p.WaitForExit();
            return true;
        }
        catch (Exception e)
        {
            Log.LogError(e.Message);
            return false;
        }
    }
}
```

在类中设为公共的任何属性都可以通过XML标记访问。例如，RemoteIP的设置如下：

```
<RemoteTask RemoteIP="192.168.0.100" />
```

我们在RemoteTask中设置了六个属性，以对应所有会变化的内容，例如凭据、要执行的程序的位置及其参数。

在构建远程命令时，我们需要指定远程计算机上的工作目录是什么。我们使用开关 -w 用于


第 19 行。这样可以确保在执行远程命令时，你的路径能正常工作。

接下来，我们使用 Process.Start() 来执行命令行工具。在正常路径下，一切顺利，我们在第 27 行返回 true。如果发生异常情况，我们使用 MSBUILD 日志记录器在第 31 行记录错误。这段代码比较脆弱，因为它没有验证所有属性。对于你的任务，你可以编写更健壮的代码。

将任务编译为 DLL 后，你需要在生成文件中引用它，如下所示：

```
<UsingTask TaskName="RemoteTask"
AssemblyFile="GetOrganized\bin\GetOrganized.dll" />
```

UsingTask 元素将你的自定义任务导入生成文件。如果我们将自定义任务作为示例项目 GetOrganized 的一部分进行编译，那么程序集将是 GetOrganized.dll。

有了远程任务后，我们需要在生成文件的 Ftp 目标中添加内容。这将修复上一节中 psexec.exe 无法找到我们生成文件的问题。

目标完成将 zip 文件上传到远程位置后，我们希望它执行一个名为 Publish 的尚未创建的 MSBuild 目标。

```
<Target Name="Ftp" DependsOnTargets="Compile">
//omit previous code
<FtpUpload LocalFile="Build.bat"
RemoteUri="ftp://192.168.0.1/" RemoteFiles="Build.bat" />
<FtpUpload LocalFile="Build.msbuild"
RemoteUri="ftp://192.168.0.1/" RemoteFiles="Build.msbuild" />
<FtpUpload LocalFile="lib\MSBuild.Community.Tasks.dll"
RemoteUri="ftp://192.168.0.1/"
RemoteFiles="MSBuild.Community.Tasks.dll" />
<FtpUpload LocalFile="lib\MSBuild.Community.Tasks.targets"
RemoteUri="ftp://192.168.0.1/"
RemoteFiles="MSBuild.Community.Tasks.targets" />
<RemoteTask RemoteIP="192.168.0.1"
Username="Administrator"
Password="Password"
ExecutableLocation="lib"
RemoteCommand="C:\Development\GetOrganized\Build.bat"
WorkingDirectory="C:\Development\GetOrganized"
Parameters="Publish" />
</Target>
```

首次运行时，远程机器上不存在生成文件。我们需要上传四个额外文件。其中包括 Build.bat，它是运行项目自定义生成文件的缩写。Build.msbuild 是生成文件本身。最后，我们需要从 lib 文件夹中包含 MSBuild 社区任务 MSBuild.CommunityTasks.dll，以及生成文件 MSBuild.CommunityTasks.targets。

在第 18 行，我们调用 RemoteTask。我们设置每个参数以连接到远程服务器并在远程机器上执行 Publish 目标。

接下来，我们将添加这个新的发布目标，以便在发生远程调用时，不会出现“未找到目标”错误：

![](img/320cd084e0bdaf97366e27906718bb67_254_0.png)

```
<Target Name="Publish">
<Unzip ZipFileName="GetOrganized.zip"
TargetDirectory="C:\inetpub\GetOrganized" />
<CallTargets Targets="LocalDeploy"/>
</Target>
```

Publish 目标首先解压文件内容。然后它使用 CallTargets 任务运行本地部署目标。这将复用 LocalDeploy 目标中的工作，以远程方式发布网站。

成功！你的网站现在可以在本地和远程自动部署，节省了手动重复此过程的数小时。既然你已经掌握了整体流程，请查看名为 CM.NET 的开源项目。[^6] 该项目旨在为 MSBuild 和 Nant 提供最佳实践生成和部署脚本。凭借本章获得的知识，浏览生成脚本并将其用于下一个项目，将节省更多时间。

[^6]: http://wiki.github.com/bboys/CM.NET/

我们现在已经实现了生成和部署的自动化。掌握了生成自动化的基础知识后，你现在可以开始使用持续集成（CI）服务器。要开始使用 CI，可以尝试 Cruise Control.NET，这是一个开源的 CI 服务器。[^7]

#### 这就全部了，伙计们

阅读本书并实践其中的示例后，你已充分准备好使用 MVC 和 TDD 投入下一个项目。当然，还有更多需要学习，一个好的方法是访问一些关键的 MVC 网站：

- Scott Guthrie 的博客（微软 .NET 平台公司副总裁，ASP.NET 的原始作者之一）：http://weblogs.asp.net/scottgu
- Phil Haack 的博客（微软高级程序员，ASP.NET MVC 核心开发者之一）：http://haacked.com
- 面向 MVC 各方面每月教程的在线用户组：http://www.c4mvc.net

与深入了解 MVC 同样重要的是，深入探讨本书中涉及的相关框架和库。以下是一些特定技术的资源和博客：

- Oren Eini（又名 Ayende Rahien）关于 NHibernate、Windsor 容器和 Rhino Mocks 的博客：http://www.ayende.com
- John Resig 关于 jQuery 的博客：http://ejohn.org/
- Microsoft MSBuild 团队博客：http://blogs.msdn.com/visualstudio/archive/tags/MSBuild/default.aspx
- JetBrains 的 ReSharper 和 .NET 工具博客：http://blogs.jetbrains.com/dotnet/
- ALT .NET 社区，一个非微软视角的 .NET 各方面社区：http://altdotnet.org/
- 我的 .NET 和 ASP.NET MVC 经历：http://jonathanmccracken.blogspot.com

恭喜！你在成为一名出色的 MVC 开发者的道路上已经走得很远了。凭借在这里获得的经验和知识，你将能够以前所未有的方式应对 Web 应用程序开发的挑战。在继续学习的过程中，我鼓励你通过博客或在论坛发帖，与社区分享你的经验和最佳实践。

[^7]: http://ccnet.thoughtworks.com

## 附录 A

### 参考文献

- [All02] David Allen. *搞定：无压力办公的艺术*. Penguin, New York, 2002.
- [Bec00] Kent Beck. *极限编程解释：拥抱变化*. Addison-Wesley, Reading, MA, 2000.
- [Bec02] Kent Beck. *测试驱动开发：通过示例*. Addison-Wesley, Reading, MA, 2002.
- [BK10] Bear Bibeault 和 Yehuda Katz. *jQuery 实战*. Manning Publications Co., Greenwich, CT, 第二版, 2010.
- [Cla04] Mike Clark. *实用项目自动化：如何构建、部署和监控 Java 应用程序*. The Pragmatic Programmers, LLC, Raleigh, NC, and Dallas, TX, 2004.
- [FBB+99] Martin Fowler, Kent Beck, John Brant, William Opdyke, 和 Don Roberts. *重构：改善既有代码的设计*. Addison Wesley Longman, Reading, MA, 1999.
- [Fow03] Martin Fowler. *企业应用架构模式*. Addison Wesley Longman, Reading, MA, 2003.
- [GHJV95] Erich Gamma, Richard Helm, Ralph Johnson, 和 John Vlissides. *设计模式：可复用面向对象软件的基础*. Addison-Wesley, Reading, MA, 1995.
- [HT00] Andrew Hunt 和 David Thomas. *程序员修炼之道：从小工到专家*. Addison-Wesley, Reading, MA, 2000.
- [HT04] Andrew Hunt 和 David Thomas. 使用 NUnit 进行 C# 实用单元测试. The Pragmatic Programmers, LLC, Raleigh, NC, and Dallas, TX, 2004.
- [KBKH09] Pierre Henri Kuaté, Christian Bauer, Gavin King, 和 Tobin Harris. NHibernate 实战. Manning Publications Co., Greenwich, CT, 2009.
- [Mas06] Mike Mason. 使用 Subversion 进行实用版本控制. The Pragmatic Programmers, LLC, Raleigh, NC, and Dallas, TX, 第二版, 2006.
- [Tho08] ThoughtWorks. ThoughtWorks 文集. The Pragmatic Programmers, LLC, Raleigh, NC, and Dallas, TX, 2008.

## 索引

- 符号
- <%= %> 语法，27
- 路径名中的 ~/
- A
- |AcceptVerb| 属性，94
- 访问限制，94
- AccountController 类，45, 100, 105
- 动作筛选器，12, 89, 93-100
  - 使用它们处理错误，238-241
  - 创建登录功能，100-109
- 动作结果，96-98
- ActionLink() 方法，142
- ActionResult 类，51, 96
- 动作，25
- 无视图的动作，62-66
- Active Record 模式，何时使用，173
- “为创建、更新、删除和详情场景添加动作方法”，框，50
- 添加视图向导，162
- 高级 HTML 辅助方法，146-149
- Ajax，151-157
  - 自动补全搜索，157-161
  - 使用它创建新模型，165-170
  - 使用 HTTP POST 删除，153-157
- Ajax 验证，205
- 匿名类型，65
- 防伪造令牌，233
- AntiForgeryToken() 方法，233
- 附加程序 (Log4Net)，242
- Application_BeginRequest() 方法，191
- Application_EndRequest() 方法，192
- Application_Error() 方法，241
- 应用程序运行状况监控，245-246
- Application_Start() 方法，195
- 区域，15
- AreEqual() 方法，38
- ASP.NET 设计库，139
- ASP.NET 库，10
- ASP.NET 成员身份 API，234-238
- ASP.NET MVC，与 ASP.NET Web Forms 的区别，10-12
- ASP.NET MVC，工作原理，19-20
- ASP.NET MVC，安装，21
- ASP.NET MVC，2.0 版功能，14-16
- ASP.NET Web 控件，使用 HTML 辅助方法替换，146-149
- ASP.NET Web Forms，10-12, 20
- ASP.NET 网站管理工具，104
- aspnet_regsql.exe 程序，102
- aspnet_isapi.dll 扩展，28
- ASPX 文件，26
- AssertActionRedirect() 方法，113, 116
- 断言，38
- AssertResults() 方法，124
- AssertViewRendered() 方法，113, 138
- 异步控制器，16
- AuthenticateWithForms() 方法，214
- 身份验证，100-109
  - 针对 Web 服务，213-215
  - 与授权相比，105
  - 使用成员身份 API 自定义，234-238
  - 表单与 Windows，111
  - 存储信息，110
  - SSL，231
  - 另请参阅：安全性
- 身份验证
  - 跨站点请求伪造 (CSRF)，233
- 授权
  - 与身份验证相比，105
  - 使用成员身份 API 自定义，234-238





- SSL 用于, 231
- 测试, 105, 110
- 另请参见安全性
- [Authorize] 特性, 94, 105
- AuthSub 接口, 220
- 自动属性, 49
- 自动 setter 属性, 49
- 自动完成插件, 155, 157-161
- 自动完成搜索, 157-161
- 自动映射, 177
- 自动生成, 247-249
- 使用 MSBuild 进行, 249-259

### B
- BasicConfigurator 类, 242
- .bat 文件, 257
- BeginRequest() 方法, 29
- BindModel() 方法, 219
- Blogger, 发布到, 220-227
- 生成自动化, 247-249
- 使用 MSBuild 进行, 249-259
- 生成文件, 250

### C
- C# 映射类, 177
- 缓存, 95
- 二级缓存, 207
- 不区分大小写的搜索, 158
- Castle Windsor 容器, 188, 192-197
- 为其提供日志记录, 243
- 发布到 Blogger, 225
- 检索会话, 196-197
- 捕获异常, 60
- CDN (内容分发网络), 81
- Celerity 浏览器, 55n
- 链式调用, 参见方法链式调用
- 用于数据检查的校验和, 200
- class 特性 (CSS), 131
- class 特性 (HTML), 134
- 类映射, 176-179
- 类
- CSS 类, 134
- 使用 ReSharper 生成, 48
- 无职责, 130
- 迁移类, 252
- 命名, 48
- 单一职责原则, 129, 130
- ClassMap 类, 177
- Clear() 方法, 184
- 代码重构, 参见重构
- 代码测试, 参见“测试”条目
- 代码隐藏, 20
- 颜色选择器插件, 161
- 下拉列表着色, 135-139
- ColorPicker 插件 (jQuery), 80, 82
- ColorTranslator 类 (System.Drawing), 77
- Columns() 方法, 149
- 命令行远程管理, 260
- 完整生成, 248
- 配置, 参见“约定大于配置”
- 配置管理器, 102
- 确认框, 使用提示, 65
- 连接字符串, 102
- 内容分发网络 (CDN), 81
- 内容目录, 45
- ContentPlaceHolder 元素, 81, 139, 141
- ContentResult 类, 96
- ContinueOnError 属性, 256
- 持续集成, 249
- 控制流, 28
- 控制器方法, 返回值, 51
- 控制器返回类型, 参见操作结果
- ControllerContext() 类, 219
- 控制器, 25
- 创建, 50
- 为其编写首个测试, 47
- IControllerFactory 接口, 98
- 与其集成仓库, 188-209
- 将仓库注入控制器, 197-200
- 控制反转, 192-197
- 分析, 206-209
- 存储会话, 189-192
- 事务, 200-202
- 验证框架, 203-205
- 与 HttpContext 交互, 109-119
- 为其提供日志记录, 243
- 在 Castle Windsor 中注册, 194
- 会话信息, 显示, 117-119
- 与控制器通信, 87-92
- 测试, 83
- 使用多个仓库, 199
- Controllers 目录, 45
- 控制器, 筛选器和结果, 参见操作筛选器
- 约定大于配置, 11, 25
- ConvertAll() 方法, 85
- Cookie, 命名, 214
- Copy 任务 (MSBuild), 256
- Create() 方法 (SchemaExport), 180
- Create() 方法 (WebRequest), 215
- CreateAndOpenSession() 方法, 176
- CreateCriteria() 方法, 183
- 跨站请求伪造 (CSRF), 233
- 跨站脚本 (XSS), 27, 231-233
- CSRF (跨站请求伪造), 233
- CSS 类, 134
- HTML 辅助程序中的 CSS, 133-135
- 自定义成员提供程序, 234
- 自定义路由, 30
- 生成自动化, 247-249
- 使用 MSBuild 进行, 249-259
- 增量, 251
- 本地部署到 IIS, 256
- 部署到生产环境, 259-267
- 设计, 重要性, 127
- 设计库, 139
- 设计模式, 选择, 173
- display 特性 (CSS), 134
- DisplayFor() 方法, 27
- Dispose() 方法, 180
- DisposeCurrent() 方法, 190, 192
- div, 隐藏和显示, 132-133
- .dll 库, 存储, 36
- 文档对象模型 (DOM)
- 新模型, 使用 Ajax, 165-170
- DOM (文档对象模型)
- 新模型, 使用 Ajax, 165-170
- 不要重复自己 (DRY) 原则, 34, 74
- 重构与, 91
- DoNotEncode() 方法, 149
- Download() 方法 (Migration), 253
- 使用 HttpContext 下载文件, 119-125
- 下拉列表
- 着色, 135-139
- 填充, 85
- DropDownList() 方法, 86
- DRY 原则, 34, 74
- 重构与, 91
- 动态代理, 183

### D
- 数据注释, 15
- 数据缓存, 95
- 二级缓存, 207
- 使用 SSL 的数据加密, 230-231
- 数据关系, 186
- 数据源值 (连接字符串), 102
- 数据验证, 参见验证
- 数据库记录
- 删除, 185-186
- 编辑, 183-185
- 事务, 200-202
- 使用, 179-182
- 数据库
- 创建, 101
- 增量部署, 251
- 分析, 206-209
- db.deploy.NET, 253
- 死代码, 31
- 使用测试优先方法进行调试, 32
- 声明式编程, 94
- 默认路由, 51
- DefaultControllerFactory 类, 100
- Delete() 方法, 用于 HTTP POST, 153
- 使用 HTTP POST 删除内容, 64
- 删除模型 (示例), 62-66
- 删除记录, 185-186
- 使用 HTTP POST 删除, 153-157
- 依赖注入, 12, 100
- DependsOnOrder 特性, 250
- 部署

### E
- 边缘情况, 90
- Edge 网络, 81
- 编辑模型, 183-185
- EditorFor() 方法, 15
- EmptyResult 类, 98
- Encode() 方法, 27, 232
- 编码 (实体), 123
- 加密
- 密码, 存储, 236
- 使用 SSL, 230-231
- 最终用户验证, 143-146
- Endlog 渲染模式, 137
- Equals 生成器 (ReSharper), 76
- 相等, 关于
- Equals() 方法, 72-77
- 错误处理
- 操作筛选器, 用于, 238-241
- 记录未处理的错误, 244
- 吞噬异常, 60, 146
- 错误日志模块和处理程序 (ELMAH), 244
- 错误, 吞噬
- escape() 方法 (JavaScript), 160
- 异常, 吞噬
- Execute() 方法, 98
- Expect 类 (Rhino Mocks), 198
- Expect() 方法, 121
- SQL Server 2008 Express 版, 22
- Visual Studio 2008 Express 版, 22
- Expression 类, 182
- 可扩展性, 11
- 扩展模块, 203

### F
- Facebook 身份验证, 235
- 设施, Castle Windsor, 196
- 工厂方法, 196-197
- FactorySupportFacility 类, 196
- fade() 效果 (jQuery), 157
- 观察失败, 39
- 字段验证, 143-146
- File() 方法, 125
- FileContentResult 类, 98
- FilePathResult 类, 96
- 使用下载, 124
- 文件, CSS, 134
- 文件, JavaScript, 134
- 文件, 使用 HttpContext 操作, 119-125
- FileStreamResult 类, 96
- 筛选器, 参见操作筛选器
- 防火墙限制, 261
- First 属性 (LINQ), 88
- 编写首个单元测试, 45
- 500 错误, 处理, 239
- 控制流, 28
- Flush() 方法, 181
- 外键, 253
- ForeignKey() 方法, 178
- 伪造攻击, 233
- FormCollection 类, 77-80
- FormCollection 参数, 59
- 表单身份验证, 111, 213-215
- 404 错误, 处理, 239
- 搜索的全文索引, 163
- FTP, 通过上传站点, 260
- 功能代码, 33, 40

### G
- GData 接口, 220
- GenericPrincipal 类, 110
- GetControllerInstance() 方法, 194
- GetLastError() 方法, 241
- GetMethod() 方法, 108
- GetRequestStream() 方法, 215
- GetResponse() 方法, 215
- GetType() 方法, 106
- global.asax 目录, 47
- Google 身份验证, 235
- Google Blogger, 发布到, 220-227
- 优雅降级, 152, 160
- 灰色圆角布局, 139
- Grid 命名空间, 147-149

### H
- [HandleError] 特性, 95, 239, 240
- HandleErrorAttribute 操作筛选器, 238
- HasMany() 方法, 186
- HasManyToMany() 方法, 186
- 运行状况监视, 245-246
- Hello World 应用程序, 36-40
- 辅助方法, 14
- 辅助程序, 参见 HTML 辅助程序
- Hibernate 项目, 173
- Hibernate 查询语言 (HQL), 182
- HomeController 类, 45
- HQL (Hibernate 查询语言), 182
- html 类, 扩展, 135
- HTML.DisplayFor() 方法, 27
- HTML.EditorFor() 方法, 15
- HTML.Encode() 方法, 27
- HTML 辅助程序
- 构建自定义, 135-139
- 中的 CSS, 133-135
- 单选按钮, 128-135
- 使用替换 Web 控件, 146-149
- 封装语法, 53
- HTML 标记控件, 10
- HTML.RenderAction() 方法, 16
- HTML.ValidationMessage 标记, 146
- HTML.ValidationSummary 属性, 62
- HTML.ValidationSummary 标记, 143, 146
- HTTP 错误代码, 处理, 239
- HTTP GET, 使用删除, 64
- HTTP POST, 使用删除, 64, 153-157
- HttpContext 类, 109-119
- 上传和下载文件, 119-125
- [HttpPost] 特性, 59, 94




- HTTPS 协议。230
- HttpSessionState 类。98，113
- HttpWebRequest。使用 Forms 身份验证。213-215
- HttpWebResponse 类。214

### I

- IControllerFactory 接口。98，192–197
- id 属性（HTML）。134
- 模型的标识符。66
- IEnumerable 接口。85
- [IgnoreFromCoverage] 特性。76
- Interceptor 接口。208
- IIS。部署到。256，258
- 图像，上传，参见使用 HttpContext 上传文件
- IModelBinder 接口。219
- In-Line Text Edit 插件。162
- 增量部署。251
- index() 方法。19，25
  - 默认路由。51
- Init() 方法。用于 NHibernate。176
- Initial Catalog 值（连接字符串）。102
- InitializeController() 方法。113
- InitializeNHibernate 方法。191
- 将存储库注入控制器。197–200
- 输入验证。参见验证
- 安装
  - ReSharper 插件。23
- 安装 MVC。21
- 安装 MVCContrib。111
- 安装 NUnit 框架。35
- IntelliSense。启用。152
- 拦截器。NHibernate。208
- 接口。184
- 控制反转（IoC）。100，192–197
- IoC（控制反转）。100，192–197
- IPrincipal 接口。110
- IsAjaxRequest() 方法。152，168
- ISAPI 筛选器。28
- Session 接口。176，179，189–192
  - 清除缓存。184
  - 注册工厂方法。196–197
- ISession 接口。263
- ITransaction 接口（NHibernate）。201
- IValidatable 接口。143，203

### J

- JavaScript 文件。134
- JavaScriptResult 类。98
- JetBrains。23
- jQuery
  - Ajax 支持。151
  - Autocomplete 插件。155，157–161
  - Color Picker 插件。161
  - div 元素。隐藏和显示。132–133
  - 为其启用 IntelliSense。152
  - jQuery-UI 插件。155
  - Live Query 插件。155，169
  - 方法链。147
- jQuery 库。80–86
  - 使用 CDN 引用。81
- jQuery 验证。162，205
- jQuery-UI 插件。155
- JSON 格式。97
- JsonResult 类。96

### L

- 布局，页面。参见母版页：Site.Master 文件
- 布局。参见母版页
- 长度验证。145
- Lib 文件夹。96
- LifestyleType 类（Castle Windsor）。193
- link 元素。134
- 用于 NHibernate 的 LINQ。182
- LINQ 查询。87
- LINQ to SQL 框架。173
- Live Query 插件。155，169
- 本地部署。256
- Log4Net 框架。242–245
- 日志记录。241–245
  - 未处理的错误。244
- 登录。100–109
- LogOnUserControl.ascx 文件。162
- Lucene 项目。163

### M

- magic 键。57
- 多对多关系。186
- 多对一关系。178
- Map() 方法。178
- 映射类。176–179
- MapRoute() 方法。30
- 标记控件。10
- 母版页。52，139–143
  - Site.Master 文件。81
- mbUnit 测试框架，35
- Membership API，234-238
- Memcached 服务器，207
- MenuUnitHelper 辅助类，139，141
- MergeAttribute() 方法，137
- 方法链，147
- Microsoft 身份验证，235
- Microsoft Web Installer 平台，22
- Microsoft Windows Communication Foundation（WCF），212
- [Migration] 特性，252
- 迁移类，252
- 迁移文件，251
- Migrator.NET，251-259
- MIME 类型，125
- MockRepository 类，121
- 模型绑定，59，217-220
- 模型对象，用于 Equals()，72-77
- Model 属性（ViewResult），51
- 模型，在 MVC 模式中，18
- 模型-视图-控制器模式，18，21
- 模型
  - 用于模型的类，48
  - 使用 Ajax 创建新模型，165-170
  - 模型中的数据关系，186
  - 删除（示例），62-66
  - 编辑，183-185
  - 用于模型的标识符，66
  - 使用 NHibernate 持久化，172-186
    - 类映射，177-179
    - 配置 NHibernate，174-177
    - 处理数据库记录，179-182
  - 测试，49
  - 使用模型的事务操作，200-202
- Models 目录，47
- ModelStateDictionary 类，143-146，204
- 监控，参见日志记录
- Move 重构，107
- MSBuild，248-259
  - 自定义任务，263
  - 远程执行，263
  - NUnit 测试，254-255
- 多部分表单数据，123
- MVC，参见 ASP.NET MVC 中的条目
- MVC（模型-视图-控制器）模式，18，21
- MVC，无需安装即可使用，261
- MVC 项目，参见项目
- MVC 路由，测试，109
- MVCContrib Grid 命名空间，147-149
- MVCContrib 项目，93
  - 安装，111
- MVCContrib.TestHelper.dll 文件，111
- MVCRouteHandler 类，98

### N

- 命名管道配置，102
- 命名 Cookie，214
- 命名参数，158
- 命名项目，45
- 命名测试类，48
- 使用自定义路由导航，30
- net 命令（Windows），261
- 新语法，131
- 新项目，创建，24
- NHaml 视图引擎，27，166
- NHibernate Contrib Validation 包，204
- NHibernate 框架，172-186
  - 配置，174-177
  - 编辑数据库，183-185
  - Hibernate 查询语言（HQL），182
  - 使用其进行映射，177-179
  - 在 MVC 中存储会话，189-192
  - 验证框架，203-205
  - 处理数据库记录，179-182
- NHibernate 拦截器，208
- NHProf 工具，206-209
- NHProfiler 分析器，188
- Ninject 容器，193
- NMock 框架，199
- 非功能性需求，229
  - 另请参见错误处理；日志记录；安全性
- 普通模式，137
- 空值检查，73
- NUnit 任务（MSBuild），254
- NUnit 测试框架
  - Hello World 示例，36-40
  - 安装，35
  - nunit-console.exe 实用工具，39
  - nunit-gui.exe 实用工具，39
- NVelocity 视图引擎，27

### O

- Object 类，73
- onclick 属性，65
- 一对多关系，186
- 开源。114
- OpenSession() 方法。190
- OpenSSL。231
- option 标签（HTML）。136
- ORM 数据关系。186
- 输出缓存。95
- [OutputCache] 特性。95

### P

- 页面访问限制。94
- 页面布局。参见母版页
- 参数。命名。158
- 部分视图（partial）。151，161-170
  - 重构以使用。182
- 密码。加盐。292
- 持久化框架。12，19
- 持久化测试。175
- 使用 NHibernate 持久化数据。172-186
  - 类映射。177-179
  - 配置 NHibernate。174-177
  - 处理数据库记录。179-182
- 占位符。139
- PNUnit。36
- $.post() 方法。157，169
- 生产环境。部署到。259-267
- Visual Studio 专业版。22
- 性能分析。206-209
- 项目
  - 创建新项目。24
  - 命名。45
  - 结构。45
- 提示用户确认。65
- PSTTools 包。260
- 发布到 Blogger。220-227

### Q

- Query Object 模式。何时使用。173
- Quote-O-Matic 应用程序。24-29

### R

- 单选按钮。128-135
- Random 类。122
- 随机数。测试。121
- 读取数据库记录。179-182
- 记录。数据库
  - 删除。185-186
  - 编辑。183-185
  - 事务。200-202
  - 处理。179-182
- RedirectToAction() 方法。91，96
- RedirectToRouteResult 类。58，96
- 减少死代码。31
- 重构。33，91
  - DRY 原则。34
- 引用相等性。73
- References() 方法。178
- 反射。105
- Register() 方法（Castle Windsor）。193
- RegisterControllers() 方法。194，195
- 使用 Castle Windsor 注册控制器。194
- 远程文件上传。260
- 远程管理。260
- RemoveDir 任务（MSBuild）。256
- 重命名。129
- RenderAction() 方法。16
- RenderPartial() 方法。165
- 可重复的构建。248
- Replay() 方法。121
- 存储库
  - 与控制器集成。188-209
  - 将存储库注入控制器。197-200
  - 控制反转。192-197
  - 性能分析。206-209
  - 存储会话。189-192
  - 事务。200-202
  - 验证框架。203-205
  - 使日志记录可供其使用。243
  - 注册。196
- 存储库模式。174-177
  - 接口。184
  - 何时使用。173
  - 存储库测试。175
- 请求。参见 Web 请求。流程
- RequireHttpsAttribute 操作筛选器。230
- ReSharper 插件。21，22，39
  - 使用其生成类。48
  - 生成 equals。76
  - 重要快捷键。57
  - 安装。23
  - Move 重构。107
  - 为其命名测试类。48
  - using 语句。77
- Resolve() 方法（Castle Windsor）。193，194
- REST（Representational State Transfer）
  - 关于。211
  - 创建 RESTful Web 服务，213-220
  - SOAP 与网页访问，94
  - 限制页面访问，94
  - 结果，参见操作筛选器
  - RetrieveSession() 方法，189，196
  - 返回类型，控制器，参见操作结果
  - 控制器方法上的返回值，51
  - 重构的可逆性，91
- Rhino Mocks 框架，111，121
  - 测试具有多个存储库的控制器，199
- 角色提供程序，234
- RoleRepository 类，237
- RouteValueDictionary 类，159
- RouteValues 集合，59
- 路由，测试，109
- RPXNow，235

### S

- 加盐，236
- SchemaExport 类，176，180
- SchemaUpdate 类，176
- Scripts 目录，47
- 搜索，自动完成，157-161
- 搜索引擎优化，11
- 二级缓存，207
- 安全套接层（SSL），230-231
- 安全性，230
  - 身份验证，100-109
  - 跨站请求伪造（CSRF），233
  - 跨站脚本（XSS），27，231-233
  - 使用 Membership API 自定义，234-238
  - 防火墙限制，261
  - 密码加盐，236
  - 上传文件，119
  - 另请参见身份验证；授权
- Security 选项卡（ASP.NET Web Site Administration Tool），104
- select 标签（HTML），136
- SelectItem 类，85
- SelfClose 呈现模式，137
- SendWebRequest() 方法，215
- serialized() 方法，169
- 会话信息，显示，117-119
- Session 属性，113
- SessionFactory 类，176
- 会话，79
  - 使用工厂方法检索，196-197
- [SetUp] 特性，58，74
- SetupWindowsContainer 方法，195
- Shared 目录，84
- Sharp-Architecture 项目，188
- ShouldMapTo() 方法，109
- 简单对象访问协议（SOAP），210-212
- 单一职责原则，129，130
- Site.css 文件，139
- Site.Master 文件，81，139
  - 添加 jQuery 插件，155
- 通过 FTP 上传站点，260
- slideDown 效果（jQuery），133
- slideUp 效果（jQuery），133
- SOAP（简单对象访问协议），210-212
- ASP.NET MVC 的软件要求，21
- span 标签（HTML），27
- Split() 方法，125
- Spring.NET 容器，193
- SQLite，180
- SRP，参见单一职责原则
- SSL（安全套接层），230-231
- SSL 证书，231
- 陈旧数据，事务与，200
- StorFrog 呈现模式，137
- 静态列表，49
- 存储过程，102
- 存储 .dll 库，36
- 内存中的信息，109-119
- Session 接口，189-192
- 密码，236
- 存储库类，175
- 模板化视图，84
- 视图，26
- StreamWriter 类，215
- String.Join 方法，159
- StringTemplate 视图引擎，27，55，166
- 强类型方法，14
- 强类型部分视图，163
- StructureMap 容器，193
- 桩对象（stub），112
  - 用于 Web 服务，222




### S
- 样式元素, 134
- 样式, 参见 HTML 辅助程序中的 CSS
- Subversion 系统, 22
- 吞异常, 60, 146
- System.Reflection 命名空间, 105
- System.Web.Mvc.ViewUserControl 类, 165

### T
- TagBuilder 类, 137
- TagRendererMode 类, 137
- 目标 (MSBuild), 249, 250
- Task 类, 263
- TDD. 参见测试驱动开发
- [TearDown] 特性, 58
- TempData 类, 77-80
- TempDataDictionary 类, 78
- 模板视图, 15, 83-85
  - 共享, 84
- [Edit] 特性, 37
- 观察测试失败, 39
- 测试优先方法论, 31
- 测试驱动开发 (TDD), 12, 31-40
  - 循环, 33
  - Hello World 示例, 36-40
  - 安装 NUnit, 35
- 可测试性, 11, 31
- TestControllersBuilder 类, 112
- TestDriven.Net 插件, 39
- TestHelper 库, 112
- 测试
  - 授权, 105, 110
  - 控制器, 83
  - 与多个仓库, 199
  - 创建测试, 总则, 47
  - 数据库编辑, 183-185
  - 数据库记录删除, 185-186
  - 边界情况, 90
  - 第一个单元测试, 挑战, 45
  - 模型, 49
  - MVCContrib Grid, 149
  - 随机数, 121
  - 仓库测试, 175
  - 路由测试, 109
  - SSL, 231
  - 值相等, 73-75
  - 视图, 55
- 文本搜索, 163
- Throttle 方法, 38
- this 关键字, 156
- Tigris 联盟, 254
- ToHtml() 方法, 135
- [Topic_Id] 参数 (DropDownList), 86
- [Transaction] 特性, 202
- TransactionAttribute 操作筛选器, 201-202
- 事务, 200-202
- 使用透明背景颜色, 137
- Trim() 方法, 78
- try 和 catch 块
  - 使用其吞异常, 60
- 类型相等, 73
- typeof() 方法, 106

### U
- 单元测试, 12, 31, 另参见 测试驱动开发
  - 添加到生成, 254-255
  - 用于身份验证, 105, 110
  - 避免其他单元测试的副作用, 58
  - 边界情况, 90
  - 第一个挑战, 45
  - Hello World 应用程序, 37
  - 视图, 55
  - 另参见 测试 条目
- Unity 容器, 193
- 减少未使用的代码, 31
- UpdateModel() 方法, 252
- Uploadify 插件, 162
- 使用 HttpContext 上传文件, 119-125
- 通过 FTP 上传站点, 260
- UrlRoutingModule 类, 98
- URL
  - 自定义路由, 30
  - 与 REST, 211
  - 搜索引擎优化, 11
  - 转换为相应方法, 25
- 可用性的重要性, 127
- 用户输入验证, 参见 验证
- user 属性, HttpContext, 110
- UserRepository 类, 234
- 提示用户确认, 65
- using 语句, 77
- UsingSecurityMethod() 方法, 196
- UsingTask 元素, 254

### V
- Validate() 方法 ([Validateable]), 144
- ValidateAntiForgeryToken 操作筛选器, 234
- 验证
  - 数据标注, 15
  - 用户输入, 143-146
  - 验证框架, NHibernate, 203-205
  - ValidationMessage 标记, 146
  - ValidationSummary 属性, 62
  - ValidationSummary 标记, 143, 146
  - [ValidatorClass] 特性, 205
- 值相等, 73-75
  - 测试, 73-75
- Verify() 方法 (Rhino Mocks), 199
- VerifyAll() 方法 (Rhino Mocks), 199
- 版本控制, 248
- 版本控制系统, 22
- View() 方法, 25
- 视图, 在 MVC 模式中, 18
- 视图引擎, 27, 165
  - 选择使用哪个, 166
- 视图助手, 参见 HTML 辅助程序
- 视图布局, 参见 主页
- 视图状态, 20
- 视图模板, 参见 模板视图
- ViewData 属性, 51
- ViewName 属性 (ViewResult), 57
- ViewResult 类, 51
- ViewResult 类型, 96
- 视图
  - 视图操作, 62-66
  - 添加, 52
  - 使用 Ajax 组合, 152-157
  - 部分视图, 151, 161-170
    - 重构以使用, 162
  - 强类型视图, 58
  - 测试, 55
  - Views 目录, 47
  - ViewUserControl 类, 165
- Visual Studio 2010, 21
- Visual Studio Express 版, 21
- Visual Studio 单元测试框架, 35
- Visual SVN 插件, 22

### W
- WCF (Windows 通信基础), 212
- web.config, 102
- Web 控件, 20
  - 使用 HTML 辅助程序替换, 146-149
- Web Forms 视图引擎, 11, 27
- Web 安装程序平台, 22
- Web 请求
  - 表单身份验证, 213-215
  - 处理方式, 98
  - 发送 XML, 217-220
  - 存储 I/O, 109-119
  - 用于 XML 文档, 216
  - 流程, 28
- Web 服务, 210-227
  - 创建, 213-220
  - 发布到 Blogger, 220-227
  - 返回 XML, 216
  - SOAP 与 REST, 210-212
- WebDirectoryCreate 任务 (MSBuild), 257
- WebDirectoryDelete 任务 (MSBuild), 256
- WebFormViewEngine 视图引擎, 165
- Windows 身份验证, 111
- Windows 通信基础 (WCF), 212
- Windows 事件日志, 243
- WindowsControllerFactory 类, 194
- WindowsExtensions 类, 194

### X
- X-Requested-With: XMLHttpRequest 标头, 168
- XDocument 类, 218
- XML
  - 从 Web 服务返回, 216
  - 在 Web 请求中发送, 217-220
- XmlReader 类, 217, 219
- XSS (跨站脚本), 27, 231-233
- xUnit 测试框架, 35
- xVal 实用工具, 205

### Z
- Zip 任务 (MSBuild), 260

