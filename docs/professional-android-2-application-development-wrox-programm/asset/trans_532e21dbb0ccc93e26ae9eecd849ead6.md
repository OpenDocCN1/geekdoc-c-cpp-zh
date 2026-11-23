

安装 Eclipse 包括将下载内容解压到新文件夹中。完成后，运行 Eclipse 可执行文件。首次启动时，为您的 Android 开发项目创建新工作区。

## 使用 Eclipse 插件

Eclipse 的 ADT 插件通过将开发者工具（包括模拟器和类到 dex 转换器）直接集成到 IDE 中，简化了您的 Android 开发。虽然您不必使用 ADT 插件，但它确实能让创建、测试和调试应用程序变得更快、更容易。

ADT 插件将以下内容集成到 Eclipse 中：

- 一个 Android 项目向导，可简化新项目创建并包含基本应用程序模板
- 基于表单的清单、布局和资源编辑器，帮助您创建、编辑和验证 XML 资源
- Android 项目的自动构建、转换为 Android 可执行文件（.dex）、打包为包文件（.apk）以及将包安装到 Dalvik 虚拟机
- Android 虚拟设备管理器，可让您创建和管理托管运行特定 Android OS 版本并设置内存限制的模拟器的虚拟设备
- Android 模拟器，包括控制模拟器外观和网络连接设置，以及模拟来电和短信的功能
- Dalvik 调试监控服务 (DDMS)，包括端口转发、堆栈、堆和线程查看、进程详细信息以及屏幕捕获功能
- 访问设备或模拟器的文件系统，使您能够浏览文件夹树并传输文件
- 运行时调试，因此您可以设置断点并查看调用堆栈
- 所有 Android/Dalvik 日志和控制台输出

图 2-1 显示了安装了 ADT 插件的 Eclipse 中的 DDMS 透视图。

## 安装 ADT 插件

按照以下步骤安装开发者工具插件：

- 1. 在 Eclipse 中选择 Help > Install New Software...。
- 2. 在出现的对话框中，将以下地址输入到 Work With 文本输入框并按 Enter：https://dl-ssl.google.com/android/eclipse/
- 3. Eclipse 将搜索 ADT 插件。完成后，它将显示可用插件，如图 2-2 所示。通过单击 Developer Tools 根节点旁的复选框选择它，然后单击 Next。
- 4. Eclipse 将下载插件。完成后，确保已选中 Android DDMS 和 Android Developer Tools 插件，然后单击 Next。

![](img/5eb9f29342b60beb1c2227e9ed685767_54_0.png)

## 图 2-1

- 5. 阅读并接受许可协议条款，然后单击 Next，再单击 Finish。由于 ADT 插件未签名，安装继续前会提示您。
- 6. 安装完成后，您需要重新启动 Eclipse 并更新 ADT 首选项。重新启动并选择 Window > Preferences ...（MacOS 上为 Eclipse > Preferences）。
- 7. 然后从左侧面板选择 Android。
- 8. 单击 Browse... 并导航到解压 Android SDK 的文件夹；然后单击 Apply。列表将更新以显示每个可用的 SDK 目标，如图 2-3 所示。单击 OK 完成 SDK 安装。

> 如果您下载了新版本的 SDK 并将其放置在不同位置，则需要更新此首选项以反映 ADT 应该用于构建的 SDK。

## 图 2-2

## 可用软件

选中您要安装的项目。

| 名称 | 版本 |
|---|---|
| 开发者工具 | |
| Android DDMS | 0.8.3.v200906031112-12945 |
| Android 开发工具 | 0.8.3.v200906031112-12945 |

- 仅显示可用软件的最新版本
- 隐藏已安装的项目
- 按类别分组项目
- 安装期间联系所有更新站点以查找所需软件

## 图 2-3

## Android 首选项

| 目标名称 | 供应商 | 平台 | API- |
|---|---|---|---|
| Android 1.1 | Android 开源项目 | 1.1 | 2 |
| Android 1.5 | Android 开源项目 | 1.5 | 3 |
| Android 2.0 | Android 开源项目 | 2.0 | 5 |
| Android 2.0.1 | Android 开源项目 | 2.0.1 | 3 |
| Google APIs | Google Inc. | 1.5 | 3 |

## 更新插件

随着 Android SDK 的成熟，ADT 插件可能会频繁更新。在大多数情况下，要更新插件，您只需：

- 1. 导航到 Help > Check for Updates。
- 2. 如果有可用的 ADT 更新，它们将显示出来。只需选择它们并选择 Install。

> 有时插件升级可能非常重大，以至于无法使用动态更新机制。在这种情况下，您可能需要在安装较新版本之前完全删除之前的插件，如上一节所述。

## 创建您的第一个 Android 应用程序

您已下载 SDK、安装 Eclipse 并插入了插件。您现在可以开始为 Android 编程了。首先创建新项目并设置 Eclipse 运行和调试配置。

## 启动新 Android 项目

要使用 Android 新建项目向导创建新 Android 项目，请执行以下操作：

- 1. 选择 File > New > Project。
- 2. 从 Android 文件夹中选择 Android Project 应用程序类型，然后单击 Next。
- 3. 在出现的对话框中（如图 2-4 所示），输入新项目的详细信息。“Project name”是项目文件的名称；“Package name”指定其 java 包；“Create Activity”允许您指定将作为初始 Activity 的类的名称；“Application name”是应用程序的显示名称。“Min SDK Version”允许您指定应用程序将运行的最低 SDK 版本。

> 选择最低 SDK 版本需要在获得较新 SDK 版本提供的功能和使应用程序可供更多 Android 设备使用之间做出选择。您的应用程序将在运行指定版本或更高版本的任何设备上的 Google Android Market 中提供。Android 版本 1.6 (Donut) 是版本 4 — 在印刷时，大多数 Android 设备当前至少运行版本 4。2.0 (Eclair) SDK 是版本 5，而 2.1 是版本 7。

- 4. 输入详细信息后，单击 Finish。

![](img/5eb9f29342b60beb1c2227e9ed685767_57_0.png)

## 图 2-4

如果您选择了 Create Activity，ADT 插件将创建一个包含扩展 Activity 的类的新项目。默认模板并非完全为空，而是实现了 Hello World。在修改项目之前，请利用此机会配置用于运行和调试的启动配置。

## 创建启动配置

启动配置允许您指定运行和调试应用程序的运行时选项。使用启动配置，您可以指定以下内容：

- 要启动的项目和 Activity
- 要使用的虚拟设备和模拟器选项
- 输入/输出设置（包括控制台默认值）

您可以为运行和调试应用程序指定不同的启动配置。以下步骤演示如何为 Android 应用程序创建启动配置：

- 1. 从 Run 菜单中选择 Run Configurations... 或 Debug Configurations...。
- 2. 在项目类型列表上右键单击 Android Application，然后选择 New。
- 3. 为配置输入名称。您可以为每个项目创建多个配置，因此请创建一个描述性标题，以帮助您识别此特定设置。
- 4. 现在选择启动选项。第一个（Android）选项卡允许您选择要运行的项目以及运行（或调试）应用程序时要启动的 Activity。图 2-5 显示了您之前创建的项目的设置。
- 5. 使用图 2-6 中显示的 Target 选项卡选择要在其上启动的默认虚拟设备，或选择 manual 以每次选择设备或 AVD。您还可以配置模拟器的网络连接设置，并在启动虚拟设备时可选地擦除用户数据并禁用启动动画。使用命令行文本框，如有需要，可以指定其他模拟器启动选项。

![](img/5eb9f29342b60beb1c2227e9ed685767_58_0.png)

## 图 2-5

![](img/5eb9f29342b60beb1c2227e9ed685767_58_1.png)

## 图 2-6

