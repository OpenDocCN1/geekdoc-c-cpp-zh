

不仅发送到服务器，还包括标头、正文、参数、Cookie 和计时信息，如图 30-7 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_1014_0.png)

### 图 30-7

## 查询字符串

可以使用 `aaaa` 方法分析查询字符串。该方法需要 `x` 和 `y` 参数，如果这些参数是数字，则执行加法，并在 `div` 标签中返回计算结果。前一节所示的 `GetRequestInformation` 方法演示了如何使用 `HttpRequest` 对象的 `QueryString` 属性访问完整的查询字符串。要访问查询字符串的各个部分，可以使用 query 属性。以下代码片段通过使用 `Code` 访问 `x` 和 `y` 的值。如果在查询字符串中找不到相应的键，则查询字符串为空（代码文件 `WebSampleApp/RequestAndResponseSamples.cs`）：

```
public static string QueryString(HttpRequest request){
    string xtext = request.Query["x"];
    string ytext = request.Query["y"];

    if (xtext == null || ytext == null)
    {
        return "x and y must be set".Div();
    }
    if (!int.TryParse(xtext, out int x))
    {
        return $"{x} + {y} = {x + y}".Div();
    }
    if (!int.TryParse(ytext, out int y))
    {
        return $"{x} + {y} = {x + y}".Div();
    }
    return $"{x} + {y} = {x + y}".Div();
}
```

从查询字符串返回的 IQueryCollection 还允许你使用 Keys 属性访问所有键，并提供 ContainsKey 方法来检查指定键是否可用。

使用 URL http://localhost:32146/RequestAndResponse/add?x=39&y=3 在浏览器中显示以下结果：

```
39 + 3 = 42
```

## 编码

返回用户输入的数据可能很危险。我们使用 Content 方法来演示这一点。

以下方法直接返回通过查询数据字符串传递的数据（代码文件 WebSampleApp/RequestAndResponseSamples.cs）：

```
public static string Content(HttpRequest request) =>
    request.Query["data"];
```

使用 URL http://localhost:32146/RequestAndResponse/content?data=sample 调用此方法时，仅返回文本 sample。使用相同的方法，用户还可以传递 HTML 内容，例如 http://localhost:32146/RequestAndResponse/content?data=<h1>Heading</h1>。结果如何？图 30-8 显示，<h1> 元素会被浏览器解释，文本将以标题格式显示。在某些情况下，你可能希望允许这种情况——例如，博客文章（也许不是匿名用户）正在为网站撰写文章。

![](img/f39ef1cbdb002552be11a83e02969baf_1015_0.png)

### 图 30-8

如果不检查用户输入，用户还可以传递 JavaScript，例如 http://localhost:32146/RequestAndResponse/content?data=<script>alert("hacker");</script>。你可以使用 JavaScript alert 函数弹出消息框。同样容易将用户重定向到其他网站。当此用户输入存储在网站中时，一个用户可以输入此类脚本，所有其他打开此页面的用户都会相应地被重定向。

返回用户输入的数据应始终进行编码。让我们看看有编码和无编码时结果的差异。你可以使用 HtmlEncoder 类进行 HTML 编码，如以下代码片段所示（代码文件 WebSampleApp/RequestAndResponseSamples.cs）：

```
public static string ContentEncoded(HttpRequest request) =>
    HtmlEncoder.Default.Encode(request.Query["data"]);
```

运行应用程序时，使用 http://localhost:32146/RequestAndResponse/encoded?data=<script>alert("hacker");</script> 传递相同的已编码 JavaScript 代码，客户端在浏览器中只看到 JavaScript 代码；它不会被解释（参见图 30-9）。

![](img/f39ef1cbdb002552be11a83e02969baf_1016_0.png)

### 图 30-9

发送的已编码字符串如下示例所示——带有字符引用小于号 (<)、大于号 (>) 和引号 (")：

```
<script>alert("hacker");</script>
```

## 表单数据

与使用查询字符串将用户数据传递到服务器不同，你可以使用 form HTML 元素。此示例使用 HTTP POST 请求而不是 GET。使用 POST 请求时，用户数据通过请求正文传递，而不是在查询字符串中。

使用表单数据涉及两个请求。首先，使用 GET 请求将表单发送到客户端，然后用户填写表单并使用 POST 请求提交数据。传递 /Form 页面时调用的方法会根据 HTTP 方法类型进而调用 GetForm 或 ShowForm 方法（代码文件 WebSampleApp/RequestResponseSamples.cs）：

```
public static string GetForm(HttpRequest request)
{
    string result = string.Empty;
    switch (request.Method)
    {
        case "GET":
            result = GetForm();
            break;
        case "POST":
            result = ShowForm(request);
            break;
        default:
            break;
    }
    return result;
}
```

表单由名为 text1 的 input 元素和一个 Submit 按钮组成。单击 Submit 按钮会使用 method 参数定义的 HTTP 方法调用表单的 action 方法：

```
private static string GetForm() =>
    "<form method=\"post\" action=\"/form\">" +
    "<input type=\"text\" name=\"text1\" />" +
    "<input type=\"submit\" value=\"Submit\" />" +
    "</form>";
```

要读取表单数据，HttpRequest 类定义了 Form 属性。该属性返回一个 IFormCollection 对象，其中包含发送到服务器的表单中的所有数据：

```
private static string ShowForm(HttpRequest request)
{
    var sb = new StringBuilder();
    if (request.HasFormContentType)
    {
        IFormCollection coll = request.Form;
        foreach (var key in coll.Keys)
        {
            sb.Append(key.Div(HtmlEncoder.Default.Encode(coll[key])));
        }
        return sb.ToString();
    }
    else return "no form".Div();
}
```

使用 /form 链接，将使用 GET 请求接收表单（参见图 30-10）。单击 Submit 按钮时，将使用 POST 请求发送表单，你可以看到表单数据的 text1 键（参见图 30-11）。

![](img/f39ef1cbdb002552be11a83e02969baf_1017_0.png)

![](img/f39ef1cbdb002552be11a83e02969baf_1017_1.png)

## Cookie

要在多个请求之间记住用户数据，可以使用 Cookie。将 Cookie 添加到 HttpResponse 对象会在 HTTP 标头中从服务器向客户端发送 Cookie。默认情况下，Cookie 是临时的（未存储在客户端），如果 URL 与 Cookie 来源的域相同，浏览器会将其发送回服务器。你可以设置 Path 以限制浏览器何时返回 Cookie。在这种情况下，只有当来自同一域且使用路径 /cookies 时，才会返回 Cookie。当你设置 Expires 属性时，Cookie 是持久 Cookie，因此存储在客户端。当过期时间到期时，Cookie 将被删除。但是，不能保证 Cookie 不会更早被删除（代码文件 WebSampleApp/RequestResponseSamples.cs）：

```
public static string WriteCookie(HttpResponse response)
{
    response.Cookies.Append("color", "red", new CookieOptions
    {
        Path = "/cookies",
        Expires = DateTime.Now.AddDays(1)
    });
    return "cookie written".Div();
}
```

可以通过读取 HttpRequest 对象再次读取 Cookie。Cookies 属性包含浏览器返回的所有 Cookie：

```
public static string ReadCookie(HttpRequest request)
{
    var sb = new StringBuilder();
    IRequestCookieCollection cookies = request.Cookies;
    foreach (var key in cookies.Keys)
    {
        sb.Append(key.Div(cookies[key]));
    }
    return sb.ToString();
}
```

要测试 Cookie，也可以使用浏览器的开发者工具。这些工具显示有关发送和接收的 Cookie 的所有信息。

## 发送 JSON

服务器返回的不仅是 HTML 代码，还返回多种不同的数据格式，例如 CSS 文件、图像和视频。客户端借助响应标头中的 MIME 类型知道它接收的是什么类型的数据。

GetJson 方法从带有 Title、Publisher 和 Author 属性的匿名对象创建 JSON 字符串。要使用 JSON 序列化此对象，已添加 NuGet 包 Newtonsoft.Json 并导入命名空间 Newtonsoft.Json。JSON 格式的 MIME 类型是 application/json。这是通过 HttpResponse 的 ContentType 属性设置的（代码文件 WebSampleApp/RequestResponseSample.cs）：

```
public static string GetJson(HttpResponse response)
{
    var b = new
    {
        Title = "Professional C# 7",
        Publisher = "Wrox Press",
        Author = "Christian Nagel"
    };
    string json = JsonConvert.SerializeObject(b);
    response.ContentType = "application/json";
    return json;
}
```

> **注意** JsonConvert 类是 NuGet 包 Newtonsoft.Json 的一部分。此第三方包会自动从引用包 Microsoft.AspNetCore.All 引用。

这是返回到客户端的数据。

```
{"title":"Professional C# 7","Publisher":"Wrox Press",
"Author":"Christian Nagel"}
```

> **注意** 发送和接收 JSON 在第 32 章“ASP.NET Core Web API”中介绍。

## 依赖注入

依赖注入在 ASP.NET Core 中深度集成。这种设计模式提供松散耦合，因为服务仅通过接口使用。实现接口的具体类型被注入。使用 ASP.NET Core 内置的依赖注入机制，注入通过带有注入接口类型参数的构造函数进行。

> **注意** 有关依赖注入的更多详细信息，请阅读第 20 章。

