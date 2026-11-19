

## 设置开发环境

Android 开发者在计算机上编写和测试应用程序，然后将这些应用程序部署到实际设备硬件上进行进一步测试。

在本章中，你将熟悉开发 Android 应用程序所需掌握的所有工具。你将了解如何在虚拟设备和实际硬件上配置开发环境。你还将探索 Android SDK 及其提供的所有功能。

> 注意
> Android SDK 和 Android Studio 会频繁更新。我们已尽力提供最新工具的最新步骤。但是，本章中描述的这些步骤和用户界面可能随时更改。请参阅 Android 开发网站 (http://d.android.com/sdk/index.html) 和我们图书的网站 (http://introductiontoandroid.blogspot.com) 以获取最新信息。

## 配置开发环境

要编写 Android 应用程序，你必须为 Java 开发配置编程环境。该软件可在线免费下载。Android 应用程序可以在 Windows、Macintosh 或 Linux 系统上开发。

要开发 Android 应用程序，你的计算机上需要安装以下软件：

- Java 开发工具包 (JDK)，7 版，可在 http://oracle.com/technetwork/java/javase/downloads/index.html 下载（或者，如果你怀旧，可在 http://java.sun.com/javase/downloads/index.jsp 下载）。如果你在 Mac OS X 上开发，应使用 Java 运行时环境 (JRE) 6 版来运行 Android Studio，然后将项目配置为运行 JDK 7。

- 最新的 Android SDK。在本书中，我们将介绍使用随 Android Studio 提供的 Android SDK，它适用于 Windows、Mac 或 Linux，可在 http://d.android.com/sdk/index.html 下载。Android Studio 包含本书示例和开发 Android 应用程序所需的一切内容。随 Android Studio 提供的其他项目包括 SDK Tools、Platform Tools、最新的 Android 平台以及用于模拟器的最新 Android 系统镜像。

- 需要兼容的 Java IDE。幸运的是，Android Studio 已提供，并基于免费的 IntelliJ IDEA 社区版（一种用于 Java 开发的 IDE）。Android Studio 已预装最新的 Android SDK。本书专注于使用 Android Studio。使用 Android Studio 的替代方案是使用 IntelliJ IDEA 社区版或旗舰版，或使用你自己的 Eclipse 副本，但不幸的是：Eclipse Android Developer Tools 插件不再受支持，因此我们只能出于这个原因推荐你使用 Android Studio。

Android 开发系统要求的最新完整列表可在 http://d.android.com/sdk/index.html 查看。

> **提示**
> 
> 开发者应使用 Android Studio 进行 Android 开发，因为这是 Android 应用程序开发的官方 IDE。JetBrains 开发团队已将 Android 开发工具直接集成到 Android Studio 中。虽然本书以前版本介绍了如何使用 Eclipse 开发 Android 应用程序，但本版本将仅介绍使用 Android Studio。有关使用 Android Studio 的信息，请阅读 http://d.android.com/tools/studio/index.html 上的概述。
> 
> 有关从命令行管理项目的信息，请先阅读 http://d.android.com/tools/projects/projects-cmdline.html；该链接讨论了使用命令行工具，这可能对在其他环境中开发有用。你可以在此处下载独立的 SDK 工具：http://d.android.com/sdk/index.html#Other。此外，请阅读 http://d.android.com/tools/debugging/debugging-projects-cmdline.html 以获取从其他 IDE 调试的信息，并阅读 http://d.android.com/tools/testing/testing_other.html 以获取从其他 IDE 测试的信息。

基本安装流程遵循以下步骤：

- 1. 下载并安装适用于你操作系统的相应 JRE/JDK。
- 2. 下载并安装或解压适用于你操作系统的相应 Android Studio 包。安装 Android Studio 时，请确保为你的系统设置选择所有可用组件，如 Android Studio 安装向导的“选择组件”对话框（如图 2.1 所示）所示。最后一个组件“性能 (Intel® HAXM)”可能无法在你的设备上安装，但如果该特定组件不可用，请不要担心。请确保已选择安装 Android SDK 和 Android 虚拟设备。

![](img/931f28a06e14c31e8292242490ebd567_68_0.png)

图 2.1 Android Studio 安装向导的“选择组件”对话框。

- 3. 启动 Android Studio 并使用 Android SDK 管理器下载并安装你可能使用的特定 Android 平台版本和其他组件，包括文档、USB 驱动程序和其他工具。Android SDK 管理器已直接集成到 Android Studio 中，也可作为可从 Android Studio 内访问的独立工具使用。关于要选择安装哪些组件，我们建议进行完整安装（全部选择）。
- 4. 如有必要，通过安装相应的 USB 驱动程序将计算机配置为设备调试。
- 5. 将你的 Android 设备配置为设备调试。
- 6. 开始开发 Android 应用程序。

本书不会为前面步骤中列出的每个组件提供详细的逐步安装说明，主要原因如下：

- 这是一本中级/高级图书，我们期望你对安装 Java 开发工具和 SDK 有一定的了解。
- Android 开发者网站提供了关于安装开发工具并在各种不同操作系统上配置它们的详尽信息。安装 Android Studio 的说明可在 http://d.android.com/sdk/installing/index.html?pkg=studio 查看，安装独立 SDK 的说明可在 http://d.android.com/sdk/installing/index.html?pkg=tools 查看。
- 安装 Android SDK 所需的精确步骤会随每个版本微妙变化，因此你最好查看 Android 开发者网站以获取最新信息。

请记住，Android SDK、Android Studio 和工具会频繁更新，可能与本书中定义的开发环境（如简介所述）不完全匹配，并且在你的计算机上可能与本书中展示的不同。话虽如此，我们将帮助你完成本节描述的流程中的一些后续步骤，起始于你已按照上述基本安装流程中的第 2 步安装并配置了 JDK 和 Android Studio 之后。我们将探索 Android SDK 并查看开发应用程序所需的一些核心工具。然后，在下一章中，你将测试开发环境并编写第一个 Android 应用程序。

## 为设备调试配置操作系统

要在 Android 设备上安装和调试 Android 应用程序，你需要配置操作系统以通过 USB 电缆访问设备（如图 2.2 所示）。在某些操作系统（例如 Mac OS X）上，这可能会自动工作。但是，对于 Windows 安装，你需要安装相应的 USB 驱动程序。你可以从以下链接了解如何下载和安装任何 Google Nexus 设备的 Windows USB 驱动程序：http://d.android.com/sdk/win-usb.html。如果你使用的是 Galaxy Nexus 设备，可以在此处下载驱动程序：http://www.samsung.com/us/support/owners/product/GT-I9250TSGXEN。对于其他制造商的设备，你可以在此处了解有关相应 USB 驱动程序的更多信息：http://d.android.com/tools/extras/oem-usb.html。在 Linux 下，需要执行一些其他步骤；有关更多信息，请参阅 http://d.android.com/tools/device.html。

## 为调试配置 Android 硬件

Android 设备默认禁用调试。你的 Android 设备必须通过 USB 连接启用调试，以便工具可以安装和启动你部署的应用程序。

![](img/931f28a06e14c31e8292242490ebd567_69_0.png)

图 2.2. 在开发机上使用 IDE 和设备模拟器以及连接到开发机的 Android 手持设备进行 Android 应用程序调试。

