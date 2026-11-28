

![](img/320cd084e0bdaf97366e27906718bb67_8_0.png)

图 1.1: ASP.NET MVC 请求由控制器处理。控制器与模型交互，然后呈现视图。

Quote 类，它是本示例中的模型。Quote 将向 HomeController 返回一个随机引语。最后，控制器呈现默认视图，即 Index.aspx 文件。用户在浏览器中看到页面显示。

对于熟悉 ASP.NET Web Forms 的人来说，在 MVC 的编程模型工作方式方面存在一定的学习曲线。例如，ASP.NET Web Forms 试图掩盖我们正在处理 HTTP（一种无状态通信协议）这一事实。它通过称为 Web 控制器和代码隐藏的抽象来实现这一点。这导致有状态信息存储在称为视图状态的东西中。MVC 摒弃了视图状态，并采用更无状态的架构。

牢记这些 MVC 基础知识，让我们继续安装 MVC，以便您可以看到它的实际运行情况。

## Web 上的 MVC

MVC 设计模式被 Rails、J2EE、Struts、Waffle、Django 和 ErlyWeb 等其他 Web 框架广泛使用，仅举几例。Microsoft 的 ASP.NET MVC 框架是对开源 MonoRail 项目的逻辑性重大改进，该项目也使用 MVC 设计模式。- ASP.NET MVC 改进了 MonoRail 的视图引擎，提供了更多持久层选项，并拥有官方 Microsoft 支持。Phil Haack（帮助原型化 ASP.NET MVC 的人）及其团队借鉴了这些框架的最佳之处，并将其应用于 ASP.NET MVC 的开发中。

- http://www.castleproject.org/MonoRail/

## 1.2 安装 MVC

您需要以下软件来在 MVC 中开发应用程序：

- .NET Framework 3.5 with Service Pack 1 或更高版本
- Microsoft Visual Studio 2008 Service Pack 1 或更高版本
- ASP.NET MVC 2.0

以下软件虽然不是必需的，但对于高效的 MVC 开发强烈推荐：

- Microsoft SQL Server 2005 Express 或更高版本
- JetBrains ReSharper 4.5 或更高版本

先前列表中的几乎所有项目都是商业软件。但是，所有软件都附带至少三十天（在某些情况下为九十天）的试用期，以便您快速上手。也可以使用免费的 Visual Studio Express 版本进行开发。如果您这样做，将无法使用 ReSharper，这意味着您必须依赖 Visual Studio Express 自带的工具。不幸的是，没有 ReSharper 的开源替代品，但一些重构工具现在已成为 Visual Studio 的一部分，TestDriven.Net 等工具可以帮助您运行单元测试。

如果您已安装 Visual Studio 2010 或计划安装它，那么您很幸运，因为 MVC 2.0 随其随附安装。如果您已安装大部分软件但缺少 ASP.NET MVC，可以获取最新版本 1 并运行安装向导。否则，如果您尚未安装大部分软件，最快的方法是使用 Microsoft Web Platform Installer。

## Microsoft Web Platform Installer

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

## 插入 ReSharper

虽然开发 MVC 应用程序不需要 ReSharper，但它可以为您节省大量时间。JetBrains 提供 ReSharper 的三十天评估版。6 安装 ReSharper 后，您将能够使用重要的导航快捷键。例如，按 Ctrl+N 会打开代码导航窗口，您可以在其中键入类名。在进行 Web 开发时，我们还将经常使用 Ctrl+Alt+N 搜索文件。这有助于找到要编辑的网页或配置文件。需要清理和格式化代码吗？那么尝试按 Ctrl+Alt+F，看着您的代码立即变得更易读。ReSharper 还拥有丰富的重构和代码生成工具。我将在后续介绍这些节省时间的工具。该产品的价格起初可能看起来不菲，但该工具在导航、格式化、重构和生成代码时为您节省的时间会迅速收回成本。

6. http://www.jetbrains.com/resharper/download/

既然您已经了解了 MVC 的工作原理并已安装它，是时候试驾一下了。接下来，我们将仅用五分钟快速构建一个 ASP.NET MVC 应用程序。

## 1.3 五分钟 MVC：构建 Quote-O-Matic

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

