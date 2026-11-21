

## 嗨，Craig！

```
> express@1.0.0 start
> nodemon index.js

[nodemon] 2.0.15
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting `node index.js`
{
  port: 3000,
  dir: {
    root: '/home/craig/apps/express/',
    static: '/home/craig/apps/express/static/',
    views: '/home/craig/apps/express/views/',
    routes: '/home/craig/apps/express/routes/'
  }
}
Example app listening at http://localhost:3000
/hello/craig
/hello/au/craig
```

请参阅 course code/ch05/express02 目录及相关视频，以运行目前为止创建的代码。

## 练习

尝试以下更新，以改善你的 Express 编码体验：

- 改进消息模板以添加样式表。*（提示：CSS 可能是一个静态文件。）*
- 创建并使用一个新模板，该模板还将当前 URL 输出到页面。*（提示：作为 req 传递的 Express Request 对象可以提供帮助。）*
- 创建一个新路由器，以类似“你好”示例的方式说“再见”。

## 摘要

本章介绍了用于服务器端 Web 应用程序的 Express 框架。其他 Node.js 服务器框架遵循类似的约定，有些与 Express 中间件兼容。

这只是可能性的开始。在接下来的章节中，我们将探讨在 Express 应用程序中处理表单数据、实现 REST API 和操作数据库的方法。

## 测验

1. Express 是：

- a. 类似于 Apache 或 NGINX，但可使用 Node.js 代码进行编程
- b. 一个 Node.js 服务器端应用程序框架
- c. 几个 Node.js Web 服务器框架之一
- d. 以上全部

2. Express 通常作为以下内容安装在项目中：

- a. 全局模块
- b. 开发依赖项
- c. 依赖项
- d. 单个静态 JavaScript 文件

3. package.json 文件用于：

- a. 存储有关 Node.js 应用程序的配置信息
- b. 存储应用程序运行时数据
- c. 配置 npm
- d. 以上全部

4. Express 中间件函数：

- a. 是 Express 的内部模块
- b. 在 Express 应用程序启动时运行
- c. 可以处理或操作 HTTP 请求和响应
- d. 在 Express 应用程序关闭时运行

5. 中间件函数按顺序传递以下参数：

- a. next 函数、Request 对象、Response 对象
- b. Request 对象、Response 对象、next 函数
- c. next 函数、Response 对象、Request 对象
- d. Response 对象、Request 对象、next 函数

## 第 6 章：使用 Express 处理表单数据

除非你在创建静态网站，否则处理从 HTML 表单发布的用户数据是所有 Web 应用程序的核心。在本章中，你将学习 Express 如何：

- 解析通常在 HTTP GET 请求中发送的查询字符串数据（参见“处理 HTTP GET 查询字符串”部分）
- 解析通常在 HTTP POST 请求中发送的已发布正文数据（参见“处理 HTTP POST 正文数据”部分）
- 接收通常在 multipart/form-data HTTP POST 中发送的上传文件（参见“处理上传的文件”部分）

### 代码示例

下面提供的 Express 示例故意省略了前一章中推荐的一些选项。省略压缩、路由中间件和 404 页面等功能可以使代码更简洁——但请务必不要在你的项目中忘记它们！

### 清理用户输入

数据处理俱乐部的规则：

- 1. 永远不要信任用户数据。
- 2. 参见 #1。

用户数据必须始终在服务器上清理。你可能有强大的 HTML 和 JavaScript 验证，但无法保证请求来自浏览器或按预期工作。在数据被用于其他地方之前，请务必检查数据——尤其是当它输出到 HTML 页面时。（注意 EJS <%= 会转义 HTML。）

传入的字段数据将是字符串，因此你可以使用正则表达式检查特定格式，并解析为数字、日期或对象等类型以检查错误。express-validator 模块提供一系列验证和清理函数。

为简洁起见，下面的示例不检查任何传入数据，因此请不要在实时服务器上使用它们！

### 处理 HTTP GET 查询字符串

数据可以通过 URL 查询字符串传递，由 ? 和一系列由 & 分隔的 name=value 对表示——例如 http://localhost:3000/?a=1&b=2&c=3。查询字符串通常添加到 HTTP GET 请求中，尽管它们可以由任何方法使用。

Express 自动解析查询字符串，并在 Request.query 属性中返回一个名称/值对象。上面的示例 URL 返回一个对象：

```
{
 a: 1,
 b: 2,
 c: 3
}
```

code/ch06/express-get 中的示例代码提供了一个简单的示例。模板 views/form.ejs 实现了一个 HTML <form>，其方法设置为 "get" 并将其发布到自身。顶部的表格显示在 data 对象中传递的所有名称/值对：

```
<%- include('partials/_htmlhead'); -%>
<h1><%= title %></h1>
<% if (data) { %>
<p>Data received in last request:</p>
<table>
<% for (const name in data) { %>
<tr>
<th>
<%= name %>:</th>
<td>
<%= data[name] %>
</td>
</tr> <% } %>
</table>

<% } %>

<p>Submission form:</p>

<form action="/" method="get">
<div>
<label for="name">name</label>
<input type="text" id="name" name="name" value="<%= data.name %>" />
</div>
<div>
<label for="job">job</label>
<input type="text" id="job" name="job" value="<%= data.job %>" />
</div>
<div>
<label for="nodejs">like Node.js?</label>
<input type="checkbox" id="nodejs" name="nodejs" value="yes" <% if (data.nodejs) { %> checked<% } %> />
</div>
<input type="hidden" name="date" value="<%= new Date(); %>" />
<button>submit</button>
</form>

<%- include('partials/_htmlfoot'); -%>
```

（注意 views/partials/_htmlhead.ejs 提供了一点内联 CSS 样式。）

index.js 入口脚本设置 EJS 模板引擎，并在对根 / URL 发出 GET 请求时呈现表单模板。传递给模板的对象包含：

- 页面标题
- 设置为 req.query 的 data 属性

```
// Express application
import express from 'express';

// configuration
const cfg = { port: process.env.PORT || 3000
};

// Express initiation
const app = express();

// use EJS templates
app.set('view engine', 'ejs');
app.set('views', 'views');

// render form
app.get('/', (req, res) => {
    res.render('form', {
        title: 'Parse HTTP GET data',
        data: req.query
    });
});

// start server
app.listen(cfg.port, () => {
    console.log(`Example app listening at http://localhost:${cfg.port}`);
});
```

运行 `npm install` 安装 Express 和 EJS 依赖项后，使用 `npm start` 启动服务器，并在浏览器中导航到 [http://localhost:3000/](http://localhost:3000/)。

### 解析 HTTP GET 数据

上次请求中接收到的数据：

提交表单：

- name: Craig
- job: developer
- 喜欢 Node.js？: [x]
- 提交

```
craig@craigdev:~/apps/express-get$ npm start
> express@1.0.0 start
> nodemon index.js

[nodemon] 2.0.15
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting `node index.js`
Example app listening at http://localhost:3000
```

输入一些数据并点击提交。URL 查询字符串会更改，并显示所有名称/值对。（注意日期作为隐藏输入值传递。）

### 解析 HTTP GET 数据

上次请求中接收到的数据：

- name: Craig
- job: developer
- nodejs: yes
- date: Thu Nov 25 2021 15:41:47 GMT+0000 (格林威治标准时间)

提交表单：

- name Craig
- job developer
- 喜欢 Node.js？[x]
- 提交

请参阅 course code/ch06/express-get 目录及相关视频以运行此代码。

### 处理 HTTP POST 正文数据

通过将方法设置为 "post" 的 HTML <form> 发送的 HTTP POST 会将所有数据放在请求正文中。Express 默认不解析此数据，并需要 express.urlencoded() 中间件函数来填充 Request.body 属性，该属性包含一个包含名称/值对的对象。

### body-parser 模块

较旧版本的 Express 不包含正文解析函数，因此你可能在其他教程中看到对 body-parser 模块的引用。

code/ch06/express-post 中的代码提供了一个简单的示例。模板 views/form.ejs 与上面 GET 示例中显示的模板相同（在“处理 HTTP GET 查询字符串”部分），只是 <form> 方法设置为 "post"。

index.js 入口脚本设置 EJS 模板引擎，然后像这样定义正文解析中间件：

```
// body parsing
app.use(express.urlencoded({ extended: true }));
```

extended 语法选项使用 qs 模块创建一个更丰富的 Request 正文对象，带有嵌套属性和数组（如果你已适当定义表单字段）。

对根 / URL 的初始页面加载是 HTTP GET 请求，而表单提交是 HTTP POST 请求。与将这些定义为单独路由不同，index.js 入口脚本使用 app.all()，以便单个函数处理所有 HTTP 方法。它呈现表单模板并传递一个对象，其中 data 属性设置为 req.body：

```
// Express application
import express from 'express';

// configuration
const cfg = { port: process.env.PORT || 3000
```

