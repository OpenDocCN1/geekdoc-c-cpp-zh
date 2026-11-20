# NodeJS 一天学会：NodeJS 完全指南 示例






![](img/cbcb6538723209554d9dc578069d9e55_0_0.png)






## 第 1 章：简介

现代 Web 应用程序多年来取得了长足进步，引入了许多流行的框架，例如 bootstrap、Angular JS 等。所有这些框架都基于流行的 JavaScript 框架。

但在开发基于服务器的应用程序时，曾经存在一种空白，而 Node.js 正是应运而生。

Node.js 也基于 JavaScript 框架，但用于开发基于服务器的应用程序。在整个教程中，我们将详细了解 Node.js 以及如何使用它来开发基于服务器的应用程序。

### 什么是 Node.js

Node.js 是一个开源、跨平台的运行时环境，用于开发服务器端 Web 应用程序。Node.js 应用程序使用 JavaScript 编写，可以在多种操作系统上运行。

Node.js 基于事件驱动架构和非阻塞输入/输出 API，旨在优化实时 Web 应用程序的吞吐量和可扩展性。

长期以来，Web 开发可用的框架都基于无状态模型。无状态模型是指在一个会话中生成的数据（例如用户设置信息和发生的事件）不会保留以供下次与该用户的会话使用。

为了在用户请求之间保留会话信息，需要完成大量工作。但使用 Node.js，Web 应用程序终于可以实现实时双向连接，客户端和服务器都可以发起通信，从而自由交换数据。

### 为什么使用 Node.js

我们将在接下来的章节中了解 Node.js 的真正价值，但究竟是什么让这个框架如此著名。多年来，大多数应用程序都基于无状态请求-响应框架。在这类应用程序中，开发人员需要确保放置正确的代码，以便在用户使用系统时保持 Web 会话的状态。

但使用 Node.js Web 应用程序，您现在可以实时工作并进行双向通信。状态会被保留，客户端或服务器都可以发起通信。

### Node.js 的特性

让我们来看看 Node.js 的一些关键特性

- 1. 异步事件驱动 I/O 有助于并发请求处理 – 这可能是 Node.js 最大的卖点。此功能基本上意味着，如果 Node 接收到某个输入/输出操作的请求，它将在后台执行该操作，并继续处理其他请求。

  这与其他编程语言截然不同。下面的代码给出了一个简单示例

  ```
  var fs = require('fs');

   fs.readFile("Sample.txt", function(error, data)
  {

  console.log("Reading Data completed");
  });
  ```

  - 上面的代码片段用于读取名为 Sample.txt 的文件。在其他编程语言中，下一行处理只有在整个文件读取完成后才会发生。
  - 但在 Node.js 的情况下，需要注意的重要代码部分是函数声明 ('function(error,data)')。这称为回调函数。
  - 这里发生的情况是，文件读取操作将在后台启动。在读取文件的同时，其他处理可以同时进行。一旦文件读取操作完成，将调用这个匿名函数，并且文本 "Reading Data completed" 将写入控制台日志。

- 2. Node 使用 V8 JavaScript 运行时引擎，即 Google Chrome 使用的那个引擎。Node 在 JavaScript 引擎之上有一个包装器，使运行时引擎速度更快，因此 Node 中的请求处理也变得更快。

- 3. 并发请求处理 – Node 的另一项关键功能是能够在单个进程中以极低开销处理并发连接。

- 4. Node.js 库使用 JavaScript – 这是 Node.js 开发的另一个重要方面。开发社区的大部分人已经精通 JavaScript，因此，对于懂 JavaScript 的开发人员来说，在 Node.js 中开发变得更加容易。

- 5. Node.js 框架拥有活跃而充满活力的社区。由于社区活跃，框架始终有重要更新可用。这有助于使框架始终与 Web 开发的最新趋势保持同步。

### 谁在使用 Node.js

各种大型公司都在使用 Node.js。以下是其中一些公司的列表。

- PayPal – PayPal 内的许多网站也已开始向 Node.js 过渡。
- LinkedIn - LinkedIn 使用 Node.js 为其移动服务器提供动力，这些服务器为 iPhone、Android 和移动 Web 产品提供支持。
- Mozilla 已实现 Node.js 以支持拥有五亿安装量的浏览器 API。
- eBay 在 Node.js 中托管其 HTTP API 服务

### 何时使用和不使用 Node.js

Node.js 最适合用于流式或基于事件的实时应用程序，例如

- 1. 聊天应用程序

- 2. 游戏服务器 – 需要同时处理数千个请求的快速高性能服务器，那么这是一个理想的框架。

- 3. 适合协作环境 – 这适合管理文档的环境。在文档管理环境中，您会有多人发布文档并通过签出和签入文档进行持续更改。因此，Node.js 适合这些环境，因为 Node.js 中的事件循环可以在文档管理环境中更改文档时触发。

- 4. 广告服务器 – 同样，您可能有数千个请求从中央服务器拉取广告，Node.js 可以是处理此事的理想框架。

- 5. 流媒体服务器 – 使用 Node 的另一个理想场景是多媒体流媒体服务器，客户端有请求从该服务器拉取不同的多媒体内容。

当您需要高并发但较少专用 CPU 时间时，Node.js 非常合适。

最重要的是，由于 Node.js 基于 JavaScript，因此当您构建基于相同 JavaScript 框架的客户端应用程序时，它最合适。

### 何时不使用 Node.js

Node.js 可用于各种目的的许多应用程序，唯一不应该使用它的场景是应用程序需要长时间处理时间。

Node 的结构是单线程的。如果任何应用程序需要在后台执行一些长时间运行的计算。因此，如果服务器正在进行某些计算，它将无法处理任何其他请求。如上所述，当处理需要较少专用 CPU 时间时，Node.js 最合适。





## 第 2 章：下载并安装 Node.js

要开始构建 Node.js 应用程序，第一步是安装 node.js 框架。Node.js 框架适用于从 Windows 到 Ubuntu 和 OS X 的各种操作系统。安装 Node.js 框架后，您即可开始构建第一个 Node.js 应用程序。

Node.js 还可以通过使用自定义模块来嵌入外部功能或扩展功能。这些模块需要单独安装。模块的一个示例是 MongoDB 模块，它允许您从 Node.js 应用程序操作 MongoDB 数据库。

### 如何安装 Node.js

使用 Node.js 的第一步是在客户端系统上安装 Node.js 库。要执行 Node.js 的安装，请执行以下步骤：

**步骤 1)** 访问网站 **https://nodejs.org/en/download/** 并下载所需的二进制文件。在我们的示例中，我们将下载 Node.js 的 32 位安装文件。

![](img/cbcb6538723209554d9dc578069d9e55_11_0.png)

**步骤 2)** 双击下载的 .msi 文件以开始安装。在第一个屏幕上单击“运行”按钮以开始安装。

![](img/cbcb6538723209554d9dc578069d9e55_12_0.png)

单击“运行”按钮

步骤 3) 在下一个屏幕中，单击“下一步”按钮以继续安装。

![](img/cbcb6538723209554d9dc578069d9e55_12_1.png)

单击“下一步”按钮

步骤 4) 在下一个屏幕中，接受许可协议并单击“下一步”按钮。

### 最终用户许可协议

请仔细阅读以下许可协议

Node.js 的使用许可如下：

版权归 Node.js 贡献者所有。保留所有权利。

特此免费授予任何获得本软件及相关文档文件（以下简称“软件”）副本的人无限制地处理本软件的权利，包括但不限于使用、复制、修改、合并、发布、分发、再授权和/或销售软件副本的权利，并允许向其提供软件的人也这样做，但需遵守

接受许可协议并单击“下一步”

步骤 5) 在下一个屏幕中，选择 Node.js 需要安装的位置，然后单击“下一步”按钮。

- 1. 首先输入 Node.js 安装的文件位置。安装后，Node.js 的文件将存储在此处。
- 2. 单击“下一步”按钮以继续安装。

### Node.js 安装向导

#### 目标文件夹

选择自定义位置或单击“下一步”进行安装。

将 Node.js 安装到：

C:\Program Files (x86)\nodejs\

输入安装的文件位置

单击“下一步”按钮

步骤 6) 接受默认组件并单击“下一步”按钮。

### Node.js 安装向导

#### 自定义设置

选择要安装功能的方式。

接受默认组件并单击“下一步”

步骤 7) 在下一个屏幕中，单击“安装”按钮以开始安装。

### Node.js 安装向导

#### 准备安装 Node.js

单击“安装”以开始安装。单击“返回”以查看或更改任何安装设置。单击“取消”以退出向导。

单击“下一步”按钮以开始安装

步骤 8) 单击“完成”按钮以完成安装。

### Node.js 安装向导

#### 已完成 Node.js 安装向导

单击“完成”按钮以退出安装向导。

Node.js 已成功安装。

单击“完成”按钮以完成安装

### 通过包管理器安装 Node.js

在任何客户端计算机上安装 Node.js 的另一种方法是使用“包管理器”。

在 Windows 上，Node.js 包管理器称为 Chocolatey。它被设计为一个去中心化的框架，用于快速安装您需要的应用程序和工具。

要通过 Chocolatey 安装 Node.js，需要执行以下步骤。

**步骤 1) 安装 Chocolatey** - Chocolatey 网站（**https://chocolatey.org/**）有关于如何安装此框架的非常清晰的说明。

- 第一步是在命令提示符窗口中运行以下命令。此命令取自 Chocolatey 网站，是通过 Chocolatey 安装 Node.js 的标准命令。
- 以下命令是 PowerShell 命令，用于调用 Chocolatey 网站上的远程 PowerShell 脚本。此命令需要在 PowerShell 命令窗口中运行。
- 此 PowerShell 脚本会完成下载所需组件并相应安装它们的所有必要工作。

```
@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```

```
WARNING: You can safely ignore errors related to missing log files when
'upgrading from a version of Chocolatey less than 0.9.9.
'Batch file could not be found' is also safe to ignore.
'The system cannot find the file specified' - also safe.

chocolatey.nupkg file not installed in lib.
Attempting to locate it from bootstrapper.
PATH environment variable does not have D:\ProgramData\chocolatey\bin in it. A
ing...

Chocolatey (choco.exe) is now ready.
You can call choco from anywhere, command line or powershell by typing choco.
Run choco /? for a list of functions.
You may need to shut down and restart powershell and/or consoles
first prior to using choco.

Ensuring chocolatey commands are on the path
Ensuring chocolatey.nupkg is in the lib folder
```

步骤 2) 下一步是使用 Chocolatey 包管理器在本地计算机上安装 Node.js。可以通过在命令提示符中运行以下命令来完成。

```
cinst nodejs install
```

```
nodejs.install v5.2.0
The package nodejs.install wants to run 'chocolateyInstall.ps1'.
Note: If you don't run this script, the installation will fail.
Note: To confirm automatically next time, use '-y' or consider setting
'allowGlobalConfirmation'. Run 'choco feature -h' for more details.

Do you want to run the script?
(1) yes
(2) no
(3) print
yes

Downloading nodejs.install 64 bit
  from 'https://nodejs.org/dist/v5.2.0/node-v5.2.0-x64.msi'
Installing nodejs.install...
nodejs.install has been installed.
The install of nodejs.install was successful.
```

如果安装成功，您将收到 Node.js 安装成功的消息。

注意：如果出现类似
"C:\ProgramData\chocolatey\lib\libreoffice\tools\chocolateyInstall.ps1" 的错误，则手动
在路径中创建文件夹

### 在 Node.js 中运行您的第一个 Hello World 应用程序

下载并安装 Node.js 到您的计算机后，让我们尝试在 Web 浏览器中显示“Hello World”。

创建名为 firstprogram.js 的 Node.js 文件

```
var http = require('http');

http.createServer(function (req, res) {
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end('Hello World!');
}).listen(8080);
```

#### 代码说明：

- 1. “require” 函数的基本功能是读取 JavaScript 文件，执行该文件，然后返回一个对象。使用此对象，可以使用 require 函数调用的模块中提供的各种功能。因此在我们的例子中，由于我们想要使用 http 的功能，我们正在使用 require(http) 命令。
- 2. 在代码的第 2 行中，我们正在创建一个基于简单函数的服务器应用程序。每当向我们的服务器应用程序发出请求时，就会调用此函数。
- 3. 当收到请求时，我们要求我们的函数向客户端返回“Hello World”响应。writeHead 函数用于向客户端发送标头数据，而 end 函数将关闭与客户端的连接。
- 4. 然后我们使用 .listen 函数使我们的服务器应用程序在端口号 8080 上监听客户端请求。您可以在此处指定任何可用端口。

#### 执行代码

步骤 1) 将文件保存到您的计算机：C:\Users\Your Name\firstprogram.js

步骤 2) 在命令提示符中，导航到存储文件的文件夹。输入命令

```
Node firstprogram.js
```





![](img/cbcb6538723209554d9dc578069d9e55_19_0.png)

#### 步骤 3)

现在，您的计算机充当服务器！如果有人尝试通过端口 8080 访问您的计算机，他们将收到一条“Hello World！”消息作为回复！

#### 步骤 4)

启动您的互联网浏览器，并在地址栏中输入：http://localhost:8080

#### 输出

![](img/cbcb6538723209554d9dc578069d9e55_19_1.png)

### 摘要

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

#### 输出：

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




}
}

注意，关于上述代码的以下要点

- 1. 我们在新模块文件本身中使用了 "require" 函数。由于我们将扩展现有模块文件 "Tutorial.js"，因此需要先包含它，然后再进行扩展。
- 2. 然后我们创建一个名为 "NodeTutorial" 的函数。该函数将执行 2 件事，

  - 它将把字符串 "Node Tutorial" 发送到控制台。
  - 它将把来自基础模块 "Tutorial.js" 的字符串 "Guru99 Tutorial" 发送到我们的扩展模块 "NodeTutorial.js"。

- 1. 这里我们正在执行第一步，将字符串 "Node Tutorial" 发送到控制台。
- 2. 下一步是调用我们 Tutorial 模块中的函数，该函数将把字符串 "Guru99 Tutorial" 输出到 console.log。

#### 步骤 3) 创建你的主 app.js 文件，它是你的主应用程序文件，并包含以下代码。

```
var localTutor=require('./NodeTutorial.js');
localTutor.NodeTutorial();
localTutor.NodeTutorial.pTutor();
```

上述代码执行以下操作：

- 1. 我们的主应用程序文件现在调用 "NodeTutorial" 模块。
- 2. 我们正在调用 "NodeTutorial" 函数。通过调用此函数，文本 "Node Tutorial" 将在控制台日志中显示。
- 3. 由于我们已扩展 Tutorial.js 模块并公开了名为 pTutor 的函数。它还调用 Tutorial.js 模块中的教程模块，文本 "Guru99 Tutorial" 也将显示到控制台。

#### 输出：

由于我们使用 Node 执行了上述 app.js 代码，我们将在 console.log 文件中得到以下输出

- Node Tutorial
- Guru99 Tutorial

### 发布 NPM(Node Package Manager) 模块

任何人都可以将自己的模块发布到自己的 GitHub 仓库。

通过将模块发布到中心位置，你就不必在每台需要它的机器上亲自安装了。

相反，你可以使用 npm 的 install 命令来安装你已发布的 npm 模块。

发布 npm 模块需要遵循以下步骤

#### 步骤 1) 在 GitHub（一个在线代码仓库管理工具）上创建你的仓库。它可用于托管你的代码仓库。

#### 步骤 2) 你需要告诉本地 npm 安装你是谁。这意味着我们需要告诉 npm 这个模块的作者是谁，电子邮件 ID 是什么，以及任何需要与此 ID 关联的公司 URL。所有这些详细信息在发布 npm 模块时都会添加到你的 npm 模块中。

以下命令设置 npm 模块作者的名称、电子邮件和 URL。

```
npm set init.author.name "Guru99."
npm set init.author.email "guru99@gmail.com"
npm set init.author.url http://Guru99.com
```

#### 步骤 3) 下一步是使用上一步提供的凭据登录 npm。要登录，你需要使用以下命令

```
npm login
```

#### 步骤 4) 初始化你的包 – 下一步是初始化包以创建 package.json 文件。可以通过发出以下命令来完成

```
npm init
```

当你发出上述命令时，系统会提示你回答一些问题。最重要的是你的模块的版本号。

#### 步骤 5) 发布到 GitHub – 下一步是将源文件发布到 GitHub。可以通过运行以下命令来完成。

```
git add .
git commit -m "Initial release"
git tag v0.0.1
git push origin master --tags
```

#### 步骤 6) 发布你的模块 – 最后一步是将你的模块发布到 npm 注册表。

这是通过以下命令完成的。

```
npm publish
```

### 使用 npm 管理第三方包

正如我们所见，“Node 包管理器”具有管理 Node.js 应用程序所需模块的能力。

让我们来看看 node 包管理器中用于管理模块的一些可用功能

- 1. 全局模式下安装包 – 模块可以在全局级别安装，这基本上意味着这些模块将可用于本地机器上的所有 Node.js 项目。

下面的示例展示了如何使用全局选项安装 "express 模块"。

```
npm install express --global
```

上述语句中的全局选项允许模块在全局级别安装。

- 2. 列出本地机器上安装的所有全局包。可以通过在命令提示符中执行以下命令来完成

```
npm list --global
```

如果你之前在系统上安装过 "express 模块"，将显示以下输出。

这里你可以看到本地机器上安装的不同模块。

```
type-is@1.6.10 <media-typer@0.3.0, mime-types@2.1.8>
C:\Users\Administrator>npm list --global
C:\Users\Administrator\AppData\Roaming\npm
└─┬ express@4.13.3
  ├── accepts@1.2.13
  │ ├── mime-types@2.1.8
  │ └── mime-db@2.0.0
  ├── negotiator@0.5.3
  ├── array-flatten@1.1.1
  ├── content-disposition@0.5.0
  ├── content-type@1.0.1
  ├── cookie@1.0.3
  ├── cookie-signature@1.0.6
  ├── debug@2.2.0
  │ └── ms@0.7.1
  ├── depd@1.0.1
  ├── escape-html@1.0.2
  ├── etag@1.7.0
  ├── finalhandler@0.4.0
  │ └── unpipe@1.0.0
  ├── fresh@0.3.0
  ├── merge-descriptors@1.0.0
  ├── methods@1.1.1
  ├── on-finished@2.3.0
  │ └── ee-first@1.1.1
  ├── parseurl@1.3.0
  ├── path-to-regexp@0.1.7
  ├── proxy-addr@1.0.10
  │ ├── forwarded@0.1.0
  │ └── ipaddr.js@1.0.5
  ├── qs@4.0.0
  ├── range-parser@1.0.3
  ├── send@0.13.0
  │ ├── destroy@1.0.3
  │ ├── http-errors@1.3.1
  │ │ └── inherits@2.0.1
  │ ├── mime@1.3.4
  │ └── ms@0.7.1
  ├── statuses@1.2.1
  ├── type-is@1.10.0
  │ └── media-typer@0.3.0
  │   └── mime-types@2.1.8
  │     └── mime-db@2.0.0
  ├── utils-merge@1.0.0
  └── vary@1.0.1
```

- 3. 安装特定版本的包 – 有时可能需要仅安装包的特定版本。一旦你知道要安装的包及其相关版本，你可以使用 npm install 命令来安装该特定版本。

下面的示例展示了如何安装名为 underscore 的模块，特定版本为 1.7.0

```
npm install underscore@1.7.0
```

- 4. 更新包版本 – 有时系统中可能有较旧版本的包，你可能希望更新到市场上可用的最新版本。为此，可以使用 npm update 命令。

下面的示例展示了如何将 underscore 包更新到最新版本

```
npm update underscore
```

- 5. 搜索特定包 – 要搜索特定版本是否在本地系统上可用，可以使用 npm 的 search 命令。下面的示例将检查 express 模块是否已安装在本地机器上。

```
npm search express
```

- 6. 卸载包 – 就像你可以安装包一样，你也可以卸载包。包的卸载是通过 npm 的 uninstall 命令完成的。

下面的示例展示了如何卸载 express 模块

```
npm uninstall express
```

### 什么是 package.json 文件

"package.json" 文件用于保存特定项目的元数据。这些信息为 Node 包管理器提供了必要的信息，以了解应如何处理项目及其依赖项。

package.json 文件包含项目描述、特定分发版中的项目版本、许可证信息和配置数据等信息。

package.json 文件通常位于 Node.js 项目的根目录中。

让我们举个例子，看看通过 npm 安装时模块的结构是什么样的。

下面的快照显示了 express 模块在包含到你的 Node.js 项目时的文件内容。从快照中，你可以看到 express 文件夹中的 package.json 文件。

![](img/cbcb6538723209554d9dc578069d9e55_33_0.png)

如果你打开 package.json 文件，你会看到文件中有大量信息。

下面是文件的一部分快照。express@~4.13.1 提及了正在使用的 express 模块的版本号。




```json
{
    "_args": [
        [
            "express@~4.13.1",
        ]
    ],
    "_from": "express@>=4.13.1 <4.14.0",
    "_id": "express@4.13.3",
    "_inCache": true,
    "_installable": true,
    "_location": "/express",
    "_npmUser": {
        "email": "doug@somethingdoug.com",
        "name": "dougwilson"
    }
```

### 摘要

- Node.js 中的模块是对单个单元中代码的逻辑封装。将代码分离为模块，可使其在未来用途中更易于管理和维护
- 市场上有许多可用于 Node.js 的模块，例如 express、underscore、mongoDB 等
- Node 包管理器 (npm) 用于下载和安装模块，随后可在 Node.js 应用程序中使用这些模块
- 可以创建自定义 NPM 模块，扩展这些模块，并发布这些模块
- Node 包管理器拥有一整套命令，用于管理本地系统上的 npm 模块，例如安装、卸载、搜索等
- package.json 文件用于保存 npm 模块的完整元数据信息

## 第 4 章：创建服务器并获取数据

Node.js 框架主要用于创建基于服务器的应用程序。该框架可轻松用于创建向用户提供内容的 Web 服务器。

有多种模块可用，例如 "http" 和 "request" 模块，它们有助于在 Web 服务器领域处理与服务器相关的请求。我们将了解如何使用 Node.js 创建基本的 Web 服务器应用程序。

### 使用 HTTP 将 Node.js 作为 Web 服务器

让我们看一个如何创建并运行第一个 Node.js 应用程序的示例。

我们的应用程序将创建一个简单的服务器模块，该模块将监听端口 7000。如果通过浏览器对此端口发出请求，则服务器应用程序将向客户端发送 'Hello World' 响应。

```
var http = require('http')
var server = http.createServer(function(request, response)
{
    response.writeHead(200,
    {"Content-Type" : "text/plain"});
    response.end("Hello World\n");
});
server.listen(7000);
```

#### 代码说明：

- 1. require 函数的基本功能是读取 JavaScript 文件、执行该文件，然后返回 exports 对象。因此在我们的情况中，由于我们想要使用 http 模块的功能，我们使用 require 函数从 http 模块获取所需的函数，以便在我们的应用程序中使用。
- 2. 在此代码行中，我们正在创建一个基于简单函数的服务器应用程序。每当向我们的服务器应用程序发出请求时，都会调用此函数。
- 3. 收到请求时，我们表示发送带有标头类型 '200' 的响应。当向客户端发送成功响应时，此数字是在 http 标头中发送的正常响应。
- 4. 在响应本身中，我们正在发送字符串 'Hello World'。
- 5. 我们随后使用 server.listen 函数使我们的服务器应用程序监听端口 7000 上的客户端请求。您可以在此处指定任何可用端口。

如果命令成功执行，在浏览器中运行代码时将显示以下输出。

#### 输出：

![](img/cbcb6538723209554d9dc578069d9e55_37_0.png)

从输出中，

- 您可以清楚地看到，如果我们浏览端口 7000 上的 localhost URL，将在页面上看到显示字符串 'Hello World'。
- 因为在我们的代码中特别指定了服务器监听端口 7000，所以我们可以在浏览此 URL 时查看输出。

以下是供您参考的代码

```
var http = require('http')
var server = http.createServer(function(request, response)
{
response.writeHead(200,
{"Content-Type" : "text/plain"});
response.end("Hello World\n");
});
server.listen(7000);
```

### 在 Node.js 中处理 GET 请求

在 Node.js 中，向另一个站点发出 GET 请求以获取数据相对非常简单。要在 Node.js 中发出 Get 请求，我们首先需要安装 request 模块。这可以通过在命令行中执行以下行来完成

```
npm install request
```

上述命令请求 Node 包管理器下载所需的 request 模块并相应地安装它们。

当您的 npm 模块成功安装后，命令行将显示已安装模块的名称和版本：<name>@<version>。

![](img/cbcb6538723209554d9dc578069d9e55_38_0.png)

> request 模块及其版本号

在上述快照中，您可以看到，'request' 模块连同版本号 2.67.0 一起被下载并安装。

现在让我们看看可以使用此 'request' 命令的代码。

```
var request = require("request");
request("http://www.google.com", function(error, response, body)
{
    console.log(body);
});
```

#### 代码说明：

- 1. 我们正在使用上一步中安装的 'require' 模块。该模块具有可用于向网站发出 GET 请求所需的功能。
- 2. 我们正在向 www.google.com 发出 GET 请求，并在收到响应后随后调用一个函数。收到响应时，参数(error、response 和 body) 将具有以下值
    - a. Error – 如果在使用 GET 请求时收到任何错误，将在此处记录。
    - b. Response- 响应将包含在响应中发送回的 http 标头。
    - c. Body- 正文将包含 Google 发送的响应的完整内容。
- 3. 在此，我们只是将 body 参数中接收到的内容写入控制台。因此基本上，无论我们通过访问 **www.google.com** 获得什么，都将写入控制台。

以下是供您参考的代码

```
var request = require("request");
request("http://www.google.com", function(error, response, body)
{
console.log(body);
});
```

### 摘要

- Node.js 框架可以使用 'http' 模块开发 Web 服务器。应用程序可以监听特定端口，并在向应用程序发出请求时向客户端发送响应。
- 'request' 模块可用于从网站获取信息。该信息将包含从相关网站请求的网页的完整内容。

## 第 5 章：Node.js 与 Express

在本教程中，我们还将了解 express 框架。该框架的构建方式使其充当最小且灵活的 Node.js Web 应用程序框架，为构建单页、多页和混合 Web 应用程序提供一组强大的功能。

### 什么是 Express.js

Express.js 是一个 Node.js Web 应用程序服务器框架，专门用于构建单页、多页和混合 Web 应用程序。

它已成为 Node.js 的标准服务器框架。Express 是被称为 MEAN 堆栈的后端部分。

MEAN 是一个免费且开源的 JavaScript 软件堆栈，用于构建动态网站和 Web 应用程序，包含以下组件；

- 1) MongoDB - 标准 NoSQL 数据库
- 2) Express.js - 默认 Web 应用程序框架
- 3) Angular.js - 用于 Web 应用程序的 JavaScript MVC 框架
- 4) Node.js - 用于可扩展服务器端和网络应用程序的框架。

Express.js 框架使开发可处理多种类型请求（如 GET、PUT、POST 和 DELETE 请求）的应用程序变得非常容易。

### 安装和使用 Express

Express 通过 Node 包管理器安装。这可以通过在命令行中执行以下行来完成

```
npm install express
```

上述命令请求 Node 包管理器下载所需的 express 模块并相应地安装它们。

让我们使用新安装的 Express 框架创建一个简单的 "Hello World" 应用程序。

我们的应用程序将创建一个简单的服务器模块，该模块将监听端口 3000。在我们的示例中，如果通过浏览器对此端口发出请求，则服务器应用程序将向客户端发送 'Hello World' 响应。

```
var express = require('express');
var app = express();
app.get('/', function(req, res)
{
    res.send('Hello World!');
});
var server = app.listen(3000, function() {});
```

#### 代码说明：

- 1. 在我们的第一行代码中，我们正在使用 require 函数来包含 "express 模块"。
- 2. 在开始使用 express 模块之前，我们需要创建 express 模块的一个对象。
- 3. 在这里，我们正在创建一个回调函数。每当有人浏览我们 Web 应用程序的根目录（即 http://localhost:3000）时，都会调用此函数。回调函数将用于将字符串 Hello World 发送到网页。
- 4. 在回调函数中，我们将字符串 "Hello World" 发送回客户端。'res' 参数用于将内容发送回网页。此 'res' 参数是由 'request' 模块提供的，用于使人能够将内容发送回网页。
- 5. 我们随后使用 listen 函数使我们的服务器应用程序监听端口 3000 上的客户端请求。您可以在此处指定任何可用端口。





如果命令执行成功，在浏览器中运行代码时将显示以下输出。

#### 输出：

![](img/cbcb6538723209554d9dc578069d9e55_43_0.png)

从输出中，

- 你可以清楚地看到，我们访问 localhost 端口 3000 的 URL 时，页面上将显示字符串 'Hello World'。
- 因为在我们的代码中专门指定了服务器监听端口 3000，因此在浏览此 URL 时可以查看输出。

### 什么是路由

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

#### 代码解释：

- 1. 这里我们定义了一个路由，如果在浏览器中选择 URL **http://localhost:3000/Node**。我们将一个回调函数附加到该路由，当我们浏览到 Node URL 时将调用该函数。

该函数有 2 个参数。

  - 我们将使用的主要参数是 'res' 参数，可用于将信息发送回客户端。
  - 'req' 参数包含有关正在发出的请求的信息。有时，作为请求的一部分可能会发送其他参数，因此可以使用 'req' 参数来查找正在发送的其他参数。

- 2. 如果选择 Node 路由，我们使用 send 函数将字符串 "Tutorial on Node" 发送回客户端。

- 3. 这里我们定义了一个路由，如果在浏览器中选择 URL **http://localhost:3000/Angular**。我们将一个回调函数附加到该路由，当我们浏览到 Angular URL 时将调用该函数。

- 4. 如果选择 Angular 路由，我们使用 send 函数将字符串 "Tutorial on Angular" 发送回客户端。

- 5. 这是默认路由，当有人浏览到应用程序的根路由 – http://localhost:3000 时会被选中。当选择默认路由时，消息 "Welcome to Guru99 Tutorials" 将发送到客户端。

如果命令执行成功，在浏览器中运行代码时将显示以下输出。

#### 输出：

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

### 使用 Express.js 的示例 Web 服务器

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

#### 代码解释：

- 1. 应用程序中首先要指定的是用于渲染模板的 "view engine"。由于我们将使用 Jade 来渲染模板，因此我们相应地指定此项。
- 2. render 函数用于渲染网页。在我们的示例中，我们正在渲染先前创建的模板 (index.jade)。
- 3. 我们将值 "Guru99" 和 "Welcome" 分别传递给参数 "title" 和 "message"。这些值将由 index.jade 模板中声明的 'title' 和 'message' 参数替换。

如果命令执行成功，在浏览器中运行代码时将显示以下输出。

#### 输出：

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





### Node.js 和 NoSQL 数据库

多年来，MongoDB 和 MySQL 等 NoSQL 数据库已成为存储数据的相当流行的数据库。这些数据库能够存储任何类型的内容，尤其是任何格式的内容，这正是这些数据库如此著名的原因。

Node.js 能够同时使用 MySQL 和 MongoDB 作为数据库。要使用其中任何一个数据库，您需要使用 Node 包管理器下载并使用所需的模块。

对于 MySQL，所需模块称为 "mysql"；对于使用 MongoDB，需要安装的模块是 "Mongoose"。

有了这些模块，您可以在 Node.js 中执行以下操作

- 1. 管理连接池 – 在这里，您可以指定 Node.js 应维护和保存的 MySQL 数据库连接数量。
- 2. 创建和关闭与数据库的连接。无论哪种情况，您都可以提供一个回调函数，在执行 "create" 和 "close" 连接方法时调用该函数。
- 3. 可以执行查询以从相应数据库获取数据。
- 4. 这些模块还可以实现数据操作，例如插入数据、删除和更新数据。

在其余主题中，我们将探讨如何在 Node.js 中使用 MongoDB 数据库。

### 使用 MongoDB 和 Node.js

如前所述，MongoDB 是与 Node.js 一起使用的最流行的数据库之一。

在本章中，我们将看到

- 如何与 MongoDB 数据库建立连接
- 如何执行从数据库读取数据以及在 mongoDB 数据库中插入、删除和更新记录的常规操作

为本章目的，假设我们已准备好以下 mongoDB 数据。

数据库名称：EmployeeDB

集合名称：Employee

```
Documents
{
  {Employeeid: 1, Employee Name: Guru99},
  {Employeeid: 2, Employee Name: Joe},
  {Employeeid: 3, Employee Name: Martin},
}
```

- 1. **安装 NPM 模块** 要在 Node 应用程序中访问 Mongo，需要一个驱动程序。有许多 Mongo 驱动程序可用，但 MongoDB 是最流行的之一。要安装 MongoDB 模块，请运行以下命令 `npm install mongodb`

- 2. **创建和关闭与 MongoDB 数据库的连接。** 以下代码片段展示了如何创建和关闭与 MongoDB 数据库的连接。

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url, function(err, db) {
	console.log("connected");
	db.close();
});
```

#### 代码说明：

- 1. 第一步是通过 require 函数包含 mongoose 模块。一旦该模块就位，我们就可以使用该模块中可用的必要函数来创建与数据库的连接。

- 2. 接下来，我们指定到数据库的连接字符串。在连接字符串中传递了 3 个关键值。

  - 第一个是 'mongodb'，指定我们正在连接到 mongoDB 数据库。
  - 接下来是 'localhost'，表示我们正在连接到本地计算机上的数据库。
  - 接下来是 'EmployeeDB'，即我们 MongoDB 数据库中定义的数据库名称。

- 3. 下一步是实际连接到我们的数据库。connect 函数接收我们的 URL，并可以指定回调函数。当连接到数据库打开时，将调用该函数。这让我们有机会知道数据库连接是否成功。

- 4. 在函数中，我们将字符串 "Connection established" 写入控制台，以指示已创建成功的连接。

- 5. 最后，我们使用 db.close 语句关闭连接。

如果上述代码执行正确，字符串 "Connected" 将写入控制台，如下所示。

![](img/cbcb6538723209554d9dc578069d9e55_55_0.png)

- 3. 查询 MongoDB 数据库中的数据 – 使用 MongoDB 驱动程序，我们也可以从 MongoDB 数据库获取数据。

以下部分将展示如何使用驱动程序从我们的 Employee 集合（这是我们 MongoDB 数据库中包含所有员工相关文档的集合。每个文档都有对象 ID、员工名称和员工 ID 来定义文档的值）获取 EmployeeDB 数据库中的所有文档。

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url, function(err, db) {
    var cursor = db.collection('Employee').find();
    cursor.each(function(err, doc) {
        console.log(doc);
    });
});
```

#### 代码说明：

- 1. 在第一步中，我们正在创建一个游标（游标是一个指针，用于指向从数据库获取的各种记录。然后使用游标遍历数据库中的不同记录。这里我们定义了一个名为 cursor 的变量，用于存储指向从数据库获取的记录的指针。）该游标指向从 MongoDB 集合获取的记录。我们还可以指定要从中获取记录的集合 'Employee'。find() 函数用于指定我们要从 MongoDB 集合中检索所有文档。

- 2. 我们现在正在遍历游标，并对游标中的每个文档执行一个函数。

- 3. 我们的函数将简单地将每个文档的内容打印到控制台。

注意：也可以从数据库中获取特定记录。可以通过在 find() 函数中指定搜索条件来实现。例如，假设您只想获取员工名称为 Guru99 的记录，则该语句可以写为 "var cursor=db.collection('Employee').find()."

如果上述代码执行成功，以下输出将显示在您的控制台中。

#### 输出：

![](img/cbcb6538723209554d9dc578069d9e55_56_0.png)

从输出中，

您将能够清楚地看到集合中的所有文档都已检索。这是通过使用 mongoDB 连接 (db) 的 find() 方法并使用游标遍历所有文档来实现的。

- 4. 在集合中插入文档 – 可以使用 MongoDB 库提供的 insertOne 方法将文档插入到集合中。以下代码片段展示了如何将文档插入到 mongoDB 集合中。

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url, function(err, db) {
  db.collection('Employee').insertOne({
    Employeeid: 4,
    EmployeeName: "NewEmployee"
  });
});
```

#### 代码说明：

- 1. 这里我们使用 MongoDB 库的 insertOne 方法将文档插入到 Employee 集合中。
- 2. 我们指定了需要插入到 Employee 集合中的文档详细信息。

如果您现在检查 MongoDB 数据库的内容，将发现 Employeeid 为 4 且 EmployeeName 为 "NewEmployee" 的记录已插入到 Employee 集合中。

注意：控制台不会显示任何输出，因为记录正在插入数据库，这里无法显示输出。

要检查数据是否已正确插入数据库，您需要在 MongoDB 中执行以下命令：

- 1. Use EmployeeDB
- 2. db.Employee.find({Employeeid :4 })

第一条语句确保您已连接到 EmployeeDb 数据库。第二条语句搜索员工 ID 为 4 的记录。

#### 5. 更新集合中的文档

可以使用 MongoDB 库提供的 updateOne 方法更新集合中的文档。以下代码片段展示了如何更新 mongoDB 集合中的文档。

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url, function(err, db) {
  db.collection('Employee').updateOne({
    "EmployeeName": "NewEmployee"
  }, {
    $set: {
      "EmployeeName": "Mohan"
    }
  });
});
```

#### 代码说明：

- 1. 这里我们使用 MongoDB 库的 "updateOne" 方法，用于更新 mongoDB 集合中的文档。
- 2. 我们指定了需要更新的文档的搜索条件。在我们的例子中，我们想要查找 EmployeeName 为 "NewEmployee" 的文档。
- 3. 然后我们想要将文档的 EmployeeName 值从 "NewEmployee" 设置为 "Mohan"。

如果您现在检查 MongoDB 数据库的内容，将发现 Employeeid 为 4 且 EmployeeName 为 "Mohan" 的记录已在 Employee 集合中更新。

要检查数据是否已正确更新到数据库，您需要在 MongoDB 中执行以下命令：

- 1. Use EmployeeDB
- 2. db.Employee.find({Employeeid :4 })

第一条语句确保您已连接到 EmployeeDb 数据库。第二条语句搜索员工 ID 为 4 的记录。

#### 6. 删除集合中的文档

可以使用 MongoDB 库提供的 "deleteOne" 方法删除集合中的文档。以下代码片段展示了如何删除 mongoDB 集合中的文档。

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
```





```
MongoClient.connect(url, function(err, db) {
  db.collection('Employee').deleteOne(
    {
      "EmployeeName": "Mohan"
    }
  );
});
```

### 代码解释：

- 1. 这里我们使用 MongoDB 库中的 "deleteOne" 方法，该方法用于删除 MongoDB 集合中的一个文档。
- 2. 我们指定需要删除的文档的搜索条件。在本例中，我们要查找 EmployeeName 为 "Mohan" 的文档并删除该文档。

如果您现在检查 MongoDB 数据库的内容，将发现 Employeeeid 为 4 且 EmployeeName 为 "Mohan" 的记录已从 Employee 集合中删除。

要检查数据库中的数据是否已正确更新，您需要在 MongoDB 中执行以下命令：

- 1. 使用 EmployeeDB
- 2. db.Employee.find()

第一条语句确保您已连接到 EmployeeDb 数据库。第二条语句搜索并显示 employee 集合中的所有记录。在这里，您可以查看记录是否已被删除。

### 如何使用 Node Express 和 MongoDB 构建应用程序来存储和提供内容

如今，结合使用 Express 和 MongoDB 构建应用程序非常常见。

在使用基于 JavaScript 的 Web 应用程序时，通常会听到 MEAN 堆栈这一术语。

- MEAN 堆栈一词是指用于开发 Web 应用程序的一组基于 JavaScript 的技术。
- MEAN 是 MongoDB、ExpressJS、AngularJS 和 Node.js 的缩写。

因此，了解 Node.js 和 MongoDB 如何协同工作以交付与后端数据库交互的应用程序总是有好处的。

让我们看一个简单的示例，了解如何一起使用 "express" 和 "MongoDB"。我们的示例将使用 MongoDB EmployeeDB 数据库中的同一 Employee 集合。

我们现在将引入 Express，以便在用户请求时在网页上显示数据。当我们的应用程序在 Node.js 上运行时，可能需要浏览到 URL http://localhost:3000/Employeeeid。

页面启动后，Employee 集合中的所有员工 ID 将显示出来。那么，让我们分部分查看可实现此目标的代码片段。

#### 步骤 1) 定义应用程序中需要使用的所有库，在本例中即 MongoDB 和 Express 库。

```
var express= require('express');
var app=express();
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
var str="";
```

#### 代码解释：

- 1. 我们正在定义 'express' 库，它将在我们的应用程序中使用。
- 2. 我们正在定义 'express' 库，它将用于在我们的应用程序中连接到 MongoDB 数据库。
- 3. 这里我们定义要连接的数据库 URL。
- 4. 最后，我们定义一个字符串，用于存储稍后需要在浏览器中显示的员工 ID 集合。

#### 步骤 2) 在此步骤中，我们将获取 'Employee' 集合中的所有记录并相应地处理它们。

```
app.route('/Employeeid').get(function(req,res)
{
    MongoClient.connect(url, function(err, db) {
    var cursor =db.collection('Employee').find();
    cursor.each(function(err, item) {
    if(item != null) {
    str = str + "&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Employee id&nbsp;&nbsp;"
    + item.Employeeid + "</br>";
    }
    });
```

#### 代码解释：

- 1. 我们正在为应用程序创建一个名为 'Employeeeid' 的路由。因此，每当有人浏览到我们应用程序的 http://localhost:3000/Employeeeid 时，为此路由定义的代码片段将被执行。
- 2. 这里我们通过 db.collection('Employee').find() 命令获取 'Employee' 集合中的所有记录。然后我们将此集合分配给一个名为 cursor 的变量。使用此 cursor 变量，我们将能够浏览集合中的所有记录。
- 3. 我们现在使用 cursor.each() 函数来遍历集合中的所有记录。对于每条记录，我们将定义一个代码片段，说明访问每条记录时要执行的操作。
- 4. 最后，我们看到如果返回的记录不为 null，则我们通过命令 "item.Employeeeid" 获取员工。其余代码只是为了构建适当的 HTML 代码，以便我们的结果能在浏览器中正确显示。

#### 步骤 3) 在此步骤中，我们将输出发送到网页，并使我们的应用程序监听特定端口。

![](img/cbcb6538723209554d9dc578069d9e55_62_0.png)

#### 代码解释：

- 1. 这里我们将先前步骤中构建的全部内容发送到我们的网页。'res' 参数允许我们将内容作为响应发送到网页。
- 2. 我们使整个 Node.js 应用程序监听端口 3000。

#### 输出：

![](img/cbcb6538723209554d9dc578069d9e55_63_0.png)

从输出中，

它清楚地显示，Employee 集合中的所有 employeeid 均已检索。这是因为我们使用 MongoDB 驱动程序连接到数据库并检索所有 Employee 记录，随后使用 "express" 显示这些记录。

#### 以下是供您参考的代码

```javascript
var express = require('express');
var app = express();
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
var str = "";
app.route('/Employeeeid').get(function(req, res)
{
    MongoClient.connect(url, function(err, db) {
    var cursor = db.collection('Employee').find();
    //noinspection JSDeprecatedSymbols
    cursor.each(function(err, item) {
        if (item != null) {
        str = str + " Employee id " + item.Employeeid + "";
        }
    });
    res.send(str);
    db.close();
    });
});
var server = app.listen(3000, function() {});
```

注意：cursor.each 可能会根据您的 MongoDB 驱动程序版本而弃用。您可以在 cursor.each 之前追加 //noinspection JSDeprecatedSymbols 来绕过此问题。或者，您可以使用 forEach。以下是使用 forEach 的示例代码

```
var express = require('express');
var app = express();
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
var str = "";
app.route('/Employeeid').get(function(req, res) {
	MongoClient.connect(url, function(err, db) {
		var collection = db.collection('Employee');
		var cursor = collection.find({});
		str = "";
		cursor.forEach(function(item) {
			if (item != null) {
				str = str + "  Employee id " + item.Employeeid + "";
			}
		}, function(err) {
			res.send(str);
			db.close();
		});
	});
});
var server = app.listen(8080, function() {});
```

### 总结

Node.js 常与 NoSQL 数据库配合使用，构建许多现代 Web 应用程序。一些常用的数据库是 MySQL 和 MongoDB。

- 用于操作 MongoDB 数据库的常用模块之一是名为 'MongoDB' 的模块。该模块通过 Node 包管理器安装。
- 使用 MongoDB 模块，可以查询集合中的记录并执行常规的更新、删除和插入操作。
- 最后，现代做法之一是将 Express 框架与 MongoDB 一起使用来交付现代应用程序。Express 框架可以利用 MongoDB 驱动程序返回的数据，并相应地在网页上向用户显示数据。

## 第 7 章：Promise、Generator、Event 和 FileStream

在之前的教程中，您会看到用于异步事件的回调函数。但有时，当回调函数开始嵌套且程序变得长而复杂时，回调函数可能会成为噩梦。

在这种情况下，Node.js 提供了额外功能来纠正使用回调时遇到的问题。这些分为 Promises、generates 和 events。在本教程过程中，我们将更详细地学习和了解这些概念。





### 什么是 Promise

在开始学习 Promise 之前，我们先回顾一下 Node.js 中什么是“回调”函数。在前面的章节中我们已经多次见到这些回调函数，所以让我们快速浏览其中一个示例。

下面的示例展示了一段代码片段，用于连接到 MongoDB 数据库，并对数据库中的一条记录执行更新操作。

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';

MongoClient.connect(url, function(err, db) {
  db.collection('Employee').updateOne(
    { "EmployeeName" : "NewEmployee" },
    {
      $set: { "EmployeeName": "Mohan" }
    } ); );
});
```

- 1. 在上述代码中，function(err,db) 部分被称为匿名函数或回调函数的声明。当 MongoClient 与 MongoDB 数据库建立连接时，连接操作完成后会返回到回调函数。从某种意义上说，连接操作在后台进行，完成后会调用我们的回调函数。请记住，这是 Node.js 允许多个操作并发发生、从而不阻止用户执行操作的关键点之一。

- 2. 第二个代码块是在实际调用回调函数时执行的部分。回调函数只是更新我们 MongoDB 数据库中的一条记录。

那么什么是 Promise 呢？其实，Promise 只是对 Node.js 中回调函数的一种增强。在开发生命周期中，可能会出现需要将多个回调函数嵌套在一起的情况。在某个时刻，这会变得相当混乱且难以维护。简而言之，Promise 是对回调的一种增强，旨在缓解这些问题。

Promise 的基本语法如下所示；

```
var promise = doSomethingAsync()
promise.then(onFulfilled, onRejected)
```

- "doSomethingAsync" 是执行某种处理的任何回调或异步函数。
- 这次，在定义回调时，会返回一个名为“promise”的值。
- 当返回 Promise 时，它可能有 2 种输出。这是由 'then 子句' 定义的。要么操作成功，由 'onFulfilled' 参数表示；要么出现错误，由 'onRejected' 参数表示。

注意：Promise 的关键方面在于返回值。在使用 Node.js 中的普通回调时，没有返回值的概念。正因为有了返回值，我们才能更好地控制回调函数的定义方式。

在下一个主题中，我们将看到 Promise 的示例，以及它们如何优于回调。

### 从回调到 Promise

现在让我们看一个如何在 Node.js 应用程序中使用“Promise”的示例。要在 Node.js 应用程序中使用 Promise，必须先下载并安装 'promise' 模块。

然后我们将按如下所示修改代码，该代码使用 Promise 更新 'Employee' 集合中的 EmployeeName。

#### 步骤 1) 安装 NPM 模块

要在 Node JS 应用程序中使用 Promise，需要安装 promise 模块。要安装 promise 模块，请运行以下命令

```
npm install promise
```

#### 步骤 2) 修改代码以包含 Promise

```
var Promise = require('promise');
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url)
.then(function(err, db) {
db.collection('Employee').updateOne({
"EmployeeName": "Martin"
}, {
$set: {
"EmployeeName": "Mohan"
}
});
});
});
```

#### 代码说明:-

- 1. 第一部分是引入 'promise' 模块，这将允许我们在代码中使用 Promise 功能。
- 2. 我们现在可以将 'then' 函数附加到 MongoClient.connect 函数上。也就是说，当与数据库建立连接时，需要执行此后定义的代码片段。
- 3. 最后，我们定义代码片段，用于将名为 "Martin" 的员工的 EmployeeName 更新为 "Mohan"。

#### 注意:-

如果您现在检查 MongoDB 数据库的内容，会发现如果存在 EmployeeName 为 "Martin" 的记录，它将被更新为 "Mohan"。

要检查数据是否已正确插入数据库，需要在 MongoDB 中执行以下命令

- 1. Use EmployeeDB
- 2. db.Employee.find({EmployeeName :Mohan })

第一条语句确保您已连接到 EmployeeDb 数据库。第二条语句查找员工名为 "Mohan" 的记录。

### 处理嵌套 Promise

在定义 Promise 时，需要注意的是 "then" 方法本身也会返回一个 Promise。从某种意义上说，Promise 可以相互嵌套或链式调用。

在下面的示例中，我们使用链式调用来定义 2 个回调函数，这两个函数都会向 MongoDB 数据库插入一条记录。

(注意：链式调用是一种将方法执行相互链接的概念。假设您的应用程序中有名为 'methodA' 和 'methodB' 的 2 个方法。如果逻辑是 'methodB' 应该在 'methodA' 之后调用，那么您会以这种方式链式调用执行，即 'methodB' 紧跟在 'methodA' 之后被调用。)

本示例中需要注意的关键点是，使用嵌套 Promise 后，代码变得更加简洁、易读且易于维护。

```
var Promise = require('promise');
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url)
.then(function(db) {
    db.collection('Employee').insertOne({
    Employeeid: 4,
    EmployeeName: "NewEmployee"
    })
    .then(function(db1) {
    db1.collection('Employee').insertOne({
    Employeeid: 5,
    EmployeeName: "NewEmployee1"
    })
    })
});
```

#### 代码说明:-

- 1. 我们现在定义了 2 个 'then' 子句，它们会依次执行。在第一个 then 子句中，我们传递包含数据库连接的 'db' 参数。然后我们使用 'db' 连接的 collection 属性向 'Employee' 集合插入记录。'insertOne' 方法用于将实际文档插入到 Employee 集合中。

- 2. 然后我们使用第 2 个 then 子句也向数据库插入另一条记录。

如果您现在检查 MongoDB 数据库的内容，会发现已向 MongoDB 数据库插入了 2 条记录。

### 使用 Bluebird 库生成 Promise

Bluebird 是一个功能齐全的 JavaScript Promise 库。BlueBird 最强大的功能是允许您将其他 Node 模块“promisify”，以便异步使用它们。Promisify 是应用于回调函数的一个概念。这个概念用于确保每个被调用的回调函数都返回某种值。

所以，如果 Node JS 模块包含一个不返回值的回调函数，如果我们对该 Node 模块进行 Promisify，该特定 Node 模块中的所有函数都会自动修改，以确保其返回一个值。

因此，您可以使用 BlueBird 使 MongoDB 模块异步运行。这在编写 Node.js 应用程序时又增加了一层便利性。

我们将看一个如何使用 bluebird 模块的示例。

我们的示例将首先建立与 "EmployeeDB" 数据库中 "Employee 集合" 的连接。如果连接建立成功，它将获取集合中的所有记录，并相应地在控制台中显示它们。

#### 步骤 1) 安装 NPM 模块

要在 Node 应用程序中使用 Bluebird，需要安装 Bluebird 模块。要安装 Bluebird 模块，请运行以下命令

```
npm install bluebird
```

#### 步骤 2) 下一步是在代码中包含 bluebird 模块，并对整个 MongoDB 模块进行 promisify。通过 promisify，我们的意思是 bluebird 将确保 MongoDB 库中定义的每个方法都返回一个 Promise。

![](img/cbcb6538723209554d9dc578069d9e55_72_0.png)





#### 代码解释:-

- 1. require 命令用于引入 Bluebird 库。
- 2. 使用 Bluebird 的 .promisifyAll() 方法为 MongoDB 模块提供的每个方法创建异步版本。这确保 MongoDB 模块的每个方法将在后台运行，并为 MongoDB 库中的每个方法调用返回一个 promise。

步骤 3) 最后一步是连接到我们的数据库，检索集合中的所有记录，并在控制台日志中显示它们。

![](img/cbcb6538723209554d9dc578069d9e55_73_0.png)

#### 代码解释:-

- 1. 您会注意到，我们使用 "connectAsync" 方法而不是常规连接方法来连接数据库。Bluebird 实际上在 MongoDB 库的每个方法中添加了 Async 关键字，以区分返回 promise 和不返回 promise 的调用。因此，没有 Async 关键字的方法无法保证会返回值。
- 2. 与 connectAsync 方法类似，我们现在使用 findAsync 方法来返回 MongoDB 'Employee' 集合中的所有记录。
- 3. 最后，如果 findAsync 返回成功的 promise，我们将定义一段代码来遍历集合中的每条记录，并在控制台日志中显示它们。

如果上述步骤执行正确，Employee 集合中的所有文档都将如下方输出所示在控制台中显示。

```
{ _id: 567adf6b34178500288e69ca,
Employeeid: 1,
EmployeeName: 'Guru99' }
{ _id: 567adf7934178500288e69cb,
Employeeid: 2,
EmployeeName: 'Joe' }
{ _id: 567adf8234178500288e69cc,
Employeeid: 3,
EmployeeName: 'Martin' }
```

已从集合中检索所有文档

以下是供您参考的代码

```
var Promise = require('bluebird');

var mongoClient = Promise.promisifyAll(require('mongodb')).MongoClient;

var url = 'mongodb://localhost/EmployeeDB';
mongoClient.connectAsync('mongodb://localhost/EmployeeDB')
.then(function(db) {
return db.collection('Employee').findAsync({})
})
.then(function(cursor) {
cursor.each(function(err, doc) {
console.log(doc);
})
});
```

### 创建自定义 promise

可以使用名为 'q' 的 node 模块创建自定义 promise。需要使用 node 包管理器下载和安装 'q' 库。使用 'q' 库后，可以调用 "denodeify" 方法，这会使任何函数变成返回 promise 的函数。

在下面的示例中，我们将创建一个名为 "Add" 的简单函数，用于将 2 个数字相加。我们将把这个函数转换为返回 promise 的函数。

完成后，我们将使用 Add 函数返回的 promise 在 console.log 中显示一条消息。

让我们按照以下步骤创建返回 promise 的自定义函数。

#### 步骤 1) 安装 NPM 模块

要在 Node JS 应用程序中使用 'q'，需要 'q' 模块。要安装 'q' 模块，请运行以下命令

```
npm install q
```

#### 步骤 2) 定义以下代码，该代码将用于创建自定义 promise。

```
var Q = require('q');
function Add() {
   var a, b, c;
   a = 5; b = 6;
   c = a + b;
}
var Display_promise = Q.denodeify(Add);
var promise = Add;
promise.then
{console.log("Addition function complete");}
```

#### 代码解释:-

- 1. 第一部分是使用 require 关键字引入 'q' 库。使用此库，我们将能够定义任何返回回调的函数。
- 2. 我们正在创建一个名为 Add 的函数，用于将变量 a 和 b 中定义的 2 个数字相加。这些值的和将存储在变量 c 中。
- 3. 然后我们使用 q 库对 Add 函数进行 denodeify（将任何函数转换为返回 promise 的函数的方法），或者换句话说，将我们的 Add 函数转换为返回 promise 的函数。
- 4. 现在我们调用 "Add" 函数，并能够获得返回的 promise 值，因为我们之前执行了对 Add 函数进行 denodeify 的步骤。
- 5. 'then' 关键字用于指定，如果函数执行成功，则在 console.log 中显示字符串 "Addition function completed"。

运行上述代码时，输出 "Addition function completed" 将如下所示在 console.log 中显示。

![](img/cbcb6538723209554d9dc578069d9e55_76_0.png)

### 什么是生成器

生成器在 Node.js 中近年来变得非常流行，这很可能是因为它们能够做什么。

- 生成器是可以暂停并在稍后恢复的函数执行。
- 在执行诸如 '惰性执行' 等概念时，生成器非常有用。这基本上意味着，通过暂停执行并随意恢复，我们只在需要时才提取值。

生成器有以下 2 个关键方法

- 1. Yield 方法 – yield 方法在函数中调用，以停止函数在调用 yield 方法的特定行处的执行。
- 2. Next 方法 – 此方法从主应用程序调用，以恢复带有 yield 方法的函数的执行。函数的执行将继续，直到下一个 yield 方法或方法结束。

让我们看一个生成器如何使用的示例。

在我们的示例中，我们将有一个简单的 Add 函数来将 2 个数字相加，但我们将在不同点不断暂停方法执行，以展示生成器如何使用。

```
function* Add(x) {
    yield x + 1;
    var y = yield(null);
    y = 6
    return x + y;
}
var gen = Add(5);
gen.next();
gen.next();
```

#### 代码解释:-

- 1. 第一步是定义我们的生成器 "function"。请注意，这是通过在 function 关键字中添加 "*" 来完成的。我们然后定义一个名为 Add 的函数，该函数接受参数 x。
- 2. yield 关键字是生成器特有的。这使其成为在任何地方暂停函数的强大结构。因此，在此处，函数执行将暂停，直到我们调用 next() 函数，这将在第 4 步中完成。此时，x 的值将变为 6，函数执行将停止。
- 3. 这是我们第一次调用生成器函数并将值 5 发送到我们的 Add 函数的地方。此值将替换为我们 Add 函数中的 x 参数。
- 4. 一旦我们调用 next() 函数，Add() 函数将恢复执行。当下一条语句 var y = yield(null) 执行时，Add() 函数将再次停止执行。
- 5. 现在，在再次调用 next() 函数后，下一条语句将运行，x=6 和 y=6 的组合值将相加并返回。

### 回调与生成器

生成器用于解决所谓的回调地狱问题。在开发 Node.js 应用程序时，有时回调函数会嵌套得太深，以至于使用回调函数变得过于复杂。

这就是生成器有用的地方。最常见的示例之一是在创建定时器函数时。

让我们看下面的示例，了解生成器相对于回调如何证明有用。

我们的示例将仅创建一个简单的时间延迟函数。然后我们希望调用此函数，并加入 1000、2000 和 3000 ms 的延迟。

#### 步骤 1) 定义带有必要时间延迟代码的回调函数。

```javascript
function Timedelay(ptime, callback) {
  setTimeout(function () {
    callback("Pausing for " + ptime);
  }, time);
}
```

#### 代码解释:-

- 1. 这里我们正在创建一个名为 Timedelay 的函数，带有一个名为 ptime 的参数。这将接受我们希望在应用程序中引入的必要时间延迟。
- 2. 下一步是仅创建一条消息，该消息将显示给用户，说明应用程序将暂停这么多毫秒。

步骤 2) 现在让我们看看如果我们要使用回调，代码会是什么样子。假设我们希望基于 1000、2000 和 3000 毫秒的值来使用回调，下面的代码展示了我们需要如何使用回调来实现这些。

![](img/cbcb6538723209554d9dc578069d9e55_80_0.png)

#### 代码解释:-

- 1. 我们正在以 1000 作为值调用 Timedelay 作为回调。
- 2. 接下来，我们希望再次调用 Timedelay 函数，以 2000 作为值。
- 3. 最后，我们希望再次调用 Timedelay 函数，以 3000 作为值。

从上面的代码中，您可以看到，当我们想要多次调用函数时，代码会变得越来越混乱。

步骤 3) 现在让我们看看如何使用生成器实现相同的代码。从下面的代码中，您现在可以看到使用生成器实现 Timedelay 函数变得多么简单。





function* Messages() {
    console.log(yield(Timedelay(1000, function(){})));
    console.log(yield(Timedelay(2000, function(){})));
    console.log(yield(Timedelay(2000, function(){})));
}

创建生成器函数

- 调用 Yield 一次，延迟为 1000
- 调用 Yield 两次，延迟为 2000
- 第三次调用 Yield，延迟为

#### 代码说明：-

- 1. 首先定义一个生成器函数，该函数将用于调用我们的 Timedelay 函数。
- 2. 我们调用 Yield 函数，并将 Timedelay 函数与参数值 1000 一起传递。
- 3. 然后，我们调用 Yield 函数，并将 Timedelay 函数与参数值 2000 一起传递。
- 4. 最后，我们调用 Yield 函数，并将 Timedelay 函数与参数值 3000 一起传递。

### Node.js 中的文件流

Node 大量使用流作为数据传输机制。

例如，当您使用 console.log 函数向控制台输出任何内容时，您实际上正在使用流将数据发送到控制台。

Node.js 还具有从文件流式传输数据的能力，以便可以适当地读取和写入数据。我们现在将看一个如何使用流从文件读取和写入数据的示例。对于此示例，我们需要遵循以下步骤。

#### 步骤 1) 创建一个名为 data.txt 的文件，其中包含以下数据。假设此文件存储在本地计算机的 D 盘上。

- Node.js 教程
- 简介
- 事件
- 生成器
- 数据连接
- 使用 Jasmine

#### 步骤 2) 编写相关代码，使用流从文件读取数据。

```javascript
var fs = require("fs");
var stream;
stream = fs.createReadStream("D://data.txt");
stream.on("data", function(data) {
var chunk = data.toString();
console.log(chunk);
});
```

#### 代码说明：-

- 1. 首先需要包含 'fs' 模块，该模块包含创建流所需的所有功能。
- 2. 接下来，我们使用 createReadStream 方法创建一个可读流。作为输入，我们提供 data.txt 文件的位置。
- 3. stream.on 函数是一个事件处理程序，在其中，我们将第一个参数指定为 'data'。这意味着每当数据从文件进入流时，就会执行一个回调函数。在我们的例子中，我们定义了一个回调函数，它将执行 2 个基本步骤。第一步是将从文件读取的数据转换为字符串。第二步是将转换后的字符串作为输出发送到控制台。
- 4. 我们正在获取从数据流读取的每个数据块，并将其转换为字符串。
- 5. 最后，我们将每个转换为字符串的数据块的输出发送到控制台。

#### 输出：

![](img/cbcb6538723209554d9dc578069d9e55_83_0.png)

- 如果代码执行正确，您将在控制台中看到上述输出。此输出将与 data.txt 文件中的内容相同。

#### 向文件写入

与创建读取流的方式相同，我们也可以创建写入流以将数据写入文件。让我们先创建一个名为 data.txt 的空文件，没有任何内容。假设此文件放在我们计算机的 D 盘上。

以下代码展示了如何将数据写入文件。

```javascript
var fs = require("fs");
var stream;
stream = fs.createWriteStream("D://data.txt");
stream.write("Tutorial on Node.js")
stream.write("Introduction")
stream.write("Events")
stream.write("Generators")
stream.write("Data Connectivity")
stream.write("Using Jasmine")
```

#### 代码说明：-

- 1. 我们正在使用 createWriteStream 方法创建一个可写流。作为输入，我们提供 data.txt 文件的位置。
- 2. 接下来，我们使用 stream.write 方法将不同的文本行写入我们的文本文件。流将负责将这些数据写入 data.txt 文件。

如果您打开 data.txt 文件，现在将在文件中看到以下数据

- Node.js 教程
- 简介
- 事件
- 生成器
- 数据连接
- 使用 Jasmine

### Node.js 中的管道

在 Node 应用程序中，可以使用 pipe() 方法将流连接在一起，该方法接受两个参数：

- 一个必需的可写流，作为数据的目标，以及
- 一个可选对象，用于传递选项。

使用管道的典型示例是，如果您想将数据从一个文件传输到另一个文件。

那么，让我们看一个如何使用管道将数据从一个文件传输到另一个文件的示例。

#### 步骤 1) 创建一个名为 datainput.txt 的文件，其中包含以下数据。假设此文件存储在本地计算机的 D 盘上。

Node.js 教程

简介

事件

生成器

数据连接

使用 Jasmine

#### 步骤 2) 创建一个名为 dataOutput.txt 的空白文件，并将其放在本地计算机的 D 盘上。

#### 步骤 3) 编写以下代码，以将数据从 datainput.txt 文件传输到 dataOutput.txt 文件。

创建读取流。

创建写入流。

```javascript
var fs = require("fs");
var readStream = fs.createReadStream("D://datainput.txt");
var writeStream = fs.createWriteStream("D://dataOutput.txt");
readStream.pipe(writeStream);
```

将写入流连接到读取流

#### 代码说明：-

- 1. 首先，我们正在为 datainput.txt 文件创建一个 "readstream"，该文件包含所有需要传输到新文件的数据。
- 2. 然后，我们需要为 dataOutput.txt 文件创建一个 "writestream"，它是我们的空文件，也是从 datainput.txt 文件传输数据的目标。
- 3. 然后，我们使用 pipe 命令将数据从 readstream 传输到 write stream。pipe 命令将获取进入 readstream 的所有数据，并将其推送到 writestream。

如果您现在打开 dataOutput.txt 文件，您将看到 datainput.txt 文件中存在的所有数据。

### Node.js 中的事件

事件是 Node.js 中的关键概念之一，有时 Node.js 被称为事件驱动框架。

基本上，事件是发生的事情。例如，如果建立到数据库的连接，则会触发数据库连接事件。事件驱动编程是创建在特定事件触发时会被触发的函数。

让我们看看在 Node.js 中定义事件的基本示例。

我们将创建一个名为 'data_received' 的事件。当此事件触发时，文本 "data received" 将发送到控制台。

```javascript
var events = require('events');
var eventEmitter = new events.EventEmitter();
eventEmitter.on('data_received', function() {
console.log('data received successfully.');
});
eventEmitter.emit('data_received');
```

#### 代码说明：-

- 1. 使用 require 函数包含 'events' 模块。使用此模块，您将能够在 Node.js 中创建事件。
- 2. 创建一个新的事件发射器。这用于将事件（在我们的例子中是 "data_received"）绑定到在步骤 3 中定义的回调函数。
- 3. 我们定义一个事件驱动函数，它表示如果 "data_received" 事件被触发，则应将文本 "data_received" 输出到控制台。
- 4. 最后，我们使用 eventEmitter.emit 函数手动触发我们的事件。这将触发 data_received 事件。

当程序运行时，文本 "data received" 将发送到控制台，如下所示。

```
"C:\Program Files (x86)\JetBrains\WebStorm 11.0.1\bin\runnerw.exe" ""
data received successfully
Process finished with exit code 0
```

控制台显示消息 'data received successfully'

### 触发事件

在定义事件时，有不同的方法可用于事件调用。本主题重点详细介绍每一种方法。

#### 1. 一次性事件处理程序

有时，您可能只对事件首次发生时做出反应感兴趣。在这些情况下，您可以使用 once() 方法。

让我们看看如何为事件处理程序使用 once 方法。

![](img/cbcb6538723209554d9dc578069d9e55_89_0.png)

#### 代码说明：-

- 1. 在这里，我们使用 'once' 方法来表示对于 'data_received' 事件，回调函数只应执行一次。
- 2. 在这里，我们手动触发 'data_received' 事件。
- 3. 当 'data_received' 事件再次触发时，这次将不会发生任何事情。这是因为第一步中我们说过该事件只能触发一次。

如果代码执行正确，日志中的输出将是 'data_received successfully'。此消息将仅在控制台中出现一次。

#### 2. 检查事件监听器





在其生命周期的任何时间点，事件发射器可以附加零个或多个监听器。每种事件类型的监听器可以通过多种方式进行检查。

如果您只关心确定附加监听器的数量，那么无需再寻找，直接使用 EventEmitter.listenerCount() 方法即可。

（注意：监听器很重要，因为主程序需要知道是否有监听器正在动态添加到事件上，否则程序会出现故障，因为额外的监听器会被调用。）

![](img/cbcb6538723209554d9dc578069d9e55_90_0.png)

#### 代码说明

- 1. 我们正在定义一个 eventEmitter 类型，这是使用事件相关方法所必需的。
- 2. 然后我们定义一个名为 emitter 的对象，用于定义我们的事件处理程序。
- 3. 我们正在创建 2 个基本不执行任何操作的事件处理程序。为了示例简单起见，这样做只是为了展示 listenerCount 方法的工作原理。
- 4. 现在当你在 data_received 事件上调用 listenerCount 方法时，它会将附加到此事件的事件监听器数量发送到控制台日志中。

如果代码执行正确，控制台日志中将显示值 2。

#### 3. newListener 事件

每次注册新的事件处理程序时，事件发射器都会触发 newListener 事件。此事件用于检测新的事件处理程序。当您需要为每个新的事件处理程序分配资源或执行某些操作时，通常会使用 newListener 事件。

```
var events = require('events');
var eventEmitter = events.EventEmitter;
var emitter = new eventEmitter();
emitter.on("newListener", function(eventName, listener) {
    console.log("Added listener for " + eventName + " events");
});
emitter.on('data_received', function() {});
emitter.on('data_received', function() {});
```

#### 代码说明

- 1. 我们正在为 'newListener' 事件创建一个新的事件处理程序。因此，每当注册新的事件处理程序时，控制台将显示文本 "Added listener for" + 事件名称。
- 2. 这里我们为每个注册的事件在控制台中写入文本 "Added listener for" + 事件名称。
- 3. 我们正在为我们的事件 'data_received' 定义 2 个事件处理程序。

如果上述代码执行正确，控制台将显示以下文本。这只是表明 'newListener' 事件处理程序被触发了两次。

Added listener for data_received events

Added listener for data_received events

### 摘要

在 Node.js 中使用回调函数确实有其缺点。在开发过程中，有时回调函数的嵌套使用会使代码变得混乱且难以维护。

- 使用 Node.js 中的 Promise 和生成器可以缓解大多数嵌套回调函数的问题。
- Promise 是异步函数返回的一个值，用于指示异步函数执行的处理已完成。
- 当需要同时调用许多异步函数时，Promise 可以相互嵌套，使代码看起来更好且更易于维护。
- 生成器也可以用于缓解嵌套回调的问题，并帮助消除所谓的回调地狱。生成器用于暂停函数的处理。这是通过在异步函数中使用 'yield' 方法来实现的。
- 流在 Node.js 中用于从输入输出设备读取和写入数据。Node.js 使用 'fs' 库创建可读和可写的文件流。这些流可用于从文件读取和写入数据。

管道可用于将多个流连接在一起。最常见的示例之一是将读取流和写入流连接在一起，以便将数据从一个文件传输到另一个文件。

- Node.js 通常也被标记为事件驱动框架，在 Node.js 中定义事件非常简单。可以定义响应这些事件的函数。
- 事件还公开了用于响应关键事件的方法。例如，我们已经看到 once() 事件处理程序，可用于确保在触发事件时回调函数只执行一次。

## 第 8 章：使用 Jasmine 进行测试

测试是任何应用程序的关键要素。对于 Node.js，可用于测试的框架称为 Jasmine。在 2000 年代初，有一个用于测试 JavaScript 应用程序的框架称为 JsUnit。后来该框架得到了升级，现在称为 Jasmine。

Jasmine 有助于自动化单元测试，这是开发和部署现代 Web 应用程序时相当关键的实践。

在本教程中，您将学习如何设置 Jasmine 环境以及如何开始使用 Jasmine 测试您的第一个 Node.js 应用程序。

### 用于测试 Node.js 应用程序的 Jasmine 概述

Jasmine 是一个面向 JavaScript 的行为驱动开发（BDD）测试框架。它**不**依赖于浏览器、DOM 或任何 JavaScript 框架。因此，它适用于网站、Node.js 项目或任何可以运行 JavaScript 的地方。要开始使用 Jasmine，您需要先下载并安装必要的 Jasmine 模块。

接下来，您需要初始化环境并检查 Jasmine 配置文件。以下步骤展示了如何在您的环境中设置 Jasmine。

#### 步骤 1）安装 NPM 模块

要在 Node 应用程序中使用 Jasmine 框架，需要先安装 Jasmine 模块。要安装 jasmine-node 模块，请运行以下命令。

```
npm install jasmine-node
```

#### 步骤 2）初始化项目

这样做，Jasmine 会为您创建一个 spec 目录和配置 JSON。spec 目录用于存储所有测试文件。这样做，Jasmine 将知道所有测试的位置，并相应地执行它们。JSON 文件用于存储关于 Jasmine 的特定配置信息。

要初始化 Jasmine 环境，请运行以下命令

```
jasmine init
```

#### 步骤 3）检查您的配置文件

配置文件将作为 jasmine.json 存储在 spec/support 文件夹中。此文件列出了您希望 Jasmine 运行器包含的源文件和 spec 文件。

以下屏幕截图显示了 Jasmine 的 package.json 文件的典型示例。

```
{
  "spec_dir": "spec",
  "spec_files": [
    "**/*[sS]pec.js"
  ],
  "helpers": [
    "helpers/**/*.js"
  ],
  "stopSpecOnExpectationFailure": false,
  "random": false
}
```

- 1. 请注意，这里指定了 spec 目录。如前所述，当 Jasmine 运行时，它会在此目录中搜索所有测试。
- 2. 接下来需要注意的是 spec_files 参数——这表示无论创建什么测试文件，都应附加 'spec' 关键字。

### 如何使用 Jasmine 测试 Node.js 应用程序

要使用 Jasmine 测试 Node.js 应用程序，需要遵循一系列步骤。

在下面的示例中，我们将定义一个需要测试的添加两个数字的模块。然后我们将定义一个包含测试代码的单独代码文件，并使用 Jasmine 相应地测试 Add 函数。

#### 步骤 1）定义需要测试的代码

我们将定义一个函数，用于添加两个数字并返回结果。此代码将写入名为 "Add.js" 的文件中。

```
var exports=module.exports={};
exports.AddNumber=function(a,b)
{
return a+b;
};
```

#### 代码说明

- 1. 使用 "exports" 关键字是为了确保在此文件中定义的功能可以被其他文件访问。
- 2. 然后我们定义一个名为 'AddNumber' 的函数。该函数定义为接受 2 个参数 a 和 b。该函数被添加到模块 "exports" 中，以使其成为一个公共函数，可被其他应用程序模块访问。
- 3. 最后，我们使函数返回参数的相加值。

#### 步骤 2）接下来我们需要定义 Jasmine 测试代码

我们需要定义 Jasmine 测试代码，用于测试 Add.js 文件中的 "Add" 函数。以下代码需要放入名为 add-spec.js 的文件中。

注意：测试文件中需要添加单词 'spec'，以便 Jasmine 可以检测到它。

```
var app=require("../Add.js");
describe("Addition",function(){
it("The function should add 2 numbers",function(){
var value=app.AddNumber(5,6);
expect(value).toBe(11);
});
});
```

#### 代码说明




- 我们需要先包含 Add.js 文件，以便可以测试此文件中的 'AddNumber' 函数。
- 我们现在正在创建测试模块。测试模块的第一部分是描述一个方法，该方法基本上为我们的测试命名。在此示例中，我们的测试名称是 "Addition"。
- 接下来是使用 'it' 方法为我们的测试提供描述。
- 我们现在调用 AddNumber 方法并传入 2 个参数 5 和 6。这将传递到 App.js 文件中的 AddNumber 方法。返回值随后存储在名为 value 的变量中。
- 最后一步是对我们的实际测试进行比较。由于我们期望 AddNumber 函数返回的值为 11，我们使用 expect(value).toBe(the expected value) 方法来定义此操作。

#### 输出

- 为了运行测试，需要运行 jasmine 命令。
- 下面的截图显示，运行 jasmine 命令后，它将检测到有一个名为 add-spec.js 的测试并相应地执行该测试。如果测试中有任何错误，将相应地显示出来。

![](img/cbcb6538723209554d9dc578069d9e55_97_0.png)

### 摘要

- 要测试 Node.js 应用程序，首先需要安装 jasmine 框架。这是通过使用 Node 包管理器来完成的。
- 测试代码需要写在单独的文件中，并且单词 'spec' 应该附加到文件名上。只有这样做，jasmine 才能检测到需要运行的文件。
- 要运行测试，需要执行 jasmine 命令。这将查找所有附带 'spec' 单词的文件并相应地运行该文件。

## 最后一件事...

## 你喜欢这本书吗？

如果喜欢，请在亚马逊上留下评论来让我知道！评论是独立作者的生命线。即使只有几句话和评分，我也会很感激，如果那是你仅有的时间的话。

![](img/cbcb6538723209554d9dc578069d9e55_98_0.png)

如果你不喜欢这本书，请告诉我！给我发邮件，告诉我你不喜欢什么！也许我可以改进它。在当今世界，一本书不必一成不变，它可以随着时间和像你这样的读者的反馈而改进。你可以影响这本书，我欢迎你的反馈。帮助让这本书对每个人都更好！

## 一天学会 AngularJS：带示例的完整 AngularJS 指南

![](img/cbcb6538723209554d9dc578069d9e55_99_0.png)

### 立即购买

## 一天学会 MongoDB：掌握 MongoDB 的权威指南

![](img/cbcb6538723209554d9dc578069d9e55_100_0.png)

### 立即购买

## 一天学会 Java：完整初学者指南

![](img/cbcb6538723209554d9dc578069d9e55_100_1.png)

### 立即购买

## 一天学会 SQL：初学者学习 SQL 的权威指南

![](img/cbcb6538723209554d9dc578069d9e55_101_0.png)

### 立即购买

## 一天学会 PL/SQL：初学者学习 PL/SQL 的权威指南

![](img/cbcb6538723209554d9dc578069d9e55_101_1.png)

### 立即购买

## 一天学会 Python：带示例的完整 Python 指南

![](img/cbcb6538723209554d9dc578069d9e55_102_0.png)

### 立即购买

## 一天学会 PHP：学习和掌握 PHP 编程的权威指南

![](img/cbcb6538723209554d9dc578069d9e55_102_1.png)

### 立即购买

## 一天学会 JSP：初学者学习 JSP 的权威指南

![](img/cbcb6538723209554d9dc578069d9e55_103_0.png)

## 一天学会 ASP.Net：初学者学习 ASP.Net 的权威指南

![](img/cbcb6538723209554d9dc578069d9e55_103_1.png)

## 一天学会 SQLite：初学者学习 SQLite 的权威指南

## SQLite 编程

![](img/cbcb6538723209554d9dc578069d9e55_104_0.png)

### 一天学会

### 克里希纳·龚塔

### 立即购买

## 一天学会 Linux：带示例的完整 Linux 指南

## Linux

![](img/cbcb6538723209554d9dc578069d9e55_104_1.png)

### 一天学会

### 克里希纳·龚塔

### 立即购买

