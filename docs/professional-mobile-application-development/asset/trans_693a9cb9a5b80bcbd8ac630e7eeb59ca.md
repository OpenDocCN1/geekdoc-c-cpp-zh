

![](img/a2ee65fa12dec630c30eee1873b57f84_347_0.png)

图 11-11：Visual Studio 模板目录

![](img/a2ee65fa12dec630c30eee1873b57f84_347_1.png)

图 11-12：PhoneGapStarter 项目

按 F5 生成应用程序，项目应如图 11-13 所示在模拟器中运行。

![](img/a2ee65fa12dec630c30eee1873b57f84_348_0.png)

图 11-13：Windows 7 模拟器中的 PhoneGap

## PhoneGap 工具和 IDE

由于 PhoneGap 应用使用 HTML、CSS 和 JavaScript 创建，开发者不受限于推荐的移动平台 IDE。每位开发者和设计师在创建适用于 PhoneGap 应用开发周期的 HTML、CSS 和 JavaScript 时，都有自己喜欢使用的一组工具。

### TextMate 和 Notepad++

你可以用来创建 PhoneGap 应用的最基本工具是文本编辑器。TextMate 是 Mac 上的文本编辑器，Notepad++ 是 Windows 计算机上的文本编辑器。由于 PhoneGap 应用使用 HTML 和 JavaScript，文本编辑器是一种可跨平台使用的工具。如果你要为 iPhone 和 Android 创建应用程序，可以在 TextMate 中编写代码。

如果你要为 BlackBerry、Windows Phone 7 或在 Windows 上的 Android 创建应用程序，可以使用 Notepad++。为多个平台使用同一编辑器可在编辑时保持一致性。TextMate 和 Notepad++ 均提供语法高亮和代码折叠。

你无法使用文本编辑器进行构建和编译，但可以在 Web 浏览器或 Ripple 等工具中进行大量测试。

### Ripple

在不熟悉的 IDE 中工作会非常令人沮丧，并且是巨大的时间浪费。在许多情况下，要求设计师使用 Xcode 或 Eclipse 是不可接受的，你也不希望如此。使用你熟悉的工具是使用 PhoneGap 的巨大好处之一。Ripple 可能就是这样的一种工具。你可以从 http://ripple.tinyhippos.com/download 获取 Ripple 模拟器。从下载页面，单击 Install，然后单击 Add to Chrome 按钮。安装 Ripple 后，它会在 Chrome 浏览器的菜单栏中放置一个图标，单击该图标将运行模拟器。

Ripple 是一个移动模拟器，可让开发者/设计师在不安装平台 SDK 的情况下运行为 PhoneGap 应用创建的 HTML。图 11-14 显示了在 Ripple 中运行的 PhoneGap 应用。

![](img/a2ee65fa12dec630c30eee1873b57f84_349_0.png)

图 11-14：Ripple 移动环境

### Firebug

Firebug 是 Firefox 浏览器的插件。你可以从 https://addons.mozilla.org/en-US/firefox/addon/firebug/ 获取 Firebug。由于它是 Firefox 扩展，你只需单击 Add to Firefox 按钮。Firebug 对于调试 HTML、JavaScript 和 CSS 很有用。如果你正在编写 PhoneGap 应用，且 JavaScript 都未触发，这可能表明 JavaScript 语法不正确。如果在 Firefox 中加载 .html 页面，你可以在 Firefox 控制台中看到错误，如图 11-15 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_350_0.png)

图 11-15：Firebug 控制台显示语法错误

Firebug 另一个用途是检查 HTML 元素。它使你能够查看应用于该元素的 CSS 样式。元素检查器还允许你测试对 HTML 的更改，并查看这些更改的效果。Firebug 还具有布局检查器，可显示 CSS 布局的外观以及边距、边框和填充。

### Dreamweaver 5.5

PhoneGap 的强大之处在于，懂 HTML/CSS 的人可以非常快速地让移动应用运行起来。Adobe 很早就意识到了这一点，并理解到，使用其工具（如 Adobe Fireworks）为 Web 应用程序创建设计的人，往往也是使用 Dreamweaver 以 HTML/CSS 实现这些设计的同一群人。Adobe 知道，有一个 Dreamweaver 用户群体可以用来轻松创建移动应用程序的工具将是有价值的。Dreamweaver 不只是许多人认为的 WYSIWYG（所见即所得）编辑器。Dreamweaver 是一个功能强大的工具，包含大量功能，可帮助 HTML/CSS 实现者交付出色的产品。

就在 Adobe 收购 Nitobi 之前，它将 PhoneGap 工具捆绑在 Dreamweaver 5.5 中以协助移动开发。由于目标受众可能甚至不知道什么是 SDK，Adobe 使得在机器上获取 iOS（仅限 Mac）和 Android 的模拟器和 SDK 变得简单。

### 在 Dreamweaver 5.5 中设置移动环境

你可以在“站点”菜单设置下的“移动应用”功能中找到 SDK 的路径。如果你有一份 Dreamweaver 5.5 的副本，并且一直按章节学习本书，那么你应该已经下载并配置好 SDK，因此只需设置 SDK 安装位置的路径即可。

如果你正在使用未安装 SDK 的机器，Android 路径旁边的“轻松安装”按钮正是说到做到：它会下载在模拟器中运行 Android 应用程序所需的一切。如果你未安装 iOS SDK，则在“移动应用”设置中有一个带有详细说明的链接，说明如何操作。图 11-16 显示了在 Dreamweaver 5.5 中配置并可供使用的 SDK。

![](img/a2ee65fa12dec630c30eee1873b57f84_350_1.png)

图 11-16：Dreamweaver 5.5 移动框架配置

### 在 Dreamweaver 5.5 中创建 PhoneGap 项目

设置移动框架路径后，只需在 Dreamweaver 5.5 中创建一个新的 PhoneGap 项目即可。如图 11-17 所示，选择“页面” > “示例” > “移动入门” > “jQuery Mobile (PhoneGap)”以创建新项目。

![](img/a2ee65fa12dec630c30eee1873b57f84_351_0.png)

图 11-17：新建 PhoneGap 项目

选择项目后，Dreamweaver 会包含 PhoneGap 的 JavaScript 库文件以及 jQuery 和 jQuery Mobile。此时，你可以开始添加逻辑来创建移动 PhoneGap 应用程序。当你准备好在模拟器中查看应用程序运行情况时，只需在“站点”菜单选项下的“构建和模拟”菜单组中选择框架，如图 11-18 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_351_1.png)

图 11-18：运行项目

在移动应用程序部署到设备或市场之前，你需要设置一些其他设置，例如 iOS 的配置文件。特定应用程序框架设置（如应用程序图标、启动屏幕图像和目标操作系统）位于“站点”菜单 > “应用程序”选项下，如图 11-19 所示。

Dreamweaver 并不是最便宜的解决方案，但如果你习惯该环境，或者正在寻找功能丰富的 HTML/CSS IDE，Dreamweaver 是创建 PhoneGap 应用程序的强大工具。

了解可用于创建 PhoneGap 移动应用的不同开发和测试环境后，你可以深入 PhoneGap 代码。

![](img/a2ee65fa12dec630c30eee1873b57f84_352_0.png)

图 11-19：应用程序设置

## PHONEGAP 项目

完成所有设置后，你可以专注于使用工具并检查使用 PhoneGap 创建的移动应用的代码。本节假设你对 HTML、CSS、JavaScript 和 jQuery 有基本了解，并在其他平台上使用过这些技术。

### PhoneGap 应用程序结构

PhoneGap 应用程序有三个组件：

- 原生代码：此代码未经修改（少数小例外除外，例如 Android 应用程序的初始设置以及为 Android 设置权限）。根据你使用的平台，目录结构将与该平台匹配。图 11-20 显示了 iOS 和 Android 中的目录结构。

- JavaScript：位于 PhoneGap 项目的 www 文件夹中，PhoneGap JavaScript 使你的代码可以访问设备的原生功能。

- HTML/CSS：这些文件提供应用程序的 UI 层。HTML、CSS 和 JavaScript 文件位于 PhoneGap 项目内的 www 文件夹中。

![](img/a2ee65fa12dec630c30eee1873b57f84_352_1.png)

图 11-20：PhoneGap 结构

