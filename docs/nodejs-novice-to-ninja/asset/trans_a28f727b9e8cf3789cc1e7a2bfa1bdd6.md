

## 使用优秀的代码编辑器

优秀的代码编辑器提供诸如下列功能：

- 行号，以定位错误发生的位置
- 类型检查——例如，确保数字变量不能被赋予字符串
- 颜色编码，以捕捉语法问题，例如无效语句或缺少引号
- 变量名、函数名、属性等的自动补全
- 括号匹配，以突出嵌套结构中的问题
- 自动缩进，使用正确的制表符或空格字符
- 跨文件和项目的变量重命名
- 代码片段保存与复用
- 函数、属性和方法的参数提示
- 函数导航，跳转到声明处
- 不可达代码检测
- 重构工具，用于重新整理混乱的代码

Node.js 开发者选择众多，可选编辑器包括 VS Code、Atom 和 Sublime Text。

## 使用代码检查工具

代码检查工具（Linter）会在你保存和测试代码前，报告语法错误、缩进不当、未声明变量、括号不匹配以及你自己的偏好（分号、引号用法等）等问题。JavaScript 和 Node.js 常用的选项包括 ESLint、JSLint 和 JSHint。

这些工具可以作为全局 Node.js 模块安装。例如，以下是使用 npm 全局安装 ESLint 的方法：

```
npm install eslint -g
```

然后可以从命令行检查文件：

```
eslint myscript.js
```

```
craig@craigdev:~$ more myscript.js
const counter = 10;

for (i = 0; i < countr; i++) {
    console.log(i)
}
craig@craigdev:~$ eslint myscript.js
/home/craig/myscript.js
1:7 error  'counter' is assigned a value but never used  no-unused-vars
3:6 error  'i' is not defined  no-undef
3:13 error  'i' is not defined  no-undef
3:17 error  'countr' is not defined  no-undef
3:25 error  'i' is not defined  no-undef
4:15 error  'i' is not defined  no-undef
4:17 error  Missing semicolon  semi

× 7 problems (7 errors, 0 warnings)
1 error and 0 warnings potentially fixable with the `--fix` option.

craig@craigdev:~$
```

不过，大多数代码检查工具都有代码编辑器插件，例如适用于 VS Code 的 ESLint 和适用于 Atom 的 linter-eslint，它们会在你输入时检查代码。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_40_0.png)

## 使用源代码控制

诸如 Git 之类的源代码控制系统可以帮助保护你的代码并管理修订版本。现在更容易发现在哪里、何时引入了 bug，以及谁应该承担责任！GitHub 和 Bitbucket 等在线代码仓库提供免费空间和管理工具。

## 采用问题跟踪系统

如果无人知晓，bug 还算存在吗？问题跟踪系统用于报告 bug、查找重复项、记录复现步骤、确定严重程度、计算优先级、分配开发者、记录讨论以及跟踪修复进度。

在线源代码仓库通常提供基本的问题跟踪功能，但对于较大的团队和项目，Jira、FogBugz 或 Bugzilla 等专用解决方案可能更合适。

## 采用测试驱动开发

**测试驱动开发**（TDD）是一种开发流程，鼓励开发者在编写函数 *之前* 先编写用于测试函数操作的代码——例如，当函数 *Y* 接收输入 *Z* 时，是否返回 *X*？

在开发代码时运行测试，以证明生成的函数按预期工作。随着进一步的更改，可以重新运行相同的测试以发现问题。*当然，你的测试也可能有 bug！*

更多资源：

- 维基百科上的 TDD 概述
- “什么是测试驱动开发”
- “在 Node.js 中掌握测试驱动开发”

## Node.js 调试环境变量

在主机操作系统中设置的环境变量控制 Node.js 应用程序设置。最常见的是 NODE_ENV，调试时通常设置为 development，在生产服务器上则设置为 production。

可以在 Linux/macOS 上设置环境变量：

```
NODE_ENV=development
```

这是 Windows 命令提示符：

```
set NODE_ENV=development
```

这是 Windows PowerShell 的写法：

```
$env:NODE_ENV="development"
```

在内部，你的应用程序可以检测该设置，并在必要时启用调试消息。例如：

```
// running in development mode?
const DEVMODE = (process.env.NODE_ENV !== 'production');
if (DEVMODE) {
 console.log('application started in development mode');
}
```

NODE_DEBUG 使用 Node.js util.debuglog 启用调试消息。（参见下文的“Node.js util.debuglog”部分。）你还应查阅主要模块和框架的文档，以发现更多日志记录选项。

## Node.js 调试命令行选项

启动应用程序时，可以将各种命令行选项传递给 node 或 nodemon 运行时。最有用的选项之一是 --trace-warnings，当 promise 未按预期解决或拒绝时，它会输出堆栈跟踪：

```
node --trace-warnings index.js
```

其他选项包括：

- --enable-source-maps：使用 TypeScript 等转译器时启用源映射
- --throw-deprecation：使用弃用功能时抛出错误
- --inspect：激活 V8 检查器（参见下文的“Node.js V8 Inspector”部分）

## 控制台调试

调试应用程序最简单的方法之一是在执行期间将值输出到控制台：

```
console.log( myVariable );
```

> ### 永远不要使用 console.log()？！
> 
> 有些开发者声称你*绝不*应该使用 console.log()，因为你正在修改代码并且有更好的调试选项。这是事实——但*每个人*都这么做！

使用任何能让你高效工作的工具。控制台日志记录可以是一种快速且实用的选择。找到 bug 比你用来找到它的方法更重要。

很少有开发者深入研究标准 `console.log()` 命令之外的内容，但他们错过了[更多可能性]：

| 控制台方法 | 描述 |
| :--- | :--- |
| `.log(msg)` | 向控制台输出消息 |
| `.log('%j', obj)` | 将对象作为紧凑的 JSON 字符串输出 |
| `.dir(obj)` | 使用 `util.inspect` 美观地打印对象和属性 |
| `.table(obj)` | 以表格格式输出对象数组 |
| `.error(msg)` | 输出错误消息 |
| `.count(label)` | 一个命名计数器，报告该行已执行的次数 |
| `.countReset(label)` | 重置命名计数器 |
| `.group(label)` | 缩进一组日志消息 |
| `.groupEnd(label)` | 结束缩进组 |
| `.time(label)` | 启动计时器以计算操作持续时间 |
| `.timeLog(label)` | 报告计时器启动以来的经过时间 |
| `.timeEnd(label)` | 停止计时器并报告总持续时间 |
| `.trace()` | 输出堆栈跟踪（所有调用函数的列表） |
| `.clear()` | 清除控制台 |

`console.log()` 接受逗号分隔的值列表。例如：

```
let x = 123;
console.log('x:', x);
// x: 123
console.log({ x });
// { x: 123 }
```

util.inspect 可以格式化对象以便更易读，但 console.dir() 为你完成了艰苦的工作：

```
console.dir(obj, { depth: null, color: true });
```

## Node.js util.debuglog

Node.js util 模块提供内置的 debuglog 方法，可根据条件将日志消息写入 STDERR：

```
const util = require('util');
const debuglog = util.debuglog('myapp');
debuglog('myapp debug message [%d]', 123);
```

当 NODE_DEBUG 环境变量设置为 myapp（或 * 或 my* 等通配符）时，调试消息将在控制台中显示：

```
MYAPP 9876: myapp debug message [123]
```

（9876 是 Node.js 进程 ID。）

## 使用日志模块进行调试

如果你需要更高级的选项来处理消息级别、详细程度、排序、文件输出、性能分析、报告等，则可以使用第三方日志模块。常用解决方案包括：

- cabin
- loglevel
- morgan（Express 中间件）
- pino
- signale
- storyboard
- tracer
- winston

