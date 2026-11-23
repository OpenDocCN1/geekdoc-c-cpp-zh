

## Logitech Squeezebox Controller

Logitech Squeezebox 是一款网络音乐播放器。该产品系列可通过此跨平台应用远程控制。该应用在 iOS 和 Android 之间保持一致的外观和体验，充分利用了 PhoneGap 快速部署的能力。界面几乎相同，同时兼顾了屏幕分辨率和平台特性的差异。图 11-2 显示了 Squeezebox 控制器的界面。

## Wikipedia

当像 Wikipedia 这样的网站选择 PhoneGap 作为其移动应用平台时，这确实说明了什么问题。因为 Wikipedia 的吸引力一直在于其超文本的使用，破坏这种感觉无异于更换品牌。以文本表达简洁性，同时仍是一个自包含的应用程序，如图 11-3 所示。

下一节将讨论 PhoneGap 与 HTML5 标准的协作方式，以及 HTML5 在 Web 上的表现方式之间的差异。

## PHONEGAP 与 HTML5 的差异

由于 PhoneGap 以 HTML5 为基础，因此它可以访问运行应用程序的设备 Web 框架中可用的任何 HTML5 功能。PhoneGap 与 HTML5 之间的一个差异在于 PhoneGap 中可用的额外设备交互。这些功能可以涉及任何与设备底层（特别是传感器）通信的内容，或者更多的是逻辑解决方案，例如推送通知或应用内购买。PhoneGap 与 HTML5 之间的另一个差异是，PhoneGap 在不同设备上以相同的方式实现功能，因此访问 GPS 功能对所有 PhoneGap 设备都使用相同的 JavaScript 来处理。无论您使用的是 iPhone、Android、BlackBerry 还是 Windows Phone 7 的 GPS 功能，从 GPS 获取数据的调用都是相同的。PhoneGap 应用与 HTML5 之间的另一个差异是，使用 PhoneGap 构建的应用程序会编译为设备上的原生应用，并且可以在没有 Internet 的情况下在设备上使用。

![](img/a2ee65fa12dec630c30eee1873b57f84_340_0.png)

图 11-2: Logitech Squeezebox PhoneGap 应用

![](img/a2ee65fa12dec630c30eee1873b57f84_340_1.png)

| | PhoneGap |
|---|---|
| 开发者 | Nitobi |
| 首次发布 | 2011 年 7 月 1 日 |
| 预览版 | 1.4.1 / 2012 年 1 月 31 日 |
| 开发状态 | 活跃 |
| 使用语言 | JavaScript, HTML5 和 CSS3 |
| 操作系统 | 跨平台, webOS, Windows, Symbian, BlackBerry 和 Windows Phone 7 |
| 可用语言 | 英语 |
| 类型 | 移动开发 |
| 许可证 | 修改版 BSD 许可证或 MIT 许可证 [1] |
| 网站 | www.phonegap.com |

PhoneGap（也称为 Apache Cordova[2][3]）是由 Nitobi Software 开发的开源移动开发框架。[4] 它使软件程序员可以使用 JavaScript、HTML5 和 CSS3 为移动设备构建应用程序，而不是使用 Objective-C 等通常不太为人所知的语言。[5] 该

图 11-3: Wikipedia PhoneGap 应用

## 获取所需工具

尽管 PhoneGap 应用程序是使用 HTML、CSS 和 JavaScript 创建的，但您仍然需要为要开发的平台安装原生环境和 SDK。如果您希望 PhoneGap 应用在 iOS 上运行，则需要一台 Mac 并设置好 Xcode 环境。

PhoneGap 为每个平台提供了出色的“入门”页面。界面中提供的文档将是您开始使用 PhoneGap 所需的一切。图 11-4 所示的界面使您在需要时可以轻松找到资源。要开始使用 PhoneGap，请在 http://phonegap.com/download 下载 PhoneGap SDK。

![](img/a2ee65fa12dec630c30eee1873b57f84_341_0.png)

图 11-4: iOS 的 PhoneGap 起始页

### 为 iOS 安装 PhoneGap

要为 iOS 平台开发 PhoneGap 应用，必须安装 Xcode 和 iOS SDK。第 7 章详细讨论了安装 Xcode 和 iOS 的过程。

#### 安装 PhoneGap 模板

下载并解压 PhoneGap 后，导航到解压目录中的 iOS 目录，并运行图 11-5 所示的 PhoneGap .pkg 安装程序。

![](img/a2ee65fa12dec630c30eee1873b57f84_342_0.png)

图 11-5: PhoneGap iOS 安装包

#### 创建您的第一个 iOS PhoneGap 项目

安装 PhoneGap 模板后，启动 Xcode，从 iOS 部分选择 Application，然后选择 PhoneGap-based Application，如图 11-6 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_342_1.png)

图 11-6: 创建 PhoneGap 应用程序

如图 11-7 所示填写项目模板：

- 产品名称：您的应用程序名称。
- 公司标识符：这需要是唯一的。一旦您分发了应用程序，就无法更改此标识符，因为这会破坏您升级应用程序的能力。

![](img/a2ee65fa12dec630c30eee1873b57f84_343_0.png)

图 11-7: 为您的 PhoneGap 项目选择名称

接下来，运行项目。单击 Xcode 右上角的运行按钮。这会生成 www 资源目录，但有时 www 目录不会自动创建。如果您的应用程序抛出错误，请在 Finder 中打开项目文件夹，并将 www 文件夹拖动到目标应用程序项目中。

请确保为任何添加的目录选择创建文件夹引用。完成此操作后，再次运行您的应用程序，它将显示应用程序的测试页。

### 为 Android 安装 PhoneGap

要为 Android 平台开发 PhoneGap 应用，必须安装 Eclipse 和 Android SDK。第 6 章详细讨论了安装 Eclipse 和 Android 的过程。

#### 创建您的第一个 Android PhoneGap 项目

在第 6 章中，您学习了如何创建 Android 应用程序。PhoneGap 是 Android 应用的扩展。在打开 Eclipse 的情况下，从新建项目向导中选择 Create Android Application，如图 11-8 所示。

创建应用程序后，必须从 PhoneGap 包中将一些资源复制到您的应用程序中。在项目根目录中，创建两个名为 libs 和 assets/www 的新目录。

创建目录后，复制以下文件：

- 将之前下载的 PhoneGap zip 文件中的 phonegap.js 复制到 assets/www。
- 将之前下载的 PhoneGap 中的 phonegap.jar 复制到 /libs。
- 将之前下载的 PhoneGap 中的 xml 文件夹复制到 /res。

目录结构应类似于图 11-9。

![](img/a2ee65fa12dec630c30eee1873b57f84_344_0.png)

图 11-8: 创建新的 Android 项目

![](img/a2ee65fa12dec630c30eee1873b57f84_344_1.png)

图 11-9: 添加资源后的默认应用程序

为了使 PhoneGap 框架正确构建，您现在需要进行一些代码更改：

- 不要将您的类从 Android Activity 类扩展，而是将您的类更改为从 PhoneGap DroidGap 扩展。
- 将 setContentView() 行替换为 super.loadUrl("file:///android_asset/www/index.html");。
- 添加 import com.phonegap.*;。

这仍然可能导致错误。您需要将 phonegap.jar 文件添加到构建路径中。在 libs 目录中右键单击 phonegap.jar 并选择构建路径。然后删除 import android.app.Activity;。

Android PhoneGap 应用程序应类似于图 11-10。

![](img/a2ee65fa12dec630c30eee1873b57f84_345_0.png)

图 11-10: PhoneGap 代码更改后的应用程序

右键单击 AndroidManifest.xml，选择打开方式 > 文本编辑器，并添加以下 Android 权限：

```
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.VIBRATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_LOCATION_EXTRA_COMMANDS" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECEIVE_SMS" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.READ_CONTACTS" />
<uses-permission android:name="android.permission.WRITE_CONTACTS" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
<uses-permission android:name="android.permission.BROADCAST_STICKY" />
```

您添加所有这些权限，以便您的应用程序可以使用 PhoneGap 在 Android 中支持的所有功能。通常，您只会在创建应用程序时添加所需的权限，但 PhoneGap 希望将配置限制在项目开始时，而不是在开发过程中逐步添加。

此过程的最后一步是在 assets/www 文件夹中添加一个带有以下内容的 index.html 文件：

```
<!DOCTYPE HTML>
<html>
<head>
<title>PhoneGap</title>
<script type="text/javascript" charset="utf-8" src="phonegap-1.4.1.js"></script>
</head>
<body>
<h1>Hello World!</h1>
</body>
</html>
```

### 为 Windows Phone 7 安装 PhoneGap

要为 Windows Phone 7 开发 PhoneGap 应用，必须安装 Visual Studio 和 Windows Phone SDK。第 8 章详细讨论了安装 Visual Studio 和 Windows Phone SDK 的过程。

安装 Windows Phone SDK 后，导航到 Windows Phone 目录，并将 PhoneGapStarter.zip 文件复制到位于 C:\Users\username\Documents\Visual Studio 2010\Templates\ProjectTemplates\Silverlight for Windows Phone 的模板文件夹中，如图 11-11 所示。

打开 Visual Studio 并创建一个新的 PhoneGapStarter 项目，如图 11-12 所示。

