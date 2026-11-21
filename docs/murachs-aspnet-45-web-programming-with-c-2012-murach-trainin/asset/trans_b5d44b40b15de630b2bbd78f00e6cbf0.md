

### 修改为支持模型绑定后的 Order/Index 视图中的 Quantity 文本框和 ProductID 隐藏字段

```
@Html.TextBoxFor(m => m.SelectedProduct.Quantity,
    new { id = "txtquantity" })
@Html.HiddenFor(m => m.SelectedProduct.ProductID)
```

### 在 Cart 控制器中使用模型绑定

```
namespace Ch24ShoppingCartMVC.Controllers {
    public class CartController : Controller
    {
        private CartModel cart = new CartModel();

        [HttpGet]
        public RedirectToRouteResult Index() {
            return RedirectToAction("List", "Cart");
        }

        [HttpGet]
        public ViewResult List() {
            CartViewModel model = (CartViewModel)TempData["cart"];
            if (model == null) model = cart.GetCart();
            return View(model);
        }

        [HttpPost]
        public RedirectToRouteResult List(OrderViewModel order) {
            CartViewModel model = cart.GetCart();
            order.SelectedProduct.ProductID =
                model.AddedProduct.Quantity =
                order.SelectedProduct.Quantity;
            cart.AddToCart(model);
            TempData["cart"] = model;
            return RedirectToAction("List", "Cart");
        }
    }
}
```

## 描述

- 使用 FormCollection 对象时，需要记住视图控件的名称。这可能导致拼写错误和其他错误。
- 模型绑定允许你将强类型视图的视图模型直接发布到控制器，然后使用视图模型代替。
- 模型绑定在处理从视图发布的数据时提供 IntelliSense 支持，同时也让控制器无需了解视图的构建方式。
- 设置模型绑定的最简单方法是在视图中使用 HTML 辅助程序。在上面的示例中，Html.TextBoxFor 和 Html.HiddenFor 辅助程序替换了图 24-12 中第二个表单所示的 HTML 输入元素。
- 文本框和隐藏字段都将具有由 HTML 辅助程序生成的 name 属性。你可以在浏览器中查看页面源代码，以查看这些辅助程序生成的 HTML。

## 观点

完成本章后，你可以开始体会 Web Forms 与 MVC 开发之间显著的差异。如果你尝试本章的可下载应用程序，你将更好地理解 MVC 的工作原理。然后，你可以决定是否想要深入了解 MVC，并可能将其用于自己的应用程序。

## 术语

- MVC (模型-视图-控制器)
- 设计模式
- 模型
- 视图
- 控制器
- 视图模型
- 打包框架
- ASP.NET MVC
- 视图引擎
- ASPX 视图引擎
- 内联数据绑定
- Razor 视图引擎
- 路由框架
- 路由模式
- 操作方法
- 布局视图
- 强类型视图
- HTML 辅助程序
- PRG (Post-Redirect-Get) 模式
- 模型绑定

## 摘要

- MVC (模型-视图-控制器) 设计模式提供了一种模块化结构，使应用程序更易于测试和维护。
- 模型处理数据，视图处理用户界面，控制器处理 HTTP 请求并协调模型和视图。可选的视图模型将数据从控制器传输到视图，并在 ASP.NET MVC 应用程序中广泛使用。
- ASP.NET MVC 使用 Razor 视图引擎向视图中的静态 HTML 添加动态数据，并使用路由框架将 HTTP 请求导向正确的控制器。
- Models 和 Controllers 文件夹中的文件是常规类文件。模型文件处理数据，包括应用业务规则和验证规则。控制器文件使用操作方法处理 HTTP 请求。目标是实现“胖”模型和“瘦”控制器。
- Views 文件夹中的文件生成页面的 HTML。这些文件应与其关联的操作方法同名，应位于与其关联的控制器同名的文件夹中，并且可以是强类型的。布局视图充当其他视图的母版页。
- HTML 辅助程序用于向视图添加控件。控件必须具有 name 属性并位于 form 元素中。你可以通过 FormCollection 对象或模型绑定来处理发布到服务器的数据。
- ASP.NET MVC 应用程序在处理回发时通常实现 PRG (Post-Redirect-Get) 模式。

## 附录 A

### 如何安装和使用软件及可下载文件

若要开发 ASP.NET 4.5 应用程序，你的 PC 上需要安装 Visual Studio 2012 或 Visual Studio Express 2012 for Web。这两款产品都包含一个名为 IIS Express 的新版 IIS，你可以使用它来运行和测试应用程序。它们还包含一个名为 SQL Server Express LocalDB 的新版 SQL Server，你可以使用它在本地计算机上处理数据库。

本附录介绍如何安装 Visual Studio 2012 或 Visual Studio Express 2012 for Web。此外，它还介绍了使用本书数据库所需的操作，以及如何在本地计算机上设置 IIS，以防你想将应用程序部署到该服务器。首先，它介绍了可从我们的网站下载的本书文件，并向你展示如何下载、安装和使用它们。

请注意，如果你只想在自己的计算机上开发和测试 ASP.NET 应用程序，只需安装 Visual Studio 2012 或 Visual Studio Express 2012 for Web，以及我们的可下载文件即可。无需分别安装 SQL Server Express 或 IIS。

- 如何下载和安装本书的文件……796
- 如何安装 Visual Studio 2012……798
- 如何使用 Halloween 数据库……800
- 如何在本地计算机上设置 IIS……802

### 如何下载和安装本书的文件

在整本书中，你将看到说明每章内容的完整应用程序。为了帮助你理解这些应用程序的工作原理，你可以从我们的网站 www.murach.com 下载这些应用程序的源代码和数据库。然后，你可以在 Visual Studio 中打开和运行它们。这些文件以单个下载形式提供，如图 A-1 所示。该图还描述了如何下载和安装这些文件。

当你下载单个安装文件并执行它时，它会将本书的所有文件安装到 C 盘的 Murach\aspnet45_cs 目录中。在此目录中，你会找到一个名为 book_applications 的目录，其中包含本书中的所有应用程序。你可以在 Visual Studio 中打开这些应用程序，并按照本图所述使用 IIS Express 运行它们。

下载还包括本书中使用的 Halloween 数据库的文件。你可以将这些文件与随 Visual Studio 2012 提供的 SQL Server 2012 Express LocalDB 一起使用。如果你想使用 SQL Server 2012 Express 而不是 LocalDB，则需要在计算机上安装 SQL Server Express，并且需要创建 Halloween 数据库。你将在图 A-3 中学习如何执行此操作。

为了帮助你练习本书中学到的技能，我们在大多数章节末尾都包含了练习。我们还在 C:\Murach\aspnet45_cs\exercise_starts 目录中为许多练习提供了起始点。当你执行设置文件时，此目录的内容会被复制到 C:\aspnet45_cs 目录（如果需要，会创建该目录）。这使得在完成练习时可以轻松找到练习起始点。

### 本书可下载文件包含的内容

- 本书中介绍的所有应用程序的源代码
- 本书练习的起始点
- 本书练习的解答
- 应用程序和练习使用的 Halloween 数据库

### 如何下载和安装本书的文件

1. 访问 www.murach.com，并转到 Murach's ASP.NET 4.5 Web Programming with C# 2012 的页面。
2. 单击“免费下载本书应用程序”的链接。然后，下载“所有本书文件”。这将下载一个名为 acs5_allfiles.exe 的文件到你的 C 盘。
3. 使用 Windows 资源管理器在 C 盘上找到下载的文件。然后，双击此文件并响应随后出现的对话框。这会将文件安装到以 C:\Murach\aspnet45_cs 开头的目录中。

### 如何使用 IIS Express 运行下载的应用程序

- 启动 Visual Studio 并使用 FILE→Open→Web Site 命令显示“打开网站”对话框。
- 单击“文件系统”，导航到并选择网站文件夹，然后单击“打开”按钮。
- 在“解决方案资源管理器”中，右键单击项目并选择“使用 IIS Express”。然后，在显示的第一个对话框中单击“是”，在第二个对话框中单击“确定”。
- 右键单击应用程序的起始页并选择“设置为起始页”。

### 如何为使用 SQL Server 数据库准备系统

- 如果你将使用 SQL Server 2012 Express LocalDB，则无需准备。Halloween 数据库的文件包含在使用该数据库的每个应用程序的 App_Data 文件夹中。
- 如果你将使用 SQL Server 2012 Express，则需要安装此产品，然后运行我们提供的批处理文件来创建数据库并将其附加到数据库服务器，如图 A-3 所述。

### 如何为你的系统准备练习

- 有些练习要求你从现有应用程序开始。这些应用程序的源代码位于 C:\Murach\aspnet45_cs\exercise_starts 目录中。设置文件安装下载中的文件后，它会运行一个名为 exercise_starts_setup.bat 的批处理文件，该文件将 exercise_starts 目录的内容复制到 C:\aspnet45_cs 目录。然后，你可以在 C:\aspnet45_cs\Ex01\FutureValue 和 C:\aspnet45_cs\Ex04\Cart 等目录中找到所有练习的起始点。

