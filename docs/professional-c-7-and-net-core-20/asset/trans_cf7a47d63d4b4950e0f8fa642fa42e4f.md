

<h2>@ViewBag.Title</h2>
@Html.DisplayForModel()

如果单个样式在同一视图中需要不同的呈现方式，可以为模板文件使用其他名称。然后可以使用 UIHint 属性来指定模板名称，也可以使用辅助方法的模板参数来指定模板。

## 了解标记辅助程序

ASP.NET Core MVC 提供了一种可用于替代 HTML 辅助程序的新技术：标记辅助程序。使用标记辅助程序时，你不需要编写与 HTML 混合的 C# 代码；而是使用在服务器上解析的 HTML 属性和元素。如今，许多 JavaScript 库使用自己的属性扩展 HTML（例如 Angular），因此能够使用服务器端技术处理自定义 HTML 属性非常方便。许多 ASP.NET Core MVC 标记辅助程序带有 asp- 前缀，因此你可以轻松看出哪些内容在服务器上解析。这些属性不会发送到客户端，而是在服务器上解析以生成 HTML 代码。

## 激活标记辅助程序

要使用 ASP.NET Core MVC 标记辅助程序，需要通过调用 addTagHelper 来激活标记。第一个参数定义要使用的类型（* 打开程序集的所有标记辅助程序）；第二个参数定义标记辅助程序的程序集。使用 removeTagHelper 可再次禁用标记辅助程序。禁用标记辅助程序可能很重要——例如，为了避免与脚本库发生命名冲突。使用带有 asp- 前缀的内置标记辅助程序通常不会发生冲突，但与其他标记辅助程序或脚本库使用的 HTML 属性同名的其他标记辅助程序很容易发生冲突。

要使标记辅助程序在所有视图中可用，请将 addTagHelper 语句添加到共享文件 _ViewImports.cshtml 中（代码文件 MVCsSampleApp/Views/_ViewImports.cshtml）：

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

## 使用锚点标记辅助程序

让我们从扩展锚点 a 元素的标记辅助程序开始。标记辅助程序的示例控制器是 TagHelpersController。Index 操作方法返回一个用于显示锚点标记辅助程序的视图（代码文件 MVCsSampleApp/Controllers/TagHelpersController.cs）：

```
public class TagHelpersController : Controller
{
    public IActionResult Index() => View();
    //...
}
```

锚点标记辅助程序定义了 asp-controller 和 asp-action 属性。使用这些属性，控制器和操作方法用于构建锚点元素的 URL。在第二个和第三个示例中，不需要控制器，因为它是视图所来自的同一控制器（代码文件 MVCsSampleApp/Views/TagHelpers/Index.cshtml）：

```
<a asp-controller="Home" asp-action="Index">Home</a>
<br />
<a asp-action="LabelHelper">Label Tag Helper</a>
<br />
<a asp-action="InputTypeHelper">Input Type Tag Helper</a>
```

以下代码片段显示生成的 HTML 代码。asp-controller 和 asp-action 属性为 a 元素生成 href 属性。在第一个示例中，要访问 Home 控制器中的 Index 操作方法，由于两者均为路由定义的默认值，因此结果中只需要指向 / 的 href。当你指定 asp-action LabelHelper 时，href 指向 /TagHelpers/LabelHelper，即当前控制器中的 LabelHelper 操作方法：

```
<a href="/">Home</a>
<br />
<a href="~/TagHelpers/LabelHelper">Tag Helper</a>
<br />
<a href="~/TagHelpers/InputTypeHelper">Input Type Tag Helper</a>
```

## 使用标签标记辅助程序

以下代码片段演示了标签标记辅助程序的功能，其中 LabelHelper 操作方法将 Menu 对象传递给视图（代码文件 MVCsSampleApp/Controllers/TagHelpersController.cs）：

```
public IActionResult LabelHelper() => View(GetSampleMenu());

private Menu GetSampleMenu() =>
   new Menu
   {
      Id = 1,
      Text = "Schweinsbraten mit Knödel und Sauerkraut",
      Price = 6.9,
      Date = new DateTime(2018, 10, 5),
      Category = "Main"
   };
```

Menu 类应用了一些数据特性以影响标记辅助程序的结果。请查看 Text 属性的 Display 特性。它将 Display 特性的 Name 属性设置为 "Menu"（代码文件 MVCsSampleApp/Models/Menu.cs）：

```
public class Menu
{
   public int Id { get; set; }

   [Required, StringLength(50)]
   [Display(Name = "Menu")]
   public string Text { get; set; }

   [Display(Name = "Price"), DisplayFormat(DataFormatString = "{0:C}")]
   public double Price { get; set; }

   [DataType(DataType.Date)]
   public DateTime Date { get; set; }

   [StringLength(10)]
   public string Category { get; set; }
}
```

视图在标签控件上使用了 asp-for 属性。此属性使用的值是视图模型的属性。使用 Visual Studio 2017，你可以使用 IntelliSense 来访问 Text、Price 和 Date 属性（代码文件 MVCsSampleApp/Views/TagHelpers/LabelHelper.cshtml）：

```
@model MVCsSampleApp.Models.Menu
@{
   ViewBag.Title = "Label Tag Helper";
}
<h2>@ViewBag.Title</h2>
<label asp-for="Text"></label>
<br />
<label asp-for="Price"></label>
<br />
<label asp-for="Date"></label>
```

通过生成的 HTML 代码，你可以看到 `for` 属性，它引用与属性名称相同的元素，内容要么是属性名称，要么是 `Display` 属性的值。你也可以使用此属性来本地化值：

```
<label for="Text">Menu</label>
<br />
<label for="Price">Price</label>
<br />
<label for="Date">Date</label>
```

## 使用输入标记辅助程序

HTML 标签通常与输入元素相关联。以下代码片段展示了使用带有标记辅助程序的输入元素生成的内容（代码文件 MVCsSampleApp/Views/TagHelpers/InputHelper.cshtml）：

```
<div>
<label asp-for="Text"></label>
<input asp-for="Text"/>
</div>
<div>
<label asp-for="Price"></label>
<input asp-for="Price" />
</div>
<div>
<label asp-for="Date"></label>
<input asp-for="Date" />
</div>
```

检查生成的 HTML 代码结果会发现，输入类型标记辅助程序会根据属性类型创建 type 属性，并且还会应用 DataType 特性。Price 属性的类型为 double，因此生成 number 输入类型。由于 Date 属性应用了值为 DataType.Date 的 DataType 特性，因此输入类型为 date。此外，你还可以看到 data-val-annotations、data-val-length-max 和 data-val-required 等属性，它们是因为特性而创建的：

```
<div>
<label for="Text">Text</label>
<input type="text" data-val="true"
data-val-length="The field Text must be a string with a maximum length of 50."
data-val-length-max="50" data-val-required="The Text field is required."
id="Text" name="Text"
value="Schweinsbraten mit Knödel und Sauerkraut" />
</div>
<div>
<label for="Price">Price</label>
<input type="text" data-val="true"
data-val-number="The field Price must be a number."
data-val-required="The Price field is required." id="Price"
name="Price" value="6.9" />
</div>
<div>
<label for="Date">Date</label>
<input type="date" data-val="true"
data-val-required="The Date field is required." id="Date" name="Date"
value="2018-10-05" />
</div>
```

现代浏览器为 HTML 5 输入控件（例如日期控件）提供了特殊的外观。Microsoft Edge 的输入日期控件如图 31-10 所示。在其他浏览器中外观不同。

![](img/f39ef1cbdb002552be11a83e02969baf_1068_0.png)

图 31-10

## 使用带验证的表单

要将数据发送到服务器，输入字段需要包含在表单中。表单的标记辅助程序使用 asp-method 和 asp-controller 定义 action 属性。使用输入控件时，你已看到验证信息由这些控件定义。需要显示验证错误。为了显示，验证消息标记辅助程序使用 asp-validation-for 扩展 span 元素（代码文件 MVCsSampleApp/Views/TagHelpers/FormHelper.cshtml）：

```
<form method="post" asp-method="FormHelper">
    <input asp-for="Id" hidden="hidden" />
    <br />
    <label asp-for="Text"></label>
    <div>
        <input asp-for="Text" />
        <span asp-validation-for="Text"></span>
    </div>
    <br />
    <label asp-for="Price"></label>
    <div>
        <input asp-for="Price" />
        <span asp-validation-for="Price"></span>
    </div>
</div>
<br />
<label asp-for="Date"></label>
<div>
    <input asp-for="Date" />
    <span asp-validation-for="Date"></span>
```

