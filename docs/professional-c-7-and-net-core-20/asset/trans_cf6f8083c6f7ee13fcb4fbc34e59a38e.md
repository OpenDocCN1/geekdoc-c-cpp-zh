

除了数据类型，你还可以为最小值、最大值、范围以及具有最小和最大长度的字符串指定约束。如果链接应仅启用数字（例如，访问带有产品编号的产品），则正则表达式 \d+ 匹配任意数量的数字，但必须至少匹配一个。

```
app.UseMvc(routes => routes.MapRoute(
    name: "products",
    template: "{controller=Action}/{productId}",
    defaults: new { controller = "Home", action = "Index" },
    constraints: new { productId = "\d{4}" }
));
```

> 注意 既然有了所有这些约束，你就不应该使用约束进行输入验证。约束可用于选择路由，这也是它们应有的用途。如果约束不匹配，将检查下一条路由是否匹配。如果没有路由匹配，将返回 HTTP 状态代码 404（未找到）。输入验证将在本章后面的“从客户端接收数据”部分中讨论。

现在你已经了解了路由如何指定使用的控制器和控制器的操作。下一节“创建控制器”介绍了控制器的详细信息。

## 创建控制器

控制器响应用户的请求并发送响应。如本节所述，不需要视图。

使用 ASP.NET Core MVC 有一些约定。约定优于配置。使用控制器时，你也会看到一些约定。控制器位于 Controllers 目录中，控制器类的名称必须以 Controller 结尾。

在创建第一个控制器之前，先创建 Controllers 目录。然后，在解决方案资源管理器中选择该目录，从上下文菜单中选择“添加 ➤ 新建项”，并选择 MVC 控制器类项模板。将为指定的路由创建 HomeController。

生成的代码包含一个派生自基类 Controller 的 HomeController 类。该类还包含与 Index 操作对应的 Index 方法。当你请求路由定义的操作时，将调用控制器中的一个方法（代码文件 MVCsampleApp/Controllers/HomeController.cs）：

```
public class HomeController : Controller
{
    public IActionResult Index() => View();
}
```

## 理解操作方法

控制器包含操作方法。下面的代码片段中的 Hello 方法是一个简单的操作方法（代码文件 MVCsampleApp/Controllers/HomeController.cs）：

```
public string Hello() => "Hello, ASP.NET Core MVC";
```

你可以使用链接 http://localhost:4944/Home/Hello 调用 Home 控制器中的 Hello 操作。当然，端口号取决于你的设置，你可以在项目设置中使用 Web 属性对其进行配置。当你从浏览器打开此链接时，控制器仅返回字符串 Hello, ASP.NET Core MVC；没有 HTML——只是一个字符串。浏览器显示该字符串。

操作可以返回任何内容——例如，图像的字节、视频、XML 或 JSON 数据，或者当然，HTML。视图对返回 HTML 非常有帮助。

### 使用参数

你可以声明带有参数的操作方法，如下面的代码片段所示（代码文件 MvcSampleApp/Controllers/HomeController.cs）：

```csharp
public string Greeting(string name) =>
    HtmlEncoder.Default.Encode($"Hello, {name}!");
```

有了此声明，可以调用 Greeting 操作方法来请求此 URL，以在 URL 中传递 name 参数的值：http://localhost:4994/Home/Greeting?name=Stephanie.

要使用更易记忆的链接，可以使用路由信息来指定参数。Greeting2 操作方法指定名为 id 的参数。

```csharp
public string Greeting2(string id = "") =>
    HtmlEncoder.Default.Encode($"Hello, {id}!");
```

这与默认路由 {controller}/{action}/{id}? 匹配，其中 id 指定为可选参数。现在你可以使用此链接，且 id 参数包含字符串 Matthias：http://localhost:4994/Home/Greeting2/Matthias.

你还可以声明带有任意数量参数的操作方法。例如，可以向 Home 控制器添加带有两个参数的 Add 操作方法，如下所示：

```csharp
public int Add(int x, int y) => x + y;
```

你可以使用 URL http://localhost:4994/Home/Add?x=4&y=5 调用此操作，以填充 x 和 y 参数。

使用多个参数时，还可以定义路由以通过不同的链接传递值。下面的代码片段显示在路由表中定义的其他路由，用于指定多个参数来填充变量 x 和 y，并且仅允许最多三位数字（代码文件 MvcSampleApp/Startup.cs）：

```csharp
app.UseMvc(routes =>
{
    routes.MapRoute(
        name: "AddRoute",
        template: "{controller}/{action}/{id?}",
        defaults: new { controller = "Home", action = "Index" }
    );
    routes.MapRoute(
        name: "MultipleParameters",
        template: "{controller}/{action}/{x:int}/{y:int}",
        defaults: new { controller = "Home", action = "Add" },
        constraints: new { x = @"\\d{1,3}", y = @"\\d{1,3}" }
    );
});
```

现在你可以使用此 URL 调用与之前相同的操作：http://localhost:4994/Home/Add/7/2.

> 注意 本章后面的“将数据传递到视图”部分中，你将了解如何使用自定义类型的参数以及如何将客户端的数据映射到属性。

### 返回数据

到目前为止，你从控制器只返回了字符串值。通常，返回实现 IActionResult 接口的对象。

下面是使用 ResultController 类的几个示例。第一个代码片段使用 ContentResult 类返回简单文本内容。与创建 ContentResult 类的实例并返回该实例不同，你可以使用基类 Controller 中的方法来返回 ActionResult。在以下示例中，使用 Content 方法返回文本内容。Content 方法允许指定内容、MIME 类型和编码（代码文件 MVCSampleApp/Controllers/ResultController.cs）：

```
public IActionResult ContentDemo() =>
    Content("Hello World", "text/plain");
```

要返回 JSON 格式的数据，可以使用 Json 方法。下面的示例代码创建一个 Menu 对象：

```
public IActionResult JsonDemo()
{
    var m = new Menu
    {
        Id = 3,
        Text = "Grilled sausage with sauerkraut and potatoes",
        Price = 12.90,
        Date = new DateTime(2018, 3, 31),
        Category = "Main"
    };
    return Json(m);
}
```

Menu 类在 Models 目录中定义，定义了一个带有几个属性的简单 POCO 类（代码文件 MVCSampleApp/Models/Menu.cs）：

```
public class Menu
{
    public int Id { get; set; }
    public string Text { get; set; }
    public double Price { get; set; }
    public DateTime Date { get; set; }
    public string Category { get; set; }
}
```

客户端在响应正文中看到此 JSON 数据，JSON 数据可以轻松作为 JavaScript 对象使用：

```
{"id":3,"text":"Grilled sausage with sauerkraut and potatoes","price":12.9,"date":"2018-03-31T00:00:00","category":"Main"}
```

使用 Controller 类的 Redirect 方法，客户端接收 HTTP 重定向请求。收到重定向请求后，浏览器请求其收到的链接。Redirect 方法返回 RedirectResult（代码文件 MVCSampleApp/Controllers/ResultController.cs）：

```
public IActionResult RedirectDemo() =>
    Redirect("https://www.chinomiation.com");
```

你还可以通过指定重定向到另一个控制器和操作来构建发送到客户端的重定向请求。RedirectToRoute 返回 RedirectToRouteResult，它允许指定路由名称、控制器、操作和参数。这会构建一个链接，该链接通过 HTTP 重定向请求返回到客户端：

```
public IActionResult RedirectRouteDemo() =>
    RedirectToRoute(new { controller = "Home", action="Hello"});
```

Controller 基类的 File 方法定义了返回不同类型的多个重载。此方法可以返回 FileContentResult、FileStreamResult 和 VirtualFileResult。不同的返回类型取决于使用的参数——例如，VirtualFileResult 使用字符串，FileStreamResult 使用 Stream，FileContentResult 使用字节数组。

