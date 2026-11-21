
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
