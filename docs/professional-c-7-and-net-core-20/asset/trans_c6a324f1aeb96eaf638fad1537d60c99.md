

## 请求和响应

使用HTTP协议时，客户端向服务器发送HTTP请求。该请求会收到HTTP响应。

请求由标头组成，在许多情况下还包含发送到服务器的正文信息。服务器使用标头信息了解客户端的需求，并可根据此信息发送不同的结果。让我们来看看客户端发送了哪些信息。

要向客户端返回HTML格式的输出，Span和Div方法会创建一个HTML div元素，该元素包含带有传递参数key和value的HTML span元素（代码文件WebSampleApp/HtmlExtensions.cs）：

```
public static string Span(this string value) =>
    $"<span>{value}</span>";
public static string Div(this string key, string value) =>
    $"<div key=\"{key}\">{key}:{value.Span()}</div>";
```

方法GetRequestInformation使用HttpRequest对象来访问Scheme、Host、Path、QueryString、Method和Protocol属性（代码文件WebSampleApp/RequestAndResponseSamples.cs）：

```
public static string GetRequestInformation(HttpRequest request)
{
    var sb = new StringBuilder();
    sb.Append($"Scheme: {request.Scheme}");
    sb.Append($"Host: {request.Host.Value}");
    sb.Append($"Path: {request.Path}");
    sb.Append($"Query String: {request.QueryString.HasValue ? request.QueryString.Value : "no query string"}");
    sb.Append($"method: {request.Method}");
    sb.Append($"protocol: {request.Protocol}");
    return sb.ToString();
}
```

本节演示示例代码的所有请求都通过将路径/RequestAndResponse传递给服务器来提供。这就是为什么Map方法在Startup类的Configure方法中定义的原因：

```
app.Map("/RequestAndResponse", app1 =>
{
    app1.Run(async context =>
    {
    //...
    })
})
```

注意 使用Map方法的路由将在本章后面的“简单路由”部分中解释。

Run方法的实现会调用GetRequestInformation方法，并通过HttpContext的Request属性传递HttpRequest。结果被写入Response对象（代码文件WebSampleApp/Startup.cs）：

```
app1.Run(async context =>
{
    await context.Response.WriteAsync(
        RequestAndResponseSamples.GetRequestInformation(context.Request));
});
```

启动程序并访问http://localhost:32146/RequestAndResponse/将产生以下信息：

```
scheme: http
host: localhost:32146
path: /
query string: no query string
method: GET
protocol: HTTP/1.1
```

向请求添加路径，例如http://localhost:32146/RequestAndResponse/Index，将设置路径值：

```
scheme: http
host: localhost:32146
path: /Index
query string: no query string
method: GET
protocol: HTTP/1.1
```

当你添加查询字符串，例如http://localhost:32146/RequestAndResponse/Sub?x=3&y=5时，访问属性QueryString会显示查询字符串：

```
query string: ?x=3&y=5
```

在下一个代码片段中，你使用HttpRequest的Path属性来创建轻量级自定义路由。根据客户端设置的路径，将调用不同的方法（代码文件WebSampleApp/Startup.cs）：

```
app.Run(async (context) =>
{
    context.Response.ContentType = "text/html";
    string result = string.Empty;
    switch (context.Request.Path.Value.ToLower())
    {
        case "/header":
            result = RequestAndResponseSamples.GetHeaderInformation(context.Request);
            break;
        case "/add":
            result = RequestAndResponseSamples.QueryString(context.Request);
            break;
        case "/content":
            result = RequestAndResponseSamples.Content(context.Request);
            break;
        case "/encoded":
            result = RequestAndResponseSamples.ContentEncoded(context.Request);
            break;
        case "/form":
            result = RequestAndResponseSamples.GetForm(context.Request);
            break;
        case "/writecookie":
            result = RequestAndResponseSamples.WriteCookie(context.Response);
            break;
        case "/readcookie":
            result = RequestAndResponseSamples.ReadCookie(context.Request);
            break;
        case "/json":
            result = RequestAndResponseSamples.GetJson(context.Response);
            break;
        default:
            result = RequestAndResponseSamples.GetRequestInformation(context.Request);
            break;
    }
    await context.Response.WriteAsync(result);
});
```

以下各节将实现不同的方法，以显示请求标头、查询字符串等。

## 请求标头

让我们来看看客户端在HTTP标头中发送了哪些信息。要访问HTTP标头信息，HttpRequest对象定义了Headers属性。该属性类型为HeaderDictionary，包含一个带有标头名称和字符串数组值的字典。使用此信息，之前创建的GetDiv方法用于为客户端编写div元素（代码文件WebSampleApp/RequestAndResponseSamples.cs）：

```
public static string GetHeaderInformation(HttpRequest request)
{
    var sb = new StringBuilder();
    foreach (var header in request.Headers)
    {
        sb.Append($"{header.Key}: {string.Join(" ", header.Value)}");
    }
    return sb.ToString();
}
```

你看到的结果取决于你使用的浏览器。让我们比较几个。以下是来自Windows 10触摸设备上Internet Explorer 11的信息：

```
Connection: Keep-Alive
Accept: text/html,application/xhtml+xml,image/jxr,*, *
Accept-Encoding: gzip, deflate
Accept-Language: en-gb,en;q=0.5,de-AT;q=0.5,de;q=0.3
Host: localhost:32146
User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; Trident/7.0; Touch; rv:11.0)
like Gecko
X-POWERED-BY:
Request-ID: f7d3899-4436-40a2-b736-111e8f43cbef
X-Original-Proto: http
X-Original-For: 127.0.0.1:8619
```

Google Chrome版本61.0显示此信息，包括来自AppleWebKit、Chrome和Safari的版本号：

```
Connection: Keep-Alive
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,
Image/apng,*/*;q=0.8
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Host: localhost:32146
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
AppleWebKit/537.36 (KHTML, like Gecko) Chrome/62.0.3202.62 Safari/537.36
Upgrade-Insecure-Requests: 1
Ms-Aspnetcore-Token: 7fd1899-4436-40a2-b736-1118f4f3bcef3
X-Original-Proto: http
X-Original-For: 127.0.0.1:8693
```

Microsoft Edge带有此信息，包括来自AppleWebKit、Chrome、Safari和Edge的版本号：

```
Connection: Keep-Alive
Accept: text/html, application/xhtml+xml, image/jxr, */*
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.8,de-DE;q=0.5,de;q=0.3
Connection: keep-alive
Cookie: _ga=GA1.2.1066420445.1509383167
Host: localhost:32146
Referer: http://localhost:32146/
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110
Safari/537.36
Upgrade-Insecure-Requests: 1
Ms-Aspnetcore-Token: 7fd1899-4436-40a2-b736-1118f4f3bcef3
X-Original-Proto: http
X-Original-For: 127.0.0.1:8693
```

## 你可以从这些标头信息中获得什么？

Connection标头是HTTP 1.1协议的增强。使用此标头，客户端可以请求保持连接打开。通常使用HTML时，客户端会发出多个请求，例如获取图片、CSS和JavaScript文件。服务器可能会关闭请求，或者在负载过高且最好关闭连接的情况下忽略该请求。

Accept标头定义浏览器接受的MIME格式。列表按首选格式的顺序排列。根据此信息，你可以决定根据客户端的需求返回不同格式的数据。IE偏好HTML，其次是XHTML和JXR。Google Chrome有不同的列表。它偏好这些格式：HTML、XHTML、XML和WEB。使用其中一些信息时，还会定义一个量词。用于输出的浏览器在列表末尾都有'.*'以接受返回的所有数据。

Accept-Language标头信息显示用户配置的语言。使用此信息，你可以返回本地化信息。本地化在第29章“本地化”中讨论。

> 注意 在远古时代，服务器保存着浏览器功能的长列表。这些列表用于了解哪个浏览器支持哪些功能。要识别浏览器，使用浏览器的代理字符串来映射功能。随着时间的推移，浏览器通过提供错误信息说谎，或者甚至允许用户配置应使用的浏览器名称，以便获得更多功能（因为服务器上的浏览器列表通常不会更新）。在过去，Internet Explorer（IE）通常需要与所有其他浏览器不同的编程。Microsoft Edge与IE非常不同，并与其他供应商的浏览器具有更多共同功能。这就是为什么Microsoft Edge在User-Agent字符串中显示Mozilla、AppleWebKit、Chrome、Safari和Edge。最好根本不要使用此User-Agent字符串来获取可用功能列表。相反，应以编程方式检查你需要的特定功能。

迄今你看到的标头信息是浏览器为非常简单的网站发送的信息。通常会有更多细节，例如cookie、身份验证信息和自定义信息。要查看发送到和来自服务器的所有信息（包括标头信息），你可以使用浏览器的开发者工具并启动一个Network会话；你将不仅看到所有请求

