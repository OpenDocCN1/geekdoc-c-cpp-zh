

已加载。第一个此类属性是 `title`，它包含 `<title>` 元素中的文本，并在浏览器窗口的标题栏或选项卡中显示。此属性可用于检索当前页面标题并更改页面标题，以使更改反映在浏览器标题栏中。更改 `title` 属性的值根本不会更改 `<title>` 元素。示例如下：

```
//get the document title
var originalTitle = document.title;

//set the document title
document.title = "New page title";
```

接下来的三个属性都与网页请求相关：URL、domain 和 referrer。URL 属性包含页面的完整 URL（地址栏中的 URL），domain 属性仅包含页面的域名，referrer 属性提供链接到此页面的页面的 URL。如果页面没有来源页面，referrer 属性可能是空字符串。所有这些信息都可在请求的 HTTP 标头中找到，并通过这些属性在 JavaScript 中简单地公开，如以下示例所示：

```
//get the complete URL
var url = document.URL;

//get the domain
var domain = document.domain;

//get the referrer
var referrer = document.referrer;
```

URL 和 domain 属性是相关的。例如，如果 `document.URL` 是 `http://www.wrox.com/WileyCDA/`，则 `document.domain` 将是 `www.wrox.com`。

在这三个属性中，domain 属性是唯一可设置的属性。由于安全问题，对 domain 值的设置有一些限制。如果 URL 包含子域，例如 p2p.wrox.com，则 domain 只能设置为“wrox.com”（当 URL 包含“www”时也是如此，例如 www.wrox.com）。该属性永远不能设置为 URL 不包含的域，如以下示例所示：

```
//page from p2p.wrox.com
document.domain = "wrox.com";        //succeeds
document.domain = "nczonline.net";   //error;
```

当页面中包含来自不同子域的 frame 或 iframe 时，设置 `document.domain` 非常有用。由于跨域安全限制，不同子域的页面无法通过 JavaScript 相互通信。通过将每个页面中的 `document.domain` 设置为相同的值，页面可以相互访问 JavaScript 对象。例如，如果一个页面从 www.wrox.com 加载，并且它有一个 iframe 加载了来自 p2p.wrox.com 的页面，则每个页面的 `document.domain` 字符串都不同，外部页面和内部页面被限制访问彼此的 JavaScript 对象。如果每个页面中的 `document.domain` 值设置为 "wrox.com"，则页面可以相互通信。

浏览器的进一步限制禁止在 domain 属性被放宽后再次收紧。这意味着你不能将 `document.domain` 设置为 "wrox.com"，然后尝试将其设回 "p2p.wrox.com"，因为后者会导致错误，如下所示：

```
//page from p2p.wrox.com
document.domain = "wrox.com"; //loosen - succeeds
document.domain = "p2p.wrox.com"; //tighten - error!
```

此限制在所有浏览器中都存在，但从 Internet Explorer 8 版本开始实现。

## 定位元素

也许最常见的 DOM 活动是检索特定元素或一组元素的引用以执行某些操作。此功能通过 `document` 对象上的多种方法提供。Document 类型为此提供了两种方法：`getElementById()` 和 `getElementsByTagName()`。

`getElementById()` 方法接受一个参数——要检索的元素的 ID——如果找到则返回该元素，如果不存在具有该 ID 的元素则返回 `null`。ID 必须与页面上元素的 `id` 属性完全匹配，包括字符大小写。请考虑以下元素：

```
<div id="myDiv">Some text</div>
```

可以使用以下代码检索此元素：

```
var div = document.getElementById("myDiv"); //retrieve reference to the <div>
```

然而，以下代码在除 Internet Explorer 7 及更早版本之外的所有浏览器中都将返回 `null`：

```
var div = document.getElementById("myDiv"); //won't work (except in IE <= 7)
```

Internet Explorer 8 之前的版本认为 ID 不区分大小写，因此 "myDiv" 和 "mydiv" 被视为相同的元素 ID。

如果页面中有多个具有相同 ID 的元素，`getElementById()` 将返回文档中出现的第一个元素。Internet Explorer 7 及更早版本在此基础上增加了一个有趣的特性，还会返回具有与给定 ID 匹配的 `name` 属性的表单元素（`<input>`、`<textarea>`、`<button>` 和 `<select>`）。如果其中一个表单元素的 `name` 属性等于指定的 ID，并且它在文档中出现在具有给定 ID 的元素之前，Internet Explorer 将返回表单元素。示例如下：

```
<input type="text" name="myElement" value="Text field">
<div id="myElement">A div</div>
```

使用此 HTML 时，在 Internet Explorer 7 中调用 `document.getElementById()` 将返回对 `<input>` 元素的引用，而相同的调用在所有其他浏览器中将返回对 `<div>` 元素的引用。为了避免 Internet Explorer 中的此问题，应确保表单字段的 name 属性不等于其他元素 ID。

`getElementsByTagName()` 方法是另一种常用的检索元素引用的方法。它接受一个参数——要检索的元素的标签名——并返回包含零个或多个元素的 `NodeList`。在 HTML 文档中，此方法返回一个 `HTMLCollection` 对象，它与 `NodeList` 非常相似，因为它被视为“实时”集合。例如，以下代码检索页面中所有 `` 元素并返回一个 `HTMLCollection`：

```
var images = document.getElementsByTagName('*');
```

此代码将 `HTMLCollection` 对象存储在 `images` 变量中。与 `NodeList` 对象一样，`HTMLCollection` 对象中的项目可以使用括号表示法或 `item()` 方法访问。对象中的元素数量可以通过 `length` 属性检索，如以下示例所示：

```
alert(images.length); //output the number of images
alert(images[0].src); //output the src attribute of the first image
alert(images.item(0).src); //output the src attribute of the first image
```

`HTMLCollection` 对象有一个额外的方法 `namedItem()`，可让你通过 name 属性引用集合中的项目。例如，假设页面中有以下 `` 元素：

```
<img src="myImage.gif" name="myImage">
```

可以这样从 `images` 变量检索对这个 `` 元素的引用：

```
var myImage = images.namedItem("myImage");
```

这样一来，`HTMLCollection` 除了允许访问索引项目外，还允许访问命名项目，从而更轻松地获取所需的元素。你也可以使用括号表示法访问命名项目，如以下示例所示：

```
var myImage = images["myImage"];
```

对于 `HTMLCollection` 对象，括号表示法可以与数字或字符串索引一起使用。在幕后，数字索引调用 `item()`，字符串索引调用 `namedItem()`。

要检索文档中的所有元素，请将 "*" 传递给 `getElementsByTagName()`。星号在 JavaScript 和层叠样式表 (CSS) 中通常被理解为“所有”。示例如下：

```
var allElements = document.getElementsByTagName("*");
```

这一行代码返回一个 `HTMLCollection`，包含按出现顺序排列的所有元素。因此，第一个项目是 `<html>` 元素，第二个是 `<head>` 元素，以此类推。Internet Explorer 8 及更早版本对注释的实现实际上将它们变成了元素，因此在调用 getElementsByTagName("*") 时，浏览器会返回注释节点。Internet Explorer 9 不将注释视为元素，因此不会返回它们。

> 尽管规范指出标签名区分大小写，但 getElementsByTagName() 方法不区分大小写，以实现与现有 HTML 页面的最大兼容性。在 XML 页面（包括 XHTML）中使用时，getElementsByTagName() 会切换到区分大小写的模式。

第三种方法仅在 HTMLDocument 类型上定义，即 getElementsByName()。顾名思义，此方法返回具有给定 name 属性的所有元素。getElementsByName() 方法最常用于单选按钮，所有单选按钮都必须具有相同的 name 以确保将正确的值发送到服务器。以下示例显示：

```
<fieldset>
<legend>Which color do you prefer?</legend>
<ul>
<li><input type="radio" value="red" name="color" id="colorRed">
<label for="colorRed">Red</label></li>
<li><input type="radio" value="green" name="color" id="colorGreen">
<label for="colorGreen">Green</label></li>
<li><input type="radio" value="blue" name="color" id="colorBlue">
<label for="colorBlue">Blue</label></li>
</ul>
</fieldset>
```

在此代码中，单选按钮都具有“color” name 属性，尽管它们的 ID 不同。ID 允许将 <label> 元素应用于单选按钮，而 name 属性确保仅将三个值中的一个发送到服务器。然后可以使用以下代码行检索所有这些单选按钮：

```
var radios = document.getElementsByName("color");
```

与 getElementsByTagName() 一样，getElementsByName() 方法返回一个 HTMLCollection。但是，在此上下文中，namedItem() 方法始终检索第一个项目（因为所有项目都具有相同的 name）。

## 特殊集合

document 对象有几个特殊集合。每个集合都是 HTMLCollection 对象，并提供对文档常见部分的更快访问，如下所述：

- document.anchors — 包含文档中所有带有 name 属性的 <a> 元素。
- document.applets — 包含文档中所有 <applet> 元素。此集合已弃用，因为 <applet> 元素不再推荐使用。
- document.forms — 包含文档中所有 <form> 元素。与 document.getElementsByTagName("form") 相同。

