

![](img/d4731c5479f6bfd1ada49d65047b9e4c_152_0.png)

为了让餐厅更高效，你雇佣了三位厨师：一位负责制作面团，一位负责添加配料，一位负责烘烤。厨师们在不同的厨房，无法互相交流，但他们会在各自的特定任务完成后向你汇报。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_153_0.png)

制作一张披萨仍然需要一小时（尽管三位厨师一起每小时可以制作三张披萨）。重要的是，你不再参与烹饪过程。你向厨师传递指令，并在他们完成工作时收到提醒。你可以随时接收客户订单。

JavaScript 和 Node.js 都是单线程的：运行时一次只能做一件事。这就像只有一位厨师的餐厅，不同之处在于 JavaScript 将输入和输出操作卸载到操作系统内核（其他并行运行的“厨师”）。Node.js 应用可能会启动文件写入、数据库读取或 HTTP 请求，但它不会等待该操作完成。相反，它会请求在操作完成且成功或错误数据可用时运行一个回调函数。

## 回调函数实战

请参考以下将文本写入文件的 PHP 代码：

```
<?php
echo 'saving file';
$err = file_put_contents('file.txt', 'Hello from PHP');
if ($err === false) echo 'file saved';
echo 'processing complete';
?>
```

程序输出如下：

```
saving file
file saved
processing complete
```

PHP 解释器处理 `file_put_contents()` 语句，并等待文件完全写入后才继续执行下一条命令。

这是等效的 Node.js 代码：

```
import { writeFile } from 'fs';
console.log('saving file');
writeFile('file.txt', 'Hello Node.js', 'utf8', err => {
  if (!err) console.log('file saved');
});
console.log('processing complete');
```

程序输出如下：

```
saving file
processing complete
file saved
```

处理完成在文件保存之前！

传递给 `writeFile()` 的第四个参数是一个只带有一个 err 参数的匿名 ES6 回调函数。当文件保存完成（或保存失败并通过 err 抛出错误）时，回调函数会运行。文件保存可能只需要几毫秒，但它在后台运行，因此“处理完成”命令会立即执行。

*异步回调是所有客户端和服务器端 JavaScript 应用程序的核心。*

处理错误并将错误对象或字符串消息作为回调函数的第一个参数返回是标准做法（如上面的 err）。当没有错误发生时，回调函数的第一个参数应该是 null、undefined 或任何其他 falsy 值。

### 事件循环

为什么上面的 Node.js 程序在最后一行执行后仍继续运行？

所有 Node.js 应用程序都会初始化一个事件循环。最后一条语句执行完毕后，Node.js 会循环回来并检查是否有任何未完成的：

- 定时器（例如 `setTimeout`）
- 待处理的回调
- 轮询数据连接

这些按接收顺序运行（称为“先进先出”，即 FIFO）。

看似空闲的应用程序如果正在等待某事完成，或者某事可能在未来某个时间点发生（例如服务器监听特定端口），则不会结束。

### 避免阻塞事件循环

长时间运行的 JavaScript 计算或进程会阻塞事件循环并延迟传入请求的处理。计算密集型任务应当：

- 使用定时器拆分为更小的子任务
- 在后台使用工作线程或子进程运行（第 12 章将讨论这些选项）

### 回调难题

在异步函数中使用回调并不总是容易。你的代码看起来正确且可以无错误运行，但最终会导致 Node.js 运行时崩溃。

两个严重问题是：

- 回调后未终止异步函数
- 意外将异步函数变为同步函数

通过示例最能说明这些问题。请参考这个简单的异步函数，它等待 ms 毫秒：

```
```
// wait for ms milliseconds
function wait(ms, callback) {
setTimeout(callback, ms);
}

// wait for one second
wait(1000, () => {
  console.log('waited 1000ms');
});
```

让我们通过将以下参数返回给回调函数来改进该函数：

- 当 ms 不是数字、小于 1 或大于 3000 时返回错误
- 等待的 ms 值

我们的初始实现：

```
```
// wait for ms milliseconds
function wait(ms, callback) {
  ms = parseFloat(ms);

  // invalid ms value?
  if (!ms || ms < 1 || ms > 3000) {
    const err = new RangeError('Invalid ms value');
    callback(err, ms);
  }

  // wait ms before callback
  setTimeout(callback, ms, null, ms);
}

// call wait
wait(500, (err, ms) => {
  if (err) console.log(err);
  else console.log(`waited ${ ms }ms`);
});
```

执行返回预期的“等待了 500ms”结果。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_158_0.png)

但是，当我们传递无效的 ms 值（例如 0）时会发生什么？

![](img/d4731c5479f6bfd1ada49d65047b9e4c_158_1.png)

我们得到了预期的错误，但 setTimeout 也会运行，我们会看到 waited 0ms。回调函数执行了两次，因为函数在发生错误时没有终止。我们可以通过将 setTimeout 放在 else 语句中，或在错误条件中添加 return 来解决这个问题：

```
```
// wait for ms milliseconds
function wait(ms, callback) {
    ms = parseFloat(ms);

    // invalid ms value?
    if (!ms || ms < 1 || ms > 3000) {
        const err = new RangeError('Invalid ms value');
        callback( err, ms );
        return; // terminate function
    }
    // wait ms before callback
    setTimeout(callback, ms, null, ms );
}
```

还有一个更微妙的问题：当引发错误时，回调会立即运行。此时，函数不再是异步的，而是同步的。这里不会引起明显问题，但在更大型、长时间运行的 Node.js 应用程序中，这可能导致内存泄漏。你的应用最终会以晦涩的“内存溢出”错误消息崩溃。

## 函数必须 100% 同步或 100% 异步

异步函数中的任何路径都不应导致回调立即运行。

解决此问题的简单方法是使用 setImmediate() 定时器。它会在事件循环的下一次迭代期间调用函数：

```
```
// wait for ms milliseconds
function wait(ms, callback) {
  ms = parseFloat(ms);
  // invalid ms value?
  if (!ms || ms < 1 || ms > 3000) {
    const err = new RangeError('Invalid ms value');
    setImmediate(callback, err, ms );
    return;
  }
  // wait ms before callback
  setTimeout(callback, ms, null, ms );
}
```

```
process.nextTick()
```

你可能在某些应用程序中看到使用 process.nextTick(callback)。它的工作方式与 setImmediate() 类似，区别在于回调会在当前事件循环迭代结束前运行。如果 nextTick() 被递归调用，这可能导致事件循环永远不会重新启动。

## 回调地狱

在复杂的 Node.js 应用程序中，你通常会进行一系列异步函数调用——例如从数据库获取数据、进行 API 调用、加载文件等等。回调可能只在一个地方使用，因此声明内联匿名函数是合理的。这可能会迅速演变成深度嵌套的回调地狱：

```
wait(100, (err) => {
  console.log('wait 1');
  wait(200, (err) => {
    console.log('wait 2');
    wait(300, (err) => {
      console.log('wait 3');
    });
  });
});
```

有语法上的方法可以扁平化此结构，通常是为每个函数命名并确保它们按顺序互相调用。幸运的是，JavaScript 之神通过 Promise 解决了这个问题。

## Promise

Promise 对象表示异步操作最终完成或失败及其结果值。Promise 提供了更清晰的语法，使串行异步调用的链式调用更加容易。开发者还可以避免前几节中提到的回调问题。

Promise 在 ES6/2015 中引入，是语法糖；回调

