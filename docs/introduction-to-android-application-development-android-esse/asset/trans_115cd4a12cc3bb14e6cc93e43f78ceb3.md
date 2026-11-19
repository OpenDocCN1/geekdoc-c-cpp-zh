

贯穿本书，我们将使用实际示例。但是，我们需要现在就某些话题向您提个“醒”，因为我们将在下一章开始涉及它们，届时将介绍为您的应用程序配置 Android 清单文件。

我们简要讨论过的一个应用程序组件是服务。Android Service（android.app.Service）可以被视为开发者创建的、没有自身用户界面的组件。Android Service 可以是两种事物之一，也可以两者皆是。它可用于执行可能超出单个 Activity 范围的耗时操作。此外，Service 可以充当客户端/服务器模型中的服务器，通过进程间通信（IPC）的远程调用提供功能。尽管常用于控制长时间运行的服务器操作，但处理内容可以是开发者想要的任何内容。Android 应用程序暴露的任何 Service 类都必须在 Android 清单文件中注册。

您可以出于不同目的使用服务。通常，当不需要用户输入时，您会使用 Service。以下是您可能希望实现或使用 Android Service 的一些情况：

- 天气、电子邮件或社交网络应用可能会实现一个服务，以定期检查网络上的更新。（注：轮询有其他实现方式，但这是服务的常见用途。）
- 游戏可能会创建一个服务，在用户实际需要之前下载并处理下一关卡的内容。
- 在线保持数据同步的照片或媒体应用可能会实现一个服务，在设备空闲时在后台打包并上传新内容。
- 视频编辑应用可能会将重型处理卸载到其服务上的队列中，以避免影响非必要任务的整体系统性能。
- 新闻应用可能会实现一个服务，在用户启动应用程序之前下载新闻故事来“预加载”内容，以提高性能和响应能力。

一个经验法则是：如果任务需要使用工作线程，如果它可能影响应用程序的响应能力和性能，并且对应用程序来说不是时间敏感的，请考虑实现一个 Service 来在主应用程序及任何单个 Activity 生命周期之外处理该任务。

> 提示
>
> 除了使用服务延迟某些任务之外，Android 5.0 Lollipop 引入了新的 JobScheduler API，它允许您在满足某些条件时安排 Service 执行。

## 接收和广播 Intent

Intent 还有一种用途。您可以通过调用 Context 类的 sendBroadcast() 方法向整个 Android 系统广播一个 Intent，允许任何感兴趣的应用程序（称为 BroadcastReceiver）接收该广播并对此采取行动。您的应用程序既可以发送 Intent 广播，也可以监听 Intent 广播。广播通常用于通知系统发生了某些有趣的事情。例如，一个常见的监听广播 Intent 是 ACTION_BATTERY_LOW，当电池电量低时会作为警告广播。如果您的应用程序有某种耗电量大的服务，或者在突然关机时可能会丢失数据，它可能希望监听此类广播并相应地采取行动。还有其他有趣的系统事件的广播事件，例如 SD 卡状态更改、应用程序安装或移除以及壁纸更改。您的应用程序也可以使用相同的广播机制共享信息。例如，电子邮件应用程序可能会在每封新电子邮件到达时广播一个 Intent，以便其他可能对这类事件感兴趣的应用程序（例如垃圾邮件过滤器或防病毒应用程序）可以对此做出反应。

## 摘要

我们力求在提供详尽参考和让您被典型 Android 应用程序开发中不需要知道的细节压垮之间取得平衡。我们专注于您需要知道的细节，以便继续开发 Android 应用程序并理解本书中提供的每个示例。

Activity 类是任何 Android 应用程序的核心构建块。每个 Activity 在应用程序中执行特定任务。每个 Activity 都负责通过一系列生命周期回调来管理其自身的资源和数据。同时，您可以使用 Fragment 类将 Activity 类拆分为功能组件。这样，多个 Activity 就可以显示屏幕上的类似组件，而无需在多个 Activity 类中重复代码。从一个 Activity 到下一个 Activity 的转换是通过 Intent 机制实现的。Intent 对象充当异步消息，由 Android 操作系统处理，并通过启动相应的 Activity 或 Service 来响应。您还可以使用 Intent 对象向任何感兴趣的监听应用程序广播系统范围的事件。

## 测验问题

- 1. Activity 类扩展了哪个类？
- 2. 本章讨论的检索应用程序 Context 的方法是什么？
- 3. 本章讨论的检索应用程序资源的方法是什么？
- 4. 本章讨论的访问应用程序首选项的方法是什么？
- 5. 本章讨论的检索应用程序资产的方法是什么？
- 6. Activity 堆栈的另一个名称是什么？
- 7. 本章讨论的保存 Activity 状态的方法是什么？
- 8. 本章讨论的广播 Intent 的方法是什么？

## 练习

- 1. 对于每个 Activity 回调方法，描述该方法在 Activity 生命周期中的总体目的。
- 2. 使用在线文档，确定负责 Fragment 生命周期的方法名称。
- 3. 使用在线文档，创建一个包含十个 Activity 操作 Intent 的列表，其中 Activity 是 Intent 操作的目标组件。
- 4. 使用在线文档，确定负责 Service 生命周期的方法名称。

## 参考资料和更多信息

- 关于应用程序 Context 类的 Android SDK 参考：http://d.android.com/reference/android/content/Context.html
- 关于 Activity 类的 Android SDK 参考：http://d.android.com/reference/android/app/Activity.html
- 关于 Fragment 类的 Android SDK 参考：http://d.android.com/reference/android/app/Fragment.html
- Android API 指南：“Fragments”：http://d.android.com/guide/components/fragments.html
- Android 工具：Support Library：http://d.android.com/tools/support-library/index.html
- Android API 指南：“Intents and Intent Filters”：http://d.android.com/guide/components/intents-filters.html
- 关于 JobScheduler 类的 Android SDK 参考：http://d.android.com/reference/android/app/job/JobScheduler.html

## 定义清单

Android 项目使用一个名为 Android 清单文件的特殊配置文件来确定应用程序设置，例如应用程序名称和版本，以及应用程序运行所需的权限和其包含的应用程序组件。在本章中，您将详细探索 Android 清单文件，并了解应用程序如何使用它来定义和描述应用程序行为。

## 使用 Android 清单文件配置 Android 应用程序

Android 应用程序清单文件是一个特别构建的 XML 文件，必须随每个 Android 应用程序一起提供。该文件包含有关应用程序身份的重要信息。在这里，您定义应用程序的名称和版本信息，以及应用程序依赖的应用程序组件、应用程序运行所需的权限和其他应用程序配置信息。

Android 清单文件名为 AndroidManifest.xml。查找此文件的最简单方法是将 Android Studio 中的“1: Project”选项卡设为活动工具窗口，然后从下拉列表中选择“Android”选项卡（参见图 5.1 左侧），以便将 app 文件夹显示为导航项目结构的根目录。您应该在 app 文件夹内看到一个 manifests 文件夹，其中包含 AndroidManifest.xml 文件（参见图 5.1，右侧）。

此文件中的信息由 Android 系统用于：

- 安装和升级应用程序包
- 向用户显示应用程序详细信息，例如应用程序名称、描述和图标
- 指定应用程序系统要求，包括支持哪些 Android SDK、需要哪些设备配置（例如，D-pad 导航）以及应用程序依赖哪些平台功能（例如，多点触控功能）
- 为应用商店筛选目的指定应用程序所需的功能
- 注册应用程序 Activity 及其启动时间

