

<title>AJAX Live Search Example</title>
<script type="text/javascript" src="ajax.js"></script>
</head>
<body>
<h1>AJAX Live Search Example</h1>
<p><strong>Search for:</strong></p>
<input type="text" size="40" id="searchlive"/>
<div id="results">
    <ul id="list">
        <li>Search results will display here.</li>
    </ul>
</div>
<script type="text/javascript" src="search.js"></script>
</body>
</html>

此 HTML 文档包含以下内容：

- `<head>` 部分中的 `<script>` 标签包含 AJAX 库 ajax.js。
- `<body>` 部分中的 `<script>` 标签包含 search.js 脚本，您将在下一部分创建该脚本。
- id 值为 "searchlive" 的 `<input>` 元素是您输入搜索查询的位置。
- id 值为 "results" 的 `<div>` 元素充当动态获取结果的容器。使用 `<ul>` 标签创建一个项目符号列表；当您开始输入时，这将被替换为结果列表。

## PHP 后端

接下来，您需要一个服务器端程序来生成搜索结果。此 PHP 程序包含存储在数组中的姓名列表。它将根据用户迄今输入的内容，以匹配的姓名响应 JavaScript 查询。姓名将以 XML 格式返回。例如，搜索 "smith" 时，PHP 程序的输出如下：

```
<names>
<name>John Smith</name>
<name>Jane Smith</name>
</names>
```

虽然为了简单起见，姓名列表在此存储于 PHP 程序中，但在实际应用中，它更可能存储在数据库中——并且此脚本可以轻松调整为与包含数千个姓名的数据库配合使用。PHP 程序如清单 11.6 所示。

## 清单 11.6 实时搜索示例的 PHP 代码

```php
<?php
header("Content-type: text/xml");
$names = array (
"John Smith", "Jane Smith", "Jane Tillman",
"Abraham Lincoln", "Sally Johnson", "Kilgore Trout",
"Bob Atkinson", "Joe Cool", "Dorothy Barnes",
"Elizabeth Carlson", "Frank Dixon", "Gertrude East",
"Harvey Frank", "Ingo Montoya", "Jeff Austin",
"Lynn Killington", "Michael Washington", "Nancy West" );
echo "<?xml version=\"1.0\" ?>\n";
echo "<names>\n";
while ( list($k,$v)=each($names)) {
if (stristr($v,$_GET['query'])) {
echo "<name>$v</name>\n";
}
}
echo "</names>\n";
?>
```

您之前见过 PHP 脚本，但尚未深入学习 PHP（这部分内容将在后面介绍），因此以下是该程序工作原理的摘要：

- header 语句发送一个指示输出为 XML 格式的标头。这是 XMLHttpRequest 正确使用 responseXML 属性所必需的。
- $names 数组存储姓名列表。您可以使用更长的姓名列表，而无需更改其余代码。
- 该程序查找名为 query 的 GET 变量，并使用循环输出所有与查询匹配的姓名。
- 将 PHP 脚本另存为 search.php，放在与 HTML 文件相同的文件夹中。您可以在浏览器的 URL 字段中输入类似 search.php?query=John 的查询来测试它。使用“查看源文件”命令查看 XML 结果。

## JavaScript 前端

最后，此示例的 JavaScript 如清单 11.7 所示。

## 清单 11.7 实时搜索示例的 JavaScript 文件

```javascript
// global variable to manage the timeout
var t;
// Start a timeout with each keypress
function startSearch() {
    if (t) window.clearTimeout(t);
    t = window.setTimeout("liveSearch()", 200);
}

// Perform the search
function liveSearch() {
    // assemble the PHP filename
    query = document.getElementById("searchlive").value;
    filename = "search.php?query=" + query;

    // Display Results will handle the Ajax response
    ajaxCallback = displayResults;

    // Send the Ajax request
    ajaxRequest(filename);
}

// Display search results
function displayResults() {
    // remove old list
    ul = document.getElementById("list");
    div = document.getElementById("results");
    div.removeChild(ul);

    // make a new list
    ul = document.createElement("ul");
    ul.id = "list";
    names = ajaxreq.responseXML.getElementsByTagName("name");
    for (i = 0; i < names.length; i++) {
        li = document.createElement("li");
        name = names[i].firstChild.nodeValue;
        text = document.createTextNode(name);
        li.appendChild(text);
        ul.appendChild(li);
    }
    if (names.length == 0) {
        li = document.createElement("li");
        li.appendChild(document.createTextNode("No results"));
        ul.appendChild(li);
    }

    // display the new list
    div.appendChild(ul);
}

// set up event handler
obj = document.getElementById("searchlive");
obj.onkeydown = startSearch;
```

此脚本包含以下组件：

- 定义了一个名为 t 的全局变量。它存储脚本后面使用的超时指针。
- 当用户按下键时，会调用 startSearch() 函数。该函数使用 setTimeout() 在 200 毫秒延迟后调用 liveSearch() 函数。需要此延迟，以便用户输入的键有时间出现在搜索字段中。
- liveSearch() 函数将 search.php 与搜索字段中的查询组合成一个文件名，然后使用库的 ajaxRequest() 函数发起 AJAX 请求。
- 当 AJAX 请求完成时，会调用 displayResults() 函数。它会从 <div id="results"> 部分中删除项目符号列表，然后使用 W3C DOM 和 AJAX 结果组装一个新列表。如果没有结果，它会在列表中显示一条"No results"消息。
- 脚本的最后几行将 startSearch() 函数设置为搜索字段 keydown 事件的事件处理程序。

## 让一切运作起来

要尝试此示例，您需要在 Web 服务器上准备三个文件：ajax.js（库）、search.js（搜索脚本）和 HTML 文件。图 11.2 展示了此示例的实际运行效果。

![](img/fd1a045802321d7c8ab685a617971216_310_0.png)

图 11.2 浏览器中显示的实时搜索示例。

## 使用 jQuery 的内置 AJAX 函数

在学习（并实践）在网站中实现 AJAX 请求的“长”方式后，您应该知道 jQuery 有自己的内置函数来执行相同的任务。如果您已经在使用 jQuery，以下代码片段应该能让您的编程生活更加轻松。

### 注意

当然，您也可以仅为了使用 jQuery 的 AJAX 相关功能而引入 jQuery 库，但如果这样做，请意识到您正在要求用户的浏览器下载大量您否则不会使用的代码。

有许多与 AJAX 相关的 jQuery 函数和方法，您可以在 [jQuery AJAX API 文档](http://api.jquery.com/category/ajax/) 中详细阅读。为了快速介绍，以下三个 jQuery 简写方法可以让您完成基本 AJAX 实现中所需的大部分操作。要尝试这些示例，您需要通过 <script> 标签加载 jQuery 库，如您在第 10 章“使用 jQuery 的基础知识”中所学。

这些简写方法中的第一个是 load()，它使您能够从服务器获取文档并“原样”显示。如果您有一组静态 HTML 页面，希望将它们拼接在一起形成一个连贯的视图，此方法非常有用。例如，在以下代码中，jQuery load() 方法从服务器上的名为 newContent.html 的文件获取内容，并用 newContent.html 文档中的内容替换 ID 值为 newContentHere 的元素的文本：

```javascript
$(function() {
    $("#newContentHere").load("newContent.html");
});
```

如果所有这些看起来有点太神奇——如果它隐藏了功能，并且让您感到控制不足——还有另外两个 jQuery 简写方法可为 AJAX 脚本提供更多机会，两者都让您更好地控制正在发生的事情。jQuery 中的 get() 和 post() 方法使您能够指定目标脚本以使用 GET 或 POST，并随请求发送参数和值。

在以下示例中，使用 jQuery 的 get() 方法通过 GET HTTP 方法向名为 serverScript.php 的脚本发送两个参数。这些参数分别名为 param1 和 param2，值为 value1 和 value2。当请求发出并返回结果后，将显示一个警告。

```javascript
$.get("serverScript.php",
    {param1: "value1", param2: "value2"},
    function(data) {
        alert("Server responded: " + data);
    }
);
```

