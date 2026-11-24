

当你发起 JSON 请求时，可能需要向远程服务器发送一些数据以指导响应的生成。getJSON 的第二个参数表示你打算传递的输入。示例如下：

```
var playerId = 1;
$.getJSON("yourServer/Player/Details", playerId, function(jsonData) {
    // Start using the information stored in the downloaded object here
    displayDetailsForPlayer(jsonData);
});
```

getJSON 函数会将任何输入数据作为查询字符串附加到 URL 上。如果数据不是原始类型，函数会在将其附加到 URL 之前将其转换为字符串。请求作为 HTTP GET 请求发送。

任何响应都被视为 JSON，并使用全局 $.parseJSON 函数将其解析为 JSON。回调函数接收可直接使用的解析后的数据。

## 获取 HTML

从客户端页面执行的常见操作之一是通过简单的 GET 请求下载一些 HTML。load 函数是一个实例函数（而非全局函数），你可以在包装集上调用它。该函数的签名如下：

```
$(selector).load(url, inputData, succeededCallback)
```

请注意，输入数据和回调函数均为可选。特别是，该方法会自动绑定到一个默认回调函数，该函数将下载的标记追加到包装集中的所有元素。示例如下：

```
var templateType = 1;
$("#panelAdvancedOptions").load("/template.aspx", templateType);
```

如果调用中提供了任何回调，它将在默认回调之后执行。如果包装集为空，则永远不会尝试发起调用。如果输入数据是 JavaScript 对象，请求将作为 POST 而非 GET 发送。

你不必下载提供的 URL 的全部内容。如果 URL 中包含空格，则其后的任何内容都将被解释为 jQuery 选择器。请看以下示例：

```
$("#panelAdvancedOptions").load("/template.aspx #area_1");
```

会下载整个 URL 内容，但 jQuery 随后会丢弃除 #area_1 表达式选中的 DOM 树之外的所有内容。使用 load 时，你应该意识到在解析过程中某些标记可能会被丢弃。这通常发生在 <html/> 和 <title/> 等标记上，它们通常已经是页面的一部分。

## 跨域调用

浏览器主导的请求与 Ajax 主导的请求之间最大的区别在于响应下载后会发生什么。浏览器会安全地处理响应以将其显示出来。而脚本则可能对下载的响应做任何用途——从构建看似无害的混搭应用到准备跨站点脚本攻击。出于这个原因，所有浏览器都实现了同源策略（Same-Origin Policy，SOP），这意味着脚本主导的调用只能访问提供当前页面的同一服务器。

直到 Ajax 变得像今天这样流行，才没有人抱怨过 SOP。SOP 对 Ajax 应用程序开发人员来说是一个严重的限制，因为它阻止你轻松创建混搭应用，更一般地说，阻止你从不同主机或使用不同协议的站点请求数据。多年来一直在寻找变通方法，但我们仍在寻求该问题的官方标准解决方案。W3C 有一个名为跨源资源共享（Cross-Origin Resource Sharing，CORS）的工作草案，它为浏览器和 Web 服务器之间的互操作性定义了共同基础，并使应用程序能够执行安全的跨站点数据传输。一些浏览器目前通过不同的 API 在一定程度上支持 CORS。这可能将是不久的将来的主流方法。

在等待那个方案的同时，你可能需要考虑其他方法，例如使用服务器端代理、Silverlight 或 Flash 小程序及其绕过 SOP 的变通方法，以及利用支持跨域的 HTML 标签，如 `<script>` 和 `<iframe>`。

> **注意** 说到跨域调用，这些是无需要求每个用户调整浏览器安全设置即可工作的选项。SOP 归根结底是浏览器策略，每个用户都可以通过更改浏览器的安全设置来禁用它。

## 跨域 HTML 标签

`<script>` 和 `<iframe>` 标签都可以配置为从任何站点下载资源，而不论可能设置的任何源策略。`<iframe>` 元素可以成功下载几乎任何地方的内容，但浏览器在对该内容进行脚本处理方面会应用限制性策略。如果内容来自不同域，则不允许跨帧脚本。所以你又回到了原点：你究竟如何使用下载的内容？归根结底，`<iframe>` 技巧仅在你需要以“发送即忘”的方式向跨域站点上传数据时才有帮助。

相比之下，使用 `<script>` 标签时，下载的内容仅限于 JavaScript，但可以在调用页面中自由使用。在远程服务器的一点帮助下，你可以以 JavaScript 字符串的形式从不同域下载可用数据并在客户端对其进行处理。这需要使用带填充的 JSON（JSON with Padding，JSONP）协议。JSONP 解决方案有效且支持跨浏览器，但只能在合作站点且遵守其制定的规则的前提下使用。

## JSONP 基础

支持 JSONP 的网站是指公开一个端点的网站，该端点同意返回一个带有调用调用方定义的 JavaScript 函数的填充 JSON 字符串。例如，假设 dino.com 公开了如下端点：

```
http://www.dino.com/public/getcustomer/123
```

调用时，端点返回表示对象的 JSON 字符串。如果你尝试通过 Ajax 调用刚才显示的 URL，很可能会因为 SOP 而收到“拒绝访问”错误。但是，如果在 `<script>` 标签中使用相同的 URL，你将成功下载该方法的响应，只是无法对其进行太多后续处理：

```
<script type="text/javascript" src="http://www.dino.com/public/getcustomer/123" />
```

支持 JSONP 的端点会将 JSON 输出字符串包装在对在调用方服务器上下文中本地定义的 JavaScript 函数的调用中。JSONP 输出将如下所示：

```
myHandler({ "Id" : "...", 'CompanyName' : "...", ... });
```

因为所有浏览器都会立即评估通过 `<script>` 下载的任何内容，JSONP 的诀窍在于调用一些跨域代码并在本地处理输出。这里提到的 myHandler 函数应该是由实际发起跨域 Ajax 调用的同一开发人员定义的 JavaScript 函数。

使用 JSONP，你可以找到一种方法来指示远程服务器返回一个字符串，该字符串将 JSON 数据包装在对你的 JavaScript 函数的调用中。支持 JSONP 的网站是指为你提供一种以编程方式并有文档记录的方法来指示响应必须包装在哪个 JavaScript 函数中的网站。当今大多数 JSON 网站都通过查询字符串中的临时参数允许这样做。例如，Flickr 识别 jsoncallback 参数。

## jQuery 中的 JSONP

只有在调用支持 JSONP 的服务器时，跨域调用才能成功。如果满足此条件，你可以使用许多 jQuery Ajax 函数来设置成功的跨域调用。例如，你可以使用 $.getJSON 函数，在查询字符串中追加目标 JavaScript 函数名，并跳过 jQuery 回调：

```
$.getScript("http://someserver/GetCustomer?js=myHandler", function () { })
```

你的 JavaScript 函数将负责以 JSON 格式处理查询结果。虽然这种方法功能齐全，但它有点偏离标准 jQuery 编程模型，在该模型中，回调函数定义操作结束时要执行的行为。出于这个原因，$.getJSON 函数提供生成一个预定义但随机命名的函数来绕过浏览器策略。自动生成的函数的预定义行为将只是调用回调并传递 JSON 数据。你使用以下表示法触发随机名称的生成：

```
$.getJSON("http://someserver/GetCustomer?js=", function () {
// Place your code here that processes the response
... 
})
```

查询字符串参数（示例中的 js）必须与服务器识别和支持的查询字符串参数匹配。? 占位符指示 jQuery 生成随机且唯一的名称。以下是通过 jQuery 发送的 JSONP 请求的示例标头：

```
GET /GetCustomer?js=jsonp1294078062559 HTTP/1.1
```

作为开发人员，你无法控制生成 JavaScript 函数名称的算法。但是，使用固定名称在缓存能力方面会带来一些好处。如果你使用 $.ajax 函数来安排 JSONP 调用，可以使用 jsonp 和 jsonpCallback 参数分别替换查询字符串参数名和 JavaScript 函数名。

> **重要。** 如前所述，当 jQuery 在 ASP.NET 应用程序中使用时，Microsoft 提供全面支持。Microsoft 还创建了一些组件，这些组件在 2010 年底被接受为官方 jQuery 插件。其中最大的一个——Templates 插件——已在版本 1.5 中并入主库。Templates 插件填补了客户端编程中的一个重大空白，因为它提供了一种声明基于 HTML 的数据绑定模板的方法。Ajax 调用使下载新鲜 JSON 数据变得容易，但显示原始数据从来都不容易，因为你只希望在丰富的图形布局上下文中显示数据。使用模板，你可以利用 HTML 的布局能力，并使用一种临时语法来控制外部数据的插入。Microsoft 的另一个有趣的插件是 Data Link 插件，它允许你在客户端实现类 MVVM 设计。该插件保持你的用户界面和数据同步。它还使得可以将 HTML 表单的输入字段与 JavaScript 对象的属性保持同步。最后，第三个 Microsoft 插件是 Globalization 插件，它在客户端发布关于 350 多种不同文化的信息，从而使你能够根据当前设置使用格式或解析数字、日期和时间、日历及货币。

