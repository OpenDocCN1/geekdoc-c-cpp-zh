
顶部调试工具栏中的图标用于恢复执行、逐过程、逐语句、跳出、重启或停止应用程序。运行菜单中也提供相同的选项。

你也可以右键单击行号。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_55_0.png)

完成此操作后，你可以设置以下内容：

- 标准断点。
- 条件断点，当满足条件时会中断程序——例如 count > 3。
- 日志点。这实际上是无需代码的 console.log()！输入带有花括号中求值表达式的任何字符串。例如，URL: { req.url } 将输出 req.url 属性的值。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_55_1.png)

刷新网页时，调试控制台将显示日志点的值。

```
TERMINAL PROBLEMS OUTPUT DEBUG CONSOLE
URL: /
URL: /favicon.ico
```

有关更多信息，请参阅“在 Visual Studio Code 中调试”。

## 高级调试配置

当你在另一台设备、虚拟机上调试代码，或想要使用不同的启动选项时，需要配置 VS Code。VS Code 将启动配置存储在项目 .vscode 文件夹中的 launch.json 文件里。要生成该文件，请单击“运行和调试”窗格顶部的“创建 launch.json 文件”链接，并选择 Node.js 环境。

```json
// Use IntelliSense to learn about possible attributes.
// Hover to view descriptions of existing attributes.
// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
"version": "0.2.0",
"configurations": [
    {
        "console": "integratedTerminal",
        "internalConsoleOptions": "neverOpen",
        "name": "nodemon",
        "program": "${workspaceFolder}/webhello.js",
        "request": "launch",
        "restart": true,
        "runtimeExecutable": "nodemon",
        "skipFiles": [
            "<node_internals>/**"
        ],
        "type": "pwa-node"
    }
]
```

你可以向 `"configurations": []` 数组中添加任意数量的配置设置对象。单击 **添加配置** 按钮以添加合适的选项。VS Code 可以：

- 使用 Node.js 本身启动进程
- 附加到 Node.js 检查器进程，该进程可能运行在远程计算机或 Docker 容器中

上述截图显示了一个 nodemon 启动配置。**添加配置** 按钮提供 nodemon 选项；只需编辑 "program" 属性以指向 ${workspaceFolder}/webhello.js 即可。

保存 launch.json，然后从“运行和调试”窗格顶部的下拉列表中选择 nodemon，并单击绿色运行图标。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_58_0.png)

nodemon 将启动你的应用程序。你可以像以前一样编辑代码并设置断点或日志点。

有关更多信息，请参阅 [VS Code 启动配置](https://code.visualstudio.com/docs/nodejs/nodejs-debugging#_launch-configurations)。

VS Code 可以调试任何 Node.js 应用程序，但以下扩展可以让生活更轻松：

- Remote - Containers：连接到在 Docker 容器中运行的应用
- Remote - WSL：连接到在 Windows 上的 WSL 中运行的 Linux 应用

## 其他 Node.js 调试工具

[Node.js 调试指南](https://code.visualstudio.com/docs/nodejs/nodejs-debugging) 为包括 Visual Studio、JetBrains、WebStorm、Gitpod 和 Eclipse 在内的其他 IDE 和编辑器提供了建议。Atom 也有一个 node-debug 扩展。

[ndb](https://github.com/google/ndb) 提供了改进的调试体验，具有附加到子进程和脚本黑盒化等强大功能，因此仅显示特定文件夹中的代码。

[IBM Node.js 报告工具包](https://github.com/IBM/node-report) 通过分析 node 使用 `--experimental-report` 选项运行时输出的数据来工作。

最后，[LogRocket](https://logrocket.com) 和 [Sentry.io](https://sentry.io) 等商业服务可与客户端和服务器上的实时 Web 应用程序集成，以记录真实用户遇到的错误。

## 练习：调试 webhello.js

webhello.js 代码中有一个奇怪的 bug，会记录意外的 /favicon.ico 请求。要查看发生了什么，请启动 VS Code 并打开包含 webhello.js 的文件夹。然后：

1. 切换到 **运行和调试** 窗格。
2. 单击 **创建 launch.json 文件** 并选择 **Node.js** 环境。
3. 单击 **添加配置** 按钮并选择 **Node.js: Nodemon 设置**。（“configurations”数组中现在会有两个对象。你可以删除第二个。）
4. 将 "program" 值更改为 "${workspaceFolder}/webhello.js"。
5. 保存文件并打开 webhello.js。
6. 在 **监视** 窗格中单击 + 图标并添加表达式 req.url。
7. 在 **监视** 窗格中单击 + 图标并添加表达式 nameArg。
8. 单击行号左侧，为以 res.end 开头的行添加断点。将出现一个红色圆圈图标。
9. 单击 **运行和调试** 顶部的 **nodemon** 绿色启动图标。
10. Web 应用程序将启动。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_59_0.png)

现在在浏览器中打开 [http://localhost:3000/](http://localhost:3000/)，处理将在断点处暂停。假设你在 URL 中未使用不同的路径，**监视** 窗格将显示：

```
req.url: '/'
nameArg: 'World'
```

单击 **继续** 图标或按 F5 以恢复处理。此时，浏览器将显示“Hello World！”——但断点将再次触发。

```
const http = require('http');

const port = process.argv[2] || process.env.PORT || 3000;

http.createServer((req, res) => {
    const nameArg = capitalize(req.url.replace(/^\\//, '').replace(/%20/g, ' ').trim() || 'world');

    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/html');
    res.end(`<p>Hello ${nameArg}!</p>`);
}).listen(port);

console.log(`Server running at http://localhost:${port}/`);

// capitalize the first letter of all words
function capitalize(str) {
    return str
        .trim()
        .toLowerCase()
        .split(' ')
        .map(word => word.charAt(0).toUpperCase() + word.slice(1))
        .join(' ');
}
```

[nodemon] 随时输入 `rs` 可重启
[nodemon] 正在监视路径：*.*
[nodemon] 正在监视扩展名：js,json
[nodemon] 正在启动 `node ./webhello.js`
调试器已连接。
服务器正在 http://localhost:3000/ 上运行
[nodemon] 正因更改而重启...
[nodemon] 正在启动 `node ./webhello.js`
调试器已连接。
服务器正在 http://localhost:3000/ 上运行

**监视** 窗格显示：

```
req.url: '/favicon.ico'
nameArg: 'Favicon.ico'
```

_(如果未发生这种情况，请在浏览器中尝试强制刷新——通常在 Windows 和 Linux 上按 ctrl + F5，在 macOS 上按 Cmd + R。)_

当浏览器首次请求网页时，它还会请求 favicon.ico 图像。这是浏览器标签页中页面标题左侧显示的图标。

Web 服务器通常会发送适当的图像或返回 HTTP 404 未找到错误。但是，你的 Node.js 应用程序将其视为任何其他请求并返回 HTML 文本 "Hello Favicon.ico"，浏览器无法使用。

这不是一个灾难性的 bug，但浏览器和服务器都在做无谓的工作。通过在 createServer 回调函数顶部添加检查来修复它，该检查将返回 404 错误：

```
http.createServer((req, res) => {
 // abort favicon.ico request
 if (req.url.includes('favicon.ico')) {
 res.statusCode = 404;
 res.end('Not found');
 return;
 }
}
```

保存 webhello.js，nodemon 将重启应用程序。再次尝试刷新浏览器，断点将只触发一次。

要结束调试，请单击调试工具栏中的红色方形 **停止** 图标。

你可以在此处找到 [使用 VS Code 调试的视频演示](https://code.visualstudio.com/docs/editor/debugging)。

## 总结

本章介绍了调试 Node.js 应用程序的选项。使用任何能让你高效的工具，但我通常使用控制台日志进行快速粗糙的 bug 排查，在事情变得复杂时使用 VS Code。

在下一章中，你将开始使用 npm 和第三方模块编写更复杂的 Node.js 代码。

## 调试术语

调试有自己一套晦涩的行话。本章已介绍大部分方面，但你可能会遇到以下所示的术语。

| 术语 | 说明 |
| --- | --- |
| breakpoint | 调试器停止程序以便检查其状态的行 |
| breakpoint (conditional) | 由特定条件触发的断点，例如值达到 100。也称为监视点 |
| debugger | 提供调试设施的工具，例如逐行运行代码以检查内部变量状态 |
| duplicate | 已报告的 bug（可能以不同方式报告） |
| feature | 如声称：“这不是 bug，这是功能”。你迟早会说这句话 |
| frequency | bug 发生的频率 |
| doesn't work | 最常见但最无用的 bug 报告 |
| logpoint | 调试器指令，在执行期间显示表达式的值 |
| logging | 向控制台或文件输出运行时信息 |
| logic | |

