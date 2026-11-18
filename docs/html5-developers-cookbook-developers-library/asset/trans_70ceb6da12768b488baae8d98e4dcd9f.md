

使用参数传递的消息对 Web Socket 调用 send 方法。消息被接收后，Web Socket 服务会重新封装文本字符串，并将字符串作为消息发送回页面。onmessage 事件处理程序会捕获传入的消息，相应的 onmessage 函数会获取传入的消息，并使用消息的数据部分更新显示。

如果在打开、使用或关闭 Web Socket 连接期间发生任何错误，onerror 事件处理程序会捕获错误，并向用户显示错误的数据部分。页面与 Web Socket 服务之间的对话完成后，可以通过在 Web Socket 上调用 close 方法来关闭 Web Socket 连接。

**注意**

你的 Web Socket 实例发送消息和接收消息的服务通常是你自己设计、部署在 Web 服务器上的服务。你可以在网上找到多种语言的开源示例，用于设置 Web Socket 服务器进程。在本书的在线参考列表中，我们提供了这些包中的几个链接。

在本示例中，你与远程服务器建立了连接，并使用 Web Socket 连接双向发送消息。这对于双向通信非常有用，尤其是服务向已连接的浏览器页面主动发送消息。

## 通过 Web Workers 进行多线程处理

在 HTML 页面中运行 JavaScript 的一个普遍问题是，JavaScript 在页面的单个线程上运行，在执行重型处理时很容易阻塞界面。借助 HTML5 Web Workers API，开发者有了新的机会来分离这种处理，并在优先级低于 HTML 页面主线程的后台线程上执行功能。这样一来，主线程可以保持非阻塞状态，使用户几乎不受负面影响地与页面进行交互。

HTML5 中 Web Workers API 的实现提供了两种 Web Worker：专用 Web Worker 和共享 Web Worker。专用 Web Worker 特定于启动 Web Worker 的页面，且不可跨页面使用。相比之下，共享 Worker 可以在同一浏览器实例中同源的多个页面之间共享。共享 Worker 具有自己的状态，该状态也跨越页面，如你将在本章最后一个示例中看到。

那么，什么是 Web Worker 呢？Web Worker 是作为文件分离的 JavaScript 脚本，用于在新线程上运行。要在单独线程上运行的脚本甚至可以直接传递给 Web Worker，而无需存储在专用的 js 文件中。Web Worker 可以通过在线程之间发布的消息，与启动页面和主脚本进行双向通信。

**提示**

Web Worker 无法操作页面的 DOM 元素，因为 Web Worker 运行在与页面本身不同的线程上。DOM 只能从主页面线程进行修改。

要创建 Web Worker 实例，需要创建 Worker 接口的新实例，并传入要执行的脚本或文件，如下所示，用于创建专用 Worker：

```
var myWorker = new Worker('worker_script.js');
```

前面代码中的专用 Web Worker 会在创建 Web Worker 时执行 JavaScript。专用 Web Worker 将保持运行并可用，直到线程被终止或创建专用 Web Worker 的页面被关闭。专用 Web Worker 可用的方法如下：

- postMessage(Message [, MessagePort]): 向 Web Worker 线程发送消息。Worker 线程将使用稍后描述的 onmessage 事件“捕获”该消息。
- terminate(): 终止调用该方法的 Worker 线程。

专用 Web Worker 上有两个可用事件：onmessage 和 onerror。onmessage 事件允许主页面脚本从 Web Worker 线程接收消息，或让 Web Worker 从主页面线程接收消息。表 12.3 显示了 Worker 接口上可用的 onmessage 和 onerror 事件。

**注意**

如果你使用过支持多线程的语言编程，那么你可能了解在并发运行线程时可能出现的线程安全问题。在 HTML5 Web Workers API 中，通过序列化对象在线程之间进行消息传递，大部分情况下可以防止这些问题。为了防止其他并发问题，Worker 线程无法访问 DOM 页面结构或非线程安全组件。只有主页面线程可以更新页面的 DOM 元素。

| 事件名称 | 属性 | 用途 |
|---|---|---|
| message | onmessage | 接收消息时触发。将提供带有 data 成员的事件对象，其中包含消息。 |
| error | onerror | 当 Worker 线程中发生错误时触发。事件提供带有错误信息的 data 成员。 |

表 12.4 显示了支持 Web Workers API 的各浏览器版本。

## 表 12.4 Web Workers API 浏览器可用性

| Android | 2.1 |
| --- | --- |
| Chrome | 10.0+ |
| Firefox | 3.6+ |
| Internet Explorer | 10.0+ |
| iOS Safari | - |
| Opera | 10.6+ |
| Safari | 4.0+ |

需要注意的是，Safari 是唯一支持共享 Worker 的浏览器平台，这将在本章后面介绍。在 2.1 之后，Android 浏览器移除了对 Worker 的支持。

## 初学者示例：

### 创建 Web Worker

在本示例中，你将创建一个简单的专用 Web Worker，在 Web Worker 线程的后台使用一种简单的方法对一组数字求和。当 HTML 页面加载时，Web Worker 将启动。随着 Web Worker 遍历数字范围，Worker 会将进度百分比消息返回给主脚本。Worker 完成数字求和后，会将最终结果作为消息发送给主脚本。提供了一个终止按钮，以便用户随时终止 Worker。

如上所述的 Web Worker 将在不阻塞主页面脚本和处理的线程中执行命令。为了演示，页面包含一个时间戳按钮，用于在页面上记录日期时间戳。随着 Worker 的进展，尝试单击日期时间戳按钮，以验证主页面未被 Web Worker 线程的活动阻塞。本示例包含两个文件：清单 12.2 中的 HTML 页面和清单 12.3 中的 Web Worker JavaScript 文件。

1. 使用输出标签、按钮和日志结果部分创建清单 12.2 中的页面。
2. 向页面添加脚本部分，包括 worker 变量和 startWorkerThread 初始化函数。
3. 添加 terminateWorker 函数以终止 Web Worker 线程。
4. 添加 getTimeStamp 函数和 window.addEventListener 触发器。

## 清单 12.2 将消息发送到 Web Worker

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>12.2 Simple Web Worker Communication</title>
</head>
// global reference to our web worker
var worker = null;

// on page load start the web worker
function startWorkerThread() {

// add button event handlers
var btnTimeStamp = document.getElementById('btnTimeStamp');
var btnTerminateWorker = document.getElementById('btnTerminateWorker');

btnTimeStamp.addEventListener('click', getTimeStamp, false);
btnTerminateWorker.addEventListener('click', terminateWorker, false);

// create the web worker instance
worker = new Worker('12_3_simple_worker.js');

// assign handler for receiving messages from web worker
worker.onmessage = function (event) {
// display the message in our result field
document.getElementById('result').textContent = event.data;
};

// handle the button to terminate the web worker
function terminateWorker() {
// tell the web worker to terminate
worker.terminate();
}

// local thread to time stamp and show how main thread is
// not blocked by calculations going on
function getTimeStamp() {
// get the current date and time and add to the time log
var currentDateTime = new Date();
document.getElementById('timeLog').innerHTML += currentDateTime + '<br>';
}
```

