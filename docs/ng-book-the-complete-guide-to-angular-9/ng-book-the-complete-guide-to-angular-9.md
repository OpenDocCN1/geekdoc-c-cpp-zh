# Ng-Book：Angular 9 完整指南






![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_0_0.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_0_1.png)


![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_1_0.png)

我们要感谢本书的贡献者，包括：

- Frode Fikke 负责技术编辑
- Nic Raboy 和 Burke Holland 为 NativeScript 章节做出了贡献
- Travas Nolte 为多个章节做出了工作贡献
- Daniel Rauf 对 RxJS、Redux 和 Routing 进行了编辑
## 加入我们的 Discord 聊天

加入我们在 Discord 上的社区聊天¹。

## 为新内容投票 (新！)

我们不断更新本书，撰写新的博客文章，并制作新材料。你现在可以在此²为新内容投票。

## 通过 Twitter 接收更新通知

如果你想在 Twitter 上接收本书更新通知，请关注 @fullstackio³

## 错误报告

如果你想报告任何错误、笔误或建议，请发送电子邮件至：us@fullstack.io⁴。

## 我们很乐意听到您的反馈！

你喜欢这本书吗？你觉得它有帮助吗？我们很乐意将你的照片添加到网站上的推荐名单中！请发送电子邮件至：us@fullstack.io⁵。

https://www.newline.co/discord/ng-book
https://fullstackio.canny.io/ng-book
https://twitter.com/fullstackio
mailto://fullstack.io?Subject=ng-book%20%20%20feedback
mailto://fullstack.io?Subject=ng-book%20%20%20testimonial

## 成为技术贡献者 - 终身免费更新

如果我们合并了你提交的拉取请求，你将在 Discord 上获得“Contributor”徽章，并在书中获得“Technical Contributor Credit”。贡献者可获得终身免费更新。

如果你想成为 ng-book 的贡献者，请加入 Discord 频道⁶ 并向我（Nate, @eigenjoy）请求访问 Git 仓库的权限。

## 特别感谢我们的技术贡献者

- Frode Fikke 为技术编辑
- Nic Raboy 和 Burke Holland 为其对 NativeScript 章节的贡献
- Travis Nolte 为其在许多章节中的工作
- Daniel Rauf 为其对 RxJS、Redux 和 Routing 的编辑
- Robbie Smith 为其对 RxJS 的编辑

## 如何阅读本书

本书旨在成为学习 Angular 最有用的单一资源。当你读完本书时，你（和你的团队）将拥有构建可靠、强大的 Angular 应用所需的一切。

Angular 是一个功能丰富的框架，但这也意味着理解其所有部分可能比较棘手。在本书中，我们将从安装工具、编写组件、使用表单、页面间路由到调用 API，一一讲解。

但在深入之前，我想给你一些指导，以便你能从本书中获得最大收获。简而言之，我想告诉你：

- 如何处理代码示例以及
- 如果出错如何获得帮助

### 运行代码示例

本书附带一套可运行的代码示例库。代码可从你下载本书的同一位置下载。

我们使用 npm* 程序来运行本书中的每个示例。这意味着你可以输入以下命令来运行任何示例：

```
npm install
npm start
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_22_0.png)

如果你不熟悉 npm，我们在第一章的“入门指南”部分介绍了如何安装它。

运行 `npm start` 后，你会在屏幕上看到一些输出，告诉你打开哪个 URL 来查看你的应用。

如果你对如何运行某个特定示例应用不清楚，请查看该项目目录中的 **README.md**。每个示例项目都包含一个 `README.md`，它将为你提供运行每个应用所需的说明。

### Angular CLI

除少数例外情况外，本书中的每个项目都是基于 Angular CLI* 构建的。除非另有说明，否则你可以在每个项目中使用 `ng` 命令。

例如，要运行示例，可以运行 `ng serve`（这通常是在你输入 `npm start` 时运行的内容）。对于大多数项目，你可以使用 `ng build` 将其编译为 JavaScript（我们将在第一章中详细讨论这一点）。你还可以使用 `ng e2e` 运行端到端测试，等等。

不深入细节，Angular CLI 基于 Webpack，这是一个帮助处理和打包我们各种 TypeScript、JavaScript、CSS、HTML 和图像文件的工具。**Angular CLI 不是使用 Angular 的必要条件**。它只是围绕 Webpack（以及一些其他工具）的一个包装器，使入门变得容易。

### 代码块与上下文

本书中几乎每个代码块都摘录自一个 **可运行的代码示例**，你可以在示例代码中找到它。例如，这里是从第一章摘录的一个代码块：

```
code/first-app/angular-hello-world/src/app/app.component.ts
----------------------------------------------------------
8 export class AppComponent {
9   title = 'angular-hello-world';
10 }
----------------------------------------------------------
```

请注意，此代码块的标题说明了包含此代码的文件路径：`code/first-app/angular-hello-world/src/app/app.component.ts`。

*https://github.com/angular/angular-cli

如果你觉得代码示例缺乏上下文，请使用你喜欢的文本编辑器打开完整的代码文件。本书的编写**期望**你也会在阅读手稿的同时查看**示例代码**。

例如，我们经常需要 *导入* 库才能让代码运行。在本书的早期章节中，我们展示了这些 *导入* 语句，因为不清楚库来自哪里。然而，本书的后期章节更加高级，侧重于 *关键概念*，而不是重复书中前面章节已介绍的样板代码。如果你在任何地方对上下文不清楚，请打开磁盘上的代码示例。

### 代码块编号

在本书中，我们有时会分步构建一个更大的示例。如果你看到一个带有数字后缀的文件被加载，那通常意味着我们正在构建更大的东西。

例如，在依赖注入章节中，你可能会看到文件名为 `price.service.1.ts` 的代码块。当你看到 `.N.ts` 语法时，这意味着我们正在构建最终文件，该文件将**不**带有数字。因此，在这种情况下，最终版本将是 `price.service.ts`。我们这样做是为了 a) 我们可以单元测试中间代码，以及 b) 你可以在特定阶段看到整个文件的上下文。

### 关于版本说明

如你所知，本书中涵盖的 Angular 是早期名为“AngularJS”的框架的后代。这有时会令人困惑，尤其是在阅读补充博客或文档时。

官方品牌指南指出，“AngularJS”是专用于 AngularJS 1.x 的术语，即“Angular”的早期版本。

由于新版本的 Angular 使用 TypeScript（而不是 JavaScript）作为主要语言，“JS”被删除了，只剩下 *Angular*。长期以来，区分两者的唯一一致方式是人们将 *新* Angular 称为 *Angular 2*。

然而，Angular 团队在 2017 年切换到语义化版本控制，每 6 个月计划进行一次主要版本升级。与其称下一个版本为 Angular 4、Angular 5 等等，数字也被删除了，它只是 Angular。

在本书中，当我们提到 Angular 时，我们只会说 Angular，有时也会说 Angular X，以避免混淆。当我们谈论“旧式 JavaScript Angular”时，我们会使用 AngularJS 或 AngularJS 1.x 这个术语。

## 获取帮助

虽然我们已尽力做到清晰、精确和准确，但你在编写代码时可能会遇到问题。

一般来说，有三种类型的问题：

- 书中的“错误”（例如，我们描述某事的方式是错误的）
- 我们代码中的“错误”
- 你代码中的“错误”

在为你的自定义应用程序寻求帮助时，你的第一道防线应该是加入我们的社区聊天室。我们（作者）通常在那里，但有数百名其他读者在那里，他们可能比我们更快地帮助你。

如果你发现我们描述某事的方式不准确，或者你觉得某个概念不清楚，请在 Discord 上联系！我们希望确保本书既准确又清晰。

同样，如果你在我们的代码中发现了错误，我们当然希望通过 Discord 或电子邮件听到你的反馈。

如果你在让自己的应用程序运行起来时遇到困难（而且它不是我们的示例代码），这种情况对我们来说有点难处理，但请加入 Discord，大家很乐意帮助诊断。

如果你仍然卡住了，我们仍然很乐意听到你的反馈，以下是一些获得清晰、及时响应的技巧。

https://newline.co/discord/ng-book





## 给我们发邮件

如果你在给我们发邮件寻求技术帮助，这里是我们想了解的内容：

- 你指的是本书的*哪个修订版*？
- 你使用什么操作系统？（例如：*Mac OS X 10.8, Windows 95*）
- 你正在学习哪一章和哪个示例项目？
- 你试图完成什么？
- 你已经尝试过什么 10？
- 你期望什么输出？
- 实际发生了什么？（*包括相关的日志输出。*）

获取技术支持的*绝对最佳方式*是向我们发送一个简短的、自包含的问题示例。

但无论如何，请发邮件至 us@fullstack.io 11。我们期待您的来信。

## 章节概览

在深入之前，我想让你对本书的其余部分以及书中内容有个大致了解。

前几章提供了你上手 Angular 所需的*基础*。你将创建第一个应用，使用*内置组件*，并开始创建自己的组件。

接下来，我们将进入中级概念，例如使用*表单*、使用*API*、路由到不同页面，以及使用*依赖注入*来组织我们的代码。

之后，我们将进入更多*高级概念*。我们花了大量篇幅讨论数据架构。在客户端/服务器应用程序中管理状态很困难，我们深入探讨了两种流行方法：使用*RxJS Observables*和使用*Redux*。在这些章节中，我们将展示如何以两种不同的方式构建同一个应用，以便你

10 http://mattgemmell.com/what-have-you-tried/

11 mailto:us@fullstack.io

可以进行对比和评估，找出最适合你和你团队的方案。

之后，我们将讨论如何使用 Angular 最强大的功能编写复杂的高级组件。然后我们将讨论如何为我们的应用编写测试，以及如何将我们的 Angular 1 应用升级到 Angular。最后，我们以一章关于使用 Angular 和 NativeScript 编写原生移动应用的内容收尾。

通过使用本书，你将学习如何比花几个小时解析过时的博客文章更快地构建真实的 Angular 应用。

所以，系好安全带——你即将成为 Angular 专家，并在过程中享受很多乐趣。让我们开始吧！

- Nate (@eigenjoy12)

# 编写你的第一个 Angular Web 应用程序

## 简单的 Reddit 克隆

在本章中，我们将构建一个允许用户发布文章（带有标题和 URL）然后对帖子进行投票的应用程序。

你可以将这个应用视为类似 Reddit 13 或 Product Hunt 14 网站的雏形。

在这个简单的应用中，我们将涵盖 Angular 的大部分核心内容，包括：

- 构建自定义组件
- 接收来自表单的用户输入
- 将对象列表渲染到视图中
- 拦截用户点击并作出响应
- 将我们的应用部署到服务器

读完本章时，你将知道如何从空文件夹开始，构建一个基本的 Angular 应用程序，并将其部署到生产环境。学完本章后，你将很好地掌握 Angular 应用程序的构建方式，并为构建自己的 Angular 应用打下坚实基础。

以下是我们的应用完成后的样子截图：

13 http://reddit.com

14 http://producthunt.com

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_29_0.png)

## 已完成的应用程序

首先，用户将提交一个新链接，提交后用户将能够对每篇文章进行点赞或点踩。每个链接都会有一个分数，我们可以对我们觉得有用的链接进行投票。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_30_0.png)

## 带有新文章的应用程序

在本项目中，以及在整本书中，我们将使用 TypeScript。TypeScript 是 JavaScript ES6 的超集，添加了类型。我们不会在本章深入讨论 TypeScript，但我们将在下一章更深入地介绍 TypeScript。

如果你对一些新语法感到困难，请不要担心。如果你熟悉 ES5（“普通”JavaScript）/ ES6（ES2015），你应该能够跟上，我们稍后会再谈 TypeScript。

## 开始使用

## Node.js 和 npm

要开始使用 Angular，你需要安装 Node.js。有几种不同的方法可以安装 Node.js，因此请参阅 Node.js 网站获取详细信息。

**确保你安装的是 Node 12.2.0 或更高版本。**

> 如果你使用 Mac，最好的办法是直接从 Node.js 网站安装 Node.js，而不是通过其他包管理器（如 Homebrew）。通过 Homebrew 安装 Node.js 已知会导致一些问题。

Node 包管理器（npm 简写）作为 Node.js 的一部分安装。要检查 npm 是否作为我们开发环境的一部分可用，我们可以打开终端窗口并输入：

```
$ npm -v
```

如果没有打印出版本号并且你收到错误，请确保下载包含 npm 的 Node.js 安装程序。

你的 npm 版本应该是 6.9.0 或更高。

## TypeScript

一旦你设置好 Node.js，下一步是安装 TypeScript。确保你安装的版本至少是 3.7.4 或更高。要安装它，请运行以下 npm 命令：

```
$ npm install -g typescript
```

https://nodejs.org/download/

> > 我必须使用 TypeScript 吗？不，你不*必须*使用 TypeScript 来使用 Angular，但你可能应该使用。Angular 确实有一个 ES5 API，但 Angular 是用 TypeScript 编写的，通常大家都在使用它。我们将在本书中使用 TypeScript，因为它很棒，并且使使用 Angular 变得更容易。话虽如此，它并非严格要求。

## 浏览器

我们强烈建议使用 Google Chrome Web Browser™ 来开发 Angular 应用。我们将在整本书中使用 Chrome 开发者工具包。为了跟上我们的开发和调试，我们建议你现在下载它。

## Windows 用户的特别说明

在整本书中，我们将在终端中使用 Unix/Mac 命令。这些命令中的大多数，如 `ls` 和 `cd`，都是跨平台的。但是，有时这些命令是 Unix/Mac 特定的，或包含 Unix/Mac 特定的标志（如 `ls -lp`）。

因此，请注意，你可能需要偶尔为你的 shell 确定 Unix/Mac 命令的等效命令。幸运的是，我们在终端中做的工作量很小，你不会经常遇到这个问题。

> > Windows 用户应注意，我们的终端示例使用 Unix/Mac 命令。

## Angular CLI

Angular 提供了一个实用程序，允许用户从命令行创建和管理项目。它自动化了创建项目、添加新控制器等任务。使用 Angular CLI 通常是个好主意，因为它将帮助在我们的应用程序中创建和维护常见模式。

要安装 Angular CLI，请运行以下命令：

26 https://www.google.com/chrome/

```
$ npm install -g @angular/cli
```

安装后，你将能够从命令行使用 ng 命令运行它。当你这样做时，你会看到大量输出，可以安全地忽略。

如果你对 Angular CLI 能做的所有事情感到好奇，请尝试此命令：

```
$ ng help
```

不要担心理解所有选项 - 我们将在本章中介绍重要的选项。

既然我们已经安装了 Angular CLI 及其依赖项，让我们使用这个工具来创建我们的第一个应用程序。

## 示例项目

打开终端并运行 ng new 命令从头开始创建一个新项目：

```
$ ng new angular-hello-world
```

运行它后，你可能会被问及一些关于配置偏好的问题。

例如，如果被问及是否要添加 Angular 路由，在此示例中说 No，但你可能会想在更大的项目中使用它

当被问及你想使用什么 CSS 框架时，我们目前将只使用 CSS。

回答问题后，你将看到（大约）以下输出：

```
1 CREATE angular-hello-world/README.md (1034 bytes)
2 CREATE angular-hello-world/angular.json (3504 bytes)
3 CREATE angular-hello-world/package.json (1323 bytes)
4 CREATE angular-hello-world/tsconfig.json (384 bytes)
5 CREATE angular-hello-world/tslint.json (2805 bytes)
6 CREATE angular-hello-world/.editorconfig (245 bytes)
7 CREATE angular-hello-world/.gitignore (503 bytes)
8 CREATE angular-hello-world/src/environments/environment.prod.ts (51 bytes)
9 CREATE angular-hello-world/src/environments/environment.ts (631 bytes)
10 CREATE angular-hello-world/src/favicon.ico (5430 bytes)
11 CREATE angular-hello-world/src/index.html (304 bytes)
12 CREATE angular-hello-world/src/main.ts (370 bytes)
13 CREATE angular-hello-world/src/polyfills.ts (3194 bytes)
14 CREATE angular-hello-world/src/test.ts (642 bytes)
15 CREATE angular-hello-world/src/assets/.gitkeep (0 bytes)
16 CREATE angular-hello-world/src/styles.css (80 bytes)
17 CREATE angular-hello-world/src/browserslist (375 bytes)
18 CREATE angular-hello-world/src/karma.conf.js (964 bytes)
19 CREATE angular-hello-world/src/tsconfig.app.json (194 bytes)
20 CREATE angular-hello-world/src/tsconfig.spec.json (282 bytes)
21 CREATE angular-hello-world/src/tslint.json (314 bytes)
22 CREATE angular-hello-world/src/app/app.module.ts (314 bytes)
23 CREATE angular-hello-world/src/app/app.component.css (0 bytes)
24 CREATE angular-hello-world/src/app/app.component.html (1141 bytes)
25 CREATE angular-hello-world/src/app/app.component.spec.ts (996 bytes)
26 CREATE angular-hello-world/src/app/app.component.ts (297 bytes)
27 CREATE angular-hello-world/e2e/protractor.conf.js (752 bytes)
28 CREATE angular-hello-world/e2e/src/app.e2e-spec.ts (299 bytes)
29 CREATE angular-hello-world/e2e/src/po.e2e.ts (268 bytes)
30 CREATE angular-hello-world/e2e/tsconfig.e2e.json (213 bytes)
31 ...
32     added 1146 packages in 105.319s
33     Successfully initialized git.
```

这将运行一段时间，同时它正在安装 npm 依赖项。完成后，我们将看到一条成功消息。

> 你的项目生成的确切文件可能会因安装的 @angular/cli 版本而略有不同。

生成了很多文件！暂时不必担心理解所有文件。




在本书中，我们将逐一介绍每个含义及其用途。

如果你在运行 OSX 或 Linux，可能会在输出中看到这一行：

```
: Could not start watchman; falling back to NodeWatcher for file system events.
```

这意味着我们没有安装名为 **watchman** 的工具。当 Angular CLI 需要监视文件系统中的文件更改时，此工具会提供帮助。如果你在运行 OSX，建议使用 Homebrew 通过以下命令安装它：

```
: $ brew install watchman
```

如果你在 OSX 上运行 brew 时出错，这可能意味着你尚未安装 Homebrew。请参阅页面 http://brew.sh/ 了解如何安装它，然后重试。

如果你在 Linux 上，可以参考页面 https://ember-cli.com/user-guide/#watchman 了解如何安装 watchman 的更多信息。

如果你使用的是 Windows，则不需要安装任何内容，Angular CLI 将使用原生 Node.js 监视器。

让我们进入 `angular-hello-world` 目录（由 `ng` 命令为我们创建），查看已创建的内容：

```
$ cd angular-hello-world
$ ls
..
|-- README.md       // a useful README
|-- angular.json    // angular-cli configuration file
|-- e2e/            // end-to-end tests
|-- node_modules/   // installed dependencies
|-- package-lock.json // npm dependencies lockfile
|-- package.json    // npm configuration
|-- src/            // our application's code
|-- tsconfig.json   // typescript config
`-- tslint.json     // linting config

3 directories, 6 files
```

下面我们将展示 tree 命令的用法。tree 命令完全是可选的。但如果你在 OSX 上，可以通过 `brew install tree` 安装它。

目前，我们感兴趣的文件夹是 src，我们将把自定义应用程序代码放在那里。让我们看看那里创建了什么：

```
$ cd src
$ tree -F
.
|-- app/
|   |-- app.component.css
|   |-- app.component.html
|   |-- app.component.spec.ts
|   |-- app.component.ts
|   `-- app.module.ts
|-- assets/
|-- browserslist
|-- environments/
|   |-- environment.prod.ts
|   `-- environment.ts
|-- favicon.ico
|-- index.html
|-- karma.conf.js
|-- main.ts
`-- polyfills.ts
|-- styles.css
|-- test.ts
|-- tsconfig.app.json
|-- tsconfig.spec.json
`-- tslint.json

3 directories, 18 files
```

使用你喜欢的文本编辑器，打开 index.html。你应该会看到以下代码：

```
code/first-app/angular-hello-world/src/index.html

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>AngularHelloWorld</title>
  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

让我们稍微拆解一下：

```
code/first-app/angular-hello-world/src/index.html

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>AngularHelloWorld</title>
  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
```

如果你熟悉编写 HTML 文件，这第一部分很简单，我们正在声明 HTML 文档的核心结构以及一些元数据，例如页面字符集、标题和 base href。

如果我们继续查看模板主体，会看到以下内容：

```
code/first-app/angular-hello-world/src/index.html
10 </head>
11 <body>
12 <app-root></app-root>
13 </body>
14 </html>
```

app-root 标签是我们的应用程序将被渲染的位置。

但是 app-root 标签是什么，它来自哪里？app-root 是由我们的 Angular 应用程序定义的一个组件。在 Angular 中，我们可以定义自己的 HTML 标签并赋予它们自定义功能。app-root 标签将是我们应用程序在页面上的“入口点”。

让我们尝试原样运行此应用程序，然后深入了解此组件是如何定义的。

## 运行应用程序

在做任何更改之前，让我们将生成的应用程序加载到浏览器中。Angular CLI 有一个内置的 HTTP 服务器，我们可以使用它来运行应用程序。

要使用它，请返回终端，并切换到我们应用程序的根目录。

```
$ cd angular-hello-world
$ ng serve
** NG Live Development Server is running on http://localhost:4200. **
// ...
// a bunch of other messages
// ...
Compiled successfully.
```

我们的应用程序现在正在 localhost 端口 4200 上运行。让我们打开浏览器并访问：

http://localhost:4200

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_39_0.png)

请注意，如果你收到以下消息：

```
Port 4200 is already in use. Use '--port' to specify a different port
```

这意味着你已经有另一项服务在端口 4200 上运行。如果是这种情况，你可以：

- 关闭其他服务
- 运行 ng serve 时使用 --port 标志，如下所示：

```
ng serve --port 9001
```

上述命令将更改你在浏览器中打开的 URL，例如：http://localhost:9001

还需要注意的是，在某些机器上，域名 localhost 可能无法使用。你可能会看到一组数字，例如 127.0.0.1。当你运行 ng serve 时，它应该会显示服务器正在运行的 URL，因此请务必阅读机器上的消息以找到你的确切开发 URL。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_40_0.png)

运行应用程序

既然我们已经设置好应用程序并知道如何运行它，是时候开始编写一些代码了。

## 创建组件

Angular 背后的一个重要理念是组件的概念。

在我们的 Angular 应用中，我们编写成为交互式应用程序的 HTML 标记，但浏览器只理解有限的一组标记标签；像 `<select>`、`<form>` 或 `<video>` 这样的内置标签，其功能均由浏览器创建者定义。

如果我们想教浏览器新标签怎么办？如果我们想要一个显示天气的 `<weather>` 标签怎么办？或者如果我们想要一个显示登录面板的 `<login>` 标签怎么办？

这就是组件背后的基本理念：我们将教浏览器新标签，并为它们附加自定义功能。

> 如果你有 AngularJS 1.X 的背景，可以将组件视为指令的新版本。

让我们创建我们的第一个组件。编写完此组件后，我们将能够在 HTML 文档中使用 app-hello-world 标签：

```
<app-hello-world></app-hello-world>
```

要使用 Angular CLI 创建新组件，我们将使用 generate 命令。

要生成 hello-world 组件，我们需要运行以下命令：

```
1 $ ng generate component hello-world
2 CREATE src/app/hello-world/hello-world.component.css (0 bytes)
3 CREATE src/app/hello-world/hello-world.component.html (30 bytes)
4 CREATE src/app/hello-world/hello-world.component.spec.ts (657 bytes)
5 CREATE src/app/hello-world/hello-world.component.ts (288 bytes)
6 UPDATE src/app/app.module.ts (414 bytes)
```

那么我们如何实际定义一个新组件呢？一个基本组件包含两部分：

- 1. 组件装饰器
- 2. 组件定义类

让我们查看组件代码，然后逐一介绍。打开我们的第一个 TypeScript 文件：src/app/hello-world/hello-world.component.ts。

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-hello-world',
  templateUrl: './hello-world.component.html',
  styleUrls: ['./hello-world.component.css']
})
export class HelloWorldComponent implements OnInit {
  constructor() { }

  ngOnInit() {
  }
}
```

这段代码片段乍一看可能令人生畏，但别担心。我们将逐步讲解它。

> 请注意，我们的 TypeScript 文件后缀是 .ts 而不是 .js。问题是浏览器不知道如何解释 TypeScript 文件。为了解决这个差距，ng serve 命令会自动将我们的 .ts 文件实时编译为 .js 文件。

### 导入依赖项

import 语句定义了我们要用来编写代码的模块。这里我们导入了两个内容：Component 和 OnInit。

我们从模块 "@angular/core" 导入 Component。"@angular/core" 部分告诉我们的程序在哪里可以找到我们要查找的依赖项。在此例中，我们告诉编译器 "@angular/core" 定义并导出名为 Component 和 OnInit 的两个 JavaScript/TypeScript 对象。

同样，我们从同一模块导入 OnInit。正如我们稍后将学到的，OnInit 帮助我们在初始化组件时运行代码。目前，不用担心它。




请注意，此导入的结构格式为 import { things } from wherever。在 { things } 部分，我们所做的称为解构。解构是 ES6 和 TypeScript 提供的功能。我们将在下一章中详细介绍它。

import 的概念很像 Java 中的 import 或 Ruby 中的 require：我们从另一个模块中拉取这些依赖项，并使这些依赖项可在此文件中使用。

## 组件装饰器

导入依赖项后，我们正在声明组件：

```
code/first-app/angular-hello-world/src/app/hello-world/hello-world.component.ts

@Component({
  selector: 'app-hello-world',
  templateUrl: './hello-world.component.html',
  styleUrls: ['./hello-world.component.css']
})
```

如果您是 TypeScript 新手，那么下面这条语句的语法可能看起来有点陌生：

```
@Component({
  // ...
})
```

这里发生了什么？这些称为装饰器。

我们可以将装饰器视为添加到代码中的元数据。当我们在 HelloWorld 类上使用 @Component 时，我们正在将 HelloWorld“装饰”为组件。

我们希望能够在标记中使用 <app-hello-world> 标签来使用此组件。为此，我们配置 @Component 并将 selector 指定为 app-hello-world。

```
@Component({
  selector: 'app-hello-world',
  // ... more here
})
```

Angular 组件选择器的语法类似于 CSS 选择器（尽管 Angular 组件对选择器有一些特殊语法，我们将在后面介绍）。目前，请知道通过此选择器，我们正在定义一个可以在标记中使用的新标签。

这里的 selector 属性指示此组件将使用哪个 DOM 元素。在此示例中，模板中出现的任何 `<app-hello-world></app-hello-world>` 标签都将使用 HelloWorldComponent 类进行编译，并获得任何附加功能。

## 使用 templateUrl 添加模板

在我们的组件中，我们指定了 ./hello-world.component.html 的 templateUrl。这意味着我们将从与组件相同的目录中的 hello-world.component.html 文件加载模板。让我们来看看该文件：

```
code/first-app/angular-hello-world/src/app/hello-world/hello-world.component.html
<p>
  hello-world works!
</p>
```

在这里，我们正在定义一个带有中间一些基本文本的 p 标签。当 Angular 加载此组件时，它还将从此文件读取并将其用作组件的模板。

## 添加模板

我们可以通过两种方式定义模板：在 @Component 对象中使用 template 键，或指定 templateUrl。

我们可以通过传递 template 选项向 @Component 添加模板：

```
@Component({
selector: 'app-hello-world',
template: `
<p>
hello-world works inline!
</p>
`
})
```

请注意，我们正在在反引号（`` ` ``）之间定义我们的 `template` 字符串。这是 ES6 的一项新（且很棒）功能，允许我们使用 **多行字符串**。使用反引号来表示多行字符串，可以轻松地将模板放入代码文件中。

> 您真的应该将模板放在代码文件中吗？答案是：这取决于具体情况。长期以来，普遍的看法是应该将代码和模板分开保存。虽然这对某些团队来说可能更容易，但对于某些项目来说，这会增加开销，因为您需要在大量文件之间切换。
>
> 就我个人而言，如果我们的模板短于一页，我们更喜欢将模板与代码放在一起（即在 `.ts` 文件中）。当我们将逻辑和视图放在一起看到时，就很容易理解它们如何相互作用。
>
> 将视图和代码混合在一起的最大缺点是，许多编辑器尚不支持内部字符串的语法高亮。希望我们很快会看到更多编辑器支持在模板字符串中对 HTML 进行语法高亮。

## 使用 `styleUrls` 添加 CSS 样式

请注意键 `styleUrls`：

```
styleUrls: ['./hello-world.component.css']
```

这段代码表示我们想要使用文件 `hello-world.component.css` 中的 CSS 作为此组件的样式。Angular 使用一种称为“样式封装”的概念，这意味着为特定组件指定的样式仅适用于该组件。我们将在本书后面的高级组件部分的样式章节中更深入地讨论此问题。

目前，我们不会使用任何组件本地样式，因此您可以保持原样（或完全删除该键）。

> 您可能已经注意到，此键与 template 不同，因为它接受一个数组作为其参数。这是因为我们可以为单个组件加载多个样式表。

## 加载我们的组件

现在我们已经填写了第一个组件的代码，如何在页面中加载它？

如果我们在浏览器中再次访问应用程序，会发现没有任何变化。这是因为我们只创建了组件，但尚未使用它。

为了改变这一情况，我们需要将组件标签添加到已经在渲染的模板中。打开文件：first_app/angular-hello-world/src/app/app.component

请记住，因为我们使用 selector app-hello-world 配置了 HelloWorldComponent，所以我们可以在模板中使用 <app-hello-world></app-hello-world>。让我们将 <app-hello-world> 标签添加到 app.component.html

删除 app.component.html 中的内容，并替换为：

```
1 <h1>
2 {{title}}
3
4 <app-hello-world></app-hello-world>
5 </h1>
```

现在刷新页面并查看：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_47_0.png)

Hello world works

It works!

## 向组件添加数据

目前，我们的组件渲染一个静态模板，这意味着我们的组件不太有趣。

让我们假设有一个应用程序将显示用户列表，我们想显示他们的姓名。在渲染整个列表之前，我们首先需要渲染单个用户。因此，让我们创建一个新组件来显示用户的姓名。

为此，我们将再次使用 ng generate 命令：

```
ng generate component user-item
```

请记住，要查看我们创建的组件，需要将其添加到模板中。

让我们将 app-user-item 标签添加到 app.component.html，以便在进行更改时可以看到效果。将 app.component.html 修改为如下所示：

```
<h1>
  {{title}}
</h1>
<app-hello-world></app-hello-world>
<app-user-item></app-user-item>
</h1>
```

然后刷新页面，确认页面上显示 user-item works! 文本。

我们希望我们的 UserItemComponent 显示特定用户的姓名。

让我们将 name 作为组件的一个新属性引入。通过拥有 name 属性，我们将能够为不同的用户重用此组件（但保持相同的标记、逻辑和样式）。

为了添加 name，我们将在 UserItemComponent 类上引入一个属性，以声明它有一个名为 name 的局部变量。

```
export class UserItemComponent implements OnInit {
  name: string; // <-- added name property
  constructor() {
    this.name = 'Felipe'; // set the name
  }
  ngOnInit() {
  }
}
```

请注意，我们更改了两件事：

- 1. name 属性

在 UserItemComponent 类上我们添加了一个属性。请注意，相对于 ES5 JavaScript，该语法是新的。当我们写 name: string; 时，这意味着我们正在声明 name 属性为字符串类型。

能够为变量分配类型正是 TypeScript 得名的原因。通过将此属性的类型设置为 string，编译器确保 name 变量是字符串，如果我们尝试将例如数字分配给此属性，它会抛出错误。

这也是 TypeScript 定义实例属性的方式。通过在代码中这样放置 name: string，我们正在为 UserItemComponent 的每个实例提供一个 name 属性。

- 2. 构造函数

在 UserItemComponent 类上我们定义了一个构造函数，即在创建此类的新实例时调用的函数。

在我们的构造函数中，我们可以通过 this.name 来分配 name 属性。

当我们写：

```
code/first-app/angular-hello-world/src/app/user-item/user-item.component.ts

constructor() {
  this.name = 'Felipe'; // set the name
}
```

我们的意思是，每当创建一个新的 UserItemComponent 时，将 name 设置为 'Felipe'。

## 渲染模板

当组件上有一个属性时，我们可以在模板中使用两个花括号 {{ }} 来显示变量的值。
例如：


code/first-app/angular-hello-world/src/app/user-item/user-item.component.html

```
<p>
Hello {{ name }}
</p>
```

在模板中请注意，我们添加了一种新语法：{{ name }}。这些括号称为模板标签（有时也称为 mustache 标签）。

模板标签之间的任何内容都将作为表达式展开。这里，由于模板绑定到我们的组件，name 将展开为 this.name 的值，即 'Felipe'。

## 尝试一下

进行这些更改后重新加载页面，页面应显示 Hello Felipe

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_51_0.png)

带数据的应用

## 使用数组

现在我们可以向单个名称说“Hello”了，但如果想向一组名称说“Hello”，该怎么办？

在 Angular 中，我们可以在模板中使用 *ngFor 语法遍历对象列表。其思想是为对象集合重复相同的标记。

> 如果您之前使用过 AngularJS 1.X，可能已经用过 ng-repeat 指令。NgFor 的工作方式大致相同。

让我们创建一个新组件来渲染用户列表。我们首先生成一个新组件：

```
ng generate component user-list
```

然后让我们在 app.component.html 文件中将 <app-user-item> 标签替换为 <app-user-list>：

code/first-app/angular-hello-world/src/app/app.component.html

```
<h1>
{{title}}
<app-hello-world></app-hello-world>
<app-user-list></app-user-list>
</h1>
```

与我们向 UserItemComponent 添加 name 属性的方式相同，让我们向此 UserListComponent 添加 names 属性。

然而，与其只存储一个字符串，不如将此属性的类型设置为字符串数组。数组在类型后面用 [] 表示，代码如下所示：

code/first-app/angular-hello-world/src/app/user-list/user-list.component.ts

```
export class UserListComponent implements OnInit {
names: string[];
constructor() {
this.names = ['Ari', 'Carlos', 'Felipe', 'Nate'];
}
ngOnInit() {
}
}
```

要指出的第一个更改是 UserListComponent 类上的新 string[] 属性。此语法表示 names 被类型化为字符串数组。另一种写法是 Array<string>。

我们更改了构造函数，将 this.names 的值设置为 ['Ari', 'Carlos', 'Felipe', 'Nate']。

现在我们可以更新模板来渲染此名称列表。为此，我们将使用 *ngFor，它将

- 遍历项目列表，以及
- 为每个项目生成一个新标签。

我们的新模板如下所示：

code/first-app/angular-hello-world/src/app/user-list/user-list.component.html

```
<ul>
  <li *ngFor="let name of names">Hello {{ name }}</li>
</ul>
```

我们使用带有新 *ngFor="let name of names" 属性的 ul 和 li 更新了模板。起初，* 字符和 let 语法可能有点令人困惑，所以让我们将其分解一下：

*ngFor 语法表示我们想在此属性上使用 NgFor 指令。您可以将 NgFor 视为类似于 for 循环；其思想是为集合中的每个项目创建一个新的 DOM 元素。

值表示："let name of names"。names 是 UserListComponent 对象上指定的名称数组。let name 称为引用。当我们说 "let name of names" 时，我们的意思是遍历 names 中的每个元素，并将每个元素分配给名为 name 的局部变量。

NgFor 指令将为 names 数组中找到的每个条目渲染一个 li 标记，并声明一个名为 name 的局部变量来保存当前正在迭代的项目。然后，此新变量将替换 Hello {{ name }} 片段中的内容。

我们不必将引用变量命名为 name。我们也可以这样写：

```
<li *ngFor="let foobar of names">Hello {{ foobar }}</li>
```

但反过来呢？测试问题：如果我们写下以下内容，会发生什么？

```
<li *ngFor="let name of foobar">Hello {{ name }}</li>
```

答案：我们会得到一个错误，因为 foobar 不是组件上的属性。

NgFor 重复调用 ngFor 的元素。也就是说，我们将其放在 li 标签上而不是 ul 标签上，因为我们想重复列表元素（li）而不是列表本身（ul）。

请注意，这里的大小写不是拼写错误：NgFor 是实现逻辑的类的大小写形式，而 ngFor 是我们想要使用的属性的“选择器”。

如果您想深入探究，可以通过直接阅读源代码来了解 Angular 核心团队编写组件的许多知识。例如，您可以在此处找到 NgFor 指令的源代码[^18]。

[^18]: https://github.com/angular/angular/blob/master/packages/common/src/directives/ng_for_of.ts

现在重新加载页面时，我们将看到数组中的每个字符串都有一个 li：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_55_0.png)

带数据的应用

### 使用用户项组件

还记得我们之前创建了 UserItemComponent 吗？与其在 UserListComponent 中渲染每个名称，不如将 UserItemComponent 用作子组件——也就是说，与其直接渲染文本 Hello 和名称，不如让我们的 UserItemComponent 指定列表中每个项目的模板（和功能）。

为此，我们需要做三件事：

- 1. 在模板中配置 UserListComponent 以渲染 UserItemComponent
- 2. 配置 UserItemComponent 以将 name 变量作为输入接受，以及
- 3. 配置 UserListComponent 模板以将 name 传递给 UserItemComponent。

让我们逐一执行这些步骤。

### 渲染 UserItemComponent

我们的 UserItemComponent 指定了选择器 app-user-item —— 让我们将该标签添加到模板中：

code/first-app/angular-hello-world/src/app/user-list/user-list.component.html

```
<ul>
    <li *ngFor="let name of names">
      <app-user-item></app-user-item>
    </li>
  </ul>
```

请注意，我们用 app-user-item 标签替换了文本 Hello 和名称。

如果我们重新加载浏览器，将看到以下内容：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_57_0.png)

## 带数据的应用

它重复了，但这里有问题 - 每个名称都说“Felipe”！我们需要一种将数据传递给子组件的方法。

幸运的是，Angular 提供了一种方法来做到这一点：@Input 装饰器。

## 接受输入

还记得在我们的 UserItemComponent 中，我们在该组件的构造函数中设置了 this.name = 'Felipe' 吗？现在我们需要更改此组件以接受此属性的值。

我们需要在 UserItemComponent 上进行以下更改：

code/first-app/angular-hello-world/src/app/user-item/user-item.component.ts

```
import {
  Component,
  OnInit,
  Input } from '@angular/core';

@Component({
  selector: 'app-user-item',
  templateUrl: './user-item.component.html',
  styleUrls: ['./user-item.component.css']
})
export class UserItemComponent implements OnInit {
  @Input() name: string; // <-- added Input annotation

  constructor() {
    // removed setting name
  }

  ngOnInit() {
  }
}
```

请注意，我们将 name 属性更改为带有 @Input 装饰器。我们将在下一章详细讨论输入（和输出），但目前，请知道此语法允许我们从父模板传递一个值。

为了使用 Input，我们还必须将其添加到 import 语句中的常量列表中。

最后，我们不想为 name 设置默认值，因此从构造函数中删除了该设置。

现在我们有了 name 输入，该如何实际使用它呢？

## 传递输入值

要向组件传递值，我们在模板中使用方括号 [] 语法 - 让我们看看更新后的模板：

code/first-app/angular-hello-world/src/app/user-list/user-list.component.html

```
<ul>
  <li *ngFor="let name of names">
    <app-user-item [name]="name"></app-user-item>
  </li>
</ul>
```

请注意，我们在 app-user-item 标签上添加了一个新属性：[name]="name"。在 Angular 中，当我们添加类似 [foo] 的带括号属性时，我们表示要向该组件上名为 foo 的输入传递一个值。

在这种情况下，请注意右侧的 name 来自 ngFor 中的 let name ... 语句。也就是说，假设我们有以下内容：

```
<li *ngFor="let individualUserName of names">
  <app-user-item [name]="individualUserName"></app-user-item>
</li>
```

[name] 部分指定了 UserItemComponent 上的 Input。请注意，我们传递的不是字符串 "individualUserName"，而是 individualUserName 的值，即在每次迭代中 names 数组中某个元素的值。

我们将在下一章详细讨论输入和输出。目前，请知道我们已经：

- 1. 遍历 names
- 2. 为 names 中的每个元素创建一个新的 UserItemComponent，以及
- 3. 将该名称的值传递到 UserItemComponent 上的 name 输入属性

现在我们的名称列表可以正常工作了！




## 应用程序与名称运作

恭喜！你已经使用组件构建了第一个 Angular 应用！

当然，这个应用非常简单，我们希望构建更加复杂的应用程序。别担心，在这本书中，我们将向你展示如何成为编写 Angular 应用的专家。事实上，在本章中，我们将构建一个投票应用（可以把它想象成 Reddit 或 Product Hunt）。这个应用将具有用户交互功能，并且包含更多组件！

但在开始构建新应用之前，让我们仔细看看 Angular 应用是如何引导启动的。

## 引导启动速成课

每个应用都有一个主入口点。这个应用是使用 Angular CLI 构建的（Angular CLI 基于名为 Webpack 的工具）。我们通过调用以下命令来运行这个应用：

```
ng serve
```

ng 会查看 angular.json 文件以找到我们应用的入口点。让我们追踪一下 ng 是如何找到我们刚刚构建的组件的。

从高层次来看，它是这样的：

- angular.json 指定一个“main”文件，在此例中是 main.ts
- main.ts 是我们应用的入口点，它引导启动我们的应用程序
- 引导启动过程启动一个 Angular 模块——我们还没有讨论过模块，但稍后会讲到
- 我们使用 AppModule 来引导启动应用。AppModule 在 src/app/app.module.ts 中指定
- AppModule 指定要用作顶层组件的组件。在此例中是 AppComponent
- AppComponent 在模板中包含 <app-user-list> 标签，这会渲染我们的用户列表。

目前我们想要关注的是 Angular 模块系统：NgModule。

Angular 有一个强大的模块概念。当你引导启动一个 Angular 应用时，你不是直接引导启动一个组件，而是创建一个指向你想要加载的组件的 NgModule。

看看这段代码：

```
code/first-app/angular-hello-world/src/app/app.module.ts

@NgModule({
  declarations: [
    AppComponent,
    HelloWorldComponent,
    UserItemComponent,
    UserListComponent
  ],
  imports: [
    BrowserModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

我们首先看到的是一个 @NgModule 装饰器。像所有装饰器一样，这段 @NgModule( ... ) 代码会向紧随其后的类（在此例中是 AppModule）添加元数据。

我们的 @NgModule 装饰器有四个键：declarations、imports、providers 和 bootstrap。

### declarations

declarations 指定在该模块中定义的组件。这是 Angular 中的一个重要概念：

你必须在 **NgModule** 中声明组件，然后才能在模板中使用它们。

你可以把 NgModule 想象成一个“包”，而 declarations 声明了哪些组件是由“此模块拥有”的。

你可能已经注意到，当我们使用 ng generate 时，工具会自动将我们的组件添加到这个 declarations 列表中！其理念是，当我们生成一个新组件时，ng 工具假设我们希望它属于当前的 NgModule。

### imports

imports 描述了该模块的哪些 *依赖项*。我们正在创建一个浏览器应用，因此我们希望导入 BrowserModule。

如果你的模块依赖于其他模块，请在此处列出它们。

> import 与 imports 的区别？
> 
> 你可能会问：“在文件顶部导入一个类和将模块放在 imports 中有什么区别？”
> 
> 简短的回答是，如果你打算在模板中使用某个东西，或者通过 *依赖注入* 使用它，那么就将其放在 NgModule 的 imports 中。我们还没有讨论 *依赖注入*，但请放心，我们会讨论的。

### providers

providers 用于依赖注入。因此，要使服务可以在整个应用程序中被注入，我们将把它添加到这里。

在依赖注入部分了解更多相关信息。

### bootstrap

bootstrap 告诉 Angular，当使用此模块引导启动应用时，我们需要加载 AppComponent 组件作为顶层组件。

## 扩展我们的应用程序

现在我们知道如何创建基本应用程序，让我们构建我们的 Reddit 克隆版。在开始编码之前，最好先浏览一下我们的应用程序，并将其分解为逻辑组件。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_64_0.png)

### 带数据的应用程序

我们将在这个应用程序中创建两个组件：

- 1. 整体应用程序，其中包含用于提交新文章的表单（图中用品红色标记）。
- 2. 每篇文章（图中用薄荷绿色标记）。

在更大的应用程序中，用于提交文章的 **表单** 可能会成为其自己的组件。但是，将表单作为其自己的组件会使数据传递变得更加复杂，因此我们将在本章中简化处理，仅保留两个组件。

目前两个组件就足够了，但我们将在本书的后面章节中学习如何处理更复杂的数据架构。

但首先，让我们通过运行我们之前运行过的相同的 `ng new` 命令来生成一个新应用程序，并传递我们想要创建的应用程序名称（在这里，我们将创建一个名为 angular-reddit 的应用程序）：

```
ng new angular-reddit
```

我们在示例代码下载中提供了我们 `angular-reddit` 的完整版本。如果你需要更多上下文，请务必查看它，以了解所有内容是如何组合在一起的。

### 添加 CSS

我们首先要做的是添加一些 CSS 样式，以便我们的应用程序不会完全没有样式。

如果你是从头开始构建应用程序，你需要从我们在 first_app/angular-reddit 文件夹中的完成示例中复制几个文件。

复制：

- src/index.html
- src/styles.css
- src/app/vendor
- src/assets/images

到你的应用程序文件夹中。

对于这个项目，我们将使用 Semantic-UI^19 来帮助样式设计。Semantic-UI 是一个 CSS 框架，类似于 Zurb Foundation^20 或 Twitter Bootstrap^21。我们已将其包含在示例代码下载中，因此你只需要复制上面指定的文件即可。

## 应用程序组件

现在让我们构建一个新组件，它将：

- 1. 存储我们当前的文章列表
- 2. 包含用于提交新文章的表单。

我们可以在 src/app/app.component.ts 文件中找到主应用程序组件。让我们打开这个文件。同样，我们将看到我们之前看到的相同初始内容。

```
code/first-app/angular-reddit/src/app/app.component.ts

import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'angular-reddit';
}
```

请注意，`title` 属性已自动为我们生成在 AppComponent 上。删除该行，因为我们不使用组件标题。

下面我们将提交带有 'title' 的新链接，这可能会与 Angular CLI 自动生成的 AppComponent `title` 混淆。请记住，表单的 'title' 是与下面链接中的 'title' 分开的表单字段。

让我们稍微更改模板以包含用于添加链接的表单。我们将使用 semantic-ui 包中的一些样式来使表单看起来更好：

```
code/first-app/angular-reddit/src/app/app.component.html

<form class="ui large form segment">
  <h3 class="ui header">Add a Link!</h3>

  <div class="field">
    <label for="title">Title:</label>
    <input name="title" id="title">
  </div>
  <div class="field">
    <label for="link">Link:</label>
    <input name="link" id="link">
  </div>
</form>
```

我们正在创建一个定义两个 `input` 标签的模板：一个用于文章的 `title`，另一个用于 `link` URL。

当我们加载浏览器时，你应该看到渲染后的表单：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_68_0.png)

### 表单

### 添加交互

现在我们有带有 input 标签的表单，但没有提交数据的方法。让我们通过向表单添加提交按钮来添加一些交互。

当表单提交时，我们希望调用一个函数来创建和添加链接。我们可以通过在 `<button />` 元素上添加交互事件来实现这一点。

我们告诉 Angular 我们想要响应一个事件，方法是将事件名用括号 () 包围。例如，要向 `<button />` 的 onClick 事件添加函数调用，我们可以这样传递：



<button (click)="addArticle(newtitle, newlink)"
    class="ui positive right floated button">
    Submit link
</button>

现在，当点击按钮时，将调用一个名为 addArticle() 的函数，我们需要在 AppComponent 类中定义它。现在就来做：

code/first-app/angular-reddit/src/app/app.component.ts

```typescript
export class AppComponent {
  addArticle(title: HTMLInputElement, link: HTMLInputElement): boolean {
    console.log(`Adding article title: ${title.value} and link: ${link.value}`);
    return false;
  }
}
```

将 addArticle() 函数添加到 AppComponent，并将 (click) 事件添加到 <button /> 元素后，点击按钮时将调用该函数。请注意，addArticle() 函数可以接受两个参数：title 和 link 参数。我们需要修改模板按钮，将这些参数传递给 addArticle() 的调用。

我们通过在表单的输入元素上添加特殊语法来填充模板变量来实现这一点。我们的模板将如下所示：

code/first-app/angular-reddit/src/app/app.component.html

```html
<form class="ui large form segment">
  <h3 class="ui header">Add a Link</h3>

  <div class="field">
    <label for="title">Title:</label>
    <input name="title" id="title" #newtitle> <!-- changed -->
  </div>
  <div class="field">
    <label for="link">Link:</label>
    <input name="link" id="link" #newlink> <!-- changed -->
  </div>

  <!-- added this button -->
  <button (click)="addArticle(newtitle, newlink)"
    class="ui positive right floated button">
    Submit link
  </button>
</form>
```

请注意，在 input 标签中我们使用了 #（井号）来告诉 Angular 将这些标签分配给一个局部变量。通过将 #newtitle 和 #newlink 添加到相应的 <input /> 元素中，我们可以将它们作为变量传递给按钮上的 addArticle() 函数！

回顾一下我们所做的工作，我们做了四项更改：

- 1. 在我们的标记中创建了一个按钮标签，向用户显示点击位置
- 2. 我们创建了一个名为 addArticle 的函数，定义点击按钮时要执行的操作
- 3. 我们在按钮上添加了 (click) 属性，表示“按下此按钮时调用函数 addArticle”。
- 4. 我们将 #newtitle 和 #newlink 属性添加到了 <input> 标签

让我们按逆序介绍每个步骤：

## 将输入绑定到值

请注意，在我们的第一个 input 标签中，有以下内容：

```html
<input name="title" #newtitle>
```

此标记告诉 Angular 将此 <input> 绑定到变量 newtitle。#newtitle 语法称为 resolve。其效果是使变量 newtitle 在此视图的表达式中可用。

newtitle 现在是一个表示此 input DOM 元素的对象（具体来说，类型是 HTMLInputElement）。因为 newtitle 是一个对象，这意味着我们使用 newtitle.value 来获取 input 标签的值。

同样，我们将 #newlink 添加到另一个 <input> 标签，以便我们也能从中提取值。

## 将操作绑定到事件

在我们的按钮标签上添加 (click) 属性，以定义点击按钮时应发生的情况。当 (click) 事件发生时，我们使用两个参数 newtitle 和 newlink 调用 addArticle。这个函数和两个参数来自哪里？

- 1. addArticle 是我们组件定义类 AppComponent 上的一个函数
- 2. newtitle 来自我们名为 title 的 <input> 标签上的 resolve (#newtitle)
- 3. newlink 来自我们名为 link 的 <input> 标签上的 resolve (#newlink)

综合起来：

```html
<button (click)="addArticle(newtitle, newlink)"
    class="ui positive right floated button">
    Submit link
</button>
```

> 标记 class="ui positive right floated button" 来自 Semantic UI，它为按钮提供了宜人的绿色。

## 定义操作逻辑

在我们的 AppComponent 类中，我们定义了一个名为 addArticle 的新函数。它接受两个参数：title 和 link。同样，重要的是要意识到 title 和 link 都是 HTMLInputElement 类型的对象，而不是输入值本身。要从输入中获取值，我们需要调用 title.value。目前，我们只是将这些参数输出到 console.log。

code/first-app/angular-reddit/src/app/app.component.ts

```typescript
addArticle(title: HTMLInputElement, link: HTMLInputElement): boolean {
    console.log(`Adding article title: ${title.value} and link: ${link.value}`);
    return false;
}
```

请注意，我们再次使用了反引号字符串。这是 ES6 的一个非常实用的功能：反引号字符串会展开模板变量！

在这里，我们将 ${title.value} 放入字符串中，这将被字符串中的 title.value 的值所替换。

## 试试看！

现在，当你点击提交按钮时，可以看到消息已打印到控制台：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_73_0.png)

点击按钮

## 添加文章组件

现在我们有一个提交新文章的表单，但我们在任何地方都没有显示新文章。因为每个提交的文章都将在页面上显示为列表，这非常适合作为一个新组件。

让我们创建一个新组件来表示单个提交的文章。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_74_0.png)

为此，让我们使用 `ng` 工具生成一个新组件：

```
ng generate component article
```

定义这个新组件有三个部分：

- 1. 在模板中定义 ArticleComponent 视图
- 2. 通过用 @Component 注解类来定义 ArticleComponent 属性
- 3. 定义一个组件定义类（ArticleComponent），其中包含我们的组件逻辑

让我们详细讨论每个部分：

## 创建 ArticleComponent 模板

我们使用文件 article.component.html 来定义模板：

code/first-app/angular-reddit/src/app/article/article.component.html

```html
<div class="four wide column center aligned votes">
  <div class="ui statistic">
    <div class="value">
      {{ votes }}
    </div>
    <div class="label">
      Points
    </div>
  </div>
</div>
<div class="twelve wide column">
  <a class="ui large header" href="{{ link }}">
    {{ title }}
  </a>
  <ul class="ui big horizontal list voters">
    <li class="item">
      <a (click)="voteUp()">
        <i class="arrow up icon"></i>
        upvote
      </a>
    </li>
    <li class="item">
      <a (click)="voteDown()">
        <i class="arrow down icon"></i>
        downvote
      </a>
    </li>
  </ul>
</div>
```

这里有很多标记，让我们来分解一下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_75_0.png)

一个 reddit-article 行

我们有两列：

- 1. 左侧的投票数和
- 2. 右侧的文章信息。

我们分别使用 CSS 类 four wide column 和 twelve wide column 来指定这些列（请记住，这些来自 SemanticUI 的 CSS）。

我们使用模板扩展字符串 {{ votes }} 和 {{ title }} 来显示投票数和标题。这些值来自 ArticleComponent 类的 votes 和 title 属性的值，我们将在一分钟后定义它。

请注意，我们可以在 **属性值** 中使用模板字符串，例如 `a` 标签的 `href`：`href="{{ link }}"`. 在这种情况下，`href` 的值将动态填充为组件类中 `link` 的值。

在我们的 upvote/downvote 链接上，我们有一个操作。我们使用 `(click)` 将 `voteUp()`/`voteDown()` 绑定到各自的按钮。当按下 upvote 按钮时，`voteUp()` 函数将在 `ArticleComponent` 类上被调用（`downvote` 和 `voteDown()` 也是如此）。

## 创建 ArticleComponent

code/first-app/angular-reddit/src/app/article/article.component.ts

```typescript
@Component({
  selector: 'app-article',
  templateUrl: './article.component.html',
  styleUrls: ['./article.component.css'],
})
```

首先，我们使用 `@Component` 定义一个新组件。`selector` 表示该组件通过使用标签 `<app-article>` 放置在页面上（即 selector 是标签名）。

因此，使用此组件最基本的方法是在我们的标记中放置以下标签：

```html
<app-article>
</app-article>
```

页面渲染时，这些标签将保留在我们的视图中。

## 创建 ArticleComponent 定义类

最后，我们创建 `ArticleComponent` 定义类：



code/first-app/angular-reddit/src/app/article/article.component.ts

```
export class ArticleComponent implements OnInit {
  @HostBinding('attr.class') cssClass = 'row';
  votes: number;
  title: string;
  link: string;

  constructor() {
    this.title = 'Angular';
    this.link = 'http://angular.io';
    this.votes = 10;
  }

  voteUp() {
    this.votes += 1;
  }

  voteDown() {
    this.votes -= 1;
  }

  ngOnInit() {
  }
}
```

Here we create four properties on ArticleComponent:

- cssClass - the CSS class we want to apply to the "host" of this component
- votes - a number representing the sum of all upvotes, minus the downvotes
- title - a string holding the title of the article
- link - a string holding the URL of the article

We want each app-article to be on its own row. We're using Semantic UI, and Semantic provides a CSS class for rows called row.

*http://semantic-ui.com/collections/grid.html

In Angular, a component host is the element this component is attached to. We can set properties on the host element by using the @HostBinding() decorator. In this case, we’re asking Angular to keep the value of the host elements class to be in sync with the property cssClass.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_78_0.png)

We import HostBinding from the package @angular/core. For instance we can add HostBinding like this:

```
import { Component, HostBinding } from '@angular/core';
```

By using @HostBinding() the host element (the app-article tag) we want to set the class attribute to have “row”.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_78_1.png)

Using the @HostBinding() is nice because it means we can encapsulate the app-article markup within our component. That is, we don’t have to both use an app-article tag and require a class=“row” in the markup of the parent view. By using the @HostBinding decorator, we’re able to configure our host element from within the component.

In the constructor() we set some default attributes:

code/first-app/angular-reddit/src/app/article/article.component.ts

```
constructor() {
    this.title = 'Angular';
    this.link = 'http://angular.io';
    this.votes = 10;
}
```

And we define two functions for voting, one for voting up voteUp and one for voting down voteDown:

```
voteUp() {
  this.votes += 1;
}

voteDown() {
  this.votes -= 1;
}
```

In voteUp we increment this.votes by one. Similarly we decrement for voteDown.

## Using the app-article Component

In order to use this component and make the data visible, we have to add a <app-article></app-article> tag somewhere in our markup.

In this case, we want the AppComponent to render this new component, so let's update the code in that component. Add the <app-article> tag to the AppComponent's template right after the closing </form> tag:

```
<button (click)="addArticle(newtitle, newlink)"
class="ui positive right floated button">
Submit link
</button>
</form>

<div class="ui grid posts">
<app-article>
</app-article>
</div>
```

If we generated the ArticleComponent using Angular CLI (via ng generate component), by default it should have "told" Angular about our app-article tag (more on that below). However, if we created this component "by hand" and we reload the browser now, we might see that the <app-article> tag wasn't compiled. Oh no!

Whenever hitting a problem like this, the first thing to do is open up your browser's developer console. If we inspect our markup (see screenshot below), we can see that the app-article tag is on our page, but it hasn't been compiled into markup. Why not?

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_80_0.png)

## Unexpanded tag when inspecting the DOM

This happens because the AppComponent component doesn't know about the ArticleComponent component yet.

> **Angular 1 Note:** If you've used Angular 1 it might be surprising that our app doesn't know about our new app-article component. This is because in Angular 1, directives match globally. However, in Angular you need to explicitly specify which components (and therefore, which selectors) you want to use.

On the one hand, this requires a little more configuration. On the other hand, it's great for building scalable apps because it means we don't have to share our directive selectors in a global namespace.

In order to tell our AppComponent about our new ArticleComponent component, we need to add the ArticleComponent to the list of declarations in this NgModule.

We add ArticleComponent to our declarations because ArticleComponent is part of this module (AppModule). However, if ArticleComponent were part of a different module, then we might import it with imports.

We'll discuss more about NgModules later on, but for now, know that when you create a new component, you have to put in a declarations in NgModules.

code/first-app/angular-reddit/src/app/app.module.ts

```
import { AppComponent } from "./app.component";
import { ArticleComponent } from "./article/article.component";
@NgModule({
  declarations: [
    AppComponent,
    ArticleComponent // <-- added this
  ],
```

- importing ArticleComponent and then
- Adding ArticleComponent to the list of declarations

After you've added ArticleComponent to declarations in the NgModule, if we reload the browser we should see the article properly rendered:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_82_0.png)

Rendered ArticleComponent component

However, clicking on the vote up or vote down links will cause the page to reload instead of updating the article list.

JavaScript, by default, propagates the click event to all the parent components. Because the click event is propagated to parents, our browser is trying to follow the empty link, which tells the browser to reload.

To fix that, we need to make the click event handler to return false. This will ensure the browser won't try to refresh the page. Let's update our code so that each of the functions voteUp() and voteDown() return a boolean value of false (tells the browser not to propagate the event upwards):

```
voteDown(): boolean {
  this.votes -= 1;
  return false;
}
// and similarly with `voteUp()`
```

Now when we click the links we'll see that the votes increase and decrease properly without a page refresh.

## Rendering Multiple Rows

Right now we only have one article on the page and there's no way to render more, unless we paste another `<app-article>` tag. And even if we did that all the articles would have the same content, so it wouldn't be very interesting.

## Creating an Article class

A good practice when writing Angular code is to try to isolate the data structures we are using from the component code. To do this, let's create a data structure that represents a single article. Let's add a new file `article.model.ts` to define an `Article` class that we can use.

code/first-app/angular-reddit/src/app/article/article.model.ts

```
export class Article {
  title: string;
  link: string;
  votes: number;

  constructor(title: string, link: string, votes?: number) {
    this.title = title;
    this.link = link;
    this.votes = votes || 0;
  }
}
```

Here we are creating a new class that represents an `Article`. Note that this is a plain class and not an Angular component. In the Model-View-Controller pattern this would be the Model.

Each article has a title, a link, and a total for the votes. When creating a new article we need the title and the link. The votes parameter is optional (denoted by the ? at the end of the name) and defaults to zero.

Now let's update the ArticleComponent code to use our new Article class. Instead of storing the properties directly on the ArticleComponent component let's store the properties on an instance of the Article class.

### First let's import the class:

code/first-app/angular-reddit/src/app/article/article.component.ts

```
import { Article } from './article.model';
```

### Then let's use it:

code/first-app/angular-reddit/src/app/article/article.component.ts

```
export class ArticleComponent implements OnInit {
  @HostBinding('attr.class') cssClass = 'row';
  article: Article;
  constructor() {
    this.article = new Article(
      'Angular',
      'http://angular.io',
      10);
  }
  ngOnInit() {
  }
}
```

Notice what we've changed: instead of storing the title, link, and votes properties directly on the component, we're storing a reference to an article. What's neat is that we've defined the type of article to be our new Article class.

When it comes to voteUp (and voteDown), we don't increment votes on the component, but rather, we need to increment the votes on the article.

However, this refactoring introduces another change: we need to update our view to get the template variables from the right location. To do that, we need to change our



用于从文章读取模板标签。也就是说，之前我们有 {{ votes }}，现在需要将其改为 {{ article.votes }}，title 和 link 也是同样的道理：

```
<div class="four wide column centered votes">
  <div class="ui statistic">
    <div class="value">
      {{ article.votes }}
    </div>
    <div class="label">
      Points
    </div>
  </div>
</div>

<div class="twelve wide column">
  <div class="ui large header" href="{{ article.link }}">
    {{ article.title }}
  </a>
</div>
<ul class="ui big horizontal list voters">
  <li class="item">
    <a href (click)="voteUp()">
      <i class="arrow up icon"></i>
      upvote
    </a>
  </li>
  <li class="item">
    <a href (click)="voteDown()">
      <i class="arrow down icon"></i>
      downvote
    </a>
  </li>
</ul>
</div>
```

刷新浏览器，一切仍然正常工作。

这种情况更好一些，但我们的代码中仍有问题：我们的 voteUp 和 voteDown 方法通过直接修改文章的内部属性，破坏了 Article 类的封装性。

> voteUp 和 voteDown 目前违反了得墨忒耳定律（Law of Demeter），该定律指出，给定对象应尽可能少地了解其他对象的结构或属性。

问题在于，我们的 ArticleComponent 组件过多地了解了 Article 类的内部实现。为修复这个问题，让我们在 Article 类上添加 voteUp 和 voteDown 方法（我们还会添加一个 domain 函数，稍后会讨论）：

code/first-app/angular-reddit/src/app/article/article.model.ts

```
export class Article {
  title: string;
  link: string;
  votes: number;

  constructor(title: string, link: string, votes?: number) {
    this.title = title;
    this.link = link;
    this.votes = votes || 0;
  }

  voteUp(): void {
    this.votes += 1;
  }

  voteDown(): void {
    this.votes -= 1;
  }

  // domain() is a utility function that extracts
  // the domain from a URL, which we'll explain shortly
  domain(): string {
    try {
      // e.g. http://foo.com/path/to/bar
      const domainAndPath: string = this.link.split('//')[1];
      // e.g. foo.com/path/to/bar
      return domainAndPath.split('/')[0];
    } catch (err) {
      return null;
    }
  }
}
```

然后我们可以修改 ArticleComponent 来调用这些方法：

code/first-app/angular-reddit/src/app/article/article.component.ts

```typescript
export class ArticleComponent implements OnInit {
  @HostBinding('attr.class') cssClass = 'row';
  article: Article;

  constructor() {
    this.article = new Article(
      'Angular',
      'http://angular.io',
      10);
  }

  voteUp(): boolean {
    this.article.voteUp();
    return false;
  }

  voteDown(): boolean {
    this.article.voteDown();
    return false;
  }

  ngOnInit() {
  }
}
```

## 为什么模型和组件中都有 voteUp 函数？

之所以在两个类中都有 voteUp() 和 voteDown()，是因为每个函数的作用略有不同。其思想是，ArticleComponent 上的 voteUp() 与组件视图相关，而 Article 模型上的 voteUp() 定义了模型中发生哪些变更。

也就是说，它允许 Article 类封装在投票发生时模型中应该发生哪些功能。在“真实”的应用中，Article 模型的内部可能会更复杂，例如向 Web 服务器发出 API 请求，而你不希望在组件控制器中包含这种特定于模型的代码。

同样地，在 ArticleComponent 中我们返回 false；作为一种表示“不传播事件”的方式——这是视图特定的逻辑，我们不应允许 Article 模型的 voteUp() 函数了解这种视图特定的 API。也就是说，Article 模型应独立于特定视图来允许投票。

重新加载浏览器后，我们会发现一切工作方式相同，但现在代码更清晰、更简单。

> 现在查看我们的 ArticleComponent 组件定义：它非常简短！我们将大量逻辑从组件移到了模型中。这里对应的 MVC 准则可能是“胖模型，瘦控制器”（Fat Models, Skinny Controllers）。其思想是，我们希望将大部分逻辑移到模型中，以便组件只做最少的工作。

## 存储多篇文章

让我们编写允许拥有多篇文章列表的代码。

首先，让我们修改 AppComponent 以拥有一组文章：

code/first-app/angular-reddit/src/app/app.component.ts

```
import { Component } from '@angular/core';
import { Article } from './article/article.model'; // <-- import this

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  articles: Article[]; // <-- component property

  constructor() {
    this.articles = [
      new Article('Angular', 'http://angular.io', 3),
      new Article('Fullstack', 'http://fullstack.io', 2),
      new Article('Angular Homepage', 'http://angular.io', 1),
    ];
  }
}
```

> 请注意，上面的代码块并不是 AppComponent 类的完整内容。我们还有 addArticle 函数。

请注意，我们的 AppComponent 中有这样一行：

```
articles: Article[];
```

Article[] 可能看起来有点陌生。我们在这里说 articles 是一个 Article 数组。另一种写法是 Array<Article>。这种模式的术语是泛型（generics）。这是 Java、C# 等语言中常见的概念。其思想是，我们的集合（数组）是有类型的。也就是说，数组是一个只会保存 Article 类型对象的集合。

为了能够访问 Article 类，我们首先需要导入它，就像上面所做的那样。

我们通过在构造函数中设置 this.articles 来填充这个数组：

code/first-app/angular-reddit/src/app/app.component.ts

```
constructor() {
  this.articles = [
    new Article('Angular', 'http://angular.io', 3),
    new Article('Fullstack', 'http://fullstack.io', 2),
    new Article('Angular Homepage', 'http://angular.io', 1),
  ];
}
```

## 使用输入配置 ArticleComponent

现在我们有了一组 Article 模型，如何将它们传递给 ArticleComponent 组件？

这里我们再次使用输入。之前我们的 ArticleComponent 类定义如下：

code/first-app/angular-reddit/src/app/article/article.component.ts

```
export class ArticleComponent implements OnInit {
  @HostBinding('attr.class') cssClass = 'row';
  article: Article;
  constructor() {
    this.article = new Article(
      'Angular',
      'http://angular.io',
      10);
  }
}
```

这里的问题是，我们在构造函数中硬编码了特定的 Article。创建组件的目的不仅是封装，还有可重用性。

我们真正想要做的是配置要显示的 Article。例如，如果我们有两篇文章 article1 和 article2，我们希望能够通过将 Article 作为“参数”传递给组件来复用 app-article 组件，如下所示：

```
1 <app-article [article]="article1"></app-article>
2 <app-article [article]="article2"></app-article>
```

Angular 允许我们通过在组件的属性上使用 Input 装饰器来实现这一点：

```
1 class ArticleComponent {
2   @Input() article: Article;
3   ... }
```

现在，如果我们在变量 myArticle 中有一个 Article，就可以在视图中将其传递给 ArticleComponent。请记住，我们可以通过将变量用方括号 [variableName] 包围来在元素中传递变量，如下所示：

```
1 <app-article [article]="myArticle"></app-article>
```

请注意这里的语法：我们将输入的名称放在方括号中，如：[article]，而属性的值是我们想要传递给该输入的内容。

然后，这一点很重要，ArticleComponent 实例上的 this.article 将被设置为 myArticle。我们可以将变量 myArticle 视为作为参数（即输入）传递给我们的组件。

下面是我们使用 @Input 的 ArticleComponent 组件的当前样子：

code/first-app/angular-reddit/src/app/article/article.component.ts

```
1 import {
2   Component,
3   OnInit,
4   Input,
5   HostBinding
6 } from '@angular/core';
7 import { Article } from './article.model'; // <-- added
8
9 @Component({
10   selector: 'app-article',
11   templateUrl: './article.component.html',
12   styleUrls: ['./article.component.css']
13 })
14 export class ArticleComponent implements OnInit {
```



## 渲染文章列表

之前我们将 AppComponent 配置为存储文章数组。现在让我们配置 AppComponent 来渲染所有文章。为此，我们不再单独使用 <app-article> 标签，而是将使用 NgFor 指令遍历文章列表，并为每个文章渲染一个 app-article：

让我们在 AppComponent @Component 的模板中添加此内容，位于 </form> 闭合标签下方：

```
Submit link
</button>
</form>

<!-- start adding here -->
<div class="ui grid posts">
  <app-article
    *ngFor="let article of articles"
    [article]="article">
  </app-article>
</div>
<!-- end adding here -->
```

还记得本章前面我们使用 ngFor 指令将名称列表渲染为项目符号列表吗？此语法也适用于渲染多个组件。

*ngFor="let article of articles" 语法将遍历文章列表并创建局部变量 article（列表中的每个项目）。

要指定组件上的 article 输入，我们使用 [inputName]="inputValue" 表达式。在此例中，我们表示要将 article 输入设置为 ngFor 设置的局部变量 article 的值。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_93_0.png)

在之前的代码片段中，我们多次使用变量 article，如果将 ngFor 创建的临时变量重命名为 foobar，可能（潜在地）更清晰：

```
1 <app-article
2   *ngFor="let foobar of articles"
3   [article]="foobar">
4 </app-article>
```

这里我们有三个变量：

- 1. articles 是 AppComponent 上定义的 Article 数组
- 2. foobar 是 articles 的单个元素（一个 Article），由 ngFor 定义
- 3. article 是 ArticleComponent 输入上定义的字段名

基本上，ngFor 生成一个临时变量 foobar，然后我们将其传递给 app-article

现在重新加载浏览器，我们将看到所有文章都会被渲染：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_94_0.png)

正在渲染多篇文章

## 添加新文章

现在我们需要修改 addArticle，使其在按下按钮时实际添加新文章。将 addArticle 方法更改为如下内容：

```
code/first-app/angular-reddit/src/app/app.component.ts

20   addArticle(title: HTMLInputElement, link: HTMLInputElement): boolean {
21     console.log('Adding article title: ' + $(title).value() and link: $(link).value());
22     this.articles.push(new Article(title.value, link.value, 0));
23     title.value = '';
24     link.value = '';
25     return false;
26   }
```

这将：

- 1. 使用提交的标题和 URL 创建一个新的 Article 实例
- 2. 将其添加到文章数组中
- 3. 清除输入字段的值

> 我们如何清除输入字段的值？嗯，如果你记得，title 和 link 是 HTMLInputElement 对象。这意味着我们可以设置它们的属性。当我们更改 value 属性时，页面上的 input 标签会发生变化。

在我们的输入字段中添加新文章并单击“提交链接”后，我们将看到新文章已添加！

## 最后润色

## 显示文章域名

作为一个不错的细节，让我们在链接旁边添加一个提示，显示用户单击链接后将被重定向到的域名。

让我们向 Article 类添加一个 domain 方法：

```
code/first-app/angular-reddit/src/app/article/article.model.ts

domain(): string {
  try {
    // e.g. http://foo.com/path/to/bar
    const domainAndPath: string = this.link.split('//')[1];
    // e.g. foo.com/path/to/bar
    return domainAndPath.split('/')[0];
  } catch (err) {
    return null;
  }
}
```

让我们在 ArticleComponent 的模板中添加对此函数的调用：

```
<div class="twelve wide column">
<a class="ui large header" href="{{ article.link }}">
{{ article.title }}
</a>
</div>

<div class="meta">
<div class="date">{{ article.domain() }}</div></div>

<ul class="ui big horizontal list voters">
<li class="item">
<a href (click)="voteUp()">
```

现在当我们重新加载浏览器时，我们将看到每个 URL 的域名（注意：URL 必须包含 http://）。

## 基于分数重新排序

点击和为文章投票时，我们会发现有些不对劲：我们的文章不是基于分数排序的！我们肯定希望看到评分最高的项目在顶部，排名较低的项目沉到底部。

我们在 AppComponent 类中将文章存储在一个数组中，但该数组未排序。处理此问题的简单方法是在 AppComponent 上创建一个新方法 sortedArticles：

```
code/first-app/angular-reddit/src/app/app.component.ts

28   sortedArticles(): Article[] {
29     return this.articles.sort((a: Article, b: Article) => b.votes - a.votes);
30   }
```

## ES6 箭头函数

上面的代码片段使用了 ES6 中的“箭头”（=>）函数。你可以在此处^25 阅读更多关于箭头函数的信息。我们还在调用 sort() 函数，它是一个内置函数，你可以在此处^26 阅读相关内容。

在我们的 ngFor 中，我们可以遍历 sortedArticles()（而不是直接遍历 articles）：

```
1  <div class="ui grid posts">
2    <app-article
3      *ngFor="let article of sortedArticles()"
4      [article]="article">
5    </app-article>
6  </div>
```

## 部署

既然我们有一个可运行的应用，让我们将其部署到互联网上，以便与朋友分享！

> 部署和生产就绪应用的性能是一个中级主题，我们将在未来的章节中介绍。目前，我们将跳过细节，只展示基本部署是多么容易。

部署我们的应用是将代码推送到服务器的行为，以便其他人可以访问。

广义上讲，我们的想法是：

- 将我们的所有 TypeScript 代码编译为 JavaScript（浏览器可以读取）
- 将我们的所有 JavaScript 代码文件打包成一个或两个文件
- 然后将我们的 JavaScript、HTML、CSS 和图片上传到服务器

归根结底，这个 Angular 应用是一个加载 JavaScript 代码的 HTML 文件。因此，我们需要将代码上传到互联网上的某台计算机。
但是首先，让我们构建我们的 Angular 应用。

^25 https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions
^26 https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort

## 为生产环境构建我们的应用

我们用来生成此应用的 Angular CLI 工具也可用于为生产环境构建我们的应用。事实上，我们只需输入一条命令。
在 first_app/angular-reddit 中，输入以下内容：

```
ng build --prod
```

此命令告诉 ng 工具为生产环境构建我们的应用程序。
此命令将运行一小段时间，完成后，你的磁盘上应该会有一个 dist 文件夹。

```
1  $ ls dist/angular-reddit
2  1968 assets/
3  5.3K favicon.ico
4  27K flags.9c74e172f7984c48dff.png
5  306K icons.29808038628e94d3a66e.svg
6  119K icons.70645086bba6a74ac2f.ttf
7  55K icons.9749d3f51fca43bdcbd.woff2
8  70K icons.d9e23d99e0b6e727b51.woff
9  59K icons.f7c2b4f77b4a22e5b8d.eot
10 1.1K index.html
11 1.4K inline.4e4b5df7ee63858e8.bundle.js
12 17K main.c6836eda10e0e873f71.bundle.js
13 82K polyfills.8b1504c6220c7bf6e1.bundle.js
14 503K styles.7f23e51f668b0e8a5b.bundle.css
15 440K vendor.cc4297c08c083b0dc87.bundle.js
```

这些文件是你应用的完整编译结果。请注意，每个文件中间都有一长串字符，例如：



main.c683e6eda406e8873d7f.bundle.js

这些字符是内容的哈希（在您的计算机上可能不匹配）。如果您查看每个文件，可以看到我们有一些图标，`index.html`，`main.js`，一个 `polyfills.js`，一个 `vendor.js`，还有一些 `styles.css`。现在我们需要做的就是将这些上传到我们的服务器。

## 将应用上传到服务器

有很多方法可以托管您的 HTML 和 JavaScript。对于本演示，我们将使用最简单的方法：now。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_99_0.png)

如果您不想使用 now，可以自由选择任何您想要的方法。例如，您可以在 Heroku、AWS S3 上托管网站，或通过 FTP 将文件上传到您自己的服务器等。

重要的是，服务器将我们 `dist` 文件夹中的所有文件暴露到互联网上。

## 安装 now

我们可以使用 npm 安装 now：

```
npm install -g now
```

使用 now 部署网站非常简单：

```
cd dist/angular-reddit # change into the dist folder
now
```

now 命令会询问您几个问题（例如您的电子邮件地址），您需要查看电子邮件并点击其中的链接。

确认您的帐户后（或者如果您已经有一个帐户），now 将 **上传您的代码**，然后 **为您提供一个 URL** 以查看您的应用程序。

访问该 URL 并查看您的应用。如果成功，尝试将 URL 发送给朋友！

恭喜！您已构建并部署了您的第一个 Angular 应用！

## 完整代码清单

在本章中，我们探索了许多小段代码。您可以在本书附带的示例代码下载中找到所有文件以及我们应用程序的完整 TypeScript 代码。

## 总结

我们做到了！我们创建了第一个 Angular 应用。这没那么糟糕，对吧？还有很多东西要学：理解数据流、发出 AJAX 请求、内置指令、路由、操作 DOM 等等。

但目前，让我们沉浸在成功中！编写 Angular 应用的大部分内容就像我们上面所做的那样：

- 1. 将您的应用拆分为组件
- 2. 创建视图
- 3. 定义您的模型
- 4. 显示您的模型
- 5. 添加交互

在本书的后续章节中，我们将介绍使用 Angular 编写复杂应用所需的一切内容。

## 获取帮助

本章有任何问题吗？您发现了 bug 或者在运行代码时遇到困难吗？我们很乐意听取您的反馈！

- 加入我们的社区，在 Discord^28 上与我们聊天
- 直接给我们发电子邮件：us@fullstack.io^29

继续前进！

# TypeScript

## Angular 是用 TypeScript 构建的

Angular 是使用一种名为 TypeScript³⁰ 的类 JavaScript 语言构建的。

您可能对仅为 Angular 使用一种新语言持怀疑态度，但事实证明，使用 TypeScript 而非纯 JavaScript 有很多很棒的理由。

TypeScript 并不是一种完全新的语言，它是 ES6 的超集。如果我们编写 ES6 代码，它就是完全有效且可编译的 TypeScript 代码。下面是一个显示语言之间关系的图表：

³⁰ http://www.typescriptlang.org/

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_102_0.png)

ES5、ES6 和 TypeScript

> **什么是 ES5？什么是 ES6？** ES5 是“ECMAScript 5”的缩写，也称为“常规 JavaScript”。ES5 是我们所熟知和喜爱的普通 JavaScript。它几乎在所有浏览器中运行。ES6 是 JavaScript 的下一个版本，我们将在下文中详细讨论。

在本书出版时，很少有浏览器会原生运行 ES6，更不用说 TypeScript 了。为了解决这个问题，我们有 *转译器*（有时也称为 *转换编译器*）。TypeScript 转译器将我们的 TypeScript 代码作为输入，并输出几乎所有浏览器都能理解的 ES5 代码。

对于将 TypeScript 转换为 ES5，有一个由核心 TypeScript 团队编写的单一转译器。但是，如果我们想要将 ES6 代码（不是 TypeScript）转换为 ES5，则有两个主要的 ES6 到 ES5 转译器：Google 的 traceur 和由 JavaScript 社区创建的 babel。在本书中，我们不会直接使用其中任何一个，但它们都是值得了解的优秀项目。

我们在上一章中安装了 TypeScript，但如果您是从本章开始学习，可以这样安装它：

```
npm install -g typescript
```

TypeScript 是微软和谷歌之间的官方合作。这是个好消息，因为有两家科技巨头支持，我们知道它将长期受到支持。两家公司都致力于推动 Web 发展，作为开发者，我们因此受益。

转译器的一个优点是，它们允许相对较小的团队对语言进行改进，而不需要互联网上的每个人都升级他们的浏览器。

需要指出一点：我们不 *必须* 将 TypeScript 与 Angular2 一起使用。如果您想使用 ES5（即“常规” JavaScript），当然可以。有一个 ES5 API 提供对 Angular2 所有功能的访问。那么我们为什么要使用 TypeScript 呢？因为 TypeScript 中有一些很棒的功能，可以让开发变得更好。

## 使用 TypeScript 可以获得什么？

TypeScript 相对于 ES5 带来了五项重大改进：

- 类型
- 类
- 装饰器
- 导入
- 语言实用程序（例如解构）

让我们逐一讨论这些内容。

## 类型

TypeScript 相对于 ES6 的主要改进，也是赋予该语言名称的特性，是类型系统。

对某些人来说，缺乏类型检查被认为是使用 JavaScript 等语言的好处之一。您可能对类型检查有些怀疑，但我鼓励您尝试一下。类型检查的一个优点是：

- 1. 编写代码时有帮助，因为它可以在编译时防止 bug，并且
- 2. 阅读代码时有帮助，因为它澄清了您的意图

还值得注意的是，TypeScript 中的类型是可选的。如果我们想编写一些快速代码或原型功能，可以省略类型，并随着代码变得更成熟而逐渐添加它们。

TypeScript 的基本类型与我们在编写“常规” JavaScript 代码时隐式使用的相同：字符串、数字、布尔值等。

直到 ES5 之前，我们使用 var 关键字定义变量，例如 var fullName;。

新的 TypeScript 语法是从 ES5 的自然演进，我们仍然使用 var，但现在可以选择在变量名的同时提供变量类型：

```
var fullName: string;
```

在声明函数时，我们可以为参数和返回值使用类型：

```typescript
function greetText(name: string): string {
  return "Hello " + name;
}
```

在上面的示例中，我们定义了一个名为 greetText 的新函数，它接受一个参数：name。语法 name: string 表示该函数期望 name 是一个字符串。如果我们用非字符串调用此函数，代码将无法编译，这是件好事，否则我们会引入一个 bug。

请注意，greetText 函数在括号后也有新语法：: string {。冒号表示我们将为该函数指定返回类型，在此例中为字符串。这很有帮助，因为 1. 如果我们在代码中意外返回非字符串内容，编译器会告诉我们出错了，2. 任何想要使用此函数的其他开发者都会确切知道他们将获得什么类型的对象。

让我们看看如果我们尝试编写不符合声明类型的代码会发生什么：

```typescript
function hello(name: string): string {
  return 12;
}
```

如果我们尝试编译它，将看到以下错误：

```
$ tsc compile-error.ts
compile-error.ts(2,12): error TS2322: Type 'number' is not assignable to type 'string'.
```

这里发生了什么？我们尝试返回 12，它是一个数字，但我们声明 hello 将返回一个字符串（通过在参数声明后放置 ): string {）。

为了纠正这一点，我们需要更新函数声明以返回一个数字：

```typescript
function hello(name: string): number {
  return 12;
}
```





这是一个小示例，但我们已经可以看到，通过使用类型，可以避免未来出现很多 bug。

既然现在我们知道如何使用类型，那么如何知道有哪些类型可用呢？让我们来看看内置类型列表，然后再想办法创建自己的类型。

## 使用 REPL 尝试一下

要在本章中尝试示例，让我们安装一个名为 TSUN13（TypeScript Upgraded Node）的实用小工具：

```
$ npm install -g tsun
```

现在启动 tsun：

```
$ tsun
TSUN : TypeScript Upgraded Node
type in TypeScript expression to evaluate
type :help for commands in repl
>
```

那个小小的 > 是提示符，表示 TSUN 已准备好接收命令。

在下面的大多数示例中，你可以将内容复制粘贴到此终端并跟随操作。

## 内置类型

### 字符串

字符串保存文本，并使用 string 类型声明：

```
var fullName: string = 'Nate Murray';
```

### 数字

数字是任何类型的数值。在 TypeScript 中，所有数字都表示为浮点数。数字的类型是 number：

```
var age: number = 36;
```

### 布尔值

布尔值的值为 true 或 false。

```
var married: boolean = true;
```

### 数组

数组使用 Array 类型声明。但是，因为数组是集合，我们还需要指定数组中对象的类型。

我们使用 `Array<type>` 或 `type[]` 表示法来指定数组中项目的类型：

```
var jobs: Array<string> = ['IBM', 'Microsoft', 'Google'];
var jobs: string[] = ['Apple', 'Dell', 'HP'];
```

或者类似地使用数字：

```
var chickens: Array<number> = [1, 2, 3];
var chickens: number[] = [4, 5, 6];
```

### 枚举

枚举通过命名数值来工作。例如，如果我们想要一个人可能拥有的角色的固定列表，可以这样写：

```
1 enum Role {Employee, Manager, Admin};
2 var role: Role = Role.Employee;
```

枚举的默认初始值为 0，但你可以像这样设置起始枚举数字：

```
1 enum Role {Employee = 3, Manager, Admin};
2 var role: Role = Role.Employee;
```

在上面的代码中，Employee 不是 0，而是 3。枚举值从这里开始递增；这意味着 Manager 是 4，Admin 是 5，我们甚至可以设置单独的值：

```
1 enum Role {Employee = 3, Manager = 5, Admin = 7};
2 var role: Role = Role.Employee;
```

你也可以通过使用其值来查找给定枚举的名称：

```
1 enum Role {Employee, Manager, Admin};
2 console.log('Roles: ', Role[0], ',', Role[1], 'and', Role[2]);
```

### 任意类型

如果我们省略给定变量的类型，any 是默认类型。拥有 any 类型的变量允许其接收任何类型的值：

```
1 var something: any = 'as string';
2 something = 1;
3 something = [1, 2, 3];
```

### 空类型

使用 void 意味着不期望有类型。这通常用于没有返回值的函数：

```
function setName(name: string): void {
  this.fullName = name;
}
```

## 类

在 JavaScript ES5 中，面向对象编程是通过基于原型的对象实现的。该模型不使用类，而是依赖于原型。

JavaScript 社区采用了许多良好实践来弥补缺乏类的问题。这些良好实践的良好摘要可以在 Mozilla 开发者网络的 JavaScript 指南34 中找到，你可以在面向对象 JavaScript 简介35 页面上找到很好的概述。

然而，在 ES6 中，我们终于在 JavaScript 中拥有了内置类。

要定义类，我们使用新的 class 关键字，并为类命名并提供类体：

```
class Vehicle {
}
```

类可以具有属性、方法和构造函数。

### 属性

属性定义附加到类实例的数据。例如，名为 Person 的类可能具有 first_name、last_name 和 age 等属性。

类中的每个属性可以选择带有类型。例如，我们可以说 first_name 和 last_name 属性是字符串，age 属性是数字。

Person 类的声明如下：

```
class Person {
  first_name: string;
  last_name: string;
  age: number;
}
```

### 方法

方法是在对象上下文中运行的函数。要在对象上调用方法，我们首先需要该对象的实例。

> 要实例化类，我们使用 `new` 关键字。例如，使用 `new Person()` 创建 `Person` 类的新实例。

如果我们想使用上面的类来问候 `Person`，我们会写类似这样的代码：

```
class Person {
  first_name: string;
  last_name: string;
  age: number;
}

greet() {
  console.log("Hello", this.first_name);
}
```

请注意，我们可以通过使用 `this` 关键字并调用 `this.first_name` 来访问此 `Person` 的 `first_name`。

当方法不声明显式返回类型并返回值时，假设它们可以返回任何内容（任何类型）。但是，在这种情况下，我们返回 `void`，因为没有显式的 return 语句。

> 请注意，`void` 值也是有效的 `any` 值。

要调用 `greet` 方法，你首先需要 `Person` 类的实例。我们这样做：

```
// declare a variable of type Person
var p: Person;

// instantiate a new Person instance
p = new Person();

// give it a first_name
p.first_name = 'Felipe';

// call the greet method
p.greet();
```

> > 如果你愿意，可以在同一行声明变量并实例化类：
> 
> `var p: Person = new Person();`

假设我们想在 Person 类上有一个返回值的方法。例如，要了解 Person 在多少年后的年龄，我们可以这样写：

```
class Person {
  first_name: string;
  last_name: string;
  age: number;

  greet() {
    console.log("Hello", this.first_name);
  }

  ageInYears(years: number): number {
    return this.age + years;
  }
}
```

```
// instantiate a new Person instance
var p: Person = new Person();
// set initial age
p.age = 6;
// how old will he be in 12 years?
p.ageInYears(12);
// -> 18
```

### 构造函数

构造函数是在创建类的新实例时执行的特殊方法。通常，构造函数是你为新对象执行任何初始设置的地方。

构造函数方法必须命名为 constructor。它们可以选择接受参数，但不能返回任何值，因为它们在类被实例化时被调用（即正在创建类的实例，不能返回其他值）。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_112_0.png)

要实例化类，我们使用类名调用类构造函数方法：new ClassName()。

当类没有显式定义构造函数时，会自动创建一个：

```
1 class Vehicle {
2 }
3 var v = new Vehicle();
```

这与以下代码相同：

```
class Vehicle {
constructor() {
}
}
var v = new Vehicle();
```

在 TypeScript 中，每个类只能有 **一个构造函数**。
这与 ES6 不同，ES6 允许一个类有多个构造函数，只要它们的参数数量不同。

当我们想要参数化新实例创建时，构造函数可以接受参数。

例如，我们可以修改 Person，使其拥有一个初始化数据的构造函数：

```
class Person {
first_name: string;
last_name: string;
age: number;

constructor(first_name: string, last_name: string, age: number) {
this.first_name = first_name;
this.last_name = last_name;
this.age = age;
}

greet() {
console.log("Hello", this.first_name);
}

ageInYears(years: number): number {
return this.age + years;
}
}
```

这样我们之前的示例就更容易编写了：

```typescript
var p: Person = new Person('Felipe', 'Coury', 36);
p.greet();
```

这样，在创建对象时，该人的姓名和年龄就会为我们设置好。

### 继承

面向对象编程的另一个重要方面是继承。继承是一种表示类从父类接收行为的方式。然后我们可以在新类上覆盖、修改或增强这些行为。

> > 如果你想更深入地了解 ES5 中继承的工作原理，请查看 Mozilla 开发者网络关于它的文章：[继承和原型链](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)。

TypeScript 完全支持继承，并且与 ES5 不同，它内置于核心语言中。继承通过 extends 关键字实现。

为了说明，假设我们创建了一个 Report 类：

```typescript
class Report {
    data: Array<string>;
    constructor(data: Array<string>) {
        this.data = data;
    }
    run() {
        this.data.forEach(function(line) { console.log(line); });
    }
}
```

此报告有一个名为 data 的属性，它是一个字符串数组。当我们调用 run 时，我们遍历 data 的每个元素并使用 console.log 将其打印出来。

> > .forEach 是数组上的一个方法，它接受一个函数作为参数，并为数组中的每个元素调用该函数。





这个 Report 通过添加行，然后调用 run 来打印出这些行：

```
var r: Report = new Report(['First line', 'Second line']);
r.run();
```

运行这段代码应该显示：

```
First line
Second line
```

现在假设我们想要一个第二个报告，它接受一些标题和一些数据，但我们仍然想要复用 Report 类向用户展示数据的方式。

要复用 Report 类中的该行为，我们可以使用 extends 关键字进行继承：

```
class TabbedReport extends Report {
    headers: Array<string>;

    constructor(headers: string[], values: string[][]) {
        super(values);
        this.headers = headers;
    }

    run() {
        console.log(this.headers);
        super.run();
    }
}
```

```
var headers: string[] = ["Name"];
var data: string[][] = [['Alice Green', 'Paul Pfifer', 'Louis Blakenship']];
var r: TabbedReport = new TabbedReport(headers, data)
r.run();
```

## Utilities

ES6，以及由此扩展的 TypeScript 提供了许多让编程变得非常愉快的语法特性。其中两个重要的特性是：

- 箭头函数语法
- 模板字符串

## 箭头函数

Fat arrow => 函数是编写函数的简写表示法。

在 ES5 中，每当我们想要将函数作为参数使用时，都必须使用 function 关键字以及 {} 花括号，如下所示：

```
1 // ES5-like example
2 var data = ['Alice Green', 'Paul Pfifer', 'Louis Blakenship'];
3 data.forEach(function(line) { console.log(line); });
```

然而，使用 => 语法，我们可以将其重写如下：

```
1 // Typescript example
2 var data: string[] = ['Alice Green', 'Paul Pfifer', 'Louis Blakenship'];
3 data.forEach((line) => console.log(line));
```

当只有一个参数时，括号是可选的。=> 语法既可以用作表达式：

```
1 var evens = [2,4,6,8];
2 var odds = evens.map(v => v + 1);
```

也可以用作语句：

```
data.forEach( line => {
  console.log(line.toUpperCase())
});
```

=> 语法的一个重要特性是，它与周围代码共享相同的 this。这一点**很重要**，并且与你在 JavaScript 中正常创建函数时发生的情况不同。通常，当你在 JavaScript 中编写一个函数时，该函数会被赋予其自己的 this。有时在 JavaScript 中我们会看到这样的代码：

```
var nate = {
  name: "Nate",
  guitars: ["Gibson", "Martin", "Taylor"],
  printGuitars: function() {
    var self = this;
    this.guitars.forEach(function(g) {
      // this.name is undefined so we have to use self.name
      console.log(self.name + " plays a " + g);
    });
  }
};
```

因为箭头函数与其周围代码共享 this，我们可以改为这样写：

```
var nate = {
  name: "Nate",
  guitars: ["Gibson", "Martin", "Taylor"],
  printGuitars: function() {
    this.guitars.forEach( (g) => {
      console.log(this.name + " plays a " + g);
    });
  }
};
```

箭头函数是清理内联函数的好方法。它使在 JavaScript 中使用高阶函数变得更加容易。

## 模板字符串

在 ES6 中引入了新的模板字符串。模板字符串的两个绝佳特性是

- 1. 字符串中的变量（无需强制使用 + 进行连接）和
- 2. 多行字符串

### 字符串中的变量

此功能也称为“字符串插值”。其理念是你可以将变量直接放入字符串中。具体做法如下：

```
1 var firstName = "Nate";
2 var lastName = "Murray";
3
4 // interpolate a string
5 var greeting = `Hello ${firstName} ${lastName}`;
6
7 console.log(greeting);
```

请注意，要使用字符串插值，必须使用反引号将字符串括起来，而不是单引号或双引号。

### 多行字符串

反引号字符串的另一个绝佳特性是多行字符串：

```
var template = `
<div>
    <h1>Hello</h1>
    <p>This is a great website</p>
</div>
`
// do something with `template`
```

当我们想要在代码中放入一些稍长的字符串（例如模板）时，多行字符串非常有帮助。

## 总结

TypeScript/ES6 中还有许多其他特性，例如：

- 接口
- 泛型
- 导入和导出模块
- 装饰器
- 解构

我们将在本书中使用这些概念时逐一介绍，但目前这些基础知识应该足以让你入门。

让我们回到 Angular！

# Angular 的工作原理

在本章中，我们将讨论 Angular 的高级概念。我们将退后一步，以便看到所有部分是如何拼合在一起的。

> 如果你使用过 AngularJS 1.x，你会发现 Angular 具有用于构建应用程序的新思维模型。不要惊慌！作为 AngularJS 1.x 的用户，我们发现 Angular 既简单又熟悉。本书稍后我们将专门讨论如何将 AngularJS 1.x 应用转换为 Angular。

在接下来的章节中，我们不会深入探讨每个概念，而是将提供概述并解释基础理念。

第一个重大理念是，Angular 应用程序由组件组成。思考组件的一种方式是，它是教会浏览器新标签的方法。如果你有 Angular 1 背景，组件类似于 AngularJS 1.x 中的指令（事实证明，Angular 也有指令，但我们稍后会更多地讨论这一区别）。

然而，Angular 组件相对于 AngularJS 1.x 指令具有某些显著优势，我们将在下文讨论。首先，让我们从顶层开始：应用程序。

## 应用程序

Angular 应用程序只不过是一个组件树。

在该树的根部，顶层组件就是应用程序本身。当“启动”（又称引导）应用程序时，浏览器将渲染的就是它。

组件的一个优点是它们是可组合的。这意味着我们可以从较小的组件构建出较大的组件。应用程序只是一个渲染其他组件的组件。

由于组件以父/子树结构组织，当每个组件渲染时，它会递归渲染其子组件。

例如，让我们创建一个简单的库存管理应用程序，它由以下页面模型表示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_121_0.png)

## 库存管理应用

考虑到这个模型，要编写此应用程序，我们首先要做的是将其拆分为组件。

在此示例中，我们可以将页面分为三个高级组件

- 1. 导航组件
- 2. 面包屑组件
- 3. 产品列表组件

## 导航组件

此组件将渲染导航部分。这将允许用户访问应用程序的其他区域。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_122_0.png)

导航组件

## 面包屑组件

这将渲染用户当前在应用程序中的位置的层次结构表示。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_122_1.png)

面包屑组件

## 产品列表组件

产品列表组件将是产品集合的表示。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_122_2.png)

产品列表组件

将此组件分解为下一级更小的组件，我们可以说产品列表由多个产品行组成。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_123_0.png)

## 产品行组件

当然，我们可以进一步细分，将每个产品行拆分为更小的部分：

- **产品图像** 组件负责渲染产品图像，给定其图像名称
- **产品部门** 组件将渲染部门树，例如 _男装 > 鞋类 > 运动鞋_
- **价格显示** 组件将渲染价格。想象一下，如果用户已登录，我们的实现会自定义价格以包含系统范围的分级折扣或包含运费等。我们可以将所有这些行为都实现到此组件中。

最后，将所有内容组合成树形表示，我们得到以下图表：



## 应用程序树图

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_124_0.png)

At the top we see Inventory Management App: that's our application.

Under the application we have the Navigation, the Breadcrumb and the Products List components.

The Products List component has Product Rows, one for each product.

And the Product Row uses three components itself: one for the image, the department, and the price.

Let's work together to build this application.

You can find the full code listing for this chapter in the downloads under how-angular-works/inventory-app.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_125_0.png)

Completed Inventory App

## How to Use This Chapter

In this chapter we're going to explain the fundamental concepts required when building Angular apps by walking through an app that we've built. We'll explain:

- How to break your app into components
- How to make reusable components using *inputs*
- How to handle user interactions, such as *clicking* on a component

In this chapter, we've used angular-cli, just as we did before. This means you can use all of the normal ng commands such as:

```
ng serve # runs the app
```

Also, in this chapter, we're not going to give step-by-step instructions on how to create each file in the app. If you'd like to follow along at home, when we introduce a new component you can run:

```
ng generate component NameOfNewComponentHere
```

This will generate the files you need, and you're free to type in your code there or copy and paste code from the book or from our example code.

We've provided the entire, completed application in the code download folder under how-angular-works/inventory-app. If you ever feel lost or need more context, take some time to look at the completed example code.

Let's get started building!

## Product Model

One of the key things to realize about Angular is that it **doesn't prescribe a particular model library**.

Angular is flexible enough to support many different kinds of models (and data architectures). However, this means the choice is left to you as the user to determine how to implement these things.

We'll have **a lot** to say about data architectures in future chapters. For now, though, we're going to have our models be plain JavaScript objects.

```
code/how-angular-works/inventory-app/src/app/app/product.model.ts

/**
 * Provides a `Product` object
 */
export class Product {
  constructor(
    public sku: string,
    public name: string,
    public imageUrl: string,
    public department: string[],
    public price: number) {
  }
}
```

If you're new to ES6/TypeScript this syntax might be a bit unfamiliar.

We're creating a new Product class and the constructor takes 5 arguments. When we write `public sku: string`, we're saying two things:

- there is a public variable on instances of this class called sku
- sku is of type string.

> If you're already familiar with JavaScript, you can quickly catch up on some of the differences, including the `public constructor` shorthand, here at learnxinyminutes37

This Product class doesn't have any dependencies on Angular, it's just a model that we'll use in our app.

## Components

As we mentioned before, Components are the fundamental building block of Angular applications. The “application” itself is just the top-level Component. Then we break our application into smaller child Components.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_128_0.png)

When building new Angular applications, we often follow this process: we mockup the design in wireframes (or on paper) and then we break down the parts into Components.

We'll be using Components a lot, so it's worth looking at them more closely.

Each component is composed of three parts:

- Component Decorator
- A View
- A Controller

To illustrate the key concepts we need to understand about components, we'll start with the top level Inventory App and then focus on the Products List and child components:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_129_0.png)

## Products List Component

Here's what a basic, top-level AppComponent looks like:

```
@Component({
  selector: "inventory-app-root",
  template: `
    <div class="inventory-app">
      (Products will go here soon)
    </div>
  `,
})
export class AppComponent {
  // Inventory Logic here
}
```

If you've been using Angular 1 the syntax might look pretty foreign! But the ideas are pretty similar, so let's take them step by step.

The @Component is called a **decorator**. It adds metadata to the class that follows it (AppComponent). The @Component decorator specifies:

- a selector, which tells Angular what element to match
- a template, which defines the view

The Component **controller** is defined by a `class`, the AppComponent class, in this case.

Let's take a look into each part now in more detail.

## Component Decorator

The @Component decorator is where you configure your component. One of the primary roles of the @Component decorator is to configure how the outside world will interact with your component.

There are lots of options available to configure a component (many of which we cover in the Advanced Components Chapter). In this chapter we're just going to touch on the basics.

### Component selector

With the `selector` key, you indicate how your component will be recognized when used in a template. The idea is similar to CSS or XPath selectors. The selector is a way to define what elements in the HTML will match this component. In this case, by saying `selector: 'inventory-app-root'`, we're saying that in our HTML we want to match the inventory-app-root tag, that is, we're defining a new tag that has new functionality whenever we use it. E.g. when we put this in our HTML:

```
<inventory-app-root></inventory-app-root>
```

Angular will use the AppComponent component to implement the functionality.

### Component template

The view is the visual part of the component. By using the `template` option on @Component, we declare the HTML template that the component will use:

```typescript
@Component({
  selector: 'inventory-app-root',
  template: `
    <div class="inventory-app">
      (Products will go here soon)
    </div>
  `
})
```

For the `template` above, notice that we're using TypeScript's backtick multi-line string syntax. Our template so far is pretty sparse: just a `div` with some placeholder text.

We can also move our template out to a separate file and use `templateUrl` instead:

```typescript
@Component({
  selector: "inventory-app-root",
  templateUrl: "./app.component.html"
})
export class AppComponent {
  // Inventory logic here
}
```

## Adding A Product

Our app isn't very interesting without Products to view. Let's add some now.

We can create a new Product like this:

```
// this is just an example of how to use Product,
// we'll do something similar in our Angular code in a moment

// first, we have to import 'Product' so that we can use it
import { Product } from './product.model';

// now we can create a new 'Product'
let newProduct = new Product(
    "NICEHAT", // sku
    "A Nice Black Hat", // name
    "assets/images/products/black-hat.jpg", // imageUrl
    ["Men", "Accessories", "Hats"], // department
    29.99 // price
); // price
```

Our constructor for Product takes 5 arguments. We can create a new Product by using the new keyword.

> Normally, I probably wouldn't pass more than a few arguments to a function. Another option here is to configure the Product class to take an Object in the constructor, then we wouldn't have to remember the order of the arguments. That is, Product could be changed to do something like this:
> 
> new Product({sku: 'MYHAT', name: 'A green hat'})
> 
> But for now, this 5 argument constructor is easy to use.

We want to be able to show this Product in the view. In order to make properties accessible to our template we add them as instance variables to the Component.

For example, if we want to access newProduct in our view we could write:



import { Product } from "./product.model";
export class AppComponent {
    product: Product;
    constructor() {
        let newProduct = new Product(
            "NICEHAT",
            "A Nice Black Hat",
            "resources/images/products/black-hat.jpg",
            ["Men", "Accessories", "Hats"],
            29.99
        );
        this.product = newProduct;
    }
}
```

or more concisely:

```
export class AppComponent {
    product: Product;
    constructor() {
        this.product = new Product(
            "NICEHAT",
            "A Nice Black Hat",
            "resources/images/products/black-hat.jpg",
            ["Men", "Accessories", "Hats"],
            29.99
        );
    }
}
```

注意，我们在这里做了三件事：

- 1. 我们添加了一个 **构造函数** - 当 Angular 创建此组件的新实例时，它会调用构造函数。这是我们可以为该组件进行设置的地方。
- 2. 我们描述了一个 **实例变量** - 在 AppComponent 中，当我们写：`product: Product` 时，我们指定 AppComponent 实例有一个名为 product 的属性，它是一个 Product 对象。
- 3. 我们将一个 **Product 赋值给 product** - 在构造函数中，我们创建一个 Product 的实例并将其赋值给实例变量

## 使用模板绑定查看产品

现在我们已将 product 分配给 AppComponent 实例，我们可以在视图模板中使用该变量：

```
<div class="inventory-app">
  <h1>{{ product.name }}</h1>
  <span>{{ product.sku }}</span>
</div>
```

使用 {{...}} 语法称为模板绑定。它告诉视图，我们想在模板的这个位置使用括号内表达式的值。

因此，在这种情况下，我们有两个绑定：

- {{ product.name }}
- {{ product.sku }}

product 变量来自我们 AppComponent 组件实例上的实例变量 product。

模板绑定的妙处在于，括号内的代码是一个表达式。这意味着你可以这样做：

- {{ count + 1 }}
- {{ myFunction(myArguments) }}

在第一种情况下，我们使用运算符来更改 count 的显示值。在第二种情况下，我们能够用函数 myFunction(myArguments) 的值来替换标签。使用模板绑定标签是你在 Angular 应用程序中显示数据的主要方式。

## 添加更多产品

在上面的代码中，我们只能在应用中显示单个产品，但我们希望能够显示产品列表。让我们将 AppComponent 更改为存储 Product 数组，而不是单个 Product：

```
export class AppComponent {
products: Product[];
constructor() {
this.products = [];
}
}
```

注意，我们已将变量 product 重命名为 products，并将类型更改为 Product[]。末尾的 [] 字符表示我们希望 products 是 Product 数组。我们也可以将其写为 Array<Product>。

现在我们的 AppComponent 保存了一个 Product 数组。让我们在构造函数中创建一些 Product：

```
code/how-angular-works/inventory-app/src/app/app.component.ts
15 export class AppComponent {
16 products: Product[];
17
18 constructor() {
19 this.products = [
20 new Product(
21 'MYSHOES',
22 'Black Running Shoes',
23 '/assets/images/products/black-shoes.jpg',
24 [ 'Men', 'Shoes', 'Running Shoes' ],
25 109.99),
26 new Product(
27 'NEATOJACKET',
28 'Blue Jacket',
29 '/assets/images/products/blue-jacket.jpg',
30 [ 'Women', 'Apparel', 'Jackets & Vests' ],
31 238.99),
32 new Product(
33 'NICEHAT',
34 'A Nice Black Hat',
35 '/assets/images/products/black-hat.jpg',
36 [ 'Men', 'Accessories', 'Hats' ],
37 29.99)
38 ];
39 }
```

这段代码将为我们在应用中提供一些可用的 Product。

## 选择产品

我们（最终）希望在应用中支持用户交互。例如，用户可能 *选择* 某个特定产品以查看更多产品信息、将其添加到购物车等。

让我们在 AppComponent 中添加一些功能来处理选择新 Product 时发生的情况。为此，让我们定义一个新函数 productWasSelected：

```
code/how-angular-works/inventory-app/src/app/app.component.ts

productWasSelected(product: Product): void {
  console.log('Product clicked: ', product);
}
```

此函数接受一个名为 product 的参数，然后会记录产品已被传入。我们稍后会使用此函数。

## 使用 <products-list> 列出产品

现在我们有了顶级 AppComponent 组件，需要添加一个新组件来渲染产品列表。在下一节中，我们将创建与选择器 products-list 匹配的 ProductsList 组件的实现。在深入实现细节之前，以下是我们在模板中 *使用* 此新组件的方式：

```
code/how-angular-works/inventory-app/src/app/app.component.html

<div class="inventory-app">
  <products-list
    [productList]="products"
    (onProductSelected)="productWasSelected($event)">
  </products-list>
</div>
```

这里有一些新语法，所以让我们讨论每个部分：

## 输入和输出

当我们使用 products-list 时，我们使用了 Angular 组件的一个关键功能：输入和输出：

```
<products-list
  [productList]="products"        <-- input -->
  (onProductSelected)="productWasSelected($event)"> <-- output -->
</products-list>
```

[squareBrackets] 传递输入，(parentheses) 处理输出。

数据通过输入绑定流入你的组件，事件通过输出绑定流出你的组件。

可以将输入 + 输出绑定集合视为定义组件公共 API 的方式。

## [squareBrackets] 传递输入

在 Angular 中，你通过输入将数据传递给子组件。

在我们显示的代码中：

```
<products-list
  [productList]="products"
</products-list>
```

我们正在使用 ProductList 组件的一个输入。

要理解 products/productList 来自哪里可能比较棘手。这个属性有两个方面：

- [productList]（左侧）和
- "products"（右侧）

左侧 [productList] 表示我们想要使用 products-list 组件的 productList 输入（我们稍后将展示如何定义它）。

右侧 "products" 表示我们想要发送表达式 products 的值。也就是说，AppComponent 类中的 this.products 数组。

你可能会问：“我怎么知道 `productList` 是 `products-list` 组件的有效输入？”答案是：你会阅读该组件的文档。输入（和输出）是组件“公共 API”的一部分。你了解正在使用的组件的输入，就像你知道正在使用的函数的参数一样。话虽如此，我们将稍后定义 `products-list` 组件，并看到 `productList` 输入是如何定义的。

## (parentheses) 处理输出

在 Angular 中，你通过 _输出_ 将数据从组件发送出去。

在我们显示的代码中：

```
<products-list ... (onProductSelected)="productWasSelected($event)"> ...
```

我们表示我们想要监听来自 `ProductsList` 组件的 `onProductSelected` _输出_。

也就是说：

- (onProductSelected)，左侧是我们想要“监听”的输出名称
- “productWasSelected”，右侧是当有新内容发送到此输出时我们想要调用的函数
- $event 是这里的一个特殊变量，表示发送到（即发出到）此输出的内容。

现在，我们还没有讨论如何在自己的组件上定义输入或输出，但我们将在定义 `ProductsList` 组件时很快讨论。目前，请知道我们可以通过 _输入_（类似于函数的“参数”）将数据传递给子组件，并可以通过 _输出_（有点类似于函数的“返回值”）从子组件接收数据。

## AppComponent 完整列表

我们将 AppComponent 分成了上面的几个部分。为了让我们能一起看到完整内容，以下是我们 AppComponent 的完整代码列表：

```
code/how-angular-works/inventory-app/src/app/app.component.ts
--------------------------------------------------------------
1 import {
2   Component,
3   EventEmitter
4 } from '@angular/core';
5
6 import { Product } from './product.model';
7
8 /**
9  * @InventoryApp: the top-level component for our application
10 */
11 @Component({
12   selector: 'inventory-app-root',
13   templateUrl: './app.component.html'
14 })
15 export class AppComponent {
16   products: Product[];
17
18   constructor() {
19     this.products = [
20       new Product(
21         'MYSHOES',
22         'Black Running Shoes',
23         '/assets/images/products/black-shoes.jpg',
24         ['Men', 'Shoes', 'Running Shoes'],
25         109.99),
26       new Product(
27         'NEATOJACKET',
28         'Blue Jacket',
29         '/assets/images/products/blue-jacket.jpg',
30         ['Women', 'Apparel', 'Jackets & Vests'],
31         238.99),
32       new Product(
33         'NICEHAT',
34         'A Nice Black Hat',
35         '/assets/images/products/black-hat.jpg',
36         ['Men', 'Accessories', 'Hats'],
37         29.99)
38     ];
```



```
39   }
40
41   productWasSelected(product: Product): void {
42     console.log('Product clicked: ', product);
43   }
44 }
```

而模板为：

```
code/how-angular-works/inventory-app/src/app/app.component.html

1   <div class="inventory-app">
2     <products-list
3       [productList]="products"
4       (onProductSelected)="productWasSelected($event)">
5     </products-list>
6   </div>
```

## ProductsListComponent 组件

既然我们已经有了顶级应用组件，现在来编写 ProductsListComponent，它将渲染产品行列表。

我们希望允许用户选择 **一个** Product，并跟踪当前选中的是哪个 Product。ProductsListComponent 是做这件事的绝佳位置，因为它同时“了解”所有 Product。

让我们分三步编写 ProductsListComponent：

- 配置 ProductsListComponent 的 @Component 选项
- 编写 ProductsListComponent 控制器类
- 编写 ProductsListComponent 视图模板

### 配置 ProductsListComponent 的 @Component 选项

让我们来看看 ProductsListComponent 的 @Component 配置：

```
code/how-angular-works/inventory-app/src/app/products-list/products-list.component.ts
1 import {
2   Component,
3   EventEmitter,
4   Input,
5   Output,
6 } from '@angular/core';
7 import { Product } from './product.model';
8
9 /**
10  * #ProductsList: A component for rendering all ProductRows and
11  * storing the currently selected Product
12  */
13 @Component({
14   selector: 'products-list',
15   templateUrl: './products-list.component.html'
16 })
17 export class ProductsListComponent {
18   /**
19   * @input productList - the Product[] passed to us
20  */
21  @Input() productList: Product[];
22
23  /**
24   * @output onProductSelected - outputs the current
25   * Product whenever a new Product is selected
26  */
27  @Output() onProductSelected: EventEmitter<Product>;
```

我们为 ProductsListComponent 从一个熟悉的选项开始：selector。这个 selector 意味着我们可以使用标签 <products-list> 来放置我们的 ProductsListComponent。我们还定义了两个属性 productList 和 onProductSelected。请注意，productList 带有 @Input() 注解，表示它是一个输入，而 onProductSelected 带有 @Output() 注解，表示它是一个输出。

### 组件输入

输入指定了我们希望组件接收的参数。要指定一个输入，我们在组件类属性上使用 @Input() 装饰器。

当我们指定一个 Component 接收输入时，预期定义类中会有一个实例变量来接收该值。例如，假设我们有以下代码：

```
import { Component, Input } from "@angular/core";

@Component({
  selector: "my-component"
})
class MyComponent {
  @Input() name: string;
  @Input() age: number;
}
```

name 和 age 输入映射到 MyComponent 类实例上的 name 和 age 属性。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_142_0.png)

如果我们需要为属性和特性使用两个不同的名称，例如可以写 @Input('firstname') name: String，但 Angular 风格指南建议避免这样做。

如果我们想在另一个模板中使用 MyComponent，我们可以这样写：`<my-component [name]="myName" [age]="myAge"></my-component>`。

请注意，特性名称与输入名称匹配，而输入名称又与 MyComponent 属性名称匹配。然而，这些不一定总是匹配。

例如，假设我们希望特性键和实例属性不同。也就是说，我们希望这样使用我们的组件：

```
<my-component [shortName]="myName" [oldAge]="myAge"></my-component>
```

要做到这一点，我们需要更改 inputs 选项中字符串的格式：

```
@Component({
  selector: "my-component",
})
class MyComponent {
  @Input("shortName") name: string;
  @Input("oldAge") age: number;
}
```

- 属性名称（name, age）表示该传入属性在控制器中将如何可见（“绑定”）。
- @Input 参数（shortName, oldAge）配置属性对“外部世界”的可见性。

### 通过输入传递产品

如果你记得，在我们的 AppComponent 中，我们通过 [productList] 输入将产品传递给了 products-list：

```
code/how-angular-works/inventory-app/src/app/app.component.html

1  <div class="inventory-app">
2    <products-list
3      [products]="products"
4      (onProductSelected)="productWasSelected($event)">
5    </products-list>
6  </div>
```

希望现在这种语法更有意义了：我们正在通过 ProductsListComponent 上的一个输入传递 this.products（在 AppComponent 上）的值。

### 组件输出

当你想要从组件向外部世界发送数据时，你使用输出绑定。

假设我们正在编写的组件有一个按钮，并且我们需要在该按钮被点击时执行某些操作。

做到这一点的方法是将按钮的 `click` 输出绑定到我们组件控制器上声明的方法。你使用 `(output)="action"` 语法来做到这一点。

这里有一个示例，我们保持一个计数器，并根据按下哪个按钮来递增（或递减）：

```
@Component({ selector: 'counter', template: {{ value }} <button (click)="increase()">Increase</button> <button (click)="decrease()">Decrease</button> }) class Counter { value: number;
constructor() {
  this.value = 1;
}
increase() {
  this.value = this.value + 1;
  return false;
}
decrease() {
  this.value = this.value - 1;
  return false;
}
}
```

在这个示例中，我们说每次点击第一个按钮时，我们希望调用控制器上的 `increase()` 方法。同样，当点击第二个按钮时，我们希望调用 `decrease()` 方法。

括号属性语法如下所示：`(output)="action"`。在这种情况下，我们正在监听的输出是这个按钮上的 `click` 事件。还有许多其他内置事件我们可以监听，例如：mousedown、mousemove、dbl-click 等等。

在这个示例中，该事件是组件 *内部* 的。也就是说，调用 `increase()` 会递增 `this.value`，但没有效果会离开这个组件。在创建我们自己的组件时，我们也可以暴露“公共事件”（组件输出），这些事件允许组件与外部世界通信。

这里需要理解的关键是，在视图中，我们可以使用 `(output)="action"` 语法来监听事件。

## 发出自定义事件

假设我们想要创建一个发出自定义事件的组件，就像上面的 click 或 mousedown 一样。要创建自定义输出事件，我们需要做三件事：

1. 在 @Component 配置中指定输出
2. 将 EventEmitter 附加到输出属性
3. 在 EventEmitter 上在适当的时间发出事件

> 也许 EventEmitter 对你来说很陌生。别慌！这并不难。EventEmitter 是一个帮助你实现观察者模式的对象。也就是说，它是一个将：
> 
> 1. 维护订阅者列表，以及
> 2. 向它们发布事件
> 
> 的对象。

就是这样。

这里有一个简短而精彩的示例，展示了如何使用 EventEmitter

```
let ee = new EventEmitter(); ee.subscribe((name: string) => console.log("hello ${name}")); ee.emit("Nate");
// -> "Hello Nate"
```

当我们将 EventEmitter 分配给输出时，Angular 会自动为我们订阅。你不需要自己进行订阅（尽管在特殊情况下，如果你愿意，可以添加自己的订阅）。

这里有一个示例，展示了我们如何编写具有输出的组件：

```
@Component({
  selector: "single-component",
  template: `
    <button (click)="liked()">like it?</button>
  `
})
class SingleComponent {
  @Output() putRingOnIt: EventEmitter<string>;

  constructor() {
    this.putRingOnIt = new EventEmitter();
  }

  liked(): void {
    this.putRingOnIt.emit("oh oh oh");
  }
}
```

请注意，我们完成了所有三个步骤：1. 指定了输出，2. 创建了一个我们附加到输出属性 putRingOnIt 的 EventEmitter，3. 在 liked 被调用时发出了一个事件。

如果我们想在父组件中使用这个输出，我们可以这样做：

```
@Component({
  selector: "club",
  template: `
    <div>
      <single-component
        (putRingOnIt)="ringWasPlaced($event)"
        ></single-component>
    </div>
  `
})
class ClubComponent {
  ringWasPlaced(message: string) {
    console.log('Put your hands up: ${message}');
  }
}
```

// logged -> "Put your hands up: oh oh oh"

再次，请注意：



## 编写 ProductsListComponent 控制器类

- putRingOnIt 来自 SingleComponent 的输出
- ringWasPlaced 是 ClubComponent 上的一个函数
- $event 包含被发出的内容，在此例中为一个字符串

回到我们的商店示例，我们的 ProductsListComponent 控制器类需要三个实例变量：

- 用于保存产品列表（来自 productList 输入）
- 用于输出事件（从 onProductSelected 输出发出）
- 用于保存对当前选中产品的引用

以下是我们在代码中定义它们的方式：

```
export class ProductsListComponent {
  /**
   * @input productList - the Product[] passed to us
   */
  @Input() productList: Product[];

  /**
   * @output onProductSelected - outputs the current
   *   Product whenever a new Product is selected
   */
  @Output() onProductSelected: EventEmitter<Product>;

  /**
   * @property currentProduct - local state containing
   *   the currently selected `Product`
   */
  private currentProduct: Product;

  constructor() {
    this.onProductSelected = new EventEmitter();
  }
}
```

请注意，我们的 productList 是一个产品数组——它来自输入。onProductSelected 是我们的输出。

currentProduct 是 ProductsListComponent 内部的一个属性。你可能也会听到它被称为“本地组件状态”。它仅在此组件内使用。

## 编写 ProductsListComponent 视图模板

以下是我们 products-list 组件的模板：

```
code/how-angular-works/inventory-app/src/app/products-list/products-list.component.html

1 <div class="ui items">
2   <product-row
3     *ngFor="let myProduct of productList"
4     [product]="myProduct"
5     (click)="clicked(myProduct)"
6     [class.selected]="isSelected(myProduct)">
7   </product-row>
8 </div>
```

这里我们使用 product-row 标签，它来自 ProductRow 组件，我们将在稍后定义它。

我们使用 ngFor 遍历 productList 中的每个产品。我们之前在这本书中讨论过 ngFor，但作为提醒，let thing of things 语法表示：“遍历 things 并为每个项目创建此元素的副本，并将每个项目分配给变量 thing”。

因此，在此例中，我们遍历 productList 中的产品，并为每个产品生成一个名为 myProduct 的局部变量。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_148_0.png)

从样式角度来看，在实际应用中我可能不会将此变量命名为 myProduct。相反，我可能会将其命名为 product，甚至 p。但在这里，我想明确我们传递的内容，myProduct 稍微清晰一些，因为它让我们能够区分“本地模板变量”和输入 product。

关于此 myProduct 变量需要注意的有趣之处是，我们现在甚至可以在同一标签上使用它。如您所见，我们在以下三行中这样做。

读取为 [product]="myProduct" 的行表示我们想要将 myProduct（局部变量）传递给 product-row 的输入 product。（我们将在下方定义 ProductRow 组件时定义此输入。）

(click)="clicked(myProduct)" 行描述了当此元素被点击时我们想要执行的操作。click 是一个内置事件，当宿主元素被点击时触发。在此例中，每当此元素被点击时，我们都想调用 ProductsListComponent 上的组件函数 clicked。

行 [class.selected]="isSelected(myProduct)" 很有趣：Angular 允许我们使用此语法有条件地在元素上设置类。此语法表示“如果 isSelected(myProduct) 返回 true，则添加 CSS 类 selected”。这是我们标记当前选中产品的一种非常方便的方式。

您可能已经注意到，我们尚未定义 clicked 或 isSelected，所以现在让我们定义它们（在 ProductsListComponent 中）：

## clicked

```
code/how-angular-works/inventory-app/src/app/products-list/products-list.component.ts

39 clicked(product: Product): void {
40     this.currentProduct = product;
41     this.onProductSelected.emit(product);
42 }
```

此函数执行两件事：

- 1. 将 this.currentProduct 设置为传入的 Product。
- 2. 在我们的输出上发出被点击的 Product

## isSelected

```
code/how-angular-works/inventory-app/src/app/products-list/products-list.component.ts

44 isSelected(product: Product): boolean {
45 if (!product || !this.currentProduct) {
46     return false;
47 }
48 return product.sku === this.currentProduct.sku;
49 }
```

此函数接受一个 Product，如果 product 的 sku 与 currentProduct 的 sku 匹配，则返回 true。否则返回 false。

## 完整的 ProductsListComponent 组件

以下是完整的代码清单，以便我们可以在上下文中查看所有内容：

```
code/how-angular-works/inventory-app/src/app/products-list/products-list.component.ts

1 import {
2   Component,
3   EventEmitter,
4   Input,
5   Output
6 } from '@angular/core';
7 import { Product } from './../product.model';
8
9 /**
10 * @ProductsList: A component for rendering all ProductRows and
11 * storing the currently selected Product
12 */
13 @Component({
14 selector: 'products-list',
15 templateUrl: './products-list.component.html'
16 })
17 export class ProductsListComponent {
18 /**
19 * @input productList - the Product[] passed to us
20 */
21 @Input() productList: Product[];
22
23 /**
24 * @output onProductSelected - outputs the current
25  Product whenever a new Product is selected
26 */
27 @Output() onProductSelected: EventEmitter<Product>;
28 /**
29 * @property currentProduct - local state containing
30 * the currently selected 'Product'
31 */
32 private currentProduct: Product;
33
34 constructor() {
35   this.onProductSelected = new EventEmitter();
36 }
37
38 clicked(product: Product): void {
39   this.currentProduct = product;
40   this.onProductSelected.emit(product);
41 }
42
43 isSelected(product: Product): boolean {
44   if (!product || !this.currentProduct) {
45     return false;
46   }
47   return product.sku === this.currentProduct.sku;
48 }
49 }
```

以及模板：

code/how-angular-works/inventory-app/src/app/products-list/products-list.component.html

```
<div class="ui items">
  <product-row
    *ngFor="let myProduct of productList"
    [product]="myProduct"
    (click)="clicked(myProduct)"
    [class.selected]="isSelected(myProduct)">
  </product-row>
</div>
```

## ProductRowComponent 组件

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_152_0.png)

选中产品行组件

我们的 ProductRowComponent 显示我们的 Product。ProductRowComponent 将有自己的模板，但也会拆分为三个更小的组件：

- ProductImageComponent - 用于图片
- ProductDepartmentComponent - 用于部门“面包屑”
- PriceDisplayComponent - 用于显示产品价格

以下是将在 ProductRowComponent 中使用的三个组件的可视化：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_152_1.png)

ProductRowComponent 的子组件

让我们看看 ProductRowComponent 的组件配置、定义类和模板：

## ProductRowComponent 配置

ProductRowComponent 使用了我们迄今所涵盖的许多理念：

```
code/how-angular-works/inventory-app/src/app/product-row/product-row.component.ts
1 import {
2   Component,
3   Input,
4   HostBinding
5 } from '@angular/core';
6 import { Product } from './product.model';
7
8 /**
9  * @ProductRow: A component for the view of single Product
10  */
11 @Component({
12   selector: 'product-row',
13   templateUrl: './product-row.component.html',
14 })
15 export class ProductRowComponent {
16   @Input() product: Product;
17   @HostBinding('attr.class') cssClass = 'item';
18 }
```

我们首先定义 product-row 的选择器。我们已经多次看到这一点——这定义了此组件将匹配标签 product-row。

接下来，我们定义此行接受一个 @Input 的 product。此实例变量将被设置为从我们的父组件传入的 Product。

hostBinding 装饰器是新的——它允许我们在宿主元素上设置属性。宿主是此组件附加到的元素。

在此例中，我们使用 Semantic UI 的 item 类 60。当我们说 @HostBinding('attr.class') cssClass = 'item'; 时，我们的意思是我们想要将 CSS 类 item 附加到宿主元素。

60 http://semantic-ui.com/views/item.html




使用 host 很不错，因为这意味着我们可以从组件内部配置宿主元素。这很棒，因为否则我们会要求宿主元素指定 CSS 类，而这很糟糕，因为这样我们就会将分配 CSS 类作为使用该组件的要求。

与在 TypeScript 文件中放入一个长长的 `template` 字符串不同，我们将把模板移到单独的 HTML 文件中，并使用 `templateUrl` 来加载它。我们稍后会介绍模板。

## ProductRowComponent 模板

现在让我们来看看模板：

```
code/how-angular-works/inventory-app/src/app/product-row/product-row-component.html

1
<product-image [product]="product"></product-image>
2
<div class="content">
3   <div class="header">{{ product.name }}</div>
4
5   <div class="meta">
6     <div class="product-sku">SKU #{{ product.sku }}</div>
7   </div>

8   <div class="description">
9     <product-department [product]="product"></product-department>
10  </div>

11  <price-display [price]="product.price"></price-display>
```

我们的模板在概念上没有任何新内容。

在第一行中，我们使用 `product-image` 指令，并将我们的 `product` 传递给 `ProductImageComponent` 的 product 输入。我们以同样的方式使用 `product-department` 指令。

我们使用 `price-display` 指令的方式略有不同，因为我们传递的是 `product.price`，而不是直接传递 `product`。

模板的其余部分是带有自定义 CSS 类和一些模板绑定的标准 HTML 元素。

现在让我们谈谈在该模板中使用的三个组件。它们都相对简短。

### ProductImageComponent 组件

在 ProductImageComponent 中，模板只有一行，因此我们可以将其内联：

```
code/how-angular-works/inventory-app/src/app/product-image/product-image.component.ts

/**
 * @ProductImage: A component to show a single Product's image
 */
@Component({
  selector: 'product-image',
  template: `
    <img class="product-image" [src]="product.imageUrl">`
})
export class ProductImageComponent {
  @Input() product: Product;
  @HostBinding('attr.class') cssClass = 'ui small image';
}
```

这里需要注意的一点是在 img 标签中，注意我们如何对 img 使用 [src] 输入。

通过使用 [src] 属性，我们告诉 Angular 我们希望在此 img 标签上使用 [src] 输入。Angular 将在表达式解析后替换 src 属性的值。

我们也可以这样写这个标签：

```
<img src="{{ product.imageUrl }}">
```

两种样式基本上做的是同一件事，请随意选择最适合您团队的样式。

### PriceDisplayComponent 组件

接下来，让我们看看 PriceDisplayComponent：

```
code/how-angular-works/inventory-app/src/app/price-display/price-display.component.ts

import {
  Component,
  Input
} from '@angular/core';

/**
 * @PriceDisplay: A component to show the price of a
 * Product
 */
@Component({
  selector: 'price-display',
  template: `
    <div class="price-display">${{ price }}</div>
  `
})
export class PriceDisplayComponent {
  @Input() price: number;
}
```

需要注意的一点是，我们正在转义美元符号 $，因为这是一个反引号字符串，而美元符号用于模板变量（在 ES6 中）。

### ProductDepartmentComponent 组件

这是我们的 ProductDepartmentComponent：

```
code/how-angular-works/inventory-app/src/app/product-department/product-department.component.ts

import {
  Component,
  Input
} from '@angular/core';
import { Product } from './product.model';

/**
 * @ProductDepartment: A component to show the breadcrumbs to a
 * Product's department
 */
@Component({
  selector: 'product-department',
  templateUrl: './product-department.component.html'
})
export class ProductDepartmentComponent {
  @Input() product: Product;
}
```

以及模板：

```
code/how-angular-works/inventory-app/src/app/product-department/product-department.component.html

<div class="product-department">
  <span *ngFor="let name of product.department; let i=index">
    <a href="#">{{ name }}</a>
    <span>{{i < (product.department.length-1) ? '>' : ''}}</span>
  </span>
</div>
```

关于 ProductDepartmentComponent 组件需要注意的地方是 ngFor 和 span 标签。

我们的 ngFor 遍历 product.department 并将每个部门字符串分配给 name。新的部分是第二个表达式，即：let i=index。这就是从 ngFor 中获取迭代编号的方法。

在 span 标签中，我们使用 i 变量来确定是否应显示大于号 > 符号。

其想法是，给定一个部门，我们希望以如下方式显示部门字符串：

```
Women > Apparel > Jackets & Vests
```

表达式 {{i < (product.department.length-1) ? '>' : ''}} 表示，只有在我们不是最后一个部门时才使用 '>' 字符。在最后一个部门上，只显示空字符串 ''。

> 这种格式：test ? valueIfTrue : valueIfFalse 被称为三元运算符。

## NgModule 和启动应用

我们必须做的最后一件事是确保为该应用有一个 NgModule 并将其启动：

```
code/how-angular-works/inventory-app/src/app/app.module.ts
1 import { BrowserModule } from "@angular/platform-browser";
2 import { NgModule } from "@angular/core";
3 import { FormsModule } from "@angular/forms";
4
5 import { AppComponent } from "./app.component";
6 import { ProductImageComponent } from "./product-image/product-image.component";
7 import { ProductDepartmentComponent } from "./product-department/product-department.component";
8 import { PriceDisplayComponent } from "./price-display/price-display.component";
9 import { ProductRowComponent } from "./product-row/product-row.component";
10 import { ProductsListComponent } from "./products-list/products-list.component";
11
12 @NgModule({
13   declarations: [
14     AppComponent,
15     ProductImageComponent,
16     ProductDepartmentComponent,
17     PriceDisplayComponent,
18     ProductRowComponent,
19     ProductsListComponent
20   ],
21   imports: [BrowserModule, FormsModule],
22   providers: [],
23   bootstrap: [AppComponent]
24 })
25 export class AppModule {}
```

Angular 提供了一个模块系统，帮助组织我们的代码。与 AngularJS 1.x 不同，在 AngularJS 1.x 中，所有指令本质上都是全局的，而在 Angular 中，您必须指定应用中将使用的哪些组件。

虽然以这种方式进行需要多一些配置，但对于较大的应用来说，这是救命稻草。

在 Angular 中创建新组件时，要使用它们，它们必须可从当前模块访问。也就是说，如果我们想在 AppComponent 模板中使用带有 products-list 选择器的 ProductsListComponent 组件，那么我们需要确保 AppComponent 的模块满足以下条件之一：

- 与 ProductsListComponent 组件在同一模块中，或
- AppComponent 的模块导入包含 ProductsListComponent 的模块

> 请记住，您编写的每个组件必须在一个 NgModule 中声明，然后才能在模板中使用。

在此示例中，我们将 AppComponent、ProductsListComponent 和该应用的所有其他组件都放在一个模块中。这很容易，并且意味着它们都可以“看见”彼此。

请注意，我们告诉 NgModule 我们要使用 AppComponent 进行引导。这意味着 AppComponent 将是顶级组件。

因为我们正在编写浏览器应用，我们还将 BrowserModule 放入 NgModule 的 imports 中。

### 启动应用

要引导此应用，我们在 main.ts 中编写以下内容：

```
code/how-angular-works/inventory-app/src/main.ts

import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';
import { environment } from './environments/environment';

if (environment.production) {
  enableProdMode();
}

platformBrowserDynamic().bootstrapModule(AppModule);
```




此文件的最后一行是引导我们的 AppModule，进而引导我们的 Angular 应用的内容。

由于此应用是使用 angular-cli 编写的，我们可以通过运行 ng serve 来使用 ng 工具运行应用。

话虽如此，要理解那里发生了什么可能有点棘手。当我们使用 ng serve 运行应用时，会发生以下情况：

- ng serve 会查看 .angular-cli.json，该文件指定 main.ts 作为我们的入口点（以及 index.html 作为我们的索引文件）
- main.ts 引导 AppModule
- AppModule 指定 AppComponent 是顶层组件
- ... 然后 AppComponent 渲染我们应用的其余部分！

## 已完成的项目

要试用，请切换到项目目录并输入：

```
npm install
ng serve
```

现在我们拥有构建可运行项目所需的所有部分了！

完成后，它看起来会是这样：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_161_0.png)

已完成的库存应用

现在你可以点击选择特定产品，选中时它会渲染一个漂亮的紫色轮廓。如果你在代码中添加新产品，你会看到它们被渲染出来。

## 部署应用

我们可以像在第一章中部署应用一样部署此应用：

```
ng build --prod
```

然后将 dist 中的文件推送到我们的服务器！

## 关于数据架构的一些话

到此为止，你可能在想，如果我们开始为这个应用添加更多功能，该如何管理数据流。

例如，假设我们想添加一个购物车视图，然后向购物车中添加商品。我们该如何实现这一点？

我们讨论过的唯一工具是发射输出事件。当我们点击添加到购物车时，我们是否只是向上冒泡一个 addedToCart 事件并在根组件中处理？这感觉有点别扭。

数据架构是一个大话题，有很多观点。幸运的是，Angular 足够灵活，可以处理各种数据架构，但这意味着你必须自己决定使用哪种。

在 Angular 1 中，默认选项是双向数据绑定。双向数据绑定非常容易上手：你的控制器拥有数据，你的表单直接操作该数据，你的视图显示数据。

双向数据绑定的问题是，它通常会在整个应用中引起级联效应，并且随着项目的增长，使得追踪数据流变得非常困难。

双向数据绑定的另一个问题是，因为你通过组件传递数据，它通常会强制你的“数据布局树”与你的“DOM 视图树”匹配。在实践中，这两者应该真正分开。

处理这种情况的一种方法是创建一个 ShoppingCartService，它将是一个单例，用于保存购物车中当前商品的列表。当购物车中的商品发生变化时，该服务可以通知任何感兴趣的对象。

这个想法足够简单，但在实践中有很多细节需要解决。

在 Angular 和许多现代 Web 框架（如 React）中，推荐的做法是采用单向数据绑定模式。也就是说，你的数据仅向下流经组件。如果你需要进行更改，你会发射事件，导致更改“在顶部”发生，然后向下传递。

单向数据绑定在开始时可能看起来增加了一些开销，但它节省了大量关于变更检测的复杂性，并使你的系统更易于推理。

幸运的是，有两个主要的竞争者用于管理你的数据架构：

- 1. 使用基于 Observables 的架构，例如 RxJS
- 2. 使用基于 Flux 的架构

稍后在本书中，我们将讨论如何为你的应用实现可扩展的数据架构。目前，尽情享受你的新基于组件的应用带来的乐趣吧！

# 内置指令

## 简介

Angular 提供了一些内置指令，它们是我们添加到 HTML 元素上的属性，用于赋予动态行为。在本章中，我们将介绍每个内置指令，并展示如何使用它们的示例。

到本章结束时，你将能够使用 Angular 提供的基本内置指令。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_164_0.png)

## 如何使用本章

本章不是逐步构建应用，而是对 Angular 内置指令的一次导览。由于我们还在书的早期，我们不会解释每个细节，但会提供大量示例代码。

记住：随时可以参考本章的示例代码以获取完整上下文。

如果你想运行本章中的示例，请查看文件夹 code/build-in-directives 并运行：

```
npm install
npm start
```

然后在浏览器中打开 http://localhost:4200。

## NgIf

当你想根据条件显示或隐藏元素时，使用 ngIf 指令。条件由你传递给指令的表达式的结果决定。

如果表达式的结果返回一个假值，该元素将从 DOM 中移除。

示例如下：

```
<div *ngIf="false">...</div>    <!-- never displayed -->
<div *ngIf="a > b">...</div>    <!-- displayed if a is more than b -->
<div *ngIf="str == 'yes'">...</div> <!-- displayed if str is the string "yes" -->
<div *ngIf="myFunc()">...</div>    <!-- displayed if myFunc returns truthy -->
```

## 给 AngularJS 1.x 用户的注意事项

如果你使用过 AngularJS 1.x，你可能以前用过 ngIf 指令。

你可以将 Angular 版本视为直接替代品。

另一方面，Angular 没有为 ng-show 提供内置替代品。因此，如果你的目标只是更改元素的 CSS 可见性，你应该研究 ngStyle 或 class 指令，它们将在本章后面介绍。

## NgSwitch

有时你需要根据给定条件渲染不同的元素。

当你遇到这种情况时，可以多次使用 ngIf，如下所示：

```
<div class="container">
  <div *ngIf="myVar == 'A'">Var is A</div>
  <div *ngIf="myVar == 'B'">Var is B</div>
  <div *ngIf="myVar == 'A' && myVar == 'B'">Var is something else</div>
</div>
```

但如你所见，当我们想要表达的是一个 else 时，myVar 既不是 A 也不是 B 的场景就显得冗长。

为了说明这种复杂性的增长，假设我们想处理一个新值 c。

为了做到这一点，我们不仅要添加带有 ngIf 的新元素，还要更改最后一个情况：

```
<div class="container">
  <div *ngIf="myVar == 'A'">Var is A</div>
  <div *ngIf="myVar == 'B'">Var is B</div>
  <div *ngIf="myVar == 'C'">Var is C</div>
  <div *ngIf="myVar != 'A' && myVar != 'B' && myVar != 'C'">Var is something else</div>
</div>
```

对于这种情况，Angular 引入了 ngSwitch 指令。

如果你熟悉 switch 语句，那么你会觉得非常亲切。

这个指令背后的想法是相同的：允许对表达式进行一次求值，然后根据该求值结果显示嵌套元素。

一旦我们有了结果，就可以：

- 使用 ngSwitchCase 指令描述已知结果
- 使用 ngSwitchDefault 处理所有其他未知情况

让我们使用这一组新指令重写我们的示例：

```
<div class="container" [ngSwitch]="myVar">
  <div *ngSwitchCase="'A'">Var is A</div>
  <div *ngSwitchCase="'B'">Var is B</div>
  <div *ngSwitchDefault>Var is something else</div>
</div>
```

然后如果我们想处理新值 C，我们插入一行：

```
<div class="container" [ngSwitch]="myVar">
  <div *ngSwitchCase="'A'">Var is A</div>
  <div *ngSwitchCase="'B'">Var is B</div>
  <div *ngSwitchCase="'C'">Var is C</div>
  <div *ngSwitchDefault>Var is something else</div>
</div>
```

我们不需要触碰默认（即回退）条件。

拥有 ngSwitchDefault 元素是可选的。如果我们省略它，当 myVar 未能匹配任何预期值时，将不会渲染任何内容。

你还可以为不同的元素声明相同的 *ngSwitchCase 值，因此你不限于只匹配一次。这是一个示例：



`code/built-in-directives/src/app/ng-switch-example/ng-switch-example.component.html`

```html
1 <H4 class="ui horizontal divider header">
2 Current choice is {{ choice }}
3 </H4>
4 
5 <div class="ui raised segment">
6 <ul [ngSwitch]="choice">
7 <li *ngSwitchCase="'1'">First choice</li>
8 <li *ngSwitchCase="'2'">Second choice</li>
9 <li *ngSwitchCase="'3'">Third choice</li>
10 <li *ngSwitchCase="'4'">Fourth choice</li>
11 <li *ngSwitchCase="'2'">Second choice, again</li>
12 <li *ngSwitchDefault>Default choice</li>
13 </ul>
14 </div>
15 
16 <div style="margin-top: 20px;">
17 <button class="ui primary button" (click)="nextChoice()">
18 Next choice
19 </button>
20 </div>
```

在上面的示例中，当 choice 为 2 时，第二个和第五个 li 元素都会被渲染。

## NgStyle

使用 NgStyle 指令，您可以从 Angular 表达式设置给定 DOM 元素的 CSS 属性。

使用此指令的最简单方法是将 [style.<cssproperty>] 设置为 "value"。例如：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
<div [style.background-color]="'yellow'">
  Uses fixed yellow background
</div>
```

此代码片段使用 NgStyle 指令将 background-color CSS 属性设置为字符串 'yellow'。

设置固定值的另一种方法是使用 NgStyle 属性，并为要设置的每个属性使用键值对，如下所示：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
<div [ngStyle]="{color: 'white', 'background-color': 'blue'}">
  Uses fixed white text on blue background
</div>
```

> 请注意，在 ng-style 规范中，我们在 background-color 周围使用了单引号，但在 color 周围没有。为什么呢？嗯，传递给 ng-style 的参数是一个 JavaScript 对象，color 是一个有效的键，无需加引号。然而，对于 background-color，连字符字符在对象键中是不允许的，除非它是字符串，因此我们必须为其加引号。通常，我会尽可能在对象键中省略引号，只有在不得不加引号时才加引号。

在这里，我们同时设置 color 和 background-color 属性。

但 NgStyle 指令的真正威力在于使用动态值。

在我们的示例中，我们定义了两个输入框和一个应用设置按钮：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
56 <div class="ui input">
57 <input type="text" name="color" value="{{color}}" #colorinput>
58 </div>
59
60 <div class="ui input">
61 <input type="text" name="fontSize" value="{{fontSize}}" #fontinput>
62 </div>
63
64 <button class="ui primary button" (click)="apply(colorinput.value, fontinput.value)">
65 Apply settings
66 </button>
```

然后使用它们的值为三个元素设置 CSS 属性。

在第一个元素上，我们根据输入值设置字体大小：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
21 <div>
22 <span [ngStyle]="{color: 'red'}" [style.font-size.px]="fontSize">
23 red text
24 </span>
25 </div>
```

需要注意的是，在适当的地方必须指定单位。例如，将 font-size 设置为 12 不是有效的 CSS，我们必须指定单位，如 12px 或 1.2em。Angular 提供了一种方便的语法来指定单位：这里我们使用了 [style.font-size.px] 表示法。

.px 后缀表示我们以像素为单位设置 font-size 属性值。您可以轻松地将其替换为 [style.font-size.em] 以使用 em 表示字体大小，或使用 [style.font-size.%] 以百分比表示。

其他两个元素使用 #colorinput 来设置文本和背景颜色：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.html`

```html
33 <h4 class="ui horizontal divider header">
34   ngStyle with object property from variable
35 </h4>
36
37 <div>
38   <span [ngStyle]="{'color: color'}">
39     {{ color }} text
40   </span>
41 </div>
42
43 <h4 class="ui horizontal divider header">
44   style from variable
45 </h4>
46
47 <div [style.background-color]="color"
48     style="'color: white,'">
49     {{ color }} background
50 </div>
```

这样，当我们单击应用设置按钮时，会调用一个方法来设置新值：

`code/built-in-directives/src/app/ng-style-example/ng-style-example.component.ts`

```ts
32 apply(color: string, fontSize: number): void {
33   this.color = color;
34   this.fontSize = fontSize;
35 }
```

这样一来，颜色和字体大小都将使用 NgStyle 指令应用到元素上。

## NgClass

NgClass 指令（在 HTML 模板中由 ngClass 属性表示）允许您动态设置和更改给定 DOM 元素的 CSS 类。

使用此指令的第一种方法是传入一个对象字面量。该对象的键应为类名，值应为真值/假值，以指示是否应用该类。

假设我们有一个名为 bordered 的 CSS 类，它为元素添加虚线黑色边框：

`code/built-in-directives/src/styles.css`

```css
.bordered {
  border: 1px dashed black;
  background-color: #eee;
}
```

让我们添加两个 div 元素：一个始终带有 bordered 类（因此始终有边框），另一个永远不带有它：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
<div [ngClass]="{'bordered': false}">This is never bordered</div>
<div [ngClass]="{'bordered': true}">This is always bordered</div>
```

如预期，这两个 div 的渲染效果如下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_171_0.png)

当然，使用 NgClass 指令使类分配动态化要有用得多。

要使其动态化，我们将变量作为对象值的值，如下所示：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
<div [ngClass]="{'bordered': isBordered}">
  Using object literal. Border [{isBordered ? 'ON' : 'OFF'}]
</div>
```

或者，我们可以在组件中定义一个 classesObj 对象：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.ts`

```ts
3 @Component({
4 selector: 'app-ng-class-example',
5 templateUrl: './ng-class-example.component.html'
6 })
7 export class NgClassExampleComponent implements OnInit {
8 isOrdered: boolean;
9 classesObj: Object;
10 classList: string[];
11
12 constructor() {
13
14 }
15
16 ngOnInit() {
17 this.isOrdered = true;
18 this.classList = ['blue', 'round'];
19 this.toggleBorder();
20 }
21
22 toggleBorder(): void {
23 this.isOrdered = !this.isOrdered;
24 this.classesObj = {
25 bordered: this.isOrdered
26 };
27 }
```

并直接使用该对象：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
9 <div [ngClass]="classesObj">
10 Using object var. Border {{ classesObj.border ? "ON" : "OFF" }}
11 </div>
```

> 再次提醒，当类名包含连字符（如 bordered-box）时要小心。JavaScript 要求带连字符的对象字面量的键必须像字符串一样加引号，如下所示：

```html
<div [ngClass]="{'bordered-box': false}">...</div>
```

我们还可以使用类名列表来指定应添加到元素的类名。为此，我们可以传入一个数组字面量：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
31 <div class="base" [ngClass]="['blue', 'round']">
32 This will always have a blue background and
33 round corners
34 </div>
```

或者将数组值分配给组件中的属性：

```ts
this.classList = ['blue', 'round'];
```

并传入它：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
36 <div class="base" [ngClass]="classList">
37 This is ([ classList.indexOf('blue') > -1 ? "" : "NOT" ]) blue
38 and ([ classList.indexOf('round') > -1 ? "" : "NOT" ]) round
39 </div>
```

在最后一个示例中，[ngClass] 赋值与 HTML class 属性分配的现有值一起工作。

添加到元素的最终类将始终是常规 class HTML 属性提供的类与 [class] 指令评估结果的集合。

在此示例中：

`code/built-in-directives/src/app/ng-class-example/ng-class-example.component.html`

```html
31 <div class="base" [ngClass]="['blue', 'round']">
32 This will always have a blue background and
33 round corners
34 </div>
```





元素将拥有所有三个类：来自 class HTML 属性的 base，以及来自 [class] 赋值的 blue 和 round：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_174_0.png)

来自属性和指令的类

## NgFor

该指令的作用是重复给定的 DOM 元素（或一组 DOM 元素），并在每次迭代时传递数组中的一个元素。

语法是 *ngFor="let item of items"。

- let item 语法指定一个（模板）变量，用于接收 items 数组中的每个元素；
- items 是来自控制器的项集合。

为了说明，我们可以查看代码示例。我们在组件控制器上声明一个城市数组：

```
this.cities = ['Miami', 'Sao Paulo', 'New York'];
```

然后，在我们的模板中可以有以下 HTML 片段：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

<h4 class="ui horizontal divider header">
  Simple list of strings
</h4>

<div class="ui list" *ngFor="let c of cities">
  <div class="item">{{ c }}</div>
</div>
```

它将按预期在 div 中渲染每个城市：

简单的字符串列表

Miami

Sao Paulo

New York

### ngFor 指令用法的结果

我们也可以遍历像这样的对象数组：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.ts

this.people = [
  { name: "Anderson", age: 35, city: 'Sao Paulo' },
  { name: 'John', age: 12, city: 'Miami' },
  { name: 'Peter', age: 22, city: 'New York' }
];
```

然后根据每行数据渲染表格：

```
<h4 class="ui horizontal divider header">
    List of objects
</h4>
<table class="ui celled table">
    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
            <th>City</th>
        </tr>
    </thead>
    <tbody>
        <tr *ngFor="let p of people">
            <td>{{ p.name }}</td>
            <td>{{ p.age }}</td>
            <td>{{ p.city }}</td>
        </tr>
    </tbody>
</table>
```

得到以下结果：

| 姓名 | 年龄 | 城市 |
| :--- | :--- | :--- |
| Anderson | 35 | Sao Paulo |
| John | 12 | Miami |
| Peter | 22 | New York |

### 渲染对象数组

我们也可以处理嵌套数组。如果我们想要按城市拆分的相同表格，可以轻松声明一个新的对象数组：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.ts

this.peopleByCity = [
    {
        city: 'Miami',
        people: [
            { name: 'John', age: 12 },
            { name: 'Angel', age: 22 }
        ],
    },
    {
        city: 'Sao Paulo',
        people: [
            { name: 'Anderson', age: 35 },
            { name: 'Felipe', age: 36 }
        ]
    }
];
```

然后我们可以使用 NgFor 为每个城市渲染一个 h2：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

<div *ngFor="let item of peopleByCity">
<h2 class="ui header">{{ item.city }}</h2>
```

并使用嵌套指令遍历给定城市的人员：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

<table class="ui celled table">
<thead>
<tr>
<th>Name</th>
<th>Age</th>
<th>City</th>
</tr>
</thead>
<tr *ngFor="let p of people">
<td>{{ p.name }}</td>
<td>{{ p.age }}</td>
<td>{{ p.city }}</td>
</tr>
</table>
```

生成以下模板代码：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

28 <h4 class="ui horizontal divider header">
29 Nested data
30 </h4>
31 
32 <div *ngFor="let item of peopleByCity">
33 <h2 class="ui header">{{ item.city }}</h2>
34 
35 <table class="ui celled table">
36 <thead>
37 <tr>
38 <th>Name</th>
<th>Age</th>
</tr>
</thead>
42 
43 <tr *ngFor="let p of item.people">
44 <td>{{ p.name }}</td>
45 <td>{{ p.age }}</td>
</tr>
47 </table>
48 </div>
```

它将为每个城市渲染一个表格：

### 嵌套数据

### 迈阿米

| 姓名 | 年龄 |
| --- | --- |
| John | 12 |
| Angel | 22 |

### 圣保罗

| 姓名 | 年龄 |
| --- | --- |
| Anderson | 35 |
| Felipe | 36 |

渲染嵌套数组

### 获取索引

在遍历数组时，有时我们需要每个项的索引。我们可以通过将语法 `let i = index` 追加到 `ngFor` 指令的值中来获取索引，两者由分号分隔。这样做时，ng2 会将当前索引分配给我们提供的变量（在此例中为变量 `i`）。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_179_0.png)

> 请注意，与 JavaScript 一样，索引始终从零开始。因此，第一个元素的索引为 0，第二个为 1，以此类推...

对我们的第一个示例做一些更改，添加如下的 `let num = index` 片段：

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

53 <div class="ui list" *ngFor="let c of cities; let num = index">
54 <div class="item">{{ num + 1 }} - {{ c }}</div>
55 </div>
```

它将在城市名称前添加位置，如下所示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_180_0.png)

## NgNonBindable

当我们想要告诉 Angular 不要编译或绑定页面的某个特定部分时，我们使用 ngNonBindable。

假设我们想在模板中渲染文本 {{ content }}。通常，该文本将绑定到 content 变量的值，因为我们使用 {{ }} 模板语法。

那么，我们如何渲染确切文本 {{ content }} 呢？我们使用 ngNonBindable 指令。

假设我们想要一个 div 来渲染该 content 变量的内容，并且紧接着我们想通过输出 "<- 这是 {{ content }} 渲染的内容" 来指出这一点，放在变量的实际值旁边。

为此，我们需要使用以下模板：

code/built-in-directives/src/app/ng-non-bindable-example/ng-non-bindable-example.component.html

```
1 <div class="ngNonBindableDemo">
2   <span class="bordered">{{ content }}</span>
3
4   <span class="pre" ngNonBindable>
5   &larr; This is what {{ content }} rendered
6   </span>
7 </div>
```

带有该 ngNonBindable 属性后，ng2 不会在第二个 span 的上下文中进行编译，从而保持其原样：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_181_0.png)

## 结论

Angular 只有少数几个核心指令，但我们可以组合这些简单的片段来创建动态、强大的应用。然而，所有这些指令都帮助我们输出动态数据，但不允许接受用户交互。

在下一章中，我们将学习如何让用户使用表单输入数据。

# Angular 中的表单

## 表单至关重要，表单很复杂

表单可能是 Web 应用程序最关键的方面。虽然我们通常从点击链接或移动鼠标中获得事件，但正是通过 *表单*，我们才能从用户那里获得大部分丰富的数据输入。

表面上看，表单似乎很简单：你创建一个 `input` 标签，用户填写它并点击提交。这有多难呢？

结果是，表单可能非常复杂。原因有以下几点：

- 表单输入旨在修改数据，无论是页面上还是服务器上
- 更改通常需要在页面上的其他位置反映
- 用户在输入内容方面有很大的自由度，因此您需要验证值
- UI 需要明确说明预期和错误（如果有）
- 依赖字段可能具有复杂的逻辑
- 我们希望能够测试表单，而不依赖 DOM 选择器

幸运的是，Angular 提供了工具来帮助解决所有这些问题。

- **表单控件**封装了表单中的输入，并为我们提供可操作的对象
- **验证器**让我们能够以任何想要的方式验证输入
- **观察者**让我们可以监视表单的变化并相应地响应

在本章中，我们将逐步介绍构建表单。我们将从一些简单的表单开始，逐步构建更复杂的逻辑。





## FormControls 和 FormGroups

Angular 表单中的两个基本对象是 FormControl 和 FormGroup。

## FormControl

FormControl 表示一个单一的输入字段 - 它是 Angular 表单中最小的单位。

FormControls 封装了字段的值，以及诸如有效、脏（已更改）或有错误等状态。

例如，下面是我们在 TypeScript 中可能使用 FormControl 的方式：

```
// create a new FormControl with the value "Nate"
let nameControl = new FormControl("Nate");

let name = nameControl.value; // => Nate

// now we can query this control for certain values:
nameControl.errors // => StringMap<string, any> of errors
nameControl.dirty // => false
nameControl.valid // => true
// etc.
```

要构建表单，我们创建 FormControls（以及 FormControl 组），然后向其附加元数据和逻辑。

与 Angular 中的许多事物一样，我们有一个类（本例中为 FormControl），我们通过一个属性（本例中为 formControl）将其附加到 DOM 上。例如，我们的表单中可能有以下内容：

```
<!-- part of some bigger form -->
<input type="text" [formControl]="name" />
```

这将在表单上下文中创建一个新的 FormControl 对象。我们将在下文详细介绍其工作原理。

## FormGroup

大多数表单都有多个字段，因此我们需要一种方法来管理多个 FormControls。如果我们想检查表单的有效性，遍历 FormControl 数组并逐个检查每个 FormControl 的有效性会很麻烦。FormGroup 通过为 FormControl 集合提供包装器接口来解决这个问题。

以下是创建 FormGroup 的方法：

```
let personInfo = new FormGroup({
  firstName: new FormControl("Nate"),
  lastName: new FormControl("Murray"),
  zip: new FormControl("90210")
});
```

FormGroup 和 FormControl 有一个共同的祖先（AbstractControl）。这意味着我们可以像检查单个 FormControl 一样轻松地检查 personInfo 的状态或值：

```
personInfo.value; // -> {
//   firstName: "Nate",
//   lastName: "Murray",
//   zip: "90210"
// }
```

// 现在我们可以查询此控件组的某些值，这些值取决于子 FormControl 的值，具有合理的值：

```
personInfo.errors // -> StringMap<string, any> of errors
personInfo.dirty // -> false
personInfo.valid // -> true
// etc.
```

请注意，当我们尝试从 FormGroup 获取值时，我们收到了一个带有键值对的对象。这是一种非常方便的方式，可以获取表单的完整值集，而无需逐个遍历每个 FormControl。

*42 https://angular.io/docs/ts/latest/api/forms/index/AbstractControl-class.html

## 我们的第一个表单

创建表单有很多组成部分，还有几个重要的我们尚未涉及。让我们直接进入一个完整示例，我会在过程中逐一解释每个部分。

> 您可以在代码下载的 forms/ 目录下找到本节的完整代码清单。

以下是我们即将构建的第一个表单的截图：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_185_0.png)

带有 SKU 的演示表单：简单版本

在我们的虚构应用程序中，我们正在创建一个类似电子商务的网站来列出待售产品。在这个应用中，我们需要存储产品的 SKU，因此让我们创建一个只以 SKU 作为输入字段的简单表单。

> SKU 是“stockkeeping unit”的缩写。它是一个用于唯一标识将在库存中跟踪的产品的术语。当我们谈论 SKU 时，我们指的是一个人类可读的项目 ID。

我们的表单非常简单：我们有一个 sku 的单个输入（带标签）和一个提交按钮。

让我们将此表单转换为一个组件。如果您记得，定义组件有三个部分：

- 配置 @Component() 装饰器
- 创建模板
- 在组件定义类中实现自定义功能

让我们逐一介绍：

### 加载 FormsModule

为了使用新的表单库，我们首先需要确保在 NgModule 中导入表单库。

在 Angular 中使用表单有两种方式，我们将在本章中讨论两者：使用 FormsModule 或使用 ReactiveFormsModule。由于我们将同时使用两者，我们将两者都导入到模块中。为此，我们在引导应用的 app.ts 中执行以下操作：

```typescript
// app.module.ts
import {
  FormsModule,
  ReactiveFormsModule
} from '@angular/forms';

// farther down...

@NgModule({
  declarations: [
    AppComponent,
    DemoFormSkuComponent,
    // ... our declarations here
  ],
  imports: [
    BrowserModule,
    FormsModule, // <-- add this
    ReactiveFormsModule // <-- and this
  ],
  bootstrap: [ AppComponent ]
})
class AppModule {}
```

这确保我们可以在视图中使用表单指令。冒昧提前说明，FormsModule 为我们提供了模板驱动的指令，例如：

- ngModel 和
- NgForm

而 ReactiveFormsModule 为我们提供了响应式驱动的指令，例如

- formControl 和
- ngFormGroup

... 还有更多。我们尚未讨论如何使用这些指令或它们的作用，但我们很快就会讲到。目前，只需知道将 FormsModule 和 ReactiveFormsModule 导入到我们的 NgModule 中意味着我们可以在视图模板中使用该列表中的任何指令，或将它们各自的提供者注入到我们的组件中。

### 响应式表单与模板驱动表单

Angular 允许您以两种不同的方式定义表单：“响应式”或“模板”驱动。您可以在此处⁴查看两种方式的比较。与其描述它们的不同之处，不如向您展示构建表单的不同示例，然后您可以决定哪种适合您的应用程序。

### 简单 SKU 表单：@Component 装饰器

首先，让我们从创建所谓的“模板驱动”表单开始。从我们的组件开始：

```
code/forms/src/app/demo-form-sku/demo-form-sku.component.ts

import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-demo-form-sku',
  templateUrl: './demo-form-sku.component.html',
```

在这里，我们定义了一个名为 app-demo-form-sku 的选择器。如果您记得，选择器告诉 Angular 此组件将绑定到哪些元素。在这种情况下，我们可以通过使用 app-demo-form-sku 标签来使用此组件，如下所示：

```
<app-demo-form-sku></app-demo-form-sku>
```

### 简单 SKU 表单：模板

让我们看看我们的模板：

```
code/forms/src/app/demo-form-sku/demo-form-sku.component.html

<div class="ui raised segment">
  <h2 class="ui header">Demo Form: Sku</h2>
  <form #f="ngForm"
        (ngSubmit)="onSubmit(f.value)"
        class="ui form">

        <div class="field">
          <label for="skuInput">SKU</label>
          <input type="text"
                 id="skuInput"
                 placeholder="SKU"
                 name="sku" ngModel>
        </div>

        <button type="submit" class="ui button">Submit</button>
      </div>
    </div>
```

### form 与 NgForm

现在事情变得有趣了：因为我们导入了 FormsModule，这使得 NgForm 在我们的视图中可用。请记住，每当我们使指令在视图中可用时，它们都会附加到与其选择器匹配的任何元素上。

NgForm 做了一件方便但不明显的事情：它将 form 标签包含在其选择器中（而不是要求您显式添加 ngForm 作为属性）。这意味着，如果您导入了 FormsModule，NgForm 会自动附加到视图中的任何 `<form>` 标签。这非常有用，但可能会令人困惑，因为这发生在幕后。

NgForm 为我们提供了两个重要的功能：

- 一个名为 ngForm 的 FormGroup
- 一个 (ngSubmit) 输出

您可以看到我们在视图的 `<form>` 标签中同时使用了这两者：

```
code/forms/src/app/demo-form-sku/demo-form-sku.component.html

<form #f="ngForm"
      (ngSubmit)="onSubmit(f.value)">
```

首先我们有 #f="ngForm"。#v="thing" 语法表示我们要为此视图创建一个局部变量。

在这里，我们为该视图创建了一个 ngForm 的别名，绑定到变量 #f。ngForm 最初来自哪里？它来自 NgForm 指令。

ngForm 是什么类型的对象？它是一个 FormGroup。这意味着我们可以在视图中将 f 用作 FormGroup。这正是我们在 (ngSubmit) 输出中所做的。




敏锐的读者可能注意到，我刚才在上面说 NgForm 会自动附加到 <form> 标签上（因为默认的 NgForm 选择器），这意味着我们不必添加 ngForm 属性就能使用 NgForm。但在这里，我们将 ngForm 放在一个属性（值）标签中。这是笔误吗？

不，这不是笔误。如果 ngForm 是属性的键，那么我们就是在告诉 Angular 我们想在这个属性上使用 NgForm。在这里，我们在赋值引用时使用 ngForm 作为属性。也就是说，我们表示求值表达式 ngForm 的值应分配给本地模板变量 f。

ngForm 已经在这个元素上了，你可以把它看作是我们“导出”了这个 FormGroup，以便在视图的其他地方引用它。

我们通过语法 (ngSubmit)="onSubmit(f.value)" 绑定到表单的 ngSubmit 动作。

- (ngSubmit) - 来自 NgForm
- onSubmit() - 将在我们的组件定义类中实现（如下）
- f.value - f 是我们上面指定的 FormGroup。而 .value 将返回此 FormGroup 的键/值对

把这一切结合起来，那一行的意思是：“当我提交表单时，在我的组件实例上调用 onSubmit，并将表单的值作为参数传递”。

## input 与 NgModel

在讨论 NgModel 之前，我们先来看看 input 标签中有几个需要注意的地方：

```
<form #f="ngForm"
    (ngSubmit)="onSubmit(f.value)"
    class="ui form">

<div class="field">
    <label for="skuInput">SKU</label>
    <input type="text"
        id="skuInput"
        placeholder="SKU"
        name="sku" ngModel>
</div>
```

- class="ui form" 和 class="field" - 这些类完全是可选的。它们来自 CSS 框架 Semantic UI*。我在一些示例中添加了它们，只是为了给它们加上漂亮的 CSS 外衣，但它们不属于 Angular。
- 标签的 "for" 属性和 input 的 "id" 属性应匹配，符合 W3C 标准**
- 我们将 placeholder 设置为 "SKU"，这只是在输入框为空时向用户提示的内容

ngModel 指令指定了一个名为 ngModel 的选择器。这意味着我们可以通过添加类似 ngModel="whatever" 的属性将其附加到 input 标签上。在这里，我们指定 ngModel 且不带属性值。

在模板中指定 ngModel 有几种不同的方法，这是第一种。当我们使用不带属性值的 ngModel 时，我们指定：

- 单向数据绑定
- 我们希望在这个表单上创建一个名为 sku 的 FormControl（因为 input 标签上的 name 属性）

NgModel 会创建一个新的 FormControl，它会自动添加到父级 FormGroup 中（在这里，即添加到表单上），然后将 DOM 元素绑定到这个新的 FormControl。也就是说，它在视图中的 `input` 标签和 `FormControl` 之间建立关联，关联是通过名称匹配的，在这里是 "sku"。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_192_0.png)

NgModel 与 ngModel：有什么区别？一般来说，当我们使用 PascalCase，如 NgModel 时，我们指定的是类，并引用代码中定义的对象。小写（CamelCase，如 ngModel）来自指令的选择器，仅用于 DOM / 模板中。

还值得指出的是，NgModel 和 FormControl 是分离的对象。NgModel 是你在视图中使用的指令，而 FormControl 是用于表示表单中数据和验证的对象。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_192_1.png)

有时我们希望使用 ngModel 进行双向绑定，就像在 Angular 1 中所做的那样。我们将在本章末尾探讨如何实现这一点。

## Simple SKU Form：组件定义类

现在让我们看看我们的类定义：

```
export class DemoFormSkuComponent implements OnInit {

  constructor() { }

  ngOnInit() {
  }

  onSubmit(form: any): void {
    console.log('you submitted value:', form);
  }
}
```

这里我们的类定义了一个函数：onSubmit。这是表单提交时调用的函数。目前，我们只会将传入的值通过 console.log 输出。

### 试一下！

把所有内容结合起来，我们的代码清单如下：

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-demo-form-sku',
  templateUrl: './demo-form-sku.component.html',
  styles: []
})
export class DemoFormSkuComponent implements OnInit {
  constructor() { }

  ngOnInit() {
  }

  onSubmit(form: any): void {
    console.log('you submitted value:', form);
  }
}
```

以及模板：

```
<div class="ui raised segment">
  <h2 class="ui header">Demo Form: Sku</h2>
  <form #f="ngForm"
    (ngSubmit)="onSubmit(f.value)"
    class="ui form">
    <div class="field">
      <label for="skuInput">SKU</label>
      <input type="text"
        id="skuInput"
        placeholder="SKU"
        name="sku" ngModel>
    </div>
    <button type="submit" class="ui button">Submit</button>
  </form>
</div>
```

如果我们在浏览器中试一下，它看起来是这样的：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_194_0.png)

Demo 表单：SKU - 简单版本，已提交

## 使用 FormBuilder

使用 ngForm 隐式构建我们的 FormControls 和 FormGroups 很方便，但定制选项不多。配置表单更灵活、更常见的方法是使用 FormBuilder。

FormBuilder 是一个名副其实的辅助类，可帮助我们构建表单。如你所记得，表单由 FormControls 和 FormGroups 组成，而 FormBuilder 帮助我们创建它们（你可以把它看作一个“工厂”对象）。

让我们将 FormBuilder 添加到之前的示例中。让我们看看：

- 如何在组件定义类中使用 FormBuilder
- 如何在视图中的表单上使用我们的自定义 FormGroup

### 使用 FormBuilder 的响应式表单

对于这个组件，我们将使用 formGroup 和 formControl 指令，这意味着我们需要导入相应的类。我们首先这样导入它们：

```
import { Component, OnInit } from '@angular/core';
import {
  FormBuilder,
  FormGroup
} from '@angular/forms';
```

### 使用 FormBuilder

我们通过在组件类的构造函数中创建一个参数来注入 FormBuilder：

> “注入”是什么意思？我们之前没有详细讨论过依赖注入（DI）或 DI 与层级树的关系，所以上一句可能不太容易理解。我们会在依赖注入章节中详细讨论依赖注入，如果你想深入了解，可以去那里查看。

从高层次来看，依赖注入是一种告诉 Angular 此组件正常运行所需依赖项的方式。

```
import { Component, OnInit } from '@angular/core';
import {
  FormBuilder,
  FormGroup
} from '@angular/forms';

@Component({
  selector: 'app-demo-form-sku-with-builder',
  templateUrl: './demo-form-sku-with-builder.component.html',
  styles: []
})
export class DemoFormSkuWithBuilderComponent implements OnInit {
  myForm: FormGroup;

  constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'sku': ['ABC123']
    });
  }

  ngOnInit() {
  }

  onSubmit(value: string): void {
    console.log('you submitted value: ', value);
  }
}
```

在注入期间，会创建一个 FormBuilder 实例，我们将其分配给 fb 变量（在构造函数中）。

我们将在 FormBuilder 上使用两个主要函数：

- control - 创建一个新的 FormControl
- group - 创建一个新的 FormGroup

请注意，我们在这个类上设置了一个名为 myForm 的新实例变量。（我们也可以轻松地将其命名为 form，但我想区分我们的 FormGroup 和之前的表单。）




myForm 被类型化为 FormGroup。我们通过调用 fb.group() 来创建一个 FormGroup。.group 接受一个键值对对象，用于指定该组中的 FormControls。

在此示例中，我们正在设置一个名为 sku 的控件，其值为 ["ABC123"] —— 这表示该控件的默认值为 "ABC123"。（你会注意到这是一个数组。这是因为我们稍后会在那里添加更多配置选项。）

现在我们有了 myForm，需要在视图中使用它（即，我们需要将其绑定到表单元素上）。

## 在视图中使用 myForm

我们想要修改 <form> 以使用 myForm。如果你还记得，在上一节中我们说过，当我们使用 FormsModule 时，ngForm 会自动应用于我们。我们还提到过 ngForm 会创建它自己的 FormGroup。不过，在此示例中，我们不想使用外部的 FormGroup。相反，我们想要使用我们通过 FormBuilder 创建的实例变量 myForm。我们该如何做到这一点？

Angular 提供了另一个指令，用于在我们已有现有 FormGroup 时使用：它被称为 FormGroup，我们这样使用它：

```
code:forms/src/app/demo-form-sku-with-builder/demo-form-sku-with-builder.component.html

<h2 class="ui header">Demo Form: Sku with Builder</h2>
<form [formGroup]="myForm"
```

在这里，我们告诉 Angular 我们希望将 myForm 用作此表单的 FormGroup。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_197_0.png)

还记得我们之前说过，当使用 FormsModule 时，NgForm 会自动应用于 <form> 元素吗？有一个例外：NgForm 不会应用于带有 formGroup 的 <form>。

如果你好奇，NgForm 的选择器是：

```
form:not([ngNoForm]):not([formGroup]),ngForm,[ngForm]
```

这意味着你可以通过使用 ngNoForm 属性来拥有一个不应用 NgForm 的表单。

我们还需要修改 onSubmit 以使用 myForm 而不是 f，因为现在是 myForm 拥有我们的配置和值。

为了使其正常工作，我们还需要做最后一件事：将我们的 FormControl 绑定到 input 标签上。

当我们想要将现有的 **FormControl** 绑定到 input 时，我们使用 formControl：

```
code/forms/src/app/demo-form-sku-with-builder/demo-form-sku-with-builder.component.html

8 <label for="skuInput">SKU</label>
9 <input type="text"
10 id="skuInput"
11 placeholder="SKU"
12 [formControl]="myForm.controls['sku']">
```

在这里，我们指示 formControl 指令查看 myForm.controls 并为这个 input 使用现有的 sku FormControl。

## 试一试！

以下是全部内容的样子：

```
code/forms/src/app/demo-form-sku-with-builder/demo-form-sku-with-builder.component.ts

1 import { Component, OnInit } from '@angular/core';
2 import {
3 FormBuilder,
4 FormGroup,
5 } from '@angular/forms';
6
7 @Component({
8 selector: 'app-demo-form-sku-with-builder',
9 templateUrl: './demo-form-sku-with-builder.component.html',
10 styles: []
11 })
12 export class DemoFormSkuWithBuilderComponent implements OnInit {
13 myForm: FormGroup;
14
15 constructor(fb: FormBuilder) {
16 this.myForm = fb.group({
17 'sku': ['ABC123']
18 });
19
20   ngOnInit() {
21   }
22
23   onSubmit(value: string): void {
24     console.log('You submitted value : ', value);
25   }
26
27 }
```

以及模板：

```
code/forms/src/app/demo-form-sku-with-builder/demo-form-sku-with-builder.component.html
1   <div class="ui raised segment">
2     <h2 class="ui header">Demo Form: Sku with Builder</h2>
3     <form [formGroup]="myForm"
4       (ngSubmit)="onSubmit(myForm.value)"
5       class="ui form">
6
7     <div class="field">
8       <label for="skuInput">SKU</label>
9       <input type="text"
10         id="skuInput"
11         placeholder="SKU"
12         [formControl]="myForm.controls['sku']">
13     </div>
14
15     <button type="submit" class="ui button">Submit</button>
16   </form>
17   </div>
```

请记住：

要隐式创建新的 FormGroup 和 FormControls，请使用：

- ngForm and
- ngModel

但要绑定到现有的 FormGroup 和 FormControls，请使用：

- formGroup and
- formControl

## 添加验证

我们的用户不一定总是会输入完全正确格式的数据。如果有人输入了错误格式的数据，我们希望给予反馈，并且不允许提交表单。为此，我们使用验证器。

验证器由 Validators 模块提供，最简单的验证器是 Validators.required，它简单地表示指定字段是必填的，否则该 FormControl 将被视为无效。

要使用验证器，我们需要做两件事：

- 1. 将验证器分配给 FormControl 对象
- 2. 在视图中检查验证器的状态并相应地采取行动

要将验证器分配给 FormControl 对象，我们只需将其作为第二个参数传递给 FormControl 构造函数：

```
let control = new FormControl('sku', Validators.required);
```

或者在我们的情况中，因为我们使用的是 FormBuilder，我们将使用以下语法：code/forms/src/app/demo-form-with-validations-explicit/demo-form-with-validations-explicit.component.ts

```
constructor(fb: FormBuilder) {
  this.myForm = fb.group({
    'sku': ['', Validators.required]
  });

  this.sku = this.myForm.controls['sku'];
}
```

现在我们需要在视图中使用我们的验证。在视图中访问验证值有两种方式：

- 1. 我们可以将 FormControl sku 显式分配给类的实例变量——这更冗长，但在视图中可以轻松访问 FormControl。
- 2. 我们可以在视图中从 myForm 查找 FormControl sku。这在组件定义类中需要较少的工作，但在视图中略显冗长。

为了更清楚地说明这种差异，让我们以两种方式来看这个示例：

### 将 sku FormControl 显式设置为实例变量

以下是我们的表单添加验证后的样子截图：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_201_0.png)

带有验证的演示表单

在视图中处理单个 FormControl 最灵活的方法是将每个 FormControl 设置为组件定义类中的实例变量。以下是我们在类中设置 sku 的方式：

```
code/forms/src/app/demo-form-with-validations-explicit/demo-form-with-validations-explicit.component.ts

export class DemoFormWithValidationsExplicitComponent {
  myForm: FormGroup;
  sku: AbstractControl;

  constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'sku': ['', Validators.required]
    });
    this.sku = this.myForm.controls['sku'];
  }

  onSubmit(value: string): void {
    console.log('you submitted value: ', value);
  }
}
```

请注意：

- 1. 我们在类顶部设置了 sku: AbstractControl，并且
- 2. 我们在使用 FormBuilder 创建 myForm 后分配 this.sku

这很棒，因为这意味着我们可以在组件视图的任何地方引用 sku。缺点是，这样做的话，我们需要为表单中的 **每个字段** 设置一个实例变量。对于大型表单，这可能会变得相当冗长。

现在我们的 sku 已经被验证，我想看看在视图中使用它的四种不同方式：

- 1. 检查整个表单的有效性并显示消息
- 2. 检查单个字段的有效性并显示消息
- 3. 检查单个字段的有效性，如果无效则将字段标红
- 4. 检查单个字段在特定要求下的有效性并显示消息

### 表单消息

我们可以通过查看 myForm.valid 来检查整个表单的有效性：

```
code/forms/src/app/demo-form-with-validations-explicit/demo-form-with-validations-explicit.component.html

<div *ngIf="!myForm.valid">
```

请记住，myForm 是一个 FormGroup，而 FormGroup 只有在所有子 FormControl 也有效时才是有效的。

### 字段消息

如果该字段的 FormControl 无效，我们也可以为特定字段显示一条消息：

```
code/forms/src/app/demo-form-with-validations-explicit/demo-form-with-validations-explicit.component.html

[formControl]="sku"
<div *ngIf="!sku.valid"
class="ui error message">SKU is invalid</div>
<div *ngIf="sku.hasError('required')"
```

### 字段着色

我使用的是 Semantic UI CSS 框架的 CSS 类 .error，这意味着如果我将 error 类添加到 <div class="field">，它将显示带有红色边框的 input 标签。

为此，我们可以使用属性语法来设置条件类：

```
code/forms/src/app/demo-form-with-validations-explicit/demo-form-with-validations-explicit.component.html

<div class="field"
[class.error]="!sku.valid && sku.touched">
```

请注意，这里设置 .error 类有两个条件：我们正在检查 !sku.valid 和 sku.touched。其想法是，只有当用户尝试编辑表单（“触碰”过它）并且现在无效时，我们才想显示错误状态。

要试试这个，请在 input 标签中输入一些数据，然后删除字段的内容。





## 特定验证

表单字段可能因多种原因而无效。我们通常希望根据验证失败的原因显示不同的消息。

要查找特定的验证失败，我们使用 hasError 方法：

```
code/forms/src/app/demo-form-with-validations-explicit/demo-form-with-validations-explicit.component.html

<div *ngIf="sku.hasError('required')"
 class="ui error message">SKU is required</div>
```

请注意，hasError 定义在 FormControl 和 FormGroup 上。这意味着你可以传递第二个 path 参数，从 FormGroup 中查找特定字段。例如，我们可以将前面的示例写成：

```
<div *ngIf="myForm.hasError('required', 'sku')"
 class="error">SKU is required</div>
```

## 综合示例

以下是带有验证的完整表单代码清单，其中 FormControl 设置为实例变量：

```
code/forms/src/app/demo-form-with-validations-explicit/demo-form-with-validations-explicit.component.ts

import { Component } from '@angular/core';
import {
    FormBuilder,
    FormGroup,
    Validators,
    AbstractControl
} from '@angular/forms';

@Component({
    selector: 'app-demo-form-with-validations-explicit',
    templateUrl: './demo-form-with-validations-explicit.component.html',
    styles: []
})
export class DemoFormWithValidationsExplicitComponent {
    myForm: FormGroup;
    sku: AbstractControl;

    constructor(fb: FormBuilder) {
      this.myForm = fb.group({
        'sku': ['', Validators.required]
      });

      this.sku = this.myForm.controls['sku'];
    }

    onSubmit(value: string): void {
      console.log('you submitted value: ', value);
    }
}
```

以及模板：

```
code/forms/src/app/demo-form-with-validations-explicit/demo-form-with-validations-explicit.component.html

<div class="ui raised segment">
  <h2 class="ui header">Demo Form: with validations (explicit)</h2>
  <form [formGroup]="myForm"
    (ngSubmit)="onSubmit(myForm.value)"
    class="ui form"
    [class.error]="!myForm.valid && myForm.touched">
    <div class="field"
      [class.error]="!sku.valid && sku.touched">
      <label for="skuInput">SKU</label>
      <input type="text"
        id="skuInput"
        placeholder="SKU"
        [formControl]="sku">
      <div *ngIf="!sku.valid">SKU is invalid</div>
      <div *ngIf="sku.hasError('required')"
        class="ui error message">SKU is required</div>
    </div>
    <div *ngIf="!myForm.valid"
      class="ui error message">Form is invalid</div>
    <button type="submit" class="ui button">Submit</button>
  </form>
</div>
```

## 移除 sku 实例变量

在上面的示例中，我们将 sku: AbstractControl 设置为实例变量。我们通常不希望为每个 AbstractControl 创建实例变量，那么在没有实例变量的情况下，如何在视图中引用这个 FormControl 呢？

相反，我们可以使用 myForm.controls 属性，如下所示：

```
code/forms/src/app/demo-form-with-validations-shorthand/demo-form-with-validations-shorthand.component.html

<label for="skuInput">SKU</label>
<input type="text"
 id="skuInput"
 placeholder="SKU"
 [formControl]="myForm.controls['sku']">
<div *ngIf="myForm.controls['sku'].invalid"
 class="ui error message">SKU is invalid</div>
<div *ngIf="myForm.controls['sku'].hasError('required')"
 class="ui error message">SKU is required</div>
```

这样我们就可以访问 sku 控件，而无需将其显式添加为组件类上的实例变量。

> 我们使用了括号表示法，例如 myForm.controls['sku']。我们也可以使用点表示法，例如 myForm.controls.sku。一般来说，请注意，如果使用点表示法且对象未正确类型化，TypeScript 可能会发出警告（但这里不是问题）。

## 自定义验证

我们通常希望编写自己的自定义验证。让我们看看如何做到这一点。

要了解验证器的实现方式，让我们来看看 Angular 核心源代码中的 Validators.required：

```
export class Validators {
  static required(c: FormControl): StringMap<string, boolean> {
    return isBlank(c.value) || c.value == "" ? {"required": true} : null;
  }
}
```

验证器：- 以 FormControl 作为输入 - 返回一个 StringMap<string, boolean>，其中键是“错误代码”，如果验证失败则值为 true

## 编写验证器

假设我们对 sku 有特定要求。例如，假设我们的 sku 需要以 123 开头。我们可以这样编写验证器：

```
code/forms/src/app/demo-form-with-custom-validation/demo-form-with-custom-validation.component.ts

function skuValidator(control: FormControl): { [s: string]: boolean } {
  if (control.value.match(/^123/)) {
    return {invalidSku: true};
  }
}
```

如果输入（control.value）不以 123 开头，此验证器将返回错误代码 invalidSku。

## 将验证器分配给 FormControl

现在我们需要将验证器添加到 FormControl 中。但是有一个小问题：sku 上已经有一个验证器了。我们如何向单个字段添加多个验证器？

为此，我们使用 Validators.compose：

```
code/forms/src/app/demo-form-with-custom-validation/demo-form-with-custom-validation.component.ts

constructor(fb: FormBuilder) {
  this.myForm = fb.group({
    'sku': ['', Validators.compose([
      Validators.required, skuValidator])]
  });
}
```

Validators.compose 包装我们的两个验证器，并允许我们将它们都分配给 FormControl。除非两个验证都有效，否则 FormControl 无效。

现在我们可以在视图中使用新的验证器了：

```
code/forms/src/app/demo-form-with-custom-validation/demo-form-with-custom-validation.component.html

<div *ngIf="sku.hasError('invalidSku')"
  class="ui error message">SKU must begin with <span>123</span></div>
```

> 请注意，在本节中，我使用“显式”表示法为每个 FormControl 添加实例变量。这意味着在本节的视图中，sku 指的是一个 FormControl。

如果你运行示例代码，你会注意到一个有趣的地方：如果你在字段中输入内容，required 验证将被满足，但 invalidSku 验证可能不会。这很棒——这意味着我们可以部分验证字段并显示相应的消息。

## 监听变化

迄今为止，我们只在提交表单时通过调用 onSubmit 从表单中提取值。但通常我们希望监听控件上的任何值变化。

FormGroup 和 FormControl 都有一个 EventEmitter，我们可以使用它来观察变化。

EventEmitter 是一个 Observable，这意味着它符合用于监听变化的定义规范。如果你对 Observable 规范感兴趣，可以在此处找到它：

https://github.com/husain/observable-spec

要监听控件上的变化，我们：

- 1. 通过调用 control.valueChanges 获取 EventEmitter 的访问权限。然后我们
- 2. 使用 .subscribe 方法添加观察者

这是一个示例：

```
code/forms/src/app/demo-form-with-events/demo-form-with-events.component.ts

constructor(fb: FormBuilder) {
  this.myForm = fb.group({
    'sku': ['', Validators.required]
  });

  this.sku = this.myForm.controls['sku'];

  this.sku.valueChanges.subscribe(
    (value: string) => {
      console.log('sku changed to:', value);
    }
  );

  this.myForm.valueChanges.subscribe(
    (form: any) => {
      console.log('form changed to:', form);
    }
  );
}
```

在这里，我们观察两个独立的事件：sku 字段的变化和整个表单的变化。

我们传入的 observable 是一个只有一个键 next 的对象（你可以传入其他键，但现在我们不需要担心那些）。next 是我们希望在值变化时用新值调用的函数。

如果我们在文本框中输入 'k'，我们将在控制台中看到：

```
sku changed to: k
form changed to: Object {sku: "k"}
sku changed to: kj
form changed to: Object {sku: "kj"}
```

如你所见，每次按键都会导致控件发生变化，因此我们的 observable 会被触发。当我们观察单个 FormControl 时，我们会收到一个值（例如 kj），但当我们观察整个表单时，我们会得到一个键值对对象（例如 {sku: "kj"}）。

## ngModel

ngModel 是一个特殊的指令：它将模型绑定到表单。ngModel 的特殊之处在于它模拟了双向数据绑定。

双向数据绑定几乎总是比单向数据绑定更复杂、更难以推理。Angular 通常构建为数据单向流动：自上而下。但是，在表单方面，有时选择双向绑定会更容易。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_210_0.png)

> 仅仅因为你过去在 Angular 1 中使用过 ng-model，就不要急于立即使用 ngModel。有充分的理由避免使用双向数据绑定。当然，ngModel 非常方便，但请注意，我们不一定像在 Angular 1 中那样依赖双向数据绑定。

让我们稍微修改一下表单，假设我们想要输入 productName。我们将使用 ngModel 使组件实例变量与视图保持同步。

首先，这是我们的组件定义类：



```
code/forms/src/app/demo-form-ng-model/demo-form-ng-model.component.ts

export class DemoFormNgModelComponent {
  productName: string;

  constructor() {
    this.productName = "ng-book: The Complete Guide to Angular"
  }

  onSubmit(value: string): void {
    console.log('You submitted value : ', value);
  }
}
```

请注意，我们只是将 `productName : string` 存储为实例变量。

接下来，让我们在 input 标签上使用 ngModel：

```
code/forms/src/app/demo-form-ng-model/demo-form-ng-model.component.html

<label for="productNameInput">Product Name</label>
<input type="text"
  id="productNameInput"
  placeholder="Product Name"
  name="productName"
  [(ngModel)]="productName">
```

现在请注意一点 - ngModel 的语法很有趣：我们在 ngModel 属性周围同时使用了方括号和圆括号！其意图是表明我们同时使用了输入 [] 方括号和输出 () 圆括号。这是双向绑定的一个标志。

最后，让我们在视图中显示 productName 值：

```
code/forms/src/app/demo-form-ng-model/demo-form-ng-model.component.html

<div class="ui info message">
  The product name is: {{productName}}
</div>
```

效果如下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_212_0.png)

带 ngModel 的演示表单

简单！

## 总结

表单有很多活动部件，但 Angular 使其变得相当简单。一旦你掌握了如何使用 FormGroups、FormControls 和 Validations，之后就很容易了！

# 依赖注入

随着程序规模的增长，应用的各部分需要与其他模块通信。当模块 A 需要模块 B 才能运行时，我们说 B 是 A 的 *依赖*。

获取依赖最常见的方法之一就是简单地 *导入* 文件。例如，在这个假设的模块中，我们可能会这样做：

```
// in A.ts
import { B } from "B"; // a dependency!

B.foo(); // using B
```

在许多情况下，简单地 *导入* 代码就足够了，但有时我们需要以更复杂的方式提供依赖。例如，我们可能希望：

- * 在测试期间将 B 的实现替换为 MockB
- * 在整个应用中共享 B 类的 *单个实例*（例如，*单例* 模式）
- * 每次使用 B 类时都创建一个 *新实例*（例如，*工厂* 模式）

依赖注入可以解决这些问题。

依赖注入（DI）是一种系统，用于使程序的各部分能够被程序的其他部分访问，并且我们可以配置这种访问方式。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_213_0.png)

思考“注入器”的一种方式是将其视为 *new* 运算符的替代品。也就是说，不使用语言提供的 *new* 运算符，依赖注入让我们配置对象 *如何* 创建。

依赖注入一词既用于描述一种设计模式（在许多不同的框架中使用），也用于描述内置于 Angular 中的 DI 的 *特定实现*。

使用依赖注入的主要好处是，客户端组件不需要知道 **_如何创建依赖_**。客户端组件只需要知道如何 **_交互_** 这些依赖。这都非常抽象，所以让我们深入代码。

## 如何使用本章

本章是 Angular DI 系统和概念的导览。你可以在 code/dependency-injection 中找到本章的代码。

阅读本章时，请切换到项目目录并运行以下命令来运行演示项目：

```
npm install npm start
```

作为预览，要使依赖注入工作，需要在 NgModules 中进行配置。起初，要弄清楚“事物从哪里来”可能会有点令人困惑。

示例代码包含完整的、可运行的示例及其所有上下文。因此，如果你感到迷失，我们鼓励你在阅读本章的同时查看示例代码。

## 注入示例：PriceService

让我们想象一下，我们正在构建一个商店，其中有产品，我们需要计算该产品在销售税后的最终价格。为了计算该产品的完整价格，我们使用一个 PriceService，它将以下内容作为输入：

- * 产品的基础价格和
- * 我们要销售到的州。

然后返回该产品的最终价格，加上税：

```
export class PriceService {
constructor() { }

calculateTotalPrice(basePrice: number, state: string) {
// e.g. Ignore that in our "real" application we're
// accessing a real database of state sales tax amounts
const tax = Math.random();

return basePrice + tax;
}
}

```

在这个服务中，calculateTotalPrice 函数将获取产品的 basePrice 和州，并返回产品的总价格。

假设我们想在 Product 模型上使用此服务。没有依赖注入时，它可能如下所示：

```
import { PriceService } from './price.service';

export class Product {
service: PriceService;
basePrice: number;

constructor(basePrice: number) {
this.service = new PriceService(); // <-- create directly ("hardcoded")
this.basePrice = basePrice;
}

totalPrice(state: string) {
return this.service.calculateTotalPrice(this.basePrice, state);
}
}

```

现在想象我们需要为这个 Product 类编写测试。我们可以这样写测试：

```
import { Product } from './product';
describe('Product', () => {
  let product;
  beforeEach(() => {
    product = new Product(11);
  });
  describe('price', () => {
    it('is calculated based on the basePrice and the state', () => {
      expect(product.totalPrice('FL')).toBe(11.66); // --- hmmm
    });
  });
});
```

这个测试的问题是，我们实际上不知道佛罗里达州（'FL'）的税率确切值是多少。即使我们通过调用 API 或调用数据库以“真实”方式实现了 PriceService，我们也面临以下问题：

- API 需要可用（或数据库需要运行）并且
- 我们需要知道编写测试时佛罗里达州的准确税率。

如果我们想在不依赖外部资源的情况下测试 Product 的 price 方法，该怎么办？在这种情况下，我们通常会模拟 PriceService。例如，如果我们知道 PriceService 的接口，我们可以编写一个 MockPriceService，它将始终给出可预测的计算（且不依赖数据库或 API）。

这是 IPriceService 的接口：

```
export interface IPriceService {
  calculateTotalPrice(basePrice: number, state: string): number;
}
```

这个接口只定义一个函数：calculateTotalPrice。现在我们可以编写一个符合此接口的 MockPriceService，我们将仅在测试中使用它：

```
code/dependency-injection/src/app/price-service-demo/price.service.mock.ts

import { IPriceService } from './price-service.interface';
export class MockPriceService implements IPriceService {
  calculateTotalPrice(basePrice: number, state: string) {
    if (state === 'FL') {
      return basePrice + 0.66; // it's always 66 cents!
    }
    return basePrice;
  }
}
```

现在，仅仅因为我们编写了 MockPriceService 并不意味着我们的 Product 会使用它。为了使用此服务，我们需要修改 Product 类：

```
code/dependency-injection/src/app/price-service-demo/product.model.ts

import { IPriceService } from './price-service.interface';
export class Product {
  service: IPriceService;
  basePrice: number;
  constructor(service: IPriceService, basePrice: number) {
    this.service = service; // <-- passed in as an argument!
    this.basePrice = basePrice;
  }
  totalPrice(state: string) {
    return this.service.calculateTotalPrice(this.basePrice, state);
  }
}
```

现在，在创建 Product 时，使用 Product 类的客户端负责决定将哪个具体的 PriceService 实现提供给新实例。

有了这个更改，我们可以稍微调整测试，摆脱对不可预测的 PriceService 的依赖：



```
code/dependency-injection/src/app/price-service-demo/product.spec.ts
import { Product } from './product.model';
import { MockPriceService } from './price.service.mock';
describe('Product', () => {
  let product;

  beforeEach(() => {
    const service = new MockPriceService();
    product = new Product(service, 11.00);
  });

describe('price', () => {
  it('is calculated based on the basePrice and the state', () => {
    expect(product.totalPrice('FL')).toBe(11.66);
  });
});
});
```

我们还获得了额外的好处，即有信心我们正在孤立地测试 Product 类。也就是说，我们确保我们的类与一个可预测的依赖项一起工作。

虽然可预测性很好，但每次想要一个新 Product 时都要传递服务的具体实现，这有点麻烦。幸运的是，Angular 的 DI 库也能帮我们解决这个问题。下文将详细介绍。

在 Angular 的 DI 系统中，我们不是直接导入并创建类的新实例，而是会：

- 将“依赖项”注册到 Angular
- 描述如何注入依赖项
- 注入依赖项

这种模式的一个好处是，依赖项的实现可以在运行时替换（如上面的模拟示例所示）。但另一个显著的好处是，我们可以配置如何创建依赖项。

也就是说，在程序范围的服务中，我们通常希望只有一个实例，即单例。使用 DI，我们可以轻松配置单例。

DI 的第三个用例是用于配置或环境特定的变量。例如，我们可能会定义一个“常量” API_URL，但在生产环境和开发环境中注入不同的值。

让我们学习如何创建自己的服务以及注入它们的不同方式。

## 依赖注入部分

要注册一个依赖项，我们必须将其**绑定**到能够**标识该依赖项**的某个东西上。这种标识称为依赖项**令牌**。例如，如果我们想注册 API 的 URL，可以使用字符串 `API_URL` 作为令牌。同样，如果我们注册一个类，可以使用类本身作为其**令牌**，如下文所示。

Angular 中的依赖注入包含三个部分：

- **提供者**（通常也称为绑定）将 _令牌_（可以是字符串或类）映射到依赖项列表。它告诉 Angular 如何根据令牌创建对象。
- **注入器** 保存一组绑定，负责解析依赖项并在创建对象时将其注入
- **依赖项** 是被注入的内容

我们可以将每个部分的角色理解为下图所示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_219_0.png)

思考这个问题的一种方式是，当我们配置 DI 时，我们指定**注入什么**以及**如何解析**。

## 使用 Injector 进行实验

在上面的 Product 和 PriceService 示例中，我们使用 new 运算符**手动**创建了 PriceService。这模拟了 Angular 本身所做的操作。

Angular 使用一个 *注入器* 来**解析**依赖项并**创建实例**。这在幕后为我们完成，但作为练习，探索正在发生的事情很有用。手动使用注入器可以启发我们，因为我们可以看到 Angular 在幕后为我们做了什么。

让我们在组件中**手动使用注入器**来解析和创建服务。（在手动解析依赖项后，我们将展示注入依赖项的典型、简单方法。）

服务的常见用例之一是拥有一个“全局”单例对象。例如，我们可能有一个 UserService，其中包含当前登录用户的信息。许多不同的组件都希望基于当前用户进行逻辑处理，因此这是服务的一个很好用例。

下面是一个基本的 UserService，它将用户对象作为属性存储：

```
code/dependency-injection/src/app/services/user.service.ts
import { Injectable } from '@angular/core';

@Injectable()
export class UserService {
  user: any;

  setUser(newUser) {
    this.user = newUser;
  }

  getUser(): any {
    return this.user;
  }
}
```

假设我们想创建一个玩具登录表单：

```
code/dependency-injection/src/app/user-demo/user-demo.component.html
1 <div>
2
3 *<p
4 *ngIf="userName"
5 class="welcome">
6 Welcome: {{ userName }}!
7 </p>
8 <button
9 (click)="signIn()"
10 class="ui button"
11 >Sign In
12 </button>
13 </div>
```

上面，我们点击“Sign In”按钮来调用 signIn() 函数（我们稍后将定义它）。如果我们有 userName，将显示问候语。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_221_0.png)

## 简单的登录按钮

现在让我们通过直接使用注入器在组件中实现此功能。

## code/dependency-injection/src/app/user-demo/user-demo.injector.component.ts

```
import {
  Component,
  ReflectiveInjector
} from '@angular/core';

import { UserService } from './../services/user.service';

@Component({
  selector: 'app-injector-demo',
  templateUrl: './user-demo.component.html',
  styleUrls: ['./user-demo.component.css']
})
export class UserDemoInjectorComponent {
  userName: string;
  userService: UserService;

  constructor() {
    // Create an _injector_ and ask for it to resolve and create a UserService
    const injector = any ReflectiveInjector.resolveAndCreate([UserService]);

    // // use the injector to **get the instance** of the UserService
    this.userService = injector.get(UserService);
  }

  signIn(): void {
    // when we sign in, set the user
    // this mimics filling out a login form
    this.userService.setUser({
      name: 'Nate Murray'
    });
  }

  // now **read** the user name from the service
  this.userName = this.userService.getUser().name;
  console.log('User name is: ', this.userName);
}
```

这是一个基本组件：我们有一个选择器、模板和 CSS。请注意，我们有两个属性：userName，它保存当前登录用户的名称；userService，它保存对 UserService 的引用。

在组件的构造函数中，我们使用 ReflectiveInjector 的一个名为 resolveAndCreate 的静态方法。该方法负责创建一个新的注入器。我们传入的参数是一个数组，包含我们希望这个新注入器知道的所有可注入内容。在我们的例子中，我们只是希望它了解 UserService 可注入内容。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_223_0.png)

ReflectiveInjector 是 Injector 的一个具体实现，它使用反射来查找正确的参数类型。虽然可能存在其他注入器，但 ReflectiveInjector 是我们在大多数应用中将使用的“正常”注入器。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_223_1.png)

已登录

## 使用 NgModule 提供依赖项

虽然直接查看注入器是如何创建的很有趣，但这不是我们使用注入的典型方式。相反，我们通常会做的是

- 使用 NgModule 注册我们要注入的内容——这些称为 providers
- 使用装饰器（通常在构造函数上）来指定我们要注入的内容

通过这两个步骤，Angular 将管理创建注入器和解析依赖项。

让我们将 UserService 转换为整个应用中可作为单例注入的服务。首先，我们将把它添加到 NgModule 的 providers 键中：

```
code/dependency-injection/src/app/user-demo/user-demo.module.ts

import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';

// imported here
import { UserService } from './services/user.service';

@NgModule({
  imports: [
    CommonModule
  ],
  providers: [
    UserService // <-- added right here
  ],
  declarations: []
})
export class UserDemoModule { }
```

现在我们可以这样将 UserService 注入到组件中：

```
code/dependency-injection/src/app/user-demo/user-demo.component.ts

import { Component, OnInit } from '@angular/core';
import { UserService } from './services/user.service';

@Component({
  selector: 'app-user-demo',
  templateUrl: './user-demo.component.html',
  styleUrls: ['./user-demo.component.css']
})
export class UserDemoComponent {
  userName: string;
  // removed 'userService' because of constructor shorthand below
```





```
// Angular will inject the singleton instance of 'UserService' here.
// We set it as a property with 'private'.
constructor(private userService: UserService) {
// empty because we don't have to do anything else!
}

// below is the same...
signIn(): void {
// when we sign in, set the user
// this mimics filling out a login form
this.userService.setUser({
name: 'Nate Murray'
});

// now **read** the user name from the service
this.userName = this.userService.getUser().name;
console.log('User name is: ', this.userName);
}
```

请注意，在上面的构造函数中，我们将 userService: UserService 作为参数传递给了 UserDemoComponent。当此组件在我们的页面上创建时，**Angular 将解析并注入 UserService 单例**。此举的好处在于，由于 Angular 正在管理该实例，我们无需亲自处理。每个注入 UserService 的类都将接收到同一个单例。

## 提供程序是关键

需要知道的是，当我们将 UserService 放在 UserDemoComponent 的构造函数中时，Angular 知道要注入什么（以及如何注入）**因为我们在 NgModule 的 providers 键中列出了 UserService**。

它不会注入任意类。要使依赖注入（DI）工作，你**必须**配置一个 NgModule。

我们一直在讨论单例服务，但我们可以以许多其他方式注入内容。让我们来看看。

### 提供程序

在 Angular 中，我们可以通过多种方式配置注入依赖项的解析。例如，我们可以：

- 注入一个类的（单例）实例（如我们所见）
- 注入一个值
- 调用任何函数并注入该函数的返回值

让我们详细了解如何创建每一个：

### 使用类

如我们所讨论的，注入类的单例实例可能是最常见的注入类型。

当我们像这样将类本身放入 providers 列表中时：

```
providers: [UserService];
```

这告诉 Angular，每当注入 UserService 时，我们都希望提供 UserService 的单例实例。由于这种模式非常常见，单独的类实际上是以下等效配置的简写表示法：

```
providers: [{ provide: UserService, useClass: UserService }];
```

值得注意的是，带有 provide 的对象配置包含两个键，provide 是我们用来标识注入的令牌，而第二个 useClass 是注入的方式和内容。

在这里，我们将 UserService 类映射到 UserService 令牌。在这种情况下，类名和令牌匹配。这是常见情况，但请注意，令牌和注入的内容不需要具有相同的名称。

如我们上面所见，在这种情况下，注入器会在幕后创建一个单例，并且每次我们注入它时都会返回同一个实例。当然，第一次注入时，单例尚未实例化，因此在首次创建 UserService 实例时，DI 系统会触发类构造函数方法。

### 使用值

使用 DI 的另一种方式是提供一个值，很像我们可能会使用全局常量。例如，我们可能会根据环境配置 API 端点 URL。

为此，在我们的 NgModule providers 中，我们使用 useValue 键：

```
providers: [{ provide: "API_URL", useValue: "http://my.api.com/v1" }];
```

上面，对于 provide 令牌，我们使用的是字符串 API_URL。如果我们为 provide 值使用字符串，Angular 无法通过类型推断我们正在解析哪个依赖项。例如，我们不能写：

```
// doesn't work - anti-example
export class AnalyticsDemoComponent {
  constructor(@apiUrl: "API_URL") {
    // <--- this isn't a type, just a string
    // ---- this isn't a type, just a string
    // if we put 'string' that is ambiguous
  }
}
```

那我们能做什么呢？在这种情况下，我们将使用 @Inject() 装饰器，如下所示：

```
import { Inject } from "@angular/core";
export class AnalyticsDemoComponent {
  constructor(@Inject("API_URL") apiUrl: string) {
    // works! do something w/ apiUrl
  }
}
```

现在我们知道如何使用 useValue 处理简单值，以及如何使用 useClass 处理单例类，我们准备好讨论更高级的情况了：使用工厂编写可配置服务。

### 可配置服务

在 UserService 的情况下，构造函数不需要任何参数。但是，如果服务的构造函数需要参数会怎样呢？我们可以通过使用工厂来实现这一点，工厂是一个在注入时可以返回任何对象的函数。

例如，假设我们正在编写一个用于记录用户分析（即，记录用户在页面上执行的操作事件）的库。在这种情况下，我们希望有一个 AnalyticsService，但有个条件：AnalyticsService 应该定义记录事件的接口，但不定义处理事件的实现。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_228_0.png)

### 在事件上跟踪分析

例如，我们的用户可能希望使用 Google Analytics 记录这些指标，或者他们可能希望使用 Optimizely 或其他内部解决方案。让我们编写一个可注入的 AnalyticsService，它可以接受实现配置。

首先，几个定义。让我们定义一个 Metric：

```
code/dependency-injection/src/app/analytics-demo/analytics-demo.interface.ts

export interface Metric {
  eventName: string;
  scope: string;
}
```

Metric 将存储 eventName 和 scope。例如，当用户 nate 登录时，eventName 可以是 loggedIn，而 scope 将是 nate。

```
// just an example
let metric: Metric = {
  eventName: "loggedIn",
  scope: "nate"
};
```

理论上，我们可以通过统计 eventName 为 loggedIn 的事件数量来计算用户登录次数，并通过统计用户 nate 的 loggedIn 事件来计算特定用户 nate 登录的次数。

我们还需要定义分析实现的样子：

```
code/dependency-injection/src/app/analytics-demo/analytics-demo.interface.ts

export interface AnalyticsImplementation {
  recordEvent(metric: Metric): void;
}
```

在这里，我们定义了一个 AnalyticsImplementation 接口，它具有一个函数：recordEvent，它接受一个 Metric 作为参数。

现在让我们定义 AnalyticsService：

```
code/dependency-injection/src/app/services/analytics.service.ts

import { Injectable } from '@angular/core';
import {
  Metric,
  AnalyticsImplementation
} from './../../analytics-demo/analytics-demo.interface';

@Injectable()
export class AnalyticsService {
  constructor(private implementation: AnalyticsImplementation) {
  }

  record(metric: Metric): void {
    this.implementation.recordEvent(metric);
  }
}
```

如上，我们的 AnalyticsService 定义了一个方法：record，它接受一个 Metric 并将其传递给实现。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_230_0.png)

当然，这个 AnalyticsService 有点简单，在这种情况下，我们可能不需要这种间接层。但是，同样的模式可以用于更高级的 AnalyticsService 的情况。例如，我们可以添加中间件或向多个实现广播。

注意它的构造函数方法接受一个参数吗？如果我们尝试使用“常规”的 useClass 注入机制，我们会在浏览器中看到类似这样的错误：

> 无法解析 AnalyticsService 的所有参数。

这是因为我们没有为构造函数提供注入器所需的实现。为了解决这个问题，我们需要将提供程序配置为使用工厂。

### 使用工厂

因此，要使用我们的 AnalyticsService，我们需要：

- 创建一个符合 AnalyticsImplementation 的实现，以及
- 使用 useFactory 将其添加到 providers 中

具体做法如下：

```
code/dependency-injection/src/app/analytics-demo/analytics-demo.module.1.ts

import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import {
  Metric,
  AnalyticsImplementation
} from './analytics-demo.interface';
import { AnalyticsService } from './services/analytics.service';

@NgModule({
  imports: [
    CommonModule
  ],
  providers: [
    {
    // 'AnalyticsService' is the _token_ we use to inject
    // note, the token is the class, but it's just used as an identifier!
    provide: AnalyticsService,
    // useFactory is a function - whatever is returned from this function
    // will be injected
    useFactory() {
      // create an implementation that will log the event
      const loggingImplementation: AnalyticsImplementation = {
        recordEvent: (metric: Metric): void => {
          console.log('The metric is:', metric);
        },
      };

      // create our new 'AnalyticsService' with the implementation
      return new AnalyticsService(loggingImplementation);
    }
  ]
})
```





```
33   }
34   ],
35   declarations: []
36 })
37 export class AnalyticsDemoModule {}
```

这里在 providers 中我们使用如下语法：

```
providers: [
  { provide: AnalyticsService, useFactory: () => ... }
]
```

useFactory 接受一个函数，该函数返回的任何内容都会被注入。

还要注意，我们提供了 AnalyticsService。同样，当我们以这种方式使用 provide 时，我们使用类 AnalyticsService 作为要注入内容的识别标记。（如果你想让人困惑，可以使用一个完全独立的类，或者不那么令人困惑地，使用一个字符串。）

在 useFactory 中，我们创建了一个具有一个函数 recordEvent 的 AnalyticsImplementation 对象。recordEvent 是我们理论上可以配置记录事件时发生什么的地方。同样，在实际应用中，这可能会将事件发送到 Google Analytics 或自定义事件日志软件。

最后，我们实例化我们的 AnalyticsService 并返回它。

## 工厂依赖

使用工厂是创建可注入对象最强大的方式，因为我们可以在工厂函数中做任何想做的事情。有时我们的工厂函数会有自己的依赖项。

假设我们想要配置我们的 AnalyticsImplementation 以向特定 URL 发出 HTTP 请求。为此，我们需要：

- Angular HttpClient 客户端和
- 我们的 API_URL 值

我们可以这样设置：

code/dependency-injection/src/app/analytics-demo/analytics-demo.module.ts

```
import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";
import { Metric, AnalyticsImplementation } from "./analytics-demo.interface";
import { AnalyticsService } from "./services/analytics.service";

// added this -->
import { HttpClientModule, HttpClient } from "@angular/common/http";

@NgModule({
  imports: [
    CommonModule,
    HttpClientModule // <-- added
  ],
  providers: [
    // add our API_URL provider
    { provide: "API_URL", useValue: "http://devserver.com" },
    {
      provide: AnalyticsService,
      // add our 'deps' to specify the factory dependencies
      deps: [HttpClient, "API_URL"],
      // notice we've added arguments here
      // the order matches the deps order
      useFactory: (http: HttpClient, apiUrl: string) => {
        // create an implementation that will log the event
        const loggingImplementation: AnalyticsImplementation = {
          recordEvent: (metric: Metric) => {
            console.log("The metric is: ", metric);
            console.log("Sending to: ", apiUrl);
            // ... You'd send the metric using http here ...
          }
        };
        // create our new 'AnalyticsService' with the implementation
        return new AnalyticsService(loggingImplementation);
      }
    },
  ],
  declarations: []
})
export class AnalyticsDemoModule {}
```

在这里，我们在 ES6 导入中（这使得类常量可用）和 NgModule 导入中（这使得它可用于依赖注入）都导入了 HttpClientModule。

我们添加了一个 API_URL 提供者，就像上面所做的那样。然后在我们的 AnalyticsService 提供者中，我们添加了一个新键：deps。deps 是注入标记的数组，这些标记将被解析并作为参数传递给工厂函数。

## 应用中的依赖注入

回顾一下，在编写应用程序时，为了执行注入，我们需要采取三个步骤：

- 1. 创建依赖项（例如服务类）
- 2. 配置注入（即在我们的 NgModule 中向 Angular 注册注入）
- 3. 在接收组件上声明依赖项

我们要做的第一件事是创建服务类，即公开我们想要使用的某些行为的类。这将被称为可注入对象，因为它是我们的组件将通过注入接收的东西。

术语提醒：提供者提供（创建、实例化等）可注入对象（你想要的东西）。在 Angular 中，当你想要访问可注入对象时，你将依赖项注入到函数（通常是构造函数）中，Angular 的依赖注入框架会定位它并将其提供给你。

可以看到，依赖注入提供了一种在应用程序中管理依赖项的强大方式。

## 更多资源

- Angular 官方 DI 文档
- Victor Savkin 对比 Angular 1 与 Angular 2 中的 DI

# HTTP

## 简介

Angular 自带自己的 HTTP 库，我们可以使用它来调用外部 API。

当我们向外部服务器发出调用时，我们希望用户能够继续与页面交互。也就是说，我们不希望页面在 HTTP 请求从外部服务器返回之前冻结。为了实现这一效果，我们的 HTTP 请求是异步的。

从历史上看，处理异步代码比处理同步代码更棘手。在 JavaScript 中，处理异步代码通常有三种方法：

- 1. 回调
- 2. Promise
- 3. Observable

在 Angular 中，处理异步代码的首选方法是使用 Observable，因此我们将在本章中介绍它。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_235_0.png)

> 关于 RxJS 和 Observable 有一整章内容：在本章中，我们将使用 Observable 而不会对其进行太多解释。如果你是从本章开始阅读本书，你应该知道关于 Observable 有一整章内容，会更详细地介绍 RxJS。

在本章中，我们将：

- 1. 展示 HttpClient 的基本示例
- 2. 创建一个 YouTube 输入即搜索组件
- 3. 讨论 HttpClient 库的 API 详细信息

> 示例代码 本章示例的完整代码可以在示例代码的 http 文件夹中找到。该文件夹包含一个 README.md，其中提供了构建和运行项目的说明。在阅读本章时尝试运行代码，并随意进行实验，以更深入地了解其工作原理。

## 使用 @angular/common/http

在 Angular 中，HTTP 已经被拆分为一个单独的模块。这意味着要使用它，你需要从 @angular/common/http 导入常量。例如，我们可以这样从 @angular/common/http 导入常量：

```
import {
  // The NgModule for using @angular/common/http
  HttpClientModule,

  // the class constants
  HttpClient
} from '@angular/common/http';
```

### 从 @angular/common/http 导入

在我们的 app.module.ts 中，我们将导入 HttpClientModule，它是一个方便的模块集合。

code/http/src/app/app.module.ts

```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';
```

在我们的 NgModule 中，我们将 HttpClientModule 添加到导入列表中。其效果是我们将能够将 HttpClient（以及一些其他模块）注入到我们的组件中。

code/http/src/app/app.module.ts

```
@NgModule({
  declarations: [
    AppComponent,
    SimpleHttpComponent,
    MoreHttpRequestsComponent,
    YouTubeSearchComponent,
    SearchResultComponent,
    SearchBoxComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpClientModule // <-- right here
  ],
  providers: [YouTubeSearchInjectables],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

> 请注意，我们在 declarations 中有自定义组件，还有一个自定义提供者。我们将在本章后面讨论这些内容。

现在我们可以将 HttpClient 服务注入到我们的组件中（或任何使用依赖注入的地方）。

```
class MyFooComponent {
  constructor(public http: HttpClient) {
  }

  makeRequest(): void {
    // do something with this.http ...
  }
}
```

### 基本请求

我们要做的第一件事是向 jsonplaceholder API^10 发出一个简单的 GET 请求。

我们将要做的是：

- 1. 有一个调用 makeRequest 的按钮
- 2. makeRequest 将调用 http 库对我们的 API 执行 GET 请求
- 3. 当请求返回时，我们将用数据的结果更新 this.data，这些数据将在视图中呈现。

这是我们示例的截图：

### 基本请求

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_238_0.png)

基本请求

10 https://jsonplaceholder.typicode.com





## 构建 SimpleHttpComponent 组件定义

首先我们要导入几个模块，然后为我们的 @Component 指定一个选择器：

```
code/http/src/app/simple-http/simple-http.component.ts

import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-simple-http',
  templateUrl: './simple-http.component.html'
})
export class SimpleHttpComponent implements OnInit {
  data: Object;
  loading: boolean;

  constructor(private http: HttpClient) {}
}
```

## 构建 SimpleHttpComponent 模板

接下来我们构建视图：

```
code/http/src/app/simple-http/simple-http.component.html

<h2>Basic Request:</h2>
<button type="button" (click)="makeRequest()">Make Request</button>
<div *ngIf="loading">loading...</div>
<pre>{{data | json}}</pre>
```

我们的模板有三个有趣的部分：

- 1. 按钮
- 2. 加载指示器
- 3. 数据

在按钮上我们绑定 (click) 来调用控制器中的 makeRequest 函数，我们稍后会定义它。

我们想向用户指示请求正在加载，因此如果实例变量 loading 为 true，我们将使用 ngIf 显示 loading...。

数据是一个对象。调试对象的好方法是像这里一样使用 json 管道。我们将其放在 pre 标签中，以获得漂亮、易读的格式。

## 构建 SimpleHttpComponent 控制器

我们首先为 SimpleHttpComponent 定义一个新类：

```
code/http/src/app/simple-http/simple-http-component.ts
export class SimpleHttpComponent implements OnInit {
  data: Object;
  loading: boolean;
}
```

我们有两个实例变量：data 和 loading。它们分别用于 API 返回值和加载指示器。

接下来我们定义构造函数：

```
code/http/src/app/simple-http/simple-http-component.ts
constructor(private http: HttpClient) {}
```

构造函数体为空，但我们注入了一个关键模块：HttpClient。

> 请记住，当我们在 public http: HttpClient 中使用 public 关键字时，TypeScript 会将 http 分配给 this.http。这是以下内容的简写：
> // other instance variables here
> http: HttpClient;
> constructor(http: HttpClient) {
>   this.http = http;
> }

现在让我们通过实现 makeRequest 函数来发出第一个 HTTP 请求：

```
code/http/src/app/simple-http/simple-http.component.ts

16 makeRequest(): void {
17 this.loading = true;
18 this.http
19 .get('https://jsonplaceholder.typicode.com/posts/1')
20 .subscribe(data => {
21 this.data = data;
22 this.loading = false;
23 });
24 }
```

当我们调用 makeRequest 时，首先要做的是将 this.loading 设置为 true。这将打开视图中的加载指示器。

发出 HTTP 请求很简单：我们调用 this.http.get 并传递我们要发送 GET 请求的 URL。

http.get 返回一个 Observable。我们可以使用 subscribe 来订阅更改（类似于使用 Promise 的 then）。

```
code/http/src/app/simple-http/simple-http.component.ts

18 this.http
19 .get('https://jsonplaceholder.typicode.com/posts/1')
20 .subscribe(data => {
```

当我们的 http.request 从服务器返回时，流将发出一个 Response 对象。我们使用 json 提取响应主体作为 Object，然后将 this.data 设置为该 Object。

既然我们有了响应，就不再加载了，因此我们将 this.loading 设置为 false

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_241_0.png)

.subscribe 还可以通过向第二个和第三个参数传递函数来处理失败和流完成。在生产应用中，处理这些情况也是个好主意。也就是说，如果请求失败（即流发出错误），也应该将 this.loading 设置为 false。

### 完整的 SimpleHttpComponent

我们的 SimpleHttpComponent 完整代码如下：

```
code/http/src/app/simple-http/simple-http.component.ts

import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-simple-http',
  templateUrl: './simple-http.component.html'
})
export class SimpleHttpComponent implements OnInit {
  data: Object;
  loading: boolean;

  constructor(private http: HttpClient) {}

  ngOnInit() {
    this.makeRequest();
  }

  makeRequest(): void {
    this.loading = true;
    this.http
      .get('https://jsonplaceholder.typicode.com/posts/1')
      .subscribe(data => {
        this.data = data;
        this.loading = false;
      });
  }
}
```

## 编写 YouTubeSearchComponent

上一个示例是将 API 服务器的数据获取到代码中的一种最小方式。现在让我们尝试构建一个更复杂的示例。

在本节中，我们将构建一种在输入时搜索 YouTube 的方法。当搜索返回时，我们将显示视频缩略图结果列表，以及每个视频的描述和链接。

当我搜索 "cats playing ipads" 时会发生什么，截图如下：

### YouTube 搜索

猫在玩 [ipad]

- 有趣的猫在 iPad 上玩耍 - 2015 年有趣合集
- 动物在 iPad 上玩耍合集
- 可爱的猫试图从 iPad 上抓老鼠
- Charlie The Cat - 小猫玩 iPad 2
- 猫在玩“猫游戏”使用 Apple iPad
- 当老虎玩 iPad - 猫游戏失控！狮子、薮猫等
- 猫在玩 iPad - Friskies 猫游戏
- 可爱的猫在 iPad 上玩耍

我能让我的猫写 Angular 吗？

在本示例中，我们将编写以下几项：

- 1. SearchResult 对象，用于保存我们想要从每个结果中获取的数据
- 2. YouTubeSearchService，用于管理对 YouTube 的 API 请求，并将结果转换为 SearchResult [] 的流
- 3. SearchBoxComponent，在用户输入时调用 YouTube 服务
- 4. SearchResultComponent，用于渲染特定的 SearchResult
- 5. YouTubeSearchComponent，将封装我们的整个 YouTube 搜索应用并渲染结果列表

让我们逐一处理每个部分。

> Patrick Stapleton 有一个名为 angular2-webpack-starter³ 的出色仓库。该仓库中有一个 RxJS 示例，可自动补全 GitHub 仓库。本节中的一些想法灵感来自该示例。这是一个很棒的项目，包含大量示例，你应该去看看。

### 编写 SearchResult

首先让我们编写一个基本的 SearchResult 类。这个类只是一种方便的方式，用于存储我们从搜索结果中感兴趣的特定字段。

```
code/http/src/app/you-tube-search/search-result.model.ts
/**
 * SearchResult is a data-structure that holds an individual
 * record from a YouTube video search
 */
export class SearchResult {
  id: string;
  title: string;
  description: string;
  thumbnailUrl: string;
  videoUrl: string;

  constructor(obj?: any) {
    this.id        = obj && obj.id        || null;
    this.title     = obj && obj.title     || null;
    this.description = obj && obj.description || null;
    this.thumbnailUrl = obj && obj.thumbnailUrl || null;
    this.videoUrl   = obj && obj.videoUrl   || null;
    this.videoUrl = `https://www.youtube.com/watch?v=${this.id}`;
  }
}
```

这种采用 obj?: any 的模式让我们可以模拟关键字参数。其思路是，我们可以创建一个新的 SearchResult，只需传入一个包含要指定的键的对象即可。

这里需要指出的一点是，我们使用硬编码的 URL 格式来构建 videoUrl。如果需要，你可以将其更改为接受更多参数的函数，或者直接在视图中使用 video id 来构建此 URL。

## 编写 YouTubeSearchService

### API

在本示例中，我们将使用 YouTube v3 搜索 API^2。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_245_0.png)

要使用此 API，你需要一个 API 密钥。我在示例代码中包含了一个你可以使用的 API 密钥。但是，当你阅读此内容时，可能会发现它已超过速率限制。如果发生这种情况，你需要申请自己的密钥。

要申请自己的密钥，请参阅此文档^3。为简单起见，我注册了一个服务器密钥，但如果你打算将 JavaScript 代码放在线上，则可能应该使用浏览器密钥。

我们将为 YouTubeSearchService 设置两个常量，分别映射到我们的 API 密钥和 API URL：

```
let YOUTUBE_API_KEY: string = "XXX_YOUR_KEY_HERE_XXX";
let YOUTUBE_API_URL: string = "https://www.googleapis.com/youtube/v3/search";
```

最终我们将想要测试我们的应用。在测试时，我们发现的一点是，我们并不总是想针对生产环境进行测试 - 我们通常想针对暂存环境或开发 API 进行测试。

为了帮助进行此环境配置，我们可以做的一件事是将这些常量设为可注入。

为什么要将这些常量注入，而不是以常规方式使用它们？因为如果我们使它们可注入，我们就可以

*https://developers.google.com/youtube/v3/docs/search/list

*https://developers.google.com/youtube/registering_an_application#Create_API_Keys




- 1. 在部署时注入给定环境所需的正确常量的代码，以及
- 2. 在测试时轻松替换注入的值

通过注入这些值，我们在后续使用这些值时拥有更大的灵活性。

为了使这些值可注入，我们使用如下的 `{ provide: ... , useValue: ... }` 语法：

```
code/http/src/app/you-tube-search/you-tube-search.injectables.ts
1 import {
2   YouTubeSearchService,
3   YOUTUBE_API_KEY,
4   YOUTUBE_API_URL,
5 } from './you-tube-search.service';
6
7 export const youTubeSearchInjectables: Array<any> = [
8   {provide: YouTubeSearchService, useClass: YouTubeSearchService},
9   {provide: YOUTUBE_API_KEY, useValue: YOUTUBE_API_KEY},
10  {provide: YOUTUBE_API_URL, useValue: YOUTUBE_API_URL}
11 ];
```

这里我们指定要将 YOUTUBE_API_KEY "可注入地" 绑定到 YOUTUBE_API_KEY 的值。（YOUTUBE_API_URL 也是如此，我们稍后将定义 YouTubeSearchService。）

要回顾创建“可注入对象”的不同方法，请查阅依赖注入一章。

如果您记得，要使某物在整个应用程序中可注入，我们需要将其放入 NgModule 的 providers 中。由于我们在这里导出了 youTubeServiceInjectables，我们可以在 app.module.ts 中使用它。

```
// http/app.ts
import { HttpClientModule } from '@angular/common/http';
import { youTubeServiceInjectables } from "components/YouTubeSearchComponent";

// ...
// further down
// ...

@NgModule({
  declarations: [
    HttpApp,
    // others .....
  ],
  imports: [ BrowserModule, HttpClientModule ],
  bootstrap: [ HttpApp ],
  providers: [
    youTubeServiceInjectables // <--- right here
  ]
})
class HttpAppModule {}
```

现在我们可以从 youTubeServiceInjectables 中注入 YOUTUBE_API_KEY，而不是直接使用该变量。

## YouTubeSearchService 构造函数

我们通过创建一个服务类来构建 YouTubeSearchService：

```
code/http/src/app/you-tube-search/you-tube-search.service.ts

/**
 * YouTubeService connects to the YouTube API
 * See: https://developers.google.com/youtube/v3/docs/search/list
 */
@Injectable()
export class YouTubeSearchService {
  constructor(
    private http: HttpClient,
    @Inject(YOUTUBE_API_KEY) private apiKey: string,
    @Inject(YOUTUBE_API_URL) private apiUrl: string
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_248_0.png)

@Injectable 注解允许我们将内容注入到此类的构造函数中。

在构造函数中，我们注入三项内容：

- 1. HttpClient
- 2. YOUTUBE_API_KEY
- 3. YOUTUBE_API_URL

请注意，我们从所有三个参数中创建实例变量，这意味着我们可以分别将它们作为 this.http、this.apiKey 和 this.apiUrl 访问。

请注意，我们使用 @Inject(YOUTUBE_API_KEY) 表示法进行显式注入。

## YouTubeSearchService search

接下来让我们实现 search 函数。search 接受一个查询字符串，并返回一个 Observable，它将发出 SearchResult[] 的流。也就是说，每个发出的项都是一个 SearchResults 数组。

```
code/http/src/app/you-tube-search/you-tube-search.service.ts
38 search(query: string): Observable<SearchResult[]> {
39   const params: string[] = [
40     'q=${query}',
41     'key=${this.apiKey}',
42     'part=snippet',
43     'type=video',
44     'maxResults=10'
45   ].join('&');
46   const queryUrl = '${this.apiUrl}?${params}';
```

我们在这里以手动方式构建 queryUrl。我们首先只是将查询参数放入 params 变量中。（您可以通过阅读搜索 API 文档*4 找到每个值的含义）

*4 https://developers.google.com/youtube/v3/docs/search/list

有了 queryUrl 后，我们可以发出请求。在这里，我们将使用 http.get，尽管 HttpClient 可以发出任何类型的请求（POST、DELETE、GET 等）。

```
search(query: string): Observable<SearchResult[]> {
  const params: string[] = [
    'q=${query}',
    'key=${this.apiKey}',
    'part=snippet',
    'type=video',
    'maxResults=10'
  ].join('&');
  const queryUrl = '${this.apiUrl}?${params}';
  return this.http.get(queryUrl).map(response => {
    return <any>response['items'].map(item => {
      // console.log('raw item', item); // uncomment if you want to debug
      return new SearchResult({
        id: item.id.videoId,
        title: item.snippet.title,
        description: item.snippet.description,
        thumbnailUrl: item.snippet.thumbnails.high.url
      });
    });
  });
}
```

这里我们获取 http.get 的返回值，并使用 map 从请求中获取 Response。从该响应中，我们使用 .json() 将正文提取为对象，然后遍历每个项并将其转换为 SearchResult。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_249_0.png)

如果您想查看原始项的样子，只需取消 console.log 的注释，并在浏览器的开发者控制台中检查它即可。

请注意，我们正在调用 (<any>response.json()).items。这里发生了什么？我们告诉 TypeScript 我们不感兴趣进行严格的类型检查。

使用 JSON API 时，我们通常没有 API 响应的类型定义，因此 TypeScript 不知道返回的对象甚至具有 items 键，编译器会报错。

我们可以调用 response.json()["items"] 然后将其强制转换为数组等，但在这种情况下（以及在创建 SearchResult 时），使用 any 类型更简洁，代价是牺牲严格的类型检查。

## YouTubeSearchService 完整列表

以下是我们 YouTubeSearchService 的完整列表。

在本章中，我们将使用 CSS 框架 Bootstrap 添加一些样式。

```
code/http/src/app/you-tube-search/you-tube-search.service.ts

/**
 * YouTubeService connects to the YouTube API
 * See: https://developers.google.com/youtube/v3/docs/search/list
 */

@Injectable()
export class YouTubeSearchService {
  constructor(
    private http: HttpClient,
    @Inject(YOUTUBE_API_KEY) private apiKey: string,
    @Inject(YOUTUBE_API_URL) private apiUrl: string
  ) {}

  search(query: string): Observable<SearchResult[]> {
    const params: string[] = [
      'q=${query}',
      'key=${this.apiKey}',
      'part=snippet',
      'type=video',
      'maxResults=10'
    ].join('&');
    const queryUrl = '${this.apiUrl}?${params}';
    console.log(queryUrl);
    return this.http.get(queryUrl).map(response => {
      return <any>response['items'].map(item => {
        // console.log('raw item', item); // uncomment if you want to debug
        return new SearchResult({
          id: item.id.videoId,
          title: item.snippet.title,
          description: item.snippet.description,
          thumbnailUrl: item.snippet.thumbnails.high.url
        });
      });
    });
  }
}
```

## 编写 SearchBoxComponent

SearchBoxComponent 在我们的应用程序中起着关键作用：它是我们的 UI 与 YouTubeSearchService 之间的中介。

SearchBoxComponent 将：

- 1. 监听输入上的 keyup 事件并向 YouTubeSearchService 提交搜索
- 2. 在加载时（或不加载时）发出 loading 事件
- 3. 在有新结果时发出 results 事件

## SearchBoxComponent @Component 定义

让我们定义我们的 SearchBoxComponent @Component：

```
code/http/src/app/you-tube-search/search-box.component.ts

22 @Component({
23   selector: 'app-search-box',
24   template: `
25     <input type="text" class="form-control" placeholder="Search" autofocus>
26   `,
27 })
28 
29 export class SearchBoxComponent implements OnInit {
30   @Output() loading: EventEmitter<boolean> = new EventEmitter<boolean>();
31   @Output() results: EventEmitter<SearchResult[]> = new EventEmitter<SearchResult[]>();
32 
33   constructor(private youtube: YouTubeSearchService,
34     private el: ElementRef) {
35   }
36 }
```

我们之前多次见过的 selector：这允许我们创建 <app-search-box> 标签。

两个 @Outputs 指定将从此组件发出事件。也就是说，我们可以在视图中使用 (output)="callback()" 语法来监听此组件上的事件。例如，我们稍后将在视图中这样使用 app-search-box 标签：

```
<app-search-box
  (loading)="loading = $event"
  (results)="updateResults($event)"
></app-search-box>
```

在此示例中，当 SearchBoxComponent 发出 loading 事件时，我们将在父上下文中设置变量 loading。同样，当 SearchBoxComponent 发出 results 事件时，我们将在父上下文中调用 updateResults() 函数，并传入该值。

在 @Component 类中，我们正在指定名为 loading 和 results 的事件属性。在此示例中，每个事件都将具有相应的 EventEmitter 作为控制器类的实例变量。我们将在几分钟后实现它。

目前，请记住 @Component 就像我们组件的公共 API，因此这里我们只是指定事件的名称，稍后再考虑实现 EventEmitters。




## SearchBoxComponent 模板定义

我们的模板非常简单。我们有一个输入标签：

`code/http/src/app/you-tube-search/search-box-component.ts`

```ts
24   template: `
25     <input type="text" class="form-control" placeholder="Search" autofocus>
26   `,
```
```

## SearchBoxComponent 控制器定义

我们的 SearchBoxComponent 控制器是一个新类：

`code/http/src/app/you-tube-search/search-box-component.ts`

```ts
28   export class SearchBoxComponent implements OnInit {
29     @Output() loading: EventEmitter<boolean> = new EventEmitter<boolean>();
30     @Output() results: EventEmitter<SearchResult[]> = new EventEmitter<SearchResult[]>();
```
```

我们说这个类实现了 OnInit，因为我们想使用 ngOnInit 生命周期回调。如果一个类实现了 OnInit，那么 ngOnInit 函数将在第一次变更检测后被调用。

ngOnInit 是进行初始化的好地方（与构造函数相比），因为在构造函数中无法获取设置在组件上的输入。

在这里，我们为 loading 和 results 都创建了 EventEmitters。当搜索正在加载时，loading 会发出一个布尔值；当搜索完成时，results 会发出一个 SearchResults 数组。

### SearchBoxComponent 控制器定义 构造函数

让我们来谈谈 SearchBoxComponent 构造函数：

`code/http/src/app/you-tube-search/search-box.component.ts`

```ts
32 constructor(private youtube: YouTubeSearchService,
33              private el: ElementRef) {
34 }
```

在我们的构造函数中，我们注入：

- 1. 我们的 YouTubeSearchService 和
- 2. 此组件附加到的元素 el。el 是 ElementRef 类型的对象，它是围绕原生元素的 Angular 包装器。

我们将这两个注入设置为实例变量。

### SearchBoxComponent 控制器定义 ngOnInit

在这个输入框上，我们想监听 keyup 事件。问题是，如果在每次 keyup 后都执行搜索，效果不会很好。我们可以做三件事来改善用户体验：

- 1. 过滤掉任何空查询或短查询
- 2. “防抖”输入，也就是说，不要在每个字符时都搜索，而只在用户停止输入一小段时间后搜索
- 3. 如果用户进行了新搜索，则丢弃任何旧搜索

我们可以手动绑定到 keyup，并在每次 keyup 事件时调用一个函数，然后从那里实现过滤和防抖。然而，有一种更好的方法：将 keyup 事件转换为可观察流。

RxJS 提供了一种使用 Rx.Observable.fromEvent 监听元素上事件的方法。我们可以这样使用它：

`code/http/src/app/you-tube-search/search-box.component.ts`

```ts
36 ngOnInit(): void {
37   // convert the 'keyup' event into an observable stream
38   Observable.fromEvent(this.el.nativeElement, 'keyup')
```

请注意在 fromEvent 中：

- 第一个参数是 this.el.nativeElement（此组件附加到的原生 DOM 元素）
- 第二个参数是字符串 'keyup'，即我们想要转换为流的事件名称

我们现在可以对这个流进行一些 RxJS 魔法，将其转换为 SearchResults。让我们逐步讲解。

给定 keyup 事件流，我们可以链式调用更多方法。在接下来的几段中，我们将在流上链式调用多个函数来转换流。然后在最后，我们将展示完整的示例。

首先，让我们提取输入标签的值：

`.map((e: any) => e.target.value) // extract the value of the input`

上面的意思是，对每个 keyup 事件进行 map，然后找到事件目标（e.target，即我们的输入元素）并提取该元素的值。这意味着我们的流现在是一个字符串流。

接下来：

`.filter((text: string) => text.length > 1)`

这个过滤器意味着流不会发出任何长度小于一的搜索字符串。如果你想忽略短搜索，可以将其设置为更大的数字。

`.debounceTime(250)`

debounceTime 意味着我们将限制每 250ms 以内到达的请求。也就是说，我们不会在每次按键时都搜索，而是在用户暂停一小段时间后搜索。

`.do(() => this.loading.emit(true)) // enable loading`

在流上使用 do 是一种在每个事件中流中执行函数的方法，但它不会改变流中的任何内容。这里的想法是，我们已经有了搜索，字符数足够，并且已经防抖，所以现在即将搜索，因此我们开启加载状态。

this.loading 是一个 EventEmitter。我们通过发出 true 作为下一个事件来“开启”加载状态。我们通过调用 next 在 EventEmitter 上发出内容。编写 this.loading.emit(true) 意味着，在 loading EventEmitter 上发出一个 true 事件。当我们监听此组件上的 loading 事件时，$event 值现在将为 true（我们将在下面更仔细地查看使用 $event）。

`.map((query: string) => this.youtube.search(query))`
`.switch()`

我们使用 .map 为每个发出的查询执行搜索。通过使用 .switch，我们本质上是在说“忽略所有搜索事件，只保留最近的”。也就是说，如果有新搜索进来，我们想要使用最新的并丢弃其余的。

> 响应式专家会注意到我在这里在模棱两可地带过。switch 有一个更具体的技术定义，你可以在 RxJS 文档中阅读关于此内容。

对于每个进来的查询，我们将在我们的 YouTube-SearchService 上执行搜索。

将链式调用组合在一起，我们有这个：

https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/switch.md

`code/http/src/app/you-tube-search/search-box.component.ts`

```ts
ngOnInit(): void {
  // convert the 'keyup' event into an observable stream
  Observable.fromEvent(this.el.nativeElement, 'keyup')
    .map((e: any) => e.target.value) // extract the value of the input
    .filter((text: string) => text.length > 1) // filter out if empty
    .debounceTime(250) // only once every 250ms
    .do(() => this.loading.emit(true)) // enable loading
    // .search, discarding old events if new input comes in
    .map((query: string) => this.youtube.search(query))
    .switch()
    // act on the return of the search
    .subscribe(
```
```

RxJS 的 API 可能有点令人生畏，因为 API 表面积很大。话虽如此，我们仅用很少的代码行就实现了一个复杂的事件处理流！

因为我们正在调用我们的 YouTubeSearchService，所以我们的流现在是一个 SearchResult[] 流。我们可以订阅这个流并相应地执行操作。

subscribe 接受三个参数：onSuccess、onError、onCompletion。

`code/http/src/app/you-tube-search/search-box.component.ts`

```ts
.subscribe(
  (results: SearchResult[]) => { // on success
    this.loading.emit(false);
    this.results.emit(results);
  },
  (err: any) => { // on error
    console.log(err);
    this.loading.emit(false);
  },
  () => { // on completion
    this.loading.emit(false);
  }
);
```
```

第一个参数指定当流发出常规事件时我们想要做什么。在这里，我们在两个 EventEmitters 上都发出一个事件：

- 1. 我们调用 this.loading.emit(false)，表示我们已停止加载
- 2. 我们调用 this.results.emit(results)，它将发出一个包含结果列表的事件

第二个参数指定当流出现错误事件时应该发生什么。在这里，我们设置 this.loading.emit(false) 并记录错误。

第三个参数指定当流完成时应该发生什么。在这里，我们也发出已完成加载的信号。

## SearchBoxComponent：完整列表

总之，这是我们 SearchBoxComponent 组件的完整列表：

`code/http/src/app/you-tube-search/search-box-component.ts`

```ts
22 @Component({
23 selector: 'app-search-box',
24 template: `
25 <input type="text" class="form-control" placeholder="Search" autofocus>
26 `,
27 })
28 export class SearchBoxComponent implements OnInit {
29 @Output() loading: EventEmitter<boolean> = new EventEmitter<boolean>();
30 @Output() results: EventEmitter<SearchResult[]> = new EventEmitter<SearchResult[]>();
31
32 constructor(private youtube: YouTubeSearchService,
33 private el: ElementRef) {
34 }
35
36 ngOnInit(): void {
37 // convert the 'keyup' event into an observable stream
38 Observable.fromEvent(this.el.nativeElement, 'keyup')
39 .map((e: any) => e.target.value) // extract the value of the input
40 .filter((text: string) => text.length > 1) // filter out if empty
41 .debounceTime(250) // only once every 250ms
42 .do(() => this.loading.emit(true)) // enable loading
43 // search, discarding old events if new input comes in
44 .map((query: string) => this.youtube.search(query))
45 .switch()
46 // act on the return of the search
47 .subscribe(
48 (results: SearchResult[]) => { // on success
```





this.loading.emit(false);
this.results.emit(results);
},
(err: any) => { // on error
console.log(err);
this.loading.emit(false);
},
() => { // on completion
this.loading.emit(false);
}
});
}
}

## 编写 SearchResultComponent

SearchBoxComponent 相当复杂。现在让我们处理一个更简单的组件：SearchResultComponent。SearchResultComponent 的工作是渲染单个 SearchResult。

鉴于我们已经涵盖的内容，这里没有任何新概念，所以让我们一次性看完：

```
import {
  Component,
  OnInit,
  Input
} from '@angular/core';
import { SearchResult } from './search-result.model';

@Component({
  selector: 'app-search-result',
  templateUrl: './search-result.component.html'
})
export class SearchResultComponent implements OnInit {
  @Input() result: SearchResult;
}
```

![单个搜索结果组件](img/1204825bdf4f4cc0b8d4ecb54d2646ee_259_0.png)

```
constructor() { }

ngOnInit() {
}
```

几点说明：

@Component 接收一个名为 result 的输入，我们将把分配给此组件的 SearchResult 放在其中。

模板显示视频的标题、描述和缩略图，然后通过按钮链接到视频。

code/http/src/app/you-tube-search/search-re

```
<div class="col-sm-6 col-md-3">
  <div class="thumbnail">
    <img src="{{result.thumbnailUrl}}">
    <div class="caption">
      <h3>{{result.title}}</h3>
      <p>{{result.description}}</p>
      <p><a href="{{result.videoUrl}}" class="btn btn-default" role="button">Watch</a></p>
    </div>
  </div>
</div>
```

SearchResultComponent 只是将 SearchResult 存储在实例变量 result 中。

## 编写 YouTubeSearchComponent

我们必须实现的最后一个组件是 YouTubeSearchComponent。这是将所有内容连接在一起的组件。

### YouTubeSearchComponent @Component

code/http/src/app/you-tube-search/you-tube-search.component.ts

```
@Component({
  selector: 'app-you-tube-search',
  templateUrl: './you-tube-search.component.html'
})
export class YouTubeSearchComponent implements OnInit {
  results: SearchResult[];
  loading: boolean;
}
```

我们的 @Component 装饰器很简单：使用选择器 app-you-tube-search。

### YouTubeSearchComponent 控制器

在查看模板之前，让我们先看看 YouTubeSearchComponent 控制器：

code/http/src/app/you-tube-search/you-tube-search.component.ts

```
export class YouTubeSearchComponent implements OnInit {
  results: SearchResult[];
  loading: boolean;

  constructor() {
  }

  ngOnInit() {
  }

  updateResults(results: SearchResult[]): void {
    this.results = results;
    // console.log("results:", this.results); // uncomment to take a look
  }
}
```

此组件持有一个实例变量：results，它是 SearchResult 数组。

我们还定义了一个函数：updateResults。updateResults 只是接受传入的任何新 SearchResult[]，并将 this.results 设置为新值。

我们将在模板中同时使用 results 和 updateResults。

### YouTubeSearchComponent 模板

我们的视图需要完成三件事：

- 1. 如果正在加载，显示加载指示器
- 2. 监听 search-box 上的事件
- 3. 显示搜索结果

接下来让我们看看我们的模板。让我们构建一些基本结构，并在标题旁边显示加载 gif：

```
<div class="container">
  <div class="page-header">
    <h1>YouTube Search</h1>
    <img
      style="float: right;"
      *ngIf="loading"
      src="assets/images/loading.gif" />
  </div>
</div>
```

我们只希望在 loading 为 true 时显示此加载图像，因此我们使用 ngIf 来实现该功能。

接下来，让我们看看使用 search-box 的标记：

```
<div class="row">
  <div class="input-group input-group-lg col-md-12">
    <app-search-box
      (loading)="loading = $event"
      (results)="updateResults($event)">
    </app-search-box>
  </div>
</div>
```

这里有趣的是我们如何绑定到 loading 和 results 输出。请注意，我们在这里使用 (output)="action()" 语法。

对于 loading 输出，我们运行表达式 loading = $event。$event 将被 EventEmitter 发出的事件的值所替换。也就是说，在我们的 SearchBoxComponent 中，当我们调用 this.loading.emit(true) 时，$event 将为 true。

同样，对于 results 输出，每当发出一组新结果时，我们都会调用 updateResults() 函数。这会更新我们组件的 results 实例变量。

最后，我们想要获取此组件中的结果列表，并为每个结果渲染一个 search-result：

code/http/src/app/you-tube-search/you-tube-search.component.html

```html
<div class="row">
  <app-search-result
    *ngFor="let result of results"
    [result]="result">
  </app-search-result>
</div>
```

### YouTubeSearchComponent 完整列表

以下是 YouTubeSearchComponent 的完整列表：

code/http/src/app/you-tube-search/you-tube-search.component.ts

```typescript
@Component({
  selector: 'app-you-tube-search',
  templateUrl: './you-tube-search.component.html'
})
export class YouTubeSearchComponent implements OnInit {
  results: SearchResult[];
  loading: boolean;

  constructor() { }

  ngOnInit() { }

  updateResults(results: SearchResult[]): void {
    this.results = results;
    // console.log("results:", this.results); // uncomment to take a look
  }
}
```

以及模板：

```
<div class="container">
  <div class="page-header">
    <h1>YouTube Search</h1>
    <img
      style="float: right;"
      *ngIf="loading"
      src="assets/images/loading.gif" />
  </div>
</div>

<div class="row">
  <div class="input-group input-group-lg col-md-12">
    <app-search-box
      (loading)="loading = $event"
      (results)="updateResults($event)">
    </app-search-box>
  </div>
</div>

<div class="row">
  <app-search-result
    *ngFor="let result of results"
    [result]="result">
  </app-search-result>
</div>
```

搞定了！一个用于 YouTube 视频搜索的可用搜索即显示功能！如果您还没有尝试过，请从代码示例中运行它。

## @angular/common/http API

当然，我们迄今所做的所有 HTTP 请求都只是 GET 请求。了解如何发出其他类型的请求也很重要。

### 发出 POST 请求

使用 @angular/common/http 发出 POST 请求与发出 GET 请求非常相似，只是多了一个参数：请求体。

jsonplaceholder API 还提供了一个方便的 URL 来测试我们的 POST 请求，所以让我们用它来发出 POST 请求：

code/http/src/app/more-http-requests/more-http-requests.component.ts

```
makePost(): void {
  this.loading = true;
  this.http
    .post(
      'https://jsonplaceholder.typicode.com/posts',
      JSON.stringify({
        body: 'bar',
        title: 'foo',
        userId: 1
      })
    )
    .subscribe(data => {
      this.data = data;
      this.loading = false;
    });
}
```

请注意，在第二个参数中，我们将一个对象转换为使用 JSON.stringify 的 JSON 字符串。

37 http://jsonplaceholder.typicode.com

### PUT / PATCH / DELETE / HEAD

还有几种其他常见的 HTTP 请求，我们以类似的方式调用它们。

- http.put 和 http.patch 分别映射到 PUT 和 PATCH，两者都接受 URL 和请求体
- http.delete 和 http.head 分别映射到 DELETE 和 HEAD，两者都接受 URL（无请求体）

以下是我们如何发出 DELETE 请求：

code/http/src/app/more-http-requests/more-http-requests.component.ts

```
makeDelete(): void {
  this.loading = true;
  this.http
    .delete('https://jsonplaceholder.typicode.com/posts/1')
    .subscribe(data => {
      this.data = data;
      this.loading = false;
    });
}
```

### 自定义 HTTP 标头

假设我们想要创建一个使用特殊 X-API-TOKEN 标头的 GET 请求。我们可以这样创建带有此标头的请求：

code/http/src/app/more-http-requests/more-http-requests.component.ts

```
makeHeaders(): void {
  const headers: HttpHeaders = new HttpHeaders({
    'X-API-TOKEN': 'ng-book'
  });
}

const req = new HttpRequest(
  'GET',
  'https://jsonplaceholder.typicode.com/posts/1',
  {
    headers: headers
  }
);

this.http.request(req).subscribe(data => {
  this.data = data['body'];
});
```





## Summary

@angular/common/http 灵活且适用于各种各样的 API。

@angular/common/http 的一大优点是它支持模拟后端，这在测试中非常有用。要了解 HTTP 测试，请转到测试章节。

# Routing

在 Web 开发中，_路由_ 通常是指根据浏览器当前 URL 推导出的规则，将应用程序拆分为不同区域。

例如，如果我们访问网站的 / 路径，可能正在访问该网站的 **首页路由**。或者如果我们访问 /about，我们希望渲染“关于页面”，等等。

## 为什么需要路由？

在我们的应用程序中定义路由很有用，因为我们可以：

- 将应用程序的不同区域分开；
- 维护应用程序中的状态；
- 根据某些规则保护应用程序的区域；

例如，想象我们正在编写一个类似于我们在前几章中描述的库存应用程序。

当我们第一次访问应用程序时，可能会看到一个搜索表单，我们可以在其中输入搜索词并获取与该词匹配的产品列表。

之后，我们可能会点击某个产品以访问该产品的详细信息页面。

由于我们的应用程序是客户端的，从技术上讲，在更改“页面”时不需要更改 URL。但值得思考一下：为所有页面使用相同的 URL 会有什么后果？

- 你将无法刷新页面并保持在应用程序中的位置
- 你将无法将页面加入书签并稍后返回
- 你将无法与他人共享该页面的 URL

或者从积极的角度来看，路由让我们可以定义一个 URL 字符串，指定用户应该在应用程序中的哪个位置。

在我们的库存示例中，我们可以为每个活动确定一系列不同的路由，例如：

初始根 URL 可以表示为 http://our-app/。当我们访问此页面时，可能会被重定向到 http://our-app/home 的“主页”路由。

当访问“关于我们”区域时，URL 可能会变为 http://our-app/about。这样，如果我们将 URL http://our-app/about 发送给另一个用户，他们将看到相同的页面。

## 客户端路由如何工作

也许你以前编写过服务器端路由代码（不过，完成本章并不需要）。通常，使用服务器端路由时，HTTP 请求进来后，服务器会根据传入的 URL 渲染不同的控制器。

例如，使用 Express.js^58 你可能会写这样的代码：

```
var express = require('express');
var router = express.Router();

// define the about route
router.get('/about', function(req, res) {
  res.send('About us');
});
```

或者使用 Ruby on Rails^59 你可能会有：

```
### routes.rb
get '/about', to: 'pages#about'
```

```
### PagesController.rb
class PagesController < ActionController::Base
def about
render
end
end
```

模式因框架而异，但在这两种情况下，你都有一个接受请求并将其路由到控制器的服务器，控制器根据路径和参数运行特定操作。

客户端路由在概念上非常相似，但在实现上有所不同。使用客户端路由时，我们不一定在每次 URL 更改时都向服务器发出请求。在我们的 Angular 应用程序中，我们将其称为“单页应用”（SPA），因为我们的服务器只给我们一个页面，而由我们的 JavaScript 渲染不同的页面。

那么我们如何在 JavaScript 代码中拥有不同的路由呢？

## 开端：使用锚点标签

客户端路由最初是从一个巧妙的技巧开始的：我们不为 SPA 中的页面使用常规的服务器端 URL，而是使用锚点标签作为客户端 URL。

如你可能已经知道，锚点标签传统上用于直接链接到网页中的某个位置，并使浏览器滚动到定义该锚点的位置。例如，如果我们在 HTML 页面中定义一个锚点标签：

```
<!-- ... lots of page content here ... -->
<a name="about"><h1>About</h1></a>
```

如果我们访问 URL http://something/#about，浏览器将直接跳转到由 about 锚点标识的那个 H1 标签。

用于 SPA 的客户端框架的巧妙之处在于，将锚点标签格式化为路径，并用它们来表示应用程序中的路由。

例如，SPA 的 about 路由可能类似于 http://something/#/about。这就是所谓的 **基于哈希的路由**。

这个技巧的妙处在于它看起来像一个“正常”的 URL，因为我们用斜杠（/about）开始我们的锚点。

## 演进：HTML5 客户端路由

随着 HTML5 的引入，浏览器获得了以编程方式创建新浏览器历史记录的功能，这些记录会更改显示的 URL，_而无需发出新请求_。

这是通过 `history.pushState` 方法实现的，该方法将浏览器的导航历史暴露给 JavaScript。

因此，现在，现代框架可以依赖 `pushState` 来执行无需重新加载的历史记录操作，而不是依赖锚点技巧来导航路由。

> **Angular 1 注意：** 这种路由方式在 Angular 1 中已经可用，但需要使用 `$locationProvider.html5Mode(true)` 显式启用。

但是，在 Angular 中，HTML5 是默认模式。本章后面我们将展示如何从 HTML5 模式更改为旧的锚点标签模式。

> 但是，使用 HTML5 模式路由时需要注意两件事：

1. 并非所有浏览器都支持 HTML5 模式路由，因此如果你需要支持旧版浏览器，可能需要暂时使用基于哈希的路由。
2. **服务器必须支持基于 HTML5 的路由。**

为什么服务器必须支持基于 HTML5 的路由可能不立即清楚，我们将在本章后面详细讨论原因。

## 编写我们的第一个路由

> Angular 文档建议使用 HTML5 模式路由⁶⁰。但由于前一节提到的挑战，为了简单起见，我们将在示例中使用基于哈希的路由。

在 Angular 中，我们通过将 _路径_ 映射到将处理它们的组件来配置路由。

让我们创建一个带有多个路由的小应用程序。在这个示例应用程序中，我们将有 3 个路由：

- 主页面路由，使用 /#/home 路径；
- 关于页面，使用 /#/about 路径；
- 联系我们页面，使用 /#/contact 路径；

当用户访问根路径（/*）时，它将重定向到主页路径。

## Angular 路由的组件

在 Angular 中，我们用来配置路由的三个主要组件是：

- Routes 描述我们的应用程序支持的路由
- RouterOutlet 是一个“占位符”组件，向 Angular 显示每个路由的内容应放置的位置
- RouterLink 指令用于链接到路由

让我们更仔细地看看每一个。

### 导入

要在 Angular 中使用路由器，我们从 @angular/router 包导入常量：

```
code/routes/routing/src/app/app.module.ts

5 import {
6   RouterModule,
7   Routes
8 } from '@angular/router';
```

现在我们可以定义路由器配置了。

### 路由

要为我们的应用程序定义路由，请创建 Routes 配置，然后使用 RouterModule.forRoot(routes) 为我们的应用程序提供使用路由器所需的依赖项。首先，让我们看看路由定义：

```
code/routes/routing/src/app/app.module.ts

26 const routes: Routes = [
27   // basic routes
28   { path: '', redirectTo: 'home', pathMatch: 'full' },
29   { path: 'home', component: HomeComponent },
30   { path: 'about', component: AboutComponent },
31   { path: 'contact', component: ContactComponent },
32   { path: 'contactus', redirectTo: 'contact' },
33
34   // authentication demo
35   { path: 'login', component: LoginComponent },
36   {
37     path: 'protected',
38     component: ProtectedComponent,
39     canActivate: [ LoggedInGuard ]
40   },
41
42   // nested
43   {
44     path: 'products',
45     component: ProductsComponent,
46     children: childRoutes
47   },
48 ];
```

关于路由，请注意几点：



- path 指定此路由将处理的 URL
- component 是将给定路由路径与将处理该路由的组件绑定在一起的内容
- 可选的 redirectTo 用于将给定路径重定向到现有路由

在本章中，我们将深入探讨每个路由的细节，但从高层次来看，路由的目标是指定哪个组件将处理给定路径。

## 重定向

当我们在路由定义中使用 redirectTo 时，它会告诉路由器，当我们访问该路由的路径时，我们希望浏览器被重定向到另一个路由。

在上面的示例代码中，如果我们访问 http://localhost:4200/# 的根路径，将被重定向到 home 路由。

另一个示例是 contactus 路由：

```
code/routes/routing/src/app.module.ts
{ path: 'contactus', redirectTo: 'contact' },
```

在这种情况下，如果我们访问 URL http://localhost:4200/#/contactus，将看到浏览器重定向到 /contact。

示例代码 本节示例的完整代码可以在示例代码的 routes/routing 文件夹中找到。该文件夹包含一个 README.md 文件，其中提供了构建和运行项目的说明。

路由需要许多不同的导入，我们不会在下面的每个示例代码中列出每一个。但是，我们确实列出了几乎每个示例所取自的文件名和行号。如果您在弄�如何导入特定类时遇到困难，请使用编辑器打开代码以查看完整的代码清单。

阅读本节时尝试运行代码，并随意摆弄以更深入地了解其工作原理。

## 安装我们的路由

现在我们有了路由，需要安装它。要在应用中使用路由，我们需要对 NgModule 做两件事：

- 1. 导入 RouterModule
- 2. 在 NgModule 的 imports 中使用 RouterModule.forRoot(routes) 安装路由

以下是为本应用配置到 NgModule 中的路由：

```
code/routes/routing/src/app/app.module.ts
const routes: Routes = [
  // basic routes
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'contact', component: ContactComponent },
  { path: 'contactus', redirectTo: 'contact' },
]
```

```
code/routes/routing/src/app/app.module.ts
imports: [
  BrowserModule,
  FormsModule,
  HttpClientModule,
  RouterModule.forRoot(routes), // <-- routes
  // added this for our child module
  ProductsModule
]
```

## 使用 <router-outlet> 的 RouterOutlet

当我们更改路由时，我们希望保留外部“布局”模板，仅用路由的组件替换页面的“内部部分”。

为了向 Angular 说明我们希望在页面的哪个位置渲染每个路由的内容，我们使用 RouterOutlet 指令。

我们的 @Component 组件具有一个模板，其中指定了一些 div 结构、一个导航部分以及一个名为 router-outlet 的指令。

router-outlet 元素指示每个路由组件的内容将在哪里渲染。

我们能够在模板中使用 router-outlet 指令，是因为我们在 NgModule 中导入了 RouterModule。

以下是我们应用导航包装器的组件和模板：

```
code/routes/routing/src/app/app.component.ts
@Component({
 selector: 'app-root',
 templateUrl: './app.component.html',
 styleUrls: ['./app.component.css']
})
export class AppComponent {
 constructor(private router: Router) {
 }
}
```

以及模板：

```
code/routes/routing/src/app/app.component.html
<div class="page-header">
 <div class="container">
 <h1>Router Sample</h1>
 <div class="nav-links">
 <a [routerLink]="['/home']">Home</a>
 <a [routerLink]="['/about']">About Us</a>
 <a [routerLink]="['/contact']">Contact Us</a>
 |
 <a [routerLink]="['/products']">Products</a>
 <a [routerLink]="['/login']">Login</a>
 <a [routerLink]="['/protected']">Protected</a>
 </div>
</div>
<div>
<div id="content">
<div class="container">
<router-outlet></router-outlet>
</div>
</div>
</div>
</div>
```

如果查看上面的模板，您会注意到导航菜单下方有 router-outlet 元素。当我们访问 /home 时，HomeComponent 模板将在那里渲染。其他组件也是如此。

## 使用 [routerLink] 的 RouterLink

既然我们知道路由模板将在哪里渲染，那么如何告诉 Angular 导航到给定路由呢？

我们可能尝试使用纯 HTML 直接链接到路由：

```
<a href="/#/home">Home</a>
```

但如果这样做，我们会注意到点击链接会触发页面重新加载，这绝对不是我们在编写单页应用时想要的。

为了解决这个问题，Angular 提供了一个可以用于链接到路由 **且无需页面重新加载** 的解决方案：RouterLink 指令。

此指令允许您使用特殊语法编写链接：

```
code/routes/routing/src/app/app.component.html
<h1>Router Sample</h1>
<div class="navLinks">
  <a [routerLink]="['/home']">Home</a>
  <a [routerLink]="['/about']">About Us</a>
  <a [routerLink]="['/contact']">Contact Us</a>
```

我们可以在左侧看到 [routerLink]，它将指令应用于当前元素（在我们的例子中是 a 标签）。

现在，在右侧，我们有一个数组，其第一个元素是路由路径，如 "['/home']" 或 "['/about']"，这将指示点击元素时导航到哪个路由。

routerLink 的值是一个包含字符串的数组的字符串（例如 "['/home']"），这可能看起来有点奇怪。这是因为在链接到路由时可以提供更多内容，但当我们讨论子路由和路由参数时，我们会更详细地探讨这一点。

目前，我们仅使用根应用组件中的路由名称。

## 将所有内容整合在一起

既然我们有了所有基本组件，让我们使它们协同工作，以便从一个路由过渡到另一个路由。

我们需要为应用编写的第一件事是 index.html 文件。

以下是其完整代码：

```
code/routes/routing/src/index.html
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>Routing</title>
  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root>Loading ...</app-root>
</body>
</html>
```

到现在，这段代码应该很熟悉了，除了这一行：

```
<base href="/">
```

这一行声明了 base HTML 标签。此标签传统上用于告诉浏览器在哪里查找使用相对路径声明的图像和其他资源。

事实证明，Angular Router 也依赖此标签来确定如何构建其路由信息。

例如，如果我们有一个路径为 /hello 的路由，而我们的 base 元素声明 href="/app"，则应用程序将使用 /app/* 作为具体路径。

不过，有时 Angular 应用程序的开发人员无法访问应用程序 HTML 的 head 部分。例如，在重用较大的预先存在的应用程序的页眉和页脚时，情况便是如此。

幸运的是，对于这种情况有一种解决方法。您可以在配置 NgModule 时，通过使用 APP_BASE_HREF 提供者以编程方式声明应用程序基路径：

```
@NgModule({
  declarations: [ RoutesDemoApp ],
  imports: [
    BrowserModule,
    RouterModule.forRoot(routes) // <-- routes
  ],
  bootstrap: [ RoutesDemoApp ],
  providers: [
    { provide: LocationStrategy, useClass: HashLocationStrategy },
    { provide: APP_BASE_HREF, useValue: '/' } // <--- this right here
  ]
})
```

在 providers 中放置 { provide: APP_BASE_HREF, useValue: '/' } 相当于在应用程序 HTML 头部使用 <base href="/" />。

部署到生产环境时，我们还可以使用 --base-href 命令行选项设置 base-href 的值。

## 创建组件

在进入主应用组件之前，让我们创建 3 个简单的组件，每个路由一个。

### HomeComponent

HomeComponent 将只有一个显示“Welcome！”的 h1 标签。以下是 HomeComponent 的完整代码：



```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-home',
  templateUrl: './home.component.html',
  styleUrls: ['./home.component.css']
})
export class HomeComponent implements OnInit {
  constructor() { }

  ngOnInit() {
  }
}
```

和模板：

```
<h1>Welcome Home!</h1>
```

## AboutComponent

同样，AboutComponent 只会有一个基本的 h1：

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-about',
  templateUrl: './about.component.html',
  styleUrls: ['./about.component.css']
})
export class AboutComponent implements OnInit {
  constructor() { }

  ngOnInit() {
  }
}
```

和模板：

code/routes/routing/src/app/about/about.component.html

```
<h1>About Us</h1>
```

## ContactComponent

同样，与 AboutComponent 一样：

code/routes/routing/src/app/contact/contact.component.ts

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-contact',
  templateUrl: './contact.component.html',
  styleUrls: ['./contact.component.css']
})
export class ContactComponent implements OnInit {

  constructor() { }

  ngOnInit() {
  }

}
```

和模板：

code/routes/routing/src/app/contact/contact.component.html

```
<h1>Contact Us</h1>
```

这些组件并没有什么特别有趣的地方，因此我们继续来看主 app.module.ts 文件。

## Application Component

现在我们需要创建根级别的“应用程序”组件，将所有内容串联起来。

我们先从核心和路由器包中导入所需的内容：

code/routes/routing/src/app.module.ts

```ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';
import {
  RouterModule,
  Routes
}
```

接下来导入上面创建的三个组件：

code/routes/routing/src/app.module.ts

```ts
import { AppComponent } from './app.component';
import { HomeComponent } from './home/home.component';
import { ContactComponent } from './contact/contact.component';
import { AboutComponent } from './about/about.component';
```

对于根组件，我们将使用两个路由指令：RouterOutlet 和 RouterLink。当我们将 RouterModule 放入 NgModule 的 imports 部分时，这些指令以及所有其他常见路由指令都会被导入。

回顾一下，RouterOutlet 指令用于指示模板中应在哪里渲染路由内容。这在 AppComponent 模板中由 <router-outlet></router-outlet> 片段表示。

RouterLink 指令用于创建指向我们路由的导航链接：

code/routes/routing/src/app/app.component.html

```html
<div class="page-header">
<div class="container">
<h1>Router Sample</h1>
<div class="navLinks">
<a [routerLink]="['/home']">Home</a>
<a [routerLink]="['/about']">About Us</a>
<a [routerLink]="['/contact']">Contact Us</a>
|
<a [routerLink]="['/products']">Products</a>
<a [routerLink]="['/login']">Login</a>
<a [routerLink]="['/protected']">Protected</a>
</div>
</div>
<div id="content">
<div class="container">
<router-outlet></router-outlet>
</div>
</div>
```

使用 [routerLink] 将指示 Angular 接管点击事件，然后根据路由定义发起路由切换到正确位置。

## Configuring the Routes

接下来，我们声明路由，创建符合 Routes 类型的对象数组：

code/routes/routing/src/app/app.module.ts

```ts
26 const routes: Routes = [
27   // basic routes
28   { path: '', redirectTo: 'home', pathMatch: 'full' },
29   { path: 'home', component: HomeComponent },
30   { path: 'about', component: AboutComponent },
31   { path: 'contact', component: ContactComponent },
32   { path: 'contactus', redirectTo: 'contact' },
]
```

code/routes/routing/src/app/app.module.ts

```ts
50 @NgModule({
51   declarations: [
52     AppComponent,
53     HomeComponent,
54     ContactComponent,
55     AboutComponent,
56     LoginComponent,
57     ProtectedComponent,
58   ],
59   imports: [
60     BrowserModule,
61     FormsModule,
62     HttpClientModule,
63     RouterModule.forRoot(routes), // <-- routes
64
65     // added this for our child module
66     ProductsModule
67   ],
68   providers: [
69     // uncomment this for "hash-bang" routing
70     // { provide: LocationStrategy, useClass: HashLocationStrategy }
71     AUTH_PROVIDERS,
72     LoggedInGuard
73   ],
74   bootstrap: [AppComponent]
75 })
76 export class AppModule { }
```

请注意，我们将所有必要组件都放在 declarations 中。如果我们要路由到某个组件，则需要在某个 NgModule（无论是此模块还是导入的模块）中声明它。

在 imports 中，我们有 RouterModule.forRoot(routes)。RouterModule.forRoot(routes) 是一个函数，它会获取我们的路由，配置路由器，并返回一系列依赖项，例如 RouteRegistry、Location 以及其他几个使路由正常工作所需的类。

在 providers 中，我们有：

```
{ provide: LocationStrategy, useClass: HashLocationStrategy }
```

让我们深入了解这一行想要实现什么。

## Routing Strategies

Angular 应用程序解析和创建路由定义之间路径的方式称为位置策略。

在 Angular 1 中，这被称为路由模式。

默认策略是 PathLocationStrategy，也就是我们所说的 HTML5 路由。使用此策略时，路由由常规路径表示，例如 /home 或 /contact。

我们可以通过将 LocationStrategy 类绑定到新的具体策略类来更改应用程序使用的位置策略。

除了使用默认的 PathLocationStrategy，我们还可以使用 HashLocationStrategy。

我们默认使用哈希策略的原因是，如果使用 HTML5 路由，我们的 URL 将变成常规路径（即不使用哈希/锚标签）。

这样，当你点击链接并在客户端导航时（例如从 /about 到 /contact），路由就会正常工作。

如果刷新页面，我们不是向服务器请求根 URL（即正在提供的内容），而是请求 /about 或 /contact。因为 /about 没有已知页面，服务器将返回 404。

此默认策略适用于基于哈希的路径，例如 /#/home 或 /#/contact，服务器将其理解为 / 路径。（这也是 Angular 1 中的默认模式。）

> 假设你想在生产环境中使用 HTML5 模式，该如何设置？
> 要使用 HTML5 模式路由，你需要配置服务器，将每个“缺失”的路由重定向到根 URL。
> Angular CLI 原生支持此功能，但请注意，它不一定在你的服务器上默认有效。在 routes/routing 项目中，你可以通过简单执行 ng serve 来使用 HTML5 路由。

如果我们想让示例应用程序使用此新策略，首先需要导入 LocationStrategy 和 HashLocationStrategy，然后将该位置策略添加到 NgModule 的 providers 中。

> 如果你愿意，也可以编写自己的策略。你只需要扩展 LocationStrategy 类并实现相关方法。一个好的起点是阅读 HashLocationStrategy 或 PathLocationStrategy 类的 Angular 源代码。

## Running the application

现在你可以进入应用程序根目录（code/routes/routing）并运行 npm start 来启动应用程序。

当你在浏览器中输入 http://localhost:4200/ 时，应该能看到主路由已渲染：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_288_0.png)

## Home Route

请注意，浏览器中的 URL 已重定向到 http://localhost:4200/home⁶⁴。

⁶⁴http://localhost:4200/home

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_289_0.png)

## About Route





![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_290_0.png)

联系我们路由

## 路由参数

在我们的应用中，我们经常希望导航到特定资源。例如，假设我们有一个新闻网站，并且有许多文章。每篇文章可能都有一个 ID，如果我们有一篇 ID 为 3 的文章，那么我们可以通过访问以下 URL 来导航到该文章：

```
`/articles/3`
```

如果我们有一篇 ID 为 4 的文章，我们将在以下地址访问它：

```
`/articles/4`
```

等等。

显然，我们不想为每篇文章都写一个路由，而是希望使用一个变量，即路由参数。我们可以通过在路径段前加上冒号 : 来指定路由接受参数，如下所示：

```
/route/:param
```

因此，在我们的示例新闻网站中，我们可以将路由指定为：

```
/product/:id
```

要向路由器配置添加参数，我们可以这样指定路由路径：

```
const routes: Routes = [
  { path: 'product/:id', component: ProductComponent },
];
```

当我们访问路由 /product/123 时，123 部分将作为 id 路由参数传递给我们的路由。

但是，我们如何检索给定路由的参数呢？这就是使用路由参数的地方。

## ActivatedRoute

要使用路由参数，我们需要先导入 ActivatedRoute：

```
import { ActivatedRoute } from '@angular/router';
```

接下来，我们将 ActivatedRoute 注入到组件的构造函数中。例如，假设我们有一个指定以下内容的 Routes：

```
const routes: Routes = [
  { path: 'product/:id', component: ProductComponent }
];
```

然后，当我们编写 ProductComponent 时，我们将 ActivatedRoute 添加为构造函数参数之一：

```
export class ProductComponent {
  id: string;
  constructor(private route: ActivatedRoute) {
    route.params.subscribe(params => { this.id = params['id']; });
  }
}
```

请注意，route.params 是一个可观察对象。我们可以使用 .subscribe 将参数的值提取为一个具体值。在此示例中，我们将 params['id'] 的值赋给组件上的 id 实例变量。

现在，当我们访问 /product/230 时，我们组件的 id 属性将接收 230。

## 音乐搜索应用

现在让我们来开发一个更复杂的应用程序。我们将构建一个具有以下功能的音乐搜索应用程序：

- 1. 搜索与给定术语匹配的曲目
- 2. 在网格中显示匹配的曲目
- 3. 点击艺术家名称时显示艺术家详细信息
- 4. 点击专辑名称时显示专辑详细信息和曲目列表
- 5. 点击歌曲名称时显示歌曲详细信息并允许用户播放预览

## 面向活跃人群的 Sportify 音乐

## 搜索

rhapsody in blue 搜索

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_293_0.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_293_1.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_293_2.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_293_3.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_293_4.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_293_5.png)

我们音乐应用的搜索视图

此应用程序需要的路由如下：

- /search - 搜索表单和结果
- /artists/:id - 艺术家信息，由 Spotify ID 表示
- /albums/:id - 专辑信息，包含使用 Spotify ID 的曲目列表
- /tracks/:id - 曲目信息和预览，同样使用 Spotify ID

示例代码 本节示例的完整代码可以在示例代码的 routes/music 文件夹中找到。该文件夹包含一个 README.md 文件，其中提供了构建和运行项目的说明。

我们将使用 Spotify API65 来获取关于曲目、艺术家和专辑的信息。

## 第一步

我们需要先处理的第一个文件是 app.module.ts。让我们先从导入将要使用的 Angular 类开始。

```
code://routes/music/src/app/app.module.ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';
import {
  RouterModule,
  Routes
} from '@angular/router';
import {
  LocationStrategy,
  HashLocationStrategy,
  APP_BASE_HREF
} from '@angular/common';
import { AppComponent } from './app.component';
import { AlbumComponent } from './album/album.component';
import { ArtistComponent } from './artist/artist.component';
```

现在我们已经有了导入，让我们考虑一下每个路由将使用的组件。

- 对于搜索路由，我们将创建一个 SearchComponent。该组件将与 Spotify API 通信以执行搜索，然后在网格上显示结果。
- 对于艺术家路由，我们将创建一个 ArtistComponent，用于显示艺术家的信息
- 对于专辑路由，我们将创建一个 AlbumComponent，用于显示专辑中的曲目列表
- 对于曲目路由，我们将创建一个 TrackComponent，用于显示曲目并让我们播放歌曲的预览

由于这个新组件需要与 Spotify API 交互，看来我们需要构建一个使用 http 模块来调用 API 服务器的服务。

我们的应用程序中的一切都取决于数据，所以让我们先构建 SpotifyService。

## SpotifyService

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_295_0.png)

我们将实现的第一个方法是 searchTrack，它将根据给定的搜索术语搜索曲目。

Spotify API 文档中记录的端点之一是搜索端点⁶⁴。

这个端点正好满足我们的需求：它接受一个查询（使用 q 参数）和一个 type 参数。

在此示例中，查询即搜索术语。由于我们正在搜索歌曲，因此应使用 type=track。

服务的第一个版本可能如下所示：

```
class SpotifyService {
  constructor(public http: HttpClient) {
  }

  searchTrack(query: string) {
    let params: string = [
      `q=${query}`,
      'type=track'
    ].join('&');

    let queryURL: string = `https://api.spotify.com/v1/search?${params}`;
    return this.http.request(queryURL)
  }
}
```

这段代码会向 URL https://api.spotify.com/v1/search67 发送 HTTP GET 请求，将我们的查询作为搜索词，并将 type 硬编码为 track。

这个 http 调用返回一个 Observable。我们更进一步，使用 RxJS 的 map 函数来转换我们将获得的结果（即 http 模块的 Response 对象），并将其解析为 JSON，从而得到一个对象。

任何调用 searchTrack 的函数随后都需要使用 Observable API 来订阅响应，如下所示：

```
service
  .searchTrack('query')
  .subscribe((res: any) => console.log('Got object', res))
```

## SearchComponent

既然我们有了一个用于执行曲目搜索的服务，现在可以开始编写 SearchComponent 了。

同样，我们从导入部分开始：

```
code/routes/music/src/app/search/search.component.ts

1 /*
2  * Angular
3  */
4 
5 import {Component, OnInit} from '@angular/core';
6 import {
7   Router,
8   ActivatedRoute,
9 } from '@angular/router';
10 
11 /*
12  * Services
13  */
14 import {SpotifyService} from './spotify_service';
```

在这里，我们导入了刚刚创建的 SpotifyService 类等内容。

这里的目标是将每个结果曲目并排渲染在卡片上，如下所示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_298_0.png)

音乐应用卡片

然后我们开始编写组件。我们使用 `search` 作为选择器，进行一些导入，并使用以下模板。模板有点长，因为我们使用 CSS 框架 Bootstrap⁶⁸ 为其添加了一些合理的样式，但相对于我们迄今所做的工作，它并不特别复杂：

## code/routes/music/src/app/search/search.component.html

```
<h1>Search</h1>

<p>
<input type="text" #newquery
[value]="query"
(keydown.enter)="submit(newquery.value)">
<button (click)="submit(newquery.value)">Search</button>
</p>

<div *ngIf="results">
<div *ngIf="results.length">
No tracks were found with the term '{{ query }}'
</div>

<div *ngIf="results.length">
<h2>Results</h2>

<div class="row">
<div class="col-sm-6 col-md-4" *ngFor="let t of results">
<div class="thumbnail">
<div class="content">
<img src="{{ t.album.images[0].url }}" class="img-responsive">
<div class="caption">
<h3>
<a [routerLink]="['/artists', t.artists[0].id]">
{{ t.artists[0].name }}
</a>
</h3>
<br>
<p>
<a [routerLink]="['/tracks', t.id]">
{{ t.name }}
</a>
</p>
</div>
<div class="attribution">
<h4>
<a [routerLink]="['/albums', t.album.id]">
{{ t.album.name }}
</a>
</h4>
</div>
</div>
```





44 </div>
45 </div>
46 </div>
47 </div>
48 </div>

## 搜索字段

让我们来拆解一下HTML模板。

这第一部分将包含搜索字段：

```
code/routes/music/src/app/search/search.component.html

3 <p>
4   <input type="text" #newquery
5     [value]="query"
6     (keydown.enter)="submit(newquery.value)">
7   <button (click)="submit(newquery.value)">Search</button>
8 </p>
```

这里我们有输入字段，并将其DOM元素的value属性绑定到我们组件的query属性。

我们还为这个元素提供了一个名为#newquery的模板变量。现在我们可以在模板代码中通过newquery.value访问这个输入的值。

按钮将触发组件的submit方法，并将输入字段的值作为参数传递。

我们还希望在用户按下“Enter”时触发submit，因此我们在输入上绑定keydown.enter事件。

## 搜索结果和链接

下一部分显示结果。我们依赖NgFor指令来遍历结果对象中的每个曲目：

```
code/routes/music/src/app/search/search.component.html

18		<div class="row">
19			<div class="col-sm-6 col-md-4" *ngFor="let t of results">
20				<div class="thumbnail">
```

对于每个曲目，我们显示艺术家名称：

```
code/routes/music/src/app/search/search.component.html

24			<h3>
25				<a [routerLink]="['/artists', t.artists[0].id]">
26					{{ t.artists[0].name }}
27				</a>
28			</h3>
```

注意我们如何使用RouterLink指令重定向到['/artists', t.artists[0].id]。

这就是我们为给定路由设置路由参数的方式。假设我们有一个id为abc123的艺术家。当点击此链接时，应用程序将导航到/artist/abc123（其中abc123是:id参数）。

稍后我们将展示如何在处理此路由的组件中检索此值。

现在我们显示曲目：

```
code/routes/music/src/app/search/search.component.html

30			<p>
31				<a [routerLink]="['/tracks', t.id]">
32					{{ t.name }}
33				</a>
34			</p>
```

还有专辑：

```
code/routes/music/src/app/search/search.component.html

38   <a [routerLink]="['/albums', t.album.id]">
39       {{ t.album.name }}
40   </a>
41
</h4>
```

## SearchComponent类

让我们先看看构造函数：

```
code/routes/music/src/app/search/search.component.ts

22 export class SearchComponent implements OnInit {
23   query: string;
24   results: Object;
25
26   constructor(private spotify: SpotifyService,
27     private router: Router,
28     private route: ActivatedRoute) {
29     this.route
30     .queryParams
31     .subscribe(params => { this.query = params['query'] || ''; });
32   }
```

这里我们声明了两个属性：

- query用于当前搜索词，以及
- results用于搜索结果

在构造函数中，我们注入了SpotifyService（我们上面创建的）、Router和ActivatedRoute，并将它们作为类的属性。

在我们的构造函数中，我们订阅queryParams属性——这让我们可以访问查询参数，例如搜索词（params['query']）。

在类似http://localhost/#/search?query=cats&order=ascending的URL中，queryParams以对象形式为我们提供参数。这意味着我们可以用params['order']访问order（在此例中为ascending）。

还要注意queryParams与route.params不同。route.params匹配路由中的参数，而queryParams匹配查询字符串中的参数。

在这种情况下，如果没有query参数，我们将this.query设置为空字符串。

## search

在我们的SearchComponent中，我们将调用SpotifyService并呈现结果。有两种情况我们想要运行搜索：

当用户：

- - 输入搜索查询并提交表单
- - 使用查询参数中的给定URL导航到此页面（例如，有人共享了链接或收藏了页面）

为了执行这两种情况的实际搜索，我们创建search方法：

```
code/routes/music/src/app/search/search.component.ts

43 search(): void {
44   console.log('this.query', this.query);
45   if (!this.query) {
46     return;
47   }
48
49   this.spotify
50     .searchTrack(this.query)
51     .subscribe((res: any) => this.renderResults(res));
52 }
```

search函数使用this.query的当前值来知道搜索什么。因为我们在构造函数中订阅了queryParams，我们可以确定this.query始终具有最新的值。

然后我们订阅searchTrack Observable，每当发出新结果时，我们就调用renderResults。

```
code/routes/music/src/app/search/search.component.ts

54   renderResults(res: any): void {
55     this.results = null;
56     if (res && res.tracks && res.tracks.items) {
57       this.results = res.tracks.items;
58     }
59   }
```

我们将results声明为组件属性。每当其值更改时，视图将由Angular自动更新。

## 页面加载时搜索

如上所述，如果URL包含搜索查询，我们希望能够直接跳转到结果。

为此，我们将实现Angular路由器提供的一个钩子，在我们的组件初始化时运行。

> 但这不就是构造函数的用途吗？嗯，是的也不是。是的，构造函数用于初始化值，但如果你想编写良好、可测试的代码，你希望尽量减少构造对象的副作用。所以请记住，你应该始终将组件的初始化逻辑放在下面这样的钩子中。

以下是ngOnInit方法的实现：

```
code/routes/music/src/app/search/search.component.ts

34   ngOnInit(): void {
35     this.search();
36   }
```

要使用ngOnInit，我们导入了OnInit类并声明我们的组件实现OnInit。

如你所见，我们只是在这里执行搜索。由于我们搜索的术语来自URL，所以没问题。

## submit

现在让我们看看当用户提交表单时我们做什么。

```
code/routes/music/src/app/search/search.component.ts
38 submit(query: string): void {
39   this.router.navigate(['search'], { queryParams: { query: query } })
40   .then(_ => this.search());
41 }
```

我们手动告诉路由器导航到搜索路由，并提供一个查询参数，然后执行实际搜索。

这样做有一个很大的好处：如果我们重新加载浏览器，我们将看到相同的搜索结果被呈现。我们可以说我们正在**将搜索词持久化到URL中**。

## 把所有内容放在一起

以下是SearchComponent类的完整列表：

```
code/routes/music/src/app/search/search.component.ts
1 /**
2  * Angular
3  */
4
5 import { Component, OnInit } from '@angular/core';
6 import {
7   Router,
8   ActivatedRoute,
9 } from '@angular/router';
10
11 /* Services
12 */
13 import { SpotifyService } from './../spotify.service';
14
15 @Component({
16   selector: 'app-search',
17   templateUrl: './search.component.html',
18   styleUrls: ['./search.component.css']
19 })
20 export class SearchComponent implements OnInit {
21   query: string;
22   results: Object;
23
24   constructor(private spotify: SpotifyService,
25     private router: Router,
26     private route: ActivatedRoute) {
27     this.route
28     .queryParams
29     .subscribe(params => { this.query = params['query'] || ''; });
30   }
31
32   ngOnInit(): void {
33     this.search();
34   }
35
36   submit(query: string): void {
37     this.router.navigate(['search'], { queryParams: { query: query } })
38     .then(_ => this.search());
39   }
40
41   search(): void {
42     console.log('this.query', this.query);
43     if (!this.query) {
44       return;
45     }
46
47     this.spotify
48       .searchTrack(this.query)
49       .subscribe((res: any) => this.renderResults(res));
50   }
51
52   renderResults(res: any): void {
53     this.results = null;
54     if (res && res.tracks && res.tracks.items) {
55       this.results = res.tracks.items;
56     }
57   }
58 }
```

## 尝试搜索

现在我们已经完成了搜索的代码，让我们试一下：



## Spotify 面向活跃人群的音乐

Home Add

## Search

andre de sapato novo Search

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_0.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_1.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_2.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_3.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_4.png)

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_308_5.png)

试用搜索

我们可以点击艺术家、曲目或专辑链接来导航到相应的路由。

### TrackComponent

对于曲目路由，我们使用 TrackComponent。它基本上显示曲目名称、专辑封面图片，并允许用户使用 HTML5 音频标签播放预览：

```
code/routes/music/src/app/track/track.component.html

<div *ngIf="track">
  <h1>{{ track.name }}</h1>
  <p>
    <img src="{{ track.album.images[1].url }}"/>
  </p>
  <p>
    <audio controls src="{{ track.preview_url }}"></audio>
  </p>
  <p><a href (click)="back()">Back</a></p>
</div>
```

像我们之前为搜索所做的那样，我们将使用 Spotify API。让我们重构 searchTrack 方法，并提取另外两个可重用的有用方法：

```
code/routes/music/src/app/spotify.service.ts

export class SpotifyService {
  static BASE_URL = "https://api.spotify.com/v1";

  constructor(private http: HttpClient) {}

  query(URL: string, params?: Array<string>): Observable<any> {
    let queryURL = `${SpotifyService.BASE_URL}${URL}`;
    if (params) {
      queryURL = `${queryURL}?${params.join("&")}`;
    }
    const apiKey = environment.spotifyApiKey;
    const headers = new HttpHeaders({
      Authorization: `Bearer ${apiKey}`
    });

    const options = {
      headers: headers
    };

    return this.http.request("GET", queryURL, options);
  }

  search(query: string, type: string): Observable<any> {
    return this.query("/search", ["q=${query}", "type=${type}"]);
  }
}
```

现在我们将这些方法提取到了 SpotifyService 中，注意 searchTrack 变得多么简单：

```
code/routes/music/src/app/spotify.service.ts

searchTrack(query: string): Observable<any> {
  return this.search(query, "track");
}
```

现在让我们创建一个方法，允许我们正在构建的组件根据曲目 ID 检索曲目信息：

```
code/routes/music/src/app/spotify.service.ts

getTrack(id: string): Observable<any> {
  return this.query("/tracks/${id}");
}
```

现在我们可以在 TrackComponent 的新 ngOnInit 方法中使用 getTrack 了：

### code/routes/music/src/app/track/track.component.ts

```
ngOnInit(): void {
  this.spotify
    .getTrack(this.id)
    .subscribe((res: any) => this.renderTrack(res));
}
```

其他组件的工作方式类似，并使用 SpotifyService 中的 get* 方法根据 ID 检索关于艺术家或曲目的信息。

### 总结音乐搜索

现在我们有一个功能相当完善的音乐搜索和预览应用。试着搜索几首你喜欢的曲子并试用一下！

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_312_0.png)

## 路由非你莫属

### 路由钩子

在更改路由时，我们有时可能想要执行某些操作。一个经典的例子是身份验证。假设我们有一个 **登录** 路由和一个 **受保护** 路由。

我们希望只有在登录页面提供了正确的用户名和密码时，才允许应用进入 **受保护** 路由。

为了做到这一点，我们需要挂钩到路由的生命周期，并在 **受保护** 路由被激活时请求通知。然后我们可以调用身份验证服务，询问用户是否提供了正确的凭据。

为了检查组件是否可以被激活，我们在路由配置的 `canActivate` 键中添加一个 **守卫类**。

让我们重新审视我们的初始应用程序，添加登录和密码输入字段以及一个新的 **受保护** 路由，该路由仅在我们提供特定用户名和密码组合时才有效。

> > 示例代码 本节中的示例代码基于第一部分，可在示例代码的 routes/routing 文件夹中找到。该文件夹包含一个 README.md，其中提供了构建和运行项目的说明。

### AuthService

让我们创建一个非常简单且最小的服务实现，负责资源的身份验证和授权：

```
code/routes/routing/src/app/auth.service.ts
import { Injectable } from '@angular/core';

@Injectable()
export class AuthService {
  login(user: string, password: string): boolean {
    if (user === 'user' && password === 'password') {
      localStorage.setItem('username', user);
      return true;
    }

    return false;
  }
}
```

如果提供的 user/password 对分别等于 'user' 和 'password'，login 方法将返回 true。此外，当匹配时，它将使用 localStorage 保存用户名。这也将作为一个标志，用于指示是否有活跃的登录用户。

> > 如果你不熟悉，localStorage 是 HTML5 提供的键/值对，允许你在浏览器中持久化信息。API 非常简单，基本上允许设置、检索和删除项目。有关更多信息，请参阅 MDN 上的 Storage 接口文档^69

69 https://developer.mozilla.org/en-US/docs/Web/API/Storage

logout 方法只是清除用户名值：

```
code/routes/routing/src/app/auth.service.ts

logout(): any {
  localStorage.removeItem('username');
}
```

最后两个方法：

- getUser 返回用户名或 null
- isLoggedIn 使用 getUser() 来返回 true，如果我们有用户

这些方法的代码如下：

```
code/routes/routing/src/app/auth.service.ts

getUser(): any {
  return localStorage.getItem('username');
}

isLoggedIn(): boolean {
  return this.getUser() !== null;
}
```

我们要做的最后一件事是导出 AUTH_PROVIDERS，以便它可以被注入到我们的应用中：

```
code/routes/routing/src/app/auth.service.ts

export const AUTH_PROVIDERS: Array<any> = [
  { provide: AuthService, useClass: AuthService }
];
```

现在我们有了 AuthService，可以将其注入到我们的组件中，以登录用户、检查当前登录用户、注销用户等。

稍后，我们还将在路由器中使用它来保护 ProtectedComponent。但首先，让我们创建我们用来登录的组件。

### LoginComponent

此组件将显示登录表单（在没有登录用户的情况下），或显示带有用户信息和注销链接的小横幅。

这里的相关代码是 `login` 和 `logout` 方法：

```
code/routes/routing/src/app/login/login.component.ts

export class LoginComponent {
  message: string;

  constructor(public authService: AuthService) {
    this.message = '';
  }

  login(username: string, password: string): boolean {
    this.message = '';
    if (!this.authService.login(username, password)) {
      this.message = 'Incorrect credentials.';
      setTimeout(function() {
        this.message = '';
      }.bind(this), 2500);
    }

    return false;
  }

  logout(): boolean {
    this.authService.logout();
    return false;
  }
}
```

一旦我们的服务验证了凭据，我们就登录用户。

组件模板有两个片段，根据用户是否登录来显示。

第一个是登录表单，受 *ngIf="!authService.getUser()" 保护：

```
code/routes/routing/src/app/login/login.component.html

</div>

<form class="form-inline" *ngIf="authService.getUser()">
  <div class="form-group">
    <label for="username">User: (type)</label>
    <input class="form-control" name="username" #username>
  </div>

  <div class="form-group">
    <label for="password">Password: (type)</label>
    <input class="form-control" type="password" name="password" #password>
  </div>

  <a class="btn btn-default" (click)="login(username.value, password.value)">
    Submit
  </a>
</form>
```

以及包含注销链接的信息横幅，受反向条件 *ngIf="authService.getUser()" 保护：

```
code/routes/routing/src/app/login/login.component.html

<div class="well" *ngIf="authService.getUser()">
  Logged in as <b>{{ authService.getUser() }}</b>
  <a href (click)="logout()">Log out</a>
</div>
```

当我们有身份验证错误时，还会显示另一段代码片段：

```
code/routes/routing/src/app/login/login.component.html

<div class="alert alert-danger" role="alert" *ngIf="message">
  {{ message }}
</div>
```

现在我们可以处理用户登录了，让我们创建一个将在用户登录后保护的资源。




## ProtectedComponent 和路由守卫

## ProtectedComponent

在保护组件之前，它需要先存在。我们的 ProtectedComponent 非常简单：

```
code/routes/routing/src/app/protected/protected.component.ts
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-protected',
  templateUrl: './protected.component.html',
  styleUrls: ['./protected.component.css']
})
export class ProtectedComponent implements OnInit {

  constructor() { }

  ngOnInit() {
  }

}
```

模板将显示一些受保护的内容：

```
code/routes/routing/src/app/protected/protected.component.html
<h1>Protected!</h1>
<p>
  Protected content
</p>
```

我们希望该组件仅对已登录用户可访问。但如何实现呢？

答案是使用带有实现 CanActivate 的守卫类的路由钩子 canActivate。

## LoggedInGuard

我们创建一个新文件 logged-in.guard.ts：

```
code/routes/routing/src/app/logged-in.guard.ts

/* tslint:disable max-line-length */
import { Injectable } from '@angular/core';
import {
  CanActivate,
  ActivatedRouteSnapshot,
  RouterStateSnapshot
} from '@angular/router';
import { Observable } from 'rxjs/Observable';
import { AuthService } from './auth.service';

@Injectable()
export class LoggedInGuard implements CanActivate {
  constructor(private authService: AuthService) {}

  canActivate(
    next: ActivatedRouteSnapshot,
    state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
    const isLoggedIn = this.authService.isLoggedIn();
    console.log('canActivate', isLoggedIn);
    return isLoggedIn;
  }
}
```

Angular CLI 包含用于创建守卫的生成器。因此，可以使用命令创建此文件：ng generate guard logged-in

我们的守卫声明它实现了 CanActivate 接口。通过实现 canActivate 方法即可满足此要求。

我们在构造函数中将 AuthService 注入此类，并将其保存为私有变量 authService。

在 canActivate 函数中，我们检查 this.authService 以查看用户是否已登录。

## 配置路由

要配置路由以使用此守卫，需要执行以下操作：

- 1. 导入 LoggedInGuard
- 2. 在路由配置中使用 LoggedInGuard
- 3. 将 LoggedInGuard 包含在提供者列表中（以便可以注入）

我们在 app.module.ts 中完成所有这些步骤。

我们导入 LoggedInGuard：

```
code/routes/routing/src/app/app.module.ts

23 import { AUTH_PROVIDERS } from './auth.service';
24 import { LoggedInGuard } from './logged-in.guard';
```

我们将带有守卫的 canActivate 添加到受保护的路由：

```
code/routes/routing/src/app/app.module.ts

26 const routes: Routes = [
27   // basic routes
28   { path: '', redirectTo: 'home', pathMatch: 'full' },
29   { path: 'home', component: HomeComponent },
30   { path: 'about', component: AboutComponent },
31   { path: 'contact', component: ContactComponent },
32   { path: 'contactus', redirectTo: 'contact' },

  // authentication demo
  { path: 'login', component: LoginComponent },

  { path: 'protected',
  component: ProtectedComponent,
  canActivate: [ LoggedInGuard ]
  },

  // nested
  { path: 'products',
  component: ProductsComponent,
  children: childRoutes
  }

];
```

我们将 LoggedInGuard 添加到提供者列表中：

```
code/routes/routing/src/app/app.module.ts

68 providers: [
69 // uncomment this for "hash-bang" routing
70 // { provide: LocationStrategy, useClass: HashLocationStrategy }
71 AUTH_PROVIDERS,
72 LoggedInGuard
73 ],
```

## 登录

我们导入 `LoginComponent`：

```
code/routes/routing/src/app/app.module.ts

19 import { LoginComponent } from './login/login.component';
```

然后要访问它，我们有：

- 1. 链接到 `LoginComponent` 的路由
- 2. 指向受保护路由的新链接

现在当我们在浏览器中打开应用程序时，可以看到新的登录表单和新的受保护链接：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_321_0.png)

## Auth 应用 - 初始页面

如果点击 Protected 链接，您将看到没有任何事情发生。如果尝试手动访问 http://localhost:4200/protected⁷⁰，也是如此。

现在在表单中输入用户名 user 和密码 password，然后点击 Submit。您将看到当前用户现在显示在横幅上：

⁷⁰http://localhost:4200/protected

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_322_0.png)

Auth 应用 - 已登录

而且，果然，如果我们点击 Protected 链接，它会被重定向并渲染组件：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_323_0.png)

## Auth 应用 - 受保护区域

**安全注意事项：** 在过度依赖客户端路由保护来保障安全之前，了解客户端路由保护的工作原理非常重要。也就是说，您应将客户端路由保护视为一种用户体验形式，而非安全形式。

归根结底，您的应用中提供给客户端的所有 JavaScript 都可以被检查，无论用户是否已登录。

因此，如果您有需要保护的敏感数据，必须使用服务器端身份验证来保护它。也就是说，要求用户提供 API 密钥（或身份验证令牌），服务器在每次数据请求时对其进行验证。

编写完整的全栈身份验证系统超出了本书的范围。需要知道的重要一点是，客户端路由保护不一定能阻止任何人查看这些路由背后的 JavaScript 页面。

## 嵌套路由

嵌套路由是指在其他路由中包含路由的概念。通过嵌套路由，我们可以封装父路由的功能，并使该功能应用于子路由。

假设我们有一个网站，其中有一个区域让用户了解我们的团队，称为 **Who we are?**，另一个用于我们的 **Products**。

我们可能会认为 **Who we are?** 的完美路由是 /about，而产品的路由是 /products。

当我们访问这些区域时，我们正在高兴地显示所有团队成员和所有产品。

当网站增长，我们现在需要显示团队中每个人的个别信息以及我们销售的每个产品的信息时会发生什么？

为了支持此类场景，路由器允许用户定义嵌套路由。

要做到这一点，您可以拥有多个嵌套的 `router-outlet`。因此，应用程序的每个区域可以有自己的子组件，这些子组件也有自己的 `router-outlets`。

让我们通过一个示例来澄清问题。

在此示例中，我们将有一个产品部分，用户可以通过访问一个漂亮的 URL 来查看两个突出的产品。对于所有其他产品，路由将使用产品 ID。

### 配置路由

我们将从在 `app.module.ts` 文件中描述 `products` 路由开始：

```
const routes: Routes = [
  // basic routes
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'contact', component: ContactComponent },
  { path: 'contactus', redirectTo: 'contact' },

  // authentication demo
  { path: 'login', component: LoginComponent },
  {
    path: 'protected',
    component: ProtectedComponent,
    canActivate: [ LoggedInGuard ]
  },

  // nested
  {
    path: 'products',
    component: ProductsComponent,
    children: childRoutes
  }
];
```

请注意，products 有一个 children 参数。它来自哪里？我们在一个新模块中定义了 childRoutes：ProductsModule。让我们来看看：

## ProductsModule

ProductsModule 将有自己的路由配置：

```
code/routes/routing/src/app/products/products.module.ts

export const routes: Routes = [
  { path: '', redirectTo: 'main', pathMatch: 'full' },
  { path: 'main', component: MainComponent },
  { path: 'more-info', component: MoreInfoComponent },
  { path: ':id', component: ProductComponent },
];
```

请注意，第一个对象中有一个空路径。我们这样做是为了当访问 /products 时，将被重定向到 main 路由。

我们需要查看的另一个路由是 :id。在这种情况下，当用户访问不匹配任何其他路由的内容时，它将回退到此路由。斜杠后传递的所有内容都将提取为路由的一个参数，称为 id。

现在在组件模板中，我们将有指向每个静态子路由的链接：

```
code/routes/routing/src/app/products/products.component.html

<div class="navLinks">
  <a [routerLink]="['./main']">Main</a> |
  <a [routerLink]="['./more-info']">More Info</a> |
```

您可以看到，路由链接都采用 ['./main'] 格式，前面带有 ./ 。这表示您希望相对于当前路由上下文导航到 Main 路由。

您也可以使用 ['products', 'main'] 表示法来声明路由。缺点是，这样做的话，子路由会感知父路由，如果您移动此组件或重复使用它，就必须重写路由链接。

在链接之后，我们将添加一个输入，用户可以在其中输入产品 ID，以及一个用于导航到该 ID 的按钮，最后添加我们的 router-outlet：


```
code/routes/routing/src/app/products/products.component.html

<h2>Products</h2>

<div class="navLinks">
  <a [routerLink]="['./main']">Main</a> |
  <a [routerLink]="['./more-info']">More Info</a> |
  Enter id: <input #id size="6">
  <button (click)="goToProduct(id.value)">Go to button</button>
</div>

<div class="products-area">
  <router-outlet></router-outlet>
</div>
```

让我们来看看 ProductsComponent 的定义：

```
code/routes/routing/src/app/products/products.component.ts

import { Component } from '@angular/core';
import {
  ActivatedRoute,
  Router
} from '@angular/router';

@Component({
  selector: 'app-products',
  templateUrl: './products.component.html',
  styleUrls: ['./products.component.css']
})
export class ProductsComponent {
  constructor(private router: Router, private route: ActivatedRoute) {
  }

  goToProduct(id: string): void {
    this.router.navigate(['./', id], {relativeTo: this.route});
  }
}
```

首先，在构造函数中，我们为 Router 声明了一个实例变量，因为我们将使用该实例按 ID 导航到产品。

当我们想要访问特定产品时，我们使用 goToProduct 方法。在 goToProduct 中，我们调用路由器的 navigate 方法，并提供路由名称和包含路由参数的对象。在我们的例子中，我们只是传递 id。

请注意，我们在 navigate 函数中使用相对 ./ 路径。为了使用它，我们还将 relativeTo 对象传递给选项，这告诉路由器该路径相对于哪个路由。

现在，如果我们运行应用程序，将看到主页面：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_328_0.png)

## 嵌套路由应用

如果您点击 Products 链接，将被重定向到 /products/main，渲染效果如下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_329_0.png)

### 嵌套路由应用 - 产品部分

该细灰线下方的所有内容均使用主应用程序的 router-outlet 进行渲染。

点状红线内的内容在 ProductComponent 的 router-outlet 中渲染。这就是您指示父路由和子路由如何渲染的方式。

当我们访问其中一个产品链接，或者在文本框中输入 ID 并单击 Go 时，新内容将在 ProductComponent 的 outlet 中渲染：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_330_0.png)

### 嵌套路由应用 - 按 ID 查看产品

还值得注意的是，Angular 应用程序路由器足够智能，会优先处理具体路由（例如 /products/spotify），而非参数化路由（例如 /products/123）。这样一来，/products/spotify 永远不会由更通用的通配符路由 /products/:id 处理。

### 重定向和链接嵌套路由

简单回顾一下，如果我们想在顶级路由上下文中访问名为 MyRoute 的路由，则使用 ['myRoute']。只有在同一顶级上下文中才有效。

如果您在子组件中，并尝试链接或重定向到 ['myRoute']，它将尝试查找兄弟路由并报错。在这种情况下，您需要使用带有前导斜杠的 ['./myRoute']。

类似地，如果我们在顶级上下文中，并想要链接或重定向到子路由，则需要在路由定义数组中使用多个元素。

假设我们想要访问 Show 路由，它是 Product 路由的子路由。在这种情况下，我们使用 ['product', 'show'] 作为路由定义。

## 总结

正如我们所见，新的 Angular 路由器非常强大且灵活。现在去为您的应用程序进行路由吧！

# Angular 中的数据架构

## 数据架构概览

管理数据可能是编写可维护应用程序时最棘手的方面之一。有大量方法可以将数据导入您的应用程序：

- AJAX HTTP 请求
- WebSockets
- IndexedDB
- LocalStorage
- Service Workers
- 等等。

数据架构问题涉及诸如：

- 我们如何将所有这些不同的来源汇总为一个连贯的系统？
- 我们如何避免由意外副作用引起的错误？
- 我们如何合理地构建代码，以便更易于维护和新团队成员上手？
- 当数据变化时，我们如何让应用程序尽可能快地运行？

多年来，MVC 一直是应用程序中构建数据架构的标准模式：模型包含域逻辑，视图显示数据，控制器将所有内容联系在一起。问题是，我们已经了解到 MVC 并不直接适用于客户端 Web 应用程序。

在数据架构领域出现了复兴，正在探索许多新思想。例如：

- **MVW / 双向数据绑定**：Model-View-Whatever 是一个用于描述 Angular 1 默认架构的术语。$scope 提供双向数据绑定 - 整个应用程序共享相同的数据结构，一个区域的变化会传播到应用程序的其余部分。
- **Flux**，使用单向数据流。在 Flux 中，Stores 保存数据，Views 渲染 Store 中的内容，Actions 更改 Store 中的数据。设置 Flux 稍微麻烦一些，但其理念是，由于数据只向一个方向流动，因此更容易推理。
- **Observables**：Observables 为我们提供数据流。我们订阅这些流，然后执行操作以响应变化。RxJS 是 JavaScript 最流行的响应式流库，它为我们提供了强大的操作符来组合对数据流的操作。

这些思想有很多变体。例如：

- Flux 是一种模式，而非实现。存在 **许多** 不同的 Flux 实现（就像存在许多 MVC 实现一样）
- 不可变性是上述所有数据架构的常见变体。
- Falcor 是一个强大的框架，可帮助将客户端模型绑定到服务器端数据。Falcor 通常与 Observables 类型的数据架构一起使用。

## Angular 中的数据架构

Angular 在允许的数据架构方面极其灵活。对一个项目有效的数据策略不一定对另一个项目有效。因此，Angular 不规定特定的技术栈，而是试图使使用您选择的任何架构都变得容易（同时仍保持快速性能）。

这的好处是，您可以灵活地将 Angular 适应几乎任何情况。缺点是，您必须自己决定什么适合您的项目。

别担心，我们不会让您独自做出这个决定！在接下来的章节中，我们将介绍如何使用其中一些模式来构建应用程序。

## 使用 Observables 的数据架构 - 第 1 部分：服务

### Observables 和 RxJS

在 Angular 中，我们可以构建应用程序，以 Observables 作为数据架构的骨干。使用 Observables 来构建数据称为响应式编程。

但是，Observables 和响应式编程到底是什么？响应式编程是一种处理异步数据流的方式。Observables 是我们用来实现响应式编程的主要数据结构。但我承认，这些术语可能并不那么清楚。因此，我们将在本章余下部分查看一些具体示例，这些示例应该更有启发性。

### 注意：需要一些 RxJS 知识

我想指出，本书主要不是关于响应式编程。有几本其他很好的资源可以教您响应式编程的基础知识，您应该阅读它们。我们在下面列出了一些。

请将本章视为关于如何使用 RxJS 和 Angular 的教程，而不是对 RxJS 和响应式编程的详尽介绍。

在本章中，我将详细解释我们遇到的 RxJS 概念和 API。但是，请注意，如果 RxJS 对您来说仍然很新，您可能需要用其他资源来补充此处的内容。





## 本章中使用 Underscore.js

Underscore.js 是一个流行的库，它为 JavaScript 数据结构（如 `Array` 和 `Object`）提供函数式操作符。在本章中，我们大量使用它，与 RxJS 一起使用。如果你在代码中看到 `__`，例如 `_.map` 或 `_.sortBy`，请知道我们正在使用 Underscore.js 库。你可以在这里找到 Underscore.js 的文档。

## 学习响应式编程和 RxJS

如果你刚开始学习 RxJS，我建议你先阅读这篇文章：

- 你一直错过的响应式编程入门，作者 Andre Staltz

当你对 RxJS 背后的概念有了一定了解后，这里有一些链接可以帮助你进一步学习：

- 创建流应使用哪些静态操作符？
- 在流上应使用哪些实例操作符？
- RxMarbles - 流上各种操作的交互式图表

在本章中，我将提供指向 RxJS API 文档的链接。RxJS 文档包含大量优秀的示例代码，有助于阐明不同流和操作符的工作原理。

**我必须使用 RxJS 才能使用 Angular 吗？** - 不，你绝对不需要。
Observable 是你可以与 Angular 一起使用的许多模式之一。我们将在后面更多地讨论你可以使用的其他数据模式。

77 http://underscorejs.org/
78 https://underscorejs.org/
79 https://gist.github.com/staltz/868e7e9bc2a8c8e1f754
80 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/gettingstarted/which-static.md
81 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/gettingstarted/which-instance.md
82 http://rxmarbles.com

我要给你一个公平的警告：最初学习 RxJS 可能会有点绕脑筋。但相信我，你会掌握它的，而且这很值得。这里有一些关于流的重要概念，你可能会觉得有帮助：

- 1. Promise 只发出一个值，而流发出许多值。 - 流在你的应用中承担与 Promise 相同的角色。如果你已经从回调转向 Promise，你就会知道 Promise 在可读性和数据维护方面相对于回调是一大改进。同样，流改进了 Promise 模式，因为我们可以持续响应流上的数据变化（与 Promise 的一次性 resolve 相对）
- 2. 命令式代码“拉取”数据，而响应式流“推送”数据 - 在响应式编程中，我们的代码订阅以接收变化通知，流将数据“推送”给这些订阅者
- 3. RxJS 是函数式的 - 如果你喜欢 map、reduce 和 filter 等函数式操作符，那么你会在 RxJS 中感到如鱼得水，因为流在某种意义上是列表，因此强大的函数式操作符都适用
- 4. 流是可组合的 - 可以将流视为对数据进行操作的管道。你可以订阅流的任何部分，甚至将它们组合起来创建新流

## 聊天应用概览

在本章中，我们将使用 RxJS 构建一个聊天应用。这是一张截图：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_338_0.png)

## 完成的聊天应用程序

通常我们会在书中展示每一行代码。但是，这个聊天应用程序有很多组成部分，因此在本章中，我们不会在文本中包含每一行代码。你可以在文件夹 code/rxjs/rxjs-chat 中找到本章的示例代码。我们将在适当的地方指出每个过滤器，以便你可以查看上下文。

在这个应用程序中，我们提供了一些你可以与之聊天的机器人。打开代码并试试看：

```
cd code/rxjs/rxjs-chat
npm install
npm start
```

现在在浏览器中打开 http://localhost:4200。

注意这个应用程序的几点：

- 你可以点击线程与另一个人聊天
- 机器人会根据其个性回复你的消息
- 右上角的未读消息计数与未读消息数量保持同步

让我们看看这个应用程序的构建概览。我们有

- 3 个顶级 Angular 组件
- 3 个模型
- 和 3 个服务

让我们逐一查看它们。

## 组件

页面被分解为三个顶级组件：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_340_0.png)

## 聊天顶级组件

- ChatNavBarComponent - 包含未读消息计数
- ChatThreadsComponent - 显示可点击的线程列表，以及最近的消息和对话头像
- ChatWindowComponent - 显示当前线程中的消息，并带有一个用于发送新消息的输入框

## 模型

这个应用程序也有三个模型：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_341_0.png)

- User - 存储聊天参与者的信息
- Message - 存储单个消息
- Thread - 存储消息集合以及关于对话的一些数据

## 服务

在这个应用中，我们的每个模型都有一个对应的 *服务*。服务是单例对象，承担两个角色：

- 1. 提供应用程序可以订阅的数据流
- 2. 提供添加或修改数据的操作

例如，UsersService：

- 发布一个发出当前用户的流，并且
- 提供一个 setCurrentUser 函数，用于设置当前用户（即，从 currentUser 流中发出当前用户）

## 摘要

从高层次来看，应用程序的数据架构很简单：

- 服务维护发出模型（例如 Messages）的流
- 组件订阅这些流，并根据最新值进行渲染

例如，ChatThreads 组件监听来自 ThreadService 的最新线程列表，而 ChatWindow 订阅最新的消息列表。

在本章的其余部分，我们将深入探讨如何使用 Angular 和 RxJS 实现这一点。我们将首先实现我们的模型，然后看看如何创建服务来管理我们的流，最后实现组件。

## 实现模型

让我们从简单的事情开始，看看模型。

## User

我们的 User 类很简单。我们有 id、name 和 avatarSrc。

```
code/rxjs/rxjs-chat/src/app/user/user.model.ts

import { uuid } from '../util/uuid';

/**
 * A User represents an agent that sends messages
 */
export class User {
  id: string;

  constructor(public name: string,
    public avatarSrc: string) {
    this.id = uuid();
  }
}
```

> 注意上面我们在构造函数中使用了 TypeScript 的简写。当我们说 public name: string 时，我们告诉 TypeScript：1. 我们希望 name 是这个类的公共属性，2. 在创建新实例时将参数值赋给该属性。

## Thread

同样，Thread 也是一个简单的 TypeScript 类：
code/rxjs/rxjs-chat/src/app/thread/thread.model.ts

```typescript
import { Message } from './../message/message.model';
import { vuid } from './../util/vuid';

/**
 * Thread represents a group of Users exchanging Messages
 */
export class Thread {
  id: string;
  lastMessage: Message;
  name: string;
  avatarSrc: string;

  constructor(id?: string,
              name?: string,
              avatarSrc?: string) {
    this.id = id || vuid();
    this.name = name;
    this.avatarSrc = avatarSrc;
  }
}
```

请注意，我们在 Thread 中存储了对 lastMessage 的引用。这样我们就可以在线程列表中显示最近消息的预览。

## Message

Message 也是一个简单的 TypeScript 类，但在这种情况下，我们使用略有不同的构造函数形式：

```
code/rxjs/rxjs-chat/src/app/message/message.model.ts

import { User } from './../user/user.model';
import { Thread } from './../thread/thread.model';
import { uuid } from './../util/uid';

/**
 * Message represents one message being sent in a Thread
 */
export class Message {
  id: string;
  sentAt: Date;
  isRead: boolean;
  author: User;
  text: string;
  thread: Thread;

  constructor(obj?: any) {
    this.id          = obj && obj.id          || uuid();
    this.isRead      = obj && obj.isRead      || false;
    this.sentAt      = obj && obj.sentAt      || new Date();
    this.author      = obj && obj.author      || null;
    this.text        = obj && obj.text        || null;
    this.thread      = obj && obj.thread      || null;
  }
}
```

你在这里看到的构造函数中的模式允许我们模拟在构造函数中使用关键字参数。使用此模式，我们可以使用可用的任何数据创建新的 Message，而不必担心参数的顺序。例如，我们可以这样做：

```
let msg1 = new Message();
```

- 或者这样

```
let msg2 = new Message({
  text: "Hello Nate Murray!"
})
```

现在我们已经看过了模型，让我们看看我们的第一个服务：UsersService。





## 实现 UsersService

UsersService 的目的是为我们的应用程序提供一个了解当前用户的地方，并在当前用户发生变化时通知应用程序的其余部分。

我们需要做的第一件事是创建一个 TypeScript 类并添加 @Injectable 装饰器。

```
code:rxjs/rxjs-chat/src/app/user/users.service.ts

export class UsersService {
  // 'currentUser' contains the current user
  currentUser: Subject<User> = new BehaviorSubject<User>(null);

  public setCurrentUser(newUser: User): void {
    this.currentUser.next(newUser);
  }
}
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_345_0.png)

我们创建一个类，可以将其作为依赖项用于应用程序中的其他组件。简而言之，依赖注入的两个好处是：

- 我们让 Angular 处理对象的生命周期，并且
- 注入的组件更容易测试。

我们将在依赖注入一章中详细介绍 @Injectable，但结果是我们现在可以像这样将其他依赖项注入到构造函数中：

```
class UsersService {
  constructor(public someOtherService: SomeOtherService) {
    // do something with 'someOtherService' here
  }
}
```

### currentUser 流

接下来，我们设置一个用于管理当前用户的流：

```
code/rxjs/rxjs-chat/src/app/user/users.service.ts
12 currentUser: Subject<User> = new BehaviorSubject<User>(null);
```

这里有很多内容，让我们来拆解一下：

- 我们正在定义一个名为 currentUser 的实例变量，它是一个 Subject 流。
- 具体来说，currentUser 是一个 BehaviorSubject，将包含 User。
- 但是，此流的第一个值为 null（构造函数参数）。

如果你不太熟悉 RxJS，那么可能不知道 Subject 或 BehaviorSubject 是什么。你可以将 Subject 视为一个“读/写”流。

> 从技术上讲，Subject^81 同时继承自 Observable^82 和 Observer^83

流的一个后果是，由于消息会立即发布，新订阅者可能会错过流的最新值。BehaviorSubject 补偿了这一点。

BehaviorSubject^84 有一个特殊属性，即它存储最后一个值。这意味着流的任何订阅者都将接收最新值。这对我们来说非常好，因为这意味着应用程序的任何部分都可以订阅 UsersService.currentUser 流并立即知道当前用户是谁。

### 设置新用户

我们需要一种方法，在当前用户发生变化时（例如登录）将新用户发布到流中。

有两种方法可以为此公开 API：

- *81 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/subjects/subject.md
- *82 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/observable.md
- *83 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/observer.md
- *84 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/subjects/behaviorsubject.md

### 1. 直接将新用户添加到流中：

更新当前用户最直接的方法是让 UsersService 的客户端直接将新 User 发布到流中，如下所示：

```
UsersService.currentUser.subscribe((newUser) => {
  console.log('New User is: ', newUser.name);
})
```

```
// => New User is: originalUserName
```

```
let u = new User('Nate', 'anImgSrc');
UsersService.currentUser.next(u);
```

```
// => New User is: Nate
```

> 请注意，这里我们在 Subject 上使用 next 方法将新值推送到流中

这里的优点是我们可以重用流中的现有 API，因此我们没有引入任何新代码或 API

### 2. 创建 setCurrentUser(newUser: User) 方法

更新当前用户的另一种方法是在 UsersService 上创建一个帮助器方法，如下所示：

```
code/rxjs/rxjs-chat/src/app/user/users.service.ts
14 public setCurrentUser(newUser: User): void {
15   this.currentUser.next(newUser);
16 }
```

你会注意到我们仍然在 currentUser 流上使用 next 方法，那么为什么要费心这样做呢？

因为将 currentUser 的实现与流的实现解耦是有价值的。通过在 setCurrentUser 调用中封装 next

我们为自己留出了空间，可以更改 UsersService 的实现而不会破坏我们的客户端。

在这种情况下，我不会强烈推荐其中一种方法胜过另一种，但它可能对大型项目的可维护性产生重大影响。

> 第三种选择是让更新公开它们自己的流（即，我们放置更改当前用户操作的流）。我们将在下面的 MessagesService 中探讨此模式。

### UsersService.ts

把它们放在一起，我们的 UsersService 如下所示：

code/rxjs/rxjs-chat/src/app/user/users.service.ts

```
import { Injectable } from '@angular/core';
import { Subject, BehaviorSubject } from 'rxjs';
import { User } from './user.model';

/**
 * UserService manages our current user
 */
@Injectable()
export class UsersService {
  // 'currentUser' contains the current user
  currentUser: Subject<User> = new BehaviorSubject<User>(null);

  public setCurrentUser(newUser: User): void {
    this.currentUser.next(newUser);
  }
}

export const userServiceInjectables: Array<any> = [
  UsersService
];
```

## MessagesService

MessagesService 是此应用程序的支柱。在我们的应用中，所有消息都通过 MessagesService 流动。

与我们的 UsersService 相比，我们的 MessagesService 拥有更复杂的流。构成我们 MessagesService 的有五个流：3 个“数据管理”流和 2 个“操作”流。

三个数据管理流是：

- newMessages - 仅发布每个新消息一次
- messages - 发布当前消息的数组
- updates - 对消息执行操作

### newMessages 流

newMessages 是一个 Subject，将仅发布每个新消息一次。

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

export class MessagesService {
  // a stream that publishes new messages only once
  newMessages: Subject<Message> = new Subject<Message>();
}
```

如果需要，我们可以定义一个帮助器方法将消息添加到此流中：

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

addMessage(message: Message): void {
  this.newMessages.next(message);
}
```

另外，拥有一个流来获取某个线程中不来自特定用户的所有消息也很有帮助。例如，考虑 Echo Bot：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_350_0.png)

真成熟，Echo Bot

在实现 Echo Bot 时，我们不希望进入无限循环并将机器人的消息重复发送给它自己。

要实现这一点，我们可以订阅 newMessages 流并过滤掉所有满足以下条件的消息：

- 属于此线程，并且
- 不是由机器人编写的。

你可以这样理解：对于给定的 Thread，我希望获得一个“属于”此 User 的消息流。

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

94 messagesForThreadUser(thread: Thread, user: User): Observable<Message> {
95   return this.newMessages
96     .filter((message: Message) => {
97       // belongs to this thread
98       return message.thread.id === thread.id &&
99       // and isn't authored by this user
100       message.author.id !== user.id;
101   });
102 }
```

messagesForThreadUser 接受一个 Thread 和一个 User，并返回一个新的消息流，这些消息在该 Thread 上进行过滤且不是由该 User 编写的。也就是说，这是此 Thread 中“其他所有人”的消息流。

### messages 流

而 newMessages 发布单个消息，messages 流则发布最近消息的数组。

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

19 messages: Observable<Message[]>;
```

> 类型 Message[] 与 Array<Message> 相同。编写相同内容的另一种方式是：Observable<Array<Message>>。当我们将 messages 的类型定义为 Observable<Message[]> 时，我们的意思是此流发布一个数组（消息数组），而不是单个消息。

那么 messages 如何填充呢？为此，我们需要讨论 updates 流和一种新模式：操作流。

### 操作流模式

其想法如下：



- 我们将在 messages 中维护状态，它将保存一个最新消息的数组
- 我们使用一个 updates 流，它是一个 **函数流**，用于应用到消息上

你可以这样理解：任何放在 updates 流上的函数都会改变当前消息列表。放在 `updates` 流上的函数应该接受一个 **`Messages` 列表** 然后 **返回一个 `Messages` 列表**。让我们通过在代码中创建一个接口来正式化这个想法：

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

interface IMessagesOperation extends Function {
  (messages: Message[]): Message[];
}
```

让我们定义我们的 updates 流：

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

// 'updates' receives _operations_ to be applied to our 'messages'
// It's a way we can perform changes on *all* messages (that are currently
// stored in 'messages')
updates: Subject<any> = new Subject<any>();
```

请记住，updates 接收将应用于我们消息列表的 `operations`。但是我们如何建立这种连接呢？我们在 `MessagesService` 的构造函数中这样做：

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

constructor() {
  this.messages = this.updates
    // watch the updates and accumulate operations on the messages
    .scan((messages: Message[],
      operation: IMessagesOperation) => {
      return operation(messages);
    },
    initialMessages)
  // make sure we can share the most recent list of messages across anyone
}
```

这段代码引入了一个新的流函数：scan^85。如果你熟悉函数式编程，scan 很像 reduce：它为传入流中的每个元素运行该函数并累积一个值。scan 特别之处在于它会为每个中间结果发出一个值。也就是说，它不会在发出结果之前等待流完成，这正是我们想要的。

当我们调用 this.updates.scan 时，我们正在创建一个订阅 updates 流的新流。在每次传递中，我们会得到：

- 1. 我们正在累积的消息和
- 2. 要应用的新操作。

然后我们返回新的 Message[]。

## 共享流

关于流需要知道的一件事是，它们默认不可共享。也就是说，如果一个订阅者从流中读取一个值，该值可能会永远消失。在我们的消息案例中，我们希望 1. 在许多订阅者之间共享同一个流，以及 2. 为任何“迟到”的订阅者重播最后一个值。

- publishReplay 让我们在多个订阅者之间共享订阅，并向未来的订阅者重播 n 个值。（参见 publish^86 和 replay^87）
- refCount^86 - 通过管理可观察对象何时发出值，使使用 publish 的返回值更加容易

- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/scan.md
- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/publish.md
- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/replay.md
- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/refcount.md

## 等等，refCount 到底做什么？

refCount 理解起来有点棘手，因为它与如何管理“热”和“冷”可观察对象有关。我们不会深入解释其工作原理，而是将读者引向：

- RxJS 文档中关于 refCount^99
- Rx 入门：热和冷可观察对象^90
- RefCount 大理石图^91

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

32 // watch the updates and accumulate operations on the messages
33 .scan((messages: Message[],
34     operation: (IMessagesOperation) => {
35         return operation(messages);
36     },
37     initialMessages)
38
39 // make sure we can share the most recent list of messages across anyone
40 // who’s interested in subscribing and cache the last known list of
41 // messages
42 .publishReplay(1)
.refCount();
```

## 将消息添加到 messages 流

现在我们可以这样向 messages 流添加一个 Message：

```
var myMessage = new Message(/** params here... */);

updates.next((messages: Message[]) => {
    return messages.concat(myMessage);
})
```

- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/refcount.md
- http://www.introtx.com/Content/v1.0.10621.14/HotAndColdObservables.html#RefCount
- http://reactivex.io/documentation/operators/refcount.html

上面，我们正在向 updates 流添加一个操作。其效果是 messages “订阅”了该流，因此它将应用该操作，将我们的 newMessage 连接到累积的消息列表上。

> 如果这需要几分钟来琢磨，没关系。如果你不习惯这种编程风格，可能会觉得有点陌生。

上述方法的一个问题是使用起来有点冗长。最好是不必每次都写那个内部函数。我们可以这样做：

```
addMessage(newMessage: Message) {
  updates.next((messages: Message[]): Message[] => {
    return messages.concat(newMessage);
  })
}
```

```
// somewhere else
```

```
var myMessage = new Message(/* params here... */);
MessagesService.addMessage(myMessage);
```

这好了一点，但它不是“响应式方式”。部分原因是，创建消息的这个动作与其他流不可组合。（此外，此方法绕过了我们的 newMessages 流。稍后会详细说明。）

创建新消息的响应式方式是拥有一个接受要添加到列表中的 Messages 的流。同样，如果你不习惯这样思考，这可能有点新鲜。以下是实现方法：

首先我们创建一个名为 create 的“动作流”。（“动作流”这一术语仅用于描述其在我们服务中的角色。流本身仍然是一个常规 Subject）：

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

// action streams
create: Subject<Message> = new Subject<Message>();
```

接下来，在我们的构造函数中，我们配置 create 流：

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

this.create
  .map(function(message: Message): IMessagesOperation {
    return (messages: Message[]) => {
      return messages.concat(message);
    };
  });
```

map 运算符很像 JavaScript 中的内置 Array.map 函数，只不过它作用于流。也就是说，它为流中的每个项目运行一次该函数，并发出函数的返回值。

在这里，我们的意思是“对于作为输入接收的每个 Message，返回一个将此消息添加到列表中的 IMessageOperation”。换句话说，这个流将发出一个 **函数**，它接受 Messages 列表并将此 Message 添加到我们的消息列表中。

现在我们有了 create 流，还有一件事要做：我们需要将其实际连接到 updates 流。我们通过使用 subscribe 来实现这一点。

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

58	this.create
59		.map(function(message: Message): IMessagesOperation {
60			return (messages: Message[]) => {
61				return messages.concat(message);
62			};
63		})
64		.subscribe(this.updates);
```

我们在这里做的是 *订阅* updates 流以监听 create 流。这意味着如果 create 接收到一个 Message，它将发出一个 IMessagesOperation，该操作将被 updates 接收，然后 Message 将被添加到 messages 中。

这里有一个图显示我们当前的情况：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_357_0.png)

从 create 流开始创建新消息

这很棒，因为这意味着我们得到了几样东西：

- 1. 来自 messages 的当前消息列表
- 2. 处理当前消息列表上操作的一种方式（通过 updates）
- 3. 一个易于使用的流，用于将 create 操作放入我们的 updates 流中（通过 create）





在我们代码中的任何地方，如果我们想要获取最新的消息列表，只需去 messages 流即可。但我们有一个问题，**我们仍然没有将这个流连接到 newMessages 流。**

如果我们有一种方法可以轻松地将这个流与来自 newMessages 的任何 Message 连接起来，那将很棒。事实证明，这真的很简单：

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts
this.newMessages
.subscribe(this.create);
```

现在我们的图表如下所示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_358_0.png)

创建新消息，从 newMessages 流开始

现在我们的流程完成了！这是两全其美：我们可以通过 newMessages 订阅单个消息的流，但如果我们只想要最新的列表，可以订阅 messages。

值得指出这种设计的一些影响：如果你直接订阅 newMessages，你必须小心下游可能发生的变化。这里有三点需要考虑：首先，你显然不会收到应用于 Messages 的任何下游更新。其次，在这种情况下，我们有可变的 Message 对象。所以如果你订阅 newMessages 并存储对 Message 的引用，该 Message 的属性可能会改变。第三，在你想要利用我们 Messages 的可变性的情况下，你可能无法做到。考虑一种情况，我们可以在更新队列上放置一个操作，对每个 Message 进行副本然后对副本进行变更。（这可能比我们在这里做的更好的设计。）在这种情况下，你不能依赖直接从 newMessages 发出的任何 Message 处于其“最终”状态。话虽说，只要你记住这些注意事项，你就不应该遇到太多麻烦。

## 我们的已完成 MessagesService

以下是已完成的 MessagesService 的样子：

```
code/rxjs/rxjs-chat/src/app/messages/messages.service.ts
import { Injectable } from '@angular/core';
import { Subject, Observable } from 'rxjs';
import { User } from './../user/user.model';
import { Thread } from './../thread/thread.model';
import { Message } from './../message/message.model';

const initialMessages: Message[] = [];

interface IMessagesOperation extends Function {
  (messages: Message[]): Message[];
}

@Injectable()
export class MessagesService {
  // a stream that publishes new messages only once
16 newMessages: Subject<Message> = new Subject<Message>();
17
18 // 'messages' is a stream that emits an array of the most up to date messages
19 messages: Observable<Message[]>;
20
21 // 'updates' receives operations to be applied to our 'messages'
22 // it's a way we can perform changes on *all* messages (that are currently
23 // stored in 'messages')
24 updates: Subject<any> = new Subject<any>();
25
26 // action streams
27 create: Subject<Message> = new Subject<Message>();
28 markThreadAsRead: Subject<any> = new Subject<any>();
29
30 constructor() {
31 this.messages = this.updates
32 // watch the updates and accumulate operations on the messages
33 .scan((messages: Message[],
34 operation: IMessagesOperation) => {
35 return operation(messages);
36 },
37 initialMessages)
38
39 // make sure we can share the most recent list of messages across anyone
40 // who's interested in subscribing and cache the last known list of
41 // messages
42 .publishReplay(1)
43 .refCount();
44
45 // 'create' takes a Message and then puts an operation (the inner function)
46 // on the 'updates' stream to add the Message to the list of messages.
47 //
48 // That is, for each item that gets added to 'create' (by using 'next')
49 // this stream emits a concat operation function.
50 //
51 // Next we subscribe 'this.updates' to listen to this stream, which means
52 // that it will receive each operation that is created
53 //
54 // Note that it would be perfectly acceptable to simply modify the
55 // "addMessage" function below to simply add the inner operation function to
56 // the update stream directly and get rid of this extra action stream
57 // entirely. The pros are that it is potentially clearer. The cons are that
58 // the stream is no longer composable.
59 this.create
60 .map(function(message: Message): IMessagesOperation {
return (messages: Message[]) => {
  return messages.concat(message);
};
}).
.subscribe(this.updates);

this.newMessages
  .subscribe(this.create);

// similarly, 'markThreadAsRead' takes a Thread and then puts an operation
// on the 'updates' stream to mark the Messages as read
this.markThreadAsRead
  .map((thread: Thread) => {
    return (messages: Message[]) => {
      return messages.map((message: Message) => {
        // note that we're manipulating 'message' directly here. Mutability
        // can be confusing and there are lots of reasons why you might want
        // to, say, copy the Message object or some other 'immutable' here
        if (message.threadId === thread.id) {
          message.isRead = true;
        }
        return message;
      });
    };
  })
  .subscribe(this.updates);
}

// an imperative function call to this action stream
addMessage(message: Message): void {
  this.newMessages.next(message);
}

messagesForThreadUser(thread: Thread, user: User): Observable<Message> {
  return this.newMessages
    .filter((message: Message) => {
      // belongs to this thread
      return message.threadId === thread.id &&
        // and isn't authored by this user
        (message.author.id !== user.id);
    });
}
}
}
export const messagesServiceInjectables: Array<any> = [
MessagesService
];
```

## 试用 MessagesService

如果你还没有，现在是打开代码并玩弄 MessagesService 的好时机，以了解它的工作原理。我们在 code/rxjs/rxjs-chat/src/app/message/messages.service.spec.ts 中有一个你可以开始的示例。

> 要在本项目中运行测试，打开终端，然后：
>
> cd /path/to/code/rxjs/rxjs-chat / <-- 你的路径会有所不同
> npm install
> npm run test

让我们先创建几个我们的模型实例来使用：

```
import { MessagesService } from './messages.service';
import { Message } from './message.model';
import { Thread } from './../thread/thread.model';
import { User } from './../user/user.model';
describe('MessagesService', () => {
  it('should test', () => {
    const user: User = new User('Nate', '');
    const thread: Thread = new Thread('t1', 'Nate', '');
    const m1: Message = new Message({
      author: user,
      text: 'Hi!',
      thread: thread
    });
    const m2: Message = new Message({
      author: user,
      text: 'Bye!',
      thread: thread
    });
  });
});
```

## 接下来让我们订阅几个流：

```
code/rxjs/rxjs-chat/src/app/message/messages.service.spec.ts
```

```
const messagesService: MessagesService = new MessagesService();
// listen to each message individually as it comes in
messagesService.newMessages
 .subscribe((message: Message) => {
 console.log('=> newMessages: ' + message.text);
});
// listen to the stream of most current messages
messagesService.messages
 .subscribe((messages: Message[]) => {
 console.log('=> messages: ' + messages.length);
});
messagesService.addMessage(m1);
messagesService.addMessage(m2);
// => messages: 1
// => newMessages: Hi!
// => messages: 2
// => newMessages: Bye!
});
});
```

请注意，尽管我们先订阅了 newMessages，并且 newMessages 是由 addMessage 直接调用的，但我们的 messages 订阅首先被记录。原因是 messages 订阅 newMessages 比我们在这个测试中的订阅更早（在 MessagesService 实例化时）。你不应该在代码中依赖独立流的顺序，但它之所以这样工作值得思考。

玩弄 MessagesService 并了解那里的流。我们将在下一节中使用它们，在那里我们构建 ThreadsService。

## ThreadsService

在我们的 ThreadsService 中，我们将定义四个分别发出以下内容的流：

- 1. 当前 Threads 集合的映射（在 threads 中）
- 2. 按时间顺序排列的 Threads 列表，最新的在前（在 orderedThreads 中）
- 3. 当前选定的 Thread（在 currentThread 中）
- 4. 当前选定 Thread 的 Messages 列表（在 currentThreadMessages 中）

让我们逐步了解如何构建每个流，并在过程中了解更多关于 RxJS 的知识。

## 当前 Threads 集合的映射（在 threads 中）

让我们先定义我们的 ThreadsService 类和将发出 Threads 的实例变量：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts
1 import { Injectable } from '@angular/core';
2 import { Subject, BehaviorSubject, Observable } from 'rxjs/Rx';
3 import { Thread } from './thread.model';
4 import { Message } from '../message/message.model';
5 import { MessagesService } from '../message/messages.service';
6 import * as _ from 'lodash';
7
8 @Injectable()
9 export class ThreadsService {
10

11 // 'threads' is an observable that contains the most up to date list of threads
12 threads: Observable<{ [key: string]: Thread }>;
```



请注意，此流将发出一个映射（对象），其中线程的 ID 作为字符串键，线程本身作为值。

要创建一个维护当前线程列表的 Stream，我们首先附加到 messagesService.messages 流：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

12 threads: Observable<{ [key: string]: Thread }>;
```

请回顾，每当向流中添加新消息时，messages 将发出当前消息的数组。我们将查看每条消息，并希望返回线程的唯一列表。

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

27 this.threads = messagesService.messages
28 .map((messages: Message[]) => {
29 const threads: {[key: string]: Thread} = {};
30 // Store the message's thread in our accumulator 'threads'
31 messages.map((message: Message) => {
32 threads[message.thread.id] = threads[message.thread.id] ||
33 message.thread;
```

请注意上面，每次我们都会创建一个新的线程列表。这样做的原因是，我们稍后可能会删除一些消息（例如，退出对话）。因为我们每次都会重新计算线程列表，所以如果某个线程没有消息，我们自然会“删除”它。

在线程列表中，我们希望通过使用该线程中最新消息的文本来显示聊天预览。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_366_0.png)

## 带聊天预览的线程列表

为了实现这一点，我们将为每个线程存储最新的消息。我们通过比较 sentAt 时间来知道哪条消息最新：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

34  // Cache the most recent message for each thread
35  const messagesThread: Thread = threads[message.thread.id];
36  if (!messagesThread.lastMessage ||
37      messagesThread.lastMessage.sentAt < message.sentAt() {
38    messagesThread.lastMessage = message;
39  }
40  });
41  return threads;
42 });
```

将所有内容整合在一起，threads 如下所示：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

```ts
this.threads = messagesService.messages
  .map((messages: Message[]) => {
    const threads: { [key: string]: Thread } = {};
    // Store the message's thread in our accumulator 'threads'
    messages.map((message: Message) => {
      threads[message.thread.id] = threads[message.thread.id] ||
        message.thread;
    });
    // Cache the most recent message for each thread
    const messagesThread: Thread = threads[message.thread.id];
    if (!messagesThread.lastMessage) {
      messagesThread.lastMessage.sentAt < message.sentAt) {
      messagesThread.lastMessage = message;
    }
    return threads;
  });
```
```

## 试用 ThreadsService

让我们试用一下我们的 ThreadsService。首先，我们将创建一些用于操作的模型：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.spec.ts

```ts
import { Message } from '.././message/message.model';
import { Thread } from './thread.model';
import { User } from '.././user/user.model';

import { ThreadsService } from './threads.service';
import { MessagesService } from '.././message/messages.service';
import * as _ from 'lodash';

describe('ThreadsService', () => {
  it('should collect the Threads from Messages', () => {

    const nate: User = new User('Nate Murray', '');
    const felipe: User = new User('Felipe Coury', '');

    const t1: Thread = new Thread('t1', 'Thread 1', '');
    const t2: Thread = new Thread('t2', 'Thread 2', '');
  });
```
```

```
const m1: Message = new Message({
  author: 'nate',
  text: 'HI!',
  thread: t1
});

const m2: Message = new Message({
  author: 'felipe',
  text: 'where did you get that hat?',
  thread: t1
});

const m3: Message = new Message({
  author: 'nate',
  text: 'Did you bring the briefcase?',
  thread: t2
});
```

现在让我们创建我们的服务实例：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.spec.ts
```

```
const messagesService: MessagesService = new MessagesService();
const threadsService: ThreadsService = new ThreadsService(messagesService);
```

> 请注意，这里我们将 messagesService 作为参数传递给 ThreadsService 的构造函数。通常我们让依赖注入系统为我们处理此事。但在我们的测试中，我们可以自己提供依赖项。

让我们订阅 threads 并记录传入的内容：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.spec.ts
37 const threadsService: ThreadsService = new ThreadsService(messagesService);
38
39 threadsService.threads
40 .subscribe((threadIdx: { [key: string]: Thread }) => {
41 const threads: Thread[] = values(threadIdx);
42 const threadNames: string = _.map(threads, (t: Thread) => t.name)
43 .join(', ');
44 console.log('=> threads (${threads.length}): ${threadNames} ');
45 });
46
47 messagesService.addMessage(m1);
48 messagesService.addMessage(m2);
49 messagesService.addMessage(m3);
50
51 // => threads (1): Thread 1
52 // => threads (1): Thread 1
53 // => threads (2): Thread 1, Thread 2
54
55 });
56 });
```

## 按时间顺序排列的线程列表，最新优先（在 orderedthreads 中）

threads 为我们提供了一个映射，它充当线程列表的“索引”。但我们希望线程视图按照最新消息进行排序。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_370_0.png)

## 按时间排序的线程列表

让我们创建一个新流，返回按最新消息时间排序的线程数组：

我们将从将 orderedThreads 定义为实例属性开始：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

14    // 'orderedThreads' contains a newest-first chronological list of threads
15    orderedThreads: Observable<Thread[]>;
```

接下来，在构造函数中，我们将通过订阅 threads 并按最新消息排序来定义 orderedThreads：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

45    this.orderedThreads = this.threads
46        .map({threadGroups: { key: string: Thread } }) => {
47        const threads: Thread[] = _.values(threadGroups);
48        return _.sortBy(threads, (t: Thread) => t.lastMessage.sentAt).reverse();
49    });
```

## 当前选定的线程（在 currentThread 中）

我们的应用程序需要知道哪个线程是当前选定的线程。这让我们知道：

- 1. 哪个线程应该在消息窗口中显示
- 2. 哪个线程应该在线程列表中标记为当前线程

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_371_0.png)

当前线程由一个点符号标记

让我们创建一个 BehaviorSubject 来存储 currentThread：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts
// 'currentThread' contains the currently selected thread
currentThread: Subject<Thread> =
new BehaviorSubject<Thread>(new Thread());
```

请注意，我们将空线程作为默认值发出。我们不需要进一步配置 currentThread。

## 设置当前线程

要设置当前线程，客户端可以：

- 1. 直接通过 next 提交新线程，或
- 2. 添加一个辅助方法来执行此操作。

让我们定义一个辅助方法 setCurrentThread，我们可以使用它来设置下一个线程：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

setCurrentThread(newThread: Thread): void {
    this.currentThread.next(newThread);
}
```

## 将当前线程标记为已读

我们想要跟踪未读消息的数量。如果我们切换到新线程，则希望将该线程中的所有消息标记为已读。我们拥有完成此操作所需的部分：

- 1. messagesService.markThreadAsRead 接受一个线程，然后将该线程中的所有消息标记为已读
- 2. 我们的 currentThread 发出一个代表当前线程的单个线程

我们需要做的就是将它们连接在一起：

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

this.currentThread.subscribe(this.messagesService.markThreadAsRead);
```

## 当前选定线程的消息列表（在 currentThreadMessages 中）

既然我们有了当前选定的线程，我们需要确保可以显示该线程中的消息列表。





![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_373_0.png)

The current list of messages is for the Reverse Bot

Implementing this is a little bit more complicated than it may seem at the surface. Say we implemented it like this:

```
var theCurrentThread: Thread;

this.currentThread.subscribe((thread: Thread) => {
    theCurrentThread = thread;
})

this.currentThreadMessages.map(
    (messages: Message[]) => {
        return _filter(messages,
            (message: Message) => {
                return message.thread.id === theCurrentThread.id;
            }
        )
    }
)
```

What's wrong with this approach? Well, if the currentThread changes, currentThreadMessages won't know about it and so we'll have an outdated list of currentThreadMessages!

What if we reversed it, and stored the current list of messages in a variable and subscribed to the changing of currentThread? We'd have the same problem only this time we would know when the thread changes but not when a new message came in.

How can we solve this problem?

It turns out, RxJS has a set of operators that we can use to **combine multiple streams**. In this case we want to say “if either `currentThread` or `messagesService.messages` changes, then we want to emit something.” For this we use the `combineLatest` operator.

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

51  this.currentThreadMessages = this.currentThread
52    .combineLatest(messagesService.messages,
53      (currentThread: Thread, messages: Message[]) => {
```

When we’re combining two streams one or the other will arrive first and there’s no guarantee what we’ll have a value on both streams, so we need to check to make sure we have what we need otherwise we’ll just return an empty list.

Now that we have both the current thread and messages, we can filter out just the messages we’re interested in:

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

51  this.currentThreadMessages = this.currentThread
52    .combineLatest(messagesService.messages,
53      (currentThread: Thread, messages: Message[]) => {
54        if (currentThread && messages.length > 0) {
55          return _.chain(messages)
56            .filter((message: Message) =>
57              (message.threadId === currentThread.id))
```

One other detail, since we’re already looking at the messages for the current thread, this is a convenient area to mark these messages as read.

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

55   return _chain(messages)
56     .filter((message: Message) =>
57       (message.thread.id === currentThread.id))
58     .map((message: Message) => {
59       message.isRead = true;
60       return message;
61     })
62     .value();
```

Whether or not we should be marking messages as read here is debatable. The biggest drawback is that we're mutating objects in what is, essentially, a "read" thread. i.e. this is a read operation with a side effect, which is generally a Bad Idea. That said, in this application the currentThreadMessages only applies to the currentThread and the currentThread should always have its messages marked as read. That said, the "read with side-effects" is not a pattern I recommend in general.

Putting it together, here's what currentThreadMessages looks like:

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

51   this.currentThreadMessages = this.currentThread
52     .combineLatest(messagesService.messages,
53       (currentThread: Message, messages: Message[]) => {
54     if (currentThread && messages.length > 0) {
55       return _chain(messages)
56         .filter((message: Message) =>
57           (message.thread.id === currentThread.id))
58         .map((message: Message) => {
59           message.isRead = true;
60           return message;
61         })
62         .value();
63     } else {
64       return [];
65     }
66   });
```

## Our Completed ThreadsService

Here's what our ThreadsService looks like:

## code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

```
import { Injectable } from '@angular/core';
import { Subject, BehaviorSubject, Observable } from 'rxjs/Rx';
import { Thread } from './thread.model';
import { Message } from './message/message.model';
import { MessagesService } from './messages/messages.service';
import * as _ from 'lodash';

@Injectable()
export class ThreadsService {

  // 'threads' is an observable that contains the most up to date list of threads
  threads: Observable<{ [key: string]: Thread }>;

  // 'orderedThreads' contains a newest-first chronological list of threads
  orderedThreads: Observable<Thread[]>;

  // 'currentThread' contains the currently selected thread
  currentThread: Subject<Thread> =
    new BehaviorSubject<Thread>(new Thread());

  // 'currentThreadMessages' contains the set of messages for the currently
  // selected thread
  currentThreadMessages: Observable<Message[]>;

  constructor(public messagesService: MessagesService) {

    this.threads = messagesService.messages
      .map((messages: Message[]) => {
        const threads: { [key: string]: Thread } = {};
        // Store the message's thread in our accumulator 'threads'
        messages.map((message: Message) => {
          threads[message.thread.id] = threads[message.thread.id] ||
            message.thread;
        });

        // Cache the most recent message for each thread
        const messagesThread: Thread = threads[message.thread.id];
        if (!messagesThread.lastMessage ||
          messagesThread.lastMessage.sentAt < message.sentAt) {
          messagesThread.lastMessage = message;
        }
      });
    return threads;
  });
}
```

```
this.orderedThreads = this.threads
  .map((threadGroups: { [key: string]: Thread }) => {
    const threads = Object.values(threadGroups);
    return _.sortBy(threads, (t: Thread) => t.lastMessage.sentAt).reverse();
  }));
this.currentThreadMessages = this.currentThread
  .combineLatest(messagesService.messages,
    (currentThread: Thread, messages: Message[]) => {
      if (currentThread && messages.length > 0) {
        return _.chain(messages)
          .filter((message: Message) =>
            (message.thread.id === currentThread.id))
          .map((message: Message) => {
            message.isRead = true;
            return message;
          })
          .value();
      } else {
        return [];
      }
    });
this.currentThread.subscribe(this.messagesService.markThreadAsRead);
}
setCurrentThread(newThread: Thread): void {
  this.currentThread.next(newThread);
}
}
}
export const threadsServiceInjectables: Array<any> = [
  ThreadsService
];
```

## Data Model Summary

Our data model and services are complete! Now we have everything we need now to start hooking it up to our view components! In the next chapter we'll build out our 3 major components to render and interact with these streams.

## Data Architecture with Observables - Part 2: View Components

### Building Our Views: The AppComponent Top-Level Component

Let's turn our attention to our app and implement our view components.

For the sake of clarity and space, in the following sections I'll be leaving out some import statements, CSS, and a few other similar lines of code. If you're curious about each line of those details, open up the sample code because it contains everything we need to run this app.

The first thing we're going to do is create our top-level component chat-app

As we talked about earlier, the page is broken down into three top-level components:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_379_0.png)

## Chat Top-Level Components

- ChatNavBarComponent - contains the unread messages count
- ChatThreadsComponent - shows a clickable list of threads, along with the most recent message and the conversation avatar
- ChatWindowComponent - shows the messages in the current thread with an input box to send new messages

Here's what our top-level component looks like in code:


code/rxjs/rxjs-chat/src/app/app.component.ts

```
import { Component, Inject } from "@angular/core";
import { ChatExampleData } from "./data/chat-example-data";
import { UsersService } from "./user/users.service";
import { ThreadsService } from "./threads/threads.service";
import { MessagesService } from "./message/messages.service";

@Component({
  selector: "app-root",
  templateUrl: "./app.component.html",
  styleUrls: ["./app.component.css"]
})
export class AppComponent {
  constructor(public messagesService: MessagesService,
              public threadsService: ThreadsService,
              public usersService: UsersService) {
    ChatExampleData.init(messagesService, threadsService, usersService);
  }
}
```

以及模板：

code/rxjs/rxjs-chat/src/app/app.component.html

```
<div>
  <chat-page></chat-page>
</div>
```

> 在本章中，我们将使用 CSS 框架 Bootstrap 添加一些样式

查看构造函数。这里我们注入了三个服务：MessagesService、ThreadsService 和 UsersService。我们使用这些服务来初始化示例数据。

> 如果您对示例数据感兴趣，可以在 code/rxjs/rxjs-chat/src/app/data/chat-example-data.ts 中找到它。

稍后我们将构建 chat-page，但首先让我们在 ChatThreadsComponent 中构建线程列表。

## ChatThreadsComponent

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_381_0.png)

按时间排序的线程列表

code/rxjs/rxjs-chat/src/app/chat-threads/chat-threads.component.ts

```
import {
  Component,
  OnInit,
  Inject
} from '@angular/core';

import { Observable } from 'rxjs';

import { Thread } from './../thread/thread.model';
import { ThreadsService } from './../thread/threads.service';

@Component({
  selector: 'chat-threads',
  templateUrl: './chat-threads.component.html',
  styleUrls: ['./chat-threads.component.css']
})
export class ChatThreadsComponent {
  threads: Observable<any>;
  constructor(public threadsService: ThreadsService) {
    this.threads = threadsService.orderedThreads;
  }
}
```

这里我们注入 ThreadsService，然后保留对 orderedThreads 的引用。

## ChatThreadsComponent 模板

最后，让我们来看看模板及其配置：

code/rxjs/rxjs-chat/src/app/chat-threads/chat-threads.component.html

```
<!-- conversations -->
<div class="row">
    <div class="conversation-wrap">
        <chat-thread
            *ngFor="let thread of threads | async"
            [thread]="thread">
        </chat-thread>
    </div>
</div>
```

这里有三点需要查看：带有 async 管道的 NgFor、ChangeDetectionStrategy 和 ChatThreadComponent。

ChatThreadComponent 指令组件（在标记中匹配 chat-thread）将显示线程的视图。我们稍后将定义它。

NgFor 遍历我们的线程，并将输入 [thread] 传递给我们的 ChatThreadComponent 指令。但您可能注意到我们 *ngFor 中有点新东西：async 管道。

async 由 AsyncPipe 实现，它允许我们在视图中使用 RxJS Observable。async 的好处在于，它让我们可以像使用同步集合一样使用异步 observable。这非常方便，也很酷。

在此组件中，我们指定了自定义 changeDetection。Angular 具有一个灵活且高效的变更检测系统。其好处之一是，如果我们有一个具有不可变或可观察绑定的组件，那么我们可以向变更检测系统提供提示，从而使我们的应用程序运行得非常高效。

> 我们将在高级组件章节中详细讨论各种变更检测策略

在这种情况下，Angular 不会监视线程数组的变化，而是会订阅 threads observable 的变化，并在发出新事件时触发更新。

## 单个 ChatThreadComponent

让我们来看看我们的 ChatThreadComponent。这是将用于显示单个线程的组件。从 @Component 开始：

code/rxjs/rxjs-chat/src/app/chat-thread/chat-thread.component.ts

```
import {
  Component,
  OnInit,
  Input,
  Output,
  EventEmitter
} from '@angular/core';
import { Observable } from 'rxjs';
import { ThreadService } from '.././thread/threads.service';
import { Thread } from '.././thread/thread.model';

@Component({
  selector: 'chat-thread',
  templateUrl: './chat-thread.component.html',
  styleUrls: ['./chat-thread.component.css']
})
export class ChatThreadComponent implements OnInit {
  @Input() thread: Thread;
  selected = false;
  constructor(public threadsService: ThreadsService) {
  }

  ngOnInit(): void {
    this.threadsService.currentThread
      .subscribe((currentThread: Thread) => {
        this.selected = currentThread &&
          this.thread &&
          (currentThread.id === this.thread.id);
      });
  }

  clicked(event: any): void {
    this.threadsService.setCurrentThread(this.thread);
    event.preventDefault();
  }
}
```

我们稍后会回来看看模板，但首先让我们看看组件定义控制器。

### ChatThreadComponent 控制器和 ngOnInit

请注意，我们在这里实现了一个新接口：OnInit。Angular 组件可以声明它们监听某些生命周期事件。我们将在高级组件章节中详细讨论生命周期事件。

在这种情况下，因为我们声明实现 OnInit，ngOnInit 方法将在组件第一次完成变更检查后在我们的组件上被调用。

我们使用 ngOnInit 的一个关键原因是，我们的 thread 属性在构造函数中不可用。

如上所示，在 ngOnInit 中我们订阅 threadsService.currentThread，如果 currentThread 与此组件的 thread 属性匹配，我们将 selected 设置为 true（反之，如果 Thread 不匹配，我们将 selected 设置为 false）。

我们还设置了一个事件处理程序 clicked。这是处理选择当前线程的方式。在我们的模板（如下）中，我们将 clicked() 绑定到点击线程视图。如果我们收到 clicked()，我们将告诉 threadsService 我们要将当前线程设置为此组件的 Thread。

### ChatThreadComponent 模板

以下是我们模板的代码：

```
1 <div class="media conversation">
2   <div class="pull-left">
3     <img class="media-object avatar"
4          src="{{(thread.avatarSrc)}}">
5   </div>
6   <div class="media-body">
7     <h5 class="media-heading contact-name">{{(thread.name)}}
           <span *ngIf="selected">&bull;</span>
     </h5>
10    <small class="message-preview">{{(thread.lastMessage.text)}}</small>
11  </div>
12 <a (click)="clicked($event)" class="div-link">Select</a>
13</div>
```

请注意，我们有一些简单直接的绑定，如 {{(thread.avatarSrc)}}, {{(thread.name)}} 和 {{(thread.lastMessage.text)}}。

我们有一个 *ngIf，只有当这是所选线程时才会显示 &bull; 符号。

最后，我们绑定到 (click) 事件以调用我们的 clicked() 处理程序。请注意，在调用 clicked 时我们传递了参数 $event。这是 Angular 提供的描述事件的特殊变量。我们在 clicked 处理程序中通过调用 event.preventDefault() 来使用它。这确保我们不会导航到不同的页面。

## ChatWindowComponent

ChatWindowComponent 是我们应用程序中最复杂的组件。让我们逐部分来看：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_386_0.png)

聊天窗口

我们首先定义 @Component：

```
@Component({
  selector: 'chat-window',
  templateUrl: './chat-window.component.html',
  styleUrls: ['./chat-window.component.css'],
  changeDetection: ChangeDetectionStrategy.OnPush
```

### ChatWindowComponent 类属性

我们的 ChatWindowComponent 类有四个属性：

code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts

```
23 export class ChatWindowComponent implements OnInit {
24   messages: Observable<any>;
25   currentThread: Thread;
26   draftMessage: Message;
27   currentUser: User;
}
```

以下是每个属性的使用位置图：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_387_0.png)

聊天窗口属性

在我们的构造函数中，我们将注入四个内容：



`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts`

```typescript
constructor(public messagesService: MessagesService,
            public threadsService: ThreadsService,
            public UsersService: UsersService,
            public el: ElementRef) {
}
```

前三个是我们的服务。第四个，el 是一个 ElementRef，我们可以用它来访问宿主 DOM 元素。在创建和接收新消息时滚动到聊天窗口底部时会用到它。

> 请记住：在构造函数中使用 `public messagesService: MessagesService`，我们不仅注入了 MessagesService，还设置了一个实例变量，以后可以在类中通过 `this.messagesService` 使用。

## ChatWindowComponent ngOnInit

我们将把此组件的初始化放在 ngOnInit 中。这里主要要做的是设置对可观察对象的订阅，这些订阅将随后更改我们的组件属性。

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts`

```typescript
ngOnInit(): void {
    this.messages = this.threadsService.currentThreadMessages;
    this.draftMessage = new Message();
}
```

首先，我们将 currentThreadMessages 保存到 messages 中。接下来，我们为默认的 draftMessage 创建一个空的 Message。

当我们发送新消息时，需要确保 Message 存储对发送线程的引用。发送线程始终是当前线程，因此让我们存储对当前选定线程的引用：

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts`

```typescript
this.threadsService.currentThread.subscribe(
    (thread: Thread) => {
        this.currentThread = thread;
    }
);
```

我们还希望新消息由当前用户发送，因此对 currentUser 做同样的处理：

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts`

```typescript
this.UsersService.currentUser
    .subscribe(
        (user: User) => {
            this.currentUser = user;
        }
    );
```

## ChatWindowComponent sendMessage

既然提到了它，让我们实现一个 sendMessage 函数来发送新消息：

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts`

```typescript
sendMessage(): void {
    const m: Message = this.draftMessage;
    m.author = this.currentUser;
    m.thread = this.currentThread;
    m.isRead = true;
    this.messagesService.addMessage(m);
    this.draftMessage = new Message();
}
```

上面的 sendMessage 函数获取 draftMessage，使用我们的组件属性设置 author 和 thread。我们发送的每条消息都“已读”（我们写了它），因此我们将其标记为已读。

请注意，这里我们没有更新 draftMessage 的文本。这是因为几分钟后我们将在视图中绑定消息文本的值。

在更新 draftMessage 属性后，我们将其发送到 messagesService，然后创建一个新的 Message 并将该新 Message 设置为 this.draftMessage。我们这样做是为了确保不会修改已发送的消息。

## ChatWindowComponent onEnter

在我们的视图中，我们希望在两种场景下发送消息

- 用户点击“Send”按钮或
- 用户按下 Enter（或 Return）键。

让我们定义一个函数来处理该事件：

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts`

```typescript
onEnter(event: any): void {
    this.sendMessage();
    event.preventDefault();
}
```

## ChatWindowComponent scrollToBottom

当我们发送消息，或当有新消息到达时，我们希望滚动到聊天窗口底部。为此，我们将设置宿主元素的 scrollTop 属性：

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts`

```typescript
scrollToBottom(): void {
    const scrollPane: any = this.el
        .nativeElement.querySelector('.msg-container-base');
    scrollPane.scrollTop = scrollPane.scrollHeight;
}
```

既然我们有了一个滚动到底部的函数，就必须确保在合适的时间调用它。回到 ngOnInit 中，让我们订阅 currentThreadMessages 列表，每当收到新消息时就滚动到底部：

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts`

```typescript
.messages
    .subscribe(
    (messages: Array<Message>) => {
        setTimeout(() => {
            this.scrollToBottom();
        });
    });
}
```

## 为什么我们需要 setTimeout？

如果我们在收到新消息时立即调用 scrollToBottom，那么会发生什么情况呢？我们会在新消息渲染之前就滚动到底部。通过使用 setTimeout，我们告诉 JavaScript 我们希望在当前执行队列完成后运行此函数。这发生在组件渲染之后，因此它能实现我们想要的效果。

## ChatWindowComponent 模板

我们模板的开头应该很熟悉，我们首先定义一些标记和面板标题：

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.html`

```html
<div class="chat-window-container">
<div class="chat-window">
<div class="panel-container">
<div class="panel panel-default">

<div class="panel-heading top-bar">
<div class="panel-title-container">
<h3 class="panel-title">
<span class="glyphicon glyphicon-comment"></span>
Chat - [{currentThread.name}]
</h3>
</div>

<div class="panel-buttons-container">
<!-- ... you could put minimize or close buttons here -->
</div>
```

接下来我们显示消息列表。这里我们将 ngFor 与 async 管道结合使用，以遍历我们的消息列表。我们稍后会描述单个 chat-message 组件。

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.html`

```html
<div class="panel-body msg-container-base">
    <chat-message
    *ngFor="let message of messages | async"
    [message]="message">
    </chat-message>
</div>
```

最后我们有消息输入框和闭合标签：

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.html`

```html
<div class="panel-footer">
    <div class="input-group">
        <input type="text"
            class="chat-input"
            placeholder="Write your message here..."
            (keydown.enter)="onEnter($event)"
            [(ngModel)]="draftMessage.text" />
        <span class="input-group-btn">
            <button class="btn-chat"
                (click)="onEnter($event)">
            Send</button>
        </span>
    </div>
</div>
</div>
</div>
</div>
</div>
```

消息输入框是此视图中最有趣的部分，所以让我们讨论两个有趣的属性：1. (keydown.enter) 和 2. [(ngModel)]。

## 处理按键

Angular 提供了一种处理键盘操作的简单方法：我们在元素上绑定事件。在此例中，在上面的 input 标签上，我们绑定到 keydown.enter，这意味着如果按下“Enter”，则调用表达式中的函数，在此例中是 onEnter($event)。

## 使用 ngModel

如前所述，Angular 没有用于双向绑定的通用模型。但是，在组件及其视图之间拥有双向绑定非常有用。只要副作用保持在组件内部，这将是一种非常方便的方式，使组件属性与视图保持同步。

在此例中，我们在 input 标签的值和 draftMessage.text 之间建立双向绑定。也就是说，如果我们在 input 标签中输入内容，draftMessage.text 将自动设置为该 input 的值。同样，如果我们在代码中更新 draftMessage.text，input 标签中的值在视图中也会随之更改。

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.html`

```html
<input type="text"
class="chat-input"
placeholder="Write your message here..."
(keydown.enter)="onEnter($event)"
[(ngModel)]="draftMessage.text" />
```

## 点击“Send”

在我们的“Send”按钮上，我们将 (click) 属性绑定到组件的 onEnter 函数：

`code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.html`

```html
<span class="input-group-btn">
<button class="btn btn-chat"
(click)="onEnter($event)"
Send</button>
</span>
```

## 整个 ChatWindowComponent

我们将其分解成了许多小片段。为了查看整体，以下是整个 ChatWindowComponent 的代码清单：




## code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts

```
code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts
1 import {
2   Component,
3   Inject,
4   ElementRef,
5   OnInit,
6   ChangeDetectionStrategy
7 } from '@angular/core';
8 import { Observable } from 'rxjs';
9
10 import { User } from './../user/user.model';
11 import { UsersService } from './../users/users.service';
12 import { Thread } from './../thread/thread.model';
13 import { ThreadService } from './../thread/thread.service';
14 import { Message } from './../message/message.model';
15 import { MessagesService } from './../message/messages.service';
16
17 @Component({
18   selector: 'chat-window',
19   templateUrl: './chat-window.component.html',
20   styleUrls: ['./chat-window.component.css'],
21   changeDetection: ChangeDetectionStrategy.OnPush
22 })
23 export class ChatWindowComponent implements OnInit {
24   messages: Observable<any>;
25   currentThread: Thread;
26   draftMessage: Message;
27   currentUser: User;
28
29   constructor(public messagesService: MessagesService,
30               public threadsService: ThreadService,
31               public usersService: UsersService,
32               public el: ElementRef) {
33   }
34
35   ngOnInit(): void {
36     this.messages = this.threadsService.currentThreadMessages;
37
38     this.draftMessage = new Message();
39
40     this.threadsService.currentThread.subscribe(
41       (thread: Thread) => {
42         this.currentThread = thread;
43       });
44
45     this.usersService.currentUser
46       .subscribe(
47         (user: User) => {
48           this.currentUser = user;
49         });
50
51     this.messages
52       .subscribe(
53         (messages: Array<Message>) => {
54           setTimeout(() => {
55             this.scrollToBottom();
56           });
57         });
58     });
59   }
60
61   onEnter(event: any): void {
62     this.sendMessage();
63     event.preventDefault();
64   }
65
66   sendMessage(): void {
67     const m: Message = this.draftMessage;
68     m.author = this.currentUser;
69     m.thread = this.currentThread;
70     m.isRead = true;
71     this.messagesService.addMessage(m);
72     this.draftMessage = new Message();
73   }
74
75   scrollToBottom(): void {
76     const scrollPane: any = this.el
77       .nativeElement.querySelector('.msg-container-base');
78     scrollPane.scrollTop = scrollPane.scrollHeight;
79   }
80 }
```

## code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.html

```
code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.html
1 <div class="chat-window-container">
2 <div class="chat-window">
3 <div class="panel-container">
4 <div class="panel panel-default">
5
6 <div class="panel-heading top-bar">
7 <div class="panel-title-container">
8 <h3 class="panel-title">
9 <span class="glyphicon glyphicon-comment"></span>
10 Chat - {{currentThread.name}}
11 </h3>
12 </div>
13 <div class="panel-buttons-container">
14 <!-- you could put minimize or close buttons here -->
15 </div>
16
17
18 <div class="panel-body msg-container-base">
19 <chat-message
20 *ngFor="let message of messages | async"
21 [message]="message">
22 </chat-message>
23 </div>
24
25 <div class="panel-footer">
26 <div class="input-group">
27 <input type="text"
28 class="chat-input"
29 placeholder="Write your message here..."
30 (keydown.enter)="onEnter($event)"
31 [(ngModel)]="draftMessage.text" />
32 <span class="input-group-btn">
33 <button class="btn-chat"
34 (click)="onEnter($event)">Send</button>
35 </span>
36 </div>
37 </div>
38
39 </div>
40 </div>
41 </div>
42 </div>
```

## ChatMessageComponent 组件

每条消息都由 ChatMessageComponent 渲染。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_397_0.png)

ChatMessageComponent 组件

这个组件相对简单。这里的主要逻辑是根据消息是否由当前用户撰写来渲染略有不同的视图。如果消息**不是**由当前用户撰写的，则我们将其视为传入消息。

请记住，每个 ChatMessageComponent 都属于一条消息。因此在 ngOnInit 中，我们将订阅 currentUser 流，并根据该消息是否由当前用户撰写来设置 incoming：

我们首先定义 @Component

## code/rxjs/rxjs-chat/src/app/chat-message/chat-message.component.ts

```
code/rxjs/rxjs-chat/src/app/chat-message/chat-message.component.ts
1 import {
2   Component,
3   OnInit
4 } from '@angular/core';
5 import { Observable } from 'rxjs';
6
7 import { UsersService } from './../users.service';
8 import { ThreadService } from './../thread/threads.service';
9 import { MessagesService } from './../message/messages.service';
10
11 import { Message } from './../message/message.model';
12 import { Thread } from './../thread/thread.model';
13 import { User } from './../user/user.model';
14
15 @Component({
16   selector: 'chat-message',
17   templateUrl: './chat-message.component.html',
18   styleUrls: ['./chat-message.component.css']
19 })
20 export class ChatMessageComponent implements OnInit {
21   @Input() message: Message;
22   currentUser: User;
23   incoming: boolean;
24
25   constructor(public UsersService: UsersService) {
26   }
27
28   ngOnInit(): void {
29     this.UsersService.currentUser
30       .subscribe(
31       (user: User) => {
32         this.currentUser = user;
33         if (this.message.author && user) {
34           this.incoming = this.message.author.id !== user.id;
35         }
36       });
37   }
38 }
```

## ChatMessageComponent 模板

在我们的模板中有两个有趣的想法：

- FromNowPipe
- [ngClass]

首先，这是代码：

```html
<div class="msg-container"
  [ngClass]="{'base-sent': incoming, 'base-receive': incoming}">

  <div class="avatar"
    *ngIf="incoming">
    <img src="{{message.author.avatarSrc}}">
  </div>

  <div class="messages"
    [ngClass]="{'msg-sent': incoming, 'msg-receive': incoming}">
    <p>{{message.text}}</p>
    <p class="time">{{message.sender}} • {{message.sentAt | fromNow}}</p>
  </div>

  <div class="avatar"
    *ngIf="incoming">
    <img src="{{message.author.avatarSrc}}">
  </div>
</div>
```

FromNowPipe 是一个管道，它将我们的消息发送时间转换为人类可读的“x 秒前”消息。您可以看到我们通过以下方式使用它：{{message.sentAt | fromNow}}

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_399_0.png)

FromNowPipe 使用了出色的 moment.js 库。如果您想了解如何创建自定义管道，请阅读 code/rxjs/rxjs-chat/src/app/app/pipes/from-now.pipe.ts 中 FromNowPipe 的源代码。

我们在该视图中也大量使用 ngClass。其思想是，当我们说：

[ngClass]="{'msg-sent': incoming, 'msg-receive': incoming}"

我们要求 Angular 在 incoming 为真时应用 msg-receive 类（在 incoming 为假时应用 msg-sent 类）。

通过使用 incoming 属性，我们能够以不同的方式显示传入和传出消息。

## ChatNavBarComponent 组件

我们要讨论的最后一个组件是 ChatNavBarComponent。在导航栏中，我们将向用户显示未读消息计数。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_400_0.png)

尝试未读消息计数的最佳方法是使用“等待机器人”。如果您还没有尝试过，请尝试向等待机器人发送消息“3”，然后切换到另一个窗口。等待机器人将等待 3 秒后向您发送一条消息，您将看到未读消息计数器递增。

## ChatNavBarComponent 的 @Component

ChatNavBarComponent 控制器需要跟踪的唯一内容是 unreadMessagesCount。这比表面上看起来稍微复杂一些。

最简单的方法是简单地监听 messagesService.messages 并求和 isRead 为 false 的消息数量。这对于当前线程之外的所有消息都可以正常工作。但是，当前线程中的新消息在 messages 发出新值时不一定会被标记为已读。

处理此问题的最安全方法是组合 messages 和 currentThread 流，并确保我们不计算属于当前线程的任何消息。

我们使用 combineLatest 操作符来实现这一点，我们在本章前面已经用过它：

```
code/rxjs/rxjs-chat/src/app/chat-nav-bar/chat-nav-bar.component.ts

1 import {
2   Component,
3   Inject,
4   OnInit
5 } from '@angular/core';
6 import * as _ from 'lodash';
7
8 import { ThreadsService } from './../../../thread/threads.service';
9 import { MessagesService } from './../../../message/messages.service';
10
11 import { Thread } from './../../../thread/thread.model';
12 import { Message } from './../../../message/message.model';
13
14 @Component({
15   selector: 'chat-nav-bar',
16   templateUrl: './chat-nav-bar.component.html',
17   styleUrls: ['./chat-nav-bar.component.css']
18 })
19 export class ChatNavBarComponent implements OnInit {
20   unreadMessagesCount: number;
21
22   constructor(public messagesService: MessagesService,
23               public threadsService: ThreadsService) {
24   }
25
26   ngOnInit(): void {
27     this.messagesService.messages
28       .combineLatest(
29       this.threadsService.currentThread,
30       (messages: Message[], currentThread: Thread) =>
31       [currentThread, messages] )
32
33     .subscribe(([currentThread, messages]: [Thread, Message[]]) => {
34       this.unreadMessagesCount =
35       _.reduce(
36       (sum, m: Message) => {
37       const messagesInCurrentThread: boolean = m.thread &&
38       currentThread &&
39       (currentThread.id === m.thread.id);
```






```
// note: in a "real" app you should also exclude
// messages that were authored by the current user b/c they've
// already been "read"
if (m && m.isRead && !messagesInCurrentThread) {
    sum = sum + 1;
}
return sum;
});
});
}
}
```

如果你不是 TypeScript 专家，可能会觉得上面的语法有点难以解析。在 combineLatest 回调函数中，我们返回一个包含 currentThread 和 messages 作为其两个元素的数组。

然后我们订阅该流，并在函数调用中解构这些对象。接下来，我们对 messages 进行 reduce 操作，计算未读且不在当前线程中的消息数量。

## ChatNavBarComponent 模板

在我们的视图中，我们只剩下一件事要做：显示 unreadMessagesCount：

```
<nav class="navbar navbar-default">
  <div class="container-fluid">
    <div class="navbar-header">
      <a class="navbar-brand" href="https://ng-book.com/2">
        <img src="assets/images/logos/ng-book-2-minibook.png"/>
        ng-book
      </a>
    </div>
    <div class="navbar-text navbar-right">
      <button class="btn btn-primary" type="button">
        Messages <span class="badge">{{ unreadMessagesCount }}</span>
      </button>
    </div>
  </div>
</nav>
```

## 摘要

好了，如果把它们都放在一起，我们就拥有一个功能完整的聊天应用了！

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_403_0.png)

## 已完成的聊天应用

如果你查看 code/rxjs/rxjs-chat/src/app/data/chat-example-data.ts，你会看到我们为你编写了一些可以与之聊天的机器人。以下是 Reverse Bot 的代码摘录：

```
let rev: User = new User("Reverse Bot", require("images/avatars/female-avatar-4.png"));
let tRev: Thread = new Thread("Rev", rev.name, rev.avatarSrc);
```

```
code/rxjs/rxjs-chat/src/app/data/chat-example-data.ts

91   messagesService.messagesForThreadUser(tRev, rev)
92     .forEach((message: Message): void => {
93       messagesService.addMessage(
94         new Message({
95           author: rev,
96           text: message.text.split('').reverse().join(''),
97           thread: tRev
98         })
99     });
100   },
```

如上所示，我们通过使用 messagesForThreadUser 订阅了“Reverse Bot”的消息。尝试编写几个自己的机器人。

# TypeScript 中的 Redux 简介

在本章和下一章中，我们将探讨一种名为 Redux 的数据架构模式。在本章中，我们将讨论 Redux 背后的理念，构建我们自己的微型版本，然后将其与 Angular 集成。在下一章中，我们将使用 Redux 构建一个更大的应用程序。

到目前为止，在我们的大多数项目中，我们以相当直接的方式管理状态：我们倾向于从服务中获取数据并在组件中渲染它们，沿着组件树传递值。

以这种方式管理我们的应用程序对于较小的应用程序来说没问题，但随着应用程序的增长，让多个组件管理状态的不同部分变得麻烦。例如，将所有值都传递下我们的组件树存在以下缺点：

- **中间属性传递** - 为了将状态传递给任何组件，我们必须通过 `inputs` 将值向下传递。这意味着有许多中间组件在传递它们并不直接使用或关心的状态
- **重构不灵活** - 因为我们通过组件树传递 `inputs`，所以在父组件和子组件之间引入了一种通常不必要的耦合。这使得将子组件放到层级结构中的其他位置变得更加困难，因为我们必须更改所有新的父组件来传递状态
- **状态树与 DOM 树不匹配** - 我们的状态的“形状”通常与视图/组件层级的“形状”不匹配。通过 `props` 将所有数据传递组件树时，当我们需要引用树中远处分支的数据时会遇到困难
- **贯穿整个应用的状态** - 如果我们通过组件管理状态，就很难获取应用程序总状态的快照。这使得难以知道哪个组件“拥有”特定的数据片段，以及哪些组件关心更改

将数据从组件中提取到服务中非常有帮助。至少如果服务是我们数据的“所有者”，我们就更清楚该把东西放在哪里。但这引出了一个新问题：对于“服务拥有”的数据，最佳实践是什么？我们可以遵循任何模式吗？事实上，是有的。

在本章中，我们将讨论一种名为 Redux 的数据架构模式，它旨在帮助解决这些问题。我们将实现自己的 Redux 版本，它将把 **我们的所有状态存储在一个地方**。将应用程序的 **所有** 状态都保存在一个地方的想法可能听起来有点疯狂，但结果却出奇地令人愉快。

## Redux

如果你还没有听说过 Redux，可以在官方网站上了解一些相关信息。Web 应用程序数据架构正在发展，传统的数据结构方式对于大型 Web 应用程序来说已不太足够。Redux 非常流行，因为它既强大又易于理解。

数据架构可能是一个复杂的话题，因此 Redux 最好的特性可能是它的简单性。如果将 Redux 剥离到其核心，Redux 的代码少于 100 行。

我们可以使用 Redux 作为应用程序的骨干来构建功能丰富、易于理解的 Web 应用程序。但首先，让我们一步步了解如何编写一个最小的 Redux，稍后我们将在更大的应用程序中实践这些理念时总结出涌现的模式。

- http://redux.js.org/

有几次尝试使用 Redux 或创建与 Angular 配合使用的 Redux 灵感系统。两个值得注意的示例是：

- ngrx/store
- angular2-redux

ngrx 是一种深受 Redux 启发、高度基于 Observable 的架构。angular2-redux 将 Redux 本身作为依赖项，并添加了一些 Angular 辅助功能（依赖注入、Observable 包装器）。

在这里，我们两者都不会使用。相反，我们将直接使用 Redux 来展示概念，而不引入新的依赖。话虽如此，这两个库在编写应用程序时可能对你有所帮助。

## Redux：关键理念

Redux 的关键理念如下：

- 应用程序的所有数据都在一个名为 state 的单一数据结构中，该结构保存在 store 中
- 你的应用程序从这个 store 中读取 state
- 这个 store 永远不会被直接修改
- 用户交互（以及其他代码）触发描述发生了什么的 actions
- 一个新的 state 由一个名为 reducer 的函数将旧 state 和 action 组合而成

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_408_0.png)

Redux 核心

如果上面的项目列表还不清楚，不用担心——将这些理念付诸实践是本章其余部分的目标。

## Redux 核心理念

## 什么是 reducer？

首先让我们谈谈 reducer。reducer 的想法是：它接收旧 state 和一个 action，并返回一个新 state。

reducer 必须是一个纯函数 [¹⁰⁰](https://en.wikipedia.org/wiki/Pure_function)。也就是说：

1. 它不得直接修改当前 state
2. 它不得使用参数之外的任何数据

换句话说，纯函数在给定相同参数集时始终返回相同的值。并且纯函数不会调用任何对外部世界产生影响的函数，例如：没有数据库调用，没有 HTTP 调用，也没有修改外部数据结构。

Reducer 应始终将当前 state 视为只读。Reducer 不会更改 state，而是返回一个新 state。（通常这个新 state 会从旧 state 的副本开始，但我们先不急于求成。）

让我们定义我们的第一个 reducer。请记住，这里涉及三个要素：

1. Action，定义要做什么（带可选参数）
2. state，存储我们应用程序中所有的数据
3. Reducer，接收 state 和 action 并返回一个新 state。

## 定义 Action 和 Reducer 接口

由于我们使用 TypeScript，我们希望确保整个过程都是类型化的，因此让我们为 Action 和 Reducer 设置接口：

### Action 接口

我们的 Action 接口如下：

```
code/redux/redux-chat/tutorial/01-identity-reducer.ts
interface Action {
  type: string;
  payload?: any;
}
```

请注意，我们的 Action 有两个字段：

1. type 和
2. payload

type 将是一个描述操作的标识字符串，例如 INCREMENT 或 ADD_USER。payload 可以是任何类型的对象。payload? 上的 ? 表示该字段是可选的。

### Reducer 接口

我们的 Reducer 接口如下：



code/redux/redux-chat/tutorial/01-identity-reducer.ts

```typescript
interface Reducer<T> {
  (state: T, action: Action): T;
}
```

我们的 Reducer 正在使用 TypeScript 称为泛型的特性。在这里，类型 T 是状态的类型。请注意，我们在说一个有效的 Reducer 具有一个函数，该函数接受一个状态（类型为 T）和一个动作，并返回一个新状态（也为类型 T）。

## 创建我们的第一个 Reducer

最简单的 reducer 直接返回状态本身。（你可能会称其为 identity reducer，因为它在状态上应用了 identity 函数。这是所有 reducer 的默认情况，我们很快就会看到。）

code/redux/redux-chat/tutorial/01-identity-reducer.ts

```typescript
let reducer: Reducer<number> = (state: number, action: Action) => {
  return state;
};
```

请注意，这个 Reducer 通过 Reducer<number> 语法将泛型类型具体化为 number。我们很快就会定义超出单个数字的更复杂的状态。

我们还没有使用 Action，但让我们同样试用一下这个 Reducer。

## 运行本节中的示例

你可以在 code/redux 文件夹中找到本章的代码。如果示例可运行，你会在每个代码框上方看到代码所在的文件名。

在本节中，这些示例在浏览器之外运行，由 node.js 执行。因为我们在这些示例中使用 TypeScript，你应该使用命令行工具 ts-node 来运行它们，（而不是直接使用 node）。

你可以通过运行以下命令安装 ts-node：

```bash
npm install -g ts-node
```

或者在 code/redux/redux-chat 目录中执行 npm install，然后调用 ./node_modules/.bin/ts-node [filename]

例如，要运行上面的示例，你可以输入（不包括 $）：

```bash
$ cd code/redux/redux-chat/tutorial
$ npm install
$ ./node_modules/.bin/ts-node 01-identity-reducer.ts
```

在本章中，对其余代码使用相同的流程，直到我们指示你切换到浏览器。

## 运行我们的第一个 Reducer

让我们把所有内容整合起来并运行这个 reducer：

code/redux/redux-chat/tutorial/01-identity-reducer.ts

```typescript
interface Action {
  type: string;
  payload?: any;
}

interface Reducer<T> {
  (state: T, action: Action): T;
}

let reducer: Reducer<number> = (state: number, action: Action) => {
  return state;
};

console.log(reducer(0, null)); // -> 0
```

运行它：

```bash
$ cd code/redux/redux-chat/tutorial
$ ./node_modules/.bin/ts-node 01-identity-reducer.ts
0
```

将其作为代码示例似乎几乎有点愚蠢，但它教会了我们关于 reducer 的第一个原则：

**默认情况下，reducers 返回原始状态。**

在这里，我们传递了数字 0 的状态和一个 `null` 动作。这个 reducer 的结果是状态 0。

但让我们做一些更有趣的事情，让我们的状态发生变化。

## 使用 actions 调整计数器

最终，我们的状态将比单个数字 **复杂得多**。我们将在状态中保存应用的 **所有** 数据，因此最终我们需要一个更好的状态数据结构。

话虽如此，使用单个数字作为状态可以让我们暂时专注于其他问题。所以让我们继续假设我们的状态只是一个存储计数器的单个数字。

假设我们想要更改状态数字。请记住，在 Redux 中我们不修改状态。相反，我们创建 actions 来指示 reducer 如何生成新状态。

让我们创建一个 Action 来更改我们的计数器。请记住，唯一必需的属性是 type。我们可以像这样定义第一个 action：

```typescript
let incrementAction: Action = { type: 'INCREMENT' }
```

我们还应该创建第二个 action，指示我们的 reducer 使计数器变小：

```typescript
let decrementAction: Action = { type: 'DECREMENT' }
```

现在我们有了这些 actions，让我们尝试在 reducer 中使用它们：

code/redux/redux-chat/tutorial/02-adjusting-reducer.ts

```typescript
let reducer: Reducer<number> = (state: number, action: Action) => {
    if (action.type === 'INCREMENT') {
        return state + 1;
    }

    if (action.type === 'DECREMENT') {
        return state - 1;
    }

    return state;
};
```

现在我们可以试用整个 reducer：

code/redux/redux-chat/tutorial/02-adjusting-reducer.ts

```typescript
let incrementAction: Action = { type: 'INCREMENT' };

console.log( reducer(0, incrementAction) ); // -> 1
console.log( reducer(1, incrementAction) ); // -> 2

let decrementAction: Action = { type: 'DECREMENT' };

console.log( reducer(100, decrementAction) ); // -> 99
```

太好了！现在根据我们传递给 reducer 的 action，返回状态的新值。

## Reducer switch

与其使用这么多 if 语句，常见的做法是将 reducer 主体转换为 switch 语句：

code/redux/redux-chat/tutorial/03-adjusting-reducer-switch.ts

```typescript
let reducer: Reducer<number> = (state: number, action: Action) => {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1;

    case 'DECREMENT':
      return state - 1;

    default:
      return state; // <-- don't forget!
  }
};

let incrementAction: Action = { type: 'INCREMENT' };

console.log( reducer(0, incrementAction) ); // -> 1
console.log( reducer(1, incrementAction) ); // -> 2

let decrementAction: Action = { type: 'DECREMENT' };

console.log( reducer(100, decrementAction) ); // -> 99

// any other action just returns the input state
let unknownAction: Action = { type: 'UNKNOWN' };

console.log( reducer(100, unknownAction) ); // -> 100
```

请注意，switch 的 default 分支返回原始状态。这确保了如果传入未知 action，不会出错，并且我们会得到保持不变的原始状态。

> Q: 等等，我所有的应用程序状态都在一个巨大的 switch 语句中吗？
> A: 是的，也不是。

如果这是你第一次接触 Redux reducers，将所有应用程序状态更改作为巨大 switch 的结果可能会感觉有点奇怪。你应该知道两件事：

- 1. 将状态更改集中在一个地方可以极大地帮助维护你的程序，特别是当所有更改都在一起时，很容易跟踪更改发生的位置。（此外，你可以轻松定位任何 action 导致的状态更改，因为你可以在代码中搜索该 action 的 type 指定的标记）
- 2. 你可以（并且经常）将 reducers 分解为多个子 reducer，每个子 reducer 管理状态树的不同分支。我们稍后会讨论这个问题。

## Action “参数”

在上一个示例中，我们的 actions 只包含一个 type，它告诉 reducer 是递增还是递减状态。

但是，通常我们应用中的变化不能由单个值描述，而是需要参数来描述变化。这就是为什么我们在 Action 中有 payload 字段。

在这个计数器示例中，假设我们想要向计数器添加 9。一种方法是发送 9 个 INCREMENT actions，但这效率不高，特别是如果我们想要添加，比如说，9000。

相反，让我们添加一个 PLUS action，它将使用 payload 参数发送一个数字，指定我们想要向计数器添加多少。定义这个 action 很简单：

```typescript
let plusSevenAction = { type: 'PLUS', payload: 7 };
```

接下来，为了支持这个 action，我们在 reducer 中添加一个新的 case 来处理 'PLUS' action：

code/redux/redux-chat/tutorial/04-plus-action.ts

```typescript
let reducer: Reducer<number> = (state: number, action: Action) => {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1;
    case 'DECREMENT':
      return state - 1;
    case 'PLUS':
      return state + action.payload;
    default:
      return state;
  }
}
```

PLUS 将 action.payload 中的任何数字添加到状态中。我们可以试一下：

code/redux/redux-chat/tutorial/04-plus-action.ts

```typescript
console.log(reducer(3, { type: 'PLUS', payload: 7 })); // -> 10
console.log(reducer(3, { type: 'PLUS', payload: 9000 })); // -> 9003
console.log(reducer(3, { type: 'PLUS', payload: -2 })); // -> 1
```

在第一行中，我们取状态 3 并 PLUS 一个 payload 为 7，结果为 10。太好了！但是，请注意，虽然我们传入了一个状态，但它实际上从未改变。也就是说，我们没有存储 reducer 更改的结果并将其用于未来的 actions。

## 存储我们的状态

我们的 reducers 是纯函数，不会改变周围的世界。问题是，在我们的应用中，事情 *确实* 会改变。具体来说，我们的状态会改变，我们需要将新状态保存在某个地方。

在 Redux 中，我们将状态保存在 *store* 中。store 有责任 **运行 reducer 然后保存新状态**。让我们看看一个最小的 store：



`code/redux/redux-chat/tutorial/05-minimal-store.ts`

```typescript
class Store<T> {
  private _state: T;

  constructor(
    private reducer: Reducer<T>,
    initialState: T
  ) {
    this._state = initialState;
  }

  getState(): T {
    return this._state;
  }

  dispatch(action: Action): void {
    this._state = this.reducer(this._state, action);
  }
}
```

注意，我们的 Store 是泛型类型 - 我们使用泛型类型 T 来指定 _状态_ 的类型。我们将状态存储在私有变量 _状态_ 中。

我们还为 Store 提供一个 Reducer，它也被类型化为操作 T（即状态类型），这是因为 **每个 store 都与特定的 reducer 绑定**。我们将 Reducer 存储在私有变量 reducer 中。

在 Redux 中，我们通常每个应用程序有 1 个 store 和 1 个顶级 reducer。

让我们更仔细地看一下 Store 的每个方法：

- 在构造函数中，我们将 _状态_ 设置为初始状态。
- getState() 简单地返回当前的 _状态_
- dispatch 接收一个 action，将其发送到 reducer，然后使用返回值更新 _状态_ 的值

注意，`dispatch` 不返回任何内容。它只是 *更新* store 的状态（一旦结果返回）。这是 Redux 的一个重要原则：派发 action 是一种“发后即忘”操作。派发 action *不是* 对状态的直接操作，并且它不返回新状态。

当我们派发 action 时，我们正在发送关于发生了什么的通知。如果我们想知道系统的当前状态是什么，我们必须检查 store 的状态。

## 使用 Store

让我们尝试使用我们的 store：

```typescript
// create a new store
let store = new Store<number>(reducer, 0);
console.log(store.getState()); // --> 0

store.dispatch({ type: 'INCREMENT' });
console.log(store.getState()); // --> 1

store.dispatch({ type: 'INCREMENT' });
console.log(store.getState()); // --> 2

store.dispatch({ type: 'DECREMENT' });
console.log(store.getState()); // --> 1
```

我们首先创建一个新 Store，并将其保存在 store 中，我们可以使用它来获取当前状态并派发 action。

状态最初设置为 0，然后我们 `INCREMENT` 两次并 `DECREMENT` 一次，最终状态为 1。

## 通过 subscribe 接收通知

我们的 Store 跟踪更改内容很棒，但在上面的示例中，我们必须使用 `store.getState()` *询问* 状态变化。如果我们能在新 action 被派发时立即得知，以便做出响应，那将很好。

为此，我们可以实现观察者模式 - 也就是说，我们将注册一个回调函数，它将订阅所有更改。

我们希望它的工作方式如下：

- 1. 我们将使用 subscribe 注册一个监听器函数
- 2. 当调用 dispatch 时，我们将遍历所有监听器并调用它们，这就是状态已更改的通知。

## 注册监听器

我们的监听器回调将是一个不接受任何参数的函数。让我们定义一个接口，使其易于描述：

`code/redux/redux-chat/tutorial/06-store-w-subscribe.ts`

```typescript
interface ListenerCallback {
  (): void;
}
```

在订阅监听器后，我们可能还想取消订阅，因此让我们也为取消订阅函数定义接口：

`code/redux/redux-chat/tutorial/06-store-w-subscribe.ts`

```typescript
interface UnsubscribeCallback {
  (): void;
}
```

这里没什么特别的 - 它是另一个不接受任何参数且没有返回值的函数。但通过定义这些类型，使我们的代码更易于阅读。

我们的 store 将保存一个 ListenerCallbacks 列表，让我们将其添加到 Store 中：

`code/redux/redux-chat/tutorial/06-store-w-subscribe.ts`

```typescript
class Store<T> {
  private state: T;
  private _listeners: ListenerCallback[] = [];
}
```

现在我们希望能够使用 subscribe 函数将监听器添加到该 _监听器_ 列表中：

`code/redux/redux-chat/tutorial/06-store-w-subscribe.ts`

```typescript
subscribe(listener: ListenerCallback): UnsubscribeCallback {
  this._listeners.push(listener);
  return () => { // returns an "unsubscribe" function
    this._listeners = this._listeners.filter(l => l !== listener);
  };
}
```

subscribe 接受一个 ListenerCallback（即一个不接受参数且没有返回值的函数）并返回一个 UnsubscribeCallback（相同的签名）。添加新监听器很容易：我们将其推入 _监听器_ 数组中。

返回值是一个函数，它将更新 _监听器_ 列表，使其成为不包含我们刚刚添加的监听器的 _监听器_ 列表。也就是说，它返回我们可以用来从列表中删除此监听器的 UnsubscribeCallback。

## 通知我们的监听器

每当我们的状态更改时，我们都希望调用这些监听器函数。这意味着，每当我们派发新 action，每当状态更改时，我们都希望调用所有监听器：

`code/redux/redux-chat/tutorial/06-store-w-subscribe.ts`

```typescript
dispatch(action: Action): void {
  this._state = this.reducer(this._state, action);
  this._listeners.forEach((listener: ListenerCallback) => listener());
}
```

## 完整的 Store

我们将在下面尝试，但在此之前，以下是我们新 Store 的完整代码清单：

`code/redux/redux-chat/tutorial/06-store-w-subscribe.ts`

```typescript
class Store<T> {
  private _state: T;
  private _listeners: ListenerCallback[] = [];

  constructor(
    private reducer: Reducer<T>,
    initialState: T
  ) {
    this._state = initialState;
  }

  getState(): T {
    return this._state;
  }

  dispatch(action: Action): void {
    this._state = this.reducer(this._state, action);
    this._listeners.forEach((listener: ListenerCallback) => listener());
  }

  subscribe(listener: ListenerCallback): UnsubscribeCallback {
    this._listeners.push(listener);

    return () => // returns an "unsubscribe" function
      this._listeners = this._listeners.filter(l => l !== listener);
  }
}
```

## 尝试 subscribe

现在我们可以订阅 store 的更改了，让我们试一下：

`code/redux/redux-chat/tutorial/06-store-w-subscribe.ts`

```typescript
let store = new Store<number>(reducer, 0);
console.log(store.getState()); // --> 0

// subscribe
let unsubscribe = store.subscribe(() => {
console.log('subscribed: ', store.getState());
});

store.dispatch({ type: 'INCREMENT' }); // --> subscribed: 1
store.dispatch({ type: 'INCREMENT' }); // --> subscribed: 2

unsubscribe();
store.dispatch({ type: 'DECREMENT' }); // ((nothing logged))

// decrement happened, even though we weren't listening for it
console.log(store.getState()); // --> 1
```

上面我们订阅了我们的 store，并在回调函数中记录 subscribed: 然后是当前 store 状态。

注意，监听器函数 **不是** 将当前状态作为参数传递。这可能看起来是一个奇怪的选择，但由于有一些细微差别需要处理，将状态更改的通知视为与 *当前状态* 分开来思考更容易。无需深入细节，您可以在此处¹⁰²、此处¹⁰³ 和此处¹⁰⁴ 阅读更多关于此选择的信息。

我们保存取消订阅回调，然后注意在调用 unsubscribe() 后，我们的日志消息不会被调用。我们仍然可以派发 action，只是直到我们向 store 询问状态时才会看到结果。

- 102 https://github.com/reduxjs/redux/issues/1707
- 103 https://github.com/reduxjs/redux/issues/1513
- 104 https://github.com/reduxjs/redux/issues/303

如果你是那种喜欢 RxJS 和 Observables 的人，你可能会注意到，实现自己的订阅监听器也可以使用 RxJS 来实现。你可以重写我们的 Store 以使用 Observables，而不是我们自己的订阅。

事实上，我们已经为你做了这件事，你可以在文件 code/redux/redux-chat/tutorial/06b-rx-store.ts 中找到示例代码。

如果你愿意将 RxJS 用作应用程序数据的骨干，那么为 Store 使用 RxJS 是一种有趣且强大的模式。

在这里，我们不会大量使用 Observables，特别是因为我们想讨论 Redux 本身以及如何使用单一状态树思考数据架构。Redux 本身足够强大，可以在我们的应用程序中使用，而无需 Observables。

一旦你掌握了使用“纯粹” Redux 的概念，添加 Observables 并不困难（如果你已经理解 RxJS 的话）。目前，我们将使用“纯粹” Redux，并在最后为你提供一些基于 Observable 的 Redux 包装器的指导。

## Redux 的核心

上面的 store 是 Redux 的基本核心。我们的 reducer 获取当前状态和 action，并返回一个新状态，该状态由 store 保存。

显然，构建大型生产 Web 应用程序还需要添加更多内容。但是，我们将要介绍的所有新想法都是基于这个简单的不可变、中心化状态存储理念而产生的模式。如果你理解上面提出的想法，你很可能会发明许多在更高级 Redux 应用中发现的模式（和库）。

不过，关于 Redux 日常使用，我们还有很多内容需要介绍。例如，我们需要知道：

- 如何在状态中小心处理更复杂的数据结构
- 如何在状态更改时接收通知，而无需轮询状态（使用订阅）
- 如何拦截我们的 dispatch 以进行调试（即中间件）





- 如何计算派生值（使用选择器）
- 如何将大型 reducer 拆分为更易管理、更小的 reducer（并重新组合它们）
- 如何处理异步数据

我们将在本章和下一章的其余部分解释每个问题，并描述常见模式。

让我们先来处理状态中更复杂的数据结构。为此，我们需要一个比计数器更有趣的示例。让我们开始构建一个聊天应用，用户可以互相发送消息。

## 一个消息应用

在我们的消息应用中，如同所有 Redux 应用一样，数据模型有三个主要部分：

- 1. 状态
- 2. 动作
- 3. Reducer

### 消息应用状态

我们计数器应用中的状态是一个单一数字。然而在我们的消息应用中，状态将是一个对象。

这个状态对象将有一个属性，messages。messages 将是一个字符串数组，每个字符串代表应用中的一条消息。例如：

```
// an example 'state' value
{
  messages: [
    'here is message one',
    'here is message two'
  ]
}
```

我们可以这样定义应用状态的类型：

```
interface AppState {
  messages: string[];
}
```

### 消息应用动作

我们的应用将处理两个动作：ADD_MESSAGE 和 DELETE_MESSAGE。

ADD_MESSAGE 动作对象将始终具有 message 属性，即要添加到状态中的消息。ADD_MESSAGE 动作对象的形状如下：

```
{
  type: 'ADD_MESSAGE',
  message: 'Whatever message we want here'
}
```

DELETE_MESSAGE 动作对象将从状态中删除指定的消息。这里的挑战在于，我们需要能够指定要删除哪条消息。

如果我们的消息是对象，我们可以在创建时为每条消息分配一个 id 属性。然而，为了简化这个示例，我们的消息只是简单的字符串，所以我们需要用另一种方式来获取消息的句柄。目前最简单的方法是直接使用消息在数组中的索引（作为 ID 的代理）。

考虑到这一点，DELETE_MESSAGE 动作对象的形状如下：

```
{
  type: 'DELETE_MESSAGE',
  index: 2    // <-- or whatever index is appropriate
}
```

我们可以使用 TypeScript 的 interface ... extends 语法来定义这些动作的类型：

```
code/redux/redux-chat/tutorial/07-messages-reducer.ts

interface AddMessageAction extends Action {
  message: string;
}

interface DeleteMessageAction extends Action {
  index: number;
}
```

这样一来，AddMessageAction 就能指定一条消息，而 DeleteMessageAction 则会指定一个索引。

### 消息应用 Reducer

请记住，我们的 reducer 需要处理两个动作：ADD_MESSAGE 和 DELETE_MESSAGE。让我们分别讨论它们。

### 处理 ADD_MESSAGE

```
code/redux/redux-chat/tutorial/07-messages-reducer.ts

let reducer: Reducer<AppState> = (
  state: AppState, action: Action): AppState => {
  switch (action.type) {
  case 'ADD_MESSAGE':
    return {
      messages: state.messages.concat(
        (action as AddMessageAction).message
      ),
    };
  }
}
```

我们首先根据 action.type 进行切换，并处理 ADD_MESSAGE 情况。

> TypeScript 对象已经有一个类型，为什么我们还要添加一个 type 字段？

处理这种“多态分发”有很多不同的方式。在 type 字段中保留一个字符串（这里的 type 表示“动作类型”）是一种简单、可移植的方式，我们可以用它来区分不同类型的动作，并在一个 reducer 中处理它们。部分来说，这意味着你不需要为每个动作创建一个新接口。

话虽如此，能够使用反射来切换具体类型会更令人满意。虽然这可能随着更高级的类型守卫¹⁰⁹而成为可能，但当前的 TypeScript 尚不支持。

广义上说，类型是编译时构造，而这段代码会被编译为 JavaScript，因此我们可能会丢失一些类型元数据。

话虽如此，如果基于 type 字段进行切换让你感到困扰，并且你希望直接使用语言特性，你可以使用装饰器反射元数据¹¹⁰。目前，一个简单的 type 字段就足够了。

### 不可变地添加项目

当我们处理 ADD_MESSAGE 动作时，需要将给定的消息添加到状态中。与所有 reducer 处理程序一样，我们需要返回一个新状态。请记住，我们的 reducer 必须是纯函数，不能修改旧状态。

### 以下代码会有什么问题？

```
case 'ADD_MESSAGE':
  state.messages.push( action.message );
  return { messages: messages };
  // ...
```

问题在于这段代码修改了 state.messages 数组，从而改变了我们的旧状态！我们想要做的是创建 state.messages 数组的副本，并将新消息添加到副本中。

```
code/redux/redux-chat/tutorial/07-messages-reducer.ts
case 'ADD_MESSAGE':
  return {
    messages: state.messages.concat(
      (<AddMessageAction>action).message
    ),
  };
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_428_0.png)

语法 <AddMessageAction>action 会将我们的动作转换为更具体的类型。也就是说，请注意，我们的 reducer 接受的是更通用的类型 Action，它没有 message 字段。如果省略转换，编译器会抱怨 Action 没有 message 字段。

相反，知道我们有一个 ADD_MESSAGE 动作，所以我们将其转换为 AddMessageAction。我们使用括号来确保编译器知道我们要转换的是 action 而不是 action.message。

请记住，reducer 必须返回一个新的 AppState。当我们从 reducer 返回一个对象时，它必须与输入的 AppState 格式匹配。在这种情况下，我们只需要保留 messages 键，但在更复杂的状态中，我们有更多字段需要考虑。

### 不可变地删除项目

请记住，当我们处理 DELETE_MESSAGE 动作时，我们传递的是数组中项目的索引作为伪 ID。（处理相同想法的另一种常见方式是传递真实的项目 ID。）同样，因为我们不想修改旧的 messages 数组，我们需要小心处理这种情况：

```
case 'DELETE_MESSAGE':
  let idx = (<DeleteMessageAction>action).index;
  return {
    messages: [
      ...state.messages.slice(0, idx),
      ...state.messages.slice(idx + 1, state.messages.length)
    ]
  }
```

这里我们两次使用 slice 操作符。首先，我们获取要删除的项目之前的所有项目。然后，我们将之后的项目连接起来。

- 有四种常见的非修改操作：
  - 向数组添加项目
  - 从数组中删除项目
  - 添加/更改对象中的键
  - 从对象中删除键

我们刚刚介绍了前两个（数组）操作。我们将在后面更多地讨论对象操作，但目前需要知道，一种常见的做法是使用 Object.assign。例如：

```
Object.assign({}, oldObject, newObject)
// <----------------
```

你可以把 Object.assign 看作是将右侧的对象合并到左侧的对象中。newObject 被合并到 oldObject 中，而 oldObject 被合并到 {} 中。这样，oldObject 中的所有字段都会被保留，除非该字段在 newObject 中也存在。oldObject 和 newObject 都不会被修改。

当然，自己处理所有这些需要非常小心，很容易出错。这是许多人使用 Immutable.js^107 的原因之一，它是一组有助于强制执行不可变性的数据结构。

### 试用我们的动作

现在让我们尝试运行我们的动作：

```
code/redux/redux-chat/tutorial/07-messages-reducer.ts
42 let store = new Store<AppState>(reducer, { messages: [] });
43 console.log(store.getState()); // => { messages: [] }
44
45 store.dispatch({
46   type: 'ADD_MESSAGE',
47   message: 'Would you say the fringe was made of silk?'
48 } as AddMessageAction);
49
50 store.dispatch({
51   type: 'ADD_MESSAGE',
52   message: "Wouldn't have no other kind but silk."
53 } as AddMessageAction);
54
55 store.dispatch({
56   type: 'ADD_MESSAGE',
57   message: 'Has it really got a team of snow white horses?'
58 } as AddMessageAction);
59
60 console.log(store.getState());
61
62 // ->
63 // { messages:
64 //   [ 'Would you say the fringe was made of silk?',
65 //     "Wouldn't have no other kind but silk.",

```

这里我们从一个新 store 开始，调用 store.getState()，可以看到我们有一个空的 messages 数组。

接下来，我们向 store 中添加三条消息¹⁰⁶。对于每条消息，我们指定 type 为 ADD_MESSAGE，并将每个对象转换为 AddMessageAction。

最后，我们记录新状态，可以看到 messages 包含所有三条消息。

我们的三个 dispatch 语句有点丑陋，原因有二：

- 1. 我们每次都必须手动指定 type 字符串。我们可以使用常量，但最好不必这样做，并且

106 https://en.wikipedia.org/wiki/The_Surrey_with_the_Fringe_on_Top





- 2. 我们正在手动将其转换为 AddMessageAction

与其直接将这些对象作为对象创建，不如创建一个函数来创建这些对象。编写函数来创建操作的想法在 Redux 中非常常见，以至于该模式有了一个名称：操作创建者。

### 操作创建者

与其直接将 ADD_MESSAGE 操作作为对象创建，不如让我们创建一个函数来为我们做这件事：

```
class MessageActions {
  static addMessage(message: string): AddMessageAction {
    return {
      type: 'ADD_MESSAGE',
      message: message
    };
  }

  static deleteMessage(index: number): DeleteMessageAction {
    return {
      type: 'DELETE_MESSAGE',
      index: index
    };
  }
}
```

我们在这里创建了一个带有两个静态方法 addMessage 和 deleteMessage 的类。它们分别返回一个 AddMessageAction 和一个 DeleteMessageAction。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_431_0.png)

你绝对不必为操作创建者使用静态方法。你可以使用普通函数、命名空间中的函数，甚至对象上的实例方法等。关键思想是以易于使用的方式组织它们。

现在让我们使用我们的新操作创建者：

```
code/redux/redux-chat/tutorial/08-action-creators.ts

let store = new Store<AppState>(reducer, { messages: [] });
console.log(store.getState()); // => { messages: [] }

store.dispatch(
  MessageActions.addMessage('Would you say the fringe was made of silk?'));
store.dispatch(
  MessageActions.addMessage("Wouldn't have no other kind but silk"));
store.dispatch(
  MessageActions.addMessage('Has it really got a team of snow white horses?'));

console.log(store.getState());

// =>
// messages:
// [ 'Would you say the fringe was made of silk?',
// "Wouldn't have no other kind but silk",
// 'Has it really got a team of snow white horses?' ]
```

这样感觉好多了！

一个额外的好处是，如果我们最终决定更改消息的格式，我们可以在不更新所有 dispatch 语句的情况下完成。例如，假设我们想要添加每条消息的创建时间。我们可以向 addMessage 添加一个 created_at 字段，现在所有 AddMessageActions 都将获得一个 created_at 字段：

```
class MessageActions {
  static addMessage(message: string): AddMessageAction {
    return {
      type: 'ADD_MESSAGE',
      message,
      // something like this
      created_at: new Date()
    };
  }
  // .....
```

## 使用真正的 Redux

> 如果您还没有，您将希望在 code/redux/redux-chat/tutorial 目录中运行 npm install。

我们需要做的第一件事是从 redux 包中导入 Action、Reducer 和 Store。我们还将顺便导入一个辅助方法 createStore：

```ts
// code/redux/redux-chat/tutorial/09-real-redux.ts
import {
  Action,
  Reducer,
  Store,
  createStore
} from 'redux';
```

接下来，与其在创建存储时指定初始状态，我们将让 reducer 创建初始状态。这里我们将此作为 reducer 的默认参数。这样，如果没有传入状态（例如，初始化时第一次调用），我们将使用初始状态：

```ts
// code/redux/redux-chat/tutorial/09-real-redux.ts
let initialState: AppState = { messages: [] };
let reducer: Reducer<AppState> =
  (state: AppState = initialState, action: Action) => {
```

这妙就妙在，我们的 reducer 的其余部分保持不变！

我们需要做的最后一件事是使用 Redux 的 createStore 辅助方法创建存储：

```
code/redux/redux-chat/tutorial/09-real-redux.ts

let store: Store<AppState> = createStore<AppState>(reducer);
```

之后，其他一切都能正常工作！

```
code/redux/redux-chat/tutorial/09-real-redux.ts

let store: Store<AppState> = createStore<AppState>(reducer);
console.log(store.getState()); // => { messages: [] }

store.dispatch(
  MessageActions.addMessage('Would you say the fringe was made of silk?'));
store.dispatch(
  MessageActions.addMessage('Wouldn't have no other kind but silk'));
store.dispatch(
  MessageActions.addMessage('Has it really got a team of snow white horses?'));
console.log(store.getState());
// ->
// { messages:
//   [ 'Would you say the fringe was made of silk?',
//     'Wouldn't have no other kind but silk',
//     'Has it really got a team of snow white horses?' ] }
```

既然我们已经掌握了在隔离状态下使用 Redux，下一步是将其与我们的 Web 应用程序连接起来。让我们现在就做。

## 在 Angular 中使用 Redux

在上一节中，我们介绍了 Redux 的核心，并展示了如何创建 reducer 并使用存储来在隔离状态下管理我们的数据。现在是时候升级一下，将 Redux 与我们的 Angular 组件集成了。

在本节中，我们将创建一个最小的 Angular 应用程序，其中仅包含一个可以通过按钮递增和递减的计数器。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_435_0.png)

计数器应用

通过使用如此小的应用程序，我们可以专注于 Redux 和 Angular 之间的集成点，然后在下一节中进入更大的应用程序。但首先，让我们看看如何构建这个计数器应用程序！

> 在这里，我们将直接将 Redux 与 Angular 集成，中间不使用任何辅助库。有几个开源库的目标是使此过程更加容易，您可以在下面的参考部分中找到它们。
>
> 话虽如此，一旦您了解底层发生了什么（这正是我们在这里要讲解的内容），使用那些库就会容易得多。

### 规划我们的应用程序

如果您记得，规划我们的 Redux 应用程序的三个步骤是：

- 1. 定义我们中央应用程序状态的结构
- 2. 定义将更改该状态的操作，以及
- 3. 定义一个 reducer，它接收旧状态和一个操作，并返回一个新状态。

对于这个应用程序，我们只是要递增和递减一个计数器。我们在上一节中已经这样做过，因此我们的操作、存储和 reducer 都会非常熟悉。

编写 Angular 应用程序时还需要做的另一件事是决定在哪里创建组件。在这个应用程序中，我们将有一个顶级 AppComponent，它包含我们在屏幕截图中看到的视图。

从高层次来看，我们将执行以下操作：

- 1. 创建我们的存储，并通过依赖注入使其对整个应用程序可访问
- 2. 订阅存储的更改并在我们的组件中显示它们
- 3. 当发生变化（按下按钮）时，我们将向存储分发一个操作。

规划就够多了，让我们看看这在实践中是如何工作的！

### 设置 Redux

### 定义应用程序状态

让我们来看看我们的 AppState：

```
code/redux/redux-chat/redux-counter/src/app/app.state.ts
export interface AppState {
  counter: number;
};
```

在这里，我们将核心状态结构定义为 AppState - 它是一个具有一个键 counter 的对象，counter 是一个数字。在下一个示例（聊天应用程序）中，我们将讨论如何拥有更复杂的状态，但目前这已经足够了。

### 定义 Reducers

接下来，让我们定义 reducer，它将处理应用程序状态中计数器的递增和递减：

```
code/redux/redux-chat/redux-counter/src/app/counter.reducer.ts

```typescript
import {
  INCREMENT,
  DECREMENT
} from './counter.actions';

const initialState: AppState = { counter: 0 };

// Create our reducer that will handle changes to the state
export const counterReducer: Reducer<AppState> =
  (state: AppState = initialState, action: Action): AppState => {
    switch (action.type) {
      case INCREMENT:
        return Object.assign({}, state, { counter: state.counter + 1 });
      case DECREMENT:
        return Object.assign({}, state, { counter: state.counter - 1 });
      default:
        return state;
    }
  };
```
```

我们首先导入常量 `INCREMENT` 和 `DECREMENT`，它们由我们的操作创建者导出。它们只是定义为字符串 `'INCREMENT'` 和 `'DECREMENT'`，但如果我们拼写错误，编译器提供的额外帮助很好。我们稍后将查看那些操作创建者。

`initialState` 是一个 `AppState`，它将计数器设置为 0。

`counterReducer` 处理两个操作：`INCREMENT`，它将 1 加到当前计数器上，以及 `DECREMENT`，它减去 1。两个操作都使用 `Object.assign` 来确保我们不会 *变更* 旧状态，而是创建一个新对象并将其作为新状态返回。

既然我们在这里，让我们看看操作创建者

### 定义操作创建者

我们的操作创建者是返回定义要执行的操作的对象的函数。下面的 `increment` 和 `decrement` 返回一个定义适当类型的对象。





```typescript
import {
  Action,
  ActionCreator
} from 'redux';

export const INCREMENT: string = 'INCREMENT';
export const increment: ActionCreator<Action> = () => ({
  type: INCREMENT
});

export const DECREMENT: string = 'DECREMENT';
export const decrement: ActionCreator<Action> = () => ({
  type: DECREMENT
});
```

注意，我们的 action 创建器函数返回的类型是 `ActionCreator<Action>`。`ActionCreator` 是 Redux 定义的泛型类，我们用它来定义创建 action 的函数。在这里，我们使用的是具体类 `Action`，但也可以使用更具体的 Action 类，例如我们在上一节中定义的 `AddMessageAction`。

## 创建 Store

既然我们有了 reducer 和 state，就可以这样创建 store：

```
let store: Store<AppState> = createStore<AppState>(counterReducer);
```

不过，Redux 很棒的一点之一是它拥有一套强大的开发者工具。具体来说，有一个 Chrome 扩展程序 109，它可以让我们监控应用程序的状态并分发 action。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_439_0.png)

Redux Devtools 配合的计数器应用

Redux Devtools 真的很棒，因为它能让我们清晰地了解流经系统的每个 action 及其对状态的影响。

现在就去安装 Redux Devtools Chrome 扩展程序 110 吧！

要使用 Devtools，我们需要做一件事：将其添加到我们的 store 中。

```
code/redux/redux-chat/redux-counter/src/app/app.store.ts

16 const devtools: StoreEnhancer<AppState> =
17   window['devToolsExtension'] ?
18   window['devToolsExtension']() : f => f;
```

使用我们应用程序的所有人不一定都安装了 Redux Devtools。上面的代码会检查 window.devToolsExtension（由 Redux Devtools 定义），如果存在，我们将使用它。如果不存在，我们只是返回一个恒等函数 (f => f)，它会返回传递给它的任何内容。

中间件是指增强另一个库功能的函数。Redux Devtools 是 Redux 众多可能的中间件库之一。Redux 支持许多有趣的中间件，编写自己的中间件也很简单。

你可以在此处 111 阅读更多关于 Redux 中间件的内容。

110 https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=en
111 http://redux.js.org/docs/advanced/Middleware.html

要使用这个 devtools，我们将其作为 _中间件_ 传递给我们的 Redux store：

```
code/redux/redux-chat/redux-counter/src/app/app.store.ts

export function createAppStore(): Store<AppState> {
    return createStore<AppState>(
        reducer,
        compose(devtools)
    );
}
```

现在，每当我们分发一个 action 并更改状态时，就可以在浏览器中检查它了！

## 提供 Store

既然我们已经设置好了 Redux 核心，让我们把注意力转向 Angular 组件。让我们创建顶级 Angular 组件 AppComponent。这将是我们用来引导 Angular 的组件：

我们将使用 AppComponent 作为根组件。请记住，由于这是一个 Redux 应用程序，我们需要使 store 实例在整个应用程序中都可访问。我们该怎么做？我们将使用依赖注入 (DI)。

如果你还记得依赖注入章节的内容，当我们想要通过 DI 公开某个内容时，我们会使用 providers 配置将其添加到 NgModule 的 providers 列表中。

当我们向 DI 系统提供某个内容时，需要指定两件事：

- 1. 用于引用此可注入依赖项的 token
- 2. 注入依赖项的方式

通常，如果我们想要提供一个单例服务，可能会使用 useClass 选项，如下所示：

```
{ provide: SpotifyService, useClass: SpotifyService }
```

在上述情况中，我们使用类 SpotifyService 作为 DI 系统中的 token。useClass 选项告诉 Angular 创建 SpotifyService 的实例，并在每次请求 SpotifyService 注入时复用该实例（例如，维护一个单例）。

使用这种方法的一个问题是，我们不希望 Angular 来创建我们的 store——我们上面已经通过 createStore 自己创建了。我们只想使用已经创建的 store。

为此，我们将使用 provide 的 useValue 选项。我们以前曾用过可配置的值，例如 API_URL：

```
{ provide: API_URL, useValue: 'http://localhost/api' }
```

我们还需要弄清楚的唯一一件事是，我们想要使用什么 token 来进行注入。我们的 store 类型是 Store<AppState>：

```
code/redux/redux-chat/redux-counter/src/app/app.store.ts
export function createAppStore(): Store<AppState> {
  return createStore<AppState>(
    reducer,
    compose(devtools)
  );
}
export const appStoreProviders = [
  { provide: AppStore, useFactory: createAppStore }
];
```

Store 是一个接口，而不是类，不幸的是，我们不能将接口用作依赖注入键。

> 如果你有兴趣了解为什么不能将接口用作 DI 键，那是因为 TypeScript 接口在编译后会被移除，在运行时不可用。

如果你想阅读更多内容，请参见此处 112、此处 113 和此处 114。

这意味着我们需要创建自己的 token，用于注入 store。幸运的是，Angular 使这变得很容易。让我们在单独的文件中创建这个 token，以便我们可以从应用程序中的任何位置导入它；

```
code/redux/redux-chat/redux-counter/src/app/app.store.ts

export const AppStore = new InjectionToken('App.store');
```

在这里，我们创建了一个 const AppStore，它使用 Angular 的 InjectionToken 类。InjectionToken 比直接注入字符串更好，因为它可以帮助我们避免冲突。

现在我们可以将此 token AppStore 与 provide 一起使用了。让我们现在就这么做。

## 引导应用程序

回到 app.module.ts，让我们创建用于引导应用程序的 NgModule：

```
code/redux/redux-chat/redux-counter/src/app/app.module.ts

import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';
import { appStoreProviders } from './app.store';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpClientModule
  ],
  providers: [ appStoreProviders ],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

现在，我们可以通过注入 AppStore 在应用程序中的任何位置获取 Redux store 的引用。我们现在最需要它的地方是 AppComponent。

> 请注意，我们从 app.store.ts 导出了函数 appStoreProviders，然后在 providers 中使用了该函数。为什么不直接使用 { provide: ..., useFactory: ... } 语法？答案与 AOT 有关——如果我们想要对使用函数的提供者进行 AOT 编译，我们必须先从另一个模块将其导出为函数。

## AppComponent

现在设置已经完成，我们可以开始创建实际向用户显示计数器并提供按钮让用户更改状态的组件了。

### 导入

让我们先来看看导入部分：

```
code/redux/redux-chat/redux-counter/src/app/app.component.ts
import { Component, Inject } from '@angular/core';
import { Store } from 'redux';
import { AppStore } from './app.store';
import { AppState } from './app.state';
import * as CounterActions from './counter.actions';
```

我们从 Redux 导入 Store，以及我们的注入器 token AppStore，它将为我们提供 store 单例实例的引用。我们还导入 AppState 类型，这有助于了解中央状态的结构。

最后，我们使用 * as CounterActions 导入我们的 action 创建器。这种语法将允许我们调用 CounterActions.increment() 来创建一个 INCREMENT action。

### 模板

让我们看看 AppComponent 的模板。

> 在本章中，我们使用 CSS 框架 Bootstrap 添加了一些样式

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_444_0.png)

计数器应用模板

```html
<div class="row">
  <div class="col-sm-6 col-md-4">
    <div class="thumbnail">
      <div class="caption">
        <h3>Counter</h3>
        <p>Custom Store</p>
      </div>
      <p>
        The counter value is:
        <b>{ counter }</b>
      </p>
    </div>
  </div>
</div>
```




<p>
<button (click)="increment()"
class="btn btn-primary">
增加
</button>
<button (click)="decrement()"
class="btn btn-default">
减少
</button>
</p>
</div>
</div>
</div>
</div>

这里需要注意三点，我们正在：

- 1. 在 {{ counter }} 中显示计数器的值
- 2. 在按钮中调用 increment() 函数，以及
- 3. 在按钮中调用 decrement() 函数。

## 构造函数

请记住，此组件依赖于 Store，因此我们需要在构造函数中注入它。这是我们使用自定义 AppStore 令牌来注入依赖项的方法：

```
code/redux/redux-chat/redux-counter/src/app/app.component.ts
import { Component, Inject } from '@angular/core';
import { Store } from 'redux';
import { AppStore } from './app.store';
import * as AppState from './app.state';
import { CounterActions } from './counter.actions';

@Component({
selector: 'app-root',
templateUrl: './app.component.html',
styleUrls: ['./app.component.css']
})
export class AppComponent {
  counter: number;

  constructor(@Inject(AppStore) private store: Store<AppState>) {
    store.subscribe(() => this.readState());
    this.readState();
  }

  readState() {
    const state: AppState = this.store.getState() as AppState;
    this.counter = state.counter;
  }

  increment() {
    this.store.dispatch(CounterActions.increment());
  }

  decrement() {
    this.store.dispatch(CounterActions.decrement());
  }
}
```

我们使用 @Inject 装饰器来注入 AppStore - 请注意，我们将变量 store 的类型定义为 Store<AppState>。使用与所注入依赖项类型不同的注入令牌，与使用类作为注入令牌（Angular 会推断要注入的内容）略有不同。

我们将 store 设置为实例变量（使用 private store）。现在我们有了 store，可以监听更改。在这里，我们调用 store.subscribe 并调用 this.readState()，我们将在下面定义它。

store 仅在派发新操作时才会调用 subscribe，因此在此情况下，我们需要确保至少手动调用一次 readState，以确保我们的组件获取初始数据。

readState 方法从我们的 store 中读取并将 this.counter 更新为当前值。因为 this.counter 是此类上的属性并在视图中绑定，Angular 会检测到其变化并重新渲染此组件。

我们定义了两个辅助方法：increment 和 decrement，它们各自将相应的操作派发到 store。

## 把所有内容整合在一起

## 试一试！

```
cd code/redux/redux-chat/redux-counter
npm install
npm start
open http://localhost:4200
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_447_0.png)

计数器应用示例

恭喜！你已创建第一个 Angular 和 Redux 应用！

## 接下来

既然我们已使用 Redux 和 Angular 构建了一个基本应用，我们应该尝试构建一个更复杂的应用。在构建更大的应用时，我们会遇到新的挑战，例如：

- 我们如何合并 reducers？
- 我们如何从 state 的不同分支中提取数据？
- 我们应该如何组织 Redux 代码？

在下一章中，我们将构建一个聊天应用，解决所有这些问题！

## 参考资料

如果您想了解更多关于 Redux 的信息，以下是一些优秀资源：

- 官方 Redux 网站^116
- Redux 创建者的此视频教程^117
- 实战 Redux^118（演示文稿幻灯片）
- 高阶 reducer 的威力^119

要了解更多关于 Redux 和 Angular 的信息，请查看：

- angular2-redux^120
- ng2-redux^121
- ngrx/store^122

116 http://redux.js.org/
117 https://egghead.io/courses/getting-started-with-redux
118 https://speakerdeck.com/christian/real-world-redux
119 http://slides.com/omnidan/hor
120 https://github.com/InfomediaLtd/angular2-redux
121 https://github.com/angular-redux/ng2-redux
122 https://github.com/ngrx/store

# Angular 中的中级 Redux

在上一章中，我们学习了 Redux，这是一种流行且优雅的数据架构。在该章中，我们构建了一个极其基本的应用，将我们的 Angular 组件和 Redux store 连接在一起。

在本章中，我们将采纳这些思想并在其基础上构建，以创建一个更复杂的聊天应用。

以下是我们将要构建的应用的截图：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_449_0.png)

已完成的聊天应用

## 本章背景

在本书前面，我们使用 RxJS 构建了一个聊天应用。我们将再次构建同一个应用，只不过这次使用 Redux。其目的是让您能够比较和对比同一应用在不同数据架构策略下的工作方式。

您不需要阅读过 RxJS 章节就能学习本章。本章与 RxJS 章节相对独立。如果您读过那一章，您可以浏览本节中代码大体相同的部分（例如，数据模型本身变化不大）。

我们确实期望您已阅读过上一章 Redux 章节，或至少对 Redux 有一定了解。

## 聊天应用概览

在此应用中，我们提供了几个您可以聊天的机器人。打开代码并试一试：

```
cd code/redux/redux-chat
npm install
npm start
```

现在在浏览器中打开 http://localhost:4200。

请注意此应用的几点：

- 您可以点击线程与其他人聊天
- 机器人会根据其个性向您回复消息
- 右上角的未读消息计数与未读消息数量保持同步

让我们看看此应用的构建概览。我们有

- 3 个顶级 Angular 组件
- 3 个模型
- 以及 2 个 reducers，及其各自的操作创建器

让我们逐一查看它们。

## 组件

页面分解为三个顶级组件：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_451_0.png)

Redux 聊天顶级组件

- ChatNavBarComponent - 包含未读消息计数
- ChatThreadsComponent - 显示可点击的线程列表，以及最近的消息和对话头像
- ChatWindowComponent - 显示当前线程中的消息，并带有一个用于发送新消息的输入框

## 模型

此应用还有三个模型：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_452_0.png)

Redux 聊天模型

- User - 存储聊天参与者的信息
- Message - 存储单个消息
- Thread - 存储消息集合以及关于对话的一些数据

## Reducers

在此应用中，我们有两个 reducers：

- UsersReducer - 处理当前用户的信息
- ThreadsReducer - 处理线程及其消息

## 摘要

从高层次来看，我们的数据架构如下：

- 关于用户和线程（包含消息）的所有信息都包含在我们的中央 store 中
- 组件订阅该 store 的更改并显示相应数据（未读计数、线程列表、消息本身）
- 当用户发送消息时，我们的组件会向 store 派发一个操作

在本章剩余部分，我们将深入探讨如何使用 Angular 和 Redux 实现此功能。我们将先实现我们的模型，然后了解如何创建我们的 app state 和 reducers，最后实现组件。

## 实现模型

让我们先从简单的内容开始，看看模型。

我们将把每个模型定义指定为接口。这不是强制性的，如果您愿意，可以自由使用更复杂的对象。话虽如此，具有会改变其内部状态的方法的对象可能会破坏我们所追求的函数式模型。

也就是说，对我们 app state 的所有更改都应仅由 reducers 进行 - state 中的对象本身应是不可变的。

因此，通过为我们的模型定义接口，

- 1. 我们能够确保我们正在使用的对象在编译时符合预期格式，并且
- 2. 我们不会冒有人意外向模型对象添加会以意外方式工作的方法的风险。

### User

我们的 User 接口具有 id、name 和 avatarSrc。

```typescript
/**
 * A User represents an agent that sends messages
 */
export interface User {
  id: string;
  name: string;
  avatarSrc: string;
  isClient?: boolean;
}
```

我们还有一个布尔值 isClient（问号表示该字段是可选的）。对于代表客户端（即使用该应用的人）的 User，我们将此值设置为 true。




## 线程

同样，Thread 也是一个 TypeScript 接口：

`code/redux/redux-chat/src/app/thread/thread.model.ts`

```typescript
import { Message } from './../message/message.model';

/**
 * Thread represents a group of Users exchanging Messages
 */
export interface Thread {
  id: string;
  name: string;
  avatarSrc: string;
  messages: Message[];
}
```

我们存储 Thread 的 id、名称和当前的 avatarSrc。我们还期望 messages 字段中是一个 Message 数组。

## 消息

Message 是我们第三个也是最后一个模型接口：

`code/redux/redux-chat/src/app/message/message.model.ts`

```typescript
import { User } from './../user/user.model';
import { Thread } from './../thread/thread.model';

/**
 * Message represents one message being sent in a Thread
 */
export interface Message {
  id: string;
  sentAt: Date;
  isRead: boolean;
  thread: Thread;
  author: User;
  text: string;
}
```

每条消息都有：

- id - 消息的 id
- sentAt - 发送消息的时间
- isRead - 一个布尔值，表示消息已被读取
- author - 撰写这条消息的 User
- text - 消息的文本
- thread - 对包含 Thread 的引用

## 应用状态

现在我们有了模型，来谈谈中心状态的形状。在上一章中，我们的中心状态是一个单一对象，带有键 counter，其值为一个数字。然而，这个应用更加复杂。

以下是我们应用状态的第一部分：

`code/redux/redux-chat/src/app/app.reducer.ts`

```typescript
export interface AppState {
  users: UsersState;
  threads: ThreadsState;
}
```

我们的 AppState 也是一个接口，它有两个顶级键：users 和 threads - 这些由另外两个接口 UsersState 和 ThreadsState 定义，分别在各自的 reducer 中定义。

## 关于代码布局的一句话

这是我们在 Redux 应用中使用的常见模式：顶级状态为每个 reducer 有一个顶级键。在我们的应用中，我们将把这个顶级 reducer 保留在 app.reducer.ts 中。

每个 reducer 将有自己的文件。在该文件中，我们将存储：

- 描述状态树该分支的接口
- 状态树该分支的初始状态值
- reducer 本身
- 查询状态树该分支的任何选择器 - 我们还没有谈论选择器，但很快就会。

我们将所有这些不同的东西放在一起的原因是，它们都处理状态树这个分支的结构。通过将这些东西放在同一个文件中，可以非常容易地同时重构一切。

如果你愿意，可以自由地有多层嵌套。这是分解应用中大型模块的好方法。

## 根 Reducer

既然我们在谈论如何拆分 reducers，现在让我们看看我们的根 reducer：

`code/redux/redux-chat/src/app/app.reducer.ts`

```typescript
export interface AppState {
  users: UsersState;
  threads: ThreadsState;
}

const rootReducer: Reducer<AppState> = combineReducers<AppState>({
  users: UsersReducer,
  threads: ThreadsReducer
});

export default rootReducer;
```

注意这里的对称性 - 我们的 UsersReducer 将在 users 键上操作，该键的类型是 UsersState，而我们的 ThreadsReducer 将在 threads 键上操作，该键的类型是 ThreadsState。

这是由 combineReducers 函数实现的，它接受一个键和 reducer 的映射，并返回一个新的 reducer，以适当地在这些键上操作。

当然，我们还没有完成对 AppState 结构的查看，所以现在让我们做这件事。

## UsersState

我们的 UsersState 持有对 currentUser 的引用。

`code/redux/redux-chat/src/app/user/users.reducer.ts`

```typescript
export interface UsersState {
  currentUser: User;
}

const initialState: UsersState = {
  currentUser: null
};
```

你可以想象，状态树的这个分支可以保存关于所有用户的信息，例如他们上次出现的时间、空闲时间等。但目前这已经足够了。

我们将在下面定义 reducer 时在 reducer 中使用 initialState，但目前我们只是将当前用户设置为 null。

## ThreadsState

让我们看看 ThreadsState：

`code/redux/redux-chat/src/app/thread/threads.reducer.ts`

```typescript
export interface ThreadsEntities {
  [id: string]: Thread;
}

export interface ThreadsState {
  ids: string[];
  entities: ThreadsEntities;
  currentThreadId?: string;
}

const initialState: ThreadsState = {
  ids: [],
  currentThreadId: null,
  entities: {}
};
```

我们首先定义一个名为 ThreadsEntities 的接口，它是 thread ids 到 Threads 的映射。其想法是，我们能够在这个映射中按 id 查找任何线程。

在 ThreadsState 中，我们还存储一个 ids 数组。这将存储我们可能在 entities 中找到的可能 id 列表。

这种策略被常用的库 normalizr^123 使用。其想法是，当我们标准化如何在 Redux 状态中存储实体时，我们就能构建帮助库，并且使用起来更清晰。与其猜测状态中每个树的格式是什么，当我们使用 normalizr 时，许多选择已经为我们做出，我们能够更快地工作。

我选择不在本章中教授 normalizr，因为我们正在学习很多其他事情。话虽如此，我非常可能会在我的生产应用程序中使用 normalizr。

话虽如此，normalizr 是完全可选的 - 不使用它，我们的应用程序不会发生重大变化。

如果你想学习如何使用 normalizr，请查看官方文档^124、这篇博客文章^125，以及 Redux 创建者 Dan Abramov 在这里引用的线程^126

我们在 currentThreadId 中存储当前查看的线程 - 这里的想法是，我们想知道用户当前正在查看哪个线程。

我们将 initialState 设置为“空”值。

## 可视化我们的 AppState

Redux Devtools 为我们提供了一个“图表”视图，让我们检查应用程序的状态。以下是加载所有演示数据后我的样子：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_459_0.png)

## Redux 聊天状态图

有趣的是，我们可以将鼠标悬停在单个节点上，查看该数据片段的属性：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_460_0.png)

检查当前线程

## 构建 Reducers（和 Action Creators）

既然我们有了中心状态，就可以开始使用我们的 reducers 来更改它！由于 reducers 处理 actions，我们需要知道 reducer 中 actions 的格式。所以让我们在构建 reducers 的同时构建我们的 action creators

## 设置当前用户 Action Creators

UsersState 存储当前用户。这意味着我们需要一个动作来设置当前用户。我们将把 actions 放在 actions 文件夹中，并将 actions 命名为与其对应的 reducer 匹配，在此例中为 UserActions。

```typescript
export const SET_CURRENT_USER = '[User] Set Current';
export interface SetCurrentUserAction extends Action {
    user: User;
}
export const setCurrentUser: ActionCreator<SetCurrentUserAction> =
    (user) => ({
        type: SET_CURRENT_USER,
        user: user
    });
```

在这里，我们定义了 const SET_CURRENT_USER，我们将在 reducer 中用它进行 switch。

我们还定义了一个新的子接口 SetCurrentUserAction，它扩展 Action 以添加 user 属性。我们将使用 user 属性来指示 *哪个用户* 我们想要设为当前用户。

函数 setCurrentUser 是我们的适当 action creator 函数。它将 user 作为参数，并返回一个 SetCurrentUserAction，我们可以将其提供给 reducer。

## UsersReducer - 设置当前用户

现在我们将注意力转向我们的 UsersReducer：

```typescript
export const UsersReducer =
    function(state: UsersState = initialState, action: Action): UsersState {
    switch (action.type) {
    case UserActions.SET_CURRENT_USER:
    const user: User = (<UserActions.SetCurrentUserAction>action).user;
    return {
    currentUser: user
    };
    default:
    return state;
    }
    };
```




Our UsersReducer 接受 UsersState 作为第一个参数。请注意，这不是 AppState！我们的“子 reducer”仅处理状态树的其分支。

与所有 reducer 一样，Our UsersReducer 返回一个新状态，在此情况下它是 UsersState 类型。

接下来，我们根据 action.type 进行分支处理，并处理 UserActions.SET_CURRENT_USER。

为了设置当前用户，我们需要从传入的 action 中获取用户。为此，我们首先将 action 转换为 UserActions.SetCurrentUserAction，然后读取 user 字段。

> 最初创建 SetCurrentUserAction 而后又根据类型字符串而非直接使用类型进行分支处理，这看起来可能有点奇怪。
>
> 确实，我们在这里有点在与 TypeScript 作对。当 TypeScript 编译为 JavaScript 时，我们会丢失接口元数据。我们可以尝试某种形式的反射（通过装饰器元数据，或查看构造函数等）。
>
> 虽然在 dispatch 时将 SetCurrentUserAction 向下转换为 Action 然后再转换回来有点丑陋，但这是为该应用处理这种“多态分发”的一种直接且可移植的方式。

我们需要返回一个新的 UsersState。由于 UsersState 只有一个键，我们返回一个对象，将 currentUser 设置为传入 action 的 user。

## 线程和消息概述

我们应用程序的核心是线程中的消息。我们需要支持三个操作：

- 1. 向状态中添加新线程
- 2. 向线程添加消息
- 3. 选择线程

让我们先创建一个新线程

## 添加新线程的动作创建者

这是向我们的状态中添加新 Thread 的动作创建者：

```
code/redux/redux-chat/src/app/thread/thread.actions.ts
22 export const ADD_THREAD = '[Thread] Add';
23 export interface AddThreadAction extends Action {
24   thread: Thread;
25 }
26 export const addThread: ActionCreator<AddThreadAction> =
27   (thread) => ({
28     type: ADD_THREAD,
29     thread: thread
30   });
```

请注意，这在结构上与我们之前的动作创建者非常相似。我们定义了一个可用于分支处理的 const `ADD_THREAD`、一个自定义的 `Action`，以及一个生成 Action 的动作创建者 `addThread`。

请注意，我们在这里并不初始化 `Thread` 本身——`Thread` 是作为参数接受的。

## 添加新线程的 Reducer

现在让我们通过处理 `ADD_THREAD` 来启动我们的 ThreadsReducer：

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts
45 export const ThreadsReducer =
46   function(state: ThreadsState = initialState, action: Action): ThreadsState {
47   switch (action.type) {
48   // Adds a new Thread to the list of entities
49   case ThreadActions.ADD_THREAD: {
50     const thread = (<ThreadActions.AddThreadAction>action).thread;
51     if (state.ids.includes(thread.id)) {
52       return state;
53     }
54     return {
ids: [ ...state.ids, thread.id ],
currentThreadId: state.currentThreadId,
entities: Object.assign({}, state.entities, {
  [thread.id]: thread
});
};
}
// Adds a new Message to a particular Thread
```

我们的 ThreadsReducer 处理 ThreadsState。当处理 ADD_THREAD 动作时，我们将动作对象转换回 ThreadActions.AddThreadAction，然后提取出 Thread。

接下来，我们检查这个新的 thread.id 是否已经出现在 state.ids 列表中。如果是，则不做任何更改，而是返回当前状态。

但是，如果这个线程是新的，那么我们需要将其添加到当前状态中。

请记住，在创建新的 ThreadsState 时，我们需要小心不要修改旧状态。这看起来比我们迄今为止处理的任何状态都要复杂，但原则上差别不大。

我们首先将 thread.id 添加到 ids 数组中。这里我们使用 ES6 展开运算符 (...) 来表示我们要将现有的 state.ids 全部放入这个新数组，然后将 thread.id 追加到末尾。

当我们添加新线程时，currentThreadId 不会改变，因此对于此字段，我们返回旧的 state.currentThreadId。

对于 entities，请记住它是一个对象，其中键是每个线程的字符串 id，值是线程本身。我们在这里使用 Object.assign 来创建一个新对象，将旧的 state.entities 与我们新添加的线程合并为一个新对象。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_465_0.png)

当我们需要进行更改时，你可能有点厌倦了仔细复制这些对象。这是一种常见的反应！事实上，在这里不小心造成突变很容易。

这就是 Immutable.js 被编写的原因。Immutable.js 经常与 Redux 一起用于此目的。当我们使用 Immutable 时，这些仔细的更新会为我们处理。

我建议你看看 Immutable.js，看看它是否适合你的 reducers。

现在我们可以向中央状态添加新线程了！

## 添加新消息的动作创建者

既然我们有了线程，就可以开始向其中添加消息了。

让我们定义一个用于添加消息的新动作：

```
code/redux/redux-chat/src/app/thread/thread.actions.ts

export const ADD_MESSAGE = '[Thread] Add Message';
export interface AddMessageAction extends Action {
  thread: Thread;
  message: Message;
}
```

AddMessageAction 将一个 Message 添加到 Thread 中。

这是添加消息的动作创建者：

```
code/redux/redux-chat/src/app/thread/thread.actions.ts

export const addMessage: ActionCreator<AddMessageAction> =
  (thread: Thread, messageArgs: Message): AddMessageAction => {
    const defaults = {
      id: uuid(),
      sentAt: new Date(),
      isRead: false,
      thread
    };

    const message: Message = Object.assign({}, defaults, messageArgs);

    return {
      type: ADD_MESSAGE,
      thread,
      message: message
    };
  };
```

addMessage 动作创建者接受一个 thread 和一个用于构建消息的对象。请注意，我们在这里保留了一组默认值。其理念是，我们希望封装创建 id、设置时间戳和设置 isRead 状态。例如，想要发送消息的人不应该担心 UUID 是如何生成的。

话虽如此，使用此库的客户端可能事先构建了消息，如果他们发送带有现有 id 的消息，我们希望保留它。为了启用这种默认行为，我们将 messageArgs 合并到 defaults 中，并将这些值复制到一个新对象。

最后，我们返回带有 thread 和新 message 的 ADD_MESSAGE 动作。

## 添加新消息的 Reducer

现在我们将 ADD_MESSAGE 处理程序添加到我们的 ThreadsReducer 中。当添加新消息时，我们需要获取 thread 并将消息添加到其中。

这里有一个需要处理的棘手问题，目前可能不太明显：如果 thread 是“当前线程”，我们需要将此消息标记为已读。

用户始终会有一个他们正在查看的“当前线程”。我们将规定，如果向当前线程添加新消息，则它会自动标记为已读。

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts

case ThreadActions.ADD_MESSAGE: {
    const thread = (<ThreadActions.AddMessageAction>action).thread;
    const message = (<ThreadActions.AddMessageAction>action).message;

    // special case: if the message being added is in the current thread, then
    // mark it as read
    const isRead = message.thread.id === state.currentThreadId ?
        true : message.isRead;

    const newMessage = Object.assign({}, message, { isRead: isRead });

    // grab the old thread from entities
    const oldThread = state.entities[thread.id];

    // create a new thread which has our newMessage
    const newThread = Object.assign({}, oldThread, {
        messages: [...oldThread.messages, newMessage]
    });

    return {
        ids: state.ids, // unchanged
        currentThreadId: state.currentThreadId, // unchanged
        entities: Object.assign({}, state.entities, {
            [thread.id]: newThread
        })
    };
}
// Select a particular thread in the UI
```

代码有点长，因为我们小心不要修改原始 thread，但原则上与我们迄今所做的没有太大区别。

我们首先提取 thread 和 message。

接下来，如果消息属于“当前线程”，我们将其标记为已读（我们将在下一节中查看如何设置当前线程）。




然后我们获取 oldThread 并创建一个 newThread，其中将 newMessage 追加到旧消息之后。

最后我们返回新的 ThreadsState。添加消息不会更改当前的线程 ID 列表和 currentThreadId，因此我们在此处传递旧值。我们唯一更改的是使用 newThread 更新 entities。

现在让我们实现数据支柱的最后一部分：选择线程。

## 选择线程的动作创建者

我们的用户可以同时进行多个聊天会话。但是，我们只有一个聊天窗口（用户可以在其中阅读和发送消息）。当用户点击某个线程时，我们希望在聊天窗口中显示该线程的消息。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_468_0.png)

## 选择线程

我们需要跟踪哪个线程是当前选中的线程。为此，我们将使用 ThreadsState 中的 currentThreadId 属性。

让我们为此创建动作：

```
code/redux/redux-chat/src/app/thread/thread.actions.ts

export const SELECT_THREAD = '[Thread] Select';
export interface SelectThreadAction extends Action {
  thread: Thread;
}
export const selectThread: ActionCreator<SelectThreadAction> =
  (thread) => ({
    type: SELECT_THREAD,
    thread: thread
  });
```

此动作在概念上没有什么新内容：我们有一个新的 SELECT_THREAD 类型，并将我们正在选择的 Thread 作为参数传递。

## 选择线程的 Reducer

要选择一个线程，我们需要做两件事：

- 1. 将 currentThreadId 设置为所选线程的 ID
- 2. 将该线程中的所有消息标记为已读

这是该 Reducer 的代码：

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts

case ThreadActions.SELECT_THREAD: {
  const thread = (ThreadActions.SelectThreadAction.action).thread;
  const oldThread = state.entities[thread.id];
  // mark the messages as read
  const newMessages = oldThread.messages.map(
    (message) => Object.assign({}, message, { isRead: true }));
  // give them to this new thread
  const newThread = Object.assign({}, oldThread, {
    messages: newMessages
  });
  return {
    ids: state.ids,
    currentThreadId: thread.id,
    entities: Object.assign({}, state.entities, {
      [thread.id]: newThread
    })
  }
}

default:
  return state;
}
```

我们首先获取要选择的线程，然后使用该 thread.id 从 state 中获取当前存在的 Thread 以获取值。

这种操作有点防御性。为什么不直接使用传入的 thread 呢？对于某些应用来说，这可能是正确的设计决策。在此示例中，我们通过读取 state.entities 中该线程的最后已知值来防止 thread 受到外部突变的影响。

接下来，我们创建所有旧消息的副本并将它们设置为 isRead: true。然后我们将这些已读的新消息分配给 newThread。

最后，我们返回新的 ThreadsState。

## Reducer 总结

我们成功了！以上是我们数据架构支柱所需的一切。

回顾一下，我们有一个 UsersReducer 用于维护当前用户。我们有一个 ThreadsReducer，它管理：

- 线程列表
- 这些线程中的消息
- 当前选中的线程

我们可以从这些数据中推导出所需的其他一切内容（例如未读计数）。

现在我们需要将它们连接到我们的组件！

## 构建 Angular 聊天应用

如前所述，页面分解为三个顶级组件：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_471_0.png)

## Redux 聊天顶级组件

- ChatNavBarComponent - 包含未读消息计数
- ChatThreadsComponent - 显示可点击的线程列表，以及最近的消息和对话头像
- ChatWindowComponent - 显示当前线程中的消息，并带有一个用于发送新消息的输入框

我们将像上一章一样引导我们的应用。我们将在应用顶部初始化 Redux store，并通过 Angular 的依赖注入系统提供它（如果这看起来不熟悉，请参阅上一章）：

```
code/redux/redux-chat/src/app/app.store.ts
import { InjectionToken } from '@angular/core';
import {
  createStore,
  Store,
  compose,
  StoreEnhancer
} from 'redux';

import {
  AppState,
  default as reducer
} from './app.reducer';

export const AppStore = new InjectionToken('App.store');

const devtools: StoreEnhancer<AppState> =
  window['devToolsExtension'] ?
  window['devToolsExtension']() : f => f;

export function createAppStore(): Store<AppState> {
  return createStore<AppState>(
    reducer,
    compose(devtools)
  );
}

export const appStoreProviders = [
  { provide: AppStore, useFactory: createAppStore }
];
```

## 顶级 AppComponent

我们的 AppComponent 组件是顶级组件。它除了渲染 ChatPage 之外不做太多事情。

```
code/redux/redux-chat/src/app/app.component.ts

import { Component, Inject } from '@angular/core';
import * as Redux from 'redux';

import { AppStore } from './app.store';
import { AppState } from './app.reducer';
import { ChatExampleData } from './data/chat-example-data';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(@Inject(AppStore) private store: Redux.Store<AppState>) {
    ChatExampleData(store);
  }
}
```

以及模板：

```
code/redux/redux-chat/src/app/app.component.html

<div>
  <chat-page></chat-page>
</div>
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_473_0.png)

对于此应用，机器人在客户端上操作数据，未连接到服务器。函数 ChatExampleData() 为应用设置初始数据。本书不会详细介绍此代码，因此如果您想了解其工作原理，请随时查看磁盘上的代码。

我们在此应用中不使用路由器，但如果使用，我们会将其放在应用的顶层。目前，我们将创建一个 ChatPage，它将渲染应用的大部分内容。

此应用中没有其他页面，但为每个页面提供自己的组件是个好主意，以防将来添加页面。

## ChatPage

我们的聊天页面渲染三个主要组件：

- ChatNavBarComponent
- ChatThreadsComponent 和
- ChatWindowComponent

代码如下：

```
code/redux/redux-chat/src/app/chat-page/chat-page.component.ts

import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'chat-page',
  templateUrl: './chat-page.component.html',
  styleUrls: ['./chat-page.component.css']
})
export class ChatPageComponent implements OnInit {
  constructor() { }

  ngOnInit() { }
}
```

以及模板：

```
code/redux/redux-chat/src/app/chat-page/chat-page.component.html

<div>
  <chat-nav-bar></chat-nav-bar>
  <div class="container">
    <chat-threads></chat-threads>
    <chat-window></chat-window>
  </div>
</div>
```

对于此应用，我们使用一种称为容器组件的设计模式，这三个组件都是容器组件。让我们讨论一下这意味着什么。

## 容器组件与展示组件

如果数据分散在所有组件中，很难推理我们的应用。但是，我们的应用是动态的——它们需要用运行时数据填充，并且需要响应用户交互。

在管理这种紧张关系时出现的一种模式是展示组件与容器组件的概念。其理念如下：

- 1. 您希望尽量减少与外部数据源交互的组件数量。（例如 API、Redux Store、Cookie 等）
- 2. 因此，故意将数据访问放入“容器”组件中，并且
- 3. 要求纯粹的“功能性”展示组件的所有属性（输入和输出）都由容器组件管理。

这种设计的好处在于展示组件是可预测的。它们是可重用的，因为它们不对整体数据架构做出假设，只提出自身使用的要求。

但不仅如此，它们也是可预测的。给定相同的输入，它们始终返回相同的输出（例如以相同方式渲染）。

> 如果你仔细看，你会发现要求 Reducer 为纯函数的理念与要求展示组件为“纯组件”是相同的

如果我们的整个应用都由展示组件组成就太好了，但当然，现实世界中有杂乱、变化的数据。因此，我们试图将将现实世界数据适配的这种复杂性放入容器组件中。





如果你是高级程序员，你可能会发现 MVC 与容器/展示组件之间存在一种松散的类比。也就是说，展示组件是传入数据的一种“视图”。容器组件是一种“控制器”，它获取“模型”（应用其余部分的数据）并将其适配为展示组件。

话虽如此，如果你编程时间不长，请对这个类比持保留态度，因为 Angular 组件本身已经是视图和控制器。

在我们的应用中，容器组件将是与 store 交互的组件。这意味着我们的容器组件将是任何：

- 从 store 读取数据
- 订阅 store 的变化
- 向 store 分发动作

我们的三个主要组件是容器组件，而它们下面的任何内容都将是展示组件（即函数式 / 纯组件 / 不与 store 交互）。

让我们构建第一个容器组件，即导航栏。

## 构建 ChatNavBarComponent 组件

在导航栏中，我们将向用户显示未读消息计数。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_476_0.png)

尝试未读消息计数的最佳方法是使用“等待机器人”。如果你还没有尝试过，请尝试向“等待机器人”发送消息‘3’，然后切换到另一个窗口。“等待机器人”将等待 3 秒后再向你发送消息，你将看到未读消息计数器递增。

## 先来看看组件代码：

```
code/redux/redux-chat/src/app/chat-nav-bar/chat-nav-bar.component.ts

import { Component, Inject } from '@angular/core';
import { AppStore } from './../app.store';
import * as Redux from 'redux';
import {
  AppStore,
  getUnreadMessagesCount
} from './../app.reducer';

@Component({
  selector: 'chat-nav-bar',
  templateUrl: './chat-nav-bar.component.html',
  styleUrls: ['./chat-nav-bar.component.css']
})
export class ChatNavBarComponent {
  unreadMessagesCount: number;

  constructor(@Inject(AppStore) private store: Redux.Store<AppState>) {
    this.subscribe(() => this.updateState());
    this.updateState();
  }

  updateState() {
    this.unreadMessagesCount = getUnreadMessagesCount(this.store.getState());
  }
}
```

以及模板：

```
code/redux/redux-chat/src/app/chat-nav-bar/chat-nav-bar.component.html

<nav class="navbar navbar-default">
  <div class="container-fluid">
    <div class="navbar-header">
      <a class="navbar-brand" href="https://ng-book.com/2">
        <img src="assets/images/logos/ng-book-2-minibook.png"/>
        ng-book
      </a>
    </div>
    <p class="navbar-text navbar-right">
      <button class="btn btn-primary" type="button">
        Messages <span class="badge">{{ unreadMessagesCount }}</span>
      </button>
    </p>
  </div>
</nav>
```

我们的模板提供了渲染导航栏所需的 DOM 结构和 CSS（这些 CSS 类来自 CSS 框架 Bootstrap）。

我们在这个模板中显示的唯一变量是 unreadMessagesCount。

我们的 ChatNavBarComponent 将 unreadMessagesCount 作为实例变量。这个数字将被设置为所有线程中未读消息的总和。

请注意，在我们的构造函数中，我们做了三件事：

- 注入我们的 store
- 订阅 store 中的任何变化
- 调用 this.updateState()

我们在 subscribe 之后调用 this.updateState()，因为我们希望确保该组件使用最新数据进行初始化。只有在组件初始化后发生变化时，subscribe 才会被调用。

updateState() 是最有趣的函数 - 我们将 unreadMessagesCount 设置为函数 getUnreadMessagesCount 的值。getUnreadMessagesCount 是什么，它来自哪里？

getUnreadMessagesCount 是一个称为选择器的新概念。

### Redux 选择器

思考我们的 AppState，我们如何获取未读消息计数？比如这样：

```
// get the state
let state = this.store.getState();

// get the threads state
let threadsState = state.threads;

// get the entities from the threads
let threadsEntities = threadsState.entities;

// get all of the threads from state
let allThreads = Object.keys(threadsEntities)
	.map((threadId) => entities[threadId]);

// iterate over all threads and ...
let unreadCount = allThreads.reduce(
	(unreadCount: number, thread: Thread) => {
		// for each message in that thread
		thread.messages.forEach((message: Message) => {
			if (!message.isRead) {
				// if it's unread, increment unread count
				++unreadCount;
			}
		});
		return unreadCount;
	},
	0);
```

我们应该将此逻辑放在 ChatNavBarComponent 中吗？这种方法有两个问题：

- 这段代码深入我们的 AppState 内部。更好的方法是将此逻辑与状态本身的编写位置放在一起。
- 如果我们需要在应用的其他地方使用未读计数怎么办？我们如何共享此逻辑？

解决这些问题正是选择器背后的理念。

选择器是获取状态的一部分并返回值的函数。

让我们看看如何创建几个选择器。

### 线程选择器

让我们从一个简单的开始。假设我们有 AppState，并且想要获取 ThreadsState：

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts

export const getThreadsState = (state): ThreadsState => state.threads;
```

很简单，对吧？这里我们说，给定顶级 AppState，我们可以在 state.threads 中找到 ThreadsState。

假设我们想要获取当前线程。我们可以这样做：

```
const getCurrentThread = (state: AppState): Thread => {
  let currentThreadId = state.threads.currentThreadId;
  return state.threads.entities[currentThreadId];
}
```

对于这个小示例，这个选择器工作正常。但是，值得思考的是，随着应用的增长，我们如何使选择器可维护。如果我们可以使用选择器来查询其他选择器，那将很好。还能够指定一个具有多个选择器作为依赖的选择器，那也很好。

这就是 reselect 库提供的功能。使用 reselect，我们可以创建小型、专注的选择器，然后将它们组合成更大的功能。

让我们看看如何使用 reselect 的 createSelector 来获取当前线程。

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts

export const getThreadsEntities = createSelector(
  getThreadsState,
  ( state: ThreadsState ) => state.entities );
```

我们从编写 getThreadsEntities 开始。getThreadsEntities 使用 createSelector 并传递两个参数：

- getThreadsState，即我们上面定义的选择器，以及
- 一个回调函数，它将接收 #1 中选择器的值并返回我们想要选择的值。

这可能看起来调用 state.entities 有很多额外开销，但它为我们日后构建更可维护的选择器奠定了基础。让我们看看使用 createSelector 的 getCurrentThread：

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts

147 export const getCurrentThread = createSelector(
148 getThreadsEntities,
149 getThreadsState,
150 ( entities: ThreadsEntities, state: ThreadsState ) =>
151 entities[state.currentThreadId] );
```

请注意，这里我们引用了两个选择器作为依赖：getThreadsEntities 和 getThreadsState - 当这些选择器解析时，它们将成为回调函数的参数。然后我们可以将它们组合起来以返回所选线程。

### 未读消息计数选择器

现在我们了解了选择器的工作原理，让我们创建一个获取未读消息数量的选择器。如果你看上面我们第一次尝试未读消息的代码，可以看到每个变量都可以变成自己的选择器（getThreadsState、getThreadsEntities 等）。

这是一个获取所有线程的选择器：

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts

128 export const getAllThreads = createSelector(
129 getThreadsEntities,
130 ( entities: ThreadsEntities ) => Object.keys(entities)
131 .map((threadId) => entities[threadId]));
```

然后，给定所有线程，我们可以获取所有线程中未读消息的总和：



```
code/redux/redux-chat/src/app/thread/threads.reducer.ts
133 export const getThreadMessagesCount = createSelector(
134   getAllThreads,
135   (threads: Thread[]) => threads.reduce(
136     (unreadCount: number, thread: Thread) => {
137       thread.messages.forEach((message: Message) => {
138         if (!message.isRead) {
139           ++unreadCount;
140         }
141       });
142       return unreadCount;
143     },
144     0);
145 );
```

有了这个选择器后，我们可以使用它来获取 ChatNavBarComponent 中未读消息的数量（以及应用中可能需要它的任何其他位置）。

## 构建 ChatThreadsComponent

接下来让我们在 ChatThreadsComponent 中构建线程列表。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_482_0.png)

按时间排序的线程列表

## ChatThreadsComponent 控制器

在查看模板之前，让我们先看看我们的组件控制器 ChatThreadsComponent：

```
code/redux/redux-ux/src/app/chat-threads/chat-threads.component.ts

import {
  Component,
  OnInit,
  Inject
} from '@angular/core';
import { AppStore } from './../app.store';
import * as Redux from 'redux';
import {
  Thread
} from './../thread/thread.model';
import * as ThreadActions from './../thread/thread.actions';
import {
  AppState,
  getCurrentThread,
  getAllThreads
} from './../app.reducer';

@Component({
  selector: 'chat-threads',
  templateUrl: './chat-threads.component.html',
  styleUrls: ['./chat-threads.component.css']
})
export class ChatThreadsComponent {
  threads: Thread[];
  currentThreadId: string;
  constructor(@Inject(AppStore) private store: Redux.Store<AppState>) {
    store.subscribe(() => this.updateState());
    this.updateState();
  }
  updateState() {
    const state = this.store.getState();
    // Store the threads list
    this.threads = getAllThreads(state);
    // We want to mark the current thread as selected,
    // so we store the currentThreadId as a value
    this.currentThreadId = getCurrentThread(state).id;
  }
  handleThreadClicked(thread: Thread) {
    this.store.dispatch(ThreadActions.selectThread(thread));
  }
}
```

我们在这个组件上存储两个实例变量：

- threads - 线程列表
- currentThreadId - 用户正在参与的当前线程（对话）

在构造函数中，我们保留对 Redux store 的引用并订阅更新。当 store 发生变化时，我们调用 updateState()。updateState() 使我们的实例变量与 Redux store 保持同步。请注意，我们使用了两个选择器：

- getAllThreads 和
- getCurrentThread

它们分别保持相应的实例变量为最新状态。

我们添加的一个新想法是事件处理程序 handleThreadClicked。handleThreadClicked 将分发 selectThread 操作。这里的想法是，当点击某个线程时，我们会告诉 store 将此新线程设置为选定的线程，然后应用程序的其余部分也会相应更新。

## ChatThreadsComponent 模板

让我们来看看 ChatThreadsComponent 模板及其配置：

```
code/redux/redux-chat/src/app/chat-threads/chat-threads.component.html
1 <!-- conversations -->
2 <div class="row">
3   <div class="conversation-wrap">
4     <chat-thread
5       *ngFor="let thread of threads"
6       [thread]="thread"
7       [selected]="thread.id === currentThreadId"
8       (onThreadSelected)="handleThreadClicked($event)">
9     </chat-thread>
10   </div>
11 </div>
```

在我们的模板中，我们使用 ngFor 来遍历线程。我们使用一个名为 ChatThreadComponent 的新指令来渲染单个线程。

ChatThreadComponent 是一个 **展示型** 组件。我们 **无法** 在 ChatThreadComponent 中访问 store，无论是获取数据还是分发操作。相反，我们将通过 **输入** 将所需的一切传递给此组件，并通过 **输出** 处理任何交互。

接下来我们将查看 ChatThreadComponent 的实现，但首先看看这个模板中的输入和输出：

- 我们正在通过输入 [thread] 发送单个线程
- 在输入 [selected] 上，我们传递一个 *布尔值*，它指示此线程（thread.id）是否是“当前”线程（currentThreadId）
- 如果点击了线程，我们将发出输出事件 (onThreadSelected) - 发生这种情况时，我们将调用 handleThreadClicked()（它会向 store 分发一个线程选中事件）。

让我们深入了解 ChatThreadComponent。

## 单个 ChatThreadComponent

ChatThreadComponent 将用于在线程列表中显示 **单个线程**。请记住，ChatThreadComponent 是一个 *展示型组件* - 它不会操纵任何未直接传递给它的数据。

这里是组件控制器代码：

```
code/redux/redux-chat/src/app/chat-thread/chat-thread.component.ts

import {
  Component,
  OnInit,
  Input,
  Output,
  EventEmitter
} from '@angular/core';
import { Thread } from './../thread/thread.model';

@Component({
  selector: 'chat-thread',
  templateUrl: './chat-thread.component.html',
  styleUrls: ['./chat-thread.component.css']
})
export class ChatThreadComponent implements OnInit {
  @Input() thread: Thread;
  @Input() selected: boolean;
  @Output() onThreadSelected: EventEmitter<Thread>;

  constructor() {
    this.onThreadSelected = new EventEmitter<Thread>();
  }

  ngOnInit() { }

  clicked(event: any): void {
    this.onThreadSelected.emit(this.thread);
    event.preventDefault();
  }
}
```

这里主要需要关注的是 onThreadSelected EventEmitter。如果你不常使用 EventEmitter，其思想是它是观察者模式的一种实现。我们将其用作此组件的“输出通道”——当我们想要发送数据时，我们会调用 onThreadSelected.emit 并传递我们想要的任何数据。

在此示例中，我们希望将当前线程作为参数发送给 EventEmitter。当点击此元素时，我们将调用 onThreadSelected.emit(this.thread)，这将触发父组件（ChatThreadsComponent）中的回调。

这里是我们指定 thread 和 selected 的 @Input() 以及 onThreadSelected 的 @Output() 的地方。

## ChatThreadComponent 模板

这是我们的 @Component 装饰器和模板的代码：

```
code/redux/redux-chat/src/app/chat-thread/chat-thread.component.html
<div class="media conversation">
  <div class="pull-left">
    <img class="media-object avatar"
         src="{{thread.avatarSrc}}">
  </div>
  <div class="media-body">
    <h5 class="media-heading contact-name">{{thread.name}}
      <span *ngIf="selected">&bull;</span>
    </h5>
    <small class="message-preview">
      {{ thread_messages[thread_messages.length - 1].text }}
    </small>
  </div>
  <a (click)="clicked($event)" class="div-link">Select</a>
</div>
```

请注意，在我们的视图中有一些简单的绑定，例如 {{thread.avatarSrc}}、{{thread.name}}。在 message-preview 标签中，我们有以下内容：

```
{{ thread_messages[thread_messages.length - 1].text }}
```

这会获取线程中的最后一条消息并显示该消息的文本。其想法是显示该线程中最新消息的预览。

我们有一个 *ngIf，只有在这是选定的线程时才会显示 &bull; 符号。

最后，我们绑定到 (click) 事件以调用我们的 clicked() 处理程序。请注意，当我们调用 clicked 时，我们传递参数 $event。这是 Angular 提供的描述事件的特殊变量。我们在 clicked 处理程序中通过调用 event.preventDefault() 来使用它。这确保我们不会导航到不同的页面。

## 构建 ChatWindowComponent

ChatWindowComponent 是我们应用中最复杂的组件。让我们一次一部分地来看它：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_488_0.png)

聊天窗口

我们的 ChatWindowComponent 类有三个属性：currentThread（它保存一个 Thread，其中包含 Message[] 作为属性）、draftMessage 和 currentUser：

```
export class ChatWindowComponent {
  currentThread: Thread;
  draftMessage: { text: string };
  currentUser: User;
}
```

以下是每个属性的使用位置图：



![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_489_0.png)

## Chat Window Properties

在我们的构造函数中，将注入两个东西：

```
constructor(@Inject(AppStore) private store: Redux.Store<AppState>,
            private el: ElementRef) {
    store.subscribe(() => this.updateState());
    this.updateState();
    this.draftMessage = { text: '' };
}
```

第一个是我们的 Redux Store。第二个，el 是一个 ElementRef，我们可以用它来访问宿主 DOM 元素。当我们创建和接收新消息并滚动到聊天窗口底部时，会用到它。

在我们的构造函数中，我们订阅了 store，就像在其他容器组件中所做的那样。

接下来我们做的是设置一个默认的 draftMessage，其文本为空字符串。我们将使用 draftMessage 来跟踪用户输入消息时的输入框。

## ChatWindowComponent updateState()

当 store 发生变化时，我们将更新此组件的实例变量：

```
code/redux/redux-chat/src/app/chat-window/chat-window.component.ts

35  updateState() {
36    const state = this.store.getState();
37    this.currentThread = getCurrentThread(state);
38    this.currentUser = getCurrentUser(state);
39    this.scrollToBottom();
40  }
```

在这里，我们存储当前线程和当前用户。如果有新消息到来，我们也希望滚动到窗口底部。在这里调用 scrollToBottom 稍微有点粗糙，但这是一种简单的方法，可以确保用户在每次有新消息（或切换到新线程）时不需要手动滚动。

## ChatWindowComponent scrollToBottom()

要滚动到聊天窗口底部，我们将使用在构造函数中保存的 ElementRef el。要使此元素滚动，我们将设置宿主元素的 scrollTop 属性：

```
code/redux/redux-chat/src/app/chat-window/chat-window.component.ts

42  scrollToBottom(): void {
43    const scrollPane: any = this.el
44      .nativeElement.querySelector('.msg-container-base');
45    if (scrollPane) {
46      setTimeout(() => scrollPane.scrollTop = scrollPane.scrollHeight);
47    }
48  }
```

## Why do we have the setTimeout？

如果在收到新消息时立即调用 `scrollToBottom`，则会在新消息渲染之前滚动到底部。通过使用 `setTimeout`，我们告诉 JavaScript 在当前执行队列完成后再运行此函数。这发生在组件渲染之后，因此它能实现我们想要的效果。

## ChatWindowComponent sendMessage

当我们想要发送新消息时，将通过获取以下内容来实现：

- The current thread
- 当前线程
- The current user
- 当前用户
- The draft message text
- 草稿消息文本

然后在 store 上分发一个新的 addMessage 操作。代码如下所示：

```
code/redux/redux-chat/src/app/chat-window/chat-window.component.ts

50 sendMessage(): void {
51   this.store.dispatch(ThreadActions.addMessage(
52     this.currentThread,
53     {
54       author: this.currentUser,
55       isRead: true,
56       text: this.draftMessage.text
57     }
58   ));
59   this.draftMessage = { text: '' };
60 }
```

上面的 sendMessage 函数获取 draftMessage，并使用我们的组件属性设置作者和线程。我们发送的每条消息都已经“已读”（我们写了它），因此我们将其标记为已读。

分发消息后，我们创建一个新的 Message 并将该新 Message 设置为 this.draftMessage。这将清除输入框，并且通过创建新对象，我们确保不会更改发送到 store 的消息。

## ChatWindowComponent onEnter

在我们的视图中，我们希望在两种场景下发送消息

- 1. the user hits the "Send" button or
- 1. 用户点击“Send”按钮，或
- 2. the user hits the Enter (or Return) key.
- 2. 用户按下 Enter（或 Return）键。

让我们定义一个函数来处理这两个事件：

```
code/redux/redux-chat/src/app/chat-window/chat-window.component.ts

onEnter(event: any): void {
  this.sendMessage();
  event.preventDefault();
}
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_492_0.png)

我们将此 onEnter 事件处理程序作为与 sendMessage 分开的函数，因为 onEnter 会接受一个参数，然后调用 event.preventDefault()。这样，我们可以在响应浏览器事件以外的场景中调用 sendMessage。在此示例中，我们实际上并未在其他任何情况下调用 sendMessage，但我认为将事件处理程序与“执行工作”的函数分开是很好的。

也就是说，一个 sendMessage 函数如果同时 1. 要求传入事件，以及 2. 处理该事件，感觉可能是在处理过多的职责。

现在我们已经处理了控制器代码，让我们来看看模板

## ChatWindowComponent 模板

我们通过打开面板标签来开始模板，并在标题中显示聊天名称：

```
<div class="chat-window-container">
  <div class="chat-window">
    <div class="panel panel-default">
      <div class="panel-heading top-bar">
        <div class="panel-title-container">
          <h3 class="panel-title">
            <span class="glyphicon glyphicon-comment"></span>
            Chat - {{currentThread.name}}
          </h3>
        </div>
        <div class="panel-buttons-container" >
          <!-- you could put minimize or close buttons here -->
        </div>
      </div>
      <div class="panel-body msg-container-base">
        <chat-message
          *ngFor="let message of currentThread.messages"
          [message]="message">
        </chat-message>
      </div>
      <div class="panel-footer">
        <div class="input-group">
          <input type="text"
                 class="chat-input"
                 placeholder="Write your message here..."
                 (keydown.enter)="onEnter($event)"
                 [(ngModel)]="draftMessage.text" />
          <span class="input-group-btn">
            <button class="btn btn-chat"
                    (click)="onEnter($event)">
              Send</button>
          </span>
        </div>
      </div>
    </div>
  </div>
</div>
```

接下来我们显示消息列表。这里我们使用 ngFor 遍历消息列表。我们将在片刻后描述单个 chat-message 组件。

```
code/redux/redux-chat/src/app/chat-window/chat-window.component.html

<div class="panel-body msg-container-base">
    <chat-message
        *ngFor="let message of currentThread.messages"
        [message]="message">
    </chat-message>
</div>
```

最后我们有消息输入框和闭合标签：

```
code/redux/redux-chat/src/app/chat-window/chat-window.component.html

<div class="panel-footer">
    <div class="input-group">
        <input type="text"
            class="chat-input"
            placeholder="Write your message here..."
            (keydown.enter)="onEnter($event)"
            [(ngModel)]="draftMessage.text" />
        <span class="input-group-btn">
            <button class="btn btn-chat"
                (click)="onEnter($event)">
                Send</button>
        </span>
    </div>
</div>
</div>
</div>
```

消息输入框是此视图中最有趣的部分，所以让我们来谈谈两个有趣的属性：1. (keydown.enter) 和 2. [(ngModel)]。

### Handling keystrokes

Angular 提供了一种简单的方法来处理键盘操作：我们将事件绑定到元素上。在此示例中，我们绑定到 keydown.enter，这表示如果按下“Enter”，则调用表达式中的函数，在此示例中为 onEnter($event)。

```
code/redux/redux-chat/src/app/chat-window/chat-window.component.html

27 <input type="text"
28 class="chat-input"
29 placeholder="Write your message here..."
30 (keydown.enter)="onEnter($event)"
31 [(ngModel)]="draftMessage.text" />
```

### Using ngModel

如前所述，我们通常不使用双向数据绑定作为数据架构的核心（就像我们在 Angular 1 中可能做的那样）。当我们使用严格为单向数据流的 Redux 时，这一点尤其正确。

但是，组件与其视图之间拥有双向绑定可能非常有用。只要副作用保持在组件内部，这将是一种非常方便的方法，用于保持组件属性与视图同步。

在此示例中，我们在输入标签的值和 draftMessage.text 之间建立双向绑定。也就是说，如果我们在输入标签中输入内容，draftMessage.text 将自动设置为该输入的值。同样，如果我们在代码中更新 draftMessage.text，则输入标签中的值会在视图中发生变化。

### Clicking “Send”

在我们的“Send”按钮上，我们将 (click) 属性绑定到组件的 onEnter 函数：

```
code/redux/redux-chat/src/app/chat-window/chat-window.component.html

33 <button class="btn-chat"
34 (click)="onEnter($event)"
35 >Send</button>
```

我们使用相同的 onEnter 函数来处理按钮和按下 Enter 键这两种情况下应发送草稿消息的事件。





## 聊天消息组件

我们不打算在这个组件中放置每条消息的渲染代码，而是将创建另一个展示组件 ChatMessageComponent。

> 提示：如果你正在使用 ngFor，这通常是一个信号，表明你应该创建一个新组件。

每条 Message 都由 ChatMessageComponent 渲染。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_496_0.png)

### 聊天消息组件

这个组件相对简单。这里的主要逻辑是根据消息是否由当前用户编写来渲染略有不同的视图。如果 Message 不是由当前用户编写的，则我们将该消息视为传入消息。

### 设置传入状态

请记住，每个 ChatMessageComponent 都属于一个 Message。因此，在 ngOnInit 中，我们将根据该 Message 是否由当前用户编写来设置 incoming：

```
import {
  Component,
  OnInit,
  } from '@angular/core';
import { Message } from './../message/message.model';

@Component({
  selector: 'chat-message',
  templateUrl: './chat-message.component.html',
  styleUrls: ['./chat-message.component.css']
})
export class ChatMessageComponent implements OnInit {
  @Input() message: Message;
  incoming: boolean;

  ngOnInit(): void {
    this.incoming = this.message.author.isClient;
  }
}
```

### 聊天消息组件模板

在我们的模板中有两个有趣的想法：

- 1. FromNowPipe
- 2. [ngClass]

首先，代码如下：

```
code/redux/redux-chat/src/app/chat-message/chat-message.component.html
<div class="msg-container" [ngClass]="{'base-sent': incoming, 'base-receive': incoming}">
  <div class="avatar" *ngIf="incoming">
    <img src="{{message.author.avatarSrc}}">
  </div>
  <div class="messages" [ngClass]="{'msg-sent': incoming, 'msg-receive': incoming}">
    <p>{{message.text}}</p>
    <p class="time">{{message.sender}} • {{message.sentAt | fromNow}}</p>
  </div>
  <div class="avatar" *ngIf="incoming">
    <img src="{{message.author.avatarSrc}}">
  </div>
</div>
```

FromNowPipe 是一个管道，它将我们的消息发送时间转换为人类可读的“x 秒前”消息。你可以看到我们通过以下方式使用它：{{message.sentAt | fromNow}}

> FromNowPipe 使用了出色的 moment.js 库。你可以在 code/redux/redux-chat/src/app/pipes/from.now.pipe.ts 中阅读 FromNowPipe 的源代码。

我们在该视图中也大量使用 ngClass。其思想是，当我们说：

```
[ngClass]="{'msg-sent': incoming, 'msg-receive': incoming}"
```

我们要求 Angular 在 incoming 为真时应用 msg-receive 类（如果 incoming 为假，则应用 msg-sent）。

通过使用 incoming 属性，我们可以以不同的方式显示传入和传出消息。

129 http://momentjs.com/

## 摘要

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_499_0.png)

### 已完成的聊天应用程序

如果你查看 code/redux-chat/src/app/data/chat-example-data.ts，你会发现我们为你编写了一些可以聊天的机器人。查看代码，尝试编写几个自己的机器人！

# 高级组件

在本书中，我们学习了如何使用 Angular 的内置指令以及如何创建自己的组件。在本章中，我们将深入探讨可用于创建组件的高级功能。

在本章中，我们将学习以下概念：

- 带封装的组件样式
- 修改宿主 DOM 元素
- 使用内容投影修改模板
- 访问邻近指令
- 使用生命周期钩子
- 检测变化

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_500_0.png)

## 如何使用本章

本章对高级 Angular API 进行了概述。假设读者熟悉创建组件、使用内置指令和组织组件文件的基础知识。

由于这是中级/高级章节，假设读者能够补充一些基础知识（例如导入依赖项）。

本章附带可运行的代码，位于 advanced-components 文件夹中。如果你在任何时候感到缺乏上下文，请查看本章的示例代码。

要运行本章中的演示，请进入项目文件夹并运行：

```
npm install
npm start
```

然后在浏览器中打开 http://localhost:4200

## 样式

Angular 提供了一种指定组件特定样式的机制。CSS 代表 *层叠样式表*，但有时我们 **不希望** 层叠。相反，我们希望为组件提供不会泄漏到页面其余部分的样式。

Angular 提供了两个属性，允许我们为组件定义 CSS 类。

要定义组件的样式，我们使用 View 属性 `styles` 来定义内联样式，或使用 `styleUrls` 来使用外部 CSS 文件。我们也可以直接在 `Component` 装饰器上声明这些属性。

让我们编写一个使用内联样式的组件：

```
code/advanced-components/src/app/styling/inline-style/inline-style.component.ts

import { Component } from '@angular/core';

@Component({
  selector: 'app-inline-style',
  styles: [
    `
    .highlight {
      border: 2px solid red;
      background-color: yellow;
      text-align: center;
      margin-bottom: 20px;
    }
    `,
  ],
  template: `
    <h4 class="ui horizontal divider header">
      Inline style example
    </h4>
    <div class="highlight">
      This uses component <code>styles</code>
      property
    </div>
  `,
})
export class InlineStyleComponent {
}
```

在此示例中，我们通过将 .highlight 类声明为 styles 参数数组中的一项来定义要使用的样式。

接着在模板中，我们使用 `<div class="highlight">` 在 div 上引用该类。

结果正是我们所期望的 - 一个带有红色边框和黄色背景的 div：

### 内联样式示例

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_502_0.png)

### 使用样式的组件示例

声明 CSS 类的另一种方法是使用 styleUrls 属性。这允许我们在外部文件中声明 CSS，并仅从组件中引用它们。

让我们编写另一个使用此方法的组件，但首先让我们创建一个名为 external.css 的文件，包含以下类：

```
code/advanced-components/src/app/styling/external-style/external-style.component.css
.highlight {
  border: 2px dotted red;
  text-align: center;
  margin-bottom: 20px;
}
```

然后我们可以编写引用它的代码：

```
code/advanced-components/src/app/styling/external-style/external-style.component.ts
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-external-style',
  styleUrls: ['../external-style.component.css'],
  template: `
    <h4 class="ui horizontal divider header">
      External style example
    </h4>
    <div class="highlight">
      This uses component <code>styleUrls</code>
      property
    </div>
  `,
})
export class ExternalStyleComponent {
}
```

当我们加载页面时，会看到带有虚线边框的 div：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_503_0.png)

### 视图（样式）封装

此示例中一个有趣的地方是，两个组件都定义了名为 `highlight` 的类，但具有不同的属性，而一个组件的属性并未泄漏到另一个组件中。

这是因为 Angular 样式默认**由组件上下文封装**。如果我们检查页面并展开 `<head>`，会注意到 Angular 注入了带有我们样式的 `<style>` 标签：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_504_0.png)

### 注入的样式

你还会注意到 CSS 类已使用 _ngcontent-hve-2 进行作用域限定：

```
.highlight[_ngcontent-hve-2] {
  border: 2px solid red;
  background-color: yellow;
  text-align: center;
  margin-bottom: 20px;
}
```

如果我们检查 `<div>` 的渲染方式，会发现已添加了 _ngcontent-hve-2：



![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_505_0.png)

Injected style

The same thing happens for our external style:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_506_0.png)

External style

and:

## External style

Angular allows us to change this behavior, by using the encapsulation property. This property can have the following values, defined by the ViewEncapsulation enum:

- Emulated - this is the default option and it will encapsulate the styles using the technique we just explained above
- Native - with this option, Angular will use the Shadow DOM (more on this below)
- None - with this option set, Angular won't encapsulate the styles at all, allowing them to leak to other elements on the page

## Shadow DOM Encapsulation

You might be wondering: what is the point of using the Shadow DOM? By using the Shadow DOM the component uses a unique DOM tree that is hidden from the other elements on the page. This allows styles defined within that element to be invisible to the rest of the page.

> For a deep dive into Shadow DOM, please check this guide by Eric Bidelman^130^.

130 http://www.html5rocks.com/en/tutorials/webcomponents/shadowdom/

Let’s create another component that uses the Native encapsulation (Shadow DOM) to understand how this works:

```
import {
  Component,
  ViewEncapsulation
} from '@angular/core';

@Component({
  selector: 'app-native-encapsulation',
  styles: [
    highlight: {
      text-align: center;
      border: 2px solid black;
      border-radius: 5px;
      margin-bottom: 20px;
    },
  ],
  template: `
    <h4 class="ui horizontal divider header">
      Native encapsulation example
    </h4>
    <div class="highlight">
      This component uses <code>ViewEncapsulation.Native</code>
      </div>
    `,
  encapsulation: ViewEncapsulation.Native
})
export class NativeEncapsulationComponent {
}
```

In this case, if we inspect the source code, we'll see:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_509_0.png)

Native encapsulation

Everything inside the #shadow-root element has been encapsulated and isolated from the rest of the page.

## No Encapsulation

Finally, if we create a component that specifies ViewEncapsulation.None, no style encapsulation will be added:

## code/advanced-components/src/app/styling/no-encapsulation/no-encapsulation.component.ts

```
import {
  Component,
  ViewEncapsulation
} from '@angular/core';

@Component({
  selector: 'app-no-encapsulation',
  styles: [
    highlight: {
      border: 2px dashed red;
      text-align: center;
      margin-bottom: 20px;
    }
  ],
  template: `
    <h4 class="ui horizontal divider header">
      No encapsulation example
    </h4>

    <div class="highlight">
      This component uses <code>ViewEncapsulation.None</code>
    </div>
  `,
  encapsulation: ViewEncapsulation.None
})
export class NoEncapsulationComponent {
}
```

When we inspect the element:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_511_0.png)

## No encapsulation

We can see that nothing was injected on the HTML. Also on the header we can find that the `<style>` tag was also injected exactly like we defined on the styles parameter:

```
.highlight {
  border: 2px dashed red;
  text-align: center;
  margin-bottom: 20px;
}
```

One side-effect of using ViewEncapsulation.None is that, since we don't have any encapsulation, this style "leaks" into other components. If we check the picture above, the ViewEncapsulation.Native component style was affected by this new component's style. But sometimes this can be exactly what you want.

You can comment out the `<app-no-encapsulation></app-no-encapsulation>` code on the StyleSampleApp template to see the difference.

## Creating a Popup - Referencing and Modifying Host Elements

The `host element` is the element to which the directive or component is bound. Sometimes we have a component that needs to attach markup or behavior to its host element.

In this example, we're going to create a `Popup` directive that will attach behavior to its host element which will display a message when clicked.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_512_0.png)

## Components vs. Directives - What's the difference?

Components and directives are closely related, but they are slightly different.

You may have heard that “components are directives with a view”. This isn’t exactly true. Components come with functionality that makes it easy to add views, but directives can have views too. In fact, **components are implemented with directives**.

One great example of a directive that renders a conditional view is `NgIf`.

But we can attach behaviors to an element **without a template** by using a `directive`.

Think of it this way: Components are Directives and Components always have a view. Directives may or may not have a view.

If you choose to render a view (a template) in your Directive, you can have more control over how that template is rendered. We’ll talk more about how to use that control later in this chapter.

## Popup Structure

Now let's write our first directive. We want this directive to show an alert when we click a DOM element that includes the attribute popup. The message displayed will be identified by the element's message attribute.

Here's what we want it to look like:

```
<element popup message="Some message"></element>
```

In order to make this directive work, there are a couple of things we need to do:

- receive the message attribute from the host
- be notified when the host element is clicked

Let's start coding our directive:

```
@Directive({
  selector: '[popup]',
  })

export class PopupDirective {
  constructor() {
    console.log('Directive bound');
  }
}
```

We use the Directive decorator and set the selector option to [popup]. This will make this directive bind to any elements that define the popup attribute.

Now let's create an app that has an element that has the popup attribute:

code/advanced-components/src/app/host/popup-demo/steps/host-1.ts

```
@Component({
  selector: 'app-popup-demo',
  template: `
  <div class="ui message" popup>
    <div class="header">
  Learning Directives
  </div>

  <p>
    This should use our Popup directive
  </p>
  </div>
  `,
})
export class PopupDemoComponent1 {
}
```

When we run this application, we expect the message `Directive bound` to be logged on the console, indicating we have successfully bound to the first `<div>` in our template:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_515_0.png)

Binding to host element

## Using ElementRef

If we want to learn more about the host element a directive is bound to, we can use the built-in ElementRef class.

This class holds the information about a given Angular element, including the native DOM element using the nativeElement property.

In order to see the elements our directive is binding to, we can change our directive constructor to receive the ElementRef and log it to the console:

code/advanced-components/src/app/host/popup-demo/steps/host-2.ts

```
import { Component, Directive, ElementRef } from '@angular/core';

@Directive({
  selector: '[popup]'
})
export class PopupDirective {
  constructor(_elementRef: ElementRef) {
    console.log(_elementRef);
  }
}
```

We can also add a second element to the page that uses our directive, so we can see two different ElementRefs logged to the console:

code/advanced-components/src/app/host/popup-demo/steps/host-2.ts

```
@Component({
  selector: 'app-popup-demo',
  template: `
  <div class="ui message" popup>
    <div class="header">
  Learning Directives
  </div>

  <p>
    This should use our Popup directive
  </p>
  </div>

  <i class="alarm icon" popup></i>
  `,
})
export class PopupDemoComponent2 {
}
```

When we run our app now, we can see two different ElementRefs: one with div.ui.message and the other with i.alarm.icon. This means that the directive was successfully bound to two different host elements:



ElementRefs

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_517_0.png)

## 绑定到宿主元素

接下来，我们的目标是在点击宿主元素时执行某些操作。

我们之前学过，在 Angular 中绑定元素事件的方式是使用 (event) 语法。

为了绑定宿主元素的事件，我们会做类似的事情，但语法不同。为了将指令绑定到宿主的点击事件，我们将使用 HostListener 装饰器。

HostListener 装饰器允许指令监听其宿主元素上的事件。

我们将通过使用 @HostListener() 装饰器来装饰组件上的一个函数来实现这一点。

我们还希望宿主元素定义点击元素时会弹出什么消息，使用 message 属性。

首先，让我们向指令添加一个 @Input 属性。我们将通过导入 Input 并将 @Input 装饰器与我们要用于此输入的属性一起使用来实现这一点：

```
import { Component, Input } from '@angular/core';
...
class Popup {
  @Input() message: String;
  ...
}
```

我们的意思是，我们有一个名为 message 的属性，并期望接收同名的输入。

然后，让我们添加 @HostListener 装饰器。我们将通过在希望在宿主被点击时调用的函数上添加 @HostListener('click') 来实现这一点：

```
code/advanced-components/src/app/host-popup-demo/steps/host-3.ts

import { HostListener } from '@angular/core';

@Directive({
  selector: '[popup]'
})
export class PopupDirective {
  @Input() message: String;

  constructor(_elementRef: ElementRef) {
    console.log(_elementRef);
  }

  @HostListener('click') displayMessage(): void {
    alert(this.message);
  }
}
```

然后，当宿主元素被点击时，我们将调用指令的 displayMessage 方法，该方法将显示宿主元素定义的消息。

最后，我们需要稍微修改一下应用模板，为每个元素添加我们想要显示的消息：

```
code/advanced-components/src/app/host/popup-demo/steps/host-3.ts

32 @Component({
33   selector: 'app-popup-demo',
34   template: `
35   <div class="ui message" popup
36   message="Clicked the message">
37   <div class="header">
38   Learning Directives
39   </div>
40   <p>
41   This should use our Popup directive
42   </p>
43   </div>
44   <i class="alarm icon" popup
45   message="Clicked the alarm icon"></i>
46   `
47 })
48 export class PopupDemoComponent3 {
49 }
```

请注意，我们两次使用了 popup 指令，并且每次使用时都传递不同的消息。这意味着当我们运行应用时，我们可以点击消息或闹钟图标，并会看到不同的消息：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_520_0.png)

Popup 1

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_520_1.png)

Popup 2

## 使用 *exportAs* 添加按钮

现在假设我们有一个新需求：我们希望通过点击按钮手动触发警报。我们如何从宿主元素**外部**触发弹出消息？

为了实现这一点，我们需要在模板的其他地方使指令可用。如前几章所讨论的，引用组件的方式是使用模板引用变量。我们可以以同样的方式引用指令。

为了让模板获得对指令的引用，我们使用 exportAs 属性。这将允许宿主元素（或宿主元素的子元素）定义一个模板变量，该变量使用 #var="exportName" 语法引用指令。

让我们向我们的指令添加 exportAs 属性：

```
code/advanced-components/src/app/host-popup-demo/steps/host-4.ts

17 @Directive({
18   selector: '[popup]',
19   exportAs: 'popup',
20 })
21 export class PopupDirective {
22   @Input() message: String;

23   constructor(_elementRef: ElementRef) {
24     console.log(_elementRef);
25   }

26   @HostListener('click') displayMessage(): void {
27     alert(this.message);
28   }
29 }
```

现在我们需要更改两个元素以导出模板引用：

```
code/advanced-components/src/app/host/popup-demo/steps/host-4.ts

35 <template>
36   <div class="ui message" popup #popup1="popup">
37     <div class="header">
38       Learning Directives
39     </div>
40

41     <p>
42       This should use our Popup directive
43     </p>
44   </div>
45

46   <i class="alarm icon" popup #popup2="popup"
47     message="Clicked the alarm icon"></i>
```

请注意，我们为 div.message 使用了模板变量 #popup1，为图标使用了 #popup2。

现在让我们添加两个按钮，一个用于触发每个弹出窗口：

```
code/advanced-components/src/app/host/popup-demo/steps/host-4.ts

49 <div style="margin-top: 20px;">
50   <button (click)="popup1.displayMessage()" class="ui button">
51     Display popup for message element
52   </button>
53
54   <button (click)="popup2.displayMessage()" class="ui button">
55     Display popup for alarm icon
56   </button>
57 </div>
```

现在重新加载页面并点击每个按钮，每条消息都将按预期出现。

## 使用内容投影创建消息窗格

有时在创建组件时，我们希望将内部标记作为参数传递给组件。这种技术称为内容投影。其理念是它允许我们指定一段标记，该标记将被扩展到更大的模板中。

> Angular 1 翻阅字典并将此称为 transclusion。

让我们创建一个新指令，它将呈现一个样式精美的消息，如下所示：

Learning Directives
This should use our Popup directive

Popup 1

我们的目标是编写如下标记：

```
<div message header="My Message">
This is the content of the message
</div>
```

它将呈现为更复杂的 HTML，如下所示：

```
<div class="ui message">
  <div class="header">
    My Message
  </div>
  <div>
    <p>
      This is the content of the message
    </p>
  </div>
</div>
```

这里有两个挑战：我们需要更改宿主元素 <div> 以添加 ui 和 message CSS 类，并且我们需要将 <div> 的内容添加到标记中的特定位置。

### 更改宿主的 CSS

要向宿主元素添加属性，我们使用一个新装饰器，类似于在宿主上监听事件时：HostBinding 装饰器。但现在，我们不再指定要监听的事件名称，而是定义要“绑定”的属性名称。在此组件中，它是这样的：

```
@HostBinding('attr.class') cssClass = 'ui message';
```

此装饰器告诉 Angular，我们希望 cssClass 的值与宿主的 class 属性保持同步。

### 使用 ng-content

我们的下一个挑战是将原始宿主元素的子元素包含在视图的特定部分。为此，我们使用 ng-content 指令。

由于此指令需要一个模板，让我们改用组件并编写以下代码：

```
/* tslint:disable:component-selector */
import {
  Component,
  OnInit,
  Input,
  HostBinding
} from '@angular/core';

@Component({
  selector: '[app-message]',
  template: `
    <div class="header">
      {{ header }}
    </div>
    <p>
      <ng-content></ng-content>
    </p>
  `
})
export class MessageComponent implements OnInit {
  @Input() header: string;
  @HostBinding('attr.class') cssClass = 'ui message';

  ngOnInit(): void {
    console.log('header', this.header);
  }
}
```

几个要点：

- 我们使用 @Input 装饰器来指示我们希望接收在宿主元素上设置的 header 属性
- 我们使用组件的 host 属性将宿主元素的 class 属性设置为 ui message
- 我们使用 <ng-content></ng-content> 将宿主元素的子元素投影到模板的特定位置

当我们在浏览器中打开应用并检查消息 div 时，我们看到它完全按照我们计划的方式工作：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_526_0.png)

投影的内容

## 查询邻近指令 - 编写选项卡

能够创建完全封装其自身行为的组件是很棒的。

但是，随着组件功能的增长，将其拆分为几个协同工作的较小组件可能更有意义。

协同工作的组件的一个绝佳示例是带有多个选项卡的选项卡窗格。选项卡面板或选项卡组（通常称为 tabset）由多个选项卡组成。在此场景中，我们有一个父组件（选项卡组）和多个子组件



（标签页）。标签组和标签页分开使用都没有意义，但将所有逻辑都放在一个组件中很麻烦。所以在这个示例中，我们将介绍如何创建能够协同工作的独立组件。

让我们开始编写这些组件，以便能够使用以下标记：

```
<tabset>
  <tab title="Tab 1">Tab 1</tab>
  <tab title="Tab 2">Tab 2</tab>
  ...
</tabset>
```

我们将使用 Semantic UI Tab 样式来渲染标签页。

33)http://semantic-ui.com/modules/tab.html#examples

## ContentTabComponent

让我们先编写 ContentTabComponent

code/advanced-components/src/app/tabs/content-tabs-demo/content-tab.component.ts

```
import {
  Component,
  OnInit,
  Input
} from '@angular/core';

@Component({
  selector: 'tab',
  templateUrl: './content-tab.component.html'
})

export class ContentTabComponent implements OnInit {
  @Input() title: string;
  active = false;
  name: string;

  constructor() { }

  ngOnInit() { }
}
```

和模板：

code/advanced-components/src/app/tabs/content-tabs-demo/content-tab.component.html

```
<div class="ui bottom attached tab segment"
  [class.active]="active">

  <ng-content></ng-content>

</div>
```

这里没有太多新概念。我们正在声明一个将使用 ContentTabComponent 选择器的组件，并且它将允许设置标题输入。

然后我们渲染一个 `<div>`，并使用在上一节中学习的内容投影概念，将 `<tab>` 指令的内容内联到 div 中。

接下来我们在组件上声明 3 个属性：`title`、`active` 和 `name`。需要注意的是，我们为 `title` 属性添加了 `@Input('title')` 装饰器。这个装饰器是一种要求 Angular 自动将 `input title` 的值绑定到 `property title` 的方式。

## ContentTabsetComponent Component

现在让我们继续介绍将用于包装标签页的 ContentTabsetComponent 组件：

code/advanced-components/src/app/tabs/content-tabs-demo/content-tabset.component.ts

```
import {
  Component,
  AfterContentInit,
  QueryList,
  ContentChildren
} from '@angular/core';

import { ContentTabComponent } from './content-tab.component';

@Component({
  selector: '.tabset',
  templateUrl: './content-tabset.component.html'
})

export class ContentTabsetComponent implements AfterContentInit {
  @ContentChildren(ContentTabComponent) tabs: QueryList<ContentTabComponent>;
  ngAfterContentInit(): void {
    this.tabs.toArray()[0].active = true;
  }

  setActive(tab: ContentTabComponent): void {
    this.tabs.toArray().forEach((t) => t.active = false);
    tab.active = true;
  }

  constructor() { }
}
```

和模板：

```
<div class="ui top attached tabular menu">
    <a *ngFor="let tab of tabs"
        class="item"
        [class.active]="tab.active"
        (click)="setActive(tab)">
        {{ tab.title }}
    </a>
</div>
<ng-content></ng-content>
```

让我们分解一下实现，以便了解它引入的新概念。

### ContentTabsetComponent @Component 装饰器

@Component 部分没有太多新想法。我们将 <tabs> 用作选择器。

模板本身使用 ngFor 遍历标签页，如果标签的 active 标志设置为 true，它将向渲染标签的 <a> 元素添加 active CSS 类。

我们还指定在初始 div 之后、即 ng-content 所在位置渲染标签页本身。

### ContentTabsetComponent 类

现在让我们将注意力转向 ContentTabsetComponent 类。这里看到的第一个新想法是，ContentTabsetComponent 类实现了 AfterContentInit。这个生命周期钩子会告诉 Angular，一旦子指令的内容被初始化，就调用我们类的一个方法（ngAfterContentInit）。

### ContentTabsetComponent ContentChildren 和 QueryList

接下来我们要做的是声明 tabs 属性，它将保存我们在 ContentTabsetComponent 内部声明的每个 ContentTabsetComponent 组件。请注意，我们没有将此列表声明为 ContentTabsetComponents 的数组，而是使用 QueryList 类，并传递泛型 ContentTabsetComponent。这是为什么呢？

QueryList 是 Angular 提供的一个类，当我们将 QueryList 与 ContentChildren 一起使用时，Angular 会用与查询匹配的组件填充它，并在应用程序状态发生变化时保持项目更新。

但是，QueryList 需要 ContentChildren 来填充它，所以让我们现在来看看它。

在 tabs 实例变量上，我们添加 @ContentChildren(Tab) 装饰器。这个装饰器会告诉 Angular 将所有直接子指令（ContentTabsetComponent 类型）注入到 tabs 参数中。然后我们将其分配给组件的 tabs 属性。这样一来，我们现在可以访问所有子 ContentTabsetComponent 组件了。

### 初始化 ContentTabsetComponent

当此组件初始化时，我们希望使第一个标签页处于活动状态。为此，我们使用 ngAfterContentInit 函数（由 AfterContentInit 钩子描述）。请注意，我们使用 this.tabs.toArray() 将 Angular 的 QueryList 转换为原生 TypeScript 数组。

### ContentTabsetComponent setActive

最后我们定义一个 setActive 方法。当我们在模板中点击一个标签页时会使用此方法，例如使用 (click)="setActive(tab)"。该函数会遍历所有标签页，将它们的 active 属性设置为 false。然后我们将点击的标签页设置为活动状态。

## 使用 ContentTabsetComponent

现在下一步是编写使用我们创建的两个组件的应用程序组件。以下是编写组件的方法：

code/advanced-components/src/app/tabs/content-tabs-demo/content-tabs-demo.component.ts

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-content-tabs-demo',
  templateUrl: './content-tabs-demo.component.html'
})
export class ContentTabsDemoComponent implements OnInit {
  tabs: any;

  constructor() { }

  ngOnInit() {
    this.tabs = [
      { title: 'About', content: 'This is the About tab' },
      { title: 'Blog', content: 'This is our blog' },
      { title: 'Contact us', content: 'Contact us here' },
    ];
  }
}
```

和模板：

code/advanced-components/src/app/tabs/content-tabs-demo/content-tabs-demo.component.html

```
<tabset>
  <tab title="First tab">
    Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
    Quibusdam magni quia ut harum facilis, ullam deleniti porro
    diginissimos quasi at molestiae sapiente ratus, neque voluptatum
    ad consequuntur cupiditate nemo sunt.
  </tab>

  <tab
    *ngFor="let tab of tabs"
    [title]="tab.title">
    {{ tab.content }}
  </tab>
13 <tab>
14 </tabset>
```

我们声明使用 tabs-sample-app 作为组件的选择器，并使用 ContentTabsetComponent 和 ContentTabComponent 组件。

在模板中，我们先创建一个 ContentTabsetComponent，添加一个静态标签页（First tab），然后从组件控制器类的 tabs 属性添加几个标签页，以说明如何动态渲染标签页。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_532_0.png)

标签页应用程序

## 生命周期钩子

生命周期钩子是 Angular 允许你在指令或组件生命周期的每个步骤之前或之后添加代码的方式。

Angular 提供的钩子列表如下：

- OnInit
- OnDestroy
- DoCheck
- OnChanges
- AfterContentInit
- AfterContentChecked
- AfterViewInit
- AfterViewChecked

使用这些钩子都遵循类似的模式：

为了接收这些事件的通知，你

1. 声明你的指令或组件类实现该接口，然后
2. 声明钩子的 ng 方法（例如 ngOnInit）

每个方法名都是 ng 加上钩子的名称。例如，对于 OnInit 我们声明方法 ngOnInit，对于 AfterContentInit 我们声明 ngAfterContentInit，以此类推。

当 Angular 知道组件实现了这些函数时，它会在适当的时候调用它们。

让我们逐个查看每个钩子以及何时使用每个钩子。

实际上，类并不强制实现接口，你可以只创建钩子的方法。但这被认为是良好实践，并带来强类型和编辑器工具等好处。

32https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html

## OnInit 和 OnDestroy

当你的指令属性已初始化且任何子指令属性尚未初始化之前，会调用 OnInit 钩子。





同样，当指令实例被销毁时，会调用 OnDestroy 钩子。这通常用于在每次销毁指令时执行一些清理工作。为了说明这一点，让我们编写一个同时实现 OnInit 和 OnDestroy 的组件：

`code/advanced-components/src/app/lifecycle/on-init/on-init.component.ts`

```typescript
import {
  Component,
  OnInit,
  OnDestroy
} from '@angular/core';

@Component({
  selector: 'app-on-init',
  template: `
    <div class="ui label">
      <i class="cubes icon"></i> Init/Destroy
    </div>
  `
})
export class OnInitComponent implements OnInit, OnDestroy {
  constructor() { }

  ngOnInit(): void {
    console.log('On init');
  }

  ngOnDestroy(): void {
    console.log('On destroy');
  }
}
```

对于此组件，我们只是在调用钩子时将 On init 和 On destroy 记录到控制台中。

现在，为了测试这些钩子，让我们在应用组件中使用我们的组件，并使用 ngFor 根据布尔属性有条件地显示它。让我们也添加一个按钮，允许我们切换该标志。这样，当标志为 false 时，我们的组件将从页面中移除，导致调用 onDestroy 钩子。同样，当标志切换为 true 时，将调用 OnInit 钩子。

我们的应用组件将如下所示：

`code/advanced-components/src/app/lifecycle/on-init/on-init-demo.component.ts`

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-on-init-demo',
  templateUrl: './on-init-demo.component.html'
})
export class OnInitDemoComponent {
  display: boolean;
  constructor() {
    this.display = true;
  }
  toggle(): void {
    this.display = !this.display;
  }
}
```

以及模板：

`code/advanced-components/src/app/lifecycle/on-init/on-init-demo.component.html`

```html
<h4 class="ui horizontal divider header">
OnInit and OnDestroy
</h4>

<button class="ui primary button" (click)="toggle()">
Toggle
</button>
<app-on-init *ngIf="display"></app-on-init>
```

当我们首次运行应用程序时，可以看到在组件首次实例化时调用了 OnInit 钩子：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_536_0.png)

我们组件的初始状态

当我第一次点击 Toggle 按钮时，组件被销毁，并且按预期调用了钩子：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_537_0.png)

OnDestroy 钩子

如果我们再次点击它：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_538_0.png)

OnDestroy 钩子

## OnChanges

当一个或多个组件属性发生更改后，会调用 OnChanges 钩子。ngOnChanges 方法接收一个参数，用于告知哪些属性发生了更改。

为了更好地理解这一点，让我们编写一个带有两个输入（name 和 comment）的评论块组件：

`code/advanced-components/src/app/lifecycle/on-changes/on-changes.component.ts`

```typescript
import {
  Component,
  OnInit,
  OnChanges,
  Input,
  SimpleChange
} from '@angular/core';

@Component({
  selector: 'app-on-changes',
  templateUrl: './on-changes.component.html'
})
export class OnChangesComponent implements OnChanges {
  @Input('name') name: string;
  @Input('comment') comment: string;

  ngOnChanges(changes: { [propName: string]: SimpleChange }): void {
    console.log('Changes', changes);
  }
}
```

以及模板：

`code/advanced-components/src/app/lifecycle/on-changes/on-changes.component.html`

```html
<div class="ui comments">
  <div class="comment">
    <a class="avatar">
      <img src="assets/images/avatars/matt.jpg" />
    </a>
    <div class="content">
      <a class="author">{{name}}</a>
      <div class="text">{{comment}}</div>
    </div>
  </div>
</div>
```

关于此组件重要的是它实现了 OnChanges 接口，并声明了带有以下签名的 ngOnChanges 方法：

`code/advanced-components/src/app/lifecycle/on-changes/on-changes.component.ts`

```typescript
ngOnChanges(changes: {[propName: string]: SimpleChange}): void {
  console.log('Changes', changes);
}
```

每当 `name` 或 `comment` 属性的值发生更改时，都会触发此方法。发生这种情况时，我们会收到一个将更改的字段映射到 `SimpleChange` 对象的对象。

每个 `SimpleChange` 实例都有两个字段：`currentValue` 和 `previousValue`。如果我们的组件中 name 和 comment 属性都发生更改，我们期望方法中 changes 的值类似于：

```
{
  name: {
    currentValue: 'new name value',
    previousValue: 'old name value'
  },
  comment: {
    currentValue: 'new comment value',
    previousValue: 'old comment value'
  }
}
```

现在，让我们修改应用组件以使用我们的组件，并添加一个小表单，以便我们可以操作我们组件的 name 和 comment 属性：

`code/advanced-components/src/app/lifecycle/on-changes/on-changes-demo.component.ts`

```typescript
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-on-changes-demo',
  templateUrl: './on-changes-demo.component.html',
  styles: []
})
export class OnChangesDemoComponent implements OnInit {
  display: boolean;
  name: string;
  comment: string;

  constructor() { }

  ngOnInit() {
    this.display = true;
    this.name = 'Felipe Coury';
    this.comment = 'I am learning so much!';
  }

  setValues(namefld, commentfld): void {
    this.name = namefld.value;
    this.comment = commentfld.value;
  }

  toggle(): void {
    this.display = !this.display;
  }
}
```

以及模板：

`code/advanced-components/src/app/lifecycle/on-changes/on-changes-demo.component.html`

```html
<h4 class="ui horizontal divider header">
OnChanges
</h4>

<div class="ui form">
  <div class="field">
    <label>Name</label>
    <input
      type="text"
      #namefld
      value="{{name}}"
      (keyup)="setValues(namefld, commentfld)">
  </div>

  <div class="field">
    <label>Comment</label>
    <textarea
      #commentfld
      (keyup)="setValues(namefld, commentfld)"
      rows="2">{{comment}}</textarea>
  </div>
</div>

<app-on-changes
  [name]="name"
  [comment]="comment">
</app-on-changes>
```

请注意我们添加到模板中的重要部分。我们声明了一个带有 name 和 comment 字段的新表单。

当 name 或 comment 字段触发 keyup 事件时，我们会使用表示 input 和 textarea 的模板引用 namefld 和 commentfld 调用 setValues。

此方法只是从这些字段中获取值并相应地更新 name 和 comment 属性：

`code/advanced-components/src/app/lifecycle/on-changes/on-changes-demo.component.ts`

```typescript
setValues(namefld, commentfld): void {
  this.name = namefld.value;
  this.comment = commentfld.value;
}
```

现在，当我们第一次打开应用时，可以看到我们的 OnChanges 钩子被调用：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_543_0.png)

OnChanges

这发生在设置初始值时，在 Lifecycle-SampleApp 组件的构造函数中。

现在如果我们操作 name，可以看到钩子被反复调用。在以下示例中，我们将名字 Nate Murray 粘贴在先前的名字上方，changes 的值按预期显示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_544_0.png)

OnChanges

## DoCheck

OnChanges 实现的默认通知系统在 Angular 变更检测机制注意到任何指令属性发生更改时都会被触发。

但是，这种变更通知带来的开销有时可能太大，尤其是在性能是关注点时。

有时，我们可能只想在某个项目被移除或添加，或者仅当某个特定属性更改时执行某些操作。

如果遇到上述场景之一，我们可以使用 DoCheck 钩子。

> 请务必注意，OnChanges 钩子会被 DoCheck 覆盖，因此如果同时实现两者，OnChanges 将被忽略。

### 检查更改

为了评估发生了什么更改，Angular 提供了 *differs*。Differs 会评估指令的给定属性以确定 *什么* 更改了。

有两种内置的差异检测器：*可迭代差异检测器* 和 *键值差异检测器*。

### 可迭代差异检测器

当我们拥有列表类结构且只关心从该列表中添加或移除了哪些项目时，应使用可迭代差异检测器。

### 键值差异检测器

键值差异检测器应用于字典类结构，并在键级别工作。当添加新键、移除键或键的值发生更改时，此差异检测器会识别更改。

### 使用 DoCheck 渲染评论

为了说明这些概念，让我们构建一个呈现评论流的组件，如下所示：



**Justen** 发表了一条评论 *1 小时前*

谢谢！

**Jenny** 发表了一条评论 *1 小时前*

我们的生活充斥着不断的重复。我们总是绕回出发点，然后重头再来。即使那天没有多跑额外的圈数，我们也肯定会很快某天再次回来，重复同样的事情。

**Justen** 发表了一条评论 *1 小时前*

真的很酷！

**添加**

## DoCheck 示例

让我们编写一个用于渲染单个评论的组件。首先是模板：

```
1 <div class="ui feed">
2   <div class="event">
3     <div class="label" *ngIf="comment.author">
4     <img src="assets/images/avatars/{{comment.author.toLowerCase()}}.jpg">
5     </div>
6     <div class="content">
7       <div class="summary">
8         <a class="user">
9         {{comment.author}}
10        </a> posted a comment
11        <div class="date">
12        1 Hour Ago
13        </div>
14      </div>
15      <div class="text">
16        {{comment.comment}}
17      </div>
18      <div class="meta">
19        <div class="trash">
20        <a class="trash" (click)="remove()">
21          <i class="remove icon"></i> Remove
        </a>
22        <a class="trash" (click)="clear()">
<i class="eraser icon"></i> Clear
</a>
<a class="like" (click)="like()">
<i class="like icon"></i> {{comment.likes}} Likes
</a>
</div>
</div>
</div>
</div>
</div>
```

而在组件中：

code/advanced-components/src/app/lifecycle/differs/comment.component.ts

```
import {
  Component,
  Input,
  Output,
  EventEmitter,
  KeyValueDiffer,
  DoCheck
} from '@angular/core';

@Component({
  selector: 'app-comment',
  templateUrl: './comment.component.html'
})

export class CommentComponent implements DoCheck {
  @Input() comment: any;
  @Output() onRemove: EventEmitter<any>;
  differ: any;
}
```

在这里，我们声明组件元数据。我们的组件将接收应渲染的评论，并在点击移除按钮图标时发出事件。

在类声明中，我们指示正在实现 DoCheck 接口。然后我们声明输入属性 comment 和输出事件 onRemove。我们还声明一个 differ 属性。

code/advanced-components/src/app/lifecycle/differs/comment.component.ts

```
19 constructor(differs: KeyValueDiffer) {
20   this.differ = differs.find([]).create();
21   this.onRemove = new EventEmitter();
22 }
```

在构造函数中，我们正在 differs 变量上接收一个 KeyValueDiffer 实例。然后我们使用该变量使用语法 differs.find([]).create(null) 创建一个键值 differ 实例。我们还初始化我们的事件发射器 onRemove。

接下来，让我们实现接口要求的 ngDoCheck 方法：

code/advanced-components/src/app/lifecycle/differs/comment.component.ts

```
24 ngDoCheck(): void {
25   const changes = this.differ.diff(this.comment);
26
27   if (changes) {
28     changes.forEachAddedItem(r =>
29       this.logChange('added', r)
30     );
31     changes.forEachRemovedItem(r =>
32       this.logChange('removed', r)
33     );
34     changes.forEachChangedItem(r =>
35       this.logChange('changed', r)
36     );
37   }
38 }
```

这就是使用键值 differ 检查更改的方法。你调用 diff 方法，提供要检查的属性。在我们的例子中，我们想知道 comment 属性是否有更改。

当未检测到更改时，返回值将为 null。现在，如果有更改，我们可以在 differ 上调用三个不同的可迭代方法：

- forEachAddedItem，用于添加的键
- forEachRemovedItem，用于移除的键
- forEachChangedItem，用于更改的键

每个方法将使用记录调用提供的回调。对于键值 differ，此记录将是 KVChangeRecord 类的实例。

```
KVChangeRecord (key: "likes", previousValue: null, currentValue: 10, _nextPrevious: null, _next: null)
_next: null
_nextAdded: null
_nextChanged: null
_nextPrevious: null
_prev: null
_prevRemoved: null
_previous: null
currentValue: 10
key: "likes"
previousValue: 10
```

## KVChangeRecord 实例示例

了解发生了哪些更改的重要字段是 key、previousValue 和 currentValue。

接下来，让我们编写一个方法，在控制台中记录关于更改内容的漂亮句子：

code/advanced-components/src/app/lifecycle/differs/comment.component.ts

```
40 logChange(action, r) {
41   if (action == 'changed') {
42     console.log(
43       r.key,
44       action,
45       'from',
46       r.previousValue,
47       'to',
48       r.currentValue
49     );
50   }
51   if (action == 'added') {
52     console.log(action, r.key, 'with', r.currentValue);
53   }
54   if (action == 'removed') {
55     console.log(
56       action,
57       r.key,
58       'was ' + r.previousValue + '.
59     );
60   }
61 }
```

最后，让我们编写帮助我们更改组件内容的方法，以触发我们的 DoCheck 钩子：

code/advanced-components/src/app/lifecycle/differs/comment.component.ts

```
63 remove(): void {
64   this.onRemove.emit(this.comment);
65 }
66
67 clear(): void {
68   delete this.comment.comment;
69 }
70
71 like(): void {
72   this.comment.likes += 1;
73 }
```

remove() 方法将发出事件，指示用户要求移除此评论；clear() 方法将从评论对象中移除评论文本；like() 方法将增加评论的点赞计数。

## 使用 CommentsListComponent 渲染评论列表

现在我们已经编写了单个评论的组件，让我们编写第二个组件，它将负责渲染评论列表。首先是模板：

code/advanced-components/src/app/lifecycle/differs/comments-list.component.html

```
1 <app-comment
2   *ngFor="let comment of comments"
3   [comment]="comment"
4   (onRemove)="removeComment($event)">
5 </app-comment>
6
7 <button
8   class="ui primary button"
9   (click)="addComment()">
10 Add
11 </button>
```

组件模板很简单：我们正在使用上面创建的组件，然后使用 ngFor 遍历评论列表并渲染它们。我们还有一个按钮，允许用户向列表中添加更多评论。

现在让我们实现我们的评论列表类 CommentsListComponent：

code/advanced-components/src/app/lifecycle/differs/comments-list.component.ts

```
/* tslint:disable:max-line-length,quotemark */
import {
  Component,
  IterableDiffers,
  DoCheck
} from '@angular/core';

@Component({
  selector: 'app-comments-list',
  templateUrl: './comments-list.component.html'
})
export class CommentsListComponent implements DoCheck {
  comments: any[];
  iterable: boolean;
  authors: string[];
  texts: string[];
  differ: any;
}
```

在这里，我们声明将使用的变量：comments、iterable、authors 和 texts。

code/advanced-components/src/app/lifecycle/differs/comments-list.component.ts

```
constructor(differs: IterableDiffers) {
  this.differ = differs.find([]).create(null);
  this.comments = [];
  this.authors = ['Eliot', 'Helen', 'Jenny', 'Joe', 'Justen', 'Matt'];
  this.texts = [
    "Ours is a life of constant reruns. We're always circling back to where we'd started, then starting all over again. Even if we don't run extra laps that day, we surely will come back for more of the same another day soon.",
    "Really cool!",
    "Thanks!"
  ];

  this.addComment();
}
```

对于这个组件，我们将使用可迭代 differ。我们可以看到，用于创建 differ 的类现在是 IterableDiffers。但是，创建 differ 的方式保持不变。

在构造函数中，我们还初始化一个作者列表和一个评论文本列表，以便在添加新评论时使用。

最后，我们调用 addComment() 方法，这样我们就不会用空的评论列表初始化应用。

接下来的三个方法用于添加新评论：

code/advanced-components/src/app/lifecycle/differs/comments-list.component.ts

```
33 getRandomInt(max: number): number {
34   return Math.floor(Math.random() * (max + 1));
35 }
36
37 getRandomItem(array: string[]): string {
38   const pos: number = this.getRandomInt(array.length - 1);
39   return array[pos];
40 }
41
42 addComment(): void {
43   this.comments.push({
44     author: this.getRandomItem(this.authors),
45     comment: this.getRandomItem(this.texts),
46     likes: this.getRandomInt(20)
47   });
48 }
49
50 removeComment(comment) {
51   const pos = this.comments.indexOf(comment);
52   this.comments.splice(pos, 1);
53 }
```

我们声明了两个方法，分别返回随机整数和数组中的随机项。

最后，addComment() 方法将向列表中推送一条新评论，包含随机作者、随机文本和随机点赞数。

接下来，我们有 removeComment() 方法，它将用于从列表中移除一条评论：



### code/advanced-components/src/app/lifecycle/differs/comments-list.component.ts

```
removeComment(comment) {
    const pos = this.comments.indexOf(comment);
    this.comments.splice(pos, 1);
}
```

And finally we declare our change detection method ngDoCheck():

### code/advanced-components/src/app/lifecycle/differs/comments-list.component.ts

```
ngDoCheck(): void {
    const changes = this.differ.diff(this.comments);
    if (changes) {
        changes.forEachAddedItem(r => console.log('Added', r.item));
        changes.forEachRemovedItem(r => console.log('Removed', r.item));
    }
}
```

The iterable differ behaves the same way as the key-value differ but it only provides methods for items that were added or removed.

When we run the app now, we get the list of comments with one comment:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_554_0.png)

### Initial state

We can also see that a few things were logged to the console, like:

- added author with Matt
- ...
- added likes with 14

Let’s see what happens when we add a new comment to the list by clicking the Add button:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_555_0.png)

### Comment added

We can see that the iterable differs identified that we added a new object to the list (author: "Helen", comment: "Thanks!", likes: 17).

We also got individual changes to the comment object logged, as detected by the key-value differ:

```
1 added author with Helen
2 added comment with Thanks!
3 added likes with 17
```

Now we can click the like button for this new comment:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_556_0.png)

### Number of likes changed

And now only the like change was detected.

If we click the Clear icon, it will remove the comment key from the comment object:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_557_0.png)

### Comment text cleared

And the log confirms that we removed that key.

Finally, let's remove the last comment, by clicking the Remove icon:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_558_0.png)

### Comment removed

And as expected, we get a removed object log.

## AfterContentInit, AfterViewInit, AfterContentChecked and AfterViewChecked

The AfterContentInit hook is called after OnInit, right after the initialization of the content of the component or directive has finished.

The AfterContentChecked works similarly, but it’s called after the directive check has finished. The check, in this context, is the change detection system check.

The other two hooks: AfterViewInit and AfterViewChecked are triggered right after the content ones above, right after the view has been fully initialized. Those two hooks are only applicable to components, and not to directives.

Also, the AfterXXXInit hooks are only called once during the directive lifecycle, while the AfterXXXChecked hooks are called after every change detection cycle.

To better understand this, let's write another component that logs to the console during each life cycle hook. It will also have a counter that we can increment by clicking a button:

### code/advanced-components/src/app/lifecycle/all-hooks/all-hooks.component.ts

```
import {
  Component,
  OnInit,
  OnDestroy,
  DoCheck,
  OnChanges,
  AfterContentInit,
  AfterContentChecked,
  AfterViewInit,
  AfterViewChecked
} from '@angular/core';

@Component({
  selector: 'app-all-hooks',
  templateUrl: './all-hooks.component.html'
})

export class AllHooksComponent implements OnInit,
  OnDestroy, DoCheck,
  OnChanges, AfterContentInit,
  AfterContentChecked, AfterViewInit,
  AfterViewChecked {
  counter: number;

  constructor() {
    console.log('AllHooksComponent ------- [constructor]');
    this.counter = 1;
  }

  ngOnInit() {
    console.log('AllHooksComponent - OnInit');
  }

  ngOnDestroy() {
    console.log('AllHooksComponent - OnDestroy');
  }

  ngDoCheck() {
    console.log('AllHooksComponent - DoCheck');
  }
}
ngOnChanges() {
console.log('AllHooksComponent - OnChanges');
}
ngAfterContentInit() {
console.log('AllHooksComponent - AfterContentInit');
}
ngAfterContentChecked() {
console.log('AllHooksComponent - AfterContentChecked');
}
ngAfterViewInit() {
console.log('AllHooksComponent - AfterViewInit');
}
ngAfterViewChecked() {
console.log('AllHooksComponent - AfterViewChecked');
}
}
```

Now let's add it to the app component, along with a Toggle button, like the one we used for the OnDestroy hook:

### code/advanced-components/src/app/lifecycle/all-hooks/all-hooks-demo.component.html

```
<h4 class="ui horizontal divider header">
AfterContentInit, AfterViewInit, AfterContentChecked and AfterViewChecked
</h4>
<app-all-hooks
*ngIf="displayAfters"
> </app-all-hooks>
<button class="ui primary button" (click)="toggleAfters()">
Toggle
</button>
```

The final implementation for the app demo component now will look like this:

### code/advanced-components/src/app/lifecycle/all-hooks/all-hooks-demo.component.ts

```
1 import { Component, OnInit } from '@angular/core';
2
3 @Component({
4 selector: 'app-all-hooks-demo',
5 templateUrl: './all-hooks-demo.component.html',
6 styles: []
7 })
8
9 export class AllHooksDemoComponent implements OnInit {
10 displayAfters = true;
11
12 constructor() { }
13
14 ngOnInit() { }
15
16 toggleAfters(): void {
17 this.displayAfters = !this.displayAfters;
18 }
19 }
```

When the application starts, we can see each hook is logged:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_562_0.png)

### App started

Now let's clear the console and click the Increment button:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_563_0.png)

### After counter increment

You can see that now only the DoCheck, AfterContentChecked and AfterViewChecked hooks were triggered.

Sure enough, if we click the Toggle button:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_564_0.png)

### App started

And click it again:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_565_0.png)

### App started

All the hooks are triggered.

## Advanced Templates

Template elements are special elements used to create views that can be dynamically manipulated.

In order to make working with templates simpler, Angular provides some syntactic sugar to create templates, so we often don't create them by hand.

For instance, when we write:

```
1 <app-comment
2  *ngFor="let comment of comments"
3  [comment]="comment"
4  (onRemove)="removeComment($event)">
5 </app-comment>
```

This gets converted into:

```
1 <app-comment
2  template="ngFor let comment of comments; #isIndex"
3  [comment]="comment"
4  (onRemove)="removeComment($event)">
5 </app-comment>
```

Which then gets converted into:

```
1 <template
2  ngFor
3  [ngForOf]="comments"
4  let-comment="$implicit"
5  let-index="i"
6  <app-comment
7  [comment]="comment"
8  (onRemove)="removeComment($event)">
9  </app-comment>
10 </template>
```

It's important that we understand this underlying concept so we can build our own directives.

## Rewriting ngIf - ngBookIf

Let's create a directive that does exactly what ngIf does. Let's call it ngBookIf.

### ngBookIf @Directive

We start by declaring the @Directive decorator for our class:

```
@Directive({
  selector: '[ngBookIf]',
})
```

We're using [ngBookIf] as the selector because, as we learned above, when we use *ngBookIf="condition", it will be converted to:

```
<template ngBookIf [ngBookIf]="condition">
```

Since ngBookIf is also an attribute we need to indicate that we're expecting to receive it as an input.

The job of this directive should be to add the directive template contents when the condition is true and remove it when it's false.

So when the condition is true, we will use a view container. The view container is used to attach one or more views to the directive.

We will use the view container to either:

- create a new view with our directive template embedded or
- clear the view container contents.

Before we do that, we need to inject the ViewContainerRef and the TemplateRef. They will be injected with the directive's view container and template.

Here's the code we'll need:

### code/advanced-components/src/app/templates/ng-book-if/ng-book-if.directive.ts

```
export class NgBookIfDirective {
  constructor(private viewContainer: ViewContainerRef,
    private template: TemplateRef<any>) {}
}
```

Now that we have references to both the view container and the template, we will use a TypeScript property setter construct and also specify that this is an input using the Input() decorator:



```
code/advanced-components/src/app/templates/ng-book-if/ng-book-if.directive.ts
15 @Input() set ngBookIf(condition) {
16   if (condition) {
17     this.viewContainer.createEmbeddedView(this.template);
18   } else {
19     this.viewContainer.clear();
20   }
21 }
22 }
```

每当我们在类上设置 ngBookIf 属性的值时，都会调用此方法。也就是说，每当 ngBookIf="condition" 中的条件发生变化时，都会调用此方法。

## 使用 ngBookIf

为了使用我们的指令，可以编写以下演示组件：

```
code/advanced-components/src/app/templates/ng-book-if/ng-book-if-demo.component.ts
1 import { Component } from '@angular/core';
2
3 @Component({
4   selector: 'app-ng-book-if',
5   templateUrl: './ng-book-if-demo.component.html',
6   })
7 export class NgBookIfDemoComponent {
8   display: boolean;
9
10 constructor() {
11   this.display = true;
12 }
13
14 toggle() {
15   this.display = !this.display;
16 }
17 }
```

以及模板：

```
code/advanced-components/src/app/templates/ng-book-if/ng-book-if-demo.component.html
1 <button class="ui primary button" (click)="toggle()">
2   Toggle
3 </button>
4
5 <div *ngBookIf="display">
6   The message is displayed
7 </div>
```

运行应用程序时，可以看到指令按预期工作：当我们点击 Toggle 按钮时，消息 This message is displayed 会在页面上切换显示和隐藏。

## 重写 ngFor - NgBookFor

现在让我们编写 Angular 提供的 ngFor 指令的简化版本，用于处理给定集合的模板重复。

### NgBookFor 模板解构

本指令将与 *NgBookFor="let var of collection" 表示法一起使用。

与我们为前一个指令所做的一样，需要将选择器声明为 [NgBookFor]。但是，在此情况下，输入参数不仅仅是 NgBookFor。

如果回顾 Angular 如何转换 *something="let var in collection" 表示法，可以看到元素的最终形式等效于：

```
1 <template something [somethingOf]="collection" let-var="$implicit">
2   <!--- ... --->
3 </template>
```

可以看到，传递的属性不是 something，而是 somethingOf。我们的指令正是在此处接收我们正在迭代的集合。

在生成的模板中，我们将有一个局部视图变量 #var，它将接收来自 $implicit 局部变量的值。这是 Angular 在将语法“去语法糖”为模板时使用的局部变量名称。

## NgBookFor @Directive

是时候编写指令了。

```
code/advanced-components/src/app/templates/ng-book-for/ng-book-for.directive.ts
1 import {
2   Directive,
3   IterableDiffer,
4   IterableDiffers,
5   ViewRef,
6   ViewContainerRef,
7   TemplateRef,
8   ChangeDetectorRef,
9   DoCheck,
10  Input
11 } from '@angular/core';
12
13 @Directive({
14  selector: '[NgBookFor]'
15 })
16 export class NgBookForDirective implements DoCheck {
17  private items: any;
18  private differ: IterableDiffer<any>;
19  private views: Map<any, ViewRef> = new Map<
20    any,
21  ViewRef
22 >();
23
24 constructor(
25  private viewContainer: ViewContainerRef,
26  private template: TemplateRef<any>,
27  private differs: IterableDiffers
28 ) { }
```

我们正在为类声明一些属性：

- items 保存我们正在迭代的集合
- differ 是一个 IterableDiffer（我们在上面的生命周期钩子部分中了解过），将用于变更检测目的
- views 是一个 Map，将把集合中的给定项与包含它的视图关联起来

构造函数将接收 viewContainer、template 和一个 IterableDiffers 实例（我们在本章前面已经讨论过这些内容）。

接下来被注入的是变更检测器。我们将在下一部分深入探讨变更检测。目前，可以认为这是 Angular 创建的类，用于在我们的指令属性发生变化时触发检测。

下一步是编写在设置 ngBookForOf 输入时触发的代码：

```
code/advanced-components/src/app/templates/ng-book-for/ng-book-for.directive.ts
31 set ngBookForOf(items) {
32   this.items = items;
33   if (this.items && this.differ) {
34     this.differ = this.differs.find(items).create();
35   }
36 }
```

设置此属性时，我们将集合保存在指令的 items 属性上，如果集合有效且尚未拥有 differ，则创建一个。

为此，我们正在创建一个 IterableDiffer 实例，它会复用指令的变更检测器（即在构造函数中注入的那个）。

现在是时候编写对集合变化做出反应的代码了。为此，我们将使用 DoCheck 生命周期钩子，通过实现 ngDoCheck 方法，如下所示：

```
code/advanced-components/src/app/templates/ng-book-for/ng-book-for.directive.ts
38 ngDoCheck(): void {
39   if (this.differ) {
40     const changes = this.differ.diff(this.items);
41     if (changes) {
42       changes.forEachAddedItem(change => {
43         const view = this.viewContainer.createEmbeddedView(
44           this.template,
45           { $implicit: change.item }
46         );
47         this.views.set(change.item, view);
48       });
49       changes.forEachRemovedItem(change => {
50         const view = this.views.get(change.item);
51         const idx = this.viewContainer.indexOf(view);
this.viewContainer.remove(idx);
this.views.delete(change.item);
});
}
}
}
```

让我们稍微拆解一下。此方法中首先要做的是确保已经实例化了 differ。如果没有，则不执行任何操作。

接下来，我们询问 differ 发生了什么变化。如果有变化，我们首先使用 changes.forEachAddedItem 遍历添加的项。对于每个添加的元素，此方法都会接收一个 CollectionChangeRecord 对象。

然后，对于每个元素，我们使用视图容器的 createEmbeddedView 方法创建一个新的嵌入式视图。

```
let view = this.viewContainer.createEmbeddedView(this.template, {'$implicit': change.item});
});
```

createEmbeddedView 的第二个参数是视图上下文。在此情况下，我们将 $implicit 局部变量设置为 change.item。这样我们就可以在该视图上引用先前在 *NgBookFor="let var of collection" 中声明的变量，作为 var。也就是说，let var 中的 var 就是 $implicit 变量。我们使用 $implicit 是因为在编写此组件时，我们不知道用户会为其分配什么名称。

我们需要做的最后一件事是将集合中的项与其视图关联起来。这样做的原因是，如果集合中移除了某个项，我们需要移除正确的视图，就像我们接下来所做的那样。

现在，对于从集合中移除的每个项，我们使用保留的项到视图映射来查找视图。然后，我们向视图容器请求该视图的索引。我们需要这个索引，因为视图容器的 remove 方法需要一个索引。最后，我们还会从项到视图映射中移除该视图。

## 试用我们的指令

为了测试我们的新指令，让我们编写以下组件：

code/advanced-components/src/app/templates/ng-book-for/ng-book-for-demo.component.ts

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-ng-book-for-demo',
  templateUrl: './ng-book-for-demo.component.html'
})
export class NgBookForDemoComponent implements OnInit {
  people: any[];

  constructor() { }

  ngOnInit() {
    this.people = [
      {name: 'Joe', age: 10},
      {name: 'Patrick', age: 21},
      {name: 'Melissa', age: 12},
      {name: 'Kate', age: 19}
    ];
  }

  remove(p) {
    const idx: number = this.people.indexOf(p);
    this.people.splice(idx, 1);
    return false;
  }

  add(name, age) {
    this.people.push({name: name.value, age: age.value});
    name.value = '';
    age.value = '';
  }
}
```

以及模板：



```
code/advanced-components/src/app/templates/ng-book-for/ng-book-for-demo.component.html
<ul>
  <li *ngBookFor="let p of people">
    {{ p.name }} is {{ p.age }}
    <a href (click)="remove(p)">Remove</a>
  </li>
</ul>

<div class="ui form">
  <div class="fields">
    <div class="field">
      <label>Name</label>
      <input type="text" #name placeholder="Name">
    </div>
    <div class="field">
      <label>Age</label>
      <input type="text" #age placeholder="Age">
    </div>
  </div>

  <div class="ui submit button"
    (click)="add(name, age)">
    Add
  </div>
</div>
```

我们正在使用我们的指令来遍历人员列表：

```
code/advanced-components/src/app/templates/ng-book-for/ng-book-for-demo.component.html
<ul>
  <li *ngBookFor="let p of people">
    {{ p.name }} is {{ p.age }}
    <a href (click)="remove(p)">Remove</a>
  </li>
</ul>
```

当我们点击“移除”时，我们会从集合中移除该项，触发变更检测。

我们还提供一个表单，允许向集合中添加项：

```
code/advanced-components/src/app/templates/ng-book-for/ng-book-for-demo.component.html

<div class="ui form">
  <div class="fields">
    <div class="field">
      <label>Name</label>
      <input type="text" #name placeholder="Name">
    </div>
    <div class="field">
      <label>Age</label>
      <input type="text" #age placeholder="Age">
    </div>
  </div>
  <div class="ui submit button"
    (click)="add(name, age)">
    Add
  </div>
</div>
```

## 变更检测

当用户与我们的应用交互时，数据（状态）会发生变化，我们的应用需要相应地做出反应。

任何现代 JavaScript 框架需要解决的重大问题之一，是如何判断何时发生了变化，并相应地重新渲染组件。

为了使视图对组件状态的变化做出反应，Angular 使用变更检测。

哪些事物可以触发组件状态的变化？最明显的是用户交互。例如，如果我们有一个组件：

```
@Component({
  selector: 'my-component',
  template: `
    <button (click)="changeName()">Change!</button>
  `,
})
class MyComponent {
  name: string;
  constructor() {
    this.name = 'Felipe';
  }

  changeName() {
    this.name = 'Nate';
  }
}
```

我们可以看到，当用户点击“变更！”按钮时，组件的 name 属性会发生变化。

变化的另一个来源可能是，例如，一个 HTTP 请求：

```
@Component({
  selector: 'my-component',
  template: `{{name}}`
})
class MyComponent {
  name: string;
  constructor(private http: HttpClient) {
    this.http.get('/names/')
      .map(res => res.json())
      .subscribe(data => this.name = data.name);
  }
}
```

最后，我们可以有一个定时器来触发变化：

```
@Component({
  selector: 'my-component',
  template: `
  Name: {{name}}
  `,
})
class MyComponent {
  name: string;
  constructor() {
    setTimeout(() => this.name = 'Felipe', 2000);
  }
}
```

但是 Angular 如何意识到这些变化呢？

首先需要知道的是，每个组件都会获得一个变更检测器。

如我们之前所见，一个典型的应用程序会有许多相互交互的组件，从而创建如下所示的依赖树：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_578_0.png)

组件树

对于树中的每个组件，都会创建一个变更检测器，因此我们最终得到一个变更检测器树：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_579_0.png)

## 变更检测器树

当树中的某个组件发生变化时，无论它位于树的哪个位置，都会为整个树触发一次变更检测。这是因为 Angular 会从顶层组件节点开始，一路扫描到树的底层叶节点，查找变化。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_580_0.png)

## 默认变更检测

在上面的图中，蓝色的组件发生了变化，但正如我们所见，它触发了对整个组件树的检查。被检查的对象以红色表示（请注意，组件本身也被检查了）。

自然会认为此检查可能是一项非常昂贵的操作。但是，由于多种优化（这些优化可能使 Angular 代码有资格获得 JavaScript 引擎的进一步优化），它实际上出奇地快。

## 自定义变更检测

有时，内置或默认的变更检测机制可能过于繁琐。一个例子是，如果你使用不可变对象，或者你的应用程序架构依赖于可观察对象。在这些情况下，Angular 提供了配置变更检测系统的机制，以便你获得非常快的性能。

改变变更检测器行为的第一种方法是，告诉组件仅在其输入值之一发生变化时才进行检查。

回顾一下，输入值是组件从外部接收的属性。例如，在这段代码中：

```
class Person {
  constructor(public name: string, public age: string) {}
}

@Component({
  selector: 'mycomp',
  template: `
    <div>
      <span class="name">{{ person.name }}</span>
      is {{ person.age }} years old.
    </div>
  `
})
class MyComp {
  @Input() person: Person;
}
```

我们将 person 作为输入属性。现在，如果我们希望此组件仅在其输入属性发生变化时才变化，我们只需更改变更检测策略，将其 changeDetection 属性设置为 ChangeDetectionStrategy.OnPush。

> 顺便说一句，如果你好奇，changeDetection 的默认值是 ChangeDetectionStrategy.Default。

让我们编写一个包含两个组件的小实验。第一个将使用默认的变更检测行为，另一个将使用 OnPush 策略：

```
code/advanced-components/src/app/change-detection/on-push-demo/profile.model.ts

/**
 * User Profile object, stores the first and
 * Last name as well as a function that gives the time
 * */
export class Profile {
  constructor(public first: string, public last: string) {}

  lastChanged() {
    return new Date();
  }
}
```

我们先导入一些内容，并声明一个 `Profile` 类，它将作为两个组件的输入使用。请注意，我们还在 `Profile` 类上创建了一个名为 `lastChange()` 的方法。它将帮助我们确定何时触发变更检测。当某个组件被标记为需要检查时，此方法会被调用，因为它存在于模板中。因此，此方法将可靠地指示组件上次检查变更的时间。

接下来，我们声明 `DefaultChangeDetectionComponent`，它将使用默认的变更检测策略：

```
code/advanced-components/src/app/change-detection/on-push-demo/default-change-detection.component.ts

import {
  Component,
  Input
} from '@angular/core';
import { Profile } from './profile.model';

@Component({
  selector: 'app-default-change-detection',
  templateUrl: './default-change-detection.component.html'
})
export class DefaultChangeDetectionComponent {
  @Input() profile: Profile;
}
```

以及模板：

```
code/advanced-components/src/app/change-detection/on-push-demo/default-change-detection.component.html

<h4 class="ui horizontal divider header">
Default Strategy
</h4>

<form class="ui form">
<div class="field">
<label>First Name</label>
<input
type="text"
[(ngModel)]="profile.first"
name="first"
placeholder="First Name">
</div>
<div class="field">
<label>Last Name</label>
<input
type="text"
[(ngModel)]="profile.last"
name="last"
placeholder="Last Name">
</div>
</form>

<h5><em>Updates if either changes (e.g. more often)</em></h5>
<div>
[{{profile.lastChanged()} | date:'medium'}]
</div>
```

以及第二个使用 OnPush 策略的组件：

```
code/advanced-components/src/app/change-detection/on-push-demo/on-push-change-detection.component.ts

import {
  Component,
  Input,
  ChangeDetectionStrategy
} from '@angular/core';
import { Profile } from './profile.model';

@Component({
  selector: 'app-on-push-change-detection',
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './on-push-change-detection.component.html'
})
export class OnPushChangeDetectionComponent {
  @Input() profile: Profile;
}
```

如我们所见，两个组件使用相同的模板。唯一不同的是标题。

最后，让我们添加一个将两个组件并排渲染的组件：

```
code/advanced-components/src/app/change-detection/on-push-demo/on-push-demo.component.ts

import { Component } from '@angular/core';
import { Profile } from './profile.model';

@Component({
  selector: 'app-on-push-demo',
  template: `
  <div class="ui page grid">
    <div class="column area">
      <app-default-change-detection
       [profile]="profile1">
      </app-default-change-detection>
    </div>
    <div class="column area">
      <app-on-push-change-detection
      [profile]="profile2">
    </app-on-push-change-detection>
  </div>
</div>
```
```



```
</div>
</div>
)
export class OnPushDemoComponent {
  profile1: Profile = new Profile('Felipe', 'Coury');
  profile2: Profile = new Profile('Nate', 'Murray');
}
```

当我们运行此应用程序时，应该看到两个组件呈现如下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_585_0.png)

## 默认策略与 OnPush 策略

当我们使用默认策略更改左侧组件上的内容时，会注意到右侧组件的时间戳没有变化：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_586_0.png)

## OnPush 变更，默认组件被检查

要了解发生这种情况的原因，让我们检查这个新的组件树：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_587_0.png)

## 组件树

Angular 从上到下检查变更，因此它首先查询 OnPushDemoComponent，然后是 DefaultChangeDetectionComponent，最后是 OnPushChangeDetectionComponent。当它推断出 OnPushChangeDetectionComponent 已更改时，它会从上到下更新树中的所有组件，导致 DefaultChangeDetectionComponent 再次呈现。

现在当我们更改右侧组件的值时：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_588_0.png)

## 默认组件变更，OnPush 组件未被检查

现在变更检测引擎启动了，DefaultChangeDetectionComponent 组件被检查了，但 OnPushChangeDetectionComponent 没有。这是因为当我们为该组件设置 OnPush 策略时，只有当其输入属性之一发生变化时，才会触发该组件的变更检测。更改树中的其他组件不会触发该组件的变更检测器。

## Zones

在底层，Angular 使用一个名为 Zones 的库来自动检测变更并触发变更检测机制。在最常见的场景下，Zones 会自动告诉 Angular 某些内容已更改：

- 当发生 DOM 事件时（如 click、change 等）
- 当 HTTP 请求完成时
- 当定时器触发时（setTimeout 或 setInterval）

但是，存在 Zones 无法自动识别某些内容已更改的场景。这是 OnPush 策略非常有用的另一种场景。

Zones 无法控制的事物示例包括：

- 使用异步运行的第三方库
- 不可变数据
- Observables

这些都是使用 OnPush 策略并配合手动提示 Angular 某些内容已更改的技术的完美候选方案。

## Observables 与 OnPush

让我们编写一个接收 Observable 作为参数的组件。每次从此 observable 接收到值时，我们都会递增一个作为组件属性的计数器。

如果我们使用常规变更检测策略，每次递增计数器时，Angular 都会触发变更检测。然而，我们将让此组件使用 OnPush 策略，而不是在每次递增时让变更检测器启动，我们只会在数字是 5 的倍数或 observable 完成时才启动它。

为了实现这一点，让我们编写我们的组件：

```
import {
  Component,
  OnInit,
  Input,
  ChangeDetectionStrategy,
  ChangeDetectorRef
} from '@angular/core';
import { Observable } from 'rxjs/Rx';

@Component({
  selector: 'app-observable-change-detection',
```

```
12 changeDetection: ChangeDetectionStrategy.OnPush,
13 template: `
14 <div>
15 <div>Total items: {{counter}}</div>
16 </div>
17 `,
18 })
19 export class ObservableChangeDetectionComponent implements OnInit {
20 @Input() items: Observable<number>;
21 counter = 0;
22
23 constructor(private changeDetector: ChangeDetectorRef) {
24 }
25
26 ngOnInit() {
27 this.items.subscribe((v) => {
28 console.log('got value', v);
29 this.counter++;
30 if (this.counter % 5 === 0) {
31 this.changeDetector.markForCheck();
32 }
33 },
34 null,
35 () => {
36 this.changeDetector.markForCheck();
37 });
38 }
39 }
```

让我们稍微拆解一下代码，以确保我们理解。首先，我们声明组件将 items 作为输入属性，并使用 OnPush 检测策略：

```
code/advanced-components/src/app/change-detection/observables-demo/observable-change-detection.component.ts

```typescript
@Component({
  selector: 'app-observable-change-detection',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div>
      <div>Total items: {{(counter)| async}}</div>
    </div>
  `
})
```
```

接下来，我们将输入属性存储在组件类的 `items` 属性上，并将另一个名为 `counter` 的属性设置为 `0`。

```
code/advanced-components/src/app/change-detection/observables-demo/observable-change-detection.component.ts

```typescript
export class ObservableChangeDetectionComponent implements OnInit {
  @Input() items: Observable<number>;
  counter = 0;
}
```
```

然后我们使用构造函数来获取组件的变更检测器：

```
code/advanced-components/src/app/change-detection/observables-demo/observable-change-detection.component.ts

```typescript
constructor(private changeDetector: ChangeDetectorRef) {
}
```
```

然后，在组件初始化期间，在 `ngOnInit` 钩子中：

### code/advanced-components/src/app/change-detection/observables-demo/observable-change-detection.component.ts

```
ngOnInit() {
    this.items.subscribe((v) => {
        console.log('got value', v);
        this.counter++;
        if (this.counter % 5 === 0) {
            this.changeDetector.markForCheck();
        }
    },
    null,
    () => {
        this.changeDetector.markForCheck();
    });
}
```

我们正在订阅 Observable。subscribe 方法接受三个回调作为参数：onNext、onError 和 onCompleted。

我们的 onNext 回调将打印出我们得到的值，然后递增计数器。最后，如果当前计数器值是 5 的倍数，我们会调用变更检测器的 markForCheck 方法。每当我们想告诉 Angular 已进行更改，因此变更检测器应该启动时，我们都会使用此方法。

然后对于 onError 回调，我们使用 null，表示我们不想处理此场景。

最后，对于 onComplete 回调，我们也触发变更检测器，以便可以显示最终计数器。

现在，让我们来看看应用程序组件代码，它将创建订阅者：

### code/advanced-components/src/app/change-detection/observables-demo/observables-demo.component.ts

```
import { Component, OnInit } from '@angular/core';
import { Observable } from 'rxjs/Rx';

@Component({
  selector: 'app-observables-demo',
  template: `
    <app-observable-change-detection
      [items]="itemObservable">
    </app-observable-change-detection>
  `
})
export class ObservablesDemoComponent implements OnInit {
  itemObservable: Observable<number>;

  constructor() { }

  ngOnInit() {
    this.itemObservable = Observable.timer(100, 100).take(101);
  }
}
```

这里的重要行如下：

```
this.itemObservable = Observable.timer(100, 100).take(101);
```

此行创建我们传递给组件 items 属性的 Observable。我们向 timer 方法传递两个参数：第一个是在生成第一个值之前要等待的毫秒数，第二个是在值之间要等待的毫秒数。因此，此 observable 将每隔 100 个值生成顺序值，永远持续下去。

由于我们不希望 observable 永远运行，因此我们使用 take 方法，仅获取前 101 个值。

当我们运行此代码时，我们会看到计数器仅在从 observer 获得每 5 个值时以及 observable 完成时才会更新，生成最终值 101：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_594_0.png)

手动触发变更检测

## 总结

Angular 为我们提供了许多可用于编写高级组件的工具。使用本章中的技术，您将能够编写几乎任何所需的组件功能。





# 测试

After spending hours, days, months on a web app you're finally ready to release it to the world. Plenty of hard work and time has been poured into it and now it's time for it to pay off... and then boom: a blocking bug shows up that prevents anyone from signing up.

花费数小时、数天甚至数月开发一个 Web 应用后，你终于准备好将其发布到全世界。大量的辛勤工作和时间都已投入其中，现在是时候收获成果了……然后砰：一个阻塞性错误出现，阻止任何人注册。

## Test driven?
## 测试驱动？

Testing can help reveal bugs before they appear, instill confidence in your web application, and makes it easy to onboard new developers into the application. There is little doubt about the power of testing amongst the world of software development. However, there is debate about how to go about it.

测试可以帮助在错误出现前发现它们，增强对 Web 应用的信心，并使新开发人员更容易上手应用程序。在软件开发领域，关于测试的威力几乎毫无疑问。然而，关于如何进行测试存在争论。

Is it better to write the tests first and then write the implementation to make those tests pass or would it be better to validate that code that we've already written is correct? It's pretty odd to think that this is a source of contention across the development community, but there is a debate that can get pretty heated as to which is the right way to handle testing.

是应该先编写测试，再编写实现代码以使测试通过，还是应该验证已经编写的代码是正确的？想到这在开发者社区中竟然是争议的来源，这很奇怪，但关于哪种是处理测试的正确方式，确实存在一场可能相当激烈的辩论。

In our experience, particularly when coming from a prototype-heavy background, we focus on building test-able code. Although your experience may differ, we have found that while we are prototyping applications, testing individual pieces of code that are likely to change can double or triple the amount of work it takes to keep them up. In contrast, we focus on building our applications in small components, keeping large amounts of functionality broken into several methods which allows us to test the functionality of a part of the larger picture. This is what we mean when we say testable code.

根据我们的经验，尤其是来自原型驱动背景时，我们专注于构建可测试的代码。虽然你的经验可能不同，但我们发现，在原型化应用程序时，测试那些可能会更改的单个代码片段可能会使维护工作量增加一倍甚至三倍。相比之下，我们专注于将应用程序构建为小型组件，将大量功能拆分为多个方法，这样我们就可以测试大图中某个部分的功能。这就是我们所说的可测试代码的含义。

> An alternative methodology to prototyping (and then testing after) is called “Red-Green-Refactor”. The idea is that you write your tests first and they fail (red) because you haven’t written any code yet. Only after you have failing tests do you go on to write your implementation code until it all passes (green).

> 原型化（然后再测试）的一种替代方法论称为“红绿重构”。其理念是：你先编写测试，它们会失败（红色），因为你还没有编写任何代码。只有在有失败的测试之后，你才会继续编写实现代码，直到全部通过（绿色）。

Of course, the decision of *what* to test is up to you and your team, however we'll focus on *how* to test your applications in this chapter.

当然，测试*什么*的决定权在你和你的团队，不过本章我们将重点介绍*如何*测试你的应用程序。

## End-to-end vs. Unit Testing
## 端到端测试 vs. 单元测试

There are two major ways to test your applications: *end-to-end testing* or *unit testing*.

测试应用程序主要有两种方式：*端到端测试*或*单元测试*。

If you take a top-down approach on testing you write tests that see the application as a “black box” and you interact with the application like a user would and evaluate if the app seems to work from the “outside”. This top-down technique of testing is called *End to End testing*.

如果你在测试中采用自上而下的方法，你会编写将应用程序视为“黑盒”的测试，像用户一样与应用程序交互，并评估应用程序从“外部”看起来是否正常工作。这种自上而下的测试技术称为*端到端测试*。

> In the Angular world, the tool that is mostly used is called Protractor 133. Protractor is a tool that opens a browser and interacts with the application, collecting results, to check whether the testing expectations were met.

> 在 Angular 世界中，最常用的工具称为 Protractor 133。Protractor 是一个打开浏览器并与应用程序交互、收集结果的工具，以检查是否满足了测试预期。

The second testing approach commonly used is to isolate each part of the application and test it in isolation. This form of testing is called *Unit Testing*.

另一种常用的测试方法是隔离应用程序的每个部分并单独进行测试。这种形式的测试称为*单元测试*。

In Unit Testing we write tests that provide a given input to a given aspect of that unit and evaluate the output to make sure it matches our expectations.

在单元测试中，我们编写为单元的某个特定方面提供给定输入的测试，并评估输出以确保其符合我们的预期。

In this chapter we’re going to be covering how to **unit test** your Angular apps.

在本章中，我们将介绍如何**单元测试**你的 Angular 应用程序。

## Testing Tools
## 测试工具

In order to test our apps, we’ll use two tools: Jasmine and Karma.

为了测试我们的应用程序，我们将使用两个工具：Jasmine 和 Karma。

### Jasmine
### Jasmine

Jasmine 134 is a behavior-driven development framework for testing JavaScript code.

Jasmine 134 是一个用于测试 JavaScript 代码的行为驱动开发框架。

Using Jasmine, you can set expectations about what your code should do when invoked.

使用 Jasmine，你可以设置关于代码被调用时应该做什么的预期。

For instance, let's assume we have a sum function on a Calculator object. We want to make sure that adding 1 and 1 results in 2. We could express that test (also called a _spec_, by writing the following code:

例如，假设我们有一个 Calculator 对象上的 sum 函数。我们想确保 1 加 1 的结果是 2。我们可以通过编写以下代码来表达该测试（也称为 _规范_，：

```
describe('Calculator', () => it('sums 1 and 1 to 2', () => { var calc = new Calculator(); expect(calc.sum(1, 1)).toEqual(2); }););
```

One of the nice things about Jasmine is how readable the tests are. You can see here that we expect the calc.sum operation to equal 2.

Jasmine 的一个好处是测试非常易读。你可以在这里看到，我们期望 calc.sum 操作等于 2。

We organize our tests with describe blocks and it blocks.

我们使用 describe 块和 it 块来组织测试。

Normally we use describe for each logical unit we're testing and inside that we use one it for each expectation you want to assert. However, this isn't a hard and fast rule. You'll often see an it block contain several expectations.

通常，我们为每个正在测试的逻辑单元使用 describe，并在其中为每个要断言的预期使用一个 it。然而，这不是一条硬性规则。你经常会看到一个 it 块包含多个预期。

On the Calculator example above we have a very simple object. For that reason, we used one describe block for the whole class and one it block for each method.

在上面的 Calculator 示例中，我们有一个非常简单的对象。因此，我们为整个类使用了一个 describe 块，为每个方法使用了一个 it 块。

This is not the case most of the times. For example, methods that produce different outcomes depending on the input will probably have more than one it block associated. On those cases, it's perfectly fine to have nested describes: one for the object and one for each method, and then different assertions inside individual it blocks.

大多数情况下并非如此。例如，根据输入产生不同结果的方法可能会关联多个 it 块。在这种情况下，嵌套 describes 是完全可以的：一个用于对象，一个用于每个方法，然后在单独的 it 块中包含不同的断言。

We'll be looking at a lot of describe and it blocks throughout this chapter, so don't worry if it isn't clear when to use one vs. the other. We'll be showing lots of examples.

在本章中，我们将看到大量的 describe 和 it 块，所以如果不清楚何时使用哪一个，请不要担心。我们将展示大量示例。

For more information about Jasmine and all its syntax, check out the Jasmine documentation page 133.

有关 Jasmine 及其所有语法的更多信息，请查看 Jasmine 文档页面 133。

### Karma
### Karma

With Jasmine we can describe our tests and their expectations. Now, in order to actually run the tests we need to have a browser environment.

使用 Jasmine，我们可以描述测试及其预期。现在，为了实际运行测试，我们需要一个浏览器环境。

That's where Karma comes in. Karma allows us to run JavaScript code within a browser like Chrome or Firefox, or on a headless browser (or a browser that doesn't expose a user interface) like PhantomJS.

Karma 就派上用场了。Karma 允许我们在 Chrome 或 Firefox 等浏览器中运行 JavaScript 代码，或者在无头浏览器（即不公开用户界面的浏览器）如 PhantomJS 上运行。

## Writing Unit Tests
## 编写单元测试

Our main focus on this section will be to understand how we write unit tests against different parts of our Angular apps.

本节的主要重点是了解如何针对 Angular 应用程序的不同部分编写单元测试。

We're going to learn to test Services, Components, HTTP requests and more. Along the way we're also going to see a couple of different techniques to make our code more testable.

我们将学习如何测试 Services、Components、HTTP 请求等。在此过程中，我们还将看到几种使代码更具可测试性的不同技术。

### Angular Unit testing framework
### Angular 单元测试框架

Angular provides its own set of classes that build upon the Jasmine framework to help writing unit testing for the framework.

Angular 提供了一套基于 Jasmine 框架构建的类，以帮助为框架编写单元测试。

The main testing framework can be found on the @angular/core/testing package. (Although, for testing components we'll use the @angular/compiler/testing package and @angular/platform-browser/testing for some other helpers. But more on that later.)

主要测试框架位于 @angular/core/testing 包中。（虽然，对于测试组件，我们将使用 @angular/compiler/testing 包和 @angular/platform-browser/testing 包来获取一些其他帮助程序。但这部分内容稍后再讨论。）

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_598_0.png)

> If this is your first time testing Angular I want to prepare you for something: When you write tests for Angular, there is a bit of setup.

> 如果这是你第一次测试 Angular，我要让你有所准备：当你为 Angular 编写测试时，需要一些设置。

For instance, when we have dependencies to inject, we often manually configure them. When we want to test a component, we have to use testing-helpers to initialize them. And when we want to test routing, there are quite a few dependencies we need to structure.

例如，当我们有要注入的依赖项时，我们通常会手动配置它们。当我们想要测试组件时，我们必须使用 testing-helpers 来初始化它们。当我们想要测试路由时，我们需要构建相当多的依赖项。

If it feels like there is a lot of setup, don't worry: you'll get the hang of it and find that the setup doesn't change that much from project to project. Besides, we'll walk you through each step in this chapter.

如果感觉设置很多，请不要担心：你会逐渐掌握它，并发现设置在不同项目之间变化不大。此外，我们将在本章中逐步引导你完成每个步骤。

As always, you can find all of the sample code for this chapter in the code download. Looking over the code directly in your favorite editor can provide a good overview of the details we cover in this chapter. We'd encourage you to keep the code open as you go through this chapter.

一如既往，你可以在代码下载中找到本章的所有示例代码。直接在你喜欢的编辑器中查看代码，可以很好地概述本章涵盖的细节。我们鼓励你在阅读本章时保持代码打开。

## Setting Up Testing
## 设置测试

Earlier in the Routing Chapter we created an application for searching for music. In this chapter, let's write tests for that application.

在路由章节中，我们创建了一个用于搜索音乐的应用程序。在本章中，让我们为该应用程序编写测试。

Karma requires a configuration in order to run. So the first thing we need to do to setup Karma is to create a karma.conf.js file.

Karma 需要配置才能运行。因此，设置 Karma 的第一件事是创建一个 karma.conf.js 文件。

Let's create a karma.conf.js file on the root path of our project, like so:

让我们在项目根路径下创建一个 karma.conf.js 文件，如下所示：

```
code/routes/music/karma.conf.js

// Karma configuration file, see link for more information
// https://karma-runner.github.io/1.0/config/configuration-file.html

module.exports = function(config) {
  let configuration = {
    basePath: '',
    frameworks: ['jasmine', '@angular-devkit/build-angular'],
    plugins: [
      require('karma-jasmine'),
      require('karma-chrome-launcher'),
      require('karma-jasmine-html-reporter'),
      require('karma-coverage-istanbul-reporter'),
      require('@angular-devkit/build-angular/plugins/karma')
    ],
    client: {
      clearContext: false // leave Jasmine Spec Runner output visible in browser
    },
    coverageIstanbulReporter: {
      dir: require('path').join(__dirname, './coverage'),
      reports: ['html', 'lcovonly'],
      fixWebpackSourcePaths: true
    },
    reporters: ['progress', 'kjhtml'],
    port: 9876,
    colors: true,
    logLevel: config.LOG_INFO,
  };
```



autoWatch: true,
browsers: ['Chrome'],
singleRun: false
};
if (process.env.TRAVIS) {
  configuration.customLaunchers = {
    Chrome_travis_ci: {
      base: 'Chrome',
      flags: ['--no-sandbox']
    }
  };
  configuration.browsers = ['Chrome_travis_ci'];
}
config.set(configuration);
});

目前不用太担心这个文件的内容，只需记住关于它的几点：

- 将 PhantomJS 设置为目标测试浏览器；
- 使用 Jasmine karma 框架进行测试；
- 使用名为 test.bundle.js 的 WebPack 包，它基本上封装了我们所有的测试和应用代码；

下一步是创建一个新的 test 文件夹来存放我们的测试文件。

```
mkdir test
```

## 测试服务和 HTTP

Angular 中的服务最初只是普通类。从某种意义上说，这使得我们的服务易于测试，因为有时我们可以直接测试它们，而无需使用 Angular。

Karma 配置完成后，让我们开始测试 SpotifyService 类。如果我们记得，这个服务通过与 Spotify API 交互来检索专辑、曲目和艺术家信息。

在 test 文件夹内，让我们创建一个 service 子文件夹，所有服务测试都将放在那里。最后，让我们在其中创建第一个测试文件，名为 spotify.service.spec.ts。

现在我们可以开始组装这个测试文件了。首先要做的是从 @angular/core/Testing 包导入测试辅助工具：

```
code/routes/music/src/app/spotify.service.spec.ts

1 import { inject, fakeAsync, tick, TestBed } from "@angular/core/testing";
```

接下来，我们将导入另外几个类：

```
code/routes/music/src/app/spotify.service.spec.ts

2 import {
3   HttpTestingController,
4   HttpClientTestingModule
5 } from "@angular/common/http/testing";
6 import {
7   HttpClient,
8   HttpBackend,
9   HttpRequest,
10  HttpResponse,
11  HttpHandler
12 } from "@angular/common/http";
```

由于我们的服务使用 HTTP 请求，我们将从 @angular/common/http/testing 包导入 HttpTestingController 类。这个类将帮助我们设置期望并验证 HTTP 请求。

我们需要导入的最后一件事是我们要测试的类：

```
code/routes/music/src/app/spotify.service.spec.ts

14 import { SpotifyService } from "./spotify.service";
```

## HTTP 注意事项

我们现在就可以开始编写测试，但在每次测试执行期间，我们都会调用并访问 Spotify 服务器。这远非理想，原因有二：

- HTTP 请求相对较慢，随着我们的测试套件增长，我们会发现运行所有测试所需的时间越来越长。
- Spotify 的 API 有配额，如果我们整个团队都在运行测试，我们可能会不必要地耗尽 API 调用资源。
- 如果我们离线，或者 Spotify 停机或无法访问，我们的测试就会开始失败，即使我们的代码在技术上是正确的。

编写单元测试时，这是一个很好的提示：在测试前隔离一切你无法控制的东西。

在我们的例子中，这个部分就是 Spotify 服务。解决方案是，我们将用表现类似但 **不会访问真实 Spotify 服务器** 的东西来替换 HTTP 请求。

在测试领域，这被称为对依赖进行 **模拟**。有时也被称为对依赖进行 **存根**。

> 你可以阅读这篇文章来了解 Mocks 和 Stubs 之间的区别：Mocks are not Stubs 136

让我们假设我们正在编写依赖于给定 Car 类的代码。

这个类有一堆方法：你可以启动一个汽车实例，停止它，停放它，并获取该汽车的 getSpeed。

让我们看看如何使用存根和模拟来编写依赖于此类的测试。

## 存根

存根是我们即时创建的对象，具有依赖项的一部分行为。

让我们编写一个仅与类的 start 方法交互的测试。

你可以即时创建该 Car 类的存根，并将其注入到你正在测试的类中：

```
describe("Speedtrap", function() {
  it("tickets a car at more than 60mph", function() {
    var stubCar = {
      getSpeed: function() {
        return 61;
      }
    };

    var speedTrap = new SpeedTrap(stubCar);
    speedTrap.ticketCount = 0;
    speedTrap.checkSpeed();
    expect(speedTrap.ticketCount).toEqual(1);
  });
});
```

这将是使用存根的典型情况，我们可能只会在该测试中局部使用它。

## 模拟

在我们的例子中，模拟将是对象的更完整表示，它会覆盖依赖项的部分或全部行为。模拟可以，并且大多数时候会被我们套件中的多个测试重复使用。

它们有时也会用来断言给定的方法是按预期方式被调用的。

我们 Car 类的一个模拟版本示例如下：

```
class MockCar {
  startCallCount: number = 0;

  start() {
    this.startCallCount++;
  }
}
```

它可以用来编写另一个这样的测试：

```
describe("CarRemote", function() {
  it("starts the car when the start key is held", function() {
    var car = new MockCar();
    var remote = new CarRemote();
    remote.holdButton("start");
    expect(car.startCallCount).toEqual(1);
  });
});
```

模拟和存根之间最大的区别在于：

- 存根提供功能子集并带有“手动”行为覆盖，而
- 模拟通常设置期望并验证某些方法是否被调用

## HttpClient HttpTestingController

有了这些背景知识，让我们回到编写服务测试代码。

每次运行测试时都与实际 Spotify 服务交互是个糟糕的主意，但幸运的是，Angular 为我们提供了一种使用 HttpTestingController 创建假 HTTP 调用的方法。

这个类可以注入到 HttpClient 实例中，让我们控制 HTTP 交互的行为方式。我们可以以多种不同的方式进行干预和断言：我们可以手动设置响应，模拟 HTTP 错误，并添加期望，例如断言请求的 URL 是否符合我们的要求，提供的请求参数是否正确，等等。

这里的想法是，我们将为代码提供一个“假”的 HttpClient 库。这个“假”库在代码看来将是真正的 HttpClient 库：所有方法都匹配，它会返回响应等等。但是，我们实际上不会发出请求。

事实上，除了不发出请求之外，我们的 HttpTestingController 实际上还允许我们设置期望并监视我们期望的行为。

## TestBed.configureTestingModule 和 Providers

当我们测试 Angular 应用时，需要确保配置用于此测试的顶级 NgModule。这样做时，我们可以配置 providers、声明组件并导入其他模块：就像使用 NgModules 时一样。

有时在测试 Angular 代码时，我们会手动设置注入。这很好，因为它让我们对实际测试的内容有更多控制。

因此，在测试 HttpClient 请求时，我们不想注入“真实”的 HttpClient 类，而是想注入一个看起来像 HttpClient，但实际上会拦截请求并返回我们配置的响应的东西。

为了做到这一点，我们创建一个内部使用 HttpTestingController 的 HttpClient 类版本。

为了做到这一点，我们在 beforeEach 钩子中使用 TestBed.configureTestingModule。这个钩子接受一个回调函数，在每个测试运行前被调用，这为我们提供了配置替代类实现的绝佳机会。

```
code/routes/music/src/app/spotify.service.spec.ts
16 describe("SpotifyService", () => {
17   beforeEach(() => {
18     TestBed.configureTestingModule({
19       imports: [HttpClientTestingModule],
20       providers: [SpotifyService]
21     });
22   });
```

请注意，TestBed.configureTestingModule 接受 providers 键中的一个 providers 数组，供测试注入器使用。

## 测试 getTrack

现在，在为服务编写测试时，我们想验证我们是否调用了正确的 URL。

如果你有一段时间没有查看 Routing 章节中的音乐示例，可以在此处找到此示例的代码





让我们为 getTrack 方法编写一个测试：

```
code/routes/music/src/app/spotify.service.ts

42 getTrack(id: string): Observable<any> {
43 return this.query(`/tracks/${id}`);
44 }
```

如果你还记得该方法的工作原理，它使用 query 方法，该方法根据接收到的参数构建 URL：

```
code/routes/music/src/app/spotify.service.ts

18 query(URL: string, params?: Array<string>): Observable<any> {
19 let queryURL = `${SpotifyService.BASE_URL}${URL}`;
20 if (params) {
21 queryURL = `${queryURL}?${params.join("&")}`;
22 }
23 const apiKey = environment.spotifyApiKey;
24 const headers = new HttpHeaders({
25 Authorization: `Bearer ${apiKey}`
26 });
27 const options = {
28 headers: headers
29 };
30
31 return this.http.request("GET", queryURL, options);
32 }
```

由于我们传递的是 /tracks/${id}，我们假设在调用 getTrack('TRACK_ID') 时，预期的 URL 将是 https://api.spotify.com/v1/tracks/TRACK_ID。

编写此测试的方法如下：

```
describe("getTrack", () => {
it("retrieves using the track ID", inject(
    [SpotifyService, HttpTestingController],
    fakeAsync((spotifyService, mockBackend) => {
    var res;
    mockBackend.connections.subscribe(c => {
    expect(c.request.url).toBe(
    "https://api.spotify.com/v1/tracks/TRACK_ID"
    );
    let response = new ResponseOptions({ body: { "name": "felipe" } });
    c.mockRespond(new Response(response));
    });
    spotifyService.getTrack("TRACK_ID").subscribe(_res => {
    res = _res;
    });
    tick();
    expect(res.name).toBe("felipe");
    });
    }));
});
```

乍一看这似乎有很多内容需要理解，所以让我们将其分解一下：

每次编写带有依赖项的测试时，我们都需要请求 Angular 注入器提供这些类的实例。为此，我们使用：

```
inject([Class1, /* ..., */ ClassN], (instance1, /* ..., */ instanceN) => {
// ... testing code ...
});
```

当你测试返回 Promise 或 RxJS Observable 的代码时，可以使用 fakeAsync 辅助函数，将该代码视为同步代码进行测试。这样，在调用 tick() 后，Promise 会立即完成，Observable 也会立即收到通知。

因此，在这段代码中：

```
inject(
  [SpotifyService, HttpTestingController],
  fakeAsync((spotifyService, mockBackend) => {
    // ... testing code ...
  })
);
```

我们得到了两个变量：spotifyService 和 mockBackend。第一个是 SpotifyService 的具体实例，第二个是 HttpTestingController 类的实例。请注意，内部函数的参数（spotifyService, mockBackend）是 inject 函数第一个参数数组中指定的类（SpotifyService 和 HttpTestingController）的注入项。

我们还在 fakeAsync 内部运行，这意味着当调用 tick() 时，异步代码将以同步方式执行。

现在我们已经为测试设置好了注入项和上下文，可以开始编写“真正的”测试了。我们首先声明一个 res 变量，它最终将接收 HTTP 调用的响应。接下来，我们订阅 mockBackend.connections：

```
var res;
mockBackend.connections.subscribe(c => { ... });
```

在这里，我们表示每当 mockBackend 中有新连接进入时，我们都希望收到通知（例如，调用此函数）。

我们希望验证 SpotifyService 是否在给定 track id TRACK_ID 时调用了正确的 URL。因此，我们指定一个期望，即 URL 应该符合我们的预期。我们可以通过 c.request.url 从连接 c 中获取 URL。因此，我们设置一个期望，即 c.request.url 应该是字符串 'https://api.spotify.com/v1/tracks/TRACK_ID'：

```
expect(c.request.url).toBe('https://api.spotify.com/v1/tracks/TRACK_ID');
```

运行测试时，如果请求 URL 不匹配，则测试将失败。

现在我们已经收到了请求并验证了它是正确的，我们需要构建一个响应。我们通过创建一个新的 ResponseOptions 实例来实现这一点。在这里，我们指定它将返回 JSON 字符串：{“name”: “felipe”} 作为响应的正文。

```
let response = new ResponseOptions({ body: { "name": "felipe" } });
```

最后，我们告诉连接将响应替换为一个包装了我们创建的 ResponseOptions 实例的 Response 对象：

```
c.mockRespond(new Response(response));
```

这里有一点值得注意，即你在 subscribe 中的回调函数可以随你希望的那样复杂。你可以根据 URL、查询参数或任何可以从请求对象中读取的内容等，编写条件逻辑。

这使我们能够为代码可能遇到的几乎每种可能场景编写测试。

现在我们已经准备好调用 getTrack 方法，并将 TRACK_ID 作为参数传递，同时在 res 变量中跟踪响应：

```
spotifyService.getTrack("TRACK_ID").subscribe(res => {
  res = res;
});
```

如果我们在此处结束测试，我们将一直等待 HTTP 调用发出且响应完成后，回调函数才会被触发。这还会发生在不同的执行路径上，我们需要编排代码来同步事情。幸运的是，使用 fakeAsync 解决了这个问题。我们只需调用 tick()，就像魔法一样，我们的异步代码就会被执行：

```
tick();
```

我们现在进行最后一次检查，以确保我们设置的响应就是我们收到的响应：

```
expect(res.name).toBe("felipe");
```

仔细想想，这个服务中所有方法的代码都非常相似。因此，让我们将用于设置 URL 期望的代码片段提取到一个名为 expectURL 的函数中：

## code/routes/music/src/app/spotify.service.spec.ts

```
function expectURL(backend: HttpTestingController, url: string) {
  const testRequest = backend.expectOne(url);
  testRequest.flush({ name: "felipe" });
  return testRequest;
}
```

按照同样的思路，为 getArtist 和 getAlbum 方法创建类似的测试应该非常简单：

## code/routes/music/src/app/spotify.service.spec.ts

```
describe("getArtist", () => {
  it("retrieves using the artist ID", inject(
    [SpotifyService, HttpTestingController],
    fakeAsync((svc, backend) => {
      let res;
      svc.getArtist("ARTIST_ID").subscribe(_res => {
        res = _res;
      });
      expectURL(backend, "https://api.spotify.com/v1/artists/ARTIST_ID");
      tick();
      expect(res.name).toBe("felipe");
    }));
  });
});
describe("getAlbum", () => {
  it("retrieves using the album ID", inject(
    [SpotifyService, HttpTestingController],
    fakeAsync((svc, backend) => {
      let res;
      svc.getAlbum("ALBUM_ID").subscribe(_res => {
        res = _res;
      });
      expectURL(backend, "https://api.spotify.com/v1/albums/ALBUM_ID");
      tick();
      expect(res.name).toBe("felipe");
    }));
  });
});
```

现在 searchTrack 略有不同：它不调用 query，而是使用 search 方法：

```
code/routes/music/src/app/spotify.service.ts

38 searchTrack(query: string): Observable<any> {
39   return this.search(query, "track");
40 }
```

然后 search 以 /search 作为第一个参数，并将包含 q=<query> 和 type=track 的数组作为第二个参数调用 query：

```
code/routes/music/src/app/spotify.service.ts

34 search(query: string, type: string): Observable<any> {
35   return this.query("/search", [`q=${query}`, `type=${type}`]);
36 }
```

最后，query 会将参数转换为带查询字符串的 URL 路径。因此，我们预期调用的 URL 现在以 /search?q=<query>&type=track 结尾。

现在让我们编写 searchTrack 的测试，考虑到我们上面学到的内容：

```
code/routes/music/src/app/spotify.service.spec.ts

79 describe("searchTrack", () => {
80   it("searches type and term", inject(
81     [SpotifyService, HttpTestingController],
82     fakeAsync((svc, backend) => {
83       let res;
84       svc.searchTrack("TERM").subscribe(_res => {
85         res = _res;
86       });
87
88       expectURL(
89         backend,
90         "https://api.spotify.com/v1/search?q=TERM&type=track"
91       );
92       tick();
93       expect(res.name).toBe("felipe");
94     }));
95   });
```


这个测试最终也与我们迄今编写的测试非常相似。让我们回顾一下这个测试的作用：

- 它通过在启动新 HTTP 连接时添加回调来挂钩 HTTP 生命周期
- 它为连接预期使用的 URL（包括查询类型和搜索词）设置预期
- 它调用我们正在测试的方法 searchTrack
- 然后它告诉 Angular 完成所有挂起的异步调用
- 最后它断言我们得到了预期的响应

本质上，测试服务时我们的目标应该是：

- 1. 使用存根或模拟对象隔离所有依赖项
- 2. 对于异步调用，使用 fakeAsync 和 tick 确保它们已完成
- 3. 调用你正在测试的服务方法
- 4. 断言方法返回的值与我们预期的相符

现在让我们继续讨论通常使用服务的类：组件。

## 测试路由到组件

测试组件时，我们可以：

- 1. 编写从外部与组件交互的测试，传入属性并检查标记受到的影响，或者
- 2. 测试单个组件方法及其输出。

这些测试策略分别称为黑盒测试和白盒测试。在本节中，我们将看到两者的结合。

我们将首先为 ArtistComponent 类编写测试，这是我们拥有的较简单的组件之一。这组初始测试将测试组件的内部，因此属于白盒测试类别。

在深入之前，让我们回顾一下 ArtistComponent 的作用：

在类构造函数中，我们首先要做的是从 routeParams 集合中检索 id：

```
code/routes/music/src/app/artist/artist.component.ts

constructor(private route: ActivatedRoute, private spotify: SpotifyService,
    private location: Location) {
    route.params.subscribe(params => { this.id = params['id']; });
}
```

有了这个，我们就遇到了第一个障碍。在没有可用运行路由器的情况下，我们如何检索路由的 ID？

### 创建用于测试的路由器

请记住，在 Angular 中编写测试时，我们会手动配置许多被注入的类。路由（以及测试组件）有大量我们需要注入的依赖项。话虽如此，一旦配置完成，它就不是我们经常更改的东西，而且使用起来非常简单。

编写测试时，使用 beforeEach 配合 TestBed.configureTestingModule 来设置可注入的依赖项通常很方便。在测试我们的 ArtistComponent 时，我们将创建一个自定义函数来创建和配置用于测试的路由器：

```
code/routes/music/src/app/artist/artist.component.spec.ts

describe('ArtistComponent', () => {
    beforeEach(async(() => {
        configureMusicTests();
    }));
});
```

我们在辅助文件 MusicTestHelpers.ts 中定义 configureMusicTests。现在让我们看看它。

以下是 configureMusicTests 的实现。别担心，我们会逐部分解释：

```
code/routes/music/src/app/test/test.module.ts

export function configureMusicTests() {
  const mockSpotifyService: MockSpotifyService = new MockSpotifyService();

  TestBed.configureTestingModule({
    imports: [
      // TODO RouterTestingModule.withRoutes coming soon
      RouterTestingModule,
      TestModule
    ],
    providers: [
      mockSpotifyService.getProviders(),
      {
        provide: ActivatedRoute,
        useFactory: (r: Router) => r.routerState.root, deps: [Router]
      }
    ]
  });
}
```

我们首先创建一个 MockSpotifyService 的实例，我们将使用它来模拟 SpotifyService 的实际实现。

接下来，我们使用一个名为 TestBed 的类并调用 configureTestingModule。TestBed 是 Angular 自带的辅助库，用于简化测试。

在此示例中，TestBed.configureTestingModule 用于配置用于测试的 NgModule。您可以看到我们将一个 NgModule 配置作为参数提供，其中包含：

- imports 和
- providers

在我们的 imports 中，我们导入：

- RouterTestingModule，并使用我们的 routerConfig 对其进行配置——这会配置用于测试的路由
- TestModule —— 即声明我们将测试的所有组件的 NgModule（有关完整详细信息，请参阅 MusicTestHelpers.ts）

在 providers 中：

- 我们提供 MockSpotifyService（通过 mockSpotifyService.getProviders()）
- 以及 ActivatedRoute

让我们更仔细地看看这些，从 Router 开始。

#### Router

我们还没有讨论过的一件事是测试时我们想使用哪些路由。做这件事有很多不同的方法。首先，我们来看看这里在做什么：

```
code/routes/music/src/app/test/test.module.ts

32 @Component({
33   selector: 'blank-cmp',
34   template: ''
35 })
36 export class BlankCmp {
37 }
38
39 @Component({
40   selector: 'root-cmp',
41   template: '<router-outlet></router-outlet>'
42 })
43 export class RootCmp {
44 }
45
46 export const routerConfig: Routes = [
47   { path: '', component: BlankCmp },
48   { path: 'search', component: SearchComponent },
49   { path: 'artists/:id', component: ArtistComponent },
50   { path: 'tracks/:id', component: TrackComponent },
51   { path: 'albums/:id', component: AlbumComponent }
52 ];
```

在这里，对于空 URL，我们没有像在实际路由器配置中那样进行重定向，而是直接使用 BlankCmp。

当然，如果您想使用与顶层应用中相同的 RouterConfig，只需将其导出到某个位置并在此处导入即可。

如果您有一个更复杂的场景，需要测试大量不同的路由配置，您甚至可以向 musicTestProviders 函数接受一个参数，每次使用新的路由配置。

这里有很多可能性，您需要选择最适合您团队的方案。此配置适用于路由相对静态且一个配置适用于所有测试的情况。

现在我们拥有了所有依赖项，创建新的 Router 并在其上调用 r.initialNavigation()。

#### ActivatedRoute

ActivatedRoute 服务跟踪“当前路由”。它将 Router 本身作为依赖项，因此我们将其放在 deps 中并注入它。

#### MockSpotifyService

之前我们通过模拟支持它的 HTTP 库来测试我们的 SpotifyService。在这里，我们将模拟整个服务本身。让我们看看如何模拟此服务或任何服务。

#### 模拟依赖项

如果您查看 music/test 内部，会找到一个 mocks/spotify.ts 文件。让我们看看：

```
code/routes/music/src/app/test/spotify.service.mock.ts

import { SpyObject } from './test.helpers';
import { SpotifyService } from './../spotify_service';

export class MockSpotifyService extends SpyObject {
  getAlbumSpy;
  getArtistSpy;
  getTrackSpy;
  searchTrackSpy;
  mockObservable;
  fakeResponse;
}
```

在这里，我们声明 MockSpotifyService 类，它将是真实 SpotifyService 的模拟版本。这些实例变量将充当 *间谍*。

##### 间谍

间谍是一种特定的模拟对象类型，为我们提供两个好处：

- 1. 我们可以模拟返回值，以及
- 2. 统计方法被调用的次数以及使用了哪些参数。

为了在 Angular 中使用间谍，我们使用内部 SpyObject 类（Angular 用它来测试自身）。

您可以通过即时创建新的 SpyObject 来声明类，也可以让模拟类继承自 SpyObject，就像我们在代码中所做的那样。

继承或使用此类带来的好处是 spy 方法。spy 方法允许我们覆盖方法并强制返回值（以及观察并确保方法被调用）。我们在类构造函数中使用 spy：

```
code/routes/music/src/app/test/spotify.service.mock.ts

constructor() {
    super(SpotifyService);
    this.fakeResponse = null;
    this.getAlbumSpy = this.spy('getAlbum').and.returnValue(this);
    this.getArtistSpy = this.spy('getArtist').and.returnValue(this);
    this.getTrackSpy = this.spy('getTrack').and.returnValue(this);
    this.searchTrackSpy = this.spy('searchTrack').and.returnValue(this);
}
```

构造函数的第一行调用 SpyObject 构造函数，传递我们正在模拟的具体类。调用 super(...) 是可选的，但当您这样做时，模拟类将继承所有具体类方法，因此您可以覆盖正在测试的部分。

如果您好奇 SpyObject 的实现方式，可以在 angular/angular 仓库中查看，文件位于 /modules/angular2/src/testing/testing_internal.ts

调用 super 之后，我们正在初始化 fakeResponse 字段，稍后我们会将其设为 null。

接下来，我们声明将替换具体类方法的间谍。拥有对它们的引用在编写测试时设置预期和模拟响应会很有帮助。

当我们在 ArtistComponent 中使用 SpotifyService 时，实际的 getArtist 方法返回一个 Observable，而我们从组件中调用的方法是 subscribe 方法：


```
code/routes/music/src/app/artist/artist.component.ts

27 ngOnInit(): void {
28   this.spotify
29     .getArtist(this.id)
30     .subscribe((res: any) => this.renderArtist(res));
31 }
```

但是，在我们的模拟服务中，我们要做一些棘手的事情：不是从 getArtist 返回一个 observable，而是返回 this，即 MockSpotifyService 本身。这意味着上面的 this.spotify.getArtist(this.id) 的返回值将是 MockSpotifyService。

不过，这样做有一个问题：我们的 ArtistComponent 期望在 Observable 上调用 subscribe。为了解决这个问题，我们将在 MockSpotifyService 上定义 subscribe：

```
code/routes/music/src/app/test/spotify.service.mock.ts

22 subscribe(callback) {
23   callback(this.fakeResponse);
24 }
```

现在当在我们的模拟对象上调用 subscribe 时，我们会立即调用回调函数，使异步调用同步发生。

你还会注意到，我们使用 this.fakeResponse 调用回调函数。这引出了下一个方法：

```
code/routes/music/src/app/test/spotify.service.mock.ts

26 setResponse(json: any): void {
27   this.fakeResponse = json;
28 }
```

这个方法并没有替换具体服务上的任何内容，而是一个辅助方法，用于允许测试代码设置给定的响应（该响应本来会来自具体类上的服务），并以此模拟不同的响应。

```
code/routes/music/src/app/test/spotify.service.mock.ts

30 getProviders(): Array<any> {
31     return [{ provide: SpotifyService, useValue: this }];
```

这个最后的方法是一个辅助方法，用于在 TestBed.configureTestingModule 的 providers 中使用，就像我们稍后在编写组件测试时会看到的那样。

下面是我们的 MockSpotifyService 的完整样子：

```
code/routes/music/src/app/test/spotify.service.mock.ts

1 import {SpyObject} from './test.helpers';
2 import {SpotifyService} from '../spotify.service';
3 
4 export class MockSpotifyService extends SpyObject {
5   getAlbumSpy;
6   getArtistSpy;
7   getTrackSpy;
8   searchTrackSpy;
9   mockObservable;
10  fakeResponse;
11 
12  constructor() {
13    super(SpotifyService);
14 
15    this.fakeResponse = null;
16    this.getAlbumSpy = this.spy('getAlbum').and.returnValue(this);
17    this.getArtistSpy = this.spy('getArtist').and.returnValue(this);
18    this.getTrackSpy = this.spy('getTrack').and.returnValue(this);
19    this.searchTrackSpy = this.spy('searchTrack').and.returnValue(this);
20  }
21 
22  subscribe(callback) {
23    callback(this.fakeResponse);
24  }
25 
26  setResponse(json: any): void {
27    this.fakeResponse = json;
28  }
29 
30 getProviders(): Array<any> {
31   return [{ provide: SpotifyService, useValue: this }];
```

## 回到测试代码

现在我们已经控制了所有依赖项，编写测试变得更加容易。让我们为我们的 ArtistComponent 编写测试。

和往常一样，我们从导入开始：

```
code/routes/music/src/app/artist/artist.component.spec.ts

import {
  async,
  ComponentFixture,
  TestBed,
  inject,
  fakeAsync,
} from '@angular/core/testing';
import { Router } from '@angular/router';
import { Location } from '@angular/common';
import {
  advance,
  createRoot,
  RootCmp,
  configureMusicTests
} from './../test/test.module';

import { MockSpotifyService } from './../test/spotify.service.mock';
import { SpotifyService } from '../spotify.service';
import { ArtistComponent } from './artist.component';
```

接下来，在开始描述我们的测试之前，我们需要 configureMusicTests 以确保可以在每个测试中访问我们的 musicTestProviders：

```
code/routes/music/src/app/artist/artist.component.spec.ts

describe('ArtistComponent', () => {
  beforeEach(async(() => {
    configureMusicTests();
  }));
});
```

接下来，我们将编写一个测试，涵盖组件初始化期间发生的所有情况。首先，让我们重新审视一下我们的 ArtistComponent 初始化时会发生什么：

```
code/routes/music/src/app/artist/artist.component.ts

export class ArtistComponent implements OnInit {
  id: string;
  artist: Object;
  constructor(private route: ActivatedRoute, private spotify: SpotifyService,
    private location: Location) {
    route.params.subscribe(params => { this.id = params['id']; });
  }
  ngOnInit(): void {
    this.spotify
      .getArtist(this.id)
      .subscribe((res: any) => this.renderArtist(res));
  }
}
```

请记住，在创建组件期间，我们使用 route.params 来检索当前路由的 id 参数，并将其存储在类的 id 属性上。

当组件初始化时，Angular 会触发 ngOnInit（因为我们声明该组件实现了 OnInit）。然后我们使用 SpotifyService 来检索接收到的 id 对应的艺术家，并订阅返回的 observable。当艺术家最终被检索到时，我们会调用 renderArtist 并传递艺术家数据。

这里的一个重要思想是，我们使用依赖注入来获取 SpotifyService，但请记住，我们创建了一个 MockSpotifyService！

因此，为了测试这种行为，让我们：

- 1. 使用我们的路由器导航到 ArtistComponent，这将初始化组件

- 2. 检查我们的 MockSpotifyService，并确保 ArtistComponent 确实尝试使用适当的 id 获取艺术家。

下面是我们测试的代码：

```
code/routes/music/src/app/artist/artist.component.spec.ts

26 describe('initialization', () => {
27   it('retrieves the artist', fakeAsync(
28     inject([Router, SpotifyService],
29       (router: Router,
30       mockSpotifyService: MockSpotifyService) => {
31       const fixture = createRoot(router, RootCmp);
32
33       router.navigateByUrl('/artists/2');
34       advance(fixture);
35
36       expect(mockSpotifyService.getArtistSpy).toHaveBeenCalledWith('2');
37     })));
38 });
```

让我们逐步分析。

## fakeAsync 和 advance

我们首先将测试包装在 fakeAsync 中。不深入细节，使用 fakeAsync 我们可以更好地控制变更检测和异步操作发生的时间。这意味着我们需要在测试中进行更改后，明确告诉组件需要检测变更。

通常在编写应用程序时你不需要担心这个问题，因为 zones 往往会做正确的事情，但在测试期间我们会更仔细地操作变更检测过程。

如果你向下看几行，你会注意到我们正在使用一个名为 advance 的函数，它来自我们的 MusicTestHelpers。让我们看看这个函数：

```
code/routes/music/src/app/test/test.module.ts

export function advance(fixture: ComponentFixture<any>): void {
  tick();
  fixture.detectChanges();
}
```

我们可以看到 advance 做了两件事：

- 1. 它告诉组件检测变更
- 2. 调用 tick()

当我们使用 fakeAsync 时，计时器实际上是同步的，我们使用 tick() 来模拟异步时间的流逝。

实际上，在我们的测试中，每当我们希望 Angular "施展魔法" 时，都会调用 advance。例如，每当我们导航到新路由、更新表单元素、发出 HTTP 请求等时，都会调用 advance 以给 Angular 机会执行其操作。

## inject

在我们的测试中，我们需要一些依赖项。我们使用 inject 来获取它们。inject 函数接受两个参数：

- 1. 要注入的令牌数组
- 2. 用于提供注入的函数

inject 会使用哪些类？就是我们在 TestBed.configureTestingModule providers 中定义的 providers。

请注意，我们正在注入：

- 1. Router
- 2. SpotifyService

将被注入的 Router 是我们在上面的 musicTestProviders 中配置的 Router。

对于 SpotifyService，请注意，我们请求注入令牌 SpotifyService，但接收到的是 MockSpotifyService。这有点棘手，但希望根据我们迄今讨论的内容，这能说得通。

## 测试 ArtistComponent 的初始化

让我们回顾一下我们实际测试的内容：

```
code/routes/music/src/app/artist/artist.component.spec.ts

31   const fixture = createRoot(router, RootCmp);
32
33   router.navigateByUrl('/artists/2');
34   advance(fixture);
35
36   expect(mockSpotifyService.getArtistSpy).toHaveBeenCalledWith('2');
```

我们首先通过使用 createRoot 来创建我们的 RootCmp 实例。让我们看看 createRoot 辅助函数：

```
code/routes/music/src/app/test/test.module.ts

59   export function createRoot(router: Router,
60                               componentType: any): ComponentFixture<any> {
61     const f = TestBed.createComponent(componentType);
62     advance(f);
63     router.initialNavigation();
64     advance(f);
65
66     return f;
67   }
```

请注意，当我们调用 createRoot 时，我们

- 1. 创建根组件的实例
- 2. 对其调用 advance
- 3. 告诉路由器设置其 initialNavigation





- 4. 再次前进
- 5. 返回新的根组件。

当我们想要测试依赖于路由的组件时，这会是我们经常要做的事情，因此随身携带这个辅助函数非常方便。

请注意，我们再次使用 TestBed 库来调用 TestBed.createComponent。此函数会创建适当类型的组件。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_626_0.png)

RootCmp 是我们在 MusicTestHelpers 中创建的一个空组件。你绝对不需要为根组件创建一个空组件，但我喜欢这样做，因为它让我们可以大致隔离地测试子组件（ArtistComponent）。也就是说，我们不必担心父应用组件的影响。

话虽如此，也许你想确保子组件在上下文中正确运行。在这种情况下，你可能希望使用应用的普通父组件，而不是使用 RootCmp。

接下来，我们使用 router 导航到 URL /artists/2 并前进。当我们导航到该 URL 时，ArtistComponent 应该被初始化，因此我们断言 SpotifyService 的 getArtist 方法已使用正确的值被调用。

## 测试 ArtistComponent 方法

请记住，ArtistComponent 有一个调用 back() 函数的 href。

```
code/routes/music/src/app/artist/artist.component.ts

back(): void {
  this.location.back();
}
```

让我们测试当调用 back 方法时，router 会将用户重定向到上一个位置。

当前位置状态由 Location 服务控制。当我们需要将用户发送回上一个位置时，我们使用 Location 的 back 方法。

以下是我们测试 back 方法的方式：

```
code/routes/music/src/app/artist/artist.component.spec.ts
40 describe('back', () => {
41   it('returns to the previous location', fakeAsync(
42     inject([Router, Location],
43       (router: Router, location: Location) => {
44         const fixture = createRoot(Router, RootCmp);
45         expect(location.path()).toEqual('/');
46
47         router.navigateByUrl('/artists/2');
48         advance(fixture);
49         expect(location.path()).toEqual('/artists/2');
50
51         const artist = fixture.debugElement.children[1].componentInstance;
52         artist.back();
53         advance(fixture);
54
55         expect(location.path()).toEqual('/');
56       })));
57   });
```

初始结构类似：我们注入依赖项并创建一个新组件。

我们有一个新的期望 - 我们断言 `location.path()` 等于我们预期的值。

我们还有一个新想法：我们正在访问 `ArtistComponent` 本身的方法。我们通过行 `fixture.debugElement.children[1].componentInstance` 获取对 `ArtistComponent` 实例的引用。

现在我们有了组件的实例，就可以直接在其上调用方法，例如 `back()`。

调用 `back()` 后，我们前进，然后验证 `location.path()` 是我们预期的值。

## 测试 ArtistComponent DOM 模板值

我们需要在 `ArtistComponent` 上测试的最后一件事是渲染艺术家的模板。

```
code/routes/music/src/app/artist/artist.component.html

<div *ngIf="artist">
  <h1>{{ artist.name }}</h1>

  <p>
    <img src="{{ artist.images[0].url }}"/>
  </p>

  <p><a href (click)="back()">Back</a></p>
</div>
```

请记住，实例变量 artist 由 SpotifyService getArtist 调用的结果设置。由于我们使用 MockSpotifyService 模拟 SpotifyService，模板中应有的数据应为 mockSpotifyService 返回的内容。让我们看看如何做到这一点：

```
code/routes/music/src/app/artist/artist.component.spec.ts

describe('renderArtist', () => {
  it('renders album info', fakeAsync(
    inject([Router, SpotifyService],
      (router: Router, mockSpotifyService: MockSpotifyService) => {
        const fixture = createComponent(Router, RootCmp);

        const artist = {name: 'ARTIST NAME', images: [{url: 'IMAGE_1'}]};
        mockSpotifyService.setResponse(artist);

        router.navigateByUrl('/artists/2');
        advance(fixture);

        const compiled = fixture.debugElement.nativeElement;

        expect(compiled.querySelector('h1').innerHTML).toContain('ARTIST NAME');
        expect(compiled.querySelector('img').src).toContain('IMAGE_1');
      }
    ));
});
```

这里新的一点是，我们正在使用 setResponse 手动设置 mockSpotifyService 的响应。

artist 变量是一个 *测试夹具*，代表我们在调用 Spotify API 的 artists 端点 GET `https://api.spotify.com/v1/artists/{id}` 时获得的内容。

真实 JSON 的样子如下：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_629_0.png)

Postman - Spotify 获取艺术家端点

但是，对于这个测试，我们只需要 name 和 images 属性。

当我们调用 setResponse 方法时，该响应将用于我们对任何服务方法进行的下一次调用。在此示例中，我们希望 getArtist 方法返回此响应。

接下来，我们使用 router 导航并前进。现在视图已渲染，我们可以使用组件视图的 DOM 表示来检查艺术家是否已正确渲染。

我们通过获取 `DebugElement` 的 `nativeElement` 属性来做到这一点，即使用行 `fixture.debugElement.nativeElement`。

在我们的断言中，我们期望看到包含艺术家名称的 H1 标签，在本例中为字符串 ARTIST NAME（因为上面的 artist fixture）。

要检查这些条件，我们使用 `nativeElement` 的 `querySelector` 方法。该方法将返回与提供的 CSS 选择器匹配的第一个元素。

对于 H1，我们检查文本确实是 `ARTIST NAME`，对于图像，我们检查其 `src` 属性是 `IMAGE 1`。

至此，我们完成了对 `ArtistComponent` 类的测试。

## 测试表单

要编写表单测试，让我们使用在表单章节中创建的 `DemoFormWithEventsComponent` 组件。这个示例是一个很好的候选，因为它使用了 Angular 表单的几个功能：

- 它使用 FormBuilder
- 具有验证
- 处理事件

作为提醒，以下是该类的完整代码：

## code/forms/src/app/demo-form-with-events/demo-form-with-events.component.ts

```
import { Component, OnInit } from '@angular/core';
import {
  FormBuilder,
  FormGroup,
  Validators,
  AbstractControl
} from '@angular/forms';

@Component({
  selector: 'app-demo-form-with-events',
  templateUrl: './demo-form-with-events.component.html',
  styles: []
})
export class DemoFormWithEventsComponent implements OnInit {
  myForm: FormGroup;
  sku: AbstractControl;

  ngOnInit() {

  }

  constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'sku': ['', Validators.required]
    });

    this.sku = this.myForm.controls['sku'];

    this.sku.valueChanges.subscribe(
      (value: string) => {
        console.log('sku changed to:', value);
      }
    );

    this.myForm.valueChanges.subscribe(
      (form: any) => {
        console.log('form changed to:', form);
      }
    );
  }

  onSubmit(form: any): void {
    console.log('you submitted value:', form.sku);
}
}
```

以及模板：

```
code/forms/src/app/demo-form-with-events/demo-form-with-events.component.html

<div class="ui raised segment">
  <h2 class="ui header">Demo Form: with events</h2>
  <form [formGroup]="myForm"
    (ngSubmit)="onSubmit(myForm.value)"
    class="ui form">

    <div class="field"
      [class.error]="!sku.valid && sku.touched">
      <label for="skuInput">SKU</label>
      <input type="text"
        class="form-control"
        id="skuInput"
        placeholder="SKU"
        [formControl]="sku">
      <div *ngIf="sku.valid"
        class="ui error message">SKU is invalid</div>
      <div *ngIf="sku.hasError('required')"
        class="ui error message">SKU is required</div>
    </div>

    <div *ngIf="!myForm.valid"
      class="ui error message">Form is invalid</div>

    <button type="submit" class="ui button">Submit</button>
  </form>
</div>
```

简单回顾一下，这段代码将具有以下行为：

- 当 SKU 字段没有值时，将显示两个验证错误：SKU 无效 和 SKU 是必填项
- 当 SKU 字段的值更改时，我们会向控制台记录一条消息





- 当表单发生变化时，我们也会将日志输出到控制台
- 当表单提交时，我们还会向控制台输出另一条最终消息

看来我们有一个明显的外部依赖是控制台。如前所述，我们需要以某种方式模拟所有外部依赖。

## 创建 ConsoleSpy

这次，我们不使用 SpyObject 来创建模拟对象，而是做一些更简单的事情，因为我们从控制台只使用了 log 方法。

我们将替换 window.console 对象上持有的原始 console 实例，改用一个我们控制的对象：ConsoleSpy。

`code/forms/src/app/utils.ts`

```typescript
export class ConsoleSpy {
  public logs: string[] = [];
  log(...args) {
    this.logs.push(args.join(' '));
  }
  warn(...args) {
    this.log(...args);
  }
}
```

ConsoleSpy 是一个对象，它会获取记录的所有内容，将其天真地转换为字符串，并将其存储在已记录内容的内部列表中。

为了在我们的 console.log 版本中接受可变数量的参数，我们使用了 ES6 和 TypeScript 的 Rest 参数^138。

这个运算符由省略号表示，例如作为函数参数的 ...theArgs。简而言之，它表示我们将从该点开始捕获所有剩余参数。如果我们有类似 (a, b, ...theArgs) 的内容并调用 func(1, 2, 3, 4, 5)，则 a 将是 1，b 将是 2，而 theArgs 将是 [3, 4, 5]。

如果你安装了较新版本的 Node.js^139，可以自己尝试一下：

```
$ node --harmony > var test = (a, b, ...theArgs) => console.log({a:'a',b:'b',theArgs:theArgs}); undefined > test(1,2,3,4,5); a = 1 b = 2 theArgs = [3, 4, 5]
```

因此，我们不再将其写入控制台本身，而是将其存储在数组中。如果被测试的代码调用了三次 console.log：

```
console.log("First message", "is", 123);
console.log("Second message");
console.log("Third message");
```

我们期望 logs 字段包含一个数组 ['First message is 123', 'Second message', 'Third message']。

## 安装 ConsoleSpy

在测试中使用我们的监视器时，我们首先声明两个变量：originalConsole 将保留对原始 console 实例的引用，fakeConsole 将保存模拟版本的 console。我们还声明了一些有助于测试输入和表单元素的变量。

`code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts`

```typescript
20 describe('DemoFormWithEventsComponent', () => {
21   let component: DemoFormWithEventsComponent;
22   let fixture: ComponentFixture<DemoFormWithEventsComponent>;
23
24   let originalConsole, fakeConsole;
25   let el, input, form;
```

然后我们可以安装伪控制台并指定我们的提供程序：

`code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts`

```typescript
27 beforeEach(async(() => {
28   // replace the real window.console with our spy
29   fakeConsole = new ConsoleSpy();
30   originalConsole = window.console;
31   (<any>window).console = fakeConsole;
32
33   TestBed.configureTestingModule({
34     imports: [ FormsModule, ReactiveFormsModule ],
35     declarations: [ DemoFormWithEventsComponent ]
36   })
37   .compileComponents();
38 }));
```

回到测试代码，我们需要做的下一件事是用我们的实例替换真实的 console 实例，并保存原始实例。

最后，在 afterAll 方法中，我们恢复原始 console 实例，以确保它不会泄漏到其他测试中。

`code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts`

```typescript
49 // restores the real console
50 afterAll(() => { (<any>window).console = originalConsole; });
```

## 配置测试模块

请注意，在 beforeEach 中我们调用了 TestBed.configureTestingModule - 请记住 configureTestingModule 为我们的测试设置了根 NgModule。

在这里，我们导入了两个表单模块并声明了 DemoFormWithEvents 组件。

现在我们已经控制了控制台，让我们开始测试表单。

## 测试表单

现在我们需要测试表单的验证错误和事件。

我们需要做的第一件事是获取 SKU 输入字段和表单元素的引用：

```typescript
it('validates and triggers events', fakeAsync(() => {
    fixture = TestBed.createComponent(DemoFormWithEventsComponent);
    component = fixture.componentInstance;
    el = fixture.debugElement.nativeElement;
    input = fixture.debugElement.query(By.css('input')).nativeElement;
    form = fixture.debugElement.query(By.css('form')).nativeElement;
    fixture.detectChanges();
});
```

最后一行告诉 Angular 提交所有待处理的更改，类似于我们在上面的路由部分所做的。接下来，我们将 SKU 输入值设置为空字符串：

```typescript
input.value = '';
dispatchEvent(input, 'input');
fixture.detectChanges();
tick();
```

在这里，我们使用 dispatchEvent 通知 Angular 输入元素已更改，然后第二次触发变更检测。最后，我们使用 tick() 确保到目前为止触发的所有异步代码都已执行。

我们在此测试中使用 fakeAsync 和 tick 的原因是确保表单事件被触发。如果我们改用 async 和 inject，我们将在事件触发之前完成代码。

现在我们已经更改了输入值，让我们确保验证正常工作。我们询问组件元素（使用 el 变量）所有子元素中哪些是错误消息，然后确保两条错误消息都已显示：

`code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts`

```typescript
57 let msgs = el.querySelectorAll('.ui-error-message');
58 expect(msgs[0].innerHTML).toContain('SKU is invalid');
59 expect(msgs[1].innerHTML).toContain('SKU is required');
```

接下来，我们将做类似的事情，但这次我们为 SKU 字段设置一个值：

`code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts`

```typescript
62 input.value = 'XYZ';
63 dispatchEvent(input, 'input');
64 fixture.detectChanges();
65 tick();
```

并确保所有错误消息都已消失：

`code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts`

```typescript
67 msgs = el.querySelectorAll('.ui-error-message');
68 expect(msgs.length).toEqual(0);
```

最后，我们将触发表单的提交事件：

`code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts`

```typescript
70 fixture.detectChanges();
71 dispatchEvent(form, 'submit');
72 tick();
```

最后，我们通过检查表单提交时记录到控制台的消息是否存在来确保事件已触发：

`code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts`

```typescript
// checks for the form submitted message
expect(fakeConsole.log).toContain('you submitted value: XYZ');
```

我们可以继续为表单触发的其他两个事件添加新的验证：SKU 更改和表单更改事件。但是，我们的测试变得相当长了。

当我们运行测试时，我们看到它通过了：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_638_0.png)

DemoFormWithEvents 测试输出

这个测试可以工作，但在风格上我们有一些代码异味：

- 一个非常长的 it 条件（超过 5-10 行）
- 每个 it 条件中超过一两个 expects
- 测试描述中的单词 "and"

## 重构我们的表单测试

让我们先通过提取创建组件、获取组件元素以及输入和表单元素的代码来修复这个问题：

`code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts`

```typescript
fixture = TestBed.createComponent(DemoFormWithEventsComponent);
```

createComponent 代码非常简单直接：使用 TestBed.createComponent 创建组件，检索我们需要的所有元素并调用 detectChanges。

现在我们想要测试的第一件事是：给定一个空的 SKU 字段，我们应该看到两条错误消息：



## DemoFormWithEvents

```
code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts

52 it('displays errors with no sku', fakeAsync(() => {
53   input.value = '';
54   dispatchEvent(input, 'input');
55   fixture.detectChanges();
56
57   // no value on sku field, all error messages are displayed
58   const msgs = el.querySelectorAll('.ui.error.message');
59   expect(msgs[0].innerHTML).toContain('SKU is invalid');
60   expect(msgs[1].innerHTML).toContain('SKU is required');
61 }));
```

看看这多干净利落？我们的测试聚焦且只测试一件事。干得好！

这种新结构让添加第二个测试变得容易。这次我们想要测试的是，一旦向 SKU 字段添加了值，错误消息就消失了：

```
code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts

63 it('displays no errors when sku has a value', fakeAsync(() => {
64   input.value = 'XYZ';
65   dispatchEvent(input, 'input');
66   fixture.detectChanges();
67
68   const msgs = el.querySelectorAll('.ui.error.message');
69   expect(msgs.length).toEqual(0);
70 }));
```

你可能已经注意到，到目前为止，我们的测试并没有使用 fakeAsync，而是使用 async 加上 inject。

这是重构的另一个好处：只有在需要检查是否有内容添加到控制台时，我们才会使用 fakeAsync 和 tick()，因为这就是我们表单事件处理程序所做的全部事情。

下一个测试将正是这样做 - 当 SKU 值变化时，我们应该在控制台中看到一条日志消息：

```
code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts

72 it('handles sku value changes', fakeAsync(() => {
73   input.value = 'XYZ';
74   dispatchEvent(input, 'input');
75   tick();
76
77   expect(fakeConsole.logs).toContain('sku changed to: XYZ');
78 }));
```

我们可以为表单变更编写类似的代码...

```
code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts

80 it('handles form changes', fakeAsync(() => {
81   input.value = 'XYZ';
82   dispatchEvent(input, 'input');
83   tick();
84
85   expect(fakeConsole.logs).toContain('form changed to: [object Object]');
86 }));
```

... 以及表单提交事件：

```
code/forms/src/app/demo-form-with-events/demo-form-with-events.component.spec.ts

88 it('handles form submission', fakeAsync(() => {
89   input.value = 'ABC';
90   dispatchEvent(input, 'input');
91   tick();
92
93   fixture.detectChanges();
94   dispatchEvent(form, 'submit');
95   tick();
96
97   expect(fakeConsole.logs).toContain('you submitted value: ABC');
98 }));
```

现在运行测试时，我们会得到更漂亮的输出：

## DemoFormWithEvents
✓ 显示没有 sku 时的错误
✓ 当 sku 有值时不显示错误
✓ 处理 sku 值变化
✓ 处理表单变更
✓ 处理表单提交

### DemoFormWithEvents test output after refactoring

重构的另一个巨大好处在出错时可见。让我们回到组件代码，更改表单提交时的消息，以强制其中一个测试失败：

```
onSubmit(form: any): void {
  console.log('you have submitted the value:', form.sku);
}
```

如果我们运行之前版本的测试，会发生以下情况：

```
DemoFormWithEvents
x validates and trigger events
  Expected ['sku changed to: '[object Object]', 'sku changed to: XYZ', 'form changed to: [object Object]', 'you have submitted the value: XYZ'] to contain 'you submitted value: XYZ'.
  at Object.<anonymous> (/Users/fooy/code/ng-book2/manuscript/code/forms/test.bundle.js:41894)
  at ...
```

### DemoFormWithEvents error output before refactoring

失败的地方并不立即明显。我们必须阅读错误代码才能意识到是提交消息失败了。我们也不能确定组件代码中是否只有这一处出错，因为在失败的测试之后可能还有其他测试条件从未有机会执行。

现在，将其与我们从重构后的代码中得到的错误进行比较：

```
DemoFormWithEvents
  ✓ displays errors with no sku
  ✓ displays no errors when sku has a value
  ✓ handles sku value changes
  ✓ handles form changes
  ✓ handles form submission
    Expected: 'ABC', "form changed to: [object Object]", 'you have submitted the value: ABC' to contain "you submitted value: ABC".
    at <J>
    at Users/fcoutry/code/ng-book2/manuscript/code/forms/test.bundle.js:41673
    at run (Users/fcoutry/code/ng-book2/manuscript/code/forms/test.bundle.js:9842)
    at zoneBoundFn (Users/fcoutry/code/ng-book2/manuscript/code/forms/test.bundle.js:59195)
    at <ZoneDelegate>Promise.then/</< (Users/fcoutry/code/ng-book2/manuscript/code/forms/test.bundle.js:59195)
    at <ZoneDelegate>Promise.then/</< (Users/fcoutry/code/ng-book2/manuscript/code/forms/
```

### DemoFormWithEvents error output after refactoring

这个版本很明显地表明，唯一失败的是表单提交事件。

## Testing HTTP requests

我们可以使用迄今为止采用的相同策略来测试应用中的 HTTP 交互：编写 `HttpClient` 或 `HttpClient` 类的模拟版本，因为它是外部依赖。

但是，由于使用 Angular 等框架编写的绝大多数单页应用都使用 HTTP 交互与 API 通信，Angular 测试库已经提供了一个内置替代方案：`HttpTestingController`。

现在让我们深入一点，看看更多测试场景和一些最佳实践。为此，让我们为 *HTTP 章节* 中的示例编写测试。

首先，让我们看看如何测试不同的 HTTP 方法，例如 POST 或 DELETE，以及如何测试是否发送了正确的 HTTP 标头。

回到 HTTP 章节，我们创建了这个示例，介绍了如何使用 `HttpClient` 完成这些操作。

## Testing a POST

我们要编写的第一个测试是确保在 `makePost` 方法中执行正确的 POST 请求：

```
code/http/src/app/more-http-requests/more-http-requests.component.ts

makePost(): void {
    this.loading = true;
    this.http
      .post(
        'https://jsonplaceholder.typicode.com/posts',
        JSON.stringify({
          body: 'bar',
          title: 'foo',
          userid: 1
        })
      )
      .subscribe(data => {
        this.data = data;
        this.loading = false;
      });
}
```

在为这个方法编写测试时，我们的目标是测试两件事：

- 1. 请求方法（POST）正确，并且
- 2. 我们正在访问的 URL 也正确。

以下是将其转换为测试的方法：

首先，我们需要设置测试以使用 HttpClientTestingModule 和 HttpTestingController：

```
code/src/app/more-http-requests/more-http-requests.component.spec.ts

import {
  async,
  inject,
  ComponentFixture,
  TestBed
} from '@angular/core/testing';

import { HttpClient, HttpRequest, HttpHeaders } from "@angular/common/http";
import {
  HttpTestingController,
  HttpClientTestingModule
} from '@angular/common/http/testing';

import { MoreHttpRequestsComponent } from './more-http-requests.component';

describe('MoreHttpRequestsComponent', () => {
  let component: MoreHttpRequestsComponent;
  let fixture: ComponentFixture<MoreHttpRequestsComponent>;
  let httpMock: HttpTestingController;

  beforeEach(
    async(() => {
      TestBed.configureTestingModule({
        declarations: [MoreHttpRequestsComponent],
        imports: [HttpClientTestingModule]
      });
    })
  );

  beforeEach(
    async(
      inject([HttpTestingController], _httpMock => {
        fixture = TestBed.createComponent(MoreHttpRequestsComponent);
        component = fixture.componentInstance;
        fixture.detectChanges();
        httpMock = _httpMock;
      })
    )
  );

  afterEach(
    inject([HttpTestingController], (httpMock: HttpTestingController) => {
      httpMock.verify();
    })
  );
});
```

如上所示，我们配置测试模块以导入 HttpClientTestingModule。然后我们注入 HttpTestingController 并将其存储为 httpMock 变量。

现在我们准备好编写测试了：



```it(
  'performs a POST',
  async(() => {
    component.makePost();

    const req = httpMock.expectOne(
      'https://jsonplaceholder.typicode.com/posts'
    );
    expect(req.request.method).toEqual('POST');
    req.flush({ response: 'OK' });
    expect(component.data).toEqual({ response: 'OK' });

    httpMock.verify();
  })
);
```

我们首先直接在组件上调用 makePost() 函数。这可能看起来有点奇怪，因为我们通常不会直接在组件上调用函数。但我们在这里想做的是触发 HTTP 请求，这样我们就可以对其进行期望测试。

接下来，我们使用实例变量 httpMock，并通过 expectOne 函数期望向 jsonplaceholder 发送了一个请求。

req.flush 这一行会向该 HTTP 请求发送一个“模拟”响应，然后我们期望 component.data 与该响应匹配。

最后，我们调用 httpMock.verify() 来完成任何剩余的期望。

现在我们了解了其工作原理，为 DELETE 方法添加第二个测试就很简单了。

## 测试 DELETE

makeDelete 方法的实现如下：

```
code/http/src/app/more-http-requests/more-http-requests.component.ts

makeDelete(): void {
  this.loading = true;
  this.http
    .delete('https://jsonplaceholder.typicode.com/posts/1')
    .subscribe(data => {
      this.data = data;
      this.loading = false;
    });
}
```

这是我们用来测试它的代码：

```
src/app/more-http-requests/more-http-requests.component.spec.ts

it('performs a DELETE', async(() => {
  component.makeDelete();
  const req = httpMock.expectOne(
    'https://jsonplaceholder.typicode.com/posts/1'
  );
  expect(req.request.method).toEqual('DELETE');
  req.flush({ response: 'OK' });
  expect(component.data).toEqual({ response: 'OK' });
  httpMock.verify();
}));
```

这里的内容基本相同，只是 URL 略有变化，HTTP 方法现在是 RequestMethod.Delete。

## 测试 HTTP 标头

这个类中最后需要测试的方法是 makeHeaders：

```
code/http/src/app/more-http-requests/more-http-requests.component.ts

makeHeaders(): void {
  const headers: HttpHeaders = new HttpHeaders({
    'X-API-TOKEN': 'ng-book'
  });
}

const req = new HttpRequest(
  'GET',
  'https://jsonplaceholder.typicode.com/posts/1',
  {
    headers: headers
  }
);

this.http.request(req).subscribe(data => {
  this.data = data['body'];
});
```

在这种情况下，我们的测试应重点确保标头 X-API-TOKEN 被正确设置为 ng-book：

```
src/app/more-http-requests/more-http-requests.component.spec.ts

it(
  "sends correct headers",
  async(() => {
    component.makeHeaders();

    const req = httpMock.expectOne(
      req =>
        req.headers.has("X-API-TOKEN") &&
        req.headers.get("X-API-TOKEN") === "ng-book"
    );

    req.flush({ response: "OK" });
    expect(component.data).toEqual({ response: "OK" });

    httpMock.verify();
  })
);
```

req.headers 属性返回标头，我们使用两种方法来执行两个不同的断言：

- has 方法，用于检查是否设置了给定的标头，忽略其值
- get 方法，返回设置的值

如果仅设置标头就足够，请使用 has。否则，如果需要检查设置的值，请使用 get。

现在让我们进入一个更复杂的示例。

## 测试 YouTubeSearchService

在 HTTP 章节中，我们还构建了一个 YouTube 视频搜索。该示例的 HTTP 交互发生在名为 YouTubeSearchService 的服务上：

```
code/http/src/app/you-tube-search/you-tube-search.service.ts

/**
 * YouTubeService connects to the YouTube API
 * See : https://developers.google.com/youtube/v3/docs/search/list
 */
@Injectable()
export class YouTubeSearchService {
  constructor(
    private http: HttpClient,
    @Inject(YOUTUBE_API_KEY) private apikey: string,
    @Inject(YOUTUBE_API_URL) private apiurl: string
  ) {}

  search(query: string): Observable<SearchResult[]> {
    const params: string = [
      'q=${query}',
      'key=${this.apikey}',
      'part=snippet',
      'type=video',
      'maxResults=10'
    ].join('&');
    const queryUrl = `${this.apiurl}?${params}`;
    return this.http.get(queryUrl).map(response => {
      return <any>response['items'].map(item => {
        // console.log("raw item", item); // uncomment if you want to debug
        return new SearchResult({
            id: item.id.videoId,
            title: item.snippet.title,
            description: item.snippet.description,
            thumbnailUrl: item.snippet.thumbnails.high.url
            });
        });
    });
}
}
```

它使用 YouTube API 搜索视频，并将结果解析为 SearchResult 实例：

```
code/http/src/app/you-tube-search/search-result.model.ts
export class SearchResult {
    id: string;
    title: string;
    description: string;
    thumbnailUrl: string;
    videoUrl: string;

    constructor(obj?: any) {
        this.id = obj && obj.id || null;
        this.title = obj && obj.title || null;
        this.description = obj && obj.description || null;
        this.thumbnailUrl = obj && obj.thumbnailUrl || null;
        this.videoUrl = obj && obj.videoUrl ||
            `https://www.youtube.com/watch?v=${this.id}`;
    }
}
}
```

我们需要测试的该服务的重要方面包括：

- 给定 JSON 响应时，服务能够解析视频 ID、标题、描述和缩略图
- 我们请求的 URL 使用了提供的搜索词
- URL 以 YOUTUBE_API_URL 常量中设置的内容开头
- 使用的 API 密钥与 YOUTUBE_API_KEY 常量匹配

牢记这些，让我们开始编写测试：

```
code/http/src/app/you-tube-search/you-tube-search.component.before.spec.ts

25 describe('YouTubeSearchComponent (before)', () => {
26   let component: YouTubeSearchComponent;
27   let fixture: ComponentFixture<YouTubeSearchComponent>;
28
29   beforeEach(() => {
30     async(() => {
31       TestBed.configureTestingModule({
32         declarations: [
33           YouTubeSearchComponent,
34           SearchResultComponent,
35           SearchBoxComponent
36         ],
37         imports: [HttpClientTestingModule],
38         providers: [
39           YouTubeSearchService,
40           { provide: YOUTUBE_API_KEY, useValue: 'YOUTUBE_API_KEY' },
41           { provide: YOUTUBE_API_URL, useValue: 'YOUTUBE_API_URL' }
42         ]
43       })
44     })
45   });
```

与本章编写的每个测试一样，我们首先声明如何设置依赖项：我们使用真实的 YouTubeSearchService 实例，但为 YOUTUBE_API_KEY 和 YOUTUBE_API_URL 常量设置假值。我们还导入了 HttpClientTestingModule。

现在，让我们开始编写第一个测试用例：

```
code/http/src/app/you-tube-search/you-tube-search.component.before.spec.ts

53 describe('search', () => {
54   it('parses Youtube response',
55     inject([YouTubeSearchService, HttpTestingController],
56     fakeAsync((service, httpMock) => {
57       let res;
58
59       service.search('hey').subscribe(_res => {
60         res = _res;
61       });
62   }));

const req = httpMock.expectOne({ method: 'GET' });
req.flush({
  items: [
    {
      id: { videoId: 'VIDEO_ID' },
      snippet: {
        title: 'TITLE',
        description: 'DESCRIPTION',
        thumbnails: {
          high: { url: 'THUMBNAIL_URL' }
        }
      }
    }
  ]
});
tick();

const video = res[0];
expect(video.id).toEqual('VIDEO_ID');
expect(video.title).toEqual('TITLE');
expect(video.description).toEqual('DESCRIPTION');
expect(video.thumbnailUrl).toEqual('THUMBNAIL_URL');

httpMock.verify();
});
});
});
]);
```

在这里，我们调用要测试的方法：search。我们使用术语 hey 调用它，并将响应捕获到 res 变量中。

在这里，我们告诉 HttpClient 返回一个假响应，该响应将匹配我们期望 YouTube API 在调用真实 URL 时响应的相关字段。我们通过使用连接的 req.flush 方法来实现这一点。





```
code/http/src/app/you-tube-search/you-tube-search.component.before.spec.ts

66 req.flush({
67 items: [
68 {
69 id: { videoId: 'VIDEO_ID' },
70 snippet: {
71 title: 'TITLE',
72 description: 'DESCRIPTION',
73 thumbnails: {
74 high: { url: 'THUMBNAIL_URL' }
75 }
76 }
77 ]
78 }
79 });
```

如果你之前注意到，我们正在使用 fakeAsync，它要求我们通过调用 tick() 手动同步异步代码。当我们在这里这样做时，我们期望搜索已执行完毕，并且我们的 res 变量有值。

现在是评估该值的时候了：

```
code/http/src/app/you-tube-search/you-tube-search.component.before.spec.ts

83 const video = res[0];
84 expect(video.id).toEqual({ 'VIDEO_ID' });
85 expect(video.title).toEqual('TITLE');
86 expect(video.description).toEqual('DESCRIPTION');
87 expect(video.thumbnailUrl).toEqual('THUMBNAIL_URL');
```

我们正在从响应列表中获取第一个元素。我们知道它是 SearchResult，因此我们现在正在检查每个属性是否根据我们提供的响应正确设置：id、title、description 和 thumbnail URL 应该全部匹配。

至此，我们在编写此测试时完成了第一个目标。但是，我们不是刚说过，拥有一个巨大的 it 方法和太多的 expect 是测试代码异味吗？

确实如此，所以在继续之前，让我们重构这段代码，以便更轻松地进行隔离断言。

在我们的 describe('search', ...) 中添加以下辅助函数：

```
code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

81 function search(term: string, response: any, callback) {
82   return inject(
83     [YouTubeSearchService, HttpTestingController],
84     fakeAsync((service, httpMock) => {
85       let res;
86
87       // search
88       service.search(term).subscribe(_res => {
89         res = _res;
90       });
91
92       const req = httpMock.expectOne({ method: 'GET' });
93       req.flush(response);
94       tick();
95
96       callback(req.request, res);
97     })
98   );
99 }
```

让我们看看这个函数的作用：它使用 inject 和 fakeAsync 来执行我们之前所做的相同操作，但以可配置的方式。我们接受一个搜索词、一个响应和一个回调函数。我们使用这些参数以搜索词调用 search 方法，设置假响应，并在请求完成后调用回调函数，提供请求和响应对象。

这样一来，我们的测试只需调用该函数并检查其中一个对象即可。

让我们将之前的测试拆分为四个测试，每个测试一个特定的响应方面：

```
code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

101 it(
102 'parses YouTube video id',
103 search('hey', defaultResponse, (req, res) => {
104 const video = res[0];
105 expect(video.id).toEqual('VIDEO_ID');
106 });
107 });
108
109 it(
110 'parses YouTube video title',
111 search('hey', defaultResponse, (req, res) => {
112 const video = res[0];
113 expect(video.title).toEqual('TITLE');
114 });
115 });
116
117 it(
118 'parses YouTube video description',
119 search('hey', defaultResponse, (req, res) => {
120 const video = res[0];
121 expect(video.description).toEqual('DESCRIPTION');
122 });
123 });
124
125 it(
126 'parses YouTube video thumbnail',
127 search('hey', defaultResponse, (req, res) => {
128 const video = res[0];
129 expect(video.description).toEqual('DESCRIPTION');
130 });
131 });
```

看起来不错吗？小而专注的测试，每个只测试一件事。太棒了！

现在应该非常容易为我们剩下的目标添加测试了：

### code/http/src/app/you-tube-search/you-tube-search.component.spec.ts

```
it(
  'sends the query',
  search('term', defaultResponse, (req, res) => {
    expect(req.url).toContain('q=term');
  });
});

it(
  'sends the API key',
  search('term', defaultResponse, (req, res) => {
    expect(req.url).toContain('key=YOUTUBE_API_KEY');
  });
});

it(
  'uses the provided YouTube URL',
  search('term', defaultResponse, (req, res) => {
    expect(req.url).toMatch(/^YOUTUBE_API_URL\//);
  });
});
```

随意根据需要添加更多测试。例如，你可以添加一个测试，用于响应中有多个项目且具有不同属性的情况。看看你能否找到代码中其他想要测试的方面。

## 结论

Angular 团队在将测试直接构建到 Angular 中方面做得很出色。测试我们应用程序的所有方面都很容易：从控制器到服务、表单和 HTTP。即使是测试以前难以测试的异步代码，现在也变得轻而易举。

# 将 AngularJS 1.x 应用转换为 Angular

如果你使用 Angular 已经有一段时间，那么你很可能已经有生产环境的 AngularJS 1 应用了。Angular 很棒，但我们无法放下一切，将整个生产应用全部用 Angular 重写。我们需要一种逐步升级 AngularJS 1 应用的方法。幸运的是，Angular 提供了一种极好的方法来做到这一点。

AngularJS 1（ng1）和 Angular（ng2）之间的互操作性非常出色。在本章中，我们将讨论如何通过编写混合应用将 ng1 应用升级到 ng2。混合应用是同时运行 ng1 和 ng2（并且我们可以在它们之间交换数据）。

## 外围概念

当我们谈论 AngularJS 1 和 Angular 之间的互操作性时，涉及很多外围概念。例如：

**将 AngularJS 1 概念映射到 Angular：** 从高层次来看，ng2 组件是 ng1 指令。我们在两者中都使用服务。但是，本章是关于同时使用 ng1 和 ng2，因此我们假设你对两者都有基本了解。如果你没有大量使用 ng2，请在阅读本章之前先查阅关于 Angular 工作原理的章节。

**为 ng2 做好 ng1 应用的准备：** AngularJS 1.5 提供了一个新的 .component 方法来创建“组件指令”。.component 是开始为 ng2 做好 ng1 应用准备的好方法。此外，创建精瘦控制器（或彻底禁止它们⁴⁰）是重构 ng1 应用的好方法，以便更容易与 ng2 集成。

为 ng1 应用做准备的另一种方法是减少或消除双向数据绑定的使用，转而采用单向数据流。部分地，你可以通过减少

40 http://teropa.info/blog/2014/10/24/how-ive-improved-my-angular-apps-by-banning-ng-controller.html

这些想法很重要，值得进一步探讨。但是，本章不会广泛介绍升级前重构的最佳实践。

相反，我们将讨论以下内容：

**编写混合 ng1/ng2 应用：** ng2 提供了一种引导 ng1 应用，然后编写 ng2 组件和服务的方法。你可以编写与 ng1 组件混合的 ng2 组件，并且它“开箱即用”。此外，依赖注入系统支持在 ng1 和 ng2 之间传递（双向），因此你可以编写在 ng1 或 ng2 中运行的服务。

最棒的是？变更检测在 Zones 中运行，因此你不需要调用 $scope.apply() 或过多担心变更检测。

## 我们正在构建的内容

在本章中，我们将转换一个名为“Interest”的应用——它是一个类似 Pinterest 的克隆应用。其理念是你可以保存一个“Pin”，即带有图片的链接。Pins 将以列表形式显示，你可以对 Pin 进行“收藏”（或取消收藏）。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_658_0.png)

我们完成的类似 Pinterest 的应用

你可以在示例代码下载的 code/upgrade/ng1 和 code/conversion/hybrid 目录下找到 ng1 版本和完成的混合版本的完整代码。

混合应用使用 Angular CLI 编写。要运行它，请切换到该目录并输入：

```
1: npm install
2: npm start
```

在深入之前，让我们为 ng1 和 ng2 之间的互操作性设置场景。

## 将 AngularJS 1 映射到 Angular

从高层次来看，AngularJS 1 的五个主要部分是：

- 指令
- 控制器
- 作用域
- 服务
- 依赖注入

Angular 对此列表做出了重大改变。你可能听说过，在 2014 年 ngEurope 上，Angular 核心团队的 Igor 和 Tobias 宣布他们正在废除 AngularJS 1 中的几个“核心”理念（视频在此(14)）。具体来说，他们宣布 Angular 正在废除：

- $scope（默认双向绑定）
- 指令定义对象
- 控制器
- angular.module

(14)https://www.youtube.com/watch?v=gNmWybAyBHI





![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_660_0.png)

伊戈尔和托比亚斯在 ngEurope 2014 上移除了许多 1.x 中的 API。照片版权：Michael Bromley（经许可使用）

作为构建过 AngularJS 1 应用并习惯于.data;
return self._pins;
})
} else {
return $q.when(self._pins);
}
}
this.addPin = function(newPin) {
// adding would normally be an API request so lets mock async
return $q.when(
    this._pins.unshift(newPin)
);
}
}
```

PinsService 是一个 .service，它在属性 _pins 中存储一个 pin 数组。方法 .pins 返回一个 promise，该 promise 会解析为 pin 列表。如果 _pins 为 null（即第一次），则我们将从 /js/data/sample-data.json 加载示例数据。

code/upgrade/ng1/js/data/sample-data.json

```json
[
    {
        "title": "sock puppets",
        "description": "from \"The FunCraft Book of Puppets\"\n1976\nISBN: 0-590-11936-2",
        "user_name": "tofutti break",
        "avatar_src": "images/avatars/42263938N06.jpg",
        "src": "images/photos/160633588_1674811782_o.jpg",
        "url": "https://www.flickr.com/photos/tofutibreak/160633588/",
        "faved": false,
        "id": "160633588"
    },
    {
        "title": "Puppet play.",
        "description": "My wife's handmade.",
        "user_name": "MIKI Yoshimoto (ﾄﾞｳ)",
        "avatar_src": "images/avatars/79475898N07.jpg",
        "src": "images/photos/4422575066_7d5c4c41ef_o.jpg",
        "url": "https://www.flickr.com/photos/mujitra/4422575066/",
        "faved": false,
        "id": "4422575066"
    },
    {
        "title": "easy to make puppets - oliver owl (detail)",
        "description": "from easy to make puppets by joyce luckin (1975)",
        "user_name": "gilliflower",
        "avatar_src": "images/avatars/26265986N06.jpg",
        "src": "images/photos/6819859061_25d0f5e2f1_o.jpg",
        "url": "https://www.flickr.com/photos/gilliflower/6819859061/",
        "faved": false,
        "id": "6819859061"
    }
]
```

## 示例数据片段

方法 .addPin 只是将新 pin 添加到 pin 数组中。我们在此处使用 $q.when 来返回一个 promise，这很可能就是在向服务器进行真实异步调用时会发生的情况。

## ng1：配置路由

我们将使用 ui-router 配置路由。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_667_0.png)

> 如果你不熟悉 ui-router，可以在此处阅读文档 145。

如前所述，我们将有两个路由：

```javascript
code/upgrade/ng1/js/app.js

.config(function($stateProvider, $urlRouterProvider) {
  $stateProvider
    .state('home', {
      templateUrl: '/templates/home.html',
      controller: 'HomeController as ctrl',
      url: '/',
      resolve: {
        'pins': function(PinsService) {
          return PinsService.pins();
        }
      }
    })
    .state('add', {
      templateUrl: '/templates/add.html',
      controller: 'AddController as ctrl',
      url: '/add',
      resolve: {
        'pins': function(PinsService) {
          return PinsService.pins();
        }
      }
    })
  })
```


$urlRouterProvider.when('', '/');
})

第一个路由 / 映射到 HomeController。它有一个模板，我们稍后会查看。请注意，我们还使用了 ui-router 的 resolve 功能。这意味着在为用户加载此路由之前，我们想要调用 PinsService.pins() 并将结果（引脚列表）注入到控制器（HomeController）中。

/add 路由也是类似的，只是它有不同的模板和不同的控制器。

让我们先看看我们的 HomeController。

## ng1: HomeController

我们的 HomeController 很简单。我们将 pins（因为 resolve 的原因被注入）保存到 $scope.pins。

```
code/upgrade/ng1/js/app.js
.controller('HomeController', function(pins) {
 this.pins = pins;
})
```

## ng1: /HomeController 模板

我们的主页模板很小：我们使用 ng-repeat 在 $scope.pins 上重复引脚。然后我们使用 pin 指令渲染每个引脚。

```
code/upgrade/ng1/templates/home.html

<div class="container">
  <div class="row">
    <pin item="pin" ng-repeat="pin in ctrl.pins">
    </pin>
  </div>
</div>
```

让我们深入了解一下这个 pin 指令。

## ng1: pin 指令

pin 指令限制为匹配元素（E）并带有模板。

我们可以通过 item 属性输入我们的引脚，就像我们在 home.html 模板中所做的那样。

我们的 link 函数在作用域上定义了一个名为 toggleFav 的函数，用于切换引脚的 faved 属性。

```
code/upgrade/ng1/js/app.js

});
.directive('pin', function() {
  return {
    restrict: 'E',
    templateUrl: '/templates/pin.html',
    scope: {
      'pin': '=item'
    },
    link: function(scope, elem, attrs) {
      scope.toggleFav = function() {
        scope.pin.faved = !scope.pin.faved;
      }
    }
  }
});
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_670_0.png)

这个指令不应该被当作使用当前最佳实践的指令示例。例如，如果我重新编写这个组件（在 ng1 中），我可能会使用 AngularJS 1.5+ 中可用的新 .component 指令。至少，我可能会在这里使用 controllerAs 而不是 link。

但本节与其说是关于如何编写 ng1 代码，不如说是关于如何处理你已经拥有的 ng1 代码。

## ng1: pin 指令模板

模板 templates/pin.html 在我们的页面上渲染单个引脚。

```
<div class="col-sm-6 col-md-4">
  <div class="thumbnail">
    <div class="content">
      <img ng-src="{{pin.src}}" class="img-responsive">
      <div class="caption">
        <h3>{{pin.title}}</h3>
        <p>{{pin.description | truncate:100}}</p>
      </div>
      <div class="attribution">
        <img ng-src="{{pin.avatar_src}}" class="img-circle">
        <h4>{{pin.user_name}}</h4>
      </div>
    </div>
    <div class="overlay">
      <div class="controls">
        <div class="heart">
          <a ng-click="toggleFav()">
            <img src="images/icons/Heart-Empty.png" ng-if="!pin.faved"><tool_call>
            <img src="images/icons/Heart-Red.png" ng-if="pin.faved"><tool_call>
          </a>
        </div>
      </div>
    </div>
  </div>
</div>
```

我们在这里使用的指令是 ng1 内置指令：

- 我们使用 ng-src 来渲染 img。
- 接下来我们显示 pin.title 和 pin.description。
- 我们使用 ng-if 来显示红色或空心心形

这里最有趣的地方是 ng-click，它会调用 toggleFav。toggleFav 更改 pin.faved 属性，因此红色或空心心形将相应显示。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_671_0.png)

红心 vs. 黑心

现在让我们将注意力转向 AddController。

## ng1: AddController

我们的 AddController 比 HomeController 有更多代码。我们首先定义控制器并指定它将注入的服务：

```
code/upgrade/ng1/js/app.js

.controller('AddController', function($state, PinsService, $timeout) {
var ctrl = this;
ctrl.saving = false;
```

我们在路由器和模板中使用 controllerAs 语法，这意味着我们将属性设置在 this 上而不是 $scope 上。在 ES5 JavaScript 中对 this 进行作用域设置可能很棘手，因此我们分配 var ctrl = this；这有助于在嵌套函数中引用控制器时消除歧义。

```
code/upgrade/ng1/js/app.js

67 var makeNewPin = function() {
68   return {
69     "title": "Steampunk Cat",
70     "description": "A cat wearing goggles",
71     "user_name": "me",
72     "avatar_src": "images/avatars/me.jpg",
73     "src": "images/cats/pin.jpg",
74     "url": "http://cats.com",
75     "faved": false,
76     "id": Math.floor(Math.random() * 10000).toString()
77   }
78 }
79
80 ctrl.newPin = makeNewPin();
```

我们创建一个函数 makeNewPin，它包含引脚的默认结构和数据。我们还通过设置 ctrl.newPin 为调用此函数的值来初始化此控制器。

我们需要做的最后一件事是定义提交新引脚的函数：

```
code/upgrade/ng1/js/app.js

82 ctrl.submitPin = function() {
83   ctrl.saving = true;
84   $timeout(function() {
85     PinsService.addPin(ctrl.newPin).then(function() {
86       ctrl.newPin = makeNewPin();
87       ctrl.saving = false;
88       $state.go('home');
89     });
90   }, 2000);
91 }
```

本质上，这篇文章正在调用 PinsService.addPin 并创建一个新引脚。但这里还有几件其他事情正在发生。

在实际应用程序中，这几乎肯定会调用服务器。我们通过使用 $timeout 来模拟该效果。（也就是说，你可以删除 $timeout 函数，这仍然可以工作。它只是在这里故意减慢应用程序速度，以便我们有机会看到“保存中”指示器。）

我们想给用户一些指示，表明他们的引脚正在保存，因此我们设置 ctrl.saving = true。

我们调用 PinsService.addPin 并传入我们的 ctrl.newPin。addPin 返回一个 promise，因此在我们的 promise 函数中，我们

- 将 ctrl.newPin 恢复到原始值
- 我们将 ctrl.saving 设置为 false，因为我们已完成引脚保存
- 我们使用 $state 服务将用户重定向到主页，在那里我们可以看到我们的新引脚

以下是 AddController 的完整代码：

```
code/upgrade/ng1/js/app.js
.controller('AddController', function($state, PinsService, $timeout) {
  var ctrl = this;
  ctrl.saving = false;

  var makeNewPin = function() {
    return {
      "title": "Steampunk Cat",
      "description": "A cat wearing goggles",
      "user_name": "me",
      "avatar_src": "images/avatars/me.jpg",
      "src": "images/pins/cat.jpg",
      "url": "http://cats.com",
      "faved": false,
      "id": Math.floor(Math.random() * 10000).toString()
    }
  }

  ctrl.newPin = makeNewPin();

  ctrl.submitPin = function() {
    $timeout(function() {
      PinsService.addPin(ctrl.newPin).then(function() {
        ctrl.newPin = makeNewPin();
        ctrl.saving = false;
        $state.go('home');
      });
    }, 2000);
  }
}
```

## ng1: AddController 模板

我们的 /add 路由渲染 add.html 模板。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_674_0.png)

添加新引脚表单

模板使用 ng-model 将输入标签绑定到控制器上 newPin 的属性。

这里有趣的地方在于：

- 我们在提交按钮上使用 ng-click 来调用 ctrl.submitPin，并且
- 如果 ctrl.saving 为真值，我们显示“保存中...”消息

## code/upgrade/ng1/templates/add.html

```
<div class="container">
<div class="row">

<form class="form-horizontal">
<div class="form-group">
<label for="title"
class="col-sm-2 control-label">Title</label>
<div class="col-sm-10">
<input type="text"
class="form-control"
id="title"
placeholder="Title"
ng-model="ctrl.newPin.title">
</div>
</div>
<div class="form-group">
<label for="description"
class="col-sm-2 control-label">Description</label>
<div class="col-sm-10">
<input type="text"
class="form-control"
id="description"
placeholder="Description"
ng-model="ctrl.newPin.description">
</div>
</div>
<div class="form-group">
<label for="url"
class="col-sm-2 control-label">Link URL</label>
<div class="col-sm-10">
<input type="text"
class="form-control"
id="url"
</div>
</div>
```



```
40 </div>
41 
42 <div class="form-group">
43 <label for="url"
44 class="col-sm-2 control-label">Image URL</label>
45 <div class="col-sm-10">
46 <input type="text"
47 class="form-control"
48 id="url"
49 placeholder="Image URL"
50 ng-model="ctrl.newPin.src">
51 </div>
52 </div>
53 
54 <div class="form-group">
55 <div class="col-sm-offset-2 col-sm-10">
56 <button type="submit"
57 class="btn btn-default"
58 ng-click="ctrl.submitPin()">Submit</button>
59 </div>
60 </div>
61 <div ng-if="ctrl.saving">
62 Saving...
63 </div>
64 </form>
65 
66 </div>
67 </div>
```

## ng1: 总结
就是这样。这个应用的复杂度刚刚好，我们可以开始将其移植到 Angular。

## 构建混合应用

现在我们准备好开始在 AngularJS 1 应用中加入一些 Angular 了。

在浏览器中开始使用 Angular 之前，我们需要对项目结构做一些修改。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_677_0.png)

本示例的代码位于 code/conversion/hybrid。

运行方式：

```
1 npm install
2 npm start
```

然后在浏览器中打开 http://localhost:4200 – 请注意，这与上面纯 AngularJS 1 应用的 **不同的 URL**。

### 混合项目结构

创建混合应用的第一步是确保 ng1 和 ng2 都已作为依赖项加载。每个人的情况都会略有不同。

在本示例中，我们将 AngularJS 1 库（位于 js/vendor）进行了本地化，并从 npm 加载 Angular 库。

在你的项目中，你可能希望两者都进行本地化，使用 bower¹⁶⁶ 等。不过，使用 npm 对 Angular 非常方便，因此我们建议使用 npm 安装 Angular。

在构建混合应用时，我们面临的首要挑战之一是确保构建流程既能支持 JavaScript 文件，也能支持 TypeScript 文件，以及解析资源、类型定义等。

这里我们使用 Angular CLI（基于 Webpack）来构建此应用。我们将描述在 Angular CLI 中运行应用所需的具体步骤，但如果你已有现有的构建流程，可能需要一些额外工作来整理它。

### 使用 package.json 管理依赖项

你使用 npm 和 package.json 文件安装依赖项。以下是混合示例的 package.json：

¹⁶⁶ http://bower.io/

### code/upgrade/hybrid/package.json

```
{
"name": "hybrid",
"version": "0.0.0",
"license": "MIT",
"scripts": {
"ng": "ng",
"start": "ng serve --aot=false",
"build": "ng build",
"test": "ng test",
"lint": "ng lint",
"e2e": "ng e2e"
},
"private": true,
"dependencies": {
"@angular/animations": "9.0.0",
"@angular/common": "9.0.0",
"@angular/compiler": "9.0.0",
"@angular/core": "9.0.0",
"@angular/forms": "9.0.0",
"@angular/platform-browser": "9.0.0",
"@angular/platform-browser-dynamic": "9.0.0",
"@angular/router": "9.0.0",
"@angular/upgrade": "9.0.0-rc.14",
"core-js": "2.6.11",
"reflect-metadata": "0.1.13",
"rxjs": "6.5.4",
"tslib": "1.10.0",
"zone.js": "0.10.2"
},
"devDependencies": {
"@angular-devkit/build-angular": "0.900.1",
"@angular-devkit/build-optimizer": "0.900.0-rc.10",
"@angular/cli": "9.0.1",
"@angular/compiler-cli": "9.0.0",
"@angular/language-service": "9.0.0",
"@types/angular-ui-router": "1.1.40",
"@types/jasmine": "3.5.3",
"@types/jasminewd2": "2.0.8",
"@types/node": "12.12.26",
"codelyzer": "5.2.1",
"jasmine-core": "3.5.0",
"jasmine-spec-reporter": "4.2.1",
"karma": "4.3.0",
"karma-chrome-launcher": "3.1.0",
"karma-cli": "~0.1.0",
"karma-coverage-istanbul-reporter": "2.1.1",
"karma-jasmine": "2.0.1",
"karma-jasmine-html-reporter": "1.5.2",
"protractor": "5.4.3",
"ts-node": "8.3.0",
"tslint": "5.18.0",
"typescript": "3.7.5"
}
```

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_679_0.png)

如果你不熟悉某个包的作用，最好去了解一下。例如，rxjs 是提供我们可观察对象的库。

请注意，我们已包含 @angular/upgrade 包。该模块包含启动混合应用所需的工具。

### 编译我们的代码

在本示例中，我们将与 JavaScript AngularJS 1 代码一起使用 TypeScript。为此，我们将所有“旧”JavaScript 代码放在 js/ 文件夹中。

我们还想加载 AngularJS、angular-ui-router 和我们的 AngularJS 1 应用。为此，我们将在 .angular-cli.json 的 scripts 标签中包含它们。

```
{
 "apps": [
   {
   // ...
   "scripts": [
     "js/vendor/angular.js",
     "js/vendor/angular-ui-router.js",
     "js/app.js"
   ],
 },
 ]
}
```

此步骤可能因你的构建流程而异。例如，如果你有一个现有的 AngularJS 应用，可能已有将该应用构建为一个或几个文件（例如使用 Gulp 或其他构建系统）的构建流程。在这种情况下，如果你想将这些文件构建到 Angular CLI 项目中，可以有一个单独的步骤来构建这些文件并将它们导入到这里的“scripts”中。如果你想要更统一的工作流，则需要运行 `ng eject` 并从那里修改生成的 Webpack 文件。话虽如此，构建自定义 Webpack 配置超出了本书的范围。

当我们编写混合 ng2 应用时，**Angular 代码成为入口点**。这很合理，因为正是 Angular 提供了与 AngularJS 1 的向后兼容性。让我们仔细看看引导过程。

### 引导我们的混合应用

现在我们已准备好项目结构，让我们引导应用。如果你记得，使用 AngularJS 1 时，有两种方式可以引导应用：

- 1. 你可以在 HTML 中使用 `ng-app` 指令，例如 `ng-app='interestApp'`，或
- 2. 你可以在 JavaScript 中使用 `angular.bootstrap`

在混合应用中，我们使用来自 UpgradeAdapter 的新引导方法。由于我们将在代码中引导应用，请确保从 index.html 中移除 ng-app。

以下是我们代码的最小引导示例：

```
// import { upgrade/hybrid/src/app/app.module.ts
import {
  NgModule,
  forwardRef
} from '@angular/core';
import { CommonModule } from '@angular/common';
import { BrowserModule } from '@angular/platform-browser';

import { UpgradeAdapter } from '@angular/upgrade';
declare var angular: any;

/*
 * Create our upgradeAdapter
 */
const upgradeAdapter: UpgradeAdapter = new UpgradeAdapter(
  forwardRef(() => MyAppModule)); // <-- notice forward reference

// ...

// upgrade and downgrade components in here
// ...

/*
 * Create our app's entry NgModule
 */
@NgModule({
  declarations: [ MyNg2Component, ... ],
  imports: [
    CommonModule,
    BrowserModule
  ],
  providers: [ MyNg2Services, ... ]
})
class MyAppModule {}

/*
 * Bootstrap the App
 */
upgradeAdapter.bootstrap(document.body, ['interestApp']);
```

我们首先导入 UpgradeAdapter，然后创建其实例：`upgradeAdapter`。

但是，`UpgradeAdapter` 的构造函数需要一个我们将用于 Angular 应用的 `NgModule`，但我们尚未定义它！为了解决这个问题，我们使用 `forwardRef` 函数，它允许对下方声明的 `NgModule` 进行“前向引用”。

当我们定义 `NgModule MyAppModule`（或者具体到本应用中，将是 `InterestAppModule`）时，我们像定义任何其他 Angular `NgModule` 一样来定义它：我们放入 declarations、imports、providers 等。

最后，我们告诉 `upgradeAdapter` 在元素 `document.body` 上引导我们的应用，并指定我们 **AngularJS 1 应用** 的模块名称。

这将在我们的 Angular 应用中引导 AngularJS 1 应用！现在我们可以开始用 Angular 替换部分组件了。

### 我们将升级的内容

让我们讨论在本示例中将什么移植到 ng2，什么将保留在 ng1。

### 主页

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_683_0.png)

### 主页的 ng1 和 ng2 组件

首先要注意的是，我们将继续使用 ng1 来管理路由。当然，Angular 有自己的路由，你可以在我们的路由章节中阅读相关内容。但如果你在构建混合应用，可能已经配置了大量使用 AngularJS 1 的路由，因此在本示例中，我们将继续使用 ui-router 进行路由。

在主页上，我们将在 ng1 指令中嵌套一个 ng2 组件。在此示例中，我们将把“pin 控件”转换为 ng2 组件。也就是说，我们的 ng1 pin 指令将调用 ng2 pin-controls 组件，而 pin-controls 将渲染收藏心形图标。

这是一个小示例，展示了一个强大的想法：如何在 ng 版本之间无缝交换数据。





## 关于页面

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_684_0.png)

关于页面的 ng1 和 ng2 组件

我们还将在关于页面中使用 ng1 来处理路由和页眉。不过，在关于页面中，我们将用一个 ng2 组件（即 AddPinComponent）替换整个表单。

还记得吗，该表单会向 PinsService 添加一个新 pin，因此在这个示例中，我们需要想办法让 (ng1) PinsService 对 (ng2) AddPinComponent 可用。

另外，请记住，当添加新 pin 时，应用程序应重定向到主页。不过，要更改路由，我们需要在 AddPinComponent (ng2) 中使用 ui-router $state 服务 (ng1)。因此，我们还需要确保 $state 服务也可以在 AddPinComponent 中使用。

### 服务

到目前为止，我们已经讨论过两个将升级到 ng2 的 ng1 服务：

- PinsService and
- $state

我们还想探讨如何将一个 ng2 服务“降级”以供 ng1 使用。为此，本章后面我们将在 TypeScript/ng2 中创建一个 AnalyticsService，并与 ng1 共享。

### 清点

因此，回顾一下，我们将“交叉暴露”以下内容：

- 将 ng2 PinControlsComponent 降级到 ng1（用于 fav 按钮）
- 将 ng2 AddPinComponent 降级到 ng1（用于添加 pin 页面）
- 将 ng2 AnalyticsService 降级到 ng1（用于记录事件）
- 将 ng1 PinsService 升级到 ng2（用于添加新 pin）
- 将 ng1 $state 服务升级到 ng2（用于控制路由）

### 小插曲：类型文件

TypeScript 的一大优点是编译时类型检查。但是，如果你正在构建混合应用，我猜你有大量未类型化的 JavaScript 代码需要集成到这个项目中。

当你尝试从 TypeScript 使用 JavaScript 代码时，可能会遇到编译器错误，因为编译器不知道你的 JavaScript 对象的结构。你可以尝试将所有内容强制转换为 <any>，但这很丑陋且容易出错。

更好的解决方案是，为 TypeScript 编译器提供自定义类型装饰器。这样编译器就能强制执行你的 JavaScript 代码的类型。

例如，还记得我们在 ng1 应用的 makeNewPin 中是如何创建 pin 对象的吗？

```
code/upgrade/ng1/js/app.js

67 var makeNewPin = function() {
68 return {
69 "title": "Steampunk Cat",
70 "description": "A cat wearing goggles",
71 "user_name": "me",
72 "avatar_src": "images/avatars/me.jpg",
73 "src": "images/pins/cat.jpg",
74 "url": "http://cats.com",
75 "faved": false,
76 "id": Math.floor(Math.random() * 10000).toString()
77 }
78 }
79
80 ctrl.newPin = makeNewPin();
```

如果我们能告诉编译器这些对象的结构，而不必到处使用 any，那将很不错。

此外，我们将在 Angular / TypeScript 中使用 ui-router $state 服务，并且还需要告诉编译器那里有哪些可用函数。

因此，虽然提供 TypeScript 自定义类型定义是一项 TypeScript（而非 Angular 特定）的琐事，但我们仍然需要去做。而且很多人还没有做这件事，因为在出版时 TypeScript 相对较新。

因此，在本节中，我想带你了解如何在 TypeScript 中处理自定义类型定义。

> 如果你已经熟悉如何创建和使用 TypeScript 类型定义文件，可以安全地跳过本节。

### 类型文件

在 TypeScript 中，我们可以通过编写类型定义文件来描述代码的结构。类型定义文件通常以 .d.ts 为扩展名。

通常，当你编写 TypeScript 代码时，不需要编写 .d.ts，因为你的 TypeScript 代码本身包含类型。当我们有一些外部 JavaScript 代码，想要事后为其添加类型时，才会编写 .d.ts 文件。

例如，在描述我们的 pin 对象时，我们可以像这样为其编写一个接口：

```
code/upgrade/hybrid/src/js/app.ts

interface Pin {
  title: string;
  description: string;
  user_name: string;
  avatar_src: string;
  src: string;
  url: string;
  faved: boolean;
  id: string;
}
```

请注意，我们不是在声明一个类，也不是在创建一个实例。相反，我们正在定义接口的形状（类型）。

为了使用 .d.ts 文件，你需要告诉 TypeScript 编译器它们在哪里。最简单的方法是在 typings.d.ts 中添加一个引用。例如，在 typings.d.ts 中我们会添加这个：

```
/// <reference path="./js/app.d.ts" />
```

我们稍后会编写 app.d.ts。首先，让我们探索一个用于帮助处理第三方 TypeScript 定义文件的工具：typings。

### 带有 @types 的第三方库

TypeScript 允许通过 NPM 加载第三方类型。

我们将在应用中使用 angular-ui-router，因此让我们安装 angular-ui-router 的类型定义。要完成此设置，我们只需安装 @types/angular-ui-router 包。

```
npm install @types/angular-ui-router --save
```

现在，默认情况下，TypeScript 将从 node_modules/@types/ 目录读取类型。我们稍后将看看如何在代码中使用这些类型。

### 自定义类型文件

能够使用第三方类型文件很棒，但会有类型文件不存在的情况：尤其是在我们自己的代码中。

通常，当我们编写自定义类型文件时，我们会将文件与相应的 JavaScript 代码放在一起。所以让我们创建文件 js/app.d.ts：

```
code/upgrade/hybrid/src/js/app.d.ts
interface Pin {
  title: string;
  description: string;
  user_name: string;
  avatar_src: string;
  src: string;
  url: string;
  faved: boolean;
  id: string;
}

interface PinsService {
  pins(): Promise<Pin[]>;
  addPin(pin: Pin): Promise<any>;
}
```

在这里，我们正在进行“环境声明”，其思想是我们正在定义一个并非源自 TypeScript 文件的变量。在这种情况下，我们正在定义两个接口：

- Pin
- PinsService

Pin 接口描述了 pin 对象的键和值类型。

PinsService 接口描述了我们 PinsService 上两个方法的类型。

- pins() 返回一个 Pins 数组的 Promise
- addPin() 接受一个 Pin 作为参数并返回一个 Promise

### 了解更多关于编写类型定义文件

如果你想了解更多关于编写 .d.ts 文件的信息，请查看这些有用的链接：

- TypeScript 手册：使用其他 JavaScript 库
- TypeScript 手册：编写定义文件
- 快速提示：TypeScript declare 关键字

现在我们已经设置好这个文件，TypeScript 将知道我们代码中的 Pin 和 PinsService 类型。

### 编写 ng2 PinControlsComponent

既然我们已经搞清楚了类型定义，让我们把注意力重新放回混合应用上。

我们要做的第一件事是编写 ng2 PinControlsComponent。这将是一个嵌套在 ng1 指令中的 ng2 组件。PinControlsComponent 显示 fav 心形图标并切换 pin 的 fav 状态。

接下来，让我们编写我们的组件：

```
code/upgrade/hybrid/src/app/pin-controls/pin-controls.component.ts

import {
  Component,
  Input,
  Output,
  EventEmitter
} from "@angular/core";

@Component({
  selector: 'pin-controls',
  templateUrl: './pin-controls.component.html',
  styleUrls: ['./pin-controls.component.css']
})
export class PinControlsComponent {
  @Input() pin: Pin;
  @Output() faded: EventEmitter<Pin> = new EventEmitter<Pin>();

  toggleFav(): void {
    this.faded.emit(this.pin);
  }
}
```

请注意，这里我们将匹配元素 pin-controls。

我们的模板与 ng1 版本非常相似，只是我们使用了 ng2 模板语法来处理 (click) 和 *ngIf。

现在是组件定义类：

```
code/upgrade/hybrid/src/app/pin-controls/pin-controls.component.html

<div class="controls">
  <div class="heart">
    <a (click)="toggleFav()">
      <img src="assets/images/icons/Heart-Empty.png" *ngIf="!pin.faved" />
      <img src="assets/images/icons/Heart-Red.png" *ngIf="pin.faved" />
    </a>
  </div>
</div>
```

请注意，与在 @Component 装饰器中指定输入和输出不同，在这里我们直接使用 @Input 注释类上的属性。





和 @Output 装饰器。这是一种方便的方式，让我们可以为这些属性提供类型定义。

该组件将接收一个名为 pin 的输入，即我们正在控制的 Pin 对象。该组件指定一个名为 faved 的输出。这与我们在 ng1 应用中做的方式略有不同。如果你查看 toggleFav，我们所做的就是发射（通过 EventEmitter）当前的 pin。

这里的想法是，我们已经在 ng1 中实现了如何更改 faved 状态，并且可能不想在 ng2 中重新实现该功能（你可能想要，这取决于你们团队的约定）。

## 使用 ng2 PinControlsComponent

既然我们有了一个 ng2 pin-controls 组件，现在可以在 AngularJS 1 模板中使用它了。以下是我们 pin.html 模板的当前样子：

```
code/upgrade/hybrid/src/assets/templates/pin.html

<div class="col-sm-6 col-md-4">
<div class="thumbnail">
<div class="content">
<img ng-src="{{pin.src}}" class="img-responsive">
<div class="caption">
<h3>{{pin.title}}</h3>
<p>{{pin.description | truncate:100}}</p>
</div>
<div class="attribution">
<img ng-src="{{pin.avatar_src}}" class="img-circle">
<h4>{{pin.user_name}}</h4>
</div>
</div>
<div class="overlay">
<pin-controls [pin]="pin" (faved)="toggleFav($event)"></pin-controls>
</div>
</div>
</div>
```

此模板用于 ng1 指令，我们可以使用 ng-src 等 ng1 指令。但是，请注意我们使用 ng2 pin-controls 组件的那一行：

```
<pin-controls [pin]="pin"
(faved)="toggleFav($event)"></pin-controls>
```

这里有趣的是，我们使用了 ng2 输入括号语法 [pin] 和 ng2 输出括号语法 (faved)。

在混合应用中，**当你在 ng1 中使用 ng2 指令时，仍然使用 ng2 语法。** 通过我们的输入 [pin]，我们传递来自 ng1 指令作用域的 pin。

通过我们的输出 (faved)，我们调用 ng1 指令作用域上的 toggleFav 函数。请注意，我们在这里所做的是：我们没有在 ng2 指令内修改 pin.faved 状态（虽然我们可以这样做）。相反，我们要求 ng2 PinControlsComponent 在 toggleFav 被调用时简单地发射 pin。（如果这令人困惑，请再次查看 PinControlsComponent 中的 toggleFav。）

再次强调，我们这样做的原因是展示如何在 ng1 中保留现有功能（scope.toggleFav），同时开始将组件移植到 ng2。在此示例中，ng1 pin 指令监听 ng2 PinControlsComponent 上的 faved 事件。

如果你现在刷新页面，会发现它无法工作。这是因为我们还需要做一件事：将 PinControlsComponent 降级为 ng1。

## 将 ng2 PinControlsComponent 降级为 ng1

跨 ng2/ng1 边界使用组件的最后一步是使用我们的 UpgradeAdapter 来降级我们的组件（或者升级，稍后我们会看到）。

我们在 app.module.ts 文件中执行此降级操作

首先，我们需要导入必要的库并声明 angular 变量：

```
code/upgrade/hybrid/src/app/app.module.ts

import {
  NgModule,
  forwardRef
} from "@angular/core";
import { UpgradeAdapter } from "@angular/upgrade";
import { BrowserModule } from "@angular/platform-browser";
import { FormsModule } from "@angular/forms";
import { HttpClientModule } from "@angular/common/http";
import { AppComponent } from "./app.component";
import { AddPinComponent } from "./add-pin/add-pin.component";
import { PinControlsComponent } from "./pin-controls/pin-controls.component";
import { AnalyticsService } from "./analytics.service";

declare var angular: any;
```

然后，我们以（几乎）正常的 ng1 方式创建一个 .directive：

```
code/upgrade/hybrid/src/app/app.module.ts

declare var angular: any;

/* Create our upgradeAdapter */
export const upgradeAdapter: UpgradeAdapter = new UpgradeAdapter(
  forwardRef(() => AppModule));
/* Expose our ng2 content to ng1 */
angular.module('interestApp')
  .directive('pinControls',
    upgradeAdapter.downgradeNg2Component(PinControlsComponent))
```

请记住，我们的 ng1 应用调用 angular.module('interestApp', [])。也就是说，我们的 ng1 应用已经向 angular 注册了 interestApp 模块。

现在我们想通过调用 angular.module('interestApp') 来查找该模块，然后向其中添加指令，就像我们在 ng1 中通常做的那样。

### angular.module 的 getter 和 setter 语法

如果你记得，当我们将数组作为第二个参数传递给 angular.module() 时，我们正在创建一个模块。也就是说，angular.module('foo', []) 会创建模块 foo。非正式地，我们称之为“setter”语法。

同样，如果我们省略数组，我们就是在获取一个模块（假设该模块已经存在）。也就是说，angular.module('foo') 会获取模块 foo。我们称之为“getter”语法。

在此示例中，如果你忘记这个区别并在 app.ts（ng2）中调用 angular.module('interestApp', []），则会意外覆盖现有的 interestApp 模块，导致应用无法工作。请小心！

我们正在调用 .directive 并创建一个名为 'pinControls' 的指令。这是标准的 ng1 做法。对于第二个参数，即指令定义对象（DDO），我们不会手动创建 DDO。相反，我们调用 upgradeAdapter.downgradeNg2Component。downgradeNg2Component 会将我们的 PinControlsComponent 转换为 ng1 兼容的指令。非常方便。

现在如果你尝试刷新，会发现收藏功能和以前一样正常，只不过现在我们是在 ng1 中嵌入了 ng2！

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_694_0.png)

收藏功能运行完美

## 使用 ng2 添加 Pin

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_695_0.png)

## 添加新 Pin 表单

如果你记得，此页面执行三项操作：

- 1. 向用户展示一个用于描述 pin 的表单
- 2. 使用 PinsService 将新 pin 添加到 pin 列表中
- 3. 将用户重定向到主页

让我们思考一下如何从 ng2 完成这些操作。

Angular 提供了一个强大的表单库。因此这里没有复杂之处。我们将编写一个标准的 ng2 表单。

但是 PinsService 来自 ng1。通常我们在 ng1 中有许多现有服务，没有时间全部升级它们。因此，在此示例中，我们将保持 PinsService 作为 ng1 对象，并将其注入到 ng2 中。

同样，我们在 ng1 中使用 ui-router 进行路由。要在 ui-router 中更改页面，我们必须使用 $state 服务，这是一个 ng1 服务。

因此，我们要做的是将 PinsService 和 $state 服务从 ng1 升级到 ng2。这再简单不过了。

## 将 ng1 PinsService 和 $state 升级到 ng2

要升级 ng1 服务，我们调用 upgradeAdapter.upgradeNg1Provider：

```
/*
 * Expose our ng1 content to ng2
 */
upgradeAdapter.upgradeNg1Provider('PinsService');
upgradeAdapter.upgradeNg1Provider('$state');
```

就这样。现在我们可以像这样将 ng1 服务 @Inject 到 ng2 组件中：

```
// angular.ui.IStateService is available because we've
// installed @types/angular-ui-router in our package.json
type IStateService = angular.ui.IStateService;

class AddPinComponent {
  constructor(@Inject('PinsService') public pinsService: PinsService,
              @Inject('$state') public uiState: IStateService) {
  }
  // ...
  // now you can use this.pinsService
  // or this.uiState
}
```

在这个构造函数中，有几点需要注意：

@Inject 装饰器表示，我们希望下一个变量被赋值为注入解析到的值。在第一种情况下，那就是我们的 ng1 PinsService。

在 TypeScript 中，在构造函数中使用 public 关键字是将该变量赋值给 this 的简写。也就是说，当我们说 public pinsService 时，我们的意思是：

- 在该类的实例上声明一个 pinsService 属性
- 将构造函数参数 pinsService 赋值给 this.pinsService

结果是我们可以在整个类中访问 this.pinsService。

最后，我们定义要注入的两个服务的类型：PinsService 和 IStateService。

PinsService 来自我们之前定义的 app.d.ts：

```
code/upgrade/hybrid/src/js/app.ts

interface PinsService {
  pins(): Promise<Pin[]>;
  addPin(pin: Pin): Promise<any>;
}
```

IStateService 来自 ui-router 的类型定义，我们使用 typings 安装了它。

通过告诉 TypeScript 这些服务的类型，我们在编写代码时可以享受类型检查。

让我们编写 AddPinComponent 的其余部分。

## 编写 ng2 AddPinComponent

我们首先导入需要的类型：



```
code/upgrade/hybrid/src/app/add-pin/add-pin.component.ts
1 declare var angular: any;
2 import {
3   Component,
4   Inject
5 } from '@angular/core';
6 // angular.ui.IStateService is available because we've
7 // installed types@angular-ui-router in our package.json
8 type IStateService = angular.ui.IStateService;
```

再次注意，我们正在导入自定义类型 Pin 和 PinsService。我们还从 angular-ui-router 导入 IStateService。

## AddPinComponent @Component

我们的 @Component 非常简单：

```
code/upgrade/hybrid/src/app/add-pin/add-pin.component.ts
10 @Component({
11   selector: 'add-pin',
12   templateUrl: './add-pin.component.html',
13   styleUrls: ['./add-pin.component.css']
14 })
```

## AddPinComponent 模板

我们使用 templateUrl 加载模板。在该模板中，我们设置表单与 ng1 表单类似，只是使用了 ng2 表单指令。

> 我们不会在此深入描述 ngModel / ngSubmit。如果你想了解 Angular 表单的工作原理，请查看表单章节，我们会在其中深入介绍表单。

```
code/upgrade/hybrid/src/app/add-pin/add-pin.component.html
<div class="container">
<div class="row">
<form (ngSubmit)="onSubmit()"
class="form-horizontal">
<div class="form-group">
<label for="title"
class="col-sm-2 control-label">Title</label>
<div class="col-sm-10">
<input type="text"
class="form-control"
id="title"
name="title"
placeholder="Title"
[(ngModel)]="newPin.title">
</div>
</div>
```

这里我们使用了两个指令：ngSubmit 和 ngModel。

我们在表单上使用 (ngSubmit) 来在提交表单时调用 onSubmit 函数。（我们将在下面的 AddPinComponent 控制器中定义 onSubmit。）

我们使用 [(ngModel)] 将标题输入标签的值绑定到控制器上的 newPin.title 值。

以下是模板的完整列表：

```
code/upgrade/hybrid/src/app/add-pin/add-pin.component.html
<div class="container">
<div class="row">
<form (ngSubmit)="onSubmit()"
class="form-horizontal">
<div class="form-group">
<label for="title"
class="col-sm-2 control-label">Title</label>
<div class="col-sm-10">
<input type="text"
class="form-control"
id="title"
name="title"
placeholder="Title"
[(ngModel)]="newPin.title">
</div>
</div>
<div class="form-group">
<label for="description"
class="col-sm-2 control-label">Description</label>
<div class="col-sm-10">
<input type="text"
class="form-control"
id="description"
name="description"
placeholder="Description"
[(ngModel)]="newPin.description">
</div>
</div>
<div class="form-group">
<label for="url"
class="col-sm-2 control-label">Link URL</label>
<div class="col-sm-10">
<input type="text"
class="form-control"
id="url"
name="url"
placeholder="Link URL"
[(ngModel)]="newPin.url">
</div>
</div>
<div class="form-group">
<label for="url"
class="col-sm-2 control-label">Image URL</label>
<div class="col-sm-10">
<input type="text"
class="form-control"
id="url"
name="url"
placeholder="Image URL"
[(ngModel)]="newPin.src">
</div>
</div>
</div>
<div class="form-group">
    <div class="col-sm-offset-2 col-sm-10">
        <button type="submit"
            class="btn btn-default">
            Submit</button>
    </div>
</div>
<div ngIf="saving">
    Saving...
</div>
</form>
```

## AddPinComponent 控制器

现在我们可以定义 AddPinComponent。我们首先设置两个实例变量：

```
export class AddPinComponent {
    saving = false;
    newPin: Pin;
}
```

我们使用 saving 向用户指示保存正在进行中，并使用 newPin 存储我们正在处理的 Pin。

```
constructor(@Inject('PinsService') private pinsService: PinsService,
    @Inject('$state') private uiState: IStateService) {
    this.newPin = this.makeNewPin();
}
```

在构造函数中，我们像上面讨论的那样注入服务。我们还将 this.newPin 设置为 makeNewPin 的值，我们现在将定义它：

```
code/upgrade/hybrid/src/app/add-pin/add-pin.component.ts

24   makeNewPin(): Pin {
25     return {
26       title: 'Steampunk Cat',
27       description: 'A cat wearing goggles',
28       user_name: 'me',
29       avatar_src: '/assets/images/avatars/me.jpg',
30       src: '/assets/images/pins/cat.jpg',
31       url: 'http://cats.com',
32       faved: false,
33       id: Math.floor(Math.random() * 10000).toString()
34     };
35   }
```

这与我们在 ng1 中定义的方式非常相似，只不过现在我们有了类型化的好处。

当表单提交时，我们调用 onSubmit。让我们来定义它：

```
code/upgrade/hybrid/src/app/add-pin/add-pin.component.ts

37   onSubmit(): void {
38     this.saving = true;
39     console.log('submitted', this.newPin);
40     setTimeout(() => {
41       this.pinService.addPin(this.newPin).then(() => {
42         this.newPin = this.makeNewPin();
43         this.saving = false;
44         this.uiState.go('home');
45       });
46     }, 2000);
47   }
```

同样，我们使用超时来模拟如果需要调用服务器来保存此 pin 时会发生的情况。在这里，我们使用 setTimeout。将其与我们在 ng1 中定义此函数的方式进行比较：

```
code/upgrade/ng1/js/app.js

82 ctrl.submitPin = function() {
83 ctrl.saving = true;
84 $timeout(function() {
85 PinsService.addPin(ctrl.newPin).then(function() {
86 ctrl.newPin = makeNewPin();
87 ctrl.saving = false;
88 $state.go('home');
89 });
90 }, 2000);
91 }
```

请注意，在 ng1 中我们必须使用 $timeout 服务。为什么呢？因为 ng1 基于 digest loop。如果你在 ng1 中使用 setTimeout，那么当回调函数被调用时，它处于 Angular 的“外部”，因此除非有东西触发 digest loop（例如使用 $scope.apply），否则你的更改不会被传播。

然而在 ng2 中，我们可以直接使用 setTimeout，因为 ng2 中的变更检测使用 Zones，因此或多或少是自动的。我们不需要以同样的方式担心 digest loop，这真的很不错。

在 onSubmit 中，我们通过以下方式调用 PinsService：

```
this.pinsService.addPin(this.newPin).then(() => {
 // ...
 });
```

同样，PinsService 可通过 this.pinsService 访问，因为我们是这样定义构造函数的。编译器不会报错，因为我们在 app.d.ts 中规定 addPin 将 Pin 作为第一个参数：

```
code/upgrade/hybrid/src/js/app.d.ts

13 pins(): Promise<Pin[]>;
14 addPin(pin: Pin): Promise<any>;
15 }
```

我们还将 this.newPin 定义为 Pin。

addPin 解析后，我们使用 makeNewPin 重置 pin 并将 this.saving 设置为 false。

要返回主页，我们使用 ui-router 的 $state 服务，我们将其存储为 this.uiState。因此，我们可以通过调用 this.uiState.go('home') 来更改状态。

## 使用 AddPinComponent

现在让我们使用 AddPinComponent。

## 降级 ng2 AddPinComponent

要使用 AddPinComponent，我们需要将其降级：

```
code/upgrade/hybrid/src/app/app.module.ts

27 angular.module('interestApp',)
28 .directive('pinControls',
29 upgradeAdapter.downgradeNg2Component(PinControlsComponent))
30 .directive('addPin',
31 upgradeAdapter.downgradeNg2Component(AddPinComponent));
```

这将在 ng1 中创建 addPin 指令，它将匹配标签 `<add-pin>`。

## 路由到 add-pin

为了使用我们的新 AddPinComponent 页面，我们需要将其放置在 ng1 应用中的某个位置。我们要做的是获取路由器中的 add 状态，并将 `<add-pin>` 指令设置为模板：

```
code/upgrade/hybrid/src/app/app.js

.state('add', {
    template: "<add-pin></add-pin>",
    url: '/add',
    resolve: {
        'pins': function(PinsService) {
            return PinsService.pins();
        }
    }
})
```

## 将 ng2 服务暴露给 ng1

到目前为止，我们已经将 ng2 组件降级以在 ng2 中使用，并将 ng1 服务升级以在 ng2 中使用。但随着我们的应用开始转向 ng2，我们可能会开始使用 TypeScript/ng2 编写希望暴露给 ng1 代码的服务。

让我们在 ng2 中创建一个简单的服务：一个“分析”服务，用于记录事件。

其想法是，我们的应用中有一个 AnalyticsService，我们用它来 recordEvents。实际上，我们只是将事件 console.log 并将其存储在数组中。但这让我们有机会专注于重要的事情：描述如何将 ng2 服务与 ng1 共享。

## 编写 AnalyticsService

让我们来看看 AnalyticsService 的实现：



`code/upgrade/hybrid/src/app/analytics.service.ts`

```ts
import { Injectable } from '@angular/core';

/**
 * Analytics Service records metrics about what the user is doing
 */
@Injectable()
export class AnalyticsService {
  events: string[] = [];

  public recordEvent(event: string): void {
    console.log('Event: {event}');
    this.events.push(event);
  }
}
```

这里有两点需要注意：1. recordEvent 和 2. 可注入性（Injectable）

recordEvent 非常直接：我们接收一个 event: string，将其记录下来，并存储在 events 中。在你的应用程序中，你可能会将事件发送到 Google Analytics 或 Mixpanel 之类的外部服务。

要使此服务可注入，我们需要做两件事：1. 使用 @Injectable 注解类，以及 2. 将令牌 AnalyticsService 绑定到此类。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_706_0.png)

@Injectable 装饰器的真正含义是，其他依赖项可以被注入到此服务中，但建议将其添加到所有服务中，即使那些没有依赖项的服务也是如此。有关 @Injectable 的更多信息，请阅读依赖注入一章。

现在 Angular 将管理此服务的单例，我们可以在需要的地方注入它。

## 将 ng2 的 AnalyticsService 降级为 ng1

在 ng1 中使用 AnalyticsService 之前，我们需要先将其降级。

将 ng2 服务降级到 ng1 的过程与降级指令的过程类似，但多了一步：我们需要确保 AnalyticsService 在我们的 NgModule 的 providers 列表中：

`code/upgrade/hybrid/src/app/app.module.ts`

```ts
@NgModule({
  declarations: [
    AppComponent,
    AddPinComponent,
    PinControlsComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpClientModule
  ],
  providers: [
    AnalyticsService
  ]
})
export class AppModule { }
```

然后我们可以使用 downgradeNg2Provider：

`code/upgrade/hybrid/src/app/app.module.ts`

```ts
angular.module('interestApp')
  .factory('AnalyticsService',
    upgradeAdapter.downgradeNg2Provider(AnalyticsService));
```

我们调用 angular.module('interestApp') 来获取我们的 ng1 模块，然后像在 ng1 中一样调用 .factory。要降级服务，我们调用 upgradeAdapter.downgradeNg2Provider(AnalyticsService)，它将我们的 AnalyticsService 包装在一个函数中，以将其适配为 ng1 工厂。

## 在 ng1 中使用 AnalyticsService

现在我们可以将 ng2 的 AnalyticsService 注入到 ng1 中。假设我们想要在每次访问 HomeController 时记录下来。我们可以这样记录此事件：

`code/upgrade/hybrid/src/js/app.js`

```js
.controller('HomeController', function(pins, AnalyticsService) {
  AnalyticsService.recordEvent('HomeControllerVisited');
  this.pins = pins;
})
```

在这里，我们像注入普通 ng1 服务一样注入 AnalyticsService 并调用 recordEvent。太棒了！

我们可以在 ng1 中任何会使用注入的地方使用此服务。例如，我们还可以将 AnalyticsService 注入到我们的 ng1 pin 指令中：

`code/upgrade/hybrid/src/js/app.js`

```js
.directive('pin', function(AnalyticsService) {
  return {
    restrict: 'E',
    templateUrl: '/assets/templates/pin.html',
    scope: {
      'pin': '=item'
    },
    link: function(scope, elem, attrs) {
      scope.toggleFav = function() {
        AnalyticsService.recordEvent('PinFaved');
        scope.pin.faved = !scope.pin.faved;
      }
    }
  }
})
```

## 总结

现在你拥有开始将 ng1 应用升级为 ng1/ng2 混合应用所需的所有工具。ng1 和 ng2 之间的互操作性非常出色，我们要感谢 Angular 团队让这一切变得如此简单。

能够在 ng1 和 ng2 之间交换指令和服务，使开始升级应用变得非常容易。我们并不总能一夜之间将应用升级到 ng2，但 UpgradeAdapter 让我们可以开始使用 ng2，而无需丢弃旧代码。

## 参考资料

如果你想了解更多关于混合 Angular 应用的信息，以下是一些资源：

- 官方 Angular 升级指南^150
- Angular2 升级规范测试^151
- DowngradeNg2ComponentAdapter 的 Angular2 源代码^152

150 https://angular.io/docs/ts/latest/guide/upgrade.html
151 https://github.com/angular/angular/blob/master/modules/angular2/test/upgrade/upgrade_spec.ts
152 https://github.com/angular/angular/blob/master/modules/angular2/src/upgrade/downgrade_ng2_adapter.ts

# NativeScript：面向 Angular 开发者的移动应用程序

在本章中，我们将介绍如何构建你的第一个 NativeScript 应用。NativeScript 是一个庞大的主题，足以单独成书。

在这里，我们将为 Angular 开发者解释 NativeScript。在本章结束时，你将了解 NativeScript 与“常规” Angular Web 应用之间的区别，并具备使用 NativeScript 和 Angular 创建自己的原生应用的基础。

由于 Angular 的设计初衷是不绑定任何特定的部署平台，你可以将大部分 Web 应用代码用于 Web 之外的场景并进行复用。

企业不仅拥有一个功能完善的 Web 应用程序，还拥有一个配套的移动应用程序，这已成为常态。几年前，公司需要花费无数资金来资助一支 iOS 和 Android 开发团队，才能完成创建移动应用程序的相同任务。

有了 Angular，移动开发不仅变得更便宜，而且更易于维护和高效。

## 什么是 NativeScript？

NativeScript 是一个跨平台移动开发框架，它利用你已经熟悉的技术：JavaScript、CSS，当然还有 Angular。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_711_0.png)

NativeScript 展示

使用 NativeScript，开发者可以使用单个共享代码库构建原生 iOS 和 Android 应用程序。

## NativeScript 与其他流行框架的区别

NativeScript 并不是第一个或唯一一个使用单个代码库轻松开发 Android 和 iOS 应用程序的框架。移动开发框架可分为两类：混合移动和原生移动。

## 混合移动应用程序

混合移动框架包括 Ionic Framework^133、PhoneGap^134、Apache Cordova^135 和 Onsen UI^136 等。这些框架允许你开发

- 133 https://ionicframework.com/
- 134 http://phonegap.com/
- 135 https://cordova.apache.org/
- 136 https://onsen.io/

使用 Web 技术开发移动应用程序，但将这些移动应用程序渲染在所谓的 Web 视图中。Web 视图本质上是一个 Web 浏览器，它允许你使用具有完整 DOM 支持的 HTML 来渲染所有组件。

Web 视图的便利性并非没有局限性。使用 Web 视图渲染移动应用程序的最大缺陷在于性能。即使拥有相同版本的 Android 或 iOS，并非所有移动设备都受到同等对待。存在成千上万种不同的移动手持设备，它们的硬件和处理能力各不相同，更不用说所有定制版的 Android 了。正因如此，Web 视图性能的稳定性非常差，导致一些用户拥有出色的用户体验，而另一些用户则几乎无法使用这些应用程序。

## 原生移动应用程序

使用 NativeScript^137、React Native^138 和 Xamarin^139 等框架构建的原生移动应用程序不会在 Web 视图中渲染。这些应用程序使用 Google 和 Apple 提供给开发者的原生 UI 组件，因此不会遭受性能不稳定的问题。

那么，如何在可用的原生移动框架之间进行选择呢？简单的答案是根据它们各自的底层开发技术进行选择。React Native 使用 ReactJS，这是一种面向 Web 开发者的常见 JavaScript 框架；Xamarin 使用 C#，这是一种面向 .NET 开发者的常见开发语言。NativeScript 当然使用 Angular。

作为 Angular 开发者，选择 NativeScript 路线是合理的，因为我们可以在保持熟悉的 Angular 开发体验的同时，获得出色的原生性能。

## NativeScript 的系统和开发要求是什么？

NativeScript 没有超出开发基于 Objective-C 的 iOS 应用程序或基于 Java 的 Android 应用程序所需条件之外的系统要求。





例如，假设你想要构建并部署一个使用 NativeScript 开发的 Android 应用程序。你至少需要以下内容：

- Windows、Linux 或 Mac
- Java 开发工具包 (JDK) 8+
- 4GB 硬盘空间
- 4 GB 内存

上述系统和软件要求是安装和使用 Android SDK 所必需的。

如果你想要使用 NativeScript 构建并部署 iOS 应用程序，要求会略有不同：

- Mac
- Xcode 7+
- 5GB 硬盘空间
- 4 GB 内存

这里的主要区别在于需要一台 Mac。虽然你可以使用 NativeScript 开发 Android 和 iOS 应用程序，但除非你使用 Mac，否则无法实际构建和部署 iOS 应用程序。这是由于 Apple 而存在的限制。

从开发角度来看，NativeScript 使用 Node Package Manager (NPM)，这是 Node.js 的一部分，作为 Angular 开发者你可能已经安装了它。使用 NPM，可以通过以下命令安装 NativeScript CLI：

```
npm install -g nativescript
```

## 安装 NativeScript

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_714_0.png)

可通过运行 `tns --help` 或 `tns help` 查看可用命令列表，如果你希望在 Web 浏览器而不是命令提示符或终端中查看它们。

有关在 Mac、Windows 和 Linux 上安装 NativeScript 的更多信息，请访问 NativeScript 安装文档¹⁰⁰。

> 进行原生应用开发需要安装大量工具。一切安装妥当后，NativeScript 开发相对顺畅，但如果在安装 NativeScript 构建工具时遇到任何问题，请务必访问上述 URL。

使用 NativeScript CLI，可以使用 Angular 开发原生移动应用程序。

¹⁰⁰ https://docs.nativescript.org/start/quick-setup.html

## 使用 NativeScript 和 Angular 创建你的第一个移动应用程序

要成功使用 Angular 开发 NativeScript 应用程序，你应该已经安装了 NativeScript CLI 工具，并安装了 Xcode 或 Android SDK，或两者皆安。

这里的目标是熟悉移动应用程序创建流程，以及 Angular Web 应用程序与 Angular NativeScript 应用程序之间的一些 UX 和 UI 差异。

使用命令提示符 (Windows) 或终端 (Mac 和 Linux)，执行以下操作：

```
tns create NgProject --ng
```

上述命令将在命令行的当前活动目录位置创建一个名为 NgProject 的项目目录。--ng 标志表示我们要创建一个带有 TypeScript 的 Angular 项目。必须使用 --ng 标志，因为 NativeScript 构建移动应用程序不需要 Angular。它是一个选项，我们将充分利用它。

### 为跨平台部署添加构建平台

虽然项目已创建并可进行积极开发，但未启用 Android 或 iOS 等构建平台用于构建和部署。

要针对特定平台构建，必须先添加它。使用 NativeScript CLI，执行以下操作：

```
tns platform add [platform]
```

只需将 [platform] 替换为 android 或 ios，具体取决于你想添加哪个，请记住 iOS 需要安装了 Xcode 的 Mac。

## 构建和测试 Android 和 iOS

当应用程序准备好进行测试或部署到应用商店时，我们可以使用一些 NativeScript CLI 命令。在部署之前，你可能希望在设备或模拟器上测试应用程序。使用命令行，执行以下操作来模拟应用程序：

```
tns emulate [platform]
```

将 [platform] 替换为 android 或 ios 将在指定模拟器中启动应用程序。要在设备上测试应用程序，请在设备连接到开发机器时，将 emulate 替换为 run。

```
tns run [platform]
```

模拟过程通常需要一些时间，因为过程中会发生大量重新编译。为了使开发更高效，NativeScript CLI 提供了名为 live-sync 的实时重新加载功能。我们可以通过在终端中执行以下命令来利用此功能：

```
tns livesync [platform] --emulator --watch
```

将 [platform] 替换为 android 或 ios 后，对 TypeScript、CSS 或 HTML 文件的更改将自动部署到 Android 或 iOS 模拟器，这比严格模拟应用程序要快得多。

说到将我们的应用部署到应用商店，我们可以使用以下命令：

```
tns build [platform]
```

将 [platform] 替换为相应的平台后，将创建二进制文件和构建包。

## 安装 JavaScript、Android 和 iOS 插件及包

与任何 Angular Web 应用程序一样，有外部组件可用于使开发过程更轻松。这也适用于 NativeScript 应用程序。

大多数 JavaScript 包都可以在 NativeScript 应用程序中使用，只要不依赖 DOM。如前所述，NativeScript 作为原生框架，不使用 Web 视图，也没有 DOM 的概念。JavaScript 库可以通过 NPM 引入，例如：

```
npm install jssha --save
```

上述命令将 JavaScript 哈希库 jsSHA 安装到你的 Angular NativeScript 项目中。

还有专门针对 NativeScript 的原生插件。这些通常是利用原生设备功能或以某种方式直接与 Android 或 iOS 交互的插件。

以 NativeScript SQLite 插件为例：

```
tns plugin add nativescript-sqlite
```

上述命令将为 Android 和 iOS 安装 SQLite 功能。

## 理解 Web 到 NativeScript 的 UI 和 UX 差异

作为 Web 开发者，你可能非常熟悉 HTML 以及构建吸引人、响应式且整体出色的 Web 应用程序的常见设计实践。使用 NativeScript 时，我们使用 Angular 和 CSS，但不使用 HTML。相反，我们使用 XML，它不会具有 HTML 中的相同标记标签。

那么，如何将你的 UI 和 UX 技能应用到移动端呢？

在设计移动应用程序时，需要考虑几个方面。你需要关注屏幕布局和屏幕组件。

### 规划 NativeScript 页面布局

在设计 Web 应用程序时，常见的布局组件包括 `<div>` 标签和 `<table>` 标签。通常，如果你想要行和列的网格，会使用表格；如果你想要组件堆栈，会使用 div，因为它充当容器。

在 NativeScript 中，你没有 `<div>` 和 `<table>` 标签，但有类似的东西。相反，你有 `<StackLayout>` 和 `<GridLayout>` 标签。

那么，让我们比较一下 Web 和 NativeScript。

假设我们想在网站上包含一堆 HTML 组件。你可能会做如下操作：

```
<div>
    <span>Nic Raboy was here</span>
    <span>https://www.thepolyglotdeveloper.com</span>
</div>
```

要在 NativeScript 应用程序中实现相同效果，你会做如下操作：

```
<StackLayout>
    <Label text="Nic Raboy was here"></Label>
    <Label text="https://www.thepolyglotdeveloper.com"></Label>
</StackLayout>
```

在 Web 和 NativeScript 场景中，你可以根据需要嵌套 `<div>` 和 `<StackLayout>` 标签，以创建更多组件分组。

NativeScript 和 Web 中网格的使用在结构上略有不同，但在概念上是相同的。请看以下 HTML：

```
<table>
  <tr>
    <td>Nic</td>
    <td>Raboy</td>
  </tr>
  <tr>
    <td>Burke</td>
    <td>Holland</td>
  </tr>
</table>
```

在 NativeScript 中，而不是使用 `<tr>` 和 `<td>` 标签定义行和列，会发生一些略有不同的情况：

```
<GridLayout rows="auto, auto" columns="*, *">
  <Label text="Nic" row="0" col="0" />
  <Label text="Raboy" row="0" col="1" />
  <Label text="Burke" row="1" col="0" />
  <Label text="Holland" row="1" col="1" />
</GridLayout>
```

在上述 `<GridLayout>` 中，我们定义了两个行，其高度取决于子组件，以及两个列，它们会均匀拉伸以填充屏幕。

但是 Web 中常见的 flexbox 呢？

构建网站时，可以将 `<div>` 标签或任何其他容器设置为 CSS 属性 `display: flex`。这使网站能够针对不同屏幕尺寸表现得当。在 NativeScript 中，可以使用 `<FlexboxLayout>` 作为容器来实现近乎相同的效果，这与 Web 的实现几乎相同。

### 向页面添加 UI 组件

说到 NativeScript，有许多可用的 UI 组件，每个组件都有不同的用途。例如，我们已经了解了如何通过 `<Label>` 组件在屏幕上显示静态文本，但还有哪些其他选项可用？





组件太多，无法一一列举，但一些常见的组件包括按钮、图片、列表和输入框。这些组件在 Web 应用程序中也很常见。

要向应用程序添加按钮，可以在其中一个布局中添加以下内容：

```
`<Button text="Submit Me" (tap)="myFun()"/> </Button>`
```

注意 (tap) 属性的使用。这并非 UI 组件特有，而是 Angular 和 NativeScript 的混合体。在 Web 应用程序中，这些事件更广为人知的是 (click) 事件，不过两者的作用相同。

要在应用程序中包含图片（本地或远程），可以使用 `<Image>` 标签，如下所示（类似于 Web 上的 `<img />` 标签）：

```
`<Image src="https://placeholder.it/350x150"/> </Image>`
```

许多移动应用程序（如 Web 应用程序一样）会从用户那里收集数据。这些数据通过由文本输入字段组成的表单收集。要在 NativeScript 应用程序中接受文本输入，请使用 `<TextField>` 标签，如下所示：

```
`<TextField
 text="First Name"
 [(ngModel)]="firstname"/> </TextField>`
```

上面看到的 [(ngModel)] 属性与 Angular Web 应用程序中的相同。它允许在 UI 与配对的 TypeScript 之间绑定数据。

在移动应用程序中，列出大量数据通常是必要的。这些数据以所谓的 `<ListView>` 呈现。这些列表由在应用程序 TypeScript 中定义的字符串或对象数组填充。

```
1 <ListView [items]="people">
2 <Template let-person="item">
3 <Label [text]="person.firstname"></Label>
4 </Template>
5 </ListView>
```

上面的代码片段将从名为 people 的对象数组创建一个列表。数组中的每个对象将被称为 person，每个人的 firstname 将显示在列表行中。

同样，还有许多其他可用组件，其中一些在 Web 开发领域并不常见。然而，它们在设计上都相似。

与 Web 组件一样，NativeScript UI 组件在原生状态下看起来并不吸引人。它们需要进行主题设置和样式设计，以增添一些艺术感。

## 使用 CSS 设计组件样式

在提升 NativeScript 应用程序吸引力方面，有几种可用选项，就像在 Web 设计中一样。

NativeScript 允许使用 CSS 子集为 UI 组件设置样式。需要澄清的是，大多数 Web CSS 在 NativeScript 中都有效，但并非全部。要更改 <Label> 组件的字体颜色，以下是一个选项：

```
1 .title {
2 color: #cc0000;
3 }
```

然后可以像 HTML 中一样将类名应用于 UI 组件。

创建自定义样式表并不是让 NativeScript 应用程序更具吸引力的唯一解决方案。在构建网站时，有 Bootstrap 等旨在简化生活的框架。我们可以用 NativeScript 实现同样的概念。

有一种称为 NativeScript Theme 的东西，它是一组设计用于轻松添加到任何应用程序的 CSS 样式包。

请看下面的带按钮的操作栏示例：

```
<ActionBar title="NgBook" />
<StackLayout>
  <Button text="Default UI" />
</StackLayout>
```

上面的代码将生成一个原生但外观非常朴素的操作栏，带有一个外观非常朴素的按钮。在 Android 和 iOS 上，它将如下所示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_722_0.png)

使用 NativeScript Theme 可以显著改善这个简单的 UI。例如，对下面的代码片段进行小幅修改：

```
<ActionBar title="NgBook" class="action-bar" />
<StackLayout>
  <Button text="Themed UI" class="btn btn-primary" />
</StackLayout>
```

向组件应用了几个类名，使它们看起来更加悦目，如下图所示：

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_722_1.png)

主题类的命名约定与流行 Web 框架中的命名约定类似。

## 开发基于地理位置的照片应用程序

利用我们对 Angular、Web 开发和 NativeScript 移动框架的了解，可以为 iOS 和 Android 创建一个原生且功能完善的移动应用程序。

接下来的大部分内容将是对您已掌握的 Angular 技能的回顾，但在移动示例中。示例应用程序将使用地理位置和 Flickr API 显示您附近拍摄的图片。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_723_0.png)

### NativeScript 附近的照片

该应用程序将有两个页面，充当主从界面，即第一页列出数据，第二页显示从第一页选中的数据的更多信息。

完成的项目可以在示例代码的 code/nativescript/photos-near-me 下找到。

## 创建新的 NativeScript 项目

为了充分利用此演示，最好从新项目开始。如前所述，可以通过执行以下命令创建项目：

```
1 tns create GeoPhotoProject --ng
2 cd GeoPhotoProject
3 tns platform add android
4 tns platform add ios
```

上述命令将创建一个名为 GeoPhotoProject 的 Angular NativeScript 项目，包含 Android 和 iOS 构建平台。要构建 iOS 应用程序，必须使用安装了 Xcode 的 Mac。

默认项目模板将是单页应用程序，因此我们需要添加更多页面并配置 Angular 路由器。

## 创建多页主从界面

默认项目模板使用项目的 app/app.component.html 文件作为默认页面。此文件在此项目中仍然有价值，但我们将创建两个新页面。

让我们通过执行以下命令来创建一些我们将使用的新组件，以创建必要的文件和目录：

```
1 mkdir -p app/components/image-component
2 mkdir -p app/components/imageslist-component
3 touch app/components/image-component/image.component.ts
4 touch app/components/image-component/image.component.html
5 touch app/components/imageslist-component/imageslist.component.ts
6 touch app/components/imageslist-component/imageslist.component.html
```

如果命令行中没有 `mkdir` 或 `touch` 命令（或者我们只是觉得在 UI 中更方便），也可以在资源管理器窗口中手动创建这些目录。

我们应用程序流程中的第一页将是 imagesList.component 页面，用于显示所有照片列表。

让我们打开项目的 app/components/imagesList-component/imagesList-component.ts 文件，并包含以下基本类代码：

```
import { Component, NgZone } from "@angular/core";
import { Router } from "angular/router";

@Component({
  selector: "ImagesListComponent",
  templateUrl: "components/imagesList-component/imagesList.component.html"
})
export class ImagesListComponent {
  public constructor(private zone: NgZone, private router: Router) { }
}
```

在上面的代码中，正在定义 ImagesListComponent 类，并以通常的方式将各种 Angular 组件导入并注入到构造函数方法中。

与 ImagesListComponent 类配套的 UI 位于 app/components/image-list-component/imagesList-component.html 文件中。目前，让我们更新文件以包含以下 HTML 标记：

```
<ActionBar title="Photos" class="action-bar" /></ActionBar>
<StackLayout>
</StackLayout>
```

在为应用程序的第一页添加有用功能之前，让我们先为第二页打好基础并将它们链接在一起。

打开项目的 app/components/image-component/image-component.ts 文件，并包含以下 TypeScript 代码：

```
import { Component, OnInit } from "@angular/core";
import { ActivatedRoute } from "@angular/router";

@Component({
    templateUrl: "components/image-component/image_component.html"
})
export class ImageComponent implements OnInit {
    public constructor(private activatedRoute: ActivatedRoute) { }

    public ngOnInit() { }
}
```

在上面的代码中，创建了 ImageComponent 类，并将各种 Angular 组件导入并注入到构造函数方法中。目前的核心区别是 ngOnInit 方法，它将在页面加载后用于加载数据。

与 TypeScript 代码配套的 UI 位于 app/components/image-component/image-component.html 文件中，目前将包含以下 HTML 标记：

```
<ActionBar></ActionBar>
<StackLayout>
</StackLayout>
```

页面准备就绪后，需要将它们组合起来以进行 Angular 路由。这需要发生两件事。首先，需要定义路由，其次，需要将它们包含在项目的 @NgModule 块中。

让我们在项目中创建一个 app/app.routing.ts 文件，并包含以下路由配置代码：



```typescript
import { ImagesListComponent } from "./components/images-list-component/images.list.component";
import { ImageComponent } from "./components/image-component/image.component";
export const routes = [
  { path: "", component: ImagesListComponent },
  { path: "image-component/:photoId", component: ImageComponent },
];
export const navigatableComponents = [
  ImagesListComponent,
  ImageComponent
];
```

在上述代码中，ImagesListComponent 和 ImageComponent 类都已被导入。routes 定义了如何导航到每个类以及可以传递什么数据。ImagesListComponent 具有一个空路径，它表示应用程序启动时加载的默认或第一个页面。ImageComponent 具有一个带有一个 URL 参数的路径，该参数表示可以从 ImagesListComponent 页面传递到 ImageComponent 页面的数据片段。

不妨先不急于深入，photo_id 表示我们希望在第二个页面加载的照片。这是 Flickr API 的一部分。

app/app.routing.ts 文件需要被导入并添加到项目的 @NgModule 块中。在我们项目的 app/app.module.ts 文件中，包含以下 TypeScript 代码：

```typescript
import { NativeScriptModule } from "nativescript-angular/platform";
import { NgModule } from "@angular/core";
import { NativeScriptFormsModule } from "nativescript-angular/forms";
import { NativeScriptHttpModule } from "nativescript-angular/http";
import { NativeScriptRouterModule } from "nativescript-angular/router";
import { registerElement } from "nativescript-angular/element-registry";
import { AppComponent } from "./app.component";
import { routes, navigatableComponents } from "./app.routing";
@NgModule({
  imports: [
    NativeScriptModule,
    NativeScriptFormsModule,
    NativeScriptHttpModule,
    NativeScriptRouterModule,
    NativeScriptRouterModule.forRoot(routes)
  ],
  declarations: [
    AppComponent,
    ...navigatableComponents,
  ],
  bootstrap: [AppComponent],
  providers: []
}
export class AppModule {}
```

此文件中的设置比默认情况下更多。为了节省时间，我们导入了 NativeScriptFormsModule、NativeScriptHttpModule 和 NativeScriptRouterModule，以及在前一个文件中定义的 routes 和 navigatableComponents 变量。

每个模块都被添加到 @NgModule 块的 imports 数组中，而 navigatableComponents 变量中找到的两个页面类被添加到 declarations 数组中。

尽管应用程序目前功能不多，但它已经连接在一起并准备就绪。添加 UI 组件和功能将在后面探讨。

最后，我们需要通过 routes 为页面添加一个渲染位置。在我们的主应用组件 app/app.component.html 中，让我们添加 <page-router-outlet/> 标记来告诉 Angular 在哪里渲染子路由。由于视图之间没有任何共享视图，可以用此标记替换所有内容：

```
<page-router-outlet></page-router-outlet>
```

## 创建用于获取照片和数据的 Flickr 服务

Flickr 将是此应用程序的关键部分。与其在每个希望使用它的页面中直接调用 Flickr API，不如创建一个 Angular 服务（也称为提供程序）的方法更好。

在 Flickr 提供程序中，我们可以添加逻辑来根据纬度和经度信息查询照片，以及获取特定照片的信息。

在设计此提供程序之前，最好为应用程序创建一个全局配置文件。这将防止应用程序中出现硬编码的 URL 值等问题。

让我们创建一个 app/config.ts 文件并包含以下内容：

```
export const Config = {
  Flickr: {
    CLIENT_ID: "FLICKR_CLIENT_ID_HERE",
    API_URL: "https://api.flickr.com/services/rest/?"
  }
};
```

在使用 Flickr API 之前，需要创建一个帐户以获取客户端 ID。我们将前往 https://www.flickr.com/services/api/161 并创建一个帐户。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_729_0.png)

Flickr 将创建一个特定于我们应用程序的 `client_id`。这是我们 `app/config.ts` 文件中 `FLICKR_CLIENT_ID_HERE` 的值。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_730_0.png)

创建配置文件后，我们需要为 Flickr 响应定义一个数据模型。虽然这并非绝对必要，但它确实能创建一个更易于维护的 TypeScript 应用程序。

让我们创建 `app/models` 目录（如果尚不存在）：

```
mkdir app/models
```

创建一个 `app/models/getInfoResponse.ts` 文件并包含以下 TypeScript 代码：

```
code/nativescript/photos-near-me/app/models/getInfoResponse.ts
interface Owner {
    username: string;
    realname: string;
}

export class GetInfoResponse {
    owner: Owner;
    farm: number;
    server: number;
    secret: string;
    id: number;
    url: string;
}
```

以上表示从 Flickr flickr.photos.getInfo RESTful 端点返回的数据。这些数据使得可以获取图像文件，同时持有有关该图像文件的信息。

我们需要的第二个模型是用于 Flickr 搜索数据。创建一个 app/models/photosSearchResponse.ts 文件，包含以下 TypeScript 代码：

```
code/nativescript/photos-near-me/app/models/photosSearchResponse.ts
export class PhotosSearchResponse {
    id: string;
    owner: string;
    secret: string;
    server: number;
    title: string;
    latitude: string;
    longitude: string;
    datetaken: string;
    url_t: string;
    url_m: string;
    url_l: string;
    url_n: string;
    distance: string;

    constructor() {
        this.url_n = "";
    }
}
```

上述模型包含有用信息，例如照片 ID、所有者和地理位置信息，这些在发现图像并在应用程序第二个页面上显示它们时都很有用。

创建数据模型后，我们现在可以创建 Flickr 服务了。让我们在项目中创建 app/services/flickr.service.ts 文件。

```
mkdir app/services
touch app/services/flickr.service.ts
```

我们将从 flickr.service.ts 文件中的这个基础开始：

```typescript
import { Component, Injectable } from "@angular/core";
import { Http, Response } from "@angular/http";
import { Observable } from "rxjs/Rx";
import { Config } from "../app.config";
import { PhotosSearchResponse } from "../models/photosSearchResponse";
import { GetInfoResponse } from "../models/getInfoResponse";
import 'rxjs/add/operator/map';

@Injectable()
export class FlickrService {
    public constructor(private http: Http) { }

    public photosSearch(lat: number, lon: number): Observable<PhotosSearchResponse[]> { }

    public getPhotoInfo(photoid: number): Observable<GetInfoResponse> { }
}
```

photosSearch 和 getPhotoInfo 函数都返回可观察对象，即通过向 Flickr API 发出 HTTP 请求获得的数据流。

photosSearch 函数将接受纬度和经度，并将其应用于 Flickr API，如下所示：

```
code/nativescript/photos-near-me/app/services/flickr.service.ts

public photosSearch(lat: number, lon: number): Observable<PhotosSearchResponse[]> {
    let url = `${Config.Flickr.API_URL}method=flickr.photos.search&api_key=${Config.Flickr.CLIENT_ID}&content_type=1&lat=${lat}&lon=${lon}&extras=url_q,geo&format=json&nojsoncallback=1`;
    return this.http.get(url)
        .map(response => response.json().photos.photo)
        .catch(error => Observable.throw(error));
}
```

根据 Flickr API 文档发出 HTTP 请求。使用 RxJS，请求的响应使用 `map` 运算符转换为 `PhotoSearchResponse` 类型。如果响应中存在错误，它将通过正常的 HTTP Promise 错误链捕获。与普通 Angular 一样，我们的 HTTP 请求在可观察对象被订阅之前不会执行。

`getPhotoInfo` 方法将接受一个照片 ID，可能来自之前 `photoSearch` 函数返回的结果：

```
code/nativescript/photos-near-me/app/services/flickr.service.ts

public getPhotoInfo(photoId: number): Observable<GetInfoResponse> {
    let url = `${Config.Flickr.API_URL}method=flickr.photos.getInfo&api_key=${Config.Flickr.CLIENT_ID}&photo_id=${photoId}&format=json&nojsoncallback=1`;
    return this.http.get(url)
        .map(response => response.json().photo)
        .catch(error => Observable.throw(error));
}
```

与 `photosSearch` 函数一样，`getPhotoInfo` 函数针对 Flickr API 发出 HTTP 请求，并使用 RxJS 解析响应。

在 Flickr 提供程序可以在整个应用程序中使用之前，必须将其添加到 `@NgModule` 块中，方式与添加应用程序页面类似。

在项目的 `app/app.module.ts` 文件中，我们需要导入 Flickr 服务，然后将其添加到 `@NgModule` 块的 `providers` 数组中：



```
import { FlickrService } from "./services/flickr.service";

@NgModule({
  // ...
  providers: [FlickrService]
})
...
```

Flickr 提供程序现在可以在应用程序的各个页面中使用。

## 创建用于计算设备位置和距离的服务

到目前为止，所有 TypeScript 代码都与 Angular 通用，与 NativeScript 无关。此地理位置应用程序将依赖于 Android 或 iOS 设备的位置，因此必须使用 NativeScript 来原生接口与 GPS 组件交互。

由于 GPS 将在整个应用程序中使用，为其创建 Angular 提供程序是个好主意。这将保持代码整洁且易于维护。

在创建提供程序之前，必须将 JavaScript 库安装到项目中。

```
npm install humanize-distance --save
```

humanize-distance 库允许我们计算两个纬度和经度位置之间的距离。在检查用户设备位置与从 Flickr 返回的照片位置时，这将特别有用。

我们还需要使用 tns plugin 命令包含一个名为 nativescript-geolocation 的 NativeScript 库：

```
tns plugin add nativescript-geolocation
```

让我们创建另一个名为 geolocation.service 的服务：

touch app/services/geolocation.service.ts

在此新文件中，让我们包含以下基础代码：

```
import { Injectable } from "@angular/core";
import * as geolocation from "nativescript-geolocation";
var humanizeDistance = require("humanize-distance");

@Injectable()
export class GeolocationService {
  public latitude: number;
  public longitude: number;

  public getLocation(): Promise<any> { }

  public getDistanceFrom(latitude: number, longitude: number): string { }

  private _getCurrentLocation(): Promise<any> { }
}
```

此提供程序可注入到应用程序页面中。它将使用与原生 Android 和 iOS GPS 代码交互的 nativescript-geolocation 插件。humanize-distance 库的导入方式不同，因为它是 JavaScript 而非 TypeScript。

code/nativescript/photos-near-me/app/services/geolocation.service.ts

```
private _getCurrentLocation(): Promise<any> {
    return new Promise(
        (resolve, reject) => {
            geolocation.getCurrentLocation({
                desiredAccuracy: Accuracy.high,
                timeout: 20000
            })
            .then(location => {
                this.latitude = location.latitude;
                this.longitude = location.longitude;
                resolve();
            })
            .catch(error => {
              reject(error);
            })
        }
    );
}
```

使用地理位置插件，我们可以获取设备 GPS 的当前经度和纬度。这是一个异步请求，必须添加到 JavaScript Promise 或 Observable 中。_getCurrentLocation 的结果将是任何数据的 Promise。

并非所有设备都有 GPS 硬件，Android 和 iOS 都需要权限才能使用位置服务。因此，必须实施一些检查。

code/nativescript/photos-near-me/app/services/geolocation.service.ts

public getLocation(): Promise<any> {
    return new Promise(
        (resolve, reject) => {
            if (!geolocation.isEnabled()) {
                geolocation.enableLocationRequest(true).then(() => {
                    this._getCurrentLocation()
                        .then(resolve)
                        .catch(reject);
                });
            } else {
                this._getCurrentLocation()
                    .then(resolve)
                    .catch(reject);
            }
        });
    }
}
```

使用 getLocation 方法会检查地理位置服务是否已启用。如果未启用，将发出启用请求。只要一切检查通过，就会调用另一个 _getCurrentLocation 函数。如果地理位置服务已启用，也适用此情况。

拿到设备位置后，可以从不同位置（很可能是照片位置）计算距离。

code/nativescript/photos-near-me/app/services/geolocation.service.ts

31     public getDistanceFrom(latitude: number, longitude: number): string {
32         return humanizeDistance([{ latitude: latitude, longitude: longitude }, { latitude:
33         this.latitude, longitude: this.longitude }, 'en-US', 'us']);
34     }
```

getDistanceFrom 方法将使用 humanize-distance 库来获取更好的距离格式，例如千米、英里等。

与 Flickr 提供程序一样，地理位置提供程序需要添加到项目的 @NgModule 块中。让我们打开项目的 app/app.module.ts 文件并包含以下行：

```
1 import { GeolocationService } from "./services/geolocation.service";
2
3 @NgModule({
4     // ...
5     providers: [FlickrService, GeolocationService]
6 })
7 ...
```

基本上，我们正在导入提供程序并将其添加到 @NgModule 块的 providers 数组中。此时，地理位置提供程序可以在整个应用程序中使用。

## 在 NativeScript 应用程序中包含 Mapbox 功能

目前，两个应用程序路由都没有特别有用的功能。应用程序有两个非常有用的提供程序，但它们尚未被使用。

由于将使用地理位置，因此显示地图是合理的。在地图方面有许多选择。两个流行的地图解决方案是 Mapbox 和 Google Maps。对于此示例，Mapbox 显得最方便。

要在 NativeScript 应用程序中安装 Mapbox，请执行以下操作：

```
tns plugin add nativescript-mapbox
```

NativeScript 的 Mapbox 插件有自己的一组可用 HTML 标记标签。要在 Angular 应用程序中公开这些标签，必须在项目的 app/app.module.ts 文件中注册它们，如下所示：

```
import { registerElement } from "nativescript-angular/element-registry";
var map = require("nativescript-mapbox");
registerElement("Mapbox", () => map.Mapbox);
```

注册后，<Mapbox> 标签可以在 HTML 文件中使用。但是，Mapbox 需要有效的 API 令牌才能使用。

通过 Mapbox 开发者页面 162 注册 API 令牌。

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_738_0.png)

让我们将 mapbox access_token 的值存储到项目的 app/config.js 文件中。这是我们添加 Flickr API 信息的同一文件。修改此文件以使其如下所示：

```
export const Config = {
    Flickr: {
        CLIENT_ID: "FLICKR_CLIENT_ID_HERE",
        API_URL: "https://api.flickr.com/services/rest/"
    },
    MapBox: {
        ACCESS_TOKEN: "MAPBOX_ACCESS_TOKEN_HERE"
    }
};
```

Mapbox API 令牌将以类似于在应用程序中获取 Flickr API 令牌的方式获得。虽然 Mapbox 尚未添加到 UI 或页面逻辑中，但现在可以添加了。

## 实现地理位置应用程序的第一个页面

到目前为止，这个项目进行了大量准备工作，但每个页面现在都已准备好制作。

打开先前创建的 app/components/imageList-component/imageList.component.ts 文件。我们添加了基础，但现在是时候用功能逻辑完成它了。

```
import { Component, NgZone } from "@angular/core";
import { FlickrService } from "./../services/flickr.service";
import { PhotosSearchResponse } from "../../models/photosSearchResponse";
import { Router } from "@angular/router";
import { GeolocationService } from "./../services/geolocation.service";
import { Config } from "./../app.config";

@Component({
    selector: "ImagesListComponent",
    templateUrl: "components/images-list-component/images-list.component.html"
})
export class ImagesListComponent {
    private mapbox: any;
    public mapboxKey: string;
    public photos: PhotosSearchResponse[];
}
```





public constructor(private flickrService: FlickrService, private geolocationService: GeolocationService, private zone: NgZone, private router: Router) { }

public onMapReady(args) { }

public dropMarkers() { }

public centerMap(args: any) { }

public showPhoto(args: any) { }

public loadPhotos() { }
}

在上述 TypeScript 文件中，之前创建的每个服务和模型现在都被导入到页面中。ImagesListComponent 有一个私有变量，用于保存 Mapbox，以及几个将绑定到 UI 的公共变量。

在构造函数方法中，两个提供者被注入，以便可以在应用程序的当前页面中使用。

在典型的 Angular 应用程序中，OnInit 会在构造函数方法执行后使用。为防止竞争条件，此页面不会使用它。相反，将创建并通过 HTML 标记使用 onMapReady 方法。换句话说，当 Mapbox 认为已准备好时，此 onMapReady 方法将被触发。

code/nativescript/photos-near-me/app/components/imagesList-component/imagesList-component.ts

```
public onMapReady(args) {
    this.mapbox = args.map;
    this.geolocationService.getLocation().then(() => {
        this.loadPhotos().subscribe(
            photos => {
                this.photos = photos.map((photo) => {
                    photo.distance = this.geolocationService.getDistanceFrom(
                        parseFloat(photo.latitude),
                        parseFloat(photo.longitude));
                    return photo;
                });
            });
        this.dropMarkers();
        this.mapbox.setCenter({
            lat: this.geolocationService.latitude,
            lng: this.geolocationService.longitude,
            animated: true
        }),
        error => console.log(error)));
    });
}
```

触发后，mapbox 变量将被设置为当前的 Mapbox。使用地理位置服务，获取设备 GPS 位置并查询该位置附近的 Flickr 照片。将为从 API 调用中检索的每张照片计算人性化距离。

从 Flickr API 获得的照片将存储在 photos 数组中，此时它们将使用 dropMarkers 方法作为标记放置在地图上。在初始化期结束时，地图将以设备位置为中心。

从 onMapReady 调用的 dropMarkers 方法如下所示：

code/nativescript/photos-near-me/app/components/imagesList-component/imagesList.component.ts

```
public dropMarkers() {
    let markers = this.photos.map((photo: PhotosSearchResponse, index: number) => {
        return {
            lat: photo.latitude,
            lng: photo.longitude,
            onTap: () => {
                this.zone.run(() => {
                    this.showPhoto({ index: index });
                });
            }
        };
    });
    this.mapbox.addMarkers(markers);
}
```

在上述方法中，photos 数组通过 JavaScript map 重新创建并存储为标记。数组中找到的新对象包括照片的经度和纬度以及一个点击事件 showPhoto，它将导航到下一页。为了保持一切同步，showPhoto 方法必须添加到 Angular 区域中。

markers 数组将添加到 Mapbox 中，以便在即将创建的地图组件上显示。

code/nativescript/photos-near-me/app/components/imagesList-component/imagesList.component.ts

```
public showPhoto(args: any) {
    let photo = this.photos[args.index];
    this.router.navigate(["/image-component", photo.id]);
}
```

应用程序第二页的路由需要一个照片 ID。此信息从选定的特定照片中获取。请记住，照片信息是在 dropMarkers 方法中添加的。

code/nativescript/photos-near-me/app/components/imagesList-component/imagesList.component.ts

```
public loadPhotos() {
    return this.flickrService.photosSearch(
        this.geolocationService.latitude,
        this.geolocationService.longitude);
}
```

loadPhotos 方法在 onMapReady 方法中用于订阅 Flickr 可观察对象。它被创建是为了使文件的行更短、更易于阅读。

第一个应用程序页面的最后一个方法 centerMap，将把地图以特定照片为中心：

code/nativescript/photos-near-me/app/components/imagesList-component/images-List.component.ts

```
public centerMap(args: any) {
    let photo = this.photos[args.index];
    this.mapbox.setCenter({
        lat: parseFloat(photo.latitude),
        lng: parseFloat(photo.longitude),
        animated: false
    });
}
```

刚刚实现的 TypeScript 逻辑的 UI 标记是什么样的？打开项目的 app/components/imageList-component/image-List.component.html 文件。UI 由两个垂直部分组成，上层是图片列表，下层是地图。

```
<ActionBar title="Photos" class="action-bar"></ActionBar>
<StackLayout>
    <GridLayout columns="*" rows="*, 280">
        <ListView [items]="photos" row="0" col="0" class="list-group" (itemTap)="centerMap">
        <p (sevent)>
        </ListView>
        <ContentView row="1" col="0">
        </ContentView>
    </GridLayout>
</StackLayout>
```

在上述标记中，GridLayout 将允许垂直分区，因此有两个行值。列中的星号意味着每一行将占据屏幕的全宽。由于行中有星号和数值，底行将具有 280 的高度，顶行将占据屏幕的所有剩余部分。

ListView 设置为遍历 public photos 数组中的每个元素。当点击一行时，将调用 centerMap 方法将地图定位到点击的照片上方。ContentView 是第二行，它将保存地图。

不过 ListView 是不完整的。它实际上应该如下所示：

```
<ListView [items]="photos" row="0" col="0" class="list-group" (itemTap)="centerMap($event)">
<template let-item="item">
    <GridLayout columns="auto, *" rows="auto" class="list-group-item">
        <Image [src]="item.urls.q" width="50" height="50" col="0" class="thumb-img-rounded"></Image>
        <StackLayout row="0" col="1">
            <Label [text]="item.distance + ' away'" class="list-group-item-heading"></Label>
            <Label [text]="item.title" class="list-group-item-text" textWrap="true"></Label>
        </StackLayout>
    </GridLayout>
</template>
</ListView>
```

ListView 的每一行将有两列和自动调整的行高。列表行的第一列将是从 Flickr API 返回的图像，第二列将包含堆叠的文本，其中包括照片标题和人性化距离。

```
<ContentView row="1" cols="0">
    <Mapbox
        accessToken="{{ mapboxKey }}"
        mapStyle="streets"
        zoomLevel="17"
        hideLogo="true"
        showUserLocation="true"
        (mapReady)="onMapReady($event)">
    </Mapbox>
</ContentView>
```

Mapbox 调用 onMapReady 函数并使用配置文件中找到的 mapboxKey。还使用了其他默认属性。

应用程序的第一个（也是默认）页面现在已完成。但是，显示图片的页面仍需完成。这是在地图上点击标记后导航到的页面。

## 实现地理位置应用程序的第二个页面

应用程序的第二个也是最后一个页面将根据上一页中选择的内容显示图像。打开项目的 app/components/image-component/image.component.ts 文件并包含以下 TypeScript 代码：

```
import { Component, OnInit } from "@angular/core";
import { ActivatedRoute } from "angular/router";
import { FlickrService } from "../services/flickr.service";

@Component({
  templateUrl: "components/image-component/image.component.html"
})
export class ImageComponent implements OnInit {

  public url: string;

  public constructor(private activatedRoute: ActivatedRoute, private flickrService: FlickrService) {
  }

  public ngOnInit() { }

  public getPhoto(photoId: number) { }
}
```

Flickr 提供者已导入到先前创建的内容中，并注入到构造函数方法中。url 变量将保存将绑定并在 UI 中呈现的图像 URL。





```
code/nativescript/photos-near-me/app/components/image-component/image.component.ts
14 public ngOnInit() {
15     this.activatedRoute.params.subscribe(params => {
16         let photoId = params["photo_id"];
17         this.getPhoto(photoId);
18     });
19 }
```

当此页面初始化时，ngOnInit 方法将获取 URL 参数并将其传递给 getPhoto 方法。

```
code/nativescript/photos-near-me/app/components/image-component/image.component.ts
21 public getPhoto(photoId: number) {
22     this.flickrService.getPhotoInfo(photoId).subscribe(
23         photo => {
24         this.url = "https://farm" + photo.farm + ".staticflickr.com/" + photo.server + "/" +
25         photo.id + "_" + photo.secret + "_n.jpg";
26         },
27         error => console.log(error)
28     );
29 }
```

使用 Flickr 提供程序向 Flickr API 发出请求后，公共 url 变量将被填充。

逻辑就绪后，打开项目的 app/components/image-component/image-component.html 文件并包含以下标记：

```
1 <ActionBar></ActionBar>
2 <StackLayout>
3 <Image [src]="url" width="360" height="360" />
4 </StackLayout>
```

Image 标签将根据 TypeScript 代码中填充的 url 呈现图像。在操作栏中，将有一个后退按钮以导航到上一页。

## 试试看！

既然我们已为应用搭建好基本结构，请尝试运行：

```
tns livesync android --emulator --watch
tns livesync ios --emulator --watch
```

当您准备好创建构建时，请调用：

```
tns build android
tns build ios
```

## 面向 Angular 开发者的 NativeScript

NativeScript 让 Angular 开发者非常容易地开发使用原生设备功能、SDK 和概念的原生移动应用程序。随着技术向更好的方向发展，了解 Java 或 Objective-C 的需求正在减少，转而支持这些跨平台移动开发框架。

显然，关于使用 NativeScript 有很多内容需要学习，远非本章所能涵盖。请查看这些资源：

- 官方 NativeScript 网站^163
- 官方 NativeScript 文档^164
- NativeScript 应用示例^165
- StackOverflow 上的 NativeScript^166

# 变更日志

本文档突出显示了 ng-book 每个版本的更改。您可以在网上找到此文档：https://www.ng-book.com/2/p/Changelog/167。请务必在此处查看，以确保您拥有最新修订版。

## 修订版 76 - 2020-02-12

将图书和代码更新至 Angular 9 版本 angular-9.0.0。

- 章节“第一个应用”
  - 各种错误修复

要了解如何升级到 Angular 9，请参阅此处的官方文档^168

## 修订版 75 - 2019-12-13

- 由贡献者 Robbie Smith 将 redux-chat/tutorial/ 更新到最新版本的 RxJS

## 修订版 74 - 2019-05-30

将图书和代码更新至 Angular 8 版本 angular-8.0.0。

## 修订版 73 - 2019-01-08

将图书和代码更新至 Angular 7 版本 angular-7.2.0。

## 修订版 72 - 2018-12-12

将图书和代码更新至 Angular 7 版本 angular-7.1.2。

## 修订版 71 - 2018-10-23

将图书和代码更新至 Angular 7 版本 angular-7.0.0。

- 章节“第一个应用”
  - 各种错误修复
- 章节“表单”
  - 彻底改造以与版本 7 保持一致

## 修订版 70 - 2018-09-13

恢复“HTTP”章节

## 修订版 69 - 2018-09-08

将图书和代码更新至 Angular 6 版本 angular-6.0.5。

## 错误修复

- 章节：“第一个应用”
  - 早期版本指示构建命令为：`ng build --target=production --base-href /`，但构建命令已更改为：`ng build --prod`
  - 修复了 `app.component.html` 输入字段以包含 `id` 属性，以便更好地呈现。谢谢，P. Colagrosso！
  - 修复了关于标题的一些令人困惑的表述。谢谢，Brother B！
- 章节：“Angular 的工作原理”
  - 删除了关于在 `div` 标签中使用选择器的注释，因为这需要额外配置。谢谢，VC！
  - 向早期的 `AppComponent` 示例添加了 `export`，因为稍后容易遗漏。谢谢，Brother B！
- 章节：“路由”
  - 修复了 A. Smith 报告的一些拼写错误。谢谢，A！

## 修订版 68 - 2018-05-08

将图书和代码更新至 Angular 6 版本 angular-6.0.0。

## 修订版 67 - 2018-01-17

将图书和代码更新至 Angular 5 版本 angular-5.2.0。

## 修订版 66 - 2017-11-14

- “HTTP” - 将章节更新为使用 HttpClient 而不是 Http
- “Testing” - 将章节更新为使用 HttpClient，与“HTTP”章节保持一致

## 修订版 65 - 2017-11-01

将图书和代码更新至 Angular 5 版本 angular-5.0.0。

## 修订版 64 - 2017-09-15

将图书和代码更新至 Angular 5 版本 angular-5.0.0-beta.6。

- “Routing” - 修复 Spotify API 密钥问题

## 修订版 63 - 2017-08-02

将图书和代码更新至 Angular 4 版本 angular-4.3.2。

## 修订版 62 - 2017-06-23

- “如何阅读本书” - 通过 Travas N. 修复了拼写错误
- “第一个应用” - 通过 Travas N. 修复了拼写错误
- “NativeScript” - 通过 Travas N. 修复了拼写错误
- “高级组件” - 通过 Travas N. 修复了拼写错误
- “Redux” - 通过 Travas N. 修复了拼写错误
- “Testing” - 通过 Travas N. 修复了拼写错误

## 修订版 61 - 2017-05-24

- "如何阅读本书" - 修复了 Daniel R. 报告的拼写错误
- "第一个应用" - 修复了 Daniel R. 报告的拼写错误
- "TypeScript" - 修复了 Daniel R. 报告的拼写错误
- "高级组件" - 修复了 Daniel R. 报告的拼写错误
- "RxJS" - 修复了 Daniel R. 报告的 RxMarbles 失效链接，并由 Travas N. 修复了拼写错误
- "Redux" - 通过 Travas N. 修复了拼写错误
- "Routing" - 通过 Travas N. 修复了拼写错误

## 修订版 60 - 2017-04-27

将图书和代码更新至 Angular 4 版本 angular-4.1.0。

## 修订版 59 - 2017-04-07

- "第一个应用" - Reddit 示例，为输入标签添加了 id 并修复了其他拼写错误 - 由 Alexey A., Damien W. 报告
- "Angular 的工作原理" - 修复了 Richard M. 报告的拼写错误
- "内置组件" - 修复了 Oleskj L. 报告的拼写错误
- "高级组件" - Tom G. 和 Arshaan B. 报告的拼写错误
- "HTTP" - Arshaan B. 报告的拼写错误
- "依赖注入" - 修复了 Emin L. 报告的错误代码示例
- "Redux" - 修复了对 `OpaqueToken`（现为 `InjectionToken`）的旧引用，并修复了 Arshaan B. 报告的拼写错误
- "Routing" - 修复了指向 localhost:8080 而非端口 4200 的 URL - 由 Arshaan B. 报告
- "RxJS" - 修复了 Arshaan B. 报告的令人困惑的假设性订阅
- "Forms" - 修复了使用相同组件的演示以及拼写错误 - 由 Christopher S., Richard M. 报告
- 修复了 `EventEmitter` 剩余的 `next() -> emit()`
- 将 "parenthesis" 替换为 "parantheses"（如有意）。特别感谢 Richard M. 指出此问题
- 在所有地方对 "JavaScript" 使用一致的大小写 - 由 Damien W. 报告

## 修订版 58 - 2017-03-24

将图书和代码更新至 Angular 4 版本 angular-4.0.0。

## 修订版 57 - 2017-03-23

将图书更新至 Angular 4 版本 angular-4.0.0.rc6。

- 修复了 music/routing 测试中的 SpyObject。

## 修订版 56 - 2017-03-22

将整本书更新为使用 Angular CLI、用于文件夹布局的新风格指南，并通过 lint 检查。

将代码更新至 angular-2.4.10。

这包括对以下内容的更新：

- "Forms"
- "高级组件"
- "HTTP"
- "Routing"
- "Testing"
- "RxJS 简介"
- "RxJS 聊天"
- "Redux 简介"
- "Redux 聊天" " NgUpgrade 转换"

## 修订版 55 - 2017-03-17

- 重写“依赖注入”章节，并将其更新为使用 angular-cli 并符合风格指南。将其移至书中更前面的位置。
- 将“内置指令”章节更新为使用 angular-cli 并符合风格指南
- “编写您的第一个 Angular Web 应用程序”，根据 Zach S., Blair A., Leandro A. 的意见进行了澄清

## 修订版 54 - 2017-03-10

- 图书已更新至 angular-2.4.9
- 全书将 "annotation" 一词更改为 "decorator"
- "依赖注入" 添加了 @Injectable 描述并修复了拼写错误。
- 由 Daniel W. 报告的许多章节中的 Webpack CSS 修复
- 指出 Bootstrap 使用的位置：HTTP、Routing、使用 TypeScript 的 Redux 简介、使用 Observables 的数据架构
- 按 Luis M. T. L. 的建议添加了点号表示法示例
- 更改了指向 AbstractControl 的链接
- 按 Tom G. 的建议添加了关于双向绑定的链接
- "编写您的第一个 Angular 2 Web 应用程序"，根据 Brother Bill, Terry W., Rob D., Robert S., 和 Aaron K. 的报告进行了澄清
- "内置指令"，根据 Brother Bill 的报告进行了澄清
- "Forms"，Robert S. 和 Andrew B. 报告的拼写错误
- "HTTP"，Brother Bill 报告的拼写错误
- "Routing"，根据 Brother Bill 和 Daniel F. 的报告进行了澄清
- "TypeScript"，Willemien T. 和 Shane G. 报告的错误
- 将 EventEmitter 的已弃用 next() 更改为 emit()，由 Adam Beck 报告

## 修订版 53 - 2017-03-01

- 向第一章添加了关于部署的章节
- 将“Angular 的工作原理”更新为使用 @angular/cli
- 将 @angular/cli 更新至版本 1.0.0-rc.0
- 添加了关于如何在“内置指令”中运行示例的注释
- 将“如何阅读本书”更新为包含关于每个项目 README.md 的注释

## 修订版 52 - 2017-02-22

- 添加了“如何阅读本书”
- 将 angular-cli 更新为使用 @angular/cli 包
- 对第一章进行了清晰度更新
- 图书已更新至 angular-2.4.8





## 修订版 51 - 2017-02-14
修复第一章中的代码格式错误

## 修订版 50 - 2017-02-10
图书已更新至 angular-2.4.7

## 修订版 49 - 2017-01-18
小修小补

## 修订版 48 - 2017-01-13
新增关于使用 NativeScript 和 Angular 构建原生移动应用的章节

## 修订版 47 - 2017-01-06
修复内置指令中缺失的图片

## 修订版 46 - 2017-01-03
图书已与 angular-2.4.0 同步

- 为每个项目添加了 Protractor E2E 测试
- “路由”，修复了子路由 pathMatch 歧义问题

## 修订版 45 - 2016-12-05
图书已与 angular-2.3.0-rc.0 同步

## 修订版 44 - 2016-11-17
修复了以下章节中的拼写错误：

- “编写你的第一个 Angular 2 Web 应用程序”，由 Mike B.、Steve A.、Terry W.、Alessandro C.、Andrew Blair 报告
- “TypeScript”，由 Kevin D. 报告
- “Angular 的工作原理”，由 Kevin D. 和 Jason T. 报告
- “表单”，由 Kevin D. 报告
- “HTTP”，由 Kevin D. 报告
- “路由”，由 Kevin D. 报告
- “高级组件”，由 Kevin D. 报告
- “内置指令”，由 Jason T. 和 Farooq A. 报告
- “依赖注入”，由 Kevin D. 报告
- “测试”，由 Kevin D. 报告
- “将 Angular 1 应用程序转换为 Angular 2”，由 Kevin D. 报告

## 修订版 43 - 2016-11-08
图书已与 angular-2.2.0-rc.0 同步

## 修订版 42 - 2016-10-14
全书已与 angular-2.1.0 同步。附加视频内容和示例应用已完成（高级套餐用户）

- 章节“内置组件”已重命名为“内置指令”
- 服务依赖项设为私有，由 Jamie B. 报告

修复了以下章节中的拼写错误并澄清了内容：

- “Angular 的工作原理”，由 kbiesbrock 报告
- “转换到 ng2”，由 Diliip S. 报告
- “内置指令”，由 Pieriis C. 报告
- “依赖注入”，由 Tim P. 报告
- “路由”，由 Kashyap M 报告
- “高级组件”，由 Kashyap M.、Justin B. 以及 Németh T. 报告大量问题

## 修订版 41 - 2016-09-28
重写第一章以使用 ng-cli 和新的风格指南。

- “第一个应用”章节：
  - 将文件拆分为符合风格指南的模板和组件
  - 修复了 David S.、Luis H.、Jan L.、Aaron Spilman 报告的大量拼写错误
- “HTTP”章节 - 修复了拼写错误 - 感谢 Jim H.！

## 修订版 40 - 2016-09-20
全书已与 angular-2.0.0 正式版同步！

## 修订版 39 - 2016-09-03
全书已与 angular-2.0.0-rc.6 同步

## 修订版 38 - 2016-08-29
全书已与 angular-2.0.0-rc.5 同步

- 全书更改：
  - 将每个示例升级为使用 NgModules
  - 将测试升级为使用 TestBuilder

## 修订版 37 - 2016-08-02
新章节：Angular 2 中的中级 Redux！

错误修复：

- ts-cli -> ts-node - 感谢 Tim P.

## 修订版 36 - 2016-07-20
新章节：TypeScript 和 Angular 2 中的 Redux！

- 重新排序了章节

## 修订版 35 - 2016-06-30
图书和代码已与 angular-2.0.0-rc.4 同步

- 路由已升级到新路由器
- 表单已升级到新表单库
- 测试章节已更新以匹配新的路由和表单

## 修订版 34 - 2016-06-15
图书和代码已与 angular-2.0.0-rc.2 同步

注：此时仍在使用 router-deprecated。

## 修订版 33 - 2016-05-11
新章节：依赖注入！

## 修订版 32 - 2016-05-06
全书已与 angular-2.0.0-rc.1 同步！

- 全书更改：
  - 重命名所有导入以匹配新包（见下文）
  - 升级到 typings（删除所有 tsd 引用）
  - 指令局部变量现在使用 let 而不是 #。例如：*ngFor="#item in items" 变为 *ngFor="let item in items"

- 在使用 System.js 的项目中，创建一个外部配置文件（而不是将其写入 index.html 的 `<script>` 标签中）

- “测试”章节：
  - injectAsync 已被删除。改为一起使用 async 和 inject，两者都来自 @angular/core/testing

- “高级组件”章节：
  - 在 ngBookRepeat 中，使用 createEmbeddedView 手动创建子视图时，上下文作为第二个参数传递（而不是调用 setLocal）。

### 详细信息：

### 重命名的库：

| 原始 | 新 |
|------|----|
| angular2/core | @angular/core |
| angular2/compiler | @angular/compiler |
| angular2/common | @angular/common |
| angular2/platform/common | @angular/common |
| angular2/common_dom | @angular/common |
| angular2/platform/browser | @angular/platform-browser-dynamic |
| angular2/platform/server | @angular/platform-server |
| angular2/testing | @angular/core/testing |
| angular2/upgrade | @angular/upgrade |
| angular2/http | @angular/http |
| angular2/router | @angular/router |
| angular2/platform/testing/browser | @angular/platform-browser-dynamic/testing |

## 修订版 31 - 2016-04-28
所有章节已与 angular-2.0.0-beta.16 同步

## 修订版 30 - 2016-04-20
所有章节已与 angular-2.0.0-beta.15 同步

## 修订版 29 - 2016-04-08
所有章节已与 angular-2.0.0-beta.14 同步

## 修订版 28 - 2016-04-01
所有章节已与 angular-2.0.0-beta.13 同步 -（不是开玩笑！）

## 修订版 27 - 2016-03-25
所有章节已与 angular-2.0.0-beta.12 同步

## 修订版 26 - 2016-03-24
添加了高级组件章节！

## 修订版 25 - 2016-03-21
所有章节已与 angular-2.0.0-beta.11 同步

注：angular-2.0.0-beta.10 被跳过，因为该版本存在几个错误。

## 修订版 24 - 2016-03-10
所有章节已与 angular-2.0.0-beta.9 同步

## 修订版 23 - 2016-03-04
所有章节已与 angular-2.0.0-beta.8 同步

- “路由”章节
  - 修复了几个拼写错误 - Németh T.
  - 修复了嵌套路由路径描述 - Dante D.
- “第一个应用”章节
  - 修复了拼写错误 - Luca F.
  - 删除了不必要的 NgFor 导入 - Neufeld M.
- “表单”章节
  - 拼写错误 - Miha Z., Németh T.
- “Angular 的工作原理”章节
  - 拼写错误 - Koen R., Jeremy T., Németh T.
- “TypeScript”章节
  - 拼写错误 - Németh T.
- “使用 RxJS 的数据架构”章节
  - 拼写错误 - Németh T.
- “HTTP”章节
  - 拼写错误 - Németh T.
- “测试”章节
  - 拼写错误 - Németh T.

## 修订版 22 - 2016-02-24
- r20 和 beta.6 引入了一些关于 TypeScript 编译器和需要包含的新类型文件的错误。此修订版修复了这些错误

- 添加了关于如何处理错误的说明：error TS2307: 找不到模块 'angular2/platform/browser'

- “第一个应用”章节 - 添加了关于 typings 引用的简短说明

- 更新了所有非 webpack 示例以使用干净的 npm 命令，并在适当时更改 tsconfig.json 以包含 app.ts

## 修订版 21 - 2016-02-20
所有章节已与 angular-2.0.0-beta.7 同步

## 修订版 20 - 2016-02-11
所有章节已与 angular-2.0.0-beta.6 同步（见下文注释）

- “Angular 的工作原理”章节
  - 修复了拼写错误。感谢 @AndreaMiotto
  - 在 MyComponent 的属性中添加了缺少的括号 - 感谢 Németh T.
- “表单”章节
  - 语法修复 - Németh T.
  - 在“字段着色”中添加了缺少的代码行 - Németh T.
- “RxJS”章节
  - 语法修复 - Németh T.
- 注：beta.4 和 beta.5 已被 beta.6 取代。请参阅 Angular 2 CHANGELOG^169

## 修订版 19 - 2016-02-04
所有章节已与 angular-2.0.0-beta.3 同步

## 修订版 18 - 2016-01-29
所有章节已与 angular-2.0.0-beta.2 同步

## 修订版 17 - 2016-01-28
- 添加了测试章节

## 修订版 16 - 2016-01-14
- 添加了“如何将 ng1 应用程序转换为 ng2”章节
- 所有章节现在已与 angular-2.0.0-beta.1 同步
- 所有 package.json 文件都固定到特定版本
- “HTTP”章节
  - 修复了拼写错误 - 感谢 Ole S!
- “内置组件”章节
  - 修复了 ngIf 拼写错误

^169 https://github.com/angular/angular/blob/master/CHANGELOG.md#200-beta.5-2016-02-10

## 修订版 15 - 2016-01-07
所有章节现在已与 angular-2.0.0-beta.0 同步！

- “RxJS”章节
  - 已更新到 angular-2.0.0-beta.0
- “HTTP”章节
  - 已更新到 angular-2.0.0-beta.0
- 修复了从文件加载的代码的行号，以匹配文件中的行号
- “Angular 的工作原理”章节 - 修复了交换的 LHS / RHS 语言。 - 感谢 Miroslav J.

## 修订版 14 - 2015-12-23
- “第一个应用”章节
  - 修复了 hello-world @Component 上的拼写错误 - 感谢 Matt D.
  - 修复了 hello_world package.json 中的 TypeScript 依赖项
- “表单”章节
  - 已更新到 angular-2.0.0-beta.0
- “Angular 的工作原理”章节
  - 进行了重大重写以使其更清晰
  - 已更新到 angular-2.0.0-beta.0
- “路由”章节
  - 进行了重大重写以使其更清晰
  - 已更新到 angular-2.0.0-beta.0

## 修订版 13 - 2015-12-17
Angular 2 beta.0 已发布！

- “第一个应用”章节
  - 将 reddit 应用程序更新到 angular-2.0.0-beta.0
  - 将 hello_world 应用程序更新到 angular-2.0.0-beta.0
  - 添加了 Semantic UI170 样式
- “内置组件”章节
  - 将内置指令示例应用程序更新到 angular-2.0.0-beta.0
  - 添加了 Semantic UI





## 修订版 12 - 2015-11-16

- “Routing” 章节
  - 修复 ROUTER_DIRECTIVES 拼写错误 - Wayne R.
- “First App” 章节
  - 将示例更新至 angular-2.0.0-alpha-46
    - 修复“带事件的表单”部分中订阅 Observables 的方法
  - 修复 NgFor 周围的某些加粗以澄清代码示例 - Henrique M.
  - 修复由于 angular2-reddit-base/ 中错误的 tsconfig.json 导致的重复标识符 'Promise' 错误 - Todd F.
  - 修复 Steffen G. 发现的语言拼写错误 - Steffen G.
- “Forms” 章节
  - 将示例更新至 angular-2.0.0-alpha-46
    - 修复“带事件的表单”部分中订阅 Observables 的方法
  - 修复一些拼写错误和语言问题 - Christopher C., Travis P.
- “TypeScript” 章节
  - 修复关于 enum 的一些不清晰的表述 - Frede H.
- “内置组件” 章节
  - 修复一个拼写错误，其中 [class] 应为 [ng-class] - Neal B.
- “Angular 工作原理” 章节
  - 修复语言拼写错误 - Henrique M.

## 修订版 11 - 2015-11-09

- 修复 TypeScript 优势的说明 - 特别感谢 Don H!
- 修复 Wayne R. 发现的大量拼写错误 - 特别感谢 Wayne!
- “Angular 工作原理” 章节
  - 修复拼写错误 - Jegor U.
  - 将组件转换为使用 inputs/outputs - Jegor U.
  - 修复 number 到 myNumber 的拼写错误 - Wayne R.
- “内置组件” 章节
  - 修复语言拼写错误 - Wayne R., Jek C., Jegor U.
  - 添加一个提示框，解释带连字符的对象键 - Wayne R.
- 使用控制器视图值作为 ng-style 颜色，而不是表单字段值
  - Wayne R.
- “Forms” 章节
  - 修复语言拼写错误 - Wayne R., Jegor U.
- “Angular 2 中的数据架构”
  - 曾意外作为“Forms”的一部分，现已提升为介绍性小章节 - Wayne R.
- “RxJS 第 1 部分” 章节
  - 修复语言拼写错误 - Wayne R.
- “RxJS 第 2 部分” 章节
  - 修复 Unicode 问题 - Birk S.
  - 澄清 combineLatest 返回值周围的语言 - Birk S.
- “TypeScript” 章节
  - 修复语言拼写错误 - Travis P., Don H.
- “Routing” 章节
  - 修复语言拼写错误 - Jegor U., Birk S.
- “First App” 章节
  - 修复指向 ng_for 的链接 - Mickey V.
- “HTTP” 章节
  - 修复语言拼写错误 - Birk S.
  - 澄清 YouTubeSearchComponent 中 ElementRef 的作用
  - 修复指向 RequestOptions 的链接 - Birk S.

## 修订版 10 - 2015-10-30

- 将“编写你的第一个 Angular2 Web 应用程序”章节升级至 angular-2.0.0-alpha.44
- 将“Routing”章节升级至 angular-2.0.0-alpha.44
- 修复 Rails 路由示例中的 'pages/about' - 特别感谢 Rob Y!

## 修订版 9 - 2015-10-15

- 添加“Routing”章节

## 修订版 8 - 2015-10-08

- 将第 1-5 章升级至 angular-2.0.0-alpha.39
- properties 和 events 已重命名为 inputs 和 outputs
- 修复 First App 章节中的一个问题，该问题声明 #newtitle 绑定到输入的值（实际上它绑定到 Control 对象） - Danny L
- CSSClass 已重命名为 NgClass
- ng-non-bindable 现在是内置的，因此无需将其作为指令注入
- 更新了 forms 章节，因为 forms API 有多项更改
- 修复 First App 章节中 NgFor 的源 URL - Frede H.

## 修订版 7 - 2015-09-23

- 添加“HTTP”章节
- 修复 For -> NgFor 拼写错误 - Sanjay S.

## 修订版 6 - 2015-08-28

- 添加 RxJS 章节：使用 Observables 的数据架构 - 第 1 部分：服务
- 添加 RxJS 章节：使用 Observables 的数据架构 - 第 2 部分：视图组件

## 修订版 5 - 2015-08-01

- 完成内置组件章节

## 修订版 4 - 2015-07-30

- 添加内置组件章节草稿
- 添加关于长 URL 换行的警告 - 特别感谢 Kevin B!
- 解释了 First App 章节中如何将注释绑定到组件 - 特别感谢 Richard M. 及其他人
- 修复副本拼写错误 - 特别感谢 Richard M.!
- 修复 TypeScript 使用 integer 而非 number - Richard M. 和 Roel V.
- 修复 "var nate =" 列表需要逗号才能成为有效的 JS 对象 - 特别感谢 Roel V.
- 将一些 "For" 指令提及重命名为 "NgFor" - 特别感谢 Richard M.
- 修复 "RedditArticle" 上的类型 - 特别感谢 Richard M.
- 解释了 First App 章节中如何将注释绑定到组件（特别感谢 Richard M. 及其他人）
- First App 章节的拼写和语法改进（特别感谢 Kevin B）
- How Angular Works 章节的拼写和代码改进（特别感谢 Roel V.）

## 修订版 3 - 2015-07-21

- 添加表单章节

## 修订版 2 - 2015-07-15

- 将所有章节和示例中的 For 指令更新为 NgFor（模板也从 *for= 更改为 *ng-for=）
- 将建议的静态 Web 服务器从 http-server 更改为 live-server，以便执行命令在 OSX/Linux 和 Windows 上都有效
- 将 @Component 的 properties 属性更改为与最新 AngularJS 2 格式匹配
- 将所有示例的 angular2.dev.js 包更新为最新版本
- 将所有示例的 typings 文件夹更新为最新版本

## 修订版 1 - 2015-07-01

图书的初始版本

