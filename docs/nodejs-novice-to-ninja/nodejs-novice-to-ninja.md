# Node.js 从新手到忍者







![](img/d4731c5479f6bfd1ada49d65047b9e4c_0_0.png)








![](img/d4731c5479f6bfd1ada49d65047b9e4c_2_0.png)


## 关于 SitePoint

SitePoint 专注于为 Web 专业人士出版有趣、实用且易于理解的内容。访问 [http://www.sitepoint.com/](http://www.sitepoint.com/) 以访问我们的博客、图书、通讯、文章和社区论坛。您将找到关于 JavaScript、PHP、设计等方面的大量信息。

## 关于作者

Craig 是一位位于英国的自由全栈 Web 开发人员、作家和演讲者，热衷于标准和性能。

他从 20 世纪 80 年代开始编写代码，并于 1995 年 JavaScript 发布时开始进行客户端 JavaScript 开发，当时 DHTML、间距 GIF 和跑马灯被认为很先进。您可能在 SitePoint 上见过他的作品，他在那里撰写了 1,200 多篇教程，以及包括 [Web 性能快速入门](#)、[浏览器开发者工具秘籍](#) 和 [面向 Web 开发者的 Docker](#) 在内的图书。

Craig 从一开始就使用 Node.js，并希望本书能成为您服务器端 JavaScript 之旅的绝佳第一步。在 Twitter 上联系他 [@craigbuckler](#) 或访问 [craigbuckler.com](#)。

## 前言

本书将帮助您在最短时间内上手 Node.js。一两天内，您应该掌握足够的知识来编写简单的应用程序。

## 前提条件

本书面向初次接触 Node.js 的 Web 开发人员。理想情况下，您应该了解 Web 开发概念和技术：

- Web 浏览器（客户端 HTML、CSS 和 JavaScript）
- Web 服务器（用于提供 Web 页面和 API 的代码）

如果您已经了解一些 JavaScript（或许来自编写客户端脚本），将会有所帮助。本书解释了与 Node.js 相关的某些 JavaScript 方面，但您不会在这里找到关于变量、循环、函数、对象等的深入探讨。

对命令行、Git 以及 VS Code 等代码编辑器有一定了解也会很有用。

## 使用约定

### 代码示例

本书中的代码使用等宽字体显示，如下所示：

```html
<h1>A Perfect Summer's Day</h1>
<p>It was a lovely day for a walk in the park.
The birds were singing and the kids were all back at school.</p>
```

某些代码行应输入在一行中，但由于页面限制，我们不得不将它们换行。➞ 表示仅出于格式目的存在的换行符，应予以忽略：

```
URL.open("https://www.sitepoint.com/responsive-web-design-real-user-testing/?responsive1");
```

您会注意到，本书贯穿始终使用了某些布局样式来表示不同类型的信息。请留意以下项目。

## 提示、注释和警告

> **喂，你！**
> 
> 提示提供有用的小指示。

> **咳，打扰了……**
> 
> 注释是与当前主题相关但并非关键的有用旁白。请将其视为额外的信息小贴士。

> **请务必始终……**
> 
> ……注意这些重要事项。

> **小心！**
> 
> 警告突出显示可能会在路上绊倒您的任何陷阱。

## 在哪里寻求帮助

PHP 和 MySQL 是不断变化的目标，因此当您读到本书时，这些技术中的某些细节可能已与本书描述的有所不同。幸运的是，SitePoint 拥有一个活跃的 PHP 开发者社区，随时准备在您遇到问题时提供帮助，我们还维护了一份本书已知勘误列表，您可以查阅以获取最新更新。

## SitePoint 论坛

SitePoint 论坛是讨论论坛，您可以在其中提出任何与 Web 开发相关的问题。当然，您也可以回答问题。讨论论坛网站的运作方式就是这样——有些人提问，有些人回答，大多数人两者都会做一点。分享您的知识有助于他人并增强社区。许多有趣且经验丰富的 Web 设计师和开发人员都在那里活跃。这是学习新知识、快速获得问题解答以及纯粹娱乐的好方法。

SitePoint 论坛为 PHP 和 MySQL 设有单独的论坛：

- PHP
- 数据库 & MySQL

## 代码存档

随着您阅读本书的进展，您会注意到多次提到 **代码存档**。这是一个 GitHub 仓库，包含本书中印刷的每一行示例源代码。如果您想偷懒（或避免腕管综合征），请放心下载存档。从显示 **分支** 的下拉列表中选择示例，然后选择 **克隆或下载**，您可以下载该示例的 .zip 文件。

或者，如果您熟悉 Git，可以克隆该仓库。

## 您的反馈

如果您无法通过论坛找到答案，或出于任何其他原因希望与我们联系，最好的写信地址是 books@sitepoint.com。我们设立了配备充足人员的电子邮件支持系统来跟踪您的询问，如果我们的支持团队成员无法回答您的问题，他们会直接将其转交给我们。改进建议以及您发现的任何错误通知尤其受欢迎。您也可以在本书的 GitHub 仓库中报告和讨论问题。

## 让我们开始

现在我已经自我介绍，给您一些一般性建议，并向您展示了在哪里寻求帮助，是时候开始了！您将首先设置开发环境，很快就能编写第一行代码。

## 第 1 章：什么是 Node.js

Node.js 是一个 JavaScript 运行时，这意味着它运行用 JavaScript 编写的程序。大多数开发人员使用它来创建命令行工具或 Web 服务器应用程序。

### 跳过？

这就是您需要了解的关于 Node.js 的全部内容。如果您急于开始编程，请跳转到第 2 章。话虽如此，稍后重温本章以了解 Node 的优势和核心功能也是值得的。

### JavaScript、JScript、ECMAScript、ES6、ES2015？

为了给初学者的学习增添更多困惑，JavaScript 有许多名称。它于 1994 年诞生时名为“Live Script”。Netscape 在与 Sun Microsystems 匆忙达成协议后将其重新命名为“JavaScript”，尽管它与 Java 或轻量级脚本几乎没有相似之处。Microsoft 不能使用该名称，因此它在 Internet Explorer 中变成了“JScript”。

2005 年，Mozilla（源自 Netscape）加入 ECMA International 并将该语言标准化为“ECMAScript”。1 到 3 版记录了 JavaScript 直到 1999 年的演变。第 4 版被放弃，但 ECMAScript 5 于 2009 年成为大多数浏览器支持的标准。

随后开始着手开发 ECMAScript 6——即“ES6”。最终规范于 2015 年获批，从而又有了一个名称：“ES2015”。新规范现在每年发布一次。

无论是否正确，本课程始终使用“JavaScript”一词。仅当特定版本（例如 ES9/ES2018）影响您需要使用的 Node.js 版本时，才会提及。

Node.js 最初由 Ryan Dahl 开发。他采用了 V8 JavaScript



源自 Google Chrome 浏览器的引擎，添加了一些 API，将其封装在事件循环中，并于 2009 年在 Linux 和 macOS 上作为开源产品推出。Windows 版于 2011 年发布。

Node 包管理器（npm）于 2010 年推出。它允许开发者在自己的项目中使用他人发布的代码模块。当时没有官方的 ECMAScript 模块标准，因此 Node.js 和 npm 采用了 CommonJS。

Node.js 的第一个（非测试版）版本于 2015 年发布，并承诺每六个月更新一次。

Node.js 并非第一个 JavaScript 运行时，但与其他选项（例如 Rhino 和 SpiderMonkey）不同，其人气呈指数级增长。即使是编写 PHP、Python、Ruby 或其他语言的人，也经常使用 Node.js 工具来补充他们的开发流程。

### 为什么要学习 Node.js？

JavaScript 是 GitHub 上使用最广泛的语言，并且在开发者中排名靠前。包括 Netflix、Uber、Trello、PayPal、LinkedIn、eBay、NASA 和 Medium 在内的公司都已采用 Node.js，大多数专业开发者都接触过 Node.js 工具。

下面，我们将探讨一些值得考虑使用 Node.js 的原因。

### 它是 JavaScript

JavaScript 用于数万亿个网页，在浏览器中拥有垄断地位。每个专业 Web 开发者都需要 JavaScript 知识来编程客户端应用程序。

服务器端语言更加多样。历史上，开发者可以选择 PHP、Ruby、Python、C#（ASP.NET）、Perl 或 Java，但这些语言具有不同的语法和概念。切换上下文可能比较困难，因此较大的项目团队通常分为前端开发者和后端开发者。

Node.js 允许具有前端 JavaScript 知识的开发者在后端发挥其技能。它不会让你一夜之间成为全栈开发者，但概念相似，并且在格式化 JSON、处理字符集、使用 WebSocket 等方面麻烦更少。

### JavaScript 替代方案

一些开发者更喜欢 TypeScript、PureScript、CoffeeScript、Reason 和 Dart 等语言，这些语言可以转译为 JavaScript 并在浏览器或 Node.js 中运行。最终，它仍然生成 JavaScript 代码。

### 它很快

大多数服务器端语言速度足够快，但很少能与 Node.js 的速度相媲美。V8 引擎速度快，并且发展迅速，背靠 Google 和 Chrome 的开发支持。Node.js 还具有非阻塞、事件驱动的 I/O。

让我们用更少的术语再过一遍。大多数语言使用同步阻塞执行。当你发出一条命令（例如从数据库获取信息）时，该命令会停止进一步处理，并在运行时进入下一条语句之前完成。为了确保多个用户可以同时访问，Apache 等 Web 服务器会为每个请求创建一个新的处理线程。这是一项昂贵的操作，Apache 的默认并发连接数限制为 150。繁忙的服务器可能会过载。

Node.js 代码（以及浏览器 JavaScript）在单个处理线程上运行。数据库查询等长时间运行的任务会异步处理，不会停止执行。任务在后台运行，Node.js 继续执行下一条命令。任务完成后，返回的数据会传递给回调函数。Node.js 程序可以有数百个正在进行的操作，这些操作在完成时随时结束，这意味着处理器可以空闲下来处理其他任务。

异步编程有挑战，但可以创建扩展性良好的快速 Node.js 应用程序。

### 它是实时的

WebSocket 和服务器发送事件等 Web 平台功能支持实时功能——例如即时数据更新、实时聊天、多人游戏等。在传统服务器端语言中，这些功能可能难以实现，通常需要第三方服务。Node.js 中的实时功能要容易得多。

### 它很轻量

Node.js 运行时体积小且跨平台。除了支持 Linux、macOS 和 Windows，还可用于嵌入式系统、树莓派，甚至 SpaceX 火箭。

### 它是模块化的

Node 提供了文档完善的最小标准库。它包含错误处理、文件系统访问、网络操作和日志记录的基本功能。

至于其他一切 …

### 它是可扩展的

Node.js 拥有世界上最大的包注册表，包含超过一百万个模块。你可以找到用于任务运行器、日志记录器、数据库连接器、图像处理器、代码编译器、Web 服务器、API 管理器，甚至客户端库的预写代码。

Node.js 自带 npm 命令行工具，使安装、更新和删除模块变得容易。你也可以使用它安装全局模块，以便 Node.js 脚本可以从系统上的任何位置作为命令运行。

### 它是开源的

Node.js 是一个开源项目。运行时可以免费使用，没有任何商业限制。大多数模块也是免费的，因为它们由社区提交，以造福其他开发者。

### 它无处不在

本课程专注于 Web 应用程序，但你可以使用 Node.js 创建无服务器函数、部署脚本、跨平台命令行工具，甚至 VS Code、Slack 和 Skype 等复杂的图形应用程序——所有这些都使用 Electron 框架。

作为 Web 开发者，你几乎肯定会遇到 Node.js，即使它不是你技术栈的核心部分。了解一点 Node.js 可能有助于你的项目和职业生涯。你将更好地了解现代 Web 应用程序可用的可能性。

### Deno 怎么样？

Node.js 是 Ryan Dahl 于 2009 年发布的基于 V8 的跨平台 JavaScript 运行时。

Deno 是 Ryan Dahl 于 2020 年发布的基于 V8 的跨平台 JavaScript 运行时。

Deno 在拥有十年回顾经验的基础上，解决了 Node.js 的一些缺陷和不一致之处。它直接支持无需编译器的 TypeScript，使用 ES6 模块而非 CommonJS，复制了许多浏览器 API（window、addEventListener、Fetch、Web Workers 等），并提供用于代码检查、测试和打包的内置工具。

Deno 很棒——但它很新，还未达到 Node 人气的一小部分。框架相似：如果你懂其中一个，切换到另一个很容易。

### 总结

在本章中，你了解到 Node.js 是一个流行的 JavaScript 运行时，特别适合 Web 开发。我已在本章的视频中对其进行了总结。第 2 章介绍了如何在你选择的平台上安装 Node.js。

### 测验

本课程的许多章节末尾都有一个简短的测验，以确保你已掌握概念。小心！有些问题旨在考验你，所以请确保你一直在专心！答案可以在书末的附录 A 中找到。

- 1. 什么是 Node.js？
  - a. 一个 JavaScript 运行时。
  - b. 用于创建命令行、GUI 和 Web 应用程序的工具。
  - c. 一个跨平台编程框架。
  - d. 以上都是。

- 2. JavaScript 与 Java 的关系是什么？
  - a. JavaScript 是 Java 的精简版。
  - b. JavaScript 是 Java 的跨平台版本。
  - c. JavaScript 是在 Web 浏览器中运行的 Java。
  - d. JavaScript 是一个营销名称。

- 3. 以下哪项不是 JavaScript 的另一个名称？
  - a. ECMAScript
  - b. TypeScript
  - c. JScript
  - d. ES2015

- 4. 以下哪项最能描述 Node.js 的非阻塞、事件驱动 I/O？
  - a. 在独立处理线程中运行的代码。
  - b. 同步运行的代码：下一条命令在当前命令完成后运行。
  - c. 异步运行的代码；下一条命令可能在当前命令完成之前运行。
  - d. 与其他进程并行运行的代码。

- 5. npm 是什么的缩写？
  - a. Node 包管理器
  - b. Node 程序维护
  - c. Node 解析方法
  - d. Node.js 完美手册





## 第 2 章：安装 Node.js

不先安装运行时，你的 Node.js 之旅走不远！你有三种主要选择：

- 在运行 Linux、macOS 或 Windows 的本地开发机器上安装 Node.js。

这是最简单的选择，也是入门的最佳方式——我们将在此采用此选项。

- 通过在 VMware、VirtualBox、Parallels 或 Hyper-V 等 Hypervisor 软件上运行的虚拟机（通常是 Linux）安装 Node.js。

这不会影响你的主操作系统，因此你可以无风险地进行实验。

Windows 用户还应考虑 Windows Subsystem for Linux 2 (WSL2)，它提供高度集成的 Linux 环境。请相应地遵循 Linux 说明（见下文“如何在 Linux（或 Windows WSL2）上安装 Node.js”部分）。

- 容器化软件，例如 Docker。

Docker 为应用程序提供一个称为 **容器** 的封装。你将在后续章节中使用 Docker 安装数据库等软件，但也可以以类似方式开发、调试和部署 Node.js 应用。

配置好的容器在每个操作系统上运行方式相同，因此在团队成员使用不同设备时非常理想。

Node.js 应用可跨平台运行，但文件系统和受支持的软件存在差异。Web 应用通常部署到 Linux 服务器，因此在 Linux 操作系统、虚拟机或 Docker 容器上开发有助于避免兼容性问题。

### Node 版本管理器

Node 版本管理器 (nvm) 是一款工具，允许在同一 Linux、macOS 或 Windows WSL 系统上安装多个 Node.js 版本。如果你正在使用不同 Node.js 版本的两个或多个项目，这会很实用。

### 选择 Node.js 版本

除非你在支持有特定要求的旧版应用程序，否则请安装最新版本的 Node.js。

偶数版本的 Node.js——例如 16、18 和 20——侧重于稳定性和安全性，并提供长期支持 (LTS)。更新至少提供两年，因此我推荐用于正式生产服务器。你应在开发机器上安装相同的版本。

奇数版本——例如 15、17 和 19——正在积极开发中，可能包含实验性功能。如果你在学习、实验或频繁升级，它们适合用于开发。

本课程的示例代码使用 Node.js 16 开发。不过，Node.js 通常具有良好的向后兼容性，用框架早期版本编写的应用程序通常可以在后续版本中运行。

### 如何在 Linux（或 Windows WSL2）上安装 Node.js

在浏览器中打开 nodejs.org 主页，你将被引导下载适合你操作系统的安装包。不过，最实用的方法是使用操作系统内置的包管理器。NodeSource 提供 Ubuntu 和 Debian 二进制文件，以版本 16.x 为例，你可以从 Ubuntu bash 终端这样安装 Node.js：

```
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt-get install -y nodejs
```

通过在终端中运行以下命令查看版本号，验证 Node.js 和 npm 是否已正确安装：

```
node -v
npm -v
```

![](img/d4731c5479f6bfd1ada49d65047b9e4c_16_0.png)

### 在 Linux 上配置 npm 全局权限

Node 包管理器命令行工具随 Node.js 一起提供，可轻松安装、更新和删除模块。在可行的情况下，Node.js 应用可以全局安装并从任何位置运行——例如用于优化客户端 JavaScript 的 Rollup 打包器：

```
npm install rollup --global
```

此命令会导致 EACCES 权限错误，因为你不是以超级用户身份运行或未使用 sudo。不过，sudo 会授予全局脚本无限权限。我宁愿不以这种方式运行自己的代码，更不用说别人的代码了！

更好的选择是将默认 npm 目录更改为你拥有的目录。为全局模块创建一个新目录，然后配置 npm，如下所示：

```
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
```

然后，使用 nano 等编辑器打开 ~/.bashrc 或 ~/.profile：

```
nano ~/.bashrc
```

接下来，将以下行添加到文件末尾：

```
export NPM_GLOBAL="$HOME/.npm-global"
export PATH="$NPM_GLOBAL/bin:$PATH"
```

重启 Bash 终端，或使用 source ~/.bashrc 手动更新系统。

现在你可以在不使用 sudo 的情况下安装全局模块——包括对 npm 本身的更新：

```
npm install npm -g
```

### 如何在 macOS 上安装 Node.js

在浏览器中打开 nodejs.org 主页，你将被引导下载适用于 macOS 的 Node.js .pkg 安装程序。启动文件，同意条款，然后继续安装。

通过在终端中运行以下命令查看版本号，验证 Node.js 和 npm 是否已正确安装：

```
node -v
npm -v
```

### 如何在 Windows 上安装 Node.js

有三种方式可以在 Windows 上安装 Node.js：

- 在 Windows 上直接安装
- 在 WSL2 中安装的 Linux 发行版上（参阅上文“如何在 Linux（或 Windows WSL2）上安装 Node.js”部分）
- 同时在 Windows 和 Linux 上安装！

要在 Windows 上安装，请在浏览器中打开 nodejs.org 主页，你将被引导下载 Node.js .msi 安装程序。启动文件，同意条款，然后继续安装。

通过在终端中运行以下命令查看版本号，验证 Node.js 和 npm 是否已正确安装：

```
node -v
npm -v
```

### 如何在其他设备上安装 Node.js

如果你使用的是其他设备，很可能在某个地方找到 Node.js 发行版。它可能不在标准的 nodejs.org 网站上，因此可以尝试搜索“在 [my-device's-name] 上安装 Node.js”。

例如，搜索“在 Raspberry Pi 上安装 Node.js”会提供许多针对不同硬件版本安装 Node.js 的资源。

### 在 Node.js REPL 中运行 JavaScript 命令

Node.js 提供读取-求值-打印循环 (REPL) 语言环境。如果你曾经打开过浏览器的开发者工具控制台，这会很熟悉，并且对于测试代码片段很有用。

在终端中输入 node 启动 REPL。你将看到类似这样的提示符：

```
Welcome to Node.js v16.12.0.
Type ".help" for more information.
>
```

在 > 提示符处输入 JavaScript 命令或表达式。例如：

```
> const myname = 'World';
```

（将“World”替换为带引号的你自己的名字。）

你会看到返回 undefined，因为该表达式没有输出任何内容。现在输入以下内容，以查看“Hello World”（或你使用的任何名称）：

```
> console.log('Hello ${ myname }');
```

同样会显示 undefined，因为 console.log() 输出字符串且不返回值。

你可以输入任何 JavaScript 表达式。不需要将其包装在 console.log() 中。例如：

```
$ node
Welcome to Node.js v16.12.0.
Type ".help" for more information.
> 2+2
4
> const myname = 'World'
undefined
> `Hello ${ myname }`
'Hello World'
>
```

最后，按 Ctrl + D 退出 REPL 控制台。

你不太可能每天使用 REPL 环境，但在将表达式添加到脚本之前，它对于评估简单表达式很有用。

### 总结

在本章中，你学习了如何在各种设备上安装 Node.js 并在 REPL 控制台中运行 JavaScript 命令。我已在本章的视频中总结了这些内容。在下一章中，你将编写第一个由 JavaScript 驱动的控制台和 Web 应用程序。

### 测验

- Node.js 版本可用于：
  - a. 大多数 Linux 发行版
  - b. macOS
  - c. Microsoft Windows
  - d. 以上全部

- nvm 用于什么？
  - a. 它是标准 npm 的替代品。
  - b. 它可以在一台设备上安装和管理不同版本的 Node.js。
  - c. 它是一个模块搜索系统。
  - d. 它是专为 JavaScript 应用程序设计的文本编辑器。

- REPL 是什么的缩写？
  - a. 读取-求值-打印循环
  - b. 读取-执行-打印循环
  - c. 运行-求值-打印循环
  - d. 读取-执行-主循环




## 第 3 章：你的第一个 Node.js 应用程序

在本章中，你将编写、运行和调试你的第一个 Node.js 程序。为了保持简单，这些程序不会使用任何第三方模块或 npm。它们是自包含的脚本，使用 Node.js 提供的标准库。

### 你的第一个控制台应用

命令行控制台应用程序可用于自动化任务、格式化数据、操作文件，或任何其他最好由计算机处理的繁琐工作。

为你的项目创建一个目录，例如 console：

```
mkdir console
cd console
```

然后添加一个名为 hello.js 的文件，内容如下：

```
#!/usr/bin/env node
// output message
console.log('Hello World!');
```

保存并从命令行运行它：

```
node hello.js
```

现在你应该能看到 Hello World!。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_22_0.png)

### 什么？

hello.js 的第一行——#!/usr/bin/env node——被称为 **shebang** 或 **hashbang**。它完全是可选的，在运行 node hello.js 时会被忽略，因为你是将脚本传递给 Node.js 运行时来执行代码。

不过，在 Linux 和 macOS 中 shebang 很有用，因为它指定了要使用的运行时——在这里是 node。你可以单独使用 ./hello.js 来运行脚本，但在这样做之前，你必须在终端中输入以下操作系统命令以允许直接执行：

```
chmod +x ./hello.js
```

之后，你可以从命令行使用以下命令运行脚本：

```
./hello.js
```

操作系统会分析 shebang 并使用 Node.js 运行代码。不需要输入完整的 node hello.js 命令，尽管这样做仍然有效。

这超出了 Node.js 的范围，我们不会再使用它，因为 npm 提供了一些跨平台选项。如果你需要，它就在那里。

为了使脚本更有用，你可以在命令行上传递一个名称。

标准库中的 process.argv 属性返回一个包含命令行参数的数组：

- 第一个（元素 0）是 node 命令本身
- 第二个（元素 1）是你正在运行的脚本（hello.js）
- 第三个（元素 2）是传递的第一个参数

编辑你的 hello.js 脚本以提取第二个参数并在 console.log() 语句中输出它：

```
#!/usr/bin/env node
// fetch name from command or fallback
const nameArg = (process.argv[2] || 'world');
// output message
console.log(`Hello ${ nameArg }!`);
```

保存此文件，然后运行 node hello.js Craig 以查看 Hello Craig!。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_23_0.png)

如果你省略参数（node hello.js），应用程序会回退到 Hello world。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_24_0.png)

回退文本“world”有点无聊，因此你可以从操作系统的环境变量中获取用户的名称。process.env 属性返回一个包含环境变量名称/值对的对象。尝试在 REPL 中输入 process.env。（有关更多信息，请参见第 2 章中的“在 Node.js REPL 中运行 JavaScript 命令”部分。）

Linux 和 macOS 设备定义 USER 变量，而 Windows 设置 USERNAME。在声明 nameArg 时检查两者，以确保你的脚本是跨平台的：

```
// fetch name from command argument, environment, or fallback
const nameArg = capitalize(process.argv[2] || process.env.USER ||
process.env.USERNAME ||
'world');

// output message
console.log(`Hello ${ nameArg }!`);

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

使用以下命令运行脚本：

```
node hello.js "from my node.js script"
```

现在你将看到 Hello From My Node.js Script!。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_25_0.png)

你可以在此处查看此操作的视频演示。

### 你的第一个 Web 服务器应用

Web 应用程序需要 Web 服务器在浏览器请求时返回 HTML 网页。浏览器随后可能会请求其他资源，例如 CSS 样式表、客户端 JavaScript、图像和 Ajax 驱动的 API。

通常会使用 Apache 和 NGINX 等专用 Web 服务器来完成此任务。如果 Apache 收到对 PHP 文件的请求，它会将内容传递给 PHP 解释器，由其运行代码。Apache 接收生成的输出并将其返回到用户的浏览器。PHP 开发人员通常会访问 Apache 服务器变量或调整权限以增强其代码。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_26_0.png)

Node.js 采用了不同的方法：你的 JavaScript 应用程序本身就是一个 Web 服务器。这听起来编码可能很复杂，但 HTTP 和 HTTPS 标准库为你完成了大部分工作。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_27_0.png)

为你的项目创建一个目录，例如 server：

```
mkdir server
cd server
```

然后添加一个名为 webhello.js 的文件，内容如下：

```
#!/usr/bin/env node

const
port = (process.argv[2] || process.env.PORT || 3000),
http = require('http');

http.createServer((req, res) => {
	console.log(req.url);

	res.statusCode = 200;
	res.setHeader('Content-Type', 'text/html');
	res.end('<p>Hello World!</p>');
}).listen(port);
console.log('Server running at http://localhost:${ port }');
```

使用 node webhello.js 运行它，你将看到 Server running at http://localhost:3000/ 或类似内容。在 Web 浏览器中打开该地址以查看带有“Hello World!”段落的网页。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_28_0.png)

代码执行以下操作：

- 它为服务器的端口定义一个变量。这可以通过命令行传递、PORT 环境变量，或者回退到 3000。
- 它使用 HTTP createServer 库创建一个在该端口上监听的 Web 服务器。当其回调函数接收到请求时，它可以检查 req 对象中的详细信息，并使用 res 对象返回响应。

这是一个简单的示例，服务器无论 URL 如何都返回相同的“Hello World!”响应。尝试访问 http://localhost:3000/、http://localhost:3000/abc/ 或 http://localhost:3000/abc/123/：每个页面都相同。

### 端口 3000？

Web 服务器在端口 80 上监听 HTTP 请求，在端口 443 上监听 HTTPS 请求。你可以设置不同的端口，但必须在 URL 中指定它。

使用标准端口有缺点：

- 它们可能正被其他软件使用，例如其他 Web 服务器或 Skype。
- 除非由超级用户启动，否则 Linux 和 macOS 会阻止应用程序监听低于 1000 的端口。这会授予你的脚本无限权限，它可以做任何事情，例如擦除你的操作系统或将密码发布到 Twitter。请记住，你正在运行自己的代码以及 Node.js 内部和任何已安装模块中的隐藏代码。

在较高端口上使用标准权限运行 Web 应用程序更安全。实际生产服务器可以使用 NGINX 等 Web 服务器将请求转发到 Node.js。

让我们改进应用程序，以向 URL 中传递的字符串说“hello”。URL 可在 req.url 中获得，因此你可以像以前一样去除任何非单词字符并大写。将脚本更新为此：

```
#!/usr/bin/env node

const
port = (process.argv[2] || process.env.PORT || 3000),
http = require('http');

http.createServer((req, res) => {
console.log(req.url);
const nameArg = capitalize( req.url.replace(/[\^\w.,-]/g, ' ')
.replace(/\s+/g, ' ').trim() || 'world' );
res.statusCode = 200;
res.setHeader('Content-Type', 'text/html');
res.end(`<p>Hello ${ nameArg }!</p>`);
}).listen(port);

console.log(`Server running at http://localhost:${ port }/`);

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

现在在浏览器中打开 http://localhost:3000/from/Node.js。你很可能会看到“Hello World!”，因为你之前的应用程序实例仍在运行！

切换到终端并按 Ctrl | Cmd + C 停止应用程序。使用 node webhello.js 重新启动它，返回浏览器并刷新页面以查看“Hello From Node.js！”




![](img/d4731c5479f6bfd1ada49d65047b9e4c_31_0.png)

尝试不同的 URL 路径并分析 nameArg 声明以了解其工作原理。

尝试几个 URL 后，切换回 Node.js 终端。它正在记录每个请求，你会看到类似这样的内容：

```
$ node webhello.js
Server running at http://localhost:3000/
/from/Node.js
/favicon.ico
/craig
/favicon.ico
```

那些意外的 /favicon.ico 请求是什么？你将在下一章进一步调试和调查。

### 使用 Nodemon 重启 Node.js 应用程序

每次更改后都必须重新启动正在运行的 Node.js 应用程序。按 ctrl | Cmd + c 然后重新启动很快就会变得令人厌烦。

[Nodemon](https://nodemon.io/) 是一个实用工具，用于监视源文件的更改并自动重启应用程序。使用 npm 全局安装它：

```
npm install -g nodemon
```

现在可以使用 nodemon 代替 node 来启动任何 Node.js 应用程序。例如：

```
nodemon webhello.js
```

（您可以像以前一样传递任何参数。）

保存代码更改后，Nodemon 会重启应用程序，你会在终端中看到一条日志条目：

```
[nodemon] restarting due to changes...
[nodemon] starting `node webhello.js`
```

如果不起作用，尝试使用 --legacy-watch / -L 参数运行 nodemon：

```
nodemon -L webhello.js
```

有关更多选项，请参阅 [Nodemon 文档](https://github.com/remy/nodemon)。

### 从 Windows PowerShell 执行脚本

默认情况下，Windows PowerShell 不允许执行第三方脚本（例如 nodemon）。在 PowerShell 窗口中输入此命令以允许脚本执行：

```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

您可以在此处查看 Web 应用程序运行的视频演示。

### Web 应用程序注意事项

#### 前方复杂

本节涵盖一些高级主题。如果现在还不明白，请不要担心。我们稍后会再次回顾这些信息。

令人惊讶的是，这个轻量级脚本实现了一个功能齐全的 Web 服务器。该应用程序始终运行，并且无论用户数量多少，都可以保留其自身状态。例如，它可以在启动时建立一次数据库连接，然后在每个请求中重用该同一连接。
Apache/PHP 环境通常是无状态的，因此每个页面请求在运行查询之前都必须加载配置参数并连接到数据库。

但是，Node.js 应用程序在单个处理线程上运行：

- 如果您的应用程序失败，它对所有人都会失败，除非您有适当的监控，否则不会重新启动。PM2 和 forever 等选项可以提供帮助。
- 如果单个用户触发一个需要十秒才能完成的长时间运行的 JavaScript 函数，那么当时访问的每个用户都将至少等待十秒才能收到响应。异步代码可以解决这个问题，但理解这些概念需要时间。
- 扩展应用程序可能很困难。向 Apache/PHP 服务器添加更多 RAM 或 CPU 将改善响应时间。即使该 CPU 还有 15 个可用，Node.js 仍然在单个 CPU 核心上运行。集群、PM2 和 Docker 容器等解决方案可以通过启动同一应用程序的多个实例来提供帮助。

此外，Node.js Web 服务器在提供图像、样式表和客户端 JavaScript 等静态文件方面效率不高。生产站点通常使用前端 NGINX Web 服务器来提供静态文件，或在适当的时候将请求导向 Node.js 应用程序。这被称为反向代理，它具有以下优点：

- 静态资产在没有任何 Node.js 交互的情况下提供。这避免了不必要的处理并提高了性能。
- HTTPS 证书等设置可以由 NGINX 而不是 Node.js 处理。当同一 Node.js 应用程序运行多个实例时，这尤其实用。
- Node.js 应用程序可以在 1000 以上的端口上运行，因此不需要提升的超级用户权限。

### 编写无状态应用程序

假设您的单个 Node.js 应用程序在名为 userCount 的单个全局变量中记录了登录用户的数量。

如果您想通过启动同一应用程序的两个或多个实例（也许在其他服务器上）来提高性能，会发生什么情况？任何实例都可以处理用户登录。userCount 值在每个运行的应用程序实例上都会不同——而且是错误的。

在开发期间，您通常会在单个运行实例上工作。但是，我建议您使其无状态，以确保其可扩展且更具弹性。始终假设：

- 多个实例可能在任何地方运行，可能在不同的端口或服务器上
- 实例可以随时启动或停止
- 前端 Web 服务器会将单个用户的请求导向任何实例——无论之前的请求由哪个实例处理

本质上，避免在变量或本地文件中存储可能因实例而异的应用程序或用户状态。使用数据库来保留状态，以便应用程序的每个实例都可以同步。

### 总结

在本章中，您学习了如何仅使用 Node.js 库编写简单的控制台和 Web 服务器应用程序。您还了解到 nodemon 可以在更新代码后自动重启您的应用程序。

在下一章中，您将发现调试和修复 Node.js 代码中问题的选项。

### 测验

1. 以下哪项陈述是正确的：

- a. Node.js 只能运行 Web 应用程序。
- b. Node.js Web 应用程序需要 NGINX 等 Web 服务器软件才能运行。
- c. Node.js Web 应用程序不需要 Web 服务器软件，但 NGINX 或类似软件在生产站点上可能有益。
- d. Node.js 不适合运行生产 Web 应用程序。

2. 修改 Node.js 应用程序后需要哪些步骤？

- a. 使用 nodemon 等工具监视更改并重启应用程序。
- b. 如果它已经在运行，请使用 ctrl | Cmd + c 停止应用程序并重新启动它。
- c. 关闭终端，打开一个新终端，然后再次启动应用程序。
- d. 以上任选其一。

3. 哪个 Node.js 对象属性返回命令行参数？

- a. process.arg
- b. process.argv
- c. process.argument
- d. process.env

4. 哪个 Node.js 对象属性返回环境变量？

- a. process.env
- b. process.envv
- c. process.environment
- d. process.arg

5. 您可以启动同一 Node.js 应用程序的多个实例来提高弹性和性能吗？

- 不可以。一次只能启动一个 Node.js 应用程序实例。
- 可以，但每个实例必须在单独的真实或虚拟服务器上。
- 可以，但 Docker 等容器化软件是必不可少的。
- 可以，但应用程序应该是无状态的，并通过负载均衡器或 Web 服务器接收请求。

## 第 4 章：如何调试 Node.js 脚本

教程通常在最后几章描述调试。如果您在编码之旅的开始就遇到问题——您一定会遇到——这会令人沮丧。软件开发很复杂。

如果您运气好，您的代码会伴随明显的错误消息而崩溃。如果您运气不好，您的应用程序会照常运行但不会生成您期望的结果。如果您非常不幸，一切都会正常工作，直到第一个到达的用户发现一个灾难性的、擦除磁盘的 bug。

**跳过前面？**

这是一个描述多种调试选项的长章节。如果您想立即开始，可以跳到“练习：调试 webhello.js”部分（接近章节末尾）。话虽说，现在学习一点知识以后可能会节省数小时的努力！

### 什么是调试？

**调试**是修复软件缺陷的黑色艺术。修复 bug 通常很容易；更正一个字符或添加一行代码就能解决问题。*找到*那个 bug 是另一回事，开发人员可能会花费许多令人沮丧的小时来定位问题的根源。幸运的是，Node.js 有一些很棒的工具来帮助追踪问题。

### 如何避免 bug

在测试应用程序之前，您通常可以预防 bug。让我们看看一些方法。





### 使用优秀的代码编辑器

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

### 使用代码检查工具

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

### 使用源代码控制

诸如 Git 之类的源代码控制系统可以帮助保护你的代码并管理修订版本。现在更容易发现在哪里、何时引入了 bug，以及谁应该承担责任！GitHub 和 Bitbucket 等在线代码仓库提供免费空间和管理工具。

### 采用问题跟踪系统

如果无人知晓，bug 还算存在吗？问题跟踪系统用于报告 bug、查找重复项、记录复现步骤、确定严重程度、计算优先级、分配开发者、记录讨论以及跟踪修复进度。

在线源代码仓库通常提供基本的问题跟踪功能，但对于较大的团队和项目，Jira、FogBugz 或 Bugzilla 等专用解决方案可能更合适。

### 采用测试驱动开发

**测试驱动开发**（TDD）是一种开发流程，鼓励开发者在编写函数 *之前* 先编写用于测试函数操作的代码——例如，当函数 *Y* 接收输入 *Z* 时，是否返回 *X*？

在开发代码时运行测试，以证明生成的函数按预期工作。随着进一步的更改，可以重新运行相同的测试以发现问题。*当然，你的测试也可能有 bug！*

更多资源：

- 维基百科上的 TDD 概述
- “什么是测试驱动开发”
- “在 Node.js 中掌握测试驱动开发”

### Node.js 调试环境变量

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

### Node.js 调试命令行选项

启动应用程序时，可以将各种命令行选项传递给 node 或 nodemon 运行时。最有用的选项之一是 --trace-warnings，当 promise 未按预期解决或拒绝时，它会输出堆栈跟踪：

```
node --trace-warnings index.js
```

其他选项包括：

- --enable-source-maps：使用 TypeScript 等转译器时启用源映射
- --throw-deprecation：使用弃用功能时抛出错误
- --inspect：激活 V8 检查器（参见下文的“Node.js V8 Inspector”部分）

### 控制台调试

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

### Node.js util.debuglog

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

### 使用日志模块进行调试

如果你需要更高级的选项来处理消息级别、详细程度、排序、文件输出、性能分析、报告等，则可以使用第三方日志模块。常用解决方案包括：

- cabin
- loglevel
- morgan（Express 中间件）
- pino
- signale
- storyboard
- tracer
- winston





### Node.js V8 检查器

以下各部分使用上一章开发的 webhello.js 脚本来说明调试概念。

Node.js 是围绕 V8 JavaScript 引擎的封装。V8 包含其自身的检查器和调试客户端。使用 inspect 参数启动应用程序（不要与 `--inspect` 标志混淆——该标志将在下面的“使用 Chrome 调试 Node.js 应用”部分中介绍）：

```
node inspect webhello.js
```

调试器在第一行暂停并显示调试提示符：

```
$ node inspect webhello.js
< Debugger listening on ws://127.0.0.1:9229/8bf7669c-b3b4-43e6-9f96-3b40abbcc479
< For help, see: https://nodejs.org/en/docs/inspector
< 
< connecting to 127.0.0.1:9229 ... ok
< Debugger attached.
< 
Break on start in webhello.js:4
2
3 const
> 4 port = (process.argv[2] || process.env.PORT || 3000),
5 http = require('http');
6
```

输入 help 查看命令列表。您可以使用以下选项逐步执行应用程序：

- cont 或 c：继续执行
- next 或 n：运行下一条命令
- step 或 s：进入正在调用的函数
- out 或 o：退出函数并返回到调用命令
- pause：暂停运行中的代码

其他选项包括：

- 使用 `watch('myvar')` 监视变量值
- 使用 `setBreakpoint()/sb()` 命令设置断点（尽管在代码中插入 `debugger;` 语句更简单）
- 重启脚本
- `.exit` 调试器（初始的 `.` 是必需的）

如果这听起来非常笨拙，那确实如此。只有在别无选择或你自虐倾向时才使用内置调试客户端。

### 使用 Chrome 调试 Node.js 应用

使用 `--inspect` 标志启动 Node.js V8 检查器：

```
node --inspect webhello.js
```

（如果需要，可以使用 nodemon 代替 node 运行。）

这将启动调试器，在 127.0.0.1:9229 上监听，任何本地调试客户端都可以连接到它：

```
Debugger listening on ws://127.0.0.1:9229/20ac75ae-90c5-4db6-af6b-d9d74592572f
```

如果在另一台设备或 Docker 容器上运行 Node.js 应用程序，请确保端口 9229 可访问，并使用以下命令授予远程访问权限：

```
node --inspect=0.0.0.0:9229 webhello.js
```

或者，使用 `--inspect-brk` 停止处理第一条语句，以便您可以逐行执行应用程序。

打开 Chrome 浏览器，在地址栏中输入 `chrome://inspect`。

#### 设备

- 发现 USB 设备
- 端口转发...
- 发现网络目标
- 配置...
- 为 Node 打开专用 DevTools

#### 远程目标 #LOCALHOST

目标 (v16.12.0) 跟踪

webhello.js file:///mnt/d/projects/course-ultimatenode1/code/ch03/server/webhello.js inspect

### 不使用 Chrome？

Chromium、Edge、Opera、Vivaldi 和 Brave 都与 Chrome 具有相同的调试器。`chrome://inspect` 地址应以相同方式工作。

#### 远程目标

如果 Node.js 应用程序未显示为 **远程目标**，请确保已勾选 **发现网络目标**，然后单击 **配置** 以添加运行应用程序的设备的 IP 地址和端口。

单击目标的 **检查** 链接以启动开发者工具。任何使用过浏览器开发者工具的人都会立即感到熟悉。

在 **源代码** 窗格中，单击 **+ 添加文件夹到工作区**，选择 Node.js 文件所在位置，然后点击 **同意**。在左侧窗格中打开 webhello.js，或按 `Ctrl | Cmd + P`。

```javascript
#!/usr/bin/env node

const
port = (process.env.PORT || process.env.PORT || 3000),
http = require('http');

http.createServer((req, res) => {
    const msg = url.parse(req.url, true).query.msg.replace(/[^a-zA-Z ]/g, "").replace(/[^a-zA-Z ]/g, "").trim() || "world";
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/html');
    res.end(`<h1>${capitalize(msg)}</h1>`);
}).listen(port);

console.log('Server running at http://localhost:${port}/');

// Capitalize the first letter of all words
function capitalize(str) {
    return str
    .split(' ')
    .map((word) =>
    word.charAt(0).toUpperCase() + word.slice(1))
    .join(' ');
}
```

单击任意行号以设置由蓝色标记表示的断点。**断点**指定调试器应暂停处理的位置，以便您可以检查程序的状态。您可以定义任意数量的断点。

### debugger 语句

当使用 V8 检查器运行时，处理也会在代码中的任何 `debugger` 语句处停止。在共享代码或跨多个设备调试时这可能很实用，尽管您可能希望在将代码提交到源代码控制或在实时服务器上发布之前删除这些命令。

在浏览器中刷新/打开 http://localhost:3000/，当达到该断点时，代码执行将停止。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_50_0.png)

右侧面板包括：

- 监视窗格，允许您通过单击 + 图标并输入变量名称来监视变量
- 断点窗格，显示所有断点的列表并允许启用或禁用它们
- 作用域窗格，显示所有可用局部变量和全局变量的状态
- 调用堆栈窗格，显示为到达此点而调用的函数

“在断点处暂停”消息上方的图标行如下图所示。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_51_0.png)

这些选项执行以下操作（从左到右）：

1. 恢复执行：继续处理直到下一个断点
2. 逐过：执行下一条命令但停留在当前函数内；不跳入它调用的任何函数
3. 进入：执行下一条命令并跳入它调用的任何函数
4. 退出：继续处理直到函数结束并返回到调用命令
5. 步进：类似于进入，但不会跳入异步函数
6. 禁用所有断点
7. 异常时暂停：每当发生错误时停止处理

您可以在此处找到使用 Chrome 进行调试的视频演示。

### 使用 VS Code 调试 Node.js 应用

在本地系统上运行 Node.js 应用程序时，VS Code 中的 Node.js 调试无需配置。打开起始文件（此处使用 webhello.js），激活“运行和调试”窗格，单击“运行和调试 Node.js”按钮，然后选择 Node.js 环境。

```javascript
#!/usr/bin/env node

const
    port = (process.argv[2] || process.env.PORT || 3000),
    http = require('http');

http.createServer((req, res) => {

    console.log(req.url);
    const nameUrl = capitalize(req.url.replace(/^\/+/, '').replace(/%20/g, ' ').trim() || 'world');

    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/html');
    res.end(`<h1>Hello ${nameUrl}</h1>`);

}).listen(port);

console.log('Server running at http://localhost:${port}/');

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

调试屏幕与 DevTools 屏幕类似，带有 **变量**、**监视**、**调用堆栈**、**已加载脚本** 和 **断点** 列表。通过单击行号旁边的左侧边栏设置断点。将出现一个红点图标。在浏览器中刷新 [http://localhost:3000/](http://localhost:3000/)，执行将在断点行停止，以便您可以检查程序状态。

#### webhello.js

```
const http = require('http');
const port = (process.argv[2] || process.env.PORT || 3000);
http.createServer((req, res) => {
    console.log(req.url);
    const nameUrl = capitalize(req.url.replace(/^\/+/, '').replace(/%20/g, ' ').trim() || 'world');
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/html');
    res.end(`<p>Hello ${nameUrl}</p>`);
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

Symbol(headers): [Object: null prototype] {
Symbol(kOutHeaders): null
Symbol(trailers): null
Symbol(trailerCount): 0
Symbol(requestTimeout): undefined
Symbol(sockets): Map {}
Symbol(_headers): [Object: null prototype] {
  upgrade: false
  url: '/favicon.ico'
}
Symbol(kHandle): null
Symbol(kNeedDrain): false
Symbol(corked): 0
Symbol(kOutHeaders): [Object: null prototype] {
  'content-type': 'text/html'
}
req: ServerResponse {events...}
this: undefined

- 启动程序
- webhello.js [82]

```
C:\Program Files\nodejs\node.exe .\WebHello.js
Server running at http://localhost:8080/
/favicon.ico
```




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

### 高级调试配置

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

### 其他 Node.js 调试工具

[Node.js 调试指南](https://code.visualstudio.com/docs/nodejs/nodejs-debugging) 为包括 Visual Studio、JetBrains、WebStorm、Gitpod 和 Eclipse 在内的其他 IDE 和编辑器提供了建议。Atom 也有一个 node-debug 扩展。

[ndb](https://github.com/google/ndb) 提供了改进的调试体验，具有附加到子进程和脚本黑盒化等强大功能，因此仅显示特定文件夹中的代码。

[IBM Node.js 报告工具包](https://github.com/IBM/node-report) 通过分析 node 使用 `--experimental-report` 选项运行时输出的数据来工作。

最后，[LogRocket](https://logrocket.com) 和 [Sentry.io](https://sentry.io) 等商业服务可与客户端和服务器上的实时 Web 应用程序集成，以记录真实用户遇到的错误。

### 练习：调试 webhello.js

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

### 总结

本章介绍了调试 Node.js 应用程序的选项。使用任何能让你高效的工具，但我通常使用控制台日志进行快速粗糙的 bug 排查，在事情变得复杂时使用 VS Code。

在下一章中，你将开始使用 npm 和第三方模块编写更复杂的 Node.js 代码。

### 调试术语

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

### Quiz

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



Express 可以升级到兼容版本，如 4.17.2 或 4.18.0，但不能升级到 5.0.0)。

```
{
"name": "express",
"version": "1.0.0",
"description": "Example Express app",
"type": "module",
"main": "index.js",
"scripts": {
"test": "echo \"Error: no test specified\" && exit 1"
},
"author": "Craig Buckler",
"license": "MIT",
"dependencies": {
"express": "^4.17.1"
}
}
```

您还会发现以下内容：

- 用于 npm 内部使用的新 package-lock.json 文件，列出了所有已安装的模块
- 新的 node_modules 文件夹，包含 Express 模块及其所有子模块代码（约 2MB 的文件）

### 运行时依赖和开发依赖

像 Express 这样的模块是应用程序运行所必需的。它是一个 **依赖项**。

您还可以安装 **开发依赖项**，这些通常是仅在开发 PC 上所需的构建工具。示例包括 JavaScript 打包工具（如 Rollup）、CSS 预处理器（如 Sass）和实时重载系统（如 Browsersync）。

npm 默认将模块视为运行时依赖，除非在安装时添加 --save-dev 开关。例如：

```
npm install browser-sync --save-dev
```

这会安装 Browsersync，但在 package.json 的 "devDependencies" 对象中引用它。在生产服务器上运行 npm install 且 NODE_ENV 环境变量设置为 production 时，不会安装 Browsersync。

依赖项与开发依赖项之间的区别并不总是明确的。例如，您可以在生产服务器上运行 Rollup 来创建缩小的 JavaScript 文件。

### 创建 Express 入口脚本

您现在可以编写使用 Express 创建 Web 应用程序的代码。在项目目录中添加一个新的 index.js 文件，包含以下代码：

```
// Express application
import express from 'express';

// configuration
const
cfg = {
  port: process.env.PORT || 3000
};

// Express initiation
const app = express();

// home page route
app.get('/', (req, res) => {
  res.send('Hello World!');
});

// start server
app.listen(cfg.port, () => {
  console.log(`Example app listening at http://localhost:${
  cfg.port }`);
});
```

为了使启动此应用程序更加容易，请编辑 package.json 并将 "scripts" 对象更改为：

```
"scripts": {
  "start": "nodemon index.js"
},
```

如果您未安装 nodemon，可以使用 npm install nodemon -g 全局安装。如果您更愿意直接使用 node，请将 "node index.js" 用作 "start" 脚本（但每次想要测试更改时都需要停止并重新启动应用程序）。

使用 npm start 启动应用程序，然后在浏览器中访问 http://localhost:3000。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_72_0.png)

该脚本导入 express 模块并创建名为 app 的实例。

定义了一个单一路由函数来处理根路径 / 的 HTTP GET 请求：

```
// home page route
app.get('/', (req, res) => {
  res.send('Hello World!');
});
```

### 什么是路由？

**路由**决定 Express 在收到特定 URL（例如 / 或 /another/path/）的请求时执行哪些函数。

最终，一个函数将返回 HTTP 响应并终止后续处理。因此，路由函数的顺序至关重要：如果先前的函数已完成请求，则后续函数不会运行。

路由函数会接收以下两个对象：

- Express HTTP 请求对象 (req)，包含有关浏览器请求的详细信息。
- Express HTTP 响应对象 (res)，提供用于向浏览器返回响应的方法。它会发送 “Hello, World!” 文本。

尝试在 / 处理程序下方添加另一个路由函数，以处理 /hello/ 的 HTTP GET 请求：

```
// another route
app.get('/hello/', (req, res) => {
  res.send('Hello again!');
});
```

应用程序重新启动后，在浏览器中打开 http://localhost:3000/hello/ 以查看 “Hello again!” 消息。

未定义其他 URL 路由。在浏览器中输入不同的 URL 路径（例如 http://localhost:3000/abc）将返回 Cannot GET /abc。路由是 Express 的核心部分，该框架提供用于解析和响应不同 URL 的选项。

脚本末尾有一个 app.listen() 调用，用于启动 Express 服务器并在定义的端口上监听。

请参阅课程代码/ch05/express01 目录及相关视频，以运行迄今创建的代码。

### 应该切换到 HTTPS 吗？

*可能不应该。*

本课程中的所有 Node.js 示例默认响应端口 3000 上的 HTTP 请求：

```javascript
// start server
app.listen(cfg.port, () => {
  console.log(`Example app listening at http://localhost:${cfg.port }`);
});
```

HTTPS 需要安全套接层 (SSL) 证书。这些证书由证书颁发机构签发，用于特定域，以加密浏览器和服务器之间防篡改的数据。

对于本地测试，开发人员通常使用命令行或在线工具创建自己的自签名证书。

如果您有一个名为 server.key 的私钥文件和一个名为 server.crt 的站点证书，Express 应用程序可以读取 SSL 文件，创建 HTTPS 服务器，并将 Express 应用对象作为监听器传递：

```javascript
// start HTTPS server
import { createServer } from 'https';
import { readFileSync } from 'fs';

createServer(
  {
    key: fs.readFileSync('./server.key'),
    cert: fs.readFileSync('./server.crt')
  },
  app
).listen(cfg.port);
```

(这替换了上面的 HTTP app.listen() 代码。)

您的应用程序现在将接受 https://localhost:3000/ 的请求——尽管您的浏览器会警告证书未由认可的机构颁发。

这种方法存在以下问题：

- 必须为生产环境、暂存环境和每个开发 PC 管理不同的证书集。
- 仍然需要一个 HTTP 服务器来将无效的 HTTP 请求转发到 HTTPS。
- 使用真实证书和自签名证书时存在细微差别。例如，浏览器不会缓存来自自签名服务器的数据。应用程序在本地可能运行正常，但在生产环境中可能会遇到缓存相关问题。
- 部署到生产服务器时，Node.js 应用程序必须监听端口 443。它必须由超级用户启动 (sudo node index.js)，但这会授予应用程序执行任何操作的权限。它可能会意外擦除所有系统文件！

更好的方法是使用 NGINX 等 Web 服务器作为反向代理。它可以处理 SSL、HTTP 请求和静态文件，但在必要时将所有请求转发到 Node.js 应用程序（通过 HTTP）。（有关部署选项，请参见第 18 章。）

### 提供静态文件

大多数 Web 应用程序都包含静态文件，这些文件对所有用户返回相同的响应。这些文件可能包括图片、favicon、CSS 样式表、客户端 JavaScript、预渲染的 HTML 页面或任何其他资产。

为每个文件以编程方式分配路由会很麻烦。Express 允许您定义一个包含静态资产的单一目录，并返回与 URL 路径匹配的任何文件。

在项目文件夹中创建一个名为 static 的目录，并添加一个名为 page.html 的文件，内容如下：

```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Static page</title>
<meta name="viewport" content="width=device-width, initial-scale=1" />
</head>
<body>
<h1>This is a static page</h1>
</body>
</html>
```

编辑 index.js 文件，并在最后一个 app.get() 路由之后添加以下代码：

```
// serve static assets
app.use(express.static( 'static' ));
```

（以下“Express 中间件函数”部分将解释此代码。）

保存并重新启动应用程序，然后在浏览器中打开 http://localhost:3000/page.html。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_77_0.png)

尝试将页面、图片或其他资产添加到 static 目录或其子目录中。例如，位于 /static/images/myimage.png 的图片可以在浏览器中通过 http://localhost:3000/images/myimage.png 查看。

### 高效静态资产

在此示例中，Express 仅在路由函数无法处理时才检查文件系统以查找匹配的静态资产。但是，如果您的应用程序主要由静态文件组成，可以先检查资产。

在生产服务器上，使用 NGINX 等前端 Web 服务器提供静态资产并完全绕过 Node.js 处理更高效。

### Express 中间件函数

上面用于定义静态目录的 app.use() 方法引入



Express 中间件的概念。中间件函数按代码中定义的顺序运行，通常可以：

- 在每个请求上运行代码
- 操作或更改请求和响应对象
- 终止响应——也许是因为用户未登录
- 调用下一个中间件函数

在此示例中，express.static( 'static' ) 返回一个处理静态目录处理的中间件函数。

所有中间件函数都接收三个参数：

- req：Express HTTP 请求对象。
- res：Express HTTP 响应对象。
- next：一个回调函数，将控制权传递给下一个中间件函数。

中间件函数必须始终调用 next()，除非它们完成或终止当前请求。

以下中间件函数会将每个 URL 请求记录到终端：

```javascript
// log every request to the terminal
app.use((req, res, next) => {
console.log(req.url);
next();
});
```

你应该将此函数放在任何可能结束处理的其他函数之前。如果将其放在成功返回响应的 URL 路由或静态资源中间件之后，则不会发生日志记录。

### 定义工作目录

上面使用了硬编码的静态目录。这对 Express 来说没问题，但如果另一个模块需要定位同一目录以读取或写入文件，该怎么办？

我们可以在 cfg 配置对象中定义所有工作目录的完全限定引用。在 CommonJS 中这曾经很简单（有关此主题的更多信息，请参见第 8 章），因为 Node 提供了一个 `__dirname` 常量，包含当前模块的完整目录。在 ES6 模块中情况更复杂，因为它们是通过 URL 引用的，而不是通过文件。当前模块的 URL 可在 `import.meta.url` 中获得，因此可以使用标准 Node.js 库将其解析为文件路径：

```javascript
import { fileURLToPath } from 'url';
import { dirname, sep } from 'path';

const __dirname = dirname(fileURLToPath( import.meta.url )) + sep;
```

`url` 模块提供一个 `fileURLToPath()` 函数，用于将 `file://` URL 转换为完全限定的文件路径。

`path` 模块提供一个 `dirname()` 函数，用于从路径中提取目录，以及一个 `sep` 常量，包含平台特定的路径分隔符（POSIX 上为 `/`，Windows 上为 `\`）。

相应地更新 `index.js` 的顶部：

```javascript
// Express application
import express from 'express';

import { fileURLToPath } from 'url';
import { dirname, sep } from 'path';

// configuration
const __dirname = dirname(fileURLToPath( import.meta.url )) + sep,
    cfg = {
      port: process.env.PORT || 3000,
      dir: {
        root: __dirname,
        static: __dirname + 'static' + sep
      }
    };

console.dir(cfg, { depth: null, color: true });

// Express initiation
// ...rest of code
```

然后更改对硬编码静态目录的引用：

```javascript
// serve static assets
app.use(express.static( cfg.dir.static ));
```

应用程序在启动时会显示配置设置，但 http://localhost:3000/page.html 处的静态页面应像以前一样工作。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_80_0.png)

除非你导出 cfg 对象，否则其他模块无法访问它。活动的 app 对象也很有用，因此请在 index.js 末尾添加以下代码：

```javascript
// export defaults
export { cfg, app };
```

### 压缩 HTTP 响应

为了提高 Web 应用程序性能，你应该在资源通过网络返回到浏览器之前对其进行压缩。compression 中间件模块可以为你处理此事。停止你的应用程序，然后安装该模块：

```
npm install compression
```

package.json 文件的 dependencies 部分将相应更新：

```
"dependencies": {
  "compression": "^1.7.4",
  "express": "^4.17.1"
}
```

在 index.js 顶部加载该模块：

```javascript
// Express application
import express from 'express';
import compression from 'compression';
```

然后将其添加为第一个中间件函数之一（在路由器和静态文件处理程序之前）：

```javascript
// HTTP compression
app.use( compression() );
```

这里对性能不会产生明显影响，但在项目初期就关注性能会让你比大多数团队领先一步！

### 禁用 Express 标识

默认情况下，Express 会设置以下 HTTP 响应头：

```
X-Powered-By: Express
```

这不会造成任何危害，但你可以在 index.js 中使用 app.disable() 将其禁用：

```javascript
// Express initiation
const app = express();
```

```javascript
// do not identify Express
app.disable('x-powered-by');
```

这将在每个 HTTP 请求中节省几个字节，并且还会让恶意黑客了解更少关于你的 Node.js 技术栈的信息。

### 处理 404 未找到错误

将以下代码添加为 *最后一个* 中间件函数，以优雅地处理找不到页面或资源时的错误：

```javascript
// 404 error
app.use((req, res) => {
  res.status(404).send('Not found');
});
```

这将返回带有 404 HTTP 头代码的“未找到”消息，但你也可以选择以下选项之一：

- 重定向到适当的页面
- 向用户显示建议的页面
- 将错误请求记录到文件以供进一步分析

请参阅课程代码/ch05/express02 目录及相关视频，以运行迄今创建的代码。

### 添加 HTML 模板引擎

Node.js 拥有多种 HTML 模板引擎，用于创建 HTML 页面或片段以供输出。典型的引擎会获取 HTML 模板并：

- 将变量替换为实际值
- 允许包含页眉、页脚、菜单等部分
- 允许基本编程功能，例如条件和循环

### 模板性能

理想情况下，你的 HTML 模板在运行时应尽可能少地工作。你可能可以预渲染模板的一部分，例如包含其他文件（部分），这样你的应用程序在渲染页面时需要做的工作就更少了。

流行的模板选项包括 Pug、Nunjucks 和 EJS，我们将在此处使用 EJS，因为它是最简单、最快速且最流行的选项之一。许多 HTML 模板引擎可与 Express 配合使用，但在没有直接支持的情况下，大多数引擎都会提供说明。

在此示例中，你将创建一个简单的 message.ejs 模板，用于在 <h1> 标签中显示单条消息，例如“Hello World!”。停止服务器，并使用 npm install ejs 安装 EJS。

```
npm install ejs
```

package.json 文件的 dependencies 部分将相应更新：

```
"dependencies": {
  "compression": "^1.7.4",
  "ejs": "^3.1.6",
  "express": "^4.17.1"
}
```

现在在项目中创建一个 views 子目录。向其中添加一个名为 message.ejs 的文件，用于输出 title 变量：

```
<%- include('partials/_htmlhead'); -%>
<h1><%= title %></h1>
<%- include('partials/_htmlfoot'); -%>
```

此模板包含其他部分，因此请在 views 中创建一个 partials 子目录，并添加一个 _htmlhead.ejs 文件：

```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title><%= title %></title>
<meta name="viewport" content="width=device-width, initial-scale=1" />
</head>
<body>
```

还要创建一个 _htmlfoot.ejs 文件：

```
</body>
</html>
```

打开 Express 入口文件 index.js，并添加一个新的 cfg.dir.views 属性，指向 views 目录：

```javascript
// configuration
const
__dirname = dirname(fileURLToPath( import.meta.url )) + sep,
cfg = {
port: process.env.PORT || 3000,
dir: {
root: __dirname,
static: __dirname + 'static' + sep,
views: __dirname + 'views' + sep
}
};
```

在任何路由和中间件之前添加此代码：

```javascript
// use EJS templates
app.set('view engine', 'ejs');
app.set('views', cfg.dir.views);
```

这将 EJS 设置为 Express 视图引擎，文件位于 views 目录中。

EJS 通过 Express 响应的 render() 方法在路由函数中调用。更新 /、/hello/ 和 404 处理程序函数：

```javascript
// home page route
app.get('/', (req, res) => {
res.render('message', { title: 'Hello World!' })
});

// another route
app.get('/hello/', (req, res) => {
res.render('message', { title: 'Hello again!' })
});

// serve static assets
app.use(express.static( cfg.dir.static ));
```



```javascript
// 404 errors
app.use((req, res) => {
  res.status(404).render('message', { title: 'Not found' }));
});
```

render 方法接收模板名称（'message'——可以省略 .ejs 扩展名）以及包含名称/值对的对象。本示例中设置了标题。

使用 `npm start` 启动 Express 服务器，然后在浏览器中打开 [http://localhost:3000/](http://localhost:3000/)。

### Hello World！

```
craig@craigdev:~/apps/express$ npm start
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
    views: '/home/craig/apps/express/views/'
  }
}
Example app listening at http://localhost:3000
/
/favicon.ico
```

结果可能没有显著不同，但这是一个完整渲染的 HTML 页面，带有一个 <h1> 标题。（查看源代码，卢克。）

### 高级路由

URL 路由是 Express 处理的核心。您已开发用于特定匹配 URL 运行函数的简单路由，但还有更多选项：

- 路径表达式：使用一个函数处理多个路由
- 路径参数：解析路由以提取值
- HTTP 方法：使用 GET、POST、DELETE、PUT 等等
- 路由处理程序：将相关的路由处理函数分组到一个文件中

#### 路径表达式

上面的示例中定义了简单的 URL 路由。例如：

```
// another route
app.get('/hello/', (req, res) => {
res.send('Hello again!');
});
```

该路由处理对 /hello/ 的 HTTP GET 请求，尽管 Express 会执行以下操作：

- 忽略大小写。除非在 index.js 中添加 app.set('case sensitive routing', true)，否则路径 /Hello/ 和 /HELLO/ 将匹配 /hello/ 路由。
- 忽略尾部斜杠。除非在 index.js 中添加 app.set('strict routing', true)，否则路径 /hello/ 和 /hello 将匹配同一路由。

除了精确路由，您还可以定义正则表达式模式来匹配一系列 URL。例如：

- ? 表示前面的字符是可选的。路由 /ab?cd/ 匹配 URL 路径 /abcd/ 和 /acd/。
- + 表示前面的字符必须出现一次或多次。路由 /ab+cd/ 匹配 URL 路径 /abcd/、/abbcd/、/abbbbcd/ 等等。
- * 表示任意数量的字符。路由 /ab*cd/ 匹配 URL 路径 /abcd/、/ab123cd/、/ab-node.js-cd/ 等等。
- 更复杂的路由 /.*Script$/ 匹配 URL 路径 /JavaScript/ 和 /ECMAScript/，但不匹配 /Scripting/。

Express 使用 Path-to-RegExp 模块来解析路径。Express Route Tester 工具可以帮助您构建和调试更复杂的 URL。

#### 路径参数

**路由参数**是以冒号 (:) 开头的命名路径段，用于标识 URL 中的变量。例如，路由 /user/:id 匹配任何以 /user/ 开头且只有一个段的 URL 路径——例如 /user/123 或 /user/abc。

捕获的值可在 Request params 对象中使用，因此在上面的示例中，req.params.id 将被设置为 123 或 abc。

可以定义任意数量的 URL 参数。以下路由函数将针对路径 /author/Craig-Buckler/book/Node.js 运行：

```
// return a value for a user
app.get('/author/:name/book/:bookName', (req, res, next) => {
 console.log('author: ${req.params.name}'); // "Craig-Buckler"
 console.log(' book: ${req.params.bookName}'); // "Node.js"
 next();
});
```

#### HTTP 路由方法

上面的示例通过定义 app.get() 函数来处理 HTTP GET 请求。Express 支持所有其他 HTTP 方法，包括：

- 使用 app.post() 进行 HTTP POST
- 使用 app.put() 进行 HTTP PUT
- 使用 app.delete() 进行 HTTP DELETE

app.all() 处理特定路由的所有 HTTP 方法。该函数可以检查 req.method 属性以确定使用了哪种 HTTP 方法。

#### 创建路由处理程序

随着应用程序复杂度的增加，在入口 index.js 脚本中定义所有路由处理函数变得不切实际。更好的选择是在具有相关功能的单独文件中创建路由处理中间件。

以下示例更新了 Express 代码，以便对任何以 /hello/ 开头的 URL 的请求都在单个路由器文件中处理。实现了两个 GET 请求：

- /hello/:name 返回一个按姓名问候某人的页面。例如，/hello/craig 显示 “Hello Craig！”
- /hello/:lang/:name 返回一个以特定语言按姓名问候某人的页面。例如，/hello/fr/craig 切换到法语并显示 “Bonjour Craig！”

在执行此操作之前，请在项目文件夹中创建一个 lib 子目录用于通用库模块。在 lib/locale.js 中添加一个新文件，包含以下代码：

```
// localisation
// international greetings
export const hello = {
  au: "G'day!",
  cn: 'Ni hǎo',
  en: 'Hello',
  de: 'Hallo',
  es: 'Hola',
  fr: 'Bonjour',
  jp: 'Kon'nichiwa'
};
```

然后在 lib/string.js 中添加以下代码：

```
// string functions
// capitalize the first letter of all words
export function capitalize(str) {
  return str
    .trim()
    .toLowerCase()
    .split(' ')
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join(' ');
}
```

接下来，在项目文件夹中创建一个新的 routes 子目录用于路由中间件。在 routes/hello.js 中添加一个新文件，包含定义两个路由函数的代码：

```
// /hello/ route
import { Router } from 'express';
import { hello } from '../lib/locale.js';
import { capitalize } from '../lib/string.js';
export const helloRouter = Router();

// say hello in English
helloRouter.get('/:name', (req, res, next) => {
  res.render(
    'message',
    {
      title: `${hello.en} ${ capitalize( req.params.name )}!`
    }
  );
});

// say hello in a specific language
helloRouter.get('/:lang/:name', (req, res, next) => {
  res.render(
    'message',
    {
      title: `${ hello[req.params.lang] || hello.en } ${ capitalize( req.params.name )}!`
    }
  );
});
```

这定义了一个名为 helloRouter 的 Express Router 对象。路由器是可以执行路由和中间件功能的小型应用程序。

第一个路由为参数化路径 /:name 定义了一个函数。（您不应指定完整的 /hello/:name 路由，因为此路由器文件将成为所有 /hello/ 路径的处理程序。）该函数渲染 message 模板，标题会向 URL 中传递的 :name 值（req.params.name）说 “Hello”（英语）。

第二个路由为参数化路径 /:lang/:name 定义了一个函数。同样，这会渲染 message 模板，标题使用 lib/locale.js 中定义的本地化版本的 “Hello”。

要使用您的 Router 文件，请打开 index.js 并删除以下行：

```
// another route
app.get('/hello/', (req, res) => {
 res.send('Hello again!');
});
```

使用以下代码替换它们：

```
// /hello/ route
import { helloRouter } from './routes/hello.js';
app.use('/hello', helloRouter);
```

app.use() 定义 helloRouter 中间件，而不是单个 app.get() 路由。

如果需要，使用 npm start 重新启动 Express 应用，并在浏览器中打开 URL，例如 http://localhost:3000/hello/craig，以查看 “Hello Craig！”

#### Hello Craig！

```
craig@craigdev:~/apps/express$ npm start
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
```

使用以下 URL 切换到澳大利亚问候语：
http://localhost:3000/hello/au/craig。





#### 嗨，Craig！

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

### 练习

尝试以下更新，以改善你的 Express 编码体验：

- 改进消息模板以添加样式表。*（提示：CSS 可能是一个静态文件。）*
- 创建并使用一个新模板，该模板还将当前 URL 输出到页面。*（提示：作为 req 传递的 Express Request 对象可以提供帮助。）*
- 创建一个新路由器，以类似“你好”示例的方式说“再见”。

### 摘要

本章介绍了用于服务器端 Web 应用程序的 Express 框架。其他 Node.js 服务器框架遵循类似的约定，有些与 Express 中间件兼容。

这只是可能性的开始。在接下来的章节中，我们将探讨在 Express 应用程序中处理表单数据、实现 REST API 和操作数据库的方法。

### 测验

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





```javascript
};
// Express initiation
const app = express();
// use EJS templates
app.set('view engine', 'ejs');
app.set('views', 'views');
// body parsing
app.use(express.urlencoded({ extended: true }));
// render form
// use .all to handle initial GET and POST
app.all('/', (req, res, next) => {
  if (req.method === 'GET' || req.method === 'POST') {
    res.render('form', {
      title: 'Parse HTTP POST data',
      data: req.body
    });
  } else {
    next();
  }
});
// start server
app.listen(cfg.port, () => { console.log(`Example app listening at http://localhost:${cfg.port}`); });
});
```

在运行 `npm install` 安装 Express 和 EJS 依赖后，使用 `npm start` 启动服务器，并在浏览器中导航到 [http://localhost:3000/](http://localhost:3000/)。

### 解析 HTTP POST 数据

上次请求中接收到的数据：

提交表单：

- name: Craig
- job: developer
- 喜欢 Node.js 吗？：[x]
- 提交

```
craig@craigdev:~/apps/express-post$ npm start
> express@1.0.0 start
> nodemon index.js

[nodemon] 2.0.15
[nodemon] to restart at any time, enter 'rs'
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting 'node index.js'
Example app listening at http://localhost:3000
```

输入一些数据并点击提交。数据将被发布，所有名称/值对都将显示。（注意日期作为隐藏输入值传递。）

![](img/d4731c5479f6bfd1ada49d65047b9e4c_106_0.png)

有关运行此代码，请参阅课程代码 code/ch06/express-post 目录及相关视频。

### 处理上传的文件

与某些语言相比，在 Express 中接收文件上传简单得多。但是，它需要一个第三方模块（如 formidable）来解析传入的流数据到一个或多个文件。

`code/ch06/express-file` 中的示例代码包含一个 package.json 文件，其中 Express、EJS 和 Formidable 被声明为项目依赖项：

```json
"dependencies": {
  "js": "^3.1.6",
  "express": "^4.17.1",
  "formidable": "^2.0.1"
}
```

模板 views/form.ejs 定义了一个 method 设置为 "post"、enctype 设置为 "multipart/form-data" 的 `<form>`。还添加了一个允许上传图像的字段：

```html
<input type="file" id="image" name="image" accept="image/*" />
```

接收到的数据 `<table>` 还会检查 data 对象中是否有 imageurl 属性，如果找到，则使用 `img` 标签显示它：

```ejs
<table>
<% for (const name in data) { %>
<tr>
<th><%= name %></th>
<td>
<%= data[name] %>
<% if (name === 'imageurl') { %>
<img src="<%= data[name] %>" alt="uploaded image" />
<% } %>
</td>
</tr>
<% } %>
</table>
```

index.js 入口脚本定义了一个 uploads 子目录，用于存储上传的文件：

```javascript
// Express application
import express from 'express';
import formidable from 'formidable';
import { fileURLToPath } from 'url';
import { dirname, parse, sep } from 'path';

// configuration
const
    __dirname = dirname(fileURLToPath( import.meta.url )) + sep,
    cfg = {
        port: process.env.PORT || 3000,
        dir: {
            root:     __dirname,
            uploads:  __dirname + 'uploads' + sep
        }
    };
```

（在项目中创建此 uploads 子目录。位于主目录下的项目应该已经具有写入权限，但如有必要，请运行 chmod 666 uploads。）

然后脚本初始化 Express 并将 uploads 设置为静态目录。这使得在本示例中显示上传的图像变得容易，但通常您会将有效文件移动到更安全的位置（可能在项目目录之外），以确保它不会被意外删除或覆盖。（有关指南，请参阅下方的“练习”部分。）

```javascript
// Express initiation
const app = express();

// use EJS templates
app.set('view engine', 'ejs');
app.set('views', 'views');

// static assets
app.use(express.static( cfg.dir.uploads ));
```

请注意，不再需要 express.urlencoded() 中间件，因为 formidable 也会解析表单字段。

app.all() 路由对所有 HTTP 方法使用单个函数。当此路由函数运行时：

- 它使用上传目录和保留文件扩展名的设置初始化一个新的 formidable 对象。
- 使用 Express 请求对象 (req) 和一个在上传完成后运行的回调函数调用 .parse() 方法。回调函数接收错误消息 (err)、（非文件）数据字段和一个 files 对象。
- 如果 files 中存在单个非空的 image 属性，则 data 对象将补充图像相关信息。Formidable 将其放置在 uploads 目录中，使用唯一的 GUID 文件名，以确保不会与之前的上传冲突。
- data.imageurl 属性通过从文件路径中提取文件名并加上斜杠 / 来定义，以构建一个指向静态目录的 URL。

```javascript
// render form
// use .all to handle initial GET and POST
app.all('/', (req, res, next) => {
if (req.method === 'GET' || req.method === 'POST') {
// parse uploaded file data
const form = formidable({
uploadDir: cfg.dir.uploads,
keepExtensions: true
});
form.parse(req, (err, data, files) => {
if (err) {
next(err);
return;
}
if (files && files.image && files.image.size > 0) {
data.filename = files.image.originalFilename;
data.filetype = files.image.mimetype;
data.filesize = Math.ceil(files.image.size / 1024) + ' KB';
data.uploadto = files.image.filepath;
data.imageurl = '/' + parse(files.image.filepath).base;
}
res.render('form', { title: 'Parse HTTP POST file data',
data });
}});
}
else {
    next();
}
});

// start server
app.listen(cfg.port, () => {
    console.log(`Example app listening at http://localhost:${cfg.port}`);
});
```

### 回调函数

传递给 form.parse() 的回调函数是我们使用的第一个回调示例。此函数异步调用：Node.js 运行时可以在回调等待数据时执行其他任务。

理解 JavaScript 回调、Promise 和 async/await 对 Node.js 开发至关重要。它们将在第 9 章中进一步讨论。

运行 npm install 安装 Express、EJS 和 Formidable 依赖项后，使用 npm start 启动服务器，并在浏览器中导航到 http://localhost:3000/。

### 解析 HTTP POST 文件数据

上次请求中接收到的数据：

提交表单：

- name: Craig
- job: developer
- 喜欢 Node.js 吗？：[x]
- 上传图像：nodejs.svg
- 提交

```
craig@craigdev:~/apps/express-file$ npm start
> express@1.0.0 start
> nodemon index.js

[nodemon] 2.0.15
[nodemon] to restart at any time, enter 'rs'
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting 'node index.js'
Example app listening at http://localhost:3000
```

输入一些数据，选择一个图像文件，然后点击 **提交**。数据将被发布，所有名称/值对都将显示，图像 URL 将在 `img` 标签中显示。

### 解析 HTTP POST 文件数据

上次请求中接收到的数据：

name: Craig
job: developer
nodejs: yes
date: Thu Nov 25 2021 17:56:25 GMT+0000 (格林威治标准时间)
filename: nodejs.svg
filetype: image/svg+xml
filesize: 7 KB
uploadto: /home/craig/apps/express-file/uploads/1c9e30d9edd968c8e5f09a001.svg
imageurl: /1c9e30d9edd968c8e5f09a001.svg

![](img/d4731c5479f6bfd1ada49d65047b9e4c_113_0.png)

提交表单：

name [Craig_______]
job [developer___]
喜欢 Node.js？[x]
上传图像 [Choose file] 未选择文件
[提交]

有关运行此代码，请参阅课程代码 code/ch06/express-file 目录及相关视频。

### 练习

修改任一示例，使其：

- HTML 表单中添加一个新的电子邮件字段
- 接收路由仅允许 HTML 表单中预期的数据——不允许其他数据
- 验证用户值——尤其是电子邮件地址（基本正则表达式即可）
- 根据需要调整 EJS 模板以显示错误

若要获得额外加分，请编写代码从 uploads 目录中删除文件——也许是删除上传超过 24 小时的文件。您将需要 Node.js 文件系统方法，例如 readdir() 来读取目录，stat() 来获取文件信息，以及 unlink() 来删除文件。

### 总结

本章在您的 Express 知识基础上，说明了如何接收和处理上传到服务器的数据。这对于任何 Web 应用程序都至关重要，而 Express 为开发人员带来了一些便利。

### 测验

1. 通过 URL 查询字符串传递的数据：

- a. Express 默认不会对其进行解析
- b. 可通过 Request .query 属性返回的对象获取
- c. 可通过 Request .querystring 属性返回的对象获取
- d. 可通过 Request .body 属性返回的对象获取





#### 2. HTTP POST 请求中的正文数据：

- a. Express 默认不会解析
- b. 可通过 Request.query 属性返回的对象获取
- c. 可通过 Request.querystring 属性返回的对象获取
- d. 可通过 Request.body 属性返回的对象获取

#### 3. HTTP POST 请求中的文件上传数据：

- a. Express 默认不会解析
- b. 需要第三方模块来处理传入的数据
- c. 应在 Node.js 中异步处理
- d. 以上全部

## 第 7 章：如何使用 npm Node 包管理器

你可以将 Node 的很大一部分成功——以及挫折——归因于 npm。Node 包管理器提供了查找、安装、更新、管理、发布和删除 Node.js 包的方式。一个 **包** 可以是从简单的一行 JavaScript 模块到完整应用程序的任何东西。

npm 是世界上最大的软件注册表。近 150 万个包已发布在 [registry.npmjs.org](https://registry.npmjs.org)，大多数包可免费用于你自己的项目。你可以用单个命令发布自己的包，每天有近 1,000 名开发者这样做。

本课程的前几章介绍了一些 npm 概念，但以下部分解释了你每天会用到的选项（以及一些不太常用的选项）。这些信息很重要，尽管你可以浏览一下，并在以后将本章作为参考。

### npm 替代方案

npm 不是唯一的 Node.js 包管理器，你可以尝试 [Yarn](https://yarnpkg.com) 和 [pnpm](https://pnpm.io) 等替代方案。但是，npm 随 Node.js 一起安装，对大多数开发者来说已经足够好用。

### 全局包与本地包

默认情况下，npm 将包安装在本地项目目录中，以便在应用程序中使用。

你也可以全局安装包，以便在整个系统中都可用。这对于命令行应用程序和实用工具最为实用，它们可以从任何目录随时使用。

例如，要全局安装 ESLint JavaScript 验证器，请运行 `npm install eslint --global`。

然后你可以从任何目录运行 `eslint <file.js>` 来验证 JavaScript 文件。

但是，如果你想确保所有团队成员都安装了该模块并在将代码提交到项目之前修复了错误，你可以在项目目录中安装 eslint。

### npm link

`npm link` 会将当前项目目录创建符号链接，使其表现得像一个全局包。然后可以从任何其他目录运行脚本。在开发打算全局使用的包时，这很有用。每次更改后，无需将其发布并作为全局包安装。

`npm uninstall <name> --global` 会删除符号链接。

如果现在还不清楚，不用担心。在开始与其他开发者共享模块之前，你不太可能使用此功能。

### npm 帮助

npm 文档可在 docs.npmjs.com 上查阅，但命令行中也提供帮助：`npm help`。要了解更多详细信息，请输入 `npm help npm`，或请求特定 npm 命令的帮助。例如：

```
npm help install
npm help list
npm help config
npm help package.json
```

### npm 配置

你很少需要更改 npm 配置，但可以使用 `npm config list` 查看默认设置，或使用 `npm config list -l` 查看完整的设置列表。

可以查看单个设置。例如，显示默认作者姓名：

```
npm config get init-author-name
```

也可以更改设置：

```
npm config set init-author-name="Craig Buckler"
```

从这一点开始，npm 在初始化任何项目时都不会提示输入作者姓名。

可以使用 `npm config delete init-author-name` 取消设置（或删除）设置。

### 项目初始化

要启动新项目，应创建新目录，进入该目录，并运行 `npm init`。

这会提示输入项目信息，例如名称、描述、Git 仓库等。使用 `npm init --yes` 可接受所有默认值而无需提示。

`npm init` 会创建名为 package.json 的配置文件。如果你愿意，可以从另一个项目调整此文件或手动编辑。该文件包含有关你的项目及其依赖项的信息。例如：

```
{
"name": "express",
"version": "1.0.0",
"description": "Example Express app",
"type": "module",
"main": "index.js",
"scripts": {
"start": "nodemon index.js"
},
"author": "Craig Buckler",
"license": "MIT",
"dependencies": {
    "compression": "^1.7.4",
    "ejs": "^3.1.6",
    "express": "^4.17.1"
}
}
```

然后可以在另一台设备上使用 `npm install` 安装你的项目，它会下载应用程序所需的所有依赖项。

常见的 package.json 值包括：

| name | description |
| :--- | :--- |
| name | 项目名称——如果要在 npm 注册表上发布，则必须唯一（参见下面的“发布包”部分） |
| version | 语义化版本号（参见下面的“语义化版本”部分） |
| description | 项目的简短描述 |
| type | 用于 ES6 模块的 "module" 或 "commonjs"（默认值） |
| keywords | 字符串数组，帮助他人发现项目 |
| repository | 代码仓库，通常在 [GitHub] |
| homepage | 项目主页 URL（通常是 GitHub README.md 文件） |
| bugs | 项目问题跟踪器 URL（通常是 GitHub Issues 面板） |
| license | 用于使用限制的许可证（如果有）——如果不共享项目，请设置为 "private" |
| main | 主入口/启动脚本 |
| scripts | 脚本命令（参见下面的“使用 npm 脚本”部分），通常用于构建、测试、启动或部署项目 |
| dependencies | 项目依赖项（参见下面的“项目依赖”部分），运行时所需 |
| devDependencies | 开发依赖项（参见下面的“开发依赖”部分），开发期间所需 |

较少使用的值包括：

| name | description |
| --- | --- |
| config | 应用程序运行时配置参数，例如端口 |
| publishConfig | 发布时使用的配置参数 |
| engines | 所需的 Node.js 版本，例如 "node": ">=14.0.0" |
| os | 兼容操作系统数组，例如 ["linux", "darwin", "win32"] |
| cpu | 兼容 CPU 架构数组，例如 ["x64"] |
| browser | 使用 npm 安装的客户端 JavaScript 包的主入口/启动脚本（代替 main 使用） |
| funding | 资助页面 URL |
| files | 文件模式数组，指定将包作为依赖项安装时包含的文件 |
| bin | 要安装到 PATH 中的一个或多个可执行文件列表 |
| man | 一个或多个手册页文件 |
| peerDependencies | 你的包与另一个包的兼容性 |
| bundledDependencies | 与包一起捆绑的其他包 |
| optionalDependencies | 可选依赖项；包应在没有它的情况下运行 |
| private | 设置为 "true"，npm 将永远不会将包发布到 npm 注册表 |

有关完整描述，请参阅在线帮助文档或运行 `npm help package.json`。

### 语义化版本

始终为项目使用语义化版本，MAJOR.MINOR.PATCH 数字之间用句点（.）分隔。

发生更改时，应递增相应的数字并将其后的数字置零。假设当前版本为 1.2.33：

- 新的 bug 修复会将 PATCH 号更新为版本 1.2.34
- 不破坏向后兼容性的新功能会将 MINOR 号更新为版本 1.3.0
- 带有不兼容 API 更改的重大更新会将 MAJOR 号更新为版本 2.0.0

并非所有开发者都遵循此约定，因此请仔细阅读文档！

### 项目依赖

像 Express 这样的包通常在运行时需要。它是应用程序的依赖项；没有它，应用程序将无法运行。

项目依赖项列在 package.json 的 dependencies 部分中。当项目部署到另一台机器（例如实时生产服务器）时，运行 `npm install` 会安装所有依赖项。

### 开发依赖

像 Browsersync 实时重载服务器或 ESLint JavaScript 验证器这样的包通常在开发期间使用。它们在应用程序运行时不是必需的，因此在实时生产服务器上也不是必需的。

开发依赖项列在 package.json 的 devDependencies 部分中。当 NODE_ENV 环境变量设置为 production 时运行 `npm install`，则不会安装它们。可以在 Linux 或 macOS 上设置：

```
NODE_ENV=production
```

这是 Windows 命令提示符：

```
set NODE_ENV=production
```

这是 Windows PowerShell：

```
$env:NODE_ENV="production"
```





### Searching for Packages

You'll need to install and use a third-party dependency for your application at some point. Always consider whether you really need it. npm is often criticized for reasons such as:

- There may be dozens of packages that perform a similar function. How long will it take to evaluate the best option?
- Installation can cause an avalanche of further installations, as each package requires others that have further dependences. You can even end up with multiple versions of the same package in the same project.
- Every third-party package and subpackage raises security implications. npm has a registry of known vulnerabilities, but information won't be available for new or less popular packages.

Is it more practical to write the code yourself?

A small module specific to your application is a good candidate. You'll learn more and be able to write fully customizable code that's fast and lean. Over the long term, it may even take less time and effort than maintaining a regularly updated third-party package.

Larger or more generic modules such as frameworks (Express), database drivers, or image compressors are full projects in their own right. It makes sense to leverage the many hours of development and real-world testing.

There's an infinite array of situations between these extremes. Only you can make a judgement, but you may find yourself using fewer packages as your Node.js and JavaScript knowledge increases.

### Development Dependency Limits?

Development tools (in devDependencies) have no direct effect on your application. That said, using a large number will increase installation times, require ongoing maintenance, and may confuse new team members.

Perhaps start by browsing a list of curated Node.js packages:

- github.com/sindresorhus/awesome-nodejs
- nodejs.libhunt.com

Alternatively, you can search for packages from the command line using npm search <term>. For example, to find a MongoDB database driver, enter npm search mongodb.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_123_0.png)

More practically, it's best to use an online search engine:

- npmjs.com: the official repository
- npms: a fast search that ranks packages by quality
- snyk.io/advisor/: ranks packages with a health percentage

There are tools for comparing two or more packages:

- npmcompare.com
- moiva.io

Or tools to extract package information:

- anvaka.com: dependency visualization
- npm-stat.com: download and usage statistics

Hardcore coders can even examine the JSON data used by npm at registry.npmjs.org! Add the package name to the URL—for example, registry.npmjs.org/express.

If you're struggling to choose, opt for a package that's popular with a non-restrictive usage license, recent and regular updates, a small size, the fewest dependencies, and no major outstanding issues.

### Installing Packages

To install a development dependency, run npm install, followed by one or more space-separated package names. For example:

```
npm install express mongodb
```

To install a package as a development dependency, add --save-dev to the command:

```
npm install browser-sync --save-dev
```

These options install the latest package into the node_modules directory and update package.json with the name and current version number.

### .gitignore node_modules

There's no need to add the node_modules directory to your Git (or other) repository, because npm install can re-create the dependency tree.

If you require a specific or earlier package, add @ and the version number to the package name. For example:

```
npm install ejs@2.7.4
```

To install a package globally so it’s available in any directory, add --global to the command:

```
npm install eslint --global
```

### Shortcut Aliases

Most npm commands and switches have shorter aliases. Either i or add can be used in place of install, and -g can be used instead of --global. For example:

```
npm i eslint -g
```

### Semantic Constraints

package.json uses special codes to indicate which version of a package can be installed on a clean machine using MAJOR.MINOR.PATCH semantic versioning (see the “Semantic Versioning” section above):

- 1.2.33: install an exact version
- >1.2.33: install a version greater than 1.2.33 (2.0.0 is permitted)
- >=1.2.33: install a version greater than or equal to 1.2.33
- <1.2.33: install a version less than 1.2.33
- <=1.2.33: install a version less than or equal to 1.2.33
- ^1.2.33: install any greater or equal compatible version with the same MAJOR number—such as 1.3.0 but not 2.0.0 (this is the default)
- ~1.2.33: similar to ^ but won’t go beyond the next MINOR number—that is, a maximum of 1.3.0
- * (or an empty string): install any version

Versions can be combined—for example, <2.0.0 || >=3.0.0, to skip version 2.x.x.

The installation of each package (and subpackage) is recorded in package-lock.json. This ensures subsequent installs are identical regardless of available updates. The file can be added to your code repository, although you can run into problems if the application is installed on different operating systems. Personally, I prefer to set the exact version in package.json, omit package-lock.json from the Git repo, and then update and test manually whenever new packages are available. (See the “Finding Outdated Packages” section below.)

### “No-install” Execution

The npx command allows you run a package command without installing it locally. For example, try running the cowsay talking cow package:

```
npx cowsay "I love Node.js!"
```

![](img/d4731c5479f6bfd1ada49d65047b9e4c_126_0.png)

You'll be prompted to agree to the download the first time this command is run. From then on, the version in the npm cache is used.

### npx Local Execution

A package such as eslint or rollup can't be run directly from the command line when it's installed locally. The following command fails if ESLint is installed locally:

```
eslint file.js
```

Rather than installing it globally, you can run a local package by defining an npm script (see the “Using npm Scripts” section below) or using npx. This command works:

```
npx eslint file.js
```

### Listing Packages

To list all the packages installed in your project, enter `npm list` (or use the aliases `ls`, `la`, or `ll` in place of `list`).

![](img/d4731c5479f6bfd1ada49d65047b9e4c_127_0.png)

Older versions of npm show all packages and child packages. Add `--depth=0` to view the top-level installations only:

```
npm list --depth=0
```

The `--depth` argument can be used to view the package dependency tree to a specific level. For example, `npm list --depth=1` shows your installed packages and their immediate dependencies but doesn’t go any deeper.

```
craig@craigdev:~/apps/express-file$ npm list --depth=1
express@1.0.0 /home/craig/apps/express-file
├── ejs@3.1.6
│   └── jake@10.8.2
express@4.17.1
├── accepts@1.3.7
│   └── array-flatten@1.1.1
├── body-parser@1.19.0
├── content-disposition@0.5.3
├── content-type@1.0.4
├── cookie-signature@1.0.6
├── cookie@0.4.0
├── debug@2.6.9
├── depd@1.1.2
├── encodeurl@1.0.2
├── escape-html@1.0.3
├── etag@1.8.1
├── finalhandler@1.1.2
├── fresh@0.5.2
├── merge-descriptors@1.0.1
├── methods@1.1.2
├── on-finished@2.3.0
├── parseurl@1.3.3
├── path-to-regexp@0.1.7
├── proxy-addr@2.0.7
├── qs@6.7.0
├── range-parser@1.2.1
├── safe-buffer@5.1.2
├── send@0.17.1
├── serve-static@1.14.1
├── setprototypeof@1.1.1
├── statuses@1.5.0
├── type-is@1.6.18
├── utils-merge@1.0.1
└── vary@1.1.2
formidable@2.0.1
├── dezalgo@1.0.3
├── hexoid@1.0.0
├── once@1.4.0
└── qs@6.9.3
craig@craigdev:~/apps/express-file$
```

You can list globally installed packages using npm list --global.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_129_0.png)

### Finding Outdated Packages

Find local packages that have received updates using npm outdated or global packages with updates using npm outdated --global.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_129_1.png)

Older packages are listed with their current and latest version. The wanted column indicates which version will be installed if you run npm update.

To update a local package, you can do one of the following:

- run npm update to update all packages according to semantic constraints (see the “Semantic Constraints” section above)
- run npm update <package> to update one or more space-separated



根据语义约束的软件包（参见上文“语义约束”部分）

- 编辑 package.json，更改任何必要的版本号，并重新运行 npm install

要更新全局软件包，请运行 npm install <package> --global。同样，可以列出任意数量的空格分隔的软件包。

### 使用 npm 更新 npm

npm 本身是一个全局软件包，可以使用 npm install npm --global 或较短的 npm i npm -g 进行更新。

### 删除软件包

您应始终删除未使用的软件包。它们会增加安装时间、占用磁盘空间、可能存在漏洞，并且可能会让参与项目的其他开发人员感到困惑。使用 npm uninstall <package> 删除软件包，（或使用 remove、rm、r、un 或 unlink 等别名代替 uninstall）。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_131_0.png)

package.json 会被更新，软件包会从 dependencies 或 devDependencies 部分中删除。无需指定类型。

可以使用 --global 开关删除全局软件包。例如：

```
npm uninstall eslint --global
```

### 使用 npm 脚本

package.json 的 "scripts" 部分列出了在开发、测试、构建、部署等过程中可运行的有用脚本别名。当您发现自己反复输入相同命令时，脚本就很有用。

以 JavaScript 打包工具 Rollup 为例，它可以从多个源文件构建单个优化的客户端 JavaScript 文件。编译开发构建的命令很长。例如：

```
npx rollup --config --environment NODE_ENV:development --
sourcemap --watch
--no-watch.clearScreen
```

因此可以将其定义为 package.json 中的脚本。例如：

```
"scripts": {
  "rollup": "rollup --config --environment NODE_ENV:development -
  -sourcemap
  --watch --no-watch.clearScreen"
}
```

请注意，命令中不需要 npx，因为 npm 可以执行本地安装的软件包。

现在可以使用 npm run rollup 启动 rollup 命令。

可以向 package.json 添加任意数量的脚本，但每个脚本必须具有唯一名称。

### 特殊脚本

在适当时可以定义以下脚本名称：

- "start": 启动您的应用程序。您在之前的章节中使用它来启动 "nodemon index.js"。
- "test": 使用 Mocha、Jest 或 AVA 等测试运行器对应用程序代码运行测试。
- "stop": 停止您的应用程序。只有在应用程序在后台启动时才可能需要。我从未使用过！

不需要 run 命令，因此可以使用 npm start、npm test 和 npm stop 启动这些脚本。

### 前置和后置脚本

任何脚本都可以有一个或两个：

- 一个 "pre<name>" 脚本，它会在 "<name>" 之前自动运行
- 一个 "post<name>" 脚本，它会在 "<name>" 之后自动运行

例如：

```
"scripts": {
  "prebuild": "rm -rf build",
  "build": "rollup --config",
  "postbuild": "echo build complete"
}
```

运行 `npm run build` 会按上述顺序运行所有三个脚本。

### 生命周期脚本

npm 允许生命周期脚本，这些脚本会在软件包发布（参见下文“发布软件包”部分）或安装过程中的特定点自动执行。保留的脚本名称是 prepare、prepublish、prepublishOnly、prepack 和 postpack。

您不太可能在自己的项目中使用这些，但请避免将这些名称用于其他目的。

### 高级脚本

npm 脚本简单但功能强大。开发人员经常使用它们来代替 Grunt 和 Gulp 等专用的 JavaScript 任务运行器。

请考虑以下脚本，用于清理构建目录，然后使用（虚构的）Node.js 工具生成 HTML、CSS 和 JavaScript：

```
"scripts": {
  "clean" : "rm -rf build",
  "build:html" : "sitegen ./src/content/ ./build/ --compress",
  "build:css" : "cssgen ./src/css/main.css --out ./build/css",
  "build:js" : "jsgen ./src/js/main.js ./build/js/main.js --minify"
}
```

单个构建脚本可以运行 clean 脚本，然后并行运行所有构建工具：

```
"build" : "clean && (build:html & build:css & build:js)"
```

执行 `npm run build` 会在 bash shell 中执行所有任务。但是，它在 Windows 或不支持 & 和 && 命令链的其他 shell 中无法工作。

可以使用 yall-scripts、concurrently 或 npm-run-all 等任务软件包创建跨平台脚本。rimraf 软件包也可以替代 rm 命令。

您可以安装跨平台模块：

```
npm install yall-scripts rimraf --save-dev
```

然后更新 package.json 以使用它们：

```
"scripts": {
  "clean" : "rimraf build",
  "build:html" : "sitegen ./src/content/ ./build/ --compress",
  "build:css" : "cssgen ./src/css/main.css --out ./build/css/",
  "build:js" : "jsgen ./src/js/main.js ./build/js/main.js --
  minify",
  "buildcode" : "yall --parallel build:*",
  "build" : "yall --sequential clean buildcode"
}
```

`npm run build` 现在将在任何可以运行 Node.js 的平台上工作。

### 发布软件包

您自己的软件包可以发布到 npm 仓库。当您想要与他人共享代码或为多个项目创建自己的库时，这可能很实用。如果您愿意稍后再考虑此事，请跳转到“练习”部分！

### 发布准备

将代码发布到 npm 仓库会使其公开。请始终确保它不包含 Git 或数据库凭据等私人信息。

热门软件包的作者经常收到支持或功能更新请求。如果您不想提供免费咨询服务，请在项目根目录的 README.md 文件中添加免责声明！话虽如此，您可以申请资助，并看着资金随着您的软件包成为每个 Node.js 项目的重要组成部分而滚滚而来。

要发布软件包，您必须在 npmjs.com 注册一个帐户。需要有效的电子邮件地址，它将被公开添加到您发布的任何软件包的元数据中。

### 双重身份验证

帐户受 2FA 保护，因此您需要 Google Authenticator、Microsoft Authenticator、Authy 或 andOTP 等应用程序。

发布前，请更新您的软件包 package.json 文件：

- 1. 使用唯一的 "name"。

所有 npm 项目都必须具有唯一名称。命名很困难。您有 150 万个竞争对手，因此请使用 npm-package-name-checker 等工具检查可用性。如果找不到合适的名称，请使用您的帐户 ID 作为名称前缀，例如 @username/my-package。

- 2. 设置下一个语义 "version" 编号（参见上文“语义版本控制”部分）。

您不能使用相同的版本号覆盖现有软件包。每次发布都必须设置下一个唯一版本。

- 3. 添加可选的 "files" glob 模式数组。

您可以定义包中包含哪些文件。以下示例包含 dist 和 doc 目录中的所有文件和子目录。除 package.json 外的所有其他文件均被省略：

```
"files": [
  "dist/**/*",
  "doc/**/*"
],
```

- 4. 添加可选的 "bin" 命令别名。

要通过 package.json 的 "name" 运行您的软件包，请将其脚本的相对路径定义为 "bin" 值。例如：

```
"name": "myapp",
"bin": "./dist/myapp.js"
```

当软件包全局安装时，可以从命令行运行 myapp 命令。（npx myapp 可用于本地安装。）

如果有多个脚本或需要别名，"bin" 也可以设置为数组。例如：

```
"name": "myapp",
"bin": {
    "myapp": "./dist/myapp.js",
    "ma": "./dist/myapp.js",
    "myapp2": "./dist/myapp2.js"
}
```

要发布，请导航到项目目录，然后在终端中使用 npm login 登录。使用 npm publish 发布您的软件包。

假设没有错误，npm 将发布您的软件包，以便可以从任何位置安装。此时，最好将代码提交到您的仓库，以确保代码库一致。

### 发布提示

在 Node.js 之旅开始时，您不太可能发布许多软件包，但随着开发更复杂的项目，以下提示可能会有所帮助：

- 创建满足您需求以解决特定问题的软件包。
- 创建小型、专注的软件包，做好一件事，并可在许多项目中重复使用。
- 创建新软件包可能比使现有软件包复杂化更好。





总结：**保持简单。**

### 练习

尝试以下练习以提高您的 npm 知识：

- 1. 初始化一个新的 Node.js 项目，最好使用 npm 注册表中尚未被占用的名称。
- 2. 搜索可以向终端输出颜色的包。
- 3. 将您选择的包安装到项目中。
- 4. 创建一个小型命令行应用程序，传入字符串和颜色参数。以该颜色输出字符串。
- 5. 可选：将代码发布到 npm，然后将其作为全局包安装，以便您可以从任何地方运行它。

本章的视频描述了一个可用的解决方案，该方案可在示例代码、npm 注册表和 GitHub 上找到。

### 总结

本章扩展了您的 npm 知识，使您可以在任何项目中查找、安装、更新、管理、发布和删除 Node.js 包。

下一章将探讨在 Node.js 应用程序中使用这些包和您自己的模块的选项。

### 测验

- 1. npm help 可从以下来源获取：
  - a. 在线文档
  - b. npm help 命令
  - c. 使用 npm help <command>
  - d. 以上皆是

- 2. Node.js 包的 .json 文件可以使用以下命令初始化：
  - a. npm new
  - b. npm init
  - c. npm start
  - d. 以上皆是

- 3. 您项目的 package.json "version" 当前为 "1.2.33"，并且您正在添加一个新功能（它不会破坏向后兼容性）。新版本号应该是：
  - a. 2.0.0
  - b. 1.3.0
  - c. 1.3.1
  - d. 1.2.34

- 4. 如何为您的项目安装包？
  - a. npm add <name> --local
  - b. npm require <name>
  - c. npm install <name>
  - d. 以上皆是

- 5. 如何列出项目中安装的所有包而不查看任何子依赖项？
  - a. npm list
  - b. npm ll
  - c. npm ls --depth=0
  - d. 以上皆是

- 6. 如何查找本地项目中有更新版本的包？
  - a. npm outdated
  - b. npm old
  - c. npm newer
  - d. npm update

## 第 8 章：使用 ES2015 和 CommonJS 模块

上一章解释了如何使用 npm 查找和安装包含多个 JavaScript 文件的包，即 **模块**。在本章中，我们将探讨模块在 Node.js 中的使用方式。

### 跳过？

本章中的信息很重要，因为您会遇到旧版 Node.js 包的问题。但是，本课程中引用的所有包都经过兼容性测试，因此您可以跳过本章，并在最终遇到问题时再回来！

模块提供了一种在一个文件中定义功能并在另一个文件中使用它的方法。开发人员通常创建封装的代码库来处理相关任务。其优点包括：

- 代码可以拆分为具有自包含功能的较小文件
- 相同的模块可以在任意数量的应用程序中共享和重复使用
- 模块一旦被证明有效，就无需被他人检查或更新
- 引用模块的代码明白它是一个必需的依赖项
- 模块防止命名冲突：module1.js 中的 function x() 不会与 module2.js 中的 function x() 冲突

奇怪的是，在 JavaScript 的头二十年里，没有模块的概念。您无法直接引用或包含另一个 JavaScript 文件。客户端开发人员要么：

- 向 HTML 页面添加多个 `<script>` 标签
- 将脚本合并到单个文件中，或许使用 webpack 等打包工具或 Grunt 和 Gulp 等任务运行器
- 使用 RequireJS 或 SystemJS 等模块加载库——所有这些都采用了 CommonJS、AMD 或 UMD 等语法

当 Node.js 于 2009 年发布时，不支持模块是不可想象的。CommonJS 语法被选为 Node.js 模块标准，npm 添加了对其的支持。

### CommonJS

CommonJS 模块使用 module.exports 使函数或值公开可用。例如：

```
// lib.js
const PI = 3.1415926;

// add values
function sum(...args) {
  log('sum', args);
  return args.reduce((num, tot) => tot + num);
}

// multiply values
function mult(...args) {
  log('mult', args);
  return args.reduce((num, tot) => tot * num);
}

// private logging function
function log(...msg) {
  console.log(...msg);
}

module.exports = { PI, sum, mult };
```

require 语句通过引用以下任一项来包含模块：

- 其相对文件路径（./lib.js, ../lib.js）
- 完全限定的文件路径（/path/lib.js）
- 安装后的 npm 包名（express, chalk 等）

模块在脚本执行期间被引用的点处被包含。

您可以 require 特定的命名导出项：

```javascript
const { sum, mult } = require('./lib.js');
console.log( sum(1,2,3,4) ); // 10
console.log( mult(1,2,3,4) ); // 24
```

或者您可以使用（命名空间）变量 require 所有导出项：

```javascript
const lib = require('./lib.js');
console.log( lib.PI ); // 3.1415926
console.log( lib.add(1,2,3,4) ); // 10
console.log( lib.mult(1,2,3,4) ); // 24
```

带有单个导出项的模块可以定义为默认导出。例如：

```javascript
// myclass.js
class MyClass {}
module.exports = MyClass;
```

并且它可以使用任何名称定义：

```javascript
const MyNewClass = require('myclass.js'),
myObj = new MyNewClass();
```

CommonJS 默认动态导入文件名，还可以将 JSON 数据作为 JavaScript 对象导入。例如：

```javascript
const file = `data${ Math.round(Math.random() * 3) }.json`,
data = require(file);
console.log( data.propertyOne || 'propertyOne not set' );
```

但是，不支持顶级 await。异步调用必须包装在 **立即调用的函数表达式**（IIFE）中——即定义即运行的函数。例如：

```javascript
function waitOneSec() {
  return new Promise(
    (resolve) => setTimeout(resolve, 1000)
  );
}
(async () => {
  await waitOneSec();
})();
```

在 ES2015 模块出现之前，CommonJS 一直是 Node.js 模块标准。

### ES2015 模块 (ESM)

ES2015 (ES6) 提出了一种原生 JavaScript 模块标准。

ES2015 模块内部的所有内容默认都是私有的，并在严格模式下运行（无需 'use strict'）。公共属性、函数和类使用 export 公开。例如：

```
// lib.js
export const PI = 3.1415926;

// add values
export function sum(...args) {
  log('sum', args);
  return args.reduce((num, tot) => tot + num);
}

// multiply values
export function mult(...args) {
  log('mult', args);
  return args.reduce((num, tot) => tot * num);
}

// private logging function
function log(...msg) {
  console.log(...msg);
}
```

或者，单个 export 语句可以声明一个或多个公共项。例如：

```
// lib.js
const PI = 3.1415926;

// add values
function sum(...args) {
  log('sum', args);
  return args.reduce((num, tot) => tot + num);
}

// multiply values
function mult(...args) {
  log('mult', args);
  return args.reduce((num, tot) => tot * num);
}

// private logging function
function log(...msg) {
  console.log(...msg);
}

export { PI, sum, mult };
```

import 语句使用以下任一方式包含 ES 模块：

- 相对 URL（以 ./ 或 ../ 开头）
- 完全限定的 URL（例如 file:///home/path/lib.js）
- 安装后的 npm 包名（express, chalk 等）

### 导入外部 URL

Deno 和浏览器 JavaScript 可以从其他域导入 URL：

```
import { someFunction } from 'https://example.com/lib.js';
```

Node.js 不支持此功能，但将在未来版本中推出。您可以使用 HTTPS 加载器，尽管它比磁盘访问慢，模块不会被缓存，并且存在安全隐患。

所有 ES 模块及其子模块在脚本执行前都会被解析并导入一次。无论它们在脚本中的哪个位置声明都无关紧要。

您可以导入特定的命名项：

```
import { sum, mult } from './lib.js';
```





```javascript
console.log( sum(1,2,3,4) ); // 10
console.log( mult(1,2,3,4) ); // 24
```

或者，导入可以被别名以解决命名冲突：

```javascript
import { sum as addAll, mult as multiplyAll } from './lib.js';
console.log( addAll(1,2,3,4) ); // 10
console.log( multiplyAll(1,2,3,4) ); // 24
```

或者，所有公共项目可以导入到命名空间变量中：

```javascript
import * as lib from './lib.js';
console.log( lib.PI ); // 3.1415926
console.log( lib.add(1,2,3,4) ); // 10
console.log( lib.mult(1,2,3,4) ); // 24
```

只有一个要导出项目的模块可以设置默认值。例如：

```javascript
// moduleWithDefault.js
export default function() { ... };
```

或：

```javascript
// moduleWithDefault.js
function x() { ... };
export default x;
```

默认值导入时不使用花括号，可以使用任何名称。例如：

```javascript
import myDefault from './moduleWithDefault.js';
```

这实际上与以下内容相同：

```javascript
import { default as myDefault } from './moduleWithDefault.js';
```

可以使用 import() 函数进行动态模块加载（可能来自生成的值），该函数返回一个 promise。例如：

```javascript
const script = `./script${ Math.round(Math.random() * 3) }.js`
randomImport = await import(script);
```

这会影响性能并使代码验证变得困难。只有在没有其他选择时才使用 import() 函数——例如，导入的脚本在应用程序启动后创建。

Node.js 17 及更高版本也支持使用 import() 函数进行 JSON 加载和解析：

```javascript
import data from './data.json' assert { type: 'json' };
```

最后，ESM 支持顶级 await。例如：

```javascript
function waitOneSec() {
  return new Promise(
    (resolve) => setTimeout(resolve, 1000)
  );
}
await waitOneSec();
```

### CommonJS 和 ES2015 模块的比较

CommonJS 和 ES2015 模块语法表面上相似，但工作方式不同：

- 每个 CommonJS require 引用的文件在执行期间按需动态加载。
- 每个 ESM import 引用的 URL 会被提升并预解析以解析进一步的导入。这发生在你的代码执行之前。不直接支持或推荐动态导入模块。

考虑这个 ES2015 模块：

```javascript
// ESM two.mjs
console.log('running two');
export const hello = 'Hello from two';
```

它被这个脚本导入：

```javascript
// ESM one.mjs
console.log('running one');
import { hello } from './two.mjs';
console.log(hello);
```

运行 node one.mjs 时的输出是：

```
running two
running one
hello from two
```

现在考虑这个 CommonJS 模块：

```javascript
// CommonJS two.cjs
console.log('running two');
module.exports = 'Hello from two';
```

它被这个脚本 require：

```javascript
// CommonJS one.cjs
console.log('running one');
const hello = require('./two.cjs');
console.log(hello);
```

运行 node one.cjs 时的输出是：

```
running one
running two
hello from two
```

**在某些应用程序中，执行顺序至关重要——如果在同一文件中混合使用 ES2015 和 CommonJS 模块会发生什么？**

ESM 支持花了几年时间才在 Node.js 中实现。采用了以下方法来解决潜在的兼容性问题：

- CommonJS 是默认值（或在 package.json 中设置 "type": "commonjs"）。
- 任何带有 .cjs 扩展名的文件都作为 CommonJS 解析。
- 任何带有 .mjs 扩展名的文件都作为 ESM 解析。
- 运行 node --input-type=module index.js 将入口脚本解析为 ESM。
- 在 package.json 中设置 "type": "module" 将入口脚本解析为 ESM。

### 在 ES2015 中导入 CommonJS 模块

Node.js 可以将 CommonJS 模块导入 ESM 文件。例如：

```javascript
import lib from './lib.cjs';
```

这通常工作良好，当出现问题时，Node.js 会提供语法建议。

### 在 CommonJS 中 require ES2015 模块

你不能在 CommonJS 文件中 require ES 模块。ESM 模块异步加载，因此与 CommonJS 中的同步加载和执行不兼容。

解决此问题的一种方法是使用动态 import() 函数，它按需加载模块：

```javascript
// CommonJS script
(async () => {
const lib = await import('./lib.mjs');
// ... use lib ...
})();
```

或者，esm 包提供了一种在 CommonJS 中导入 ESM 代码的方法。

本章的视频演示了如何互换使用 CommonJS 和 ESM 模块。

### 在浏览器中使用 ES2015 模块

本节并非特定于 Node.js，但如果你正在开发一个同时在客户端和服务器端工作的跨平台 JavaScript 库（它是同构的），这可能会很有用。

浏览器异步加载 ES 模块，并推迟执行直到 DOM 准备就绪。它们按每个 `<script>` 标签指定的顺序运行：

```html
<script type="module" src="./runsfirst.js"></script>
<script type="module" src="./runssecond.js"></script>
```

或按内联导入指定：

```html
<script type="module">
import { something } from './somewhere.js';
// ...
</script>
```

不支持 ESM 的浏览器不会加载带有 type="module" 属性的脚本。支持 ESM 的浏览器不会加载带有 nomodule 属性的脚本：

```html
<script type="module" src="runs-when-ESM-supported.js"></script>
<script nomodule src="runs-when-ESM-is-not-supported.js"></script>
```

模块必须使用 MIME 类型 application/javascript 或 text/javascript 提供。如果模块可以从另一个域导入，还必须设置 CORS 标头，例如 Access-Control-Allow-Origin: *。

### 总结

Node.js 中的模块情况可能令人困惑。它已经发展到这样的地步：

- 一些库是 CommonJS
- 一些库是 ESM
- 一些库同时为 CommonJS 和 ESM 提供构建版本

几年来，CommonJS 是唯一的选择。将大型项目转换为 ESM 的好处很小，尤其是当它使用存在兼容性问题的旧模块时。

向前看，ES2015 模块语法是浏览器和 Deno 运行时中实现的 JavaScript 标准。就我个人而言，我喜欢 CommonJS，但我建议为新的 Node.js 项目使用 ES 模块。本课程中的所有示例都使用 ES 模块。将 CommonJS 模块导入 ESM 通常是可能的，但如果出现问题，您可能需要考虑替代包。

有关更多信息，请参阅：

- MDN 上的 JavaScript 模块
- nodejs.org 上的 CommonJS 模块
- nodejs.org 上的 ECMAScript 模块

### 测验

1. Node.js 原生支持以下模块语法：

- a. CommonJS 和 ECMAScript 模块
- b. CommonJS 和 AMD
- c. ECMAScript 模块和 UMD
- d. AMD 和 UMD

2. CommonJS 使用哪种语法来声明和使用公共模块函数？

- a. export 和 import
- b. module.exports 和 import
- c. module.exports 和 require
- d. export 和 require

3. ES 模块使用哪种语法来声明和使用公共函数？

- a. export 和 import
- b. module.exports 和 import
- c. module.exports 和 require
- d. export 和 require

4. 以下哪项是正确的？

- a. CommonJS 和 ESM 运行方式相同
- b. 通常可以在 ESM 中导入 CommonJS 模块
- c. 通常可以在 CommonJS 中 require ES 模块
- d. 以上全部

5. import() 函数：

- a. 可以将 ES 模块导入 CommonJS
- b. 可以在应用程序启动后动态加载 ES 模块
- c. 返回一个 promise
- d. 以上全部

## 第 9 章：Node.js 中的异步编程

本章讨论了 JavaScript 中异步编程的优点和挑战。异步概念在其他语言中很少见，但在 Node.js 中无法避免。

你可能在客户端 JavaScript 中编写过异步事件处理函数。这些函数应该运行迅速，页面不会长时间保持打开；一个错误可能会给单个用户带来问题，但重新启动浏览器或重新加载页面就能修复。然而，你的 Node.js 应用是 _所有_ 用户的中心访问点，并且必须在不重新启动的情况下保持活跃。一个小的异步错误可能会导致最终使应用程序崩溃的内存泄漏。

这是开发者从其他语言迁移时最大的困惑原因之一，所以 _请不要跳过本章_！异步编程可能看起来很复杂，但一些指南将帮助你避免常见陷阱。

### 单线程非阻塞 I/O 事件循环是什么？

想象你独自经营一家披萨餐厅。你接收所有订单并制作所有披萨，但一次只能处理一项任务。你接到第一个订单，然后准备面团（20 分钟），添加配料（20 分钟），把它放进烤箱，看着它烘烤（20 分钟），然后端给顾客。整个过程需要一小时；然后你就可以接另一个订单了。





![](img/d4731c5479f6bfd1ada49d65047b9e4c_152_0.png)

为了让餐厅更高效，你雇佣了三位厨师：一位负责制作面团，一位负责添加配料，一位负责烘烤。厨师们在不同的厨房，无法互相交流，但他们会在各自的特定任务完成后向你汇报。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_153_0.png)

制作一张披萨仍然需要一小时（尽管三位厨师一起每小时可以制作三张披萨）。重要的是，你不再参与烹饪过程。你向厨师传递指令，并在他们完成工作时收到提醒。你可以随时接收客户订单。

JavaScript 和 Node.js 都是单线程的：运行时一次只能做一件事。这就像只有一位厨师的餐厅，不同之处在于 JavaScript 将输入和输出操作卸载到操作系统内核（其他并行运行的“厨师”）。Node.js 应用可能会启动文件写入、数据库读取或 HTTP 请求，但它不会等待该操作完成。相反，它会请求在操作完成且成功或错误数据可用时运行一个回调函数。

### 回调函数实战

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

### 函数必须 100% 同步或 100% 异步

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

### 回调地狱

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

### Promise

Promise 对象表示异步操作最终完成或失败及其结果值。Promise 提供了更清晰的语法，使串行异步调用的链式调用更加容易。开发者还可以避免前几节中提到的回调问题。

Promise 在 ES6/2015 中引入，是语法糖；回调


仍在底层使用。要使函数异步，必须立即返回一个 Promise 对象。Promise 构造函数接收两个回调函数作为参数：

- resolve：处理成功完成时运行的函数
- reject：发生错误时运行的函数

对于我们的 wait() 函数，可以将其重写为返回一个 promise，在超时后调用 resolve(ms)，或在传入无效 ms 参数时调用 reject(error)：

```javascript
// wait for ms milliseconds
function pWait(ms) {
  ms = parseFloat(ms);
  return new Promise((resolve, reject) => {
    if (!ms || ms < 1 || ms > 3000) {
      reject(new RangeError('Invalid ms value'));
    } else {
      setTimeout(resolve, ms, ms);
    }
  });
}
```

### util.promisify()

util.promisify() 将任何以错误作为第一个参数的基于回调的函数转换为 promise。与其重写 wait()，不如创建一个名为 pwait() 的 Promise 化替代函数：

```javascript
import { promisify } from 'util';
const pwait = promisify(wait);
```

任何返回 promise 的对象都可以有：

- then() 方法，接收一个函数，该函数获取上一个 resolve() 的结果
- catch() 方法，接收一个函数，当任何 reject() 返回错误时运行该函数
- finally() 方法，无论结果如何都在末尾调用

```javascript
pWait(100)
.then(ms => console.log(`waited ${ms}ms`))
.catch(err => console.log(err))
.finally(() => console.log('all done'));
```

每个 .then() 函数可以返回一个值或另一个 promise，以便可以链式调用顺序异步函数。例如：

```javascript
pWait(100)
.then(ms => {
  console.log(`waited ${ms}ms`);
  return pWait(ms + 100);
})
.then(ms => {
  console.log(`waited ${ms}ms`);
  return pWait(ms + 100);
})
.then(ms => {
  console.log(`waited ${ms}ms`);
})
.catch(err => {
  console.log(err);
});
```

![](img/d4731c5479f6bfd1ada49d65047b9e4c_162_0.png)

### then() 函数已 Promise 化

上面代码中的最后一个 then() 运行一个同步函数，但 JavaScript 会自动将其转换为基于 promise 的异步函数，以便在需要时可以追加更多 then() 方法。

### 并行 Promise

上面的示例逐个执行每个异步函数调用。只有在一个函数的结果作为下一个函数的输入时，这才是必要的。

你经常会遇到需要多个异步函数但它们之间互不相关的情况。例如，给定一个书 ID（如 ISBN），你想要：

- 从本地数据库检索书籍信息，如标题、作者等（getBook(ID)）
- 调用库存控制系统 API 以确定有多少本书可用（getStock(ID)）
- 从出版商获取最新建议零售价（getPrice(ID)）

假设每个函数都返回一个 promise，其中 resolve() 返回一个信息对象。

下面的 promise 链可行但效率低下，因为每个调用都一个接一个地发生：

```javascript
// book data object
const bookData = { id: 123 };

getBook(bookData.id)
.then(book => {
    bookData.title = book.title;
    bookData.author = book.author;
    bookData.description = book.description;
})
.then(() => getStock(bookData.id))
.then(stock => {
    bookData.stock = stock;
})
.then(() => getPrice(bookData.id))
.then(price => {
    bookData.price = price;
})
.catch(err => {
  console.log(err);
});
```

更好的选择是 Promise.all()，它接受一个 promise 数组，并行运行每个 promise，并返回一个新的外层 promise，其中 resolve() 按相同顺序返回输出值数组。此代码的速度与最慢的函数一样快：

```javascript
// book data object
const bookData = { id: 123 };
Promise.all([
  getBook(bookData.id),
  getStock(bookData.id),
  getPrice(bookData.id)
])
.then(result => {
  bookData.title = result[0].title;
  bookData.author = result[0].author;
  bookData.description = result[0].description;
  bookData.stock = result[1];
  bookData.price = result[2];
})
.catch(err => {
  console.log(err);
});
```

只要任何单个 promise 的 reject() 运行，就会触发 .catch()，因此任何挂起的 promise 都会中止。

类似选项包括：

- Promise.allSettled()

运行数组中的所有 promise，并等待直到每个 promise 都 resolved 或 rejected。返回数组中的每个项都是一个带有 .status 属性（'fulfilled' 或 'rejected'）和带有返回值的 .value 属性的对象。

- Promise.any()

运行数组中的所有 promise，但一旦第一个 promise resolved 就立即 resolved。返回一个单一值。

- Promise.race()

运行数组中的所有 promise，但一旦第一个 promise resolved 或 rejected 就立即 resolved 或 rejected。返回一个单一值。

### Promise 问题

Promise 有助于防止回调地狱，但我最初觉得它们很令人困惑，而且很容易搞乱 .then()/.catch() 链语法。你还应该注意，整个 promise 链都是异步的，因此任何使用一系列 promise 的函数都应该返回它自己的 promise（或者它可能会运行一个回调来混淆其他开发人员！）

### async/await

ES2017 引入了 async 和 await 关键字，使得可以用更清晰、更明确的语法编写基于 promise 的异步行为。同样，它们更多是语法糖，但它们让 promise 更甜美。

进行三次连续 pWait() 调用的 promise 链很长且难以阅读：

```javascript
pWait(100)
.then(ms => {
  console.log(`waited ${ms}ms`);
  return pWait(ms + 100);
})
.then(ms => {
  console.log(`waited ${ms}ms`);
  return pWait(ms + 100);
})
.then(ms => {
  console.log(`waited ${ms}ms`);
})
.catch(err => {
  console.log(err);
});
```

这是使用 await 的等效代码：

```javascript
try {
  const p1 = await pWait(100);
  console.log(`waited ${p1}ms`);
  const p2 = await pWait(p1 + 100);
  console.log(`waited ${p2}ms`);
  const p3 = await pWait(p2 + 100);
  console.log(`waited ${p3}ms`);
} catch(err) {
  console.log(err);
}
```

在任何基于 promise 的异步函数之前放置 await 关键字，JavaScript 解释器将看起来 _等待_ 直到它 resolved 或 rejected。语法更清晰，看起来很像一系列同步函数调用。

上面的代码是顶层 await，因为它不包含在函数中。这在 ES2015 模块中有效，但在 CommonJS 中无效，你必须将其包装在异步立即调用函数表达式（IIFE）中：

```javascript
(async () => {
  try {
    const p1 = await pWait(100);
    console.log(`waited ${p1}ms`);
    const p2 = await pWait(p1 + 100);
    console.log(`waited ${p2}ms`);
    const p3 = await pWait(p2 + 100);
    console.log(`waited ${p3}ms`);
  } catch(err) {
    console.log(err);
  }
})();
```

任何包含一个或多个 await 语句的函数都必须在前面加上 async 以指示它是异步的。实际上，这将其转换为基于 promise 的函数：

```javascript
// async function
async function waitSeries(ms) {
  try {
    const p1 = await pWait(ms);
    console.log(`waited ${p1}ms`);

    const p2 = await pWait(p1 + 100);
    console.log(`waited ${p2}ms`);

    const p3 = await pWait(p2 + 100);
    console.log(`waited ${p3}ms`);
  } catch(err) {
    console.log(err);
  }
}

// top-level await to run the async function
await waitSeries(100);
```

### Promise.all() 仍然必要

Promise.all() 和类似函数没有 async/await 等价物。但是，async 函数返回一个 promise，因此可以将它们传递给处理数组。

### try/catch 很丑陋

如果你省略 try/catch 且当前 await 被 rejected，async 函数会静默退出。除非你能检查错误类型，否则无法知道哪个 await 触发了问题，因此可能需要多个 try/catch 块。

你可以考虑使用高阶函数来捕获错误，当它们可以以相同方式处理时。例如：

```javascript
// async function
async function waitSeries(ms) {
  const p1 = await pWait(ms);
  console.log(`waited ${p1}ms`);

  const p2 = await pWait(p1 + 100);
  console.log(`waited ${p2}ms`);

  const p3 = await pWait(p2 + 100);
  console.log(`waited ${p3}ms`);
}

// higher-order function handle errors
function catchErrors(fn) {
  return function(...args) {
    return fn(...args).catch(err => {
      console.log('ERROR', err);
    });
  };
}

// top-level await
await catchErrors(waitSeries)(100);
```

这是否会产生更易读的代码是另一回事。

### 同步循环中的异步 Await

谨慎在 forEach() 等循环方法中使用 await，这些方法接收一个函数。循环是同步的，即使它们调用的函数是异步的，循环也会继续运行。考虑这个示例：

```javascript
const ms = [100, 200, 300];
let totalWait = 0;
```


ms.forEach(async i => {
    console.log(i);
    const w = await pWait(i);
    console.log(`waited ${w}ms`);
    totalWait += w;
});
console.log(`total wait time: ${totalWait}ms`);

您可能希望看到以下输出：

```
100
waited 100ms
200
waited 200ms
300
waited 300ms
total wait time: 600ms
```

实际结果令人惊讶，如下图所示。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_169_0.png)

循环的每次迭代都不会等待其完成。如果下一次调用需要依赖上一次 await 的结果，这将是一个问题。

可能需要使用标准的 for()、while() 和异步迭代器循环。上述代码可以这样修复：

```
const ms = [100, 200, 300];
let totalWait = 0;
```

```
for (let i = 0; i < ms.length; i++) {
 console.log(ms[i]);
 const w = await pWait(ms[i]);
 console.log(`waited ${w}ms`);
 totalWait += w;
}
console.log(`total wait time: ${totalWait}ms`);
```

结果如下图所示。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_170_0.png)

### 练习

编写一个小型应用程序，使用以下 REST URL 请求从 Open Trivia 数据库获取三个随机问题：

- 通用知识：
  https://opentdb.com/api.php?type=multiple&amount=1&category=9
- 计算机：
  https://opentdb.com/api.php?type=multiple&amount=1&category=18
- 小工具：
  https://opentdb.com/api.php?type=multiple&amount=1&category=30

### HTTP 请求

除非您使用的是 Node.js 18 或更高版本（它提供原生 Fetch() API），否则需要使用第三方 HTTP 请求模块，例如 [node-fetch](#)。

将问题数据格式化为单个数组，并以 JSON 格式输出到名为 questions.json 的文件中。

为了加分，通过并行运行所有 URL 请求来使您的应用程序更高效。

本章的[视频](#)演示了一个解决方案。

### 总结

异步编程需要一些时间来理解，而且会让你措手不及。以下提示将帮助你编写更健壮的 Node.js 应用程序。

- 确保 JavaScript 函数运行迅速且不阻塞事件循环。
- 将回调函数传递给异步函数，以便在操作完成时调用它们。
- 回调函数的第一个参数必须是错误对象或字符串消息。
- 始终确保在回调运行后函数返回。
- 异步函数必须 100% 异步：任何路径都不应导致立即回调。如有必要，将回调传递给 `setImmediate()` 以在事件循环的下一次迭代期间运行。
- 学习如何创建自己的 Promise 函数，或使用 `util.promisify()` 从基于回调的函数创建它们。
- 可以在 async 函数中等待 Promise 完成。
- 尽可能使用 `Promise.all()` 或 `Promise.allSettled()` 等选项并行运行 Promise。

有用链接：

- [Node.js 事件循环](#)
- 不要阻塞事件循环（或工作线程池）
- MDN Promise 文档
- MDN async 和 await
- 第 11 章，*JavaScript: Novice to Ninja* 中的“Promises”和“Async functions”部分
- 《JavaScript: The New Toys》的第 8 和 9 章

### 测验

- 1. 回调函数：
  - a. 在操作开始前运行
  - b. 调用异步函数
  - c. 在异步操作完成时被调用
  - d. 以上全部

- 2. 异步函数：
  - a. 在稍后完成
  - b. 允许随后的 JavaScript 命令执行
  - c. 可以使用回调、Promise 或 async 实现
  - d. 以上全部

- 3. Node.js 事件循环：
  - a. 当有未完成的定时器或回调时重新运行
  - b. 运行异步函数
  - c. 是回调的另一个名称
  - d. 以上都不是

- 4. Promise 对象通过运行以下内容完成：
  - a. 一个 resolve 或 reject 函数
  - b. 一个 fulfilled 或 error 函数
  - c. 一个 resolve 或 error 函数
  - d. 一个 fulfilled 或 reject 函数

- 5. async 函数：
  - a. 可以使用 await 调用基于 Promise 的函数
  - b. 返回一个 Promise
  - c. 使用 try/catch 块处理错误
  - d. 以上全部

## 第 10 章：使用数据库存储

前几章解释了影响所有 Node.js 应用程序的编程实践。本章将这些基础应用于使用 MongoDB 和 MySQL 等数据库解决方案进行数据存储的特定挑战。

Web 应用程序通常需要在页面加载和应用程序重启之间持久保存数据。请考虑 WordPress 等内容管理系统：它存储文章、元数据、媒体、用户配置文件、评论、设置、插件配置等。多个用户可以随时登录以查看和更新内容。

数据持久性最常见的解决方案是 MongoDB、MySQL 或 PostgreSQL 等数据库。所有数据库系统的目的相同：提供快速且频繁地存储和查询数据的能力。它们在实现这些目标的方式上有所不同。

### 要跳过吗？

数据库可能不是最令人兴奋的话题，但它是前端和后端工程之间最显著的差异之一。您可以跳过关于特定系统的章节，但如果没有一些数据库知识，后面的章节将更难以理解。

### 数据库驱动的 Web 应用程序示例

以下部分解释了如何创建一个网页点击计数器服务。您的祖父母会告诉您它们在 1990年代有多受欢迎。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_175_0.png)

使用此服务的页面包含一个图像：

```html
<img src="http://localhost:8001/hit.svg" alt="hits"
referrerpolicy="unsafe-url" />
```

（请注意，现代浏览器需要 referrerpolicy 以便在 HTTP 标头中发送引荐信息。）

图像由 Node.js Express 应用程序返回，该应用程序：

- 1. 从请求的 referer HTTP 标头中提取页面 URL。
- 2. 使用 MD5 算法清理并将 URL 转换为 32 字符哈希。因此，无论 URL 有多长，都会解析为 32 字符字符串。（理论上，两个不同的 URL 可能生成相同的哈希，但几十亿年内不太可能发生。）
- 3. 将哈希与用户的 IP 地址、用户代理字符串和当前日期/时间一起存储在新数据库记录中。
- 4. 计算数据库中对哈希的所有引用。
- 5. 生成并返回带有该计数的 SVG 图像。

代码目录中提供了三个应用程序：

- 1. 使用原生 mongodb 驱动程序的 MongoDB 版本（请参见下面的“MongoDB”部分）。
- 2. 使用原生 mysql2 驱动程序的 MySQL 版本（请参见下面的“MySQL”部分）。
- 3. Sequelize ORM 版本（请参见下面的“Sequelize ORM”部分）。

这也使用 mysql2 连接到 MySQL 数据库，但您不会直接使用它。

这三个应用程序都使用相同的 Node.js 代码，除了 lib/pagehit.js 文件，该文件与特定数据库通信以添加和查询记录。

不可能描述每个数据库中的每个选项，但此示例代码在开发您自己的应用程序时可以提供一个开端。

### 安装和配置数据库软件

您可以在 Linux、macOS 和 Windows 上下载、安装和配置 MySQL、MongoDB 或任何其他数据库。这超出了本课程的范围，所以请做好花费数小时的准备。

一个更简单的选择是 [Docker]。这通常笼罩在神秘之中，但 Docker 提供了一种在几分钟内下载、安装和配置预构建应用程序的方法。在您的系统上[安装 Docker]，然后按照以下步骤运行 MySQL、MongoDB 和 [Adminer 数据库客户端]。点击计数器服务作为您设备上的 Node.js 应用程序运行，并连接到此数据库。

### MongoDB

[MongoDB] 是一种流行的 NoSQL 数据库，它与 Node.js 的关联方式类似于 MySQL 通常与 PHP 配对。MongoDB 将类 JSON 的文档分组到一个或多个集合（类似于表）中，并使用类似 JavaScript 的对象实现查询。

**NoSQL** 已成为不遵循 SQL 约定的任何数据库的统称（请参见下面的“MySQL”部分）。通常，NoSQL 数据库实现的规则较少。鼓励重复（反规范化）数据，无需定义数据结构、默认值、约束或关系。

NoSQL 软件和存储机制各不相同。一些提供基本的键值对。一些使用 JSON 文档。其他则是特定用例，例如用于内存缓存的 [Redis] 和用于搜索引擎索引的 [Elasticsearch]。





当数据更加有机且关系较为松散时，NoSQL 数据库非常实用。考虑一个存储个人联系人电话号码的地址簿：

- 你可以在 SQL 数据库中分配一个电话字段，但这过于限制：联系人可能有家庭、工作和手机号码。为某些联系人分配三个电话字段会很浪费，但对另一些联系人来说又不够。单独的电话表是最灵活的选项，但这会增加复杂性。

- 在 NoSQL 数据库中，电话号码可以定义为与联系人关联的无限对象数组。例如：

```
{
  "firstName": "Contact",
  "lastName": "One",
  "telephone": [
    { "home": "1-01234567890" },
    { "work": "2-01234567890" },
    { "iPhone": "3-01234567890" },
    { "Android phone": "4-01234567890" },
    { "Test phone": "5-01234567890" }
  ]
}
```

### 启动 MongoDB 应用程序

要使用基于 MongoDB 的应用程序，请导航到 pagehit-mongodb 目录，并使用 docker-compose up 启动 MongoDB 和 Adminer 客户端。

#### 使用自己的 MongoDB 安装？

数据库配置参数在项目的 .env 文件中定义。它配置 Docker，Node.js 应用程序使用 dotenv 模块读取它。

如果你使用自己的 MongoDB 安装，请编辑 .env 文件并相应更改配置参数。在大多数情况下，只需更改 root 用户的密码（MONGO_INITDB_ROOT_PASSWORD）。

在另一个终端中，安装 package.json 中引用的 Node.js express、mongodb 和 dotenv 依赖项：

```
npm install
```

然后启动页面命中应用程序：

```
npm start
```

最后，在另一个终端中启动 Web 服务器，以便你可以加载测试页面：

```
npx small-static-server 8888 ./test
```

你现在有四个服务在运行：

- • MongoDB 数据库位于 http://localhost:27017
- • Adminer 数据库客户端位于 http://localhost:8080/
- • 页面命中服务位于 http://localhost:8001/
- • 测试页面 Web 服务器位于 http://localhost:8888/

如果端口冲突，可以在 .env 文件中定义不同的端口。

访问 http://localhost:8888/page1.html 或 http://localhost:8888/page2.html 查看页面计数器。刷新并观察计数器增加。

你可以使用 http://localhost:8080/ 上的 Adminer 面板查看数据库数据。使用 .env 中指定的凭据登录：

- • 系统：MongoDB
- • 服务器：host.docker.internal（如果不使用 Docker Desktop，则为你的网络 IP 地址）
- • 用户名：root
- • 密码：rootuserpw
- • 数据库：pagehitmongo

语言：英语

Adminer 4.8.1

### 登录

| 系统 | MongoDB (alpha) |
| --- | --- |
| 服务器 | host.docker.internal |
| 用户名 | root |
| 密码 | ****** |
| 数据库 | pagehitmongo |

登录 ☐ 永久登录

点击 hit 集合，然后点击 **选择数据**。

### 选择：hit

MongoDB (alpha) » host.docker.internal » pagehitmongo » 选择：hit

Adminer 4.8.1

数据库：pagehitmongo

hit

选择数据   显示结构   新建项目

选择   搜索   排序   限制 50   文本长度 100   操作 选择

| 修改 | _id | hash |
| --- | --- | --- |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c205195aa6cf40f48e066c") | ca0f845cc72addfac4e0d4589e668b5 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c205495aa6cf40f48e0667") | ca0f845cc72addfac4e0d4589e668b5 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c205495aa6cf40f48e0668") | ca0f845cc72addfac4e0d4589e668b5 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c205595aa6cf40f48e0669") | ca0f845cc72addfac4e0d4589e668b5 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c206195aa6cf40f48e066a") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c206195aa6cf40f48e066b") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c206195aa6cf40f48e066c") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061a95aa6cf40f48e066d") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e066e") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e066f") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e0670") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e0671") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c2061b95aa6cf40f48e0672") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c21b9a496fa09d4678765") | 950d58bcc99693b6d4db380477684 |
| ☐ ✎ | MongoDB\BSON\ObjectId("61c21b9a496fa09d4678767") | 950d58bcc99693b6d4db380477684 |

全部结果 - 16 行   修改   已选 (0)   导出 (16)
保存   编辑   克隆   删除

导入

观看本章视频，查看代码实际运行效果。

### MongoDB 功能

lib/pagehit.js 文件处理所有 MongoDB 功能。它加载所需模块，并使用 dotenv 模块从 .env 文件中提取配置参数：

```
import dotenv from 'dotenv';
import { MongoClient } from 'mongodb';
import httpReferrer from './httpreferrer.js';

// load .env configuration
dotenv.config();
```

你需要一个 Node.js 包来与数据库通信。这些通常被称为数据库 **客户端、连接器或驱动程序**，这里使用的是 MongoDB 原生驱动程序。它提供用于构建和执行任何 MongoDB 命令的低级方法。

将连接字符串传递给 MongoClient 驱动程序构造函数，它设置数据库用户的名称、密码、主机和端口。调用异步 .connect() 方法来建立连接：

```
// connect to MongoDB
const client = new MongoClient(
  `mongodb://${process.env.MONGO_INITDB_ROOT_USERNAME}:${
    process.env.INITDB_ROOT_PASSWORD
  }@${process.env.MONGO_INITDB_HOST}:${
    process.env.MONGO_INITDB_PORT
  }/`,
  { useNewUrlParser: true, useUnifiedTopology: true }
);

await client.connect();
```

然后代码连接到特定数据库（pagehitmongo）并引用 hit 集合以供后续使用（**集合**是一组类似 JSON 的文档）：

```
const db = client.db(process.env.MONGO_INITDB_DATABASE),
hit = db.collection('hit');
```

MongoDB 允许你在不预先描述数据的情况下，将数据任意添加到集合中的文档（虽然可以定义架构以便从数据验证中受益）。但是，你应该为经常查询的值建立索引，以使搜索更快、更高效。

### 什么是数据库索引？

索引是按特定顺序排列的一个或多个字段中数据的列表——很像书中的索引。例如，每个人注册时可能会创建许多用户记录。当有人登录时，你必须通过其电子邮件地址定位用户记录：

- 没有索引，数据库必须逐个搜索每个用户记录，直到找到正确的电子邮件。
- 在电子邮件字段上按升序字母顺序建立索引，数据库可以快得多地定位匹配记录。

索引应用于经常查询的字段。很想在每个字段上创建索引，但添加得越多，写入新记录和更新所有索引所需的时间就越长。

hit 集合在 URL 哈希和时间上创建了索引。每次启动应用程序时都会运行，但在首次尝试后会被忽略：

```
// add collection index
await hit.createIndex({ hash: 1, time: 1 });
```

lib/pagehit.js 导出一个默认异步函数。它从引用页面的 URL 生成哈希，但当未找到引用来源时返回 null：

```
// count handler
export default async function(req) {
	// hash of referring URL
	const hash = httpReferrer(req);

// no referrer?
if (!hash) return null;
```

然后确定浏览器的 IP 地址 (ip)、用户代理 (ua) 和访问时间 (time)：

```
// fetch browser IP address and user agent
const ipRe = req.ip.match(/(?:\d{1,3}\.){3}\d{1,3}/),
ip = ipRe?.[0] || null,
ua = req.get('User-Agent') || null,
time = new Date();
```

此数据使用 `insertOne()` 方法作为新文档添加到 hit 集合中。默认情况下，所有 MongoDB 文档也会向每个文档添加唯一的 `_id`：

```
try {
// store page hit
await hit.insertOne({ hash, ip, ua, time });
```

然后返回具有相同哈希的所有文档的计数：

```
// fetch page hit count
return await hit.countDocuments({ hash });
```

如果任何数据库操作失败，将抛出错误：

```
}
catch (err) {
throw new Error('DB error', { cause: err });
}
}
```

主 index.js 脚本加载此模块：

```
import pagehit from './lib/pagehit.js';
```

它在中间件函数中使用它，该函数将 `req.count` 设置为返回的页面计数。这可供后续 (`next()`) 中间件函数使用，但任何错误都会立即终止请求：



// page hit count middleware
app.use(async (req, res, next) => {
  try {
    req.count = await pagehit(req);
    if (req.count) {
      next();
    } else {
      res.status(400).send('No referrer');
    }
  } catch(err) {
    res.status(503).send('Pagehit service down');
  }
});
```

定义了一个单一的 /hit.svg 路由，它返回包含 req.count 值的 SVG 图像：

```
// SVG counter response
app.get('/hit.svg', (req, res) => {
  res
    .set('Content-Type', 'image/svg+xml')
    .send(`<svg xmlns="http://www.w3.org/2000/svg" width="${String(req.count)}" height="1em"><text x="50%" y="75%" font-family="sans-serif" font-size="1em" text-anchor="middle" dominant-baseline="middle">${req.count}</text></svg>`);
});
```

一旦 SVG 返回给调用的浏览器，响应即结束。

### 停止 MongoDB 应用程序

在各自的终端中按 Ctrl/Cmd + c 停止 Node.js 页面命中应用程序和测试页面服务器。从同一项目目录，使用 docker-compose down 停止 MongoDB 数据库和 Adminer 客户端。

### MySQL

MySQL 是一种流行的 SQL 数据库。SQL（结构化查询语言）是用于在关系数据库管理系统（RDBMS）中管理数据的标准。数据存储在表中，理想情况下应在一个位置定义且不重复（称为**规范化**）。

考虑一个书店库存。每本书都有 ID、标题、作者和出版社，并作为新行（记录）添加到书籍表中：

| id | 标题 | 作者 | 出版商 |
|---|---|---|---|
| 1 | Node.js 简介 | Craig Buckler | SitePoint |
| 2 | Web 性能入门 | Craig Buckler | SitePoint |
| 3 | DevTool 秘籍 | Craig Buckler | SitePoint |
| 4 | 使用 JavaScript 学习编程 | Darren Jones | SitePoint |

一位作者和出版社可以拥有多本书。与其重复相同的值，不如创建作者和出版社表，其中每条记录都有唯一 ID。

以下是作者表：

| id | 姓名 | 国家 |
|---|---|---|
| 2 | Craig Buckler | 英国 |
| 3 | Darren Jones | 英国 |

以下是出版社表：

| id | 名称 | 国家 |
|---|---|---|
| 1 | SitePoint | 澳大利亚 |

您可以在书籍表中引用这些 ID：

| id | 标题 | 作者 ID | 出版商 ID |
|---|---|---|---|
| 1 | Node.js 简介 | 2 | 1 |
| 2 | Web 性能入门 | 2 | 1 |
| 3 | DevTool 秘籍 | 2 | 1 |
| 4 | 使用 JavaScript 学习编程 | 3 | 1 |

如果出版社更改名称或地址，您可以更新出版社表中的数据，而不会影响相关的书籍记录。

SQL 简要概述：

- 在存储数据之前，必须先定义数据库表结构。
- SQL 提供了简单的声明式 CRUD 操作，例如 INSERT、SELECT、UPDATE 和 DELETE，但功能足够强大，可以处理复杂操作。
- 查询可以 JOIN 表格，以在单个命令中检查相关数据。
- 可以强制执行数据完整性和关系。例如，如果作者有一本或多本书，则无法删除该作者。
- 大多数系统可以将多个更新封装到单个事务中。如果某个操作失败，数据将回滚到第一个更新之前的状态。
- SQL 是一个相当宽松的标准。关系数据库管理系统中实现了类似的语法，但功能和语法可能有所不同。
- SQL 最初构想于 20 世纪 70 年代初，因此软件、工具、文档和资源非常丰富。

其他流行的 SQL 数据库包括 MariaDB、PostgreSQL、SQLite、Microsoft SQL Server 和 Oracle。

### 启动 MySQL 应用程序

要使用基于 MySQL 的应用程序，请导航到 pagehit-mysql 目录，并使用 docker-compose up 启动 MySQL 和 Adminer 客户端。

### 您自己的 MySQL 安装？

与之前一样，数据库配置参数定义在项目 .env 文件中，如果您使用自己的 MySQL 安装，可以对其进行编辑。

Docker 会自动运行 `mysql/init.sql` 脚本来初始化数据库表和索引。在启动 Node.js 应用程序之前，您必须手动运行此脚本，可以在 MySQL 客户端中运行，或使用终端命令：

```
mysql -h localhost -u pagehituser pagehitmysql < mysql/init.sql
```

（如有必要，更改主机、用户或数据库名称。）

在另一个终端中，安装 `package.json` 中引用的 Node.js `express`、`mysql2` 和 `dotenv` 依赖项：

```
npm install
```

然后启动页面命中应用程序：

```
npm start
```

最后，在另一个终端中启动 Web 服务器，以便您可以加载测试页面：

```
npx small-static-server 8888 ./test
```

您现在有四个服务在运行：

- http://localhost:3306 上的 MySQL 数据库
- http://localhost:8080/ 上的 Adminer 数据库客户端
- http://localhost:8001/ 上的页面命中服务
- http://localhost:8888/ 上的测试页面 Web 服务器

如果有端口冲突，可以在 `.env` 文件中定义不同的端口。

访问 http://localhost:8888/page1.html 或 http://localhost:8888/page2.html 查看页面计数器。刷新并观察计数器增加。

您可以使用 http://localhost:8080/ 上的 Adminer 面板检查数据库数据。使用 `.env` 中指定的凭据登录：

- 用户名：pagehituser
- 密码：pagehitpw
- 数据库：pagehitmysql

![](img/d4731c5479f6bfd1ada49d65047b9e4c_188_0.png)

然后单击 hit 表旁边的 **选择**。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_189_0.png)

### MySQL 功能

在定义数据结构（其架构）之前，无法在 SQL RDBMS 中存储数据。MySQL 数据库架构在 mysql/init.sql 中定义，使用 Docker 时会自动运行：

```
-- MySQL database initialization
USE pagehitmysql;
CREATE TABLE IF NOT EXISTS hit (
id bigint unsigned NOT NULL AUTO_INCREMENT COMMENT 'record ID',
hash binary(16) NOT NULL COMMENT 'URL hash',
ip int(4) unsigned DEFAULT NULL COMMENT 'client IP address',
ua varchar(200) DEFAULT NULL COMMENT 'client useragent string',
time timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'hit time',
PRIMARY KEY (id),
KEY hash_time (hash, time)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='page hits';
```

lib/pagehit.js 文件处理所有 MySQL 功能。它加载所需模块，并使用 dotenv 模块从 .env 文件中提取配置参数：

```
import dotenv from 'dotenv';
import mysqlPromise from 'mysql2/promise';
import httpReferrer from './httpReferrer.js';
// load .env configuration
dotenv.config();
```

已选择 mysql2 驱动程序用于 MySQL 通信。它提供基于 Promise 的低级方法来构建和执行任何 SQL 命令。

使用 .env 文件中的默认值配置 MySQL 连接池。连接池通过重用之前的连接来减少连接到 MySQL 服务器所花费的时间：

```
// connect to MySQL
const db = await mysqlPromise.createPool({
 host: process.env.MYSQL_HOST,
 port: process.env.MYSQL_PORT,
 database: process.env.MYSQL_DATABASE,
 user: process.env.MYSQL_USER,
 password: process.env.MYSQL_PASSWORD,
 waitForConnections: true,
 connectionLimit: 10,
 queueLimit: 0
});
```

与之前一样，lib/pagehit.js 导出一个默认异步函数。它从引用页面的 URL 生成哈希，在未找到引用来源时返回，并确定浏览器的 IP 地址 (ip) 和用户代理 (ua)：

```
// count handler
export default async function(req) {
 // hash of referring URL
 const hash = httpReferrer(req);
 // no referrer?
 if (!hash) return null;
 // fetch browser IP address and user agent
 const
 ipRe = req.ip.match(/(?:\d{1,3}\.){3}\d{1,3}/),
 ip = ipRe?.[0] || null,
 ua = req.get('User-Agent') || null;
```

#### 没有时间？

记录插入时间由 MySQL 自动处理，默认设置为 CURRENT_TIMESTAMP。

通过执行 SQL INSERT 语句，将数据作为新记录添加到 hit 表中：

```
try {
 // store page hit
 await db.execute(
 'INSERT INTO `hit` (hash, ip, ua) VALUES (UNHEX(?), INET_ATON(?), ?);',
 [ hash, ip, ua ]
 );
```

这是 **预处理语句** 的示例，其中每个 ? 字符都由数组中关联的（已转义）值替换。

#### UNHEX? INET_ATON？

上述 SQL 语句中使用了几个 MySQL 特定的函数，以创建更小、更高效的数字字段，这些字段占用空间更少且搜索速度更快：



- UNHEX() 将 32 个字符的哈希字符串转换为二进制值。
- INET_ATON() 将点分十进制 IPv4 网络地址字符串转换为整数。

### 切勿构建 SQL 字符串！

切勿以编程方式构建 SQL 字符串。这是 SQL 注入攻击的最大原因：

```
b.execute('SELECT * FROM user WHERE email='${ email }' AND password='${ password }');
```

用户可以输入电子邮件地址：boss@company.com'; --。这会注释掉密码检查，因此任何人都可以以老板的身份登录！

更危险的示例会删除用户表：

```
boss@company.com'; DROP TABLE user; --
```

您应该验证所有传入的用户数据，但预处理语句会使 SQL 注入攻击更加困难。

然后将返回具有相同哈希值的所有记录的计数：

```
// fetch page hit count
const [res] = await db.query(
    'SELECT COUNT(1) AS `count` FROM `hit` WHERE hash = UNHEX(?);',
    [ hash ]
);
return res?.[0]?.count;
```

如果任何数据库操作失败，将抛出错误：

```
catch (err) {
    throw new Error('DB error', { cause: err });
}
```

与之前一样，主 index.js 脚本加载 lib/pagehit.js 模块，在中间件函数中设置 req.count，并在 /hit.svg 路由中将其输出到生成的 SVG 中。

### 停止 MySQL 应用程序

在各自的终端中按下 Ctrl + C / Cmd + C，同时停止 Node.js 页面命中应用程序和测试页面服务器。从同一项目目录，使用 docker-compose down 停止 MongoDB 数据库和 Adminer 客户端。

### Sequelize ORM

上述各自部分中的 MySQL 和 MongoDB 示例使用原生驱动程序直接与数据库通信，使用其 SQL 或 NoSQL 命令语法。这有一些缺点：

- 您的应用程序绑定到特定数据库。
- 您必须学习并实现该数据库使用的语言。
- 您必须跟踪自己的数据和架构更新，以确保数据库更改推送到应用程序的所有安装中。

对象关系映射 (ORM) 模块可以在代码和数据库之间提供抽象层，从而使开发更加容易。您的代码不直接运行 SQL/NoSQL 命令，而是操作从数据库表示中保存和恢复的数据对象。

sequelize 是一个流行的 Node.js ORM，支持 MySQL、MariaDB、PostgreSQL、SQLite、SQL Server 和其他 SQL 数据库。它仍然需要原生数据库驱动程序（如 mysql2），但无需编写 SQL 语句。

### 启动 Sequelize ORM 应用程序

要使用基于 ORM 的应用程序，请导航到 pagehit-orm 目录，并使用 docker-compose up 启动 MySQL 和 Adminer 客户端。

### 使用自己的 MySQL 安装？

与之前一样，数据库配置参数定义在项目 .env 文件中，如果您使用自己的 MySQL 安装，可以对其进行编辑。在这种情况下，没有初始化脚本，因为它由 Node.js 代码处理。

在另一个终端中，安装 package.json 中引用的 Node.js express、sequelize、mysql2 和 dotenv 依赖项：

```
npm install
```

然后启动页面命中应用程序：

```
npm start
```

最后，在另一个终端中启动 Web 服务器，以便加载测试页面：

```
npx small-static-server 8888 ./test
```

现在您有四个服务正在运行：

- http://localhost:3306 上的 MySQL 数据库
- http://localhost:8080/ 上的 Adminer 数据库客户端
- http://localhost:8001/ 上的页面命中服务
- http://localhost:8888/ 上的测试页面 Web 服务器

如果存在端口冲突，可以在 .env 文件中定义不同的端口。

访问 http://localhost:8888/page1.html 或 http://localhost:8888/page2.html 查看页面计数器。刷新并观察计数器增加。

您可以使用 http://localhost:8080/ 上的 Adminer 面板检查数据库数据。使用 .env 中指定的凭据登录：

- 系统：MySQL
- 服务器：host.docker.internal（如果不使用 Docker Desktop，则为您的网络 IP 地址）
- 用户名：pagehitususer
- 密码：pagehitpw
- 数据库：pagehitorm

然后单击 hits 表旁边的 **选择**。

### Sequelize ORM 功能

lib/pagehit.js 文件处理所有 Sequelize 功能。它加载所需模块，并使用 dotenv 模块从 .env 文件中提取配置参数：

```
import dotenv from 'dotenv';
import Sequelize from 'sequelize';
import HttpReferrer from './httpreferrer.js';

// load .env configuration
dotenv.config();
```

（无需导入 mysql2 模块，因为 sequelize 会加载它。）

数据库名称、用户和密码连接参数传递给 Sequelize 对象构造函数。第四个选项对象定义数据库类型、主机和端口：

```
// initialize ORM connection
const sequelize = new Sequelize(
process.env.MYSQL_DATABASE,
process.env.MYSQL_USER,
process.env.MYSQL_PASSWORD,
{
host: process.env.MYSQL_HOST,
port: process.env.MYSQL_PORT,
dialect: 'mysql'
}
);
```

与其定义表，不如从 Sequelize.Model 类创建 JavaScript 类。静态 init() 方法定义属性数据类型和索引（请注意，每个模型都有默认 id、createdAt 和 updatedAt 日期）：

```
// define Hit class
class Hit extends Sequelize.Model {}
Hit.init(
{
hash: {
    type: Sequelize.STRING(32),
    allowNull: false
},
ip: {
    type: Sequelize.STRING(15),
    allowNull: true
},
ua: {
    type: Sequelize.STRING(200),
    allowNull: true
}
},
{
    indexes: [
        { fields: [ 'hash', 'createdAt' ] }
    ],
    sequelize,
    modelName: 'hit'
}
);
```

异步 sync() 方法将所有数据模型与数据库同步。在此示例中，将从 Hit 模型定义 hits 表：

```
// synchronize model with database
await sequelize.sync();
```

与之前一样，lib/pagehit.js 导出一个默认异步函数。它从引用页面的 URL 生成哈希值，在未找到引用来源时返回，并确定浏览器的 IP 地址 (ip) 和用户代理 (ua)：

```
// count handler
export default async function(req) {
    // hash of referring URL
    const hash = httpReferrer(req);
    // no referrer?
    if (!hash) return null;
    // fetch browser IP address and user agent
    const ipRe = req.ip.match(/(?:\d{1,3}\.){3}\d{1,3}/),
    ip = ipRe?.[0] || null,
    ua = req.get('User-Agent') || null;
```

使用数据创建新的 Hit 记录：

```
try {
// store page hit
await Hit.create(
{ hash, ip, ua }
);
}
```

然后将返回具有相同哈希值的所有项目的计数：

```
// fetch page hit count
const res = await Hit.findAndCountAll({
where: { hash }
});
return res?.count;
```

如果任何操作失败，将抛出错误：

```
catch (err) {
throw new Error('DB error', { cause: err });
}
}
```

与之前一样，主 index.js 脚本加载 lib/pagehit.js 模块，在中间件函数中设置 req.count，并在 /hit.svg 路由中将其输出到生成的 SVG 中。

### 如何选择合适的数据库

当需求明确定义且数据完整性至关重要时（例如银行业务、电子商务、库存控制等），例如 MySQL 这样的 SQL 数据库是最佳选择。资金转账要求将金额从一个账户借记并贷记到另一个账户：事务保证两个更新都成功或都不成功。

例如 MongoDB 这样的 NoSQL 数据库可能非常适合有机数据灵活性很重要的项目（例如内容管理、社交网络、Web 分析等）。

一般而言：

- NoSQL 数据库在项目初期可能更易于使用，但随着您识别数据关系，可能会变得更加困难。
- SQL 数据库需要更仔细的前期数据规划，但这可以在项目后期带来回报——（除非需求发生根本性变化！）

复杂项目可以从使用两个或多个数据库中受益。例如，存储在 MySQL 中的博客可以使用 Elasticsearch 进行类似 Google 的搜索查询。但是，在两个或多个数据库之间维护数据完整性既复杂又麻烦。这也可能是不必要的，因为 SQL 和 NoSQL 之间的区别已经模糊：

- 一些 SQL 数据库已采用 NoSQL 功能，例如 JSON 和 XML 字段
- 一些 NoSQL 数据库已采用 SQL 功能，例如 JOIN 和事务

研究选项，浏览使用报告，并咨询他人，以确保数据库具有您需要的功能和支持。尝试抽象数据操作代码，以便在必要时更容易切换到另一个系统。

### 原生驱动程序与 ORM 驱动程序

将 ORM 视为抽象数据库框架。优势包括：

- 比特定的 SQL 或 NoSQL 方言更容易学习。
- 开发时间缩短，因为一个好的 ORM 会管理安全性和数据完整性。
- 您可以在应用程序代码中创建数据模型。无需直接创建或修改表。
- ORM 会跟踪更改，并可根据需要迁移架构。





- ORM 支持多种数据库，如果你要分发网络软件供他人安装，这可能很重要。

### ORM 的缺点：

- 它们仍然可能难以学习。[Sequelize 手册](https://sequelize.org/master/manual/getting-started.html)令人望而生畏，而且这些知识在其他地方也无法应用。

- ORM 无法拯救你免于做出错误的数据决策。

- 更复杂的查询可能难以表达。

- ORM 速度较慢，查询未必会被优化。

- 你将无法使用特定数据库提供的高级选项。

- 与数据库相关的错误可能更难调试。

ORM 非常适合原型和较小的项目。对于数据要求更关键的较大项目，使用带有优化的手工编写查询的原生驱动程序更好。

如果我能给你一条建议：学习 SQL。

与大多数开发技术不同，SQL 已经持续了半个世纪，而且这些技能可以迁移到其他数据库。你将更擅长建模数据和创建需要更少代码的高效应用程序。你将有更少的理由考虑使用 ORM。

### 练习

调整任何页面命中计数器项目，以便不同路由可以返回：

- 过去 24 小时内的页面命中数。

- 来自当前 IP 地址的页面命中数。

- 来自同一浏览器（Chrome、Edge、Safari、Firefox 等）的页面命中数。这很棘手！浏览器用户代理字符串故意混淆了应用程序！你可能还需要解析并输出另一个字段，以使搜索更高效。

### 总结

数据库是核心 Web 应用程序技术。如果你的数据库运行良好，那么你是使用 Node.js、PHP、Python、Ruby 还是 .NET 编写业务逻辑可能并不重要。

你需要从某处开始，所以选择一个数据库并创建示例项目。选择带有原生驱动程序的 SQL 数据库学习曲线较陡，但请坚持！这会让你成为一名更好的 Web 开发人员。

### SQL 和 NoSQL 资源：

- Simply SQL
- “SQL 与 NoSQL：差异”
- “SQL 与 NoSQL：如何选择”

### MongoDB 资源：

- MongoDB 网站、文档、下载和 Docker 镜像
- “MongoDB 简介”
- mongo-express（Docker 镜像）、Mongoku（Docker 镜像）和 Robo 3T MongoDB 客户端
- mongodb 和 mongoose Node.js 数据库驱动程序

### MySQL 资源：

- MySQL 网站、文档、下载和 Docker 镜像
- “如何安装 MySQL”
- Adminer（Docker 镜像）和 phpMyAdmin（Docker 镜像）MySQL 客户端
- mysql、mysql2 和 sequelize ORM Node.js 数据库驱动程序
- “将 MySQL 与 Node.js 和 mysql JavaScript 客户端一起使用”

你也可以考虑与 MySQL 兼容的 MariaDB 数据库系统：文档、下载、Docker 镜像和 mariadb Node.js 模块。

### PostgreSQL 资源：

- PostgreSQL 网站、文档、下载和 Docker 镜像
- Adminer（Docker 镜像）和其他 PostgreSQL 客户端
- node-postgres、postgres 和 Sequelize ORM Node.js 数据库驱动程序

SQLite 是一个小型、免费、基于文件的 SQL 数据库引擎。不推荐用于繁忙的网站，但它非常适合演示项目、嵌入式系统、桌面和移动应用程序。

- SQLite 网站、文档和下载
- better-sqlite3、sqlite3、sqlite 和 Sequelize ORM Node.js 数据库驱动程序

### 测验

- 1. SQL 是……的缩写：
  - a. 简单查询语言
  - b. 结构化查询语言
  - c. 统计查询语言
  - d. 小型快速语言

- 2. MySQL 数据库表可以存储：
  - a. 表数据
  - b. JSON 数据
  - c. XML 数据
  - d. 以上全部

- 3. MongoDB 数据库可以：
  - a. 在没有数据架构的情况下使用
  - b. 在有数据架构的情况下使用
  - c. 连接两个集合中的数据
  - d. 以上全部

- 4. ORM 是……的缩写：
  - a. 对象关系映射
  - b. 对象引用模型
  - c. 有序引用映射
  - d. 有序结果管理

- 5. 数据库索引：
  - a. 在特定顺序中定义数据
  - b. 在需要时自动使用
  - c. 应该使查询更快
  - d. 以上全部

## 第 11 章：使用 WebSockets

本章演示如何使用 **WebSockets**——这是一种技术，可以在浏览器和服务器之间打开双向交互通信通道。在过去，这在大多数平台上很难实现，并且通常需要第三方服务。Node.js 使其变得容易，尽管我们将深入探讨一些更深层次的挑战。

> **跳过？**
> 
> 无需接触 WebSockets 也有可能成为受人尊敬的资深开发人员！你可以跳过本章，但该技术打开了你以前可能未曾考虑过的机遇之门。

### 什么是 WebSockets？

Web 是一种请求-响应通信平台。你的浏览器请求一个网页，并从 Web 服务器接收 HTML 作为响应。页面可能引用图像、字体、CSS 和 JavaScript 等资源；浏览器会为每个资源发出额外请求。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_204_0.png)

浏览器发起每个请求。Web 服务器不能随意向用户推送数据。必须先请求。

可以使用 Ajax 技术通过每隔几秒发起一次轮询请求，使 Web 应用程序看起来像是在实时更新。这可以检查 Web 服务器是否有新数据，并根据需要更新 DOM。

很少有应用程序需要超越这种请求-响应模型，因为在典型的 Web 应用程序中，数据变化不频繁。然而，对于真正的实时应用程序（如股票价格仪表板、聊天应用程序和多人游戏）来说，这并不理想。每秒轮询一次在某些时候效率低下，在其他时候又太慢。服务器也很难确定两个轮询间隔之间发生了什么变化：每个浏览器可能都在请求不同的数据。

WebSockets 为实时应用程序提供了解决方案。浏览器发出初始 WebSocket 请求，打开一个通信通道。此时，浏览器或服务器都可以发送一条消息，在另一台设备上触发事件。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_205_0.png)

需要注意两点：

- 浏览器只能向 WebSocket 服务器发送消息。
- WebSocket 服务器可以向其任何连接的客户端发送消息。

一个浏览器不能直接向另一个浏览器发送消息。它只能向中央 WebSocket 服务器发送消息，并希望它按需要转发。

### 示例 WebSocket 聊天应用程序

下面的部分解释了如何使用 WebSockets 创建一个简单的实时聊天应用程序。聊天应用程序是 WebSocket 演示的“Hello, World!”，所以我为缺乏原创性而道歉——但它们在不需要太多代码的情况下展示了概念。

要开始，请在终端中导航到 `wschat_code` 目录，并使用 `npm install` 安装 Node.js 依赖项。

使用 npm start 运行应用程序。

在多个浏览器标签页中打开 http://localhost:3000/（你也可以在查询字符串中定义聊天名称，例如 http://localhost:3000//Craig）。在一个窗口中输入一些内容，然后按 SEND 或按 Enter 键，你会看到它出现在每个窗口中。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_206_0.png)

观看视频以查看聊天应用程序的实际效果。

### WebSocket 演练

该应用程序通过在 index.js 文件中启动两个服务器进程来工作：

- 一个带有 EJS 模板的 Express 应用程序，用于提供包含客户端 HTML、CSS 和 JavaScript 的单个页面。它在 http://localhost:3000/ 上运行，并使用浏览器 WebSocket API 发送和接收消息。

- 一个 WebSocket 服务器，用于监听传入的客户端连接、接收消息、发送消息和监控断开连接。它在 ws://localhost:3001/ 上运行，并使用 Node.js ws 库。
  - 当从浏览器接收到连接时，会引发“连接”事件。处理程序函数接收一个用于与该单个设备通信的 socket 对象。
  - 当客户端发送消息时，会引发 socket“消息”事件。聊天应用程序的处理程序函数将该消息广播到每个连接的客户端。
  - 当客户端断开连接时（通常是关闭或刷新浏览器标签页时），会引发 socket“关闭”事件。

以下是完整的服务器 JavaScript 代码：

```
// WebSocket server
import WebSocket, { WebSocketServer } from 'ws';
const ws = new WebSocketServer({ port: cfg.wsPort });
// client connection
ws.on('connection', (socket, req) => {
console.log(`connection from ${ req.socket.remoteAddress }`);
// received message
socket.on('message', (msg, binary) => {
// broadcast to all clients
ws.clients.forEach(client => {
client.readyState === WebSocket.OPEN & client.send(msg, {
```



binary }});
    }});
}});
// closed
socket.on('close', () => {
    console.log(`disconnection from ${ req.socket.remoteAddress }`);
}});
}});
});

### 客户端浏览器 JavaScript

1. 缓存 HTML DOM 节点以备后用
2. 从查询字符串或随机字符串设置默认用户名
3. 使用页面域名加上 HTML 页面模板中定义的端口来确定 ws:// WebSocket 连接地址

```
// get page DOM nodes
const dom = { form: 0, chat: 0, name: 0, message: 0 };
for (let n in dom) dom[n] = document.getElementById(n);

// set user's name
dom.name.value =
    decodeURIComponent(location.search.trim().slice(1, 1 + window.cfg.nameLen)) || 'Anonymous' + Math.floor(Math.random() *
    99999);

wsInit(`ws://${ location.hostname }:${ window.cfg.wsPort }`);
```

调用 wsInit() 函数并传入 WebSocket 服务器地址以发起连接。当连接建立时，会触发 open 事件。此时，处理程序会通过调用 sendMessage() 发送一条“已进入聊天室”消息。

```
// handle WebSocket communication
function wsInit(wsServer) {

    const ws = new WebSocket(wsServer);

    // connect to server
    ws.addEventListener('open', () => {
        sendMessage('entered the chat room');
    });
}
```

sendMessage() 函数从 HTML 表单中获取用户名和消息，尽管消息可以通过传入的 setMsg 参数覆盖。这些值被转换为 JSON 对象，并通过 WebSocket 通道的 ws.send() 方法发送：

```
// send message
function sendMessage(setMsg) {
    let
        name = dom.name.value.trim(),
        msg = setMsg || dom.message.value.trim();

    name && msg && ws.send( JSON.stringify({ name, msg }) );
}
```

服务器的“message”处理程序接收该消息，并将其广播给每个已连接的客户端——包括发送消息的客户端。这会在每个客户端上触发“message”事件，事件的 data 属性设置为原始 JSON。处理程序将其解析回 JavaScript 对象并更新聊天窗口：

```
// receive message
ws.addEventListener('message', e => {
    try {
        const
            chat = JSON.parse(e.data),
            name = document.createElement('div'),
            msg = document.createElement('div');

        name.className = 'name';
        name.textContent = (chat.name || 'unknown');
        dom.chat.appendChild(name);

        msg.className = 'msg';
        msg.textContent = (chat.msg || 'said nothing');
        dom.chat.appendChild(msg).scrollIntoView({ behavior: 'smooth'
        });
    }
    catch(err) {
        console.log('invalid JSON', err);
    }
});
```

最后，每当表单的“submit”处理程序被触发时，就会使用 sendMessage() 发送新消息：

```
// form submit
dom.form.addEventListener('submit', e => {
    e.preventDefault();
    sendMessage();
    dom.message.value = '';
    dom.message.focus();
}, false);
```

本章的第二个视频也解释了聊天应用程序功能的基础知识。

### 高级 WebSocket 注意事项

在 Node.js 中，WebSocket 技术很容易使用：一个设备使用 send() 方法发送消息，这会在另一端触发“message”事件。每个设备如何创建和响应消息则更具挑战性。

考虑一个在线多人游戏。游戏可能有多个宇宙运行独立的游戏实例——例如 universeA、universeB 和 universeC。每个玩家可以连接到一个宇宙：

- universeA：由 player1、player2 和 player3 加入
- universeB：由 player99 加入

你可以采用以下方法之一：

1. 为每个游戏宇宙使用单独的 WebSocket 服务器。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_211_0.png)

这将使得用户管理变得容易：universeA 中的玩家操作永远不会被 universeB 中的玩家看到。然而，启动和管理独立的服务器实例可能会很困难。你会因为 universeC 没有玩家就停止它，还是继续为该资源付费？

2. 为所有游戏宇宙使用单个 WebSocket 服务器。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_212_0.png)

这将使用更少的资源且更易于管理，但 WebSocket 服务器必须记录每个玩家加入了哪个宇宙。当 player1 执行操作时，它只应广播给 player2 和 player3——而不是 player99。

然后你必须考虑游戏机制和消息传递效率。例如：

- 如何在所有客户端设备上同步玩家的操作？
- 如果 player1 目前无法被 player2 看到（因为他们在另一个房间），player2 是否有必要接收关于其操作的消息？
- 如何应对网络延迟——或通信滞后？拥有更快机器和连接的人是否会有不公平的优势？

快节奏动作游戏必须做出妥协。本质上，你是在本地设备上玩游戏，但某些对象受其他人活动的影响。与其始终发送每个对象的精确位置，不如游戏可以发送更简单、频率更低的消息。例如：

- objectX 已出现在 pointX
- objectY 有了新的方向和速度
- objectZ 已被销毁

... 等等。

每个客户端游戏会填补空白。当 objectZ 爆炸时，爆炸在每个设备上是否看起来一样通常并不重要。

这一切都解释了为什么你会在最喜欢的游戏中被一个看似隐形的玩家不公平地击败！

### 多个 WebSocket 服务器

示例聊天应用程序可以处理几十个并发用户，但随着人气上升，它最终会崩溃。更多内存可以提供帮助，但也有限度。你最终需要另一台服务器。

每个 WebSocket 服务器只能管理其自己的已连接客户端。从用户发送到 serverA 的消息不会广播给连接到 serverB 的用户。可能有必要实现后端 pub-sub 消息传递系统，例如 Kafka、Redis 或 RabbitMQ。

### 什么是 Pub-sub？

发布-订阅服务提供异步通信服务。应用程序可以向 pub-sub 系统发送（发布）消息。应用程序可以订阅这些消息，并在新消息到达时立即收到警报。

因此：

1. WebSocket serverA 想要向所有客户端发送消息。它在 pub-sub 系统上发布该消息。
2. 所有订阅了 pub-sub 系统的 WebSocket 服务器都会收到新消息事件（包括 serverA）。每个服务器都可以根据需要处理该消息并将其广播给其已连接的客户端。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_214_0.png)

本课程末尾的示例实时测验使用 PostgreSQL 来提供 pub-sub 功能。

### 练习

修改聊天应用程序，以存储最近的 30 条消息，并将其发送给任何进入聊天室的新用户。为了获得额外加分，请将消息数据存储在数据库中，以便在应用程序重启之间保持数据。

你还可以尝试发送不同类型的消息。例如，允许向单个用户发送私人消息。

### 总结

Node.js 使处理 WebSocket 变得容易。它不会使实时应用程序的设计或编码更容易，但该技术不会阻碍你。

请注意，ws 不是唯一的 Node.js 选项。还有近 1000 个其他 WebSocket 包可用。有些提供自己的浏览器客户端库，或与 JavaScript 框架集成以简化使用。

如果你的应用程序只需要从中央服务器接收更新，也可以考虑服务器发送事件。

### 测验

1. WebSocket 提供：
   - a. 浏览器/服务器双向通信
   - b. 实时消息传递
   - c. 事件驱动 API
   - d. 以上全部

2. WebSocket 服务器：
   - a. 响应来自客户端的连接和消息
   - b. 在 Web 服务器之间传递连接请求
   - c. 发起 WebSocket 连接
   - d. 以上全部

3. 在 WebSocket 连接上发送的消息必须是：
   - a. 字符串
   - b. JSON
   - c. 二进制数据
   - d. 任何文本或二进制数据

4. 浏览器 WebSocket 客户端可以通过以下方式向另一用户的浏览器发送消息：
   - a. 发送绕过服务器的直接点对点消息
   - b. 向 WebSocket 服务器发送消息，由服务器转发



必要

- c. 将其他用户的 IP 地址添加到消息中
- d. 以上皆是

#### 5. 哪项最能描述 ws 库中使用的 WebSocket 代码？

- a. 在其他设备上触发 "已发送" 事件的 message() 调用
- b. 在其他设备上触发 "消息" 事件的 send() 调用
- c. 在其他设备上触发 "已接收" 事件的 transmit() 调用
- d. 在其他设备上触发 "接收" 事件的 send() 调用

## Chapter 12: Useful Node.js APIs

## 第 12 章：实用的 Node.js API

This chapter demonstrates a selection of regularly used APIs that are built in to the standard Node.js runtime. You’ve seen some in previous chapters of this book, but I hope the following sections will pique your interest and encourage you to browse the [Node.js API 文档](https://nodejs.org/api/).

本章演示了标准 Node.js 运行时内置的一组常用 API。你在本书的前几章中已经见过一些，但我希望以下章节能引起你的兴趣，并鼓励你浏览 [Node.js API 文档](https://nodejs.org/api/)。

### Module node: URL Imports

### 模块 node：URL 导入

Node.js 14 and above support [node: 导入](https://nodejs.org/api/modules.html#node:) for both ESM and CommonJS modules. Rather than using the API’s module name:

Node.js 14 及以上版本支持 ESM 和 CommonJS 模块的 [node: 导入](https://nodejs.org/api/modules.html#node:)。与使用 API 的模块名称不同：

```
import path from 'path';
```

... you can reference it using an absolute node: URL:

... 你可以使用绝对 node: URL 来引用它：

```
import path from 'node:path';
```

This might be practical if you had another module named path or want to distinguish built-in APIs in your code.

如果你有另一个名为 path 的模块，或者想在代码中区分内置 API，这可能很实用。

### Process

### 进程

The [process](https://nodejs.org/api/process.html) object provides information about your Node.js application as well as control methods. process is available globally: you can use it without import, although the Node.js documentation recommends you explicitly reference it:

[process](https://nodejs.org/api/process.html) 对象提供有关 Node.js 应用程序的信息以及控制方法。process 是全局可用的：你可以在不导入的情况下使用它，尽管 Node.js 文档建议你显式引用它：

```
import process from 'process';
```

We’ve used process.argv in other scripts to fetch command-line arguments:

我们在其他脚本中使用了 process.argv 来获取命令行参数：

```
const firstArg = process.argv[2];
```

[process.argv](https://nodejs.org/api/process.html#processargv) returns an array where the first two items are the Node.js executable path and the script name. The item at index 2 is the first argument passed.

[process.argv](https://nodejs.org/api/process.html#processargv) 返回一个数组，其中前两项是 Node.js 可执行文件路径和脚本名称。索引 2 处的项是传递的第一个参数。

Other useful properties and methods include:

其他有用的属性和方法包括：

- process.env: returns an object containing environment name/value pairs—such as process.env.NODE_ENV.
- process.cwd(): returns the current working directory.
- process.platform: returns a string identifying the operating system: 'aix', 'darwin' (macOS), 'freebsd', 'linux', 'openbsd', 'sunos', or 'win32' (Windows).
- process.uptime(): returns the number of seconds the Node.js process has been running.
- process.cpuUsage(): returns the user and system CPU time usage of the current process—such as { user: 12345, system: 9876 }. Pass the object back to the method to get a relative reading.
- process.memoryUsage(): returns an object describing memory usage in bytes.
- process.version: returns the Node.js version string—such as 18.0.0.
- process.report: generates a diagnostic report.
- process.exit(code): exits the current application. Use an exit code of 0 to indicate success or an appropriate error code where necessary.

- process.env：返回包含环境名称/值对的对象——例如 process.env.NODE_ENV。
- process.cwd()：返回当前工作目录。
- process.platform：返回标识操作系统的字符串：'aix'、'darwin'（macOS）、'freebsd'、'linux'、'openbsd'、'sunos' 或 'win32'（Windows）。
- process.uptime()：返回 Node.js 进程运行的秒数。
- process.cpuUsage()：返回当前进程的用户和系统 CPU 时间使用情况——例如 { user: 12345, system: 9876 }。将对象传回该方法以获取相对读数。
- process.memoryUsage()：返回描述字节内存使用情况的对象。
- process.version：返回 Node.js 版本字符串——例如 18.0.0。
- process.report：生成诊断报告。
- process.exit(code)：退出当前应用程序。使用退出代码 0 表示成功，或在必要时使用适当的错误代码。

process is also an event emitter (see the “Events” section): you can attach event handler functions to events such as 'beforeExit' to clean up before the process terminates. For example:

process 也是一个事件发射器（参见“事件”部分）：你可以将事件处理函数附加到 'beforeExit' 等事件，以便在进程终止前进行清理。例如：

```
// clean up when the Node.js process terminates
process.on('beforeExit', code => {
  // ...
});
```

### exit Events

### 退出事件

You can also define an exit handler function. However, this can't run asynchronous functions such as disconnecting from a database or outputting a log file, because the Node.js event loop will end on the current iteration and the program will terminate.

你也可以定义退出处理函数。但是，这无法运行异步函数，例如断开数据库连接或输出日志文件，因为 Node.js 事件循环将在当前迭代结束，程序将终止。

### OS

### 操作系统

The os API has similarities to process (see the “Process” section above), but it can also return the following:

os API 与 process 类似（参见上面的“进程”部分），但它还可以返回以下内容：

- os.cpus(): returns an array of objects with information about each logical CPU core. The “Clusters” section below references os.cpus() to fork the process. On a 16-core CPU, you’d have 16 instances of your Node.js application running to improve performance.
- os.hostname(): the OS host name.
- os.version(): a string identifying the OS kernel version.
- os.homedir(): the full path of the user’s home directory.
- os.tmpdir(): the full path of the operating system’s default temporary file directory.
- os.uptime(): the number of seconds the OS has been running.

- os.cpus()：返回包含每个逻辑 CPU 核心信息的对象数组。下面的“集群”部分引用 os.cpus() 来分叉进程。在 16 核 CPU 上，你将有 16 个 Node.js 应用程序实例运行以提高性能。
- os.hostname()：操作系统主机名。
- os.version()：标识操作系统内核版本的字符串。
- os.homedir()：用户主目录的完整路径。
- os.tmpdir()：操作系统默认临时文件目录的完整路径。
- os.uptime()：操作系统运行的秒数。

### Util

### 实用工具

The util module provides an assortment of useful JavaScript methods. One of the most useful is util.promisify(function), which takes an error-first callback style function and returns a promise-based function. (See the code in Chapter 9 for a demonstration.)

util 模块提供了一组有用的 JavaScript 方法。其中最有用的是 util.promisify(function)，它接受错误优先回调风格的函数并返回基于 Promise 的函数。（参见第 9 章中的代码进行演示。）

Further methods include:

其他方法包括：

- util.callbackify(function): takes a function that returns a promise and returns a callback-based function.
- util.isDeepStrictEqual(object1, object2): returns true when there's a deep equality between two objects (all child properties must match).
- util.format(format, [args]): returns a string using a printf-like format.
- util.inspect(object, options): returns a string representation of an object for debugging. This is similar to using console.dir(object, { depth: null, color: true });.
- util.stripVTControlCharacters(str): strips ANSI escape codes from a string.

- util.callbackify(function)：接受返回 Promise 的函数并返回基于回调的函数。
- util.isDeepStrictEqual(object1, object2)：当两个对象之间存在深度相等时返回 true（所有子属性都必须匹配）。
- util.format(format, [args])：使用类似 printf 的格式返回字符串。
- util.inspect(object, options)：返回对象的字符串表示形式以供调试。这类似于使用 console.dir(object, { depth: null, color: true });。
- util.stripVTControlCharacters(str)：从字符串中剥离 ANSI 转义代码。

util.types provides type checking for common JavaScript and Node.js values. For example:

util.types 为常见的 JavaScript 和 Node.js 值提供类型检查。例如：

```
import util from 'util';
util.types.isDate( new Date() ); // true
util.types.isMap( new Map() ); // true
util.types.isRegExp( /abc/ ); // true
util.types.isAsyncFunction( async () => {} ); // true
```

### URL

### URL

URL is another global object that lets you safely create, parse, and modify web URLs. For example:

URL 是另一个全局对象，可让你安全地创建、解析和修改 Web URL。例如：

```
const myURL = new URL('https://example.org:8000/path/?
abc=123#target');
console.dir(myURL, { depth: null, color: true });
```

The code above outputs this:

上面的代码输出如下：

```
{
 href: 'https://example.org:8000/path/?
origin: 'https://example.org:8000',
protocol: 'https:',
username: '',
password: '',
host: 'example.org:8000',
hostname: 'example.org',
port: '8000',
pathname: '/path/',
search: '?abc=123',
searchParams: URLSearchParams { 'abc' => '123' },
hash: '#target'
}
```

You can view and change any property. For example:

你可以查看和更改任何属性。例如：

```
myURL.port = 8001;
console.log( myURL.href );
// https://example.org:8001/path/?abc=123#target
```

You can then use the URLSearchParams API to modify query string values. For example:

然后你可以使用 URLSearchParams API 来修改查询字符串值。例如：

```
myURL.searchParams.delete('abc');
myURL.searchParams.append('xyz', 987);
console.log( myURL.search );
// ?xyz=987
```

There are also methods for converting file system paths to URLs and back again.

还有用于将文件系统路径转换为 URL 以及反之的方法。

The dns module provides name resolution functions so you can look up the IP address, name server, TXT records, and other domain information.

dns 模块提供名称解析函数，以便你可以查找 IP 地址、名称服务器、TXT 记录和其他域信息。

### File System

### 文件系统

The fs API can create, read, update, and delete files, directories, and permissions. Recent releases of the Node.js runtime provide promise-based functions in fs/promises, which make it easier to manage asynchronous file operations.

fs API 可以创建、读取、更新和删除文件、目录和权限。Node.js 运行时的最新版本在 fs/promises 中提供基于 Promise 的函数，这使得管理异步文件操作更加容易。

### fs and path

### fs 和 path

You'll often use fs in conjunction with path to resolve file names on different operating systems.

你通常会将 fs 与 path 结合使用，以在不同操作系统上解析文件名。

The example code has a filecompress project, which compresses a text file (typically HTML, CSS, or JS) by removing whitespace and comments. (It's a demonstration—so please don't use it on real files! The compression process is simplistic and will mangle some files.)

示例代码包含一个 filecompress 项目，它通过删除空格和注释来压缩文本文件（通常是 HTML、CSS 或 JS）。（这是一个演示——所以请不要在实际文件上使用它！压缩过程很简单，会损坏某些文件。）

The project has a lib/fileinfo.js module that returns information about a file system object using the stat and access methods:

该项目有一个 lib/fileinfo.js 模块，它使用 stat 和 access 方法返回有关文件系统对象的信息：

```
// fetch file information
import { constants as fsConstants } from 'fs';
import { access, stat } from 'fs/promises';

export async function getFileInfo(file) {
	const fileInfo = {};

	try {
		const info = await stat(file);
		fileInfo.isFile = info.isFile();
		fileInfo.isDir = info.isDirectory();
	} catch (e) {
		return { new: true };
	}

	try {
		await access(file, fsConstants.R_OK);
		fileInfo.canRead = true;
	} catch (e) {}

	try {
		await access(file, fsConstants.W_OK);
		fileInfo.canWrite = true;
	} catch (e) {}

	return fileInfo;
}
```

When passed a filename, the function returns an object with information

当传递文件名时，该函数将返回包含信息的对象


关于该文件。例如：

```json
{
  isFile: true,
  isDir: false,
  canRead: true,
  canWrite: true
}
```

主脚本 filecompress.js 使用 path.resolve() 将命令行中传入的输入和输出文件名解析为绝对文件路径，然后使用上面的 getFileInfo() 获取信息：

```javascript
#!/usr/bin/env node
import path from 'path';
import { readFile, writeFile } from 'fs/promises';
import { getFileInfo } from './lib/fileinfo.js';

// check files
let
  input = path.resolve(process.argv[2] || ''),
  output = path.resolve(process.argv[3] || ''),
  [inputInfo, outputInfo] = await Promise.all([
    getFileInfo(input),
    getFileInfo(output)
  ]),
  error = [];
```

代码验证路径，并在必要时以错误消息终止：

```javascript
// use input file name when output is a directory
if (outputInfo.isDir && outputInfo.canWrite && inputInfo.isFile)
{
  output = path.resolve(output, path.basename(input));
}

// check for errors
if (!inputInfo.isFile || !inputInfo.canRead) error.push('cannot read input file');
if (input === output) error.push('input and output files cannot be the same');

if (error.length) {
  console.log('Usage: ./filecompress.js [input file] [output file|dir]');
  console.error('\n ' + error.join('\n '));
  process.exit(1);
}
```

然后使用 readFile() 将整个文件读入名为 content 的字符串中：

```javascript
// read file
console.log(`processing ${input}`);
let content;
try {
 content = await readFile(input, { encoding: 'utf8' });
} catch (e) {
 console.log(e);
 process.exit(1);
}
let lengthOrig = content.length;
console.log(`file size ${lengthOrig}`);
```

然后 JavaScript 正则表达式删除注释和空白：

```javascript
// compress content
content = content
 .replace(/\n\s+/g, '\n') // trim leading space from lines
 .replace(/\/\/.*?\n/g, '') // remove inline // comments
 .replace(/\s+/g, ' ') // remove whitespace
 .replace(/\/\*.*?\*\//g, '') // remove /* comments */
 .replace(/<!--.*?-->/g, '') // remove <!-- comments -->
 .replace(/\s*([<>(){}\[\]])\s*/g, '$1') // remove space around brackets
 .trim();
let lengthNew = content.length;
```

生成的字符串使用 writeFile() 输出到文件中，状态消息显示节省情况：

```javascript
// write file
console.log(`outputting ${output}`);
console.log(`file size ${lengthNew} - saved ${Math.round((lengthOrig - lengthNew) / lengthOrig * 100)}%`);
try {
content = await writeFile(output, content);
} catch (e) {
console.log(e);
process.exit(1);
}
```

使用示例 HTML 文件运行项目代码：

```bash
node filecompress.js ./test/example.html ./test/output.html
```

![](img/d4731c5479f6bfd1ada49d65047b9e4c_225_0.png)

查看演示视频以观看代码运行情况。

### Events

当发生某事时，您通常需要执行多个函数。例如，用户在您的应用上注册，因此代码必须将其详细信息添加到数据库，启动新的登录会话，并发送欢迎电子邮件：

```javascript
// example pseudo code
async function userRegister(name, email, password) {
try {
await dbAddUser(name, email, password);
await new UserSession(email);
await emailRegister(name, email);
}
catch (e) {
 // handle error
}
}
```

这一系列函数调用与用户注册紧密耦合。进一步的活动会带来进一步的函数调用。例如：

```javascript
// updated pseudo code
try {
await dbAddUser(name, email, password);
await new UserSession(email);
await emailRegister(name, email);

await crmRegister(name, email); // register on customer system
await emailSales(name, email); // alert sales team
}
```

您可能在单个不断增长的代码块中管理数十个调用。

Node.js Events API 提供了一种使用发布-订阅模式来构建代码的替代方法。userRegister() 函数可以在用户数据库记录创建后发出一个事件——也许名为 newuser。

任意数量的事件处理程序函数可以订阅并响应 newuser 事件；无需更改 userRegister() 函数。每个处理程序独立于其他处理程序运行，因此它们可以按任何顺序执行。

### Events in Client-side JavaScript

事件和处理程序函数在客户端 JavaScript 中经常使用——例如，在用户单击元素时运行函数：

```javascript
// client-side JS click handler
document.getElementById('myelement').addEventListener('click',
e => {
    // output information about the event
    console.dir(e);
});
```

在大多数情况下，您正在为用户或浏览器事件附加处理程序，尽管您可以引发自定义事件。Node.js 中的事件处理在概念上相似，但 API 不同。

发出事件的对象必须是 Node.js EventEmitter 类的实例。这些对象具有用于引发新事件的 emit() 方法和用于附加处理程序的 on() 方法。

事件示例项目提供一个类，该类在预定义间隔触发 tick 事件。./lib/ticker.js 模块导出一个扩展 EventEmitter 的默认类：

```javascript
// emits a 'tick' event every interval
import EventEmitter from 'events';
import { setInterval, clearInterval } from 'timers';

export default class extends EventEmitter {
```

其构造函数必须调用父构造函数。然后它将 delay 参数传递给 start() 方法：

```javascript
constructor(delay) {
    super();
    this.start(delay);
}
```

start() 方法检查 delay 是否有效，在必要时重置当前计时器，并设置新的 delay 属性：

```javascript
start(delay) {
    if (!delay || delay == this.delay) return;
    if (this.interval) {
        clearInterval(this.interval);
    }
    this.delay = delay;
}
```

然后它启动一个新的间隔计时器，使用事件名称 "tick" 运行 emit() 方法。订阅此事件的订阅者接收一个对象，其中包含 delay 值和自 Node.js 应用程序启动以来的秒数：

```javascript
// start timer
this.interval = setInterval(() => {
    // raise event
    this.emit('tick', {
        delay: this.delay,
        time: performance.now()
    });
}, this.delay);
}
```

主入口脚本 event.js 导入该模块并设置一秒（1000 毫秒）的延迟周期：

```javascript
// create a ticker
import Ticker from './lib/ticker.js';

// trigger a new event every second
const ticker = new Ticker(1000);
```

它附加在每次发生 tick 事件时触发的处理程序函数：

```javascript
// add handler
ticker.on('tick', e => {
    console.log('handler 1 tick!', e);
});

// add handler
ticker.on('tick', e => {
    console.log('handler 2 tick!', e);
});
```

第三个处理程序仅在第一个 tick 事件上使用 once() 方法触发：

```javascript
// add handler
ticker.once('tick', e => {
	console.log('handler 3 tick!', e);
});
```

最后，输出当前监听器数量：

```javascript
// show number of listeners
console.log(`listeners: ${ticker.listenerCount('tick')}`);
```

使用 node event.js 运行项目代码。

输出显示处理程序 3 只触发一次，而处理程序 1 和 2 在每次 tick 时运行，直到应用程序终止。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_229_0.png)

按 ctrl | cmd + c 终止应用程序。

查看演示视频以观看代码运行情况。

### Streams

上面的文件系统示例代码（“文件系统”部分）在输出压缩结果之前将整个文件读入内存。如果文件大于可用 RAM 呢？Node.js 应用程序将因“内存不足”错误而失败。

解决方案是 **流式处理**。这将传入的数据分成更小、更易管理的块进行处理。流可以是：

- **可读**：来自文件、HTTP 请求、TCP 套接字、stdin 等。
- **可写**：写入文件、HTTP 响应、TCP 套接字、stdout 等。
- **双工**：既可读又可写的流
- **转换**：转换数据的双工流

每个数据块作为 `Buffer object` 返回，它表示固定长度的字节序列。您可能需要将其 `convert this to a string` 或另一种适当的类型以进行处理。

示例代码有一个 `filestream project`，它使用转换流来解决 filecompress 项目中的文件大小问题。与之前一样，它在声明扩展 `Transform` 的 `Compress` 类之前接受并验证输入和输出文件名：

```javascript
import { createReadStream, createWriteStream } from 'fs';
import { Transform } from 'stream';

// compression Transform
class Compress extends Transform {

constructor(opts) {
super(opts);
this.chunks = 0;
this.lengthOrig = 0;
this.lengthNew = 0;
}

_transform(chunk, encoding, callback) {
const
data = chunk.toString(), // buffer to string
content = data
.replace(/\n\s+/g, '\n') // trim leading spaces
.replace(/\/\/.*?\n/g, '') // remove // comments
.replace(/\s+/g, ' ') // remove whitespace
.replace(/\/\*.*?\*\//g, '') // remove /* comments */
}
```



```
comments */
comments.replace(/<!-\-.+?-->/g, '') // remove <!--- 
comments.replace(/\s*([<>}{}\[\]])\s*/g, '$1') // remove bracket
spaces.trim();

this.chunks++;
this.lengthOrig += data.length;
this.lengthNew += content.length;

this.push( content );
callback();
}
}
```

当新的数据块准备就绪时，会调用 transform 方法。它作为 Buffer 对象接收，转换为字符串，压缩后使用 push() 方法输出。块处理完成后会调用 callback() 函数。

应用程序启动文件读取和写入流，并实例化一个新的 compress 对象：

```
// process stream
const
readStream = createReadStream(input),
writeStream = createWriteStream(output),
compress = new Compress();

console.log(`processing ${ input }`);
```

传入的文件读取流定义了 .pipe() 方法，将传入的数据通过一系列可能（或不可能）更改内容的函数进行传递。数据在输出被传输到可写文件之前，先通过 compress 转换进行传输。流结束后，会执行一个最终的 on('finish') 事件处理函数：

```
readStream.pipe(compress).pipe(writeStream).on('finish', () => {
console.log(`file size ${ compress.lengthOrig }`);
console.log(`output ${ output }`);
console.log(`chunks ${ compress.chunks }`);
console.log(`file size ${ compress.lengthNew } - saved ${ Math.round(( compress.lengthOrig - compress.lengthNew ) / compress.lengthOrig * 100 )}`);
});
```

使用任意大小的示例 HTML 文件运行项目代码：

```
node filestream.js ./test/example.html ./test/output.html
```

![](img/d4731c5479f6bfd1ada49d65047b9e4c_232_0.png)

观看演示视频，查看代码的实际运行效果。

这是 Node.js 流的一个小型演示。流处理是一个复杂的话题，你可能不常使用它们。在某些情况下，Express 等模块在底层使用流，但为你抽象了复杂性。

你还应该了解数据分块的挑战。一个分块可以是任何大小，并可能以不便的方式拆分传入的数据。考虑压缩这段代码：

```
<script type="module">
// example script
console.log('loaded');
</script>
```

两个分块可能按顺序到达：

```
<script type="module">
```

```
// example
```

和：

```
<script>
 console.log('loaded');
</script>
```

独立处理每个分块会导致以下无效的压缩脚本：

```
<script type="module">script console.log('loaded');</script>
```

解决方案是预解析每个分块，并将其拆分为可处理的完整部分。在某些情况下，分块（或分块的一部分）会被添加到下一个分块的开头。

压缩最好应用于整行，尽管 <!--- --> 和 /* */ 注释可以跨多行，这带来了额外的复杂性。以下是每个传入分块的可能算法：

- 1. 将上一个分块保存的任何数据追加到新分块的开头。
- 2. 从分块中删除任何完整的 <!--- 到 --> 和 /* 到 */ 部分。
- 3. 将剩余的分块拆分为两部分，其中 part2 以找到的第一个 <!--- 或 /* 开头。如果其中任何一个存在，则从 part2 中删除除该符号外的所有其他内容。

如果都未找到，则在最后一个回车符处拆分。如果都未找到，则将 part1 设置为空字符串，将 part2 设置为整个分块。

如果 part2 变得非常大——也许超过 100,000 个字符，因为没有回车符——则将 part2 追加到 part1，并将 part2 设置为空字符串。这将确保保存的部分不会无限增长。

- 4. 压缩并输出 part1。
- 5. 保存 part2（它会被添加到下一个分块的开头）。

该过程会针对每个传入的分块再次运行。

这就是你的下一个编程挑战——如果你愿意接受的话！

### 工作线程

第 9 章讨论了 Node.js 应用程序如何在单个线程上运行。假设用户可以在你的 Express 应用程序中触发一个复杂的、耗时十秒的 JavaScript 计算。该计算将成为瓶颈，停止所有用户的处理。在计算完成之前，你的应用程序无法处理任何请求或运行其他函数。

### 异步计算

处理文件或数据库中数据的复杂计算可能问题较小，因为每个阶段在等待数据到达时都会异步运行。处理发生在事件循环的单独迭代中。

然而，仅用 JavaScript 编写的长时间运行的计算——例如图像处理或机器学习算法——会占用事件循环的当前迭代。

一个解决方案是工作线程。它们类似于浏览器 Web Worker，并在单独的线程上启动 JavaScript 进程。主线程和工作线程可以交换消息以触发或终止处理。

### 工作线程和事件循环

工作线程对于 CPU 密集型 JavaScript 操作很有用，尽管主 Node.js 事件循环仍应用于异步 I/O 活动。

示例代码中有一个 worker 项目，它在 lib/dice.js 中导出一个 diceRun() 函数。该函数掷任意数量的 N 面骰子若干次，并记录总分的计数（这应该产生正态分布曲线）：

```
// dice throwing
export function diceRun(runs = 1, dice = 2, sides = 6) {
  const stat = [];

  while (runs > 0) {
    let sum = 0;
    for (let d = dice; d > 0; d--) {
      sum += Math.floor( Math.random() * sides ) + 1;
    }

    stat[sum] = (stat[sum] || 0) + 1;
    runs--;
  }

  return stat;
}
```

index.js 中的代码启动一个每秒运行一次并输出消息的进程：

```
// run process every second
const timer = setInterval(() => {
  console.log(' another process');
}, 1000);
```

然后使用对 diceRun() 函数的标准调用，将两个骰子掷十亿次：

```
import { diceRun } from './lib/dice.js';

// throw 2 dice 1 billion times
const
  numberOfDice = 2,
  runs = 999_999_999;

const stat1 = diceRun(runs, numberOfDice);
```

这会停止计时器，因为 Node.js 事件循环在计算完成之前无法继续下一次迭代。

然后代码在新的 Worker 中尝试相同的计算。这会加载名为 worker.js 的脚本，并将计算参数传递给选项对象的 workerData 属性：

```
import { Worker } from 'worker_threads';
const worker = new Worker('./worker.js', { workerData: { runs,
numberOfDice } });
```

向运行 worker.js 脚本的 worker 对象附加事件处理程序，以便它可以接收传入的结果：

```
// result returned
worker.on('message', result => {
console.table(result);
});
```

... 并处理错误：

```
// worker.on('error', e => {
console.log(e);
});
```

... 并在处理完成后清理：

```
// worker complete
worker.on('exit', code => {
// tidy up
});
```

worker.js 脚本启动 diceRun() 计算，并在完成时向父级发布一条消息——这会被上面的 "message" 处理程序接收：

```
// worker thread
import { workerData, parentPort } from 'worker_threads';
import { diceRun } from './lib/dice';
// start calculation
const stat = diceRun( workerData.runs, workerData.numberOfDice );
// post message to parent script
```

```
parentPort.postMessage( stat );
```

工作线程运行时，计时器不会暂停，因为它在另一个 CPU 线程上执行。换句话说，Node.js 事件循环会继续迭代，而不会出现长时间延迟。

使用 node `index.js` 运行项目代码。

craig@craigdev:~/apps/worker$ node index.js
另一个进程
另一个进程
另一个进程
无线程计算已开始...

| (索引) | 数值 |
|---|---|
| 2 | 27779722 |
| 3 | 55568343 |
| 4 | 83333797 |
| 5 | 111114219 |
| 6 | 138883218 |
| 7 | 166669926 |
| 8 | 138905320 |
| 9 | 111101906 |
| 10 | 83356438 |
| 11 | 55556165 |
| 12 | 27777945 |

无线程计算完成

工作线程计算已开始...
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程
另一个进程

| (索引) | 数值 |
|---|---|
| 2 | 27783945 |
| 3 | 55561864 |
| 4 | 83345589 |
| 5 | 111103314 |
| 6 | 138884667 |
| 7 | 166647058 |
| 8 | 138895133 |
| 9 | 111121601 |
| 10 | 83313950 |
| 11 | 55560798 |
| 12 | 27783298 |

工作线程计算完成
工作线程已退出，代码 0
无线程：16094ms
线程：16443ms
craig@craigdev:~/apps/worker$





你应该注意，基于工作线程的计算运行速度稍快，因为该线程完全专用于该进程。如果在应用程序中遇到性能瓶颈，请考虑使用工作线程。

[查看演示视频]() 以查看代码的实际运行效果。

### 子进程

有时需要调用那些既不是用 Node.js 编写的，或者存在失败风险的应用程序。

### 现实世界示例

我曾参与开发一个 Express 应用程序，用于生成模糊图像哈希以识别相似图形。它以异步方式运行且工作正常——直到有人上传了一个包含循环引用的畸形 GIF（动画帧 A 引用帧 B，而帧 B 引用帧 A）。

哈希计算永远不会结束。用户放弃并尝试再次上传。又一次。又一次。又一次。整个应用程序最终因内存错误而崩溃。

通过在子进程中运行哈希算法解决了该问题。Express 应用程序保持稳定，因为它会启动、监控并在计算耗时过长时终止计算。

child_process API 允许你运行可以根据需要监控和终止的子进程。有三个选项：

- spawn: 生成一个子进程。
- fork: spawn 的一种特殊类型，用于启动新的 Node.js 进程。
- exec: 生成一个 shell 并运行命令。结果会被缓冲，并在进程结束时返回到回调函数。

与工作线程不同，子进程与主 Node.js 脚本独立，无法访问相同的内存。

### 集群

当你的 Node.js 应用程序在单个核心上运行时，64 核心服务器 CPU 是否利用率不足？集群允许你 fork 任意数量的相同进程，以更高效地处理负载。

初始主进程可以 fork 它自身——可能为 os.cpus() 返回的每个 CPU 各 fork 一次。它还可以在进程失败时处理重启，并在 fork 出的进程之间代理通信消息。

集群工作效果惊人，但你的代码可能会变得复杂。更简单且更强大的选项包括：

- 进程管理器，例如 PM2，它提供自动化的集群模式
- 容器管理系统，例如 Docker 或 Kubernetes

两者都可以启动、监控和重启同一 Node.js 应用程序的多个隔离实例。即使其中一个失败，应用程序仍将保持活动状态。

### 编写无状态应用程序

在第 3 章中已提及，但值得再次强调：使你的应用程序无状态，以确保其可扩展且更具韧性。应该可以启动任意数量的实例并共享处理负载。

### 练习

浏览 Readline API 文档，编写一个小型控制台应用程序，在显示“Hello <name>”问候语之前提示用户输入姓名。

查看 Performance hooks API 文档，了解如何监控和提高代码效率。工作线程代码（来自上文“工作线程”部分）说明了性能标记和度量的基本用法。

如果想获得额外加分，请改进流示例（来自“流”部分），以解析传入的数据块，如上文所述。

### 总结

本章提供了一些更有用的 Node.js API 示例，但我鼓励你自行浏览文档并探索它们。文档总体不错，并展示了简单示例，但在某些地方可能过于简洁。如有必要，请在 SitePoint 上搜索更详尽的教程。

下一章将基于你的 Node.js 知识来开发一个实时多用户测验应用程序。

### 测验

- 1. process 对象提供：
  - a. 启动新线程的方式
  - b. 关于你的应用程序和环境的信息
  - c. 管理应用程序执行的工具
  - d. 以上全部

- 2. 文件系统 API 的名称为：
  - a. filesystem
  - b. file-system
  - c. fsystem
  - d. fs

- 3. 发出事件的对象：
  - a. 是 EventEmitter 类的实例
  - b. 运行 emit() 方法
  - c. 提供 on() 事件处理程序
  - d. 以上全部

- 4. Node.js 流提供：
  - a. 对更小、更易管理的数据块进行数据处理
  - b. 自定义事件管理
  - c. 处理线程管理
  - d. 异步函数管理

- 5. 工作线程最适合用于运行：
  - a. 异步 I/O 活动
  - b. CPU 密集型 JavaScript 操作
  - c. 非 Node.js 应用程序
  - d. 子进程

## 第 13 章：实时多人测验示例：概述

本章演示了一个用 Node.js 编写的实时多人测验。该应用程序比前几章中展示的更简单、自包含的示例更进一步。它具有更复杂的架构，但并未使用你之前未见过的任何模块或技术。我建议你按自己的节奏阅读解释，并在编辑器中查看代码，以便跟上正在发生的事情。

游戏允许任何玩家使用自己的配置选项（例如问题数量、评分、时间限制等）启动新测验。任意数量的其他玩家可以使用唯一代码加入该测验。

任意数量的测验游戏可以同时运行。玩家可能连接到不同的 HTTP 和 WebSocket 服务器，这些服务器必须在事件发生时保持同步。

本章描述了如何运行和玩游戏。以下章节将涵盖这些主题：

- 应用程序架构（第 14 章）
- Express 代码（第 15 章）
- WebSocket 代码（第 16 章）

### 源代码

源代码位于 code/ch13/nodequiz/ 目录中，但你可能会发现使用以下 Git 命令从 github.com/craigbuckler/nodequiz 拉取仓库更实用：

```
git clone https://github.com/craigbuckler/nodequiz
```

### 测验快速入门

该应用程序使用 [Docker]() 和 [Docker Compose]() 来下载和运行 Node.js 及数据库服务器。

#### 什么是 Docker？

Docker 提供了一种快速安装、配置和运行数据库等应用程序的方法。每个应用程序都在称为 **容器** 的隔离环境中启动。它有点像 Linux 虚拟机，但重量轻且无需持续维护。

Docker Compose 可以从单个命令运行任意数量的容器化应用程序。这使其非常适合管理 Web 应用程序依赖项，并且在所有平台上（无论你使用 Windows、macOS 还是 Linux）表现一致。类似的环境也可以部署到生产服务器。

如果你想了解更多信息，SitePoint 提供了 [面向 Web 开发者的 Docker]() 书籍和 [视频课程]()。

安装 Docker 后，导航到项目根目录（nodequiz），并使用 `docker-compose up` 在开发模式下启动应用程序。

所有软件依赖项都会下载并初始化，因此首次运行可能需要几分钟。终端会显示数据库和服务器活动日志。

启动后，在浏览器中访问 [http://quiz.localhost/](http://quiz.localhost/) 的测验。

### 多人测验

测验来自 Open Trivia Database 的 0 个问题。

导入问题...

在开始测验前，你必须导入一些问题，因此请单击 **导入问题...** 从 Open Trivia Database（一个免费使用的用户贡献的趣味问答问题数据库）检索一组问题。然后系统会提示你加入现有游戏。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_246_0.png)

或者你可以启动新游戏。

### 多人测验

新导入的问题：479

测验来自 Open Trivia Database 的 479 个问题。

导入问题...

#### 启动新游戏

| 设置 | 值 |
|------|-------|
| 你的名字 | Craig |
| 问题数量 | 10 |
| 第一次回答后的时间限制 | 5 秒 |
| 正确答案得分 | 1 分 |
| 最快玩家奖励 | 1 分 |
| 错误答案得分 | -1 分 |
| 未作答得分 | 0 分 |

进入测验大厅...

或加入另一场游戏...

任意数量的游戏可以使用不同配置同时运行，这会导致基于时间限制以及你是猜测还是拒绝回答问题而采取不同的策略。





一旦开始，游戏会被分配一个唯一代码——例如 a23，如下所示。其他人可以通过在 JOIN 屏幕上输入代码并进入大厅来加入此游戏。

### 等待其他玩家...

其他玩家可以通过加载 http://quiz.localhost/ 并输入游戏代码：a23 来加入此测验。

### 玩家

- Craig 已加入
- Another 已加入

与 2 名玩家开始测验

### 等待其他玩家...

其他玩家可以通过加载 http://quiz.localhost/ 并输入游戏代码：a23 来加入此测验。

### 玩家

- Craig 已加入
- Another 已加入

与 2 名玩家开始测验

任何玩家都可以开始游戏，游戏将进入第一个问题。第一个人回答后，倒计时计时器开始，因此其他所有人必须在规定时间内作答。

### 第 1 题，共 10 题

电影：布鲁斯·坎贝尔在《鬼玩人2》中装上链锯手后说出的经典金句是什么？

- 1: 极酷。
- 2: 极棒。
- 3: 好。
- 4: 完美。

分数会在题目之间和游戏结束时显示。计时器指示下一题即将到来。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_251_0.png)

要关闭测验，请在另一个终端中导航到项目根目录 (nodequiz) 并运行 docker-compose down。

查看演示视频以观看游戏运行情况。

### 摘要

该测验使用 Node.js 开发，采用少量第三方模块、原生 ES6 以及不到 60KB 的代码。它还具有可扩展性：随着流量增加，可以添加更多 Node.js HTTP 和 WebSocket 服务器。这带来了一些相当大的软件工程挑战，我们将在下一章中讨论。

## 第 14 章：示例实时多人测验：架构

本章描述了测验应用程序的架构和依赖项。内容确实比较复杂，因此如果你更愿意专注于 Node.js 和 Express 部分（第 15 章）以及 WebSocket 代码（第 16 章），可以跳过本章。话虽如此，那些章节中描述的技术决策都基于该架构，因此了解基础知识是有好处的。

### 为什么使用多个服务器进行开发？

你可以在单个服务器上开发和运行测验，该服务器运行数据库和一个同时启动 HTTP 和 WebSocket 服务器的 Node.js 应用程序。这样开发更简单，并且可以支持数十名并发用户。但是，随着流量增长，会出现问题。如果你的应用程序崩溃，所有人都会受影响，而且测验很难扩展：

- Node.js 应用程序在单个 CPU 核心上运行。

使用多核 CPU 的好处微乎其微：Node.js 只会使用一个核心。你可以使用集群（参见第 12 章），但这需要相当大的编码工作，并且你仍然受限于物理 CPU 的数量。

- 无法启动多个应用程序实例。

诸如 PM2 之类的进程管理器可以在不同的域和/或 HTTP 端口上启动应用程序的多个隔离实例。两个想要加入同一测验的玩家必须确保他们连接到同一个实例。

因此，测验使用多服务器架构，运行至少七个独立的无状态应用程序。可以在同一服务器上——甚至在不同服务器上——启动新的 Node.js 应用程序实例，它们将开始处理传入流量。服务器可以故障并重新启动，而不会出现明显的停机时间。

开发此应用程序的唯一可靠方法是从一开始就使用合适的架构。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_254_0.png)

本章及以下章节的视频介绍了设置过程。

### 1. 一个 PostgreSQL 数据库服务器

一个 PostgreSQL 数据库服务器实现了带有以下数据表的测验数据库：

- question：问题文本
- answer：带有正确/错误标志的答案文本
- game：单个游戏实例和配置
- player：连接到每个游戏的玩家
- pubsub：特定事件发生时共享到所有 WebSocket 服务器的数据

| 字段 | 类型 |
|-------|------|
| id | int2 |
| text | varchar(1000) |

| 字段 | 类型 |
|-------|------|
| id | int2 |
| question_id | int2 |
| text | varchar(500) |
| correct | bool |

| 字段 | 类型 |
|-------|------|
| id | int4 |
| question_offset | int2 |
| questions_asked | int2 |
| timeout_answered | int2 |
| score_correct | int2 |
| score_fastest | int2 |
| score_incorrect | int2 |
| score_noanswer | int2 |
| time_created | timestamp |
| time_started | timestamp |

| 字段 | 类型 |
|-------|------|
| id | int4 |
| game_id | int4 |
| name | varchar(10) |

| 字段 | 类型 |
|-------|------|
| id | int4 |
| game_id | int4 |
| type | varchar(20) |
| data | jsonb |
| queued | timestamp |

数据库使用架构中定义的约束来保证数据完整性。例如：

- 无法添加两个文本相同的问题
- 更改问题的 id 会自动更新关联答案记录的 question_id
- 删除游戏记录会自动删除与该游戏关联的 player 和 pubsub 记录

选择 PostgreSQL 用于该项目，因为它提供发布者–订阅者（或 pub-sub）服务。当应用程序更改数据库数据（发布）时，可以触发事件，从而通知所有订阅者。这意味着我们不需要将专用的 pub–sub 解决方案作为另一项依赖项。

项目根目录中的 .env 文件配置数据库连接凭据。/db/001-quiz.sql 文件在首次启动 PostgreSQL 时创建表架构。

请注意，Express 和 WebSocket 应用程序都使用 libshared/quizdb.js 中定义的同一个 Node.js 模块来进行所有数据库活动。

### 2. 两个 Express HTTP Web 服务器

Express 应用程序处理以下事项：

- 从 Open Trivia Database 导入问题
- 允许玩家使用特定默认设置开始新游戏
- 允许其他玩家加入该游戏

它提供所有客户端 HTML、CSS 和 JavaScript 文件。最终，同一游戏中的所有用户都会进入 URL /game/<gameCode>/<playerName>，其中：

- <gameCode> 是特定测验游戏的唯一代码
- <playerName> 是玩家的姓名

此时，每个用户都会连接到一个 WebSocket 服务器，该服务器控制进一步的交互——例如开始游戏和回答问题。

系统会启动两个隔离的 Web 服务器实例。这提供了更好的性能和冗余：如果一个 Web 服务器失败，另一个仍保持活动状态，而第一个正在重新启动。任何用户的传入 HTTP 请求都可以由任一服务器处理。

代码定义在 web 目录中。.env 配置文件和 libshared 目录也提供所有组件共享的代码。

### 3. 三个 WebSocket 服务器

WebSocket 服务器使用 ws 库来处理以下事项：

- 玩家加入游戏时的初始连接
- 为所有连接的玩家启动游戏
- 向所有玩家发送问题和答案
- 响应玩家选择并记录得分
- 当用户离开或游戏完成时断开用户连接

系统会启动三个隔离的 WebSocket 服务器实例。这提供了更好的性能和一定的冗余。如果服务器失败，连接到不同服务器的玩家的游戏应该继续进行。

当玩家连接时，他们在整个会话期间都保持连接到同一个 WebSocket 服务器。但是，同一测验游戏中的两名玩家可能会连接到不同的 WebSocket 服务器！

游戏使用 PostgreSQL 中的 pub–sub 功能保持同步：

- 当一个 WebSocket 服务器上发生事件（例如用户回答问题）时，该服务器会向 pubsub 表插入一条新记录。
- PostgreSQL 激活一个触发器，该触发器将包含新数据的事件发送到运行特定游戏相同实例的所有 WebSocket 服务器（订阅者）。
- 每个 WebSocket 服务器（包括最初接收请求的服务器）都会运行一个处理程序，以处理传入的事件数据。

代码定义在 ws 目录中。.env 配置文件和 libshared 目录也提供所有组件共享的代码。

### 4. 一个 Traefik 负载均衡器

Traefik 是一个反向代理和负载均衡器，它将所有传入的 HTTP 和 WebSocket 请求定向到合适（且最不繁忙）的服务器。

当应用程序运行时，可以通过 http://localhost:8080/ 访问和监控 Traefik 仪表板。

### 5. Adminer 数据库客户端

在开发模式下会启动一个（可选的）Adminer 数据库客户端，以便你可以检查 PostgreSQL 表数据。使用以下凭据访问 http://adminer.localhost/：



- 系统：PostgreSQL
- 服务器：dbserver（或 host.docker.internal 或你的 PC IP 地址）
- 用户名：quizuser
- 密码：quizpass
- 数据库：quiz

如果你宁愿使用首选的客户端应用程序来访问数据库，请将 localhost 作为服务器名称输入。Beekeeper Studio、DBeaver 和 Postbird 等常用选项应该兼容。

### Docker 开发环境

在单台服务器上安装、配置和启动所有七个应用程序（包含 Adminer 时为八个）将几乎没有时间用于开发！幸运的是，整个环境可以通过 Docker 管理，因此它可以在几秒钟内启动，并且仍然支持使用 nodemon 进行 Node.js 实时重启。

因此，Docker 是你需要安装的唯一软件依赖项。即使 Node.js 运行时也是由 Docker 管理的。

完整的 Docker 教程超出了本书的范围，但 web 和 ws 目录中有 Dockerfile 配置（web.Dockerfile 和 ws.Dockerfile），它们告诉 Docker 如何从轻量级 Node.js 16 Alpine Linux 基础镜像构建和运行 Express 和 WebSocket 应用程序。

两者都会创建一个 Docker 镜像。你可以将其视为包含运行应用程序所需的所有文件、库和可执行文件的磁盘镜像。

你可以启动任意数量的 Docker 镜像实例。运行中的实例称为 **容器**。你可以将其视为运行单个可执行文件（例如数据库或 Node.js 应用程序）的隔离 Linux 虚拟机。

启动容器只需要一个 docker run 命令。幸运的是，Docker Compose 可以使用在 docker-compose.yml 中定义的开发环境配置来管理和运行所有容器。它会执行以下操作：

- 声明所有容器、副本和重启策略。
- 从 .env 文件定义所有环境变量。
- 挂载磁盘存储卷，因此每次启动时无需重新初始化数据库。它还会在 web 和 ws 项目中挂载 libshared 模块目录。
- 覆盖某些 Dockerfile 设置以使用 nodemon 并启动 Node.js 调试服务器。
- 将所有容器连接到同一内部 Docker 网络。
- 配置 Traefik 负载均衡器。

从项目根目录以开发模式启动整个环境：

```
docker-compose up
```

终端会显示实时活动日志和任何错误。当 JavaScript 文件发生更改时，nodemon 会重启 web 和 ws 应用程序。

要优雅地关闭所有应用程序，请在项目根目录的另一个终端中运行以下命令：

```
docker-compose down
```

### Docker 生产环境

docker-compose-production.yml 定义了生产级别设置，因此 quiz 应用程序可以在实时服务器上运行。配置更简单，因为无需覆盖 Dockerfile 设置或启动 Adminer。

以生产模式启动应用程序，使用：

```
docker-compose -f ./docker-compose-production.yml up
```

### Docker Compose 适合生产环境吗？

可能不适合。在容器中运行 PostgreSQL 效率不高，还有更好的选择，例如 Docker Swarm 和 Kubernetes，用于跨多台服务器管理容器。但这超出了本书和大多数 Docker 书籍的范围！

### 摘要

设置开发环境很复杂，但你在开始时所做的选择可能会影响项目的长期成功。我们现在处于良好的位置，可以创建一个（大部分是）无状态的应用程序，从下一章的 Express 服务器开始。

## 第 15 章：实时多人问答示例：Express 代码

问答应用程序的 Express 部分：

- 从 Open Trivia 数据库导入问题
- 允许玩家使用特定默认值创建并启动新游戏
- 允许其他玩家加入该游戏

它提供所有客户端 HTML、CSS 和 JavaScript 文件。最终，同一游戏中的用户会到达 URL /game/<gameCode>/<playerName>，WebSocket 服务器（参见第 16 章）将接管并控制游戏玩法。

Docker 启动两个隔离的 HTTP 服务器，单个请求可能由 Traefik 负载均衡器定向到其中任何一个。即使来自同一用户在同一页面上的两个请求——例如 CSS 和 JavaScript 文件——也可能由不同的服务器提供。这很少是问题，因为 Web 默认是无状态的：应用程序避免在一台服务器上存储另一台服务器无法访问的状态。

在深入研究 Express 代码之前，我们先来看看数据库代码。

### 数据库库

PostgreSQL 数据库连接由 Node.js pg 库处理（参见文档）。它在 libshared/quizdb.js 模块中加载，该模块提供一系列用于 INSERT、UPDATE、SELECT 和 DELETE 记录的函数。web 和 ws 服务器都使用同一模块。

代码最初导入 pg 库并定义整数类型解析器。默认情况下，pg 将所有记录字段作为字符串返回，因此解析器可以将其转换为正确的类型：

```
import pg from 'pg';

// data type parsers
pg.types.setTypeParser(pg.types.builtins.INT2, v => parseInt(v, 10));
pg.types.setTypeParser(pg.types.builtins.INT4, v => parseInt(v, 10));
pg.types.setTypeParser(pg.types.builtins.INT8, v =>
parseFloat(v));
```

然后代码使用环境变量默认值定义一个“连接池”：

```
const pool = new pg.Pool({
  host: process.env.POSTGRES_SERVER,
  port: process.env.POSTGRES_PORT,
  database: process.env.POSTGRES_DB,
  user: process.env.POSTGRES_QUIZUSER,
  password: process.env.POSTGRES_QUIZPASS
});
```

连接池提供一组可重用的数据库连接客户端，你可以检出、使用、释放并重复使用。这有以下好处：

- 重用客户端时没有初始握手延迟。
- 每个客户端都是数据库的单独连接。与单个连接不同，它们可以同时发出请求。

以下是使用连接池连接的基本参数化 SQL 查询示例，它返回 question 表中 id 在 1 到 10 之间的所有记录：

```
// DB connection
const client = await pool.connect();

try {
  // fetch all questions with ids between 1 and 10
  const result = await client.query(
    'SELECT * FROM question WHERE id >= $1 AND id <= $2;',
    [1, 10]
  );
} catch(err) {
  console.log(err);
}
finally {
 // release client
 client.release();
}
```

SQL SELECT 字符串引用 $1 和 $2，它们分别由数组中第一个和第二个元素的值替换。查询成功执行时，将返回一组行对象数组。

创建单独的 SQL 命令可能很麻烦，很容易遗漏或颠倒数组参数。libshared/quizdb.js 模块有私有 dbSelect()、dbInsert()、dbUpdate() 和 dbDelete() 函数，使开发更加容易。例如，公共 playerCreate() 函数用于为特定游戏添加新玩家记录：

```
// create a new player
export async function playerCreate( game_id, name ) {
 return await dbInsert({
 table: 'player',
 values: { game_id, name },
 return: 'id'
 });
}
```

它使用表名、包含名称/值对的 values 对象以及用于获取添加记录 id 的 return 调用私有 dbInsert() 函数。dbInsert() 函数在发生错误时返回添加的 id 或 false：

```
// database INSERT
// pass object: { table: <tablename>, values: <{ n1: v1,... }>,
return: <field> }
async function dbInsert(ins) {
 const
 ret = ins.return ? ` RETURNING ${ ins.return }` : '',
 key = Object.keys( ins.values ),
 sym = key.map( (v,i) => `$${i + 1}` ),
 sql = `INSERT INTO ${ ins.table } (${ key.join() }) VALUES(${ sym.join() }) ${ ret };`,
 client = ins.client || await pool.connect();
 let success = false;
 try {
   // run insert
   const i = await client.query(sql, Object.values( ins.values ));
   // successful?
   success = i.rowCount === 1;
   // return value?
   if (success && ins.return) {
     success = i.rows[0][ ins.return ];
   }
 } catch(err) {
 } finally {
   if (!ins.client) client.release();
 }
 return success;
}
```

顶部的 const 值负责创建 SQL 字符串：

```
INSERT INTO player (game_id, name) VALUES ($1, $2) RETURNING id;
```

这里有四点需要注意：

- key 定义从 values 对象中提取的属性名称数组。
- sym 定义 $1 到 $N 字符串数组，与 key 数组中的项目数匹配。
- values 中的属性值使用 Object.values( ins.values ) 传递给 SQL 查询。
- 调用函数可以传递其自己的 pool.connect() 对象。在数据库事务中运行一系列更新时，这是必要的。





私有 dbUpdate() 方法类似，尽管它也接收一个带有名称/值对的 where 对象，以创建 SQL 字符串，例如：

```
UPDATE game SET time_started=$1 WHERE game_id=$2;
```

该函数确保名称和值正确解析：

```
// database UPDATE
// pass object: { table: <tablename>, values: <{ n1: v1,... }>,
// where: <{ n1: v1,... }> }
async function dbUpdate(upd) {
    const
        sym = [...Object.values( upd.values ), ...Object.values(
        upd.where )],
        vkey = Object.keys( upd.values ),
        val = vkey.map( (k, i) => `\$${ k }=$${ i + 1 }` ),
        ckey = Object.keys( upd.where ),
        cond = ckey.map( (k, i) => `\$${ k }=$${ i + val.length + 1 }`
    ),
    sql = `UPDATE ${ upd.table } SET ${ val.join() } WHERE ${ cond.join() }`;
    client = upd.client || await pool.connect();

    let updated = 0;

    try {
        // run update
        const u = await client.query(sql, sym);

        // successful?
        updated = u.rowCount;
    } catch(err) {
    } finally {
        if (!upd.client) client.release();
    }

    return updated;
}
```

记录删除 SQL 更简单。例如：

```
DELETE FROM game WHERE id=$1;
```

因此，dbDelete() 函数也是如此：

```
// database delete
// pass object: { table: <tablename>, where: <{ n1: v1,... }> }
// logical AND is used for all where name/value pairs
async function dbDelete(del) {
	const
	key = Object.keys( del.values ).map((v, i) => `$${ v }=$${ i + 1 }`),
	sql = `DELETE FROM ${ del.table } WHERE ${ key.join(' AND ' )}`;
	client = del.client || await pool.connect();

	let deleted = false;

	try {
		// run delete
		const d = await client.query(sql, Object.values( del.values ));
		deleted = d.rowCount;
	}
	catch(err) {
	}
	finally {
		if (!del.client) client.release();
	}

	return deleted;
}
```

最后，dbSelect() 是所有函数中最简单的，因为你必须指定自己的 SQL 字符串和参数数组：

```
// database SELECT
// pass SQL string and array of parameters
async function dbSelect(sql, arg = []) {
	const client = await pool.connect();
	try {
	const result = await client.query(sql, arg);
	return result && result.rows;
}
catch(err) {
console.log(err);
}
finally {
client.release();
}
}
```

原因是 SQL SELECT 查询可能多种多样且复杂。一些数据库库提供对象关系映射（ORM）方法来构建 SQL 查询字符串，但对于这个项目来说，这会有点大材小用！

### 问题数据库初始化

数据从 Open Trivia 数据库下载——这是一个免费使用的用户贡献问题和答案的仓库，带有 REST API。问题及其关联答案存储在问题和答案数据库表中。当用户首次访问测验主页时，可以由用户发起此操作。

### 应用程序启动时初始化数据？

应用程序可以在 Web 服务器启动时初始化问题。但是，可以启动任意数量的应用程序实例，每个实例都会尝试加载问题。将其设为用户请求可确保同一时间只有一台服务器加载问题。

.env 文件定义环境变量——包括数据库凭据和 QUIZ_QUESTIONS_MAX=500——以限制导入的问题数量。web/index.js 入口脚本加载模块并配置 Express 服务器：

```
// Express
import express from 'express';
import compression from 'compression';
```

```
// modules
import { questionCount, gameCreate, gameFetch } from
'./libshared/quizdb.js';
import { questionsImport } from './lib/questionsimport.js';
import * as libId from './libshared/libid.js';

// configuration
const cfg = {
  dev: ((process.env.NODE_ENV).trim().toLowerCase() !==
  'production'),
  port: process.env.NODE_PORT || 8000,
  domain: process.env.QUIZ_WEB_DOMAIN,
  wsDomain: process.env.QUIZ_WS_DOMAIN,
  title: process.env.QUIZ_TITLE,
  questionsMax: parseInt(process.env.QUIZ_QUESTIONS_MAX, 10)
};

// Express initiation
const app = express();

// use EJS templates
app.set('view engine', 'ejs');
app.set('views', 'views');

// GZIP
app.use(compression());

// body parsing
app.use(express.urlencoded({ extended: true }));
```

默认情况下，主页 / 路由使用 libshared/quizdb.js 中的 questionCount() 函数获取数据库中的问题数量（参见 else 块）：

```
// home page
app.get('/', async (req, res) => {
  if (typeof req.query.import !== 'undefined') {
    // import new questions and redirect back
    res.redirect(`/?imported=${ await questionsImport() }`);
  }
  else {
    // home page template
```

```
res.render('home', {
 title: cfg.title,
 questions: await questionCount(),
 questionsMax: cfg.questionsMax,
 imported: req.query?.imported || null
 });

 });
```

此计数和 questionsMax 会传递到 web/views/home.ejs 中的 HTML 视图。当可以加载更多问题时，它会显示一个带有 /?import 查询字符串的主页链接：

```
<% if (questions < questionsMax) { %>
<p><a href="/?import">Import questions&hellip;</a></p>
<% } %>
```

点击后，它会带有 ?import 查询字符串重新加载主页，这会触发上面的 if 块。这会执行 web/lib/questionsimport.js 中的 questionsImport() 并返回导入的问题数量。

然后代码会带有 ?imported=N 查询字符串重定向回主页，这会显示导入的问题数量。假设数据库中至少有一个问题，web/views/home.ejs 视图会显示 START 和 JOIN 游戏选项：

```
<% if (questions) { %>
<section class="tabs">
<article id="new">
<h2>START A NEW GAME</h2>
<!--- more code -->
<% } %>
```

### 导入问题的数量为何会有所不同？

Open Trivia 数据库 API 返回一组随机问题。有些可能是先前导入问题的重复，但数据库的 question.text 字段带有 UNIQUE 标志，以确保问题只能添加一次。

questionsImport() 函数有点长，因此请在编辑器中查看 web/lib/questionsimport.js。它使用一系列基于 Promise 的函数，通过 Promise.allSettled() 对 https://opentdb.com/api.php 的 Open Trivia API 进行最多十次并发调用。数据使用 node-fetch 模块获取。

### 原生 Node.js Fetch()

Deno 有用地实现了浏览器 Fetch API，因此你可以在服务器应用程序中使用它。类似的 Fetch API 在 Node.js 18 版本中到来，但它是实验性的。这里使用第三方模块以实现向后兼容性。

Open Trivia API 返回如下 JSON 数据：

```
{
  "response_code": 0,
  "results": [
    {
      "category": "History",
      "type": "multiple",
      "difficulty": "medium",
      "question": "The crown of the Empire State Building was
originally built
for what purpose?",
      "correct_answer": "Airship Dock",
      "incorrect_answers": [
        "Lightning Rod",
        "Antennae",
        "Flag Pole"
      ]
    },
    {
      "category": "Entertainment: Cartoon & Animations",
      "type": "multiple",
      "difficulty": "easy",
      "question": "Which of these is NOT a Disney cartoon character?",
      "correct_answer": "Daffy Duck",
      "incorrect_answers": [
        "Donald Duck",
        "Daisy Duck",
        "Scrooge McDuck"
      ]
    },
    {
      "category": "History",
      "type": "multiple",
      "difficulty": "hard",
      "question": "What was the original name of New York City?",
      "correct_answer": "New Amsterdam",
      "incorrect_answers": [
        "New London",
        "New Paris",
        "New Rome"
      ]
    }
  ]
}
```

这些数据被转换为 JavaScript 值，进行格式化，并且每个问题/答案集通过调用 libshared/quizdb.js 中的 questionAdd(question, answer) 函数添加到数据库中。每个问题和答案集都在数据库事务中插入，因此如果任何 SQL INSERT 操作失败，它们都会失败：

```
// add a new question and answer set
export async function questionAdd(question, answer) {
const client = await pool.connect();
let commit = false;

try {
// new transaction
await client.query('BEGIN');

// add question
const qId = await dbInsert({
client,
table: 'question',
values: {
text: question
},
return: 'id'
})
```




```
if (qId) {
// insert answers in sequence
let inserted = 0;
for (let item of answer) {
    const a = await dbInsert({
        client,
        table: 'answer',
        values: {
            question_id: qId,
            text: item.text,
            correct: item.correct
        }
    });
    if (a) inserted++;
}
// answers added?
commit = inserted === answer.length;
}
}
catch(err) {
}
finally {
// commit or rollback transaction
if (commit) {
    await client.query('COMMIT');
}
else {
    await client.query('ROLLBACK');
}
client.release();
}
return commit;
}
```

### 顺序数据库插入

代码可能在短时间内运行多个数据库 INSERT 命令。这更快，但问题和答案 ID 会以看似随机的顺序出现在数据库表中。例如，ID 为 1 的问题记录可能关联 ID 为 17、22、52 和 54 的答案记录。

对于索引数据库来说这不是问题，但在开发期间会使表格更难阅读！因此，问题和答案是按顺序逐个插入的。这也意味着按 answer.id 排序会返回按字母顺序排列的列表，而无需额外的 answer.order 字段。

### 开始新游戏

web/views/home.ejs 模板定义了一个 HTML 表单，用于配置和启动新游戏：

```
<form action="/newgame/" method="post">
<div class="formgrid">
    <label for="name">your name:</label>
    <div><input type="text" name="name" id="name" value=""
    minlength="1"
    maxlength="10" pattern="[A-Za-z0-9]{1,10}" required /></div>
    <label for="questions_asked">number of questions:</label>
    <div><input type="number" name="questions_asked"
    id="questions_asked"
    value="10" min="1" max="50" required /></div>
    <label for="timeout_answered">time limit after first answer:
    </label>
    <div><input type="number" name="timeout_answered"
    id="timeout_answered"
    value="5" min="5" max="60" required /> seconds</div>
    <label for="score_correct">score for correct answer:</label>
    <div><input type="number" name="score_correct"
    id="score_correct" value="1"
    min="-100" max="100" required /> points</div>
    <label for="score_fastest">bonus for fastest player:</label>
    <div><input type="number" name="score_fastest"
    id="score_fastest" value="1"
    min="-100" max="100" required /> points</div>
    <label for="score_incorrect">score for incorrect answer:
    </label>
    <div><input type="number" name="score_incorrect"
    id="score_incorrect"
    value="-1" min="-100" max="100" required /> points</div>
    <label for="score_noanswer">score for no answer:</label>
    <div><input type="number" name="score_noanswer"
    id="score_noanswer"
    value="0" min="-100" max="100" required /> points</div>
</div>
<button>ENTER QUIZ LOBBY&amp;hellip;</button>
</form>
```

表单将数据通过 HTTP POST 发送到 /newgame/ URL，由 web/index.js 中定义的路由处理：

```
// create a new game
app.post('/newgame', async (req, res) => {
  const
    gameId = await(gameCreate( req.body )),
    playerName = libId.clean( req.body.name );
  if (gameId === null) {
    // game creation error?
    res.status(500).render('error', {
      title: cfg.title,
      error: 'Game could not be started?'
    });
  }
  else {
    // redirect to game page using slug and user name
    res.redirect(`/game/${ libId.encode( gameId ) }/${ playerName }`);
  }
});
```

代码调用 libshared/quizdb.js 中的 gameCreate() 函数，并传递包含表单数据的 req.body 对象。这会在数据库 game 表中插入一条新记录并返回其 ID——通过调用私有 dbInsert() 函数（如上文“数据库库”部分所示）：

```
// create a new game
export async function gameCreate(data) {
    const qCount = await questionCount();

    return await dbInsert({
        table: 'game',
        values: {
            question_offset : Math.floor( Math.random() * qCount ), // random start q
            questions_asked : clamp(1, data.questions_asked, 50),
            timeout_answered: clamp(5, data.timeout_answered, 60),
            score_correct   : clamp(-100, data.score_correct, 100),
            score_fastest   : clamp(-100, data.score_fastest, 100),
            score_incorrect : clamp(-100, data.score_incorrect, 100),
            score_noanswer  : clamp(-100, data.score_noanswer, 100)
        },
    });
}
```

请注意：

- 每个游戏记录都有一个唯一的 ID 整数，用于标识游戏。

该数字可能变得很长且容易被猜中。如果你当前正在玩游戏 99，可以尝试加入游戏 100 或 101，成功率很高。

因此，游戏 ID 使用 libshared/libid.js 中的 encode() 和 decode() 加密为字符串。该字符串还避免使用容易混淆的字符，例如零和大写“o”以及一和大写“I”。

然后玩家可以告诉其他人加入游戏 a23，而不是游戏 1。

- clamp() 是一个私有函数，用于确保值在下限和上限之间：

```
// return integer between low and high values
function clamp(min = 0, value = 0, max = 0) {
    return Math.max(min, Math.min(parseInt(value || '0', 10)
    || 0,
    max));
}
```

- game.question_offset 定义起始问题。它被设置为 0 到数据库问题数量之间的随机数。

- game.time_created 会自动设置为数据库创建游戏的日期/时间（time_created timestamp NOT NULL DEFAULT NOW()）。

- game.time_started 初始为 NULL，但最终会被设置为游戏开始的日期/时间。加入游戏时会检查此值，以确保玩家不能在测验进行中途加入。

假设已创建游戏记录，浏览器会将用户重定向到 URL /game/<gameCode>/<playerName>，例如 /game/a23/Craig。失败时会使用 web/views/error.ejs 视图显示一条消息。

### 加入游戏

web/views/home.ejs 模板还定义了一个用于加入游戏的 HTML 表单，该表单将用户名和游戏代码通过 HTTP POST 发送到 /joingame/ 路由：

```
<form action="/joingame/" method="post">
<div class="formgrid">
    <label for="namejoin">your name:</label>
    <div><input type="text" name="name" id="namejoin" value=""
    minlength="1"
    maxlength="10" pattern="[A-Za-z0-9]{1,10}" required /></div>
    <label for="slug">game code:</label>
    <div><input type="text" name="slug" id="slug" value=""
    minlength="3"
    maxlength="8" autocomplete="off" required /></div>
</div>
<button>ENTER QUIZ LOBBY&hellip;</button>
</form>
```

表单将数据通过 HTTP POST 发送到 /joingame/ URL，由 web/index.js 中定义的路由处理：

```
// join an existing game
app.post('/joingame', (req, res) => {
  // redirect to game page using slug and user name
  res.redirect( `/game/${ libId.clean( req.body.slug
    .toLowerCase() ) || 'x' }/${ libId.clean( req.body.name ) }` );
});
```

这会接收数据，清理字符串，并将用户重定向到 URL /game/<gameCode>/<playerName>，例如 /game/a23/Craig。

### 测验页面

所有开始或加入游戏的玩家都会到达 URL /game/<gameCode>/<playerName>，其中：

- <gameCode> 是特定测验游戏的唯一代码
- <playerName> 是玩家的姓名

这由 web/index.js 中的 Express 路由函数处理：

```
// game page
app.get('/game/:slug/:name', async (req, res) => {
```

```
// get game ID and player name
const
  slug = req.params.slug,
  gameId = libId.decode( slug ),
  game = gameId === null ? null : await gameFetch( gameId ),
  gameValid = game && gameId === game.id,
  playerName = libId.clean( req.params.name ) || 'Player';

if (gameValid && game.time_started === null) {
  // game open for players
  res.render('game', {
    domain: cfg.domain,
    wsDomain: cfg.wsDomain,
    slug,
    title: cfg.title,
    game,
    playerName
  });
}

else {
  // game has been started or is invalid
  // const url = `${cfg.domain }/game/${ slug }`;
  res.status(gameValid ? 403 : 404).render('error', {
    title: cfg.title,
    error: gameValid ? `You were too late to join the game at
${url} : The
game at ${url} is not valid. Did you enter it
correctly?`
  });
}
});
```

该函数将游戏代码解码为整数，并通过调用 libshared/quizdb.js 中的 gameFetch() 从数据库获取游戏信息：

```
// fetch game data
export async function gameFetch( gameId ) {
  const game = await dbSelect('SELECT * FROM game WHERE id=$1;',
```


[ gameId ]);
return game?.[0];
}

假设游戏 ID 有效且游戏的 time_started 值为 NULL，
则代码会渲染位于 web/views/game.ejs 的模板。配置
变量会传递给模板中的客户端脚本：

```
<script type="module">
window.cfg = {
wsDomain: '<%= wsDomain %>',
gameId: '<%= game.id %>',
playerName: '<%= playerName %>'
};
</script>
<script type="module" src="/js/main.js"></script>
```

这会配置 web/static/js/main.js 中客户端脚本使用的值。

在必要时，会使用 web/views/error.ejs 模板显示错误：

- 无效的游戏 ID 会返回 HTTP 404 Not found 错误。
- 已开始的游戏（time_started 不为 NULL）会返回 HTTP 403 Forbidden 错误。

### 摘要

应用程序的 Express 部分说明了如何将 URL 路由解析为触发服务器端功能。

此时，所有加入游戏的玩家都已加载 web/views/game.ejs 模板。此后的所有测验游戏处理现在都使用客户端 JavaScript 和 WebSocket 服务器消息处理（参见第 16 章）。Express 已完成它的任务！

## 第 16 章：实时多人测验示例：WebSocket 代码

第 11 章介绍了 WebSocket，它在客户端浏览器和服务器之间建立双向交互通信通道。

我们的测验应用程序启动三个 WebSocket 服务器，可启动的服务器数量没有限制。但是：

- 用户会连接到单个服务器，并在整个会话期间保持连接。
- 同一游戏中的两个用户 *可能* 连接到不同的 WebSocket 服务器。

### 发起 WebSocket 连接

位于 web/static/js/main.js 的客户端 JavaScript 会发起到 WebSocket 服务器地址的连接，并在连接建立时发送 gameInit 消息。请注意，window.cfg.wsDomain、window.cfg.gameId 和 window.cfg.playerName 是 Express 传递给 web/views/game.ejs 模板的值：

```
// client-side code
// handle WebSocket communication
const ws = new WebSocket( window.cfg.wsDomain );
// connect to server and send game ID and initial player name
ws.addEventListener('open', () => {
sendMessage( 'gameInit', { gameId: window.cfg.gameId,
playerName: window.cfg.playerName } );
});

// send message
function sendMessage(type, data = null) {
  ws.send( `${ type }:${ JSON.stringify( data ) }` );
}
```

现在，事件处理函数可以接收来自 WebSocket 服务器的传入消息：

```
// receive message
ws.addEventListener('message', e => {
  // process...
});
```

位于 ws/index.js 的服务器端脚本会初始化一个 [ws 库] WebSocketServer 对象，并监听新的客户端连接和传入消息：

```
// server
ws = new WebSocketServer({ port: cfg.wsPort, perMessageDeflate: false });

// client connected
ws.on('connection', (socket, req) => {
  console.log(`connection from ${ req.socket.remoteAddress }`);

  // message received from client
  socket.on('message', async (msg) => {
    // process...
  });
}
```

### WebSocket 消息格式

测验应用程序对客户端或服务器发送的所有 WebSocket 消息都使用相同的格式。标识类型的字符串后跟一个冒号字符和 JSON 格式的负载数据：

```
messageType: { jsondata }
```

例如，上面所示的 gameInit 消息会在发起 WebSocket 连接后不久，将游戏 ID 和玩家名称传递给服务器：

```
gameInit: { "gameId": "a23", "playerName": "Craig" }
```

当接收到来自玩家的消息时，WebSocket 服务器可能会立即执行某些操作。但是，大多数消息会转发到所有用户连接到同一游戏的 WebSocket 服务器。然后，每个 WebSocket 服务器（包括最初接收消息的服务器）都会处理该消息，并在大多数情况下将其传回其连接的客户端，在客户端上发生 DOM 和游戏状态更新。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_282_0.png)

### PostgreSQL 发布-订阅

消息使用 PostgreSQL 的 pub–sub 功能广播到所有 WebSocket 服务器。pubsub 表包含以下字段：

- id: 自增整数
- game_id: 游戏 ID 整数（未编码）（game.id 的外键）
- type: 消息类型
- data: 采用快速 JSONB 二进制格式的消息负载
- queued: 当前时间戳

当单个 WebSocket 服务器想要共享事件时，它会使用 libshared/quizdb.js 中的 broadcast() 函数向 pubsub 表插入一条新记录：

```
// broadcast an event
export async function broadcast( game_id, type, data ) {
    return await dbInsert({
        table: 'pubsub',
        values: { game_id, type, data },
        return: 'id'
    });
}
```

名为 pubsub_insert_trigger 的数据库触发器会在向 pubsub 表插入记录时调用 sub_insert_notify() 函数。这会执行 PostgreSQL pg_notify() 命令，将记录发送给所有订阅者：

```
CREATE OR REPLACE FUNCTION pubsub_insert_notify()
RETURNS trigger AS
$BODY$
BEGIN
    PERFORM pg_notify('pubsub_insert', row_to_json(NEW)::text);
    RETURN NULL;
END;
$BODY$
LANGUAGE plpgsql VOLATILE
COST 100;
CREATE TRIGGER "pubsub_insert_trigger"
AFTER INSERT ON public.pubsub FOR EACH ROW
EXECUTE FUNCTION pubsub_insert_notify();
```

在 libshared/quizdb.js 中定义了一个扩展 Node.js EventEmitter 类的 PubSub 对象：

```
// pubsub event emitter
class PubSub extends EventEmitter {
  constructor(delay) {
    super();
  }

  async listen() {
    if (this.listening === true) {
    this.listening = true;

    const client = await pool.connect();

    client.on('notification', event => {
      try {
        const payload = JSON.parse( event.payload );
        if ( payload ) {

          this.emit(
            `event:${ payload.game_id }`,
            {
              gameId: payload.game_id,
              type: payload.type,
              data: payload.data
            }
          );
        }
      }
      catch (e) {
      }
    });

    client.query('LISTEN pubsub_insert;');
  }
}
```

会实例化并导出一个名为 pubsub 的单个对象实例。会调用 listen() 方法，该方法连接到数据库，并在发生通知事件时定义处理函数。这会发出一个名为 event:<gameId> 的 Node.js 事件，其负载对象包含 gameId、type 字符串和 JSON 解析后的 data 对象：

```
export const pubsub = new PubSub();
await pubsub.listen();
```

然后，每个服务器上的游戏实例会使用 pubsub.on 方法订阅 event:<gameId> 事件：

```
import * as db from '../libshared/quizdb.js';

// abbreviated code
class Game {
  #handlerFunction = async e => await this.#eventHandler(e);

  // initialize game
  async create( gameId ) {
    this.gameId = gameId;

    // monitor incoming events
    this.db.pubsub.on(`event:${ this.gameId }`,
    this.#handlerFunction);
  }
}
```

当发生事件时，会调用私有 #eventHandler() 函数。它接收传入数据并可以相应地做出反应：

```
// incoming event sent to all game servers
async #eventHandler({ gameId, type, data }) {
  console.log('Shared server event', type, data);
  // ...
  // handle server event (on all servers)
  switch (type) {
    //...
  }
}
```

### 游戏逻辑

本节概述了游戏逻辑，涵盖从加入、开始、游玩到完成测验的过程。请注意以下几点：

- 位于 web/static/js/main.js 的客户端 JavaScript 会在发生事件时（例如回答问题）将消息从客户端发送到 WebSocket 服务器。
- 位于 ws/index.js 的 WebSocket 服务器端 JavaScript 会接收来自客户端的消息并执行相应功能。在大多数情况下，消息会广播到运行同一游戏的所有 WebSocket 服务器。它们接收数据并将其传回该游戏上的所有连接客户端。
- 位于 web/static/js/main.js 的客户端 JavaScript 会接收传入消息并相应地更新 DOM 或游戏状态。

HTML <body> 类会设置为传入消息类型。这可以根据游戏状态触发 CSS 显示或隐藏特定元素。

在某些情况下，客户端上发生的操作在被传输到所有 WebSocket 服务器及其连接的客户端，并从服务器接收回来之前，都不会产生任何效果！

### 加入游戏

当玩家访问 URL /game/<gameCode>/<playerName>（例如 /game/a23/Craig）上的有效游戏时，客户端会与单个服务器建立 WebSocket 连接并发送 gameInit 消息。例如：

```
gameInit:{"gameId": "a23", "playerName": "Craig" }
```

这会触发 WebSocket 服务器上的消息事件处理函数，从而启动游戏（if 块）：



```javascript
// message received from client
socket.on('message', async (msg) => {
    // parse message
    msg = parseMessage(msg);

    // initialize player and game
    if (!player && msg.type === 'gameInit' && msg.data) {
        player = new Player();
        const pid = await player.create( msg.data.gameId,
        msg.data.playerName,
        socket );
        if (!pid) player = null;
    }
    else {
        // pass message to game object
        msg.data = msg.data || {};
        msg.data.playerId = player.id;
        await player.game.clientMessage( msg );
    }
});
```

新的 Player 对象使用 ws/lib/player.js 中定义的类创建。运行其 create( gameId, playerName, socket ) 方法：

```javascript
// initialize new player
async create( gameId, playerName, socket ) {
    // player properties
    this.name = playerName;
    this.#socket = socket;

    // initialize game
    this.gameId = gameId;
    this.game = await GameFactory( gameId );
    if ( !this.game ) return null;

    // send existing players to new player
    this.send('player', this.game.playerAll())

    // create this player
    this.id = await db.playerCreate( this.gameId, playerName );

    if ( !this.id ) return null;

    // add player to game
    this.game.playerAdd( this );

    return this.id;
}
```

### 为什么要运行 create() 方法?

Player 类在创建对象实例时会运行构造函数。不幸的是，构造函数不能是异步的，因此有必要运行另一个方法来处理初始化。

Player 对象跟踪用户的 ID、游戏 ID、名称、得分，而 WebSocket 连接由 send() 方法用于向单个玩家发送消息：

```javascript
// send message to player
send( type = 'ws', data = {} ) {
  if ( this.#socket ) {
    this.#socket.send( `{ type }:${ JSON.stringify(data) }` );
  }
}
```

Player create() 将 gameId 传递给 ws/lib/game.js 中定义的 GameFactory() 函数：

```javascript
// active games
const gameActive = new Map();

// create and manage active game objects
export async function GameFactory( gameId ) {
  // game instance not exists?
  if ( !gameActive.has( gameId ) ) {
    // create new game instance
    const game = new Game();
    if ( await game.create( gameId ) ) {
      gameActive.set( gameId, game );
    }
  }
  console.log(`Game ${ gameId } added - active games on this server: ${ gameActive.size }`);

  return gameActive.get( gameId ) || null;
}
```

Game 对象跟踪游戏状态和已连接的玩家。它们负责从单个客户端接收消息，将该消息广播到所有 WebSocket 服务器，再接收该消息，并将其发送到同一游戏上的所有已连接客户端。

当每个 WebSocket 服务器上的第一个玩家加入特定游戏时，GameFactory() 函数会创建并返回一个新的 Game 对象。该对象在 gameActive JavaScript Map 中被引用，使用游戏 ID 整数作为引用。在同一 WebSocket 服务器上加入同一游戏的所有后续玩家都会收到相同的 Game 对象。

接下来，加入的客户端会收到一条 player 消息，其中包含所有现有玩家 ID 和名称的数组（来自 Game 对象的 playerAll() 方法）。收到后，客户端 web/static/js/player.js 脚本中的 init() 函数会将每个玩家添加到 HTML <table> 中，并将 DOM 引用存储在名为 player 的 Map 中：

```javascript
// CLIENT-SIDE CODE
const
  pList = document.getElementById('player'),
  pNum = document.getElementById('pnum'),
  player = new Map();

// add new players
export function init(pAll, showScore = false) {
  clear(pList);
  player.clear();
  pAll.forEach(p => add(p, showScore));
}

// add a new player
export function add( p, showScore = false ) {
 if (!p.id || player.has(p.id)) return;

 const item = document.createElement('tr');
 (item.appendChild(document.createElement('th'))).textContent = p.name;
 const info = item.appendChild(document.createElement('td'));
 info.textContent = showScore ? p.score || 0 : 'joined';

 const pObj = {
 name: p.name,
 node: pList.appendChild(item)
 };
 pObj.info = pObj.node.getElementsByTagName('td')[0];

 player.set(p.id, pObj);
 pNum.textContent = player.size;
}
```

现在通过调用 libshared/quizdb.js 中的 playerCreate() 函数将玩家添加到数据库的 player 表中：

```javascript
// create a new player
export async function playerCreate( game_id, name ) {
 return await dbInsert({
 table: 'player',
 values: { game_id, name },
 return: 'id'
 });
}
```

假设玩家可以插入数据库，则将 Player 对象 (this) 传递给 Game 对象的 playerAdd() 方法：

```javascript
// add player to game
async playerAdd( player, broadcast = true ) {
 // add player to this server
 this.player.set( player.id, player );

 // broadcast event
 if (broadcast) {
   await db.broadcast(
       this.gameId,
       'playerAdd',
       { id: player.id, game_id: this.gameId, name: player.name }
   );
 }
}
```

这会将带有新玩家 ID、游戏 ID 和名称的 playerAdd 消息广播到所有 WebSocket 服务器。这些服务器将其发送到同一游戏上的所有已连接客户端（包括加入的玩家）。收到后，客户端 web/static/js/player.js 脚本（如上所示）中的 add() 函数会将新玩家添加到同一个 HTML <table> 中。

### 开始游戏

加入后，任何玩家都可以点击“开始测验”按钮。这会向一个 WebSocket 服务器发送一条 start 消息，该服务器将其广播到所有服务器并返回给所有客户端。每个客户端会调用客户端 web/static/js/player.js 脚本中的 start() 函数，该函数显示哪个玩家开始了游戏，并使用 web/static/js/timer.js 中的 startTimer() 函数初始化一个五秒倒计时计时器：

```javascript
// CLIENT-SIDE JAVASCRIPT
// started
export function start(pId) {
    if (!player.has(pId)) return;
    player.get(pId).info.textContent = 'started game';
    startTimer();
}
```

WebSocket 服务器（ws/lib/game.js）上的 Game 对象接收 start 消息并调用私有 #questionNext() 方法：

```javascript
// incoming client event
async clientMessage({ type, data }) {
  console.log('Data from client', type, data);
  // handle client event (on single server)
  switch (type) {
  case 'start':
    // fetch first question
    this.#state.current = type;
    // no question found?
    if (!await this.#questionNext( timerDefault )) {
      await db.broadcast( this.gameId, 'gameover' );
    }
    break;
  }
}
```

#questionNext() 方法确定是否可以提出更多问题，从数据库获取下一个问题，并在五秒延迟后使用 questionactive 消息类型将其广播到所有 WebSocket 服务器：

```javascript
// fetch and broadcast next question
async #questionNext( delay ) {
// can ask next question?
if (this.#state.question >= this.cfg.questions_asked) return;
// fetch next question and answer set
const qSet = await db.questionFetch( this.#state.question +
this.#question_offset );
if (!qSet) return;
qSet.num = this.#state.question + 1;
this.#setTimer(async () => {
await db.broadcast( this.gameId, 'questionactive', qSet );
}, delay || 1);
return qSet.num;
}
```

libshared/quizdb.js 中定义的 questionFetch() 函数返回一个对象，包含问题文本和一个答案对象数组，其中一个对象的 correct 属性设置为 true：

```javascript
// fetch next question and answer set
export async function questionFetch( qNum ) {
    // fetch question
    const
    qCount = await questionCount(),
    question = await dbSelect('SELECT * FROM question ORDER BY id
    LIMIT 1
    OFFSET $1', [ qNum % qCount ]);

    if (question.length !== 1) return null;

    // fetch answers
    const answer = await dbSelect('SELECT * FROM answer WHERE
    question_id=$1 ORDER
    BY id;', [ question[0].id ]);

    if (!answer.length) return null;

    return {
        text: question[0].text,
        answer: answer.map( a => { return { text: a.text, correct:
        a.correct } })
    }
}
```

请注意，PostgreSQL OFFSET 子句根据当前游戏定义的随机 question_offset 获取下一个问题。

### 回答问题

当每个客户端收到 questionactive 消息时，它会运行客户端 web/static/js/question.js 脚本中的 show() 函数以显示问题和可能的答案按钮：

```javascript
// CLIENT-SIDE JAVASCRIPT
// show question
export function show( q ) {
    currentQuestion = q;
    currentQuestion.answered = null;

    clear(question);
    clear(answers);
```





answers.classList.remove( answeredClass );
qNum.textContent = q.num;
question.innerHTML = q.text;
currentQuestion.answerNode = [];
q.answer.forEach((ans, idx) => {
    const button = document.createElement('button');
    button.value = idx;
    button.innerHTML = '<span>${idx+1 }:</span> ${ ans }';
    currentQuestion.answerNode[idx] = answers.appendChild(button);
});
}

当玩家回答问题时——通过点击按钮或按下键盘上的相关数字（1 到 4）——客户端 web/static/js/question.js 脚本中的 questionAnswered() 函数会验证其有效性，高亮按钮，并引发名为 answered 的自定义事件：

```
// CLIENT-SIDE JAVASCRIPT
// answer event handlers
answers.addEventListener('click', questionAnswered);
window.addEventListener('keydown', questionAnswered);
// user answers a question
function questionAnswered( e ) {
    // already answered?
    if ( !currentQuestion || currentQuestion.answered == null )
        return;
    let ans = null;
    if (e.type == 'click') {
        // button click
        // ans = e.target && e.target.nodeName === 'BUTTON' ?
        parseInt(e.target.value,
            10) : null;
        if (ans > currentQuestion.answer.length) ans = null;
    }
    else {
// keypress
ans = e.key >= '1' && e.key <= String(currentQuestion.answer.length) ?
    parseInt(e.key, 10) - 1 : null;
}

if (ans === null) return;

// highlight answer
currentQuestion.answered = ans;
answers.classList.add( answeredClass );
currentQuestion.answerNode[ans].classList.add( answeredClass );

// raise custom event
document.dispatchEvent( new CustomEvent( 'answered', { detail:
ans } ) );
}
```

这会触发客户端 web/static/js/main.js 脚本中的一个处理程序函数，该函数向连接的 WebSocket 服务器发送 questionanswered 消息：

```
// CLIENT-SIDE JAVASCRIPT
// question answered event
document.addEventListener('answered', e => {
    if (state.current === 'questionactive')
        sendMessage('questionanswered', {
            answer: e.detail
        });
});
```

这会触发 ws/lib/game.js 中 Game 对象的 clientMessage() 函数：

```
// incoming client event
async clientMessage({ type, data }) {
    console.log('Data from client', type, data);
    // handle client event (on single server)
    switch (type) {
        // ...
        case 'questionanswered':
  // player answers question
  if (this.#state.current !== 'questionactive') return;

  // calculate player score
  const correct = this.#state.activeQuestion.answer[
    data.answer
  ].correct;
  data = {
    playerId: data.playerId,
    score: correct ? this.cfg.score_correct :
      this.cfg.score_incorrect,
    fastest: correct && !this.#state.correctGiven
  };

  // fastest correct bonus?
  if (data.fastest) data.score += this.cfg.score_fastest;

  // first answer controls flow
  if (!this.#state.playersAnswered) {
    let timeout = 100;

    // first response?
    if (!this.#state.playersAnswered && this.player.size > 1) {
      // send question timeout warning
      timeout = this.cfg.timeout_answered * 1000;
      await db.broadcast( this.gameId, 'questiontimeout', {
        timeout
      });
    }

    // complete question
    if (timeout) {
      this.#setTimer(async () => {
        // broadcast correct answer
        await db.broadcast( this.gameId, 'questioncomplete', {
          correct:
            this.#state.activeQuestion.answer.findIndex(a => a.correct)
        });
      });
    }

    // show scoreboard
    this.#setTimer(async () => {
await db.broadcast( this.gameId, 'scoreboard' );
        // next question or game over?
        if (!(await this.#questionNext( timerDefault ))) {
            await db.broadcast( this.gameId, 'gameover' );
        }});
        }, timeout);
        }
        }
        break;
        }
        // broadcast message to all servers
        if (type) await db.broadcast( this.gameId, type, data );
        }
}
```

它根据游戏设置计算玩家的得分（正确、错误或最快响应）。这会广播到所有服务器，当通过 #eventHandler() 方法接收到时，它们会更新玩家得分（不会广播到各自的客户端）：

```
// incoming event sent to all game servers
async #eventHandler({ gameId, type, data }) {
    console.log('Shared server event', type, data);
    if (gameId !== this.gameId || !type) return;
    // handle server event (on all servers)
    switch (type) {
    // ...
    // player answers question
    case 'questionanswered':
        if (this.#state.current !== 'questionactive') return;
        const p = this.player.get( data.playerId );
        if (p) {
p.scoreQuestion = data.score;
this.#state.correctGiven = data.fastest;
this.#state.playersAnswered++;
}
// ...
}
// send to all clients
if ( type ) this.#clientSend( type, data );
// clean up completed game
if (this.#state.current === 'gameover') {
db.pubsub.off( `event:${this.gameId}`, this.#handlerFunction);
await gameComplete( this.gameId );
}
}
```

然后，在接收到第一个答案响应的 WebSocket 服务器上会启动一系列事件：

- 它向所有服务器和客户端广播 questiontimeout。接收到后，每个客户端会启动 game.timeout_answered 秒的计时器，指示用户有多长时间可以响应（参见 web/static/js/main.js）：

```
// CLIENT-SIDE JAVASCRIPT
// receive message
ws.addEventListener('message', e => {
const { type, data } = parseMessage( e.data );
if ( !type || !data ) return;
console.log( 'Data from server:', type, data );
switch ( type ) {
case 'questiontimeout':
startTimer( data.timeout );
break;
}
```

- 服务器上也会启动一个相同的计时器。计时器结束后，它会广播包含正确答案的 questioncomplete 消息。接收到后，每个客户端会运行客户端 web/static/js/question.js 脚本中的 correctAnswer() 函数来高亮显示相应的按钮：

```
// CLIENT-SIDE JAVASCRIPT
// receive message
ws.addEventListener('message', e => {

  const { type, data } = parseMessage( e.data );
  if ( !type || !data ) return;

  console.log( 'Data from server:', type, data );

  switch ( type ) {
    case 'questioncomplete':
      question.correctAnswer( data.correct );
      break;
  }
```

- 又过了五秒后，服务器向每个服务器广播 scoreboard 消息。接收到后，每个服务器会将计算出的玩家总分追加到消息中，并在 Game #eventHandler() 方法（ws/lib/game.js）中将其发送到其连接的客户端：

```
// incoming event sent to all game servers
async #eventHandler( { gameId, type, data } ) {

  console.log( 'Shared server event', type, data );

  if ( gameId !== this.gameId || !type ) return;

  // handle server event (on all servers)
  switch ( type ) {

    // show scoreboard
    case 'scoreboard':
      if ( this.#state.current !== 'questioncomplete' ) return;
      this.#state.current = type;
      this.player.forEach( p => p.scoreTotal +=
        p.scoreQuestion );
      data = this.playerAll();
      break;
}
// send to all clients
if (type) this.#clientSend( type, data );
```

接收到后，每个客户端会执行 web/static/js/player.js 中的 score() 函数来更新玩家总分。这会使用更新后的分数重新生成玩家表，得分最高的玩家排在最前面：

```
// CLIENT-SIDE JAVASCRIPT
// update scores
export function score(pAll) {
init( pAll.sort((a, b) => b.score - a.score), true );
}
```

- 服务器调用 Game 对象的 #questionNext() 方法来获取下一个问题。又过了五秒后，这会作为新的 questionactive 消息发送，流程重新开始。

当问题数量达到 game.questions_asked 时，该方法返回 undefined。发生这种情况时，服务器会向所有服务器广播 gameover 消息，该消息由 (ws/lib/game.js) 中的 #eventHandler() 方法处理：

```
// incoming event sent to all game servers
async #eventHandler({ gameId, type, data }) {
console.log('Shared server event', type, data);
if (gameId !== this.gameId || !type) return;
// handle server event (on all servers)
switch (type) {
// game over
case 'gameover':
this.state.current = type;
data = {};
break;
}
// send to all clients
if (type) this.#clientSend( type, data );
}
```





```javascript
// clean up completed game
if (this.#state.current === 'gameover') {
  db.pubsub.off('event:${this.gameId}', this.#handlerFunction);
  await gameComplete(this.gameId);
}
```

每个服务器都会运行 gameComplete() 函数来删除 Game 对象以及数据库游戏表中的关联记录（只有第一个会成功）。这会导致该游戏的 player 和 pubsub 表中发生级联删除：

```javascript
// remove active game
async function gameComplete(gameId) {
  if (!gameActive.has(gameId)) return;
  await db.gameRemove(gameId);
  gameActive.delete(gameId);
  console.log(`Game ${gameId} removed - active games on this server. =>${gameActive.size}`);
}
```

相同的 gameover 消息会发送给所有已连接的客户端。收到后，每个客户端都会显示带有开始或加入新游戏链接的“游戏结束”消息。

#### 离开游戏

如果用户关闭或刷新浏览器，服务器上的 ws/index.js 中会触发 WebSocket 关闭事件处理程序：

```javascript
// client connection closed
socket.on('close', async () => {
  // remove player
  if (player) {
    await player.game.playerRemove(player);
  }
  console.log(`disconnection from ${req.socket.remoteAddress}`);
});
```

它会调用 ws/lib/game.js 中 Game 对象的 playerRemove() 方法：

```javascript
// remove player from game
async playerRemove(player) {
  // delete from database
  await db.playerRemove(player.id);
  // broadcast event
  await db.broadcast(
    'this.gameId',
    'playerRemove',
    { id: player.id }
  );
}
```

这会使用 libshared/quizdb.js 中的 playerRemove() 函数从数据库 player 表中删除该玩家：

```javascript
// remove a player
export async function playerRemove(playerId) {
  return await dbDelete({
    table: 'player',
    values: { id: playerId }
  });
}
```

随后，它会向所有 WebSocket 服务器广播 playerRemove 消息。各服务器上的 Game #eventHandler() 会接收该消息，并删除玩家引用：

```javascript
// incoming event sent to all game servers
async #eventHandler({ gameId, type, data }) {
  console.log('Shared server event', type, data);
  if (gameId !== this.gameId || !type) return;
  // handle server event (on all servers)
  switch (type) {
    // remove player
    case 'playerRemove':
      if (this.player.has(data.id)) {
        this.player.delete(data.id);
      }
      break;
  }
}
```

最后，相同的 playerRemove 消息会发送给所有客户端。收到后，每个客户端都会执行 web/static/js/player.js 中的 remove() 函数，从内存和 DOM 中删除玩家：

```javascript
// remove existing player
export function remove(p) {
  if (!p.id || !player.has(p.id)) return;
  pList.removeChild(player.get(p.id).node);
  player.delete(p.id);
}
```

### 练习

尝试使用第 4 章中提供的说明调试测验应用程序。这次不像以前那么简单，因为单个用户可能正在与任意 HTTP 或 WebSocket 服务器通信。

幸运的是，每个玩家一次只能连接到一个 WebSocket 服务器。在开始或加入游戏时，查看 Docker 日志：

```
ws_1 | connection from ::ffff:172.18.0.3
```

在这种情况下，用户正在连接第一个 WebSocket 服务器 ws_1。在另一个终端中运行以下命令以列出活动的 Docker 容器：

```
docker container ls
```

注意 NAMES 和 PORTS 映射：

| 端口 | 名称 |
|---|---|
| 0.0.0.0:59961->8001/tcp, 0.0.0.0:59962->9229/tcp | nodequiz_ws_1 |
| 0.0.0.0:59956->8001/tcp, 0.0.0.0:59957->9229/tcp | nodequiz_ws_2 |
| 0.0.0.0:59958->8001/tcp, 0.0.0.0:59959->9229/tcp | nodequiz_ws_3 |
| 0.0.0.0:59952->8000/tcp, 0.0.0.0:59953->9229/tcp | nodequiz_web_1 |
| 0.0.0.0:59954->8000/tcp, 0.0.0.0:59955->9229/tcp | nodequiz_web_2 |
| 0.0.0.0:5432->5432/tcp | dbserver |
| | nodequiz_adminer_1 |
| 0.0.0.0:80->80/tcp, 0.0.0.0:8080->8080/tcp | nodequiz_reverse-proxy_1 |

在此示例中，nodequiz_ws_1 上公开了以下端口：

- localhost:59961 映射到运行在端口 8001 上的 ws_1 WebSocket 服务
- localhost:59962 映射到运行在端口 9229 上的 ws_1 WebSocket 服务器的调试器

在 Google Chrome 中打开 chrome://inspect/#devices，点击 **配置**，并将 localhost:59962 添加为目标。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_305_0.png)

几秒钟内应会出现指向远程目标的检查链接。点击它以打开 WebSocket 服务器的调试器。

接下来，考虑如何改进测验应用。例如：

- 将导入的问题限制在特定类别、难度或类型
- 创建管理屏幕以添加、编辑或删除问题
- 允许用户刷新页面但保持活动状态
- 显示哪些玩家已经回答
- 显示每个玩家在答案屏幕上做出了哪个选择
- 提供“重新开始游戏”功能，将所有当前玩家注册到新测验中
- 如果一个或多个 WebSocket 服务器失败，使游戏完全可恢复

### 总结

这个测验说明了如何使用 Node.js、少量第三方模块、原生 ES6 以及不到 60KB 的代码来开发可扩展的多服务器、多用户实时 Web 应用程序。诚然，在所有服务器和客户端之间协商消息很复杂，但这属于多人游戏的本质，而非 WebSocket 技术的问题。

在最后几章中，我们将介绍一些您可能会发现有用的流行 Node.js 开发和部署工具。

## 第 17 章：Node.js 工具和资源

我希望您现在有足够的信心编写自己的 Node.js 程序，并在必要时找到合适的包。运行时的成功有一个缺点：选择太多了！目前有 150 万个包可供选择，范围从完整的应用程序开发套件到简单的单功能模块。这可能导致选择困难症，而一旦您选定一个包，更好的选择必然会随之出现。

本章提供了一份流行且经过验证的 npm 包列表，可用于各种情况。它们可以帮助您快速入门，但请不要认为必须使用它们。只有您自己才能判断某个包是否对您的项目有用。

我还要重申本书中一贯的观点：仅使用绝对必要的第三方模块。利用框架、数据库驱动程序、图像优化器等多年开发和实际测试的成果是合理的。您可以自己编写较小的模块——例如字符串或日期操作函数。起初可能需要更长时间，但从长远来看应该能节省时间，因为无需搜索合适的包、管理更新、评估安全问题或切换到替代方案。

### 完美包甄选

以下网站提供了经过策划的 npm 包列表：

- github.com/sindresorhus/awesome-nodejs
- nodejs.libhunt.com

您可以从命令行搜索 npm 包。例如：

```
$ npm search mysql
```

| 名称 | 版本 | 描述 | 作者 | 日期 |
|---|---|---|---|---|
| mysql | 2020-01-23 | 2.18.1 | A node.js dri... | =felixge... | |
| knex | 2022-03-13 | 1.0.4 | A... | =tgriesser... | |
| sequelize | 2022-02-25 | 6.17.0 | Sequelize i... | =janaameier... | |
| mysql2 | 2021-11-14 | 2.3.3 | fast mysql driv... | =sidorares... | |
| sails-mysql | 2021-10-15 | 2.0.0 | MySQL adapter ... | =particlebanan... | |
| waterline | 2021-10-22 | 0.15.0 | An ORM for Node... | =particlebanan... | |
| egg-mysql | 2022-02-11 | 3.1.0 | MySQL plugin fo... | =jtyjty99999... | |
| tunnel-ssh | 2021-10-03 | 4.1.6 | Easy extendable ... | =agebrock | |
| @mysql/xdevapi | 2022-01-18 | 8.0.28 | MySQL... | =ltangvald... | |
| hapi-plugin-mysql | 2022-01-03 | 7.2.6 | Hapi plugin ... | =adrivanhoudt | |
| mysql-abstraction | 2022-02-22 | 5.1.4 | Abstraction la... | =rwky | |
| mysqlconnector | 2021-10-26 | 1.0.21 | MySQL connector | =pteyssendre | |
| anytv-node-mysql | 2022-01-19 | 1.0.0 | Our version... | =freedom_sherw... | |
| sql-template-strings | 2016-09-17 | 2.2.2 | ES6 tagged templ... | =felixfbecker | |
| @keyv/mysql | 2022-01-25 | 1.3.0 | MySQL/Mari... | =jaredwray... | |
| aws-xray-sdk-mysql | 2021-11-11 | 3.3.4 | AWS X-Ray Pact... | =aws-sdk-team... | |
| winston-mysql | 2021-09-22 | 1.1.1 | MySQL transp... | =charles-zh | |
| data-elevator-mysql | 2021-09-29 | 4.0.0 | Flexible util... | =kaasdude... | |

在线搜索引擎提供了更好的界面：

- npmjs.com：官方仓库
- npms：快速搜索，按质量对包进行排名
- snyk.io/advisor/：根据流行度、维护情况、安全问题和贡献者社区，以健康百分比对包进行排名





有工具可用于比较两个或多个软件包：

- npmcompare.com
- moiva.io

或者用于提取软件包信息的工具：

- anvaka.com：依赖可视化
- npm-stat.com：下载和使用统计

如果你在选择上感到困难，请选择一个：

- 受欢迎的
- 具有非限制性使用许可证的
- 获得最近和定期更新的
- 体积小的
- 依赖最少的
- 没有重大未解决问题的

下文讨论的大多数软件包都满足这些标准。

### 开发工具

以下软件包是辅助开发的工具，而非你 Node.js 项目的一部分。你通常会使用 `npm install <package> -g` 全局安装它们，或使用 `npm install <package> --save-dev` 将它们作为开发依赖项添加到项目文件夹中：

- nvm (Node Version Manager)：管理多个 Node.js 安装
- ESLint：查找并修复 JavaScript 代码问题
- TypeScript：为语言添加变量类型和其他功能，并编译为标准 JavaScript
- Rollup：一个 JavaScript 模块打包工具（教程在此）
- esbuild：一个用 Go 编写的快速模块打包工具
- PostCSS：CSS 转换器和优化器（教程在此）
- JSDoc：从 JavaScript 注释生成 API 文档
- small-static-server：一个微型静态文件 Web 服务器
- nodemon：当源文件更改时重启 Node.js 应用程序
- Browsersync：当客户端 HTML、CSS 或 JavaScript 更新时，浏览器实时重新加载

nodemon 在本书中已被广泛使用。在开发期间运行脚本时，请使用它代替 node，以便在脚本或其任何模块更改时重启应用程序：

```
nodemon index.js
```

Browsersync 实际上是 nodemon 的客户端版本，拥有几个超能力。以下命令启动一个可提供 HTML 文件和其他资源的 Web 服务器。如果任何 .js 文件更改，客户端脚本将动态重新加载：

```
browser-sync start --server --files "js/*.js"
```

最后，你需要一个良好的 Node.js 兼容编辑器，例如 VS Code、Atom 或 Sublime Text。大多数编辑器都提供用于 linting、调试和源代码管理的扩展。

### 测试

为应用程序的内部函数编写测试有助于确保更新稳健且不会破坏现有功能。Node.js 不提供内置测试运行器，但以下软件包很受欢迎：

- Testing Library
- Jest
- Mocha
- AVA
- uvu
- Tap

这些软件包之间的主要区别在于下载大小和语法。大多数允许你编写类似英语的断言，因此请选择你或你的团队喜欢的任何一个。

所有测试套件都提供单元测试功能，以验证给定已知输入时函数的结果。此示例使用 `uvu` 来测试 `Math.sqrt()` 方法：

```
import { test } from 'uvu';
import * as assert from 'uvu/assert';

test('Math.sqrt()', () => {
  assert.is( Math.sqrt(4), 2 );
  assert.is( Math.sqrt(144), 12 );
  assert.is( Math.sqrt(2), Math.SQRT2 );
});

test.run();
```

以下软件包提供无头浏览器自动化工具，用于集成测试——即通过以编程方式点击按钮和填写表单来测试应用程序中的路由，以观察预期结果：

- Puppeteer：Chrome 自动化
- Playwright：支持所有主流浏览器
- Cypress：带有远程测试的商业选项

### 日志记录

如果你超出了 `console.log()` 的范围，第三方日志模块提供更复杂的日志记录，包括消息级别、详细程度、排序、文件输出、性能分析、报告等。流行选项包括：

- cabin：Node.js、中间件和浏览器日志记录
- loglevel：浏览器控制台 API 的轻量级 Node.js 等效项
- signale：一个高度可配置的日志记录器
- pino：一个快速且流行的 Node.js 和中间件日志记录器
- winston：一个全面且可配置的日志记录器
- morgan：Express 中间件日志记录
- storyboard：一个可以输出到 Chrome DevTools 扩展的日志库
- tracer：简单的日志格式化

### 全栈框架

以下框架可用于创建完整的 Web 应用程序，通常允许在服务器、客户端或两者混合中进行渲染，具体取决于情况。它们可能提供 _水合_ 技术，其中初始内容在服务器上以 HTML 生成，然后客户端组件接管以实现完全交互性。

- Next.js：基于 React 组件
- Nuxt.js：基于 Vue 组件
- SvelteKit：基于 Svelte 组件
- Sails：Node.js 等效的 Ruby on Rails

### 服务器端框架

如果你希望完全控制客户端和服务器开发，以下框架主要处理 HTML 内容的服务器端渲染和/或 JSON 或任何其他格式的 Ajax 响应：

- Express：最早和最流行的框架之一
- Koa：由 Express 团队设计的现代框架
- Fastify：声称是最快的选项之一
- Hapi：专注于简单性、安全性和可扩展性
- NestJS：提供与 Angular 客户端框架类似的概念
- Adonis：Node.js 等效的 PHP Laravel
- Feathers：一个用于实时应用程序和 REST API 的轻量级框架
- restify：针对 REST Web 服务进行了优化

### 客户端框架中的 Node.js

在浏览器中运行的客户端 JavaScript（和 CSS）框架通常不需要 Node.js。但是，它们通常使用运行时来提供构建工具，以脚手架项目文件夹、打包模块、实现测试、运行开发服务器或在构建时优化资源。

### Web 发布、内容管理系统和博客

以下平台提供管理面板，内容编辑器可以在其中编写内容，当访问者访问网站时，这些内容会被拉取到网站模板主题中。这些实际上是 PHP 基础 WordPress 的 Node.js 替代方案。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_313_0.png)

#### 欢迎使用 Ghost

#### 你应该知道的几件事

- 1. Ghost 专为有雄心、专业的出版商设计，他们希望围绕内容积极建立业务。它最适合这类人群。
- 2. 整个平台可以修改和定制以满足你的需求。它非常强大，但确实需要一些代码知识。Ghost 不一定是初学者或只想要简单个人博客的人的好平台。
- 3. 你可以使用数百种集成来使用所有你喜欢的工具和应用程序，以加快工作流程、连接电子邮件列表、建立社区等等。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_313_1.png)

#### 幕后

Ghost 由一个名为 Ghost Foundation 的独立非营利组织制作。我们 100% 通过 Ghost(Pro) 服务的收入自给自足，我们赚取的每一分钱都会再投资于资助进一步的

- Ghost：商业托管服务也可在 ghost.org 上使用
- Hexo：更接近 SSG（参见下文“静态网站生成器”部分），但可以通过插件添加管理面板

### 无头内容管理系统

以下软件包提供编辑面板，并通过 API 提供内容。文章和其他数据可以被拉取到你的应用程序或静态网站生成器中，以输出到网页、应用、电子书、PDF 或其他位置：

- Strapi
- Keystone
- Apostrophe

#### 静态网站生成器

静态网站生成器（SSG）拉取内容——通常来自 Markdown 文件或无头 CMS——并在构建时将其放入模板中。结果是一个预渲染为 HTML 文件的完整网站，可以托管在任何 Web 服务器上，而无需语言运行时、数据库、安全或性能影响。你可能会看到这被称为 **Jamstack**，它最初意味着 JavaScript、API 和 Markup，但现在用于更广泛的语境：

- Eleventy：Markdown 转 HTML，支持许多模板引擎
- MetalSmith：一个简单的可插拔 SSG
- Gatsby：基于 React 组件
- VuePress：基于 Vue 组件
- Gridsome：基于 Vue 组件

#### 数据库驱动程序

**数据库驱动程序**——也称为 **连接器** 或 **客户端**——提供 API，允许你连接、查询和更新数据库数据。以下软件包是 _原生驱动程序_：它们支持单个系统，复制标准命令，并且通常获得数据库开发者的官方支持：

- mysql：用于 MySQL
- mysql2：一个更快的 MySQL 替代品
- mariadb：用于 MariaDB
- pg：用于 PostgreSQL
- mongodb：用于 MongoDB
- mssql：用于 Microsoft SQL Server





- oracledb: 用于 Oracle
- couchbase: 用于 Couchbase
- redis: 用于 Redis
- sqlite: 用于 SQLite
- sqlite3: SQLite 的异步替代方案
- sqlite-async: 基于 Promise 的 sqlite3 版本

对象关系映射（ORM）模块可以在代码和数据库之间提供一个抽象层，从而使开发更加轻松。你的代码不再直接运行命令，而是操作从数据库表示中保存和恢复的数据对象。这样可以在系统之间切换，但你还需要安装原生驱动程序，且完整的数据库功能集可能不可用。示例包括：

- mongoose: 用于 MongoDB
- sequelize: 用于 MySQL、MariaDB、PostgreSQL、SQLite、DB2 和 Microsoft SQL Server
- typeorm: 用于 MySQL、MariaDB、PostgreSQL、SQLite、Oracle 和 Microsoft SQL Server

数据库使用示例请参阅第 10 章。

### 模板引擎

大多数模板系统通过将值插入适当的块来生成 HTML。有些提供文件包含、循环和条件等编程结构来优化开发。常用选项包括：

- EJS
- Nunjucks
- Handlebars
- Pug

Pug 与其他模板引擎不同，它使用简洁的缩进样式文档，而不是 HTML 标签。例如，假设在以下 Pug 模板中将 title 值设置为“My Site”：

```
doctype html
html
  head
    title #{title}
  body
    h1 #{title}
    p#intro Welcome to my site.
```

生成的 HTML 如下：

```
<!DOCTYPE html>
<html>
<head>
<title>My Site</title>
</head>
<body>
<h1>My Site</h1>
<p id="intro">Welcome to my site</p>
</body>
</html>
```

你通常会在 Express 等服务器端框架中使用模板系统。本书第 5 章、第 6 章和第 15 章使用 EJS。例如，在 partials 中定义的页眉和页脚之间渲染一个 <h1> 标题：

```
<% - include('partials/_htmlhead'); -%>
<h1><%- title %></h1>
<% - include('partials/_htmlfoot'); -%>
```

### 命令行

使用 Node.js 创建命令行应用程序时，以下包可能很有用：

- commander: 解析命令行参数
- cliffy: 实现交互式 CLI
- chalk: 输出彩色控制台消息
- terminal-link: 输出可点击的超链接
- boxen: 输出框
- progress: 简单的进度条

### 文件系统

标准 Node.js 库提供了广泛的文件系统 API，用于创建、修改、读取和删除文件及目录。这些是相当低级别的函数，因此以下包提供了更简单的文件操作选项：

- fs-extra: 提供一系列文件系统方法
- globby: 文件名字符串（glob）匹配
- chokidar: 跨平台文件监视
- del 和 rimraf: 文件和目录删除

### 网络

以下包提供多种网络 API。

请注意，原生 HTTP Fetch API 版本已在 Node.js 18 中推出。随着开发人员和主机更新其安装，使用第三方模块的必要性应该会降低。

- node-fetch: HTTP Fetch
- axios: HTTP Fetch
- got: HTTP Fetch
- get-port: 获取可用的 TCP 端口
- ssh2: SSH 客户端和服务器方法

### WebSockets

WebSockets 在浏览器和服务器之间建立双向交互通信通道，从而允许实时更新和应用程序。以下包提供服务器端 API，可以与浏览器 WebSocket API 发送和接收消息：

- ws: 快速轻量级服务器
- socket.io: 功能齐全的客户端和服务器库

有关使用 ws 库的 WebSocket 示例，请参见第 11 章和第 16 章。

### 图像

Node.js 应用程序可以创建、检查和修改大多数流行格式（JPG、GIF、PNG 等）的图像。包通常提供调整大小、裁剪、翻转和旋转的选项，或应用锐化、模糊、灰度和不透明度等滤镜。常用选项包括：

- jimp: 缩放、翻转、滤镜和像素分析
- image-js: Node.js 和浏览器图像处理
- sharp: 快速图像转换
- imagemin: 图像压缩

以下示例使用 jimp 加载图像，将其转换为灰度，将宽度和高度减少 50%，并输出修改后的版本：

```
import Jimp from 'jimp';
Jimp.read('one.png').then(image => {
    image
    .greyscale()
    .scale(0.5)
    .write('one-bw-small.png');
});
```

### 电子邮件

![](img/d4731c5479f6bfd1ada49d65047b9e4c_318_0.png)

发送电子邮件最流行的 Node.js 包是 Nodemailer。以下代码通过 SMTP 发送一封电子邮件：

```javascript
const nodemailer = require('nodemailer');

const transport = nodemailer.createTransport({
  host: 'smtp.example.com',
  port: 587,
  secure: false,
  auth: {
    user: 'username',
    pass: 'password',
  },
});

await transport.sendMail({
  from: '"Sender" <me@sender.com>',
  to: 'you@recipient.com',
  subject: 'new email',
  text: 'Hello world!', // plain text body
  html: '<p>Hello world!</p>', // HTML body
});
```

另一种选择是 node-email，它为开源 Sendmail 应用程序提供了一个封装。这两种选择都适合发送临时电子邮件，例如用户注册或密码重置确认。

批量电子邮件消息（例如新闻通讯）最好使用专用服务（如 Mailgun、SendGrid、MailerSend 或 Mailchimp）来处理。这些服务通常提供自己的 Node.js API 来高效管理电子邮件传输。

最后，imap-simple 提供了一种连接并读取 IMAP 收件箱的方法，如果你需要提供自动电子邮件响应。

### 安全性和身份验证

Passport 是 Node.js 中最流行的 Express 兼容身份验证包之一。它支持 500 多种策略（插件），范围从基本的用户名和密码到无密码和单点登录 OAuth 选项，适用于 Google、GitHub、Facebook、Twitter 和 LinkedIn。

另一种选择是 grant，它支持 200 多个 OAuth 提供程序。

### 总结

Node.js 生态系统庞大且呈指数级增长。第三方包通常设计用于处理单一特定任务，因此你会发现每种情况都有一系列合适的选项。缺点如下：

- 很容易在评估包时花费时间和精力，从而感到不知所措并陷入选择困难。
- 你可能会越来越依赖第三方解决方案。你的开发生涯可能会沦为编写乏味的代码来将包粘合在一起。
- 你使用的第三方包越多，维护和更新这些软件所需的时间就越多。随着 API 的发展，你通常需要更新代码。

不存在完美的 Node.js 包，我重复我的座右铭并不感到抱歉：只使用绝对必要的第三方模块。把大部分时间花在编写代码上，而不是选择工具和资源！

希望你现在有几个简单的 Web 项目准备好向世界展示。下一章将深入探讨部署。

## 第 18 章：Node.js 应用程序部署

你最终会想要将你的 Node.js Web 应用发布到世界上。自 2009 年运行时发布以来，部署选项呈指数级增长。本章描述了生产托管的一般类型，并附有适当公司的链接，但服务和价格范围每天都在变化。

### 页面与应用程序

本书的许多读者都熟悉 PHP——世界上使用最广泛的 Web 编程语言。仅 WordPress 就运行了近一半的所有网站。PHP 应用程序由 .php 文件组成，这些文件通过 Apache 等服务器访问时由 PHP 运行时解释。然后将 HTML 或数据返回到用户的浏览器。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_322_0.png)

以下几点需要注意：

- 每次页面加载都是无状态的。它对应用程序状态一无所知，因此如果用户已登录，其状态必须在每次页面请求期间从令牌或数据库记录中检索。
- 更改 .php 文件会立即更新应用程序，因为代码在用户请求该资源时执行。
- 导致错误的 .php 文件不太可能在其他页面上引起问题。当然，该 .php 文件可能提供跨多个页面共享的函数，但服务器和应用程序的其他部分通常仍会保持活动。

Node.js Web 项目是一个处理 Web 请求的完整应用程序。它不一定需要 Apache 等服务器，并且在从 .js 文件加载代码后会持续运行。





![](img/d4731c5479f6bfd1ada49d65047b9e4c_323_0.png)

### 因此：

- 可以保留状态。如果需要，服务器应用程序可以为每个登录用户存储一个JavaScript对象。（我建议你编写无状态应用，但这并非强制要求！）
- 更改.js文件对正在运行的应用程序没有影响。只有在node进程停止并重新启动后，才会加载。
- 如果应用程序的任何部分导致崩溃，它将永久对所有人不可用！没有用户能够访问系统的任何部分，并且将丢失内存中保留的任何状态。

与PHP相比，Node.js模型有其优势和劣势，但将应用程序部署到生产服务器更具挑战性。

大多数廉价共享服务器主机支持PHP，因为可以通过将.php文件上传到服务器目录来运行它。提供Node.js的要少得多，因为你需要操作系统级访问权限来启动应用程序，而该应用程序在持续运行时可能会占用资源。

有些通过cPanel等系统提供Node.js功能，你可以在其中定义应用程序的启动命令和配置。然而，这些通常会施加诸如CPU限制或无法访问npm等限制。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_324_0.png)

### Node.js 应用程序准备

你的开发环境和部署环境将有所不同。作为最低要求，生产服务器应将NODE_ENV环境变量设置为production：

```
NODE_ENV=production
```

设置后，Express框架将禁用详细日志并启用模板缓存以提高性能。其他模块可能提供类似的优化，但请检查其README文件和文档。

在内部，你的应用程序可以检测NODE_ENV的值并禁用终端调试消息，或进行诸如记录到文件等其他更改。例如：

```
// running in development mode?
const DEVMODE = (process.env.NODE_ENV !== 'production');
if (DEVMODE) {
  console.log('application started in development mode');
} else {
  writeToLog('application started in production mode');
}
```

可能需要其他环境变量来定义应用程序配置或数据库连接。

最后，生产服务器通常应使用node运行时命令而不是nodemon或类似工具来启动应用程序。不应使用--inspect和--enable-source-maps等命令行选项。

### 专用服务器托管

在Node.js的早期，除了启动真实或虚拟Linux服务器之外几乎别无选择。它可能仍然是应用程序部署最常用的方法，并需要DevOps人员：

1. 配备适当的CPU、RAM和磁盘空间
2. 安装适当版本的Node.js运行时
3. 从存储库拉取应用程序
4. 使用npm安装所有项目和全局依赖项
5. 使用node app.js启动应用程序（视情况而定）

每次更新都会重复执行步骤3至5，尽管持续集成和/或持续部署解决方案可以自动化该过程。

许多主机提供虚拟服务器，包括[DigitalOcean Droplets]()、[Amazon EC2]()、[Google Compute Engine]()和[Azure虚拟机]()。

> **sudo不推荐**
>
> 避免使用sudo以管理员权限运行你的Node.js应用程序。该应用程序或其任何模块将拥有执行任何操作的权限——例如擦除操作系统文件。

### HTTP和HTTPS注意事项

第5章展示了如何在Express中配置SSL证书。这不建议在生产服务器上使用，因为应用程序必须使用sudo启动才能允许使用低于1000的HTTP端口（HTTP的80端口或HTTPS的443端口）。

更好的选择是在非标准端口（例如3000）上启动应用程序，然后使用反向代理（参见下面的“使用反向代理”部分）来转发传入流量。

本书中的示例在不安全的HTTP连接上启动开发服务器。这对于测试没问题，但在前端和后端代码中引用内部URL时必须小心。

一些开发人员为其开发服务器创建伪自签名证书，这使得引入不一致的HTTP/HTTPS URL变得更加困难。浏览器会抛出“证书无效”错误，但你可以选择忽略它。我不推荐这种做法：它过去曾让我吃过苦头！当浏览器遇到伪证书时，其行为通常会有所不同。例如，它们会禁用缓存，这可能导致生产服务器上出现奇怪的错误。

我建议你采取以下任一方法：

- 开发期间使用HTTP，但在引用可能在生产服务器上为HTTPS的内部URL时要小心。
- 使用mkcert生成真实且受本地信任的SSL证书。这些证书可以在你自己的开发电脑上使用，但你无法与其他团队成员共享（因此他们需要生成自己的证书）。

### 进程管理

Node.js应用程序在单个处理线程上运行。换句话说，你64核服务器CPU中的63个核心处于空闲状态。

你可以实现自己的集群代码在所有可用CPU核心上运行应用程序，但这可能比较困难（参见第12章以及Node.js文档）。更好的解决方案是使用进程管理器，它通过以下方式使你的生产应用程序更高效：

- 在不同CPU核心上运行多个实例
- 在实例崩溃时重启它

要使此方法有效，你的应用程序必须是无状态的。避免在变量或本地文件中存储可能在不同实例之间有所不同的应用程序或用户状态。

![](img/d4731c5479f6bfd1ada49d65047b9e4c_327_0.png)

PM2是Node.js进程管理的主要竞争者。全局安装后，你可以在所有可用CPU核心上以集群模式启动Node.js应用程序：

```
pm2 start app.js -i max
```

#### PM2端口冲突

PM2会神奇地管理端口。如果你的Express应用程序的十六个实例都在监听端口3000，PM2将确保它们不会冲突。发送到端口3000的单个请求会被转发到一个应用程序实例。下一个请求可能会转发到另一个实例。

请注意，如果使用npm脚本启动应用程序，PM2端口管理可能会失败。

可以使用pm2 status监控运行中的进程。

### 使用反向代理

反向代理将传入请求转发到你的Node.js Web应用程序。大多数Web服务器都可以配置为反向代理——包括NGINX。

这有几个优势：

- 可以在同一服务器上配置任意数量的域名和应用程序。
- 你的Node.js应用程序可以集群化并在不使用sudo的情况下启动。
- HTTPS的SSL证书可以由Web服务器管理。
- Web服务器可以配置为提供静态资源——例如客户端图像、CSS和JavaScript。这比将请求传递给Express更高效，因为大多数Web服务器都是多线程的。

位于/etc/nginx/sites-available/default的NGINX配置文件可以定义传入端口、设置SSL证书、查找静态文件，并在找不到静态文件时将请求解析到Node.js应用程序：

```
server {
    listen 80;
    listen 443 ssl;

    # live domain
    server_name myapp.com;

    # HTTPS certificates
    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    # static file?
    location / {
        root /home/node/myapp/static/;
        index index.html;
        try_files $uri $uri/ @nodejs;
    }

    # Node.js reverse proxy
    location @nodejs {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

NGINXConfig配置工具可以帮助创建适合你需求的设置。

### 静态网站托管（Jamstack）

如果你的应用程序主要使用客户端HTML、CSS和JavaScript，那么部署Node.js应用程序或使用任何服务器端运行时可能不是必需的。静态网站生成器（SSG）使用内容（通常是Markdown格式）和模板构建基于目录的HTML文件。有许多SSG，但Eleventy是更流行的Node.js选项之一。

生成的构建文件可以上传到任何Web服务器。这些页面提供：



- 性能出色：它们只是没有服务器端处理的文件
- 安全性强：没有数据库或运行时可供利用
- 可移植性：你可以在任何地方托管，无供应商锁定
- 最低成本部署：通常免费

这种更简单的 Web 开发方法在过去几年中变得越来越流行。Amazon S3 托管等设施已被 GitHub Pages、CloudFlare Pages、Heroku、Vercel 和 Netlify 等平台即服务（PaaS）主机所取代。

一些服务提供简单的命令行部署工具，而另一些则要求你将分支推送到 Git 仓库。

### 使用 Node.js 构建 PHP 驱动的静态网站

我经常为较小的网站使用 Node.js 静态站点生成器（SSG）。这些网站有时需要基本的服务器端功能，例如转发旧 URL 或解析联系表单。与其部署 Node.js 服务器，不如输出几个 .php 文件，以便网站可以部署到任何 PHP 主机。

### 无服务器/Lambda 函数

如果你的应用需要更全面的服务器端处理（例如数据库存储），可以考虑使用无服务器函数。尽管名为“无服务器”，但无服务器函数仍在服务器上运行，只是你无需管理操作系统、运行时，甚至无需使用 Express 等框架。

无服务器函数通常在网络端点上响应。例如，发布到 https://myapp.com/store-contact/ 的数据会将 HTTP 请求传递给 store-contact.js 中定义的函数，该函数存储信息并返回结果。以下位于 functions/hello.js 的 Netlify 无服务器函数在请求 /hello/ 端点时返回一条消息：

```
exports.handler = async (event, context) => {
  return {
    statusCode: 200,
    body: 'Hello World'
  }
}
};
};
```

因此，你可以选择将单体 Web 应用编写为一系列小型无状态函数。这些函数按需启动，但在繁忙的服务器上通常保持活跃，并可根据流量增长进行扩展。如果无服务器函数失败，它会在下一次请求时重新启动，通常不会影响或与其他函数冲突。

大多数云主机都提供 Node.js 无服务器函数，包括 AWS、Azure、Google、Cloudflare、Heroku、Vercel 和 Netlify。

### 无处不在的 AWS

许多无服务器主机（包括 Netlify 和 Vercel）将无服务器函数部署到 AWS Lambda，但提供更简单或更好的开发者体验。

无服务器函数适用于许多应用程序。它们可以简化 DevOps 并降低小型服务的成本，但也有缺点：

- **使用限制**：并非所有 npm 包都可用，尤其是当它们依赖其他操作系统实用程序时。
- **启动延迟**：初始化函数时，首个请求可能需要一些时间。
- **关闭超时**：函数可能有处理限制，因此 WebSocket 服务器等长时间运行的活动可能不可行。
- **供应商锁定**：你必须遵守主机的 API、规则和更新。切换到另一项服务可能很困难。
- **成本难以预估**：无服务器函数通常按计算时间定价。你可能听说过开发者部署了一个非终止递归函数，导致天文数字般的账单。

### 容器托管

随着 Node.js 服务日益流行，你可能需要更强大的托管。第 12 章中的多人测验使用 Docker 容器启动多个负载均衡的 HTTP 和 WebSocket 应用程序实例。同样的概念可以应用于生产服务器。Kubernetes 和 Docker Swarm 等解决方案可以在世界各地任何数量的服务器和任何数量的位置上启动、管理、更新和重新启动容器。

到那时，你需要一个专门的 DevOps 团队来管理每年花费数百万美元的部署。这不太可能成为问题：如果你的应用成功，风险投资家会源源不断地给你钱，而 Google/Microsoft/Apple/Facebook 正在虎视眈眈，寻求潜在收购。

### 总结

Node.js 托管选择多种多样，拥有庞大的生态系统，价格从免费到昂贵不等。就我个人而言，我喜欢编写与服务无关且可以在任何地方托管的应用，但近年来这变得更加具有挑战性。我们已经到了一个奇怪的地步，在编写任何代码之前，你可能应该先选择主机。我们有众多托管解决方案，但许多公司仍然选择 AWS，因为……许多公司选择 AWS！

无论你选择哪种托管方式，编写无状态 Web 应用都不会出错。我可能之前提过几次了……

## 第 19 章：尾声

恭喜！你已经走完了 Node.js 旅程的起步阶段。你学到了很多，我希望这门课程能帮助你启动开发，同时避免一些陷阱。

我们涵盖了许多主题，从命令行工具、调试、Web 应用程序和模块，一直到实时、数据库驱动的多人游戏。没有人能在第一次阅读时完全掌握每个主题，但知道解决方案存在就是胜利的一半。

我希望你享受 Node.js 开发。它有很多优点，例如：

- 学习基础知识并提高生产力很快。
- Node.js 揭示了你在其他运行时中可能从未遇到过的可能性。
- 它允许 Web 开发者利用其客户端 JavaScript 技能来创建有用的库、框架、命令行工具，甚至桌面应用程序。
- Node.js 编程可以很有趣。

### Node.js 适合你吗？

Node.js 在短短几年内从一个小众引擎发展成为不可或缺的开发者运行时。即使是使用其他语言的人，通常也会安装 Node.js，因为它提供了一系列你在其他地方未必能找到的工具。

原因：JavaScript。Web 开发已成为平台化应用程序的主要载体，因此很难避免基于浏览器的编码。在前端和后端使用同一种语言可以降低认知开销。Node.js 不会让你一夜之间成为全栈开发人员，但上下文切换更少，你可以避免使用错误的引号字符、忘记分号或调用错误方法等简单错误。

当然，Node.js 并非没有批评：

- 1. 有些程序员讨厌 JavaScript。

没有完美的语言，但 JavaScript 是在十天内开发出来的，其发明者 Brendan Eich 不太可能曾考虑过它会被用于全规模企业级应用程序。ES6 和 TypeScript 等 JavaScript 编译器中的类型已经解决了一些问题。

就我个人而言，我喜欢 JavaScript——包括它的所有缺陷。抱怨最厉害的人通常是在将其与他们最喜欢的语言进行比较，并且被 JavaScript 的怪癖（例如原型继承）所困扰。如果它不合你的口味，要么坚持下去，要么考虑众多服务器端替代方案之一。

- 2. npm 很笨拙。

npm 对 Node.js 的成功功不可没。安装、更新和删除 150 万个包中的任何一个都很容易。可以理解的是，并非每个包都很好，有些甚至非常危险——夹带恶意软件和加密挖矿代码。npm 已解决了许多问题，但其他问题仍会出现。

你的 node_modules 目录也会增长到许多兆字节，尽管最近进行了优化，npm 仍可能在不同项目中递归下载相同的包。长期来看，包维护可能变得越来越繁琐。

请记住，npm 只是一个工具。只安装你需要的包，就可以最大限度地减少第三方代码的影响。

- 3. CommonJS 与 ES6 模块的混乱。

Node.js 正在向 ES6 模块迁移，但这个过程很痛苦，一些旧版包可能永远不支持它。不过，情况正在改善，编写本书时我遇到的问题很少，这让我感到惊喜。

- 4. 异步编程是一项挑战。

你在其他语言中不一定会遇到异步编程，而且很容易犯导致应用程序不稳定的错误。我专门用第 9 章的全部篇幅来讨论这个话题，因为它在 Node.js 程序中非常重要。

对于初学者 JavaScript 程序员来说，理解回调可能很棘手，但在客户端或服务器上都无法避免事件处理。Promises 和 async/await 有所帮助，尽管我最初很难理解这些概念。

话虽如此，异步编程使实时 Web 应用程序成为可能。即时更新的仪表板、实时聊天和多人游戏在 Node.js 中要容易得多。

- 1. Node.js 不如 runtimeX 好/快/流行/稳定/安全。

总会有替代方案在应用程序编程的某些方面做得更好。但在大多数方面，Node.js 对于 Web 应用程序和命令行实用程序开发来说已经足够好了。

> 引用 C++ 设计者 Bjarne Stroustrup 的话：“世界上只有两种语言：人们抱怨的语言和没人使用的语言。”

### Deno 更好吗？

Ryan Dahl 于 2020 年发布了 Deno，它解决了他对 Node.js 的许多遗憾。Deno 提供：

- 更好的安全性。当应用程序需要访问环境变量、文件系统、网络和其他资源时，必须获得特定权限。




- 原生 TypeScript 支持。你可以使用 JavaScript 或 TypeScript 编写应用程序，无需额外的第三方编译器。

- 仅支持 ES6 模块。模块从 URL 加载：没有 npm 等价物，且包可以被缓存，因此在系统中所有项目中只有一个实例。

- 内置工具。Deno 运行时提供 linting、格式化、测试、基准测试、打包、文档生成、任务运行等更多功能。

- 复制的浏览器 API。window、addEventListener、Fetch 和 web workers 等功能在 Deno 中均可用。

- 复制的 Node.js API。在 Node.js 兼容模式下运行时，Deno 支持 fs、events、http、os、process、stream、url、util 和 CommonJS 等功能。

Deno 是一个不错的选择，但它还很新，且在速度、流行度和支持方面都不如 Node.js。也许十年后我们都会使用 Deno，而 Node.js 将被封入史册。但现在下结论还为时过早。在 Deno 中编写一些小型实用程序或示例应用程序没有坏处……但当很难找到拥有几个月以上经验的程序员时，你是否应该将其用于长期的、关键任务型应用程序呢？

Deno 与 Node.js 足够相似，在运行时之间切换很容易。今天学习 Node.js，明天再考虑 Deno。

### 感谢阅读！

希望你喜欢这本书，并准备好开始编程生涯的下一个阶段。查看本课程最终视频中的一些技巧。

如果有任何反馈或建议，请直接在 Twitter 上联系我 @craigbuckler，或将你的消息发送到 SitePoint。

祝好运！

## 附录：测验答案

以下是测验的答案。

### 第 1 章

- 1. d.
- 2. d. 除了某些表面的语法相似之外，JavaScript 与 Java 之间没有任何技术关系！
- 3. b. TypeScript 可以编译为 JavaScript，但它是 JavaScript 语法的超集，因此本身不是 JavaScript！
- 4. c.
- 5. a.

### 第 2 章

- 1. d.
- 2. b.
- 3. a.

### 第 3 章

- 1. c.
- 2. d. ... 虽然 c. 有点极端！
- 3. b.
- 4. a.
- 5. d. 如果你知道 Docker 不是必需的，虽然它可以让 Node.js 部署更容易，则加分！

### 第 4 章

- 1. d.
- 2. d.
- 3. b.
- 4. a.
- 5. 嗯，我选 c。这很主观，但我不相信任何声称从不使用 `console.log()` 的开发者！它不总是最佳选择，而且很容易陷入冗长的控制台日志调试中，但找出 bug 的原因比你用来定位的技术更重要。

### 第 5 章

- 1. d.
- 2. c.
- 3. a.
- 4. c.
- 5. b.

### 第 6 章

- 1. b.
- 2. a. 但如果你定义了解析中间件函数，d. *也可能*是正确的！
- 3. d.

### 第 7 章

- 1. d.
- 2. b.
- 3. b.
- 4. c.
- 5. d. 如果你意识到 a. 和 b. 在较旧版本的 npm 中会列出所有依赖项，则加分！
- 6. a.

### 第 8 章

- 1. a.
- 2. c.
- 3. a.
- 4. b.
- 5. d.

### 第 9 章

- 1. c.
- 2. d.
- 3. a.
- 4. a.
- 5. d.

### 第 10 章

- 1. b.
- 2. d.
- 3. d.
- 4. a.
- 5. d.

### 第 11 章

- 1. d.
- 2. a.
- 3. d.
- 4. b.
- 5. b.

### 第 12 章

- 1. b.
- 2. d.
- 3. d.
- 4. a.
- 5. b.
