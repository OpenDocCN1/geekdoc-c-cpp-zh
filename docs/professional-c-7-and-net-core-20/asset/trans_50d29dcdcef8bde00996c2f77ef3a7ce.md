

> 注意 使用动态类型的优势在于视图到控制器之间没有直接依赖。动态类型在第 16 章“反射、元数据和动态编程”中有详细说明。

从视图中，你可以以类似于在控制器中访问的方式访问从控制器传递的数据。视图的基类（`WebViewPage`）定义了一个 `ViewBag` 属性（代码文件 `MVCsampleApp/Views/ViewDemo/BasingData.cshtml`）：

<div><%=ViewBag.MyData%></div>

## 了解 Razor 语法

如前面介绍视图时所讨论的，视图同时包含 HTML 和服务器端代码。使用 ASP.NET Core MVC，你可以使用 Razor 语法在视图中编写 C# 代码。Razor 使用 @ 字符作为过渡字符。以 @ 开头，C# 代码即开始。

使用 Razor 时，需要区分返回值的语句和不返回值的方法。返回的值可以直接使用。例如，`ViewBag.MyData` 返回一个字符串。该字符串直接放置在 HTML div 标签之间，如下所示：

<div><%=ViewBag.MyData%></div>

当你调用返回 void 的方法或指定其他不返回值的语句时，需要一个 Razor 代码块。以下代码块定义了一个字符串变量：

```
@{
    string name = "Angela";
}
```

现在你可以使用简单的语法来使用该变量；只需使用过渡字符 @ 来访问变量：

<div>@name</div>

使用 Razor 语法时，引擎在发现 HTML 元素时会自动检测 C# 代码的结束。在某些情况下，无法自动检测 C# 代码的结束。你可以通过使用括号（如以下示例所示）来标记变量，从而解决此问题，然后正常文本继续：

<div>@(name), Stephanie</div>

启动 Razor 代码块的另一种方式是使用 foreach 语句：

```
@foreach(var item in list)
{
    <li>The item name is @item.</li>
}
```

> 注意 通常，Razor 会自动检测文本内容——例如，Razor 会检测变量的左尖括号或括号。在少数情况下，这不起作用。在此，你可以显式使用 @: 来定义文本的开始。

## 创建强类型视图

向视图传递数据时，你已经看到 ViewBag 的作用。向视图传递数据的另一种方式是将模型传递给视图。使用模型可以让你创建强类型视图。

ViewsDemoController 现在扩展了操作方法 PassingAModel。以下示例创建一个新的 Menu 项列表，并将此列表作为模型传递给控制器基类的 View 方法（代码文件 MvcSampleApp/Controllers/ViewsDemoController.cs）：

```csharp
private IEnumerable<Menu> GetSampleData() {
    new List<Menu> {
        new Menu {
            Id=1,
            Text="Schweinsbraten mit Knödel und Sauerkraut",
            Price=6.9,
            Category="Main"
        },
        new Menu {
            Id=2,
            Text="Rindspfeifergulasch mit Tofu und Gebäck",
            Price=6.9,
            Category="Vegetarian"
        },
        new Menu {
            Id=3,
            Text="Tiroler Bauerngröst'l mit Spiegelei und Krautsalat",
            Price=6.9,
            Category="Main"
        }
    };
}
public ActionResult PassingModel() {
    View(GetSampleData());
}
```

当模型信息从操作方法传递到视图时，你可以创建强类型视图。强类型视图使用 model 关键字声明。传递给视图的模型类型必须与模型指令的声明匹配。在以下代码片段中，强类型视图声明了类型 IEnumerable<Menu>，这与模型类型匹配。因为模型类定义在命名空间 MvcSampleApp.Models 中，所以使用 using 关键字打开此命名空间。

从 .cshtml 文件创建的视图的基类派生自基类 RazorPage。有了模型后，基类的类型为 RazorPage<TModel>，在定义代码片段中，基类为 RazorPage<IEnumerable<Menu>>。此泛型属性反过来定义了类型为 IEnumerable<Menu> 的 Model 属性。使用代码片段时，基类的 Model 属性用于遍历 Menu 项。

将枚举菜单项，并为每个菜单显示一个列表项（代码文件 MvcSampleApp/ViewsDemo/PassingAModel.cshtml）：

```razor
@using MvcSampleApp.Models
@model IEnumerable<Menu>
@{
    Layout = null;
}
```

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>PassingModel</title>
</head>
<body>
    <div>
        <ul>
            @foreach (var item in Model)
            {
                <li>@item.Text</li>
            }
        </ul>
    </div>
</body>
</html>
```

你可以将任何对象作为模型传递——随你在视图中需要什么。例如，当你编辑单个 Menu 对象时，会使用类型为 Menu 的模型。当你显示或编辑列表时，可以使用 `IEnumerable<Menu>`。

当你运行显示定义视图的应用程序时，会在浏览器中看到菜单列表，如图 31-2 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_1045_0.png)

图 31-2

## 定义布局

通常，Web 应用程序的许多页面共享一些相同的内容——例如，版权信息、徽标和主导航结构。到目前为止，你的所有视图都包含完整的 HTML 内容，但管理共享内容有一种更简单的方法。这时布局页面就派上用场了。

要定义布局，请设置视图的 Layout 属性。要为所有视图定义默认属性，可以创建一个起始页。你需要将此文件放入 Views 文件夹，并可以使用项模板 MVC View Start Page 创建它。这将创建文件 _ViewStart.cshtml（代码文件 MVCSampleApp/Views/_ViewStart.cshtml）：

```
@{
    Layout = "_Layout";
}
```

对于不需要布局的所有视图，可以将 Layout 属性设置为 null：

```
@{
    Layout = null;
}
```

## 使用默认布局页面

你可以使用项模板 MVC View Layout Page 创建默认布局页面。你可以在 Shared 文件夹中创建此页面，以便不同控制器的所有视图都可用。Visual Studio 项模板 MVC View Layout Page 创建以下代码：

```
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>
```

布局页面包含使用此布局页面的所有页面共用的 HTML 内容（例如，标题、页脚和导航）。你已经了解过视图和控制器如何通过 ViewBag 进行通信。同样的机制也可用于布局页面。你可以在内容页中定义 ViewBag.Title 的值；从布局页面来看，它在前面的代码片段中显示在 HTML title 元素内。基类 RazorPage 的 RenderBody 方法呈现内容页的内容，从而定义内容应放置的位置。

使用以下代码片段，生成的布局页面将更新为引用样式表，并向每个页面添加 Header、页脚和导航部分。environment、asp-controller 和 asp-action 是用于创建 HTML 元素的标签帮助程序。标签帮助程序在本章后面的“帮助程序”部分中讨论（代码文件 MVCSampleApp/Views/Shared/_Layout.cshtml）：

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>@ViewBag.Title - My ASP.NET Application</title>
    <environment include="Development">
        <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
        <link rel="stylesheet" href="~/css/site.css" />
    </environment>
    <environment exclude="Development">
        <link rel="stylesheet" href="https://ajax.aspnetcdn.com/ajax/bootstrap/3.3.7/css/bootstrap.min.css"
              asp-fallback-href="~/lib/bootstrap/dist/css/bootstrap.min.css"
              asp-fallback-test-class="sr-only" asp-fallback-test-property="position"
              asp-fallback-test-value="absolute" />
        <link rel="stylesheet" href="~/css/site.min.css" asp-append-version="true" />
    </environment>
</head>
<body>
    <div class="container body-content">
        <header>
            <h1>ASP.NET Core MVC Sample App</h1>
        </header>
        <hr />
        <ul>
            <li><a asp-controller="ViewsDemo" asp-action="LayoutSample">
```

