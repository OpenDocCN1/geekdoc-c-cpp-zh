

使用命令行参数 -a 执行此代码应产生以下输出：

```
Response Status Code: 200 OK
Received payload of 379 characters
<?xml version="1.0" encoding="utf-8"?>
<r ... >
```

NOTE 由于 HttpClient 类在调用 GetAsync 方法时使用了 await 关键字，调用线程已返回并可以执行其他工作。当 GetAsync 方法的结果可用时，一个线程将继续执行该方法，并将响应写入 response 变量。await 关键字在第 15 章“异步编程”中解释；创建和使用任务在第 21 章“任务与并行编程”中解释。

## 抛出异常

默认情况下，如果 HttpClient 类的 GetAsync 方法调用失败，不会生成异常。可以通过与 HttpResponseMessage 一起调用 EnsureSuccessStatusCode 方法轻松更改此行为。该方法检查 IsSuccessStatusCode 是否为 false，如果不是，则抛出异常（代码文件 HttpClientSamples/HttpClientSamples.cs）：

```
private async Task GetDataWithExceptionsAsync()
{
    try
    {
        HttpResponseMessage response = await HttpClient.GetAsync(IncorrectUrl);
        response.EnsureSuccessStatusCode();
        Console.WriteLine($"Response Status Code: {(int)response.StatusCode} " +
            $"{response.ReasonPhrase}");
        string responseBodyAsText =
            await response.Content.ReadAsStringAsync();
        Console.WriteLine($"Received payload of {responseBodyAsText.Length} characters");
        Console.WriteLine();
        Console.WriteLine(responseBodyAsText);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"{ex.Message}");
    }
}
```

## 传递标头

发出请求时，您未设置或更改任何标头，但 HttpClient 上的 DefaultRequestHeaders 属性使您可以做到这一点。您可以使用 Add 方法将标头添加到集合中。设置标头值后，该标头和标头值将随 HttpClient 实例发送的每个请求一起发送。

默认情况下，响应内容将采用 XML 格式。您可以通过向请求添加 Accept 标头来使用 JSON。在调用 GetAsync 之前添加以下行，内容将以 JSON 格式返回：

```
client.DefaultRequestHeaders.Add("Accept", "application/json;odata=verbose");
```

添加和删除标头并运行示例将生成 XML 和 JSON 格式的内容。

从 DefaultRequestHeaders 属性返回的 HttpRequestHeaders 对象具有多个辅助属性：许多标准标头。您可以从这些属性读取标头值，但它们是只读的。要设置值，需要使用 Add 方法。在代码片段中，添加了 HTTP Accept 标头。根据服务器接收到的 Accept 标头，服务器可以根据客户端的需求返回不同的数据格式。当您发送 Accept 标头 application/json 时，客户端会通知服务器它接受 JSON 格式的数据。标头信息通过 ShowHeaders 方法显示，该方法在从服务器接收响应时也会调用（代码文件 HttpClientSample/HttpClientSample.cs）：

```csharp
public Task GetDataWithHeadersAsync()
{
    try
    {
        HttpClient.DefaultRequestHeaders.Add("Accept",
            "application/json;odata=verbose");
        ShowHeaders("Request Headers:", HttpClient.DefaultRequestHeaders);

        HttpResponseMessage response = await client.GetAsync(NorthwindUrl);
        HttpClient.EnsureSuccessStatusCode(response);
        ShowHeaders("Response Headers:", response.Headers);
        //...
    }
}
```

与前面的示例不同，添加了 ShowHeaders 方法，它将 HttpHeaders 对象作为参数。HttpHeaders 是 HttpRequestHeaders 和 HttpResponseHeaders 的基类。专用类都添加了辅助属性以直接访问标头。HttpHeader 对象定义为 KeyValuePair<string, IEnumerable<string>>。这意味着集合中的每个标头可以有多个值。因此，如果要更改标头中的值，需要先删除原始值，然后添加新值。

ShowHeaders 函数非常简单。它遍历 HttpHeaders 中的所有标头。枚举器返回 KeyValuePair<string, IEnumerable<string>> 元素，并显示每个键的值的字符串化版本：

```csharp
public void ShowHeaders(string title, HttpHeaders headers)
{
    Console.WriteLine(title);
    foreach (var header in headers)
    {
        string value = string.Join(" ", header.Value);
        Console.WriteLine($"Header: {{header.Key}} Value: {{value}}");
    }
    Console.WriteLine();
}
```

运行此代码将显示请求的所有标头：

- 请求标头：
- 标头: Accept: 值: application/json; odata=verbose
- 标头: Cache-Control 值: private
- 标头: Date 值: Thu, 31 Aug 2017 09:58:09 GMT
- 标头: Server 值: Microsoft-IIS/8.0
- 标头: Set-Cookie 值: ...
- 标头: Vary 值: *
- 标头: DataServiceVersion 值: 2.0;
- 标头: X-AspNet-Version 值: 4.0.30319
- 标头: X-Powered-By 值: ASP.NET
- 标头: Access-Control-Allow-Origin 值: *
- 标头: Access-Control-Allow-Methods 值: GET
- 标头: Access-Control-Allow-Headers 值: Accept, Origin, Content-Type, MaxDataServiceVersion
- 标头: Access-Control-Expose-Headers 值: DataServiceVersion

由于客户端现在请求 JSON 数据，服务器返回 JSON，您还可以看到以下信息：

```
Response Status Code: 200 OK
Received payload of 551 characters
{"d":{"results":[{"__metadata":{"id":"+http://services.odata.org/Northwind/
Northwind.svc/Regions(1)","uri":".
```

## 访问内容

前面的代码片段已向您展示如何访问 Content 属性以检索字符串。响应中的 Content 属性返回一个 HttpContent 对象。要从 HttpContent 对象获取数据，需要使用所提供的方法之一。在示例中，使用了 ReadAsStringAsync 方法。它返回内容的字符串表示形式。顾名思义，这是一个异步调用。除了使用 async 关键字外，还可以使用 Result 属性。调用 Result 属性会阻塞调用直到完成，然后继续执行。

从 HttpContent 对象获取数据的其他方法包括 ReadAsByteArrayAsync（返回数据的字节数组）和 ReadAsStreamAsync（返回流）。您还可以使用 LoadIntoBufferAsync 将内容加载到内存缓冲区中。

Headers 属性返回 HttpContentHeaders 对象。其工作方式与前面示例中的请求和响应标头完全相同。

> NOTE 除了使用 HttpClient 和 HttpContent 类的 GetAsync 和 ReadAsStringAsync 方法外，HttpClient 类还提供 GetStringAsync 方法，该方法返回字符串而无需调用两个方法。但是，使用此方法时，您对错误状态和其他信息的控制较少。

> NOTE 流在第 22 章“文件和流”中解释。

## 使用 HttpMessageHandler 自定义请求

HttpClient 类可以将 HttpMessageHandler 作为参数传递给其构造函数。这使您可以自定义请求。您可以传递 HttpClientHandler 的实例。可以为 ClientCertificates、Pipelining、CachePolicy、ImpersonationLevel 等内容设置众多属性。

使用下一个代码片段，将实例化 SampleMessageHandler 并将其传递给 HttpClient 构造函数：（代码文件 HttpClientSample/HttpClientSamples.cs）：

```
private HttpClient _httpClientWithMessageHandler;
public HttpClient HttpClientWithMessageHandler =>
```

