

- **错误** 程序运行正常，但未按预期工作
- **优先级** 错误在计划更新列表中分配的位置
- **竞态条件** 难以追踪的错误，取决于不可控事件的顺序或时序
- **重构** 重写代码以帮助可读性和维护性
- **回归** 先前修复的错误重新出现，可能是由于其他更新
- **相关** 与另一个错误相似或相关的错误
- **重现** 导致错误所需的步骤
- **RTFM 错误** 用户能力不足伪装成错误报告，通常后面跟着开发者的回复，称他们应该“阅读友好的手册”
- **单步进入** 在调试器中逐行运行代码时，进入被调用的函数
- **单步退出** 逐行运行时，完成当前函数的执行并返回到调用代码
- **单步跳过** 逐行运行时，完成命令的执行而不进入它调用的函数
- **严重性** 错误对系统的影响。例如，数据丢失通常被认为比一个像素的 UI 对齐问题更严重，除非发生频率非常低
- **堆栈跟踪** 错误发生前调用的所有函数的历史列表
- **语法错误** 拼写错误，例如 console.log()
- **用户错误** 由用户而非应用程序引起的错误。这可能仍然需要更新，具体取决于造成错误的人的资历！
- **监视** 调试器执行期间输出的变量或表达式

## Quiz

1. 你可以通过以下方式调试 Node.js 应用：
   - a. 使用命令行 V8 检查器
   - b. 使用 Chrome DevTools 附加到进程
   - c. 使用合适的编辑器，例如 VS Code
   - d. 以上全部

2. 输出 JavaScript 对象中包含的值，哪个命令合适？
   - a. console.log('%j', obj)
   - b. console.table(obj)
   - c. console.dir(obj, { depth: null, color: true })
   - d. 以上任一

3. 断点是：
   - a. 由 console.log() 触发
   - b. 执行期间处理停止的点
   - c. 停止程序的语句，例如 exit
   - d. 开发者选择停止工作的时刻

4. 日志点是：
   - a. 用于在执行期间显示表达式的值
   - b. 断点的替代名称
   - c. 对 console.log() 语句的引用
   - d. 输出日志中的特定行

5. console.log()：
   - a. 永远不应使用
   - b. 只有在没有其他选择时才应使用
   - c. 如果有助于定位错误，则应使用
   - d. 对调试不切实际

## 第 5 章：Express 入门

在本章中，你将创建一个 Web 服务器应用程序，用于构建和返回简单的网页。这将帮助你更熟悉：

- npm（Node 包管理器）
- ES6 模块
- Express 框架
- URL 路由
- HTML 模板引擎

### 为什么使用 Express？

你在第 3 章中创建了一个小型 Web 服务器应用程序。它速度快，运行良好，但复杂的 Web 应用程序需要 URL 路由、查询字符串解析、发布数据解码、HTML 模板、图像服务等功能。你可以自己编写这些功能，但 Express 中已经实现了大部分工作。

Express 是一个 Node.js Web 服务器框架，自称为“快速、无偏见、极简主义”。它让你专注于应用程序的业务逻辑，而无需过多担心 URL 路由、解析数据、设置 HTTP 标头等 Web 服务器技术细节。

Node.js 生态系统中有多种 Web 服务器框架可用，包括 Fastify、Koa 和 Hapi。这些框架可能更新、维护更频繁、速度更快，且更适合你的应用程序。然而，Express 是最早的 Web 框架之一，影响了后来的所有框架。它稳定、易用，且依然流行，每周下载量达 1800 万次。你遇到 Express 的可能性比遇到其他框架更大。

### Express 版本

撰写本文时，Express 4 是当前推荐的正式版本，Express 5 处于 Alpha 阶段。下面的所有示例 *应该* 在两个版本中都能工作，但如果遇到问题，请切换到 4 版本。

### 创建新的 Node.js 项目

为你的新应用程序创建并进入项目目录。名为 express 即可：

```
mkdir express
cd express
```

### 创建新的 Git 仓库

对于实际项目，我建议创建一个新的 Git 仓库并相应地克隆它。这比以后尝试将部分编写的项目 *Git 化* 更容易。

运行 `npm init` 来初始化新的 Node.js 项目。npm 会提示你输入值，但你可以按 Enter 接受默认值。

```
craig@craigdev:~/apps$ mkdir express
craig@craigdev:~/apps$ cd express/
craig@craigdev:~/apps/express$ npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help init` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg>` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
package name: (express)
version: (1.0.0)
description: Example Express.js app
entry point: (index.js)
test command:
git repository:
keywords:
author: Craig Buckler
license: (ISC) MIT
About to write to /home/craig/apps/express/package.json:

{
  "name": "express",
  "version": "1.0.0",
  "description": "Example Express.js app",
  "main": "index.js",
  "scripts": {
    "test": "echo \\"Error: no test specified\\" & exit 1"
  },
  "author": "Craig Buckler",
  "license": "MIT"
}

Is this OK? (yes) yes
craig@craigdev:~/apps/express$
```

npm 将设置保存到项目根目录下的新 package.json 文件中：

```
{
  "name": "express",
  "version": "1.0.0",
  "description": "Example Express app",
  "main": "index.js",
  "scripts": {
    "test": "echo \\"Error: no test specified\\" && exit 1"
  },
  "author": "Craig Buckler",
  "license": "MIT"
}
```

package.json 为配置应用程序提供了一个统一的位置。它包含名称、版本、主入口/启动脚本、有用的应用程序脚本、配置数据和模块依赖项。

### 语义化版本控制

大多数 Node.js 项目使用语义化版本控制，包含三个 MAJOR.MINOR.PATCH 数字，例如 1.2.33。当发生更改时，你会递增相应的数字，并将其后的数字置零：

- MAJOR 用于带有不兼容 API 更改的重大更新
- MINOR 用于不影响向后兼容性的新功能
- PATCH 用于错误修复

### 切换到 ES6 模块

在编辑器中将 "type": "module", 添加到 package.json 以确保项目使用标准 ES6 模块（它可以放在根对象的任何位置，但此处放在 "main" 之上）：

```
{
  "name": "express",
  "version": "1.0.0",
  "description": "Example Express app",
  "type": "module",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" & exit 1"
  },
  "author": "Craig Buckler",
  "license": "MIT"
}
```

ES6 模块与 Web 浏览器中使用的模块相同。Node.js 默认使用 CommonJS，但 ES6 支持在 13 版本中引入。随着时间的推移，ES6 模块将成为主流，因此我们将在本课程中始终使用 ES6。

Node 可以使用 ES6 语法导入 CommonJS 模块。如果存在潜在问题或冲突，它还会提供建议。但是，你可能会遇到一些使用 CommonJS 语法编写的模块的问题，尤其是如果它们几年没有更新的话。

### 安装 Express

从项目目录使用 npm 安装 Express：

```
npm install express
```

![](img/d4731c5479f6bfd1ada49d65047b9e4c_69_0.png)

完成后，你的 package.json 文件将包含一个新的 "dependencies" 对象，列出项目运行所需的模块。它包含对 "express" 及其最新版本号的引用（前导 ^ 表示

