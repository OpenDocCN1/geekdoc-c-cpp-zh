

## NAMESPACES

命名空间是 .NET 避免类之间名称冲突的方式。它们旨在防止出现以下情况：你定义一个表示客户的类，将类命名为 Customer，然后其他人也做同样的事情（这是一种可能的场景——拥有客户的企业比例似乎相当高）。

命名空间只不过是数据类型的分组，但它的效果是命名空间内所有数据类型的名称都会自动加上命名空间的名称作为前缀。命名空间之间也可以相互嵌套。例如，大多数通用 .NET 基类都位于名为 System 的命名空间中。基类 Array 位于此命名空间中，因此其全名是 System.Array。

.NET 要求所有类型都必须在命名空间中定义；例如，你可以将 Customer 类放在名为 YourCompanyName 的命名空间中。该类的全名将是 YourCompanyName.Customer。

> 如果未显式提供命名空间，则该类型将被添加到无名的全局命名空间中。

Microsoft 建议，在大多数情况下，你至少提供两个嵌套的命名空间名称：第一个代表你公司的名称，第二个代表该类所属的技术或软件包的名称，例如 YourCompanyName.SalesServices.Customer。这在大多数情况下可以保护你的应用程序中的类免受其他组织编写的类可能发生的名称冲突。

第 2 章将更详细地介绍命名空间。

## CREATING .NET APPLICATIONS USING C#

使用 C# 创建 .NET 应用程序

C# 也可用于创建在 DOS 窗口中运行的控制台应用程序。在单元测试类库以及创建 UNIX 或 Linux 守护进程时，你可能会使用控制台应用程序。不过，更常见的是，你会使用 C# 创建使用许多与 .NET 相关技术的应用程序。本节概述了你可以使用 C# 编写的不同类型的应用程序。

## Creating ASP.NET Applications

创建 ASP.NET 应用程序

ASP.NET 1.0 的最初引入从根本上改变了 Web 编程模型。ASP.NET 4 是该产品的一个主要版本，并在此前的成就基础上进行了改进。ASP.NET 4 遵循一系列旨在提高生产力的重大革命性步骤。ASP.NET 的主要目标是使你能够使用最少的代码构建功能强大、安全、动态的应用程序。由于这是一本 C# 书籍，有许多章节展示了如何使用这种语言构建最新的 Web 应用程序。

以下部分探讨了 ASP.NET 的关键功能。有关更多详细信息，请参阅第 40 章“核心 ASP.NET”、第 41 章“ASP.NET 功能”和第 42 章“ASP.NET MVC。”

## Features of ASP.NET

ASP.NET 的功能

首先，也许最重要的是，ASP.NET 页面是结构化的。也就是说，每个页面实际上都是一个类，它继承自 .NET System.Web.UI.Page 类，并可以重写一组在 Page 对象生命周期期间触发的方法。（你可以将这些事件视为经典 ASP 时代 global.asax 文件中 OnApplication_Start 和 OnSession_Start 事件的页面专属表亲。）因为你可以将页面的功能分解为具有明确含义的事件处理程序，所以 ASP.NET 页面更易于理解。

关于 ASP.NET 页面的另一个好处是，你可以在 Visual Studio 2010 中创建它们，这是创建这些 ASP.NET 页面所使用的业务逻辑和数据访问组件的同一环境。Visual Studio 2010 项目或解决方案包含与应用程序关联的所有文件。此外，你还可以在编辑器中调试经典 ASP 页面；在 Visual InterDev 的旧时代，配置 InterDev 和项目的 Web 服务器以启用调试通常是一项令人头疼的挑战。

为了最大限度地提高清晰度，ASP.NET 代码隐藏功能让你能够进一步采用结构化方法。ASP.NET 允许你将页面的服务器端功能隔离到一个类中，将该类与其他页面一起编译成 DLL，并将该 DLL 放置在 HTML 部分下方的目录中。页面顶部的 @Page 指令将文件与类关联。当浏览器请求页面时，Web 服务器会触发页面类文件中类的事件。

最后但同样重要的是，ASP.NET 在性能提升方面表现出色。与经典 ASP 页面在每次页面请求时都被解释不同，Web 服务器在编译后会缓存 ASP.NET 页面。这意味着后续对 ASP.NET 页面的请求执行速度比第一次更快。

ASP.NET 还使编写导致浏览器显示表单的页面变得容易，你可能会在内联网环境中使用此类页面。传统观点认为，基于表单的应用程序提供更丰富的用户界面，但更难维护，因为它们在许多不同的机器上运行。出于这个原因，当丰富的用户界面是必需且可以为用户提供广泛支持时，人们一直依赖基于表单的应用程序。

## Web Forms

Web 窗体

为了使 Web 页面构建更加容易，Visual Studio 2010 提供了 Web 窗体。它们允许你以图形方式构建 ASP.NET 页面，方式与创建 Visual Basic 6 或 C++ Builder 窗口相同；也就是说，从工具箱将控件拖动到窗体上，然后切换到该窗体的代码视图并为控件编写事件处理程序。当你使用 C# 创建 Web 窗体时，你正在创建一个继承自 Page 基类的 C# 类，以及一个将该类指定为其代码隐藏的 ASP.NET 页面。当然，你不必使用 C# 来创建 Web 窗体；你也可以同样好地使用 Visual Basic 2010 或其他 .NET 兼容语言。

在过去，Web 开发的难度曾使一些团队不敢尝试。要在 Web 开发中取得成功，你需要了解许多不同的技术，例如 VBScript、ASP、DHTML、JavaScript 等等。通过将窗体概念应用于 Web 页面，Web 窗体使 Web 开发变得容易得多。

## Web Server Controls

Web 服务器控件

用于填充 Web 窗体的控件并不与 ActiveX 控件具有相同意义上的控件。相反，它们是 ASP.NET 命名空间中的 XML 标签，当请求页面时，Web 浏览器会将其动态转换为 HTML 和客户端脚本。令人惊讶的是，Web 服务器能够以不同方式呈现相同的服务器端控件，生成适合请求者特定 Web 浏览器的转换。这意味着现在可以为 Web 页面编写相当复杂的用户界面，而无需担心如何确保你的页面能在任何可用浏览器上运行——因为 Web 窗体会为你处理这些问题。

你可以使用 C# 或 Visual Basic 2010 来扩展 Web 窗体工具箱。创建新的服务器端控件只需实现 .NET 的 System.Web.UI.WebControls.WebControl 类即可。

## XML Web Services

XML Web 服务

如今，HTML 页面占据了万维网上大部分流量。然而，使用 XML，计算机拥有一种与设备无关的格式，可用于在 Web 上相互通信。未来，计算机可能会使用 Web 和 XML 来通信信息，而不是使用专用线路和电子数据交换 (EDI) 等专有格式。XML Web 服务是为面向服务的 Web 而设计的，在这种 Web 中，远程计算机相互提供动态信息，这些信息可以在最终呈现给用户之前进行分析和重新格式化。XML Web 服务是计算机以 XML 形式向 Web 上的其他计算机公开信息的一种简单方式。

从技术角度来说，.NET 上的 XML Web 服务是一个向请求客户端返回 XML 而不是 HTML 的 ASP.NET 页面。此类页面包含一个代码隐藏 DLL，其中包含一个从 WebService 类派生的类。Visual Studio 2010 IDE 提供了一个引擎，以促进 Web 服务开发。

组织可能出于两个主要原因选择使用 XML Web 服务。第一个原因是它们依赖于 HTTP；XML Web 服务可以使用现有网络 (HTTP) 作为传递信息的媒介。另一个原因是，由于 XML Web 服务使用 XML，数据格式是自描述的、非专有的和平台无关的。

## Creating Windows Forms

创建 Windows 窗体

尽管 C# 和 .NET 特别适合 Web 开发，但它们仍然对所谓的胖客户端或厚客户端应用程序（即必须安装在最终用户机器上且大部分处理在该机器上进行的应用程序）提供出色的支持。这种支持来自 Windows Forms。

Windows 窗体是 .NET 对 Visual Basic 6 窗体的回答。要设计图形窗口界面，只需从工具箱将控件拖动到 Windows 窗体上即可。要确定窗口的行为，请为窗体的控件编写事件处理例程。Windows 窗体项目编译为可执行文件，该文件必须与 .NET 运行时一起安装在最终用户的计算机上。与其他 .NET 项目类型一样，Windows 窗体项目同时受到 Visual Basic 2010 和 C# 的支持。第 39 章“Windows 窗体”将更详细地探讨 Windows 窗体。

## Using the Windows Presentation Foundation (WPF)

使用 Windows Presentation Foundation (WPF)

最新的技术之一是 Windows Presentation Foundation (WPF)。WPF 在构建应用程序时使用 XAML。XAML 代表可扩展应用程序标记语言。这种在 Microsoft 环境中创建应用程序的新方式于 2006 年引入，是 .NET Framework 3.0、3.5 和 4 的一部分。这意味着要运行任何 WPF 应用程序，你需要确保客户端计算机上安装了 .NET Framework 3.0、3.5 或 4。WPF 应用程序适用于 Windows 7、Windows Vista、Windows XP、Windows Server 2003 和 Windows Server 2008（这些是允许安装 .NET Framework 3.0、3.5 或 4 的唯一操作系统）。

XAML 是用于创建表示 WPF 应用程序所有可视方面和行为的窗体的 XML 声明。虽然可以以编程方式处理 WPF 应用程序，但 WPF 是向声明式编程迈出的一步，而行业正朝着这个方向发展。声明式编程意味着，你不再通过在 C#、VB 或 Java 等编译语言中编程来创建对象，而是通过 XML 类型编程来声明一切。第 35 章“核心 WPF”详细介绍了如何使用 XAML 和 C# 构建这些新类型的应用程序。

## Windows Controls

Windows 控件

尽管 Web 窗体和 Windows 窗体的开发方式大致相同，但你使用不同类型的控件来填充它们。Web 窗体使用 Web 服务器控件，而 Windows 窗体使用 Windows 控件。

Windows 控件与 ActiveX 控件非常相似。实现 Windows 控件后，它会编译为必须安装在客户端计算机上的 DLL。事实上，.NET SDK 提供了一个实用程序，可为 ActiveX 控件创建包装器，以便它们可以放置在 Windows 窗体上。与 Web 控件的情况一样，Windows 控件的创建涉及从特定类派生：System.Windows.Forms.Control。

