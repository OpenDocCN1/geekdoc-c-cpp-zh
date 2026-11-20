

## 第 2 章：下载并安装 Node.js

要开始构建 Node.js 应用程序，第一步是安装 node.js 框架。Node.js 框架适用于从 Windows 到 Ubuntu 和 OS X 的各种操作系统。安装 Node.js 框架后，您即可开始构建第一个 Node.js 应用程序。

Node.js 还可以通过使用自定义模块来嵌入外部功能或扩展功能。这些模块需要单独安装。模块的一个示例是 MongoDB 模块，它允许您从 Node.js 应用程序操作 MongoDB 数据库。

### 如何安装 node.js

使用 Node.js 的第一步是在客户端系统上安装 Node.js 库。要执行 Node.js 的安装，请执行以下步骤：

**步骤 1)** 访问网站 **https://nodejs.org/en/download/** 并下载所需的二进制文件。在我们的示例中，我们将下载 Node.js 的 32 位安装文件。

![](img/cbcb6538723209554d9dc578069d9e55_11_0.png)

**步骤 2)** 双击下载的 .msi 文件以开始安装。在第一个屏幕上单击“运行”按钮以开始安装。

![](img/cbcb6538723209554d9dc578069d9e55_12_0.png)

单击“运行”按钮

步骤 3) 在下一个屏幕中，单击“下一步”按钮以继续安装。

![](img/cbcb6538723209554d9dc578069d9e55_12_1.png)

单击“下一步”按钮

步骤 4) 在下一个屏幕中，接受许可协议并单击“下一步”按钮。

### 最终用户许可协议

请仔细阅读以下许可协议

Node.js 的使用许可如下：

版权归 Node.js 贡献者所有。保留所有权利。

特此免费授予任何获得本软件及相关文档文件（以下简称“软件”）副本的人无限制地处理本软件的权利，包括但不限于使用、复制、修改、合并、发布、分发、再授权和/或销售软件副本的权利，并允许向其提供软件的人也这样做，但需遵守

接受许可协议并单击“下一步”

步骤 5) 在下一个屏幕中，选择 Node.js 需要安装的位置，然后单击“下一步”按钮。

- 1. 首先输入 Node.js 安装的文件位置。安装后，Node.js 的文件将存储在此处。
- 2. 单击“下一步”按钮以继续安装。

### Node.js 安装向导

### 目标文件夹

选择自定义位置或单击“下一步”进行安装。

将 Node.js 安装到：

C:\Program Files (x86)\nodejs\

输入安装的文件位置

单击“下一步”按钮

步骤 6) 接受默认组件并单击“下一步”按钮。

### Node.js 安装向导

### 自定义设置

选择要安装功能的方式。

接受默认组件并单击“下一步”

步骤 7) 在下一个屏幕中，单击“安装”按钮以开始安装。

### Node.js 安装向导

### 准备安装 Node.js

单击“安装”以开始安装。单击“返回”以查看或更改任何安装设置。单击“取消”以退出向导。

单击“下一步”按钮以开始安装

步骤 8) 单击“完成”按钮以完成安装。

### Node.js 安装向导

### 已完成 Node.js 安装向导

单击“完成”按钮以退出安装向导。

Node.js 已成功安装。

单击“完成”按钮以完成安装

### 通过包管理器安装 node

在任何客户端计算机上安装 Node.js 的另一种方法是使用“包管理器”。

在 Windows 上，Node.js 包管理器称为 Chocolatey。它被设计为一个去中心化的框架，用于快速安装您需要的应用程序和工具。

要通过 Chocolatey 安装 Node.js，需要执行以下步骤。

**步骤 1) 安装 Chocolatey** - Chocolatey 网站（**https://chocolatey.org/**）有关于如何安装此框架的非常清晰的说明。

- 第一步是在命令提示符窗口中运行以下命令。此命令取自 Chocolatey 网站，是通过 Chocolatey 安装 Node.js 的标准命令。
- 以下命令是 PowerShell 命令，用于调用 Chocolatey 网站上的远程 PowerShell 脚本。此命令需要在 PowerShell 命令窗口中运行。
- 此 PowerShell 脚本会完成下载所需组件并相应安装它们的所有必要工作。

```
@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```

```
WARNING: You can safely ignore errors related to missing log files when
'upgrading from a version of Chocolatey less than 0.9.9.
'Batch file could not be found' is also safe to ignore.
'The system cannot find the file specified' - also safe.

chocolatey.nupkg file not installed in lib.
Attempting to locate it from bootstrapper.
PATH environment variable does not have D:\ProgramData\chocolatey\bin in it. A
ing...

Chocolatey (choco.exe) is now ready.
You can call choco from anywhere, command line or powershell by typing choco.
Run choco /? for a list of functions.
You may need to shut down and restart powershell and/or consoles
first prior to using choco.

Ensuring chocolatey commands are on the path
Ensuring chocolatey.nupkg is in the lib folder
```

步骤 2) 下一步是使用 Chocolatey 包管理器在本地计算机上安装 Node.js。可以通过在命令提示符中运行以下命令来完成。

```
cinst nodejs install
```

```
nodejs.install v5.2.0
The package nodejs.install wants to run 'chocolateyInstall.ps1'.
Note: If you don't run this script, the installation will fail.
Note: To confirm automatically next time, use '-y' or consider setting
'allowGlobalConfirmation'. Run 'choco feature -h' for more details.

Do you want to run the script?
(1) yes
(2) no
(3) print
yes

Downloading nodejs.install 64 bit
  from 'https://nodejs.org/dist/v5.2.0/node-v5.2.0-x64.msi'
Installing nodejs.install...
nodejs.install has been installed.
The install of nodejs.install was successful.
```

如果安装成功，您将收到 Node.js 安装成功的消息。

注意：如果出现类似
"C:\ProgramData\chocolatey\lib\libreoffice\tools\chocolateyInstall.ps1" 的错误，则手动
在路径中创建文件夹

### 在 Node.js 中运行您的第一个 Hello World 应用程序

下载并安装 Node.js 到您的计算机后，让我们尝试在 Web 浏览器中显示“Hello World”。

创建名为 firstprogram.js 的 Node.js 文件

```
var http = require('http');

http.createServer(function (req, res) {
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end('Hello World!');
}).listen(8080);
```

### 代码说明：

- 1. “require” 函数的基本功能是读取 JavaScript 文件，执行该文件，然后返回一个对象。使用此对象，可以使用 require 函数调用的模块中提供的各种功能。因此在我们的例子中，由于我们想要使用 http 的功能，我们正在使用 require(http) 命令。
- 2. 在代码的第 2 行中，我们正在创建一个基于简单函数的服务器应用程序。每当向我们的服务器应用程序发出请求时，就会调用此函数。
- 3. 当收到请求时，我们要求我们的函数向客户端返回“Hello World”响应。writeHead 函数用于向客户端发送标头数据，而 end 函数将关闭与客户端的连接。
- 4. 然后我们使用 .listen 函数使我们的服务器应用程序在端口号 8080 上监听客户端请求。您可以在此处指定任何可用端口。

### 执行代码

步骤 1) 将文件保存到您的计算机：C:\Users\Your Name\firstprogram.js

步骤 2) 在命令提示符中，导航到存储文件的文件夹。输入命令

```
Node firstprogram.js
```

