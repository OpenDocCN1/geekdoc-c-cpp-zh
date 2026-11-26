
图 24.1 展示了测验的实际运行情况。第二个问题刚刚被回答。

![](img/3870a92c21cd6c467f898ec70773caaf_499_0.png)

图 24.1 在 Web 浏览器中加载的测验示例。

## 调试 AJAX 应用程序

处理远程脚本意味着需要同时使用多种语言——JavaScript、服务器端语言（如 PHP）、XML 以及 HTML。因此，当你发现错误时，可能很难追踪。以下是调试 AJAX 应用程序的一些技巧：

- 确保所有文件名都正确，并且你的应用程序的所有文件都在服务器上的同一文件夹中。
- 如果你使用的是服务器端语言，请在不使用脚本的情况下对其进行测试：在浏览器中加载它并确保其正常工作；尝试在 URL 中向其传递变量并检查结果。
- 检查 statusText 属性以获取请求的结果——在此处，警报消息很有帮助。通常是一条清晰的消息，例如“File not found”，可能会解释问题。
- 如果你使用的是第三方 AJAX 库，请查看其文档——许多库都有内置的调试功能，你可以启用这些功能来查看正在发生的情况。

## 亲自试一试

### 创建实时搜索表单

AJAX 最令人印象深刻的演示之一是实时搜索：与需要单击按钮并等待页面加载才能查看结果的普通搜索表单不同，实时搜索会在你在搜索字段中输入时立即在页面中显示结果。当你输入字母或按退格键时，结果会立即更新，以便轻松找到所需的结果。

使用你之前创建的 AJAX 库，实现实时搜索并不太难。本示例将使用服务器上的 PHP 程序来提供搜索结果，并且可以轻松适应任何搜索应用程序。

### 注意

再次强调，由于使用了 AJAX，本示例需要 Web 服务器。你还需要安装 PHP，大多数托管服务默认都已安装 PHP。

### HTML 表单

本示例的 HTML 仅定义了一个搜索字段，并为动态结果留出了一些空间。HTML 文档如清单 24.5 所示。

### 清单 24.5 实时搜索示例的 HTML 文件

```html
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Ajax Live Search Example</title>
<script type="text/javascript" src="ajax.js"></script>
</head>
<body>
<h1>Ajax Live Search Example</h1>
<form method="get" action="">
<p><strong>Search for:</strong>
<input type="text" size="40" id="searchlive" /></p>
<div id="results">
<ul id="list">
<li>Search results will display here.</li>
</ul>
</div>
</form>
<script type="text/javascript" src="search.js"></script>
</body>
</html>
```

此 HTML 文档包含以下内容：

- <head> 部分中的 <script> 标签包含 AJAX 库 ajax.js。
- <body> 部分中的 <script> 标签包含 search.js 脚本，你将在下一步创建它。
- id 值为 "searchlive" 的 <input> 元素是你输入搜索查询的位置。
- id 值为 "results" 的 <div> 元素将充当动态获取结果的容器。使用 <ul> 标签创建一个项目符号列表；当你开始输入时，这将被替换为结果列表。

### PHP 后端

接下来，你需要一个服务器端程序来生成搜索结果。此 PHP 程序包含存储在数组中的名称列表。它将根据用户迄今输入的内容，以匹配的名称响应 JavaScript 查询。名称将以 XML 格式返回。例如，搜索 "smith" 时，PHP 程序的输出如下：

```xml
<names>
<name>John Smith</name>
<name>Jane Smith</name>
</names>
```

虽然为了简单起见，此处的名称列表存储在 PHP 程序中，但在实际应用中，它更可能存储在数据库中——并且此脚本可以轻松调整为与包含数千个名称的数据库配合使用。PHP 程序如清单 24.6 所示。

### 清单 24.6 实时搜索示例的 PHP 代码

```php
<?php
header('Content-type: text/xml');
$names = array (
"John Smith", "John Jones", "Jane Smith", "Jane Tillman",
"Abraham Lincoln", "Sally Johnson", "Kilgore Trout",
"Bob Atkinson", "Joe Cool", "Dorothy Barnes",
"Elizabeth Carlson", "Frank Dixon", "Gertrude East",
"Harvey Frank", "Inigo Montoya", "Jeff Austin",
"Lynn Arlington", "Michael Washington", "Nancy West" );
if (isset($_GET['query'])) {
$query=$_GET['query'];
}
echo "<?xml version=\"1.0\" ?>\n";
echo "<names>\n";
while (list($k,$v)=each($names)) {
if (stristr($v,$query)) {
echo "<name>$v</name>\n";
}
}
echo "</names>\n";
?>
```

### 注意

如果你想了解更多关于 PHP 的知识，请阅读《Sams Teach Yourself PHP: MySQL 和 Apache 一体化教程》（ISBN: 0672329976X）。

本章篇幅有限，无法教你 PHP；但以下是该程序工作原理的摘要：

- header 语句发送一个指示输出为 XML 格式的标头。这是 XMLHttpRequest 正确使用 responseXML 属性所必需的。
- $names 数组存储名称列表。你可以使用更长的名称列表，而无需更改其余代码。
- 程序会查找名为 query 的 GET 变量，并使用循环输出所有与查询匹配的名称。
- 因为 PHP 可以嵌入 HTML 文件，所以 <?php 和 ?> 标签指示其中的代码应被解释为 PHP。

将 PHP 程序另存为 search.php，放在与 HTML 文件相同的文件夹中。你可以在浏览器的 URL 字段中输入类似 search.php?query=john 的查询来测试它。使用“查看源代码”命令查看 XML 结果。

### JavaScript 前端

最后，本示例的 JavaScript 如清单 24.7 所示。

### 清单 24.7 实时搜索示例的 JavaScript 文件

```javascript
// global variable to manage the timeout
var t;
// Start a timeout with each keypress
function StartSearch() {
  window.clearTimeout(t);
  t = window.setTimeout("LiveSearch()",200);
}
// Perform the search
function LiveSearch() {
// assemble the PHP filename
query = document.getElementById("searchlive").value;
filename = "search.php?query=" + query;
// DisplayResults will handle the Ajax response
ajaxCallback = DisplayResults;
// Send the Ajax request
ajaxRequest(filename);
}
// Display search results
function DisplayResults() {
// remove old list
ul = document.getElementById("list");
div = document.getElementById("results");
div.removeChild(ul);
```

### 清单 24.7 续

```javascript
// make a new list
ul = document.createElement("ul");
ul.id = "list";
names = ajax.responseXML.getElementsByTagName("name");
for (i = 0; i < names.length; i++) {
  li = document.createElement("li");
  name = names[i].firstChild.nodeValue;
  text = document.createTextNode(name);
  li.appendChild(text);
  ul.appendChild(li);
}
if (names.length==0) {
  li = document.createElement("li");
  li.appendChild(document.createTextNode("No results"));
  ul.appendChild(li);
}
// display the new list
div.appendChild(ul);
}
// set up event handler
obj=document.getElementById('searchlive');
obj.onkeydown = StartSearch;
```

此脚本包含以下组件：

- 定义了一个全局变量 `t`。它将存储脚本后面使用的超时指针。
- 当用户按下键时，会调用 `StartSearch()` 函数。该函数使用 `setTimeout()` 在 200 毫秒延迟后调用 `LiveSearch()` 函数。需要此延迟，以便用户输入的键有时间出现在搜索字段中。
- `LiveSearch()` 函数会组装一个文件名，将 `search.php` 与搜索字段中的查询结合起来，并使用库的 `ajaxRequest()` 函数发起 AJAX 请求。
- AJAX 请求完成后，会调用 `DisplayResults()` 函数。它会从 `<div id="results">` 部分删除一个项目符号列表，然后使用 W3C DOM 和 AJAX 结果组装一个新列表。如果没有结果，它会在列表中显示“无结果”消息。
- 脚本的最后几行将 `StartSearch()` 函数设置为搜索字段 `onkeydown` 事件的事件处理程序。
