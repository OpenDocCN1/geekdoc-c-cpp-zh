# 青少年的 Visual C# 游戏编程





![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_0_0.png)




![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_1_0.png)




![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_1_1.png)



本书献给罗伊和珍妮丝·哈伯

## 致谢

再次感谢艾米·史密斯、珍妮·戴维森和约书亚·史密斯出色的图书——我认为我们是一个好团队，没有你们我无法完成！由于主题原因，这本书是一个非常愉快的项目，我很高兴有机会撰写它。我相信最终成果体现了投入其中的心血。

感谢珍妮弗和我们的孩子耶利米亚、凯莉、凯特琳和科特妮，为我的生活带来如此多的欢乐！

再次感谢艾登·塞莱斯特分享她的才华，制作封面艺术以及英雄和怪物游戏角色的概念图。可在 www.edenceleste.com 查看她的作品。

再次感谢莱纳·普罗克因提供精灵图形，使本书中的示例成为可能。游戏艺术作品均来自他的免费资源 www.reinerstileset.de。

## 关于作者

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_5_0.png)

乔纳森·S·哈伯自 20 世纪 80 年代起便开始编写视频游戏。他第一个游戏系统是 Atari 2600，小时候他曾在房间地板上将其拆解。他撰写过 C++、C#、Basic、Java、DirectX、Allegro、Lua、DarkBasic、Pocket PC 和游戏机等众多主题。他最近的著作包括《Java SE 6 游戏编程入门（第三版）》《面向青少年的 Visual Basic 游戏编程（第三版）》《面向 Xbox 360 开发者的 XNA Game Studio 4.0》和《多线程游戏引擎设计》。他拥有信息系统管理硕士学位。可在 www.jharbour.com 访问他的网络日志和游戏开发论坛。






![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_13_0.png)

## 简介

想象这个场景：你创建一个拥有随机属性和生命值的猎人角色，进入地下城开始寻宝。你偶然发现一只僵尸正在一堆装备和金币附近徘徊！你攻击僵尸，它也反击！你掷出 1D20 并命中要害！20 点骰子加上敏捷，对抗僵尸的护甲等级，确保必中。你的伤害掷骰是 1D8 加上你的力量和武器修正值（为 1D4），足以杀死怪物！它倒在地上，一动不动。在不动的僵尸旁边躺着一件皮甲，你捡起并装备，让你的猎人防御点数大幅提升。你还捡起了一些金币并获得经验值。现在你梦想着找到一把更好的弓……向右，你看到一整群不死生物，它们肯定在守护你可以使用的战利品……于是你朝它们走去，准备战斗！

你将学习构建一个包含上述所有功能的游戏！本书将教你如何使用 Visual C# 创建自己的功能完整的角色扮演游戏（RPG）。你将逐步学习如何使用 Windows Forms 和 GDI+ 构建游戏引擎的每个部分，包括平铺滚动器、游戏编辑器和脚本。如果你觉得玩角色扮演游戏很有趣，等到你开始开发自己设计的游戏时，你就会知道有多有趣！构建 RPG 比玩 RPG 更有趣，因为你可以完全控制游戏世界，并尽情发挥想象力，为他人创造可供享受的冒险。不过，这并不容易！正如你的游戏角色必须获得经验并升级一样，你也必须通过阅读每一章来学习新技能，从而升级！

在你能够设计冒险并使用 Visual C# 构建 RPG 之前，你需要先学习 RPG 游戏机制的基础知识。我编写本书的目标是教你实现这一目标所需的一切知识。你将学习如何构建一款名为“地下城爬行者”（Dungeon Crawler）的地下城类 RPG。读完本书后，你将掌握包括游戏编程和工具编程在内的多项新技能。此外，你将完全掌控游戏的运行方式，并能够使用相同的代码和工具制作多款游戏。

### 节奏与经验

本书面向资深 RPG 爱好者，讨论战斗中的命中和伤害掷骰，以及带有随机属性和职业的 RPG 角色创建等等。这不仅仅是一本纯编程书，它更多地是关于创建 RPG，而 C# 编程在优先级列表中排在第二位。本书的主要目的是帮助你在学习游戏编程的过程中获得乐趣。从书中输入长篇源代码清单并不有趣，所以我不会要求你在本书中这样做。相反，你将通过研究每一章中的简短示例来学习。这里不需要死记硬背，因为我坚信重复和实践是学习的最佳方式，而不是理论和死记硬背。“地下城爬行者”游戏是一章接一章构建的，每一章都会添加新功能和游戏元素。你将在很短的时间内从头开始学习创建这款游戏。

最后一章中的完整游戏包含所有源代码，可让你制作具有上述功能的游戏，包括：与怪物战斗；与 NPC 对话；拾取宝藏和金币；使用自定义物品编辑器创建物品；拾取物品；管理玩家的背包；装备带有增益（属性修正）的装备，如盔甲和武器；使用角色编辑器创建 NPC；创建新玩家角色；保存和加载游戏；以及使用自定义关卡编辑器创建地下城。耶！这听起来像是很多工作，但我们在本书的页面中实现了所有这些内容，当你读到最后一章时，将拥有一个可玩且可自定义的 RPG 游戏系统。

### 前提条件

本书的目标是教你如何创建 RPG。你肯定会从扎实的 C# 语言基础中受益。如果你是 C# 初学者，可能会在本书的源代码中感到吃力。但是，所有项目都可在可下载资源中获得，所以如果你愿意，仍然可以在运行可工作示例的同时享受学习过程。编程 RPG 是一项严肃的挑战，但如果你专心并研究示例，你就能做到！“地下城爬行者”游戏庞大而复杂，从头开始编程自己的 RPG 非常困难，但这正是我们要做的！我会尽量一步步解释，但有一些编程问题是你需要事先了解的。如果你感到迷失，那么一本好的 C# 语言入门书会很有帮助。本书还涵盖了 RPG 的所有游戏编辑器。我们介绍了编辑器的关键代码，但不列出所有源代码，因为那会占用 500 页！

### Visual C# 2008 和 .NET Framework

本书支持 Visual C# 2008，并要求 .NET Framework 2.0。虽然项目文件略有不同，但代码在 Visual C# 2010 下也可以毫无问题地编译。如果你使用的是 2010 版本，仍然可以运行本书中的所有代码，但你需要将项目转换为 2010 格式（当你在 Visual Studio 中打开 2008 项目时，这是一个自动过程）。我将项目保留为 2008 格式，以便更多读者能够使用任一版本打开项目。你不能使用 2008 打开 2010 项目，但反之亦然。

我建议你下载免费版的 Visual C# Express Edition。你可以在 http://www.microsoft.com/express/downloads 找到它。由于网络链接经常变化，我建议你改为在 Google 上搜索“Visual C# Express download”。也有 2008 版本的链接，但 2010 现在是官方支持的当前版本，所以如果你愿意，可以直接使用该版本。只需注意，2008 项目在 2010 中打开时需要转换。这不应该成为问题，这只是一个额外的步骤，并且它使我们能够支持两个版本。

有一个注意事项：LuaInterface 库要求 .NET Framework 2.0，因此在涉及第 15 章的脚本示例时，你可能需要创建一个新的 Visual C# 2010 项目，然后将源代码导入其中，以便 LuaInterface 能够正确工作。作为一种选择，高级读者可以使用 Visual C# 2010 重新编译 LuaInterface 库，然后使用较新的 .NET Framework。如果你对这个问题感到困惑，请访问作者的网络论坛 www.jharbour.com/forum 提出任何疑问。本书从来不打算变得复杂——为此我们可以感谢 Microsoft。

### Managed DirectX

本书不使用 .NET 版本的 DirectX（称为 Managed DirectX）。相反，本书专注于使用 Windows GDI+（图形设备接口）进行 Windows Forms 编程。Managed DirectX 不再受 Microsoft 支持，并且不适用于现代 64 位版本的 Windows。不过，不必担心，因为本书中的演示即使在旧 PC 上也能使用纯 GDI+ 代码以 100+ FPS 运行。

### 联系作者

我的网站位于 http://www.jharbour.com。它包含你可能会发现有用的本书相关信息。该网站还设有在线论坛，你可以在其中提出问题，并了解其他程序员关于 Visual C# 和“地下城爬行者”的最新讨论。如果你在学习本书时遇到任何问题，请访问该网站寻找答案。

### 图书内容

本书分为三个主要部分。

“第一部分，地下城前提条件”，包含五个章节，构成了本书中开发的角色扮演游戏的基础。这些章节涵盖 Windows Forms、位图、精灵动画、用户输入、碰撞检测和音效等主题。

“第二部分，构建地下城”，包含四个章节，专门用于构建管理和渲染地下城关卡所需的游戏引擎组件。此渲染系统的核心是平铺滚动器和关卡编辑器。

“第三部分，探索地下城”，包含六个章节，开发引擎的所有游戏玩法组件，使“地下城爬行者”游戏真正可玩。此部分提供额外的游戏编辑器和类，使其成为可能



与怪物战斗，拾取宝藏，管理玩家的背包和装备，获得经验并升级，并与NPC交谈。

## 本书使用的惯例

源代码采用等宽字体呈现，以便于阅读。

```
//This is what source code will look like in the text
public void Hello()
{
    Console.WriteLine("Hello World");
}
```

本书使用以下样式来突出显示重要的文本部分。你会在全书中不时发现定义、提示和技巧框。

### 定义

定义提供关于关键字或主题的其他详细信息。

### 提示

提示提供在特定情况下该做什么或不该做什么的指导和建议。

### 技巧

技巧提供关于当前涵盖主题的其他信息。

## 配套网站下载

你可以从 www.courseptr.com/downloads 下载配套网站文件。请注意，你将被重定向到我们的 Cengage Learning 网站。

此页故意留空

## 第一部分

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_19_0.png)

### 地下城前提条件

欢迎阅读本书的第一部分，涵盖开发将用于地下城爬行者游戏的游戏引擎所需的基本构建块。

- 第1章：欢迎来到地下城
- 第2章：使用GDI+绘制形状和位图
- 第3章：精灵与实时动画
- 第4章：碰撞检测
- 第5章：播放音效和音乐

此页故意留空

# 第 1 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_21_0.png)

## 欢迎来到地下城

欢迎阅读《面向青少年的Visual C#游戏编程》的第一章。本章将简要概述未来章节的内容，并帮助设定我们深入学习Visual C#的进度。本书的目标是带你一步步开发一款地下城爬行者风格的角色扮演游戏（RPG）。首先，我们将学习2D游戏编程的核心技术，以便为我们的“工具箱”填充工具——即大多数游戏所需的类和函数，例如位图和精灵。接下来，我们将开发几个游戏编辑器（包括最重要的一个——关卡编辑器），构建地下城，并用怪物和非玩家角色（NPC）填充它。为了实现这些目标，我们必须从基础开始。

本章将涵盖以下内容：

- 游戏编程是一门艺术
- 先动手实践，再提出问题
- 让你的创造力飞扬
- 创造力、天赋和努力
- 天空是极限
- 学习行业诀窍
- 了解地下城爬行者

## 游戏编程是一门艺术

Visual C#是初学者编写游戏的一个好工具，因为该语言相当易于使用，且基于窗体的图形编程能产生良好、快速的结果，而这正是我们高速游戏循环所需要的。本书将C#视为一种专业游戏开发语言。使Visual C#在应用程序开发中如此流行的特点，对我们的需求同样有用——我们在这里只是不会使用任何数据流图或流程图！虽然这是一本“面向青少年”的书，但这当然不意味着任何年龄的人都不能阅读它！该系列仅反映了可能阅读本书的普通读者的阅读和编程水平。

我花了好几年时间使用Visual C#和Visual Basic进行.NET编程，并且我欣赏.NET环境。但是，我必须承认一件事：对于我曾经编写的每一行应用程序代码，我都在白日梦中思考着游戏的源代码。现在，无论我每天做什么，我都热爱游戏编程，而且我告诉你，长大后它依然很有趣。过去几年里，我大部分时间都在使用C++，配合DirectX和其他SDK，因此我对Visual C#在其中的位置和作用有很好的认识。作为一种游戏开发工具，在称职的程序员手中，它能做得相当不错。但是，就像即使是像C++这样更强大的语言一样，在初学者手中，它根本无法发挥其潜力。在接下来的几章中，你需要做的就是学习如何充分利用C#语言，并将其推向极限！我们这里不使用DirectX，但在图形方面，我们的游戏玩法目标足够简单——我们需要一个带有RPG奇幻角色和地下城美术的2D滚动游戏世界。Visual C#中的“Visual”还允许我们创建一些游戏编辑器——这是你在C++中不容易做到的事情（我试过！）。使用几乎任何语言和平台都可以制作2D RPG，但我们将使用C#来探索RPG创作。

**注意**

如果你也喜欢基本语言并想了解更多角色扮演游戏开发诀窍，那么请查看姊妹书《面向青少年的Visual Basic游戏编程，第3版》！那本书构建了一个带有城镇、树木、海滩和任务的开放世界。基本语言与C#相当不同，但.NET Framework和窗体代码是相似的。这两本书之间的大量代码非常相似，因此学习这两种语言是一个好方法。

不过，你要记住一点：这是一本小书，我们的目标是在书页中创建一款带有所有功能的地下城角色扮演游戏（RPG）。如果你在接下来的几章中感到完全迷失，我的建议是先拿一本Visual C#入门书来跟上进度，然后再回到这本书。所有示例都故意保持简单，但大量信息以快节奏呈现，所以你不想落后。如果你对C#完全陌生，那么我建议你仔细研究每章中的所有代码，或者拿一本C#初学者书籍（例如《面向绝对初学者的Visual C#编程》）。

## 初涉游戏编程

每当有人有了一个伟大的游戏创意，就有上千个创意在等待有创造力的人去构思。我希望你在阅读本书时做的一件事是学会跳出思维定势。我知道这是一个你听过很多次的陈词滥调，但这是一个重要的概念，因为它能帮助你非常清晰地可视化这一点。大多数人，以及许多程序员，都无法超越其积累的记忆经验进行思考。极少数人能够思考完全陌生的事物，那是前所未有的想法。“跳出思维定势”这个短语根据上下文可能有多种含义，但当我谈论编写游戏时，我的意思是你应该想出超越已有成果的创意。最伟大的游戏创意并非都已被占用！

每一款像《毁灭战士》那样席卷行业的游戏，背后都有十几个等待发明的引领潮流的游戏创意。不要灰心，认为最好的创意都已被发现！几年前，许多玩家在即时战略游戏接管游戏行业之前也曾这样相信。（如果你不相信我，只需看看图1.1所示的《星际争霸II》销量。）下一个伟大的游戏类型是什么？它还没有被发明。那就是你的任务！

## 技巧

在让你的创造力流淌之前，你需要掌握编程基础，这样你就不会总是陷入困境，不知道如何让想象力在屏幕上栩栩如生。尽可能多地学习，这样你的想法就能付诸实践，而在查找基本编程问题时不会失去动力。快速上手，以便你能创建游戏，并超越学习阶段。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_24_0.png)

图1.1 《星际争霸II：自由之翼》。

1992年，我正在PC上玩席德·梅尔的《文明》，在超级任天堂上玩《超级马里奥世界》，在掌上游戏机上玩《龙水晶》。将这些与像《黄金眼007》这样的惊人新游戏（任天堂Wii）形成对比！（参见图1.2。）事实是，大多数人在那时并不玩游戏，而如今几乎人人都玩！像《毁灭战士》这样的游戏在那时是难以置信的，这就是为什么人们至今仍在分享关于它的美好回忆；这就是为什么创作了《毁灭战士III》，也是为什么大卫·库什纳写了《毁灭战士大师》一书。《毁灭战士》与当时所有其他游戏截然不同，以至于创造了一种全新的类型：第一人称射击游戏（FPS）。FPS游戏如今主导着游戏世界，与其他任何类型都不同，部分原因是它吞噬了当时正在衰退的虚拟现实市场。

你想使用Visual C#创建类似《毁灭战士》的游戏吗？这个目标是可能的，但将是一个挑战。Visual C#编译器创建中间



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_25_0.png)

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_25_1.png)

图 1.2
《黄金眼 007》（任天堂 64 和 Wii 版，封面艺术）。

language (IL) 代码看起来都一样，无论你使用的是 Basic 还是 C#，然后该 IL 代码被编译为目标文件并链接到可执行文件中。编译后的 Visual C# 游戏代码 *可能* 能带来像 *Doom* 这样的游戏体验。C# 有相当多的第三方库可用——C++ 则更多。例如，大多数 C++ 游戏使用像 PerlIn（纹理生成器）、ZLIB（用于读取 Zip 文件）、LIBOGG（用于音频播放）这样的辅助库，其中一些也可用于 C#，但并非全部。因此，尽管我们从技术上可以在 C# 中构建像 *Doom* 这样的游戏，但我们将不得不自己重新发明许多东西，或者通过一个复杂的互操作库链接那些 C++ 库，为我们需要的每个 C++ 函数提供 .NET 包装器。这工作量很大！何止于此？《Quake》怎么样？最初的两款《Quake》游戏在 *Doom* 之上并不算特别先进。哦，当然，它们使用了矩阵变换、光照和 3D 模型，但你的现代显卡处理*无*任何优化的蛮力渲染完全不是问题。但是，归根结底，还是取决于语言。所以，我们不会在 C# 中构建《Doom》风格的游戏，但我们将创建一款极其有趣的角色扮演游戏！

如果我们想制作像 *World of Warcraft* 这样的游戏呢？你 *可以* 使用 C# 和 Managed DirectX（现已过时，被 XNA Game Studio 取代）来创建一个规模较小、野心不那么大的 *WoW* 版本，但我们无法使用基于窗体的图形进行那种 3D 渲染。游戏中最具挑战性的方面是服务器，而在 WoW 的情况下，既不是单一服务器，甚至也不是一堆服务器；而是世界各地多个地理位置有成排成排、数百台服务器的机架。因此，虽然从技术上讲可以和你来自澳大利亚的朋友一起玩 WoW（通过登录同一区域），但带宽很可能会成为挑战。限制与延迟或滞后有关，这是由于将数据包发送到世界各地所需的跳数造成的。在像 WoW 这样的游戏中，你需要一个快速的互联网连接，且延迟问题非常少，才能使游戏体验逼真。

我相信你在某些游戏中都体验过罕见而幽默的“幻灯片效果”，此时服务器负载过重，无法跟上，导致玩家在数秒内无法收到服务器更新，直到服务器能够赶上。这主要发生在许多玩家以高延迟连接时，导致连接滞后。当人数足够多时，这会导致游戏卡顿或进入“幻灯片模式”。（这个短语源于玩家的频繁感叹，效果类似于“我今天正在欣赏幻灯片！”，在宽带普及之前的调制解调器鼎盛时期更为常见。）尽管暴雪每月从玩家费用中赚取数百万美元，但该公司在互联网带宽上花费数百万美元，才使游戏得以实现。

## 关于编程语言

那么，使用基于窗体的 Visual C# 构建的游戏需要什么样的硬件才能运行呢？基本上，我们说的是运行目前商店货架上几乎任何游戏所需的同类游戏硬件，但我们可以使用较低端的个人电脑，因为我们不会调用任何 3D 渲染设备。考虑一下典型的 NHRA 拖拉赛车。它通常只能在四分之一英里赛道上跑几个来回，发动机就需要重建。它大约可以在四秒内完成，但只能跑一次。另一方面，你的普通家庭轿车或小型货车大约需要 20 秒才能达到 1,320 英尺的标志，而跑车大约需要 12 秒。但是，易用性、多功能性、燃油里程等等呢？你不能确切地把儿童安全座椅绑在拖拉赛车上去看医生。虽然你可能会快很多到达那里，但该死的车几乎无法左右转弯，更不用说在交通中行驶了。那我们用一辆更现实的赛车作为例子怎么样：NASCAR 赛车。在这里，我们有更多的通用性，动力潜力依然惊人。但没有前大灯、尾灯，也没有空调或消声器等现代便利设施。你知道没有消声器的汽车声音有多大吗？你甚至不需要赛车发动机就能让自己耳聋。无论如何，典型的 NASCAR 车辆疯狂地快，但非常不灵活且容易出错，无法承受城市停走交通的折磨。

C++ 也是如此；它速度极快且功能强大，但非常脆弱。我写了大量的 C++ 代码。我大约有 15 年的该语言经验。即便如此，我仍然会花好几个小时试图找出 C++ 程序中的语法错误。这种情况时常发生！这是理解这种语言所必须具备的一部分。但如果你给予它应有的尊重，理解其强大，并尽量不感到沮丧，那么你就会一点一点地取得进展，将游戏最底层的特性封装在一层保护类中，再加一层，如此反复，直到你拥有一个行为良好、无错误的程序。Windows 本身——是的，操作系统——就是用 C++ 编写的。当你使用 C++ 处理 DirectX SDK 时，你实际上是在处理 Windows 操作系统的内部，并可以修改 Windows.h 源代码文件。

这里有一个会让你大吃一惊的事实：Visual C# 是用 C++ 语言创建的！（从技术上讲，我们说的是 Visual Studio。）奇怪，不是吗？我指的是编译器、编辑器等等。我曾写过另一个面向初学者的游戏编程工具 DarkBASIC Professional，由 The Game Creators ([The Game Creators](www.thegamecreators.com)) 开发，这个工具（连同其 DirectX 游戏引擎）也是用 C++ 创建的。甚至最新版本的 Visual C++ 也是用之前版本的 Visual C++ 创建的。如果你仔细想想，这确实有点让人困惑。

构建现代第一人称射击（FPS）游戏需要的远不止渲染多边形。你必须编写加载 BSP 关卡的代码、加载分层网格的代码、用于带光照和特效渲染网格的着色器代码、加载和播放音效及音乐的代码，而这仅仅是技术层面。你还必须考虑游戏的设计，因为一个仅仅看起来酷的游戏如果没有好的故事，也谈不上多么出色，而这就是设计师的用武之地。《Quake II》背后并没有太多设计，实际上在我看来，id Software 似乎是在游戏差不多完成后才匆匆添加了故事。但我们说的是一家世界闻名的游戏工作室，而不是“<插入你的名字> 工作室”。

## 让你的创造力飞翔

不过，重要的是要意识到，跳出思维定式并提出前所未有的创意，只是创造优秀游戏的第一步。但在你能够发挥创造力之前，必须先理解技术！你必须具备实现它的技术知识。在视频游戏领域，这意味着你必须是一名熟练的程序员。如果你刚刚起步，那么这本书非常合适，因为 Visual C# 让你可以练习一些游戏想法，而不会被一门困难的编程语言（如 C++）过分拖累。这些语言往往会消耗你所有的时间，让你的大脑麻木，无法进行创造性思考。编写健壮的代码往往会对人产生这种影响，这就是为什么从一门不太困难的语言（如 C#）开始是一项巨大的帮助。

## 提示

> 你不需要是 C++ 程序员才能写出一款杀手级游戏！只需要优秀的美术、一个好故事和写得好的代码。你不需要编写带有复杂算法的花哨代码；你只需坚持到底并完成游戏。这才是真正的关键——这也是游戏行业专业人士在候选人身上寻找的东西。

## 关于创造力、天赋和辛勤工作

我看到一些使用 DarkBASIC 创建的高质量游戏。读完本书后，我鼓励你考虑《DarkBASIC Pro 游戏编程，第二版》（Course Technology，2006）。一旦你掌握了 C# 语言并用它编写了几款游戏，也许那时你就会有一些经验来支持学习 C++。我曾将一些游戏从 Visual C# 移植到 C++/DirectX，再到 DarkBASIC，然后到 Java。事实上，本书开发的平铺滚动引擎曾在那本 DarkBASIC 书中介绍；参见第 15 章，“2D 游戏世界：关卡编辑和平铺滚动”。至于 C++ 代码，参见《游戏编程入门，第三版》中的第 10 章，“滚动背景”。进一步学习的另一个明显选择是 XNA Game Studio，它允许你使用我们在这里使用的 C# 语言为 Xbox 360 编写游戏！源代码非常



当你理解其背后的概念时，各种语言之间都很相似。你将在本书中学习的分层平铺滚动构成了用其他语言创建的几款游戏的基础，现在我们将再次将其从上一版的托管DirectX版本移植到本版的Windows Forms和GDI+。记住，关键在于概念！

作为一名初出茅庐的游戏程序员，你应当努力追求的是对这些概念的理解，而做到这一点的最佳方式就是使用你最喜欢的语言编写游戏。信不信由你，我最初是使用Microsoft Basic入门编程的，它随大多数早期PC行业计算机附带（例如Apple II、Commodore PET和IBM PC）。如果你对学习传统BASIC感兴趣，请访问www.qb64.net查看QB64——它可以编译和运行所有可追溯到1960年代的旧BASIC代码（带行号），以及1990年代更现代的QuickBasic和QBasic代码。QB64通过OpenGL具备图形功能！

我不得不说，技术编程语言技能与你的创造力同等重要。我认识一些非常有才华的程序员，他们骨子里一点创造力都没有，所以如果没有别人先给他们提供想法，他们就无法做出任何独特而有趣的东西。成为这样的人也没关系——编程非常非常出色，但不太有创造力——因为你可以随时从其他游戏和电影等事物中借用想法，并将想法交给游戏设计师或另一个需要你技术技能的人。你是技术型还是创意型并不重要，因为你真的需要学习你能学到的一切。想想你在学校最喜欢的科目，或者最喜欢的电影，并始终问自己这个问题：我能把它做成游戏吗？

## 没有上限

你知道吗，你可以为Xbox 360编写自己的游戏？Microsoft免费提供XNA Game Studio 4.0，它使用Visual C# 2010 Express作为编译器。支付年度会员费后，你可以直接在零售版Xbox 360上开发游戏，并将你的XNA游戏上传到Xbox Live Arcade上的特殊“开发者”区域，使用Microsoft Points出售你的游戏（许可方式类似于网络游戏网站）。最棒的是，你可以直接在零售版Xbox 360上调试代码。

你无需将创意局限于你*认为*可能的范围。事实上，根本不要限制自己，也不要假设你*做不到*任何事情，即使你尝试过并失败了。如果你能想象出某样东西，无论它看起来多么天方夜谭，那么它都是可以构建的。这就是人类想象力的含义。儒勒·凡尔纳在19世纪末想象的东西——那些疯狂到让所有人嘲笑的想法——在不到70年后突然变成了现实。想象一下——人们乘坐马车，在泥土或鹅卵石路上行驶，某个疯狂的作家暗示人们将在月球上行走。多么疯狂，对吧？如果你生活在1890年，你可能会认为他疯了！当我们事后知晓真相（这被称为*事后诸葛亮*）时，嘲笑别人很容易，就像批评复杂汽车或计算机中的小缺陷很容易一样。（批评很容易；创造很难。你觉得为什么今天网上有这么多博客？不具创造力的人倾向于批评他们自己无法创造的东西。）

儒勒·凡尔纳描述了一艘火箭飞船，它将以巨大的力量爆炸从地球发射，将巨大的火箭从地面抬起，并将人类推入太空，以便他们能够登陆月球。这听起来耳熟能详吗？如果你曾经观看过阿波罗11号任务的视频，你会发现儒勒·凡尔纳在70年前描述发射的情景是多么令人毛骨悚然。即使在今天，助推器也使用相同的基本技术发射入轨，尽管火箭比阿波罗计划期间强大和高效得多（以至于私营公司正在涌现，计划在不久的将来开启太空旅游）。我在这里想说什么？就这一点：在尝试之前，不要假设一个大胆的想法是不可能的。我相信你听说过托马斯·爱迪生在最终制造出一个可用的灯泡之前制造了多少个失败的灯泡。我发现，制作一款出色游戏的最佳方法之一，就是将其基于我自己最喜欢的主题之一——我非常熟悉的东西！这使得构建游戏变得容易，因为实际上不需要设计文档。

## 学习行业技巧

技术最精湛的程序员通常是那些最具创造力的人的模仿者。从这个角度看，人们仍然在模仿John Carmack（id Software的创始人）的工作，他继续不断推出令人难以置信的游戏引擎。绝大多数游戏开发者都在努力跟上或屈服于Carmack的天才，最终付费使用他最新的游戏引擎。Carmack是少数几位同时拥有无与伦比的技术技能和惊人创造力的人之一。虽然他天生具有天赋，但他纯粹通过努力工作学习了技术技能，在键盘前投入了难以置信的数小时，进行实验、调整和尝试新事物，日复一日，月复一月，年复一年……他至今仍在继续。

如果你的全部目的只是在学习如何编写自己的游戏时玩得开心，并且并没有真正想要成为大师的愿望，那完全没问题！我就是那种人。我喜欢为自己和他人的乐趣而编写游戏，我并不真的在乎我的最新游戏是否好（因为在大多数情况下，我并不试图出售它们）。如果你将游戏开发视为一种爱好，那么重点就是玩得开心。如果你想认真对待，去游戏开发学院学习，然后找一份专业游戏开发者的工作，你可能会对这个主题更加认真。仅仅将此视为一种爱好也有好处：没有截止日期或压力，并且有自由做你想做的事情。你是否一直想要创建你自己的角色扮演游戏（或另一种类型的游戏），并决定自学如何做到这一点？太棒了！事实上，这在很大程度上就是本书所采取的方向。如果你的目标是以此为生，那么我祝你一切顺利；本书可能是你通往那个梦想道路上的第一块垫脚石。

因此，当我建议你跳出思维定式时，我是在劝你尽量不要陷入“老一套”的心态，去创造又一个MOD（使用类似于*战地*的游戏引擎），或者另一个*俄罗斯方块*克隆版，或者另一个*打砖块*版本。这些极佳的学习经验非常普遍，因为后两种类型的游戏易于制作，并展示了游戏编程中的重要概念。另一方面，游戏引擎MOD则是一个完全不同的问题；大多数MOD需要很少或不需要编程。它们只是带有新3D模型和游戏关卡以匹配新主题的转换（例如*沙漠风暴*[一个*战地1942* MOD]和*反恐精英*[一个*半条命* MOD]）。试着想出一些完全原创的游戏想法并开发它们；无论游戏概念多么简单，如果它是一个全新的想法，那么它可能会很有趣！当然，趣味性完全取决于你，游戏的设计师和程序员。

## 了解地下城爬行者

本书只构建一个游戏来教授游戏编程主题，并总体展示每章中的主题如何在实际游戏中应用。替代方案是完全放弃示例游戏，或者仅使用小示例游戏或图形演示来解释如何应用新主题。小演示和小游戏为各个主题提供了良好的示例，但一个完整的游戏将让你更好地掌握“大局”。我们将要构建的这个游戏基于滚动游戏世界和带有现成免版税艺术作品的动画精灵，感谢Reiner Prokein（www.reinerstileset.de）提供。图1.3展示了游戏在你完成本书最后一章时的样子。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_32_0.png)

图1.3 地下城爬行者是你在本书中从头开始创建的游戏。





## 构建角色扮演游戏

我选择为这本书创建一个完整的 RPG，因为没有其他主题能像真正的 RPG 那样深入探索游戏编程的深度，后者具备你期望的该类型游戏的所有功能。由于我来自老派游戏阵营，我仍然喜爱 Ultima VII: The Black Gate 等经典作品。有一个名为 Exult Ultima7 Engine 的开源引擎（如图 1.4 所示），它使用原版 Ultima VII 的美术资源和数据文件，重现了游戏玩法，并包含完整的游戏编辑器。从 http://exult.sourceforge.net 下载并试玩。

我的第二选择是一款基于 Star Trek 的游戏，但将电视节目作为游戏基础时存在明显的版权问题。如果你真的热爱某个主题，比如 Star Trek，我鼓励你大胆去写一款关于该主题的游戏，然后送给你的朋友。学习

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_33_0.png)

图 1.4 Exult Ultima7 Engine。（此处显示 Linux 版本。）

当你开发一款自己真正喜爱、且具有丰富内涵、周围环绕着庞大背景故事的主题游戏时，学习体验会得到提升。我们将作为整体学习体验构建的 RPG 名为 Dungeon Crawler，背景设定在中世纪的爱尔兰，并以古老的凯尔特历史和神话作为游戏的背景素材。我们将在每个新章节中学习重要的新技能，同时构建这款游戏。

## 地下城

我们 Dungeon Crawler 游戏中的故事不仅仅包含你在某些 RPG 中可能遇到的奇幻生物（吸血鬼、骷髅、狼人、巨蛇、巨蜘蛛、巨龙等等）——会有一些这样的生物，以使游戏玩法尽可能有趣且引人入胜。还可能有一些人类角色可以与之战斗，也可以作为 NPC 与之互动——即“出生城镇”中的商人，你可以去那里出售战利品并购买新装备。图 1.5 展示了我们可用于游戏的一些怪物精灵图，由 Reiner Prokein 提供。虽然在大多数 RPG 中杀死奇幻角色非常有趣，Dungeon Crawler 也有大量可供战斗的生物，但这款游戏还包含一些玩家将遇到的人类角色。

### 注记

> 此处展示的 Dungeon Crawler 游戏图片由 Reiner “Tiles” Prokein 创建，他免费提供这些图片，无任何附加条件。你可以在 www.reinertileset.de 浏览 Reiner 的精灵图和贴图。

## 描述玩家角色

最强大的 RPG 通常允许玩家创建自定义角色进行游戏，尽管近年来这一做法已让位于像 Baldur's Gate 这样的砍杀类游戏（这也没关系，因为它让另一类玩家接触到了

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_34_0.png)

图 1.5 我们游戏可用的怪物精灵图集。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_35_0.png)

图 1.6 Baldur's Gate。

RPG 的乐趣，并让那些通常不会玩 RPG 的人一窥更大的世界)。(参见图 1.6。)Baldur's Gate 当然允许你创建角色，但它不如传统 RPG 系统强大，因为它更侧重于“砍杀”类游戏。

Blizzard 的 Diablo 系列也可（有争议地）归类为类似 Baldur's Gate 系列的“砍杀”游戏。参见图 1.7。

这些游戏让你一窥在本书中有机会创建的游戏类型。当然，你可以根据自己的想象调整和修改游戏，读完本书后你将拥有做到这一点所需的技术知识。我们将逐步讲解 Dungeon Crawler 的游戏引擎，并在每个新章节中开发游戏，但带有任务和目标的完整游戏由你来完成！

我将这款游戏朝着略有不同的方向发展，并遵循现实世界场景，就像你在 Ultima 和《塞尔达传说》系列中可能遇到的那样。Dungeon Crawler 中有大量人类角色（你将在接下来的几章中了解），

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_36_0.png)

图 1.7 Diablo III。

几章)，玩家可以从多个角色职业中选择。优秀的 *非玩家角色 (NPCs)* 也能帮助玩家成功完成游戏的主线任务和支线任务。在我们的游戏中，玩家可以根据多个角色职业创建自定义角色，如图 1.8 所示。一些可能的职业包括：

| 职业 | 描述 |
|---|---|
| 战士 | 拥有强力武器和板甲的近战战士 |
| 圣骑士 | 穿戴板甲并能自我治疗的平衡型近战战士 |
| 猎人 | 穿戴皮甲的敏捷远程战士 |
| 法师 | 穿戴布甲并使用法杖的强力魔法使用者 |

### 提示

你将能够在第 10 章“创建角色和怪物”中使用角色编辑器定义自己的角色职业。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_37_0.png)

图 1.8 我们游戏可用的一些角色职业精灵图。

## 冒险游戏还是地下城爬行游戏？

在我看来，存在两种类型的经典 RPG：冒险游戏和地下城爬行游戏。典型的地下城爬行游戏由一个出生城镇或家园城镇组成，你可以在其中使用在地下城找到的宝藏来装备你的角色（购买武器、护甲等等），地下城通常由许多层组成，深入地底，常被描绘成一座被邪恶生物侵扰的金矿。该类型的标准普遍被认为是经典游戏 Rogue，如图 1.9 所示。当你杀死坏人（表示为小型 ASCII 字符，如 #、%、& 和 &）时，你的经验值会上升，并且你会找到金币。随着经验值上升，你的技能也会提升，这由你的角色等级体现。例如，20 级战士可以说可以轻松对付 5 级骷髅弓箭手，而 18 级火龙则构成严重威胁！这类游戏在概念上通常非常简单，缺乏任何严肃的故事情节或情节——因此称为地下城爬行游戏或地下城砍杀游戏。Diablo 和 Dungeon Siege 正是这类游戏的典型代表。

另一种 RPG 类型，即冒险游戏，通常发生在地表而非地下城或地下矿井中，并且通常涉及更深层的故事情节，包含用于挑战玩家的任务。这款游戏允许玩家角色获得经验、武器和特殊物品，例如护甲、护身符、魔法戒指等等。尽管冒险 RPG 的主线任务可能非常困难，但支线任务允许玩家角色达到足以击败游戏主线任务的等级。支线任务为创意游戏设计师提供了大量机会，可以插入引人入胜的故事以及与 NPC 的互动。Ultima VII 就是这类游戏的一个好示例。（这种 RPG 类型是 Visual Basic Game Programming for Teens, 3rd Edition 的重点。）

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_38_0.png)

图 1.9 Rogue 在计算机游戏的早期定义了 RPG 类型。

我们将专门为这款游戏构建一个地下城关卡编辑器，完全从零开始，从第 6 章“创建地下城编辑器”开始。后续章节将介绍其他游戏编辑器：第 10 章的角色编辑器和第 13 章的物品编辑器。

## 升级！

本章从高层次的角度向你介绍了你将在后续章节中学习的主要概念。在后续章节中，你将学习如何通过创建第一个 Visual C# 项目并深入研究基于窗体的 GDI+ 图形编程，迈出使用 Visual C# 编写游戏的第一步。本章细节不多但创意丰富，展示了 Dungeon Crawler 游戏的概貌，这是一款你在跟随本书学习过程中将要创建的 RPG。第一部分的其余章节将教你如何使用 .NET Framework 的 Graphics 命名空间绘制位图并为精灵图制作动画，并介绍 GDI+ 图形编程以及游戏所需的基础代码。





## 使用 GDI+ 绘制形状和位图

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_39_0.png)

我们现在即将开始开发地下城爬行者游戏，这是本书大部分内容的焦点！第一章应该已经让你了解游戏的目标，而本章将解释如何将图形与窗体和控件合并。我们将开始研究 .NET Framework 的图形功能，这将使构建复杂游戏成为可能。你将学习如何将控件从“窗体设计器”中分离，并在运行时创建它们。尽管未来章节将继续需要窗体和控件，但图形代码将不依赖于 PictureBox 等控件。.NET Framework 围绕 Windows 图形设备接口 (GDI) 抽象了类，以便我们可以使用 Graphics 和 Bitmap 等类结合 PictureBox 控件来创建绘图表面并在其上渲染形状。我们将只在运行时创建所需的内容。

本章将涵盖以下内容：

- 绘制线条
- 绘制矩形
- 绘制文本
- 加载位图
- 绘制位图
- 旋转和翻转位图
- 访问位图像素
- 创建可重用的框架

### 绘制线条

线条和其他矢量图形可能不太令人兴奋，但我们将使用线条绘制作为学习使用 .NET Framework 和 GDI+ 进行图形编程的起点。我们将介绍的图形代码产生的结果如图 2.1 所示。

### PictureBox 是我们的朋友

在本章中，我们将只查看使用 PictureBox 控件的 Image 属性进行 2D 图形编程特有的功能。PictureBox 可以手动添加到窗体中，但使用全局 PictureBox 控件并在 Form1_Load 函数中在运行时创建它更容易。事实上，我们还将在代码中配置窗体，因此不需要手动编辑属性。你在窗体设计器的属性窗口中看到的任何属性都可以在代码中修改——在代码中这样做更容易。因此，在 public partial class Form1 的全局变量部分，让我们添加一些变量，包括一个 PictureBox 控件：

```
PictureBox pb;
Timer timer;
Random rand;
```

在 Form1_Load 中，我们将创建这个新的 PictureBox 并将其添加到窗体。Parent 属性用于将控件附加到 Form1（使用 this 关键字引用——它指当前窗体）。DockStyle.Fill 导致 PictureBox 填充整个窗体，因此我们可以设置窗体的大小，PictureBox 会随之调整大小。

```
pb = new PictureBox();
pb.Parent = this;
pb.Dock = DockStyle.Fill;
pb.BackColor = Color.Black;
```

在 Form1_Load 中工作时，我们直接设置窗体的属性。同样，这是在代码中完成的，虽然也可以使用窗体设计器中的属性窗口来完成。

```
//set up the form
this.Text = "Line Drawing Demo";
this.FormBorderStyle = System.Windows.Forms.FormBorderStyle.FixedSingle;
this.MaximizeBox = false;
this.Size = new Size(600, 500);
//create random generator
rand = new Random();
```

### 表面和设备

回到代码顶部的全局变量部分，我们需要两个新对象：一个 Bitmap 和一个 Graphics 对象。

```
Bitmap surface;
Graphics device;
```

Bitmap 表示一个绘图表面，实际上只是指向内存中数据的指针。使用 Graphics 对象绘制内容（到 PictureBox.Image）后，我们将 Bitmap 变量（也是一个指针）设置为等于 PictureBox.Image，然后该 Bitmap 可以被视为一个独立的表面——可以将其复制到其他位置、保存到文件等。Bitmap 应与 PictureBox 控件具有相同的尺寸创建。

此代码放在 Form1_Load 中：

```
//create graphics device
surface = new Bitmap(this.Size.Width, this.Size.Height);
pb.Image = surface;
device = Graphics.FromImage(surface);
```

Graphics.DrawLine() 函数有多个版本，使用各种参数变体，包括 Points、基于 float 和 int 的 X,Y 坐标以及绘图模式。我使用的版本将使用定义所需颜色和线宽的 Pen。drawLine() 函数创建一个具有随机颜色和随机线宽的笔，以及两个适合窗体尺寸的随机端点。在调用 DrawLine() 后，PictureBox.Image 会被刷新。

```
public void drawLine()
{
    //make a random color
    int A = rand.Next(0, 255);
    int R = rand.Next(0, 255);
    int G = rand.Next(0, 255);
    int B = rand.Next(0, 255);
    Color color = Color.FromArgb(A, R, G, B);
    //make pen out of color
    int width = rand.Next(2, 8);
    Pen pen = new Pen(color, width);
    //random line ends
    int x1 = rand.Next(1, this.Size.Width);
    int y1 = rand.Next(1, this.Size.Height);
    int x2 = rand.Next(1, this.Size.Width);
    int y2 = rand.Next(1, this.Size.Height);
    //draw the line
    device.DrawLine(pen, x1, y1, x2, y2);
    //refresh the drawing surface
    pb.Image = surface;
}
```

### 使用计时器

我们甚至可以在不使用窗体设计器的情况下在代码中创建一个 Timer。只需多一步，新的 Timer 就会像往常一样工作——在设置其属性时，我们需要创建一个事件处理程序。

Timer timer：

```
//set up the timer
timer = new Timer();
timer.Interval = 20;
timer.Enabled = true;
timer.Tick += new System.EventHandler(TimerTick);
```

创建新的事件处理程序后，它就会对 Visual C# 的事件处理程序系统“可见”，并且即使我们自己编写函数（而不是让 Visual C# 为我们生成），也可以将其用作事件触发器。在此示例中，我希望 drawLine() 函数每 20 毫秒运行一次，即每秒 50 帧（50 Hz）。

```
public void TimerTick(object source, EventArgs e)
{
    drawLine();
}
```

最后一点：完成程序中创建的对象后，我们应该释放内存。Visual C#（或者更具体地说，运行时）在大多数情况下会自动释放对象，但释放你使用的内存是一种良好的编程习惯。最好在 Form1_FormClosed 事件中完成此操作。在某个阶段，在代码中管理一切会变得太困难；像这样的某些事件最好交给窗体属性中的事件处理程序。要打开事件，在设计视图中打开 Form1.cs，然后在属性窗口中单击事件按钮（看起来像一个闪电形状）。你将看到所有事件，如图 2.2 所示。我不会说释放内存至关重要，但这是个好主意。

```
private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    device.Dispose();
    surface.Dispose();
    timer.Dispose();
}
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_44_0.png)

图 2.2 窗体事件列表。

### 绘制矩形

一旦我们有了绘制线条的框架，就可以通过对代码进行一些小更改来绘制许多其他矢量图形。其中一种形状是矩形，我们将在下一节中介绍。图 2.3 显示了结果。

作为参考，我们将浏览整个代码清单（仍然相当简短）。首先是全局变量、初始化程序的 Form1_Load 以及释放内存的 Form1_FormClosed。

```
using System;
using System.Drawing;
using System.Windows.Forms;

public partial class Form1 : Form
{
    PictureBox pb;
    Timer timer;
    Bitmap surface;
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_45_0.png)

图 2.3 使用 GDI+ 绘制矩形。

```
    Graphics device;
    Random rand;

    public Form1()
    {
        InitializeComponent();
    }

    private void Form1_Load(object sender, EventArgs e)
    {
        // set up the form
        this.Text = "Rectangle Drawing Demo";
        this.FormBorderStyle = System.Windows.Forms.FormBorderStyle.FixedSingle;
        this.MaximizeBox = false;
        this.Size = new Size(600, 500);
        //create a new picturebox
        pb = new PictureBox();
    }
```



```
pb.Parent = this;
pb.Dock = DockStyle.Fill;
pb.BackColor = Color.Black;
// create graphics device
surface = new Bitmap(this.Size.Width, this.Size.Height);
pb.Image = surface;
device = Graphics.FromImage(surface);
// create random generator
rand = new Random();
// set up the timer
timer = new Timer();
timer.Interval = 20;
timer.Enabled = true;
timer.Tick += new EventHandler(timer_Tick);
}
```

```
private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    device.Dispose();
    surface.Dispose();
    timer.Dispose();
}
```

最后，我们有 timer_Tick 事件和 drawRect() 函数，它执行矩形形状的实际光栅化。同样，Graphics.DrawRectangle() 函数有多个版本，我只是选择了最简单的一个，但还有其他版本允许你使用 Point 来表示坐标，而不是单独的 X 和 Y 值。

```
private void drawRect()
{
    //make a random color
    int A = rand.Next(0, 255);
    int R = rand.Next(0, 255);
    int G = rand.Next(0, 255);
    int B = rand.Next(0, 255);
    Color color = Color.FromArgb(A, R, G, B);

    //make pen out of color
    int width = rand.Next(2, 8);
    Pen pen = new Pen(color, width);

//random line ends
int x = rand.Next(1, this.Size.Width - 50);
int y = rand.Next(1, this.Size.Height - 50);
Rectangle rect = new Rectangle(x, y, 50, 50);

// draw the Rectangle
device.DrawRectangle(pen, rect);

//refresh the drawing surface
pb.Image = surface;
}

private void timer_Tick(object source, EventArgs e)
{
    drawRect();
}
}
```

## 绘制文本

我们需要使用任何想要的字体在游戏屏幕上绘制文本，Graphics 类也通过 DrawString() 函数提供了此功能。该函数有多个版本，参数各不相同，但我们将使用最简单的版本，只需要一个 String（我们要打印的单词）、一个自定义 Font 对象、颜色以及坐标。图 2.4 显示了此示例程序的结果。

```
using System;
using System.Drawing;
using System.Windows.Forms;
public partial class Form1 : Form
{
    string[] text = {
        "AVATAR!",
        "Know that Brittainia has entered into a new age of",
        "enlightenment! Know that the time has finally come",
        "for the one true Lord of Brittainia to take his place",
        "at the head of his people. Under my guidance, Brit-",
        "tania will flourish. And all of the people shall",
        "rejoice and pay homage to their new... guardian!",
        "Know that you, too, shall kneel before me, Avatar.",
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_48_0.png)

### 图 2.4 使用自定义字体和颜色打印文本。

```
"You, too, will soon acknowledge my authority. For I",
"shall be your companion... your provider... and your",
"master!", "",
"Ultima VII: The Black Gate",
"Copyright 1992 by Electronic Arts"
});

PictureBox pb;
Bitmap surface;
Graphics device;
Random rand;

public Form1()
{
    InitializeComponent();
}

private void Form1_Load(object sender, EventArgs e)
{
    //initialize
    this.Text = "Text Drawing Demo";
    this.FormBorderStyle = System.Windows.Forms.FormBorderStyle.
        FixedSingle;
    this.MaximizeBox = false;
    this.Size = new Size(600, 500);
    rand = new Random();

    //create a new picturebox
    pb = new PictureBox();
    pb.Parent = this;
    pb.Dock = DockStyle.Fill;
    pb.BackColor = Color.Black;

    //create graphics device
    surface = new Bitmap(this.Size.Width, this.Size.Height);
    pb.Image = surface;
    device = Graphics.FromImage(surface);

    //make a new font
    Font font = new Font("Times New Roman", 26, FontStyle.Regular,
        GraphicsUnit.Pixel);

    //draw the text
    for (int n = 0; n < text.Length; n++)
    {
        device.DrawString(text[n], font, Brushes.Red, 10, 10 + n*28);
    }

    //refresh the drawing surface
    pb.Image = surface;
}

private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    device.Dispose();
    surface.Dispose();
}
}
```

除了线条、矩形和文本之外，Graphics 类还可以绘制其他形状。现在你已有基础，试着修改程序以使用以下任一函数：

- DrawArc
- DrawBezier
- DrawCurve
- DrawEllipse
- DrawPie
- DrawPolygon

## 技巧

为了简化此 C# 项目中的代码，我删除了 Visual C# 自动添加到新项目中的默认命名空间。在包含许多源代码文件和库的大型项目中，我们希望使用命名空间，但对于像这样简单的示例，可以跳过命名空间。

## 解析位图

学习如何绘制位图是创建 2D 游戏（如我们即将开发的地牢爬行者游戏）的第一步。当我们能够绘制一张位图时，就可以通过按时间序列逐帧绘制来扩展到动画——就这样，精灵动画便成为现实！我们将在第 3 章中专注于精灵动画，现在先学习位图绘制的基础知识作为先决条件。

借用本章前面学到的代码，Bitmap 对象、PictureBox 和 Graphics 对象协同工作，代表一个能够绘制矢量图形和位图的渲染设备。再次作为参考，我们需要声明两个变量：

```
Bitmap surface;
Graphics device;
```

然后，假设我们有一个名为 pictureBox1 的 PictureBox 控件，创建这些对象。PictureBox 控件可以在运行时创建，也可以手动添加到窗体中。

```
surface = new Bitmap(this.Size.Width, this.Size.Height);
pictureBox1.Image = surface;
device = Graphics.FromImage(surface);
```

因此，我们已经了解了这段启动代码，但——为了打好基础——这是从渲染设备绘制位图所需的前期内容。

### 加载位图文件

我们可以在 C# 中使用 Bitmap 类加载位图。但是（不幸的是！）没有 Bitmap.Load() 函数，因此我们必须在创建对象时通过传递位图文件名来使用构造函数。

```
Bitmap bmp;
bmp = new Bitmap("image.bmp");
```

### 定义

构造函数是类函数（也称为方法），在对象首次创建时运行。类变量（也称为属性）在此处初始化。析构函数是类函数，在对象被销毁时运行：通过 object.Dispose() 或 object = null。

虽然这两种方法都有效，并且我们甚至可以传递字符串而不是硬编码文件名，但存在非常严重的错误处理问题：如果文件不存在，异常错误会导致程序崩溃。文件缺失相当常见（通常是因为文件在错误的文件夹中），我们希望显示友好的错误消息，而不是眼睁睁看着程序崩溃。解决方案是将位图加载代码包装在 try...catch 块中。下面是一个示例：

```
try
{
    bmp = new Bitmap(filename);
}
catch (Exception ex) {}
```

如果文件丢失或读取文件时发生其他错误，此代码不会崩溃。因此，让我们将其封装为一个可重用的函数：如果文件存在则返回 Bitmap，如果失败则返回 Nothing（null）。一个注意事项：请务必在程序结束时释放位图占用的内存。

```
public Bitmap LoadBitmap(string filename)
{
Bitmap bmp = null;
try
{
    bmp = new Bitmap(filename);
}
catch (Exception) {}
return bmp;
}
```

如果文件不存在，LoadBitmap() 将返回 Nothing 作为对象指针，而不是因异常错误而崩溃。这是一个非常实用的小函数！它还展示了代码复用和自定义的强大功能——无论 SDK 或库中缺少什么功能，我们都可以自己编写。有人甚至可能会编写自己的新 Bitmap 包装器类（例如 CBitmap?），并添加一个 Load() 函数。你可以使用我们迄今为止使用的少量代码轻松自行完成。不过，我将跳过此步骤，并在第 3 章介绍 Sprite 类时添加位图加载功能。

> **提示**
>
> 为了确保在程序结束时正确释放创建的对象，我建议将 Form1_FormClosed() 函数放在源代码顶部，紧跟在变量声明之后，这样可以快速轻松地编写释放对象所需的代码。始终将创建/删除代码成对编写，以避免内存泄漏！

## 绘制位图

Graphics.DrawImage() 函数有多个版本；备用版本在“OOP 术语”中称为重载函数。该函数的最简单版本只需要一个 Bitmap 或 Image 参数，然后是 X 和 Y 位置。例如，这一行

```
device.DrawImage(bmp, 0, 0);
```

将在位置 0,0 处绘制位图 bmp。图 2.5 显示了一个示例。

我们可以选择使用将 X 和 Y 坐标合并为一个对象的 Point，或使用浮点型 Single 变量。还有缩放功能，可以调整图像大小。通过传递额外的宽度和高度



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_53_0.png)

图 2.5
从位图文件加载并绘制图像。

参数，我们可以为图像定义新的目标大小。图 2.6 显示了另一个示例，添加了这一行，它绘制了缩小到更小尺寸的位图的另一份副本。

```
device.DrawImage(planet, 400, 10, 64, 64);
```

## 旋转和翻转位图

Bitmap 类提供了一些辅助函数来操作图像及其单个像素。Bitmap.RotateFlip() 函数会以 90 度递增（90、180 和 270 度）旋转位图，并可以垂直、水平或同时翻转位图。下面是一个将位图旋转 90 度的示例：

```
planet.RotateFlip(RotateFlipType.Rotate90FlipNone);
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_54_0.png)

图 2.6 绘制缩放后的位图。

RotateFlipType 选项如下：

- Rotate180FlipNone
- Rotate180FlipX
- Rotate180FlipXY
- Rotate180FlipY
- Rotate270FlipNone
- Rotate270FlipX
- Rotate270FlipXY
- Rotate270FlipY
- Rotate90FlipNone
- Rotate90FlipX
- Rotate90FlipXY
- Rotate90FlipY

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_55_0.png)

图 2.7
旋转和翻转位图。

- RotateNoneFlipX
- RotateNoneFlipXY
- RotateNoneFlipY

位图绘制演示在窗体上有几个按钮，让你以各种方式探索旋转和翻转位图，如图 2.7 所示。除了调用 RotateFlip() 之外，我们还需要像往常一样重新绘制图像并刷新 PictureBox：

```
image.RotateFlip(RotateFlipType.Rotate180FlipNone);
device.DrawImage(planet, 0, 0);
pictureBox1.Image = surface;
```

## 访问位图像素

我们还可以直接使用 Bitmap 类中的函数来检查和修改位图的像素缓冲区。Bitmap.GetPixel() 函数获取给定 X,Y 坐标处的位图像素，并将其作为 Color 变量返回。同样，Bitmap.SetPixel() 会更改给定坐标处像素的颜色。下面的示例读取 planet 位图中的每个像素，并通过将颜色的红色和蓝色分量设置为零将其更改为绿色，这样就只剩下绿色了。图 2.8 显示了修改像素后的位图绘制演示——虽然不太有趣，但很好地展示了你可以用此功能做什么。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_56_0.png)

图 2.8
修改位图中像素的颜色值。

```
for (int x = 0; x < image.Width - 1; x++)
{
    for (int y = 0; y < image.Height - 1; y++)
    {
        Color pixelColor = image.GetPixel(x, y);
        Color newColor = Color.FromArgb(0, pixelColor.G, 0);
        image.SetPixel(x, y, newColor);
    }
}
```

以下是位图绘制演示的源代码。窗体上有控件，因此你必须打开项目才能运行它；此处的源代码不像我们的一些简单示例那样构建用户界面。

```
using System;
using System.Drawing;
using System.Windows.Forms;
public partial class Form1 : Form
{
    Bitmap surface;
    Graphics device;
    Bitmap image;

    public Form1()
    {
        InitializeComponent();
    }

    private void Form1_Load(object sender, EventArgs e)
    {
        // set up the form
        this.Text = "Bitmap Drawing Demo";
        this.FormBorderStyle = System.Windows.Forms.FormBorderStyle.
            FixedSingle;
        this.MaximizeBox = false;
        //create graphics device
        surface = new Bitmap(this.Size.Width, this.Size.Height);
        pictureBox1.Image = surface;

        device = Graphics.FromImage(surface);
        //load the bitmap
        image = LoadBitmap("skellyarcher.png");
        //draw the bitmap
        device.DrawImage(image, 0, 0);
    }

    public Bitmap LoadBitmap(string filename)
    {
        Bitmap bmp = null;
        try
        {
            bmp = new Bitmap(filename);
        }
        catch (Exception ex) { }
        return bmp;
    }

    private void Form1_FormClosed(object sender, FormClosedEventArgs e)
    {
        device.Dispose();
        surface.Dispose();
        image.Dispose();
    }

    private void button9_Click(object sender, EventArgs e)
    {
        image.RotateFlip(RotateFlipType.Rotate90FlipNone);
        device.DrawImage(image, 0, 0);
        pictureBox1.Image = surface;
    }

    private void button10_Click(object sender, EventArgs e)
    {
        image.RotateFlip(RotateFlipType.Rotate180FlipNone);
        device.DrawImage(image, 0, 0);
        pictureBox1.Image = surface;
    }

    private void button11_Click(object sender, EventArgs e)
    {
        image.RotateFlip(RotateFlipType.Rotate270FlipNone);
        device.DrawImage(image, 0, 0);
        pictureBox1.Image = surface;
    }

    private void button12_Click(object sender, EventArgs e)
    {
        image.RotateFlip(RotateFlipType.RotateNoneFlipX);
        device.DrawImage(image, 0, 0);
        pictureBox1.Image = surface;
    }

    private void button3_Click(object sender, EventArgs e)
    {
        image.RotateFlip(RotateFlipType.RotateNoneFlipY);
        device.DrawImage(image, 0, 0);
        pictureBox1.Image = surface;
    }

    private void button4_Click(object sender, EventArgs e)
    {
        image.RotateFlip(RotateFlipType.RotateNoneFlipXY);
        device.DrawImage(image, 0, 0);
        pictureBox1.Image = surface;
    }

    private void button5_Click(object sender, EventArgs e)
    {
        Color white = Color.FromArgb(255, 255, 255);
        Color black = Color.FromArgb(0, 0, 0);
        for (int x = 0; x < image.Width - 1; x++)
        {
            for (int y = 0; y < image.Height - 1; y++)
            {
                if (image.GetPixel(x, y) == white)
                    image.SetPixel(x, y, black);
            }
        }
        device.DrawImage(image, 0, 0);
        pictureBox1.Image = surface;
    }

    private void button6_Click(object sender, EventArgs e)
    {
        for (int x = 0; x < image.Width - 1; x++)
        {
            for (int y = 0; y < image.Height - 1; y++)
            {
                Color pixelColor = image.GetPixel(x, y);
                Color newColor = Color.FromArgb(0, pixelColor.G, 0);
                image.SetPixel(x, y, newColor);
            }
        }
        device.DrawImage(image, 0, 0);
        pictureBox1.Image = surface;
    }
}
```

## 创建可复用框架

现在我们有足够的代码，可以开始为未来的 C# 项目构建游戏框架了。框架的目的是处理重复代码。任何经常需要的变量和函数都可以移到 Game 类中作为属性和方法，这样既方便又易于访问。首先，我们将创建一个名为 Game.cs 的新源代码文件，其中将包含 Game 类的源代码。然后，我们将此 Game.cs 文件复制到创建的任何新项目文件夹中，并将其添加到该项目。目标是简化创建新游戏项目的整个过程，并使我们的大部分 C# 游戏代码可复用。让我们开始吧：

```
using System;
using System.Drawing;
using System.Diagnostics;
using System.Windows;
using System.Windows.Forms;

public class Game
{
    private Graphics p_device;
    private Bitmap p_surface;
    private PictureBox p_pb;
    private Form p_frm;
```

你可能从之前的示例中认出了这些类属性中的前三个。它们的名称前面带有 p_，因此一眼就能看出它们是类中的私有变量（与函数中的参数相对）。第四个属性 p_frm 是对项目主窗体的引用，将在创建对象时设置。是的，我们的 Game 类甚至会自定义其窗体，因此我们只需将窗体提供给类即可，无需做更多事情。

### 提示

类是在源代码中编写的蓝图，用于定义对象在运行时应如何行为。正如对象在编译时（即编辑源代码和构建项目时）不存在一样，类在运行时也不存在。对象是根据类蓝图创建的。

### Game 类构造函数

构造函数是类实例化为对象时运行的第一个方法。我们可以向构造函数添加参数，以便在运行时向对象发送信息——例如窗体、文件名或任何你想要的重要内容。

### 定义

实例化是根据类中指定的蓝图创建对象的过程。发生这种情况时，会创建对象并运行构造函数方法。同样，当对象被销毁时，析构函数方法会运行。这些方法在类中定义。

以下是 Game 类的构造函数。这只是一个早期版本，随着时间的推移会添加更多代码。如你所见，这不是新代码，只是我们之前见过的用于创建在 PictureBox 上进行渲染所需的 Graphics 和 Bitmap 对象的代码。顺便说一句，PictureBox 是由该函数在运行时创建并设置为填充整个窗体（Dock = DockStyle.Fill）。为了澄清这些对象的用途，Graphics 变量被称为 p_device——虽然在技术上不完全正确，但它足够传达用途。为了帮助说明构造函数何时运行，会弹出一个临时消息框，你在理解其作用后可以随意将其删除。

```
public Game(Form1 frm, int width, int height)
{
    Trace.WriteLine("Game class constructor");
    //set form properties
    p_frm = frm;
    p_frm.FormBorderStyle = FormBorderStyle.FixedSingle;
    p_frm.MaximizeBox = false;
    p_frm.Size = new Size(width, height);

    //create a picturebox
    p_pb = new PictureBox();
}
```





p_pb.Parent = p_frm;
p_pb.Dock = DockStyle.Fill;
p_pb.BackColor = Color.Black;

//create graphics device
p_surface = new Bitmap(p_frm.Size.Width, p_frm.Size.Height);
p_pb.Image = p_surface;
p_device = Graphics.FromImage(p_surface);
}

## 游戏类析构函数

析构方法在对象即将从内存中删除（即销毁）时会自动调用。在 C# 中，或者更具体地说，在 .NET 中，析构函数的名称是 Finalize()，但我们使用波浪号字符（~）后跟类名来创建子类析构函数。因此，如果我们的类名是 Game，那么析构函数将是 ~Game()。在此方法中，我们再次使用 System.Diagnostics.Trace.WriteLine() 向输出控制台发送消息。随时可以使用 Trace 查看调试信息，因为它会发送到输出窗口。请注意，p_frm 未被释放——请不要动它，因为它只是对实际窗体的引用。

```
~Game()
{
    Trace.WriteLine("Game class destructor");
    p_device.Dispose();
    p_surface.Dispose();
    p_pb.Dispose();
}
```

## 位图加载

我们为 Game 类编写的第一个可重用方法是 LoadBitmap：

```
public Bitmap LoadBitmap(string filename)
{
    Bitmap bmp = null;
    try
    {
        bmp = new Bitmap(filename);
    }
    catch (Exception ex) { }
    return bmp;
}
```

## 游戏更新

在这个早期阶段，我们可能不需要 Update() 函数，但这里提供它作为一个选项，以便您在“设备”上发生绘图时随时用来更新 PictureBox。随着时间的推移，这个函数将被扩展，做的远比目前显示的那一行寒酸代码要多得多。这里还展示了一个名为 Device 的属性。属性允许我们编写看起来就像是在使用简单类属性（如 p_device）的代码，而实际上正在发生函数调用。

```
public Graphics Device
{
    get { return p_device; }
}

public void Update()
{
    //refresh the drawing surface
    p_pb.Image = p_surface;
}
```

例如，如果我们想获取 Device 属性返回的值，可以这样做：

```
Graphics G = game.Device;
```

请注意，我在 Device 末尾没有加括号。这是因为它不被视为方法，尽管我们在返回数据之前可以对数据做些处理。属性的关键在于它的 get 和 set 成员。由于我不希望任何人从类外部修改 p_device 变量，因此我通过使用没有相应 set 成员的 get 来使该属性成为只读。如果我确实想让 p_device 可写，我会使用 set 成员。

属性非常有用，因为它们允许我们保护类中的数据！您可以通过确保更改值在允许更改之前处于有效范围内来防止对变量的更改——从这个意义上说，属性就像一个“带福利的变量”。

## 框架演示

本框架演示程序中的代码产生的输出与本章前面看到的几乎相同（绘制一颗紫色行星）。区别在于，得益于新的 Game 类，源代码 *短* 得多，短得多！请看。

```
using System;
using System.Drawing;
using System.Windows.Forms;

public partial class Form1 : Form
{
    public Game game;
    public Bitmap planet;

    public Form1()
    {
        InitializeComponent();
    }

    private void Form1_Load(object sender, EventArgs e)
    {
        // set up the form
        this.Text = "Framework Demo";

        //create game object
        game = new Game(this, 600, 500);

        // load bitmap
        planet = game.LoadBitmap("planet.bmp");
        if (planet == null)
        {
            MessageBox.Show("Error loading planet.bmp");
            Environment.Exit(0);
        }

        //draw the bitmap
        game.Device.DrawImage(planet, 10, 10);
        game.Device.DrawImage(planet, 400, 10, 100, 100);
        game.Update();
    }
    private void Form1_FormClosed(object sender, FormClosedEventArgs e)
    {
        //delete game object
        game = null;
    }
}
```

通过将可重用源代码移动到支持文件中来消除它，就像简化数学公式一样，使新公式比以前更 *强大*。任何 *不* 需要编写的代码都会提高您作为程序员的生产力。因此，请寻找每个机会来干净有效地回收代码，但不要仅为了代码重用而进行简化——请确保将属于一起的变量和函数保持在一起，不要把它们全都混在一起。

## 升级！

本章让我们能够在代码中创建渲染系统，并在运行时而非设计时创建控件，从而绕过窗体设计器。使用此技术，我们创建了一个用于渲染的 PictureBox。我们还学习了如何处理位图并以有趣的方式操作它们，这在游戏中将非常有用。我们现在已经学够了关于 2D 图形编程的知识，可以在下一章开始使用精灵了！

# 第 3 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_67_0.png)

## 精灵与实时动画

本章将展示如何使用上一章中开发的用于处理位图的代码来创建精灵。这里有很多内容需要讲解，我们会彻底地逐一介绍，因为这是地下城爬行者游戏的基础。学完本章后，您将对精灵编程知识有扎实的掌握，能够加载精灵表并绘制带定时动画的精灵。因为我们希望精灵能透明地绘制在游戏中的任何背景图像之上，我们还将学习如何处理位图图像中的 Alpha 通道来渲染带透明度的图像。本章节奏相当快，所以您不想跳过前面，否则可能会错过一些重要细节。

本章将涵盖以下内容：

- 什么是精灵？
- 精灵动画理论
- 创建 `Sprite` 类
- 改进 `Game` 类
- 添加实时游戏循环
- 游戏玩法函数

## 什么是精灵？

当讨论精灵时，经常出现的第一个问题是：“什么是精灵？”要简单地回答这个问题，精灵是一个小型、透明、动画化的游戏对象，通常在屏幕上移动并与其他精灵交互。您的游戏中可能有树木、岩石或建筑物，它们根本不会移动，但因为这些对象在游戏开始运行时从位图文件加载，并且与背景分开在游戏中绘制，因此将它们称为精灵是合理的。精灵有两种基本类型。一种是我刚才描述的“普通”精灵，我将其称为动态精灵。这种类型的精灵在游戏设计理论中通常被称为角色。另一种类型的精灵可能被称为静态精灵；它是那种不移动或不进行动画的精灵。静态精灵用于景观或玩家使用的对象（例如游戏世界中可能捡起的物品）。这种类型的精灵通常被称为道具。

## 定义

> 精灵是一个小型、透明、动画化的游戏对象，通常在屏幕上移动并与其他精灵交互。精灵有两种类型：角色和道具。

我将把任何与背景分开加载和绘制的游戏实体视为精灵。因此，我可能会将一整栋房子（通常被视为背景的一部分）作为精灵。我将在本章后面的示例程序中使用这个概念。

图 3.1 显示了一个龙的示例精灵。精灵实际上就是您在图像中心看到的详细像素，显示龙在飞行。精灵本身只占图像实际大小的一半左右，因为计算机只将精灵视为矩形形状。没有矩形边界甚至无法存储精灵，因为位图图像本身就是矩形的。精灵的真正问题是，当图像在屏幕上显示时（或者更确切地说，在后台缓冲区表面上），应该如何处理所有不应显示的透明像素。

业余游戏程序员会尝试使用两个循环来绘制精灵，遍历精灵位图图像中的每个像素，只绘制实心像素。以下是伪代码，展示了如何做到这一点：



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_69_0.png)

**图 3.1**
精灵边界是一个用透明像素包围精灵的矩形。

```
For Y = 1 To Sprite_Height
 For X = 1 To Sprite_Width
 If Pixel At X,Y Is Solid Then
 Draw Pixel At X,Y
 End
 Next X
 Next Y
```

这个 _伪代码算法_（之所以这么命名是因为它无法编译）遍历精灵图像的每个像素，检查实心像素，然后绘制这些像素而忽略透明像素。这会绘制一个透明精灵，但运行速度非常慢，以至于游戏可能无法运行（即使在高端PC上）。

然而，这是绘制透明精灵的 _唯一方法_！无论采用何种方法，某个过程都必须检查实心像素并将其渲染。关键在于理解绘图的工作原理，因为这个非常关键且耗时的算法已经非常古老，并且多年来已集成到显卡的硅芯片中。将透明图像从一个表面复制到另一个表面的过程，由显卡提供了几十年，可以追溯到旧的 Windows 3.1 和“视频加速卡”。该过程是

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_70_0.png)

图 3.2
右侧的精灵在绘制时未包含透明像素。

称为位块传输或简称 blit。由于这一重要过程由极度优化的定制视频芯片处理，你不再需要为游戏编写自己的 blitter。（即使是像任天堂 Game Boy Advance 这样的旧系统也有硬件 blitter。）

显卡使用 Alpha 混合来绘制具有半透明效果的纹理（这意味着你可以像透过窗户一样看到它们）或完全透明。50% 半透明意味着一半的光线被阻挡，你只能看到大约一半的图像。0% 半透明称为不透明，即完全实心。相反的是 100% 半透明，即完全透明，允许所有光线通过。图 3.2 说明了不透明和透明精灵图像之间的区别。

当图像需要以透明方式绘制时，我们将透明颜色称为颜色键，Alpha 混合过程会导致该特定像素颜色与背景完全混合。同时，纹理中的其他像素不受 Alpha 混合影响，结果是一个透明精灵。颜色键透明性今天不常用，因为它很麻烦。处理透明性的更好方法是使用 Alpha 通道和支持它的文件格式，例如 tga 或 png。（注意：bmp 文件不支持 Alpha 通道。）

## 如何在 Visual C# 中处理路径名

路径是对目录位置的完整描述。考虑一个具有绝对路径的文件，如以下示例所示：

```
C:\Program Files\Microsoft Visual Studio 8\Common7\IDE\devenv.exe
```

文件名位于末尾，即 "devenv.exe"，而该文件名的路径是文件名前的所有其他内容。文件的完整“路径”可以用这种绝对格式来描述。

问题是，Visual C# 将程序编译到项目目录下名为 bin 的子目录中。在 bin 内部，取决于你构建的是程序的 Debug 版本还是 Release 版本，会有一个名为 binDebug 或 binRelease 的文件夹。你需要将游戏的所有资源文件（位图、波形等）放入此文件夹，以便游戏能够运行。你不希望将游戏文件存储在项目的主文件夹中，因为当它运行时（例如在 binDebug 内部）它将不知道文件位于何处，程序会崩溃。

你可以将路径硬编码到游戏中（如 C:\Game），但这是个坏主意，因为任何尝试玩你游戏的人都必须创建与你创建游戏时完全相同的目录。相反，在开发游戏时，将美术和其他游戏资源放入 binDebug 中。当游戏完成并准备发布时，将所有文件连同可执行文件一起复制到一个新文件夹中。

## 精灵动画

编写几个游戏后，你很可能会发现游戏中许多精灵具有相似的行为，甚至可预测。例如，如果你有精灵只是在屏幕边界内移动并从一侧包裹到另一侧，你可以创建一个子程序来按需产生这种精灵行为。仅在更新精灵位置时使用该子程序。如果你发现许多精灵在进行其他可预测的移动，创建许多不同的行为子程序来控制它们的动作将非常有帮助。

这只是一个非常原始行为（保持在屏幕边界内）的简单示例，但你可以通过编写子程序来创建非常复杂的行为，这些子程序会导致精灵以不同方式对其他精灵或玩家做出反应。你可能有一些行为子程序，导致精灵追逐玩家、远离玩家或攻击玩家。可能性确实仅受你想象力的限制，通常，最有趣的游戏使用玩家可以在游戏过程中学习的移动模式。本章中的 Sprite 演示程序展示了精灵移动和动画，你可以参考该程序，了解精灵移动代码的使用示例。

## 精灵动画理论

精灵动画大约始于三十年前，当时第一批视频游戏系统正在为游戏厅构建。最早的街机游戏包括 *小行星* 等经典游戏，它们使用基于矢量的图形而不是基于位图的图形。基于矢量的图形系统使用连接两点的线条作为屏幕上所有图形的基础。尽管旋转的基于矢量的飞船可能不符合当今标准下的精灵定义，但它基本上是同一回事。屏幕上任何使用多个小图像来表示自身的游戏对象都可以被视为 *精灵*。但是，要成为 *动画精灵*，图像必须模拟一系列在精灵显示时循环的图像。

动画是一个迷人的主题，因为它为游戏带来生命，使物体看起来更真实。此时需要掌握的一个重要概念是，动画序列的 *每一帧* 都必须被视为存储在位图文件中的独立图像；作为替代方案，如果使用旋转或 Alpha 循环等技术，某些动画可能会实时创建。（例如，导致精灵淡入淡出可以在运行时完成。）在过去，专业游戏开发者由于质量顾虑，通常不在运行时旋转精灵，但今天我们可以做到，效果相当不错。

动画是通过使用 *精灵图* 来完成的。精灵图是一个包含行和列的位图，每个块包含动画的一帧。一个具有八个移动方向的精灵，仅为一项活动（如行走、攻击或死亡）拥有 64 帧或更多动画帧并不罕见。

图 3.3 显示了一个带有 64 帧动画的龙精灵。龙可以向八个方向移动，每个方向有八帧动画。我们将在本章后面学习如何加载此精灵图，然后以动画效果在屏幕上透明地绘制它。源美术（来自 Reiner Prokein）以单独的位图文件形式提供——因此，一个 64 帧的龙精灵最初有 64 个单独的位图文件。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_73_0.png)

图 3.3
带有 8 x 8 动画帧布局的龙精灵图。

### 提示

此龙精灵由 Reiner “Tiles” Prokein 友好提供，网址 www.reinertileset.de。本书中大部分其他精灵美术也来自 Reiner 的精灵集合，其中包含免版税许可证。

为精灵制作动画的诀窍是跟踪动画序列中的当前动画帧以及总动画帧数。此龙精灵存储在单个大位图图像中，实际上在使用 Pro Motion 将其转换为单个位图之前，最初存储在 64 个单独的位图中。

### 技巧

Cosmigo 的 Pro Motion 是一款出色的精灵动画编辑器，可在 www.cosmigo.com/promotion 下载。本书中展示的所有精灵图都是使用这个优秀实用的工具转换的。





将动画序列导出为精灵表图片后，关键在于掌握在源代码中对精灵进行动画处理的方法。将所有动画帧存储在单个位图文件中，使在程序中使用动画变得更加容易。然而，这并不一定让设置变得更简单；你需要处理动画在特定点循环，而不是遍历所有64帧。现在我们将开始看到Sprite类中所有那些奇怪的属性和子程序将在哪里使用。我通过向Animate函数传递一个范围来对龙精灵进行动画处理，该范围代表四个方向之一（上、下、左、右），由用户的键盘输入决定。尽管精灵表包含所有八个方向（包括对角线）的帧，但本章中的示例程序坚持使用四个主要方向，以保持代码更简单。

要获取当前帧，我们需要以最少的代码量找出该帧在精灵表中的位置。要获取帧的Y位置，取当前帧并除以列数以获取适当的行（然后乘以帧高度，即每个瓦片的高度）。

要获取帧的X位置，执行与之前相同的除法，但从除法中获取余数（模运算结果）而不是商，然后乘以精灵的宽度。此时，矩形的其余部分使用精灵的宽度和高度进行设置。目标矩形配置为精灵的当前位置，然后调用现有的Draw子程序来处理其余事宜。图3.4显示了精灵表的编号列和行。请注意，编号从0开始而不是1。在阅读代码时，这稍微难以跟随，但使用0为基数使计算简单得多。试着选择一个帧号，并自己计算它在精灵表中的位置！

## 创建精灵类

我们可以使用几个可重用的函数和一个Bitmap来应付。但这会涉及大量重复代码，这些代码很容易放入一个类中。所以，我们将这样做。本书中并没有很多类，出于使源代码更易于理解的考虑，但在某些情况下，不使用类会更加困难——精灵编程就是这种情况。第一

### 列

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_75_0.png)

图3.4 龙精灵表的编号列和行。

你会注意到的第一件事是使用了一个名为RPG的新命名空间。这有助于组织我们项目中的内容，现在我们有了一些类以及窗体代码。你可以随意命名该命名空间，只要每个源代码文件使用相同的命名空间名称（以便它们能够“互相看见”）。“RPG”在某种程度上是地下城爬行者引擎的名称——除了组织代码之外，它没有实际含义。

我为我们的新Sprite类设定了一些目标。首先，它将是自包含的，除了需要我们Game类中的渲染设备（Game.Device）用于绘制之外。我们可以在运行时将游戏对象的引用传递给精灵的构造函数，这应该就能解决问题。

其次，该类应同时处理绘制和动画，并具有足够的变化以支持地下城爬行者中的任何需求，拥有大量属性以保持代码整洁。这是一个不错的开端，但随着游戏开始成形，我们会随时间对Sprite进行小的更改，以满足任何新需求。

```csharp
using System;
using System.Drawing;
namespace RPG
{
    public class Sprite
    {
        public enum AnimateDir
        {
            NONE = 0,
            FORWARD = 1,
            BACKWARD = -1
        }
        public enum AnimateWrap
        {
            WRAP = 0,
            BOUNCE = 1
        }
        private Game p_game;
        private PointF p_position;
        private PointF p_velocity;
        private Size p_size;
        private Bitmap p_bitmap;
        private bool p_alive;
        private int p_columns;
        private int p_totalFrames;
        private int p_currentFrame;
        private AnimateDir p_animationDir;
        private AnimateWrap p_animationWrap;
        private int p_lastTime;
        private int p_animationRate;
    }
}
```

接下来是Sprite构造函数。此时初始化变量和引用。自行设置属性的初始值是良好的编程实践。

```csharp
public Sprite(ref Game game)
{
    p_game = game;
    p_position = new PointF(0, 0);
    p_velocity = new PointF(0, 0);
    p_size = new Size(0, 0);
    p_bitmap = null;
    p_alive = true;
    p_columns = 1;
    p_totalFrames = 1;
    p_currentFrame = 0;
    p_animationDir = AnimateDir.FORWARD;
    p_animationWrap = AnimateWrap.WRAP;
    p_lastTime = 0;
    p_animationRate = 30;
}
```

Sprite类包含大量属性以提供对其私有变量的访问。在大多数情况下，这是直接的get/set关联，内部隐藏变量没有实际好处，但在某些情况下（例如AnimationRate），值会在属性的set中进行操作。

```csharp
public bool Alive
{
    get { return p_alive; }
    set { p_alive = value; }
}
```

```csharp
public Bitmap Image
{
    get { return p_bitmap; }
    set { p_bitmap = value; }
}
```

```csharp
public PointF Position
{
    get { return p_position; }
    set { p_position = value; }
}
```

```csharp
public PointF Velocity
{
    get { return p_velocity; }
    set { p_velocity = value; }
}
```

```csharp
public float X
{
    get { return p_position.X; }
    set { p_position.X = value; }
}
```

```csharp
public float Y
{
    get { return p_position.Y; }
    set { p_position.Y = value; }
}
```

```csharp
public Size Size
{
    get { return p_size; }
    set { p_size = value; }
}
```

```csharp
public int Width
{
    get { return p_size.Width; }
    set { p_size.Width = value; }
}
```

```csharp
public int Height
{
    get { return p_size.Height; }
    set { p_size.Height = value; }
}
```

```csharp
public int Columns
{
    get { return p_columns; }
    set { p_columns = value; }
}
```

```csharp
public int TotalFrames
{
    get { return p_totalFrames; }
    set { p_totalFrames = value; }
}
```

```csharp
public int CurrentFrame
{
    get { return p_currentFrame; }
    set { p_currentFrame = value; }
}
```

```csharp
public AnimateDir AnimateDirection
{
    get { return p_animationDir; }
    set { p_animationDir = value; }
}
```

```csharp
public AnimateWrap AnimateWrapMode
{
    get { return p_animationWrap; }
    set { p_animationWrap = value; }
}
```

```csharp
public int AnimationRate
{
    get { return 1000 / p_animationRate; }
    set
    {
        if (value == 0) value = 1;
        p_animationRate = 1000 / value;
    }
}
```

Sprite动画由单个Animate()方法处理，该方法应从游戏玩法函数Game_Update()或Game_Draw()中调用。动画时序在此函数中使用毫秒计时器自动处理，因此可以从运行极快的Game_Update()中调用，而无需担心动画速度与精灵绘制同步。如果没有这个内置时序，Animate()函数将不得不从Game_Draw()中调用，后者以60 Hz（或每秒帧数）计时。像这个Animate()函数这样的代码，真的应该尽可能从游戏循环中最快的部分运行，而只有真正的绘制才应在Game_Draw()中进行，这是出于时序考虑。如果你将所有游戏玩法代码都放在Game_Draw()中，而Game_Update()（即运行极快的函数）中几乎没有任何内容，那么游戏将会明显变慢。我们还需要默认的Animate()函数，它默认会自动对整个动画范围进行动画处理。

```csharp
public void Animate()
{
    Animate(0, p_totalFrames - 1);
}
```

```csharp
public void Animate(int startFrame, int endFrame)
{
    //do we even need to animate?
    if (p_totalFrames <= 0) return;

    //check animation timing
    int time = Environment.TickCount;
    if (time > p_lastTime + p_animationRate)
    {
        p_lastTime = time;

        //go to next frame
        p_currentFrame += (int)p_animationDir;
        switch (p_animationWrap)
        {
            case AnimateWrap.WRAP:
                if (p_currentFrame < startFrame)
                    p_currentFrame = endFrame;
                else if (p_currentFrame > endFrame)
                    p_currentFrame = startFrame;
                break;

            case AnimateWrap.BOUNCE:
                if (p_currentFrame < startFrame)
                {
                    p_currentFrame = startFrame;
                    p_animationDir = AnimateDir.FORWARD;
                }
                else if (p_currentFrame > endFrame)
                {
                    p_currentFrame = endFrame;
                    p_animationDir = AnimateDir.BACKWARD;
                }
        }
    }
}
```



```
}
break;
}
}
}
```

单个 Draw() 方法可以处理我们所有的精灵绘图需求，包括动画！但是，对于不进行动画的精灵（即，“道具”），可以进行一项优化：此函数中执行的取模和除法计算使精灵表动画成为可能，但如果在没有任何动画的情况下绘制相当多的精灵，此代码可能会减慢游戏速度。在这些情况下，可以使用 Game.DrawBitmap() 函数，因为它不占用任何处理器周期来计算动画帧。

```
public void Draw()
{
    Rectangle frame = new Rectangle();
    frame.X = (p_currentFrame % p_columns) * p_size.Width;
    frame.Y = (p_currentFrame / p_columns) * p_size.Height;
    frame.Width = p_size.Width;
    frame.Height = p_size.Height;
    p_game.GraphicsDevice.DrawImage(p_bitmap, Bounds, frame,
        GraphicsUnit.Pixel);
}
```

说来也怪，尽管我们还没有讨论这个主题，但这个类已经包含了碰撞检测。我们有一章专门讨论这个主题：就是下一章。所以，让我们简要地看看这段目前尚未使用的代码，并计划很快深入研究。这里有一个非常有用的属性叫做 Bounds，它返回一个 Rectangle，表示精灵在屏幕上当前位置的边界框。这既用于绘图，也用于碰撞测试。在 Draw() 方法中绘图时，Bounds 提供目标矩形，定义精灵将在屏幕上的绘制位置，以及（如果需要）图像的缩放。下面的 IsColliding() 方法也使用 Bounds。Rectangle 类中一个非常方便的函数是 IntersectsWith()。如果传入的矩形与它相交，此函数将返回 true。换句话说，如果两个精灵相互接触，我们将通过使用 Rectangle 类内置的这个函数来知道。我们甚至不需要编写自己的碰撞代码！

尽管如此，我们将在下一章探讨高级碰撞技术（包括距离或圆形碰撞）。

```
public Rectangle Bounds
{
    get {
        Rectangle rect = new Rectangle(
            (int)p_position.X, (int)p_position.Y,
            p_size.Width, p_size.Height);
        return rect;
    }
}
```

```
public bool IsColliding(ref Sprite other)
{
    //test for bounding rectangle collision
    bool collision = Bounds.IntersectsWith(other.Bounds);
    return collision;
}
```

## 精灵绘图演示

Sprite 演示程序展示了如何使用本章介绍的新 Sprite 类、改进的 Game 类（即将介绍）以及新的 Form/Module 代码来绘制动画精灵。结果如图 3.5 所示。龙精灵实际上由每个 128 × 128 像素的动画帧组成，但我放大了精灵表，使龙的大小是正常大小的两倍。这对于游戏来说不是个好主意，因为我们可以在运行时调整精灵大小（使用 Bitmap.DrawBitmap() 方法），但这只是为了说明而让它看起来更大的一个简单解决方案。

## 改进 Game 类

在 Form 的源代码文件中制作游戏是完全可能的，无需任何支持或辅助代码或外部库。但是，总会有一个时刻，源代码（在单个文件中）的复杂性将超过我们有效管理它的能力，游戏进度将停滞不前，每次一个 bug 表面上修复后，新的和令人沮丧的 bug 就会出现。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_83_0.png)

## 图 3.5 用户在 Sprite 演示程序中控制一个动画龙精灵。

我们在上一章中已经见过 Game 类的早期初步尝试。现在我们已经将新的 Sprite 类添加到工具箱中，也将修订 Game 类以赋予它新功能。在下一节中，我们将构建一个实时游戏循环，包含新的游戏玩法方法调用，这将使我们能够编写运行极快且与 Forms 架构分离的代码。新的改进版 Game 类仍然主要负责创建渲染设备（即，PictureBox/Graphics/Bitmap 组合），但除此之外还增加了以各种字体打印文本以及加载和绘制位图的支持。我曾一度考虑将游戏循环放在 Game 类中，但这证明太复杂了，我们追求简单、快速和实用，保持源代码灵活且易于理解，以便在需要时进行更改。这是我在早期阶段的最佳猜测，我相信以后会进行更改。

```
using System;
using System.Drawing;
using System.Diagnostics;
using System.Windows;
using System.Windows.Forms;

namespace RPG
{
    public class Game
    {
        private Graphics p_device;
        private Bitmap p_surface;
        private PictureBox p_pb;
        private Form p_frm;
        private Font p_font;
        private bool p_GameOver;

        public Game(ref Form form, int width, int height)
        {
            Trace.WriteLine("Game class constructor");

            //set form properties
            p_frm = form;
            p_frm.FormBorderStyle = FormBorderStyle.FixedSingle;
            p_frm.MaximizeBox = false;
            //adjust size for window border
            p_frm.Size = new Size(width + 6, height + 28);

            //create a picturebox
            p_pb = new PictureBox();
            p_pb.Parent = p_frm;
            //pb.Dock = DockStyle.Fill;
            p_pb.Location = new Point(0, 0);
            p_pb.Size = new Size(width, height);
            p_pb.BackColor = Color.Black;

            //create graphics device
            p_surface = new Bitmap(p_frm.Size.Width, p_frm.Size.Height);
            p_pb.Image = p_surface;
            p_device = Graphics.FromImage(p_surface);

            //set the default font
            SetFont("Arial", 18, FontStyle.Regular);
        }
    }
}
```

```
~Game()
{
    Trace.WriteLine("Game class destructor");
    p_device.Dispose();
    p_surface.Dispose();
    p_pb.Dispose();
    p_font.Dispose();
}

public Graphics Device
{
    get { return p_device; }
}

public void Update()
{
    //refresh the drawing surface
    p_pb.Image = p_surface;
}
```

我们在上一章中学习了基本的文本打印，该章展示了如何使用 Graphics.DrawString() 打印系统中安装的任何 TrueType 字体的文本。现在，可以仅使用 Font 和 Graphics.DrawString() 来满足我们的文本输出需求，但我提出了一种更简单、更方便的方法。与其在每个游戏中重新创建字体对象，不如在 Game 类中添加一些文本打印代码。这将处理大多数文本输出需求，同时仍然给我们自由在游戏中创建自定义字体（如果需要）。下面是 Game 类中的新打印支持。你可以使用 SetFont() 函数更改默认字体，然后使用 Print() 在屏幕上的任何位置打印文本。不过，有个警告：每帧多次更改字体会减慢游戏速度，因此如果你需要多种字体，我建议在游戏玩法代码中创建另一个字体，并将内置字体保持固定类型和大小。

```
/*
* font support with several Print variations
*/
public void SetFont(string name, int size, FontStyle style)
{
    p_font = new Font(name, size, style, GraphicsUnit.Pixel);
}
public void Print(int x, int y, string text, Brush color)
{
    Device.DrawString(text, p_font, color, (float)x, (float)y);
}
public void Print(Point pos, string text, Brush color)
{
    Print(pos.X, pos.Y, text, color);
}
public void Print(int x, int y, string text)
{
    Print(x, y, text, Brushes.White);
}
public void Print(Point pos, string text)
{
    Print(pos.X, pos.Y, text);
}
```

接下来是 Game 类中的新 Bitmap 支持代码。我们仍然需要旧的 LoadBitmap() 方法，但将添加几个版本的 DrawBitmap() 方法。当方法名称重复但参数集不同，我们称之为重载——这是面向对象编程（OOP）的基础之一。在 Game 类的源代码中，以下是新的改进版 Game 类的最后一部分代码：

```
/*
* Bitmap support functions
*/
public Bitmap LoadBitmap(string filename)
{
    Bitmap bmp = null;
    try
    {
        bmp = new Bitmap(filename);
    }
    catch (Exception ex) { }
```





```csharp
return bmp;
}

public void DrawBitmap(ref Bitmap bmp, float x, float y)
{
    p_device.DrawImageUnscaled(bmp, (int)x, (int)y);
}

public void DrawBitmap(ref Bitmap bmp, float x, float y, int width,
    int height)
{
    p_device.DrawImageUnscaled(bmp, (int)x, (int)y, width, height);
}

public void DrawBitmap(ref Bitmap bmp, Point pos)
{
    p_device.DrawImageUnscaled(bmp, pos);
}

public void DrawBitmap(ref Bitmap bmp, Point pos, Size size)
{
    p_device.DrawImageUnscaled(bmp, pos.X, pos.Y, size.Width,
    size.Height);
}
}
}
```

## Form1 源代码

窗体源代码会比较简短，因为它的工作现在只是将控制权传递给 Main() 方法，并将事件传递给游戏方法。此代码位于项目中的 Form1.cs 文件。请注意，每个事件只调用一个方法，而且我们之前没有见过它们。主要的游戏代码也将位于 Form1.cs 文件中。

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using RPG;

namespace Sprite_Demo
{
    public partial class Form1 : Form
    {
        private bool p_gameOver = false;
        private int p_startTime = 0;
        private int p_currentTime = 0;
        public Game game;
        public Bitmap dragonImage;
        public Sprite dragonSprite;
        public Bitmap grass;
        public int frameCount = 0;
        public int frameTimer = 0;
        public float frameRate = 0;
        public PointF velocity;
        public int direction = 2;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            Main();
        }

        private void Form1_KeyDown(object sender, KeyEventArgs e)
        {
            Game_KeyPressed(e.KeyCode);
        }

        private void Form1_FormClosed(object sender, FormClosedEventArgs e)
        {
            Shutdown();
        }
    }
}
```

## 添加实时游戏循环

如您所记得，在过去的章节中，我们使用 Timer 控件来触发某些操作。在那些情况下，Timer 充当程序的引擎，自动触发某些事情。否则，我们在代码中只能响应窗体上控件的事件。Timer 控件对此工作得相当不错，但我们需要深入挖掘以从代码中获得更好的性能，为此我们必须使用自己的定时循环。下面的函数名为 Main()，这使其有点类似于 C++ 程序的 main() 函数或 Windows 程序的 WinMain() 函数。在 While 循环开始之前，我们创建游戏对象并调用 Game_Init()，这有点像游戏加载函数，您可以在定时循环开始前加载游戏资源。循环退出后，会调用游戏函数 Game_End()，随后是 End。

```csharp
public void Main()
{
    Form form = (Form)this;
    game = new Game(ref form, 800, 600);

    //load and initialize game assets
    Game_Init();

    while (!p_gameOver)
    {
        //update timer
        p_currentTime = Environment.TickCount;

        //let gameplay code update
        Game_Update(p_currentTime - p_startTime);

        //refresh at 60 FPS
        if (p_currentTime > p_startTime + 16)
        {
            //update timing
            p_startTime = p_currentTime;

            //let gameplay code draw
            Game_Draw();
        }

        //give the form some cycles
        Application.DoEvents();

        //let the game object update
        game.Update();

        frameCount += 1;
        if (p_currentTime > frameTimer + 1000)
        {
            frameTimer = p_currentTime;
            frameRate = frameCount;
            frameCount = 0;
        }
    }

    //free memory and shut down
    Game_End();
    Application.Exit();
}
```

从程序中的任何位置调用 Shutdown() 函数都会导致程序结束。除了将 p_gameOver 设置为 true 外，不需要其他代码，因为该变量控制实时游戏循环，当循环结束时，会发生两件事：1) 调用 Game_End()，允许游戏代码进行清理；2) 调用 Application.Exit()，关闭程序。

```csharp
public void Shutdown()
{
    p_gameOver = true;
}
```

## 游戏函数

我们继续处理 Form1.cs 源代码文件，现在进入游戏方法。我之所以这样称呼它们，是因为 Main() 方法及其他内容可以被视为游戏引擎代码，而现在我们处理的只是游戏代码（即直接与玩家交互的代码）。虽然引擎代码很少更改，但游戏代码会频繁更改，并且不同游戏之间肯定会有所不同。没有规定必须使用这些特定的方法名称——如果您愿意，欢迎更改它们。

- 1. 第一个运行的方法是 Game_Init()，您可以在此加载游戏资源。
- 2. Game_Update() 方法会在游戏循环的非定时部分反复调用，因此它会以处理器能处理的最快速度运行代码。
- 3. Game_Draw() 方法从游戏循环的定时部分调用，以 60 FPS 运行。
- 4. Game_End() 方法在游戏循环退出后调用，允许执行清理代码，例如从内存中移除游戏资源。
- 5. Game_KeyPressed() 方法从 Form1_KeyDown() 调用，接收任何按下的键的代码。这有点像是一种权宜之计，我们本可以直接在 Form1_KeyDown() 中响应按键，但我们希望游戏代码保持分离。最终我们还将添加鼠标输入。

```csharp
public bool Game_Init()
{
    this.Text = "Sprite Drawing Demo";
    grass = game.LoadBitmap("grass.bmp");
    dragonImage = game.LoadBitmap("dragon.png");
    dragonSprite = new Sprite(ref game);
    dragonSprite.Image = dragonImage;
    dragonSprite.Width = 256;
    dragonSprite.Height = 256;
    dragonSprite.Columns = 8;
    dragonSprite.TotalFrames = 64;
    dragonSprite.AnimationRate = 20;
    dragonSprite.X = 250;
    dragonSprite.Y = 150;
    return true;
}
```

```csharp
//not currently needed
public void Game_Update(int time) { }
```

```csharp
public void Game_Draw()
{
    //draw background
    game.DrawBitmap(ref grass, 0, 0, 800, 600);

    //move the dragon sprite
    switch (direction)
    {
        case 0: velocity = new Point(0, -1); break;
        case 2: velocity = new Point(1, 0); break;
        case 4: velocity = new Point(0, 1); break;
        case 6: velocity = new Point(-1, 0); break;
    }
    dragonSprite.X += velocity.X;
    dragonSprite.Y += velocity.Y;

    //animate and draw dragon sprite
    dragonSprite.Animate(direction * 8 + 1, direction * 8 + 7);
    dragonSprite.Draw();
    game.Print(0, 0, "Press Arrow Keys to change direction");
}
```

```csharp
public void Game_End()
{
    dragonImage = null;
    dragonSprite = null;
    grass = null;
}
```

```csharp
public void Game_KeyPressed(System.Windows.Forms.Keys key)
{
    switch (key)
    {
        case Keys.Escape: Shutdown(); break;
        case Keys.Up: direction = 0; break;
        case Keys.Right: direction = 2; break;
        case Keys.Down: direction = 4; break;
        case Keys.Left: direction = 6; break;
    }
}
```

## 升级！

本章最显著的成就是创建了一个健壮的 Sprite 类。每当我们需要为精灵添加新功能或新行为时，都可以使用这个类来实现。同样重要的是，C# 可复用游戏引擎的开端！从新的实时游戏循环到新的精灵动画代码，再到新的游戏函数，仅在几页之内就取得了相当大的进展！但我们现在已经为地下城爬行者游戏奠定了基础，在很短的时间内，我们将开始讨论游戏设计并开始开发编辑器。但首先，还有几个必须涵盖的重要主题——碰撞检测和音频。

此页故意留空





# 第 4 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_95_0.png)

## 碰撞检测

得益于过去两章开发的代码，我们可以在屏幕上绘制和制作精灵动画。在本章中，我们将通过赋予它们相互碰撞的能力，使它们更加栩栩如生。这是使用一种称为 *碰撞检测* 的技术完成的。当两个精灵接触或重叠时，就会发生碰撞。为了演示这一新概念，我们将创建一个名为 Archery Game 的简单项目。碰撞是比您迄今所学的先前主题更高级的技术，那些主题更多地专注于仅仅将东西显示在屏幕上。这是测试碰撞的一种非常直接的方法。另一种技术，最终用于地下城爬行者，是计算两个精灵之间的距离。让我们从本章中较简单的方法开始，距离方法将在后面的游戏章节中介绍。

本章将涵盖以下内容：

- 对实体物体做出反应
- 矩形相交
- 碰撞测试
- 射箭游戏（碰撞演示）

### 对实体物体做出反应

碰撞检测是一项您应该学习的重要技术。它是每款已制作游戏的要求。我想不出有任何游戏不需要碰撞检测，因为它是游戏玩法中如此基本的方面。如果没有碰撞，游戏中就没有动作、目标或目的。如果没有发生碰撞，就无法与游戏进行交互。换句话说，碰撞检测使游戏中的精灵栩栩如生，并使游戏可信。碰撞检测发生的每种情况不一定意味着某物被击中或摧毁。我们还可以使用碰撞测试来防止玩家进入某些区域（例如无法通过的湖泊或山区）。

### 矩形相交

使用 System.Drawing.Rectangle 类可以很容易地进行碰撞检测。首先，您将基于一个对象（例如精灵）的位置和大小创建一个矩形。然后，您需要为第二个对象创建一个类似的矩形。一旦您有了两个矩形，它们表示两个对象的位置和大小，您就可以测试矩形是否相交。我们可以使用 Rectangle 类中名为 IntersectsWith() 的函数来完成此操作。图 4.1 展示了边界矩形

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_96_0.png)

图 4.1 精灵的尺寸定义其边界矩形。

示例程序中两个精灵的边界矩形。在大多数情况下，图像本身被用作边界矩形，其中包括通常围绕图像的透明像素。

### 碰撞测试

在上一章中，我们学习了使用 Sprite 类进行精灵编程，添加了一个名为 IsColliding 的方法——但没有立即使用它，因为它是为本章的需求预先创建的！以下是 IsColliding() 函数：

```
public bool IsColliding(ref Sprite other)
{
    //test for bounding rectangle collision
    bool collision = Bounds.IntersectsWith(other.Bounds);
    return collision;
}
```

### 提示

> 如果确保精灵图像边缘周围几乎没有空白空间，您的游戏效果会更好，因为图像被用作边界矩形！

让我们剖析此方法以确定其功能。首先，请注意 IsColliding 返回一个 bool 值（真或假）。另请注意，只有一个通过引用（ref）传递的 Sprite。因此，内存中的整个精灵对象（包含其所有属性和方法）不会作为参数复制，只传递对精灵的引用。该方法之所以简洁，部分归功于 Sprite.Bounds 属性，该属性返回一个表示精灵在屏幕上显示的位置和大小的 Rectangle。因此，本质上根据每个精灵的位置和大小创建了两个矩形，然后使用 IntersectsWith() 来查看它们是否相互重叠。图 4.2 展示了两个精灵之间发生碰撞的示意图。

### 定义

> “碰撞”是一个误称，因为在游戏中除非我们编写代码使其发生，否则实际上没有任何东西会碰撞。精灵不会自动相互碰撞。这也是我们作为游戏程序员必须处理的另一件事！

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_98_0.png)

图 4.2 两个边界矩形已相交。

通常，执行碰撞测试的代码相对于我们需要编写以响应碰撞事件的代码来说是微不足道的！

### 射箭游戏（碰撞演示）

为了使用我们的新代码演示精灵碰撞测试，我根据本书的总体主题快速制作了一个演示，如图 4.3 所示。让我向您展示如何创建此项目。我们将重复使用先前编写的类来简化游戏并减少否则所需的代码量。此新游戏完全在图形模式下进行，具有真实的碰撞检测。

### Sprite 类

将上一章的 Sprite 演示项目中的 Sprite.cs 文件复制到新项目中，这样我们就不必在本章中再次列出源代码！自上一章以来，Sprite 类未做任何更改！

### Game 类

我们无需在此处再次列出 Game.cs 的源代码，因为它自上一章以来也没有更改——只需将上一个项目中的文件复制到本章的新项目中即可。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_99_0.png)

图 4.3 碰撞演示程序演示了边界矩形碰撞测试。

### Form1 类

游戏循环和游戏玩法代码都位于 Form 源代码文件 Form1.cs 中。创建新项目时，Form1 会自动添加，因此您可以打开其源代码并输入此代码。将 Game.cs 和 Sprite.cs 添加到项目，获取位图文件，并观察其运行。特定于碰撞的代码以粗体突出显示。

```
using System;
using System.Drawing;
using System.Windows.Forms;
using RPG;

namespace Collision_Demo
{
    public partial class Form1 : Form
    {
        Game game;
        bool p_gameOver = false;
        int p_startTime = 0;
        int p_currentTime = 0;
        int frameCount = 0;
        int frameTimer = 0;
        float frameRate = 0;
        int score = 0;
        Sprite dragon;
        Sprite zombie;
        Sprite spider;
        Sprite skeleton;
        Bitmap grass;
        Sprite archer;
        Sprite arrow;
```

```
public Form1()
{
    InitializeComponent();
}
```

```
private void Form1_Load(object sender, EventArgs e)
{
    Main();
}
```

```
private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    Game_KeyPressed(e.KeyCode);
}
```

```
private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    Shutdown();
}
```

```
public bool Game_Init()
{
    this.Text = "Archery Shooting Game";

    //load the grassy background
    grass = game.LoadBitmap("grass.bmp");
//load the archer
archer = new Sprite(ref game);
archer.Image = game.LoadBitmap("archer_attack.png");
archer.Size = new Size(96, 96);
archer.Columns = 10;
archer.TotalFrames = 80;
archer.AnimationRate = 20;
archer.Position = new PointF(360, 500);
archer.AnimateDirection = Sprite.AnimateDir.NONE;
```

```
//load the arrow
arrow = new Sprite(ref game);
arrow.Image = game.LoadBitmap("arrow.png");
arrow.Size = new Size(32, 32);
arrow.TotalFrames = 1;
arrow.Velocity = new PointF(0, -12.0f);
arrow.Alive = false;
```

```
//load the zombie
zombie = new Sprite(ref game);
zombie.Image = game.LoadBitmap("zombie_walk.png");
zombie.Size = new Size(96, 96);
zombie.Columns = 8;
zombie.TotalFrames = 64;
zombie.Position = new PointF(100, 10);
zombie.Velocity = new PointF(-2.0f, 0);
zombie.AnimationRate = 10;
```

```
//load the spider
spider = new Sprite(ref game);
spider.Image = game.LoadBitmap("redspiderwalking.png");
spider.Size = new Size(96, 96);
spider.Columns = 8;
spider.TotalFrames = 64;
spider.Position = new PointF(500, 80);
spider.Velocity = new PointF(3.0f, 0);
spider.AnimationRate = 20;
```

```
//load the dragon
dragon = new Sprite(ref game);
```





```csharp
dragon.Image = game.LoadBitmap("dragonflying.png");
dragon.Size = new Size(128, 128);
dragon.Columns = 8;
dragon.TotalFrames = 64;
dragon.AnimationRate = 20;
dragon.Position = new PointF(300, 130);
dragon.Velocity = new PointF(-4.0f, 0);

//load the skeleton
skeleton = new Sprite(ref game);
skeleton.Image = game.LoadBitmap("skeleton_walk.png");
skeleton.Size = new Size(96, 96);
skeleton.Columns = 9;
skeleton.TotalFrames = 72;
skeleton.Position = new PointF(400, 190);
skeleton.Velocity = new PointF(5.0f, 0);
skeleton.AnimationRate = 30;

return true;
}
```

```csharp
public void Game_Update(int time)
{
if (arrow.Alive)
{
//see if arrow hit spider
if (arrow.IsColliding(ref spider))
{
arrow.Alive = false;
score++;
spider.X = 800;
}

//see if arrow hit dragon
if (arrow.IsColliding(ref dragon))
{
arrow.Alive = false;
score++;
dragon.X = 800;
}
}

//see if arrow hit zombie
if (arrow.IsColliding(ref zombie))
{
    arrow.Alive = false;
    score++;
    zombie.X = 800;
}

//see if arrow hit skeleton
if (arrow.IsColliding(ref skeleton))
{
    arrow.Alive = false;
    score++;
    skeleton.X = 800;
}
}
```

```csharp
public void Game_Draw()
{
    int row = 0;

    //draw background
    game.DrawBitmap(ref grass, 0, 0, 800, 600);

    //draw the arrow
    if (arrow.Alive)
    {
        arrow.Y += arrow.Velocity.Y;
        if (arrow.Y < -32)
            arrow.Alive = false;
        arrow.Draw();
    }

    //draw the archer
    archer.Animate(10, 19);
    if (archer.CurrentFrame == 19)
    {
        archer.AnimateDirection = Sprite.AnimateDir.NONE;
    }

archer.CurrentFrame = 10;
arrow.Alive = true;
arrow.Position = new PointF(
archer.X + 32, archer.Y);
}
archer.Draw();

//draw the zombie
zombie.X += zombie.Velocity.X;
if (zombie.X < -96) zombie.X = 800;
row = 6;
zombie.Animate(row * 8 + 1, row * 8 + 7);
zombie.Draw();

//draw the spider
spider.X += spider.Velocity.X;
if (spider.X > 800) spider.X = -96;
row = 2;
spider.Animate(row * 8 + 1, row * 8 + 7);
spider.Draw();

//draw the skeleton
skeleton.X += skeleton.Velocity.X;
if (skeleton.X > 800) skeleton.X = -96;
row = 2;
skeleton.Animate(row * 9 + 1, row * 9 + 8);
skeleton.Draw();

//draw the dragon
dragon.X += dragon.Velocity.X;
if (dragon.X < -128) dragon.X = 800;
row = 6;
dragon.Animate(row * 8 + 1, row * 8 + 7);
dragon.Draw();

game.Print(0, 0, "SCORE " + score.ToString());
}
```

```csharp
public void Game_End()
{
dragon.Image.Dispose();
dragon = null;
archer.Image.Dispose();
archer = null;
spider.Image.Dispose();
spider = null;
zombie.Image.Dispose();
zombie = null;
grass = null;
}
```

```csharp
public void Game_KeyPressed(System.Windows.Forms.Keys key)
{
switch (key)
{
case Keys.Escape: Shutdown(); break;
case Keys.Space:
if (arrow.Alive)
{
archer.AnimateDirection = Sprite.AnimateDir.FORWARD;
archer.CurrentFrame = 10;
}
break;
case Keys.Right: break;
case Keys.Down: break;
case Keys.Left: break;
}
}
```

```csharp
public void Shutdown()
{
p_gameOver = true;
}
```

```csharp
/*
* real time game loop
*/
public void Main()
{
Form form = (Form)this;

game = new Game(ref form, 800, 600);
Game_Init();
while (!p_gameOver)
{
    p_currentTime = Environment.TickCount;
    Game_Update(p_currentTime - p_startTime);
    if (p_currentTime > p_startTime + 16)
    {
        p_startTime = p_currentTime;
        Game_Draw();
        Application.DoEvents();
        game.Update();
    }
    frameCount += 1;
    if (p_currentTime > frameTimer + 1000)
    {
        frameTimer = p_currentTime;
        frameRate = frameCount;
        frameCount = 0;
    }
}
// free memory and shut down
Game_End();
Application.Exit();
}
}
}
```

## 升级！

到此为止，关于精灵碰撞检测的内容大致就这些。你学习了两个精灵之间——或者更准确地说，两个矩形之间——的基本碰撞，使用的是Rectangle.IntersectsWith()方法，该方法封装在Sprite类的IsColliding()方法中，简化了你原本需要自己编写的碰撞代码。稍后在使用由地图块组成的地牢关卡时，我们将使用另一种形式的碰撞检测，其中世界中的某些区域将根据地图块值而无法通过。

# 第 5 章

## 播放音效和音乐

多年来，为游戏编程声音和音乐是一项艰巨的任务。由于行业中各种声卡的标准不一，自定义声音代码通常太难编写。如今，这已不再是问题。现在，单一的主导硬件制造商制定PC音频标准，单一的主导声音库制定软件标准。尽管有人可能会对此持异议，但我坚信创新科技（Creative Labs）凭借其Sound Blaster系列产品垄断了声卡市场，但如今大多数主板都包含非常强大的音频硬件。本章将快速浏览Visual C#的基本音频功能，并附带一个示例程序，展示如何在Visual C#中播放音效和音乐文件，包括多功能的MP3格式。

本章将涵盖以下内容：

- 播放波形文件
- 播放波形资源
- 引用媒体播放器
- 播放MP3和MIDI文件

### 音频编程

音频始终是一个值得探索的有趣主题，因为音效和音乐能极大地影响我们的情绪。你能想象不带音频地玩《光环：达成》这样的游戏吗？那将是完全不同的体验！没有声音的游戏算什么？在我看来，顶多只是个图形演示，几乎无法游玩（除非你深夜游玩，不想让任何人知道！）。声音对于任何游戏的成功都绝对至关重要，无论是在专业市场还是独立游戏市场。

即使是最简单的游戏也需要某种形式的背景音乐，否则玩家很难保持兴趣。请记住游戏开发的这条重要法则：没有声音和音乐的游戏仅仅是一个技术演示。你绝对有必要花一些开发时间来处理游戏的音乐和音效。事实上，在开发过程中这样做可能是个好主意。随着游戏逐渐成形，声音和音乐也应随之完善。背景音乐应反映游戏中的情况，甚至可以用来唤起玩家的情感。设想一个深受喜爱的游戏角色死亡的场景。欢快的音乐会破坏气氛，而阴暗而具有威胁性的背景音乐则会引发悔恨、悲伤（甚至可能是愤怒）的情绪。

在处理游戏的各个部分时请牢记这一点，并尝试为不同情况设置不同的背景音乐。胜利应配以欢快的音乐作为奖励，而具有威胁或危险的情况则应配以低节拍、低速度的歌曲，以强化此类情况下自然产生的情绪。本章稍后，在“使用Windows媒体播放器”标题下，我将向你展示如何在游戏项目中使用Windows媒体播放器播放MP3文件。

环境音是一个我从环境光中借用的术语，你可能已经理解。只需看看天花板灯具中的灯泡。灯泡发出的光几乎充满整个房间（除非你在一个非常大的房间里）。当光线弥漫整个房间时，就被称为环境光；也就是说，光线似乎没有来源。将这一概念与定向光进行对比，你就能理解环境音的含义。环境音是指似乎没有方向或来源的声音。环境音由扬声器均匀发出，没有任何位置效果。这是大多数游戏（至少是大多数老游戏）生成的最常见的声音类型（现代游戏的趋势是使用定位声音）。

### 加载和播放音频文件

我们可以使用名为System.Media.SoundPlayer的类来加载和播放波形文件。这个类功能有限，但足以满足简单音效的需求。首先，我们创建一个对象：

```
System.Media.SoundPlayer audio;
```

将System.Media添加到using列表后，我们可以直接引用SoundPlayer：

```
audio = new SoundPlayer();
```

SoundPlayer()构造函数有两个重载，一个用于指定音频文件，另一个用于指定System.IO.Stream以加载文件。因此，加载音频片段的一种方法是将文件名传递给构造函数：

```
audio = new SoundPlayer("sound.wav");
```

另一种选择是只使用默认构造函数，然后手动加载音频文件。SoundPlayer.SoundLocation属性用于指定文件名。设置后，我们可以使用SoundPlayer.Load()来加载文件。

```
audio.SoundLocation = "sound.wav";
```

```
audio.Load();
```

无论哪种情况，捕获错误都是个好主意，因为错误的文件名会生成异常。我们可以编写一个LoadSoundFile()函数来捕获错误，如果加载成功则返回一个SoundPlayer对象。

### 提示

> 如果你有一个非常大的波形文件，加载可能需要几秒钟，请使用SoundPlayer.LoadAsync()和SoundPlayer.IsLoadCompleted()方法来了解加载何时完成。

```
public SoundPlayer LoadSoundFile(string filename)
{
    SoundPlayer sound = null;
    try
    {
        sound = new SoundPlayer();
        sound.SoundLocation = filename;
        sound.Load();
    }
    catch (Exception ex)
```



## 使用音频资源

我们可以使用 Properties.Resources 播放已作为资源添加到项目的音频文件。要将音频文件资源获取为 SoundPlayer 对象。我们可以使用 SoundPlayer 播放从文件或资源加载的波形文件，因此具有相当的灵活性。使用资源文件的一大优势是，游戏的资源文件会被编译到可执行文件中，不再暴露给用户访问。让我向你展示如何向项目添加资源文件。

首先，打开“项目”菜单并选择“添加新项”。在常规项列表中选择“资源”，如图 5.1 所示。

接下来，双击 Resource1.resx 文件打开项目资源。打开资源类型下拉列表并选择“音频”，如图 5.2 所示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_110_0.png)

图 5.1 向项目添加资源文件。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_111_0.png)

图 5.2 选择音频资源列表。

接下来，你可以使用“添加资源”下拉列表选择要加载的波形文件，也可以直接将波形文件从 Windows 资源管理器拖入资源文件资源窗格，如图 5.3 所示。

要从资源播放音频文件，我们可以在代码中直接使用 Properties.Resources 访问资源对象。

```csharp
SoundPlayer audio = new SoundPlayer();
audio.Stream = Properties.Resources.foom;
```

### 提示

如果你使用的是 Visual C# 2010，将无法像本节建议的那样将音频片段作为资源加载。相反，只需使用默认资源或从文件加载音频片段即可。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_112_0.png)

图 5.3 foo.wav 文件已作为资源添加到项目中。

## 内置系统声音

System.Media 命名空间包含一个名为 SystemSounds 的类。通过使用此类，我们可以直接访问无需任何准备即可播放的内置系统声音。可用的系统声音列表如下：

- SystemSounds.Asterisk
- SystemSounds.Beep
- SystemSounds.Exclamation
- SystemSounds.Hand
- SystemSounds.Question

这些系统声音对象可以在代码中直接使用 Play() 方法播放，无需其他加载或准备。

## 音频播放演示程序

音频播放演示程序展示了如何将音频文件加载到内存中并使用 System.Media.SoundPlayer 播放它们，以及如何播放内置系统声音。为了演示声音如何自动混合，该程序实际上还加载了另一个声音文件。窗体上有几个按钮，每个按钮播放一个声音片段。除了简单的窗体之外，这个程序没有太多内容。窗体上有十个按钮，简单地命名为 button1、button2 等等，如图 5.4 所示。

```csharp
using System;
using System.Media;
using System.Reflection;
using System.IO;
using System.Windows.Forms;

namespace Audio_Playback_Demo
{
    public partial class Form1 : Form
    {
        System.Media.SoundPlayer[] audio;

        public SoundPlayer LoadSoundFile(string filename)
        {
            SoundPlayer sound = null;
            try
            {
                sound = new SoundPlayer();
                sound.SoundLocation = filename;
                sound.Load();
            }
            catch (Exception ex)
            {
                MessageBox.Show(ex.Message, "Error loading sound");
            }
            return sound;
        }

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            audio = new SoundPlayer[5];

            //load audio using constructor
            audio[0] = new SoundPlayer("launch1.wav");

            //load audio using Load method
            audio[1] = new SoundPlayer();
            audio[1].SoundLocation = "launch2.wav";
            audio[1].Load();

            //load audio from wave file
            audio[2] = LoadSoundFile("missed1.wav");
            audio[3] = LoadSoundFile("laser.wav");

            //load audio from resource
            audio[4] = new SoundPlayer();
            audio[4].Stream = Properties.Resources.foom;
        }

        private void button_Click(object sender, EventArgs e)
        {
            Button button = (Button)sender;
            if (button.Text == "Asterisk")
            {
                SystemSounds.Asterisk.Play();
            }
            else if (button.Text == "Beep")
            {
                SystemSounds.Beep.Play();
            }
            else if (button.Text == "Exclamation")
            {
                SystemSounds.Exclamation.Play();
            }
            else if (button.Text == "Hand")
            {
                SystemSounds.Hand.Play();
            }
            else if (button.Text == "Question")
            {
                SystemSounds.Question.Play();
            }
            else if (button.Text == "Launch1")
            {
                audio[0].Play();
            }
            else if (button.Text == "Launch2")
            {
                audio[1].Play();
            }
            else if (button.Text == "Missed1")
            {
                audio[2].Play();
            }
            else if (button.Text == "Laser")
            {
                audio[3].Play();
            }
            else if (button.Text == "Foom")
            {
                audio[4].Play();
            }
        }
    }
}
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_113_0.png)

图 5.4
音频演示程序展示了如何播放音频文件。

## 使用 Windows Media Player

如果你想为游戏音乐使用更高级的音频文件（例如 MP3），该怎么办？虽然我们没有可用于此的库，但有一个效果相当好的替代方案，我将向你介绍：Windows Media Player 控件。你可能会想：既然我们已经可以播放音频文件，为什么还要使用媒体播放器控件呢？理由如下：对于简单的音乐播放，System.Media.SoundPlayer 是首选。但有一个缺点——选项有限。当然，你可以播放音频文件，但大概也就只能做这些了。除此之外，功能相当有限。另一方面，媒体播放器控件功能丰富，正如音乐播放演示程序所展示的那样。

这究竟是如何工作的？Visual C# 具有在窗体上嵌入对象的能力，这种功能称为 OLE（对象链接和嵌入）。例如，你可以将 Excel 电子表格嵌入窗体，并且它将完全可用！当你将整个应用程序嵌入窗体时，存在一些明显的许可问题，通常这类应用程序只是假设软件（例如 Excel）已经预安装在最终用户的 PC 上。（除非已经安装 Excel，否则 Excel 控件根本无法工作。）但是，有些 Windows 应用程序非常普遍，我们几乎可以指望它们可用。一个例子是 Windows Media Player，它今天会自动安装在 Windows 系统上。即使有人仍在使用较旧版本的 Windows，他们很可能也安装了 Windows Media Player，因为它是免费的。

## 引用媒体播放器

本章随附了一个名为“音乐播放演示”的项目，展示了如何使用 WMPLib 和名为 WindowsMediaPlayerClass 的类。这不是一个常规的 .NET 组件，也不是 .NET Framework 的一部分，因此我们需要从 COM/ActiveX 组件列表中添加它（请参阅“添加引用”对话框中的 COM 选项卡）。我们需要添加对 COM 组件的引用才能使用 Windows Media Player 组件。请参见图 5.5。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_117_0.png)

图 5.5
向 Windows Media Player 控件添加引用。

### 定义

COM 是组件对象模型的缩写，是微软创建的一项技术，旨在更轻松地共享有用的软件库。

### 提示

如果如图 5.5 所示看到两个名为“Windows Media Player”的项，请选择与 wmp.dll 关联的那一项（而不是 msdxm.tlb）。

当 Windows Media Player 组件对项目可见时，可以在运行时创建对象并用于播放音乐。COM 库组件称为 WMPLib，可以通过 using 语句添加到项目中：

```csharp
using WMPLib;
```

然后可以使用 WindowsMediaPlayerClass 类创建媒体播放器对象：

```csharp
WindowsMediaPlayerClass player =
new WindowsMediaPlayerClass();
```

### 提示

Visual C# 2010 用户需要注意此处架构的另一个更改。将 WMPLib 添加到项目中（通过 wmp.dll）后，必须将对象的“嵌入互操作类型”属性更改为 False。它默认为 True，但这会导致编译错误。感谢 Joshua Smith 解决了这个极其困难的问题！

## 播放 MP3 和 MIDI 文件

你可以通过将 Windows Media Player 组件的 URL 属性设置为文件名（或网站上文件的 URL）来播放任何媒体文件。这看起来简单得欺骗性，因为实际上根本没有“播放”函数。一旦将 URL 属性设置为文件名，播放将自动开始。同样，如果要停止播放，请将 URL 设置为空字符串 ("")。该控件支持完整媒体播放器应用程序支持的相同媒体文件格式，包括 MP3！有趣的是，你可以指定远程网站上音频文件的 URL：

```csharp
player.URL = "song.mp3";
```

要停止播放，只需将 URL 设置为空字符串：

```csharp
player.URL = "";
```

我随示例附带了一个通用 MIDI 文件，但你可以用音乐收藏中的任何 MP3 文件替换它！

## 进阶！

本章快速概述了 Visual C# 音频支持，为你提供了足够的信息来为自己的游戏添加音效和音乐。通过将多个声音文件加载到内存中并在游戏的特定点播放它们，你可以极大地提升游戏体验。从某种意义上说，你是这支乐队的指挥，通过指导源代码中发生的事情来掌控一切。你还学习了如何使用 Windows Media Player 组件来支持高级音频文件，从而使在游戏中添加音乐成为可能。请记住，你不能分发受版权保护的音乐。





## 第二部分

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_119_0.png)

## 构建地下城

欢迎来到本书的第二部分，这部分的重点是设计和构建一个供玩家探索的地下城。既然我们在第一部分的前五章中已经打下了良好的基础，现在可以花些时间来处理一些稍高级的代码，涉及的主题不仅仅是位图、精灵和声音文件。进入地下城爬行者游戏的设计和开发阶段将会更加引人入胜，因为我们开始看到游戏逐渐成形！

- 第 6 章：创建地下城编辑器
- 第 7 章：渲染地下城关卡
- 第 8 章：向地下城添加对象
- 第 9 章：通过传送门深入地下城

本页故意留空

# 第 6 章

## 创建地下城编辑器

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_121_0.png)

本章我们将学习关卡编辑，这是一种称为工具编程的更大领域的子集。简单回顾一下就业统计数据就会揭示这一事实：工具程序员是游戏行业中薪酬最高的人群之一，其薪资远高于游戏设计师、游戏性程序员，甚至引擎程序员。那么，工具程序员具体做什么呢？这是一种需求量大的技能，仅仅因为它在学校里不教授，而且很少有程序员在日常工作中发现需要培养这种特定类型的技能。在此语境下，“工具”是指游戏开发过程中所需的任何程序或脚本。示例包括 Max 和 Maya 脚本、文件格式转换器、工作流管道程序、自动化构建脚本，没错，甚至包括关卡编辑器。

本章我们将专注于工具编程中的关卡编辑方面。你将学习如何构建一个简单的瓦片地图关卡编辑器。关卡或“游戏世界”定义了游戏的规则，并向玩家展示所有必须克服的障碍才能完成游戏。虽然世界是游戏中最重要的方面，但在设计游戏时，它并不总是得到应有的重视。本章介绍了世界构建，或者更具体地说，地图编辑。你将学习使用自定义关卡编辑器为地下城爬行者创建游戏世界，以及为你自己的游戏创建关卡。我们将探索这个关卡编辑器的功能，以便为创建我们的游戏关卡获得一些见解和灵感。

本章将涵盖以下内容：

- 设计我们自己的关卡编辑器
- 构建编辑器
- 创建新的瓦片地图关卡
- 加载和保存关卡文件

## 关卡编辑器设计

瓦片地图是一组具有固定宽度和高度的瓦片二维数组，类似于铺砖地板。也许你家里有铺砖地板，或者你知道有人家里有瓷砖！铺砖地板背后的概念与视频游戏中使用的瓦片地图类似。但是，与真实的铺砖地板不同，在视频游戏中，我们使用许多不同的瓦片来构成游戏的“地面”。要为游戏创建瓦片地图，你需要一个地图编辑器，这就是本章的目的。

我们将为地下城爬行者游戏构建一个自定义关卡编辑器，以便我们能够完全控制瓦片格式。多年来，专业人士和爱好者都使用的最流行的瓦片地图编辑器之一是一个名为 Mappy 的编辑器（http://www.tilemap.co.uk）。Mappy 运行良好，尤其是对于任天堂 GBA 和 DS 等掌上游戏系统——请参见图 6.1。但是，尽管 Mappy 很有用，但它永远无法像自定义编辑器那样完全满足自定义游戏项目的需求。我们需要一个关卡编辑器，以一种可以轻松将瓦片地图数据加载到游戏中的方式保存数据。Mappy 支持几种自己的文件格式，我们可以将其加载到游戏中，但自定义关卡编辑器还可以为游戏关卡设置 Mappy 无法实现的边界（例如关卡的最大尺寸）。

那么，让我稍微解释一下编辑器。这是一个专门为这个游戏创建的新编辑器，而不是从其他项目回收的关卡编辑器。（类似的游戏性在姊妹篇中有所涉及，该书涵盖 Visual Basic）。既然我们正在使用 Visual C# 从头开始构建编辑器，我们也有能力随着时间的推移对编辑器进行更改以满足未来需求——这是 Mappy 无法做到的。在这个创意行业中，没有什么是真正完成的，但我们可以努力使编辑器尽可能有用，并理解如果需要新功能，它可以进行修改。如图 6.2 所示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_123_0.png)

图 6.1
Mappy 是一个“经过验证”的瓦片地图编辑器，多年来用于许多商业游戏。

## 瓦片属性

关卡编辑器的关键是使编辑构成游戏关卡的瓦片成为可能。瓦片本身由一个字段表示——瓦片标识符或瓦片 ID。当你用鼠标在瓦片地图上“绘制”瓦片时，你所做的就是将瓦片 ID 值设置为在 *瓦片调色板* 中选中的瓦片的编号。再次参考图 6.2，请注意瓦片调色板位于左侧的滚动区域。这只是个开始！之后，我们可以向编辑器添加任意数量的额外字段，这只是设计图形用户界面（GUI）以支持瓦片数据的问题。在关卡编辑器中，我使用了 GUI 的左下角来存放瓦片数据，如图 6.2 所示。关卡编辑器使用 XML——可扩展标记语言——来存储瓦片地图关卡。因此，我们的游戏也需要能够读取 .xml 文件。为了让编辑器看起来更专业，瓦片地图文件的扩展名为 .level——但它们只包含 XML 数据。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_124_0.png)

图 6.2 关卡编辑器是专为本游戏定制的游戏开发工具。

那么，编辑器如何为每个瓦片存储数据呢？我们可以采用 Mappy 的方法，为每个瓦片提供几个通用数据字段，这些字段可用于任何游戏。一个每个瓦片只有两三个字段的编辑器就足以制作几乎任何类型的游戏。但是，为什么要限制自己呢？我们想要让一些瓦片变得坚固，这样玩家就无法穿过它们，因此我们需要一个碰撞字段。我们希望允许玩家传送到地图的新区域或完全不同的关卡，因此我们还需要一个传送门字段。这些可以直接在编辑器中定义，而无需将通用字段转换为我们想要的瓦片属性。

对于物品掉落之类的事情——我们希望游戏引擎自动在游戏世界中的某个位置显示一个精灵——我们可以使用四个数据字段之一。XML 文件格式可以处理我们想要使用的任意数量的字段，因此没有必要因为文件问题而限制关卡编辑器的设计。即使每个瓦片有 100 个属性，也不会导致游戏变慢。但是，事实是，我们不需要那么多字段。四个通用数据字段存储字符串，因此你可以在那里放置任何你想要的数据——整数、小数、文本描述等。你可以将其中一个用作可搜索的物品名称字段，然后在该瓦片位置向游戏世界添加一个物品，甚至可以是像脚本函数名称这样异国情调的东西。以下是每个瓦片的数据字段：

- 瓦片调色板编号
- 可碰撞（标志）
- 数据 1
- 数据 2
- 数据 3
- 数据 4
- 传送门（标志）
- 传送门 X
- 传送门 Y
- 传送门文件

这可能看起来对于一个庞大而复杂的 RPG 来说，瓦片属性并不多，但信不信由你，这已经足够了！事实上，仅凭四个数据字段就足以应付，但其他字段使编辑和编程更加方便。

## 使用关卡编辑器

在深入编辑器开发之前，我们将首先学习如何 *使用它*。以下将带有参考图表说明关卡编辑器的 GUI 和菜单。

## 创建新的瓦片地图关卡

任何编辑器最明显的要求之一就是能够从一个全新的画布（或文件）重新开始。在文件菜单中（如图 6.3 所示），有“新建瓦片地图”选项。当你选择它时，编辑器中的瓦片地图和所有数据将被清除，以便你可以从头开始处理新的瓦片地图。

## 加载和保存

在文件菜单下（如图 6.3 所示）是“加载瓦片地图”菜单项，用于加载现有的瓦片地图编辑器文件。“保存瓦片地图”项将保存任何



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_126_0.png)

图 6.3 文件菜单。

当前正在编辑的瓦片地图文件（无需用户提示）。“Save Tilemap As”选项会提示输入文件名，如果你想在对正在处理的主关卡文件进行更改之前快速备份一个关卡，这尤其有用。设计一个非常大的关卡可能需要许多 *小时*，所以丢失所有辛勤工作将是悲剧——经常保存！

瓦片地图关卡文件以 .xml 格式保存。XML 与 HTML（用于网站的语言）类似，它是一种文本格式，可以用简单的文本编辑器打开和阅读。以下清单显示了由以下编辑器保存的 tilemap.xml 文件中的第一个和最后一个瓦片。每个瓦片都包含在名为“tiles”的标签中，带有开始标签 `<tiles>` 和结束标签 `</tiles>`。

```
<?xml version="1.0" standalone="yes"?>
<DocumentElement>
<tiles>
<tile>0</tile>
<value>145</value>
<data1 />
<data2 />
<data3 />
<data4 />
<collidable>true</collidable>
<portal>false</portal>
<portalx>0</portalx>
<portaly>0</portaly>
<portalfile />
</tiles>
.
.
.
<tiles>
<tile>16383</tile>
<value>158</value>
<data1 />
<data2 />
<data3 />
<data4 />
<collidable>false</collidable>
<portal>false</portal>
<portalx>0</portalx>
<portaly>0</portaly>
<portalfile />
</tiles>
</DocumentElement>
```

## 将关卡导出为位图

在文件菜单下还有一个名为“Export Level Bitmap”的选项。此菜单项会将整个瓦片地图保存为单个巨大的位图！这是一个很有趣的选项，它让你可以将整个游戏关卡查看为一张巨大的图片——也许适合装裱？我不确定它在游戏中是否非常有用，因为它太大了，但它有一些有趣的用途（例如用于游戏手册或教程）。完整瓦片地图的尺寸为 4096x4096 像素，在未压缩位图中占用 65 MB 内存！参见图 6.4。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_128_0.png)

图 6.4 完整的瓦片地图已导出为位图文件。

## 瓦片属性查看选项

如图 6.5 所示，视图菜单可用于切换几个选项，这些选项会影响编辑器窗口中显示的内容。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_128_1.png)

图 6.5 视图菜单。

图 6.6 显示了编辑器窗口中的默认显示，其中 Collidable 和 data1 字段值直接显示在编辑器窗口中。这纯粹是为了方便，你甚至可能希望修改编辑器以显示比这更多的字段。只需记住，数据字段可以包含任意长度的文本，因此可能会弄乱编辑器显示。在图 6.6 所示的示例中，我刚刚将值“1”输入到 Data1 字段中。请注意，墙块都设置了 Collidable 属性，编辑器窗口中显示的“C”即为证据——就游戏性而言，这可能是每个瓦片最重要的显示数据。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_129_0.png)

图 6.6 默认情况下，编辑器窗口中显示了一些关键瓦片属性。

打开“Show Tile #'s”选项会在编辑器窗口中每个瓦片上方显示瓦片 ID——参见图 6.7。此选项默认禁用，因为它会导致显示混乱，并且会显著减慢编辑器速度。如果需要，该选项可用——在编辑大型复杂瓦片地图时，有时查看瓦片编号很有帮助。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_130_0.png)

图 6.7 启用“Show Tile #'s”切换开关会导致每个瓦片上方显示瓦片 ID。

## 保存编辑器调色板

如图 6.8 所示，瓦片调色板菜单。此菜单中的第一个选项“Export Palette Texture”会将瓦片调色板保存为 512x512 位图文件，适用于要求纹理文件尺寸统一的游戏引擎。没有文件名提示；它只是将调色板保存到文件 tilemap.bmp，如图 6.9 所示。这通常是你希望在游戏中使用的位图类型，其中瓦片按与编辑器中出现的相同顺序排列，但尺寸更适合游戏引擎和图形 SDK（其中一些，如 Direct3D，取决于 PC 中安装的显卡，很难使用形状不规则的位图）。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_131_0.png)

图 6.8 瓦片调色板菜单。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_131_1.png)

图 6.9 瓦片调色板已保存为 512x512 纹理。

第二个选项“Export Palette Bitmap”与第一个选项提供类似的服务，但更多用于自定义关卡编辑器，而不是导出调色板以供游戏使用。结果是一张看起来与编辑器中的调色板完全一样的图像，即你在滚动面板中看到的内容。如果你想添加或更改编辑器中使用的瓦片，则可以修改此位图，并将其重新导入编辑器用于调色板的 PictureBox 控件（其名称为 picPalette）。要替换图像，请打开 picPalette 控件的属性窗口，并使用 Image 属性选择新图像，如图 6.11 所示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_132_0.png)

图 6.10 瓦片调色板以编辑器使用的格式保存。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_133_0.png)

图 6.11 在关卡编辑器项目中替换瓦片调色板图像。

## 填充空瓦片

如图 6.12 所示，操作菜单目前包含四个选项，以使编辑更加轻松。这些只是我在使用编辑器本身时需要的最有用的脚本类功能。如果你能想到任何能加快关卡编辑或让关卡设计师生活更轻松的额外流程，我鼓励你将它们添加到此菜单中！请参阅现有操作项背后的源代码，了解如何操作瓦片地图的示例代码。

第一个操作项“Fill Empty Tiles”将使用当前选定的瓦片（所以请确保先选择一个瓦片）来填充关卡中的所有空位。因此，任何空白或黑色的瓦片都将用选定的瓦片填充，而当前正在使用的所有瓦片都将被跳过！这是一个非常有用的操作。我想添加的一个变体是能够用另一个瓦片替换任何瓦片，但逻辑稍微复杂一些，因为我们需要先在编辑器中选择要替换的瓦片，然后再选择新瓦片，才能启动操作项——但这是可以做到的！以下是代码示例：

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_134_0.png)

图 6.12 操作菜单。

```
for (int index = 0; index < mapSize * mapSize; index++)
{
    if (tilemap[index].tilenum == 0)
        tilemap[index].tilenum = selectedPaletteTile;
}
redrawTilemap();
```

让我们看看它的实际效果。图 6.13 是一个示例瓦片地图，其中删除了关卡中的一些瓦片。（顺便说一句，你可以在编辑器窗口中右键单击瓦片来删除它们。）使用操作菜单，选择“Fill Empty Tiles”。如果你不小心选择了错误的菜单项，会弹出提示。在继续之前，请确保在调色板中选定了所需的瓦片，因为没有“Undo”功能。图 6.14 显示了结果，所有空瓦片都使用选定的“grass”瓦片填充。整个瓦片地图中的所有空瓦片都已以类似方式替换，而不仅仅是视图中的那些瓦片。

## 填充整个地图

操作菜单中的下一个选项是“Fill Whole Map”。正如标题所述，此选项使用当前选定的瓦片填充整个地图，无论瓦片地图中已有什么内容。由于此操作会用单个瓦片替换整个瓦片地图，请谨慎使用！此功能最常见的用途是在开始新瓦片地图时，使用最常用的“ground”瓦片进行填充。





![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_135_0.png)

图 6.13 测试“填充空白瓦片”操作项。

## 清除数据字段

动作菜单中的接下来两个选项，清除所有数据和清除所有可碰撞项，作用于关卡中瓦片的数据字段。正如它们的标题所暗示的，这些选项会清除每个瓦片的数据字段或可碰撞字段。这里缺少的是可以独立于其他字段清除传送门字段的类似操作。毫无疑问，从设计师的角度来看，我们可以利用这个菜单做很多很棒的事情来改进关卡编辑器！

## 构建编辑器

关卡编辑器的 GUI 有点复杂。一方面，它是使用分割面板（System.Windows.Forms.SplitContainer）、普通面板（System.Windows.Forms.Panel）以及若干图片框（PictureBox）、菜单（System.Windows.Forms.MenuStrip）和大量滚动条创建的。总而言之，要在这里从零开始解释如何创建 GUI，

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_136_0.png)

图 6.14
所有空白瓦片都已填充为草地瓦片。

需要大量的说明。所以，我建议你打开本章资源文件中包含的项目来查看窗体。我们将介绍编辑器的源代码，让你了解它的工作原理——源代码就像粘合剂，使窗体控件协同工作。

## 瓦片调色板的重要性

让我们来看看瓦片调色板，它可以说是编辑器中最重要的部分（参考图 6.10 查看瓦片）。目前，瓦片调色板固定使用了游戏中此时所需的瓦片，但由于调色板是一个带有关联 Graphics 和 Bitmap 对象的 PictureBox，我们可以根据需要对其进行修改——添加瓦片、删除瓦片等等。瓦片固定为 32x32 像素——这是编辑的不错尺寸，尤其是在处理巨大的游戏关卡时。我们没有理由不能使用不同的瓦片尺寸，因为源代码可以将 32x32 或 64x64 或任何其他合理尺寸作为变量来处理，就像使用硬编码的数字对一样。由于看起来有 3D 效果的墙壁瓦片（我们可能称之为“2.5D”瓦片）比角色美术资源小得多，我们很可能需要在游戏中使用比编辑器中更大的瓦片尺寸 *在游戏中*。（下一章将介绍角色。）

我就假设你已经打开了项目，我们将在介绍编辑器工作原理的同时过一遍源代码。图 6.15 显示了 Visual Studio 窗体设计器中的编辑器。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_137_0.png)

图 6.15 Visual Studio 窗体设计器中的编辑器 GUI。

左侧是瓦片调色板。这是用于创建游戏关卡的源瓦片集合，每个瓦片的大小为 32x32 像素。调色板中每个瓦片之间还有一个一像素的边框分隔。如果你创建自己的调色板或向此调色板添加内容，请务必保持每个瓦片之间的一像素边框，因为编辑器（和游戏！）依赖该空间存在才能正确工作。如果你想替换调色板图像，只需打开 PictureBox 控件的属性，并使用其 Image 属性选择新图像即可。高度可能更短或更高，但非常重要的是，你要保持与编辑器中当前图像相同的宽度！当前图像横向有五个瓦片。只要你想使用的任何替换调色板图像横向都有相同的五个瓦片，替换后的调色板图像就应该可以正常工作！

**提示**

如果你替换了瓦片调色板，请务必将 picPalette.Height 属性更改为与新调色板图像的实际高度匹配。

## 快速浏览源代码

就像我之前提到的，我们不会逐行查看关卡编辑器的所有源代码，只看最有趣和最相关的部分。有大量代码是用于使窗体控件工作的，我们不需要逐一介绍那些相当琐碎的代码。那么，让我们开始吧。首先，需要以下 .NET Framework 命名空间：

```
using System;
using System.Xml;
using System.IO;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Runtime.InteropServices;
```

最后一个，InteropServices，是个奇怪的家伙！原来，我们需要它来启用编辑器中的鼠标滚轮支持。虽然我们不能左右滚动，但可以通过将鼠标滚轮链接到垂直滚动条，在瓦片调色板和编辑器窗口中上下滚动——这需要 InteropServices 命名空间。

接下来，我们有两个结构。首先，tilemapStruct 包含瓦片字段。然后，selectionStruct 是用于处理瓦片调色板的辅助结构。

```
public struct tilemapStruct
{
    public int tilenum;
    public string data1;
    public string data2;
    public string data3;
    public string data4;
    public bool collidable;
    public bool portal;
    public int portalx;
    public int portaly;
    public string portalfile;
}
```

```
public struct selectionStruct
{
    public int index;
    public int oldIndex;
    public int x, y;
}
```

接下来，我们有 Form1 类定义、全局变量以及启动和关闭事件。IMessageFilter 基类使鼠标滚轮能够与滚动条控件配合工作。

```
public partial class Form1 : Form,IMessageFilter
{
    const int paletteColumns = 5;
    const int mapSize = 128;
    Bitmap drawArea;
    int mousex, mousey;
    Graphics gfx;
    int gridx, gridy;
    Bitmap selectedBitmap;
    Graphics gfxSelected;
    Font fontArial;
    string g_filename = "";
    tilemapStruct[] tilemap;
    int paletteIndex = 0;
    int selectedPaletteTile = 0;
    selectionStruct selectedTile;

    private void Form1_FormClosed(object sender, FormClosedEventArgs e)
    {
        gfx.Dispose();
        drawArea.Dispose();
        gfxSelected.Dispose();
        selectedBitmap.Dispose();
    }

    public Form1()
    {
        InitializeComponent();
        Application.AddMessageFilter(this);

        //create tilemap
        tilemap = new tilemapStruct[mapSize*mapSize];

        //set up level drawing surface
        drawArea = new Bitmap(pictureBox1.Size.Width, pictureBox1.Size.Height);
        pictureBox1.Image = drawArea;
        gfx = Graphics.FromImage(drawArea);

        //selected image
        selectedBitmap = new Bitmap(picSelected.Size.Width, picSelected.Size.Height);
        picSelected.Image = selectedBitmap;
        gfxSelected = Graphics.FromImage(selectedBitmap);

        //create font
        fontArial = new Font("Arial Narrow", 8);
    }
}
```

接下来是一些看起来非常糟糕的代码——利用核心 Windows 消息系统为垂直滚动条添加鼠标滚轮支持。

```
//adds mouse wheel support to scrollable controls
[DllImport("user32.dll")]
private static extern IntPtr WindowFromPoint(Point pt);
[DllImport("user32.dll")]
private static extern IntPtr SendMessage(IntPtr hWnd, int msg, IntPtr wp, IntPtr lp);
public bool PreFilterMessage(ref Message m)
{
    if (m.Msg == 0x20a)
    {
        Point pos = new Point(m.LParam.ToInt32() & 0xffff, m.LParam.ToInt32() >> 16);
        IntPtr hWnd = WindowFromPoint(pos);
        if (hWnd != IntPtr.Zero & hWnd != m.HWnd & Control.FromHandle(hWnd) != null)
        {
            SendMessage(hWnd, m.Msg, m.WParam, m.LParam);
            return true;
        }
    }
    return false;
}
```

现在，这里有一个非常重要的函数！从本质上讲，这基本上是我们借用的精灵动画代码，用于让瓦片调色板作为单个大图像工作。当你选择一个瓦片时，程序会根据调色板图像的尺寸以及已知因素（例如横向有五个瓦片，每个瓦片的大小为 32x32 像素）来判断你点击了哪个瓦片。只有当我们想要将瓦片尺寸更改为除此尺寸以外的其他尺寸时，这段代码才需要关注。

```
public void setSelectedTile()
{
    int sx = (selectedPaletteTile % paletteColumns) * 33;
    int sy = (selectedPaletteTile / paletteColumns) * 33;
    Rectangle src = new Rectangle(sx, sy, 32, 32);
    Rectangle dst = new Rectangle(0, 0, 32, 32);
    gfxSelected.DrawImage(picPalette.Image, dst, src, GraphicsUnit.Pixel);
    picSelected.Image = selectedBitmap;
}
```





接下来，我们来看编辑器使用的核心绘图函数。一个主要函数 drawTileNumber() 被其他函数调用，因此具有高度可重用性。此函数还处理特殊数据信息（Collidable、Data1 和 Tile # 值），因此如果你想向编辑器窗口添加更多信息，可以在此处进行更改（或添加）。

```csharp
public void drawTileNumber(int x, int y, int tile)
{
    //save tilemap data
    tilemap[y * mapSize + x].tilenum = tile;

    //draw tile
    int sx = (tile % paletteColumns) * 33;
    int sy = (tile / paletteColumns) * 33;
    int dx = x * 32;
    int dy = y * 32;
    Rectangle src = new Rectangle(sx, sy, 32, 32);
    Rectangle dst = new Rectangle(dx, dy, 32, 32);
    gfx.DrawImage(picPalette.Image, dst, src, GraphicsUnit.Pixel);

    //print tilenum
    if (menuViewShowTileNum.Checked)
    {
        if (tile > 0)
        gfx.DrawString(tile.ToString(), fontArial, Brushes.White,
        x * 32, y * 32);
    }

    //print data value
    if (showDataToolStripMenuItem.Checked)
    {
        string data = tilemap[y * mapSize + x].data1;
        gfx.DrawString(data, fontArial, Brushes.White, x * 32,
        y * 32 + 10);
    }

    //print collidable state
    if (showCollidableToolStripMenuItem.Checked)
    {
        bool collidable = tilemap[y * mapSize + x].collidable;
        if (collidable)
            gfx.DrawString("C", fontArial, Brushes.White, x * 32 + 22,
                y * 32);
    }

    //save changes
    pictureBox1.Image = drawArea;
}
```

```csharp
public void redrawTilemap()
{
    for (int index = 0; index < mapSize * mapSize; index++)
    {
        int value = tilemap[index].tilenum;
        int x = index % mapSize;
        int y = index / mapSize;
        drawTileNumber(x, y, value);
    }
}
```

```csharp
public void drawSelectedTile()
{
    drawTileNumber(gridx, gridy, selectedPaletteTile);
}
```

```csharp
public void hideSelectionBox()
{
    //erase old selection box
    int oldx = selectedTile.oldIndex % mapSize;
    int oldy = selectedTile.oldIndex / mapSize;
    drawTileNumber(oldx, oldy, tilemap[selectedTile.oldIndex].tilenum);
}
```

接下来的两个函数会影响编辑器窗口：在编辑模式下绘制选择框，以及在编辑器中选中某个瓦片时填充瓦片数据字段。

```csharp
public void drawSelectionBox(int gidx, int gidy)
{
    hideSelectionBox();

    //remember current tile
    selectedTile.oldIndex = selectedTile.index;

    //draw selection box around tile
    int dx = gridx * 32;
    int dy = gridy * 32;
    Pen pen = new Pen(Color.DarkMagenta, 2);
    Rectangle rect = new Rectangle(dx + 1, dy + 1, 30, 30);
    gfx.DrawRectangle(pen, rect);

    //save changes
    pictureBox1.Image = drawArea;
}
```

```csharp
private void clickDrawArea(MouseEventArgs e)
{
    switch (e.Button)
    {
        case MouseButtons.Left:
            if (radioDrawMode.Checked)
            {
                drawSelectedTile();
            }
        else
        {
            //show selected tile # for editing
            selectedTile.x = gridx;
            selectedTile.y = gridy;
            selectedTile.index = gridy * mapSize + gridx;
            txtTileNum.Text = tilemap[selectedTile.index].tilenum.
                ToString();

            txtData1.Text = tilemap[selectedTile.index].data1;
            txtData2.Text = tilemap[selectedTile.index].data2;
            txtData3.Text = tilemap[selectedTile.index].data3;
            txtData4.Text = tilemap[selectedTile.index].data4;
            chkCollidable.Checked = tilemap[selectedTile.index].
                collidable;
            chkPortal.Checked = tilemap[selectedTile.index].portal;
            txtPortalX.Text = tilemap[selectedTile.index].portalx.
                ToString();
            txtPortalY.Text = tilemap[selectedTile.index].portaly.
                ToString();
            txtPortalFile.Text = tilemap[selectedTile.index].
                portalfile;

            //draw selection box
            drawSelectionBox(gridx, gridy);
        }
        break;

        case MouseButtons.Right:
            if (radioDrawMode.Checked)
                drawTileNumber(gridx, gridy, 0); //erase
            break;
    }
}
```

我将与你分享的最后一段代码（涉及瓦片编辑）结束了我们对基本编辑器逻辑代码的介绍。编辑器窗口由名为 pictureBox1 的 PictureBox 控件处理。当你将鼠标移动到控件上时，会触发 MouseMove 事件，并由 pictureBox1_MouseMove() 事件方法进行处理。当我们将鼠标移动到瓦片地图上时，我们确实希望编辑器在鼠标移动时显示每个瓦片的相关信息。同样，在编辑器中单击某个瓦片，会导致当前选中的调色板瓦片绘制到该位置，或者如果处于编辑模式，则会高亮显示编辑器窗口中的该瓦片，以便编辑该瓦片的数据字段。请注意，此代码的错误处理不多，因此请经常保存你的关卡！

```csharp
private void pictureBox1_MouseClick(object sender, MouseEventArgs e)
{
    clickDrawArea(e);
}

private void pictureBox1_MouseMove(object sender, MouseEventArgs e)
{
    gridx = e.X / 32;
    gridy = e.Y / 32;
    mousex = e.X;
    mousey = e.Y;
    lblMouseInfo.Text = "CURSOR " + e.X.ToString() + "," +
        e.Y.ToString() + " - GRID " + gridx.ToString() + "," +
        gridy.ToString();

    if (radioDrawMode.Checked)
    {
        int index = gridy * mapSize + gridx;
        txtTileNum.Text = tilemap[index].tilenum.ToString();
        txtData1.Text = tilemap[index].data1;
        txtData2.Text = tilemap[index].data2;
        txtData3.Text = tilemap[index].data3;
        txtData4.Text = tilemap[index].data4;
        chkCollidable.Checked = tilemap[index].collidable;
        chkPortal.Checked = tilemap[index].portal;
        txtPortalX.Text = tilemap[index].portalx.ToString();
        txtPortalY.Text = tilemap[index].portaly.ToString();
        txtPortalFile.Text = tilemap[index].portalfile;
    }
    clickDrawArea(e);
}
```

```csharp
private void Form1_Load(object sender, EventArgs e){}
```

```csharp
private void palette_MouseMove(object sender, MouseEventArgs e)
{
    if (e.X < paletteColumns * 33)
    {
        gridx = e.X / 33;
        gridy = e.Y / 33;
        paletteIndex = gridy * paletteColumns + gridx;
        lblTileInfo.Text = "TILE #" + paletteIndex + " : " +
            gridx.ToString() + " , " + gridy.ToString();
        lblSelected.Text = "SELECTED: " + selectedPaletteTile.
            ToString();
    }
}
```

```csharp
private void palette_MouseClick(object sender, MouseEventArgs e)
{
    if (e.X < paletteColumns * 33)
    {
        gridx = e.X / 33;
        gridy = e.Y / 33;

        switch (e.Button)
        {
            case MouseButtons.Left:
                selectedPaletteFile = gridy * paletteColumns + gridx;
                setSelectedTile();
                break;
        }
    }
}
```

那么，接下来最重要的问题——加载和保存呢？在选择和编辑瓦片地图后，这绝对是关卡编辑器中最重要的功能！好吧，如果你以前从未尝试过使用 XML 文件加载或保存数据，那么这对你的帮助将不仅限于这个关卡编辑器项目，因为在 Visual C# 或 Visual Basic 的 .NET 环境中使用 XML 非常普遍，而了解如何读写 XML 是一项宝贵的技能。这里还有几个我尚未解释的先决条件，但它们是 GUI 的一部分——必须将 OpenFileDialog 和 SaveFileDialog 控件添加到窗体中，并且它们应该命名为 openFileDialog1 和 saveFileDialog1。读取 XML 文件的关键是一个名为 XmlDocument 的类，在 XmlNodeList、XmlNode 和 XmlElement 的协助下进行。这些类共同工作以检索 XML 数据并使其易于读取。

```csharp
//helper function for loadTilemapfile
private string getElement(string field, ref XmlElement element)
{
    string value = "";
    try
    {
        value = element.GetElementsByTagName(field)[0].InnerText;
    }
    catch (Exception e)
    {
        Console.WriteLine(e.Message);
    }
    return value;
}
```





```csharp
private void loadTilemapFile()
{
    //display the open file dialog
    openFileDialog1.DefaultExt = ".level*";
    openFileDialog1.Filter = "Tilemap Files|*.level*";
    openFileDialog1.Multiselect = false;
    openFileDialog1.Title = "Load Level File";
    openFileDialog1.InitialDirectory = Environment.CurrentDirectory;
    DialogResult result = openFileDialog1.ShowDialog();
    if (result != DialogResult.OK) return;
    g_filename = openFileDialog1.SafeFileName;
    this.Cursor = Cursors.WaitCursor;

    try
    {
        XmlDocument doc = new XmlDocument();
        doc.Load(g_filename);
        XmlNodeList list = doc.GetElementsByTagName("tiles");
        foreach (XmlNode node in list)
        {
            XmlElement element = (XmlElement)node;

            //read data fields
            int index = Convert.ToInt32(getElement("index", ref element));
            tilemap[index].tileNum = Convert.ToInt32(getElement("value", ref element));
            tilemap[index].data1 = getElement("data1", ref element);
            tilemap[index].data2 = getElement("data2", ref element);
            tilemap[index].data3 = getElement("data3", ref element);
            tilemap[index].data4 = getElement("data4", ref element);
            tilemap[index].collidable = Convert.ToBoolean(
                getElement("collidable", ref element));
            tilemap[index].portal = Convert.ToBoolean(
                getElement("portal", ref element));
            tilemap[index].portalX = Convert.ToInt32(
                getElement("portalx", ref element));
            tilemap[index].portalY = Convert.ToInt32(
                getElement("portaly", ref element));
            tilemap[index].portalFile = "";
        }
        redrawTilemap();
    }
    catch (Exception es)
    {
        MessageBox.Show(es.Message);
    }
    this.Cursor = Cursors.Arrow;
}

private void saveTilemapFile()
{
    if (g_filename.Length == 0)
    {
        saveTilemapFileAs();
        return;
    }

    this.Cursor = Cursors.WaitCursor;

    try
    {
        System.Data.DataSet ds;
        ds = new DataSet();

        //create xml schema
        System.Data.DataTable table;
        table = new DataTable("tiles");

        //add an autoincrement column
        DataColumn column1 = new DataColumn();
        column1.DataType = System.Type.GetType("System.Int32");
        column1.ColumnName = "tile";
        column1.AutoIncrement = true;
        table.Columns.Add(column1);

        //add index key
        DataColumn[] keys = new DataColumn[1];
        keys[0] = column1;
        table.PrimaryKey = keys;

        //tilemap data columns
        DataColumn column2 = new DataColumn();
        column2.DataType = System.Type.GetType("System.Int32");
        column2.ColumnName = "value";
        table.Columns.Add(column2);

        DataColumn data1 = new DataColumn();
        data1.DataType = System.Type.GetType("System.String");
        data1.ColumnName = "data1";
        table.Columns.Add(data1);

        DataColumn data2 = new DataColumn();
        data2.DataType = System.Type.GetType("System.String");
        data2.ColumnName = "data2";
        table.Columns.Add(data2);

        DataColumn data3 = new DataColumn();
        data3.DataType = System.Type.GetType("System.String");
        data3.ColumnName = "data3";
        table.Columns.Add(data3);

        DataColumn data4 = new DataColumn();
        data4.DataType = System.Type.GetType("System.String");
        data4.ColumnName = "data4";
        table.Columns.Add(data4);

        DataColumn column4 = new DataColumn();
        column4.DataType = System.Type.GetType("System.Boolean");
        column4.ColumnName = "collidable";
        table.Columns.Add(column4);

        DataColumn portal = new DataColumn();
        portal.DataType = System.Type.GetType("System.Boolean");
        portal.ColumnName = "portal";
        table.Columns.Add(portal);

        DataColumn portalx = new DataColumn();
        portalx.DataType = System.Type.GetType("System.Int32");
        portalx.ColumnName = "portalx";
        table.Columns.Add(portalx);

        DataColumn portaly = new DataColumn();
        portaly.DataType = System.Type.GetType("System.Int32");
        portaly.ColumnName = "portaly";
        table.Columns.Add(portaly);

        DataColumn portalfile = new DataColumn();
        portalfile.DataType = System.Type.GetType("System.String");
        portalfile.ColumnName = "portalfile";
        table.Columns.Add(portalfile);

        //copy tilemap array into datatable
        int index = 0;
        for (int n=0; n<mapSize*mapSize; n++)
        {
            DataRow row = table.NewRow();
            row["value"] = tilemap[index].tileNum;
            row["data1"] = tilemap[index].data1;
            row["data2"] = tilemap[index].data2;
            row["data3"] = tilemap[index].data3;
            row["data4"] = tilemap[index].data4;
            row["collidable"] = tilemap[index].collidable;
            row["portal"] = tilemap[index].portal;
            row["portalx"] = tilemap[index].portalx;
            row["portaly"] = tilemap[index].portaly;
            row["portalfile"] = tilemap[index].portalfile;
            table.Rows.Add(row);
            index++;
        }

        //save xml file
        table.WriteXml( g_filename );
        ds.Dispose();
        table.Dispose();
    }
    catch (Exception es)
    {
        MessageBox.Show(es.Message);
    }
    this.Cursor = Cursors.Arrow;
}
```

## 升级！

本章非常精彩，因为它展示了如何创建我们自己的自定义游戏开发工具——关卡编辑器！你现在至少对关卡编辑器的工作原理有了初步的了解，因此在创建和编辑游戏关卡时，可以根据需要对其进行修改。这是地下城爬行者游戏的基石之一！如果没有为玩家创建可探索的游戏关卡的能力，我们还能称之为 RPG 吗？瓦片地图是游戏中最重要的部分，因为它是基础——确切地说，它是*世界*，我们的角色将在其上行走。你可以创建一片广袤的沙漠或一片生机勃勃的绿色世界，并用植被、道路甚至建筑物来填充它。当然，在*地下城*里，可没有这样的奢侈！我希望你已经做好准备，去与地球深处的邪恶生物战斗，因为我们要去的地方就是那里。

# 第 7 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_153_0.png)

## 渲染地下城关卡

在本章中，我们将迈入一个新世界的第一步：我们将学习如何加载使用上一章开发的自定义关卡编辑器创建的游戏关卡。这个编辑器在游戏玩法方面给了我们相当大的自由度，我们将在本章中探索与游戏世界相关的一些游戏玩法可能性。你将学习基于瓦片的滚动技术，了解如何使用“部分瓦片”缓冲滚动算法创建滚动显示。我们将使用自定义关卡编辑器程序中的关卡数据来构建游戏世界。通过使用一个大约与屏幕大小相同的小型表面，将瓦片绘制到缓冲区中，以产生平滑滚动的游戏世界。由此产生的瓦片滚动引擎是地下城爬行者游戏的基础。

本章将涵盖以下内容：

- 地下城映射
- 加载并绘制地图/关卡文件
- 基于瓦片的滚动简介
- 滚动基于瓦片的游戏世界
- 每瓦片滚动
- 每像素滚动

## 地下城映射

在本章中，我们将专注于渲染单个关卡的瓦片地图，并开始通过在视口中滚动来与关卡进行交互。这使得可以使用一个更小的视口来浏览一个大型关卡。目标是尽可能将更多功能集成到单个关卡的可读性和交互性中，因为同样的功能（例如防止角色穿过固体对象）也适用于任何关卡。让游戏世界的一小部分运行起来，意味着整个游戏世界可以仅根据关卡编辑器文件由游戏引擎渲染。

这就是我们所说的数据驱动编程——数据描述应该发生什么，而源代码根据已知规则处理数据。因此，我们在这里所做的是将专业软件工程方法论应用到我们的角色扮演游戏引擎中。当你想要为游戏添加新功能，并且该功能基于关卡文件中的属性添加到引擎中时，那么你创建的每个关卡都会突然拥有该功能。例如，让我们考虑碰撞瓦片，因为这是我们不久将要讨论的功能。关卡编辑器允许我们指定哪些瓦片是可碰撞的，哪些瓦片可以穿过。可碰撞的瓦片应该阻止玩家穿过它们。或者换句话说：游戏应该防止玩家穿过地图上的可碰撞（或者说固体）瓦片。通过在编辑器中设置属性，任何瓦片都可以变成固体。(顺便说一句，我们将在下一章中深入探讨穿过关卡并测试与墙壁碰撞的内容。)

## 基于瓦片的地下城

我们将要创建的地下城应该有上一层或下一层的进入方式，较低的层级包含越来越难对付的怪物。因此，我们需要使用自己的关卡编辑器创建许多瓦片地图，而不仅仅是一个大型游戏世界（就像 Visual Basic 姐妹本书中那样）。正如你在上一章中所学，我们的瓦片地图最大尺寸为 128 瓦片宽、128 瓦片高，总分辨率为 4096x4096 像素。我们需要关注的是顶层“镇”，它应该提供玩家的基本需求，例如治疗、武器、护甲等。与镇直接相连的是地下城的第一层。因此，镇将是第 0 层，而第一层地下城将是第 1 层。在该第一层地下城的



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_155_0.png)

图 7.1
关卡编辑器窗口可调整大小，以适应大型宽屏显示器。

地牢将是一段通向第 2 关的楼梯。图 7.1 显示了放大后的关卡编辑器，以便在编辑器窗口中显示更多第一关的内容。

但是，我们不必为每张地图都 *实际使用* 那么大的尺寸。通过使用 `collidable` 属性定义区域，我们可以将玩家的移动限制在被墙壁包围的较小区域内。虽然瓦片地图将保持固定为 128x128，但我们可以使用更小的区域，并通过传送门组合多个瓦片地图来创建更大的区域。游戏玩法的可能性是无穷无尽的！如果你打算创建包含小关卡的地牢爬行游戏，那么你可以在单个瓦片地图上放置四个或更多关卡。请注意图 7.2 中的微型示例地牢仅占据大约 25 个瓦片宽——瓦片地图最多可处理 128 个！这有点涉及设计领域，但我建议按关卡编号成比例地增加关卡大小。让玩家通过快速完成关卡来获得一些早期成功，并使更深层的地牢关卡更大、更危险！因此，随着玩家角色等级的提升，他或她将 *向下* 进入地牢的更深处。还要考虑地牢中游戏的时长。如果只有 20 个关卡，且玩家每个关卡能在五分钟或更短时间内完成，那么整个游戏大约在一个半小时内就能通关。决定你想给玩家多少游戏时长，并相应地设计关卡。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_156_0.png)

图 7.2 添加细节（例如墙角）可提高地牢关卡的真实感。

图 7.2 显示了第一个地牢关卡，墙壁上添加了一些角落瓦片以提高关卡的真实感。我建议你主要使用垂直和水平墙壁瓦片快速拼凑关卡设计，在基本布局按你想要的样子完成后，再添加这样的细节。

此外，还要注意玩家的等级。你希望他在角色只有 3 级或 4 级时就通关游戏吗？那将剥夺玩家使用高级技能的乐趣！请记住，这是一款角色扮演游戏，最重要的是让玩家在升级角色时获得乐趣。如果一切结束得太快，那么花时间创建角色对玩家来说将显得是极大的时间浪费。让玩家根据地牢的难度升级。如果有必要，回收关卡以增加地牢中的关卡总数。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_157_0.png)

图 7.3 为实心墙壁瓦片添加可碰撞属性。

放置好所有墙壁瓦片后，你可以为每个瓦片设置可碰撞属性。首先，单击瓦片地图关卡编辑器窗口左下角的编辑模式按钮。这将把编辑器切换到瓦片编辑模式。然后，勾选可碰撞复选框以启用所选瓦片的碰撞，如图 7.3 所示。现在，为了加快速度，空格键已设置为切换可碰撞属性，因此只需单击一个瓦片并按空格键即可快速浏览关卡。

我要再次强调，当使用带有传送门瓦片的关卡文件时（我们将在第 9 章中介绍），游戏世界确实没有限制。当进入传送门时，游戏会将玩家传送到新位置。通过使用传送门文件以及坐标，我们甚至可以完全加载一个新的关卡文件，并使用相同的技术将玩家定位在该新文件中的任何位置。此外，传送玩家将几乎是瞬时的。这意味着，你可以通过在一边创建一条传送门瓦片条来创建一个边缘无缝的巨大关卡，这样当玩家到达该边缘时，玩家会继续向同一方向行走，并被包裹回起点。另外，如果两个关卡文件都设计了无缝边缘，玩家将永远不知道他刚刚进入了一个新的关卡文件！这可以营造出比实际更大的游戏世界的印象（有点像《星际迷航》中的全息甲板）。

要快速为所有实心瓦片设置可碰撞属性，可以使用动作菜单，其中有一个名为“自动设置可碰撞”的选项。首先，在调色板中选择一个作为基础“地面”瓦片的瓦片，执行操作时将跳过该瓦片。然后，在动作菜单中选择“自动设置可碰撞”项。这将使除所选瓦片外的每个瓦片都设置可碰撞属性！真是个省时的好方法！

## 加载和绘制关卡文件

我们在上一章中开发的自定义关卡编辑器生成包含游戏关卡信息的 XML 文件。我们可以加载 XML 文件

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_158_0.png)

图 7.4 使用“自动设置可碰撞”操作。

使用 System.Xml 命名空间中的 .NET 类——因此加载不是问题。渲染关卡是我们将重点关注的地方。首先，让我们只看看从关卡文件加载数据，并用它渲染一屏瓦片作为起点。到目前为止，我们只在编辑器中看到过游戏关卡，但现在我们将能够使用 C# 代码渲染关卡。要渲染关卡，我们需要两样东西：1) .xml 文件中的瓦片地图数据；以及 2) 存储在位图文件中的源瓦片。关卡文件描述了游戏关卡中每个位置应表示的瓦片编号。

以下是关卡查看器的源代码。此示例不知道如何滚动，但这是一个不错的起点。图 7.5 显示了我们第一次尝试渲染游戏关卡的结果。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_159_0.png)

图 7.5 关卡查看器演示仅显示游戏世界的左上角。

```
using System;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
using System.Xml;

namespace Level_Viewer
{
    public partial class Form1 : Form
    {
        public struct tilemapStruct
        {
            public int tilenum;
            public string data1;
            public bool collidable;
        }

        const int COLUMNS = 5;
        private Bitmap bmpTiles;
        private Bitmap bmpSurface;
        private PictureBox pbSurface;
        private Graphics gfxSurface;
        private Font fontArial;
        private tilemapStruct[] tilemap;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            this.Text = "Level Viewer";
            this.Size = new Size(800 + 16, 600 + 38);

            //create tilemap
            tilemap = new tilemapStruct[128 * 128];

            //Set up level drawing surface
            bmpSurface = new Bitmap(800, 600);
            pbSurface = new PictureBox();
            pbSurface.Parent = this;
        }
    }
}
```

```
pbSurface.BackColor = Color.Black;
pbSurface.Dock = DockStyle.Fill;
pbSurface.Image = bmpSurface;
gfxSurface = Graphics.FromImage(bmpSurface);

//create font
fontArial = new Font("Arial Narrow", 8);

//load tiles bitmap
bmpTiles = new Bitmap("palette.bmp");

//load the tilemap
loadTilemapFile("level1.level");
drawTilemap();
}

private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    bmpSurface.Dispose();
    pbSurface.Dispose();
    gfxSurface.Dispose();
}

private void loadTilemapFile(string filename)
{
    try
    {
        XmlDocument doc = new XmlDocument();
        doc.Load(filename);
        XmlNodeList nodelist = doc.GetElementsByTagName("tiles");
        foreach (XmlNode node in nodelist)
        {
            XmlElement element = (XmlElement)node;
            int index = 0;
            int value = 0;
            string data1 = "";
            bool collidable = false;

            //read tile index #
```





```csharp
index = Convert.ToInt32(element.GetElementsByTagName(
    "tile")[0].InnerText);
//read tilenum
value = Convert.ToInt32(element.GetElementsByTagName(
    "value")[0].InnerText);
//read datal
datal = Convert.ToString(element.GetElementsByTagName(
    "datal")[0].InnerText);
//read collidable
collidable = Convert.ToBoolean(element.GetElementsByTagName(
    "collidable")[0].InnerText);
tilemap[index].tilenum = value;
tilemap[index].datal = datal;
tilemap[index].collidable = collidable;
}
```

```csharp
catch (Exception es)
{
    MessageBox.Show(es.Message);
}
```

```csharp
private void drawTilemap()
{
    for (int x = 0; x < 25; x++)
        for (int y = 0; y < 19; y++)
            drawTileNumber(x, y, tilemap[y * 128 + x].tilenum);
}
```

```csharp
public void drawTileNumber(int x, int y, int tile)
{
    //draw tile
    int sx = (tile % COLUMNS) * 33;
    int sy = (tile / COLUMNS) * 33;
    Rectangle src = new Rectangle(sx, sy, 32, 32);
    int dx = x * 32;
    int dy = y * 32;
    gfxSurface.DrawImage(bmpTiles, dx, dy, src, GraphicsUnit.Pixel);
    //save changes
    pbSurface.Image = bmpSurface;
}

private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    if (e.KeyCode == Keys.Escape)
        Application.Exit();
}
}
}
```

## 平铺滚动简介

什么是滚动？在当今以 3D 为所有人关注焦点的游戏世界中，发现从未听说过滚动的玩家和程序员并不奇怪。真可惜！现代游戏的传承源远流长，引人入胜，直至今日仍然相关，即使它不被理解或欣赏。主机行业在滚动方面投入了大量精力和价值，特别是在任天堂 DS/DSi/3DS 等掌上系统上。滚动是显示较大虚拟游戏世界中小窗口的过程。滚动显示有三种基本方式：

- 加载大型平铺位图图像
- 在运行时由瓦片创建大型位图
- 直接在屏幕上绘制瓦片

图 7.6 说明了滚动的概念，本质上，它涉及使用一个大型游戏世界，其中只有很小一部分在任何时候通过屏幕可见。

滚动的关键是在虚拟游戏世界中有东西可以在滚动窗口（或屏幕）上显示。另外，我应该指出，整个屏幕不必用作滚动窗口。在滚动射击游戏中，通常使用整个屏幕，但角色扮演游戏通常在屏幕上使用较小的窗口进行滚

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_164_0.png)

图 7.6 滚动窗口显示较大游戏世界的一小部分。

屏幕进行滚动，使用屏幕的其余部分进行游戏（战斗、物品栏等）和玩家/队伍信息，如图 7.7 所示。

你可以在虚拟游戏世界中显示一张代表当前关卡（或地图）的巨大位图图像，然后将该虚拟世界的一部分复制到屏幕上。这是最简单的滚动形式。另一种方法是在运行时使用瓦片创建游戏世界。假设我们有一个包含预渲染游戏世界图像的大型位图文件。然后你会加载该大型位图并将其的一部分复制到屏幕上，该部分将代表当前滚动位置。

## 构建平铺图像

乍一看，使用单个大位图的理论似乎合理，但这种滚动方法有一个非常严重的限制。当你创建游戏世界时，重点在于与该游戏世界进行交互。用于渲染游戏世界的单个大位图会阻止你实际跟踪玩家在地图上的位置，以及地图上有哪些其他对象。在基于瓦片的游戏世界中，每个瓦片由一个数字表示，该数字

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_165_0.png)

图 7.7 有些游戏使用游戏屏幕的较小部分作为滚动窗口。

具有意义。包含树木的瓦片不可通行，而草地瓦片可以行走。当然，你可以创建一个新数组或其他方法来跟踪游戏世界中的玩家、各种敌人和对象，但这需要大量额外工作。有更好的方法。高速滚动街机游戏会自动水平或垂直滚动，在玩家载具（通常由飞机或飞船表示）下方显示地面、空中或空间地形。此类游戏的重点是让动作快速移动，以至于玩家没有机会从一波敌人休息到下一波。

## 瓦片缓冲区

平铺是一个过程，实际上没有背景，只是一组小图像的数组，在绘制时构成背景。换句话说，它是一个虚拟背景，与完整的位图背景相比占用的内存非常少。在学习关卡编辑器后，你已经熟悉平铺的工作原理，但你可能在想：如何加载瓦片并从关卡文件创建滚动游戏世界？

滚动街机游戏中的大多数关卡都非常大，由成千上万个瓦片组成，方向各异（通常只是上下滚动——垂直——或从左到右）。这类游戏大多被称为射击游戏，尽管水平滚动游戏通常是平台游戏（例如最初的马里奥游戏）。不仅普通的马里奥游戏有大型滚动关卡，而且这些关卡还有视差层，使远处的背景滚动速度比玩家角色行走的层更慢。

在开发新游戏时，我发现将瓦片逐个存储到新图像中很有帮助，以便在开发游戏的同时为游戏构建一组新的瓦片。这也有助于将瓦片数量保持在较小的数字。如果你有一个包含数百个瓦片的巨大瓦片地图，而你在开发早期只需要其中几个，那么你必须弄清楚每个瓦片必须绘制在哪里，并且必须处理内存中的纹理。

## 世界的垫脚石

绘制瓦片以填充游戏世界的过程让我想起铺设垫脚石，平铺是对此工作原理的完美类比。基本上，较大图案的瓦片从左到右、从上到下按此顺序铺设。第一行逐个瓦片添加，一直铺到另一端；然后从左到右填充下一行，依此类推，直到整个地图填满。根本不使用单个大位图——那是业余做法。另一种可能性是，你可以继续使用单个大位图，但在运行时创建该位图，并根据地图文件和瓦片图像用瓦片填充它。虽然此解决方案会即时生成游戏世界，但代表游戏世界的结果纹理将需要几千兆字节的内存，这不可行。

## 瓦片渲染理论

现在你已经很好地了解了什么是滚动，以及如何编辑瓦片地图和导出它们，让我们来看看在屏幕上实际绘制滚动瓦片地图的基本理论和代码。滚动大型游戏世界的问题是，需要太多内存来创建内存中的纹理以包含整个游戏世界（即使将地图分成多个部分）。你无法创建单个纹理来容纳整个游戏世界，因为大多数关卡都太大了！它会消耗如此多的内存以至于程序甚至无法运行，即使运行了，那也是编写游戏的*糟糕*方式。毕竟，我们谈论的是老式滚动，来自视频游戏系统内存微小的时代——比如 64 KB！我们肯定能弄清楚他们当时是怎么做到的。

让我们来看看一种支持超大地图且使用极少内存的瓦片渲染方法。事实上，此处开发的平铺滚动器所需的所有内存只是用于瓦片的位图、包含所有瓦片值的数组，加上一个屏幕大小的纹理。（换句话说，不需要比背景图像更多的内存。）由数百万个瓦片组成的地图可以由此瓦片引擎渲染，并且只需要很小的内存占用。

图 7.8 显示了叠加了滚动窗口的游戏世界，因此你可以看到屏幕如何代表游戏世界的一部分。查看此图时，想象不存在包含此游戏世界地图的图像，只有

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_167_0.png)

图 7.8
一个小型游戏关卡示例。





tile numbers 的虚拟数组。这些瓦片仅根据图中变暗部分可见的内容绘制到屏幕上。你看到地图周围的岩石边框了吗？在开发新的瓦片滚动器时，边框很有帮助，因为它显示边界，使你能够根据滚动位置确定滚动视图是否显示在正确的位置。（换句话说，当到达“世界”边缘时应该停止滚动，但不应跳过任何瓦片。）

现在假设你使用的屏幕分辨率为800x600，因为这是一个很好的分辨率：它相对较小，因此屏幕更新速度快，但又足够大，可以在屏幕上显示大量细节而不显得拥挤。我们甚至可能想在某个时候升级到1024x768。

有一个简单的计算可以相对轻松地给出瓦片编号以及部分瓦片值。你熟悉取模运算吗？这是一种数学运算，用于产生除法运算的余数。让我给你一个简单的例子：

```
10/5 = 2
```

这足够简单，可以理解，对吧？当你使用不能整除的数字时会发生什么？

```
10/3 = 3.33333333
```

这是一个问题，因为余数不是整数，而且我们在这里谈论的是像素！你不能处理像素的一部分！但是，你可以处理瓦片的一部分，因为瓦片由许多像素组成。这里以完整的瓦片为单位思考，让我们再看看那个除法：

```
10/3 = 3, with a remainder of 0.33333333
```

现在让我使用与当前问题更相关的数字：

```
800/64 = 12.5
```

这表示一个计算，它返回在宽度为800像素的屏幕上能容纳的瓦片数量（假设瓦片宽64像素）。当你编写滚动器时，12.5个瓦片是什么意思？0.5表示必须绘制的瓦片的一部分；因此，我称之为部分瓦片滚动。切换到32x32像素瓦片会使屏幕至少在水平方向上能够整除（32x32水平方向可容纳25个瓦片，垂直方向可容纳18.75个瓦片）。

事情变得很有趣了！在你将瓦片绘制到屏幕上，并且想要填充剩余0.5个瓦片时，你可以这样计算瓦片大小：

```
64 x 0.5 = 32
```

也就是说，必须绘制部分瓦片的32像素，以处理与地图上的瓦片边缘未对齐的滚动边缘。与其跟踪余数，不如有一种更简单的方法来计算必须绘制的瓦片部分，以像素为单位：

```
800 % 64 = 32
```

### 提示

> 取模运算符（C#中的"%”）类似于乘法、除法、加法和减法等运算符，但它只是返回除法的余数，这对于我们这里的目的非常有用。

尽量不要从屏幕的角度思考滚动，因为整个讨论都围绕内存中的瓦片地图（瓦片数据本身）展开。瓦片数据在绘制到屏幕时会扩展为完整的瓦片，但在此之前，这些瓦片可以被视为一个巨大的虚拟游戏世界，滚动窗口就是从中绘制出来的。

在进入源代码之前，先尝试另一个问题，让你掌握计算部分瓦片的诀窍。假设滚动位置在地图上的(700,0)，瓦片再次为64x64。起始瓦片是什么，部分瓦片的值是多少（以像素为单位）？要计算地图数据数组中的第一个瓦片位置，只需丢弃小数部分，它表示余数：

```
700 / 64 = 10.9375 (10 whole tiles plus a partial tile)
```

接下来，你确实想保留余数，并且实际上要丢弃瓦片位置本身，因为现在你关心的是像素。

```
700 % 64 = 60
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_170_0.png)

图7.9
在位置(700,0)执行部分瓦片计算的示例。

要验证此计算是否正确，可以执行以下操作：

```
64 x 0.9375 = 60
```

取模运算符通过跳过中间步骤极大地帮助了此计算。它直接提供余数值，给出必须从部分瓦片绘制的精确像素数量，以填充屏幕的顶部和左侧边缘。我在图7.9中展示了该计算，该图基于64x64像素瓦片。

准备好再试一次了吗？这次，计算滚动窗口在(372,489)处的X和Y位置的瓦片编号和部分瓦片值。下面是答案，但在查看之前，看看你能否自己算出来……

首先是X值：

```
372 / 64 = 5.8125 (tile X = 5)
64 x 0.8125 = 52 (pixels)
```

现在是Y值：

```
489 / 64 = 7.640625 (tile Y = 7)
64 x 0.640625 = 41 (pixels)
```

相同的计算适用于任何大小的瓦片，从16x16到32x32或任何其他大小。

## 每瓦片滚动

一次滚动一个瓦片的关卡滚动效果相当不错，特别是如果你需要在节奏非常快的游戏中获得极高性能。当然，角色扮演游戏不是那种紧张快节奏的滚动游戏，但我们仍然需要良好的性能。对于RPG，我们需要更慢、更精确的滚动，而全瓦片滚动器无法实现这一点。我们需要的是按像素速率的子瓦片滚动。让我们先学习全瓦片方法，因为这可能对另一两个游戏有用，然后我们再看看子瓦片方法。

### 全瓦片滚动

对于基于瓦片的全瓦片滚动器，我们将跟踪与整个瓦片相关的滚动位置，瓦片宽度和高度为32x32，这是有效的滚动速率（因为每个瓦片宽32像素）。关卡滚动器演示（如图7.10所示，下面列出）确实允许你移动并查看整个关卡，但一次只能移动一步。这个滚动器有某种吸引人的地方。我喜欢它的精确性，一次移动一个完整的瓦片，我认为这非常适合回合制战争游戏或文明类游戏。我们将只浏览与之前示例不同的关卡滚动器演示的重要代码。LoadTilemapFile()函数在之前的示例中已经展示过，因此我们将跳过任何我们已经见过的此类函数。

要跟踪滚动位置：

```
private PointF scrollPos = new PointF(0, 0);
```

现在是Form1_Load：

```
private void Form1_Load(object sender, EventArgs e)
{
    this.Text = "Level Scroller";
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_172_0.png)

图7.10
关卡滚动器演示以一个瓦片为增量滚动游戏世界。

```
this.Size = new Size(800 + 16, 600 + 38);

//create tilemap
tilemap = new tilemapStruct[128 * 128];

//set up level drawing surface
bmpSurface = new Bitmap(800, 600);
pbSurface = new PictureBox();
pbSurface.Parent = this;
pbSurface.BackColor = Color.Black;
pbSurface.Dock = DockStyle.Fill;
pbSurface.Image = bmpSurface;
gfxSurface = Graphics.FromImage(bmpSurface);

//create font
fontArial = new Font("Arial", 18);
//load tiles bitmap
bmpTiles = new Bitmap("palette.bmp");
//load the tilemap
loadTilemapFile("level1.level");
drawTilemap();
}
```

drawTilemap()函数假设我们有一个800x600的显示器。（800 / 32 = 水平方向25个瓦片，600 / 32 = 垂直方向19个瓦片。）

```
private void drawTilemap()
{
    int tilenum, sx, sy;
    for (int x = 0; x < 25; x++)
    for (int y = 0; y < 19; y++)
    {
        sx = (int)scrollPos.X + x;
        sy = (int)scrollPos.Y + y;
        tilenum = tilemap[sy * 128 + sx].tilenum;
        drawTileNumber(x, y, tilenum);
    }
}
//print scroll position
string text = "Scroll " + scrollPos.ToString();
gfxSurface.DrawString(text, fontArial, Brushes.White, 10, 10);
}
```

drawTileNumber()函数使用取模运算符从瓦片调色板图像中绘制瓦片（该图像看起来像是一个垂直条，横向有五个瓦片，在前一章中显示）。此函数不处理前面讨论的部分瓦片滚动，但确实使用相同的取模运算符来实现类似目的，即从源图像中绘制一个瓦片。相同的函数可以在关卡编辑器的源代码中找到。

```
public void drawTileNumber(int x, int y, int tile)
{
    //draw tile
```





```csharp
int sx = (tile % COLUMNS) * 33;
int sy = (tile / COLUMNS) * 33;
Rectangle src = new Rectangle(sx, sy, 32, 32);
int dx = x * 32;
int dy = y * 32;
gfxSurface.DrawImage(bmpTiles, dx, dy, src, GraphicsUnit.Pixel);

//save changes
pbSurface.Image = bmpSurface;
}
```

Form1_KeyUp() 事件确实是本程序中触发操作的部分。基于用户输入，瓦片地图会在新的滚动位置重新绘制。drawTilemap() 函数负责在窗口中以瓦片地图的正确位置填充瓦片。

```csharp
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
    case Keys.Escape:
        Application.Exit();
        break;

    case Keys.Up:
    case Keys.W:
        scrollPos.Y -= 1;
        if (scrollPos.Y < 0) scrollPos.Y = 0;
        drawTilemap();
        break;

    case Keys.Down:
    case Keys.S:
        scrollPos.Y += 1;
        if (scrollPos.Y > 127 - 19) scrollPos.Y = 127 - 19;
        drawTilemap();
        break;

    case Keys.Left:
    case Keys.A:
        scrollPos.X -= 1;
        if (scrollPos.X < 0) scrollPos.X = 0;
        drawTilemap();
        break;

    case Keys.Right:
    case Keys.D:
        scrollPos.X += 1;
        if (scrollPos.X > 127 - 25) scrollPos.X = 127 - 25;
        drawTilemap();
        break;
    }
}
```

## 全瓦片平滑滚动

前面的示例展示了如何每次按键滚动一块瓦片，这对于回合制游戏可以工作，但除此之外太慢了。我们现在来看看如何在按住键时进行滚动，而无需用户反复敲击按键。此示例与前面示例的主要区别在于：使用一个标志来跟踪 Up、Down、Left 和 Right 键的按下和释放状态。只要有键被按住，地图就会向该方向继续滚动。平滑滚动器演示如图 7.11 所示。其代码如下。由于只做了少量更改，因此仅显示修改后的代码。

平滑滚动所需的新数据如下：

```csharp
public struct keyStates
{
    public bool up, down, left, right;
}
private PointF oldScrollPos = new PointF(-1, -1);
private keyStates keyState;
private Timer timer1;
```

用于新平滑滚动程序的更新后的 Form1_Load 如下：

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    this.Text = "Smooth Scroller";
    this.Size = new Size(800 + 16, 600 + 38);
    fontArial = new Font("Arial", 18);
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_176_0.png)

图 7.11 平滑滚动器演示能快速且平滑地滚动游戏世界。

```csharp
//set up level drawing surface
bmpSurface = new Bitmap(800, 600);
pbSurface = new PictureBox();
pbSurface.Parent = this;
pbSurface.BackColor = Color.Black;
pbSurface.Dock = DockStyle.Fill;
pbSurface.Image = bmpSurface;
gfxSurface = Graphics.FromImage(bmpSurface);
//create tilemap
tilemap = new tilemapStruct[128 * 128];

bmpTiles = new Bitmap("palette.bmp");
loadTilemapFile("level1.level");
//create the timer
timer1 = new Timer();
timer1.Interval = 20;
timer1.Enabled = true;
timer1.Tick += new EventHandler(timer1_tick);
}
```

键处理方法会在 keyStates 结构体变量中设置相应的属性，以便程序知道何时按住或释放了按键。

```csharp
private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Up:
        case Keys.W:
            keyState.up = true;
            break;
        case Keys.Down:
        case Keys.S:
            keyState.down = true;
            break;
        case Keys.Left:
        case Keys.A:
            keyState.left = true;
            break;
        case Keys.Right:
        case Keys.D:
            keyState.right = true;
            break;
    }
}
```

```csharp
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
    case Keys.Escape:
        Application.Exit();
        break;
    case Keys.Up:
    case Keys.W:
        keyState.up = false;
        break;
    case Keys.Down:
    case Keys.S:
        keyState.down = false;
        break;
    case Keys.Left:
    case Keys.A:
        keyState.left = false;
        break;
    case Keys.Right:
    case Keys.D:
        keyState.right = false;
        break;
    }
}
```

此示例背后的“引擎”基于名为 timer1 的 Timer 控件，timer1_tick() 函数会定期触发，这使得程序成为实时程序。即使没有进行滚动，该函数仍会以快速节奏导致瓦片地图重新绘制。

```csharp
private void timer1_tick(object sender, EventArgs e)
{
    if (keyState.up)
    {
        scrollPos.Y -= 1;
        if (scrollPos.Y < 0) scrollPos.Y = 0;
    }
    if (keyState.down)
    {
        scrollPos.Y += 1;
        if (scrollPos.Y > 127 - 19) scrollPos.Y = 127 - 19;
    }
    if (keyState.left)
    {
        scrollPos.X -= 1;
        if (scrollPos.X < 0) scrollPos.X = 0;
    }
    if (keyState.right)
    {
        scrollPos.X += 1;
        if (scrollPos.X > 127 - 25) scrollPos.X = 127 - 25;
    }
    drawTilemap();
    string text = "Scroll " + scrollPos.ToString();
    gfxSurface.DrawString(text, fontArial, Brushes.White, 10, 10);
}
```

## 子瓦片滚动

最后，我们来谈谈子瓦片滚动，这个术语指的是以小于一块完整瓦片的增量进行滚动，例如一次一个像素。在前面的示例中，关卡一次移动一块瓦片——即一次一整行或一整列。这是在游戏世界中移动的一种好且快速的方式，也是当你需要在关卡中非常快速地从一个位置瞬移或跳转到另一个位置时我推荐的方式。但对于游戏世界中单个角色的移动，我们需要一种更慢、更精确的滚动形式，即每次在滚动方向上仅移动几个像素。为了实现这一点，我们需要一个新功能——滚动缓冲区。该缓冲区会略大于屏幕，其周围有一个等于瓦片大小的边框。因此，如果我们的瓦片是 32x32 像素，那么我们需要在滚动缓冲区周围留出 32 像素的边框。

### 子瓦片滚动理论

实现动态子瓦片滚动引擎的关键是内存中的第三个缓冲区（之所以这样称呼，是因为屏幕和后台缓冲区是前两个），瓦片会在当前滚动位置上绘制到此缓冲区中。这里的 dynamic 指的是瓦片引擎在游戏世界中特定点绘制所需内容的方式，而 sub-tile 指的是它绘制完整瓦片和部分瓦片以填充边框的方式。如果你仔细想想，瓦片的大小是 32x32 像素，因此如果没有部分瓦片功能，直接将瓦片一次一部分地绘制到屏幕上会导致非常不平滑的滚动，即只有在可以绘制完整瓦片时才会更新屏幕（就像前面的示例中那样）。

要使此技术起作用，我们首先使用一个名为 scrollPos 的 Point 变量来跟踪滚动位置。在直接绘制瓦片时，这些变量会给出瓦片应开始绘制的精确位置，方向为从左到右、从上到下。如果滚动位置在 (500,500)，这究竟意味着什么？这意味着地图中指定的瓦片应从游戏世界中 500x500 点的位置开始，在屏幕左上角绘制。在处理滚动时，请牢记这一概念，因为屏幕位置始终不变：滚动视图始终渲染到屏幕左上角，即 0x0 处。虽然滚动位置会不断变化，但屏幕上的目标位置永远不会改变。我们每次从游戏世界中的任何位置绘制一屏的游戏世界。同时，我们希望动态渲染构成该部分游戏世界的瓦片，以保持滚动引擎的高效性。

### 绘制滚动缓冲区

在用游戏世界中当前滚动位置的瓦片填充滚动缓冲区后，接下来必须做的就是将滚动缓冲区实际绘制到屏幕上。事情就变得有点有趣了。滚动缓冲区仅用完整瓦片填充，但部分瓦片正是在此处被考虑到。之所以有趣，是因为完整瓦片已绘制到滚动缓冲区上，但部分瓦片是在将滚动缓冲区绘制到屏幕时处理的。名为 subtile 的 Point 变量会得到取模计算的结果，然后将这些值用作复制到屏幕的滚动缓冲区的左上角。

请记住，滚动窗口仅仅是个开始。游戏的其余部分仍需开发，其中包括大量用于玩家角色、非玩家角色、建筑物、动物以及游戏中出现的任何其他对象的动画精灵。结论是，滚动器需要尽可能高效。（是的，即使在当今快速的 PC 上，滚动器也需要快速——永远不要用 PC 运行速度快来为编写糟糕的代码找借口！）





## 将瓦片对齐到滚动缓冲区

在使用滚动窗口设计游戏屏幕布局时，有一个因素你必须考虑。滚动窗口的大小必须能被瓦片大小整除，否则不均匀边缘会出现浮动重叠。我曾考虑在滚动代码本身中解决这个问题。但事实证明这是不必要的，因为你只需在将滚动缓冲区绘制到屏幕时更改目标矩形即可（我们将在本章后面的“滚动视口”程序中探讨这一点）。

如果使用800x600的屏幕分辨率配合32x32的瓦片，宽度没问题，但高度无法完全对齐。将滚动窗口底部截断在576处（即18个瓦片高），底部剩余的24像素留空。这不应该成为问题，因为你可以利用这部分屏幕空间来放置游戏内菜单系统、玩家状态信息，或者游戏内对话框等（不要与之前关于部分瓦片的讨论混淆）。

我们可能希望将滚动窗口限制在屏幕的一部分，因为这比在滚动窗口上方显示游戏信息更合理。除非我们在做一些酷炫的事情，比如在背景上方绘制透明窗口，否则情况如此。我还想到了两个选择：我们可以直接缩放缓冲区以填满屏幕，或者直接在底部绘制额外的瓦片并将其裁剪。

## 子瓦片滚动缓冲

现在我们来谈谈子瓦片滚动，这是慢节奏RPG所需的类型，其中角色在游戏世界中行走。这种游戏需要一个具有逐像素粒度的滚动器。也就是说，是在像素级别滚动，而不是在完整瓦片级别（一次32像素）滚动。我将此方法称为“子瓦片滚动缓冲”，因为游戏世界需要以每次一个像素的速度向任何方向缓慢滚动。一些熟悉的技术可以再次使用，但我们需要对代码进行相当大的修改以支持这种更高级的滚动形式。

为了帮助你更好地理解这种技术，我创建了两个示例。第一个示例（如图7.12所示）只是演示滚动缓冲区如何

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_182_0.png)

图7.12
动态子瓦片滚动的关键是缓冲区边框。

通过让你在屏幕上移动滚动缓冲区来工作。下一节即将出现的最终示例演示了使用这种技术滚动游戏关卡。同样，这里仅供参考显示关键代码，而不是完整的代码清单（包含浪费的重复代码）。本章资源中的此项目称为“子瓦片缓冲区演示”。

新示例需要这两个新变量：

```
Bitmap bmpScrollBuffer;
Graphics gfxScrollBuffer;
```

以下是演示的主要源代码（仅供参考显示重要部分）。

```
private void Form1_Load(object sender, EventArgs e)
{
    this.Text = "Sub-Tile Buffer Demo";
    this.Size = new Size(800 + 16, 600 + 38);
    fontArial = new Font("Arial", 18);

    //set up level drawing surface
    bmpSurface = new Bitmap(800, 600);
    pbSurface = new PictureBox();
    pbSurface.Parent = this;
    pbSurface.BackColor = Color.Black;
    pbSurface.Dock = DockStyle.Fill;
    pbSurface.Image = bmpSurface;
    gfxSurface = Graphics.FromImage(bmpSurface);

    //create scroll buffer
    bmpScrollBuffer = new Bitmap(25 * 32 + 64, 19 * 32 + 64);
    gfxScrollBuffer = Graphics.FromImage(bmpScrollBuffer);

    //fill buffer border area
    gfxScrollBuffer.FillRectangle(Brushes.Gray,
        new Rectangle(0, 0, bmpScrollBuffer.Width,
        bmpScrollBuffer.Height));

    //fill buffer screen area
    gfxScrollBuffer.FillRectangle(Brushes.BlueViolet,
        new Rectangle(32, 32, 25 * 32, 19 * 32));

    for (int y = 0; y < 19; y++)
        for (int x = 0; x < 25; x++)
            gfxScrollBuffer.DrawRectangle(Pens.White, 32 + x * 32,
                32 + y * 32, 32, 32);

    gfxScrollBuffer.DrawString("SCROLL BUFFER BORDER", fontArial,
        Brushes.White, 0, 0);

    //create the timer
    timer1 = new Timer();
    timer1.Interval = 20;
    timer1.Enabled = true;
}
```

```
timer1.Tick += new EventHandler(timer1_tick);

}

private void timer1_tick(object sender, EventArgs e)
{
    if (keyState.down)
    {
        scrollPos.Y = 4;
        if (scrollPos.Y < -64) scrollPos.Y = -64;
    }
    if (keyState.up)
    {
        scrollPos.Y += 4;
        if (scrollPos.Y > 0) scrollPos.Y = 0;
    }
    if (keyState.right)
    {
        scrollPos.X -= 4;
        if (scrollPos.X < -64) scrollPos.X = -64;
    }
    if (keyState.left)
    {
        scrollPos.X += 4;
        if (scrollPos.X > 0) scrollPos.X = 0;
    }

//draw scroll buffer
gfxSurface.DrawImage(bmpScrollBuffer, scrollPos);

//print scroll position
gfxSurface.DrawString(scrollPos.ToString(), fontArial,
    Brushes.White, 650, 0);

//update surface
pbSurface.Image = bmpSurface;
}
```

## 子瓦片平滑滚动

现在是本章的最后一个示例——子瓦片平滑滚动。在前一个示例中，你可以看到带有边框的滚动缓冲区如何

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_185_0.png)

图7.13
子瓦片平滑滚动是使用图像缓冲区实现的。

在缓冲区边缘周围工作，以考虑部分瓦片。这会产生向任何方向的平滑逐像素滚动。图7.13显示了示例程序，该程序显示缓冲区的右侧和底部边缘，以便你可以看到子瓦片滚动器的工作原理。（注意：有一行被注释掉的代码，如果你希望看到，它会平滑渲染滚动缓冲区而不显示部分瓦片，但保留瓦片作为学习体验更有趣。）

此瓦片滚动器现已完成。我们有用于游戏玩法的每个瓦片特定数据（例如`Collidable`属性），以及一个移动的游戏世界。然而，这个滚动器仍然可以进行一些优化——此外，我们可能希望创建一个可重用的类来稍微整合代码。我认为如果我们可以只调用一个函数来加载瓦片地图，并调用另一个函数在游戏关卡的任何给定位置绘制它，那将很好。此源代码位于本章资源中名为“子瓦片平滑滚动器”的项目中。

```
using System;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
using System.Xml;

namespace Level_Scroller
{
    public struct tilemapStruct
    {
        public int tilenum;
        public string data1;
        public bool collidable;
    }

    struct keyStates
    {
        public bool up, down, left, right;
    }

    public partial class Form1 : Form
    {
        const int COLUMNS = 5;
        Bitmap bmpSurface;
        PictureBox pbSurface;
        Graphics gfxSurface;
        Font fontArial;
        keyStates keyState;
        Timer timer1;
        tilemapStruct[] tilemap;
        PointF subtile = new PointF(0, 0);
        Bitmap bmpTiles;
        Bitmap bmpScrollBuffer;
        Graphics gfxScrollBuffer;
        PointF scrollPos = new PointF(0, 0);
        PointF oldScrollPos = new PointF(-1, -1);

        public Form1()
{
    InitializeComponent();
}
```

```
private void Form1_Load(object sender, EventArgs e)
{
    this.Text = "Sub-Tile Smooth Scroller";
    this.Size = new Size(900, 700);
    fontArial = new Font("Arial", 18);

    //set up level drawing surface
    bmpSurface = new Bitmap(1024, 768);
    pbSurface = new PictureBox();
    pbSurface.Parent = this;
    pbSurface.BackColor = Color.Black;
    pbSurface.Dock = DockStyle.Fill;
    pbSurface.Image = bmpSurface;
    gfxSurface = Graphics.FromImage(bmpSurface);

    //create tilemap
    tilemap = new tilemapStruct[128 * 128];
    bmpTiles = new Bitmap("palette.bmp");
    loadTilemapFile("level1.level");

    //create scroll buffer
    bmpScrollBuffer = new Bitmap(25 * 32 + 64, 19 * 32 + 64);
    gfxScrollBuffer = Graphics.FromImage(bmpScrollBuffer);

    //create the timer
    timer1 = new Timer();
    timer1.Interval = 20;
    timer1.Enabled = true;
    timer1.Tick += new EventHandler(timer1_tick);
}
```

```
private void timer1_tick(object sender, EventArgs e)
{
    int steps = 4;
    if (keyState.up)
    {
```



```
scrollPos.Y -= steps;
if (scrollPos.Y < 0) scrollPos.Y = 0;
}
if (keyState.down)
{
    scrollPos.Y += steps;
    if (scrollPos.Y > (127 - 19) * 32) scrollPos.Y =
    (127 - 19) * 32;
}
if (keyState.left)
{
    scrollPos.X -= steps;
    if (scrollPos.X < 0) scrollPos.X = 0;
}
if (keyState.right)
{
    scrollPos.X += steps;
    if (scrollPos.X > (127 - 25) * 32) scrollPos.X =
    (127 - 25) * 32;
}
```

```
//clear the ground
//note that this is usually not needed when drawing
//the game level but this example draws the whole buffer
gfxSurface.Clear(Color.Black);

//update and draw the tiles
drawScrollBuffer();
```

```
//print scroll position
gfxSurface.DrawString("Scroll " + scrollPos.ToString(),
    fontArial, Brushes.White, 0, 0);
gfxSurface.DrawString("Sub-tile " + subtile.ToString(),
    fontArial, Brushes.White, 300, 0);
```

```
//draw a rect representing the actual scroll area
gfxSurface.DrawRectangle(Pens.Blue, 0, 0, 801, 601);
gfxSurface.DrawRectangle(Pens.Blue, 1, 1, 801, 601);
```

```
//update surface
pbSurface.Image = bmpSurface;
}
```

```
public void updateScrollBuffer()
{
    //fill scroll buffer with tiles
    int tilenum, sx, sy;
    for (int x = 0; x < 26; x++)
    {
        for (int y = 0; y < 20; y++)
        {
            sx = (int)(scrollPos.X / 32) + x;
            sy = (int)(scrollPos.Y / 32) + y;
            tilenum = tilemap[sy * 128 + sx].tilenum;
            drawTileNumber(x, y, tilenum, COLUMNS);
        }
    }
}
```

```
public void drawTileNumber(int x, int y, int tile, int columns)
{
    int sx = (tile % columns) * 33;
    int sy = (tile / columns) * 33;
    Rectangle src = new Rectangle(sx, sy, 32, 32);
    int dx = x * 32;
    int dy = y * 32;
    gfxScrollBuffer.DrawImage(bmpTiles, dx, dy, src,
        GraphicsUnit.Pixel);
}
```

```
public void drawScrollBuffer()
{
    //fill scroll buffer only when moving
    if (scrollPos != oldScrollPos)
    {
        updateScrollBuffer();
        oldScrollPos = scrollPos;
    }
}
```

```
//calculate sub-tile size
subtile.X = scrollPos.X % 32;
subtile.Y = scrollPos.Y % 32;
```

```
//create the source rect
Rectangle source = new Rectangle((int)subtile.X, (int)subtile.Y,
    bmpScrollBuffer.Width, bmpScrollBuffer.Height);

//draw the scroll viewport
gfxSurface.DrawImage(bmpScrollBuffer, 1, 1, source,
    GraphicsUnit.Pixel);
}
```

```
private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Up:
        case Keys.W:
            keyState.up = true;
            break;

        case Keys.Down:
        case Keys.S:
            keyState.down = true;
            break;

        case Keys.Left:
        case Keys.A:
            keyState.left = true;
            break;

        case Keys.Right:
        case Keys.D:
            keyState.right = true;
            break;
    }
}

private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Escape:
            Application.Exit();
            break;
        case Keys.Up:
        case Keys.W:
            keyState.up = false;
            break;
        case Keys.Down:
        case Keys.S:
            keyState.down = false;
            break;
        case Keys.Left:
        case Keys.A:
            keyState.left = false;
            break;
        case Keys.Right:
        case Keys.D:
            keyState.right = false;
            break;
    }
}

private void loadTilemapFile(string filename)
{
    try
    {
        XmlDocument doc = new XmlDocument();
        doc.Load(filename);
        XmlNodeList nodelist = doc.GetElementsByTagName("tiles");
        foreach (XmlNode node in nodelist)
        {
            XmlElement element = (XmlElement)node;
            int index = 0;
            int value = 0;
            string data1 = "";
            bool collidable = false;
            //read tile index #
            index = Convert.ToInt32(element.GetElementsByTagName(
                "tile")[0].InnerText);

            //read tilenum
            value = Convert.ToInt32(element.GetElementsByTagName(
                "value")[0].InnerText);

            //read datum
            datum = Convert.ToString(element.GetElementsByTagName(
                "datum")[0].InnerText);

            //read collidable
            collidable = Convert.ToBoolean(element.
                GetElementsByTagName("collidable")[0].InnerText);

            tilemap[index].tilenum = value;
            tilemap[index].datum = datum;
            tilemap[index].collidable = collidable;
        }
    }
    catch (Exception es)
    {
        MessageBox.Show(es.Message);
    }
}

private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    bmpSurface.Dispose();
    pbSurface.Dispose();
    gfxSurface.Dispose();
    bmpScrollBuffer.Dispose();
    gfxScrollBuffer.Dispose();
    fontArial.Dispose();
    timer1.Dispose();
}
}
```

## 升级！

哇，这里包含了大量精彩的信息和一些一流的源代码！这为我们开始制作地牢关卡提供了足够的信息！我不知道你是什么感受，但经过这么长时间的等待，能走到这一步感觉真好。既然我们已经有了关卡编辑器和可正常工作的关卡渲染器，就可以开始开发游戏性了。虽然tilemap正在绘制，但我们并未使用任何扩展数据字段（例如Collidable），这将是接下来两章的主题！另外，我们还有第3章中那个非常出色的Game类，它比笨拙的Timer更有用，因此在下一章中我们将全面使用Game类和while循环。说到这个，第8章将讲解如何向地牢添加对象，并根据物体与玩家的距离来隐藏或显示物体，从而模拟光照效果！

本页故意留空

# 向地牢添加对象

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_195_0.png)

在本章中，我们将学习如何向游戏世界添加对象，使它们在视口滚动时显示出来。这需要一些编程技巧，稍微超出了我们迄今为止通常需要的内容，因此如果你对C#语言的经验还比较浅薄，则需要仔细关注这里的解释。我们将重新使用在第2章“使用GDI+绘制形状和位图”中首次介绍的Game类，它包含了游戏所需的大部分“框架”代码，而在构建关卡编辑器和测试游戏关卡期间，这些代码一直被搁置。但现在我们可以回到Game类，以及第3章“精灵与实时动画”中的Sprite类。

本章内容包括：

- 向游戏世界添加景观
- 新的游戏循环
- 关卡类
- 添加树木
- 添加动画角色

## 向游戏世界添加对象

我们的游戏关卡编辑器非常适合创建tilemap，并且支持附加数据字段和碰撞属性。但是，要制作真正的游戏，光有tilemap数据是不够的，你还需要游戏世界中的交互对象。因此，本章我们要学习的第一件事是如何使用上一章开发的tilemap滚动代码添加一些景观对象。同时，我们需要解决性能问题。当滚动缓冲区被连续重新填充时，滚动代码会占用100%的处理器。即使只移动一个像素的滚动位置，整个缓冲区也会被重建。这会消耗大量处理器时间！在当今典型的多核系统上这可能甚至不易察觉，但笔记本电脑用户肯定会注意到，因为这往往会非常快地耗尽电池。除了添加景观之外，我们还将开发一个更高效的新核心游戏循环。

## 新的游戏循环

如果你打开上一章的Sub-Tile Smooth Scroller项目，并在任务管理器中查看处理器性能的同时观察其运行情况。要打开任务管理器，可以右键单击Windows工具栏并选择“启动任务管理器”，或者按Ctrl+Alt+Delete调出切换用户屏幕以找到任务管理器。图8.1显示了上述演示运行时的任务管理器。请注意，一个核心几乎被占满，而其他核心处于空闲状态——这是因为程序只在一个线程中运行，并且对于这样一个看似简单的图形演示来说，它对处理器的压力相当大。

造成这种处理器滥用的原因是使用定时器进行渲染。供参考，以下是上一章中timer1_tick()函数的精简版本。

```
private void timer1_tick(object sender, EventArgs e)
{
	int steps = 4;
	if (keyState.up)
	{
		scrollPos.Y -= steps;
		if (scrollPos.Y < 0) scrollPos.Y = 0;
```





![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_197_0.png)

## 图 8.1 在任务管理器中观察处理器利用率。

```
}
...
}
```

当通过 Form1_Load 中的此代码创建 timer1 对象时，计时器事件开始触发：

```
//create the timer
timer1 = new Timer();
timer1.Interval = 20;
timer1.Enabled = true;
timer1.Tick += new EventHandler(timer1_tick);
```

Timer 类从来就不是真的打算用作高速游戏循环的引擎！计时器更常用于以固定间隔向硬件设备发送信号、监视数据库变化之类的事情。它的粒度不太好，这意味着高速时的精度不高。因此，我们需要用自己的实时循环来替换计时器。我正好有东西——一个 while 循环。但是，Visual C# 程序是图形化且基于窗体的，所以我们不能只是做一个循环然后随心所欲，因为这会冻结窗体。幸运的是，有一个函数可以处理所有事件：Application.DoEvents()。此代码可以添加到 Form1_Load 的末尾，以便在游戏加载完所有内容后作为最后运行的内容：

```
while (!gameover)
{
    doUpdate();
}
Application.Exit();
```

## 审查 Game.cs

在 doUpdate() 函数的某个地方，我们必须调用 Application.DoEvents() 以便刷新窗体。如果每帧都调用它，那也会很浪费，因为 Application.DoEvents() 处理窗体控件（如 Timer 以及绘制控件）的事件消息。如果每帧都调用它，那么我们的游戏循环将比使用计时器时更加受限！不，我们需要学习何时何地使用这个函数，而这需要了解帧率计时。你还记得第 3 章中的 Game 类吗？我们将在本章中再次使用 Game 类。Game 类包含 FrameRate() 方法。Game.FrameRate() 方法会给我们这个值。

```
public int FrameRate()
{
    int ticks = Environment.TickCount;
    p_count += 1;
    if (ticks > p_lastTime + 1000)
    {
        p_lastTime = ticks;
        p_frames = p_count;
        p_count = 0;
    }
    return p_frames;
}
```

此函数假定已定义以下全局变量：

```
int p_count, p_lastTime, p_frames;
```

## 新游戏循环

所以，我们想要再次开始使用 Game 类。Game 只是一个帮助类，不算是什么 _引擎_，所以我们确实需要以循环的形式提供自己的 _泵_ 或 _电机_。让我们来看看一个新的 `doUpdate()` 函数，它是由为我们的游戏提供动力的 `while` 循环调用的。目前我将只保留最基本的内容，省略任何特定于某个示例的代码，只向你展示函数的骨架版本。

```
private void doUpdate()
{
    //drawing code should be set to 60 fps
    int ticks = Environment.TickCount;
    if (ticks > dwLast + 16)
    {
        dwLast = ticks;
        game.Update();
        Application.DoEvents();
    }
    else
    {
        //throttle the cpu
        Thread.Sleep(1);
    }
}
```

## 分辨率

基于 Windows Forms 和 GDI+ 的游戏的一个问题是缺乏全屏模式。虽然我们可以将游戏窗口的分辨率扩展到任何所需的大小，但它必然会被缩放到该目标分辨率，而不是以更高的细节渲染。例如，我们可以通过将 800x600 的输出按两倍的比例缩放，以 1600x1200 运行游戏。这可行，而且结果可能看起来相当不错，因为它是一个偶数倍数（奇数倍数在缩放图形时往往会产生不良效果）。

这个最基本版本的 `doUpdate()` 处理自己的时序，而且比乍看之下更加充满动作。首先，我们需要从 `Game` 类获取帧率，并且这需要在 `if` 语句 *之前* 发生，因为它需要尽可能快地运行。`if` 语句块中的所有代码都是用于渲染的 *减速* 代码。游戏中需要绘制的任何内容都放在该 `if` 块内。

```
if (ticks > drawLast + 16)
```

`if` 语句每 16 毫秒会为真一次。这个值从哪里来？这大约是每秒 60 帧——游戏的一个理想目标。

1 秒 = 1000 毫秒
延迟 = 1000 毫秒 / 60 帧每秒
延迟 = 16.66667 毫秒

截断小数部分会让我们的代码每秒多出几个空闲帧，导致实际帧率在大约 64 fps 左右，但这取决于处理器——在某些系统上可能低于 60。关键是，我们需要这个至关重要的代码在游戏循环中，以防止慢速内容成为整个游戏的瓶颈！这正是前一章中那些没有时间限制代码的项目所发生的情况。

因此，我们首先使用 `Environment.TickCount` 获取当前系统计时器的毫秒值，这将是一个很大的毫秒数字，比如 3828394918。那不重要。重要的是 *一帧到下一帧之间经过了多少毫秒*。在 `drawLast` 变量中跟踪该 tick 值，可以让我们的代码在下一帧中使用它进行比较。如果自上次设置 `drawLast` 以来已经过去了至少 16 毫秒，那么就是绘制的时候了！

游戏的实际帧率不是 60 fps 的绘制速率，而是游戏每帧更新的速度。这包括任何数学和物理计算、碰撞检测（可能会 *非常* 耗时！）、敌人移动的 A.I. 等等。如果我们试图在 60 fps 的游戏循环内完成所有这些事情，它会立即降至低于所需的刷新率，而许多帧则在 `if` 语句 *之外* 被浪费掉。

现在来解决处理器节流问题：在前一章中，一个线程会占满一个处理器核心仅仅为了绘制地图，对于这样一个简单的 2D 演示来说似乎很荒谬。问题不在于绘制代码，而在于计时器。我们现在来纠正这一点。如果 16 毫秒尚未过去，还没到绘制时间，那么我们就告诉当前线程休眠 1 毫秒。这样做的效果是，如果游戏在这短时间内处于空闲状态，处理器核心可以休息。16 毫秒在人类看来是极短的时间，但对于计算机来说，足够读完一整本书！下面的代码中的 else 语句会在 16 毫秒尚未过去时生效。

```
else
{
    Thread.Sleep(1);
}
```

## 新 Level 类

地图滚动代码已经达到临界点，不再可能仅用全局变量和方法来管理它了——是时候将所有这些代码移入一个类中了。这将显著清理我们项目的主源代码文件！新的 Level 类将有相当多的私有变量、公共属性和公共方法。所有复杂代码都将被隐藏，滚动器将以即插即用的方式运行：只需加载一个关卡文件，然后定期调用 Update() 和 Draw()。你会认出前一章示例项目中存在的所有变量和函数，但现在它们被整齐地打包到 Level.cs 文件中。这里没有新代码——这只是我们已经见过的相同代码，被组织成了一个类。

```
public class Level
{
    public struct tilemapStruct
    {
        public int tilenum;
        public string data1;
        public string data2;
        public string data3;
        public string data4;
        public bool collidable;
        public bool portal;
        public int portalx;
        public int portaly;
        public string portalfile;
    }
    private Game p_game;
    private Size p_mapSize = new Size(0, 0);
    private Size p_windowSize = new Size(0, 0);
    private int p_tileSize;
    private Bitmap p_bmpTiles;
    private int p_columns;
    private Bitmap p_bmpScrollBuffer;
    private Graphics p_gfxScrollBuffer;
    private tilemapStruct[] p_tilemap;
    private PointF p_scrollPos = new PointF(0, 0);
    private PointF p_subtile = new PointF(0, 0);
    private PointF p_oldScrollPos = new PointF(-1, -1);

    public Level(ref Game game, int width, int height, int tileSize)
    {
        p_game = game;
        p_windowSize = new Size(width, height);
        p_mapSize = new Size(width * tileSize, height * tileSize);
        p_tileSize = tileSize;

        //create scroll buffer
        p_bmpScrollBuffer = new Bitmap(p_mapSize.Width + p_tileSize,
            p_mapSize.Height + p_tileSize);
        p_gfxScrollBuffer = Graphics.FromImage(p_bmpScrollBuffer);

        //create tilemap
        p_tilemap = new tilemapStruct[128 * 128];
    }

    public tilemapStruct getTile(PointF p)
    {
        return getTile((int)(p.Y * 128 + p.X));
    }

    public tilemapStruct getTile(int pixelx, int pixely)
    {
        return getTile(pixely * 128 + pixelx);
    }
}
```





```csharp
public tilemapStruct getTile(int index)
{
    return p_tilemap[index];
}
```

```csharp
//get/set scroll position by whole tile position
public Point GridPos
{
    get {
        int x = (int)p_scrollPos.X / p_tileSize;
        int y = (int)p_scrollPos.Y / p_tileSize;
        return new Point(x, y);
    }
    set {
        float x = value.X * p_tileSize;
        float y = value.Y * p_tileSize;
        p_scrollPos = new PointF(x, y);
    }
}
```

```csharp
//get/set scroll position by pixel position
public PointF ScrollPos
{
    get { return p_scrollPos; }
    set { p_scrollPos = value; }
}
```

```csharp
public bool loadTilemap(string filename)
{
    try {
        XmlDocument doc = new XmlDocument();
        doc.Load(filename);
        XmlNodeList nodelist = doc.GetElementsByTagName("tiles");
        foreach (XmlNode node in nodelist)
        {
            XmlElement element = (XmlElement)node;
            int index = 0;
            tilemapStruct ts;
            string data;
            //read data fields from xml
            data = element.GetElementsByTagName("tile")[0].
                InnerText;
            index = Convert.ToInt32(data);
            data = element.GetElementsByTagName("value")[0].
                InnerText;
            ts.tileNum = Convert.ToInt32(data);
            data = element.GetElementsByTagName("data1")[0].
                InnerText;
            ts.data1 = Convert.ToString(data);
            data = element.GetElementsByTagName("data2")[0].
                InnerText;
            ts.data2 = Convert.ToString(data);
            data = element.GetElementsByTagName("data3")[0].
                InnerText;
            ts.data3 = Convert.ToString(data);
            data = element.GetElementsByTagName("data4")[0].
                InnerText;
            ts.data4 = Convert.ToString(data);
            data = element.GetElementsByTagName("collidable")[0].
                InnerText;
            ts.collidable = Convert.ToBoolean(data);
            data = element.GetElementsByTagName("portal")[0].
                InnerText;
            ts.portal = Convert.ToBoolean(data);
            data = element.GetElementsByTagName("portalx")[0].
                InnerText;
            ts.portalx = Convert.ToInt32(data);
            data = element.GetElementsByTagName("portaly")[0].
                InnerText;
            ts.portaly = Convert.ToInt32(data);
            data = element.GetElementsByTagName("portalfile")[0].
                InnerText;
            ts.portalfile = Convert.ToString(data);

            //store data in tilemap
            _tilemap[index] = ts;
        }
    }
    catch (Exception es)
    {
        MessageBox.Show(es.Message);
        return false;
    }
    return true;
}
```

```csharp
public bool loadPalette(string filename, int columns)
{
    p_columns = columns;
    try
    {
        _bmpTiles = new Bitmap(filename);
    }
    catch (Exception ex)
    {
        return false;
    }
    return true;
}
```

```csharp
public void Update()
{
    //fill the scroll buffer only when moving
    if (p_scrollPos != p_oldScrollPos)
    {
        p_oldScrollPos = p_scrollPos;

        //validate X range
        if (p_scrollPos.X < 0) p_scrollPos.X = 0;
        if (p_scrollPos.X > (127 - p_windowSize.Width) * p_tileSize)
            p_scrollPos.X = (127 - p_windowSize.Width) * p_tileSize;

        //validate Y range
        if (p_scrollPos.Y < 0) p_scrollPos.Y = 0;
        if (p_scrollPos.Y > (127 - p_windowSize.Height) * p_tileSize)
            p_scrollPos.Y = (127 - p_windowSize.Height) * p_tileSize;

        //calculate sub-tile size
        p_subtile.X = p_scrollPos.X % p_tileSize;
        p_subtile.Y = p_scrollPos.Y % p_tileSize;

        //fill scroll buffer with tiles
        int tilenum, sx, sy;
        for (int x = 0; x < p_windowSize.Width + 1; x++)
            for (int y = 0; y < p_windowSize.Height + 1; y++)
            {
                sx = (int)p_scrollPos.X / p_tileSize + x;
                sy = (int)p_scrollPos.Y / p_tileSize + y;
                tilenum = p_tilemap[sy * 128 + sx].tilenum;
                drawTileNumber(x, y, tilenum);
            }
    }
}
```

```csharp
public void drawTileNumber(int x, int y, int tile)
{
    int sx = (tile % p_columns) * (p_tileSize + 1);
    int sy = (tile / p_columns) * (p_tileSize + 1);
    Rectangle src = new Rectangle(sx, sy, p_tileSize, p_tileSize);
    int dx = x * p_tileSize;
    int dy = y * p_tileSize;
    p_gfxScrollBuffer.DrawImage(p_bmpTiles, dx, dy, src,
        GraphicsUnit.Pixel);
}
```

```csharp
public void Draw(Rectangle rect)
{
    Draw(rect.X, rect.Y, rect.Width, rect.Height);
}
```

```csharp
public void Draw(int width, int height)
{
    Draw(0, 0, width, height);
}
```

```csharp
public void Draw(int x, int y, int width, int height)
{
    Rectangle source = new Rectangle((int)p_subtile.X,
        (int)p_subtile.Y, width, height);
    p_game.Device.DrawImage(p_bmpScrollBuffer, x, y, source,
        GraphicsUnit.Pixel);
}
```

## 添加树木

本章的第一个示例项目将向游戏关卡添加随机树木——或者，至少让树木看起来已被添加。实际上，这些树只是在特定位置绘制在瓦片地图滚动器之上，旨在显得位于关卡中。向游戏世界添加交互对象的第一步涉及随滚动器真实移动它们，并绘制视图中的对象，而不绘制当前视口之外的任何对象（当前视口是关卡中的滚动位置加上窗口的宽度和高度）。首先，我们需要对 Sprite 类进行一些改进，之后再处理随机树木。我们可以使用此代码在随机位置向游戏世界或地牢添加任何对象。但更重要的是，这个实验教会我们一项宝贵技能：使用列表在运行时添加对象。使用关卡编辑器中的瓦片数据或手动放置，向地牢关卡添加宝箱很容易，但在运行时添加宝藏则是另一回事！这就是我们需要学习如何做到的事情。

## 修改 Sprite.cs

事实证明，我们需要对第 3 章中引入的 Sprite 类进行一些新的改进。这些更改并非因为当时缺乏远见，而是因为随着游戏代码工作的进展，需求发生了变化。要预见未来的需求及其所需的更改——多功能性在软件开发中很重要！Sprite 类需要 Draw() 方法的新版本。添加该方法的第二个版本将在类中重载 Draw()，使其具有更多功能，但我们必须小心，不要在此过程中破坏任何现有代码。具体来说，我需要能够基于精灵当前的动画帧，将精灵的副本绘制到屏幕上的任何位置，而不改变精灵的位置。这就需要一个新的 Draw() 函数，它接受屏幕坐标。供参考，以下是现有的 Draw() 函数：

```csharp
public void Draw()
{
    Rectangle frame = new Rectangle();
    frame.X = (p_currentFrame % p_columns) * p_size.Width;
    frame.Y = (p_currentFrame / p_columns) * p_size.Height;
    frame.Width = p_size.Width;
    frame.Height = p_size.Height;
    p_game.Device.DrawImage(p_bitmap, Bounds, frame, GraphicsUnit.Pixel);
}
```

以下是新添加的内容：

```csharp
public void Draw(int x, int y)
{
    //source image
    Rectangle frame = new Rectangle();
    frame.X = (p_currentFrame % p_columns) * p_size.Width;
    frame.Y = (p_currentFrame / p_columns) * p_size.Height;
    frame.Width = p_size.Width;
    frame.Height = p_size.Height;

    //target location
    Rectangle target = new Rectangle(x, y, p_size.Width, p_size.Height);

    //draw sprite
    p_game.Device.DrawImage(p_bitmap, target, frame, GraphicsUnit.Pixel);
}
```

## 添加树木

现在我们有了新的 Level 类以及 Game 和 Sprite 类的修改版本，终于可以介绍一个涉及游戏世界中交互对象的新示例了。在这个示例中，这些对象暂时还不能真正交互！随机树木将可见，并且看起来会随瓦片一起滚动。随机树木演示程序对游戏循环进行了优化，添加了游戏关卡渲染器（通过 Level 类），以及一个散布在游戏关卡左上角随机位置的树精灵链表（因此我们不需要移动很远就能看到所有树木——但将树木散布到整个关卡非常容易）。树景观对象的源图像如图 8.2 所示。演示中使用的图像每个都是 64x64 像素大小。对于这个演示，我切换到了一个带有水和一些小径的草地关卡，以暂时摆脱常见的地牢墙壁。对于地牢主题，我们可以用石头、碎石、用过的火把、破损武器等替换树木。

我们将在这个示例中使用一个世界地图关卡，因为在开阔地形上移动更容易，而且树木能够说明这个概念



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_209_0.png)

图 8.2 树木精灵图表包含 32 棵可用于场景的独特树木和灌木。感谢 Reiner Prokein 提供。

好吧——虽然用木箱和木桶填满有墙的地牢关卡可能很有趣（这些是典型地牢爬行类游戏类型的常见元素！）。

图 8.3 显示了“随机树木”演示程序正在运行。请注意帧率数值！如以下源代码清单所示，树木仅在前 1000 像素范围内随机放置，包括水平和垂直方向。请随意尝试代码，如果需要，可以将树木范围扩展到整个关卡。只需注意所添加对象的数量。虽然只绘制可见的树木精灵，但每帧都会检查整个列表，如果对象太多，这会显著减慢程序运行速度。为什么不做个小实验呢？看看在帧率降低到无法游玩之前，你能添加多少棵树？

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_210_0.png)

**图 8.3**
随机树木已添加到游戏世界中。

此示例需要在 Game 类中添加一个名为 Random 的新函数，因此让我们先来看看它：

```csharp
public int Random(int max)
{
    return Random(0, max);
}

public int Random(int min, int max)
{
    return p_random.Next(min, max);
}

using System;
using System.Threading;
using System.Collections.Generic;
```

```csharp
using System.Drawing;
using System.Windows;
using System.Windows.Forms;
using System.Xml;

namespace RPG
{
    public partial class Form1 : Form
    {
        public struct keyStates
        {
            public bool up, down, left, right;
        }

        Game game;
        Level level;
        keyStates keyState;
        bool gameover;
        Bitmap treeImage;
        List<Sprite> trees;
        int treesVisible;
        int drawLast;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_FormClosed(object sender, FormClosedEventArgs e)
        {
            gameover = true;
        }
        private void Form1_Load(object sender, EventArgs e)
        {
            gameover = false;
            treesVisible = 0;
            drawLast = 0;
            this.Text = "Random Tree Demo";

            //create game object
        }
    }
}
```

```csharp
Form form = (Form)this;
game = new Game(ref form, 800, 600);

//create tilemap
level = new Level(ref game, 25, 19, 32);
level.loadTilemap("sample.level");
level.loadPalette("palette.bmp", 5);

//load trees
treeImage = game.LoadBitmap("trees64.png");
trees = new List<Sprite>();
for (int n = 0; n < 100; n++)
{
    Sprite tree = new Sprite(ref game);
    tree.Image = treeImage;
    tree.Columns = 4;
    tree.TotalFrames = 32;
    tree.CurrentFrame = game.Random(31);
    tree.Size = new Size(64, 64);
    tree.Position = new PointF(game.Random(1000), game.Random(1000));
    trees.Add(tree);
}

while (!gameover)
{
    doUpdate();
}
Application.Exit();

private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
    case Keys.Escape: gameover = true; break;
    case Keys.Up:
    case Keys.W: keyState.up = true; break;
    case Keys.Down:
    case Keys.S: keyState.down = true; break;
    case Keys.Left:
    case Keys.A: keyState.left = true; break;
    case Keys.Right:
    case Keys.D: keyState.right = true; break;
    }
}
```

```csharp
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
    case Keys.Up:
    case Keys.W: keyState.up = false; break;
    case Keys.Down:
    case Keys.S: keyState.down = false; break;
    case Keys.Left:
    case Keys.A: keyState.left = false; break;
    case Keys.Right:
    case Keys.D: keyState.right = false; break;
    }
}
```

```csharp
private void drawTrees()
{
    int sx, sy;
    treesVisible = 0;
    foreach (Sprite tree in trees)
    {
        sx = (int)level.ScrollPos.X;
        sy = (int)level.ScrollPos.Y;
        if (tree.X > sx && tree.X < sx + 24 * 32 && tree.Y > sy && tree.Y < sy + 18 * 32)
        {
            int rx = Math.Abs(sx - (int)tree.X);
            int ry = Math.Abs(sy - (int)tree.Y);
            tree.Draw(rx, ry);
            treesVisible += 1;
        }
    }
}
```

```csharp
private void doUpdate()
{
    //respond to user input
    int steps = 4;
    PointF pos = level.ScrollPos;
    if (keyState.up) pos.Y -= steps;
    if (keyState.down) pos.Y += steps;
    if (keyState.left) pos.X -= steps;
    if (keyState.right) pos.X += steps;
    level.ScrollPos = pos;

    //refresh level renderer
    level.Update();

    //get the untimed core frame rate
    int frameRate = game.FrameRate();

    //drawing code should be limited to 60 fps
    int ticks = Environment.TickCount;
    if (ticks > drawLast + 16)
    {
        drawLast = ticks;

        //draw the tilemap
        level.Draw(0, 0, 800, 600);

        //draw the trees in view
        drawTrees();

        //print the stats
        game.Print(0, 0, "Scroll " + level.ScrollPos.ToString());
        game.Print(250, 0, "Frame rate " + frameRate.ToString());
        game.Print(500, 0, "Visible trees " + treesVisible.ToString() + "/" + 100);

        //refresh window
        game.Update();
        Application.DoEvents();
    }
    else
    {
        //throttle the cpu
        Thread.Sleep(1);
    }
}
}
```

## 添加动画角色

随机树物很有趣，但一个没有任何角色的滚动游戏世界已经不那么迷人了。我们目前对这个话题稍微超前了一些，该话题将在第 III 部分“探索地牢”中介绍，该部分从第 10 章“创建角色和怪物”开始。但是，我们确实需要一个动画角色来在游戏世界中走动，并开始与之交互。图 8.4 显示了用于角色的精灵图表。

每个动画集有九帧，共有八个方向，总共 72 帧动画。由于对角方向需要两个按键（例如上和左），因此先处理对角方向，然后用 Else 语句处理四个基数方向。此演示的核心代码再次位于 doUpdate() 函数中，与之前的演示一样。首先，我们绘制关卡，这也起到了擦除窗口的作用，节省了通常用于清除屏幕所需的处理器周期。接下来，如果树木位于关卡的当前滚动区域内，则绘制树木。最后，绘制英雄角色精灵。此演示中没有精灵 Z 缓冲——也就是说，没有某些精灵优先于其他精灵绘制的优先级，这一点在功能齐全的游戏中需要解决。图 8.5 显示了“四处走动”演示的运行效果。

## 夸张的尺寸

> 游戏中的角色明显与环境不成比例。在某些情况下，玩家比一棵全尺寸的树还要高！在这类游戏中这很常见，通过某种方式突出显示来吸引屏幕上重要物品的注意。角色必须比周围环境稍大一些，才能看得见！如果游戏屏幕按比例渲染所有对象，那么与树相比，角色只有几像素高。游戏屏幕是现实世界的一种表现——或者，至少是某个其他世界的表现。

关于本章中的树木美术：树木只是你希望在游戏世界中拥有的任何环境对象的表现形式。只需更改图像，绘制房屋、标志、岩石、墙壁或任何你能想象的东西！把树木看作任何对象的占位符！

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_216_0.png)

**图 8.4**
此精灵图表用于演示中的动画行走角色。

由于此程序与之前的程序非常相似，此处仅显示重要代码，而非完整清单。有关完整的“四处走动”演示，请参阅本章的资源。

```csharp
using System;
using System.Threading;
using System.Collections.Generic;
using System.Drawing;
using System.Windows;
```





![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_217_0.png)

图 8.5
动画角色现在会朝滚动条移动的方向行走。

```csharp
using System.Windows.Forms;
using System.Xml;

namespace RPG
{
    public partial class Form1 : Form
    {
        public struct keyStates
        {
            public bool up, down, left, right;
        }

        Game game;
        Level level;
        keyStates keyState;

        bool gameover = false;
        Bitmap treeImage;
        List<Sprite> trees;
        int treesVisible = 0;
        int drawLast = 0;
        Sprite hero;
        int heroDir = 0;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_FormClosed(object sender, FormClosedEventArgs e)
        {
            gameover = true;
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            this.Text = "Walk About Demo";

            //create game object
            Form form = (Form)this;
            game = new Game(ref form, 800, 600);

            //create tilemap
            level = new Level(ref game, 25, 19, 32);
            level.loadTilemap("sample.level");
            level.loadPalette("palette.bmp", 5);

            //load trees
            treeImage = game.LoadBitmap("trees64.png");
            trees = new List<Sprite>();
            for (int n = 0; n < 100; n++)
            {
                Sprite tree = new Sprite(ref game);
                tree.Image = treeImage;
                tree.Columns = 4;
                tree.TotalFrames = 32;
                tree.CurrentFrame = game.Random(31);
                tree.Size = new Size(64, 64);
                tree.Position = new PointF(game.Random(1000),
                    game.Random(1000));
                trees.Add(tree);
            }

            //load hero
            hero = new Sprite(ref game);
            hero.Image = game.LoadBitmap("hero_sword_walk.png");
            hero.Columns = 9;
            hero.TotalFrames = 9 * 8;
            hero.Size = new Size(96, 96);
            hero.Position = new Point(400 - 32, 300 - 32);
            hero.AnimateWrapMode = Sprite.AnimateWrap.WRAP;
            hero.AnimationRate = 20;

            while (!gameover)
            {
                doUpdate();
            }
            Application.Exit();
        }

        private void Form1_KeyDown(object sender, KeyEventArgs e)
        {
            switch (e.KeyCode)
            {
            case Keys.Escape: gameover = true; break;
            case Keys.Up:
            case Keys.W: keyState.up = true; break;
            case Keys.Down:
            case Keys.S: keyState.down = true; break;
            case Keys.Left:
            case Keys.A: keyState.left = true; break;
            case Keys.Right:
            case Keys.D: keyState.right = true; break;
            }
        }

        private void Form1_KeyUp(object sender, KeyEventArgs e)
        {
            switch (e.KeyCode)
            {
            case Keys.Up:
            case Keys.W: keyState.up = false; break;
            case Keys.Down:
            case Keys.S: keyState.down = false; break;
            case Keys.Left:
            case Keys.A: keyState.left = false; break;
            case Keys.Right:
            case Keys.D: keyState.right = false; break;
            }
        }

        private void drawTrees()
        {
            int sx, sy;
            treesVisible = 0;
            foreach (Sprite tree in trees)
            {
                sx = (int)level.ScrollPos.X;
                sy = (int)level.ScrollPos.Y;
                if (tree.X > sx && tree.X < sx + 24 * 32 && tree.Y > sy &&
                    tree.Y < sy + 18 * 32)
                {
                    int rx = Math.Abs(sx - (int)tree.X);
                    int ry = Math.Abs(sy - (int)tree.Y);
                    tree.Draw(rx, ry);
                    treesVisible += 1;
                }
            }
        }

        private void doUpdate()
        {
            //respond to user input
            int steps = 4;
            PointF pos = level.ScrollPos;
            if (keyState.up) pos.Y -= steps;
            if (keyState.down) pos.Y += steps;
            if (keyState.left) pos.X -= steps;
            if (keyState.right) pos.X += steps;
            level.ScrollPos = pos;

            //orient the player in the right direction
            if (keyState.up && keyState.right) heroDir = 1;
            else if (keyState.right && keyState.down) heroDir = 3;
            else if (keyState.down && keyState.left) heroDir = 5;
            else if (keyState.left && keyState.up) heroDir = 7;
            else if (keyState.up) heroDir = 0;
            else if (keyState.right) heroDir = 2;
            else if (keyState.down) heroDir = 4;
            else if (keyState.left) heroDir = 6;
            else heroDir = -1;

            //refresh level renderer
            level.Update();

            //get the untimed core frame rate
            int frameRate = game.FrameRate();

            //drawing code should be limited to 60 fps
            int ticks = Environment.TickCount;
            if (ticks > drawLast + 16)
            {
                drawLast = ticks;

                //draw the tilemap
                level.Draw(0, 0, 800, 600);

                //draw the trees in view
                drawTrees();

                //draw the hero
                int startFrame = heroDir * 9;
                int endFrame = startFrame + 8;
                if (heroDir > -1)
                    hero.Animate(startFrame, endFrame);
                hero.Draw();

                //print da stats
                game.Print(0, 0, "Scroll " + level.ScrollPos.ToString());
                game.Print(250, 0, "Frame rate " + frameRate.ToString());
                game.Print(500, 0, "Visible trees " + treesVisible.ToString() + " /100");

                //refresh window
                game.Update();
                Application.DoEvents();
            }
            else
            {
                //throttle the cpu
                Thread.Sleep(1);
            }
        }
    }
}
```

在首次尝试添加可玩角色时存在一个限制——由于滚动条的工作方式，我们无法将角色移动到游戏世界的角落。角色精灵固定在屏幕中央。下一章将通过一些巧妙的代码来解决这个问题！

## 升级！

在本章中，我们为完整的 RPG 实现了一些关键功能，取得了相当大的积极进展。虽然目前只有几棵树和一个动画角色，看起来似乎不算什么，但我们已经用本章中简短的代码为游戏的交互方面奠定了基础。很快，我们将深入关卡数据的数据字段，并根据关卡编辑器中输入的数据在游戏世界中定位对象，这真正标志着一个稳健的数据驱动游戏的开始。本章涵盖的主题是游戏的核心，将在下一章中进一步扩展。

# 第 9 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_223_0.png)

## 通过传送门深入地下城

到目前为止，我们已经了解了关于创建游戏世界的不少内容，并在上一章中刚刚开始与游戏世界进行交互。现在我们需要更进一步，在编辑器和游戏项目中都添加创建和使用 _传送门_ 的功能。传送门是一个连接两个世界的开口，或者允许某人从一个区域跨越到另一个区域。就平铺式游戏世界而言，我们需要一个传送门，它可以将玩家传送到地图上的另一个位置，并指定完全 _不同_ 关卡文件上的一个位置。一旦理解了在地图上传送到新位置的代码，添加传送到新关卡的功能就只是使用 `Level` 类加载该新关卡文件，然后将滚动位置设置为目标 X,Y 位置的问题。关卡编辑器已经在瓦片结构中内置了传送门字段，我们将在本章中学习如何使用它们。

本章将涵盖以下内容：

- 更新关卡编辑器
- Level 类修改
- 传送到另一个维度
- 查找瓦片碰撞

## 更新 Level 类

我们需要更新 Level 类，以容纳编辑器中目前尚未使用的更高级功能。编辑器项目连同完整源代码可在本章的资源文件中找到，但我们已经在第 6 章“创建地下城编辑器”中详细介绍过编辑器。如您所记得，关卡文件的内容是纯 XML 数据，可以在文本编辑器中查看和编辑。在瓦片数据字段中有四个通用数据字段用于存储字符串，因此您可以在那里放置任何想要的数据——整数、小数、名称、描述等。您可以将其中一个用作可搜索的物品名称字段，然后在该瓦片位置向游戏世界添加物品，甚至可以是像脚本函数名称这样奇特的东西。以下是关卡编辑器已经支持的每个瓦片的数据字段：

- 瓦片调色板编号
- 数据 1
- 数据 2
- 数据 3
- 数据 4
- 可碰撞
- 传送门
- 传送门 X
- 传送门 Y
- 传送门文件

这些字段目前已经足够，但如果需要，我们可以在未来添加新字段以满足新游戏的设计目标。我们需要对 Level 类 (Level.cs) 做一些新的更改，以处理关卡文件中的所有数据字段。首先，需要将新数据字段添加到 tilemapStruct 结构中，然后需要添加一个函数来返回 tilemap 中指定索引处的瓦片数据，以便玩家的角色精灵可以与关卡进行交互。换句话说，我们需要找出传送门的位置，并让角色被传送！以下是带有扩展的 tilemapStruct 和 loadTilemap() 函数的新 Level 类。新项目以粗体突出显示。





```csharp
public class Level
{
    public struct tilemapStruct
    {
        public int tilenum;
        public string data1;
        public string data2;
        public string data3;
        public string data4;
        public bool collidable;
        public bool portal;
        public int portalx;
        public int portaly;
        public string portalfile;
    }

    private Game p_game;
    private Size p_mapSize = new Size(0, 0);
    private Size p_windowSize = new Size(0, 0);
    private int p_tileSize;
    private Bitmap p_bmpTiles;
    private int p_columns;
    private Bitmap p_bmpScrollBuffer;
    private Graphics p_gfxScrollBuffer;
    private tilemapStruct[] p_tilemap;
    private PointF p_scrollPos = new PointF(0, 0);
    private PointF p_subtile = new PointF(0, 0);
    private PointF p_oldScrollPos = new PointF(-1, -1);

    public Level(ref Game game, int width, int height, int tileSize)
    {
        p_game = game;
        p_windowSize = new Size(width, height);
        p_mapSize = new Size(width * tileSize, height * tileSize);
        p_tileSize = tileSize;

        //create scroll buffer
        p_bmpScrollBuffer = new Bitmap(p_mapSize.Width + p_tileSize,
            p_mapSize.Height + p_tileSize);
        p_gfxScrollBuffer = Graphics.FromImage(p_bmpScrollBuffer);

        //create tilemap
        p_tilemap = new tilemapStruct[128 * 128];
    }

    public tilemapStruct getTile(PointF p)
    {
        return getTile((int)(p.Y * 128 + p.X));
    }

    public tilemapStruct getTile(int pixelX, int pixely)
    {
        return getTile(pixely * 128 + pixelX);
    }

    public tilemapStruct getTile(int index)
    {
        return p_tilemap[index];
    }

    //get/set scroll position by whole tile position
    public Point GridPos
    {
        get
        {
            int x = (int)p_scrollPos.X / p_tileSize;
            int y = (int)p_scrollPos.Y / p_tileSize;
            return new Point(x, y);
        }
        set
        {
            float x = value.X * p_tileSize;
            float y = value.Y * p_tileSize;
            p_scrollPos = new PointF(x, y);
        }
    }

    //get/set scroll position by pixel position
    public PointF ScrollPos
    {
        get { return p_scrollPos; }
        set { p_scrollPos = value; }
    }

    public bool loadTilemap(string filename)
    {
        try
        {
            XmlDocument doc = new XmlDocument();
            doc.Load(filename);
            XmlNodeList nodelist = doc.GetElementsByTagName("tiles");
            foreach (XmlNode node in nodelist)
            {
                XmlElement element = (XmlElement)node;
                int index = 0;
                tilemapStruct ts;
                string data;

                //read data fields from xml
                data = element.GetElementsByTagName("tile")[0].InnerText;
                index = Convert.ToInt32(data);
                data = element.GetElementsByTagName("value")[0].InnerText;
                ts.tilenum = Convert.ToInt32(data);
                data = element.GetElementsByTagName("data1")[0].InnerText;
                ts.data1 = Convert.ToString(data);
                data = element.GetElementsByTagName("data2")[0].InnerText;
                ts.data2 = Convert.ToString(data);
                data = element.GetElementsByTagName("data3")[0].InnerText;
                ts.data3 = Convert.ToString(data);
                data = element.GetElementsByTagName("data4")[0].InnerText;
                ts.data4 = Convert.ToString(data);
                data = element.GetElementsByTagName("collidable")[0].InnerText;
                ts.collidable = Convert.ToBoolean(data);
                data = element.GetElementsByTagName("portal")[0].InnerText;
                ts.portal = Convert.ToBoolean(data);
                data = element.GetElementsByTagName("portalx")[0].InnerText;
                ts.portalx = Convert.ToInt32(data);
                data = element.GetElementsByTagName("portaly")[0].InnerText;
                ts.portaly = Convert.ToInt32(data);
                data = element.GetElementsByTagName("portalfile")[0].InnerText;
                ts.portalfile = Convert.ToString(data);

                //store data in tilemap
                p_tilemap[index] = ts;
            }
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message);
            return false;
        }
        return true;
    }

    public bool loadPalette(string filename, int columns)
    {
        p_columns = columns;
        try
        {
            p_bmpTiles = new Bitmap(filename);
        }
        catch (Exception ex)
        {
            return false;
        }
        return true;
    }

    public void Update()
    {
        //fill the scroll buffer only when moving
        if (p_scrollPos != p_oldScrollPos)
        {
            p_oldScrollPos = p_scrollPos;

            //validate X range
            if (p_scrollPos.X < 0) p_scrollPos.X = 0;
            if (p_scrollPos.X > (127 - p_windowSize.Width) * p_tileSize)
                p_scrollPos.X = (127 - p_windowSize.Width) * p_tileSize;

            //validate Y range
            if (p_scrollPos.Y < 0) p_scrollPos.Y = 0;
            if (p_scrollPos.Y > (127 - p_windowSize.Height) * p_tileSize)
                p_scrollPos.Y = (127 - p_windowSize.Height) * p_tileSize;

            //calculate sub-tile size
            p_subtile.X = p_scrollPos.X % p_tileSize;
            p_subtile.Y = p_scrollPos.Y % p_tileSize;

            //fill scroll buffer with tiles
            int tilenum, sx, sy;
            for (int x = 0; x < p_windowSize.Width + 1; x++)
                for (int y = 0; y < p_windowSize.Height + 1; y++)
                {
                    sx = (int)p_scrollPos.X / p_tileSize + x;
                    sy = (int)p_scrollPos.Y / p_tileSize + y;
                    tilenum = p_tilemap[sy * 128 + sx].tilenum;
                    drawTileNumber(x, y, tilenum);
                }
        }
    }

    public void drawTileNumber(int x, int y, int tile)
    {
        int sx = (tile % p_columns) * (p_tileSize + 1);
        int sy = (tile / p_columns) * (p_tileSize + 1);
        Rectangle src = new Rectangle(sx, sy, p_tileSize, p_tileSize);
        int dx = x * p_tileSize;
        int dy = y * p_tileSize;
        p_gfxScrollBuffer.DrawImage(p_bmpTiles, dx, dy, src,
            GraphicsUnit.Pixel);
    }

    public void Draw(Rectangle rect)
    {
        Draw(rect.X, rect.Y, rect.Width, rect.Height);
    }

    public void Draw(int width, int height)
    {
        Draw(0, 0, width, height);
    }

    public void Draw(int x, int y, int width, int height)
    {
        Rectangle source = new Rectangle((int)p_subtile.X,
            (int)p_subtile.Y, width, height);
        p_game.Device.DrawImage(p_bmpScrollBuffer, x, y, source,
            GraphicsUnit.Pixel);
    }
}
```

## 这是一个数据驱动的游戏世界

在上一章中，我们学习了如何创建树木精灵列表并在游戏世界中绘制它们，以便当玩家移动时，树木会出现在滚动视口内。当你想要散布随机环境物品（如灌木、房屋、咖啡店、软件商店，嗯，任何你想要的东西）时，这效果很好。我们也可以使用关卡编辑器将对象定位到特定位置，这比使用随机性更有用，尤其是当你需要指望某个东西在某个位置时。例如，你可能有一个任务，要求玩家找到某个地标，附近埋藏着宝藏。

数据字段编号为 1 到 4，可以包含任何类型的数据——数字或字符串。如果我们使用这些字段来定位物品，可以这样使用它们：

- 数据 1：物品编号
- 数据 2：位置 x
- 数据 3：位置 y
- 数据 4：脚本函数

物品编号将来自游戏物品数据库，或者可能是精灵的编号或 _名称_。物品的 x.y 位置在数据 2 和 3 中。第四个有点有趣。什么是脚本函数？这有点超出本书的范围，但如果我们想 _真正_ 让这个关卡编辑器和游戏引擎变得有趣，我们可以为游戏添加 Lua 脚本支持。Lua 是一种解释型编程语言——这意味着 Lua 源代码不会被编译；它只是存储在文本文件中并被视为文本，然而 Lua 解释器会在运行时 _运行_ 我们的脚本代码。对脚本的影响是巨大的。想象一下能够 _在不重启游戏的情况下_ 编辑脚本。是的，这是可能的：编辑脚本，保存它，然后使用 Lua 解释器加载并执行脚本。就像我说的，这有点复杂，但它为游戏增加了巨大的设计自由度，否则游戏将受限于其数据和引擎。我们将在下一节为游戏添加 Lua 脚本支持。

现在我们需要查看一些代码来使这一切正常工作。其中，我们现在需要在 `loadTilemap()` 函数中做一些工作，因为有了新字段。

### 创建传送门

传送门是通往另一个维度的门户。或者，就我们这里的编辑器而言，是地图上的一个新 x.y 位置。或者是另一个地图文件！让我们先从单个地图上的一系列传送门开始，然后看看如何传送到另一个世界。请查看图 9.1 中高亮显示的瓦片的数据。传送门标志已被选中，而 x 和 y 字段设置为坐标 (101,16)。这里的示例使用地面上的游戏世界表示，而不是地牢关卡，以便清晰——地牢关卡既更小又更难移动。

位置 (101,16) 在地图的右侧，如图 9.2 所示。我们想要做的是，当我们的角色走进传送门瓦片时，游戏跳转到该位置。附近，目标位置是另一个传送门瓦片。





![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_232_0.png)

### 图 9.1 使用门户数据字段创建门户。

如果你在想为什么两个门户没有直接连接在一起，如果你愿意，可以自行尝试，但如果你将一个门户指向包含 *另一个* 门户的方块，那么你的角色将传送两次。除非你想要这种行为，就不要直接连接门户方块——让一个门户将玩家传送到附近，但不要直接传送到另一个门户上。或者，大胆去做，亲自看看会发生什么！在我们的示例中，你必须按 Space 键来触发门户，但如果你使用自动传送，那么玩家可能会被反复传送，甚至可能陷入门户循环。

## 传送到另一个维度

要让门户正常工作，我们首先需要做的是隔离角色精灵实际上位于“地面”的部分，可以说是这样。默认情况下，玩家精灵（在我们的代码中称为 *hero*）位于屏幕的左上角。由于精灵的大小为 96x96 像素，而 32x32 的方块要小得多，精灵占据了大量区域。如果我们使用左上角，那么玩家将从头部上方和左侧的位置与地面上的方块进行交互！这肯定行不通。因此，我们需要调整用于确定玩家行走方块的位置——我们需要隔离玩家的脚部。图 9.3 显示了玩家精灵的碰撞框。蓝色框表示整个角色的碰撞框，而小红色框（和红点）表示行走碰撞框。

小红色碰撞框及其中心的红点，才是我们实际想要用作中心点来确定精灵“行走于”哪个方块的内容。因此，当玩家走到门户方块上时，将准确地看起来像是精灵的脚在传送发生前触碰到了方块。Portal 演示程序将该坐标视为相对于滚动位置的位置，然后检索该位置方块的数据。图 9.4 显示了玩家所站立的门户方块的信息——请注意窗口左上角的消息。

在游戏中，门户的工作方式由你决定。你可以让它们在玩家仅仅踩到方块时自动传送玩家，也可以要求玩家执行某些操作——例如使用物品来触发门户。在我们的程序中，Space 键是触发器。当门户被激活时，玩家将被传送到目标坐标 (101,16)，如图 9.5 所示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_233_0.png)

### 图 9.2 地图上第一个门户的目标位置是 (103,16)。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_234_0.png)

### 图 9.3 隔离玩家精灵与地面的“脚”部接触。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_234_1.png)

### 图 9.4 检测玩家何时踩到门户方块。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_235_0.png)

### 图 9.5 门户已将玩家传送到地图的另一端！

## 技巧

> 对每个示例中相同的旧地面方块感到厌倦了吗？替换掉它们！我们鼓励你使用不同的一组地面方块，或向此集合添加新方块。我仅使用这些相同的方块是为了保持一致性。你可以在关卡编辑器和游戏中替换方块。唯一的要求是你的方块调色板图像的方向应与书中展示的一致，并且方块保持 32x32 像素的大小。否则，将需要进行一些代码更改。

## 查找方块碰撞

Portal 演示程序还会在方块中查找 `Collidable` 属性，并在识别出可碰撞方块时在屏幕上报告。图 9.6 显示了当玩家走过可碰撞方块时打印的消息。虽然在本示例中精灵尚未响应可碰撞方块，但我们可以利用此信息在游戏的下一个主要版本中启用碰撞响应。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_236_0.png)

### 图 9.6 检测可碰撞方块。

## 提示

> 这个快速示例尚未完全打磨，因此你可能会看到一些抖动的精灵和时序问题。重点是先让这些功能运行起来，之后再让它们运行得更出色！

## 秘密门

有了门户系统，我们现在可以利用它来创建秘密门，让玩家看起来能穿墙而过！门户只是一个方块属性，用于定义玩家被移动到的目标位置。如果你将门户的目标设置为仅一两个方块远的方块，那么看起来就像玩家正在跳过障碍物。你可以使用此技巧越过实心物体或墙壁，如果需要触发物体或钥匙，效果会更好。

## 门户演示程序

以下是门户演示程序的源代码。

```
using System;
using System.Collections.Generic;
using System.Threading;
using System.Data;
using System.Drawing;
using System.Windows.Forms;
using RPG;

namespace Portal_Project
{
    public partial class Form1 : Form
    {
        public struct keyStates
        {
            public bool up, down, left, right;
        }

        Game game;
        Level level;
        keyStates keyState;
        bool gameover = false;
        Sprite hero;
        int heroDir = 0;
        bool portalFlag = false;
        Point portalTarget;
        int drawLast = 0;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            this.Text = "Portal Demo";

            //create game object
            Form form = (Form)this;
            game = new Game(ref form, 800, 600);

            //create tilemap
            level = new Level(ref game, 25, 19, 32);
            level.loadTilemap("portals.level");
            level.loadPalette("palette.bmp", 5);

            //load hero
            hero = new Sprite(ref game);
            hero.Image = game.LoadBitmap("hero_sword_walk.png");
            hero.Columns = 9;
            hero.TotalFrames = 9 * 8;
            hero.Size = new Size(96, 96);
            hero.Position = new Point(400 - 48, 300 - 48);
            hero.AnimateWrapMode = Sprite.AnimateWrap.WRAP;
            hero.AnimationRate = 20;

            while (!gameover)
            {
                doUpdate();
            }
            Application.Exit();
        }

        private void Form1_KeyUp(object sender, KeyEventArgs e)
        {
            switch (e.KeyCode)
            {
                case Keys.Escape:
                    gameover = true;
                    break;
                case Keys.Up:
                case Keys.W:
                    keyState.up = false;
                    break;
                case Keys.Down:
                case Keys.S:
                    keyState.down = false;
                    break;
                case Keys.Left:
                case Keys.A:
                    keyState.left = false;
                    break;
                case Keys.Right:
                case Keys.D:
                    keyState.right = false;
                    break;
                case Keys.Space:
                    if (portalFlag)
                        level.GridPos = portalTarget;
                    break;
            }
        }

        private void Form1_KeyDown(object sender, KeyEventArgs e)
        {
            switch (e.KeyCode)
            {
                case Keys.Up:
                case Keys.W:
                    keyState.up = true;
                    break;
                case Keys.Down:
                case Keys.S:
                    keyState.down = true;
                    break;
                case Keys.Left:
                case Keys.A:
                    keyState.left = true;
                    break;
                case Keys.Right:
                case Keys.D:
                    keyState.right = true;
                    break;
            }
        }

        private void doUpdate()
        {
            //move the tilemap scroll position
            int steps = 8;
            PointF pos = level.ScrollPos;
            //up key movement
            if (keyState.up)
            {
                if (hero.Y > 300 - 48)
                    hero.Y -= steps;
                else
                {
                    pos.Y -= steps;
                    if (pos.Y < 0)
                        hero.Y -= steps;
                }
            }
            //down key movement
            else if (keyState.down)
            {
                if (hero.Y < 300 - 48)
                    hero.Y += steps;
                else
                {
                    pos.Y += steps;
                    if (pos.Y >= (127 - 19) * 32)
                        hero.Y += steps;
                }
            }

            //left key movement
            if (keyState.left)
            {
                if (hero.X > 400 - 48)
                    hero.X -= steps;
                else
                {
                    pos.X -= steps;
                    if (pos.X <= 0)
                        hero.X -= steps;
                }
            }
            //right key movement
            else if (keyState.right)
            {
                if (hero.X < 400 - 48)
                    hero.X += steps;
                else
                {
                    pos.X += steps;
                    if (pos.X >= (127 - 25) * 32)
                        hero.X += steps;
                }
            }

            //update scrolller position
            level.ScrollPos = pos;
            level.Update();

            //limit player sprite to the screen boundary
            if (hero.X < 32)
                hero.X = 32;
            else if (hero.X > 800 - 65)
                hero.X = 800 - 65;
            if (hero.Y < -48)
                hero.Y = -48;
        }
    }
}





```csharp
else if (hero.Y > 600 - 81) hero.Y = 600 - 81;

//orient the player in the right direction
if (keyState.up && keyState.right) heroDir = 1;
else if (keyState.right && keyState.down) heroDir = 3;
else if (keyState.down && keyState.left) heroDir = 5;
else if (keyState.left && keyState.up) heroDir = 7;
else if (keyState.up) heroDir = 0;
else if (keyState.right) heroDir = 2;
else if (keyState.down) heroDir = 4;
else if (keyState.left) heroDir = 6;
else heroDir = -1;
```

```csharp
//get the untimed core frame rate
int frameRate = game.FrameRate();
```

```csharp
//drawing code should be limited to 60 fps
int ticks = Environment.TickCount;
if (ticks > drawLast + 16)
{
    drawLast = ticks;
}
```

```csharp
//draw the tilemap
level.Draw(0, 0, 800, 600);
```

```csharp
//draw the hero
int startFrame = heroDir * 9;
int endFrame = startFrame + 8;
if (hero.Y > -1) hero.Animate(startFrame, endFrame);
hero.Draw();
```

```csharp
//print the stats
game.Print(700, 0, frameRate.ToString());
int y = 0;
game.Print(0, y, "Scroll " + level.ScrollPos.ToString());
y += 20;
game.Print(0, y, "Player " + hero.Position.ToString());
y += 20;

Point feet = HeroFeet();
```

```csharp
int tilex = (int)(level.ScrollPos.X + feet.X) / 32;
int tiley = (int)(level.ScrollPos.Y + feet.Y) / 32;
Level.tilemapStruct ts = level.getTile(tilex, tiley);
game.Print(0, y, "Tile " + tilex.ToString() + "," +
    tiley.ToString() + " = " + ts.tilenum.ToString());
y += 20;
if (ts.collidable)
{
    game.Print(0, y, "Collidable");
    y += 20;
}

if (ts.portal)
{
    game.Print(0, y, "Portal to " + ts.portalx.ToString() +
        "," + ts.portaly.ToString());
    portalFlag = true;
    portalTarget = new Point(ts.portalx - feet.X / 32,
        ts.portaly - feet.Y / 32);
    y += 20;
}
else
    portalFlag = false;

//highlight collision areas around player
game.Device.DrawRectangle(Pens.Blue, hero.Bounds);
game.Device.DrawRectangle(Pens.Red, feet.X + 16 - 1,
    feet.Y + 16 - 1, 2, 2);
game.Device.DrawRectangle(Pens.Red, feet.X, feet.Y, 32, 32);

//refresh window
game.Update();
Application.DoEvents();
}
else
{
    //throttle the cpu
    Thread.Sleep(1);
}
}
```

```csharp
//return bottom center position of hero sprite
//where feet are touching ground
private Point HeroFeet()
{
    return new Point((int)(hero.X + 32), (int)(hero.Y + 32 + 16));
}
}
```

## 升级！

本章对 Level 类和地下城爬行者游戏引擎代码都进行了重大改进，增加了检测可碰撞地块的代码，以及激活传送门的代码，使我们能够将玩家传送到新位置。虽然关卡编辑器提供了"portalfile"字段来实现传送到不同关卡文件中的位置，但我们将把该功能留到以后实现。信不信由你，我们现在已经拥有一个适合作为地下城爬行者游戏环境的游戏世界了！这意味着我们可以将注意力从游戏世界和关卡编辑转移到一个新主题——人类和怪物！

本页故意留空

## 第三部分

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_245_0.png)

## 探索地下城

本书的第三部分侧重于游戏性视角——创建让我们的地下城爬行者游戏栩栩如生的各个部分。到目前为止，我们一直专注于让东西显示在屏幕上并按预期工作，没有太多时间探索游戏性。现在我们拥有了游戏世界以及游戏所需的所有引擎级功能。本部分从创建角色编辑器并在游戏中使用自定义角色文件的章节开始。第11章和第12章接着通过探索对话系统、NPC和游戏的战斗方面来扩展角色内容。第13章和第14章开发了一个物品栏系统，使拾取宝藏和物品成为可能。最后，在最后两章中，开发了代码来填充地下城中的宝藏和怪物。

- 第10章：创建角色和怪物
- 第11章：对话：训练师、商人和NPC
- 第12章：战斗怪物、获得经验和升级
- 第13章：装备装备和拾取宝藏
- 第14章：填充地下城
- 第15章：世界的深处

本页故意留空

# 第 10 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_247_0.png)

## 创建角色和怪物

本章介绍使用自定义编辑器工具进行角色创建，并讨论基于角色种族、职业等的RPG通常关联的属性。你将学习如何获取角色类的设计，并通过将玩家角色的属性应用于战斗系统和任何传统RPG的其他方面（例如获得经验和升级）来在游戏中使用它们。其中一些问题将在即将到来的章节中更详细地处理，而在此处则为使用角色数据奠定了基础。角色编辑器使用与关卡编辑器相同的XML格式，因此我们将能够在新的 `Character` 类中使用类似代码来加载C#中的角色数据文件。

本章将涵盖以下内容：

- 角色类和属性
- 获得经验和升级
- 基础角色类
- 敌人和怪物类
- 在游戏中加载角色文件
- 角色美术

## 角色类和属性

之前的所有章节都专注于让完全动画化的玩家在滚动游戏世界中行走这一艰巨任务。动画和移动都应半现实，地块碰撞检测应防止玩家穿过实心且不可通行的地块（这仍然需要一些工作，但正在进展），以及使用传送门。既然这些基本问题已经解决，我们可以深入游戏设计以及战斗和NPC交互的细微差别。

### 属性

属性决定了角色在游戏中能做什么，无论是挥舞剑、射箭，还是防御他人的攻击。玩家属性是接下来角色创建过程中最重要的部分。

### 力量（STR）

力量代表角色携带重量和使用近战武器造成伤害的能力。它通常对使用近战武器的战士和圣骑士职业有好处。力量用于计算角色在命中成功时的攻击伤害（关于“命中”因素的详细信息，请参见“敏捷（DEX）”）。首先，玩家必须击中目标，然后才能计算伤害。因此，即使力量极高，如果敏捷太低，也很少会发挥作用。因此，这两个属性对近战战斗者都至关重要！STR对祭司（偏好智力）没什么用，对猎人（更依赖敏捷）也只有次要作用。

### 敏捷（DEX）

敏捷代表角色的敏捷性——手部的灵活运用。这影响有效使用近战武器和盾牌来格挡和招架攻击，以及使用弓等远程武器精准命中的能力。低DEX会导致角色有些笨拙，而高DEX意味着角色可以执行复杂动作（也许是双持武器）。敏捷决定战斗中的防御和命中几率因素。有关战斗计算的更多详细信息，请参见第12章“战斗怪物、获得经验和升级”。“命中几率”值会与防御者的防御值进行对抗，以确定攻击是否成功。因此，1级角色攻击20级角色几乎没什么用，因为他无法命中，更不用说造成伤害了。

### 耐力（STA）

耐力代表角色的耐力，即长时间继续进行某项活动的能力，并且直接用于计算生命值（健康）。高STA使角色能够在不休息的情况下进行漫长的战斗，而低STA会导致角色很快疲劳并在战斗中倒下。虽然每个职业都受益于耐力，但对近战角色来说更为重要，因为他们进行的是“近身”战斗。虽然低STA会导致猎人或祭司同样迅速倒下，但由于他们远程攻击，不太可能承受那么多打击。

### 智力（INT）

智力代表角色学习、记忆和解决问题的能力。祭司职业需要非常高的智力，而相对较低的智力在战士中很常见，因为在这些职业中，蛮力比智力更重要。此外，智力会影响击败敌人和完成任务等行为获得的经验量，因此智力高的角色升级会更快。这对远程职业很重要，因为他们通常战斗较少。

### 魅力（CHA）

魅力代表角色的吸引力，影响他人对角色的反应。高CHA吸引人，而低CHA排斥人——尽管在暴力的地下城爬行者世界中，“花美男子”对女士们也没什么用。相反，低CHA也代表不死僵尸等怪物的丑陋。CHA不仅仅代表角色或怪物的恐怖程度，而更多与个性和外貌吸引力相关。换句话说，危险生物（例如龙）也有可能很美丽。

### 生命值

生命值，或HP，代表角色拥有的健康量。HP最初（在1级时）通过将D8掷骰结果加到角色的耐力上来计算。





然后，每次角色升级时，都会通过再次掷骰增加额外的HP。因此，完全有可能创造出一个削弱的战士（通过持续掷出糟糕的点数），其HP甚至低于牧师。这一切都取决于运气，这也是RPG如此普遍引人入胜的原因。纯粹主义者会使用他们掷出的属性，而不太认真的玩家会重新掷骰创建角色，直到得到他们想要的点数。通常，职业修正值可以弥补糟糕的初始掷骰。

## 获得经验和升级

RPG中最有成就感的方面之一，就是通过在游戏中执行动作（通常是战斗）来获得经验，并为你的角色升级。当你开始游戏时，角色也从1级且无经验开始。这反映了玩家本身对游戏的技能水平，这也是RPG的魅力所在：你作为玩家，在获得游戏经验的同时，你的角色也在虚拟世界中同时获得经验。你们共同成长，成为一个浑然一体的“人”。

随着你玩游戏，你和你的角色都会进步，因此你会将部分自身身份转移到角色身上，在某些情况下，年轻玩家甚至会承担他们崇拜的英雄的一些身份。如果你设计得好，这种迷人的互惠关系真的可以把某人吸引到你的游戏中！就像我说过的，减少魔法，让玩家真正进入游戏世界，体验一些扎实、出色的战斗，让整个体验感觉更真实、不那么疏离。你要尽一切可能让玩家暂时放下“自己在玩游戏”的怀疑——你要通过让他们在角色上投入情感的方式，把他们带入你的游戏世界。

获得经验最常见的方式是与怪物和敌方角色战斗。由于命中几率、护甲等级、近战攻击、远程攻击、法术攻击及其他因素涉及大量计算，我将把战斗机制的讨论留到第12章。

## 基础角色职业

标准（或基础）职业既可用于玩家角色，也可用于非玩家角色（NPC）。你可以随心所欲地创建尽可能多的职业，使你的游戏世界多样化且有趣。我在这里描述的职业只是RPG中常见的职业，你可以将其视为标准职业。每个职业还有子职业，或该职业内的专精。例如，圣骑士实际上只是骑士的一个子职业，可能包括条顿骑士、十字军等等。

设计游戏时，你可以根据自己的意愿使其尽可能历史准确或虚构；不要觉得必须让每个职业都现实或基于历史。你可以创建虚构的骑士子职业，例如黑暗骑士或哥特骑士，并赋予其一些黑暗魔法能力。然而，我要鼓励你避免在游戏中覆盖魔法系统。许多RPG有可以被视为“打了类固醇的法师”的角色职业，因为整个游戏归结为升级法术和魔法，很少强调“现实”战斗。

你会惊讶于一个RPG只需几个魔法能力就能有多出色。你可以完全滥用花哨的魔法，这往往会使精心设计的故事情节变得平庸，并将有趣的角色变成火球术的靶子。没有任何战士应该能够使用魔法。想想看：战士基本上就是野蛮人——体格魁梧、身材高大的战士，在战场上使用蛮力砸碎头骨（想想《Conan》电影中的阿诺·施瓦辛格）。这类角色可以文明且受过教育，但许多游戏在这里模糊了界限，允许任何职业发展魔法能力。（我只是指出角色方面的一些明显设计问题。如果你真的想要一个魔法世界，那就大胆创造魔法角色；事实上，这听起来是一个非常有趣的游戏！）如果你在设计传统RPG，那么要让你的职业现实化，并保持魔法合理。想想《指环王》；这些故事是每个RPG的灵感来源。自J.R.R. 托尔金以来的一切都是衍生品！

角色编辑器工具能够对基础属性应用修正值，但这是一个手动过程。如果你在编辑器的cboClass列表中添加新职业，那么你将不得不在代码中手动更改修正值（提示：查找cboClass_SelectedIndexChanged()中的代码）。

我们可能采用的一个设计考虑是职业修正值的概念。假设你有一组标准职业，如即将列出的表格所示。与其使用相似的值从头重新创建一个职业，不如基于父职业创建一个子职业——并对属性进行少量修改，以生成具有自定义属性的新职业。

例如，假设你想创建一种名为狂战士的新战士类型，这是一个极其愚蠢且丑陋的角色，拥有巨大的力量和耐力。听起来有点可怕，不是吗？通过将狂战士的基础职业设置为战士，你可以随时修改基础职业，狂战士会自动随基础职业（战士）一起更改。这对于平衡游戏玩法非常有效，而不需要修改你在游戏中使用的每一个子职业。由于我们地下城爬行游戏中的角色职业系统基于职业，我们可以轻松地以这种方式对基础角色职业进行子类化，以创建新类型的角色。

### 提示

不用说，在RPG中扮演女性角色很有趣。不幸的是，我们没有游戏美术中四个玩家角色的女性对应物。是的，Reiner Prokein的美术中有一些女性NPC可用，但不是针对主要角色职业。如果你有可用的美术，我鼓励你在角色编辑器中添加性别属性。事实证明，性别对游戏玩法并不极其重要。

表10.1至10.4展示了我编程到编辑器中的角色职业结构的想法。由于这仅适用于编辑器，而不适用于任何游戏源代码，你可以修改编辑器以使用你自己偏好的值和职业。

为了保持游戏角色职业的平衡，为所有修正值使用一个标准总数非常重要，这样它们加起来都等于相同的数值。我将以下职业修正值基于总共15点。在测试游戏时，似乎数值低得多会使英雄角色不那么出色（比如，与农民相比），而数值高得多会导致异常强大的角色。如果你想让角色拥有一个非常高的属性，那么必须用另一个同样低的数值来平衡。还要注意，怪物不需要遵循此标准——大胆使用你想要的任何因素来创建独特的敌人。这个点数修正系统的目标是创建基于相同固定数量属性点的玩家角色。

### 提示

角色职业修正值应加起来总共15点。这些点数可以应用于任何属性。然后将这些修正值加到2D6掷骰上，以得出总属性值。

## 战士职业

战士职业代表最强的近战战士，能对对手造成巨大的毁灭性打击，但在低级时不太精准。战士就像全垒打打者，要么把球击出场外，要么被三振出局。在游戏中，低级战士会经常未命中，但一旦命中就会造成大量伤害，通常能击败大多数低级生物。在高级时，战士会获得相当数量的敏捷（DEX），以弥补初始低起始值。由于战士是一个充满怒气的野蛮人，他拥有低智力（INT）和魅力（CHA），因为这些属性不重要。战士可以穿戴锁甲或板甲，并拥有狂怒和狂暴等能力，在战斗中提升他的属性。从Tolkien等作品汲取灵感，人们可能会想到吉姆利。

| 属性 | 掷骰 | 修正值（+15） |
| :--- | :--- | :--- |
| 力量 | 2D6 | +8 |
| 敏捷 | 2D6 | +3 |
| 耐力 | 2D6 | +4 |
| 智力 | 2D6 | 0 |
| 魅力 | 2D6 | 0 |
| 生命值 | 1D8 | +STA |

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_253_0.png)

| 属性 | 掷骰 | 修正值（+15） |
| :--- | :--- | :--- |
| 力量 | 2D6 | +3 |
| 敏捷 | 2D6 | +3 |
| 耐力 | 2D6 | +8 |
| 智力 | 2D6 | 0 |
| 魅力 | 2D6 | +1 |
| 生命值 | 1D8 | +STA |

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_253_1.png)





## 圣骑士职业

圣骑士是一名近战战士，生存能力极强，攻防平衡。传统上，圣骑士是一名具备一定治疗能力的近战战士，介于战士和牧师之间。如果你想遵循圣骑士职业的这一传统观点，可以这样做。我对圣骑士采取了更简单的处理方式，使其伤害略低于战士，但能承受更多伤害。虽然CHA的一点数值可能看起来是浪费，但它反映了圣骑士作为一名迷人、英勇骑士的本质。他拥有能临时提升武器和护甲值的技能。圣骑士可以穿戴锁甲或板甲，偏好能找到的最亮眼、最擦得锃亮的装备。汲取大众灵感，可以参考托尔金作品中的博罗米尔或伊奥墨。

## 猎人职业

猎人是远程职业，没有近战能力，但能用弓造成巨大伤害。猎人行动敏捷，穿着轻型皮甲，通常为自己喜爱的弓准备多种不同类型的箭矢。猎人拥有高敏捷（DEX）以提高远程命中率，对力量（STR）和智力（INT）等属性需求较低。技能围绕提升命中率（远程命中率）的远程攻击加成展开。借鉴的好例子是托尔金作品中的勒苟拉斯。

| 属性 | 投骰 | 修正值（+15） |
|---|---|---|
| 力量 | 2D6 | +2 |
| 敏捷 | 2D6 | +8 |
| 耐力 | 2D6 | +4 |
| 智力 | 2D6 | 0 |
| 魅力 | 2D6 | +1 |
| 生命值 | 1D8 | +STA |

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_254_0.png)

## 牧师职业

牧师职业代表一位神职人员，他被迫与肆虐的不死生物大军作战，这支大军正在摧毁其路径上的一切。牧师不同于传统魔法使用者，既不愿也无法调用传统巫师和法师（他视其为对手）所熟知的魔法所需的邪恶力量。牧师使用神圣力量对抗邪恶的不死生物，绝不攻击其他人类。他的技能包括治疗和驱魔。托尔金宇宙中一个比较宽泛的例子可能是阿尔温。

**表 10.4 牧师属性**

| 属性 | 投骰 | 修正值（+15） |
|---|---|---|
| 力量 | 2D6 | 0 |
| 敏捷 | 2D6 | +6 |
| 耐力 | 2D6 | +1 |
| 智力 | 2D6 | +8 |
| 魅力 | 2D6 | 0 |
| 生命值 | 1D8 | +STA |

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_255_0.png)

## 作为NPC的农民

除了这些玩家角色职业外，你可能还想为世界中的一些普通人（如镇民、农民、农夫等）创建基础职业。这些非战斗NPC可能都共享同一个角色职业（战斗技能弱、经验差等等）。后面即将出现的任务系统需要这样的NPC。（参见表 10.5。）NPC不需要遵循保留给玩家角色职业的相同修正规则（同样，后者应被视为英雄）。请注意，NPC和怪物通常拥有比其等级所暗示的更高HP，通过提高早期难度来改善游戏体验——这会让玩家渴望快速升级。

## 怪物职业

我们还可以创建表 10.6 至 10.9 中描述的奇幻生物和怪物。这些生物是前所未有的，因为在“善良一方”没有与之匹敌的。但你不想让所有坏人都太强大——留给那些很少遇到的特殊怪物，否则游戏会太难玩。通常你希望为玩家可用的每种角色职业至少配备一种坏人，并复制这个

表 10.5 农民

| 属性 | 投骰 | 修正值 |
| :--- | :--- | :--- |
| 力量 | 1D6 | 0 |
| 敏捷 | 1D6 | 0 |
| 耐力 | 1D6 | 0 |
| 智力 | 1D6 | 0 |
| 魅力 | 1D6 | 0 |
| 生命值 | 1D8 | +STA |

角色遍布整个游戏世界。此外，你必须添加较弱的敌方角色，作为玩家升级的良好“经验包”。还要记住，怪物不会获得经验并升级，因此它们的初始属性应高于典型的1级玩家角色。由于人类但邪恶的角色与人类好人共享相同属性，我们无需单独定义。

请记住，这些是通用职业类型或种族，而非个体。由于不需要遵循修正标准，你可以尽情发挥创意。由于这些职业代表不同的等级范围，属性通过骰子投掷规格和修正值计算（两者在角色编辑器中均受支持）。

如果你想创建一个10级怪物，我建议为其属性掷10D6。如果期望等级为L，则每个属性投骰为LD6。然后可以使用修正值来调整骰子投掷，以确保达到怪物预期能力的最小值或最大值。例如，如果你想创建一个最小力量为20的僵尸，同时仍使用属性投骰，则在STR投骰上加20，结果将是20 + STR。只要最小值被限制为零，添加负修正值也是可以的。如果你想在编辑器数据中明确指定怪物等级，请随意将其添加为新属性——我只是更喜欢摆脱数字游戏，让玩家通过与怪物战斗来了解其能力（出于增强暂时放下怀疑的兴趣）。

最后一点，没有必要为怪物掷魅力属性，因此我在这些表中将CHA设为0。如果你在自己的游戏中对此属性有用途，请随意使用！

### 骷髅战士

骷髅战士是不死生物大军的主力，因此在游戏世界中_几乎无处不在_。4级时，这些家伙对新手玩家来说相当棘手，但玩家升几级后就能轻松应对。骷髅战士拥有高力量和耐力，以及大量生命值！

| 属性 | 投骰 | 修正值 |
|---|---|---|
| 力量 | 4D6 | +10 |
| 敏捷 | 4D6 | +6 |
| 耐力 | 4D6 | +8 |
| 智力 | 4D6 | 0 |
| 魅力 | 0 | 0 |
| 生命值 | 4D8 | +STA |

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_257_0.png)

### 骷髅弓箭手

骷髅弓箭手在成为不死生物之前曾是某支未知军队的支援单位，因此弓箭手不如战士和狂战士多，但他们通常训练有素，远程打击更具杀伤力。尽管处于不死状态，他们在战斗中仍保留原有技能——他们是箭术精湛的神射手，所以务必迅速近身，在他们射出太多箭矢之前将其消灭。

| 属性 | 投骰 | 修正值 |
|---|---|---|
| 力量 | 8D6 | +14 |
| 敏捷 | 8D6 | +20 |
| 耐力 | 8D6 | +16 |
| 智力 | 8D6 | 0 |
| 魅力 | 0 | 0 |
| 生命值 | 8D8 | +STA |

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_257_1.png)

### 狂战士

狂战士是迷失的探险者，在试图找出地下城出路的过程中发疯了，对玩家和其他探险者构成威胁。失去了大部分原始装备（以及理智），狂战士在迷宫多层的通道中游荡，不再记得自己的目的是什么，但仍渴望去某个地方。那个地方是回到最上层并逃出地下城，但由于失去了理智，他们不再记得那个目标，只是攻击所有靠近的东西。

| 属性 | 投骰 | 修正值 |
|---|---|---|
| 力量 | 12D6 | +20 |
| 敏捷 | 12D6 | +18 |
| 耐力 | 12D6 | +16 |
| 智力 | 12D6 | 0 |
| 魅力 | 0 | 0 |
| 生命值 | 12D8 | +STA |

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_258_0.png)

### 僵尸

僵尸是你在地下城深处遇到的不死生物大军的主力。他们是迷失的冒险者和鲁莽农民的结合体，他们

| 属性 | 投骰 | 修正值 |
|---|---|---|
| 力量 | 16D6 | +22 |
| 敏捷 | 16D6 | +12 |
| 耐力 | 16D6 | +28 |
| 智力 | 16D6 | 0 |
| 魅力 | 0 | 0 |
| 生命值 | 16D8 | +STA |

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_258_1.png)





不幸掉入地牢上方的陷阱中，或者（更糟的是）被其他僵尸抓住拖入深渊的，僵尸是一种毫无意识的杀手，渴望人类的大脑。因此，僵尸对自己的存在感到困惑，并相信自己仍然需要进食。它们不携带任何武器或盔甲。尽管没有武器，僵尸却极其危险，因为它们在倒下之前可以承受惊人的伤害。

## 角色编辑器

角色编辑器是一个用于创建和编辑游戏角色的 Visual Basic 程序。我知道你在想什么——Basic？我们不需要因为语言的原因就在工具编程上重复造轮子！角色编辑器花了几周时间开发，已经达到了一个非常完善的程度，与我们地牢爬行引擎的代码库配合得非常出色。我曾考虑仅为这一章将其移植到 C#，但我宁愿把时间花在游戏开发上，而不是仅仅为了编程语言而重新发明编辑器。由于 .NET Framework 库的缘故，C# 和 Basic 本来就是合作伙伴，几乎可以互换。每个角色将存储在其自己的文件中，扩展名为 .char，尽管这些数据也和关卡编辑器数据一样只是 XML。图 10.1 显示了角色编辑器程序正在运行。

我通常不认为有必要共享像这个编辑器这样复杂的基于表单的应用程序的源代码，因为你不能仅凭这段源代码就创建出编辑器，而且要列出每个控件的属性来尝试以教程方式构建它，这太复杂了。如果你有兴趣了解该工具的工作原理，角色编辑器工具的完整源代码已包含在章节资源文件中。

### 提示

> "掉落金币" 和 "掉落物品" 字段目前尚未使用，但已为第 13 章 "装备装备和掠夺宝藏" 预留。当我们有代码来处理这些数据字段时，就可以编辑怪物角色文件并指定我们希望它们掉落什么，但首先我们需要一个物品编辑器。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_260_0.png)

图 10.1
角色编辑器工具。

表 10.10 提供了角色数据文件中存储的字段列表。

| 字段名 | 描述 |
| :--- | :--- |
| name | 角色的全名 |
| class | 角色的职业（战士等） |
| race | 角色的种族（人类等） |
| desc | 该角色的简短描述 |
| str | 力量属性 |
| dex | 敏捷属性 |
| sta | 耐力属性 |
| int | 智力属性 |
| cha | 魅力属性 |
| hitpoints | 生命值（健康） |
| anim_walk_filename | 行走动画文件名 |
| anim_walk_width | 行走动画帧宽度 |
| anim_walk_height | 行走动画帧高度 |
| anim_walk_columns | 行走动画表列数 |
| anim_attack_filename | 攻击动画文件名 |
| anim_attack_width | 攻击动画帧宽度 |
| anim_attack_height | 攻击动画帧高度 |
| anim_attack_columns | 攻击动画表列数 |
| anim_die_filename | 死亡动画文件名 |
| anim_die_width | 死亡动画帧宽度 |
| anim_die_height | 死亡动画帧高度 |
| anim_die_columns | 死亡动画表列数 |
| dropgold1 | 最小掉落金币 |
| dropgold2 | 最大掉落金币 |

## 加载角色文件

根据迄今讨论的各个职业的描述，你知道想在游戏中使用什么类型的数据，而这些数据现在可以使用新的角色编辑器工具进行编辑。那么，如何在游戏中使用这些角色文件呢？我们已经有一个非常方便的 Level 类，可以用这样的代码让游戏世界非常容易地滚动：

```
Level level = new Level(game, 25, 19, 32);
level.loadTilemap("sample.level");
level.loadPalette("palette.png", 5);
```

加载关卡后，我们可以根据 .level 文件内的数据，使用简单的属性来滚动和绘制关卡！我也希望游戏角色具有同样的功能！我们有一个很棒的角色编辑器可用，但它使用了_大量_数据来定义具有独特属性的角色，因此我们还需要一个类来处理角色。我希望能够加载一个 char 文件，并让类自动加载三个精灵表（用于行走、攻击和死亡）。该类还应跟踪它处于哪个“状态”，并根据动画状态和所有动画属性自动绘制相应的精灵动画，全部封装在一个 Draw() 例程中。下面是一个示例：

```
Character hero = new Character(ref game);
hero.Load("paladin.char");
hero.Position = new Point(400, 300);
...
hero.Draw();
```

## 角色类

到目前为止，Character 类是整本书中最大的类，但这并不意味着它过于复杂，它只是有大量数据需要跟踪，并且使用了许多方便的属性。这是一个非常用户友好的类，但这意味着类的前面有大量代码。最终结果是类定义中有大量代码，但我们在游戏中处理角色时需要的代码要少得多。这个类在接下来的章节中必然需要进行更改，以容纳我们尚未涵盖的功能，比如获得经验和升级（这些功能目前还不在类中！）。不用担心，我们的角色将获得经验并升级——还会掠夺宝藏和执行任务！

```
using System;
using System.Collections.Generic;
using System.Xml;
using System.Drawing;
using System.Windows;
using System.Windows.Forms;

namespace RPG
{
    class Character
    {

        public enum AnimationStates
        {
            Walking = 0,
            Attacking = 1,
            Dying = 2
        }

        private Game p_game;
        private PointF p_position;
        private int p_direction;
        private AnimationStates p_state;

        //character file properties:
        private string p_name;
        private string p_class;
        private string p_race;
        private string p_desc;
        private int p_str;
        private int p_dex;
        private int p_sta;
        private int p_int;
        private int p_cha;
        private int p_hitpoints;
        private int p_dropGold1;
        private int p_dropGold2;
        private string p_walkFilename;
        private Sprite p_walkSprite;
        private Size p_walkSize;
        private int p_walkColumns;
        private string p_attackFilename;
        private Sprite p_attackSprite;
        private Size p_attackSize;
        private int p_attackColumns;
        private string p_dieFilename;
        private Sprite p_dieSprite;
        private Size p_dieSize;
        private int p_dieColumns;

        public Character(ref Game game)
        {
            p_game = game;
            p_position = new PointF(0, 0);
            p_direction = 1;
            p_state = AnimationStates.Walking;
        }

        //initialize loadable properties
        p_name = "";
        p_class = "";
        p_race = "";
        p_desc = "";
        p_str = 0;
        p_dex = 0;
        p_sta = 0;
        p_int = 0;
        p_cha = 0;
        p_hitpoints = 0;
        p_dropGold1 = 0;
        p_dropGold2 = 0;
        p_walkSprite = null;
        p_walkFilename = "";
        p_walkSize = new Size(0, 0);
        p_walkColumns = 0;
        p_attackSprite = null;
        p_attackFilename = "";
        p_attackSize = new Size(0, 0);
        p_attackColumns = 0;
        p_dieSprite = null;
        p_dieFilename = "";
        p_dieSize = new Size(0, 0);
        p_dieColumns = 0;
    }

    public string Name
    {
        get { return p_name; }
        set { p_name = value; }
    }

    public string PlayerClass
    {
        get { return p_class; }
        set { p_class = value; }
    }

    public string Race
    {
        get { return p_race; }
        set { p_race = value; }
    }

    public string Description
    {
        get { return p_desc; }
        set { p_desc = value; }
    }

    public int STR
    {
        get { return p_str; }
        set { p_str = value; }
    }

    public int DEX
    {
        get { return p_dex; }
        set { p_dex = value; }
    }

    public int STA
    {
        get { return p_sta; }
        set { p_sta = value; }
    }

    public int INT
    {
        get { return p_int; }
        set { p_int = value; }
    }

    public int CHA
    {
        get { return p_cha; }
        set { p_cha = value; }
    }

    public int HitPoints
    {
        get { return p_hitpoints; }
        set { p_hitpoints = value; }
    }
}




```csharp
public int DropGoldMin
{
    get { return p_dropGold1; }
    set { p_dropGold1 = value; }
}

public int DropGoldMax
{
    get { return p_dropGold2; }
    set { p_dropGold2 = value; }
}

public Sprite GetSprite
{
    get
    {
        switch (p_state)
        {
            case AnimationStates.Walking:
                return p_walkSprite;
            case AnimationStates.Attacking:
                return p_attackSprite;
            case AnimationStates.Dying:
                return p_dieSprite;
            default:
                return p_walkSprite;
        }
    }
}

public PointF Position
{
    get { return p_position; }
    set { p_position = value; }
}

public float X
{
    get { return p_position.X; }
    set { p_position.X = value; }
}

public float Y
{
    get { return p_position.Y; }
    set { p_position.Y = value; }
}

public int Direction
{
    get { return p_direction; }
    set { p_direction = value; }
}

public AnimationStates AnimationState
{
    get { return p_state; }
    set { p_state = value; }
}

public void Draw()
{
    int startFrame, endFrame;
    switch (p_state)
    {
        case AnimationStates.Walking:
            p_walkSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_walkColumns;
                endFrame = startFrame + p_walkColumns - 1;
                p_walkSprite.AnimationRate = 30;
                p_walkSprite.Animate(startFrame, endFrame);
            }
            p_walkSprite.Draw();
            break;
        case AnimationStates.Attacking:
            p_attackSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_attackColumns;
                endFrame = startFrame + p_attackColumns - 1;
                p_attackSprite.AnimationRate = 30;
                p_attackSprite.Animate(startFrame, endFrame);
            }
            p_attackSprite.Draw();
            break;
        case AnimationStates.Dying:
            p_dieSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_dieColumns;
                endFrame = startFrame + p_dieColumns - 1;
                p_dieSprite.AnimationRate = 30;
                p_dieSprite.Animate(startFrame, endFrame);
            }
            p_dieSprite.Draw();
            break;
    }
}

private string getElement(string field, ref XmlElement element)
{
    string value = "";
    try
    {
        value = element.GetElementsByTagName(field)[0].InnerText;
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
    return value;
}

public bool Load(string filename)
{
    try
    {
        //open the xml file
        XmlDocument doc = new XmlDocument();
        doc.Load(filename);
        XmlNodeList list = doc.GetElementsByTagName("character");
        XmlElement element = (XmlElement)list[0];

        //read data fields
        string data;
        p_name = getElement("name", ref element);
        p_class = getElement("class", ref element);
        p_race = getElement("race", ref element);
        p_desc = getElement("desc", ref element);

        data = getElement("str", ref element);
        p_str = Convert.ToInt32(data);

        data = getElement("dex", ref element);
        p_dex = Convert.ToInt32(data);

        data = getElement("sta", ref element);
        p_sta = Convert.ToInt32(data);

        data = getElement("int", ref element);
        p_int = Convert.ToInt32(data);

        data = getElement("cha", ref element);
        p_cha = Convert.ToInt32(data);

        data = getElement("hitpoints", ref element);
        p_hitpoints = Convert.ToInt32(data);

        data = getElement("anim_walk_filename", ref element);
        p_walkFilename = data;

        data = getElement("anim_walk_width", ref element);
        p_walkSize.Width = Convert.ToInt32(data);

        data = getElement("anim_walk_height", ref element);
        p_walkSize.Height = Convert.ToInt32(data);

        data = getElement("anim_walk_columns", ref element);
        p_walkColumns = Convert.ToInt32(data);

        data = getElement("anim_attack_filename", ref element);
        p_attackFilename = data;

        data = getElement("anim_attack_width", ref element);
        p_attackSize.Width = Convert.ToInt32(data);

        data = getElement("anim_attack_height", ref element);
        p_attackSize.Height = Convert.ToInt32(data);

        data = getElement("anim_attack_columns", ref element);
        p_attackColumns = Convert.ToInt32(data);

        data = getElement("anim_die_filename", ref element);
        p_dieFilename = data;

        data = getElement("anim_die_width", ref element);
        p_dieSize.Width = Convert.ToInt32(data);

        data = getElement("anim_die_height", ref element);
        p_dieSize.Height = Convert.ToInt32(data);

        data = getElement("anim_die_columns", ref element);
        p_dieColumns = Convert.ToInt32(data);

        data = getElement("dropgold1", ref element);
        p_dropGold1 = Convert.ToInt32(data);

        data = getElement("dropgold2", ref element);
        p_dropGold2 = Convert.ToInt32(data);
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
        return false;
    }

    //create character sprites
    try
    {
        if (p_walkFilename != "")
        {
            p_walkSprite = new Sprite(ref p_game);
            p_walkSprite.Image = LoadBitmap(p_walkFilename);
            p_walkSprite.Size = p_walkSize;
            p_walkSprite.Columns = p_walkColumns;
            p_walkSprite.TotalFrames = p_walkColumns * 8;
        }

        if (p_attackFilename != "")
        {
            p_attackSprite = new Sprite(ref p_game);
            p_attackSprite.Image = LoadBitmap(p_attackFilename);
            p_attackSprite.Size = p_attackSize;
            p_attackSprite.Columns = p_attackColumns;
            p_attackSprite.TotalFrames = p_attackColumns * 8;
        }

        if (p_dieFilename != "")
        {
            p_dieSprite = new Sprite(ref p_game);
            p_dieSprite.Image = LoadBitmap(p_dieFilename);
            p_dieSprite.Size = p_dieSize;
            p_dieSprite.Columns = p_dieColumns;
            p_dieSprite.TotalFrames = p_dieColumns * 8;
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
        return false;
    }
    return true;
}

private Bitmap LoadBitmap(string filename)
{
    Bitmap bmp = null;
    try
    {
        bmp = new Bitmap(filename);
    }
    catch (Exception ex) { }
    return bmp;
}
```

动画角色美术资源

现在，我想讨论如何为本游戏准备精灵。每个精灵在每种动画类型所用的帧数以及可用的动画类型方面都略有不同。我在游戏中使用的所有角色精灵都包含完整的八方向行走动画序列，以及使用武器攻击的帧。有些精灵有死亡动画，有些则有奔跑和下落动画。通常，为了使游戏尽可能保持一致，你会使用对于游戏中发生的关键动画具有完全相同动画帧数的角色精灵，这样在切换角色职业时无需更改任何源代码。但由于我们的编辑器将精灵数据存储在角色数据文件中，我们无需担心保持所有动画统一。图 10.2 显示了圣骑士角色的行走动画精灵集。

Reiner's Tilesets 的源美术资源并非这种格式，而是将每个动画帧存储在单独的位图文件中。将这些帧合并为精灵动画表的最简单方法是使用 Cosmigo 的 Pro Motion 精灵动画程序。由于 Pro Motion 在处理单一动画条带时效果最佳，我决定导入角色行走动画在所有八个方向上的每组位图。使用 Pro Motion，我将所有 64 帧动画转换为单个精灵表。

没有什么能比得上实验，因此由你使用 Reiner's Tilesets（及其他来源）提供的免费精灵来增强地下城爬行者游戏，以满足你自己的需求。本书只能做到这么多

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_273_0.png)

图 10.2
圣骑士精灵的行走动画。

因此，我想在此尽可能多地为你提供工具、技巧和窍门！www.reinerstilesets.de 上有成千上万的精灵和图块可供你用于自己的游戏！对于你可能想添加到 RPG 中的任何东西，都有相应的精灵！

本章讨论的所有角色和怪物都经过非常谨慎的选择，因为我们为它们都有可用的美术资源。通常，当一款游戏从零开始设计时，游戏设计师不会将自己局限于现有的美术资源，因为在游戏开发之前根本不存在任何美术资源。但在我们的情况中，我们拥有 Reiner Prokein (www.reinerstileset.de) 提供的所有这些美术资源。我强烈建议你开始



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_274_0.png)

图 10.3 战士角色的行走、攻击和死亡精灵图表。

与其先设计再寻找美术资源，不如以美术资源为基础来设计游戏角色（除非你认识一位能干这活的有才华的艺术家！）。

游戏中使用的所有精灵图表都对 Reiner Prokein 提供的原始来源进行了大幅修改。精灵图表中的所有精灵都按列和行排列，透明区域已在每个文件中转换为 Alpha 通道，文件保存为便携式网络图形（PNG）格式。当你访问 Reiner 的网站时，你找不到这样的精灵图表，因为它们是以单独位图形式提供的。只需注意，为游戏添加新角色或动画需要你额外做一些工作。图 10.3 展示了战士角色使用的三张图表——请注意每张图表的列数不同，这由角色编辑器和 Character 类处理！

## 角色演示

让我们用新的 Character 类和美术资源试试手。从功能上讲，Character 演示程序与第 9 章中的 Portal 演示程序差别不大。不过，所有角色代码现在都转移到了 Character 类中，该类知道如何加载 .char 文件（由角色编辑器工具创建），解析 XML 字段，并为每个角色创建所需的三个精灵。此外，三种动画状态可以使用标准数字

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_275_0.png)

图 10.4
我们现在可以杀死玩家角色了——等等，这是件好事吗？

键 1、2 和 3。结果如图 10.4 所示。这个演示看起来有点滑稽，因为你必须移动才能显示攻击和死亡动画，但这没关系，因为这些动画在正常行走时不会使用，只有在触发其他动作时才会使用。重点是，Character 类可以正常工作！

由于 Character 演示的代码源自第 9 章的示例，我将只向你展示与新 Character 类相关的代码部分，并让你打开项目查看完整源代码。由于 Character 类模仿了 Sprite 类的一些属性，并通过 GetSprite() 函数提供当前精灵对象，我们可以用基于 Character 的代码替换此演示中大部分特定于 Sprite 的代码，而无需进行重大更改。

首先，我们声明一个新的 Character 变量：

```
Character hero;
```

接下来，我们创建 hero 对象并设置其初始位置。

```
hero = new Character(ref game);
hero.Load("paladin.char");
hero.Position = new Point(400 - 48, 300 - 48);
```

在 Form1_KeyUp() 事件中，使用 1、2 和 3 键更改 AnimationState 属性，以测试三种不同的角色状态（即 Walking、Attacking 和 Dying）。

```
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Escape: gameover = true; break;
        case Keys.Up:
        case Keys.W: keyState.up = false; break;
        case Keys.Down:
        case Keys.S: keyState.down = false; break;
        case Keys.Left:
        case Keys.A: keyState.left = false; break;
        case Keys.Right:
        case Keys.D: keyState.right = false; break;
        case Keys.Space:
            if (portalFlag) level.GridPos = portalTarget;
            break;
        case Keys.D1:
            hero.AnimationState = Character.AnimationStates.Walking;
            break;
        case Keys.D2:
            hero.AnimationState = Character.AnimationStates.Attacking;
            break;
        case Keys.D3:
            hero.AnimationState = Character.AnimationStates.Dying;
            break;
    }
}
```

**提示**
按 1、2、3 键更改玩家精灵的动画。

在主循环函数 doUpdate() 中，我们只需调用 hero.Draw()，它既能为角色精灵设置动画，又能绘制它。这个 Draw() 函数非常智能，它甚至可以根据动画状态自动确定绘制哪个精灵。注意代码变化了多么少！这是由于 Sprite 类和 Character 类之间的相似性（这是有意为之！）。

```
int ticks = Environment.TickCount;
if (ticks > drawLast + 16)
{
    drawLast = ticks;

    //draw the tilemap
    level.Draw(0, 0, 800, 600);

    //draw the hero
    hero.Draw();
    ...
}
```

这不是 Character 演示项目的完整代码清单，由于篇幅原因必须省略。请打开完整的项目（www.coursesptr.com/downloads）并浏览此程序的源代码。

## 升级！

新的角色编辑器工具和能够处理新 .char 文件的 Character 类共同极大地提升了我们游戏的潜在玩法，增加了更多数据驱动的功能！现在可以设计全新的角色或怪物，编辑精灵图表图像，将新角色保存到数据文件，然后在游戏中加载它，只需几行代码，新角色就能在几分钟内在游戏中移动！Character 类不仅用于玩家角色，我们还将用于怪物和 NPC！这真的令人兴奋，因为这意味着你不再被困在设计师放入游戏中的内容里（至少，基于这些工具的游戏是这样）。如果你想调整一个角色，不需要编辑任何源代码，只需在角色编辑器中打开文件，进行更改，保存，然后在游戏中再次试用。这就是游戏编辑器工具的美妙之处，也是为什么这是游戏行业的热门话题，熟练的工具程序员供不应求。

# 对话：训练师、商人和 NPC

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_279_0.png)

本章的目的是为游戏构建一个对话系统，以便玩家角色可以与非玩家角色（NPC）交谈。这很重要，因为对话系统将允许玩家出售在地牢中捡到的物品和宝藏，并购买新装备以提高攻击和防御能力。本章开发的对话系统将用于以本章关注的单一目的之外的更多方式与玩家通信。在未来的章节中，该系统还将用于战斗和拾取战利品。

本章将涵盖以下内容：

- 创建“商人”NPC
- 开始对话
- 对话选择
- 眼神交流
- 定位对话窗口
- 对话 GUI
- 完整的 Dialogue 类

## 与 NPC 交谈

为了让对话系统在游戏中正常工作，第一步是允许玩家引起 NPC 的注意，NPC 可能正在四处走动，或停留在某个特定位置，通常是在城镇、商店或街道上。与 NPC 交谈通常需要走近他们并点击“交谈”按钮。在主机游戏中，这通常是非战斗按钮之一（例如 Xbox 360 控制器上的 X 或 Y 按钮）。在你进入 NPC 范围之前，无法与其交谈。因此，我们需要使用距离函数来判断是否足够靠近 NPC。有趣的是，这段距离代码在下一章中还将用于战斗——你知道，这样你只有在足够靠近敌人时才能攻击它。

## 创建“商人”NPC

本章的示例只有一个 NPC——商人角色。通常，在包含城镇的关卡文件中会看到许多 NPC，而不仅仅是一个角色。但这个演示会比较简单，以便你研究代码并理解这个 NPC 的工作原理。之后添加更多角色将不成问题。我们需要像对待游戏中的其他任何对象一样对待 NPC，并适当地渲染它们。你还记得第 8 章“将对象添加到地牢”中的 Tree 演示吗？现在将使用同样的代码来绘制 NPC，不过这次不会使用数组或列表，因为只有一个对象。如果你想看一个包含许多角色、场景对象和怪物的完整 NPC 系统，请参阅最后一章中的完整游戏！

我们将再次使用角色编辑器来创建商人角色，如图 11.1 所示。你会在图中看到，商人没有值得注意的真实属性。这是因为商人不能战斗，甚至不能被攻击。还要注意，商人所谓的“动画”图表只使用了一张图像，且所有三个图表的 columns 属性都设置为 1。这个角色不需要动画或移动，这使得美术要求保持简单！





![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_281_0.png)

图 11.1 编辑器中的商人角色。

## 开始对话

由于玩家和 NPC 都基于 Character 类，我们知道它们具有相同的属性，包括一个返回 PointF 的 Position 属性（PointF 类似于常规 Point 结构，但包含浮点数而不是整数）。那么，我们如何利用两个角色的位置来计算它们之间的距离呢？首先，我们将每个角色的位置视为它们之间连线的端点，如图 11.2 所示。

## 提示

> 上一章为了节省篇幅，从 Character 类中省略了这些属性。本章中提到的一些属性可能会让你感到惊讶。请打开项目以查看完整的源代码。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_282_0.png)

图 11.2 使用两个精灵的中心点来计算它们之间的距离。

当使用距离来判断两个精灵是否发生碰撞时，我们必须做的是计算每个精灵的中心点，计算精灵的半径（从中心点到边缘），然后检查两个中心点之间的距离。如果距离小于两个半径之和，那么你知道精灵正在重叠。为什么？因为每个精灵的半径相加后，应该小于两个精灵之间的距离。

要计算任意两点之间的距离，可以使用经典的距离公式。可以将任意两点视为直角三角形两条边的端点，从而将其转换为直角三角形，如图 11.3 所示。取每个点的 X 和 Y 的增量值，对每个增量值求平方，将它们相加，然后开平方，即可得到两点之间的距离。以下是用伪代码编写的公式：

```
delta_x = x2 - x1
delta_y = y2 - y1
delta_x_squared = delta_x * delta_x
delta_y_squared = delta_y * delta_y
distance = square root ( delta_x_squared + delta_y_squared)
```

以下是一个满足我们计算距离需求的函数。如果将此 Distance() 函数连同一些重载参数一起添加到 Game 类中，则其可重用性最高。我们可能还需要一个更具体的函数，适用于玩家的站立位置（返回到另一个 Character 的距离），因此向 Character 类添加一个同样计算距离的辅助函数可能也会有所帮助。

```
public double Distance(PointF first, PointF second)
{
    float deltaX = second.X - first.X;
    float deltaY = second.Y - first.Y;
    double dist = Math.Sqrt(deltaX * deltaX + deltaY * deltaY);
    return dist;
}
```

但是，我们不想仅使用玩家的原始 X,Y 位置进行比较。还记得在第 9 章“通过传送门更深入地探索地下城”中，我们需要比较玩家的脚位置来判断他是否正在走过传送门吗？原始位置给出的是玩家精灵碰撞框的左上角。我们需要使用相同的 HeroFeet() 函数，该函数返回一个调整后的 Point，包含玩家脚部的坐标，仿佛精灵真的在铺砖的地面上行走。

```
private Point HeroFeet()
{
    return new Point((int)hero.X + 32, (int)hero.Y + 32 + 16);
}
```

在判断玩家是否足够接近 NPC 以便与其交谈之后，下一步是在游戏中触发新的对话模式。我们希望在对话期间游戏的其余部分暂停，以免发生玩家无法在游戏中响应的事情（例如受到攻击）。这种暂停模式可以通过一个标志来处理，该标志会导致游戏的某些部分停止更新，但我们

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_284_0.png)

图 11.4
如果 NPC 在范围内，则玩家可以开始对话。

本章的第一个示例“对话演示 1”展示了如何计算英雄与 NPC 之间的距离，显示距离，并在 NPC 周围绘制一个“交谈半径”圆圈，以便你可以看到角色何时在范围内。在范围内按下空格键时，会触发一个“talking”标志。图 11.4 显示了该示例。（加载商人和玩家角色的代码将在本章后面的第二个示例中展示。）

无需深入研究完整的源代码清单，以下是第一个演示中的关键代码（本章共有三个演示）。如果玩家在范围内，则圆圈会被绘制成蓝色，以显示玩家在范围内。一条连接两个角色的直线直观地显示了从计算距离的精确位置来看距离是多少。

```
private void doVendor()
{
    float relativeX=0, relativeY=0;
    int talkRadius = 70;
    Pen color;

    //draw the vendor sprite
    if (vendor.X > level.ScrollPos.X &&
        vendor.X < level.ScrollPos.X + 23 * 32 &&
        vendor.Y > level.ScrollPos.Y &&
        vendor.Y < level.ScrollPos.Y + 17 * 32)
    {
        relativeX = Math.Abs(level.ScrollPos.X - vendor.X);
        relativeY = Math.Abs(level.ScrollPos.Y - vendor.Y);
        vendor.GetSprite.Draw((int)relativeX, (int)relativeY);
    }

    //get center of hero sprite
    PointF heroCenter = HeroFeet();
    heroCenter.X += 16;
    heroCenter.Y += 16;
    game.Device.DrawRectangle(Pens.Red, heroCenter.X - 2,
        heroCenter.Y - 2, 4, 4);

    //get center of NPC
    PointF vendorCenter = new Point((int)relativeX, (int)relativeY);
    vendorCenter.X += vendor.GetSprite.Width / 2;
    vendorCenter.Y += vendor.GetSprite.Height / 2;
    game.Device.DrawRectangle(Pens.Red, vendorCenter.X - 2,
        vendorCenter.Y - 2, 4, 4);

    double dist = Distance(heroCenter, vendorCenter);
    //draw line connecting player to vendor
    if (dist < talkRadius)
    {
        color = new Pen(Brushes.Blue, 2.0f);
    }
    else
    {
        color = new Pen(Brushes.Red, 2.0f);
    }
    game.Device.DrawLine(color, heroCenter, vendorCenter);

    //print distance
    game.Print((int)relativeX, (int)relativeY,
        "D = " + dist.ToString("N0"), Brushes.White);

    //draw circle around vendor to show talk radius
    float spriteSize = vendor.GetSprite.Width / 2;
    float centerX = relativeX + spriteSize;
    float centerY = relativeY + spriteSize;
    RectangleF circleRect = new RectangleF(centerX - talkRadius,
        centerY - talkRadius, talkRadius * 2, talkRadius * 2);
    game.Device.DrawEllipse(color, circleRect);

    //is player trying to talk to this vendor?
    if (dist < talkRadius)
    {
        if (talkFlag) talking = true;
    }
    else talking = false;
}
```

**提示**

对话演示的完整源代码将在本章后面给出。在探索对话系统的工作原理的同时，我们暂时跳过代码部分。

## 对话选项

如果我们的游戏有一个神秘情节，要求玩家采访几十个甚至上百个 NPC 来找出“谁是凶手”，那么我们绝对需要另一个游戏编辑器来处理与这些 NPC 的所有复杂交互，包括带有分支对话树和变量的系统，以便 NPC 能够记住过去的对话——或者至少看起来能记住。我们不希望我们的地下城爬行者游戏具有这种程度的复杂性。基本上，在游戏的每个主要区域，我们希望有几个 NPC 来帮助玩家：购买掉落物品、出售更好的装备、治疗玩家等等。这些交互相当简单。由于物品系统和物品编辑器要再过几章才会推出，我们无法为玩家提供实际可用的装备，也不能让玩家将掉落物品卖给城镇商人（暂时如此）。但我们可以先搭建好框架，使这些功能成为可能。换句话说，我们需要一个带有玩家可选选项的通用对话系统。





游戏的图形用户界面（GUI）是一个复杂的主题。GUI程序员在游戏行业需求量很大，工具程序员也是如此！所以你在这里同时学习了这两种高需求技能！

继续思考我们对话系统的设计考量，我现在做一个假设：我们不会有任何复杂的图形控件，比如滚动列表、下拉列表，甚至滚动条之类的东西。我们GUI的复杂程度将止步于按钮，而且数量有限。然而，通过使用状态变量，我们可以为对话系统创建多个层级。比如说，首先，一个商人有两个对话选项：

- 购买
- 出售

如果你选择“购买”选项，那么会设置一个变量，以便接下来显示待售物品列表。然后我们只需用不同的选项集（待售物品的有限列表）循环使用相同的对话。

- 匕首
- 短剑
- 蛮族锤
- 皮甲
- 锁子甲
- 板甲
- 更多 ...

这个系统有一些局限性，但通过创造性地使用状态变量，你可以让最后一个按钮成为“更多”按钮，从而弹出第二页，以此类推，提供无限数量的物品。你可能需要考虑的一个设计问题是：在对话系统中放弃任何形式的“返回”按钮。我知道让玩家返回上一级或上一页似乎很合理，但这往往会使事情变得复杂。直接结束对话，然后与角色重新开始对话就足够了，我见过许多游戏采用这种方法。

## 创建对话系统

既然我们现在能判断玩家是否足够靠近NPC以便与其交谈，下一步就是弹出对话窗口，让用户与NPC互动。首先，我们将把新的对话辅助函数和属性合并到类中，以便更有效地使用它们。

### 建立眼神接触

我们仍然可以使用距离函数来判断玩家何时靠近NPC，但Distance()显然非常可复用，必须移到Game类中。我会更进一步，添加一个重载。随时欢迎添加你觉得有用的其他核心Game函数或属性的变体。这个新版本使用作为参数传递的两个点的单独坐标值。这个新的Distance函数连同之前的版本，已从对话演示2项目开始添加到Game类中。

```
public double Distance(float x1, float x2, float y1, float y2)
{
    PointF first = new PointF(x1, x2);
    PointF second = new PointF(x2, y2);
    return Distance(first, second);
}
```

HeroFeet()函数仍然可用，但使用起来有点麻烦。虽然简单，但可复用性不高。我希望这个代码的更通用版本能直接内置到Character类中。我们需要对游戏中使用的瓦片大小做一些更多假设，但目前我们确定是32x32，所以现在不必担心这个。HeroFeet()函数已变成Character.FootPos属性。这个属性现在也是Character类的一部分（从对话演示2项目开始）。

```
public PointF FootPos
{
    get { return new Point((int)this.X + 32, (int)this.Y + 32 + 16); }
}
```

另一个非常有助于简化我们代码的有用属性是Character类的CenterPos属性。角色的中心是其X,Y位置加上宽度和高度，各除以二。

```
public PointF CenterPos
{
    get
    {
        PointF pos = this.Position;
        pos.X += this.GetSprite.Width / 2;
        pos.Y += this.GetSprite.Height / 2;
        return pos;
    }
}
```

接下来，我们将把距离计算直接集成到Character类中，同时考虑角色的脚位置和中心位置。有些参数是按引用传递的对象，并非因为要对它们进行修改，而是为了避免每次调用函数时都复制对象（引用只是指向内存中对象的指针）。

```
public double FootDistance(ref Character other)
{
    return p_game.Distance(this.FootPos, other.FootPos);
}
```

```
public double FootDistance(PointF pos)
{
    return p_game.Distance(this.FootPos, pos);
}
```

```
public double CenterDistance(ref Character other)
{
    return p_game.Distance(CenterPos, other.CenterPos);
}
```

```
public double CenterDistance(PointF pos)
{
    return p_game.Distance(this.CenterPos, pos);
}
```

这次我将使用CenterPos属性，而不是FootPos，以稍微简化示例代码，并表明当你只想知道玩家是否足够靠近NPC以便与其交谈时，这两种技术效果同样好。

当玩家角色处于NPC的范围内且对话半径圆变为蓝色时，按空格键开始对话。

### 对话GUI

我们希望这个对话系统是什么样子？它需要简单，并且定位方式不能遮挡屏幕的大部分区域，但同时，每次在某个位置绘制对话界面窗口也会很有帮助。是否可以根据玩家角色的位置，将窗口绘制在游戏窗口的四个角落之一？如果对话窗口覆盖在玩家上方，那就不幸了！这会影响用户的沉浸感。玩家在与NPC交谈时想看到自己的角色，而不是以某种非实体的方式互动。让我们先确定玩家的位置，然后在对角绘制一个框——即离玩家最远的那个角落。

Dialogue类将可复用，并承担与NPC交谈之外的许多角色。这将是我们与玩家沟通的事实上的标准方式，无论是只需点击确定按钮的简单消息，还是带有多个选项的更复杂消息。Dialogue类将是自包含的，除了用于绘制的Game.Device之外，对其他类的要求很少。我们将需要使用比Game类中默认字体更小的字体。虽然我们有Game.SetFont()来更改该字体，但在显示对话文本后反复更改字体会非常麻烦，因此对话系统将使用自己的字体。对话窗口将使用属性进行设置，然后使用Draw()函数进行绘制，该函数会暂停游戏，直到玩家选择其中一个选项。图11.5显示了一个位于左下角、大小为屏幕四分之一（400x300）的对话窗口。

### 定位对话窗口

依我之见，这个窗口大小有点太大了，即使我们使用Alpha通道赋予它一定的透明度。虽然我乐于开发可调整大小的对话窗口，但我不愿意在可变大小的窗口上绘制按钮控件所带来的复杂性——不，我们需要保持简单，并根据每款游戏的需要进行增强。让我们尝试一个稍小的窗口，配合那个

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_291_0.png)

图11.5
一个可能的对话窗口位置。

Alpha通道，如图11.6所示。这个屏幕模型图在四个角落显示了稍小的对话窗口（360x280）。边框和阴影肯定会改善其外观，但它看起来已经很实用了。

### 提示

> 要创建具有所需透明度级别的自定义对话窗口，请使用像GIMP或Paint.Net这样的图形编辑器，创建所需分辨率的窗口，然后使用不透明度滑块或图层、蒙版菜单选项来更改图像的Alpha级别。60%的Alpha级别看起来相当不错。不过，我们也可以在运行时绘制一个具有所需Alpha级别的填充矩形，那可能是最佳解决方案（虽然稍微慢一些）。

要根据玩家位置自动将对话移动到四个角落之一，我们将使用枚举：



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_292_0.png)

图 11.6
将对话窗口定位于四个角落中的任意一个。

```
public enum Positions
{
    UpperLeft,
    LowerLeft,
    UpperRight,
    LowerRight
}
```

现在，基于玩家当前的位置，对话窗口将自动重新定位到离玩家最远的四个角落中的一个。

```
switch (p_corner)
{
    case Positions.UpperLeft:
        p_position = new PointF(10, 10);
        break;
    case Positions.LowerLeft:
        p_position = new PointF(10, 600 - p_size.Y - 10);
        break;
    case Positions.UpperRight:
        p_position = new PointF(800 - p_size.X - 10, 10);
        break;
    case Positions.LowerRight:
        p_position = new PointF(800 - p_size.X - 10,
            600 - p_size.Y - 10);
        break;
}
```

在我们的主游戏代码中，对话窗口的自动定位已得到处理。如果你愿意，这也可以轻松移到 Dialogue 类本身内部。

```
if (hero.CenterPos.X < 400)
{
    if (hero.CenterPos.Y < 300)
        dialogue.setCorner(Dialogue.Positions.LowerRight);
    else
        dialogue.setCorner(Dialogue.Positions.UpperRight);
}
else
{
    if (hero.CenterPos.Y < 300)
        dialogue.setCorner(Dialogue.Positions.LowerLeft);
    else
        dialogue.setCorner(Dialogue.Positions.UpperLeft);
}
```

绘制窗口是通过调用 Graphics.FillRectangle() 完成的。这里的诀窍是创建一个包含我们所需透明度百分比的 alpha 通道的颜色。由于颜色值在 0 到 255 之间，计算 alpha 级别的一个简单方法就是将 255 乘以所需的百分比，如下所示：

```
Pen pen = new Pen(Color.FromArgb((int)(255 * 0.6), 255, 255, 255));
p_game.Device.FillRectangle(pen.Brush, p_position.X,
    p_position.Y, p_size.X, p_size.Y);
```

颜色操作代码有点棘手，因为 FillRectangle() 不接受普通的 Color 参数，它必须是一个 Brush。由于 Pen 可以转换为 Brush，我们可以使用带有所需颜色分量的 Pen 来得到一个具有 60% alpha 的白色矩形。结果如图 11.7 所示。请参阅示例 Dialogue demo 2 以查看下一步。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_294_0.png)

图 11.7 对话窗口会根据玩家位置自动移动。

## 提示

如果对话窗口对你的需求来说太小，你可以做一个更高的窗口，并让它保持原位，或者允许它从左到右自动移动，而不是在四个角落之间跳转。例如，这种类型的窗口可以用于玩家的物品栏系统。至于对话系统，我考虑保持它较小，并使用较小的字体。

## 绘制对话窗口

我认为到此为止我们构建对话窗口所需的一切都已具备。窗口上的所有项目都将相对于窗口的位置进行定位，这样即使窗口移动，所有内容也能绘制在正确的位置。至于界面，将有一个标题、消息文本和十个按钮，如图 11.8 的设计模型所示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_295_0.png)

图 11.8 对话用户界面的模型。

## 绘制标题

让我们从标题开始。它应该显示你正在交谈的角色的名称。Title 属性 p_title 将在 Draw() 函数中显示。为了在对话窗口上居中标题，我们使用一个名为 Graphics.MeasureString() 的函数，它根据指定的字符串和字体返回文本的宽度和高度。利用这些信息，我们可以获取文本的宽度并将其在窗口上居中。

```
SizeF size = p_game.Device.MeasureString(p_title, p_fontTitle);
int tx = (int)p_position.X + p_size.Width / 2 - size.Width / 2;
int ty = (int)p_position.Y + 6;
p_game.Device.DrawString(p_title, p_fontTitle, Brushes.Gold, tx, ty);
```

## 绘制带自动换行的消息

接下来是消息文本。这是 NPC 想要向玩家传达的信息，无论是用于任务、介绍还是其他目的。鉴于使用 Arial-12 字体，我们这里有足够的空间来容纳冗长的消息。如果你想更改标题或消息的字体，可以通过属性来完成。我们再次使用 Graphics.MeasureString()，但这次它用于在由 SizeF 属性 layoutArea 指定的有限区域内定位多行文本。使用提供的尺寸，MeasureString() 提供了使用指定字体呈现消息所需的最小宽度和高度。这是一个非常酷的函数！

```
SizeF layoutArea = new SizeF(p_size.Width, 80);
int lines = 4;
int length = p_message.Length;
size = p_game.Device.MeasureString(p_message, p_fontMessage, layoutArea,
    null, out lines);
RectangleF LayoutRect = new RectangleF(p_position.X + 4, p_position.Y + 34,
    size.Width, size.Height);
p_game.Device.DrawString(p_message, p_fontMessage, Brushes.White,
    LayoutRect);
```

## 绘制按钮

现在我们来谈谈按钮，这是用户界面中最困难的方面。然而，通过做一些假设，我们可以将问题控制在可控范围内。首先，让我声明，你可能对对话按钮做的事情有巨大的差异。通过采用枚举值形式的正确选项和一些创造性代码，这可能成为一个比计划中更通用的对话系统。但是，我现在不想过度投入——保持功能性和简单性，并知道如果以后需要，它可以处理更多内容。

需要一个辅助结构来管理和绘制按钮。我们不需要关心每个按钮的位置，因为它们只是根据对话的属性按顺序枚举和绘制。（不过，用户界面的未来增强可能需要按钮的位置属性。）事实上，Dialogue.Button 结构根本不像一个按钮！结构中没有位置或尺寸信息，只有文本属性。这是怎么回事？！

该结构是为未来需求（如上述功能）而设置的。我们不需要比文本属性更多的东西，但将其放入结构中可以让以后的更改容易得多。

这是我们第一次在游戏代码中实际使用鼠标！考虑到我们已经投入了 11 个章节，这确实是一个相当大的说法，但到目前为止我们还不需要鼠标。主窗体被 Game 类创建并附加到窗体上的 PictureBox 覆盖，因此我们必须修改 Game 类中的 PictureBox 控件来支持鼠标输入，这有点奇怪。

```
private Point p_mousePos;
private MouseButtons p_mouseBtn;
```

需要一个新的事件处理程序来支持鼠标输入。这个新函数添加到 Game 类中，处理 MouseMove 和 MouseDown 事件，这两个事件都需要用于获取鼠标移动和按钮单击。鼠标事件处理程序在 Game 构造函数中通过以下两行创建：

```
p_pb.MouseMove += new MouseEventHandler(p_pb_MouseInput);
p_pb.MouseDown += new MouseEventHandler(p_pb_MouseInput);
```

以下是 Game 类中的新鼠标事件处理程序：

```
void p_pb_MouseInput(object sender, MouseEventArgs e)
{
    p_mousePos.X = e.X;
    p_mousePos.Y = e.Y;
    p_mouseBtn = e.Button;
}
```

为了支持新的鼠标处理程序，Game 类中有以下两个新属性。

```
public Point MousePos
{
    get { return p_mousePos; }
    set { p_mousePos = value; }
}

public MouseButtons MouseButton
{
    get { return p_mouseBtn; }
    set { p_mouseBtn = value; }
}
```

需要三个私有变量来处理对话窗口上的按钮。

```
private Button[] p_buttons;
private int p_numButtons;
private int p_selection;
```

以下代码将使按钮在鼠标悬停在每个按钮上时“活”过来，并导致 Dialogue 类报告点击了哪个按钮。





```csharp
public int NumButtons
{
    get { return p_numButtons; }
    set { p_numButtons = value; }
}
```

```csharp
public void setButtonText(int index, string value)
{
    p_buttons[index].Text = value;
}
```

```csharp
public string getButtonText(int index)
{
    return p_buttons[index].Text;
}
```

```csharp
public Rectangle getButtonRect(int index)
{
    int i = index - 1;
    Rectangle rect = new Rectangle((int)p_position.X,
        (int)p_position.Y, 0, 0);
    rect.Width = p_size.Width / 2 - 4;
    rect.Height = (int)(p_size.Height * 0.4 / 5);
    rect.Y = (int)(p_size.Height * 0.6 - 4);
    switch (index)
    {
        case 1:
        case 3:
        case 5:
        case 7:
        case 9:
            rect.X += 4;
            rect.Y += (int)(Math.Floor((double)i / 2) *
                rect.Height);
            break;
        case 2:
        case 4:
        case 6:
        case 8:
        case 10:
            rect.X += 4 * rect.Width;
            rect.Y += (int)(Math.Floor((double)i / 2) *
            rect.Height);
            break;
    }
    return rect;
}
```

```csharp
public int Selection
{
    get { return p_selection; }
    set { p_selection = value; }
}
```

我们再次来到 Draw() 函数。此前，我们已经添加了将标题和消息绘制到对话窗口上的代码。现在我们需要编写绘制按钮并检测鼠标移动和选择的代码。这段代码主要围绕 getButtonRect() 函数展开，该函数返回一个表示虚拟按钮位置和尺寸的 Rectangle。随后，它既用于绘制按钮，也用于查找其区域内的鼠标活动。

```csharp
//draw the buttons
for (int n = 1; n < p_numButtons; n++)
{
    Rectangle rect = getButtonRect(n);

    //draw button background
    Color color;
    if (rect.Contains(p_mousePos))
    {
        //clicked on this button?
        if (p_mouseBtn == MouseButtons.Left)
            p_selection = n;
        else
            p_selection = 0;

        color = Color.FromArgb(200, 80, 100, 120);
        p_game.Device.FillRectangle(new Pen(color).Brush, rect);
    }

    //draw button border
    p_game.Device.DrawRectangle(Pens.Gray, rect);

    //print button label
    size = p_game.Device.MeasureString(p_buttons[n].Text,
        p_fontButton);
    tx = (int)(rect.X + rect.Width / 2 - size.Width / 2);
    ty = rect.Y + 2;
    p_game.Device.DrawString(p_buttons[n].Text, p_fontButton,
        Brushes.White, tx, ty);
}
```

## 最终示例

在结束本章之前，我承诺会讲解一个完整示例的源代码，现在我们就来做这件事。本章附带三个 Dialogue 演示项目，你可以逐步打开和研究，从计算角色之间距离的初始代码，到对话窗口的打开和定位，再到完整的用户界面。图 11.9 显示了对话窗口的最终 GUI，所有按钮都填充了可购买的示例物品，而图 11.10 显示了游戏在对话窗口关闭后如何响应选择。为了节省空间，using 语句和命名空间将被省略，因为它们现在已多余。

```csharp
public partial class Form1 : Form
{
    public struct keyStates
    {
        public bool up, down, left, right;
    }

    Game game;
    Level level;
    keyStates keyState;
    bool gameover = false;
    Character hero;
    Character vendor;
    bool talkFlag = false;
    bool talking = false;
    int drawLast = 0;
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_301_0.png)

图 11.9
最终的 Dialogue 演示程序响应用户选择。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_301_1.png)

图 11.10
显示对话中选定的物品。

```csharp
Dialogue dialogue;
string purchase = "";

public Form1()
{
    InitializeComponent();
}

private void Form1_Load(object sender, EventArgs e)
{
    this.Text = "NPC Dialogue Demo 3";

    //create game object
    Form form = (Form)this;
    game = new Game(ref form, 800, 600);

    //create tilemap
    level = new Level(ref game, 25, 19, 32);
    level.loadTilemap("sample.level");
    level.loadPalette("palette.bmp", 5);

    //load hero
    hero = new Character(ref game);
    hero.Load("paladin.char");
    hero.Position = new Point(400 - 48, 300 - 48);

    //load vendor
    vendor = new Character(ref game);
    vendor.Load("vendor.char");
    vendor.Position = new Point(600, 300);

    //create dialogue
    dialogue = new Dialogue(ref game);

    while (!gameover)
    {
        doUpdate();
    }
    Application.Exit();
}
```

```csharp
private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Up:
        case Keys.W : keyState.up = true; break;
        case Keys.Down:
        case Keys.S : keyState.down = true; break;
        case Keys.Left:
        case Keys.A : keyState.left = true; break;
        case Keys.Right:
        case Keys.D : keyState.right = true; break;
        case Keys.Space : talkFlag = true; break;
    }
}
```

```csharp
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Escape : gameover = true; break;
        case Keys.Up:
        case Keys.W : keyState.up = false; break;
        case Keys.Down:
        case Keys.S : keyState.down = false; break;
        case Keys.Left:
        case Keys.A : keyState.left = false; break;
        case Keys.Right:
        case Keys.D : keyState.right = false; break;
        case Keys.Space : talkFlag = false; break;
    }
}
```

```csharp
private void doUpdate()
{
    int frameRate = game.FrameRate();
    int ticks = Environment.TickCount;
    if (ticks > drawLast + 16)
    {
        drawLast = ticks;
    }
}
```

```csharp
doScrolling();
doHero();
doVendor();
doDialogue();
if (purchase == "**")
{
    game.Print((int)hero.Position.X, (int)hero.Position.Y,
    purchase, Brushes.White);
}
game.Update();
Application.DoEvents();
}
else Thread.Sleep(1);
}
```

```csharp
private void doScrolling()
{
//move the tilemap scroll position
int steps = 4;
PointF pos = level.ScrollPos;

//up key movement
if (keyState.up)
{
    if (hero.Y > 300 - 48) hero.Y -= steps;
    else
    {
    pos.Y -= steps;
    if (pos.Y <= 0) hero.Y -= steps;
    }
}

//down key movement
else if (keyState.down)
{
    if (hero.Y < 300 - 48) hero.Y += steps;
    else
    {
    pos.Y += steps;
    if (pos.Y >= (127 - 19) * 32) hero.Y += steps;
    }
}
```

```csharp
}

//left key movement
if (keyState.left)
{
    if (hero.X > 400 - 48) hero.X -= steps;
    else
    {
        pos.X -= steps;
        if (pos.X <= 0) hero.X -= steps;
    }
}

//right key movement
else if (keyState.right)
{
    if (hero.X < 400 - 48) hero.X += steps;
    else
    {
        pos.X += steps;
        if (pos.X >= (127 - 25) * 32) hero.X += steps;
    }
}
```

```csharp
//update scroller position
level.ScrollPos = pos;
level.Update();

//draw the tilemap
level.Draw(0, 0, 800, 600);
}

private void doHero()
{
    //limit player sprite to the screen boundary
    if (hero.X < 32) hero.X = -32;
    else if (hero.X > 800 - 65) hero.X = 800 - 65;

    if (hero.Y < -48) hero.Y = -48;
```

```csharp
else if (hero.Y > 600 - 81) hero.Y = 600 - 81;
//orient the player in the right direction
if (keyState.up && keyState.right) hero.Direction = 1;
else if (keyState.right && keyState.down) hero.Direction = 3;
else if (keyState.down && keyState.left) hero.Direction = 5;
else if (keyState.left && keyState.up) hero.Direction = 7;
else if (keyState.up) hero.Direction = 0;
else if (keyState.right) hero.Direction = 2;
else if (keyState.down) hero.Direction = 4;
else if (keyState.left) hero.Direction = 6;
else hero.Direction = -1;
//draw the hero
hero.Draw();
}
```

```csharp
private void doVendor()
{
float relativeX=0, relativeY=0;
int talkRadius = 70;
Pen talkColor;
```

```csharp
//draw the vendor sprite
if (vendor.X > level.ScrollPos.X &&
vendor.X < level.ScrollPos.X + 23 * 32 &&
vendor.Y > level.ScrollPos.Y &&
vendor.Y < level.ScrollPos.Y + 17 * 32)
{
relativeX = Math.Abs(level.ScrollPos.X - vendor.X);
relativeY = Math.Abs(level.ScrollPos.Y - vendor.Y);
vendor.GetSprite.Draw((int)relativeX, (int)relativeY);
}
```

```csharp
//get center of hero sprite
PointF heroCenter = hero.FootPos;
heroCenter.X += 16;
heroCenter.Y += 16;
game.Device.DrawRectangle(Pens.Red, heroCenter.X - 2,
heroCenter.Y - 2, 4, 4);
```





```csharp
//get center of NPC
PointF vendorCenter = new Point((int)relativeX, (int)relativeY);
vendorCenter.X += vendor.GetSprite.Width / 2;
vendorCenter.Y += vendor.GetSprite.Height / 2;
game.Device.DrawRectangle(Pens.Red, vendorCenter.X - 2,
    vendorCenter.Y - 2, 4, 4);

double dist = game.Distance(heroCenter, vendorCenter);

//get distance to the NPC and draw a line
if (dist < talkRadius)
{
    color = new Pen(Brushes.Blue, 2.0f);
}
else
{
    color = new Pen(Brushes.Red, 2.0f);
}
game.Device.DrawLine(color, heroCenter, vendorCenter);

//print distance
game.Print((int)relativeX, (int)relativeY,
    "D = " + dist.ToString("N0"), Brushes.White);

//draw circle around vendor to show talk radius
float spriteSize = vendor.GetSprite.Width / 2;
float centerx = relativeX + spriteSize;
float centery = relativeY + spriteSize;
RectangleF circleRect = new RectangleF(centerx - talkRadius,
    centery - talkRadius, talkRadius * 2, talkRadius * 2);
game.Device.DrawEllipse(color, circleRect);

//is playing trying to talk to this vendor?
if (dist < talkRadius)
{
    if (talkFlag) talking = true;
}
else talking = false;

private void doDialogue()
{
    if (talking) return;
}
```

```csharp
//prepare the dialogue
dialogue.Title = "Bartholomu The Cheapskate";
dialogue.Message = "Greetings visitor. Oh my goodness, you look " +
    "like you've seen a bit of action. I ain't got much, y'know, " +
    "but ye'll be gettin' a fair price. Better'n you'll ever get " +
    "over at Nathan's, I tell ye that much!";
dialogue.setButtonText(1, "2s Rusty Dagger (1-4 dmg)");
dialogue.setButtonText(2, "3s Wool Clothes (1 AC)");
dialogue.setButtonText(3, "10s Short Sword (2-8 dmg)");
dialogue.setButtonText(4, "15s Leather Armor (4 AC)");
dialogue.setButtonText(5, "25s Long Sword (6-12 dmg)");
dialogue.setButtonText(6, "50s Chain Armor (10 AC)");
dialogue.setButtonText(7, "30s Long Bow (4-10 dmg)");
dialogue.setButtonText(8, "90s Plate Armor (18 AC)");
dialogue.setButtonText(9, "80s Doom Ring (+2 STR)");
dialogue.setButtonText(10, "45s Bone Necklace (+2 STA)");
```

```csharp
//reposition dialogue window
if (hero.CenterPos.X < 400)
{
    if (hero.CenterPos.Y < 300)
        dialogue.setCorner(Dialogue.Positions.LowerRight);
    else
        dialogue.setCorner(Dialogue.Positions.UpperRight);
}
else {
    if (hero.CenterPos.Y < 300)
        dialogue.setCorner(Dialogue.Positions.LowerLeft);
    else
        dialogue.setCorner(Dialogue.Positions.UpperLeft);
}
```

```csharp
//draw dialogue and look for selection
dialogue.updateMouse(game.MousePos, game.MouseButton);
dialogue.Draw();
if (dialogue.Selection > 0)
{
    talking = false;
    purchase = "You bought " + dialogue.getButtonText(
        dialogue.Selection);
    dialogue.Selection = 0;
}
else purchase = "";
}
}
```

## 升级！

本章内容涉及较多，涵盖了一些艰难的新知识，但绝对必要，最终我们获得了一个功能强大的新用户界面类，可用于地下城爬行者游戏的许多不同部分。言归正传，在下一章，我们将学习战斗、获得经验和升级！在最终章的最终游戏之前，我们还有几个小问题需要修复，例如当我们靠近关卡边缘时角色精灵会跳动一下，但多写一点代码就能解决。

此页故意留空

# 第 12 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_311_0.png)

## 战斗怪物、获得经验和升级

本章探讨了至关重要的战斗主题，以及获得经验如何影响玩家角色。第 11 章为我们提供了一些现在也会派上用场的工具，例如用于判断玩家是否靠近敌人的代码。当然，这仅适用于近战，不适用于远程攻击，远程攻击需要额外的努力。最简单的近战形式是当玩家靠近敌人并按下攻击按钮时发生，类似于对话的触发方式。战斗的一个额外要求是，我们必须确保玩家面向敌人，才能造成任何伤害。在本章中，我们将探讨这些技术以及随机攻击骰子掷骰，以制作出即使是 RPG 纯粹主义者也会欣赏的逼真战斗。

本章将涵盖以下内容：

- 战斗准备
- 角色动画模板
- 创建战斗系统
- 攻击和伤害掷骰
- 面对敌人
- 基于状态的战斗
- 造成永久伤害

### 战斗准备

在普通游戏中，敌对 NPC 会守卫地点或在环境中游荡，通常遵循一系列路点，或者在两点之间来回走动。在我们的前几个战斗示例中，敌对 NPC 将随机放置在关卡中，并且不会移动。我们稍后会给它们添加移动行为，但目前我只想向你展示如何与敌人交战以便攻击它们。处理游戏中的战斗有几种方法。在实时游戏中，动作从不暂停：当玩家与一个敌人交战时，附近可能有其他敌人冲入战斗。一种变体是半实时游戏，玩家可以在游戏中自由移动，但每一轮战斗都会导致游戏暂停，直到战斗解决。

第二种战斗类型是回合制。虽然我们的游戏允许玩家在实时中自由探索世界，但我决定使用带有回合的回合制系统来解决战斗。这一选择是在对完全实时战斗系统进行大量游戏测试后做出的，该系统似乎进行得太快了。玩家和敌对 NPC 互相挥舞武器，基本上以允许的最快速度攻击，双方的 HP 缓慢下降，直到一方倒下或撤退。这种战斗形式非常适合《暗黑破坏神》和《博德之门》这样的游戏，也适合我们即将推出的地下城爬行者游戏。我们的游戏战斗系统可以通过代码中的几个简单标志，设置为实时或带回合的回合制。

### 开始攻击

绘制怪物的代码与前几章中用于绘制在滚动关卡中具有全局位置的对象的代码相同。在绘制对象之前，我们必须先获取其相对于滚动位置的相对位置，然后在相对位置绘制它。

```csharp
// is monster in view?
if (monsters[n].X > level.ScrollPos.X &&
    monsters[n].X < level.ScrollPos.X + 23 * 32 &&
    monsters[n].Y > level.ScrollPos.Y &&
    monsters[n].Y < level.ScrollPos.Y + 17 * 32)
```

如果对象在当前滚动位置的视口内，那么我们可以计算其在屏幕上的相对位置并将其绘制出来。

```csharp
relativePos = new PointF(
    Math.Abs(level.ScrollPos.X - monsters[n].X),
    Math.Abs(level.ScrollPos.Y - monsters[n].Y));
monsterCenter = relativePos;
monsterCenter.X += monsters[n].GetSprite.Width / 2;
monsterCenter.Y += monsters[n].GetSprite.Height / 2;
```

距离是从 NPC 精灵的中心计算到 PC 精灵的中心。

```csharp
dist = hero.CenterDistance(monsterCenter);
if (dist < ATTACK_RADIUS)
```

如我们所见，这段代码大部分之前已经开发过。我们最初在第 8 章“将对象添加到地下城”中学习如何计算相对位置，然后在第 11 章中学习如何计算到 NPC 的距离。当 PC 在 NPC 范围内时，其半径圆会从红色变为蓝色，然后空格键将触发攻击。在这个第一个演示中，除了打印攻击标志状态之外，什么也不会发生。随着本章的推进，我们将完善这段初始代码。

### 战斗演示 1

第一个战斗演示项目展示了如何计算每个 NPC 周围的攻击半径，以及确定玩家是否在攻击范围内的逻辑。此时，NPC 不会移动或对玩家做出反应，战斗尚未正常工作。我们将在构建战斗系统的过程中在此示例基础上进行扩展。参见图 12.1。在下面的截断源代码清单中，与半径和战斗相关的部分以粗体突出显示。有关本章中每个示例的完整源代码清单，请参见章节资源或本章末尾的最终示例。

```csharp
private void doMonsters()
{
    PointF relativePos;
    Pen color;
    PointF heroCenter;
    PointF monsterCenter;
    double dist=0;
    float spriteSize;
    Point center;
```



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_314_0.png)

图 12.1 每个敌对NPC周围有一个显示其战斗半径的圆。

```
RectangleF circleRect;

//get center of hero sprite
heroCenter = hero.CenterPos;
game.Device.DrawRectangle(Pens.Red, heroCenter.X - 2,
    heroCenter.Y - 2, 4, 4);

monstersInRange = 0;
for (int n = 1; n < NUM_MONSTERS; n++)
{
    //is monster in view?
    if (monsters[n].X > level.ScrollPos.X &&
        monsters[n].X < level.ScrollPos.X + 23 * 32 &&
        monsters[n].Y > level.ScrollPos.Y &&
        monsters[n].Y < level.ScrollPos.Y + 17 * 32)
    {
        monstersInRange += 1;
        relativePos = new PointF(
            Math.Abs(level.ScrollPos.X - monsters[n].X),
            Math.Abs(level.ScrollPos.Y - monsters[n].Y));

        //draw the monster sprite
        monsters[n].GetSprite().Draw((int)relativePos.X,
            (int)relativePos.Y);

        //get center of NPC
        monsterCenter = relativePos;
        monsterCenter.X += monsters[n].GetSprite.Width / 2;
        monsterCenter.Y += monsters[n].GetSprite.Height / 2;
        game.Device.DrawRectangle(Pens.Red, monsterCenter.X - 2,
            monsterCenter.Y - 2, 4, 4);

        //get distance to the NPC
        dist = hero.CenterDistance(monsterCenter);

        //draw line to NPCs in view
        if (dist < ATTACK_RADIUS)
            color = new Pen(Brushes.Blue, 2.0f);
        else
            color = new Pen(Brushes.Red, 2.0f);
        game.Device.DrawLine(color, heroCenter, monsterCenter);

        //print distance
        game.Print((int)relativePos.X, (int)relativePos.Y,
            "D = " + dist.ToString("N0"), Brushes.White);

        //draw circle around monster to show attack radius
        spriteSize = monsters[n].GetSprite.Width / 2;
        center = new Point((int)(relativePos.X + spriteSize),
            (int)(relativePos.Y + spriteSize));
        circleRect = new RectangleF(
            center.X - ATTACK_RADIUS, center.Y - ATTACK_RADIUS,
            ATTACK_RADIUS * 2, ATTACK_RADIUS * 2);
        game.Device.DrawEllipse(color, circleRect);
    }
}

//is player trying to attack to this monster?
if (dist < ATTACK_RADIUS)
{
    if (attackFlag) attacking = true;
} else attacking = false;
}
```

## 角色模板

我们已来到必须补充更多美术资源才能在《地下城爬行者》游戏中取得进展的阶段，因此在本节中，我们将查看游戏中计划的大部分角色美术，包括玩家角色和NPC的精灵图。真实角色将在最终章中基于这些模板创建，届时游戏将完全实现。因此，你应将这些角色描述和动画美术视为实际角色类的模板，而非角色本身。让我们暂时从战斗系统的开发中抽身，来看看这些美术资源。在本章继续深入战斗系统时，请开始思考你打算在游戏中使用哪些精灵图。

## 动画：玩家角色（PC）

在过去两章中，我们一直使用在第10章“创建角色和怪物”中生成的圣骑士角色文件。该角色拥有良好的动画，是地下城爬行者游戏中PC的代表，但我们还有三组额外的美术资源可用，需要将其引入游戏世界。从技术角度讲，我们不应该预先生成玩家角色。玩RPG的乐趣之一——有人甚至会认为这是游戏中最重要的部分——就在于创建自己的角色。我不想通过角色编辑器为玩家预设角色而剥夺这种乐趣。这个工具本应用于创建NPC，但我们用它来管理PC职业的美术资源。最终游戏项目包含一个角色生成器！让我们为本章创建一些随机的PC职业。你已经见过圣骑士了，因此我们将生成另外三个职业。

我将提供动画集，以便你可以轻松地向游戏中添加新角色，而无需进行太多额外工作。怪物需要攻击动画。我在这里不会专注于玩家角色职业，而是关注可用于创建角色的美术资源——因为我们拥有的美术资源多于仅为四个职业（战士、圣骑士、猎人和牧师）所需的数量。请随意使用这些模板.char文件中指定的动画集，为你自己设计的任何独特职业使用。.char文件的目的（至少对于玩家角色而言）是定义动画属性。

### 提示

> 在最终游戏中，这些角色模板将用于创建真实的游戏角色。本章资源文件中为每个模板都包含了完整的动画和角色编辑器数据文件，可从 www.courseptr.com/downloads 或 www.jharbour.com/forum 下载。

### 英雄（斧）

展示角色持斧的英雄精灵动画（图 12.2）通常是战士的变体，战士也可能持有一把单剑，并且通常与圣骑士不同，因为他没有盾牌。

### 英雄（剑）

这个英雄精灵持有一把单剑，通常是战士职业的变体（与斧精灵一起）（图 12.3）。

### 英雄（斧 & 盾）

我们在第11章已经见过圣骑士角色了，但在玩家开始新游戏并实际创建玩家角色之前，实际角色并不那么重要（图 12.4）。

### 英雄（剑 & 盾）

同时展示剑和盾的英雄精灵动画（图 12.5）也通常与圣骑士职业相关联，但这是一种宽松的诠释，如果你愿意，可以随意更改！

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_318_0.png)

图 12.2 持单斧的英雄精灵。

### 英雄（弓）

带有弓箭动画的英雄精灵（图 12.6）显然与猎人、弓箭手或侦察兵职业相关联，但你可以使用这些动画集为职业起任何名字。

### 英雄（法杖）

持法杖的英雄角色（图 12.7）通常代表穿布甲的法师、巫师或牧师。为了展示这些动画的创建方式，我附上了一张牧师精灵在 Pro Motion 中的截图（Pro Motion 是精灵动画软件——可访问 www.cosmigo.com 获取试用版）。Pro Motion 生成的精灵表显示在其旁边。Pro Motion 将文件保存为 .bmp 文件，因此必须将其转换为带有 Alpha 通道的 .png 文件，我更喜欢使用 GIMP 完成这一步。使用颜色选择（Color Select）工具突出显示背景颜色并将其转换为图层掩码（Layer Mask）非常容易。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_319_0.png)

图 12.3 持单剑的英雄精灵。

### 英雄（空手）

没有武器或盾牌的英雄精灵动画（图 12.8）仍然包含空手动画，带有踢击攻击，在游戏中探索这可能会很有趣。如何设计一个功夫角色？

## 动画：敌对NPC

敌对NPC角色表展示了这些动画集的可能性，但我们鼓励你使用角色编辑器，以这些模板文件为起点（动画已就位）创建你自己设计的角色。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_320_0.png)

图 12.4 持斧和盾的英雄精灵。

### 骷髅（弓）

带弓的骷髅动画集（图 12.9）是不死弓箭手或猎人。

### 骷髅（剑 & 盾）

不死骷髅的剑 & 盾动画集（图 12.10）可用于典型的前战士或圣骑士转化为不死生物，并可由此衍生出任意数量的实际角色。由于不存在其他不死近战角色的变体，此动画集将被重复使用。此处图像展示了精灵动画在 Pro Motion 中的样子，以及保存的精灵表。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_321_0.png)

图 12.5 持剑和盾的英雄精灵。

### 骷髅（空手）

空手不死骷髅精灵（图 12.11）是一个适用于低级敌方角色的通用模板，可能适合玩家角色在早期升级。

### 僵尸（空手）

这个不死僵尸精灵（图 12.12）没有武器，但这在流行文化（尤其是僵尸电影）中对僵尸来说是传统准确的。鉴于它们对灰质（脑组织）的食欲，玩家最好将其远程消灭！





![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_322_0.png)

图 12.6 持弓的英雄精灵。

## 创建战斗系统

近战发生在对手使用手持武器互相战斗时（而徒手格斗则是在不使用武器时发生，如武术）。游戏引擎已经支持近战，但尚未实现。首先，我们必须确定玩家何时靠近敌人，然后让敌人转向玩家，并允许战斗开始。幸运的是，Reiner’s Tilesets (www.reinertilesets.de) 提供的精灵也包括攻击和倒下的动画。我们已经让第一步正常工作。接下来，我们将致力于让精灵面对面并进行攻击。

战斗需要在控制角色的状态引擎中添加另一层逻辑。虽然与角色的高级交互会使游戏更加真实，但我们将把这视为一种老式砍杀游戏，其目标不是遵循某种复杂的故事情节，而是获得经验并探索世界。将使用简单的基于状态的系统，使敌人在近距离时攻击玩家。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_323_0.png)

图 12.7 持法杖的英雄精灵，此处展示了使用 Pro Motion 组装的动画。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_323_1.png)

图 12.8 仅使用怒拳的英雄精灵！

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_324_0.png)

图 12.9 持弓的不死骷髅精灵。

## 自定义规则

有许多角色扮演游戏系统我们可以为自己的游戏效仿，或者我们可以从许多不同的游戏中借用想法，创造出完全独特的游戏玩法和规则。我并不主张为地下城爬行者的规则遵循任何特定的系列，但一些常见规则对经验丰富的RPG玩家来说会很熟悉。

当前项目此时是一个模板游戏，拥有创建RPG所需的大部分功能，但缺少大部分精细细节。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_325_0.png)

图 12.10 持剑盾的不死骷髅精灵。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_325_1.png)

图 12.11 这个不死骷髅精灵没有武器。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_326_0.png)

图 12.12 僵尸是不死的——但它还能是什么呢？

即使是最简单的RPG也需要投入大量细节。我们将创建一个有趣的砍杀游戏，目标是获得经验并升级，随之而来的是新的能力和技能，但不会有宏大的情节或故事——那是你的工作！

第11章开发了玩家与NPC遭遇的能力，这是游戏NPC交互的重要第一步。从这一点开始，你可以与NPC进行对话或战斗，游戏会做出适当响应。还需要对NPC实施更高级别的行为，才能将这个骨架游戏打造成精良游戏，即一套让NPC主动寻找并与玩家交战的行为系统，而不是始终响应玩家。至少，你可以增加NPC反击的能力。

## 生成敌方NPC

非玩家角色（NPC）可以是友好的或敌对的——我们可能将它们称为“友好NPC”或“敌对NPC”——但为了讨论方便，它们仍被归类为“非玩家”。我们将结合已完成的工作，创建随机怪物，它们会以……嗯，敌意的方式对玩家做出反应。

### 提示

> 在最后一章中，你将看到如何使用脚本代码在游戏世界中定位NPC和对象。为了清晰起见，本章将不涉及编辑器数据。

当你与NPC战斗并杀死该角色时，应该有死亡动画。由于精灵数量有限，这些动画并非在所有情况下都可行。你总体上受限于美术资源的可用性，没有美术资源，你就必须在精灵上发挥创意。与为每个NPC处理大量死亡动画相比，我看到有些游戏使用淡出效果，即角色瞬间消失或逐渐消散。你可以在精灵类中使用alpha颜色参数，让角色在死亡后淡出消失，而不是使用死亡动画。重要的是，你要在游戏中回收精灵，这意味着回收NPC。你不希望NPC每次都在同一地点重新生成，因为那样玩家可以看到生成过程（这会严重破坏游戏的真实感）。此外，如果玩家了解地图上某些NPC的重生位置，他或她将能够进行刷怪点露营（指躲在生成点附近，杀死出现的新玩家），并积累大量经验，这也会破坏游戏。

### 技巧

> 本章资源文件中名为NPCs和NPCs的文件夹中包含了几个敌对和友好NPC角色的完备精灵表（含所有三种动画）和.char文件。

### 攻击掷骰

当你在游戏中攻击另一个角色时，究竟会发生什么？这是游戏战斗系统的基础，与每个玩家的属性有关，包括武器和护甲等级。通常，防御者的防御值与攻击者的攻击值进行比较，并进行模拟的“掷骰”以确定攻击是否成功（在计算伤害之前）。所有属性已从角色编辑器文件中提供。

如果攻击值小于防御值，那么基本上你无法对对手造成伤害。比如说，你是一个手持一把造成+10伤害的斧头的新手战士，攻击一个拥有93点防御值的10级僵尸。在这种情况下会发生什么？你可以拿着你那可怜的小斧头对着这个怪物砍上一整天，却无法对他造成任何伤害！在这种情况下，你被怪物完胜，无力招架，怪物会轻而易举地一击毙命。

这被称为“命中掷骰”，它为游戏增添了一层不错的真实感（与那些只是挥舞剑就能杀死附近敌人的游戏相反）。知道并非每次挥击都能造成伤害，要求你在战斗方法中运用一些策略，这让玩家在与敌人战斗时能够发挥一定的创造力。你可以挥击后跑开，或者连续挥击几次，希望能命中。这是一个命中或未命中的情况。图12.13展示了几种骰子的示例。

许多RPG允许玩家装备戒指和特殊武器等修饰物，为命中值提供加成。这些修饰物会增加你攻击时命中的几率。这不仅对优秀的RPG至关重要，而且处理各种杂项物品以及不同类型的剑、盾、护甲、头盔等，也是游戏中极其有趣的一部分！我们的Character类将在接下来的两章中进行修改，以支持玩家可装备的武器、护甲和其他装备，你有机会使用这些特殊物品来自定义角色。你甚至可以允许玩家捡起在世界中找到的物品并装备它们。

### 护甲等级（AC）

角色的护甲等级决定针对他的攻击是否会成功。如果攻击失败，则根本不会造成伤害。通常，无论AC如何，攻击命中掷骰为1是史诗级失败，不会命中。计算AC的一种可能方法如下：

```
AC = DEX + Armor Points + Shield Points
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_329_0.png)

图 12.13 六种不同的骰子，分别有4、6、8、10、12和20个面。图片由Wikipedia提供。

其中，Armor Points代表所有护甲物品的总和，Shield Points代表装备盾牌的防御值。我说*可能方法*因为这并不是进行计算的*唯一方法*。有些游戏系统不允许板甲穿戴者获得DEX加成，因为这代表一个移动缓慢的角色，而高DEX代表高敏捷。为了保持地下城爬行者规则的简单性，我直接将完整的DEX和完整的AP应用于计算。

根据你游戏中可用的装备类型，你可能希望在AC计算中添加一个修正值，以帮助平衡游戏性，如果发现太多攻击掷骰是即时命中的话。我预计在与同等级敌人掷骰对抗时，大约一半的攻击会失败。如果你发现成功的攻击显著超过一半，那么这就是一个迹象，表明你需要为AC添加一个修正值（例如+5）。

### 近战“命中几率”掷骰

任何游戏的战斗机制完全取决于设计师。重要的是，你的游戏不必像其他许多RPG那样运作，



只要你的游戏系统内战斗是平衡的即可。换句话说，只要PC和敌对NPC遵循同一套规则进行攻击，游戏就可玩。你真正不希望发生的事情之一是战斗结束得太快。通常有必要人为提升低级怪物的生命值（HP），以免它们被一击致命。你希望玩家感觉真正的战斗正在进行，而不是他们只是四处走动，用一击就消灭敌人，仿佛在使用光剑。我们确实希望玩家的属性在命中判定以及攻击造成的伤害中都发挥重要作用。

For Dungeon Crawler, I’m going to use a D20 (a 20-sided die) as the basis for the to-hit roll. In RPG lingo, a D20 roll of 1 is an epic fail while a roll of 20 is a critical hit, which usually means a definite hit (ignoring the defender’s AC).

Melee Chance To-Hit = STR + D20

## 远程“命中判定”掷骰

Ranged attacks with a bow or spell are similar to melee with a D20 roll, but with DEX instead of STR as a modifier. The character’s agility contributes to his ability to hit accurately at a distance, where his strength has little or no effect.

Ranged Chance To-Hit = DEX + D20

## 伤害掷骰

If the to-hit roll results in a hit, the next step is to roll again to determine how much damage was done to the target. This is where the weapon attributes come into play. If the game features real items that you can give your character to use in combat, then it makes a big difference in the gameplay. For one thing, you can scatter treasure chests around the game world that contain unique quest items (like magical swords, shields, and armor), as well as valuable jewels and gold. (These types of items are all modeled and available in the sprites provided in the Reiner’s Tileset collection.)

## 近战“伤害”掷骰

The melee damage value is calculated primarily from STR and weapon damage with a 1D8 roll added to the mix. This damage factor is then reduced by the defender's AC to come up with a total damage, which goes against the defender's HP.

```
Melee Damage = DB + STR + Weapon Damage - Defender's AC
```

Some games apply a different die roll based on the type of weapon, such as a 2D6 for a two-handed sword, 2D8 for a two-handed mace, and 1D10 for a bow. You may use modifiers such as this if you want, but it adds an additional bit of information to the item database. I found it easier to use a base random die roll (D8) and the weapon damage as an additional die roll. The result is very nearly the same, but it results in more reasonable weapon damage factors. For instance, we wouldn't expect a rusty short sword to deal 12–16 damage where normally it should be 1–4. By using the D8 roll in addition to the weapon damage range, the damage factors will be more reasonable.

## 远程“伤害”掷骰

The ranged damage value is calculated primarily from DEX and weapon damage with a 1D8 roll added for some randomness. A range penalty is then subtracted from the total to arrive at a new attack value, which is further reduced by the defender's AC. The final value is the total damage dealt against the defender's HP.

```
Ranged Damage = DB + DEX + weapon damage - range penalty - Defender's AC
```

Ranged damage differs slightly from melee due to the range penalty, but it's a reasonable subtraction, because without it the player would be nearly invincible, able to deal out full damage at long range where no monster would ever be able to catch him before being cut down.

## 暴击（“Crit”）

If the chance to-hit roll of the D20 results in a 20, then the attack is a critical hit and incurs additional damage! You may add whatever modifier you want to the attack damage factor, such as a 2x roll factor. So, if the damage was calculated with 1D8, then the critical damage will be 2D8. Optionally, you may just double the 1D8 damage roll. Remember, your system doesn't have to mimic the combat mechanic of any other system—be creative and unique!

## 攻击掷骰示例

Let's simulate one half of an attack round where just one player attacks and the other defends, to see how the calculations are done and what results we get. First of all, we'll give the player these attributes:

- STR: 18
- DEX: 12
- STA: 9
- 武器：2-8 伤害
- 护甲：10
- 生命值：14

The monster will have these attributes:

- STR: 15
- DEX: 14
- STA: 16
- 武器：1-6 伤害
- 护甲：12
- 生命值：16

### 护甲等级

First, we'll calculate the AC for the monster:

```
AC = DEX + Armor Points + Shield Points
AC = 14 + 12 + 0
AC = 26
```

### 攻击掷骰

Now, we'll calculate the attacker's attack chance to-hit:

```
To-Hit = Attack Roll (STR + D20) - Defender's AC
Attack roll = STR + D20
Attack roll = 18 + 9 (roll) = 27
```

Did the attack succeed?

```
To-Hit = Attack Roll (27) - AC (26) = 1 (Hit!)
```

### 伤害掷骰

Since our attack succeeded, but was not a critical hit, we calculate normal damage.

```
Damage = D8 + STR + Weapon Damage - Defender's AC
Damage = roll (1-8) + 18 + roll (2-8) - 26
Damage = roll (3) + 18 + roll (7) - 26
Damage = 3 + 18 + 7 - 26 = 2
```

Had the attack been a critical hit with an attack roll of 20, then critical damage would be calculated with a factor of 2 as follows:

```
Damage = D8 * 2 + STR + Weapon Damage - Defender's AC
Damage = roll (1-8) * 2 + 18 + roll (2-8) - 26
Damage = roll (3) * 2 + 18 + roll (7) - 26
Damage = 6 + 18 + 7 - 26 = 5
```

### 生命值

The monster's HP is reduced by the total damage until it reaches zero (which is death):

```
HP = 16 - 2 = 14 (normal damage)
HP = 16 - 5 = 11 (critical damage)
```

As you can see from these results, the die rolls are crucial! After all those many calculations, our hero only dealt 2 points of damage to the monster, and the monster then gets to strike back at the player. This continues round after round until one or the other loses all their HP or flees.

## 处理玩家死亡

One drawback to combat is that you can die. It's a cold, hard, truth, I realize, but it can happen. What should you do, as the game's designer and programmer, when the player's character (PC) dies? That is a tough decision that requires some thought and should be based on the overall design of your game. You might let the player save and load the game, but that takes away from the suspension of disbelief. You want the player to be completely immersed in the game and unaware of a file system, an operating system, or even of the computer. You want your players to be mesmerized by the content on the screen, and something as cheesy as a load/save feature takes away from that. I'll admit, though, most players abuse the save/load game feature and complain if you don't have one. After all, you want the player to be able to quit at a moment's notice without going through any hassle. Let's face it: Sometimes the real world asserts itself into the reverie you are experiencing in the game, and you have to quit playing.

But just for the sake of gameplay, what is the best way to deal with the player character's death, aside from having a save/load feature? I recommend just respawning the PC at the starting point of a level file. The location of a re-spawn is up to you as the game's designer. Do you want to make it too easy for the player to die and come back too quickly, or do you want to make them work a little bit before resuming the fight they were in previously? Re-spawning too close to the last fight might make the game too easy, so a spawn point at a central hub town or other location might be better, and then the player must walk and portal to get back to the location where they were at prior to dying.

## 战斗演示 2

The second Combat demo shows how to make these calculations for an attack against an NPC (Figure 12.14). This demo uses the Dialogue class to show the results of attack rolls with each part of the calculation shown for you to study. This scene, for instance, shows a critical attack roll that dealt 14 damage to a target NPC. Most RPG purists will enjoy seeing this information, whereas casual RPG fans will prefer to just hurry up and kill the monster so they can loot its corpse for items and gold. It's up to you to decide how much information you want to share with the player.

On the one hand, it might be impressive to see what all is involved in an attack with the various rolls and calculations, since the casual player might just assume your combat system uses a simple attack roll versus defense roll system. If you don't show any information, and just show damage dealt (as in games like Baldur's Gate), the player might assume just a random attack roll is all there is to it. Every attribute is important and affects the outcome of combat, and every player knows this intuitively, but it's easy to forget if combat tends to happen very quickly. One advantage to turn-based combat is that it will reflect a pencil-and-paper game, which is at the root of every computer RPG. On the other



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_335_0.png)

图 12.14
对敌对 NPC 进行攻击掷骰的演示。

而一些玩家可能会对战斗的缓慢节奏感到恼火并放弃
你的游戏。你必须在信息过载（TMI）和简化游戏性之间找到最佳平衡。

## 回合制战斗

当采用回合制战斗系统时，我们需要对输入系统进行一些小修改。在之前的示例中，我们使用空格键来触发名为 attackFlag 的标志，当释放空格键时，该标志设置为 false。这对实时战斗系统有效，但对回合制战斗系统无效。对于回合制战斗，我们需要等到用户释放攻击键。否则，必须使用某种计时机制，这可能会变得混乱。因此，这里是新的键盘代码——请注意 attackFlag 现在的处理方式。

```csharp
private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Escape: gameover = true; break;
        case Keys.Up:
        case Keys.W: keyState.up = true; break;
        case Keys.Down:
        case Keys.S: keyState.down = true; break;
        case Keys.Left:
        case Keys.A: keyState.left = true; break;
        case Keys.Right:
        case Keys.D: keyState.right = true; break;
    }
}
```

```csharp
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Up:
        case Keys.W: keyState.up = false; break;
        case Keys.Down:
        case Keys.S: keyState.down = false; break;
        case Keys.Left:
        case Keys.A: keyState.left = false; break;
        case Keys.Right:
        case Keys.D: keyState.right = false; break;
        case Keys.Space: attackFlag = true; break;
    }
}
```

## 更多对话

我们需要再次使用 Dialogue 类来显示攻击结果。你现在可以看到 Dialogue 除了其原本用于与 NPC 对话的用途之外，还有多么有用！诚然，窗口目前还不够吸引人。我们需要向其添加更多配置选项，以便按钮看起来更好，并且高度会根据使用的按钮数量自动调整。但是，重要的是，我们有了一种与玩家交互的方式。在使用它之前，我们需要向 Dialogue 类添加一些新功能。看，我警告过你这很可能会

发生！但是，我们不可能预见未来需要对代码做哪些新事情，所以这是可以预料的。

如你所记得，Dialogue 类会显示对话窗口，直到点击按钮，然后将 Selection 属性设置为按钮编号。以前，Dialogue 类在做出选择后不会隐藏自身或重置任何属性。我们需要添加的新功能是一个 Visible 属性。

```csharp
private bool p_visible;
public bool Visible
{
    get { return p_visible; }
    set { p_visible = value; }
}
```

Draw() 函数在绘制任何内容之前会检查 p_visible。现在我们将能够持续更新 Dialogue 对象，并向玩家显示我们想要的内容，并根据需要选择性地显示它。

```csharp
public void Draw()
{
    if (!p_visible) return;
    ...
}
```

回到战斗演示 2 的主源代码。这里是新的 doUpdate() 函数，它现在处理滚动、英雄、怪物、攻击和对话。

```csharp
private void doUpdate()
{
    int frameRate = game.FrameRate();
    int ticks = Environment.TickCount;
    if (ticks > drawLast + 16)
    {
        drawLast = ticks;
        doScrolling();
        doHero();
        doMonsters();
        doAttack();
        doDialogue();
    }
}
```

```csharp
game.Print(0, 0, "Monsters in range: " +
monstersInRange.ToString());
game.Print(320, 570, "Press SPACE to Attack");
game.Update();
Application.DoEvents();
}
else Thread.Sleep(1);
}
```

doDialogue() 函数不会自动移动，但如果你愿意，可以使用该功能（有关详细信息，请参见第 15 章）。我希望战斗对话保持在同一位置。

```csharp
private void doDialogue()
{
dialogue.updateMouse(game.MousePos, game.MouseButton);
dialogue.setCorner(Dialogue.Positions.UpperRight);
dialogue.Draw();
if (dialogue.Selection > 0)
{
dialogue.Visible = false;
dialogue.Selection = 0;
}
}
```

doDialogue() 函数从主循环中持续调用，属性决定它应该做什么。要触发对话“弹出”，我们可以调用这个新的 showDialogue() 函数，它会自动使用两个按钮格式化对话：

```csharp
private void showDialogue(string title, string message,
string button1, string button2)
{
dialogue.Title = title;
dialogue.Message = message;
dialogue.NumButtons = 2;
dialogue.setButtonText(1, button1);
dialogue.setButtonText(2, button2);
dialogue.Visible = true;
}
```

## 攻击！

doAttack() 函数处理一回合战斗。嗯，从技术上讲，这只是半回合，因为 NPC 还不会反击。研究此函数中的计算，以了解护甲等级、攻击掷骰和伤害掷骰之间的关系。

```csharp
private void doAttack()
{
    const int DEF_ARMOR = 10;
    const int DEF_SHIELD = 0;
    const int WEAPON_DMG = 5;
    bool hit = false;
    bool critical = false;
    bool fail = false;
    int roll = 0;
    int AC = 0;
    int damage = 0;
    string text="";

    if (lattacking) return;

    //calculate target's AC
    AC = monsters[target].DEX + DEF_ARMOR + DEF_SHIELD;

    //roll a chance to hit for PC
    roll = game.Random(1, 20);
    text += "To-Hit Roll: " + roll.ToString();
    if (roll == 20)
    {
        //critical hit!
        hit = true;
        critical = true;
        text += " (CRITICAL!)\n";
    }
    else if (roll == 1)
    {
        fail = true;
        text += " (EPIC FAIL!)\n";
    }
    else
    {
    //normal hit
    roll += hero.STR;
    if (roll > AC) hit = true;
    text += " STR(" + hero.STR.ToString() + ") = " +
        roll.ToString() + "\n";
    }

    //did attack succeed?
    if (hit)
    {
    //calculate base damage
    damage = game.Random(1, 8);

    //add critical
    if (critical) damage *= 2;
    text += "Damage roll: " + damage.ToString() + "\n";

    //add STR
    damage += hero.STR;
    text += " STR(" + hero.STR.ToString() + ") = " +
        damage.ToString() + "\n";

    //add weapon damage (usually a die roll)
    damage += WEAPON_DMG;
    text += " weapon(" + WEAPON_DMG.ToString() + ") = " +
        damage.ToString() + "\n";

    //subtract AC
    damage -= AC;
    text += " - monster AC(" + AC.ToString() + ") = " +
        damage.ToString() + "\n";

    //minimal hit
    if (damage < 1) damage = 1;

    //show result
    text += "Attack succeeds for " + damage.ToString() +
        " damage.";
    }
    else
    text += "Attack failed.\n";
    showDialogue("Attack", text, "Attack", "Cancel");
}
```

## 面对你的敌人

不言而喻，攻击身后的敌人有点傻。不，这很荒谬。没有人能准确地向身后挥剑，更不用说向后射箭了。所以，游戏也不应该允许这样做！更糟糕的是，我们甚至可以在不朝怪物挥剑的情况下对其造成伤害。计算朝目标方向的代码类似于根据角色方向设置玩家动画的代码。`getTargetDirection()` 函数会将角色从当前角度“指向”目标。这也有助于让 NPC 互相对战，或者在与 NPC 交谈时让它们面对玩家。图 12.15 显示了战斗演示 3 运行新代码，使精灵相互面对。

### 提示

> 注意：这些示例中的代码并非旨在基于对第一个示例的逐步修改，而仅是为了在开发本章示例时显示最相关的代码。你希望打开每个示例的完整项目，并在研究文本时观察其运行。这些项目 _do_ 会朝着最终可用的战斗系统演进，但每个步骤的完整代码并未列出。

### 他往哪个方向走了？

计算从一个点到另一个点的方向的逻辑实际上只是关于蛮力 if 语句。首先，我们查看两个点的 X 位置，以找出目标是在源的左侧、右侧还是正对着源。然后，它检查 Y 位置以找出目标是在源的上方、下方还是正对着源。根据这些条件，我们将源设置为最接近目标位置的方向（在我们动画的 8 向方向限制内）。

```csharp
private int getTargetDirection(PointF source, PointF target)
{
```



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_342_0.png)

图 12.15
此演示展示了如何让精灵相互面对以进行战斗。

```csharp
int direction = 0;
if (source.X < target.X - 16)
{
    //facing eastward
    if (source.Y < target.Y - 8)
        direction = 3; //south east
    else if (source.Y > target.Y + 8)
        direction = 1; //north east
    else
        direction = 2; //east
}
else if (source.X > target.X + 16)
{
    //facing westward
    if (source.Y < target.Y - 8)
        direction = 5; //south west
    else if (source.Y > target.Y + 8)
        direction = 7; //north west
    else
        direction = 6; //west
}
else
{
    //facing north or south
    if (source.Y < target.Y - 8)
        direction = 4; //south
    else if (source.Y > target.Y + 8)
        direction = 0; //north
}
return direction;
}
```

使用此函数，我们可以修改 doMonsters()，使当玩家触发攻击时，PC 和 NPC 相互面对！效果比之前的示例有了很大改进。

```csharp
//is player trying to attack this monster?
if (dist < ATTACK_RADIUS)
{
    game.Device.DrawEllipse(new Pen(Brushes.Blue, 2.0f),
        monsterCenter.X - 24, monsterCenter.Y, 48, 48);
    if (attackFlag)
    {
        attacking = true;
        target = n;
        attackFlag = false;
    }

    //make PC and NPC face each other
    int dir = getTargetDirection(monsterCenter, hero.CenterPos);
    monsters[target].Direction = dir;
    monsters[target].Draw();

    dir = getTargetDirection(hero.CenterPos, monsterCenter);
    hero.Direction = dir;
    hero.Draw();

    break;
}
```

## 角色变更

Character 类需要进行一项小更改，以支持强制精灵相互面对的功能。原先的单个 Character.Draw() 函数被以下三个版本取代：

```csharp
public void Draw()
{
    Draw((int)p_position.X, (int)p_position.Y);
}
public void Draw(PointF pos)
{
    Draw((int)pos.X, (int)pos.Y);
}
public void Draw(int x, int y)
{
    int startFrame, endFrame;
    switch (p_state)
    {
    case AnimationStates.Walking:
        p_walkSprite.Position = p_position;
        if (p_direction > -1)
        {
            startFrame = p_direction * p_walkColumns;
            endFrame = startFrame + p_walkColumns - 1;
            p_walkSprite.AnimationRate = 30;
            p_walkSprite.Animate(startFrame, endFrame);
        }
        p_walkSprite.Draw(x,y);
        break;
    case AnimationStates.Attacking:
        p_attackSprite.Position = p_position;
        if (p_direction > -1)
        {
            startFrame = p_direction * p_attackColumns;
            endFrame = startFrame + p_attackColumns - 1;
            p_attackSprite.AnimationRate = 30;
            p_attackSprite.Animate(startFrame, endFrame);
        }
        p_attackSprite.Draw(x,y);
        break;
    case AnimationStates.Dying:
        p_dieSprite.Position = p_position;
        if (p_direction > -1)
        {
            startFrame = p_direction * p_dieColumns;
            endFrame = startFrame + p_dieColumns - 1;
            p_dieSprite.AnimationRate = 30;
            p_dieSprite.Animate(startFrame, endFrame);
        }
        p_dieSprite.Draw(x,y);
        break;
    }
}
```

## 基于状态的战斗

战斗系统现在已足够复杂，需要一个状态变量。之前，一个名为 attacking 的 bool 变量仅跟踪战斗是否应发生。现在，战斗需要涉及几个步骤：

- 1. 玩家触发攻击
- 2. 攻击引入
- 3. 攻击开始
- 4. 报告攻击结果

此枚举将处理战斗系统中的四个状态：

```csharp
public enum AttackStates
{
    ATTACK_NONE,
    ATTACK_TRIGGER,
    ATTACK_ATTACK,
    ATTACK_RESULT,
}
```

这是我们将用来跟踪战斗系统当前状态的变量：

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_346_0.png)

图 12.16
新的基于状态的战斗系统放慢了节奏并改善了游戏体验。

```csharp
AttackStates attackState = AttackStates.ATTACK_NONE;
```

在为这个 Combat demo 4 项目的战斗引擎添加状态完成后（如图 12.16 所示），游戏将允许你通过点击攻击按钮，对敌人发起独立的单次攻击。

## 对话改进

既然我们为战斗使用了基于状态的系统，就需要修改游戏代码的其他部分以使其也能正确工作：即，Dialogue 类。

之前，我们只需查找鼠标点击来触发按钮选择事件。

现在，这行不通了，因为对话框会被反复更新，因此在按住按钮时，一次鼠标点击会被视为多次点击。

无论你按下和释放鼠标按钮有多快，它都会捕获多个事件，因为循环以 60 fps 运行。

我们需要做的是查找按钮释放事件，而不是点击事件。

需要一个新变量：

```csharp
private MouseButtons p_oldMouseBtn;
```

在更新鼠标时，我们还需要跟踪之前的点击状态：

```csharp
public void updateMouse(Point mousePos, MouseButtons mouseBtn)
{
    p_mousePos = mousePos;
    p_oldMouseBtn = p_mouseBtn;
    p_mouseBtn = mouseBtn;
}
```

并且已对 Dialogue.Draw() 函数做出了此更改：

```csharp
//clicked on this button?
if (p_mouseBtn == MouseButtons.None && p_oldMouseBtn == MouseButtons.Left)
    p_selection = n;
else
    p_selection = 0;
```

## 接入攻击状态

我不会逐行讲解下一个示例，但可以肯定的是，为了将战斗系统迁移到基于状态的系统，进行了大量更改。

最重要的更改是对 doMonsters() 和 doCombat() 进行的，主要涉及检查当前状态并适当采取行动。

例如，在 doMonsters() 中，代码不再简单地将目标设置为玩家靠近的任何怪物而不顾之前选定的怪物，而是现在会检查玩家是否已经在战斗中。

```csharp
if (attackState == AttackStates.ATTACK_NONE)
{
    if (attackFlag)
    {
        attackState = AttackStates.ATTACK_TRIGGER;
        target = n;
        attackFlag = false;
        dialogue.Visible = true;
    }

    //make PC and NPC face each other
    int dir = getTargetDirection(monsterCenter, hero.CenterPos);
    monsters[target].Direction = dir;
    monsters[target].Draw();

    dir = getTargetDirection(hero.CenterPos, monsterCenter);
    hero.Direction = dir;
    hero.Draw();

    break;
}
}
```

另外，在循环处理完所有怪物后，如果玩家走开了或取消了战斗，我们需要重置战斗。

新的 attackText 变量在 Form1 中定义为字符串。

```csharp
if (monstersInRange == 0)
{
    target = 0;
    attackText = "";
    dialogue.Visible = false;
    attackState = AttackStates.ATTACK_NONE;
}
```

同样，对 doAttack() 也做了一些重大更改，以支持新的基于状态的战斗系统。

以下是该函数的新代码。doAttack() 中之前的所有代码现在仅包含在 ATTACK_ATTACK 状态条件内。

```csharp
private void doAttack()
{
    const int DEF_ARMOR = 10;
    const int DEF_SHIELD = 0;
    const int WEAPON_DMG = 5;
    bool hit = false;
    bool critical = false;
    bool fail = false;
    int roll = 0;
    int AC = 0;
    int damage = 0;
    string text="";

    if (dialogue.Selection == 2)
    {
        attackState = AttackStates.ATTACK_NONE;
        return;
    }
}

switch (attackState)
{
    case AttackStates.ATTACK_NONE:
        break;

    case AttackStates.ATTACK_TRIGGER:
        if (target > 0)
        {
            text = "You are facing a " + monsters[target].Name +
                ". " + monsters[target].Description;
            showDialogue("Prepare to Attack", text, "ATTACK",
                "CANCEL");
        }

        if (dialogue.Selection == 1)
        {
            attackState = AttackStates.ATTACK_ATTACK;
            break;
        }

    case AttackStates.ATTACK_ATTACK:
        //calculate target's AC
        AC = monsters[target].DEX + DEF_ARMOR + DEF_SHIELD;

        //calculate chance to hit for PC
        roll = game.Random(1, 20);
        text += "To-Hit Roll: " + roll.ToString();
        if (roll == 20)
        {
            //critical hit!
            hit = true;
            critical = true;
            text += " (CRITICAL!)\n";
        }
        else if (roll == 1)
        {
            fail = true;
            text += " (EPIC FAIL!)\n";
        }
        else
        {
```



```
    //normal hit
    roll += hero.STR;
    if (roll > AC) hit = true;
    text += " + STR(" + hero.STR.ToString() + ") = " +
        roll.ToString() + "\n";
    }

    //did attack succeed?
    if (hit)
    {
        //calculate base damage
        damage = game.Random(1, 8);

        //add critical
        if (critical) damage *= 2;

        text += "Damage roll: " + damage.ToString() + "\n";

        //add STR
        damage += hero.STR;
        text += " + STR(" + hero.STR.ToString() + ") = " +
            damage.ToString() + "\n";

        //add weapon damage (usually a die roll)
        damage += WEAPON_DMG;
        text += " + weapon(" + WEAPON_DMG.ToString() +
            ") = " + damage.ToString() + "\n";

        //subtract AC
        damage -= AC;
        text += " - monster AC(" + AC.ToString() + ") = " +
            damage.ToString() + "\n";

        //minimal hit
        if (damage < 1) damage = 1;

        //show result
        text += "Attack succeeds for " + damage.ToString() +
            " damage.";
    }
    else
        text += "Attack failed.\n";

    attackText = text;
    attackState = AttackStates.ATTACK_RESULT;
    break;

    case AttackStates.ATTACK_RESULT:
    showDialogue("Attack Roll", attackText, "ATTACK AGAIN",
        "CANCEL");
    if (dialogue.Selection == 1)
        attackState = AttackStates.ATTACK_ATTACK;
    break;
    }
```

## 造成永久伤害

完成战斗系统的最后一步是在击败怪物后给予玩家经验。由于最初设计Character类时未考虑经验或升级机制，因此需要在该类中添加一些新字段。在这个最终示例（Combat demo 5）中，还需要一些额外代码，以便被击杀的怪物倒下后其动画仍能留在屏幕上。图12.17展示了运行结果。奖励的经验值是50到100之间的随机数，这只是我随意编造的填充范围。在真实游戏中，我们应如何奖励经验？这应该是一个涉及怪物等级的因素，而目前我们在角色编辑器文件中并未使用等级。面对这个设计决策，你会怎么做：添加一个等级字段，还是添加一对字段来定义玩家获得的经验量？这是在最终章之前值得思考的问题。

## 提示

即使是这个最后的Combat demo 5项目也不够精美，但它旨在作为战斗的可运行示例。对于正式游戏，你希望玩家能够走过尸体，并防止它们随着屏幕滚动时“上下浮动”。这些问题很容易修复，正如游戏最终版本所展示的那样。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_352_0.png)

Figure 12.17
骷髅们再也不能白搭便车了！

在doAttack()函数中需要做这几处更改，以增加杀死怪物、获得经验和升级的功能。我们最近已经介绍过且未更改的代码部分已被省略。战斗结束时涉及两个状态：ATTACK_RESULT和ATTACK_LOOT。前者用于统计经验、杀死怪物并显示对话消息。后者仅用于保持对话窗口打开，直到玩家点击“CLOSE”按钮确认信息为止。

注意：此代码中的一些变量是新的；请参阅完成项目中的源代码以查看变量声明。

```
switch (attackState)
{
    case AttackStates.ATTACK_NONE:
        hero.AnimationState = Character.AnimationStates.Walking;
        dialogue.Visible = false;
        break;

    case AttackStates.ATTACK_TRIGGER:
        if (target > 0)
        {
            text += "You are facing a " + monsters[target].Name +
                ". " + monsters[target].Description;
            showDialogue("Prepare to Attack", text, "ATTACK",
                "CANCEL");
        }

        if (dialogue.Selection == 1)
        {
            attackState = AttackStates.ATTACK_ATTACK;
        }

        break;

    case AttackStates.ATTACK_ATTACK:
        //calculate target's AC
        AC = monsters[target].DEX + DEF_ARMOR + DEF_SHIELD;

        //calculate chance to hit for PC
        roll = game.Random(1, 20);
        text += "To-Hit Roll: " + roll.ToString();
        if (roll == 20)
        {
            //critical hit!
            hit = true;
            critical = true;
            text += "(CRITICAL!)\n";
        }
        else if (roll == 1)
        {
            fail = true;
            text += "(EPIC FAIL!)\n";
        }
        else
        {
            //normal hit
            roll += hero.STR;
            if (roll > AC) hit = true;
            text += " + STR(" + hero.STR.ToString() + ") = " +
                roll.ToString() + "\n";
        }

        //did attack succeed?
        if (hit)
        {
            //calculate base damage
            damage = game.Random(1, 8);

            //add critical
            if (critical) damage *= 2;

            text += "Damage roll: " + damage.ToString() + "\n";

            //add STR
            damage += hero.STR;
            text += " + STR(" + hero.STR.ToString() + ") = " +
                damage.ToString() + "\n";

            //add weapon damage (usually a die roll)
            damage += WEAPON_DMG;
            text += " + weapon(" + WEAPON_DMG.ToString() +
                ") = " + damage.ToString() + "\n";

            //subtract AC
            damage -= AC;
            text += " - monster AC(" + AC.ToString() + ") = " +
                damage.ToString() + "\n";

            //minimal hit
            if (damage < 1) damage = 1;

            //show result
            text += "Attack succeeds for " + damage.ToString() +
                " damage.";
        }
        else
            text += "Attack failed.\n";

        attackText = text;
        attackState = AttackStates.ATTACK_RESULT;
        break;

    case AttackStates.ATTACK_RESULT:
        hero.AnimationState = Character.AnimationStates.Walking;

        //is monster dead?
        if (monsters[target].HitPoints <= 0)
        {
            monsters[target].Alive = false;
            int xp = game.Random(50, 100);
            addExperience(xp);
            text = monsters[target].Name + " Defeated!";
            attackText = "You have slain the " + monsters[target].Name +
                "! You gained " + xp.ToString() + " experience.";
            showDialogue(text, attackText, "CLOSE");
            attackState = AttackStates.ATTACK_LOOT;
        }
        else
        {
            showDialogue("Attack Roll", attackText, "ATTACK AGAIN",
                "CANCEL");
            if (dialogue.Selection == 1)
                attackState = AttackStates.ATTACK_ATTACK;
        }
        break;

    case AttackStates.ATTACK_LOOT:
        hero.AnimationState = Character.AnimationStates.Walking;
        if (dialogue.Selection == 1)
        {
            attackState = AttackStates.ATTACK_NONE;
            target = 0;
        }
        break;
}
```

## 获得经验

名为addExperience()的辅助函数将负责授予玩家经验并处理升级。在开发的早期阶段，升级只是一件微不足道的事情，仅用于演示这是可行的。在完成的游戏中，我们希望授予玩家新的属性点（如STR、DEX等），以反映他们的新等级使他们变得更强大。这个函数目前只是一个临时权宜之计，用于演示经验和升级，而更永久的解决方案将在最终章中提供。

```
private void addExperience(int xp)
{
    hero.Experience += xp;
    if (hero.Experience > 200)
    {
        hero.Level += 1;
        hero.Experience -= 200;
    }
}
```

Character类需要一些新功能来适应获得经验和升级角色的要求。

```
private int p_experience;
public int Experience
{
    get { return p_experience; }
    set { p_experience = value; }
}
```

```
private int p_level;
public int Level
{
    get { return p_level; }
    set { p_level = value; }
}
```

我们还将添加一个新的Character.Alive属性，以便更轻松地标记被杀死的怪物，并防止代码更新这些角色。

```
private bool p_alive;
public bool Alive
{
    get { return p_alive; }
    set { p_alive = value; }
}
```

死亡动画将需要在Character.AnimationStates枚举中添加一个新项，以便当动画完成一个周期后，精灵将留在地面上，永久显示死亡动画的最后一帧。

```
public enum AnimationStates
{
    Walking = 0,
    Attacking = 1,
    Dying = 2,
    Dead = 3
}
```

使此代码正常工作所需的最后更改是添加另一个showDialogue()方法重载，只有一个按钮而不是两个。

```
private void showDialogue(string title, string message, string button1)
{
    dialogue.Title = title;
    dialogue.Message = message;
    dialogue.NumButtons = 1;
    dialogue.setButtonText(1, button1);
    dialogue.Visible = true;
}
```

## 升级！

在多次试玩Combat demo 5项目后，我对使用回合制战斗系统而非实时战斗的决定感到非常满意。这减慢了游戏节奏，赋予了游戏更多特色，并让玩家能够更深入地参与游戏玩法。传统纸笔RPG中的战斗不是那种几秒钟就结束的快速“砍杀”游戏——玩家必须计算每次攻击的结果，掷骰子决定攻击掷骰和伤害掷骰，而防御者通常根据自己的能力进行“成功或失败”的掷骰来格挡攻击。正是这种互动让游戏变得有趣。仅仅是让武器尽可能快地挥舞，然后事后清理战利品，会大大削弱乐趣。然而，肯定需要找到一个平衡点：你不想让玩家因微管理自己的角色而感到无聊。在本已冗长的内容中，我们未涉及一种战斗类型



本章是关于远程攻击（弓箭和法术类型）的。事实证明，这类攻击的处理方式与近战攻击非常相似，只是多了一点射程，因此我们只需要在每个怪物周围增大攻击半径，以支持远程武器。也许这是最好由武器属性来处理的特征？具有讽刺意味的是，这正是我们在下一章中要讨论的主题。

# 第 13 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_359_0.png)

## 装备与战利品掠夺

本章重点是开发一个物品编辑器，以便设计师更轻松地创建和管理游戏物品（例如典型 RPG 中的剑、护甲、戒指和其他装备）。我们还将构建一个掠夺系统，使怪物在倒下时随机掉落金币和装备物品，以及一个简单的库存屏幕，允许玩家装备物品并在他们的“战利品包”中移动物品。如果你曾尝试在没有此类编辑器的情况下创建 RPG，我相信你在处理物品时会遇到与我相同的障碍。仅仅给玩家一把剑往往是一个硬编码的手动过程，效果不佳。即使只是将物品存储在文本文件中并读取，也比在代码中手动创建物品数组要好，除非你的游戏极其简单，只有简单的“砍杀”玩法而缺乏深度。由于我们的目标是在完成本书之前让玩家执行任务，因此拥有满足任务需求的物品至关重要！关于物品数据的使用示例，我们将放到下一章再讲，本章只专注于编辑。

本章将涵盖以下内容：

- 物品图像
- 查找物品
- Item 类
- 物品编辑器
- 掠夺宝藏
- 管理库存

## 物品编辑器设计

有些角色扮演游戏过于专注于库存微管理，以至于失去了乐趣，将真实的游戏玩法替换成了几乎永无止境的整理和处理物品（也称为“战利品”）的工作。我见过一些 RPG 允许玩家携带大量物品（我的意思是，成千上万磅的物品）！这当然完全荒谬。但有些玩家喜欢微管理。我想这类游戏也有其市场，只要有玩家愿意玩。我一直支持更简单的方法——给玩家简单的武器、护甲和修饰物品。为什么玩家要花几个小时的游戏时间来更换护甲物品，而一套护甲会更容易处理呢？（有些游戏允许你单独配置胸甲、护腿、头盔、护腕等。）这当然有一定的现实感，但这会让游戏更有趣吗？

该物品编辑器与我们在第 10 章开发的角色编辑器略有不同。角色每个存储在一个 .char 文件中，而许多物品存储在一个物品文件中。编辑器有一个“文件”菜单，允许你创建新的物品数据库、加载现有文件，或将当前文件保存为新文件。物品编辑器如图 13.1 所示。

该编辑器设计用于处理文件中的物品组。此处显示的示例包含一些武器和护甲物品，但将物品组织成独立的组（武器、护甲、戒指等）会更好，这样更容易管理和查找特定物品。另一种方法是将所有内容存储在单个物品数据库中，这完全可以，但当单个文件中有太多物品时，查找和编辑物品就会更加困难。

这个编辑器确实使玩家有可能在你的游戏中作弊。通过给文件名使用除 .xml 之外的不同扩展名，我们至少可以将数据隐藏起来，不让业余黑客轻易看到，但任何具备最基本技能的人都会尝试在文本编辑器中打开 .item 文件，并立即发现它是一个包含 .xml 表格的可编辑文本文件。有方法可以解决这个问题，但该主题超出了本书的范围。经验告诉我，对于想要黑客攻击游戏文件（无论是核心数据库还是存档）的玩家来说，除非采用强加密，否则任何努力都无法阻止他们。如果有人如此渴望攻击你的游戏，那就把它当作一种赞美。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_361_0.png)

图 13.1
物品编辑器一次处理整个物品列表。

## 物品图像

物品编辑器仅使用单帧位图，并为每个物品支持两个版本：掉落图像和库存图像。掉落图像通常较小，并与地面瓷砖对齐，而库存图像通常是正面朝向的，这样在库存屏幕（玩家装备）中看起来更好。两种图像都不适合两种用途。如果你尝试将库存图像用作掉落物品，它会以错误的角度出现在地面上，看起来很奇怪。然而，一种替代方案是弹出一个“战利品窗口”来显示物品内容，而不是直接将物品掉落在地面上。战利品窗口确实省去了不少工作，因为我们不需要跟踪两张不同的图像，也不需要额外的代码来允许玩家捡起地面上的物品。

地面图像的优势在于你可以将单个物品放置在地下城关卡的任何位置供玩家发现。但由于需要额外的工作，我认为大多数设计师更希望他们的艺术家致力于新的游戏美术，而不是额外的掉落图像。这就是为什么在大多数游戏中，你在地下城里最常看到的是木箱和箱子，而不是可使用的物品。由于我们拥有 Reiner 每个物品的两个版本美术，可以将它们与物品编辑器一起使用。只需注意，两个版本并非绝对必要，仅使用库存版本也是可以接受的，只要在玩家打开容器时游戏中会弹出战利品窗口。我有点喜欢当 NPC 在战斗中倒下时物品掉落到地面上带来的现实感（甚至可以添加物品随机散落在尸体周围的戏剧效果）。由于在大多数电脑 RPG 中“搜刮尸体”相当常见，你可以在自己的游戏中使用任何你想要的方法，因为美术资源是可用的。

如果我们要为物品编辑器添加多帧图像支持，以便将成批的物品美术存储在精灵图上，那会怎么样？这是一个非常可能的选择。至少，我们可以将掉落图像和库存图像一起存储在一个双帧图像中。问题是，美术的尺寸并不统一，掉落物品的尺寸稍小一些（在 Reiner 的美术中）。当然，你可以将图像放大到固定尺寸，但从长远来看，这与仅将两个图像文件名添加到物品编辑器字段相比，真的能节省时间吗？

还有一个额外的问题，即游戏文件夹中有成百上千个资源文件。迄今为止使用的有限物品图像集合已经占据了大量文件，使游戏主文件夹变得杂乱。一个明确的改进是将图像存储在主文件夹下的子文件夹（如 .\assets）中，然后将物品编辑器数据库中存储的所有图像文件名加上 .\assets 前缀。例如，文件名字段“drop plate 1.png”将变为 “.\assets\drop plate 1.png”。你可以在加载这些资源的游戏代码中进行此类操作。

## 查找物品

我原本想为物品编辑器数据库中的每个物品使用自增标识符，然后在任务和玩家库存中使用该 ID。但是，尽管基于标识符的数据库对于专业项目是必需的，但对于像我们为地下城爬行者游戏准备的这种多用途工具的业余游戏来说，这并不是最佳选择。与使用 ID 不同，将使用 `Item.Name` 属性来查找物品的数据。要使其有效工作，只需确保你的每个物品都有一个唯一名称即可。如果你想要三个名为“魔法戒指”的戒指，请务必在名称中添加限定词，例如“魔法戒指 +1”或其他内容，以唯一标识每个物品。由于名称是查找字段，第一个匹配名称的物品将在查找中被使用。

## Item 类

与之前的关卡编辑器和角色编辑器一样，新的物品编辑器包含一个名为 `Item` 的类，用于将数据提供给我们的游戏。`Item` 类旨在处理编辑器数据库中的单个物品（存储在 XML 文件中）。在我们的游戏代码中，我们需要使用额外代码加载 .item 文件，然后为每个加载的物品使用 `Item` 类。换句话说，没有一个总的“Items”类来加载编辑器保存的整个 .item 文件，并将这些物品提供给游戏。也许应该有这样一个类吗？

```
public class Item
{
    private string p_name;
    private string p_desc;
    private string p_dropfile;
    private string p_infile;
    private string p_category;
    private float p_weight;
    private float p_value;
    private int p_attacknumdice;
    private int p_attackdie;
    private int p_defense;
    private int p_buffstr;
    private int p_buffdex;
    private int p_buffsta;
    private int p_buffint;
}
```





```csharp
private int p_BuffCha;

public Item()
{
    p_name = "new item";
    p_desc = "";
    p_dropfile = "";
    p_infile = "";
    p_category = "";
    p_weight = 0;
    p_value = 0;
    p_attacknumdice = 0;
    p_attackdie = 0;
    p_defense = 0;
    p_buffStr = 0;
    p_buffDex = 0;
    p_buffSta = 0;
    p_buffInt = 0;
    p_buffCha = 0;
}
```

```csharp
public string Name
{
    get { return p_name; }
    set { p_name = value; }
}
```

```csharp
public string Description
{
    get { return p_desc; }
    set { p_desc = value; }
}
```

```csharp
public string DropImageFilename
{
    get { return p_dropfile; }
    set { p_dropfile = value; }
}
```

```csharp
public string InvImageFilename
{
    get { return p_infile; }
    set { p_infile = value; }
}
```

```csharp
public string Category
{
    get { return p_category; }
    set { p_category = value; }
}
```

```csharp
public float Weight
{
    get { return p_weight; }
    set { p_weight = value; }
}
```

```csharp
public float Value
{
    get { return p_value; }
    set { p_value = value; }
}
```

```csharp
public int AttackNumDice
{
    get { return p_attacknumdice; }
    set { p_attacknumdice = value; }
}
```

```csharp
public int AttackDie
{
    get { return p_attackdie; }
    set { p_attackdie = value; }
}
```

```csharp
public int Defense
{
    get { return p_defense; }
    set { p_defense = value; }
}
```

```csharp
public int STR
{
    get { return p_BuffStr; }
    set { p_BuffStr = value; }
}
```

```csharp
public int DEX
{
    get { return p_BuffDex; }
    set { p_BuffDex = value; }
}
```

```csharp
public int STA
{
    get { return p_BuffSta; }
    set { p_BuffSta = value; }
}
```

```csharp
public int INT
{
    get { return p_BuffInt; }
    set { p_BuffInt = value; }
}
```

```csharp
public int CHA
{
    get { return p_BuffCha; }
    set { p_BuffCha = value; }
}
```

```csharp
public string Summary
{
    get
    {
        string text = "This " + p_name + ", ";

        string weight = "";
        if (p_weight > 50) weight = "a very heavy ";
        else if (p_weight > 25) weight = "a heavy ";
        else if (p_weight > 15) weight = "a ";
        else if (p_weight > 7) weight = "a light ";
        else if (p_weight > 0) weight = "a very light ";
        text += weight;

        if (p_category == "Weapon") text += "weapon";
        else if (p_category == "Armor") text += "armor item";
        else if (p_category == "Necklace") text += "necklace";
        else if (p_category == "Ring") text += "ring";
        else text += p_category.ToLower() + " item";

        if (p_attacknumdice != 0)
        {
            text += ", attacks at " + p_attacknumdice.ToString()
                + "D" + p_attackdie.ToString()
                + " (" + p_attacknumdice.ToString() + " - "
                + (p_attackdie * p_attacknumdice).ToString()
                + " damage)";
        }

        if (p_defense != 0)
            text += ", adds " + p_defense.ToString() +
                " armor points";

        string fmt = "+#;-#;";
        if (p_buffStr != 0)
            text += ", " + p_buffStr.ToString(fmt) + " STR";

        if (p_buffDex != 0)
            text += ", " + p_buffDex.ToString(fmt) + " DEX";

        if (p_buffSta != 0)
            text += ", " + p_buffSta.ToString(fmt) + " STA";

        if (p_buffInt != 0)
            text += ", " + p_buffInt.ToString(fmt) + " INT";

        if (p_buffCha != 0)
            text += ", " + p_buffCha.ToString(fmt) + " CHA";

        return text + ".";
    }
}
```

```csharp
}
public override string ToString()
{
    return p_name;
}
}
```

## Item Editor Project

像几章前的角色编辑器一样，物品编辑器是用 Visual Basic 编写的。（唯一用 C# 编写的编辑器是关卡编辑器。）物品编辑器是完全独立的，它可以从头创建新物品文件，也可以编辑现有文件。一个不错的功能是自动保存：在编辑物品时，如果你在列表中点击不同的物品或关闭编辑器，当前物品会自动保存。这省去了编辑大量物品时的一些繁琐——只需指向、点击、编辑，而无需担心每一步都保存。

显然，这里有一个充满控件的表单未被列出，因为用户界面太复杂，无法从头构建（如教程式演练所示）。物品编辑器的完整源代码可在章节资源中的项目中找到。

## LOOTING TREASURE

处理拾取有两种方法：直接将物品掉落在地上，或者从死掉的怪物或容器（如宝箱）打开拾取窗口。由于我们已经在背包管理器的代码上投入了大量精力（本章后面将介绍），我将放弃拾取窗口，而是直接将物品掉落在地上供拾取。就游戏代码中的距离和目标定位而言，我们可以像对待怪物一样对待掉落的物品——当物品在范围内时，我们可以用彩色圆圈将其高亮显示。是的，当许多物品堆叠在一起或有怪物挡路时会有轻微冲突，但我们可以假设玩家在拾取前会清理附近的任何敌人。攻击和拾取都将使用空格键，所以只是取决于拾取物品还是怪物在距离上更近。

对于拾取演示，我移除了所有活着的怪物，只是在玩家起始位置附近随机掉落物品，以加快演示速度。在两章后即将推出的完整游戏中，我们将使用这段代码在怪物死亡时直接将随机物品掉落在地上。代码已经这样做了，但为了加快背包系统的测试，在创建怪物时会立即杀死它们，以便掉落战利品（我知道这不公平，但为了这项重要研究，这是必要的！）。

## Hint

> 本章拾取演示的 Form1 代码中有相当多可复用的函数，一旦确认它们工作正常，就可以移到 Game 类中。在处理不确定的代码时，有时将其放在手边以便快速编辑而无需在项目类中搜索会更好。记住，我们不会逐行讲解每一行代码，所以请将本章视为概述，而非教程。

### Preparing to Loot

我们需要四个变量来开始。如你所见，物品数据库由一个名为 Items 的单一类处理，我们稍后会介绍。DrawableItem 是一个简单的结构，它扩展了 Item 以使其可绘制。你很容易会争辩说这应该是一个继承自 Item 的类，我可能会同意你的看法——这只是那些结构看起来更简单，而且最终效果同样好的情况之一。

```csharp
public struct DrawableItem
{
    public Item item;
    public Sprite sprite;
}
```

```csharp
bool lootFlag = false;
List<DrawableItem> treasure;
int lootTarget = 0;
Items items;
```

treasure 对象被创建为 DrawableItem 结构的链表。链表是一种高级容器，我们可以使用 ForEach 循环语句遍历它，它比数组更方便，因为我们可以向其中添加任意数量的物品。

```csharp
treasure = new List<DrawableItem>();
```

items 变量也在主程序启动代码中创建和初始化。

```csharp
items = new Items();
if (!Items.Load("items.item"))
{
    MessageBox.Show("Error loading file items.item");
    Application.Exit();
}
```

Inventory 变量实际上位于 Game 内部，并声明为 public 作用域，因此在游戏中任何地方都可见。我们需要轻松访问玩家的背包，所以我把它放在了 Game 类中。

```csharp
public Inventory Inven;
```

尽管位于 Game 中，Inven 变量是在我们的主程序中初始化的，而不是在 Game 构造函数中。这也是可以将默认物品添加到玩家背包的地方，例如这里列出的物品。也许在最终游戏中，当玩家创建新角色时，会根据其职业添加一些物品？另一种常见的方法是让玩家从一开始就获得装备，基本上只给他一把匕首和一些破衣服。我给了玩家这四个物品用于测试，但这展示了 Items 类的强大之处，因为果然，这四个物品出现在了背包界面中。

```csharp
game.Inven = new Inventory(ref game, new Point(800 - 532 / 2, 50));
game.Inven.AddItem(items.getItem("Iron Chainmail"));
game.Inven.AddItem(items.getItem("Long Sword"));
game.Inven.AddItem(items.getItem("Small Shield"));
game.Inven.AddItem(items.getItem("Cape of Stamina"));
```

为了添加示例战利品堆来测试背包系统，我只是使用一个设置了战利品属性的真实 .char 文件，然后立即杀死本应在游戏世界中可见的怪物（即地下城中的怪物）。有一对函数使这一切成为可能（而且相当自动，多亏了 Items 类）。战利品堆的数量并不十分重要，我只是用了 20 个，并将它们都放置在玩家起始位置附近。





```csharp
for (int n=1; n<21; n++)
{
    Character monster = new Character(ref game);
    monster.Load("skeleton sword shield.char");
    monster.Position = new Point(game.Random(100,1200),
        game.Random(100,1200));
    monster.AnimationState = Character.AnimationStates.Dead;
    monster.Alive = false;
    //add some loot
    DropLoot(ref monster);
}
```

## 意外发现战利品

Looting 演示项目中的 doTreasure() 函数应该非常眼熟！它基本上与上一章中的 doMonsters() 函数相同！当然，有一些区别，因为我们并不真的与宝藏战斗，而是拾取它。因此，我们没有名为 fightRadius 的变量，而是有 lootRadius，也没有 monsterCenter，而是有 itemCenter。不过，逻辑有些复杂。我不想让它过于复杂，但结果就是这样，主要是因为对话框的工作方式。我们通常不能只说“向玩家显示这条消息”然后就不管了——我们必须等待玩家点击按钮，然后隐藏对话框窗口。图 13.2 显示地面上有一堆金币，玩家脚下有一个被高亮显示。这段代码的一个有趣副作用是，你可以拾取许多物品而无需关闭窗口（使用 OK 按钮），它只会显示下一个被拾取物品的名称。

图 13.3 是玩家拾取金币时显示的消息（通过 Dialogue 类）。金币是一种特殊情况，必须与普通物品不同地处理，因为它不会添加到背包中，只是添加到 Player.Gold 属性。

doTreasure() 中的第二种情况发生在玩家站在可拾取的真实物品上方时。如果是这种情况（而不是金币），将显示一条关于物品的消息。你还记得第 12 章中的 Item.Summary 属性吗？我们使用它来显示关于物品的简要信息，包括它为玩家提供的任何增益以及任何攻击或防御值。这个方便的属性在这里也非常有用，可以让玩家一眼看出物品能为他做什么。图 13.4 显示拾取物品后的消息。请注意，这是角色编辑器文件中显示的掉落物品！

以下是 doTreasure() 函数。幸运的是，代码中有很多注释，所以你应该能看懂每个代码部分的作用。请记住，此函数会查看宝藏容器中 *所有* 的物品（有趣的变量名，你不觉得吗？）。这段代码的另一个有趣之处是，如果背包已满，它会阻止玩家拾取更多物品！这多酷啊？而且我们的背包系统仍处于原型阶段。

```csharp
private void doTreasure()
{
    PointF relativePos = new PointF(0,0);
    const int lootRadius = 40;
    PointF heroCenter = game.Hero.CenterPos;
    PointF itemCenter = new PointF(0,0);
    double dist;

    foreach (DrawableItem it in treasure)
    {
        //is item in view?
        if (it.sprite.X > level.ScrollPos.X - 64
            && it.sprite.X < level.ScrollPos.X + 23 * 32 + 64
            && it.sprite.Y > level.ScrollPos.Y - 64
            && it.sprite.Y < level.ScrollPos.Y + 17 * 32 + 64)
        {
            //get relative position of item on screen
            relativePos.X = it.sprite.X - level.ScrollPos.X;
            relativePos.Y = it.sprite.Y - level.ScrollPos.Y;

            //get center of item
            itemCenter = relativePos;
            itemCenter.X += it.sprite.Width / 2;
            itemCenter.Y += it.sprite.Height / 2;

            //get distance to the item
            dist = game.Hero.CenterDistance(itemCenter);

            //is player trying to pick up this loot?
            if (dist < lootRadius)
            {
                game.Device.DrawEllipse(new Pen(Color.Magenta, 2),
                    itemCenter.X - it.sprite.Width / 2,
                    itemCenter.Y - it.sprite.Height / 2,
                    it.sprite.Width, it.sprite.Height);
                if (lootFlag)
                {
                    //collect gold or item
                    if (it.item.Name == "gold" && it.item.Value > 0)
                    {
                        game.Hero.Gold += (int)it.item.Value;
                        treasure.Remove(it);
                        showDialogue("LOOT", it.item.Value.ToString() +
                            " GOLD", "OK");
                    }
                    else
                    {
                        if (game.Inven.AddItem(it.item))
                        {
                            treasure.Remove(it);
                            showDialogue("LOOT", it.item.Summary, "OK");
                        }
                        else
                            showDialogue("OVERLOADED!", "You are overloaded" +
                                " with too much stuff!", "OK");
                    }
                    //wait for user
                    if (dialogue.Selection == 1)
                    {
                        lootFlag = false;
                        dialogue.Selection = 0;
                        break;
                    }
                }
            }
            //draw the monster sprite
            it.sprite.Draw((int)relativePos.X, (int)relativePos.Y);
        }
    }
}
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_372_0.png)

图 13.2
当玩家走过掉落的物品时，它们会被高亮显示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_373_0.png)

图 13.3
拾取的金币数量在角色编辑器中指定。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_374_0.png)

图 13.4
这个掉落物品对应角色编辑器中选中的“小型盾牌”。

## Items 类

Items 类是一个用于处理物品数据库的辅助类。Items 类会读取整个 .item 文件，用于在怪物被杀死时掉落物品，以及在玩家背包中显示物品。因此，这个类非常重要——它通过提供一个名为 getItem() 的非常有用的辅助函数，使我们的主代码保持整洁。在程序初始化期间使用此类创建对象时，请务必使用 Load() 加载游戏所需的 .item 文件。这应该是你在角色编辑器中用来指定掉落物品的同一个 .item 文件。

```csharp
public class Items
{
    //keep public for easy access
    public List<Item> items;

    public Items()
    {
        items = new List<Item>();
    }

    private string getElement(string field, ref XmlElement element)
    {
        string value = "";
        try
        {
            value = element.GetElementsByTagName(field)[0].InnerText;
        }
        catch (Exception){}
        return value;
    }

    public bool Load(string filename)
    {
        try
        {
            //open the xml file
            XmlDocument doc = new XmlDocument();
            doc.Load(filename);
            XmlNodeList list = doc.GetElementsByTagName("item");
            foreach (XmlNode node in list)
            {
                //get next item in table
                XmlElement element = (XmlElement)node;
                Item item = new Item();

                //store fields in new Item
                item.Name = getElement("name", ref element);
                item.Description = getElement("description", ref element);
                item.DropImageFilename = getElement("dropimagefilename", ref element);
                item.InvImageFilename = getElement("invimagefilename", ref element);
                item.Category = getElement("category", ref element);
                item.Weight = Convert.ToSingle(getElement("weight", ref element));
                item.Value = Convert.ToSingle(getElement("value", ref element));
                item.AttackNumDice = Convert.ToInt32(getElement("attacknumdice", ref element));
                item.AttackDie = Convert.ToInt32(getElement("attackdie", ref element));
                item.Defense = Convert.ToInt32(getElement("defense", ref element));
                item.STR = Convert.ToInt32(getElement("STR", ref element));
                item.DEX = Convert.ToInt32(getElement("DEX", ref element));
                item.STA = Convert.ToInt32(getElement("STA", ref element));
                item.INT = Convert.ToInt32(getElement("INT", ref element));
                item.CHA = Convert.ToInt32(getElement("CHA", ref element));

                //add new item to list
                items.Add(item);
            }
        }
        catch (Exception) { return false; }
        return true;
    }

    public Item getItem(string name)
    {
        foreach (Item it in items)
        {
            if (it.Name == name) return it;
        }
        return null;
    }
}
```

## Character 类

本章需要一个稍作改进的角色编辑器。你还记得目前为止一直未使用的三个掉落物品字段吗？现在我们终于可以启用这三个下拉组合框控件，并用物品数据库中的物品填充它们了。事情开始变得非常有趣了！我稍后会向你展示结果。Character 类已做一些更改，以支持现在可用的三个掉落物品字段。查看 Character.cs 以了解完整的新类。由于这些更改，使用旧版角色编辑器保存的 .char 文件会生成错误。请使用新角色编辑器将你创建的任何角色保存为新格式。图 13.5 显示了新角色编辑器。嗯，它还是那个老编辑器，但现在三个物品掉落字段可以正常工作了！看看物品名称和数量：一个“小型盾牌。”

请记住这一点，因为我稍后会在游戏中向你展示这个物品。还要注意金币字段：最小值（5）到最大值（10）。这是怪物被杀死时会掉落的随机金币数量。你可以在这里使用任何你想要的数量，但请确保掉落的金币与出售玩家装备（并且很可能也会购买他们掉落物品）的商人处的物品价格保持一致。如果你最棒的史诗之剑售价 250 金币，而典型的骷髅战士掉落 10–20 金币，那么玩家将在几分钟内赚到足够购买游戏中最佳武器的钱！我认为许多怪物需要设置为 0 到 1 的金币范围，这样只有 25% 的时间会掉落一个金币。（在掉落物品代码中，随机数确保物品只以这个比例掉落——这甚至可能太高了！当游戏测试显示怪物掉落的装备远远过多，导致玩家很快变得非常富有时，这是可能需要调整的因素之一。你希望玩家感到吃力！如果游戏太快变得太简单，你的玩家会对它感到厌倦。）





![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_379_0.png)

图 13.5 在角色编辑器中设置金币和掉落物品。

以下是更新后的 Character 类中的新代码（注意粗体中的更改）：

```csharp
public class Character
{
    public enum AnimationStates
    {
        Walking = 0,
        Attacking = 1,
        Dying = 2,
        Dead = 3,
        Standing = 4
    }

    private Game p_game;
    private PointF p_position;
    private int p_direction;
    private AnimationStates p_state;

    //character file properties;
    private string p_name;
    private string p_class;
    private string p_race;
    private string p_desc;
    private int p_str;
    private int p_dex;
    private int p_sta;
    private int p_int;
    private int p_cha;
    private int p_hitpoints;
    private int p_hitpoints1;
    private int p_dropGold1;
    private int p_dropGold2;
    private string p_walkFilename;
    private Sprite p_walkSprite;
    private Size p_walkSize;
    private int p_walkColumns;
    private string p_attackFilename;
    private Sprite p_attackSprite;
    private Size p_attackSize;
    private int p_attackColumns;
    private string p_dieFilename;
    private Sprite p_dieSprite;
    private Size p_dieSize;
    private int p_dieColumns;
    private int p_experience;
    private int p_level;
    private bool p_alive;
    private int p_dropnum1;
    private int p_dropnum2;
    private int p_dropnum3;
    private string p_dropitem1;
    private string p_dropitem2;
    private string p_dropitem3;

    public Character(ref Game game)
    {
        p_game = game;
        p_position = new PointF(0, 0);
        p_direction = 1;
        p_state = AnimationStates.Standing;

        //initialize loadable properties
        p_name = "";
        p_class = "";
        p_race = "";
        p_desc = "";
        p_str = 0;
        p_dex = 0;
        p_sta = 0;
        p_int = 0;
        p_cha = 0;
        p_hitpoints = 0;
        p_dropGold1 = 0;
        p_dropGold2 = 0;
        p_walkSprite = null;
        p_walkFilename = "";
        p_walkSize = new Size(0, 0);
        p_walkColumns = 0;
        p_attackSprite = null;
        p_attackFilename = "";
        p_attackSize = new Size(0, 0);
        p_attackColumns = 0;
        p_dieSprite = null;
        p_dieFilename = "";
        p_dieSize = new Size(0, 0);
        p_dieColumns = 0;
        p_experience = 0;
        p_level = 1;
        p_dropnum1 = 0;
        p_dropnum2 = 0;
        p_dropnum3 = 0;
        p_dropitem1 = "";
        p_dropitem2 = "";
        p_dropitem3 = "";
    }

    ... /*** note: some code was omitted here ***

    public int DropNum1
    {
        get { return p_dropnum1; }
        set { p_dropnum1 = value; }
    }

    public int DropNum2
    {
        get { return p_dropnum2; }
        set { p_dropnum2 = value; }
    }

    public int DropNum3
    {
        get { return p_dropnum3; }
        set { p_dropnum3 = value; }
    }

    public string DropItem1
    {
        get { return p_dropitem1; }
        set { p_dropitem1 = value; }
    }

    public string DropItem2
    {
        get { return p_dropitem2; }
        set { p_dropitem2 = value; }
    }

    public string DropItem3
    {
        get { return p_dropitem3; }
        set { p_dropitem3 = value; }
    }

    ... /*** note: some code was omitted here ***

    public void Draw(int x, int y)
    {
        int startFrame, endFrame;
        switch (p_state)
        {
            case AnimationStates.Standing:
                p_walkSprite.Position = p_position;
                if (p_direction > -1)
                {
                    startFrame = p_direction * p_walkColumns;
                    endFrame = startFrame + p_walkColumns - 1;
                    p_walkSprite.CurrentFrame = endFrame;
                }
                p_walkSprite.Draw(x,y);
                break;

            case AnimationStates.Walking:
                p_walkSprite.Position = p_position;
                if (p_direction > -1)
                {
                    startFrame = p_direction * p_walkColumns;
                    endFrame = startFrame + p_walkColumns - 1;
                    p_walkSprite.AnimationRate = 30;
                    p_walkSprite.Animate(startFrame, endFrame);
                }
                p_walkSprite.Draw(x,y);
                break;

            case AnimationStates.Attacking:
                p_attackSprite.Position = p_position;
                if (p_direction > -1)
                {
                    startFrame = p_direction * p_attackColumns;
                    endFrame = startFrame + p_attackColumns - 1;
                    p_attackSprite.AnimationRate = 30;
                    p_attackSprite.Animate(startFrame, endFrame);
                }
                p_attackSprite.Draw(x,y);
                break;

            case AnimationStates.Dying:
                p_dieSprite.Position = p_position;
                if (p_direction > -1)
                {
                    startFrame = p_direction * p_dieColumns;
                    endFrame = startFrame + p_dieColumns - 1;
                    p_dieSprite.AnimationRate = 30;
                    p_dieSprite.Animate(startFrame, endFrame);
                }

                p_dieSprite.Draw(x,y);
                break;

            case AnimationStates.Dead:
                p_dieSprite.Position = p_position;
                if (p_direction > -1)
                {
                    startFrame = p_direction * p_dieColumns;
                    endFrame = startFrame + p_dieColumns - 1;
                    p_dieSprite.CurrentFrame = endFrame;
                }

                p_dieSprite.Draw(x,y);
                break;
        }
    }
    ... /*** note: some code was omitted here ***
    public bool Load(string filename)
    {
        try
        {
            //open the xml file
            XmlDocument doc = new XmlDocument();
            doc.Load(filename);
            XmlNodeList list = doc.GetElementsByTagName("character");
            XmlElement element = (XmlElement)list[0];
            //read data fields
            string data;
            p_name = getElement("name", ref element);

            p_class = getElement("class", ref element);
            p_race = getElement("race", ref element);
            p_desc = getElement("desc", ref element);

            data = getElement("str", ref element);
            p_str = Convert.ToInt32(data);

            data = getElement("dex", ref element);
            p_dex = Convert.ToInt32(data);

            data = getElement("sta", ref element);
            p_sta = Convert.ToInt32(data);

            data = getElement("int", ref element);
            p_int = Convert.ToInt32(data);

            data = getElement("cha", ref element);
            p_cha = Convert.ToInt32(data);

            data = getElement("hitpoints", ref element);
            p_hitpoints = Convert.ToInt32(data);

            data = getElement("anim_walk_filename", ref element);
            p_walkFilename = data;

            data = getElement("anim_walk_width", ref element);
            p_walkSize.Width = Convert.ToInt32(data);

            data = getElement("anim_walk_height", ref element);
            p_walkSize.Height = Convert.ToInt32(data);

            data = getElement("anim_walk_columns", ref element);
            p_walkColumns = Convert.ToInt32(data);

            data = getElement("anim_attack_filename", ref element);
            p_attackFilename = data;

            data = getElement("anim_attack_width", ref element);
            p_attackSize.Width = Convert.ToInt32(data);

            data = getElement("anim_attack_height", ref element);
            p_attackSize.Height = Convert.ToInt32(data);
            data = getElement("anim_attack_columns", ref element);
            p_attackColumns = Convert.ToInt32(data);

            data = getElement("anim_die_filename", ref element);
            p_dieFilename = data;

            data = getElement("anim_die_width", ref element);
            p_dieSize.Width = Convert.ToInt32(data);

            data = getElement("anim_die_height", ref element);
            p_dieSize.Height = Convert.ToInt32(data);

            data = getElement("anim_die_columns", ref element);
            p_dieColumns = Convert.ToInt32(data);

            data = getElement("dropgold1", ref element);
            p_dropGold1 = Convert.ToInt32(data);

            data = getElement("dropgold2", ref element);
            p_dropGold2 = Convert.ToInt32(data);

            data = getElement("drop1_num", ref element);
            p_dropnum1 = Convert.ToInt32(data);

            data = getElement("drop2_num", ref element);
            p_dropnum2 = Convert.ToInt32(data);

            data = getElement("drop3_num", ref element);
            p_dropnum3 = Convert.ToInt32(data);

            p_dropitem1 = getElement("drop1_item", ref element);
            p_dropitem2 = getElement("drop2_item", ref element);
            p_dropitem3 = getElement("drop3_item", ref element);
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message);
            return false;
        }

        //create character sprites
        try
        {
            if (p_walkFilename != "")
            {
                p_walkSprite = new Sprite(ref p_game);
                p_walkSprite.Image = LoadBitmap(p_walkFilename);
                p_walkSprite.Size = p_walkSize;
                p_walkSprite.Columns = p_walkColumns;
                p_walkSprite.TotalFrames = p_walkColumns * 8;
            }
            if (p_attackFilename != "")
            {
                p_attackSprite = new Sprite(ref p_game);
                p_attackSprite.Image = LoadBitmap(p_attackFilename);
                p_attackSprite.Size = p_attackSize;
                p_attackSprite.Columns = p_attackColumns;
                p_attackSprite.TotalFrames = p_attackColumns * 8;
            }
            if (p_dieFilename != "")
            {
                p_dieSprite = new Sprite(ref p_game);
                p_dieSprite.Image = LoadBitmap(p_dieFilename);
                p_dieSprite.Size = p_dieSize;
                p_dieSprite.Columns = p_dieColumns;
                p_dieSprite.TotalFrames = p_dieColumns * 8;
            }
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message);
            return false;
        }
        return true;
    }
    ... //**** note: some code was omitted here ****
}
```



## 掉落战利品

在主程序代码中有两个函数：DropLoot() 和 DropTreasureItem()，它们会导致物品出现在地牢关卡中（通过宝物容器）。绘制物品的代码与第 8 章“将对象添加到地牢”中找到的绘制树木的代码类似，也与前几章中绘制怪物的代码类似。我们只需要判断物品是否在滚动视口内，然后在相对位置绘制它。此图显示角色编辑器中的掉落数量已“最大化”到 300 个物品！请记住，这些物品中每一个掉落的概率仍然只有 25%，但平均而言，在最大设置 100 中，我们会看到每种物品大约 25 个。图 13.6 显示了角色编辑器中的数据。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_388_0.png)

图 13.6 这个骷髅角色掉落的物品数量惊人！

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_389_0.png)

图 13.7 当有大量掉落物品堆积时，金币会被先拾取。

我不得不承认，我有点惊讶游戏能如此轻松地处理如此大量的物品掉落。即使有成堆的物品叠在一起，它也运行得非常出色。在你来得及拾取所有物品之前，背包就已经装满了。正因为如此，代码优先处理金币，所以当你走到一堆战利品旁时，金币会被先拾取（如图 13.7 所示）。

接下来列出 DropLoot() 函数。金币使用自定义代码处理，需要 gold.png 图像，因此请务必将其包含在现在为背包所需的众多图像中。一个名为 DropTreasureItem() 的辅助函数保持代码整洁。

```csharp
public void DropLoot(ref Character srcMonster)
{
    int count = 0;
    int rad = 64;

    //any gold to drop?
    Item itm = new Item();
    int gold = game.Random(srcMonster.DropGoldMin, srcMonster.DropGoldMax);
    itm.Name = "gold";
    itm.DropImageFilename = "gold.png";
    itm.InvImageFilename = "gold.png";
    itm.Value = gold;
    Point p = new Point(0, 0);
    p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
    p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
    DropTreasureItem(ref itm, p.X, p.Y);

    //any items to drop?
    if (srcMonster.DropNum1 > 0 && srcMonster.DropItem1 != "")
    {
        count = game.Random(1, srcMonster.DropNum1);
        for (int n = 1; n < count; n++)
        {
            //25% chance for drop
            if (game.Random(100) < 25)
            {
                itm = items.getItem(srcMonster.DropItem1);
                p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
                p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
                DropTreasureItem(ref itm, p.X, p.Y);
            }
        }
    }

    if (srcMonster.DropNum2 > 0 && srcMonster.DropItem2 != "")
    {
        count = game.Random(1, srcMonster.DropNum2);
        for (int n = 1; n < count; n++)
        {
            //25% chance for drop
            if (game.Random(100) < 25)
            {
                itm = items.getItem(srcMonster.DropItem2);
                p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
                p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
                DropTreasureItem(ref itm, p.X, p.Y);
            }
        }
    }

    if (srcMonster.DropNum3 > 0 && srcMonster.DropItem3 != "")
    {
        count = game.Random(1, srcMonster.DropNum3);
        for (int n = 1; n < count; n++)
        {
            //25% chance for drop
            if (game.Random(100) < 25)
            {
                itm = items.getItem(srcMonster.DropItem3);
                p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
                p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
                DropTreasureItem(ref itm, p.X, p.Y);
            }
        }
    }
}
```

辅助函数 `DropTreasureItem()` 验证 `Item.DropImageFilename` 属性是否包含有效的文件名，然后向宝物容器添加一个新精灵。游戏代码在关卡中查找要绘制和交互的精灵——而不是物品——这就是为什么我们需要 `DrawableItem` 结构。这是一段相对简单的代码，其中 `Item` 和 `Sprite` 都在此处初始化，并添加到处理游戏中所有掉落物品的列表容器中。

```csharp
public void DropTreasureItem(ref Item itm, int x, int y)
{
    DrawableItem drt;
    drt.item = itm;
    drt.sprite = new Sprite(ref game);
    drt.sprite.Position = new Point(x, y);
    if (drt.item.DropImageFilename == "")
    {
        MessageBox.Show("Error: Item '" + drt.item.Name +
            "' image file is invalid.");
        Application.Exit();
    }
    drt.sprite.Image = game.LoadBitmap(drt.item.DropImageFilename);
    drt.sprite.Size = drt.sprite.Image.Size;
    treasure.Add(drt);
}
```

## 管理背包

游戏引擎已经发展到可以开始讨论背包等高级主题的地步，这不是很棒吗？感觉到目前为止的所有辛勤工作都是值得的。现在我将解释我在 Dungeon Crawler 中管理背包时决定采用的方法。对于背包系统，我们可以采取许多不同的方法或可能的方向。一种可能性是给玩家一个“背包”，所有背包物品都存储在其中（这在许多游戏中都有使用）。另一种方法是按名称显示背包物品列表（在在线 MUD（多用户地牢）中很流行）。我们可以限制玩家的背包物品数量固定，或者基于重量来限制，在这种情况下，游戏中的每个物品都需要具有重量属性。

另一种方法是遵循更像街机风格的背包系统，玩家只拥有他需要的东西。换句话说，玩家拥有武器、护甲以及戒指和护身符等修饰物。玩家根据角色职业（即斧头、剑、弓或法杖）使用单一武器，穿戴一套完整的护甲（即皮甲、钉甲、鳞甲或链甲），然后可以选择佩戴戒指或护身符。这些修饰物或增益效果有助于提升玩家的属性（如力量或智力）。Inventory 类总共跟踪 30 个物品——即 9 件穿戴物品加上 21 件携带物品。

图 13.8 显示了玩家从掠夺演示中拾取了一堆示例物品后的背包窗口。如果你与同一群敌对 NPC 战斗，过一段时间你可能会得到几件相同的掉落物品。这个 Inventory 类太棒了！你可以在“背包”中移动物品、装备物品、移除物品。同一个背包窗口还显示玩家的基本属性——等级、经验、力量、金币等。如果你想为该功能设置一个单独的屏幕，欢迎复制 Inventory 类并进行必要的更改。我想为这个游戏保持简单，使代码尽可能简短。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_393_0.png)

图 13.8 物品可以在背包系统中移动！

### Inventory 类

Inventory 类既充当玩家背包的容器，又生成玩家用来管理物品的背包屏幕的渲染输出。这是我们迄今为止看到的最大的类，代码行数相当多！背包系统需要跟踪鼠标位置，当鼠标移过按钮时高亮显示按钮，绘制背包和已装备物品，以及玩家的属性。哎呀，这个类承担了很多工作！它的好处在于，所有背包按钮在代码中都作为矩形定位，因此如果你想重新设计背包/角色屏幕，可以移动装备按钮的位置。

```csharp
public class Inventory
{
    public struct Button
    {
        public Rectangle rect;
        public string text;
        public Bitmap image;
        public string imagefile;
    }

    private int BTN_HEAD;
    private int BTN_CHEST;
    private int BTN_LEGS;
    private int BTN_RTHAND;
    private int BTN_LTHAND;
    private int BTN_RTFINGER;
    private int BTN_LTFINGER;

    private Game p_game;
    private Font p_font;
    private Font p_font2;
    private PointF p_position;
    private Button[] p_buttons;
    private int p_selection;
    private int p_sourceIndex;
    private int p_targetIndex;
    private Point p_mousePos;
    private MouseButtons p_mouseBtn;
    private int p_lastButton;
    private MouseButtons p_oldMouseBtn;
    private bool p_visible;
    private Bitmap p_bg;
    private Item[] p_inventory;

    public Inventory(ref Game game, Point pos)
    {
        p_game = game;
        p_position = pos;
        p_bg = game.LoadBitmap("char_bg3.png");
        p_font = new Font("Arial", 24, FontStyle.Bold, GraphicsUnit.Pixel);
        p_font2 = new Font("Arial", 14, FontStyle.Regular,
            GraphicsUnit.Pixel);
        p_selection = 0;
        p_mouseBtn = MouseButtons.None;
    }
}





p_oldMouseBtn = p_mouseBtn;
p_mousePos = new Point(0, 0);
p_visible = false;
p_lastButton = -1;
CreateInventory();
CreateButtons();
}

public void CreateInventory()
{
    p_inventory = new Item[30];
    for (int n = 0; n < p_inventory.Length - 1; n++)
    {
        p_inventory[n] = new Item();
        p_inventory[n].Name = "";
    }
}

public bool AddItem(Item itm)
{
    for (int n = 0; n < 20; n++)
    {
        if (p_inventory[n].Name == "")
        {
            CopyInventoryItem(ref itm, ref p_inventory[n]);
            return true;
        }
    }
    return false;
}

public void CreateButtons()
{
    int rx = 0, ry = 0, rw = 0, rh = 0, index = 0;
    //创建背包按钮
    p_buttons = new Button[30];
    for (int y = 0; y < 3; y++)
    {
        for (int x = 0; x < 7; x++)
        {
            rx = (int)p_position.X + 6 + x * 76;
            ry = (int)p_position.Y + 278 + y * 76;
            rw = 64;
            rh = 64;
            p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
            p_buttons[index].text = index.ToString();
            index += 1;
        }
    }
}

//创建左侧装备按钮
rx = (int)p_position.X + 6;
ry = (int)p_position.Y + 22;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "披风";
index += 1;

ry += 76;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "武器 1";
BTN_RTHAND = index;
index += 1;

ry += 76;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "戒指";
index += 1;

//创建中心装备按钮
rx = (int)p_position.X + 82;
ry = (int)p_position.Y + 6;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "头盔";
BTN_HEAD = index;
index += 1;

ry += 76;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "胸甲";
BTN_CHEST = index;
index += 1;

ry += 76;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "靴子";
BTN_LEGS = index;
index += 1;

//创建右侧装备按钮
rx = (int)p_position.X + 158;
ry = (int)p_position.Y + 22;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "护身符";
index += 1;

ry += 76;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "武器 2";
BTN_LTHAND = index;
index += 1;

ry += 76;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "护手";
index += 1;
}

public bool Visible
{
    get { return p_visible; }
    set { p_visible = value; }
}

public int Selection
{
    get { return p_selection; }
    set { p_selection = value; }
}

//获取/设置像素位置
public PointF Position
{
    get { return p_position; }
    set { p_position = value; }
}

public int LastButton
{
    get { return p_lastButton; }
    set { p_lastButton = value; }
}

private void Print(int x, int y, string text)
{
    Print(x, y, text, Brushes.White);
}

private void Print(int x, int y, string text, Brush color)
{
    p_game.Device.DrawString(text, p_font, color, x, y);
}

//从右上角 x,y 处右对齐打印文本
private void PrintRight(int x, int y, string text, Brush color)
{
    SizeF rsize = p_game.Device.MeasureString(text, p_font);
    p_game.Device.DrawString(text, p_font, color, x - rsize.Width, y);
}

public void updateMouse(Point mousePos, MouseButtons mouseBtn)
{
    p_mousePos = mousePos;
    p_oldMouseBtn = p_mouseBtn;
    p_mouseBtn = mouseBtn;
}

public void Draw()
{
    if (!p_visible) return;

    int tx, ty;

    //绘制背景
    p_game.DrawBitmap(ref p_bg, p_position.X, p_position.Y);
    p_game.Device.DrawRectangle(new Pen(Color.Gold, 2), p_position.X - 1,
        p_position.Y - 1, p_bg.Width + 2, p_bg.Height + 2);

    //打印玩家属性
    int x = 400;
    int y = (int)p_position.Y;
    int ht = 26;
    Print(x, y, p_game.Hero.Name, Brushes.Gold);
    y += ht + 8;
    PrintRight(660, y, p_game.Hero.Level.ToString(), Brushes.LightGreen);
    Print(x, y, "等级", Brushes.LightGreen);
    y += ht;
    PrintRight(660, y, p_game.Hero.Experience.ToString(),
        Brushes.LightBlue);
    Print(x, y, "经验", Brushes.LightBlue);
    y += ht;
    PrintRight(660, y, p_game.Hero.STR.ToString(), Brushes.LightGreen);
    Print(x, y, "力量", Brushes.LightGreen);
    y += ht;
    PrintRight(660, y, p_game.Hero.DEX.ToString(), Brushes.LightBlue);
    Print(x, y, "敏捷", Brushes.LightBlue);
    y += ht;
    PrintRight(660, y, p_game.Hero.STA.ToString(), Brushes.LightGreen);
    Print(x, y, "体力", Brushes.LightGreen);
    y += ht;
    PrintRight(660, y, p_game.Hero.INT.ToString(), Brushes.LightBlue);
    Print(x, y, "智力", Brushes.LightBlue);
    y += ht;
    PrintRight(660, y, p_game.Hero.CHA.ToString(), Brushes.LightGreen);
    Print(x, y, "魅力", Brushes.LightGreen);
    y += ht + 8;
    PrintRight(660, y, p_game.Hero.Gold.ToString(),
        Brushes.LightGoldenrodYellow);
    Print(x, y, "金币", Brushes.LightGoldenrodYellow);
    y += ht;

    //绘制按钮
    for (int n = 0; n < p_buttons.Length - 1; n++)
    {
        Rectangle rect = p_buttons[n].rect;

        //绘制按钮边框
        p_game.Device.DrawRectangle(Pens.Gray, rect);

        //打印按钮标签
        if (p_buttons[n].image == null)
        {
            SizeF rsize = p_game.Device.MeasureString(p_buttons[n].text,
                p_font2);
            tx = (int)(rect.X + rect.Width / 2 - rsize.Width / 2);
            ty = rect.Y + 2;
            p_game.Device.DrawString(p_buttons[n].text, p_font2,
                Brushes.DarkGray, tx, ty);
        }
    }

    //检查按钮点击
    for (int n = 0; n < p_buttons.Length - 1; n++)
    {
        Rectangle rect = p_buttons[n].rect;
        if (rect.Contains(p_mousePos))
        {
            if (p_mouseBtn == MouseButtons.None && p_oldMouseBtn == MouseButtons.Left)
            {
                p_selection = n;
                if (p_sourceIndex == -1)
                    p_sourceIndex = p_selection;
                else if (p_targetIndex == -1)
                    p_targetIndex = p_selection;
                else
                {
                    p_sourceIndex = p_selection;
                    p_targetIndex = -1;
                }
                break;
            }
        }
    }

    p_game.Device.DrawRectangle(new Pen(Color.Red, 2.0f), rect);
}

string text = "来源: " + p_sourceIndex.ToString() + ", 目标: " +
    p_targetIndex.ToString();
if (p_sourceIndex == p_targetIndex)
    text += " : 相同物品";

if (p_selection != -1 && p_sourceIndex != -1 && p_targetIndex != -1)
{
    if (p_buttons[p_sourceIndex].image == null)
    {
        text += " : 来源为空";
    }
    else if (p_buttons[p_targetIndex].image != null)
    {
        text += " : 目标正在使用";
    }
    else
    {
        text += " : 可以移动!";
        MoveInventoryItem(p_sourceIndex, p_targetIndex);
        p_selection = -1;
    }
}
p_game.Device.DrawString(text, p_font2, Brushes.White,
    p_position.X + 20, p_position.Y + 255);

//绘制装备
for (int n = 0; n < p_inventory.Length - 1; n++)
{
    DrawInventoryItem(n);
}

private void DrawInventoryItem(int index)
{
    string filename = p_inventory[index].InvImageFilename;
    if (filename.Length > 0)
    {
    //尝试避免重复加载图像
    if (p_buttons[index].image == null || p_buttons[index].imagefile != filename)
    {
        p_buttons[index].imagefile = filename;
        p_buttons[index].image = p_game.LoadBitmap(filename);
    }
    GraphicsUnit unit = GraphicsUnit.Pixel;
    RectangleF srcRect = p_buttons[index].image.GetBounds(ref unit);
    RectangleF dstRect = p_buttons[index].rect;
    p_game.Device.DrawImage(p_buttons[index].image, dstRect,
        srcRect, GraphicsUnit.Pixel);
    }
}

private void MoveInventoryItem(int source, int dest)
{
    CopyInventoryItem(ref p_inventory[source], ref p_inventory[dest]);
    p_inventory[source].Name = "";
    p_inventory[source].InvImageFilename = "";
    p_buttons[source].imagefile = "";
    p_buttons[source].image = null;
}

public void CopyInventoryItem(int source, int dest)
{
    CopyInventoryItem(ref p_inventory[source], ref p_inventory[dest]);
}

public void CopyInventoryItem(ref Item srcItem, ref Item dstItem)
{
    dstItem.Name = srcItem.Name;
    dstItem.Description = srcItem.Description;
    dstItem.AttackDie = srcItem.AttackDie;
    dstItem.AttackNumDice = srcItem.AttackNumDice;
    dstItem.Category = srcItem.Category;
    dstItem.Defense = srcItem.Defense;
    dstItem.DropImageFilename = srcItem.DropImageFilename;
    dstItem.InvImageFilename = srcItem.InvImageFilename;
    dstItem.Value = srcItem.Value;
    dstItem.Weight = srcItem.Weight;
    dstItem.STR = srcItem.STR;
}



```
dstItem.DEX = srcItem.DEX;
dstItem.CHA = srcItem.CHA;
dstItem.STA = srcItem.STA;
dstItem.INT = srcItem.INT;
}
}
```

## Player 类

目前 Player 类还比较简单，因为我们为仅用于 Looting 演示项目的玩家游戏状态数据深入探讨有点为时过早，但我想至少向你展示这个类在早期阶段包含的内容，因为它已经在项目中了。这里唯一的内容是 Gold 属性。在最终章节中，这个类将负责跟踪玩家的所有信息，并负责保存和加载游戏。

```
public class Player : Character
{
    private int p_gold;

    public Player(ref Game game) : base(ref game)
    {
        p_gold = 0;
    }

    public int Gold
    {
        get { return p_gold; }
        set { p_gold = value; }
    }

    public override string ToString()
    {
        return base.Name;
    }

    public void LoadGame(string filename) { }
    public void SaveGame(string filename) { }
}
```

## 升级！

这成功完成了物品编辑器和背包系统！我对这些新功能的效果很满意。该编辑器的开发目标与其他编辑器不同，即许多物品存储在单个 XML 文件中，而不是每个物品一个文件。这使得只需在列表中点击每个物品并对其进行修改，就能快速编辑许多物品。由于编辑器会自动保存对物品所做的更改，这工作得相当好。编辑完成后，请务必保存文件。

当我查看背包界面时，我认为它看起来不错，因为那里的代码不多，而且运行良好。但你知道还缺少什么吗？你可以将物品装备到任何装备槽，但它们目前对玩家还没有实际作用。诚然，现在背包系统已经工作，这部分逻辑很简单。本章的重点只是使用编辑器创建物品，并让背包系统显示正确的物品，允许玩家拾取战利品，并让玩家移动物品。好消息是，实现这些功能的代码已经就绪，我们将能够将背包物品修饰符应用到玩家的属性上。

# 第 14 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_405_0.png)

## 填充地下城

本章基于之前在第 8 章“向地下城添加对象”中开发的工作，新的重点是处理包含实心墙壁的地下城关卡的可碰撞结构。关卡编辑器使用了迄今未被利用的地块属性——Data 1、2、3 和 4。这些字段将用于通过前一章介绍的物品编辑器在地下城中放置特定物品。如你所知，每个物品都有一个标识符（ID #）以及名称。我们可以使用其中任何一个字段，在地下城的任何地块位置添加物品。由于每个地块都有这些数据属性，因此无需为物品指定 X,Y 位置，因为它会自动定位在其父地块上方！用于向地下城添加宝藏和可拾取物品的相同技术，也将用于在每个关卡中定位怪物！

从本章开始的代码中，你会注意到更多错误处理代码，用于在继续之前测试以确保内容加载正确。对诸如文件缺失等基本错误进行控制，可以改善玩家体验并让你的游戏更加精良。允许严重崩溃错误弹出会给玩家留下对你游戏的糟糕印象。错误发生本身已经够糟糕了，但能够控制并在游戏本身中报告错误，体现了程序员的尽职尽责——大多数玩家愿意接受这一点，而他们可能无法接受未处理的错误。

以下是我们将要涵盖的内容简要大纲：

- 玩家出生点
- 宝藏缓存
- 怪物出生点

### 玩家出生点

我要解决的第一件事是地下城的入口。到目前为止，在大多数示例中，我们一直使用一个普通的世界地图场景，包含草地和泥土地块，而没有强制实心地块（即墙壁）的碰撞，尽管玩家脚部的碰撞已经可以工作。那么，玩家从哪里开始呢？由于地下城由许多关卡组成，必须有一扇门、一段楼梯或其他类型的传送门对象，允许玩家从一个关卡移动到下一个关卡。从方向上看，第一关的“向下”楼梯应该对应玩家在第二关下方的起始位置，这似乎很直观。但是，并没有要求每个关卡都具有相同的尺寸！我们有可能创建关卡编辑器支持尺寸的 _巨大_ 关卡。

一些游戏设计师（比如你？）可能会非常享受利用那么多空间来创建大型关卡。作为一款演示游戏，我不会花太多精力去设计富有创意和巧妙的关卡设计——我只需要向 _你_ 展示它们是如何工作的，这样 _你_ 就可以为玩家创造富有创意和巧妙的游戏玩法设计！因此，我的示例关卡会小而精，足以让你了解工作原理，而不必假装我的示例游戏是生产质量的，可以说。

> **提示**
> 记住，只要地块与关卡兼容（墙壁 = 墙壁，地板 = 地板，等等），你可以通过简单替换调色板图像来更换地下城关卡使用的美术资源。此处使用的示例美术仅用于展示可能实现的效果！

### 地下城入口

地下城关卡中的玩家出生点应代表通往下一关的 _向上_ 梯子或楼梯，目标应该是找到下一个 _向下_ 的开口以进入下一关。这意味着我们需要在每次都在地下城关卡的特定位置生成玩家——不再使用随机或固定位置！

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_407_0.png)

图 14.1 在关卡文件中创建新的玩家出生标志。

我们将编写一些代码来实现这一点，然后重用该代码来定位关卡中的宝藏和怪物。

请看图 14.1。关卡左上角是一个高亮显示的地块。我选择了一个无意义的地块放在那里，仅用于显示玩家的出生点。在实际游戏中，你会希望添加代表梯子或楼梯的新地块美术资源。你可以使用四个数据字段中的任何一个来表示玩家出生标志。我们将使用 Data 1，即这四个字段中的第一个。但是这里填什么呢？这些字段可以包含文本或数值。如果我们使用文本呢？在这种情况下，你可能会在这里写“ENTRY”；对于退出地块，则写“EXIT。”这似乎比数字或代码更直观，不是吗？这真的只是个人偏好的问题。有些程序员可能更喜欢数字，而另一些人则更喜欢代码或文本。我怀疑设计师会更喜欢文本，因为这样关卡就是自文档化的（我同意这样做的好处！）。归根结底，游戏引擎需要知道要查找什么，因此无论你使用什么作为标识符标志，只要保持一致即可。我将使用 ENTRY 作为玩家的出生点。

那么，说到退出地块，我们真的需要一个吗？其实不需要。游戏中已经内置了一个传送门系统，并且运行良好。因此，要退出关卡，你仍然可以向玩家显示一个向下的梯子，但只需将该地块设置为传送门即可。现在，关于传送门的 X,Y 字段，这些将不再需要，只需要文件名。为什么呢？因为玩家出生点（ENTRY）会在关卡加载后立即生效。如果你的游戏会使用这样的功能，加载关卡并使用这些 X,Y 值将玩家放置在特定位置，这当然是合理的。

### 定位玩家

现在让我们编写一些代码来定位玩家。这意味着必须在定位玩家之前加载关卡。因此，我们将保留现有的玩家（Hero）创建代码，但随后确保在加载关卡并检索“ENTRY”地块后设置玩家的位置。

我所说的玩家实际上是指滚动位置，而不是屏幕上英雄精灵的位置。精灵大部分时间都停留在屏幕中央附近，而关卡像背景一样在下方滚动。必须设置的是滚动位置，玩家精灵位于该特定地块的上方。

我突然想到一件事。如果关卡中任何地方都没有玩家出生标志，会怎样？玩家会怎样？地下城关卡中到处都是墙壁，所以随便选一个固定位置或随机位置是不行的。那直接寻找一个不可碰撞的地块并将玩家定位在那里怎么样？不，我不喜欢处理本应被假设存在的条件。我们决定游戏将使用某个地块数据标志来表示玩家的出生位置，如果缺失，游戏需要显示错误消息并退出，就像精灵文件缺失一样。无论如何，这由你决定，但我将选择错误处理方式。但是，在错误消息中至少说明缺少什么会很有帮助，这样测试关卡的设计师就可以轻松修复它。





### Tip

想要真正给玩家来个下马威吗？把英雄设为骷髅或其他怪物精灵，而所有怪物实际上是英雄精灵，让怪物从地下城深处一路向上，迎向正在下行的潜在英雄！然后洗劫顶部的出生城镇即可获胜！更棒的是，让玩家通过通关游戏来解锁此功能，然后倒着玩！

将滚动条定位到出生瓦片后，关卡将以该瓦片位于屏幕左上角的方式绘制，因此我们需要稍微调整一下。如果可能，最好移动滚动条，使出生点大致位于屏幕中心，前提是出生瓦片不靠近关卡边缘。实现这一点的简单方法是，强制将滚动位置向左和向上各调整半个屏幕（以瓦片为单位）。比如向左12个瓦片，向上9个瓦片？紧接着调用Level.Update()，边界将被强制执行并自动调整。如果出生瓦片不靠近关卡边缘，这行得通；但如果靠近，就会失效，所以这只是一个开始，而非完整解决方案。我们需要在滚动位置更新后，准确找出目标瓦片在屏幕上的位置，然后将玩家精灵移动到那里。

为什么非得这么复杂？

是时候做一个游戏引擎假设了！是的，我们可以编写一个复杂的算法，允许玩家在关卡中的任何位置出生。对宝藏和怪物来说这根本不是问题，因为它们是相对于滚动窗口渲染的，但对于与滚动窗口同步渲染的玩家精灵来说，这就是个问题。

假设如下：出生点必须位于关卡左上角，范围在一屏幕的瓦片之内。

关卡将被设置为0,0位置，玩家精灵将在该瓦片范围内定位，无需处理任何相对定位。玩家精灵不仅仅是相对于滚动位置绘制，它是滚动代码的核心。因此，我们无法轻易操纵它来处理瓦片地图上的任何位置，除非编写大量条件代码。图14.2显示了玩家出生瓦片的位置（注意顶部的网格坐标），而图14.3显示了在该位置生成玩家精灵时的游戏运行情况。以下是一些示例源代码，供你了解基本思路：

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_410_0.png)

Figure 14.2 在编辑器中设置新的出生点。

```csharp
Point target = new Point(0, 0);
bool found = false;
for (int y = 0; y < 128; y++)
{
    if (found) break;
    for (int x = 0; x < 128; x++)
    {
        target = new Point(x-1, y-1);
        Level.tilemapStruct tile = level.getTile(x,y);
        if (tile.data1.ToUpper() == "ENTRY")
        {
            found = true;
            game.Hero.Position = new Point(
            target.X * 32, target.Y * 32-16);
            break;
        }
    }
}
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_411_0.png)

Figure 14.3 运行游戏以查看玩家精灵在正确瓦片上生成。

### Tip

玩家的出生位置（通过在关卡编辑器中将某个瓦片的Data字段设置为"ENTRY"来指定）是一个特殊情况，必须位于关卡左上角（即第一个24×18瓦片屏幕）。玩家精灵是唯一存在这种困难的对象。所有其他对象——金币、宝藏、怪物——都可以放置在任何位置，没有任何问题。

## 强制执行瓦片碰撞

瓦片碰撞已经可以工作，但我们一直忽略了这个属性。要强制执行墙壁和其他不可通过瓦片的碰撞，需要一对变量来跟踪玩家的上一步。当玩家撞上可碰撞瓦片时，精灵会被移回上一步——即使玩家按住移动键，精灵也会停止向该方向移动。

Level类将被修改，以使碰撞处理更加容易，同时，doScrolling()中的旧代码将移至Level.Update()，因为这段代码已经成熟且经过充分测试，从而使移动和滚动条变得有些自动化。在我们常规的doScrolling()函数中，将调用Level.Update()和Level.Draw()，这就足够了。（Level中会有一些额外代码来使一切正常工作——请参阅项目源代码以获取完整列表。）

```csharp
private PointF p_oldScrollPos;
private PointF p_oldPlayerPos;
```

Update()函数现在包含了所有滚动逻辑，并调用了一个新的辅助函数fillScrollBuffer()。

```csharp
public void Update()
{
    int steps = 4;

    p_oldScrollPos = p_scrollPos;
    p_oldPlayerPos = p_game.Hero.Position;

    //up key movement
    if (p_game.keyState.up)
    {
        if (p_game.Hero.Y > 300 - 48)
        {
            //p_oldPlayerPos = p_game.Hero.Position;
            p_game.Hero.Y -= steps;
        }
        else
        {
            //p_oldScrollPos = p_scrollPos;
            p_scrollPos.Y -= steps;
            if (p_scrollPos.Y <= 0)
                p_game.Hero.Y -= steps;
        }
    }
    //down key movement
    else if (p_game.keyState.down)
    {
        if (p_game.Hero.Y < 300 - 48)
        {
            //p_oldPlayerPos = p_game.Hero.Position;
            p_game.Hero.Y += steps;
        }
        else
        {
            //p_oldScrollPos = p_scrollPos;
            p_scrollPos.Y += steps;
            if (p_scrollPos.Y >= (127 - 19) * 32)
                p_game.Hero.Y += steps;
        }
    }
    //left key movement
    else if (p_game.keyState.left)
    {
        if (p_game.Hero.X > 400 - 48)
        {
            //p_oldPlayerPos = p_game.Hero.Position;
            p_game.Hero.X -= steps;
        }
        else
        {
            //p_oldScrollPos = p_scrollPos;
            p_scrollPos.X -= steps;
            if (p_scrollPos.X < 0)
                p_game.Hero.X -= steps;
        }
    }
    //right key movement
    else if (p_game.keyState.right)
    {
        if (p_game.Hero.X < 400 - 48)
        {
            //p_oldPlayerPos = p_game.Hero.Position;
            p_game.Hero.X += steps;
        }
        else
        {
            //p_oldScrollPos = p_scrollPos;
            p_scrollPos.X += steps;
            if (p_scrollPos.X >= (127 - 25) * 32)
                p_game.Hero.X += steps;
        }
    }
    //resolve collidable tile
    Point pos = p_game.Hero.GetCurrentTilePos();
    p_currentTile = GetTile(pos.X, pos.Y);
    p_collidableFlag = p_currentTile.collidable;
    if (p_collidableFlag)
    {
        p_game.Hero.Position = p_oldPlayerPos;
        p_scrollPos = p_oldScrollPos;
    }
    //resolve portal tile
    p_portalFlag = p_currentTile.portal;
    if (p_currentTile.portal)
    {
        p_portalTarget = new Point(p_currentTile.portalX -
            pos.X / 32, p_currentTile.portalY - pos.Y / 32);
    }
    //fill the scroll buffer only when moving
    if (p_scrollPos != p_oldScrollPos)
    {
        p_oldScrollPos = p_scrollPos;
    }
    //validate X range
    if (p_scrollPos.X < 0) p_scrollPos.X = 0;
    if (p_scrollPos.X > (127 - p_windowSize.Width) * p_tileSize)
        p_scrollPos.X = (127 - p_windowSize.Width) * p_tileSize;

    //validate Y range
    if (p_scrollPos.Y < 0) p_scrollPos.Y = 0;
    if (p_scrollPos.Y > (127 - p_windowSize.Height) * p_tileSize)
        p_scrollPos.Y = (127 - p_windowSize.Height) * p_tileSize;

    //calculate sub-tile size
    p_subtile.X = p_scrollPos.X % p_tileSize;
    p_subtile.Y = p_scrollPos.Y % p_tileSize;

    //fill scroll buffer with tiles
    fillScrollBuffer();
}
```

```csharp
private void fillScrollBuffer()
{
    for (int tx = 0; tx < p_windowSize.Width + 1; tx++)
    {
        for (int ty = 0; ty < p_windowSize.Height + 1; ty++)
        {
            int sx = (int)p_scrollPos.X / p_tileSize + tx;
            int sy = (int)p_scrollPos.Y / p_tileSize + ty;
            int tilenum = p_tilemap[sy * 128 + sx].tilenum;
            drawTileNumber(tx, ty, tilenum);
        }
    }
}
```

有了Level类中的这段新代码，玩家将无法再穿过可碰撞瓦片了！终于，地下城爬行游戏开始按预期工作了！为了开始组织项目，我将level变量从Form1移到了game，并将其重命名为World。因此，要使用瓦片滚动条，你会将game.World作为全局变量。新的Form1.doScrolling()函数大大简化了：

```csharp
private void doScrolling()
{
    game.World.Update();
    game.World.Draw(0, 0, 800, 600);
}
```





## 宝藏缓存

用于定位玩家的相同代码将用于向关卡添加宝藏。但是，有一个主要区别：虽然只有一个玩家起始位置，但会有许多宝藏方块（当然，这完全取决于关卡设计师）。

角色编辑器具有物品掉落字段，在上一章中用于展示怪物被杀死时如何掉落战利品。这一事实的一个有趣好处是，我们可以使用角色文件在地牢中掉落随机战利品。你不需要手动将特定战利品物品添加到地牢中的特定方块，而是可以模拟怪物在该位置掉落战利品（仿佛它在战斗中被杀死）。这将为地牢中的常规宝藏掉落增加一些随机性，因为战利品物品有百分比几率被掉落——这将增加一些变化性，提高关卡的可重玩性，进而提高游戏的可重玩性。

## 创建宝藏

全局宝藏列表已移至Game类，以进一步增强其作为真正RPG引擎的地位。以下是新的Treasure变量：

```
public List<DrawableItem> Treasure;
```

虽然在此处定义，但我们仍必须像往常一样在Form_Load中创建该对象，并按照与其他对象的正确顺序：

```
game.Treasure = new List<DrawableItem>();
```

首先，让我们看看如何使用名为DropTreasureItem的简单函数将物品添加到地牢中。你将传递物品对象以及物品将放置的方块的X,Y位置。考虑到这两个相当大的函数，我认为Treasure可能需要在一个全新的类中处理。我正在考虑创建一个新的战斗类来处理这些事情。我们将在下一章（也是最后一章）中看到这一点。

```
public void DropTreasureItem(ref Item itm, int x, int y)
{
    Game.DrawableItem drit;
    drit.item = itm;
    drit.sprite = new Sprite(ref game);
    drit.sprite.Position = new Point(x, y);
    if (drit.item.DropImageFilename == "")
    {
        MessageBox.Show("Error: Item " + drit.item.Name +
            "' image file is invalid.");
        Application.Exit();
    }

    drit.sprite.Image = game.LoadBitmap(drit.item.DropImageFilename);
    drit.sprite.Size = drit.sprite.Image.Size;
    game.Treasure.Add(drit);
}
```

当然，此函数依赖于物品数据库，因此在尝试将任何物品掉落到地牢之前，我们必须先加载物品文件。（我知道，这是基础知识，但我只是想做得周全！）物品数据库也已移至Game中，变量名为items。

```
game.Items = new Items();
if (!game.Items.Load("*.items"))
{
    MessageBox.Show("Error loading items");
    Application.Exit();
}
```

现在，在物品编辑器工具中打开items.item，找到你想要为玩家掉落的物品，例如图14.4所示的小盾牌。我知道它不如，比如说，一根金条那么棒。好吧，没问题，那么请随意去弄一些金条的美术资源，将其添加到物品数据库中，如果你愿意，可以给你的玩家发一百万个！

这个物品被称为“小盾牌”，所以我们将从数据库中获取它并添加到全局宝藏列表中。在这里，我将在错误处理上稍微不一致，只展示基本代码来完成此操作。你会希望添加错误处理，以确保在尝试将物品掉落到地牢之前该物品存在。

```
Item item = game.Items.getItem("Small Shield");
DropTreasureItem(ref item, 10*32, 1*32);
```

图14.5显示盾牌出现在我们预期的地牢位置！（注意玩家的方块位置。）拾取盾牌（使用空格键）会将其添加到背包中，可以使用I键打开背包。这些代码自第13章开发以来没有任何更改。（参见图14.6。）源代码在某个时刻能如此协同工作，难道不神奇吗？当

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_418_0.png)

图14.4 让我们找到一个好的物品在地牢中掉落。

当这些功能开始严肃地结合在一起，游戏引擎开始成形时，我们将花费更少的时间在困难的源代码上，而花更多的时间在设计游戏性上。

## 掉落战利品式宝藏

我们有来自第13章的一个非常棒的函数可用，名为DropLoot()，所以让我们尝试一下，而不需要实际向关卡添加怪物（我们会让玩家精灵短暂休息一下）。首先，有必要回顾一下该函数：

```
public void DropLoot(ref Character srcMonster)
{
    int count = 0;
    int rad = 64;
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_419_0.png)

图14.5 盾牌神奇地出现在地牢的方块10,1处。

```
// any gold to drop?
Item itm = new Item();
int gold = game.Random(srcMonster.DropGoldMin, srcMonster.DropGoldMax);
itm.Name = "gold";
itm.DropImageFilename = "gold.png";
itm.InvImageFilename = "gold.png";
itm.Value = gold;
Point p = new Point(0, 0);
p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
DropTreasureItem(ref itm, p.X, p.Y);

// any items to drop?
if (srcMonster.DropNum1 > 0 && srcMonster.DropItem1 != "")
{
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_420_0.png)

图14.6 物品已添加到玩家的背包中。

```
    count = game.Random(1, srcMonster.DropNum1);
    for (int n = 1; n < count; n++)
    {
        //25% chance for drop
        if (game.Random(100) < 25)
        {
            itm = game.Items.getItem(srcMonster.DropItem1);
            p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
            p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
            DropTreasureItem(ref itm, p.X, p.Y);
        }
    }

    if (srcMonster.DropNum2 > 0 && srcMonster.DropItem2 != "")
    {
        count = game.Random(1, srcMonster.DropNum2);
        for (int n = 1; n < count; n++)
        {
            //25% chance for drop
            if (game.Random(100) < 25)
            {
                itm = game.Items.getItem(srcMonster.DropItem2);
                p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
                p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
                DropTreasureItem(ref itm, p.X, p.Y);
            }
        }

        if (srcMonster.DropNum3 > 0 && srcMonster.DropItem3 != "")
        {
            count = game.Random(1, srcMonster.DropNum3);
            for (int n = 1; n < count; n++)
            {
                //25% chance for drop
                if (game.Random(100) < 25)
                {
                    itm = game.Items.getItem(srcMonster.DropItem3);
                    p.X = (int)srcMonster.X + game.Random(rad) - rad / 2;
                    p.Y = (int)srcMonster.Y + game.Random(rad) - rad / 2;
                    DropTreasureItem(ref itm, p.X, p.Y);
                }
            }
        }
    }
}
```

启动角色编辑器工具，创建一个仅用于物品掉落的新假怪物。你可以使用此工具创建任意数量的自定义物品掉落。我创建了一个名为“虚拟掉落1”的，如图14.7所示。动画在这里对我们来说无关紧要，但仍必须填入有效图像，因为.char文件加载器需要它。

```
Character loot = new Character(ref game);
if (!loot.Load("dummydrop1.char"))
{
    MessageBox.Show("Error loading loot file");
    Application.Exit();
}
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_422_0.png)

图14.7 用于掉落战利品的虚拟角色。

```
loot.Position = new Point(8*32,2*32);
DropLoot(ref loot);
```

图14.8显示游戏正在运行，金币掉落在预期的位置（方块8,2）。没有出现的是“手斧”物品，但这是可以预料的，因为物品仅随机掉落，而金币总是会掉落。

## 设计宝藏掉落

将宝藏物品添加到地牢的最后一种方法是直接在关卡编辑器中完成——或者更具体地说，使用方块属性字段。我们已经看到如何使用Data1字段设置玩家的生成方块。可以编写类似的代码来查找物品掉落代码。在这种情况下，有一些决定需要做出



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_423_0.png)

## 图 14.8

黄金已像怪物战利品一样添加到地牢中。

必须做出（设计师和程序员之间合作，如果不止一个人在开发游戏）：地牢关卡中的物品将如何识别？物品名称只是添加到 `Data1`，还是物品编号，或某种代码？

这完全取决于你，但我会给你一些关于只用 *一种* 方法的指南。我们已经知道物品在关卡中的位置，因为它会直接添加到它所属的瓷砖上方。所以，我们只需要物品名称。我甚至不确定是否需要数量！我们是否想添加像 50 枚魔法戒指或斧头这样的东西？不，我不这么认为！如果你想，可以使用其他数据字段之一来表示数量，这没什么大不了的。我将使用代码词“ITEM”，表示物品应该掉落在该瓷砖位置。`Data2` 字段将包含物品名称。参见图 14.9。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_424_0.png)

图 14.9 一个“长弓”物品已添加到地牢瓷砖中。

根据瓷砖属性自动向地牢添加物品，为游戏引擎增加了巨大的设计能力！搜索“ITEM”标志并将关联物品添加到地牢的代码将与用于定位玩家的代码类似。但与在找到第一个物品时中断（如玩家生成瓷砖所做的那样）不同，此代码需要继续运行并扫描整个关卡的瓷砖记录。参见图 14.10。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_425_0.png)

## 图 14.10

通过关卡数据自动向地牢添加物品。

```
for (int y = 0; y < 128; y++)
{
    for (int x = 0; x < 128; x++)
    {
        Item it = null;
        Level.tilemapStruct tile = game.World.getTile(x, y);
        if (tile.data1.ToUpper() == "ITEM" && tile.data2 != "")
        {
            it = game.Items.getItem(tile.data2);
            DropTreasureItem(ref it, x*32, y*32);
        }
    }
}
```

> **提示**
> 
> 某些物品艺术作品显然对于地牢来说太大了。将掉落图像缩小到与地牢更好对应的可管理尺寸是件容易的事，但你可能不想更改背包图像，因为背包使用固定图标尺寸。即便如此，它仍然可以与较小的图像一起工作，所以这完全取决于你。

## 怪物生成点

地牢爬行者现在拥有我们在生成点定位玩家，以及在任何所需瓷砖添加物品和黄金所需的所有代码。所有这些代码只会让向关卡添加怪物变得更加容易。与物品一样，我们可以一次手动添加一个怪物，或使用瓷砖数据字段。后者绝对是首选，因为这样设计师就可以在不深入任何代码的情况下创建关卡！

## 提示

本章示例中没有战斗，怪物也不会移动。重点只是演示如何在关卡内定位事物。

## 添加怪物

首先，我们将看到如何在代码中手动添加单个怪物。此示例仅创建一个小数组，最初可容纳 10 个怪物。

```
monsters = new Character[10];
monsters[0] = new Character(ref game);
monsters[0].Load("zombie.char");
monsters[0].Position = new PointF(1 * 32, 4 * 32);
```

战斗目前不是优先事项，因此战斗代码已从 doMonsters() 函数中移除。别担心，它将在下一章中回归。图 14.11 显示一个僵尸已添加到瓷砖位置 2,5 的地牢中。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_427_0.png)

图 14.11
一个僵尸！Uhhhhnnn！大脑！

```
private void doMonsters()
{
    PointF relativePos;
    PointF heroCenter;
    PointF monsterCenter;
    heroCenter = game.Hero.CenterPos;
    for (int n = 0; n < monsters.Length; n++)
    {
        if (monsters[n] != null)
        {
            //is monster in view?
            if (monsters[n].X > game.World.ScrollPos.X &&
                monsters[n].X < game.World.ScrollPos.X + 23 * 32 &&
                monsters[n].Y > game.World.ScrollPos.Y &&
                monsters[n].Y < game.World.ScrollPos.Y + 17 * 32)
            {
                //get relative position on screen
                relativePos = new PointF(
                    Math.Abs(game.World.ScrollPos.X - monsters[n].X),
                    Math.Abs(game.World.ScrollPos.Y - monsters[n].Y));

                //get center
                monsterCenter = relativePos;
                monsterCenter.X += monsters[n].GetSprite.Width / 2;
                monsterCenter.Y += monsters[n].GetSprite.Height / 2;

                //draw the monster sprite
                monsters[n].Draw(relativePos);
            }
        }
    }
}
```

### 按设计添加怪物

那太简单了。接下来，我们将使用瓷砖数据添加怪物。怪物的数据字段标志应该叫什么？哦，我不知道，叫“MONSTER”怎么样？现在，为了添加怪物，我们需要知道的第二个数据是 .char 文件。对于示例，我只是使用 zombie.char，但请随意使用任何你想要的文件。当然，对于精美的游戏，怪物将被选择性地添加到特定房间和位置（通常是为了守护宝藏！）。图 14.12 显示编辑器中输入了一堆怪物瓷砖数据。这对我们的玩家来说不太妙。幸运的是，在这个禁用的示例中，怪物不知道如何移动。

这将是一个有限示例，仅支持 10 个怪物，因此如果你编辑关卡文件并使每个瓷砖都成为怪物生成点，它就不会工作。不要那样做。你可能会引发僵尸末日。别逼我把末日处理程序写进代码里！图 14.13 显示我们英勇但害怕的玩家角色面对一群怪物。他真的需要像样的装备。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_428_0.png)

图 14.12 向关卡添加一堆僵尸标志。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_429_0.png)

图 14.13
呃，能帮个忙吗？（如果不麻烦的话！）

```
int count = 0;
for (int y = 0; y < 128; y++)
{
    for (int x = 0; x < 128; x++)
    {
        Level.tilemapStruct tile = game.World.getTile(x, y);
        if (tile.data1.ToUpper() == "MONSTER" && tile.data2 != "-")
        {
            monsters[count] = new Character(ref game);
            monsters[count].Load(tile.data2);
            monsters[count].Position = new PointF((x-1) * 32, (y-1) * 32);
            count++;
        }
    }
}
```

```
} )
}
```

## 升级！

我们有一个自定义关卡编辑器和一个与之通信的引擎。还有什么可说的？难的部分已经完成。我们现在要做的就是进行改进，将一些东西连接起来，并添加故事、标题屏幕等等。最后一章将这些东西收尾。

# 第 15 章

## 世界深处

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_431_0.png)

> “保持警惕。世界深处有比兽人更古老、更肮脏的东西。”
> 
> ——甘道夫，《魔戒首部曲：护戒使者》，J.R.R. 托尔金

本章介绍了几个重要概念，将为地牢爬行者引擎提供急需的完善。我的目标是让你尽可能轻松地创建自己的 RPG，通过在示例中提供足够的信息来展示事物的工作原理，但又不深入到游戏玩法以至于难以理解示例游戏的工作原理。我绝不会称这是一个完整的游戏；它是一个 RPG 引擎。游戏玩法由你决定！涵盖的主题包括视线（LOS）对象可见性算法；一个照亮玩家附近区域的灯笼；角色生成；以及 Lua 脚本支持。最终示例包括这些功能及更多，包括加载和保存游戏以及基础怪物 AI。在此过程中，许多小但重要的改进已对类（尤其是 Game 类）进行了修改，以适应引擎的这些新要求。所有编辑器都位于本章资源文件（www.courselptr.com/downloads）中游戏的运行时文件夹中，以便轻松访问，因此如果你想对游戏进行更改，只需启动编辑器并开始编辑。你拥有构建自己游戏所需的所有工具，我们将在最后一章中简要介绍几个新工具。

以下是我们将要涵盖内容的快速摘要：



- 视线
- 火把照明半径
- 滚动优化
- Lua 脚本语言
- 收尾工作

## 深入探讨

地下城爬行器引擎的一切都开始真正成形了。现在我们可以在代码中或通过关卡编辑器数据添加宝藏、物品和怪物。怪物还不够聪明，但它们只需要一些人工智能代码来让它们移动和攻击，这将在最后一章中处理。有一个大问题我想要解决，因为这是这个类型的常见要素——视线。

一个非常复杂的游戏引擎会隐藏所有不在玩家视线范围内的东西。我们可以创建一个节点搜索系统来确定物体或怪物是否对玩家可见，然后如果它们在墙后或拐角处就将它们隐藏。但是，我一直在思考一种更简单的处理视线的方法。嗯，简单是一个相对的术语；我认为简单的东西，你可能很难理解，反之亦然！你怎么判断某物在视野中？嗯，处理这个问题的唯一实际方法是使用可碰撞属性，因为我们没有其他方法来识别墙壁或障碍物。可碰撞属性可以用于小雕像或喷水池或你可以看穿但无法穿过的坚固物体，所以可碰撞属性存在潜在问题，但总的来说——对于我们的游戏——可碰撞属性实际上只用于无法通过的墙壁瓷砖。

## 视线（射线投射）

我们的代码已经检查对象是否应该在当前滚动视口中绘制。但是，即使一个或多个墙壁将物体或怪物与玩家精灵分隔开，它们仍然会被绘制！如果物体只有在没有任何东西阻挡你的视线时才出现，那不是太棒了吗？这将对游戏玩法产生巨大影响，增加可重玩性，而且简单地说，会让游戏更吓人！

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_433_0.png)

**图 15.1**
使用 Bresenham 算法通过瓷砖绘制线条。

如何计算视线？好问题！很久以前，一位名叫 Bresenham 的计算机科学家发明了一种历史悠久的算法，他找到了一种在计算机屏幕上快速绘制线条的方法。在 Bresenham 之前，程序员使用三角函数来绘制线条，但 Bresenham 线条使用 if 语句和计数器，因此速度快得多。（参见图 15.1。）将玩家位置视为起点，将目标对象位置视为终点，并使用整数瓷砖为每个像素计算连接它们的线上的点。“线”中要计算的步骤只有几个。在每个步骤中，我们检查瓷砖是否可碰撞，如果有任何瓷砖可碰撞，那么我们知道该对象对玩家不可见。

这种技术更广为人知地称为射线投射。

还有一种可能的方法。我们可以模拟从玩家向怪物发射一颗直线子弹，并实际每次移动几个像素。当理论上的子弹移动时，我们在每个步骤中找出它位于哪个瓷砖上，查看该瓷砖的 `collidable` 属性，并以同样的方式处理结果。这避免了 Bresenham 算法，只用一个简单的方向计算来替代，并且从瓷砖中心开始，该步骤一次可以跳过一个完整瓷砖的像素（32）。这种第二种解决方案的问题在于，虽然 *更简单*，但启动过程计算量大——你必须使用正弦和余弦计算从玩家到怪物的 *角度*，结果以 X 和 Y 速度值的形式给出。

### 注

有关 Bresenham 线算法的详细描述，包括历史细节，请查看这篇维基百科文章：http://en.wikipedia.org/wiki/Bresenham's_line_algorithm。

对于工作示例，任何类型的对象都可以，所以我删除了所有非必要的内容，只保留了足够的游戏内容，使得宝藏物品在玩家走动时可见，但无法拾取。这里有一个函数 `objectsVisibleLOS()`，它在计算玩家与任何其他瓷砖位置之间的 Bresenham 线时，将瓷砖图作为像素处理。

`objectsVisibleLOS()` 函数是自包含的，会自动计算玩家的瓷砖位置，只需要一个参数——屏幕上的 *相对* 位置（以像素坐标表示）。由于视口外的对象无论如何都会被剔除，因此只需要测试视口内的对象的视线。视线演示项目展示了该技术，如图 15.2 所示。

```
private bool objectsVisibleLOS(PointF target)
{
    //get player's tile position
    Point p0 = new Point((int)game.Hero.FootPos.X-8,
        (int)game.Hero.FootPos.Y);
    Point line0 = p0;

    //get target tile position
    Point p1 = new Point((int)target.X, (int)target.Y);
    Point line1 = p1;

    //begin calculating line
    bool steep = Math.Abs(p1.Y - p0.Y) > Math.Abs(p1.X - p0.X);
    if (steep)
    {
        //swap points due to steep slope
        Point tmpPoint = new Point(p0.X,p0.Y);
        p0 = new Point(tmpPoint.Y, tmpPoint.X);
    }

    tmpPoint = p1;
    p1 = new Point(tmpPoint.Y, tmpPoint.X);

    int deltaX = (int)Math.Abs(p1.X - p0.X);
    int deltaY = (int)Math.Abs(p1.Y - p0.Y);
    int error = 0;
    int deltaError = deltaY;
    int yStep = 0, xStep = 0;
    int x = p0.X, y = p0.Y;

    if (p0.Y < p1.Y) yStep = 4;
    else yStep = -4;

    if (p0.X < p1.X) xStep = 4;
    else xStep = -4;

    int tmpX = 0, tmpY = 0;

    while (x != p1.X)
    {
        x += xStep;
        error += deltaError;

        //move one along on the Y axis
        if ((2*error) > deltaX)
        {
            y += yStep;
            error -= deltaX;
        }

        //flip the coords if steep
        if (steep)
        {
            tmpX = y;
            tmpY = x;
        }
        else
        {
            tmpX = x;
            tmpY = y;
        }

        //make sure coords are legal
        if (tmpX >= 0 && tmpX < 1280 && tmpY >= 0 && tmpY < 1280 )
        {
            //is this a collidable tile?
            Level.tilemapStruct ts = game.World.getTile(tmpX/32, tmpY/32);
            if (ts.collidable) return false;
            else
            {
                //draw this step of path toward target
                game.Device.DrawRectangle(Pens.Azure, tmpX + 14,
                    tmpY + 14, 4, 4);
            }
        }
    }
    else
    {
        // not legal coords
        return false;
    }
    return true;
}
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_435_0.png)

**图 15.2**
视线（LOS）射线投射用于隐藏不应对玩家可见的物体。

图 15.3 显示了演示的另一个视图，玩家位于四个隔间房间的中心，使得无法看到里面有什么（每个房间里有一个物品）。请注意，视线射线在到达可碰撞瓷砖时终止，而没有障碍物的射线则继续延伸到目标物品。这不是一个 100% 万无一失的算法。有些情况下，物体会在不应该可见时可见，因为算法很快，有时射线的点会落在瓷砖之间。一种改进方法是使用玩家的灯笼半径 *和* 瓷砖投射视线算法来隐藏被阻挡或超出玩家观看范围的物体。这是我推荐使用的技术，同时使用两者，而不是仅使用视线。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_437_0.png)

**图 15.3**
由于 LOS，放置在隔间房间内的物品不可见。

## 火把照明半径

拥有视线剔除相对于仅绘制视口内所有内容来说，是提高游戏真实感的一大改进。这与绘制关卡的另一种新技术——火把照明半径——相结合，将让玩家真切感觉自己正在穿过一个黑暗、潮湿、寒冷的地牢。由于视线导致只绘制视野内的物体，我们可以利用这个额外效果，使玩家的体验完美契合这个类型。不用说，地牢天花板上不会自带卤素灯——真正的地下隧道和房间系统会漆黑一片，玩家必须拿着火把——这无法避免。我不太喜欢微管理，所以我直接给玩家一个永久火把，但有些游戏设计师足够残忍，会让火把烧尽！

关键在于使用半径值，突出显示玩家周围一定范围内的所有瓷砖。该范围内的所有瓷砖正常绘制，而其他所有瓷砖都带有一定程度的黑暗（也许是 50% 白色）绘制。GDI+ 有一个我们可以使用的功能，可以将玩家光照半径之外的一些瓷砖绘制得更暗。通过使用 ImageAttributes，可以设置伽马级别来增加或降低图像的光照。然而，在测试中，这被证明对于游戏来说太慢了，导致性能显著下降（因为图像的实际像素正在被操纵）。相反，我们只能操纵美术资源。如果你对 ImageAttributes 方法感兴趣——别感兴趣。在实践中，任何你可以轻松用美术资源完成的事情，都远比试图在代码中实现要好。尽量保持代码尽可能简单直接，不要有各种条件和选项，而是对美术资源提出一些要求，以获得更好的结果。

火把光照演示如图 15.4 所示。首先也是最明显的问题是，照亮区域呈方形（实际上应该是圆形）。这个演示的第二个问题是，墙壁后面的区域看起来也被照亮了，尽管灯笼不应该穿透墙壁。它



![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_439_0.png)

图 15.4
在玩家周围点亮一小块区域以模拟灯笼。

看来我们需要将灯笼代码与用于对象可见性以及照明的射线投射视线代码结合起来。这个问题的好处，虽然听起来可能很奇怪，是我们拥有进行任何想要的更改所需的所有代码——无论是对象可见性还是玩家周围的照明。

你打算如何解决它？这些问题对你自己的游戏设计目标重要吗？我只能给你工具，但你必须自己做游戏！这些示例旨在教授概念，而不是创造有趣的游戏体验。所以，在创建你自己的地下城爬行游戏时，请以创造性的方式使用这些概念和我与你分享的代码！

深色图块集只是普通 palette.bmp 图像的副本，亮度调低后另存为新文件 palette_dark.bmp。必须对 Level 类进行一些更改才能使其工作。需要另一个 Bitmap 变量来处理深色图块：

```
private Bitmap p_bmpTilesDark;
```

loadPalette() 函数已修改为需要两个调色板文件名：

```
public bool loadPalette(string lightTiles, string darkTiles, int columns)
{
    p_columns = columns;
    try {
        p_bmpTiles = new Bitmap(lightTiles);
        p_bmpTilesDark = new Bitmap(darkTiles);
        fillScrollBuffer();
    }
    catch (Exception) { return false; }
    return true;
}
```

fillScrollBuffer() 函数绘制表示当前滚动缓冲区的图块。仅当玩家移动一个完整图块宽度或高度（32 像素）时才会调用此函数，此时必须使用新滚动位置的图块重新填充缓冲区。此函数反过来调用一个名为 drawTileNumber() 的帮助程序，以实际执行图块图像的物理绘制。自 Level 类最初创建以来，此函数未发生更改。

```
private void fillScrollBuffer()
{
    Point currentTile = new Point((int)p_scrollPos.X / p_tileSize,
                                  (int)p_scrollPos.Y / p_tileSize);

    for (int tx = 0; tx < p_windowSize.Width + 1; tx++)
    {
        for (int ty = 0; ty < p_windowSize.Height + 1; ty++)
        {
            int rx = currentTile.X + tx;
            int ry = currentTile.Y + ty;
            int tilenum = p_tilemap[ry * 128 + rx].tilenum;

            Point playerPos = p_game.Hero.GetCurrentTilePos();
            if ((Math.Abs(rx - (playerTile.X + currentTile.X)) <= 3) &&
                (Math.Abs(ry - (playerTile.Y + currentTile.Y)) <= 3))
            {
                //draw tile using light tileset
                drawTileNumber(ref p_bmpTiles, tx, ty, tilenum);
            }
            else
            {
                //draw tile using dark tileset
                drawTileNumber(ref p_bmpTilesDark, tx, ty, tilenum);
            }
        }
    }
}
```

可以采用更复杂的照明形式，例如使用最近开发的视线代码的改编版本，使光照范围在碰到墙壁时停止。如果你想让自己的游戏看起来更逼真，可以尝试这样做。在简单的实验中，我发现绘制较亮图块时查找碰撞图块相当容易。创造性编码可以产生有趣的特效，例如手电筒式光照或玩家行走时来回摆动的灯光。

## 滚动器优化

现在内置于 Level 类中的滚动器引擎尚未优化。在我们努力让滚动关卡移动和绘制的过程中，未考虑性能。但是，有一个内置功能可以优化滚动器，这将使帧率提高至少 10 倍。目前，fillScrollBuffer() 函数在玩家移动时 *任何时候* 都会被调用——即使只移动一个像素。这效率极低。但是，再次强调，重要的是先让游戏 *运行* 起来，然后再担心性能问题。现在就是时候了！通过向图块渲染器添加伽马光照修改，引擎在保持稳定帧率方面面临额外压力。通过基于滚动缓冲区图像对滚动器进行一些修改，游戏循环将运行得快得多！

为了加快游戏速度，我们可能首先要重新审视 doUpdate() 和 doScrolling() 函数。Level.Update() 包含用户输入代码，因此我们需要滚动器继续像以前一样运行，以保持玩家移动的一致性。但是问题是，Level.Update() 还包含引擎级滚动缓冲区代码。我们可以将滚动缓冲区代码与玩家移动代码分离，以便在引擎的更快部分运行（在受时间限制的用户输入循环之外）。然而，我们必须小心做这样的更改，因为游戏的各个部分现在高度互连；分离任何一部分或更改其行为可能会影响其他系统。

另一项可能的优化是针对滚动缓冲区代码。如你所记得，滚动缓冲区在边缘周围比屏幕大一个完整图块（32 像素）。然后，滚动缓冲区会沿玩家移动的任何方向移动，直到移动了 32 像素，此时必须重新填充滚动缓冲区。理论上是这样！但实际上，情况并非如此——滚动缓冲区在玩家每走一步时都会被重新填充！这里可以立即获得 10-20 倍的性能提升。

打开 Level.Update() 函数，在底部附近有一个以以下内容开头的代码块：

```
//fill the scroll buffer only when moving
if (p_scrollPos != _oldScrollPos || p_game.Hero.Position != p_oldPlayerPos)
```

该代码块底部有一个对 fillScrollBuffer() 的调用。优化就在这里！你能想出来吗？公平地说，游戏目前运行正常；这是一项重要但非必要的修改。如果你需要帮助，可以来我的论坛与其他人讨论——也许你会是第一个想出来的人？（www.jharbour.com/forum）。

### 提示

作为奖励，我将把一本免费书籍送给第一个在此优化方案下发布解决方案的人！

## LUA 脚本语言

脚本是一门看似应属于第二部分“构建地下城”的主题，因为它是核心引擎级功能。但是，直到为地下城爬行引擎构建了所有类之前，我们确实无法对脚本语言做任何事情——脚本语言必然必须基于游戏源代码中现有的功能。如果引擎支持游戏功能，脚本语言可以用来创建几乎整个游戏，但到目前为止，我们还没有足够的可用示例来利用脚本。此处选择的脚本语言是 Lua，将简要介绍 Lua，并附上将 Lua 脚本与游戏引擎绑定的代码。

当你将这种数据驱动游戏引擎提供的多功能性与自定义关卡编辑器相结合时，你已经拥有制作出色游戏的绝佳组合。但是，当你加入脚本支持时，事情变得 *更加* 有趣！在游戏和编辑器方面，我们已经进步到这样的地步：当然，我们可以凭借现有的优秀工具和代码应付过去，但我希望通过添加脚本支持来进一步提升酷炫程度。

首先，让我声明一件事：是的，脚本很酷，为游戏项目增添了惊人的力量，但要使其有效工作需要付出大量额外努力。

酷炫之处在于，我们可以从 Lua 脚本文件中调用 C# 函数！同样，我们可以从 C# 代码中调用 Lua 函数——解释型 Lua 函数！但是 Lua 源代码文件中的所有全局变量怎么办？当加载脚本文件时，这些变量会由 Lua 引擎自动处理。我不会深入讲解 Lua 语言的完整教程，因为我没有时间或空间。相反，我们将直接使用它，你会通过观察它的使用来了解脚本语言有多有用。

### 提示

> Lua 有一个非常大的缺点：一旦你“见识到了光明”，你可能再也不会回头使用 Basic 或 C# 等编译型语言纯粹编写游戏了！Lua 非常迷人，以至于你会纳闷，在发现它之前，你究竟是怎么完成任何事情的！

### 安装 Lua

为我们的 C# 代码添加 Lua 支持的关键是一个名为 LuaInterface 的开源项目，托管在 LuaForge 网站上：http://luaforge.net/projects/luainterface/。LuaInterface 的源代码存放在 Google Code Subversion (SVN) 仓库中：http://code.google.com/p/luainterface，支持 Visual C# 2008。我已随本章附带了一个项目，其中包含可直接使用的预编译版 LuaInterface。





## 定义

Lua 是葡萄牙语中“月亮”的意思。官方拼写是 LUA，全大写，但我更喜欢不全大写拼写，因为这会让读者误以为它是缩写而不是单词。

## 安装 LuaInterface

编译 LuaInterface 项目后，你会得到一个名为 LuaInterface.dll 的文件，其中包含该项目的 .NET 程序集。你还需要 Lua 运行时库文件 lua51.dll。将 LuaInterface.dll 和 lua51.dll 复制到任何需要 Lua 支持的项目中，即可完成设置。（另请注意，这些文件必须始终随你的游戏一起分发。）无论你是自己编译的还是从章节资源文件中复制的，都要创建一个新的 C# 项目。然后，打开“项目”菜单并选择“添加引用”。找到 LuaInterface.dll 文件并选择它，如图 15.5 所示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_444_0.png)

图 15.5 将 LuaInterface.dll 文件添加到项目中。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_445_0.png)

图 15.6 本项目中引用的组件列表。

项目看起来似乎没有任何变化。要验证组件是否已添加，打开“项目” > “属性”，并切换到“引用”选项卡，你应该能在项目可用的其他组件中看到该组件。参见图 15.6。

## 测试 LuaInterface

下面是我们的第一个简短示例程序，用于加载 Lua 脚本文件。该程序的窗体包含一个 TextBox 控件，用作简单的控制台，用于打印来自 Lua 脚本和我们的 Basic 代码的文本。图 15.7 显示了程序的运行结果。

```csharp
public partial class Form1 : Form
{
    private TextBox textBox1;
    public Lua lua;

    public Form1()
    {
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_446_0.png)

图 15.7 我们现在为游戏拥有了 Lua 脚本语言支持。

```csharp
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            this.Text = "Lua Script Demo";
            textBox1 = new TextBox();
            textBox1.Dock = DockStyle.Fill;
            textBox1.Multiline = true;
            textBox1.Font = new Font("System", 14, FontStyle.Regular);
            this.Controls.Add(textBox1);

            //create lua object
            lua = new Lua();

            //link a C# function to Lua
            lua.RegisterFunction("DoPrint", this, this.GetType().
                GetMethod("DoPrint"));

            //load lua script file
            lua.DoFile("script.lua");

            //get globals from lua
            string name = lua.GetString("name");
            double age = lua.GetNumber("age");

DoPrint("name = " + name);
DoPrint("age = " + age.ToString());
}

//this function is visible to Lua script
public void DoPrint(string text)
{
    textBox1.Text += text + "\r\n";
}
}
```

## 提示

LuaInterface.dll 需要 .NET Framework 2.0，而不是 3.5 等后续版本。如果你使用的是 Visual C# 2010，它将默认使用后续版本的 .NET Framework。要使 LuaInterface 与你的 Visual C# 2010 项目配合使用，你可能需要切换到 .NET Framework 2.0（可通过“项目属性”完成）。你还可能需要手动将目标从“任何 CPU”设置为“x86”，以便 Lua 库能与 Visual C# 2010 配合使用。

首先，创建 TextBox 控件并将其添加到窗体，Multiline 属性设置为 true，以便控件像画布而不是输入字段一样工作。

接下来，创建 LuaInterface.Lua 对象。然后使用名为 lua 的该对象来注册一个名为 DoPrint() 的 C# 函数（注意，它必须声明为 public 作用域，Lua 才能看到它）。接着，调用 lua.DoFile() 来加载 script.lua 文件中的脚本代码。该文件必须位于编译时生成可执行文件的 \bin\Debug 文件夹中。因此，我们可以将脚本文件视为任何游戏资源文件，相当于位图文件或音频文件。

调用 DoFile() 时，它不仅打开脚本文件，还执行代码。这是打开脚本文件的两种方式之一。第二种方法是使用 LoadFile() 代替，它只是将脚本加载到内存中，注册函数和全局变量，但尚未开始执行语句。

脚本加载并运行后，我们就可以访问 lua 对象来从 lua 对象中检索全局变量，以及调用脚本代码中的函数。在此示例中，我们只获取两个全局变量（name 和 age）并打印它们的值。这表明 Lua 可以看到我们的 Basic 函数并调用它，并且我们可以访问全局变量，这是最重要的事情！

以下是本项目的 script.lua 文件：

```
--This is my first Lua Script!
--create some globals
name = "Rich Golden"
age = 24
--call a function in the program
DoPrint('Welcome to . . . VERSION')
```

script.lua 文件的最后一行调用 DoPrint()，它不是 Lua 函数；它是我们 C# 程序中的一个函数！一旦使用 RegisterFunction() 将函数注册到 Lua，它就对脚本代码可见了。

## 提示

你是否注意到脚本文件最后一行中那个看起来奇怪的点对？双点号是 Lua 中合并字符串的方法（也称为连接）。

## 与 Lua 共享瓦片数据

既然我们在项目中建立了 Lua 连接，就应该让 Lua 访问游戏引擎。我希望能够通过函数调用将游戏世界滚动到任何位置，以及读取瓦片地图上任何瓦片的数据，包括玩家当前位置下方的瓦片，原因显而易见。完成这些操作后，就可以通过关卡编辑器向瓦片地图添加 Lua 函数了。到那时，游戏引擎对游戏代码的影响就会减小。引擎中的任何变量都可以作为全局变量发送到 Lua 代码，反之亦然！这种合作水平加上 Lua 脚本的运行时解释，使其成为游戏中极其宝贵的补充。

## 提示

如果出现下面所示的不寻常运行时错误，通常意味着程序找不到 lua51.dll 文件，而该文件是 LuaInterface.dll 的依赖项。请确保两个 dll 文件都位于项目的 .\bin\Debug 文件夹中。

> 类型为 'System.InvalidOperationException' 的未经处理的异常在 Lua Script Demo.exe 中发生。其他信息：创建窗体时出错。有关详细信息，请参见 Exception.InnerException。错误是：无法加载文件或程序集 'lua51, Version=0.0.0.0, Culture=neutral, PublicKeyToken=e1f1b15b02227b8a' 或其依赖项之一。系统找不到指定的文件。

## 将脚本纳入引擎

地牢爬行者源代码的好处在于，所有“大块”都在 Form1_Load() 中初始化的类中。此外，所有实际工作都在 doUpdate() 函数中完成，该函数调用 doScrolling()、doMonsters()、doHero() 等。这是构建游戏的一种非常干净的方式，因为可以轻松向其中添加新内容，并且可以一目了然地看到游戏中发生的情况，而无需在数百行代码中艰难查找，这些代码会使这些主函数变得混乱。这种代码结构还使得可以用 Lua 脚本化其中的大部分内容。

为了让脚本有东西可操作，我们需要调用脚本文件中的一个函数。打开脚本时，如果没有函数，则它只是被解析，不会再进行更多处理。你可以继续使用脚本全局变量，但除非你从 C# 游戏代码告诉它做某事，否则脚本中不会有任何工作发生。在我们的 Form1_Load() 源代码中，有一个名为 doUpdate() 的函数，它执行计时、调用所有更新函数、在屏幕上显示信息等——换句话说，这是我们的干活函数，游戏的核心循环。我们将把 Lua 更新与其他“do”函数一起插入到游戏循环中。

## 提示

> script.lua 文件必须位于 \bin\Debug 文件夹中，就像位图文件和其他资源一样。

游戏的所有组件都可以通过脚本函数选择性加载，并且脚本几乎完全控制默认 C# 代码（在 Form1_Load() 和 doUpdate()）中发生的情况。让我们简要回顾一下可用的属性。请注意，大多数属性都是只读属性。对它们进行更改不会影响游戏，因为它们只是旨在向脚本提供信息。例外是 Scroll1X 和 Scroll1Y，它们既发送到脚本，也从脚本发送回 C#，因此你可以使用这些属性更改玩家在世界中的当前位置。打开最终项目以查看这些脚本函数的实际效果。

- WindowTitle
- Scroll1X





- Scrollly
- PortalFlag
- CollidableFlag
- Health
- HP
- QuestNumber
- QuestSummary
- QuestCompleteFlag
- MessageResult

Here are the functions available to our Lua script, which are tied in to the C# code.

- LoadLevel()
- LoadItems()
- LoadQuests()
- LoadHero()
- DropGold()
- AddCharacter()
- Write()
- Message()

## 最后润色

遗憾的是，由于篇幅和时间有限，我们无法对完成的游戏进行更详细的介绍！您需要在章节资源中打开完整的地牢探险游戏，才能查看游戏的最终版本！以下是游戏中目前已有但我们未及介绍的功能（因为这不是一本500页的书）：

1. 怪物人工智能
2. 加载和保存游戏

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_451_0.png)

图 15.8 为新角色掷骰子确定属性。

3. 使用传送门加载关卡文件。
4. 创建玩家角色（图 15.8）。
5. 为怪物和物品结合视野和光照半径。
6. 将大部分启动代码转移到 Lua。

无论如何，您现在拥有足够的工具来创建自己的 RPG！当然，没有一款游戏是真正 *完成* 的，它只是“足够好”可以游玩，所以也许您会用这个 RPG 引擎做些有趣的事情？

## 升级！

您现在是一名15级游戏程序员，准备好将您的技能和能力用于构建自己的地牢探险 RPG！用尤达的话来说，“你不再需要训练。你已经知道你所需的一切。”但在您的训练完成之前，还有一项任务——您必须构建自己的游戏。希望您享受学习如何构建自定义角色扮演游戏的旅程！开发这款游戏非常有趣！祝探索愉快！

## 索引

### 数字
- 2D, 3, 22
- 3D, 渲染, 7
- 4D, 使用计时器进行编程, 25–26

### A
- 访问位图像素, 37–42
- 操作菜单, 116
- 角色, 50
- addExperience() 函数, 337
- 添加
  - 动画角色, 197–204
  - Collidable 属性, 139
  - 细节, 138
  - 怪物, 408–409
  - 对象, 177–197
  - 战利品堆, 352
  - 实时游戏循环, 70–72
  - 树木, 182–182
  - 树木, 189–197
- 算法
  - 视野 (LOS), 419
  - 伪代码, 51
- 对齐
  - 对话窗口, 272–276
  - 声音位置, 390–391
  - 瓦片, 363
- Alpha 混合, 52
- 环境
  - 光照, 90
  - 声音, 90
- Animate() 方法, 61
- 动画
  - 添加, 197–204
  - 角色, 254–256
- 敌对 NPC（非玩家角色）, 301–304
- 玩家角色 (PC), 298–301
- 精灵, 53, 64
- 代码, 123
- 阿波罗 11–12
- 应用
  - 音频资源, 92–94
  - 位图, 32–42
  - 关卡编辑器, 107–117
  - Windows Media Player, 98–100
- 小行星（碰撞演示）, 239
- 街机游戏（碰撞演示）, 80–88
- 护甲等级 (AC), 310–311
- 关联，直接 get/set, 59
- 小行星
  - 攻击, 309–312, 314–315
  - 滚动, 309–312, 314–315
  - 保存, 294–295
  - 状态, 329–333
- 属性
  - CHA（魅力）, 231
  - 角色, 230–232
  - DEX（敏捷）, 230–231
  - HP（生命值）, 231–232
  - INT（智力）, 231
  - STR（力量）, 231
  - STR（力量）, 230
- 音频, 89。另请参阅 声音
  - 加载, 91–93
  - 编程, 89–98
  - 资源, 92–94
- 音频播放演示, 95–98
- 坐标轴, 374
- 英雄, 299

### B
- 背景音乐, 90。另请参阅 音乐；声音
- 平衡角色职业, 234
- 基础逻辑门, 16–17
- 基础角色职业, 232–237
- BASIC, 11
- BASIC 语言, 4
- 战场, 13
- 子程序的行为, 53
- 狂战士, 240
- 位块传输, 52
- Bitmap 类, 33
- Bitmap.getPixel() 函数, 37, 39
- Bitmap 对象, 23
- Bitmap.RotateFlip() 函数, 35
- 位图
  - 访问像素, 37–42
  - 运行时创建, 148
  - 绘制, 34–35
  - 导出关卡, 109
  - 翻转, 35–37
  - 格式化, 32–42
  - 加载, 33–34, 44
  - 旋转, 35–37
- 块图传输, 52
- 暴雪, 8
- 包围矩形, 78
- 弓, 374
- 英雄, 300
- 骷髅, 302
- 打砖块, 13
- Bresenham 直线, 415
- 缓冲区
  - 绘制滚动, 162
  - 子瓦片滚动, 163–166
  - 瓦片, 147–148
  - 瓦片铺设, 197
- 增益, 374
- 构建
  - 地牢, 101
  - 编辑器, 117–134
  - RPG（角色扮演游戏）, 15–16
  - 瓦片图像, 146–147
- 内置系统声音, 94–95
- 按钮
  - 绘制, 278–282
  - 事件, 25

### C
- C++, 9。另请参阅 语言
- 宝藏缓存, 398–407
- 计算
  - 距离, 264, 295
  - 视线, 415
  - 部分瓦片, 151
- 约翰·卡马克, 12–13
- 级联规则, 414–420
- CHA（魅力）, 231
- 链条, 374
- Character 类, 229–241, 244–254, 263, 360–369
- 角色演示, 256–259
- 角色。另请参阅 对象
  - 添加, 197–202
  - 动画, 244–256
  - 属性, 230–232
  - 创建, 229–260
  - 数据字段, 243
  - 玩家角色 (PC) 的死亡, 315–316
  - 对话, 261–269
  - 方向, 233–234
  - 编辑, 242–242, 262
  - 女性, 234
  - 敌对 NPC（非玩家角色）, 301–304
  - 人类, 17
  - 隔离, 214
  - 升级, 232
  - 活动文件, 242–259
  - NPC（非玩家角色）, 18
  - 玩家角色 (PC), 298–301
  - 模板, 298–304
- 圆形碰撞, 64
- 文明, 6, 153
- 类, 3, 43
  - 基础角色, 232–237
  - Bitmap, 33
  - Character, 229–241, 244–254, 360–369
  - 角色, 18
  - Game, 351
  - 构造函数, 43
  - 游戏循环, 180–181
  - 优化, 64–69
  - 碰撞测试, 80–81
  - Graphics, 32
  - Hunter, 325
  - Item, 375–385
  - Item, 345–350
  - Items, 358–360
  - Level, 183–188
  - 怪物, 237–241
  - 圣骑士, 236
  - Player, 385
  - 牧师, 236–237
  - 属性, 263
  - 精灵
    - 构造函数, 58
    - 格式化, 56–64
    - 修改, 189–190
    - 碰撞测试, 80
  - SpriteDemo, 91
  - 使用, 95
  - Windows SoundPlayer, 91, 206
  - 战士, 236–237
- 清除数据文件, 117
- 闭合标签, 108
- 代码, 10。另请参阅 语言；编程
  - 算法, 51
  - 类, 111
  - 引擎, 72
  - 伪代码, 50
  - 精灵动画, 123
- Collidable 属性, 139, 217
- 碰撞
  - 检测, 64
  - 圆形, 63, 77–88
    - 射箭游戏（碰撞演示）, 80–88
  - 对固体对象的反应, 77–80
  - 瓦片强制, 393–397
  - 搜索文件, 217–218
  - 测试, 79–80
- 颜色
  - 自定义, 30
  - 键, 52
  - 修改, 38
- 战斗
  - 创建系统, 304–323
  - 敌人, 323–327
  - 感知, 333–339
  - 准备, 294–298
  - 规则, 306–308
  - 基于状态, 327–333
- 战斗演示, 295–298, 316–323
- 构造函数, 33
- Game 类, 43
- Sprite 类, 58
- 内容, 58
- PictureBox, 22–23, 32, 127
- 滚动条, 121
- 开始对话, 263–268
- 创建。另请参阅 格式化
- 创造力, 10–14
- 暴击 (Crit), 313
- 自定义
  - 颜色, 30
  - 字体, 29–30

### D
- 伤害
  - 永久, 333–339
  - 掷骰, 312–313
- DarkBASIC Professional, 9–10
- 数据驱动编程, 136
- 数据字段，清除, 117
- 玩家角色 (PC) 的死亡, 315–316
- 调试代码, 11
- 默认命名空间, 32
- 演示
  - 射箭游戏（碰撞演示）, 80–88
  - 音频播放演示, 95–98
  - 位图绘制演示, 37, 39
  - 角色演示, 256–259
  - 战斗演示, 295–298, 316–323
  - 对话演示, 282–291
  - 框架演示, 46–47
  - 关卡演示, 141
  - 关卡滚动演示, 153
  - 视线演示, 416
  - 拾取演示, 350–374
  - 传送门演示, 217–225
  - RPG 演示, 320–330
  - 平滑滚动演示, 157
  - 精灵演示, 53, 64–74
  - 漫步演示, 197
- 设计。另请参阅 格式化
  - 物品编辑器, 342–350
  - 关卡编辑器, 104–117
  - 怪物, 410–412
  - 宝藏掉落, 404–407
- 析构函数, 33, 43, 44
- 添加细节, 138
- 装饰器, 77–78
- 碰撞, 63, 77–88
  - 射箭游戏（碰撞演示）, 80–88
  - 对固体对象的反应, 77–80
  - 传送门, 217
- 设备, 23–24
- DEX（敏捷）, 230–231
- 对话, 261–269
  - 对齐窗口, 272–276
  - 选择, 268–269
  - 创建系统, 270–290
  - GUI（图形用户界面）, 272–282
  - 保存状态, 282–290
  - 声音，战斗, 328–329
- 对话演示, 282–291
- 骰子。另请参阅 掷骰
- 直接 get/set 关联, 59
- 角色移动方向, 323–324
- DirectX, 9
- 距离，计算, 264, 295
- Distance() 函数, 270
- 除法运算，余数, 150
- doAttack() 函数, 334
- 毁灭战士, 5, 6, 7
- 毁灭战士 III, 6
- doTreasure() 函数, 353
- doUpdate() 函数, 181
- drawCrystal(), 6
- DrawableItem 结构, 351
- 绘制
  - 位图, 34–35
  - 按钮, 278–282
  - 对话窗口, 276–277
  - 函数, 124
  - 直线, 140–145
  - 直线, 22–26
  - 消息, 227–278
  - 模式, 24
  - 矩形, 26–29
  - 滚动缓冲区, 162
  - 文本, 29–32
  - 瓦片, 122–123
  - 标题, 77
- drawLine() 函数, 24
- Draw() 方法, 63, 189
- drawRect() 函数, 28
- DrawString() 函数, 29
- drawTilemapFile() 函数, 155
- drawTileNumber() 函数, 124, 155
- 伤害, 343
- DropLoot() 函数, 370–374
- 掉落
  - 战利品风格宝藏, 400–404
  - 宝藏设计, 404–407
- DropTreasureItem() 函数, 370–374
- 地牢探险
  - 3D 引擎, 14–20
  - 前提条件, 3–20
- 地牢
  - 构建, 101
  - 创建编辑器, 103–104
  - 入口, 388–390
  - 制图, 136–145
  - 导航, 387–388
  - 传送门, 387–412
  - 传送门, 205–225。另请参阅 传送门
  - 基于瓦片, 136–140
- 动态精灵, 50
- 动态子瓦片滚动引擎, 161
- 动态子瓦片滚动, 161
- Exalt Ultima7 引擎, 15
- 将脚本纳入其中, 431–432
- 优化滚动器, 423–424
- 增强滚动引擎, 423–424
- 地牢入口, 388–390
- 事件按钮, 25
- 事件, 26
- Form_KeyUp(), 156
- Excel, 98
- 将关卡导出为位图, 109
- 示例标记语言。另请参阅 XML
- Exalt Ultima7 引擎, 15
- 眼神交流, 270–272

### F
- 功能，缩放, 34
- 英尺, 265
- 女性角色, 234。另请参阅 角色
- 字段
  - 角色数据, 243
  - 清除, 117
  - 传送门, 214。另请参阅 传送门
- 文件
  - 加载
    - 音频, 91–92
    - 位图, 33–34
    - 角色, 242–259
    - 关卡, 140–145
  - 平台
    - MIDI, 100
    - MP3, 100
  - 传送门, 139
  - XML, 106, 140。另请参阅 XML
  - （可扩展标记语言）
- 填充
  - 空瓦片, 115–116
  - 地图, 116–117
- 第一人称射击游戏。另请参阅 FPS（第一人称射击游戏）
- 标志
  - 传送门, 213
- 翻转位图, 35–37
- 浮动，重叠, 165
- 泛洪填充, 29–30
- 强制精灵面向其他, 326
- Form1.cs，碰撞测试, 81
- Form_FormClosed() 函数, 34
- Form_KeyUp() 事件, 156





## Form_Load 函数, 22

## 格式化
- 位图, 32-42
- 字符, 299-360
- 聊天系统, 230-323
- 玩家角色 (PC) 的死亡, 315-316
- 对话, 261-269
- 编辑器, 103-104
- 敌对 NPC (非玩家角色), 301-304
- 关卡编辑器, 104-117
- 消息, 227-230
- 消息窗口, 229
- 玩家角色 (PC), 298-301
- 传送门, 213-214
- 可重用框架, 42-47
- 生成点, 392
- Sprite 类, 56-64
- 标题, 277
- 触摸输入半径, 420-423
- 教程, 398-400

## 窗体设计器, 25

## 窗体属性, 25

## 基于窗体的图形, 7

## 基于窗体的图形编程, 4

## 帧 (源代码), 69-70

## FPS (第一人称射击) 游戏, 6, 9

## FrameRate() 方法, 180

## 帧, 动画, 197. 另见 动画.

## 框架
- DirectX, 46-47
- .NET, 46
- .NET, 21

## 框架
- 格式化可重用, 42-47
- .NET. 另见 .NET

## 释放内存, 25

## 全屏模式, 缺乏, 181

## 全平铺滚动, 153-157

## 全平铺屏幕滚动, 157-161

## 函数, 3
- addExperience(), 337
- Bitmap.GetPixel(), 37
- Bitmap.RotateFlip(), 35
- Distance, 270
- doAttack(), 334
- doTreasure(), 353
- drawPlayer(), 181
- drawTile(), 24
- drawRect(), 28
- drawString(), 29
- drawTilemap(), 155
- drawTileNumber(), 124, 155
- DropLoot(), 370-374
- DropTreasureItem(), 370-374
- Form_Activate(), 34
- Form_Load, 22
- Form_Draw(), 61
- gameplay, 72-74
- Game_Update(), 61
- getTargetDirection(), 323
- IsColliding(), 79
- loadTilemap(), 206
- loadTilemapFile(), 153
- onTileVisibleIsOS(), 416
- overview, 34
- RotateFlip(), 37
- SetFont(), 67
- Shutdown(), 72
- timer_tick(), 178
- Update(), 45

## G

## 获得经验, RPG (角色扮演游戏), 323

## Game 类, 351
- 碰撞, 测试, 80-81
- 构造函数, 43
- 游戏循环, 180-181
- 优化, 64-69

## Game_Draw() 函数, 61

## Game_Draw() 方法, 73

## Game Gear, 6

## Game_KeyPressed() 方法, 73

## gameKeyPressed 函数, 72-74

## 游戏
- 小行星, 54
- 博德之门, 16-17
- 打砖块, 13
- 文明, 5, 153
- 设计, 6, 8
- 毁灭战士, 5-7. 另见 设计
- 龙水晶, 6
- 地下城爬行者, 3-20. 另见 地下城爬行者
- 引擎, 战地, 13
- FPS (第一人称射击), 6, 9
- 金眼 007, 7
- 光环：致远星, 7
- 塞尔达传说, 17
- 循环, 70-72, 178-183
- 毁灭战士传, 6
- 编程, 概述, 4-5
- 雷神之星, 7
- 雷神之星 II, 9

## RPG (角色扮演游戏), 3, 15-16
- 星际争霸 II, 5
- 星际迷航, 15
- 星球大战：旧世界, 6
- 俄罗斯方块, 13
- 究极魔法 VII: 黑门, 15
- 更新, 45
- 魔兽世界, 7

## Game_Update() 函数, 61, 73

## GDI (Windows 图形设备接口), 21

## getTargetDirection() 函数, 323

## 金眼 007, 6-7

## Google Code 子版本 (SVN), 425

## 图形用户界面. 另见 GUI

## 图形
- 2D 编程, 22
- 基于窗体, 7
- 基于窗体的编程, 4
- GDI (Windows 图形设备接口), 21
- 接口, 21
- 缩放, 181
- 矢量, 54

## Graphics 类, 32

## Graphics 对象, 23

## GUI (图形用户界面), 105, 129
- 对话, 272-282

## H

## 光环：致远星, 90

## 处理路径名, 52

## 英雄
- 斧头, 299
- 弓, 300
- 盾牌, 299
- 法杖, 300-301
- 剑, 299
- 空手, 301

## 敌对 NPC (非玩家角色), 301-304

## HP (生命值), 231-232

## 人类角色, 17

## 猎人 类, 236

## I

## 想法, 5

## if 语句, 182

## 图像, 16
- 位图. 另见 位图
- 构建瓦片, 146-147
- 掉落, 343
- 背包, 343
- 物品, 343-344
- 移除, 34

## 实现动态子瓦片滚动引擎, 161

## 将脚本纳入引擎, 431-432

## 安装
- Lua, 425-430
- LuaInterface, 426-427
- Luabind, 43

## INT (智力), 231

## 接口
- 对话, 272-282
- GUI (Windows 图形设备接口), 21
- GUI (图形用户界面), 129

## 交集矩形, 78-79

## 背包
- 图像, 343
- 管理, 374-385
- Inventory 类, 375-385
- Inventory 变量, 352

## IsColliding() 函数, 79

## 孤立矩形
- 角色, 214
- 精灵, 216

## Item 类, 345-350

## Item.Name 属性, 345

## 物品
- 编辑器
- 设计, 342-350
- 图像, 343-344
- 搜索, 345
- Items 类, 358-360

## K

## 键, 颜色, 52

## keyStates 结构体, 159

## 击杀敌人, 310

## Kushner, David, 6

## L

## 语言
- Basic, 4
- Lua 脚本, 424-432
- 编程, 8-10
- XML (可扩展标记语言), 105

## 内存泄漏, 34

## 塞尔达传说, 17

## Level 类, 183-188
- 更新, 206-212

## 关卡编辑器, 3

## 升级, 角色, 232

## 关卡
- 编辑器
- 应用, 107-117
- 格式化, 104-117
- 导出位图, 109
- 文件, 140-145
- 加载, 242
- 渲染, 135, 141
- LevelViewer.lua, 153
- 关卡查看器, 141

## LIBGG, 7

## 库, 7

## 许可, 免版税, 55

## 光照
- 环境光, 90
- 火把光照半径, 420-423

## 视线, 414-420

## 视线演示, 416

## 线条, 绘制, 22-26

## 加载
- 音频, 91-93
- 位图, 33-34, 44
- 文件
- 角色, 242-259
- 关卡, 140-145
- 关卡, 242
- 瓦片地图, 107-109
- loadTileMapFile() 函数, 153
- loadTileMap() 函数, 206
- 位置, 目标, 215
- 损失, 4
- 添加, 70-72
- 游戏, 178-183
- 拾取演示, 350-374
- 拾取宝藏, 350-374
- 掠夺式宝藏, 掉落, 400-404

## LuaInterface
- 安装, 426-427
- 测试, 427-430

## Lua 脚本语言, 424-432

## 地下城, 136-145

## 填充, 116-117

## 毁灭战士传, 6

## Meier, Sid, 6

## 近战命中率掷骰, 311-312

## 内存管理掷骰, 312-313

## 内存
- 释放, 25
- 泄漏, 34

## 菜单
- 操作, 116
- 视图, 110
- 菜单, 绘制, 277-278

## 方法. 另见 函数
- Animate(), 61
- 构造函数, 43
- 析构函数, 43-44
- Draw(), 63, 189
- FrameRate(), 78
- Game_Over(), 75
- Game_KeyPress(), 73
- Game_Update(), 73
- Main(), 69, 72
- showDialogue(), 339

## Microsoft
- BASIC, 11
- 点数, 11
- XInput, 60, 111
- Xbox Live Arcade, 11

## MIDI 文件, 播放, 100

## MOD, 绘制, 24

## 修饰符, 374
- 角色职业, 234

## 修改
- 核心, 38
- Sprite 类, 189-190

## 取模运算符 (%), 150-151

## 怪物
- 添加, 408-409
- 职业, 237-241
- 创建, 229-260
- 设计, 410-412
- 生成, 407-412

## 鼠标, 121

## 移动
- 位图, 35-37
- 精灵, 189

## MP3 文件, 播放, 100

## MUD (多人地下城), 374

## 音乐, 89. 另见 声音

## N

## 命名空间
- 默认, 32
- System.Xml, 141

## 导航. 另见 滚动
- 地下城, 227
- 瓦片, 145-153

## .NET
- 框架, 21
- 编程, 4
- 包装器, 7

## 新建瓦片地图关卡, 创建, 107

## Nintendo Wii, 6

## 非玩家角色. 另见 NPC

## NPC (非玩家角色), 3, 18
- 角色职业, 232-237
- 角色, 261-269
- 创建商人, 262-263
- 敌对, 301-304
- 农民作为, 237
- 滚动缓冲区, 绘制, 162
- 生成敌人, 309

## O

## objectIsVisibleLOS() 函数, 416

## 对象链接和嵌入. 另见 OLE

## 面向对象编程. 另见 OOP

## 对象
- 添加, 177-197
- Bitmap, 23
- Graphics, 23
- 视线, 414-420
- 响应, 77-80

## OOP (面向对象编程), 68

## 不透明, 52

## OpenGL, 11

## 开始标记, 108

## 运算符, 取模 (%), 150-151

## 可选参数, 42

## Game 类, 64-69

## 滚动引擎, 423-424

## 重叠, 浮动, 163

## 函数重载, 34

## P

## 圣骑士 类, 236

## 调色板
- 保存编辑器, 111-115
- 瓦片, 105, 118-120

## 部分瓦片滚动, 150

## 路径名, 处理, 52

## 农民作为 NPC, 237

## Perlin, 7

## 永久死亡伤害, 333-339

## 每像素滚动, 153-161

## PictureBox 控件, 22-23, 32, 127

## 战利品堆, 添加, 352

## 像素
- 访问位图, 37-42
- 除法运算符的余数, 150
- 操作, 158
- 分辨率, 136

## 平台游戏, 148

## 玩家角色 (PC), 298-301
- 死亡, 315-316

## Player 类, 385

## 玩家
- 定位, 390-393
- 生成, 388-397

## 播放声音, 89-100
- 音频播放演示, 95-98
- Windows Media Player, 98-100

## 点
- 计算距离, 264
- 生成, 391

## 点数, Microsoft, 11

## 填充地下城, 387-412

## 传送门演示, 217-225

## portal.py, 217-225
- 创建, 213-214
- 文件, 139
- 隔离角色, 214
- 秘密门, 218-219

## 定位
- 攻击, 294
- 对话窗口, 272-276
- 玩家, 390-393
- 滚动位置, 390-391

## 为战斗做准备, 294-298

## 前提条件, 地下城爬行者, 3-20

## 牧师 类, 236-237

## 打印测试, 30

## 私有变量, 42

## 私有变量, 利用, 179

## 编程, 4
- 2D 图形, 22
- 带计时器的 4D, 25-26
- 音频, 89-98
- 概念, 13
- 数据驱动, 136
- 编辑器, 120-134
- 基于窗体的图形, 4
- 语言, 8-10
- OOP (面向对象编程), 68

## 游戏概述, 4-5

## Proken, Reiner, 16

## Pro Motion NG, 23

## 编程, 55

## Character 类, 263

## Collidable, 139, 217

## 窗体属性, 25

## Item_Name, 345

## 瓦片, 105-107

## 查看, 109-111

## 道具, 50, 63

## 伪代码, 50-51

## Q

## 雷神之星, 7

## 雷神之星 II, 9

## R

## 随机树演示, 190

## 远程命中率掷骰, 312

## 远程伤害掷骰, 313

## 射线投射, 414-420

## 与实体对象的实时碰撞, 77-80

## 实时游戏循环, 添加, 70-72

## 矩形
- 绘制, 26-29
- 交集, 78-79

## 引用 Windows Media Player, 98-100

## Reiner 的瓦片集, 304, 344

## 除法运算的渲染, 150

## 渲染
- 3D, 7
- 关卡, 135, 141
- 瓦片理论, 148-153
- 替换瓦片, 115

## 表示, 197

## 分辨率, 34

## 分辨率
- 像素, 136
- 屏幕, 150

## 资源, 应用音频, 92-94

## 可重用框架, 格式化, 42-47

## 角色扮演游戏. 另见 RPG

## 掷骰
- 攻击, 309-312, 314-315
- 伤害, 312-313
- 近战
- 命中率, 311-312
- 伤害, 312-313
- 远程





- 命中几率, 312
- 伤害, 313
- 命中, 310
- RotateFlip() 函数, 37
- 旋转位图, 35–37
- 免版税许可, 55
- RPGs (角色扮演游戏), 3, 5
- 建筑, 15–16
- 获得经验, 232
- 类型, 19
- 战斗规则, 306–308
- 运行时，在运行时创建位图, 148
- S
- 保存
- 编辑器, 调色板, 111–115
- 瓦片地图, 107–109
- 缩放
- 力, 34
- 图形, 181
- 屏幕
- 分辨率, 150
- 滚动, 151. 另请参见 滚动
- 脚本
- 集成到引擎中, 431–432
- Lua, 424–432
- 滚动条控件, 121
- 滚动引擎, 优化, 423–424
- 滚动
- 杜芬缓冲区, 162
- 全瓦片, 153–157
- 全瓦片平滑, 157–161
- 关卡查看器, 141
- 部分瓦片, 150
- 每瓦片, 153–161
- 渲染理论, 148–153
- 屏幕, 151
- 子瓦片, 161–174
- 子瓦片平滑, 166–174
- 瓦片, 145–153
- 视口, 136
- 滚动位置, 390–391
- SDKs (软件开发工具包), 4
- 搜索
- 力, 345
- 针对瓦片碰撞, 217–218
- 搜索门, 218–219
- 选择音频资源列表, 93
- SetFont() 函数, 67
- 共享瓦片, 430
- 精灵表, 精灵, 54, 198
- 盾牌
- 英雄, 299
- 骷髅, 302–303
- 射击游戏, 148
- shootAllegro() 方法, 339
- short int() 函数, 72
- 横向游戏, 114–120
- 骷髅, 239
- 弓, 302
- 盾牌, 302–303
- 剑, 302–303
- 空手, 303
- 战士, 239
- 骷髅战争, 89
- SkullCracker 效果演示, 157
- SkullCracker 软件开发工具包。另请参见 软件开发工具包。另请参见 SDKs
- 实体对象, 对其反应, 77–80
- 声音, 89–100
- 环境音, 96–100
- 对话, 261–269
- WinMM 多媒体播放器, 98–100
- Sound Blaster, 89
- 声音, 内置系统, 94–95
- 源代码, 10–11. 另请参见 代码
- 编辑器, 120–134
- 窗体, 69–70
- 生成
- 敌人, NPC, 309
- 大师, 407–412
- 玩家, 388–397
- 点, 391
- Sprite 类
- 碰撞, 测试, 80
- 构造函数, 58
- 格式化, 56–64
- 修改, 58–64, 189–190
- Sprite 演示
- 精灵, 3, 16, 53–64, 74
- 动画, 53, 64
- 代码, 123
- 理论, 54–56
- 碰撞, 79. 另请参见 碰撞
- 动态, 50
- 敌人, 302. 另请参见 敌人
- 浮动, 216
- 移动, 189
- 概述, 50–53
- 表, 54, 198
- 静态, 50
- STA (耐力), 231
- 法杖, 英雄, 300–301
- StarCraft II, 5
- Star Trek, 15
- 基于状态的战斗, 327–333
- 语句
- 否则, 197
- 如果, 182
- 静态位图, 329–333
- 静态精灵, 50
- 统计信息, 433
- 停止播放, 100
- STR (力量), 230
- 结构
- DrawableItem, 351
- keyStates, 159
- tilemapstruct, 206
- 子瓦片行为, 53
- 子瓦片
- 滚动, 161–174
- 平滑滚动, 166–174
- Super Mario World, 6
- Super NES, 6
- Super NES (游戏代码子版本), 425
- SVN (Subversion), 324–325
- 剑, 374
- 英雄, 299
- 骷髅, 302–303
- System.Media.SoundPlayer
- 类, 91, 95
- 系统
- 战斗, 304–323
- 对话, 270–290
- System.Xml 命名空间, 141
- 标签, XML, 108
- 谈话。另请参见 对话
- 目标位置, 215
- 任务管理器, 178
- 模板, 角色, 298–304
- 测试
- 碰撞, 79–80
- TileLib 接口, 427–430
- 文本, 13
- 文本
- 绘制, 29–32
- 打印, 30
- The Game Creators, 9
- 理论
- 渲染瓦片, 148–153
- 精灵动画, 54–56
- 瓦片滚动, 161–162
- 第三方库, 7
- 计时值, 跟踪, 182
- tile(), 44
- 基于瓦片的地下城, 136–140
- 瓦片地图
- 加载, 107-109
- 保存, 107-109
- XML, 131
- 瓦片地图的结构, 206
- 对齐, 163
- 缓冲区, 147-148
- 构建图像, 146-147
- 绘制, 148
- 填充空白, 115-116
- 全瓦片滚动, 153-157
- 全瓦片平滑滚动, 157-161
- 调色板, 105, 118-120
- 部分瓦片滚动, 150
- 每瓦片滚动, 153-161
- 属性, 105-107
- 渲染理论, 148-153
- 替换, 115
- 滚动, 148-153
- 用于碰撞的滚动, 217-218
- 共享, 430
- 子瓦片滚动, 161-174
- 子瓦片平滑滚动, 166-174
- 时间
- 使用时间的四维编程, 25-26
- 全瓦片平滑滚动, 160
- timer_tick() 函数, 178
- 标题, 绘制, 277
- 命中掷骰, 310
- 工具, 241-242. 另请参见 编辑器
- 火把光照半径, 420-423
- 跟踪计时值, 182
- 位块传输, 52
- 透明度, 零百分比, 52
- 财宝
- 缓存, 398-407
- 创建, 398-400
- 掉落设计, 404-407
- 拾取, 350-374
- 掠夺式, 400-404
- 树木。另请参见 对象
- 添加, 189-197
- 随机树木演示, 190
- 类型
- RPG (角色扮演游戏) 的类型, 19
- 精灵的类型, 50
- Ultimate VII: 黑门, 15, 17, 19
- 空手英雄, 301
- 空手骷髅, 303
- 无名僵尸, 303
- update() 函数, 45
- 升级
- 游戏, 45
- 关卡类, 206-212
- 利用率, 处理器, 179
- 值
- 修改颜色, 38
- 跟踪计时, 182
- 变量
- 物品栏, 352
- 私有, 42
- 矢量图形, 54
- 顶点 VBO, 创建, 262-263
- 害虫瓦片, 12
- 查看
- 关卡查看器, 141
- 属性, 109-111
- 视图菜单, 110
- 视口, 滚动, 136
- Visual Basic, 4
- Visual C#, 4, 6
- 漫步演示, 197
- 战士类, 235
- 战士, 骷髅, 239
- 波形文件, 91-92. 另请参见 音频
- 武器, 374
- Wii, 任天堂, 6
- 窗口
- 对齐对话, 272-276
- 滚动, 146
- Windows 图形设备接口。另请参见 GDI
- Windows Media Player, 98-100
- 自动换行, 277-278
- World of Warcraft, 7
- 包装器, .NET, 7
- Xbox
- 360 (微软), 11
- Live Arcade (微软), 11
- XML (可扩展标记语言), 105
- 加载文件, 140
- 标签, 108
- 瓦片地图, 131
- 更新关卡类, 206-212
- Z缓冲, 197
- 零百分比半透明, 52
- ZLIB, 7
- 僵尸, 240-241, 303

## 你的终极资源

| 书名 | ISBN | 价格 |
|------|------|------|
| Java SE 6 游戏编程入门, 第三版 | 1-4354-5808-7 | $34.99 |
| Unity 游戏开发 | 1-4354-5658-8 | $39.99 |
| 面向青少年的 Visual Basic 游戏编程, 第三版 | 1-4354-5810-9 | $34.99 |
| 面向青少年的 PSP 游戏制作 | 1-4354-5784-6 | $34.99 |
| 通过游戏编程学习 C++ 入门, 第三版 | 1-4354-5742-0 | $34.99 |
| 多线程游戏引擎设计 | 1-4354-5417-0 | $59.99 |
| 面向青少年的 Torque, 第二版 | 1-4354-5642-4 | $34.99 |
| iPhone 3D 游戏编程全集 | 1-4354-5478-2 | $39.99 |
| 游戏 AI 简介 | 1-59863-998-6 | $39.99 |
| C# 游戏编程：面向专业游戏创作 | 1-4354-5556-8 | $49.99 |
| 面向 Xbox 360 开发者的 XNA Game Studio 4.0 | 1-58450-537-0 | $49.99 |
| 游戏编程宝典 8 | 1-58450-702-0 | $69.99 |

可从 Amazon、Barnes & Noble 以及全国和线上其他零售商处购买。在线访问 courseptr.com 或致电 1.800.354.9706。

