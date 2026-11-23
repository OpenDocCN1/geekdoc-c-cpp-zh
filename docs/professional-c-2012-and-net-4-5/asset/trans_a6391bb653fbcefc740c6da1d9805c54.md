

## ASP.NET MVC

## 本章内容

- 了解 ASP.NET MVC
- 创建控制器
- 创建视图
- 验证用户输入
- 使用筛选器
- 身份验证和授权
- 使用 ASP.NET Web API

## 本章 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 http://www.wrox.com/remtitle.cgi?isbn=1118314425 的 Download Code 选项卡中。本章的代码分为以下几个主要示例：

- MVC 示例应用
- 菜单规划器
- Web API 示例

## ASP.NET MVC 概述

在第 39 章“Core ASP.NET”中，你学习了使用 ASP.NET 进行 Web 编程的基础知识，这是 ASP.NET Web Forms 和 ASP.NET MVC 的基础。第 40 章“ASP.NET Web Forms”讨论了 ASP.NET Web Forms，这是一个框架，使得仅使用服务器端代码就能轻松创建 Web 应用程序，其中服务器端控件会自行生成 HTML 和 JavaScript 代码。本章则讲述相反的内容——使用一种 HTML 和 JavaScript 变得更加重要的技术。服务器端 C# 代码用于编写控制器和模型，而在视图中，HTML 和 JavaScript 是主要方式，只需少量 C# 代码。随着 Visual Studio 2012 的发布，你使用的是 ASP.NET MVC 版本 4。

本章主要使用的命名空间是 System.Web.Mvc 及其子命名空间和 System.Web.Http。

在第 39 章中，你学习了 MVC 模式。现在进入代码编写；从一个简单的 ASP.NET MVC 项目开始。Visual Studio 2012 提供了多个 ASP.NET MVC 4 项目模板，如图 41-1 所示：

- Empty 模板创建目录结构并设置路由。
- Internet 和 Intranet 模板包含一些控制器和视图；Internet 模板将安全性配置为表单身份验证；Intranet 模板将安全性配置为 Windows 身份验证。
- Mobile Application 模板包含用于移动客户端的 JavaScript 库，并有一些优化过的视图。
- 如果用户主要停留在单个页面上，并且使用 JavaScript 从服务器获取信息，请使用 Single Page Application 模板。
- Web API 模板是一种新的 REST 通信方式。Web API 将在“ASP.NET Web API”部分后面介绍。

> 注意 第 39 章讨论了 Internet 和 intranet 安全的基础。与 ASP.NET MVC 相关的具体信息将在“身份验证和授权”部分讨论。

![](img/9fdff676649c44eb6299d9627f96c2c3_1345_0.png)

### 图 41-1

对于第一个示例应用程序，使用的是 Empty 模板。ASP.NET MVC 项目模板创建了一个显示 ASP.NET MVC 应用程序重要方面的目录结构。现在进入这些目录。

| 目录 | 说明 |
| :--- | :--- |
| App_Data | App_Data 文件夹用于存储数据库文件或其他数据文件，例如 XML 文件。 |
| Content | Content 文件夹包含样式。Empty 模板已包含样式表文件 Site.css，其中包含基本表单和验证模板的样式。这样更容易调整样式以供自定义使用。除了样式表文件 Site.css 之外，Content 文件夹还包含带有 jQuery UI 库样式的主题。 |
| Controllers | Controllers 文件夹包含——正如名称明确定义的那样——控制器。在这里，你应该添加响应用户请求的控制器类。 |
| Models | Models 文件夹用于数据类，例如 ADO.NET Entity Framework。 |
| Scripts | Scripts 文件夹包含 JavaScript 库 jQuery、jQuery.UI、Knockout 和 Modernizr。 |
| Views | Views 文件夹包含视图。视图通常是 HTML 代码。 |

从不同角度看待 ASP.NET MVC。图 41-2 显示了当用户发出 HTTP 请求时涉及的 ASP.NET MVC 的所有部分。当服务器接收到请求时，路由定义应调用哪个控制器，以及应调用控制器中的哪个操作。控制器负责返回结果。它可以使用模型来完成工作，最后返回视图结果。基于视图结果，选择视图引擎，并搜索匹配的视图。视图的结果随响应一起返回。

现在让我们从路由开始探索主要步骤。

## 定义路由

![](img/9fdff676649c44eb6299d9627f96c2c3_1346_0.png)

控制器根据路由选择。你可以在方法 RegisterRoutes（代码文件 MvcSampleApp/Global.asax.cs）中看到定义的默认路由。该方法从在 Web 应用程序启动时调用的 Application_Start 方法中调用。名为 DefaultApi 的路由用于 Web API。名为 Default 的路由是 ASP.NET MVC 应用程序的默认路由。默认路由使用 URL (controller)/(action)/(id) 定义。此路由映射 URL 的三个段。第一个段映射到控制器，第二个段映射到操作，第三个段映射到名为 id 的参数。现在看一个 ASP.NET MVC 的示例 URL，例如 http://localhost/home/Index/demo。使用此 URL，控制器的值为 Home，操作的值为 Index，id 的值为 demo。在 ASP.NET MVC 应用程序中，控制器和操作是必需的，但可以有默认值。参数 id 是可选的。默认路由的参数默认值为控制器和操作定义了默认值，并指定 id 参数是可选的。这样，指定 URL http://localhost 即定义了控制器 Home 和操作 Index。

```csharp
public static void RegisterRoutes(RouteCollection routes)
{
    routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

    routes.MapHttpRoute(
        name: "DefaultApi",
        routeTemplate: "api/{controller}/{id}",
        defaults: new { id = RouteParameter.Optional }
    );

    routes.MapRoute(
        name: "Default",
        url: "{controller}/{action}/{id}",
        defaults: new { controller = "Home", action = "Index",
                        id = UrlParameter.Optional }
    );
}
```

> 注意 第 39 章解释了 Application_Start 等应用程序事件。

## 添加路由

添加或更改路由有多种原因。例如，可以修改路由以仅在链接中使用操作，并将 Home 定义为默认控制器，向链接添加其他条目，或使用多个参数。

可以定义如下所示的路由，用户可以使用 `http://<server>/About` 这样的链接来访问 Home 控制器中的 About 操作方法，而无需传递控制器名称。控制器从 URL 中省略。它是必需的，但可以通过默认值定义：

```
routes.MapRoute(
    name: "Default",
    url: "{action}/{id}",
    defaults: new { controller = "Home", action = "Index",
        id = UrlParameter.Optional }
);
```

更改路由的另一种场景如下所示。使用此代码片段，将变量 language 添加到路由中。该变量设置为 URL 中紧跟在服务器名称之后且位于控制器之前的部分，例如 `http://server/en/Home/About`。你可以使用它来指定语言：

```
routes.MapRoute(
    name: "Language",
    url: "{language}/{controller}/{action}/{id}",
    defaults: new { controller = "Home", action = "Index",
        id = UrlParameter.Optional }
);
```

## 路由约束

映射路由时，可以指定约束。这样，除了约束定义的 URL 之外，其他 URL 都无效。以下约束定义 language 参数只能是 en 或 de，使用正则表达式 (en) | (de)。URL 如 `http://<server>/en/Home/About` 或 `http://<server>/de/Home/About` 是有效的：

```
routes.MapRoute(
    name: "Language",
    url: "{language}/{controller}/{action}/{id}",
    defaults: new { controller = "Home", action = "Index",
        id = UrlParameter.Optional },
    constraints: new { language = @"(en)|(de)" }
);
```

如果链接应仅启用数字（例如，要访问带有产品编号的产品），正则表达式 `\d+` 匹配任意数量的数字，但至少一个：

```
routes.MapRoute(
    name: "Products",
    url: "{controller}/{action}/{productId}",
    defaults: new { controller = "Home", action = "Index",
        productId = UrlParameter.Optional },
    constraints: new { productId = @"\d+" }
);
```

路由指定使用的控制器和控制器的操作。接下来进入控制器。

