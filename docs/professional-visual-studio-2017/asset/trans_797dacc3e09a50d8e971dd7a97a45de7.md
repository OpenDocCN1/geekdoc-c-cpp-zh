
少量预定义的布局和样式。

![](img/4b094f2fedf2a850ca45ab75a3c83389_547_0.png)

### 图 16-33

> 注意
> 由于您完全控制 HTML 标记，配置 ListView 对话框甚至不会尝试解析任何现有标记。相反，如果您重新打开该窗口，它只会显示默认布局设置。

## 数据辅助控件

DataPager 控件用于将 UI 控件显示的数据拆分为多个页面，在处理大型数据集时此功能非常必要。它原生支持通过 NumericPagerField 对象进行分页，该对象允许用户选择页码；或者通过 NextPreviousPagerField 对象进行分页，该对象允许用户导航到下一页或上一页。与 ListView 控件类似，您也可以使用 TemplatePagerField 对象为分页编写自定义 HTML 标记。

最后，ASP.NET 4.0 版本中引入的 QueryExtender 控件提供了一种以声明方式从 EntityDataSource 或 LinqDataSource 筛选数据的方法。它在搜索场景中特别有用。

## 母版页

Visual Studio Web 开发的一项有用功能是能够创建 _母版页_，用于定义可自定义的区域。这使您可以定义一个包含整个站点应共享的常见元素的单一页面设计，指定可容纳个性化内容的区域，并为站点上的每个页面继承该设计。

要向 Web 应用程序项目添加母版页，请使用网站菜单或解决方案资源管理器中的上下文菜单中的“添加新项”命令。这将显示“添加新项”对话框，如图 16-34 所示，其中包含大量可添加到 Web 应用程序的项模板。您会注意到，除了 Web 窗体 (.aspx) 页面和 Web 用户控件外，还可以添加纯 HTML 文件、样式表和其他 Web 相关文件类型。要添加母版页，请选择母版页模板，为文件命名，然后单击添加。

![](img/4b094f2fedf2a850ca45ab75a3c83389_549_0.png)

### 图 16-34

当向网站添加母版页时，它最初是一个带有两个空 ContentPlaceHolder 组件的最小 Web 页面模板——一个在 Web 页面的 body 中，一个在 head 中。这是每个单独页面放置详细信息的位置。您可以像创建任何其他 Web 窗体页面一样创建母版页，其中包含 ASP.NET 和 HTML 元素、CSS 以及主题。

如果您的设计需要用于详细信息的其他区域，您可以从工具箱将新的 ContentPlaceHolder 控件拖到页面上，或者切换到源视图并在需要其他区域的位置添加以下标记：

```
<asp:ContentPlaceHolder id="aUniqueid" runat="server">
</asp:ContentPlaceHolder>
```

在最终确定母版页的设计后，您可以将其用于项目中新 Web 窗体的详细信息页面。不幸的是，添加使用母版页的窗体的过程略有不同，具体取决于您使用的是 Web 应用程序项目还是 Web 站点项目。对于 Web 应用程序项目，您不应添加新 Web 窗体，而应添加使用母版页的新 Web 窗体。这将显示“选择母版页”对话框，如图 16-35 所示。在 Web 站点项目中，“添加新项”窗口包含一个名为“选择母版页”的复选框。如果选中该复选框，将显示“选择母版页”对话框。

![](img/4b094f2fedf2a850ca45ab75a3c83389_550_0.png)

### 图 16-35

选择要应用到详细信息页面的母版页，然后单击确定。添加到项目中的新 Web 窗体页面包含一个或多个 Content 控件，这些控件映射到母版页上的 ContentPlaceHolder 控件。

母版页的优势不难看出，也很容易理解它们为何成为一项流行的功能。然而，创建嵌套母版页更加有用。

使用嵌套母版页与使用普通母版页差别不大。要添加一个，请在“添加新项”窗口中选择“嵌套母版页”。系统将提示您通过“选择母版页”窗口选择父母版页（请参阅图 16-35）。随后添加新内容 Web 页面时，任何嵌套母版页也会在“选择母版页”窗口中显示。

## 富客户端开发

在过去几年中，软件行业朝着在应用程序开发中强调最终用户体验重要性的方向发生了根本性转变。这一趋势在 Web 应用程序开发中表现得尤为明显。受 AJAX 等技术以及对 JavaScript 日益重视的推动，您被期望提供与桌面应用程序相当丰富的 Web 应用程序。

Microsoft 当然已经认识到这一点，并在 Visual Studio 2017 中包含了一系列支持创建富客户端交互的工具和功能。JavaScript 拥有集成调试和 IntelliSense 支持，ASP.NET AJAX 随 Visual Studio 2017 一起提供。这些工具使您设计、构建和调试提供更丰富用户体验的客户端代码变得容易得多。

## 使用 JavaScript 进行开发

编写 JavaScript 客户端代码长期以来一直以困难著称，尽管该语言本身非常简单。由于 JavaScript 是一种动态的弱类型编程语言——不同于 Visual Basic 和 C# 强制实施的强类型——因此 JavaScript 在某些 .NET 开发者圈子中的声誉甚至更差。因此，Visual Studio 对 Web 开发者最有用的功能之一是 JavaScript 的 IntelliSense 支持。当您开始键入时，IntelliSense 会立即开始工作，为原生 JavaScript 函数和关键字（如 var、alert 和 eval）提供提示。此外，Visual Studio 2017 中的 JavaScript IntelliSense 会自动计算和推断变量类型，以提供更准确的 IntelliSense 提示。例如，在图 16-36 中，您可以看到 IntelliSense 已确定 optSelected 是一个 HTML 对象，因为对 document.getElementById 函数的调用返回该类型。

```
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<title>IntelliSense Test Page</title>
<script type="text/javascript">
function showOptions() {
    var optSelected = document.getElementById("myElementId");
    optSelected.ha
</script>
</head>
<body>
<form id="form1" runat="server">
```

### 图 16-36

除了在 Web 窗体中显示 IntelliSense 之外，Visual Studio 还支持外部 JavaScript 文件中的 IntelliSense。它还为引用的脚本文件和库（例如 Microsoft AJAX 库）提供 IntelliSense 帮助。

Microsoft 扩展了 Visual Studio 中的 XML 注释系统，以识别 JavaScript 函数上的注释。IntelliSense 检测这些 XML 代码注释，并显示函数的摘要、参数和返回类型信息。

尽管 Visual Studio 会持续监视项目中文件的更改并在更改发生时更新 IntelliSense，但某些限制可能会在特定情况下阻止 JavaScript IntelliSense 显示信息，包括：

- 外部引用的脚本文件中存在语法或其他错误。
- 调用特定于浏览器的函数或对象。大多数 Web 浏览器提供一组专有于该浏览器的对象。您仍然可以使用这些对象，许多流行的 JavaScript 框架也是如此；但是，您将无法为它们获得 IntelliSense 支持。
- 引用当前项目之外的文件。

ASP.NET 对 JavaScript 开发者的一大福音是 Web 服务器控件可用的 ClientIDMode 属性。在早期版本中，生成的 HTML 控件的 id 特性生成的值使得在 JavaScript 中引用这些控件变得困难。ClientIDMode 属性通过定义两个
