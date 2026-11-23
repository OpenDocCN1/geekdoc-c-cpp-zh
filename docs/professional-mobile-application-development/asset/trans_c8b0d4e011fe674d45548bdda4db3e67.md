

## 获取所需工具

开发 Titanium 所需的工具获取过程相当简单。注册过程相对轻松，完成免费注册后，您即可立即访问所有支持论坛和插件市场。所有事务均在 Appcelerator 网站上处理，安装程序是一个单一包。

## 安装 Titanium Studio

Titanium Studio 可安装在 Mac 或 PC 上。第 7 章讨论了安装 iOS 开发工具。如果您尚未安装此开发环境，以及第 6 章中讨论的 Android 开发环境，请复习那些章节以获取为这些平台开发所需的一切。它们是使用 Titanium 开发这些平台的先决条件。请注意，由于 iOS SDK 仅在 Mac OSX 上可用，您只能在 Mac 上使用 Titanium Studio 创建 iOS 应用。

访问 http://www.appcelerator.com 并单击“下载 Titanium”按钮。系统会提示您注册一个帐户。虽然 Titanium Mobile 框架免费使用，但它需要一个活跃的开发者帐户。这还可让您访问论坛、支持中心和市场。

安装 Titanium 后，首次运行时只需进行最少配置。

配置 Titanium 的第一步是选择工作区。工作区只是一个花哨的说法，指用于存放项目的文件夹。默认情况下，Titanium 将此文件夹放在您的用户文档文件夹中（参见图 10-4），但您可以随意将其移动到任何想要的位置。

![](img/a2ee65fa12dec630c30eee1873b57f84_316_0.png)

首次打开项目时，您将看到此工作区启动器。选择工作区位置后，将其标记为默认值。

图 10-4：选择您的工作区

> > 将 Titanium Studio 包添加到开发流程中，使业余或爱好程序员和专业程序员 alike 都觉得开发过程更加轻松，因为可以轻松看到与现代 IDE 的相似之处。
> > 
> > 当 Titanium 项目最初启动时，开发者必须将自己的文本编辑器与 Titanium Developer 应用程序一起使用。它充当了一些 Python 脚本的包装器，这些脚本执行构建并启动模拟器。Titanium Studio 是一个全新的产物。
> > 
> > 熟悉 Eclipse 外观和感觉的人在 Titanium Studio 中应该会感到如鱼得水，因为 Aptana 是建立在 Eclipse 之上的包装器。话虽如此，进行 Titanium 开发和原生 Android 开发必须安装 Eclipse。

开箱即用，您需要添加指向 Android SDK 的链接才能为 Android 构建项目。转到 首选项 ➤ Titanium Studio ➤ Titanium，如图 10-5 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_317_0.png)

图 10-5：配置 Android SDK

Titanium 根据其可以针对操作系统进行的查询，处理指向 iOS SDK（在 Mac OS X 中）链接的配置。选择要构建的 Android SDK 后，您即可准备好创建第一个项目。创建项目相对简单。首先选择一个工作区，然后单击 App Explorer 窗口上的“创建项目”按钮——默认情况下，它停靠在左侧，如图 10-6 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_317_1.png)

图 10-6：Titanium Studio 控制面板

填写图 10-7 中显示的新建项目表单。

确保填写与您的应用程序相关的项目信息。请务必使用 App Id 格式方案 com.companyname.project.applicationname。

选择 App Id 时，请注意该名称将永久使用。可以更改此 App Id，但您不希望在签署构建或发布到应用市场后更改应用程序的名称。App Id 是 Titanium、Google Play 和 iTunes App Store 用来确定您是否已对产品进行版本控制的唯一标识符，如果在发布后更改 App Id，可能会阻止已下载您的应用程序的人获得更新。

如果您已安装 iOS SDK，并已将 Android SDK 链接添加到 Titanium Studio，那么此时 iPad、iPhone 和 Android 均可作为可选选项。

完成新建项目表单后，向导将构建您的工作区并将开发者带入 TiApp 编辑器；这使您可以在友好的图形界面（参见图 10-8）或 XML 编辑器（参见图 10-9）中完全自定义应用程序配置文件。

![](img/a2ee65fa12dec630c30eee1873b57f84_318_0.png)

图 10-7：创建新的 Titanium 移动项目

![](img/a2ee65fa12dec630c30eee1873b57f84_318_1.png)

图 10-8：TiApp GUI 编辑器

图 10-8 显示了 TiApp 编辑器的 GUI 版本。这是一种简单的点击式方法，用于设置 TiApp XML 文件中的值。它公开了配置文件的基本选项，但要获得完整功能集，您必须手动编辑 XML 文件，如图 10-9 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_319_0.png)

图 10-9：TiApp XML 编辑器

此时，您已拥有一个“Hello World！”应用程序，可以部署到目标平台的任何相应模拟器中。

## 下载 Kitchen Sink

您可以使用“示例”选项卡导入 Kitchen Sink 项目，以获取不同 UI 元素的代码示例。从 Git 仓库获取 Kitchen Sink 的最新版本只需片刻。

否则，您可以从 Appcelerator GitHub 仓库自行获取 (https://github.com/appcelerator/KitchenSink)。

在 Kitchen Sink 应用程序中，您可以获得 Titanium 提供的所有 UI 元素的示例，并附带一个可在模拟器中运行的应用程序来测试其渲染效果。在刚开始时，这非常宝贵，因为它可以快速演示不同平台处理的基本导航，并提供相应的代码。

## 开发

从这一点开始，本章讨论应用程序布局，并对 Titanium 整体进行了说明。

### 项目结构

项目布局在“应用程序资源管理器”选项卡中显示，如图 10-9 所示。选项如下：

- Resources：所有项目元素都放在此文件夹中。每个单独的应用程序面板可以保存在单个 JavaScript 文件中，以便稍后包含。我建议在此文件夹下为图像、样式和数据库脚本创建单独的文件夹。
- android：这是专门针对 Android 构建时使用的文件夹。它保存您的 Android 特定 UI 元素。
- iPhone：这是专门针对 iPhone 构建时使用的文件夹。它保存您所有的 iPhone 特定 UI 元素。
- app.js：应用程序启动时运行此文件。它包含对其他类、视图、UI 元素和数据库的所有引用，并且是声明所有全局变量的地方。这是您从 resources 文件夹包含窗口的位置。

接下来将介绍 Titanium 的基础知识以及如何使用它来开发移动应用程序。

### Titanium 基础

当向大多数 Web 开发者提及 JavaScript 时，他们会感到不适。事实上，大多数时候，他们讨厌的并不是 JavaScript，而是大多数 Web 浏览器的文档对象模型（DOM）导致了跨浏览器不一致性。归根结底，JavaScript 是一门优美的语言，具有许多高级编程概念，从函数式世界借鉴了许多概念，但始终忠实于其作为面向对象语言的根源。JavaScript 最初是为向网页添加交互性而创建的。Titanium 也处理 UI 事件并构建 UI。JavaScript 是一种弱类型语言，因此所有变量和函数引用都使用 var 关键字声明。

除非正确命名空间，否则变量、类和函数都是全局的：在为应用程序中的元素命名时，请务必记住这一点。

命名空间是防止因 JavaScript 的全局性质而导致命名冲突的方法。命名空间是持久化作用域的包装器。

以下代码展示了围绕变量创建命名空间和创建函数的两个示例。第一种是最简单的形式，直接且具体地创建对象的每个部分。第二种是更优雅的形式，使用预期的字段和函数初始化命名空间。

```
var testNS = {};
testNS.name = "Namespace Test";
testNS.hello = new function(){
    return 'Hello from ' + testNS.name;
};
```

