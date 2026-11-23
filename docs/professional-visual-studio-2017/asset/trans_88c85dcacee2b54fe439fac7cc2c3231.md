

![](img/4b094f2fedf2a850ca45ab75a3c83389_697_0.png)

### FIGURE 21-23

用于向应用程序提供额外输入的按钮（除了使用模拟器本身中央部分的鼠标之外）沿顶部排列。按钮的用途如下：

- 主屏幕: 模拟点击设备上的主屏幕按钮。
- 锁定: 锁定模拟器上的屏幕。可以通过滑动屏幕来解除锁定。
- 截屏: 将当前屏幕的图像保存到磁盘。
- 向左旋转: 将模拟器向左旋转 90 度。
- 设置: 显示用于配置设备键盘和位置的屏幕。您可以在图 21-24 中查看设置屏幕。

### 设置

### 键盘

- 使用硬件键盘

### 位置

选择位置

### 触控 ID

关闭

模拟触控 ID。

### 内容

重置内容和设置

移除此设备的所有已安装应用、内容和设置

### FIGURE 21-24

通过右键单击模拟器，可以使用其他选项。图 21-25 说明了这些选项。

![](img/4b094f2fedf2a850ca45ab75a3c83389_700_0.png)

### FIGURE 21-25

前四个选项与模拟器顶部栏中的前四个项目相同。其他选项如下：

- **向右旋转:** 将模拟器向右旋转 90 度。
- **摇晃手势:** 模拟设备上的摇晃手势。
- **切换通话状态栏:** 打开或关闭通话期间出现的状态栏。
- **模拟内存警告:** 在设备上引发内存警告，该警告将由应用程序解释。
- **切换键盘:** 显示或隐藏模拟器上的软键盘。
- **重启:** 关闭模拟器，然后再次打开。

- 设置: 显示图 21-24 中看到的设置屏幕。

### SUMMARY

毫无疑问，Xamarin 的吸引力之一在于允许 C# 开发人员使用单一代码库创建可在 Windows、Android 和 iOS 上运行的应用程序。虽然现实是需要进行一些平台特定的开发，但 Xamarin 无疑有助于提高代码复用的可能性。在本章中，我们在考察这些项目在跨平台迁移时的调试体验的同时，浏览了 Xamarin 功能的表面。

## 22 Mobile Applications Using JavaScript

### 本章内容？

- Apache Cordova 的主要特性
- 了解 Apache Cordova 项目的结构
- 配置和调试 Apache Cordova 应用程序

### WROX.COM 本章代码下载

本章的 wrox.com 代码下载可通过在 www.wrox.com 上搜索本书的 ISBN 编号（978-1-119-40458-3）找到。代码及任何相关支持文件位于本章各自的文件夹中。

在第 21 章“使用 .NET 的移动应用程序”中，您了解了如何使用 Visual Studio 2017 使用 .NET 语言创建移动应用程序。但并非每个开发人员都想使用 C# 来创建移动应用程序，更不用说许多开发人员在 HTML、CSS 和 JavaScript 的 Web 前端世界中感到更加自在了。将移动开发限制在 .NET 平台会阻止这些开发人员参与其中。对于符合上述最后一类的开发人员，Apache Cordova 是用于弥合 Web 开发与移动开发之间差距的最常用框架之一。在本章中，我们将考察 Visual Studio 2017 为在 Cordova 开发领域工作的程序员提供的支持。

### 什么是 Apache Cordova？

虽然 Apache Cordova 的历史并不算特别悠久，但它已迅速成为移动开发领域的主流。它最初的构想是为了消除 2000 年代末创建智能手机应用程序的众多且各不相同的方式。根据您的平台，您可能需要了解 C#、Objective-C 或 Java，并且需要了解也特定于平台的不同 UI 范式。作为源自 Code Camp 的一个想法，PhoneGap 成为一个统一的平台，使开发人员能够针对所有主要手机操作系统进行开发，同时在 HTML、CSS 和 JavaScript 这一共同环境中开发应用程序。最初创建 PhoneGap 的公司（Nitobi Inc.）于 2011 年被 Apache 收购，源代码被贡献给了 Apache Software Foundation（一个非营利性开源开发者社区），项目被重命名为 Apache Cordova。

从架构上讲，Cordova 使用 HTML5 和 CSS 渲染视图，并使用 JavaScript 处理逻辑。原生设备功能（例如相机、GPS 或加速度计）通过 HTML5 公开，前提是设备的浏览器支持必要的 HTML5 元素。幸运的是，对于绝大多数现代手机来说，这并不是一个重大问题。Android 设备、iPhone、Windows Phone 和 BlackBerry 都支持所有主要功能类别。

Visual Studio 2017 通过名为 Tools for Apache Cordova 或 TACO 的工作负载支持 Apache Cordova。此工作负载可通过主安装窗格获得，也可以事后通过 New/Add Project 对话框添加（如图 22-1 所示）。如果您单击 Open Visual Studio Installer 链接，安装程序将打开，您可以选择 Mobile Development with JavaScript 工作负载。

![](img/4b094f2fedf2a850ca45ab75a3c83389_704_0.png)

### FIGURE 22-1

安装后，许多工具和组件将添加到您的系统中。首先，Node.js 和 Node Package Manager (npm) 都已安装。有关 Node 的更多详细信息，请参见第 19 章“Node.js 开发”。Git for Windows 已安装，假设 Cordova 开发人员熟悉将 Git 用作源代码控制存储库。在 Android 方面，包含许多 SDK 和构建工具，以便在 Android 设备上构建和测试您的项目。同样，还可以选择包含许多 Android 设备定义。当它们可用时，您可以在这些模拟器之一中启动您的应用程序。

### 创建 Apache Cordova 项目

创建 Apache Cordova 项目的步骤从 New Project 对话框（如图 22-1 所示）开始。可以通过 File > New > Project 菜单选项访问。如果您只是浏览左侧的树形视图，则不容易找到 Cordova 模板。它位于 JavaScript 节点，然后是 Mobile Apps 节点。唯一的选项是 Blank App (Apache Cordova)，用于使用 Cordova 创建一个基本的简单网站。选择模板，提供名称和解决方案，然后单击 OK。

如果您以前未在计算机上创建过 Node.js 应用程序，则系统会提示您取消阻止一个端口，以便 Node 可以监听请求。提示将如图 22-2 所示。单击 Allow Access，以便 Node 可为您的应用程序工作。

![](img/4b094f2fedf2a850ca45ab75a3c83389_705_0.png)

### FIGURE 22-2

片刻之后，您的项目即可使用。项目布局可以在图 22-3 中的 Solution Explorer 中查看。接下来的几个部分将介绍 Cordova 项目的主要组件。

![](img/4b094f2fedf2a850ca45ab75a3c83389_706_0.png)

### FIGURE 22-3

### 合并文件夹

如图 22-3 所示，merges 文件夹包含每个目标移动平台（Android、iOS 和 Windows）的子文件夹。每个文件夹包含特定于相应平台的内容。这就是 merges 文件夹的用途——提供一个位置，您可以在其中放置依赖于应用程序运行所在平台的资产。

文件夹中找到的任何内容都会在预生成或准备过程中复制。作为一个具体示例，merges/android 文件夹中找到的任何内容都会复制到 Android 项目使用的 Web 应用程序文件夹中。此复制发生在基础 Web 应用程序被复制之后。相同的流程也适用于 iOS 和 Windows 文件夹。

您会注意到，Android 和 Windows 文件夹都包含 platformOverrides.js 文件。还有一个 jscompat.js 文件。platformOverrides 的目的是将 jscompat 文件加载到页面上的 <script> 标记中。jscompat 文件旨在为旧浏览器上的较新功能提供一致的支持。此功能通常称为 polyfill。对于 Android 设备，添加了 bind() 功能。对于 Windows，它添加了名为 safeHTML 的 polyfill 库。

### 插件文件夹

插件用于从 Cordova 内部访问原生设备的功能，这些功能并非简单 Web 应用程序已有。基本上，插件是一个为跨不同平台工作而开发的库，它将所需的原生功能公开给 JavaScript。如果需要，插件将更新平台清单（该文件让平台知道应用程序需要启用哪些功能）。

虽然您当然可以手动添加插件，但您更有可能使用 config.xml 文件提供的界面。此界面将在本章后面的“Additional Files and Folders”部分中描述。

### www 文件夹

正如名称所示，www 文件夹包含 Web 应用程序内容，这些内容将（最终）被打包到原生移动应用程序中。预计开发人员将大部分精力用于处理此文件夹中的资产。

应用程序的默认入口点是 index.html 文件。启动 Cordova 应用程序时，它会自动加载。

