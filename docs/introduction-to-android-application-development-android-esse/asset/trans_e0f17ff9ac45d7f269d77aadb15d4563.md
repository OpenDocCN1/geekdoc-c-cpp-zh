

即使您公司中有人代您同意了许可协议，作为开发者的您，了解以下几点也很重要：

- 授予的权利：Google（作为 Android 的版权所有者）向您授予一项有限的、全球性的、免版税的、不可转让的、非独占的许可，仅用于使用 SDK 为 Android 平台开发应用程序。Google（及第三方贡献者）正在向您授予该许可，但他们仍保留材料的所有版权和知识产权。使用 Android SDK 不授予您使用任何 Google 品牌、徽标或商号的权限。您不得删除其中的任何版权声明。您的应用程序与之交互的第三方应用程序（其他 Android 应用）受单独条款约束，不在本协议范围内。

- SDK 使用：您只能开发 Android 应用程序。您不得从 SDK 制作衍生作品，也不得在任何设备上分发 SDK，或将 SDK 的部分内容与其他软件一起分发。

- SDK 更改和向后兼容性：Google 可以随时更改 Android SDK，无需通知，也不考虑向后兼容性。尽管 Android API 更改曾是 SDK 预发布版本的主要问题，但最近的版本相当稳定。话虽如此，每次 SDK 更新都倾向于影响现场少量现有应用程序，因此需要进行更新。

- Android 应用程序开发者权利：您保留使用 SDK 开发的任何 Android 软件的所有权利，包括知识产权。您也对自己的工作承担全部责任。

- Android 应用程序隐私要求：您同意您的应用程序将保护其用户的隐私和合法权利。如果您的应用程序使用或访问用户的个人和私密信息（用户名、密码等），您的应用程序必须提供充分的隐私通知，并安全存储该数据。请注意，隐私法律和法规可能因用户位置而异；作为开发者，您有责任妥善管理这些数据。

- Android 应用程序恶意软件要求：您对所开发的所有应用程序负责。您同意不编写破坏性应用程序或恶意软件。您对通过您的应用程序传输的所有数据负全部责任。

- 特定 Google API 的附加条款：使用 Google Maps Android API 受进一步服务条款约束。您必须在使用这些特定 API 之前同意这些附加条款，并始终包含提供的 Google Maps 版权通知。使用 Google API（Gmail、Blogger、Google Calendar、YouTube 等 Google 应用）仅限于访问用户在安装时明确授予权限的内容。

- 自担风险开发：使用 Android SDK 开发所导致的任何损害（无论是财务上的还是其他方面的）均由您自行负责，而非 Google。

## 阅读 Android SDK 文档

Android 文档以 HTML 格式在线提供，网址为 http://d.android.com/index.html。如果您想要文档的本地副本，需要使用 SDK Manager 下载它们。下载完成后，Android 文档的本地副本位于 Android 安装目录的 docs 子文件夹中（参见图 2.5）。

## 探索核心 Android 应用程序框架

Android SDK 平台包含在 android.jar 文件中。该文件由几个重要包组成，如表 2.1 所示。

核心 Android SDK 之外还提供若干可选的第三方 API。这些包必须从各自的网站单独安装，或在可用时从 Android SDK Manager 内安装。有些包来自 Google，而其他包则来自设备制造商和其他提供商。表 2.2 描述了一些最流行的第三方 API。

有关 Google Play 服务 API 的完整列表，请参见 https://developers.google.com/android/guides/setup。有关可能拥有 Android API 的所有 Google 产品的完整列表，请参见 https://developers.google.com/products/。

![](img/931f28a06e14c31e8292242490ebd567_75_0.png)

图 2.5 离线查看的 Android SDK 文档。

## 表 2.1 Android SDK 中的重要包

| 顶级包名称 | 描述 |
|---|---|
| android.* | Android 应用程序基础 |
| dalvik.* | Dalvik 虚拟机支持类 |
| java.* | 用于网络、安全、数学等方面的核心类和常用通用实用程序 |
| javax.* | 加密支持 |
| junit.* | 单元测试支持 |
| org.apache.http.* | HTTP 协议支持 |
| org.json | JavaScript 对象表示法 (JSON) 支持 |
| org.w3c.dom | 文档对象模型核心 (XML 和 HTML) 的 W3C Java 绑定 |
| org.xml.* | 用于 XML 的简单 XML API (SAX) 支持 |
| org.xmlpull.* | 高性能 XML 拉取解析 |

## 表 2.2 部分流行的第三方 Android API

| 可选 Android SDK | 描述 |
|---|---|
| Android 支持库包：各种 | 将最近 SDK 中可用的多个组件添加到 SDK 的旧版本中。例如，API 级别 11 中引入的各种加载器 API 和片段 API 可以使用此插件，以兼容形式回溯到 API 级别 4。 |
| Google 移动广告 SDK 包：com.google.android.gms.ads.* | 允许开发者插入 Google 移动广告以为其应用程序变现。此 SDK 要求同意附加服务条款并注册帐户。有关更多信息，请参见 https://developers.google.com/mobile-ads-sdk/。 |
| Google Analytics Android SDK 包：com.google.android.gms.analytics.* | 允许开发者收集和分析有关其 Android 应用程序如何与流行的 Google Analytics 服务一起使用的信息。此 SDK 要求同意附加服务条款并注册帐户。有关更多信息，请参见 https://developers.google.com/analytics/devguides/collection/android/v4/app/。 |
| Google Cloud Messaging for Android (GCM) 包：com.google.android.gms.gcm | 提供对服务的访问，开发者可通过该服务将数据从网络推送到安装在设备上的应用程序。此 SDK 要求同意附加服务条款并注册帐户。有关更多信息，请参见 https://developers.google.com/cloud-messaging/。 |
| Google 应用索引包：com.google.android.gms.appindexing | 此 SDK 帮助您为 Google 搜索中的应用程序索引做准备，以便用户可以找到您的应用程序。有关更多信息，请参见 https://developers.google.com/app-indexing/。 |
| Google 应用邀请包：com.google.android.gms.appinvite | 此 SDK 允许您集成应用邀请功能，以便您的用户可以使用短信和电子邮件邀请他们的 Google 联系人。有关更多信息，请参见 https://developers.google.com/app-invites/。 |
| Google Play 游戏服务包：com.google.android.gms.games | 为您的游戏提供成就、排行榜和多人游戏功能。此 SDK 要求同意附加服务条款并注册帐户。有关更多信息，请参见 https://developers.google.com/games/services/。 |
| Google Fit 包：com.google.android.gms.fitness | 允许用户在其应用程序中集成健身追踪功能。此 SDK 要求同意附加服务条款并注册帐户。有关更多信息，请参见 https://developers.google.com/fit/。 |
| 众多设备和制造商特定的插件和 SDK | 您将在 Android SDK 和 Android 虚拟设备 (AVD) 插件以及 SDK Manager 的可用包中找到许多第三方插件和制造商特定的 SDK。其他一些可以在第三方网站上找到。如果您针对特定设备或制造商提供的功能，或已知服务提供商提供的服务，请检查它们是否为 Android 平台提供可用的插件。 |

## 探索核心 Android 工具

Android SDK 提供了许多工具来设计、开发、调试和部署您的 Android 应用程序。目前，我们希望您专注于熟悉开始使用 Android 应用程序所需了解的核心工具。我们将在附录 D“掌握：Android SDK 工具”中更详细地讨论许多 Android 工具。

## Android Studio

您将在 IDE 中花费大部分开发时间。本书假设您使用 Android Studio，因为这是官方开发环境配置。Android Studio 无缝集成了许多最重要的 Android SDK 工具，并提供各种向导来创建、调试和部署 Android 应用程序。Android SDK 工具为 Android Studio 添加了有用功能。工具栏上提供了按钮，包括执行以下 Android 操作的按钮（参见图 2.6）：

- 启动 Android 虚拟设备管理器
- 启动 Android SDK 管理器
- 启动 Android 设备监视器

