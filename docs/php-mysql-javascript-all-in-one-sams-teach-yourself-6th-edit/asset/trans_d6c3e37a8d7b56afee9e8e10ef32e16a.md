

## JavaScript 如何融入网页

使用 `<script>` 标签，您可以向 Web 文档添加一段简短的脚本（在此示例中，仅一行），如清单 4.1 所示。`<script>` 标签告诉浏览器开始将文本视为脚本，而闭合 `</script>` 标签告诉浏览器返回 HTML 模式。在大多数情况下，您不能在 HTML 文档中使用 JavaScript 语句，除非在 `<script>` 标签内。例外情况是事件处理程序，本章后面将对其进行描述。

### 清单 4.1 带有简单脚本的简单 HTML 文档

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>A Spectacular Time!</title>
</head>
<body>
<h1>It is a Spectacular Time!</h1>
<p>What time is it, you ask?</p>
<p>Well, indeed it is: <br>
<script type="text/javascript">
var currentTime = new Date();
document.write(currentTime);
</script>
</p>
</body>
</html>
```

JavaScript 的 `document.write` 方法（您将在后面了解更多）将输出作为 Web 文档的一部分发送。在此示例中，它显示当前日期和时间，如图 4.1 所示。

在此示例中，我们将脚本放在 HTML 文档的正文中。实际上，您可以将脚本放在四个位置：

- 在页面正文中—在此情况下，当浏览器加载页面时，脚本的输出将作为 HTML 文档的一部分显示。

- 在页面标题的 `<head>` 标签之间—标题中的脚本不应用于在 HTML 文档的 `<head>` 部分中创建输出，因为这可能会导致格式不佳且无效的 HTML 文档，但这些脚本可以在此处及其他位置被其他脚本引用。`<head>` 部分通常用于函数——可以作为单个单元使用的 JavaScript 语句组。您将在第 9 章“理解 JavaScript 事件处理”中了解更多有关函数的内容。

- 在 HTML 标签内，例如 <body> 或 <form>—这称为事件处理程序，它使脚本能够与 HTML 元素协同工作。在事件处理程序中使用 JavaScript 时，您不需要使用 <script> 标签。您将在第 9 章了解更多有关事件处理程序的内容。

- 在完全独立的文件中—JavaScript 支持通过在 `<script>` 标签中指定文件来包含文件的用法。虽然 .js 扩展名是一种惯例，但脚本实际上可以具有任何文件扩展名，或者没有扩展名。

![](img/fd1a045802321d7c8ab685a617971216_126_0.png)

图 4.1 使用 document.write 显示当前日期。

## 使用独立的 JavaScript 文件

当您创建更复杂的脚本时，您会很快发现 HTML 文档变得庞大且混乱。为避免此问题，您可以使用一个或多个外部 JavaScript 文件。这些是带有 .js 扩展名且包含 JavaScript 语句的文件。

所有现代浏览器都支持外部脚本。要使用外部脚本，请在 `<script>` 标签中指定其文件名，如下所示——别忘了使用 `</script>` 关闭 `<script>` 标签：

```
<script type="text/javascript" src="filename.js"></script>
```

由于您将把 JavaScript 语句放在单独的文件中，因此不需要在开头和结尾的 `<script>` 标签之间放置任何内容——事实上，浏览器会忽略它们之间的任何内容。

您可以使用文本编辑器创建 .js 文件。它应包含一个或多个 JavaScript 语句，且仅包含 JavaScript——不要包含 `<script>` 标签、其他 HTML 标签或 HTML 注释。将 .js 文件保存在引用它的 HTML 文档所在的同一目录中。

## 提示

外部 JavaScript 文件有一个明显的优势：您可以从两个或多个 HTML 文档链接到同一个 .js 文件。因为浏览器将此文件存储在其缓存中，所以网页显示所需的时间会减少。

## 使用基本 JavaScript 事件

使用 JavaScript 可以完成的许多有用操作都涉及与用户交互，这意味着要响应事件——例如，单击链接或按钮。您可以在 HTML 标签内定义事件处理程序，以告诉浏览器如何响应事件。例如，清单 4.2 定义了一个按钮，单击时会显示一条消息。

### 清单 4.2 简单的事件处理程序

```
<!DOCTYPE html>

<html lang="en">
<head>
<title>Event Test</title>
</head>

<body>
<h1>Event Test</h1>
<button type="button"
onclick="alert('You clicked the button.');">
Click Me!</button>
</body>
</html>
```

在本书的各个地方，您将了解更多有关 JavaScript 事件模型以及如何创建简单和复杂事件处理程序的内容——在某些情况下，将调用 PHP 脚本以获得更强大的动态体验，您将在第 11 章“AJAX：远程脚本入门”中了解相关内容。

## 探索 JavaScript 的功能

如果您花过任何时间浏览 Web，您无疑已经见过大量 JavaScript 示例，即使您不知道 JavaScript 正在驱动您的交互。以下是 JavaScript 典型应用的一些简要描述。

### 验证表单

表单验证是 JavaScript 的常见用途，尽管 HTML5 的表单验证功能在此方面抢走了 JavaScript 许多风头。一个简单的脚本可以读取用户在表单中输入的值，并确保它们格式正确，例如邮政编码、电话号码和电子邮件地址。这种客户端验证使用户无需等待 Web 服务器响应（告知其表单提交无效）即可修正常见错误。

### 特效

JavaScript 最早的（也是公认最令人恼火的）用途之一是创建吸引注意力的特效——例如，在浏览器状态栏中滚动消息或闪烁页面的背景颜色。

幸运的是，这些技术已经过时，但得益于 W3C DOM 和最新的浏览器，JavaScript 可以实现一些更令人印象深刻的效果——例如，创建可在页面上拖放的对象，或在幻灯片中创建图像之间的淡入淡出过渡。此外，一些开发人员将 HTML5、CSS3 和 JavaScript 结合使用，以创建功能齐全的交互式游戏。

### 远程脚本 (AJAX)

长期以来，JavaScript 最大的局限之一是它无法与 Web 服务器通信。例如，您可以使用 JavaScript 验证电话号码的位数是否正确，但无法使用 JavaScript 根据号码在数据库中查找用户的位置。

但是，现在您的脚本可以在不加载页面或发送数据以供保存的情况下从服务器获取数据。这些功能统称为 AJAX（异步 JavaScript 和 XML），或远程脚本。您将在第 11 章了解如何开发 AJAX 脚本。

如果您使用过 Google 的 Gmail 邮件应用程序、Facebook 或任何允许您对新闻进行评论、为收藏品投票或参与投票（以及许多其他功能）的在线新闻网站，那么您就亲眼见过 AJAX 的实际应用。所有这些都使用远程脚本为您提供动态用户界面，该界面在后台与服务器交互。

## 基本 JavaScript 语言概念

在构建知识的同时，您应该了解一些基础概念，它们构成了 JavaScript 的基本构建块。

### 语句

语句是程序的基本单位，无论是 JavaScript 还是 PHP 程序（或任何其他语言）。语句是执行单个操作的代码段。例如，以下四条语句创建一个新的 `Date` 对象，然后分别将当前小时、分钟和秒的值赋给名为 `hours`、`mins` 和 `secs` 的变量。然后您可以在 JavaScript 代码的其他位置使用这些变量。

```
var now = new Date();
hours = now.getHours();
mins = now.getMinutes();
secs = now.getSeconds();
```

尽管语句通常是一行 JavaScript，但这不是一条规则——将语句分成多行（这相当常见），或在一行中包含多条语句都是可能的。

分号标记语句的结束，但如果您在语句后另起一行，也可以省略分号——如果这是您的编码风格。换句话说，以下是三条有效的 JavaScript 语句：

```
hours = now.getHours();
mins = now.getMinutes();
secs = now.getSeconds();
```

但是，如果您将语句合并到一行中，则必须使用分号将它们分开。例如，以下行是有效的：

```
hours = now.getHours(); mins = now.getMinutes(); secs = now.getSeconds();
```

但此行无效：

```
hours = now.getHours() mins = now.getMinutes() secs = now.getSeconds();
```

再次强调，您的风格完全由您决定，但我个人建议始终使用分号结束语句。

### 使用函数组合任务

函数是被视为单个单元的 JavaScript 语句组——这是您在 PHP 中也会使用的术语。使用函数的语句称为 _函数调用_。例如，您可以创建一个名为 `alertMe` 的函数，调用时会生成警报，如下所示：

```
function alertMe() {
 alert("I am alerting you!");
}
```

