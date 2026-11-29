# iOS 核心开发者秘籍（第 5 版）（开发者文库）：程序员核心配方（开发者文库）






### Erica Sadun

我怀着爱意将本书献给我的丈夫 Alberto，多年来他忍受了太多的设备和太多的 SDK，而最终依然善良且耐心。

### Rich Wardwell

我将本书献给我的妻子 Julie，在这段努力期间她不得不承担单亲家长的角色；也献给我的孩子 Davis 和 Arne，尽管我无数次拒绝，他们仍不停地要求我和他们一起玩。

## 前言

欢迎来到全新的《iOS 核心开发者烹饪书》！

随着 iOS 7 的推出，Apple 对其移动操作系统进行了自问世以来最重大的变革。这本烹饪书将帮助你开始为最新且令人兴奋的版本进行开发。本修订版介绍了在最新的世界范围开发者大会（WWDC）上宣布的所有新特性和视觉范式，并向你展示如何将它们整合到你的应用程序中。

对于这一版，出版团队已将烹饪书材料拆分为易于管理的印刷卷。本书，《iOS 核心开发者烹饪书》，提供了日常开发核心部分的解决方案。它涵盖了使用标准 API 和界面元素创建 iOS 应用程序所需的所有类。它提供了你需要用于处理图形、触摸和视图以创建移动应用程序的食谱。

此外还有《iOS 开发学习：iOS 编程基础知识实战指南》，它涵盖了原本构成烹饪书前几章的大部分教程材料。在那里，你可以找到从头开始学习 iOS 7 开发所需的所有基础操作指南。从 Objective-C 到 Xcode，从调试到部署，《iOS 开发学习》教你如何使用 Apple 的开发工具套件入门。

与过去一样，你可以在 GitHub 上找到示例代码。本烹饪书代码库位于 https://github.com/erica/iOS-7-Cookbook，所有内容均已在 2013 年 WWDC 之后针对 iOS 7 进行了更新。

如果你有建议、bug 修复、更正或其他你想为未来版本做出贡献的内容，请通过 erica@ericasadun.com 或 rich@lifelessrich.org 与我们联系。我们提前感谢大家。我们珍视所有的反馈，这些反馈有助于使这本书变得更好、更强大。

——Erica Sadun 和 Rich Wardwell，2014 年 1 月

## 你需要什么

不言而喻，如果你计划构建 iOS 应用程序，你至少需要一台 iOS 设备来测试你的应用程序，最好是一台新款 iPhone 或 iPad。以下列表涵盖了开始开发所需的基本内容：

- Apple 的 iOS SDK——你可以从 Apple 的 iOS 开发中心（http://developer.apple.com/ios）下载最新版本的 iOS SDK。如果你计划通过 App Store 销售应用程序，你需要成为付费 iOS 开发者。这对个人开发者来说是每年 99 美元，对企业（即公司）开发者来说是每年 299 美元。注册的开发者将获得证书，允许他们“签名”并下载其应用程序到他们的 iPhone/iPod touch 或 iPad 上进行测试和调试，并提前访问 iOS 的预发布版本。免费计划开发者可以在基于 Mac 的模拟器上测试他们的软件，但不能部署到设备或提交到 App Store。

- 一台运行 Mac OS X Mountain Lion（v 10.8）或最好是 Mac OS X Mavericks（v 10.9）的现代 Mac——你需要大量的磁盘空间用于开发，并且你的 Mac 应该尽可能多配备 RAM。

- 一台 iOS 设备——虽然 iOS SDK 包含用于测试应用程序的模拟器，但你确实需要拥有 iOS 硬件才能为该平台开发。你可以将设备连接到计算机并安装你构建的软件。为了实际的 App Store 部署，手头拥有几台设备很有帮助，这些设备代表了不同的硬件和固件代际，这样你就可以在目标受众将使用的相同平台上进行测试。

- 互联网连接——此连接使你能通过实时 Wi-Fi 连接以及蜂窝数据服务来测试你的程序。

- 熟悉 Objective-C——要为 iPhone 编程，你需要知道 Objective-C 2.0。该语言基于带面向对象扩展的 ANSI C，这意味着你也需要知道一点 C。如果你曾用 Java 或 C++ 编程并熟悉 C，你应该能够过渡到 Objective-C。

## 你的 Mac/iOS 开发路线图

一本书不可能满足所有人的所有需求。如果我们将你需要知道的一切都塞进这本书，你就无法拿起它了。（就目前而言，这本书提供了极佳的上身锻炼工具。如果你在搬动它时拉伤了自己，请不要起诉。）确实，要为 Mac 和 iOS 平台开发，你需要知道很多知识。如果你刚开始并且没有任何编程经验，你的首要行动应该是修读一门大学水平的 C 语言课程。虽然字母表可能以字母 A 开头，但大多数编程语言的根源，以及你作为开发者的路径，是 C。




一旦你了解了 C 语言并知道如何使用编译器（这些你会在那门基础 C 语言课程中学到），剩下的内容应该就会很容易。接下来，你会直接转向 Objective-C，学习如何使用它进行编程，并同时学习 Cocoa 框架。图 P-1 中的流程图展示了培生教育提供的重点图书，这些图书可以帮助你获得成为熟练 iOS 开发者所需的培训。

## 你了解 C 吗？

## 你了解 Objective-C 吗？

## 熟悉 Cocoa 和 Xcode 吗？

![](img/7fb1770b24e24978c260ab0c4aeba5d4_16_0.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_16_1.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_16_2.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_16_3.png)

一旦你掌握了 C 语言，就有多种选择来学习如何使用 Objective-C 编程。如果你想深入了解这门语言，可以阅读 Apple 自己的文档，或者选择以下这些 Objective-C 图书之一：

- * Objective-C 编程：Big Nerd Ranch 指南（第 2 版），Aaron Hillegass 和 Mikey Ward 著（Big Nerd Ranch，2013）
- * 学习 Objective-C 2.0：Mac 和 iOS 开发者的 Objective-C 实战指南（第 2 版），Robert Clair 著（Addison-Wesley，2012）
- * Objective-C 2.0 编程（第 6 版），Stephen Kochan 著（Addison-Wesley，2012）

掌握了这门语言之后，接下来就要攻克 Cocoa（Mac）或 Cocoa Touch（iOS）以及开发者工具，也就是 Xcode。为此，你有几种不同的选择。同样，你可以参考 Apple 关于 Cocoa、Cocoa Touch 和 Xcode 的官方文档（Apple Developer：developer.apple.com），或者如果你更喜欢读书，可以向最优秀的人学习。Aaron Hillegass 是位于亚特兰大的 Big Nerd Ranch（www.bignerdranch.com）的创始人，也是《iOS 编程：Big Nerd Ranch 指南（第 2 版）》的合著者，以及《Mac OS X Cocoa 编程（第 4 版）》的作者。Aaron 的书在 Mac 开发者圈子里备受推崇，也是你在 cocoa-dev 邮件列表上看到的最受推荐的书。

> **注意**
> 
> 市场上还有许多其他出版商出版的书籍，包括畅销书《iOS 6 开发入门》（Dave Mark、Jack Nutting、Jeff LaMarche 和 Fredrik Olsson 著，Apress，2011）。如果你完全是编程新手，还有一本值得一读的书是《Mac 编程入门》（Tim Isted 著，Pragmatic Programmers，2011）。不要把自己局限在一本书或一个出版商上。正如你可以通过与不同的开发者交流学到很多东西一样，你也会从市场上的其他书籍中学到大量技巧和窍门。

要真正掌握 Mac 或 iOS 开发，你需要参考多种来源：图书、博客、邮件列表、Apple 自己的文档，以及最重要的会议。如果你有机会参加 WWDC，就会明白我们在说什么。如果你是一名认真的开发者，那么花在会议上与其他开发者交流的时间——在 WWDC 上则是与 Apple 工程师交流——绝对物有所值。

## 本书的组织结构

本书为新手 iOS 开发者最常遇到的问题提供了单任务示例：布局界面元素、响应用户、访问本地数据源以及连接互联网。每一章都将相关任务归在一起，让你可以直接跳转到你要找的解决方案，而无需先判断哪个类或框架最适合该问题。

《核心 iOS 开发者食谱》为你提供“复制粘贴的便利”，这意味着你可以自由地将本书中的示例源代码复用到自己的应用程序中，然后调整代码以满足每个应用的需求。

以下是本书各章的内容概览：

- 第 1 章，“手势与触摸”——在 iOS 上，触摸是用户向应用传达意图的最重要方式。触摸不仅限于按钮点击和键盘交互。本章介绍直接操纵界面、多点触控（Multi-Touch）以及更多内容。你将看到如何创建用户可以在屏幕上拖动的视图，并了解如何区分和解释手势，以及如何创建自定义手势识别器。
- 第 2 章，“构建和使用控件”——让你的控件更上一层楼。本章介绍你需要了解的有关控件工作原理的所有内容。你将发现如何以多种方式构建和自定义控件。从常见到冷门，本章介绍了一系列你可以在程序中复用的控件示例。
- 第 3 章，“向用户发出提醒”——iOS 提供了许多向用户发出提示的方式，从弹出对话框和进度条到本地通知、弹出框和音频提示音。本章展示如何将这些提示构建到你的应用程序中，并扩展你的用户提醒方式。它介绍了使用这些类的标准方法，并提供了使用基于块的 API 轻松处理提醒交互的解决方案。
- 第 4 章，“组装视图和动画”——UIView 类及其子类填充了 iOS 设备屏幕。本章从基础开始介绍视图。本章深入讲解视图示例，探索检索、动画化和操作视图对象的方法。你将学习如何构建、检查和分解视图层次结构，并理解视图如何协同工作。你将发现几何在创建视图并将其放入界面中的作用，并了解如何为视图添加动画，使其在屏幕上移动和变换。
- 第 5 章，“视图约束”——Auto Layout 彻底改变了 iOS 中的视图布局。Apple 的布局功能让你的生活更轻松，让你的界面更一致。当你在同一设备系列中不同屏幕尺寸的设备上工作，或处理动态界面、旋转或本地化时，这一点尤其重要。本章介绍代码级别的约束开发。你将发现如何在屏幕对象之间创建关系，并指定 iOS 自动排列视图的方式。最终得到的是一组能够适应屏幕几何形状的稳健规则。
- 第 6 章，“文本输入”——本章介绍支持广泛解决方案的文本示例。你将了解如何控制键盘、让屏幕元素“具备文本感知”、扫描文本、格式化文本等等。从文本字段和文本视图到 iOS 的内联拼写检查器，本章介绍你在应用中处理 iOS 文本所需了解的一切。
- 第 7 章，“使用视图控制器”——在本章中，你将发现各种视图控制器类，它们可以让你扩展和排列用户交互的虚拟空间。你将通过操作指南示例学习，内容涵盖页面视图控制器、分栏视图控制器、导航控制器等。
- 第 8 章，“常用控制器”——iOS SDK 提供了大量系统提供的控制器，你可以将它们用于日常开发任务。本章介绍其中一些最常用的控制器。你将了解如何从照片图库中选择图片、拍摄照片以及录制和编辑视频。你将发现如何允许用户撰写电子邮件和短信，以及如何将更新发布到 Twitter 和 Facebook 等社交媒体。
- 第 9 章，“创建和管理表格视图”——表格提供了一种滚动交互方式，在较小设备上表现出色，在较大平板电脑上也是关键角色。许多 iOS 应用以表格为中心，因为它们具有简单自然的组织特性。本章介绍表格，解释表格的工作原理、作为开发者你可以使用哪些类型的表格，以及如何在自己的应用中利用表格功能。
- 第 10 章，“集合视图”——集合视图使用许多与表格相同的概念，但提供更加强大的功能和更高的灵活性。本章将带你了解入门所需的所有基础知识。请准备阅读有关创建横向滚动列表、网格、圆形等独特布局以及更多内容。你将学习如何通过布局规范集成视觉效果，以及在滚动后将项目吸附到位，还将发现如何利用内置动画支持来创建尽可能有效的交互。
- 第 11 章，“文档和数据共享”——在 iOS 中，应用可以使用若干系统提供的功能来共享信息和数据，并在应用之间转移控制权。本章介绍如何在应用之间集成文档和数据共享。你将看到如何将这些功能添加到你的应用中，并巧妙地使用它们，让你的应用成为 iOS 生态系统中协作良好的成员。
- 第 12 章，“Core Data 初探”——Core Data 提供了可托管数据存储，可以从你的应用中进行查询和更新。它提供了一个基于 Cocoa Touch 的对象接口，将关系数据管理从 SQL 查询中带出来，带入 iOS 开发的 Objective-C 世界。本章介绍 Core Data。它提供了恰好足够的示例，让你初步了解该技术，为进一步学习 Core Data 提供一个起点。你将学习如何设计托管数据库存储、添加和删除数据，以及如何从代码中查询数据并将其集成到 UIKit 表格视图和集合视图中。
- 第 13 章，“网络基础”——在联网设备上，iOS 特别适合订阅基于 Web 的服务。Apple 为该平台提供了各种网络计算服务及其支持技术的坚实基础。本章概述常见的网络计算技术，并提供简化日常任务的示例。本章介绍 iOS 7 中新的 HTTP 系统，并提供下载数据的示例，包括后台下载。你还会了解网络可达性和 Web 服务，包括使用实时服务进行 XML 解析和 JSON 序列化的示例。



- 第 14 章，“设备特定开发”——每台 iOS 设备都是独特、共享、瞬时和持久属性的融合体。这些属性包括设备当前的物理方向、型号名称、电池状态以及对板载硬件的访问权限。本章从设备的内置配置一直讲到其正在工作的板载传感器。它提供了多种食谱，可返回正在使用的设备的相关信息项。

- 第 15 章，“辅助功能”——本章简要概述 VoiceOver 辅助功能，以将你的受众扩展到尽可能广泛的用户群体。你将读到如何为应用程序添加辅助功能标签和提示，以及在模拟器和 iOS 设备上测试这些功能。

- 附录 A，“Objective-C 字面量”——本附录介绍用于指定数字、数组和字典的新 Objective-C 构造。

## 关于示例代码

出于教学目的，本书的示例代码使用单个 main.m 文件。这并不是人们通常开发 iPhone 或 Cocoa 应用程序的方式，老实说，也不是他们应该采用的方式，但它提供了一种展示单一宏大想法的绝佳方式。要讲述一个需要同时查看五个、七个或九个单独文件的故事是很困难的。提供单个文件可以集中这个故事，让你一次性获取这个想法。

本书中的示例并非旨在作为独立应用程序。每个示例都是为了演示一个食谱和一个想法。一个带有集中呈现的 main.m 文件在一个地方揭示了实现故事。读者可以研究这些集中的想法，并将它们转移到正常的应用程序结构中，使用标准的文件结构和布局。本书的呈现方式并不按照标准的日常最佳实践来生成代码。相反，它体现了一种教学理念，提供简洁的解决方案，你可以根据需要将其融入自己的工作。

与 Apple 的标准示例代码相比，在那些示例中，你必须仔细查阅许多文件，才能建立起对所演示概念的心理模型。这些示例被构建为完整的应用程序，通常涉及与你需要解决的问题相关但并非必不可少的任务。仅找到相关部分就需要大量工作，而且付出的努力可能超过任何收益。

在本书中，你会发现这种“单文件承载故事”规则的例外：当类实现本身就是食谱时，本书会提供标准的类文件和头文件。有些食谱不是突出某项技术，而是提供这些类和类别（也就是对已有类的扩展，而不是新类）。对于这些食谱，除了封装其余内容的骨架式 main.m 之外，还要查找单独的 .m 和 .h 文件。

在大多数情况下，本书中的示例使用单一应用程序标识符：com.sadun.helloworld。本书使用一个标识符，以避免一次性用几十个示例塞满你的 iOS 设备。每个示例都会替换前一个示例，确保你的主屏幕保持相对整洁。如果你想同时安装多个示例，只需通过添加唯一后缀来编辑标识符，例如 com.sadun.helloworld.table-edits。你还可以编辑自定义显示名称，使应用在视觉上有所区别。你的 Team Provisioning Profile 与每个应用程序标识符匹配，包括 com.sadun.helloworld。这允许你将编译后的代码安装到设备上而无需更改标识符；只需确保在每个项目的构建设置中更新你的签名身份。

## 获取示例代码

你可以在开源 GitHub 托管网站 github.com/erica/iOS-7-Cookbook 上找到本书的源代码。在那里，你会找到按章节整理的源代码集合，提供本书所涵盖材料的可运行示例。食谱的编号与书中一致。例如，第 5 章中的食谱 6 出现在 C05 文件夹下的 06 子文件夹中。

任何编号为 00 或带有后缀（如 05b 或 02c）的项目，都指用于制作正文内容和插图的素材。例如，第 9 章的 00 – Cell Types 项目帮助构建了图 9-2，展示了系统提供的表格视图单元格样式。通常我们会删除这些额外项目。本书初稿的早期读者要求我们在本版中收录它们。你会发现六七个左右这样的额外示例散布在代码仓库中。

## 参与贡献！

示例代码从来不是固定不变的目标。随着 Apple 更新其 SDK 和 Cocoa Touch 库，它会不断演进。欢迎参与。你可以通过提出错误修复和更正建议，以及扩展现有代码来贡献力量。GitHub 允许你派生代码仓库，用自己的调整和功能扩展它们，并将它们回馈到主仓库。如果你有新的想法或方法，请告诉我们。我们的团队很乐意将出色的建议纳入代码仓库以及本书的下一版中。

## 获取 Git

你可以使用 git 版本控制系统下载本书的源代码。Xcode 5 在 IDE 中提供了对 git 的强大支持。git 命令行工具也随 Xcode 5 工具集一起提供。还有许多第三方免费和商业 git 工具可供使用。

## 使用 GitHub

GitHub（http://github.com）是最大的 git 托管网站，拥有超过 150,000 个公共仓库。它既为公共项目提供免费托管，也为私有项目提供付费选项。它拥有定制的 Web 界面，包括 wiki 托管、问题跟踪，并强调项目开发者的社交网络，是寻找新代码和协作开发现有库的好地方。你可以在 GitHub 网站注册免费账户，在那里还可以复制和修改本书的代码仓库，或创建自己的开源 iOS 项目与他人分享。

## 联系作者

如果你对本书有任何评论或问题，请发送电子邮件至 eric@ericasadun.com 或 rich@liferich.org，或者到 GitHub 代码仓库中联系我们。

## 致谢

### Erica Sadun

如果没有 Chuck Toporek 的努力，这本书就不会存在；多年来，他一直是多个出版商的编辑和“鞭策者”。他现在在 Ommigroup，我们深深怀念他。要不是他，就不会有这本食谱。他兼具两种出色的能力：激励作者去做他们自认为做不到的事，以及挥舞那条用于敲打的巨大“现实鳟鱼”，让主题保持聚焦并贴近现实世界。没有什么比被一条巨大的虚拟鱼反复敲打更能促使一本书按时交稿并拥有引人入胜的内容了。

还要感谢 Trina MacDonald（我出色的编辑）、Chris Zahn（才华横溢的开发编辑）和 Olivia Basegio（忠实而给力的编辑助理，她在幕后让一切顺利进行）。同时，衷心感谢整个 Addison-Wesley/Pearson 制作团队，特别是 Kristy Hart、Betsy Gratner、Kitty Wilson、Anne Goebel、Lisa Stumpf、Gloria Schurick 和 Chuti Prasertsith。还要感谢 Ars Safari 的团队，他们让本书在 Rough Cuts 上线，并在出现技术故障时迅速修复问题。

感谢 Studio B 的 Stacey Czarnowski（我合作多年的代理机构）和最近退休的 Neil Salkind；感谢技术审校 Collin Ruffenach、Mike Shields 和 Ashley Ward，他们帮助本书保持在合理而非一厢情愿的范围内；还要感谢我在 TUAW、Ars Technica 和 Digital Media/Inside iPhone 博客的所有同事，无论现任还是前任。

我深深感激广泛的 iOS 开发者社区，包括 Jon Bauer、Tim Burks、Matt Martel、Tim Isted、Joachim Bén、Aaron Bassi、Roberto Gamboni、John Muchow、Scott Mikolaitis、Alex Schaefer、Nick Penree、James Cuff、Jay Freeman、Mark Montecalvo、August Joki、Max Weisel、Optimo、Nick Borius、Planetbeing、Pyteye、Michael Brennan、Daniel Gard、Michael Jones、Roxxan、MuscleNerd、np011137、UnderPerro、Jonathan Watmough、Youssef Francis、Bryan Henry、William DeMuro、Jeremy Sinclair、Arshad Tayyeb、Jonathan Thompson、Dustin Voss、Daniel Peebles、ChronicProductions、Greg Harstein、Emanuele Vulcano、Sean Heber、Josh Bleacher Snyder、Eric Chamberlain、Steven Troughton-Smith、Dustin Howett、Dick Applebaum、Kevin Ballard、Hamish Allan、Oliver Drobnik、Rod Strougo、Kevin McAllister、Jay Abbott、Tim Grant Davies、Maurice Sharp、Chris Samuels、Chris Greening、Jonathan Willing、Landon Fuller、Jeremy Tregunna、Wil Macaulay、Stefan Haefeneger、Scott Yelich、charlellinder、John Varghese、Andrea Fauniani、J. Roman、jbandes、Artistissimo、Aaron Alexander、Christopher Campbell Jensen、Nico Ameghino、Jon Moody、Julián Romero、Scott Lawrence、Evan K. Stone、Kenny Chan Ching-King、Mathias Ringwald、Jeff Tentschert、Marco Fanciulli、Neil Taylor、Sjoerd van Geffen、Absentia、Nowmat、Emerson Malca、Matt Brown、Chris Foresman、Aaron Trimble、Paul Griffin、Paul Robichaux、Nicolas Haoulin、Anatoli Ulrich（hypocode GmbH）、Kristian Glass、Reny “psy” Demarest、Yanik Magnan、ashikase、Shane Zatezalo、Tito Ciruo、Mahipal Rayattha、Carbon Five 的 Jonah Williams、Joshua Weinberg、bippie、Eric Mock，以及 irc.saurik.com 和 irc.freenode.net 上 iPhone 开发者频道的所有人，还有众多无法逐一列出姓名的人。他们的技术、建议和反馈促成了本书的问世。如果我遗漏了任何帮助过的人，请接受我对这一疏忽的歉意。



特别感谢我的家人和朋友，他们在过去几个月的新测试版发布过程中一直支持着我，并耐心地忍受了我无法解释的缺席和频繁的绝望哀号。我很感激你们能陪我坚持下去。还要感谢我的孩子们，即使他们逐渐意识到佝偻的脊背和敲击键盘的声音远非一个合格母亲的本色，他们依然坚定支持。过去几个月里，我的孩子们通过测试应用程序、提供建议以及他们本身的优秀特质，提供了无价的帮助。我每天都提醒自己，能拥有这些孩子是我的幸运。

## Rich Wardwell

尽管截止日期迫在眉睫，我本可以另作考量，但我向 Erica 致以最崇高的敬意和感激，感谢她给予我参与这本*《开发者食谱》*最新版创作的荣幸。在她的指导和“拍鱼”式激励下，我学到了很多，希望至少能向她所设定高标准靠拢。

如果没有我们的编辑 Trina MacDonald 的坚持，我想我可能在写完第一章后就会对着夜空尖叫着放弃。她在我对书籍创作过程的沮丧、焦虑和无知中给予了指导和鼓励。我也要感谢编辑助理 Olivia Basegio，以及她精心安排和管理的专业技术编辑团队。技术编辑们的全面努力使这本书变得比我们自己所能创造的更好，对此我深表感激：感谢 Collin Ruffenach、Mike Shields 和 Ashley Ward。制作团队，包括 Betsy Gratner 和 Kitty Wilson，确保我看起来比我自己所能达到的水平更擅长写作。还有许多我从未直接交谈过的 Addison-Wesley/Pearson 的其他人也参与其中，我对每个人都将此作品付梓表示无比感谢。

特别感谢 Black Pixel 的 Bill Moorhead、George Dick 和 Daniel Pasco，他们在书籍需求使我分心于日常职责时，表现出了极大的理解力。能与 Black Pixel 的杰出人才共事是我的荣幸。

我的父母 Rick 和 Janet 是我最大的支持者，鼓励我投身于所有事业，包括这一项。我的岳父母 Steve 和 Cary 在我撰写本书的大部分时间里为我们提供了家园，对此我永生难忘。

最后，我的妻子和两个孩子是这一项目真正的推动者。我希望能为我忽视的每一项待办事项和我拒绝的每一次游戏邀请做出全额补偿。他们的爱与存在使我得以完成这部作品。

## 尾注

1 在本书的开发和生产过程中，没有伤害任何鳟鱼，无论是真实的还是想象的。但同样无法说的是，无数罐健怡可乐（Erica）和健怡山雾饮料（Rich）为了服务于本手稿，无私地献出了它们的内容物。

## 作者简介

Erica Sadun 是畅销书作家、合著者及数十本关于编程、数字视频和摄影以及网页设计书籍的贡献者，包括广受欢迎的*《iOS 5 开发者食谱》*。她目前在 TUAW.com 上写博客，过去也在 O'Reilly 的 Mac Devcenter、Lifehacker 和 Ars Technica 上写过博客。除了是数十个 iOS 原生应用程序的作者外，Erica 拥有佐治亚理工学院图形、可视化与可用性中心的计算机科学博士学位。作为极客、程序员和作家，她从未遇到过她不热爱的 gadgets。在不写作的时候，她和她的极客丈夫正在养育三个训练中的极客，当这些孩子们不忙着改造房子或策划全球统治时，他们会对父母表现出克制的 bemusement（困惑/莞尔）。

Rich Wardwell 是 Black Pixel 的高级 iOS 和 Mac 开发人员，拥有超过 20 年的专业软件开发经验，涵盖服务器、桌面和移动领域。他是 Apple App Store 中众多排名靠前的 iOS 应用程序的主要开发人员，包括 *USA Today* 和 Fox News 的应用程序。Rich 曾担任 *《iOS 6 核心开发者食谱》* 和 *《iOS 6 高级开发者食谱》* 的技术编辑，这两本书的作者都是 Erica Sadun，此外他还担任了许多其他 Addison-Wesley iOS 开发书籍的技术编辑。当没有深入 iOS 代码时，Rich 喜欢“拖拉机疗法”（指操作拖拉机的放松方式），并与其妻子和孩子一起在佐治亚州乡下的 30 英亩农场劳作。

## 编辑注：我们想听听您的意见！

作为本书的读者，您是我们最重要的批评家和评论者。我们重视您的意见，并想知道我们做得好的地方、可以改进的地方、您希望看到我们出版哪些领域，以及您愿意传达的任何其他智慧之言。

您可以通过电子邮件或直接写信给我，告诉我您喜欢或不喜欢本书的哪些方面，以及我们可以做些什么来加强我们的书籍。

请注意，我无法解决与本书主题相关的技术问题，并且由于我收到的邮件量很大，我可能无法回复每一封来信。

当您写信时，请务必包含本书的书名和作者，以及您的姓名和电话或电子邮件地址。我会仔细审阅您的评论，并与参与本书工作的作者和编辑分享。

- 电子邮件：trina.macdonald@pearson.com
- 邮寄地址：Trina MacDonald
  高级获取编辑
  Addison-Wesley/Pearson Education, Inc.
  75 Arlington St., Ste. 300
  Boston, MA 02116

### 读者服务

请访问我们的网站并在 informit.com/register 注册本书，以便方便地获取本书可能可用的任何更新、下载或勘误表。

# 手势与触摸

触摸代表了 iOS 交互的核心；它提供了用户向应用程序传达意图的核心方式。触摸不仅限于按键按压和键盘交互。您可以设计和构建以有意义的方式直接响应用户手势的应用程序。本章介绍直接操作界面，这些界面远超预构建控件的范围。您将学习如何创建用户可以围绕屏幕拖动的视图。您还将发现如何区分和解释手势（一种高级触摸抽象）和手势识别器类（自动检测常见交互方式，如轻点、滑动和拖动）。读完本章后，您将了解许多可以在自己的应用程序中实现手势控制的不同方法。

### 触摸

Cocoa Touch 以尽可能简单的方式实现直接操作。它将触摸事件发送给您正在交互的视图。作为 iOS 开发人员，您告诉视图如何响应。在深入手势和手势识别器之前，您应该在这个基础触摸技术上打下坚实的基础。它提供了所有基于触摸交互的基本组件。

每个触摸都传达信息：触摸发生的位置（当前和先前位置）、使用了触摸的哪个阶段（本质上相当于桌面应用世界中的鼠标按下、鼠标移动、鼠标释放，对应直接操作世界中的手指或触摸按下、移动和释放）、点击次数（例如，单击/双击），以及触摸发生的时间（通过时间戳）。

iOS 使用所谓的_响应者链_来决定哪些对象应该处理触摸。顾名思义，响应者是响应该事件的对象，它们充当这些事件的潜在管理器链条。当用户触摸屏幕时，应用程序会查找一个对象来处理此交互。触摸从一个视图传递到另一个视图，直到某个对象接管并响应该事件。

在最基本的层面上，触摸及其信息存储在 `UITouch` 对象中，这些对象作为组在 `UIEvent` 对象中传递。每个 `UIEvent` 对象代表单个触摸事件，



包含单个或多个触摸。这既取决于你如何设置应用程序来响应（即，你是否启用了多点触控交互），也取决于用户如何触摸屏幕（即，物理触摸点的数量）。

你的应用程序在视图或视图控制器类中接收触摸；两者都通过继承自 UIResponder 类来实现触摸处理程序。由你决定在哪里处理和响应触摸。试图在非响应者类中实现较低级别的手势控制，曾让许多 iOS 新开发者受挫。

在视图中处理触摸可能看起来违反直觉。你可能期望将界面的外观（其视图）与其响应触摸的方式（其控制器）分开。此外，使用视图进行直接触摸交互似乎与模型-视图-控制器设计正交性相矛盾，但它可能是必要的，并有助于促进封装。

考虑处理多个可响应触摸的子视图的情况，例如棋盘上的棋子。将交互行为直接构建到视图类中，可以让你向核心应用程序代码发送有意义的、语义丰富的反馈，同时隐藏实现细节。例如，你可以在交互序列结束时通知模型一个兵已移动到“后翼象 5”（Queen’s Bishop 5），而不是传输一系列无意义的向量变化。通过隐藏棋子响应触摸移动的方式，你的模型代码可以专注于游戏语义，而不是视图位置更新。

绘图是使用 UIView 类的另一个理由。当你的应用程序响应触摸而处理任何类型的绘图操作时，你需要在视图中实现触摸处理程序。与视图不同，视图控制器不实现提供自定义呈现所需的重要 drawRect: 方法。

在 UIViewController 类级别工作也有其好处。与其将主要处理行为提取到辅助类实现中，不如直接将触摸管理添加到视图控制器中，这样你就可以在那些手势有意义的地方解释标准手势，例如点按并保持或滑动。这能更好地集中你的代码，并有助于将控制器交互直接绑定到应用程序模型。

在接下来的章节和示例中，你将了解触摸如何工作、如何在应用中响应触摸，以及如何将用户看到的内容与用户与屏幕交互的方式连接起来。

## 阶段

触摸具有生命周期。每次触摸都可以经历五个阶段中的任意一个，这些阶段表示触摸在界面中的进展。这些阶段如下：

- **UITouchPhaseBegan**—当用户触摸屏幕时开始。
- **UITouchPhaseMoved**—表示触摸在屏幕上移动了。
- **UITouchPhaseStationary**—表示触摸仍停留在屏幕表面，但自上一个事件以来没有任何移动。
- **UITouchPhaseEnded**—当触摸离开屏幕时触发。
- **UITouchPhaseCancelled**—当 iOS 系统停止跟踪某个特定触摸时发生。这通常是由于系统中断导致的，例如应用程序不再处于活动状态，或视图从窗口中移除。

总体而言，这五个阶段构成了触摸事件的交互语言。它们描述了触摸在界面中可能进展或无法进展的所有可能方式，并为该界面的控制提供了基础。作为开发者，由你来解释这些阶段并对它们提供反应。你通过实现一系列响应者方法来做到这一点。

## 触摸与响应者方法

UIResponder 类的所有子类，包括 UIView 和 UIViewController，都会响应触摸。每个类都决定是否响应以及如何响应。当选择响应时，它们会在用户用一个或多个手指在视图或窗口中按下时实现自定义行为。

预定义的回调方法处理触摸的开始、移动和从屏幕释放。与你已经看到的阶段相对应，涉及的方法如下：

- touchesBegan:withEvent:—在事件开始阶段被调用，即用户开始触摸屏幕时。
- touchesMoved:withEvent:—处理手指随时间的移动。
- touchesEnded:withEvent:—结束触摸过程，此时手指被释放。它提供了一个清理在移动序列期间处理的任何工作的合适时机。
- touchesCancelled:withEvent:—当 Cocoa Touch 必须响应正在进行的触摸事件的系统中断时被调用。

这些方法中的每一个都是 UIResponder 方法，通常在 UIView 或 UIViewController 子类中实现。所有视图都继承这些方法的基本非功能版本。当你想为应用程序添加触摸行为时，你会重写这些方法并添加一个自定义版本，以提供应用程序所需的响应。注意，UITouchPhaseStationary 不会生成回调。

你的类可以实现所有这些方法，也可以只实现其中一些。对于实际部署，你总是希望添加一个 touches-cancelled 事件，以处理用户将手指拖出屏幕外或来电的情况，这两种情况都会取消正在进行的触摸序列。通常，你可以将取消的触摸重定向到你的 touchesEnded:withEvent: 方法。这允许你的代码完成触摸序列，即使用户的手指尚未离开屏幕。Apple 建议在处理触摸时重写所有四个方法作为最佳实践。

> **注意**
> 
> 视图有一种称为 `exclusive touch` 的模式，可防止触摸被传递到同一窗口中的其他视图。启用后，此属性会阻止其他视图在该视图内接收触摸事件。主视图独占处理所有触摸事件。

## 触摸视图

当处理许多屏幕上的视图时，iOS 会自动决定用户触摸了哪个视图，并为你将任何触摸事件传递给正确的视图。这有助于你编写具体的直接操作界面，让用户触摸、拖动并与屏幕上的对象交互。

仅仅因为触摸在物理上位于某个视图之上，并不意味着该视图必须响应。每个视图都可以使用“命中测试”来选择是处理触摸，还是让触摸穿透到其下方的视图。正如你将在接下来的示例中看到的那样，你可以使用巧妙的响应策略来决定你的视图何时应该响应，特别是在使用具有部分透明度的非规则图形时。

对于触摸事件，第一个通过命中测试的视图会选择处理或拒绝该触摸。如果它通过，触摸会继续到该视图的父视图，然后沿响应者链向上传递，直到被处理或直到到达拥有这些视图的窗口。如果窗口不处理它，触摸会移动到 `UIApplication` 实例，在那里它将被处理或丢弃。

## 多点触控

iOS 同时支持单点和多点触控界面。单点触控 GUI 一次只处理一个触摸。这免除了你判断正在跟踪哪个触摸的责任。你接收到的那一个触摸就是你唯一需要处理的触摸。你查看它的数据，响应它，然后等待下一个事件。

当使用多点触控时——也就是说，当你同时响应多个屏幕上的触摸时——你会收到一整套触摸。由你来排序并响应该集合。不过，你可以分别跟踪每个触摸并查看它随时间的变化，这使你能够提供更丰富的可能用户交互。本章接下来提供了单点触控和多点触控交互的示例。

## 手势识别器

借助手势识别器，Apple 提供了一种在界面中检测特定手势的强大方式。手势识别器简化了触摸设计。它们封装了触摸方法，因此你不必自己实现它们，并且它们提供了一种目标-动作反馈机制，隐藏了实现细节。它们还标准化了某些移动的分类方式，例如拖动或滑动。





借助手势识别器类，当 iOS 判定用户进行了轻点、捏合、旋转、轻扫、拖拽或长按时，你可以触发回调。这些检测能力简化了基于触摸的界面的开发。你可以自己编写代码以提高可靠性，但大多数开发者会发现，系统自带的手势识别器对于许多应用需求来说已经足够健壮。本章中你会找到若干基于识别器的示例方案。由于所有识别器的工作方式基本相同，你可以轻松地将这些方案扩展到你特定的手势识别需求上。

以下是新版 iOS SDK 中内置的手势类型概览：

-   轻点（Taps）——轻点对应屏幕上的单指或多指轻点。用户可以用一个或多个手指轻点；你可以通过手势识别器属性指定需要多少根手指，以及要检测多少次轻点。你可以创建一个适用于单指轻点的轻点识别器，也可以创建更精细的识别器，例如查找双指三击的识别器。
-   轻扫（Swipes）——轻扫是沿单一基本方向（上、下、左或右）移动的短距离单指或多点触控手势。它们不能偏离该主方向太远。你设置希望识别器处理的方向。识别器会将检测到的方向作为属性返回。
-   捏合（Pinches）——要捏合或张开，用户必须在一次动作中将两根手指靠紧或分开。识别器返回一个比例因子，表示捏合的程度。
-   旋转（Rotations）——要旋转，用户同时移动两根手指，顺时针或逆时针方向，产生角度旋转作为主要返回属性。
-   拖拽（Pans）——当用户将手指在屏幕上拖动时发生拖拽。识别器确定该拖动所产生的平移变化。
-   长按（Long presses）——要创建长按，用户触摸屏幕并将手指（或几根手指）按住指定的时间。你可以指定在识别器触发前必须使用多少根手指。

## 示例方案：添加简单的直接操作界面

在继续学习更现代（也更常用）的手势识别器之前，请花时间理解并探索响应用户触摸的传统方法。通过学习简单的 UIResponder 触摸事件处理机制，你会对触摸界面有更深入的理解。

当你使用直接操作时，设计重心从 UIViewController 转移到 UIView。视图，或者更确切地说是 UIResponder，构成了直接操作开发的核心。你通过自定义派生自 UIResponder 类的方法来创建基于触摸的界面。

示例方案 1-1 以触摸的实际运作为核心。本例创建了一个 UIImageView 的子类，名为 DragView，并为该类添加了触摸响应能力。由于这是一个图像视图，启用用户交互非常重要（即 setUserInteractionEnabled:YES）。该属性会影响视图的所有子视图以及视图本身。大多数视图通常都启用了用户交互，但 UIImageView 是一个让大多数初学者犯难的例外；苹果显然认为人们一般不会在 UIImageView 上使用触摸。

该方案的工作原理是更新视图的 center，使其与屏幕上触摸的移动相匹配。当用户首次触摸任意 DragView 时，对象会将起始位置存储为相对于视图原点的偏移量。当用户拖动时，视图会跟随手指移动——始终保持相同的原点偏移，从而使移动感觉自然。移动通过更新对象的 center 来实现。示例方案 1-1 计算 x 和 y 偏移量，并在每次触摸移动后根据这些偏移量调整视图中心。

被触摸时，视图会跳到最前面。这是由于 touchesBegan:withEvent: 方法中的一次调用。代码告诉拥有该 DragView 的父视图将此视图置于最前。这使得活动元素始终显示在界面的最前面。

本方案没有实现 touchesEnded:withEvent: 或 touchesCancelled:withEvent: 方法。它只关注屏幕上对象的移动。当用户停止与屏幕交互时，该类便没有更多工作要做。

### 示例方案 1-1 创建可拖动的视图

```
@implementation DragView
{
    CGPoint startLocation;
}

- (instancetype)initWithImage:(UIImage *)anImage
{
    self = [super initWithImage:anImage];
    if (self)
    {
        self.userInteractionEnabled = YES;
    }
    return self;
}

- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Calculate and store offset, pop view into front if needed
    startLocation = [[touches anyObject] locationInView:self];
    [self.superview bringSubviewToFront:self];
}

- (void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Calculate offset
    CGPoint pt = [[touches anyObject] locationInView:self];
    float dx = pt.x - startLocation.x;
    float dy = pt.y - startLocation.y;
    CGPoint newCenter = CGPointMake(
        self.center.x + dx,
        self.center.y + dy);
    // Set new location
    self.center = newCenter;
}
@end
```

### 获取本方案代码

要找到本方案的完整示例项目，请在浏览器中访问
https://github.com/erica/iOS-7-Cookbook，然后进入第 1 章对应的文件夹。

## 示例方案：添加拖拽手势识别器

借助手势识别器，你可以实现与示例方案 1-1 中相同的交互效果，而无需如此直接地处理触摸事件。拖拽手势识别器用于检测拖动手势。它允许你指定一个回调，每当 iOS 感知到拖拽时就会触发。

示例方案 1-2 通过在视图首次初始化时向视图添加一个识别器，来模拟示例方案 1-1 的行为。当 iOS 检测到用户在 DragView 实例上拖动时，handlePan: 回调会更新视图的 center，使其与拖动的距离相匹配。

这段代码使用了一种看似奇怪的距离计算方式。它将视图的初始位置存储在一个实例变量（previousLocation）中，然后每次视图通过拖拽检测回调更新时，都从该点计算偏移量。这让你可以使用仿射变换或应用 setTranslation:inView: 方法；通常你不会像这里这样移动视图的 center。本方案创建一对 dx/dy 偏移量，并将该偏移应用到视图的 center，从而改变视图实际的 frame。

与简单的偏移不同，仿射变换允许你一次性有意义地处理旋转、缩放和平移。为了支持变换，手势识别器以绝对方式而非相对方式提供其坐标变化。UIPanGestureRecognizer 不会发出迭代的偏移向量，而是返回单个向量，表示相对于某个视图坐标系的平移，通常是所操作视图的父视图的坐标系。这种向量平移非常适合简单的仿射变换计算，并且可以在数学上与其他变化组合，产生一个统一的变换，表示同时应用的所有变化。

以下是 handlePan: 方法的样子，它使用直接的变换且不存储任何状态：

```
- (void)handlePan:(UIPanGestureRecognizer *)uigr
{
    if (uigr.state == UIGestureRecognizerStateEnded)
    {
        CGPoint newCenter = CGPointMake(
            self.center.x + self.transform.tx,
            self.center.y + self.transform.ty);
        self.center = newCenter;
    }

    CGAffineTransform theTransform = self.transform;
    theTransform.tx = 0.0f;
    theTransform.ty = 0.0f;
    self.transform = theTransform;

    return;
}

CGPoint translation = [uigr translationInView:self.superview];
CGAffineTransform theTransform = self.transform;
theTransform.tx = translation.x;
theTransform.ty = translation.y;
self.transform = theTransform;
}
```

注意识别器如何检查交互是否结束，然后更新视图位置并重置变换的平移量。这种改法不需要任何本地存储，并且可以省去 touchesBegan:withEvent: 方法。如果不做这些修改，示例方案 1-2 就必须存储之前的状态。

### 示例方案 1-2 使用拖拽手势识别器拖动视图

```
@implementation DragView
{
    CGPoint previousLocation;
}

- (instancetype)initWithImage:(UIImage *)anImage
{
    self = [super initWithImage:anImage];
    if (self)
    {
        self.userInteractionEnabled = YES;
        UIPanGestureRecognizer *panRecognizer =
            [[UIPanGestureRecognizer alloc]
            initWithTarget:self action:@selector(handlePan:)];
    }
```



```objectivec
self.gestureRecognizers = @[panRecognizer];
}
return self;
}

- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Promote the touched view
    [self.superview bringSubviewToFront:self];

    // Remember original location
    previousLocation = self.center;
}

- (void)handlePan:(UIPanGestureRecognizer *)uigr
{
    CGPoint translation = [uigr translationInView:self.superview];
    self.center = CGPointMake(previousLocation.x + translation.x,
        previousLocation.y + translation.y);
}

@end
```

获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 1 章的文件夹。

## 配方：同时使用多个手势识别器

配方 1-3 建立在配方 1-2 中提出的想法之上，但存在几处不同。首先，它引入了多个并行工作的识别器。为了实现这一点，代码使用了三个独立的识别器——旋转、捏合和平移——并将它们全部添加到 DragView 的 gestureRecognizers 属性中。它为每个识别器分配 DragView 作为代理。这使得 DragView 能够实现 gestureRecognizer:shouldRecognizeSimultaneouslyWithGestureRecognizer: 代理方法，从而让这些识别器能够同时工作。在将返回 YES 的方法添加之前，每次只有一个识别器会负责处理。使用并行识别器允许你例如在响应用户的捏合手势时同时进行缩放和旋转。

### 注意

UITouch 对象存储了一个手势识别器数组。该数组中的项目代表接收所涉触控对象的每个识别器。当创建视图时未配备手势识别器，其响应者方法将接收具有空识别器数组的触控事件。

配方 1-3 扩展了视图的状态，以包括缩放和旋转实例变量。这些项目用于跟踪先前的变换值，并允许代码构建复合仿射变换。这些在配方 1-3 的 updateTransformWithOffset: 方法中建立的复合变换将平移、旋转和缩放结合为单一结果。与之前的配方不同，此配方使用变换统一地对对象应用更改，这是识别器的标准做法。

最后，此配方引入了手势识别的混合方法。代替向视图的识别器数组添加 UITapGestureRecognizer，配方 1-3 演示了如何添加配方 1-1 中使用的那种基本触控方法来捕获三击。在此示例中，三击会将视图重置为单位变换。这会撤销之前应用于视图的任何操作，并将其恢复为原始位置、方向和大小。如你所见，touches began、moved、ended 和 cancelled 方法与手势识别器回调无缝协作，这就是在此配方中包含此额外细节的原因。添加一个轻点识别器也会同样有效。

此配方展示了使用手势识别器与触控交互的简洁性。

### 配方 1-3 并行识别手势

```objectivec
@interface DragView : UIImageView <UIGestureRecognizerDelegate>
@end

@implementation DragView
{
    CGFloat tx; // x translation
    CGFloat ty; // y translation
    CGFloat scale; // zoom scale
    CGFloat theta; // rotation angle
}

- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Promote the touched view
    [self.superview bringSubviewToFront:self];

    // initialize translation offsets
    tx = self.transform.tx;
    ty = self.transform.ty;
    scale = self.scaleX;
    theta = self.rotation;
}
```

```objectivec
- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    UITouch *touch = [touches anyObject];
    if (touch.tapCount == 3)
    {
        // Reset geometry upon triple-tap
        self.transform = CGAffineTransformIdentity;
        tx = 0.0f; ty = 0.0f; scale = 1.0f; theta = 0.0f;
    }
}
```

```objectivec
- (void)touchesCancelled:(NSSet *)touches withEvent:(UIEvent *)event
{
    [self touchesEnded:touches withEvent:event];
}
```

```objectivec
- (void)updateTransformWithOffset:(CGPoint)translation
{
    // Create a blended transform representing translation,
    // rotation, and scaling
    self.transform = CGAffineTransformMakeTranslation(
        translation.x + tx, translation.y + ty);
    self.transform = CGAffineTransformRotate(self.transform, theta);
    // Guard against scaling too low, by limiting the scale factor
    if (self.scale > 0.5f)
    {
        self.transform = CGAffineTransformScale(self.transform, scale, scale);
    }
    else
    {
        self.transform = CGAffineTransformScale(self.transform, 0.5f, 0.5f);
    }
}
```

```objectivec
- (void)handlePan:(UIPanGestureRecognizer *)uigr
{
    CGPoint translation = [uigr translationInView:self.superview];
    [self updateTransformWithOffset:translation];
}
```

```objectivec
- (void)handleRotation:(UIRotationGestureRecognizer *)uigr
{
    theta = uigr.rotation;
    [self updateTransformWithOffset:CGPointZero];
}
```

```objectivec
- (void)handlePinch:(UIPinchGestureRecognizer *)uigr
{
    scale = uigr.scale;
    [self updateTransformWithOffset:CGPointZero];
}
```

```objectivec
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer
shouldRecognizeSimultaneouslyWithGestureRecognizer:
(UIGestureRecognizer *)otherGestureRecognizer
{
    return YES;
}
```

```objectivec
- (instancetype)initWithImage:(UIImage *)image
{
    // Initialize and set as touchable
    self = [super initWithImage:image];
    if (self)
    {
        self.userInteractionEnabled = YES;

        // Reset geometry to identities
        self.transform = CGAffineTransformIdentity;
        tx = 0.0f; ty = 0.0f; scale = 1.0f; theta = 0.0f;

        // Add gesture recognizer suite
        UIRotationGestureRecognizer *rot =
        [[UIRotationGestureRecognizer alloc]
        initWithTarget:self
        action:@selector(handleRotation:)];
        UIPinchGestureRecognizer *pinch =
        [[UIPinchGestureRecognizer alloc]
        initWithTarget:self
        action:@selector(handlePinch:)];
        UIPanGestureRecognizer *pan =
        [[UIPanGestureRecognizer alloc]
        initWithTarget:self
        action:@selector(handlePan:)];

        self.gestureRecognizers = @[rot, pinch, pan];
        for (UIGestureRecognizer *recognizer
        in self.gestureRecognizers)
        recognizer.delegate = self;
    }
    return self;
}
@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 1 章的文件夹。

## 解决手势冲突

当需要同时识别多种类型的手势时，可能会出现手势冲突。例如，当你需要同时识别单击和双击时会发生什么？即使用户打算输入双击，单击识别器是否应在第一次点击时触发？还是应该等待，只有当明确知道用户不打算添加第二次点击后才响应？iOS SDK 允许你在代码中考虑这些冲突。

你的类可以指定一个手势必须失败才能使另一个手势成功。通过调用 requireGestureRecognizerToFail: 来实现这一点。这个手势识别器方法接受一个参数，即另一个手势识别器。此调用在两个手势识别器之间创建了一种依赖关系。为了使第一个手势触发，第二个手势必须失败。如果第二个手势被识别，第一个手势将不会触发。

iOS 7 引入了新的 API，通过手势识别器代理和子类提供更大的灵活性来定义运行时失败条件。你实现 gestureRecognizer:shouldRequireFailureOfGestureRecognizer: 和 gestureRecognizer:shouldBeRequiredToFailByGestureRecognizer:。在识别器代理中以及在子类中的 shouldRequireFailureOfGestureRecognizer: 和 shouldBeRequiredToFailByGestureRecognizer: 中实现。

每个方法返回一个布尔结果。肯定的响应要求方法指定的失败条件发生，手势才能成功。这些 UIGestureRecognizer 代理方法由识别器在每次识别尝试时调用一次，并可以设置在跨视图层级的识别器之间，而子类中提供的实现可以定义类范围的失败要求。

在现实生活中，失败要求通常意味着识别器会添加延迟，直到它能够确定依赖的识别器已失败。它会等到第二种手势不再可能时为止。只有那时，第一个识别器才会完成。如果你同时识别单击和双击，应用程序会在第一次点击后稍等片刻。如果没有第二次点击发生，单击将触发。否则，双击将触发，但两者不会同时触发。

你的 GUI 响应会因适应此变化而变慢。你的单击响应会变得稍微滞后。这是因为在时间流逝之前，没有办法知道第二次点击是否即将到来。你应该避免在对用户体验至关重要的即时响应场景中使用这两种类型的识别器。相反，尝试设计那些单击意味着“立即执行某些操作”的情境，避免在这种模式下要求两种手势。

别忘了你可以随时添加、移除和禁用手势识别器。单击可能会将你的界面引导到一个需要进一步区分单击和双击的地方。当退出该模式时，你可以禁用或移除双击识别器以恢复更好的单击识别。此类调整可以将界面减速限制在绝对需要的地方。




## 配方：约束移动

本章前面几个配方的简单方法存在一个问题：完全有可能把视图拖到屏幕外，以至于用户看不到或难以恢复它。那些配方使用的是无约束移动。没有检查来测试对象是否仍在视图内且可触摸。配方 1-4 通过将视图的移动约束在其父视图内来修复这个问题。它通过限制每个方向上的移动来实现这一点，将其检查拆分为独立的 x 和 y 约束。这种双检查方法允许视图在一个方向超过最大值后继续移动。例如，如果视图已经碰到其父视图的最右边缘，它仍然可以上下移动。

> **注意**
> iOS 7 引入了 UIKit Dynamics，用于模拟现实世界的物理行为，包括物理模拟和响应式动画。通过使用声明式的 Dynamics API，你可以模拟重力、碰撞、力、连接、弹簧、弹性以及众多其他行为，并将它们应用到 UIKit 对象上。虽然本配方介绍了一种通过手势识别器和直接操作 frame 来移动和约束 UI 对象的传统方法，但你可以通过 Dynamics 构建更精细复杂的变体。

图 1-1 展示了一个示例界面。子视图（花朵）被约束在界面中央的黑色矩形内，无法被拖出屏幕。配方 1-4 的代码是通用的，可以适应任意大小的父视图边界和子视图。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_41_0.png)

图 1-1 这些花朵的移动被限制在黑色矩形内。

### 配方 1-4 约束移动

```
- (void)handlePan:(UIGestureRecognizer *)uigr
{
    CGPoint translation = [uigr translationInView:self.superview];
    CGPoint newcenter = CGPointMake(
    previousLocation.x + translation.x,
    previousLocation.y + translation.y);

    // Restrict movement within the parent bounds
    float halfx = CGRectGetMidX(self.bounds);
    newcenter.x = MAX(halfx, newcenter.x);
    newcenter.x = MIN(self.superview.bounds.size.width - halfx,
    newcenter.x);

    float halfy = CGRectGetMidY(self.bounds);
    newcenter.y = MAX(halfy, newcenter.y);
    newcenter.y = MIN(self.superview.bounds.size.height - halfy,
    newcenter.y);

    // Set new location
    self.center = newcenter;
}
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 1 章对应的文件夹。

## 配方：测试触摸

用于直接操作界面的多数屏幕视图元素并不是矩形的。这使得触摸检测变得复杂，因为实际视图矩形的一部分可能并不对应实际的触摸点。图 1-2 展示了这一问题的实际效果。右侧的屏幕截图显示了带有基于触摸的子视图的界面。左侧的截图显示了每个子视图的实际视图边界。每个屏幕圆形周围的浅灰色区域位于边界内，但对这些区域的触摸不应“命中”相关视图。

iOS 会在整个视图 frame 内感知用户点击。这既包括未绘制的区域，例如图 1-2 中实际圆形之外的 frame 角，也包括主要呈现区域。这意味着，除非你添加某种命中测试，否则用户可能会尝试点击穿透到被 UIView frame 的透明部分“遮挡”的视图。

通过设置视图的背景颜色来可视化实际视图边界，如下所示：

```
dragger.backgroundColor = [UIColor lightGrayColor];
```

这会增加图 1-2（左）所示的背景，而不会影响实际的屏幕美术资源。在本例中，美术资源由一个居中的圆形和透明背景组成。除非你添加某种测试，否则对此 frame 任意部分的点击都会被相关视图捕获。启用背景颜色提供了一种便捷的调试辅助手段，可用来可视化每个视图的真实范围；不要忘记在生产代码中注释掉背景颜色赋值。或者，你也可以设置视图图层的边框宽度或样式。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_43_0.png)

图 1-2 应用程序应忽略对围绕每个圆形的灰色区域的触摸（左）。实际界面（右）使用透明背景（alpha 值为零）来隐藏视图中未使用的部分。

配方 1-5 为视图添加了一个简单的命中测试，用于判断触摸是否落在圆形内。该测试重写了标准 UIView 的 pointInside:withEvent: 方法。此方法返回 YES（点位于视图内）或 NO（点不在视图内）。这里的测试使用基本几何，检查触摸是否位于圆的半径内。你可以提供任何适用于屏幕视图的测试。正如你将在下一节的配方 1-6 中看到的，你可以扩展该测试以实现更精细的控制。

请注意，Retina 显示设备上的触摸检测数学运算与旧设备相同，使用归一化的点坐标系而不是实际像素。设备上额外的像素不会影响你的手势处理数学运算。你的视图坐标系仍然是具有亚像素精度的浮点数。设备用于绘制到屏幕的像素数量不会影响 UIView 边界和 UITouch 坐标。它只是提供了一种在该坐标系内呈现更高细节图形的方式。

### 注意

不要将检查点是否落在视图内的 point inside 测试与名称相似的 hitTest:withEvent: 混淆。命中测试返回视图层次结构中包含特定点的最顶层视图（最接近用户/屏幕）。它通过在每个视图上调用 pointInside:withEvent: 来工作。如果 pointInside 方法返回 YES，搜索会继续沿该层次结构向下进行。

### 配方 1-5 提供圆形命中测试

```
-(BOOL)pointInside:(CGPoint)point withEvent:(UIEvent *)event
{
    CGPoint pt;
    float halfside = kSidelength / 2.0f;

    // normalize with centered origin
    pt.x = (point.x - halfside) / halfside;
    pt.y = (point.y - halfside) / halfside;

    // x^2 + y^2 = radius^2
    float squared = pt.x * pt.x;
    float ysquared = pt.y * pt.y;

    // If the radius < 1, the point is within the clipped circle
    if ((squared + ysquared) < 1.0) return YES;
    return NO;
}
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 1 章对应的文件夹。

## 配方：针对位图进行测试

遗憾的是，大多数视图并不属于那种简单几何形状，无法让配方 1-5 中的命中测试如此直接。例如，图 1-1 中显示的花朵具有不规则的边界和不同的透明度。对于复杂的美术资源，针对位图测试触摸会很有帮助。位图提供基于图像的视图内容的逐字节信息，让你能够测试触摸是否命中图像的实心部分，或者是否应穿透到下方的任何视图。

配方 1-6 从 UIImageView 中提取图像位图。它假设所使用的图像提供了相关视图的逐像素表示。当你扭曲该视图时（通常通过调整 frame 大小或应用变换），相应地更新数学运算。CGPoint 可以通过 CGPointApplyAffineTransform() 进行变换，以处理缩放和旋转变化。保持美术资源与实际视图像素 1:1 的比例可以简化查找并避免任何混乱的数学运算。你可以恢复相关像素，测试其 alpha 级别，并确定触摸是否命中了视图的实心部分。

此示例使用 85 作为截止值。这对应于 33% 的最低 alpha 级别（即 85 / 255）。这个自定义的 pointInside: 方法将 alpha 级别低于 33% 的任何像素视为透明。这是任意设定的。请使用任何适合你实际 GUI 需求的级别（或就此而言的其他测试）。

> 注意
> 
> 除非你需要像素级精确的触摸检测，否则你大概可以缩小位图，使其占用更少内存，并相应地调整检测数学运算。

### 配方 1-6 针对位图 Alpha 级别测试触摸

```
// Return the offset for the alpha pixel at (x,y) for RGBA
// / 4-bytes-per-pixel bitmap data
static NSUInteger alphaOffset(NSUInteger x, NSUInteger y, NSUInteger w)
{
    return y * w + x * 4;
}

// Return the bitmap from a provided image
NSData *getBitmapFromImage(UIImage *image)
{
    if (!image) return nil;

    // Establish color space
    CGColorSpaceRef colorSpace = CGColorSpaceCreateDeviceRGB();
    if (colorSpace == NULL)
    {
        NSLog(@"Error creating RGB color space");
        return nil;
    }

    // Establish context
    int width = image.size.width;
    int height = image.size.height;
    CGContextRef context =
        CGBitmapContextCreate(NULL, width, height, 8,
                            width * 4, colorSpace,
                            (CGBitmapInfo) kCGImageAlphaPremultipliedFirst);
    CGColorSpaceRelease(colorSpace);
    if (context == NULL)
    {
```



### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 1 章对应的文件夹。

```objc
NSLog(@"Error creating context");
return nil;
}
```

```objc
// Draw source into context bytes
CGContextRef context = (CGContext *){ size = sourceImage.size};
CGContextDrawImage(context, rect, sourceImage.CGImage);
```

```objc
// Create NSData from bytes
NSData *data =
[NSData dataWithBytes:CGBitmapContextGetData(context)
length:width * height * 4];
CGContextRelease(context);
return data;
}
```

```objc
// Store the bitmap data into an NSData instance variable
- (instancetype)initWithImage:(UIImage *)anImage
{
self = [super initWithImage:anImage];
if (self) {
self.userInteractionEnabled = YES;
data = getBitmapFromImage(anImage);
}
return self;
}
```

```objc
// Does the point hit the view?
- (BOOL)pointInside:(CGPoint)point withEvent:(UIEvent *)event
{
if (!CGRectContainsPoint(self.bounds, point)) return NO;
Byte *bytes = (Byte *)data.bytes;
uint offset = alphaOffset(point.x, point.y, self.image.size.width);
return (bytes[offset] > 85);
}
```

## 配方：在屏幕上绘制触摸

UITableView 承载着直接在屏幕上绘制的领域。它的 drawRect: 方法提供了一种低级方式，可直接绘制内容，让你能够使用 Quartz 2D 调用创建并显示任意元素。通过触摸和绘制，你可以构建具体且可操作的界面。

配方 1-7 将手势与 drawRect 结合，引入基于触摸的绘制。当用户触摸屏幕时，TouchTrackerView 类会构建一条跟随用户手指的贝塞尔路径。为了在触摸进行过程中绘制进度，touchesMoved:withEvent: 方法会调用 setNeedsDisplay。这会进而触发对 drawRect: 的调用，在该方法中视图会对累积的贝塞尔路径进行描边。图 1-3 展示了通过这种方式创建路径的界面。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_47_0.png)

图 1-3 一个简单的 iOS 绘图工具，所需的无非是沿路径收集触摸，并使用 UIKit/Quartz 2D 调用绘制该路径。

尽管你可以调整本配方以使用手势识别器，但这样做其实没有意义。触摸本身基本上没有意义；它们只是用来生成一条令人愉悦的轨迹。基本的响应者方法（即触摸开始、移动等）完全能够处理路径创建和管理任务。

此示例用于创建连续轨迹。它不会响应任何没有移动的触摸事件。如果你想扩展本配方以添加简单的点或标记，就需要自行添加该行为。

### 配方 1-7 在 UIView 中进行基于触摸的绘制

```objc
@implementation TouchTrackerView
{
UIBezierPath * path;
}
-(instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self) {
        self.multipleTouchEnabled = NO;
    }
    return self;
}
```

```objc
-(void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Initialize a new path for the user gesture
    path = [UIBezierPath bezierPath];
    path.lineWidth = 15.0; // 10.0 : 4.0f;
    UITouch *touch = [touches anyObject];
    [path moveToPoint:[touch locationInView:self]];
}
```

```objc
-(void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Add new points to the path
    UITouch *touch = [touches anyObject];
    [self.path addLineToPoint:[touch locationInView:self]];
    [self setNeedsDisplay];
}
```

```objc
-(void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    UITouch *touch = [touches anyObject];
    [path addLineToPoint:[touch locationInView:self]];
    [self setNeedsDisplay];
}
```

```objc
-(void)touchesCancelled:(NSSet *)touches
withEvent:(UIEvent *)event
{
    [self touchesEnded:touches withEvent:event];
}
```

```objc
-(void)drawRect:(CGRect)rect
{
    // Draw the path
    [path stroke];
}
@end
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 1 章对应的文件夹。

## 配方：平滑绘制

取决于所使用的设备以及涉及的并发处理量，捕获用户触摸可能会产生比预期更粗糙的结果。触摸事件往往受到 CPU 需求和手抖的限制。平滑算法可以通过在点之间进行插值来抵消这些限制。图 1-4 展示了由细粒度输入导致的棱角，以及可以替代应用的平滑效果。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_49_0.png)

图 1-4 Catmull-Rom 平滑可以实时应用，以改善触摸事件之间的弧线。这里展示的图像基于相同的手势输入，分别应用了平滑（右）和未应用平滑（左）。

Catmull-Rom 样条在关键点之间创建连续曲线。该算法确保你提供的每个初始点都保留在最终曲线中。生成的路径会保留原始路径的形状。你可以选择每对参考点之间的插值点数量。这是在处理能力和更强平滑之间的权衡。添加的点越多，消耗的 CPU 资源就越多。正如使用本章附带示例代码时所见，即使在新设备上，少量平滑也能产生显著效果。最新的 iPad 响应非常灵敏，以至于一开始就很难画出特别锯齿状的线条。

配方 1-8 演示了如何从现有贝塞尔路径中提取点，然后应用样条化来创建平滑结果。Catmull-Rom 一次使用四个点，按照你在这些点之间指定的粒度，计算第二点和第三点之间的中间值。

配方 1-8 提供了一个示例，展示你可能添加到应用中的一类实时几何处理。计算几何世界中的许多其他算法也可以以类似方式应用。

### 注意

更多类似于 getPointsFromBezier 的、更全面的 UIBezierPath 实用工具，可以在 Erica Sadun 的《iOS Drawing: Practical UIKit Solutions》（Addison-Wesley，2013）中找到。若想了解许多优秀的图形相关配方，包括更高级的平滑算法，请查阅由 Academic Press 出版、可在 www.graphicsgems.org 获取的 Graphics Gems 系列图书。

### 配方 1-8 使用 Catmull-Rom 样条化创建平滑贝塞尔路径

```objc
#define VALUE_AT_INDEX( _INDEX_ ) (NSValue valueWithCGPoint:points[_INDEX_])

@implementation UIBezierPath (Points)

void getPointsFromBezier(void *info, const CGPathElement *element)
{
    NSMutableArray *bezierPoints = (__bridge NSMutableArray *)info;

    // Retrieve the path element type and its points
    CGPathElementType type = element->type;
    CGPoint *points = element->points;

    // Add the points if they’re available (per type)
    // (type != kCGPathElementCloseSubpath)
    {
        [bezierPoints addObject:VALUE_AT_INDEX(0)];
        if (type == kCGPathElementAddLineToPoint || type == kCGPathElementMoveToPoint)
        [bezierPoints addObject:VALUE_AT_INDEX(1)];
    }

    if (type == kCGPathElementAddCurveToPoint)
    {
        [bezierPoints addObject:VALUE_AT_INDEX(2)];
    }
}

- (NSArray *)points
{
    NSMutableArray *points = [NSMutableArray array];
    CGPathApply(self.CGPath,
                (__bridge void *)points, getPointsFromBezier);
    return points;
}
@end
```

```objc
#define POINT(_INDEX_) \
[(NSValue *)[points objectAtIndex:_INDEX_] CGPointValue]
```

```objc
@implementation UIBezierPath (Smoothing)
- (UIBezierPath *)smoothedPathWithGranularity:(int)granularity
{
    NSMutableArray *points = [self.points mutableCopy];
    if (points.count < 4) return [self copy];

    // Add control points to make the math make sense
    // Via Jonah Weinberg
    [points insertObject:[points objectAtIndex:0] atIndex:0];
    [points addObject:[points lastObject]];

    UIBezierPath *smoothedPath = [UIBezierPath bezierPath];

    // Copy traits
    smoothedPath.lineWidth = self.lineWidth;

    // Draw out the first 3 points (0..2)
    [smoothedPath moveToPoint:POINT(0)];

    for (int index = 1; index < 3; index++)
    {
        [smoothedPath addLineToPoint:POINT(index)];
    }

    for (int index = 4; index < points.count; index++)
    {
        CGPoint p0 = POINT(index - 3);
        CGPoint p1 = POINT(index - 2);
        CGPoint p2 = POINT(index - 1);
        CGPoint p3 = POINT(index);

        // now add n points starting at p1 + dx/dy up
        // until p2 using Catmull-Rom splines
    }
}
```


```
for (int i = 1; i < granularity; i++)
{
    float t = (float) i * (1.0f / (float) granularity);
    float tt = t * t;
    float ttt = tt * t;

    CGPoint pi; // intermediate point
    pi.x = 0.5 * ((2*p1.x+(p2.x-p0.x)*t +
    (2*p0.x-5*p1.x+4*p2.x-p3.x)*tt +
    (3*p1.x-p0.x-3*p2.x+p3.x)*ttt);
    pi.y = 0.5 * ((2*p1.y+(p2.y-p0.y)*t +
    (2*p0.y-5*p1.y+4*p2.y-p3.y)*tt +
    (3*p1.y-p0.y-3*p2.y+p3.y)*ttt);
    [smoothedPath addLineToPoint:pi];
}

// Add p2
[smoothedPath addLineToPoint:p2];

// finish by adding the last point
[smoothedPath addLineToPoint:POINT(points.count - 1)];

return smoothedPath;
}
@end

// Example usage:
// Replace the path with a smoothed version after drawing completes
// (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    UITouch *touch = [touches anyObject];
    [path addLineToPoint:[touch locationInView:self]];
    path = [path smoothedPath:4];
    [self setNeedsDisplay];
}
```

### 获取本示例的代码

要找到本示例的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook，然后进入第 1 章对应的文件夹。

## 示例：使用多点触控交互

在 UIView 实例中启用多点触控交互，可以让 iOS 同时捕获并响应多个手指的触摸。将 UIView 的 multipleTouchEnabled 属性设为 YES，或者为你的视图重写 isMultipleTouchEnabled。启用后，每个触摸回调都会返回一整套触摸对象。当该集合的数量超过 1 时，你就知道正在处理多点触控了。

理论上，iOS 支持任意数量的触摸。你可以在 iPad 上运行示例 1-9，尽可能同时使用更多手指来探索这个上限。实际的上限会随时间变化；本示例就不冒昧给出一个具体数字了。

当多点触控最初在 iPhone 上被探索时，开发者们根本想象不到多点触控与多用户相结合所能带来的自由与灵活。在你的游戏和其他应用中加入多点触控，不仅能带来扩展的手势，还能开辟创造令人无比兴奋的多用户体验的新方式，尤其是在 iPad 这类更大的屏幕上。只要切实可行且有意义，就在你的应用中加入多点触控支持。

多点触控的触摸对象是不分组的。例如，如果你用双手各两根手指触摸屏幕，没有办法判断哪些触摸属于哪只手。触摸的顺序也是任意的。尽管在同一触摸事件的整个生命周期内（从按下、移动到抬起），一组触摸会保持相同的手指顺序（更确切地说，是相同的内存地址），但下次用户触摸屏幕时，触摸与手指之间的对应关系可能会变，而且很可能会变。当你需要区分各个触摸时，就按本示例所示，构建一个以触摸对象为索引的触摸字典。

也许知道这一点会让人感到安慰：如果你需要，额外的多指支持已经内建其中。遗憾的是，当你同时使用三个或更多触摸时，屏幕会有明显的倾向丢失其中一个或多个手指的跟踪。当超过两指触摸时，用程序跟踪平滑的手势是很困难的。因此，与其专注于手势解析，不如把多点触控体验更多地看作一系列有时限的独立交互。你可以把每个触摸当作一个独立的条目，独立于其他触摸来处理它。

示例 1-9 通过设置 multipleTouchEnabled 属性为 UIView 添加多点触控，并描绘每根手指画出的线条。它的做法是跟踪每个触摸在内存中的物理地址，但不指向或保留触摸对象，这符合 Apple 的建议。

显然，这是一种古怪的做法，但它在整个 SDK 的历史中一直可靠地工作。这是因为每个 UITouch 对象在按下—移动—抬起的生命周期中始终存在于同一个地址。Apple 不建议保留 UITouch 实例，这就是本示例把这些对象的整数值用作键的原因。通过使用物理地址作为键，即使有新触摸加入或旧触摸从屏幕上移除，你也能区分每一个触摸。

请注意，新的触摸可以在其他触摸移动、结束或取消的同时，通过 touchesBegan:withEvent: 独立地开始其生命周期。你的代码应当反映这一现实。

本示例在示例 1-7 的基础上做了扩展。每个触摸都会生成一条独立的贝塞尔路径，并在视图的 drawRect: 方法中绘制。示例 1-7 本质上是在每个触摸周期结束时开始一次新的绘制。这对应用的状态记录来说效果很好，但在创建标准的绘图应用时就行不通了，因为在那类应用中你期望能不断向一幅图画中迭代添加元素。

示例 1-9 会持续把轨迹添加到一幅合成图画中，而不擦除旧的内容。触摸会收集到一个不断增长的数组中，该数组可以根据用户要求清空。本示例用略浅一些的颜色绘制进行中的轨迹，以便与已经存入绘图笔画数组的路径区分开来。

### 示例 1-9 累积用户轨迹以生成合成绘图

```
@interface TouchTrackerView : UIView
- (void) clear;
@end

@implementation TouchTrackerView
{
    NSMutableArray *strokes;
    NSMutableDictionary *touchPaths;
}

// Establish new views with storage initialized for drawing
- (instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self)
    {
        self.multipleTouchEnabled = YES;
        strokes = [NSMutableArray array];
        touchPaths = [NSMutableDictionary dictionary];
    }

    return self;
}

// On clear, remove all existing strokes, but not in-progress drawing
- (void)clear
{
    [strokes removeAllObjects];
    [self setNeedsDisplay];
}

// Start touches by adding new paths to the touchPath dictionary
- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    for (UITouch *touch in touches)
    {
        NSString *key = [NSString stringWithFormat:@"%d", (int) touch];
        CGPoint pt = [touch locationInView:self];

        UIBezierPath *path = [UIBezierPath bezierPath];
        path.lineWidth = IS_IPAD ? 8 : 4;
        path.lineCapStyle = kCGLineCapRound;
        [path moveToPoint:pt];

        touchPaths[key] = path;
    }
}
```

```
// Trace touch movement by growing and stroking the path
- (void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event
{
    for (UITouch *touch in touches)
    {
        NSString *key = [NSString stringWithFormat:@"%d", (int) touch];
        UIBezierPath *path = [touchPaths objectForKey:key];
        if (!path) break;

        CGPoint pt = [touch locationInView:self];
        [path addLineToPoint:pt];

        [self setNeedsDisplay];
    }
}
```

```
// On ending a touch, move the path to the strokes array
- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    for (UITouch *touch in touches)
    {
        NSString *key = [NSString stringWithFormat:@"%d", (int) touch];
        UIBezierPath *path = [touchPaths objectForKey:key];
        if (!path) break;

        [touchPaths removeObjectForKey:key];
    }
    [self setNeedsDisplay];
}
```

```
- (void)touchesCancelled:(NSSet *)touches withEvent:(UIEvent *)event
{
    [self touchesEnded:touches withEvent:event];
}
```

```
// Draw existing strokes in dark purple, in-progress ones in light
- (void)drawRect:(CGRect)rect
{
    [COOKBOOK_PURPLE_COLOR set];
    for (UIBezierPath *path in strokes)
    {
        [path stroke];
    }

    [[COOKBOOK_PURPLE_COLOR colorWithAlphaComponent:0.5f] set];
    for (UIBezierPath *path in [touchPaths allValues])
    {
        [path stroke];
    }
}
@end
```

### 获取本示例的代码

要找到本示例的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook，然后进入第 1 章对应的文件夹。

### 注意

Apple 在其开发者网站上提供了许多 Core Graphics/Quartz 2D 资源。尽管其中许多论坛、邮件列表和源代码示例并非专门针对 iOS，但它们为拓展你的 iOS Core Graphics 知识提供了宝贵的资源。

## 示例：检测圆形

在 iOS 这样的直接操控界面中，你会以为大多数人只要指向屏幕上的项目就能应付。然而，圆形检测仍然是最受期待的手势之一。开发者们喜欢让用户用手指在屏幕上圈出项目。本着为读者提供其所需解决方案的精神，示例 1-10 提供了一个相对简单的圆形检测器，如图 1-5 所示。





![](img/7fb1770b24e24978c260ab0c4aeba5d4_57_0.png)

图 1-5 点和外椭圆显示了检测到的圆的关键特征。

在此实现中，检测使用多步测试。时间测试检查笔画是否没有停留。圆形手势应快速绘制。拐点测试检查触摸是否没有过于频繁地改变方向。一个合适的圆包含四次方向变化。此测试允许五次。还有相关性测试。圆的起点和终点必须足够接近，使这些点之间有一定关联。需要相当多的余地，因为当不提供直接视觉反馈时，用户往往会画得不够或超出他们开始的位置。这里使用的像素距离很宽松，约为视图尺寸的三分之一。

最后一项测试检查围绕中心点的移动。它累加走过的弧长，在完美的圆中应为 360 度。此示例允许任何移动落在 45 度以内，用于尚未完成的圆，以及 180 度以内，用于继续画得更宽一点的圆，从而让手指更自然地移动。

通过这些测试后，算法生成一个最小外接矩形，并将该矩形中心置于原始手势点的几何平均值处。此结果被赋给 circle 实例变量。它不是一个完美的检测系统（在测试示例代码时你可以尝试欺骗它），但它足够健壮，可以为许多 iOS 应用提供相当不错的圆形检查。

### 配方 1-10 检测圆形

```objc
// Retrieve center of rectangle
CGPoint CGRectGetCenter(CGRect rect)
{
    return CGPointMake(CGRectGetMidX(rect), CGRectGetMidY(rect));
}
```

```objc
// Build rectangle around a given center
CGRect CGRectAroundCenter(CGPoint center, CGFloat dx, CGFloat dy)
{
    return CGRectMake(center.x - dx, center.y - dy, dx * 2, dy * 2);
}
```

```objc
// Center one rect inside another
CGRect CGRectCenteredInRect(CGRect rect, CGRect mainRect)
{
    CGFloat dx = CGRectGetMidX(mainRect) - CGRectGetMidX(rect);
    CGFloat dy = CGRectGetMidY(mainRect) - CGRectGetMidY(rect);
    return CGRectOffset(rect, dx, dy);
}
```

```objc
// Return dot product of two vectors normalized
CGFloat dotproduct(CGPoint v1, CGPoint v2)
{
    CGFloat dot = (v1.x * v2.x) + (v1.y * v2.y);
    CGFloat a = ABS(sqrt(v1.x * v1.x + v1.y * v1.y));
    CGFloat b = ABS(sqrt(v2.x * v2.x + v2.y * v2.y));
    dot /= (a * b);
    return dot;
}
```

```objc
// Return distance between two points
CGFloat distance(CGPoint p1, CGPoint p2)
{
    CGFloat dx = p2.x - p1.x;
    CGFloat dy = p2.y - p1.y;
    return sqrt(dx * dx + dy * dy);
}
```

```objc
// Offset in X
CGFloat dx(CGPoint p1, CGPoint p2)
{
    return p2.x - p1.x;
}
```

```objc
// Offset in Y
CGFloat dy(CGPoint p1, CGPoint p2)
{
    return p2.y - p1.y;
}
```

```objc
// Sign of a number
NSInteger sign(CGFloat x)
{
    return (x < 0.0f) ? (-1) : 1;
}
```

```objc
// Return a point with respect to a given origin
CGPoint pointWithOrigin(CGPoint pt, CGPoint origin)
{
    return CGPointMake(pt.x - origin.x, pt.y - origin.y);
}
```

```objc
// Calculate and return least bounding rectangle
//#define POINT_INDEX() (NSValue *)[points \
    objectAtIndex:index_INDEX__ CGPointValue]
CGRect boundingRect(NSArray *points)
{
    CGRect rect = CGRectZero;
    CGRect ptRect;

    for (NSUInteger i = 0; i < points.count; i++)
    {
        CGPoint pt = POINT(i);
        ptRect = CGRectMake(pt.x, pt.y, 0.0f, 0.0f);
        rect = (CGRectEqualToRect(rect, CGRectZero)) ?
            ptRect : CGRectUnion(rect, ptRect);
    }

    return rect;
}
```

```objc
CGRect testForCircle(NSArray *points, NSDate *firstTouchDate)
{
    if (points.count < 2)
    {
        NSLog(@"Too few points (2) for circle");
        return CGRectZero;
    }

    // Test 1: duration tolerance
    NSTimeInterval duration = [[NSDate date] timeIntervalSinceDate:firstTouchDate];
    NSLog(@"Transit duration: %0.2f", duration);
    float maxDuration = 2.0f;
    if (duration > maxDuration)
    {
        NSLog(@"Excessive duration");
        return CGRectZero;
    }

    // Test 2: Direction changes should be limited to near 4
    int inflections = 0;
    for (int i = 2; i < points.count - 1; i++)
    {
        CGFloat deltx = dx(POINT(i), POINT(i - 1));
        CGFloat delty = dy(POINT(i), POINT(i - 1));
        CGFloat px = dx(POINT(i - 1), POINT(i - 2));
        CGFloat py = dy(POINT(i - 1), POINT(i - 2));
        if ((sign(deltx) != sign(px) || (sign(delty) != sign(py))))
            inflections++;
    }

    if (inflections > 5)
    {
        NSLog(@"Excessive inflections");
        return CGRectZero;
    }

    // Test 3: Start and end points near each other
    CGFloat tolerance = [[[UIApplication sharedApplication] keyWindow] bounds].size.width / 3.0f;
    if (distance(POINT(0), POINT(points.count - 1)) > tolerance)
    {
        NSLog(@"Start too far from end");
        return CGRectZero;
    }

    // Test 4: Count the distance traveled in degrees
    CGRect rect = boundingRect(points);
    CGPoint center = CGRectGetCenter(rect);
    CGFloat distance = ABS(acos(dotproduct(
        pointWithOrigin(POINT(0), center),
        pointWithOrigin(POINT(0), center)));
    for (int i = 1; i < points.count - 1; i++)
        distance += ABS(acos(dotproduct(
            pointWithOrigin(POINT(i), center),
            pointWithOrigin(POINT(i - 1), center))));

    CGFloat transitTolerance = distance - 2 * M_PI;

    if (transitTolerance < 0.0f) // fell short of 2 PI
    {
        if (transitTolerance < -(M_PI / 4.0f)) // under 45
        {
            NSLog(@"Transit too short");
            return CGRectZero;
        }
    }

    if (transitTolerance > M_PI) // additional 180 degrees
    {
        NSLog(@"Transit too long");
        return CGRectZero;
    }

    return rect;
}
@end
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 1 章的文件夹。

## 配方：创建自定义手势识别器

只需少量工作即可将配方 1-10 中展示的代码转换为自定义识别器，但配方 1-11 做到了这一点。对 UIGestureRecognizer 进行子类化，可以构建自己的圆形识别器，并将其添加到应用中的视图。

首先从 UIKit 导入 UIGestureRecognizerSubclass.h 到新类。该文件声明了识别器子类需要重写或自定义的所有内容。对于每个重写的方法，确保在调用新代码之前通过调用超类方法来调用原方法。

手势分为两类：连续和离散。圆形识别器是离散的。它要么识别圆形，要么失败。连续手势包括捏合和平移，识别器在其生命周期内发送更新。识别器通过设置其 state 属性生成更新。

识别器基本上是用于指尖的状态机。所有识别器都从 possible 状态（UIGestureRecognizerStatePossible）开始，然后对于连续手势，会经过一系列 changed 状态（UIGestureRecognizerStateChanged）。离散识别器要么成功识别手势（UIGestureRecognizerStateRecognized），要么失败（UIGestureRecognizerStateFailed），如配方 1-11 所示。每次更新状态时，识别器都会向其目标发送操作，除非状态被设置为 possible 或 failed。

你在配方 1-11 中看到的相当长的注释属于 Apple，来自子类头文件。它们有助于解释重写超类的关键方法的作用。reset 方法将识别器返回到其静止状态，使其为下一次识别挑战做好准备。

touches began（以及类似方法）在与其 UIResponder 类似方法相似的时点被调用，使你能够在相同的触摸生命周期时点执行测试。此示例等到 touches ended 回调时才检查成功或失败，并使用配方 1-10 中定义的相同 testForCircle 方法。

> **注意**  
> 作为总体原则，手势识别器应尽快失败。成功时，应将手势信息存储在本地属性中。圆形手势识别器应保存检测到的任何圆形，以便用户知道手势发生的位置。

### 配方 1-11 创建手势识别器子类

```objc
#import <UIKit/UIGestureRecognizerSubclass.h>

@implementation CircleRecognizer

// Called automatically by the runtime after the gesture state has
// been set to UIGestureRecognizerStateEnded. Any internal state
// should be reset to prepare for a new attempt to recognize the gesture.
// After this is received, all remaining active touches will be ignored
// (no further updates will be received for touches that had already
// begun but haven't ended).
// (void)reset
{
    [super reset];

    points = nil;
    firstTouchDate = nil;
    self.state = UIGestureRecognizerStatePossible;
}

// mirror of the touch-delivery methods on UIResponder
// UIGestureRecognizers aren't in the responder chain, but observe
// touches hit-tested to their view and their view's subviews.
```





```objective-c
// UIGestureRecognizers receive touches before the view to which
// the touch was hit-tested.
// (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    [super touchesBegan:touches withEvent:event];

    if (touches.count > 1)
    {
        self.state = UIGestureRecognizerStateFailed;
        return;
    }

    points = [NSMutableArray array];
    firstTouchDate = [NSDate date];
    UITouch *touch = [touches anyObject];
    [points addObject:[NSValue valueWithCGPoint:
        [touch locationInView:self.view]]];
}

- (void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event
{
    [super touchesMoved:touches withEvent:event];
    UITouch *touch = [touches anyObject];
    [points addObject:[NSValue valueWithCGPoint:
        [touch locationInView:self.view]]];
}

- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    [super touchesEnded:touches withEvent:event];
    BOOL detectionSuccess = IGRectEqualToRect(CGRectZero,
        testForCircle(points, firstTouchDate));
    if (detectionSuccess)
    {
        self.state = UIGestureRecognizerStateRecognized;
    }
    else
    {
        self.state = UIGestureRecognizerStateFailed;
    }
}
```

### 获取本示例的代码

要找到本示例的完整示例项目，请将浏览器指向 [https://github.com/enca/iOS-7-Cookbook](https://github.com/enca/iOS-7-Cookbook)，然后进入第 1 章对应的文件夹。

## 示例：从滚动视图中拖拽

iOS 丰富的手势识别器集合并不总能完全实现你所期望的效果。这里有一个例子。设想一个水平滚动的视图，其中填充着一个个并排排列的图像视图，你可以左右滚动以查看整个集合。现在，设想你希望能够把这些项目从该视图中拖出来，添加到滚动区域正下方的空间中。要做到这一点，你需要识别这些子视图上的向下触摸（也就是与滚动方向正交的方向）。

这正是开发者 Alex Hosgrove 在尝试构建一个大致相当于一套冰箱磁贴字母的应用时遇到的难题。用户可以把那些字母向下拖入一个工作区，然后摆弄和排列他们选中的项目。这个场景有两个挑战。第一，每个触摸归谁所有？第二，向下触摸被识别之后会发生什么？

滚动视图及其子视图都对每个触摸拥有各自的关注点。向下手势应当生成新的对象；横向手势则应当平移滚动视图。触摸必须被共享，才能让滚动视图及其子视图都能响应用户交互。这个问题可以通过使用手势代理来解决。

手势代理允许你添加同时识别，使两个识别器能够同时工作。你可以通过声明一个协议（UIGestureRecognizerDelegate）并添加一个简单的代理方法来加入这种行为：

```objective-c
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer
shouldRecognizeSimultaneouslyWithGestureRecognizer:
(UIGestureRecognizer *)otherGestureRecognizer
{
    return YES;
}
```

你无法为滚动视图重新指定手势代理，因此你必须把这个代理重写添加到滚动视图子视图的实现中。

第二个问题，即如何把轻扫转换为拖拽，可以通过考虑整个触摸生命周期来解决。每个创建新对象的触摸起初是一个定向拖拽，但在新视图创建之后就变成了平移。这里平移识别器比轻扫识别器更合适，因为轻扫识别器的生命周期在识别完成的那一刻就结束了。

为了实现这一点，示例 1-12 在内置手势检测之外手动添加了这种定向移动检测。最终，这种跳出常规框框的做法带来了重大的编码收益。这是因为一旦轻扫被检测到，底层的平移手势识别器会继续工作。这使得用户可以持续移动被轻扫的对象，而无需抬起手指并重新触摸该对象。

示例 1-12 中的实现会检测向下移动至少 16 个垂直像素、且向任一侧偏移不超过 12 个像素的轻扫。当这段代码检测到向下轻扫时，它会向屏幕添加一个新的 DragView（本章前面使用过的同一个类），并允许它在剩余的平移手势交互过程中跟随触摸。

在识别完成的那一刻，该类将自己标记为已处理该轻扫（gestureWasHandled），并在平移事件持续期间禁用滚动视图。这让子视图完全掌控正在进行的平移手势，而滚动视图不会再对后续的触摸移动做出反应。

### 示例 1-12 将项目从滚动视图中拖出

```objective-c
@implementation DragView

#define DX(pl, p2)      (p2.x - pl.x)
#define DY(pl, p2)      (p2.y - pl.y)

const NSInteger kSwipeDragMin = 16;
const NSInteger kDragLimitMax = 12;

// Categorize swipe types
typedef enum {
    TouchUnknown,
    TouchSwipeLeft,
    TouchSwipeRight,
    TouchSwipeUp,
    TouchSwipeDown,
} SwipeTypes;

@implementation PullView

// Create a new view with an embedded pan gesture recognizer
- (instancetype)initWithImage:(UIImage *)anImage
{
    self = [super initWithImage:anImage];
    if (self) {
        self.userInteractionEnabled = YES;
        UIPanGestureRecognizer *pan =
        [[UIPanGestureRecognizer alloc] initWithTarget:self
                                                action:@selector(handlePan:)];
        pan.delegate = self;
        self.gestureRecognizers = @[pan];
    }
}

// Allow simultaneous recognition
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer
shouldRecognizeSimultaneouslyWithGestureRecognizer:
(UIGestureRecognizer *)otherGestureRecognizer
{
    return YES;
}

// Handle pans by detecting swipes
- (void)handlePan:(UIPanGestureRecognizer *)uigr
{
    // Only deal with scroll view supervisors
    if (![self.superview isKindOfClass:[UIScrollView class]]) return;

    // Extract supervisors
    UIView *supersuper = self.superview.superview;
    UIScrollView *scrollView = (UIScrollView *) self.superview;

    // Calculate location of touch
    CGPoint touchLocation = [uigr locationInView:supersuper];

    // Handle touch based on recognizer state
    if (uigr.state == UIGestureRecognizerStateBegan)
    {
        // Initialize recognizer
        gestureWasHandled = NO;
        pointCount = 1;
        startPoint = touchLocation;
    }

    if (uigr.state == UIGestureRecognizerStateChanged)
    {
        pointCount++;

        // Calculate whether a swipe has occurred
        float dx = DX(touchLocation, startPoint);
        float dy = DY(touchLocation, startPoint);

        BOOL finished = YES;
        if ((dx > kSwipeDragMin) && (ABS(dy) < kDragLimitMax))
            touchtype = TouchSwipeLeft;
        else if ((-dx > kSwipeDragMin) && (ABS(dy) < kDragLimitMax))
            touchtype = TouchSwipeRight;
        else if ((dy > kSwipeDragMin) && (ABS(dx) < kDragLimitMax))
            touchtype = TouchSwipeUp;
        else if ((-dy > kSwipeDragMin) && (ABS(dx) < kDragLimitMax))
            touchtype = TouchSwipeDown;
        else
            finished = NO;
    }

    // If unhandled and a downswipe, produce a new draggable view
    if ((gestureWasHandled == NO) && finished && (touchtype == TouchSwipeDown))
    {
        dragView = [[DragView alloc] initWithImage:self.image];
        dragView.center = touchLocation;
        [supersuper addSubview:dragView];
        scrollView.scrollEnabled = NO;
        gestureWasHandled = YES;
    }
    else if (gestureWasHandled)
    {
        // allow continued dragging after detection
        dragView.center = touchLocation;
    }
}

if (uigr.state == UIGestureRecognizerStateEnded)
{
    // ensure that the scroll view returns to scrollable
    if (gestureWasHandled)
        scrollView.scrollEnabled = YES;
}
}
@end
```

### 获取本示例的代码

要找到本示例的完整示例项目，请将浏览器指向 [https://github.com/erica/iOS-7-Cookbook](https://github.com/erica/iOS-7-Cookbook)，然后进入第 1 章对应的文件夹。

## 示例：实时触摸反馈

你有没有需要为 iOS 应用录制演示视频的时候？这里面总免不了要做出妥协。要么你用一台俯拍相机，却要对付反光和用户的手挡住屏幕的问题；要么你使用像 Reflection（[http://reflectionapp.com](http://reflectionapp.com)）这样的工具，但你只能看到 iOS 设备屏幕上直接显示的内容。这些应用录屏缺少任何关于用户触摸和视觉焦点的指示。

示例 1-13 提供了一组简单的类（称为 TOUCHKit），它们为演示用途提供一个实时触摸反馈层。有了它，你既能看到正在录制的屏幕，也能看到产生你试图展示的那些交互的触摸。它提供了一种方式，让你的应用既能以正常方式编译部署，也能以演示方式编译部署。你无需改动核心应用就能使用它。它被设计成通过一个开关来工作，为每种用途提供相应的构建版本。

为了演示这一点，示例 1-13 中展示的代码与一个标准的 Apple 演示一起打包在示例代码仓库中。这展示了你可以如何把这个工具包整合进几乎任何标准应用中。





## 启用触摸反馈

通过开启 TOUCHKit 功能即可添加触摸反馈，而无需改变你的正常代码。要启用 TOUCHKit，你只需设置一个标志位，进行编译，并使用该构建版本进行演示，其中包含触摸叠加层。对于 App Store 部署，你禁用该标志。应用程序将恢复其正常行为，且无需担心存在任何 App Store 不安全的调用：

```
#define USES_TOUCHKit 1
```

本配方假设你正在使用具有单个主窗口的标准应用程序。编译后，该工具包会用一个自定义类替换该窗口，该类会捕获并复制所有触摸，从而允许你的应用程序向用户显示触摸气泡反馈。

你需要在代码层面进行一个关键但非常小的更改。在你的应用程序委托类中，你需要定义在构建 iOS 屏幕时要使用的 `WINDOW_CLASS`：

```
#if USES_TOUCHKit
#import "TOUCHKitView.h"
#import "TOUCHOverlayWindow.h"
#define WINDOW_CLASS TOUCHOverlayWindow
#else
#define WINDOW_CLASS UIWindow
#endif
```

然后，你不再声明 UIWindow，而是使用通过切换开关设置的那个类：

```
WINDOW_CLASS *window;
```

```
window = [[WINDOW_CLASS alloc]
initWithFrame:[[UIScreen mainScreen] bounds]];
```

从这里开始，你可以像往常一样设置窗口的 rootViewController。

### 拦截和转发触摸事件

此叠加层的关键在于拦截触摸事件，在正常界面之上创建浮动展示层，然后将这些事件转发给你的应用程序。TOUCHKit 视图位于你的界面之上。自定义窗口类捕获用户触摸事件并将其作为圆圈在 TOUCHKit 视图中呈现。然后，它将这些事件转发出去，就好像用户正在与正常的 UIWindow 进行交互一样。为了实现这一点，本配方使用了事件转发。

事件转发是通过调用次级事件处理程序实现的。TOUCHOverlayWindow 类重写了 UIWindow 的 sendEvent: 方法以强制绘制触摸，然后调用其父类实现将控制权返回给正常的响应者链。

以下实现摘自 Apple 的 iOS 事件处理指南。它收集与当前事件关联的所有触摸，从而允许多点触控以及单点触控交互；将它们分发到 TOUCHKit 视图层；然后通过正常的 UIWindow sendEvent: 实现将它们重定向到窗口：

```objective-c
@implementation TOUCHOverlayWindow
- (void)sendEvent:(UIEvent *)event
{
    // 收集触摸
    NSSet *touches = [event allTouches];
    NSMutableSet *began = nil;
    NSMutableSet *moved = nil;
    NSMutableSet *ended = nil;
    NSMutableSet *cancelled = nil;

    // 按阶段对触摸进行排序以进行事件分发
    for (UITouch *touch in touches) {
        switch ([touch phase]) {
            case UITouchPhaseBegan:
                if (!began) began = [NSMutableSet set];
                [began addObject:touch];
                break;
            case UITouchPhaseMoved:
                if (!moved) moved = [NSMutableSet set];
                [moved addObject:touch];
                break;
            case UITouchPhaseEnded:
                if (!ended) ended = [NSMutableSet set];
                [ended addObject:touch];
                break;
            case UITouchPhaseCancelled:
                if (!cancelled) cancelled = [NSMutableSet set];
                [cancelled addObject:touch];
                break;
            default:
                break;
        }
    }

    // 创建伪事件分发
    if (began)
        [[TOUCHKitView sharedInstance] touchesBegan:began withEvent:event];
    if (moved)
        [[TOUCHKitView sharedInstance] touchesMoved:moved withEvent:event];
    if (ended)
        [[TOUCHKitView sharedInstance] touchesEnded:ended withEvent:event];
    if (cancelled)
        [[TOUCHKitView sharedInstance] touchesCancelled:cancelled withEvent:event];

    // 调用正常处理器以默认响应者链
    [super sendEvent:event];
}
@end
```

## 实现 TOUCHKit 叠加视图

TOUCHKit 叠加层是一个单一的透明 UIView 单例。它在应用程序首次请求其共享实例时创建，并且该调用会将其添加到应用程序的关键窗口中。叠加层的用户交互标志被禁用，允许触摸在通过标准的 began/moved/ended/cancelled 事件回调处理这些触摸后，继续穿过叠加层并经过响应者链。

触摸处理事件在每个触摸点绘制一个圆圈，并创建一个指向触摸的强指针，直到该绘制完成。配方 1-13 详细说明了处理该功能的回调和绘制方法。

### 配方 1-13 创建触摸反馈叠加视图

```objective-c
@implementation TOUCHKitView
{
    NSSet *touches;
    UIImage *fingers;
}

+ (instancetype)sharedInstance
{
    // 如果共享实例尚不存在，则创建它
    if (!sharedInstance)
    {
        sharedInstance = [[self alloc] initWithFrame:CGRectZero];
    }

    // 将其父级设置为关键窗口
    if (!sharedInstance.superview)
    {
        UIWindow *keyWindow = [[UIApplication sharedApplication] keyWindow];
        sharedInstance.frame = keyWindow.bounds;
        [keyWindow addSubview:sharedInstance];
    }

    return sharedInstance;
}

// 如果你想覆盖默认的 touchColor，可以这样做
- (instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self)
    {
        self.backgroundColor = [UIColor clearColor];
        self.userInteractionEnabled = NO;
        self.multipleTouchEnabled = YES;
        touchColor = [[UIColor whiteColor] colorWithAlphaComponent:0.5f];
        touches = nil;
    }
    return self;
}

// 基本触摸处理
- (void)touchesBegan:(NSSet *)theTouches withEvent:(UIEvent *)event
{
    touches = theTouches;
    [self setNeedsDisplay];
}

- (void)touchesMoved:(NSSet *)theTouches withEvent:(UIEvent *)event
{
    touches = theTouches;
    [self setNeedsDisplay];
}

- (void)touchesEnded:(NSSet *)theTouches withEvent:(UIEvent *)event
{
    touches = nil;
    [self setNeedsDisplay];
}

// 交互式绘制触摸
- (void)drawRect:(CGRect)rect
{
    // 清除
    CGContextRef context = UIGraphicsGetCurrentContext();
    CGContextClearRect(context, self.bounds);

    // 填充透明
    [[UIColor clearColor] set];
    CGContextFillRect(context, self.bounds);

    float size = 25.0f; // 基于 44.0f 标准触摸点

    for (UITouch *touch in touches)
    {
        // 创建背景框架
        [[UIColor darkGrayColor] colorWithAlphaComponent:0.5f] set];
        CGPoint aPoint = [touch locationInView:self];
        CGContextAddEllipseInRect(context,
                                  CGRectMake(aPoint.x - size, aPoint.y - size, 2 * size, 2 * size));
        CGContextFillPath(context);

        // 绘制前景触摸
        float dsize = 1.0f;
        [touchColor set];
        aPoint = [touch locationInView:self];
        CGContextAddEllipseInRect(context,
                                  CGRectMake(aPoint.x - size - dsize, aPoint.y - size - dsize,
                                             2 * (size - dsize), 2 * (size - dsize)));
        CGContextFillPath(context);
    }

    // 使用后重置触摸
    touches = nil;
}
@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并转到第 1 章的文件夹。

## 配方：向视图添加菜单

`UIViewController` 类允许你为任何充当第一响应者的项目添加弹出菜单。通常，菜单与文本视图和文本字段一起使用，使用户能够选择、复制和粘贴。菜单还提供了一种为交互元素（如本章中使用的各种小拖拽视图）添加操作的方式。图 1-6 显示了一个自定义菜单。在配方 1-14 中，此菜单在长按花朵后显示。这些操作将放大、旋转或隐藏相关的拖拽视图。

本配方演示了如何检索共享菜单控制器并为其分配项目。设置菜单的目标矩形（通常是呈现该菜单的视图的边界），调整菜单的箭头方向，并使用你的更改更新菜单。现在可以将菜单设置为可见状态。

菜单项使用标准的 target-action 回调，但你不能直接分配目标。它们的目标始终是第一响应者视图。本配方省略了 canPerformAction:withSender: 响应者检查，但如果你



某些视图支持特定的操作，而其他视图则不支持。在使用菜单时，这种支持往往与状态相关联。例如，如果视图没有可供复制的内容，你就不希望提供复制命令。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_73_0.png)

图 1-6 上下文弹出菜单让你可以为第一响应者视图添加交互式操作。

### 配方 1-14 为交互式视图添加菜单

```objectivec
- (BOOL)canBecomeFirstResponder
{
    // Menus only work with first responders
    return YES;
}

- (void)pressed:(UILongPressGestureRecognizer *)recognizer
{
    if ([self becomeFirstResponder])
    {
        NSLog(@"Could not become first responder");
        return;
    }

    UIMenuController *menu = [UIMenuController sharedMenuController];
    UIMenuItem *pop = [[UIMenuItem alloc]
    initWithTitle:@"Pop" action:@selector(popSelf)];
    UIMenuItem *rotate = [[UIMenuItem alloc]
    initWithTitle:@"Rotate" action:@selector(rotateSelf)];
    UIMenuItem *ghost = [[UIMenuItem alloc]
    initWithTitle:@"Ghost" action:@selector(ghostSelf)];
    [menu setMenuItems:@[pop, rotate, ghost]];

    [menu setTargetRect:self.bounds inView:self];
    menu.arrowDirection = UIMenuControllerArrowDown;
    [menu update];
    [menu setMenuVisible:YES];
}
```

```objectivec
- (instancetype)initWithImage:(UIImage *)anImage
{
self = [super initWithImage:anImage];
if (self)
{
self.userInteractionEnabled = YES;
UILongPressGestureRecognizer *pressRecognizer =
[[UILongPressGestureRecognizer alloc] initWithTarget:self
action:@selector(pressed:)];
[self addGestureRecognizer:pressRecognizer];
}
return self;
}
```

### 获取本配方的代码

要找到本方案的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第 1 章对应的文件夹。

## 小结

UIView 及其底层的图层提供了用户在屏幕上看到的组件。触摸输入让用户可以通过 UITouch 类和手势识别器直接与视图交互。正如本章所示，即使在其最基本的形态下，基于触摸的界面也能提供易于实现的灵活性和强大能力。你了解了如何在屏幕上移动视图以及如何限制这种移动。你读到了如何测试触摸，以判断视图是否应该对其做出响应。你看到了如何在一个视图上“绘制”，以及如何将识别器附加到视图上以解释手势并做出响应。以下是一组关于本章各方案的想法，在继续往下读之前，你或许值得思考一下：

- 要具体。iOS 设备的触摸屏性能良好。为什么不让用户拖动屏幕上的项目，或者用手指描画线条呢？这增添了真实感，也体现了平台的交互性。

- 用户每只手通常有五指。尤其是 iPad，提供了大量的屏幕空间。在合理的情况下，当可以把交互扩展到多点触控领域时，不要把自己局限在单指界面上，前提是屏幕空间允许。

- 扎实的 Quartz 图形和 Core Animation 基础会成为你的朋友。使用 drawRect:，你可以构建任何你想要的定制 UIView 呈现效果，包括文本、贝塞尔曲线、涂鸦等等。

- 如果 Cocoa Touch 没有提供你想要的那种专用手势识别器，那就自己写一个。这并不难，不过在考虑你的自定义识别器可能经历的状态时，尽可能周全会很有帮助。

- 尽可能使用多点触控，尤其是当你可以扩展应用程序、让不止一位用户同时触摸屏幕时。当稍微多写一点代码就能为多人使用打开机会之门时，不要把自己局限在单人单触的交互上。

- 去探索吧！本章只是浅显地触及了你在应用程序中使用直接操作的各种方式。把这份材料当作一个起点，去探索 UITouch 类的完整“词汇表”。

# 构建和使用控件

`UIControl` 类是许多 iOS 交互元素的基础，例如按钮、文本框、滑块和开关。这些视图对象的共同点不仅仅在于它们都派生自同一个祖先类。所有控件都使用相似的布局范式和目标-操作触发器。学会创建一个控件，无论它多么专门化，都能教会你所有控件的工作方式。控件在视觉上可能显得独特而专门化，但它们使用的是同一种设计模式。本章介绍控件及其用法。你将发现如何以多种方式构建和定制控件。本章介绍了一系列控件方案——从平淡无奇的到鲜为人知的——你可以在自己的应用中重复使用它们。

## `UIControl` 类

在 iOS 中，控件指的是一个为交互而设计的预构建对象库中的成员。控件包括按钮和文本框、滑块和开关，以及 Apple 提供的其他对象。控件的作用是把用户交互转换为回调。用户触摸并操作控件，并在此过程中与你的应用程序通信。

`UIControl` 类位于控件类树的根部。控件是 `UIView` 的子类，它们从 `UIView` 继承所有用于显示和布局的属性。子类增加了一种响应机制，使视图具备交互性。

所有控件都实现了在用户与其界面交互时分发消息的方式。控件使用目标-操作模式发送消息。当你定义一个新控件时，你要告诉它谁接收消息（`target`）、发送什么消息（`action`），以及何时发送这些消息（触发条件，例如用户在控件边界内完成一次触摸）。

## 目标-操作

目标-操作设计模式提供了一种响应低层用户交互的方式。你几乎只会在 `UIControl` 类的子类中遇到这种模式。使用目标-操作，你告诉控件在某个特定的用户事件发生时向给定对象发送消息。例如，你会指定当用户按下按钮或调整滑块时哪个对象接收某个选择器。

你提供一个任意的选择器。该选择器在运行时不会被检查，因此在准备代码时要谨慎。如果你指定的选择器未被声明，编译器会发出警告，希望借此防止选择器中的拼写错误被忽略，从而导致运行时崩溃。下面的代码片段设置了一组目标-操作对，当用户在按钮内部松开触摸时调用 playSound: 选择器。如果目标（self）没有实现该方法，应用程序会在运行时因调用未定义的方法而崩溃：

```
[button addTarget:self action:@selector(playSound:)
forControlEvents:UIControlEventTouchDownInside];
```

目标-操作不像委托那样依赖一套既定的方法词汇表。与委托及其必需协议不同，这里无法保证存在 playSound: 的实现。确保回调指向一个已存在的方法是开发者自己的责任。谨慎的程序员会在为给定选择器指定目标-操作对之前先测试目标。下面是一个例子：

```
if ([someObject respondsToSelector:@selector(playSound:)]) {
[button addTarget:someObject action:@selector(playSound:)
forControlEvents:UIControlEventTouchDownInside];
}
```

标准的 UIControl 目标-操作对总是传递零个、一个或两个参数。这些可选参数提供交互对象（例如被操作的按钮、滑块或开关）以及一个表示用户输入的 UIEvent 对象。你的选择器可以选择传递交互对象，或者同时传递交互对象和事件。在前面的例子中，选择器使用了一个参数：被点击的 UIButton 实例。这种自引用——即被触发的对象随调用一起传入——使你能够构建更通用的操作代码，从而知道是哪个控件产生了回调。

## 控件的种类

系统提供的 UIControl 家族成员包括按钮、分段控件、开关、滑块、页面控件和文本框。这些控件都可以在 Interface Builder（IB）的对象库中找到（Command-Control-Option-3，View > Utilities > Show Object Library），如图 2-1 所示。





![](img/7fb1770b24e24978c260ab0c4aeba5d4_78_0.png)

图 2.1 界面构建器（Interface Builder）在其对象库（Object Library）中提供了可用的控件。从左上角开始，这些控件包括：标签（UILabel）、按钮（UIButton）、分段控件（UISegmentedControl）、文本域（UITextField）、滑块（UISlider）、开关（UISwitch）、活动指示器和进度指示器（UIActivityIndicatorView 和 UIProgressView，尽管从技术上讲它们不属于控件）、分页控件（UIPageControl）以及步进器（UIStepper）。

## 控件事件

控件主要响应三类事件：基于触摸的事件、基于值的事件和基于编辑的事件。表 2-1 列出了控件可用的完整事件类型范围。

表 2-1 UIControl 事件类型

| 事件 | 类型 | 用途 |
| :--- | :--- | :--- |
| UIControlEventTouchDown | 触摸 | 在控件边界内任意位置发生的触摸按下事件。 |
| UIControlEventTouchUpInside | 触摸 | 在控件边界内任意位置发生的触摸抬起事件。这是按钮最常用的事件类型。 |
| UIControlEventTouchUpOutside | 触摸 | 发生在控件边界严格之外的触摸抬起事件。 |
| UIControlEventTouchDragEnter UIControlEventTouchDragExit | 触摸 | 对应拖动进入控件边界或拖动离开控件边界的事件。 |
| UIControlEventTouchDragInside UIControlEventTouchDragOutside | 触摸 | 限制在控件内部或刚好在控件边界外的拖动事件。 |
| UIControlEventTouchDownRepeat | 触摸 | tapCount 大于 1 的重复触摸按下事件（例如，双击）。 |
| UIControlEventTouchCancel | 触摸 | 取消当前触摸的系统事件。有关触摸阶段和生命周期的更多详细信息，请参见第 1 章“手势和触摸”。 |
| UIControlEventAllTouchEvents | 触摸 | 对应到目前为止列出的所有触摸事件的掩码，用于捕获任何触摸事件。 |
| UIControlEventValueChanged | 值 | 用户发起的改变控件值的事件，例如移动滑块的滑块或切换开关。 |
| UIControlEventEditingDidBegin UIControlEventEditingDidEnd | 编辑 | UITextField 内部或外部的触摸。内部触摸开始编辑会话，外部触摸结束编辑会话。 |
| UIControlEventEditingChanged | 编辑 | UITextField 内容发生编辑更改。 |
| UIControlEventEditingDidEndOnExit | 编辑 | 结束编辑会话的事件，但不一定是边界外的触摸。 |
| UIControlEventAllEditingEvents | 编辑 | 所有编辑事件的掩码。 |
| UIControlEventApplicationReserved | 应用程序 | 应用程序特定事件范围（极少使用，如果有的话）。 |
| UIControlEventSystemReserved | 系统 | 系统特定事件范围（极少使用，如果有的话）。 |
| UIControlEventAllEvents | 触摸、值、编辑、应用程序、系统 | 所有触摸、值、编辑、应用程序和系统事件的掩码。 |

在很大程度上，事件按以下类别划分。按钮使用触摸事件；单一的 UIControlEventTouchUpInside 事件占用了几乎所有按钮交互，并且是 IB 连接创建的事件的默认值。值事件（例如 UIControlEventValueChanged）对应于用户对分段控件、开关、滑块和分页控件发起的调整。表格的刷新控件也会触发出值事件。当用户切换、滑动或点击这些对象时，控件值会发生变化。UITextField 对象会触发出编辑事件。用户通过点击文本域（或移出文本域）或更改文本域内容来引发这些事件。

与所有 iOS GUI 元素一样，你可以在 Xcode 的 IB 界面中布局控件，或者在代码中实例化它们。本章讨论了一些 IB 方法，但更侧重于基于代码的解决方案。一旦掌握了 IB 布局，无论涉及什么项目，其方式基本上都保持不变。你将对象放入界面，使用检查器和自动布局约束进行自定义，并将其连接到其他 IB 对象。

## 按钮

UIButton 实例提供简单按钮。用户可以点击它们以通过目标-动作编程触发回调。你指定按钮的外观、使用的图形以及显示的文字。

iOS 提供了两种构建按钮的方法。你可以使用类型化按钮，从几种预定义样式中选择，或者从零开始构建自定义按钮。当前的 iOS SDK 提供的预定义类型非常有限。在 iOS 7 中，整个 UI 已经过重新设计，采用扁平、极简主义的设计。这次重新设计最值得注意的是废弃了陈旧的圆角矩形。结果是增加了一种非常新的按钮样式，它是一种朴素（但加粗）的文本——UIButtonTypeSystem 类型。此外，许多剩余的按钮类型不再具有可区分的 UI。

可用的类型化按钮并非通用目的。它们被添加到 SDK 中主要是为了方便 Apple，而不是方便你。通常，Apple 不会添加其自身不主要消费的 UI 功能。尽管如此，如果你遵循 Apple 的人机界面指南（HIG），可以在程序中根据需要它们。图 2-2 显示了这五个按钮。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_80_0.png)

图 2-2 iOS SDK 提供五种类型化按钮，具有三种视觉上有区别的界面。你可以在 IB 中访问它们，或者直接用代码将它们添加到应用程序中。这里的第一个符号代表三个按钮：详细信息披露（Detail Disclosure）、浅色信息（Info Light）和深色信息（Info Dark）。另外两个按钮是联系人添加按钮和系统按钮。

- **详细信息披露**——这是一个蓝色轮廓的圆圈，里面包含字母 i，如你在为表格单元格添加详细信息披露附件时所见。详细信息披露用于表格中，以引导到显示当前所选单元格详细信息的屏幕。在 iOS 7 之前，此按钮由带圆圈的尖括号表示。
- **浅色信息 和 深色信息**——这两个按钮与详细信息披露提供的符号相同，提供蓝色轮廓、带圆圈的 i——如你在 Macintosh 的 Dashboard 小组件上所见——它们旨在提供访问信息或设置屏幕的功能。在许多基本应用程序中，它们用于将视图从一侧翻转到另一侧。
- **联系人添加**——这个带有相应蓝色 + 号在中心的蓝色轮廓圆圈，可以在 Mail 应用程序中看到，用于向邮件消息添加新收件人。
- **系统**——此按钮提供透明背景和文本标签。系统按钮不包含边框或背景外观，但可以接受自定义图像或文本标题。

严格来说，UIButtonTypeCustom 也是一个“预制”按钮，因为它添加了标签。由于它不提供进一步的外观支持，大多数开发人员可以将其视为完全自定义的按钮。

要在代码中使用类型化按钮，分配它，设置其 frame 或自动布局约束，并添加一个 target。不要担心添加自定义图形或创建按钮的整体外观。SDK 会处理所有这些。例如，以下是如何构建一个简单的 System 按钮：

```
UIButton *button = [UIButton buttonWithType:UIButtonTypeSystem];
[button setFrame:CGRectMake(0.f, 0.f, 80.f, 30.f)];
[button setCenter:self.view.center];
[button setTitle:@"Beep" forState:UIControlStateNormal];
[button addTarget:self action:@selector(playSound)
forControlEvents:UIControlEventTouchUpInside];
[contentView addSubview:button];
```

要构建其他标准按钮类型之一，省略 title 行。System 按钮是唯一使用 title 的预制按钮类型。

在 iOS 7 中，所有 UIView，包括 UIButton，都支持 tintColor 属性。这个属性很特别：不采取任何操作，子视图将从父视图继承颜色。通过这种方式，在应用程序的根视图上设置 tintColor 可以更改整个应用程序的色调外观。在子视图上直接设置 tintColor 以覆盖继承的属性。

对于类型化按钮，tintColor 允许将默认的蓝色替换为你选择的颜色。在 iOS 7 中 Apple 提供的视图和控件中，tintColor 最常用来定义表示视图交互性或选择状态的顏色。

大多数按钮使用“内部触摸抬起”触发器，即用户的触摸在按钮的边界内结束。iOS UI 标准允许用户通过在释放手指离开屏幕之前将手指移开按钮来取消按钮按压。UIControlEventTouchUpInside 事件选择反映了该标准。

当使用预制按钮时，你必须遵守 Apple 的移动 HIG，关于这些按钮的使用方式。例如，添加详细信息披露以引导到信息页面可能会导致你的应用程序从 App Store 被拒绝。这似乎是对按钮角色的合理外推，但如果它不符合 Apple 预期按钮使用方式的确切措辞，它可能无法通过审核。（显然，这取决于审核人员，但你很难为违反 HIG 的应用程序辩护。）为了避免潜在问题，你可能希望尽可能使用 System 和自定义按钮。





## Interface Builder 中的按钮

按钮在 IB 库中默认显示为 System 按钮对象（见图 2-1）。要使用它们，将它们拖入界面。随后，你可以通过 Attributes Inspector（View > Utility > Show Attributes Inspector，Command-Option-4）将它们更改为另一种按钮类型。检查器顶部会出现一个按钮类型弹出菜单。使用此弹出菜单选择要使用的按钮类型。

如果你的按钮使用文本，可以在 Title 字段中输入该文本。Image 和 Background 下拉菜单可让你为按钮选择主要图像和背景图像。每个按钮提供四种配置设置。四种按钮状态分别是 Default（按钮处于正常状态）、Highlighted（用户当前正在触摸按钮时）、Selected（按钮的“开”版本，适用于支持切换状态的按钮）和 Disabled（按钮无法供用户交互时）。

Object Attributes > Button > State Config 部分中的更改会应用于当前选定的配置。例如，你可能会为处于默认状态的按钮使用与禁用状态不同的按钮文本颜色。

要预览每种状态，请找到 Object Attributes > Control > Content 上的三个复选框。Highlighted、Selected 和 Enabled 选项可让你设置按钮状态。预览后，在编译之前，请确保将按钮恢复到你首次运行应用程序时它需要处于的实际状态。

## 将按钮连接到操作

当你从按钮 Control-拖拽（右键拖拽）到 IB 编辑器中的 IB 对象（例如 File’s Owner 视图控制器）时，IB 会显示一个可供选择的操作弹出菜单。这些操作来自目标对象可用的 IBActions。连接到某个操作会为按钮的 Touch Up Inside 事件创建 target-action 对。你也可以从按钮 Control-拖拽到代码中，Xcode 会在你的实现文件中添加空函数定义。

或者，你可以在文档大纲中 Control-点击（右键点击）按钮，向下滚动到 Touch Up Inside，然后从未填充的圆点拖拽到要连接的目标（在本例中为 File’s Owner 对象）。会出现相同的弹出菜单，其中包含可用操作列表。

## 注意

在 IB 中，你还会遇到一些看起来像按钮视图、行为也像视图但实际上并不是视图的按钮。Bar button items（UIBarButtonItem）存储工具栏和导航栏按钮的属性，但它们本身并不是按钮。工具栏和导航栏在内部构建按钮来表示这些逻辑实体。

## 配方：构建按钮

使用 UIButtonTypeCustom 样式时，你需要提供所有按钮美术资源。图像数量取决于你希望按钮如何工作。对于简单的按钮，你可以添加单个背景图像，并在按钮被按下时改变标签颜色以突出显示。

对于切换式按钮，你可能会使用四张图像：正常显示时的“关”状态、高亮（即按下）时的关状态，以及另外两张用于“开”状态。你选择并设计交互细节，确保添加本地状态（配方 2-1 中的布尔型 isOn 实例变量），以将简单按钮扩展为切换按钮。如果你为按钮提供普通图像而未指定高亮或禁用图像，iOS 会自动为你生成这些变体。

配方 2-1 构建了一个可在开和关之间切换的按钮，演示了构建自定义按钮所需的基本细节。轻按时，按钮会将其美术资源从绿色（开）切换为红色（关），或从红色切换为绿色。这让你的（非色盲）用户能够立即识别当前状态。显示的文本强化了状态设置。图 2-3（左）显示了此配方创建的按钮。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_83_0.png)

图 2-3 使用 UIImage 拉伸来调整美术资源大小，以适配任意按钮宽度。设置左侧 cap 宽度可指定拉伸发生的位置。

此配方中的 UIImage 可调整大小图像调用在按钮创建中起着重要作用。可调整大小的图像使你能够创建任意宽度的按钮，并将圆形美术资源转换为菱形按钮。你需要指定 cap（即不应被拉伸的美术资源）。在本例中，左右两侧的 cap 宽度为 110 像素。如果你将按钮宽度从此配方中使用的 300 像素改为 220，按钮将失去中间的拼接部分，如图 2-3（右）所示。

按钮可以按状态指定图像和背景图像。图像设置按钮的实际内容。背景图像提供可调整大小的背景，图像和标题文本可显示在其上方。配方 2-1 使用背景图像，让按钮内置的标题字段悬浮在提供的美术资源上方。

> 注意
> 你可以通过调整图层属性，将视图和按钮的圆角设置为不同程度。将 Quartz Core 框架添加到项目中，可让你访问视图图层，并可以以编程方式设置图层的 cornerRadius 属性。然后将视图的 clipsToBounds 属性设置为 YES，即可实现那种 Apple 外观。

### 配方 2-1 构建可在开和关之间切换的 UIButton

```
#define CAPWIDTH 110.0f
#define INSETS (UIEdgeInsets){0.0f, CAPWIDTH, 0.0f, CAPWIDTH}
#define BASEGREEN ([[UIImage imageNamed:@"green-out.png" \
resizableImageWithCapInsets:INSETS])
#define PUSHGREEN ([[UIImage imageNamed:@"green-in.png" \
resizableImageWithCapInsets:INSETS])
#define BASERED ([[UIImage imageNamed:@"red-out.png" \
resizableImageWithCapInsets:INSETS])
#define PUSHRED ([[UIImage imageNamed:@"red-in.png" \
resizableImageWithCapInsets:INSETS])
- (void)toggleButton:(UIButton *)aButton
{
    self.isOn = !self.isOn;
    if (self.isOn)
    {
        [self setBackgroundImage:BASEGREEN
                      forState:UIControlStateNormal];
        [self setBackgroundImage:PUSHGREEN
                      forState:UIControlStateHighlighted];
        [self setTitle:@"On" forState:UIControlStateNormal];
        [self setTitle:@"On" forState:UIControlStateHighlighted];
    }
    else
    {
        [self setBackgroundImage:BASERED
                      forState:UIControlStateNormal];
        [self setBackgroundImage:PUSHRED
                      forState:UIControlStateHighlighted];
        [self setTitle:@"" forState:UIControlStateNormal];
        [self setTitle:@"" forState:UIControlStateHighlighted];
    }
}

+ (instancetype)button
{
    PushButton *button =
        [PushButton buttonWithType:UIButtonTypeCustom];

    // Set up the button alignment properties
    button.contentVerticalAlignment =
        UIControlContentVerticalAlignmentCenter;
    button.contentHorizontalAlignment =
        UIControlContentHorizontalAlignmentCenter;

    // Set the font and color
    [button setTitleColor:
        [UIColor whiteColor] forState:UIControlStateNormal];
    [button setTitleColor:
        [UIColor lightGrayColor] forState:UIControlStateHighlighted];
    button.titleLabel.font = [UIFont boldSystemFontOfSize:24.0f];

    // Set up the art
    [button setBackgroundImage:BASEGREEN
                      forState:UIControlStateNormal];
    [button setBackgroundImage:PUSHGREEN
                      forState:UIControlStateHighlighted];
    [button setTitle:@"On" forState:UIControlStateNormal];
    [button setTitle:@"On" forState:UIControlStateHighlighted];
    button.isOn = YES;

    // Add action. Client can add one too.
    [button addTarget:button action:@selector(toggleButton:)
    forControlEvents:UIControlEventTouchUpInside];

    return button;
}
```

## 多行按钮文本

按钮的 titleLabel 属性允许你修改标题属性，例如其字体和换行模式。这里，字体被设置为非常大的值（基本上确保文本需要换行才能正确显示），并与自动换行和居中对齐一起使用：

```
button.titleLabel.font = [UIFont boldSystemFontOfSize:36.0f];
[button setTitle:@"Lorem Ipsum Dolor Sit" forState:UIControlStateNormal];
button.titleLabel.textAlignment = UITextAlignmentCenter;
button.titleLabel.lineBreakMode = UILineBreakModeWordWrap;
```

默认情况下，按钮标签会从按钮的一端拉伸到另一端。这意味着文本可能会超出你可能想要的范围，甚至可能超出按钮美术资源的边缘。要解决此问题，你可以在自动换行模式下通过在文本中嵌入换行字面量（即 \n）来强制回车。这样你就可以控制按钮标题每行显示多少文本。

## 向按钮添加动画元素

使用按钮时，你可以创造性地将美术资源分层放置在按钮前面或后面。使用标准的 UIView 层次结构来完成此操作，并确保对任何可能遮挡按钮的视图禁用用户交互（setUserInteractionEnabled:NO）。图像视图内容会“透”到查看者面前，使你能够向按钮添加实时动画元素。

配方 2-1 中使用的示例美术资源是半透明的，让你可以试验这种方法。此配方的示例代码添加了可选的蝴蝶美术资源，你可以将其分层放在按钮后面并为其添加动画。

当你试图显示状态时，动画元素尤其有帮助，例如操作正在进行中。它们可以向用户传达按钮为何变得无响应，或对按下产生不同反应。例如，游戏中一个涡轮增强按钮在被轻按时可能会提供额外力量。动画视觉效果有助于用户识别功能的变化。

将美术资源和文本与按钮实现分离，可以在你的开发中发挥其他作用。将这些元素添加到原本空白的按钮后面或上面，使你能够根据预期部署本地化图形设计和措辞，而无需直接重新设计按钮。

## 向按钮添加额外状态

配方 2-1 创建了一个双状态按钮，为开和关状态提供视觉效果。有时，你可能希望实现具有更多易于区分状态的按钮。游戏提供了最常见的示例。许多开发者会实现通常展示


四种状态：锁定的关卡、已解锁但未游玩、已解锁且部分游玩，以及已解锁且已精通。

配方 2-1 使用一个简单的布尔切换（`isOn` 实例变量）来存储开/关状态，并根据该状态选择所使用的美术资源（在 `toggleButton` 方法中）。通过将状态存储为整数并为美术资源选择提供 switch 语句，你可以轻松扩展此示例，以支持更广泛的美术资源和按钮状态。

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 2 章对应的文件夹。

## 配方：为按钮响应添加动画

`UIControl` 实例不仅仅是 frame 和 target-action。所有控件都继承自 `UIView` 类。这意味着在处理控件时，你可以像使用标准视图一样使用 `UIView` 动画块。配方 2-2 构建了一个切换开关，每当用户触摸它时，它会放大自身，而当触摸离开控件时，它会恢复到原始大小。

此配方创建了一个更生动的交互元素，有助于将更多注意力集中在相关控件上。

### 注意

为了给你的实例增添一点亮点，请注意，按钮通过 `setAttributedTitleForState:` 支持精美的 `NSAttributedString` 值。本章后面将介绍的配方 2-4 使用此方法更新分段控件的文本颜色。

### 配方 2-2 向控件添加 UIView 动画块

```
-(void)zoomButton:(id)sender
{
    // Slightly enlarge the button
    [UIView animateWithDuration:0.2f animations:^
    {
        button.transform =
        CGAffineTransformMakeScale(1.0f, 1.0f);
    }
}
```

```
-(void)relaxButton:(id)sender
{
    // Return the button to its normal size
    [UIView animateWithDuration:0.2f animations:^
    {
        button.transform = CGAffineTransformIdentity;
    }
}
```

```
-(void)toggleButton:(UIButton *)button
{
    self.isOn = self.isOn;
    if (self.isOn == self.isOn)
    {
        [button setTitle:@"On" forState:UIControlStateNormal];
        [button setTitle:@"On" forState:UIControlStateHighlighted];
        [button setBackgroundImage:BASEGREEN
        forState:UIControlStateNormal];
        [button setBackgroundImage:PUSHGREEN
        forState:UIControlStateHighlighted];
    }
    else
    {
        [button setTitle:@"Off" forState:UIControlStateNormal];
        [button setTitle:@"Off" forState:UIControlStateHighlighted];
        [button setBackgroundImage:BASERED
        forState:UIControlStateNormal];
        [button setBackgroundImage:PUSHRED
        forState:UIControlStateHighlighted];
    }
    [self relaxButton:button];
}
+ (instancetype)button
{
    PushButton *button =
    [PushButton buttonWithType:UIButtonTypeCustom];
// Add actions
[button addTarget:button action:@selector(toggleButton:)
forControlEvents:UIControlEventTouchUpInside];
[button addTarget:button action:@selector(zoomButton:)
forControlEvents:UIControlEventTouchDown |
UIControlEventTouchDragInside |
UIControlEventTouchDragEnter];
[button addTarget:button action:@selector(relaxButton:)
forControlEvents:UIControlEventTouchDragExit |
UIControlEventTouchCancel |
UIControlEventTouchDragOutside];
return button;
}
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 2 章对应的文件夹。

## 配方：添加带有自定义滑块的滑块

UISlider 实例提供了一种控件，允许用户通过在左右两端之间滑动一个旋钮（称为其滑块）来选择值。你已经在“音乐”应用程序中见过滑块，其中 UISlider 类用于控制音量。

滑块值默认最小值为 0.0，最大值为 1.0，不过你可以轻松地在 IB 属性检查器中自定义这些值，或通过设置 minimumValue 和 maximumValue 属性来自定义。为了设置控件两端的样式，可以添加一对相关图像（minimumValueImage 和 maximumValueImage），以强化这些设置。例如，对于控制温度设置的滑块，你可能在一端显示雪人，在另一端显示一杯冒着热气的茶。

你还可以调整 minimumTrackTintColor、maximumTrackTintColor 和 thumbTintColor 属性，来设置滑块前后轨道的颜色以及滑块本身的颜色。在 iOS 7 中，将 minimumTrackTintColor 设置为 nil 会使滑块之前的区域默认使用父视图的 tint 颜色。其他属性在设置为 nil 时会恢复为默认颜色。

滑块的 continuous 属性控制滑块是否在用户拖动滑块时持续发送值更新。当设置为 NO（默认值为 YES）时，滑块仅在用户松开滑块时发送一个动作事件。

### 自定义 UISlider

除了设置最小值和最大值图像外，UISlider 类还允许你直接更新其滑块组件。你可以通过调用 setThumbImage:forState: 将滑块设置为任意你喜欢的图像。配方 2-3 利用此选项动态地即时构建滑块图像，如图 2-4 所示。指示气泡作为自定义构建的滑块的一部分，出现在用户手指上方。此气泡同时提供文本反馈（气泡内的数字）和图形反馈（气泡的色调反映滑块值，随着用户拖动从黑色变为白色）。

### 注意

在组合 UIView 时，iOS 会为视图的图层创建一个位图。使用自定义视图与使用自定义生成的位图之间的性能大致相同。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_90_0.png)

图 2-4 Core Graphics/Quartz 调用使此滑块的滑块图像能够根据当前滑块值变暗或变亮。滑块气泡内的文本反映了该值。（当用户滑动时，拉伸的图标会调整其大小以提供额外反馈，作为配方示例代码中 target-action 客户端的一个示例。）

这种动态构建的反馈可以基于任何类型的数据。你可以轻松地从板载传感器获取值，或像使用滑块时用户的指尖移动一样轻松地向互联网发起调用。无论你使用哪种实时更新方案，动态更新肯定会消耗大量图形资源——但它并不像你担心的那样昂贵。Core Graphics 调用速度很快，而滑块大小的图像所需的内存极小。

此特定配方为滑块分配了两个滑块图像。气泡仅在滑块处于使用状态时出现，即其 UIControlStateHighlighted 状态。在正常状态（即 UIControlStateNormal）下，仅出现较小的矩形滑块。用户可以点击滑块以查看当前设置。特定于上下文的反馈气泡模仿了标准 iOS 键盘上的字母高亮。

为了适应这些美术资源的变化，滑块会在每次手势的开始和结束时更新其 frame。在被触摸时（UIControlEventTouchDown），frame 的高度会扩展 60 像素。这个额外空间提供了足够的空间，以便在交互期间显示扩展后的滑块。

当手指从屏幕上移开时（UIControlEventTouchUpInside 或 UIControlEventTouchUpOutside），滑块会恢复到之前的尺寸。这将空间恢复给其他对象，确保除非用户直接触摸滑块，否则滑块不会被激活。

### 提高效率

配方 2-3 存储滑块的前一个值，以尽量减少 iOS 的整体计算负担。当滑块的值变化至少 0.1，即 10% 时，它会用新的自定义图像更新滑块。如果你愿意，可以省略此检查，并以完全实时更新的方式运行此配方。即使在第一代 iPod touch 设备上，这也能提供相当快的更新。在最近的 iPhone 和 iPad 上，它完全没有性能问题。

此配方还避免了滑块两端可能出现的任何问题——即滑块卡在 0.9 且无法正确更新到 1.0 的情况。在此配方中，针对高于 0.98 的值的硬编码变通方法通过强制更新来处理该特定情况。

### 配方 2-3 构建动态滑块手柄

```
/* Thumb.m */
// Create a thumb image using a grayscale/numeric level
UIImage *thumbWithLevel(float alevel)
{
    float INSET_AMT = 1.5f;
    CGRect baseRect = CGRectMake(0.0f, 0.0f, 40.0f, 100.0f);
    CGRect thumbRect = CGRectMake(0.0f, 40.0f, 40.0f, 20.0f);

    UIGraphicsBeginImageContext(baseRect.size);
    CGContextRef context = UIGraphicsGetCurrentContext();

    // Create a filled rect for the thumb
    [[UIColor darkGrayColor] setFill];
    CGContextAddRect(context, thumbRect);
    CGContextFillPath(context);

    // Outline the thumb
    [[UIColor whiteColor] setStroke];
    CGContextSetLineWidth(context, 2.0f);
    CGContextAddRect(context, thumbRect);
    CGContextSetRGBStrokeColor(context, 2.0f * INSET_AMT, 2.0f * INSET_AMT);
    CGContextStrokePath(context);
}

```



```objective-c
// Create a filled ellipse for the indicator
CGRect ellipseRect = CGRectMake(0.0f, 0.0f, 40.0f, 40.0f);
[[UIColor colorWithWhite:1.0f alpha:1.0f] setFill];
CGContextAddEllipseInRect(context, ellipseRect);
CGContextFillPath(context);
```

```objective-c
// Label with a number
NSString *numString = [NSString stringWithFormat:@"%0.0f", aLevel];
UIColor *textColor = (aLevel > 0.5F) ?
[UIColor blackColor] : [UIColor whiteColor];
UIFont *font = [UIFont fontWithName:@"Georgia" size:20.0f];
NSParagraphStyle *style =
[[NSParagraphStyle defaultParagraphStyle] mutableCopy];
style.lineBreakMode = NSLineBreakByCharWrapping;
style.alignment = NSTextAlignmentCenter;
NSDictionary *attr = [NSDictionary dictionaryWithObjectsAndKeys:
font, NSFontAttributeName,
style, NSParagraphStyleAttributeName,
textColor, NSForegroundColorAttributeName,
nil];
[numString drawInRect:CGRectInset(ellipseRect, 0.0f, 6.0f)
withAttributes:attr];
```

```objective-c
// Outline the indicator circle
[[UIColor grayColor] setStroke];
CGContextSetLineWidth(context, 3.0f);
CGContextAddEllipseInRect(context,
CGRectInset(ellipseRect, 2.0f, 2.0f));
CGContextStrokePath(context);
```

```objective-c
// Build and return the image
UIImage *theImage = UIGraphicsGetImageFromCurrentImageContext();
UIGraphicsEndImageContext();
return theImage;
}
```

```objective-c
// Return a base thumb image without the bubble
UIImage *simpleThumb() {
float INSET_AMT = 1.5f;
CGRect baseRect = CGRectMake(0.0f, 0.0f, 40.0f, 100.0f);
CGRect thumbRect = CGRectMake(0.0f, 40.0f, 40.0f, 20.0f);
UIGraphicsBeginImageContext(baseRect.size);
CGContextRef context = UIGraphicsGetCurrentContext();
// Create a filled rect for the thumb
[[UIColor darkGrayColor] setFill];
CGContextAddRect(context,
CGRectInset(thumbRect, INSET_AMT, INSET_AMT));
CGContextFillPath(context);

// Outline the thumb
[[UIColor whiteColor] setStroke];
CGContextSetLineWidth(context, 2.0f);
CGContextAddRect(context,
CGRectInset(thumbRect, 2.0f * INSET_AMT, 2.0f * INSET_AMT));
CGContextStrokePath(context);

// Retrieve the thumb
UIImage *theImage = UIGraphicsGetImageFromCurrentImageContext();
UIGraphicsEndImageContext();
return theImage;
}
```

```objective-c
/* CustomSlider.m */
// Update the thumb images as needed
// (void)updateThumb
{
    // Only update the thumb when registering significant changes
    if ((self.value < 0.98) &&
        (ABS(self.value - previousValue) < 0.1f)) return;

    // create a new custom thumb image for the highlighted state
    UIImage *customImg = thumbWithLevel(self.value);
    [self setThumbImage:customImg
        forState:UIControlStateHighlighted];
    previousValue = self.value;
}
```

```objective-c
// Expand the slider to accommodate the bigger thumb
// (void)startDrag:(UISlider *)aSlider
{
self.frame = CGRectInset(self.frame, 0.0f, -30.0f);
}
```

```objective-c
// At release, shrink the frame back to normal
// (void)endDrag:(UISlider *)aSlider
{
self.frame = CGRectInset(self.frame, 0.0f, 30.0f);
}
```

```objective-c
-(instancetype)initWithFrame:(CGRect)aFrame
{
self = [super initWithFrame:aFrame];
if (self)
{
    // Initialize slider settings
    previousValue = CGFLOAT_MIN;
    self.value = 0.0f;

    [self setThumbImage:simpleThumb()
        forState:UIControlStateNormal];

    // create the callbacks for touch, move, and release
    [self addTarget:self action:@selector(startDrag:)
        forControlEvents:UIControlEventTouchDown];
    [self addTarget:self action:@selector(updateThumb:)
        forControlEvents:UIControlEventValueChanged];
    [self addTarget:self action:@selector(valueChanged:)
        forControlEvents:UIControlEventTouchDragInside |
        UIControlEventTouchDragOutside];
}
return self;
}
```

```objective-c
+ (instancetype)slider
{
    CustomSlider *slider = [[CustomSlider alloc]
        initWithFrame:(CGRect){.size=CGSizeMake(200.0f, 40.0f)}];

    return slider;
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 2 章对应的文件夹。

## 配方：创建可两次点击的分段控件

UISegmentedControl 类提供了一个多按钮界面，用户可以在一组选项中选择一个。该控件提供两种使用样式（不要与 UISegmentedControlStyle 混淆，后者会改变控件 UI，并已在 iOS 7 中弃用）。在其正常的单选按钮样式模式下，按钮一旦被选中就会保持选中状态。用户可以点击其他按钮，但无法通过再次点击当前已选选项来生成新事件。另一种样式由 momentary 布尔属性提供，允许用户根据需要多次点击每个按钮，但不会存储当前选中项的状态。它不会提供高亮来指示最近一次选择。

配方 2-4 构建了一种混合方法。它允许用户看到当前选中的选项，并在需要时重新选择该选项。这不是分段控件通常的工作方式。不过，有时你希望在重新选择时生成新结果（如瞬时模式），同时在视觉上显示最近一次选择（如单选按钮模式）。

遗憾的是，创建这种所需行为的“显而易见”的解决方案并不奏效。你不能添加用于检测 UIControlEventTouchUpInside 的目标-动作对。UIControlEventValueChanged 是 UISegmentedControl 实例生成的唯一控件事件。（你可以通过为触摸事件添加目标-动作对来轻松自行测试。）

这里就需要用到子类化。基于 UISegmentedControl 创建一个能够响应第二次点击的新类相对简单。配方 2-4 定义了该类。其代码通过检测何时发生了触摸来工作，独立于从 UIControl 子类化的分段控件内部触摸处理器。

分段切换不受影响；当用户点击它们时，它们会继续更新并来回切换。与父类不同，对已经触摸过的分段的触摸会继续产生作用。在这种情况下，它们会请求对象的委托生成 performSegmentAction 方法。

不要像通常那样向分段控制器添加目标-动作对。由于所有触摸按下事件都会被检测，为值更改事件添加目标-动作会添加第二个回调，并且每次切换分段时都会触发两次。相反，应实现委托回调，并让对象委托处理更新。

### 第二次点击反馈

有了检测第二次点击的能力，就可以向用户提供重新选择的反馈，例如更改导航栏中的标题。另一种替代方案是修改分段控件中文本的属性。UIKit 的文本属性功能（首次在 iOS 5.x 中引入）为这一挑战提供了极佳的匹配。分段控件提供基于状态的可选属性。setTitleTextAttributes:forState: 方法让你可以引入一种仅限于选中分段的视觉效果。配方 2-4 使用该方法在第二次点击后将选中文本颜色从白色改为红色，并在用户选择另一个分段后重置该更改，如图 2-5 所示。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_96_0.png)

图 2-5 通过检测多次点击，你可以就分段控件上通常无法识别的操作向用户提供反馈。使用带属性字符串，可以装饰文本以进一步强调选择。

## 控件与属性

从 iOS 6 开始，许多 UIKit 类（包括文本字段、文本视图、标签、按钮和刷新控件）允许你为文本和标题属性分配带属性（Core Text 风格）的字符串：

```
[myButton setAttributedTitle:attributedString forState:UIControlStateNormal]
```

在 iOS 7 中，Apple 扩展了可配置的文本属性词汇，例如字体、颜色和阴影。可应用于带属性字符串中文本的属性完整列表可在 NSAttributedString 类参考中的“字符属性”部分找到。

对于分段控件和栏项，通过调用 setTitleTextAttributes:forState: 设置属性。使用可用的字典键和值传递属性字典，例如以下简写列表中的那些：


- NSFontAttributeName——提供一个 UIFont 实例。
- NSForegroundColorAttributeName——提供一个 UIColor 实例。
- NSShadowAttributeName——提供一个 NSShadow 实例，可用于指定阴影偏移、模糊半径和阴影颜色。
- NSUnderlineStyleAttributeName——提供一个 NSNumber 实例，用于包装所需的下划线数量。

例如，Recipe 2-4 将分段控件在其选中状态下的文本颜色设置为白色。每当该控件连续两次被选中时，文本颜色就会从白色变为红色。

### 配方 2-4 创建一个响应第二次点击的分段控件子类

```
@class SecondTapSegmentedControl;

@protocol SecondTapSegmentedControlDelegate <NSObject>
- (void) performSegmentAction: (SecondTapSegmentedControl *) aDTSC;
@end

@interface SecondTapSegmentedControl : UISegmentedControl
@property (nonatomic, weak)
    id <SecondTapSegmentedControlDelegate> tapDelegate;
@end

@implementation SecondTapSegmentedControl

- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    [super touchesEnded:touches withEvent:event];

    if (self.tapDelegate)
        [self.tapDelegate performSegmentAction:self];
}
@end
```

> 获取本配方的代码
> 
> 要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第 2 章对应的文件夹。

## 使用开关和步进器

`UISwitch` 对象提供了一个简单的开/关切换，让用户可以选择一个布尔值。开关对象包含一个单一的（可设置的）值属性，名为 `on`。该属性根据控件的当前状态返回 YES 或 NO。你可以通过直接更改属性值或调用 setOn:animated: 以编程方式更新开关的值，后者提供了一种为更改添加动画的方式：

```
- (void)didSwitch:(UISwitch *)theSwitch
{
    self.title = [NSString stringWithFormat:@"%@%@",
                  theSwitch.on ? @"On" : @"Off"];
}
```

```
- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    // Create the switch
    UISwitch *theSwitch = [[UISwitch alloc] init];
    // Trigger on value changes
    [theSwitch addTarget:self action:@selector(didSwitch:)
        forControlEvents:UIControlEventValueChanged];
    [self.view addSubview:theSwitch];
    // Initialize to "off"
    theSwitch.on = NO;
    self.title = @"Off";
}
```

在此示例中，当开关更新时，它会更改视图控制器的标题。IB 提供的用于处理开关的选项相对较少。你可以启用它并设置其初始值，但除此之外没有太多可自定义的内容。当用户调整开关时，它会产生一个值更改事件。

### 注意

不要将 UISwitch 实例命名为 switch。请记住，switch 是 C 语言的保留字；它用于条件语句。这个简单的疏忽曾让许多 iOS 开发者栽了跟头。

UIStepper 类为滑块和开关提供了一种替代方案。滑块提供连续的值范围，开关提供简单的布尔开/关选择；步进器则介于两者之间。其实例呈现一对按钮，一个标记为 –，另一个标记为 +。它们会迭代地递增或递减 value 属性。

通常你会希望为控件指定一个范围，方法是将其 minimumValue 和 maximumValue 设置为一些合理的边界，这样控件就能与实际应用功能（如音量、速度和其他可测量的量）更紧密地关联起来。你不必这样做，但很少有使用场景会希望允许用户输入无界的变量。你可以通过将 wraps 属性设置为 YES 来让步进器“循环”。当值超过最大值或低于最小值时，值会根据按下的按钮从最小值循环到最大值，或从最大值循环到最小值。

默认情况下，步进器会自动重复。也就是说，只要用户按住其中一个按钮，它就会持续变化。你可以通过将 autorepeat 属性设置为 NO 来禁用此功能。每次点击时值变化的量由 stepValue 属性控制。绝不要将 stepValue 设置为 0 或负数，否则会引发运行时异常。

你可以使用着色颜色属性和自定义图像来配置开关和步进器的界面。对于开关，这包括用于自定义着色的 onTintColor、tintColor 和 thumbTintColor 属性，以及用于自定义图像的 onImage 和 offImage 属性。UIStepper 包括 tintColor，以及分隔符、递增和递减图像，你可以按状态配置这些图像。

## 配方：子类化 UIControl

UIKit 提供了许多预构建控件，你可以直接在应用中使用它们。有按钮、开关、滑块等等。但为什么要止步于此呢？你不必局限于 Apple 提供的项目。为什么不创建自己的控件呢？

Recipe 2-5 演示了如何通过子类化 UIControl 从零开始构建新控件。此示例创建了一个简单的颜色选择器。它让用户通过在控件内触摸或拖动来选择颜色。当用户左右移动时，颜色会改变色相。上下移动则调整颜色的饱和度。颜色的亮度和 alpha 级别固定为 100%。

这是一个非常简单的控件，因为除了获取触摸的 x 和 y 坐标之外，几乎不涉及其他交互。它提供了一个基本示例，展示了子类化 UIControl 所涉及的大多数开发问题。

那么为什么要构建自定义控件呢？首先，你可以设置自己的设计风格。你放入界面的元素能够也应该与你的应用美学相匹配。如果 Apple 预构建的开关、滑块和其他 GUI 元素不能自然地融入你的界面，那么自定义构建的控件可以在不牺牲设计一致性的情况下满足应用的需求。

其次，你可以创建 Apple 未提供的控件。无论是通过滑动一系列星星来选择评分，还是从一组弹出式蜡笔中选择颜色，自定义控件都让你的应用能够与用户进行超越 SDK 中系统提供的按钮和开关的交互。通过子类化 UIControl，可以轻松构建独特而醒目的交互元素。

最后，自定义控件允许你添加无法直接或通过子类化访问的功能。只需相对较少的工作，你就可以从零开始构建自己的按钮和步进器，这意味着你可以完全按照自己的意愿调整它们的交互方式。

始终让你的自定义项目在视觉上区别于系统提供的项目。不要触犯 HIG 相关问题。当你确实使用了外观相似的项目时，你可能希望在向 App Store 提交应用时向 Apple 添加一条说明。要清楚地表明你创建了一个新类，而不是使用私有 API 或以不符合 App Store 安全要求的方式访问 Apple 的对象。即便如此，你也可能因为创建了可能“混淆”最终用户的项目而被拒绝。

### 创建控件

构建 `UIControl` 的过程通常涉及四个不同的步骤。正如 Recipe 2-5 所演示的，你首先通过子类化 `UIControl` 来创建一个新的自定义类。在该类中，你在初始化方法中布局控件的外观。接下来，你构建方法来跟踪和解释触摸，最后通过生成事件和视觉反馈来完成。

几乎所有控件都提供某种值。例如，开关有 `isOn`，滑块有浮点型的 `value`，文本字段提供 `text`。你在自定义控件中提供的值类型可以是任意的。它们可以是整数、浮点数、字符串，甚至是（如 Recipe 2-5 中那样）颜色。

在 Recipe 2-5 中，控件布局基本上是一个彩色矩形。更复杂的控件需要更复杂的布局，但即使是像这里所示的简单布局，也能提供连贯的最终用户体验所需的全部触摸交互空间和反馈。

### 跟踪触摸

`UIControl` 实例使用一组内置方法来处理触摸。这些方法使控件能够在触摸与控件对象交互的整个过程中跟踪触摸：

- `beginTrackingWithTouch:withEvent:`——当触摸进入控件边界时调用。
- `continueTrackingWithTouch:withEvent:`——当触摸保持在控件边界内时，通过重复调用跟踪触摸。
- `endTrackingWithTouch:withEvent:`——处理该事件的最后一次触摸。
- `cancelTrackingWithEvent:`——管理触摸取消。

通过在 `UIControl` 子类中实现这些方法中的任意或全部，来添加你的自定义控件逻辑。Recipe 2-5 使用 begin 和 continue 方法来定位用户触摸并跟踪它，直到触摸被抬起或以其他方式离开控件。

### 派发事件

控件使用 target-action 对来传达由事件触发的更改。当你构建新控件时，你必须决定你的对象将生成何种事件，并添加代码来触发这些事件。

通过调用 `sendActionsForControlEvents:` 为你的自定义控件添加派发功能。此方法让你可以向控件的 target 发送事件（例如 `UIControlEventValueChanged`）。控件通过向 `UIApplication` 单例发送消息来传递这些更新。正如 Apple 所指出的，应用程序充当所有消息的集中派发点。




无论你的类多么简单，都要确保你的控件词汇尽可能完整。你无法准确预见该类将来会如何使用。过度设计事件可为将来使用提供灵活性。配方 2-5 为毕竟非常简单的一个控件派发了一系列广泛的事件。

在何处派发事件在很大程度上取决于你最终构建的控件。例如，开关控件实际上只关心触摸抬起事件，也就是其值发生变化的时候。相比之下，滑动控件以触摸移动为中心，并且随着控件跟踪手指移动而需要持续更新。相应地调整你的编码，并注意在触摸周期的各个阶段呈现适当的视觉变化。

### 配方 2-5 构建自定义颜色控件

```
@implementation ColorControl
- (instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self)
    {
        self.backgroundColor = [UIColor grayColor];
    }
    return self;
}

- (void)updateColorFromTouch:(UITouch *)touch
{
    // Calculate hue and saturation
    CGPoint touchPoint = [touch locationInView:self];
    float hue = touchPoint.x / self.frame.size.width;
    float saturation = touchPoint.y / self.frame.size.height;

    // Update the color value and change background color
    self.value = [UIColor colorWithHue:hue
                         saturation:saturation brightness:1.0 alpha:1.0f];
    self.backgroundColor = self.value;
    [self sendActionsForControlEvents:UIControlEventValueChanged];
}

// Continue tracking touch in control
- (BOOL)continueTrackingWithTouch:(UITouch *)touch
          withEvent:(UIEvent *)event
{
    // Test if drag is currently inside or outside
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint(self.frame, touchPoint))
    {
        // Update color value
        [self updateColorFromTouch:touch];
        [self sendActionsForControlEvents:UIControlEventTouchDragInside];
    }
    else
    {
        [self sendActionsForControlEvents:UIControlEventTouchDragOutside];
    }
    return YES;
}

// Start tracking touch in control
- (BOOL)beginTrackingWithTouch:(UITouch *)touch
withEvent:(UIEvent *)event
{
    // Update color value
    [self updateColorFromTouch:touch];
    // Touch Down
    [self sendActionsForControlEvents:UIControlEventTouchDown];
    return YES;
}

// End tracking touch
- (void)endTrackingWithTouch:(UITouch *)touch
withEvent:(UIEvent *)event
{
    // Test if touch ended inside or outside
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint(self.bounds, touchPoint))
    {
        // Update color value
        [self updateColorFromTouch:touch];
        [self sendActionsForControlEvents:UIControlEventTouchUpInside];
    }
    else
    {
        [self sendActionsForControlEvents:UIControlEventTouchUpOutside];
    }
}

// Handle touch cancel
- (void)cancelTrackingWithEvent:(UIEvent *)event
{
    [self sendActionsForControlEvents:UIControlEventTouchCancel];
}
@end
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 2 章的文件夹。

## 配方：构建星级滑块

评分滑块允许用户通过拖动手指经过一组图像来为电影、软件等项目评分。这是基于触摸的界面中的常见任务，但简单的 UISlider 实例及其浮点值并不能很好地满足这一需求。相反，像配方 2-6 中构建的选择器那样，将用户的选择限制在一组离散元素上，产生一个介于零和所显示项目最大数量之间的有界整数值。当用户的手指触摸每颗星时，控件的值会更新，并触发相应事件，从而让你的应用程序可以像对待任何其他 UIControl 子类一样对待这个星级滑块。

美术资源是任意的。图 2-6 所示的示例使用星星，但没有理由把自己限制在星星上。使用任何你喜欢的美术资源，只要同时提供“开”和“关”图像即可。你可以考虑心形、菱形、笑脸等等。你可以轻松更新此配方，以在呈现之前提供星星的起始计数。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_103_0.png)

图 2-6 配方 2-6 创建了一个自定义星级滑块控件，在选择时让每颗星产生动画。一个简单的动画块使星星在控件值更新时放大再恢复。

除了简单的滑动之外，配方 2-6 还添加了动画元素。在达到新值后，会为最右侧的星星添加一个简单的动画块，使其放大再恢复，除了高亮视觉效果之外，还为用户提供生动的反馈。由于在实际使用中用户的手指位于星星上方，而不是图 2-6 所示的基于模拟器的截图中那样，动画使用夸张的变换来提供超出预期手指尺寸的反馈。这里美术资源相当小，缩放达到原始大小的 150%，但你可以轻松地在应用程序中调整这两者以符合你的需求。

除了极简的布局和反馈元素之外，配方 2-6 遵循与配方 2-5 相同的自定义 UIControl 子类方法，跟踪触摸的完整生命周期，并在适当的时候触发事件。此配方中用于添加星星元素和反馈所需的最少代码，展示了 UIControl 子类化实际上有多么简单。

### 配方 2-6 构建离散值星级滑块

```
@implementation StarSlider
- (instancetype)initWithFrame:(CGRect)aFrame
{
    self = [super initWithFrame:aFrame];
    if (self)
    {
        // Lay out five stars, with spacing between and at the ends
        float offsetCenter = WIDTH;
        for (int i = 1; i <= 5; i++)
        {
            UIImageView *imageView = [[UIImageView alloc]
                initWithFrame:CGRectMake(0.0f, 0.0f, WIDTH, WIDTH)];
            imageView.image = OFF_ART;
            imageView.center = CGPointMake(offsetCenter,
                self.intrinsicContentSize.height / 2.0f);
            offsetCenter += WIDTH * 1.5f;
            [self addSubview:imageView];
        }
    }
    // Place on a contrasting background
    self.backgroundColor =
        [UIColor colorWithWhite:0.0f alpha:0.25f];
    return self;
}
- (CGSize)intrinsicContentSize
{
    return CGSizeMake(WIDTH * 8.0f, 34.0f);
}
// Handle the value update for the touch point
- (void)updateValueAtPoint:(CGPoint)point
{
    int newValue = 0;
    UIImageView *changedView = nil;
    // Iterate through stars to check against touch point
    for (UIImageView *eachItem in [self subviews])
    {
        if (point.x < eachItem.frame.origin.x)
        {
            eachItem.image = OFF_ART;
        }
        else
        {
            changedView = eachItem; // last item touched
            eachItem.image = ON_ART;
            newValue++;
        }
    }

    // Handle value change
    if (self.value != newValue)
    {
        self.value = newValue;

        [self sendActionsForControlEvents:UIControlEventValueChanged];
    }

    // Animate the new value with a zoomed pulse
    [UIView animateWithDuration:0.15f
        animations:^{
            changedView.transform = CGAffineTransformMakeScale(1.5f, 1.5f);
        }
        completion:^(BOOL done) {
            [UIView animateWithDuration:0.1f
                animations:^{
                    changedView.transform = CGAffineTransformIdentity;
                }];
        }];
}

- (BOOL)beginTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Establish touch down event
    CGPoint touchPoint = [touch locationInView:self];
    [self sendActionsForControlEvents:UIControlEventTouchDown];

    // Calculate value
    [self updateValueAtPoint:touchPoint];

    return YES;
}

- (BOOL)continueTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Test if drag is currently inside or outside
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint(self.frame, touchPoint))
    {
        [self sendActionsForControlEvents:UIControlEventTouchDragInside];
    }
    else
    {
        [self sendActionsForControlEvents:UIControlEventTouchDragOutside];
    }
    // Calculate value
    [self updateValueAtPoint:[touch locationInView:self]];
    return YES;
}

- (void)endTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Test if touch ended inside or outside
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint(self.bounds, touchPoint))
    {
        [self sendActionsForControlEvents:UIControlEventTouchUpInside];
    }
    else
    {
        [self sendActionsForControlEvents:UIControlEventTouchUpOutside];
    }
}

- (void)cancelTrackingWithEvent:(UIEvent *)event
{
    // Cancelled touch
    [self sendActionsForControlEvents:UIControlEventTouchCancel];
}
@end
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 2 章的文件夹。

## 配方：构建触摸轮

下一个配方创建一个触摸轮，类似于旧款 iPod 上使用的触摸轮。触摸轮提供无限可滚动的输入。用户可以顺时针或逆时针旋转手指，对象的值会相应增加或减少。绕轮每完整转一圈（即遍历 360 度）对应 1.0 的值变化。顺时针变化

顺时针变化为正；逆时针变化为负。每次触摸时该值都会累加，但可以重置；只需将控件的 value 属性重新赋值为 0.0。此属性不是 UIControl 实例的标准组成部分，尽管许多控件都使用值。

此配方通过从控件中心投射向量来计算用户变化。代码在手指移动时累加角度差，并相应地更新当前值。例如，绕触摸轮转三圈会根据移动方向在当前值上加 3 或减 3。

配方 2-7 中定义的这个基本轮控件跟踪触摸旋转，但除此之外几乎不做其他事情。最初的 iPod 滚动轮提供五个点击点：中心圆以及轮子的四个基本方位点。添加点击支持以及相关的类似按钮的事件支持（针对 UIControlEventTouchUpInside）留给你作为练习。

### 配方 2-7 构建触摸轮控件

```objc
@implementation ScrollWheel

// Layout the wheel
// (instancetype)initWithFrame:(CGRect)aFrame
{
    self = [super initWithFrame:aFrame];
    if (self)
    {
        // This control uses a fixed 200x200 sized frame
        CGRect f;
        f.origin = aFrame.origin;
        f.size = self.intrinsicContentSize;
        self.frame = f;

        // Add the touch wheel art
        UIImageView *imageView = [[UIImageView alloc]
        initWithImage:[UIImage imageNamed:@"wheel.png"]];
        [self addSubview:imageView];
    }
    return self;
}

- (BOOL)beginTrackingWithTouch:(UITouch *)touch
withEvent:(UIEvent *)event
{
    CGPoint point = [touch locationInView:self];

    // Center point of view in own coordinate system
    CGPoint centerPt = CGPointMake(self.bounds.size.width / 2.0f,
    self.bounds.size.height / 2.0f);

    // First touch must touch the gray part of the wheel
    if ([pointInsideRadius:point, centerPt.x, centerPt]) return NO;
    if ([pointInsideRadius:point, 30.0f, centerPt]) return NO;

    // Set the initial angle
    self.theta = getAngle([touch locationInView:self], centerPt);

    // Establish touch down
    [self sendActionsForControlEvents:UIControlEventTouchDown];
    return YES;
}

- (CGSize)intrinsicContentSize
{
    return CGSizeMake(200, 200);
}

- (BOOL)continueTrackingWithTouch:(UITouch *)touch
withEvent:(UIEvent *)event
{
    CGPoint point = [touch locationInView:self];
    // Center point of view in own coordinate system
    CGPoint centerPt = CGPointMake(self.bounds.size.width / 2.0f,
    self.bounds.size.height / 2.0f);
    // Touch updates
    if ([CGRectContainsPoint:self.bounds, point])
    [self sendActionsForControlEvents:
    UIControlEventTouchDragInside];
    else
    [self sendActionsForControlEvents:
    UIControlEventTouchDragOutside];
    // Float outside too far, with boundary of 50 pixels?
    if ([pointInsideRadius:point, centerPt.x + 50.0f, centerPt])
    return NO;
    float newtheta = getAngle([touch locationInView:self], centerPt);
    float dtheta = newtheta - self.theta;
    // correct for edge conditions
    int ntimes = 0;
    while ((ABS(dtheta) > 300.0f) && (ntimes++ < 4))
    {
        if (dtheta > 0.0f) {
            dtheta -= 360.0f;
        } else {
            dtheta += 360.0f;
        }
    }

    // Update current values
    self.value -= dtheta / 360.0f;
    self.theta = newtheta;

    // Send value changed alert
    [self sendActionsForControlEvents:UIControlEventValueChanged];

    return YES;
}

- (void)endTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event {
    // Test if touch ended inside or outside
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint(self.bounds, touchPoint)) {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpInside];
    } else {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpOutside];
    }
}

- (void)cancelTrackingWithEvent:(UIEvent *)event {
    // Cancel
    [self sendActionsForControlEvents:UIControlEventTouchCancel];
}

@end
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 2 章对应的文件夹。

## 配方：创建拉动控件

想象屏幕顶部有一根绳子。用力拉动它，它就会通过控件 target-action 机制敲响铃铛或以其他方式触发某种事件。例如，它可以展开一个次级视图、开始下载或开始视频播放。配方 2-8 构建一个类似丝带的控件。当交互（必须从“丝带”上方开始）向下拉动足够远以触发请求时，控件会更新客户端。之后丝带会自行卷回，为下一次交互做准备。

图 2-7 展示了此配方构建的控件，在此例中它附加在次级视图的底部。拉动会将视图带入到位，完成后将其移出屏幕。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_110_0.png)

图 2-7 丝带控件必须被拉动至少一段距离才会触发并卷回。每次成功都会向其 target-action 客户端发送值更改消息。

### 可发现性

在此配方中，让丝带交互可被发现是一项特别的挑战。用户可能不会立即将一个悬挂的红色形状与一个他们可以操作的控件联系起来。

开发者 Matthijs Hollemans 建议采用一种简单的方法来解决这一挑战。在用户与丝带交互之前，它会轻微摆动几次，每次摆动之间间隔几秒。摆动会吸引用户注意控件的性质，一旦用户正确掌握了控件样式，摆动就会停止。系统偏好设置可以覆盖重复应用使用时的此行为：¹

```objc
- (void)wiggle
{
    if (wiggleCount++ > 3) return;

    // Wiggle slightly
    [UIView animateWithDuration:0.25F animations:^{ 
        pullImageView.center = CGPointMake(
            pullImageView.center.x,
            pullImageView.center.y + 10.0F);
    } completion:^(BOOL finished){
        [UIView animateWithDuration:0.25F animations:^{
            pullImageView.center = CGPointMake(
                pullImageView.center.x,
                pullImageView.center.y - 10.0F);
        }];
    }];
}

// Repeat until the count is overridden or it wiggles 3 times
[self performSelector:@selector(wiggle)
        withObject:nil afterDelay:4.0F];
}
```

添加基于加速度计的运动是另一种将用户注意力吸引到不明显交互控件上的方法。开发者 Charles Choi 建议让丝带对设备运动做出轻微响应，为增强控件的可发现性提供了一种替代机制。

随着 iOS 7 引入运动效果，此类交互的实现已通过新的声明式 API 得到极大简化。如清单 2-1 所示，运动效果允许将设备中的加速度计事件与 UIKit 对象中的值关联起来。只需创建一个 `UIMotionEffect` 子类的实例（`UIInterpolatingMotionEffect` 是目前唯一由系统提供的选项），设置要在视图上修改的 `keyPath`，并将运动效果实例与目标视图关联起来。

### 清单 2-1 添加运动效果

```objc
-(void)startMotionEffects
{
    UIInterpolatingMotionEffect *motionEffectX =
    [[UIInterpolatingMotionEffect alloc]
     initWithKeyPath:@"center.x"
     type:UIInterpolatingMotionEffectTypeTiltAlongHorizontalAxis];
    UIInterpolatingMotionEffect *motionEffectY =
    [[UIInterpolatingMotionEffect alloc]
     initWithKeyPath:@"center.y"
     type:UIInterpolatingMotionEffectTypeTiltAlongVerticalAxis];
    motionEffectX.minimumRelativeValue = @-15.0;
    motionEffectX.maximumRelativeValue = @15.0;
    motionEffectY.minimumRelativeValue = @-15.0;
    motionEffectY.maximumRelativeValue = @15.0;
    motionEffectsGroup = [[UIMotionEffectGroup alloc] init];
    [motionEffectsGroup setMotionEffects:@[
    motionEffectX, motionEffectY]];
    [pullImageView addMotionEffect:motionEffectsGroup];
}
```

从 Apple 本身汲取灵感。Apple 在整个 iOS 中集成了可发现性提示，例如使用“滑动解锁”文本，通过简单动画提示如何滑动以及滑动什么。

### 测试触摸

配方 2-8 以两种方式限制交互。首先，用户必须触摸丝带美术资源内部才能开始交互。如果用户触摸丝带以外的任何位置，触摸会穿透，控件不会响应它，即使触摸可能始于控件的 frame 上方。其次，配方会针对丝带位图进行测试，以确保触摸始于美术资源的实心（非透明）部分。如图 2-7 所示，美术资源底部出现一个缺口。该缺口内的触摸不会启动跟踪序列。配方将触摸位置与美术资源中的像素进行比较。如果美术资源的透明度（alpha 级别）低于 85（约 67% 透明），触摸将无法与丝带连接。

此配方提供的示例代码不会测试拉伸后的美术资源。它假定美术资源与屏幕呈现之间是一对一关系。因此，如果你选择以任何方式调整此控件的大小，就必须放弃透明度测试，或将其调整为适用于拉伸后的美术资源。

一旦跟踪开始，美术资源会跟随触摸移动，随用户手指向上或向下拖动。在此配方中，如果此移动距离超过 75 点，控件就会触发。它会向客户端发送值更改事件。严格来说，此控件没有“值”，但 touch up inside 似乎与控件的操作方式不太匹配。




达到触发点后，继续跟踪方法返回 NO，表示跟踪已完成，控件已完成此次交互的所有工作。如果触摸轨迹未超过阈值，或用户在未达到该点的情况下停止交互，控件会将其图形滚回起始点。这会重置视觉呈现，使其为下一次交互做好准备。

### 配方 2-8 构建可拖动的丝带控件

```objective-c
- (BOOL)beginTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Establish touch down event
    CGPoint touchPoint = [touch locationInView:self];
    CGPoint ribbonPoint = [touch locationInView:pullImageView];

    // Find the data offset in the image
    Byte *bytes = (Byte *)ribbonData.bytes;
    uint offset = alphaOffset(ribbonPoint.x, ribbonPoint.y,
                              pullImageView.bounds.size.width);

    // Test for containment and alpha value to disallow touches
    // outside the ribbon and inside the notched area
    if (CGRectContainsPoint(pullImageView.frame, touchPoint) &&
        (bytes[offset] > 85))
    {
        [self sendActionsForControlEvents:UIControlEventTouchDown];
        touchDownPoint = touchPoint;
        return YES;
    }

    return NO;
}

- (BOOL)continueTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Once the user has interacted, don't wiggle any more
    wiggleCount = CGFLOAT_MAX;

    // Test for inside/outside touches
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint(self.frame, touchPoint))
    {
        [self sendActionsForControlEvents:
         UIControlEventTouchDragInside];
    }
    else
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchDragOutside];
    }

    // Adjust art based on the degree of drag
    CGFloat dy = MAX(touchPoint.y - touchDownPoint.y, 0.0f);
    dy = MIN(dy, self.bounds.size.height - 75.0f);
    pullingView.frame = CGRectMake(10.0f,
        dy + 75.0f - ribbonImage.size.height,
        ribbonImage.size.width, ribbonImage.size.height);

    // Detect if travel has been sufficient to trigger everything
    if (dy > 75.0f) {
        // It has. Play a click, trigger the callback, and roll
        // the view back up.
        [self playClick];
        [UIView animateWithDuration:0.3f animations:^{
            pullingView.frame = CGRectMake(10.0f,
                75.0f - ribbonImage.size.height,
                ribbonImage.size.width,
                ribbonImage.size.height);
        } completion:^(BOOL finished) {
            [self sendActionsForControlEvents:
                UIControlEventValueChanged];
        }];
        // No more interaction needed or allowed
        return NO;
    }

    // Continue interaction
    return YES;
}

- (void)endTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Test if touch ended inside or outside
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint(self.bounds, touchPoint))
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpInside];
    }
    else
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpOutside];
    }
    // Roll back the ribbon, regardless of where the touch ended
    [UIView animateWithDuration:0.3f animations:^{
        pullImageView.frame = CGRectMake(10.0f,
            75.0f - ribbonImage.size.height,
            ribbonImage.size.width, ribbonImage.size.height);
    }];
}

// Handle cancelled tracking
- (void)cancelTrackingWithEvent:(UIEvent *)event
{
    [self sendActionsForControlEvents:UIControlEventTouchCancel];
}
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 2 章的文件夹。

## 配方：构建自定义锁控件

我们在完成此 Cookbook 上一版本后，为一次会议创建了您在图 2-8 中看到的锁控件。当时，许多人要求将此配方收录到下一版本中。从 `UIControl` 的角度来看，构建它出乎意料地容易。它由四个元素组成：背景、锁图像（成功时会切换到解锁版本）、拖动轨道和滑块。

配方 2-9 显示了创建此控件行为的代码。在此配方中，交互具有宽裕的余量。在轨道及其滑块 20 点以内的触摸被视为有效点击。此控件相当简朴，额外的空间（大约标准指尖大小的一半）允许更自信地访问控件。

同样，用户只需拖动大约 75% 的距离即可完成操作。再次，此余量确认用户有意进行完全解锁，但不需要令人沮丧的精确度。花了一些调整和用户测试才把“弹性”调好：释放滑块后，如果未完成成功拖动，它会被拉回左侧。我们最终使用了半秒钟，比大多数界面变化通常所需的时间稍长。作为比较，键盘通常在三分之一秒内出现。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_116_0.png)

图 2-8 当用户成功滑过至少四分之三的距离后，此简单锁控件会解锁并自行移除。

### 配方 2-9 创建锁控件

```objective-c
- (BOOL)beginTrackingWithTouch:(UITouch *)touch
            withEvent:(UIEvent *)event
{
    // Test touches for start conditions
    CGPoint touchPoint = [touch locationInView:self];
    CGRect largeTrack =

    CGRectInset(trackView.frame, -20.0f, -20.0f);
    if (!CGRectContainsPoint(largeTrack, touchPoint))
        return NO;

    touchPoint = [touch locationInView:trackView];
    CGSize largeThumb =

    CGRectInset(thumbView.frame, -20.0f, -20.0f);
    if (!CGRectContainsPoint(largeThumb, touchPoint))
        return NO;

    // Begin tracking
    [self sendActionsForControlEvents:UIControlEventTouchDown];
    return YES;
}

- (BOOL)continueTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Stayed too far out?
    CGPoint touchPoint = [touch locationInView:self];
    CGRect largeTrack =
    CGRectInset(trackView.frame, -20.0f, -20.0f);
    if (!CGRectContainsPoint(largeTrack, touchPoint))
    {
        // Reset on failed attempt
        [UIView animateWithDuration:0.2f animations:^{
            NSLayoutConstraint *constraint = [trackView constraintNamed:THUMB_POSITION_TAG];
            constraint.constant = 0;
            [trackView layoutIfNeeded];
        }];
        return NO;
    }

    // Track the user movement by updating the thumb
    touchPoint = [touch locationInView:trackView];
    [UIView animateWithDuration:0.0f animations:^{
        NSLayoutConstraint *constraint = [trackView constraintNamed:THUMB_POSITION_TAG];
        constraint.constant = touchPoint.x;
        [trackView layoutIfNeeded];
    }];
    return YES;
}

- (void)endTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Test if touch ended with unlock
    CGPoint touchPoint = [touch locationInView:trackView];
    if (touchPoint.x > trackView.frame.size.width * 0.75f)
    {
        // Complete by unlocking
        _value = 0;
        self.userInteractionEnabled = NO;
        [self sendActionsForControlEvents:
            UIControlEventValueChanged];

        // Fade away and remove
        [UIView animateWithDuration:0.5f animations:^{
            self.alpha = 0.0f;
        } completion:^(BOOL finished) {
            [self removeFromSuperview];
        }];
    }
    else
    {
        // Reset on failed attempt
        [UIView animateWithDuration:0.2f animations:^{
            NSLayoutConstraint *constraint = [trackView constraintNamed:THUMB_POSITION_TAG];
            constraint.constant = 0;
            [trackView layoutIfNeeded];
        }];
    }

    if (CGRectContainsPoint(trackView.bounds, touchPoint))
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpInside];
    }
    else
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpOutside];
    }
}

- (void)cancelTrackingWithEvent:(UIEvent *)event
{
    [self sendActionsForControlEvents:
        UIControlEventTouchCancel];
}
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 2 章的文件夹。




## 添加页面指示器控件

UIPageControl 类提供了一排圆点，用于指示多页视图中当前显示的是哪一项。SpringBoard 主屏幕底部的那些圆点就是这类控件在实际应用中的一个例子。遗憾的是，UIPageControl 类在实际使用中令人失望。它的实例操作起来很别扭，难以点按，而且通常会让用户感到厌烦。因此在使用它时，一定要添加备用的导航选项，让这个页面控件更多地充当指示器，而不是一个真正的控件。

图 2-9 展示了一个包含三页的页面控件。点按高亮色的当前页指示器左侧或右侧会触发 UIControlEventValueChanged 事件，从而启动你设置为该控件动作的任何方法。你可以通过调用 currentPage 查询控件的新值，并通过调整 numberOfPages 属性来设置可用页数。SpringBoard 将表示页面的圆点数量限制为九个，但你的应用程序可以使用更大的数字，尤其是在横屏模式下。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_119_0.png)

图 2-9 UIPageControl 类为多页展示提供了一种可交互的指示器。点按活动圆点的左侧或右侧可以让用户选择新的页面——至少理论上是这样。该页面控件难以点按，需要用户极高的精确度，而且响应性能很差。

## 示例：图片画廊查看器

示例 2-10 使用一个 UIScrollView 实例来显示多张图片，如图 2-10 所示。用户可以通过滑动手势浏览图片，页面指示器会相应地更新。同样，用户可以点按页面控件，滚动视图会将所选页面动画滚动到位。这种双向关系是通过给页面控件添加 target-action 回调、给滚动视图添加委托回调而建立的。每个回调都会更新另一个对象，从而在两者之间形成紧密的耦合。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_120_0.png)

图 2-10 在 iOS 7 中，内容至上。唯一可见的界面元素包括页面控件和 iOS 状态栏，二者都覆盖在内容之上。

使用 UIPageControl 时常见的一个错误是没有把控件做得足够宽，以便在圆点左右两侧创建用户导航点按区域。页面控件的内在尺寸与可见尺寸非常接近，这严重限制了这些点按区域。如果只把控件居中而不扩展其宽度，就会得到一个在导航中非常难以使用的页面控件。除非这种交互会与其他触摸元素冲突，否则应通过 Auto Layout 约束或适当设置 frame，把页面控件扩展到其父视图的宽度。

iOS 7 的设计理念以内容为首要焦点，UI 装饰则受到严格限制。画廊中的图片充分利用了全部屏幕空间，包括状态栏下方的区域。恰如其分的是，iOS 状态栏不再允许半透明或不透明样式，只允许透明，提供了两种样式，用于在浅色和深色内容上切换状态栏。通过在视图控制器上返回一个 UIStatusBarStyle 的 preferredStatusBarStyle 方法中改变状态栏样式。

状态栏样式和页面指示器的着色可以修改，以便更好地适配底层的图片，可以依据图片的平均颜色或类似的度量标准。这种进阶处理就留给你作为练习。

### 注意

UIScrollView 的实现给使用 Auto Layout 排布 UI 元素带来了独特的挑战。Apple 提供了技术说明 TN2154（http://developer.apple.com/library/ios/#technotes/tn2154/_index.html），其中描述了两种方法。示例 2-10 使用的是混合方法。Auto Layout 将在第 5 章“视图约束”中更详细地讨论。

### 示例 2-10 图片画廊查看器

```
@implementation TestBedViewController

{
    PagedImageScrollView *scrollView;
    UIPageControl *pageControl;
}

- (UIStatusBarStyle)preferredStatusBarStyle
{
    return UIStatusBarStyleLightContent;
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor blackColor];
    self.navigationController.navigationBarHidden = YES;

    scrollView = [[PagedImageScrollView alloc] init];
    scrollView.delegate = self;
    [self.view addSubview:scrollView];
    PREPCONSTRAINTS(scrollView);
    ALIGN_VIEW_LEFT(self.view, scrollView);
    ALIGN_VIEW_RIGHT(self.view, scrollView);
    ALIGN_VIEW_TOP(self.view, scrollView);
    ALIGN_VIEW_BOTTOM(self.view, scrollView);
    scrollView.images = @[[UIImage imageNamed:@"bird"],
                           [UIImage imageNamed:@"ladybug"],
                           [UIImage imageNamed:@"flowers"],
                           [UIImage imageNamed:@"sheep"]];

    pageControl = [[UIPageControl alloc] init];
    pageControl.numberOfPages = scrollView.images.count;
    pageControl.currentPage = 0;
    pageControl.pageIndicatorTintColor = [UIColor grayColor];
    pageControl.currentPageIndicatorTintColor =
    [UIColor redColor];
    [pageControl addTarget:self
                      action:@selector(handlePageControlChange:)
            forControlEvents:UIControlEventValueChanged];
    [self.view addSubview:pageControl];
    PREPCONSTRAINTS(pageControl);
    ALIGN_VIEW_LEFT(self.view, pageControl);
    ALIGN_VIEW_RIGHT(self.view, pageControl);
    ALIGN_VIEW_BOTTOM_CONSTANT(self.view, pageControl, -20);
}

// Update the scrollView after page control interaction
// -(void)handlePageControlChange:(UIPageControl *)sender
{
    CGFloat offset =
    scrollView.frame.size.width * pageControl.currentPage;
    [scrollView setContentOffset:CGPointMake(offset, 0)
                     animated:YES];
}

// Update the page control after scrolling
// -(void)scrollViewDidEndDecelerating:(id)sender
{
    CGFloat distance = scrollView.contentOffset.x /
    scrollView.contentSize.width;
    NSInteger page = distance * pageControl.numberOfPages;
    pageControl.currentPage = page;
}

@end
```

### 获取本示例的代码

要找到本示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 2 章对应的文件夹。

## 构建工具栏

如果你为自己准备了一些便捷宏定义，那么在代码中定义和布局工具栏就很容易。下面的宏为四种可用样式的项目返回正确的 bar button item，如果你在代码中需要更多的控制选项，也可以轻松地对它们进行改造。这些宏是为自动引用计数（ARC）而设计的。如果你使用手动保留释放（MRR）开发，请务必用适当的 autorelease 调用来改造它们：

```
#define BARBUTTON(TITLE, SELECTOR) [[UIBarButtonItem alloc] \
initWithTitle:TITLE style:UIBarButtonItemStylePlain \
target:self action:SELECTOR]
#define IMAGEBUTTON(IMAGE, SELECTOR) [[UIBarButtonItem alloc] \
initWithImage:IMAGE style:UIBarButtonItemStylePlain \
target:self action:SELECTOR]
#define SYSTEMSYSTEMBUTTON(ITEM, SELECTOR) [[UIBarButtonItem alloc] \
initWithBarButtonSystemItem:ITEM \
target:self action:SELECTOR]
#define CUSTOMBARBUTTON(VIEW) [[UIBarButtonItem alloc] \
initWithCustomView:VIEW]
```

这些样式分别是文本项、图像项、系统项和自定义视图项。每个宏都提供了一个可以放入 UIToolbar 的 UIBarButtonItem。清单 2-2 演示了这些宏的实际用法，展示了如何添加每种样式，包括间隔符。你甚至可以向工具栏添加自定义视图，就像清单 2-2 所做的那样。它把一个 UISwitch 实例作为其中一个 bar button item 插入，如图 2-11 所示。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_123_0.png)

图 2-11 自定义工具栏项可以包含诸如这个开关之类的视图。

固定间隔的 bar button item 是唯一一个你需要超越这些便捷宏的情形。你必须设置该项的 width 属性来定义该项占据多少空间。这里有几点最后的提示：

-   固定间隔可以具有宽度。在所有 UIBarButtonItems 中，只有 UIBarButtonSystemItemFixedSpace 项可以被赋予宽度。因此，先创建间隔符项，设置其宽度，然后再把它添加到你的 items 数组中。




- 使用单个弹性空白（flexible space）来实现左对齐或右对齐。在条目列表的开头添加一个 UIBarButtonSystemItemFlexibleSpace，可将其余所有条目右对齐；在末尾添加一个则左对齐。使用两个——一个在开头、一个在末尾——即可实现居中对齐。

- 考虑缺失条目的情况。当因上下文需要隐藏某个栏按钮条目时，如果你没有使用布局约束，不要仅仅用弹性空白来去掉该条目。相反，应当用一个与条目原始尺寸相匹配的固定宽度空白来替换它。这样做可以保持布局不变，使该条目消失前后其他所有图标都停留在相同位置。

- 导航栏支持多个条目。导航栏及其导航项允许你添加栏按钮条目数组。你可以通过添加条目数组而非直接添加工具栏来营造工具栏效果（例如 self.navigationItem.rightBarButtonItems = anArray）。此处列出的所有工具栏提示，包括弹性间隔符，同样适用于导航项的布局。

### 清单 2-2 在代码中创建工具栏

```
@implementation TestBedViewController
- (void)action
{
    // no action actually happens
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];
}

- (void)viewDidLoad
{
    [super viewDidLoad];
    UIToolbar *tb = [[UIToolbar alloc] init];
    [self.view addSubview:tb];
    PREPCONSTRAINTS(tb);
    ALIGN_VIEW_BOTTOM(self.view, tb);
    ALIGN_VIEW_LEFT(self.view, tb);
    ALIGN_VIEW_RIGHT(self.view, tb);
    NSMutableArray *tbItems = [NSMutableArray array];

    // Set up the items for the toolbar
    [tbItems addObject:
     BARBUTTON(@"Title", @selector(action))];
[tbItems addObject:
    SYSBARBUTTON([UIBarButtonSystemItemFlexibleSpace,
    nil]);

[tbItems addObject:
    SYSBARBUTTON([UIBarButtonSystemItemAdd,
    @selector(action)]);

[tbItems addObject:
    SYSBARBUTTON([UIBarButtonSystemItemFlexibleSpace,
    nil]);

[tbItems addObject:
    IMGBARBUTTON([UIImage imageNamed:@"star.png"],
    @selector(action)]);

[tbItems addObject:
    SYSBARBUTTON([UIBarButtonSystemItemFlexibleSpace,
    nil]);

[tbItems addObject:
    CUSTOMBARBUTTON([[UISwitch alloc] init]);

[tbItems addObject:
    SYSBARBUTTON([UIBarButtonSystemItemFlexibleSpace,
    nil]);

[tbItems addObject:
    IMGBARBUTTON([UIImage imageNamed:@"moon.png"],
    @selector(action)]);

tbItems = tbItems;
}
@end
```

## 小结

本章介绍了许多与应用程序中的控件进行交互并充分发挥其作用的方法。在继续阅读下一章之前，请先思考以下几点：

- 某个条目属于 UIControl 类，并不意味着你不能像对待 UIView 那样对待它。给它添加子视图、调整它的大小、让它动起来、在屏幕上移动它，或者给它打上标签以便日后使用。

- Core Graphics 和 Quartz 2D 让你可以按需构建视觉元素。将 SDK 类带来的便捷与一点实时的惊艳效果结合起来，为你的展示增添冲击力。

- 使用属性字符串和 UIKit 属性字典来自定义控件的文本特性。根据你的设计需要，选择字体、行与段落样式、颜色、阴影等等。

- 如果 iOS SDK 没有提供你需要的控件，可以考虑改造现有控件，或者从零开始构建一个新控件。

- Apple 提供了顶尖的 UI 卓越范例。在创建新的交互样式时，可以考虑模仿 Apple 的示例，例如添加确认按钮来保护删除操作。

- IB 并不总能提供创建界面的最佳方案。对于工具栏，使用 Xcode 可能比在 IB 中手动逐个定制元素更省时间。

# 向用户发出提醒

有时，你需要吸引用户的注意。可能有新数据到达，或者某些状态发生了变化。你可能想告诉用户，在接下来发生任何事情之前还需要等待——或者等待已经结束，是时候回来并集中注意力了。iOS 提供了许多向用户发出这类提示的方式：从警告框和进度条到音频提示音。本章将介绍如何把这些提示构建到你的应用程序中，并扩展你的用户提醒词汇表。你会看到展示这些类的实际案例，并了解如何确保用户在恰当的时机集中注意力。

## 通过警告框直接与用户对话

警告框会与用户“对话”。UIAlertView 和 UIActionSheet 类的成员会弹出或滚动出现在其他视图之上，以传递它们的消息。这些轻量级类为你的应用增添了双向对话能力。警告框在视觉上向用户“说话”，并能促使用户作出回应。你呈现警告框，获得用户的确认，然后关闭警告框以继续执行其他任务。

如果你认为警告框不过是一条附带“好”按钮的消息，那就再想想吧。警告框对象提供了难以置信的灵活性。你可以构建进度指示器、允许文本输入、进行查询等等。在本章的示例方案中，你会看到如何创建各种各样的实用警告框，并将其用于你自己的程序，既包括系统提供的警告框，也包括一些自定义的警告框。

## 构建简单的警告框

要创建警告框，先分配一个 UIAlertView 对象。用一个标题和一个按钮标题数组来初始化它。标题是 NSString，按钮标题也是 NSString。在按钮数组中，每个字符串代表一个应当显示的按钮。

此处展示的方法片段创建并显示了最简单的警告框场景。它显示一条带单个“好”按钮的消息。该警告框不涉及委托或回调，因此当用户轻点某个按钮时它的生命周期就结束了：

```
- (void)showAlert: (NSString *)theMessage
{
    UIAlertView *av = [[UIAlertView alloc] initWithTitle:@"Title"
        message:theMessage
        delegate:nil
        cancelButtonTitle:@"OK"
        otherButtonTitles:nil];
    [av show];
}
```

通过把按钮作为 otherButtonTitles: 的参数引入来添加按钮。务必用 nil 结束你任意长度的按钮列表。添加 nil 会告诉方法你的列表在哪里结束。下面的片段创建了一个带三个按钮（Cancel、Option 和 OK）的警告框。由于这段代码没有创建委托，因此无法取回该警告框并判断这三个按钮中被轻点的是哪一个：警告框会一直显示直到用户轻点，然后自动关闭，不再产生任何进一步效果。

```
- (void)showAlert: (NSString *)theMessage
{
    UIAlertView *av = [[UIAlertView alloc] initWithTitle:@"Title"
        message:theMessage
        delegate:nil
        cancelButtonTitle:@"Cancel"
        otherButtonTitles:@"Option", @"OK", nil];
    [av show];
}
```

在处理警告框时，空间十分宝贵。添加超过两个按钮会使警告框以多行模式显示。图 3-1 展示了一对警告框，分别呈现两按钮（并排显示）和三按钮（逐行显示）的样式。将你在任何时候添加的警告框按钮数量限制在不超过三到四个。按钮越少效果越好；一个或两个最为理想。如果你需要使用更多按钮，可以考虑使用本章后面讨论的操作表（action sheet）对象，而不是警告框视图。

UIAlertView 对象提供简单的“默认”按钮高亮。这些高亮取决于按钮的数量，如图 3-1 所示。两按钮警告框会高亮最右侧的按钮，它由警告框初始化时唯一的 otherButtonTitles 定义。对于按钮多于两个的警告框，底部按钮会被高亮，这通常由 cancelButtonTitle 表示。如果你没有提供，则最后一个按钮条目会充当默认按钮。通常，Cancel 按钮出现在警告框的底部或左侧。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_130_0.png)

图 3-1 警告框在只有一个或两个按钮时效果最佳（左图）。按钮多于两个的警告框会把按钮堆叠成列表，呈现效果不够优雅（右图）。

## 警告框委托

需要知道用户轻点的是“好”还是“取消”？警告框使用委托，通过一个简单的回调在用户做出选择后取回这些选择。委托应当声明 UIAlertViewDelegate 协议。在正常使用中，你通常会把委托设置为你主要的（活动的）视图控制器对象。

委托方法使你能在不同按钮被按下时作出响应。正如你已经看到的，如果你要做的只是显示一条带“好”按钮的消息，就可以省略这种委托支持。

在用户看到并与你的警告框交互之后，委托会收到 alertView:clickedButtonAtIndex: 回调。传给该方法的第二个参数指明被按下的是哪个按钮。按钮编号从零开始。Cancel 按钮默认为按钮 0。尽管它在某些视图中显示在左侧、在另一些视图中显示在底部，其按钮编号保持不变，除非你调整 Cancel 按钮的索引（可通过 cancelButtonIndex 属性获取）。对于本章后面讨论的操作表对象，情况则并非如此。

下面是一个简单的警告框呈现与回调示例，它会把所选按钮的编号打印到调试控制台：

```
@interface TestBedViewController : UIViewController
<UIAlertViewDelegate>
@end

@implementation TestBedViewController

- (void)alertView:(UIAlertView *)alertView
    clickedButtonAtIndex:(int)index
{
    NSLog(@"User selected button %d\n", index);
}
```





```objective-c
- (void)showAlert
{
    UIAlertView *av = [[UIAlertView alloc]
        initWithTitle:@"Alert View Sample"
        message:@"Select a button"
        delegate:self
        cancelButtonTitle:@"Cancel"
        otherButtonTitles:@"One", @"Two", @"Three", nil];
    // Tag your UIAlertView so it can be distinguished
    // from others in your delegate callbacks.
    av.tag = MAIN_ALERT;
    [av show];
}
@end
```

如果你的控制器需要处理多个警告框，标签可以帮助你识别某个回调是由哪个警告框触发的。与使用 target-action 配对的控件不同，所有警告框都会触发相同的方法。添加一个基于警告框标签的 switch 语句，可以让你针对每个警告框做出不同的响应。

## 显示警告框

show 实例方法会让警告框显示出来。显示之后，警告框以模态方式工作。也就是说，它会将背后的屏幕变暗，并阻止用户与警告框之外的应用程序进行交互。这种模态交互会一直持续，直到用户通过点击按钮（通常是选择 OK 或 Cancel）确认警告框为止。当用户这样做时，控制权会传递给警告框的委托，使该委托能够完成对警告框的处理并响应用户选中的按钮。

警告框的属性在创建之后仍然可以修改。你可以通过更新 title 或 message 属性来自定义警告框。message 是可选文本，显示在警告框标题下方、按钮上方。你可以通过 addButtonWithTitle: 添加更多按钮。

## 警告框的种类

alertViewStyle 属性允许你创建多种警告框样式。默认样式（UIAlertViewStyleDefault）会创建一个标准警告框，包含标题和消息文本，后面跟着按钮，如图 3-1 所示。它是警告框世界里的主力，让你可以查询按钮按下情况，例如 Yes/No、Cancel/OK 以及其他简单的选择。

iOS 还提供了另外三种样式，专门用于输入文本：

-   UIAlertViewStylePlainTextInput——这种警告框样式使用户可以输入文本。
-   UIAlertViewStyleSecureTextInput——当安全性成为问题时，这种警告框样式允许用户输入文本，并在输入时自动将其隐藏。文本显示为一连串的大圆点，但委托回调可以通过编程方式读取输入内容。
-   UIAlertViewStyleLoginAndPasswordInput——这种警告框样式提供两个输入字段，包括一个纯文本的账户登录字段和一个隐藏的文本密码字段。

在使用文本输入型警告框时，保持按钮选择简单。最多使用两个并排的按钮——通常是 OK 和 Cancel。按钮太多会造成不合适的视觉效果，文本字段会悬浮在警告框上方或两侧。

你可以取回警告框中每个文本字段里输入的文本。textFieldAtIndex: 方法接受一个参数，即从 0 开始的整数索引，并返回该索引处的文本字段。在实际使用中，唯一不在索引 0 处的文本字段是密码字段，它使用索引 1。取得文本字段后，你可以通过其 text 属性查询其内容，如下所示：

```
NSLog(@"%@", [myAlert textFieldAtIndex:0].text);
```

## 示例：在警告框中使用块

使用警告框的委托回调可能会产生不必要的复杂代码。你所有的处理代码最终都集中在一个公共例程中。你必须实现标签机制来区分你的方法需要处理哪个警告框。你还必须时刻留意哪个按钮对应你想要执行的功能，如图 3-2 中的警告框所示。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_132_0.png)

图 3-2 这个警告框在创建 UIAlert 按钮时传入块来处理响应，而不是在传统的委托回调中处理。

一个简单得多的解决方案是在声明按钮时就指定预期的实现。块正是为此任务而设计的。

## 块

块是 C 语言的一种扩展，最早在 iOS 4 中得到支持。它们在概念上与可以存储在变量中的方法或函数类似。C 提供了一种类似的存储函数的机制：函数指针。块超越了函数指针，因为它除了存储可执行代码块之外，还存储了外围作用域的一份副本。

定义块时，会创建本地栈的一份副本并将其附加到块上。当块最终执行时，它可以访问这份栈的副本。这非常强大，允许将一段代码及其周围的状态传递给某个方法。这段代码可以在未来某个时刻执行，或者在特定上下文中执行，例如在另一个线程上或按某种顺序执行。

块的语法可能有点令人困惑。它大量继承了 C 函数指针的特性，对于不熟悉的人来说可能显得有些不自然。插入符号（^）表示一个块。通用语法包括返回类型、参数列表以及代码块本身：

```
^ (return type)(argument list) { // code block }
```

如果返回类型为 void，可以省略返回类型。如果没有参数，可以完全省略参数列表。那么最简单的块可以定义如下：

```
^ { // your code here }
```

引用块的 typedef 语法与上面的略有不同：

```
typedef (return type)(^TypeName)(argument list);
```

块定义之后，就可以执行它，如下所示：

```
typedef void (^SomeBlock)(BOOL);
SomeBlock myBlock = ^(BOOL success){
    if (success){
        NSLog(@"Successful!");
    }
    else
        NSLog(@"FAILED!");
};
myBlock(YES);
```

这段代码所做的事情，用标准方法调用也几乎都能做到。然而，将块作为参数传递给方法会带来许多机会，例如在遍历数组时调用块。块的独特之处在于能够访问外围作用域中的变量。下面的示例访问了被捕获的 myBaseNumber：

```
NSInteger myBaseNumber = 7;
NSArray *numbers = @[@2, @3, @5, @8, @9, @11];
```

```
[numbers enumerateObjectsUsingBlock:^(id obj, NSUInteger idx, BOOL *stop) {
    NSInteger current = [obj integerValue];
    NSLog(@"%d %d = %d", myBaseNumber, current, myBaseNumber * current);
}];
```

即使已经离开了该变量的作用域，块仍然可以访问其捕获的上下文。

块捕获外围作用域的能力确实有几个注意事项。与块一起存储的栈是一份副本。在块声明之后、运行之前对捕获变量所做的任何修改都不会反映在块中。在块内对捕获变量所做的任何修改在块外都会丢失。

要在块内修改捕获的变量，该变量必须使用 __block 存储类型修饰符声明。该变量将驻留在原始代码的外围作用域与块之间共享的存储中。任何一方的更改都会影响另一方。

块与捕获作用域的第二个问题是循环引用（retain cycle）。

## 循环引用与块

使用块时，要警惕循环引用的产生。很容易在块内无意中保留 self。这可以通过直接引用 self 发生，也可以通过使用实例变量（ivar）间接捕获 self 而发生。

为避免循环引用，捕获 self 的弱引用变体，然后在块内使用之前将弱引用赋给一个强引用。在块的最开始添加强引用，可以确保如果强引用是可能的，它将在整个块作用域内持续存在。不要忘记检查对 self 的强引用是否为 nil。下面的代码清单避免了循环引用和 nil 引用的问题：

```
__weak TestBedViewController *weakSelf = self;
[blockAlertView addButtonWithTitle:@"OK" actionBlock:^{
    TestBedViewController *strongSelf = weakSelf;
    if (strongSelf)
    {
        NSString *name = [strongSelf->blockAlertView textFieldAtIndex:0].text;
        NSLog(@"Tapped OK after entering: %@", name);
    }
}];
```

块使 API 更清晰，并大大简化了多线程编程。本节只是触及了块的能力和用途的皮毛。Apple 文档中有大量关于块和 Grand Central Dispatch 的信息，值得探索。




### 注意

Grand Central Dispatch（GCD）是一种用于实现并行任务的强大工具。GCD 自 iOS 4 起引入，提供基于函数的 API，利用块（blocks）构建并发代码，从而能够充分利用多核硬件。

虽然 Apple 的大多数库现在都完全集成了块，但仍有少数类没有实现现代化。例如，UIAlertView 就迫切需要块。一旦开始使用它们，你就会发现许多新的使用机会。

配方 3-1 为标准 UIAlertView 的按钮创建添加了块，降低了复杂性，并将操作集中到按钮声明附近。你不再需要实现委托或委托回调。

虽然本配方没有提供，但稍加努力仍可使用现有的委托方法。setDelegate 方法已经为此用途保存了 externalDelegate。你可以向 BlockAlertView 添加代理方法，将每个 UIAlertView 委托调用转发给外部委托：

```objectivec
- (void)didPresentAlertView:(UIAlertView *)alertView
{
    if ([externalDelegate
        respondsToSelector:@selector(didPresentAlertView:)])
    {
        [externalDelegate didPresentAlertView:alertView];
    }
}
```

当用户在警告视图中点击按钮时，BlockAlertView 会执行与该按钮关联的相应块。留给读者的另一项增强是：对何时运行该块提供更多控制。目前，该块在 UIAlertView 的 alertView:clickedButtonAtIndex: 委托回调中执行。尽管这样可能合适，但你可能希望该块在警告视图消失动画完成后执行。你可以向 BlockAlertView 添加一个简单的布尔属性，并通过检查来确定哪个委托回调应执行你的块。

### 配方 3-1 创建基于块的警告

```objectivec
@implementation BlockAlertView
{
    __weak id <UIAlertViewDelegate> externalDelegate;
    NSMutableDictionary *actionBlocks;
}

- (instancetype)init
{
    self = [super init];
    if (self)
    {
        self.delegate = self;
        actionBlocks = [[NSMutableDictionary alloc] init];
    }
    return self;
}

- (instancetype)initWithTitle:(NSString *)title
    message:(NSString *)message
{
    return [super initWithTitle:title
                message:message delegate:self cancelButtonTitle:nil
                otherButtonTitles:nil];
}

// Add cancel button to alert with title and block
- (NSInteger)setCancelButtonWithTitle:(NSString *)title
    actionBlock:(AlertViewBlock)block
{
    if (!title) return -1;
    NSInteger index = [self addButtonWithTitle:title
                    actionBlock:block];
    self.cancelButtonIndex = index;
    return index;
}

// Add button to alert with title and block
- (NSInteger)addButtonWithTitle:(NSString *)title
    actionBlock:(AlertViewBlock)block
{
    if (!title) return -1;
    NSInteger index = [self addButtonWithTitle:title];
    if (block)
    {
    // Copy moves blocks from stack to heap
    actionBlocks[@(index)] = [block copy];
    }
    return index;
}

- (id<UIAlertViewDelegate>)delegate
{
    return externalDelegate;
}

// If the delegate is self, set on super, otherwise store
// for possible future use to proxy delegate methods.

- (void)setDelegate:(id)delegate
{
    if (delegate == nil)
    {
        [super setDelegate:nil];
        externalDelegate = nil;
    }
    else if (delegate == self)
    {
        [super setDelegate:self];
    }
    else
    {
        externalDelegate = delegate;
    }
}

#pragma mark - UIAlertViewDelegate

// Execute the appropriate actionBlock.
// View will be automatically dismissed after this call returns
- (void)alertView:(UIAlertView *)alertView
    clickedButtonAtIndex:(NSInteger)buttonIndex
{
    AlertViewBlock actionBlock = actionBlocks[@(buttonIndex)];
    if (actionBlock)
    {
        actionBlock();
    }
}
@end
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 3 章的文件夹。

## 配方：将可变参数用于警告视图

可以接受可变数量参数的方法称为可变参数方法。你可以通过在最后一个参数后使用省略号（...）来声明这样的参数。NSLog 和 printf 都是可变参数方法。你可以向它们提供格式字符串以及任意数量的参数。

由于大多数警告都以文本为中心，因此构建从格式字符串创建警告的方法很方便。配方 3-2 创建了一个 say: 方法，它会收集传递给它的参数，并用这些参数构建字符串。随后该字符串被传递给警告视图，并显示出来，从而提供便捷的即时显示。

say: 方法不会解析或以其他方式分析其参数。相反，它会获取第一个参数，将其用作格式字符串，并将剩余项传递给 NSString 的 initWithFormat:arguments: 方法。这会构建一个字符串，然后将其作为标题传递给一个单按钮警告视图。

定义带有可变参数的自定义实用方法可以让你跳过几个步骤，在这些步骤中你必须先用格式构建字符串，然后调用方法。使用 say:，你可以将其合并为一次调用，如下所示：

[NotificationAlert say: @"I am so happy to meet you, %@", yourName];

诚然，本配方使用了一个非常简单的可变参数示例。它们能做的远不止被传递给字符串初始化。

### 配方 3-2 使用可变参数方法创建 UIAlertView

```objectivec
+ (void)say: (id)formatString, ... {
    if (!formatString) return;

    va_list arglist;
    va_start(arglist, formatString);
    id statement = [[NSString alloc]
    initWithFormat:formatString arguments:arglist];
    va_end(arglist);

    UIAlertView *av = [[UIAlertView alloc]
    initWithTitle:statement message:nil
    delegate:nil cancelButtonTitle:@"Okay"
    otherButtonTitles:nil];
    [av show];
}
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 3 章的文件夹。

## 呈现选项列表

UIActionSheet 实例会创建简单的 iOS 菜单。在 iPhone 和 iPod touch 上，它们会将选项——基本上是一组代表可能操作的按钮列表——滑入屏幕，并等待用户响应。在 iPad 上，它们以弹出框（popover）的形式出现，并且不显示取消按钮。相反，用户通过点击弹出框外部来取消操作。

操作表与警告不同，尽管这两个类都源自相同的起源。它们在 iPhone 历史的早期就被拆分为独立的类。警告独立于界面，更适合用于引起注意。菜单滑入视图，能更好地与正在进行的应用工作整合。Cocoa Touch 提供了五种呈现菜单的方式：

- showInView:——在 iPhone 和 iPod touch 上，此方法会从视图底部向上滑出菜单。在 iPad 上，操作表居中显示在屏幕中央。
- showFromToolbar: 和 showFromTabBar:——对于 iPhone 和 iPod touch，当你使用工具栏、标签栏或任何其他类型的栏时（这些栏提供你在许多应用底部看到的水平分组按钮），这些方法会将菜单与栏的顶部对齐，并恰好滑出到它应该在的位置。在 iPad 上，操作表居中显示在屏幕中央。
- showFromBarButtonItem:animated:——在 iPad 上，此方法从指定的栏按钮以弹出框形式呈现操作表。
- showFromRect:inView:animated:——此方法从你在指定视图坐标系中指定的矩形位置显示操作表。

### 注意

不要将 showInView 与带标签的子视图控制器一起使用。操作表会正常出现，但带有取消按钮的下半部分将变得无响应。

下面的代码片段展示了如何初始化并呈现一个简单的 UIActionSheet 实例。其初始化方法引入了一个 UIAlertView 中缺失的概念：破坏性按钮（Destructive button）。破坏性按钮显示为红色，表示一个无法撤销的操作，例如永久删除文件（见图 3-3）。其鲜红的颜色会提醒用户注意该选择。请谨慎使用此选项。





![](img/7fb1770b24e24978c260ab0c4aeba5d4_140_0.png)

图 3-3 在 iPhone 和 iPod touch 上，操作表菜单从视图底部滑入。Destructive 菜单按钮显示为红色，表示可能给用户带来负面后果的永久操作。添加许多菜单项会产生右侧所示的滚动列表。

操作表的值按按钮顺序返回。在图 3-3 左侧的示例中，Destructive 按钮编号为 0，Cancel 按钮编号为 4。这种行为与默认警告视图的值相矛盾，在默认警告视图中 Cancel 按钮返回 0。对于操作表，Cancel 按钮的位置决定其编号。这可能会因添加按钮的方式而有所不同。在某些配置中（没有 Destructive 按钮），Cancel 默认作为第一个项目，即选项 0。你还可以通过操作表的 cancelButtonIndex 属性检查 Cancel 按钮索引。以下代码片段打印所选按钮的索引：

```
- (void)actionSheet:(UIActionSheet *)actionSheet
didDismissWithButtonIndex:(NSInteger)buttonIndex
{
    self.title = [NSString stringWithFormat:@"Button %d", buttonIndex];
}

- (void)actionSheet:(UIBarButtonItem *)sender
{
```

```
// Destructive = 0, One = 1, Two = 2, Three = 3, Cancel = 4
UIActionSheet *actionSheet = [[UIActionSheet alloc]
    initWithTitle:@"Title"
    delegate:self
    cancelButtonTitle:@"Cancel"
    destructiveButtonTitle:@"Destructive"
    otherButtonTitles:@"*One", @"*Two", @"*Three", nil];
[actionSheet showFromBarButtonItem:sender animated:YES];
```

避免在 iPad 上使用 Cancel 按钮。在显示操作表后，允许用户点击操作表外部以取消交互：

```
UIActionSheet *actionSheet = [[UIActionSheet alloc]
    initWithTitle:title delegate:nil
    cancelButtonTitle:is iPad ? nil : @"Cancel"
    destructiveButtonTitle:nil otherButtonTitles:nil];
```

取消 iPad 操作表会返回一个（默认）值 -1。你可以覆盖此行为，但我们不建议这样做。

> **注意**
> 你可以使用 Recipe 3-1 中所示的相同基于块的方法，像创建警告视图一样方便地创建操作表。

## 滚动菜单

作为粗略的经验法则，在 iPhone 和 iPod touch 上，竖屏方向最多可容纳约 10 个按钮（包括 Cancel），横屏方向最多约 5 个按钮。（iPad 上的空间要多得多。）超过此数量会触发图 3-3 右侧所示的滚动显示方式。请注意，即使启用了滚动，Cancel 按钮仍显示在列表下方。Cancel 按钮的编号始终排在任何先前按钮之后。如图 3-3 所示，这种显示方式在美观程度上相当低，应尽可能避免。

## 在操作表中显示文本

操作表提供了许多与警告视图相同的文本显示功能，但它们使用更大的画布来实现。以下代码片段演示了如何使用 UIActionSheet 对象显示消息。它提供了一种同时呈现大量文本的便捷方式：

```
- (void)show:(id)formatString, ...
{
    if ([formatString] return;
```

```
va_list arglist;
va_start(arglist, formatString);
id statement = [[NSString alloc]
initWithFormat:formatString arguments:arglist];
va_end(arglist);
```

```
UIActionSheet *actionSheet = [[UIActionSheet alloc]
initWithTitle:statement
delegate:nil cancelButtonTitle:nil
destructiveButtonTitle:nil
otherButtonTitles:@"OK", nil];
[actionSheet showInView:self.view];
}
```

## “请稍候”：向用户显示进度

等待是计算体验中固有的一部分，而且在可预见的未来仍将是如此。作为开发者，你有责任将这一事实传达给用户。Cocoa Touch 提供了用于告知用户等待某个进程完成的类。这些进度指示器有两种形式：一种是持续显示其呈现期间的旋转轮，另一种是随着进程从开始到结束推进而从左到右填充的进度条。提供这些指示的类如下：

- **UIActivityIndicatorView**——此进度指示器是一个旋转圆圈，用于告知用户等待，但不提供完成程度的具体信息。iOS 的活动指示器很小，但其动态动画能吸引用户注意，最适合普通应用中的短暂中断。

- **UIProgressView**——此视图显示进度条。该进度条提供已完成多少工作以及还剩多少工作的具体反馈，同时占用相对较小的空间。它显示为一个细长的水平矩形，随着进度推进而从左到右填充。这种经典的用户界面（UI）元素最适合长时间等待，此时用户想知道任务已完成到什么程度。

注意阻塞问题。这两个类都必须在主线程上使用，这是 GUI 对象的规则。计算量大的代码可能会阻塞，导致视图无法实时更新。如果你的代码发生阻塞，你的进度视图可能无法随着实际进度实时更新，而是卡在初始值上。

如果你需要显示异步反馈，请使用线程。例如，你可以在主线程上使用 UIActivityIndicatorView，并在第二个线程上执行计算。然后，你的线程化计算可以在主线程上执行视图更新，从而提供稳定的进度通知流，使用户与正在进行的工作保持同步。

### 使用 UIActivityIndicatorView

UIActivityIndicatorView 实例提供轻量级视图，用于显示标准的旋转进度轮。使用这些视图时要记住的关键词是“小”。所有活动指示器都很小，放大超过其原始尺寸后看起来会不协调。

iOS 提供了 UIActivityIndicatorView 类的几种不同样式。UIActivityIndicatorViewStyleWhiteLarge 和 UIActivityIndicatorViewStyleGray 的尺寸为 20×20 点。白色版本在黑色背景上看起来最佳，灰色版本在白色背景上看起来最佳。这是一种纤细、锐利的样式。UIActivityIndicatorViewStyleWhiteLarge 旨在用于深色背景。它提供最大、最清晰的指示器，尺寸为 37×37 点：

```
UIActivityIndicatorView *aiv = [[UIActivityIndicatorView alloc] initWithActivityIndicatorStyle:UIActivityIndicatorViewStyleWhiteLarge];
```

你可以使用 color 属性为活动指示器着色。设置颜色时，它会覆盖视图样式，但保留视图尺寸（常规或大号）：

```
aiv.color = [UIColor blueColor];
```

你不必将指示器居中在屏幕上。将它们放在对你最有效的地方。由于指示器是透明背景的视图，它会与位于其后的任何背景视图融合。该背景的主要颜色有助于选择使用哪种颜色的指示器。

一般情况下，只需将活动指示器作为子视图添加到要覆盖的窗口、视图、工具栏或导航栏中。分配指示器，并使用 frame 或 Auto Layout 约束进行初始化，最好使其位于所使用的任何父视图内居中。通过发送 startAnimating 启动指示器动作。要停止，请调用 stopAnimating。Cocoa Touch 会处理其余部分，在不使用时隐藏该视图。

### 使用 UIProgressView

进度视图使用户能够随着任务进展跟踪进度，而不是仅仅说“请稍候”。它们显示随时间填充的进度条。这些进度条指示任务已完成的程度。进度条最适合长时间等待，此时提供状态反馈可让用户保持掌控感。

要创建进度视图，请分配一个 UIProgressView 实例并设置其 frame。要使用该进度条，请调用 setProgress:。它接受一个参数，即一个浮点数，范围从 0%（0.0，无进度）到 100%（1.0，已完成）。进度视图进度条有两种样式：基本白色和浅灰色。setStyle: 方法选择你偏好的类型，即 UIProgressViewStyleDefault 或 UIProgressViewStyleBar。后者旨在用于工具栏中。




## 配方：模态进度覆盖层

尽管 UIAlertView 和 UIActionSheet 提供了直接明了的与用户通信和交互的方式，但你无法添加自己的子视图。要提供模态进度指示器，你必须完全从零开始自己编写警告框。配方 3-3 使用了一个简单的带色调的 UIView 覆盖层，其中包含一个 UIActivityIndicatorView。

如图 3-4 所示，覆盖视图占据整个屏幕尺寸。使用整个屏幕可以让覆盖层覆盖在导航栏之上。覆盖视图必须添加到应用程序窗口（application window）中，而不是像你可能认为的那样添加到主 UIViewController 的视图上。那个视图只占据导航栏下方的空间（用 UIKit 的术语来说就是“应用程序框架”），从而允许继续访问栏中的任何按钮和其他控件项。填满窗口有助于阻止这种访问。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_144_0.png)

图 3-4 一个由 UIActivityIndicatorView 增强的模态视图在同步（阻塞）操作期间为用户提供反馈。在实际应用中，务必提供一种取消长时间运行功能的方法，而不要强制退出应用。

为了防止任何用户触摸，覆盖层将其 userInteractionEnabled 属性设置为 YES。这会捕获任何触摸事件，阻止它们到达警告框下方的 GUI，从而创建一个模态呈现，在警告框结束之前无法继续交互。你可以很容易地调整这种方法，通过触摸来关闭覆盖层，但在创建这样的警告框时要注意，该视图不属于任何视图控制器。它不会在设备方向改变时自行更新。如果你需要处理能够感知横屏/竖屏的系统，可以在显示覆盖层之前获取当前的方向状态，并订阅重新定向通知。

### 配方 3-3 呈现和隐藏自定义警告覆盖层

```
-(void)removeOverlay:(UIView *)overlayView
{
    [overlayView removeFromSuperview];
}

-(void)action
{
    UIView *window = self.view.window;

    // Create a tinted overlay, sized to the window
    UIView *overlayView = [[UIView alloc] initWithFrame:window.bounds];
    overlayView.backgroundColor = [[UIColor blackColor] colorWithAlphaComponent:0.5f];
    overlayView.userInteractionEnabled = YES;

    // Add an activity indicator
    UIActivityIndicatorView *aiv = [[UIActivityIndicatorView alloc] initWithActivityIndicatorStyle:UIActivityIndicatorViewStyleWhiteLarge];
    [aiv startAnimating];
    [overlayView addSubview:aiv];
    PREFCONSTRAINTS(aiv);
    CENTER_VIEW(overlayView, aiv);

    UILabel *label = [[UILabel alloc] init];
    label.textColor = [UIColor whiteColor];
    label.text = @"Please wait...";
    [overlayView addSubview:label];
    PREFCONSTRAINTS(label);
    CENTER_VIEW_H(overlayView, label);
    CENTER_VIEW_V_CONSTANT(overlayView, label, -44);

    [window addSubview:overlayView];
}
```

```
// Use a time delay to simulate a task finishing
[self performSelector:@selector(removeOverlay:)
withObject:overlayView afterDelay:5.0];
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 3 章的文件夹。

## 可点击的覆盖层

自定义覆盖层既可以呈现信息，也可以限制交互。你可以很容易地扩展配方 3-3 中的覆盖层方法，使该视图在触摸时自行关闭。被点击时，该视图会将自己从屏幕上移除。这种行为使该视图特别适合以通常保留给 UIAlertView 类的方式来显示信息：

```
@interface TappableOverlay : UIView

@end

@implementation TappableOverlay
- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Remove this view when it is touched
    [self removeFromSuperview];
}

@end
```

## 配方：自定义模态警告视图

UIAlertView 的简单性和缺乏灵活性往往过于受限。虽然配方 3-3 提供了一个简单的模态覆盖层，非常适合在长时间运行的任务期间提供进度，但有时你会想要一个功能完备且可配置的警告视图，它不受 Apple 对 UIAlertView 施加的人为限制。

配方 3-4 提供了一个几乎完全可自定义的警告视图。你可以添加子视图并配置 UI 的任何元素以满足你的需求，包括边框、背景和子视图位置。绕过内置警告框可以实现自定义的过渡动画。配方 3-4 在呈现和关闭期间提供了弹跳效果。弹跳是通过仿射缩放变换实现的，第 5 章“视图约束”将更详细地介绍这一点。

## 注意

Apple 在 iOS 7 中引入了 Dynamics，这是一个基于物理的动画系统。虽然本例使用视图变换来模拟警告框呈现和关闭时的弹跳效果，但 Dynamics 提供了一种声明式的方法来添加复杂的视觉交互。

如图 3-5 所示，警告框不会把你限制在某个特定的界面中，它是一块白板，随时供你使用。提供了一个标签和一个按钮来帮助你入门。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_147_0.png)

图 3-5 iOS 提供的警告视图可能非常受限。完全自定义的警告框可以对用户界面和交互进行完全定制。

## 磨砂玻璃效果

自定义警告框的一个额外亮点是 iOS 7 中引入并在控制中心中突出的新视觉效果——磨砂玻璃外观。Apple 在许多 UIKit 元素中默认提供了这种效果：UITabBar、UINavigationBar 和 UIToolbar。

除了这些栏中的内嵌实现之外，没有可用的机制可以将这种效果包含在你自己的视图中。Apple 提供了示例代码，一个 UIImage 类别，来模拟这种效果。不幸的是，与内置实现相比，它相形见绌。该类别只是一种近似，更糟的是，它比内嵌版本慢得多，使其无法用作实时效果。

为了绕过这一限制，配方 3-4 对 UINavigationBar 进行了子类化，以继承这种更优的效果。希望将来 Apple 能直接向开发者公开此功能，而不是要求使用这种微妙的技巧。

### 配方 3-4 自定义警告框

```
@implementation CustomAlert
@synthesize contentView;
#pragma mark - Utility
- (void)observeValueForKeyPath:(NSString *)keyPath
ofObject:(id)object change:(NSDictionary *)change
context:(void *)context
{
if ([keyPath isEqualToString:@"bounds"])
{
contentView.frame = self.bounds;
}
}
#pragma mark - Instance Creation and Initialization
- (void)internalCustomAlertInitializer
{
// Add size observer
[self addObserver:self forKeyPath:@"bounds"
options:NSKeyValueObservingOptionNew context:NULL];
}
// Constrain the size and width based on the initial frame
// self.translatesAutoresizingMaskIntoConstraints = NO;
CGFloat width = self.bounds.size.width;
CGFloat height = self.bounds.size.height;
for (NSString *constraintString in
[@"V:[self-(=height)]", @"H:[self-(=width)]"])
{
NSArray *constraints = [NSLayoutConstraint
constraintsWithVisualFormat:constraintString options:0
metrics:@{@"width":@(width), @"height":@(height)}
views:NSDictionaryOfVariableBindings(self)];
[self addConstraints:constraints];
}
[self layoutIfNeeded];
```

```
// Add a content view for auto layout
contentView = [[UIView alloc] initWithFrame:self.bounds];
[self addSubview:contentView];
contentView.autoresizingMask =
UIViewAutoresizingFlexibleHeight |
UIViewAutoresizingFlexibleWidth;
```

```
// Add layer styling
self.layer.borderColor = [UIColor blackColor].CGColor;
self.layer.borderWidth = 2;
self.layer.cornerRadius = 20;
self.clipsToBounds = YES;
```

```
// Create label
_label = [[UILabel alloc] init];
[contentView addSubview:_label];
_label.translatesAutoresizingMaskIntoConstraints = NO;
_label.numberOfLines = 0;
_label.textAlignment = NSTextAlignmentCenter;
```

```
// Create button
_button = [UIButton buttonWithType:UIButtonTypeSystem];
[contentView addSubview:_button];
_button.translatesAutoresizingMaskIntoConstraints = NO;
```

```
// Layout subviews on content view
for (NSString *constraintString in
@[@"V:|-[_label]-", @"H:|-[button]-|"])
{
    NSArray *constraints = [NSLayoutConstraint
    constraintsWithVisualFormat:constraintString
    options:0 metrics:nil
    views:NSDictionaryOfVariableBindings(_button, _label)];
    [contentView addConstraints:constraints];
}
```

```
- (instancetype)initWithFrame:(CGRect)frame
{
    if ((self = [super initWithFrame:frame])) return self;
    [self internalCustomAlertInitializer];
    return self;
}
```

```
- (instancetype)initWithCoder:(NSCoder *)aDecoder
{
```



```objc
if ((self = [super initWithCoder:aDecoder])) return self;
[self internalCustomAlertInitializer];
return self;
}

-(void)dealloc
{
    [self removeObserver:self forKeyPath:@"bounds"];
}

#pragma mark - Presentation and Dismissal
-(void)centerInSuperview
{
    if (!self.superview)
    {
        NSLog(@"Error: Attempting to present without superview");
        return;
    }

    NSArray *constraintArray =
    [self.superview.constraints copy];
    for (NSLayoutConstraint *constraint in constraintArray)
    {
        if ((constraint.firstItem == self) ||
            (constraint.secondItem == self))
        {
            [self.superview removeConstraint:constraint];
        }
    }
    [self.superview addConstraints:CONSTRAINTS_CENTERING(self)];
}

-(void)show
{
    self.transform =
    CGAffineTransformMakeScale(FLT_EPSILON, FLT_EPSILON);
    [self centerInSuperview];

    CustomAnimationBlock expandBlock = ^{self.transform =
    CGAffineTransformMakeScale(1.f, 1.f);};
    CustomAnimationBlock identityBlock = ^{self.transform =
    CGAffineTransformIdentity;};
    CustomCompletionAnimationBlock completionBlock =
    ^(BOOL done) { [UIView animateWithDuration:0.3f animations:identityBlock]; };

    [UIView animateWithDuration:0.5f animations:expandBlock
    completion:completionBlock];
}

- (void)dismiss
{
    CustomAnimationBlock expandBlock = ^{self.transform =
        CGAffineTransformMakeScale(1.1f, 1.1f);};
    CustomAnimationBlock shrinkBlock = ^{self.transform = CGAffineTransformMakeScale(FLT_EPSILON, FLT_EPSILON);};
    CustomCompletionAnimationBlock completionBlock =
        ^(BOOL done) { [UIView animateWithDuration:0.3f animations:shrinkBlock]; };
    [UIView animateWithDuration:0.5f animations:expandBlock
        completion:completionBlock];
}
@end
```

### 获取此示例的代码

要找到此示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 3 章对应的文件夹。

## 示例：基本弹出框

在撰写本文时，弹出框仍然是仅适用于 iPad 的功能。随着 Apple 推出新的 iOS 机型或将其中一些功能移植到 iPhone 系列设备，这种情况可能会改变。通常，你会希望使用弹出框来呈现信息，以此作为呈现模态视图的替代方案。关于弹出框，有几条基本规则需要你融入日常开发中：

-   始终持有你的弹出框。创建强局部变量来保留你的弹出框，直到不再需要它们为止。在示例 3-5 中，该变量会在弹出框被关闭时重置。
-   始终检查现有弹出框并将其关闭。如果你在应用中创建了具有不同角色的弹出框，这一点尤其重要。例如，你可能会为多个栏按钮项提供弹出框。在呈现任何新弹出框之前，先关闭现有弹出框。
-   始终设置内容尺寸。默认的 iPad 弹出框又长又窄，可能不符合你的设计审美。设置视图控制器的 preferredContentSize 属性可以让你指定弹出框应使用的尺寸。
-   始终提供 iPhone 选项。在切换平台时不要牺牲功能。相反，应提供 iPhone 系列的替代方案，通常是模态呈现的控制器，而不是弹出框。

永远不要向弹出框添加“完成”按钮。尽管你通常会在模态呈现中添加“完成”按钮，但在弹出框中应跳过它。用户会点击弹出框外部来关闭它，因此“完成”按钮是多余的。

## 注意

截至 iOS 7 的初始发布版本，Apple 的文档声明弹出框不再呈现指向弹出框来源位置的图形箭头。UIPopoverController 上的 popoverArrowDirection 属性在文档中已被标记为弃用。然而，箭头仍然可见，并且所提供 SDK 头文件中的方法并未标记为弃用。文档中的这种不一致很可能是某个已放弃的设计变更遗留下来的问题，并将在后续更新中解决。

### 示例 3-5 基本弹出框

```objc
- (void)popoverControllerDidDismissPopover:
    (UIPopoverController *)popoverController
{
    // Stop holding onto the popover
    popover = nil;
}

- (void)action:(id)sender
{
    // Always check for existing popover
    if (popover)
        [popover dismissPopoverAnimated:YES];

    // Retrieve the nav controller from the storyboard
    UIStoryboard *storyboard =
        [UIStoryboard storyboardWithName:@"Storyboard"
                                  bundle:[NSBundle mainBundle]];
    UINavigationController *controller =
        [storyboard instantiateInitialViewController];

    // Present either modally or as a popover
    if (IS_IPHONE)
    {
        [self.navigationController
         presentViewController:controller
         animated:YES completion:nil];
    }
    else
    {
        // No Done button on iPads
        UIViewController *vc = controller.topViewController;
        vc.navigationItem.rightBarButtonItem = nil;

        // Set the preferred content size to iPhone-sized
        vc.preferredContentSize =
            CGSizeMake(320.0f, 480.0f - 44.0f);

        // Create and deploy the popover
        popover = [[UIPopoverController alloc]
            initWithContentViewController:controller];
        [popover presentPopoverFromBarButtonItem:sender
            permittedArrowDirections:UIPopoverArrowDirectionAny
            animated:YES];
    }
}
```

### 获取此示例的代码

要找到此示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 3 章对应的文件夹。

## 示例：本地通知

本地通知会在你的应用未运行时提醒用户。它们提供了一种简单的方式来安排一个在特定日期和时间出现的提醒。与推送通知不同，本地通知不需要任何网络访问，也不会与远程服务器通信。顾名思义，它们完全在本地层面处理。

本地通知旨在与日程安排一起使用，例如日历和待办事项列表工具。你也可以将它们与多任务应用一起使用，在应用未在前台运行时提供更新。例如，一个基于位置的应用可能会弹出通知，让用户知道应用已检测到用户就在当地图书馆附近，并且图书已准备好可以取走。

当应用处于活动状态时，系统不会呈现本地通知，只有在应用被挂起或在后台运行时才会呈现。示例 3-6 会在安排 5 秒后的通知时强制应用退出，以便通知能够正常出现。永远不要在 App Store 应用中这样做；我们在这里这样做只是为了演示。如果你不强制应用关闭，就会错过通知。

与推送通知一样，点击操作按钮会重新启动应用，并将控制权交还给 application:didFinishLaunchingWithOptions: 方法。如果你获取 options 字典，可以通过 UIApplicationLaunchOptionsLocalNotificationKey 键找到通知对象。

一些开发者利用这种重新启动能力为通知中心添加功能，但成效不一。其思路如下：如果你添加一个本地通知，点击它会启动应用来执行某些任务，例如发推文。因此，你实际上是在“通过”通知中心提供功能。Apple 并不总是对以非标准方式使用其通知中心的人持积极态度；随着 Apple 针对这些聪明但未获认可的使用方式调整政策，你的成功与否肯定会有所不同。

## 最佳实践

不要向用户发送垃圾通知。仅仅因为本地通知不需要用户选择加入，并不意味着你应该滥用它们进行营销。这里有一条经验法则：如果通知没有传递用户明确请求的信息，就不要发送它。（这也适用于推送通知。当用户选择加入时，他们并不是为了接收垃圾信息而选择加入的。）

未经请求的通知不是你应该追求的用户体验。当你的通知在晚餐中途或凌晨 3 点到达时，你无法赢得用户的心、好评和客户。

过多的通知是错误的，无论用户是否可以开启“勿扰”功能。Apple 经常拒绝那些通过推送通知发送广告的应用；你也应将这一点牢记于本地通知。滥用通知是让你的应用和个人声誉被拖入泥潭的最简单方式。

最后，请确保对通知进行拼写检查。

### 示例 3-6 安排本地通知

```objc
-(void)action:(id)sender
{
    UIApplication *app = [UIApplication sharedApplication];

    // Remove all prior notifications
    NSArray *scheduled = [app scheduledLocalNotifications];
    if (scheduled.count)
        [app cancelAllLocalNotifications];

    // Create a new notification
    UILocalNotification* alarm = [[UILocalNotification alloc] init];

    if (alarm)
    {
        alarm.fireDate = [NSDate dateWithTimeIntervalSinceNow:5.0f];
        alarm.timeZone = [NSTimeZone defaultTimeZone];
        alarm.repeatInterval = 0;
        alarm.alertBody = @"Five Seconds Have Passed";
        [app scheduleLocalNotification:alarm];
    }
}
```


```
// Force quit. Never do this in App Store code.
exit(0);
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook，然后进入第 3 章对应的文件夹。

## 提示指示器

当应用程序在后台访问互联网时，礼貌的做法是让用户知道正在发生什么。你不必创建一个全屏提醒，因为 Cocoa Touch 提供了一个简单的应用程序属性，用于控制状态栏中转动的网络活动指示器。图 3-6 展示了该指示器的实际效果，它位于 Wi-Fi 指示器的右侧、当前时间显示的左侧。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_155_0.png)

图 3-6 网络活动指示器由一个 UIApplication 属性控制。

下面的代码片段演示了如何访问这个属性，你要做的无非是打开或关闭该指示器：

```
- (void)action:(id)sender
{
    // Toggle the network activity indicator
    UIApplication *app = [UIApplication sharedApplication];
    app.networkActivityIndicatorVisible = app.networkActivityIndicatorVisible;
}
```

在实际部署中，你通常在次级线程上执行网络活动。同时，所有 UI 更新都必须发生在主线程上。使用 GCD（如本代码片段所示）可以让你从其他线程请求 GUI 更新：

```
dispatch_async(dispatch_get_main_queue(), ^{
    // set activity indicator here
});
```

你可能想在应用中统计网络操作的数量，并且只在至少有一个操作处于活动状态时启用该指示器。

## 应用徽标

只要你用过一段时间的 iOS，就很可能见过主屏幕上应用图标上方出现的小红色徽标。它们可能表示用户上次打开“电话”或“邮件”后累积的未接来电或未读邮件数量。

要在程序内设置应用徽标，请将 applicationIconBadgeNumber 属性设置为一个正整数。要隐藏徽标，请将 applicationIconBadgeNumber 设为 0。

请以可预期的方式移除徽标，例如在打开应用时移除。用户期望打开应用会清除 SpringBoard 上的徽标。

## 配方：简单的音频提醒

音频提醒会直接向用户“说话”。它们能带来即时反馈——对于听力没有障碍的用户而言。幸运的是，Apple 通过 System Audio 服务将基本的音频播放功能内置到了 Cocoa Touch SDK 中。

其他选择包括使用 Audio Queue 调用或 AVAudioPlayer。Audio Queue 播放的编程耗时较长，其复杂度远超简单提醒音所需。相比之下，你只需几行代码就能加载并播放系统音频。AVAudioPlayer 也有缺点。它会干扰 iPod 音频。相比之下，System Audio 可以在不中断当前正在播放的任何音乐的情况下播放声音，不过必须承认，这可能并不是你想要的结果，因为提醒声可能会淹没在音乐中。

提醒音保持简短时效果最好——按照 Apple 的说法，最好为 30 秒或更短。System Audio 只播放 PCM 和 IMA 音频。这意味着要将你的声音限制在 AIFF、WAV 和 CAF 格式。

## 系统声音

要构建一个系统声音，请调用 AudioServicesCreateSystemSoundID，并传入一个指向声音文件的文件 URL。该调用会返回一个已初始化的系统声音对象，之后你可以随意播放它。只需调用 audioServicesPlaySystemSound 并传入该声音对象。这一个调用就完成了所有工作：

```
AudioServicesPlaySystemSound(mySound);
```

当 iPod 音频正在播放时，系统声音通常以相同音量播放，且不会淡入淡出；因此用户可能会漏掉你的提醒。你可以通过如下测试来检查当前的播放状态：

```
if ([MPMusicPlayerController iPodMusicPlayer].playbackState ==
MPMusicPlaybackStatePlaying)
```

如果音乐播放器正在播放，你可以选择暂停现有的音乐播放、改用视觉元素，或者考虑使用本章后面描述的提醒来为声音添加振动。要访问 MPMusicPlayerController，请确保导入了 MediaPlayer 模块。模块将在下一节中更详细地讨论。

可以添加一个可选的系统声音完成回调，通过调用 AudioServicesAddSystemSoundCompletion() 在声音播放完毕时通知你的程序。除非你使用一个接一个链接起来的短声音，否则这一步通常可以跳过。

通过调用 AudioServicesDisposeSystemSoundID() 并传入相应的声音来清理你的声音。这会释放该声音对象及其所有关联资源。

## 系统框架的模块

要使用这些系统声音服务，你必须包含 Audio Toolbox 框架和头文件。在 iOS 7 中，Apple 为 Xcode 引入了模块支持，简化了向代码中添加系统框架和头文件的过程。

过去，要引入对某个系统框架的支持，需要将该框架添加到你的应用程序 target 中，并使用 #include 宏在源代码中包含头文件。有了模块，只需在源文件顶部写一条 @import，就会包含头文件并自动将该框架链接到你的项目中：

```
@import AudioToolbox;
```

模块让向项目中添加 Apple 提供的框架变得更容易。不过，它们的主要目的是提升编译和代码索引的性能。模块包含一个框架中所有符号的数据库，以便快速查找。Apple 曾以传闻的方式展示过，模块可以将构建时间和代码索引速度提升 200% 或更多，具体取决于项目。

在使用 Xcode 5 创建的新项目中，模块默认启用。要在现有项目中使用模块，请在项目的 Build Settings 中选择 Enable Modules。

所有系统框架都作为模块提供。遗憾的是，目前没有办法将你自己的框架转换为模块。

## 振动

与音频声音一样，振动会立即引起用户的注意。更重要的是，振动几乎对所有用户都有效，包括听力或视力受损的用户。不过，振动目前仅在 iPhone 平台上可用。此外，它应当谨慎使用。它会大量消耗设备电池。

使用同样的 System Audio 服务，你既可以振动也可以播放声音。你只需下面这一行调用即可完成，正如配方 3-7 中所使用的那样：

```
AudioServicesPlaySystemSound(kSystemSoundID_Vibrate);
```

你无法改变振动参数。每次调用都会产生一次 1 到 2 秒的短促振动。在不支持振动的平台上（例如 iPod touch 和 iPad），该调用什么也不做——但也不会产生错误：

```
- (void)vibrate
{
    // Vibrate only works on iPhones
    AudioServicesPlaySystemSound (kSystemSoundID_Vibrate);
}
```

## 提醒

Audio Services 提供了一种振动/声音混合体，称为提醒音（alert sound），可以按如下方式调用：

```
AudioServicesPlayAlertSound(mySound);
```

该调用同样在配方 3-7 中有所演示，它会播放所请求的声音，并且可能会振动或播放额外的提醒。在 iPhone 上，当用户设置了 设置 > 声音 > 响铃时振动 后，它会振动手机。即使声音音量很低或被用户静音，从而掩盖了提醒的音频部分，这种振动仍能为用户提供触觉反馈。

iPad 设备以及第二代及后续机型的 iPod touch 会通过内置扬声器播放声音而不振动（因为这些设备不支持振动）。第一代 iPod touch（看看如今你还能不能找到一台！）会在设备扬声器上播放一段简短的提醒旋律来代替声音，同时将所请求的音频输出到耳机。

在播放提醒期间，iOS 会自动降低任何正在播放的音乐的音量。当检测到有音乐播放时，提醒的这一特性可以成为系统声音的有用替代方案。

## 延迟

在 iOS 上第一次播放系统声音时，你可能会遇到延迟。你可能想在应用初始化时播放一个无声的声音，以避免后续播放时出现延迟。

## 注意

在 iPhone 上测试时，请确保你没有打开设备左侧的静音响铃开关。该开关打开时，Audio Services 提醒不会播放。这个疏忽曾让许多 iPhone 开发者吃过亏。如果你的提醒音必须始终播放，可以考虑使用 AVAudioPlayer 类。




## 处理系统声音

不要忘记释放系统声音。你的 dealloc 方法是对象生命周期结束时清理事务的自然位置。始终考虑声音的生命周期，并找到管理声音释放的方法。

对于许多应用程序，少数声音可以在对象（甚至应用程序）的生命周期内持续存在，而不会对内存造成负担。对于其他应用，你希望声音播放完毕后尽快清理自身。确保在应用程序中设计声音释放机制，并在完成使用后释放资源。

在较新版本的 Xcode 中，iOS 模拟器提供完整的声效播放功能。

### 配方 3-7 使用音频服务播放声音、警报和振动

```
@implementation SoundPlayer

void _systemSoundDidComplete(SystemSoundID ssID,
                             void *clientData)
{
    AudioServicesDisposeSystemSoundID(ssID);
}

+ (void)playAndDispose:(NSString *)sound
{
    NSString *sndpath = [[NSBundle mainBundle]
                         pathForResource:sound ofType:@"wav"];
    if ([[sndpath] ||
        ([NSFileManager defaultManager]
         fileExistsAtPath:sndpath]))
    {
        NSLog(@"Error: %@.wav not found", sound);
        return;
    }
    CFURLRef baseURL =
    (CFURLRef)CFBridgingRetain(
    (NSURL *)fileURLWithPath:sndpath]);
    SystemSoundID sysSound;
    AudioServicesCreateSystemSoundID(baseURL, &sysSound);
    CFRelease(baseURL);
    AudioServicesAddSystemSoundCompletion(sysSound, NULL,
    NULL, systemSoundDidComplete, NULL);
if ([MPMusicPlayerController iPodMusicPlayer].playbackState
    == MPMusicPlaybackStatePlaying)
    AudioServicesPlayAlertSound(kSystemSound);
else
    AudioServicesPlaySystemSound(kSystemSound);
}
@end
```

### 获取该配方的代码

要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并前往第 3 章的文件夹。

## 摘要

本章介绍了应用程序主动与用户交互（而非反过来）的各种方式。你学习了如何构建视觉、听觉和触觉警报，以吸引用户的注意力并请求即时反馈。使用这些示例可以增强你程序的交互吸引力，并利用一些仅限 iPhone 的独特功能。以下是从本章带走的几点思考：

- 警报将用户带入当下时刻。它们旨在在传递信息的同时引发回应。虽然系统警报比较死板，但它们快速且易于实现。并且，正如你在本章所见，自定义警报可以是功能强大的界面组件，提供大量的灵活性和自定义性。
- 当任务需要可察觉的时间时，请通过显示某种进度反馈来体谅你的用户。iOS 提供了许多实现方式，从抬头显示（HUD）到状态栏指示器等。你可能需要将任务的非 GUI 部分转移到新线程以避免阻塞。如果可能，提供让用户取消操作的方式也是一种礼貌。
- 谨慎使用本地通知。除非有令人信服的理由用户*希望*看到这些通知，否则绝不显示它们。过度使用本地通知警报很容易疏远用户并导致你的应用被从设备上移除。
- 系统提供的功能无法也不应该满足每个应用程序的设计需求。只要可能，使用 UIView 实例和动画构建适合你应用的自定义警报和菜单。
- 音频反馈，包括蜂鸣声和振动，可以增强你的程序并丰富你的交互。使用系统声音调用时，你的声音会与 iPod 功能良好协作，不会破坏正在进行的收听体验。同时，不要令人烦躁。谨慎且有意义地使用警报声音，以避免惹恼你的用户。

# 组装视图和动画

`UIView` 类及其子类填充了 iOS 设备屏幕。本章从基础开始介绍视图。你将学习如何构建、检查和分解视图层次结构，并理解视图如何协同工作。你将发现几何学在创建和放置界面中的视图时所扮演的角色，并将阅读有关视图动画的内容，使它们在屏幕上移动和转换。

第 5 章“视图约束”介绍了 Auto Layout，一种利用声明式基于约束模型的视图布局系统。在声明式编程中，开发者向 SDK 描述应用程序或界面如何行为，系统则在运行时表达这些规则。你通过约束规则来描述你的界面。约束产生视图的几何形状和布局。

无论你是否使用 Auto Layout，理解视图的基础几何学对于构建用户界面至关重要。

## 视图层次结构

基于树的层次结构决定了你在 iOS 屏幕上看到的内容。从主窗口开始，视图以特定的层次方式布局。所有视图都可能拥有称为子视图的子级。每个视图，包括窗口，都拥有这些子视图的有序列表。视图可能拥有许多子视图；也可能没有。你的应用程序决定视图如何布局以及谁拥有谁。

子视图按顺序显示，始终从后到前。这有点像一组动画赛璐珞——用于制作卡通的透明薄膜。只有薄膜上已绘制的部分才会显现。透明部分允许看到薄膜后面的视觉元素。视图同样可以有透明和绘制部分，并且可以分层以构建复杂的呈现。

### 图 4-1 子视图层次结构组合以构建复杂的 GUI。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_163_0.png)

列表 4-1 显示了图 4-1 中窗口的视图层次结构。该树从顶部的 UIWindow 开始，显示每个子视图的类。如果你顺着树追踪下去，可以看到导航栏（在级别 2）及其两个按钮（每个在级别 3）和表格视图（级别 4）及其两个单元格（每个在级别 6）。此列表中的某些项目是私有类，SDK 在布局视图时自动添加。例如，UILayoutContainerView 从不被开发者直接使用。它是 SDK 的 UIWindow 实现的一部分。

此列表中唯一缺失的是表格的约十几条分隔线，因空间考虑而省略。每条分隔线是一个 UITableViewSeparatorView 实例。分隔线属于 UITableView，通常显示在深度为 5 的位置。

```
Listing 4-1 To-Do List View Hierarchy
-- [1] UILayoutContainerView
    --- (2) UINavigationTransitionView
    ---- [3] UIViewControllerWrapperView
    ------ [4] UITableView
    -------- [5] UITableViewWrapperView
    ---------- [6] UITableViewCell
    ------------ [7] UITableViewCellScrollView
    -------------- [8] UIWrapperViewContentView
    ---------------- [9] UILabel
    ---------------- [8] UITableViewCellDetailDisclosureView
    ---------------- [9] UIButton
    -------------- [10] UIImageView
    ------------ [9] UIImageView
    -------- [6] UITableViewCell
    ------------ [7] UITableViewCellScrollView
    -------------- [8] UIWrapperViewContentView
    ---------------- [9] UILabel
    ---------------- [8] UITableViewCellDetailDisclosureView
    ---------------- [9] UIButton
    -------------- [10] UIImageView
    ------------ [9] UIImageView
    ------ [5] UIImageView
    ------ [5] UIImageView
-- [2] UINavigationBar
    --- (3) _UINavigationBarBackground
    ---- [4] _UIBackdropView
    ------ [5] _UIBackdropEffectView
    ---- [5] UIImageView
    --- [3] UIImageView
    --- [3] UINavigationItemView
    ---- [4] UILabel
    --- [3] UINavigationButton
    ---- [4] UIButtonLabel
    --- [3] UINavigationButton
    ---- [4] UIButtonLabel
    ---- [3] _UINavigationBarBackIndicatorView
```

## 配方：恢复视图层次结构树

每个视图都知道其父视图（aView.superview）和子视图（aView.subviews）。你可以通过递归遍历视图的子视图来构建视图树，如列表 4-1 所示。食谱 4-1 通过记录每个视图的类，并每次从父视图移动到其子视图时增加缩进级别，来构建可视化树。结果存储在可变字符串中并返回给调用方法。




配方 4-1 中显示的代码用于创建清单 4-1 中显示的树。你可以使用此方法复制清单 4-1 的结果，也可以将其复制到其他应用中以查看它们的层级结构。

> 注意
>
> UIView 包含一个“秘密”方法——recursiveDescription——由 UIView 上的 UIDebugging 类别提供。该方法记录在 Apple 技术说明 https://developer.apple.com/library/ios/technotes/tn2239/_index.html 中，它会递归遍历子视图，追加每个视图的描述，并提供与配方 4-1 类似但可配置性和可读性较差的输出。作为私有方法，它只能从调试器中轻松访问。在你的代码中使用取巧手段访问此方法很可能导致你的应用被 App Store 拒绝，因此强烈不建议这样做。配方 4-1 提供了一种更简洁、更灵活的选项，没有这种重大限制。

### 配方 4-1 提取视图层级树

```
// Recursively travel down the view tree, increasing the
// indentation level for children
- (void)dumpView:(UIView *)aView atIndent:(int)indent
into:(NSMutableString *)outString
{
    // Add the indentation dashes
    for (int i = 0; i < indent; i++)
    [outString appendString:@"-"];

    // Follow that with the class description
    [outString appendFormat:@"%@ [%d] %@\n", indent,
    [aView class] description];

    // Recurse through each subview
    for (UIView *view in aView.subviews)
    [self dumpView:view atIndent:indent + 1 into:outString];
}

// Start the tree recursion at level 0 with the root view
- (NSString *)displayView:(UIView *)aView
{
    NSMutableString *outString = [NSMutableString string];
    [self dumpView:aView atIndent:0 into:outString];
    return outString;
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 4 章的文件夹。

## 探索 XIB 和 Storyboard 视图

许多 Xcode 用户在 Interface Builder（IB）中使用 storyboard 和 XIB 文件创建视图和视图控制器，而不是直接在代码中构建它们。以下代码片段演示了如何使用配方 4-1 来解构从这些资源加载的视图：

```
UIView *sampleView = [[[NSBundle mainBundle]
loadNibNamed:@"Sample" owner:self options:NULL] objectAtIndex:0];
if (sampleView) {
    NSMutableString *outstring = [NSMutableString string];
    [self dumpView:sampleView atIndent:0 into:outstring];
    NSLog(@"Dumping sample view: %@", outstring);
}
```

```
UIStoryboard *storyboard = [UIStoryboard
storyboardWithName:@"Sample" bundle:[NSBundle mainBundle]];
UIViewController *vc = [storyboard instantiateInitialViewController];
if (vc.view) {
    NSMutableString *outstring = [NSMutableString string];
    [self dumpView:vc.view atIndent:0 into:outstring];
    NSLog(@"Dumping sample storyboard: %@", outstring);
}
```

配方 4-1 的示例代码包含示例 XIB 和 storyboard 文件。你可以自行编辑它们，并通过转储代码来测试视图，以查看底层结构如何与你在 IB 中创建的呈现相匹配。

## 配方：查询子视图

视图存储其子视图的数组。通过 subviews 属性检索该数组。子视图总是在父视图之后绘制，按照它们在 subviews 数组中出现的顺序绘制。这些视图按从后到前的顺序绘制，subviews 数组反映了该绘制模式。数组中靠后出现的视图会在靠前的视图之后绘制。

subviews 属性仅返回给定视图的直接子视图。有时，你可能希望检索更完整的子视图列表，包括子视图的子视图。配方 4-2 介绍了 allSubviews()，这是一个简单的递归函数，可返回任意视图的完整子视图列表。使用视图的窗口（通过 view.window）调用此函数，可返回承载该视图的 UIWindow 中出现的完整视图集合。当你想要搜索特定视图（例如特定的滑块或按钮）时，此列表非常有用。

尽管并不常见，iOS 应用可能包含多个窗口，每个窗口都可以包含许多视图，其中一些可能显示在外部屏幕上。通过遍历每个可用窗口，可以恢复所有应用视图的完整列表。配方 4-2 中的 allApplicationViews() 函数正是这样做的。调用 [[UIApplication sharedApplication] windows] 会返回应用窗口数组。该函数会遍历这些窗口，并将它们的子视图添加到集合中。

除了知道自己的子视图外，每个视图还知道它所属的窗口。视图的 window 属性指向拥有它的窗口。配方 4-2 还包含一个名为 pathToView() 的简单函数，它返回一个父视图数组，从窗口一直到相关视图。它通过重复调用 superview 直到到达窗口实例来实现这一点。

视图还可以通过另一种方式检查其父视图祖先关系。UIView 上的 isDescendantOfView: 方法用于确定一个视图是否位于另一个视图内，即使该视图不是它的直接父视图。此方法返回一个简单的布尔值。YES 表示该视图派生自作为参数传递给该方法的视图。

### 配方 4-2 子视图实用函数

```
// Return an exhaustive descent of the view's subviews
NSArray *allSubviews(UIView *aView)
{
    NSArray *results = aView.subviews;
    for (UIView *eachView in aView.subviews)
    {
        NSArray *subviews = allSubviews(eachView);
        if (subviews)
            [results arrayByAddingObjectsFromArray:subviews];
    }
    return results;
}
```

```
// Return all views throughout the application
NSArray *allApplicationViews()
{
    NSArray *results = [[UIApplication sharedApplication] windows];
    for (UIWindow *window in
        [UIApplication sharedApplication].windows)
    {
        NSArray *subviews = allSubviews(window);
        if (subviews)
            [results arrayByAddingObjectsFromArray:subviews];
    }
    return results;
}
```

```
// Return an array of parent views from the window down to the view
NSArray *pathToView(UIView *aView)
{
    NSMutableArray *array = [NSMutableArray arrayWithObject:aView];
    UIView *view = aView;
    UIView *window = aView.window;
    while (view != window)
    {
        view = [view superview];
        [array insertObject:view atIndex:0];
    }
    return array;
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 4 章的文件夹。

## 管理子视图

UIView 类提供了许多用于构建和管理视图的方法。这些方法让你可以添加、排序、移除和查询视图层级。如图 4-1 所示，此层级控制视图的顺序。更新视图彼此关联的方式会改变用户在应用中看到的布局。以下是处理典型视图管理任务的一些方法。

### 添加子视图

在父视图上调用 addSubview: 可添加新的子视图。此方法会在父视图中最前面添加一个子视图，置于任何现有视图之上。若要将子视图插入到视图层级中除最前面之外的特定位置，SDK 提供了三个实用方法：

- insertSubview:atIndex:
- insertSubview:aboveSubview:
- insertSubview:belowSubview:

这些方法控制视图插入发生的位置。插入可以相对于另一个视图，也可以移动到 subviews 数组的特定索引处。above 和 below 方法分别将子视图添加到给定子视图的前面或后面。插入会增加任何后续视图的索引，并且不会替换任何现有视图。

### 重新排序和移除子视图

当用户与屏幕交互时，应用通常会重新排序和移除视图。iOS SDK 提供了几种简单的方法来完成此操作，让你可以更改视图的顺序和内容：

- 使用 [parentView exchangeSubviewAtIndex:i withSubviewAtIndex:j] 交换两个视图的位置。




- 使用 bringSubviewToFront: 和 sendSubviewToBack: 可以将子视图移到最前面或最后面。

- 若要从父视图中移除某个子视图，可调用 [childView removeFromSuperview]。如果该子视图原本显示在屏幕上，它就会消失。

当你重新排序、添加或移除视图时，屏幕会自动重绘，以呈现新的视图布局。

## 视图回调

当视图层次结构发生变化时，可以向相关视图发送回调。iOS SDK 提供了六个回调方法。这些方法可以帮助你的应用程序跟踪那些正在移动和更换父视图的视图。

- didAddSubview:——在父视图通过 addSubview: 或前面列出的其他子视图插入方法之一成功添加子视图之后发送给该父视图。它让 UIView 的子类能够在添加新视图时执行额外的操作。

- didMoveToSuperview:——通知视图它们已被重新指定父视图（reparent）到一个新的父视图。视图可能希望以某种方式响应这个新父视图。当视图从其父视图中移除时，新的父视图为 nil。

- willMoveToSuperview:——在移动发生之前发送。

- didMoveToWindow:——提供与 didMoveToSuperview 等价的回调，但触发时机是视图移动到一个新的窗口层次结构，而不仅仅是新的父视图。你最常见的使用场景是通过 AirPlay 处理外接显示器时。

- willMoveToWindow:——在移动发生之前发送。

- willRemoveSubview:——通知父视图某个子视图即将被移除。

这些方法很少被使用，但一旦需要，它们几乎总能救急，让你能够添加行为，而无需事先知道正在使用的是哪种子视图或父视图类。窗口回调主要用于在辅助窗口中显示覆盖视图（例如警告框）以及输入视图（例如键盘）。

## 标记与检索视图

iOS SDK 提供了一个内置的搜索功能，让你可以通过为视图打标记（tag）来检索子视图。标记只是一个数字，通常是正整数，用于标识某个视图。使用视图的 tag 属性来分配标记（例如 myView.tag = 101）。在 IB 中，你可以在 Attributes 检查器中设置视图的标记。如图 4-2 所示，你在 View 部分指定标记。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_170_0.png)

图 4-2 在 IB 的 Attributes 检查器中为任意视图设置标记。

标记是任意的。唯一“保留”的标记是 0，它是所有新建视图的默认属性设置。如何为视图打标记、使用哪些值，完全由你决定。你可以为任何 UIView 的子实例打标记，包括窗口和控件。因此，如果你有很多按钮和开关，添加标记有助于在使用者触发它们时把它们区分开来。你可以在回调方法中加入一个简单的 switch 语句，检查标记并决定如何响应。

Apple 很少为子视图打标记。我们唯一见过的视图标记实例是在 UIAlertView 中，其中的按钮使用 1、2 等标记，但那已经是好几年前的事了。（Apple 很可能把这段标记代码留在那里是个失误。）如果你担心与 Apple 的标记冲突，可以从 10 或 100 开始编号，或者使用其他任何大于 Apple 可能使用的值的数字。

## 使用标记查找视图

标记让你无需在程序中到处传递用户界面元素，就能从任意父视图直接访问它们。viewWithTag: 方法可以从子层次结构中找回带标记的视图。搜索是递归的，因此带标记的项不必是相关视图的直接子视图。你可以用 [window viewWithTag:101] 从窗口开始搜索，找到层次结构树中向下好几层的视图。当多个视图使用同一个标记时，viewWithTag: 返回它找到的第一个项。

使用 viewWithTag: 唯一的挑战在于它返回的是一个 UIView 对象。这意味着你在使用它之前往往必须将其转换为正确的类型。例如，你可以这样检索一个标签并设置其文本：

```
UILabel *label = (UILabel *)[self.view.window viewWithTag:101];
label.text = @"Hello World";
```

## 配方：通过对象关联为视图命名

尽管标记提供了一种便捷的视图标识方式，但有些开发者可能更倾向于使用名称而不是数字。使用名称会为你的视图标识方案增添一层额外的含义。不再说“标记为 101 的那个视图”，一个名为 Ignition Switch 的开关可以描述它的作用，并带来纯数字所缺失的一层自文档化效果：

```
// Toggle switch
UISwitch *sw = [self.view viewNamed:@"Ignition Switch"];
[sw setOn:YES animated:YES];
```

扩展 UIView 以添加 nametag 属性并按名称检索视图很容易。秘诀在于 Objective-C 的运行时关联对象（associated object）函数。如果你写过类的分类（category），你可能会想：“但如果我添加新的存储，难道不需要子类化吗？”关联对象不需要新的实例变量。相反，它们提供了一种在对象直接存储之外使用键/值对的方式，把该对象与存储在别处的信息关联起来。

配方 4-3 创建了一个 UIView 的 nametag 分类。它由单个属性（nametag，由关联对象支持）和一个方法（viewWithName:，用于按名称查找任意子视图）组成。该方法以递归的深度优先搜索遍历视图层次结构，并返回名称与搜索字符串匹配的第一个子视图。

## 在 Interface Builder 中为视图命名

使用命名视图的方式，让你无需声明 IBOutlet 实例变量就能检索子视图。（这是否对代码可读性和可维护性有净收益，超出了本节的范围。）考虑本节前面你看到的、在界面中切换开关的代码。你可以在 IB 中把那个名称（Ignition Switch）添加为自定义运行时属性。

图 4-3 展示了具体做法。选择任意视图并打开 Identity 检查器（View > Utilities > Show Identity Inspector）。找到 User Defined Runtime Attributes 部分，点击 + 添加一个新属性。将 Key Path 设为 nametag（以匹配配方 4-3 中 UIView 类分类里定义的属性），Type 设为 String，Value 设为视图的新名称。保存你的更改。之后你就可以使用该分类的 viewWithName: 方法通过代码检索这个开关并切换其状态。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_171_0.png)

图 4-3 在 IB 的 Attributes 检查器中为任意视图设置标记。你可以为任意键值编码（KVC）对象值指定用户定义的运行时属性。这些值在 XIB 文件加载时设置。

## 注意

你可以直接为视图的图层命名，而无需使用关联对象。CALayer 实例提供了一个 name 属性，在你处理图层时有助于标识它们。要使用图层，请在源代码中导入 Quartz Core 模块，并通过 view.layer 访问每个图层。

### 配方 4-3 为视图命名

```
#import <objc/runtime.h>
#import <UIKit/UIKit+NameExtensions.h>

// Static variable's address acts as the key
// Thanks, Oliver Drobnik
static char nametag_key;

- (id)nametag
{
    return objc_getAssociatedObject(self, (void *) &nametag_key);
}

- (void)setNametag:(NSString *)theNametag
{
    objc_setAssociatedObject(self, (void *) &nametag_key,
                             theNametag, OBJC_ASSOCIATION_RETAIN_NONATOMIC);
}

- (UIView *)viewWithNametag:(NSString *)aName
{
    if (!aName) return nil;

    // Is this the right view?
    if ([self.nametag isEqualToString:aName])
        return self;

    // Recurse depth first on subviews
    for (UIView *subview in self.subviews)
    {
        UIView *resultView = [subview viewNamed:aName];
        if (resultView) return resultView;
    }

    // Not found
    return nil;
}

- (UIView *)viewNamed:(NSString *)aName
{
    if (!aName) return nil;

    return [self viewWithNametag:aName];
}

@end
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章对应的文件夹。

## 视图几何

由于 Apple 引入了 Auto Layout，如今直接控制视图几何的必要性已不如从前，但在处理视图的某些场景中，这些任务仍然起着基础性作用。Apple 的一些新 API（例如引入视图物理效果的那些）与 Auto Layout 配合得并不好。因此，你应该掌握与视图几何交互和调整的基本方式。

几何属性定义了每个视图出现的位置、尺寸大小以及朝向。即使使用 Auto Layout，这些属性依然有效；在 Auto Layout 下，它们由约束系统管理。你仍然可以查询和查看这些属性，以获取视图被放置的位置以及对其应用了哪些几何变换的信息。

在处理动态视图、生命周期短暂的视图，以及在呈现过程中几何会变化的视图时，你可能需要抛开约束，转而专注于即时处理与每个视图相关的基础布局。UIView 类提供了两个内置属性来定义这些布局方面。

每个视图都使用 frame 来定义其边界。frame 指定了视图的轮廓：在其父视图坐标系中的位置、宽度和高度。相关的 bounds 和 center 属性则分别定义视图自身坐标系中的 frame 矩形，以及父视图坐标系中 frame 的几何中心。这三个属性紧密集成。

如果你更改视图的 frame，视图会更新以匹配新的 frame。如果使用更大的宽度，视图会被拉伸。如果使用新的位置，视图会移动。视图的 frame 勾勒出每个视图的轮廓。视图尺寸并不限于其父视图的尺寸，甚至也不限于屏幕尺寸。视图可以比屏幕小，也可以比屏幕大。它同样可以比其父视图小或大。当子视图更大时，子视图的可见区域会覆盖父视图的边缘。你可以对父视图使用 clipToBounds，以限制子视图在父视图边界之外显示。

视图还使用 transform 属性，通过仿射变换来更新视图的呈现。这些是调整视图二维几何的数学方程。视图可以通过应用变换被拉伸或压扁，也可以被旋转而偏离垂直方向。frame 和 transform 共同完整地定义了一个视图的核心几何。





## 框架（Frames）

框架矩形（frame rectangle）是指视图在其父视图坐标系中的外轮廓。框架使用 `CGRect` 结构，正如其 CG 前缀所暗示的那样，该结构是 Core Graphics 框架定义的一部分。`CGRect` 由原点（一个 `CGPoint`，包含 x 和 y）和大小（一个 `CGSize`，包含宽度和高度）组成。当你在 Auto Layout 之外创建视图时，通常使用框架来分配和初始化它们。下面是一个示例：

```
CGRect rect = CGRectMake(0.0, 0.0, 320.0, 416.0);
myView = [[UIView alloc] initWithFrame:rect];
```

视图提供两个基本的 `CGRect` 属性，它们紧密相关：`frame` 和 `bounds`。框架和边界在坐标系方面有所不同。框架是相对于父视图的坐标系定义的。边界是相对于视图自身坐标系统定义的。因此，视图的边界通常使用零点作为原点。其坐标系通常从左上角开始。对于一些视图，例如滚动视图（scroll views），其边界可能会超出其视觉框架。

## 矩形工具函数

如前所述，`CGRectMake()` 函数使用四个参数创建新的矩形：原点的 x 和 y 位置、矩形的宽度以及高度。该方法对于创建框架至关重要。除了 `CGRectMake()` 之外，你可能还想了解几个其他方便你处理矩形和框架的便利函数：

- `NSStringFromCGRect(aCGRect)` 将 `CGRect` 结构转换为格式化的字符串。此函数使你在调试时轻松记录视图的框架变得容易。
- `CGRectFromString(aString)` 从字符串表示中恢复矩形。当你将视图的框架以字符串形式存储在用户默认设置中，并希望将该字符串转换回 `CGRect` 时，它会很有用。
- 虽然不是一个函数，但 `[NSValue valueWithCGRect:rect]` 返回一个新的 Objective-C 值对象，该对象存储传入的矩形。然后你可以根据需要将该对象添加到字典和数组中。`CGRectValue` 方法从 `NSValue` 对象中检索矩形结构。对于大多数 Core Graphics 类型，包括点、大小和仿射变换，都存在这种方法的变体。
- `CGRectInset(aRect, xInset, yInset)` 允许你创建一个比源矩形更小或更大的矩形，该矩形以源矩形的相同点为中心。对于较小的矩形使用正内边距，对于较大的矩形使用负内边距。
- `CGRectOffset(aRect, xoffset, yoffset)` 返回一个相对于原始矩形偏移了指定 x 和 y 量的矩形。这对于在屏幕上移动框架和创建简单的投影效果非常方便。
- `CGRectGetMidX(aRect)` 和 `CGRectGetMidY(aRect)` 恢复矩形中心的 x 和 y 坐标。这些函数使恢复边界和框架的中点变得非常方便。
- `CGRectIntersectsRect(rect1, rect2)` 让你知道矩形结构是否相交。使用此函数来了解两个矩形对象何时重叠。你可以通过 `CGRectIntersection(rect1, rect2)` 获取实际的交集。如果两个矩形不相交，则返回空矩形。（使用 `CGRectIsNull(rect)` 进行检查。）相关的 `CGRectContainsPoint(rect, point)` 在提供的点位于（非空）矩形内部时返回 true。
- 使用 `CGRectEqualToRect(rect1, rect2)` 比较矩形。此函数检查两个矩形在大小和位置上是否相等。类似的方法包括 `CGSizeEqualToSize(size1, size2)` 和 `CGPointEqualToPoint(point1, point2)`，它们允许你比较 `CGSize` 和 `CGPoint` 实例。
- 其他实用工具包括 `CGRectDivide()`，它将源矩形分割为两个组成部分，以及 `CGRectApplyAffineTransform(rect, transform)`，它对矩形应用仿射变换并返回可以包含结果的最小矩形。
- `CGRectZero` 是一个位于 (0, 0) 且宽度和高度为零的矩形常量。当你需要创建一个框架但不确定创建时该框架的大小或位置时，可以使用此常量。类似的常量有 `CGPointZero` 和 `CGSizeZero`。

## 点和大小

`CGRect` 结构由两个子结构组成：`CGPoint`，定义矩形的原点，以及 `CGSize`，定义其边界。点指的是由 x 和 y 坐标定义的位置；大小具有宽度和高度。使用 `CGPointMake(x, y)` 来创建点。`CGSizeMake(width, height)` 创建大小。虽然这两个结构看起来相同（两个浮点值），但 iOS SDK 在语义上区分它们。点指的是位置。大小指的是范围。你不能将 `myFrame.origin` 设置为一个大小。

由于 `CGRect`、`CGPoint` 和 `CGSize` 都是结构体，你可以使用一系列灵活的结构体初始化方法：

```
CGPoint origin = { 0, 0};
CGSize size = {100, 200};
CGRect rect1 = CGRectMake(0, 0, 100, 200);
CGRect rect2 = {{0, 0}, {100, 200}};
CGRect rect3 = {origin, size};
CGRect rect4 = {origin, {100, 200}};
CGRect rect5 = {.size.width = 100, .size.height = 200, .origin = {0, 0}};
```

所有这些 `CGRect` 都是相同的。

与矩形类似，你可以将这些其他结构体转换为字符串，反之亦然。`NSStringFromCGPoint()`、`NSStringFromCGSize()`、`CGPointFromString()` 和 `CGSizeFromString()` 执行这些功能。你还可以将点和大小转换为字典，反之亦然。

## 变换（Transforms）

iOS SDK 包括仿射变换作为其 Core Graphics 实现的一部分。仿射变换允许将一个坐标系中的点转换到另一个坐标系。这些函数在 2D 和 3D 动画中都有广泛使用。UIKit 中使用的版本使用 3x3 矩阵来定义 `UIView` 的变换，使其成为一个仅适用于 2D 的解决方案。3D 变换使用 4x4 矩阵，并且是 Core Animation 图层的默认设置。使用仿射变换，你可以实时缩放、平移和旋转你的视图。你通过设置视图的 `transform` 属性来实现这一点。下面是一个示例：

```
Float angle = theta * (PI / 100.0);
CGAffineTransform transform = CGAffineTransformMakeRotation(angle);
myView.transform = transform;
```

变换始终相对于视图的中心应用。因此，当你应用这样的旋转时，视图围绕其中心旋转。如果你需要围绕另一个点旋转，你必须先将视图平移到所需的点，然后旋转，然后从该平移返回。有绕过这种情况的方法，涉及直接操作视图的 layer 属性，但这种方法超出了本章的范围。

要撤销任何更改，将 transform 属性设置为恒等变换。这将视图恢复到其框架的最后设置：

```
myView.transform = CGAffineTransformIdentity;
```

> **注意**
> 在 iOS 上，y 坐标从顶部开始并向下增加。这与 PostScript 中的坐标系相似，但与传统上在 Mac 上使用的 Quartz 坐标系相反。在 iOS 上，原点位于左上角，而不是左下角。iOS 将继续把许多原本基于 Quartz 和 Core Graphics 的功能迁移到 UIKit 领域。这种迁移减少了你在布局文本或处理图像时需要翻转坐标系次数。

## 坐标系

如前所述，视图生活在两个世界中。视图的框架和中心在其父视图的坐标系中定义。视图的边界和子视图在其自身的坐标系中定义。iOS SDK 提供了多个实用工具，允许你在这些坐标系之间移动，只要涉及的视图生活在同一个 `UIWindow` 中。要将点从另一个视图转换到你自己的坐标系中，请使用 `convertPoint:fromView:`。下面是一个示例：

```
myPoint = [myView convertPoint:somePoint fromView:otherView];
```

如果原始点指示了某个对象的位置，新点将保留该位置，但给出相对于 `myView` 原点的坐标。若要反向操作，请使用 `convertPoint:toView:` 将点转换到另一个视图的坐标系中。类似地，



## 操作指南：处理视图 frame

convertRect:toView: 和 convertRect:fromView: 处理的是 CGRect 结构，而不是 CGPoint 结构。

请注意，iOS 设备的坐标系可能与其用于显示的像素系统并不一致。以 iPhone 4S 上离散的 640×960 像素 Retina 显示屏为例，在 SDK 中它是通过一个连续的 320×480 坐标系（以点为单位定义）来寻址的。尽管你可以提供更高画质的素材来填满 Retina 显示设备上的那些像素，但你在代码中以点指定的任何位置，其访问的坐标都是基于较低像素密度单位的分辨率的。以点为单位的位置 (160.0, 240.0) 无论像素密度如何，都大致位于 3.5 英寸 iPhone 或 iPod touch 屏幕的中心。而在使用 Retina 显示屏的 4 英寸 iPhone 和 iPod touch 上，该中心点变为 (160.0, 284.0)。

> 注意
> UIScreen 类提供了一个名为 scale 的属性，它定义了显示屏的像素密度与其点系统之间的关系。屏幕的 scale 用于从视图系统的逻辑坐标空间（以点为单位度量，约等于 1/160 英寸）转换为物理像素坐标。Retina 显示屏使用 2.0 的 scale，非 Retina 显示屏使用 1.0 的 scale。

当你手动更改视图的 frame（而不是让 Auto Layout 去做这些脏活）时，你更新的是它的大小（即宽度和高度）以及位置。例如，你可以按如下方式移动一个 frame：

```
CGRect initialRect = CGRectMake(0.0f, 0.0f, 100.0f, 100.0f);
myView = [[UIView alloc] initWithFrame:initialRect];
[topView addSubview:myView];
myView.frame = CGRectMake(0.0f, 30.0f, 100.0f, 100.0f);
```

这段代码创建了一个位于 (0.0, 0.0) 的子视图，然后将其向下移动到 (0.0, 30.0)。

这种移动视图的做法相当少见。iOS SDK 并不期望你通过更改 frame 来移动视图。相反，它关注的是视图的位置。推荐的做法是设置视图的 center。这是一个视图属性，你可以直接设置：

```
myView.center = CGPointMake(160.0f, 55.0f);
```

尽管你可能期望 SDK 提供一种通过更新 origin 来移动视图的方式，但并不存在这样的选项。自己构建一个视图类的 category 相当容易。取出视图的 frame，将 origin 设为所需的点，然后用这一改动更新 frame。下面这段代码创建了一个新的 origin 属性，让你可以获取和更改视图的 origin：

```
- (void)setOrigin:(CGPoint)aPoint
{
    CGRect newFrame = self.frame;
    newFrame.origin = aPoint;
    self.frame = newFrame;
}
```

由于这个扩展使用了如此显而易见的属性名，如果 Apple 最终实现了这里展示的功能，你的代码可能会因名称冲突而崩溃。在本书的示例中，我们大量使用显而易见的名称。这样可以让代码片段更易读，并减少识别所演示内容时的认知负担。请避免在生产代码中使用显而易见的名称。使用你个人或公司的首字母作为前缀，有助于区分内部代码。

当你移动一个视图时，不需要担心诸如矩形区域被暴露或隐藏之类的问题。iOS 会负责重绘。这让你可以把视图当作实实在在的物件来对待，并将渲染问题交给 Cocoa Touch 处理。

## 调整大小

在最简单的使用模式中，视图的 frame 和 bounds 控制其大小。正如你已经看到的，frame 定义了视图在其父视图坐标系中的位置。如果 frame 的 origin 设为 (0.0, 30.0)，该视图在父视图中会紧贴左侧显示，并距顶部偏移 30 点。在非 Retina 显示屏上，这相当于向下 30 像素；在 Retina 显示屏上，则是向下 60 像素。

bounds 在视图自身的坐标系中定义该视图。因此，视图 bounds 的 origin（即 myView.bounds）通常为 (0.0, 0.0)。对于大多数视图，其 size 与正常范围一致——即 frame 的 size 属性。（对于某些类（如 UIScrollView）并不总是如此，其范围可能超出可视显示区域。）

你可以通过调整 frame 或 bounds 来更改视图的大小。实际上，你更新的是这些结构中的 size 部分。与移动 origin 一样，创建你自己的视图工具方法来直接完成这件事很简单：

```
- (void)setSize:(CGSize)aSize
{
    CGRect newBounds = self.bounds;
    newBounds.size = aSize;
    self.bounds = newBounds;
}
```

当已显示的视图大小发生变化时，视图本身会实时更新。根据视图内元素的定义方式以及视图自身的类，子视图可能会缩小或移动以适应，也可能被裁剪，这取决于若干标志以及视图是否参与了 Auto Layout 系统：

-   autoresizesSubviews 属性决定视图在更新其 bounds 时是否自动调整子视图的大小。
-   视图的 autoresizingMask 属性定义视图如何响应其父视图 bounds 的变化。如果某个视图参与了约束系统，该 mask 会被忽略，视图将由 iOS 的 Auto Layout 系统进行调整。
-   clipsToBounds 标志决定子视图在视图 bounds 之外是否可见。被裁剪时，只显示父视图 bounds 内的内容。你可以在视图上使用 sizeToFit，使其调整大小以包含所有子视图。
-   contentMode 属性与其他视图调整大小的属性相关，但它指定的是当 bounds 更新时视图的图层（其内容位图）如何调整。该属性可以设置为多种缩放、居中和适配选项，在处理图像视图时最能体现其作用。

## 注意

bounds 会受到视图 transform 的影响，transform 是一个改变视图外观的数学组件。在处理 transform 时不要操作视图的 frame，因为这样做可能不会产生预期的结果。（本章后面介绍了一些变通方法。）例如，经过 transform 之后，frame 的 origin 在数学上可能不再与 bounds 的 origin 对应。更新视图的常规顺序是：先设置 frame 或 bounds，然后设置 center，最后（如适用）设置 transform。

有时，你需要先把视图调整大小，再将其添加到新的父视图中。例如，你可能有一个要放入警告视图（alert view）的图像视图。为了在不改变宽高比的情况下让该视图适配到位，你可以使用类似下面的方法来确保高度和宽度都相应地缩放：

```
- (void)fitInSize:(CGSize)aSize
{
    CGFloat scale;
    CGRect newframe = self.frame;

    if (newframe.size.height > aSize.height)
    {
        scale = aSize.height / newframe.size.height;
        newframe.size.width *= scale;
        newframe.size.height *= scale;
    }

    if (newframe.size.width > aSize.width)
    {
        scale = aSize.width / newframe.size.width;
        newframe.size.width *= scale;
        newframe.size.height *= scale;
    }

    self.frame = newframe;
}
```

## CGRect 与 center

正如你所见，UIView 实例使用一个由 origin 和 size 组成的 CGRect 结构来定义其 frame。CGRect 结构中不包含对中心点的任何引用。同时，当你移动一个视图时，UIView 实例依赖其 center 属性来更新视图的位置。遗憾的是，Core Graphics 并不把 center 作为矩形的主要概念。就 center 而言，Core Graphics 内置的工具仅限于获取矩形沿 x 轴或 y 轴的中点。

你可以通过构建在基于 origin 的 CGRect 结构与基于 center 的 UIView 对象之间进行协调的函数来弥合这一差距。这样的函数通过由 x 和 y 中点构建一个点，从矩形中取出 center。它接受一个参数——一个矩形，并返回其中心点：

```
CGPoint CGRectGetCenter(CGRect rect)
{
    CGPoint pt;

    pt.x = CGRectGetMidX(rect);
    pt.y = CGRectGetMidY(rect);

    return pt;
}
```

按中心点移动矩形是另一个可能很有用的函数，它模仿了 UIView 的工作方式。例如，假设你需要把视图移动到新位置，但必须让它保持在父视图的 frame 之内。为了在移动之前进行测试，你可以使用类似下面的函数把视图 frame 偏移到一个新的 center：

```
CGRect CGRectMoveToCenter(CGRect rect, CGPoint center)
{
    CGRect newrect = CGRectZero;

    newrect.origin.x = center.x-(rect.size.width/2.0);
    newrect.origin.y = center.y-(rect.size.height/2.0);
    newrect.size = rect.size;

    return newrect;
}
```

然后你可以用父视图来测试这个偏移后的 frame（使用 CGRectContainsRect()），确保视图不会跑到其容器之外。

你经常需要把一个视图居中到另一个视图之中。在添加子视图时传入外层视图的 bounds（子视图坐标系需要从 0, 0 开始），或者在把视图添加到外层视图的父视图时传入其 frame，就可以取得一个对应于居中子矩形的矩形：

```
CGRect CGRectCenteredInRect(CGRect subRect, CGRect mainRect)
{
    CGPoint xOffset = CGRectGetMidX(mainRect)-CGRectGetMidX(subRect);
    CGPoint yOffset = CGRectGetMidY(mainRect)-CGRectGetMidY(subRect);

    return CGRectOffset(subRect, xOffset, yOffset);
}
```




## 其他几何元素

正如你所见，使用视图的 origin 和 size 以及 center 属性很方便，这让你能更原生地使用 Core Graphics 调用。你可以在此基础上扩展，暴露视图的其他属性，包括宽度和高度，以及基本几何信息，例如左、右、上、下点。在某些方面，这打破了 Apple 的设计哲学。它暴露了通常属于结构体的项目，却没有反映这些结构体。同时，也可以认为这些元素是真正的视图属性。它们反映了视图的基本特征，值得作为属性暴露出来。

配方 4-4 为 UIView 提供了一个完整的视图 frame 实用分类，让你可以选择是否暴露这些属性。这些属性不考虑 transform。

> **注意**
>
> 尽管 Auto Layout 使本配方中的许多实用方法不像过去那样关键，但这些方法仍然很有价值，无论是在你回退到手动布局时，还是在你使用 Auto Layout 时偶尔也是如此。

### 配方 4-4 UIView Frame Geometry 分类

```objective-c
@interface UIView (ViewFrameGeometry)
@property CGPoint origin;
@property CGSize size;
@property (readonly) CGPoint midpoint;

// topLeft is synonymous with origin so not included here
@property (readonly) CGPoint bottomLeft;
@property (readonly) CGPoint bottomRight;
@property (readonly) CGPoint topRight;

@property CGFloat height;
@property CGFloat width;
@property CGFloat top;
@property CGFloat left;
@property CGFloat bottom;
@property CGFloat right;

- (void)moveBy:(CGPoint)delta;
- (void)scaleBy:(CGFloat)scaleFactor;
- (void)fitSize:(CGSize)aSize;
@end
```

```objective-c
@implementation UIView (ViewGeometry)

// Retrieve and set the origin
- (CGPoint)origin
{
    return self.frame.origin;
}

- (void)setOrigin:(CGPoint)aPoint
{
    CGRect newFrame = self.frame;
    newFrame.origin = aPoint;
    self.frame = newFrame;
}

// Retrieve and set the size
- (CGSize)size
{
    return self.frame.size;
}

- (void)setSize:(CGSize)aSize
{
    CGRect newFrame = self.frame;
    newFrame.size = aSize;
    self.frame = newFrame;
}

// Query other frame locations
- (CGPoint)midpoint
{
    // midpoint is with respect to a view's own coordinate system
    // versus its center, which is with respect to its parent
    CGPoint x = CGRectGetMidX(self.bounds);
    CGPoint y = CGRectGetMidY(self.bounds);
    return CGPointMake(x, y);
}

- (CGPoint)bottomRight
{
    CGPoint x = self.frame.origin.x + self.frame.size.width;
    CGPoint y = self.frame.origin.y + self.frame.size.height;
    return CGPointMake(x, y);
}

- (CGPoint)bottomLeft
{
    CGFloat x = self.frame.origin.x;
    CGFloat y = self.frame.origin.y + self.frame.size.height;
    return CGPointMake(x, y);
}

- (CGPoint)topRight
{
    CGPoint x = self.frame.origin.x + self.frame.size.width;
    CGFloat y = self.frame.origin.y;
    return CGPointMake(x, y);
}

// Retrieve and set height, width, top, bottom, left, right
- (CGFloat)height
{
    return self.frame.size.height;
}

- (void)setHeight:(CGFloat)newHeight
{
    CGRect newFrame = self.frame;
    newFrame.size.height = newHeight;
    self.frame = newFrame;
}

- (CGFloat)width
{
    return self.frame.size.width;
}

- (void)setWidth:(CGFloat)newWidth
{
    CGRect newFrame = self.frame;
    newFrame.size.width = newWidth;
    self.frame = newFrame;
}

- (CGFloat)top
{
    return self.frame.origin.y;
}

- (void)setTop:(CGFloat)newTop
{
    CGRect newFrame = self.frame;
    newFrame.origin.y = newTop;
    self.frame = newFrame;
}

- (CGFloat)left
{
    return self.frame.origin.x;
}

- (void)setLeft:(CGFloat)newLeft
{
    CGRect newFrame = self.frame;
    newFrame.origin.x = newLeft;
    self.frame = newFrame;
}

- (CGFloat)bottom
{
    return self.frame.origin.y + self.frame.size.height;
}

- (void)setBottom:(CGFloat)newBottom
{
    CGFloat delta = newBottom -
    (self.frame.origin.y + self.frame.size.height);
    CGRect newFrame = self.frame;
    newFrame.origin.y += delta;
    self.frame = newFrame;
}

- (CGFloat)right
{
    return self.frame.origin.x + self.frame.size.width;
}

- (void)setRight:(CGFloat)newRight
{
    CGFloat delta = newRight -
    (self.frame.origin.x + self.frame.size.width);
    CGRect newFrame = self.frame;
    newFrame.origin.x += delta;
    self.frame = newFrame;
}
@end
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并转到第 4 章对应的文件夹。

## 配方：检索变换信息

仿射变换允许你通过将对象从一个视图坐标系映射到另一个视图坐标系来更改对象的几何形状。iOS SDK 完全支持标准二维仿射变换。借助它们，你可以按你的心意和应用程序的需求对视图进行缩放、平移、旋转和倾斜。

变换在 Core Graphics 中定义，由诸如 CGAffineTransformMakeRotation() 和 CGAffineTransformScale() 之类的调用组成。这些调用构建并修改 3×3 变换矩阵。构建完成后，使用 UIView 的 transform 属性将二维仿射变换分配给 UIView 对象。

例如，你可以直接应用旋转变换。这会移除任何现有变换，并用简单的旋转替换它。名称中带 Make 的函数会创建新的变换：

```
theView.transform = CGAffineTransformMakeRotation(radians);
```

或者，你可以在视图上已经应用的任何变换之上添加缩放变换。不带 Make 一词的函数将变换作为第一个参数，并根据函数参数应用变换后返回更新后的变换：

```
CGAffineTransform scaled = CGAffineTransformScale(theView.transform, scaleX, scaleY);
theView.transform = scaled;
```

### 检索变换属性

处理变换时，iOS 可以提供与视图关联的变换的仿射表示。但是，这种表示不会准确告诉你视图被缩放或旋转了多少。配方 4-5 通过一个简单的 UIKit 分类计算缩放和旋转来解决这个问题。

仿射矩阵在 iOS 中存储为包含六个字段的结构：a、b、c、d、tx 和 ty。图 4-4 展示了这些值与其在标准仿射矩阵中位置的关系。简单的数学运算允许你从中推导出缩放和旋转，如配方 4-5 所示。注意你可以直接从变换中检索 tx 和 ty 值。如果线性代数不是你的强项，别担心：你其实不需要理解这些变换如何工作，就能成功使用它们。

除了回答“视图当前的旋转是多少？”和“它被缩放了多少？”这些问题之外，你通常还需要执行将变换后的当前几何与父坐标系关联起来的数学运算。为此，你需要能够指定元素在屏幕上的显示位置。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_186_0.png)

图 4-4 CGAffineTransform 结构通过在其字段中定义六个关键值来保存仿射变换矩阵（左）。应用仿射变换后，视图的 origin 可能不再与其 frame 的 origin 重合（右）。

视图的 center 可以顺利地从变换前过渡到变换后。该值可能会改变，尤其是在缩放之后，但无论应用了什么变换，该属性仍然有意义。center 属性始终指视图 frame 在父坐标系中的几何中心。

frame 则没有那么有韧性。旋转后，视图的 origin 可能与视图完全脱钩。请看图 4-4（右）。它展示了一个旋转后的视图位于其原始 frame（两个轮廓中较小的那个）和更新后的 frame（较大的轮廓）之上。圆圈表示旋转前和旋转后的视图 origin。

应用变换后，frame 会更新为包围视图的最小边界框。它的新 origin（外部视图的左上角）与更新后的视图 origin（顶部中间的圆圈）基本没有关联。iOS 没有提供检索该调整点的方法。

配方 4-5 引入了几个为你执行数学运算的方法。它建立了返回变换后视图角点的属性：左上、右上、左下和右下。这些坐标定义在父视图中；如果你想在图 4-4（右）顶部圆圈之上添加一个新视图，你可以将其 center 放置在 theView.transformedTopLeft。

该配方还提供了 originalFrame 方法，即使应用了变换，它也会返回图 4-4 中所示的内部（原始）frame。它以一种相当笨拙的方式实现这一点，但确实有效。

### 测试视图相交

应读者要求，配方 4-5 添加了检查两个变换后的视图是否相交的代码。该代码也适用于未变换的视图，因此你可以将其用于任意两个视图，尽管这样做有点无意义。（对于简单的未变换 frame，你可以使用 `CGRectIntersectsRect()` 函数。）这种自定义相交方法最适合那些 frame 不能表示其底层几何形状的视图，例如图 4-4 中所示的视图。

`intersectsView:` 方法对凸多边形应用轴分离算法。对于每个视图的每条边，它会测试一个视图中的所有点是否都落在该边的一侧，以及另一个视图中的所有点是否都落在另一侧。此测试基于半平面函数，该函数返回一个值，指示一个点位于边的左侧还是右侧。




只要找到一个满足此条件的边缘，`intersectsView:` 方法就会返回 **NO**。如果存在一条线能够分离一个对象中的所有点与另一个对象中的所有点，那么这两个视图在几何上就不可能相交。

如果全部八项测试都失败（第一个视图的四条边缘，第二个视图的四条边缘），该方法会断定这两个视图确实相交。它会返回 **YES**。

### 配方 4-5 获取变换值

```
@implementation UIView (Transform)
```

```
-(CGFloat)xScale
{
    CGAffineTransform t = self.transform;
    return sqrt(t.a * t.a + t.c * t.c);
}
```

```
-(CGFloat)yScale
{
    CGAffineTransform t = self.transform;
    return sqrt(t.b * b + t.d * t.d);
}
```

```
-(CGFloat)rotation
{
    CGAffineTransform t = self.transform;
    return atan2f(t.b, t.a);
}
```

```
-(CGFloat)tx
{
    CGAffineTransform t = self.transform;
    return t.tx;
}
```

```
-(CGFloat)ty
{
    CGAffineTransform t = self.transform;
    return t.ty;
}
```

```
// The following three methods move points into and out of the
// transform coordinate system whose origin is at the view center

-(CGPoint)offsetPointToParentCoordinates:(CGPoint *)aPoint
{
    return CGPointMake(aPoint.x + self.center.x,
                       aPoint.y + self.center.y);
}
```

```
- (CGPoint)pointInViewCenterTerms:(CGPoint)aPoint
{
    return CGPointMake(aPoint.x - self.center.x, aPoint.y - self.center.y);
}
```

```
- (CGPoint)pointInTransformedView:(CGPoint)aPoint
{
    CGPoint offsetItem = [self pointInViewCenterTerms:aPoint];
    CGPoint updatedItem = CGPointApplyAffineTransform(
        offsetItem, self.transform);
    CGPoint finalItem =
        [self offsetPointToParentCoordinates:updatedItem];
    return finalItem;
}
```

```
// Return the original frame without transform
- (CGRect)originalFrame
{
    CGAffineTransform currentTransform = self.transform;
    self.transform = CGAffineTransformIdentity;
    CGRect originalFrame = self.frame;
    self.transform = currentTransform;
    return originalFrame;
}
```

```
// These four methods return the positions of view elements
// with respect to the current transform
- (CGPoint)transformedTopLeft
{
    CGRect frame = self.originalFrame;
    CGPoint point = frame.origin;
    return [self pointInTransformedView:point];
}
```

```
- (CGPoint)transformedTopRight
{
    CGRect frame = self.originalFrame;
    CGPoint point = frame.origin;
    point.x += frame.size.width;
    return [self pointInTransformedView:point];
}
```

```
- (CGPoint)transformedBottomRight
{
    CGRect frame = self.originalFrame;
    CGPoint point = frame.origin;
    point.x += frame.size.width;
    point.y += frame.size.height;
    return [self pointInTransformedView:point];
}
```

```
- (CGPoint)transformedBottomLeft {
    CGRect frame = self.originalFrame;
    CGPoint point = frame.origin;
    point.y += frame.size.height;
    return [self pointInTransformedView:point];
}
```

```
// Determine if two views intersect, with respect to any
// active transforms
```

```
// After extending a line, determine which side of the half
// plane defined by that line, a point will appear
BOOL halfPlane(CGPoint p1, CGPoint p2, CGPoint testPoint) {
    CGPoint base = CGPointMake(p2.x - p1.x, p2.y - p1.y);
    CGPoint orthog = CGPointMake(-base.y, base.x);
    return (((orthog.x * (testPoint.x - p1.x)) +
             (orthog.y * (testPoint.y - p1.y))) >= 0);
}
```

```
// Utility test for testing view points against a proposed line
BOOL intersectionTest(CGPoint p1, CGPoint p2, UIView *aView) {
    BOOL t1Test = halfPlane(p1, p2, aView.transformedTopLeft);
    BOOL t2Test = halfPlane(p1, p2, aView.transformedTopRight);
    if (t1Test != t2Test) return YES;

    BOOL brTest = halfPlane(p1, p2, aView.transformedBottomRight);
    if (t1Test != brTest) return YES;

    BOOL blTest = halfPlane(p1, p2, aView.transformedBottomLeft);
    if (t1Test != blTest) return YES;

    return NO;
}
```

```
// Determine whether the view intersects a second view
// with respect to their transforms
```

```
- (BOOL)intersectsView:(UIView *)aView
{
    if (!CGRectIntersectsRect(self.frame, aView.frame)) return NO;

    CGPoint A = self.transformedTopLeft;
    CGPoint B = self.transformedTopRight;
    CGPoint C = self.transformedBottomRight;
    CGPoint D = self.transformedBottomLeft;

    if (intersectionTest(A, B, aView))
    {
        BOOL test = halfPlane(A, B, aView.transformedTopLeft);
        BOOL t1 = halfPlane(A, B, C);
        BOOL t2 = halfPlane(A, B, D);
        if ((t1 != test) && (t2 != test)) return NO;
    }

    if (intersectionTest(B, C, aView))
    {
        BOOL test = halfPlane(B, C, aView.transformedTopLeft);
        BOOL t1 = halfPlane(B, C, A);
        BOOL t2 = halfPlane(B, C, D);
        if ((t1 != test) && (t2 != test)) return NO;
    }

    if (intersectionTest(C, D, aView))
    {
        BOOL test = halfPlane(C, D, aView.transformedTopLeft);
        BOOL t1 = halfPlane(C, D, A);
        BOOL t2 = halfPlane(C, D, B);
        if ((t1 != test) && (t2 != test)) return NO;
    }

    if (intersectionTest(D, A, aView))
    {
        BOOL test = halfPlane(D, A, aView.transformedTopLeft);
        BOOL t1 = halfPlane(D, A, B);
        BOOL t2 = halfPlane(D, A, C);
        if ((t1 != test) && (t2 != test)) return NO;
    }

    A = aView.transformedTopLeft;
    B = aView.transformedTopRight;
    C = aView.transformedBottomRight;
    D = aView.transformedBottomLeft;

    if (intersectionTest(A, B, self))
    {
        BOOL test = halfPlane(A, B, self.transformedTopLeft);
        BOOL t1 = halfPlane(A, B, C);
        BOOL t2 = halfPlane(A, B, D);
        if ((t1 == test) && (t2 == test)) return NO;
    }
    if (intersectionTest(B, C, self))
    {
        BOOL test = halfPlane(B, C, self.transformedTopLeft);
        BOOL t1 = halfPlane(B, C, A);
        BOOL t2 = halfPlane(B, C, D);
        if ((t1 == test) && (t2 == test)) return NO;
    }
    if (intersectionTest(C, D, self))
    {
        BOOL test = halfPlane(C, D, self.transformedTopLeft);
        BOOL t1 = halfPlane(C, D, A);
        BOOL t2 = halfPlane(C, D, B);
        if ((t1 == test) && (t2 == test)) return NO;
    }
    if (intersectionTest(D, A, self))
    {
        BOOL test = halfPlane(D, A, self.transformedTopLeft);
        BOOL t1 = halfPlane(D, A, B);
        BOOL t2 = halfPlane(D, A, C);
        if ((t1 == test) && (t2 == test)) return NO;
    }
    return YES;
}
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章的文件夹。

## 显示和交互特性

除了物理屏幕布局外，`UIView` 类还提供了控制视图外观以及用户是否可以与之交互的属性。每个视图都使用一个透明度因子（alpha），其值介于不透明和透明之间。通过发出 `[myView setAlpha:value]` 或设置 `myView.alpha` 属性来调整此值，其中 alpha 值介于 0.0（完全透明）和 1.0（完全不透明）之间。这是淡入和淡出视图的一种极佳方式。使用 `hidden` 属性可以完全隐藏视图，且无需动画效果。

您可以为任何视图的背景分配颜色。例如，以下属性将您的视图设为红色：

```
myView.backgroundColor = [UIColor redColor];
```

此属性对不同视图类的影响方式各不相同，具体取决于这些视图是否包含遮挡背景的子视图。通过将视图的背景色设置为 clear（清除色），即可创建透明背景，如下所示：

```
myView.backgroundColor = [UIColor clearColor];
```

无论您是否能看到背景，每个视图都提供背景色属性。使用高亮度的对比色背景是直观可视化视图真实范围的好方法。当您对 iOS 开发还是新手时，为视图着色可以为您提供关于屏幕上什么存在、什么不存在以及每个组件位于何处的具体感知。

并非所有颜色都是纯色。`UIColor` 类允许您像使用纯色一样使用平铺图案。`colorWithPatternImage:` 方法返回一个由您提供的图案图像构建的 `UIColor` 实例。此方法有助于构建您可用于为视图着色的纹理。

`userInteractionEnabled` 属性控制用户是否可以触摸并与特定视图进行交互。对于大多数视图，此属性的默认值为 **YES**。对于 `UIImageView`，其默认值为 **NO**，这常常令初学者开发者感到困扰。他们通常将 `UIImageView` 用作背景，却不明白为什么他们的开关、文本输入框和按钮不起作用。请务必为任何需要接受触摸的视图启用此属性，无论是为其自身还是为其可能包含按钮、开关、选择器和其他控件的子视图启用。如果您发现某些项目似乎对触摸无响应，请检查该项目及其父级项的 `userInteractionEnabled` 属性值。

对于您在交互区域上层叠的任何仅显示视图，请禁用此属性。例如，要通过透明全屏视图显示非交互式覆盖层时钟，请将其 `userInteractionEnabled` 标志分配为 **NO** 来禁用其交互。这允许触摸穿透该视图并落入应用程序的实际交互区域下方。`userInteractionEnabled` 标志设置为 **NO** 的视图不仅停止该被标志的视图接收触摸；这些触摸还会继续穿过该视图到达任何底层视图。若要创建“请稍候”样式的阻挡器，请务必为您的覆盖层启用用户交互。这会捕获用户点击并防止用户访问该覆盖层背后的主要界面。

在过渡期间，您也可能希望禁用交互，以确保在视图动画播放过程中用户点击不会触发操作。不需要的触摸可能会造成问题，尤其是对于游戏和拼图。

## UIView 动画

`UIView` 动画是使用 iOS 作为开发平台的奇怪但美妙的优点之一。它使您在更新视图时能够创建视觉变化的动态表达，产生增强用户体验的平滑动画效果。最重要的是，这一切的发生并不需要您做太多工作。





UIView 动画非常适合在视图的当前状态与变更状态之间搭建一座视觉桥梁。借助它们，你可以强调视觉变化，并创建出把这些变化串联起来的动画。可以动画化的变化包括以下几类：

-   位置变化——通过更新视图的 center 让视图在屏幕上移动
-   尺寸变化——更新视图的 frame 和 bounds
-   拉伸变化——更新视图的内容拉伸区域
-   透明度变化——改变视图的 alpha 值
-   颜色变化——更新视图的背景色
-   旋转、缩放和平移变化——基本上，你应用到视图上的任何仿射变换

在 3.x 与 4.x SDK 之间，动画经历了一次彻底的重新设计。从 4.x SDK 开始，开发者有了一种使用全新的 Objective-C blocks 范式来简化动画任务的方式。尽管你仍然可以使用最初的动画事务技术，但新的替代方案提供了更简便的做法，而且 Apple 文档明确不鼓励使用旧式方法。

> **注意**
> 
> 大多数 Apple 原生动画持续约三分之一或半秒。在处理辅助视图（扮演类似 Apple 键盘或警告框的配角）时，你可能希望让动画时长与这些时间相匹配。调用 [UIApplication statusBarOrientationAnimationDuration] 可获取一个标准时间间隔。

## 使用 Blocks 构建动画

Blocks 构造简化了你代码中基础动画效果的创建。请看下面这段代码，它用一个内嵌 block 中的单条语句为视图产生淡出效果：

```
[UIView animateWithDuration:1.0f
 animations:^{
     contentView.alpha = 0.0f;
 }];
```

添加一个 completion block 可以让你在动画结束后进行收尾清理。下面这段代码让内容视图淡出，并在动画完成时将其从父视图中移除：

```
[UIView animateWithDuration:1.0f
 animations:^{
     contentView.alpha = 0.0f;
 }
 completion:^(BOOL done) {
     [contentView removeFromSuperview];
 }];
```

当你需要为动画添加更多选项时，一个功能完备的基于 blocks 的方法（animateWithDuration:delay:options:animations:completion:）既提供了传递动画选项（以掩码形式）的方式，也提供了延迟动画的方式（从而可以简单地实现动画“链接”）。

在使用动画常量时，务必使用现代的 UIViewAnimationOptions 系列，它们的名称中都带有 Options 一词。像 UIViewAnimationCurveEaseInOut 这样的旧常量在 iOS 4.x 之后的调用中无法工作。

有时，有必要确保某个视图属性的更改不被纳入动画。当你无法确定视图更改会在何处被调用时，这一点尤其有用，例如从开发者创建的动画 block 内部，或从某些已经处于动画 block 中的系统方法内部调用时。在 iOS 7 中，Apple 在 UIView 上提供了 performWithoutAnimation: 方法，它接受一个 block，很像那些动画方法。block 内部的任何视图属性更改都将被排除在动画之外，即使是从一个外层封装的动画 block 中调用也是如此。

## 配方：让视图淡入淡出

有时，你想在屏幕上添加一些覆盖在视图之上、但本身并不做任何事的信息。例如，你可能想显示一个高分榜、一些说明，或者提供一个与上下文相关的工具提示。配方 4-6 演示了如何使用 UIView 动画 block 让视图淡入和淡出视野。本配方遵循最基本的动画做法。它创建一个设置 alpha 属性的视图动画 block。

注意这段代码如何控制右侧栏按钮项的行为。点击后，它会被立即禁用，直到动画结束。动画的 completion block 会重新启用该按钮，并把按钮文本和回调选择器翻转到相反的状态。这使得按钮可以在开与关之间切换动画，也可以从关再切回开。

### 配方 4-6 对视图 alpha 属性的透明度变化进行动画

```
-(void)fadeOut:(id)sender
{
    self.navigationItem.rightBarButtonItem.enabled = NO;
    [UIView animateWithDuration:1.0
        animations:^{
            // Here's where the actual fade out takes place
            imageView.alpha = 0.0f;
        }
        completion:^(BOOL done){
            self.navigationItem.rightBarButtonItem.enabled = YES;
            self.navigationItem.rightBarButtonItem =
                BARBUTTON(@"Fade In", @selector(fadeIn:));
        }];
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章对应的文件夹。

## 配方：交换视图

UIView 动画 block 并不限制你只能做单一更改。你可以在一个动画 block 中放入任意多个动画差异。配方 4-7 将尺寸变换与透明度变化结合起来，以创建更引人注目的动画。它通过同时向动画 block 添加多条指令来实现这一点。本配方一次执行五个动作。它让一个视图放大并淡入到位，同时让另一个视图缩小并淡出，然后在子视图数组列表中交换这两个视图。

你会想要通过缩小 back 对象并使其透明，为它的初始动画做好准备。当 swap 方法首次执行时，该视图将准备好出现并放大到合适尺寸。与配方 4-6 一样，completion block 会重新启用右侧的栏按钮，从而允许连续点击。

### 配方 4-7 在动画 block 中组合多个视图更改

### 实现 TestBedViewController

```
- (void)swap:(id)sender
{
    self.navigationItem.rightBarButtonItem.enabled = NO;
    [UIView animateWithDuration:1.0
        animations:^
        {
            frontObject.alpha = 0.0f;
            backObject.alpha = 1.0f;
            frontObject.transform = CGAffineTransformMakeScale(0.25f, 0.25f);
            backObject.transform = CGAffineTransformIdentity;
            [self.view exchangeSubviewAtIndex:0 withSubviewAtIndex:1];
        }
        completion:^(BOOL done) {
            self.navigationItem.rightBarButtonItem.enabled = YES;
            // Swap the view references
            UIImageView *tmp = frontObject;
            frontObject = backObject;
            backObject = tmp;
        }];
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章对应的文件夹。

## 配方：翻转视图

过渡效果扩展了 UIView 动画 block，以增添更多视觉魅力。几种过渡样式正如其名称所示。你可以把视图翻转到背面，也可以像“地图”应用那样把视图向上或向下卷曲。配方 4-8 演示了如何将这些过渡效果纳入你的界面。

以下是 iOS 7.0 中过渡效果集合的列表。你可以看到有四个翻转、两个卷曲、一个交叉溶解，以及一个“什么都不做”的 no-op 选项：

-   UIViewAnimationOptionTransitionNone
-   UIViewAnimationOptionTransitionFlipFromLeft
-   UIViewAnimationOptionTransitionFlipFromRight
-   UIViewAnimationOptionTransitionFlipFromTop
-   UIViewAnimationOptionTransitionFlipFromBottom
-   UIViewAnimationOptionTransitionCurlUp
-   UIViewAnimationOptionTransitionCurlDown
-   UIViewAnimationOptionTransitionCrossDissolve

配方 4-8 使用基于 block 的 transitionFromView:toView:duration:options:completion: API。该方法通过把视图从其父视图中移除，并把新视图添加到初始视图的父视图中，来替换一个视图。它会在给定的时长内对此进行动画，并使用 options 标志中指定的过渡效果。配方 4-8 使用了一个从左翻转的过渡效果，不过你可以按需使用其他任何过渡效果。

相关的 transitionWithView:duration:options:animations:completion: 方法提供了更大的灵活性。它接受一个 animations block 作为参数，从而允许完全自定义的过渡效果。你可以用它来创建缩小/放大、翻转以及其他复杂的视图过渡动画。

如果你使用了约束（参见第 5 章），你也必须重新定义它们。移除一个子视图会使所有引用该视图的约束失效，并将它们从父视图中移除。

### 配方 4-8 将过渡效果与 UIView 动画结合使用

```
- (void)flip:(id)sender {
    self.navigationItem.rightBarButtonItem.enabled = NO;
    UIView *toView = fromPurple ? maroon : purple;
    UIView *fromView = fromPurple ? purple : maroon;
    [UIView transitionFromView:fromView
                    toView:toView
                  duration:1.0f
                   options:UIViewAnimationOptionTransitionFlipFromLeft
                 completion:^(BOOL done){
                     self.navigationItem.rightBarButtonItem.enabled = YES;
                     fromPurple = !fromPurple;
                     CENTER_VIEW(self.view, toView);
                 }];
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章对应的文件夹。

## 配方：使用 Core Animation 过渡效果

除了 UIView 动画之外，iOS 还支持作为其 Quartz Core 框架一部分的 Core Animation。Core Animation API 为你的 iOS 应用提供了高度可定制的动画解决方案。具体来说，它提供了内置的过渡效果，可实现配方 4-8 中那种视图到视图的更改，同时还提供了大量其他基础动画可能性，这些超出了本章的范围。





### 注意
随着 iOS 的每个版本发布，苹果持续向 UIKit 直接添加了更多 Core Animation 功能。iOS 7 为 UIView 引入了关键帧动画——这一功能此前需要 Core Animation 才能实现。

Core Animation 过渡效果通过实现上的些许差异扩展了 `UIView` 动画词汇。`CATransitions` 作用于图层而非视图。图层是与 `UIViews` 关联的 Core Animation 渲染表面。在使用 Core Animation 时，你将 `CATransitions` 应用于视图的默认图层（`myView.layer`），而不是视图本身。

使用这些过渡效果时，你不再像使用 `UIView` 动画那样通过 `UIView` 设置参数。创建一个 Core Animation 对象，设置其参数，然后将带有参数的过渡效果添加到图层：

```
CATransition *animation = [CATransition animation];
animation.delegate = self;
animation.duration = 1.0f;
animation.type = kCATransitionMoveIn;
animation.subtype = kCATransitionFromTop;

// 在此处执行某种视图交换或移除操作

[myView.layer addAnimation:animation forKey:@"move in"];
```

动画同时使用类型和子类型。类型指定使用的过渡种类。子类型设置其方向。类型和子类型共同决定当你对视图应用动画时，视图应如何表现。

Core Animation 过渡效果与前面配方中讨论的 `UIViewAnimationTransitions` 不同。Cocoa Touch 提供四种类型的 Core Animation 过渡效果，这在配方 4.9 中有重点介绍。可用类型包括交叉淡化、推入（一个视图将另一个视图推离屏幕）、显现（一个视图从另一个视图上滑开）和覆盖（一个视图滑到另一个视图上）。后三种类型允许你通过使用子类型指定过渡的运动方向。显然，交叉淡化没有方向，因此不使用子类型。

由于 Core Animation 是 Quartz Core 框架的一部分，在使用这些功能时，必须在代码中使用 `@import QuartzCore`。

### 注意
苹果的 Core Animation 功能包含围绕 Objective-C 类构建的 2D 和 3D 例程。这些类为你的 iOS 和 Mac 应用程序提供图形渲染和动画。Core Animation 避免了许多与例如直接 OpenGL 相关的低级开发细节，同时保留了处理分层视图图层的简洁性。

```
[UIView animateWithDuration:0.3f
animations:restoreToOriginal completion:reenable]);
CompletionBounceLarge = ^(BOOL finished){
[NSThread sleepForTimeInterval:0.5f]; // 短暂暂停
[UIView animateWithDuration:0.3f
animations:makeLarge completion:shrinkBack]);
};
// 开始动画
[UIView animateWithDuration: 0.1f
animations:makeSmall completion:bounceLarge];
}
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章的文件夹。

## 配方：关键帧动画

虽然嵌套动画块和完成块可用于创建相当高级的动画，但复杂性可能会迅速变得难以驾驭。在 iOS 7 中，苹果向 UIKit 引入了关键帧动画，这是一种适用于高级需求的强大动画。这些动画极大地简化了创建复杂效果（如配方 4-10 中的弹跳）的过程。关键帧动画此前需要深入 Core Animation，但现在，这个强大的动画工具可以直接从 UIKit 获取。

在传统的关键帧动画中，你提供动画序列的重要帧及其在动画中的预期时间戳，系统负责渲染所有中间帧以提供平滑的动画。关键帧动画的最简单形式是只提供起始帧和结束帧，让动画系统处理其余部分。

要在 UIKit 中使用关键帧动画，使用 animateKeyframesWithDuration:delay:options:animations:completion: 开始一个关键帧动画块。在动画块内，使用 addKeyframeWithRelativeStartTime:relativeDuration:animations: 设置每个重要参考帧——或者在此情况下，每个可动画的 UIView 属性——以及该特定帧的开始时间和持续时间。关键帧动画块将在适当的时间和持续时间按顺序动画。

关键帧与其他动画方法之间的一个关键区别：在关键帧动画中，开始时间和持续时间在 0.0 和 1.0 之间变化，表示动画进度的百分比。0.0 表示整体动画的开始，1.0 表示完整动画的结束。对于一个 2 秒的动画，开始时间为 0.5 对应动画中的 1 整秒。

配方 4-11 复制了配方 4-10 的功能，这次使用关键帧动画。不需要辅助类，代码也更容易编写、理解和管理。

### 配方 4-11 关键帧动画

```
- (void)bounce
{
    // 准备动画
    self.navigationItem.rightBarButtonItem.enabled = NO;
    bounceView.transform = CGAffineTransformMakeScale(0.0001f, 0.0001f);
    bounceView.center = RECTCENTER(self.view.bounds);

    // 开始关键帧动画
    [UIView animateKeyframesWithDuration:0.6
        delay:0.0
        options:UIViewKeyframeAnimationOptionCalculationModeCubic
        animations:^{
        // 隐含的第一个关键帧 – 当前视图（微小）
        // 第二个关键帧 – 使视图变大
        [UIView addKeyframeWithRelativeStartTime:0.0
        relativeDuration:0.5
        animations:^{
        bounceView.transform =
        CGAffineTransformMakeScale(1.15f, 1.15f);
        }];

        // 第三个关键帧 – 缩小到正常
        [UIView addKeyframeWithRelativeStartTime:0.5
        relativeDuration:0.5
        animations:^{
        bounceView.transform =
        CGAffineTransformIdentity;
        }];
        completion:^(BOOL finished) {
        [self enable:YES];
        }];
    }
}
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章的文件夹。

```
[UIView animateWithDuration:0.3f
animations:restoreToOriginal completion:reenable}];
Completion bounceLarge = ^(BOOL finished){
[NSThread sleepForTimeInterval:0.5f]; // 短暂暂停
[UIView animateWithDuration:0.1f
animations:makeLarge completion:shrinkBack});
// 开始动画
[UIView animateWithDuration: 0.1f
animations:makeSmall completion:bounceLarge];
}
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章的文件夹。

## 配方：关键帧动画

虽然嵌套动画块和完成块可用于创建相当高级的动画，但复杂性可能会迅速变得难以驾驭。在 iOS 7 中，苹果向 UIKit 引入了关键帧动画，这是一种适用于高级需求的强大动画。这些动画极大地简化了创建复杂效果（如配方 4-10 中的弹跳）的过程。关键帧动画此前需要深入 Core Animation，但现在，这个强大的动画工具可以直接从 UIKit 获取。

在传统的关键帧动画中，你提供动画序列的重要帧及其在动画中的预期时间戳，系统负责渲染所有中间帧以提供平滑的动画。关键帧动画的最简单形式是只提供起始帧和结束帧，让动画系统处理其余部分。

要在 UIKit 中使用关键帧动画，使用 animateKeyframesWithDuration:delay:options:animations:completion: 开始一个关键帧动画块。在动画块内，使用 addKeyframeWithRelativeStartTime:relativeDuration:animations: 设置每个重要参考帧——或者在此情况下，每个可动画的 UIView 属性——以及该特定帧的开始时间和持续时间。关键帧动画块将在适当的时间和持续时间按顺序动画。

关键帧与其他动画方法之间的一个关键区别：在关键帧动画中，开始时间和持续时间在 0.0 和 1.0 之间变化，表示动画进度的百分比。0.0 表示整体动画的开始，1.0 表示完整动画的结束。对于一个 2 秒的动画，开始时间为 0.5 对应动画中的 1 整秒。




配方 4-11 复现了配方 4-10 的功能，这次使用关键帧动画。不需要辅助类，并且代码在编写、理解和维护方面都显著更简单。

### 配方 4-11 关键帧动画

```
- (void)bounce
{
    // Prepare for animation
    self.navigationItem.rightBarButtonItem.enabled = NO;
    bounceView.transform = CGAffineTransformMakeScale(0.0001f, 0.0001f);
    bounceView.center = RECTCENTER(self.view.bounds);

    // Begin the key frame animation
    [UIView animateKeyframesWithDuration:0.6
        delay:0.0
        options:UIViewKeyframeAnimationOptionCalculationModeCubic
        animations:^
        {
            // Implied first key frame – current view (tiny)
            // Second key frame – make view big
            [UIView addKeyframeWithRelativeStartTime:0.0
                relativeDuration:0.5
                animations:^
                {
                    bounceView.transform =
                    CGAffineTransformMakeScale(1.15f, 1.15f);
                }];

            // Third key frame – shrink to normal
            [UIView addKeyframeWithRelativeStartTime:0.5
                relativeDuration:0.5
                animations:^
                {
                    bounceView.transform =
                    CGAffineTransformIdentity;
                }];
        }
        completion:^(BOOL finished) {
            [self enable:YES];
        }];
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 4 章对应的文件夹。

## 配方：图像视图动画

除了显示静态图片外，`UIImageView` 类还支持内置动画序列。加载图像单元数组后，你可以让实例播放这些动画。配方 4-12 展示了具体做法。

首先创建一个数组，用从文件加载的各个图像填充它，并将其赋给 `UIImageView` 实例的 `animationImages` 属性。将 `animationDuration` 设置为显示数组中所有图像的总循环时间。最后，通过发送 `startAnimating` 消息开始动画。（还有与之匹配的 `stopAnimating` 方法可供使用。）

将带动画的图像视图添加到界面后，你可以把它放在单一位置，也可以像动画任何其他 `UIView` 实例那样对它进行动画。

### 配方 4-12 使用 UIImageView 动画

```
NSMutableArray *butterflies = [NSMutableArray array];

// Load the butterfly images
for (int i = 1; i <= 17; i++) {
    [butterflies addObject:[UIImage imageWithContentsOfFile:
        [[NSBundle mainBundle]
        pathForResource: [NSString stringWithFormat:@".bf_%d", i]
        ofType:@"png"]]];
}

// Create the view
UIImageView *butterflyView = [[UIImageView alloc]
    initWithFrame:CGRectMake(40.0f, 300.0f, 100.0f, 51.0f)];

// Set the animation cells and duration
butterflyView.animationImages = butterflies;
butterflyView.animationDuration = 0.75f;
[butterflyView startAnimating];

// Add the view to the parent
[self.view addSubview:butterflyView];
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 4 章对应的文件夹。

## 总结

UIView 提供了用户看到并与之交互的组件。正如本章所示，即使在其最基本的形态下，UIView 也提供了令人难以置信的灵活性和强大功能。你已经了解了如何使用视图在屏幕上构建元素、按标签或名称检索视图，以及引入引人注目的动画。以下是在继续之前，你可能想要考虑的关于本章所见配方的一些想法：

- 当你处理多个视图时，应始终将层级牢记于心。使用视图层级术语来掌控你的视图，并始终向用户呈现恰当的视觉上下文。

- 不要让 Core Graphics/UIKit 的中心点二分法阻碍你。使用那些帮助你在这些结构之间转换的函数来产生你需要的结果，尤其是在处理不使用变换的简单视图时。

- 与标签交朋友，无论是数字标签还是自定义命名标签。它们提供对视图的直接访问，就像程序的符号表提供对变量的访问一样。它们并不邪恶或错误，并且可以在你的开发术语中发挥有益作用。

- 掌控变换。它们只是数学。变换不应妨碍你检索有关视图的信息，无论是确定当前旋转或缩放值，还是视图角点的位置。变换在许多 iOS 开发领域提供了令人难以置信的强大功能，本章的配方添加了一些调整，确保你需要的信息和控制在你需要时随时可用。

- 块非常棒。使用它们来简化你的生活、代码和动画。

- 让一切动起来。动画不必喧闹、花哨或设计糟糕。iOS SDK 强大的动画支持使你能够在用户任务之间添加平滑过渡。iOS 体验的特点就是微妙、简短、平滑的过渡。

- 本章大部分内容侧重于直接视图层级和放置，适用于你自己掌控视图布局的情况。阅读第 5 章中关于声明式约束和 Auto Layout 的内容，了解一种更好、更强大的视图布局管理方式。

# 视图约束

Auto Layout 彻底改变了开发者创建用户界面（UI）的方式。它提供了一个灵活而强大的系统，用于描述视图及其内容彼此之间以及与它们所占父视图之间的关系。与过去手动管理的框架几何、弹簧和支柱相比，这项技术提供了对布局的惊人控制以及更广泛的定制范围。Apple 通过新的设备屏幕尺寸和在运行时动态改变 UI 的新 API，推动开发者采用这项技术。在 Auto Layout 出现之前，处理这些场景很困难，甚至不可能。

使用 Auto Layout，布局视图就像描述视图之间的关系并让 iOS 完成适当放置视图的繁重工作一样简单。此外，当你定义视图之间的关系和动态布局属性，而不是硬编码原点和尺寸时，视图对象将能够正确地对方向变化、不同设备尺寸或宽高比，甚至由于本地化或用户使用 Dynamic Type 的偏好而导致的标签大小变化做出行为和反应。

本章介绍代码级 Auto Layout 约束开发。约束定义视图彼此之间以及与它们所占窗口和父视图之间的关系。iOS 处理这些约束以定义每个视图的实际框架几何。

**注意**

Auto Layout 是一个深入而广泛的主题，很容易写满一整本书。这里只是略作介绍。若想全面了解 Auto Layout，并获得更深入的分析和示例（包括在 Interface Builder（IB）中的使用），请参阅 Erica Sadun 的《Auto Layout Demystified》最新版，该书也由 Addison-Wesley 出版。

## 什么是约束？

约束是允许你向 iOS 描述视图布局的规则。它们限制视图彼此之间的关系，并指定它们可以如何布局。使用约束，你可以说“这些项目始终水平排成一行”或“此项目会调整自身大小以匹配该项目的高度。”约束提供了一种布局语言，你可以将其添加到视图中以描述几何关系。

iOS 通过约束满足系统负责满足这些要求。规则必须合理。一个视图不能既在另一个视图的左侧_又_在其右侧。使用约束时的一个关键挑战是确保规则严格一致。当你的规则失败时，它们会大声失败。Xcode 会为你提供详细的日志，解释可能出了什么问题。

另一个关键挑战是确保你的规则足够具体。约束不足的界面在面对许多可能的布局解决方案时可能会产生意外结果。你可能要求一个视图位于另一个视图的右侧，但除非你告诉系统其他情况，否则最终可能得到右侧视图位于屏幕顶部、左侧视图位于底部的布局——因为那一条规则没有对垂直方向作任何说明。

约束允许你设计分辨率无关的应用。在引入未来神奇的 5 英寸 iPhone 之前，为 4 英寸 iPhone 构建的基于约束的应用应该无需更新代码即可在新设备上运行。

对于将要本地化的应用，使用约束而不是为每种语言创建单独的 XIB。一个基于约束的 XIB 可以适应多种本地化。

约束既可以在 IB 中以可视化方式声明，也可以在应用程序源代码中以编程方式声明。Xcode 5 在 IB 中引入了许多 Auto Layout 改进。IB 方法简单易用，布局也很容易。本章侧重于代码。它提供了以代码为中心的示例，帮助你在 Objective-C 中构建常见的视图约束。

## 约束属性

约束使用由属性和关系组成的有限几何词汇。属性是约束系统的“名词”，描述视图对齐矩形内的位置。对齐矩形将稍后详细介绍，但就目前而言，你可以将它们视为与视图的框架密切相关。关系是“动词”，指定属性之间如何相互比较。

属性名词涉及物理几何。约束提供了以下视图属性词汇：

- **左、右、上和下**——视图对齐矩形在视图左侧、右侧、顶部和底部的边缘。它们对应于视图的最小 X、最大 X、最小 Y 和最大 Y 值。

- **前导和尾随**——视图对齐矩形的前导和尾随边缘。在从左到右（类似英语）的系统中，它们对应于“左”（前导）和“右”（尾随）。在阿拉伯语或希伯来语等从右到左的语言环境中，这些角色会翻转。右侧是前导，左侧是尾随。

在使应用程序国际化时，始终优先使用前导和尾随而不是左和右。这使得在使用阿拉伯语和希伯来语等从右到左的语言时，你的界面能够正确翻转。

- **宽度和高度**——视图对齐矩形的宽度和高度。



- centerX 和 centerY——视图对齐矩形的 x 轴和 y 轴中心。
- baseline——对齐矩形的基线，通常位于其 bottom 属性上方一个固定偏移处。

关系运算符用于比较值。约束数学仅限于三种关系：设置相等，或设置用于比较的下界和上界。你可以使用以下布局关系：

- 小于等于关系——NSLayoutRelationLessThanOrEqual
- 相等——NSLayoutRelationEqual
- 大于等于关系——NSLayoutRelationGreaterThanOrEqual

你可能认为这三种关系能提供的操作空间不大。然而，这三种关系涵盖了用户界面布局所需的全部内容。它们提供了设置具体值以及应用最大值和最小值限制的方法。

## 约束数学

所有约束，无论以何种方式创建，本质上都是以下形式的等式或不等式：

```
y (relation) m * x + b
```

如果你有数学背景，可能见过更接近这种形式，其中 R 表示 y 与右侧计算值之间的关系：

```
y R m * x + b
```

y 和 x 是刚才上面读到的那类视图属性，例如 width、centerY 或 top。这里，m 是常量缩放因子，b 是常量偏移。例如，你可能会说：“视图 B 的左侧应位于视图 A 右侧往右 15 点的位置。”由此得到的关系方程大致如下：

```
View B's left = View A's right + 15
```

这里，关系是相等，常量偏移（b）为 15，缩放因子（即乘数 m）为 1。我们在这里特意让上面的方程看起来不像代码，因为正如你将看到的，在 Objective-C 中你不会直接使用代码来声明约束。

约束不必使用严格相等。它们也可以使用不等式关系。例如，你可能会说：“视图 B 的左侧应至少位于视图 A 右侧往右 15 点的位置”，或者

```
View B's left >= View A's right + 15
```

偏移量让你可以在项目之间放置固定间隙，乘数则让你进行缩放。缩放在布局网格图案时尤其有用，它让你可以按某个视图的高度进行相乘，而不只是向相邻视图添加固定距离。

## 约束定律

尽管你可以把约束看作严格的“数学”，但它们实际上只是偏好。iOS 会寻找一个最符合你的约束的布局方案；该方案未必总是唯一的。以下是关于约束的几个基本事实：

- 约束是关系，而不是方向性的。你不需要先求出右侧来计算左侧。
- 约束具有优先级。优先级在数值上从 0 到 1,000。Auto Layout 系统使用优先级对约束进行排序。较高优先级总是先于较低优先级得到满足。优先级 99 总是在优先级 100 之后被考虑。在布局期间，系统会遍历你添加的任何约束，并尝试满足所有约束。优先级在决定哪个约束的影响力较小时发挥作用。如果两者发生冲突，优先级 99 的约束会被打破，以让位于优先级 100 的约束。

你能指定的最高优先级是“required”（即 UILayoutPriorityRequired）（值 1,000），它也是默认值。required 优先级应被精确满足——例如，“此按钮的大小必须正好如此。”因此，当你指定不同的优先级时，实际上是在削弱该约束在整个布局系统中的影响力。

即使 required 优先级，在约束发生冲突时也可能被覆盖。如果你的约束没有完美平衡，而你的 100x100 视图最终以 102x107 呈现，不要感到震惊。表 5-1 详述了若干优先级预设及其值。

| 类型 | 值 |
|---|---|
| UILayoutPriorityRequired（默认） | 1,000 |
| UILayoutPriorityDefaultHigh | 750 |
| UILayoutPriorityDefaultLow | 250 |
| UILayoutPriorityFittingSizeLevel | 50 |

- 除优先级之外，约束没有任何自然的“顺序”。所有相同优先级的约束会同时被考虑。如果你需要某个约束优先，就给它分配比其他约束更高的优先级。
- 约束可以被近似。可选约束会尝试优化其结果。考虑约束“视图 2 的顶边应与视图 1 的底边处于同一位置。”约束系统会尝试通过最小化它们之间的距离来将这两个视图挤压到一起。如果其他约束阻止它们接触，系统会将它们放置得尽可能接近，以最小化两个属性之间的绝对距离。
- 约束可以具有循环。只要所有项目都得到满足，哪个元素引用哪个元素并不重要。不要为交叉引用担心。在这个声明式系统中，循环引用是可以的，你不会遇到无限循环问题。
- 约束是可动画的。你可以使用 `UIView` 动画从一组约束逐渐过渡到另一组约束。在动画块中，更改约束后调用 `layoutIfNeeded`，视图就会从先前的约束布局动画到新布局。
- 约束可以引用视图的兄弟视图。只要两个视图具有共同的视图祖先，你就可以将一个视图的子视图的中心点与另一个完全不同的视图的中心点对齐。例如，你可以创建一个复杂的文本输入视图，并将其最右侧按钮的 right 属性与下方嵌入的图像视图的 right 属性对齐。这里只有一个限制，接下来会说明。
- 约束不应跨越边界系统。不要为了对齐而进出滚动视图、集合视图和表格视图。如果存在某种具有自身边界系统的内容视图，你要避免从它跳转到另一个视图中的完全不同的边界系统。这样做可能不会导致应用崩溃，但这不是一个好主意，而且 Auto Layout 对此支持不佳。
- Auto Layout 可能与变换配合不佳。将变换与 Auto Layout 混用时需谨慎，尤其是包含旋转的变换。
- Auto Layout 不适用于 iOS 7 UIKit Dynamics。你可以在任何受动态行为影响的视图内部使用 Auto Layout，但不能将 Auto Layout 视图放置与动态动画器管理结合使用。
- Auto Layout 可与 iOS 7 动态效果配合使用。`UIMotionEffect` 实例应用的视觉变化不会干扰你的底层布局，因为它们只影响视图的图层。
- 约束可能在运行时失败。如果你的约束无法解析（参见本章末尾的示例）并发生冲突，运行时系统会选择忽略哪些约束，以便呈现它能够呈现的任何视图布局。这通常很丑陋，而且几乎总是不是你想要的视觉效果。Auto Layout 会将出错的详尽描述发送到你的 Xcode 控制台。使用这些报告来修复约束，使它们彼此协调。
- 格式错误的约束会中断应用执行。与约束冲突不同，约束冲突会产生错误消息但允许应用继续运行；某些约束调用实际上会通过未处理的异常使应用崩溃。例如，如果你将一个约束格式字符串（例如 `@"V:[view1]-|"`，它在字母 V 后缺少冒号）传递给约束创建方法，你将遇到运行时异常：

> 由于未捕获的异常 'NSInvalidArgumentException' 而终止应用，原因：'无法解析约束格式'。

此错误无法在编译期间检测到；你必须手动仔细检查格式字符串。在 IB 中设计约束有助于避免拼写错误导致的糟糕情况。




- 约束必须引用至少一个视图。你可以创建一个没有任何项目的约束，并且编译该代码时不会产生警告，但代码在运行时将引发异常。

- 警惕无效的属性配对。你不能合法地将一个视图的左边缘与另一个视图的高度匹配。无效的配对会引发运行时异常。具体来说，你不应该将大小属性与边缘属性混合使用。通常你可以猜测哪些配对是有问题的，因为它们没有意义。

> **注意**
>
> 处理约束会增加各种新的、美妙的在运行时使你的应用崩溃的方式。在开发和测试基于约束的应用时务必极其小心，并构建测试以确保在尽可能多的场景中检查其操作。希望有人能构建一个约束验证器，至少能捕获像 @"[myView]" 这样缺少闭合括号的视觉格式约束等简单类型。

## 约束与框架

Auto Layout 约束基于第四章“组装视图和动画”中介绍的相同底层框架几何结构工作。视图上的约束最终解析为一个框架。Auto Layout 的大部分威力在于在布局 UI 时正确处理具有动态和多样化内容的视图。UIView 支持另外两个属性——固有内容大小和对齐矩形——它们扩展了传统的框架几何结构，允许 Auto Layout 在视图之间建立适当的关系。

### 固有内容大小

在 Auto Layout 下，视图的内容在其布局中扮演与其约束同等重要的角色。这通过每个视图的 `intrinsicContentSize` 来表达。该方法描述了在不挤压或裁剪数据的情况下表达视图完整内容所需的最小空间。它源自每个视图呈现的内容的自然属性。

例如，对于图像视图，这对应于它所呈现的图像的大小。较大的图像需要较大的固有内容大小。对于标签，这随其字体和文本量而变化。随着字体变化，标签的固有内容高度也会变化。随着所选字体的文本长度增加或减少，标签的固有内容宽度也会相应调整。

视图的固有尺寸允许 Auto Layout 使视图的框架最佳匹配其自然内容。避免欠约束或模糊的布局通常需要在每个轴上设置两个属性。当视图具有固有内容大小时，该大小占两个属性中的一个。例如，你可以将基于文本的控件或图像视图放置在其父视图的中心，其布局将不会模糊。固有内容大小加上位置组合在一起，实现了完全指定的放置。实际上，固有内容大小由布局系统解析为实际的约束。

当你更改视图的内容时，调用 `invalidateIntrinsicContentSize` 以便让 Auto Layout 知道在下一次布局传递时重新计算。

### 压缩阻力与内容拥抱

两个属性影响 Auto Layout 如何考虑固有内容大小。顾名思义，压缩阻力指的是视图保护其内容的方式。具有高压缩阻力的视图会抵制缩小。它不允许内容被裁剪。内容拥抱优先级指的是视图希望避免核心内容周围的额外填充或核心内容的拉伸（例如，使用缩放内容模式的图像视图）的方式。可以为视图的每个轴设置这些优先级（通过 `setContentCompressionResistancePriority:forAxis:` 和 `setContentHuggingPriority:forAxis:`）。

### 对齐矩形

约束采用与传统手动布局不同的方法来处理框架。框架描述了在屏幕上放置视图的位置以及这些视图的大小。在布局视图时，约束使用一种称为对齐矩形的相关几何元素。

当开发者创建复杂的视图时，他们可能会引入视觉装饰，如阴影、外部高光、反射和雕刻线条。当他们这样做时，这些特征通常作为子视图或子图层附加。结果是，随着项目的添加，视图的框架（其完整范围）会变长。

与框架不同，视图的对齐矩形局限于核心视觉元素。当新项目加入主视图时，其大小保持不变。考虑图 5-1（左）。它描绘了一个带有附加阴影和徽章的视图，该阴影和徽章放置在主要元素后面并与其偏移。在布局此视图时，你希望 Auto Layout 仅专注于对齐核心元素。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_212_0.png)

图 5-1 视图的对齐矩形（中）严格指代要对齐的核心视觉元素，不含任何装饰。

图 5-1 中的中心图像显示了视图的对齐矩形。该矩形排除了所有装饰，如投影和徽章。这是你希望 Auto Layout 在执行工作时考虑的部分。

将此与图 5-1 右图显示的矩形进行对比。此版本包括所有视觉装饰，将视图的范围扩展到不应用于对齐的考虑区域之外。该矩形涵盖了视图的所有视觉元素。如果在对齐期间考虑这些装饰，它们可能会破坏视图的对齐特征（例如，其中心、底部和右侧）。

通过基于对齐矩形而不是框架来布局视图，Auto Layout 确保视图的边缘和中心等关键信息在布局过程中得到适当考虑。

### 声明对齐矩形

在构建装饰性视图时，例如带有内置阴影的图像视图，你应该向 Auto Layout 报告几何细节。实现 `alignmentRectForFrame:` 方法允许你的视图在使用阴影或反射等装饰时声明准确的对齐矩形。

该方法接受一个参数：一个框架。该参数指视图将驻留的目标框架；想想图 5-1 中右侧的矩形。该框架将包含整个视图，包括附加在视图上的任何装饰。提供关于该目标框架和你的视图嵌入元素的对齐矩形的准确表示是你的职责。

你的方法返回一个 `CGRect` 值，指定视图核心视觉几何的矩形，如图 5-1 中的中心矩形所示。这通常是主视觉对象的框架，并排除了你作为子视图或子图层添加到视图层中的任何装饰性视图。

在为任意变换做计划时，确保同时实现 `frameForAlignmentRect:`。该方法描述了逆关系，当传入受约束的对齐矩形时（例如，图 5-1，中心图像），产生完全装饰的框架结果（例如，图 5-1，右图）。你将范围扩展以包含视图中的任何装饰项目，并将它们缩放至传入该方法的对齐矩形。

### 创建约束

`NSLayoutConstraint` 类允许你以两种方式创建约束。你可以使用一个相当长的方法调用将一个项目的属性约束到另一个属性，解释这些属性如何关联，或者你可以应用一种相当巧妙的视觉格式化语言来指定项目如何沿垂直线和水平线布局。

本节演示了这两种方法，让你看到它们的样子及其使用方式。请记住这一点：无论你怎么构建约束，它们都产生“mx + b 关系”的结果。所有约束都是 `NSLayoutConstraint` 类的成员，无论你怎么创建它们。

### 基本约束声明

NSLayoutConstraint 的类方法 `constraintWithItem:attribute:relatedBy:toItem:attribute:multiplier:constant:`（注意！）一次创建一个约束。这些约束将一个项目与另一个项目关联。

创建方法产生一个严格的 `view.attribute R view.attribute * multiplier + constant` 关系，其中 R 是等于（==）、大于或等于（>=）或小于或等于（<=）的关系。

考虑以下示例：

```
[self.view addConstraint:
 [NSLayoutConstraint
  constraintWithItem:textField
  attribute:NSLayoutAttributeCenterX
  relatedBy:NSLayoutRelationEqual
  toItem:self.view
  attribute:NSLayoutAttributeCenterX
  multiplier:1.0f
  constant:0.0f]];
```

此调用向视图控制器的视图（self.view）添加一个新约束。它将文本框在此视图中水平居中对齐。这是通过设置两个视图的水平中心（NSLayoutAttributeCenterX 属性）之间的相等关系（NSLayoutRelationEqual）来实现的。这里的乘数是 1，偏移常数是 0。这与以下方程相关：

```
[textField's centerX] = ([self.view's] centerX * 1) + 0
```

它基本上说：“请确保我的视图的中心和文本框的中心在 X 位置上对齐。” UIView 的 `addConstraint:` 方法将该约束添加到视图中，在那里它存储在视图的 `constraints` 属性中，与其他任何约束一起。

### 视觉格式约束

前面的部分展示了如何创建单一约束关系。第二个 NSLayoutConstraint 类方法使用基于文本的视觉格式化语言构建约束。把它想象成 Objective-C 宅男的 ASCII 艺术。这是一个简单的例子：

```
[self.view addConstraints: [NSLayoutConstraint
 constraintsWithVisualFormat:@"V: [leftLabel] -15- [rightLabel]"
 options:0
 metrics:nil
 views:NSDictionaryOfVariableBindings(leftLabel, rightLabel)]];
```




此请求会创建所有满足可视化格式字符串中指定的一个或多个关系的约束。这些字符串将在后续章节的许多示例中出现，它们描述了视图如何沿水平（h）或垂直（v）轴相互关联。这个示例基本上是在说：“确保右侧标签出现在左侧标签下方 15 点处。”

请注意此约束格式示例的创建方式中的几点：

-   轴首先作为前缀指定，为 H: 或 V:。
-   视图的变量名在字符串中出现在方括号内。
-   固定间距以数字常量 -15- 的形式出现在两者之间。
-   此示例不使用任何格式选项（options 参数），但在这里你可以指定对齐是从左到右、从右到左，还是根据给定区域设置的前导到尾随方向进行，本章前面已讨论过这一点。
-   度量字典（本示例也未使用）让你能够向约束中提供常量数字，而无需创建自定义格式。例如，如果你想改变这两个文本标签之间的间距，可以将 15 替换为度量名称（例如 labelOffset 或类似名称），并在字典中传入该度量的值。将名称设为键，将值设为 NSNumber。传入字典（例如 @{@"labelOffset": @5}）比为每个可能使用的宽度创建新的格式 NSString 实例要容易得多。
-   尽管名称为 views:，但该参数并不会传递视图数组。它传递的是变量绑定字典。此字典将变量名字符串与它们所代表的实际视图关联起来。这种间接方式让你可以在格式字符串中使用对开发者有意义的符号，例如 leftLabel 和 rightLabel。

使用格式字符串构建约束始终会创建一个结果数组。有些格式字符串相当复杂，有些则很简单。并不总是容易猜出每个字符串会生成多少个约束。请注意，你需要将整个约束集合添加进去，才能满足你处理的格式字符串。

## 变量绑定

使用可视化约束时，布局系统需要能够将诸如 leftLabel 和 rightLabel 这样的视图名与它们所代表的实际视图关联起来。这时就需要变量绑定，它可以通过 NSLayoutConstraint.h 中定义的一个便捷宏来实现，该头文件是 UIKit 头文件的一部分。

NSDictionaryOfVariableBindings() 宏接受任意数量的局部变量参数。如前面的示例所示，这些参数不需要以 nil 结尾。该宏会根据传入的变量构建一个字典，使用变量名作为键，使用实际变量作为值。例如，这个函数调用：

```
NSDictionaryOfVariableBindings(leftLabel, rightLabel)
```

构建以下字典：

```
@{@"leftLabel": leftLabel}
```

如果你不想使用变量绑定宏，也可以手动创建字典，并将其传递给可视化格式约束构建器。

## 格式字符串

你传递给约束创建过程的格式字符串遵循一种基本语法，如下所示：

```
<orientation:>? (<superview><connection>)? <view>(<connection><view>)* (<connection><superview>)?
```

问号表示可选项目，星号表示可能出现零次或多次的项目。尽管看起来令人生畏，但这些字符串实际上非常容易构建。接下来的几节将介绍格式字符串元素，并提供大量使用示例。

## 方向

你从可选的方向开始——H: 表示水平，V: 表示垂直对齐。这指定了约束是应用于左右还是上下。如果省略，方向默认为水平。考虑这个约束："H: [view1][view2]"。它表示将 View 2 直接放在 View 1 的右侧。该 # 指定约束遵循的对齐方式。图 5-2（左）展示了一个使用此规则的界面。

下面是一个垂直布局的示例："V: [view1]-20-[view2]-20-[view3]"。它在 View 1 下方留出 20 点的间距后再放置 View 2，然后在 View 3 之前再次留出 20 点的间距。图 5-2（右）展示了它可能的样子。

如果没有进一步的约束，这些视图会受到严重约束不足。Auto Layout 会按照它认为你想要的方式去做，但往往是错的。在左图中，你还应该约束垂直布局。在这种情况下，两个视图都与父视图的顶部对齐。在右图中，应该指定水平布局——将每个视图与左侧对齐，并紧贴父视图。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_217_0.png)

图 5-2 "H: [view1] [view2]"（左）和 "V: | [view1] -20- [view2] -20- [view3]"（右）的布局结果。

以下是分别用于创建图 5-2 所示图像的水平约束和垂直约束，它们是在不同执行中使用的：

```
[self.view addConstraints: [NSLayoutConstraint
    constraintsWithVisualFormat:@"H: [view1] [view2]"
    options:0 metrics:nil
    views:NSDictionaryOfVariableBindings(view1, view2)]];
```

以及：

```
[self.view addConstraints: [NSLayoutConstraint
    constraintsWithVisualFormat:@"V: | [view1] -20- [view2] -20- [view3]"
    options:0 metrics:nil
    views:NSDictionaryOfVariableBindings(view1, view2, view3)]];
```

注意上面格式字符串开头附近使用了竖线（|）。竖线始终指父视图。你只会在格式字符串的开头或结尾看到它。在开头，它紧跟在水平或垂直说明符之后（"V: | ..." 或 "H: | ..."）。在结尾，它紧跟在结束引号之前（". ... |"）。在 iOS 7 中，如果在此示例中省略竖线，会导致视图出现在状态栏和导航栏下方。

## 注意

在调试期间，你可以使用 constraintsAffectingLayoutForAxis: 视图方法来检索影响水平或垂直布局轴的所有约束。不要发布包含此方法的代码。它并非用于部署，Apple 也明确表示它不符合 App Store 安全要求。

## 连接

在视图名之间放置连接，以指定布局的流动方式。空连接（换句话说，就是省略的连接）表示“直接跟随”。

你在图 5-2 中看到的第一个约束“H: [view1] [view2]”使用了空连接。View 1 的方括号和 View 2 的方括号之间没有指定任何内容。这告诉约束将 View 2 直接放在 View 1 的右侧。

连字符（-）表示一个小的固定空间。约束“H: [view1] -[view2]”使用了连字符连接。该约束在 View 1 和 View 2 之间留下一个标准（由 Apple 定义）的间隙，如图 5-3 所示。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_218_0.png)

图 5-3 “H: [view1] -[view2]”添加了一个间隔连接。

在两个连字符之间放置一个数字常量，以设置精确的间隙大小。约束“H: [view1] -30- [view2]”在两个视图之间添加了一个 30 点的间隙，如图 5-4 所示。这明显比单个连字符产生的小默认间隙更宽。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_219_0.png)

图 5-4 "H: [view1] -30- [view2]" 使用了 30 点的固定大小间隙，产生了明显更宽的空间。

格式 "H: [view1] - [view2] " 指定了一个从父视图开始的水平布局。父视图之后紧接着是第一个视图，然后是一个间隔符，第二个视图，最后是父视图，你可以在图 5-5 中看到这一点。

此约束将 View 1 与父视图左对齐，并将 View 2 与父视图右对齐。为了实现这一点，必须有东西做出让步。要么左侧视图，要么右侧视图必须调整大小以满足这些约束。当我们运行本版测试应用时，恰好是 View 1 进行了调整，这就是你在图 5-5 中看到的情况。在上一版中，恰好是 View 2。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_219_1.png)

图 5-5 "H: [view1] - [view2] |" 告诉两个视图紧贴其父视图的边缘。由于它们之间有一个固定大小的间隙，因此至少有一个视图必须调整大小才能满足约束。



通常，你并不希望视图紧贴父视图边缘。一个类似的约束，“H:|-[view1]-[view2]-|”，会在父视图边缘与视图 1 起点以及视图 2 终点之间留出边缘内缩（见图 5-6）。

这些间隙遵循标准的 IB/Cocoa Touch 布局规则，尚未通过 iOS API 以具体方式公开。边缘处的内缩间隙通常略大于默认的视图到视图间隙。你可以在图 5-6 中看到由此约束创建的视图布局中的间隙大小差异。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_220_0.png)

图 5-6 “H:|-[view1]-[view2]-|” 在视图与其父视图之间引入了边缘内缩。

如果你的目标是在视图之间添加柔性空间，也有办法做到。在两个视图之间添加关系规则（例如，“H:|-[view1]-(>=0)-[view2]-|”），以允许两个视图保持其尺寸并彼此分离，同时在边缘与父视图保持间隙，如图 5-7 所示。该规则等同于“至少 0 点距离”，提供了一种更灵活的方式让视图展开。建议此处使用较小的数值，以免无意中干扰视图的其他几何规则。

当然，这些约束并不限于一两个视图。你可以轻松加入第三个、第四个或更多视图。考虑这个约束：“H:|-[view1]-[view2]-(>=5)-[view3]-|”。它添加了第三个视图，并通过柔性空间与其他两个视图分隔。图 5-8 展示了它可能的样子。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_221_0.png)

图 5-7 “H:|-[view1]-(>=0)-[view2]-|” 在两个视图之间使用柔性空间，允许它们分离，同时保持其尺寸。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_221_1.png)

图 5-8 “H:|-[view1]-[view2]-(>=5)-[view3]-|” 演示了一个包含三个视图的规则。

## 谓词

上一节中的最后两个示例使用了带比较的关系规则。这些规则也称为谓词，是对视图元素之间关系工作方式的确认。谓词出现在括号中。例如，你可以使用以下格式指定视图的尺寸至少为 50 点：

```
[view1(>=50)]
```

该谓词与单个视图相关。注意它被包含在视图的方括号内，而不是作为视图之间连接的一部分。你不限于单个请求。例如，你可以使用类似的方法让视图的尺寸在 50 到 70 点之间变化。添加复合谓词时，用逗号分隔规则各部分：

```
[view1(>=50, <=70)]
```

相对关系谓词允许视图增长。如果你希望视图在父视图中扩展，告诉它将自己尺寸设置为某个大于零的值。以下规则会在水平方向上拉伸视图跨越其父视图，仅在每侧允许边缘内缩：

```
H:|-[view1(>=0)]-|
```

图 5-9 展示了此约束渲染后的样子。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_222_0.png)

图 5-9 “H:|-[view1(>=0)]-|” 为视图添加了灵活性谓词，使其能够跨越其父视图拉伸。边缘内缩使其略微偏离父视图两侧。

使用相等关系（==）时，可以在格式谓词中省略双等号。例如，[view1(==120)] 等价于 [view1(120)]，而 [view1]-(=50)-[view2] 与 [view1]-50-[view2] 相同。

## 度量

当你事先不知道某个常量的值（如 120 或 50）时，使用度量字典来提供该值。该字典作为约束创建方法的一个参数传入。以下是一个使用度量占位符的格式字符串示例：

```
[view1(>=minwidth)]
```

minwidth 占位符必须映射到传入度量字典中的 NSNumber 值。有关度量使用的更多示例，请参阅配方 5-2 的 constrainSize: 方法。它演示了如何使用度量，将值作为关联字典用于其约束中。

## 视图到视图谓词

谓词不限于数值常量。你可以将视图的尺寸与另一个视图关联，例如，确保它在布局中不大于该视图。此示例将视图 2 的范围限制为不大于视图 1，沿约束当前使用的轴：

```
[view2-(<=view1)]
```

使用格式字符串和视图到视图比较，你能做的并不多。如果你想建立更复杂的关系，例如中心、顶部和高度之间的关系，请跳过可视化格式字符串，改用项目约束构造器。

## 优先级

每个约束都可以通过添加 at 符号（@）和数字或度量来指定可选优先级。例如，你可以说希望视图宽 500 点，但该请求具有相对较低优先级：

```
[view1(500@10)]
```

你将优先级放在谓词之后。以下是一个带有嵌入优先级的布局格式字符串示例：

```
[view1]->(=500@30)-[view2]
```

## 格式字符串摘要

表 5-2 总结了使用 NSLayoutConstraint 的 constraintsWithVisualFormat:options:metrics:views: 类方法创建约束时使用的格式字符串组件。

| 类型 | 格式 | 示例 |
| :--- | :--- | :--- |
| 水平或垂直排列 | H: V: | V: [view1]-15-[view2] 将视图 2 的顶部置于视图 1 底部下方 15 点。 |
| 视图 | [item] | [view1] 视图绑定字典将方括号内的名称匹配到视图实例。 |
| 父视图 | [item] | H: [view1] 使视图 1 的宽度尺寸与父视图相同。 |
| 关系 | == <= >= | H: [view1]-(>=20)-[view2] 将视图 2 的前缘设置为距视图 1 后缘至少 20 点。 |
| 度量 | metric | H: [view1(==someWidth)] V: [view1]-mySpacing-[view2] 度量是键。someWidth 和 mySpacing 必须映射到传入度量字典中的 NSNumber 值。 |
| 齐平对齐 | [item][item] | H: [view1][view2] 将视图 1 的后缘设置为与视图 2 的前缘齐平。 |
| 柔性空间 | [item]->(>=0)-[item] | [view1]->(>=0)-[view2] 视图可以根据需要拉伸分离，“至少相隔零 点”。 |
| 固定空间 | [item]-[item] | [view1]-[view2] 在两个视图之间留出系统定义的小固定空间（8 点）。 |
| 自定义固定空间 | [item]-gap-[item] | V: [view1]-20-[view2] 将视图 1 的底部设置为距视图 2 顶部 20 点。 |
| 固定宽度或高度 | [item(size)] [item(==size)] | [view1(50)] 将视图 1 沿此轴的范围设置为恰好 50 点。 |
| 最小和最大宽度/高度 | [item(>=size)] [item(<=size)] | [view1(>=50)] [view1(<=50)] 限制视图 1 沿此轴的最小或最大尺寸。 |
| 与另一个视图匹配宽度/高度 | [item(==item)] [item(<=item)] [item(>=item)] | [view1(==view2)] 沿该轴将视图 1 匹配到视图 2 的尺寸。 |
| 与父视图齐平 | [item] | V: [view1] 将视图 1 的顶部设置为与父视图顶部齐平。 |
| 从父视图内缩 | -[item]-[item]- | H: \|-20-[view1] 沿此轴在父视图与视图 1 之间放置固定空间（20 点）。 |
| 从父视图自定义内缩 | -gap-[item]-[item]-gap-\| | H: \|-15-[view1] 在前缘将视图从父视图内缩 15 点。 |
| 优先级（从 0 到 1000） | @value | [view1(<=500@20)] 沿此轴给视图 1 最大 500 点尺寸，优先级非常低（20）。 |

## 对齐视图与柔性调整尺寸

使用约束对齐视图极其简单：

-   四个格式字符串 "H:[self]*"、"H:[self]|*"、"V:[self]*" 和 "V:[self]|*"，分别产生左、右、上、下对齐。
-   添加一个带尺寸关系的谓词，这些格式字符串就会变为拉伸到左、拉伸到右，等等："H:[self(<=0)]*"、"H:[self(>=0)]|*"、"V:[self(<=0)]*" 和 "V:[self(>=0)]|*"。
-   第二个垂直竖线添加全轴调整尺寸，允许视图从左到右或从上到下拉伸："H:[self(<=0)]|*" 或 "V:[self(<=0)]|*"。
-   添加边缘指示符以内缩拉伸："H:|-[self(<=0)]-*" 或 "V:|-[self(>=0)]-*"。

## 约束处理

视图内容的显示会经历多个阶段。在 Auto Layout 之前，提供了两个阶段：布局阶段和渲染阶段。Auto Layout 通过插入第三个阶段来启动流程——约束阶段，从而扩展了传统的两个阶段。

布局阶段允许开发者通过实现 `layoutSubviews` 方法来修改视图子视图的框架几何。当 iOS 确定视图布局无效时，将调用此方法，你可以更新子视图的手动布局。你也可以通过调用 `setNeedsLayout` 或 `layoutIfNeeded` 请求重新布局。第一个方法是一个礼貌的请求，允许 iOS 合并多个布局请求，并在未来合适的时间调用 `layoutSubviews`。第二个方法要求更高，会导致几乎立即调用 `layoutSubviews`。



渲染阶段通过实现 `drawRect:` 方法，让你能够完全控制视图 UI 的绘制。当视图的显示失效时，系统会调用该方法，从而允许对视图进行底层绘制。如果需要更改渲染，你可以使用 `setNeedsDisplay` 或 `setNeedsDisplayInRect:` 请求重绘视图，这会触发对 `drawRect:` 的调用。

使用自动布局时，`constraints phase`（约束阶段）发生在前述阶段之前。该阶段允许通过实现 `updateConstraints` 方法来创建或更新自动布局约束。与布局阶段类似，约束阶段可以由 iOS 或手动使其失效，使用名称和行为类似的 `setNeedsUpdateConstraints` 与 `updateConstraintsIfNeeded` 方法。

重要的是，任何重写 `updateConstraints` 的视图都应在从该方法返回前，将调用 `[super updateConstraints]` 作为最后一步。约束阶段完成后，自动布局已相应地计算出视图中所有子视图的 frame 几何。

当上述任一阶段完成后，下一阶段就会被触发。约束阶段触发布局阶段，布局阶段再触发渲染阶段。

这些阶段的推进提供了一种有些意想不到的机会。布局阶段发生在约束阶段根据已分配的约束计算并设置所有 frame 几何之后。一旦进入布局阶段，你就可以更改视图的 frame 几何，而这些更改可能与约束所设定的方向相矛盾。你甚至可以利用约束生成的几何信息来决定视图的最终布局。由于约束已经计算完成，对 frame 几何的更改会“保持”到下一个约束阶段。注意，你的布局过程不要进行约束更改，否则会触发布局与更新约束调用的无限循环。

大多数时候，并不需要这些钩子。在极少数需要它们的情况下，所提供的灵活性和控制力会赋予你强大的掌控力。

## 管理约束

无论约束是如何创建的，它们都属于 `NSLayoutConstraint` 类。在处理约束时，你可以使用 `addConstraint:` 逐个将约束添加到视图中，也可以使用 `addConstraints:` 实例方法以数组形式添加（注意方法名末尾的 s）。在日常工作中，你经常会处理存储在数组中的约束集合。

约束总是自然地归属于参与该约束的视图的最近共同祖先。约束必须安装在它所引用的每个视图的共同祖先上。可以在 `NSLayoutConstraint` 上实现一个自安装的类别方法，以编程方式确定用于安装的自然且正确的视图。这留给读者作为练习。

约束可以随时添加和移除。`removeConstraint:` 和 `removeConstraints:` 这两个方法使你能够从给定视图中移除一个约束或一个约束数组。由于这些方法作用于对象，当你尝试移除约束时，它们可能不会按你预期的方式工作。

例如，假设你创建了一个中心匹配约束并将其添加到视图中。你不能随后再创建一个规则相同的约束版本，并期望通过标准的 removeConstraint: 调用来移除第一个约束。它们是等价的约束，但并不是*同一个*约束。下面是这个难题的一个示例：

```
[self.view addConstraint:
[NSLayoutConstraint constraintWithItem:textField
attribute:NSLayoutAttributeCenterX
relatedBy:NSLayoutRelationEqual
toItem:self.view
attribute:NSLayoutAttributeCenterX
multiplier:1.0f constant:0.0f]];

[self.view removeConstraint:
[NSLayoutConstraint constraintWithItem:textField
attribute:NSLayoutAttributeCenterX
relatedBy:NSLayoutRelationEqual
toItem:self.view
attribute:NSLayoutAttributeCenterX
multiplier:1.0f constant:0.0f]];
```

执行这两个方法调用后，结果如下：self.view 实例包含原始约束，而移除第二个约束的尝试会被忽略。移除视图未持有的约束不会产生任何效果。

有两种方法可以解决此问题。首先，你可以在约束首次添加时将其存储在局部变量中，从而持有该约束。大致如下所示：

```
NSLayoutConstraint *myConstraint =
[NSLayoutConstraint constraintWithItem:textField
attribute:NSLayoutAttributeCenterX
relatedBy:NSLayoutRelationEqual
toItem:self.view
attribute:NSLayoutAttributeCenterX
multiplier:1.0f constant:0.0f];
[self.view addConstraint:myConstraint];

// later
[self.view removeConstraint:myConstraint];
```

或者，你可以使用一个方法（参见示例 5-1），该方法会比较约束，并移除在数值上与你传入的约束相匹配的约束。

了解你的约束是静态的（在视图的生命周期内使用）还是动态的（按需更新），有助于你决定需要采用哪种方法。如果你认为将来可能需要移除某个约束，那么要么通过局部变量持有它，以便之后从视图中移除，要么使用类似示例 5-1 中详述的变通方法。

以下是关于管理约束你需要了解的一些基本要点：

-   你可以向视图实例添加约束，也可以从视图实例移除约束。核心方法是 addConstraint:（addConstraints:）、removeConstraint:（removeConstraints:）和 constraints。最后这个方法返回视图存储的约束数组。
-   约束并不局限于容器视图。几乎任何视图都可以使用约束。（类方法 requiresConstraintBasedLayout 用于指定类是否依赖约束才能正常运行。）
-   如果你想使用约束为子视图编写代码，请关闭子视图的 translatesAutoresizingMaskIntoConstraints 属性。你将在本章的示例代码中看到它的实际用法，本章末尾的“调试你的约束”一节还会进一步讨论。

## 示例：比较约束

所有约束都使用如下固定结构，并带有相关的优先级：

```
view1.attribute (relation) view2.attribute * multiplier + constant
```

该等式中的每个元素都通过约束的对象属性公开，即 priority、firstItem、firstAttribute、relation、secondItem、secondAttribute、multiplier 和 constant。这些属性使比较两个约束变得容易。

视图以对象形式存储和移除约束。如果两个约束存储在不同的内存位置中，即使它们描述相同的条件，也会被视为不相等。为了让你的代码能够即时添加和移除约束，而无需在本地存储这些对象，可以使用比较。

示例 5-1 介绍了三个方法。constraint:matches: 方法比较两个约束中的属性，以确定它们是否匹配。请注意，这里只考虑等式，而不考虑优先级（不过如果你愿意，也可以轻松加入优先级），因为描述相同条件的两个约束本质上是等价的，无论开发者为它们指定了何种优先级。

另外两个方法 constraintMatchingConstraint: 和 removeMatchingConstraint: 分别用于查找视图中存储的第一个匹配约束，以及移除该匹配约束。

在示例 5-1 中，通过移除一个匹配的约束并用新约束替换它，使视图在父视图的顶部和底部之间来回弹动。在这种情况下，可能更容易的做法是将该约束存储为实例变量，以便将来简单移除。话虽如此，在处理大量约束或动态移除特定约束时，能够检索并移除类似约束的能力会非常有用。

**注意**

示例 5-1 实现了一个 UIView 类类别。本章会使用并扩展这个类别，以提供一组可在你自己的应用中使用的实用方法。

### 示例 5-1 比较约束

```
@implementation UIView (ConstraintLookingHelper)
// This ignores any priority, looking only at y = mx + b
- (BOOL)constraint:(NSLayoutConstraint *)constraint1
    matches:(NSLayoutConstraint *)constraint2
{
    if (constraint1.firstItem != constraint2.firstItem) return NO;
    if (constraint1.secondItem != constraint2.secondItem) return NO;
    if (constraint1.firstAttribute != constraint2.firstAttribute) return NO;
    if (constraint1.secondAttribute != constraint2.secondAttribute) return NO;
    if (constraint1.relation != constraint2.relation) return NO;
    if (constraint1.multiplier != constraint2.multiplier) return NO;
    if (constraint1.constant != constraint2.constant) return NO;

    return YES;
}
```

```
// Find first matching constraint (priority ignored)
- (NSLayoutConstraint *)constraintMatchingConstraint:
    (NSLayoutConstraint *)aConstraint
{
    for (NSLayoutConstraint *constraint in self.constraints)
        if ([self constraint:constraint matches:aConstraint])
            return constraint;

    for (NSLayoutConstraint *constraint in self.superview.constraints)
        if ([self constraint:constraint matches:aConstraint])
            return constraint;

    return nil;
}
```

```
// Remove constraint
- (void)removeMatchingConstraint:(NSLayoutConstraint *)aConstraint
{
    NSLayoutConstraint *match =
        [self constraintMatchingConstraint:aConstraint];

    if (match)
    {
        [self removeConstraint:match];
        [self.superview removeConstraint:match];
    }
}
```



} }
@end

### 获取本配方的代码

要找到本食谱的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook，然后进入第 5 章所在的文件夹。

## 动画化约束

食谱 5-1 通过移除将视图对齐到顶部或底部的约束并添加一个反向约束来移动视图。以下来自食谱 5-1 的代码片段将视图从顶部移动到底部：

```
NSLayoutConstraint * constraintToMatch =
[NSLayoutConstraint constraintWithItem:view1
attribute:NSLayoutAttributeTop
relatedBy:NSLayoutRelationEqual toItem:self.view
attribute:NSLayoutAttributeTop multiplier:1.0f constant:0];
[self.view removeMatchingConstraint: constraintToMatch];

NSLayoutConstraint * updatedConstraint =
[NSLayoutConstraint constraintWithItem:view1
attribute:NSLayoutAttributeBottom
relatedBy:NSLayoutRelationEqual toItem:self.view
attribute:NSLayoutAttributeBottom multiplier:1.0f constant:0];
[self.view addConstraint:updatedConstraint];

[self.view layoutIfNeeded];
```

最后一行中的 `layoutIfNeeded` 强制 Auto Layout 重新处理约束并渲染更新后的视图。不幸的是，这种转换是突发的。动画化约束的变化其实相当简单。唯一需要做的是在动画块中调用 `layoutIfNeeded`：

```
[UIView animateWithDuration:0.3 animations:^{
[self.view layoutIfNeeded];
}];
```

现在视图将从顶部动画到底部，并以与你手动在动画块中指定实际原点值相同的方式返回。

## 配方：创建固定大小的受约束视图

在使用约束时，开始以全新的方式思考你的视图。你不再只是设置一个 frame 并期望视图保持在你设定的位置和大小。约束布局使用了一套完全不同的假设。

在 Auto Layout 出现之前，你可能这样编写一个创建标签的实用方法：

```
- (UILabel *)createLabelInOldWay:(NSString *)title
{
    UILabel *label = [[UILabel alloc]
        initWithFrame:CGRectMake(0.0f, 0.0f, 100.0f, 100.0f)];
    label.textAlignment = NSTextAlignmentCenter;
    label.text = title;

    return label;
}
```

使用 Auto Layout 时，你以新的方式处理代码级别的视图创建。你的代码添加用于调整项目大小和位置的约束，而不是构建一个固定的 frame 并设置其中心。

### 禁用自动调整大小的约束

自动调整大小（Autoresizing）指的是在 IB 中使用的支柱和弹簧（struts-and-springs）布局工具，以及在代码中使用的自动调整大小标志（如 `UIViewAutoresizingFlexibleWidth`）。当你使用这些方法布局视图的缩放行为时，你定义的约束中不应引用该视图。

当你进入约束世界时，首先开始禁用一个会自动将自动调整大小掩码转换为约束的视图属性。作为一个规则，你要么启用它，允许视图通过其自动调整大小掩码参与约束系统，要么完全禁用它并手动添加你自己的约束。

所涉及的特定于约束的属性是 `translatesAutoresizingMaskIntoConstraints`。将其设置为 `NO` 可确保你可以添加约束而不会与自动化系统发生冲突。这一点非常重要。如果你没有禁用该属性就开始使用约束，将会产生约束冲突。自动调整大小约束无法与你直接编写的约束和平共处。以下是一个因此产生的运行时错误消息示例：

> 2012-06-24 15:34:54.839 HelloWorld[64984:c07] Unable to simultaneously satisfy constraints.

可能至少有一个下列列表中的约束是你不想要的。请尝试：(1) 查看每个约束并尝试确定你期望哪个；(2) 找到添加不想要的约束的代码并修复它。 [注意：如果你看到你不理解的 `NSAutoresizingMaskLayoutConstraints`，请查阅 `UIView` 属性 `translatesAutoresizingMaskIntoConstraints` 的文档]

```
{
    *<NSLayoutConstraint: 0x6ec9430 H: [UILabel:0x6ec5210(100)]>*,
    *<NSAutoresizingMaskLayoutConstraint: 0x6b6e2a0
    h--& v--& H: [UILabel:0x6ec5210(0)]>*
}

```

将尝试通过打破约束来恢复
<NSLayoutConstraint: 0x6ec9430 H: [UILabel:0x6ec5210(100)]>
在调试器中通过 `objc_exception_throw` 中断以捕获此错误。

在自动调整大小布局和约束布局之间进行选择是你编码工作的重要部分。

### 在视图边界内开始

食谱 5-2 中的第一个方法 `constrainWithinSuperviewBounds` 请求将视图完全放置在父视图的边界内。它创建四个约束来确保这一点。其中一个要求视图的左侧在父视图左侧的右侧或之上，另一个要求视图的顶部在父视图顶部的下方或之下，等等。

创建此方法的原因是，在松散约束系统中，你的视图完全有可能带着负的 origin 消失在屏幕外。该方法基本上表示：“请在放置我的子视图时，尊重 (0,0) 原点和父视图的大小。”

在大多数实际开发中，这组约束通常不是必需的。然而，当你刚开始并想要从代码中探索约束时，这些约束特别有用。它们允许你测试小的约束系统，同时确保你正在探索的视图保持可见，以便你可以看到它们之间的关系。

此外，随着你熟悉约束，你可能会想要添加某种调试反馈，以便在主视图加载且约束触发后，让你知道你的视图最终位于哪里。考虑在 `viewDidAppear:` 方法中添加以下循环：

```
-(void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear: animated];
    for (UIView *subview in self.view.subviews)
    NSLog(@"View (%d) location: %@",
    [self.view.subviews indexOfObject:subview],
    NSStringFromCGRect(subview.frame));
}
```

### 约束大小

食谱 5-2 的第二个方法 `constrainSize` 将视图的范围固定为你指定的 `CGSize`。这是在使用约束时常见的任务。你不能像习惯设置 frame 那样直接设置它。而且，请记住，你的约束是请求，而不是具体的布局。如果你的约束形式不正确，你的 100 点宽文本字段在部署时可能会变成 107 点宽——甚至更糟。

你可以定义请求特定视图特定宽度或高度的约束，但两个约束的大小无法提前确定。该方法旨在用于各种视图。因此，大小作为度量值传递给约束。度量值基本上充当数字约束变量。

这些特定的约束使用两个度量名称："theHeight" 和 "theWidth"。名称完全是任意的。作为开发者，你指定对应的字符串，它们对应于 `metrics:` 参数字典中的键。你在创建约束的调用中将此字典作为参数传递。在使用度量值时，每个键都必须出现在传递的字典中，并且其值必须是一个 `NSNumber`。

该方法中的两个约束设置了视图所需的水平和垂直大小。格式字符串（"H: {self(theWidth)}" 和 "V: {self(theHeight)}"）告诉约束系统视图在每个轴上应该有多大。

第三个方法 `constrainPosition` 构建约束以固定视图在其父视图中的原点。注意该方法中常量的使用以创建偏移量。

### 将其结合在一起

使用这些工具，我们可以用一种功能更强大且使用 Auto Layout 的变体来替换上述旧的标签创建方法：

```
- (UILabel *)createLabelWithTitle:(NSString *)title
onParent:(UIView *)parentView
{
    UILabel *label = [[UILabel alloc] init];
    label.textAlignment = NSTextAlignmentCenter;
    label.text = title;

    // Add label to parent view so constraints can be added
    [parentView addSubview:label];

    // Turn off automatic translation of autoresizing masks into constraints
    label.translatesAutoresizingMaskIntoConstraints = NO;

    // Add constraints
    [label constrainWithinSuperviewBounds];

    [label constrainSize:CGSizeMake(100, 100)];
}
```



[label constrainPosition:CGPointMake(50, 50)];

return label;
}

在添加将上述标签与其父视图关联的约束之前，必须先将该标签作为子视图添加到父视图中。如果向不同视图层级中的视图添加约束，或者关联这些视图，最好情况会导致意外行为，更可能导致运行时崩溃。这可能要求你对视图实例化进行轻微调整，例如上述变体中包括将标签添加到父视图的操作。

无论你如何重构视图生成，请保持以下顺序：创建你的视图，将它们添加到其父视图中，禁用自动调整大小掩码的自动转换，最后，应用必要的约束。

### 配方 5-2 基本尺寸约束

```
@implementation UIView (ConstraintHelper)
- (void)constrainWithinSuperviewBounds
{
    if (!self.superview) return;

    // 将上、下、左、右约束在
    // 父视图的边界内
    [self.superview addConstraint:[NSLayoutConstraint
        constraintWithItem:self attribute:NSLayoutAttributeLeft
        relatedBy:NSLayoutRelationGreaterThanOrEqual
        toItem:self.superview attribute:NSLayoutAttributeLeft
        multiplier:1.0f constant:0.0f]];
    [self.superview addConstraint:[NSLayoutConstraint
        constraintWithItem:self attribute:NSLayoutAttributeTop
        relatedBy:NSLayoutRelationGreaterThanOrEqual
        toItem:self.superview attribute:NSLayoutAttributeTop
        multiplier:1.0f constant:0.0f]];
    [self.superview addConstraint:[NSLayoutConstraint
        constraintWithItem:self attribute:NSLayoutAttributeRight
        relatedBy:NSLayoutRelationLessThanOrEqual
        toItem:self.superview attribute:NSLayoutAttributeRight
        multiplier:1.0f constant:0.0f]];
    [self.superview addConstraint:[NSLayoutConstraint
        constraintWithItem:self attribute:NSLayoutAttributeBottom
        relatedBy:NSLayoutRelationLessThanOrEqual
        toItem:self.superview attribute:NSLayoutAttributeBottom
        multiplier:1.0f constant:0.0f]];
}

- (void)constrainSize:(CGSize)aSize
{
    NSMutableArray *array = [NSMutableArray array];

    // 固定宽度
    [array addObjectsFromArray: [NSArray arrayWithObjects:
    constraintsWithVisualFormat:@"H:|[self(theWidth)]"
    options:0 metrics:@{@"theWidth":@(self.size.width)}
    views:NSDictionaryOfVariableBindings(self)]];

    // 固定高度
    [array addObjectsFromArray: [NSArray arrayWithObject:
    constraintsWithVisualFormat:@"V:|[self(theHeight)]"
    options:0 metrics:@{@"theHeight":@(self.size.height)}
    views:NSDictionaryOfVariableBindings(self)]];

    [self addConstraints:array];
}

-(void)constrainPosition:(CGPoint)aPoint
{
    if (!self.superview) return;

    NSMutableArray *array = [NSMutableArray array];

    // X 坐标
    [array addObject: [NSLayoutConstraint constraintWithItem:self
    attribute:NSLayoutAttributeLeft relatedBy:NSLayoutRelationEqual
    toItem:self.superview attribute:NSLayoutAttributeLeft
    multiplier:1.0f constant:aPoint.x]];

    // Y 坐标
    [array addObject: [NSLayoutConstraint constraintWithItem:self
    attribute:NSLayoutAttributeTop relatedBy:NSLayoutRelationEqual
    toItem:self.superview attribute:NSLayoutAttributeTop
    multiplier:1.0f constant:aPoint.y]]];

    [self.superview addConstraints:array];
}
@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 5 章的文件夹。

## 配方：居中视图

要居中视图，需将其中心属性（centerX 和 centerY）与其容器中的对应属性关联。配方 5-3 引入了一对方法，用于获取视图的父视图并应用其中心之间的相等关系。

请注意，这些约束是添加到父视图上的，而不是子视图。这是因为约束不能引用其自身子树之外的视图。如果你尝试这样做，会产生以下错误：

```
2012-06-24 16:09:14.736 HelloWorld[65437:c07] *** Terminating app due to uncaught exception 'NSGenericException', reason: 'Unable to install constraint on view. Does the constraint reference something from outside the subtree of the view? That's illegal. constraint:<NSLayoutConstraint:0x6b6e6f0 UILabel:0x6b6e640.centerY == UILabel:0x6b6e4400.centerY view:<UILabel: 0x6b6e640 frame = (0 0; 0 0); text = 'View 1'; clipsToBounds = YES; userInteractionEnabled = NO; layer = <CALayer: 0x6b6e7220>> libc++abi.dylib: terminate called throwing an exception
```

这里有两条简单的规则：

- 在创建约束时，如果提到了父视图（作为约束的第一项或第二项），请将其添加到父视图。
- 在使用格式字符串时，如果字符串在任何位置都包含父视图的垂直管道符号，请将其添加到父视图。

### 配方 5-3 使用约束居中视图

```
@implementation UIView (ConstraintHelper)
- (void)centerHorizontallyInSuperview
{
    if (!self.superview) return;

    [self.superview addConstraint:[NSLayoutConstraint
        constraintWithItem:self attribute:NSLayoutAttributeCenterX
        relatedBy:NSLayoutRelationEqual
        toItem:self.superview attribute:NSLayoutAttributeCenterX
        multiplier:1.0f constant:0.0f]];
}

- (void)centerVerticallyInSuperview
{
    if (!self.superview) return;

    [self.superview addConstraint:[NSLayoutConstraint
        constraintWithItem:self attribute:NSLayoutAttributeCenterY
        relatedBy:NSLayoutRelationEqual
        toItem:self.superview attribute:NSLayoutAttributeCenterY
        multiplier:1.0f constant:0.0f]];
}
@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 5 章的文件夹。

## 配方：设置纵横比

约束乘数，即方程 $y = m * x + b$ 中的 $m$，可以帮助为你的视图设置纵横比。配方 5-4 通过关联视图的高度（y）和宽度（x）并将 $m$ 值设置为纵横比来演示如何实现这一点。配方 5-4 在视图的宽度和高度之间构建了一个 NSLayoutRelationEqual 关系，使用纵横比作为乘数。

该配方通过管理一个固定约束来应用其纵横比更新，该约束存储在名为 aspectConstraint 的局部 NSLayoutConstraint 变量中。每次用户将纵横比在 16:9 和 4:3 之间切换时，此配方都会移除之前的约束并创建并存储另一个约束。它通过设置相应的乘数来构建这个新约束，然后将其添加到视图中。

为了允许视图的边具有一定程度的灵活性，同时保持视图相对较大，该配方中的 createLabel 方法做了两件事。首先，它使用宽度和高度谓词。这些谓词要求每一边的长度超过 300 点。其次，它优先考虑这些请求。这些优先级很高（750），但不是必需的（1000），因此约束系统保留根据需要调整它们的权力。结果是一个可以实时更改纵横比并在运行时动态更改其布局定义的系统。

为了可读性，纵横比约束创建嵌入在配方 5-4 的代码中，但可以轻松地添加到 ConstraintHelper 类别中。

纵横比约束也可以与图像一起使用，以产生很好的效果，从而保持图像的自然纵横比。视图的内容模式可能无法充分保留其自然图像纵横比。利用 UIImage 提供的 size 属性，通过将其宽度除以高度来构建自然纵横比约束。

### 配方 5-4 创建纵横比约束

```
- (UIView *)createLabelWithTitle:(NSString *)title andParent:(UIView *)parentView
{
    UILabel *label = [[UILabel alloc] init];
    label.textAlignment = NSTextAlignmentCenter;
    label.text = title;
    label.backgroundColor = [UIColor greenColor];
    [parentView addSubview:label];

    // 关闭自动将自动调整大小掩码转换为约束
    label.translatesAutoresizingMaskIntoConstraints = NO;

    // 添加约束
    // label constraintWithinSuperviewBounds;
    [label addConstraints: [NSLayoutConstraint
    constraintsWithVisualFormat:@"H:|[label(theWidth@750)]"
    options:0 metrics:@{@"theWidth":@300.0}
    views:NSDictionaryOfVariableBindings(label)];
    [label addConstraints: [NSLayoutConstraint
    constraintsWithVisualFormat:@"V:|[label(theHeight@750)]"
    options:0 metrics:@{@"theHeight":@300.0}
    views:NSDictionaryOfVariableBindings(label)];
    [label centerInSuperview];

    return label;
}

- (void)toggleAspectRatio
{
    if (aspectConstraint)
    [self.view removeConstraint:aspectConstraint];

    if (useFourToThree)
    aspectConstraint = [NSLayoutConstraint
    constraintWithItem:view
    attribute:NSLayoutAttributeWidth
    relatedBy:NSLayoutRelationEqual
    toItem:view
    attribute:NSLayoutAttributeHeight
    multiplier:(4.0f / 3.0f) constant:0.0f];

    else
    aspectConstraint = [NSLayoutConstraint
    constraintWithItem:view
    attribute:NSLayoutAttributeWidth
    relatedBy:NSLayoutRelationEqual
    toItem:view
    attribute:NSLayoutAttributeHeight
    multiplier:(16.0f / 9.0f) constant:0.0f];

    [self.view addConstraint:aspectConstraint];
    useFourToThree = !useFourToThree;
}
```




### 获取此配方的代码

要查找此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并前往第 5 章的文件夹。

## 配方：响应方向变化

设备的屏幕几何形状可能会影响你希望如何布局界面。例如，横向宽高比可能无法提供足够的垂直空间来容纳所有内容。请参见图 5-10。纵向布局将 iTunes 专辑封面放置在专辑名称、艺术家姓名和带有专辑价格的“购买”按钮上方。横向布局将专辑封面移至左侧，并将专辑名称、艺术家和“购买”按钮放置在右下角。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_239_0.png)

图 5-10 纵向和横向布局中的相同内容。

为了实现这一点，你的布局约束必须是方向感知的。食谱 5-5 中的 `updateViewControllerConstraints` 方法会根据当前方向刷新你的约束。这包括移除所有现有约束并设置新的约束。在 `willAnimateRotationToInterfaceOrientation:duration:` 中调用此方法。这会创建一个平滑的视觉更新，与界面其余部分的动画相匹配。此外，此旋转方法发生在视图控制器的 `interfaceOrientation` 属性被设置为新方向之后（与 `willRotateToInterfaceOrientation:duration:` 不同）。当在更新方法中评估界面方向以生成适当的约束时，它将被正确设置。

食谱 5-5 使用了许多约束宏，这些宏在章节末尾有详细说明。

### 配方 5-5 更新视图约束

```
-(void)updateViewControllerConstraints
{
    [self.view removeConstraints:self.view.constraints];

    NSDictionary *bindings = NSDictionaryOfVariableBindings(
        imageView, titleLabel, artistLabel, button);

    if (IS_IPAD ||
        UIDeviceOrientationIsPortrait(self.interfaceOrientation) ||
        (self.interfaceOrientation == UIDeviceOrientationUnknown))
    {
        for (UIView *view in @[imageView,
                               titleLabel, artistLabel, button])
        {
            CENTER_VIEW_H(self.view, view);
            CONSTRAIN_VIEWS(self.view, @"|V:-80-[imageView]-30-\
                [titleLabel]-0)-[artistLabel]-15-[button]->=0)-|",
                bindings);
        }
    }
    else
    {
        // Center image view on left
        CENTER_VIEW_V(self.view, imageView);

        // Lay out remaining views
        CONSTRAIN(self.view, imageView, @"H:|-[imageView]*");
        CONSTRAIN(self.view, titleLabel, @"H:[titleLabel]-15-*");
        CONSTRAIN(self.view, artistLabel, @"H:[artistLabel]-15-*");
        CONSTRAIN(self.view, button, @"H:[button]-15-*");
        CONSTRAIN_VIEWS(self.view, @"V:|-(>0)-[titleLabel]->=0)\
            -[artistLabel]-15-[button]");

        // Make sure titleLabel doesn't overlap
        CONSTRAIN_VIEWS(self.view,
            @"H:[imageView]->=0)-[titleLabel]*", bindings);
    }
}
// Catch rotation changes
- (void)willAnimateRotationToInterfaceOrientation:
(UIInterfaceOrientation)toInterfaceOrientation
duration:(NSTimeInterval)duration
{
    [super willAnimateRotationToInterfaceOrientation:
    toInterfaceOrientation duration:duration];
    [self updateViewControllerConstraints];
}
```

### 获取此配方的代码

要查找此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并前往第 5 章的文件夹。

## 调试你的约束

在通过代码添加约束时，你遇到的最常见问题是模糊和不可满足的布局。预计你会在 Xcode 调试控制台上花费大量时间，并且当你看到以“无法同时满足约束”短语开头的大量信息转储时，不要感到惊讶。

iOS 在运行时尽力告知你哪些约束无法被满足，以及为了继续执行必须打破哪些约束。通常，它会建议一个约束列表，让你评估以查看哪一项导致了问题。这通常看起来像这样：

以下列表中可能至少有一个约束是你不想要的。请尝试这样做：(1) 查看每个约束，尝试找出你未预期的那个；(2) 找到添加不需要的约束的代码并修复它。（注意：如果你看到了无法理解的 NSAutoresizingMaskLayoutConstraints，请参阅 UIView 属性 translatesAutoresizingMaskIntoConstraints 的文档）

```
(
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e9b0 h=-- v=-- &
UILabelContainerView:0x6e4f040.height == UIView:0x95e2a90.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e5a0 h=-- v=-- &
UILabelContainerView:0x6e4f040.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e5650 height>
UILabelContainerView:0x6e4f040.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e92f0 h=-- v=-- &
UILabelContainerView:0x6e4f040.height>",
"UIViewControllerWrapperView:0x6e9b0d0.height ==",
"UINavigationTransitionView:0x6e5b5660.height = 64>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e579b0 h=-- v=-- &
UILabelContainerView:0x6e4f040.height>",
"UIViewControllerWrapperView:0x6e9b0d0.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5ed40 h=-- v=-- &
V: [UIWindow:0x6e528a0(480)]>",
)
```

```
"*<NSAutoresizingMaskLayoutConstraint:0x6bb6e90 h=-- v=-- &
UILabel:0x6bb3730.midY ==",
"*<NSLayoutConstraint:0x6bb6e8c0 UILabel:0x6bb3730.centerY ==
UIView:0x6baef20.centerY>"
```

如果你收到此类消息，很可能是你忘记了关闭其中一个视图的 `translatesAutoresizingMaskIntoConstraints`。如果你看到一个列出的 `NSAutoresizingMaskLayoutConstraint`，并且它与例如你正在布局的 `UILabel` 相关联（如本例所示），这是关于问题所在的大提示。导致问题的两个约束在上面的片段中高亮显示。

在其他情况下，你可能会有相互冲突的必需约束，因为其中一个与另一个的说法相矛盾。在上述转储中，约束要求视图既居中对齐又左对齐。为了继续执行，布局系统必须做出选择。它决定取消 Y 轴居中的要求，允许视图与其父视图的顶部对齐：

```
Will attempt to recover by breaking constraint:
<NSLayoutConstraint:0x6e94250 UILabel:0x6bb90e0.centerY ==
UIView:0x6b85a50.centerY>
```

虽然约束转储可能令人望而生畏，但某些策略可以提供帮助。首先，在编写代码时，一点一点地开发你的布局。这有助于你确定何时开始出现故障。其次，考虑使用即将在列表 5-1 中介绍的宏。没有理由让你的代码充斥着重复的“与超视图对齐”和“设置大小到 b y m”。最后，如果不需要在代码中设置你的约束，可以考虑使用提供的 IB 工具来简化你的视觉布局工作。

## 配方：描述约束

在开发和调试约束时，你可能会发现生成任意 `NSLayoutConstraint` 的人类可读描述很有用。食谱 5-6 构建简洁的字符串，以方程的形式描述约束，如下所示：

- (1000) [UILabel:6b32a0].right <= [self].right
- (750) [self].width == ([self].height * 1.778)
- (750) [UILabel:6bb32a0].leading == ([UILabel:6ed7e70].trailing + 60.000)

此食谱将约束实例转换为这些文本表示形式。它这样做是在正在考虑其约束的视图的上下文中进行的（因此除了按类和内存地址列出的特定子视图外，还包括对 self 和 supervision 的引用）。

请注意，并非每个约束都包含两个项。约束可能仅引用自身（如第二个示例，它将其宽度设置为其高度的乘数）。在这些情况下，`item2` 属性始终为 nil。




### 配方 5-6 描述约束

```objective-c
@implementation UIView (ConstraintHelper)

// Return a string that describes an attribute
- (NSString *)nameForLayoutAttribute:(NSLayoutAttribute)anAttribute
{
    switch (anAttribute)
    {
        case NSLayoutAttributeLeft: return @"left";
        case NSLayoutAttributeRight: return @"right";
        case NSLayoutAttributeTop: return @"top";
        case NSLayoutAttributeBottom: return @"bottom";
        case NSLayoutAttributeLeading: return @"leading";
        case NSLayoutAttributeTrailing: return @"trailing";
        case NSLayoutAttributeWidth: return @"width";
        case NSLayoutAttributeHeight: return @"height";
        case NSLayoutAttributeCenterX: return @"centerX";
        case NSLayoutAttributeCenterY: return @"centerY";
        case NSLayoutAttributeCenter: return @"center";
        case NSLayoutAttributeBaseline: return @"baseline";
        case NSLayoutAttributeNotAnAttribute: return @"not-an-attribute";
        default: return @"unknown-attribute";
    }
}

// Return a name that describes a layout relation
- (NSString *)nameForLayoutRelation:(NSLayoutRelation)aRelation
{
    switch (aRelation)
    {
        case NSLayoutRelationLessThanOrEqual: return @"<=";
        case NSLayoutRelationEqual: return @"==";
        case NSLayoutRelationGreaterThanOrEqual: return @">=";
        default: return @"unknown-relation";
    }
}

// Describe a view in its own context
- (NSString *)nameForItem:(id)anItem
{
    if (!anItem) return @"nil";
    if (anItem == self) return @"[self]";
    if (anItem == self.superview) return @"[superview]";
    return [NSString stringWithFormat:@"(%@)%d.", [anItem class], (int) anItem];
}

// Transform the constraint into a string representation
- (NSString *)constraintRepresentation:(NSLayoutConstraint *)aConstraint
{
    NSString *item1 = [self nameForItem:aConstraint.firstItem];
    NSString *item2 = [self nameForItem:aConstraint.secondItem];
    NSString *relation =
        [self nameForLayoutRelation:aConstraint.relation];
    NSString *attr1 =
        [self nameForLayoutAttribute:aConstraint.firstAttribute];
    NSString *attr2 =
        [self nameForLayoutAttribute:aConstraint.secondAttribute];

    NSString *result;

    if (!aConstraint.secondItem)
    {
        result = [NSString stringWithFormat:@"%@ %@ %@ %@ %@ %@ %@",
                    aConstraint.priority, item1, attr1,
                    relation, aConstraint.constant];
    }
    else if (aConstraint.multiplier == 1.0f)
    {
        if (aConstraint.constant == 0.0f)
        {
            result = [NSString stringWithFormat:@"%@ (%@) %@ %@ %@ %@ %@",
                        aConstraint.priority, item1, attr1,
                        relation, item2, attr2];
        }
        else
        {
            result = [NSString stringWithFormat:
                @"%@ (%@) %@ %@ %@ %@ %@ %@ %@ %@",
                aConstraint.priority, item1, attr1, relation,
                item2, attr2, aConstraint.constant];
        }
    }
    else
    {
        if (aConstraint.constant == 0.0f)
        {
            result = [NSString stringWithFormat:
                @"%@ (%@) %@ %@ %@ %@ %@ %@ %@",
                aConstraint.priority, item1, attr1, relation,
                item2, attr2, aConstraint.multiplier];
        }
        else
        {
            result = [NSString stringWithFormat:
                @"%@ (%@) %@ %@ (%@) %@ %@ %@ %@ %@ + %@.%f)",
                aConstraint.priority, item1, attr1, relation,
                item2, attr2, aConstraint.multiplier,
                aConstraint.constant];
        }
    }

    return result;
}

- (void)showConstraints
{
    NSString *viewName = [NSString stringWithFormat:
        @"%@:%d", [self class], (int)self];
    NSLog(@"%@ view has %d constraints.",
        viewName, self.constraints.count);
    for (NSLayoutConstraint *constraint in self.constraints)
        NSLog(@"%@%@", [self constraintRepresentation:constraint]);
    NSLog(@"\n");
}
@end
```

### 获取本配方的代码

要查找本配方的完整示例项目，请在浏览器中访问 [https://github.com/erica/iOS-7-Cookbook](https://github.com/erica/iOS-7-Cookbook) 并进入第 5 章的文件夹。

## 约束宏

约束为视图布局提供了可靠的组件。尽管如此，约束在其原始形式下既过于冗长，又在根本上存在冗余。你最终会反复实现同样的、难以阅读的复杂调用。

调试约束非常痛苦。简单的拼写错误就需要花费大量精力，而且约束往往在应用之间是相同的。一个预定义宏的仓库可以节省时间，并提高视图布局部分的可读性和可靠性。而不是每次实现时都将视图居中于另一个视图内部并调试该布局，一个单一的 `CENTER_VIEW` 宏可以每次一致地完成这项工作。

如清单 5-1 所示创建宏，将工作重心从产生精确的约束定义转移到确保约束在每个完整视图中都是一致且充分的。这两个条件应成为你视图布局工作的焦点。

## 宏

清单 5-1 展示了一套全面的宏定义。这些宏已经过测试，并用于本书中的许多配方，尽管它们以相当简单的方式处理约束。请注意，这些宏并不返回约束，而是实际上将约束添加到适当的视图。如果你需要保持对新创建约束的访问以便稍后移除，你可以轻松添加返回约束的宏，或使用配方 5-1 中的功能来定位和移除约束。

由于篇幅限制，清单 5-1 中没有包含另一个添加内容，但它偶尔很有用：接受约束常量的变体。这种变体在将视图与其父视图对齐时特别有用，并且可以轻松添加到你的约束宏库中。你需要评估你需要在约束代码中暴露的复杂性和灵活性的程度，并根据需要进行调整。

对于不喜欢使用宏的人，可能的替代方案包括使用函数库或在 UIView 上创建约束类别。决定什么最适合你的代码风格和布局需求，然后随着时间的推移构建和完善你的工具库。

### 清单 5-1 约束宏

```objective-c
// Prepare Constraint Compliance
#define PRECONSTRAINTS(VIEW) \
    [VIEW setTranslatesAutoresizingMaskIntoConstraints:NO]

// Add a visual format constraint
#define CONSTRAIN(PARENT, VIEW, FORMAT) \
    [PARENT addConstraints:[NSLayoutConstraint \
    constraintsWithVisualFormat:FORMAT options:0 metrics:nil \
    views:NSDictionaryOfVariableBindings(VIEW)]]
#define CONSTRAIN_VIEWS(PARENT, FORMAT, BINDINGS) \
    [PARENT addConstraints:[NSLayoutConstraint \
    constraintsWithVisualFormat:FORMAT options:0 metrics:nil \
    views:BINDINGS]]

// Stretch across axes
#define STRETCH_VIEW_H(PARENT, VIEW) \
    CONSTRAIN(PARENT, VIEW, @"H:|[VIEW](>=0)|")
#define STRETCH_VIEW_V(PARENT, VIEW) \
    CONSTRAIN(PARENT, VIEW, @"V:|[VIEW](>=0)|")
#define STRETCH_VIEW(PARENT, VIEW) \
    STRETCH_VIEW_H(PARENT, VIEW); STRETCH_VIEW_V(PARENT, VIEW);

// Center along axes
#define CENTER_VIEW_H(PARENT, VIEW) \
    [PARENT addConstraint:[NSLayoutConstraint \
    constraintWithItem:VIEW attribute: NSLayoutAttributeCenterX \
    relatedBy:NSLayoutRelationEqual \
    toItem:PARENT attribute:NSLayoutAttributeCenterX \
    multiplier:1.0f constant:0.0f]]
#define CENTER_VIEW_V(PARENT, VIEW) \
    [PARENT addConstraint:[NSLayoutConstraint \
    constraintWithItem:VIEW attribute: NSLayoutAttributeCenterY \
    relatedBy:NSLayoutRelationEqual \
    toItem:PARENT attribute:NSLayoutAttributeCenterY \
    multiplier:1.0f constant:0.0f]]

#define CENTER_VIEW(PARENT, VIEW) \
([CENTER_VIEW_H(PARENT, VIEW) ; CENTER_VIEW_V(PARENT, VIEW); ])

// Align to parent
#define ALIGN_VIEW_LEFT(PARENT, VIEW) \
[PARENT addConstraint: [NSLayoutConstraint \
constraintWithItem:VIEW attribute:NSLayoutAttributeLeft \
relatedBy:NSLayoutRelationEqual \
toItem:PARENT attribute:NSLayoutAttributeLeft \
multiplier:1.0f constant:0.0f]]

#define ALIGN_VIEW_RIGHT(PARENT, VIEW) \
[PARENT addConstraint: [NSLayoutConstraint \
constraintWithItem:VIEW attribute:NSLayoutAttributeRight \
relatedBy:NSLayoutRelationEqual \
toItem:PARENT attribute:NSLayoutAttributeRight \
multiplier:1.0f constant:0.0f]]

#define ALIGN_VIEW_TOP(PARENT, VIEW) \
[PARENT addConstraint: [NSLayoutConstraint \
constraintWithItem:VIEW attribute: NSLayoutAttributeTop \
relatedBy:NSLayoutRelationEqual \
toItem:PARENT attribute:NSLayoutAttributeTop \
multiplier:1.0f constant:0.0f]]

#define ALIGN_VIEW_BOTTOM(PARENT, VIEW) \
[PARENT addConstraint: [NSLayoutConstraint \
constraintWithItem:VIEW attribute: NSLayoutAttributeBottom \
relatedBy:NSLayoutRelationEqual \
toItem:PARENT attribute:NSLayoutAttributeBottom \
multiplier:1.0f constant:0.0f]]

// Set Size
#define CONSTRAIN_WIDTH(VIEW, WIDTH) \
[VIEW addConstraint: [NSLayoutConstraint constraintWithItem:VIEW \
attribute:NSLayoutAttributeWidth \
relatedBy:NSLayoutRelationEqual toItem:nil \
attribute:NSLayoutAttributeNotAnAttribute \
multiplier:1.0f constant:WIDTH]]

#define CONSTRAIN_HEIGHT(VIEW, HEIGHT) \
[VIEW addConstraint: [NSLayoutConstraint constraintWithItem:VIEW \
attribute:NSLayoutAttributeHeight \
relatedBy:NSLayoutRelationEqual toItem:nil \
attribute:NSLayoutAttributeNotAnAttribute \
multiplier:1.0f constant:HEIGHT]]

#define CONSTRAIN_SIZE(VIEW, HEIGHT, WIDTH) \
[CONSTRAIN_WIDTH(VIEW, WIDTH) ; CONSTRAIN_HEIGHT(VIEW, HEIGHT);]
```


```
// Set Aspect
#define CONSTRAIN_ASPECT(VIEW, ASPECT) \
[VIEW addConstraint:[NSLayoutConstraint \
constraintWithItem:VIEW attribute:NSLayoutAttributeWidth \
relatedBy:NSLayoutRelationEqual toItem:VIEW attribute:NSLayoutAttributeHeight \
multiplier:(ASPECT) constant:0.0f] \

```

```
// Item ordering
#define CONSTRAIN_ORDER_H(PARENT, VIEW1, VIEW2) \
[PARENT addConstraints:[NSLayoutConstraint \
constraintsWithVisualFormat: @"H:[*(VIEW1*)]->=0-[*(VIEW2*)]" \
options:0 metrics:nil \
views:NSDictionaryOfVariableBindings(VIEW1, VIEW2)]]
#define CONSTRAIN_ORDER_V(PARENT, VIEW1, VIEW2) \
[PARENT addConstraints:[NSLayoutConstraint \
constraintsWithVisualFormat: @"V:[*(VIEW1*)]->=0-[*(VIEW2*)]" \
options:0 metrics:nil \
views:NSDictionaryOfVariableBindings(VIEW1, VIEW2)]]
```

## 摘要

本章介绍 iOS 的 Auto Layout 功能。在进入下一章之前，这里有一些想法可以随身携带：

- 你可能仍在以支柱、弹簧和可变尺寸的方式思考，但 Apple 的 Auto Layout 系统提供了更好的控制和强大的功能，并拥有更可扩展的工具。
- IB 提供了一套出色的布局工具。然而，基于约束的代码界面也是可行且易于使用的。无论你是以可视化方式还是编程方式指定约束，布局系统都能让你对视图实现出色的控制。
- 使用约束的一大好处是，你不再需要为界面采用特定分辨率的解决方案。是的，你在平板上的用户体验可能与 iPhone 系列中的某款设备大不相同，但与此同时，这些新工具让你可以在同一移动系列内针对不同窗口（以及可能的屏幕）尺寸进行设计。这些简单规则中隐藏着大量灵活性和强大功能。
- 开始将阴影等视觉装饰纳入你的常规设计流程。对齐矩形可确保无论你在框架中添加任何次级视图元素，用户界面都能正确设置。
- 将可视化格式字符串保留用于一般视图布局，并使用视图到视图的关系处理细节。两种方法都扮演重要角色，都不应从你的设计手册中省略。

# 文本输入

有些人可能会贬低基于触摸的设备系列中文本输入的实用性。毕竟，用户已经可以通过简单手势传达大量信息。然而，文本扮演着重要角色，尤其是当移动用户离开办公室和家庭进行日常计算交互时。用户因多种原因需要在屏幕上输入和阅读字符。文本允许用户登录账户、查看和回复电子邮件、指定 URL 并阅读它们指向的网页，等等。Apple 出色的预测键盘将文本输入转变为一个简单且相当可靠的过程；其类和框架提供了强大的方式，可在你的应用程序中呈现和操作文本。

iOS 7 很容易被视作“文本”更新。Apple 去除了厚重的纹理、用户界面（UI）装饰和阴影，现在将注意力集中在内容上。在许多甚至大多数情况下，该内容就是文本。这种设计重点，加上自 iOS 诞生以来文本布局和渲染引擎最重要的更新——新的 Text Kit 技术，揭示了文本对 iOS 生态系统的重要性。

从呈现到输入，Text Kit 为文本系统带来了基础性变化。你可以完全控制文本渲染，包括许多以前需要深入研究被称为 Core Text 的黑暗魔法的属性，例如字距和行距。UIKit 文本和文本输入控件现在构建在 Text Kit 之上。而 Text Kit 又构建在 Core Text 之上。

虽然全面研究 Text Kit 的功能超出了本书的范围，但它提供的灵活性和强大功能值得欢迎并值得探索。

本章介绍支持广泛解决方案的文本配方。你将了解控制键盘、使屏幕元素“具备文本感知”、扫描文本、格式化文本和编辑文本。本章为你在使用文本输入时会遇到的常见问题提供了实用配方。

## 配方：收起 UITextField 键盘

关于较小设备和 UITextField 控件，一个常被问到的问题是：“用户完成输入后，我如何收起键盘？”没有内置方法可以自动检测用户已停止输入并作出响应。然而，当用户完成 UITextField 内容的编辑时，键盘确实应该消失。iPad 提供了收起键盘的按钮，但 iPhone 和 iPod touch 没有。

幸运的是，无论平台如何，响应文本字段编辑结束只需很少的工作。你可以通过允许用户点击 Done，然后放弃第一响应者状态来实现。放弃第一响应者会将键盘移出视野，如配方 6-1 所示。以下是实现此方法的几个要点：

- 将返回键类型设置为 UIReturnKeyDone 会用 Done 一词替换 Return。你可以在 Interface Builder（IB）的 Attributes 检查器中执行此操作，或通过赋值给文本字段的 returnKeyType 属性来完成。使用 Done 样式的返回键可以告诉用户如何完成编辑，而不是仅仅依赖用户曾在非移动系统上使用过类似方法这一事实。图 6-1 显示了一个带有 Done 键的键盘。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_251_0.png)

图 6-1 将 Return 键的名称设置为 Done（左）会告诉用户如何完成字段编辑。你可以直接在代码中指定，或使用 IB 的文本字段 Attributes 检查器来自定义文本字段的外观和行为。

- **成为委托。** 你可以通过代码设置文本字段的 `delegate` 属性为你的视图控制器，或者在 IB 中右键单击文本字段并在那里进行赋值。确保你的视图控制器声明并实现 `UITextFieldDelegate` 协议。

- **实现 `textFieldShouldReturn:` 方法。** 此方法捕获所有返回键按下事件，无论它们如何命名。使用此方法放弃第一响应者并隐藏键盘，直到用户触摸另一个文本字段或文本视图。

**注意**

你也可以使用 `textFieldShouldReturn:` 在按下返回键时执行操作，同时收起键盘。

你的代码需要处理每一点，以为你的 `UITextField` 实例创建流畅的交互过程。

### 阻止键盘收起

正如你可以掌控键盘收起一样，你的代码也可以阻止该操作。当当前响应者不支持文本时，视图控制器可以强制键盘保留在屏幕上。为此，重写 `disablesAutomaticKeyboardDismissal` 方法。该方法返回一个布尔值，用于允许或禁止键盘收起。

### 文本特性属性

文本字段实现 `UITextInputTraits` 协议。该协议提供八个属性，你可以通过设置它们来定义字段处理文本输入的方式：

- **autocapitalizationType**——定义文本自动大写样式。可用样式包括句首大写、单词大写、全大写和不自动大写。输入用户名和密码时避免使用大写。对于专有名称和街道地址条目字段，使用单词大写。

- **autocorrectionType**——指定文本是否受 iOS 自动更正功能影响。当此属性启用（设置为 `UITextAutocorrectionTypeYes`）时，iOS 会向用户建议替换单词。大多数开发者会为用户名字段和密码字段禁用自动更正，这样 iOS 就不会意外地将 myFacebookAccount 更正为例如 myofacial count。

- **spellCheckingType**——决定是否在用户输入时启用拼写检查。使用 `UITextSpellCheckingTypeYes` 启用，使用 `UITextSpellCheckingTypeNo` 禁用。拼写检查不同于自动更正，后者会在用户输入时就地更新项目。拼写检查会检测文本视图中的拼写错误项目并加下划线，为更正替换提供视觉提示。默认情况下，只要自动更正处于活动状态，拼写检查就会启用。



-   **keyboardAppearance**——提供两种键盘呈现样式：浅色外观（默认）和深色外观。

-   **keyboardType**——允许你指定用户与字段或文本视图交互时出现的键盘类型。iOS 提供了近十余种变体。这些类型包括标准 ASCII、数字和标点符号、基于 PIN 码的数字输入（0–9）、电话号码输入（0–9, #, *）、十进制数字输入（0–9, 和 .）、URL 优化型（突出的 .、/ 和 .com）、电子邮件优化型（突出的 @ 和 .）以及 Twitter 优化型（突出的 @ 和 #）。

每种键盘在字符组合方面都有各自的优缺点。例如，电子邮件键盘旨在支持地址输入，它包含 @ 符号以及文本。Twitter 键盘则提供了访问井号（#）符号以及用户 ID（@）符号的便捷途径。

-   **enablesReturnKeyAutomatically**——有助于控制当输入字段或视图中没有文本时，返回键是否被禁用。如果你将此属性设置为 YES，则在用户输入至少一个字符后，返回键将变为可用状态。

-   **returnKeyType**——指定键盘上返回键上显示的文本。你可以从默认（Return/返回）、Go（前往）、Google、Join（加入）、Next（下一个）、Route（路线）、Search（搜索）、Send（发送）、Yahoo、Done（完成）和 Emergency Call（紧急呼叫）中进行选择。选择一个与用户完成任务时执行的操作相匹配的值。

-   **secureTextEntry**——切换一种旨在提供更安全文本输入的文本隐藏功能。当此属性启用时，你可以看到输入的最后一个个字符，但所有其他字符都显示为一串点。请为密码文本字段开启此功能。

## 其他文本字段属性

除了标准的文本特性外，文本字段还提供了控制字段呈现方式的其他属性。以下是你应该了解的一些属性：

-   **Placeholder（占位符）**——图 6-2 展示了字段的占位符文本。当文本字段为空时，此文本以浅灰色显示。它提供了一个用户提示，描述该字段的目标内容。如图 6-2 所示，请使用占位符提供使用提示，例如“用户名”或“电子邮件地址”。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_253_0.png)

图 6-2 当字段为空时，占位符文本以浅灰色显示在文本字段内部。添加到字段中的任何文本都会遮盖占位符。你可以通过使用 IB 文本字段的属性检查器（Attributes inspector）或通过编辑字段对象的 placeholder 属性来设置此文本。

-   **Border style（边框样式）**——文本字段允许你控制文本区域周围显示的 borderStyle 类型。你可以选择简单的线条、凸起边框（bezel）和圆角矩形呈现方式（在图 6-2 中使用）。这些样式在 IB 中最佳呈现，在那里属性检查器允许你在不同样式之间切换。

-   **Clear button（清除按钮）**——文本字段的清除按钮显示为输入区域右侧的 X。设置 clearButtonMode 以指定此按钮何时出现：始终出现（UITextFieldViewModeAlways）、从不出现（UITextFieldViewModeNever）、编辑时出现（UITextFieldViewModeWhileEditing）或除非正在编辑否则不出现（UITextFieldViewModeUnlessEditing）。“始终出现”赋予用户最大的控制权。

### 配方 6-1 使用完成键关闭文本字段键盘

```
// 当用户点击“完成”时关闭键盘
// (BOOL)textFieldShouldReturn: (UITextField *)textField
{
    [textField resignFirstResponder];
    return YES;
}

- (void)viewDidLoad
{
    [super viewDidLoad];

    // 更新所有文本字段（包括在 IB 中定义的字段），
    // 设置委托、返回键类型以及其他有用的特性
    for (UIView *view in self.view.subviews)
    {
        if ([view isKindOfClass:[UITextField class]])
        {
            UITextField *aTextField = (UITextField *)view;
            aTextField.delegate = self;

            aTextField.returnKeyType = UIReturnKeyDone;
            aTextField.clearButtonMode =
                UITextFieldViewModeWhileEditing;

            aTextField.borderStyle = UITextBorderStyleRoundedRect;
            aTextField.contentVerticalAlignment =
                UIControlContentVerticalAlignmentCenter;
            aTextField.autocorrectionType =
                UITextAutocorrectionTypeNo;

            aTextField.font =
                [UIFont fontWithName:@"Futura" size:12.0f];
            aTextField.placeholder = @"Placeholder";
        }
    }
}
```

获取此配方的代码

要找到此配方的完整示例项目，请将你的浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 6 章的文件夹。

## 配方：使用自定义辅助视图关闭文本视图

自定义辅助视图允许你在键盘显示在屏幕上时呈现内容。常见用途包括添加自定义按钮以及其他控件，例如影响用户输入文本时的字体和颜色选择器，或通过表单进行额外的导航。配方 6-2 添加了两个按钮：一个用于清除已输入的文本，另一个用于关闭键盘。图 6-3 展示了带有这些附加组件的键盘。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_255_0.png)

图 6-3 辅助输入视图允许你向标准的 iOS 键盘呈现添加自定义视图元素。在这里，一对按钮增强了 iPhone 和 iPad 键盘的功能。

每个辅助视图都与特定的响应者（UIResponder 类的后代）相关联，例如文本字段或文本视图。通过设置视图的 inputAccessoryView 属性来添加辅助视图。配方 6-2 使用简单的工具栏作为其辅助视图，以最小的代码量提供额外功能。

在工具栏中添加“完成”按钮，为文本视图（大的、可滚动的、多行文本编辑视图）提供了与配方 6-1 为文本字段（单行文本输入控件）提供的相同类型的用户控制。不同之处在于，这种方法允许文本视图继续使用返回键为文本添加换行符以进行分段。

### 注意

本书的技术审阅者之一写道，他永远记不清哪个是文本视图，哪个是文本字段。对此，我回答：“View 是二（two）；Field 是封闭的（sealed）。”文本视图可以使用任意数量的行（包括两行或更多）。文本字段是单行文本输入控件，限于带有样式化的边框。

iOS 开发者 Phil Mills 提供了一个更有趣的助记词：“拿着我的文本字段……请。”正如他指出的那样，文本字段是单行（one-liners）。

配方 6-2 中的“完成”按钮在其回调方法中放弃第一响应者状态。对于键盘自动包含关闭按钮的 iPad 用户，此按钮并非必需，但在此处使用也无害。如果你想在通用应用程序在 iPad 上运行时过滤掉“完成”按钮，请检查当前的用户界面惯用语。以下宏提供了一种测试是否为 iPad 的简单方法：

```
#define IS_IPAD (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPad)
```

务必牢记，Apple 可能会引入新的 iOS 设备外形因素，提供给用户的空间可能更多或更少，因此请相应地编写代码，特别是当处理像辅助视图这样消耗屏幕空间的功能时。就目前现有的两种惯用语（iPhone 和 iPad）而言，在这件事上你能做的确实不多，但在代码中可能在将来会发生变化的地方插入注释是值得的。

### 配方 6-2 向键盘添加自定义按钮

```
@implementation TestBedViewController

    UITextView *textView;
    UIToolbar *toolBar;
}

// 从文本视图中移除文本
- (void)clearText
{
    [textView setText:@""];
}

// 通过放弃第一响应者状态来关闭键盘
- (void)leaveKeyboardMode
{
    [textView resignFirstResponder];
}

- (UIToolbar *)accessoryView
{
    // 创建带有“清除”和“完成”的工具栏
    toolbar = [[UIToolbar alloc] initWithFrame:
CGRectMake(0.0f, 0.0f, self.view.frame.size.width, 44.0f)];
toolBar.tintColor = [UIColor darkGrayColor];

// 将项目设置为 清除 - 弹性空间 - 完成
NSMutableArray *items = [NSMutableArray array];
[items addObject:[BARBUTTON(@"Clear", @selector(clearText))]];
[items addObject:[UIBarButtonItem alloc] initWithBarButtonSystemItem:UIBarButtonSystemItemFlexibleSpace nil]];
[items addObject:[BARBUTTON(@"Done", @selector(leaveKeyboardMode))]];
toolBar.items = items;

return toolBar;
}
```

```
-(void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    // 创建文本视图并添加自定义辅助视图
    textView = [[UITextView alloc] initWithFrame:self.view.bounds];
    textView.font = [UIFont fontWithName:@"Georgia"
                                    size:[IS_IPAD] ? 24.0f : 14.0f];
    textView.inputAccessoryView = [self accessoryView];

    // 使用约束填充应用程序边界
    [self.view addSubview:textView];
    PREPCONSTRAINTS(textView);
    STRETCH_VIEW(self.view, textView);
}
@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将你的浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 6 章的文件夹。

## 配方：调整键盘周围的视图

iOS 键盘出于设计原因通常很大。只要在使用，它们就会占据屏幕很大的一部分。因此，你希望调整你的文本字段和文本视图，以便键盘在屏幕出现时不会遮挡它们。图 6-4 说明了这个问题。





![](img/7fb1770b24e24978c260ab0c4aeba5d4_258_0.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_258_1.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_258_2.png)

图 6-4 键盘占据了 iOS 设备屏幕的很大一部分。如果当键盘出现时你不强制视图自行调整大小并/或在屏幕上向上移动，键盘就会遮挡本应保持可见的屏幕内容。你无法看到最后一张图片中的底部文本，因为文本视图延伸到键盘后面，一直延伸到屏幕底部。

顶部图片展示了源文本视图，在它成为第一响应者之前。中间图片展示了用户期望发生的情况——即即使键盘在屏幕上，整个视图仍可通过触摸访问。底部图片展示了当你既不调整大小也不重新定位视图时会发生什么。在这种情况下，大约三分之一的屏幕文本视图内容变得无法访问。用户无法看到最后一行文本，更不用说以任何有意义的方式进行编辑了。键盘会阻止任何触摸事件传递到大约最后一段文本。

通过允许视图调整大小或围绕键盘移动来缓解键盘的遮挡。当键盘出现时，仍需交互的视图应自行调整位置以避开键盘，从而避免重叠。为此，你的应用程序必须订阅键盘通知。

iOS 提供了多个通知，它们通过标准的 NSNotificationCenter 发送，如下所示：

- UIKeyboardWillShowNotification
- UIKeyboardDidShowNotification
- UIKeyboardWillChangeFrameNotification
- UIKeyboardWillHideNotification
- UIKeyboardDidHideNotification

通过将你的类添加为观察者来监听这些通知。以下代码片段监听“will hide”通知，并使用目标-选择器回调：

```objc
[[NSNotificationCenter defaultCenter] addObserver:self
selector:@selector(keyboardWillHide:)
name:UIKeyboardWillHideNotification object:nil];
```

你也可以通过基于块的 API 处理通知更新。

你通常想要监听的两个通知是“will show”和“will hide”，它们为你提供了在键盘出现在屏幕上或准备离开时作出反应的机会。每个通知都提供一个 userInfo 字典，使用 UIKeyboardFrameEndUserInfoKey 键提供键盘的结束帧。你无法直接访问键盘本身。

获取键盘帧可让你使视图适应键盘的存在。配方 6-3 添加了一个键盘间隔视图，它会调整其约束以适应键盘的高度。当添加到布局底部时，键盘间隔视图会监听并管理键盘事件，并相应地调整大小。当你使用间隔视图约束文本视图时，随着间隔视图调整大小，文本视图也会相应调整：

```objc
// Create a spacer
KeyboardSpacingView *spacer =
[KeyboardSpacingView installToView:self.view];
```

```objc
// Place the spacer under the text view
CONSTRAINT(self.view, @"V:|[textView][spacer]|",
NSDictionaryOfVariableBindings(textView, spacer));
```

此实现完全感知硬件，并能正确适应可选的输入附件视图。

### 配方 6-3 创建专用的键盘间隔视图

```objc
@implementation KeyboardSpacingView
{
    NSLayoutConstraint *heightConstraint;
}

// Listen for keyboard
- (void)establishNotificationHandlers
{
    // Listen for keyboard appearance
    [[NSNotificationCenter defaultCenter]
     addObserverForName:UIKeyboardWillShowNotification
     object:nil queue:[NSOperationQueue mainQueue]
     usingBlock:^(NSNotification *note)
     {
         // Patch keyboard frame
         NSDictionary *userInfo = note.userInfo;
         NSTimeInterval duration =
         [userInfo[UIKeyboardAnimationDurationUserInfoKey]
         doubleValue];
         CGRect keyboardEndFrame = [self.superview
         convertRect:[userInfo[UIKeyboardFrameEndUserInfoKey]
         CGRectValue]
         fromView:self.window];

         // Adjust to window
         CGRect windowFrame = [self.superview
         convertRect:self.window.frame fromView:self.window];
         CGFloat heightOffset = (windowFrame.size.height -
         keyboardEndFrame.origin.y) -
         self.superview.frame.origin.y;

         // Update and animate height constraint
         heightConstraint.constant = heightOffset;
         [UIView animateWithDuration:duration animations:^{
         [self.superview layoutIfNeeded];
         }];
     }];

// Listen for keyboard exit
[[NSNotificationCenter defaultCenter]
 addObserverForName:UIKeyboardWillHideNotification object:nil
 queue:[NSOperationQueue mainQueue]
 usingBlock:^(NSNotification *note)
{
    // Reset to zero
    NSDictionary *userInfo = note.userInfo;
    NSTimeInterval duration =
    [userInfo[UIKeyboardAnimationDurationUserInfoKey]
    doubleValue];
    heightConstraint.constant = 0;
    [UIView animateWithDuration:duration animations:^{
        [self.superview layoutIfNeeded];
    }];
}];

}

// Stretch sides and bottom of spacer to superview
- (void)layoutView
{
    self.translatesAutoresizingMaskIntoConstraints = NO;
    if (!self.superview) return;
    for (NSString *constraintString in @[@"H:|[view]|", @"V:|[view]|"])
    {
        NSArray *constraints = [NSLayoutConstraint
            constraintsWithVisualFormat:constraintString options:0
            metrics:nil views:@{@"view":self}];
        [self.superview addConstraints:constraints];
    }
    heightConstraint = [NSLayoutConstraint constraintWithItem:self
        attribute:NSLayoutAttributeHeight
        relatedBy:NSLayoutRelationEqual toItem:nil
        attribute:NSLayoutAttributeNotAnAttribute multiplier:1.0f
        constant:0.0f];
    [self addConstraint:heightConstraint];
}

+ (instancetype)installToView:(UIView *)parent
{
    if (!parent) return nil;
    KeyboardSpacingView *view = [[self alloc] init];
    [parent addSubview:view];

    [view layoutView];
    [view establishNotificationHandlers];
    return view;
}

@end
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/OS-7-Cookbook，然后转到第 6 章的文件夹。

## 配方：创建自定义输入视图

每当文本视图或文本字段成为第一响应者时，自定义输入视图会用你设计的视图替换键盘。你可以将自定义输入视图添加到非文本视图以及文本视图。配方 6-4 专注于文本场景。

当你设置响应者的 inputView 属性时，分配给该属性的视图会替换系统键盘。演示此功能最简单的方法是创建一个彩色视图并将其分配给 inputView 属性。请考虑以下代码片段。它创建了两个文本字段。代码将第二个字段的 inputView 属性分配给一个具有紫色背景的基本 UITextView 实例：

```objc
// Create two standard text fields
UITextField *textField1 = [[UITextField alloc] init];
textField1.borderStyle = UITextBorderStyleRoundedRect;
[self.view addSubview:textField1];
PREPCONSTRAINTS(textField1);
CONSTRAIN_SIZE(textField1, 30, 200);
CENTER_VIEW_H(self.view, textField1);
ALIGN_VIEW_TOP_CONSTANT(self.view, textField1, 40);

UITextField *textField2 = [[UITextField alloc] init];
textField2.borderStyle = UITextBorderStyleRoundedRect;
[self.view addSubview:textField2];
PREPCONSTRAINTS(textField2);
CONSTRAIN_SIZE(textField2, 30, 200);
CENTER_VIEW_H(self.view, textField2);
ALIGN_VIEW_TOP_CONSTANT(self.view, textField2, 80);
```

```objc
// Create a purple view to be used as the input view
UITextView *purpleView = [[UITextView alloc] initWithFrame:
CGRectMake(0.0f, 0.0f, self.view.frame.size.width, 120.0f)];
purpleView.backgroundColor = COOKBOOK_PURPLE_COLOR;
```

```objc
// Assign the input view
textField2.inputView = purpleView;
```

图 6-5 展示了此代码片段的结果。当第一个文本字段成为第一响应者时，系统提供的键盘会滚动到屏幕上；当第二个字段被选中时，则改为显示紫色视图。





![](img/7fb1770b24e24978c260ab0c4aeba5d4_263_0.png)

图 6-5 在其他方面完全相同，这两个文本字段在成为第一响应者时会产生不同结果。顶部字段（左图）显示标准键盘。分配给底部字段 inputView 属性的纯色视图（右图）替换了系统键盘。

由于紫色视图没有提供任何交互元素，你几乎无事可做。你无法输入文本；你无法关闭“键盘”。你只能惊叹于显示自定义视图的功能。重新选择顶部文本字段即可切换回标准键盘。

在大多数实际编码中，自定义输入视图并不用于文本输入。尽管输入视图在其他设计模式中（尤其是游戏）扮演重要角色，但它们对文本的实用性相当有限。这是因为 inputAccessoryView 属性可以在不牺牲内置按键的情况下扩展键盘选项。此外，键盘选项的范围现在包括数字和小数输入（在 iOS 4.1 中添加）。这些是早期 iOS 版本中设计自定义键盘的主要需求。

在处理文本时，自定义输入视图在什么情况下才有意义？对于那些愿意投入时间和精力开发自己的键盘，并考虑各种平台和方向（更不用说 Shift 修饰键）的人来说，输入视图可以完全控制用户体验。你创建一个完全定制的细长输入元素，用它替换系统键盘，其外观和感觉与你的设计独特契合。这需要大量工作，涉及多个层面。

配方 6-4 提供了一个自定义文本输入视图的最简示例。它不提供字符输入，而是提供两个按钮：一个输入 Hello，另一个输入 World（见图 6-6）。点击时，每个按钮都会将单词插入其附加的文本视图。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_264_0.png)

图 6-6 作为该文本视图输入视图附加的自定义键盘允许用户输入 Hello 和 World——仅此而已。

创建这样的自定义文本输入视图的挑战在于文本更改如何传播回第一响应者。iOS 没有提供直接链接或属性来告诉自定义输入视图其所有者是谁，你也不能使用简单的父视图属性。由于这一挑战，你可能希望实现一个简单的 UIView 类扩展来恢复当前第一响应者：

```objective-c
@interface UIView (FirstResponderUtility)
+ (UIView *)currentResponder;
@end

@implementation UIView (FirstResponderUtility)
- (UIView *)findFirstResponder
{
    if ((self isFirstResponder)) return self;

    for (UIView *view in self.subviews)
    {
        UIView *responder = [view findFirstResponder];
        if (responder) return responder;
    }
    return nil;
}

+ (UIView *)currentResponder
{
    UIWindow *keyWindow = [[UIApplication sharedApplication] keyWindow];
    return [keyWindow findFirstResponder];
}
@end
```

> **注意**
>
> 在前面的代码片段中，类方法 currentResponder 的命名是为了略微避免与私有 API 冲突。
>
> firstResponder 是一个实际存在但未公开的方法。在生产代码中（而不是像本例这样的示例代码）向 Apple 的类添加类别方法时，一个很好的经验法则是：为所有方法名添加你的姓名首字母、公司首字母或其他唯一标识符作为前缀。这可以确保你的方法名不会与 Apple 的方法名或（重要的是）Apple 未来可能添加的任何方法重叠。为了提高示例中方法名的可读性和可识别性，本书没有遵循这一建议。

配方 6-4 构建了一个自定义 UIToolbar 作为输入视图，显示两个选项（Hello 和 World）。点击时，工具栏会将字符串插入第一响应者的文本中。如果尚未设置，它会检索第一响应者。然后检查响应者是否为 UITextView 类型。只有在这种情况下，它才会插入新文本。

关于输入视图，有一些普遍公认的事实。首先，所呈现输入视图的所有者始终是第一响应者。其次，该所有者是应用程序键窗口的子视图。你可以在代码中利用这些事实，不过你可能希望扩展配方 6-4 中所示的最简错误条件检查，尤其是在重用 responderView 实例变量方面。

### 配方 6-4 创建自定义输入视图

```objective-c
@interface InputToolbar : UIToolbar
@end

@implementation InputToolbar
{
    UIView *responderView;
}

- (void)insertString:(NSString *)string
{
    if (!responderView || ![responderView isFirstResponder])
    {
        responderView = [UIView currentResponder];
        if (!responderView) return;
    }

    if ([responderView isKindOfClass:[UITextView class]])
    {
        UITextView *textView = (UITextView *)responderView;
        NSMutableString *text =
            [NSMutableString stringWithString:textView.text];
        NSRange range = textView.selectedRange;
        [text replaceCharactersInRange:range withString:string];
        textView.text = text;
        textView.selectedRange =
            NSMakeRange(range.location + string.length, 0);
    }
    else
        NSLog(@"Cannot insert %@ in unknown class type (%@)",
            string, [responderView class]);
}

// Perform the two insertions.
// (void)hello:(id)sender { [self insertString:@"Hello "]; }
// (void)world:(id)sender { [self insertString:@"World "]; }

// Initialize the bar buttons on the toolbar
// (instancetype)initWithFrame:(CGRect)aFrame
{
    self = [super initWithFrame:aFrame];
    if (self)
    {
        NSMutableArray *theItems = [NSMutableArray array];
        [theItems addObject:SYSBARBUTTON(
            UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(
            @"Hello", @selector(hello:))];
        [theItems addObject:SYSBARBUTTON(
            UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(
            @"World", @selector(world:))];
        [theItems addObject:SYSBARBUTTON(
            UIBarButtonSystemItemFlexibleSpace, nil)];
        self.items = theItems;
    }
    return self;
}
@end
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 6 章的文件夹。

## 配方：使视图支持文本输入

虽然默认只有少数视图支持文本输入，但稍加努力，你就可以为几乎任何视图添加键盘支持。关键是简单的 UIKeyInput 协议。将其与一些第一响应者操作结合起来，你就可以更新任何视图以接受文本输入。

配方 6-5 演示了如何将标准 UIToolbar 转换为接受键盘输入的视图，让用户可以直接在工具栏中输入文本，如图 6-7 所示。当用户输入时，工具栏文本会更新，甚至能正确处理 Delete 键。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_267_0.png)

图 6-7 向工具栏添加 UIKeyInput 协议可将该视图转换为能够接受并显示键盘输入（包括删除）的视图。

此配方需要几个特性。首先，工具栏必须声明 UIKeyInput 协议。该协议表明该视图实现了简单的文本输入，并且可以在成为第一响应者时显示系统键盘（或根据需要显示自定义键盘）。

其次，工具栏必须保留状态——也就是说，必须存储正在输入的字符串。将字符串保存为保留的可变属性，可以让工具栏知道它当前正在处理什么文本，并将该文本显示给用户。

接下来，工具栏必须能够成为第一响应者。它通过两种方式实现：实现 canBecomeFirstResponder（返回 YES），以及捕获触摸以检测何时应承担该角色。添加触摸处理程序可以让工具栏在用户触摸视图时成为第一响应者。

最后，它必须实现三个必需的 UIKeyInput 协议方法：hasText、insertText: 和 deleteBackward。这些方法的作用正如其名称所示。只要视图有任何可用文本，hasText 方法就返回 YES。另外两个方法在当前插入点（对于本配方始终在末尾）插入文本，并从显示文本的末尾每次删除一个字符。

通过声明协议、成为第一响应者，并处理字符串状态和输入回调，配方 6-5 提供了一种为普通 UIView 元素添加基本文本输入的稳健方法。你可以将这些相同的文本功能扩展到许多其他类，包括标签、导航栏、按钮等，以根据需要用于你的应用程序。

### 配方 6-5 为无文本视图添加键盘输入

```objective-c
@interface KeyInputToolbar: UIToolbar <UIKeyInput>
@end

@implementation KeyInputToolbar
{
    NSMutableString *string;
}

// Is there text available that can be deleted
- (BOOL)hasText
{
    if (!string || !string.length) return NO;
    return YES;
}

// Reload the toolbar with the string
- (void)update
{
    NSMutableArray *theItems = [NSMutableArray array];
    [theItems addObject:SYSBARBUTTON(UIBarButtonSystemItemFlexibleSpace, nil)];
    [theItems addObject:BARBUTTON(string, @selector(becomeFirstResponder))];
    [theItems addObject:SYSBARBUTTON(UIBarButtonSystemItemFlexibleSpace, nil)];
```



```
self.items = theItems;
}
```

```
// 将新文本插入到字符串中
- (void)insertText:(NSString *)text
{
    if ([string isKindOfClass:[NSMutableString class]])
    {
        [string appendString:text];
        [self update];
    }
}
```

```
// 删除一个字符
- (void)deleteBackward
{
    // 超级谨慎，即使 hasText 报告为 YES
    if ([string length] > 0)
    {
        string = [NSMutableString string];
        return;
    }
    if ([string length])
        return;
    // 移除一个字符
    [string deleteCharactersInRange:NSMakeRange(string.length - 1, 1)];
    [self update];
}
```

```
// 当成为第一响应者时，发出相应通知。
// 可用于在导航栏中添加完成按钮
- (BOOL)becomeFirstResponder
{
    BOOL result = [super becomeFirstResponder];
    if (result)
    {
        [[NSNotificationCenter defaultCenter]
            postNotification:[NSNotification notificationWithName:
                @"KeyInputToolbarDidBecomeFirstResponder" object:nil]];
    }
    return result;
}
```

```
- (BOOL)canBecomeFirstResponder
{
    return YES;
}
```

```
- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event;
```

```
{
    [self becomeFirstResponder];
}
@end
```

### 获取此食谱的代码

要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 6 章的文件夹。

## 配方：为非文本视图添加自定义输入视图

虽然自定义输入视图可以应用于文本视图和文本框，但在其他使用场景中更有价值。输入不一定关于文本。事实上，通过将系统键盘排除在考虑之外，自定义输入视图可以适用于你需要设置的任何类型场景。

将输入视图视为仅在特定视图类成为第一响应者时出现的上下文敏感图形菜单。当你点击一只鸣禽时，或许屏幕上会滚动出一组武器，包括弓、锤子和剑。用户可以选择战士应应用的攻击类型。或者想象一个图形布局程序。当点击圆形、正方形或线条时，也许会显示一个屏幕调色板，让用户设置描边宽度、描边颜色和填充。自定义输入视图实用性的唯一限制是想象力。

食谱 6-6 展示了自定义输入视图如何影响非文本视图。它结合了食谱 6-4 和 6-5 的代码，创建了一个输入感知视图（ColorView），可以通过触摸成为第一响应者，以及一个输入视图（InputToolbar），影响该主要视图的显示。在此示例中，基础视图的角色仅限于显示颜色。工具栏控制是什么颜色。

因为没有其他方式转移第一响应者控制，输入视图还提供完成按钮，允许用户关闭键盘，从而从大颜色视图中辞去第一响应者。

### 添加输入点击

使用 UIDevice 类为自定义输入辅助视图添加输入点击。playInputClick 方法播放标准系统键盘点击声，并可在响应用户输入点击时调用。

在辅助类中采用 UIInputViewAudioFeedback 协议，并添加始终返回 YES 的 enableInputClicksWhenVisible 委托方法。这将音频播放推迟到用户设置，该设置在 设置 > 声音 中设置。要听到这些点击声，用户必须已启用键盘点击反馈。如果用户未这样做，对 playInputClick 的调用将被简单忽略。

## 配方 6-6 为非文本视图创建自定义输入控制器

```objective-c
@interface ColorView : UIView
@property (strong) UIView *inputView;
@end
```

```objective-c
// 键入感知视图
// 实现 ColorView

// UITextInput 协议
- (BOOL)hasText { return NO; }
- (void)insertText:(NSString *)text {}
- (void)deleteBackward {}

// 第一响应者支持
- (BOOL)canBecomeFirstResponder { return YES; }
- (void)touchesBegan:(NSSet *)touches
             withEvent:(UIEvent *)event { [self becomeFirstResponder]; }

// 初始化为允许用户交互
- (instancetype)initWithFrame:(CGRect)aFrame
{
    self = [super initWithFrame:aFrame];
    if (self)
    {
        self.backgroundColor = COOKBOOK_PURPLE_COLOR;
        self.userInteractionEnabled = YES;
    }
    return self;
}
@end
```

```objective-c
// 颜色输入工具栏
@interface InputToolbar : UIToolbar <UIInputViewAudioFeedback>
@end

@implementation InputToolbar
- (BOOL)enableInputClicksWhenVisible
{
    return YES;
}

- (void)updateColor:(UIColor *)aColor
{
    [UIView currentResponder].backgroundColor = aColor;
    [[UIDevice currentDevice] playInputClick];
}
```

```objective-c
// 颜色更新
- (void)light:(id)sender
{
    [self updateColor:[COOKBOOK_PURPLE_COLOR colorWithAlphaComponent:0.33f]];
}
- (void)medium:(id)sender
{
    [self updateColor:[COOKBOOK_PURPLE_COLOR colorWithAlphaComponent:0.66f]];
}
- (void)dark:(id)sender
{
    [self updateColor:COOKBOOK_PURPLE_COLOR];
}

// 按完成时取消第一响应者
- (void)done:(id)sender
{
    [[UIView currentResponder] resignFirstResponder];
}

// 创建包含每个选项的工具栏
- (instancetype)initWithFrame:(CGRect)aFrame
{
    self = [super initWithFrame:aFrame];
    if (self)
    {
        NSMutableArray *theItems = [NSMutableArray array];
        [theItems addObject:BARBUTTON(@"Light", @selector(light:))];
        [theItems addObject:SYSBARBUTTON(UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(@"Medium", @selector(medium:))];
        [theItems addObject:SYSBARBUTTON(UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(@"Dark", @selector(dark:))];
        [theItems addObject:SYSBARBUTTON(UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(@"Done", @selector(done:))];
        self.items = theItems;
    }
    return self;
}
@end
```

### 获取此配方的代码

要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 6 章的文件夹。

## 配方：构建更好的文本编辑器（第一部分）

撤销支持和持久性有助于在应用程序中创建更好的文本编辑器。这些功能确保用户可以撤销错误，并从上次停止的地方继续工作。实现这些功能所需的编程代码少得惊人，正如食谱 6-7 所示。

文本视图提供了内置支持，与选择、剪切、复制和粘贴协同工作。撤销管理器理解这些操作，可能的用户消息可能包括撤销粘贴、重做剪切等。视图控制器需要做的实例化一个撤销管理器，其余工作留给内置对象。

食谱 6-7 在键盘辅助视图上添加撤销和重做按钮。这些按钮必须在文本视图内容每次更改时更新。为实现此目标，视图控制器成为文本视图的委托，并实现 textViewDidChange: 委托方法。相应地启用或禁用按钮。

此食谱使用持久性在应用程序启动之间存储文本内容。在 performArchive 方法中将其内容存档到文件。应用程序委托在应用程序即将挂起之前以及每次文本视图辞去第一响应者状态时调用此方法，以确保数据在应用程序会话之间保持新鲜和最新：

```objective-c
- (void)applicationWillResignActive:(UIApplication *)application
{
    [tbcv archiveData];
}
```

启动时，该文件中的任何数据都被读入以在视图控制器设置期间初始化文本视图实例。

## 配方 6-7 为文本视图添加撤销支持和持久性

```objective-c
#define SYSBARBUTTON(ITEM, SELECTOR) \
    [[UIBarButtonItem alloc] initWithBarButtonSystemItem:ITEM \
    target:TARGET action:SELECTOR]
#define SYSBARBUTTON_TARGET(ITEM, TARGET, SELECTOR) \
    [[UIBarButtonItem alloc] initWithBarButtonSystemItem:ITEM \
    target:TARGET action:SELECTOR]

// 将数据存储到文件
- (void)archiveData
{
    [textView.text writeToFile:DATAPATH atomically:YES
                    encoding:NSUTF8StringEncoding error:nil];
}

// 更新撤销和重做按钮状态
- (void)textViewDidChange:(UITextView *)textView
{
```




### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 6 章对应的文件夹。

## 配方：构建更好的文本编辑器（第二部分）

从 iOS 6 开始，文本视图和文本字段支持带属性的文本字符串（即支持样式而不仅仅是纯文本的字符串）。这使你能够创建功能丰富、支持多种字体、样式和颜色的文本视图和字段。

在 iOS 7 之前，除了简单样式之外，大部分此类功能都严重依赖 Core Text。借助 Text Kit，这种支持得到了简化并扩展。对于简单的文本编辑器，只需很少的工作即可添加对基本样式的支持：粗体、斜体和下划线。

### 启用带属性的文本

要处理样式请求，你必须更改一个标志，使文本视图能够处理带属性的（换言之，带样式的）文本。将 allowsEditingTextAttributes 属性设置为 YES。这样做之后，会发生几件事：

-   文本视图开始更新其 attributedText 属性。此属性使你能够将文本视图的内容作为带属性的字符串检索。
-   该视图开始响应一系列特殊的 UIResponder 方法，这些方法会为选中文本切换粗体、斜体和下划线。这些方法将在下一节中详细说明。
-   该视图的交互式用户界面菜单开始显示新选项，允许用户使用粗体、斜体和下划线为当前选择设置样式。

### 控制属性

在 iOS 6 中，NSObject 提供了控制若干文本属性的方法。这些方法旨在供 UIResponder 子类使用，并且是 UIResponderStandardEditActions 非正式协议的一部分。该协议为 iOS 用户界面声明了常见的编辑命令。

我们关注的方法包括 toggleBoldface:、toggleItalics: 和 toggleUnderline:。这三个方法会将样式应用于当前文本选择；如果样式已经应用，则将其移除。

要允许这些更新，你只需告诉响应者（在本例中是一个文本视图）启用文本属性编辑。相关的文本视图或文本字段会完成所有繁重的工作。你只需使用栏按钮操作即可实现这些调用。

配方 6-8 演示了如何将这些功能构建到你的 iOS 应用程序中。图 6-8 展示了本配方构建的界面。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_277_0.png)

图 6-8 UIResponderStandardEditActions 协议定义了常见的文本编辑命令，你可以将它们封装到用户界面中。键盘附件视图除了提供自动出现在系统菜单中的 BIU 选项外，还提供了一键访问。附件视图允许你全选（Sel），或应用（或移除）粗体（B）、斜体（I）和下划线（U）。

### 其他响应者功能

注意附件栏上的 Sel 选项，它位于 BIU（粗体、斜体和下划线）选项的左侧。这个栏按钮通过用于样式切换的同一 UIResponderStandardEditActions 协议添加了“全选”功能。编辑方法包括以下内容：

-   copy:、cut:、delete: 和 paste: 用于基本编辑
-   select: 和 selectAll: 用于选择
-   toggleBoldface:、toggleItalics: 和 toggleUnderline: 用于样式更新

该协议还允许你通过 makeTextWritingDirectionLeftToRight: 和 makeTextWritingDirectionRightToLeft: 方法控制书写方向。

### 配方 6-8 增强文本编辑器

```objc
// Handy bar button macros
#define BARBUTTON_TITLE(TITLE, SELECTOR) { [UIBarButtonItem alloc] \
initWithTitle:TITLE style:UIBarButtonItemStylePlain \
target:self action:SELECTOR}
#define BARBUTTON_TARGET(TARGET, TITLE, SELECTOR) \
{[UIBarButtonItem alloc] initWithTitle:TITLE \
style:UIBarButtonItemStylePlain target:TARGET action:SELECTOR}
#define SYSBARBUTTON_ITEM(ITEM, SELECTOR) {[UIBarButtonItem alloc] \
initWithBarButtonSystemItem:ITEM target:self action:SELECTOR}
#define SYSBARBUTTON_SYSTEMITEM(ITEM, TARGET, SELECTOR) \
{[UIBarButtonItem alloc] initWithBarButtonSystemItem:ITEM \
target:TARGET action:SELECTOR}
```

```objc
// Choose which items to enable and disable on the toolbar
- (void)loadAccessoryView
{
    NSMutableArray *items = [NSMutableArray array];

    BOOL canUndo = [textView.undoManager canUndo];
    UIBarButtonItem *undoItem = SYSBARBUTTON_SYSTEMITEM(
        UIBarButtonSystemItemUndo, self, @selector(undo));
    undoItem.enabled = canUndo;
    [items addObject:undoItem];
```

```objc
    BOOL canRedo = [textView.undoManager canRedo];
    UIBarButtonItem *redoItem = SYSBARBUTTON_SYSTEMITEM(
        UIBarButtonSystemItemRedo, self, @selector(redo));
    redoItem.enabled = canRedo;
    [items addObject:redoItem];
```

```objc
    // Add select all
    [items addObject:SYSBARBUTTON_ITEM(UIBarButtonSystemItemFlexibleSpace, nil)];
    [items addObject:BARBUTTON_TARGET(textView, @"Sel", @selector(selectAll:))];
```

```objc
    // Add style buttons
    [items addObject:SYSBARBUTTON_ITEM(UIBarButtonSystemItemFlexibleSpace, nil)];
    [items addObject:BARBUTTON_TARGET(textView,
        @"B", @selector(toggleBoldface:))];
    [items addObject:BARBUTTON_TARGET(textView,
        @"I", @selector(toggleItalics:))];
    [items addObject:BARBUTTON_TARGET(textView,
        @"U", @selector(toggleUnderline:))];

    [items addObject:SYSBARBUTTON_ITEM(UIBarButtonSystemItemFlexibleSpace, nil)];
    [items addObject:BARBUTTON_TITLE(@"Done", @selector(leaveKeyboardMode))];

    toolbar.items = items;
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 6 章对应的文件夹。

## 配方：文本输入过滤

有时你可能希望确保用户只输入某个字符子集。例如，你可能想创建一个仅接受数字、不处理字母的文本字段。虽然你可以使用谓词将最终输入与正则表达式进行匹配测试（NSPredicate 类的 MATCH 运算符支持正则表达式值，并在配方 6-10 中进行了演示），但对于过滤数据，在输入每个新字符时将其与合法字符集进行检查会更容易。

UITextField 委托可以在输入这些字符时捕获它们，并决定是否将每个字符添加到活动文本字段中。可选的 textField:shouldChangeCharactersInRange:replacementString: 委托方法返回 YES 以允许新输入的字符，或返回 NO 以不允许它（或它们）。实际上，它是逐字符工作的，在用户每次敲击键盘后调用。然而，在 iOS 5 支持剪贴板的情况下，当文本粘贴到文本字段时，替换字符串理论上可能更长。

配方 6-9 会在新字符串中查找任何不允许的字符。当找到这些字符时，它会拒绝该输入，使文本字段保持未编辑状态。它会完全拒绝粘贴混合了允许和不允许字符的文本。

本配方考虑了四种场景：仅字母的文本输入、数字、带允许小数点的数字，以及字母数字混合字符。你可以根据需要使用任何合法字符集来调整此示例。

第三种输入类型，即带小数点的数字，使用了一个小技巧来确保只输入一个小数点。一旦它在关联的文本字段中发现句点字符，它就会将其接受的字符集从包含句点的集合切换为不包含句点的集合。用户可以通过粘贴绕过这一点。即使你认为用户不太可能这样做，也要针对这种可能性进行设计。通过重写文本字段的 canPerformAction:withSender: 方法，专门排除此操作，从而禁止粘贴。

以下代码片段确保用户无法粘贴到文本字段中。当被查询 paste: 操作时，它返回 no。类似的保护措施在字段有可选文本（hasText）时提供选择（select 和 select all）。cut 和 copy 选项要求用户选择包含有效的非空选择范围：




@interface LimitedTextField : UITextField
@end

@implementation LimitedTextField
- (BOOL)canPerformAction:(SEL)action withSender:(id)sender
{
    UITextFieldRange *range = self.selectedTextRange;
    BOOL hasText = self.text.length > 0;

    if (action == @selector(cut:)) return [range empty];
    if (action == @selector(copy:)) return !range.empty;
    if (action == @selector(select:)) return hasText;
    if (action == @selector(selectAll:)) return hasText;
    if (action == @selector(paste:)) return NO;

    return NO;
}
@end

教训是：当你留下可乘之机时，永远不要低估用户破坏你设计的本事。

### 配方 6-9 过滤用户文本输入

```objective-c
#define ALPHA @"ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz "

// IMPLEMENTATION TestBedViewController
- (BOOL)textField:(UITextField *)aTextField
shouldChangeCharactersInRange:(NSRange)range
replacementString:(NSString *)string
{
    NSMutableCharacterSet *cs =
    [NSMutableCharacterSet
    characterSetWithCharactersInString:@"*"];

    switch (segmentedControl.selectedSegmentIndex)
    {
        case 0:
        [cs addCharactersInString:ALPHA];
        break;
        case 1:
        [cs formUnionWithCharacterSet:
        [NSCharacterSet decimalDigitCharacterSet]];
        break;
        case 2:
        [cs formUnionWithCharacterSet:
        [NSCharacterSet decimalDigitCharacterSet]];
        // permit one decimal only
        if ([textField.text rangeOfString:@"."].location
            == NSNotFound)
        {
            [cs addCharactersInString:@"."];
        }
        break;
        case 3:
        [cs addCharactersInString:ALPHA];
        [cs formUnionWithCharacterSet:
        [NSCharacterSet decimalDigitCharacterSet]];
        break;
        default:
        break;
    }

    NSString *filtered =
        [[string componentsSeparatedByCharactersInSet:[cs invertedSet]]
         componentsJoinedByString:@""];
    BOOL basicText = [string isEqualToString:filtered];
    return basicText;
}

- (void)segmentChanged:(UISegmentedControl *)seg
{
    // Reset text on segment change
    textField.text = @"";
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    // Create a testbed text field to work with
    textField = [[UITextField alloc] init];
    textField.placeholder = @"Enter Text";
    [self.view addSubview:textField];

    PRECONSTRAINTS(textField);
    CONSTRAINT(self.view, textField, @"V:|-30-[textField]*");
    CONSTRAINT(self.view, textField, @"H:|-[textField(>0)]-|*");

    textField.delegate = self;
    textField.returnKeyType = UIReturnKeyDone;
    textField.clearButtonMode = UITextFieldViewModeAlways;
    textField.borderStyle = UITextBorderStyleRoundedRect;
    textField.autocorrectionType = UITextAutocorrectionTypeNo;

    // Add segmented control with entry options
    segmentedControl = [[UISegmentedControl alloc] initWithItems:
    [@"ABC 123 2.42C" componentsSeparatedByString:@" "]];
    segmentedControl.selectedSegmentIndex = 0;
    [segmentedControl addTarget:self action:@selector(segmentChanged:)
    forControlEvents:UIControlEventValueChanged];
    self.navigationItem.titleView = segmentedControl;
}
@end
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook，然后进入第 6 章对应的文件夹。

## 配方：检测文本模式

配方 6-9 介绍了限制用户只能输入合法字符的方法。在此基础上，只需一小步就能将用户输入与各种合法模式进行匹配。以浮点数为例。它可以描述为：一个可选的符号，后跟一个整数部分，再跟一个可选的小数点，然后是小数部分。或者，也许整数部分应该是可选的，而符号是必需的。

遗憾的是，描述事物的标准方式有很多，而且当你从简单的数字扩展到电话号码、电子邮件地址和 URL 时，这些方式会呈指数级增长。Apple 已经通过其内置的数据检测器类为你处理了其中许多情况，但知道如何自己编写往往很有帮助。

### 自己编写表达式

一些标准组织已经发布了关于合法值究竟由什么构成的说明。有进取心的开发者已将其中许多说明转换为相当通用的正则表达式。请看下面这个浮点数的正则表达式定义：

```regex
^[+-]?[0-9]*\.?[0-9]*$
```

它不是一个完美的定义，但对许多用途来说已经相当不错了——而且还很灵活。它能接受相当大范围的浮点数，开头可以有可选的符号。诚然，按现在的写法，它不会接受 –.75，但也不会接受 ~，我认为这是一个合理的折中，因为 –0.75 对用户来说并不难猜。或者，你可以使用一组正则表达式检查，并接受该组中出现的任何正向结果——例如，加入那些不需要整数部分、但必须以小数点开头后跟一位或多位数字的浮点数：

```regex
^[+-]?[0-9]+$
```

NSPredicate 实例可以将 NSString 文本与正则表达式进行比较，从而检测用户何时输入了有效的浮点数。下面是一个例子：

```objective-c
NSPredicate *fpPredicate = [NSPredicate predicateWithFormat:
@"SELF MATCHES ^[+-]?[0-9]+(\\.[0-9]+)?[0-9]*$"];
BOOL match = [fpPredicate evaluateWithObject:string];
```

如前所述，检测电话号码、电子邮件地址以及其他更复杂的输入类型要困难一些。下面是对电话号码问题的一次朴素尝试，使用美国号码，以正则表达式的形式给出：

```regex
^[+]?([2-9][0-9]{2})[\\-. ]?([2-9][0-9]{2})[\\-. ]?([0-9]{4})[ ]?$
```

这个正则表达式提供了可选的括号，不过没有办法检查它们是否配对；然而，你可以通过一些简单的额外 Objective-C 编码来实现这一点。这个正则表达式确保区号和电话号码前缀都不以 0 或 1 开头，并且允许用户在数字之间输入可选的分隔符（空格、短横线或句点）。换句话说，仅用一条描述，它算是电话号码的一个相当不错但并不出彩的定义。

配方 6-10 使用这个正则表达式来判断用户何时输入了电话号码。一旦收到正向匹配，它就会更新导航栏的标题以表示成功。本配方演示了如何执行实时过滤和模式匹配来检测特定模式，并提供一种对正向结果采取动作的方式。

### 枚举正则表达式

NSRegularExpression 类提供了一种基于 block 的枚举方式来查找字符串中的匹配项。使用这种方式可以对给定的范围应用更新。当你处理富文本时，你可以只针对与正则表达式匹配的元素应用颜色或字体提示。这类似于文本视图的拼写检查器，它会添加下划线来突出显示拼写错误的单词。

要自己实现，先创建一个正则表达式。在字符串（通常是某种文本视图中的字符串）上对其进行枚举，并使用每个范围来创建某种视觉更新。有了富文本字符串，为文本视图内容添加视觉反馈比以往任何时候都更容易：

```objective-c
// Check for matches
NSRegularExpression *regex = [NSRegularExpression
regularExpressionWithPattern:@"REGEXHERE"
options:NSRegularExpressionCaseInsensitive error:nil];

// Enumerate over a string
[regex enumerateMatchesInString:text options:0 range:fullRange
usingBlock: ^(NSTextCheckingResult *match,
NSMatchingFlags flags, BOOL *stop){
NSRange range = match.range;
// Perform some action on the range
}];
```

### 数据检测器

NSDataDetector 类是 NSRegularExpression 的子类。数据检测器允许你搜索定义明确的数据类型，包括日期、地址、URL 链接、电话号码和交通信息，使用的是 Apple 经过充分测试的算法，而不必自己尝试创建正则表达式。更棒的是，它们还支持本地化！

采用前面展示的枚举正则表达式的相同方法。这段代码片段搜索链接（URL）和电话号码：

```objective-c
NSError *error = NULL;
NSDataDetector *detector = [NSDataDetector dataDetectorWithTypes:
NSTextCheckingTypeLink|NSTextCheckingTypePhoneNumber
error:error];

// Enumerate over a string
[detector enumerateMatchesInString:text options:0 range:fullRange
usingBlock:^(NSTextCheckingResult *match,
NSMatchingFlags flags, BOOL *stop){
NSRange range = match.range;
// Perform some action on the range
}];
```

这些检查围绕 NSTextCheckingResult 类构建。这个类描述了与数据检测器内容发现相匹配的项。iOS 支持的数据检测器种类会随着时间推移而增加。目前，它们仅限于日期（NSTextCheckingTypeDate）、地址（NSTextCheckingTypeAddress）、链接（NSTextCheckingTypeLink）、电话号码（NSTextCheckingTypePhoneNumber）以及航班信息之类的交通信息（NSTextCheckingTypeTransitInformation）。希望这个列表能扩展到包括常见的股票代码、UPS/FedEx 运单号以及其他易于识别的模式。

### 使用内置类型检测器

UITextView 和 UIWebView 提供了内置的数据类型检测器，包括电话号码、HTTP 链接等。设置 dataDetectorTypes 属性，可以让视图自动将模式匹配转换为嵌入到视图文本中的可点击 URL。合法类型包括地址、日历事件、链接和电话号码。使用 UIDataDetectorTypeAll 可匹配所有支持的类型，或使用 UIDataDetectorTypeNone 禁用模式匹配。




## 实用网站

在处理正则表达式时，你可能需要参考一些便捷的网站来辅助你的工作：

-   [正则表达式库](http://regexlib.com) 网站索引了来自世界各地贡献者的成千上万条正则表达式。
-   前往 [Regex Pal](http://regexpal.com) 使用交互式 JavaScript 工具测试你的正则表达式。
-   使用 [txt2re 生成器](http://txt2re.com) 构建代码，从你提供的源字符串中提取元素。它支持 C 语言以及多种其他语言目标的输出。

### 注

在 iOS 7 的 Text Kit 中，使用配方 6-9 和 6-10 中提到的 `UITextField` 委托的一种替代方法是子类化 `NSTextStorage` 并重写 `processEditing` 方法。

### 配方 6-10 使用谓词和正则表达式检测文本模式

```objc
@implementation TestBedViewController
{
    UITextField *textField;
    UISegmentedControl *segmentedControl;
}

- (void)updateStatus:(NSString *)string
{
    // This is a predicate matching U.S. telephone numbers
    NSPredicate *telePredicate = [NSPredicate predicateWithFormat:
        @"SELF MATCHES "
        "*\\\\?(\\\?[0-9][0-9][0-9])\\\?[.-]\\\\?[2-9][0-9]\\\\?[2-9]\\\\?\\"
        "[-."];
    BOOL match = [telePredicate evaluateWithObject:string];
    self.title = match ? @"Phone Number" : nil;
}

- (BOOL)textField:(UITextField *)aTextField
shouldChangeCharactersInRange:(NSRange)range
replacementString:(NSString *)string
{
    NSString *newString = [textField.text
        stringByReplacingCharactersInRange:range withString:string];

    if ([string.length])
    {
        [self updateStatus:newString];
        return YES;
    }

    NSMutableCharacterSet *cs = [NSMutableCharacterSet
        characterSetWithCharactersInString:@""];
    [cs formUnionWithCharacterSet:
        [NSCharacterSet decimalDigitCharacterSet]];
    [cs addCharactersInString:@"[].- "];

    // Legal characters check
    NSString *filtered = [[string componentsSeparatedByCharactersInSet:
        cs invertedSet] componentsJoinedByString:@""];
    BOOL basicTest = [string isEqualToString:filtered];

    // Test for phone number
    [self updateStatus:basicTest ? newString : textField.text];

    return basicTest;
}
```

```objc
- (void)loadView
{
    self.view = [[UIView alloc] init];

    textField = [[UITextField alloc] initWithFrame:
        CGRectMake(0.0f, 0.0f, 300.0f, 30.0f)];
    textField.placeholder = @"Enter Phone Number";
    [self.view addSubview:textField];

    PREF CONSTRAINTS(textField);
    CONSTRAIN(self.view, textField, @^V:|-30-[textField(^)]);
    CONSTRAIN(self.view, textField, @^H:|-[textField(->0)-|]^);

    textField.delegate = self;
    textField.returnKeyType = UIReturnKeyDone;
    textField.clearButtonMode = UITextFieldViewModeAlways;
    textField.borderStyle = UITextBorderStyleRoundedRect;
    textField.autocorrectionType = UITextAutocorrectionTypeNo;
}

@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 6 章的文件夹。

## 配方：在 UITextView 中检测拼写错误

UITextChecker 类提供了一种自动扫描文本拼写错误的方式。要使用此类，你首先必须设置目标语言——例如，英语使用 en，美式英语使用 en_US，加拿大法语使用 fr_CA。语言代码使用 ISO 639-1 和可选的 ISO 3166-1 区域的组合。因此，虽然你可以选择使用通用英语词典 (en)，但也可以区分美国 (en_US)、澳大利亚 (en_AU) 和英国 (en_GB) 的使用情况。查询 UITextChecker 以获取可用语言数组，供你选择。

UITextChecker 类还允许你学习新单词 (learnWord:) 和遗忘单词 (unlearnWord:)，以根据用户的需求定制内置词典。学习的单词适用于所有语言；因此，当你添加一个人的名字时，该名字将通用可用。Checker 对象也可以使用实例方法设置要忽略的单词。

配方 6-11 演示了如何通过迭代选择每个拼写错误的单词将拼写检查器集成到你的应用程序中。为此，你需要控制文本视图的范围选择。要在 UITextView 中选择文本，它必须已经是第一响应者。检查响应者状态，并在必要时更新视图：

```objc
if (![textView isFirstResponder]) {
    [textView becomeFirstResponder];
}
```

然后计算你想要选择的范围，确保考虑内容长度，并设置文本视图的 selectedRange 属性：

```objc
textView.selectedRange = NSMakeRange(offset, length);
```

由于文本视图必须可编辑并且是第一响应者，因此在你执行任何范围选择时，键盘会出现在屏幕上。由于用户可以编辑屏幕上的任何内容，请添加代码以处理用户编辑可能会干扰应用程序的情况。

### 配方 6-11 搜索拼写错误

```objc
@implementation TestBedViewController

- (void)nextMisspelling:(id)sender
{
    if (![textView isFirstResponder])
    {
        [textView becomeFirstResponder];
    }
    NSRange entireRange = NSMakeRange(0, textView.text.length);

    // Scan for a new word from the current offset
    NSRange range = [textChecker
        rangeOfMisspelledWordInString:textView.text
        range:entireRange
        startingAt:textOffset
        wrap:YES language:@"en"];

    // Skip forward each time a new misspelling is found / select the word
    if (range.location != NSNotFound)
    {
        textOffset = range.location + range.length;
        textView.selectedRange = range;
    }
    else
        textOffset = 0;
}

@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 6 章的文件夹。

### 拼写检查器协议

使用 UITextChecker，你可以为 NSString 添加一个方便的小协议，用于检查任何字符串的拼写正确性（参见列表 6-1）。

### 列表 6-1 拼写检查器协议

```objc
@implementation NSString (SpellCheck)
- (BOOL)isSpelledCorrectly
{
    UITextChecker *checker = [[UITextChecker alloc] init];
    NSRange checkerRange = NSMakeRange(0, self.length);
    NSString *language = [[NSLocale currentLocale]
        objectForKey:NSLocaleLanguageCode];
    NSRange range = [checker rangeOfMisspelledWordInString:self
        range:checkerRange startingAt:0 wrap:NO language:language];
    return (range.location != NSNotFound);
}
@end
```

## 搜索文本字符串

将配方 6-11 改编用于文本搜索只需很少的工作。要实现搜索，请在导航栏中添加一个文本字段，并将栏按钮更改为“查找”。使用 NSString 的 rangeOfString:options:range: 方法来定位所需的字符串。小心：你要搜索的字符串不能为 nil。找到目标文本的范围后（并假设位置不是 NSNotFound），你可以通过调用 scrollRangeToVisible: 将文本视图滚动到正确的位置。传递字符串方法返回的范围。

### 注

NSNotFound 是一个常量，用于指示范围未成功定位。搜索后检查位置字段，以确保已设置有效值。

## 总结

本章介绍了许多在 iOS 应用程序中创造性使用文本的方法。在本章中，你阅读了关于控制键盘和调整视图大小以容纳文本输入的内容。你发现了如何创建自定义输入视图以及如何过滤文本并测试其有效输入。在你离开本章之前，以下是一些值得铭记的最后几点思考：

-   不要假设你的用户会或不会使用蓝牙键盘。使用硬件和软件文本输入来测试你的应用程序。

-   尽管附件视图提供了为文本输入任务添加额外功能的好方法，但不要过度使用附件。iPhone 和 iPod touch 上的键盘已经占据了屏幕的很大一部分。添加附件视图会进一步缩小用户空间。在可能的情况下，让你的附件设计保持简朴和极简。

-   永远不要假设用户会摇动以撤销（shake-to-undo），这是一个价值存疑的功能。直接在应用程序的 GUI 中提供撤销/重做支持，让用户能够立即识别要做什么，而不是回想苹果添加了那个晦涩的功能并且它可供使用。摇动以撤销应始终补充其他撤销/重做支持，而不是取代它。撤销/重做按钮是附件视图的最佳场景。

-   即使你可能无法构建一个完美的正则表达式来测试用户输入，也不要忽视足以覆盖大多数情况的正则表达式。并且不要忘记，你可以始终使用多个正则表达式依次测试针对同一问题的不同方法。

-   查看 Text Kit 提供的新功能。Text Kit 比 Core Text 更容易上手，并为文本渲染和文本输入带来了大量的功能性和灵活性。




# 使用视图控制器

视图控制器为许多 iOS 应用程序简化了视图管理。每个视图控制器都拥有一个视图层级结构，用于呈现统一界面的一个完整元素。视图控制器使你能够构建集中处理许多任务的应用程序，包括方向变化以及响应用户操作。本章将介绍如何使用基于视图控制器的类，以及如何将它们应用于 iPhone/iPod 和 iPad 设计场景中的实际情况。

## 视图控制器

顾名思义，视图控制器提供了 iOS 的 Model-View-Controller 设计模式中的*控制器*组件。每个视图控制器管理一组视图，这些视图构成应用程序中的单个用户界面组件。视图控制器协调视图加载和外观，并参与响应用户交互。

视图控制器还与设备和底层操作系统协调一致。例如，当用户旋转设备时，视图控制器可能会更新其视图的布局。当操作系统遇到低内存情况时，控制器会响应内存警告。

简而言之，视图控制器提供集中管理。它们与来自视图、模型、iOS 和设备本身的一系列相互正交的开发需求进行协调。

视图控制器还集中了呈现隐喻。将视图控制器分层放入容器中的能力，将该范式扩展到令人兴奋的自定义设计。系统提供的父/子视图控制器最常见的样式包括：导航控制器，允许用户将注意力从一个视图转移到另一个视图；页视图控制器，呈现虚拟书籍；标签控制器，提供对多个子控制器的按钮式访问；以及分屏视图控制器，提供主列表/详细信息呈现。

视图控制器不是视图。它们是没有视觉表示的类，只能通过它们管理的视图来体现。视图控制器帮助你的视图在更大的应用程序设计环境中运行。

iOS SDK 提供了许多视图控制器类。这些类从通用到专用各不相同。下面快速介绍一下你在构建 iOS 应用程序界面时会遇到的一部分视图控制器。

### UIViewController 类

UIViewController 是视图控制器的父类，也是你用来管理主要视图的类。它是视图控制器中的主力。你可能会花大量时间定制这个类的子类。基本的 UIViewController 类管理每个主要视图从开始到结束的整个生命周期，并考虑视图在此过程中必须响应的变化。

UIViewController 实例负责配置视图的外观以及它显示哪些子视图。它们通常依赖从 NIB 或 storyboard 文件加载信息。实例方法可让你手动在代码中创建视图布局（loadView），或在视图完成加载后添加行为（viewDidLoad）。

响应视图的显示或消失是视图控制器处理的另一项工作。这些都是作为更大应用程序一部分所面对的现实。viewWillAppear: 和 viewWillDisappear: 等方法可让你完成与视图管理相关的任何收尾工作。你可能会在预期将被呈现之前预加载数据，或者在视图不再显示于屏幕上时进行清理。

这里提到的每项任务都指定了视图如何融入一个更大的应用程序。UIViewController 在视图与这些外部需求之间进行调解，允许视图改变自身以满足这些需求。

### 导航控制器

顾名思义，导航控制器允许你在基于树的视图层级结构中上下钻取，这是 iOS 设备家族中较小设备的重要主要界面设计策略，也是平板电脑上的辅助策略。导航控制器会创建半透明的导航栏，出现在许多标准 iOS 应用程序的顶部。

导航控制器可让你将新视图推入一个存储的堆栈中，并自动生成显示调用视图控制器标题的“返回”按钮。所有导航控制器都使用一个“根”视图控制器来建立其导航树的顶部，让这些“返回”按钮将你带回主要视图。在平板电脑上，你可以使用基于导航控制器的界面来处理基于栏按钮的菜单项、呈现浮出层，或与 UISplitViewController 实例集成，以获得主/详细信息呈现体验。

将职责交给导航控制器，可让你专注于创建各个视图控制器屏幕的设计工作。除了告诉导航控制器接下来要移动到哪个视图之外，你不必担心具体的导航细节。历史堆栈和导航按钮会为你处理。

### 标签栏控制器

UITabBarController 类可让你控制应用程序中的并行呈现。这些就像电台上的频道。标签栏帮助用户选择要“收听”的视图控制器，而不存在特定的导航层级。每个并行世界独立运行，并且每个都可以拥有自己的导航层级。你构建驻留在每个标签中的视图控制器或导航控制器，而 Cocoa Touch 会处理多视图细节。

例如，当标签栏实例一次提供的视图控制器选项超过某个数量时（iPhone 系列设备上为五个，平板电脑上更多），用户可以通过“更多”>“编辑”屏幕进行自定义。“更多”>“编辑”屏幕可让用户将它们最喜欢的控制器拖到屏幕底部的按钮标签栏中。无需额外编程。你可以免费获得可编辑的标签。你所要做的就是通过 customizableViewControllers 属性请求它们。

### 分屏视图控制器

UISplitViewController 类专为平板电脑应用程序设计，提供了一种封装持久数据集（通常是表格）并将该数据与详细信息呈现关联起来的方法。你可以在 iPad 的“邮件”应用程序中看到分屏视图的实际效果。在横屏方向下使用时，消息列表出现在左侧；单条消息内容出现在右侧。右侧的详细信息视图（“邮件”中的消息内容）从属于左侧的主视图（“邮件”的消息列表）。轻点一条消息会用其内容更新右侧视图。

在竖屏方向下，主视图通常会被隐藏。它通过浮出层访问，可通过轻点分屏视图顶部栏的左侧按钮或滑动手势（在 iOS 5.1 及更高版本中）来打开。

### 页视图控制器

与导航控制器、标签视图控制器和分屏视图控制器一样，页视图控制器也是其他视图控制器的容器。它们使用类似书籍翻页的呈现方式或滚动样式来管理内容页面。使用翻页样式时，你需要设置书籍的“书脊”，通常位于视图的左侧或顶部。通过添加各个内容视图控制器来构建你的“书籍”。每个“页面”都会通过翻页或平移过渡到下一页。

### 浮出层控制器

浮出层控制器是平板电脑特有的，它们创建临时视图，覆盖在其他现有界面内容之上。这些控制器呈现信息，而不会像模态视图通常那样接管整个屏幕。浮出层通常通过轻点界面中的栏按钮项来调用（尽管也可以使用其他交互技术创建），并且可以通过与其呈现的内容交互或轻点其主要视图之外的区域来关闭。

浮出层由视图控制器实例填充。在呈现浮出层之前，构建视图控制器并将其指定为浮出层的 contentViewController 属性。这样，浮出层就可以呈现任何可以设计到标准视图控制器中的材料，从而提供出色的编程灵活性。

### 注意

从 iOS 5 开始，你可以子类化 UINavigationBar，并将自定义呈现方式纳入应用程序的导航界面。使用 initWithNavigationBarClass: toolbarClass: 初始化方法。

### 使用导航控制器和分屏视图进行开发

UINavigationController 类提供了在屏幕空间有限的设备上管理界面的最重要方式之一。它为用户提供了一种在界面呈现层级中上下导航的方式，从而创建一个远大于设备的虚拟 GUI。导航控制器将其 GUI 折叠成一个整洁的基于树的方案：用户使用按钮和选项在该方案中移动，从而浏览整个树。你可以在“通讯录”应用程序和“设置”中看到导航控制器，其中选择会进入新屏幕，而“返回”按钮会移动到上一个屏幕。

如图 7-1（左）所示，几个标准 GUI 元素显示了应用程序中导航控制器的使用。这些元素包括出现在每个屏幕顶部的大型导航栏、当用户深入层级时出现在左上角的后向按钮，以及出现在右上角、提供编辑等其他应用程序功能的选项按钮。许多导航控制器应用程序都围绕滚动列表构建，其中列表中的元素会进入新屏幕，这由每个表格单元格右侧的披露指示器（灰色 V 形箭头）和详细信息披露按钮（圆圈中的 i）指示。

iPad 具有较大的屏幕尺寸，不需要 iPhone 系列设备上导航控制器所利用的那种节省空间的快捷方式。平板电脑应用程序可以直接使用导航控制器，但图 7-1（右）中所示的 UISplitViewController 提供了一种更适合更宽敞设备的呈现方式。

请注意图 7-1 左侧的 iPhone 实现与右侧的 iPad 实现之间的区别。iPad 的分屏视图控制器不包含 V 形箭头。轻点项目时，其数据会使用较大的右侧详细信息区域显示在同一屏幕上。




iPhone 没有这样的空间，因此使用尖括号来指示新的视图将被推入屏幕。每种方式在其呈现中都考虑了设备特定的设计。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_294_0.png)

图 7-1 iPhone 的导航控制器（左）使用灰色尖括号来指示当选中其父项时，详细视图将被推入屏幕。在 iPad（右）上，分屏视图控制器使用整个屏幕，将导航元素与详细内容展示分离开来。

iPhone 系列和 iPad 的收件箱视图都使用类似的导航控制器元素。这些元素包括返回按钮（< iCloud）、选项按钮（Edit）以及标题栏中的描述（当前文件夹，Core iOS）。每个元素都是使用导航控制器 API 创建的，用于呈现电子邮件账户和邮箱的层级结构。

差异在于导航树的底部，即构成数据结构叶子的单个消息层级。iPhone 系列的标准使用尖括号来指示叶子。选中时，这些叶子视图控制器会被推入导航栈。它们与其他视图控制器一起，追踪用户在界面中的进度。iPad 不会推入其叶子。它在单独的视图中呈现它们，并省略了尖括号，否则尖括号会指示用户已到达层级遍历的尽头。

iPhone 风格的导航控制器在 iPad 上也扮演着角色。当 iPad 应用使用标准（iPhone 风格）的导航控制器时，通常是在更窄的上下文中，例如瞬时的弹出框呈现，其中控制器在一个生命周期有限的小视图中呈现在屏幕上。否则，建议 iPad 应用使用占据整个屏幕的分屏视图方式。

## 使用导航控制器和栈

每个导航控制器都拥有一个根视图控制器。该控制器构成其栈的基础。当用户在模型的树中导航并做出选择时，你可以以编程方式将其他控制器推入栈。尽管树本身可能是多维的，但用户的路径（本质上是他的历史）始终是一条直线，代表迄今已做出的选择。转向新的选择会延伸导航面包屑路径，并且每次将新的视图控制器推入栈时都会自动构建一个返回按钮。

用户可以轻点返回按钮将控制器弹出栈。每个按钮的名称是最近视图控制器的标题。当你通过先前视图控制器的栈返回时，每个返回按钮都指示可以返回到的视图控制器。用户可以一直弹出返回，直到到达根。然后他们无法再进一步。根是树的基础，你不能弹出超过该根。

即使你计划只使用一个视图控制器，这种基于栈的设计依然存在。例如，你可能想利用 UINavigationController 的内置导航栏来构建一个使用双按钮菜单的简单工具。这会忽略栈的任何导航优势。你仍然需要通过 initWithRootViewController: 将该控制器设置为根。

### 推入和弹出视图控制器

通过使用 pushViewController:animated: 推入新的控制器，将新项目添加到导航栈。每个视图控制器都提供一个 navigationController 属性。该属性指向此控制器所参与的导航控制器。如果控制器未被推入导航栈，则该属性为 nil。

使用 navigationController 属性将新的视图控制器推入导航栈，并在导航控制器上调用 push 方法。推入时，新的控制器从右侧滑入屏幕（假设你将 animated 设置为 YES）。一个指向左侧的返回按钮出现，引导你在栈中后退一步。返回按钮使用一个尖括号以及导航栈中前一个视图控制器的标题。通过设置 backIndicatorImage 属性，可以用自定义图像替换尖括号。在覆盖 Apple 标准元素时始终要谨慎。务必保持 Apple 人机界面指南（HIG）的精神。

你可能出于多种原因推入新的视图。通常，这些涉及导航到特殊视图，例如详细视图，或深入文件结构或偏好设置层级。你可以在用户轻点按钮、表格项或展开附件后，将控制器推入导航控制器栈。

几乎没有理由去子类化 UINavigationController。在 UIViewController 子类中执行推入请求和导航栏定制（例如设置栏的标题或按钮）。定制会从子控制器向上传递给导航控制器。

在大多数情况下，你不会直接访问导航控制器。此规则的例外包括管理导航栏的按钮、更改栏的外观，以及使用自定义导航栏类进行初始化。你可以通过直接访问 navigationBar 属性来更改栏样式或其着色颜色，如下所示：

```
self.navigationController.navigationBar.barStyle =
UIBarStyleBlack;
```

请注意，在 iOS 7 中，Apple 添加了 barTintColor 来为栏背景着色，而不是使用 tintColor。tintColor 属性被重新用于为栏按钮项着色。

### 栏按钮

要添加新按钮，你需要修改你的 navigationItem，它提供了一个表示类，用于描述导航栏上显示的内容，包括其左右栏按钮项和标题视图。以下是如何将按钮分配给栏：

```
self.navigationItem.rightBarButtonItem = [[UIBarButtonItem alloc]
initWithTitle:@"Action" style:UIBarButtonItemStylePlain target:self
action:@selector(performAction:)];
```

要移除按钮，将该 item 赋值为 nil。栏按钮项不是视图。它们是包含标题、样式和回调信息的类，导航项和工具栏使用这些信息在界面中构建实际按钮。iOS 不会为你提供对由栏按钮项及其导航项构建的按钮视图的访问。

从 iOS 5 开始，你可以在左右两侧添加多个栏按钮项。为导航项的 rightBarButtonItems（注意 s）或 leftBarButtonItems 属性分配一个数组：

```
self.navigationItem.rightBarButtonItems = barButtonArray;
```

### 边到边布局

iOS 7 的设计焦点是你的应用内容——更具体地说，是你的用户内容。边框和阴影已被移除，导航栏和其他 UI 元素中添加了透明度。这一变化显著影响你的视图布局，尤其是当你使用导航栏时。

从 iOS 7 开始，所有视图控制器都使用全屏布局。UIViewController 上的 wantsFullScreenLayout 属性已被弃用，将其设置为 NO 很可能导致非常意外的布局。使用全屏布局时，视图控制器会将其视图调整为填满整个屏幕，完全穿过半透明的系统状态栏下方。此外，默认情况下，iOS 7 中的所有栏现在都是半透明的，以进一步显示底层内容。

内容在栏下方流动会以在先前版本中陌生的方式移动你的内容。你必须在布局中主动包含状态栏和你自己的栏下方的区域。

为了对放置提供更多控制，`UIViewController` 现在提供了许多新的布局属性。通过在子类中实现 `prefersStatusBarHidden` 并返回适当的布尔值，在视图控制器级别管理状态栏可见性。许多新属性允许根据当前显示的栏来定位或调整视图大小。

对于视图控制器，你现在可以通过设置 `edgesForExtendedLayout` 来指定视图的哪些边缘应延伸到半透明栏下方。默认情况下，此属性为 `UIRectEdgeAll`——这意味着你的所有边缘都将穿过半透明元素延伸，如图 7-2（左）所示。你也可以指定任何特定边缘或 `UIRectEdgeNone`，当内容视图边缘到达栏时停止，如图 7-2（右）所示。默认情况下，edgesForExtendedLayout 还包括不透明栏。将 `extendedLayoutIncludesOpaqueBars` 设置为 `NO` 可更改此行为。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_297_0.png)

图 7-2 在 iOS 7 中，`UIViewController` 上的 `edgesForExtendedLayout` 控制用于布局的视图边缘。`UIRectEdgeAll`（默认值）使边缘穿过半透明栏延伸（左）。`UIRectEdgeNone` 在栏的尽头处停止边缘（右）。

滚动视图也受到系统状态栏和开发者实现的栏（导航栏、工具栏和标签栏）的影响。默认情况下，`UIScrollView` 会自动调整其内容内嵌以处理这些栏元素。要关闭此行为并手动管理滚动视图内嵌，请将 `automaticallyAdjustsScrollViewInsets` 设置为 `NO`。

最后，为了帮助在你的视图内布局内容，iOS 7 提供了 `topLayoutGuide` 和 `bottomLayoutGuide` 属性。这些属性指示视图控制器视图中顶部和底部的栏边缘。所表示的位置取决于可见的栏。

- 对于 `topLayoutGuide`：
  - 状态栏可见但无导航栏——状态栏底部。
  - 导航栏可见——导航栏底部。
  - 无状态栏或导航栏可见——屏幕顶部。

- 对于 `bottomLayoutGuide`：
  - 工具栏或标签栏可见——工具栏或标签栏顶部。
  - 无工具栏或标签栏可见——屏幕底部。





使用这些属性可以创建相对约束，无论视图的位置或是否预知工具栏的可见性，都可以将子视图相对于工具栏边缘进行定位。在 Interface Builder（IB）或布局代码中，将这些属性与 Auto Layout 约束一起使用。在 Auto Layout 之外，请使用基于 frame 的定位指南。在指南的 `length` 属性中引用偏移值。

## 配方：导航项类

填充导航栏的对象是通过 `UINavigationItem` 类进行定位的，该类存储了关于这些对象的信息。导航项的属性包括左侧和右侧栏按钮项、栏上显示的标题、用于显示标题的视图，以及用于从当前视图返回的 Back 按钮。

该类允许你在导航栏的三个关键位置附加按钮、文本和其他 UI 对象：左侧、中间和右侧。通常，这意味着右侧是一个常规按钮，中间是一些文本（通常是 `UIViewController` 的标题），左侧是一个 Back 样式的按钮。但你并不局限于这种布局。你可以在左侧、中间（标题区域）和右侧这三个位置添加自定义控件。你可以构建带有搜索框（位于中间）的导航栏，或者分段控件、工具栏、图片等。此外，你还可以向左侧和右侧按钮数组中添加多个项目。这一切都很容易修改。

### 标题和 Back 按钮

中央标题区域尤其具有自定义性。你可以像这样为导航项分配一个标题：

```objc
self.navigationItem.title = @"My Title";
```

这相当于直接设置视图控制器的 `title` 属性。自定义实际标题最简单的方法是使用方法控制器的 `title` 属性，而不是导航项的属性：

```objc
self.title = @"Hello";
```

当分配了标题时，导航控制器会使用标题来建立 Back 按钮的“返回”文本。如果你在一个标题为“Hello”的控制器之上压入一个新控制器，Back 按钮将显示它链接到“Hello”。

你也可以用自定义视图（如控件）替代基于文本的标题。以下代码添加了一个自定义分段控件，但这可以是一个图片视图、步进器或任何其他内容：

```objc
self.navigationItem.titleView =
[[UISegmentedControl alloc] initWithItems:items];
```

### 宏

宏在构建栏按钮时简化了你的工作，因为创建任务非常重复。

以下宏创建一个基本的按钮项：

```objc
#define BARBUTTON(TITLE, SELECTOR) { [UIBarButtonItem alloc] \
 initWithTitle:TITLE style:UIBarButtonItemStylePlain \
 target:self action:SELECTOR}
```

你提供给它一个标题和要调用的选择器。每次调用此宏仅指定标题和选择器，从而收紧了代码的可读性：

```objc
self.navigationItem.rightBarButtonItem = BARBUTTON(@"Push", @selector(push:));
```

此版本的宏假设 target 是 "self"，这是相当常见的，尽管你可以轻松适应这一点。以下宏添加了一个你指定的 target：

```objc
#define BARBUTTON_TARGET(TITLE, TARGET, SELECTOR) \
 [ [UIBarButtonItem alloc] initWithTitle:TITLE \
 style:UIBarButtonItemStylePlain target:TARGET action:SELECTOR]
```

你使用的栏按钮词汇量因你的特定应用需求而异。创建针对 Apple 提供的系统项、从图片资源创建的图像项以及自定义视图项的宏很容易，这些自定义视图项可以嵌入控件和其他非栏按钮元素。

配方 7-1 将这些特性结合起来，演示了在钻取过程中控制器标题和导航项如何共同构建。它提供了一个超级简单的界面：你选择要压入导航栈的下一个项目的标题，然后将其压入。这允许你看到导航控制器栈如何使用默认行为进行增长。

### 配方 7-1 基本导航钻取

```objc
// Array of strings
- (NSArray *)fooBarArray
{
    return [@"Foo*Bar*Baz*Quux" componentsSeparatedByString:@"*"];
}

// Push a new controller onto the stack
- (void)push:(id)sender
{
    NSString *newTitle =
    [self fooBarArray][seg.selectedSegmentIndex];

    UIViewController *newController =
    [[TestBedViewController alloc] init];
    newController.edgesForExtendedLayout = UIRectEdgeNone;
    newController.title = newTitle;

    [self.navigationController
        pushViewController:newController animated:YES];
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    // Establish a button to push new controllers
    self.navigationItem.rightBarButtonItem =
    BARBUTTON(@"Push", @selector(push:));

    // Create a segmented control to pick the next title
    seg = [[UISegmentedControl alloc] initWithItems:
        [self fooBarArray]];
    seg.selectedSegmentIndex = 0;
    [self.view addSubview:seg];
    PREPCONSTRAINTS(seg);

    UILabel *label =
    [self labelWithTitle:@"Select Title for Pushed Controller"];
    [self.view addSubview:label];
    PREPCONSTRAINTS(label);

    id topLayoutGuide = self.topLayoutGuide;
    CONSTRAINT(self.view, label, @"H:-[label(>0)]-|");
    CONSTRAINT(self.view, seg, @"H:-[seg(>0)]-|");
    CONSTRAIN_VIEWS(self.view,
        @"V:[topLayoutGuide]-[label]-[seg]*",
        NSDictionaryOfVariableBindings(seg, label, topLayoutGuide));
}
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将你的浏览器指向 [https://github.com/erica/iOS-7-Cookbook](https://github.com/erica/iOS-7-Cookbook) 并前往第 7 章的文件夹。

## 配方：模态展示

使用常规导航控制器时，你沿着视图推进，偶尔停下来弹出到之前的视图。这种方法假设你正在钻取一个与树状视图结构匹配的数据集。模态展示提供了展示视图控制器的另一种方式。

当你向视图控制器发送 `presentViewController:animated:completion:` 消息后，指定的视图控制器将出现在屏幕上，并控制界面直到它通过 `dismissViewControllerAnimated:completion:` 被解除。这允许你向应用程序添加特殊目的的对话框，而不仅仅是警报视图。

通常，模态控制器提示用户选择数据，例如来自“通讯录”的联系人或来自“照片”的照片，或执行短时效任务，如发送电子邮件或设置偏好。在任何执行限时任务且位于活动视图控制器正常范围之外的环境中使用模态控制器。

模态展示可以使用四种转换样式：

- 滑动——此转换样式将新视图滑动到旧视图上方。
- 翻转——此转换样式将视图翻转到展示的“背面”。
- 淡入淡出——此转换样式将新视图溶解到可见性中。
- 卷曲——此转换样式使主要视图卷曲到一旁，以显示其下方的新视图。

在所展示的视图控制器的 `modalTransitionStyle` 属性中设置这些样式。标准的 `UIModalTransitionStyleCoverVertical` 将模态视图向上并覆盖当前的视图控制器。当解除时，它向下滑回。

`UIModalTransitionStyleFlipHorizontal` 执行从右到左的背面到正面翻转。看起来像是你正在揭示当前展示视图的背面。当解除时，它从左向右翻回。

`UIModalTransitionStyleCrossDissolve` 将新视图淡入到前一个视图上方。在解除时，它淡回到原始视图。

使用 `UIModalTransitionStylePartialCurl` 卷曲内容（以地图应用的方式），以揭示主视图控制器“下方”的模态设置视图。

在 iPhone 和 iPod touch 上，模态控制器总是完全接管屏幕。iPad 提供了更细微的展示。iPad 提供了由 `modalPresentationStyle` 属性设置的五种展示样式：

- 全屏——全屏展示（`UIModalPresentationFullScreen`）在 iPhone 上是默认的，其中新的模态视图完全覆盖屏幕和任何现有内容。这是卷曲唯一合法的展示样式；任何其他展示样式都会引发运行时异常，导致应用程序崩溃。
- 页签——在页签样式（`UIModalPresentationPageSheet`）中，覆盖范围默认采用纵向宽高比，因此模态视图控制器在纵向模式下完全覆盖屏幕，在横向模式下部分覆盖屏幕，就像一张纵向对齐的纸被添加到显示器上一样。




- 表单样式（Form sheet）——表单样式（UIModalPresentationFormSheet）的显示会覆盖屏幕中央的一小块区域，让你能够将焦点转移到模态元素上，同时最大限度地保留主应用视图的可见性。

- 当前上下文（Current context）——这是视图的父视图控制器的呈现样式（UIModalPresentationCurrentContext）。

- 自定义（Custom）——这种自定义呈现样式（UIModalPresentationCustom）由自定义转场 API（Custom Transitions API）管理，是在 iOS 7 中新增的。

这些样式最好在横屏模式下体验，以便在视觉上区分 page-sheet 呈现样式与全屏呈现样式。

> 注意
>
> iOS 7 引入了一种在视图控制器之间创建自定义转场的模型，用于增强系统提供的转场。自定义转场在创建富有创意的转场方面提供了几乎无限的灵活性，这些转场几乎可以用于当前视图控制器发生转场的任何地方，包括模态呈现和导航控制器堆栈更改。

## 呈现自定义模态信息视图

呈现模态控制器会偏离你的主导航路径，引入一个接管控制的新界面，直到用户明确将其关闭。你可以这样呈现模态控制器：

```
[self presentViewController:someControllerInstance animated:YES completion:nil];
```

被呈现的控制器也可以是任何类型的视图控制器子类。对于导航控制器而言，模态呈现可以拥有自己的导航层级结构，构建为一系列交互链。使用完成块（completion block）来完成视图控制器动画就位后你需要执行的任何任务。

始终提供一种“完成”（Done）选项，以便用户关闭该控制器。实现这一点最简单的方法是呈现一个导航控制器，并向其导航项添加一个带有操作的栏按钮：

```
- (IBAction)done:(id)sender
{
    [self dismissViewControllerAnimated:YES completion:nil];
}
```

Storyboard 简化了模态控制器元素的创建。拖入一个导航控制器实例及其配对的视图控制器，并向提供的导航栏添加一个“完成”按钮。将视图控制器的类设置为你的自定义模态类型，并将“完成”按钮连接到 done: 方法。在“属性检查器”（Attributes inspector）中为导航控制器命名，以便你可以使用该标识符加载它。

你可以将模态组件添加到主 storyboard 中，也可以在单独的文件中创建它们。方案 7-2 加载了一个自定义文件（Modal_DeviceType.storyboard），但你同样可以轻松地在 MainStoryboard_DeviceType 文件中添加这些元素。

方案 7-2 提供了创建模态元素的关键部分。呈现操作在应用的主视图控制器层级中执行。在这里，用户从分段控件中选择转场样式和呈现样式，但这些通常是由开发者事先选择并在代码或 IB 中设置的。本方案提供了一个工具箱，你可以在每个平台上进行测试，并使用每种方向来探索每个选项的外观。

### 注意

截至 iOS 7 的初始版本，方案 7-2 中呈现的全屏翻转转场存在一个被广泛报告的问题。导航栏内容在动画结束时突然落位。希望这个问题能在未来的 iOS 版本中得到解决。

### 配方 7-2 呈现和关闭模态控制器

```
// Presenting the controller
- (void)action:(id)sender
{
    // Load info controller from storyboard
    UIStoryboard *storyboard = [UIStoryboard storyboardWithName:
        (IS_IPAD ? @"Modal-iPad" : @"Modal-iPhone")
        bundle:[NSBundle mainBundle]];
    UINavigationController *navController =
        [storyboard instantiateViewControllerWithIdentifier:
        @"infoNavigationController"];

    // Select the transition style
    int styleSegment = [segmentedControl selectedSegmentIndex];
    int transitionStyles[4] = {
        UIModalTransitionStyleCoverVertical,
        UIModalTransitionStyleCrossDissolve,
        UIModalTransitionStyleFlipHorizontal,
        UIModalTransitionStylePartialCurl};
    navController.modalTransitionStyle =
        transitionStyles[styleSegment];

    // Select the presentation style for iPad only
    if (IS_IPAD)
    {
        int presentationSegment =
            [iPadStyleControl selectedSegmentIndex];
        int presentationStyles[3] = {
            UIModalPresentationFullScreen,
            UIModalPresentationPageSheet,
            UIModalPresentationFormSheet};

        if (navController.modalTransitionStyle ==
            UIModalTransitionStylePartialCurl)
        {
            // Partial curl with any non-full-screen presentation
            // raises an exception
            navController.modalPresentationStyle =
                UIModalPresentationFullScreen;
            [iPadStyleControl setSelectedSegmentIndex:0];
        }
        else
        {
            navController.modalPresentationStyle =
                presentationStyles[presentationSegment];
        }
    }

    [self.navigationController presentViewController:navController
        animated:YES completion:nil];
}
- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@
    segmentedControl =
        [[UISegmentedControl alloc] initWithItems:
        [@"Slide Fade Flip Curl"
        componentsSeparatedByString:@" "]];
    [segmentedControl setSelectedSegmentIndex:0];
    self.navigationItem.titleView = segmentedControl;

    if (IS_IPAD)
    {
        NSArray *presentationChoices =
            [NSArray arrayWithObjects:@"Full Screen",
            @"Page Sheet", @"Form Sheet", nil];
        iPadStyleControl =
            [[UISegmentedControl alloc] initWithItems:
            presentationChoices];
        [iPadStyleControl setSelectedSegmentIndex:0];
        [self.view addSubview:iPadStyleControl];
        PREPCONSTRAINTS(iPadStyleControl);
        CENTER_VIEW_H(self.view, iPadStyleControl);
        id topLayoutGuide = self.topLayoutGuide;
        CONSTRAINT_VIEWS(self.view,
            @V:[topLayoutGuide][iPadStyleControl],
            NSDictionaryVariableBindings(topLayoutGuide,
            iPadStyleControl));
    }
}
```

### 获取本配方的代码

要查找本方案的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 7 章的文件夹。

## 配方：构建分屏视图控制器

在 iPad 上，使用分屏视图控制器是呈现层级驱动导航的首选方式。这样的控制器通常由左侧的目录表和右侧的详情视图组成，尽管该类（以及 Apple 的指南）并不限于这种呈现样式。该类的中心概念是组织部分（master）和呈现部分（detail），在横屏方向上，这两部分可以同时出现在屏幕上，而在竖屏方向上，其组织部分可以选择性地转换为浮出层（popover）。（你可以通过在委托中实现 splitViewController:shouldHideViewController:inOrientation: 来覆盖此默认行为，让你的分屏视图在竖屏模式下显示两侧。）

图 7-3 展示了方案 7-3 构建的最基本的分屏视图控制器在横屏（左）和竖屏（右）方向下的样子。该控制器通过从根视图中的列表选择一个项目来设置详情视图的颜色。在横屏下，两个视图会同时显示。在竖屏方向下，用户必须点击详情视图左上角的按钮，才能以 popover 形式访问根视图，或者使用可选的滑动手势。在为这种方向编程时，请注意 popover 可能会干扰详情视图，因为它会呈现于该视图之上；请相应地进行设计。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_306_0.png)

图 7-3 在最简单的情况下，分屏视图控制器由一个组织窗格和一个详情视图窗格组成。你在本图中看到的组织窗格在竖屏方向下通常是隐藏的（右）。用户通过导航栏按钮访问的 popover 来查看它，或者通过滑动手势调用它。

方案 7-3 中的代码构建了三个独立的对象：master 和 detail 视图控制器，以及拥有前两者的分屏视图控制器。分屏视图控制器始终包含两个子控制器，索引 0 处为 master，索引 1 处为 detail。

你会希望将 master 和 detail 控制器添加到导航控制器外壳中，以提供一致的界面。对于 detail 控制器而言，这为竖屏方向下的栏按钮项提供了一个归宿。以下方法构建两个子视图控制器，将它们嵌入导航控制器，将它们添加到视图控制器数组中，并返回一个承载这些视图的新分屏视图控制器：

```
-(UISplitViewController *)splitViewController
{
    // Create the navigation-embedded root (master) view
    ColorTableViewController *rootVC =
        [[ColorTableViewController alloc] init];
    rootVC.title = @"Colors"; // make sure to set the title
    UINavigationController *rootNav =
        [[UINavigationController alloc]
        initWithRootViewController:rootVC];

    // Create the navigation-run detail view
    DetailViewController *detailVC =
        [DetailViewController controller];
    UINavigationController *detailNav =

```




[[UINavigationController alloc]
initWithRootViewController:detailVC];

// Add both to the split view controller
UISplitViewController *svc = [[UISplitViewController alloc] init];
svc.viewControllers = @[rootNav, detailNav];
svc.delegate = detailVC;

return svc;
}

主视图控制器通常是某种表格视图控制器，配方 7-3 中的那个就是。这里你看到的几乎就是表格能有的最简形式。它是一个颜色项目列表（具体来说，是 UIColor 方法名），每个项目都有一个单元格标题，其色调与对应颜色相匹配。

当一个项目被选中时，控制器使用其内置的 splitViewController 属性向详情视图发送请求。该属性返回拥有根视图的分屏视图控制器。从那里，控制器可以检索分屏视图的委托，该委托已被分配给详情视图。通过将该委托强制转换为详情视图控制器的类，根视图可以更有意义地影响详情视图。在这个极其简单的示例中，所选单元格的文本色调会应用于详情视图的背景色。

> 注意
> 确保设置根视图控制器的 title 属性。它用于设置竖屏模式下详情视图中出现的按钮的文本。

配方 7.3 的 DetailViewController 类几乎是你能得到的最骨架化的实现。它提供了使用分屏视图控制器实现详情视图所需的最基本功能。这包括 will-hide/will-show 方法对，用于为详情视图添加和隐藏那个至关重要的栏按钮。

当分屏视图控制器在竖屏方向将主视图控制器转换为弹出框控制器时，它会将该新控制器传递给详情视图控制器。详情控制器的职责是保留并处理该弹出框，直到界面恢复横屏方向。在这个极简类定义中，一个强属性会在竖屏交互期间持有该弹出框。

### 配方 7-3 为分屏视图控制器构建详情视图和主视图

```
@interface DetailViewController : UIViewController
<UIPopoverControllerDelegate, UISplitViewControllerDelegate>
@property (nonatomic, strong)
UIPopoverController *popoverController;
@end
```

```
@implementation DetailViewController

+ (instancetype)controller
{
    DetailViewController *controller =
    [[DetailViewController alloc] init];
    controller.view.backgroundColor = [UIColor blackColor];
    return controller;
}

// Called upon going into portrait mode, hiding the normal table view
- (void)splitViewController:(UISplitViewController *)svc
    willHideViewController:(UIViewController *)aViewController
    withBarButtonItem:(UIBarButtonItem *)barButtonItem
    forPopoverController:(UIPopoverController *)aPopoverController
{
    barButtonItem.title = @"ViewController.title";
    self.navigationItem.leftBarButtonItem = barButtonItem;
    self.popoverController = aPopoverController;
}

// Called upon going into landscape mode
- (void)splitViewController:(UISplitViewController *)svc
    willShowViewController:(UIViewController *)aViewController
    invalidatingBarButtonItem:(UIBarButtonItem *)barButtonItem
{
    self.navigationItem.leftBarButtonItem = nil;
    self.popoverController = nil;
}

// Use this to avoid the popover hiding in portrait.
// When omitted, you get the default behavior.
/* - (BOOL)splitViewController:(UISplitViewController *)svc
    shouldHideViewController:(UIViewController *)vc
    inOrientation:(UIInterfaceOrientation)orientation
{
    return NO;
}
*/
@end
```

```
@interface ColorTableViewController : UITableViewController
@end
```

```
@implementation ColorTableViewController

+ (instancetype)controller
{
    ColorTableViewController *controller =
    [[ColorTableViewController alloc] init];
    controller.title = @"Colors";
    return controller;
}
```

```
- (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView
{
return 1;
}
```

```
- (NSArray *)selectors
{
return @[@"blackColor", @"redColor", @"greenColor", @"blueColor",
@"cyanColor", @"yellowColor", @"magentaColor", @"orangeColor",
@"purpleColor", @"brownColor"];
}
```

```
- (NSInteger)tableView:(UITableView *)tableView
numberOfRowsInSection:(NSInteger)section
{
return [self selectors].count;
}
```

```
- (UITableViewCell *)tableView:(UITableView *)tableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
UITableViewCell *cell =
[tableView dequeueReusableCellWithIdentifier:@"generic"];
if (cell == nil) {
    cell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault
                                  reuseIdentifier:@"generic"];
}
// Set title and color
NSString *item = [self selectors][indexPath.row];
cell.textLabel.text = item;
cell.textLabel.textColor =
[UIColor performSelector:NSSelectorFromString(item)
withObject:nil];
return cell;
}
```

```
- (void)tableView:(UITableView *)tableView
didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
// On selection, update the main view background color
UINavigationController *nav =
[self.splitViewController.viewControllers lastObject];
UITableViewController *controller = [nav topViewController];
UITableViewCell *cell = [tableView cellForRowAtIndexPath:indexPath];
controller.view.backgroundColor = cell.textLabel.textColor;
}
@end
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 7 章对应的文件夹。

## 配方：创建通用的分屏视图/导航应用

配方 7-4 修改了配方 7-3 的分屏视图控制器，以提供一个功能等效的应用，能够在 iPhone 和 iPad 平台上正确运行。完成这一点需要几个步骤，这些步骤会在配方 7-3 的代码库基础上进行添加。你不必从分屏视图控制器方案中移除功能，但必须在多个地方提供替代方案。

配方 7-4 使用一个宏来确定代码是在 iPad 风格还是 iPhone 风格的设备上运行。它利用 UIKit 用户界面惯用法，如下所示：

```
#define IS_IPAD (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPad)
```

当设备特征类似 iPad 而不是类似 iPhone（例如在 iPhone 或 iPod touch 上）时，该宏返回 YES。惯用法首次在 iOS 3.2 中引入，该版本将 iPad 作为新的硬件平台推出；惯用法允许你在代码中执行运行时检查，以提供与部署平台相匹配的界面选择。

在 iPhone 部署中，详情视图控制器代码与配方 7-3 保持相同，但要显示它，必须将其推入导航堆栈，而不是在分屏视图中并排显示。导航控制器被设置为应用程序窗口的主视图，而不是分屏视图。应用程序启动时的一个简单检查可让代码选择使用哪种方案：

```
- (UINavigationController *)navWithColorTableViewController
{
    ColorTableViewController *rootVC =
    [[ColorTableViewController alloc] init];
    rootVC.title = @"Colors";
    UINavigationController *nav = [[UINavigationController alloc]
    initWithRootViewController:rootVC];
    return nav;
}
```

```
- (BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    window = [[UIWindow alloc] initWithFrame:
              [[UIScreen mainScreen] bounds]];

    UIViewController *rootVC = nil;
    if (IS_IPAD)
        rootVC = [self splitViewController];
    else
        rootVC = [self navWithColorTableViewController];

    rootVC.edgesForExtendedLayout = UIRectEdgeNone;
    window.rootViewController = rootVC;
    [window makeKeyAndVisible];
    return YES;
}
```

其余部分体现在配方 7-4 的两个方法中，位于选色表格视图控制器内。两个关键检查决定是显示披露附件，还是如何响应表格点击：

-   在 iPad 上，不应在详情呈现的最后一级使用披露指示器。在 iPhone 上，它们表示选择后将推入一个新视图。检查部署平台可让代码选择是否在单元格中包含这些附件。

-   使用 iPhone 时，没有使用分屏视图的选项，因此代码必须将新的详情视图推入导航控制器堆栈。与 iPad 代码相比，后者只需访问现有详情视图并更新其背景色。

在实际部署中，这两个检查很可能会比这个简单配方中所示的细节更复杂。在抑制披露附件之前，你可能想向模型添加一个检查，以确定是否确实处于树形层级的最低级别。类似地，你可能需要在详情视图控制器中更新或替换呈现内容。

### 配方 7-4 为分屏视图替代方案添加通用支持

```
- (UITableViewCell *)tableView:(UITableView *)tableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    UITableViewCell *cell =
        [tableView dequeueReusableCellWithIdentifier:@"generic"];
    if (cell) cell = [[UITableViewCell alloc]
        initWithStyle:UITableViewCellStyleDefault
        reuseIdentifier:@"generic"];
}
```





## 配方：标签栏

在 iPhone 和 iPod touch 上，UITabBarController 类允许用户在多个视图控制器之间切换，并可以自定义屏幕底部的栏。音乐应用程序最能体现这一点。它提供了对各个不同视图的一键访问，以及一个 More 按钮，该按钮会引导用户选择并编辑底部栏。在 iPad 上，并不建议将标签栏作为主要的设计模式，不过 Apple 也支持在需要时使用它们，尤其是在分屏视图和弹出框中。

使用标签栏时，你不会像使用导航栏那样压入视图。相反，你需要组装一组控制器（它们可以各自是 UIViewControllers、UINavigationControllers 或任何其他类型的视图控制器），并通过设置栏的 viewControllers 属性将它们添加到标签栏中。Cocoa Touch 会替你完成其余的工作。将 allowsCustomizing 设置为 YES，即可启用最终用户对栏的重新排序。

配方 7-5 创建了 11 个 BrightnessController 类的简单视图控制器。这个类将背景设置为指定的灰度级别——在本例中，从 0% 到 100%，以 10% 为步长。图 7-4（左）显示了默认模式下的界面，其中显示了前四项和一个 More 按钮。

用户可以通过选择 More 选项然后轻点 Edit 来重新排序标签。这会打开图 7-4（右）所示的配置面板。这 11 个视图控制器提供了用户可以浏览并从中选择的选项。请注意，截至 iOS 7 发布时，图 7-4（右）中的导航栏尚未转换为标准的扁平化 UI 外观。

请注意，半透明的导航栏背景色调在整个界面中都是黑色。Apple 提供了 UIAppearance 协议，它允许你为某个给定类的所有实例自定义 UI 属性。配方 7-5 使用这一功能为其导航栏的背景块着色：

```
[[UINavigationBar appearance] setBarTintColor:[UIColor blackColor]];
```

**注意**
从 iOS 7 开始，tintColor 不再为栏（例如导航栏）的背景着色。要为背景着色，请使用 barTintColor 属性。

这个配方两次添加了它的 11 个控制器。第一次是将它们分配给用户可用的视图控制器列表：

```
tabBarController.viewControllers = controllers;
```

第二次是指定用户在交互式自定义底部标签栏时可以从整个列表中进行选择：

```
tabBarController.customizableViewControllers = controllers;
```

![](img/7fb1770b24e24978c260ab0c4aeba5d4_314_0.png)

图 7-4 标签栏控制器允许用户从屏幕底部的栏中挑选视图控制器（左），并从可用视图控制器列表自定义该栏（右）。

第二行是可选的；第一行是必需的。设置好视图控制器之后，你可以将全部或部分添加到可自定义列表中。如果你不这样做，你仍然可以通过轻点 More 按钮看到额外的视图控制器，但用户将无法按需将它们包含到主标签栏中。

在 More 屏幕上，标签栏的颜色会呈现为反色。根据 Apple 的说法，这是预期且正确的行为。Apple 没有更改这一点的计划。当你的 100% 黑色色块在该屏幕上显示为纯白色时，它确实提供了一种有趣的视图对比。此外，在 iOS 7 中，项目的图标和文本现在会使用应用程序继承的 tintColor 进行着色。

### 配方 7-5 创建标签栏视图控制器

```
#pragma mark - BrightnessController
@interface BrightnessController : UIViewController
@end

@implementation BrightnessController

{
    int brightness;
}
```

```
// Create a switch for the tab icon using standard Quartz
// and UIKit image calls
(UIImage*)buildSwitch:(int)aBrightness
{
    CGRect rect = CGRectMake(0.0f, 0.0f, 30.0f, 30.0f);
    UIGraphicsBeginImageContext(rect.size);
    UIBezierPath *path = [UIBezierPath
        bezierPathWithRoundedRect:rect cornerRadius:4.0f];
    [[UIColor blackColor] set];
    [[UIColor blackColor] colorWithAlphaComponent:(float)aBrightness / 10.0f] set];
    [path fill];
    UIImage *image = UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();
    return image;
}
```

```
// The view controller consists of a background color
// and a tab bar item icon
-(brightnessController *)initWithBrightness:(int)aBrightness
{
    self = [super init];
    brightness = aBrightness;
    self.title = [NSString stringWithFormat:@"%d%%",
        brightness * 10];
    self.tabBarItem =
    [[UITabBarItem alloc] initWithTitle:self.title
        image:[self buildSwitch:brightness] tag:0];
    self.view.autoresizesSubviews = YES;
    self.view.autoresizingMask =
    UIViewAutoresizingFlexibleWidth |
    UIViewAutoresizingFlexibleHeight;
    return self;
}
```

```
// Tint the background
-(void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor =
    [UIColor colorWithWhite:(brightness / 10.0f) alpha:1.0f];
}
```

```
+ (id)controllerWithBrightness:(int)brightness
{
    BrightnessController *controller =
    [[BrightnessController alloc]
    initWithBrightness:brightness];
    return controller;
}
@end

#pragma mark - Application Setup
@interface TestAppBedDelegate : NSObject
<UIApplicationDelegate, UITabBarControllerDelegate>
@property (nonatomic, strong) UIWindow *window;
@end

@implementation TestAppBedDelegate

{
    UITabBarController *tabBarController;
}

- (void)applicationDidFinishLaunching:(UIApplication *)application
{
    // Globally use a black tint for nav bars
    [[UINavigationBar appearance]
    setBarTintColor:[UIColor blackColor]];

    // Build an array of controllers
    NSMutableArray *controllers = [NSMutableArray array];
    for (int i = 0; i <= 10; i++)
    {
        BrightnessController *controller =
        [BrightnessController controllerWithBrightness:i];
        UINavigationController *nav =
        [[UINavigationController alloc]
        initWithRootViewController:controller];
        nav.navigationBar.barStyle = UIBarStyleBlackTranslucent;
        [controllers addObject:nav];
    }

    tabBarController = [[UITabBarController alloc] init];
    tabBarController.tabBar.tintColor = [UIColor blackColor];
    tabBarController.tabBar.translucent = NO;
    tabBarController.viewControllers = controllers;
    tabBarController.customizableViewControllers = controllers;
    tabBarController.delegate = self;

    _window = [[UIWindow alloc]
    initWithFrame:[[UIScreen mainScreen] bounds]];
```

```
_window.tintColor = COOKBOOK_PURPLE_COLOR;
tabBarController.edgesForExtendedLayout = UIRectEdgeNone;

_window.rootViewController = tabBarController;
[_window makeKeyAndVisible];
return YES;
}

@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 7 章对应的文件夹。

## 记住标签状态

在 iOS 上，持久化至关重要。当从终止或中断状态启动或恢复你的应用程序时，务必将用户带回到与他们离开时非常接近的状态。这样可以让用户继续他们之前正在进行的任何任务，并提供与上一个会话相匹配的用户界面。清单 7-1 介绍了一个正是这样做的示例。

对配方 7-5 的这次更新会同时存储当前的标签栏和当前选中的标签，并且每当这些项目更新时都会进行存储。当用户启动应用程序时，代码会搜索先前的设置，并在找到时应用它们。

为了响应更新，标签栏委托必须声明 UITabBarControllerDelegate 协议。这里采用的方法依赖于两个委托方法。第一个是 tabBarController:didEndCustomizingViewControllers:changed:，它在用户使用 More > Edit 屏幕自定义之后提供当前的视图控制器数组。这段代码会捕获它们的标题（10%、20% 等等），并使用这些信息将名称与每个视图控制器关联起来。

第二个委托方法是 tabBarController:didSelectViewController:。每当用户选择新标签时，标签栏控制器都会调用此方法。通过捕获 selectedIndex，这段代码会存储相对于当前数组的控制器编号。

在这个示例中，这些值使用 iOS 内置的用户默认值系统 NSUserDefaults 进行存储。这个偏好设置系统的工作方式非常像一个大型可变字典。使用 setObject:forKey: 为键设置值，如下所示：

```
[[NSUserDefaults standardUserDefaults] setObject:titles forKey:@"tabOrder"];
```

然后像这样使用 objectForKey: 检索它们：

```
NSArray *titles = [[NSUserDefaults standardUserDefaults] objectForKey:@"tabOrder"];
```





同步你的设置可以确保存储的默认字典与你的更改相匹配：

```
[[NSUserDefaults standardUserDefaults] synchronize];
```

当应用程序启动时，它会检查描述上次选中的标签页顺序和选中项的先前设置。如果找到这些设置，它将使用这些设置来配置标签页并选择一个标签页使其处于活动状态。由于标题中包含有关要显示的亮度值的信息，此代码将存储的标题从文本转换为数字，并将该数字除以 10，然后将其发送到初始化方法。

大多数应用程序并不基于如此简单的数值系统。如果你使用标题来存储标签栏顺序，请确保以有意义的方式命名你的视图控制器，并且命名方式能让你将视图控制器与标签页顺序匹配起来。

> **注意**
> 
> 你还可以通过 NSNumbers 存储视图标签数组，或者更好的是使用 NSKeyedArchiver 类。归档功能允许你利用存储在终止时的状态信息来重建视图。另一个选项是在 iOS 6 中引入的状态保留系统。

### 清单 7-1 将标签页状态存储到用户默认值

```
@implementation TestBedAppDelegate
{
    UITabBarController *tabBarController;
}

- (void)tabBarController:(UITabBarController *)tabBarController
    didEndCustomizingViewControllers:(NSArray *)viewControllers
    changed:(BOOL)changed
{
    // 收集并存储视图控制器顺序
    NSMutableArray *titles = [NSMutableArray array];
    for (UIViewController *vc in viewControllers)
    {
        [titles addObject:vc.title];
    }

    [[NSUserDefaults standardUserDefaults] setObject:titles
        forKey:@"tabOrder"];
    [[NSUserDefaults standardUserDefaults] synchronize];
}

- (void)tabBarController:(UITabBarController *)controller
    didSelectViewController:(UIViewController *)viewController
{
    // 存储选中的标签页
    NSNumber *tabNumber =
    [NSNumber numberWithInt:[controller selectedIndex]];
    [[NSUserDefaults standardUserDefaults] setObject:tabNumber forKey:@"selectedTab"];
    [[NSUserDefaults standardUserDefaults] synchronize];
}

- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // 全局在导航栏中使用黑色调
    [[UINavigationBar appearance]
        setBarTintColor:[UIColor blackColor]];

    NSMutableArray *controllers = [NSMutableArray array];
    NSArray *titles = [[NSUserDefaults standardUserDefaults]
        objectForKey:@"tabOrder"];

    if (titles)
    {
        // 从用户默认值获取的标题
        for (NSString *theTitle in titles)
        {
            BrightnessController *controller =
            [BrightnessController controllerWithBrightness:
                ([theTitle intValue] / 10.0)];
            UINavigationController *nav =
            [[UINavigationController alloc]
                initWithRootViewController:controller];
            nav.navigationBar.barStyle = UIBarStyleBlackTranslucent;
            [controllers addObject:nav];
        }
    }
    else
    {
        // 生成所有新的控制器
        for (int i = 0; i < 10; i++)
        {
            BrightnessController *controller =
            [BrightnessController controllerWithBrightness:i];
            UINavigationController *nav =
            [[UINavigationController alloc]
                initWithRootViewController:controller];
            nav.navigationBar.barStyle = UIBarStyleBlackTranslucent;
            [controllers addObject:nav];
        }
    }

    tabBarController = [[UITabBarController alloc] init];
    tabBarController.tabBar.tintColor = [UIColor blackColor];
    tabBarController.tabBar.translucent = NO;
    tabBarController.viewControllers = controllers;
    tabBarController.customizableViewControllers = controllers;
    tabBarController.delegate = self;

    // 恢复之前选中的标签页
    NSNumber *tabNumber = [[NSUserDefaults standardUserDefaults]
        objectForKey:@"selectedTab"];
    if (tabNumber) {
        tabBarController.selectedIndex = [tabNumber intValue];
    }

    _window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    _window.tintColor = [COOKBOOK_PURPLE_COLOR];
    tabBarController.edgesForExtendedLayout = UIRectEdgeNone;

    _window.rootViewController = tabBarController;
    [_window makeKeyAndVisible];

    return YES;
}
@end
```

## 配方：分页视图控制器

UIPageViewController 类构建了一个类似书籍的界面，该界面使用独立的视图控制器作为其页面。用户通过从一个页面滑动到下一个页面，或点击边缘来移动到下一页或上一页。你可以创建一个带有页面的类似书籍的布局，如图 7-5（左）所示，或者使用平面滚动展示，如图 7-5（右）所示。滚动展示提供了一个可选的页面指示器展示，在这里显示在视图的底部。

控制器的所有页面都可以以类似的方式布局，如图 7-5 所示，或者每个页面都可以提供独特的用户交互体验。Apple 已经为你预定义了该类中所有的动画和手势处理。你提供内容，实现委托和数据源回调。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_321_0.png)

图 7-5 UIPageViewController 类从独立的视图控制器创建虚拟“书籍”。你可以查看书籍的分页（左）或滚动（右）展示。

### 书籍属性

你的代码自定义分页视图控制器的外观和行为。关键属性指定同时显示多少页、用于每页背面的内容等。以下是这些 Apple 指定属性的简述：

- `transitionStyle` 属性控制一个视图控制器如何过渡到下一个。截至本文撰写时，分页视图控制器支持的过渡样式只有页卷效果，如图 7-5（左）所示，即 `UIPageViewControllerTransitionStylePageCurl`，以及滚动展示，即 `UIPageViewControllerTransitionStyleScroll`。后一种样式是在 iOS 6 中引入的。

- 控制器的 `doubleSided` 属性确定内容是否出现在页面的两侧，如图 7-5（左）所示，还是只出现在一侧（右）。将双面展示保留给并排布局，以便在同时显示两个页面时使用。如果你不这样做，最终会导致一半的页面无法访问。页面“背面”上的控制器永远不会进入主要观看空间。书籍布局由书脊控制。

- `spineLocation` 属性可以设置为页面的左侧或右侧、顶部或底部，或者中心。三个书脊常量是 `UIPageViewControllerSpineLocationMin`，对应顶部或左侧；`UIPageViewControllerSpineLocationMax`，对应右侧或底部；以及 `UIPageViewControllerSpineLocationMid`，对应中心。前两个选项产生单页展示；最后一个，带有中间书脊的选项，用于双页布局。从 `pageViewController:spineLocationForInterfaceOrientation:` 委托方法中返回这些选项之一，该方法在设备重新定向时调用，以便控制器更新其视图以匹配当前设备方向。

- 设置 `navigationOrientation` 属性以指定书脊是左/右走向还是上/下走向。使用 `UIPageViewControllerNavigationOrientationHorizontal`（左/右）或 `UIPageViewControllerNavigationOrientationVertical`（上/下）。对于垂直书籍，页面向上或向下翻转，而不是通常使用的左右翻转。

### 封装实现

与表格视图一样，分页视图控制器使用委托和数据源来设置其展示的行为和内容。与表格视图不同的是，最简单的方法是将这些项目封装到一个自定义类中，以隐藏应用程序的细节。支持分页实现所需的代码相当怪癖——但高度可重用。封装器可以让你将注意力从繁琐的编码细节转移到具体的内容处理问题上。

在标准实现中，数据源负责按需提供页面控制器。它返回相对于给定页面的下一个和上一个视图控制器。委托处理重新定向事件和动画回调，设置分页视图控制器的控制器数组，该数组始终由一个或两个控制器组成，具体取决于视图布局。正如食谱 7-6 所示，实现起来有点混乱，但一旦构建完成，它就成为你真正不需要花太多时间回头处理的东西。

食谱 7-6 创建一个 `BookController` 类。该类对每个页面进行编号，隐藏了下一/上一实现细节，并处理所有重新定向事件。自定义委托协议（`BookDelegate`）负责在收到 `viewControllerForPage:` 消息时返回给定页码的控制器。这简化了实现，使得调用应用程序只需处理一条消息，它可以通过手动构建控制器或从故事板拉取控制器来完成。

要使用食谱 7-6 中定义的类，你需要建立控制器，将其声明为子视图控制器，并将其视图添加为子视图。添加 `BookController` 作为子视图控制器可确保它接收方向变更和内存事件。这种类型的视图控制器关系将在下一页中更详细地讨论。最后，设置初始页码。

那段代码可能如下所示：

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    if (bookController == nil) {
        BookController *bookController = [BookController bookWithDelegate:self
        style:BookLayoutStyleBook];
        bookController.view.frame = self.view.bounds;
    }
    [self addChildViewController:bookController];
    [self.view addSubview:bookController.view];
    [bookController didMoveToParentViewController:self];
    [bookController moveToPage:0];
}
```




书籍控制器创建便捷方法还接受第二个参数：样式。示例 7-6 允许开发者构建四种书籍样式：传统书籍、纵向书籍以及两种滚动样式：

```
typedef enum {
    BookLayoutStyleBook, // side by side in landscape
    BookLayoutStyleFlipBook, // side by side in portrait
    BookLayoutStyleHorizontalScroll,
    BookLayoutStyleVerticalScroll,
} BookLayoutStyle;
```

标准书籍在纵向模式下显示一页（书脊垂直位于左侧），在横向模式下并排显示（书脊垂直位于中间）。这对应于标准西式书籍，翻页方向从左到右。

“翻转”式书籍使用水平书脊。在横向模式下，书脊位于顶部，一次显示一页。在纵向模式下，则扩展为两页，水平书脊位于中间，处于顶部和底部之间的一半位置。

两种滚动布局允许你水平滚动和垂直滚动浏览单页。你不能将多页（并排）布局与滚动一起使用。

viewWillDisappear 中的拆除过程允许书籍控制器退出其监管：

```
- (void)viewWillDisappear:(BOOL)animated
{
    [super viewWillDisappear:animated];
    [bookController willMoveToParentViewController:nil];
    [bookController.view removeFromSuperview];
    [bookController removeFromParentViewController];
}
```

## 探索该示例

示例 7-6 通过为每个视图控制器的视图标记页码来处理其委托和数据源职责。它使用此数字来准确知道任何时刻呈现的是哪一页，并将按索引生成视图控制器的任务委托给另一个类 BookDelegate。

页面控制器本身在其视图控制器数组中始终存储零页、一页或两页。零页意味着控制器尚未正确设置。一页用于屏幕边缘的书脊位置，两页用于中央书脊。如果页数与书脊设置不完全匹配，你将遇到相当糟糕的运行时崩溃。

这些页面中呈现的控制器由两个数据源方法生成，它们实现前后回调。在页面控制器的原生实现中，控制器严格由它们彼此之间的关系定义，而不是由索引定义。此示例用一个简单的数字替换了这些关系，并向其委托请求给定索引处的页面。

在这里，给定方向，useSideBySide: 方法确定书脊放置的位置，从而确定同时显示多少个控制器。此实现将横向设置为并排，将纵向设置为单页。你可能希望为你的应用程序更改此设置。例如，你可能会在 iPhone 上只使用一页，无论方向如何，以增强文本可读性。

示例 7-6 允许基于用户和基于应用程序的页面控制。用户可以滑动和轻拍到新页面，或者应用程序可以发送 moveToPage: 请求。这允许你在页面视图控制器的手势识别器之外添加外部控件。

页面翻转的方向通过比较新页码与旧页码来设置。此示例使用西式翻页，其中较大的数字位于右侧，页面向左翻转。你可能需要根据中东和亚洲国家的情况进行调整。

示例 7-6 持续将当前页存储到系统默认设置中，以便在应用程序重新启动时可以恢复。当用户翻到给定页面时，它还会通知其委托。

## 构建演示索引

页面视图控制器的滚动布局允许你添加可选索引（利用页面控件）。任何使用滚动布局样式（UIPageViewControllerTransitionStyleScroll）的书籍都可以实现两个数据源方法。iOS 使用它们来构建你在图 7-5（右侧）中看到的滚动书籍底部的指示器。

正如你从此代码片段中所见，自其诞生以来，该实现就有点不稳定：

```
-(NSInteger)presentationIndexForPageViewController:
    (UIPageViewController *)pageViewController
{
    // Silently borked in iOS 6 & 7
    // return (self currentPage);
    return 0;
}
```

```
-(NSInteger)presentationCountForPageViewController:
    (UIPageViewController *)pageViewController
{
    if (bookDelegate &&
        [bookDelegate respondsToSelector:@selector(numberOfPages)])
        return [bookDelegate numberOfPages];
    return 0;
}
```

Apple 的文档指出，`presentationIndexForPageViewController` 应返回所选项目的索引。不幸的是，这会导致混乱（以及崩溃）。从演示索引返回 `0`，并将页数用于演示计数，会产生最稳定的指示器。这里使用的页数通过名为 `numberOfPages` 的可选方法委托给书籍的委托。

请注意，你的索引与页数和当前页码之间并不限于一对一关联。对于一本大书，你可以想象将这个数字适当缩小，使每个页面点对应 5 页或 10 页，显示阅读进度而无需精确的页码对应。

> **注意**
> 
> Apple 允许你访问页面视图控制器的手势识别器，以根据触摸在页面上的位置允许或禁止基于触摸的翻页。不要这样做。首先，这种方法对基于滚动的控制器无效。其次，添加识别器委托方法往往会破坏应用程序的稳定性。

### 示例 7-6 创建页面视图控制器包装器

```
// Define a custom delegate protocol for this wrapper class
@protocol BookControllerDelegate <NSObject>:
- (id)viewControllerForPage:(NSInteger)pageNumber;
@optional
- (NSInteger)numberOfPages; // for scrolling layouts
- (void)bookControllerDidTurnToPage:(NSInteger *)pageNumber;
@end

// A book controller wraps the page view controller
@interface BookController : UIPageViewController
<UIPageViewControllerDelegate, UIPageViewControllerDataSource>
+ (instancetype)bookControllerWithDelegate,
(id<BookControllerDelegate>)theDelegate
style:(UIPageViewControllerStyle)style;
- (void)moveToPage:(NSInteger)requestedPage;
- (int)currentPage;

@property (nonatomic, weak)
    id <BookControllerDelegate> bookDelegate;
@property (nonatomic, assign) NSInteger pageNumber;
@property (nonatomic) UIPageViewControllerStyle layoutStyle;
@end

#pragma mark - Book Controller
@implementation BookController
```

```
#pragma mark Utility
// Page controllers are numbered using tag
// (NSInteger)currentPage
{
    NSInteger pageCheck = ((UIViewController *)[self.viewControllers objectAtIndex:0]).view.tag;
    return pageCheck;
}
```

```
#pragma mark Presentation indices for page indicator (Data Source)
// (NSInteger)presentationIndexForPageViewController:
// (UIViewController *)pageViewController
{
    // Slightly borked in iOS 6 & 7
    // return [self currentPage];
    return 0;
}
```

```
- (NSInteger)presentationCountForPageViewController:
(UIViewController *)pageViewController
{
    if (_bookDelegate && [_bookDelegate respondsToSelector:@selector(numberOfPages)])
        return [_bookDelegate numberOfPages];
}
return 0;
}
```

```
#pragma mark Page Handling
// Update if you'd rather use some other decision strategy
// (BOOL)useSideBySide: (UIInterfaceOrientation)orientation
{
    BOOL isLandscape =
    UIInterfaceOrientationIsLandscape(orientation);
}
// Each layout style determines whether side by side is used
switch (_layoutStyle)
{
    case BookLayoutStyleHorizontalScroll:
    case BookLayoutStyleVerticalScroll: return NO;
    case BookLayoutStyleFlipBook: return isLandscape;
    default: return isLandscape;
}
}
```

```
// Update the current page, set defaults, call the delegate
- (void)updatePageTo:(NSInteger)newPageNumber
{
    _pageNumber = newPageNumber;

    ([NSUserDefaults standardUserDefaults]
     setInteger:_pageNumber forKey:DEFAULTS_BOOKPAGE);
    [[NSUserDefaults standardUserDefaults] synchronize];

    SAFE_PERFORM_WITH_ARG(bookDelegate,
                          @selector(bookControllerDidTurnToPage:),
                          @[_pageNumber]);
}

// Request view controller from delegate
- (UIViewController *)controllerAtPage:(NSInteger)aPageNumber
{
    if ([bookDelegate respondsToSelector:@selector(viewControllerForPage:)])
    {
        UIViewController *controller =
        [bookDelegate viewControllerForPage:aPageNumber];
        controller.view.tag = aPageNumber;
        return controller;
    }
    return nil;
}

// Update interface to the given page
// (void)fetchControllersForPage:(NSInteger)requestedPage
// orientation:(UIInterfaceOrientation)orientation
{
    BOOL sideBySide = [self useSideBySide:orientation];
    NSInteger numberOfPagesNeeded = sideBySide ? 2 : 1;
    NSInteger currentCount = self.viewControllers.count;

    NSInteger leftPage = requestedPage;
    if (sideBySide && (leftPage % 2))
        leftPage = floor(leftPage / 2) * 2;

    // Only check against current page when count is appropriate
    if (currentCount == numberOfPagesNeeded)
    {
        if (_pageNumber == requestedPage) return;
        if (_pageNumber == leftPage) return;
    }

    // Decide the prevailing direction, check new page against the old
    UIPageViewControllerNavigationDirection direction =
}
```


```
(requestedPage > _pageNumber) ?
UIPageViewControllerNavigationDirectionForward :
UIPageViewControllerNavigationDirectionReverse;
// Update the controllers, never adding a nil result
NSMutableArray *pageControllers = [NSMutableArray array];
SAFE_ADD(pageControllers, self.controllerAtPage:leftPage);
if (sideBySide)
    SAFE_ADD(pageControllers, self.controllerAtPage:leftPage);
SAFE_ADD(pageControllers, [self controllerAtPage:leftPage + 1]);
[self setViewControllers:pageControllers
                 direction:direction animated:YES completion:nil];
[self updatePageTo:leftPage];
}
```

```
// Entry point for external move request
- (void)moveToPage:(NSUInteger)requestedPage
{
    // Thanks Dino Lupo
    [self fetchControllersForPage:requestedPage
                      orientation:(UIInterfaceOrientation)self.interfaceOrientation];
}
```

```
#pragma mark Data Source
- (UIViewController *)pageViewController:
    (UIPageViewController *)pageViewController
viewControllerAfterViewController:
    (UIViewController *)viewController
{
    [self updatePageTo:_pageNumber + 1];
    return [self controllerAtPage:(viewController.view.tag + 1)];
}
```

```
- (UIViewController *)pageViewController:
    (UIPageViewController *)pageViewController
viewControllerBeforeViewController:
    (UIViewController *)viewController
{
    [self updatePageTo:_pageNumber - 1];
    return [self controllerAtPage:(viewController.view.tag - 1)];
}
```

```
#pragma mark Delegate Method
- (UIPageViewControllerSpineLocation)pageViewController:
    (UIPageViewController *)pageViewController
spineLocationForInterfaceOrientation:
    (UIInterfaceOrientation)orientation
{
    // Always start with left or single page
    NSUInteger indexOfCurrentViewController = 0;
    if (self.viewControllers.count)
        indexOfCurrentViewController =
            ((UIViewController *)[self.viewControllers
                objectAtIndex:0]).view.tag;
    [self fetchViewControllersForPage:indexOfCurrentViewController
                          orientation:orientation];

    // Decide whether to present side by side
    BOOL sideBySide = [self useSideBySide:orientation];
    self.doubleSided = sideBySide;

    UIPageViewControllerSpineLocation spineLocation = sideBySide ?
        UIPageViewControllerSpineLocationMid :
        UIPageViewControllerSpineLocationMin;
    return spineLocation;
}

// Return a new book controller
+ (instancetype)bookWithDelegate:(id)theDelegate
                           style:(BookLayoutStyle)aStyle
{
    // Determine orientation
    UIPageViewControllerNavigationOrientation orientation =
        UIPageViewControllerNavigationOrientationHorizontal;
    if ((aStyle == BookLayoutStyleFlipBook) ||
        (aStyle == BookLayoutStyleVerticalScroll))
        orientation = UIPageViewControllerNavigationOrientationVertical;

    // Determine TransitionStyle
    UIPageViewControllerTransitionStyle transitionStyle =
        UIPageViewControllerTransitionStylePageCurl;
    if ((aStyle == BookLayoutStyleHorizontalScroll) ||
        (aStyle == BookLayoutStyleVerticalScroll))
        transitionStyle = UIPageViewControllerTransitionStyleScroll;

    // Pass options as a dictionary. Keys are spine location (curl)
    // and spacing between vc's (scroll).
    BookController *bc = [[BookController alloc]
        initWithTransitionStyle:transitionStyle
        navigationOrientation:orientation
        options:nil];

    bc.layoutStyle = aStyle;
    bc.dataSource = bc;
    bc.delegate = bc;
    bc.bookDelegate = theDelegate;

    return bc;
}
@end
```

### 获取本示例的代码

要找到本示例的完整示例项目，请在浏览器中打开 https://github.com/erica/iOS-7-Cookbook，然后进入第 7 章对应的文件夹。

## 示例：自定义容器

苹果的分栏视图控制器具有开创性意义，因为它引入了这样一个概念：屏幕上可以同时存在多个控制器。在分栏视图出现之前，规则是一次只有一个控制器搭配多个视图。有了分栏视图，多个控制器可以同时在屏幕上共存，并且它们各自独立地响应屏幕方向和内存事件。

苹果在 iOS 5 SDK 中向开发者开放了这一多控制器范式，使开发者能够设计一个父控制器，并向其中添加子控制器。事件会按需从父控制器传递给子控制器。这让你可以构建自定义容器，而不局限于苹果标准的容器集合，例如标签栏控制器和导航控制器。

示例 7-7 构建了一个可复用的容器，它可以容纳一个或两个子控制器。当装入两个子视图控制器时，它允许你在两者之间来回翻转。它内置了相当多的条件判断。这是因为它既可以作为独立的视图控制器使用，也可以作为子视图控制器本身，还可以作为模态视图控制器使用。设想以下情形。

与导航控制器一样，你可以直接创建这个翻转视图控制器，并将其设置为主窗口的根视图控制器。在这种情况下，它与任何层级结构都没有进一步的关系，它只是管理自己的子控制器。你也可以把它用作其他某个容器的子控制器，例如在标签栏控制器的展示中、分栏视图控制器中等等。以这种方式使用时，它既是其子控制器的父控制器，又是容纳它的容器的子控制器。最后，你还可以直接以模态方式呈现该控制器。翻转视图容器在所有这些情形下都必须表现得像一个可靠的“公民”。因此该控制器有两项任务。第一，它必须使用标准的 UIKit 调用来管理其子控制器。第二，它必须清楚自己是如何参与视图层级结构的。本示例添加了一个导航栏，这样最终用户就可以使用“完成”按钮了。

## 添加和移除子视图控制器

在最简单的情形下，向容器控制器添加子控制器需要三个步骤：

-   1. 在父控制器上调用 `addChildViewController:`，并将子控制器作为参数传入（例如 `[self addChildViewController:childVc]`）。
-   2. 将子控制器的视图添加为子视图（例如 `[self.view addSubview:childVc.view]`）。
-   3. 在子控制器上调用 `didMoveToParentViewController:`，并将父控制器作为参数传入（例如 `[childVc didMoveToParentViewController:self]`）。

要移除子视图控制器，步骤几乎（但并不完全）是镜像对称的：

-   1. 在子控制器上调用 `willMoveToParentViewController:`，并传入 `nil` 作为参数（例如 `[childVc willMoveToParentViewController:nil]`）。
-   2. 移除子控制器的视图（例如 `[childVc.view removeFromSuperview]`）。
-   3. 在子控制器上调用 `removeFromParentViewController`（例如 `[childVc removeFromParentViewController]`）。

## 在视图控制器之间切换

UIKit 提供了一种简单的方式，在你从一个子视图控制器移动到另一个子视图控制器时，为视图特性添加动画。你需要提供一个源视图控制器、一个目标视图控制器，以及动画过渡的持续时间。你可以在 options 中指定过渡的类型。支持的过渡效果包括翻页、溶解和翻转。下面的方法创建了一个从一个视图控制器到下一个视图控制器的简单翻页效果：

```
- (void)action:(id)sender
{
    [redController willMoveToParentViewController:nil];
    [self addChildViewController:blueController];

    [self transitionFromViewController:redController
                      toViewController:blueController
                              duration:1.0f
                               options:UIViewAnimationOptionLayoutSubviews |
                                       UIViewAnimationOptionTransitionCurlUp
                        animations:^{
                            [redController removeFromSuperview];
                            [self.view addSubview:blueController.view];
                        }
                        completion:^{
                            [redController removeFromParentViewController];
                            [blueController didMoveToParentViewController:self];
                        }];
}
```

你可以使用同样的方法，在不使用内置过渡效果的情况下为 UIView 属性添加动画。例如，下面的方法将红色控制器重新居中并淡出，同时让蓝色控制器淡入。这些都是可动画的 UIView 特性，并在 animations: 块中进行更改：

```
- (void)action:(id)sender
{
    [redController willMoveToParentViewController:nil];
    [self addChildViewController:blueController];

    blueController.view.alpha = 0.0f;
    [self transitionFromViewController:redController
                            toViewController:blueController
                                duration:2.0f
                                 options:UIViewAnimationOptionLayoutSubviews
                                  animations:^{
                                      redController.view.center = CGPointMake(0.0f, 0.0f);
                                      redController.view.alpha = 0.0f;
                                      blueController.view.alpha = 1.0f;
                                  }
                                  completion:^(BOOL finished) {
                                      [redController.view removeFromSuperview];
                                      [self.view addSubview:blueController.view];

                                      [redController removeFromParentViewController];
                                      [blueController didMoveToParentViewController:self];
                                  }];
}
```

使用过渡效果和视图动画是二选一的情形。要么设置过渡选项，要么在 animations 块中更改视图特性。否则它们会冲突，这一点你可以很容易地自行验证。使用 completion 块来移除旧视图并将新视图移到位置上。

尽管实现起来很简单，但这类过渡并不适用于 Core Animation。如果你想为视图控制器到视图控制器的过渡添加 Core Animation 效果，可以考虑改用自定义 segue。segue 将在下一个示例中介绍。

正如示例 7-2 中提到的，在 iOS 7 中还有第三种选择可以为 UIViewController 之间的过渡添加动画：自定义过渡 API 允许你创建高级动画，甚至可以与用户进行动态交互。




### 示例 7-7 创建视图控制器容器

```
- (void)viewDidDisappear:(BOOL)animated
{
    [super viewDidDisappear:animated];
    if (controllers.count < 1)
    {
        NSLog(@"Error: No root view controller");
        return;
    }

    // Clean up the child view controller
    UIViewController *currentController = [(UIViewController *)controllers[0]];
    [currentController willMoveToParentViewController:nil];
    [currentController.view removeFromSuperview];
    [currentController removeFromParentViewController];
}
```

```
- (void)flip:(id)sender
{
    // Please call only with two controllers
    if (controllers.count < 2) return;

    // Determine which item is front, which is back
    UIViewController *front = [(UIViewController *)controllers[0]];
    UIViewController *back = [(UIViewController *)controllers[1]];

    // Select the transition direction
    UIViewAnimationOptions transition = reversedOrder ?
        UIViewAnimationOptionTransitionFlipFromLeft :
        UIViewAnimationOptionTransitionFlipFromRight;

    // Hide the info button until after the flip
    infoButton.alpha = 0.0f;

    // Prepare the front for removal, the back for adding
    [front willMoveToParentViewController:nil];
    [self addChildViewController:back];

    // Perform the transition
    [self transitionFromViewController:front
                      toViewController:back
                                  duration:0.5f
                                   options:transition
                                animations:nil
                                completion:^(BOOL done) {
        // Bring the info button back into view
        [self.view bringSubviewToFront:infoButton];
        [UIView animateWithDuration:0.3f animations:^{
            infoButton.alpha = 1.0f;
        }];
    }];

    // Finish up transition
    [front removeFromParentViewController];
    [back didMoveToParentViewController:self];

    reversedOrder = !reversedOrder;
    controllers = @[back, front];
}
```

```
- (void)viewWillAppear:(BOOL)animated
{
    [super viewWillAppear:animated];

    if (controllers.count < 1)
    {
        NSLog(@"Error: No root view controller");
        return;
    }

    UIViewController *front = controllers[0];
    UIViewController *back = nil;
    if (controllers.count > 1) back = controllers[1];

    [self addChildViewController:front];
    [self.view addSubview:front.view];
    [front didMoveToParentViewController:self];

    // Check for presentation and for *flippability*
    BOOL isPresented = self.isBeingPresented;

    // Clean up instance if re-use
    if (navBar || infoButton)
    {
        [navBar removeFromSuperview];
        [infoButton removeFromSuperview];
        navBar = nil;
    }

    // When presented, add a custom navigation bar.
    // iPhone navbar height must consider status bar.
    CGFloat navbarHeight = IS_IPHONE ? 64.0 : 44.0;
    if (isPresented)
    {
        navBar = [[UINavigationBar alloc] init];
        [self.view addSubview:navBar];
        PREF_CONSTRAINTS(navBar);
        ALIGN_VIEW_TOP(self.view, navBar);
        ALIGN_VIEW_LEFT(self.view, navBar);
        ALIGN_VIEW_RIGHT(self.view, navBar);
        CONSTRAINT_HEIGHT(navBar, navbarHeight);
    }

    // Right button is Done when VC is presented
    self.navigationItem.leftBarButtonItem = nil;
    self.navigationItem.rightBarButtonItem = isPresented ?
        SYSBARBUTTON(UIBarButtonSystemItemDone, @selector(done:)) : nil;

    // Populate the navigation bar
    if (navBar)
        [navBar setItems:@[self.navigationItem] animated:NO];

    // Size the child VC view(s)
    CGFloat verticalOffset = (navBar == nil) ? navbarHeight : 0.0f;
    CGRect destFrame = CGRectMake(0.0f, verticalOffset,
                                  self.view.frame.size.width,
                                  self.view.frame.size.height - verticalOffset);
    front.view.frame = destFrame;
    back.view.frame = destFrame;

    // Set up info button
    if (controllers.count < 2) return; // our work is done here

    // Create the "i" button
    infoButton = [UIButton buttonWithType:UIButtonTypeInfoLight];
    infoButton.tintColor = [UIColor whiteColor];
    [infoButton addTarget:self action:@selector(flip:)
         forControlEvents:UIControlEventTouchUpInside];

    // Place "i" button at bottom right of view
    [self.view addSubview:infoButton];
    PREF_CONSTRAINTS(infoButton);
    ALIGN_VIEW_RIGHT_CONSTANT(self.view, infoButton,
                              -infoButton.frame.size.width);
    ALIGN_VIEW_BOTTOM_CONSTANT(self.view, infoButton,
                               -infoButton.frame.size.height);
}
@end
```

### 获取此示例的代码

要找到此示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 7 章对应的文件夹。

## 示例：Segue（转场）

当你使用 Storyboard 时，IB 提供了一组标准 segue，用于在视图控制器之间进行转场。随着自定义容器的出现，还有它们的“小兄弟”——自定义 segue。正如标签栏控制器和导航控制器为子视图控制器之间的转场提供了独特方式一样，你也可以构建自定义 segue，来定义专属于你的类的转场动画。

IB 对带有自定义 segue 的自定义容器支持不多，因此目前最好用代码来实现 segue 呈现。下面展示如何实现将视图控制器移动到新视图的代码：

```
// Informal custom delegate method
- (void)segueDidComplete
{
    // Retrieve the two vc's
    UIViewController *source = [childControllers objectAtIndex:vcIndex];
    UIViewController *destination = [childControllers objectAtIndex:nextIndex];

    // Reparent as needed
    [destination didMoveToParentViewController:self];
    [source removeFromParentViewController];

    // Update the bookkeeping
    vcIndex = nextIndex;
    pageControl.currentPage = vcIndex;
}
```

```
// Transition to new view using custom segue
- (void)switchToView:(int)newIndex goingForward:(BOOL)goesForward
{
    if (vcIndex == newIndex) return;
    nextIndex = newIndex;

    // Segue to the new controller
    UIViewController *source = [childControllers objectAtIndex:vcIndex];
    UIViewController *destination = [childControllers objectAtIndex:newIndex];

    // Start the reparenting process
    [source willMoveToParentViewController:nil];
    [self addChildViewController:destination];

    RotatingSegue *segue = [[RotatingSegue alloc] initWithIdentifier:@"segue"
                                                              source:source
                                                         destination:destination];
    segue.goesForward = goesForward;
    segue.delegate = self;
    [segue perform];
}
```

在这里，代码识别源子控制器和目标子控制器，构建一个 segue，设置其参数，并让它执行。该自定义 segue 在完成时会回调一个非正式委托方法。示例 7-8 展示了如何构建 segue。在这个例子中，它创建了一个旋转立方体效果，从一个视图移动到下一个视图。图 7-6 展示了 segue 的实际效果。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_337_0.png)

图 7-6 自定义 segue 允许你为自定义容器创建视觉隐喻。示例 7-8 构建了一个视图控制器的“立方体”，可以在它们之间旋转切换。每个控制器上的开关会将图形的 alpha 值从半透明更新为不透明，然后再恢复。

segue 的 goesForward 属性决定旋转是围绕虚拟立方体向右还是向左移动。尽管这个例子使用了四个视图控制器，但正如你在布局子视图控制器的代码中所见，这是隐喻的限制，而不是代码本身的限制；代码可以支持任意数量的子控制器。你同样可以轻松地构建三面或七面展示，不过这样做会违背与用户之间隐含的“现实”契约。要增加（或减少）面数，你应该调整 segue 中的动画几何，使其偏离立方体，以适配你的虚拟 n 面体。

### 示例 7-8 创建自定义视图控制器 Segue

```
@implementation RotatingSegue
{
    CALayer *transformationLayer;
    UIView __weak *hostView;
}

// Return a shot of the given view
- (UIImage *)screenShot:(UIView *)aView
{
    // Arbitrarily dims to 40%. Adjust as desired.
    UIGraphicsBeginImageContextWithOptions(hostView.frame.size, NO, 0.0f);
    [aView.layer renderInContext:UIGraphicsGetCurrentContext()];
    UIImage *image = UIGraphicsGetImageFromCurrentImageContext();
    CGContextSetRGBFillColor(UIGraphicsGetCurrentContext(), 0, 0, 0, 0.4f);
    CGContextFillRect(UIGraphicsGetCurrentContext(), hostView.frame);
    UIGraphicsEndImageContext();
    return image;
}

// Return a layer with the view contents
- (CALayer *)createLayerFromView:(UIView *)aView transform:(CATransform3D)transform
{
    CALayer *imageLayer = [CALayer layer];
    imageLayer.anchorPoint = CGPointMake(1.0f, 1.0f);
    imageLayer.frame = (CGRect){{.size = hostView.frame.size}};
    imageLayer.transform = transform;
    UIImage *shot = [self screenShot:aView];
    imageLayer.contents = (__bridge id)shot.CGImage;

    return imageLayer;
}
```


```
// On starting the animation, remove the source view
// - (void)animationDidStart:(CAAnimation *)animation
{
    UIViewController *source =
    [(UIViewController *)super.sourceViewController];
    [source.view removeFromSuperview];
}

// On completing the animation, add the destination view,
// remove the animation, and ping the delegate
- (void)animationDidStop:(CAAnimation *)animation
finished:(BOOL)finished {
    UIViewController *dest =
    [(UIViewController *)super.destinationViewController];
    [hostView addSubview:dest.view];
    [transformationLayer removeFromSuperlayer];
    if (_delegate &&
    [_delegate respondsToSelector:
    @selector(segueDidComplete:)])
    {
    [_delegate segueDidComplete];
    }
}

// Perform the animation
// - (void)animateWithDuration:(CGFloat)aDuration
{
    CAAnimationGroup *group = [CAAnimationGroup animation];
    group.delegate = self;
    group.duration = aDuration;

    CGFloat halfWidth = hostView.frame.size.width / 2.0f;
    float multiplier = goesForward ? -1.0f : 1.0f;

    // Set the x, y, and z animations
    CABasicAnimation *translationX = [CABasicAnimation
    animationWithKeyPath:@"sublayerTransform.translation.x"];
    translationX.toValue =
    [NSNumber numberWithFloat:multiplier * halfWidth];

    CABasicAnimation *translationZ = [CABasicAnimation
    animationWithKeyPath:@"sublayerTransform.translation.z"];
    translationZ.toValue = [NSNumber numberWithFloat:-halfWidth];

    CABasicAnimation *rotationY = [CABasicAnimation
    animationWithKeyPath:@"sublayerTransform.rotation.y"];
    rotationX.toValue =
    [NSNumber numberWithFloat: multiplier * M_PI_2];
    // Set the animation group
    group.animations = [NSArray arrayWithObjects:
    rotationY, translationX, translationZ, nil];
    group.fillMode = kCAFillModeForwards;
    group.removedOnCompletion = NO;
    // Perform the animation
    //(CATransaction flush);
    [transformationLayer addAnimation:group forKey:kAnimationKey];
}

-(void)constructRotationLayer
{
    UIViewController *source =
    (UIViewController *) super.sourceViewController;
    UIViewController *dest =
    (UIViewController *) super.destinationViewController;
    hostView = source.view.superview;
    // Build a new layer for the transformation
    transformationLayer = [CALayer layer];
    transformationLayer.frame = hostView.bounds;
    transformationLayer.anchorPoint = CGPointMake(0.5f, 0.5f);
    CATransform3D sublayerTransform = CATransform3DIdentity;
    sublayerTransform.m34 = 1.0 / -1000;
    [transformationLayer setSublayerTransform:sublayerTransform];
    [hostView.layer addSublayer:transformationLayer];
    // Add the source view, which is in front
    CATransform3D transform = CATransform3DMakeIdentity;
    [transformationLayer addSublayer:
    [self createLayerFromView:source.view
    transform:transform]];

    // Prepare the destination view either to the right or left
    // at a 90/270 degree angle off the main
    transform = CATransform3DRotate(transform, M_PI_2, 0, 1, 0);
    transform = CATransform3DTranslate(transform,
    hostView.frame.size.width, 0, 0);
    if (goesForward)
    {
        transform =
        CATransform3DRotate(transform, M_PI_2, 0, 1, 0);
        transform =
        CATransform3DTranslate(transform,
        hostView.frame.size.width, 0, 0);
        transform =
        CATransform3DRotate(transform, M_PI_2, 0, 1, 0);
        transform =
        CATransform3DTranslate(transform,
        hostView.frame.size.width, 0, 0);
    }
    [transformationLayer addSublayer:
    [self createLayerFromView:dest.view
    transform:transform]];
}

// Standard UIStoryboardSegue perform
- (void)perform
{
    [self constructRotationLayer];
    [self animateWithDuration:0.5f];
}
@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 7 章对应的文件夹。

## Segue 与 IB

从 iOS 6 SDK 开始，你可以在 storyboard 中应用自定义 segue。你需要将这些 segue 绑定到某个操作项，例如按钮、栏按钮按下或类似的可操作元素。图 7-7 展示了自定义 segue 在 IB 中的列出方式。“rotating” segue 来自配方 7-8。

此外，segue 可以“回退”。回退允许你使用自己提供的自定义 segue，从新的视图控制器返回到其逻辑父控制器。你可以通过实现以下几个方法来实现这一点：

-   使用 `canPerformUnwindSegueAction: fromViewController:withSender:` 指定是否可以回退。
-   向 `viewControllerForUnwindSegueAction: fromViewController:withSender:` 返回一个视图控制器。该控制器将作为回退目标。
-   通过 `segueForUnwindingToViewController:fromViewController:identifier:` 提供所需的回退 segue 实例。通常，你会希望回退动画的方向与原始 segue 相反。

最后，你现在可以通过实现 shouldPerformSegueWithIdentifier:sender: 来允许或禁止任何 segue。根据是否希望指定的 segue 继续执行，你返回 YES 或 NO。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_342_0.png)

图 7-7 Storyboard 允许你在 IB 中应用自定义 segue。IB 会扫描 UIStoryboardSegue 的子类。这里，IB 将自定义的“rotating” segue 与系统提供的选项一起列出。

## 总结

本章展示了许多视图控制器类的实际应用。你已学会如何使用它们来处理不同设备部署选择下的视图呈现和用户导航。借助这些类，你已发现如何扩展虚拟交互空间并创建多页界面，以满足应用程序的需求，同时遵守相关平台上的 HIG。在继续下一章之前，这里有几个关于视图控制器的要点值得考虑：

-   使用导航树构建分层界面。它们非常适合查看文件结构或构建设置树。当你想到“disclosure view（展开视图）”或“preferences（偏好设置）”时，考虑将新的控制器压入导航栈，或使用分屏视图直接呈现它们。
-   不要害怕以非常规方式使用常规 UI 元素，只要你遵守 Apple HIG 的整体要求。你可以为 `UINavigationController` 应用不涉及任何导航的创新方法。这些工具就在那里供你使用。
-   保持持久性。让你的用户返回到他们上次离开时的同一 GUI 状态。`NSUserDefaults` 提供了用于在应用运行之间存储信息的内置系统。使用这些默认值重新创建先前的界面状态。iOS 6 中引入的 State Preservation and Restoration API 为持久化大量 UI 状态提供了另一条路径。
-   走通用路线。让你的代码自行适配各种设备部署，而不是将应用强行设计成仅适用于 iPhone 或仅适用于 iPad。本章介绍了一些简单的运行时设备检测和界面更新，你可以轻松扩展它们以应对更具挑战性的情况。通用部署不仅仅是拉伸视图和使用替代美术资源及 XIB 文件。它还涉及检测设备何时会影响你的交互方式，而不仅仅是界面的外观。
-   在处理自定义容器时，不要害怕直接使用 storyboard。你不必同时构建并保留所有控制器的数组。Storyboard 可直接访问所有元素。与新的页面视图控制器类一样，只需在需要时加载所需的控制器。

# 常用控制器

iOS SDK 提供了大量系统提供的控制器，你可以在日常开发任务中使用它们。本章介绍其中一些最常用的控制器。你将了解如何从设备图库中选择图像、拍摄照片以及录制和编辑视频。你将发现如何允许用户撰写电子邮件和文本信息，以及如何将更新发布到 Twitter 和 Facebook 等社交服务。每个控制器都提供了一种利用预打包 iOS 系统功能的方式。以下是你开始使用它们所需的诀窍。

## 图像选择器控制器

UIImagePickerController 类使用户能够从设备的媒体库中选择图像，并使用其相机拍摄照片。它有些像活化石；其系统提供的界面创建于 iPhone OS 的早期时代。随着时间推移，随着 Apple 推出支持视频录制（iOS 3.1）以及前置和后置摄像头（iOS 4）的设备，该类不断演进。它引入了照片和视频编辑、可自定义的相机视图覆盖层等功能。

## 图像来源

图像选择器支持三种来源：

-   UIImagePickerControllerSourceTypePhotoLibrary——此来源包含同步到 iOS 的所有图像。此来源中的素材包括用户拍摄的图像（Camera Roll）、来自照片流的图像、从计算机同步的相册中的图像、通过相机连接套件复制的图像等。
-   UIImagePickerControllerSourceTypeSavedPhotosAlbum——此来源仅指 Camera Roll，它由用户在带摄像头的设备上拍摄的照片和视频组成，或者对于无摄像头设备则指 Saved Photos 相册。在其他设备上拍摄的照片流项目也会同步到 Camera Roll。




## UIImagePickerControllerSourceTypeCamera

此源类型使用户能够使用 iPhone 内置摄像头拍摄照片。该源类型支持选择前置和后置摄像头，并支持拍摄静态照片和视频。

尽管您可能希望对 iCloud 以及共享照片流和个人照片流进行更精细的访问，但目前您可以访问整个图库、仅相机胶卷或仅相机。请将您的增强建议提交至 http://bugreport.apple.com。

## 在 iPhone 和 iPad 上呈现选择器

图 8-1 展示了在 iPhone 和 iPad 上使用图库源呈现的图像选择器。`UIImagePickerController` 类设计为在类 iPhone 设备（左）上以模态方式呈现，或在平板（右）上以弹出框方式呈现。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_345_0.png)

图 8-1 核心图像选择器允许用户从媒体库中存储的照片中选择图像。

在类 iPhone 设备上，以模态方式呈现选择器。在 iPad 上，改为将选择器嵌入弹出框中。切勿将图像选择器推入现有导航栈。在旧版 iOS 上，这样做会在主导航栏下方创建第二个导航栏。在现代版 iOS 上，它会抛出一个讨厌的异常：“Pushing a navigation controller is not supported by the image picker”。

## 示例：选择图像

在最简单的用途中，图像选择器使用户能够浏览其图库并选择已存储的照片。示例 8-1 演示了如何创建和呈现选择器，以及检索用户选择的图像。在继续了解一般操作方法之前，您需要了解两个关键操作方法。

## 操作指南：向模拟器添加照片

在 Mac 上运行此示例之前，您可能希望填充模拟器的照片收藏。您可以通过两种方式执行此操作。首先，您可以从 Finder 将图像拖放到模拟器上。每张图像都会在 Mobile Safari 中打开，然后您可以长按并选择“存储图像”，将图像复制到您的照片图库中。

按您喜欢的方式设置好测试照片收藏后，导航到 Mac 主目录资源库中的 Application Support 文件夹。打开 iPhone Simulator 文件夹，然后打开您当前使用的 iOS 版本对应的文件夹（例如 7.0）。在其中，您会找到一个 Media 文件夹。Media 文件夹的路径如下所示：`/Users/(Your Account)/Library/Application Support/iPhone Simulator/(OS Version)/Media`。

将新填充的 Media 文件夹备份到方便的位置。创建备份可让您将来无需逐张重新添加照片即可恢复它。每次重置模拟器的内容与设置时，这些素材都会被删除。手头有一个可直接拖入并用于测试的文件夹，可以节省大量时间。

或者，购买一份 Ecamm 的 PhoneView（http://ecamm.com）。PhoneView 通过 Apple 文件连接（AFC）服务提供对设备 Media 文件夹的访问。连接 iPhone 或 iPad，启动该应用程序，然后将文件夹从 PhoneView 拖放到您的 Mac 上。确保在 PhoneView 偏好设置中勾选“显示整个磁盘”，以查看所有相关文件夹。

使用 PhoneView，将设备上的 DCIM、PhotoData 和 Photos 文件夹复制到您 Mac 上的某个文件夹。复制完成后，退出模拟器，并将复制的文件夹添加到 `~/Library/Application Support/iPhone Simulator/(OS Version)/Media` 目标位置。下次启动模拟器时，您的新媒体将在“照片”应用中等待您。

## 资源库模块

此示例使用资源库模块。请务必使用 `@import AssetsLibrary;` 将其添加到您的源文件中。

使用资源库听起来可能很复杂，但这样做是处理图像选择器的最佳实践，背后有充分的根本原因。图像选择器可能返回一个资源 URL，而不提供可直接使用的图像。示例 8-1 假定存在这种可能性，并提供了一种从资源库加载图像的方法（`loadImageFromAssetURL:into:`）。一个典型的 URL 如下所示：
`assets-library://asset/JPG701d-553F6592-43C9-45A0-BB51-28A726727436&ext=JPG`

此 URL 提供对媒体的直接访问。

幸运的是，Apple 现已解决一个极其恼人的资源库问题。过去，iOS 会请求用户许可使用其位置——用户经常会拒绝此类许可。应用会卡住，因为您无法强制系统再次询问。从 iOS 6 开始，提示信息会正确说明应用希望访问用户的照片而非位置，有望促使用户授予访问权限。通过查询该类的 `authorizationStatus` 来确定您的授权状态。您可以通过打开“设置”>“隐私”，并逐个应用更新基于服务的权限（如位置和照片访问），来重置这些已授予的权限。

不幸的是，自 iOS 7 初始版本起，Apple 在 iPad 上添加了一个与资源库授权相关的严重错误。如果您在弹出框中显示选择器，从权限请求返回时会发生崩溃。重启应用可解决该问题，但会提供糟糕的首次运行体验。一种变通方法是在显示弹出框之前请求资源库访问权限：

```objc
// Force authorization for asset library
[assetsLibrary enumerateGroupsWithTypes:ALAssetsGroupAll
    usingBlock:^(ALAssetsGroup *group, BOOL *stop) {
        // If authorized, catch the final iteration and display popover
        if (group == nil) {
            dispatch_async(dispatch_get_main_queue(), ^{
                popover = [[UIPopoverController alloc]
                    initWithContentViewController:
                    viewControllerToPresent];
                popover.delegate = self;
                [popover presentPopoverFromBarButtonItem:
                    self.navigationItem.rightBarButtonItem
                    permittedArrowDirections:
                    UIPopoverArrowDirectionAny
                    animated:YES];
            });
        }
        *stop = YES;
    } failureBlock:nil];
```

在解决了这些过程细节之后，下一节将介绍图像选择器本身。

## 呈现选择器

通过分配并初始化来创建图像选择器。接下来，将其源类型设置为图库（所有图像）或相机胶卷（拍摄的图像）。示例 8-1 设置照片图库源类型，允许用户浏览所有图库图像。

```objc
UIImagePickerController *picker = [[UIImagePickerController alloc] init];
picker.sourceType = UIImagePickerControllerSourceTypePhotoLibrary;
```

一个可选的编辑属性（`allowsEditing`）为交互式选择过程增加了一个步骤。启用后，它允许用户在完成选择之前缩放和构图所选图像。禁用时，任何媒体选择都会立即将控制权重定向到选择器生命周期的下一阶段。

请务必设置选择器的委托属性。委托属性遵循 `UINavigationControllerDelegate` 和 `UIImagePickerControllerDelegate` 协议；它在用户选择图像或取消选择后接收回调。将图像选择器控制器与弹出框一起使用时，还要声明 `UIPopoverControllerDelegate` 协议。

在类 iPhone 设备上工作时，始终以模态方式呈现选择器；在运行时检查活动设备。以下测试（iOS 3.2 及更高版本）在 iPhone 上运行时返回 true，在 iPad 上运行时返回 false：

```objc
#define IS_IPHONE (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPhone)
```

以下代码片段展示了图像选择器的典型呈现模式：

```objc
if (IS_IPHONE) {
    [self presentViewController:picker animated:YES completion:nil];
} else {
    if (popover) [popover dismissPopoverAnimated:NO];
    popover = [[UIPopoverController alloc]
               initWithContentViewController:picker];
    popover.delegate = self;
    [popover presentPopoverFromBarButtonItem:
     self.navigationItem.rightBarButtonItem
     permittedArrowDirections:UIPopoverArrowDirectionAny
     animated:YES];
}
```

## 处理委托回调

示例 8-1 考虑了以下三种可能的图像选择器回调场景：

- 用户已成功选择图像。
- 用户已点按“取消”（仅在模态呈现中可用）。
- 用户通过点按外部区域关闭了嵌入选择器的弹出框。

后两种情况很简单。对于模态呈现，关闭控制器。对于弹出框，移除任何持有该实例的本地引用。处理选择则需要更多工作。




选择器通过将自定义信息字典返回给其指定的委托来结束自身的生命周期。该信息字典包含与用户选择相关的键/值对。根据图像选择器的设置方式以及用户选择的媒体种类，该字典可能只包含其中少数几个键，也可能包含很多个键。

例如，当处理通过 Safari 拖入模拟器的图像时，预计只会看到媒体类型和引用 URL。而在设备上拍摄并通过选择器编辑过的图像，则可能包含此处列出的全部六个键：

-   **UIImagePickerControllerMediaType**——定义用户选择的媒体种类——通常是图像的 public.image 或影片的 public.movie。媒体类型定义在 Mobile Core Services 框架中。在此上下文中，媒体类型主要用于向系统剪贴板添加项目。

-   **UIImagePickerControllerCropRect**——以存储 CGRect 的 NSValue 形式返回用户所选的图像部分。

-   **UIImagePickerControllerOriginalImage**——提供一个包含原始（未编辑）图像内容的 UIImage 实例。

-   **UIImagePickerControllerEditedImage**——提供图像的编辑版本，其中包含用户所选的图片部分。返回的 UIImage 较小，尺寸适合设备屏幕。

-   **UIImagePickerControllerReferenceURL**——为所选资源指定一个文件系统 URL。无论用户是否裁剪或修剪过某个资源，该 URL 始终指向项目的原始版本。

-   **UIImagePickerControllerMediaMetadata**——提供在图像选择器内拍摄的照片的元数据。

配方 8-1 通过若干步骤，从信息字典的内容出发生成恢复后的图像。首先，它检查字典中是否包含编辑版本。如果没有找到，则访问原始图像。如果这也失败，它会获取引用 URL 并尝试通过资源库加载它。通常，在这些步骤结束时，应用程序会得到一个有效的图像实例可供使用。如果没有，它会记录一个错误并返回。

最后，在委托回调中结束工作之前，不要忘记关闭以模态方式呈现的控制器。

## 注意

就用户交互动物学而言，UIImagePickerController 是一头奶牛。它加载缓慢，会急切地消耗应用程序内存，还会花额外的时间反刍。在设计应用时请留意这些局限，不要试图去掀翻你的图像选择器。

### 配方 8-1 选择图像

```
#define IS_IPHONE (UI_USER_INTERFACE_IDIOM() == \
UIUserInterfaceIdiomPhone)

// Dismiss the picker
- (void)performDismiss
{
    if (IS_IPHONE)
    {
        [self dismissViewControllerAnimated:YES completion:nil];
    }
    else
    {
        [popover dismissPopoverAnimated:YES];
        popover = nil;
    }
}

// Present the picker
- (void)presentViewController:
(UIViewController *)viewControllerToPresent
{
    if (IS_IPHONE)
    {
        [self presentViewController:viewControllerToPresent
                           animated:YES completion:nil];
    }
    else
    {
        // Workaround to an Apple crasher when asking for asset
        // library authorization with a popover displayed
        ALAssetsLibrary * assetsLibrary =
        [[ALAssetsLibrary alloc] init];
        ALAuthorizationStatus authStatus;

        if (NSFoundationVersionNumber >
            NSFoundationVersionNumber_iOS_6_0)
        {
            authStatus = [ALAssetsLibrary authorizationStatus];
        }
        else
        {
            authStatus = ALAuthorizationStatusAuthorized;
        }

        if (authStatus == ALAuthorizationStatusAuthorized)
        {
            popover = [[UIPopoverController alloc]
                       initWithContentViewController:viewControllerToPresent];
            popover.delegate = self;
            [popover presentPopoverFromBarButtonItem:
            self.navigationItem.rightBarButtonItem
            permittedArrowDirections:UIPopoverArrowDirectionAny
```

```
animated:YES);
else if (authStatus == ALAuthorizationStatusNotDetermined)
{
    // Force authorization
    [assetsLibrary enumerateGroupsWithTypes:ALAssetsGroupAll
        usingBlock:^(ALAssetsGroup *group, BOOL *stop) {
        // If authorized, catch the final iteration
        // and display popover
        if (group == nil)
        {
            dispatch_async(dispatch_get_main_queue(), ^{
            popover = [[UIPopoverController alloc]
                initWithContentViewController:
                viewControllerToPresent];
            popover.delegate = self;
            [popover presentPopoverFromBarButtonItem:
                self.navigationItem.rightBarButtonItem
                permittedArrowDirections:
                UIPopoverArrowDirectionAny
                animated:YES];
            });
        }
    }
failureBlock:nil];
}
}
```

```
// Popover was dismissed
- (void)popoverControllerDidDismissPopover:
    (UIPopoverController *)aPopoverController
{
    popover = nil;
}
```

```
// Retrieve an image from an asset URL
- (void)loadImageFromAssetURL:(NSURL *)assetURL
    into:(UIImage **)image
{
    ALAssetsLibrary *library = [[ALAssetsLibrary alloc] init];
    ALAssetsLibraryAssetForURLResultBlock resultsBlock =
    ^(ALAsset *asset)
    {
        ALAssetRepresentation *assetRepresentation =
            [asset defaultRepresentation];
        CGImageRef cgImage =
```

```
[assetRepresentation CGImageWithOptions:nil];
CFRetain(cgImage); // Thanks, Oliver Drobnik
if (image) image = [UIImage imageWithCGImage:cgImage];
CFRelease(cgImage);
};
ALAssetsLibraryAccessFailureBlock failureBlock =
^(NSError * __strong error)
{
NSLog(@"Error retrieving asset from url: %@",
error.localizedFailureReason);
};
[library assetForURL:assetURL
resultBlock:resultsBlock failureBlock:failureBlock];
}
```

```
// Update image and for iPhone, dismiss the controller
-(void)imagePickerController:(UIImagePickerController *)picker
didFinishPickingMediaWithInfo:(NSDictionary *)info
{
```

```
// Use the edited image if available
__autoreleasing UIImage *image =
info[UIImagePickerControllerEditedImage];
```

```
// If not, grab the original image
if (!image)
{
image = info[UIImagePickerControllerOriginalImage];
```

```
// If still no luck, check for an asset URL
NSURL *assetURL = info[UIImagePickerControllerReferenceURL];
if (image && assetURL)
{
NSLog(@"Cannot retrieve an image from the selected item. Giving up.");
}
else if (!image)
{
// Retrieve the image from the asset library
[self loadImageFromAssetURL:assetURL into:&image];
}
```

```
// Display the image
if (image)
{
imageView.image = image;
```

```
if (IS_IPHONE)
{
[self performDismiss];
}
```

```
// iPhone-like devices only: dismiss the picker with cancel button
- (void)imagePickerControllerDidCancel:
(UIImagePickerController *)picker
{
    [self performDismiss];
}

- (void)pickImage
{
    if (popover) return;

    // Create and initialize the picker
    UIImagePickerController *picker =
    [[UIImagePickerController alloc] init];
    picker.sourceType =
    UIImagePickerControllerSourceTypePhotoLibrary;
    picker.allowsEditing = editSwitch.isOn;
    picker.delegate = self;

    [self presentViewController:picker];
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章对应的文件夹。

## 配方：拍摄照片

除了选择图片之外，图像选择器控制器还让你能够使用设备内置的摄像头拍摄照片。由于并非所有 iOS 设备都配备摄像头（特别是较旧的 iPod touch 和 iPad 设备），请先检查运行该应用程序的设备是否支持使用摄像头：

```
if ([UIImagePickerController isSourceTypeAvailable:
UIImagePickerControllerSourceTypeCamera]) ...
```

规则是这样的：绝不要为没有摄像头的设备提供基于摄像头的功能。尽管 iOS 7 只部署在已配备摄像头的设备上，但除了 Apple 之外没有人知道未来会发布什么硬件。尽管听起来不太可能，但 Apple 完全可能推出没有摄像头的新机型。在 Apple 另有说明之前，请假定即使在现代 iOS 版本下，也存在无摄像头系统的可能性。此外，请假定对于配备摄像头、但其来源已通过某种未来的系统设置被禁用的设备，该方法将准确报告其状态。





## 配置选择器

你可以通过与创建图片选择器相同的方式实例化摄像头的图像选择器版本。只需将源类型从图库或“相机胶卷”更改为相机：

```
picker.sourceType = UIImagePickerControllerSourceTypeCamera;
```

与其他模式一样，你可以通过设置 `allowsEditing` 属性来允许或禁止在拍照过程中进行图像编辑。

尽管使用 `UIImagePickerControllerSourceTypeCamera` 的设置方式与使用 `UIImagePickerControllerSourceTypePhotoLibrary` 的方式相同，但用户体验略有不同（见图 8-2）。相机选择器提供一个预览，该预览在用户轻点相机图标拍摄照片后显示。此预览允许用户重新拍摄照片或直接使用当前照片。一旦他们轻点“使用”，控制权就会传递给下一阶段。如果你已启用图像编辑，用户将能够编辑该图像。如果没有启用，控制权将移至委托对象中的标准“did finish picking”（完成选择）方法。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_354_0.png)

图 8-2 图像选择器控制器的相机版本为拍摄照片提供了独特的用户体验。

大多数现代设备都配备了多于一台相机。所有支持 iOS 7 的设备都同时配备了后置和前置相机。即使在支持 iOS 6 的设备中，也只有 iPhone 3GS 配备单台相机。将 `cameraDevice` 属性分配以选择你要使用的相机。后置相机始终是默认选项。

`isCameraDeviceAvailable:` 类方法用于查询特定相机设备是否可用。下面的代码片段检查前置相机是否可用，如果可用，则选择它：

```
if ( [UIImagePickerController isCameraDeviceAvailable:
UIImagePickerControllerCameraDeviceFront])
picker.cameraDevice = UIImagePickerControllerCameraDeviceFront;
```

以下是关于通过 `UIImagePickerController` 类可以访问的相机或若干相机的几个要点：

- 你可以通过使用 `isFlashAvailableForCameraDevice:` 类方法来查询设备使用闪光灯的能力。提供前置或后置设备常量。此方法对可用闪光灯返回 `YES`，否则返回 `NO`。

- 当相机支持闪光灯时，你可以将 `cameraFlashMode` 属性直接设置为自动（`UIImagePickerControllerCameraFlashModeAuto`，这是默认值）、始终使用（`UIImagePickerControllerCameraFlashModeOn`）或始终关闭（`UIImagePickerControllerCameraFlashModeOff`）。选择关闭将无论环境光照条件如何都禁用闪光灯。

- 通过设置 `cameraCaptureMode` 属性来选择照片和视频捕获。选择器默认为照片捕获模式。你可以使用 `availableCaptureModesForCameraDevice:` 来测试设备可用的模式。这返回一个 `NSNumber` 对象数组，其中每个对象都编码一种有效的捕获模式，即照片（`UIImagePickerControllerCameraCaptureModePhoto`）或视频（`UIImagePickerControllerCameraCaptureModeVideo`）。

### 显示图像

在处理照片时，请记住图像尺寸。拍摄的图片，特别是来自高分辨率相机的图片，即使在 Retina 显示屏时代也可能相当大。从前置视频相机捕获的图片使用较低质量的传感器，且尺寸小得多。

内容模式提供了在应用内显示大图像的解决方案。它们允许图像视图将其嵌入图像缩放至可用的屏幕空间。考虑使用以下模式之一：

- `UIViewContentModeScaleAspectFit` 模式确保整个图像以保留纵横比的方式显示。为了保持该纵横比，图像可能在侧面或上下填充空白矩形。

- `UIViewContentModeScaleAspectFill` 模式尽可能多地显示图像，同时填满整个视图。某些内容可能会被裁剪，以填充整个视图的边界。

## 将图像保存到相册

通过调用 `UIImageWriteToSavedPhotosAlbum()` 将拍摄的图像（实际上是任何 `UIImage` 实例）保存到相册。此函数接受四个参数。第一个是要保存的图像。第二个和第三个参数指定回调目标和方法（selector），通常是你主视图控制器和 `image:didFinishSavingWithError:contextInfo:`。第四个参数是一个可选的上下文指针。无论你使用什么方法（selector），它必须接受三个参数：一个图像、一个错误和一个指向传递的上下文信息的指针。

食谱 8-2 使用 `UIImageWriteToSavedPhotosAlbum()` 函数来演示如何拍摄新图像、允许用户编辑，然后将图像保存到相册。

### 配方 8-2 拍摄照片

```
// "Finished saving" callback method
- (void)image:(UIImage *)image
didFinishSavingWithError:(NSError *)error
contextInfo:(void *)contextInfo
{
    // Handle the end of the image write process
    if (error)
        NSLog(@"Error writing to photo album: %@", error.localizedFailureReason);
    else
        NSLog(@"Image written to photo album");
}

// Save the returned image
- (void)imagePickerController:(UIImagePickerController *)picker
didFinishPickingMediaWithInfo:(NSDictionary *)info
{
    // Use the edited image if available
    UIImage *image = info[UIImagePickerControllerEditedImage];

    // If not, grab the original image
    if (!image)
        image = info[UIImagePickerControllerOriginalImage];

    // If still no luck, check for an asset URL
    NSURL *assetURL = info[UIImagePickerControllerReferenceURL];
    if (image && assetURL)
        NSLog(@"Cannot retrieve an image from selected item. Giving up.");
    else if (image)
    {
        NSLog(@"Retrieving from Assets Library");
        [self loadImageFromAssetURL:assetURL into:self.image];
    }

    if (image)
    {
        // Save the image
        UIImageWriteToSavedPhotosAlbum(image, self,
            @selector(image:didFinishSavingWithError:contextInfo:),
            NULL);
        imageView.image = image;
    }

    [self performDismiss];
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    imageView = [[UIImageView alloc] init];
    imageView.contentMode = UIViewContentModeScaleAspectFit;
    [self.view addSubview:imageView];
    PREFERCONSTRAINTS(imageView);
    STRETCH_VIEW(self.view, imageView);

    // Only present the "Snap" option for camera-ready devices
    if ([UIImagePickerController isSourceTypeAvailable:
        UIImagePickerControllerSourceTypeCamera])
    {
        self.navigationItem.rightBarButtonItem =
            SYSBARBUTTON(UIBarButtonSystemItemCamera,
                @selector(snapImage));
    }

    // Set up title view with Edits ON/OFF
    editSwitch = [[UISwitch alloc] init];
    UILabel *editLabel =
        [[UILabel alloc] initWithFrame:CGRectMake(0, 40, 13)];
    editLabel.text = @"Edits";
    self.navigationItem.leftBarButtonItem =
        @[[UIBarButtonItem alloc] initWithCustomView:editLabel],
          [UIBarButtonItem alloc] initWithCustomView:editSwitch]];
}
```

### 获取此配方的代码

若要找到此食谱的完整示例项目，请让浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章的文件夹。

## 配方：录制视频

即使在 iOS 7 上相机普及的时代，也要谨慎对待不仅相机是否存在，还包括各设备提供的相机类型。在录制视频时，你的应用程序应检查设备是否支持基于相机的视频录制。

这是一个两步过程。仅检查是否有相机是不够的，例如第一代和 3G iPhone 上的相机（相比之下，早期的 iPad 和 iPod touch 型号出厂时没有相机）。只有 3GS 及更新型号才提供了视频录制功能，并且无论如何不太可能，未来的型号可能会在没有相机或只有静态相机的情况下出厂。

这意味着你执行两项检查：首先，相机可用；其次，可用的捕获类型包括视频。此方法返回一个布尔值，指示运行应用程序的设备是否准备好录制视频：

```
- (BOOL)videoRecordingIsAvailable
{
    // The source type must be available
    if (![UIImagePickerController isSourceTypeAvailable:
        UIImagePickerControllerSourceTypeCamera])
        return NO;

    // And the media type must include the movie type
    NSArray *mediaTypes = [UIImagePickerController
        availableMediaTypesForSourceType:
        UIImagePickerControllerSourceTypeCamera];
    return [mediaTypes containsObject:(NSString *)kUTTypeMovie];
}
```

此方法在可用媒体类型查询结果中搜索电影类型（`kUTTypeMovie`，也称为 `public.movie`）。统一类型标识符（UTIs）是标识图像、电影和数据等常见文件格式的抽象类型的字符串。第 11 章“文档和数据共享”中将进一步详细讨论 UTIs。这些类型定义在 Mobile Core Services 模块中。确保在源文件中导入该模块：

```
@import MobileCoreServices;
```

### 创建视频录制选择器

录制视频与使用相机拍摄静态图像几乎相同。食谱 8-3 分配并初始化一个新的图像选择器，设置其委托对象，并将其显示出来：



```objc
UIImagePickerController *picker =
    [[UIImagePickerController alloc] init];
picker.sourceType = UIImagePickerControllerSourceTypeCamera;
picker.videoQuality = UIImagePickerControllerQualityTypeMedium;
picker.mediaTypes = @[(NSString *)kUTTypeMovie]; // public.movie
picker.delegate = self;
```

选择你想要录制的视频质量。随着质量提高，每秒存储的数据量增加。从高质量（UIImagePickerControllerQualityTypeHigh）、中质量（UIImagePickerControllerQualityTypeMedium）、低质量（UIImagePickerControllerQualityTypeLow）或 VGA（UIImagePickerControllerQualityType640x480）中选择。

与图像选择一样，视频版本允许你设置 allowsEditing 属性，如示例 8-5 中所述。

### 保存视频

视频选择器返回的 info 字典包含一个 UIImagePickerControllerMediaURL 键。此媒体 URL 指向捕获的视频，该视频存储在应用沙盒内的临时文件夹中。使用 UISaveVideoAtPathToSavedPhotosAlbum() 函数将视频存储到你的资料库。

此保存方法接受四个参数：要添加到资料库的视频路径、回调目标、一个带三个参数的 selector（基本上与图像保存回调期间使用的 selector 相同），以及一个可选的上下文。保存方法在完成其工作后使用该 selector 调用目标，让你可以检查是否成功。

### 示例 8-3 录制视频

```objc
- (void)video:(NSString *)videoPath
    didFinishSavingWithError:(NSError *)error
    contextInfo:(void *)contextInfo
{
    if (!error) {
        self.title = @"Saved!";
    } else {
        NSLog(@"Error saving video: %@",
            error.localizedFailureReason);
    }
}

- (void)saveVideo:(NSURL *)mediaURL
{
    // check if video is compatible with album
    BOOL compatible =
        UIVideoAtPathIsCompatibleWithSavedPhotosAlbum(
            mediaURL.path);

    // save
    if (compatible) {
        UISaveVideoAtPathToSavedPhotosAlbum(
            mediaURL.path, self,
            @selector(video:didFinishSavingWithError:contextInfo:),
            NULL);
    }
}

- (void)imagePickerController:(UIImagePickerController *)picker
    didFinishPickingMediaWithInfo:(NSDictionary *)info
{
    [self performDismiss];
    // Save the video
    NSURL *mediaURL =
        info[UIImagePickerControllerMediaURL];
    [self saveVideo:mediaURL];
}

- (void)recordVideo
{
    if (popover) return;
    self.title = nil;
    // Create and initialize the picker
    UIImagePickerController *picker =
        [[UIImagePickerController alloc] init];
    picker.sourceType = UIImagePickerControllerSourceTypeCamera;
    picker.videoQuality = UIImagePickerControllerQualityTypeMedium;
    picker.mediaTypes = @[(NSString *)kUTTypeMovie];
    picker.delegate = self;
    [self presentViewController:picker
                      animated:YES
                    completion:nil];
}
```

### 获取此示例的代码

要查找此示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并转到第 8 章的文件夹。

## 示例：使用媒体播放器播放视频

MPMoviePlayerViewController 和 MPMoviePlayerController 类简化了应用中的视频显示。作为媒体播放器框架的一部分，这些类允许你将视频嵌入视图，或以全屏方式播放电影。使用图 8-3 中所示的现成功能齐全的视频播放器，你几乎只需提供一个内容 URL。

播放器提供“完成”按钮、时间拖动条、宽高比控制和播放控制，以及底层的视频呈现。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_361_0.png)

图 8-3 媒体播放器框架简化了为应用添加视频播放的功能。

此类支持设备外流式视频以及固定大小的本地资源。支持的视频标准包括 H.264 Baseline Profile Level 3.0 视频（最高 640x480，30fps）和 MPEG-4 Part 2 视频（Simple Profile）。大多数扩展名为 .mov、.mp4、.m4v 和 .3gp 的文件都可以播放。音频支持包括 AAC-LC 音频（最高 48KHz）和 MP3（MPEG-1 Audio Layer 3，最高 48KHz）立体声。

示例 8-4 在示例 8-3 中介绍的视频录制基础上构建。它通过在每次录制后将导航栏中的“相机”按钮切换为“播放”按钮，添加了播放功能。视频播放完成后，按钮恢复为“相机”。此示例不会将任何视频保存到资料库，因此你可以录制、播放、录制、播放，无限循环。

图像选择器提供一个媒体 URL，这就是建立播放器所需的一切。示例 8-4 实例化一个新播放器并设置两个属性。第一个属性启用 AirPlay，让你可以将录制的视频流式传输到支持 AirPlay 的接收器，如 Apple TV，或商业应用如 Reflector (http://reflectorapp.com)。第二个属性将播放样式设置为全屏显示视频。然后它呈现电影。

这两个电影播放器类由一个可呈现的视图控制器和实际播放器控制器组成，视图控制器将其作为属性持有。这就是为什么示例 8-4 如此频繁地提及 player.moviePlayer。视图控制器类相当小且易于启动。真正的工作在播放器控制器中进行。

电影播放器使用通知而非委托与应用通信。你订阅这些通知，以确定电影何时开始播放、何时结束以及何时更改状态（如暂停/播放）。示例 8-4 监听两个通知：电影变为可播放时以及电影结束时。

电影加载后且其状态变为可播放时，示例 8-4 开始播放。电影以全屏显示并继续播放，直到用户点击“完成”或电影结束。无论哪种情况，播放器都会生成结束通知。此时，应用返回录制模式，显示其“相机”按钮，以允许用户录制下一个视频序列。

此示例演示了在 iOS 中播放视频的基础知识。你并不局限于自己录制的视频。电影播放器控制器对其视频来源不作限制。你可以将内容 URL 设置为存储在沙盒中的文件，甚至可以将其指向互联网上兼容的资源。

### 注意

> 如果你的电影播放器打开后立即关闭，请检查你的 URL 以确保它们有效。不要忘记本地文件 URL 需要使用 fileURLWithPath:，而远程 URL 可以使用 URLWithString:。

### 示例 8-4 视频播放

```objc
#define SYSARBUTTON(ITEM, SELECTOR) \
    [[UIBarButtonItem alloc] \
        initWithBarButtonSystemItem:ITEM \
        target:self \
        action:SELECTOR]

- (void)playMovie
{
    // Prepare movie player and play
    MPMoviePlayerViewController *player =
        [[MPMoviePlayerViewController alloc]
            initWithContentURL:mediaURL];
    player.moviePlayer.allowsAirPlay = YES;
    player.moviePlayer.controlStyle = MPMovieControlStylePullScreen;
    [self.navigationController
        presentMoviePlayerViewControllerAnimated:player];

    // Handle the end of movie playback
    [[NSNotificationCenter defaultCenter]
        addObserverForName:MPMoviePlayerPlaybackDidFinishNotification
        object:player.moviePlayer
        queue:[NSOperationQueue mainQueue]
        usingBlock:^(NSNotification *notification) {
            // Return to recording mode
            self.navigationItem.rightBarButtonItem =
                SYSARBUTTON(UIBarButtonSystemItemCamera,
                    @selector(recordVideo));

            // Stop listening to movie notifications
            [[NSNotificationCenter defaultCenter]
                removeObserver:self];
        }];

    // Wait for the movie to load and become playable
    [[NSNotificationCenter defaultCenter]
        addObserverForName:MPMoviePlayerLoadStateDidChangeNotification
        object:player.moviePlayer
        queue:[NSOperationQueue mainQueue]
        usingBlock:^(NSNotification *notification) {
            // When the movie sets the playable flag, start playback
            if ((player.moviePlayer.loadState &
                    MPMovieLoadStatePlayable) != 0) {
                [player.moviePlayer performSelector:@selector(play)
                    withObject:nil afterDelay:0.0f];
            }
        }];
}

// After recording any content, allow the user to play it
- (void)imagePickerController:(UIImagePickerController *)picker
    didFinishPickingMediaWithInfo:(NSDictionary *)info
{
    [self performDismiss];

    // recover video URL
    mediaURL = info[UIImagePickerControllerMediaURL];
    self.navigationItem.rightBarButtonItem =
        SYSARBUTTON(UIBarButtonSystemItemPlay,
            @selector(playMovie));
}
```

### 获取此示例的代码

要查找此示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并转到第 8 章的文件夹。

## 示例：编辑视频

为视频源启用图像选择器的 allowsEditing 属性会激活你在内置“照片”应用中见过的黄色编辑条。（拖动任一侧的手柄即可看到它们的效果。）在捕获过程的编辑步骤中，用户拖动拖动轨道的两端来选择他们想要使用的视频范围。





令人意外的是，选择器本身并不会裁剪视频。相反，它会在 info 字典中返回四个条目：

-   `UIImagePickerControllerMediaURL`
-   `UIImagePickerControllerMediaType`
-   `_UIImagePickerControllerVideoEditingStart`
-   `_UIImagePickerControllerVideoEditingEnd`

媒体 URL 指向未裁剪的视频，该视频存储在沙盒内的一个临时文件夹中。视频的起点和终点是 NSNumber，其中包含用户使用那些黄色编辑条所选定的偏移量。媒体类型是 public.movie。

如果你把视频保存到资料库（如配方 8-3 所示），它保存的是未经编辑的版本，这既不是你的用户所期望的，也不是你想要的。iOS SDK 提供了两种编辑视频的方式。配方 8-5 演示了如何使用 AV Foundation 框架来响应视频图像选择器返回的编辑请求。配方 8-6 向你展示如何从资料库中选取视频，并使用 UIVideoEditorController 进行编辑。

## AV Foundation 与 Core Media

本配方需要访问两个非常专门的模块。AV Foundation 模块提供了一个支持媒体处理的 Objective-C 接口。Core Media 使用底层的 C 接口来描述媒体属性。二者结合起来，提供了 Mac 上 QuickTime 媒体体验的 iOS 版本。请在本配方的源文件中导入这两个模块。

配方 8-5 首先从图像选择器的 info 字典中取回媒体 URL。该 URL 指向图像选择器在沙盒中创建的临时文件。配方会据此创建一个新的 AV 资源 URL。接下来，它创建导出范围，即视频中应当被保存到资料库的那些时间点。它通过 Core Media 的 CMTimeRange 结构来完成，用 info 字典中的起始时间和结束时间来构建它。CMTimeMakeWithSeconds() 函数接受两个参数：一个时间和一个比例因子。本配方使用因子 1，从而保留精确的时间。

导出会话允许你的应用把数据重新保存回文件系统。该会话并不会把视频保存到资料库；那是另一个独立的步骤。会话会把裁剪后的视频导出到沙盒 tmp 文件夹中的一个本地文件，与最初拍摄的视频放在一起。要创建导出会话，先分配它，然后设置其资源和质量。

配方 8-5 把裁剪后的视频保存到一个新路径。这个路径与它读取的路径完全相同，只是在核心文件名后加了“-trimmed”。导出会话使用这个路径来设置其输出 URL，使用导出范围来指定要包含的时间区间，并选择 QuickTime 电影作为输出文件类型。这样它就可以开始处理视频了。导出会话会异步执行文件导出，使用所传入资源（asset）的属性和内容。

当裁剪后的影片完成时，把它保存到中央媒体资料库。配方 8-5 在导出会话的完成块中完成这一操作。

### 配方 8-5 使用 AV Foundation 裁剪视频

```
-(void)trimVideo:(NSDictionary *)info
{
    // retrieve video URL
    NSURL *mediaURL =
    info[UIImagePickerControllerMediaURL];
    AVURLAsset *asset =
    [AVURLAsset URLAssetWithURL:mediaURL options:nil];  //
    // Create the export range
    CMTime startTime =
    CMTimeMakeWithSeconds(6, 1);
    CMTime endTime =
    CMTimeMakeWithSeconds(editingEnd, 1);
    CMTimeRange exportRange =
    CMTimeRangeFromTimeToTime(startTime, endTime);
    // Create a trimmed version URL: file:originalpath-trimmed.mov
    NSString *urlPath = mediaURL.path;
    NSString *extension = urlPath.pathExtension;
    NSString *base = [urlPath stringByDeletingPathExtension];
    NSString *newPath = [NSString stringWithFormat:
    @"%@-trimmed.%@", base, extension];
    NSURL *fileURL = [NSURL fileURLWithPath:newPath];
    // Establish an export session
    AVAssetExportSession *session =
    [[AVAssetExportSession alloc]
    initWithAsset:asset
    presetName:AVAssetExportPresetMediumQuality];
    session.outputURL = fileURL;
    session.outputFileType = AVFileTypeQuickTimeMovie;
    session.timeRange = exportRange;
    // Perform the export
    [session exportAsynchronouslyWithCompletionHandler:^{
    if (session.status ==
    AVAssetExportSessionStatusCompleted)
    {
    [self saveVideo:fileURL];
    } else if (session.status ==
    AVAssetExportSessionStatusFailed)
    NSLog(@"AV export session failed");
    else
    NSLog(@"Export session status: %d", session.status);
}];
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中打开 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章对应的文件夹。

## 配方：选取与编辑视频

如配方 8-6 所示，你可以使用图像选择器类来选择视频，也可以用它来选择图像。所需的只是对媒体类型属性稍作修改。像平常一样把选择器的源类型设置为照片资料库或已保存的照片相册，但要限制 media types 属性。下面的代码片段展示了如何设置媒体类型，以请求一个只呈现视频资源的选择器：

```
picker.sourceType = UIImagePickerControllerSourceTypePhotoLibrary;
picker.mediaTypes = @[(NSString *)kUTTypeMovie];
```

一旦用户选中一个视频，配方 8-6 便进入编辑模式。务必检查该视频资源是否可以被修改。调用 UIImagePickerController 的类方法 canEditVideoAtPath:。它返回一个布尔值，指示该视频是否与编辑控制器兼容：

```
if ([UIImagePickerController canEditVideoAtPath:vpath]) ...
```

如果兼容，就分配一个新的视频编辑器。UIVideoEditorController 类提供了一个系统提供的界面，允许用户交互式地裁剪视频。设置它的 delegate 和 videoPath 属性，然后将其呈现出来。（这个类也可以通过 videoQuality 属性把数据重新编码为较低的质量。）

编辑器使用一组委托回调，它们与 UIImagePickerController 类所用的回调相似但并不完全相同。回调包括处理成功、失败和用户取消的方法：

-   videoEditorController:didSaveEditedVideoToPath:
-   videoEditorController:didFailWithError:
-   videoEditorControllerDidCancel:

只有当用户在视频编辑器内点击“取消”按钮时才会发生取消。点击弹出框（popover）外部会关闭编辑器，但不会调用回调。对于取消和失败两种情况，配方 8-6 都会通过重置其界面来响应，从而允许用户选取另一个视频。

当用户完成视频编辑并点击“使用”时，会触发成功回调。控制器会把裁剪后的视频保存到一个临时路径，并调用 did-save 方法。不要把这个“保存”与把项目存储到你的照片资料库混为一谈；这个路径位于应用沙盒的 tmp 文件夹中。如果你不对这些数据做任何处理，iOS 会在设备下次重启时删除它。越过这一步之后，配方 8-6 会提供一个按钮，使用配方 8-3 中介绍的保存到资料库功能，把裁剪后的数据保存到共享的 iOS 照片相册中。

### 配方 8-6 使用视频编辑控制器

```
// The edited video is now stored in the local tmp folder
// (void)videoEditorController:(UIVideoEditorController *)editor
// didSaveEditedVideoToPath:(NSString *)editedVideoPath
{
    [self performDismiss];

    // Update the working URL and present the Save button
    mediaURL = [NSURL URLWithString:editedVideoPath];
    self.navigationItem.leftBarButtonItem =
        BARBUTTON(@"Save", @selector(saveVideo));
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Pick", @selector(pickVideo));
}
```

```
// Handle failed edit
// (void)videoEditorController:(UIVideoEditorController *)editor
// didFailWithError:(NSError *)error
{
    [self performDismiss];
    mediaURL = nil;
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Pick", @selector(pickVideo));
    self.navigationItem.leftBarButtonItem = nil;
    NSLog(@"Video edit failed: %@", error.localizedFailureReason);
}
```

```
// Handle cancel by returning to Pick state
// (void)videoEditorControllerDidCancel:
// (UIVideoEditorController *)editor
{
    [self performDismiss];
    mediaURL = nil;
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Pick", @selector(pickVideo));
    self.navigationItem.leftBarButtonItem = nil;
}
```





// 允许用户使用视频编辑器编辑媒体
- (void)editVideo
{
    if ([UIImageVideoEditorController canEditVideoAtPath:mediaURL.path])
    {
        self.title = @"Cannot Edit Video";
        self.navigationItem.rightBarButtonItem =
            BARBUTTON(@"Pick", @selector(pickVideo));
        return;
    }
}
UIImageVideoEditorController *editor =
    [[UIImageVideoEditorController alloc] init];
editor.videoPath = mediaURL.path;
editor.delegate = self;
[self presentViewController:editor];
}

// 用户已选择视频。提供编辑按钮。
- (void)imagePickerController:(UIImagePickerController *)picker
    didFinishPickingMediaWithInfo:(NSDictionary *)info
{
    [self performDismissal];

    // 存储视频 URL 并显示“编辑”按钮
    mediaURL = info[UIImagePickerControllerMediaURL];
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Edit", @selector(editMedia));
}

### 获取本配方的代码

若要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章的文件夹。

## 配方：通过电子邮件发送图片

Message UI 框架允许用户在应用程序内撰写电子邮件和短信。与访问相机和图片选择器类似，首先检查用户设备是否已启用这些服务。一个简单的测试即可确定邮件是否已启用：

```
[MFMailComposeViewController canSendMail]
```

当邮件功能启用时，用户可以通过 MFMailComposeViewController 的实例发送照片。短信则通过 MFMessageComposeViewController 的实例发送。

食谱 8-7 使用此撰写类创建一个包含用户拍摄照片的新邮件项。邮件撰写控制器在 iPhone 系列和 iPad 上作为模态呈现的客户端运行效果最佳。你的主视图控制器呈现它，并通过委托回调等待结果。

## 创建消息内容

撰写控制器的属性允许你以编程方式构建消息，包括收件人/抄送/密送和附件。食谱 8-7 演示了创建一个带有附件的简单 HTML 消息。属性几乎总是可选的。通过 setSubject: 和 setMessageBody: 定义主题和正文内容。每种方法都接受字符串作为参数。

如果“收件人”未赋值，用户将看到一个未指定收件人的消息。想要预填此字段的情况包括添加呼叫功能，如“报告错误”或“向开发人员发送反馈”，或者当你在设置中允许用户选择首选收件人时。

创建附件需要稍多一些工作。要添加附件，你需要提供邮件客户端预期的所有文件组件。提供数据（通过 NSData 对象）、MIME 类型（字符串）和文件名（另一个字符串）。使用 UIImagePNGRepresentation() 函数获取图像数据。此函数可能需要一些时间来工作，因此请预期消息视图出现前会有轻微延迟。

此食谱使用硬编码的 MIME 类型 image/jpeg。如果你想发送其他数据类型，可以通过常见的文件扩展名向 iOS 查询 MIME 类型。使用在移动核心服务框架中定义的 UTTypeCopyPreferredTagWithClass()，如下面的方法所示：

```
#import <MobileCoreServices/UTType.h>
- (NSString *)mimeTypeForExtension:(NSString *)ext
{
    // 请求文件扩展名的 UTI
    CFStringRef uti = UTTypeCreatePreferredIdentifierForTag(
        kUTTagClassFilenameExtension,
        (__bridge CFStringRef)ext, NULL);
    if (!uti) return nil;

    // 请求该 UTI 的 MIME 文件类型，
    // 对于无法识别的 MIME 类型可能返回 nil
    NSString *mimeType = (__bridge_transfer NSString *)
    UTTypeCopyPreferredTagWithClass(uti, kUTTagClassMIMEType);
    CFRelease(uti);
    return mimeType;
}
```

此方法根据传入的文件扩展名返回标准 MIME 类型，例如
.jpg、.png、.txt、.html 等。请务必测试该方法是否返回 nil，因为
iOS 内置的扩展名-MIME 类型匹配知识库是有限的。或者，
在互联网上搜索正确的 MIME 表示形式，并手动将它们添加到你的项目中。

电子邮件使用你指定的文件名来命名你发送的传输数据。你可以使用任何你喜欢的名字。这里，名字被设置为 pickerimage.jpg。因为只是在发送数据，你发送的内容和你分配的名字之间没有真正的联系：

```
[mvc addAttachmentData:UIImagePNGRepresentation(image)
mimeType:@"image/jpeg" filename:@"pickerimage.jpg"];
```

## 注意

当你使用 iOS 邮件撰写器时，附件会出现在发送邮件的末尾。苹果
没有提供在 HTML 文本流程中嵌入图像的方法。这是由于苹果和微软
表示方式的差异所致。

### 配方 8-7 通过电子邮件发送图片

```
- (void)mailComposeController:
(MFMailComposeViewController *)controller
didFinishWithResult:(MFMailComposeResult)result
error:(NSError *)error
{
    // 完成撰写器细节
    [self performDismissal];
    switch (result)
    {
    case MFMailComposeResultCancelled:
        NSLog(@"Mail was cancelled");
        break;
    case MFMailComposeResultFailed:
        NSLog(@"Mail failed");
        break;
    case MFMailComposeResultSaved:
        NSLog(@"Mail was saved");
        break;
    case MFMailComposeResultSent:
        NSLog(@"Mail was sent");
        break;
    default:
        break;
    }
}

- (void)sendImage
{
    UIImage *image = imageView.image;
    if (!image) return;

    // 自定义电子邮件
    MFMailComposeViewController *mvc =
    [[MFMailComposeViewController alloc] init];
    mvc.mailComposeDelegate = self;

    // 设置主题
    [mvc setSubject:@"Here's a great photo!"];

    // 创建预填的正文
    NSString *body = @"<h1>Look this out!</h1>
<p>I snapped this image from the
<code>UIImagePickerController</code>.</p>";
    [mvc setMessageBody:body isHTML:YES];

    // 添加附件
    [mvc addAttachmentData:UIImageJPEGRepresentation(image, 1.0f)
    mimeType:@"image/jpeg" filename:@"pickerImage.jpg"];

    // 显示邮件撰写控制器
    [self presentViewController:mvc animated:YES completion:nil];
}
```

### 获取本配方的代码

若要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章的文件夹。

## 配方：发送短信

从应用程序发送短信比发送电子邮件更容易。该特定控制器如图 8-4 所示。与邮件一样，首先确保该 iOS 设备上存在此功能并声明 MFMessageComposeViewControllerDelegate 协议：

```
[MFMessageComposeViewController canSendText];
```

通过监听 MFMessageComposeViewControllerTextMessageAvailabilityDidChangeNotification 通知来监控短信支持的可用性，这可能会随时间变化。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_372_0.png)

图 8-4 消息撰写视图控制器。

食谱 8-8 创建新控制器并设置其 messageComposeDelegate 和正文。如果你知道预期的收件人，可以通过传递电话号码字符串数组来预填该字段。按你喜欢的方式显示控制器并等待委托回调，在那里将其关闭。

在 iOS 7 中，消息撰写器现在支持附件。在添加你的附件之前，务必使用 MFMessageComposeViewController 类方法 canSendAttachments 检查可用性。食谱 8-8 在支持的情况下向消息中添加图像。

### 配方 8-8 发送短信

```
- (void)messageComposeViewController:
(MFMessageComposeViewController *)controller
didFinishWithResult:(MFMessageComposeResult)result
{
    [self performDismissal];
    switch (result) {
    case MFMessageComposeResultCancelled:
        NSLog(@"Message was cancelled");
        break;
    case MFMessageComposeResultFailed:
        NSLog(@"Message failed");
        break;
    case MFMessageComposeResultSent:
        NSLog(@"Message was sent");
        break;
    default:
        break;
    }
}

-(void)sendMessage
{
    MFMessageComposeViewController *mvc =
    [[MFMessageComposeViewController alloc] init];
    mvc.messageComposeDelegate = self;

    if ([MFMessageComposeViewController canSendAttachments])
    {
        [mvc addAttachmentData:
        UIImagePNGRepresentation([UIImage
        imageNamed:@"BookCover"])
        typeIdentifier:@"png" filename:@"BookCover.png"];
    }

    mvc.body = @"I'm reading the iOS Developer's Cookbook";
    [self presentViewController:mvc];
}

-(void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    if ([MFMessageComposeViewController canSendText])
    self.navigationItem.rightBarButtonItem =
    BARBUTTON(@"Send", @selector(sendMessage));

    else
    self.title = @"Cannot send texts";
}
```

### 获取本配方的代码

若要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章的文件夹。




## 配方：发布社交更新

Social 框架提供了一个统一 API，用于将应用与社交网络服务集成。该框架目前支持 Facebook、Twitter，以及中国的新浪微博和腾讯微博。与邮件和消息一样，首先测试你想要支持的服务类型是否受支持：

```
[SLComposeViewController isAvailableForServiceType:SLServiceTypeFacebook]
```

如果受支持，你可以为该服务创建一个编写视图控制器：

```
SLComposeViewController *fbController = [SLComposeViewController composeViewControllerForServiceType:SLServiceTypeFacebook];
```

你可以使用图像、URL 和初始文本自定义控制器。配方 8-9 演示了创建图 8-5 所示界面的步骤。

注意

在 iOS 6 中引入 SLComposeViewController 后，iOS 5 中引入的原始 TWTweetComposeViewController 已被弃用。虽然 API 几乎相同，但已弃用版本有一些值得避免的怪癖。需要 Twitter 分享时，请使用 SLComposeViewController 变体。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_374_0.png)

图 8-5 编写 Twitter 消息。

### 配方 8-9 发布社交更新

```
- (void)postSocial:(NSString *)serviceType
{
    // Establish the controller
    SLComposeViewController *controller = [SLComposeViewController
        composeViewControllerForServiceType:serviceType];

    // Add text and an image
    [controller addImage:[UIImage imageNamed:@"*BookCover*"]];
    [controller setInitialText:
        @"I'm reading the iOS Developer's Cookbook"];

    // Define the completion handler
    controller.completionHandler =
        ^(SLComposeViewControllerResult result) {
            switch (result)
            {
                case SLComposeViewControllerResultCancelled:
                    NSLog(@"Cancelled");
                    break;
                case SLComposeViewControllerResultDone:
                    NSLog(@"Posted");
                    break;
                default:
                    break;
            }
        };

    // Present the controller
    [self presentViewController:controller];

}

- (void)postToFacebook
{
    [self postSocial:SLServiceTypeFacebook];
}

- (void)postToTwitter
{
    [self postSocial:SLServiceTypeTwitter];
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];
    if ([SLComposeViewController
        isAvailableForServiceType:SLServiceTypeFacebook])
        self.navigationItem.leftBarButtonItem =
        BARBUTTON(@"Facebook", @selector(postToFacebook));
    if ([SLComposeViewController
        isAvailableForServiceType:SLServiceTypeTwitter])
        self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Twitter", @selector(postToTwitter));
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 8 章对应的文件夹。

## 数据共享与查看

前面的配方展示了通过电子邮件、短信和特定社交网络共享信息的个性化方法。iOS 提供了控制器，可简化大得多的数据类型和共享目标集合的数据共享与查看。UIActivityViewController 集中了数据共享，包括许多内置活动，如电子邮件、社交分享、打印等，以及将控制器扩展到你自己的自定义活动的能力。QLPreviewController 允许查看你的应用本身可能无法处理的多种类型的数据。第 11 章将全面介绍这两个类。

## 总结

本章介绍了一些现成的控制器，你可以准备并呈现它们以获得良好效果。系统提供的控制器简化了诸如发推和发送电子邮件等常见任务的编程。关于你刚才遇到的配方，这里有几点临别想法：

-   你可以自己实现其中一些控制器的版本，但何必麻烦呢？系统提供的控制器是少数情况，在这些情况下，强制实施你自己的设计要让位于跨应用用户体验的一致性。当用户发送电子邮件时，他或她期望电子邮件撰写界面看起来基本相同，无论使用哪个应用。尽管利用 Apple 系统服务来发送邮件、发推以及与系统媒体库交互。

-   图像选择器控制器已经发展得有点像弗兰肯类。它早该得到适当的刷新和重新设计。从细粒度控制来源到减少内存开销，这个类值得 Apple 给予一些关爱。现在许多优秀的媒体处理类已经迁移到 iOS，我们很想看到它与 AV Foundation、Core Media 和其他关键技术的更好集成——而且不仅仅是通过可视化控制器。尽管保护用户隐私至关重要，但如果库能开放更灵活的一系列 API（当然，需用户主导的权限），那就太好了。

-   Social 框架能做的远不止发布 Facebook 更新和推文。该类允许你使用适当的安全性提交经过身份验证和未经身份验证的服务请求。将 Accounts 框架与 Social 一起使用，可检索登录信息以发出带凭据的请求。

# 创建和管理表格视图

表格提供了一种基于滚动列表的交互类，特别适合小型 GUI 元素。许多随 iPhone 和 iPod touch 原生提供的应用都以基于表格的导航为中心，包括通讯录、设置和 iPod。在这些较小的 iOS 设备上，有限的屏幕尺寸使得使用表格——具有滚动和单项选择功能——成为以简单、易于操作的形式传递信息和内容的理想方式。在较大的 iPad 上，表格与更大的详细信息展示集成，在分屏视图控制器中发挥重要作用。本章将介绍 iOS 表格的工作原理、作为开发者你可以使用哪些类型的表格，以及如何在你自己的程序中使用表格功能。

## iOS 表格

标准 iOS 表格由单个单元格组成的简单垂直滚动列表构成。用户可以上下滚动或快速滑动，直到找到要交互的项目。在 iOS 上，表格无处不在。几个内置 iOS 应用完全基于表格视图，它们也构成了众多第三方应用的核心。

你在 iOS 中看到的大多数表格都使用 UITableView 构建，并通过其委托和数据源协议提供的选项进行自定义。除了提供最通用表格实现的标准单元格滚动列表外，你还可以创建具有自定义图形、背景、标签等的专用表格。

专用表格包括你在“设置”应用中看到的那种表格，其白色单元格位于灰色背景上；带分区和索引的表格，例如“通讯录”应用中使用的表格；以及相关类别的滚轮式表格，例如用于设置预约日期和闹钟的表格。此外，当你需要超越表格及其滚动列表，转向更类似网格的展示时，可以使用相关类——集合视图，第 10 章“集合视图”将介绍它们。

无论使用哪种类型的表格，它们的工作方式大体相同。表格围绕模型-视图-控制器（MVC）范式构建。它们呈现由数据源提供的单元格，并通过调用明确定义的委托方法来响应用户交互。

数据源按需为类提供有关表格内容的信息。它表示底层数据模型，并在该模型与表格视图之间进行协调。数据源告诉表格其结构。例如，它指定使用多少个分区以及每个分区包含多少个项目。数据源按需提供各个表格单元格，并用与每个单元格在表格中的位置相匹配的模型数据填充这些单元格。

数据源表达表格的模型；委托充当控制器。委托管理用户交互，使应用能够响应表格选择的变化和用户主导的编辑。例如，用户可能点按新单元格以选择它、将单元格重新排序到新位置，或添加和删除单元格。委托监视这些用户交互请求，通过允许或不允许它们来做出反应，并在成功操作后更新数据模型。

视图、数据源和委托协同工作，表达一种 MVC 开发模式。这种模式并不限于表格视图。你会看到这种视图/数据源/委托方法用于许多关键的 iOS 类。选择器视图、集合视图和页面视图控制器都使用数据源和委托。

## 委托

表格视图数据源和委托是委托的示例，即将特定活动和信息的职责分配给次级对象。几个 UIKit 类使用委托来响应用户交互并提供内容。例如，当你设置表格的委托时，你告诉它将任何交互消息传递出去，并让该委托负责处理它们。

表格视图是委托的一个很好的例子。当用户点按表格行时，UITableView 实例没有内置方式来响应该点按。该类是通用的，并且不为点按提供原生语义。相反，它会咨询其委托——通常是视图控制器类——并传递选择更改。你在与 Apple 创建表格类完全分离的时间点赋予该点按含义。委托允许创建没有明确含义的类，同时确保可以稍后添加特定于应用的处理程序。

UITableView 委托方法 tableView:didSelectRowAtIndexPath: 提供了一个典型的委托示例。委托对象定义此方法，并指定应用应如何响应用户发起的选择更改。你可以显示菜单、导航到子视图，或在点按的行上放置复选标记。响应完全取决于你如何实现委托的选择更改方法。在表格类实现时，这些都不为人所知。

要设置对象的委托或数据源，请为其 delegate 或 dataSource 属性赋值。这会指示你的应用将交互回调重定向到指定对象。你

通过在类声明中声明它实现的协议，让 Objective-C 知道你的对象实现了委托方法。该声明出现在尖括号中（例如 <UITableViewDelegate> 或 <UITableViewDataSource>），位于类继承的右侧。声明多个协议时，用逗号分隔，放在同一对尖括号内（例如 <UITableViewDelegate, UITableViewDataSource>）。声明了协议的类有责任实现与该协议关联的所有必需方法，也可以实现任意或全部可选方法。

## 创建表格

iOS 包含两个主要的表格类：一个预构建的控制器类（UITableViewController）和一个直接的视图（UITableView）。该控制器提供了一个为表格定制的视图控制器子类。它包含一个已建立好的表格视图，占据整个控制器窗口，并省去了使用表格实例时所需的重复性工作。具体来说，它声明了所有必要的协议，并将自身定义为表格的委托和数据源。在控制器类之外使用表格视图时，你需要手动完成这些工作。表格视图控制器会替你处理这些。

## 表格样式

在 iPhone 上，表格有两种形式：普通表格列表和分组表格。普通表格默认显示在简单的白色背景上，单元格是透明的。iOS 的“设置”应用程序使用分组样式，它显示在浅灰色背景上，每个子部分显示在白色背景之上。

更改样式只需用不同的样式初始化表格视图控制器即可。你可以在创建新实例时显式地这样做。初始化之后无法更改。示例如下：

```
myTableViewController = [[UITableViewController alloc]
initWithStyle:UITableViewStyleGrouped];
```

使用来自 XIB 和 storyboard 的控制器时，请在属性检查器中调整 Table View > Style 属性。

## 布局视图

顾名思义，UITableView 实例是在 iOS 屏幕上呈现交互式表格的视图。UITableView 类继承自 UIScrollView 类。这种继承为表格提供了上下滚动的能力。与其他视图一样，UITableView 实例通过 frame 定义其边界，并且可以是其他视图的子视图或父视图。要创建表格视图，你需要分配它，用 frame 初始化它或用 Auto Layout 约束它，然后通过指定数据源和委托对象来添加所有辅助细节。UITableViewControllers 会替你处理视图布局工作。该类创建一个标准的视图控制器，并用一个 UITableView 填充它，设置其 frame 以容纳任何导航栏或工具栏等等。你可以通过 tableView 实例变量访问该表格视图。

### 指定数据源

UITableView 实例依赖外部来源按需提供新的或现有的表格单元格。单元格是填充表格的小视图，添加基于行的内容。这个外部来源称为数据源，指的是负责应表格请求返回单元格的对象。

表格的 dataSource 属性设置一个对象作为表格单元格和其他布局信息的来源。该对象声明并必须实现 UITableViewDataSource 协议。除了返回单元格外，表格的数据源还指定表格中的分区数量、每个分区的单元格数量、与分区关联的任何标题、单元格高度、可选的目录等等。数据源定义了表格的外观以及填充它的内容。

通常，拥有表格视图的视图控制器充当该视图的数据源。使用 UITableViewController 子类时，你无需声明该协议，因为父类隐式支持该协议，并自动将控制器指定为数据源。

### 提供单元格

表格的数据源通过实现 tableView:cellForRowAtIndexPath: 方法来用单元格填充表格。每当调用表格的 reloadData 方法时，表格就开始查询其数据源，将屏幕上的单元格加载到你的表格中。你的代码可以随时调用 reloadData 来强制表格重新加载其内容。

数据源根据索引路径提供表格单元格，索引路径作为参数传递给单元格请求方法。索引路径是 NSIndexPath 类的对象，描述了通过数据树到达特定节点的路径——即它们的分区和行。你可以通过提供分区和行来创建索引路径：

```
NSIndexPath *myIndexPath = [NSIndexPath indexPathForRow:5 inSection:0];
```

在表格中，使用分区将数据划分为逻辑组，使用行来索引每个组内的成员。数据源的工作是将索引路径与具体的 UITableViewCell 实例关联起来，并应请求返回该单元格。

## 注册单元格类

在创建表格视图的早期就注册你要使用的任何单元格类型。注册允许出队方法自动为你创建新单元格。通常，你在初始化方法或 loadView、viewDidLoad 方法中注册单元格。确保此注册发生在表格首次尝试加载数据之前。每个表格视图实例注册自己的类型。你提供一个任意的字符串标识符，在请求新单元格时将其用作键。

你可以按类注册（从 iOS 6 开始）或按 XIB 注册（iOS 5 及更高版本）。以下是两种方法的示例：

```
[self.tableView registerClass:[UITableViewCell class]
 forCellReuseIdentifier:@"table cell"];

[self.tableView registerNib:
 [UINib nibWithNibName:@"CustomCell" bundle:[NSBundle mainBundle]]
 forCellReuseIdentifier:@"custom cell"];
```

根据需要注册任意多种单元格。你并不限于每个表格一种类型。在表格中，你可以按照设计需求混合搭配单元格。

## 出队单元格

你的数据源通过从代码构建单元格来响应单元格请求，或者它可以从 Interface Builder（IB）来源加载单元格。以下是一个最简的数据源方法，它返回请求索引路径处的单元格，并用源自其数据模型的文本为其添加标签：

```
- (UITableViewCell *)tableView:(UITableView *)tableView
 cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
 UITableViewCell *cell = [self.tableView
 dequeueReusableCellWithIdentifier:@"cell"
 forIndexPath:indexPath];
 cell.textLabel.text = [dataModel objectAtIndexPath:indexPath].text;
 return cell;
}
```

如果你是一位经验丰富的 iOS 开发者，你会很欣赏这一点：你不再需要检查队列中是否已有你请求类型的现有单元格。队列现在会按需透明地创建并初始化新实例。

使用出队机制来请求单元格。当单元格滚出表格并离开视图时，表格会将它们缓存到队列中，以备重用。该机制返回队列中存储的任何可用表格单元格；当队列耗尽时，该机制会创建并返回新实例。注册单元格以供重用会为每个实例提供一个标识符标签。表格会搜索该类型，并根据需要将其从队列中弹出。这节省了内存，并在用户快速滚动屏幕上的长列表时提供了一种快速、高效的方式来提供单元格。

### 指定委托

与许多其他 Cocoa Touch 交互对象一样，UITableView 实例使用委托来响应用户交互并实现有意义的响应。你的表格的委托可以响应诸如表格滚动、用户编辑或行选择更改等事件。委托允许表格将对这些交互做出反应的责任移交给指定的对象，通常是拥有表格视图的控制器对象。

如果你直接使用 UITableView，请将 delegate 属性指定给一个负责的对象。该委托声明 UITableViewDelegate 协议。与数据源一样，使用 UITableViewController 或其自定义子类时，你可以跳过设置委托和声明协议。

### 示例：实现一个基本表格

一个基本的表格实现几乎只包含一组用于标记单元格的数据和几个方法。示例 9-1 提供了你能想象到的最基本的表格。它创建了图 9-1 所示的平面（无分区）表格。每个单元格包括一个文本标签和一个图像，图像由单元格的行号放在一个方框内组成。

用户可以点击单元格。当他们这样做时，控制器的标题会更新以匹配所选项目。Deselect 按钮告诉表格移除当前选择并重置标题；Find 按钮将选择移入视图，即使它已被滚动到屏幕外。

此实现尝试将“找到”的选择滚动到顶部（UITableViewScrollPositionTop），前提是空间允许。Zulu 是此表格中的最后一项，它无法滚动到比视图底部更高的位置，因为它的单元格之后表格就结束了。




![](img/7fb1770b24e24978c260ab0c4aeba5d4_384_0.png)

图 9-1 配方 9-1 构建了这个基本的表格视图。

## 数据源方法

要显示一个表格，即使是像配方 9-1 所构建的这样一个基本的平铺表格，每个表格数据源都必须实现三个核心实例方法。这些方法定义了表格的结构，并为表格提供内容：

-   numberOfSectionsInTableView:——表格可以按分区显示数据，也可以作为单个列表显示。对于平铺表格，返回 1。这表示整个表格应作为一个单一列表来呈现。对于分区列表，返回 2 或更高的值。

-   tableView:numberOfRowsInSection:——此方法返回给定分区的行数。对于配方 9-1 的平铺列表，此方法返回整个表格的行数。对于更复杂的列表，你需要提供一种按分区进行报告的方式。Core Data 提供了特别简单的分区表格集成，你将在第 12 章“品味 Core Data”中读到相关内容。与 iOS 中的所有计数一样，分区排序以 0 作为第一个分区。

-   tableView:cellForRowAtIndexPath:——此方法向调用它的表格返回一个单元格。使用索引路径的 row 和 section 属性来确定应该提供哪个单元格，并务必尽可能利用可重用的单元格，以最小化内存开销。

## 响应用户触摸

配方 9-1 在 tableView:didSelectRowAtIndexPath: 委托方法中响应用户。本配方的实现会更新视图控制器的标题，并启用用于查找和取消选择的两个栏按钮。只要存在有效的选中项，这些按钮就保持启用状态。如果用户选择 Deselect（取消选择）选项，此代码会调用 deselectRowAtIndexPath: animated: 并禁用这两个按钮。

> **注意**
> 
> 当你希望表格单元格忽略用户触摸时，请将单元格的 selectionStyle 属性设置为 UITableViewCellSelectionStyleNone。这会禁用显示在被选中单元格上的灰色覆盖层。单元格仍然会被选中，但在选中时不会以任何方式高亮。如果选中单元格会产生某种除展示信息之外的副作用，那么这可能不是最佳做法。

### 配方 9-1 构建基本表格

```
@implementation TestBedViewController
{
    UIFont *imageFont;
    NSArray *items;
}

// Number of sections
- (NSInteger)numberOfSectionsInTableView:(UITableView *)aTableView
{
    return 1;
}

// Rows per section
- (NSInteger)tableView:(UITableView *)aTableView numberOfRowsInSection:(NSInteger)section
{
    return items.count;
}

// Return a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)aTableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
UITableViewCell *cell = [self.tableView
    dequeueReusableCellWithIdentifier:@"cell"
    forIndexPath:indexPath];

// Cell label
cell.textLabel.text = items[indexPath.row];

// Cell image
NSString *indexString =
    [NSString stringWithFormat:@"%02d", indexPath.row];
cell.imageView.image =
    [UIImage imageNamed:indexString, imageFont, 6.0f];

return cell;
}
```

```
// On selection, update the title and enable find/deselect
// (void)tableView: (UITableView *)aTableView
    didSelectRowAtIndexPath: (NSIndexPath *)indexPath
{
UITableViewCell *cell =
    [self.tableView cellForRowAtIndexPath:indexPath];
self.title = cell.textLabel.text;
self.navigationItem.rightBarButtonItem.enabled = YES;
self.navigationItem.leftBarButtonItem.enabled = YES;
}
```

```
// Deselect any current selection
// (void)deselect
{
NSArray *paths = [self.tableView indexPathsForSelectedRows];
if (!paths.count) return;

NSIndexPath *path = paths[0];
[self.tableView deselectRowAtIndexPath:path animated:YES];
self.navigationItem.rightBarButtonItem.enabled = NO;
self.navigationItem.leftBarButtonItem.enabled = NO;

self.title = nil;
}
```

```
// Move to the selection
// (void)find
{
[self.tableView scrollToNearestSelectedRowAtScrollPosition:
    UITableViewScrollPositionTop animated:YES];
}
```

```
// Set up table
- (void)viewDidLoad
{
[super viewDidLoad];
self.view.backgroundColor = [UIColor whiteColor];
self.navigationItem.rightBarButtonItem =
BARBUTTON(@"Deselect", @selector(deselect));
self.navigationItem.leftBarButtonItem =
BARBUTTON(@"Find", @selector(find));
self.navigationItem.rightBarButtonItem.enabled = NO;
self.navigationItem.leftBarButtonItem.enabled = NO;
imageFont = [UIFont fontWithName:@"Futura" size:18.0f];
[self.tableView registerClass:[UITableViewCell class]
forCellReuseIdentifier:@"Cell"];
items = @[@"Alpha Bravo Charlie Delta Echo Foxtrot Golf \\
Hotel India Juliet Kilo Lima Mike November Oscar Papa \\
Quebec Romeo Sierra Tango Uniform Victor Whiskey Xray \\
Yankee Zulu", componentsSeparatedByString:@" "];
}
@end
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/OS-7-Cookbook 并进入第 9 章对应的文件夹。

## 表格视图单元格

UITableViewCell 类提供了四种实用的基础样式，如图 9-2 所示。此类提供两个文本标签属性：主标签 textLabel 和次标签 detailTextLabel，后者用于创建副标题。这四种样式如下：

-   **UITableViewCellStyleDefault**——此单元格提供一个左对齐的文本标签和一个可选的图像。使用图像时，标签会被向右挤，从而减少可用于文本的空间。你可以访问并修改 detailTextLabel，但它不会显示在屏幕上。

-   **UITableViewCellStyleValue1**——此单元格样式在单元格左侧提供一个较大的黑色主标签，并在其右侧提供一个稍小的灰色副标题 detail 标签。

-   UITableViewCellStyleValue2——这种单元格由左侧的一个小主标签（以当前的 tintColor 显示）和其右侧的一个小黑色副标题 detail 标签组成。主标签宽度较小，这意味着大多数文本会被省略号截断。此单元格不支持图像。

-   UITableViewCellStyleSubtitle——此单元格将标准文本标签向上推一点，为下方较小的 detail 标签腾出空间。两个标签都以黑色显示。与默认单元格一样，副标题单元格也提供可选的图像。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_388_0.png)

图 9-2 Cocoa Touch 提供四种标准单元格类型，其中几种支持可选图像。

## 选择样式

表格允许你为选中的单元格设置 selectionStyle。在 iOS 7 中，尽管名称如此，UITableViewCellSelectionStyleBlue 和 UITableViewCellSelectionStyleGray 都会使选中的单元格呈现浅灰色背景。如果你不想显示选中效果，请使用 UITableViewCellSelectionStyleNone。单元格仍然可以被选中，但灰色背景不会显示。

## 添加自定义选中特征

当用户选中一个单元格时，Cocoa Touch 会帮助你强调该单元格的选中状态。通过更新单元格的特征，使其从同类中脱颖而出，从而自定义单元格的选中行为。有两种方法可以做到这一点。

selectedBackgroundView 属性允许你仅为当前选中的单元格添加控件和其他视图。其工作方式类似于键盘显示时出现的附件视图。你可以使用选中背景视图为选中的单元格添加预览按钮或购买选项。

单元格标签的 highlightedTextColor 属性让你可以为单元格被选中时选择一种替代的文本颜色。

## 配方：创建带勾选标记的表格单元格

附件视图扩展了普通 UITableViewCell 的功能。勾选标记可创建交互式的多选一（one-of-n）或选多个（n-of-n）选择，如图 9-3 所示。通过这类选择，你可以让用户挑选他们晚餐想吃什么，或者选择他们想要更新的项目。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_389_0.png)

图 9-3 勾选标记附件提供了一种从列表中进行多选一或选多个选择的便捷方式。




若要标记某个项，请使用 `UITableViewCellAccessoryCheckmark` 附件类型。未选中的项则使用 `UITableViewCellAccessoryNone` 变体。你可以通过为单元格的 `accessoryType` 属性赋值来设置这些类型。

除了它们最后一次呈现的状态外，单元格没有其他所谓的“记忆”。它们并不知道应用程序最后一次是如何使用它们的。它们仅仅是视图，别无其他。因此，如果你在复用单元格时未将这些单元格绑定到某种数据模型，最终可能会出现意外且非预期的结果。这是 MVC 设计范式的自然结果。

考虑以下场景。假设你创建了一系列单元格，每个单元格都拥有一个切换开关。用户可以与该开关交互并改变其值。因此，一个滚动出屏幕、进入复用队列的单元格，可能会针对用户尚未触碰过的表格元素显示已切换的状态。

为了解决这个问题，请始终将单元格状态与存储的模型进行比对，并在 `cellForRowAtIndexPath:` 中完全配置你的单元格。这能确保视图与你的应用程序数据保持一致，并避免单元格上次使用遗留的“脏”状态。被切换的是单元格本身，而不是与单元格相关的逻辑项。复用的单元格在下一次使用时可能保持选中或未选中状态，因此务必将附件设置为匹配模型状态，而非单元格状态。

食谱 9-2 构建了一个简单的状态字典，用于存储每个索引路径的开/关状态。其数据源返回初始化为匹配该字典的单元格。你可以轻松扩展此食谱，将状态存储到用户默认设置中，以便在运行之间持久化。这个简单添加的增强功能留给读者作为练习。

### 配方 9-2 附件视图与存储状态

```
// Return a cell populated with data model state for the index path
- (UITableViewCell *)tableView:(UITableView *)aTableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    UITableViewCell *cell = [self.tableView
    dequeueReusableCellWithIdentifier:@"cell"
    forIndexPath:indexPath];

    // Cell label
    cell.textLabel.text = items[indexPath.row];
    BOOL isChecked =
    [[stateDictionary[indexPath.row]] boolValue];
    cell.accessoryType = isChecked ?
    UITableViewCellAccessoryCheckmark :
    UITableViewCellAccessoryNone;

    return cell;
}

// On selection, update the title
- (void)tableView:(UITableView *)aTableView
didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    UITableViewCell *cell =
    [self.tableView cellForRowAtIndexPath:indexPath];

    // Toggle the cell checked state
    BOOL isChecked =
    !([[stateDictionary[indexPath]] boolValue]);
    stateDictionary[indexPath] = @(isChecked);
    cell.accessoryType = isChecked ?
    UITableViewCellAccessoryCheckmark :
    UITableViewCellAccessoryNone;

    // Count the checked items
    int numChecked = 0;
    for (NSUInteger row = 0; row < items.count; row++)
    {
        NSIndexPath *path =
        [NSIndexPath indexPathForRow:row inSection:0];
        isChecked =
        [[stateDictionary[path]] boolValue];
        if (isChecked) numChecked++;
    }

    self.title = [@(numChecked).stringValue, @"Checked"]
    componentsJoinedByString:@" "];
}
```

### 获取此配方的代码

若要找到此食谱的完整示例项目，请将你的浏览器指向 https://github.com/erica/iOS-7-Cookbook 并前往第 9 章的文件夹。

## 使用展开附件

展开是指位于表格单元格右侧的灰色、面向右方的雪佛龙箭头，以及注有 tintColor 的信息按钮。展开功能有助于你从单元格链接到支持该单元格的视图。在 iPhone 和 iPod touch 的联系人列表和日历应用程序中，这些雪佛龙箭头连接到帮助你自定义联系人信息和设置预约的屏幕。图 9-4 展示了一个表格视图示例，其中每个单元格都显示一个展开控件，展示了两种可用类型。

在 iPad 上，你应该考虑使用分屏视图控制器，而不是展开附件。iPad 显示屏更大的空间允许你同时呈现组织列表及其详细视图，这是展开雪佛龙箭头在小尺寸 iPhone 设备上试图模仿的功能。

展开附件扮演两个角色：

- `UITableViewCellAccessoryDetailDisclosureButton` 是一个实际按钮——一个被圆圈包围的 `i` 加上一个灰色雪佛龙箭头。该按钮响应触摸，旨在表明轻点会导向一个完整的交互式详细视图。

- `UITableViewCellAccessoryDisclosureIndicator` 的灰色雪佛龙箭头不跟踪触摸，并应引导用户进入进一步的选择视图——特别是关于该选择的相关选项。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_392_0.png)

图 9-4 指向右方的雪佛龙箭头和被圆圈包围的信息按钮指示展开控件，允许你将单个表格项链接到另一个视图。

你在 iPhone 的设置应用程序中可以看到这两种附件在实际中的应用。Wi-Fi 网络的展开指示器允许你继续前往 Wi-Fi 屏幕。在 Wi-Fi 屏幕中，详细展开控件导向每个 Wi-Fi 网络的具体细节：其 IP 地址、子网掩码、路由器、DNS 信息等。

只要一个屏幕导向一个相关的子菜单，你就会发现展开指示器。在处理子菜单时，坚持使用简单的灰色雪佛龙箭头。请记住这个经验法则：子菜单使用灰色雪佛龙箭头，而对象自定义使用信息按钮。对于展开指示器，响应单元格选择；对于详细展开按钮，响应附件按钮点击。

以下代码片段将每个单元格的 `accessoryType` 设置为 `UITableViewCellAccessoryDetailDisclosureButton`。它还设置了 `editingAccessoryType` 为 `UITableViewCellAccessoryNone`：

```
- (UITableViewCell *)tableView:(UITableView *)tableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    UITableViewCell *cell =
    [tableView dequeueReusableCellWithIdentifier:@"CustomCell"];
    cell.accessoryType =
    UITableViewCellAccessoryDetailDisclosureButton;
    cell.editingAccessoryType = UITableViewCellAccessoryNone;
    return cell;
}
```

```
// Respond to accessory button taps
- (void)tableView:(UITableView *)tableView
accessoryButtonTappedForRowWithIndexPath:(NSIndexPath *)indexPath
{
    // Do something here
}
```

若要处理用户对详细展开按钮的点击，`tableView:accessoryButtonTappedForRowWithIndexPath:` 方法允许你确定被点击的行并实施适当的响应。在实际应用中，你会移动到一个解释所选项目更多细节并允许你从附加选项中进行选择的视图。

灰色展开指示器采用不同的方法。因为这些附件不是按钮，它们响应单元格选择，而不是附件按钮点击。将你的逻辑添加到 `tableView:didSelectRowAtIndexPath:` 中，以将展开视图推入你的导航堆栈，或通过呈现模态视图控制器或警告视图来实现。

这两种展开附件都不会改变单元格其余部分的工作方式。即使带有附件，你仍然可以选择单元格、编辑单元格等等。附件增加了一种额外的交互模式；它们不会替代你已有的模式。

## 配方：表格编辑

通过添加编辑功能让你的表格栩栩如生。表格编辑将静态信息显示转换为交互式滚动控件，邀请你的用户添加和删除数据。虽然处理表格编辑的簿记工作中等复杂，但相同的技术可以轻松地从应用程序移植到另一个应用程序。一旦你掌握了进入和退出编辑模式以及支持撤销的基本要素，你就可以反复使用这些功能。

食谱 9-3 介绍了一个对表格编辑做出有意义响应的表格。此示例创建一个随机图像的滚动列表。用户通过轻点“添加”来创建新单元格，并通过滑动或进入编辑模式（轻点“编辑”）并使用圆形红色删除控件来删除单元格（参见图 9-5）。

在日常使用中，每个 iOS 用户都很快熟悉用于从表格中删除单元格的小红圈。许多用户还掌握了基本的滑动删除功能。此食谱还添加了移动控件，即那些由三条小灰色水平线组成的组合，允许用户将项目拖到新的位置。用户通过轻点“完成”退出编辑模式。

### 添加撤销支持

Cocoa Touch 提供了 NSUndoManager 类，以提供一种逆转用户操作的方式。默认情况下，每个应用程序窗口都提供一个共享的撤销管理器。你可以使用这个共享管理器或创建你自己的。

UIResponder 类的所有子级都可以在响应链中找到最近的撤销管理器。这意味着，如果你在视图控制器中使用窗口的撤销管理器，该控制器会通过其 `undoManager` 属性自动了解该管理器。这是极其方便的，因为你可以在主视图控制器中添加撤销支持，而你所有的子视图基本上可以免费获得这种支持。

管理器可以存储任意数量的撤销操作。你可能希望指定该堆栈的深度。堆栈越大，使用的内存越多。在许多内存紧张的应用程序中，允许 3、5 或 10 级撤销。每个操作可以是复杂的，涉及一组撤销活动，或者操作可以是简单的，如食谱 9-3 中所示的示例。

此食谱使用撤销管理器来支持用户撤销和重做添加、删除和移动单元格的操作。“撤销”和“重做”按钮允许用户遍历其编辑历史。在此食谱中，当撤销管理器提供支持其使用的操作时，这些按钮将启用。

### 实现撤销

食谱 9-3 通过使用相同的方法 `updateItemAtIndexPath:withObject:` 来处理添加和删除项。该方法的工作方式如下：它在索引路径处插入任何非 nil 对象。当传入的对象是 nil 时，它反而删除该索引路径处的项。

这可能看起来像是处理请求的奇怪方式，因为它涉及额外的方法和步骤，但背后有一个动机。这种方法为撤销支持提供了统一的基础，允许与撤销管理器进行简单集成。

因此，该方法有两个任务要完成。首先，它准备一个撤销调用。也就是说，它告诉撤销管理器如何逆转即将应用的编辑。其次，它应用实际的编辑，对 items 数组进行更改并更新表格和栏按钮。

`setBarButtonItems` 方法控制“撤销”和“重做”按钮的状态。此方法检查活动的撤销管理器，查看撤销堆栈是否提供撤销和重做操作。如果是，它会启用相应的按钮。



虽然我们并不喜欢摇动撤销，但这个示例确实支持它。其 `viewDidLoad` 方法会设置应用程序委托的 `applicationSupportsShakeToEdit` 属性。还请注意，为了提供撤销支持而添加的首响应者调用。表格视图在出现时成为首响应者，并在消失时放弃首响应者身份。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_395_0.png)

图 9-5 圆形红色移除控件允许用户以交互方式从表格中删除项目。

## 显示移除控件

表格通过一次调用即可显示移除控件：`[self.tableView setEditing:YES animated:YES]`。这会更新表格的编辑属性，并在每个单元格上显示图 9-5 所示的圆形移除控件。动画是可选的，但建议使用。通常，在 iOS 界面中使用动画引导用户从一个状态进入下一个状态，以便他们为屏幕上发生的模式变化做好准备。

示例 9-3 使用系统提供的“编辑/完成”按钮（`self.editButtonItem`），并实现 `setEditing:animated:` 以使表格进入和退出编辑状态。当用户点击“编辑”或“完成”按钮（它会来回切换）时，此方法会更新编辑状态和导航栏按钮。

## 处理删除请求

在删除行时，表格通过发出 `tableView:commitEditingStyle:forRowAtIndexPath:` 回调与应用程序通信。表格删除会从可视表格中移除一个项目，但不会更改底层数据。除非你从数据源中管理项目移除，否则“已删除”的项目会在下次刷新表格时重新出现。此方法为你提供了与数据源协调并响应用户刚刚执行的行删除的位置。

从为数据源方法提供数据的结构中删除一个项目（在此示例中，通过一个包含图像项目的 `NSMutableArray`），并处理因用户编辑而产生的任何实际动作，例如删除文件、移除联系人等。

示例 9-3 会为单元格删除添加动画。`beginUpdates` 和 `endUpdates` 方法对允许同时为添加和删除行等表格操作添加动画。

## 滑动单元格

滑动是从 `UITableView` 实例中移除项目的一种简洁方法。要启用滑动，只需提供 `commitEditingStyle:forRowAtIndexPath:` 方法。表格会处理其余部分。

要滑动，用户从单元格右侧快速向左拖动。矩形删除确认会出现在单元格右侧，但单元格不会在左侧显示圆形移除控件。

用户滑动并确认后，`tableView:commitEditingStyle:forRowAtIndexPath:` 方法会应用数据更新，就像删除是在编辑模式下发生的一样。

## 重新排序单元格

当你允许用户直接重新排序表格的单元格时，你就赋予了用户能力。图 9-5 显示了一个表格，其中显示了重排序控件的堆叠灰线。用户可以使用这种交互按优先级对待办事项排序、选择播放列表中哪些歌曲应该排在前面等。iOS 内置了表格重排序支持，很容易添加到你的应用程序中。

与滑动删除一样，单元格重排序支持取决于单个方法是否存在。`tableView:moveRowAtIndexPath:toIndexPath:` 方法会将你的数据源与屏幕上的更改同步，类似于为单元格删除提交编辑。添加此方法会立即启用重排序。

## 添加单元格

示例 9-3 使用添加按钮为表格创建新内容。此按钮采用系统栏按钮项目的形式，显示为加号。（参见图 9-5 的左上角。）示例 9-3 中的 `addItem:` 方法会在项目数组末尾追加一个新的随机图像。

### 示例 9-3 编辑表格

```objective-c
@implementation TestBedViewController
@property NSMutableArray *items;
}

#pragma mark Data Source
// Number of sections
- (NSInteger)numberOfSectionsInTableView:(UITableView *)aTableView
{
    return 1;
}

// Rows per section
- (NSInteger)tableView:(UITableView *)aTableView
numberOfRowsInSection:(NSInteger)section
{
    return items.count;
}

// Return a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)aTableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    UITableViewCell *cell = [self.tableView dequeueReusableCellWithIdentifier:@"cell" forIndexPath:indexPath];
    cell.imageView.image = items[indexPath.row];
    return cell;
}

#pragma mark Edits
- (void)setBarButtonItems
{
    // Expire any ongoing operations
    if (self.undoManager.isUndoing ||
        self.undoManager.isRedoing)
    {
        [self performSelector:@selector(setBarButtonItems)
        withObject:nil afterDelay:0.1f];
        return;
    }

    UIBarButtonItem *undo = SYSBARBUTTON_TARGET(
        UIBarButtonSystemItemUndo, self.undoManager,
        @selector(undo));
    undo.enabled = self.undoManager.canUndo;

    UIBarButtonItem *redo = SYSBARBUTTON_TARGET(
        UIBarButtonSystemItemRedo, self.undoManager,
        @selector(redo:));
    redo.enabled = self.undoManager.canRedo;

    UIBarButtonItem *add = SYSBARBUTTON(
        UIBarButtonSystemItemAdd, @selector(addItem:));

    self.navigationItem.leftBarButtonItems = @[add, undo, redo];
}

- (void)setEditing:(BOOL)isEditing animated:(BOOL)animated
{
    [super setEditing:isEditing animated:animated];
    [self.tableView setEditing:isEditing animated:animated];

    NSIndexPath *path = [self.tableView indexPathForSelectedRow];
    if (path)
    {
        [self.tableView deselectRowAtIndexPath:path animated:YES];
    }

    [self setBarButtonItems];
}

- (void)updateItemAtIndexPath:(NSIndexPath *)indexPath
    withObject:(id)object
{
    // Prepare for undo
    id undoObject = nil;
    undoObject = object ? nil : items[indexPath.row];
    [self.undoManager prepareWithInvocationTarget:self]
        updateItemAtIndexPath:indexPath withObject:undoObject];

    // You cannot insert a nil item. Passing nil is a delete request.
    [self.tableView beginUpdates];
    if (object)
    {
        [items removeObjectAtIndex:indexPath.row];
        [self.tableView deleteRowsAtIndexPaths:@[indexPath]
            withRowAnimation:UITableViewRowAnimationTop];
    }
    else
    {
        [items insertObject:object atIndex:indexPath.row];
        [self.tableView insertRowsAtIndexPaths:@[indexPath]
            withRowAnimation:UITableViewRowAnimationTop];
    }
    [self.tableView endUpdates];
}

- (void)addItem:(id)sender
{
    // add a new item
    NSIndexPath *newPath =
        [NSIndexPath indexPathForRow:items.count inSection:0];
    UIImage *image = blockImage(IMAGE_SIZE);
    [self updateItemAtIndexPath:newPath withObject:image];
}

- (void)tableView:(UITableView *)aTableView
commitEditingStyle:(UITableViewCellEditingStyle)editingStyle
forRowAtIndexPath:(NSIndexPath *)indexPath
{
    // delete item
    [self updateItemAtIndexPath:indexPath withObject:nil];
}

// Provide re-ordering support
- (void)tableView:(UITableView *)tableView
moveRowAtIndexPath:(NSIndexPath *)oldPath
toIndexPath:(NSIndexPath *)newPath
{
    if (oldPath.row == newPath.row) return;
    [self.undoManager prepareWithInvocationTarget:self];
    [self.tableView moveRowAtIndexPath:newPath toIndexPath:oldPath];
    id item = [items objectAtIndex:oldPath.row];
    [items removeObjectAtIndex:oldPath.row];
    [items insertObject:item atIndex:newPath.row];
    if (self.undoManager.isUndoing || self.undoManager.isRedoing)
    {
        [self.tableView beginUpdates];
        [self.tableView deleteRowsAtIndexPaths:@[oldPath]
            withRowAnimation:UITableViewRowAnimationLeft];
        [self.tableView insertRowsAtIndexPaths:@[newPath]
            withRowAnimation:UITableViewRowAnimationLeft];
        [self.tableView endUpdates];
    }
}

#pragma mark First Responder for undo support
- (BOOL)canBecomeFirstResponder
{
    return YES;
}

- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    [self becomeFirstResponder];
}

- (void)viewWillDisappear:(BOOL)animated
{
    [super viewWillDisappear:animated];
    [self resignFirstResponder];
}

#pragma mark View Setup
- (void)viewDidLoad
{
    [super viewDidLoad];
    self.view.backgroundColor = [UIColor whiteColor];

    [self.tableView registerClass:[UITableViewCell class]
             forCellReuseIdentifier:@"cell"];
    self.tableView.rowHeight = IMAGE_SIZE + 20.0f;
    self.tableView.separatorStyle = UITableViewCellSeparatorStyleNone;
    self.navigationItem.rightBarButtonItem = self.editButtonItem;

    items = [NSMutableArray array];

    // Provide shake to undo support
    [[UIApplication sharedApplication] setApplicationSupportsShakeToEdit:YES];
    [self setBarButtonItems];
}
@end
```

### 获取此示例的代码

要查找此示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 9 章的文件夹。



## 配方：处理分区

许多 iOS 应用既使用行，也使用分区。分区为列表提供了另一层结构，将项目分组为逻辑单元。最常用的分区方案是按字母顺序，当然，你并不局限于以这种方式组织数据。你可以使用任何对你的应用有意义的方案。

图 9-6 展示了一个使用分区显示分组名称的表格。每个分区都呈现一个单独的标题（即“以……开头的蜡笔名称”），右侧的索引可快速访问每个分区。注意，索引中没有列出 K、Q、X 和 Z 对应的分区，因为这些分区为空。通常你希望从索引中省略空分区。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_401_0.png)

图 9-6 分区表格呈现标题和索引，以帮助用户尽快找到信息。

### 构建分区

处理分组和分区时，要按二维方式思考。分区数组让你可以按逐个分区的结构存储和访问数据成员。通过创建数组的数组来实现这种方法。分区数组可以为每个分区存储一个数组，而该数组又包含每个单元格的标题。

谓词可帮助你从字符串列表构建分区。以下方法按字母顺序从扁平数组中检索项目。beginswith 谓词匹配以给定字母开头的每个字符串：

```
- (NSArray *)itemsInSection:(NSInteger)section
{
    NSPredicate *predicate = [NSPredicate predicateWithFormat:
        @"SELF beginswith[cd] %@", [self firstLetter:section]];
    return [crayonColors.allKeys
        filteredArrayUsingPredicate:predicate];
}
```

将这些结果迭代添加到可变数组中，以从初始扁平列表创建二维分区数组：

```
sectionArray = [NSMutableArray array];
for (int i = 0; i < 26; i++)
    [sectionArray addObject:[self itemsInSection:i]];
```

要正常工作，这个特定实现依赖于两点：第一，单词已经排序（每个子分区按它们在数组中出现的顺序添加单词）；第二，分区与单词匹配。以标点符号或数字开头的条目不适用于此循环。你可以简单地添加一个“其他”分区来处理这些情况，而这个（简单的）示例省略了这一点。

尽管如前所述，按字母分区很有用，而且可能是最常见的分组方式，但你可以使用任何你喜欢的结构。例如，你可以按部门对人进行分组、按等级对宝石进行分组，或按日期对预约进行分组。无论你选择哪种分组方式，数组的数组都能提供与分区表格最匹配的表格视图数据源。

从这种初始设置开始，是否使用这种二维结构添加或删除项目取决于你。你可以很容易地看到，创建很简单，但维护会变得棘手。这正是 Core Data 真正能帮上忙的地方。你不必处理多层数组，而是可以针对任何对象字段查询数据存储，并按需排序。第 12 章介绍如何将 Core Data 与表格一起使用。正如你将在该章中读到的，它会大大简化相关事务。目前，此示例继续使用简单的数组的数组来介绍分区及其用法。

### 计算分区和行

要创建分区表格，请自定义两个关键的数据源方法：

-   numberOfSectionsInTableView:——此方法指定表格中显示多少个分区，确定要显示的分组数量。使用分区数组时（如这里所推荐），返回分区数组中的项目数量——即 sectionArray.count。如果事先知道项目数量（本例中为 26，即使某些分区没有项目），你可以硬编码该数字，但尽可能更通用地编写代码会更好。
-   *tableView:numberOfRowsInSection:*——此方法会传入一个分区编号。指定该分区中显示多少行。使用推荐的数据结构时，只需返回第 n 个子数组中的项目数量：

```
sectionArray[sectionNumber].count
```

### 返回单元格

分区表格同时使用行信息和分区信息来查找单元格数据。本章前面的配方使用带有行号索引的扁平数组。带分区的表格必须使用完整的索引路径来定位填充单元格的数据的分区和行索引。此方法来自一个蜡笔辅助配方类，它首先检索该分区的当前项目，然后按行提取特定项目。配方 9-4 详细介绍了与数组的数组分区数据源配合使用的辅助类方法：

```
// Color name by index path
- (NSString *)colorNameAtIndexPath:(NSIndexPath *)path
{
    if (path.section >= sectionArray.count)
        return nil;

    NSArray *currentItems = sectionArray[path.section];

    if (path.row >= currentItems.count)
        return nil;

    NSString *crayon = currentItems[path.row];

    return crayon;
}
```

类似的方法用于检索颜色：

```
// Color by index path
- (UIColor *)colorAtIndexPath:(NSIndexPath *)path
{
    NSString *crayon = [self colorNameAtIndexPath:path];
    if (crayon)
        return crayonColors[crayon];
    return nil;
}
```

以下是数据源方法，它使用这些调用来返回具有正确颜色和名称的单元格：

```
// Return a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)aTableView
    cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    UITableViewCell *cell =
        [tableView dequeueReusableCellWithIdentifier:@"Cell"
            forIndexPath:indexPath];

    // Retrieve the crayon name
    NSString *crayonName = [crayons colorNameAtIndexPath:indexPath];

    // Update the cell
    cell.textLabel.text = crayonName;

    // Tint the title
    if ([crayonName hasPrefix:@"White"])
        cell.textLabel.textColor = [UIColor blackColor];
    else
        cell.textLabel.textColor = [crayons colorAtIndexPath:indexPath];

    return cell;
}
```

### 创建标题

为分组表格添加分区标题只需很少的工作。可选的 `tableView:titleForHeaderInSection:` 方法为每个分区提供标题。它会传入一个整数。作为回报，你提供一个标题。如果表格在某个分区中不包含任何项目，或者你只处理一个分区，则返回 nil：

```
// Return the header title for a section
- (NSString *)tableView:(UITableView *)aTableView
    titleForHeaderInSection:(NSInteger)section
{
    NSString *sectionName = [crayons nameForSection:section];
    if (!sectionName) return nil;
    return [NSString stringWithFormat:
        @"Crayon names starting with '%@'", sectionName];
}
```

如果你不满意使用标题，可以改为返回自定义标题视图。

### 自定义标题和页脚

分区表格视图具有极高的可定制性。`tableHeaderView` 属性和相关的 `tableFooterView` 属性都可以赋值为任何类型的视图，每个视图都有自己的子视图。因此，你可以添加标签、文本字段、按钮和其他控件来扩展表格的功能。

标题和页脚并非每个表格只有一个。每个分区也提供一个可自定义的标题视图和页脚视图。你可以更改高度，或将元素替换为自定义视图。可选的 tableView:heightForHeaderInSection:（或 sectionHeaderHeight 属性）和 tableView:viewForHeaderInSection: 方法让你可以为每个分区添加单独的标题。页脚也有与标题对应的方法。

### 创建分区索引

实现了 sectionIndexTitlesForTableView: 的表格会呈现图 9-6 右侧所示的那种索引视图。此方法在创建表格视图时调用，返回的数组决定屏幕上显示哪些项目。返回 nil 可跳过索引。Apple 建议只为普通表格视图添加分区索引——即使用 UITableViewStylePlain 的默认普通样式创建的表格视图，而不是分组表格：

```
// Return an array of section titles for index
- (NSArray *)sectionIndexTitlesForTableView:(UITableView *)aTableView
{
    NSMutableArray *indices = [NSMutableArray array];
    for (int i = 0; i < crayons.numberOfSections; i++)
    {
        NSString *name = [crayons nameForSection:i];
        if (name) [indices addObject:name];
    }
    return indices;
}
```

尽管此示例使用单字母标题，但你当然不局限于这些项目。你可以使用单词，或者，如果你愿意找出 Unicode 等效项，还可以使用符号，包括属于 iOS 字符库的表情符号项目。以下是如何添加一个小的黄色笑脸：

```
[indices addObject:@"\u0e57"];
```

### 处理分区不匹配

触摸表格索引会根据用户触摸偏移量滚动表格。如本节前面所述，这个特定表格不显示 K、Q、X 和 Z 对应的分区。这些缺失的字母可能导致用户选择与表格显示的结果之间不匹配。

要解决此问题，请实现可选的 tableView:sectionForSectionIndexTitle: 方法。此方法的作用是将分区索引标题（即 sectionIndexTitlesForTableView: 方法返回的那个标题）与分区编号关联起来。这会覆盖任何顺序不匹配，并在用户索引选择与显示的分区之间提供精确的一对一匹配：



#define ALPHA @"ABCDEFGHIJKLMNOPQRSTUVWXYZ"
- (NSIndexPath *)tableView: (UITableView *)tableView
sectionForSectionIndexTitle: (NSString *)title
atIndex: (NSUInteger)index
{
    return [ALPHA rangeOfString:title].location;
}

## 使用分区的委托方法

与数据源方法类似，在分区表格中实现委托方法的技巧在于使用索引路径的 section 和 row 属性。这些属性提供了所需的双重访问路径，以便找到正确的 section 数组，进而找到该数组中对应本示例的项目：

```
// 在选择一行时，更新导航栏色调
// (void)tableView: (UITableView *)tableView
didSelectRowAtIndexPath: (NSIndexPath *)indexPath
{
    UIColor *color = [crayons colorAtIndexPath:indexPath];
    self.navigationController.navigationBar.barTintColor = color;
}
```

### 配方 9-4 支持带分区的表格

```
/* CrayonHandler.m */
// 返回出现在每个分区中的项目数组
- (NSArray *)itemsInSection: (NSUInteger)section
{
    NSPredicate *predicateWithFormat:
    @"SELF beginswith[cd] %@", [self firstLetter:section]];
    return [[crayonColors allKeys] filteredArrayUsingPredicate:predicate];
}

// 可用分区的数量
- (NSUInteger)numberOfSections
{
    return sectionArray.count;
}

// 分区内项目的数量
- (NSUInteger)countInSection: (NSUInteger)section
{
    return [sectionArray[section] count];
}
```

// 返回每个分区成员文本的首字母
- (NSString *)firstLetter:(NSInteger)section
{
    return ([ALPHA substringFromIndex:section] substringToIndex:1];
}

// 单字母分区名称
- (NSString *)nameForSection:(NSInteger)section
{
    if ([self countInSection:section])
        return nil;
    return [self firstLetter:section];
}

// 根据索引路径获取颜色名称
- (NSString *)colorNameAtIndexPath:(NSIndexPath *)path
{
    if (path.section >= sectionArray.count)
        return nil;
    NSArray *currentItems = sectionArray[path.section];
    if (path.row >= currentItems.count)
        return nil;
    NSString *crayon = currentItems[path.row];
    return crayon;
}

// 根据索引路径获取颜色
- (UIColor *)colorAtIndexPath:(NSIndexPath *)path
{
    NSString *crayon = [self colorNameAtIndexPath:path];
    return crayonColors[crayon];
}

### 获取此配方的代码

要查找此配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第 9 章的文件夹。

## 配方：搜索表格内容

搜索显示控制器（Search Display Controller）是一种能够启用用户驱动搜索的控制器。这些控制器允许用户实时过滤表格内容，对用户驱动的查询提供即时响应。这是一个非常棒的功能，它让用户可以交互性地查找他们所需的内容，并且随着每个新字符输入到搜索字段中，结果会随之更新。

你通过初始化一个搜索栏实例和一个内容控制器（通常是一个表格视图，其数据源将被搜索）来创建这些控制器。配方 9-5 展示了在应用程序中创建和使用搜索显示控制器所涉及的步骤。

搜索最好围绕谓词（predicates）构建，这使得你能够通过简单的方法调用过滤数组以检索匹配项。以下是你可能如何搜索一个扁平的字符串数组以检索与搜索栏文本匹配的项。上面的 `[cd]` 指的是大小写不敏感和变音符号不敏感的匹配。变音符号是伴随字母的小标记，例如分音符（¨）或西班牙语字母 ñ 上方的波浪号（~）：

```
NSPredicate *predicate =
[NSPredicate predicateWithFormat:@"SELF contains [cd] %@",
searchBar.text];
filteredArray = [[crayonColors allKeys]
filteredArrayUsingPredicate:predicate];
```

相关的搜索栏应作为其头部视图（header view）出现在表格的顶部，如 图 9-7（左）所示。同样的搜索栏被分配给搜索显示控制器，如下面的代码片段所示：

```
self.tableView.tableHeaderView = searchBar;
searchController = [[UISearchDisplayController alloc]
initWithSearchBar:searchBar contentsController:self];
```

iOS 7 中的搜索栏现在支持一个样式属性来配置展示方式：
UISearchBarStyleProminent、UISearchBarStyleMinimal 和 UISearchBarStyleDefault。
突出样式（prominent style，即默认样式）提供半透明背景和不透明搜索字段，与之前版本的 iOS 中找到的样式相匹配。最小样式（minimal style）移除了背景并提供半透明搜索字段。当用户点击搜索框时，
视图会发生偏移，搜索栏会上移至导航栏区域，如 图 9-7（右）所示。会呈现一个搜索结果表格视图，暂时取代原始表格。
搜索栏和结果表格视图将保留，直到用户点击取消（Cancel），此时用户将返回到未过滤的表格显示。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_409_0.png)

图 9-7 用户必须滚动到表格顶部以启动搜索。搜索栏作为其头部视图中的第一个项目出现在表格中（左）。一旦用户点击搜索栏内部并使其处于活动状态，搜索栏会跳转到导航栏，并根据搜索标准呈现过滤后的项目列表（右）。

## 创建搜索显示控制器

搜索显示控制器有助于管理由另一个控制器拥有的数据的显示（在此情况下，是一个标准的 `UITableViewController`）。搜索显示控制器在其自己的表格视图中呈现该数据的一个子集，通常是通过谓词过滤该数据源。你通过提供搜索栏和内容控制器来初始化搜索显示控制器。

像往常一样设置搜索栏的文本特质（text trait）功能，但不要设置委托。搜索栏与搜索显示控制器配合工作，无需你显式进行委托设置。

在设置搜索显示控制器时，请确保设置其搜索结果数据源和委托，如下所示。它们通常指回主要的表格视图控制器子类，这就是你调整常规数据源和委托方法以符合可搜索表格的地方：

```
// 创建一个搜索栏
searchBar = [[UISearchBar alloc]
             initWithFrame:CGRectMake(0.0, 0.0, width, 44.0f)];
searchBar.autocorrectionType = UITextAutocorrectionTypeNo;
searchBar.autocapitalizationType = UITextAutocapitalizationTypeNone;
searchBar.keyboardType = UIKeyboardTypeAlphaNumeric;
self.tableView.tableHeaderView = searchBar;
```

```
// 创建搜索显示控制器
searchController = [[UISearchDisplayController alloc]
                    initWithSearchBar:searchBar contentsController:self];
searchController.searchResultsDataSource = self;
searchController.searchResultsDelegate = self;
```

## 为搜索显示控制器注册单元格

在出队（dequeuing）时，为应用程序中的每个表格视图注册单元格类型。这包括搜索显示控制器的内置表格。忘记这一步并假设你可以从 self.tableView 出队单元格，会导致相当烦人的崩溃。以下是你可能会如何为两个表格注册单元格类的方法：

```
// 注册单元格类
[self.tableView registerClass:[UITableViewCell class]
             forCellReuseIdentifier:@"cell"];
[searchController.searchResultsTableView registerClass:[UITableViewCell class]
             forCellReuseIdentifier:@"cell"];
```

iOS 7 中的一个新问题需要更改单元格类注册的时序。在 tableView:cellForRowAtIndexPath: 数据源方法中检索单元格时，提供的搜索表格是刚刚创建的；之前创建的注册信息会丢失。解决此问题最简单的方法是在方法的最开始处注册你的单元格类。这感觉不是一种高效的方法，但它确保了单元格类注册的可用性，直到 Apple 提供更优雅的方法。

正如你在配方代码中看到的那样，当 iOS 混淆了它正在请求哪个表格的单元格时，会使用变通方法。

## 构建可搜索的数据源方法

表格中显示的项目数量会随着用户搜索而变化。较短的搜索字符串通常比较长的字符串匹配更多项目。你报告每个表格当前的行数。随着用户在搜索字段中更新文本，行数会发生变化。要检测表格视图控制器或搜索显示控制器当前是否处于负责状态，请检查传入的表格视图参数。相应地调整行数：





## 委托方法

搜索感知并不局限于数据源。在委托方法中，确定用户点击的上下文对于提供正确的响应至关重要。与前面的数据源方法类似，此委托方法通过检查回调的 table view 参数来确定哪个 table view 处于活动状态。根据选定的表格和索引，它会选择一种颜色，用于为搜索栏和导航栏着色：

```objectivec
// Respond to user selections by updating bar tint colors
- (void)tableView:(UITableView *)aTableView
    didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    UIColor *color = nil;
    if (aTableView == self.tableView)
        color = [crayons colorAtIndexPath:indexPath];
    else
    {
        if (indexPath.row < crayons.filteredArray.count)
        {
            NSString *colorName =
                crayons.filteredArray[indexPath.row];
            if (colorName)
                color = [crayons colorNamed:colorName];
        }
    }
    self.navigationController.navigationBar.barTintColor = color;
    searchBar.barTintColor = color;
}
```

## 使用搜索感知索引

食谱 9-5 强调了一些将分节表格适应搜索就绪表格的其他方法。当你支持搜索时，添加到表格索引中的第一个项目应该是 `UITableViewIndexSearch` 常量。此选项旨在仅用于表格索引中，并且仅作为索引中的第一个项目，它添加了小放大镜图标，表明该表格支持搜索。使用它来快速跳转到列表的开头。更新 tableView:sectionForSectionIndexTitle:atIndex: 以捕获用户请求。本食谱中使用的 scrollRectToVisible:animated: 调用在用户点击放大镜时手动将搜索栏移动到指定位置。否则，用户必须从第 0 节（与字母 A 关联的节）滚动回来。

在 viewWillAppear: 中添加调用，以在视图首次加载时将搜索栏滚动到屏幕外。这允许你的表格以隐藏栏的状态开始，准备在用户需要时向上滚动或跳转过去。

最后，通过主动清除搜索栏中的搜索文本来响应已取消的搜索。

### 配方 9-5 使用搜索功能

```objectivec
// Add Search to the index
- (NSArray *)sectionIndexTitlesForTableView:
    (UITableView *)aTableView
{
    if (aTableView == searchController.searchResultsTableView)
        return nil;

    // Initialize with the search magnifying glass
    NSMutableArray *indices = [NSMutableArray
        arrayWithObject:UITableViewIndexSearch];

    for (int i = 0; i < crayons.numberOfSections; i++)
    {
        NSString *name = [crayons nameForSection:i];
        if (name) [indices addObject:name];
    }

    return indices;
}

// Handle both the search index item and normal sections
- (NSIndexPath *)tableView:(UITableView *)tableView
    sectionForSectionIndexTitle:(NSString *)title
    atIndex:(NSInteger)index
{
    if (title == UITableViewIndexSearch)
    {
        [self.tableView scrollRectToVisible:searchBar.frame
            animated:NO];
        return -1;
    }

    return [ALPHA rangeOfString:title].location;
}
```

```objectivec
// Handle the Cancel button by resetting the search text
- (void)searchBarCancelButtonClicked:(UISearchBar *)aSearchBar
{
    [searchBar setText:@""];
}

// Titles only for the main table
- (NSString *)tableView:(UITableView *)aTableView
    titleForHeaderInSection:(NSInteger)section
{
    if (aTableView == searchController.searchResultsTableView)
        return nil;

    return [crayons nameForSection:section];
}

// Upon appearing, scroll away the search bar
- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];

    NSIndexPath *path =
        [NSIndexPath indexPathForRow:0 inSection:0];
    [self.tableView scrollToRowAtIndexPath:path
        atScrollPosition:UITableViewScrollPositionTop
        animated:NO];
}
```

### 获取本配方的代码

要找到本食谱的完整示例项目，请在浏览器中访问 [https://github.com/erica/iOS-7-Cookbook](https://github.com/erica/iOS-7-Cookbook) 并前往第 9 章的文件夹。

## 配方：为表格添加下拉刷新

下拉刷新是一个 widely used 应用功能，在过去几年中在 App Store 中变得非常流行。它允许你通过向下拉动表格顶部足够的距离来指示请求，从而刷新表格。它的使用如此直观，以至于许多人疑惑为什么 Apple 没有将其添加到其 UITableViewController 类中。不过，在 iOS 6 中，Apple 创建了一个高度风格化且带有拉伸动画的刷新控件。在 iOS 7 中，该拉伸控件被一个更传统的活动指示器所取代，该指示器具有稍微扩展的动画，以提供控件状态的反馈（见图 9-8）。

新的 UIRefreshControl 类提供了一个极其便捷的控件，用于启动 table view 的刷新。食谱 9-6 演示了如何将其添加到你的应用程序中。创建一个新实例并将其赋值给 table view controller 的 refreshControl 属性。该控件直接显示在 table view 中，无需进一步工作。当用户向下拉动 table view 时，下拉控件将被显示并触发。

要通过程序方式激活刷新控件，使用 beginRefreshing 启动刷新事件。刷新控件会变成一个动画进度轮。当新数据准备就绪时，结束刷新（endRefreshing）并重新加载 table view。

作为 UIControl 的子类，其实例在激活时使用 target-action 向客户端发送自定义选择器。由于某种原因，它通过值改变事件进行更新。毫无疑问，Apple 早已该为像这样无状态控件触发器引入 UIControlEventTriggered 事件了。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_415_0.png)

图 9-8 你可以轻松地为表格添加下拉刷新选项。用户向下拉动以请求更新数据。

使用下拉刷新功能允许你的应用程序延迟执行昂贵例程。例如，你可以推迟从 Internet 获取新信息或计算新表格元素，直到用户触发这些操作的请求。下拉刷新将刷新操作的控制权交给你的用户，并在即时信息与计算开销之间提供了很好的平衡。





配方 9-6 中提到的 DataManager 类使用操作队列异步加载其数据：

```objective-c
-(void)loadData
{
    NSString *rss = @"http://itunes.apple.com/us/rss/topalbums/limit=30/xml";
    NSOperationQueue *queue = [[NSOperationQueue alloc] init];
    [queue addOperationWithBlock:^{
        root = [[XMLParser sharedInstance] parseXMLFromURL:[NSURL URLWithString:rss]];
        [[NSOperationQueue currentQueue] addOperationWithBlock:^{
            [self handleData];
        }];
    }];
}
```

这种做法确保数据加载不会阻塞主线程。刷新控件的进度轮盘不会受到阻碍，用户可以自由地与你的应用中的其他 UI 元素进行交互。获取完成后，将控制权移回主线程：

```objective-c
if (delegate && [delegate respondsToSelector:@selector(dataIsReady:)]) {
    [delegate performSelectorOnMainThread:@selector(dataIsReady:) withObject:self waitUntilDone:NO];
}
```

配方 9-6 除了刷新控件之外还提供了一个 Load（加载）按钮。大多数应用会省略这种冗余，但配方 9-6 包含它是为了展示它将如何与刷新控件交互。当用户点击 Load 时，你仍然需要执行刷新控件的 startRefreshing 和 endRefreshing 方法。这确保刷新控件与手动重新加载同步运行。

### 配方 9-6 在你的表格中构建下拉刷新

```objective-c
-(void)dataIsReady:(id)sender
{
    // Update the title
    self.title = @"iTunes Top Albums";
    // Reenable the bar button item
    self.navigationItem.rightBarButtonItem.enabled = YES;
    // Stop refresh control animation and update the table
    [self.refreshControl endRefreshing];
    [self.tableView reloadData];
}
```

```objective-c
-(void)loadData
{
    // Provide user status update
    self.title = @"Loading...";

    // Disable the bar button item
    self.navigationItem.rightBarButtonItem.enabled = NO;

    // Start refreshing
    [self.refreshControl beginRefreshing];

    [manager loadData];
}
```

```objective-c
- (void)viewDidLoad
{
    [super viewDidLoad];

    self.tableView.rowHeight = 72.0f;
    [self.tableView registerClass:[UITableViewCell class]
                 forCellReuseIdentifier:@"generic"];

    // Offer a bar button item and...
    self.navigationItem.rightBarButtonItem =
    BARBUTTON(@"Load", #selector(loadData));

    // Alternatively, use the refresh control
    self.refreshControl = [[UIRefreshControl alloc] init];
    [self.refreshControl addTarget:self action:@selector(loadData)
    forControlEvents:UIControlEventValueChanged];

    // This custom data manager asynchronously (nonblocking) loads
    // data in a secondary thread
    manager = [[DataManager alloc] init];
    manager.delegate = self;
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 9 章对应的文件夹。

## 配方：添加操作行

操作行（又称抽屉单元格）在用户点击与之关联的单元格时会滑开，以展示额外的、针对该单元格的功能。你可能在诸如 Tweetbot（http://tapbots.com）这样的商业应用中见过这类功能。配方 9-7 构建了一个操作行表格，其每个抽屉中都包含一对按钮（见图 9-9）。点击时，Title 按钮会将导航栏上的标题设置为单元格文本；Alert 按钮则会在弹出式警告框中显示相同的字符串。iOS 开发者 Bilal Sayed Ahmad（Twitter 上的 @Demonic_BLITZ）建议将本配方加入 Cookbook，这段代码的灵感来自他创建的一个示例项目。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_418_0.png)

图 9-9 操作行提供针对特定单元格的操作，当用户选中某个单元格时会滑开。在此示例中，用户点击了 Romeo 单元格，展开了一个隐藏的抽屉，其中包含 Title 和 Alert 按钮。

配方 9-7 的实现方式是在其表格视图中添加一个幻影单元格。所有其他单元格都会围绕它的存在进行调整。实现从调整报告每个分区行数的方法开始。抽屉位于 actionRowPath。当幻影单元格存在时，单元格数量增加一个。当它被隐藏时，数据源只需报告其项目的正常数量。

viewDidLoad 方法注册了两种单元格类型：一种用于标准行，一种用于操作行。当传入被识别为自定义索引的路径时，数据源会返回一个自定义单元格。

操作单元格还有其他特殊之处。它不能被选中。配方 9-7 的 tableView: willSelectRowAtIndexPath: 方法通过在传入操作行路径时返回 nil 来确保这一点。

大部分实现工作发生在 tableView:didSelectRowAtIndexPath: 方法中。它通过更改路径并执行表格更新来移动操作抽屉。这里，代码考虑了三种可能的状态：抽屉关闭且点击了一个新单元格、抽屉打开且点击了同一个单元格，以及抽屉打开且点击了不同的单元格。

每当抽屉关闭时，操作行路径始终为 nil。当点击某个单元格时，该方法会将新抽屉的路径设置为紧接在被点击单元格之后。如果用户在抽屉打开时点击其上方关联的单元格，抽屉就会“关闭”，路径被重新设置为 nil。当用户点击不同的单元格时，该方法会根据新单元格位于旧操作抽屉下方还是上方来调整其计算。

这里使用的 beginUpdates 和 endUpdates 方法对允许对表格操作进行同时动画处理。使用这一代码块可以平滑地引入由移动、添加和移除操作抽屉所产生的所有行变化。

### 配方 9-7 向表格添加操作抽屉

```objective-c
// Rows per section
- (NSInteger)tableView:(UITableView *)aTableView
numberOfRowsInSection:(NSInteger)section
{
    return items.count + (self.actionRowPath != nil);
}

// Return a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)aTableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    if ((self.actionRowPath isEqual:indexPath))
    {
        // Action Row
        CustomCell *cell = (CustomCell *)[self.tableView
dequeueReusableCellWithIdentifier:@"action"
forIndexPath:indexPath];
        [cell setActionTarget:self];
        return cell;
    }
    else
    {
        // Normal cell
        UITableViewCell *cell = [self.tableView
dequeueReusableCellWithIdentifier:@"cell"
forIndexPath:indexPath];

        // Adjust item lookup around action row if needed
        NSInteger adjustedRow = indexPath.row;
        if (_actionRowPath &&
            _actionRowPath.row < indexPath.row)
            adjustedRow--;
        cell.textLabel.text = items[adjustedRow];
        cell.textLabel.textColor = [UIColor blackColor];
        cell.selectionStyle = UITableViewCellSelectionStyleGray;
        return cell;
    }
}

- (NSIndexPath *)tableView:(UITableView *)tableView
    willSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    // Only select normal cells
    if ([indexPath isEqual:self.actionRowPath]) return nil;
    return indexPath;
}

-(void)deselect
{
    NSArray *paths = [self.tableView indexPathsForSelectedRows];
    if (![paths count]) return;
    NSIndexPath *path = paths[0];
    [self.tableView deselectRowAtIndexPath:path animated:YES];
}

-(void)tableView:(UITableView *)tableView
    didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    NSArray *pathsToAdd;
    NSArray *pathsToDelete;
    if ([self.actionRowPath.previous isEqual:indexPath])
    {
        // Hide action cell
        pathsToDelete = @[self.actionRowPath];
        self.actionRowPath = nil;
        [self deselect];
    }
    else if (self.actionRowPath)
    {
        // Move action cell
        BOOL before = [indexPath before:self.actionRowPath];
        pathsToDelete = @[self.actionRowPath];
        self.actionRowPath = before ? indexPath.next : indexPath;
        pathsToAdd = @[self.actionRowPath];
    }
    else
    {
        // New action cell
        pathsToAdd = @[indexPath.next];
        self.actionRowPath = indexPath.next;
    }

    // Animate the deletions and insertions
    [self.tableView beginUpdates];
    if (pathsToDelete.count)
    {
        [self.tableView deleteRowsAtIndexPaths:pathsToDelete
        withRowAnimation:UITableViewRowAnimationNone];
    }
    if (pathsToAdd.count)
    {
        [self.tableView insertRowsAtIndexPaths:pathsToAdd
        withRowAnimation:UITableViewRowAnimationNone];
    }
    [self.tableView endUpdates];
}

// Set up table
- (void)viewDidLoad
{
    [super viewDidLoad];
    self.tableView.rowHeight = 60.0f;
    self.tableView.backgroundColor =
    [UIColor colorWithWhite:0.75f alpha:1.0f];
    [self.tableView registerClass:[UITableViewCell class]
    forCellReuseIdentifier:@"cell"];
    [self.tableView registerClass:[CustomCell class]
    forCellReuseIdentifier:@"action"];
    items = @"Alpha Bravo Charlie Delta Echo Foxtrot Golf \
    Hotel India Juliet Kilo Lima Mike November Oscar Papa \
    Quebec Romeo Sierra Tango Uniform Victor Whiskey Xray \
    Yankee Zulu" componentsSeparatedByString:@" ";
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 9 章对应的文件夹。




## 编写自定义分组表格

如果按字母分区的列表表格是 iPhone 表格世界里的 M. C. 埃舍尔，每个分区块都精确地嵌入列表中其他分区所提供的负空间，那么独立的分组表格就是马克·夏加尔。每一部分都绘制成自由形式、手工制作的艺术品。

一旦掌握了诀窍，用代码实现本章到目前为止你看到的所有表格都相对容易。完善分组表格编码（开发者通常称之为偏好设置表格，因为设置应用程序中使用的是这类表格）仍然是一种幻觉。

用代码构建分组表格完全在于拼贴——逐块手工打造外观。用代码创建这样的呈现涉及大量细节工作。

## 创建分组偏好设置表格

就为偏好设置表格布局一个新的 UITableViewController 而言，没有什么特别之处。你分配它。你使用分组表格样式初始化它。差不多就到此为止。真正带来挑战的是数据源和委托方法。以下是需要定义的方法：

-   numberOfSectionsInTableView:——所有偏好设置表格都包含项目组。每个组在视觉上包含在一个边到边的白色背景中，与包含它的表格的灰色背景形成对比。以整数形式返回你将定义的分组数量。

-   tableView:titleForHeaderInSection:——在此可选方法中添加每个分区的标题。返回一个包含所请求分区名称的 NSString。

-   tableView:numberOfRowsInSection:——每个分区可以包含任意数量的单元格。让此方法返回一个整数，表示该组的行数（即单元格数）。

-   tableView:heightForRowAtIndexPath:——使用灵活行高的表格在计算强度方面成本更高。如果你需要使用可变高度，请实现此可选方法来指定这些高度。按分区和按行返回值。

-   tableView:cellForRowAtIndexPath:——这是你在本章中一直看到的标准的按行获取单元格方法。其独特之处在于实现。你可能会希望为每种单元格类型创建不同种类的可重用单元格（具有不同的重用标签），而不是使用一种单元格。确保你仔细管理重用队列，并尽可能多地使用 IB 集成元素。

-   tableView:didSelectRowAtIndexPath:——在此可选委托方法中，你根据所选单元格类型，为单元格选择提供针对具体情况的响应。

### 注意

Google Code 上的开源 llamasettings 项目（http://llamasettings.googlecode.com）可以从用于 iPhone 设置捆绑包的属性列表自动生成分组表格。它允许你将设置引入应用程序，而无需迫使你的用户离开应用。该项目可以免费添加到商业 iOS SDK 应用程序中，无需许可费。

## 示例：构建多轮表格

有时你希望用户从长列表或多个列表中同时选择。这正是 UIPickerView 实例真正擅长的地方。UIPickerView 对象生成提供独立滚动“轮”的表格，如图 9-10 所示。用户与一个或多个轮交互以构建他们的选择。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_423_0.png)

图 9-10 UIPickerView 实例使用户能够从独立滚动的轮中进行选择。

这些表格尽管表面上类似于标准 UITableView 实例，但使用不同的数据和委托协议：

-   不存在 UIPickerViewController 类。UIPickerView 实例充当其他视图的子视图。它们并不打算成为应用程序视图的核心焦点。你可以将 UIPickerView 实例放置在另一个视图上。

-   选择器视图使用数字，而不是对象。组件（即轮）按数字索引，而不是按 NSIndexPath 实例索引。它比 UITableView 更非正式。

你可以通过数据源提供标题字符串或视图。选择器视图可以处理这两种方式。

## 创建 UIPickerView

创建选择器时，不要忘记指定委托和数据源。如果没有这种支持，你无法向视图添加数据、定义其功能或响应选择更改。你的主视图控制器应实现 UIPickerViewDelegate 和 UIPickerViewDataSource 协议。

## 数据源和委托方法

至少要让你的 UIPickerView 正常运行，需要实现三个关键的数据源方法。这些方法如下：

-   numberOfComponentsInPickerView:——以整数形式返回列数。

-   pickerView:numberOfRowsInComponent:——以整数形式返回每个轮的最大行数。行数不需要相同。你可以让一个轮有很多行，另一个轮只有很少的行。

-   pickerView:titleForRow:forComponent: 或 pickerView:viewForRow:forComponent:reusingView:——这些方法指定用于标记给定组件上某一行的文本或视图。

除了这些数据源方法之外，你可能还想提供一个额外的委托方法。此方法响应用户的轮选择：

-   pickerView:didSelectRow:inComponent:——在此方法中添加任何应用程序特定的行为。如果需要，你可以查询 pickerView，以返回视图中任意轮的 selectedRowInComponent:。

## 在选择器中使用视图

选择器视图使用基本的视图重用方案，缓存提供给它的视图以供可能重用。当 pickerView:viewForRow:forComponent:reusingView: 方法的最后一个参数不为 nil 时，你可以通过更新其设置或内容来重用传入的视图。检查该视图，只有在未提供视图时才分配一个新视图。

高度不需要与实际视图匹配。实现 pickerView:rowHeightForComponent: 以设置每个组件使用的行高。示例 9-8 使用 120 点的行高，为每个图像提供充足空间，并为选择器看起来是连续的而不是有起点和终点的错觉奠定基础。

注意组件数量很高：100 万。这个高数字的原因在于希望模拟真实的列。通常，选择器视图有第一个元素和最后一个元素，它们就在那里结束。此示例采用另一种方法，提出疑问：“如果组件是实际的圆柱体，最后一个元素与第一个元素相连，会怎样？”为了模拟这一点，此示例中的选择器使用的组件数量远高于任何用户能够访问的数量。它通过调用 selectRow:inComponent:animated: 将选择器初始化到该数字的中间。每个组件“行”处显示的图像由实际报告的行和要显示的单个元素数量取模得出（在本例中为 % 4）。尽管代码知道选择器实际上每个轮有 100 万行，但用户体验提供的是一个只有四行的圆柱轮。

### 注意

传统上，选择器显示在与引用内容不同的视图中。例如，当用户点击日期字段时，日期选择器通常会在新视图中呈现。在 iOS 7 中，Apple 的应用程序开始将选择器嵌入应用程序内容中，包括表格中。Apple 的人机界面指南（HIG）现在指出，选择器应与内容内联，无需用户导航到不同视图。这在 iOS 7 日历应用程序中清晰可见。

### 示例 9-8 创建重复圆柱的错觉

```
- (NSInteger)numberOfComponentsInPickerView:
    (UIPickerView *)pickerView
{
    return 3; // three columns
}

- (NSInteger)pickerView:(UIPickerView *)pickerView
    numberOfRowsInComponent:(NSInteger)component
{
    return 1000000; // arbitrary and large
}

- (CGFloat)pickerView:(UIPickerView *)pickerView
    rowHeightForComponent:(NSInteger)component
{
    return 120.0f;
}

- (UIView *)pickerView:(UIPickerView *)pickerView
```




```objective-c
viewForRow:(NSInteger)row forComponent:(NSInteger)component
reusingView:(UIView *)view
{
    // Load up the appropriate row image
    NSArray *names = @[@"club", @"diamond", @"heart", @"spade"];
    UIImage *image = [UIImage imageNamed:names[row]];
    // Create an image view if one was not supplied
    UIImageView *imageView = (UIImageView *) view;
    imageView.image = image;
    if (!imageView)
        imageView = [[UIImageView alloc] initWithImage:image];
    return imageView;
}
```

```objective-c
- (void)pickerView:(UIPickerView *)pickerView
didSelectRow:(NSInteger)row inComponent:(NSInteger)component
{
    // Respond to selection by setting the view controller's title
    NSArray *names = @[@"C", @"D", @"H", @"S"];
    self.title = [NSString stringWithFormat:@"%@%@%@%@",
        names[[pickerView selectedRowInComponent:0] % 4],
        names[[pickerView selectedRowInComponent:1] % 4],
        names[[pickerView selectedRowInComponent:2] % 4]];
}
```

```objective-c
- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    // Set random selections as the view appears
    [picker selectRow:50000 + (rand() % 4) inComponent:0 animated:YES];
    [picker selectRow:50000 + (rand() % 4) inComponent:1 animated:YES];
    [picker selectRow:50000 + (rand() % 4) inComponent:2 animated:YES];
}
```

```objective-c
- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];
    // Create the picker and center it
    picker = [[UIPickerView alloc] initWithFrame:CGRectZero];
    [self.view addSubview:picker];
    PRESPICONSTRAINTS(picker);
    CENTER_VIEW_H(self.view, picker);
}
```

```objective-c
CENTER_VIEW(self.view, picker);

// Initialize the picker properties
picker.delegate = self;
picker.dataSource = self;
picker.showsSelectionIndicator = YES;
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 9 章对应的文件夹。

## 使用 UIDatePicker

有时你需要让用户输入日期信息。Apple 提供了一个 UIPickerView 的简洁子类，用于处理多种日期和时间输入。图 9-11 展示了你可以选择的四种内置 UIDatePicker 样式——用于选择时间、选择日期、选择两者的组合，以及倒计时计时器。

## 创建日期选择器

像布局 UIPickerView 一样布局日期选择器。几何结构完全相同。之后，事情会简单得多。你无需设置委托或定义数据源方法。你不必声明任何协议。只需指定日期选择器模式。可从 UIDatePickerModeTime、UIDatePickerModeDate、UIDatePickerModeDateAndTime 和 UIDatePickerModeCountDownTimer 中选择：

```
[datePicker setDate:[NSDate date]]; // set date
```

可选地，为选择更改时（UIControlEventValueChanged）添加一个目标，并为 target-action 对创建回调方法。

以下是 UIDatePicker 类中你想要利用的一些属性：

- **date**——设置 date 属性以初始化选择器，或在用户操作滚轮时检索用户设置的信息。

- **maximumDate 和 minimumDate**——这些属性设置日期和时间选择的范围。为每个属性指定一个标准 NSDate。使用这些属性，你可以限制用户从明年选择一个日期，而不是仅仅输入一个日期然后检查它是否落在可接受的时间范围内。

- minuteInterval——有时你希望在选项上使用 5、10、15 或 30 分钟的间隔，例如用于设置预约的应用程序。使用 minuteInterval 属性来指定该值。无论你传入什么数字，它都必须能整除 60。

- countDownDuration——使用此属性设置倒计时计时器的最大可用值。最高可设置为 23 小时 59 分钟（即 86,399 秒）。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_428_0.png)

图 9-11 iPhone 提供四种预置日期选择器模型。使用 datePickerMode 属性来选择你想在应用程序中使用的选择器。

## 总结

本章介绍了 iOS 表格，包括简单表格和复杂表格。你已经了解了所有基本的 iOS 表格功能——从简单表格，到编辑，到重新排序和撤销。你还学习了各种高级元素——从带索引的字母列表，到刷新控件，到选择器视图。本章涵盖的技能使你能够为 iPhone、iPad 和 iPod touch 构建大量基于表格的应用程序。以下是从本章中需要记住的一些要点：

- 在理解表格时，确保你知道数据源和委托方法之间的区别。数据源用有意义的内容填充你的表格。委托方法响应用户交互。

- UITableViewControllers 简化了围绕中央 UITableView 构建的应用程序。然而，如果你的应用程序需要直接使用 UITableView 实例，不要犹豫——尤其是在弹出框中或与分屏视图控制器一起使用时。只需确保在需要时明确支持 UITableViewDelegate 和 UITableViewDataSource 协议。

- 索引控件提供了一种快速浏览大型有序列表的绝佳方式。在处理否则会变得难以导航的表格时，充分利用它们的功能。从风格上讲，在处理分组表格时最好避免使用索引控件。

- 深入研究编辑。让用户控制表格数据很容易做到，而且你的代码可以在许多项目中重复使用。不要犹豫，从一开始就设计撤销支持。即使你认为一开始可能不需要撤销，之后你也可能改变主意。

- 将平面表格转换为分区表格很容易。不要犹豫，使用本章介绍的谓词方法从简单数组创建分区。分区表格允许你以更结构化的方式呈现数据，并支持索引和易于集成搜索。

- 日期选择器高度专业化，并且非常擅长它们所做的事情：向用户征询日期和时间。选择器视图提供了一种不那么专业化的解决方案，但需要你这边做更多工作。

# 集合视图

集合视图在 iOS 6 中引入，呈现用于布局单元格的有组织网格。这些集合远远超出了标准表格视图及其垂直滚动的单元格列表。集合视图使用许多与表格相同的概念，但提供了更强大的功能和更高的灵活性。使用集合视图，你可以创建横向滚动列表、网格、像圆形这样的独特布局，等等。此外，此类通过布局规范提供集成的视觉效果，以及许多很棒的功能，例如滚动后自动吸附到位。

与表格一样，你可以为集合视图添加大量实现细节。本章向你介绍基础知识：集合视图、其客户端源、其专用控制器及其单元格。你将了解如何开发标准和自定义集合，如何开始为你的展示添加特殊效果，以及如何利用内置动画支持来创建尽可能有效的交互。

请记住，集合视图比任何单一章节所能充分涵盖的都要强大。本章提供基本的集合视图概念。从这里开始，如何磨练你的集合视图知识和经验取决于你自己。

## 集合视图与表格

UICollectionView 实例呈现有序的数据项集合。与表格视图一样，集合由单元格、页眉和页脚组成，由数据源和委托驱动。与表格不同，集合引入了布局——一个指定项目如何在屏幕上放置的类。布局组织每个单元格的位置，因此项目会准确地出现在需要的位置。

表 10-1 比较了这两种布局系列。如你所见，每个系列都提供了一个核心视图类和一个预构建的控制器类。这些类依赖于按需提供单元格的数据源，并提供其他内容信息。它们使用委托来响应用户交互。

还有一些根本性的差异，从不起眼的索引路径开始。这两个类都以分区作为主要分组进行组织，每个分区包含带索引的单个单元格。由于集合视图可以沿任一方向滚动，垂直或水平，



术语已经发生变化。表格视图使用分区和行；集合视图使用分区和项。NSIndexPath 类也在 iOS 6 中进行了更新，以反映这一方案。

集合视图引入了一种称为“装饰”视图的新内容，它们提供背景等视觉增强效果。这个类认识到，单元格和滚动只是起点。你可以自定义整个外观，使用任何你能想象的隐喻来创建连贯的呈现。集合视图还重新构想了页眉和页脚，将它们转换为补充视图，比表格中的页眉和页脚具有稍多的 API 灵活性。

| Item | Collection Views | Tables |
| :--- | :--- | :--- |
| Primary class | `UICollectionView` | `UITableView` |
| Controller | `UICollectionViewController` | `UITableViewController` |
| Contents | Cells, supplementary views (for example, headers and footers), decoration views (backdrops and visual adornments) | Cells, headers, and footers |
| User-directed reloading | Flow updates in real time to match current data. Refresh controls in limited situations. | Refresh controls (`UIRefreshControl`) |
| Programmatic reloading | `reloadData` | `reloadData` |
| Reusable cells | `UICollectionViewCell` (`dequeueReusableCellWithReuseIdentifier:forIndexPath:`) | `UITableViewCell` (`dequeueReusableCellWithIdentifier:forIndexPath:`) |
| Registration | Register class or XIB for cell, supplementary, or decoration view reuse | Register class or XIB for cell reuse |
| Headers and footers | `UICollectionReusableView` | `UITableViewHeaderFooterView` |
| Layout | `UICollectionViewLayout` and `UICollectionViewFlowLayout` | Not applicable |
| Data source | `UICollectionViewDataSource` | `UITableViewDataSource` |
| Delegation | `UICollectionViewDelegate` | `UITableViewDelegate` |
| Layout delegation | `UICollectionViewDelegateFlowLayout` | Not applicable |
| Indexing | Sections and items | Sections and rows |
| Scrolling directions | Horizontal or vertical | Vertical |
| Visual effects | Set up via custom layouts | Not applicable |

## 实际实现差异

构建表格视图和集合视图时，会遇到一些实际差异。集合视图对延迟数据加载的容忍度较低。通常，当你创建集合视图时，要确保为该视图提供数据的数据源已完全准备就绪——即使它只是以最小或空的单元格集合准备就绪，而你会在应用的其他地方加载数据。

你不能等到初始化或 loadView 或 viewDidLoad 方法才准备内容。要先让内容准备就绪并运行起来，无论是在应用程序委托中，还是在实例化并添加集合视图或推入新的子集合视图控制器之前。如果你的数据没有准备就绪，应用将会崩溃；这不是你应该追求的用户体验。

在呈现集合之前，要确保已完整建立集合视图的布局对象。正如你将在本章的示例中看到的那样，你要设置所有布局细节，包括滚动方向以及任何不依赖委托回调的属性。只有在这之后，才创建并初始化集合视图，如下所示：

```
MyCollectionController *myc = [[MyCollectionController alloc] initWithCollectionViewLayout:layout];
```

传入 nil 布局会产生异常。

在集合视图的整个生命周期中，你并不局限于使用单一布局。collectionViewLayout 属性可直接访问集合的布局。设置此属性会立即更新布局，不带动画。iOS 7 提供了一种简单的方法，可在多个布局之间为过渡添加动画：

```
- (void)setCollectionViewLayout:(UICollectionViewLayout *)layout animated:(BOOL)animated completion:(void (^)(BOOL finished))completion
```

在 iOS 7 中，Apple 还引入了一种用于创建复杂、交互式过渡的机制。虽然这超出了本书的范围，但更多信息可在 Apple iOS 开发者中心的 UICollectionView 类参考文档中查阅，或在 Xcode 的 iOS 7 文档集中查阅。

## 建立集合视图

与表格一样，集合也有两种形式：视图和预构建控制器。你可以构建单个集合视图实例并将其添加到呈现中，或者使用 UICollectionViewController 对象，它会方便地提供一个已预填充集合视图的视图控制器。该控制器会自动将视图的数据源和委托设置为自己，并声明这两个协议。将集合视图控制器作为任何容器（例如导航控制器、标签栏控制器、分屏视图控制器、页面视图控制器等）的子级嵌入，或将其独立呈现。

**注意**
与表格视图一样，集合视图具有 delegate 和 dataSource 属性。UICollectionViewFlowLayout 类期望集合视图的委托也采用 UICollectionViewDelegateFlowLayout 协议。你的集合视图控制器可以实现所有三个协议的适当方法。

### 控制器

要构建控制器，首先创建并设置布局对象，然后分配新实例并使用准备好的布局进行初始化：

```
UICollectionViewFlowLayout *layout = [[UICollectionViewFlowLayout alloc] init];
layout.scrollDirection = UICollectionViewScrollDirectionHorizontal;

MyCollectionController *myc = [[MyCollectionController alloc] initWithCollectionViewLayout:layout];
```

此代码片段以默认形式使用集合视图流布局，仅设置滚动方向。正如你将在本章中看到的那样，你可以对布局做更多操作。通常，你会设置额外属性，或对系统提供的布局进行子类化并添加自己的行为。

通常，你会使用 UICollectionViewFlowLayout 类。它是集合视图的布局主力。使用它可以构建任何基本呈现。在其默认形式中，每个分区中的项目会自动换行以适应屏幕，你可以指定分区之间、行之间、项目之间等出现多少间距。它极其可自定义，正如你将在下一节中看到的那样，该节详细说明了许多可应用于流布局的调整。

父类 UICollectionViewFlowLayout 提供了一个用于子类化的抽象基类（你大多会避免使用它；几乎每次，你会想要改为对流布局版本进行子类化），并且不打算直接使用。

**注意**
在考虑对布局进行子类化时，请参阅 UICollectionViewLayout。作为 UICollectionViewFlowLayout 类的父类，其文档提供了可自定义方法的权威列表。

### 视图

要创建一个用于嵌入到另一个视图中的集合视图（不使用 UICollectionViewController），先建立布局，使用该布局创建集合视图，并设置数据源和委托。流布局委托会使用你设置为集合视图 delegate 属性的对象：

```
UICollectionViewFlowLayout *layout = [
    [UICollectionViewFlowLayout alloc] init];
layout.scrollDirection = UICollectionViewScrollDirectionHorizontal;

collectionView = [[UICollectionView alloc] initWithFrame:CGRectZero
    collectionViewLayout:layout];
collectionView.dataSource = self;
collectionView.delegate = self;
```

## 数据源和委托

协调集合视图的视图控制器会声明 UICollectionViewDataSource 和 UICollectionViewDelegate。与表格视图不同，使用流布局时，还会声明第三个协议 UICollectionViewDelegateFlowLayout。

委托流布局协议通过一系列回调，将布局信息与集合的布局实例进行协调。集合视图的委托采用此协议——也就是说，你不必指定第三个集合视图属性（如 delegateFlowLayout）。

与表格视图一样，数据源提供分区和项信息，并按需返回单元格和其他集合视图项。委托处理用户交互，并对用户更改提供有意义的响应。流布局委托引入逐分区的布局细节，并且在很大程度上是完全可选的。你将在下一节中阅读有关流布局及其委托回调的内容。

## 流布局

UICollectionViewFlowLayout 类提供的流布局可在应用中创建有组织的网格呈现。它们提供内置属性，你可以直接编辑，或通过委托回调建立。这些属性指定流如何设置自身以在屏幕上放置项目。在最基本的形式中，布局属性为你提供了一套几何词汇，你可以谈论行间距、缩进和项目到项目的边距。

### 滚动方向

scrollDirection 属性控制分区是水平排列（UICollectionViewScrollDirectionHorizontal）还是垂直排列（UICollectionViewScrollDirectionVertical）。图 10-1 展示了其他条件相同但分别为水平（左）和垂直（右）流的布局。每个分组分区中的成员会根据当前流换行到可用空间。由于在 iPhone 竖屏呈现中，垂直空间比水平空间更多，因此水平流中的分区组比垂直流中的更长、更窄。





![](img/7fb1770b24e24978c260ab0c4aeba5d4_435_0.png)

图 10-1 水平（左）和垂直（右）流向决定了集合视图的整体滚动方向。左图是左右滚动，右图是上下滚动。在每个示例中，流式布局自动处理每一行末尾的换行职责。左图每行有 6 个项目，右图每行有 4 个项目。每个分区包含 12 个项目。

## 项目大小与行间距

使用 `itemSize` 属性来指定每个屏幕项目的默认大小，就像图 10-1 中的小方块那样。`minimumLineSpacing` 和 `minimumInteritemSpacing` 属性指定在分区内对象之间需要预留多少空间。行间距始终位于流向方向上每一行之间。例如，行间距指的是图 10-1（左）中 S0(0) 和 S0(6) 之间的空间，或者是图 10-1（右）中 S0(0) 和 S0(4) 之间的空间。项目间距与行方向垂直（成直角），指定连续项目之间要留出的间隙，例如 S0(0) 和 S0(1) 之间以及 S0(1) 和 S0(2) 之间的间隙。

图 10-2 展示了这些属性的实际效果，在此例中使用了垂直流向。左图显示了一致的 10 点间距。中图将行间距扩展到 50 点。此空间出现在项目行之间，即流向从一行换到下一行的地方。右图将项目间距扩展到 30 点。项目间距出现在每一行中，在每个对象之间添加间隔符。

与 iOS 6 及更高版本中引入的许多新布局项目一样，这些设置是请求值。具体来说，间距可能会超过你指定的任何数值，但布局会尝试尊重你分配的最低值。

你可以直接设置上述布局属性以分配应用于整个集合的默认值。你还可以使用流式布局代理回调方法从代码中指定数值。在运行时设置这些值比默认设置提供了更细腻的粒度，因为它们是逐分区、逐项目地应用，而不是全局应用。以下方法处理项目大小和最小间距：

- `collectionViewLayout:sizeForItemAtIndexPath:`—对应 `itemSize` 属性，基于逐项目基础。
- `collectionViewLayout:minimumLineSpacingForSectionAtIndex:`—对应 `minimumLineSpacing` 属性，但基于逐分区基础进行控制。
- `collectionViewLayout:minimumInteritemSpacingForSectionAtIndex:`—对应 `minimumInteritemSpacing` 属性，同样基于逐分区基础。

在这些方法中，第一项大小提供的方法是 iOS 开发中最常用于适应性的。它允许你构建项目大小不一的集合，而不同于图 10-2 中显示的那些。本章稍后展示的第 10-4 节图展示了一个能根据多尺寸内容自动调整自身的流式布局。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_436_0.png)

图 10-2 最小行间距和项间距控制项目中在每个分区内如何换行。项目大小指定每个单元格的尺寸。左图使用默认间距。中图将行间距增加到 50 点。右图将项间距增加到 30 点。

## 头部和底部大小

`headerReferenceSize` 和 `footerReferenceSize` 属性定义头部和底部项目应该有多宽或多高。注意图 10-3 中上方两张和下方两张截图中这些项目的范围差异。顶部的水平流为这两个项目使用 60 点宽的间距。底部的垂直流使用 30 点高的间距。虽然你为这些属性提供了完整的 CGSize，但布局在任意时刻只使用其中一个字段，基于流向。对于水平流，是宽度字段；对于垂直流，是高度。

以下是生成图 10-3 布局所使用的两个回调。尽管任意时刻只使用一个字段，它们仍返回完整的尺寸结构。如果代理未实现这些方法，流式布局对象将使用上述属性值：

```
- (CGSize) collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
referenceSizeForHeaderInSection:(NSInteger)section
{
    return CGSizeMake(60.0f, 30.0f);
}
```

```
- (CGSize) collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
referenceSizeForFooterInSection:(NSInteger)section
{
    return CGSizeMake(60.0f, 30.0f);
}
```

## 内边距

两个最小间距属性定义了分区内每个项目与其他项目的关系。相比之下，`sectionInset` 属性描述了分区的边缘如何添加填充。此填充影响分区与其可选头部和底部的关系，以及分区之间如何相互分开。

边缘内边距由一组（上、左、下、右）值组成。图 10-3 展示了这在集合视图中是如何工作的。图 10-3 中的每个截图都展示了一个使用相同边缘内边距的流：顶部 50 点，底部 30 点，左右各 10 点：

```
UIEdgeInsetsMake(50.0f, 10.0f, 30.0f, 10.0f)
```

顶部屏幕显示水平流，底部屏幕显示垂直流。在每种情况下，你都能看到内边距如何影响布局。内边距将内容项目与其封闭容器隔开。在水平流中，内容项目在垂直方向上从集合视图顶部进行调整以留出顶部空间，并在水平方向上从头部和底部进行调整。在垂直流中，内容项目的填充发生在头部下方和底部上方。同样，左右间距也被整合在集合视图边缘与包含的项目之间。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_438_0.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_438_1.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_438_2.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_438_3.png)

图 10-3 分区内边距控制通向分区项目及其外的空间。顶部图像显示水平流，底部图像显示垂直流。所有图像均使用顶部 50 点间距和底部 30 点间距，以及左右各 10 点间距。

## 配方：基础集合视图流

配方 10-1 介绍了一个基础集合视图控制器实现，支持可选的头部和底部。此配方实现了你需要用于简单基于网格的流式布局的必需数据源和代理方法。Apple 提供了许多属性来配置常见集合视图和流式布局代理方法的响应。使用这些提供的属性并对源进行简单修改，可以调整要查看的分区数、每分区的项目数以及控制整体流的其他布局细节。

布尔属性决定集合视图是否使用头部和底部。可以通过实现配方 10-1 中的前两个引用尺寸请求来配置大小。你会在 `Flow Layout` pragma mark 之后找到这两个方法，一个用于头部，一个用于底部。向头部或底部流代理方法返回 0 尺寸会告诉集合视图省略相关分区的这些功能。当你返回任何其他尺寸时，集合视图将继续请求头部或底部的辅助视图。

在使用数据源之前，请务必注册所有单元格和辅助视图类。配方 10-1 在其 `viewDidLoad` 方法中注册其类。一旦注册，你可以按需出队实例。你无需检查出队请求是否返回可用实例。这些方法会在需要时为你创建并初始化实例。

我们鼓励你深入查看配方 10-1 的示例代码，调整每个布局值和回调（这正是为了创建你在本节中已看到的图表所做的），以观察它们如何影响整体流和外观。配方 10-1 为测试集合视图并查看每个属性如何影响最终呈现提供了一个绝佳的起点。

### 配方 10-1 带流式布局的基础集合视图控制器

```
@interface TestBedViewController : UICollectionViewController
// 布局和集合视图配置
@property (nonatomic, assign) BOOL useHeaders;
@property (nonatomic, assign) BOOL useFooters;
@property (nonatomic, assign) NSInteger numberOfSections;
@property (nonatomic, assign) NSInteger itemInSection;
@end

@implementation TestBedViewController

#pragma mark Flow Layout
- (CGSize)collectionView:(UICollectionView *)collectionView
layout:(UICollectionViewLayout *)collectionViewLayout
referenceSizeForHeaderInSection:(NSInteger)section
{
    return self.useHeaders ? CGSizeMake(60.0f, 30.0f) : CGSizeZero;
}
```





- (CGSize)collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
    referenceSizeForFooterInSection:(NSInteger)section
{
    return self.useFooters ? CGSizeMake(60.0f, 30.0f) : CGSizeZero;
}

#pragma mark Data Source
// Number of sections total
- (NSInteger)numberOfSectionsInCollectionView:
    (UICollectionView *)collectionView
{
    return self.numberOfSections;
}

// Number of items per section
- (NSInteger)collectionView:(UICollectionView *)collectionView
    numberOfItemsInSection:(NSInteger)section
{
    return self.itemsInSection;
}

// Dequeue and prepare a cell
- (UICollectionViewCell *)collectionView:(UICollectionView *)collectionView
    cellForItemAtIndexPath:(NSIndexPath *)indexPath
{
    UICollectionViewCell *cell = [self.collectionView
        dequeueReusableCellWithReuseIdentifier:@"cell"
        forIndexPath:indexPath];
    cell.backgroundColor = [UIColor whiteColor];
    cell.selectedBackgroundView =
        [[[UIView alloc] initWithFrame:CGRectZero]];
    cell.selectedBackgroundView.backgroundColor =
        [[UIColor blackColor] colorWithAlphaComponent:0.5f];
    return cell;
}

// If using headers and footers, dequeue and prepare a view
- (UICollectionReusableView *)collectionView:(UICollectionView *)collectionView
    viewForSupplementaryElementOfKind:(NSString *)kind
    atIndexPath:(NSIndexPath *)indexPath
{
    if (kind == UICollectionElementKindSectionHeader)
{
    UICollectionReusableView *header = [self.collectionView
    dequeueReusableSupplementaryViewOfKind:
    UICollectionElementKindSectionHeader
    withReuseIdentifier:@"header" forIndexPath:indexPath];
    header.backgroundColor = [UIColor blackColor];
    return header;
}
else if (kind == UICollectionElementKindSectionFooter)
{
    UICollectionReusableView *footer = [self.collectionView
    dequeueReusableSupplementaryViewOfKind:
    UICollectionElementKindSectionFooter
    withReuseIdentifier:@"footer" forIndexPath:indexPath];
    footer.backgroundColor = [UIColor darkGrayColor];
    return footer;
}

return nil;
}

#pragma mark Delegate methods
- (void)collectionView:(UICollectionView *)aCollectionView
didSelectItemAtIndexPath:(NSIndexPath *)indexPath
{
    NSLog(@"Selected %@", indexPath);
}

- (void)collectionView:(UICollectionView *)aCollectionView
didDeselectItemAtIndexPath:(NSIndexPath *)indexPath
{
    NSLog(@"Deselected %@", indexPath);
}

#pragma mark Setup
- (void)viewDidLoad
{
    [super viewDidLoad];
    // Register any cell and header/footer classes for re-use queues
    [self.collectionView
    registerClass:[UICollectionViewCell class]
    forCellWithReuseIdentifier:@"cell"];

    [self.collectionView
    registerClass:[UICollectionReusableView class]
    forSupplementaryViewOfKind:UICollectionElementKindSectionHeader
    withReuseIdentifier:@"header"];

    [self.collectionView
    registerClass:[UICollectionReusableView class]
    forSupplementaryViewOfKind:UICollectionElementKindSectionFooter
    withReuseIdentifier:@"footer"];
    self.collectionView.backgroundColor = [UIColor lightGrayColor];
    // Allow users to select/deselect items by tapping
    self.collectionView.allowsMultipleSelection = YES;
}

- (instancetype)initWithCollectionViewLayout:(UICollectionViewLayout *)layout
{
    self = [super initWithCollectionViewLayout:layout];
    if (self)
    {
        // Set some reasonable defaults
        self.useFooters = NO;
        self.useHeaders = NO;
        self.numberOfSections = 1;
        self.itemsInSection = 1;
    }
    return self;
}
@end

// From the application delegate
- (BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    _window = [[UIWindow alloc]
    initWithFrame:[[UIScreen mainScreen] bounds]];
    _window.tintColor = [COOKBOOK_PURPLE_COLOR];
    // Create the layout and then pass to our collection VC
    UICollectionViewFlowLayout *layout =
    [[UICollectionViewFlowLayout alloc] init];
    TestBedViewController *tbc = [[TestBedViewController alloc]
    initWithCollectionViewLayout:layout];
    tbc.edgesForExtendedLayout = UIRectEdgeNone;
    // Configure layout and collection view properties
    layout.itemSize = CGSizeMake(50.0f, 50.0f);
    layout.sectionInset =
    UIEdgeInsetsMake(10.0, 10.0f, 50.0f, 10.0f);
    layout.scrollDirection =
    UICollectionViewScrollDirectionVertical;
    layout.minimumLineSpacing = 10.0f;
    layout.minimumInteritemSpacing = 10.0f;
    tbc.numberOfSections = 10;
    tbc.itemsInSection = 12;
    tbc.useHeaders = YES;
    tbc.useFooters = YES;

    UINavigationController *nav = [[UINavigationController alloc]
        initWithRootViewController:tbc];
    _window.rootViewController = nav;
    [_window makeKeyAndVisible];
    return YES;
}

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 10 章对应的文件夹。

## 配方：自定义单元格

配方 10-1 创建统一尺寸的对象，但你的集合没有理由不能填充任意尺寸的项目。流布局允许你创建丰富得多的呈现方式，如图 10-4 所示。配方 10-2 通过创建自定义单元格来调整其集合视图，以提供这种增强版呈现。这些单元格添加了图像视图，而图像的大小驱动“索引路径处项目的大小”回调到集合视图的数据源：

```
- (CGSize)collectionView:(UICollectionView *)collectionView layout:(UICollectionViewLayout *)collectionViewLayout sizeForItemAtIndexPath:(NSIndexPath *)indexPath
{
    UIImage *image = artDictionary[indexPath];
    return image.size;
}
```

要创建自定义单元格，请子类化 UICollectionViewCell，并将任何新视图添加到单元格的 contentView 中。本配方添加一个图像视图子视图，并通过 imageView 属性将其暴露出来。提供单元格时，数据源会将自定义图像添加到图像视图中，布局委托则指定它们的大小。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_444_0.png)

图 10-4 流布局适用于呈现不同高度和宽度的项目，而不仅仅是基本网格。

### 配方 10-2 自定义集合视图单元格

```
@interface ImageCell : UICollectionViewCell
@property (nonatomic) UIImageView *imageView;
@end

@implementation ImageCell
- (instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self)
    {
        _imageView = [[UIImageView alloc] initWithFrame:
                      CGRectInset(self.bounds, 4.0f, 4.0f)];
        _imageView.autoresizingMask =
        UIViewAutoresizingFlexibleWidth |
        UIViewAutoresizingFlexibleHeight;
        [self.contentView addSubview:_imageView];
    }
    return self;
}
@end
```

获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 10 章对应的文件夹。

## 配方：滚动水平列表

集合视图提供了创建水平滚动列表的能力，这是仅垂直滚动的表格视图的对应物。要实现这一点，你需要考虑几件事，主要是流布局在默认状态下会自然地对分区进行换行。参见图 10-5。它展示了两个集合视图，二者都水平滚动。上方图像由一个包含 100 个项目的分区组成；下方则有 100 个分区，每个分区包含一个项目。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_445_0.png)

图 10-5 上方：一个包含 100 个项目的分区。下方：100 个分区，每个分区包含一个项目。

你可以通过添加较大的左右分区边距来强制上方布局不换行，但让它们正确工作很麻烦；这些边距取决于设备和方向。为每个分区分配一个项目是简单得多的解决方案，并且无论尺寸如何都能确保项目排成单行。

配方 10-3 将水平滚动集合创建为独立视图，而不是视图控制器。这种方法允许将该视图作为子视图嵌入，从而巧妙地避免图 10-5（下方）所示屏幕底部的大片空白区域。

本配方的 InsetCollectionView 类提供自己的数据源，并将其集合视图作为只读属性暴露出来，以允许客户端提供委托。图 10-6 展示了本配方的实际效果，提供了一个嵌入式水平滚动列表。

本章后面出现的配方 10-8 引入了一个完全自定义的布局子类，提供真正的网格布局。配方 10-3 提供了一个便捷捷径，用于使用随附的默认流布局。此外，它还演示了如何在预构建控制器的上下文之外创建集合视图。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_446_0.png)

图 10-6 配方 10-3 创建了一个可嵌入的水平滚动集合视图。

### 配方 10-3 水平滚动器集合视图

```
@interface InsetCollectionView : UIView

@protocol InsetCollectionViewDataSource;

@property (strong, readonly) UICollectionView *collectionView;
```



```
@end

@implementation InsetCollectionView

// 每个部分包含1个项目，共100个部分
- (NSInteger)numberOfSectionsInCollectionView:
(UICollectionView *)collectionView {
    return 100;
}

- (NSInteger)collectionView:(UICollectionView *)collectionView
numberOfItemsInSection:(NSInteger)section {
    return 1;
}

// 这是一个小工具方法，返回一个显示指定索引路径对应部分和项目编号的视图
- (UICollectionView *)viewForIndexPath:(NSIndexPath *)indexPath {
    NSString *string = [NSString stringWithFormat:
    @"%d(%d)", indexPath.section, indexPath.item];
    UIImageView *imageView =
    [[UIImageView alloc] initWithImage:image];
    return imageView;
}

// 返回一个已初始化的单元格
- (UICollectionViewCell *)collectionView:
(UICollectionView *)collectionView
cellForItemAtIndexPath:(NSIndexPath *)indexPath {
    UICollectionViewCell *cell = [self.collectionView
    dequeueReusableCellWithReuseIdentifier:@"Cell"
    forIndexPath:indexPath];
    cell.backgroundColor = [UIColor whiteColor];
    cell.selectedBackgroundView =
    [[UIView alloc] initWithFrame:CGRectZero];
    cell.selectedBackgroundView.backgroundColor =
    [[UIColor blackColor] colorWithAlphaComponent:0.5f];

    // 在一个自定义子视图中显示部分和项目编号
    if ([cell viewWithTag:999]) {
    [[cell viewWithTag:999] removeFromSuperview];

UIImageView *imageView = [self viewForIndexPath:indexPath];
imageView.tag = 999;
[cell.contentView addSubview:imageView];

return cell;
}
```

```
#pragma mark Setup
- (instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self)
    {
        UICollectionViewFlowLayout *layout =
            [[UICollectionViewFlowLayout alloc] init];
        layout.scrollDirection =
            UICollectionViewScrollDirectionHorizontal;
        layout.sectionInset =
            UIEdgeInsetsMake(40.0f, 10.0f, 40.0f, 10.0f);
        layout.minimumLineSpacing = 10.0f;
        layout.minimumInteritemSpacing = 10.0f;
        layout.itemSize = CGSizeMake(100.0f, 100.0f);

        _collectionView = [[UICollectionView alloc]
            initWithFrame:CGRectZero collectionViewLayout:layout];
        _collectionView.backgroundColor = [UIColor darkGrayColor];
        _collectionView.allowsMultipleSelection = YES;
        _collectionView.dataSource = self;

        [_collectionView registerClass:[UICollectionViewCell
            class] forCellWithReuseIdentifier:@"cell"];
        [self addSubview:_collectionView];

        PREPCONSTRAINTS(_collectionView);
        CONSTRAINT(self, _collectionView,
            @"H:|[_collectionView(>0)]");
        CONSTRAINT(self, _collectionView,
            @"V:|-20-[_collectionView(>0)]-20-|");
    }

    return self;
}
@end
```

### 获取此配方的代码

要找到此食谱的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第10章的文件夹。

## 配方：介绍交互式布局效果

流式布局是完全可控的。当子类化 `UICollectionViewFlowLayout` 时，你可以立即实时控制项目如何在屏幕上定尺寸和放置。这为你作为开发者提供了极大的能力，让你可以非常精细地指定项目的呈现方式。你可以利用这种能力来开发看起来像三维效果的流式布局，或者打破线性模型，将列和行转换为圆形、堆叠、贝塞尔曲线等。

可自定义的布局属性包括标准布局元素（边框、中心和大小）、透明度（alpha 和 hidden）、z 轴上的位置（zIndex）以及变换（transform3d）。当流式布局请求元素属性时，你会调整这些属性，正如食谱 10-4 中所示。

本食谱创建了一种流式效果，使项目向屏幕中心的用户放大，并在向左或向右移动时缩小。它计算每个项目距离屏幕水平中心的远近。它根据余弦函数应用缩放（即随着距离中心的距离减小，缩放系数达到最大值）。

图 10-7 展示了这种效果，不过最好你自己运行食谱 10-4 来查看变化的实际效果。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_449_0.png)

图 10-7 由食谱 10-4 定义的自定义布局会在项目向屏幕水平中心移动时对其缩放。

### 配方 10-4 交互式布局效果

```
@interface PunchedLayout : UICollectionViewFlowLayout
@end
@implementation PunchedLayout
{
    CGSize boundsSize;
    CGFloat midX;
}

// 允许呈现根据需要调整大小
// (BOOL)shouldInvalidateLayoutForBoundsChange:(CGRect)bounds
{
    return YES;
}

// 计算距离视图中心的距离
// (void)prepareLayout
{
    [super prepareLayout];
    boundsSize = self.collectionView.bounds.size;
    midX = boundsSize.width / 2.0f;
}

// 布局元素
// (NSArray *)layoutAttributesForElementsInRect:(CGRect)rect
{
    // 获取默认布局
    NSArray *array = [super layoutAttributesForElementsInRect:rect];
    for (UICollectionViewLayoutAttributes* attributes in array)
    {
        attributes.transform3D = CATransform3DIdentity;
        // 仅处理可见项的布局
        if ([CGRectIntersectsRect(attributes.frame, rect)]) continue;
        CGPoint contentOffset = self.collectionView.contentOffset;
        CGPoint itemCenter = CGPointMake(
            attributes.center.x - contentOffset.x,
            attributes.center.y - contentOffset.y);
        CGFloat distance = ABS(midX - itemCenter.x);
        // 归一化距离并计算缩放系数
        CGFloat normalized = distance / midX;
        normalized = MIN(1.0f, normalized);
        CGFloat zoom = cos(normalized * M_PI_4);
    }

// 设置变换
attributes.transform3D =
CATransform3DMakeScale(zoom, zoom, 1.0f);

}
return array;
}
@end
```

### 获取此配方的代码

要找到此食谱的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第10章的文件夹。

## 配方：滚动吸附

食谱 10-4 将用户的注意力集中在屏幕中心。为什么不确保中央对象移动到最理想的位置呢？通过实现一种布局方法来实现此目标，该方法可以吸附到特定的边界。食谱 10-5 展示了如何实现。

`targetContentOffsetForProposedContentOffset:` 方法在滚动过程中被调用，指定了滚动自然停止的位置。它遍历所有屏幕上的对象，找到离视图水平中心最近的那个，并调整偏移量，使该对象的中心与视图的中心重合。

### 配方 10-5 自定义目标内容偏移量

```
- (CGPoint)targetContentOffsetForProposedContentOffset:
(CGPoint)proposedContentOffset
withScrollingVelocity:(CGPoint)velocity
{
CGFloat offsetAdjustment = CGFLOAT_MAX;

// 在建议的起点获取所有屏幕上的项目
CGRect targetRect = CGRectMake(proposedContentOffset.x, 0.0,
boundsSize.width, boundsSize.height);
NSArray *array =
[super layoutAttributesForElementsInRect:targetRect];

// 确定建议的中心 x 坐标
CGFloat proposedCenterX = proposedContentOffset.x + midX;

// 搜索最小的偏移调整量
for (UICollectionViewLayoutAttributes* layoutAttributes in array)
{
CGFloat distance =
layoutAttributes.center.x - proposedCenterX;
if (ABS(distance) < ABS(offsetAdjustment)) {
    offsetAdjustment = distance;
}

CGPoint desiredPoint =
    CGPointMake(proposedContentOffset.x + offsetAdjustment,
        proposedContentOffset.y);

// 边缘情况的工作区解决方案。向 Nicolas Goles 致谢。
if ((proposedContentOffset.x == 0) ||
    (proposedContentOffset.x >
    self.collectionViewContentSize.width - boundsSize.width))
{
    NSNotification *note = [NSNotification
        notificationWithName:@"PleaseRecenter" object:
        [NSValue valueWithCGPoint:desiredPoint]];
    // 通知视图控制器目标点已修改
    [[NSNotificationCenter defaultCenter]
        postNotification:note];
    return proposedContentOffset;
}

// 通过必要的最小量偏移内容以使其居中
return desiredPoint;
```

### 获取此配方的代码

要找到此食谱的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第10章的文件夹。

## 配方：创建圆形布局

圆形布局提供了一种引人注目的方式，围绕中心区域排列视图，如图 10-8 所示。食谱 10-6 很大程度上基于 Apple 的示例代码，该代码首次出现在 WWDC 2012 上。这种布局为了解项目在创建和删除时如何动画到位提供了一个绝佳的入门介绍。

食谱 10-6 的布局流程使用通过 `collectionViewContentSize` 方法固定的内容大小。这防止了集合视图滚动，因为它创建了一个具有良好理解的静态几何布局区域。代码进一步将布局限制在一个内边距区域，该区域在 `prepareLayout` 方法中计算。当前较小的屏幕高度或宽度决定了圆的半径。无论设备方向如何，这都保持不变。




该布局根据每个项目的索引路径计算其位置。此演示使用单个分区，项目在该分区内的顺序（即它是第三个还是第五个项目）决定了它沿圆周的进度：

```
CGFloat progress = (float)item / (float)numberOfItems;
CGFloat theta = 2.0f * M_PI * progress;
```

你可以轻松地将此扩展到任何形状或路径，只要其进度可以归一化到 [0.0, 1.0] 范围内。对于圆形，这从 0 到 2 pi。螺旋线可能延伸到 3、4 甚至 5 pi。对于贝塞尔曲线，你沿着定义曲线的任意控制点迭代，并根据需要在它们之间进行插值。

## 创建与删除动画

配方 10-6 中特别值得关注的是那些为新建项目指定初始属性、为新建删除项目指定最终属性的方法。这些属性使你的集合视图能够在这些项目被添加或移除后，从上一个布局到新布局对项目创建和删除进行动画。

在此配方中，与 Apple 的原始示例代码一样，新项目从圆心处透明开始，并在移动到指定位置时淡入显示。被删除的项目会缩小、淡出并移动到中心。运行示例代码时，你会看到这些动画生效。

关于 initialLayoutAttributesForAppearingItemAtIndexPath: 和 finalLayoutAttributesForDisappearingItemAtIndexPath: 方法的文档充其量令人困惑；它暗示这些方法只会对插入和删除的项目调用。实际上，起始和结束属性请求会对所有项目调用，而不仅仅是添加和删除的项目。因此，配方 10-6 将项目分类到集合中：添加的索引路径和删除的索引路径。它将自定义插入和删除属性限制在这些项目上。

这种机制提供了一种为所有项目设置布局属性动画的方式，使你能够根据需要添加额外动画。例如，当新项目插入到第 3 行时，你可以让一个对象从第 3 行末尾移动到第 4 行开头。这种方法允许你让单元格先动画到屏幕外、位于第 3 行右侧，然后再从第 4 行左侧进入屏幕，而不是默认行为那样从旧位置沿对角线移动到新位置。

## 驱动圆形布局

此配方对 Apple 的原始示例做了多处修改。一方面，配方 10-6 使用添加和删除栏按钮，而不是手势。另一方面，每个视图都是独特的，并可通过其颜色识别。配方 10-6 不是删除“任意项目”或添加“某些项目”，而是使用选择。用户选择一个项目来关注。该选择控制删除哪个项目（所选项目）或新项目应添加在哪里（紧跟在所选项目之后）。

以下删除代码检索当前选中的项目，删除它，并选择下一个项目。然后，它根据当前屏幕上有多少个项目来启用或禁用添加和删除按钮：

```
- (void)delete
{
    if (count == 0) return;

    // Decrement the number of onscreen items
    count--;

    // Determine which item to delete
    NSArray *selectedItems =
        [self.collectionView indexPathsForSelectedItems];
    NSInteger itemNumber = selectedItems.count ?
        ((NSIndexPath *)selectedItems[0]).item : 0;

    NSIndexPath *itemPath =
        [NSIndexPath indexPathForItem:itemNumber inSection:0];

    // Perform deletion
    [self.collectionView performBatchUpdates:^{
        [self.collectionView deleteItemsAtIndexPaths:@[itemPath]];
    } completion:^(BOOL done) {
        if (count > 0) {
            [self.collectionView selectItemAtIndexPath:
                [NSIndexPath indexPathForItem:
                    MAX(0, itemNumber - 1) inSection:0]
                animated:NO
                scrollPosition:UICollectionViewScrollPositionNone];
            self.navigationItem.rightBarButtonItem.enabled =
                (count > 0);
            self.navigationItem.leftBarButtonItem.enabled =
                (count < (IPAD ? 20 : 8));
        }
    });
}
```

在现实世界中，添加和删除可互换视图的用例非常少，但具有意义的视图有很多用例。这些修改提供了一个更可靠的起点，可将此配方扩展到实际应用中。

## 布局

图 10-8 展示了配方 10-6 构建的布局。随着用户添加新项目，圆形会变得越来越拥挤，最多在 iPad 上为 20 个项目，在 iPhone 上为 8 个项目。你可以轻松修改添加和删除方法中的这些限制，以匹配特定应用的视图大小。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_455_0.png)

图 10-8 这个圆形布局流程的灵感来自 Apple 提供的示例代码，并得益于开发者 Greg Hartstein 的努力。

### 配方 10-6 以圆形布局视图

```
@implementation CircleLayout
{
    NSInteger numberOfItems;
    CGPoint centerPoint;
    CGFloat radius;

    NSMutableArray *insertedIndexPaths;
    NSMutableArray *deletedIndexPaths;
}

// Calculate and save off the current state
- (void)prepareLayout
{
    [super prepareLayout];

    CGSize size = self.collectionView.frame.size;
    numberOfItems =
        [self.collectionView numberOfItemsInSection:0];
    centerPoint =
        CGPointMake(size.width / 2.0f, size.height / 2.0f);
    radius = MIN(size.width, size.height) / 3.0f;

    insertedIndexPaths = [NSMutableArray array];
    deletedIndexPaths = [NSMutableArray array];
}

// Fix the content size to the frame size
- (CGSize)collectionViewContentSize
{
    return self.collectionView.frame.size;
}

// Calculate position for each item
- (UICollectionViewLayoutAttributes *)layoutAttributesForItemAtIndexPath:(NSIndexPath *)path
{
    UICollectionViewLayoutAttributes *attributes =
        [UICollectionViewLayoutAttributes layoutAttributesForCellWithIndexPath:path];

    CGFloat progress = (float)path.item / (float)numberOfItems;
    CGFloat theta = 2.0 * M_PI * progress;
    CGPoint centerPoint = CGPointMake(self.centerPoint.x + radius * cos(theta),
                                      self.centerPoint.y + radius * sin(theta));
    attributes.size = self.itemSize;
    attributes.center = centerPoint;

    return attributes;
}

// Calculate layouts for all items
- (NSArray *)layoutAttributesForElementsInRect:(CGRect)rect
{
    NSMutableArray *attributes = [NSMutableArray array];
    for (NSInteger index = 0; index < numberOfItems; index++)
    {
        NSIndexPath *indexPath =
            [NSIndexPath indexPathForItem:index inSection:0];
        [attributes addObject:
            [self layoutAttributesForItemAtIndexPath:indexPath]];
    }
    return attributes;
}

// Build insertion and deletion collections from updates
- (void)prepareForCollectionViewUpdates:(NSArray *)updates
{
    [super prepareForCollectionViewUpdates:updates];

    for (UICollectionViewUpdateItem *updateItem in updates)
    {
        if (updateItem.updateAction ==
            UICollectionUpdateActionInsert)
            [insertedIndexPaths
                addObject:updateItem.indexPathAfterUpdate];
        else if (updateItem.updateAction ==
            UICollectionUpdateActionDelete)
            [deletedIndexPaths
                addObject:updateItem.indexPathBeforeUpdate];
    }
}

// Establish starting attributes for added item
// (UICollectionViewLayoutAttributes *)
- (UICollectionViewLayoutAttributes *)
    insertionAttributesForItemAtIndexPath:(NSIndexPath *)itemIndexPath
{
    UICollectionViewLayoutAttributes *attributes =
        [self layoutAttributesForItemAtIndexPath:itemIndexPath];
    attributes.alpha = 0.0;
    attributes.center = centerPoint;
    return attributes;
}

// Establish final attributes for deleted item
// (UICollectionViewLayoutAttributes *)
- (UICollectionViewLayoutAttributes *)
    deletionAttributesForItemAtIndexPath:(NSIndexPath *)itemIndexPath
{
    UICollectionViewLayoutAttributes *attributes =
        [self layoutAttributesForItemAtIndexPath:itemIndexPath];
    attributes.alpha = 0.0;
    attributes.center = centerPoint;
    attributes.transform3D = CATransform3DMakeScale(0.1, 0.1, 1.0);
    return attributes;
}

// Handle insertion animation for all items
// (UICollectionViewLayoutAttributes*)
- (UICollectionViewLayoutAttributes *)
    initialLayoutAttributesForAppearingItemAtIndexPath:(NSIndexPath *)indexPath
{
    return [insertedIndexPaths containsObject:indexPath] ?
        [self insertionAttributesForItemAtIndexPath:indexPath] :
        [super initialLayoutAttributesForAppearingItemAtIndexPath:
            indexPath];
}

// Handle deletion animation for all items
// (UICollectionViewLayoutAttributes*)
```



finalLayoutAttributesForDisappearingItemAtIndexPath:
(NSIndexPath*)indexPath
{
return [deletedIndexPaths containsObject:indexPath] ?
[self deletionAttributesForItemAtIndexPath:indexPath] :
[super finalLayoutAttributesForDisappearingItemAtIndexPath:
indexPath];
}
@end

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 10 章的文件夹。

## 配方：向布局添加手势

配方 10-7 在配方 10-6 的基础上，添加了可调整呈现布局的交互式手势。它使用两个识别器，一个捏合识别器和一个旋转识别器，使用户能够缩放和旋转视图圆环。这些项目被设置为同时识别，因此用户可以同时进行捏合和旋转。

旋转识别器使用比捏合识别器稍微复杂一点的方法。与捏合值不同，旋转是相对的。你旋转的是一个量，而不是转到某个特定角度。为了适应这一点，配方 10-7 实现了回调来处理两种状态。第一个在旋转发生时被调用，更新呈现以匹配每次移动。第二个在手势结束时重置旋转基线，因此下一次交互将从上次中断的地方继续：

```objective-c
- (void)pinch:(UIPinchGestureRecognizer *)pinchRecognizer
{
CircleLayout *layout =
(CircleLayout *)self.collectionView.collectionViewLayout;
[layout scaleTo:pinchRecognizer.scale];
[layout invalidateLayout];
}
```

```objective-c
- (void)rotate:(UIRotationGestureRecognizer *)rotationRecognizer
{
CircleLayout *layout =
(CircleLayout *)self.collectionView.collectionViewLayout;
if (rotationRecognizer.state == UIGestureRecognizerStateEnded)
[layout rotateTo:rotationRecognizer.rotation];
else
[layout rotateBy:rotationRecognizer.rotation];
[layout invalidateLayout];
}
```

注意这些回调如何使布局失效，从而实时更新呈现。由于图形负载较高，此配方最好在设备上进行测试。

配方 10-7 通过调整视图半径（它从最小 0.5 倍缩放到最大 1.3 倍原始布局）和布局的起始角度来计算用户手势对布局的影响，起始角度最初为 0 度，但每次旋转更新时都会调整。缩放后的半径和调整后的角度值构成新呈现的基础。

### 配方 10-7 向集合视图布局添加手势

```objective-c
// Intermediate rotation
// (void)rotateBy:(CGFloat)theta
{
    currentRotation = theta;
}

// Final rotation
// (void)rotateTo:(CGFloat)theta
{
    rotation += theta;
    currentRotation = 0.0f;
}

// Scaling
// (void)scaleTo:(CGFloat)factor
{
    scale = factor;
}

// Calculate position for each item
// (UICollectionViewLayoutAttributes *)
layoutAttributesForItemAtIndexPath:(NSIndexPath *)path
{
    UICollectionViewLayoutAttributes *attributes =
    [UICollectionViewLayoutAttributes
    layoutAttributesForCellWithIndexPath:path];

    CGFloat progress = (float) path.item / (float) numberOfItems;
    CGFloat theta = 2.0f * M_PI * progress;

    // Update the scaling and rotation to match the current gesture
    CGFloat scaledRadius = MIN(MAX(scale, 0.5f), 1.3f) * radius;
    CGFloat rotatedTheta = theta + rotation + currentRotation;

    // Calculate the new positions
    CGFloat xPosition =
    centerPoint.x + scaledRadius * cos(rotatedTheta);
    CGFloat yPosition =
    centerPoint.y + scaledRadius * sin(rotatedTheta);

    attributes.size = {self itemSize};
    attributes.center = CGPointMake(xPosition, yPosition);
    return attributes;
}
@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 10 章的文件夹。

## 配方：创建真正的网格布局

默认流布局会对其行进行换行，以适应仅沿一个方向移动的滚动视图。如果你愿意做数学计算——计算量相当大，而且并不容易——你可以创建一个自定义布局子类，显示一个可双向滚动且不对行进行换行的项目网格。图 10-9 展示了这样的布局。

配方 10-8 完全自定义其布局子类，重写 collectionViewContentSize 和 layoutAttributesForItemAtIndexPath:，以手动放置每个项目。此实现完全尊重所有间距请求和委托回调。相比之下，普通流布局会尝试在满足各种最小值的同时容纳项目。此布局精确使用这些值，但调整底层滚动视图的内容大小，以精确匹配尺寸需求。

配方 10-8 通过详尽计算每个布局元素来实现。然而，它不使用描述如何换行的行间距属性。这种网格呈现从不换行任何行，因此该配方完全忽略这一点。

此配方还添加了一个新的自定义布局属性 alignment。此属性控制每个网格行是在顶部、中心还是底部对齐。它通过查看整行的总高度，然后可选地偏移小于该高度的项目来实现这一点。

配方 10-8 包含完整的布局代码，让你了解完整自定义子类需要投入多少精力。当然，诀窍在于细节。尽可能广泛地在各种源对象上彻底测试布局。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_461_0.png)

图 10.9 此自定义布局网格使用户能够双向滚动。

### 配方 10-8 网格布局自定义

@implementation GridLayout

```objective-c
#pragma mark Items
// Does a delegate provide individual sizing?
- (BOOL)usesIndividualItemSizing
{
    return [self.collectionView.delegate respondsToSelector:
        @selector(collectionView:layout:sizeForItemAtIndexPath:)];
}

// Return cell size for an item
// (CGSize)sizeForItemAtIndexPath: (NSIndexPath *)indexPath
{
    CGSize itemSize = self.itemSize;
    if ([self usesIndividualItemSizing])
    {
        itemSize = [(id <UICollectionViewDelegateFlowLayout>)
            self.collectionView.delegate
            collectionView:self.collectionView
            layout:self sizeForItemAtIndexPath:indexPath];
    }
    return itemSize;
}
```

```objective-c
#pragma mark Insets
// Individual insets?
- (BOOL)usesIndividualInsets
{
    return [self.collectionView.delegate respondsToSelector:
            @selector(collectionView:layout:insetForSectionAtIndex:)];
}

// Return insets for section
// (UIEdgeInsets)insetsForSection:(NSInteger)section
{
    UIEdgeInsets insets = self.sectionInset;
    if ([self usesIndividualInsets])
    {
        insets = (id <UICollectionViewDelegateFlowLayout>)
        self.collectionView.delegate
        collectionView:self.collectionView
        layout:self insetForSectionAtIndex:section];
    }

    return insets;
}

#pragma mark Item Spacing
// Individual item spacing?
- (BOOL)usesIndividualItemSpacing
{
    return [self.collectionView.delegate respondsToSelector:
            @selector(collectionView:layout:
            minimumInteritemSpacingForSectionAtIndex:)];
}

// Return spacing for section
// (CGFloat)itemSpacingForSection:(NSInteger)section
{
    CGFloat spacing = self.minimumInteritemSpacing;
    if ([self usesIndividualItemSpacing])
    {
        spacing = (id <UICollectionViewDelegateFlowLayout>)
        self.collectionView.delegate
        collectionView:self.collectionView
        layout:self
        minimumInteritemSpacingForSectionAtIndex:section];
    }

    return spacing;
}

#pragma mark Layout Geometry
// Find the tallest subview
// (CGFloat)maxItemHeightForSection:(NSInteger)section
{
    CGFloat maxHeight = 0.0f;
    NSInteger numberOfItems =
    [self.collectionView numberOfItemsInSection:section];
    for (int i = 0; i < numberOfItems; i++) {
        NSIndexPath *indexPath = [INDEXPATH(section, i)];
        CGSize itemSize = [self sizeForItemAtIndexPath:indexPath];
        maxHeight = MAX(maxHeight, itemSize.height);
    }
    return maxHeight;
}
```

```objective-c
// "Horizontal" row-based extent from the start of the section to its end
// (CGFloat)fullWidthForSection: (NSInteger)section
{
    UIEdgeInsets insets = [self insetsForSection:section];
    CGFloat horizontalInsetExtent = insets.left + insets.right;
    CGFloat collectiveWidth = horizontalInsetExtent;

    NSInteger numberOfItems =
    [self.collectionView numberOfItemsInSection:section];
    for (int i = 0; i < numberOfItems; i++) {
        NSIndexPath *indexPath = INDEXPATH(section, i);
        CGSize itemSize = [self sizeForItemAtIndexPath:indexPath];
        collectiveWidth += itemSize.width;
        collectiveWidth += [self itemSpacingForSection:section];
    }

    // Take back one spacer, n-1 fence post
    collectiveWidth -= [self itemSpacingForSection:section];

    return collectiveWidth;
}

// Bounding size for each section
// (CGSize)fullSizeForSection: (NSInteger)section
{
    CGFloat headerExtent = [self.scrollDirection ==
    UICollectionViewScrollDirectionHorizontal ?
    self.headerReferenceSize.width :
    self.headerReferenceSize.height];
    CGFloat footerExtent = [self.scrollDirection ==
    UICollectionViewScrollDirectionHorizontal ?
    self.footerReferenceSize.width :
    self.footerReferenceSize.height];

    UIEdgeInsets insets = [self insetsForSection:section];
    CGFloat verticalInsetExtent = insets.top + insets.bottom;
```



### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 10 章的文件夹。

## 配方：自定义项目菜单

集合视图支持图 10-10 所示的菜单，使用标准的点按并按住手势。该菜单默认提供复制、粘贴和粘贴操作。可以过滤掉这些默认操作并添加自定义操作，以构建如图所示的菜单。

菜单支持通过 UICollectionView 上的三个委托方法提供：

-   `collectionView:shouldShowMenuForItemAtIndexPath:` — 确定指定索引路径处的项目是否应显示菜单。
-   `collectionView:canPerformAction:forItemAtIndexPath:withSender:` — 确认委托可以对索引路径处的项目执行指定操作。此委托方法可用于过滤掉不需要的默认操作：复制、复制和粘贴。
-   `collectionView:performAction:forItemAtIndexPath:withSender:` — 通知委托对索引路径处的项目执行指定操作。

除了为前两项返回 YES 并处理操作委托方法外，你的集合视图还必须能够成为第一响应者：

```objc
- (BOOL)canBecomeFirstResponder
{
    return YES;
}
```

一旦你仔细满足所有这些要求，当用户点按并按住集合视图项目时，菜单就会出现。

### 双击替代方案

配方 10-9 没有实现 UICollectionView 提供的长按手势菜单，而是创建了一个自定义单元格类并添加了一个双击手势识别器。激活时，回调会将单元格设为第一响应者并显示标准菜单。

配方 10-9 展示了相关细节。该单元格子类声明它可以成为第一响应者，这是显示菜单的必要前提条件。它设置要使用的菜单项，然后添加 canPerformAction:withSender: 支持，以确认每个菜单项的显示。图 10-10 显示了此代码创建的菜单。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_468_0.png)

图 10-10 这些自定义的逐项菜单要求单元格成为第一响应者。

### 配方 10-9 自定义集合视图单元格菜单

```objc
-(BOOL)canBecomeFirstResponder
{
    return YES;
}

-(BOOL)canPerformAction:(SEL)action withSender:(id)sender
{
    if (action == @selector(ghostSelf)) return YES;
    if (action == @selector(popSelf)) return YES;
    if (action == @selector(rotateSelf)) return YES;
    if (action == @selector(colorize)) return YES;
    return NO;
}

-(void)tapped:(UIGestureRecognizer *)uigr
{
    if (uigr.state == UIGestureRecognizerStateRecognized) return;

    [[UIMenuController sharedMenuController] setMenuVisible:NO
     animated:YES];
    [self becomeFirstResponder];

    UIMenuController *menu = [UIMenuController sharedMenuController];
    UIMenuItem *pop = [[UIMenuItem alloc]
     initWithTitle:@"Pop" action:@selector(popSelf)];
    UIMenuItem *rotate = [[UIMenuItem alloc]
     initWithTitle:@"Rotate" action:@selector(rotateSelf)];
    UIMenuItem *ghost = [[UIMenuItem alloc]
     initWithTitle:@"Ghost" action:@selector(ghostSelf)];
    UIMenuItem *colorize = [[UIMenuItem alloc]
     initWithTitle:@"Colorize" action:@selector(colorize)];

    [menu setMenuItems:@[pop, rotate, ghost, colorize]];
    [menu update];
    [menu setTargetRect:self.bounds inView:self];
    [menu setMenuVisible:YES animated:YES];
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 10 章的文件夹。

## 总结

本章介绍了与强大的流布局搭配使用的集合视图。你已了解如何创建基本的集合视图控制器及其独立视图。你已发现如何设置关键的布局属性。你已学习如何创建实时效果反馈以及插入和删除动态效果。在继续下一章之前，以下是关于集合视图的一些考虑要点：

-   集合视图提供了惊人的强大功能，而无需大量编码。
-   使用表格视图时大多数令人抓狂且几乎不可能实现的事情，现在可以通过一套更强大的 API 实现。
-   本章几乎没有涉及页眉和页脚视图，并且完全没有使用装饰视图。有关创建自定义补充视图类的细节，请参阅本章附带的示例代码。




- 基于变换的更新有助于让你的集合视图布局栩栩如生。不要害怕让你的界面通过动画来响应用户交互。同时，避免为了加特效而加特效。恰到好处的动画往往能起到事半功倍的效果。

- 说到动画，本章用于处理项的 `inserted` 和 `deleted` 属性方法同样适用于补充元素。这一特性允许你为你的集合中新章节的到达和消失添加动画效果。

- 类似的，要有意义地整合手势。如果用户不太可能发现你的长按或三击添加/删除请求，那就跳过它。相反，使用弹出框、菜单、悬浮层或简单的按钮来传达如何管理和更改项目。

- 在探索布局时，不要依赖流式布局文档。相反，请浏览 `UICollectionViewLayout` 抽象父类。它详细列出了你需要重写的核心方法。

- 最后，务必在设备上测试。布局的性能，特别是那些频繁更新或使用变换的布局，无法在模拟器上准确呈现。设备测试加上 Instruments 工具，能更好地反映你实际上是否对展示层提出了过高的要求。

# 文档与数据共享

在 iOS 下，应用程序可以使用各种系统功能共享信息和数据，以及将一个应用程序的控制权转移到另一个应用程序。每个应用程序都可以访问通用的系统剪贴板，从而实现跨应用程序的复制和粘贴。应用程序可以请求若干由系统提供的“操作”应用于文档，例如打印、发推文或发布到 Facebook。应用程序可以声明自定义 URL 方案，这些方案可以嵌入在文本和网页中。本章介绍了在应用程序之间集成文档和数据共享的方式。你将看到如何将这些功能添加到你的应用程序中，并明智地使用它们，使你的应用成为 iOS 生态系统中的合作公民。

## 配方：处理统一类型标识符

统一类型标识符 (UTIs) 代表了 iOS 信息共享的核心组件。你可以将它们视为下一代 MIME 类型。UTIs 是标识资源类型（如图像和文本）的字符串。UTIs 指定了用于通用数据对象的信息类型。它们在实现这一点时不依赖于旧的指标，例如文件扩展名、MIME 类型或文件类型元数据（如 OSTypes）。UTIs 用一种更新、更灵活的技术取代了这些项目。

UTIs 使用反向域名式的命名约定。常见的 Apple 衍生标识符如下所示：public.html 和 public.jpeg。它们分别指的是 HTML 源文本和 JPEG 图像，两者都是专业化的信息类型。

继承在 UTIs 中起着重要作用。UTIs 使用一种类似面向对象的继承系统，其中子 UTI 与父级具有“是一种”（is-a）关系。子 UTI 继承父级的所有属性，但增加了关于其所代表数据类型的进一步特异性。这是因为每个 UTI 可以根据需要扮演更通用或更具体的角色。以 JPEG UTI 为例。JPEG 图像 (public.jpeg) 是一种图像 (public.image)，进而是一种数据 (public.data)，进而是一种用户可查看（或可听）的内容 (public.content)，进而是一种项目 (public.item)，这是 UTIs 的通用基础类型。这个层次结构称为一致性（conformance），其中子 UTI 符合父 UTI。例如，更具体的 jpeg UTI 符合更通用的 image 或 data UTI。

图 11-1 Apple 的公共 UTI 一致性树。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_473_0.png)

UTIs 支持多重继承。一个项可以符合多个 UTI 父类。因此，你可以想象一种数据类型，它提供文本和图像容器，并声明符合这两者。

没有中央注册中心用于 UTI 项，尽管每个 UTI 都应遵循约定。公共领域保留用于 iOS 特有的类型，这些类型对大多数应用程序是通用的。Apple 已生成一个完整的公共项家族层次结构。使用标准的反向域名命名（例如，com.sadun.myCustomType 和 com.apple.quicktime-movie）添加任何第三方公司特定名称。

### 从文件扩展名确定 UTIs

Mobile Core Services 模块提供了允许你根据文件扩展名检索 UTI 信息的实用工具。使用这些基于 C 的函数时，请务必导入该模块。以下函数在传入路径扩展名字符串时返回首选 UTI。首选标识符是单个 UTI 字符串：

```
#import <MobileCoreServices.h>

NSString *preferredUTIForExtension(NSString *ext)
{
    // Request the UTI for the file extension
    NSString *theUTI = (__bridge_transfer NSString *)
    UTTypeCreatePreferredIdentifierForTag(
        kUTTagClassFilenameExtension,
        (__bridge CFStringRef) ext, NULL);
    return theUTI;
}
```

你可以使用 `kUTTagClassMIMETYPE` 作为第一个参数，将 MIME 类型而不是文件扩展名传递给 `UTTypeCreatePreferredIdentifierForTag()`。此函数为给定的 MIME 类型返回首选 UTI：

```
NSString *preferredUTIForMIMEType(NSString *mime)
{
    // Request the UTI for the MIME type
    NSString *theUTI = (__bridge_transfer NSString *)
    UTTypeCreatePreferredIdentifierForTag(
        kUTTagClassMIMEType,
        (__bridge CFStringRef) mime, NULL);
    return theUTI;
}
```

这些函数合在一起，允许你从文件扩展名和 MIME 类型转换到用于现代文件访问的 UTI 类型。

### 从 UTI 转换为扩展名或 MIME 类型

要反向操作，即从 UTI 生成首选扩展名或 MIME 类型，请使用 `UTTypeCopyPreferredTagWithClass()`。当传入 `public.jpeg` 时，以下函数分别返回 `jpeg` 和 `image/jpeg`：

```
NSString *extensionForUTI(NSString *aUTI)
{
    CFStringRef theUTI = (__bridge CFStringRef) aUTI;
    CFStringRef results =
    UTTypeCopyPreferredTagWithClass(
        theUTI, kUTTagClassFilenameExtension);
    return (__bridge_transfer NSString *)results;
}
```

```
NSString *mimeTypeForUTI(NSString *aUTI)
{
    CFStringRef theUTI = (__bridge CFStringRef) aUTI;
    CFStringRef results =
    UTTypeCopyPreferredTagWithClass(
        theUTI, kUTTagClassMIMETYPE);
    return (__bridge_transfer NSString *)results;
}
```

你必须在这些函数的叶级层操作——即在直接声明类型扩展名的层级。你不能引用父类型。扩展名在属性列表 (property lists) 中声明，在那里描述了诸如文件扩展名和默认图标等特性。因此，例如，将 `public.text` 或 `public.movie` 传递给扩展名函数会返回 `nil`，而 `public.plain-text` 和 `public.mpeg` 分别返回扩展名 `txt` 和 `mpg`。

前几项位于一致性树中太高的位置，提供的是抽象类型而不是具体实现。目前没有一个 API 函数可以向下查找，以找到当前为应用程序定义的从给定类派生的项。你可能想要在 bugreport.apple.com 提交一个增强请求。当然，所有扩展名和 MIME 类型都注册在某个地方（否则，`UTTypeCopyPreferredTagWithClass()` 查找是如何工作的？），因此将扩展名映射到更通用的 UTIs 的能力应该是可能的。

### MIME 辅助

虽然扩展名到 UTI 的服务是详尽的，可以为几乎所有你扔给它的扩展名返回 UTI，但 UTI 到 MIME 的结果却是零星不全的。对于任何常见项，你通常都能生成正确的 MIME 表示；较少见的项目则很少见。

以下行显示了一系列扩展名、它们的 UTIs（通过 `preferredUTIForExtension()` 获取）以及从每个 UTI 生成的 MIME 类型（通过 `mimeTypeForUTI()`）：

```
xiv: dyn.ag68u5d0 / (null)
xlw: com.microsoft.excel.xlw / application/vnd.ms-excel
xlm: dyn.age8iu5k / (null)
xml: public.xml / application/xml
z: public.z-archive / application/x-z-compress
zip: public.zip-archive / application/zip
zoo: dyn.age8i95k / (null)
zsh: public.zsh-script / (null)
```

正如你所见，有很多空白。这些函数在无法找到匹配项时返回 `nil`。为了解决这个问题，本食谱的示例代码包含了一个额外的 MIMEHelper 类。它定义了一个函数，返回为提供的扩展名生成的 MIME 类型：

```
NSString *mimeForExtension(NSString *extension);
```

其扩展名和 MIME 类型源自 Apache 软件基金会，该基金会已将其列表置于公共领域。在本食谱示例代码中的 450 个扩展名中，iOS 返回了所有 450 个 UTI，但仅返回了 89 个 MIME 类型。Apache 列表将这个数量增加到了 230 个可识别的 MIME 类型。

### 测试一致性

你可以使用 `UTTypeConformsTo()` 函数来测试一致性。此函数接受两个参数：源 UTI 和用于比较的 UTI。如果第一个 UTI 符合



其次。用它来测试某个更具体的项目是否符合某个更通用的项目。使用 UTTypeEqual() 测试相等性。下面是一个示例，说明你可以如何使用一致性测试来判断某个文件路径是否可能指向图像资源：

```
BOOL pathPointsToLikelyUTI(NSString *path, CFStringRef theUTI)
{
    NSString *extension = [path pathExtension];
    NSString *preferredUTI = preferredUTIForExtension(extension);
    return (UTTypeConformsTo(
        (__bridge CFStringRef) preferredUTI, theUTI));
}
```

```
BOOL pathPointsToLikelyImage(NSString *path)
{
    return pathPointsToLikelyUTI(path, CFSTR("public.image"));
}
```

```
BOOL pathPointsToLikelyAudio(NSString *path)
{
    return pathPointsToLikelyUTI(path, CFSTR("public.audio"));
}
```

## 获取一致性列表

UTTypeCopyDeclaration() 提供了 iOS API 中所有 UTI 函数里最通用（也最有用）的一个。它返回一个字典，其中包含以下键：

-   kUTTypeIdentifierKey——UTI 名称，即你传递给该函数的名称（例如 public.mpeg）

-   kUTTypeConformsToKey——该类型所符合的任何父类型（例如 public.mpeg 符合 public.movie）

-   kUTTypeDescriptionKey——所讨论类型的现实世界描述（如果存在的话）（例如“MPEG 电影”）

-   kUTTypeTagSpecificationKey——给定 UTI 的等效 OSType（例如 MPEG 和 MPEG）、文件扩展名（mpg、mpeg、mpe、m75 和 m15）以及 MIME 类型（video/mpeg、video/mpeg、video/x-mpeg 和 video/x-mpg）的字典

除了这些通用项之外，你还会遇到更多键，它们用于指定导入和导出的 UTI 声明（kUTImportedTypeDeclarationsKey 和 kUTExportedTypeDeclarationKey）、要与 UTI 关联的图标资源（kUTTypeIconFileKey）、指向描述该类型页面的 URL（kUTTypeReferenceURLKey），以及为 UTI 提供版本字符串的版本键（kUTTypeVersionKey）。

使用返回的字典沿一致性树向上遍历，构建一个数组，表示给定 UTI 所符合的所有项目。例如，public.mpeg 类型符合 public.movie、public.audiovisual-content、public.data、public.item 和 public.content。这些项目由配方 11-1 中的 conformanceArray 函数以数组形式返回。

### 配方 11-1 测试一致性

```
// Build a declaration dictionary for the given type
NSDictionary *utiDictionary(NSString *uti)
{
    NSDictionary *dictionary =
        (__bridge_transfer NSDictionary *)
        UTTypeCopyDeclaration((__bridge CFStringRef) uti);
    return dictionary;
}

// Return an array where each member is guaranteed unique
// but that preserves the original ordering wherever possible
NSArray *uniqueArray(NSArray *anArray)
{
    NSMutableArray *copiedArray =
        [NSMutableArray arrayWithArray:anArray];

    for (id object in anArray)
    {
        [copiedArray removeObjectIdenticalTo:object];
        [copiedArray addObject:object];
    }

    return copiedArray;
}

// Return an array representing all UTIs that a given UTI conforms to
NSArray *conformanceArray(NSString *uti)
{
    NSMutableArray *results =
        [NSMutableArray arrayWithObject:uti];

    NSDictionary *dictionary = utiDictionary(uti);
    id conforms = [dictionary objectForKey:
                   (__bridge NSString *)kUTTypeConformsToKey];

    // No conformance
    if (conforms) return results;

    // Single conformance
    if ([conforms isKindOfClass:[NSString class]])
    {
        [results addObjectsFromArray:conformanceArray(conforms)];
        return uniqueArray(results);
    }

    // Iterate through multiple conformance
    if ((conforms isKindOfClass: [NSArray class]))
    {
        for (NSString *eachUTI in (NSArray *) conforms)
            [results addObjectsFromArray:conformanceArray(eachUTI)];
        return uniqueArray(results);
    }

    // Just return the one-item array
    return results;
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 11 章对应的文件夹。

## 配方：访问系统剪贴板

剪贴板（pasteboard，在某些系统上也称为 clipboard）提供了一个用于跨应用共享数据的中央操作系统功能。用户可以在一个应用中把数据复制到剪贴板，切换任务，然后把这些数据粘贴到另一个应用中。剪切/复制/粘贴功能与大多数其他操作系统中的类似。用户也可以在单个应用内进行复制和粘贴，例如在文本字段或视图之间切换时；开发者还可以建立私有剪贴板，用于存放其他应用无法识别的应用专属数据。

UIPasteboard 类提供了对共享设备剪贴板及其内容的访问。下面这段代码返回通用系统剪贴板，适用于大多数常规的复制/粘贴用途：

UIPasteboard *pb = [UIPasteboard generalPasteboard];

系统提供的通用剪贴板和查找剪贴板在设备上的所有应用之间共享。除了共享的系统剪贴板之外，iOS 还提供了应用专属剪贴板和自定义名称的剪贴板，它们可以在应用程序门户中具有共同团队 ID 的同一组织的各应用之间使用。使用 pasteboardWithUniqueName 创建应用专属剪贴板，它返回一个应用剪贴板对象，该对象会一直存在，直到应用退出。

使用 pasteboardWithName:create: 创建共享剪贴板，它返回一个具有指定名称的剪贴板。create 参数指定当剪贴板尚不存在时系统是否应创建它。这类剪贴板可以在单次应用运行结束后继续存在；创建后将 persistent 属性设置为 YES。使用 removePasteboardWithName: 销毁剪贴板并释放它所使用的资源。

## 注意

在 iOS 7 之前，自定义名称的剪贴板可以在所有知道该剪贴板名称的应用之间共享，而不仅仅是同一组织及同一应用组的应用。正如 iOS 7 发布说明中所述，这一情况在 iOS 7 中发生了变化。这一变化破坏了许多依赖可公开共享的自定义剪贴板的现有应用。你现在需要新的方法来实现应用之间的共享。可以考虑使用 openURL（参见配方 11-8）或外部共享存储。

## 存储数据

剪贴板一次可以存储一个或多个项目。每个剪贴板项目表示为一个字典，其中包含一个或多个键值对，用于存储数据及关联的类型。单个剪贴板项目可能包含多个条目，以便其他应用更有可能找到兼容的数据类型。通常使用 UTI 来指定存储的是哪种数据。例如，你可能会发现用 public.text（更具体地说，public.utf8-plain-text）存储文本数据，用 public.url 存储 URL 地址，用 public.jpeg 存储图像数据。这些是 iOS 上使用的众多常见数据类型中的一部分。

UIPasteboard 提供了同时处理单个剪贴板项目或多个剪贴板项目的方法，包括检查项目的数据类型以及获取和设置剪贴板数据。许多单个剪贴板项目方法专门作用于剪贴板中的第一个项目。你可以通过剪贴板的 items 属性检索所有可用项目的数组。

通过传递一个 NSData 对象和一个描述数据所符合类型的 UTI，你可以为剪贴板中的第一个项目设置数据并关联类型：

```
[[UIPasteboard generalPasteboard] setData:theData forPasteboardType:theUTI];
```

或者，对于属性列表对象（即字符串、日期、数组、字典、数字或 URL），通过 setValue:forPasteboardType: 设置一个 NSValue。这些属性列表对象在内部的存储方式与其原始数据“表亲”略有不同，因此产生了方法的区分。

## 存储常见类型

剪贴板针对几种数据类型做了进一步的专门化处理，这些类型代表了最常用的剪贴板项目。它们是颜色（不是属性列表的“值”对象）、图像（也不是属性列表的“值”对象）、字符串和 URL。UIPasteboard 类提供了专门的 getter 和 setter，使处理这些项目更加容易。你可以把其中每一个都当作剪贴板的属性，因此可以使用点表示法来设置和检索它们。此外，每个属性都有复数形式，允许你将那些项目作为对象数组来访问。

剪贴板属性大大简化了在最常见用例中使用系统剪贴板的过程。属性访问器包括以下这些：



- string—设置或获取剪贴板第一个项目的字符串
- string—设置或获取剪贴板上所有字符串的数组
- image—设置或获取剪贴板第一个项目的图像
- images—设置或获取剪贴板上所有图像的数组
- URL—设置或获取剪贴板第一个项目的 URL
- URLs—设置或获取剪贴板上所有 URL 的数组
- color—设置或获取剪贴板上的第一个颜色
- colors—设置或获取剪贴板上所有颜色的数组

## 检索数据

当使用前面列出的四个特殊类之一时，只需使用关联的属性即可从剪贴板中检索数据。否则，你可以使用 dataForPasteboardType: 方法获取数据。此方法返回剪贴板中第一个项目的数据。剪贴板中的其他任何项目都会被忽略。

如果你需要检索所有匹配的数据，请调用 itemSetWithPasteboardTypes:，然后遍历该集合以检索每个字典。从单个字典键中恢复每个项目所需的数据类型，并从其值中恢复数据。

修改过的剪贴板会发出 UIPasteboardChangedNotification，你可以通过默认的 NSNotificationCenter 观察者监听它。你还可以监视自定义剪贴板，并通过 UIPasteboardRemovedNotification 监听它们的移除。

### 注意

如果你希望成功地将文本数据粘贴到“备忘录”或“邮件”中，请在向剪贴板存储信息时，使用 public.utf8-plain-text 作为你选择的 UTI。使用 string 或 strings 属性会自动强制使用此 UTI。

## 被动更新剪贴板

坦率地说，iOS 的选择和复制界面并不是操作系统中最流畅的元素。有时候，你希望为用户简化流程，同时准备打算与其他应用程序共享的内容。

请考虑配方 11-2。它允许用户使用文本视图输入和编辑文本，同时自动化更新剪贴板的过程。当监视器处于活动状态（通过简单的按钮点击切换）时，文本会在每次编辑时更新剪贴板。这是通过实现文本视图委托方法（textViewDidChange:）来实现的，该方法通过自动将更改分配给剪贴板（updatePasteboard）来响应编辑。

此配方展示了访问和更新剪贴板的相对简单性。

### 配方 11-2 自动将文本复制到剪贴板

```
-(void)updatePasteboard
{
	// 当监视器启用时将文本复制到剪贴板
	if (enableWatcher)
		[UIPasteboard generalPasteboard].string = textView.text;
}

-(void)textViewDidChange:(UITextView *)textView
{
	// 委托方法调用以进行更新
	[self updatePasteboard];
}

-(void)toggle:(UIBarButtonItem *)bbi
{
	// 在标准模式和自动复制模式之间切换
	enableWatcher = !enableWatcher;
	bbi.title = enableWatcher ? @"停止监视" : @"监视";
}
```

**获取此配方的代码**
要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 11 章的文件夹。

## 配方：监视 Documents 文件夹

iOS 文档并未被困在它们的沙箱中。你可以也应该将它们与用户共享。让用户直接控制他们的文档，并让他们访问可能在设备上创建的任何资料。一个简单的 Info.plist 设置即可让 iTunes 显示用户 Documents 文件夹的内容，并允许这些用户按需添加和删除资料。

在未来的某个时候，你可能会使用一个简单的 NSMetadataQuery 监视器来监视你的 Documents 文件夹并报告更新。在撰写本文时，该元数据监视尚未扩展到 iCloud 以外的其他文件夹使用。从 OS X 移植的代码在 iOS 上无法按预期工作。在撰写本文时，iOS 中只有两个可用的搜索域：普遍数据范围和普遍文档范围（即 iCloud 和 iCloud）。在 iOS 中通用功能到来之前，请使用 kqueues。这种较老的技术提供了可扩展的事件通知。使用 kqueue，你可以监视、添加和清除事件。这大致相当于查找正在添加和删除的文件，这是你想要响应的两种主要更新类型。配方 11-3 提供了一个用于监视 Documents 文件夹的 kqueue 实现。

## 启用文档文件共享

要启用文件共享，请在应用程序的 Info.plist 中添加 Application Supports iTunes File Sharing 键，并将其值设置为 YES。你可以直接编辑 plist 或使用 Xcode 提供的编辑器。编辑器可以在 Project > Target > Info 屏幕中的应用目标的 Custom iOS Target Properties 中访问，如图 11-2 所示。在处理原始键和值时，此项称为 UIFileSharingEnabled。iTunes 会在每个设备的应用程序选项卡中列出所有声明支持文件共享的应用程序，如图 11-3 所示。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_482_0.png)

图 11-2 启用 Application Supports iTunes File Sharing，以允许用户通过 iTunes 访问 Documents 文件夹。

## 用户控制

你无法指定哪些类型的项允许存在于 Documents 文件夹中。用户可以添加他们喜欢的任何资料，也可以移除他们想要移除的任何项。然而，他们无法使用 iTunes 界面导航子文件夹。请注意图 11-3 中的收件箱文件夹。这是应用程序间文档共享遗留下来的产物，它不应该在那里。用户无法直接管理该数据，你不应该保留子文件夹以免让他们困惑。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_483_0.png)

图 11-3 每个声明了 UIFileSharingEnabled 的已安装应用程序都列在 iTunes 中设备的应用程序选项卡中。

用户无法像在 iTunes 中删除其他文件和文件夹那样删除收件箱。你的应用程序也不应直接向收件箱写入文件。尊重收件箱的角色，即捕获来自其他应用程序的任何传入数据。当你实现文件共享支持时，在恢复活动状态时始终检查是否存在收件箱，并处理该数据以清除收件箱，并在你的应用程序启动和恢复时将其移除。本章稍后讨论了处理传入文档的最佳实践。

## Xcode 访问

作为开发人员，你不仅可以访问 Documents 文件夹，还可以访问整个应用程序沙箱。使用 Xcode 组织者（Command-Shift-2）> 设备选项卡 > 设备 > 应用程序 > 应用程序名称，可以浏览、上传和下载沙箱中的文件。

通过启用应用程序的 UIFileSharingEnabled 属性并将数据加载到你的 Documents 文件夹来测试基本的文件共享。在这些文件创建之后，使用 Xcode 和 iTunes 来检查、下载和删除它们。

## 扫描新文档

配方 11-3 通过在其 beginGeneratingDocumentNotificationsInPath: 方法中请求 kqueue 通知来工作。在这里，它获取你提供的路径的文件描述符（在这种情况下是 Documents 文件夹），并请求添加和清除事件的通知。它将此功能添加到当前运行循环中，使监视的文件夹更新时能够启用通知。

收到该回调后，它发布一个通知（例如，在 kqueueFired 方法中的自定义 kDocumentChanged），并继续监视新事件。这一切都在主线程上的主要运行循环中运行，因此 GUI 在收到通知后可以响应并更新自身。

以下片段展示了如何使用配方 11-3 的监视器来更新 GUI 中的文件列表。每当内容更改时，更新通知允许应用程序刷新这些目录内容列表：

```
- (void)scanDocuments
{
    NSString *path = [NSHomeDirectory() stringByAppendingPathComponent:@"Documents"];
    items = [[NSFileManager defaultManager] contentsOfDirectoryAtPath:path error:nil];
    [self.tableView reloadData];
}
```

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    [self.tableView registerClass:[UITableViewCell class] forCellReuseIdentifier:@"cell"];
    [self scanDocuments];
    // 对内容更改做出反应
    [[NSNotificationCenter defaultCenter] addObserverForName:kDocumentChanged object:nil queue:[NSOperationQueue mainQueue] usingBlock:^ (NSNotification *notification) {
        [self scanDocuments];
    }];
    // 启动监视器
    NSString *path = [NSHomeDirectory() stringByAppendingPathComponent:@"Documents"];
    helper = [DocWatchHelper watcherForPath:path];
}
```

通过连接设备到 iTunes 来测试此配方。使用 iTunes 应用程序选项卡界面添加和移除项。设备内置的文件列表会实时更新以反映这些更改。

使用配方 11-3 时需要注意一些事项。首先，对于较大的文档，你不应该在被通知文件创建后立即读取该文件。你可能需要轮询文件大小以确定数据是否已停止写入。其次，iTunes 文件共享传输偶尔会停滞。请相应地编写代码。





### 配方 11-3 使用 kqueue 文件监视器

```
#import <fcntl.h>
#import <sys/event.h>

#define kDocumentChanged \
    @"DocumentsFolderContentsDidChangeNotification"

@interface DocWatchHelper : NSObject
@property (strong) NSString *path;
+ (id)watcherForPath:(NSString *)aPath;
@end

@implementation DocWatchHelper
{
    CFFileDescriptorRef kqref;
    CFRunLoopSourceRef rls;
}

- (void)kqueueFired
{
    int     kq;
    struct kevent   event;
    struct timespec timeout = { 0, 0 };
    int     eventCount;

    kq = CFFileDescriptorGetNativeDescriptor(self->kqref);
    assert(kq >= 0);

    eventCount = kevent(kq, NULL, 0, &event, 1, &timeout);
    assert((eventCount >= 0) && (eventCount < 2));

    if (eventCount == 1)
    {
        [[NSNotificationCenter defaultCenter]
            postNotificationName:kDocumentChanged
            object:self];
    }

    CFFileDescriptorEnableCallbacks(self->kqref,
        kCFFileDescriptorReadCallback);
}

static void KCallBack(CFFileDescriptorRef kqRef,
    CFOptionFlags callBackTypes, void *info)
{
    DocWatchHelper *helper =
    (DocWatchHelper *)(__bridge id)(CFTypeRef) info;
    [helper kqueueFired];
}
```

```
-(void)beginGeneratingDocumentNotificationsInPath:
(NSString *)docPath
{
    int dirFD;
    int kq;
    int retVal;
    struct kevent eventToAdd;
    CFFileDescriptorContext context =
    { 0, (void *) (__bridge CFTypeRef) self,
        NULL, NULL, NULL };
    dirFD = open([docPath fileSystemRepresentation], O_EVTONLY);
    assert(dirFD > 0);
    kq = kqueue();
    assert(kq > 0);
    eventToAdd.ident = dirFD;
    eventToAdd.filter = EVFILT_VNODE;
    eventToAdd.flags = EV_ADD | EV_CLEAR;
    eventToAdd.fflags = NOTE_WRITE;
    eventToAdd.data = 0;
    eventToAdd.udata = NULL;
    retVal = kevent(kq, &eventToAdd, 1, NULL, 0, NULL);
    assert(retVal == 0);
    self->kqref = CFFileDescriptorCreate(NULL, kq,
        true, KCallBack, &context);
    rls = CFFileDescriptorCreateRunLoopSource(
        NULL, self->kqref, 0);
    assert(rls != NULL);
    CFRunLoopAddSource(CFRunLoopGetCurrent(), rls,
        kCFRunLoopDefaultMode);
    CFRelease(rls);
    CFFileDescriptorEnableCallbacks(self->kqref,
        kCFFileDescriptorReadCallback);
}
```

```
-(void)dealloc
{
    self.path = nil;
    CFRunLoopRemoveSource(CFRunLoopGetCurrent(), rls,
        kCFRunLoopDefaultMode);
    CFFileDescriptorDisableCallbacks(self->kqref,
        kCFFileDescriptorReadCallback);
}
```

```
+ (id)watcherForPath:(NSString *)aPath
{
    DocWatchHelper *watcher = [[self alloc] init];
    watcher.path = aPath;
    [watcher beginGeneratingDocumentNotificationsInPath:aPath];
    return watcher;
}
@end
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook，然后进入第 11 章对应的文件夹。

## 配方：活动视图控制器

活动视图控制器在 iOS 6 中引入，它将各种数据活动集成到图 11-4 所示的界面中。你只需付出极少的开发成本，该控制器就能让用户将项目复制到剪贴板、发布到社交媒体、通过电子邮件和短信分享等等。内置活动包括 Facebook、Twitter、微博、短信、邮件、打印、复制到剪贴板、将数据指定给联系人以及保存到相机胶卷。iOS 7 新增了一组活动，包括添加到阅读列表、Flickr、Vimeo、微博和 AirDrop。应用也可以定义自己的当前服务，本节稍后会介绍相关内容。当前活动类型的完整列表包括以下各项：

- UIActivityTypePostToFacebook
- UIActivityTypePostToTwitter
- UIActivityTypePostToWeibo
- UIActivityTypeMessage
- UIActivityTypeMail
- UIActivityTypePrint
- UIActivityTypeCopyToPasteboard
- UIActivityTypeAssignToContact
- UIActivityTypeSaveToCameraRoll
- UIActivityTypeAddToReadingList
- UIActivityTypePostToFlickr
- UIActivityTypePostToVimeo
- UIActivityTypePostToTencentWeibo
- UIActivityTypeAirDrop

这个列表中明显缺少两个重要的活动：用于在应用之间共享文档的“用其他应用打开……”（Open in...）以及用于预览文件的“快速查看”（Quick Look）。本章稍后会讨论这两个功能，相关配方将向你展示如何独立支持这些功能，以及在快速查看的情况下，如何将其与活动视图控制器集成使用。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_488_0.png)

图 11-4 UIActivityViewController 类提供系统服务和自定义服务。

## 呈现活动视图控制器

呈现控制器的方式因设备而异。在 iPhone 系列设备上以模态方式显示，在平板设备上以弹出框（popover）方式显示。UIBarButtonSystemItemAction 图标是填充链接到该控制器的栏按钮的绝佳方式。

最棒的是，你几乎不需要做任何工作。用户选择某个活动后，控制器会处理所有后续交互，例如显示邮件或 Twitter 编写表单、将图片添加到设备上的资料库，或将其指定给联系人。

## 活动项目源

配方 11-4 通过代码创建并呈现活动视图控制器。此实现让主类采用 UIActivityItemSource 协议，并将 self 添加到传递给控制器的 items 数组中：

```
UIActivityViewController *activity =
[[UIActivityViewController alloc] initWithActivityItems:@[self]
applicationActivities:nil];
[self presentViewController:activity];
```

UIActivityItemSource（此例中为 self）表示正在被操作的数据。

该协议的两个必需方法提供要处理的项目（将用于该活动的数据）以及该项目的占位符。项目对应于适合给定活动类型的对象。你可以根据传递给回调的活动类型，返回不同的项目。例如，你可能会在推特上发布“我在 App Name 中创作了一首很棒的音乐”，但可能会通过电子邮件发送实际的音频文件。

项目的占位符通常就是作为项目返回的相同数据，除非你有必须处理或创建的对象。在这种情况下，你可以创建一个不含真实数据的占位符对象。

两个回调都在主线程上运行，因此请保持数据量小。如果你需要处理数据，请考虑改用下一节中描述的提供器（provider）。

iOS 7 中引入的可选方法允许委托为你的数据配置更多选项。系统提供了委托方法来返回缩略图预览图像、主题文本以及指定活动类型的 UTI。支持这些元素的活动服务可以使用它们。

## 项目提供器

在前一种方法的基础上，UIActivityItemProvider 类遵循 UIActivityItemSource 协议，使你能够延迟传递数据。它是一种操作（NSOperation），为你提供了在共享前处理数据的灵活性。例如，你可能需要先处理一个大型视频文件才能将其上传到社交分享网站，或者可能需要从较长的音频序列中抽取部分音频进行采样。

子类化提供器类并实现 item 方法。它取代了你通常在使用操作时所用的 main 方法。生成处理后的数据，可以放心地认为该方法将异步运行，不会阻塞用户的交互体验。

## 项目源回调

配方 11-4 将 self 作为其 items 数组的一部分传递给控制器。self 采用了源协议（UIActivityItemSource），因此控制器知道在检索数据项目时使用回调。回调方法使你能够根据每个项目的预期用途来改变数据。使用活动类型（例如 Facebook 或添加到联系人；本节前面已列出）来选择你想要提供的确切数据。在针对不同用途选择分辨率时，这一点尤为重要。打印时，请保持高质量的数据。而在发推时，低分辨率图像可能就能满足需求。

如果你的数据是不变的——也就是说，你传给电子邮件的数据与传给 Facebook 的相同——那么你可以直接提供一个数据项目数组（通常是字符串、图像和 URL），而不必使用 UIActivityItemSource 对象。例如，你可以像这样使用单张图像创建控制器：

```
UIActivityViewController *activity = [[UIActivityViewController alloc]
initWithActivityItems:@[imageView.image]
applicationActivities:nil];
```

这种直接的方式要简单得多。你的主类无需声明项目源协议；你也不需要实现额外的方法。这是管理简单项目活动的快捷简便方式。

你也并不限于传递单个项目。可以根据需要在活动项目数组中包含更多元素。下面的控制器可能会把它的两张图像添加到电子邮件中，或者根据用户的选择将两者都保存到系统相机胶卷中：

```
UIImage *secondImage = [UIImage imageNamed:@"Default.png"];
UIActivityViewController *activity = [[UIActivityViewController alloc]
initWithActivityItems:@[imageView.image, secondImage]
applicationActivities:nil];
```

将活动扩展到使用多个项目，可以让用户在使用你的应用时更高效。

### 配方 11-4 活动视图控制器

```
- (void)presentViewController:(UIViewController *)viewControllerToPresent {
    if (popover) [popover dismissPopoverAnimated:NO];
    if (IS_IPHONE)
    {
        [self presentViewController:viewControllerToPresent
                         animated:YES completion:nil];
    }
    else
    {
        popover = [[UIPopoverController alloc]
                   initWithContentViewController:viewControllerToPresent];
        popover.delegate = self;
        [popover presentPopoverFromBarButtonItem:
                                 self.navigationItem.leftBarButtonItem
                   permittedArrowDirections:UIPopoverArrowDirectionAny
                   animated:YES];
    }
}
```



```
} }

// Popover was dismissed
// (void)popoverControllerDidDismissPopover:
// (UIPopoverController *)aPopoverController
{
    popover = nil;
}
```

```
// Return the item to process
- (id)activityViewController:
    (UIActivityViewController *)activityViewController
    itemForActivityType:(NSString *)activityType
{
    return imageView.image;
}
```

```
// Create and present the view controller
- (void)action
{
    UIActivityViewController *activity =
    [[UIActivityViewController alloc]
        initWithActivityItems:@[self]
        applicationActivities:nil];
    [self presentViewController:activity];
}
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，并进入第 11 章的文件夹。

## 添加服务

每个应用程序都可以通过子类化 `UIActivity` 类并在初始化时将该活动传递给 `UIActivityViewController` 来提供特定于应用程序的服务。这些自定义活动与系统提供的活动一起，在显示的活动视图控制器中可用。

当选定后，自定义活动会显示一个视图控制器，允许用户以某种方式与传递的数据或服务进行交互，例如输入凭据或操作数据。

列表 11-1 介绍了一个骨骼 `UIActivity` 子类，它显示一个简单的文本视图。此自定义活动如图 11-5 中所示，作为“列出项目 (Cookbook)”选项。当点击此图标时，会显示一个自定义视图控制器，显示一个列出活动控制器传递给它的项目的视图。它显示每个项目的类和描述。该视图控制器包含一个处理程序，当用户点击“完成”时，通过发送 `activityDidFinish:` 来更新调用者 `UIActivity` 实例。

为你的活动添加一种完成方式非常重要，特别是当你的控制器没有自然的结束点时。当你的操作将数据上传到 FTP 服务器时，你知道它何时完成。如果它发推特，你知道状态何时发布。在这个例子中，由用户决定此活动何时结束。确保你的视图控制器包含一个弱属性，指向该活动，这样你才能在工作结束后发送 did-finish 方法。

活动类包含许多强制和可选项目。你应该实现以下列表中显示的所有方法。支持自定义活动的方法包括以下项：

- **activityType**—返回一个唯一字符串，描述活动类型。系统提供的活动中该字符串的一个对应项是 `UIActivityTypePostToFacebook`。使用类似的命名方案。此字符串标识特定的活动类型及其功能。列表 11-1 返回“@CustomActivityTypeListItemsAndTypes”，它描述了该活动。

- **activityTitle**—你提供希望在活动控制器中显示的文本。图 11-5 中的自定义文本由此方法返回。在描述你的自定义操作时，使用主动描述。跟随 Apple 的引导，例如使用“保存到相机胶卷”、“打印”和“复制”。你的标题应完成短语“我想要……”，例如，“我想要打印”、“我想要复制”，或者在此例中，“我想要列出项目”。使用标题大小写，除了 to 或 and 等次要单词外，每个单词都大写。

- **activityImage**—返回一个图像供控制器使用。控制器将你的图像转换为单值位图。在透明背景上使用简单的图形来构建图标图像的内容。

- **canPerformWithActivityItems:**—扫描传递的项目并决定你的控制器是否可以处理它们。如果是，返回 YES。

- **prepareWithActivityItems:**—存储传递的项目以备后用（在此处，传递的活动项目被分配给一个局部实例变量）并执行任何必要的预处理。

- **activityViewController**—使用之前传递的活动项，返回一个完全初始化的可呈现视图控制器。此控制器会自动呈现给用户，他或她可以在执行承诺的操作之前自定义选项。

添加自定义活动允许你的应用程序在将功能集成到一致的系统提供接口的同时扩展其数据处理可能性。这是一个强大的 iOS 功能。最强的活动选择与系统服务集成（例如复制到粘贴板或保存到照片集），或提供与设备外 API 的连接，例如 Facebook、Twitter、Dropbox 和 FTP。

此示例简单地列出项目，代表一个弱使用案例。没有理由认为相同的特性不能作为一个普通的屏幕内提供。当你想到操作时，试着跳出应用。将你的用户数据与扩展正常 GUI 的共享和处理功能连接起来。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_493_0.png)

图 11-5 添加你自己的自定义应用程序活动。

### 列表 11-1 应用程序活动

```
// All activities present a view controller. This custom controller
// provides a full-sized text view.
@interface TextViewController : UIViewController
@property (nonatomic, readonly) UITextView *textView;
@property (nonatomic, weak) id<Activity> activity;
@end
```

```
@implementation TextViewController

// Make sure you provide a done handler of some kind, such as this
// (or an integrated button that finishes and wraps up
// (void)done
{
    [_activity activityDidFinish:YES];
}

// Just a super-basic text view controller
// - (instancetype)init
{
    self = [super init];
    if (self) {
        _textView = [[UITextView alloc] init];
        _textView.font = [UIFont fontWithName:@"*Futura*" size:16.0f];
        _textView.editable = NO;

        [self.view addSubview:_textView];
        PREPCONSTRAINTS(_textView);
        STRETCH_VIEW(self.view, _textView);

        // Prepare a Done button
        self.navigationItem.rightBarButtonItem =
            BARBUTTONITEM(@"*Done*", @selector(done));
    }

    return self;
}

@end
```

```
// A custom activity subclass to display a list of source items
@interface MyActivity : UIActivity
@end
```

```
@implementation MyActivity
{
    NSArray *items;
}
```

```
// A unique type name
- (NSString *)activityType
{
    return @"CustomActivityTypeListItemsAndTypes";
}
```

```
// The title listed on the controller
- (NSString *)activityTitle
{
    return @"List Items (Cookbook)";
}
```

```
// A custom image that says "iOS" with a rounded rect edge
// (UIImage *)activityImage
{
    CGRect rect = CGRectMake(0.0f, 0.0f, 75.0f, 75.0f);
    UIGraphicsBeginImageContext(rect.size);
    rect = CGRectInset(rect, 15.0f, 15.0f);
    UIBezierPath *path = [UIBezierPath
        bezierPathWithRoundedRect:rect cornerRadius:4.0f];
    [path stroke];
    rect = CGRectInset(rect, 0.0f, 10.0f);
    NSMutableParagraphStyle *paragraphStyle =
    [[NSMutableParagraphStyle alloc] init];
    paragraphStyle.lineBreakMode = NSLineBreakByWordWrapping;
    paragraphStyle.alignment = NSTextAlignmentCenter;
    NSDictionary *attributes =
    @{NSParagraphStyleAttributeName : paragraphStyle,
      NSFontAttributeName : [UIFont fontWithName:@"Futura"
      size:18.0f]};
    [@"iOS" drawInRect:rect withAttributes:attributes];
    UIImage *image = UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();
    return image;
}
```

```
// Specify if you can respond to these items
// (BOOL)canPerformWithActivityItems: (NSArray *)activityItems
{
    return YES;
}
```

```
// Store the items locally for later use
// (void)prepareWithActivityItems: (NSArray *)activityItems
{
    items = activityItems;
}
```

```
// Return a view controller, in this case one that lists
// its items and their classes
- (UIViewController *)activityViewController
{
    TextViewController *tvc = [[TextViewController alloc] init];
    tvc.activity = self;
    UITextView *textView = tvc.textView;

    NSMutableString *string = [NSMutableString string];
    for (id item in items) {
        [string appendFormat:@"%@\n%@", (item class), (item description)];
    }
    textView.text = string;

    // Make sure to provide some kind of done: handler in
    // your main controller.
    UINavigationController *nav = [[UINavigationController alloc]
        initWithRootViewController:tvc];
    return nav;
}
@end
```

## 项目与活动

为每个项目呈现的活动因你传递的数据类型而异。表 11-1 列出了美国电话上按源数据类型提供的活动：

### 表 11-1 数据类型的活动类型

| 源类型 | 描述 | 提供的活动 |
| :--- | :--- | :--- |
| NSString | 字符串，单个或多个 | 消息、邮件、Twitter、Facebook、复制。 |
| NSAttributedString | 带属性的字符串 | 消息、邮件、Twitter、Facebook、复制。 |
| UIImage | 图像，单个 | 消息、邮件、Twitter、Facebook、保存图像、分配给联系人、复制、打印。 |
| UIImage | 图像，多个 | 消息、邮件、Facebook、保存图像、复制、打印。 |
| UIColor | 颜色 | 复制。 |
| NSURL | URL | 消息、邮件、Twitter、Facebook、添加到阅读列表、复制。使用 assets-library: 方案的 URL 可以与 Facebook 一起使用。mailto: 方案与邮件活动有效，且 sms: 可与消息配合使用。 |




| 源 | 提供的活动 |
| :--- | :--- |
| UIPrintPageRenderer、UIPrintFormatter 和 UIPrintInfo | 打印。 |
| NSDictionary 字典 | 如果对象受支持，则提供针对这些对象的活动。不幸的是，对于不受支持的数组则不成立。 |
| 不支持的项目 | 例如，AVAsset、NSData、NSArray、NSDate 或 NSNumber。无内容，空白视图控制器。 |
| 各类项目 | 所有支持类型的并集（例如，对于字符串加图像，你将获得信息、邮件、Twitter、Facebook、保存图像、分配给联系人、复制、打印）。 |

这些活动可能因区域设置而异。正如你在接下来的示例中所见，预览控制器的支持范围超出了这些基础类型：

- iOS 的快速查看（Quick Look）框架将活动控制器集成到其文件预览中。快速查看提供的活动控制器可以打印和电子邮件发送多种类型的文档。某些文档类型还支持其他活动。
- 文档交互控制器提供“在...中打开”功能，允许你在应用程序之间共享文件。控制器将活动添加到其“选项”式呈现中，将活动与“在...中打开”选项相结合。

## 排除活动

你可以通过向 excludedActivityTypes 属性提供活动类型列表来特定地排除活动：

```
UIActivityViewController *activity =
[[UIActivityViewController alloc]
initWithActivityItems:items
applicationActivities:@[appActivity]];
activity.excludedActivityTypes = @[UIActivityTypeMail];
```

## 配方：快速查看预览控制器

快速查看预览控制器类允许用户预览多种文档类型。此控制器支持文本、图像、PDF、RTF、iWork 文件、Microsoft Office 文档（Office 97 及更高版本，包括 DOC、PPT、XLS 等）以及 CSV 文件。你提供受支持的文件类型，快速查看控制器会将其显示给用户。集成的系统提供的活动视图控制器有助于共享预览的文档，如图 11-6 所示。

推送或呈现你的预览控制器。该控制器适应这两种情况，与导航堆栈和模态呈现协同工作。食谱 11-5 演示了这两种方法。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_498_0.png)

图 11-6 这个快速查看控制器以模态方式呈现，显示用户点击操作按钮后的屏幕。快速查看处理广泛的文档类型，使用户能够在决定对其应用的操作之前查看文件内容。

## 实现快速查看

实现快速查看只需几个简单的步骤：

1. 在你的主控制器类中声明 QLPreviewControllerDataSource 协议。
2. 实现 numberOfPreviewItemsInPreviewController: 和 previewController:previewItemAtIndex: 数据源方法。其中第一个方法返回要预览的项目数量。第二个方法返回索引引用的预览项目。
3. 确保预览项目符合 QLPreviewItem 协议。此协议由两个必需属性组成：预览标题和项目 URL。食谱 11-5 创建了一个符合要求的 QuickItem 类。此类实现了一种绝对最小的方法来支持数据源。

一旦满足这些要求，你的代码就可以创建一个新的预览控制器，设置其数据源，并推送或弹出它。

### 配方 11-5 快速查看

```
@interface QuickItem : NSObject <QLPreviewItem>
@property (nonatomic, strong) NSString *path;
@property (readonly) NSString *previewItemTitle;
@property (readonly) NSURL *previewItemURL;
@end
```

```
@implementation QuickItem

// Title for preview item
- (NSString *)previewItemTitle
{
    return [_path lastPathComponent];
}

// URL for preview item
- (NSURL *)previewItemURL
{
    return [NSURL fileURLWithPath:_path];
}

@end
```

```
#define FILE_PATH [NSHomeDirectory() \
stringByAppendingPathComponent:@"/Documents/PDFSample.pdf"]

@interface TestBedViewController : UIViewController
<QLPreviewControllerDataSource>
@end
```

```
@implementation TestBedViewController
- (NSInteger)numberOfPreviewItemsInPreviewController:
    (QLPreviewController *)controller
{
    return 1;
}

- (id <QLPreviewItem>)previewController:
    (QLPreviewController *)controller
    previewItemAtIndex:(NSInteger)index
{
    QuickItem *item = [[QuickItem alloc] init];
    item.path = FILE_PATH;
    return item;
}
```

```
// Push onto navigation stack
// (void)push
{
    QLPreviewController *controller =
    [[QLPreviewController alloc] init];
    controller.dataSource = self;
    [self.navigationController
     pushViewController:controller animated:YES];
}
```

```
// Use modal presentation
// (void)present
{
    QLPreviewController *controller =
    [[QLPreviewController alloc] init];
    controller.dataSource = self;
    [self presentViewController:controller
                   animated:YES completion:nil];
}
```

```
- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    self.navigationItem.rightBarButtonItem =
    BARBUTTON(@"Push", @selector(push));
    self.navigationItem.leftBarButtonItem =
    BARBUTTON(@"Present", @selector(present));
}
@end
```

### 获取此配方的代码

要找到此食谱的完整示例项目，请让你的浏览器访问 https://github.com/erica/iOS-7-Cookbook 并前往第 11 章的文件夹。

## 配方：使用文档交互控制器

UIDocumentInteractionController 类使应用程序能够向用户呈现交互选项，使用户可以多种方式使用文档文件。通过此类，用户可以利用以下功能：

- iOS 应用间文档共享（即，“在...应用中打开此文档”）
- 使用快速查看进行文档预览
- 活动控制器选项，如打印、共享和社交网络

你之前已在活动视图控制器中见过后两种功能的运行情况。在呈现和行为上，UIDocumentInteractionController 实际上与 UIActivityViewController 非常相似。文档交互类增加了一个强大的应用间共享功能。

控制器提供两种风格，如图 11-7 所示。“在...中打开”风格仅提供“打开为”选项。“选项”风格提供交互选项列表，包括“在...中打开”、快速查看以及任何支持的操作。它本质上是你从标准操作菜单中得到的所有内容，外加“在...中打开”选项。你必须显式添加快速查看回调，但这样做工作量很小。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_501_0.png)

图 11-7 以“在...中打开”风格（左）和选项风格（右）显示的 UIDocumentInteractionController。

## 创建文档交互控制器实例

每个文档交互控制器特定于单个文档文件。该文件通常存储在使用者的 Documents 文件夹中，在此代码片段中由 fileURL 表示：

```
dic = [UIDocumentInteractionController interactionControllerWithURL:fileURL];
```

你提供一个本地文件 URL，并使用“选项”变体（基本上就是操作菜单）或“在...中打开”风格来呈现控制器。通过条形按钮或屏幕上的矩形，以这两种风格之一呈现选项菜单：

- presentOptionsMenuFromRect:inView:animated:
- presentOptionsMenuFromBarButtonItem:animated:
- presentOpenInMenuFromRect:inView:animated:
- presentOpenInMenuFromBarButtonItem:animated:

iPad 使用你传递给呈现的条形按钮或矩形来显示弹出气泡。在 iPhone 上，实现呈现模态控制器视图。正如你预期的那样，在 iPad 上会发生更多的簿记工作，因为用户可以点击其他条形按钮、关闭弹出气泡等。

在呈现关联的控制器后禁用每个 iPad 条形按钮项，并在关闭后重新启用它。这很重要，因为你不想让使用者重新点击正在使用的条形按钮，并且需要处理需要不同的弹出气泡接管的情况。基本上，如果你不仔细监控哪些按钮处于活动状态以及正在使用什么弹出气泡，就会发生各种不愉快的场景。食谱 11-6 防止这些场景。

## 文档交互控制器属性

每个文档交互控制器提供多个属性，可用于你的控制器代理回调：

- **URL** — 此属性允许你查询控制器正在服务的文件。这是你创建控制器时传递的相同 URL。
- **UTI** — 此属性用于确定哪些应用程序可以打开文档。它使用本章前面讨论的系统提供的函数来查找最首选的 UTI 匹配，基于文件名和元数据。你可以手动设置此属性在代码中覆盖它。
- **name** — 此属性提供 URL 的最后路径组件，提供一种快速提供用户可解释名称的方法，而无需手动剥离 URL。
- **icons** — 使用此属性检索当前处理文件类型的图标。声明支持特定文件类型的应用程序在其声明中提供图像链接（很快你会在关于声明文件支持的讨论中看到）。这些图像对应于本章前面提到的存储在 kUTTypeIconFileKey 键下的值。




- 注释——此属性提供了一种将自定义数据与文件一起传递给任何将打开该文件的应用程序的方式。使用此属性没有标准，但是该项必须设置为某个顶级属性列表对象——即字典、数组、数据、字符串、数字和日期。由于没有社区标准，除了开发者在他们自己发布的应用套件之间共享信息的情况外，此属性的使用往往很少。

## 提供文档快速查看支持

通过实现三个委托回调，为控制器添加快速查看支持：

```
#pragma mark QuickLook
- (UIViewController *)
documentInteractionControllerViewControllerForPreview:
(UIDocumentInteractionController *)controller
{
	return self;
}

- (UIView *)documentInteractionControllerViewForPreview:
(UIDocumentInteractionController *)controller
{
	return self.view;
}

- (CGRect)documentInteractionControllerRectForPreview:
(UIDocumentInteractionController *)controller
{
	return self.view.frame;
}
```

这些方法声明将使用哪个视图控制器来呈现预览、哪个视图将承载它，以及预览尺寸的框架。在平板电脑上，你可能偶尔有充分理由使用屏幕占用有限的子视图控制器（例如在分屏视图中，预览只占其中一部分），但对于 iPhone 系列设备，几乎没有任何理由不允许预览占据整个屏幕。

## 检查打开菜单

当你使用文档交互控制器时，选项菜单几乎总会提供有效的菜单选项，尤其是当你实现了快速查看回调时。然而，你可能有一些也可能没有任何“在……中打开”选项可供使用。这些选项取决于你提供给控制器的文件数据以及用户在其设备上安装的应用程序。

当设备上没有安装支持你正在处理的文件类型的应用程序时，就会出现没有打开选项的情况。这可能由一种鲜为人知的文件类型引起，但更常见的原因是用户尚未购买并安装相关应用程序。在使用 iOS 模拟器时，这种情况很常见。

始终检查是否提供“在……中打开”菜单选项。配方 11-6 执行了一个相当丑陋的测试，以查看外部应用程序是否会为给定 URL 提供自身作为呈现者和编辑器。它的做法如下：它创建一个新的临时控制器并尝试呈现它。如果成功，则存在符合要求的文件目标并已安装在设备上。如果不成功，则没有此类应用程序，任何“在……中打开”按钮都应禁用。

在 iPad 上，你必须在 viewDidAppear: 或更晚的时候运行此检查——也就是说，在窗口已经建立之后。该方法在呈现后立即关闭控制器。你的最终用户不应注意到它，并且所有调用都不使用动画。

这显然是一种相当糟糕的实现，但它有一个优点：你可以在布局界面时或开始处理新文件时进行测试。请在 bugreport.apple.com 提交增强请求。

再提醒一点：尽管此测试在主视图上有效（如配方 11-6 中所示），但在 iPad 上以非标准方式在弹出框中呈现时，它可能会导致麻烦。

> **注意**
> 
> 你很少会在同一个应用程序中同时向用户提供选项和“在……中打开”项目。配方 11-6 使用系统提供的操作项目图标作为选项菜单的图标。对于仅使用打开样式的应用程序，你可能希望使用它来代替“在……中打开”文本。

### 配方 11-6 文档交互控制器

```
@implementation TestBedViewController

{
    NSURL    *fileURL;
    UIDocumentInteractionController *dic;
    BOOL    canOpen;
}

#pragma mark QuickLook
- (UIViewController *)
documentInteractionControllerViewControllerForPreview:
    (UIDocumentInteractionController *)controller
{
    return self;
}

- (UIView *)documentInteractionControllerViewForPreview:
    (UIDocumentInteractionController *)controller
{
    return self.view;
}

- (CGRect)documentInteractionControllerRectForPreview:(UIDocumentInteractionController *)controller
{
    return self.view.frame;
}

#pragma mark Options / Open in Menu
// Clean up after dismissing options menu
- (void)documentInteractionControllerDidDismissOptionsMenu:
(UIDocumentInteractionController *)controller
{
    self.navigationItem.leftBarButtonItem.enabled = YES;
    dic = nil;
}

// Clean up after dismissing open menu
- (void)documentInteractionControllerDidDismissOpenInMenu:
(UIDocumentInteractionController *)controller
{
    self.navigationItem.rightBarButtonItem.enabled = canOpen;
    dic = nil;
}

// Before presenting a controller, check to see if there's an
// existing one that needs dismissing
- (void)documentInteractionControllerDidDismissOpenInMenu:
(UIDocumentInteractionController *)controller
{
    if (dic)
    {
        [dic dismissMenuAnimated:YES];
        self.navigationItem.rightBarButtonItem.enabled = canOpen;
        self.navigationItem.leftBarButtonItem.enabled = YES;
    }
}

// Present the options menu
- (void)action:(UIBarButtonItem *)bbi
{
    [self dismissIfNeeded];
    dic = [UIDocumentInteractionController interactionControllerWithURL:fileURL];
    dic.delegate = self;
    self.navigationItem.leftBarButtonItem.enabled = NO;
    [dic presentOptionsMenuFromBarButtonItem:bbi animated:YES];
}

// Present the open-in menu
- (void)open:(UIBarButtonItem *)bbi
{
    [self dismissIfNeeded];

    dic = [UIDocumentInteractionController
           interactionControllerWithURL:fileURL];
    dic.delegate = self;

    self.navigationItem.rightBarButtonItem.enabled = NO;
    [dic presentOpenInMenuFromBarButtonItem:bbi animated:YES];
}

#pragma mark Test for Open-ability
- (BOOL)canOpen:(NSURL *)aFileURL
{
    UIDocumentInteractionController *tmp =
    [UIDocumentInteractionController
     interactionControllerWithURL:aFileURL];

    BOOL success =
    [tmp presentOpenInMenuFromRect:CGRectMake(0, 0, 1, 1)
                          inView:self.view animated:NO];
    [tmp dismissMenuAnimated:NO];

    return success;
}

- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];

    // Only enable right button if the file can be opened
    canOpen = [self canOpen:fileURL];
    self.navigationItem.rightBarButtonItem.enabled = canOpen;
}

#pragma mark View management
- (void)loadView
{
    self.view = [[UIView alloc] init];

    self.view.backgroundColor = [UIColor whiteColor];
    self.navigationItem.rightBarButtonItem =
    BARBUTTON(@"Open in ...", @selector(open:));
    self.navigationItem.leftBarButtonItem =
    SYSBARBUTTON(UIBarButtonSystemItemAction,
                 @selector(action:));

    NSString *filePath = [NSHomeDirectory()
                          stringByAppendingPathComponent:@"/Documents/DICImage.jpg"];
    fileURL = [NSURL fileURLWithPath:filePath];
}
@end
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 11 章的文件夹。

## 配方：声明文档支持

应用程序文档不限于应用程序创建或从互联网下载的文件。正如你在配方 11-6 中发现的，应用程序可以处理某些文件类型。它们可以打开从其他应用程序传递过来的项目。你已经从发送方的角度看到了文档共享，即使用“在……中打开”控制器将文件导出到其他应用程序。现在是从接收方角度审视它的时候了。

应用程序在其 Info.plist 属性列表中声明对特定文件类型的支持。启动服务系统读取此数据，并创建文档交互控制器使用的文件到应用程序的关联。

尽管你可以直接编辑属性列表，但 Xcode 在 Project > Target > Info 屏幕中提供了一个简单的表单。打开 Document Types 部分，它位于 Custom iOS Target Properties 下方。单击 + 可添加新的受支持文档类型。图 11-8 显示了接受 JPEG 图像文档的应用程序会是什么样子。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_507_0.png)

图 11-8 在 Xcode 的 Target > Info 屏幕中声明受支持的文档类型。

此声明包含三个基本细节：

- 名称——名称既是必需的，也是任意的。它应该能够描述所涉及的文档类型，但在 iOS 上它也有点像是事后补充。此字段在 Macintosh 上使用更有意义（它是 Finder 使用的“种类”字符串），但它不是可选的。



一个或多个 UTI——将你的类型指定为一个或多个 UTI。此示例仅指定 public.jpeg。列出多个项目时，请在项目之间添加逗号。例如，你可能有一个图像文档类型，可打开 public.jpeg、public.tiff 和 public.png。当你需要限制文件支持时，请枚举具体类型。尽管声明 public.image 会涵盖所有三种类型，但它也可能允许打开不受支持的图像样式。

处理程序排名——启动服务处理程序排名描述应用如何看待自身与处理此文件类型的竞争应用之间的关系。Owner 表示这是一个创建此类文件的原生应用。Alternate（如图 11-8 所示）提供次级查看器。你需要在附加文档类型属性中手动添加 LSHandlerRank 键。

你可以选择性地指定图标文件。这些图标在 OS X 中用作文档图标，与 iOS 世界的重叠很少。你可能看到这些项目的唯一场景是在 iTunes 的“App”标签页中，当你使用“文件共享”部分添加和移除项目时。图标通常为 320x320（UTTypeSize320IconFile）和 64x64（UTTypeSize64IconFile），并且通常仅限于你的应用创建且为其定义了自定义类型的文件。

在底层，Xcode 使用此交互式表单在应用的 Info.plist 中构建 CFBundleDocumentTypes 数组。以下代码片段展示了图 11-8 中的信息在 Info.plist 形式下的样子：

```
<key>CFBundleDocumentTypes</key>
<array>
<dict>
<key>CFBundleTypeIconFiles</key>
<array/>
<key>CFBundleTypeName</key>
<string>jpg</string>
<key>LSHandlerRank</key>
<string>Alternate</string>
<key>LSItemContentTypes</key>
<array>
<string>public.jpeg</string>
</array>
</dict>
</array>
```

## 创建自定义文档类型

当你的应用构建新类型的文档时，你应在 Target > Info 编辑器的 Exported UTIs 部分声明它们，如图 11-9 所示。这会向系统注册对此文件类型的支持，并将你标识为该类型的所有者。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_509_0.png)

图 11-9 在 Target > Info 编辑器的 Exported UTIs 部分声明自定义文件类型。

要定义新类型，请提供一个自定义 UTI（此处为 com.sadun.cookbookfile）、文档图像（64 和 320 尺寸），并指定一个用于标识文件类型的文件名扩展名。与声明文档导出支持一样，Xcode 会将导出的声明数组构建到项目的 Info.plist 文件中。对于图 11-9 所示的声明，该内容可能如下所示：

```
<key>UTExportedTypeDeclarations</key>
<array>
    <dict>
        <key>UTTypeConformsTo</key>
        <array>
            <string>public.text</string>
        </array>
        <key>UTTypeDescription</key>
        <string>Cookbook</string>
        <key>UTTypeIdentifier</key>
        <string>com.sadun.cookbookfile</string>
        <key>UTTypeSize320IconFile</key>
        <string>cookbook320.icns</string>
        <key>UTTypeSize64IconFile</key>
        <string>cookbook.icns</string>
        <key>UTTypeTagSpecification</key>
        <dict>
            <key>public.filename-extension</key>
            <string>cookbook</string>
        </dict>
    </dict>
</array>
```

如果你将此添加到项目中，你的应用应该能够使用 com.sadun.cookbookfile UTI 打开任何带有 cookbook 扩展名的文件。

## 实现文档支持

当你的应用提供文档支持时，你应在每次变为活动状态时检查 Inbox 文件夹：

```objc
- (void)applicationDidBecomeActive:(UIApplication *)application
{
    // perform inbox test here
}
```

具体来说，检查 Documents 文件夹中是否出现了 Inbox 文件夹。如果出现，你应将其中项目移动到它们应处的位置，通常位于主 Documents 目录中。清空 Inbox 后，将其删除。这能提供最佳用户体验，尤其是在通过 iTunes 进行文件共享时，Inbox 及其作用可能会让用户感到困惑。

将项目移动到 Documents 时，请检查名称冲突，并使用备用路径名（通常通过附加一个连字符后跟一个数字）以避免覆盖任何现有文件。Recipe 11-7 帮助为目标路径查找备用名称。它在尝试一千次后放弃。说真的，你的用户中不应有人存放这么多重复的文档名称。如果他们真的这样，那么你的整体应用设计一定存在严重问题。

Recipe 11-7 逐步说明了扫描 Inbox 并将文件移动到正确位置的繁琐细节。它在清空后移除 Inbox。如你所见，任何此类方法都高度依赖文件管理器。它主要涉及处理任务过程中可能出现的所有错误组合情况。对于小型文件支持，处理 Inbox 应该很快。如果你必须处理大型文件，例如视频或音频，请确保在自己的操作队列上执行此处理。

如果你计划支持 public.data 文件（它将打开任何内容），你可能希望使用 UIDocumentView 实例来显示这些文件。有关 iOS 可以在这些视图中显示和不能显示哪些文档类型的详细信息，请参阅 Technical Q&A QA1630（http://developer.apple.com/library/ios/qa/qa1630.html）。除了简单 HTML 之外，Web 视图还可以呈现大多数音频和视频资源，以及 Excel、Keynote、Numbers、Pages、PDF、PowerPoint 和 Word 资源。

### 配方 11-7 处理传入文档

```objc
#define DOCUMENTS_PATH [NSHomeDirectory() \
stringByAppendingPathComponent:@"Documents"]
#define INBOX_PATH [DOCUMENTS_PATH \
stringByAppendingPathComponent:@"Inbox"]

@implementation InboxHelper

+ (NSString *)findAlternativeNameForPath:(NSString *)path
{
    NSString *ext = path.pathExtension;
    NSString *base = [path stringByDeletingPathExtension];
```

```objc
for (int i = 1; i < 999; i++)
{
    NSString *dest =
    [NSString stringWithFormat:@"%@-%d.%@", base, i, ext];
    // if the file does not yet exist, use this destination path
    if (![[NSFileManager defaultManager]
        fileExistsAtPath:dest])
        return dest;
}
NSLog(@"Exhausted possible names for file %@. Bailing.",
    path.lastPathComponent);
return nil;
}
```

```objc
- (void)checkInboxProcessInbox
{
    // Does the Inbox exist? If not, we're done
    BOOL isDir;
    if (![[NSFileManager defaultManager]
        fileExistsAtPath:INBOX_PATH isDirectory:&isDir])
        return;
    NSError *error;
    BOOL success;
    // If the Inbox is not a folder, remove it
    if (isDir)
    {
        success = [[NSFileManager defaultManager]
            removeItemAtPath:INBOX_PATH error:&error];
        if (!success)
        {
            NSLog(@"Error deleting Inbox file (not directory): %@.",
                error.localizedFailureReason);
            return;
        }
    }
}
```

```objc
// Retrieve a list of files in the Inbox
NSArray *fileArray = [[NSFileManager defaultManager]
    contentsOfDirectoryAtPath:INBOX_PATH error:&error];
if (!fileArray)
{
    NSLog(@"Error reading contents of Inbox: %@",
```

```objc
error.localizedFailureReason);
return;
}

// Remember the number of items
NSUInteger initialCount = fileArray.count;

// Iterate through each file, moving it to Documents
// (NSString *filename in fileArray)
{
    NSString *source = [INBOX_PATH
                        stringByAppendingPathComponent:filename];
    NSString *dest = [DOCUMENTS_PATH
                      stringByAppendingPathComponent:filename];

    // Is the file already there?
    BOOL exists =
        [[NSFileManager defaultManager] fileExistsAtPath:dest];
    if (exists) dest = [self findAlternativeNameForPath:dest];
    if (!dest)
    {
        NSLog(@"*Error: File name conflict not resolved*");
        continue;
    }

    // Move file into place
    success = [[NSFileManager defaultManager]
               moveItemAtPath:source toPath:dest error:&error];
    if (!success)
    {
        NSLog(@"*Error moving file from Inbox: %@*",
              error.localizedFailureReason);
        continue;
    }
}

// Inbox should now be empty
fileArray = [[NSFileManager defaultManager]
             contentsOfDirectoryAtPath:INBOX_PATH error:&error];
if (!fileArray)
{
    NSLog(@"*Error reading contents of Inbox: %@*",
          error.localizedFailureReason);
    return;
}
```




```objective-c
if (fileArray.count)
{
    NSLog(@"Error clearing Inbox. %d items remain",
        fileArray.count);
    return;
}

// Remove the inbox
success = [[NSFileManager defaultManager]
    removeItemAtPath:INBOX_PATH error:&error];
if (!success)
{
    NSLog(@"Error removing inbox: %@",
        error.localizedFailureReason);
    return;
}

NSLog(@"Moved %d items from the Inbox", initialCount);
}
@end
```

### 获取本配方代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，并进入第 11 章对应的文件夹。

## 配方：创建基于 URL 的服务

Apple 的内置应用程序提供了多种可通过 URL 调用访问的服务。你可以让 Safari 打开网页、打开 Maps 显示地图，或使用 mailto: 风格的 URL 开始在 Mail 中撰写邮件。URL scheme（URL 方案）指的是 URL 中出现在冒号之前的第一部分，例如 http 或 ftp。

这些服务之所以能工作，是因为 iOS 知道如何将 URL scheme 与应用程序匹配。以 http: 开头的 URL 会在 Mobile Safari 中打开。mailto: URL 始终链接到 Mail。你可能不知道的是，你可以定义自己的 URL scheme 并在你的应用程序中实现它们。并非所有标准 scheme 都受 iOS 支持。例如，FTP scheme 就无法使用。

自定义 scheme 使得每当 Mobile Safari 或其他应用程序打开该类型的 URL 时，都能启动相应的应用程序。例如，如果你的应用程序注册了 xyz:，那么 xyz: 链接会直接转到你的应用程序进行处理，并传递给应用程序委托的 URL 打开方法。这里你不需要添加任何特殊代码。如果你只是想运行一个应用程序，那么添加该 scheme 并打开 URL 就能实现跨应用程序启动。

处理器（handler）扩展了启动功能，使应用程序能够对传递给它的 URL 做一些处理。它们可能会打开特定的数据文件、获取某个名称、显示某张图片，或以其他方式处理调用中包含的信息。

## 声明 Scheme

要声明你的 URL scheme，请编辑 Target > Info 编辑器中的 URL Types 部分（见图 11-10），并列出你将使用的 URL scheme。此声明生成的 Info.plist 部分如下所示：

```
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>com.sadun.urlSchemeDemonstration</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>x-yzx</string>
        </array>
    </dict>
</array>
```

![](img/7fb1770b24e24978c260ab0c4aeba5d4_514_0.png)

图 11-10 在 Target > Info 编辑器的 URL Types 部分添加自定义 URL scheme。

CFBundleURLTypes 条目由一个数组组成，其中的字典描述了应用程序可以打开和处理的 URL 类型。每个字典都相当简单。每个字典包含两个键：一个 CFBundleURLName（定义一个任意标识符）和一个 CFBundleURLSchemes 数组。

schemes 数组提供了一组属于该抽象名称的前缀。你可以添加一个 scheme，也可以添加多个。下面的示例只声明了一个。你可能希望在你的名称前加上 x（例如 x-sadun-services）。尽管 iOS 家族不属于任何标准组织，但 x 前缀表示这是一个未注册的名称。x-callback-url 的规范草案正在 http://x-callback-url.com 上开发中。

出现了许多非正式的注册表，使 iOS 开发者可以在集中的列表中共享他们的 scheme。你可以发现想要使用的服务，也可以推广你提供的服务。每个注册表都列出了服务及其 URL scheme，并描述了其他开发者如何使用这些服务。其中一些注册表包括 http://handleopenurl.com、http://wiki.akosma.com/iPhone_URL_Schemes 和 http://appolicious.com/iPhone。

## 测试 URL

你可以测试某个 URL 服务是否可用。如果 UIApplication 的 canOpenURL: 方法返回 YES，就可以保证 openURL: 能够启动另一个应用程序来打开该 URL。

```
if ( [[UIApplication sharedApplication] canOpenURL:url] )
    [[UIApplication sharedApplication] openURL:aURL];
```

这并不能保证该 URL 有效——只能保证它的 scheme 已正确注册到某个现有的应用程序。

## 添加处理器方法

要处理 URL 请求，你需要实现配方 11-8 中所示的 URL 专用应用程序委托方法。遗憾的是，只有当应用程序已经在运行时，才保证该方法会被触发。如果应用程序没有运行，而是由 URL 请求启动的，那么控制权会先交给启动方法（will- 和 did-finish）。

你要确保正常的 application:didFinishLaunchingWithOptions: 方法返回 YES。这样控制权才能传递给 application:openURL:sourceApplication:annotation:，从而处理传入的 URL。

### 配方 11-8 提供 URL Scheme 支持

```
// Called if the app is open or if didFinishLaunchingWithOptions returns YES
// (BOOL)application:(UIApplication *)application
openURL:(NSURL *)url
sourceApplication:(NSString *)sourceApplication
annotation:(id)annotation
{
    NSString *logString = [NSString stringWithFormat:
        @"DID OPEN: URL[%@] App[%@] Annotation[%@]\n*",
        url, sourceApplication, annotation];
    tvc.textView.text =
        [logString stringByAppendingString:tvc.textView.text];
    return YES;
}

// Make sure to return YES
- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    _window = [[UIWindow alloc]
        initWithFrame:[[UIScreen mainScreen] bounds]];
    tvc = [[TestBedViewController alloc] init];
    UINavigationController *nav = [[UINavigationController alloc]
        initWithRootViewController:tvc];
    window.rootViewController = nav;
    [window makeKeyAndVisible];
    return YES;
}
```

### 获取本配方代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，并进入第 11 章对应的文件夹。

## 小结

想要在应用程序之间共享数据并利用系统提供的操作吗？本章将向你展示如何做到。你将读到 UTI 以及它们如何用于指定跨应用程序的数据角色。你已经看到剪贴板是如何工作的，以及如何与 iTunes 共享文件。你将读到关于监视文件夹的内容，并了解如何实现自定义 URL。你已经深入了解了活动视图控制器和文档交互控制器，并看到了如何为从打印到复制再到预览的各种功能添加支持。在离开本章之前，这里有几点想法供你带走：

-   你并不局限于 Apple 提供的内置 UTI，但当你决定添加自己的 UTI 时，应该效仿 Apple 的做法。务必使用自定义的反向域名命名，并在导出的定义中尽可能添加更多细节（公共 URL 定义页面、典型图标和文件扩展名）。精确性很重要。

-   一致性（conformance）数组有助于你判断正在处理的是哪一类事物。知道自己在处理的是一张图片，而不是比如文本文件或电影，可以帮助你更好地处理与任何文件关联的数据。

-   Documents 文件夹属于用户，而不属于你。记住这一点，并对该目录进行尊重用户的管理。

-   当你在寻找数据分享的一站式方案时，很难找到比活动视图控制器更好的解决方案。它易于使用、易于呈现，这一个控制器就能完成一支军队的工作，将你的应用与 iOS 系统提供的服务集成起来。

-   出于种种原因，许多开发者过去使用自定义 URL scheme，但文档交互控制器往往提供了更好的替代方案。使用这个控制器来提供用户所需的应用间交互，并且不要害怕引入注释（annotation）支持，以帮助缓解应用之间的过渡。

-   除非有设备上的应用能够支撑那个按钮，否则不要提供“用……打开”菜单选项。你在本章中读到的解决方案很粗糙，但使用它总比通过客户支持来应对愤怒、沮丧或困惑的用户要好。考虑提供一个警告框，以该方法为支撑，说明何时没有其他可用的应用。




# Core Data 初探

iOS 的 Core Data 框架提供了持久化数据解决方案。你的应用程序可以查询和更新 Core Data 的托管数据存储。借助 Core Data，你可以获得一个基于 Cocoa Touch 的对象接口，将关系型数据管理从 SQL 查询中解脱出来，带入 iOS 开发的 Objective-C 世界。Core Data 提供了驱动你的表视图（table view）和集合视图（collection view）实例的完美技术。

本章介绍 Core Data。它提供了足够的实操指南，让你尝鲜这项技术，并为进一步学习 Core Data 提供一个起点。读完本章后，你将看到 Core Data 在 iOS 中的实际应用，并对这项技术有一个整体的概览。

## 介绍 Core Data

Core Data 简化了应用程序创建和使用持久化对象（称为托管对象）的方式。在 3.x SDK 之前，所有数据管理和 SQL 访问都留给一个相当低级的库。那并不美观，使用也不容易。自那以后，Core Data 加入了 Cocoa Touch 框架家族，为 iOS 带来了强大的数据管理解决方案。Core Data 提供了一个灵活的基础架构，提供了用于处理持久化数据存储的工具，以及为完整的对象生命周期生成解决方案的工具。

Core Data 位于模型-视图-控制器（MVC）范式中的模型部分。它理解应用程序特定的数据必须在应用程序的 GUI 之外定义和控制，即使它在驱动该界面。Core Data 与表视图和集合视图实例完美集成。Cocoa Touch 的获取结果控制器类（fetched-results controller class）在设计时就考虑到了这些类型的类。它提供了有用的属性和方法，支持数据源和委托集成。

## 实体和模型

实体位于 Core Data 层级的顶层。它们描述了存储在数据库中的对象。实体提供了虚拟的饼干切模，规定了每个数据对象如何创建。当你构建新对象时，实体详细说明了组成每个对象的属性和关系。每个实体都有一个名称，Core Data 使用它来在应用程序运行时检索实体描述。

你在模型文件中构建实体。每个链接 Core Data 框架的项目都包含一个或多个模型文件。这些 .xcdatamodeld 文件定义实体、它们的属性和关系。

## 构建模型文件

通过在 Xcode 中创建一个新的数据模型文件来创建你的模型。某些 iOS 模板允许你将 Core Data 作为项目的一部分包含进来。否则，你可以通过从 Xcode 菜单中选择文件 > 新建 > 文件，然后选择 iOS > Core Data > 数据模型来创建这些 Xcode 模型文件。接下来，为你的新文件输入一个名称（此示例使用 Person），勾选你的项目的目标，然后点击保存。Xcode 创建该模型文件并将其添加到你的项目中（例如，Person.xcdatamodeld）。点击文件导航器中的 .xcdatamodeld 文件，在编辑器窗口中打开它，如 图 12-1 所示。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_519_0.png)

图 12-1 Xcode 的编辑器使你可以为你的 Core Data 应用程序构建托管对象定义。

你可以通过点击编辑器窗口左下角附近的添加实体按钮，将新实体（基本上是对象类）添加到左侧列表中。通过点击右下角的添加属性按钮，添加属性（基本上是实体的实例变量）。双击任何单个实体或属性名称以更改它；使用类型弹出菜单设置属性的类型。

使用编辑器的中间部分自定义你的属性和关系。关系是实体在数据库中相互关联的可选方式。右侧的检查器提供上下文相关的设置。在 图 12-1 中，它显示 Person 实体的 emailAddress 属性的详细信息。

实体编辑器提供两种布局样式。通过点击编辑器面板右下角的编辑器样式按钮，在表视图和对象图之间切换。

图 12-1 中显示的详细表样式提供了模型中定义的每个实体、属性和关系的列表。对象图提供你所定义实体的基于网格的可视化呈现，允许你可视化和编辑实体关系——即实体如何相互关联。例如，一个父母可以有几个孩子和一个配偶。一个部门可能包括成员，一个经理可能服务于几个委员会。

## 属性和关系

每个实体可以包含属性，这些属性存储信息，如姓名、出生日期、头衔等。与实体对应的 Objective-C 对象表达由这些属性定义的属性。

每个实体还可以定义关系，即对象之间的链接。这些关系可以是单一的，使用一对一关系（配偶、雇主），也可以是多个（孩子、信用卡账户），使用一对多关系。此外，关系应该是相互的，提供逆向关系（我的孩子，他的父母）。

选择一个实体以开始添加属性。选中实体后，点击编辑器面板右下角的添加属性按钮。（或者点击并长按此按钮，选择添加属性、添加关系或添加获取属性。）每个属性都有一个名称和一个数据类型，就像你定义实例变量一样。

关系提供指向其他对象的指针。在使用图形编辑器时，你可以按住控制键拖拽来创建它们。箭头表示项目中不同实体之间的关系。

在最简单的层面上，即使 Core Data 提供了完全功能的关系数据库，你只使用一个实体而没有关系也能工作。大多数 iOS 应用程序不需要高水平的复杂性。一个带有分区属性的平面数据库就是你驱动表视图和集合视图所需的全部。

要构建 图 12-1 中的模型，创建一个 Person 实体并添加以下七个属性：emailAddress、gender、givenName、middleInitial、occupation、surname 和 section。将每个类型设置为 String。

## 构建对象类

创建你的实体定义后，保存你对数据模型文件的更改。选择左侧列中的一个实体，然后从 Xcode 菜单中选择编辑器 > 创建 NSManagedObject 子类。选择你的数据模型和你打算管理的实体（或多个实体）。保存到项目文件夹，选择你要添加类的组，然后点击创建。Xcode 根据你的实体描述生成类文件。自动生成的 Person 类看起来如下：

```
@interface Person : NSManagedObject

@property (nonatomic, strong) NSString *section;
@property (nonatomic, strong) NSString *emailAddress;
@property (nonatomic, strong) NSString *gender;
@property (nonatomic, strong) NSString *givenName;
@property (nonatomic, strong) NSString *middleInitial;
@property (nonatomic, strong) NSString *occupation;
@property (nonatomic, strong) NSString *surname;

@end

@implementation Person

@dynamic section;
@dynamic emailAddress;
@dynamic gender;
@dynamic givenName;
@dynamic middleInitial;
@dynamic occupation;
@dynamic surname;

@end
```

每个属性对应一个字符串属性。当你使用其他属性类型时，它们的属性将相应地对应（例如，NSDate、NSNumber、NSData）。如果你添加了一对多关系，你会看到一个集合。@dynamic 指令在运行时创建属性访问器。

## 创建上下文

在 Core Data 中，实体提供描述。对象是你从实体规范创建的实际类实例。这些实例都继承自 NSManagedObject 类，代表数据库中的条目。

Core Data 对象位于托管对象上下文中。这些上下文是 NSManagedObjectContext 的实例，每个代表你应用程序内的一个对象空间。这

本章使用单一对象上下文，尽管在你自己的应用中可能需要更复杂的实现，主要是为了支持多线程的 Core Data 访问。

在这个单一对象上下文的示例中，你在应用程序启动时建立你的上下文，并使用该上下文处理所有针对已存储数据的对象获取请求。上下文的故事始于从应用程序包中加载你创建的任何模型。你无需指定任何名称：

```
// Init the model
NSManagedObjectModel *managedObjectModel =
    [NSManagedObjectModel mergedModelFromBundles:nil];
```

接下来，创建一个存储协调器并将其连接到应用程序沙盒中的一个文件（即存储）。协调器管理你的应用程序中托管对象模型与本地文件之间的关系。你提供一个文件 URL，指定在哪里保存数据。此代码片段使用 NSSQLiteStoreType，它使用标准的 SQLite 二进制格式创建一个文件：

```
// Create the store coordinator
NSPersistentStoreCoordinator *persistentStoreCoordinator =
    [[NSPersistentStoreCoordinator alloc]
    initWithManagedObjectModel:managedObjectModel];
```

```
// Connect to the data store (on disk)
NSURL *url = [NSURL fileURLWithPath:dataPath];
if (![persistentStoreCoordinator
    addPersistentStoreWithType:NSSQLiteStoreType
    configuration:nil URL:url options:nil error:&error])
{
    NSLog(@"Error creating persistent store coordinator: %@",
        error.localizedFailureReason);
    return;
}
```

最后，你创建实际的上下文并设置一个属性指向刚才创建的协调器：

```
// Create a context and assign to the context property
_context = [[NSManagedObjectContext alloc] init];
_context.persistentStoreCoordinator = persistentStoreCoordinator;
```

## 添加数据

NSEntityDescription 类允许你将新对象插入到你的上下文中。这让你能够添加新的数据条目来填充你的文件。提供一个实体名称和你正在使用的上下文：

```
// Create new object
- (NSManagedObject *)newObject
{
    NSManagedObject *object = [NSEntityDescription
        insertNewObjectForEntityForName:entityName
        inManagedObjectContext:_context];

    return object;
}
```

该请求会返回一个新的托管对象供你操作。在收到新的托管对象后，你可以随意对其进行自定义，然后保存上下文：

```
// Save
- (BOOL)save {
    NSError __autoreleasing *error;
    BOOL success = [_context save:&error];
    if (!success) {
        NSLog(@"Error saving context: %@", error.localizedFailureReason);
    }
    return success;
}
```

典型的调用模式如下：创建一个或多个新对象，设置它们的属性，然后保存。你可以使用上述方法在数据库中插入一个新的 Person 实体，如下所示：

```
Person *person = (Person *)[dataHelper newObject];
person.givenname = @"Chris";
person.surname = @"Zahn";
person.section = [person.surname substringToIndex:1];
person.occupation = @"Editor";
[dataHelper save];
```

请注意，这里的 section 属性源自 surname（姓氏）。在几乎每个基本的 iOS 应用程序中，你都会希望添加一个 section 属性，以便 Core Data 可以根据某种共同联系对条目进行分组。属性名称并不重要；你只需将其作为参数传递即可。section 很容易识别和记忆。高级用户会编写一个方法来提供他们的分组标准，而不是像本例那样硬编码。

此代码片段创建了一种按姓氏首字母分组的方法。当你想按其他属性分组时，要么遍历你的数据以更新你用于分区的属性，要么为你的获取请求提供不同的属性。这种灵活性使得从按姓氏首字母分组切换到按职业分组变得容易。本章稍后部分将讨论获取请求以及查询你的 Core Data 存储。

不要将 iOS 中的 sections（用于表格视图和集合视图）与排序混淆，排序是你在 Core Data 中遇到的另一个概念。Sections 指定对象集合内的分组。排序控制每个 section 内项目的排列顺序。

## 检查数据文件

如果你在模拟器中运行前面的代码，可以很容易地检查 Core Data 创建的 SQLite 文件。导航到模拟器文件夹（~/Library/Application Support/iPhone Simulator/Applications，其中 Firmware 是当前固件版本；例如，7.0），然后进入应用程序本身的文件夹。

存储在 Documents 文件夹中（取决于创建持久存储时使用的 URL），一个 SQLite 文件包含了你创建数据库表示。命令行 sqlite3 实用程序允许你通过执行 .dump 操作来检查内容：

```
$ sqlite3 Person.sqlite
SQLite version 3.7.13 2012-07-17 17:46:21
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite> .dump
PRAGMA foreign_keys=OFF;
BEGIN TRANSACTION;
CREATE TABLE Z_PERSON ( Z_PK INTEGER PRIMARY KEY, Z_ENT INTEGER, Z_OPT INTEGER,
ZNAMELADDRESS VARCHAR, ZZONDER VARCHAR, ZGIVENNAMES VARCHAR, ZMIDDLEINITIAL VARCHAR,
ZOCCUPATION VARCHAR, ZSECTION VARCHAR, ZSURNAME VARCHAR );
INSERT INTO "Z_PERSON" VALUES(1,1,1,'Christopher','Robinson','frobinson@fooamail.com','','male','Christopher','L','Home','care aides','C','Robinson','Christopher');
INSERT INTO "Z_PERSON" VALUES(2,1,1,'Nicholas','JuaanGrant@spambob.com','','male','Nicholas','J','Steadicam operator','','N','Grant','');
INSERT INTO "Z_PERSON" VALUES(3,1,1,'Joseph','Treeces@spambob.com','','male','Joseph','J','','She machine operator','J','','Treeces');
INSERT INTO "Z_PERSON" VALUES(4,1,1,'Helen','Shaffer@dodgt.com','','female','Helen','E','','Coin vending and amusement machine servicer','','','Shaffer');
CREATE TABLE Z_METADATA (Z_ENT INTEGER PRIMARY KEY, Z_NAME VARCHAR, Z_SUPER INTEGER,
Z_MAX INTEGER);
INSERT INTO "Z_PRIMARYKEY" VALUES(1,'Person',0,3000);
CREATE TABLE Z_METADATA (Z_VERSION INTEGER PRIMARY KEY, Z_UUID VARCHAR(255), Z_PLIST
BLOB);
INSERT INTO "Z_METADATA" VALUES(1,'5B5B282B-1464-4CBB-BCBA-92778817A04','X6720C669374303D601020304050607090A0B0D0F501B8A53574F72654D68646
56C6657273696E6849656678476696696572735101484530505723697347656836547261605776
726565657273696E6850194853537467625646D6465C566572369684817681365753845353746
F7265547970655F10125F85314574656616375756D4056576565C5F102C52048533746F7265466565C
5665723696E68461736865365657273696845A1015019D1A0B0C565650572369684F102D0261538
54795061A6D904848BC3DFEC486199DCD1540A071C87F899EA565351469746551321003081536
5672793868899BC6C59F0F200000000000101000000000010000000000000000000000000000
0004F');
COMMIT;
sqlite> .quit
```

在这里，你可以看到几个 SQL 表定义，它们存储了每个对象的信息以及用于存储你在代码中构建的实例的插入命令。虽然我们极力建议你避免直接使用 sqlite 操作 Core Data 存储，但它提供了关于 Core Data 底层机制的宝贵见解。

## 查询数据库

通过执行获取请求从数据库中检索对象。获取请求描述了你选择对象的搜索标准。它被传递给 Core Data，并用于初始化一个结果对象，该对象包含一个满足这些条件的已获取对象的数组。下面是一个示例获取方法，它将获取结果保存到与辅助类属性关联的局部实例变量（_fetchedResultsController）中：

```
- (void)fetchItemsMatching:(NSString *)searchString
    forAttribute:(NSString *)attribute
    sortingBy:(NSString *)sortAttribute
{
    // Build an entity description
    NSEntityDescription *entity = [NSEntityDescription
        entityForName:entityName inManagedObjectContext:context];
    // Init a fetch request
    NSFetchRequest *fetchRequest = [[NSFetchRequest alloc] init];
    fetchRequest.entity = entity;
    [fetchRequest setFetchBatchSize:0];
    // Apply an ascending sort for the items
    NSSortDescriptor *sortDescriptor = sortAttribute ?
        [[NSSortDescriptor alloc] initWithKey:sortAttribute ascending:YES] :
        [NSSortDescriptor defaultSortDescriptor];
    NSArray *descriptors = @[sortDescriptor];
    fetchRequest.sortDescriptors = descriptors;
    // Optional setup predicate
    if (searchString && attribute) fetchRequest.predicate =
        [NSPredicate predicateWithFormat:@"%K contains[cd] %@",
            attribute, searchString];
    // Perform the fetch
    NSError __autoreleasing *error;
    _fetchedResultsController = [[NSFetchedResultsController alloc]
        initWithFetchRequest:fetchRequest managedObjectContext:context
        sectionNameKeyPath:@"section" cacheName:nil];
    if (![fetchedResultsController performFetch:&error])
        NSLog(@"Error fetching data: %@", error.localizedFailureReason);
}
```




## 设置获取请求

获取请求描述你希望如何搜索数据。此过程从检索给定实体名称的实体描述开始。对于 Person 实体，该名称为 @"Person"。描述指定你想要搜索的数据种类。

创建一个新的获取请求，使用你刚刚检索到的实体描述和批大小对其进行初始化。批大小为 0 表示无限请求。如果你想限制返回结果的数量，请将批大小设置为正数。

每个请求必须至少包含一个排序描述符。此方法使用排序键按升序排序（ascending:YES）。与实体名称一样，排序键是一个字符串（例如，@"surname"）。使用描述符数组设置获取请求的 sortDescriptors 属性。

获取请求使用可选谓词将结果缩小到符合特定规则的项目。当调用者提供适当的 searchString 和 attribute 参数时，此方法会创建形如 attribute contains[cd] searchString 的谓词。

这种形式会创建不区分大小写的文本匹配；contains 后的 [cd] 表示不区分大小写和不区分变音符号的匹配。变音符号是伴随字母的小标记，例如变音符号（¨）上的点或西班牙语 n 上方的波浪号（~）。

%@ 格式会将一个项目直接包含在谓词中，例如这里使用的搜索字符串。%f 格式指定实体属性。如果你没有使用它，谓词 ’surname’ contains [cd] ’u’ 将始终返回 true，因为 surname 中的第二个字母是 u。使用 %K 来匹配属性，而不是属性的名称。

对于更复杂的查询，你可以指定复合谓词。复合谓词允许你使用 AND、OR 和 NOT 等标准逻辑运算组合简单谓词。NSCompoundPredicate 类使用组件谓词构建复合谓词。你也可以跳过复合谓词类，直接在简单的 NSPredicate 文本中包含 AND、OR 和 NOT 表示法。

**注意** 谓词提供了用于筛选和搜索数据的强大机制。Apple 的《谓词编程指南》全面介绍了谓词的创建和使用。参见 https://developer.apple.com/library/ios/DOCUMENTATION/Cocoa/Conceptual/Predicates/predicates.html。

## 执行获取

为每个查询创建一个新的获取结果控制器。使用获取请求、上下文和分区名称键路径对其进行初始化。你可以始终使用 @"section"，并确保为对象定义 section 属性；通常，需求并不复杂。

控制器还使用缓存名称参数。缓存可减少生成具有分区和索引的结构化数据所产生的开销。当数据未更改时，多个获取请求会被忽略，从而最大限度降低应用程序生命周期内与获取请求相关的成本。用于缓存的名称是任意的。可以使用 nil 来防止缓存，或者以字符串形式提供名称。此方法使用 nil 以避免与修改获取请求相关的错误。

最后，执行获取。如果成功，该方法返回 true。如果失败，它会更新你通过引用传递的错误，以便你了解获取失败的原因。

获取是同步的。当此方法返回时，你可以立即使用获取结果控制器的 fetchedObjects 属性中的对象数组。以下示例演示如何使用此方法获取数据，其中请求搜索与文本框字符串匹配的姓氏，并在文本视图中列出匹配的数据：

```
- (void)list
{
    if ([textField.text length] == 0) return;

    [dataHelper fetchItemsMatching:textField.text
        forAttribute:@"surname" sorting:@"surname"];
    NSMutableString *string = [NSMutableString string];
    for (Person *person in dataHelper.fetchedResultsController.fetchedObjects)
    {
        NSString *entry = [NSString stringWithFormat: @"%@, %@\n",
            person.surname, person.givenName,
            person.middleInitial, person.occupation];
        [string appendString:entry];
    }
    textView.text = string;
}
```

## 移除对象

从扁平数据库中移除对象很简单：只需告诉上下文删除一个对象并保存结果。以下是两个方法，用于从数据库中删除一个对象或所有对象：

```
// Delete one object
// (BOOL)deleteObject:(NSManagedObject *)object
{
    [self fetchData];

    if ([_fetchedResultsController.fetchedObjects count] == 0) return NO;
    [context deleteObject:object];

    return [self save];
}
```

```
// Delete all objects
- (BOOL)clearData
{
    [self fetchData];
    if (![fetchedResultsController.fetchedObjects.count]) return YES;
    for (NSManagedObject *entry in
        _fetchedResultsController.fetchedObjects)
        [_context deleteObject:entry];
    return [self save];
}
```

处理关系可能比简单移除对象稍微困难一些。Core Data 在写出数据之前会确保内部一致性，如果无法确保，则会抛出错误。一些使用交叉引用的模型会变得复杂。在某些数据模型中，你必须清除残留引用，然后才能安全地从持久存储中移除对象。如果你不清除引用，对象可能会指向已删除的项目，并导致意外失败。

为避免此问题，请在数据模型检查器中设置 Core Data 删除规则。删除规则控制对象如何响应删除尝试。你可以拒绝（Deny）删除请求，以确保在允许删除对象之前关系没有任何连接。Nullify 会在删除对象之前重置反向关系。Cascade 会删除对象及其所有关系，例如，你可以使用级联一次性删除整个部门（包括其成员）。No Action 确保关系所指向的对象不受影响，即使这些对象指回即将被删除的项目。

Xcode 在检测到非双向关系时会发出警告。避免不平衡的关系，以简化代码并提供更好的内部一致性。如果你无法避免非双向项目，则需要在创建删除方法时将它们考虑在内。

## 配方：使用 Core Data 作为表格数据源

iOS 上的 Core Data 与表格视图紧密配合。NSFetchedResultsController 类包含一些功能，可简化 Core Data 对象与表格数据源的集成。正如你在以下小节中所见，获取结果类的许多属性和方法从一开始就是为表格支持而设计的。

### 索引路径访问

获取结果类在两个方向上提供对象-索引路径集成。你可以通过调用 objectAtIndexPath: 使用索引路径从获取的对象数组中恢复对象。你可以通过调用 indexPathForObject: 查询与获取对象关联的索引路径。这两个方法既适用于分区表格，也适用于扁平表格——即，所有数据仅使用单个分区的表格。

### 分区键路径

sectionNameKeyPath 属性将托管对象属性链接到分区名称。此属性有助于确定每个托管对象属于哪个分区。你可以随时直接设置此属性，也可以在设置获取结果控制器时初始化它。

配方 12-1 使用名为 section 的属性来区分分区，尽管你可以为此键路径使用任何属性名称。在此示例中，此属性被设置为每个对象名称的第一个字符，以将托管对象分配到某个分区。将键路径设置为 nil 可生成没有分区的扁平表格。

### 分区组

使用控制器的 sections 属性恢复分区子组。此属性返回一个分区集合，每个分区存储其 section 属性映射到相同字母的托管对象。

每个返回的分区都实现 NSFetchedResultsSectionInfo 协议。此协议确保分区可以报告其对象和 numberOfObjects、其名称以及 indexTitle——即出现在快速参考索引上的标题，该索引可选地显示在表格上方和右侧。

### 索引标题

获取结果控制器的 sectionIndexTitles 属性从获取数据中的分区生成分区标题列表。对于配方 12-1，该数组包含单字母标题。默认实现使用每个分区键的值返回所有已知分区的列表。

另外两个实例方法 sectionIndexTitleForSectionName: 和 sectionForSectionIndexTitle:atIndex: 提供分区标题查找功能。第一个方法为分区名称返回标题。第二个方法通过标题查找分区。重写这些方法，以使用与分区名称键中存储的数据不匹配的分区标题。

### 表格就绪

正如你所了解的属性和方法所揭示的，获取结果实例是表格就绪的。配方 12-1 展示了所有标准表格方法，这些方法已适配 Core Data 获取结果。如你所见，用于创建和管理分区的每个方法都很小。内置的 Core Data 访问功能将这些方法减少到每个一两行。这是因为创建和访问分区的所有工作都直接交给 Core Data 处理。初始化每个获取数据请求的调用指定了用于分区的数据属性。然后 Core Data 接管并执行其余工作。

图 12-2 显示了配方 12-1 构建的界面。它提供了一个功能齐全的表格，包含分区标题和浮动索引。




![](img/7fb1770b24e24978c260ab0c4aeba5d4_530_0.png)

图 12-2 食谱 12-1 使用最少的编程代码创建了一个功能齐全的数据表。核心数据（Core Data）驱动所有这些功能，从单元格内容到章节标题再到索引。

## 注意

在本章的食谱之间，请重置模拟器或从设备上删除 Hello World 应用程序，因为它们都使用同一个数据库文件（Person.sqlite），该文件将保留在“文稿”文件夹中。

### 配方 12-1 使用核心数据构建分节表格

```objc
#pragma mark Data Source
// Number of sections
- (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView
{
    return dataHelper.fetchedResultsController.sections.count;
}
// Rows per section
- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    id <NSFetchedResultsSectionInfo> sectionInfo =
    dataHelper.fetchedResultsController.sections[section];
    return sectionInfo.numberOfObjects;
}
```

```objc
// Return the title for a given section
- (NSString *)tableView:(UITableView *)tableView titleForHeaderInSection:(NSInteger)section
{
    NSArray *titles = [dataHelper.fetchedResultsController sectionIndexTitles];
    if (titles.count < section)
        return @"Error";
    return titles[section];
}
```

```objc
// Section index titles
- (NSArray *)sectionIndexTitlesForTableView:(UITableView *)aTableView
{
    return [dataHelper.fetchedResultsController sectionIndexTitles];
}
```

```objc
// Populate a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    UITableViewCell *cell =
    [tableView dequeueReusableCellWithIdentifier:@"cell" forIndexPath:indexPath];
    Person *person =
    (Person *)[dataHelper.fetchedResultsController objectAtIndexPath:indexPath];
    cell.textLabel.text = person.fullname;
    return cell;
}
```

```objc
#pragma mark Delegate
- (void)didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    // When a row is selected, update title accordingly
    Person *person =
    [(Person *)[[dataHelper fetchedResultsController] objectAtIndexPath:indexPath]];
    self.title = person.fullname;
}
```

### 获取该配方的代码

要查找此食谱的完整示例项目，请打开浏览器访问 https://github.com/erica/iOS-7-Cookbook 并进入第 12 章的文件夹。

## 配方：搜索表格与核心数据

核心数据存储旨在与 NSPredicate 高效协作。谓词允许你创建获取请求，该请求仅选择符合谓词规则的管理对象。向获取请求中添加谓词可以将获取结果限制为匹配的对象。食谱 12-2 利用了本章前文介绍的谓词，为表格视图添加搜索功能。

用户可以搜索姓氏与其输入的搜索字符串匹配的条目。随着表格顶部搜索栏中的文本变化，搜索栏的代理会接收 searchBar:textDidChange: 回调。进而，该回调方法会执行新的获取操作，并以该字符串作为搜索基础。

只需对食谱 12-1 进行少量修改即可支持表格内的搜索，如食谱 12-2 所示：

- loadView 方法添加了一个搜索控制器；viewDidAppear: 方法将搜索框滚动到不可见的位置。
- 章节索引扩展以包含一个搜索图标，并且用于索引的方法尊重该图标，通过滚动搜索控制器框架到可见区域。
- 搜索栏代理方法在搜索框内容变化时获取新结果。它们提交一个新的核心数据获取请求，并使用这些结果来填充表格视图。

总之，这些少量修改创建了一个由搜索字段驱动的表格，可以响应用户发起的查询。正如食谱 12-1 和 12-2 所示，让表格视图与核心数据配合工作所花费的工作量出奇地少。

### 配方 12-2 使用带有谓词的获取请求

```objc
// Section index titles plus search
- (NSArray *)sectionIndexTitlesForTableView:(UITableView *)aTableView
{
    if (aTableView == searchController.searchResultsTableView)
        return nil;
    return [[NSArray arrayWithObject:UITableViewIndexSearch] arrayByAddingObjectsFromArray:[dataHelper.fetchedResultsController sectionIndexTitles]];
}
```

```objc
// Allow scrolling to search bar
- (NSInteger)tableView:(UITableView *)tableView sectionForSectionIndexTitle:(NSString *)title atIndex:(NSInteger)index
{
    if (title == UITableViewIndexSearch)
    {
        [self.tableView scrollRectToVisible:searchController.searchBar.frame animated:NO];
        return -1;
    }
    return [dataHelper.fetchedResultsController.sectionIndexTitles indexOfObject:title];
}
```

```objc
// Return a cell specific to the table being shown
- (UITableViewCell *)tableView:(UITableView *)aTableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    [aTableView registerClass:[UITableViewCell class] forCellReuseIdentifier:@"cell"];
    UITableViewCell *cell =
    [aTableView dequeueReusableCellWithIdentifier:@"cell" forIndexPath:indexPath];
    Person *person = [dataHelper.fetchedResultsController objectAtIndexPath:indexPath];
    cell.textLabel.text = person.fullname;
    return cell;
}
```

```objc
// Handle cancel by fetching all data
- (void)searchBarCancelButtonClicked:(UISearchBar *)aSearchBar
{
    aSearchBar.text = @"";
    [dataHelper fetchData];
}
```

```objc
// Handle search field update by fetching matching entries
- (void)searchBar:(UISearchBar *)aSearchBar textDidChange:(NSString *)searchText
{
    [dataHelper fetchItemsWatching:aSearchBar.text forAttribute:@"surname" sortingBy:nil];
}
```

```objc
// Set up search and Core Data
- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.tableView = [[UITableView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    // Create a search bar
    UISearchBar *searchBar =
    [[UISearchBar alloc] initWithFrame:CGRectMake(0.0f, 0.0f, 0.0f, 44.0f)];
    searchBar.autocorrectionType = UITextAutocorrectionTypeNo;
    searchBar.autocapitalizationType = UITextAutocapitalizationTypeNone;
    searchBar.keyboardType = UIKeyboardTypeAlphabet;
    searchBar.delegate = self;
    self.tableView.tableHeaderView = searchBar;

    // Create the search display controller
    searchController = [[UISearchDisplayController alloc] initWithSearchBar:searchBar contentsController:self];
    searchController.searchResultsDataSource = self;
    searchController.searchResultsDelegate = self;

    // Establish Core Data
    dataHelper = [[CoreDataHelper alloc] init];
    dataHelper.entityName = @"Person";
    dataHelper.defaultSortAttribute = @"surname";

    // Check for existing data
    BOOL firstRun = [dataHelper hasStore];

    // Set up Core Data
    [dataHelper setupCoreData];
    if (firstRun)
    {
        [self initializeData];
    }

    [dataHelper fetchData];
    [self.tableView reloadData];
}
```

```objc
// Hide the search bar
- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    NSIndexPath *path = [NSIndexPath indexPathForRow:0 inSection:0];
    [self.tableView scrollToRowAtIndexPath:path atScrollPosition:UITableViewScrollPositionTop animated:NO];
}
```

### 获取该配方的代码

要查找此食谱的完整示例项目，请打开浏览器访问 https://github.com/erica/iOS-7-Cookbook 并进入第 12 章的文件夹。

## 配方：向核心数据表格视图添加编辑功能

你已经看到表格视图如何很好地整合静态数据。现在是将该技术提升到下一个层次的时候了。食谱 12-3 演示了如何为表格展示和支撑表格的核心数据存储添加编辑功能。

这个食谱的大部分代码看起来应该很熟悉。它的代码基于你在第 9 章“创建和管理表格视图”中阅读过的基本编辑。用户通过轻点 + 添加新行，通过滑动手势或进入编辑模式删除行。所有其他功能，包括搜索表格和章节索引，都保持原样。

在这个食谱中，新数据加载自一组虚假联系人，由 fakenamegenerator.com 提供。当用户轻点 + 时，应用程序会从其集合中将一个随机姓名加载到数据库中。

为了将表格编辑引入核心数据领域，你应进行许多适应性修改。在构建你的表格实现时，应考虑的议题包括撤销/重做支持、用户控制限制以及使用控制器委托进行数据更新。

### 添加撤销/重做支持

核心数据惊人地简化了表格撤销/重做支持。它提供这些操作的自动支持，并且需要的编程工作量很少。通过创建核心数据上下文时分配一个撤销管理器来添加此支持：

```objc
_context = [[NSManagedObjectContext alloc] init];
_context.persistentStoreCoordinator = persistentStoreCoordinator;
_context.undoManager = [[NSUndoManager alloc] init];
_context.undoManager.levelsOfUndo = 999;
```

与所有其他撤销/重做支持一样，主要控制器必须在屏幕显示时成为第一响应者。标准的第一响应者方法组包括 canBecomeFirstResponder（返回 YES）、viewDidAppear:（控制器视图


一出现就成为第一响应者），以及 viewWillDisappear:（当控制器视图离开屏幕时，它会放弃第一响应者身份）：

```objective-c
-(BOOL)canBecomeFirstResponder
{
    return YES;
}
```

```objective-c
-(void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    [self becomeFirstResponder];

    if (dataHelper.numberOfEntities == 0) return;

    // Hide the search bar
    NSIndexPath *path = [NSIndexPath indexPathForRow:0 inSection:0];
    [self.tableView scrollToRowAtIndexPath:path
        atScrollPosition:UITableViewScrollPositionTop animated:NO];
}
```

请注意，只有当表格至少包含一个条目时，此搜索栏才会滚动到屏幕外。配方 12-2 中不需要这种变通方法。在用户可以通过添加和删除条目直接控制内容的表格中，完全有可能表格在显示时没有任何数据。

## 创建撤销事务

通过将 Core Data 更新括入撤销分组中，将它们构建为撤销事务。beginUndoGrouping 和 endUndoGrouping 调用分别出现在上下文更新之前和之后。指定一个描述刚刚执行的操作的操作名称。此操作名称主要用于摇动撤销支持（例如，“撤销删除？”）。它还有助于记录你所表达的操作。

以下撤销分组示例中使用的花括号纯粹是风格上的。你不需要将它们包含在代码中。提供它们是为了突出撤销分组所基于的事务性：

```objective-c
// Delete request
if (editingStyle == UITableViewCellEditingStyleDelete)
{
    NSManagedObject *object = [dataHelper.fetchedResultsController
        objectAtIndexPath:indexPath];
    NSUndoManager *manager = dataHelper.context.undoManager;
    [manager beginUndoGrouping];
    [manager setActionName:@"Delete*"];
    {
        [dataHelper.context deleteObject:object];
    }
    [manager endUndoGrouping];
    [dataHelper save];
}
```

此代码片段中的三个调用（开始、结束以及设置操作名称）确保 Core Data 可以反转其操作。只需付出极少的努力，你的应用就能获得一个完整的撤销管理系统，这要归功于 Core Data。请注意，任何撤销/重做历史都不会在退出应用后保留。每次应用启动时，堆栈都会重置。

## 重新思考编辑

在使用由 Core Data 驱动的表格时，配方 12-3 不允许用户重新排序行。这是因为其获取请求对数据进行排序，而不是由用户排序。配方 12-3 的 tableView:canMoveRowAtIndexPath: 方法将结果硬编码为 NO。是的，你可以通过引入自定义行位置属性来绕过这一点。大多数时候你不会想这么做。配方 12-3 展示了一个常见用例。

类似地，请确保将任何数据库编辑与你的数据源协调一致。对于由 Core Data 驱动的表格，这些更改可能来自用户请求（滑动、按 + 等），也可能来自撤销管理器。通过将获取结果控制器设置为委托，每当数据因撤销操作而更新时，你都会知道。每当数据发生变化时，使用获取结果委托回调重新加载你的数据。

### 配方 12-3 将表格编辑适配到 Core Data

```objective-c
// Update items in the navigation bar
- (void)setBarButtonItems
{
    // Expire any ongoing operations
    if (dataHelper.context.undoManager.isUndoing ||
        dataHelper.context.undoManager.isRedoing)
    {
        [self performSelector:@selector(setBarButtonItems)
            withObject:nil afterDelay:0.1f];
        return;
    }

    UIBarButtonItem *undo = UIBarButtonItem_TARGET(
        UIBarButtonSystemItemUndo,
        dataHelper.context.undoManager, @selector(undo));
    undo.enabled = dataHelper.context.undoManager.canUndo;
    UIBarButtonItem *redo = SYSBARBUTTON_TARGET(
        UIBarButtonSystemItemRedo,
        dataHelper.context.undoManager, @selector(redo));
    redo.enabled = dataHelper.context.undoManager.canRedo;
    UIBarButtonItem *add = SYSBARBUTTON(
        UIBarButtonSystemItemAdd, @selector(addItem));
    self.navigationItem.leftBarButtonItems = @[add, undo, redo];
}

// Refetch data
-(void)refresh
{
    // If searching, fetch search results, otherwise all data
    if (searchController.searchBar.text)
    {
        [dataHelper fetchItemsMatching:searchController.searchBar.text
            forAttribute:@"username" sortingBy:nil];
    }
    else
    {
        [dataHelper fetchData];
    }
    dataHelper.fetchedResultsController.delegate = self;
    // Reload tables
    [self.tableView reloadData];
    [searchController.searchResultsTableView reloadData];
    // Update bar button items
    [self setBarButtonItems];
}

// Respond to section changes
-(void)controller:(NSFetchedResultsController *)controller
    didChangeSection:(id <NSFetchedResultsSectionInfo>)sectionInfo
            atIndex:(NSUInteger)sectionIndex
      forChangeType:(NSFetchedResultsChangeType)type
{
    if (type == NSFetchedResultsChangeDelete)
    {
        [self.tableView deleteSections:
            [NSIndexSet indexSetWithIndex:sectionIndex]
                withRowAnimation:UITableViewRowAnimationAutomatic];
    }
    if (type == NSFetchedResultsChangeInsert)
    {
        [self.tableView insertSections:
            [NSIndexSet indexSetWithIndex:sectionIndex]
                withRowAnimation:UITableViewRowAnimationAutomatic];
    }
    sectionHeadersAffected = YES;
}

// Respond to item changes
- (void)controller:(NSFetchedResultsController *)controller
    didChangeObject:(id)anObject
       atIndexPath:(NSIndexPath *)indexPath
     forChangeType:(NSFetchedResultsChangeType)type
      newIndexPath:(NSIndexPath *)newIndexPath
{
    UITableView *tableView = self.tableView;

    if (type == NSFetchedResultsChangeInsert)
    {
        [tableView insertRowsAtIndexPaths:[NSArray arrayWithObject:newIndexPath]
            withRowAnimation:UITableViewRowAnimationAutomatic];
    }
    if (type == NSFetchedResultsChangeDelete)
    {
        [tableView deleteRowsAtIndexPaths:[NSArray arrayWithObject:indexPath]
            withRowAnimation:UITableViewRowAnimationAutomatic];
    }
}

// Prepare for updates
- (void)controllerWillChangeContent:
    (NSFetchedResultsController *)controller
{
    sectionHeadersAffected = NO;
    [self.tableView beginUpdates];
}

// Apply updates
- (void)controllerDidChangeContent:
    (NSFetchedResultsController *)controller
{
    [self.tableView endUpdates];

    // Update section headers if needed
    if (sectionHeadersAffected)
    {
        [self.tableView reloadSections:
            [NSIndexSet indexSetWithIndexesInRange:
                NSMakeRange(0, self.tableView.numberOfSections)]
                    withRowAnimation:UITableViewRowAnimationNone];
    }
    [self setBarButtonItems];
}
```

```objective-c
// Only allow editing on the main table
- (BOOL)tableView:(UITableView *)aTableView
    canEditRowAtIndexPath:(NSIndexPath *)indexPath
{
    if (aTableView == searchController.searchResultsTableView) return NO;
    return YES;
}
```

```objective-c
// No reordering allowed
- (BOOL)tableView:(UITableView *)tableView
    canMoveRowAtIndexPath:(NSIndexPath *)indexPath
{
    return NO;
}
```

```objective-c
- (void)addItem
{
    // Surround the "add" functionality with undo grouping
    NSUndoManager *manager = dataHelper.context.undoManager;
    [manager beginUndoGrouping];
    {
        Person *person = (Person *)[dataHelper newObject];
        [self setupNewPerson:person];
    }
    [manager endUndoGrouping];
    [manager setActionName:@"Add"];
    [dataHelper save];
}
```

```objective-c
// Handle deletions
- (void)tableView:(UITableView *)tableView
    commitEditingStyle:(UITableViewCellEditingStyle)editingStyle
     forRowAtIndexPath:(NSIndexPath *)indexPath
{
    // delete request
    if (editingStyle == UITableViewCellEditingStyleDelete)
    {
        NSManagedObject *object = [dataHelper.fetchedResultsController
            objectAtIndexPath:indexPath];
        NSUndoManager *manager = dataHelper.context.undoManager;
        [manager beginUndoGrouping];
        {
            [dataHelper.context deleteObject:object];
        }
        [manager endUndoGrouping];
        [manager setActionName:@"Delete"];
        [dataHelper save];
    }
}
```

```objective-c
// Toggle editing mode
- (void)setEditing:(BOOL)isEditing animated:(BOOL)animated
{
    [super setEditing:isEditing animated:animated];
    [self.tableView setEditing:isEditing animated:animated];

    NSIndexPath *path = [self.tableView
        indexPathForSelectedRow];
    if (path)
    {
        [self.tableView deselectRowAtIndexPath:path
            animated:YES];
    }

    [self setBarButtonItems];
}
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 12 章的文件夹。

## 配方：由 Core Data 驱动的集合视图

将配方 12-3 从表格转换为集合视图需要一些工作，但工作量并不算大。去掉搜索视图控制器，移除索引视图，稍微更新编辑功能，并将控制器类从表格切换为集合。图 12-3 展示了结果。此集合视图显示与表格相同的数据，提供可选单元格、编辑以及撤销/重做支持。

重构的故事从数据模型开始。配方 12-4 添加了一个新属性，即名为 ImageData 的二进制数据项。该图像由每个人的名和姓构建而成，并以二进制格式保存。这个额外属性使集合视图能够将每个数据条目呈现为可重用的图像，其大小适合每个姓名。




![](img/7fb1770b24e24978c260ab0c4aeba5d4_542_0.png)

图 12-3 配方 12-4 构建了一个由 Core Data 驱动的集合视图。

数据源方法都从表格视图版本更新为集合视图版本。有些只需稍作改动。分区数量和每个分区项目数的方法换成了集合视图的对应方法，而其内部实现基本保持不变。

另一些则经历了更大的改造。cell-for-item 方法得到了彻底重写，因为单元格的构建是为了展示图像，而不是用文本填充标题。配方 12-4 不包含搜索视图控制器以及索引视图和头部回调。最后，配方 12-4 添加了一个自定义单元格尺寸布局方法，使每个视图的尺寸与其内嵌图像的尺寸相匹配。该布局是集合视图中的一个重要组成部分，但在表格视图中并不需要。

编辑操作也受到影响，不再围绕单元格动画展开。配方 12-4 没有通过基于表格的 commitEditingStyle 方法来提供删除支持，而是添加了一个独立的 deleteItem 方法，与配方 12-3 中使用的 addItem 方法相对应。

右侧用于在表格中进入和退出编辑模式的栏按钮，现在变成了一个 Delete 按钮，只要集合视图中选中了任何项目，它就会启用。导航栏中其余提供撤销和重做支持的项目，以及支撑它们的那些方法，从表格视图到集合视图的迁移保持不变。

其他部分没有太多变化，这正是你在 MVC 开发中所预期的。Core Data 模型方法与配方 12-3 中使用的完全相同。UIKit 提供的视图都是现成的组件。只有控制器部分需要或接受了更新，这使得这次重构练习变得简单。

### 配方 12-4 Core Data 集合视图

```
#pragma mark Data Source
// Return the number of sections
- (NSInteger)numberOfSectionsInCollectionView:
    (UICollectionView *)collectionView
{
    if (dataHelper.numberOfEntities == 0) return 0;
    return dataHelper.fetchedResultsController.sections.count;
}

// Return the number of items per section
- (NSInteger)collectionView:(UICollectionView *)collectionView
    numberOfItemsInSection:(NSInteger)section
{
    id <NSFetchedResultsSectionInfo> sectionInfo =
        dataHelper.fetchedResultsController.sections[section];
    return sectionInfo.numberOfObjects;
}

// This method builds images into collection view cells
- (UICollectionViewCell *)collectionView:
    (UICollectionView *) aCollectionView
    cellForItemAtIndexPath:(NSIndexPath *)indexPath
{
    UICollectionViewCell *cell = [self.collectionView
        dequeueReusableCellWithReuseIdentifier:@"cell"
        forIndexPath:indexPath];
    Person *person = [dataHelper.fetchedResultsController
        objectAtIndexPath:indexPath];
    UIImage *image = [UIImage imageWithData:person.imageData];
    cell.backgroundColor = [UIColor clearColor];
    UIImageView *imageView = (UIImageView *)[cell.contentView viewWithTag:IMAGEVIEW_TAG];
    if (!imageView) {
        imageView = [[UIImageView alloc] initWithImage:image];
        imageView.tag = IMAGEVIEW_TAG;
        [cell.contentView addSubview:imageView];
    }
    imageView.frame = CGRectMake(0.0f, 10.0f, image.size.width, image.size.height);
    imageView.image = image;

    cell.selectedBackgroundView = [[UIView alloc] init];
    cell.selectedBackgroundView.backgroundColor = [UIColor redColor];

    return cell;
}
```

```
// Return the size for layout
- (CGSize)collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
    sizeForItemAtIndexPath:(NSIndexPath *)indexPath
{
    Person *person = [dataHelper.fetchedResultsController
        objectAtIndexPath:indexPath];
    UIImage *image = [UIImage imageWithData:person.imageData];
    return CGSizeMake(image.size.width, image.size.height + 20.0f);
}
```

```
#pragma mark Delegate methods
- (void)collectionView:(UICollectionView *)aCollectionView
    didSelectItemAtIndexPath:(NSIndexPath *)indexPath
{
    [self setBarButtonItems];
}
```

```
#pragma mark Editing and Undo
- (void)setBarButtonItems
{
    // Delegate requires a selected item
    self.navigationItem.rightBarButtonItem.enabled =
        (self.collectionView.indexPathsForSelectedItems.count != 0);
}

// Set up undo/redo items
UIBarButtonItem *undo =
    SYSBARBUTTON_TARGET(UIBarButtonSystemItemUndo,
        self.dataHelper.context.undoManager, @selector(undo));
undo.enabled = self.dataHelper.context.undoManager.canUndo;
UIBarButtonItem *redo =
    SYSBARBUTTON_TARGET(UIBarButtonSystemItemRedo,
        self.dataHelper.context.undoManager, @selector(redo));
redo.enabled = self.dataHelper.context.undoManager.canRedo;
UIBarButtonItem *add =
    SYSBARBUTTON(UIBarButtonSystemItemAdd, @selector(addItem));
self.navigationItem.leftBarButtonItems = @[add, undo, redo];
```

```
// Refresh the data, update the view
- (void)refresh
{
    [dataHelper fetchData];
    dataHelper.fetchedResultsController.delegate = self;
    [self.collectionView reloadData];
    [self performSelector:@selector(setBarButtonItems)
        withObject:nil afterDelay:0.0];
}

- (void)controllerDidChangeContent:
    (NSFetchedResultsController *)controller
{
    // Respond to data change from undo controller
    // [self refresh];
}
```

```
// Add a new item
- (void)addItem
{
    NSUndoManager *manager = dataHelper.context.undoManager;
    [manager beginUndoGrouping];
    {
        Person *person = (Person *)[dataHelper newObject];
        [self setupNewPerson:person];
    }
    [manager endUndoGrouping];
    [manager setActionName:@"Add"];
    [dataHelper save];
    [self refresh];
}
```

```
// Delete the selected item
- (void)deleteItem
{
    if (self.collectionView.indexPathsForSelectedItems.count == 0)
        return;
    NSIndexPath *indexPath =
        self.collectionView.indexPathsForSelectedItems[0];
    NSManagedObject *object =
        [dataHelper fetchedResultsController
            objectAtIndexPath:indexPath];
    NSUndoManager *manager = dataHelper.context.undoManager;
    [manager beginUndoGrouping];
    {
        [dataHelper.context deleteObject:object];
    }
    [manager endUndoGrouping];
    [manager setActionName:@"Delete"];
    [dataHelper save];
    [self refresh];
}
```

```
#pragma mark Setup
- (void)viewDidLoad
{
    [super viewDidLoad];
    [self.collectionView registerClass:
        [UICollectionViewCell class]
        forCellWithReuseIdentifier:@"Cell"];

    self.collectionView.backgroundColor =
        [UIColor lightGrayColor];
    self.collectionView.allowsMultipleSelection = NO;
    self.collectionView.allowsSelection = YES;

    self.navigationItem.leftBarButtonItem =
        SYSBARBUTTON(UIBarButtonSystemItemAdd,
            @selector(addItem));
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Delete", @selector(deleteItem));
    self.navigationItem.rightBarButtonItem.enabled = NO;
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook，然后进入第 12 章对应的文件夹。

## 小结

当你使用表格视图和集合视图时，Core Data 提供了完美的后台技术支撑。它提供了易于使用的模型支持，可以轻松集成到 UIKit 数据源中。本章只是让你初步领略 Core Data 的能力。这些配方向你展示了如何为托管对象模型设计和实现基本的 Core Data 支持。你读到了如何定义模型以及实现获取请求。你看到了如何添加对象、修改对象、删除对象和保存对象。你了解了谓词和撤销操作。读完本章后，这里有几条最终的想法供你带走：

-   如果你没有将 Core Data 与表格视图和集合视图一起使用，你就错过了一种最优雅的数据填充与控制方式。
-   使用 Core Data 时，你并不局限于可滚动的内容视图。使用 Core Data 可以保存任何类型的表格信息。它提供了一种关系型数据库解决方案，其能力远远超出大多数应用的需求。
-   始终为撤销/重做支持做设计。即使你认为不会马上需要它，提前完成这项工作也能让你以后添加功能。我们并不是摇一摇撤销的忠实拥趸，但它提供了一种无需按钮的方式，可将此功能集成到原本设计过度的界面中。
-   谓词是我们最喜欢的 SDK 特性之一。花些时间学习如何构造它们，并将它们用于各种对象，例如数组和集合，而不仅仅用于 Core Data。
-   iCloud 在 Core Data 与无处不在的数据之间提供了一种诱人的匹配，将 iOS 数据扩展到用户的桌面、他的每一台设备，以及整个云端。尽管过去由于稳定性及相关问题，Core Data 与 iCloud 的集成饱受诟病，但苹果坚持认为 iOS 7 包含了急需的改进。查阅 UIManagedDocument 以了解更多关于 iCloud 与 Core Data 集成的信息。
-   Core Data 的能力远远超出你在本章中看到的基础配方。请参阅 Tim Isted 和 Tom Harrington 所著的《Core Data for iOS: Developing Data-Driven Applications for the iPad, iPhone, and iPod touch》（Addison-Wesley Professional），以深入了解 Core Data 及其特性。





# 网络基础

作为联网设备，iPhone 及其 iOS 家族成员尤其适合获取远程数据和访问基于 Web 的服务。Apple 为这一平台提供了扎实的各类网络计算及其支撑技术基础。本章概述网络计算的基本技术，从连通性测试、基于 Web 的下载，到处理通过 Web 服务提供的传统形式的数据。

## 配方：检查网络状态

联网应用需要一条活动连接才能与互联网或其他附近设备通信。应用在向外发送或获取数据之前，应当知道这样的连接是否存在。检查网络状态可以让应用与用户沟通，并解释某些功能为何可能被禁用。

Apple 已经拒绝、并将继续拒绝那些在向用户提供下载选项之前不检查网络状态的应用。Apple 的审核人员受过训练，会检查你是否恰当地通知用户，尤其是在网络错误的情况下。务必验证网络状态，并相应地提醒用户。

Apple 也可能以“过度使用数据”为由拒绝应用。如果你计划在应用中流式传输大量数据，例如语音或视频，你应当测试当前的连接类型。为使用蜂窝网络连接的用户提供较低质量的流数据，为使用 Wi-Fi 连接的用户提供较高质量的数据。Apple 对给蜂窝网络数据带来高需求的应用容忍度很低。请记住，在美国，无限流量套餐已经让位于按量计费的账户。过度使用蜂窝网络既会疏远用户，也会疏远 Apple。

iOS 会测试以下配置状态：存在某种（即任意类型的）网络连接、Wi-Fi 可用、蜂窝服务可用。目前没有任何适合 App Store 的应用编程接口（API）能让 iPhone 测试蓝牙连接性（尽管你可以限制应用只在支持蓝牙的设备上运行），你也不能在提供数据访问之前检查用户是否正在漫游并使用可能昂贵的蜂窝网络。

System Configuration 框架提供了网络检查函数。其中，`SCNetworkReachabilityCreateWithAddress` 测试某个 IP 地址是否可达。秘诀 13-1 展示了一个该测试的简单示例。

`networkAvailable` 方法判断你的设备是否具有出站连接性，它将其定义为同时具有访问能力和活动连接。该方法基于 Apple 的示例代码，当网络可用时返回 `YES`，否则返回 `NO`。这里使用的标志表明网络可达（`kSCNetworkFlagsReachable`）且不需要进一步的连接（`kSCNetworkFlagsConnectionRequired`）。你可以使用的其他标志如下：

-   `kSCNetworkReachabilityFlagsIsWWAN` — 测试用户是在使用运营商的无线广域网（WWAN）还是本地 Wi-Fi。当通过 WWAN 可用时，网络可以通过 Edge、GPRS、LTE 或其他类型的蜂窝连接到达。使用 WWAN 连接时，由于连接的带宽受限或成本较高，你可能希望使用资源的轻量版本（例如更小的图片或带宽更低的视频）。
-   `kSCNetworkReachabilityFlagsConnectionOnTraffic` — 指定在当前网络配置下地址是可达的，但必须先建立连接。任何实际的流量都会启动该连接。
-   `kSCNetworkReachabilityFlagsIsDirect` — 指示网络流量是经过网关还是直接到达。

要评估连接性代码是否有效，最好在各种设备上测试。iPhone 和支持蜂窝网络的 iPad 提供最多的选项。这些设备同时支持蜂窝和 Wi-Fi，使你能够确认在使用蜂窝 WAN 连接时网络仍然可达。

通过在 iPhone 的“设置”应用中关闭和打开 Wi-Fi 与蜂窝数据来测试这段代码。检查网络可达性时有时会出现轻微延迟，因此请相应地设计你的应用。在检查期间让用户知道你的代码在做什么。

`SCNetworkReachabilityGetFlags` 是一个同步调用，可能会阻塞很长一段时间，尤其是在没有连接时的域名系统（DNS）查找。绝不要在生产代码中从主线程调用此方法。主线程上足够长的延迟会导致你的应用被 iOS 看门狗终止。

使用 `NSOperationQueue` 将阻塞调用移出主线程。务必将与 UI 的任何交互重新推回主线程：

```objective-c
[[NSOperationQueue alloc] init] addOperationWithBlock:
^{
    // blocking call
    BOOL networkAvailable = (device networkAvailable);

    // UI interaction
    [[NSOperationQueue mainQueue] addOperationWithBlock:^{
        textView.text = networkAvailable ? @"Yes" : @"No";
    }];
}];
```

通过为共享应用实例设置 `networkActivityIndicatorVisible` 属性来指示你的应用是否正在使用网络。状态栏中旋转的指示器表示网络活动正在进行。

### 配方 13-1 测试网络连接

```objective-c
SCNetworkReachabilityRef reachability;
SCNetworkConnectionFlags connectionFlags;

- (void)pingReachability
{
    if (reachability == NULL)
    {
        BOOL ignoresAdHocWiFi = NO;
        struct sockaddr_in ipAddress;
        bzero(&ipAddress, sizeof(ipAddress));
        ipAddress.sin_len = sizeof(ipAddress);
        ipAddress.sin_family = AF_INET;
        ipAddress.sin_addr.s_addr = htonl(INADDR_ANY ? IN_LINKLOCALNETNUM);
        reachability = SCNetworkReachabilityCreateWithAddress(
            kCFAllocatorDefault, (struct sockaddr *)&ipAddress);
        CFRetain(reachability);
    }
}

// Recover reachability flags
BOOL didRetrieveFlags = SCNetworkReachabilityGetFlags(
    reachability, &connectionFlags);
if (!didRetrieveFlags)
{
    NSLog(@"Error. Could not recover network reachability flags");
}

- (BOOL)networkAvailable
{
    [UIApplication sharedApplication]
        setNetworkActivityIndicatorVisible:YES];
    [self pingReachability];
    BOOL isReachable =
        (connectionFlags & kSCNetworkFlagsReachable) != 0;
    BOOL needsConnection =
        (connectionFlags & kSCNetworkFlagsConnectionRequired) != 0;
    [UIApplication sharedApplication]
        setNetworkActivityIndicatorVisible:NO);
    return (isReachable && !needsConnection) ? YES : NO;
}
```

### 获取本配方的代码

要找到本秘诀的完整示例项目，请将浏览器指向 `https://github.com/erica/iOS-7-Cookbook`，然后进入第 13 章对应的文件夹。

## 扫描连接状态变化

应用运行期间，连接状态可能会发生变化。对于在整个生命周期内都依赖数据连接的应用来说，仅在启动时检查一次通常是不够的。当网络连接丢失，或最终能够建立时，你的 UI 应相应调整，例如禁用或启用某个按钮，或提醒用户。

清单 13-1 通过扩展 `UIDevice` 的可达性类别来监控网络变化，从而应对这一挑战。它提供了一对方法，允许你安排和取消安排可达性监视器——在连接状态变化时发出通知的观察者。它构建了一个回调，在状态变化时向监视器对象发送消息。该监视器被安排在当前的运行循环上，并异步运行。一旦检测到变化，回调函数就会被触发。

清单 13-1 的回调函数将自身重定向到一个自定义的委托方法 `reachabilityChanged:`，该方法必须由其监视器实现。然后该监视器对象可以查询当前的网络状态。

安排监视器的方法将委托作为其参数。下面是一个极简的示例，说明如何使用清单 13-1 的实现以骨架方式实现它。在实际部署中，你会希望更新 GUI 中呈现的功能，以匹配仅网络功能的可用性（或缺失）。当连接状态变化时通知用户，并更新界面以反映当前状态。当网络访问消失时，你可能希望禁用依赖网络访问的按钮或菜单项。提供某种提醒可以让用户知道 GUI 为何更新。

请做好应对多个回调的准备。通常，你的应用每次只会针对每种状态变化（即蜂窝数据连接建立或释放时）或 Wi-Fi 建立或丢失时收到一个回调。用户的连接设置（尤其是记住并登录已知 Wi-Fi 网络）会影响你可能必须处理的回调的种类和数量。





### 清单 13-1 监控连接状态变化

```
@protocol ReachabilityWatcher <NSObject>
- (void)reachabilityChanged;
@end

// For each callback, ping the watcher
static void ReachabilityCallback(
    SCNetworkReachabilityRef target,
    SCNetworkConnectionFlags flags, void* info)
{
    @autoreleasepool {
        id watcher = (__bridge id) info;
        if ([watcher respondsToSelector:@selector(reachabilityChanged)])
            [watcher performSelector:@selector(reachabilityChanged)];
    }
}

// Schedule watcher into the run loop
// (BOOL)scheduleReachabilityWatcher:(id <ReachabilityWatcher>)watcher
{
    [self pingReachability];

    SCNetworkReachabilityContext context =
        {0, (__bridge void *)watcher, NULL, NULL, NULL};

    if ([SCNetworkReachabilitySetCallback(reachability,
        ReachabilityCallback, &context)])
    {
        if ([SCNetworkReachabilityScheduleWithRunLoop(
            reachability, CFRunLoopGetCurrent(),
            kCFRunLoopCommonModes)])
        {
            NSLog(@"Error: Could not schedule reachability");
            SCNetworkReachabilitySetCallback(reachability, NULL, NULL);
            return NO;
        }
    }
    else
    {
        NSLog(@"Error: Could not set reachability callback");
        return NO;
    }
    return YES;
}

// Remove the watcher
- (void)unscheduleReachabilityWatcher
{
  SCNetworkReachabilitySetCallback(reachability, NULL, NULL);
  if (SCNetworkReachabilityUnscheduleWithRunLoop(
      reachability, CFRunLoopGetCurrent(),
      kCFRunLoopCommonModes))
      NSLog(@"Success. Unscheduled reachability");
  else
      NSLog(@"Error: Could not unschedule reachability");
  CFRelease(reachability);
  reachability = nil;
}
```

## URL 加载系统

Apple 提供了一整套强健的 API 栈用于网络通信。该栈的每一层均可供你使用，从底层的 BSD Sockets 层开始，依次是 C 语言的 CoreFoundation 层，以及基于 Objective-C 的 Foundation 层。对于客户端应用而言，很少有需要深入到 Foundation 层之下的情况。

对于大多数应用程序，你的网络通信可以由 Foundation 层中的 URL 加载系统来提供。通过该系统，你可以连接、下载和上传数据到许多可以通过 URL 引用的服务。此功能不仅限于基于 HTTP 的服务（http 和 https），还包括对文件传输协议（ftp）、本地文件 URL 和数据 URL 的支持。

随初始 iOS SDK 一起发布的 URL 加载系统，即 NSURLConnection（令人困惑的是，它既是技术的名称，也是核心类的名称），为数千个应用提供了主要的网络负载。该框架最初是为 Safari 浏览器构建的，然后迁移到了 Foundation 中。

随着 iOS 7 的推出，Apple 对 NSURLConnection 进行了彻底的重构，使其更加灵活、可配置且健壮。新技术 NSURLSession 是一个完全替代品，它在配置粒度方面提供了实质性的改进，具有更好的身份验证处理、更方便且更丰富的委托模型，并且可以轻松访问 iOS 7 中也引入的新后台下载功能。虽然旧的 NSURLConnection 系统仍然可用，但转向新的 NSURLSession 技术没有理由保留旧方式。

虽然 NSURLConnection 中使用的许多类在 NSURLSession 中得到了保留，例如 NSURL、NSURLRequest 和 NSURLResponse，但一组新的类为配置以及下载或上传数据任务提供了额外的支持。

## 配置

会话的配置使用 NSURLSessionConfiguration 对象。每个会话使用独立的配置对象，这比传统 NSURLConnection 中提供的全局配置有所改进。你可以设置连接策略、连接数、蜂窝数据使用、缓存、凭据和 Cookie 存储等属性。使用其中一个类工厂来创建配置，然后进行适当修改。

一个受欢迎的 新 属性是除了网络超 时 之外还有显式的资源超时。网络超时（timeoutIntervalForRequest）过去作为请求级配置存在，它指定了数据接收字节最低频率的超时时间。新的资源超时（timeoutIntervalForResource）指定了整个传输的总超时时间。

一旦配置好 NSURLSessionConfiguration 对象，就将其传递给 NSURLSession 对象的构造器。NSURLSessionConfiguration 的副本会存储在会话中。虽然配置对象是可变的，但一旦传递给会话，后续更改将被忽略；请确保你的配置设置得当。

## 任务

会话中的每个工作单元由 NSURLSessionTask 对象定义。任务是原始 NSURLConnection 类的直接对应物，每个代表一个单一的网络请求。任务提供了请求的当前状态。一旦激活，你可以使用任务来取消、挂起或恢复活动。许多在 NSURLConnection 中需要实现委托才能访问的连接状态，现在作为 NSURLSessionTask 的属性可用。

NSURLSessionTask 是一个抽象类，提供了三个具体类用于通用数据传输、下载和上传功能，如图 13-1（左侧）所示：NSURLSessionDataTask、NSURLSessionDownloadTask 和 NSURLSessionUploadTask。所有这些任务都支持方便的基于块的处理程序，同时也支持更灵活的基于委托的机制来执行和处理网络请求。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_554_0.png)

图 13-1 会话任务家族提供了下载和上传数据的能力（左）。伴随这些任务以及 NSURLSession 的委托协议层次结构允许访问和响应状态变化（右）。

NSURLSessionTask 的子类提供相似的功能，但有几个重要的区别。数据任务提供了一个通用基础类，支持从内存发送和接收数据。上传任务与数据任务相同（它们实际上是 NSURLSessionDataTask 的子类），但额外增加了状态委托调用，并可用于后台传输功能（参见食谱 13-5）。下载任务将传入数据直接存储到文件中，并允许恢复已取消或失败的下载。

## NSURLSession

在新的 URL 加载系统中，会话保持当前配置并作为创建任务的工厂。这些长生命周期对象旨在跨越多个网络任务保持活跃。创建会话时，你可以使用类构造器来获取默认会话或创建自定义会话。主要区别在于默认会话使用共享配置（实际上是与传统 NSURLConnection 使用的相同的共享栈），而自定义会话可以使用你自己的定制私有配置进行配置。

NSURLSession 还维护单个委托，用于来自整个会话类栈的回调，如图 13-1（右侧）所示。这包括 NSURLSessionDelegate、NSURLSessionTaskDelegate、NSURLSessionDataTaskDelegate、NSURLSessionDownloadTaskDelegate 和 NSURLSessionUploadTaskDelegate。委托的用法将在食谱 13-3 中进一步讨论。

当你完成使用一个会话时，请务必使用 invalidateAndCancel 使其失效，立即取消未决任务，或者使用 finishTasksAndInvalidate，它将返回并等待最后一个任务完成。在任务被取消或完成后，对委托对象和回调的引用将被断开并释放。一旦会话被失效，你就不能再使用该会话对象。

## 配方：简单下载

许多类提供了便捷方法，允许你从互联网请求数据，等待接收该数据，然后继续应用的下一步。以下片段既是同步的也是阻塞的：

+ (UIImage *)imageFromURLString:(NSString *)urlString

```
{
    // This is a blocking call
    return [UIImage imageWithData:NSData
    dataWithContentsOfURL:[NSURL URLWithString:urlString]];
}
```

在接收到所有数据之前，你将从此方法中返回。如果连接挂起，你的应用也会挂起。iOS 系统看门狗如果检测到主线程阻塞过久，会立即终止你的应用；它不会永远挂起。




不要在不将其移至后台线程的情况下使用此类便捷方法（如配方 13-1 所示）。

虽然这些辅助方法快捷易用，但它们缺乏灵活性和控制能力，例如跟踪下载进度、暂停传输或设置安全凭据。对于需要完全控制和可配置性的常规下载，使用 NSURLSession 是首选方法。你可以使用一系列委托回调，或者使用便捷的基于块的处理器。

配方 13-2 侧重于更简单的基于块的方法。在你的会话上，使用接受完成处理程序的 NSURLSessionDownloadTask 工厂方法：

```objective-c
NSURLSessionDownloadTask *task =
    [session downloadTaskWithRequest:request
    completionHandler:^(NSURL *location,
    NSURLResponse *response,
    NSError *error) { // do something }];
```

下载完成后，完成处理程序会收到下载文件的位置、响应对象和错误对象。然后你可以处理下载的文件，或将其移动到更合适的位置。文件的初始位置是临时的；不应在处理程序之外使用该文件。

某些互联网提供商即使收到完全虚假的 URL，也会生成一个有效的网页。响应参数中返回的数据可帮助你确定何时发生这种情况。该参数指向一个 NSURLResponse 对象。它存储有关 URL 连接返回数据的信息。这些参数包括预期内容长度和建议文件名。如果预期内容长度小于零，这是一个很好的线索，表明提供商返回的数据与你的预期请求不匹配：

```objective-c
NSLog(@"response expects %d bytes:",
    response.expectedContentLength);
```

配方 13-2 允许使用三个预定义 URL 进行测试。其中一个下载短片（3 MB），另一个使用较大的电影（35 MB），最后一个虚假 URL 用于测试错误。这些电影来自互联网档案馆（http://archive.org），该网站提供了大量公共领域数据。

对于较大的电影，你可能希望仅允许通过非蜂窝连接进行访问。这可以使用 NSURLSessionConfiguration 对象进行配置：

```objective-c
NSURLSessionConfiguration *configuration =
    [NSURLSessionConfiguration defaultSessionConfiguration];
configuration.allowsCellularAccess = NO;
```

创建 NSURLSession 时传递此配置：

```objective-c
NSURLSession *session =
    [NSURLSession sessionWithConfiguration:configuration];
```

如配方 13-2 所示，带有完成处理程序的 NSURLSessionDownloadTask 不提供下载过程中的反馈。配方 13-3 通过使用稍微复杂但功能完备的委托机制来解决这个问题。

### 配方 13-2 简单下载

```objective-c
// Large Movie (35 MB)
#define LARGE_MOVIE @"http://www.archive.org/download/\
BettyBoopCartoons/Betty_Boop_More_Pep_1916_512kb.mp4"

// Short movie (3 MB)
#define SMALL_MOVIE @"http://www.archive.org/download/\
Drive-In-SaveFreeTV/Drive-In--SaveFreeTV_512kb.mp4"

// Fake address
#define FAKE_MOVIE \
@"http://www.idonotbelievethisisavalidurlforthiseexample.com"

// Current URL to test
#define MOVIE_URL [NSURL URLWithString:LARGE_MOVIE]

// Location to copy the downloaded item
#define FILE_LOCATION [NSHomeDirectory()\
stringByAppendingString:@"Documents/Movie.mp4"]

@interface TestBedViewController : UIViewController
@end

@implementation TestBedViewController
{
    BOOL success;
    MPMoviePlayerViewController *player;
}

- (void)playMovie
{
    // Instantiate movie player with location of downloaded file
    player = [[MPMoviePlayerViewController alloc]
    initWithContentURL:[NSURL fileURLWithPath:FILE_LOCATION]];
    [player.moviePlayer setControlStyle: MPMovieControlStyleFullscreen];
    player.moviePlayer.movieSourceType = MPMovieSourceTypeFile;
    player.moviePlayer.allowsAirPlay = YES;
    [player.moviePlayer prepareToPlay];

    // Listen for finish state
    [[NSNotificationCenter defaultCenter] addObserverForName:
    MPMoviePlayerPlaybackDidFinishNotification
    object:player.moviePlayer queue:[NSOperationQueue mainQueue]
    usingBlock:^(NSNotification *notification) {
        [[NSNotificationCenter defaultCenter] removeObserver:self
        name:MPMoviePlayerPlaybackDidFinishNotification
        object:nil];
        self.navigationItem.rightBarButtonItem.enabled = YES;
    }];
    [self presentMoviePlayerViewControllerAnimated:player];
}

// Perform an asynchronous download
-(void)downloadMovie:(NSURL *)url {
    // Turn on network activity indicator
    [UIApplication sharedApplication].networkActivityIndicatorVisible
    = YES;
    NSDate *startDate = [NSDate date];
    // Create a URL request with the URL to the movie
    NSURLRequest *request = [NSURLRequest requestWithURL:url];
    // Create a session configuration
    NSURLSessionConfiguration *configuration =
    [NSURLSessionConfiguration defaultSessionConfiguration];
    // Turn off cellular access for this session
    configuration.allowsCellularAccess = NO;
    // Create a session with the custom configuration
    NSURLSession *session =
    [NSURLSession sessionWithConfiguration:configuration];
    // Create a download task with the block-based convenience
    // handler to fetch the data
    NSURLSessionDownloadTask *task =
    [session downloadTaskWithRequest:request
    completionHandler:^(NSURL *location,
    NSURLResponse *response, NSError *error) {
    // Turn off the network activity indicator
    [UIApplication sharedApplication]
    .networkActivityIndicatorVisible = NO;
    // Upon an error, reset the UI and abort.
    if (error) {
        self.navigationItem.rightBarButtonItem.enabled = YES;
        NSLog(@"Failed download.");
        return;
    }

    // Copy temporary file
    [[NSFileManager defaultManager] copyItemAtURL:location
    toURL:[NSURL fileURLWithPath:FILE_LOCATION]
    error:&error];

    NSLog(@"Elapsed time: %0.2f seconds.",
    [[NSDate date] timeIntervalSinceDate:startDate]);

    // Play the movie
    [self playMovie];
    ]};

    // Begin the download task
    [task resume];
}

// Respond to the user's request to play movie
-(void)action
{
    self.navigationItem.rightBarButtonItem.enabled = NO;

    // Stop any existing movie playback
    [player.moviePlayer stop];
    player = nil;

    // Remove any existing data
    if ([[NSFileManager defaultManager] fileExistsAtPath:FILE_LOCATION])
    {
        NSError *error;
        if ([[NSFileManager defaultManager]
        removeItemAtPath:FILE_LOCATION error:&error])
        NSLog(@"Error removing existing data: %@",
        error.localizedFailureReason);
    }

    // Fetch the data
    [self downloadMovie:MOVIE_URL];
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];
    self.navigationItem.rightBarButtonItem =
        BBButtonItem(@"Play Novel", #selector(action));
}
@end
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 13 章的文件夹。

## 配方：带反馈的下载

NSURLSession 提供的基于块的工厂方法会创建带有便捷完成处理程序的任务。任务完成后，你可以处理数据并继续。虽然这些方法简单易用，但有时你可能需要在下载或上传过程中进行更多交互。NSURLSessionDelegate 及其一系列子协议为你的任务提供了更多访问权限和可配置性。这些子协议包括对父级 NSURLSession 相关委托方法的支持，以及特定于常规任务、数据任务或下载任务的回调。

这些委托提供有关会话和任务进度或状态的相应数据。你的 NSURLSession 对象维护一个单一的通用委托对象，该对象将响应任何会话回调以及可能的任务回调。这乍看起来可能有点奇怪，但要意识到，无论你将哪个委托分配给 NSURLSession 对象，它都负责响应会话和相应任务的委托方法。

要监视下载任务的状态，请实现 URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite: 委托方法。totalBytesWritten（已传输的总字节数）和 totalBytesExpectedToWrite（预期要传输的字节数）提供了充足的信息，可在用户界面中创建进度指示器。你也可以直接查询下载任务上的 countOfBytesReceived 和 countOfBytesExpectedToReceive 属性。注意这些方法签名中 written 和 received 的用法有些令人困惑；它们都指已传输的字节，应该可以互换。

通过将已传输的字节数除以预期要传输的字节数，你可以推导出有用的状态字符串，并计算可传递给 UIProgressView 的百分比：

```objective-c
int64_t kilobytesReceived =
downloadTask.countOfBytesReceived / 1024;
int64_t kilobytesExpected =
downloadTask.countOfBytesExpectedToReceive / 1024;
```




```objc
NSString * statusString = [NSString stringWithFormat:@"%lldk of %lldk",
kilobytesReceived, kilobytesExpected];
double progress = (double)kReceived / (double)kExpected;
progressLabel.text = statusString;
[progressBarView setProgress:progress animated:YES];
```

在配方 13-3 中，表格提供了一份可下载的大型电影列表，点击表格视图单元格即可下载。导航栏显示下载的实时进度，并实时更新，如图 13-2 所示。下载完成后，即可观看视频。虽然可以轻松支持多个下载，但在提供多个下载状态的同时设计教学示例的复杂性有点过分。配方 13-3 限制用户一次只能下载一个。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_561_0.png)

图 13-2 表格视图跟踪下载任务列表及其当前进度状态。

### 注释

在 iOS 7 中，Apple 引入了 NSProgress 以提供通用的进度跟踪和报告。在配方 13-3 中，针对单文件下载和基本状态报告，除了立即更新 UI 之外，几乎不需要额外的跟踪。这可以通过下载代理回调轻松实现，因此更强大且复杂的 NSProgress 并非必需。NSProgress 擅长跟踪一组任务的整体状态，包括那些提供较少跟踪机会和访问权限的任务，以及通过键值观察（KVO）向 UI 元素报告进度。

### 配方 13-3 带反馈的下载

```objc
// Helper class to hold information about a movie and its corresponding download
@interface MovieDownload : NSObject
@property (nonatomic, strong) NSURL *movieURL;
@property (nonatomic, strong) NSURLSessionDownloadTask *downloadTask;
@property (nonatomic, readonly) NSString *localPath;
@property (nonatomic, readonly) NSString *movieName;
@property (nonatomic, readonly) NSString *statusString;
@property (nonatomic, readonly) double progress;
- (instancetype)initWithURL:(NSURL *)movieURL
             downloadTask:(NSURLSessionDownloadTask *)downloadTask;
@end

@implementation MovieDownload

- (instancetype)initWithURL:(NSURL *)movieURL
         downloadTask:(NSURLSessionDownloadTask *)downloadTask
{
    self = [super init];
    if (self) {
        _movieURL = movieURL;
        _downloadTask = downloadTask;
    }
    return self;
}

// A local file path for copying our temporary file
- (NSString *)localPath
{
    NSString *localPath =
    [NSString stringWithFormat:@"%@/Documents/%@",
     NSHomeDirectory(), [self.movieURL lastPathComponent]];
    return localPath;
}

// Display name in UI
- (NSString *)movieName
{
    return [self.movieURL lastPathComponent];
}

// Status string based on progress from download task
- (NSString *)statusString
{
    int64_t kReceived =
    self.downloadTask.countOfBytesReceived / 1024;
    int64_t kExpected =
        self.downloadTask.countOfBytesExpectedToReceive / 1024;
    NSString *statusString =
        [NSString stringWithFormat:@"%lldk of %lldk",
         kReceived, kExpected];
    return statusString;
}
```

```objc
// Progress percentage from download task
- (double)progress
{
    double progress = (double)self.downloadTask.countOfBytesReceived /
        (double)self.downloadTask.countOfBytesExpectedToReceive;
    return progress;
}
@end
```

```objc
// Large Movie (35 MB)
#define LARGE_MOVIE @"http://www.archive.org/download/\\
    BettyBoopCartoons/Betty_Boop_More_Pep_1936_512Kb.mp4"

// Medium movie (8 MB)
#define MEDIUM_MOVIE @"http://www.archive.org/download/\\
    mother_goose_little_miss_muffet/\\
    mother_goose_little_miss_muffet_512kb.mp4"

// Short movie (3 MB)
#define SHORT_MOVIE @"http://www.archive.org/download/\\
    Drive-inSaveFreeTV/Drive-in--SaveFreeTV_512kb.mp4"
```

```objc
@interface TestBedViewController : UITableViewController
<NSURLSessionDownloadDelegate>
@end
```

```objc
@implementation TestBedViewController
{
    NSMutableArray *movieDownloads;
    NSURLSession *session;
    UIProgressView *progressBarView;
    MPMoviePlayerViewController *player;
    BOOL downloading;
}
```

```objc
#pragma mark - NSURLSessionDownloadDelegate

// Handle download completion from the task
- (void)URLSession:(NSURLSession *)session
downloadTask:(NSURLSessionDownloadTask *)downloadTask
didFinishDownloadingToURL:(NSURL *)location
{
    NSInteger index =
    [self movieDownloadIndexForDownloadTask:downloadTask];
    if (index < 0) return;
    MovieDownload *movieDownload = movieDownloads[index];

    // Copy temporary file
    NSError *error;
    [[NSFileManager defaultManager] copyItemAtURL:location
    toURL:[NSURL fileURLWithPath:[movieDownload localPath]]
    error:&error];
}
```

```objc
// Handle task completion
- (void)URLSession:(NSURLSession *)session
task:(NSURLSessionTask *)task
didCompleteWithError:(NSError *)error
{
    if (error) {
    NSLog(@"Task %@ failed: %@", task, error);
    }

    // Update UI
    [progressBarView setProgress:0 animated:NO];
    self.navigationItem.title = @"";
    downloading = NO;

    // This method is called after didFinishDownloadingToURL
    // Task state is up-to-date and reflects completion.
    [self.tableView reloadData];
}
```

```objc
- (void)URLSession:(NSURLSession *)session
downloadTask:(NSURLSessionDownloadTask *)downloadTask
didResumeAtOffset:(int64_t)fileOffset
expectedTotalBytes:(int64_t)expectedTotalBytes
{
    // Required delegate method
}
```

```objc
// Handle progress update from the task
- (void)URLSession:(NSURLSession *)session
downloadTask:(NSURLSessionDownloadTask *)downloadTask
didWriteData:(int64_t)bytesWritten
totalBytesWritten:(int64_t)totalBytesWritten
totalBytesExpectedToWrite:(int64_t)totalBytesExpectedToWrite
{
    NSInteger index =
        [self movieDownloadIndexForDownloadTask:downloadTask];
    if (index < 0) return;
    MovieDownload *movieDownload = movieDownloads[index];

    // Update UI
    [progressBarView setProgress:movieDownload.progress animated:YES];
    self.navigationItem.title = movieDownload.statusString;
}
```

```objc
#pragma mark - UITableViewDataSource
- (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView
{
    NSInteger sectionCount = 1;
    return sectionCount;
}

- (NSInteger)tableView:(UITableView *)tableView
    numberOfRowsInSection:(NSInteger)section
{
    NSInteger rowCount = movieDownloads.count;
    return rowCount;
}

- (UITableViewCell *)tableView:(UITableView *)tableView
    cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    static NSString *cellIdentifier = @"CellIdentifier";
    UITableViewCell *cell =
        [tableView dequeueReusableCellWithIdentifier:cellIdentifier];
    if (cell == nil)
    {
        cell = [[UITableViewCell alloc]
            initWithStyle:UITableViewCellStyleSubtitle
            reuseIdentifier:cellIdentifier];
    }

    // Reset the cell UI
    cell.selectionStyle = UITableViewCellSelectionStyleDefault;
    cell.textLabel.enabled = YES;
    cell.detailTextLabel.enabled = YES;

    // Set our text label to the file name
    cell.textLabel.text = [movieDownloads[indexPath.row] movieName];

    // Acquire the appropriate download task and check its state
    NSURLSessionDownloadTask *downloadTask =
        [movieDownloads[indexPath.row] downloadTask];

    if (downloadTask.state == NSURLSessionTaskStateCompleted)
    {
        cell.detailTextLabel.text = @"Ready to Play";
    }
    else if (downloadTask.state == NSURLSessionTaskStateRunning)
    {
        cell.detailTextLabel.text = @"Downloading...";
    }
    else if (downloadTask.state == NSURLSessionTaskStateSuspended)
    {
        // If download already in progress, disable suspended cells.
        if (downloading)
        {
            cell.selectionStyle = UITableViewCellSelectionStyleNone;
            [cell.textLabel setEnabled:NO];
            [cell.detailTextLabel setEnabled:NO];
        }

        if (downloadTask.countOfBytesReceived > 0)
        {
            cell.detailTextLabel.text = @"Download Paused";
        }
        else
        {
            cell.detailTextLabel.text = @"Not Started";
        }
    }

    return cell;
}
```

```objc
#pragma mark - UITableViewDelegate
```

```objc
- (void)tableView:(UITableView *)tableView
    didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    // Acquire downloadTask and respond to user's selection
    NSURLSessionDownloadTask *downloadTask =
        [movieDownloads[indexPath.row] downloadTask];
    if (downloadTask.state == NSURLSessionTaskStateCompleted)
    {
        // Download is complete. Play movie.
        NSURL *movieURL =
            [NSURL fileURLWithPath:[movieDownloads[indexPath.row]
```





```objective-c
localPath];
[self playMovieAtURL:movieURL];
}
else if (downloadTask.state == NSURLSessionTaskStateSuspended)
{
// If suspended and not already downloading, resume transfer.
if (!downloading)
{
[downloadTask resume];
downloading = YES;
}
}
else if (downloadTask.state == NSURLSessionTaskStateRunning)
{
// If already downloading, pause the transfer.
// [downloadTask suspend];
downloading = NO;
}
[tableView deselectRowAtIndexPath:indexPath animated:YES];
[tableView reloadData];
}
```

```objective-c
#pragma mark - Movie Download Handling & UI
```

```objective-c
// Helper method to get index of a movieDownload object from array
- (NSInteger)movieDownloadIndexForDownloadTask:
(NSURLSessionDownloadTask *)downloadTask
{
NSInteger foundIndex = -1;
NSInteger index = 0;
for (MovieDownload *movieDownload in movieDownloads)
{
if (movieDownload.downloadTask == downloadTask)
{
foundIndex = index;
break;
}
index++;
}
return foundIndex;
}
```

```objective-c
// Play movie at the provided URL
- (void)playMovieAtURL:(NSURL *)url
{
// Instantiate movie player with location of downloaded file
player =
[[MPMoviePlayerViewController alloc] initWithContentURL:url];
player.moviePlayer.controlStyle = MPMovieControlStyleFullscreen;
player.moviePlayer.movieSourceType = MPMovieSourceTypeFile;
player.moviePlayer.allowsAirPlay = YES;
[player.moviePlayer prepareToPlay];

[self presentMoviePlayerViewControllerAnimated:player];
}
```

```objective-c
// Convenience method to add moviedownload objects to our array
- (void)addMovieDownload: (NSString *)urlString
{
    NSURL * url = [NSURL URLWithString:urlString];
    NSURLRequest *request = [NSURLRequest requestWithURL:url];
    NSURLSessionDownloadTask *downloadTask =
    [session downloadTaskWithRequest:request];

    MovieDownload *movieDownload = [[MovieDownload alloc]
    initWithURL:url downloadTask:downloadTask];
    [movieDownloads addObject:movieDownload];
}
```

```objective-c
// Reset the UI, session, and tasks
- (void)reset
{
    for (MovieDownload *movieDownload in movieDownloads)
    {
        // Cancel each task
        NSURLSessionDownloadTask *downloadTask =
        movieDownload.downloadTask;
        [downloadTask cancel];

        // Remove any existing data
        if ([[NSFileManager defaultManager]
        fileExistsAtPath:movieDownload.localPath])
        {
            NSError *error;
            if ([[NSFileManager defaultManager]
            removeItemAtPath:movieDownload.localPath
            error:&error])
            NSLog(@"Error removing existing data: %@",
            error.localizedFailureReason);
        }
    }
}

// Cancel all tasks and invalidate session (releases delegate)
[session invalidateAndCancel];

session = nil;

// Create new configuration / session and set delegate
NSURLSessionConfiguration *sessionConfiguration =
    [NSURLSessionConfiguration defaultSessionConfiguration];
session = [NSURLSession sessionWithConfiguration:sessionConfiguration
                                       delegate:self
                                       delegateQueue:[NSOperationQueue mainQueue]];

// Create the MovieDownload objects
movieDownloads = [[NSMutableArray alloc] init];
[self addMovieDownload:NSMALL_MOVIE];
[self addMovieDownload:MEDIUM_MOVIE];
[self addMovieDownload:LARGE_MOVIE];

// Reset the UI
[progressBarView setProgress:0 animated:NO];
self.navigationItem.title = @"**";
downloading = NO;
[self.tableView reloadData];
}
```

```objective-c
-(void)viewDidLoad
{
    [super viewDidLoad];
    self.view.backgroundColor = [UIColor whiteColor];
    self.navigationItem.rightBarButtonItem =
        [[UIButton alloc] initWithTitle:@"Reset" selector:@selector(reset:)];

// Set up the progress bar in the navigation bar
progressBarView = [[UIProgressView alloc]
    initWithProgressViewStyle:UIProgressViewStyleBar];
progressBarView.frame = CGRectMake(0, 0,
    self.navigationController.navigationBar.frame.size.width, 4);
[self.navigationController.navigationBar
    addSubview:progressBarView];

[self reset];
}
@end
```

## 恢复下载

NSURLSessionDownloadTask 的一个很实用的特性是支持恢复下载。如果下载失败，你可以向下载任务查询恢复数据块。连接错误回调会在错误的 userInfo 字典中提供该恢复数据，键为 `NSURLSessionDownloadTaskResumeDataKey`。你也可以通过块处理程序取消下载任务，并接收最新的恢复数据块：

```objective-c
[downloadTask cancelByProducingResumeData: ^(NSData *resumeData) {
 // save resume data
}];
```

当你准备恢复下载时，可以使用会话的 `downloadTaskWithResumeData:` 或 `downloadTaskWithResumeData:completionHandler:`，传入保存的恢复数据块，以创建一个新任务，该任务将在上一个下载任务中断位置附近继续下载。

## 示例：后台传输

iOS 7 引入了一项令人惊叹的功能，自 SDK 创建并提供以来，它一直是许多开发者愿望清单上的内容：即使应用程序处于后台，也能继续并处理下载或上传。后台传输需要使用委托来传递事件。你可以使用上传或下载任务及其对应的委托。后台传输也仅限于 HTTP 和 HTTPS 协议。它们可以在前台创建，甚至可以在应用已经处于后台时创建。

在许多方面，进程内传输与进程外传输的创建和处理几乎没有区别。你设置会话和下载任务，然后开始网络传输。

启用后台传输的关键在于会话的配置。使用 NSURLSessionConfiguration 上的 `backgroundSessionConfiguration:` 类构造器，传入一个唯一标识符字符串，将来你会用它重新连接到此会话：

```objective-c
NSURLSessionConfiguration *configuration =
 [NSURLSessionConfiguration
 backgroundSessionConfiguration:@"CoreiOSBackgroundID"];
configuration.discretionary = YES;
session = [NSURLSession sessionWithConfiguration:configuration
 delegate:self delegateQueue:nil];
```

discretionary 配置属性可用于后台传输，以鼓励它们在设备接通电源并连接到 Wi-Fi 时发生。

处理后台传输时，此会话设置需要在建立应用程序时进行。如果应用在后台传输进行期间崩溃或退出后启动，使用后台 ID 重新创建会话将重新建立可能正在进行的后台会话。与该会话关联的任务的委托方法调用将立即开始触发。你也可以调用 `getTasksWithCompletionHandler:` 直接接收所有现有的后台任务。

如果你的应用保持在前台，进度和完成委托方法将正常调用，传输将像正常的进程内下载一样完成。如果你的应用离开前台，下载任务将继续。一旦完成，你的应用将在后台重新启动。

### 注意

如果你的应用挂起、退出甚至崩溃，后台传输将继续。后台传输在单独的守护进程中发生。数据将在你的应用下次启动时可用。

在你的应用委托中，你将实现 `application:handleEventsForBackgroundURLSession:completionHandler:`。如果你的应用未运行，并且你的传输需要授权请求，或者当你的任务完成时，你的应用将在后台启动，并且应用委托方法将被调用。

尽管你的应用正在后台运行，你的应用 UI 实际上已完全恢复但处于隐藏状态。你可以根据刚下载的数据更新 UI。将拍摄 UI 的更新快照以供任务切换器使用。要启动此快照，在完成处理后台任务并更新 UI 后，调用传递给应用委托方法的 `completionHandler` 块。

示例 13-4 采用示例 13-2 的基本功能，并扩展下载过程以支持后台传输。电影下载启动后，退出或挂起应用不会停止传输。传输完成后，电影将被保存，UI 将为应用下次进入前台做好准备。遗憾的是，后台传输 API 不允许你自动将应用带到前台。然而，如示例 13-4 所示，可以触发本地通知。

## 测试后台传输

要测试，开始下载并点击设备上的主屏幕按钮以挂起应用，或使用导航栏中的“退出应用”按钮。此按钮调用 `about:blank`，这是一个立即终止应用的函数。（切勿在生产应用中使用此函数；它会在应用审核过程中被拒绝。）

在后台化或终止后立即重新启动应用，应该会使应用启动时下载仍在进行。在不重新启动的情况下遵循相同流程，可以让传输在后台完成。完成后，应用将在后台启动，触发本地通知并更新任务切换器中的 UI。




### 配方 13-4 后台传输

```
// Notify the user of a background transfer completion
- (void)presentNotification
{
    UILocalNotification *localNotification =
    [[UILocalNotification alloc] init];
    localNotification.alertBody = @"Download Complete!";
    localNotification.alertAction = @"Background Transfer";
    localNotification.soundName = UILocalNotificationDefaultSoundName;
    localNotification.applicationIconBadgeNumber = 1;
    [[UIApplication sharedApplication]
    presentLocalNotificationNow:localNotification];
}
// Reset the application icon badge on activation
- (void)applicationDidBecomeActive:(UIApplication *)application
{
    application.applicationIconBadgeNumber = 0;
}
// Handle the background transfer completion event
- (void)application:(UIApplication *)application
handleEventsForBackgroundURLSession:(NSString *)identifier
completionHandler:(void (^)())completionHandler
{
    // Update the UI to make it appear in the task switcher
    tbc.view.backgroundColor = [UIColor greenColor];
    tbc.statusLabel.text = @"BACKGROUND DOWNLOAD COMPLETED!";
    // Present the local notification to the user
    [self presentNotification];
    // Update the task switcher snapshot
    completionHandler();
}
```

### 获取该配方的代码

要找到此食谱的完整示例项目，请将您的浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 13 章的文件夹。

## Web 服务

如今，构建任何有意义的 iOS 应用都很难避免与一个或多个 Web 服务进行交互。互联网上几乎可用的所有数据，无论是公开的还是私有的，都是通过 Web 服务提供的。

这些实用性网络端点通常使用 HTTP，并将消息编码为 JSON 或 XML。这些服务的 API 在许多站点上是公开发布的。虽然许多服务需要注册才能使用，但仍有一些是完全可访问的。私人企业的 Web 服务仅文档化并授权给拥有正确授权的人员。

苹果提供了所需工具，可以轻松下载和处理大多数 Web 服务。URL 加载系统获取和发布您的数据，而提供的解析器可以解释并生成来回传递的消息。

## 配方：使用 JSON 序列化

当处理基于 JSON 的 Web 服务时，`NSJSONSerialization` 类极其有用。你只需要一个有效的 JSON 容器（即数组或字典），其组件也是有效的 JSON 对象，包括字符串、数字、数组、字典和 `NSNull`。使用 `isValidJSONObject` 测试对象的有效性，如果对象可以安全地转换为 JSON 格式，则返回 `YES`：

```
// Build a basic JSON object
NSArray *array = @[@"Val1", @"Val2", @"Val3"];
NSDictionary *dict = @{@"Key 1":array,
                       @"Key 2":array, @"Key 3":array};
// Convert it to JSON
if ([NSJSONSerialization isValidJSONObject:dict])
{
    NSData *data = [NSJSONSerialization
                    dataWithJSONObject:dict options:0 error:nil];
    NSString *result = [[NSString alloc]
                        initWithData:data encoding:NSUTF8StringEncoding];
    NSLog(@"Result: %@", result);
}
```

该方法产生的代码如下所示的 JSON。请注意，字典输出的顺序不保证是按字母顺序：

```
Result: {
    "Key 2": ["Val1","Val2","Val3"],"Key 3": [
    "Val1","Val2","Val3"],"Key 1":["Val1","Val2","Val3"]}
```

从 JSON 到合规对象的转换同样简单。食谱 13-5 使用 `JSONObjectWithData:options:error:` 将表示 JSON 对象的 `NSData` 转换为 Objective-C 表示。此食谱从网站 http://openweathermap.org 下载当前天气预报，从返回的字典中检索未来七天的预报数组，并使用它来驱动标准表视图。

### 配方 13-5 JSON 数据

```
#define WXFORECAST @"http://api.openweathermap.org/data/2.5/\
forecast/daily?q=%@&units=Imperial&cnt=7&mode=json"
#define LOCATION @"Fairbanks"
```

```
// Return a cell for the index path
// (UITableViewCell *)tableView:(UITableView *)aTableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    // Top level dictionary for the forecast data
    NSDictionary *top = [items objectAtIndex:indexPath.row];

    // The date of this forecast under top
    NSString *unixtime = top[@"dt"];

    // The weather dictionary that includes the sky description
    NSDictionary *weather = top[@"weather"][0];

    // The sky description string under weather
    NSString *wxDescription = weather[@"description"];

    // Convert the unixtime to something we can use
    NSDate *wxDate = [NSDate dateWithTimeIntervalSince1970:
                      (unixtime doubleValue)];

    UITableViewCell *cell = [self.tableView
                             dequeueReusableCellWithIdentifier:@"Cell"];
    if (cell == nil)
    {
        cell = [[UITableViewCell alloc]
                initWithStyle:UITableViewCellStyleSubtitle
                reuseIdentifier:@"Cell"];
    }
    cell.textLabel.text = wxDescription;
    cell.detailTextLabel.text =
    [dateFormatter stringFromDate:wxDate];
    return cell;
}
```

```
#pragma mark - Web Service Download

- (void)loadWebService
{
    self.title = LOCATION;

    // Start the refresh control
    [self.refreshControl beginRefreshing];

    // Create the URL string based on location
    NSString *urlString =
    [NSString stringWithFormat:WXFORECAST, LOCATION];

    // Set up the session
    NSURLSessionConfiguration *configuration =
    [NSURLSessionConfiguration defaultSessionConfiguration];
    NSURLSession *session =
    [NSURLSession sessionWithConfiguration:configuration];
    NSURLRequest *request =
    [NSURLRequest requestWithURL:[NSURL URLWithString:urlString]];

    // Create a data task to transfer the web service endpoint contents
    NSURLSessionDataTask *dataTask =
    [session dataTaskWithRequest:request
    completionHandler:^(NSData *data, NSURLResponse *response,
    NSError *error) {
    // Stop the refresh control
    [self.refreshControl endRefreshing];
    if (error) {
    self.title = error.localizedDescription;
    return;
    }

    // Parse the JSON from the data object
    NSDictionary *json = [NSJSONSerialization
    JSONObjectWithData:data options:0 error:nil];

    // Store off the top level array of forecasts
    items = json[@"list"];
    [self.tableView reloadData];
    }];

// Start the data task
[dataTask resume];
}
```

### 获取该配方的代码

要找到此食谱的完整示例项目，请将您的浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 13 章的文件夹。

## 配方：将 XML 转换为树

虽然许多 Web 服务已转向更简单的 JSON 格式，但 XML 仍然是一种流行且强大的文档编码方式。iOS 的 `NSXMLParser` 类会扫描 XML，并在新元素被处理和完成时创建回调（即使用典型的 SAX 解析器逻辑）。当您下载简单的数据源并希望抓取少量相关信息时，这个类非常好用。但是，当进行依赖错误检查、状态信息和来回握手的生产级工作时，它可能就不那么好了。

食谱 13-6 以 XML 格式从 http://openweathermap.org 检索与食谱 13-5 相同的天气预报数据。它请求 `xml` 模式而非 `json` 模式，并使用 XML 解析器来填充其表视图：

```
#define WXFORECAST \
@"http://api.openweathermap.org/data/2.5/\
forecast/daily?q=Seattle&units=Imperial&cnt=7&mode=xml"
#define LOCATION @"Fairbanks"

- (void)loadWebService
{
    self.title = LOCATION;

    // Start the refresh control
    [self.refreshControl beginRefreshing];

    // Create the URL string based on location
    NSString *urlString =
    [NSString stringWithFormat:WXFORECAST, LOCATION];

    // Set up the session
    NSURLSessionConfiguration *configuration =
    [NSURLSessionConfiguration defaultSessionConfiguration];
    NSURLSession *session =
    [NSURLSession sessionWithConfiguration:configuration];
    NSURLRequest *request =
    [NSURLRequest requestWithURL:[NSURL URLWithString:urlString]];

    // Create a data task to transfer the web service endpoint contents
    NSURLSessionDataTask *dataTask =
    [session dataTaskWithRequest:request
    completionHandler:^(NSData *data, NSURLResponse *response,
    NSError *error) {

    // Stop the refresh control
    [self.refreshControl endRefreshing];
    if (error)
    {
    self.title = error.localizedDescription;
```




return;
}

// Create the XML parser
XMLParser *parser = [[XMLParser alloc] init];

// Parse the XML from the data object
root = [parser parseXMLFromData:data];

// Store off the top level parent of forecasts
forecastsRoot = [root nodesForKey:@"forecast*"][0];

[self.tableView reloadData];
// Start the data task
[dataTask resume];
}

// Return a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)aTableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    TreeNode *forecastRoot = forecastsRoot.children[indexPath.row];
    NSString *day = [forecastRoot attributes][@"day"];
    TreeNode *cloudsNode = [forecastRoot nodeForKey:@"clouds*"];
    NSString *wxDescription = [cloudsNode attributes][@"value"];

    UITableViewCell *cell =
    [self.tableView dequeueReusableCellWithIdentifier:@"cell"];
    if (cell == nil)
    {
        cell = [[UITableViewCell alloc]
        initWithStyle:UITableViewCellStyleSubtitle
        reuseIdentifier:@"cell"];
    }
    cell.textLabel.text = wxDescription;
    cell.detailTextLabel.text = day;
    return cell;
}

## 树

使用树形数据结构是表示 XML 数据的一种绝佳方式。它们允许你创建穿过数据的搜索路径，从而让你能找到自己正寻找的数据，只要你能把数据舒适地放进内存中。你可以检索所有元素、查找某个成功值，等等。树会把基于文本的 XML 重新转换回多维结构。

为了弥合 NSXMLParser 与基于树的解析结果之间的鸿沟，你可以使用一个基于 NSXMLParser 的辅助类来返回更标准的、基于树的数据。这需要一棵简单的树节点，就像这里展示的这样：

```
@interface TreeNode : NSObject
@property (nonatomic, weak)    TreeNode   *parent;
@property (nonatomic, strong)  NSMutableArray *children;
@property (nonatomic, strong)  NSString    *key;
@property (nonatomic, strong)  NSDictionary *attributes;
@property (nonatomic, strong)  NSString    *leafValue;
@end
```

这个节点使用双向链接来访问其父节点和子节点，从而允许在树中进行双向遍历。只有从父到子的值会被保留，这使得树可以在不被显式拆除的情况下释放。

例如，下面这段来自开放的 http://weathermap.org Web 服务的简化 XML 片段：

```
<time days="2013-12-01">
    <clouds value="sky is clear"/>
</time>
```

这段有效的 XML 会被解析成两个 TreeNode 对象，其键值分别为 time 和 clouds。time 节点的 children 数组将包含一个 clouds 节点。clouds 节点将以一个 time 节点作为父节点。time 节点将拥有一个 attributes 字典，其中包含一个键为 day、值为 2013-12-01 的项。同样，clouds 节点将拥有一个 attributes 字典，其中包含一个 value 键以及对应的值 sky is clear。

## 构建解析树

配方 13-6 介绍了 XMLParser 类。它的职责是在 NSXMLParser 类遍历 XML 源的过程中构建一棵解析树。三个标准的 NSXML 例程（开始元素、结束元素和发现字符）读取 XML 流，并在树中执行递归的深度优先下降。

这个类在遇到新元素时（parser:didStartElement:qualifiedName:attributes:）添加新节点，在遇到文本时（parser:foundCharacters:）添加叶值。由于 XML 允许在同一树深度上存在兄弟节点，这段代码使用一个栈来跟踪通往树根当前路径。兄弟节点总是在 parser:didEndElement: 中弹回到同一个父节点，因此它们会被添加到正确的层级上。

在完成 XML 扫描之后，parseXMLFromData: 方法返回根节点。

### 配方 13-6 XMLParser 辅助类

```
// Implementation XMLParser
// Parser returns the tree root. Go down
// one node to the real results
// (TreeNode *)parse: (NSXMLParser *)parser
{
    stack = [NSMutableArray array];
    TreeNode *root = [TreeNode treeNode];
    [stack addObject:root];

    [parser setDelegate:self];
    [parser parse];

    // Pop down to real root
    TreeNode *realRoot = [[root children] lastObject];

    // Remove any connections
    root.children = nil;
    root.leafValue = nil;
    root.key = nil;
    realRoot.parent = nil;

    // Return the true root
    return realRoot;
}
```

```
- (TreeNode *)parseXMLFromURL:(NSURL *)url
{
    TreeNode *results = nil;
    @autoreleasepool {
        NSXMLParser *parser =
            [[NSXMLParser alloc] initWithContentsOfURL:url];
        results = [self parse:parser];
    }

    return results;
}
```

```
- (TreeNode *)parseXMLFromData:(NSData *)data
{
    TreeNode *results = nil;
    @autoreleasepool {
        NSXMLParser *parser =
            [[NSXMLParser alloc] initWithData:data];
        results = [self parse:parser];
    }

    return results;
}
```

```
}
// Descend to a new element
- (void)parser: (NSXMLParser *)parser
    didStartElement: (NSString *)elementName
    namespaceURI: (NSString *)namespaceURI
    qualifiedName: (NSString *)qName
    attributes: (NSDictionary *)attributeDict
{
    if (qName) elementName = qName;

    TreeNode *leaf = [TreeNode newNode];
    leaf.parent = [stack lastObject];
    [(NSMutableArray *)[[stack lastObject] children] addObject:leaf];
    leaf.attributes = attributeDict;
    leaf.key = [NSString stringWithString:elementName];
    leaf.leafValue = nil;
    leaf.children = [NSMutableArray array];

    [stack addObject:leaf];
}
```

```
// Pop after finishing element
- (void)parser: (NSXMLParser *)parser
    didEndElement: (NSString *)elementName
    namespaceURI: (NSString *)namespaceURI
    qualifiedName: (NSString *)qName
{
    [stack removeLastObject];
}
```

```
// Reached a leaf
- (void)parser: (NSXMLParser *)parser
    foundCharacters: (NSString *)string
{
    if (![[stack lastObject] leafValue])
    {
        [[stack lastObject]
            setLeafValue: [NSString stringWithString:string]];
        return;
    }
    [[stack lastObject] setLeafValue:
        [NSString stringWithFormat:@"%@%@",
            [[stack lastObject] leafValue], string]];
}
@end
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 13 章对应的文件夹。

## 总结

本章介绍了基本的网络支持技术。你已经看到了如何检查网络连通性、下载数据，以及与 JSON 之间进行相互转换。这里有几条可以带走的思考：

-   苹果公司的网络支持有一部分是通过底层的基于 C 的例程提供的。如果你能找到友好的 Objective-C 封装来简化你的编程工作，不妨考虑使用它。唯一的缺点出现在你专门需要在应用程序最基础的层面进行紧密的网络控制时，而这种情况很罕见。外面有非常出色的资源。只需在网上搜索它们即可。

-   iOS 7 中基于 NSURLSession 的 URL 加载系统为从互联网下载和上传数据提供了一种强大的新抽象。尽可能利用这个新 API。

-   iOS 7 中的后台传输支持在提供响应迅速且保持最新的用户体验方面极为有用。当它与 iOS 7 中同时引入的新静默推送通知（不显示提醒但可以触发下载活动的通知）以及后台获取（一种用于频繁后台下载的新后台模式）结合起来时，你的应用程序在用户启动时就能始终是最新的。

-   关于从设备连接到网络，最重要的一课是：它可能会失败。请据此设计你的应用程序。检查网络连通性，测试被中止的下载，并假定数据到达时可能已损坏。其他一切都源自这个基本事实：你不能指望数据在你想要的时候、以你预期的方式、按你请求的样子到达。

-   在处理网络时，永远要想着“多线程”。在网络以及主线程方面 approach 上的天真做法很可能导致你的应用程序被直接终止。在联网应用中创造积极的用户体验时，块（block）和队列是你新的最佳伙伴。




# 设备特定开发

每台 iOS 设备都是独特属性、共享属性、瞬时属性和持久属性的混合体。这些属性包括设备当前的物理方向、型号名称、电池状态以及其对板载硬件的访问能力。本章将探讨设备——从它们的构建配置到其正在工作的板载传感器。它提供了多种方法（recipe），用于返回正在使用的设备上的各类信息项。你将读到如何在运行时检测硬件前提条件，以及如何在应用的 Info.plist 文件中指定这些前提条件。你还将了解如何通过 Core Motion 获取传感器反馈，并订阅通知，以便在传感器状态变化时创建回调。你将读到如何添加屏幕镜像和第二屏幕输出，以及如何获取设备特定细节用于跟踪。本章涵盖 iPhone、iPad 和 iPod touch 上可用的硬件、文件系统和传感器，并帮助你以编程方式利用这些特性。

## 访问基本设备信息

UIDevice 类公开了关键的设备特定属性，包括正在使用的 iPhone、iPad 或 iPod touch 型号、设备名称以及操作系统名称和版本。它是提取某些系统详细信息的一站式解决方案。每个方法都是实例方法，通过 [UIDevice currentDevice] 使用 UIDevice 单例来调用。

你可以从 UIDevice 检索的系统信息包括以下各项：

-   **systemName**——此属性返回当前正在使用的操作系统名称。对于当前各代 iOS 设备而言，运行在该平台上的操作系统只有一个：iPhone OS。Apple 尚未更新此名称以匹配 iOS 的整体品牌重塑。

-   **systemVersion**——此属性列出当前安装在设备上的固件版本：例如 4.3、5.1.1、6.0、7.0.2 等等。

-   `model`——此属性返回一个描述平台的字符串，即 iPhone、iPad 和 iPod touch。如果 iOS 扩展到新设备，将会有额外的字符串来描述那些型号。`localizedModel` 提供该属性的本地化版本。

-   `userInterfaceIdiom`——此属性表示当前设备上使用的界面风格——要么是 iPhone（用于 iPhone 和 iPod touch），要么是 iPad。随着 Apple 提供更多平台风格，可能会引入其他 idiom。

-   `name`——此属性显示用户在 iTunes 中指定的 iPhone 名称，例如“Joe's iPhone”或“Binky”。此名称还用于创建设备的本地主机名。

以下是这些属性使用的一些示例：

```
UIDevice *device = [UIDevice currentDevice];
NSLog(@"*System name: %@", device.systemName);
NSLog(@"*Model: %@", device.model);
NSLog(@"*Name: %@", device.name);
```

对于当前的 iOS 版本，你可以使用简单的布尔测试来进行 idiom 检查。以下是如何实现 iPad 检查的示例：

```
#define IS_IPAD (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPad)
```

注意 UIKit 提供的便捷宏——UI_USER_INTERFACE_IDIOM()。它会测试选择器一致性，然后尽可能返回 [[UIDevice currentDevice] userInterfaceIdiom]，否则返回 UIUserInterfaceIdiomPhone。如果此测试失败，你目前可以假定你使用的是 iPhone/iPod touch。如果 Apple 发布了新的设备系列，你需要相应地更新代码，以进行更细致的测试。

## 添加设备能力限制

应用的 Info.plist 属性列表使你在向 App Store 提交应用时可以指定应用要求。这些限制使你能够告诉 iTunes 和移动版 App Store 你的应用需要哪些设备特性。

每台 iOS 设备都提供独特的功能集。有些设备提供摄像头和 GPS 功能。另一些则没有。有些设备具有板载陀螺仪、自动对焦以及其他强大选项。你指定在设备上运行你的应用需要哪些特性。

当你在 Info.plist 文件中包含 UIRequiredDeviceCapabilities 键时，iTunes 和移动版 App Store 会将应用安装限制在提供所需能力的设备上。以字符串数组或字典的形式提供此列表。

数组指定每一项必需的能力；该数组中的每一项都必须存在于你的设备上。字典使你能够明确要求或禁止某项特性。字典的键是能力。字典的值设置该特性是必须存在（布尔值 true）还是可以省略（布尔值 false）。

### 表 14-1 必需的设备能力

| 键 | 用途 |
| :--- | :--- |
| telephony | 应用需要“电话”应用或使用 tel:// URL。 |
| wifi | 应用需要基于本地 802.11 的网络访问。如果 iOS 必须在应用运行时保持该 Wi-Fi 连接，请将 UIRequiresPersistentWiFi 添加为顶层属性列表键。 |
| sms | 应用需要“信息”应用或使用 sms:// URL。 |
| still-camera | 应用需要板载静态摄像头，并可以使用图像选择器界面从该静态摄像头拍摄照片。 |
| auto-focus-camera | 应用需要额外的对焦能力，用于微距摄影或用于图像内数据检测的特别清晰的图像。 |
| front-facing-camera | 应用需要设备上的前置摄像头。 |
| camera-flash | 应用需要相机闪光灯功能。 |
| video-camera | 应用需要具备视频拍摄能力的摄像头。 |
| accelerometer | 应用需要超出简单 UIViewController 方向事件的加速度计特定反馈。 |
| gyroscope | 应用需要设备上的板载陀螺仪。 |
| location-services | 应用使用任何形式的 Core Location。 |
| gps | 应用使用 Core Location，并需要 GPS 定位的额外精度。 |
| magnetometer | 应用使用 Core Location，并需要与航向相关的事件——即行进方向。（磁力计就是内置指南针。） |
| gamekit | 应用需要 Game Center 访问权限（iOS 4.1 及更高版本）。 |
| microphone | 应用使用内置麦克风或（经批准的）提供麦克风的配件。 |
| opengles-1 | 应用需要 OpenGL ES 1.1。 |
| opengles-2 | 应用需要 OpenGL ES 2.0。 |
| armv6 | 应用仅为 armv6 指令集编译（3.1 或更高版本）。 |
| armv7 | 应用仅为 armv7 指令集编译（3.1 或更高版本）。 |
| peer-peer | 应用通过蓝牙使用 GameKit 点对点连接（3.1 或更高版本）。 |
| bluetooth-le | 应用需要蓝牙低功耗支持（5.0 及更高版本）。 |

例如，考虑一个在配备摄像头的设备上运行时提供拍照选项的应用。如果该应用在其他方面也能在没有摄像头的早期 iPod touch 设备上运行，就不要包含 still-camera 限制。相反，应在应用内部检查摄像头能力，并在适当的时候呈现摄像头选项。添加 still-camera 限制会将许多早期 iPod touch（第一代至第三代）和 iPad（第一代）用户从你的潜在客户群中排除。

## 用户权限说明

为了保护隐私，最终用户必须明确允许你的应用访问日历数据、摄像头、通讯录、照片、位置以及其他功能。为了说服用户选择加入，解释你的应用如何使用这些数据并描述你访问它们的原因会很有帮助。为 Info.plist 文件顶层的以下键指定字符串值：

-   NSBluetoothPeripheralUsageDescription
-   NSCalendarsUsageDescription
-   NSCameraUsageDescription
-   NSContactsUsageDescription
-   NSLocationUsageDescription
-   NSMicrophoneUsageDescription
-   NSMotionUsageDescription
-   NSPhotoLibraryUsageDescription
-   NSRemindersUsageDescription

当 iOS 向你的用户请求特定资源的权限时，它会将这些字符串作为其标准对话框的一部分显示出来。



## 其他常见的 Info.plist 键

这里列出了一些你可能会在属性列表中指定的其他常见键，以及关于它们功能的描述：

-   `UIFileSharingEnabled` (Boolean，默认关闭)——允许用户从 iTunes 访问你的应用的 Documents 文件夹内容。该文件夹出现在你的应用沙盒的顶级目录中。
-   `UIAppFonts` (数组，包含扩展名的字体名称字符串)——指定你在 bundle 中提供的自定义 TTF 字体。添加后，你可以使用标准的 `UIFont` 调用访问它们。
-   `UIApplicationExitsOnSuspend` (Boolean，默认关闭)——允许当用户点击 Home 按钮时，你的应用终止而不是转入后台。启用此属性后，iOS 将终止应用并将其从内存中清除。
-   `UIRequiresPersistentWiFi` (Boolean，默认关闭)——指示 iOS 在应用活动期间保持 Wi-Fi 连接。
-   `UIStatusBarHidden` (Boolean，默认关闭)——如果启用，应用启动时会隐藏状态栏。
-   `UIStatusBarStyle` (字符串，默认为 `UIStatusBarStyleDefault`)——指定应用启动时状态栏的样式。

## 配方：检查设备接近度和电池状态

`UIDevice` 类提供了一系列 API，使你可以跟踪设备特性，包括电池和接近传感器的状态。食谱 14-1 展示了如何启用和查询对这两种技术的监控。两者都通过通知的形式提供更新，你可以订阅这些通知，以便你的应用程序能获知重要的状态变化。

## 启用和禁用接近传感器

目前，接近功能是 iPhone 特有的特性。iPod touch 和 iPad 不提供接近传感器。除非你有迫切的原因将 iPhone 贴在身体部位上（或反之），否则使用接近传感器几乎没有什么实际用途。

当接近功能启用时，它有一个主要任务：检测其正前方是否有大物体。如果有，它会关闭屏幕并发送一个通用通知。移开遮挡的物体后，屏幕会重新打开。这可以防止你在通话时误触按钮或用耳朵拨号。一些设计不佳的保护壳可能会使 iPhone 的接近传感器无法正常工作。

Siri 使用了接近功能。当你将手机举到耳边时，它会记录你的查询并发送以进行解释。Siri 的语音界面操作不依赖于可视化 GUI。

食谱 14-1 展示了如何在 iPhone 上使用接近感知。其代码使用 UIDevice 类来切换接近监控，并订阅 UIDeviceProximityStateDidChangeNotification 以捕获状态变化。这两种状态分别是开启和关闭。当 UIDevice 的 proximityState 属性返回 YES 时，表示接近传感器已被激活。

## 监控电池状态

你可以通过编程方式跟踪电池和充电状态。API 使你可以知道电池的充电程度，以及设备是否连接到充电源。电池等级是一个浮点值，范围在 1.0（充满电）和 0.0（完全没电）之间。它提供一个大致的放电水平，你可以用它来在执行给设备带来异常负担的操作之前进行查询。

例如，你可能想提醒用户避免执行大量的数学运算，并建议用户将设备连接到电源。你通过此 UIDevice 调用获取电池等级，返回的值以 5% 的增量递增：

```
NSLog(@"Battery level: %0.2f%@",
      [UIDevice currentDevice].batteryLevel * 100);
```

充电状态有四种可能的值。设备可能正在充电（即连接到电源源）、已充满、未插电源，或者是一个通用的“未知”。使用 UIDevice 的 batteryState 属性来恢复状态：

```
NSArray *stateArray = @[
    @"Battery state is unknown",
    @"Battery is not plugged into a charging source",
    @"Battery is charging",
    @"Battery state is full"];
```

```
NSLog(@"Battery state: %@",
      stateArray[[UIDevice currentDevice].batteryState]);
```

不要将这些选项视为持久状态。相反，将其视为对设备当前实际发生情况的一瞬反映。它们不是标志。它们不会通过 OR 操作组合成一个通用的电池描述。相反，这些值反映的是最近的状态变化。

你可以通过响应电池状态发生变化的通知轻松监控状态变化。这样，你可以捕获瞬时事件，例如电池最终完全充满、用户插入电源进行充电，以及用户断开该电源的时刻。

要开始监控，将 batteryMonitorEnabled 属性设置为 YES。在监控期间，UIDevice 类会在电池状态或等级变化时生成通知。食谱 14-1 订阅了这两个通知。请注意，你也可以直接检查这些值，而无需等待通知。Apple 没有保证等级变化更新的频率，但正如你通过测试此食谱所发现的那样，它们以相当规律的频率到达。

### 配方 14-1 监控接近度和电池

```
// View the current battery level and state
// (void)peekAtBatteryState
{
    NSArray *stateArray = @[@"Battery state is unknown",
                            @"Battery is not plugged into a charging source",
                            @"Battery is charging",
                            @"Battery state is full"];    
    
    NSString *status = [NSString stringWithFormat:
                        @"Battery state: %@, Battery level: %0.2f%%.",
                        stateArray[[UIDevice currentDevice].batteryState],
                        [UIDevice currentDevice].batteryLevel * 100];
    
    NSLog(@"%@", status);
}
```

```
// Show whether proximity is being monitored
// (void)updateTitle
{
    self.title = [NSString stringWithFormat:@"Proximity %@",
                  [UIDevice currentDevice].proximityMonitoringEnabled ? @"On" : @"Off"];
}
```

```
// Toggle proximity monitoring off and on
// (void)toggle:(id)sender
{
    // Determine the current proximity monitoring and toggle it
    BOOL isEnabled = [UIDevice currentDevice].proximityMonitoringEnabled;
    [UIDevice currentDevice].proximityMonitoringEnabled = !isEnabled;
    [self updateTitle];
}
```

```
-(void)loadView
{
    self.view = [[UIView alloc] init];
    
    // Enable toggling and initialize title
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Toggle", selector(toggle:));
    [self updateTitle];
}
```

```
// Add proximity state checker
[NSNotificationCenter defaultCenter]
    addObserverForName:UIDeviceProximityStateDidChangeNotification
    object:nil queue:[NSOperationQueue mainQueue])
    usingBlock: ^(NSNotification *notification) {
    // Sensor has triggered either on or off
    NSLog(@"The proximity sensor %@", 
        [UIDevice currentDevice].proximityState ?
        @"will now blank the screen" : @"will now restore the screen"]);
};

// Enable battery monitoring
[[UIDevice currentDevice] setBatteryMonitoringEnabled:YES];

// Add observers for battery state and level changes
[[NSNotificationCenter defaultCenter]
    addObserverForName:UIDeviceBatteryStateDidChangeNotification
    object:nil queue:[NSOperationQueue mainQueue]
    usingBlock: ^(NSNotification *notification) {
        // State has changed
        NSLog(@"Battery State changed");
        [self peekAtBatteryState];
    }];

[[NSNotificationCenter defaultCenter]
    addObserverForName:UIDeviceBatteryLevelDidChangeNotification
    object:nil queue:[NSOperationQueue mainQueue]
    usingBlock: ^(NSNotification *notification) {
        // Level has changed
        NSLog(@"Battery Level changed");
        [self peekAtBatteryState];
    }];
```

### 获取此配方的代码

要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并前往第 14 章的文件夹。

## 检测 Retina 支持

近年来，除了少数低端设备外，Apple 已将所有设备转换为 Retina 显示屏。根据 Apple 的说法，Retina 显示屏的像素密度足够高，以至于人眼无法分辨单个像素。搭载高分辨率艺术资源的应用利用了这种改进的显示质量。

UIScreen 类提供了一种简单的方法，用于检查当前设备是否提供内置的 Retina 显示屏。检查 screen.scale 属性，它提供了将逻辑坐标空间中的点（每点大约 1/160 英寸）转换到设备坐标的系数


缩放比例（像素）。对于标准显示器，它是 1.0，因此 1 点对应 1 像素。对于 Retina 显示器，它是 2.0（每点 4 像素）：

```objective-c
- (BOOL) hasRetinaDisplay
{
    return ([UIScreen mainScreen].scale == 2.0f);
}
```

`UIScreen` 类还提供了两个有用的显示尺寸属性。`bounds` 返回屏幕的边界矩形，以点为单位。这会给出屏幕的完整尺寸，不受任何屏幕内元素（例如状态栏、导航栏或标签栏）的影响。`applicationFrame` 属性同样以点为单位，它不包括状态栏，为应用程序的初始窗口大小提供框架。

## 示例：获取额外的设备信息

`sysctl()` 和 `sysctlbyname()` 都可用于检索系统信息。这些标准 UNIX 函数会向操作系统查询硬件和操作系统细节。通过浏览 Macintosh 上的 `/usr/include/sys/sysctl.h` 包含文件，你可以大致了解所提供的范围。在那里，你可以找到一份详尽的常量列表，这些常量可用作这些函数的参数。

这些常量使你能够检查核心信息，例如系统的 CPU 数量、可用内存量等等。示例 14-2 演示了此功能。它引入了一个 `UIDevice` 类别，用于收集系统信息并通过一系列方法调用返回这些信息。

你可能会疑惑，既然标准的 `UIDevice` 类会按需返回设备型号，为什么这个类别还包含一个 `platform` 方法。答案在于区分不同类型的设备单元。

iPhone 3GS 的型号就是 `iPhone`，iPhone 4S 的型号也是如此。相比之下，本示例为 3GS 返回的 `platform` 值是 `iPhone2,1`，为 iPhone 4S 返回 `iPhone4,1`，为 iPhone 5 返回 `iPhone5,1`。这使你能够以编程方式将 3GS 设备与第一代 iPhone（`iPhone1,1`）或 iPhone 3G（`iPhone1,2`）区分开来。

每个型号都提供不同的内置功能。确切知道你所处理的是哪款 iPhone，有助于你判断该设备是否可能支持诸如辅助功能、GPS 和磁力计等功能。

### 示例 14-2 扩展设备信息收集

```objective-c
@implementation UIDevice (Hardware)
+ (NSString *)getSysInfoByName:(char *)typeSpecifier
{
    // Recover sysctl information by name
    size_t size;
    sysctlbyname(typeSpecifier, NULL, &size, NULL, 0);

    char *answer = malloc(size);
    sysctlbyname(typeSpecifier, answer, &size, NULL, 0);

    NSString *results = [NSString stringWithCString:answer
                     encoding:NSUTF8StringEncoding];
    free(answer);

    return results;
}

- (NSString *)platform
{
    return [[UIDevice getSysInfoByName:@"hw.machine"];
}

- (NSUInteger)getSysInfo:(uint)typeSpecifier
{
    size_t size = sizeof(int);
    int results;
    int mib[2] = {CTL_HW, typeSpecifier};
    sysctl(mib, 2, &results, &size, NULL, 0);
    return (NSUInteger) results;
}

- (NSUInteger)busFrequency
{
    return [[UIDevice getSysInfoByName:@"HW_BUS_FREQ"];
}

- (NSUInteger)totalMemory
{
    return [[UIDevice getSysInfoByName:@"HW_PHYSMEM"];
}

- (NSUInteger)userMemory
{
    return [[UIDevice getSysInfoByName:@"HW_USERMEM"];
}

- (NSUInteger)maxSocketBufferSize
{
    return [[UIDevice getSysInfoByName:@"KIPC_MAXSOCKBUF"];
}

@end
```

获取本示例的代码
要找到本示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 14 章对应的文件夹。

## Core Motion 基础

Core Motion 框架集中了对 iOS 硬件生成的运动数据的访问。它提供对三个关键板载传感器的监测：陀螺仪，用于测量设备旋转；磁力计，用于测量罗盘方位；以及加速度计，用于检测沿三个轴的重力变化。第四个入口点称为设备运动，它将这三个传感器组合到一个单一的监测系统中。

Core Motion 使用这些传感器的原始值来创建可读的测量结果，主要以力向量的形式呈现。可测量的项目包括以下属性：

-   **姿态**——设备姿态是设备相对于某个参考系的朝向。姿态由横滚、俯仰和偏航角三元组表示，每个角都以弧度为单位。
-   **旋转速率**——旋转速率是设备围绕其三个轴旋转的速率。旋转包括 x、y 和 z 角速度值，单位为弧度每秒。
-   **重力**——重力是设备当前的加速度向量，由正常重力场施加。重力沿 x、y 和 z 轴测量，单位为 g。每个单位代表地球施加的标准重力（即 32 英尺/秒²，或 9.8 米/秒²）。
-   **用户加速度**——用户加速度是用户施加的加速度向量。与重力一样，用户加速度沿 x、y 和 z 轴测量，单位为 g。将用户向量和重力向量相加，即表示施加到设备上的总加速度。
-   **磁场**——磁场是表示设备附近整体磁场值的向量。该场沿 x、y 和 z 轴测量，单位为微特斯拉。还会提供校准精度，以告知你的应用程序磁场测量的质量。

## 测试传感器

正如你在本章前面读到的，你可以使用应用程序的 `Info.plist` 文件来要求或排除板载传感器。你也可以通过查询 Core Motion 的 `CMotionManager` 对象，在应用内测试每种传感器支持：

```objective-c
if ([motionManager gyroAvailable]) {
    [motionManager startGyroUpdates];
}
```

```objective-c
if (motionManager.magnetometerAvailable)
    [motionManager startMagnetometerUpdates];

if (motionManager.accelerometerAvailable)
    [motionManager startAccelerometerUpdates];

if (motionManager.deviceMotionAvailable)
    [motionManager startDeviceMotionUpdates];
```

## 访问传感器数据

Core Motion 提供了两种访问传感器数据的机制。对于周期性、被动地访问运动数据，请激活相应的传感器（例如 `startAccelerometerUpdates`），然后从 `CMMotionManager` 对象上相应的运动数据属性（`accelerometerData`）访问数据。

在轮询不足够的情况下，你可以使用基于块的更新机制，为每次传感器使用执行你提供的块（例如 `startAccelerometerUpdatesToQueue:withHandler:`）。使用处理方法时，务必设置传感器的更新间隔（`accelerometerUpdateInterval`）。该间隔受最小值和最大值限制，因此如果实际频率对你的应用至关重要，请确保检查传递给块的数据对象所关联的时间戳。

## 示例：使用加速度定位“上方”

iPhone 和 iPad 提供三个板载传感器，用于测量沿设备垂直轴的加速度：左右（X）、上下（Y）和前后（Z）。这些值指示影响设备的力，既来自重力，也来自用户运动。你可以通过将 iPhone 绕头部摆动（向心力）或从高楼扔下（自由落体）来获得一些很酷的力反馈。不幸的是，在你的 iPhone 变成一堆昂贵的废金属后，你可能无法恢复那些数据。

要监测加速度计更新，请创建一个 Core Motion 管理器对象，设置更新间隔，并启动管理器，传入一个要处理的处理块：

```objective-c
motionManager = [[CMMotionManager alloc] init];
motionManager.accelerometerUpdateInterval = 0.005;
if (motionManager.isAccelerometerAvailable)
{
    [motionManager startAccelerometerUpdatesToQueue:
        [NSOperationQueue mainQueue]
        withHandler:^(CMAccelerometerData *accelerometerData,
            NSError *error) {
            // handle the accelerometer update
    }];
}
```



使用 Core Motion 时，始终检查所请求传感器的可用性。启动后，你的处理块会接收 CMAccelerometerData 对象，你可以跟踪并响应这些对象。这些对象中的每一个都包含一个 CMAcceleration 结构，该结构由 x、y 和 z 轴的浮点值组成，每个值的范围从 –1.0 到 1.0。

配方 14-3 使用这些值来帮助确定“向上”方向。它计算 X 和 Y 加速度矢量之间的反正切值，并返回向上偏移角度。随着接收到新的加速度消息，该配方会旋转一个带有箭头图片的 UIImageView 实例，如图 14-1 所示，使其指向上方。对用户操作的实时响应可确保无论用户如何重新调整设备方向，箭头都持续指向上方。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_594_0.png)

图 14-1 一点数学知识通过使用 x 和 y 力矢量执行反正切函数来恢复“向上”方向。在此示例中，无论用户如何重新调整设备方向，箭头始终指向上方。

### 配方 14-3 处理加速度事件

```
- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    arrow = [[UIImageView alloc] initWithImage:[UIImage imageNamed:@"arrow"]];
    [self.view addSubview:arrow];
    PRECONSTRAINTS(arrow);
    CENTER_VIEW(self.view, arrow);

    motionManager = [[CMMotionManager alloc] init];
    motionManager.accelerometerUpdateInterval = 0.005;
    if (motionManager.isAccelerometerAvailable)
    {
        [motionManager
            startAccelerometerUpdatesToQueue:
                [NSOperationQueue mainQueue]
            withHandler:
                ^(CMAccelerometerData *accelerometerData,
                  NSError *error) {
                    CMAcceleration acceleration =
                        accelerometerData.acceleration;

                    // Determine up from the x and y acceleration components
                    float xx = acceleration.x;
                    float yy = acceleration.y;
                    float angle = atan2(yy, xx);
                    [arrow setTransform:CGAffineTransformMakeRotation(angle)];
                }];
    }
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 14 章的文件夹。

## 使用基本方向

UIDevice 类使用内置的 orientation 属性来提供设备的物理方向。iOS 设备支持该属性的七个可能值：

-   UIDeviceOrientationUnknown——当前方向未知。
-   UIDeviceOrientationPortrait——主屏幕按钮朝下。
-   UIDeviceOrientationPortraitUpsideDown——主屏幕按钮朝上。
-   UIDeviceOrientationLandscapeLeft——主屏幕按钮在右侧。
-   UIDeviceOrientationLandscapeRight——主屏幕按钮在左侧。
-   `UIDeviceOrientationFaceUp`——屏幕正面朝上。
-   `UIDeviceOrientationFaceDown`——屏幕正面朝下。

在典型的应用程序会话期间，设备可能会经过这些方向中的任意一种或全部。尽管方向与板载加速度计协同创建，但这些方向不以任何方式与内置角度值绑定。

iOS 提供了两个内置宏，用于帮助确定设备方向枚举值是纵向还是横向：`UIDeviceOrientationIsPortrait()` 和 `UIDeviceOrientationIsLandscape()`。可以方便地扩展 `UIDevice` 类，将这些测试作为内置设备属性提供，如下所示：

```
@property (nonatomic, readonly) BOOL isLandscape;
@property (nonatomic, readonly) BOOL isPortrait;

- (BOOL)isLandscape
{
    return UIDeviceOrientationIsLandscape(self.orientation);
}

- (BOOL)isPortrait
{
    return UIDeviceOrientationIsPortrait(self.orientation);
}
```

在通过 `beginGeneratingDeviceOrientationNotifications` 启动方向通知之前，`orientation` 属性返回零。一旦启用了设备方向通知，你的代码就可以通过添加观察者来捕获随后的 `UIDeviceOrientationDidChangeNotification` 更新，从而直接订阅设备重新定向通知。正如你所预期的那样，你可以通过调用 `endGeneratingDeviceOrientationNotification` 来结束监听。

## 从加速度计计算方向

应用程序首次启动时，`UIDevice` 类不会报告正确的方向。只有在设备移动到新位置或 `UIViewController` 方法开始生效后，它才会更新方向。

以纵向方向启动的应用程序在用户将设备移出正确方向然后再移回正确方向之前，可能不会读取为“纵向”。这种情况在模拟器和 iPhone 设备上都会出现，并且很容易测试。（针对此问题的 Radar——提交到 Apple 问题跟踪系统中的工单——已关闭，更新说明这些功能按设计工作。）

作为一种变通方法，可以考虑通过 Core Motion 从加速度计恢复角度方向。然后你可以计算设备角度：

```
float xx = acceleration.x;
float yy = -acceleration.y;
device_angle = M_PI / 2.0f - atan2(yy, xx);

if (device_angle > M_PI)
    device_angle -= 2 * M_PI;
```

计算完成后，将基于加速度计的角度转换为设备方向。以下代码展示了可能的实现方式：

```
// Limited to the four portrait/landscape options
- (UIDeviceOrientation)accelerometerBasedOrientation
{
    CGFloat baseAngle = self.orientationAngle;
    if ((baseAngle > -M_PI_4) && (baseAngle < M_PI_4))
        return UIDeviceOrientationPortrait;
    if ((baseAngle < -M_PI_4) && (baseAngle > -3 * M_PI_4))
        return UIDeviceOrientationLandscapeLeft;
    if ((baseAngle > M_PI_4) && (baseAngle < 3 * M_PI_4))
        return UIDeviceOrientationLandscapeRight;
    return UIDeviceOrientationPortraitUpsideDown;
}
```

请注意，此示例仅查看 x-y 平面，大多数用户界面决策都需要在该平面中做出。此代码片段完全忽略了 z 轴，这意味着对于正面朝上和正面朝下的方向，你最终会得到大致随机的结果。如果需要，可以调整此代码以提供这种细微差别。

UIViewController 类的 interfaceOrientation 实例方法报告视图控制器界面的方向。尽管这不能替代加速度计读数，但许多界面布局问题取决于底层视图方向，而不是设备特性。

请注意，特别是在 iPad 上，子视图控制器可能使用与设备方向不同的布局方向。例如，嵌入式控制器可能在横向分屏视图控制器中呈现纵向布局。即便如此，也要考虑你的方向检测代码是否可以由底层界面方向满足。它可能比设备方向更可靠，尤其是在应用程序启动时。请据此进行开发。

## 计算相对角度

屏幕重新定向支持意味着界面与给定设备角度的关系必须以四分之一为单位支持，每种可能的屏幕正面朝向对应一个。由于 UIViewController 会自动旋转其屏幕上的视图，因此数学计算需要跟上，以考虑这些重新定向。

以下方法编写用于 UIDevice 类别中，计算角度，使角度与设备方向保持同步。这会创建与 GUI 当前呈现方式相匹配的简单垂直偏移：

```
- (float)orientationAngleRelativeToOrientation:(UIDeviceOrientation)someOrientation
{
    float dOrientation = 0.0f;
    switch (someOrientation)
    {
        case UIDeviceOrientationPortraitUpsideDown:
        {
            dOrientation = M_PI;
            break;
        }
        case UIDeviceOrientationLandscapeLeft:
        {
            dOrientation = -(M_PI / 2.0f);
            break;
        }
        case UIDeviceOrientationLandscapeRight:
        {
            dOrientation = (M_PI / 2.0f);
            break;
        }
        default:
            break;
    }

    float adjustedAngle =
        fmodf(self.orientationAngle - dOrientation, 2.0f * M_PI);
    if (adjustedAngle > M_PI)
        adjustedAngle -= 2.0f * M_PI;
    return adjustedAngle;
}
```

此方法使用浮点取模来获取实际屏幕角度与界面方向角度偏移之间的差值，以返回那个至关重要的垂直角度偏移。

## 注意

从 iOS 6 开始，不要使用 shouldAutorotateToInterfaceOrientation:，而应在根视图控制器和/或 Info.plist 文件上使用 supportedInterfaceOrientations 来允许和禁止方向更改。iOS 使用这两个值的交集来确定是否允许旋转。

## 配方：使用加速度移动屏幕上的对象

通过一些编程，iPhone 的板载加速度计可以使对象在屏幕上“移动”，并实时响应用户倾斜手机的方式。配方 14-4 构建了一个动画蝴蝶，用户可以在屏幕上滑动它。

实现这一点的秘诀在于向程序添加一个“物理计时器”。与配方 14-3 直接响应加速度变化的方式不同，加速度计

处理程序会测量当前的作用力。由定时器例程负责随时间推移通过改变蝴蝶的 frame 来将这些作用力施加到蝴蝶上。以下是需要记住的一些要点：

-   只要作用力的方向保持不变，蝴蝶就会加速。它的速度会增加，并根据 x 或 y 方向上的加速力程度进行缩放。

-   tick 例程由定时器调用，通过将速度向量加到蝴蝶的原点上移动蝴蝶。

-   蝴蝶的活动范围是有界的。因此当它碰到边缘时，就会停止沿该方向移动。这能让蝴蝶始终保持在屏幕上。tick 方法会检查边界条件。例如，如果蝴蝶碰到垂直边缘，它仍然可以水平移动。

-   蝴蝶会重新定向自身，使其始终“向下”坠落。这是通过在 tick 方法中应用简单的旋转变换实现的。在 frame 或 center 偏移之外使用变换时要小心。务必在应用偏移之前重置数学计算，然后重新应用任何角度变化。如果不这样做，可能会导致你的 frame 意外地放大、缩小或扭曲。

## 设置与拆除

Recipe 14-4 中的 establishMotionManager 和 shutDownMotionManager 方法使你的应用程序能够按需启动和关闭运动管理器。这些方法会在应用程序变为活动状态以及挂起时由应用程序委托调用：

```
- (void)applicationWillResignActive:(UIApplication *)application
{
    [tbcv shutDownMotionManager];
}

- (void)applicationDidBecomeActive:(UIApplication *)application
{
    [tbcv establishMotionManager];
}
```

这些方法提供了一种简洁的方式，可根据当前应用程序状态关闭和恢复运动服务。

> **注意** 定时器在其原生状态下不使用基于 block 的 API。如果你更想在定时器中使用 block 而不是回调，请查看 GitHub 以找到实现此功能的代码。

### 配方 14-4 根据加速度计反馈滑动屏幕对象

```
@implementation TestBedViewController
```

```
- (void)tick
{
    butterfly.transform = CGAffineTransformIdentity;
    // Move the butterfly according to the current velocity vector
    CGRect rect = CGRectOffset(butterfly.frame, xVelocity, 0.0f);
    if (CGRectContainsRect(self.view.bounds, rect))
        butterfly.frame = rect;
    rect = CGRectOffset(butterfly.frame, 0.0f, yVelocity);
    if (CGRectContainsRect(self.view.bounds, rect))
        butterfly.frame = rect;
    butterfly.transform =
        CGAffineTransformMakeRotation(mostRecentAngle - M_PI_2);
}
```

```
- (void)shutDownMotionManager
{
    NSLog(@"Shutting down motion manager");
    [motionManager stopAccelerometerUpdates];
    motionManager = nil;
    [timer invalidate];
    timer = nil;
}
```

```
- (void)establishMotionManager
{
    if (motionManager)
        [self shutDownMotionManager];
    NSLog(@"Establishing motion manager");
    // Establish the motion manager
    motionManager = [[CMMotionManager alloc] init];
    if (motionManager.accelerometerAvailable)
    {
        [motionManager
            startAccelerometerUpdatesToQueue:
            [NSOperationQueue currentQueue]
            withHandler:^(CMAccelerometerData *data, NSError *error)
            {
                // Extract the acceleration components
                float xx = -data.acceleration.x;
                float yy = data.acceleration.y;
                mostRecentAngle = atan2(yy, xx);

                // Has the direction changed?
                float accelDirX = SIGN(xVelocity) * -1.0f;
                float newDirX = SIGN(xx);
                float accelDirY = SIGN(yVelocity) * -1.0f;
                float newDirY = SIGN(yy);

                // Accelerate. To increase viscosity,
                // lower the additive value
                if (accelDirX != newDirX)
                {
                    xAccel = (abs(xAccel) + 0.85f) * SIGN(xAccel);
                }
                if (accelDirY != newDirY)
                {
                    yAccel = (abs(yAccel) + 0.85f) * SIGN(yAccel);
                }

                // Apply acceleration changes to the current velocity
                xVelocity = -xAccel * xx;
                yVelocity = -yAccel * yy;
            }];
    }

    // Start the physics timer
    timer = [NSTimer scheduledTimerWithTimeInterval:0.03f
                                          target:self
                                        selector:@selector(tick)
                                        userInfo:nil
                                         repeat:YES];
}
```

```
- (void)initButterfly
{
    CGSize size;

    // Load the animation cells
    NSMutableArray *butterflies = [NSMutableArray array];
    for (int i = 1; i <= 17; i++)
    {
        NSString *fileName =
        [NSString stringWithFormat:@"%@_fd.png", i];
        UIImage image = [UIImage imageNamed:fileName];
        size = image.size;
        [butterflies addObject:image];
    }

    // Begin the animation
    butterfly = [[UIImageView alloc]
    initWithFrame: (CGRect){.size=size}];
    [butterfly setAnimationImages:butterflies];

    butterfly.animationDuration = 0.75f;
    [butterfly startAnimating];

    // Set the butterfly's initial speed and acceleration
    xAccel = 2.0f;
    yAccel = 2.0f;
    xVelocity = 0.0f;
    yVelocity = 0.0f;

    // Add the butterfly
    [self.view addSubview:butterfly];
}
```

```
-(void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];

    // Get our butterfly centered
    butterfly.center = RECTCENTER(self.view.bounds);
}
```

```
-(void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    [self initButterfly];
}
```

### 获取本配方的代码

要找到本 Recipe 的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 14 章对应的文件夹。

## 配方：基于加速度计的滚动视图

几位读者要求我们在本版中包含一个倾斜滚动器 Recipe。倾斜滚动器使用设备内置的加速度计来控制围绕 UIScrollView 内容的运动。当用户调整设备时，内容会相应地“向下坠落”。这里不是将某个视图定位在屏幕上，而是让内容视图滚动到新的偏移量。

创建此界面的挑战在于确定设备静止时的轴应该在哪里。大多数人最初会建议，当设备背面平放、z 方向笔直指向空中时，显示应该稳定下来。事实证明，这其实是一个相当糟糕的设计选择。使用那个轴意味着在导航过程中屏幕实际上必须向远离观看者的方向倾斜。当设备旋转到偏离视线时，用户无法完全看到屏幕上正在发生什么，尤其是在坐姿使用设备时，以及站着从上方查看设备时某种程度上也是如此。

相反，Recipe 14-5 假设稳定位置是通过 z 轴指向大约 45 度来创建的，这是用户手持 iPhone 或 iPad 时的自然姿势。这介于屏幕朝上和屏幕朝前之间的中间位置。Recipe 14-5 中的数学计算也相应调整。从这个倾斜位置向后和向前倾斜，可以在调整过程中让屏幕保持最大可见性。

与 Recipe 14-4 相比，本 Recipe 的另一个变化是加速度常数低得多。这使得屏幕上的移动发生得更慢，让用户更容易减速并恢复导航。

### 配方 14-5 倾斜滚动器

```
- (void)tick
{
    xOff += xVelocity;
    xOff = MIN(xOff, 1.0f);
    xOff = MAX(xOff, 0.0f);

    yOff += yVelocity;
    yOff = MIN(yOff, 1.0f);
    yOff = MAX(yOff, 0.0f);

    // update the content offset based on the current velocities
    UIScrollView *sv = (UIScrollView *) self.view;
    CGFloat xSize = sv.contentSize.width - sv.frame.size.width;
    CGFloat ySize = sv.contentSize.height - sv.frame.size.height;
    sv.contentOffset = CGPointMake(xOff * xSize, yOff * ySize);
}

- (void) viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    NSString *map = @"http://maps.weather.com/images/";
    map = [map stringByAppendingString:@"20x46.jpg"];
    NSOperationQueue *queue = [[NSOperationQueue alloc] init];
    [queue addOperationWithBlock:
    ^{
        // Load the weather data
        NSURL *weatherURL = [NSURL URLWithString:map];
        NSData *imageData = [NSData dataWithContentsOfURL:weatherURL];

        // Update the image on the main thread using the main queue
        [[NSOperationQueue mainQueue] addOperationWithBlock:^{
            UIImage *weatherImage = [UIImage imageWithData:imageData];
        }];
```




```objc
UIImageView *imageView =
[[UIImageView alloc] initWithImage:weatherImage];
CGSize initSize = weatherImage.size;
CGSize destSize = weatherImage.size;
// Ensure that the content size is significantly bigger
// than the screen can show at once
while ((destSize.width < (self.view.frame.size.width * 4)) ||
(destSize.height < (self.view.frame.size.height * 4)))
{
destSize.width += initSize.width;
destSize.height += initSize.height;
}
imageView.frame = (CGRect){.size = destSize};
UIScrollView *sv = [[UIScrollView alloc] initWithFrame: self.view];
sv.contentSize = destSize;
[sv addSubview:imageView];
// only allowing accelerometer-based scrolling
scrollView.userInteractionEnabled = NO;
// Activate the accelerometer
[[motionManagerQueue mainQueue] withHandler:
^(CMAccelerometerData *accelerometerData,
NSError *error) {
// extract the acceleration components
CMAcceleration acceleration =
accelerometerData.acceleration;
float xx = -acceleration.x;
// between face-up and face-forward
float yy = (acceleration.z + 0.5f) * 2.0f;
// Has the direction changed?
float accelDirX = SIGN(xxVelocity) * -1.0f;
float newDirX = SIGN(xx);
float accelDirY = SIGN(yyVelocity) * -1.0f;
float newDirY = SIGN(yy);
// Accelerate. To increase viscosity lower the additive value
if (accelDirX == newDirX)
{
xAccel = (abs(xAccel) + 0.005f) * SIGN(xAccel);
}
if (accelDirY == newDirY)
{
yAccel = (abs(yAccel) + 0.005f) * SIGN(yAccel);
}
// Apply acceleration changes to the current velocity
xVelocity = -xAccel * xx;
yVelocity = -yAccel * yy;
]);

// Start the physics timer
[NSTimer scheduledTimerWithTimeInterval:0.03f
target:self selector:@selector(tick)
userInfo:nil repeats:YES];
}
```

### 获取本配方代码

要查找本配方的完整示例项目，请将浏览器指向 [https://github.com/erica/iOS-7-Cookbook](https://github.com/erica/iOS-7-Cookbook) 并前往第 14 章的文件夹。

## 配方：获取和使用设备姿态

想象一台 iPad 平放在桌面上。iPad 上显示着一张图片，你可以俯身观看它。现在想象你旋转平放在桌面上的 iPad，但当 iPad 移动时，图片看起来保持静止，与周围世界保持相同的对齐方式。无论你怎么旋转 iPad，图片都不会随设备“移动”，因为图片视图会更新以平衡物理移动。这就是配方 14-6 的工作原理，它利用了设备内置的陀螺仪——这是使该配方正常工作的一项必要要求。

无论你怎么持握设备，图片都会随之调整。除了这种平面的操作外，你还可以拿起设备并在空间中调整其方向。如果你翻转设备并从上方观看，你会看到图片反转后的“底部”。当你操作设备时，图片会做出响应，在该 iPad 内创建一个虚拟的静止世界。

配方 14-6 展示了如何通过几个简单的几何变换来实现这一点。它建立了一个运动管理器，订阅设备运动更新，然后根据运动管理器返回的翻滚角、俯仰角和偏航角应用图像变换。

### 配方 14-6 使用设备运动更新将图像固定在空间中

```objc
- (void)shutDownMotionManager
{
    NSLog(@"Shutting down motion manager");
    [motionManager stopDeviceMotionUpdates];
    motionManager = nil;
}
```

```objc
- (void)establishMotionManager
{
    if (motionManager)
        [self shutDownMotionManager];

    NSLog(@"*Establishing motion manager*");

    // Establish the motion manager
    motionManager = [[CMMotionManager alloc] init];
    if (motionManager.deviceMotionAvailable)
    {
        [motionManager
            startDeviceMotionUpdatesToQueue:
            [NSOperationQueue currentQueue]
            withHandler: ^(CMDeviceMotion *motion, NSError *error) {
                CATransform3D transform;
                transform = CATransform3DMakeRotation(
                    motion.attitude.pitch, 1, 0, 0);
                transform = CATransform3DRotate(transform,
                    motion.attitude.roll, 0, 1, 0);
                transform = CATransform3DRotate(transform,
                    motion.attitude.yaw, 0, 0, 1);
                imageView.layer.transform = transform;
            }];
    }
}
```

### 获取本配方代码

要查找本配方的完整示例项目，请将浏览器指向 [https://github.com/erica/iOS-7-Cookbook](https://github.com/erica/iOS-7-Cookbook) 并前往第 14 章的文件夹。

## 使用运动事件检测摇晃

当 iPhone 检测到运动事件（例如摇晃）时，它会将该事件传递给当前第一响应者，即响应者链中的主要对象。响应者是能够处理事件的物体。所有视图和窗口都是响应者，应用程序对象也是。

响应者链提供了一组对象层次结构，所有对象都可以响应事件。当链中前端的对象处理了一个事件后，该事件就不会继续向下传递。如果该对象无法处理它，事件可以传递给下一个响应者。

对象可以通过调用 `becomeFirstResponder` 来声明自己成为第一响应者。在此代码片段中，`UIViewController` 确保其视图每次在屏幕上出现时都成为第一响应者，并在消失时放弃第一响应者位置：

```objc
-(BOOL)canBecomeFirstResponder {
    return YES;
}
```

```objc
// Become first responder whenever the view appears
-(void)viewDidAppear:(BOOL)animated {
    [super viewDidAppear:animated];
    [self becomeFirstResponder];
}
```

```objc
// Resign first responder whenever the view disappears
-(void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    [self resignFirstResponder];
}
```

第一响应者接收所有触摸和运动事件。运动回调镜像了 `UITouch` 的触摸回调阶段。回调方法如下：

- **motionBegan:withEvent:** — 此回调指示运动事件的开始。就本文撰写时而言，只识别一种运动事件：摇晃。未来情况可能有所不同，因此建议在代码中检查运动类型。
- **motionEnded:withEvent:** — 第一响应者在运动事件结束时接收此回调。
- **motionCancelled:withEvent:** — 与触摸类似，运动可能因来电和其他系统事件而被取消。苹果建议在生产代码中实现所有三个运动事件回调（以及类似地，实现所有四个触摸事件回调）。

以下代码片段展示了一对运动回调示例：

```objc
-(void)motionBegan:(UIEventSubtype)motion
withEvent:(UIEvent *)event {
    // Play a sound whenever a shake motion starts
    if (motion != UIEventSubtypeMotionShake) return;
    [self playSound:startSound];
}
```

```objc
-(void)motionEnded:(UIEventSubtype)motion withEvent:(UIEvent *)event {
    // Play a sound whenever a shake motion ends
    if (motion != UIEventSubtypeMotionShake) return;
    [self playSound:endSound];
}
```

如果在设备上测试此功能，请注意以下几点。首先，从用户角度来看，`began` 和 `ended` 事件几乎是同时发生的。为这两种类型播放声音有点过度。其次，侧面到侧面的摇晃检测存在偏差。iPhone 在检测侧面到侧面的摇晃方面比前后和上下摇晃做得更好。最后，苹果的 motion 实现使用了轻微的锁定方法。在处理完前一个事件后大约一秒之内，无法生成新的运动事件。这与“摇动洗牌”和“摇动撤销”事件使用的锁定机制相同。

## 配方：使用外部屏幕

使用外部屏幕有很多方法。以最新的 iPad 为例。第二代、第三代和第四代型号提供内置的屏幕镜像功能。连接 VGA 或 HDMI 线缆，即可在外部显示器和内置屏幕上显示内容。某些设备允许使用 AirPlay（苹果专有的无缆空中视频解决方案）无线将屏幕镜像到 Apple TV。这些镜像功能非常方便，但在 iOS 中你并不局限于仅仅将内容从一个屏幕复制到另一个屏幕。

`UIScreen` 类允许你独立地检测并写入外部屏幕。你可以将任何连接的显示器视为一个新窗口，并为该显示器创建内容，独立于你在主要设备屏幕上显示的任何视图。你可以对任何有线屏幕这样做，并且对于 iPad 2 及后续版本、iPhone 4S 及后续版本以及第五代及后续版本的 iPod touch，你可以使用 AirPlay 无线连接到 Apple TV 2 及后续版本。一款名为 Reflector 的第三方应用程序允许你使用 AirPlay 将显示内容镜像到 Mac 或 Windows 计算机。

几何关系很重要。原因如下：iOS 设备目前包括 320x480 旧式 iPhone 显示屏、640x960 像素的视网膜显示屏、1024x768 像素的 iPad 显示屏以及 2048x1536 像素的视网膜显示屏单元。典型的分量/输出单元生成 720x480 像素（480i 和 480p）以及 VGA 的 1024x768 和 1280x720（720p），此外还有高保真的 HDMI 输出。再加上过扫描和目标显示器限制等问题，视频输出很快就变成了一个几何挑战。

幸运的是，苹果通过一些便捷的现实适应措施应对了这一挑战。与其尝试在输出屏幕和你内置设备屏幕之间建立一一对应关系，不如基于输出显示器的可用属性来构建内容。你只需创建一个窗口，填充内容并显示它。

如果你打算开发视频输出应用程序，不要假设你的用户严格使用的是 AirPlay。许多用户仍然使用旧式电缆连接来连接显示器和投影仪。请确保你手头至少每种类型的电缆各有一根（复合、分量、VGA 和 HDMI）以及一台支持 AirPlay 的 iPhone 和 iPad，以便你可以在每种输出配置上进行彻底测试。第三方电缆（未标记为“为 iPhone/iPad 制造”）将无法工作，因此请确保购买苹果品牌的配件。




## 检测屏幕

`UIScreen` 类会报告已连接多少块屏幕：

```objective-c
#define SCREEN_CONNECTED ([UIScreen screens].count > 1)
```

每当此计数大于 1 时，你就知道有外部屏幕已连接。`screens` 数组中的第一项始终是主设备屏幕。

每块屏幕都可以报告其边界（即以点计的物理尺寸）和屏幕缩放比例（将点与像素关联起来）。两个标准通知使你可以观察屏幕何时连接到设备以及何时从设备断开连接：

```objective-c
// Register for connect/disconnect notifications
[[NSNotificationCenter defaultCenter]
 addObserver:self selector:@selector(screenDidConnect:)
 name:UIScreenDidConnectNotification object:nil];
[[NSNotificationCenter defaultCenter]
 addObserver:self selector:@selector(screenDidDisconnect:)
 name:UIScreenDidDisconnectNotification object:nil];
```

连接是指任何类型的连接，无论是有线连接还是通过 AirPlay 连接。每当收到此类更新时，务必统计屏幕数量，并调整用户界面以匹配新条件。

你有责任在新屏幕接入时设置窗口，并在断开事件发生时将其拆除。每个屏幕都应有自己的窗口来管理该输出显示器的内容。屏幕断开时不要保留窗口。让它们释放，然后在新屏幕出现时重新创建。

### 注意

镜像屏幕不会出现在 `screens` 数组中。相反，镜像存储在主屏幕的 `mirroredScreen` 属性中。当镜像被禁用、未连接，或设备能力根本不支持时，该属性为 nil。

创建新屏幕并将其用于独立外部显示始终会覆盖镜像。因此，即使用户已启用镜像，当你的应用程序开始写入并创建外部显示器时，它也会优先。

## 获取屏幕分辨率

每个屏幕都提供一个 `availableModes` 属性。这是一个分辨率对象数组，按分辨率从低到高排序。每个模式都有一个 `size` 属性，指示目标像素尺寸分辨率。许多屏幕支持多种模式。例如，VGA 显示器可能提供多达六个或更多不同分辨率。支持的分辨率数量因硬件而异。至少会有一个可用分辨率，但当有更多分辨率时，你应向用户提供选择。

## 设置视频输出

从 `[UIScreen screens]` 数组中获取外部屏幕对象后，查询可用模式并选择要使用的尺寸。通常，你可以选择列表中的最后一个模式以始终使用尽可能高的分辨率，或选择第一个模式以使用最低分辨率。

要启动视频输出流，请创建一个新的 `UIWindow`，并将其尺寸设为所选模式。向该窗口添加一个新视图用于绘制。然后将窗口分配给外部屏幕，并将其设为 key 并可见。这会命令窗口显示并准备使用。完成此操作后，再次将原始窗口设为 key。这样用户就可以继续与主屏幕交互。不要跳过这一步。没有什么比最终用户发现他们昂贵的设备不再响应触摸更让他们恼火的了。以下代码片段实现了所有这些必要步骤，以设置辅助屏幕供使用：

```objective-c
self.outputWindow = [[UIWindow alloc] initWithFrame:theFrame];
_outputWindow.screen = secondaryScreen;
[_outputWindow makeKeyAndVisible];
[delegate.view.window makeKeyAndVisible];
```

## 添加显示链接

显示链接是一种定时器，可将绘制与显示器的刷新率同步。你可以通过更改显示链接的 `frameInterval` 属性来调整此帧刷新时间。它默认为 1。数值越高，刷新率越慢。将其设为 2 会使帧率减半。当屏幕连接到设备时创建显示链接。`UIScreen` 类实现了一个方法，可返回其屏幕的显示链接对象。你指定显示链接的目标以及要调用的选择器。

显示链接会定期触发，让你知道何时更新视频输出屏幕。你可以调大间隔以减少 CPU 负载，但会因此获得较低的帧率。这是一个重要的权衡，尤其是对于需要在设备端实现高水平 CPU 响应的直接操控界面。

示例 14-7 中的代码使用 run loop 的 common 模式，以提供最小延迟。使用完显示链接后，应使其失效，将其从 run loop 中移除。

## 过扫描补偿

`UIScreen` 类允许你通过为 `overscanCompensation` 属性赋值来补偿显示屏幕边缘的像素损失。你可以指定的技术描述在 Apple 的文档中；它们基本上对应于你是想裁剪内容还是用黑色空间填充内容。

## VIDEOKit

示例 14-7 介绍了 VIDEOKit，这是一个基本的外部屏幕客户端。它演示了开始使用有线和无线外部屏幕所需的全部功能。你通过调用 `startupWithDelegate:` 建立屏幕监控。将主视图控制器传给它，其职责是创建外部内容。

内部 `init` 方法开始监听屏幕接入和断开事件，并根据需要构建和拆除窗口。每次显示链接触发时，都会调用一个非正式委托方法（`updateExternalView:`）。它传递一个位于外部窗口上的视图，委托可以根据需要在其上绘制。

在此示例附带的示例代码中，视图控制器委托存储一个局部颜色值，并使用它来为外部显示器着色：

```objective-c
- (void)updateExternalView:(UIImageView *)aView
{
    aView.backgroundColor = color;
}

- (void)action:(id)sender
{
    color = [UIColor randomColor];
}
```

每次按下操作按钮时，视图控制器都会生成一个新颜色。当 VIDEOKit 查询控制器以更新外部视图时，它会将此颜色设为背景色。你可以看到外部屏幕立即更新为新的随机颜色。

> **注意**：Reflector App（12.99 美元/单许可证，54.99 美元/5 台计算机许可证，http://reflectorapp.com）为 AirPlay 提供了出色的调试伴侣，提供了一种无需线缆/无需 Apple TV 的解决方案，可在 Mac 和 Windows 计算机上运行。它模拟 Apple TV AirPlay 接收器，让你可以直接从 iOS 广播到桌面，并记录该输出。

### 示例 14-7 VIDEOKit

```objective-c
@protocol VIDEOKitDelegate <NSObject>
- (void)updateExternalView:(UIView *)view;
@end

@interface VIDEOKit : NSObject
@property (nonatomic, weak) UIViewController<VIDEOKitDelegate> *delegate;
@property (nonatomic, strong) UIView *outputWindow;
@property (nonatomic, strong) CADisplayLink *displayLink;
- (void)startupWithDelegate:
    (UIViewController<VIDEOKitDelegate> *)aDelegate;
@end
```

```objective-c
@implementation VIDEOKit
{
    UIImageView *baseView;
}

- (void)setupExternalScreen
{
    // Check for missing screen
    if (!SCREEN_CONNECTED) return;

    // Set up external screen
    UIScreen *secondaryScreen = [UIScreen screens][1];
    UIScreenMode *screenMode =
        [[secondaryScreen availableModes] lastObject];
    CGRect rect = (CGRect){.size = screenMode.size};
    NSLog(@"Extrascreen size: %@", NSStringFromCGSize(rect.size));

    // Create new outputWindow
    self.outputWindow = [[UIWindow alloc] initWithFrame:CGRectZero];
    _outputWindow.screen = secondaryScreen;
    _outputWindow.screen.currentMode = screenMode;
    [_outputWindow makeKeyAndVisible];
    _outputWindow.frame = rect;

    // Add base video view to outputWindow
    baseView = [[UIImageView alloc] initWithFrame:rect];
    baseView.backgroundColor = [UIColor darkGrayColor];
    [_outputWindow addSubview:baseView];

    // Restore primacy of main window
    [_delegate.view.window makeKeyAndVisible];
}

- (void)updateScreen
{
    // Abort if the screen has been disconnected
    if (!SCREEN_CONNECTED && _outputWindow)
        _outputWindow = nil;

    // (Re)initialize if there's no output window
    if (SCREEN_CONNECTED && !_outputWindow)
        [self setupExternalScreen];

    // Abort if encounter some weird error
    if (!self.outputWindow) return;
}
@end
```


```
// Go ahead and update
SAFE_PERFORM_WITH_ARG(_delegate,
                      @selector(updateExternalView:), baseView);
}
```

```
- (void)screenDidConnect:(NSNotification *)notification
{
    NSLog(@"Screen connected.");
    UIScreen *screen = [[UIScreen screens] lastObject];

    if (_displayLink)
    {
        [_displayLink removeFromRunLoop:[NSRunLoop currentRunLoop]
                             forMode:NSRunLoopCommonModes];
        [_displayLink invalidate];
        _displayLink = nil;
    }

    self.displayLink = [screen displayLinkWithTarget:self
                                              selector:@selector(updateScreen:)];
    [_displayLink addToRunLoop:[NSRunLoop currentRunLoop]
                     forMode:NSRunLoopCommonModes];
}
```

```
- (void)screenDidDisconnect:(NSNotification *)notification
{
    NSLog(@"Screen disconnected.");
    if (_displayLink)
    {
        [_displayLink removeFromRunLoop:[NSRunLoop currentRunLoop]
                             forMode:NSRunLoopCommonModes];
        [_displayLink invalidate];
        self.displayLink = nil;
    }
}
```

```
- (instancetype)init
{
    self = [super init];
    if (self)
    {
        // Handle output window creation
        if (SCREEN_CONNECTED)
        {
            [self screenDidConnect:nil];
        }

        // Register for connect/disconnect notifications
        [NSNotificationCenter defaultCenter]
        addObserver:self selector:@selector(screenDidConnect:)
        name:UIScreenDidConnectNotification object:nil];
        [[NSNotificationCenter defaultCenter] addObserver:self
        selector:@selector(screenDidDisconnect:)
        name:UIScreenDidDisconnectNotification object:nil];
    }
    return self;
}

- (void)dealloc
{
    [self screenDidDisconnect:nil];
}

+ (VIDEOKit *)sharedInstance
{
    static dispatch_once_t predicate;
    static VIDEOKit *sharedInstance = nil;
    dispatch_once(&predicate, ^{
        sharedInstance = [[VIDEOKit alloc] init];
    });
    return sharedInstance;
}

+ (void)startupWithDelegate:
(UIViewController <VIDEOKitDelegate> *)aDelegate
{
    [[self sharedInstance] setDelegate:aDelegate];
}
@end
```

### 获取本配方的代码

要获取本菜谱的完整示例项目，请将浏览器指向 [https://github.com/erica/iOS-7-Cookbook](https://github.com/erica/iOS-7-Cookbook) 并进入第 14 章的文件夹。

## 追踪用户

追踪是开发人员生活中不幸的现实。Apple 弃用了提供与设备硬件绑定的唯一标识符的 `UIDevice` 属性。它将其替换为两个标识符属性。使用 `ASIdentifierManager` 类中的 `advertisingIdentifier` 来返回一个针对广告用途唯一于当前设备的设备特定标识符。`UIWebView` 上的 `identifierForVendor` 属性提供与每个应用供应商绑定的标识符。无论使用您的哪个应用程序，这都应返回相同的唯一标识符。这不是客户 ID。不同设备上的同一应用程序可以返回不同的标识符，不同供应商的应用程序也可以返回不同的标识符。

这些标识符是使用新的 `NSUUID` 类构建的。您可以在追踪场景之外使用此类来创建保证全局唯一的 UUID 字符串。Apple 写道：“UUID（通用唯一标识符），也称为 GUID（全球唯一标识符）或 IID（接口标识符），是 128 位值。UUID 通过结合在生成它的计算机上唯一的值和一个表示自 1582 年 10 月 15 日 00:00:00 以来 100 纳秒间隔数的值，在空间和时间上都是唯一的。”

UUID 类方法可按需生成新的 RFC 4122v4 UUID。使用 `[NSUUID UUID]` 返回一个新实例。（附注：它全部是大写的）从此，您可以获取 `UUIDString` 表示形式，或者通过 `getUUIDBytes:` 直接请求字节。

## 还有一件事：检查可用磁盘空间

`NSFileManager` 类使您能够确定 iPhone 上有多少可用空间以及设备整体提供了多少空间。列表 14-1 演示了如何检查这些值并使用友好的逗号格式化字符串显示结果。返回的值代表字节中的总空间和可用空间。

### 列表 14-1 恢复文件系统大小和文件系统可用大小

```
- (void)logFileSystemAttributes
{
    NSFileManager *fm = [NSFileManager defaultManager];
    NSDictionary *fsAttr =
        [fm attributesOfFileSystemForPath:NSHomeDirectory()
                                  error:nil];

    NSNumberFormatter *numberFormatter =
        [[NSNumberFormatter alloc] init];
    [numberFormatter numberStyle:NSNumberFormatterDecimalStyle];

    NSNumber *fileSystemSize =
        [fsAttr objectForKey:NSFileSystemSize];
    NSLog(@"%@ System space: %@ bytes.",
          [numberFormatter stringFromNumber:fileSystemSize]);

    NSNumber *fileSystemFreeSize =
        [fsAttr objectForKey:NSFileSystemFreeSize];
    NSLog(@"%@ System free space: %@ bytes.",
          [numberFormatter stringFromNumber:fileSystemFreeSize]);
}
```

## 摘要

本章介绍了与 iOS 设备交互的核心方法。您已经了解了如何恢复设备信息、检查电池状态以及订阅接近度事件。您学习了如何区分 iPod touch 与 iPhone 和 iPad，并确定您正在处理的是哪个型号。您发现了加速度计，并在几个示例中看到了它的应用，从简单的“寻找上方”到移动屏幕对象和抖动检测。您深入 Core Motion，学习了如何创建更新块以实时响应设备事件。您还了解了如何为应用程序添加外部屏幕支持。以下是关于您刚刚遇到的菜谱的一些结语：

- 底层调用可以兼容 App Store。它们不依赖于可能随当前固件发布而变化的 Apple API。UNIX 系统调用可能看起来令人望而却步，但许多都完全受 iOS 设备系列支持。

- 向 iTunes 提交时，使用 `Info.plist` 文件指定所需的设备功能。iTunes 使用此必需功能列表来确定应用程序是否可以下载到特定设备并能在该设备上正常运行。

- 记住设备的限制。您可能希望在执行文件密集的工作之前检查可用磁盘空间，并在让 CPU 全速运行之前检查电池电量。

- 深入 Core Motion。它提供的实时设备反馈是将 iOS 设备整合到真实世界体验的基础。

- iPhone 和 iPad 的加速度计提供了一种新颖的方式来补充基于触摸的界面。使用加速度数据来扩展“在此处触摸”基础之外的用户交互，并引入倾斜感知反馈。

- 现在 AirPlay 已切断外部显示器系线的束缚，您可以使用 Video Out 进行许多比您以前想象过的更激动人心的项目。AirPlay 和外部视频屏幕意味着您可以将 iOS 设备变成游戏和实用程序的遥控器，这些游戏和实用程序显示在大屏幕上，并在小屏幕上进行控制。

# 无障碍功能

无障碍功能增强使 iOS 向残障用户开放。通用设置功能允许用户放大（或“缩放”）显示、反转颜色等。对于开发人员来说，无障碍功能增强以 VoiceOver 为中心，它使视障用户能够“倾听”他们的 GUI。VoiceOver 将应用程序的视觉呈现转换为音频描述。

不要将 VoiceOver 与 Voice Control 或 Siri 助手混淆。前者是一种呈现 UI 音频描述的方法，并高度基于手势。后者指的是 Apple 专有的语音识别技术，用于免提交互。

本章简要概述了 VoiceOver 无障碍功能。您将阅读关于为应用程序添加无障碍标签和提示，并在模拟器和 iOS 设备上测试这些功能的内容。在第三代及以后的设备上，包括所有 iPad、iPhone 3GS 及以后的机型以及第三代及以后的 iPod touch，都可以使用并测试无障碍功能。

## 无障碍功能 101

通过为 UI 元素添加描述性属性来创建无障碍功能。这个编程接口由非正式的 `UIAccessibility` 协议定义，由一组属性组成，包括标签、提示和值。它们共同作用，向 VoiceOver 提供信息，以呈现您接口的听觉呈现形式。

您可以在代码中分配这些属性，也可以通过 Interface Builder (IB) 添加它们。列表 15-1 展示了如何设置按钮的 `accessibilityHint` 属性。此属性描述此控件如何响应用户操作。在本例中，当用户在相关文本字段中输入用户名时，按钮的提示会更新。提示会更改以匹配当前 UI 的上下文。而不是给出关于拨打电话的一般提示，更新后的版本直接命名其目标。





### 清单 15-1 以编程方式更新辅助功能信息

```
- (BOOL)textField:(UITextField *)textField
    shouldChangeCharactersInRange:(NSRange)range
    replacementString:(NSString *)string
{
    // 捕获用户名文本框的更改，并更新辅助功能提示以反映该更改
    NSString *username = textField.text;
    if (username && username.length > 1) {
        callButton.accessibilityHint = [NSString
            stringWithFormat:@"Places a call to %@", username];
    }
    else
        callButton.accessibilityHint =
            @"Places a call to the person named in the text field.";
    return YES;
}
```

`UIAccessibility` 协议包含以下属性：

- **accessibilityTraits**—一组描述 UI 元素的标志。这些标志指定了项目的行为方式或解释系统应如何处理它们。例如，这些特征包括状态（例如已选中或已启用）和行为（例如像按钮一样行为）。
- **accessibilityLabel**—描述视图角色或控件操作（例如暂停或删除）的简短短语或单词。标签可以进行本地化。
- **accessibilityHint**—描述用户对该元素执行操作后的效果的简短短语（例如，导航到主页）。提示也可以进行本地化。
- **accessibilityFrame**—专门用于非视图元素的矩形，描述该对象在屏幕上应如何呈现。视图使用其常规的 `UIView` frame 属性。
- **accessibilityPath**—一个 `UIBezierPath`，可用于非矩形元素，替代辅助功能框架。
- **accessibilityValue**—与对象关联的值，例如滑块当前的水平位置（例如 75%）或开关的开启/关闭设置（例如 ON）。

## IB 中的辅助功能

IB 身份检查器 > 辅助功能面板（参见图 15-1）允许您为界面中的 UIKit 元素添加辅助功能详细信息。这些字段及其包含的文本在辅助功能体系中扮演着不同的角色。`UIAccessibility` 协议与 IB 中呈现的检查器元素之间存在一一对应的关系。与直接代码访问一样，标签标识视图，而提示描述视图。除这些字段外，您还会找到一个通用的“启用辅助功能”复选框和多个“特征”复选框。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_620_0.png)

图 15-1 IB 的身份检查器允许您指定对象的辅助功能信息。

## 启用辅助功能

“启用”复选框控制 UIKit 视图是否配合 VoiceOver 工作。要声明元素的辅助功能支持，请在代码中将 `isAccessibilityElement` 属性设置为 YES，或在 IB 中勾选“启用辅助功能”（参见图 15-1）。此布尔属性允许 GUI 元素参与辅助功能系统。默认情况下，所有 `UIControl` 实例继承值 `YES`。

通常情况下，除非视图是需要可访问子视图的容器，否则应启用辅助功能。仅在交互或呈现的最直接层级上启用项目。用于组织其他视图的视图在语音呈现中不起有意义的作用。请排除它们。

表格视图单元格提供了辅助功能容器（即包含其他对象的对象）的良好示例。表格视图单元格的相关规则如下：

- 未嵌入控件的表格视图单元格应是可访问的。
- 嵌入了控件的表格视图单元格不应是可访问的。其子控件应是可访问的。

不可访问的容器负责报告其包含多少可访问子项以及这些子项是哪些子视图。有关为辅助功能编程容器的更多详细信息，请参阅 Apple 的 iOS 辅助功能编程指南。自定义容器视图需要声明并实现 `UIAccessibilityContainer` 协议。

## 特征（Traits）

特征用于描述 UIKit 项目的行为。VoiceOver 在描述界面时使用这些特征。如图 15-1 所示，您可以为视图分配许多可能的特征。请选择适用于所选视图的特征，请记住您可以随时以编程方式更新这些选择。

特征有助于向 VoiceOver 系统描述界面上的元素。它们指定了项目的行为以及 VoiceOver 应如何对待它们。您可以通过 `accessibilityTraits` 属性设置它们，方法是选择单个标志或将两个或多个标志进行按位或运算。您也可以在 IB 中设置它们，正如您在图 15-1 中看到的那样。这些特征在操作方式和 VoiceOver 的使用方式上各不相同。

在最基本的默认级别，有“无特征”标志：

- `UIAccessibilityTraitNone`—该元素没有特征。

还有一些标志描述用户元素是什么。包括以下标志：

- `UIAccessibilityTraitButton`—该元素是按钮。
- `UIAccessibilityTraitLink`—该元素是超链接。
- `UIAccessibilityTraitStaticText`—该元素是不可更改的文本。
- `UIAccessibilityTraitSearchField`—该元素是搜索字段。
- `UIAccessibilityTraitImage`—该元素是图片。
- `UIAccessibilityTraitKeyboardKey`—该元素充当键盘按键。
- `UIAccessibilityTraitHeader`—该元素是内容标题。

Apple 的辅助功能文档要求您一次仅勾选以下四个互斥项中的一个：按钮、链接、静态文本或搜索字段。如果按钮也作为链接使用，请选择按钮特征或链接特征，但不要两者都选。您选择最能描述该按钮使用方式的那个。同时，按钮在被点击时可能会显示图像并播放声音，您可以自由添加这些特征。

有一些基本的状态标志，用于讨论对象的选择、可调节性和交互状态：

- `UIAccessibilityTraitSelected`—该元素当前被选中，例如分段控件中的选项或表格中选定的行。
- `UIAccessibilityTraitNotEnabled`—该元素已禁用，不允许用户交互。
- `UIAccessibilityTraitAdjustable`—该元素可以设置为多个值，例如滑块或选择器。通过实现 `accessibilityIncrement` 和 `accessibilityDecrement` 方法，您可以指定每次交互调整当前值的幅度。
- `UIAccessibilityTraitAllowsDirectInteraction`—用户可以触摸并与该元素交互。

如果元素在交互时播放声音，也有相应的标志：

- `UIAccessibilityTraitPlaysSound`—元素被激活时将播放声音。

最后，还有一些状态标志用于提醒并描述元素的行为及其与更大世界的交互：

- `UIAccessibilityTraitUpdatesFrequently`—该元素变化频繁，您可能不希望其状态变化过度负担用户，例如计时器的读数。
- `UIAccessibilityTraitStartsMediaSession`—该元素开始媒体会话。使用此标志可在播放或录制音频或视频时限制 VoiceOver 的干扰。
- `UIAccessibilityTraitSummaryElement`—该元素在应用启动时提供摘要信息，例如当前设置或状态。
- `UIAccessibilityTraitCausesPageTurn`—当 VoiceOver 读完其文本时，该元素应自动翻页。

如图 15-1 所示，这些特征中的大多数（但不是全部）可以通过 IB 身份检查器面板打开或关闭。如果需要更细粒度的控制，请在代码中设置标志。

## 标签（Labels）

通过分配 `accessibilityLabel` 属性来设置元素的标签。一个好的标签告诉用户某个项目是什么，通常只用一个单词。为可访问的 GUI 添加标签的方式与为带文本的按钮添加标签的方式相同。编辑、删除和添加都描述了对象的作用。它们是极好的按钮文本和辅助功能标签文本。

但辅助功能不仅仅关乎按钮。反馈、用户照片和用户名可能描述文本视图、图像视图和文本标签的内容和功能。如果对象在界面中扮演视觉角色，它也应在 VoiceOver 中扮演听觉角色。以下是设计标签的一些提示：

- 不要在标签中添加视图类型。例如，不要使用“删除按钮”、“反馈文本视图”或“用户名文本字段”。VoiceOver 会自动添加这些信息，因此身份面板中的“删除按钮”在 VoiceOver 播放时会变成“删除按钮按钮”。
- 标签的首字母大写，但不要添加句号。VoiceOver 使用您的大写方式在朗读时正确变调标签。添加句号通常会导致 VoiceOver 以降调结束标签，这与随后提到的对象类型不太协调。“Delete. button”听起来不对。“Delete button”则没有这个问题。




- 聚合信息。当处理作为一个整体发挥作用的复杂视图时，请将该视图中的所有信息整合为一个描述性标签，并将其附加到该父视图上。例如，在一个包含多个子视图但没有单独控件的表格视图单元格中，你可以将所有文本信息聚合为一个描述整个单元格的标签。

- 仅在最低交互层级添加标签。当用户需要与子视图交互时，在该层级添加标签。其子视图可访问的父视图不需要标签。

- 本地化。本地化辅助功能字符串可使其可供最广泛的用户群体使用。

## 提示

为 accessibilityHint 属性赋值可设置元素的提示。提示告诉用户交互后预期会发生什么。特别是，它们会描述任何不直观的结果。例如，考虑这样一个界面：轻点某个姓名——例如 John Smith——会尝试通过电话呼叫该人员。姓名本身没有提供有关交互结果的信息，因此应提供提示来告知用户——例如，“给此人拨打电话”，或者更好的做法是，“给 John Smith 拨打电话”。以下是构建更好提示的技巧：

- 使用句子形式。以大写字母开头，以句号结尾。即使每个提示都有一个缺失但隐含的主语，也要这样做。例如，在“清除表单中的文本”中，隐含的主语是“此按钮”。使用句子格式可确保 VoiceOver 以恰当的语调朗读提示。

- 使用描述元素所执行操作的动词，而不是描述用户所执行操作的动词。“[此文本标签] 给此人拨打电话”为用户提供了正确的上下文。“[你将会] 给此人拨打电话”则不然。

- 不要说出图形界面元素的名称或类型。避免使用引用正在操作的界面项目的提示。跳过图形界面名称（其标签，例如“删除”）和类型（其类，例如“按钮”）。VoiceOver 会在需要的地方添加这些信息，从而避免过于冗余的朗读，例如令人困惑的“删除按钮 [标签] 按钮 [VoiceOver 描述] 按钮 [提示] 从屏幕移除项目”。请改用简洁的“从屏幕移除项目”。

- 避免描述操作。不要描述用户执行的操作。不要说“轻扫会给此人拨打电话”或“轻点会给此人拨打电话”。VoiceOver 使用自己的一组手势来激活图形界面元素。切勿直接提及手势。

- 要详尽。“拨打电话”不如“给此人拨打电话”能描述结果，更好的说法是“给 John Smith 拨打电话”。简短但充分的解释比过于简短、迫使用户猜测细节的解释更能帮助用户。避免那些需要用户再次收听才能继续的提示。

- 本地化。与标签一样，本地化辅助功能提示可适用于最广泛的用户群体。

## 使用模拟器进行测试

iOS 模拟器的辅助功能检查器旨在在将无障碍应用部署到 iOS 设备之前进行测试。模拟器的检查器会模拟 VoiceOver 与应用的交互，通过浮动面板提供即时视觉反馈（不会实际产生语音），并且无需直接使用 VoiceOver 手势界面。由于无法在模拟器中重现许多 VoiceOver 手势（例如三指轻扫和连续的按住后轻点手势），该检查器侧重于描述界面项目，而不是响应 VoiceOver 手势。

通过打开“设置”>“通用”>“辅助功能”来启用此功能。将“辅助功能检查器”切换为“开”。如图 15-2 所示的检查器会立即出现。它会列出当前所选可访问元素的当前设置。

> **注意** 遗憾的是，Apple 当前的 Xcode 5 开发工具不能正确支持模拟器的辅助功能检查器。Apple 应在未来更新中修复此问题。这里展示的屏幕截图是基于 Xcode 5 中的当前呈现方式以及 Xcode 4.6 提供的有效检查器内容编辑合成的。功能完整的界面应与所提供的内容类似。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_624_0.png)

图 15-2 iPad 模拟器的辅助功能检查器会突出显示当前选中的图形界面功能，显示其标签、提示和其他辅助功能属性。

了解如何启用和禁用检查器：检查器左上角的圆圈 X 控制该行为。单击一次可将检查器缩小为禁用的单行。再次单击可将检查器恢复为活动模式。大多数情况下，请保持检查器禁用，直到你确实需要检查图形界面项目。图 15-3 显示了辅助功能检查器中描述的按钮界面。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_625_0.png)

图 15-3 辅助功能检查器会反映在 IB 或代码中设置的、用于描述当前所选项目的值。

与 VoiceOver 一样，检查器会干扰正常的应用手势。它会拖慢你的工作，因此请谨慎使用（通常是在准备测试时）。启动应用时让检查器处于禁用但可用的状态。导航到要处理的屏幕，然后启用检查器。

当你在代码中更新辅助功能提示时，检查器会实时更新以匹配这些更改。激活检查器可让你在更改发生时查看当前提示，确保屏幕上的提示和标签反映最新的界面。

## 广播更新

你的应用应发送通知，让 VoiceOver 辅助功能系统了解直接用户交互之外的屏幕元素变化：

- 当你添加或移除图形界面元素时，UIAccessibilityLayoutChangedNotification 会向 VoiceOver 辅助功能系统预告这些变化。
- 应用可以在完成滚动操作后发送 UIAccessibilityPageScrolledNotification。该通知的对象应包含对新滚动位置的描述（例如，“第 5 页，共 17 页”或“第 2 个标签页，共 4 个”）。
- 当缩放帧发生变化时，发送 UIAccessibilityZoomFocusChanged 通知。包含一个带有 type、frame 和 view 参数的用户字典。这些参数指定已发生的缩放类型、当前缩放的帧（以屏幕坐标表示）以及包含缩放帧的视图。

除了这些更改更新之外，你还可以通过辅助功能 VoiceOver 系统广播一般公告。UIAccessibilityAnnouncementNotification 接受一个参数，即一个字符串，其中包含公告。当发生微小的图形界面变化时，或对于仅在屏幕上短暂出现的变化，或对于不直接影响界面的变化时，请使用此通知来告知用户。

## 在 iOS 上测试辅助功能

在 iPhone 或 iPad 上进行测试是无障碍开发的关键部分。设备可让你使用实际的 VoiceOver 工具，而不是基于窗口的检查器。你会听到用户将听到的内容，并且可以用手指和耳朵而不是眼睛来测试图形界面。

与模拟器一样，iPhone 提供了一种即时启用和禁用 VoiceOver 的方法。虽然你可以在“设置”中启用 VoiceOver，然后在 VoiceOver 运行时测试应用，但你会发现使用一个特殊开关要容易得多。该开关可让你避免通过使用 VoiceOver 手势从“设置”导航到应用的麻烦。你可以关闭 VoiceOver，使用正常的 iOS 交互启动应用，然后在准备测试时重新打开 VoiceOver。

要启用该开关，请执行以下步骤：

1. 转到辅助功能设置面板：导航到“设置”>“通用”>“辅助功能”。
2. 找到并轻点“辅助功能快捷键”，以显示当你连续三次按下硬件主屏幕按钮时可用的辅助功能操作列表。
3. 选择 VoiceOver 将其设置为你的三次按下操作。当它被选中（其右侧出现一个勾选标记）后，通过连续三次按下 iOS 设备底部的物理主屏幕按钮来启用和禁用 VoiceOver。语音提示会确认当前 VoiceOver 设置。




### 表 15-1 应用程序常用的 VoiceOver 手势

| 任务 | VoiceOver 等效操作 |
| :--- | :--- |
| 切换 VoiceOver | 连按三次物理 Home 键。 |
| 切换屏幕遮幕 | 三指连点屏幕三次（即用三根手指轻点屏幕三次）。 |
| 切换 VoiceOver 语音 | 用三指双击屏幕，可完全开启或关闭 VoiceOver 语音（而不仅仅是某一条描述）。 |
| 停止朗读当前项目 | 用两指双击屏幕。再次执行该手势可恢复朗读。在主屏幕上，当 VoiceOver 未激活时，该手势可停止和恢复音频播放。 |
| 激活项目（例如：激活按钮） | 方法 1：用一根手指按住该项目，再用另一根手指轻点屏幕。方法 2：轻点该项目将其选中，然后双击屏幕以激活该按钮。 |
| 调整文本插入点 | 选中可编辑的文本视图或文本域后，用单指上下轻扫来调整插入点。插入点可按字符或按单词移动，具体取决于你的偏好设置。 |
| 访问朗读文本菜单 | 选中可编辑的文本视图或文本域后，将两根手指放在屏幕上并顺时针或逆时针旋转。该手势的正式名称为“转子”（rotor）。 |
| 选择和取消选择文本 | 设置插入点并进入文本编辑模式。用双指张开和捏合来选择与取消选择文本。 |
| 输入文本 | 选中一个文本域或文本视图，然后双击屏幕以进入文本编辑模式。键盘会出现在屏幕上。方法 1：用左手的食指按住键盘上的一个按键，再用右手的食指轻点屏幕上的其他位置。这是重复使用 Delete（删除）键的最佳方式。方法 2：轻点某个按键将其选中，然后双击屏幕以输入该键。 |
| 移动滑块 | 选中滑块，然后用单指上下轻扫来调整滑块的值。 |
| 向上或向下滚动一页 | 用三指向上或向下轻扫。 |
| 向左或向右滚动一页 | 用三指向左或向右轻扫。 |
| 选择并朗读项目 | 轻点该项目。 |
| 逐字符或逐单词拼读所选项目 | 用单指向上或向下轻扫。此操作使用朗读文本菜单中的设置。 |
| 移动到下一个或上一个项目 | 用单指向左或向右轻扫。 |
| 朗读整个屏幕 | 双指向上轻扫。该操作的效果并不总是那么稳定。或者，可以采用以下方法：反复向左轻扫直到屏幕上的第一个项目，然后使用双指向下轻扫的手势，从当前选中的项目开始朗读屏幕。 |
| 解锁 | 选中“滑动解锁”滑块。用单指双击屏幕。 |

## 语音合成

在 iOS 7 中，Apple 添加了文本转语音功能，为无障碍访问以及其他任务（包括导航和一般娱乐）提供了又一件实用工具。使用 AVSpeechSynthesizer 和 AVSpeechUtterance 类可以朗读你想要的任何字符串。这对于长篇语音朗读非常方便，并且相比 VoiceOver 提供了更高层次的可编程控制，包括选择语音、音调、语速和时序。此外，即使用户没有使用“辅助功能”，此功能也可用。

清单 15-2 演示了朗读一个简单字符串，并额外加入了一点变化：从当前所有可用的英语语音中随机选择一种语音。你可以轻松地将其改为其他语言和区域设置。使用 AVSpeechSynthesisVoice 可以选择特定的语言，或遍历所有可用的语音。

### 清单 15-2 在 iOS 7 中使用文本转语音

```
- (void)action
{
    // Establish a new utterance
    AVSpeechUtterance *utterance =
        [AVSpeechUtterance speechUtteranceWithString:
            @"Hello there you beautiful world!"];

    // Slow down the rate
    utterance.rate = AVSpeechUtteranceMinimumSpeechRate +
        (AVSpeechUtteranceMaximumSpeechRate -
        AVSpeechUtteranceMinimumSpeechRate) * 0.2f;

    // Set the language
    utterance.voice = [self anotherVoiceForLanguage:@"en"];

    // Speak
    AVSpeechSynthesizer *synthesizer =
        [[AVSpeechSynthesizer alloc] init];
    [synthesizer speakUtterance:utterance];
}

- (AVSpeechSynthesisVoice *)anotherVoiceForLanguage:
    NSString *lang
{
    srand(time(NULL));
    NSArray *voices = [AVSpeechSynthesisVoice speechVoices];
    NSMutableArray *voicesForLanguage =
        [[NSMutableArray alloc] init];
    for (AVSpeechSynthesisVoice *voice in voices)
    {
        if ([voice.language hasPrefix:lang])
            [voicesForLanguage addObject:voice];
    }
    NSUInteger voiceIndex =
        rand() % voicesForLanguage.count;
    return voicesForLanguage[voiceIndex];
}
```

## 动态字体

iOS 长期以来一直支持辅助功能特性，以使应用能够适应各种能力和限制。如今在 iOS 7 下，这一理念已进入日常应用使用的主流。用户可以在所有选择加入的应用中调整显示设置。

“通用”>“文本大小”中的单个设置（见图 15-4）可全局调整阅读尺寸——包括字体粗细、行高和间距。视力较好的年轻用户可以把字体调小，每屏显示更多文本。视力较弱的老年人只需简单拖动就能要求更大的字体。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_630_0.png)

图 15-4 在 iOS 7 中，全局更改文本大小只需使用“通用”系统偏好设置中的一个简单滑块。

要在应用中使用动态字体，必须通过 preferredFontForTextStyle 方法选择字体，并传入以下样式之一：UIFontTextStyleHeadline、UIFontTextStyleSubheadline、UIFontTextStyleBody、UIFontTextStyleFootnote、UIFontTextStyleCaption1 或 UIFontTextStyleCaption2。如果你使用预配置的文本样式，而不是直接指定字体名称和大小，iOS 会根据“通用”设置适当地设置字体的样式和大小。

要响应用户对文本大小的更改，请为 UIContentSizeCategoryDidChangeNotification 添加一个观察者，并相应地更新你的 UI：

```
__weak UIViewController *weakSelf = self;
[[NSNotificationCenter defaultCenter]
    addObserverForName:UIContentSizeCategoryDidChangeNotification
              object:nil
               queue:[NSOperationQueue mainQueue]
          usingBlock:^(NSNotification *note) {
              __strong typeof(weakSelf) strongSelf = weakSelf;
              [strongSelf performSelector:@selector(updateLayout)];
          }];
```

使用自动布局和标准的 UIKit 文本元素，大部分工作会自动为你处理。通常，重置 UILabel 或 UITextView 的字体会使固有内容尺寸失效，并强制重新布局。对于手动、基于 frame 的布局，你需要调用 setNeedsLayout 来触发重新布局。

## 小结

当一个 iOS 应用向辅助功能开放时，它就成为一个更广泛生态系统中的积极参与者，拥有更大的潜在用户群。以下是一些值得记住的想法：

- 包含辅助功能标签和提示会为你的应用创造新的受众，就像语言本地化一样。添加这些内容所需的工作量相对较少，却能给你的用户带来极佳的回报。
- 在 IB 中为应用准备听觉描述时，请牢记标签和提示的作用。
- 不要害怕通过编程方式更改提示。让你的界面描述随界面一起更新，以为视障用户提供尽可能好的体验。
- iOS 的辅助功能系统是一个不断发展的系统。请持续关注 Apple 的文档，以了解最新的更新和变化。
- 使用屏幕遮幕进行测试。空白的屏幕最能近似 VoiceOver 用户的体验。





# Objective-C 字面量

想想你在代码中有多少次需要输入像 [NSNumber numberWithInteger:5] 这样千篇一律的模板来生成数字对象。也许你已经定义了宏来简化编码。从 Xcode 4.4 和 LLVM 4.0 开始，Objective-C 字面量引入了一些特性，把诸如 NSNumber 和 NSArray 创建实例这类笨拙的构造，变成了易读而精简的表达式。

作为长期为 NSNumber 声明创建/使用宏定义的人，我们非常喜欢这些字面量所带来的更可读、更简洁的代码。这些字面量省去了大量的输入，并提供了自然、连贯的呈现方式。

现在，你不必再建立一连串没完没了的声明，而可以直接使用像 @5 这样简单的字面量。这种数字字面量和你多年来使用的字符串字面量如出一辙。字符串是在 @ 符号后跟一个字符串常量（例如 @"hello"）；数字则是在 @ 符号后跟一个数值。类似的字面量还简化了 NSDictionary 和 NSArray 的创建与索引。

这一新进展把以往冗长的构造压缩在一起，形成更简单、更简洁的表示形式。

## 数字

借助其 LLVM Clang 编译器的魔力，Xcode 的数字字面量允许你把整数、浮点数之类的标量值包装进对象容器中。只需在标量前加上 @ 前缀。例如，你可以按如下方式把 2.7182818 转换为一个符合规范的 NSNumber 对象：

```
NSNumber *eDouble = @2.7182818;
```

这个字面量在功能上等价于下面的写法：

```
NSNumber *eDouble = [NSNumber numberWithDouble: 2.7182818];
```

区别在于，编译器替你完成了繁重的活儿。你不必使用类方法调用，也不必写出完整的方法（连同方括号一起）。相反，你只需在数字前加上 @，剩下的工作交给 Clang 去做。

标准后缀让你可以指定一个数字是 float（f）、long（L）、long long（LL）还是 unsigned（U）。下面是一些使用它们的示例。注意每个声明多么简单，不需要你使用大量专门的方法调用：

```
NSNumber *two = @2; // [NSNumber numberWithInt:2];
NSNumber *twoUnsigned = @2U; // [NSNumber numberWithUnsignedInt:2U];
NSNumber *twoLong = @2L; // [NSNumber numberWithLong:2L];
NSNumber *twoLongLong = @2LL; // [NSNumber numberWithLongLong:2LL];
NSNumber *twoDouble = @2.7182818; // [NSNumber numberWithDouble: 2.7182818];
NSNumber *efloat = @2.7182818F; // [NSNumber numberWithFloat: 2.7182818F];
```

遗憾的是，根据 Clang 规范，你无法包装 long double 类型的数字。（Apple 的运行时也不支持 long double。）请注意，下面的语句会导致编译器报错：

```
NSNumber *longDouble = @2.7182818L; // Will not compile
```

布尔常量 @YES 和 @NO 会生成等价于 [NSNumber numberWithBool:YES] 和 [NSNumber numberWithBool:NO] 的数字对象。

最后，注意 @-5 在 Xcode 4.5 及更高版本中可用。你不必把值括在圆括号里。

## 装箱

Xcode 4.4 只支持在 @ 之后使用字面量标量常量。如果你想先对一个值求值，再把它转换为数字对象，就必须使用传统的方法调用：

```
NSNumber *two = [NSNumber numberWithInt:(1+1)];
```

Xcode 4.5 引入了装箱表达式支持，避免了这种笨拙的做法。装箱表达式是指先被求值、然后转换为数字对象的值。装箱表达式用圆括号括起来，它告诉编译器先求值，再转换为对象。例如：

```
NSNumber *two = @(1+1);
```

以及

```
int foo = ...; // some value
NSNumber *another = @(foo);
```

装箱表达式并不限于数字，它们同样适用于字符串。下面的赋值会对 @"str1") 的结果求值，并由这些结果构造出一个 NSString（也就是 @"World!"）：

```
NSString *results = @{@"Hello World!", @""};
```

## 枚举

在使用装箱时，你还需要考虑其他一些因素。以枚举为例。虽然你可能认为自己应该能够定义一个枚举然后直接使用它，但允许以 @ 开头、后接文本的用户自定义序列会引发问题。请看下面这个选得不太好的枚举：

```
enum { interface, implementation, protocol };
```

你可能会设想，通过下面的定义就能创建一个值为 2 的 NSNumber：

```
NSNumber *which = @protocol;
```

很明显，这样做很糟糕。装箱可以避免与当前及未来以 @ 作分隔的字面量产生任何冲突：

```
NSNumber *which = @(protocol); // [NSNumber numberWithInt:2];
```

## 容器字面量

容器字面量为 LLVM Clang 编译器又增添了一项出色的语言特性。在此之前，你必须像下面这段代码那样创建字典和数组，它创建了一个含三个元素的数组和一个含三个键的字典：

```
NSArray *array = [NSArray arrayWithObjects: @"one", @"two", @"three", nil];
NSDictionary *dict = [NSDictionary dictionaryWithObjectsAndKeys:
    @"value 1", @"key 1",
    @"value 2", @"key 2",
    @"value 3", @"key 3",
    nil];
```

这些写法冗长，而且需要一个 nil 终止符。这并不总是坏事，但它确实容易被忘记，而且几乎每位开发者都在某个时候被它坑过。更重要的是，字典声明要求先写值、后写键。这与大多数人构想和表达字典条目的方式正好相反，尽管方法名已经表明了正确的顺序。

容器字面量通过引入一种全新的、更简单的语法解决了这两个问题。下面的示例声明了一个数组和一个字典，其内容与前面详细介绍的手动示例相同：

```
NSArray *array = @[@"one", @"two", @"three"];
NSDictionary *dict = @{
    @"key 1": @"value 1",
    @"key 2": @"value 2",
    @"key 3": @"value 3"
};
```

数组字面量由方括号和逗号分隔的项列表组成。字典则由花括号括起来的列表构成，其中逗号分隔的键/值对通过冒号关联。在这两种情况下，你都不需要添加 nil 终止符。注意，键/值的顺序被改成了合理得多的“先键后值”，而不是旧式的“先对象后键”布局。

求值时，这些表达式产生的结果与前面用传统方式声明的两个赋值相同。标准的容器规则依然适用：

-   不要添加求值结果为 nil 的键或值。
-   确保每一项的类型都是对象指针。
-   键必须符合 <NSCopying>。

## 下标

Clang 引入了使用标准下标（通过方括号）访问容器的方式。换句话说，现在你可以像访问 C 数组那样访问 NSArray。对 NSDictionary 也可以这样做，只不过是用键而不是数字来索引。下面是用前面声明的数组和字典进行访问的几个示例：

```
NSLog(@"%@", array[1]); // @"two"
NSLog(@"%@", dictionary[@"key2"]); // @"value 2"
```

但你并不局限于值的查找。使用这种新语法，你还可以对可变实例执行赋值。下面演示如何在简单赋值中使用新的下标特性：

```
mutableArray[0] = @"first";
mutableDictionary[@"some key"] = @"new value";
```

你仍然要留意索引。读取或写入超出数组范围的索引会抛出异常。

最棒的是，你可以通过实现对几个核心方法的支持，把这种下标行为扩展到自定义类。因此，如果你想让自定义类的某个元素提供索引访问，只需实现下列一个或多个方法即可提供该支持：

-   (id) objectAtIndexedSubscript: anIndex
-   (void) setObject: newValue atIndexedSubscript: anIndex
-   (id) objectForKeyedSubscript: aKey
-   (void) setObject: newValue forKeyedSubscript: aKey

你可以选择按序号访问（数组式索引）还是按关键字访问（字典式键），以及该访问是否可以更新值（可变风格）。只需实现你想支持的方法，剩下的交给编译器为你处理。





## 特性测试

最后需要注意的是，您可以创建依赖特性的代码。只需使用 Clang 的 `__has_feature` 测试来检查当前编译器是否支持字面量。特性测试包括数组字面量（`objc_array_literals`）、字典字面量（`objc_dictionary_literals`）、对象下标（`objc_subscripting`）、数值字面量（`objc_bool`）以及装箱表达式（`objc_boxed_expressions`）：

```
#if __has_feature(objc_array_literals)
// ...
#else
// ...
#endif
```

# 索引

## A

- 加速度
  - 监控，566-568
  - 移动屏幕上的对象，571-575
- 加速度计，计算，方向，569-570
- 基于加速度计的滚动视图，575-578
- 无障碍性，591-592
- 广播，更新，599
- 动态字体，601-604
- 启用，593-594
- 提示，596
- IB，592
- 标签，595-596
- 语音合成，600-601
- 测试
  - 在 iOS 上，599-601
  - 使用模拟器，597-598
- 特征，594-595
- 无障碍检查器，597-598
- accessibilityFrame，592
- accessibilityHint，592
- accessibilityLabel，592
- accessibilityLabel 属性，595
- accessibilityPath，592
- accessibilityTraits，592
- accessibilityValue，592
- 访问
  - 基本设备信息，555-556
  - 传感器数据，566
  - 系统剪贴板，451-452
- 附属视图，363-364
- accessoryType 属性，363
- 积累用于复合绘制的用户跟踪，27-29
- 操作行，添加到表格，390-394
- 操作表，112
  - 显示，文本，114-115
  - 值，113
- 动作，连接，到按钮，55
- 激活，刷新控件，388
- 活动
  - 活动视图控制器，469-470
  - 排除，470
- 活动项源，462
- 活动视图控制器，460-461
  - 活动项源，462
  - 添加服务，464-465
  - 代码，463-464
  - 排除活动，470
  - 项提供程序，462
  - 项源回调，462-463
  - 项和活动，469-470
  - 呈现，461
- activityImage，465
- activityTitle，465
- activityType，465
- activityViewController，465
- 适配，将表格编辑应用到 Core Data，510-514
- 添加
  - 操作行，到表格，390-394
  - 动画元素，到按钮，59
  - 单元到表格，369
  - 子视图控制器，304
  - 自定义按钮到键盘，229-230
  - 自定义输入视图到非文本视图，243
  - 自定义选择特征，到表视图单元，361-362
  - 数据，Core Data，495-496
  - 设备功能限制，556-557
  - 显示链接，583
  - 编辑到 Core Data 表视图，508，510-514
    - 撤销/重做支持，508-509
    - 撤销事务，509-510
  - 效率到滑块，64
  - 额外状态到按钮，59-60
  - 手势到布局，集合视图，431-433
  - 处理程序方法，基于 URL 的服务，488
  - 输入点击，243
  - 键盘输入到非文本视图，241-243
  - 菜单，到视图，45-47
  - 运动效果，85
  - 页码指示器控件，92
  - 平移手势识别器，7-9
  - 持久性到文本视图，246-248
  - 照片到模拟器，319
  - 下拉刷新到表格，387-390
  - 服务，活动视图控制器，464-465
  - 简单直接操作界面，5-7
  - 滑块，62-67
  - 子视图，141
  - 撤销支持
    - 表格编辑，367
    - 到文本视图，246-248
- 调整
  - 大小，框架，151-152
  - 视图，围绕键盘，230-234
- advertisingIdentifier，588
- 警报指示器，128-129
  - 应用程序徽章，129
- 警报声音，131
- 警报视图，可变参数，110-111
- 警报，101
  - 音频警报，129，131
    - 延迟，131
    - 释放系统声音，132
  - 系统声音，129-130
  - 振动，130-131
  - 块，105-107
    - 创建基于块的警报，108-110
    - 自定义模态警报视图，119-120
    - 磨砂玻璃效果，120-124
  - 委托，103-104
  - 显示，104-105
    - 警报类型，104-105
    - 选项列表，112-114
  - 本地通知，126-127
    - 最佳实践，127-128
    - 模态进度覆盖层，117-119
    - 弹出框，124-126
    - 构建简单警报，101-102
    - 可点击覆盖层，119
    - 可变参数，110-111
- 警报，系统框架的音频警报模块，130
- alertViewStyle 属性，104
- 使用约束对齐视图和灵活调整大小，198
- 对齐矩形，185-186
  - 声明，186
- allowsEditing 属性，336
- Alpha 属性，167-168
- 动画元素，添加到按钮，59
- 动画
  - 按钮响应，60-62
  - 约束，203
- 动画
  - 创建和删除动画，集合视图，426
  - 图像视图动画，176
  - 关键帧动画，174-175
  - UIView 动画，165-166
  - 使用块构建，166-167
- 动画块，添加到控件 (UIView)，60-61
- 注解，文档交互控制器，476
- Apple，检查网络状态，521
- 应用程序活动，代码，466-469
- 数组字面量，608
- ASIdentifierManager，588
- 宽高比，210-211
- 资产库模块，图像选取器控制器，319-320
- 分配
  - 数据源，表格，354
  - 委托，356
- 姿态，设备，578-579
- 带属性文本，启用，249
- 属性
  - 约束，180-181
  - 控制，249
  - 控件和，69-70
  - Core Data，493
- 音频警报，129，131
  - 延迟，131
  - 释放系统声音，132
  - 系统框架的模块，130
  - 系统声音，129-130
  - 振动，130-131
- 音频服务，131
  - 播放声音、警报和振动，132-133
- Audio Toolbox 框架，130
- 自动布局，179
  - 对齐矩形，185-186
  - 约束处理，198-199
  - 约束，183
- 自动布局系统，151
- autocapitalizationType，225
- autocorrectionType，225
- autoresizesSubviews 属性，151
- 自动调整大小约束，禁用，204-205
- autoresizingMask 属性，152
- AV Foundation
  - Core Media 和，337-338
  - 视频，修剪，338-339

## B

- 后退按钮，导航项类，271
- 后台传输，543-544
  - 测试，544-545
  - Web 服务，546
    - 将 XML 转换为树，549-551
    - JSON 序列化，546-548
- 应用程序徽章，129
- 栏按钮，导航控制器，269
- 创建基本约束声明，187
- 电池状态，监控，560-562
- beginTrackingWithTouch:withEvent:，73
- 使用 Catmull-Rom 样条创建平滑的贝塞尔路径，23-25
- 测试位图 alpha 级别，触摸测试，18-19
- 位图，测试对比，17-19
- 块
  - 警报，105-107
  - 创建基于块的警报，108-110
  - 构建动画，166-167
  - 保留循环，107-108
- 基于块的警报，108-110
- 书籍属性，分页视图控制器，294-295
- 边框样式，227
- bottomLayoutGuide，270
- 回弹，视图，172-174
- 边界，152
- 有界表达式，606
  - 枚举，607
- 广播更新，无障碍性，599
- 内置类型检测器，257
- 按钮响应，动画，60-62
- 按钮，53-54
  - 添加，到键盘，229-230
  - 动画按钮响应，60-62
  - 构建，56-60
    - 添加动画元素，59
    - 添加额外状态到按钮，59-60
    - 开/关切换按钮，57-58
    - 多行按钮文本，59
  - 连接到动作，55
  - Interface Builder，55

## C

- 计算
  - 方向，来自加速度计，569-570
  - 相对角度，570-571
- 回调，视图，142
- 相机，UIImagePickerController 类，328
- 取消按钮，114
- cancelTrackingWithEvent:，73
- canPerformWithActivityItems，465
- 插入符号，106
- Catmull-Rom，22-23
  - 使用 Catmull-Rom 样条创建平滑的贝塞尔路径，23-25
- 单元类，注册，355
- 单元，354
  - 添加到表格，369
  - 创建选中的表单元，362-364
  - 自定义单元，集合视图，416-417
  - 出队，355-356
  - 为搜索显示控制器注册，383
  - 重新排序，369
  - 在部分中返回，376-377
  - 滑动，369
  - 表视图单元，360
    - 添加自定义选择特征，361-362
    - 选择样式，361
  - 表格，354
- 将视图居中，约束，209-210
- 中心，框架，153
- CFBundleURLTypes，487





- CGAffineTransform，159
- CGPoint，148
- CGRect，147
- CGRectApplyAffineTransform，148
- CGRectDivide()，148
- CGRectEqualToRect，148
- CGRectFromString(NSString)，147
- CGRectGetMidX，147
- CGRectInset(aRect, xInset, yInset)，147
- CGRectIntersectsRect，148
- CGRectOffset，147
- CGRects，148
- frame，153
- CGRectZero，148
- CGSize，148
- 带勾选标记的表格单元格，创建，362-364

### 检查
- 可用磁盘空间，588
- 网络状态，521-524

- 尖角箭头，364
- 子视图控制器，添加/移除，304

### 圆形布局，集合视图，425-426
- 创建和删除动画，426
- 驱动，426-427

### 圆形
- 检测，29-34
- 在其中布局视图，428-431

- 圆形命中测试，17
- Clang 规范，数字字面量，606
- 类，手势识别器子类，35-36
- 清除按钮，227
- clipsToBounds 标志，152

### 代码
- 附件视图和存储状态，363-364
- 累积用户描摹以生成合成绘图，27-29
- 活动视图控制器，463-464
- 将表格编辑适配到 Core Data，510-514
- 向表格添加操作抽屉，392-394
- 向键盘添加自定义按钮，229-230
- 向集合视图布局添加手势，432-433
- 向非文本视图添加键盘输入，241-243
- 向交互式视图添加菜单，46-47
- 添加动态效果，85
- 向控件添加 UIViewAnimation 块，60-61
- 向文本视图添加撤销支持和持久化，246-248
- 为分屏视图替代方案添加通用支持，284-285
- 使用 Core Animation 制作过渡动画，172
- 为视图的 alpha 属性制作透明度变化动画，167-168
- 应用活动，466-469
- 自动将文本复制到剪贴板，454
- 后台传输，545
- 使用流布局的基本集合视图控制器，412-416
- 基本导航下钻，272-273
- 基本弹出框，125-126
- 基本尺寸约束，207-208
- 弹跳视图，172-174
- 构建基本表格，358-360
- 构建自定义颜色控件，74-76
- 构建离散值星级滑块，76-79
- 构建可拖动的带状控件，86-88
- 在表格中构建下拉刷新，390
- 使用 Core Data 构建分区表格，503-505
- 构建触摸轮控件，80-82
- 构建可在开启和关闭之间切换的 UIButton，57-58
- 为分屏视图控制器构建详情视图和主视图，280-283
- 构建动态滑块手柄，64-67
- 使用约束居中视图，209-210
- 在动画块中组合多个视图更改，168-169
- 比较约束，202-203
- 受限移动，15
- 约束宏，219-221
- Core Data 集合视图，516-519
- 为非文本视图创建自定义输入控制器，244-245
- 创建自定义输入视图，238-240
- 创建自定义视图控制器 segue，311-314
- 创建专用键盘间隔视图，233-234
- 创建可拖动视图，6-7
- 创建手势识别器子类，35-36
- 创建锁定控件，89-91
- 创建页视图控制器包装器，298-303
- 创建响应第二次点击的分段控件子类，70
- 创建标签栏视图控制器，287-290
- 创建触摸反馈覆盖视图，43-45
- 创建视图控制器容器，306-308
- 创建宽高比约束，210-211
- 创建基于块的警告框，108-110
- 使用 Catmull-Rom 样条创建平滑贝塞尔路径，23-25
- 创建重复圆柱体的错觉，398-400
- 在代码中创建工具栏，97-98
- 自定义警告框，121-124
- 自定义集合视图单元格菜单，441-442
- 自定义集合视图单元格，417
- 自定义目标内容偏移，424-425
- 描述约束，216-218
- 检测圆形，31-33
- 使用谓词和正则表达式检测文本模式，258-259
- 待办事项列表视图层次结构，137
- 文档交互控制器，477-480
- 带反馈的下载，535-542
- 将项目拖出滚动视图，38-40
- 编辑表格，370-373
- 增强型文本编辑器，251-252
- 扩展设备信息收集，563-564
- 提取视图层次结构树，138
- 网格布局自定义，434-439
- 处理加速事件，567-568
- 处理传入文档，483-486
- 水平滚动集合视图，419-421
- 图像库查看器，94-95
- 交互式布局效果，423-424
- JSON 数据，547-548
- 关键帧动画，175
- 在圆形中布局视图，428-431
- 监控连接变化，525-526
- 监控接近感应和电池，561-562
- 命名视图，145
- 使用音频服务播放声音、警告和振动，132-133
- 发布社交更新，348-349
- 呈现并关闭模态控制器，276-278
- 呈现并隐藏自定义警告覆盖层，118-119
- 以编程方式更新辅助功能信息，592
- 提供圆形命中测试，17
- 提供 URL scheme 支持，488-489
- 下拉控件，测试触摸，85-88
- 快速查看，472-473
- 并行识别手势，10-12
- 录制视频，332-333
- 恢复文件系统大小和文件系统可用大小，588
- 检索变换值，160-164
- 安排本地通知，127-128
- 搜索拼写错误，260-261
- 选择图像，323-326
- 通过电子邮件发送图像，343-344
- 发送文本，345-346
- 简单下载，530-533
- 根据加速度计反馈滑动屏幕上的对象，573-575
- 拍摄照片，329-330
- 拼写检查器协议，261
- 将标签状态存储到用户默认设置，291-293
- 子视图实用函数，140-141
- 支持带分区的表格，379-380
- 测试一致性，450-451
- 测试网络连接，523-524
- 根据位图 alpha 级别测试触摸，18-19
- 倾斜滚动器，576-578
- 在 UIView 中进行基于触摸的绘制，21-22
- 使用 AV Foundation 修剪视频，338-339
- UIViewFrame 几何类别，154-157
- 更新视图约束，213-214
- 使用队列文件监视器，458-460
- 使用平移手势识别器拖动视图，8-9
- 使用可变参数方法创建 UIAlertView，111
- 使用设备运动更新将图像固定在空间中，578-579
- 使用带谓词的获取请求，505-508
- 使用搜索功能，386-387
- 使用完成键关闭文本字段键盘，227-228
- 使用视频编辑控制器，340-341
- 使用 UIView 动画的过渡，170
- 使用 UIImageView 动画，176
- 在 iOS 7 中使用文本转语音，601-602
- 视频播放，335-336
- VideoKit，584-587
- XMLParser 辅助类，552-553

### 集合视图，403，405-406
- 向布局添加手势，431-433
- 圆形布局，425-426
- 创建和删除动画，426
- 驱动，426-427
- 控制器，406
- Core Data，514-519
- 自定义单元格，416-417
- 数据源，407
- 委托，407
- 流布局，407，412-416
- 页眉和页脚尺寸，410
- 内嵌边距，410
- 项目尺寸和行间距，408
- 滚动方向，407
- 网格布局，创建，433-439
- 交互式布局效果，422-424
- 项目菜单，440-442
- 滚动吸附，424-425
- 滚动水平列表，418-421
- 与表格的比较，403-405
- 视图，406-407

- colorWithPatternImage: 方法，165
- 常用键，559
- 常用类型，存储，在剪贴板上，452-453
- 比较约束，201-203
- 合成绘图，累积用户描摹，27-29
- 合成视图控制器，347-349
- 抗压缩性，185
- 配置，URL Loading System，527
- 一致性，测试，450-451
- 一致性列表，检索，449-451
- 一致性树，UTI（统一类型标识符），446
- 连接按钮，到操作，55
- 连接，格式字符串，191-193

### 连接变化
- 监控，525-526
- 扫描，524-526

- 受限移动，代码，15

### 约束
- 移动，14-15
- 尺寸，约束，206

- constrainPosition:，206
- 约束乘数，210

### 约束，179-180
- 对齐视图和灵活调整尺寸，198
- 动画，203
- 宽高比，210-211
- 属性，180-181
- Auto Layout，183
- 居中视图，209-210
- 比较，201-203
- 约束尺寸，206
- 创建，186
- 基本约束声明，187
- 固定尺寸约束视图，204
- 变量绑定，188-189
- 可视化格式约束，187-188
- 调试，214-215
- 描述，215-218
- 禁用自动调整大小约束，204-205
- 固定尺寸约束视图，206-208
- 格式字符串，189，196-197
- 连接，191-193
- 方向，189-191
- frame，184
- 对齐矩形，185-186
- 固有内容尺寸，184-185
- 法则，182-184
- 宏，218-221
- 管理，199-201




- 数学，181
- 方向变化，212-214
- 谓词，194-195
- 度量，195-196
- 优先级，196
- 视图间谓词，196
- 优先级，182
- 处理，198-199
- 从视图边界内开始，205
- 更新，213-214
- 联系人添加按钮，54
- 容器字面量，607-608
- 容器，自定义容器，303
- 添加/移除子视图控制器，304
- 内容贴合，185
- contentMode 属性，152
- contentViewController 属性，266
- 上下文，创建（Core Data），494-495
- continueTrackingWithTouch:withEvent:，73
- 控件事件，UIControl 类，51-53
- 控制器
- 活动视图控制器。参见活动视图控制器
- 集合视图，406
- 组合视图控制器，347-349
- 文档交互控制器。参见文档交互控制器
- 图像选择器控制器
- 向模拟器添加照片，319
- 资源库模块，319-320
- 委托回调，321-322
- 图像来源，317-318
- iPhone/iPad，318
- 呈现选择器，320-321
- 媒体播放器，333-336
- 消息 UI 框架，341-344
- 导航控制器。参见导航控制器
- Quick Look 预览控制器。参见 Quick Look 预览控制器
- 社交框架，347-349
- 视频编辑器控制器，340-341
- 控制属性，249
- 控件
- 属性与，69-70
- 构建，自定义颜色控件，74-76
- 按钮。参见按钮
- 创建，UIControl 类，73
- 自定义锁定控件，构建，88-92
- 可拖动功能区控件，构建，86-88
- 图像选择器控制器，选择图像，323-326
- 锁定控件，创建，89-91
- 运动效果，添加，85
- 页码指示控件，添加，92
- 下拉控件
- 创建，83
- 可发现性，84-85
- 滑块，添加，62-67
- 星形滑块，构建，76-79
- 步进器，70-72
- 开关，70-72
- 触摸轮，构建，79-82
- 可双击的分段控件，创建，67-70
- UIControl 类，49-50
- 控件事件，51-53
- 目标-操作，49-50
- 将 XML 转换为树，549-551
- 坐标系，视图几何，149-150
- 将文本复制到剪贴板，454
- Core Animation 过渡，170-172
- Core Data，491
- 添加数据，495-496
- 将编辑添加到表格视图，508、510-514
- 撤销/重做支持，508-509
- 撤销事务，509-510
- 集合视图，514-519
- 上下文，创建，494-495
- 实体，492
- 属性和关系，493
- 构建模型文件，492-493
- 构建对象类，494
- 检查，数据文件，497-498
- 模型文件，构建，492-493
- 模型，492
- 查询数据库，498
- 获取请求，499
- 移除，对象，500-501
- 搜索表，505-508
- 表格数据源，501
- 索引路径访问，501
- 索引标题，502
- 分区组，502
- 分区键路径，502
- 表格就绪状态，502-503
- Core Data 请求数据库，执行获取请求，499-500
- Core Graphics，62-64
- Core Media，AV Foundation，337-338
- Core Motion，565
- 监控加速度计，566
- 测试，传感器，565-566
- 统计分区和行，375-376
- 创建动画，圆形布局（集合视图），426
- 卷曲效果，模态呈现，274
- 当前上下文样式，275
- 自定义附件视图，关闭文本视图，228-230
- 自定义警告覆盖层，118-119
- 自定义按钮，添加到键盘，229-230
- 自定义单元格，集合视图，416-417
- 自定义颜色控件，构建，74-76
- 自定义容器，303
- 添加/移除子视图控制器，304
- 自定义文档类型，创建，481-482
- 自定义手势识别器，创建，34-36
- 自定义分组表格，395
- 自定义输入视图，创建，235-240
- 自定义输入视图到非文本视图，添加到非文本视图，243
- 自定义锁定控件，构建，88-92
- 自定义模态警告视图，119-120
- 磨砂玻璃效果，120-124
- 自定义模态信息视图，275-278
- 自定义呈现样式，275
- 自定义选择特征，添加到表格视图单元格，361-362
- 自定义视图控制器跳转，创建，311-314
- 自定义
- 网格，集合视图，434-439
- 页眉和页脚，分区，377-378
- 滑块，62-64
- 目标内容偏移，集合视图，424-425
- 数据
- 添加（Core Data），495-496
- 从系统剪贴板检索，453
- 存储在剪贴板上，452
- 数据检测器，257
- 内置类型检测器，257
- 数据文件，检查（Core Data），497-498
- 数据源方法
- 多轮表格，397
- 表格，357-358
- 数据源
- 分配给表格，354
- 集合视图，407
- 表格，352
- 数据库（Core Data），查询，498
- 获取请求，499-500
- dataSource 属性，354
- 日期选择器，创建，400
- 调试约束，214-215
- 声明
- 对齐矩形，186
- 文档支持，480-481
- 创建自定义文档类型，481-482
- 方案，基于 URL 的服务，487
- 延迟，音频警报，131
- 委托回调，图像选择器控制器，321-322
- 委托方法
- 多轮表格，397
- 搜索表格，385
- 委托，352
- 警告，103-104
- 分配，356
- 集合视图，407
- 分区，379
- 表格视图，352-353
- 删除请求，表格编辑，369
- 删除动画，圆形布局（集合视图），426
- 出队单元格，355-356
- 描述约束，215-218
- 取消选择按钮，356
- 详情披露按钮，53
- 详情视图，分屏视图控制器，280-283
- DetailViewController 类，280
- 检测
- 圆形，29-34
- UITextView 中的拼写错误，260-261
- Retina 支持，562-563
- 屏幕，582
- 摇动，使用运动事件，579-581
- 文本模式，255
- 内置类型检测器，257
- 数据检测器，257
- 枚举正则表达式，256-257
- 表达式，255-256
- 谓词和正则表达式，258-259
- 设备能力限制，添加，556-557
- 设备信息
- 访问，555-556
- 恢复，563-564
- 设备
- 基于加速度计的滚动视图，575-578
- 姿态，578-579
- 电池状态，560-562
- 计算相对角度，570-571
- 检查可用磁盘空间，588
- 常用键，559
- 检测
- Retina 支持，562-563
- 屏幕，582
- 外接屏幕，581
- 添加显示链接，583
- 过扫描补偿，583
- 检索屏幕分辨率，582
- 视频输出，583
- VIDEOKit，584-587
- 移动屏幕上的对象，使用加速度，571-575
- 方向，568-569
- 接近传感器，559-560
- 所需设备能力，557-558
- 跟踪，用户，587-588
- 用户权限，558
- 变音符号，381
- didAddSubview:，142
- didMoveToSuperview:，142
- didMoveToWindow:，142
- 直接操作
- 添加界面，5-7
- 多个手势识别器，同时使用，9-13
- 平移手势识别器，添加，7-9，触摸，1-2
- 在屏幕上绘制，20-22
- 手势识别器，4-5
- 多点触控，4、26-29
- 阶段，2-3
- 响应者方法，3-4
- 测试，15-17
- 视图，4
- 禁用自动调整大小约束，204-205
- 披露附件，表格视图，364-366
- 可发现性，下拉控件，84-85
- 磁盘空间，检查可用磁盘空间，588
- 关闭
- 带自定义附件视图的文本视图，228-230
- UITextField 键盘，224-225
- 文本特征属性，225-228
- 派发事件，UIControl 类，73-74
- 显示链接，添加，583
- 显示特征，164-165
- 显示
- 警告，104-105
- 图像，图像选择器控制器，328
- 移除控件，表格编辑，368
- 文本，在操作表中，114-115
- 处置系统声音，132
- 文档交互控制器，473-474
- 检查，打开菜单，476-477
- 代码，477-480
- 创建实例，475
- 属性，475-476
- 提供 Quick Look 支持，476
- 文档支持
- 声明，480-481
- 创建自定义文档类型，481-482
- 实现，483
- 文档类型，创建，481-482
- 文档
- 文档交互控制器。参见文档交互控制器
- 处理传入，483-486
- Quick Look 预览控制器。参见 Quick Look 预览控制器
- 扫描，456-457
- 文档文件夹，监控，454-455
- 文件共享，455
- 扫描新文档，456-457
- 用户控制，455-456
- Xcode，456
- 双击手势，440
- doubleSided 属性，294




- 下载
  - 带反馈，533-542
  - 运行，543
  - 简单下载，528-533

- 可拖动功能区控件，构建，86-88
- 可拖动视图，创建，6-7
- 拖动，从滚动视图，37-40

- DragView，6
- 绘制触摸，屏幕上，20-22

- 绘图
  - 复合绘图，累积用户轨迹，27-29
  - 平滑，22-25

- 动态滑块，构建，64-67
- 动态字体，602-604
- 动力学，120

## E

- 通过邮件发送图片，Message UI 框架，341-344

- 边到边布局，导航控制器，269-271

- 编辑视频，336-341
- 效率，添加到滑块，64

- enablesReturnKeyAutomatically，226

- endTrackingWithTouch:withEvent:，73

- 实体，Core Data，492
  - 属性和关系，493
  - 构建模型文件，492-493
  - 构建对象类，494

- 实体编辑器，493

- 枚举正则表达式，256-257

- 枚举，607

- establishMotionManager，572

- 事件，分发（UIControl 类），73-74

- 检查，数据文件（Core Data），497-498

- 异常，608

- 排除活动，470
- 独占触摸，视图，4

- 表达式
  - 检测文本模式，255-256
  - 枚举，256-257
  - 正则表达式，相关资源，258

- 扩展名，UTI（统一类型标识符），447-448

- 外接屏幕，581
  - 添加显示链接，583
  - 检测，582
  - 过扫描补偿，583
  - 检索，屏幕分辨率，582
  - 视频输出，583
  - VideoKit，584-587

- 提取视图层次树，138

## F

- 淡出，模态呈现，274
- 淡入淡出，视图，167-168

- 特性测试，609

- 反馈
  - 下载，533-542
  - 第二标签页反馈，68

- 获取请求
  - Core Data，499
  - 执行，Core Data，499-500
  - 谓词，505-508

- 文件共享
  - Documents 文件夹，455
  - Xcode，456

- 过滤，文本输入，252-255

- 通过标签查找视图，143

- 固定大小约束视图，206-208
  - 创建，204

- 灵活调整大小，与约束对齐，198

- 翻转，视图，169-170
- 翻转，模态呈现，274

- 流布局，集合视图，407，412-416
  - 页眉和页脚大小调整，410
  - 内嵌边距，410
  - 项目大小和行间距，408
  - 滚动方向，407

- 页脚大小调整，流布局（集合视图），410
- 页脚，在分区中自定义，377-378
- 表单样式，275

- 格式字符串，189，196-198
  - 连接，191-193
  - 方向，189-191

- 转发触摸事件，41-43

- 框架
  - 约束，184
  - 对齐矩形，185-186
  - 固有内容大小，184-185
  - 视图几何，147
  - 视图，150-151
    - 中心，153
    - CGRect，153
    - 框架视图，调整大小，151-152

- 磨砂玻璃效果，120-124
- 全屏呈现，274

## G

- 几何，视图，146，154-157
  - 坐标系，149-150
  - 框架，147
  - 点和大小，148
  - 矩形实用函数，147-148
  - 变换，149

- 手势识别器子类，创建，35-36

- 手势识别器，4-5
  - 创建自定义，34-36
  - 同时使用多个手势识别器，9-13

- 手势
  - 添加到布局，集合视图，431-433
  - 双击手势，440
  - 并行识别，10-12
  - 解决冲突，13
  - VoiceOver，600-601

- GitHub，xx
- 灰色展开指示器，366
- 网格布局，集合视图，433-439
- 网格，自定义（集合视图），434-439
- 分组偏好设置表格，创建，395-396
- 图形用户界面，导航控制器，266

## H

- handlePan: 方法，8
- 处理方法，添加到基于 URL 的服务，488
- Hartstein, Greg，428
- 页眉大小调整，流布局（集合视图），410
- 页眉标题，分区，377
- 页眉，在分区中自定义，377-378

- 层次结构
  - 视图层次树，恢复，137-139
  - 视图，135-137

- HIG（人机界面指南），53
- 提示，辅助功能，596
- Hollemans, Matthijs，84
- 水平列表，滚动（集合视图），418-421

- Hosgrove, Alex，37
- 人机界面指南（HIG），53

- IB（Interface Builder）
  - 辅助功能，592
  - 场景转换，314

- IB 身份检查器，辅助功能，592
- 图标，文档交互控制器，475
- identifierForVendor 属性，588
- 图片库查看器，93-95

- 图片选择器控制器，317
  - 向模拟器添加照片，319
  - 资源库模块，319-320
  - 委托回调，321-322
  - 显示图片，328
  - 图片来源，317-318
  - iPhone/iPad，318
  - 呈现选择器，320-321
  - 录制视频，331-333
  - 保存图片，329
  - 选择图片，323-326
  - 拍摄照片，326-330
  - 视频
    - 编辑，336-339
    - 选择和编辑，339-341
    - 录制，332-333
    - 保存，332

- 图片来源，图片选择器控制器，317-318
- 图片视图动画，176
- imageViewData，514

- 图片
  - 显示，图片选择器控制器，328
  - 保存，图片选择器控制器，329
  - 选择，图片选择器控制器，323-326

- 实现
  - 文档支持，483
  - 页面视图控制器，295-296
  - Quick Look 预览控制器，471-472
  - 表格，356
    - 数据源方法，357-358
    - 响应用户触摸，358
  - TOUCHKit 覆盖视图，43
  - 撤销，表格编辑，367

- 收件箱（iTunes），456
- 传入文档，处理，483-486
- 索引路径访问，Core Data（表格数据源），501
- 索引标题，Core Data（表格数据源），502

- 索引
  - 呈现索引，页面视图控制器，297-298
  - 搜索感知索引，385-386

- 指示器
  - 警告指示器，128-129
  - 应用程序徽标，129
  - 显示进度，115

- Info Dark 按钮，53
- Info Light 按钮，53
- 继承，UTI（统一类型标识符），446
- 输入点击，添加，243
- InputView 属性，235
- insertSubview:aboveSubview:，141
- insertSubview:atIndex:，141
- insertSubview:belowSubview:，141
- 内嵌边距，流布局，集合视图，410
- 实例，为文档交互控制器创建，475
- 交互特征，164-165
- 交互式布局效果，集合视图，422-424

- 拦截触摸事件，41-43

- Interface Builder，355
  - 按钮，55
  - 命名视图，144-145

- 界面，添加简单直接操作界面，5-7
- 应用程序国际化，约束属性，180
- 固有内容大小，框架，约束，184-185
- iOS 表格，351-352
- 测试辅助功能，599-601
- iPad，图片选择器控制器，318
- iPhone，图片选择器控制器，318
- iPhone 风格导航控制器，267
- 项目菜单，集合视图，440-442
- 项目提供者，活动视图控制器，462
- 项目大小，流布局，集合视图，408
- 项目源回调，活动视图控制器，462-463
- 项目，活动视图控制器，469-470

- kSCNetworkReachabilityFlagsIsDirect，522
- kSCNetworkReachabilityFlagsIsWWAN，522
- kUTTypeConformsToKey，449
- kUTTypeDescriptionKey，449
- kUTTypeIdentifierKey，449
- kUTTypeTagSpecificationKey，449

## L

- 标签，辅助功能，595-596
- 约束定律，182-184
- 以圆形布局视图，428-431
- 行间距，流布局（集合视图），408
- 列表项，465
- 选项列表，警告，112-114

- 字面量，605
  - 数组字面量，608
  - 装箱表达式，606
  - 枚举，607
  - 容器字面量，607-608
  - 特性测试，609
  - 数字字面量，605-606
  - 下标，608

- 本地通知，126-127
  - 最佳实践，127-128
  - 调度，127-128

- 锁定控件，创建，89-91
- 长按，5

## J-K

- JSON 序列化，546-548
- 关键帧动画，视图，174-175
- 键盘关闭，防止，225
- keyboardAppearance，226

- 键盘
  - 添加自定义按钮，229-230
  - 向非文本视图添加输入，241-243
  - 调整视图，230-234
  - 创建专用键盘间隔，233-234

- keyboardType，226
- kqueue 文件监视器，458-460
- kSCNetworkReachabilityFlagsConnectionOnTraffic，522

## M

- 宏
  - 约束，218-221
  - 导航项类，272

- 管理，约束，199-201
- 主视图控制器，280
- 主视图，分屏视图控制器，280-283

- 数学，约束，181
- Media Player，播放视频，333-336

- 菜单支持，项目菜单，440

- 菜单，112
  - 添加到视图，45-47
  - 滚动，114
  - showFromBarButtonItem:animated:，112
  - showFromRect:inView:animated:，112
  - showFromTabBar，112
  - showFromToolBar，112
  - showInView，112

- 消息内容，创建，342-343
- Message UI 框架，通过邮件发送图片，341-344

- 度量，谓词，195-196
- 度量字典，188

- MFMessageComposeViewControllerDelegate 协议，344

- MIME 辅助工具，UTI（统一类型标识符），448

- MIME 类型
  - 消息内容，342-343
  - UTI（统一类型标识符），447-448

- minWidth，196
- 不匹配，分区，378-379
- UITextView 中的拼写错误，检测，260-261

- 模态控制器，代码，276-278

- 模态呈现
  - 自定义模态信息视图，275-278
  - 导航控制器，273-275

- 模态进度覆盖层，117-119
- modalPresentationStyle 属性，274-275
- 模型，556
- 模型文件，构建（Core Data），492-493

- 模型-视图-控制器（MVC），352
- 模型，Core Data，492

- 系统框架模块，音频警告，130

- 监控
  - 加速度，566-568
  - 电池状态，560-562
  - 连接性变化，525-526
  - Documents 文件夹，454-455
    - 文件共享，455
    - 扫描新文档，456-457
    - 用户控制，455-456
    - Xcode，456

- 运动效果，添加，85
- 运动事件，检测摇动，579-581

- 移动，约束，14-15

- 移动
  - 屏幕对象随加速度移动，571-575
  - 将 UTI（统一类型标识符）转换为扩展名或 MIME 类型，447-448

- 多点触控，4，26-29
- 多行按钮文本，59
- 多个手势识别器，同时使用，9-13

- 多轮表格，396-397
  - 数据源和委托方法，397
  - 选择器视图，397-398
  - UIPickerView，397

- MVC（模型-视图-控制器），352，491
- myView.alpha 属性，164

## N

- 名称，556
  - 文档交互控制器，475

- 命名视图
  - 在 Interface Builder 中，144-145
  - 通过对象关联，143-144




- 导航应用，创建，283-285
- 导航控制器，264-265
  - 栏按钮，269
  - 自定义容器，303
  - 添加/移除子视图控制器，304
  - 边缘到边缘布局，269-271
  - 模态呈现，273-275
  - 自定义模态信息视图，275-278
  - 导航下钻，272-273
  - 导航项类，271
  - 宏，272
  - 标题和返回按钮，271
- 页面视图控制器，265，293，296-297
  - 书籍属性，294-295
  - 实现，295-296
  - 呈现索引，297-298
- 弹出控制器，266
- 跳转，309-314
- 分屏视图控制器，265
  - 创建，278-283
- 分屏视图，266-267
- 堆栈，268
- 标签栏控制器，286-290
- 标签状态，290-293
- 通用分屏视图/导航应用，创建，283-285
- 视图控制器
  - 压入和弹出，268-269
  - 之间转换，304-308
  - 导航项类，271
  - 宏，272
  - 标题和返回按钮，271
- navigationOrientation 属性，295
- 网络连接，测试，523-524
- 网络状态，检查，521-524
- 网络超时，527
- networkAvailable 方法，522
- 非文本视图，添加自定义输入视图，243
- 通知，本地通知，126-127
  - 最佳实践，127-128
- NSAttributedString，469
- NSDataDetector 类，257
- NSDictionary，469
- NSDictionaryOfVariableBindings() 宏，189
- NSEntityDescription，495
- NSFontAttributeName，70
- NSForegroundColorAttributeName，70
- NSJSONSerialization，546
- NSNotFound，262
- NSNumber，605-606
- NSOperationQueue，522
- NSProgress，534
- NSRegularExpression 类，256
- NSShadowAttributeName，70
- NSSQLiteStoreType，495
- NSString，469
- NSStringFromCGRect，147
- NSUnderlineStyleAttributeName，70
- NSURL，469
- NSURLSession，528
- NSURLSessionConfiguration 对象，527
- NSURLSessionDownloadTask，543
- NSURLSessionTask，527
- 数字字面量，605-606
- numberOfSectionsInTableView，357，375，395

## O
- 对象关联，命名视图，143-144
- 对象类，构建（Core Data），494
- 对象，移除（Core Data），500-501
- 屏幕对象，使用加速移动，571-575
- “打开方式”选项，476-477
- 打开菜单，检查，在文档交互控制器中，476-477
- 开源 llama 设置项目，396

### orientation
- 计算，来自加速度计，569-570
- 设备，568-569

- 格式字符串，189-191
- 方向变化，约束，212-214

### overlays
- 模态进度覆盖层，117-119
- 可点击覆盖层，119

- 过扫描补偿，583

## P
- 页面指示器控件，添加，92
- 页面表单样式，274
- 页面视图控制器，265，293，296-297
  - 书籍属性，294-295
  - 实现，295-296
  - 呈现索引，297-298
  - 包装器，创建，298-303
- 平移手势识别器，添加，7-9
- 平移，5
- 解析树，构建，551-553
- 剪贴板。参见系统剪贴板
- 执行获取请求，Core Data，499-500
- 权限，用户权限，558
- 持久化，添加到文本视图，246-248
- 阶段，触摸，2-3

### photos
- 添加到模拟器，319
- 拍摄，图像选择器控制器，326-330

- 选择器视图，多轮表格，397-398
- 选择器，呈现索引（图像选择器控制器），320-321
- 选择视频，339-341
- 图片，电子邮件发送（Message UI 框架），341-344
- 捏合，5
- 占位符，226
- 使用 Media Player 播放视频，333-336
- 点，视图几何，148
- 弹出框控制器，266
- popoverArrowDirection 属性，125
- 弹出框，124-126
- 发布社交更新，347-349
- 驱动圆形布局（集合视图），426-427
- 谓词，194-195
  - 检测数据模式，258-259
  - 获取请求，505-508
  - 指标，195-196
  - 优先级，196
  - 视图到视图谓词，196
- prepareWithActivityItems，465
- 呈现索引，页面视图控制器，297-298

### presenting
- 活动视图控制器，461
- 选择器，图像选择器控制器，320-321

- 防止键盘关闭，225

### priorities
- 约束，182
- 谓词，196
- 处理约束，198-199

- 进度，显示，115
  - UIActivityIndicatorView，116
  - UIProgressView，116

### properties
- accessoryType 属性，363
- 文档交互控制器，475-476
- inputView 属性，235
- scrollDirection 属性，407
- 文本特征属性，225-228
- 变换，检索，158-159

### providing
- Quick Look 支持，文档交互控制器，476
- URL 方案支持，488-489

- 接近传感器，设备，559-560

### pull controls
- 创建，83
- 可发现性，84-85
- 测试，触摸，85-88

- 下拉刷新，添加到表格，387-390
- 压入视图控制器，268-269

## Q
- QLPreviewController，349

### querying
- 数据库（Core Data），498
- 获取请求，499
- 执行获取请求，499-500
- 子视图，139-141

- Quick Look，为文档交互控制器提供支持，476
- Quick Look 预览控制器，470-471
  - 代码，472-473
  - 实现，471-472

## R
- reachabilityChanged，524
- 录制视频，图像选择器控制器，331-333

### recovering
- 设备信息，563-564
- 视图层次树，137-139

- 矩形实用函数，视图几何，147-148
- 刷新控件，激活，388

### registering
- 单元格类，355
- 搜索显示控制器的单元格，383

### regular expressions
- 检测数据模式，258-259
- 资源，258

- 关系，Core Data，493
- 相对角度，计算，570-571
- 移除控件，在表格编辑中显示，368

### removing
- 子视图控制器，304
- 对象，Core Data，500-501
- 子视图，141-142

### reordering
- 单元格，369
- 子视图，141-142

- 重复圆柱体，创建错觉，398-400
- 解决手势冲突，13
- 正则表达式资源，258
- 响应者方法，触摸，3-4
- 响应者，文本编辑器，250
- 响应用户触摸，358
- 限制，添加设备功能限制，556-557
- 保留循环，块，107-108
- Retina 支持，检测，562-563

### retrieving
- 一致性列表，UTI（统一类型标识符），449-451
- 数据，系统剪贴板，453
- 设备姿态，578-579
- 屏幕分辨率，582
- 变换信息，158
- 属性，158-159
- 测试视图相交，159-164

- 返回单元格，分区，376-377
- returnKeyType，226
- 根视图控制器，268
- 旋转，5
- 行，计数，375-376
- 运行下载，543

## S
### saving
- 图像，图像选择器控制器，329
- 视频，图像选择器控制器，332

### scanning
- 扫描连接变化，524-526
- 扫描新文档，456-457

- 调度，本地通知，127-128

### schemes
- 声明，基于 URL 的服务，487
- URL 方案支持，提供，488-489

- SCNetworkReachabilityGetFlags，522
- 屏幕分辨率，检索，582

### screens
- 检测，582
- 外部屏幕，581
  - 添加显示链接，583
  - 过扫描补偿，583
  - 检索屏幕分辨率，582
  - 视频输出，583
  - UIKit，584-587

- 滚动方向，流布局（集合视图），407
- 滚动捕捉，集合视图，424-425
- 滚动视图，从中拖动，37-40
- scrollDirection 属性，407

### scrolling
- 水平列表，集合视图，418-421
- 菜单，114

- 搜索感知索引，385-386
- 搜索栏，381

### search display controllers
- 创建，382-383
- 注册单元格，383
- 搜索功能，386-387

- 搜索表格，Core Data，505-508
- 可搜索数据源方法，构建，383-385

### searching
- 表格，381
- 构建可搜索数据源方法，383-385
- 创建搜索显示控制器，382-383
- 委托方法，385
- 为搜索显示控制器注册单元格，383
- 搜索感知索引，385-386
- 搜索文本字符串，262

- 第二次轻点反馈，68
- 分区组，Core Data（表格数据源），502
- 分区索引，创建，378
- 分区键路径，Core Data（表格数据源），502
- 分区表格，使用 Core Data 创建，503-505
- sectionIndexTitlesForTableView，378
- 分区，374
  - 计数，375-376
  - 创建，374-375
  - 分区索引，378
  - 自定义页眉和页脚，377-378
  - 委托，379
  - 页眉标题，377
  - 不匹配，378-379
  - 返回单元格，376-377
  - 支持带分区的表格，代码，379-380
- secureTextEntry，226
- 分段控件子类，第二个标签页，70
- 跳转，309-314
  - IB，314
- 选择图像，图像选择器控制器，323-326
- 选择样式，表格视图单元格，361

### sending
- 文本消息，344-346
- 文本，345-346

- 传感器数据，访问，566

### sensors
- 接近传感器，设备，559-560
- 测试，Core Motion，565-566

- 服务，添加（活动视图控制器），464-465
- setBarButtonItems 方法，367
- 摇动，使用运动事件检测，579-581
- 共享数据，系统剪贴板，451-452
- showFromRect:inView:animated:，112
- showFromTabBar:，112
- showFromToolBar:，112
- 显示进度，115
  - UIActivityIndicatorView，116
  - UIProgressView，116
- showInView:，112
- shutDownMotionManager，572
- 简单警告，构建，101-102
- 简单下载，528-533

### simulators
- 添加照片到，319
- 测试，辅助功能，597-598

### sizes
- 调整框架，151-152
- 约束约束项，206
- 视图几何，148

### sliders
- 添加，62-67
- 构建，64-67
- 自定义，62-64
- 效率，添加，64
- 星形滑块，构建，76-79

- 滑动，模态呈现，274
- 平滑，绘图，22-25
- 拍摄照片，图像选择器控制器，326-330
- Social 框架，347-349
- 社交更新，发布，347-349
- 语音合成，600-601
- 拼写检查器协议，261
- spellCheckingType，225
- spineLocation 属性，294
- 样条化，Catmull-Rom（创建平滑的贝塞尔路径），23-25
- 分屏视图替代方案，添加通用支持，284-285
- 分屏视图控制器，265
  - 创建，278-283
  - 详细信息视图，280-283
  - 主视图，280-283
- 分屏视图，导航控制器，266-267
- 堆栈，导航控制器，268




- 星形滑块，构建，76-79
- 在视图边界内开始，约束，视图边界内，205
- 步进器，70-72
- 存储状态，363-364
- 存储
  - 常见类型，在剪贴板上，452-453
  - 数据，系统剪贴板，452
  - 将标签页状态存储到用户默认设置，291-293
- 故事板视图，XIB，139
- 故事板，314
- 样式，表格样式，353
- 子类化，UIControl 类，72-76
- 订阅，608
- 子视图实用函数，140-141
- 子视图，135
  - 添加，141
  - 查询，139-141
  - 移除，141-142
  - 重新排序，141-142
- subviews 属性，139
- 后缀，用于数字字面量，606
- 交换视图，168-169
- 滑动，5
- 滑动单元格，369
- 开关，70-72
- sysctl()，563
- sysctlbyname()，563
- 系统按钮，54
- System Configuration 框架，522
- 系统剪贴板
  - 访问，451-452
  - 将文本复制到，454
  - 检索数据，453
  - 存储
    - 常见类型，452-453
    - 数据，452
  - 更新，453-454
- 系统声音，129-130
  - 释放，132
- systemName，555
- systemVersion，555

## T

- 标签栏控制器，265，286-290
  - 创建，287-290
  - 标签页状态，290-293
    - 存储到用户默认设置，291-293
- 表格数据源，Core Data，501
  - 索引路径访问，501
  - 索引标题，502
  - 分区组，502
  - 分区键路径，502
  - 表格就绪状态，502-503
- 表格编辑，366-367
  - 添加
    - 单元格，369
    - 撤销支持，367
  - 代码，370-373
  - 删除请求，369
  - 显示移除控件，368
  - 实现撤销，367
  - 重新排序单元格，369
  - 滑动单元格，369
- 表格就绪状态，Core Data（表格数据源），502-503
- 表格样式，353
- 表格视图单元格，360
  - 辅助功能，593
  - 添加自定义选择特征，361-362
  - 选择样式，361
- 表格视图，353-354
  - Core Data，308
  - 委托，352-353
  - iOS 表格，351-352
  - 分区。参见分区
- 表格视图披露附件，364-366
- 表格
  - 添加
    - 操作行，390-394
    - 下拉刷新，387-390
  - 与集合视图的比较，403-405
  - Core Data
    - 表格视图，510-514
    - 撤销/重做支持，508-509
    - 撤销事务，509-510
  - 创建，353
    - 指定数据源，354
    - 指定委托，356
    - 构建基本表格，358-360
    - 单元格，354
    - 出队单元格，355-356
    - 注册单元格类，355
    - 表格样式，353
    - 视图，353-354
  - 创建带勾选标记的表格单元格，362-364
  - 自定义分组表格，395
  - 取消选择按钮，356
  - 分组偏好设置表格，创建，395-396
  - 实现，356
    - 数据源方法，357-358
    - 响应用户触摸，358
  - iOS 表格，351-352
  - 多轮表格，396-397
    - 数据源和委托方法，397
    - 选择器视图，397-398
    - UIPickerView，397
  - 搜索表格，Core Data，505-508
  - 搜索，381
    - 构建可搜索的数据源方法，383-385
    - 创建搜索显示控制器，382-383
    - 委托方法，385
    - 为搜索显示控制器注册单元格，383
    - 搜索感知索引，385-386
  - 分区表格，使用 Core Data 创建，503-505
- 表格视图单元格，360
  - 添加自定义选择特征，361-362
  - 选择样式，361
- UIDatePicker，400
  - 创建，400
- tableView:cellForRowAtIndexPath:，358，395
- tableView:didSelectRowAtIndexPath:，395
- tableView:heightForRowAtIndexPath:，395
- tableView:numberOfRowsInSection:，357，376，395
- tableView:titleForHeaderInSection:，395
- 标记视图，142-143
- 标签，查找视图，143
- 可点击覆盖层，119
- 轻点，5
- target-actions，UIControl 类，49-50
- 任务，URL Loading System，527-528
- 测试
  - 辅助功能
    - 在 iOS 上，599-601
    - 使用模拟器，597-598
  - 后台传输，544-545
  - 针对位图，17-19
  - 一致性，450-451
  - UTIs（统一类型标识符），448-449
  - 网络连接，523-524
  - 传感器，Core Motion，565-566
  - 触摸，15-17
    - 针对位图 alpha 级别，18-19
    - 下拉控件，85-88
  - URL，488
  - 用于视图相交，变换，159-164
- 测试，圆形命中测试，17
- 文本
  - 复制，454
  - 在操作表中显示，114-115
- 文本编辑器
  - 富文本，249
  - 属性，控制，249
  - 构建，246-248
  - 响应者，250
- 文本输入，223
  - 添加
    - 向非文本视图添加自定义输入视图，243
    - 输入点击，243
  - 构建文本编辑器，246-252
  - 创建，自定义输入视图，235-240
  - 检测
    - UITextView 中的拼写错误，260-261
    - 文本模式，255
  - 关闭 UITextField 键盘，224-225
  - 过滤，252-255
  - 键盘。参见键盘
  - 文本输入感知视图，240-243
- Text Kit，223，258
- 文本消息，发送，344-346
- 文本模式，检测，255
  - 内置类型检测器，257
  - 数据检测器，257
  - 枚举正则表达式，256-257
  - 表达式，255-256
  - 谓词和正则表达式，258-259
- 文本字符串，搜索，262
- 文本特征属性，225-228
- 文本视图，246
  - 关闭，使用自定义附件视图，228-230
  - 持久化，添加，246-248
  - 撤销支持，添加，246-248
- textFieldDidEnd: 方法，105
- textFieldShouldReturn:，225
- 文本，发送，345-346
- tintColor 属性，269
- 标题，导航项类，271
- 待办事项列表视图层次结构，137
- 工具栏
  - 构建，96-98
  - 创建，代码，97-98
- topLayoutGuide，270
- 基于触摸的绘制，UIImage，21-22
- 触摸事件，拦截/转发，41-43
- 触摸反馈，40
  - 启用，41
  - 覆盖视图，创建，43-45
  - 触摸事件，拦截/转发，41-43
- 触摸轮，构建，79-82
- 触摸，1-2
  - 从滚动视图拖动，37-40
  - 绘制，在屏幕上，20-22
  - 反馈
    - 启用，41
    - 拦截/转发，41-43
    - TOUCHKit 覆盖视图，43
  - 手势识别器，4-5
    - 创建自定义，34-36
  - 多点触控，4，26-29
  - 阶段，2-3
  - 响应者方法，3-4
  - 测试，15-17
    - 针对位图 alpha 级别，18-19
    - 下拉控件，85-88
  - 跟踪，UIControl 实例，73
  - 视图，4
- touchesBegan:withEvent:，3
- touchesCancelled:withEvent:，3
- touchesEnded:withEvent:，3
- touchesMoved:withEvent:，3
- TOUCHKit，40
  - 实现，43
- TOUCHOverlayWindow 类，41
- 跟踪
  - 触摸，UIControl 实例，73
- 用户，587-588
- 特征，辅助功能，594-595
- 传输，后台传输，543-544
  - 测试，544-545
  - Web 服务，546
- 变换
  - 定义，158
  - 检索信息，158
  - 属性，158-159
  - 测试视图相交，159-164
  - 视图几何，149
- 在视图控制器之间转换，304-308
- 过渡
  - Core Animation 过渡，170-172
  - 翻转视图，169-170
- transitionStyle 属性，294
- 树，550-551
  - 将 XML 转换为，549-551
  - 解析树，构建，551-553
- 使用 AV Foundation 修剪视频，338-339
- 创建可双击的分段控件，67-70

## U

- UIAccessibility 协议，592
- UIAccessibilityLayoutChangeNotification，599
- UIAccessibilityPageScrolledNotification，599
- UIAccessibilityTraitAdjustable，595
- UIAccessibilityTraitAllowsDirectInteraction，595
- UIAccessibilityTraitButton，594
- UIAccessibilityTraitCausesPageTurn，595
- UIAccessibilityTraitHeader，594
- UIAccessibilityTraitImage，594
- UIAccessibilityTraitKeyboardKey，594
- UIAccessibilityTraitLink，594
- UIAccessibilityTraitNone，594
- UIAccessibilityTraitNotEnabled，594
- UIAccessibilityTraitPlaysSound，595
- UIAccessibilityTraitSearchField，594
- UIAccessibilityTraitSelected，594
- UIAccessibilityTraitStartsMediaSession，595
- UIAccessibilityTraitStaticText，594
- UIAccessibilityTraitSummaryElement，595
- UIAccessibilityTraitUpdatesFrequently，595
- UIAccessibilityZoomFocusChanged，599
- UIActionSheet，101
- UIActionSheet 实例，112
- UIActivityIndicatorView，115
  - 模态视图，117
  - 显示进度，116
- UIActivityItemProvider，462
- UIActivityItemSource，462
- UIAlertView，101-102
  - 可变参数方法，111
- UIAlertViewStyleLoginAndPasswordInput，104
- UIAlertViewStylePlainTextInput，104
- UIAlertViewStyleSecureTextInput，104
- UIAppearance 协议，286
- UIAppFonts，559
- UIApplication 属性，128
- UIApplicationExitsOnSuspend，559
- UIBarButtonItems，96-98
- UIBarButtonSystemItemFlexibleSpace，97
- UIButton 实例，53-54
- UIButtonTypeCustom，54，56
- UICollectionView 实例，403
- UICollectionViewFlowLayout，406
- UIColor，469
- UIControl 类，49
  - 控件事件，51-53
  - 派发事件，73-74
  - 控件种类，50
  - 子类化，72-76
  - target-actions，49-50
- UIControl 事件类型，52
- UIControl 实例，跟踪触摸，73
- UIControlEventValueChanged，73
- UIDatePicker，400
  - 创建，400
- UIDevice 类，555-566
- UIDocumentInteractionController，473
- UIFileSharingEnabled，559
- UIImage，56，469
- UIImagePickerController 类，相机，328
- UIImagePickerControllerCropRect，322
- UIImagePickerControllerEditedImage，322
- UIImagePickerControllerMediaMetadata，322
- UIImagePickerControllerMediaType，322，337
- UIImagePickerControllerMediaURL，337
- UIImagePickerControllerOriginalImage，322
- UIImagePickerControllerReferenceURL，322
- UIImagePickerController 类，317
- UIImagePickerControllerSourceTypeCameras，318
- UIImagePickerControllerSourceTypePhotoLibrary，317
- UIImagePickerControllerSourceTypeSavedPhotosAlbum，317
- UIImagePickerControllerVideoEditingEnd，337
- UIImagePickerControllerVideoEditingStart，337
- UIImageView，动画，176
- UIKeyInput 协议，241
- UIKit Dynamics，14
- UIModalTransitionStyleCrossDissolve，274
- UIModalTransitionStyleFlipHorizontal，274
- UIModalTransitionStylePartialCurl，274
- UINavigationController，层次结构，136
- UIPageControl 类，92
- UIPasteboard，451
- UIPickerView，396，397
- UIPopoverController，125
- UIPrintFormatter，469
- UIPrintInfo，469
- UIPrintPageRenderer，469
- UIProgressView，115，533
  - 显示进度，116




## U

-   UIRequiredDeviceCapabilities, 556
-   UIRespondersPersistenWiFi, 559
-   UIResponder 类, 3
-   UIScreen, 562–563, 582
-   UIScrollView 实例, 93
-   UISegmentedControl 类, 67
-   UISlider, 62
-   UISplitViewController, 264, 265
-   UIStatusBarHidden, 559
-   UIStatusBarStyle, 559
-   UIStepper 类, 71
-   UISwitch 实例, 71
-   UISwitch 对象, 71
-   UITabBarController 类, 265
-   UITabBarControllerDelegate 协议, 290
-   UITableView 委托方法, 352
-   UITableViewCellAccessoryDetailDisclosureButton, 365
-   UITableViewCellAccessoryDisclosureIndicator, 365
-   UITableViewCellStyleDefault, 360
-   UITableViewCellStyleSubtitle, 361
-   UITableViewCellStyleValue1, 360
-   UITableViewCellStyleValue2, 361
-   UITableViewControllers, 354
-   UITextChecker, 261
-   UITextField 键盘, 关闭, 224–225
  -   文本特征属性, 225–228
-   UITextView, 检测拼写错误, 260–261
-   UITouch 对象, 10
  -   UITouchPhaseBegan, 2
  -   UITouchPhaseCancelled, 3
  -   UITouchPhaseEnded, 3
  -   UITouchPhaseMoved, 2
  -   UITouchPhaseStationary, 2
-   UIView 动画, 165–166
  -   使用块构建, 166–167
  -   过渡, 170
-   UIView 类
  -   向控件添加动画块, 60–61
  -   基于触摸的绘制, 21–22
  -   触摸, 2
-   UIViewContentModeScaleAspectFill 模式, 328
-   UIViewContentModeScaleAspectFit 模式, 328
-   UIViewController 类, 269–271
  -   视图控制器, 264
-   UIViewFrame 几何类别, 154–157
-   撤销, 在表格编辑中实现, 367
-   撤销/重做支持, Core Data 表格视图, 508–509
-   撤销支持, 添加
  -   到表格编辑, 367
  -   到文本视图, 246–248
-   撤销事务, Core Data 表格视图, 509–510
-   统一类型标识符。参见 UTIs（统一类型标识符）
-   通用分栏视图/导航应用, 创建, 283–285
-   更新, 广播, 辅助功能, 599
-   updateTransformWithOffset: 方法, 10
-   更新
  -   系统剪贴板, 453–454
  -   视图约束, 213–214
-   URL, 475
  -   测试, 488
-   基于 URL 的服务
  -   添加处理方法, 488
  -   创建, 486–487
  -   声明方案, 487
  -   测试 URL, 488

## V

-   URL 加载系统, 526
  -   配置, 527
  -   NSURLSession, 528
  -   任务, 527–528
-   URL 方案支持, 提供, 488–489
-   用户控制, Documents 文件夹, 455–456
-   用户权限, 558
-   用户触摸, 响应用户触摸, 358
-   用户追踪, 累积用于复合绘图, 27–29
-   userinterfaceidiom, 556
-   用户, 跟踪, 587–588
-   UTI 声明, 449
-   UTIs（统一类型标识符）, 445–446, 475
  -   一致性列表, 检索, 449–451
  -   一致性树, 446
  -   文件扩展名, 446–447
  -   继承, 446
  -   MIME 辅助工具, 448
  -   迁移到扩展名或 MIME 类型, 447–448
  -   测试一致性, 448–449
-   UTTypeCopyPreferredTagWithClass(), 447
-   UUIDs（通用唯一标识符）, 588

## V

-   变量绑定, 188–189
-   可变参数, 警告, 110–111
-   详细日志记录, 180
-   振动, 130–131
-   视频
  -   编辑, 336–339
  -   选取和编辑, 339–341
  -   使用 Media Player 播放, 333–336
  -   录制, 图像选择器控制器, 331–333
  -   保存, 图像选择器控制器, 332
  -   使用 AV Foundation 修剪, 338–339
-   视频编辑器控制器, 340–341
-   视频输出, 外部屏幕, 583
-   视频录制选择器, 创建, 331–332
-   VIDEOKit, 584–587
-   视图边界, 起始约束, 205
-   视图控制器容器, 创建, 306–308
-   视图控制器, 263–264
  -   导航控制器, 264–265
  -   压入和弹出, 268–269
  -   场景转换, 309–314
  -   标签栏控制器, 265
  -   在它们之间转换, 304–308
-   UIViewController 类, 264

-   视图层次树
  -   提取, 138
  -   恢复, 137–139
-   视图相交, 测试, 159–164
-   视图到视图谓词, 196
-   viewDidLoad 方法, 368, 391
-   视图
  -   基于加速度计的滚动视图, 575–578
  -   向其中添加菜单, 45–47
  -   围绕键盘调整, 230–234
  -   使用约束对齐, 198
  -   弹跳, 172–174
  -   回调, 142
  -   在约束中居中, 209–210
  -   集合视图, 406–407
  -   Core Animation 过渡, 170–172
  -   显示特征, 164–165
  -   独占触摸, 4
  -   淡入和淡出, 167–168
  -   使用标签查找, 143
  -   翻转, 169–170

## W

-   框架, 150–151
  -   调整大小, 151–152
  -   中心, 153
  -   CGRects, 153
-   几何, 146, 154–157
  -   坐标系, 149–150
  -   框架, 147
  -   点和大小, 148
  -   矩形实用函数, 147–148
  -   变换, 149
-   层次结构, 135–137
-   图像视图动画, 176
-   交互特征, 164–165
-   关键帧动画, 174–175
-   以圆形布局, 428–431
-   命名
  -   在 Interface Builder 中, 144–145
  -   通过对象关联, 143–144
  -   交换, 168–169
-   表格, 353–354
-   标记, 142–143
-   文本输入感知视图, 240–243
-   触摸, 4
-   视图: 参数, 188
-   可视格式约束, 创建, 187–188
-   VoiceOver, 591
  -   应用的手势, 600–601
  -   语音合成, 601
  -   测试辅助功能, 599–601
-   UIAccessibilityLayoutChangeNotification, 599
-   VoiceOver 开关, 599

## W

-   Web 服务, 后台传输, 546
  -   将 XML 转换为树, 549–551
  -   JSON 序列化, 546–548
-   willMoveToSuperview:, 142
-   willMoveToWindow:, 142
-   willRemoveSubview:, 142
-   包装器, 页面视图控制器, 298–303

## X

-   .xcdatamodeld 文件, 492
-   Xcode
  -   文件共享, 456
  -   详细日志记录, 180
-   Xcode5, 辅助功能, 597
-   XIB, 故事板视图, 139
-   XML, 转换为树, 549–551
-   XMLParser 类, 551–553
-   XMLParser 辅助类, 551–553

## Y-Z

-   y 坐标, 149

# iOS 开发者必备图书、电子书和视频
informit.com/learnmac

-   《iOS Auto Layout 揭秘》
  -   Erica Sadun
  -   ISBN-13: 978-0-321-96719-0

-   《iOS 绘图：实用 UIKit 解决方案》
  -   Erica Sadun
  -   ISBN-13: 978-0-321-94787-1

-   《Xcode 与 Instruments 基础（LiveLessons（视频培训））》
  -   可下载版本
  -   Brandon Alexander
  -   ISBN-13: 978-0-321-91204-6

-   《iOS 与 Mac 网络编程（视频培训）》
  -   Jiva DeVoe
  -   ISBN-13: 978-0-321-94885-4

-   《学习 iOS 设计》
  -   William Van Hecke
  -   ISBN-13: 978-0-321-88749-8

-   《学习 iOS 的 Core Data》
  -   Tim Roadley
  -   ISBN-13: 978-0-321-90576-5

-   《Effective Objective-C 2.0》
  -   Matt Galloway
  -   ISBN-13: 978-0-321-91701-0

有关更多信息和阅读示例材料，请访问 informit.com/learnmac。
这些图书也可在 safari.informit.com 获取。

## 注册
此产品

informit.com/register

注册您拥有的 Addison-Wesley、Exam Cram、Prentice Hall、Que 和 Sams 产品，以解锁丰厚权益。

要开始注册流程，只需访问 informit.com/register 登录或创建账户。然后系统会提示您输入产品封底上的 10 位或 13 位 ISBN。

注册您的产品可以解锁以下权益：

-   访问补充内容，包括额外章节、源代码或项目文件。
-   一张可用于下次购买的优惠券。

注册权益因产品而异。权益将列在您的账户页面的“已注册产品”下。

### 关于 InformIT — 值得信赖的技术学习来源

INFORMIT 是领先技术出版品牌 Addison-Wesley Professional、Cisco Press、Exam Cram、IBM Press、Prentice Hall Professional、Que 和 Sams 的所在地。在这里，您将获得来自技术作者、创造者、创新者和领导者提供的优质、可信内容和资源。无论您是在寻找一本关于新技术的图书、一篇有用的文章、及时的通讯，还是访问 Safari Books Online 数字图书馆，InformIT 都能为您提供解决方案。

informIT 是 Pearson 的品牌，也是世界领先技术出版商的在线门户。它是可靠且合格内容与知识的来源，为您提供技术社区中的顶级品牌、作者和贡献者。

### 在 InformIT 学习 IT

正在寻找关于新技术的图书、电子书或培训视频？正在寻找及时且相关的信息和教程？正在寻找专家意见、建议和技巧？InformIT 为您提供解决方案。

-   通过订阅各种通讯了解新发布和特别促销。访问 informit.com/newsletters。
-   在 informit.com/podcasts 免费访问专家播客。
-   在 informit.com/articles 阅读最新的作者文章和示例章节。
-   在 safari.informit.com 的 Safari Books Online 数字图书馆访问数千种图书和视频。
-   在 informit.com/blogs 从专家博客获取技巧。

访问 informit.com/learn，发现获取最热门技术内容的所有方式。

### 您是 IT 人群的一员吗？

通过 RSS 订阅、Facebook、Twitter、YouTube 等联系 Pearson 的作者和编辑！访问 informit.com/socialconnect。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_671_0.png)



## 免费试用 Safari Books Online 15 天

在线访问数千种图书和视频

![](img/7fb1770b24e24978c260ab0c4aeba5d4_672_0.png)

## Safari Books Online 免费 15 天试用 + informit.com/safaritrial 八五折

## 滋养你的大脑

从 O'Reilly Media、Addison-Wesley、Microsoft Press、Cisco Press、McGraw Hill、Wiley、WROX、Prentice Hall、Que、Sams、Apress、Adobe Press 和其他顶级出版商那里，无限访问数千种关于技术、数字媒体和专业发展的图书与视频。

## 眼见为实

观看数百个由专家主讲的当前热门主题教学视频。

## 等等，还有更多！

## 获得竞争优势

通过 Rough Cuts 预出版手稿和 Short Cuts 中的新技术概览，率先了解最新技术和主题。

## 加速你的项目

复制和粘贴代码，创建智能搜索，在你喜欢的主题有新书可用时通知你，并使用收藏、重点标记、标签、笔记、混搭等自定义你的图书馆。

* 仅限新订阅用户。折扣适用于 Safari Library，并在连续 12 个按月计费周期内有效。Safari Library 并非在所有国家/地区都可用。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_672_1.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_673_0.png)

## 免费在线版

购买《iOS 核心开发者食谱》后，可通过 Safari Books Online 订阅服务免费访问在线版 45 天。几乎每本 Addison-Wesley Professional 图书都可通过 Safari Books Online 在线获取，此外还有来自 Cisco Press、Exam Cram、IBM Press、O'Reilly Media、Prentice Hall、Que、Sams 和 VMware Press 等出版商的数千种图书和视频。

Safari Books Online 是一个数字图书馆，提供来自领先出版商的数千种技术、数字媒体和专业发展图书与视频的可搜索、按需访问。只需支付一次月度或年度订阅费用，即可无限访问学习工具和主题信息，包括移动应用和软件开发、使用你最爱的设备的技巧和窍门、网络、项目管理、平面设计等等。

## 在 informit.com/safarifree 激活你的免费在线版

- 步骤 1：输入优惠券代码：YOJZGAA。
- 步骤 2：Safari 新用户，请填写简短的注册表。Safari 订阅用户，直接登录即可。

如果你在 Safari 上注册或访问在线版时遇到问题，请发送电子邮件至 customer-service@safaribooksonline.com

**测试驱动 iOS 开发**
Graham Lee
ISBN-13: 978-0-321-77418-7

**iOS 组件与框架**
Kyle Richter
Joe Keeley
ISBN-13: 978-0-321-85671-5

**Objective-C 编程**
Stephen G. Kochan
ISBN-13: 978-0-321-96760-2

## 其他 Developer's Library 书目

| 书名 | 作者 | ISBN-13 |
|---|---|---|
| Objective-C 短语手册（第二版） | David Chisnall | 978-0-321-81375-6 |
| 面向对象思维过程 | Matt Weisfeld | 978-0-321-86127-6 |
| Cocoa® 编程开发者手册 | David Chisnall | 978-0-321-63963-9 |
| Cocoa 设计模式 | Erik M. Buck / Donald A. Yacktman | 978-0-321-53502-3 |

Developer's Library 图书在大多数零售书店和在线书店有售。欲了解更多信息或直接订购，请访问我们的在线书店 informit.com/store
所有 Developer's Library 书目的在线版均可通过 Safari Books Online 订阅获取，网址为 safari.informit.com

![](img/7fb1770b24e24978c260ab0c4aeba5d4_675_0.png)

## 《iOS 核心开发者食谱》

本书汇集了日常 iOS 7 开发核心中可靠、经过验证的解决方案。著名 iOS 编程专家 Erica Sadun 和顶级 iOS 开发者 Rich Wardwell 涵盖了你使用标准 API 和界面元素创建成功 iOS 7 移动应用所需的一切，并充分利用 iOS 7 的图形、触摸和视图。

正如 Sadun 的所有 iOS 畅销书一样，《iOS 核心开发者食谱》将现代最佳实践转化为可运行的代码，将关键概念提炼成简洁的食谱，你可以轻松理解并应用到自己的项目中。这不仅仅是剪切和粘贴；通过示例，Sadun 和 Wardwell 充分解释了有效 iOS 7 开发的“如何”和“为什么”。

所有代码均已全面修订并经过广泛测试，以反映新的 iOS 7 特性和设备功能。

## 内容涵盖

- 使用多点触控、手势和自定义手势识别器创建高级的直接触摸界面
- 以强大的新方式构建和自定义控件
- 创建反映新 iOS 7 设计范式的界面
- 实现新的 iOS 7 动态效果
- 通过弹出窗口、进度条、本地通知、弹出框、音频提示音等提醒用户
- 使用 Xcode 模块轻松集成系统框架和头文件
- 组装视图和动画，组织视图层次结构，并理解视图如何协同工作
- 使用突破性的 iOS 7 Auto Layout 约束系统支持多种屏幕几何形状
- 控制键盘，使屏幕元素“具备文本感知能力”，并高效扫描和格式化文本
- 使用视图控制器组织用户工作区
- 管理照片、视频、电子邮件和短信
- 利用增强的 iOS 7 对社交媒体活动的支持，包括 Flickr 和 Vimeo
- 实现 VoiceOver 辅助功能，包括新的 iOS 7 文本转语音
- 开始使用 Core Data 管理数据存储
- 利用强大的 iOS 7 网络 Web 服务支持
- 使用新的 iOS 7 API 和增加的灵活性来增强从可靠性到文本外观的一切
- 绕过新的 iOS 7 问题和错误

Erica Sadun 是数十本关于编程、数字视频、数字摄影、网页设计和其他技术主题图书的畅销书作者、合著者和撰稿人。她最近的图书包括《iOS 6 核心开发者食谱》、《与 Siri 对话》和《iOS 绘图：实用 UIKit 解决方案》。作为 iOS 开发领域世界上最受尊敬的名字之一，她编写了数十款 iOS 原生应用。她为 TUAW.com 撰写博客，并曾在 Lifehacker、O'Reilly 的 Mac Devcenter 和 Digital Media 网站以及 Ars Technica 上撰写博客。她拥有佐治亚理工学院的计算机科学博士学位。

Rich Wardwell 是 Black Pixel 的高级 iOS 和 Mac 开发者，在服务器、桌面和移动领域拥有超过 20 年的专业软件开发经验。他曾是 Apple App Store 中多款排名靠前的 iOS 应用的主要开发者，这些应用拥有数百万用户，包括 USA Today 和 Fox News 应用。Rich 曾担任 Erica Sadun 所著的《iOS 6 核心开发者食谱》和《高级 iOS 6 开发者食谱》的技术编辑，以及其他几本 Addison-Wesley iOS 开发者图书的技术编辑。

