
移动设备形状和尺寸各异，在全球范围内使用。在本章中，你将学习如何外部化资源，以确保你的应用程序在不同硬件（特别是不同的屏幕分辨率和像素密度）、不同国家/地区上无缝运行，并支持多种语言。

接下来，你将考察 Application 类，并学习如何扩展它以提供存储应用程序状态值的位置。

可以说，Activity 类是 Android 构建块中最重要的一个，它构成了所有用户界面屏幕的基础。你将学习如何创建新的 Activity，并了解它们的生命周期以及它们如何影响应用程序的生命周期。

最后，你将了解一些 Activity 子类，它们简化了常见用户界面组件（如地图和列表）的资源管理。

## 什么是 Android 应用程序？

Android 应用程序由松散耦合的组件组成，由应用程序清单将其绑定在一起，清单描述了每个组件及其交互方式，以及包括硬件和平台要求在内的应用程序元数据。

以下六个组件为你的应用程序提供了构建块：

- **活动（Activity）** 你的应用程序的表现层。你的应用程序中的每个屏幕都将是 Activity 类的扩展。Activity 使用 Views 来形成图形用户界面，以显示信息并响应用户操作。就桌面开发而言，Activity 相当于窗体。你将在本章后面了解更多关于 Activity 的信息。

- **服务（Service）** 你的应用程序的不可见工作线程。Service 组件在后台运行，更新你的数据源和可见的 Activity，并触发 Notification。它们用于执行常规处理，即使你的应用程序的 Activity 不活跃或不可见，这些处理也需要继续。你将在第 9 章学习如何创建 Service。

- **内容提供程序（Content Provider）** 可共享的数据存储。Content Provider 用于管理和共享应用程序数据库。它们是跨应用程序边界共享数据的首选方式。这意味着你可以配置自己的 Content Provider 以允许其他应用程序访问，并使用其他应用程序公开的 Content Provider 来访问其存储的数据。Android 设备包含几个原生 Content Provider，它们公开有用的数据库，如媒体存储和联系人详细信息。你将在第 7 章学习如何创建和使用 Content Provider。

- **意图（Intent）** 应用程序间消息传递框架。使用 Intent，你可以向整个系统或目标 Activity 或 Service 广播消息，声明你希望执行某个操作的意图。然后系统将确定适当执行任何操作的目标。

- **广播接收器（Broadcast Receiver）** Intent 广播消费者。如果你创建并注册 Broadcast Receiver，你的应用程序可以监听与特定过滤条件匹配的广播 Intent。Broadcast Receiver 将自动启动你的应用程序以响应传入的 Intent，因此非常适合创建事件驱动的应用程序。

- Widgets 可添加到主屏幕的可视应用程序组件。作为 Broadcast Receiver 的一种特殊变体，widget 让你创建动态、交互式的应用程序组件，供用户嵌入到其主屏幕中。你将在第 10 章学习如何创建自己的 widget。

- Notifications 用户通知框架。Notification 允许你向用户发出信号，而无需抢占焦点或中断其当前的 Activity。它们是在 Service 或 Broadcast Receiver 内部获取用户注意力的首选技术。例如，当设备收到短信或来电时，它会通过闪烁灯光、发出声音、显示图标或显示消息来提醒你。你可以使用 Notification 从自己的应用程序触发这些相同的事件，如第 9 章所示。

通过解耦应用程序组件之间的依赖关系，你可以与其他应用程序（包括你自己的应用程序和第三方应用程序）共享和交换单个组件，例如 Content Provider、Service，甚至 Activity。

## 介绍应用程序清单

每个 Android 项目都包含一个清单文件 AndroidManifest.xml，存储在项目层次结构的根目录中。清单允许你定义应用程序、其组件及其要求的结构和元数据。

它为构成你的应用程序的每个组件（Activity、Service、Content Provider 和 Broadcast Receiver）包含节点，并使用 Intent Filter 和 Permission 确定它们如何相互交互以及与其他应用程序交互。

清单还提供属性来指定应用程序元数据（如其图标或主题），其他顶级节点可用于安全设置、单元测试以及定义硬件和平台支持要求，如下文所述。

清单由一个根 `<manifest>` 标记组成，其 `package` 属性设置为项目的包名。它通常包含一个 `xmlns:android` 属性，用于提供文件中使用的几个系统属性。

使用 `versionCode` 属性将当前应用程序版本定义为整数。此值在内部用于比较应用程序版本。使用 `versionName` 属性指定向用户显示的公共版本号。

以下 XML 代码片段显示了典型的 manifest 节点：

```
<manifest xmlns:android=http://schemas.android.com/apk/res/android
    package="com.my_domain.my_app"
    android:versionCode="1"
    android:versionName="0.9 Beta">
    [ ... manifest nodes ... ]
</manifest>
```

`<manifest>` 标记包含定义应用程序组件、安全设置、测试类以及构成你的应用程序的要求的节点。以下列表总结了可用的 `<manifest>` 节点标记，并附有演示每个标记用法的 XML 代码片段：

- uses-sdk 此节点允许你定义设备上必须可用的最低、最高和目标 SDK 版本，以便你的应用程序能够正常运行。通过组合 minSdkVersion、maxSdkVersion 和 targetSdkVersion 属性，你可以根据已安装平台支持的 SDK 版本限制应用程序可以运行的设备。

最低 SDK 版本指定了包含你在应用程序中使用的 API 的最低 SDK 版本。如果你未指定最低版本，系统将假设一个版本，如果你的应用程序尝试访问主机设备上不可用的 API，则会崩溃。

最高 SDK 版本允许你定义愿意支持的上限。你的应用程序将不会在运行更高平台版本的设备的市场中显示。除非你知道你的应用程序肯定无法在较新的平台版本上运行，否则不设置最高 SDK 值是良好的做法。

目标 SDK 版本属性允许你指定用于开发和测试的平台。设置目标 SDK 版本会告诉系统，无需应用任何前向或向后兼容性更改来支持该特定版本。

```
<uses-sdk android:minSdkVersion="4"
android:targetSdkVersion="5" />
```

> 支持的 SDK 版本不等同于平台版本，也无法从中推导。例如，Android 平台版本 2.0 支持 SDK 版本 5。要查找每个平台的正确 SDK 版本，请使用 http://developer.android.com/guide/appendix/api-levels.html 上的表格。

- uses-configuration 使用 uses-configuration 节点来指定你的应用程序支持的每种输入机制组合。你可以指定包含以下任意组合的输入设备：

- reqFiveWayNav 如果你需要一个能够上下左右导航并点击当前选定项的输入设备，请为此属性指定 true。这包括轨迹球和 D-pad。

- reqHardKeyboard 如果你的应用程序需要硬件键盘，请指定 true。

- reqKeyboardType 允许你将键盘类型指定为 nokeys、qwerty、twelvekey 或 undefined 之一。

- reqNavigation 将属性值指定为 nonav、dpad、trackball、wheel 或 undefined 之一，作为必需的导航设备。
