

function* Messages() {
    console.log(yield(Timedelay(1000, function(){})));
    console.log(yield(Timedelay(2000, function(){})));
    console.log(yield(Timedelay(2000, function(){})));
}

创建生成器函数

- 调用 Yield 一次，延迟为 1000
- 调用 Yield 两次，延迟为 2000
- 第三次调用 Yield，延迟为

### 代码说明：-

- 1. 首先定义一个生成器函数，该函数将用于调用我们的 Timedelay 函数。
- 2. 我们调用 Yield 函数，并将 Timedelay 函数与参数值 1000 一起传递。
- 3. 然后，我们调用 Yield 函数，并将 Timedelay 函数与参数值 2000 一起传递。
- 4. 最后，我们调用 Yield 函数，并将 Timedelay 函数与参数值 3000 一起传递。

## Node.js 中的文件流

Node 大量使用流作为数据传输机制。

例如，当您使用 console.log 函数向控制台输出任何内容时，您实际上正在使用流将数据发送到控制台。

Node.js 还具有从文件流式传输数据的能力，以便可以适当地读取和写入数据。我们现在将看一个如何使用流从文件读取和写入数据的示例。对于此示例，我们需要遵循以下步骤。

### 步骤 1) 创建一个名为 data.txt 的文件，其中包含以下数据。假设此文件存储在本地计算机的 D 盘上。

- Node.js 教程
- 简介
- 事件
- 生成器
- 数据连接
- 使用 Jasmine

### 步骤 2) 编写相关代码，使用流从文件读取数据。

```javascript
var fs = require("fs");
var stream;
stream = fs.createReadStream("D://data.txt");
stream.on("data", function(data) {
var chunk = data.toString();
console.log(chunk);
});
```

### 代码说明：-

- 1. 首先需要包含 'fs' 模块，该模块包含创建流所需的所有功能。
- 2. 接下来，我们使用 createReadStream 方法创建一个可读流。作为输入，我们提供 data.txt 文件的位置。
- 3. stream.on 函数是一个事件处理程序，在其中，我们将第一个参数指定为 'data'。这意味着每当数据从文件进入流时，就会执行一个回调函数。在我们的例子中，我们定义了一个回调函数，它将执行 2 个基本步骤。第一步是将从文件读取的数据转换为字符串。第二步是将转换后的字符串作为输出发送到控制台。
- 4. 我们正在获取从数据流读取的每个数据块，并将其转换为字符串。
- 5. 最后，我们将每个转换为字符串的数据块的输出发送到控制台。

### 输出：

![](img/cbcb6538723209554d9dc578069d9e55_83_0.png)

- 如果代码执行正确，您将在控制台中看到上述输出。此输出将与 data.txt 文件中的内容相同。

### 向文件写入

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

### 代码说明：-

- 1. 我们正在使用 createWriteStream 方法创建一个可写流。作为输入，我们提供 data.txt 文件的位置。
- 2. 接下来，我们使用 stream.write 方法将不同的文本行写入我们的文本文件。流将负责将这些数据写入 data.txt 文件。

如果您打开 data.txt 文件，现在将在文件中看到以下数据

- Node.js 教程
- 简介
- 事件
- 生成器
- 数据连接
- 使用 Jasmine

## Node.js 中的管道

在 Node 应用程序中，可以使用 pipe() 方法将流连接在一起，该方法接受两个参数：

- 一个必需的可写流，作为数据的目标，以及
- 一个可选对象，用于传递选项。

使用管道的典型示例是，如果您想将数据从一个文件传输到另一个文件。

那么，让我们看一个如何使用管道将数据从一个文件传输到另一个文件的示例。

### 步骤 1) 创建一个名为 datainput.txt 的文件，其中包含以下数据。假设此文件存储在本地计算机的 D 盘上。

Node.js 教程

简介

事件

生成器

数据连接

使用 Jasmine

### 步骤 2) 创建一个名为 dataOutput.txt 的空白文件，并将其放在本地计算机的 D 盘上。

### 步骤 3) 编写以下代码，以将数据从 datainput.txt 文件传输到 dataOutput.txt 文件。

创建读取流。

创建写入流。

```javascript
var fs = require("fs");
var readStream = fs.createReadStream("D://datainput.txt");
var writeStream = fs.createWriteStream("D://dataOutput.txt");
readStream.pipe(writeStream);
```

将写入流连接到读取流

### 代码说明：-

- 1. 首先，我们正在为 datainput.txt 文件创建一个 "readstream"，该文件包含所有需要传输到新文件的数据。
- 2. 然后，我们需要为 dataOutput.txt 文件创建一个 "writestream"，它是我们的空文件，也是从 datainput.txt 文件传输数据的目标。
- 3. 然后，我们使用 pipe 命令将数据从 readstream 传输到 write stream。pipe 命令将获取进入 readstream 的所有数据，并将其推送到 writestream。

如果您现在打开 dataOutput.txt 文件，您将看到 datainput.txt 文件中存在的所有数据。

## Node.js 中的事件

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

### 代码说明：-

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

## 触发事件

在定义事件时，有不同的方法可用于事件调用。本主题重点详细介绍每一种方法。

### 1. 一次性事件处理程序

有时，您可能只对事件首次发生时做出反应感兴趣。在这些情况下，您可以使用 once() 方法。

让我们看看如何为事件处理程序使用 once 方法。

![](img/cbcb6538723209554d9dc578069d9e55_89_0.png)

### 代码说明：-

- 1. 在这里，我们使用 'once' 方法来表示对于 'data_received' 事件，回调函数只应执行一次。
- 2. 在这里，我们手动触发 'data_received' 事件。
- 3. 当 'data_received' 事件再次触发时，这次将不会发生任何事情。这是因为第一步中我们说过该事件只能触发一次。

如果代码执行正确，日志中的输出将是 'data_received successfully'。此消息将仅在控制台中出现一次。

### 2. 检查事件监听器

