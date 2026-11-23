

RIM 正在创新并改变开发的进行方式，这再次让开发者感到极其沮丧。可以理解的是，BlackBerry 正试图界定其在当今移动世界中的地位。鉴于 BlackBerry 的市场份额正以惊人的速度流失，在确保开发 BlackBerry 应用是最佳商业决策之前，切勿直接投入开发。面向州政府或教育领域的应用可能非常适合 BlackBerry。与所有平台一样，不要仅仅因为其他人都在开发就为该平台开发。

下一章将讨论使用 Appcelerator Titanium 平台开发跨平台移动应用，这是将要讨论的第一个非原生平台。

## 10 开始使用 Appcelerator Titanium

前几章讨论了使用各公司提供的工具进行原生移动应用开发的方方面面。本章介绍用于开发移动应用的第三方框架。

Appcelerator Titanium 于 2008 年 12 月发布，自发布以来功能不断增长。从其 Titanium Developer 产品开始，Appcelerator 提供了一个单点界面来运行应用程序。它直接与您的模拟器集成（需要一些配置），并允许用户将应用发布到各自的应用商店，对构建进行签名并创建可分发的包。随着原生 iOS SDK 添加新功能，Titanium 发布了新的主版本，每个次要版本都包含错误修复和代码，以实现 Android 和 iOS 之间的功能对等。

从 1.7 版本开始，Appcelerator 将 Titanium Studio 产品作为其主要开发环境捆绑提供。您不再需要外部文本编辑器来创建应用程序。Titanium Studio（Appcelerator 收购的 Aptana 产品的封装）是一个功能齐全的 IDE，提供一个统一的位置来处理开发环境的所有步骤，并补充了以前版本缺少的内容；即丰富的调试解决方案。

Titanium 提供四个版本。Community 版本免费，提供对基本 API 的访问权限，并提供对支持社区和基本培训视频的访问权限。Indie 版本收费，可访问高级 API（插件和第三方服务）。Professional 版本按月收费，包含前两个版本的所有内容，此外还提供高级支持。最后，Enterprise 版本适用于拥有三名以上开发人员的团队，提供课堂培训以及其他版本的所有功能。Enterprise 定价要求您直接联系 Appcelerator，并基于您的开发团队规模。定价信息可在 http://www.appcelerator.com/plans-pricing 上找到。

### 为何使用 Titanium？

Titanium 的主要开发语言是 HTML、CSS 和 JavaScript。编译过程会生成 iOS 和 Android 源代码，以及各平台对应的可分发二进制文件。这个单一 API 非常全面。通过利用 Titanium 框架，您可以获得一种创建所有 UI 的统一方式，对原生代码库透明。创建 Ti.UI.Button 在 iOS 上会生成 UI.Button，在 Android 上编译后会生成 android.widget.Button。并非所有 UI 元素都相同；Appcelerator 已尝试创建简单的命名空间添加，以解释在两个平台上均未实现的原生、特定于框架的元素。

框架中为 iOS 和 Android 提供的所有基础功能均可在 Appcelerator 的 Kitchen Sink GitHub 项目中找到：https://github.com/appcelerator

至于额外功能，既有免费选项也有付费选项。Appcelerator 提供 Open Mobile Marketplace（https://marketplace.appcelerator.com/），这是一组您可以直接放入应用程序的插件集合。

Appcelerator 还提供 (Plus) 模块，用于访问 Commerce（PayPal、StoreKit iOS）、In-App Billing [Android]、Communications [Bump、SMS、Urban Airship]、Advertising [AdMob、DoubleClick]、Media [Brightcove] 和 Analytics 的 API。

Urban Airship、AdMob、DoubleClick 和 Brightcove 是第三方服务，这些高级插件需要与各自的网站签订服务协议，才能在 Titanium 中使用它们。

该框架的另一个好处是，它还镜像了 Appcelerator Titanium Desktop 产品，可使用非常相似的 API 为台式机（Mac、Windows 和 Linux）创建应用程序。

### Titanium 是否支持 BlackBerry？

使用 Titanium 最有说服力的原因之一是它支持的平台数量。我们之前曾表示，“一次编写，部署到多个平台”并非现实。Appcelerator 过去两年多来一直表示 BlackBerry 支持即将推出；它于 2010 年 7 月推出了封闭测试版，用于使用 Appcelerator 框架开发 BlackBerry 应用，但尚未合并到其发布版本中。

不要对这个版本抱太大希望。BlackBerry OS 之间的差异很大，创建在它们之间工作相同的界面将是一项非常庞大的工作。

### 谁在使用 Titanium？

Appcelerator 通过 IDE 中包含的登录来跟踪其用户群。在 Titanium Studio 中创建项目时，您的登录名会与项目的 App Id 注册，因此 Appcelerator 了解您正在开发多少个应用。据我们所知，它不会对您的代码进行画像分析。Appcelerator 确实会联系其开发者网络会议、培训研讨会和其他活动的成员。Appcelerator 会确保在发布新功能和新版本时通知所有开发者。

每个季度，Appcelerator 与 IDC（一家 IT 市场分析和研究公司）一起，根据开发者调查收集的信息发布移动开发者分析报告。图 10-1 是这些报告中包含的数据类型示例。

Appcelerator/IDC 的最近一次调查侧重于云技术及其对移动开发的影响。大约有 2,000 名开发者参与 Appcelerator 的开发者网络，许多人是其 Titans 计划的一部分。Titans 是使用 Titanium 并表示有兴趣帮助发展该品牌的开发者。该计划免费注册，但要求您在社区中保持活跃以维持会员资格。

![](img/a2ee65fa12dec630c30eee1873b57f84_314_0.png)

图 10-1：Appcelerator 指标

Appcelerator 还提供了使用 Titanium 开发的应用程序及其使用其产品的组织展示。以下部分将介绍受到关注的公司。

### NBC

NBC Universal 目前为其 NBC iPad 应用程序使用 Titanium：用户可以根据当前位置查看节目时间表，查看即将播出和过去剧集的片段，并可以观看当前发布的几部节目的完整剧集。视频不是下载的，而是流式传输到 iPad。界面具有独特的外观和感觉，同时保持与 NBC 网站品牌的一致性。图 10-2 显示了 iTunes App Store 中的 NBC 应用。拥有超过 9,000 个评分，用户群并不小。

![](img/a2ee65fa12dec630c30eee1873b57f84_314_1.png)

图 10-2：iTunes 商店中的 NBC Universal 应用

### GetGlue

GetGlue 将社交网络与媒体相结合，是一个围绕众筹签到游戏构建的推荐引擎。用户从预设类别中选择，搜索主题，并签到该主题以根据自己的喜好进行评分；用户还可以浏览其他人对该主题的评论。输入几个喜好和厌恶后，系统会根据与其他用户数据的相关性提供推荐。通过向关注某个事件、媒体发布或热门话题的人提供签到奖励，GetGlue 激励信息收集以提供这些推荐。GetGlue 为 iPhone、iPad、Android、BlackBerry 和 Mobile Web 提供特定于平台的界面。GetGlue 最近达到了一百万用户的里程碑，其中大部分流量来自其移动应用程序。图 10-3 显示了 iTunes App Store 中的 GetGlue iPhone 版本。

![](img/a2ee65fa12dec630c30eee1873b57f84_315_0.png)

图 10-3：iTunes App Store 中的 GetGlue 应用（iPhone 版本）

这两个应用程序表明，规模不同、市场不同的两家公司可以利用 Titanium 中的工具为其特定情况开发应用程序。下一节将讨论您需要做什么才能获得开始使用 Titanium 进行开发所需的工具。

