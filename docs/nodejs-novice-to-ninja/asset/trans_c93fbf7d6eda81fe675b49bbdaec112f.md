

## 2. HTTP POST 请求中的正文数据：

- a. Express 默认不会解析
- b. 可通过 Request.query 属性返回的对象获取
- c. 可通过 Request.querystring 属性返回的对象获取
- d. 可通过 Request.body 属性返回的对象获取

## 3. HTTP POST 请求中的文件上传数据：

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

