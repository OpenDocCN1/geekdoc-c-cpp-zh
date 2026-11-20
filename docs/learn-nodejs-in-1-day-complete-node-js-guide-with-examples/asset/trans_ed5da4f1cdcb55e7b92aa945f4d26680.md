

在其生命周期的任何时间点，事件发射器可以附加零个或多个监听器。每种事件类型的监听器可以通过多种方式进行检查。

如果您只关心确定附加监听器的数量，那么无需再寻找，直接使用 EventEmitter.listenerCount() 方法即可。

（注意：监听器很重要，因为主程序需要知道是否有监听器正在动态添加到事件上，否则程序会出现故障，因为额外的监听器会被调用。）

![](img/cbcb6538723209554d9dc578069d9e55_90_0.png)

## 代码说明

- 1. 我们正在定义一个 eventEmitter 类型，这是使用事件相关方法所必需的。
- 2. 然后我们定义一个名为 emitter 的对象，用于定义我们的事件处理程序。
- 3. 我们正在创建 2 个基本不执行任何操作的事件处理程序。为了示例简单起见，这样做只是为了展示 listenerCount 方法的工作原理。
- 4. 现在当你在 data_received 事件上调用 listenerCount 方法时，它会将附加到此事件的事件监听器数量发送到控制台日志中。

如果代码执行正确，控制台日志中将显示值 2。

## 3. newListener 事件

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

## 代码说明

- 1. 我们正在为 'newListener' 事件创建一个新的事件处理程序。因此，每当注册新的事件处理程序时，控制台将显示文本 "Added listener for" + 事件名称。
- 2. 这里我们为每个注册的事件在控制台中写入文本 "Added listener for" + 事件名称。
- 3. 我们正在为我们的事件 'data_received' 定义 2 个事件处理程序。

如果上述代码执行正确，控制台将显示以下文本。这只是表明 'newListener' 事件处理程序被触发了两次。

Added listener for data_received events

Added listener for data_received events

## 摘要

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

### 步骤 1）安装 NPM 模块

要在 Node 应用程序中使用 Jasmine 框架，需要先安装 Jasmine 模块。要安装 jasmine-node 模块，请运行以下命令。

```
npm install jasmine-node
```

### 步骤 2）初始化项目

这样做，Jasmine 会为您创建一个 spec 目录和配置 JSON。spec 目录用于存储所有测试文件。这样做，Jasmine 将知道所有测试的位置，并相应地执行它们。JSON 文件用于存储关于 Jasmine 的特定配置信息。

要初始化 Jasmine 环境，请运行以下命令

```
jasmine init
```

### 步骤 3）检查您的配置文件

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

## 如何使用 Jasmine 测试 Node.js 应用程序

要使用 Jasmine 测试 Node.js 应用程序，需要遵循一系列步骤。

在下面的示例中，我们将定义一个需要测试的添加两个数字的模块。然后我们将定义一个包含测试代码的单独代码文件，并使用 Jasmine 相应地测试 Add 函数。

### 步骤 1）定义需要测试的代码

我们将定义一个函数，用于添加两个数字并返回结果。此代码将写入名为 "Add.js" 的文件中。

```
var exports=module.exports={};
exports.AddNumber=function(a,b)
{
return a+b;
};
```

### 代码说明

- 1. 使用 "exports" 关键字是为了确保在此文件中定义的功能可以被其他文件访问。
- 2. 然后我们定义一个名为 'AddNumber' 的函数。该函数定义为接受 2 个参数 a 和 b。该函数被添加到模块 "exports" 中，以使其成为一个公共函数，可被其他应用程序模块访问。
- 3. 最后，我们使函数返回参数的相加值。

### 步骤 2）接下来我们需要定义 Jasmine 测试代码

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

### 代码说明
