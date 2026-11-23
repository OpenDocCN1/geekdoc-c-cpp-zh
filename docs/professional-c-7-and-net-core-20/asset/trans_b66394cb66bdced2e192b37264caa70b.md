

```
Category = "Vegetarian"
new Menu
{
    Id = 3,
    Text = "Fränkler Bauernrööst'li mit Spiegelai und Krautsalat",
    Price = 8.5,
    Date = new DateTime(2018, 10, 7),
    Category = "Vegetarian"
});
});
```

TableTagHelper 标记帮助器类通过 HTML table 元素激活。与之前使用标记元素的示例不同，此帮助器与有效的 HTML 元素一起使用。HtmlTargetElement 指定应用此帮助器的 table 元素，以及 items 属性。此属性用于设置 Items 属性，如 HtmlTargetAttributeName 属性所指定（代码文件 TagHelperSamples/TableTagHelper.cs）：

```
[HtmlTargetElement("table", Attributes = ItemsAttributeName)]
public class TableTagHelper : TagHelper
{
    private const string ItemsAttributeName = "items";

    [HtmlAttributeName(ItemsAttributeName)]
    public IEnumerable<object> Items { get; set; }

    //...
}
```

标记帮助器的核心在于 Process 方法。这次可以使用此方法的同步变体，因为实现中未使用异步方法。通过 Process 方法的参数，你会收到一个 TagHelperContext：此上下文包含应用标记帮助器的 HTML 元素的所有属性以及所有子元素。使用标记帮助器时指定的 table 元素，行和列可能已经定义，你可以将结果与现有内容合并。在此示例中，此内容被忽略；你只需定义从模型中获取的内容作为结果。结果需要写入第二个参数，即 TagHelperOutput 对象。为创建 HTML 代码，使用 TagBuilder 类型。TagBuilder 有助于创建带有属性的 HTML 元素，并处理闭合元素。要向 TagBuilder 添加属性，请使用 MergeAttributes 方法。此方法需要一个包含所有属性名称及其值的字典。此字典通过使用 LINQ 扩展方法 ToDictionary 创建。使用 Where 方法，会获取 table 元素的所有现有属性（items 属性除外）。items 属性用于通过标记帮助器定义项，但在客户端上不再需要：

```
public override void Process(TagHelperContext context, TagHelperOutput output)
{
    if (context == null) throw new ArgumentNullException(nameof(context));
    if (output == null) throw new ArgumentNullException(nameof(output));

    var table = new TagBuilder("table");
    table.GenerateId(context.UniqueId, "id");
    var attributes = context.AllAttributes
        .Where(a => a.Name != ItemsAttributeName)
        .ToDictionary(a => a.Name, a => a.Value);
    table.MergeAttributes(attributes);

    PropertyInfo[] properties = CreateHeading(table);
    //...
}
```

> **注意** LINQ 在第 12 章“语言集成查询”中进行说明。

接下来，使用 CreateHeading 方法在表中创建第一行。此第一行包含 table 元素的子元素 tr，并且为每个属性包含 th（表标题）元素。要获取所有属性名称，请调用 First 方法以检索集合的第一个对象。你使用反射访问此实例的属性，在 Type 对象上调用 GetProperties 方法，并将属性名称写入 th HTML 元素的内部文本中：

```
private PropertyInfo[] CreateHeading(TagBuilder table)
{
    var tr = new TagBuilder("tr");
    var heading = Items.First();
    PropertyInfo[] properties = heading.GetType().GetProperties();
    foreach (var prop in properties)
    {
        var th = new TagBuilder("th");
        th.InnerHtml.Append(prop.Name);
        tr.InnerHtml.AppendHtml(th);
    }
    table.InnerHtml.AppendHtml(tr);
    return properties;
}
```

Process 方法的最后部分遍历集合中的所有项，并为每个项创建更多行（tr）。对于每个属性，会添加一个 td 元素，并将属性值写入内部文本。最后，将创建的 table 元素的内部 HTML 代码写入输出：

```
foreach (var item in Items)
{
    var tr = new TagBuilder("tr");
    foreach (var prop in properties)
    {
        var td = new TagBuilder("td");
        td.InnerHtml.Append(prop.GetValue(item).ToString());
        tr.InnerHtml.AppendHtml(td);
    }
    table.InnerHtml.AppendHtml(tr);
}
Output.Content.Append(table.InnerHtml);
}
```

创建标记帮助器后，创建视图变得非常简单。定义模型后，通过 addTagHelper 传递程序集名称来引用标记帮助器。当你使用 items 属性定义 HTML 表时，标记帮助器本身会被实例化（代码文件 MvcSampleApp/Views/TagHelpers/CustomHelper.cshtml）：

```
@model IEnumerable<Menu>
@addTagHelper *, MvcSampleApp
<table items="Model" class="sample"></table>
```

运行应用程序时，你看到的表格应与图 31-14 所示的一样。创建标记帮助器后，使用起来非常简单。使用 CSS 定义的所有格式仍然适用，因为定义的 HTML 表的所有属性仍然存在于生成的 HTML 输出中。

![](img/f39ef1cbdb002552be11a83e02969baf_1076_0.png)

图 31-14

## 实现操作筛选器

ASP.NET Core MVC 在许多领域都可扩展。例如，你可以实现控制器工厂来搜索并实例化控制器（接口 IControllerFactory）。控制器实现 IController 接口。查找控制器中的操作方法通过使用 IActionInvoker 接口来解决。你可以使用派生自 ActionMethodSelectorAttribute 的特性类来定义允许的 HTTP 方法。将 HTTP 请求映射到参数的模型绑定器可以通过实现 IModelBinder 接口来自定义。模型绑定器可以使用值提供程序从 HTTP 请求中提取数据。你可以使用实现 IViewCollectionModelBinder 接口类型的不同引擎。你可以使用实现 IViewEngine 接口的不同引擎。本章使用 Razor 视图引擎。你还可以使用 HTML 帮助器、标记帮助器和操作筛选器进行自定义。大多数扩展点超出了本书的范围，但操作筛选器是你可能会实现或使用的内容，因此在此进行介绍。

操作筛选器在操作执行之前和之后被调用。它们使用特性分配给控制器或控制器的操作方法。操作筛选器通过创建派生自基类 ActionFilterAttribute 的类来实现。使用此类，可以重写基类成员 OnActionExecuting、OnActionExecuted、OnResultExecuting 和 OnResultExecuted。OnActionExecuting 在调用操作方法之前被调用，OnActionExecuted 在操作方法完成时被调用。之后，在返回结果之前，会调用方法 OnResultExecuting，最后调用 OnResultExecuted。

在这些方法中，你可以访问 Request 对象以检索调用者的信息。使用 Request 对象，你可以根据浏览器决定某些操作，可以访问路由信息，可以动态更改视图结果，等等。代码片段从路由信息中访问变量 language。要将此变量添加到路由，你可以更改路如前面在本章“定义路由”部分中所述。通过添加带有路由信息的语言变量，你可以使用 RouteData.Values 访问 URL 中提供的值，如以下代码片段所示。你可以使用检索到的值更改用户的区域性：

```
public class languageAttribute : ActionFilterAttribute
{
    private string _language = null;

    public override void OnActionExecuting(ActionExecutingContext filterContext)
    {
        _language = filterContext.RouteData.Values["language"] == null ?
            null : filterContext.RouteData.Values["language"].ToString();
        //...
    }

    public override void OnResultExecuting(ResultExecutingContext filterContext)
    {
    }
}
```

> **注意** 全球化和本地化、设置区域性以及其他区域特定内容在第 27 章“本地化”中进行说明。

使用创建的操作筛选器特性类，你可以如以下代码片段所示将特性应用于控制器。将特性与类一起使用时，特性类的成员会在每个操作方法中被调用。或者，你也可以将特性应用于操作方法，这样成员仅在调用操作方法时才会被调用：

```
[Language]
public class HomeController : Controller
{
}
```

ActionFilterAttribute 实现多个接口：IActionFilter、IAsyncActionFilter、IResultFilter、IAsyncResultFilter、IFilter 和 IOrderedFilter。

ASP.NET Core MVC 包含一些预定义的操作筛选器，例如要求 HTTPS 的筛选器、授权调用者的筛选器、处理错误的筛选器或缓存数据的筛选器。

使用 Authorize 特性将在本章后面的“身份验证和授权”部分中介绍。

## 创建数据驱动的应用程序

现在你已经阅读了 ASP.NET Core MVC 的所有基础知识，是时候了解使用 Entity Framework Core 的数据驱动应用程序了。在这里，你可以看到 ASP.NET Core MVC 与数据访问结合提供的功能。

> **注意** Entity Framework Core (EF Core) 在第 26 章“Entity Framework Core”中进行了详细介绍。

示例应用程序 MenuPlanner 用于在数据库中维护餐厅菜单条目。只有经过身份验证的帐户才能执行数据库条目的维护操作。未经过身份验证的用户也应能够浏览菜单。

此项目使用 ASP.NET Core Web 应用程序模板创建。对于身份验证，你使用默认的“单个用户帐户”选择，并选择“在应用中存储用户帐户”。此项目模板为 ASP.NET Core MVC 和控制器添加了多个文件夹，包括 HomeController 和 AccountController。它还添加了多个脚本库。

