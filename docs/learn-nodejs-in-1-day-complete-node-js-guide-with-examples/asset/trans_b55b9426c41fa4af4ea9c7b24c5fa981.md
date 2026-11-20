

![](img/cbcb6538723209554d9dc578069d9e55_19_0.png)

## 步骤 3)

现在，您的计算机充当服务器！如果有人尝试通过端口 8080 访问您的计算机，他们将收到一条“Hello World！”消息作为回复！

## 步骤 4)

启动您的互联网浏览器，并在地址栏中输入：http://localhost:8080

## 输出

![](img/cbcb6538723209554d9dc578069d9e55_19_1.png)

## 摘要

- 我们了解了通过 Node.js 网站提供的 msi 安装模块安装 Node.js 的过程。此安装会安装在客户端上运行 Node.js 应用程序所需的必要模块。
- Node.js 也可以通过包管理器进行安装。Windows 的包管理器称为 Chocolatey。通过在命令提示符中运行一些简单命令，Chocolatey 包管理器会自动下载必要文件，然后将其安装在客户端计算机上。
- 一个简单的 Node.js 应用程序包括创建一个监听特定端口的服务器。当请求到达服务器时，客户端会自动向客户端发送 'Hello World' 响应。

## 第 3 章：模块

Node.js 中的模块是将代码在单个单元中进行逻辑封装。将代码以这种方式隔离始终是良好的编程实践，以便使其在未来更易于管理和维护。Node.js 中的模块正是为此而生。

由于每个模块都是具有自身封装功能的独立实体，它可以作为独立的工作单元进行管理。

在本教程中，我们将了解如何在 Node.js 中使用模块。

### 什么是 Node.js 中的模块？

如前所述，Node.js 中的模块是将代码封装在单独逻辑单元中的一种方式。市场上有许多现成的模块可用于 Node.js。

以下是 Node.js 应用程序中使用的一些流行模块

- 1. Express 框架 – Express 是一个极简且灵活的 Node.js Web 应用程序框架，为 Web 和移动应用程序提供了一组强大的功能。
- 2. Socket.io - Socket.IO 实现基于事件的实时双向通信。此模块适合创建基于聊天的应用程序。
- 3. Jade - Jade 是一个高性能模板引擎，使用 JavaScript 为 Node 和浏览器实现。
- 4. MongoDB - MongoDB Node.js 驱动程序是 MongoDB 官方支持的 Node.js 驱动程序。
- 5. Restify - restify 是一个轻量级框架，类似于 Express，用于构建 REST API。
- 6. Bluebird - Bluebird 是一个功能齐全的 Promise 库，专注于创新功能和性能。

### 在 Node.js 中使用模块

要在 Node.js 应用程序中使用模块，首先需要使用 Node 包管理器进行安装。

以下命令行展示了如何安装名为 "express" 的模块。

npm install express

```
C:\Users\Chirag_Guru99>npm install express
npm WARN saveError ENOENT: no such file or directory, open 'C:\Users\Chirag_Guru99\package.json'
npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN enoent ENOENT: no such file or directory, open 'C:\Users\Chirag_Guru99\package.json'
npm WARN Chirag_Guru99 No description
npm WARN Chirag_Guru99 No repository field.
npm WARN Chirag_Guru99 No README data
npm WARN Chirag_Guru99 No license field.

+ express@4.15.4
added 42 packages in 52.123s
```

- 上述命令将下载包含 "express 模块" 的必要文件，并处理安装。
- 模块安装完成后，要在 Node.js 应用程序中使用模块，需要使用 'require' 关键字。这个关键字是 Node.js 用于将模块的功能纳入应用程序的方式。

让我们看一个如何使用 "require" 关键字的示例。以下 "Guru99" 代码示例展示了如何使用 require 函数。

```
var express=require('express');
var app=express();
app.set('view engine', 'jade');
app.get('/',function(req,res)
});
var server=app.listen(3000,function()
{
});
```

- 1. 在第一条语句中，我们就使用了 "require" 关键字来引入 express 模块。"express" 模块是一个针对 Node.js 开发优化的 JavaScript 库。这是最常用的 Node.js 模块之一。
- 2. 模块引入后，要使用模块中的功能，需要创建一个对象。这里创建了 express 模块的一个对象。
- 3. 使用 "require" 命令引入模块并创建 "对象" 后，可以调用 express 模块所需的方法。这里我们使用 set 命令设置视图引擎，用于设置 Node.js 中使用的模板引擎。注意：-（仅供读者理解，模板引擎是通过从数据文件中获取数据来向应用程序注入值的一种方法。这一概念在 Angular JS 中非常流行，其中使用花括号 {{ key }} 来替换网页中的值。花括号中的 'key' 基本上表示将在页面显示时被值替换的变量。）
- 4. 这里我们使用 listen 方法使应用程序监听特定端口号。

### 创建 NPM 模块

Node.js 有能力创建自定义模块，并允许您将这些自定义模块包含在 Node.js 应用程序中。

让我们看一个如何创建自己的模块并将其包含在主应用程序文件中的简单示例。我们的模块只需执行一个简单的任务：将 2 个数字相加。

让我们按照以下步骤了解如何创建模块并将其包含在应用程序中。

步骤 1) 创建名为 "Addition.js" 的文件并包含以下代码。此文件将包含模块的逻辑。

以下是要放入此文件的代码：

```
var exports=module.exports={};
exports.AddNumber=function(a,b)
{
return a+b;
};
```

- 1. "exports" 关键字用于确保在此文件中定义的功能可以被其他文件访问。
- 2. 我们然后定义一个名为 'AddNumber' 的函数。此函数定义为接受 2 个参数 a 和 b。该函数被添加到模块 "exports" 中，使其成为一个公共函数，可被其他应用程序模块访问。
- 3. 我们最终使函数返回参数的相加值。

现在我们已经创建了具有将 2 个数字相加功能的自定义模块。现在是时候创建一个应用程序，它将调用此模块。

在下一步中，我们将实际了解如何创建将调用我们自定义模块的应用程序。

步骤 2) 创建名为 "app.js" 的文件，这是您的主应用程序文件，并添加以下代码。

```
var Addition=require( './Addition.js' );
console.log(Addition.AddNumber(1,2));
```

- 1. 我们使用 "require" 关键字来引入 Addition.js 文件中的功能。
- 2. 由于 Addition.js 文件中的函数现在可访问，我们可以调用 AddNumber 函数。在函数中，我们传递 2 个数字作为参数。然后我们在控制台中显示该值。

![](img/cbcb6538723209554d9dc578069d9e55_25_0.png)

### 输出：

- 当您运行 app.js 文件时，控制台日志中将输出值 3。
- 这是因为 Addition.js 文件中的 AddNumber 函数被成功调用，并且返回的值 3 在控制台中显示。

注意：我们目前尚未使用“Node 包管理器”来安装我们的 Addition.js 模块。这是因为该模块已经是本地计算机上项目的一部分。当您在互联网上发布模块时，Node 包管理器才会派上用场，我们将在后续主题中看到这一点。

### 扩展模块

创建模块时，也可以从另一个模块扩展或继承一个模块。

在现代编程中，构建常用模块库，然后在需要时扩展这些常用模块的功能是非常普遍的。

让我们看一个如何在 Node.js 中扩展模块的示例。

#### 步骤 1)

创建基础模块。

在我们的示例中，创建名为 "Tutorial.js" 的文件并放入以下代码。

在此代码中，我们只是创建一个向控制台返回字符串的函数。返回的字符串是 "Guru99 Tutorial"。

```
var exports=module.exports={};
{
exports.tutorial=function()
console.log("Guru99 Tutorial")
}
```

- 1. 使用 exports 模块，以便在此文件中定义的任何函数都可以在 Node.js 的其他模块中使用。
- 2. 我们创建一个名为 tutorial 的函数，可用于其他 Node.js 模块。
- 3. 当此函数被调用时，我们在控制台中显示字符串 "Guru99 Tutorial"。

现在我们已经创建了名为 Tutorial.js 的基础模块。现在是时候创建另一个将扩展此基础模块的模块了。

我们将在下一步中探讨如何执行此操作。

#### 步骤 2)

接下来我们将创建扩展模块。创建一个名为 "NodeTutorial.js" 的新文件，并将以下代码放入文件中。

```
var Tutor=require('./Tutorial.js');
exports.NodeTutorial=function()
{
console.log("Node Tutorial")
function PTutor()
{
var PTutor=Tutor
PTutor.tutorial;
```

