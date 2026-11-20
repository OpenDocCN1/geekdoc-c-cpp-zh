

如果命令执行成功，在浏览器中运行代码时将显示以下输出。

### 输出：

![](img/cbcb6538723209554d9dc578069d9e55_43_0.png)

从输出中，

- 你可以清楚地看到，我们访问 localhost 端口 3000 的 URL 时，页面上将显示字符串 'Hello World'。
- 因为在我们的代码中专门指定了服务器监听端口 3000，因此在浏览此 URL 时可以查看输出。

## 什么是路由

路由是指确定应用程序响应客户端对特定端点请求的方式。

例如，客户端可以针对以下所示的各种 URL 发出 GET、POST、PUT 或 DELETE HTTP 请求；

http://localhost:3000/Books

http://localhost:3000/Students

在上述示例中，

- 如果对第一个 URL 发出 GET 请求，则响应理应是一本书籍列表。
- 如果对第二个 URL 发出 GET 请求，则响应理应是一份学生列表。
- 因此，基于所访问的 URL，Web 服务器上将调用不同的功能，并相应地将响应发送给客户端。这就是路由的概念。

每个路由可以有一个或多个处理函数，在路由匹配时执行。

路由的一般语法如下所示

```
app.METHOD(PATH, HANDLER)
```

其中，

- 1) app 是 express 模块的一个实例
- 2) METHOD 是一个 HTTP 请求方法（GET、POST、PUT 或 DELETE）
- 3) PATH 是服务器上的一个路径。
- 4) HANDLER 是路由匹配时执行的函数。

让我们看看如何在 Express 中实现路由。我们的示例将创建 3 个路由，如下所示：

- 1. 一个 /Node 路由，如果访问此路由，将显示字符串 "Tutorial on Node"
- 2. 一个 /Angular 路由，如果访问此路由，将显示字符串 "Tutorial on Angular"
- 3. 一个默认路由 /，如果访问此路由，将显示字符串 "Welcome to Guru99 Tutorials."

我们的基本代码将与之前的示例保持相同。下面的代码片段是一个补充，用于展示如何实现路由。

```
app.route('/Node').get(function(req,res)
{
res.send("Tutorial on Node");
});
app.route('/Angular').get(function(req,res)
{
res.send("Tutorial on Angular");
});
app.get('/*',function(req,res)
{
res.send('Welcome to Guru99 Tutorials');
});
```

### 代码解释：

- 1. 这里我们定义了一个路由，如果在浏览器中选择 URL **http://localhost:3000/Node**。我们将一个回调函数附加到该路由，当我们浏览到 Node URL 时将调用该函数。

该函数有 2 个参数。

  - 我们将使用的主要参数是 'res' 参数，可用于将信息发送回客户端。
  - 'req' 参数包含有关正在发出的请求的信息。有时，作为请求的一部分可能会发送其他参数，因此可以使用 'req' 参数来查找正在发送的其他参数。

- 2. 如果选择 Node 路由，我们使用 send 函数将字符串 "Tutorial on Node" 发送回客户端。

- 3. 这里我们定义了一个路由，如果在浏览器中选择 URL **http://localhost:3000/Angular**。我们将一个回调函数附加到该路由，当我们浏览到 Angular URL 时将调用该函数。

- 4. 如果选择 Angular 路由，我们使用 send 函数将字符串 "Tutorial on Angular" 发送回客户端。

- 5. 这是默认路由，当有人浏览到应用程序的根路由 – http://localhost:3000 时会被选中。当选择默认路由时，消息 "Welcome to Guru99 Tutorials" 将发送到客户端。

如果命令执行成功，在浏览器中运行代码时将显示以下输出。

### 输出：

![](img/cbcb6538723209554d9dc578069d9e55_46_0.png)

从输出中，

你可以清楚地看到，我们访问 localhost 端口 3000 的 URL 时，页面上将显示字符串 'Welcome to Guru99 Tutorials'。

- 因为在我们的代码中，我们提到默认 URL 将显示此消息。

![](img/cbcb6538723209554d9dc578069d9e55_47_0.png)

从输出中，

你可以看到，如果 URL 已更改为 /Node，则将选择相应的 Node 路由，并显示字符串 "Tutorial on Node"。

![](img/cbcb6538723209554d9dc578069d9e55_47_1.png)

从输出中，

你可以看到，如果 URL 已更改为 /Angular，则将选择相应的 Node 路由，并显示字符串 "Tutorial on Angular"。

## 使用 Express.js 的示例 Web 服务器

从上面的示例中，我们已经了解了如何根据路由决定显示什么输出。这种路由是大多数现代 Web 应用程序所使用的。Web 服务器的另一部分是关于在 Node.js 中使用模板。

在创建快速的即时 Node 应用程序时，一种简单快捷的方法是为应用程序使用模板。市场上有许多可用于制作模板的框架。在我们的案例中，我们将以 Jade 框架为例进行模板制作。

Jade 通过 Node 包管理器安装。可以通过在命令行中执行以下行来完成

```
npm install jade
```

上述命令请求 Node 包管理器下载所需的 Jade 模块并相应地安装它们。

让我们使用新安装的 Jade 框架并创建一些基本模板。

步骤 1) 第一步是创建一个 Jade 模板。创建一个名为 index.jade 的文件并插入以下代码

![](img/cbcb6538723209554d9dc578069d9e55_49_0.png)

- 1. 这里我们指定，当调用此模板时，页面的标题将更改为传递的任何值。
- 2. 我们还指定，标题标签中的文本将被替换为在 Jade 模板中传递的任何内容。

```
var express=require('express');
var app=express();
app.set('view engine', 'jade');
app.get('/', function(req, res)
{
    res.render('index',
    {title: 'Guru99', message: 'Welcome'})
});
var server=app.listen(3000, function() {});
```

### 代码解释：

- 1. 应用程序中首先要指定的是用于渲染模板的 "view engine"。由于我们将使用 Jade 来渲染模板，因此我们相应地指定此项。
- 2. render 函数用于渲染网页。在我们的示例中，我们正在渲染先前创建的模板 (index.jade)。
- 3. 我们将值 "Guru99" 和 "Welcome" 分别传递给参数 "title" 和 "message"。这些值将由 index.jade 模板中声明的 'title' 和 'message' 参数替换。

如果命令执行成功，在浏览器中运行代码时将显示以下输出。

### 输出：

![](img/cbcb6538723209554d9dc578069d9e55_51_0.png)

从输出中，

我们可以看到，页面的标题被设置为 "Guru99"，页面的页眉被设置为 "Welcome."

- 这是因为在我们的 Node.js 应用程序中调用了 Jade 模板。

### 总结

- Express 框架是开发 Node.js 应用程序最常用的框架。Express 框架建立在 Node.js 框架之上，有助于加速服务器应用程序的开发。

- 路由用于根据所发出的请求将用户引导到 Web 应用程序的不同部分。每个路由的响应可以根据需要向用户显示的内容而有所不同。

- 模板可以用于以高效的方式注入内容。Jade 是 Node.js 应用程序中使用最广泛的模板引擎之一。

## 第 6 章：Node.js 与 MongoDB

绝大多数现代 Web 应用程序在后端都有某种数据存储系统来存储数据。例如，如果以 Web 购物应用程序为例，商品价格或特定类型商品的数量等数据将存储在数据库中。

Node.js 框架具有与大多数现代 Web 应用程序通常需要的数据库协同工作的能力。Node.js 可以处理关系型数据库（如 Oracle 和 MS SQL Server）和非关系型数据库（如 MongoDB 和 MySQL）。在本教程中，我们将了解如何在 Node.js 应用程序中使用数据库。

