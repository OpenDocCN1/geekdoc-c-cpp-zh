

这些只是几个示例。Web上到处都隐藏着远程脚本的细微之处，你甚至可能不会注意到它们——你只会在等待页面加载时少感到一点烦躁。因为远程脚本可能很复杂，已经开发出了几个框架和库来简化AJAX编程。作为入门，上一章中描述的JavaScript库和框架包含简化远程脚本的函数。

## 使用 XMLHttpRequest

我们现在将学习如何使用 XMLHttpRequest 与服务器通信。这可能看起来有点复杂，但任何请求的过程都是一样的。事实上，它如此相似，以至于本章稍后你将创建一个可重用的代码库来简化这个过程。

## 创建请求

创建请求的第一步是创建一个 XMLHttpRequest 对象。为此，你使用 new 关键字，就像创建其他 JavaScript 对象一样，如你在第 8 章“JavaScript 基础：函数、对象和流程控制”中所学。以下语句创建一个 XMLHttpRequest 请求对象：

```
var ajaxreq = new XMLHttpRequest();
```

你使用的变量（示例中的 ajaxreq）存储 XMLHttpRequest 对象，你将使用该对象的方法来打开和发送请求，如以下各节所述。

## 打开 URL

XMLHttpRequest 对象的 open() 方法指定文件名以及将数据发送到服务器的方法：GET 或 POST。这些是 Web 表单支持的相同方法；我们将在本书后面的章节中根据你将要做的工作花更多时间在这些方法上。

```
ajaxreq.open("GET", "filename");
```

对于 GET 方法，你发送的数据包含在 URL 中。例如，此命令打开存储在服务器上的 search.php 脚本，并将值 John 作为查询参数发送到该脚本：

```
ajaxreq.open("GET", "search.php?query=John");
```

## 发送请求

你使用 XMLHttpRequest 对象的 send() 方法将请求发送到服务器。如果你使用 POST 方法，要发送的数据是 send() 的参数。对于 GET 请求，你可以改用 null 值：

```
ajaxreq.send(null);
```

## 等待响应

请求发送后，你的脚本将继续运行而不等待结果。因为结果可能随时到来，你可以使用事件处理程序来检测它。XMLHttpRequest 对象有一个 onreadystatechange 事件处理程序用于此目的。你可以创建一个函数来处理响应，并将其设置为此事件的处理程序：

```
ajaxreq.onreadystatechange = MyFunc;
```

请求对象有一个 readyState 属性，指示其状态，每当 readyState 属性更改时都会触发此事件。readyState 的值从新请求的 0 到完整请求的 4，因此你的事件处理函数通常需要监视值为 4 的情况。

虽然请求已完成，但可能不成功。如果请求成功，status 属性设置为 200；如果失败，则设置为错误代码。statusText 属性存储错误的文本说明，成功则为 OK。

> 注意
>
> 与通常的事件处理程序一样，请务必指定不带括号的函数名。带括号时，你引用的是函数的结果；不带括号时，你引用的是函数本身。

## 解释响应数据

当 readyState 属性达到 4 且请求完成时，服务器返回的数据可通过两个属性供你的脚本使用：responseText 是原始文本形式的响应，responseXML 是作为 XML 对象的响应。如果数据不是 XML 格式，则只有文本属性可用。

JavaScript 的 DOM 方法旨在用于 XML，因此你可以将它们与 responseXML 属性一起使用。本章稍后，你将使用 getElementsByTagName() 方法从 XML 中提取数据。

## 创建简单的 AJAX 库

到现在你应该已经意识到，AJAX 请求可能有点复杂，而在每个调用它的页面中重复该复杂代码肯定会导致难以维护的笨拙页面。为了简化事情，你可以创建一个 AJAX 库，并在页面中简单地引用它，就像引用任何外部脚本一样。此库可以提供处理请求和接收结果的函数，你可以在需要 AJAX 函数时随时重复使用。

清单 11.1 中的库将在本章稍后的两个示例中使用。此清单以略显冗长的方式展示了完整的 AJAX 库，以便你在操作过程中可以看到所有内部工作原理。

## 清单 11.1 AJAX 库

```
// global variables to keep track of the request
// and the function to call when done
var ajaxreq=false, ajaxCallback;

// ajaxRequest: Sets up a request
function ajaxRequest(filename) {
  try {
    //make a new request object
    ajaxreq = new XMLHttpRequest();
  } catch (error) {
    return false;
  }
}
ajaxreq.open("GET", filename);
ajaxreq.onreadystatechange = ajaxResponse;
ajaxreq.send(null);
}

// ajaxResponse: Waits for response and calls a function
function ajaxResponse() {
  if (ajaxreq.readyState == 4) return;
  if (ajaxreq.status==200) {
    // if the request succeeded...
    if (ajaxCallback) ajaxCallback();
  } else alert("Request failed: " + ajaxreq.statusText);
  return true;
}
```

以下各节将更详细地解释库的代码。

## ajaxRequest 函数

ajaxRequest 函数处理创建和发送 XMLHttpRequest 对象所需的所有步骤。首先，它创建 XMLHttpRequest 对象。我们在创建请求时使用 try 和 catch，只是为了确保如果发生错误，我们不会继续向前进行。

## ajaxResponse 函数

ajaxResponse 函数用作 onreadystatechange 事件处理程序。此函数首先检查 readyState 属性是否为 4。如果它有不同的值，函数将不执行任何操作地返回。完整的值范围如下：

- 0—未初始化
- 1—与服务器建立连接
- 2—请求已接收
- 3—处理中
- 4—请求完成

接下来，它检查 `status` 属性是否为 `200`，这表示请求成功。如果是，它将运行存储在 `ajaxCallback` 变量中的函数。如果不是，它将在警告框中显示错误消息。有关有用的 HTTP 状态代码列表及其含义，请参见 https://developer.mozilla.org/en-US/docs/Web/HTTP/Status。

## 使用库

要使用此库，请执行以下步骤：

- 1. 将库文件另存为 `ajax.js`，放在与 HTML 文档和脚本相同的文件夹中。
- 2. 使用 `<script>` 标签将脚本包含在文档的 `<head>` 中。它应包含在任何使用其功能的其他脚本之前。
- 3. 在你的脚本中，创建一个在请求完成时调用的函数，并将 `ajaxCallback` 变量设置为该函数。
- 4. 调用 `ajaxRequest()` 函数。其参数是服务器端程序或文件的文件名。（此版本的库仅支持 GET 请求，因此你不需要指定方法。）
- 5. 当请求成功完成时，将调用你在 `ajaxCallback` 中指定的函数，全局变量 `ajaxreq` 将在其 `responseXML` 和 `responseText` 属性中存储数据。

本章剩下的两个示例将使用此库来创建 AJAX 应用程序。

## 使用库创建 AJAX 测验

既然你有了可重用的 AJAX 库，你可以使用它来创建利用远程脚本的简单 JavaScript 应用程序。第一个示例在页面上显示测验问题并提示你输入答案。

此示例不将问题包含在脚本中，而是从服务器上的 XML 文件读取测验问题和答案，作为 AJAX 的演示。

