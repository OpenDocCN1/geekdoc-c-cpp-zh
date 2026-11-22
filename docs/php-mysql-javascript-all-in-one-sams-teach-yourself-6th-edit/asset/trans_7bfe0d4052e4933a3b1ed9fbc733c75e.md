

## 答案

- 1. 该语句为错误。在函数调用中，无论是否向函数传递参数，都必须始终包含括号。

- 2. 必须使用 return 关键字。

- 3. 使用 class 关键字，如下所示：

```
class emptyClass {
}
```

- 4. 声明为 private 的变量只能在类本身中使用。

- 5.

```
$age = 22;
if (($age >= 18) && ($age <= 35)) {
    echo "Youth message";
} else {
    echo "Generic message";
}
```

## 练习

- 创建一个函数，接受四个字符串变量，返回一个包含 HTML 表格元素的字符串，并将每个变量放入其自己的单元格中。

- 创建一个名为 baseCalc() 的类，用于存储两个数字作为属性。接下来，创建一个名为 calculate() 的方法，将数字打印到浏览器中。

- 现在创建名为 addCalc()、subCalc()、mulCalc() 和 divCalc() 的类，它们继承 baseCalc() 的功能但重写 calculate() 方法，然后将相应的总计打印到浏览器中。

## 第 14 章

### 使用 Cookie 和用户会话

## 本章你将学到：

- 如何存储和检索 Cookie 信息
- 什么是会话变量及其工作原理
- 如何启动或恢复会话
- 如何在会话中存储变量
- 如何销毁会话
- 如何取消设置会话变量
- 浏览器的本地存储和会话存储之间有什么区别

在由 HTTP（超文本传输协议，即 Web 上数据传输的方式）控制的在线世界中，Cookie 和会话是存储和传输特定于你的少量信息的一种手段，以帮助该通信进行。例如，在你浏览在线购物网站的整个期间，存储在 Web 浏览器中的一段文本会将你的操作（例如将商品添加到购物车）标识为属于你。

JavaScript 和 PHP 都包含用于管理和跟踪用户信息的内置语言功能，包括简单的 Cookie 和全面的用户会话。

## Cookie 简介

你可以在 JavaScript 或 PHP 脚本中使用 Cookie 来存储关于用户的少量信息。Cookie 是用户的浏览器根据服务器或脚本的请求存储的少量数据。每个 Cookie 包含名称、值和过期日期，以及主机和路径信息。只要存储的数据总量不超过 4KB，Web 浏览器可以为单个网站处理多达 30 个 Cookie。

设置 Cookie 后，只有源主机可以读取数据，从而确保尊重用户的隐私。此外，用户可以配置其浏览器，以在收到所有 Cookie 时收到通知，甚至拒绝所有 Cookie 请求。出于此原因，Cookie 应适度使用，不应在事先警告用户之前，将其作为环境设计的基本元素来依赖。

## Cookie 的结构

JavaScript 和 PHP 脚本都可以发送 Cookie，通过 HTTP 头部发送的信息的底层结构可能如下所示：

```
HTTP/1.1 200 OK
Date: Sat, 15 Jul 2017 10:50:58 GMT
Server: Apache/2.4.18 (Ubuntu) PHP/7.1.6
X-Powered-By: PHP/7.1.6
Set-Cookie: vegetable=artichoke; path=/; domain=yourdomain.com
Connection: close
Content-Type: text/html
```

此示例特定于通过 PHP 发送的 Cookie，但发送的信息类型相同。在此示例中，Set-Cookie 头部包含名称/值对、路径和域。如果设置了过期字段，则提供浏览器应“忘记”Cookie 值的日期。如果未设置过期日期（如本示例所示），则 Cookie 在用户会话过期时过期——即当用户关闭浏览器时。

路径和域字段协同工作：路径是域上找到的目录，Cookie 应在其下发送回服务器。如果路径是斜杠（/），这是常见的情况，则表示 Cookie 可以被文档根目录下的任何文件读取。如果路径是 /products/，则 Cookie 只能被特定网站 /products/ 目录内的文件读取。

域字段表示允许基于 Cookie 的通信的 Internet 域。例如，如果你的域是 www.yourdomain.com，并且你将 www.yourdomain.com 用作 Cookie 的域值，则 Cookie 仅在用户浏览 www.yourdomain.com 网站时有效。如果在用户浏览过程中将其发送到 www2.yourdomain.com 或 billing.yourdomain.com 等域，这可能会带来问题，因为原始 Cookie 将不再有效。因此，通常只需在 Cookie 定义的域字段值开头加上一个点，省略主机（例如，.yourdomain.com）。这样一来，Cookie 对“yourdomain.com”域上的所有主机都有效。

## 访问 Cookie

如果 Web 浏览器配置为存储 Cookie，它会保留基于 Cookie 的信息直到过期日期。如果浏览器指向与 Cookie 的路径和域匹配的任何页面，它会将 Cookie 重新发送到服务器。浏览器的头部可能如下所示：

```
GET / HTTP/1.1
Connection: Keep-Alive
Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/51.0.2704.106 Safari/537.36
Host: www.yourdomain.com
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0
Accept-Encoding: gzip, deflate, sdch
Accept-Language: en-US
Cookie: vegetable=artichoke
```

然后 PHP 脚本可以通过环境变量 HTTP_COOKIE 或作为 $_COOKIE 超全局变量的一部分来访问 Cookie，你可以通过三种不同的方式访问它：

```
echo $_SERVER['HTTP_COOKIE']; // will print "vegetable=artichoke"
echo getenv('HTTP_COOKIE'); // will print "vegetable=artichoke"
echo $_COOKIE['vegetable']; // will print "artichoke"
```

你可以通过 JavaScript 中的 document.cookie 访问 Cookie，它返回 Web 浏览器中当前加载的文档关联的所有 Cookie。假设你在代码中放入如下一段 JavaScript：

```
console(document.cookie);
```

在这种情况下，它将在浏览器的控制台中打印 Cookie 的内容（在此示例中为 vegetable=artichoke），通常可以通过浏览器的开发者工具访问（查看所选浏览器的帮助菜单）。

## 设置 Cookie

在本节中，你将学习如何在 PHP 和 JavaScript 中设置 Cookie。无论哪种语言设置的 Cookie，都可以被另一种语言（以及此处未提及的语言）完全访问，因为这些信息最终存储在你的 Web 浏览器中，并附加到所做的任何服务器端或客户端请求。换句话说，Cookie 是如何到达那里并不重要；一旦到达，就可以读取。

你可以在 PHP 脚本中以两种方式设置 Cookie。首先，你可以使用 header() 函数设置 Set-Cookie 头部。header() 函数需要一个字符串，该字符串随后包含在服务器响应的头部部分中。由于头部会自动为你发送，因此 header() 必须在向浏览器发送任何输出之前调用：

```
header("Set-Cookie: vegetable=artichoke; expires=Sat, 15-Jul-2017 13:00:00 GMT; path=/; domain=.yourdomain.com");
```

虽然不困难，但这种设置 Cookie 的方法要求你构建一个函数来构造头部字符串。虽然像本示例中那样格式化日期以及对名称/值对进行 URL 编码并非特别艰巨的任务，但它们是重复性的。幸运的是，PHP 提供了一个已经完成所有这些工作的函数：setcookie()。

setcookie() 函数如其名称所示——它输出一个 Set-Cookie 头部。出于此原因，与之前一样，它应在向浏览器发送任何其他内容之前调用。

