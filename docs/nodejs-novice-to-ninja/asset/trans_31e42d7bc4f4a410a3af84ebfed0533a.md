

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

