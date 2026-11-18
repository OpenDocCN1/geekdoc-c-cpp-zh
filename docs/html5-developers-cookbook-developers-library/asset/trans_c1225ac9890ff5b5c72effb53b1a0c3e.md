

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_365_0.png)

## 图 13.3 应用程序缓存的权限请求

## 引用清单文件

浏览器引用清单文件非常简单；只需将 manifest 属性添加到 html 元素中，并指定清单文件的名称（.appcache），如下所示：

```html
<!DOCTYPE html>
<html manifest="application.appcache">
<head>
</head>
<body>
</body>
</html>
```

> **注意**
> 清单文件中引用的任何文件（.html、.php 等）都会被下载并缓存。

您的 Web 服务器可能不知道如何处理 .appcache 文件，因此您可能需要向服务器添加 MIME 类型。您可以通过 IIS 完成此操作，或者如果您使用的是 Apache，请在服务器上使用以下代码：

```
AddType text/cache-manifest .appcache
```

## 初学者配方：

## 创建清单文件

您不需要任何特殊软件来创建清单文件；可以使用任何基本文本编辑器，例如记事本。将文件保存为 xxx.appcache。在文件顶部，必须包含以下内容：

```
CACHE MANIFEST
```

> **注意**
> 我们建议在完成应用程序或网站后再创建清单文件，因为您不希望存储未完成的文件，因为它们可能会干扰开发。清除或刷新缓存并不像刷新页面那么简单（我们将在本章后面介绍这一点）。

从这里开始，您可以直接列出要存储的文件，如下所示：

```
CACHE MANIFEST
css/main.css
js/jquery.js
images/logo.png
```

这应该就是您需要的全部内容。如果您创建了一个 HTML 页面并包含了一个列出文件的清单文件，如上一个清单所示，那么在在线访问该页面后，页面和支持文件将被缓存。如果您随后断开 Internet 连接并刷新页面，页面将正常显示。清单中列出的文件可以是相对地址或绝对地址。

但您还可以做更多。您可以将清单文件分为三个部分：CACHE、FALLBACK 和 NETWORK：

- CACHE：应在客户端浏览器设备上缓存的文件，以便在没有 Internet 连接时使用
- FALLBACK：当无法连接到 Internet 时，文件及其替代文件的列表
- NETWORK：仅需要连接且不应缓存的文件

## CACHE

CACHE 部分基本上与之前的示例相同。像之前示例中列出的文件或带有 CACHE 标题的文件是“显式”的，将被下载并缓存在浏览器中。它们可以包含外部存储的文件，但缓存文件时不能使用通配符，因此 css/* 将不起作用。

> **警告**
> 不要在缓存中缓存清单本身，因为几乎不可能通知浏览器有新的清单。

## FALLBACK

清单的 FALLBACK 部分非常有用，可以作为检测用户是否在线或离线的一种方式。使用 FALLBACK，您可以告诉浏览器如果特定文件因用户离线而不可用，则使用哪个文件。例如，如果您有一个不必要用于离线使用的大型 CSS 文件，那么您可以将该文件从 CACHE 部分中省略，而是使用 FALLBACK，如下所示：

```
CACHE MANIFEST
FALLBACK:
online.css offline.css
```

因此，在此示例中，如果用户离线但 HTML 页面调用 online.css，清单文件将告诉浏览器切换到 offline.css（注意文件之间用空格分隔），该文件已被缓存。很方便，不是吗？这不仅限于 CSS 文件，还可以用于图片、JavaScript 文件、HTML 页面，甚至电影剪辑。只需将每个声明放在新行上。

使用 FALLBACK，您可以使用通配符技术。因此，如果您希望所有文件都有回退，可以使用以下内容：

```
//offline.html
```

因此，如果用户离线，斜杠后的所有文件，例如 /page1.html，都将显示 offline.html 而不是。但是请记住，一旦某个文件（例如 page1.html）被打开并且它引用了清单文件，那么它将被下载并可离线使用。

您可以进一步使用 FALLBACK，并提供某些目录或仅 HTML 页面作为通用回退：

```
/*js /offline.js */
html /offline.html
```

## NETWORK

NETWORK 部分告诉浏览器哪些文件仅在有连接时可用，并防止这些文件被下载。通常放入此部分的资源是需要数据库或服务器连接的资源，例如登录页面：

```
CACHE MANIFEST
NETWORK:
login.aspx
```

## 通过清单更新缓存

当浏览器首次看到清单文件时，它会下载列表中的文件，并且在您强制刷新之前不会刷新缓存。您可以通过 API 完成此操作（将在后面介绍）；通过清除浏览器缓存（Firefox 有按站点删除清单的选项；选择 Firefox > 选项 > 高级）；或通过更新清单文件。更新清单中列出的文件不会强制更新；您必须对清单本身进行更改。与其添加或删除资源，不如留下或更新注释，这是一种简单的方法。您可以通过将行以井号（#）开头来在文件中制作注释，如下示例所示。注释必须独占一行。

```
CACHE MANIFEST
# v1.0 - 06.28.2011
CACHE:
magic.js
style.css
```

刷新缓存可以简单到只需更新注释。

## 初学者配方：使用网页离线

您已经阅读了逻辑，现在将看到一个示例。在此 Web 应用程序中，您将创建两个提供数字的简单乘法，并允许用户在在线时使用“联系我们”类型的表单。如果用户离线，则您将回退到带有联系信息的静态页面。在此配方中，您将拥有以下内容：

- 三个 HTML 页面
- 一个 JavaScript 文件
- 两个 CSS 文件
- 两个图片

在第一个 HTML 页面上有两个输入字段（当然是新的 HTML5 输入类型），按钮将把两个数字相乘（此示例中没有验证）。当提交按钮被触发时，结果将显示，并且会有一个选项，可以通过联系表单将结果发送给一家虚构公司。但是，联系表单仅在有连接时才会显示，因此您将提供一个 FALLBACK 选项，即一个仅带有电话号码的页面。

在应用程序中，您还有一个带有布局样式的 CSS 文件，然后是一个单独的 CSS 文件，用于加载漂亮的字体（例如，它可能来自 Web 字体服务）。您希望这个漂亮的字体仅在用户在线时显示。

最后，一张图片将简单地告诉您用户是否在线（对勾图形）或不在线（X 图形）。

清单 13.3 显示了此应用程序的 HTML，清单 13.4 显示了清单文件。您可以在图 13.4 中看到它的实际效果。

## 清单 13.3 显示计算表单的 HTML

```html
<!DOCTYPE html>
<html manifest="13_3_cookbook.appcache">
<head>
<meta charset="utf-8">
<title>Offline<title>
<script src="13_3_calculation.js"></script>
<link rel="stylesheet" href="13_3_offline_style.css" />
<link rel="stylesheet" href="13_3_offline_style2.css" />
</head>
<body>
<h1>Submit a calculation</h1>
<label for="first">First label</label>
<input required type="number" id="first" name="first" />
<label for="second">Second label</label>
<input required type="number" id="second" name="second" />
<input type="submit" onclick="calculate()" value="Calculate" />
<div id="resultHolder">
<h2>Your result is <span id="result"></span></h2>
<p>Now you have your result, you can <a href="13_3_offline_contact.html">contact us</a></p>
</div>
<img src="connection-tick.gif" width="50" height="50" alt="" />
</body>
</html>
```

## 提交计算

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_369_0.png)

图 13.4 在线提交计算的输出

## 清单 13.4 计算应用的清单文件

```
CACHE MANIFEST
# Version 1.0

CACHE:
13_3_calculation.js
13_3_offline_style.css

NETWORK:
13_3_offline_style2.css

FALLBACK:
connection-tick.gif connection-cross.gif
13_3_offline_contact.html 13_3_offline_offline.html
```

如果您在在线时尝试此示例，您将看到漂亮的 Comic Sans 字体和对勾图形（请参见图 13.4），但如果您随后离线并刷新，该应用程序没有分配字体，并且显示 X 图形（请参见图 13.5）。如果您完成计算并尝试访问联系表单，您将改为看到图 13.6 中显示的“致电我们”页面。

## 提交计算

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_369_1.png)

图 13.5 离线提交计算的输出

