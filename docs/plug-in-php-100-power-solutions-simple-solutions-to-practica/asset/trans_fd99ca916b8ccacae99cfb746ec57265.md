

```
{
    url = 'http://pluginjavascript.com/plug-ins/ajaxget.php';
    args = 'url=http://wikipedia.org/'
    GetAjaxRequest('a', todiv, url, args)
}
function todiv() {
    HTML('a', this)
}
</script>
```

`ajaxget.php` 程序是一个非常简单的单行程序，长这样：

```
<?php if (isset($_GET['url'])) echo file_get_contents($_GET['url']); ?>
```

如果您的服务器支持 PHP（大多数服务器都支持），您可以在上面使用相同的脚本来检查服务器是否收到了类似 `url=http://website.com/?args=vals` 的查询字符串。（在前面的示例中，args=vals 部分是在将字符串 `url=http://wikipedia.org` 分配给 args 变量的那一行中指定的。）

`ajaxget.php` 脚本随后使用 PHP `file_get_contents()` 函数获取请求的数据（在此例中为 Wikipedia 主页），然后使用 PHP `echo` 命令返回该数据，该命令输出刚刚获取的数据。

传递给 `GetAjaxRequest()` 的 `todiv()` 回调函数随后被回调，并传入检索到的数据，它随即将数据插入到 div 的 `innerHTML` 属性中。

与之前的 Ajax 示例一样，浏览器施加的限制要求示例和 PHP 文件位于同一服务器上，因此这里有一个您可以尝试的链接：

http://www.pluginjavascript.com/plug-ins/example86.htm

## 插件

```
function GetAjaxRequest(id, type, url, args)
{
    var nocache = '&nocache=' + Math.random() * 1000000
    var ajax = new CreateAjaxObject(id, type)
    if (!ajax) return false
    ajax.open('GET', url + '?' + args + nocache, true)
    ajax.send(null)
    return true
}
```

## PostAjaxRequest()

此插件与 GetAjaxRequest() 非常相似，区别在于它使用 POST 请求与 Web 服务器交互。在图 11-4 中，阿拉斯加州安克雷奇机场的天气已从 weather.gov RSS 源中提取。这里以原始形式显示，但您可以轻松编写一些 JavaScript 来仅使用您想要的数据项，并按您的要求格式化它们。

![](img/faacab81da20861e0f8059a56e67dfa4_362_0.png)

图 11-4 使用此插件，您可以从 RSS 源中提取数据到代码标签中。

## 关于插件

此插件在后台从网站获取数据。它需要以下参数：

- id: 对象或对象 ID——这不能是数组
- callback: 将返回的数据传递给的函数，在数据检索后调用
- url: 用于通信的 URL
- args: 要传递给 URL 的任何参数

## 变量、数组和函数

| contenttype | 包含用于 URL 编码表单的内容类型的局部变量 |
|---|---|
| ajax | 分配 Ajax 对象的局部变量 |
| CreateAjaxObject() | 用于返回新 Ajax 对象的插件 |
| open() | ajax 用于打开请求的方法 |
| setRequestHeader() | ajax 用于设置各种标头的方法 |
| send() | ajax 用于发送请求的方法 |
| Math.random() | 用于返回随机数的函数 |

## 工作原理

此插件与 GetAjaxRequest() 一样简单。它首先将正在发送的请求中的数据内容类型设置为 URL 编码表单的内容类型。然后通过调用 CreateAjaxObject() 创建 Ajax 对象，如果结果不是 true，则返回 false 值，因为无法继续：

```
var contenttype = 'application/x-www-form-urlencoded'
var ajax = new CreateAjaxObject(id, callback)
if (!ajax) return false
```

如果对象创建成功，它将继续打开请求，传递类型 'POST'、URL 以及表示异步请求的值 true：

```
ajax.open('POST', url, true)
```

接下来，发送内容类型、内容长度和连接标头：

```
ajax.setRequestHeader ('Content-type',
    contenttype)
ajax.setRequestHeader ('Content-length', args.length)
ajax.setRequestHeader ('Connection',
    'close')
```

最后，发送请求并返回 true 值以指示成功：

```
ajax.send(args)
return true
```

## 如何使用

您调用此插件的方式与 GetAjaxRequest() 完全相同——只是插件用于执行 Ajax 的过程是 POST 而非 GET 请求。因此，请求的目标也需要响应 POST 请求，如以下示例所示，该示例获取阿拉斯加州安克雷奇机场的天气详细信息：

```
<div id='a'></div>
```

```
<script>
window.onload = function()
{
    url = 'ajaxpost.php';
    args = 'url=http://www.weather.gov/xml/current_obs/PANC.rss'
    PostAjaxRequest('a', todiv, url, args)
}
function todiv()
{
    var rss = this.response.replace(/\</g, '&lt;')
    rss = rss.replace(/\>/g, '&gt;')
    rss = rss.replace(/\n/g, '<br />')
    HTML('a', rss)
}
</script>
```

提供给插件的 URL 是 PHP 脚本 ajaxpost.php，它与示例文件位于同一文件夹中。这是另一个简单的单行 PHP 脚本，长这样：

```
<?php if (isset($_POST['url'])) echo file_get_contents($_POST['url']); ?>
```

这与 ajaxget.php 脚本几乎相同，区别在于它处理 POST 请求。您可以将其复制到自己的服务器上，如果服务器支持 PHP，它应该可以正常工作。

此示例比前两个示例更有趣，因为它获取了 RSS 源。就 Ajax 而言，它与网页无异，但在检索后显示它会带来问题，因为它包含几个在 HTML 下不会显示的 XML 标签。

为纠正此问题，回调函数 `todiv()` 已被修改，以将所有 `<` 和 `>` 符号的出现替换为它们的 HTML 实体等效项 `&lt;` 和 `&gt;`，并将所有换行字符更改为 `<br />` 标签。

出于之前所述的原因，PHP 和示例应位于同一服务器的同一文件夹中，因此这里有一个可用于测试示例的 URL：

http://www.pluginjavascript.com/plug-ins/example87.htm

> **注意** 使用 XML 时，您可能希望解析树以仅提取想要的元素，但如果您仅获取文本或 HTML，则您拥有轻松进行各种 Ajax 调用并对其返回的数据做出适当处理所需的所有工具。

## 插件

```
function PostAjaxRequest(id, callback, url, args)
{
    var contenttype = 'application/x-www-form-urlencoded'
    var ajax = new CreateAjaxObject(id, callback)
    if (!ajax) return false

    ajax.open('POST', url, true)
    ajax.setRequestHeader('Content-type', contenttype)
    ajax.setRequestHeader('Content-length', args.length)
    ajax.setRequestHeader('Connection', 'close')
    ajax.send(args)
    return true
}
```

## FrameBust()

这是一个简单但始终有用的插件，用于检查它是否在框架内运行，如果是，则跳出框架，将当前页面放在其自身的父页面中。当您发现其他网站链接到您的页面，但将它们埋在 iframe 中以至于无法最佳显示时，这很有用。图 11-5 显示了一个网页嵌入在另一个网页中，并显示一个可选的确认对话框，提供跳出框架的选项。

## 关于插件

此插件可以关闭任何嵌入框架，使网页成为当前选项卡或窗口的父网页。它支持以下可选参数：

- **message** 如果此项有值，它将在确认对话框窗口中显示，为用户提供单击 OK 以关闭周围框架的选项。如果没有值，插件将自动且静默地关闭嵌入框架。

图 11-5
使用此插件，您可以将网页从嵌入框架中跳出。

![](img/faacab81da20861e0f8059a56e67dfa4_365_0.png)

## 变量、数组和函数

| top | 表示任何框架集中最外层的对象 |
|---|---|
| self | 表示当前文档的对象 |
| top.location | top 的属性，包含其文档的 URL |
| self.location.href | self.location 的属性，包含其 URL |
| confirm() | 用于提供是/否确认对话框的函数 |

## 工作原理

此插件要么通过将当前文档的 URL 设置为 top 对象的 URL 来使其成为顶层文档，要么显示一条消息（如果 message 参数有值），为用户提供跳出框架或保持现状的选择。

## 如何使用

要使用此插件，如果您不希望页面被嵌入框架，可以不带参数调用它；或者为确认对话框传递一条消息，响应为单击 OK 以跳出框架或单击 Cancel 以保持页面现状。以下是传递消息的示例：

```
<script>
FrameBust("This page has been loaded up within a surrounding frame.\n" +
"Please click [OK] if you would like to close the surrounding frame.")
</script>
```

您可以在消息中使用 \n 或其他转义字符来控制其显示方式。如果您不希望提供消息并希望所有页面都跳出框架，只需在调用 FrameBust() 时省略消息字符串即可。

