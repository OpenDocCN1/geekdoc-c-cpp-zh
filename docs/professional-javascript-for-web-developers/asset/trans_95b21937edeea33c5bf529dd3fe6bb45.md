

要发送的请求头，setRequestHeader() 必须在 open() 之后、send() 之前调用，如下示例所示：

```
var xhr = createXHR();
xhr.onreadystatechange = function(){
    if (xhr.readyState == 4){
        if ((xhr.status >= 200 && xhr.status < 300) || xhr.status == 304){
            alert(xhr.responseText);
        } else {
            alert("Request was unsuccessful: " + xhr.status);
        }
    }
};
xhr.open("get", "example.php", true);
xhr.setRequestHeader("MyHeader", "MyValue");
xhr.send(null);
XHRRequestHeadersExample01.htm
```

服务器可以读取这些自定义请求头来确定适当的处理方式。建议始终使用自定义头名称，而不是浏览器通常发送的头名称，因为使用默认头名称可能会影响服务器响应。某些浏览器允许覆盖默认头，但其他浏览器则不允许。

可以通过使用 getResponseHeader() 方法并传入要检索的头名称，从 XHR 对象中检索响应头。也可以使用 getAllResponseHeaders() 方法将所有头作为长字符串检索出来。以下是这两种方法的示例：

```
var myHeader = xhr.getResponseHeader("MyHeader");
var allHeaders = xhr.getAllResponseHeaders();
```

头可以用于将额外的结构化数据从服务器传递到浏览器。getAllResponseHeaders() 方法通常返回类似于以下内容的数据：

```
Date: Sun, 14 Nov 2004 18:04:03 GMT
Server: Apache/1.3.29 (Unix)
Vary: Accept
X-Powered-By: PHP/4.3.8
Connection: close
Content-Type: text/html; charset=iso-8859-1
```

此输出允许你解析响应头，以找到所有已发送的头名称，而不是逐个检查每个头是否存在。

## GET 请求

最常见的请求类型是 GET，通常在向服务器查询某种信息时使用。如果需要，可以将查询字符串参数附加到 URL 末尾以向服务器传递信息。对于 XHR，此查询字符串必须存在，并且必须正确编码到传递给 open() 方法的 URL 中。

GET 请求中最常见的错误之一是查询字符串格式不正确。每个查询字符串名称和值在附加到 URL 之前都必须使用 encodeURIComponent() 进行编码，并且所有名称-值对必须用和号分隔，如下示例所示：

```
xhr.open("get", "example.php?name=value1&name2=value2", true);
```

以下函数有助于将查询字符串参数添加到现有 URL 的末尾：

```
function addURLParam(url, name, value) {
    url += (url.indexOf("?") == -1 ? "?" : "&");
    url += encodeURIComponent(name) + "=" + encodeURIComponent(value);
    return url;
}
```

addURLParam() 函数接受三个参数：要添加参数的 URL、参数名称和参数值。首先，函数检查 URL 是否已包含问号（以确定是否已存在其他参数）。如果不包含，则函数会附加一个问号；否则添加一个和号。接下来，名称和值会被编码并附加到 URL 末尾。最后一步是返回更新后的 URL。

可以使用此函数构建请求的 URL，如下示例所示：

```
var url = "example.php";

// add the arguments
url = addURLParam(url, "name", "Nicholas");
url = addURLParam(url, "book", "Professional JavaScript");

// initiate request
xhr.open("get", url, false);
```

在此处使用 addURLParam() 函数可确保查询字符串格式正确，以便与 XHR 对象一起使用。

## POST 请求

第二常见的请求类型是 POST，通常用于向服务器发送应保存的数据。每个 POST 请求都预期将数据作为请求体提交，而 GET 请求传统上则不这样做。POST 请求的请求体可以包含非常大量的数据，且该数据可以是任何格式。你可以通过将 post 作为 open() 方法的第一个参数来发起 POST 请求。例如：

```
xhr.open("post", "example.php", true);
```

第二部分是将一些数据传递给 send() 方法。由于 XHR 最初主要设计用于处理 XML，你可以传入一个 XML DOM 文档，它会被序列化并作为请求体提交。你也可以传入任何字符串发送到服务器。

默认情况下，POST 请求在服务器看来与 Web 表单提交不同。服务器逻辑需要读取原始 POST 数据来获取你的数据。不过，你可以使用 XHR 模拟表单提交。第一步是将 Content-Type 头设置为 application/x-www-form-urlencoded，这是提交表单时设置的内容类型。第二步是创建适当格式的字符串。如第 14 章所述，POST 数据以与查询字符串相同的格式发送。如果页面上已有表单需要序列化并通过 XHR 发送到服务器，可以使用第 14 章中的 serialize() 函数来创建该字符串，如下所示：

```
function submitData(){
 var xhr = createXHR();
 xhr.onreadystatechange = function(){
 if (xhr.readyState == 4){
 if ((xhr.status >= 200 && xhr.status < 300) || xhr.status == 304){
 alert(xhr.responseText);
 } else {
 alert("Request was unsuccessful: " + xhr.status);
 }
 }
 };
 xhr.open("post", "postexample.php", true);
 xhr.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
 var form = document.getElementById("user-info");
 xhr.send(serialize(form));
 }
```

XHRPostExample01.htm

在此函数中，ID 为 "user-info" 的表单中的表单数据会被序列化并发送到服务器。PHP 文件 postexample.php 随后可以通过 $_POST 检索已发布的数据。请参考以下示例：

```
<?php
 header("Content-Type: text/plain");
 echo <<<EOF
 Name: $_POST['user-name']
 Email: $_POST['user-email']
 EOF;
 ?>
```

postexample.php

如果不包含 Content-Type 头，数据将不会出现在 $_POST 超全局中——你需要使用 $HTTP_RAW_POST_DATA 来访问它。

> POST 请求相关的开销比 GET 请求更大。从性能角度来看，发送相同数据量时，GET 请求的速度可比 POST 请求快两倍。

## XMLHttpRequest 第 2 级

XHR 对象作为事实标准的流行程度，促使 W3C 制定了官方规范来规范其行为。XMLHttpRequest 第 1 级仅定义了 XHR 对象已存在的实现细节。XMLHttpRequest 第 2 级进一步发展了 XHR 对象。并非所有浏览器都实现了第 2 级规范的所有部分，但所有浏览器都实现了部分功能。

## FormData 类型

在现代 Web 应用程序中，经常需要序列化表单数据，因此 XMLHttpRequest 第 2 级规范引入了 FormData 类型。FormData 类型使得既可以序列化现有表单，也可以创建与表单相同格式的数据，以便通过 XHR 轻松传输。以下代码创建一个 FormData 对象并用一些数据填充它：

```
var data = new FormData();
data.append("name", "Nicholas");
```

append() 方法接受两个参数，一个键和一个值，本质上是表单字段的名称和该字段包含的值。你可以添加任意多个这样的键值对。也可以通过将表单元素传递给 FormData 构造函数，使用表单元素中已有的数据来预填充键值对：

```
var data = new FormData(document.forms[0]);
```

获得 FormData 实例后，可以将其直接传递给 XHR send() 方法，如下示例所示：

![](img/aa3758c8bb399783ef1ddf650540c2c3_751_0.png)

```
var xhr = createXHR();
xhr.onreadystatechange = function() {
    if (xhr.readyState == 4) {
        if ((xhr.status >= 200 && xhr.status < 300) || xhr.status == 304) {
            alert(xhr.responseText);
        } else {
            alert("Request was unsuccessful: " + xhr.status);
        }
    }
};
xhr.open("post", "postexample.php", true);
var form = document.getElementById("user-info");
xhr.send(new FormData(form));
```

XHRFormDataExample01.htm

FormData 类型的便利之处在于，你不需要在 XHR 对象上显式设置任何请求头。XHR 对象会识别传入的数据类型为 FormData 实例，并适当配置头部。

