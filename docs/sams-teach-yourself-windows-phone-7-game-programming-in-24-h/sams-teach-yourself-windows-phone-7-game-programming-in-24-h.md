# Windows Phone 7 游戏编程 24小时自学教程








## 关于作者

Jonathan S. Harbour 自 20 世纪 80 年代起便开始编写视频游戏。他第一个游戏系统是 Atari 2600，小时候他常在地板上玩它、拆解它。他撰写过大量关于 C++、C#、Basic、Java、DirectX、Allegro、Lua、DarkBasic、Pocket PC 以及游戏主机等主题的文章。他是另一本近期出版书籍《面向 Xbox 360 开发者的 XNA Game Studio 4.0》的作者。他拥有信息系统管理硕士学位。请访问他的网络日志和游戏开发论坛 www.jharbour.com/forum，以及他的 Facebook 页面 www.facebook.com/jharbourcom。

## 献词

献给 FASA Corporation 创始人 Jordan Weisman 和 L. Ross Babcock III，他们的游戏至今仍在激励着人们。

## 致谢

感谢 Sams 编辑部的辛勤工作，使本书得以精修并出版：Neil Rowe、Mark Renfrow、Andy Beaster、Cheri Clark、Ken Johnson、Sarah Kearns、Nonie Ratcliff，特别感谢 Jim Perry 提供技术建议。我很高兴与你们所有人合作，并希望不久后能再次合作。

## 我们希望听到您的声音！

作为本书的读者，_你_ 是我们最重要的批评家和评论员。我们重视您的意见，想知道我们做得对的地方、可以改进的地方、您希望我们出版哪些领域的内容，以及您愿意分享的任何其他宝贵建议。

您可以直接给我发邮件或写信，告诉我您喜欢或不喜欢本书的哪些方面，以及我们可以做些什么来让我们的书更出色。

_请注意，我无法提供与本书主题相关的技术问题帮助，而且由于我收到的邮件量很大，可能无法回复每一条消息。_

写信时，请务必注明本书的书名和作者，以及您的姓名和电话或电子邮件地址。我会仔细审阅您的意见，并将其分享给参与本书制作的作者和编辑。

- Email: feedback@sams.publishing.com
- Mail: Neil Rowe
- Executive Editor
- Sams Publishing
- 800 East 96th Street
- Indianapolis, IN 46240 USA

## 读者服务

请访问我们的网站并在 www.sams.publishing.com/register 注册本书，以便方便地获取本书的任何更新、下载内容或勘误表。

此页故意留空

## 简介

本书以初学者为编写对象。书中的每个“小时”篇幅短小精悍，通常讲授一个基础主题，并在前面内容的基础上进行深入。本书涵盖的主题主要面向小型 Windows Phone 7 屏幕的渲染。精灵动画受到了大量关注，因为这似乎是该平台游戏的主要焦点。本书并非面向 Windows Phone 7 平台的“极客”或“小工具”指南。书中没有专门介绍 Windows Phone 7 硬件功能的章节，也没有市场上可用应用程序的概述。

本书完全专注于使用 XNA Game Studio 4.0 进行游戏编程，面向 Windows Phone 7 平台，并且直奔主题。本书并不试图涵盖 XNA Game Studio 4.0 编程的方方面面。本书的目标是教导相对初学者如何在手机屏幕上显示图形、如何通过触摸屏获取用户输入，以及如何与用户交互。用户输入、动画和交互受到了大量关注。这需要在图形用户界面（GUI）编程上投入大量时间，而 GUI 编程在本书中占据重要位置。

我们的首选开发工具显而易见：Visual Studio 2010 Express for Windows Phone（完全强调 C# 语言）。本书没有花太多时间介绍 Silverlight，尽管作为与 XNA 的对比，书中展示了一个小型 Silverlight 应用程序示例。3D 渲染在本书中也不是高优先级。XNA 在所有 XNA 平台上的渲染能力相似。大部分相同的 3D 渲染代码可以在 Windows、Xbox 360 和 Windows Phone 7 上无需修改即可运行。真正的区别是，Windows Phone 7 不支持自定义着色器效果。第一个“小时”将帮助您启动并运行开发环境。

### 受众与组织

本书假设读者是 Windows Phone 7 平台和 XNA Game Studio 4.0 的新手。它假设读者具备 C# 语言的基本工作知识，但进度合理。本书确实深入探讨了一些高级概念，例如动画和碰撞响应，但这并不是一本侧重渲染的书。这更多是一本游戏性书籍，花费大量时间构建用户界面和制作动画。页面不足以涵盖我们希望在 Windows Phone 7 平台上探索的所有内容，同时还要涵盖渲染，而渲染是一个 _monumental_ 的主题。使用 BasicShader 渲染网格足够简单，以至于没有专门用一个“小时”来讲授它。

以下是本书中各个“小时”的列表，并附有每个“小时”的简要描述。

## 1. Windows Phone 7 简介

第一个“小时”介绍了该平台，并解释了可移植性的优势以及设计师或制作者会发现有价值的游戏性潜力方面的局限性。

## 2. Windows Phone Visual C# 2010 入门

本“小时”介绍如何设置开发环境，并在 XNA 和 Silverlight（用于对比）中创建项目。

## 3. 打印文本

本“小时”可能看起来有点过早，但使用精灵字体在屏幕上打印文本，在手机设备编程的早期阶段非常有帮助。

## 4. 获取用户输入

下一个重要主题是用户输入。本“小时”展示了如何使用触摸屏获取用户输入，并涵盖触摸功能。

## 5. 绘制位图

本“小时”展示了如何将艺术文件添加到项目中，将其加载为位图，并将其绘制到屏幕上。这是制作游戏的第一步。

## 6. 将位图视为精灵

下一步是让静态位图“活”起来，可以说，这就是本“小时”的目标。

## 7. 转换精灵

在精灵以类的形式具有基本属性和方法后，我们可以使用这些功能来转换精灵——也就是说，在屏幕上移动它。





## 8. 更多精灵变换：旋转和缩放

我们通过赋予精灵旋转和缩放自身的能力，来扩展其基本的平移功能。

## 9. 高级线速度和角速度

深入用户交互和游戏玩法，我们添加了重要代码，使得基于速度而非手动变换，能够在屏幕上更真实地移动和旋转精灵。

## 10. 当对象发生碰撞时

碰撞检测从字面上使游戏成为可能，因为没有它，游戏仅仅是一个无法与玩家交互的图形演示。

## 11. 管理大量精灵

在游戏开发的某个阶段，往往会出现大量重复代码。我们利用这些代码，使得从游戏中添加和移除精灵以及使用列表与它们交互变得容易。

## 12. 精灵颜色动画

动画的第一小时从缓慢开始，仅涵盖颜色动画，但这为接下来更高级的动画形式奠定了框架。

## 13. 精灵变换动画

虽然我们的精灵类已经可以自行变换，但执行特定变换的代码必须手动编写。变换动画是一种使用算法而非手动代码来执行变换的方法。

## 14. 精灵帧动画

传统的“卡通”动画形式涉及翻转一帧覆盖另一帧，以创造运动的印象。我们使用该技术为我们的精灵添加帧动画支持。

## 15. 变换帧动画

本小时展示如何为帧动画添加变换动画支持，而此前这两者不可能同时进行。本小时开发的代码使得同时进行多个动画成为可能。

## 16. 使用 Z 索引顺序绘制

本小时展示如何为每个精灵赋予一个优先级数字，以便它显示在其他精灵下方或上方。

## 17. 使用位置服务（GPS）

所有 Windows Phone 7 设备都将 GPS 接收器作为硬件规范的一部分。我们可以利用这一点为多人游戏实现一些创意玩法。

## 18. 播放音频

Windows Phone 7 的音频系统与其他 XNA 平台略有不同，因此我们在此讨论差异，同时学习编写代码来加载和播放音频文件。

## 19. 使用存储空间读写文件

与 Windows PC 不同，我们不能在 Windows Phone 7 设备上随意读写系统中的任何文件。在本小时，我们学习使用存储空间来读写文件，目的是读取游戏关卡并保存游戏状态。

## 20. 创建图形用户界面

此前开发的大部分动画代码都用于本小时，本小时展示如何创建多种 GUI 控件，包括按钮、标签和滑块。

## 21. 有限状态游戏玩法

本小时探讨一个重要的游戏玩法概念，即跟踪对象或整个游戏本身的状态。我们使用此概念来启用多个“屏幕”，用户可以在这些屏幕之间切换。

## 22. 重力物理

这是三个专门用于示例游戏的小时中的第一个，本小时介绍了在空间中模拟两个大质量物体之间重力的算法。

## 23. 火箭科学：加速度

将模拟重力与加速度相结合，使我们获得能够导致物体在空间中相互真实影响的代码。

## 24. 黑洞游戏

最后一小时展示了一个完整的游戏，供读者在一个有趣的主题上探索。为该游戏展示的代码也可用于其他类型的游戏。

## 本书使用的约定

本书中使用了以下样式，以帮助读者关注重要要点。

这是“注意”样式。这些框呈现了关于主题的重要信息，读者可能会发现这些信息有助于避免潜在问题。

### 注意！

这是“你知道吗”样式。这些框提供了关于主题的附加信息，读者可能会感兴趣。

### 你知道吗？

这是“顺便说一句”样式。这些框通常将读者引导至一个感兴趣的非主题话题。

### 顺便说一句

## 资源文件

随本书提供的资源文件可在线下载。这使我们能够随时更新资源文件，而更传统的 CD-ROM 则是“一成不变”。此外，如果你是一名认真的开发者，在线下载文件将比插入 CD-ROM 并将文件复制到你的系统中更快！

资源文件可从 Sams/Pearson 网站或作者网站 www.harbour.com/forum 下载。此外，资源链接已发布在作者的 Facebook 页面 www.facebook.com/jharbourcom 上。

本页故意留空

# 第一部分

## 简介

- 第 1 小时 为 Windows Phone 7 制作游戏 ... 9
- 第 2 小时 开始使用适用于 Windows Phone 的 Visual C# 2010 ... 21
- 第 3 小时 打印文本 ... 39
- 第 4 小时 获取用户输入 ... 51
- 第 5 小时 绘制位图 ... 59

本页故意留空

## 第 1 小时

### 为 Windows Phone 7 制作游戏

### 本小时你将学到：

- 开始使用 Windows Phone 7
- Windows Phone 7 作为游戏平台？
- 平台历史
- 硬件规格

本小时开始我们对微软新智能手机平台 Windows Phone 7 上游戏编程的探索。我可以在这里说“新”，因为它确实是一个全新的平台，从零开始构建。正如你将在本小时中了解到的，微软的旧 Windows Mobile 部门经历了一些重大变化，旧平台 Windows Phone 6.5 没有被用作新 7 的基础。相反，7 是围绕全新版本的核心操作系统 Windows CE 从零开始创建的。这个新平台令人兴奋的地方在于微软为其创建的出色开发工具：XNA Game Studio 4.0。有人可能会认为，XNA 从 3.1 更新到 4.0 仅仅是为了这个新智能手机，因为 Windows、Xbox 360 和 Zune HD 的支持在 XNA 3.1 中已经非常出色。在 4.0 中，我们对 Windows Phone 7 提供开箱即用的支持，因此我们将在本小时中专注于探索这个新的智能手机操作系统。

### 开始使用 Windows Phone 7

我们可以用两种方式为 Windows Phone 7 开发游戏：Silverlight 和 XNA Game Studio。虽然 Silverlight 确实具有基本图形功能，但这些功能是为了支持应用程序而提供的，并不理想地适合游戏。另一方面，XNA 是专门为游戏开发而设计的！

在了解 XNA Game Studio 4.0、Visual C# 2010、项目、配置、Xbox Live、App Hub 以及其他会让游戏开发者感兴趣的精彩内容之前，我们需要先了解这个新平台。Windows Phone 7（我们可能简称 WP7）是智能手机设备的操作系统。

在“过去的日子里”，如果你知道如何开启计算机，你就会被称为“计算机极客”。你是否知道如何使用计算机并不重要；许多人（尤其是老一辈）都默认开启计算机需要掌握电子巫术的黑暗艺术。大多数新技术似乎都是如此，人们往往会抵制，甚至在某种程度上恐惧它。当汽车在汽车工业黎明期首次发明时，驾驶“无马马车”的人被认为是傲慢的，属于富裕阶层——直到亨利·福特制造出几乎任何人都买得起的汽车。不仅大多数人在早期没有计算机，而且当时大多数人甚至不知道如何购买一台计算机。

我指的是 20 世纪 70 年代中期到晚期，即个人电脑（PC）时代的黎明期。那时，PC 凤毛麟角，拥有 Commodore PET、Tandy TRS-80 或 Apple 的孩子确实是稀有而幸运的孩子！大多数大企业使用大型主frame计算机来完成最耗时的业务任务——会计、工资和税务。但即使在那个时期，大多数在办公室工作的白领员工也没有 PC。想象一下！在今天这是闻所未闻的！如今，新员工必须拥有的第一件事是一个带有 PC 的隔间或办公室。不仅如此，还需要一台联网并可上网的 PC。

### Windows Phone 7 作为游戏平台？

就在几年前，仅仅拥有一台 PC 就足以完成你的工作——编程、软件工程、计算机辅助设计（CAD）、文字处理、会计。即使在 20 世纪 80 年代，每个员工在办公桌上都有 PC 也是罕见的，家庭拥有 PC 则更为罕见。很多孩子可能拥有任天堂娱乐系统（NES）、世嘉主机系统（SMS）或更老的 Atari 2600，所有这些都使用卡带游戏。比这些视频游戏系统更进一步的是当时的真正 PC，例如 Apple II、Commodore 64、Amiga、Atari 400/800 和 Atari ST。当时没有计算机爱好者在家里使用 IBM PC！与其他更用户友好的系统相比，MS-DOS 是一个糟糕的操作系统。如果你想进行编程，你自然会倾向于消费级 PC，而不是面向商业的 IBM PC。然而，当时 Apple Macintosh 相当昂贵，而



普通孩子会更喜欢Apple II，但那是Mac的开端，追溯到1980年代（虽然在达到现代OS X之前已经彻底重新设计过几次）。

好吧，今天的世界确实与众不同。如果我们只是忽略当今计算机有多强大，只看看所有的手持系统——它们无处不在！Nintendo DS系列和Sony PlayStation Portable (PSP)系列是手持视频游戏系统的两大领先竞争者，它们几乎可以做大兄弟（Nintendo Wii和Sony PS3）能做的任何事情，包括在线游戏。这些东西无处不在！你走进商店或商场，总能看到孩子们带着某种移动视频游戏系统，更不用说手机了。而且不仅仅是孩子，成年人也有他们的玩具，比如Apple iPhone、iPod和iPad，为这些设备提供了一些非常出色的游戏！我最喜欢的游戏之一是PopCap Games的Plants vs Zombies。你也可以在Xbox 360、Mac、Windows和Nintendo DS上获得这款游戏。你知道吗？一些流行游戏开始为Windows Phone 7推出，因为将Xbox 360游戏移植到Windows Phone 7相当容易。

那么Windows Phone 7到底是什么？显然，既然你在读这本书，你就对为该设备编程游戏感兴趣。这不言而喻，但为这个平台开发到底是什么样子？它到底是什么？我们必须问自己这些问题，因为开发一款你希望被认真对待的游戏需要投入大量时间，如果不是金钱的话。很可能，任何考虑为Windows Phone 7进行游戏开发的人都已经有XNA Game Studio的经验。如果你从未使用过这个开发工具，接下来的一小时会很有帮助，因为我们将大量创建项目并使用Visual C#。我假设你可能没有任何Visual Studio的经验，但我不想惹恼有经验的开发者，所以请耐心等一下，我们来讲解这些基础知识！

## 平台的历史

Windows Phone 7追溯了微软悠久的移动设备历史，一直可以追溯到2000年的Pocket PC。Pocket PC直接与当时的市场领导者Palm竞争。Palm Pilot可以说是当今所有掌上移动计算机（包括手机）的鼻祖。

有趣的是，我不认为Apple的iPhone相对于Palm Pilot是一次进化的飞跃——忽略过去十年间进入市场的众多设备。iPhone并不遵循可以追溯到Palm Pilot和Pocket PC的“移动计算机”血统，因为它源自Apple非常成功的iPod。iPod本应由Sony发明，这家公司负责“随身听”一代便携式音乐播放器。在1980年代和1990年代初，无论品牌如何，每个人都拥有一个“随身听”，就像每个人都玩过“飞盘”一样，尽管这些是品牌名称，竞争公司生产类似产品。我们美国人，由于有针对性的广告，习惯性地将整个行业与单一产品名称联系起来。

无论如何，你可能听过“播客”这个术语。今天这个术语相当宽泛，指以数字形式流式传输或录制的音频，用于在数字媒体播放器上播放。但这一概念是Apple为iPod和iTunes（包括iTunes University）发明的，现在它们既处理视频文件也处理音频文件。当所有人都沉浸在Napster诉讼中时，Apple正忙于开发iTunes，并开始以一种革命性的新方式销售音乐：按单曲而不是按专辑销售。你有没有在收音机里听过一首动听的新歌，想为你的iPod、Microsoft Zune、Creative Zen或类似媒体播放器购买它？嗯，在过去十年里，你会买整张CD，然后使用Windows Media Player或Winamp等软件将曲目转录为MP3。这一点有争议，但我认为Apple iTunes证明了数字音乐销售可以取得商业成功，对录音艺术家和服务提供商（iTunes）都非常有利。Amazon可能是第二个证明这一点现在是一种商业上成功的音乐销售方式的案例。

关键是，iPod非常成功，以至于它演变成了iPhone和iPad，竞争公司多年来一直在努力在这两个市场上跟上Apple的步伐！iPod及其亲属产品非常出色，这就是为什么每个人都想要一个。这不仅仅是一种时尚宣言，Apple了解消费者想要什么并为他们制造了它。客户想要什么？不是一款样样都做不好的设备，而是一款把最重要的事情做好的设备。相比之下，许多公司雇佣“专家”进行消费者研究，然后花费数百万美元试图说服客户他们确实想要和需要那个产品。这可能是进入相对未知市场或根据消费者兴趣调整产品功能集的一种好方法。但Apple今天所处的情况令人羡慕，随之而来的是模仿。

Windows Mobile的上一代称为Windows Phone 6.5，十几家硬件制造商和网络运营商支持它，从Acer到HP再到Samsung。在此之前，Windows Phone 5通过GPU（图形处理器）用于3D渲染彻底改变了该平台。

当前Windows Phone 7的操作系统直接追溯到2000年发布的原始Pocket PC操作系统。Pocket PC配备了触控笔，很像Nintendo DS上使用的那种。这允许精确的输入坐标，对于电子表格等应用程序是必要的（有一个名为Pocket Excel的Excel便携版可用）。然而，在当今忙碌的环境中，触控笔输入可能很麻烦，使用拇指在设备的触摸屏上操作更方便。谁想为了点击一个愚蠢的弹出按钮（微软开发者臭名昭著地喜欢这个）而掏出触控笔，而用拇指或另一根手指就能搞定呢？

> 世嘉Dreamcast视频游戏机的在线功能得益于Windows CE才得以实现。如果你看Dreamcast机壳的正面，你会发现一个Windows CE标志。

从技术上讲，Windows Phone 7基于Windows Mobile操作系统，这是经典Windows CE操作系统的新名称。Windows CE的历史可以追溯到很多年前。“Pocket PC”是Windows CE 3.1的营销名称。当时的开发者使用Microsoft eMbedded Visual Tools 3.0（参见图1.1）为Windows CE 3.1开发。这是Visual Studio 6为Windows CE的一个修改版，实际上是一个非常出色的开发环境！它稳定、功能齐全且免费！这可以被视为Microsoft现在免费提供的Express Editions的早期前身。当时有许多Pocket PC型号可用，但最著名的来自Casio、HP、Dell和Compaq。

![](img/d41fcfb94f02022f7416ccf67661ae3f_27_0.png)

图1.1 Microsoft eMbedded Visual C++ 3.0。

Microsoft通过提供一个名为Game API的低级库来支持Pocket PC（Windows CE 3.1）上的游戏开发。它在渲染方面远不如DirectX强大，但Game API也远没有达到Windows GDI（图形设备接口）的较慢水平。不，Game API确实提供了对视频内存实际位的访问，使得编写低级blitter（源自“位块传输”内存复制形式的术语）成为可能。许多开发者使用Game API开发精灵渲染器和游戏库，并于2001年出版了一本相关书籍——Pocket PC Game Programming: Using the Windows CE Game API，作者Prima-Tech。如果你对“早期时代”和WP7的前身感兴趣，一些副本仍然在流传。当时，开发者可以在eMbedded Visual Basic或eMbedded Visual C++之间选择，但今天我们使用XNA和C#为WP7开发游戏。那本2001年的书中包含一个围绕WinMain()以及在C++中工作所需的其他Windows核心代码的基础游戏库，以及构建在一系列类中的集成Game API。

我使用那本早期书籍中的库创建了一款已发布的游戏，一款名为Perfect Match的独立游戏，如图1.2所示。它在www.Handango.com等移动网站上销售。由于我失去了与完成所有渲染工作的艺术家的联系，该游戏无法更新或移植到任何更新的系统。顺便说一句，屏幕分辨率为纵向模式下的240x320，大多数游戏都是按这种方式设计的；但你会注意到，许多WP7游戏要求玩家将设备横向倾斜（横向模式）。这在Pocket PC时代并不常见，但现在说得通。

![](img/d41fcfb94f02022f7416ccf67661ae3f_28_0.png)

那个时期的另一个例子是书中的最后一个示例游戏，一款名为Pocket Air Hockey的多人游戏，如图1.3所示。这是一个快速游戏，但即使现在回头看，我认为聊天键盘和网络代码对于一本书的示例来说相当不错。我使用了带有线程的Windows Sockets (winsock)库。为了开发该游戏，我有两台Pocket PC（一台Cassiopeia和一台HP Jornada），每台都配备了一张Hawking CF LAN卡，插入顶部扩展端口，蓝色CAT5网线连接到每一台。你能想象吗？（Compact Flash适配器端口也有802.11b Wi-Fi卡可用。）我只是不认为当时有人真的对为这个平台开发多人游戏感兴趣。





![](img/d41fcfb94f02022f7416ccf67661ae3f_29_0.png)

图 1.3 Pocket Air Hockey，一款联网多人游戏。

最初的 Pocket PC 2000 设备没有统一的处理器标准，但后来使用了三种：Hitachi SH-3、NEC VR MIPS 和 StrongARM。ARM 处理器后来成为 Pocket PC 2002 的单一标准。与过去相比，近年来之所以会有如此多的版本发布，而核心操作系统（Windows CE）却没有重大更新，是因为需要跟上激进的手机市场对变化的需求，即使这种变化并非完全必要。当一家公司在其手机中推出某个微不足道的新功能时，所有竞争对手都必须想出一个令人信服的理由，让客户选择*他们的*手机而不是其他手机。运营商网络（主要是 T-Mobile、AT&T 和 Verizon）也大力推动新设备和新套餐，以维持客户并吸引新客户。因此，Windows Mobile 6 在 2007 年至 2009 年之间可能甚至无法辨认，但这些变化主要是外观上的，也涉及用户输入和应用程序支持。可以说，这个市场一片混乱！表 1.1 是该平台的历史发布列表。

## 表 1.1 Windows Mobile 历史

| 年份 | 核心 | 产品名称 |
|------|------|----------|
| 1994 | CE 1.0 | Windows CE 1.0 |
| 1997 | CE 2.0 | Windows CE 2.0 |
| 2000 | CE 3.1 | Pocket PC 2000 |
| 2002 | CE 3.2 | Pocket PC 2002 |
| 2003 | CE 4.2 | Windows Mobile 2003 |
| 2004 | CE 4.2 | Windows Mobile 2003 SE |
| 2005 | CE 5.0 | Windows Mobile 5 |
| 2007 | CE 5.2 | Windows Mobile 6 |
| 2008 | CE 5.2 | Windows Mobile 6.1 |
| 2009 | CE 5.2 | Windows Mobile 6.5 |
| 2010 | CE 6.0 | Windows Phone 7 |

> Windows Phone 7 原计划于 2009 年发布，核心基于 Windows CE 5.0——该核心可追溯至 2005 年。该核心太旧了，导致开发失败。那时，发布了一个过渡产品（Windows Phone 6.5），而 Windows Phone 7 则重新回到绘图板上。Windows Mobile 团队最终围绕新的 Windows CE 6.0 核心从头重建了新平台，并于次年（2010 年）发布。

## 硬件规格

我们今天在 WP7 中拥有的，是一个完全围绕 Windows CE 6.0 核心从零开始构建的全新操作系统，是一种现代触控架构，与 Windows 桌面计算机操作系统毫无相似之处。花了很多年，但微软终于完善了该平台！移动用户不再需要用触控笔点击。三星制造并连接到 AT&T 网络的示例手机如图 1.4 所示。WP7 目前直接与行业中的另外两款智能手机竞争：Apple iPhone 和 Google Android。Apple 是封闭架构，意味着只有 Apple 制造 iPhone 设备。而 WP7 和 Android 则与其说是移动设备，不如说是操作系统。这就是为什么 Android 和 WP7 格式有许多设备可用，但只有一款 iPhone。从开发者的角度来看，这种开放性使生活更加困难。例如，Android 可能过于开放，有许多不同的屏幕尺寸和硬件规格。为 iPhone 开发游戏？就规格而言，这小菜一碟，因为只有一款（当然，由于 iPad 屏幕分辨率更大，仍需要对设置进行调整）。

表 1.2 显示了撰写本文时大多数可用型号中的常见硬件规格。规格中最值得注意的是，它们现在在所有制造商中都遵循一个基本标准。Apple 已证明，极端的开放性和灵活性并不总是移动硬件可取的特性。Android 开发者今天面临的困难之一，是需要在单个代码库中支持许多不同的硬件设备。Windows Mobile 开发者在 Windows Phone 6.4 及更早版本中不得不处理类似的问题，但如您所见，WP7 有一个简单得多的硬件规格子集。这对开发者来说是一件好事，大大简化了代码，使开发者能够专注于游戏设计和游戏玩法，而不是不同品牌和型号之间的硬件特性。

![](img/d41fcfb94f02022f7416ccf67661ae3f_31_0.png)

图 1.4 由三星制造的 Windows Phone 7 设备。

## 表 1.2 Windows Phone 7 硬件规格

| 组件 | 规格 |
|---|---|
| CPU | 1GHz Qualcomm |
| 屏幕尺寸 | 3.50-4.50 |
| 分辨率 | 480x800 |
| 内存 | 8–16GB |
| Wi-Fi | 802.11g |
| 网络 | 3G |
| 加速度计 | 是 |
| GPS | 是 |
| FM 收音机 | 是 |
| 摄像头 | 5+ MP 720p |

## 摘要

WP7 是多种技术的出色集成，这些技术多年来不断发展，从早期的 Windows CE 和 Pocket PC 设备，到今天具有先进 3D 渲染功能的现代强大智能手机，真正将前沿游戏带到您手中。我们将在下一个小时开始为该平台编写一些代码。

## 问答

问：鑒于 Windows Mobile 的历史，Windows Phone 和其他智能手机设备的可能未来是什么？

答：这个答案是主观的，但可以通过观察 Windows Mobile、XNA Game Studio 以及 Xbox Live 和 iTunes 等服务的历史，推断出一种趋势，从而对未来得出合理的结论。智能手机和类似 iPad 的触控平板电脑已经能够完成我们需要它们做的大部分事情，在很大程度上取代了桌面 PC。10 年前的 Pocket PC 用户可能对进展感到惊喜，但不会惊叹不已，因为这项技术正在以可预测的速度发展。它们将变得更便宜、功能更强大，但 10 年后仍应可以辨认。

问：除了目前针对 Windows Phone、iPhone 和 Android 的工具之外，智能手机开发工具还可以做哪些改进？

答：开发者为 iPhone 只有一种选择，即 Xcode/Objective-C。对于 Android，主要是基于 Java 的环境，但也提供 C++ SDK。对于 Windows Phone，我们有同样功能齐全且免费的 Visual C# for Windows Phone 环境，可以使用 C# 构建基于 Silverlight 和 XNA 的项目。

## 研讨会

## 测验

- 1. Windows Phone 7 设备的标准屏幕分辨率是多少？
- 2. Windows Phone 7 的核心操作系统是什么？
- 3. 我们可以使用哪两种开发工具为 Windows Phone 7 构建应用和游戏？

## 答案

- 1. 480x800
- 2. Windows CE
- 3. Silverlight 和 XNA

## 练习

访问 App Hub 网站，查看适用于 Windows Phone 7 平台的应用和游戏，这将让您了解希望在 App Hub 商店中发布的游戏类型。该网站是 [App Hub 网站](http://www.microsoft.com/windowsphone/en-us/apps/default.aspx)。

本页故意留空

## 第 2 小时

## 使用 Visual C# 2010 开始 Windows Phone 开发

### 本小时将学习：

- 使用 Visual C# 2010 Express
- 创建 Silverlight 项目和使用 Expression Blend
- 创建 XNA Game Studio 项目

在本小时中，我们将探讨用于为 Windows Phone 7 平台编写代码的开发环境（这个词涵盖了所有运行移动操作系统的设备）。如果您是经验丰富的开发者，本小时中的一些信息可能显得多余或太基础。目标是为可能已经了解另一种语言但对 Visual C# 2010 和/或 XNA Game Studio 还不熟悉的开发者，提供特定于 Windows Phone 开发的信息。我们早期会从容不迫，以便涵盖所有基础知识，并在后续小时中无需重复关键步骤，例如如何创建新项目。每小时在所呈现的信息方面仍然独立，不需要按顺序逐小时学习。本小时将全部关于创建项目和使用 Visual C#。我们将探讨适用于 Windows Phone 的所有项目类型。

## Visual C# 2010 Express

在撰写本文时，Windows Phone 7 开发工具的当前版本是 Visual Studio 2010。为了让 Windows Mobile 平台的新手更简单地进行开发，微软设置了一个包，它将安装您在模拟器或实体 Windows Phone 设备上开发、编译和运行代码所需的一切——免费。此时的下载 URL 是 http://www.microsoft.com/express/Phone。如果您使用的是 Visual Studio 2010 的授权副本，例如


专业版、高级版或旗舰版，那么你将在 http://create.msdn.com（App Hub 网站）找到 XNA Game Studio 4.0 和相关工具。如图 2.1 所示，App Hub 网站还包含指向开发工具的链接。

### 图 2.1 App Hub 网站提供开发工具的下载链接。

![](img/d41fcfb94f02022f7416ccf67661ae3f_36_0.png)

最常见的 Windows Phone 开发者将使用 Visual C# 2010 的免费版本，即 Express 版。这延续了微软自 Visual Studio 2005 发布以来首次开始赠送给开发者的美好礼物。当然，当时常规的“专业”版 Visual Studio 仍然可用，如果我不指出，任何从事商业活动（包括营利和非营利）软件构建的个人或组织都需要获得 Visual Studio 的授权副本，那我就失职了。通常的自由职业开发者如果将其用于盈利，也需要 Visual Studio 的某个专业版。但是，任何正在学习的单个人，或任何仅想在购买完整许可证之前短期评估 Visual Studio 的组织，都可以利用免费的 Express 版。我提到“版本”是因为每种语言都被视为独立产品。专业版包含所有语言，但此处列出的免费 Express 版各自单独安装：

- Visual C# 2010 Express
- Visual Basic 2010 Express
- Visual C++ 2010 Express

我们将使用的 Visual Studio 版本称为 Visual Studio 2010 Express for Windows Phone。这是一个“包”，其中 Windows Phone SDK 已预先打包到 Visual C# 2010 Express 中。（尽管名字如此，这里的“Visual Studio”仅支持 C# 语言。）这是一个很好的包，使开始进行 Windows Phone 开发变得非常容易。但是，如果你将 Visual Studio 2010 Professional（或其他版本之一）与 Windows Phone SDK 一起使用，你将在“新建项目”对话框中看到更多项目模板，如图 2.2 所示。

### 图 2.2 Visual C# 2010 Express 中的“新建项目”对话框。

![](img/d41fcfb94f02022f7416ccf67661ae3f_37_0.png)

- Windows Phone Application (Visual C#)
- Windows Phone Databound Application (Visual C#)
- Windows Phone Class Library (Visual C#)
- Windows Phone Panorama Application (Visual C#)
- Windows Phone Pivot Application (Visual C#)
- Windows Phone Game (4.0) (Visual C#)
- Windows Phone Game Library (4.0) (Visual C#)
- Windows Game (4.0) (Visual C#)
- Windows Game Library (4.0) (Visual C#)
- Xbox 360 Game (4.0) (Visual C#)
- Xbox 360 Game Library (4.0) (Visual C#)
- Content Pipeline Extension Library (4.0)
- Empty Content Project (4.0) (Visual C#)

如你所见，即使在这个受限版本的 Visual Studio 2010 中，也包含了所有 XNA Game Studio 4.0 项目模板——而不仅限于 Windows Phone 的模板。名称中带有“(4.0)”的项目模板来自 XNA Game Studio SDK，我们将主要使用它来构建 Windows Phone 游戏。前五个项目模板随 Silverlight SDK 提供。使用此版本的 Visual Studio 2010，我们只能得到这些。这里甚至无法构建基本的 Windows 应用程序——只能构建 Windows Phone（游戏或应用）、Windows（仅限游戏）和 Xbox 360（显然，仅限游戏）。前五个项目模板将在下一节“将 Silverlight 用于 WP7”中介绍。

> **顺便说一句**
> 你注意到所有这些项目模板都基于 C# 语言了吗？遗憾的是，对于 Visual Basic 爱好者来说，我们无法使用 Basic 来为 Windows Phone 使用 Visual C# 2010 Express 编程游戏或应用。你可以安装带有 Silverlight 的 Visual Basic 2010 Express，然后使用它来制作 WP7 应用程序。但是，XNA 仅支持 C#。

> **你知道吗？**
> 本书完全不涉及 Xbox 360 开发。如果你对该主题感兴趣，请参阅我的配套书籍 XNA Game Studio 4.0 for Xbox 360 Developers [Cengage, 2011]。

## 将 Silverlight 用于 WP7

Microsoft Silverlight 是一种 Web 浏览器插件“运行时”。严格来说，Silverlight 并不是一种开发工具。它可以与 DirectX 相比较，因为它像一个库，但用于富内容 Web 应用。它与 ASP.NET 相似，因为 Silverlight 应用程序在 Web 浏览器中运行，但它更适合构建面向消费者的应用程序（而 ASP.NET 主要用于业务应用）。但是，构建 Silverlight 应用程序的方式与 ASP.NET 截然不同——它更像是一个设计工具，拥有一个名为 Expression Blend 的编辑环境。Silverlight 的设计目标是生成媒体支持丰富的 Web 应用程序，并且它支持所有标准 Web 浏览器（不仅仅是 Internet Explorer，这是一个令人愉快的惊喜），包括 Mac 上的 Firefox 和 Safari。

## 使用 Expression Blend 构建 Silverlight 项目

Microsoft Expression Blend 4 是随 Windows Phone 包一起安装的免费工具，可更轻松地设计具有丰富媒体内容支持的 Silverlight 驱动的 Web 页面。Blend 可用于为 Silverlight 页面设计和创建引人入胜的用户体验。借助 WPF（Windows Presentation Foundation）库，还可以支持 Windows 应用程序。Blend 的一个关键特性是它将设计与编程分离。如图 2.3 所示，Blend 中的“新建项目”对话框列出了与 Visual C# 2010 Express 中相同的项目类型。

### 图 2.3 Expression Blend 是面向 Web 设计师的 Silverlight 开发工具。

![](img/d41fcfb94f02022f7416ccf67661ae3f_39_0.png)

让我们快速创建一个 Expression Blend 项目来了解它的工作原理。在处理这个快速的第一个项目时，请记住，我们不是在构建一个“Blend”项目，而是在使用 Blend 构建一个“Silverlight”项目。Blend 是一个全新的 Silverlight 设计和开发工具，与 Visual Studio 无关（但可能基于它）。Silverlight 库已经安装在 Windows Phone 模拟器和实际手机上。

创建项目的步骤如下：

- 1. 使用“新建项目”对话框创建 Windows Phone Application 项目。单击“文件” > “新建项目”。
- 2. Blend 为 Windows Phone 创建一个标准项目，包含应用程序标题和应用的打开页面。
- 3. 使用“项目” > “运行项目”运行项目，或按 F5。运行中的程序如图 2.4 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_40_0.png)

这是一个无用的应用，但它展示了创建新项目并在 Windows Phone 模拟器中运行所需的步骤。你注意到模拟器窗口显示得有多大了吗？相对于 WP7 的屏幕分辨率，这是全尺寸。如你从第一小时中回忆的那样，分辨率是 480x800。这足以支持 480p DVD 电影，但不足以支持 740p 或 1080p HD 标准。不过，对于手机来说，DVD 画质已经很好了！当旋转到横向模式时，800x480 对于游戏来说也是大量的屏幕空间。

你可以快速轻松地修改顶部的标签，并尝试左侧工具箱中的设计控件。在这里，你可以看到应用程序标题和页面标题已被重命名，并且一些图像和形状已添加到页面中。再次按 F5 将在模拟器中打开它，如图 2.5 所示。

现在你已经看到 Expression Blend 更加面向设计师的编辑器能实现什么，让我们来看看 Visual Studio 2010 中的同一个 Silverlight 项目。

## Silverlight 项目

WP7 的 Silverlight 运行时支持多种令人印象深刻的媒体类型，包括多种不同的音频和视频编解码器、矢量图形、位图图形和动画。这应该会引起任何合格游戏开发者的警觉！Silverlight 为 Web 带来了一些高度交互的输入机制，包括加速度计运动检测、多点触控输入（针对支持该功能的设备），

摄像头、麦克风输入以及各种手机类功能（例如访问通讯录和拨号）。

![](img/d41fcfb94f02022f7416ccf67661ae3f_41_0.png)

图 2.5 使用 Expression Blend 可以轻松快速地对页面进行更改。

要了解您首选的 Web 浏览器是否支持 Silverlight，请访问安装程序网页 http://www.microsoft.com/getsilverlight/get-started/install。

下面列表中特定于 Silverlight 的 Visual Studio 2010 项目模板以粗体突出显示。这些与 Expression Blend 中显示的项目模板相同！

- Windows Phone 应用程序 (Visual C#)
- Windows Phone 数据绑定应用程序 (Visual C#)
- Windows Phone 类库 (Visual C#)
- Windows Phone 全景应用程序 (Visual C#)
- Windows Phone 枢纽应用程序 (Visual C#)
- Windows Phone 游戏 (4.0) (Visual C#)
- Windows Phone 游戏库 (4.0) (Visual C#)
- Windows 游戏 (4.0) (Visual C#)
- Windows 游戏库 (4.0) (Visual C#)
- Xbox 360 游戏 (4.0) (Visual C#)
- Xbox 360 游戏库 (4.0) (Visual C#)
- 内容管道扩展库 (4.0)
- 空内容项目 (4.0) (Visual C#)

让我们在 Visual Studio 中快速创建一个项目，以便与 Expression Blend 进行比较。您会立即注意到，它不是同一个丰富的设计环境，而是更面向程序员的。

## 亲自动手

## 将 Visual Studio 与 Expression Blend 进行比较

让我们在 Visual C# 2010 中创建一个新项目，以便与 Expression Blend 进行比较。请执行以下步骤：

- 1. 使用“文件”>“新建项目”打开“新建项目”对话框。
- 2. 接下来，在“新建项目”对话框中，为项目选择目标文件夹并输入项目名称，如图 2.6 所示。

图 2.6 在 Visual C# 2010 Express 中创建新的 Silverlight 项目。

![](img/d41fcfb94f02022f7416ccf67661ae3f_42_0.png)

- 3. 单击“确定”按钮以生成图中所示的新项目。不太用户友好，是吧？首先，双击标签并不会使其可编辑，还有其他限制（与 Expression Blend 相比）。控件属性在哪里？哦，是的，在 Visual Studio 的“属性”窗口中。参见图 2.7。这也非常以数据为中心，程序员喜欢而设计师讨厌。左侧视图是页面在设备（或模拟器）上的显示方式；右侧视图是页面背后的类似 HTML 的源代码，可以进行编辑。

- 4. 使用“视图”菜单调出“属性”窗口（如果尚未可见）。在页面上选择一个控件，例如应用程序标题。在“属性”中向下滚动到“文本”属性，您可以在其中更改标签的文本，如图 2.8 所示。尝试各种属性以更改水平对齐方式、文本颜色等等。打开“工具箱”（位于 Visual Studio 左侧）以访问新控件，例如此处所示的椭圆控件。

![](img/d41fcfb94f02022f7416ccf67661ae3f_43_0.png)

图 2.7 新的 Silverlight 项目已创建。

![](img/d41fcfb94f02022f7416ccf67661ae3f_43_1.png)

图 2.8 向 Silverlight 页面添加内容。

## XNA 游戏工作室

XNA Game Studio 4.0 于 2010 年秋季发布。（从现在起，我们将其简称为“XNA”或“XNA 4.0”，尽管“Game Studio”是 SDK 的名称，“XNA”是整体产品名称。）XNA 4.0 对图形系统进行了多项新改进，但由于 Xbox 360 的硬件限制，XNA 仍基于 Direct3D 9（而不是较新的 Direct3D 10 或 11 版本）。这对初学者来说其实是个好消息，因为 Direct3D 9 比 10 或 11 更容易学习。尽管 XNA 将基于 C++ 的 DirectX 库抽象为基于 C# 的 XNA Framework，但要在 XNA 中构建功能强大的图形引擎，您仍然需要了解许多类 DirectX 的代码。虽然 XNA 4.0 添加了对 WP7 的支持，但同时也放弃了对 Zune（便携式多媒体和音乐播放器）的支持。

我有一台 Zune HD，它是一款很棒的设备！它可以播放 720p 高清电影，甚至可以通过适配器和 HDMI 线将其导出到高清电视。它播放音乐也很好。但是，像许多消费者一样，我并没有太多动力上网为 Zune 下载游戏。这当然纯粹是主观意见，但对于为 Zune 制作游戏付出努力的游戏开发者来说，这令人失望。幸运的是，代码库在很大程度上是相同的（多亏了 XNA 和 C#），因此这些 Zune 游戏现在可以轻松移植到 WP7。

渲染状态、枚举、返回值等在 XNA 中与 Direct3D 中相同，因此学习 Direct3D 书籍可能有助于提高您作为 XNA 程序员的技能！

Windows Phone 的项目模板可能会让您惊讶——只有两个！我们可以构建 Windows Phone 游戏或游戏库。所有其他模板都与 XNA 支持的其他平台相关。

- Windows Phone 应用程序 (Visual C#)
- Windows Phone 数据绑定应用程序 (Visual C#)
- Windows Phone 类库 (Visual C#)
- Windows Phone 全景应用程序 (Visual C#)
- Windows Phone 枢纽应用程序 (Visual C#)
- Windows Phone 游戏 (4.0) (Visual C#)
- Windows Phone 游戏库 (4.0) (Visual C#)
- Windows 游戏 (4.0) (Visual C#)
- Windows 游戏库 (4.0) (Visual C#)
- Xbox 360 游戏 (4.0) (Visual C#)
- Xbox 360 游戏库 (4.0) (Visual C#)
- 内容管道扩展库 (4.0)
- 空内容项目 (4.0) (Visual C#)

让我们为 Windows Phone 快速构建一个 XNA 项目，看看它是什么样子。在即将到来的章节中，我们肯定会大量进行此操作，因为 XNA 是我们的主要关注点（Silverlight 的介绍仅供好奇者参考——如需更完整、更深入的介绍，请获取一本全面的 Silverlight 或 Expression Blend 书籍。

## 亲自动手

## 创建您的第一个 XNA 4.0 项目

让我们在 Visual C# 2010 中创建一个新的 XNA 4.0 项目，以便与之前使用 Expression Blend 创建的项目进行比较。请执行以下步骤：

- 1. 创建新项目。这些教程将基于适用于 Windows Phone 的 Visual Studio 2010 Express。流程与使用专业版类似，但在“新建项目”对话框中您会看到更多项目模板。打开“文件”菜单并选择“新建项目”。“新建项目”对话框如图 2.9 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_45_0.png)

图 2.9 创建新的 XNA 4.0 项目。

- 2. 新项目已创建。请注意，从图 2.10 中可以看到为 XNA 项目自动生成的代码。如果您以前使用过 XNA，这不会令人惊讶——代码看起来与 Windows 和 Xbox 360 项目生成的代码完全一样！

图 2.10 新的 XNA 4.0 项目已创建。

![](img/d41fcfb94f02022f7416ccf67661ae3f_46_0.png)

- 3. 使用“生成”>“运行”或按 F5 运行项目。模拟器将启动，如图 2.11 所示。看起来不多——只是一个蓝屏！这正是我们想要看到的，因为我们还没有编写任何游戏代码。

- 4. 向内容项目添加 SpriteFont。在解决方案资源管理器中右键单击名为 XNA ExampleContent(Content) 的内容项目。选择“添加”>“新建项”，如图 2.12 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_47_0.png)

图 2.11 在 Windows Phone 模拟器中运行 XNA 项目。

![](img/d41fcfb94f02022f7416ccf67661ae3f_47_1.png)

图 2.12 向内容项目添加新项。

- 5. 在“添加新项”对话框中，从列表中选择“Sprite Font”项，如图 2.13 所示，并将文件名保留为 SpriteFont1.spritefont。

图 2.13 向项目添加新的 SpriteFont 内容项。

![](img/d41fcfb94f02022f7416ccf67661ae3f_48_0.png)

- 6. 创建字体变量。代码清单中的注释已删除，以使代码更易于阅读。我们将在下一小时深入探讨所有这些代码的用途，因此暂时无需理解所有代码。键入此处显示的两个新粗体代码行以添加字体变量。

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;

    //new font variable
    SpriteFont font;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }
}
```

- 7. 加载字体。在 LoadContent 方法中输入此处显示的两个新粗体行。

```
protected override void Initialize()
{
    base.Initialize();
}
```




```csharp
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    //load the font
    font = Content.Load<SpriteFont>("SpriteFont1");
}
```

```csharp
protected override void UnloadContent()
{
}
```

- 8. 在屏幕上打印一条消息。使用 SpriteBatch 和 SpriteFont 对象，我们可以打印任何文本消息。这是从 Draw 方法完成的——添加以粗体突出显示的代码。

```csharp
protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
        this.Exit();

    base.Update(gameTime);
}
```

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

    //print a message
    spriteBatch.Begin();
    string text = "HELLO FROM XNA!";
    Vector2 pos = font.MeasureString(text);
    spriteBatch.DrawString(font, text, pos, Color.White);
    spriteBatch.End();

    base.Draw(gameTime);
}
```

- 9. 使用 Debug、Start Debugging 或按 F5 运行程序。程序将在模拟器中启动，如图 2.14 所示。现在有一个大问题：字体太小，屏幕需要旋转到横向模式，这样我们才能读取！

- 10. 单击模拟器窗口，使小控制菜单出现在右上角。有两个图标可以将窗口向左或向右旋转，从而允许我们从竖向模式切换到横向模式。所有 XNA 项目默认都将以竖向模式启动。横向模式如图 2.15 所示。

FIGURE 2.14 欢迎消息在模拟器中显示——侧着的！

![](img/d41fcfb94f02022f7416ccf67661ae3f_50_0.png)

FIGURE 2.15 为 XNA 项目将模拟器窗口旋转到横向模式。

![](img/d41fcfb94f02022f7416ccf67661ae3f_50_1.png)

- 11. 放大字体。我们快完成了；这里我最后想向你展示一件事。打开你创建的字体文件 SpriteFont1.spritefont。将大小值从 14 改为 36。现在按 F5 重新运行项目。新的大字体如图 2.16 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_51_0.png)

FIGURE 2.16 放大字体以使其更易读。

## XNA 还是 Silverlight：最终结论？

我们现在已经看到了使用两种不同且有些竞争关系的工具（XNA 和 Silverlight）开发的两个项目。我们应该选择哪一个？在游戏开发方面，这实际上是个人偏好的问题。虽然由于其渲染能力，XNA 功能强大得多，但 Silverlight 也可以用于制作游戏，采用基于表单的控件编程。对于便携式触摸屏应用程序，答案显而易见：Silverlight。但对于严肃的游戏开发，XNA 是唯一的严肃选择。

### 摘要

我们介绍了有关 Visual Studio 2010、适用于 Windows Phone 的项目模板以及增值工具 Expression Blend 的大量信息。示例项目使用 Expression Blend 进行了展示，并附带了 Visual Studio 中的相应 Silverlight 项目，以及一个 XNA 项目。我们开局良好，已经编写了大量代码！在下一小时中，你将创建你的第一个 Windows Phone 游戏。

## 问答

Q. 鉴于 Expression Blend 在设计富媒体网页方面具有明显的吸引力，为什么有人会选择使用 Visual Studio 而不是 Expression Blend 来构建 Silverlight 网站？

A. Expression Blend 是设计师的工具。虽然它非常易于使用，并且对设计师更有用，但其超出 Blend 内置功能的能力存在一些限制，而 Visual Studio 项目则拥有用于更专业需求的附加库和 .NET，例如连接到数据库的商业网站。

Q. 鉴于在 Windows Phone 上运行的 XNA 游戏可以以横向或竖向模式运行，这两种屏幕方向各有哪些优缺点？

A. 答案不一。

## 研讨会

## 测验

- 1. Microsoft 的富 Web 内容运行时库的名称是什么？
- 2. 在 Windows Phone 上运行的 XNA 游戏的默认分辨率是什么？
- 3. 在 Windows Phone 上运行的 XNA 游戏的默认屏幕方向是什么？

## 答案

- 1. Silverlight
- 2. 800x480
- 3. 横向模式

## 练习

使用 Expression Blend 设计你自己的 Silverlight 驱动的网页，使其看起来像使用各种可用文本和图像控件的博客风格网站。

## 打印文本

本小时将 WP7 与 XNA 4.0 编程推进到下一个逻辑步骤。你已经学习了如何在 Visual C# 2010 中创建新的 Windows Phone 项目。在本小时中，我们将在学习字体和文本绘制代码的同时再次涉及该主题。在 XNA 程序中，用于处理文本和字体的功能实际上有很多有趣的特性。XNA 包含几种免版税字体，每种都可以用于以任何字体点大小绘制文本，并带有斜体和粗体等特殊效果。我们将探索字体系统的运行时功能，以不同颜色（包括 Alpha 混合）呈现文本、颜色动画，甚至缩放。

本小时你将学到：

- 创建 Font Demo 项目
- 向 Content 项目添加新字体
- 学习使用 SpriteFont 类
- 打印文本

### 创建 Font Demo 项目

乍一看，XNA 的文本输出功能似乎相当简单直接，但只要稍加了解和实验，我们就会发现 XNA 为在小型 Windows Phone 屏幕上打印文本提供了一些非常出色的功能。本书中的此处代码（如同其他地方一样）将是标准的“XNA”代码，这意味着在 XNA 支持的其他平台（即 Windows 和 Xbox 360）上，代码看起来也会相同。让我们先从创建项目开始。

在 XNA 中，字体只不过是一个文本文件——至少从程序员的角度来看是这样。当项目编译时，XNA 使用该文本文件在内存纹理上创建位图字体，并使用它在屏幕上打印文本。

这是一个耗时的过程，这就是为什么字体在程序启动时创建，而不是在运行时创建。让我们创建一个新项目并向其中添加字体。

### 亲自尝试

### 创建新的 XNA 项目

按照以下步骤在 Visual C# 2010 中创建新的 XNA 项目：

- 1. 启动适用于 Windows Phone 的 Visual Studio 2010 Express（或你正在使用的任何版本的 Visual Studio 2010）。

- 2. 从“开始”页或“文件”菜单中打开“新建项目”对话框，如图 3.1 所示。

FIGURE 3.1 创建 Font Demo 项目。

![](img/d41fcfb94f02022f7416ccf67661ae3f_54_0.png)

- 3. 从项目模板列表中选择 Windows Phone 游戏 (4.0)。

- 4. 为新项目输入名称（示例名为 Font Demo）。

- 5. 单击“浏览”按钮或直接输入文件夹名称来选择项目位置。

- 6. 单击“确定”以创建新项目。

Visual Studio 生成的新项目应与图 3.2 所示的项目类似。

![](img/d41fcfb94f02022f7416ccf67661ae3f_55_0.png)

FIGURE 3.2 新生成的 Font Demo 项目。

### 向 Content 项目添加新字体

此时，你可以按 F5 运行项目，但在 Windows Phone 模拟器中你只会看到一个蓝屏。这是因为我们还没有编写任何代码来绘制内容。在屏幕上打印文本之前，我们必须创建一个字体，并将其添加到 Content 项目中。

在 XNA 4.0 中，大多数游戏资源都会添加到解决方案中的 Content 项目，在那里它们会被编译或转换为 XNA 使用的格式。当我们提到使用 XNA 开发的 Windows Phone 游戏时，可能会使用“项目”这个通用术语，但解决方案中可能包含多个项目。“主项目”将是包含游戏源代码的项目。然而，某些资源可能仅位于源代码项目中，具体取决于代码如何访问这些资源。请将 Content 项目视为“托管”资源的容器。

> > **你知道吗？**
> > Visual Studio “解决方案”是游戏项目的整体包装器或容器，不应与其包含的“项目”混淆，后者包括包含游戏资源（位图文件、音频文件、3D 网格文件等）的 Content 项目。




在这个示例中，解决方案和主项目都称为“字体演示”，因为 Visual Studio 在生成新解决方案时为两者使用相同的名称。现在，让我们向 Content 项目添加一个新字体。请记住，Content 项目是存放所有游戏资源的地方。

- 1. 在解决方案资源管理器中选择 Content 项目以将其高亮显示，如图 3.3 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_56_0.png)

- 2. 打开“项目”菜单并选择“添加新项”。或者，你可以在解决方案资源管理器中右键单击 Content 项目（Font DemoContent (Content)）以打开上下文菜单，选择“添加”、“新建项”。

- 3. “添加新项”对话框（如图 3.4 所示）出现。从列表中选择 Sprite 字体。保持名称不变（SpriteFont1.spritefont）。

![](img/d41fcfb94f02022f7416ccf67661ae3f_56_1.png)

一个新的 .spritefont 文件已添加到 Content 项目中，如图 3.5 所示。Visual Studio 会立即打开新文件，以便你可以对字体详细信息进行任何所需的更改。默认字体名称为 Segoe UI Mono，这是一种等宽字体。这意味着字体中的每个字符都具有相同的宽度（占用相同的水平空间）。有些字体是比例字体，这意味着每个字符的宽度不同（例如，“W”和“I”的间距就差别很大）。

![](img/d41fcfb94f02022f7416ccf67661ae3f_57_0.png)

SpriteFont1.spritefont 文件只是一个文本文件，类似于 C# 源代码文件，但它采用 XML（可扩展标记语言）格式。你可以在 .spritefont 描述符文件中尝试字体选项，但通常你需要更改的字段只有 FontName 和 Size。删除所有内容后，字体文件如下所示：

```
<?xml version="1.0" encoding="utf-8"?>
<XnaContent xmlns:Graphics="Microsoft.Xna.Framework.Content.Pipeline.Graphics">
<Asset Type="Graphics:FontDescription">
<FontName>Segoe UI Mono</FontName>
<Size>14</Size>
<Spacing>0</Spacing>
<UseKerning>true</UseKerning>
<Style>Regular</Style>
<CharacterRegions>
<CharacterRegion>
<Start>32</Start>
<End>126</End>
</CharacterRegion>
</CharacterRegions>
</Asset>
</XnaContent>
```

Visual Studio 解决方案（.sln）和项目（.csproj）文件也包含 XML 格式的信息！

## 表 3.1 XNA 字体

| 字体名称 | 字体名称 | 字体名称 |
| :--- | :--- | :--- |
| Andy Bold | Jing Jing | Kootenay |
| Lindsey | Miramonte | Miramonte Bold |
| Moire Bold | Moire ExtraBold | Moire Light |
| Moire Regular | Motorwerk | News Gothic |
| News Gothic Bold | OCR A Extended | Pericles |
| Pericles Light | Pescadero | Pescadero Bold |
| Quartz MS | Segoe Keycaps | Segoe Print |
| Segoe Print Bold | Segoe UI Mono | Segoe UI Mono Bold |
| Wasco Sans | Wasco Sans Bold | Wasco Sans Bold Italic |
| Wasco Sans Italic | | |

出于实际目的，“解决方案”和“项目”是可互换的术语，指代同一事物。本书不会试图对它们进行区分。

## 学习使用 SpriteFont 类

我们可以在 XNA 项目中创建任意数量的字体，并随时使用它们以不同的样式打印文本。对于项目中要使用的每种字体，请创建一个新的 .spritefont 文件。文件名用于加载字体，如下文所示。即使你想以不同的磅值使用相同的字体样式，也必须创建单独的 .spritefont 文件（尽管我们将学习如何将字体缩放为渲染选项）。

## 亲自试一试

### 加载 SpriteFont 资源

要使用 SpriteFont 资源，首先在程序顶部添加一个变量。让我们来看看步骤：

- 1. 添加一个名为 SpriteFont1 的新变量。如果需要，可以为该变量指定不同的名称。这里仅出于说明目的，将其命名为与资源相同的名称，以关联两者。

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;

    //create new font variable
    SpriteFont SpriteFont1;
}
```

- 2. 使用 SpriteFont1 变量创建（实例化）一个新对象，并同时使用 Content.Load() 方法加载字体。注意括号中的类名 <SpriteFont>。如果你不熟悉模板编程，这可能看起来有点奇怪。这种编码方式使代码更整洁，因为无论你指示 Content.Load() 方法加载什么类型的对象，其调用方式都相同。

```
protected override void LoadContent()
{
    // Create a new SpriteBatch, which can be used to draw textures.
    spriteBatch = new SpriteBatch(GraphicsDevice);

    // TODO: use this.Content to load your game content here
    SpriteFont1 = Content.Load<SpriteFont>("SpriteFont1");
}
```

如果 Content 类不使用带模板的 Load() 方法，我们将需要为每种游戏资源类型调用不同的方法，例如 Content.LoadSpriteFont()、Content.LoadTexture2D() 或 Content.LoadSoundEffect()。

在这里使用 Load() 的模板形式还有另一个重要原因：我们可以创建自己的自定义内容加载器来加载自己的资源文件！XNA 凭借此功能具有很强的可扩展性。假设你想加载由自定义关卡编辑器工具保存的数据文件。与其手动将关卡文件转换为 XNA 已经可以读取的文本或 XML，不如直接编写自己的自定义内容加载器，然后使用类似这样的代码来加载它：

```
Content.Load<Level>("level1")
```

能够编写这样的代码非常强大，并体现了类似于“后期绑定”的概念。这意味着 C# 编译器在编译时可能不知道某一行代码所引用的确切对象类型，但该问题会在程序运行时稍后解决。这里发生的情况并不完全如此，但这是一个类似的概念，也是我能想到的模板编程最简单的示例。

这些只是可能性。让我们回到手头的 SpriteFont 代码！

## 打印文本

现在我们已经加载了 .spritefont 资源文件，并且 XNA 在运行 LoadContent() 中的代码后已在内存中创建了位图字体，该字体可供使用。我们可以使用 SpriteFont 对象通过 SpriteBatch.DrawString() 在屏幕上打印文本。请务必始终在任何绘制代码周围配对使用 SpriteBatch.Begin() 和 SpriteBatch.End() 语句。

该指令同时适用于文本和精灵，我们将在第 5 小时“绘制位图”中学习相关内容。

### 打印文本

以下是使用我们创建的新字体在屏幕上打印一些文本的步骤：

- 1. 在代码清单中向下滚动到 Draw() 方法。
- 2. 添加以粗体显示的代码。

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

// TODO: Add your drawing code here

string text = "This is the Segoe UI Mono font";
Vector2 position = new Vector2(20, 20);

spriteBatch.Begin();
spriteBatch.DrawString(SpriteFont1, text, position, Color.White);
spriteBatch.End();

base.Draw(gameTime);
```

按 F5 运行程序。WP7 模拟器将启动，如图 3.6 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_61_0.png)

图 3.6 在字体演示程序中打印文本。

此处使用的 `SpriteBatch.DrawString()` 版本是该方法的最简单版本，但还有其他重载版本可用。*重载方法*是指类似于 `DrawString()` 的方法，它具有两个或多个不同的参数集，以使其对程序员更有用。实际上，`DrawString()` 有六个版本。以下是使用第六个也是最复杂的版本的示例。运行时，文本输出的变化非常显著，如图 3.7 所示！

```
float rotation = MathHelper.ToRadians(15.0f);
Vector2 origin = Vector2.Zero;
Vector2 scale = new Vector2(1.5f, 5.0f);
spriteBatch.DrawString(SpriteFont1, text, position, Color.White,
    rotation, origin, scale, SpriteEffects.None, 0.0f);
```




## 图 3.7 尝试不同的 DrawString() 选项

![](img/d41fcfb94f02022f7416ccf67661ae3f_62_0.png)

## 摘要

在本小时中，您已经了解到，XNA 的字体支持需要一点时间来设置，但添加字体后，即可使用一些非常有用且多功能的文本打印功能。我们可以通过 SpriteFont.DrawString() 方法打印文本，可用选项很多，例如字体缩放和不同颜色。

## 问答

Q. 如果我想在游戏中使用我非常喜欢的自定义 TrueType 字体（.ttf）文件，该怎么办？
A. 您可以将字体文件包含在项目目录中，当您尝试使用 Content.Load() 加载它时，XNA 会查找它。只需小心，不要将任何未经授权的字体文件与您的游戏一起分发。XNA 包含的字体是免费的，但并非所有字体文件都是公共领域。许多 Windows 字体（例如 Times New Roman）都有许可，不能与游戏一起分发。

Q. 我如何打印居中于屏幕的消息？
A. 请查看 SpriteFont.MeasureString() 方法，它返回一个包含字符串尺寸的 Vector2，您可以根据屏幕宽度和高度以及文本使用它来居中文本。

## 研讨会

## 测验

1. 加载字体应使用哪个版本的 Content.Load<>()？
2. 哪个类包含用于基于字体打印文本的 DrawString() 方法？
3. XNA 4.0 自带多少个免版税字体？

## 答案

1. Content.Load<SpriteFont>()
2. SpriteBatch
3. 28

## 练习

为进一步学习，尝试向本小时创建的项目添加更多字体，然后尝试 .spritefont 文件中的不同选项，例如名称和大小，并以不同颜色打印每种字体。另外，尝试 DrawString() 的不同重载，找到您最喜欢的一个。

本页故意留空

## 第 4 小时

## 获取用户输入

本小时您将学习：

- 探索触摸屏输入
- 模拟触摸输入
- 在触摸屏上使用手势

本小时深入探讨 XNA Game Studio 4.0 的用户输入系统，仅强调与 Windows Phone 相关的功能。就手机输入而言，我们实际上要容易一些，因为只有一种实用的输入形式——触摸屏。只有一种输入形式，我们的游戏将不得不将屏幕视为离散方块的数组，更像是一个方块网格。使用手指时，几乎不可能获得精确的像素位置！可以通过取表示“触摸”事件的小矩形或圆形区域的中心来确定大致位置，但这与鼠标输入截然不同。但就所有实际目的而言，屏幕上的单一点最终确实代表触摸或轻触位置。本小时将探讨这些问题及其他内容。

## 探索 Windows Phone 触摸屏输入

编程游戏的输入系统确实需要大量的前期设计考虑，因为我们真正能使用的只有触摸屏！哦，有一个加速度计可以用于输入，但使用加速度计来读取手机方向（手持手机的角度和位置）的游戏很少见，往往是小众游戏。就所有实际目的而言，触摸屏被视为没有可见鼠标光标的鼠标输入。与使用过 Xbox 360 或其他控制台的人相比，Windows 程序员调整起来会稍微困难一些，因为后者已经需要调整对用户输入的假设。Windows 游戏轻而易举，拥有 100 多个键盘按键、鼠标和可选控制器！那是大量的输入！然而，在 Windows Phone 上，我们只有触摸屏。因此，我们需要充分利用它，并牢记用户的手指相比鼠标光标的精确输入来说相当大。

为了检测游戏输入，最明显的方法可能是只检测触摸位置并将其转换为平均坐标——就像鼠标输入一样。但是，Windows Phone 触摸屏支持多点触控，而不仅仅是单点触控输入。虽然与平板电脑或 PC 屏幕相比屏幕非常小，但它仍然能够同时检测多达四个手指的输入。要开发多点触控游戏，您需要实际的 Windows Phone 硬件——真实手机或解锁的开发机型（无电话服务）。

多点触控是新手机的一项重要功能！但是，就我们在此的目的而言，我们只关心单个手指的单次“轻触”输入，在模拟器中用鼠标移动来模拟。我们可以用鼠标单击进行单次轻触，或通过触摸屏幕并移动手指来进行拖动操作。同样，在模拟器上进行开发时，这必须使用鼠标完成（除非您的 Windows 系统使用触摸屏！）。

> **注意！**
> 如果没有多点触控屏幕的 Windows 开发系统或实际的 Windows Phone 设备，您将无法在模拟器中测试多点触控。

### 模拟触摸输入

在使用 XNA 的 WP7 设备上进行触摸输入的关键是一个名为 TouchPanel 的类。WP7 项目中不可用鼠标、键盘和 Xbox 360 控制器输入的 XNA 服务。因此，对大多数 XNA 程序员来说，TouchPanel 将是一种新体验。别担心；如果我们不利用多点触控功能，它与鼠标代码类似。

TouchPanel 类包含一个非常有趣的属性，我们可以解析——MaximumTouchCount 表示设备一次可以处理的触摸输入数量。

我们需要用于触摸输入的第二个类称为 TouchCollection。顾名思义，这是在运行游戏时解析 TouchPanel 后将被填充的集合。TouchCollection 具有一个 State 属性，类似于 MouseState，带有枚举值 Pressed、Moved 和 Released。

## 亲自试一试

## 触摸演示项目，逐步指南

让我们创建一个示例项目来试用一些代码。此时我将跳过通常的新项目说明，因为到现在步骤应该很熟悉了。只需创建一个新项目并添加一种字体，以便我们可以在屏幕上打印一些内容。本示例中我使用了 Moiré Bold 24 作为字体。

1. 添加一些用于文本输出所需的变量。（触摸屏输入系统的代码将很快添加。）

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;

    SpriteFont MoiréBold24;
    Vector2 position;
    Vector2 size;
    string text = "Touch Screen Demo";
}
```

2. 初始化程序中使用的字体和变量。

```csharp
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);

    MoiréBold24 = Content.Load<SpriteFont>("MoiréBold24");

    size = MoiréBold24.MeasureString(text);
    Viewport screen = GraphicsDevice.Viewport;
    position = new Vector2((screen.Width - size.X) / 2,
        (screen.Height / size.Y) / 2);
}
```

3. 编写获取触摸输入的更新代码。

```csharp
protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
        this.Exit();

    //get state of touch inputs
    TouchCollection touchInput = TouchPanel.GetState();

    //look at all touch points (usually 1)
    foreach(TouchLocation touch in touchInput)
    {
        position = new Vector2(touch.Position.X - size.X / 2,
        touch.Position.Y - size.Y / 2);
    }
    base.Update(gameTime);
}
```

4. 在触摸坐标处在屏幕上打印消息。

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

    spriteBatch.Begin();
    spriteBatch.DrawString(MoiréBold24, text, position, Color.White);
    spriteBatch.End();

    base.Draw(gameTime);
}
```

图 4.1 显示了程序在 WP7 模拟器中运行的输出。虽然静态图不显示移动，但消息“触摸屏演示”会随触摸输入在屏幕上移动。在真实的 Windows Phone 设备上，这将使用屏幕上的手指输入。

![](img/d41fcfb94f02022f7416ccf67661ae3f_68_0.png)

> Windows Phone 硬件规范要求至少支持四个同时触摸屏输入！

## 如何模拟更多输入

如果您确实有一个出色的多点触控游戏设计，但无法测试它（也就是说，您没有 WP7 设备或用于 Windows 的触摸屏



PC)？另一种方法是为每个手指使用*模拟输入*来开发和测试你的游戏，然后在模拟器中分别测试每个输入。这实际上效果相当好！假设你的游戏需要一个输入来在屏幕上左右移动飞船，另一个输入来发射武器。简单的方法是让飞船的移动保持不动（大概在屏幕中心且不移动）来测试发射输入。当那个工作得令人满意后，你可以测试带有随机或固定射击间隔的左右移动输入。大多数开发者都会这样处理这个问题。

## 在触摸屏上使用手势

TouchPanel 类的一个相关功能是手势界面。这对于 WP7 游戏来说可能是一个非常*棒*的功能，所以不要错过！手势本质上是用手进行的非语言交流。触摸屏上的手势可能是将一个对象在屏幕上弹开，而不是拖动到你想要它去的确切位置。与其手动将某物向一个方向或另一个方向移动，不如只是*弹开它*向大致方向。因此，游戏需要根据游戏的用户界面设计来解释手势。

由于手势输入可以代替触摸输入，你可能想直接使用手势输入。如果你的游戏只需要单点触摸输入，轻点手势可以代替之前看到的类似鼠标的触摸代码。两种方法的主要区别在于，手势输入*不*支持多点触摸。

XNA 使用与触摸输入相同的 TouchPanel 类来支持手势。以下是 GestureType 枚举的内容：

- None
- Tap
- DoubleTap
- Hold
- HorizontalDrag
- VerticalDrag
- FreeDrag
- Pinch
- Flick
- DragComplete
- PinchComplete

> 基于手势的输入*不*支持多点触摸。一次只能使用一个手势（一根手指）。

要使用手势输入，我们必须启用它，因为手势输入不是自动的。如果默认启用所有手势，输入会出现明显问题，因为在使用大量“拖拽”样式输入来移动和与游戏交互的游戏中，弹动手势会导致游戏行为异常。即使是最简单的街机或益智游戏也会将手指在屏幕上的一些拖动解释为输入，如果预期的移动太快，这可能会被误认为是弹动。要同时启用轻点和弹动手势，请将此行添加到构造函数 Game1() 或 LoadContent() 中：

```
TouchPanel.EnabledGestures = GestureType.Tap | GestureType.Flick;
```

可以将一个简单的示例添加到 Touch Demo 的 Update() 方法中，以查看其工作原理。请注意，第一个条件是必需的。在没有可用手势时尝试读取手势会导致异常！

```
if (TouchPanel.IsGestureAvailable)
{
    GestureSample gesture = TouchPanel.ReadGesture();
    if (gesture.GestureType == GestureType.Tap)
    {
        position = new Vector2(gesture.Position.X - size.X / 2,
            gesture.Position.Y - size.Y / 2);
    }
}
```

运行这段代码，你可能会惊讶地发现，轻点手势更像鼠标点击并释放事件。点击拖动不会产生该手势！你可以通过注释掉 Touch Demo 程序中的触摸输入代码，只运行手势代码来亲自验证。如果你对手势输入非常感兴趣，真正的 WP7 设备是必备的！模拟器无法满足需求。如果你是为了盈利进行 WP7 开发，购买开发设备或实际的 Windows Phone 设备（带运营商订阅）是一项不错的投资。

## 总结

在使用传统键盘和鼠标之后，触摸输入对游戏设计师来说可能非常令人满意，因为它为游戏提供了非常创意的输入形式的潜力。虽然常规多点触摸输入将是大多数 Windows Phone 游戏的常态，但使用手势的能力也可能证明很有趣。

## 问答

Q. 开发 Windows Phone 多点触摸游戏有哪些选项？
A. 需要硬件触摸屏，可以在 Windows 开发 PC（通过模拟器和触控敏感屏幕）或实际的 Windows Phone 设备上使用。模拟器无法在非触摸屏上测试多点触摸。

Q. 开发者在计划将游戏从 Windows 或 Xbox 360 移植到小型 Windows Phone 平台时，也许应该考虑的最大问题是什么？
A. 除了缩小图形和更小屏幕尺寸这一最明显的问题外，最具挑战性的问题是将键盘和鼠标或控制器输入转换为触摸屏输入。

## 研讨会

### 测验

- 1. 提供多点触摸输入的 XNA 类名称是什么？
- 2. 存储每个触摸位置位置的集合名称是什么？
- 3. 哪个手势相当于鼠标点击或触摸位置？

### 答案

- 1. TouchPanel
- 2. TouchLocation
- 3. GestureType.Tap

### 练习

本小时的示例程序导致一条文本消息在屏幕上跟随触摸输入。修改示例，使得当用户触摸它时，文本消息看起来是“选中”的。选择可能是以较大的比例绘制文本或更改字体颜色，或两者兼而有之。

此页故意留空

## 绘制位图

### 本小时你将学到：

- 将位图文件添加到项目
- 加载位图
- 绘制位图
- 透明度

本小时将深入探讨游戏编程中最重要的主题之一：位图。位图是一种 2D 图像，在 3D 编程领域中也称为纹理。位图图像可以在内存中创建，但更常见的是从现有的位图文件加载。最常见的文件类型是 BMP、PNG 和 JPG。对于游戏，我们需要高质量且无有损压缩（即更改像素以缩小文件大小）的位图。BMP 格式确实效果不错，但近年来由于格式不兼容（例如某些 BMP 文件支持 Alpha 通道，而某些不支持）而失去了青睐。一个很好的折中方案是 PNG 格式，它提供了适中的文件大小和 32 位 ARGB 颜色。为了讨论方便，无论文件格式如何，图像都将简称为“位图”。在本小时，我们将学习将位图文件添加到 Content 项目，然后加载和绘制它们。这是大多数游戏的基础！

## 将位图文件添加到 XNA 项目

位图编程是精灵编程的前身，而精灵编程正是我们真正想要去的地方，以便绘制游戏角色、飞船或游戏所需的任何东西。仅凭位图无法绘制 3D 形状，尽管位图在 3D 渲染中用作纹理。纹理是包裹在 3D 形状周围的图像，例如树木、汽车或人形。贴图可能会相当复杂！幸运的是，我们将在以后的小时中从 3D 的基础开始，学习如何使用灯光和特效进行绘制。但首先我们需要学习 2D 或位图编程。

在 XNA 中，我们可以用位图做很多事情！我渴望立即深入高级渲染内容，但我们将以稳定的节奏开始，先学习基础知识。在下一个小时，我们将用位图做一些非常有趣的事情，比如缩放和旋转。

我们需要为位图编程的探索创建一个新项目。让我们从一个新项目开始。

## 亲自动手

## 将位图资产添加到 XNA 项目

按照以下步骤创建 Bitmap Demo 项目，我们将在本小时学习如何加载和绘制位图时将其用作示例：

- 1. 创建一个名为 Bitmap Demo 的新 Windows Phone (4.0) 项目。
- 2. 创建或查找包含你想要绘制的图像的位图文件。示例使用一艘飞船的图像，你可以借用。位图文件是一个带有透明区域（通过 Alpha 通道）的 32 位 PNG。我们将在即将到来的章节中更详细地介绍透明度。

> 这艘飞船位图由 Ron Conley 为一款名为 Starlight—The Lost Colony 的免费游戏创建，可以从 www.starlightgame.com 下载。

- 3. 在解决方案资源管理器中右键单击 Content 项目（它被称为 Bitmap Demo-Content (Content)），如图 5.1 所示。从弹出的上下文菜单中，选择“添加” > “现有项”。

图 5.1 将现有位图文件添加到项目中。

![](img/d41fcfb94f02022f7416ccf67661ae3f_74_0.png)




将文件添加到 Content 项目的一种可选（且更简单）的方法是，直接将其从 Windows 资源管理器拖到解决方案资源管理器中的 Content 项目上。

- 4. 应该会弹出“添加现有项”对话框。选择要添加到项目的位图文件。文件将添加到项目中，如图 5.2 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_75_0.png)

图 5.2 ship.png 文件已添加。

- 5. 如果“属性”窗口不可见，请使用“视图” > “属性窗口”打开它。当你在 Content 项目中选择资源文件时，将显示该文件的属性。请注意 ship.png 的属性。Content Importer 和 Content Processor 属性均自动设置为“Texture - XNA Framework”。这意味着 XNA 已识别文件类型，并将其作为纹理进行处理。如果你查看下拉列表中的其他项目，应该会找到以下内容：

- 效果 - XNA Framework
- Autodesk FBX - XNA Framework
- 精灵字体描述 - XNA Framework
- WAV 音频文件 - XNA Framework
- WMA 音频文件 - XNA Framework
- WMV 视频文件 - XNA Framework
- XACT 项目 - XNA Framework
- X 文件 - XNA Framework
- XML 内容 - XNA Framework

这些是 XNA 自动识别的资源文件类型。你也可以创建自定义内容导入器，将任何类型的数据文件转换为可与 XNA 配合使用的格式——尽管你仍需编写代码来读取文件。在即将到来的章节中，我们将使用此列表中大部分项目的资源文件。

## 将位图文件作为资源加载

添加到项目中的位图文件名称很重要，但扩展名不重要。前面“亲自动手”教程中添加的 ship.png 文件在编译时会转换为名为 ship.xnb 的文件，并在内容管理器中按名称“ship”进行识别。让我们看看如何加载位图。

### 亲自动手

### 编写代码以加载位图文件

按照以下步骤编写加载位图文件的代码：

- 1. 在 Game1 类定义的顶部附近（即其他全局变量所在的位置）添加两个新变量，如所示。第一个变量的类型为 Texture2D，这是用于位图的类。第二个变量是 Vector2，用于跟踪位图在屏幕上的位置。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;

    //texture variable
    Texture2D shipImage;

    //position variable
    Vector2 shipPos;
}
```

- 2. 在 LoadContent() 方法中加载“ship”位图，并将位置设置为 (0,0)。

```csharp
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);

    //load the ship bitmap
    shipImage = Content.Load<Texture2D>("ship");
    shipPos = Vector2.Zero;
}
```

如果 XNA 在程序的主 LoadContent() 方法中无法找到代码尝试通过 Content.Load() 加载的资源文件，将生成异常错误！

## 使用 SpriteBatch 绘制位图

将位图文件作为资源项添加到 Content 项目，添加变量，并将位图加载为 Texture2D 后，我们现在可以将位图绘制到屏幕上。为此，我们需要跳转到 Draw() 方法。以下是绘制位图的最简单方法：

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

    //begin drawing
    spriteBatch.Begin();

    //draw the bitmap
    spriteBatch.Draw(shipImage, shipPos, Color.White);

    //finish drawing
    spriteBatch.End();

    base.Draw(gameTime);
}
```

该程序的输出如图 5.3 所示。

SpriteBatch 是 XNA 的核心类，可以绘制位图和文本，并提供多种 Draw() 和 DrawString() 方法的变体。在下一小时中，我们将广泛使用 SpriteBatch.Draw()，探索其所有功能。让我们在这里查看 Draw() 的所有重载变体，以了解这些功能。我们将在下一小时中更详细地研究这些内容。

第一个参数始终是 Texture2D。第二个参数始终是目标——可以是 Rectangle 或 Vector2。在这两个参数之外，还有各种参数，使得可以执行以下操作：

- 旋转
- 缩放
- 动画
- 水平翻转
- 垂直翻转

图 5.3 位图演示程序。

![](img/d41fcfb94f02022f7416ccf67661ae3f_78_0.png)

我们将在即将到来的章节中学习使用这些特效，同时也将一探 SpriteBatch.Begin() 和 SpriteBatch.End() 方法的内部机制——到目前为止，这些方法一直颇具神秘感。我们目前只使用了第二个版本，尽管第一个版本也足够容易理解。第 3 到 7 个重载将在下一小时中进行考察，其余内容将随后深入探讨，因此可以将此视为仅是一个预览！部分代码可能难以阅读，因为这些是方法的定义。我之所以现在对 Draw() 进行如此详细的介绍，是因为我们将大量使用它！

```csharp
public void Draw(Texture2D texture, Rectangle destinationRectangle,
Color color);

public void Draw(Texture2D texture, Vector2 position, Color color);

public void Draw(Texture2D texture, Rectangle destinationRectangle,
Rectangle? sourceRectangle, Color color);

public void Draw(Texture2D texture, Vector2 position,
Rectangle? sourceRectangle, Color color);

public void Draw(Texture2D texture, Rectangle destinationRectangle,
Rectangle sourceRectangle, Color color, float rotation,
Vector2 origin, SpriteEffects effects, float layerDepth);

public void Draw(Texture2D texture, Vector2 position,
Rectangle sourceRectangle, Color color, float rotation,
Vector2 origin, float scale, SpriteEffects effects, float layerDepth);

public void Draw(Texture2D texture, Vector2 position,
Rectangle? sourceRectangle, Color color, float rotation,
Vector2 origin, Vector2 scale, SpriteEffects effects,
float layerDepth);
```

## 绘制带透明度的位图

本小时示例中使用的 ship.png 文件包含 alpha 通道，绘制时不会显示位图中实际船体周围的背景像素。让我们学习如何创建 alpha 通道。我将使用 Gimp，因为它是一款免费的图形编辑器，并且具有许多与超级强大的 Adobe Photoshop 类似的功能（从 www.gimp.org 下载 Gimp）。

如果图像具有 alpha 通道，XNA 将透明地绘制它，我们无需做任何额外操作即可实现这一点。这对 XNA 游戏程序员来说确实简化了生活：如果你向 XNA 提供包含透明像素的位图文件，它将带透明度绘制该图像。

> 我使用过许多图形编辑器，包括 Photoshop、PaintShop Pro、Corel-DRAW 和 Gimp。虽然每个编辑器的行为略有不同，但它们都共享一套类似的工具集，包括处理 alpha 通道的能力。此处针对 Gimp 的说明对于其他图形编辑器也基本类似。

### 亲自动手

### 创建 alpha 通道

让我们看看如何创建 alpha 通道。要为图像添加透明图层，你需要找到大多数图形编辑器中提供的“魔术棒”工具。

- 1. 选择“魔术棒”工具后，单击背景中的某个位置（背景应为纯色）。魔术棒会定位游戏对象的边缘并突出显示其周围的所有内容，如图 5.4 所示。另一种更精确的选择背景的方法是使用“拾色器”或“按颜色选择”工具。

- 2. 现在你有了可用的选区，可以创建图层蒙版。在 Gimp 中，打开“图层”菜单，选择“蒙版” > “添加图层蒙版”，如图 5.5 所示。

- 3. 将出现图 5.6 所示的“添加图层蒙版”对话框。选择“选区”选项，并勾选“反转蒙版”选项；然后单击“添加”按钮。

图 5.4 使用魔术棒工具查找游戏对象的边缘。

![](img/d41fcfb94f02022f7416ccf67661ae3f_80_0.png)

图 5.5 正在准备添加图层蒙版。

![](img/d41fcfb94f02022f7416ccf67661ae3f_80_1.png)

> **你知道吗？**
> 如果你有一张复杂的图像，并希望排除其中的许多部分以便选择真实图像的边界，则可以在按住 Shift 键的同时，使用“模糊选择”（或“魔术棒”）工具在图像的部分区域内单击，以添加新的选区。





![](img/d41fcfb94f02022f7416ccf67661ae3f_81_0.png)

### 图 5.6 “添加图层蒙版”对话框用于选择图层蒙版的选项。

4. 下一步是应用图层蒙版。你可以通过“图层”菜单，然后选择“蒙版” > “应用图层蒙版”，让 Gimp 应用该蒙版，如图 5.7 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_81_1.png)

### 图 5.7 应用新图层蒙版使其永久生效。

5. 在最后一幅图中（如图 5.8 所示），Alpha 通道已根据蒙版选择创建。小行星图像背后的棋盘格背景显示了透明区域。效果看起来非常不错！你可以将此图像加载到 XNA 项目中，它将带透明度绘制，因此图像的外边缘（即实色背景所在位置）不会覆盖屏幕的背景。请务必使用支持透明度且可与 XNA 配合使用的位图文件格式保存文件。最常见的格式是 PNG 和 TGA。

### 图 5.8 小行星图像现在带有蒙版透明图层。

![](img/d41fcfb94f02022f7416ccf67661ae3f_82_0.png)

## 摘要

本课时开启了一段贯穿本书其余部分的旅程。在接下来的章节中，我们的大部分注意力将集中在 2D 图形上，包括 SpriteBatch.Draw() 方法的所有变体以及可实现的特殊效果。能够将位图文件（包含透明度信息）添加到项目中，然后加载和绘制它，对每位 XNA 程序员来说都是必不可少的。

## 问答

问：透明度（通过 Alpha 通道）在游戏中使用的位图中非常重要。如果游戏角色在位图文件中未保存透明度，会发生什么情况？

答：角色周围的背景像素将被绘制，擦除背景，位图在屏幕上看起来像一张方形图像。

问：SpriteBatch 类为 XNA 游戏提供什么服务？

答：绘制位图和文本的能力。

## 研讨会

### 测验

- 1. XNA 支持的三种重要位图文件格式是什么？
- 2. 用于加载位图文件的 XNA 类名称是什么？
- 3. 包含内存中位图数据的 XNA 类名称是什么？

### 答案

- 1. BMP、PNG 和 JPG
- 2. ContentManager
- 3. Texture2D

### 练习

位图演示项目仅演示如何加载和绘制位图，由于需要保持简单，它功能不多！如果我们调整 shipPos 变量（一个 Vector2，如你所记得的），使其随触摸输入移动，会怎样？我们在前一课时学习了触摸输入，因此通过添加触摸输入代码来调整此程序应该相当容易。让位图精灵跟随屏幕上的用户触摸输入。

## 本页故意留空

# 第二部分

## 精灵编程

- 第 6 课时 将位图视为精灵 73
- 第 7 课时 转换精灵 89
- 第 8 课时 更多精灵转换：旋转和缩放 101
- 第 9 课时 高级线速和角速 117
- 第 10 课时 当对象碰撞时 131
- 第 11 课时 管理大量精灵 149
- 第 12 课时 精灵颜色动画 163
- 第 13 课时 精灵转换动画 181
- 第 14 课时 精灵帧动画 197
- 第 15 课时 转换帧动画 213
- 第 16 课时 带 Z 索引顺序的绘制 231

本页故意留空

## 第 6 课时

### 将位图视为精灵

### 本课时你将学到：

- 让位图“活”起来
- 绘制大量位图
- 全局变量的局限性
- 简单的 Sprite 类
- 绘制大量精灵

本课时继续通过 SpriteBatch 类探索 XNA 的位图绘制功能。正如我们在前一课时所学，位图是大多数 2D 和 3D 游戏的基础。虽然游戏可以仅使用 2D 矢量或 3D 线框来设计——也许以复古风格，向 1970 年代图形硬件尚未能够光栅化位图的游戏致敬——但在设计良好的游戏中，今天几乎没有理由使用线条。位图才是当今 2D 和 3D 游戏的主角。基于位图的 2D 游戏将拥有小型“平面”游戏角色、车辆或头像来表现游戏玩法，而基于网格和矩阵的 3D 游戏将拥有带有实时光照、反射和纹理凹凸等逼真表面效果的渲染对象。

### 让位图“活”起来

精灵是带有额外功能的位图。XNA 提供 SpriteBatch 类，通过 SpriteBatch.Draw() 方法绘制位图，该方法有多个重载变体。但尽管名字如此，SpriteBatch 并不能从游戏性角度为我们提供“精灵”功能。SpriteBatch 是一个渲染类，仅用于绘制，而不是用于“管理”传统上称为“精灵”的游戏实体。这种差异可能看起来很微妙，但实际上是一个重要的区别。SpriteBatch 这个类名可能有些不准确。名称中的“Batch”部分指的是绘制“位图”（而非精灵）的方式——成批绘制。也就是说，所有通过 SpriteBatch.Draw() 进行的位图绘制都会被放入队列，然后在调用 SpriteBatch.End() 时快速完成_所有_绘制。以这种方式一次执行多个绘制调用速度更快，因为显卡只需切换一次状态。每次调用 SpriteBatch.Begin() 和 SpriteBatch.End() 都涉及状态切换（在渲染方面非常缓慢）。状态切换越少越好！

SpriteBatch.Draw() 可以处理动画、旋转、缩放和平移（移动）。但是，如果没有属性，我们就必须编写自定义代码，仅使用全局变量来完成所有这些操作。这会变得很乏味！我们将通过编写一个仅使用全局变量的示例来看看有多乏味。然后，为了对比，我们将编写一个简单的 Sprite 类并转换程序。这不仅是为了说明面向对象编程有多有用（确实如此），更是为了展示 _为什么_ 我们需要为游戏性创建一个 Sprite 类。

SpriteBatch.Draw() 工作正常。我们不需要替代方案，因为它可以完成我们需要的任何事情。但是，绘制精灵的代码非常具体。如果我们不想手动绘制游戏中的每个角色、车辆或头像，就必须以某种方式自动化该过程。实现这一点的关键在于_属性_。属性是部分描述某事物的特征或特质。以人为例，一个属性可能是性别（男性或女性）；其他属性包括种族、身高、体重和年龄。没有单个属性能完全描述一个人，但当考虑所有（或大部分）属性时，你就能很好地了解那个人的样子。

对精灵来说，最简单、最常见的属性是它在屏幕上的位置。在前一课时中，我们使用名为 `Vector2 shipPos` 的变量来表示位图的位置，并使用名为 `Texture2D shipImage` 的变量来表示图像。这两个变量是游戏对象（一个用于科幻游戏的飞船）的属性。将这两个属性都放在 Sprite 类中管理，难道不是更容易吗？在这样做之前，让我们看看使用全局变量跟踪属性是否真的那么麻烦。

### 绘制大量位图

让我们创建一个简短示例。现在，只使用一个位图是轻而易举的事，因为只需调用一次 SpriteBatch.Draw()，只有一个位置变量和一个图像变量。当大约五个或更多位图需要被操作和绘制时，事情就会变得混乱。在此之前，管理四五个图像的变量还不算太糟，但随着数量增加，手动代码的数量会增长并变得难以处理（就像一把巨型双手剑）。

```
Vector2 position1, position2, position3, position4, position5;
Texture2D image1, image2, image3, image4, image5;
```

问题不仅在于声明和使用变量。在游戏源代码中，实际使用比这更多的变量的能力也是一个问题。但不管怎样，为了论证，我们还是试一下。图 6.1 显示了这个简短程序的输出，它是我们将在本课时创建的太阳系模拟的原型。源代码位于清单 6.1。

![](img/d41fcfb94f02022f7416ccf67661ae3f_89_0.png)

### 图 6.1 多位图演示程序。

### 清单 6.1 多位图演示程序的源代码，是更大项目的前身。

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Vector2 position1, position2, position3, position4, position5;
    Texture2D image1, image2, image3, image4, image5;
    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }
    protected override void Initialize()
    {
        base.Initialize();
    }
    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
```






```csharp
image1 = Content.Load<Texture2D>("sun");
image2 = Content.Load<Texture2D>("planet1");
image3 = Content.Load<Texture2D>("planet2");
image4 = Content.Load<Texture2D>("planet3");
image5 = Content.Load<Texture2D>("planet4");

position1 = new Vector2(100, 240-64);
position2 = new Vector2(300, 240-32);
position3 = new Vector2(400, 240-32);
position4 = new Vector2(500, 240-16);
position5 = new Vector2(600, 240-16);
}

protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
        ButtonState.Pressed)
        this.Exit();

    base.Update(gameTime);
}

protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);

    spriteBatch.Begin();
    spriteBatch.Draw(image1, position1, Color.White);
    spriteBatch.Draw(image2, position2, Color.White);
    spriteBatch.Draw(image3, position3, Color.White);
    spriteBatch.Draw(image4, position4, Color.White);
    spriteBatch.Draw(image5, position5, Color.White);
    spriteBatch.End();

    base.Draw(gameTime);
}
```

## 遇到全局变量的限制

“许多位图”演示程序处理起来并不太困难，对吧？我是说，只有五个位图需要绘制，所以我们需要五个位置变量。但如果有20个、50个或100个呢？面对如此多的游戏对象，用全局变量来管理它们全部是不可能的。更何况，当有更好的方法时，这样做是糟糕的编程风格。显然，我指的是数组和集合。但问题不仅在于全局变量的数量问题，如果我们想为每个对象添加另一个属性，那就要为那个新属性再添加20、50或100个变量！

让我们使用数组重写程序。本节稍后，我们将使用列表（一个容器类），但就下一步而言，数组更容易理解。下面是使用数组的新版本。新源代码见清单6.2。

### 清单6.2 重写程序的新源代码，以更高效地在数组中存储行星位图和向量。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Texture2D[] images;
    Vector2[] positions;
    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }
    protected override void Initialize()
    {
        base.Initialize();
    }
    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        images = new Texture2D[5];
        images[0] = Content.Load<Texture2D>("sun");
        images[1] = Content.Load<Texture2D>("planet1");
        images[2] = Content.Load<Texture2D>("planet3");
        images[3] = Content.Load<Texture2D>("planet2");
        images[4] = Content.Load<Texture2D>("planet4");
        positions = new Vector2[5];
        positions[0] = new Vector2(100, 240-64);
        positions[1] = new Vector2(300, 240-32);
        positions[2] = new Vector2(400, 240-16);
        positions[3] = new Vector2(500, 240-16);
        positions[4] = new Vector2(600, 240-16);
    }
    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
            this.Exit();
        base.Update(gameTime);
    }
    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();
        for (int n = 0; n < 5; n++)
        {
            spriteBatch.Draw(images[n], positions[n], Color.White);
        }
        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

当你检查此版本程序中的代码时，有什么突出之处？我注意到在LoadContent()中，初始化代码实际上比以前稍微复杂了一点，但Draw()中的代码更短了。我们不是在数代码行数，但在Draw()中，for循环可以用相同数量的代码容纳100个或1000个对象。这是此版本与前一版本之间最显著的区别——我们现在可以处理任意数量的对象。

我们可以通过为每个行星构建文件名，使LoadContent()中的代码更加简短。关键是让资源名称保持一致。因此，如果我们将“sun”重命名为“planet0”，那么加载资源就变成了一个简单的for循环。下面是一个改进：

```csharp
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);

    images = new Texture2D[5];
    positions = new Vector2[5];
    for (int n = 0; n < 5; n++)
    {
        string filename = "planet" + n.ToString();
        images[n] = Content.Load<Texture2D>(filename);
    }

    positions[0] = new Vector2(100, 240 - 64);
    positions[1] = new Vector2(300, 240 - 32);
    positions[2] = new Vector2(400, 240 - 32);
    positions[3] = new Vector2(500, 240 - 16);
    positions[4] = new Vector2(600, 240 - 16);
}
```

positions数组仍然必须手动设置，因为行星图像的大小不同。但我想我们也可以通过查看每个图像的宽度和高度来实现自动化。重点不仅仅是让代码更短，而是要找到改进代码的方法，使其更通用、更可重用、更易于修改。为资源文件使用一致的命名规范将大大有助于实现这一目标。

## 创建简单的精灵类

现在让我们尝试一些除了绘制固定图像之外实际上能做一些有趣事情的代码。我们将从创建一个简单的类来封装精灵开始，然后添加一些功能使Sprite类有用。这将是一个动手实践的章节，我们将分阶段构建Sprite类。如果你是经验丰富的程序员，可以跳过本节。

### 创建精灵类

让我们从一个新项目开始。项目类型和往常一样是Windows Phone (4.0)，名称是Sprite Demo。在Game1.cs文件中（即游戏的主源代码文件），我们将把新的Sprite类添加到文件顶部，位于Game1类之上。过一段时间后，Sprite类可以移到名为Sprite.cs的单独文件中。我在处理新类时觉得这样更方便。完整源代码见清单6.3。

类不需要存储在唯一的源代码文件中；这是保持大型项目整洁且更易于维护的做法。但在现有文件中定义新类是可以接受的（而且通常很实用）。当多个类关系密切且你希望更好地组织项目时，尤其如此。不过，对于大型类，最佳实践是将每个类定义在其自己的文件中。

### 清单6.3 包含精灵类的新项目源代码。

```csharp
public class Sprite
{
    public Texture2D image;
    public Vector2 position;
    public Color color;
}

public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport viewport;
    Sprite sun;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }
    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);

        //get screen dimensions
        viewport = GraphicsDevice.Viewport;

        //create sun sprite
        sun = new Sprite();
        sun.image = Content.Load<Texture2D>("sun");
        //center sun position on screen
        float x = (viewport.Width - sun.image.Width) / 2;
        float y = (viewport.Height - sun.image.Height) / 2;
        sun.position = new Vector2(x, y);

        //set color
        sun.color = Color.White;
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);

        spriteBatch.Begin();
        //draw the sun
        spriteBatch.Draw(sun.image, sun.position, sun.color);
        spriteBatch.End();

        base.Draw(gameTime);
    }
}
```

## 顺便说一句

本书中的代码清单省略了每个XNA项目开头的using语句，以及命名空间行和周围的括号，以便专注于程序的功能部分，仅当该代码由Visual Studio生成时才如此。你应该假设这些行是编译此处列出的每个示例所_必需的_。





## 作用域与清晰度

大多数类的诞生都是这样开始的，只有一些公共属性，这些属性同样可以定义在结构体中。事实上，如果你只是想为几个变量创建一个快速容器，并且不想处理类，那就大胆去做吧。结构体（定义为 struct）甚至可以拥有构造函数来初始化其属性，以及普通方法。但在结构体中，没有作用域；一切都是公共的。相比之下，类中的一切默认都是私有的。例如，这可以正常工作：

```
struct Sprite
{
    Texture2D image;
    Vector2 position;
    Color color;
}
```

但结构体的一个局限性是扩展空间；而使用类，我们可以修改作用域（这意味着更改单个属性和方法是否对类外可见）。在这个简单的层面上，类和结构体之间的差异非常小。一些程序员通过仅将结构体用作属性容器（没有方法），而将方法仅保留给定义的类来区分两者。这最终取决于你！

OOP（面向对象编程）“纯粹主义者”会要求我们的 image、position 和 color 属性使用私有作用域定义，并通过属性方法访问。属性变量和属性方法之间的区别在 C# 中比较模糊，而在 C++ 等更精确的语言中则非常明确。让我们看看当三个变量（image、position 和 color）转换为带有公共访问器方法的私有属性时，类会是什么样子。

```
public class Sprite2 //"good" OOP version
{
    Texture2D p_image;
    Vector2 p_position;
    Color p_color;

    public Texture2D p_image
    {
        get { return p_image; }
        set { p_image = value; }
    }
    public Vector2 position
    {
        get { return p_position; }
        set { p_position = value; }
    }
    public Color color
    {
        get { return p_color; }
        set { p_color = value; }
    }
}
```

### 顺便说一句

一般来说，我更倾向于不隐藏属性变量（例如 Sprite 类中的 public Texture2D image），因为以后访问属性只需要额外的代码。这同样是个人偏好的问题，可能取决于你的团队或雇主的编码标准。如果由你决定，只需专注于编写简洁、紧凑的代码，不要担心为他人使你的代码“OOP 安全”。

## 使用构造函数初始化 Sprite 类

与 Game1.cs 中定义的原始 Sprite 类相比，你觉得这个“安全”版本（重命名为 Sprite2 以避免混淆）如何？三个变量名都添加了“p_”（以反映它们现在是私有作用域），现在它们的位置是三个“正确定义”的属性。每个属性现在都有一个访问器方法（get）和一个修改器方法（set）。如果你偏爱这种更结构化的面向对象 C# 形式，我鼓励你继续做最适合你的事情。但为了清晰起见，我将使用带有更简单公共访问属性变量的原始 Sprite 版本。

让我们为 Sprite 类添加更多功能。目前，它只是三个变量的容器。构造函数是一种方法，当使用 new 运算符在运行时创建对象时会自动运行，例如：

```
Sprite sun = new Sprite();
```

带有括号的 Sprite() 表示一个方法——默认方法，因为它不需要参数。这是我们的：

```
public class Sprite
{
    public Texture2D image;
    public Vector2 position;
    public Color color;

    public Sprite()
    {
        image = null;
        position = Vector2.Zero;
        color = Color.White;
    }
}
```

这里，我们有一个新的构造函数，将类的属性初始化为某些初始值。这是为了避免以后如果忘记手动初始化它们而出现的问题。在我们的程序中，由于 color 自动设置为 Color.White，我们不再需要手动设置它，这在一定程度上清理了 LoadContent() 中的代码。

```
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);

    //get screen dimensions
    viewport = GraphicsDevice.Viewport;

    //create sun sprite
    sun = new Sprite();
    sun.image = Content.Load<Texture2D>("sun");

    //center sun sprite on screen
    float x = (viewport.Width - sun.image.Width) / 2;
    float y = (viewport.Height - sun.image.Height) / 2;
    sun.position = new Vector2(x, y);
}
```

## 使用抽象编写可重用代码

对于像 Sprite 这样的重要基础游戏类，一个通常的目标是至少在一定程度上抽象 XNA 代码，以使类尽可能独立。当你发现自己在多个平台上编写游戏时，这成为优先事项。在 XNA 家族中，我们有 Windows、Xbox 360 和 Windows Phone。但在更大范围内，将游戏移植到其他系统是相当常见的。在为不同平台（甚至不同语言，无论我们是否编写）重写 Sprite 类几次后，你开始看到不同系统之间的相似之处，并在编写游戏类时开始考虑这些相似之处。

我想在 Sprite 类中抽象的两个方面。首先是加载图像。这发生在 LoadContent() 中，当我们简单地将 image 属性暴露给 Content.Load() 时。其次是绘制精灵。这发生在 Draw() 中，同样是当我们暴露 image 属性时。为了正确地将类与 XNA 抽象分离，我们需要在 Sprite 类本身中拥有自己的 Load() 和 Draw() 方法。为此，Sprite 类必须能够访问 ContentManager 和 SpriteBatch。我们可以通过将这些必要的运行时对象传递给 Sprite 类构造函数来实现这一点。清单 6.4 包含了 Sprite 类的新源代码。

### 清单 6.4 扩展 Sprite 类的源代码。

```
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D image;
    public Vector2 position;
    public Color color;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        image = null;
        position = Vector2.Zero;
        color = Color.White;
    }

    public bool load(string assetName)
    {
        try
        {
            image = p_content.Load<Texture2D>(assetName);
        }
        catch (Exception) { return false; }
        return true;
    }

    public void Draw()
    {
        p_spriteBatch.Draw(image, position, color);
    }
}
```

将我们的新更改付诸实践（在清单 6.5 中）揭示了 LoadContent() 和 Draw() 中一些非常整洁的代码，输出如图 6.2 所示。

### 清单 6.5 对项目进行修改以支持新的 Sprite 功能。

```
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    viewport = GraphicsDevice.Viewport;

    //create sun sprite
    sun = new Sprite(Content, spriteBatch);
    sun.Load("sun");

    //center sun sprite on screen
    float x = (viewport.Width - sun.image.Width) / 2;
    float y = (viewport.Height - sun.image.Height) / 2;
    sun.position = new Vector2(x, y);
}

protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin();
    sun.Draw();
    spriteBatch.End();
    base.Draw(gameTime);
}
```

![](img/d41fcfb94f02022f7416ccf67661ae3f_99_0.png)

图 6.2 演示 Sprite 类。

## 错误处理

Sprite.Load() 方法通过 try...catch 块内置了错误处理。在 try 块中是对 Content.Load() 的调用。如果传递的资源名称未找到，XNA 会生成异常错误，如图 6.3 所示。我们不希望最终用户看到异常错误，在非常大的游戏项目中，资源文件被重命名并生成此类错误是相当常见的——追踪和修复此类常见错误本身就是开发过程的一部分。

为此，如果未找到资源，Sprite.Load() 中的代码会返回 false——而不是因异常错误而崩溃。问题是，我们无法从 LoadContent() 内部在出错时退出；XNA 处于不允许程序在该点终止的状态。我们需要做的是设置一个标志，并在 LoadContent() 运行完毕后检查它。

我有个主意。如果我们在游戏循环的预关闭过程中添加一个显示可选错误消息的功能，会怎样呢？它只需要检查此错误状态，然后打印全局 errorMessage 变量中的任何内容即可。然后用户阅读消息并通过关闭窗口手动关闭程序。让我们试一下；这不会成为未来章节中的永久功能，但如果你愿意，可以继续使用它。首先，我们需要一些新变量。





图 6.3 当找不到资源时会发生异常错误。

![](img/d41fcfb94f02022f7416ccf67661ae3f_100_0.png)

//experimental error handling variables
bool errorState;
string errorMessage;
SpriteFont ErrorFont;

接下来，我们对它们进行初始化。

public Game1()
{
    graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
    TargetElapsedTime = TimeSpan.FromTicks(333333);
    errorMessage = "";
    errorState = false;
}

而在 LoadContent() 中，我们需要捕获异常错误（注意，“sun”已临时重命名为 "sun1" 以演示异常错误）。

//create new sprite
sun = new Sprite(Content, spriteBatch);
if (!sun.Load("sun1"))
{
    errorState = true;
    errorMessage = "Asset file 'sun' not found.";
    return;
}

Draw() 是错误处理过程发挥作用的地方。

protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin();

    //experimental error handler
    if (errorState)
    {
        spriteBatch.DrawString(ErrorFont, "CRITICAL ERROR",
            Vector2.Zero, Color.Red);
        spriteBatch.DrawString(ErrorFont, errorMessage,
            new Vector2(0,100), Color.Red);
    }
    else
    {
        sun.Draw();
    }

    spriteBatch.End();
    base.Draw(gameTime);
}

再次运行并加入新的错误处理代码后，之前的异常错误现在变成了一个不错的游戏内通知，如图 6.4 所示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_101_0.png)

**图 6.4** 异常错误已得到妥善处理。

## 摘要

在本节中，我们只是初步了解了新 Sprite 类的潜在功能。在接下来的几个章节中，该类将得到显著增强，使得可以通过属性和方法对精灵执行变换（平移、旋转、缩放）以及动画。本节已经为该主题开了个好头！

## 问答

Q. 您是否还可以将 XNA 核心游戏功能的其他方面抽象到 Sprite 类，或者其他任何类中？

A. 答案不一；用户输入是一个不错的答案。

Q. 创建一个自定义类来在更高级别“包含”若干精灵，有什么好处？

A. 一个好处可能是精灵管理器类。

## 研讨会

## 测验

- 1. 我们向 Sprite 构造函数传递哪两个 XNA 核心类，以使其更加独立和自包含？
- 2. 我们的 Sprite 类的 image 属性使用哪个 XNA 类？
- 3. 在 C# 中如何捕获错误？

## 答案

- 1. ContentManager 和 SpriteBatch
- 2. Texture2D
- 3. 使用 try...catch 块

## 练习

我们的新 Sprite 类已经相当功能完善，足以用于制作一个带有固定性质美术资源的小游戏（也就是说，除了移动之外，没有动画或变换）。使用 Sprite 类，编写一个小演示，让一个球在 Windows Phone 显示屏的屏幕边界内“弹跳”。

## 第 7 小时

## 变换精灵

本小时您将学习：

- 平移（移动）精灵
- 将速度作为随时间变化的运动
- 使精灵沿圆形移动

在本小时中，我们继续学习精灵编程，超越基础进入变换领域。变换简单来说就是改变。因此，变换精灵意味着改变它——更具体地说，是改变它的属性。目前，我们只有三个精灵属性（image、position 和 color），借助 SpriteBatch.Draw()，这已经足以在屏幕上实现变化。在图形编程领域，“变换”通常指可以对精灵或 3D 网格进行的三件事：平移、旋转和缩放。这三者同样影响 2D 和 3D 游戏对象。平移意味着移动，这是我们将首先学习的变换。另外两个——旋转和缩放——将在下一个小时中介绍。

## 平移（移动）精灵

精灵平移（或移动）可以直接或间接完成。直接方法涉及编写代码，将精灵专门移动到某个位置或另一个位置。间接方法涉及设置属性和变量，使精灵基于这些属性自行移动——我们只编写更新和绘制精灵的代码，但属性决定移动。虽然可以让精灵沿弧线或曲线移动，但这不是本小时将讨论的运动类型。相反，我们将看到如何每帧移动精灵一小段距离（请记住，虽然 XNA 游戏通常以 60 fps 绘制，但 WP7 游戏仅以 30 fps 运行）。我们的精灵将遵循的“曲线”实际上是完整的圆圈，如即将出现的太阳系演示所示。

本小时我们将用于平移（移动）精灵的数学计算基于二维笛卡尔坐标系，如图 7.1 所示。它有两个轴，X 和 Y，因此我们称之为“二维系统”。X 轴和 Y 轴都从中心开始，中心称为原点，位于位置 (0,0)。X 轴从原点向左（-）和向右（+）延伸。Y 轴从原点向下（-）和向上（+）延伸。

![](img/d41fcfb94f02022f7416ccf67661ae3f_104_0.png)

在进行三角函数计算以变换精灵位置时，Y 值必须反转。看图您就明白为什么了！在计算机屏幕上，WP7 屏幕也是如此，原点 (0,0) 位于左上角，X 向右增加，Y 向下增加。由于笛卡尔系统中 Y 正方向向上，因此我们计算出的任何 Y 坐标都必须反转，即取负值。这可以通过将每个 Y 结果乘以 -1 来完成。

移动精灵的位置不必过于复杂。这是我们可以计算的三种变换中最简单的一种，因为可以直接跳过计算，将点移动到所需的目标位置（在这个早期阶段）。参见图 7.2。

> **顺便说一句**
> 我们将在第 9 小时“高级线速度和角速度”中学习如何实际沿路径平移一点。这用于从朝向任意方向的喷气式飞机或火箭船发射火箭或导弹等场景。

![](img/d41fcfb94f02022f7416ccf67661ae3f_105_0.png)

## 将速度作为随时间变化的运动

速度可以计算为距离除以时间。从数学上讲，公式是 V = D / T。在某段时间内行过一定距离后，此计算更有助于计算平均速度。但当涉及在屏幕上移动精灵时，它就不那么有用了。为此，我们需要预先设定某个速度，而距离和时间变量则不那么重要。让我们为不断发展的 Sprite 类添加一个新的 velocity 属性。由于 velocity 是公共属性，我们可以在类外部使用它。只是为了好玩，让我们向类中添加一个新方法，根据速度移动精灵，如清单 7.1 所示。

## 清单 7.1 向我们的 Sprite 类添加新属性。

public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D image;
    public Vector2 position;
    public Vector2 velocity;
    public Color color;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        image = null;
        position = Vector2.Zero;
        color = Color.White;
    }

    public bool Load(string assetName)
    {
        try
        {
            image = p_content.Load<Texture2D>(assetName);
        }
        catch (Exception) { return false; }
        return true;
    }

    public void Draw()
    {
        p_spriteBatch.Draw(image, position, color);
    }

    public void Move()
    {
        position += velocity;
    }
}

Move() 方法做了一件非常简单的事情——将速度加到精灵的位置上。位置将被四舍五入到屏幕上最近的 X,Y 像素坐标，但速度 *绝对* 不会用整数表示。假设游戏以 60 fps 运行，速度将是一个像素的分数，例如 0.01（1/100 个像素或 1% 的像素）。以这个速度，假设游戏以 60 fps 运行，精灵将在 6/10 秒内移动一个像素。这大约等于每秒两个像素，因为 0.01 乘以 60 等于 0.60。参见图 7.3。

![](img/d41fcfb94f02022f7416ccf67661ae3f_106_0.png)

> **你知道吗？**
> XNA WP7 程序仅以 30 fps 运行，因此与通常以 60 fps 运行的 Windows 和 Xbox 360 项目相比，性能会有所不同。

我们可以用这个简单的添加来测试 Sprite 类。本小时附带了一个名为 Sprite Movement 的示例。打开项目并运行一下。您会看到一艘滑稽的飞船正在背景图像上移动，如图 7.4 所示，当它到达屏幕边缘时会从右向左环绕。运行此项目需要两个资源文件：craters800x480.tga 和 fatship256.tga，它们也随项目一起提供。源代码位于清单 7.2 中。





### 图 7.4 测试精灵运动的速度。

![](img/d41fcfb94f02022f7416ccf67661ae3f_107_0.png)

### 清单 7.2 带有移动功能的新改进 Sprite 类的测试项目。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;

    Sprite background;
    Sprite ship;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);

        background = new Sprite(Content, spriteBatch);
        background.Load("craters800x480");

        ship = new Sprite(Content, spriteBatch);
        ship.Load("fatship256");
        ship.position = new Vector2(0, 240 - ship.image.Height / 2);
        ship.velocity = new Vector2(8.0f, 4.0f);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        // move the sprite
        ship.Move();

        // rebound from top and bottom
        if (ship.position.Y < -70 || ship.position.Y > 480 - 185)
        {
            ship.velocity.Y *= -1;
        }

        // wrap around right to left
        if (ship.position.X > 800)
            ship.position.X = -256;

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

// draw the background
background.Draw();

// draw the sprite
ship.Draw();

spriteBatch.End();
base.Draw(gameTime);
    }
}
```

## 圆形移动精灵

我们将使用前一小时介绍的太阳和行星美术资源来制作一个简单的太阳系模拟。这些计算对天文爱好者来说并不有意义；我们只是希望行星精灵围绕太阳旋转，与我们实际的太阳系无关。对于这个项目，我们需要几个带有 Alpha 通道透明度的行星位图，但因为背景将只是黑色，如果行星有黑色背景，那就足够了。

太阳需要定位在屏幕中心，行星围绕它在同心圆轨道上移动。要让精灵做圆周运动，我们需要使用基本的三角函数——正弦和余弦函数。

为了让我们太阳系演示中的代码更简洁，我创建了一个名为 Planet 的 Sprite 快速子类，它添加了三个属性：radius、angle 和 velocity。请注意，Planet 构造函数 Planet() 使用 base() 调用 Sprite 构造函数，将 ContentManager 和 SpriteBatch 作为传递给 Sprite 的两个必需参数。从基类继承的语法在以下类定义中显示。这非常有帮助，因为我们可以依赖 Sprite 自行初始化。

```csharp
public class Planet : Sprite
{
    public float radius;
    public float angle;
    public float velocity;

    public Planet(ContentManager content, SpriteBatch spriteBatch)
        : base(content, spriteBatch)
    {
        radius = 0.0f;
        angle = 0.0f;
        velocity = 0.0f;
    }
}
```

太阳系演示的其余源代码如下。只有四个行星，但使用 List 容器存储它们仍然很高效，而不是使用全局变量。随着每个新小时和每个新示例，我们的 WP7“程序员工具箱”中慢慢添加了一些更多代码，这是一件好事。LoadContent() 的初始化部分中的代码比 Update() 或 Draw() 中的多得多，但在屏幕上只有这么少精灵的程序中，这是可以预料的。图 7.5 显示了程序运行情况，源代码在清单 7.3 中。

![](img/d41fcfb94f02022f7416ccf67661ae3f_109_0.png)

### 图 7.5 太阳系演示。

### 清单 7.3 太阳系演示项目代码。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    Sprite sun;
    List<Planet> planets;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        screen = GraphicsDevice.Viewport;

        //create sun sprite
        sun = new Sprite(Content, spriteBatch);
        sun.Load("sun");
        sun.Position = new Vector2((screen.Width - sun.image.Width)/2,
            (screen.Height - sun.image.Height)/2);

        //create planet sprites
        planets = new List<Planet>();

        //add 1st planet
        Planet planet = new Planet(Content, spriteBatch);
        planet.Load("planet1");
        planet.velocity = 0.2f;
        planet.radius = 100;
        planet.angle = MathHelper.ToRadians(30);
        planets.Add(planet);

        //add 2nd planet
        planet = new Planet(Content, spriteBatch);
        planet.Load("planet2");
        planet.velocity = 0.16f;
        planet.radius = 140;
        planet.angle = MathHelper.ToRadians(60);
        planets.Add(planet);

        //add 3rd planet
        planet = new Planet(Content, spriteBatch);
        planet.Load("planet3");
        planet.velocity = 0.06f;
        planet.radius = 195;
        planet.angle = MathHelper.ToRadians(90);
        planets.Add(planet);

        //load 4th planet
        planet = new Planet(Content, spriteBatch);
        planet.Load("planet4");
        planet.velocity = 0.01f;
        planet.radius = 260;
        planet.angle = MathHelper.ToRadians(120);
        planets.Add(planet);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
            this.Exit();

        //update planet orbits
        foreach (Planet planet in planets)
        {
            //update planet's orbit position
            planet.angle += planet.velocity;

            //calculate position around sun with sine and cosine
            float orbitX = (float)(Math.Cos(planet.angle) * planet.radius);
            float orbitY = (float)(Math.Sin(planet.angle) * planet.radius);

            //center the planet so it orbits around the sun
            float x = (screen.Width - planet.image.Width) / 2 + orbitX;
            float y = (screen.Height - planet.image.Height) / 2 + orbitY;

            //save new position
            planet.position = new Vector2(x, y);
        }
        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        //draw the sun
        sun.Draw();

        //draw the planets
        foreach (Planet planet in planets)
        {
            planet.Draw();
        }

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

你是否觉得 LoadContent() 中的代码有点令人不安，因为同一个 planet 变量被反复用于每个行星精灵？重要的是，每个行星都被添加到了行星列表中，该列表成为了一个“组”的精灵。只要有可能，你应该对相关精灵这样做，因为这大大简化了你代码的方方面面！

> 我们还可以使用这些 sine() 和 cosine() 函数从发射器向屏幕上任何位置的任何目标发射弹丸（例如导弹）。

## 总结

本小时快速浏览了基于速度的精灵平移（或移动）。精灵移动演示展示了如何根据精灵的 velocity 属性自动移动精灵，尽管当精灵到达屏幕边缘时，我们仍需介入并管理该事件。虽然旋转是下一小时的主题，但我们确实探索了让精灵做圆周运动。这与精灵旋转不同，后者涉及实际更改图像。在我们的太阳系演示中，精灵图像没有旋转；它们保持固定旋转，但使用三角函数沿着围绕太阳的圆形路径移动。

## 问答

- Q. 用于让行星围绕太阳运行的三角函数计算。哪个数学函数影响位置 X，哪个函数影响位置 Y 属性？

- A. 正弦影响 X；余弦影响 Y。

- Q. 由于 Windows Phone 屏幕相当小，有什么简单的方法可以在屏幕上容纳更多游戏对象？

- A. 使用更小的位图或缩放精灵。

## 研讨会

## 测验

- 1. 为什么需要将半径因子乘以正弦或余弦的结果？

- 2. 如果游戏以 30 fps 运行，且精灵的速度为 1.0，那么精灵在一秒钟内会覆盖多少像素？

- 3. 哪个属性导致精灵以一定速率移动？





## 答案

- 1. 因为没有半径因子，精灵将在恒星中心附近旋转。半径会将行星移离中心，远离中心。请记住，正弦和余弦返回非常小的值——例如，0.8314。

- 2. 30 像素

- 3. 速度

## 练习

本小时包含五个行星位图，但太阳系演示仅绘制其中四个行星。修改程序，使其能够绘制所有五个独特的行星，方法是在其他行星轨道之外的外层轨道上添加第五个行星。

本页故意留空

## 更多精灵变换：旋转和缩放

更多精灵变换：旋转与缩放

What You'll Learn in This Hour:

本小时你将学到：

- Rotating a sprite
- Scaling a sprite

- 旋转精灵
- 缩放精灵

This hour continues the discussion of sprite transforms started in the preceding hour. We learned that a transform involves changing the properties of a game object so that it is altered in some way. In the context of graphics programming, a transform can be translation (movement), rotation, scaling, or any combination of the three. We also learned the difference between image rotation and position rotation, to prepare for this hour. Now we go beyond basic translation into the more complex transforms of rotation and scaling. The basic tenets of this hour (rotation and scaling) lead to very interesting, useful concepts, such as pointing toward a certain direction, and firing bullets, missiles, or other projectiles with the same angle as the ship or airplane that fired them. These are real, actual, applied techniques that you can use right away in your own games!

本小时延续了上一小时开始的精灵变换讨论。我们了解到，变换涉及更改游戏对象的属性，使其以某种方式发生改变。在图形编程的上下文中，变换可以是平移（移动）、旋转、缩放，或三者的任何组合。我们还学习了图像旋转与位置旋转之间的区别，为本小时做准备。现在我们将超越基本平移，进入更复杂的旋转和缩放变换。本小时的基本原理（旋转和缩放）引出了非常有趣且有用的概念，例如指向某个方向，以及以与发射子弹、导弹或其他弹药的飞船或飞机相同的角度发射它们。这些是真实、实际、可应用的技术，你可以立即在自己的游戏中使用！

### 旋转精灵

### 旋转精灵

XNA performs sprite rotation for us. That, in a nutshell, is the gist of this section on the subject. Digging into the trigonometry reveals that rotation calculations are in relation to the origin of the coordinate system at (0,0). It is possible to rotate a sprite the “hard way” by rotating each pixel of the sprite using the trigonometry functions sine() and cosine() (the way they were used in the previous hour to rotate planets around the sun in the Solar System Demo. The same basic principle is used to rotate a sprite, but it is done very quickly in XNA thanks to a very fast SpriteBatch.Draw() method that can handle rotation like a cinch.

XNA 为我们执行精灵旋转。简而言之，这就是本节关于该主题的要点。深入三角学会发现，旋转计算是相对于坐标系原点 (0,0) 进行的。可以通过使用三角函数 sine() 和 cosine() 旋转精灵的每个像素，以“困难的方式”旋转精灵（就像在上一小时中用于在太阳系演示中围绕太阳旋转行星的方式）。旋转精灵使用相同的基本原理，但在 XNA 中，这要归功于非常快速的 SpriteBatch.Draw() 方法，可以轻松处理旋转，因此执行得非常快。

> Since we have full control over how fast a sprite can rotate or revolve in a scene (such as the planets in the Solar System Demo), it is possible to use rotation with just partial circles to give a sprite complex movements by linking arclike movements together in interesting ways.

> 由于我们可以完全控制精灵在场景中旋转或公转的速度（例如太阳系演示中的行星），因此可以使用仅包含部分圆的旋转，通过以有趣的方式将弧形运动链接在一起，为精灵赋予复杂的运动。

### 旋转角度

### 旋转角度

Not too many years ago, artists on a game project would prerotate all sprites in order to preserve quality. Back in the early days of game development, graphics hardware was very limited—which is why game programming in the “early years” was such a black art, because it required extensive knowledge of the hardware in order to eke out every possible CPU cycle to the fullest. Most games for Nintendo’s original NES fit on a 512kB ROM cartridge. Compare that with games today, in which a single sprite animation stored as a texture might take up a few megabytes.

多年前，游戏项目中的美术人员会预先旋转所有精灵以保持质量。在游戏开发早期，图形硬件非常有限——这就是为什么“早期”的游戏编程是一门黑箱技艺，因为它需要广泛的硬件知识，以充分榨取每一个可能的 CPU 周期。任天堂最初 NES 的大多数游戏都适合存放在 512kB ROM 卡带中。将其与当今的游戏相比，如今单个作为纹理存储的精灵动画可能会占用几兆字节。

Figure 8.1 shows an example of the rotation frames often used in early games. The first direction is usually 0 degrees (north), and each successive frame is 45 degrees clockwise, as listed in Table 8.1.

图 8.1 显示了早期游戏中常用的旋转帧示例。第一个方向通常是 0 度（北），每个后续帧顺时针旋转 45 度，如表 8.1 所示。

FIGURE 8.1 A sprite pointing in the most common eight directions.

图 8.1 指向最常见八个方向的精灵。

![](img/d41fcfb94f02022f7416ccf67661ae3f_116_0.png)

### 表 8.1 精灵旋转帧方向和角度

### 表 8.1 精灵旋转帧方向和角度

| Direction | Angle/Degrees |
| --- | --- |
| North | 0 |
| Northeast | 45 |
| East | 90 |
| Southeast | 135 |
| South | 180 |
| Southwest | 225 |
| West | 270 |
| Northwest | 315 |

| 方向 | 角度/度数 |
| --- | --- |
| 北 | 0 |
| 东北 | 45 |
| 东 | 90 |
| 东南 | 135 |
| 南 | 180 |
| 西南 | 225 |
| 西 | 270 |
| 西北 | 315 |

As the number of frames increases, so does the quality of the rotated animation, at which point we might end up with the 32 frames of rotation shown in Figure 8.2. Despite the large number of animation frames here in the form of a sprite sheet, this is not truly animation; it is just a prerendered rotation sequence. Each angle in the 32 frames of rotation represents 11 degrees of rotation. In this situation, compared to the 8-frame rotation, with 45 degrees per angle, you can see that there are four times as many frames for much higher quality.

随着帧数的增加，旋转动画的质量也随之提高，此时我们可能会得到图 8.2 所示的 32 帧旋转。尽管这里以精灵表的形式包含大量动画帧，但这并非真正的动画；它只是一个预渲染的旋转序列。32 帧旋转中的每个角度代表 11 度的旋转。在这种情况下，与 8 帧旋转（每个角度 45 度）相比，你可以看到帧数是原来的四倍，质量要高得多。

![](img/d41fcfb94f02022f7416ccf67661ae3f_117_0.png)

### 图 8.2 32 帧预旋转精灵表。

### 图 8.2 32 帧预旋转精灵表。

Rotation actually takes place around the origin, and in trigonometric terms, we're still working with the Cartesian coordinate system. Figure 8.3 shows an illustration of a point being rotated around the origin a certain interval.

旋转实际上是围绕原点进行的，在三角学术语中，我们仍然使用笛卡尔坐标系。图 8.3 展示了一个点围绕原点旋转一定间隔的示意图。

FIGURE 8.3 Rotation takes place around the origin (0,0) in Cartesian coordinates.

图 8.3 旋转在笛卡尔坐标系中围绕原点 (0,0) 进行。

![](img/d41fcfb94f02022f7416ccf67661ae3f_118_0.png)

### 精灵类更改

### 精灵类更改

We have been slowly adding new features to the Sprite class over the past two hours, and now the class will receive some much-needed rotation know-how. First, to differentiate between the old velocity and what we will need for rotational velocity, I have renamed the old velocity variable to velocityLinear, which is still a Vector2. A new variable has been added to the Sprite class called velocityAngular. A support method has been added, called Rotate(). Assuming that the velocityAngular property variable is set to a value other than zero, the Rotate() method will cause the sprite to rotate automatically (as the Move() method did for linear velocity in the preceding hour). Here is our new Sprite class:

在过去两个小时里，我们一直在逐渐为 Sprite 类添加新功能，现在该类将获得一些急需的旋转知识。首先，为了区分旧速度和我们需要的旋转速度，我将旧速度变量重命名为 velocityLinear，它仍然是 Vector2。向 Sprite 类添加了一个名为 velocityAngular 的新变量。添加了一个名为 Rotate() 的支持方法。假设 velocityAngular 属性变量设置为非零值，Rotate() 方法将导致精灵自动旋转（就像上一小时中 Move() 方法对线性速度所做的那样）。以下是我们的新 Sprite 类：

### 清单 8.1 进一步改进的 Sprite 类源代码！

### 清单 8.1 进一步改进的 Sprite 类源代码！

```
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D p_image;
    public Vector2 position;
    public Vector2 velocityLinear;
    public Color color;
    public float rotation;
    public float velocityAngular;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        p_image = null;
        position = Vector2.Zero;
        velocityLinear = Vector2.Zero;
        color = Color.White;
        rotation = 0.0f;
        velocityAngular = 0.0f;
    }

    public bool Load(string assetName)
    {
        try
        {
            p_image = p_content.Load<Texture2D>(assetName);
        }
        catch (Exception) { return false; }
        return true;
    }

    public void Draw()
    {
        p_spriteBatch.Draw(p_image, position, color);
    }

    public void Move()
    {
        position += velocityLinear;
    }

    public void Rotate()
    {
        rotation += velocityAngular;
        if (rotation > Math.PI * 2)
            rotation = 0.0f;
        else if (rotation < 0.0f)
            rotation = (float)Math.PI * 2;
    }
}
```

### 带旋转的绘制

### 带旋转的绘制

Besides the rotation code, some huge changes have had to be made to the Draw() method to accommodate rotation. We're using the seventh and final overload of the SpriteBatch.Draw() method, which looks like this:

除了旋转代码之外，为了适应旋转，Draw() 方法还必须进行一些重大更改。我们使用的是 SpriteBatch.Draw() 方法的第七个也是最后一个重载，如下所示：

```
public void Draw( Texture2D texture,
    Vector2 position,
    Rectangle? sourceRectangle,
    Color color,
    float rotation,
    Vector2 origin,
    float scale,
    SpriteEffects effects,
    float layerDepth );
```

There are nine parameters in this version of Draw(), which is capable of servicing all of our sprite needs for the next few chapters. But first things first: the rotation factor. The fifth parameter requires the rotation value as a float, so this is where we will pass the new rotation property (added to the preceding class).

此版本的 Draw() 中有九个参数，足以满足未来几章中所有精灵的需求。但首先要解决首要问题：旋转因子。第五个参数要求以 float 类型传递旋转值，因此我们将在此处传递新的 rotation 属性（添加到前面的类中）。

For rotation to work correctly, we need to pass the right value for the origin parameter. The origin defines the point at which rotation will occur. If we pass Vector2.Zero, as in the sample call

为了使旋转正确工作，我们需要为 origin 参数传递正确的值。原点定义了旋转发生的点。如果我们传递 Vector2.Zero，如示例调用中所示

```
Vector2 origin = new Vector2(0, 0);
float scale = 1.0f;
p_spriteBatch.Draw(image, position, null, color, rotation, origin,
scale, SpriteEffects.None, 0.0f);
```

then the origin is set to the upper-left corner of the sprite (0,0), causing the result to look as shown in Figure 8.4, with the image rotation around the upper left.

则原点将设置为精灵的左上角 (0,0)，导致结果如图 8.4 所示，图像围绕左上角旋转。

**FIGURE 8.4** The origin parameter defines the point at which rotation takes place.

**图 8.4** origin 参数定义了旋转发生的点。

![](img/d41fcfb94f02022f7416ccf67661ae3f_120_0.png)

We need to calculate the center of the image so that it will rotate correctly from the center of the image rather than the upper-left corner. This can be calculated easily enough using the width and height of the image:

我们需要计算图像的中心，以便它能从图像中心而不是左上角正确旋转。这可以使用图像的宽度和高度轻松计算：

```
Vector2 origin = new Vector2(Image.Width / 2, Image.Height / 2);
float scale = 1.0f;
p_spriteBatch.Draw(image, position, null, color, rotation,
origin, scale, SpriteEffects.None, 0.0f);
```

This is the new and final code for Draw() at this point. We will also make minor changes to it again in the next section on scaling. The new version is shown in Figure 8.5.

这是 Draw() 目前的新代码和最终代码。我们将在下一节关于缩放的内容中再次对其进行小幅更改。新版本如图 8.5 所示。

**Did you know?** Changing the origin to the center of the sprite’s image affects its position as well as rotation center—the origin becomes the focus for the position, even if the sprite is not rotated (with rotation set to 0.0f).

**你知道吗？** 将原点更改为精灵图像的中心会影响其位置以及旋转中心——原点成为位置的焦点，即使精灵未旋转（旋转设置为 0.0f）。





![](img/d41fcfb94f02022f7416ccf67661ae3f_121_0.png)

**图 8.5** 精灵现在旋转正确，原点设置为图像中心。

## 精灵旋转演示

对于此旋转演示，我们将使用用户输入将精灵向右或向左旋转，具体取决于屏幕触摸位置是在屏幕右侧还是左侧。此演示的第二张屏幕截图如图 8.5 所示（如前所述）。现在精灵位于屏幕中心并从中心旋转。清单 8.2 包含测试程序的源代码。

### 清单 8.2 我们 Sprite 类新旋转功能的测试程序。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    SpriteFont font;
    Sprite ship;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        screen = GraphicsDevice.Viewport;

        //create the font
        font = Content.Load<SpriteFont>("WascoSans");

        //create the ship sprite
        ship = new Sprite(Content, spriteBatch);
        ship.Load("ship");
        ship.position = new Vector2(screen.Width/2, screen.Height/2);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        //get state of touch inputs
        TouchCollection touchInput = TouchPanel.GetState();

        //look at all touch points (usually 1)
        foreach (TouchLocation touch in touchInput)
        {
            if (touch.Position.X > screen.Width / 2)
                ship.velocityAngular = 0.05f;
            else if (touch.Position.X < screen.Width / 2)
                ship.velocityAngular = -0.05f;
        }

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.CornflowerBlue);
        spriteBatch.Begin();

        ship.Rotate();
        ship.Draw();

        string text = "Rotation: " + ship.rotation.ToString("N4");
        Vector2 size = font.MeasureString(text);
        float x = (screen.Width - size.X) / 2;
        spriteBatch.DrawString(font, text, new Vector2(x, 440), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

## 缩放精灵

精灵缩放也由 SpriteBatch.Draw() 处理，但了解缩放发生的方式也无妨。与旋转一样，缩放发生在笛卡尔坐标系的原点相对位置，该坐标系用于许多三角函数，尽管我们在游戏编程中最常用的是 sine() 和 cosine()。图 8.6 显示了一个对象（仅用两个点表示，可能是一条线）的前后结果。这些点按 0.5（50%）的因子缩放，从而得到所示的新位置。

![](img/d41fcfb94f02022f7416ccf67661ae3f_123_0.png)

在我们之前的旋转示例中，缩放因子在 Sprite.Draw() 方法中被硬编码，如下所示：

```csharp
public void Draw()
{
    Vector2 origin = new Vector2(image.Width / 2, image.Height / 2);
    float scale = 1.0f;
    p_spriteBatch.Draw(image, position, null, color, rotation,
        origin, scale, SpriteEffects.None, 0.0f);
}
```

我们需要从 Draw() 中删除此内容，并向类的公共声明添加一个新变量，并在构造函数中添加一个新初始化器。

```csharp
private ContentManager p_content;
private SpriteBatch p_spriteBatch;
public Texture2D image;
public Vector2 position;
public Vector2 velocityLinear;
public float rotation;
public float rotationVelocity;
public float rotationAngular;
public Vector2 scale;
public Sprite(ContentManager content, SpriteBatch spriteBatch)
{
    p_content = content;
    p_spriteBatch = spriteBatch;
    image = null;
    position = Vector2.Zero;
    velocityLinear = Vector2.Zero;
    color = Color.White;
    rotation = 0.0f;
    velocityAngular = 0.0f;
    scale = new Vector2(1.0f);
}
```

scale 变量不再仅仅是一个 float，而是已升级为 Vector2。这样，如果需要，我们可以以不同的比率在水平和垂直方向上缩放精灵。然而，这可能会令人烦恼。每次需要更改缩放值时，都必须设置一个 Vector2。我更希望默认将 scale 设置为 float，并有选择地单独设置水平或垂直轴的缩放。这并非因为设置 Vector2 很耗时，而是因为缩放在两个轴上大多数情况下是统一的。我们希望最常用的属性和方法反映最常见的需求，而不是不寻常的需求。

我们需要将 scale 变量重命名为 scaleV，并添加一个名为 scale 的新属性。进行修改后，scaleV 在构造函数中初始化，设置 X 和 Y 值。每当更改 Sprite.scale 时，X 和 Y 属性都会更改。

`scaleV = new Vector2(1.0f);`

新的 scale 属性如下所示：

```csharp
public float scale
{
    get { return scaleV.X; }
    set {
        scaleV.X = value;
        scaleV.Y = value;
    }
}
```

在即将到来的精灵缩放演示中，我们可以通过简单修改 Sprite.Draw() 方法以使用 Sprite.scaleV（它是一个 Vector2）来将精灵缩放得非常大或非常小。现在也可以缩放精灵的宽度和高度。请参见图 8.7。

我们不会添加缩放速度，因为这非常少用，如果确实需要，可以在 Sprite 类之外使用全局变量来完成。或者，如果你愿意，可以直接将该功能添加到你自己的 Sprite 类版本中！事实上，让我们看看 Sprite 类的完整新版本（在清单 8.3 中），以便周全，因为这是需要理清的大量新信息。

![](img/d41fcfb94f02022f7416ccf67661ae3f_125_0.png)

图 8.7 将精灵缩放至正常大小的 5 倍。

### 清单 8.3 具有新缩放功能的更新 Sprite 类的源代码。

```csharp
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D image;
    public Vector2 position;
    public Vector2 velocityLinear = Vector2.Zero;
    public float rotation;
    public float rotationVelocity;
    public float rotationAngular;
    public Vector2 scaleV;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        image = null;
        position = Vector2.Zero;
        velocityLinear = Vector2.Zero;
        color = Color.White;
        rotation = 0.0f;
        rotationAngular = 0.0f;
        scaleV = new Vector2(1.0f);
    }

    public float scale
    {
        get { return scaleV.X; }
        set
        {
            scaleV.X = value;
            scaleV.Y = value;
        }
    }

    public bool Load(string assetName)
    {
        try
        {
            image = p_content.Load<Texture2D>(assetName);
        }
        catch (Exception) { return false; }
        return true;
    }

    public void Draw()
    {
        Vector2 origin = new Vector2(image.Width / 2, image.Height / 2);
        p_spriteBatch.Draw(image, position, null, color, rotation,
            origin, scaleV, SpriteEffects.None, 0.0f);
    }

    public void Move()
    {
        position += velocityLinear;
    }

    public void Rotate()
    {
        rotation += velocityAngular;
        if (rotation > Math.PI * 2)
            rotation -= (float)Math.PI * 2;
        else if (rotation < 0.0f)
            rotation = (float)Math.PI * 2;
    }
}
```

完整的精灵缩放演示见清单 8.4。缩放设置得非常小的程序视图如图 8.8 所示。

图 8.8 将精灵缩放至正常大小的 10%。

![](img/d41fcfb94f02022f7416ccf67661ae3f_126_0.png)

### 清单 8.4 具有新缩放功能的更新 Sprite 类的源代码。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    SpriteFont font;
    Sprite ship;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        screen = GraphicsDevice.Viewport;

        //create the font
        font = Content.Load<SpriteFont>("WascoSans");

        //create the ship sprite
        ship = new Sprite(Content, spriteBatch);
        ship.Load("ship");
        ship.position = new Vector2(screen.Width / 2, screen.Height / 2);

        //rotate the sprite to the right
        ship.rotation = MathHelper.ToRadians(90.0f);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        //get state of touch inputs
        TouchCollection touchInput = TouchPanel.GetState();
        foreach (TouchLocation touch in touchInput)
        {
            if (touch.Position.X > screen.Width / 2)
                ship.scale += 0.05f;
            else if (touch.Position.X < screen.Width / 2)
                ship.scale -= 0.05f;
        }

        //keep the scaling within limits
}
```





## 总结

我们对三种基本变换（平移、旋转和缩放）的学习到此结束。这些技术，加上 SpriteBatch 和一些良好的数学公式，可以产生游戏中所需的任何类型的特效或动画移动，无论是小型游戏精灵，甚至是整个背景（试试看吧！）。

## 问答

**Q.** 添加到 Sprite 类的新变换功能似乎工作得很好，但在实际游戏中，代码难道不会变得难以管理吗？

**A.** 确实如此；到了某个阶段，管理游戏对象行为的设置确实会成为一项挑战。当这种情况发生时，大多数开发者会切换到使用 Lua 或 Python 等脚本语言，这些语言与 C# 游戏项目相关联。

**Q.** 你如何让精灵执行诸如游戏过场动画中滑动旋转之类的操作？

**A.** 我们将在未来的章节中讨论这个话题！如果你现在急于了解更多信息，请参见第 13 小时，“精灵变换动画”。

## 工作坊

## 测验

- 1. 如何在运行时旋转精灵？
- 2. 如何在运行时缩放精灵？
- 3. 如何转换一个动画精灵？

## 答案

- 1. 通过在 SpriteBatch.Draw() 中使用 rotation 参数。
- 2. 同样，通过在 SpriteBatch.Draw() 中使用 scale 参数。
- 3. 这是一个复杂的问题，在第 14 小时“精灵帧动画”中有所涉及。

## 练习

使用本小时中的旋转演示或缩放演示之一，对其进行修改，使得背景图像可以旋转和缩放，而前景中的飞船在背景上保持空闲，背景将根据用户可以“触摸”的屏幕上的各种位置进行旋转和缩放。

本页故意留空

## 高级线速度和角速度

本小时你将学到：

- 计算角速度
- 让精灵“指向”运动方向

本小时延续了前一小时关于精灵变换的思路，更进一步，将速度计算应用于以有用的方式转换精灵。我们将推导出所需的数学计算，以根据精灵的旋转角度（在俯瞰视角下，将屏幕有些像笛卡尔坐标系）将精灵移动到任何所需方向。在大多数游戏中，按所需角度移动精灵是非常重要的需求，因此你将在自己的项目中广泛运用此技术。下一个相关计算涉及从源点“查看”所需目标点，并朝该目标位置移动。这或许可以被视为从方向角计算速度的相反过程。在这种情况下，我们知道希望精灵去往何处，但尚不清楚如何让精灵指向目标方向。本小时我们学习的是牛顿火箭科学，正是用于将太空车辆发射入轨道的那种东西！再次，三角函数在这里被用来解决这些问题。

### 计算角速度

我们已经在精灵变换方面做了大量工作，现在是时候在游戏项目中经常出现的真实场景中测试一些新功能了。我们将根据用户输入让精灵在屏幕上移动，并朝其面向的方向移动。这需要以创造性的方式使用一些熟悉的三角函数。

首先，我们需要了解三角函数计算的起点。游戏中的美术资源通常以“前部”或“机头”朝上为方向。但在我们的数学计算中，该起点始终指向右侧，即从上方向顺时针旋转 90 度，如图 9.1 所示。

图 9.1 三角函数假设角度 0 指向右侧，而非上方。

![](img/d41fcfb94f02022f7416ccf67661ae3f_132_0.png)

> 注意！处理旋转角度和速度的数学函数始终使用弧度，而非角度。在代码中使用角度没问题，但在计算过程中必须将角度转换为弧度。这可以通过 MathHelper.ToDegrees() 和 MathHelper.ToRadians() 完成。

我们使用 cosine() 计算 X 分量，使用 sine() 计算 Y 分量，以获取对象的速度。在 XNA 中，可以使用 Math.Cos() 和 Math.Sin() 方法执行这些计算。传递给这两种方法的唯一参数是对象面向或移动的方向角。

角度可以是 0 到 360 度之间的任何值，包括用于零度的小数值。进行计算时，必须将角度转换为弧度。假设角度为 10 度。我们使用以下代码将其转换为弧度：

```
float radians = MathHelper.ToRadians( 10 );
// answer: radians = 0.174532925
```

角速度使用此弧度值计算，为我们的目的四舍五入到 0.1745（尽管在内存中使用带有所有小数位的完整浮点值）：

```
Velocity X = Cos( 0.1745 )
Velocity Y = Sin( 0.1745 )
```

图 9.2 显示了一个带有角度和计算值的圆。

![](img/d41fcfb94f02022f7416ccf67661ae3f_133_0.png)

结果为 X = 0.9848 和 Y = 0.1736，如插图所示。考虑插图中箭头面向的方向（10 度）。给定该角度，X 和 Y 速度值是合理的。考虑到屏幕上的像素移动，在此角度下，精灵在 X 轴上的移动远多于 Y 轴，比例约为五点五比一（5.5:1）。因此，当精灵以 10 度角在屏幕上移动时，每向下移动 1 像素（+Y），它就会向右移动 5.5 像素（+X）。例如，如果角度为 180，箭头将指向左侧，这将导致负的 X 速度。

### 更新精灵类

为了让 Sprite 类与即将推出的示例程序配合使用，需要进行一些更改。有一些新变量，以及对 Draw() 和 Rotate() 方法的一些改进。为了使旋转更加通用，origin 变量（float 类型）已从 Draw() 移动到类的公共声明中，以便作为公共变量进行修改。Rotate() 方法有一些改进，以使其边界检查更加准确。更改内容包含在清单 9.1 中。

### LISTING 9.1 Yet even more changes to the Sprite class!!

```
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D image;
    public Vector2 position;
    public Vector2 velocity;
    public Color color;
    public float rotation;
    public float velocityAngular;
    public Vector2 scaleV;
    public Vector2 origin; //new
    public bool alive; //new
    public bool visible; //new
}

public Sprite(ContentManager content, SpriteBatch spriteBatch)
{
    p_content = content;
    p_spriteBatch = spriteBatch;
    image = null;
    position = Vector2.Zero;
    velocityLinear = Vector2.Zero;
    Color = Color.White;
    rotation = 0.0f;
    velocityAngular = 0.0f;
    scale = new Vector2(1.0f);
    origin = Vector2.Zero; //new
    alive = true; //new
    visible = true; //new
}

public float scale
{
    get { return scaleV.X; }
    set
    {
        scaleV.X = value;
        scaleV.Y = value;
    }
}

public bool Load(string assetName)
{
    try
    {
        image = p_content.Load<Texture2D>(assetName);
        origin = new Vector2(image.Width / 2, image.Height / 2); //new
    }
    catch (Exception) { return false; }
    return true;
}

public void Draw()
{
    //Vector2 origin = new Vector2(image.Width / 2, image.Height / 2);
    p_spriteBatch.Draw(image, position, null, color, rotation,
        origin, scaleV, SpriteEffects.None, 0.0f);
}

public void Move()
{
    position += velocityLinear;
}

public void Rotate()
{
    rotation += velocityAngular;
    if (rotation > Math.PI * 2)
        rotation -= (float)Math.PI * 2; //change
    else if (rotation < 0.0f)
        rotation = (float)(Math.PI * 2 - rotation); //change
}
```





维基百科上有一个关于所有三角函数的精彩教程，链接如下：http://en.wikipedia.org/wiki/Trigonometric_functions.

## 阿帕奇直升机演示

本节的示例包含在本章资源文件中，因此您可以在学习清单 9.2 中的代码时打开项目。

此演示绘制了一架阿帕奇直升机的小精灵，它朝着面向的方向发射子弹。

触摸屏幕顶部会使直升机机头向上旋转。

同样，触摸屏幕底部会使直升机机头向下旋转。

触摸屏幕中心会使直升机按当前面向角度发射子弹。

图 9.3 显示了程序运行的情况，它看起来几乎就像一个游戏的开端！

只要稍加努力，它就能成为一款游戏！

随着我们不断改进 Sprite 类，示例程序的源代码也在不断精简！

### 你知道吗？

![](img/d41fcfb94f02022f7416ccf67661ae3f_135_0.png)

**图 9.3** 阿帕奇直升机演示。

## 清单 9.2 使用改进的 Sprite 类的阿帕奇直升机演示源代码。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    SpriteFont font;
    Sprite chopper;
    Texture2D bullets;
    Sprite[] bullet;
    float rotation;
}

public Game1()
{
    graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
    TargetElapsedTime = TimeSpan.FromTicks(333333);
}

protected override void Initialize()
{
    base.Initialize();
}

protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    screen = GraphicsDevice.Viewport;
    //create the font
    font = Content.Load<SpriteFont>("WascoSans");
    //create the helicopter sprite
    chopper = new Sprite(Content, spriteBatch);
    chopper.Load("apache");
    chopper.position = new Vector2(120, 240);
    chopper.origin = new Vector2(100, 22);
    //load bullet image
    Bullet = Content.Load<Texture2D>("bullet");
    //create bullet sprites
    bullets = new Sprite[10];
    for (int n = 0; n < 10; n++)
    {
        bullets[n] = new Sprite(Content, spriteBatch);
        bullets[n].image = bullet;
        bullets[n].alive = false;
    }
}

protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
        ButtonState.Pressed)
        this.Exit();
    //get state of touch inputs
    TouchCollection touchInput = TouchPanel.GetState();
    //get rotation
    rotation = MathHelper.ToDegrees(chopper.rotation);
    //look at all touch points
    foreach (TouchLocation touch in touchInput)
    {
        if (touch.Position.Y < 180) //top of screen
            rotation -= 1.0f;
        else if (touch.Position.Y > 300) //bottom
            rotation += 1.0f;
        else
            Fire(); //middle
    }
    //Keep rotation in bounds
    if (rotation < 0.0f)
        rotation = 360.0f - rotation;
    else if (rotation > 360.0f)
        rotation = 360.0f - rotation;

    //save rotation
    chopper.rotation = MathHelper.ToRadians(rotation);

    //move the bullets
    for (int n = 0; n < 10; n++)
    {
        if (bullets[n].alive)
        {
            bullets[n].Move();
            if (bullets[n].position.X > 800)
                bullets[n].alive = false;
        }
    }

    base.Update(gameTime);
}

protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);
    spriteBatch.Begin();

    //draw the chopper
    chopper.Draw();

    //draw the bullets
    for (int n = 0; n < 10; n++)
    {
        if (bullets[n].alive)
            bullets[n].Draw();
    }

    string text = "Angle: " + rotation.ToString("N4");
    spriteBatch.DrawString(font, text, new Vector2(200, 440),
        Color.White);

    spriteBatch.End();
    base.Draw(gameTime);
}

void Fire()
{
    //look for an unused bullet
    for (int n = 0; n < 10; n++)
    {
        if (bullets[n].alive)
        {
            bullets[n].alive = true;
            bullets[n].position = chopper.position;
            bullets[n].rotation = chopper.rotation;
            //calculate angular velocity
            float x = (float)Math.Cos(bullets[n].rotation) * 10.0f;
            float y = (float)Math.Sin(bullets[n].rotation) * 10.0f;
            bullets[n].velocityLinear = new Vector2(x, y);
            break;
        }
    }
}
```

## 让精灵“指向”运动方向

你可能在想，_我们不是刚做过这个吗？_ 这是个敏锐的问题！

事实上，在前面的示例中，子弹精灵被指向某个方向，我们只是添加了角速度代码来让它们朝那个方向移动。

现在我们要做相反的事情：给定精灵已经在_移动_的方向，我们希望它“指向”那个方向，这样看起来才正确。

为了演示，我们将让飞船精灵围绕行星“环绕”并旋转移动。

为了更准确地描述这种情况，我们希望精灵_移动并指向_目标。

> 我们一直在使用的三角函数（“曲线”）函数可以被视为基础物理学。从某种意义上说，我们正在开发自己的简单物理引擎，这有点牵强但仍然很有说服力！

你是否玩过即时战略（RTS）游戏，在其中你可以选择单位，然后在地图上的某个位置右键单击，它们就会朝那个位置移动？

这是大多数即时战略游戏的基本工作方式。

沿途，如果你的单位遇到敌方单位，它们通常会战斗或射击敌人，除非你指示它们通过类似的右键单击来瞄准特定的敌方单位。

嗯，我们可以使用这里介绍的概念来做类似的事情。

哦，即时战略游戏涉及的内容远不止朝着目的地移动，但游戏的核心是类似于我们即将学习的代码。

## 计算到目标的角度

在前一节中，我们使用 `Math.Cos()` 和 `Math.Sin()` 来计算速度（一个 `Vector2`）的各自 X 和 Y 分量。

然后可以使用这些值将精灵移动到任何所需的方向。

我们可以执行一个相关的计算来做相反的事情：给定精灵的当前位置和目标位置，我们可以计算到达那里所需的_角度_。

我们不会使用正弦和余弦来计算角度。

只有当你_已经知道_角度时，这些三角函数才有用。

反过来，知道我们已经朝哪个方向前进，那个角度是多少？

这个概念在游戏性方面非常强大！

假设你确实知道角度并用它来计算速度，然后发射一颗子弹，就像我们在前面的示例中所做的那样。

好的，这很棒。

但是如果你想减慢那个精灵的速度，让它停止，甚至开始倒退呢？

不是指子弹，而是任何精灵，比如飞船或汽车？

我们可以做到这些事情。

> 这段代码可以用来让一个精灵持续指向另一个精灵。不要使用目标屏幕坐标，而是使用移动目标精灵的位置！

所有这些高级速度代码背后的秘密是另一个称为反正切的三角函数。

反正切是一个反三角函数——具体来说，是正切的反函数，而正切本身是对边除以邻边（边除以边 b），如图 9.4 所示。

既然我不想深入推导这些三角函数，让我们直接跳到 XNA 中的函数名。

有两个版本：Math.Atan()，它接受一个参数；以及 Math.Atan2()，它接受两个参数（double y, double x）。

这个数学函数返回两个指定数字的商的正切值所对应的角度。

![](img/d41fcfb94f02022f7416ccf67661ae3f_139_0.png)

图 9.4 直角三角形是三角学的基础。插图由维基百科提供。

我们不能直接将目标屏幕坐标的位置（X 和 Y）传递给这个函数，因为两个参数实际上是增量值（两个点的 X 和 Y 值之差）。

这听起来没有那么糟糕，任何数学专业的学生都会告诉你。

增量只是两个点之间的差值：X2 - X1 和 Y2 - Y1。

```
double deltaX = x2 - x1;
double deltaY = y2 - y1;
```

准备好这些变量后，我们可以在 XNA 中使用反正切计算指向目标的角度，如下所示：

```
double angle = Math.Atan2(deltaY, deltaX);
```

## 穿梭机环绕演示

现在我们知道如何计算到目标位置的角度了。

接下来呢？

让我们在另一个示例程序中运用这些新知识。

这个程序将模拟一艘飞船环绕行星运行。

当它围绕行星旋转时，飞船的机头将旋转，使其朝向运动方向。

这不完全是朝着屏幕上的目标移动，但根据飞船的先前位置和当前位置，我们可以推断出机头应该朝哪个方向指。

图 9.5 显示了程序运行的情况，展示了航天飞机不仅围绕行星旋转，还旋转以保持机头向前指。

这并不完全现实，因为在轨道上，飞船或卫星朝向哪个方向并不重要——它将继续围绕行星运行。

但在游戏中这样看起来很酷，尤其是对年轻观众来说。

清单 9.3 包含了该程序的源代码。

图 9.5 飞船在围绕行星旋转时指向其路径。

![](img/d41fcfb94f02022f7416ccf67661ae3f_140_0.png)





## 清单 9.3 环绕行星飞船程序的源代码。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    SpriteFont font;
    Sprite shuttle, planet;
    float orbitRadius, orbitAngle;
    Vector2 oldPos;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        screen = GraphicsDevice.Viewport;

        //create the font
        font = Content.Load<SpriteFont>("WascoSans");

        //create the planet sprite
        planet = new Sprite(Content, spriteBatch);
        planet.Load("planet");
        planet.scale = 0.5f;
        planet.position = new Vector2(400, 240);

        //create the ship sprite
        shuttle = new Sprite(Content, spriteBatch);
        shuttle.Load("shuttle");
        shuttle.scale = 0.2f;

        orbitRadius = 200.0f;
        orbitAngle = 0.0f;
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        //remember position for orientation
        oldPos = shuttle.position;

        //keep angle within 0-360 degs
        orbitAngle += 1.0f;
        if (orbitAngle > 360.0f)
            orbitAngle = 360.0f;

        //calculate shuttle position
        float x = 400 + (float)Math.Cos(MathHelper.ToRadians(orbitAngle))
            * orbitRadius;
        float y = 240 + (float)Math.Sin(MathHelper.ToRadians(orbitAngle))
            * orbitRadius;
        //move the position
        shuttle.position = new Vector2(x, y);
        //point shuttle's nose in the right direction
        float angle = TargetAngle(shuttle.position, oldPos);
        //subtract 180 degrees to reverse the direction
        angle = MathHelper.WrapAngle(angle - MathHelper.ToRadians(180));
        //adjust for artwork pointing up
        angle += MathHelper.ToRadians(90);
        //update shuttle's rotation
        shuttle.rotation = angle;
        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();
        planet.Draw();
        shuttle.Draw();
        string text = "Angle: " + shuttle.rotation.ToString("N4");
        spriteBatch.DrawString(font, text, new Vector2(200, 440),
            Color.White);
        text = "Radius: " + orbitRadius.ToString("N0");
        spriteBatch.DrawString(font, text, new Vector2(450, 440),
            Color.White);
        spriteBatch.End();
        base.Draw(gameTime);
    }

    float TargetAngle(Vector2 p1, Vector2 p2)
    {
        return TargetAngle(p1.X, p1.Y, p2.X, p2.Y);
    }

    float TargetAngle(double x1, double y1, double x2, double y2)
    {
        double deltaX = (x2 - x1);
        double deltaY = (y2 - y1);
        return (float)Math.Atan2(deltaY, deltaX);
    }
}
```

## 总结

这就结束了我们关于火箭科学的一小时。考虑到 WP7 设备比将人类送上月球的阿波罗飞船上的计算机快几个数量级，我认为在手机上这样做是有一定道理的。

## 问答

Q. 环绕行星飞船程序中的航天飞机真的在绕行星运行吗？

A. 并非如此。它只是围绕一个恰好位于行星精灵中心的中心点旋转。这有点像个诀窍，如果场景在移动，这个诀窍就不起作用了。

Q. 直升机演示程序看起来可以相当容易地制作成游戏。这是一个不错的游戏起点吗？

A. 当然！只需在屏幕底部制作一条平坦的“路”，就可以让士兵、坦克和吉普车沿着路移动，并让玩家射击它们，同时躲避敌方子弹。

## 工作坊

### 测验

- 1. 计算角速度使用的三角函数名称是什么？
- 2. 哪个三角函数计算到目标的角度？
- 3. 哪个 XNA 函数将弧度角转换为角度？

### 答案

- 1. 正弦和余弦
- 2. 反正切
- 3. MathHelper.ToDegrees()

## 练习

本章中的两个示例潜力巨大，我可以轻松地从中设计出半打游戏。但我们已经花了大量时间在环绕行星飞船演示上，而在直升机演示上花的时间不多，所以让我们多花些时间在后者上。修改直升机演示，使直升机精灵可以在屏幕上向前（右）和向后（左）移动。添加一架向相反方向飞行的敌方直升机，并使玩家能够将其击落。但也要让玩家必须躲避敌方直升机，因为如果相撞就会坠毁。

## 当对象碰撞时

本小时你将学到：

- 边界碰撞检测
- 径向碰撞检测
- 评估损伤

到目前为止，我们已经学习了很多关于在 WP7 设备小巧但高分辨率的屏幕上绘制事物的知识。绘制只是制作游戏的第一步。必须有一种方法让对象相互作用，在游戏过程中相互影响。这种交互通常涉及相互碰撞，可能是火箭击中外星飞船、士兵跳上箱子、水管工撞到邪恶的乌龟、蓝色刺猬抓取金币、黄色嘴巴吃掉点状物。列表还在继续。在每种情况下，都存在一个精灵“接触”另一个精灵并触发某些事件的情况。检测这种情况并非自动的，也不是 XNA 内置的。我们必须自己编写代码来检测精灵碰撞。不过，XNA 确实提供了一种非常易于使用的方法来帮助你做到这一点。本小时的重点不仅在于检测碰撞，还在于学习之后该做什么——碰撞处理或响应。

### 边界碰撞检测

我们将要考察的第一种碰撞测试使用两个矩形的边界作为测试条件。这也被称为“边界框”碰撞检测，这种技术简单快速，因此非常适合大量对象同时在屏幕上交互的情况。不如径向技术（下一节将介绍）精确，但边界碰撞检测对于高速街机游戏来说也能返回足够好的结果。有趣的是，这在图形用户界面（GUI）中也很有用，将鼠标光标的边界与 GUI 对象进行比较，以用于高亮显示和选择。然而，在 WP7 上，我们实际上无法跟踪鼠标移动，因为 Windows Phone 上根本不存在“鼠标”，只有触摸点。

顺便说一句，我们将在第 20 小时“创建图形用户界面”中学习如何编程一个带有按钮和滑块的简单 GUI。

XNA 提供了一个名为 Rectangle 的有用结构体。在这个结构体的许多方法中，有 Intersects()，它接受一个参数——另一个 Rectangle。Intersects() 的返回值只是一个 bool（true/false）。有效使用 Rectangle.Intersects() 的诀窍是在屏幕上精灵当前位置周围创建一个边界矩形，同时考虑精灵的宽度和高度。几个小时后当我们进入动画制作时，我们将不得不调整此代码以考虑单个帧的宽度和高度。与此同时，由于我们目前只处理简单的静态精灵图像，可以使用整个纹理的宽度和高度。图 10.1 说明了精灵图像周围的边界。

### 图 10.1 图像尺寸用作边界。

![](img/d41fcfb94f02022f7416ccf67661ae3f_146_0.png)

如本插图所示，边界碰撞不要求图像具有相等的宽度和高度，因为边界矩形可以处理非统一的宽高比。但是，通常最好将游戏美术资源存储为正方形图像以获得最佳效果。

### 考虑枢轴点

请记住，Sprite.position 引用对象的枢轴点，也称为原点。通常，原点位于精灵的中心。如果原点是


如果从精灵中心更改了原点，边界将返回错误的结果！因此，如果你更改了原点，在计算边界时需要自行考虑这一点。Sprite 类不会考虑此类更改。此时，边界的计算可能如下所示：

```
int halfw = image.Width / 2;
int halfh = image.Height / 2;
return new Rectangle(
    (int)position.X - halfw,
    (int)position.Y - halfh,
    image.Width,
    image.Height);
```

## 考虑缩放

在其他条件相同的情况下，这应该能正常工作。但还有一个必须考虑的重要因素是缩放。缩放是否已从 1.0（即完整图像大小）更改？如果是，这将影响精灵的边界，我们必须考虑到这一点，否则在游戏运行时会返回错误结果，导致精灵在明明没有碰到另一个精灵时发生碰撞（由于缩放错误）。在计算边界时，不仅必须考虑原点，还必须考虑缩放，这为 Boundary() 方法增加了一些复杂性。不过不用担心——这是由方法为我们计算的。以下是考虑缩放因子的新版本：

```
int halfw = (int)(((float)(image.Width / 2) * scaleV.X));
int halfh = (int)(((float)(image.Height / 2) * scaleV.Y));
return new Rectangle(
    (int)position.X - halfw,
    (int)position.Y - halfh,
    halfw * 2,
    halfh * 2);
```

这段代码的作用是将宽度和高度各除以二，然后将缩放分别乘以这些 halfw 和 halfh 值以得到缩放后的尺寸，最后在返回 Rectangle 时再乘以二以获取完整的宽度和高度。

## Sprite 类更改

为了简化代码，我们可以向 Sprite 类添加一个新方法，用于返回精灵在屏幕上当前位置的边界。顺便提一下，是时候为 Sprite 在其自己的源代码文件中找个新家了。新文件将命名为 Sprite.cs。命名空间也是一个需要考虑的问题，因为类需要一个归属。我建议直接将其命名为 GameLibrary，在任何使用 Sprite 的程序中，一条简单的 using 语句即可导入它。

此类的新版本包含前面讨论过的 Boundary() 方法。此外，还需要一个新方法用于调试目的。每个类都有能力重写 ToString() 方法并返回任何字符串值。我们可以重写 ToString() 并使其返回关于精灵的信息。如果需要，此字符串可以记录到文本文件中，但直接在屏幕上打印更简单。ToString() 中的代码由于使用了所有格式化代码而显得相当混乱，但打印出来的效果很好。为自定义类添加 ToString() 以用于快速调试是非常有帮助的。例如，查看精灵的位置和边界以验证碰撞是否正常工作是很有帮助的。请参见即将出现的演示，以了解此功能的实际示例。我们的 Sprite 类（其源代码显示在清单 10.1 中）自其简陋的起点以来确实已经长大了！

## 清单 10.1 Sprite 类的修订源代码。

```
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D Image;
    public Vector2 position;
    public Vector2 velocityLinear;
    public Color color;
    public float rotation;
    public Vector2 velocityAngular;
    public Vector2 scaleV;
    public Vector2 origin;
    public bool alive;
    public bool visible;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        Image = null;
        position = Vector2.Zero;
        velocityLinear = Vector2.Zero;
        color = Color.White;
        rotation = 0.0f;
        velocityAngular = 0.0f;
        scaleV = new Vector2(1.0f);
        origin = Vector2.Zero;
        alive = true;
        visible = true;
    }

    public float scale
    {
        get { return scaleV.X; }
        set
        {
            scaleV.X = value;
            scaleV.Y = value;
        }
    }

    public bool Load(string assetName)
    {
        try
        {
            Image = p_content.Load<Texture2D>(assetName);
            origin = new Vector2(Image.Width / 2, Image.Height / 2);
        }
        catch (Exception) { return false; }
        return true;
    }

    public void Draw()
    {
        p_spriteBatch.Draw(Image, position, null, color, rotation,
            origin, scaleV, SpriteEffects.None, 0.0f);
    }

    public void Move()
    {
        position += velocityLinear;
    }

    public void Rotate()
    {
        rotation += velocityAngular;
        if (rotation > Math.PI * 2)
            rotation -= (float)Math.PI * 2;
        else if (rotation < 0.0f)
            rotation = (float)Math.PI * 2 - rotation;
    }

    public Rectangle Boundary()
    {
        int halfW = (int)(((float)(Image.Width / 2) * scaleV.X));
        int halfH = (int)(((float)(Image.Height / 2) * scaleV.Y));

        return new Rectangle(
            (int)position.X - halfW,
            (int)position.Y - halfH,
            halfW * 2,
            halfH * 2);
    }

    public override string ToString()
    {
        string s = "Texture {" + Image.Width.ToString() +
            "H: " + Image.Height.ToString() + "}" + "\n" +
            "Position {X: " + position.X.ToString("N2") + " Y: " +
            position.Y.ToString("N2") + "}\n" +
            "Lin Vel " + velocityLinear.ToString() + " \n" +
            "Ang Vel {" + velocityAngular.ToString("N2") + "}\n" +
            "Rotation " + rotation.ToString() + " \n" +
            "Radius " + radius.ToString() + " \n" +
            "Pivot " + origin.ToString() + " \n";
        Rectangle B = Boundary();
        s += "Boundary {X: " + B.X.ToString() + " Y: " +
            B.Y.ToString() + " W: " + B.Width.ToString() +
            " H: " + B.Height.ToString() + "\n";

        return s;
    }
}
```

> 当为 Sprite 类添加动画支持时，我们必须记住更新 Sprite.Boundary() 方法，使其考虑单帧的宽度和高度，而不是像目前这样考虑整个图像的宽度和高度。帧动画将在第 14 小时“精灵帧动画”中介绍。

## 边界碰撞演示

让我们在示例中使用这个新的 Sprite 方法。此示例中有四颗小行星在屏幕上移动，我们的飞船驾驶员必须穿越小行星带而不被小行星击中。此示例是自动化的——没有用户输入。所以这次就看着它运行吧。源代码在清单 10.2 中，而图 10.2 显示了程序运行的截图。当飞船与小行星碰撞时，它会简单地停止，直到小行星飞过。但为了给飞船更多的生存能力，还需要添加额外的智能代码。

图 10.2 飞船在穿越小行星带时试图躲避小行星。

![](img/d41fcfb94f02022f7416ccf67661ae3f_150_0.png)

本小时稍后演示完成后，它还将具有躲避能力。如果在发生“擦碰”碰撞时小行星正位于飞船正上方或正下方，飞船可以简单地停止以避免被摧毁。但如果小行星从左侧或右侧飞来，毁灭即将发生。当这种情况发生时，飞行员必须使用紧急推进器快速向前移动以避开小行星。这也是自动化的，所以同样，就看着它运行吧，因为输入被忽略了。我们将先让飞船在发生碰撞时停止，并在即将到来的碰撞响应部分中添加加速功能。

请注意，此处包含 using 语句只是为了表明必须包含 GameLibrary（包含 Sprite 类的命名空间），但在未来的清单中它们将再次被省略。

## 清单 10.2 边界碰撞演示程序的源代码。

```
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Audio;
using Microsoft.Xna.Framework.Content;
using Microsoft.Xna.Framework.GamerServices;
using Microsoft.Xna.Framework.Graphics;
using Microsoft.Xna.Framework.Input;
using Microsoft.Xna.Framework.Input.Touch;
using Microsoft.Xna.Framework.Media;
using GameLibrary;

namespace Bounding_Box_Collision
{
    public class Game1 : Microsoft.Xna.Framework.Game
    {
        GraphicsDeviceManager graphics;
        SpriteBatch spriteBatch;
        Random rand;
        Viewport screen;
        SpriteFont font;
        Sprite asteroid;
        Sprite ship;
        const float SHIP_VEL = -1.5f;
        int collisions = 0;
        int escapes = 0;

        public Game1()
        {
            graphics = new GraphicsDeviceManager(this);
            Content.RootDirectory = "Content";
            TargetElapsedTime = TimeSpan.FromTicks(333333);
        }

        protected override void Initialize()
        {
            base.Initialize();
        }

        protected override void LoadContent()
        {
            spriteBatch = new SpriteBatch(GraphicsDevice);
            screen = GraphicsDevice.Viewport;
            rand = new Random();
            font = Content.Load<SpriteFont>("WascoSans");
```



```csharp
//create asteroids
asteroids = new Sprite[4];
for (int n = 0; n < 4; n++)
{
    asteroids[n] = new Sprite(Content, spriteBatch);
    asteroids[n].Load("asteroid");
    asteroids[n].position.X = (n+1) * 90;
    asteroids[n].position.Y = (float)rand.Next(0, 760);
    float factor = 1f / (n+12);
    asteroids[n].velocityLinear.X = (float)
    ((double)factor * rand.NextDouble());
}
```

```csharp
//create ship
ship = new Sprite(Content, spriteBatch);
ship.Load("ship");
ship.position = new Vector2(300, screen.Height);
ship.scale = 0.2f;
ship.velocityLinear.Y = SHIP_VEL;
}
```

```csharp
protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
        ButtonState.Pressed)
        this.Exit();
}
```

```csharp
//move asteroids
foreach (Sprite ast in asteroids)
{
    ast.Move();
    if (ast.position.X < 0 - ast.image.Width)
        ast.position.X = screen.Width;
    else if (ast.position.X > screen.Width)
        ast.position.X = 0 - ast.image.Width;
}
```

```csharp
//move ship
ship.Move();
if (ship.position.Y < 0)
{
    ship.position.Y = screen.Height;
    escapes++;
}
```

```csharp
//look for collision
int hit = 0;
foreach (Sprite ast in asteroids)
{
    if (BoundaryCollision(ship.Boundary(), ast.Boundary()))
    {
        //oh no, asteroid collision is imminent!
        EvasiveManeuver(ast);
        collisions++;
        hit++;
        break;
    }
}
```

```csharp
//if no collision, resume course
if (hit == 0)
{
 ship.velocityLinear.Y = SHIP_VEL;
}
base.Update(gameTime);
}
protected override void Draw(GameTime gameTime)
{
 GraphicsDevice.Clear(Color.CornflowerBlue);
 spriteBatch.Begin();
 foreach (Sprite ast in asteroids)
 ast.Draw();
 ship.Draw();
 string text = "Collisions:" + collisions.ToString();
 spriteBatch.DrawString(font, text, new Vector2(600, 0),
 Color.White);
 text = "Escapes:" + escapes.ToString();
 spriteBatch.DrawString(font, text, new Vector2(600, 25),
 Color.White);
 spriteBatch.DrawString(font, ship.ToString(), new Vector2(0, 0),
 Color.White);
 spriteBatch.End();
 base.Draw(gameTime);
}
void EvasiveManeuver(Sprite ast)
{
 //for now, just stop the ship
 ship.velocityLinear.Y = 0.0f;
}
bool BoundaryCollision(Rectangle A, Rectangle B)
{
 return A.Intersects(B);
}
}
```

## 径向碰撞检测

“径向”一词指射线或半径（radius的复数），意味着这种碰撞检测形式使用对象的半径。另一个常用术语是“距离”或“球形”碰撞测试。在某些情况下，使用包围球来对渲染场景中的网格进行3D碰撞测试，这是包围圆的3D版本。（同样，包围盒代表矩形边界碰撞测试的3D版本）。虽然可以对宽高比失衡（宽度与高度之比）的图像进行径向碰撞检测，但当图像尺寸均匀时效果最佳。这里的第一个图，图10.3，展示了包围圆如何无法正确对应图像的宽度和高度，因此此半径需要手动设置。

**图 10.3** 非方形图像周围的包围圆。

![](img/d41fcfb94f02022f7416ccf67661ae3f_154_0.png)

但如果图像的宽度和高度均匀，如图10.4所示，则可以使用图像的宽度或高度作为半径，从而简化一切。径向碰撞测试的优点在于只需要一个浮点数——半径，以及一个计算两个对象之间距离的方法。此插图还展示了减少图像中空白区域的重要性。此插图中的透明背景像素（方框内的区域）应尽可能靠近飞船可见像素的边缘，以改善碰撞结果。半径和距离因子永远不会完美，因此通常需要减小两个精灵的整体半径。我在测试中发现，80%能产生良好的结果。由于某些图像的形状，将半径减小50%甚至可能有所帮助，尤其是在高速街机风格的游戏中，速度无论如何都会超过碰撞误差。

在使用径向碰撞检测时，以下方法将很有帮助：

```csharp
bool RadialCollision(Vector2 A, Vector2 B, float radius1, float radius2)
{
    double diffX = A.X - B.X;
    double diffY = A.Y - B.Y;
    double dist = Math.Sqrt(Math.Pow(diffX, 2) + Math.Pow(diffY, 2));
    return (dist < radius1 + radius2);
}
```

带有Sprite属性的重载将使该方法在游戏中更加有用：

```csharp
bool RadialCollision(Sprite A, Sprite B)
{
    float radius1 = A.image.Width / 2;
    float radius2 = B.image.Width / 2;
    return RadialCollision(A.position, B.position, radius1, radius2);
}
```

![](img/d41fcfb94f02022f7416ccf67661ae3f_155_0.png)

**图 10.4** 包围圆显示从中心到所有点的半径。

要测试径向碰撞，只需修改边界碰撞程序，使其在程序的Update()方法中调用RadialCollision()而不是BoundaryCollision()。

## 评估损伤

我们现在有两种算法来测试精灵碰撞：边界碰撞和径向碰撞。检测碰撞是游戏中整体碰撞处理代码的第一半。第二半涉及以有意义的方式响应碰撞事件。

响应碰撞的方式与世界计算机网络中的游戏一样多——也就是说，做这件事没有固定的“正确”或“错误”方式；这取决于游戏性。我将分享一种相当通用的响应碰撞事件的方法，即找出另一精灵相对于主精灵的位置。

首先，我们已经知道发生了碰撞，因此这是碰撞后响应，而不是预测性响应。问题不在于是否发生了碰撞，而在于另一精灵位于何处。请记住，精灵的中心代表其位置。因此，如果我们在主精灵周围创建四个虚拟方框，然后使用它们来测试与碰撞方的碰撞，我们就可以大致了解其位置：上方、下方、左侧或右侧，如图10.5所示。

图 10.5 使用四个碰撞响应方框快速确定碰撞对象位置。

![](img/d41fcfb94f02022f7416ccf67661ae3f_156_0.png)

会出现碰撞方同时位于两个虚拟方框内的情况，但我们并不追求完美结果，只需要一个对游戏来说“足够好”的一般结果即可。如果你正在开发一款节奏缓慢且像素级碰撞至关重要的游戏，编写更精确的碰撞响应代码就至关重要，可能是为每个精灵独特的美术手动编码的边界和径向碰撞值的组合。甚至将附肢分离为单独的精灵并使其相对于主体移动，然后对整体“游戏对象”的每个项目进行碰撞测试也可能有所帮助。图10.6显示了新边界碰撞示例的截图，该示例现在内置了一些碰撞避免智能。程序的源代码包含在清单10.3中。

![](img/d41fcfb94f02022f7416ccf67661ae3f_157_0.png)

图 10.6 飞船现在具有避免碰撞的基本智能。

## 清单 10.3 带有碰撞避免AI的新边界碰撞程序源代码

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Random rand;
    Viewport screen;
    SpriteFont font;
    Texture2D[] asteroids;
    Sprite ship;
    int collisions = 0;
    int escapes = 0;
    int hits = 0;
    int level = 0;
    const float SHIP_VEL = 1.5f;
    const float SHIP_ACCEL = 0.2f;
    const float ESCAPE_VEL = 2.5f;
    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }
    protected override void Initialize()
    {
        base.Initialize();
    }
    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        screen = GraphicsDevice.Viewport;
        rand = new Random();
        font = Content.Load<SpriteFont>("WascoSans");
    }
}
```



```csharp
//create asteroids
asteroids = new Sprite[4];
for (int n=0; n<4; n++)
{
    asteroids[n] = new Sprite(Content, spriteBatch);
    asteroids[n].Load("asteroid");
    asteroids[n].position.X = (n+1) * 90;
    asteroids[n].position.Y = (float)rand.Next(0, 768);
    asteroids[n].scale = Next(2);
    asteroids[n].velocityLinear.X = (float)
    ((double)factor * rand.NextDouble());
}
```

```csharp
//create ship
ship = new Sprite(Content, spriteBatch);
ship.Load("ship");
ship.position = new Vector2(390, screen.Height);
ship.scale = 0.2f;
ship.velocityLinear.Y = -SHIP_VEL;
}
```

```csharp
protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
        ButtonState.Pressed)
        this.Exit();
}
```

```csharp
//move asteroids
foreach (Sprite ast in asteroids)
{
    ast.Move();
    if (ast.position.X < 0 - ast.image.Width)
        ast.position.X = screen.Width;
    else if (ast.position.X > screen.Width)
        ast.position.X = 0 - ast.image.Width;
}
```

```csharp
//move ship
ship.Move();
if (ship.position.Y < 0)
{
    ship.position.Y = screen.Height;
    escapes++;
}
```

```csharp
//look for collision
foreach (Sprite ast in asteroids)
{
    if (RadialCollision(ship, ast))
    {
        //oh no, asteroid collision is imminent!
        EvasiveManeuver(ast);
        collisions++;
        hit++;
    }
}
```

```csharp
//accelerate
if (ship.velocityLinear.Y >= -SHIP_VEL)
{
    ship.velocityLinear.Y -= SHIP_ACCEL;
    if (ship.velocityLinear.Y < -SHIP_VEL)
        ship.velocityLinear.Y = -SHIP_VEL;
}
else if (ship.velocityLinear.Y < SHIP_VEL)
{
    ship.velocityLinear.Y += SHIP_ACCEL;
    if (ship.velocityLinear.Y > SHIP_VEL)
        ship.velocityLinear.Y = SHIP_VEL;
}
base.Update(gameTime);
```

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin();

    foreach (Sprite ast in asteroids)
    {
        ast.Draw();
        ast.color = Color.White;
    }

    ship.Draw();

    string text = "Intersections:" + collisions.ToString();
    spriteBatch.DrawString(font, text, new Vector2(600, 0), Color.White);

    text = "Kills:" + kills.ToString();
    spriteBatch.DrawString(font, text, new Vector2(600, 25), Color.White);

    text = "Escapes:" + escapes.ToString();
    spriteBatch.DrawString(font, text, new Vector2(600, 50), Color.White);

    float survival = 100.0f / (((float)collisions / (float)kills));
    text = "Survival:" + survival.ToString("N2") + "%";
    spriteBatch.DrawString(font, text, new Vector2(600, 75), Color.White);

    spriteBatch.DrawString(font, ship.ToString(), new Vector2(0, 0), Color.White);

    spriteBatch.End();
    base.Draw(gameTime);
}
```

```csharp
void EvasiveManeuver(Sprite ast)
{
    ast.color = Color.Red;

    //shortcuts for ship
    int SW = (int)(float)(ship.image.Width * ship.scale);
    int SH = (int)(float)(ship.image.Height * ship.scale);
    int SX = (int)ship.position.X - SW/2;
    int SY = (int)ship.position.Y - SH/2;
    //create boundary boxes around the ship
    Rectangle[] boxes = new Rectangle[4];
    boxes[0] = ship.Boundary(); //upper
    boxes[0].Y -= SH;
    boxes[1] = ship.Boundary(); //lower
    boxes[1].Y += SH;
    boxes[2] = ship.Boundary(); //left
    boxes[2].X -= SW;
    boxes[3] = ship.Boundary(); //right
    boxes[3].X += SW;
    if (boxes[0].Intersects(ast.Boundary()))
    {
        ship.velocityLinear.Y = SHIP_VEL * ESCAPE_VEL;
    }
    else if (boxes[1].Intersects(ast.Boundary()))
    {
        ship.velocityLinear.Y = SHIP_VEL * ESCAPE_VEL;
    }
    else if (boxes[2].Intersects(ast.Boundary()))
    {
        ship.velocityLinear.Y = SHIP_VEL * ESCAPE_VEL;
    }
    else if (boxes[3].Intersects(ast.Boundary()))
    {
        ship.velocityLinear.Y = SHIP_VEL * ESCAPE_VEL;
    }
    //check for a "kill", intersection with small inner box
    Rectangle kill = ship.Boundary();
    int shrink = kill.Width / 4;
    int shrinkk = kill.Height / 4;
    kill.Inflate(-shrink, -shrinkk);
    if (kill.Intersects(ast.Boundary()))
        kills++;
}
```

```csharp
bool BoundaryCollision(Rectangle A, Rectangle B)
{
    return A.Intersects(B);
}
```

```csharp
bool RadialCollision(Sprite A, Sprite B)
{
    float radius1 = A.image.Width / 2;
    float radius2 = B.image.Width / 2;
    return RadialCollision(A.position, B.position, radius1, radius2);
}
```

```csharp
bool RadialCollision(Vector2 A, Vector2 B, float radius1, float radius2)
{
    double diffX = A.X - B.X;
    double diffY = A.Y - B.Y;
    double dist = Math.Sqrt(Math.Pow(diffX, 2) + Math.Pow(diffY, 2));
    return (dist < radius1 + radius2);
}
```

这可能是我们迄今为止最长的示例程序，即使考虑到 Sprite 类现在位于不同的源代码文件中。游戏 AI 是一个具有挑战性的主题。通过研究算法对小行星碰撞的响应方式，你可以将此技术应用于任意数量的游戏场景，以改进游戏性和/或通过使你的 AI 精灵更加智能来增加难度。

## 摘要

我们学习了通过边界和径向碰撞方法进行碰撞检测，并使用这些算法来研究游戏代码中的碰撞响应。当碰撞算法可用时，它真正打开了我们第一次制作游戏的能力。正如我们在本小时的最后一个示例中所见，对碰撞的响应级别可以是基础或高级、简单或相当智能，就像本示例中的飞船所展示的那样。

## 问答

Q. AI 代码并不总能让飞船完全避开小行星。有没有办法微调碰撞响应代码，使其永远不会被击中？

A. 实际上不行，因为屏幕上有几个小行星精灵，以不同速度移动，无法进行完美预测。但是，如果算法能够同时向左、向右以及向上、向下观察，那么可能有可能提高精灵的闪避能力。

Q. 演示右上角的统计数据很有趣。是否可以添加更多飞船，让它们竞争看哪一艘能在不被摧毁的情况下穿过屏幕，或者也许与玩家对战？

A. 绝对可以！这是另一个可以改编为带有玩家输入的真实游戏的游戏性示例。

## 工作坊

## 测验

- 1. 边界矩形碰撞检测涉及什么形状？
- 2. 径向碰撞检测涉及什么形状？
- 3. 哪个 XNA 函数使径向碰撞检测成为可能？

## 答案

- 1. 矩形
- 2. 圆形
- 3. 没有；我们必须自己计算距离！

## 练习

在观看飞船响应小行星碰撞而加速、减速或倒退时，你是否想到任何改进小行星避让算法智能的方法？我认为在四个角添加响应框（除了四个面向方向的框之外）将大大改善飞船的响应。从四个响应框增加到八个，将防止飞船在小行星从侧面飞来且飞船做出反应，然后小行星触发上方或下方框时出现“卡顿”。在角上添加框后，可以将立即向前或向后的响应编程到程序中，大大提高生存率。看看你能用自己的想法做些什么来提高生存率！

如果你更喜欢更具互动性的游戏，而不是被动的演示，第二个练习可能更有趣。与其改进 AI，不如添加用户输入支持，使其成为一个游戏，而不仅仅是一个演示。

## 第 11 小时

## 管理大量精灵

本小时你将学到：

- 机器人垃圾收集器
- 构建示例
- 模拟群体动态

到目前为止，我们在精灵编程领域已经开发了许多功能，但在尝试创建严肃游戏之前，我们仍有大量工作要做。到目前为止，你已经学到了足够多的知识来制作一个简单的游戏。这现在不会成为问题，如果你想在本书接近中点时休息一下，去开发一款自己设计的简单游戏，那么现在是练习到目前为止所学技能的好时机。

我们将学习如何管理大量游戏对象，在这里这些对象表示为精灵。有些人使用“实体”一词来指代游戏对象，在这种情况下，我们将使用实体管理器。虽然每个游戏都会以不同的方式编程以满足其设计目标，但每个游戏（无论是像乒乓球那样简单，还是像魔兽世界那样复杂）中都会出现一些常见的编程模式。这些模式非常普遍，以至于在游戏开发的早期被收集到游戏库中，后来又发展成了今天所谓的游戏引擎。我们没有时间为 Windows Phone 构建一个游戏引擎，但我们至少可以涉猎一下，并学习如何高效地管理大量游戏对象。

## 机器人垃圾收集器

本小时的示例是机器人垃圾收集器的模拟。机器人表示为白色圆圈，垃圾物品表示为红色方块。机器人清洁器会寻找最近的垃圾物品并向其移动，在接触时清除垃圾。图 11.1 显示了只有一个机器人运行的模拟。





### 图 11.1 带人口控制 AI 的机器人垃圾收集器模拟。

![](img/d41fcfb94f02022f7416ccf67661ae3f_164_0.png)

为了让模拟更有趣，它具有根据现有清洁工数量自动管理产生的垃圾量的功能。左下角的减号按钮用于移除清洁工，右下角的相应加号按钮用于添加新清洁工。只要还有垃圾剩余，新垃圾就会被相当缓慢地添加。但如果清洁工数量增加且垃圾减少，则会更快地添加更多垃圾，以让清洁工保持忙碌。图 11.2 显示了有五个清洁工的模拟。请注意重生时间。

### 图 11.2 存在五个机器人清洁工，这增加了垃圾产生率。

![](img/d41fcfb94f02022f7416ccf67661ae3f_164_1.png)

使用一个两个垃圾项对应一个机器人清洁工的算法来调整速度。如果垃圾项数量少于清洁工数量的两倍，则速度会增加（通过加快重生时间）。通过观察模拟随时间的运行，你可以看到只要数量合理，就能保持平衡。添加多达 100 个或更多机器人清洁工会导致垃圾产生切换到高速档以跟上！请参见图 11.3 了解示例。

![](img/d41fcfb94f02022f7416ccf67661ae3f_165_0.png)

### 图 11.3 机器人清洁工数量失控！

> 不要让原始的美术作品阻止你学习本节的示例。此处共享的代码在你未来的游戏项目中将非常有价值。

## 构建示例

本节的模拟项目有一些资源要求，你可以从本节的资源文件中获取，也可以自己制作。按钮图像只是一个 64x64 的正方形。机器人由一个边缘带有 Alpha 透明度的 32x32 白色圆圈表示。垃圾由一个 32x32 的红色正方形表示。如果你愿意，可以自由使用不同的图像，甚至可以是小机器人和垃圾图像！你也可以更改美术主题；比如昆虫和食物怎么样？

## 按钮类

需要一个辅助类来处理用于增加和减少机器人数量的按钮。Button 类（参见清单 11.1）继承自 Sprite，因此它将拥有 Sprite 的所有功能，甚至更多。

### 清单 11.1 按钮类的源代码

```
public class Button : Sprite
{
    public string text;
    private SpriteBatch p_spriteBatch;
    private SpriteFont p_font;

    public Button(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font) :
        Base(content, spriteBatch)
    {
        p_spriteBatch = spriteBatch;
        p_font = font;
        Load("button");
        text = "";
        color = Color.LightGreen;
    }

    public void Draw()
    {
        base.Draw();
        Vector2 size = p_font.MeasureString(text);
        Vector2 pos = position;
        pos.X -= size.X / 2;
        pos.Y -= size.Y / 2;
        p_spriteBatch.DrawString(p_font, text, pos, color);
    }

    public bool Tapped(Vector2 pos)
    {
        Rectangle rect = new Rectangle((int)pos.X, (int)pos.Y, 1, 1);
        return Boundary().Intersects(rect);
    }
}
```

从代码中可以看出，构造函数需要 ContentManager 和 SpriteBatch 参数（它们只是直接传递给 Sprite 构造函数），以及第三个参数 SpriteFont，以便按钮可以自行打印文本。Draw() 计算文本的大小并尝试将其居中。本示例中使用的字体是 Wasco Sans Bold 36 磅，但如果你愿意，可以使用不同的字体。Tapped() 方法接收点击/轻触的位置作为参数，并检查按钮是否被轻触，返回 true 或 false。

> 该 Button 类将与其他几个类一起在 GUI 课时中更详细地介绍——期待第 20 课时，“创建图形用户界面。”

## 主源代码

清单 11.2 包含实体分组演示程序的主源代码。我们将在之后介绍新的辅助方法。

### 清单 11.2 实体分组演示程序的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    TouchLocation oldTouch;
    Random rand;
    SpriteFont font, buttonFont;

    Button plus, minus;
    List<Sprite> cleaners;
    Texture2D circleImage;
    List<Sprite> trash;
    Texture2D trashImage;
    int lastTime = 0;
    int target = 1;
    int respawn = 500;
    int score = 0;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        rand = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");
        buttonFont = Content.Load<SpriteFont>("ButtonFont");
        //create minus button
        minus = new Button(Content, spriteBatch, buttonFont);
        minus.position = new Vector2(32, 480 - 32);
        minus.text = "-";
        //create plus button
        plus = new Button(Content, spriteBatch, buttonFont);
        plus.position = new Vector2(900 - 32, 480 - 32);
        plus.text = "+";
        //create cleaners group
        cleaners = new List<Sprite>();
        circleImage = Content.Load<Texture2D>("circle");
        AddCleaner();
        //create trash group
        trash = new List<Sprite>();
        trashImage = Content.Load<Texture2D>("trash");
        AddTrash();
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
            this.Exit();
        //get state of touch input
        TouchCollection touchInput = TouchPanel.GetState();

        if (touchInput.Count > 0)
        {
            TouchLocation touch = touchInput[0];

            if (touch.State == TouchLocationState.Pressed &
                oldTouch.State == TouchLocationState.Released)
            {
                if (minus.Tapped(touch.Position))
                {
                    RemoveCleaner();
                    if (plus.Tapped(touch.Position))
                        AddCleaner();
                }
                oldTouch = touch;
            }
        }

        // add new trash item periodically
        if ((int)gameTime.TotalGameTime.TotalMilliseconds >
            lastTime + respawn)
        {
            lastTime = (int)gameTime.TotalGameTime.TotalMilliseconds;
            AddTrash();
        }

        if (trash.Count > cleaners.Count * 2)
        {
            respawn += 1;
            if (respawn > 1000)
                respawn = 1000;
        }
        else
        {
            respawn -= 1;
            if (respawn < 10)
                respawn = 10;
        }

        // move the cleaners
        for (int n = 0; n < cleaners.Count; n++)
        {
            // find trash to pick up
            target = FindNearestTrash(cleaners[n].position);
            if (target > -1)
            {
                float angle = TargetAngle(cleaners[n].position,
                    trash[target].position);
                cleaners[n].velocityLinear = Velocity(angle, 2.0f);
                cleaners[n].Move();
            }
        }

        // look for collision with trash
        CollectTrash(cleaners[n].position);

        // look for collision with other cleaners
        for (int c = 0; c < cleaners.Count; c++)
        {
            if (n != c)
            {
                while (cleaners[n].Boundary().Intersects(
                    cleaners[c].Boundary()))
                {
                    cleaners[c].velocityLinear.X += 0.001f;
                    cleaners[c].velocityLinear.Y += 0.001f;
                    cleaners[c].Move();
                }
            }
        }
        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.DarkBlue);
        spriteBatch.Begin();

        minus.Draw();
        plus.Draw();

        foreach (Sprite spr in trash)
            spr.Draw();

        foreach (Sprite spr in cleaners)
            spr.Draw();

        spriteBatch.DrawString(font,
            "Cleaners:" + cleaners.Count.ToString(),
            Vector2.Zero, Color.White);
        spriteBatch.DrawString(font, "Trash:" + trash.Count.ToString(),
            new Vector2(0, 25), Color.White);
        spriteBatch.DrawString(font, "Score:" + score.ToString(),
            new Vector2(0, 50), Color.White);
        spriteBatch.DrawString(font, "Respawn:" + respawn.ToString(),
            new Vector2(0, 75), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

## 主模拟功能代码

驱动模拟的“核心”代码将在接下来的清单 11.3 中介绍。在这里，我们找到了查找最近垃圾项、将机器人移向垃圾、添加新机器人、移除机器人以及计算距离和速度的辅助方法。其中一些方法，例如 AddCleaner() 和 RemoveCleaner()，本可以直接在程序调用它们的地方编写，但这种方法更加整洁且可重用。




## LISTING 11.3 整个分组演示程序（续）

```
void RemoveCleaner()
{
    if (cleaners.Count > 0)
    cleaners.RemoveAt(0);
}

void AddCleaner()
{
    Sprite obj = new Sprite(Content, spriteBatch);
    obj.image = circleImage;
    obj.position = new Vector2((float)rand.Next(0, 760),
    (float)rand.Next(0, 450));
    cleaners.Add(obj);
}

void AddTrash()
{
    Sprite obj = new Sprite(Content, spriteBatch);
    obj.image = trashImage;
    obj.position = new Vector2((float)rand.Next(0, 760),
    (float)rand.Next(0, 450));
    trash.Add(obj);
}

int FindNearestTrash(Vector2 pos)
{
    int target = -1;
    float closest = 9999;

    if (trash.Count == 0) return -1;

    for (int n = 0; n < trash.Count; n++)
    {
    float dist = Distance(pos, trash[n].position);
    if (dist < closest)
    {
    closest = dist;
    target = n;
    }
    }

    return target;
}

void CollectTrash(Vector2 pos)
{
    if (trash.Count == 0) return;

    for (int n = 0; n < trash.Count; n++)
    {
    float dist = Distance(pos, trash[n].position);
    if (dist < 8)
    {
    score++;
    trash.RemoveAt(n);
    break;
    }
    }
}

float Distance(Vector2 A, Vector2 B)
{
    double diffX = A.X - B.X;
    double diffY = A.Y - B.Y;
    double dist = Math.Sqrt(Math.Pow(diffX, 2) + Math.Pow(diffY, 2));
    return (float)dist;
}

float TargetAngle(Vector2 p1, Vector2 p2)
{
    return TargetAngle(p1.X, p1.Y, p2.X, p2.Y);
}

float TargetAngle(double x1, double y1, double x2, double y2)
{
    double deltaX = (x2 - x1);
    double deltaY = (y2 - y1);
    return (float)Math.Atan2(deltaY, deltaX);
}

Vector2 Velocity(float angle, float acceleration)
{
    double x = Math.Cos(angle) * acceleration;
    double y = Math.Sin(angle) * acceleration;
    return new Vector2((float)x, (float)y);
}
}
```

## 模拟群体动态

此仿真示例的关键是一对名为 cleaners 和 trash 的链表。链表是一种用于单一数据类型的托管集合，例如我们的 Sprite 类。在 C# 中，列表使用括号中的数据类型（Sprite）作为模板定义：List<Sprite> cleaners；

列表在 LoadContent() 中创建：
cleaners = new List<Sprite>();

此时，列表已准备好填充 Sprite 对象。每个对象都是一个独立的、完整的 Sprite 对象，拥有自己的属性和方法。新对象通过 Add() 方法添加到列表中。这段代码创建一个新的 Sprite 对象并将其添加到列表：

```
Sprite sprite = new Sprite(Content, spriteBatch);
sprite.position = new Vector2(0, 0);
cleaners.Add(sprite);
```

> 测试表明，当机器人数量超过约 250 个时，仿真会卡死，此时很难点击减号按钮来减少数量。

## 使用列表对象

你可以随意向列表中添加任意数量的对象，可以使用 for 循环，也可以从关卡文件读取数据，或通过任何其他方式，列表会根据需要自动增长以容纳所有添加的对象。对象添加到列表后，在某种程度上可以被遗忘。由我们来确保以后如果想使用特定对象，能够识别列表中的每个对象。例如，如果游戏中的所有对象都像这样存储在列表中，而你想高亮显示玩家角色，那么必须有一种方法能在所有其他对象中唯一标识该 Sprite。可以通过向 Sprite 类添加标识符（例如 ID 号或名称字符串）来实现。在这个仿真中我们不这么做，因为每个对象都受到平等对待。

访问列表中所有对象的位置至少有两个不同的地方——来自 Update() 和 Draw()。这同样是最少次数，而你可能需要在其他地方访问列表以测试碰撞或出于其他目的。遍历列表有两种方式：使用 for 循环或使用 foreach 迭代器。

List 的一个属性提供了它包含的项目数量，称为 Count。例如：

```
for (int n = 0; n < cleaners.Count; n++)
{
    //reference cleaners[n]
}
```

访问列表的另一种方式是使用类似这样的 foreach 循环：

```
foreach (Sprite sprite in cleaners)
{
    //reference sprite
}
```

## 创建和使用列表

List 类似于数组，但使用起来要容易得多。让我们学习如何为其他对象创建 List 容器。

- 1. 在程序的全局变量部分定义新的 List 变量。在括号中，你将定义 List 将包含的数据类型——可以是任何类型，例如 Sprite、int 或 string。

  ```
  List<string> groceries;
  ```

- 2. 创建或初始化 List 变量，同样在括号中指定数据类型。
  - 另外，不要忘记末尾的括号！括号表示这是一个函数——或者更确切地说，是方法——调用，确切地说是构造函数。

  ```
  groceries = new List<string>();
  ```

- 3. 向列表中添加项目，如下所示：

  ```
  groceries.Add("butter");
  groceries.Add("milk");
  groceries.Add("bread");
  ```

- 4. 使用带有 groceries.Count 属性的 for 循环，或使用 groceries 对象的 foreach 循环来访问列表中的项目。

  ```
  foreach (string item in groceries)
  {
      // ... do something with the item here
  }
  ```

## 迭代技术对比

两种迭代机制各有明显优势，具体取决于编程需求。当你想要查找列表中某个对象的索引位置，并稍后使用索引器（[]）引用它时，数值 for 循环非常有用。例如，你可以用一个数字变量跟踪“已点击”的对象，然后使用该变量在列表中索引，如下所示：`cleaners[clicked].Move();`

如果你只是想快速更新每个对象，foreach 循环更易于使用，通常用于更新位置或绘制对象。当然，foreach 迭代还有许多其他用途，这只是一个示例。

在仿真项目中，所有机器人清洁器只需两行代码即可绘制：

```
foreach (Sprite spr in cleaners)
spr.Draw();
```

> 看起来非常复杂的人工智能行为似乎可以源自出人意料的简单算法。归根结底，简单规则也决定着人类在社交环境中的行为！

但在项目的另一部分，使用索引 for 循环来查找最近的垃圾。FindNearestTrash() 方法中的这段代码通过计算到垃圾列表中每个项目的距离来查找最近的垃圾项目，并使用名为 closest 的 int 变量跟踪最近项目的索引。然后可以通过使用该变量在 trash 中索引来找到该特定垃圾项目。

```
for (int n = 0; n < trash.Count; n++)
{
    float dist = Distance(pos, trash[n].position);
    if (dist < closest)
    {
        closest = dist;
        target = n;
    }
}
```

就这么简单！归根结底，在普通视频游戏中，我们用距离计算来做很多、很多事情！

## 总结

本节主要关注创建一组精灵，以便将它们作为一个组进行更新和绘制。在学习本节的基本前提时，我们开发了一个有趣的仿真，其对游戏人工智能有深远影响，可以进行研究和改进。本节介绍的基本代码以一种或另一种形式存在于大多数游戏引擎的核心中。

## 问答

- **Q.** 是否可以让游戏中的“机器人”相互碰撞，而不是彼此穿过？
- **A.** 可以做到，但由于许多机器人会朝向同一个垃圾项目，这会给程序增加负担。一个有趣的修改可能是让机器人只追逐尚未被锁定的垃圾。

- **Q.** 可以将简单的白色圆圈和红色方框替换为更好的美术资源吗？
- **A.** 当然可以。只需查看 circle.png 和 trash.png 文件，并用你自己的文件替换它们。但我建议将每个图像的大小保持在 32×32 像素。




## 研讨会

### 测验

- 1. 我们如何判断两个对象是否彼此靠近？
- 2. 我们使用什么 XNA 函数来将一个对象移向另一个对象？
- 3. 我们如何判断两个对象是否接触？

### 答案

- 1. 通过使用 Distance() 函数
- 2. Math.Atan2()
- 3. 通过使用碰撞检测

### 练习

当机器人清洁器彼此碰撞时，模拟会产生一些有趣的结果。仔细研读代码会发现一个 while 循环，当机器人与另一个机器人碰撞时，它会导致一个机器人跳开，以便快速解决碰撞问题。尝试删除这段代码，使机器人可以彼此碰撞而不会出现意外，并运行模拟以查看会发生什么。最终，大多数或所有机器人精灵会发生什么？

本页故意留空

## 第 12 小时

## 精灵颜色动画

本小时你将学到：

- 基础动画
- 主动画类
- 颜色动画
- 纯色动画
- 颜色循环
- 颜色反弹

颜色动画是一个不常被讨论的主题，可能是因为在游戏设计中，其可能性往往没有得到足够重视，或者设计者没有意识到这种技术的价值。为颜色制作动画是指在游戏对象中循环颜色，以产生有趣的特效。最简单的例子是一个逐渐消失的游戏对象，这或许是 _唯一_ 多年来真正得到广泛使用的颜色动画，用于表示一个正在消失、被杀死或被移除的对象，具体取决于游戏的主题。SpriteBatch 的功能包括使用任何 RGBA 颜色绘制纹理的能力，颜色的任何分量（红、绿、蓝、Alpha）都可以随时更改。诀窍是学习如何根据时间以所需速率转换颜色，然后为动画定义属性，使其来回切换、循环（以创建“闪烁”效果）、遵循正弦波模式，等等。我们将通过示例代码研究这些可能性，并编写一个基础 Animation 类，它将在下一小时与 Sprite 和变换动画一起使用。这将使你对面向对象编程的一个非常好的示例有扎实的了解。

## 颜色动画入门

我们将从一个新的 Animation 类开始，它可以转换精灵的颜色，作为第一种“可视”形式的动画。在下一小时，将向这个新类添加基本变换，以便平移、旋转、缩放和速度可以作为动画参数使用。然后，Animation 类将在第 14 小时“精灵帧动画”中进一步扩展，以包括基于自定义艺术作品的帧动画。

构建一个与 Sprite 类协同工作但又不渗入 Sprite 类（即不破坏它）的动画系统时，首先要考虑的重要一点是：设计动画系统，使其使用变换或变化值，而不是 Sprite 的内部属性。Animation 将是 Sprite 的一个被动、非侵入式助手，生成程序员可以根据需要使用或忽略的变换值。Animation 可以集成在 Sprite 内部，或者一个或多个动画可以在主程序代码中应用于精灵。

这个动画系统的第二个重要方面是，应用于精灵的动画不会是永久的。单个动画会被处理到结束，然后被移除。这使我们能够编写“发射即忘”式的动画代码：设置一个动画事件，将其打开，然后只是看着它运行。完成后，动画对象会被删除。现在，如果你希望动画继续，那也完全没问题。你可以控制何时何地将动画属性设置为 false（这将导致它被移除）。为了以这种“发射即忘”的方式工作，Sprite 类需要能够同时处理多个动画。这需要一个托管列表。

## 主动画类

主动画类或基础 Animation 类，所有“功能性”动画子类都将从中派生，必须具备用于修改 Sprite 中属性的某些方法。如果我们想为颜色制作动画，必须包含 ModifyColor() 方法。如果我们想为缩放制作动画，则需要 ModifyScale() 方法。基础 Animation 类中实际上不需要很多这样的方法，因为我们只需要为会影响精灵外观或行为的事物制作动画。请记住，我们的 Sprite 类已经具备执行变换（更改位置、旋转和缩放）的能力。虽然可以为 Sprite 中的基本变换属性制作动画，但这种情况很少见。尽管如此，我们仍必须赋予程序员为变换制作动画的能力。清单 12.1 包含我们的基础 Animation 类。

## 清单 12.1 动画类源代码

```
public class Animation
{
    public bool animating;

    public Animation()
    {
        animating = false;
    }

    public virtual void Update()
    {
    }

    public virtual Color ModifyColor(Color original)
    {
        return original;
    }

    public virtual Vector2 ModifyPosition(Vector2 original)
    {
        return original;
    }

    public virtual float ModifyRotation(float original)
    {
        return original;
    }

    public virtual float ModifyScale(float original)
    {
        return original;
    }
}
```

## 将动画作为基类使用

请注意 Animation 中的方法如何返回传递的参数。这是一种默认行为，只会延续子类未修改的任何属性。例如，如果我们只进行颜色动画，而不更改旋转或任何其他属性，那么旋转将被子类完全忽略，对正在处理的动画没有任何影响。我们将在本小时稍后查看一些变换动画的基本示例。

Animation 的子类应该至少重写一个 ModifyXXX() 方法才能做些有用的事情。除非至少修改了其中一个，否则不会发生动画，该类基本上什么也不做。另一方面，同一个类可以执行多种类型的动画！假设你希望一个精灵在屏幕上来回移动，同时旋转和缩放——这个动画系统可以处理该任务。然后，该精灵可用于碰撞测试，精灵行为的所有其他方面都保持不变！也许 Animation 最简单的功能性子类可能是这样的：

```
public class AnimationTemplate : Animation
{
    public AnimationTemplate()
        : base()
    {
    }

    public void Update()
    {
    }
}
```

你可以将其用作自定义动画的模板，只需重写任何 ModifyXXX() 方法（例如 ModifyColor()）来修改你想要影响精灵行为的属性即可。Update() 方法可用于通用处理。在接下来的两个小时里，我们将使用 Update() 作为帧动画和变换的通用“泵”或“电机”。请注意，你还可以向 Animation 子类添加任何所需的变量。你还可以重写修改方法的参数列表，以产生自定义结果（例如现有动画的自定义子集）。

## 精灵类修改

Sprite 类需要进行一些更改以支持动画。首先，添加一个私有的 Animation 变量：

```
private Animation p_animation;
```

接下来，在 Sprite 构造函数中初始化该变量：

```
p_animation = null;
```

接下来，我们需要一个方法来设置当前动画。我们最终会用 List 替换它，并支持同时运行多个动画，但目前我们先从最基本的开始！

```
public void SetAnimation(Animation animation)
{
    p_animation = animation;
}
```

最后，我们需要一个新方法来启动动画！以下 Animate() 方法在接下来的两个章节中会发生很大变化。目前，我们只需要处理一种类型的动画（颜色循环）。

```
public void Animate()
{
    if (p_animation != null)
    {
        if (p_animation.animating)
        {
```





```
this.color = p_animation.ModifyColor(this.color);
```

## 颜色动画

颜色动画始于一种纯色，然后可以通过操纵颜色分量（红、绿、蓝和 alpha）来对其进行转换。在深入颜色循环之前，我们将先了解如何编写一个基本的纯色类，以开始尝试颜色动画。

### 纯色

纯色“动画”听起来可能自相矛盾，但这种做法实际上非常有用。虽然精灵可以绘制成任何所需的颜色，但这通常需要额外的全局变量，因为 Sprite 类不会跟踪颜色变化，只跟踪颜色属性。在游戏运行时实时更改颜色需要使用全局变量来跟踪颜色，并使用条件变量来触发颜色变化。我们可以使用 Animation 的子类来更轻松地处理纯色。

让我们从清单 12.2 开始，这是新 SolidColor 类的源代码，它继承自 Animation。这个类非常简单，因此是我们接下来学习颜色动画的一个良好起点。

### 清单 12.2 SolidColor 类的源代码

```
public class SolidColor : Animation
{
    public Color color;

    public SolidColor(Color color)
    : base()
    {
        this.color = color;
        animating = true;
    }

    public override Color ModifyColor(Color original)
    {
        return color;
    }
}
```

Solid Color 项目是本节包含的 Color Animation Demo 解决方案的一部分（解决方案中的多个项目出于方便共享一个通用内容项目）。要在解决方案中运行此特定项目，请右键单击项目名称，然后选择“调试” > “启动新实例”。这样，较大解决方案中的任何项目都可以进行调试，而 F5 将尝试运行当前“活动”项目。图 12.1 显示了程序运行的情况。屏幕上有三个移动的方框，它们在碰到边缘时会改变颜色。就这么简单！该项目的源代码在清单 12.3 中。

### 图 12.1 将纯色转换作为一种“动画”

![](img/d41fcfb94f02022f7416ccf67661ae3f_182_0.png)

### 清单 12.3 Solid Color 项目的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Random rand;
    SpriteFont font;
    Texture2D shapeImage;
    List<Sprite> shapes;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        rand = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");
        shapeImage = Content.Load<Texture2D>("box");

        Sprite box1 = new Sprite(Content, spriteBatch);
        box1.Image = new Sprite();
        box1.position = new Vector2(rand.Next(0, 200), rand.Next(0, 380));
        box1.velocityLinear = new Vector2(4.0f, 3.0f);
        box1.origin = new Vector2(64, 64);
        box1.SetAnimation(null);

        Sprite box2 = new Sprite(Content, spriteBatch);
        box2.Image = new Sprite();
        box2.position = new Vector2(rand.Next(200, 400), rand.Next(0, 380));
        box2.velocityLinear = new Vector2(4.0f, 3.0f);
        box2.origin = new Vector2(64, 64);
        box2.SetAnimation(null);

        Sprite box3 = new Sprite(Content, spriteBatch);
        box3.Image = new Sprite();
        box3.position = new Vector2(rand.Next(400, 600), rand.Next(0, 380));
        box3.velocityLinear = new Vector2(4.0f, 3.0f);
        box3.origin = new Vector2(64, 64);
        box3.SetAnimation(null);

        shapes = new List<Sprite>();
        shapes.Add(box1);
        shapes.Add(box2);
        shapes.Add(box3);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        foreach (Sprite spr in shapes)
        {
            spr.Move();
            if (spr.position.X < 0 || spr.position.X > 800 ||
                spr.position.Y < 0 || spr.position.Y > 480)
            {
                spr.SetAnimation(new SolidColor(
                    new Color(rand.Next(255), rand.Next(255),
                    rand.Next(255))));
                if (spr.velocityLinear.X < 64 || spr.position.X > 800+64)
                    spr.velocityLinear.X = -1;
                if (spr.position.Y < 64 || spr.position.Y > 480+64)
                    spr.velocityLinear.Y = -1;
            }
            else
                spr.SetAnimation(new SolidColor(Color.White));
        }
        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        foreach (Sprite spr in shapes)
        {
            spr.Animate();
            spr.Draw();
        }

        spriteBatch.DrawString(font, "Solid Color Demo",
            new Vector2(0, 0), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

## 颜色循环

一种常见的颜色动画涉及在范围内循环颜色，并在两个限制之间来回切换或向任一方向循环。基础 CycleColor 类将帮助我们入门，然后我们可以从它编写子类来执行特定的颜色移动。源代码在清单 12.4 中。

### 清单 12.4 CycleColor 类的源代码

```
public class CycleColor : Animation
{
    public int red, green, blue, alpha;

    public CycleColor(int red, int green, int blue, int alpha)
        : base()
    {
        this.red = red;
        this.green = green;
        this.blue = blue;
        this.alpha = alpha;
        animating = true;
    }

    public override Color ModifyColor(Color original)
    {
        Color modified = original;

        if (animating)
        {
            int R = original.R + red;
            int G = original.G + green;
            int B = original.B + blue;
            int A = original.A + alpha;

            if (R < 0 || R > 255 || G < 0 || G > 255 || B < 0 || B > 255
                || A < 0 || A > 255)
            {
                animating = false;
            }
            modified = new Color(R, G, B, A);
        }
        return modified;
    }
}
```

该类将基于传递给 CycleColor() 构造函数的循环修饰符，将颜色从其原始值向上或向下循环，直到超出范围，此时动画停止。除非需要更快的颜色循环，否则每个颜色分量的修饰符通常为 +1 或 -1。让我们使用一个名为 Cycle Color Animation 的快速示例程序来测试它（请参见清单 12.5）。

添加了三个方框：红色、绿色和蓝色。这些方框会根据 CycleColor 类的属性完全淡入淡出为黑色，但如果为每个方框使用不同的颜色，它们就不会完全淡入淡出为黑色，而只是修改颜色分量以产生不同的颜色结果。设置初始条件（例如原始颜色）确实有影响，应事先考虑。在本节的合并 Visual Studio 解决方案中，此项目称为 Cycle Color Animation，如图 12.2 所示。

### 图 12.2 使用三个不同颜色的旋转方框演示颜色循环

![](img/d41fcfb94f02022f7416ccf67661ae3f_185_0.png)

### 清单 12.5 Cycle Color Animation 项目的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    TouchLocation oldTouch;
    SpriteFont font;
    Texture2D shapeImage;
    List<Sprite> shapes;
    CycleColor cycleRed, cycleGreen, cycleBlue;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        shapeImage = Content.Load<Texture2D>("box");

        Sprite redBox = new Sprite(Content, spriteBatch);
        redBox.image = shapeImage;
        redBox.position = new Vector2(200, 240);
        redBox.origin = new Vector2(64, 64);
        redBox.velocityAngular = 0.85f;
        redBox.color = new Color(255, 0, 0);

        Sprite greenBox = new Sprite(Content, spriteBatch);
        greenBox.image = shapeImage;
        greenBox.position = new Vector2(400, 240);
        greenBox.origin = new Vector2(64, 64);
        greenBox.velocityAngular = 0.05f;
        greenBox.color = new Color(0, 255, 0);

        Sprite blueBox = new Sprite(Content, spriteBatch);
        blueBox.image = shapeImage;
        blueBox.position = new Vector2(600, 240);
        blueBox.origin = new Vector2(64, 64);
        blueBox.velocityAngular = 0.05f;
        blueBox.color = new Color(0, 0, 255);

        cycleRed = new CycleColor(1, 0, 0, 0);
        redBox.SetAnimation(cycleRed);

        cycleGreen = new CycleColor(0, -1, 0, 0);
        greenBox.SetAnimation(cycleGreen);

        cycleBlue = new CycleColor(0, 0, -1, 0);
        blueBox.SetAnimation(cycleBlue);

        shapes = new List<Sprite>();
        shapes.Add(redBox);
    }
}





shapes.Add(greenBox);
shapes.Add(blueBox);
}
protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
    ButtonState.Pressed)
    this.Exit();

    foreach (Sprite spr in shapes)
    {
        spr.Rotate();
        spr.Move();
    }

    if (!cycleBlue.animating)
    {
        cycleBlue.blue *= -1;
        cycleBlue.animating = true;
    }

    if (!cycleGreen.animating)
    {
        cycleGreen.green *= -1;
        cycleGreen.animating = true;
    }

    if (!cycleRed.animating)
    {
        cycleRed.red *= -1;
        cycleRed.animating = true;
    }

    base.Update(gameTime);
}
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin();
    foreach (Sprite spr in shapes)
    {
        spr.Animate();
        spr.Draw();
    }

    spriteBatch.DrawString(font, "Color Animation Demo",
    new Vector2(0, 0), Color.White);

    spriteBatch.End();
    base.Draw(gameTime);
}
}

本节的示例合并为一个 Visual Studio 解决方案，以便它们可以共享相同的内容（一张白色方框图像）。要在合并的解决方案中运行特定项目，右键单击该项目，然后使用“调试，启动新实例”。或者，你可以选中任意一个项目，将其设为活动项目，然后按 F5 运行它。

## 颜色弹跳

上一示例中的代码可以通过 CycleColor 的一个新子类进行改进，该子类会在指定范围内自动“弹跳”颜色分量。这个新子类称为 CycleColorBounce，如清单 12.6 所示。由于此类不假设颜色分量范围会在 0 和 255 之间弹跳，因此每个颜色分量都定义了 min 和 max 属性，类型为整数。虽然像 Vector4 这样的更复杂的数据类型可以在一定程度上清理代码，但我追求的是清晰度。现在，这个 Animation 子类永远不会通过将 animating 设置为 false 来结束，因此除非发生干预，否则此动画将永远继续。另一种可能性是让它在结束前执行一次前后弹跳。然后，如果你想再次执行动画，可以重新启动它。

## 清单 12.6 CycleColorBounce 类的源代码

```csharp
public class CycleColorBounce : CycleColor
{
    public int rmin, rmax, gmin, gmax, bmin, bmax, amin, amax;

    public CycleColorBounce(int red, int green, int blue, int alpha)
        : base(red, green, blue, alpha)
    {
        rmin = gmin = bmin = amin = 0;
        rmax = gmax = bmax = amax = 255;
    }

    public override Color ModifyColor(Color original)
    {
        Color modified = original;

        if (animating)
        {
            int R = original.R + red;
            int G = original.G + green;
            int B = original.B + blue;
            int A = original.A + alpha;

            if (R < rmin)
            {
                R = rmin;
                red *= -1;
            }
            else if (R > rmax)
            {
                R = rmax;
                red *= -1;
            }
            if (G < gmin)
            {
                G = gmin;
                green *= -1;
            }
            else if (G > gmax)
            {
                G = gmax;
                green *= -1;
            }
            if (B < bmin)
            {
                B = bmin;
                blue *= -1;
            }
            else if (B > bmax)
            {
                B = bmax;
                blue *= -1;
            }
            if (A < amin)
            {
                A = amin;
                alpha *= -1;
            }
            else if (A > amax)
            {
                A = amax;
                alpha *= -1;
            }

            modified = new Color(R, G, B, A);
        }
        return modified;
    }
}
```

颜色弹跳示例与上一示例非常相似，仅对变量声明和对象初始化进行了微小更改。我选择关闭精灵的旋转，只是为了让此示例与上一示例略有区别。演示此类的颜色弹跳程序的源代码在清单 12.7 中。

## 清单 12.7 颜色弹跳程序的源代码

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    SpriteFont font;
    Texture2D shapeImage;
    List<Sprite> shapes;
    CycleColorBounce cycleRed, cycleGreen, cycleBlue;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");
        shapeImage = Content.Load<Texture2D>("box");

        Sprite redBox = new Sprite(Content, spriteBatch);
        redBox.image = shapeImage;
        redBox.position = new Vector2(200, 240);
        redBox.origin = new Vector2(64, 64);
        redBox.color = new Color(255, 0, 0);

        Sprite greenBox = new Sprite(Content, spriteBatch);
        greenBox.image = shapeImage;
        greenBox.position = new Vector2(400, 240);
        greenBox.origin = new Vector2(64, 64);
        greenBox.color = new Color(0, 255, 0);

        Sprite blueBox = new Sprite(Content, spriteBatch);
        blueBox.image = shapeImage;
        blueBox.position = new Vector2(600, 240);
        blueBox.origin = new Vector2(64, 64);
        blueBox.color = new Color(0, 0, 255);

        cycleRed = new CycleColorBounce(-5, 0, 0, 0);
        cycleRed.rmin = 100;
        cycleRed.rmax = 200;
        redBox.SetAnimation(cycleRed);

        cycleGreen = new CycleColorBounce(0, -10, 0, 0);
        cycleGreen.gmin = 150;
        cycleGreen.gmax = 255;
        greenBox.SetAnimation(cycleGreen);

        cycleBlue = new CycleColorBounce(0, 0, -20, 0);
        cycleBlue.bmin = 0;
        cycleBlue.bmax = 255;
        blueBox.SetAnimation(cycleBlue);

        shapes = new List<Sprite>();
        shapes.Add(redBox);
        shapes.Add(greenBox);
        shapes.Add(blueBox);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        foreach (Sprite spr in shapes)
        {
            spr.Rotate();
            spr.Move();
        }

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        foreach (Sprite spr in shapes)
        {
            spr.Animate();
            spr.Draw();
        }

        spriteBatch.DrawString(font, "Color Bouncing Demo",
            new Vector2(0, 0), Color.White);
        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

此示例包含在名为 Color Bouncing 的 Color Animation Demo 解决方案中，如图 12.3 所示。三个方框以不同的速率执行颜色循环弹跳，以演示动画系统的多功能性。

> 本节演示的所有颜色动画都可以应用于带有实际游戏美术的精灵，而不仅仅是白色形状。这些特效仅在简单的白色方框上进行演示，以作示例，展示可能的效果！

**图 12.3** 在最小值和最大值之间弹跳的颜色分量动画。

![](img/d41fcfb94f02022f7416ccf67661ae3f_192_0.png)

## 总结

本节我们仅触及了精灵动画的表面，接下来的两个节将有更多内容，涵盖变换动画（随时间而非瞬间改变精灵的基本变换），再下一个节将涵盖帧动画。

## 问答

**问。** 是否可以使用本章中的类为位图设置颜色动画？
**答。** 可以。

**问.** 如何使用颜色使位图精灵淡入淡出？
**答.** 实现方法是使用带有 alpha 通道的颜色循环。

## 研讨会

### 测验

- 1. 用于动画的基类名称是什么？
- 2. 用于将 Sprite 与 Animation 关联的方法名称是什么？
- 3. 如何将颜色动画应用于 Sprite 对象？

### 答案

- 1. Animation
- 2. Sprite.SetAnimation()
- 3. 一个或多个 ModifyXXX() 方法将更改应用于 Sprite 属性。

### 练习

本节的示例非常适合有创意的程序员发挥！不言而喻，你需要创建自己的动画类，即 Animation 的子类，随时间更改精灵的颜色，就像本节所示的示例一样。想出一种在游戏中非常有用的绝妙新技术，例如在对象“死亡”之前先淡入淡出黑色，然后爆发出绚丽的色彩——仅供参考！





*本页故意留空*

## 第 13 小时

## 精灵变换动画

本小时你将学到：

- 变换动画
- 位置变换
- 旋转和缩放变换
- 组合多个动画

上一小时介绍了一个功能强大的新 Animation 类，为 Sprite 对象添加了颜色动画效果功能。通过继承 Animation，我们可以在可重用的类中创建特定的动画效果，例如演示随时间颜色循环的 CycleColor 类。Animation 类还有许多尚未探索的可能性，因此我们将花费这一小时深入探讨实现起来容易且付出较少努力即可产生良好效果的新动画方面。具体来说，我们将研究如何对 Sprite 类现有属性中可应用的变换进行动画处理：位置、旋转和缩放。这些属性很重要，因为它们目前已在 Sprite 中实现，因此我们不会破坏已经正常工作的功能。相反，Animation 类的变体将为这些 Sprite 属性设置修改器，并对 Sprite.Animate() 方法进行更改以使其工作。

## 为 Animation 类添加变换支持

要对精灵执行变换，我们需要向 Sprite.Animate() 方法添加一些新代码。目前，该方法仅支持颜色动画，我们也希望支持变换。因此，以下是更改：

```
public void Animate()
{
    if (p_animation != null)
    {
        if (p_animation.animating)
        {
            color = p_animation.ModifyColor(color);
            position = p_animation.ModifyPosition(position);
            rotation = p_animation.ModifyRotation(rotation);
            scale = p_animation.ModifyScale(scale);
        }
    }
}
```

仅需这些即可让 Animation 访问 Sprite 属性，我们将充分利用这一点！

## 位置变换

当使用自定义动画类来“动画化”精灵的位置时，我们实际上是在处理自定义行为，因此“动画”一词可能不太合适——但事实如此，我们就这么处理吧。如果你想在自己的变换动画类名称中使用“行为”一词，那可能更合适。由于我们可以对位置做任何事情，一个非常愚蠢但技术上有效的位置变换“动画”可能只是将精灵定位到一个硬编码的位置，并且永远不让它离开。这很荒谬，但可以做到，因为添加到 Sprite 类的位置变换修改器使其成为可能。

编写位置变换类时要记住的重要一点是重写 ModifyPosition() 方法（来自基类 Animation）。任何未被重写的基类方法都会返回传入的参数，因此不会进行任何更改。清单 13.1 显示了一个名为 OrbitalMovement 的可能位置变换类。该类继承自 Animation，并公开许多属性（这些属性通常直接传递给构造函数以简化初始化）。ModifyPosition() 是完成所有工作的地方。使用一些三角函数，传入的位置将被完全忽略，而返回对象的计算轨道位置。换句话说，Sprite 位于何处并不重要；当此方法运行时，它将使用提供的属性基于正弦和余弦计算来计算位置。

## 清单 13.1 OrbitalMovement 类的源代码

```
public class OrbitalMovement : Animation
{
    public int radius;
    public Vector2 center;
    public double angle;
    public float velocity;

    public OrbitalMovement(Vector2 center, int radius, double angle,
        float velocity) : base()
    {
        animating = true;
        this.center = center;
        this.radius = radius;
        this.angle = angle;
        this.velocity = velocity;
    }

    public override Vector2 ModifyPosition(Vector2 original)
    {
        Vector2 modified = original;
        angle += velocity;
        modified.X = center.X + (float)(Math.Cos(angle) * radius);
        modified.Y = center.Y + (float)(Math.Sin(angle) * radius);
        return modified;
    }
}
```

图 13.1 显示了 Transform Animation Demo 程序的输出，该程序位于清单 13.2 中。在这个小型模拟中，有许多小行星围绕黑洞运行。真正棒的是，主程序中根本没有轨道代码——所有代码都封装在 OrbitalMovement 类中！让这成为你自己可以实现类似结果的一个示例。我不清楚你的情况，但我喜欢用相对较少的代码产生有趣的结果。这是一个挑战！考虑如何组合几条简单规则来产生有趣的结果，而不是采用蛮力方法一步步编写解决方案。你可能会对这种代码协同效应的工作方式感到惊讶。以下是程序的代码，以便你了解黑洞和小行星是如何创建和绘制的。

![](img/d41fcfb94f02022f7416ccf67661ae3f_197_0.png)

## 图 13.1 Transform Animation Demo 使用自定义动画类来模拟轨道。

## 清单 13.2 Transform Animation Demo 程序的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Random rand;
    SpriteFont font;
    Texture2D asteroidImg;
    List<Sprite> objects;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        rand = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        objects = new List<Sprite>();

        Sprite blackhole = new Sprite(Content, spriteBatch);
        blackhole.Load("blackhole");
        blackhole.position = new Vector2(400, 240);
        blackhole.scale = 0.5f;
        blackhole.origin = new Vector2(64, 64);
        blackhole.velocityAngular = 1.0f;
        objects.Add(blackhole);

        asteroidImg = Content.Load<Texture2D>("asteroid");
        for (int n = 0; n < 500; n++)
        {
            Sprite ast = new Sprite(Content, spriteBatch);
            ast.image = asteroidImg;
            ast.origin = new Vector2(32, 32);
            ast.scale = 0.25f + (float)(rand.NextDouble() * 0.5);
            ast.velocityAngular = (float)(rand.NextDouble() * 0.1);
            Vector2 pos = new Vector2(300 + rand.Next(400),
                rand.Next(400));
            ast.position = pos;
            double angle = rand.NextDouble() * 6.0;
            int radius = rand.Next(60, 400);
            float velocity = (float)(rand.NextDouble() * 0.01 *
                (400 - radius) / 0.1);
            ast.AddMovement(OrbitalMovement(pos, radius,
                angle, velocity));
            objects.Add(ast);
        }
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        foreach (Sprite spr in objects)
        {
            spr.Move();
            spr.Rotate();
        }
        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        foreach (Sprite spr in objects)
        {
            spr.Animate();
            spr.Draw();
        }

        spriteBatch.DrawString(font, "Transform Animation Demo",
            new Vector2(0, 0), Color.White);
        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

## 旋转和缩放变换

我们不需要自定义 Animation 子类仅仅为了旋转 Sprite 对象，那么所谓的旋转动画的目的是什么？不要将旋转视为设置并用于绘制的绝对旋转值。相反，应考虑随时间变化的旋转。我们可以随时间以小幅度递增的方式转换动画，以产生有趣的结果。例如，精灵可以在 180 度之间来回旋转，看起来像是在摇晃，或者可以像时钟指针一样以一秒为增量进行旋转。这一切都取决于你自己的 Animation 子类中的代码。为了演示，我创建了一个模拟时钟的代码示例。时钟将围绕一个名为 ClockHand 的类构建，该类位于清单 13.3 中。





## 清单 13.3 ClockHand 类的源代码

```
public class ClockHand : Animation
{
    public int direction;
    public ClockHand(int direction) //0 to 59
    {
        animating = true;
        this.direction = direction;
    }
    public override float ModifyRotation(float original)
    {
        float angle = (float)(direction / 60.0f) *
            (float)(2.0f * Math.PI);
        return angle;
    }
}
```

这个类比较简单，因此可以用于小时、分钟和秒。假设你为项目提供了一个“时钟指针”箭头，ClockHand.direction 属性表示时间值。对于小时和秒，该值范围为 0 到 59。对于小时，我们可以通过将小时乘以 5 来使用相同的范围（因为 60 / 12 = 5）。时间值会在程序的 Update() 方法中以固定间隔传递给 ClockHand.direction：

```
hours.direction = DateTime.Now.Hour * 5;
minutes.direction = DateTime.Now.Minute;
seconds.direction = DateTime.Now.Second;
```

图 13.2 显示了旋转/缩放动画演示的输出，但我们可以简称为“时钟演示”。本示例在初始化期间确实会缩放时钟指针精灵，但缩放因子在此示例中未被主动使用。鉴于修改旋转在此示例中如此简单，我相信你也会发现缩放同样简单。源代码位于清单 13.4。

## 清单 13.4 时钟演示程序的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Random rand;
    SpriteFont font;
    List<Sprite> objects;
    ClockHand hours, minutes, seconds;
    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }
    protected override void Initialize()
    {
        base.Initialize();
    }
    protected override void LoadContent()
    {
        rand = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        objects = new List<Sprite>();
        Sprite clock = new Sprite(Content, spriteBatch);
        clock.Load("clock");
        clock.position = new Vector2(400, 240);
        objects.Add(clock);

        hours = new ClockHand(0);
        minutes = new ClockHand(0);
        seconds = new ClockHand(0);
        ..
        Sprite hourHand = new Sprite(Content, spriteBatch);
        hourHand.Load("arrow200");
        hourHand.position = new Vector2(400, 240);
        hourHand.origin = new Vector2(30, 199);
        hourHand.scale = new Vector2(1.5f, 0.7f);
        hourHand.color = new Color(250, 50, 250);
        hourHand.SetAnimation(hours);
        objects.Add(hourHand);

        Sprite minuteHand = new Sprite(Content, spriteBatch);
        minuteHand.Load("arrow200");
        minuteHand.position = new Vector2(400, 240);
        minuteHand.origin = new Vector2(30, 199);
        minuteHand.scale = new Vector2(1.0f, 0.5f);
        minuteHand.color = new Color(250, 100, 150);
        minuteHand.SetAnimation(minutes);
        objects.Add(minuteHand);

        Sprite secondHand = new Sprite(Content, spriteBatch);
        secondHand.Load("arrow200");
        secondHand.position = new Vector2(400, 240);
        secondHand.origin = new Vector2(30, 199);
        secondHand.scale = new Vector2(0.25f, 1.0f);
        secondHand.color = new Color(120, 80, 150);
        secondHand.SetAnimation(seconds);
        objects.Add(secondHand);
    }
    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        foreach (Sprite spr in objects)
        {
            spr.Rotate();
            spr.Move();
        }

        hours.direction = DateTime.Now.Hour * 5;
        minutes.direction = DateTime.Now.Minute;
        seconds.direction = DateTime.Now.Second;

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        foreach (Sprite spr in objects)
        {
            spr.Animate();
            spr.Draw();
        }

        spriteBatch.DrawString(font, "Rotate/Scale Animation Demo",
            new Vector2(0, 0), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

图 13.2 时钟演示实际上展示了如何使用修改旋转的动画类。

![](img/d41fcfb94f02022f7416ccf67661ae3f_202_0.png)

## 代码一致性

自从我们开始使用 Animation 类及其所有子类以来，一件有趣的事情发生了。你是否注意到，我们示例中的大部分源代码从一个项目到另一个项目变化很小？哦，通常会使用不同的变量，但 LoadContent() 似乎是目前编写大部分代码的地方。你最近真的注意到 Update() 或 Draw() 有多大变化了吗？这是一个好兆头！当标准代码开始保持不变时，这意味着我们已将程序的核心逻辑替换为基于状态、基于属性的游戏引擎。当然，这是一个非常、非常简单的游戏引擎，但这就是我们现在所走的道路。最终结果是非常可靠的代码，易于调试、易于修改、易于理解。在你自己的项目中，努力做到这种类型的代码！

## 合并多个动画

我们现在有了相当多的良好动画代码，可以使用前两章学到的技术相当轻松地添加新效果。下一步非常革命性：同时执行多个动画！当前的动画系统将使用单个方法 Sprite.SetAnimation() 将行为应用于游戏精灵。这将被一种更强大的机制所取代，该机制将支持存储在列表中的许多动画。

虽然从技术上讲可以从列表中删除动画，但我们不必担心这种很少使用的功能。我们的精灵动画系统目前仅支持一个动画，但可以随时使用刚才提到的 SetAnimation() 方法将其替换。添加多动画支持后也将如此，因为列表容器将具有公共作用域。

> 记住 80/20 法则！将大部分精力放在编写 80% 时间都会使用的代码上，而不是很少使用的功能（除非你有时间可以消磨）。

## 精灵类修改

## 亲自试一试

## 添加多动画支持

我们需要对 Sprite 类进行一些更改以支持多个动画。

- 1. 删除旧的 Animation 变量 p_animation，并用 List 替换它：

```
//private Animation p_animation;
public List<Animation> animations;
```

- 2. 彻底删除不再使用的 SetAnimation() 方法：

```
//public void SetAnimation(Animation animation)
//{
// p_animation = animation;
//}
```

- 3. 对 Animate() 方法进行以下更改。这是目前类所需的最重大更改，添加了对多个动画的支持。现在，当动画完成（通过将 animating 属性设置为 false）时，它实际上会被删除！

```
public void Animate()
{
    if (Animations.Count == 0) return;
    foreach (Animation anim in animations)
    {
        if (anim.animating)
        {
            color = anim.ModifyColor(color);
            position = anim.ModifyPosition(position);
            rotation = anim.ModifyRotation(rotation);
            scaleV = anim.ModifyScale(scaleV);
        }
        else
        {
            animations.Remove(anim);
            return;
        }
    }
}
```

## 新动画

为了支持即将推出的示例，这里有几个新动画可供检查。它们分别称为 Spin 和 Throb，分别影响旋转和缩放。首先是 Spin 类，它执行 360 度旋转然后停止。请注意，此类仅重写 ModifyRotation()，而不重写其他任何修改方法。源代码位于清单 13.5。

## 清单 13.5 Spin 类的源代码

```
public class Spin : Animation
{
    private float angleDist, velocity;
    public Spin(float velocity)
    : base()
    {
        animating = true;
```



this.velocity = velocity;
angleDist = 0.0f;
}

public override float ModifyRotation(float original)
{
    if (animating)
    {
        float fullCircle = (float)(2.0 * Math.PI);
        angleDist += velocity;
        if (angleDist > fullCircle)
        {
            animating = false;
        }

        original += velocity;
    }

    return original;
}

接下来是 Throb 类，它通过在开始和结束缩放值之间循环来对精灵进行缩放“搏动”。该类仅实现 ModifyScale()，因为它不需要触及任何其他属性。源代码在清单 13.6 中。

## 清单 13.6 Throb 类的源代码

```csharp
public class Throb : Animation
{
    public float startScale, endScale, speed;
    private bool p_started;

    public Throb(float startScale, float endScale, float speed)
    : base()
    {
        p_started = false;
        animating = true;
        this.startScale = startScale;
        this.endScale = endScale;
        this.speed = speed;
    }

    public override Vector2 ModifyScale(Vector2 original)
    {
        if (!animating) return original;
        Vector2 modified = original;
        if (!p_started)
        {
            modified.X = startScale;
            modified.Y = startScale;
            p_started = true;
        }

        modified.X += speed;
        modified.Y += speed;
        if (modified.X >= endScale)
            speed *= -1;
        else if (modified.X <= startScale)
            animating = false;

        return modified;
    }
}
```

## 多动画演示

有了所有这些增强功能，我们现在可以为每个精灵执行多个动画。请记住，动画的行为完全取决于你，所以如果你不喜欢动画完成后自动被移除的方式，那就修改它！图 13.3 显示了示例程序。Throb 动画会在所有动画都完成时自动续期。另外，你可以点击屏幕来添加 Spin 动画。这个演示的有趣之处在于，你可以反复点击屏幕来让精灵进行超快旋转！也就是说，你可以一直这样做，直到每个 Spin 都完成其 360 度旋转并被移除。清单 13.7 包含源代码。

图 13.3 同时使用 Spin 和 Throb 动画测试多个动画。

![](img/d41fcfb94f02022f7416ccf67661ae3f_206_0.png)

### 清单 13.7 多动画演示程序的源代码

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    TouchLocation oldTouch;
    Random random;
    SpriteFont font;
    Sprite ship;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        rand = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        ship = new Sprite(Content, spriteBatch);
        ship.Load("ship");
        ship.position = new Vector2(400, 240);
        ship.rotation = (float)rand.NextDouble();

        ship.animations.Add(new Spin(0.1f));
        ship.animations.Add(new Throb(0.5f, 3.0f, 0.2f));
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed
            this.Exit();

        //get state of touch input
        TouchCollection touchInput = TouchPanel.GetState();
        if (touchInput.Count > 0)
        {
            TouchLocation touch = touchInput[0];
            if (touch.State == TouchLocationState.Pressed &
                oldTouch.State == TouchLocationState.Released)
            {
                oldTouch = touch;
                ship.animations.Add(new Spin(0.1f));
            }
            oldTouch = touch;
        }

        ship.Rotate();
        ship.Move();

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        ship.Animate();

        //reset throb
        if (ship.animations.Count == 0)
            ship.animations.Add(new Throb(0.5f, 3.0f, 0.2f));

        ship.Draw();

        int anims = ship.animations.Count;
        spriteBatch.DrawString(font, "Tap screen to add animation...",
            new Vector2(0,0), Color.White);
        spriteBatch.DrawString(font, "Animations: " + anims.ToString(),
            new Vector2(200,0), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

## 总结

这一小时太棒了！我们现在已经建立了一个极其通用的精灵动画系统，甚至还没有涉及帧动画，而帧动画通常是所有动画的唯一重点。仅使用简单的美术资源而不使用帧动画，我们就能做这么多事情；想象一下使用帧动画能做什么！太好了，这就是下一小时的主题。

## 问答

> Q. 使用自定义动画可以更改哪三种主要变换？还应包含哪些其他属性？
> 
> A. 位置、旋转和缩放。这一点有待讨论。

> Q. 是否可以创建一个“动画链”，其中一个完成的动画触发另一个动画的开始？请解释这可能如何工作。
> 
> A. 可以。答案不一。

## 工作坊

### 测验

- 1. Sprite 类使用什么来实现多个动画？
- 2. Animation 中哪个更新方法会更改精灵的位置？
- 3. 哪个 Animation 方法会更改动画帧？

### 答案

- 1. 一个 List 变量
- 2. ModifyPosition()
- 3. 无；这尚未完成！

## 练习

本小时的示例有如此多的可能性，以至于很难决定从哪里开始！不言而喻，你应该创建自己的新动画类，并尝试与其他动画同时组合使用。看看你能想出什么有趣的组合！同时组合 Spin 和 ReverseSpin 怎么样？

本页故意留空

## 第 14 小时

### 精灵帧动画

### 本小时你将学到：

- 绘制动画帧
- 准备动画
- 计算帧位置
- 随时间变化的动画

我们终于来到了精灵 _帧动画_ 这一小时，尽管我们谈论了这么久。这是一个重要主题，与过去两个小时开发的颜色或变换动画完全无关，但我们还是要让它们协同工作！再重申一遍，精灵是游戏实体的 2D 表示，通常必须以某种方式与玩家交互。汽车或房屋可能以 2D 渲染，并通过单纯挡路、通过碰撞物理阻止玩家的方式与玩家交互，我们在小时 10“当对象碰撞时”中学习过这一点。

精灵动画之所以成为可能，是因为 `SpriteBatch.Draw()`，我们已经广泛使用它了。绘制精灵不是问题——我们已经可以做到。然而，到目前为止，我们的精灵一直基于作为纹理加载的单个图像并整体绘制。这称为 _光栅化_，将图像缓冲区中的颜色数据转换为屏幕上的像素颜色。我们需要为现有的 `Sprite` 类添加动画支持，并使动画能与过去两个小时介绍的现有颜色和变换“动画”协同工作。最终结果将是具有相同颜色和变换效果的帧动画！

### 绘制动画帧

让我们深入探讨精灵动画的细节。大多数初学者通过从单独的位图文件加载每个帧并将帧存储在数组或列表中来创建动画序列。这种方法的明显缺点是，即使是行走角色或其他游戏对象的基本动画也需要许多文件，这通常涉及 50 到 100 个或更多帧。虽然可以这样做，但这是一种缓慢且容易出错的处理动画的方式。相反，最好使用动画表。

### 准备动画

精灵动画表是一张包含许多按行和列排列的帧的单个位图，如图 14.1 所示。在这个精灵表（动画小行星）中，横向有八列，总共有 64 帧。这里的动画是从 3D 模型渲染而来，这就是为什么它在屏幕上动画时看起来如此出色！可能会出现的一个问题是，你在哪里获得动画？大多数游戏美术是由专业艺术家专门为某一款游戏创建的，然后就不再使用了（通常是因为游戏工作室拥有资产）。然而，网上有几个很好的免费美术来源，例如 Reiner's Tilesets (http://www.reinerstilesets.de)。

图 14.1 小行星的动画帧精灵表。

![](img/d41fcfb94f02022f7416ccf67661ae3f_212_0.png)





SpriteBatch不关心您的精灵源图像是使用颜色键还是Alpha通道来实现透明度；它只是渲染图像。如果您有一个带有Alpha通道的图像，例如TGA或PNG，那么它将使用任何现有的Alpha进行渲染，并与背景进行半透明混合。这是在XNA中渲染带透明度的精灵所使用的技术。从较低层面来看精灵功能，您可以告诉精灵渲染器（SpriteBatch）在绘制图像时要使用什么颜色，这正是前两个小时关于执行颜色和变换动画的重点。

如果要使用透明度，位图文件应具有Alpha通道（这几乎总是如此）。大多数艺术家更喜欢自行定义半透明像素以获得最佳效果，而不是将其交给程序员碰运气。使用Alpha而非颜色键透明度的主要原因是质量更好。Alpha通道可以定义具有不同半透明程度的像素。相比之下，颜色键是一种全有或全无、开/关设置，具有实心边缘。因为这样的图像将具有离散像素。您可以在运行时执行Alpha混合以产生特殊效果（例如粒子发射器），但为了获得最高质量，最好提前准备好图形。请参见图14.2。

![](img/d41fcfb94f02022f7416ccf67661ae3f_213_0.png)

图14.2 显示Alpha通道的爆炸精灵动画表。

与其在颜色键精灵周围使用黑色边框（突出显示精灵的老派方式），艺术家通常会使用Alpha级别在精灵边缘周围混合边框以实现部分半透明。要做到这一点，您必须使用支持32位RGBA图像的文件格式。TGA和PNG文件都支持Alpha通道，XNA也支持它们。PNG格式是一个不错的选择，您大多数时候可以考虑使用它，因为它在所有图形编辑工具中都有广泛的支持。

## 计算帧位置

假设我们有一个像图14.2所示的小行星动画那样的动画表，我们可以开始探索绘制单个帧的方法。这将需要对Sprite类进行一些更改，该类目前仅使用加载图像的尺寸。这必须更改以反映单个帧的尺寸，而不是整个图像。要计算表中帧的位置，我们需要知道单个帧的宽度和高度。然后，从左上角开始，我们可以计算如何向右和向下移动正确数量的帧。图14.3显示了一个典型的表，其中列和行已标记以便于参考。

图14.3
此动画表有八列和八行，总共64个帧。

![](img/d41fcfb94f02022f7416ccf67661ae3f_214_0.png)

这两个中更重要的是行计算，所以我们先做那个。要进行此计算，您需要知道从左到右有多少个帧。这些是列。（参见图14.4）以下是计算精灵表上帧号的行或Y位置的公式：

```
Y = ( Frame_Number / Columns ) * Frame_Height
```

要计算精灵表上帧号的列或X位置，会进行类似的计算，但结果却截然不同：

```
X = ( Frame_Number % Columns ) * Frame_Width
```

![](img/d41fcfb94f02022f7416ccf67661ae3f_215_0.png)

图14.4 计算动画表中帧的位置。

请注意，数学运算符不是除法。百分号（%）是C#中的模运算符。模运算类似于除法，但它返回的不是商（或答案），而是余数！为什么我们要关心余数？因为它代表帧的X位置！答案是：因为X是除法后的额外或剩余量。回想一下，计算Y的公式给了我们一个明确的整数商。我们想使用相同的变量，但使用模运算而不是除法会给我们行中的部分列，这代表X值。

## 绘制单个帧

掌握这些公式后，我们可以编写代码将精灵表中的一个帧绘制到屏幕上。首先，我们将创建一个Rectangle来表示源帧：

```
Rectangle source = new Rectangle();
source.X = (frame % columns) * width;
source.Y = (frame / columns) * height;
source.Width = width;
source.Height = height;
```

接下来，在调用SpriteBatch.Draw()时我们将使用该Rectangle，使用允许使用源矩形的方法重载之一。我们可以保留现有的旋转、原点和缩放参数，同时仍然只绘制单个帧。

```
spriteBatch.Draw( Image,
                  position,
                  //source Texture2D
                  //destination position
                  source,
                  Color.White,
                  rotation,
                  origin,
                  scale,
                  SpriteEffects.None,
                  0.0f );
//source Rectangle
//target color
//rotation value
//pivot for rotation
//scale factor
//flip or mirror effects
//z-index order
```

## 创建帧动画演示

真正获得动画经验的唯一方法是通过编写代码进行练习。导致动画精灵不显示的一个相当常见的错误是忘记帧大小属性。在加载位图文件或将图像属性设置为外部Texture2D对象后，必须设置此属性。Sprite.size属性是一个Vector2，必须将其设置为单个帧的宽度和高度。加载位图后忘记这样做会导致动画无法正确显示。

## Sprite类更改

为了支持帧动画，必须对Sprite类进行一些相当重大的更改。现在，大多数更改的原因涉及精灵表图像。以前，整个图像都用于绘制、计算缩放等等。现在，必须更改该代码以考虑仅一个帧的大小，而不是整个图像。

## 亲自试一试

## 修改Sprite类

- 1. 首先，Sprite类中有一些新变量。这些变量可以与其他变量一起添加到类的顶部：
  ```
  private double startTime;
  public Vector2 size;
  public int columns, frame, totalFrames;
  ```

- 2. 在Sprite构造函数中，新变量在所有其他变量之后初始化。columns和totalFrames变量对于在不使用动画时绘制简单精灵至关重要。换句话说，它们是为了保持与之前使用Sprite类的代码的兼容性而需要的。通过将columns设置为1，我们告诉Draw()方法将图像视为只有一列。同样，将totalFrames设置为1可确保即使不使用动画，也只绘制那一帧。Draw()方法中将使用一个标志，以确保不会发生空引用错误，但这些初始化值也应该能解决这个问题。

  ```
  size.X = size.Y = 0;
  columns = 1;
  frame = 0;
  totalFrames = 1;
  startTime = 0;
  ```

  > “空引用错误”是指当某些代码尝试使用一个为null的变量时发生的错误，也就是说，它什么都不是。在代码中尝试使用“什么都不是”会导致错误，因为编译器不知道该如何处理它。

- 3. 接下来是两个辅助属性，通过公开position的X和Y属性，使使用Sprite变得更加容易。这是一种便利而非必需的更改，但从长远来看非常有帮助。

  ```
  public float X
  {
      get
      {
          return position.X;
      }
      set
      {
          position.X = value;
      }
  }
  ```

  ```
  public float Y
  {
      get
      {
          return position.Y;
      }
      set
      {
          position.Y = value;
      }
  }
  ```

- 4. 接下来，我们需要再次查看Load()方法以供参考，只是为了注意此时正在初始化什么。请特别注意origin和size，因为它们涉及单个帧能否正确绘制。请注意，origin是使用图像的完整大小初始化的。使用精灵表时，必须在加载图像后重置origin，绘制才能正确工作！





```csharp
public bool Load(string assetName)
{
    try
    {
        image = p_content.Load<Texture2D>(assetName);
        origin = new Vector2(image.Width / 2, image.Height / 2);
    }
    catch (Exception) { return false; }

    size.X = image.Width;
    size.Y = image.Height;

    return true;
}
```

- 5. 接下来，对 Sprite.Draw() 方法进行所需的更改。Draw() 经历了相当大的变化，转变为一个功能齐全的动画渲染例程，支持单张图像或精灵表动画。这是帧动画的主力军——所有的“精彩内容”都在这里发生。

```csharp
public void Draw()
{
    if (!visible) return;

    if (totalFrames > 1)
    {
        Rectangle source = new Rectangle();
        source.X = (frame % columns) * (int)size.X;
        source.Y = (frame / columns) * (int)size.Y;
        source.Width = (int)size.X;
        source.Height = (int)size.Y;
        p_spriteBatch.Draw(image, position, source, color,
            rotation, origin, scale, SpriteEffects.None, 0.0f);
    }
    else
        p_spriteBatch.Draw(image, position, null, color, rotation,
            origin, scaleV, SpriteEffects.None, 0.0f);
}
```

- 6. 接下来，对 Rotate() 方法进行小幅改进以提高速度。如果没有发生旋转，则跳过计算。

```csharp
public void Rotate()
{
    if (velocityAngular != 0.0f)
    {
        rotation += velocityAngular;
        if (rotation > Math.PI * 2)
            rotation = (float)Math.PI * 2;
        else if (rotation < 0.0f)
            rotation = (float)Math.PI * 2 - rotation;
    }
}
```

- 7. 接下来，我们必须对 Boundary() 方法进行小幅修改，以考虑单个帧的大小，而不是使用整个图像。旧行已被注释掉；请注意 halfW 和 halfH 的新计算。

```csharp
public Rectangle Boundary()
{
// int halfW = (int)((float)(image.Width / 2) * scaleV.X);
// int halfH = (int)((float)(image.Height / 2) * scaleV.Y);
int halfW = (int)(((float)size.X / 2) * scaleV.X);
int halfH = (int)(((float)size.Y / 2) * scaleV.Y);
return new Rectangle(
(int)position.X - halfW,
(int)position.Y - halfH,
halfW * 2,
halfH * 2);
}
```

- 8. 接下来，我们将添加两个新的 Animate() 重载以支持帧动画。如果你愿意，可以将这些称为 FrameAnimate()，以免混淆，因为它们与之前的 Animate() 版本共享相同的名称，后者用于颜色和变换动画。那些动画与帧动画的区别在于，后者需要参数，无论是经过时间，还是实际的帧范围、时间和动画速度。首先，让我们回顾一下现有的方法（无需更改）：

```csharp
public void Animate()
{
    if (animations.Count == 0) return;
    foreach (Animation anim in animations)
    {
        if (anim.animating)
        {
            color = anim.ModifyColor(color);
            position = anim.ModifyPosition(position);
            rotation = anim.ModifyRotation(rotation);
            scaleV = anim.ModifyScale(scaleV);
        }
        else
        {
            animations.Remove(anim);
            return;
        }
    }
}
```

好了，现在这里是你可以添加到源代码中的帧动画新方法。elapsedTime 参数帮助动画代码以正确的速度运行。请注意，简单版本为了方便会使用默认值调用更复杂的版本。如果你只想绘制动画集的一个子集，这个第二版的 Animate() 可以做到这一点。

```csharp
public void Animate(double elapsedTime)
{
    Animate(0, totalFrames-1, elapsedTime, 30);
}

public void Animate(int startframe, int endframe, double elapsedTime,
    double speed)
{
    if (totalFrames <= 1) return;

    startTime += elapsedTime;
    if (startTime > speed)
    {
        startTime = 0;
        if (++frame > endframe) frame = startframe;
    }
}
```

Sprite 类的更改到此结束，现在我们可以进入示例。

## 示例程序

本节的示例绘制了一堆动画小行星精灵，它们在屏幕上移动（通常是横向模式）。但这并非简单的演示——其中包含基本的游戏玩法。添加了一艘小型飞船。在飞船上方点击可使其向上移动，在飞船下方点击可使其向下移动，并躲避小行星！（参见图 14.5。）

## LISTING 14.1 帧动画演示程序源代码

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Texture2D asteroid, oldTouch;
    Random rand;
    SpriteFont font;
    List<Sprite> objects;
    Sprite fighter;
    int score = 0;
    int hits = 0;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        rand = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        //create object list
        objects = new List<Sprite>();

        //create fighter sprite
        fighter = new Sprite(Content, spriteBatch);
        fighter.Load("fighter");
        fighter.position = new Vector2(40, 240);
        fighter.rotation = MathHelper.ToRadians(90);

        //create asteroid sprites
        for (int n = 0; n < 20; n++)
        {
            Sprite ast = new Sprite(Content, spriteBatch);
            ast.Load("asteroid");
            ast.size = new Vector2(60, 60);
            ast.position = new Vector2(30, 30);
            float x = 800 + (float)rand.Next(800);
            float y = (float)rand.Next(480);
            ast.position = new Vector2(x, y);
            ast.columns = 8;
            ast.totalFrames = 64;
            ast.frameRate = 64;
            x = (float)(rand.NextDouble() * rand.Next(1, 10));
            y = 0;
            ast.velocityLinear = new Vector2(-x, y);
            objects.Add(ast);
        }
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
            this.Exit();

        //get state of touch input
        TouchCollection touchInput = TouchPanel.GetState();
        if (touchInput.Count > 0)
        {
            TouchLocation touch = touchInput[0];
            if (touch.State == TouchLocationState.Pressed)
            {
                if (touch.Position.Y < fighter.Y)
                {
                    fighter.velocityLinear.Y = -1.0f;
                }
                else if (touch.Position.Y >= fighter.Y)
                {
                    fighter.velocityLinear.Y = 1.0f;
                }
            }
            oldTouch = touch;
        }

        //gradually reduce velocity
        if (fighter.velocityLinear.Y < 0)
            fighter.velocityLinear.Y += 0.05f;
        else if (fighter.velocityLinear.Y > 0)
            fighter.velocityLinear.Y -= 0.05f;

        //keep fighter in screen bounds
        if (fighter.Y < -32)
        {
            fighter.Y = -32;
            fighter.velocityLinear.Y = 0;
        }
        else if (fighter.Y > 480-32)
        {
            fighter.Y = 480-32;
            fighter.velocityLinear.Y = 0;
        }

        fighter.Move();

        //update all objects
        foreach (Sprite spr in objects)
        {
            spr.Rotate();
            spr.Move();

            //wrap asteroids around screen
            if (spr.X < -60)
            {
                spr.X = 800;
                score++;
            }

            //look for collision with fighter
            if (fighter.Boundary().Intersects(spr.Boundary()))
            {
                hits++;
                spr.X = 800;
            }
        }

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        foreach (Sprite spr in objects)
        {
            spr.Animate(gameTime.ElapsedGameTime.Milliseconds);
            spr.Draw();
        }

        fighter.Draw();

        spriteBatch.DrawString(font, "Score: " + score.ToString() +
            ", Hits: " + hits.ToString(), Vector2.Zero, Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

![](img/d41fcfb94f02022f7416ccf67661ae3f_223_0.png)

图 14.5 帧动画演示是一个躲避小行星的小游戏。

## 摘要

本节向我们的 WP7 编程工具箱添加了一个非常重要的新工具：能够进行帧动画！这是人们通常在听到“动画”一词时所想到的传统“真”动画，但之前两节编写的代码在一定程度上使这一概念有些混淆。我们可以使用这个出色的新 Sprite 类来制作一个非常复杂的游戏。但还有更多技术可以开发，以进一步扩展这些功能！





## 问答

**Q.** 如果精灵没有出现在它应该出现的位置，即使将其硬编码到特定的 X,Y 位置，问题最可能的原因是什么？

**A.** 首先，检查图像是否为 null，然后验证原点是否已设置。

**Q.** 当我的精灵在动画时，它似乎会向上（或向左）折叠，看起来有点像翻书动画而不是动画。哪里出了问题？

**A.** 这是一个非常常见的问题。解决方案是检查精灵表图像中帧的宽度和高度，因为你的代码可能相差一个像素。

## 工作坊

### 测验

- 1. 我们给包含行和列动画帧的图像起了什么名字？

- 2. 计算源动画帧时涉及的两个最重要的属性是什么？

- 3. 绘制带旋转的精灵时，角度应该是弧度还是角度？

### 答案

- 1. 一个“精灵表”

- 2. 列和当前帧

- 3. 弧度

### 练习

本小时的动画示例支持基础用户输入，以便飞船可以上下移动来躲避小行星。这本身几乎就是一个完整的游戏。看看你能用这个初始游戏玩法做什么，并把它做成一个完整的游戏！如果飞船被击中时会爆炸，而不是仅仅增加“击中”计数，那会很酷。小行星在击中飞船时也只是环绕过去。相反，小行星从另一侧重新出现时应该被随机化，以便在玩家看来，它们是更大小行星场中的完全新的障碍物。如果你觉得非常有创意，我们可以借用千年隼并添加一些 TIE 战斗机和 TIE 轰炸机，但这需要从卢卡斯影业获得昂贵的许可。官方来说，是这样。

本页故意留空

## 第 15 小时

## 帧动画变换

### 本小时你将学到：

- 带颜色修改的帧绘制
- 原点优化
- 再探 CycleColorBounce
- 带变换修改的帧绘制
- 自定义帧动画
- 动画更新
- 动画修改演示

现在我们将暂停所有紧张的基础代码构建，使用 Sprite 类并做出必要的修改，可以说，将其投入生产。该类现在支持颜色动画、变换动画（即随时间变化的移动、旋转和缩放）以及帧动画。但我们尚未测试三者的组合。当我们对仅一帧动画执行变换时，会出现什么问题吗？我们将在本小时中探讨这一点及更多内容。为了区分两种“动画”，我将使用“修改”或“mods”一词来指代应用于精灵的颜色和变换更改，并从现在起保留“动画”一词仅用于帧动画。“变换”也指对精灵所做的定义其在游戏中行为的基本更改，这在本小时中也有涉及。

## 带颜色修改的帧绘制

我们将首先使用颜色修改（在“第 12 小时：精灵颜色动画”中开发）测试帧动画系统，然后深入变换修改，并创建一个新的帧动画修改系统。

## 原点优化

精灵用于旋转的枢轴点，称为原点，是潜在的严重困难和挠头的来源。当重复发生的事件或计算可以自动化时，就应该自动化。只要精灵帧大小发生更改，原点也应随之修改。这需要一个方法或属性。目前，size 和 origin 在 Sprite 中都定义为公共 Vector2 变量：

```
public Vector2 size;
public Vector2 origin;
```

我们想做一个更改，以免破坏依赖 Sprite 类的任何先前代码，尽管如果有必要，那些先前的示例可以只使用该类的早期版本。也许做到这一点的最简单方法是使用属性，将 size 设为私有。这将需要对 Sprite 类进行多处更改，因为 size 被频繁使用。

## 亲自试一试

## Sprite 类修改以支持，嗯，修改

我们将对前一章的 Sprite 类进行更改，以支持带帧动画支持的精灵的颜色和变换动画。

- 1. 首先，我们将对 Sprite 进行变量更改：
  //public Vector2 size;
  private Vector2 p_size;

- 2. 接下来，我们将处理构造函数中的初始化：
  //size.X = size.Y = 0;
  size = Vector2.Zero;

- 3. 现在我们将处理新属性，对枢轴/原点的更改将自动完成：
  public Vector2 size
  {
      get { return p_size; }
      set
      {
          p_size = value;
          origin = new Vector2(p_size.X / 2, p_size.Y / 2);
      }
  }

- 4. 类中使用 size 的其他位置之一是在 Load() 中，必须按如下修改。请注意，由于现在使用了属性，新的代码行也会导致 origin 发生更改。我们现在已经开始在 Sprite 类内部看到这个属性的好处，在外部同样有帮助。现在，我们仍然可以在需要时手动更改 origin（例如，回想一下第 13 小时的时钟，它需要手动设置时钟指针的 origin 才能正确旋转）。只需记住，更改 size 会自动更改枢轴点 (origin)。

```
public bool Load(string assetName)
{
    try
    {
        image = p_content.Load<Texture2D>(assetName);
        origin = new Vector2(image.Width / 2, image.Height / 2);
    }
    catch (Exception) { return false; }

    //size.X = image.Width;
    //size.Y = image.Height;
    size = new Vector2(image.Width, image.Height);

    return true;
}
```

## 再探 CycleColorBounce

CycleColor 类是在第 12 小时引入的，作为一种将任何颜色朝所需方向淡化的方法，可以变为纯红、全白、淡入黑色，或中间的任何组合。随后开发了一个名为 CycleColorBounce 的子类，它可以执行相同的颜色变换，但在达到限制时不会自动停止动画。相反，它将继续循环。我们还考虑过一个名为 SolidColorDual 的类，它不进行实际的颜色更改，但在某些情况下很有帮助，只需要纯色而无需手动更改基础 Sprite.color 属性。换句话说，无需在类中创建额外的“旧颜色”样式属性，SolidColor 就允许精灵暂时更改颜色然后返回。

尽管原则上颜色修改相对简单，但讽刺的是，我们的颜色修改类反而是最复杂的。这里再次在清单 15.1 中列出了 Animation 子类以供参考，因为我们在示例中使用它们。有关完整说明，请参阅第 12 小时。只需记住，传递给构造函数的颜色参数是变化值，而不是颜色分量。

## 清单 15.1 CycleColor 类回顾（仅供参考，非新代码）

```
public class CycleColor : Animation
{
    public int red, green, blue, alpha;

    public CycleColor(int red, int green, int blue, int alpha)
    : base()
    {
        this.red = red;
        this.green = green;
        this.blue = blue;
        this.alpha = alpha;
        animating = true;
    }

    public override Color ModifyColor(Color original)
    {
        Color modified = original;

        if (animating)
        {
            int R = original.R + red;
            int G = original.G + green;
            int B = original.B + blue;
            int A = original.A + alpha;

            if (R < 0 || R > 255 || G < 0 || G > 255 ||
                B < 0 || B > 255 || A < 0 || A > 255)
            {
                animating = false;
            }

            modified = new Color(R, G, B, A);
        }

        return modified;
    }
}
```

```
public class CycleColorBounce : CycleColor
{
    public int rmin, rmax, gmin, gmax, bmin, bmax, amin, amax;

    public CycleColorBounce(int red, int green, int blue, int alpha)
    : base(red, green, blue, alpha)
    {
        rmin = gmin = bmin = amin = 0;
        rmax = gmax = bmax = amax = 255;
    }

    public override Color ModifyColor(Color original)
    {
        Color modified = original;

        if (animating)
        {
            int R = original.R + red;
            int G = original.G + green;
            int B = original.B + blue;
            int A = original.A + alpha;
```


```
if (R < rmin)
{
    R = rmin;
    red *= -1;
}
else if (R > rmax)
{
    R = rmax;
    red *= -1;
}

if (G < gmin)
{
    G = gmin;
    green *= -1;
}
else if (G > gmax)
{
    G = gmax;
    green *= -1;
}

if (B < bmin)
{
    B = bmin;
    blue *= -1;
}
else if (B > bmax)
{
    B = bmax;
    blue *= -1;
}

if (A < amin)
{
    A = amin;
    alpha *= -1;
}
else if (A > amax)
{
    A = amax;
    alpha *= -1;
}

modified = new Color(R, G, B, A);
return modified;
}
}
```

清单 15.2 展示了一些源代码，演示了我们将在即将到来的示例中如何测试颜色修改；我们将把示例的详细内容推迟到下一节，该节包含一个综合示例。

## 清单 15.2 演示最新精灵更改的示例源代码

```
//create skeleton sprite
skelly = new SpriteContent( spriteBatch );
skelly.Load( "skeleton_attack" );
skelly.Position = new Vector2( 425, 240 );
skelly.Origin = new Vector2( 96, 96 );
skelly.Scale = 2.0f;
skelly.Columns = 10;
skelly.TotalFrames = 80;
skelly.Animations.Add( new CycleColorBounce( 1, 2, 0 ) );
objects.Add( skelly );
```

我们还没有尝试过如此复杂的操作。问题是，它能否正常工作——颜色和帧动画是否能“开箱即用”地正确运行，还是需要进行更改？

颜色修改示例中使用的特定精灵表如图 15.1 所示。如您所见，这是一把剑的动画骷髅（由 Reiner Prokein 通过其网站 http://www.reinertilesets.de 提供）。我们将在即将到来的示例中看到这个很棒的骷髅精灵。

图 15.1 用作颜色修改示例的动画骷髅战士。

![](img/d41fcfb94f02022f7416ccf67661ae3f_232_0.png)

## 带有变换修改的帧绘制

现在我们将使用变换修改（在第 13 小时“精灵变换动画”中开发）来测试帧动画系统。与变换修改相比，颜色修改相对简单，变换修改涉及随时间逐渐影响移动、旋转或缩放，这与帧动画随时间改变图像的方式非常相似。但是，在处理变换时，图像的大小和位置对于这些修改正确运行*至关重要*。如果从尺寸为 1024×1024 的位图文件加载图像，然后基于此图像大小对精灵应用变换，那么精灵很可能甚至不会出现在 WP7 屏幕上，因为同时也在进行帧动画，且图像极有可能被抛出屏幕范围之外。因此，精灵属性的初始设置对于使变换帧动画正确运行至关重要。

图 15.2 显示了示例中也出现的动画剑士的精灵表（同样由 Reiner Prokein 提供，http://www.reinertilesets.de）。

![](img/d41fcfb94f02022f7416ccf67661ae3f_233_0.png)

**图 15.2** 用于演示两个组合动画的动画剑士。

## 自定义帧动画

迄今为止，我们一直使用 `Sprite.Animate()` 方法的简单版本，仅传递时间值以使动画以一致的帧率运行。但是，有一个从第一个版本调用的 `Sprite.Animate()` 的第二个版本，它使我们能够微调或手动干预动画的运行方式。以下是这两个方法，供参考（在前一小时中介绍过）：

```
public void Animate(double elapsedTime)
{
    Animate(0, totalFrames-1, elapsedTime, 30);
}
```

```
public void Animate(int startFrame, int endFrame,
    double elapsedTime, double speed)
{
    if (totalFrames <= 1) return;

    startTime += elapsedTime;
    if (startTime > speed)
    {
        startTime = 0;
        if (++frame > endFrame) frame = startFrame;
    }
}
```

第二个方法允许我们传递要动画的特定帧范围的起始帧和结束帧。默认情况下，第一个 Animate() 方法只绘制所有帧（0 到 totalFrames-1）。这是一个简单的循环动画：当到达最后一帧时，动画系统会循环回到第一帧。但是，还可以执行更高级的帧动画形式，例如帧反弹而不是循环：当到达最后一帧时，动画方向会反转，向下朝向第一帧，然后再次向正方向反转。如果美术作品只有创建完整循环所需总帧数的一半，而必须使用反弹技术，那么这实际上非常有用。

现在我们面临两难：游戏循环中没有空间进行自定义的手动方法调用！以下是 Update() 中更新精灵列表的代码：

```
//update all objects
foreach (Sprite spr in objects)
{
    spr.Rotate();
    spr.Move();
}
```

以下是 Draw() 中为所有精灵执行动画和绘制的代码：

```
foreach (Sprite spr in objects)
{
    spr.Animate(); //mods
    spr.Animate(gameTime.ElapsedGameTime.Milliseconds); //frames
    spr.Draw();
}
```

诚然，我们可以跳入这些 foreach 循环，对列表中的特定精灵进行手动更改。或者，我们可以将精灵从列表中移除并单独处理。这行之有效，该方法本身也没什么问题。但这在某种程度上违背了拥有自动化游戏循环的好处，在该循环中，精灵会根据属性自动更新和绘制。这描述了一个数据驱动的游戏循环，在构建复杂游戏时，其多功能性和强大性无可匹敌。换句话说，我们希望这能正确运行；我们真的不想绕过它。如果需要新功能，最好将其集成到循环中，而不是做例外处理。

我们需要的是 Animation 类中的一个新修改方法。您明白我们要往哪个方向发展吗？

## 更新 Animation 类

Sprite 类将保留前一小时中的两个新 Animate() 方法，当该形式的帧动画足够时可以使用。但我们现在将添加一个更通用的帧动画系统，该系统使用 Animation 类，将颜色和变换动画的功能与帧动画完全合并。这需要对 Animation 类进行一些更改，但不需要对 Sprite 类进行更改，因为它已经支持多个动画。

按所示向 Animation 类添加名为 ModifyFrame() 的以下新方法：

```
public class Animation
{
    ... some portions skipped
    public virtual int ModifyFrame(int current)
    {
        return current;
    }
}
```

## Sprite 类的新修改

为了使新的帧动画与 Sprite 配合使用，必须修改一些内容。

- 1. 必须向类中添加一个新变量 frameDir：
  `public int columns, frame, totalFrames, frameDir;`

- 2. 它在构造函数中初始化：

```
columns = 1;
frame = 0;
totalFrames = 1;
frameDir = 1;
```

- 3. Animate() 方法可以像这样更新（注意粗体行）。请记住，对 ModifyFrame() 的此调用是默认或基础方法调用，当前帧作为唯一参数传递。任何从 Animate 继承并重写 ModifyFrame() 的类都会将动画范围设置为特定值。

```
public void Animate()
{
    if (animations.Count == 0) return;

    foreach (Animation anim in animations)
    {
        if (anim.animating)
        {
            color = anim.ModifyColor(color);
            position = anim.ModifyPosition(position);
            rotation = anim.ModifyRotation(rotation);
            scaleV = anim.ModifyScale(scaleV);
            frame = anim.ModifyFrame(frame);
        }
        else
        {
            animations.Remove(anim);
            return;
        }
    }
}
```

## 新动画子类示例

说来也奇怪，就这些！这就是我们为 Animation 类添加帧动画支持所需做的全部工作。现在我们可以创建从 Animation 继承的自定义子类，以创建我们需要的任何特殊帧动画。清单 15.3 提供了两个涉及帧修改的示例动画，您可以将其作为参考进行研究。

## 清单 15.3 新动画

```
public class FrameLoop : Animation
{
    public FrameLoop(int start, int end, int current, int direction)
    : base()
    {
```




animating = true;

}

public override int ModifyFrame(int start, int end, int current,
int direction)
{
    current += direction;
    if (current > end)
    {
        current = start;
    }
    else if (current < start)
    current = end;
    return current;
}
```

```csharp
public class FrameBounce : Animation
{
    public FrameBounce(int start, int end, int current, int direction)
    : base()
    {
        animating = true;
    }

    public override int ModifyFrame(int start, int end, int current,
    int direction)
    {
        current += direction;
        if (current > end)
        {
            direction = -1;
            current = end;
        }
        else if (current < start)
        {
            direction = -1;
            current = start;
        }
        return current;
    }
}
```

> 如果你希望帧动画继续像以前一样工作，一个选项是在创建精灵（从 Sprite 构造函数）时自动将 FrameLoop 对象添加到动画列表中。但可能更好的做法是直接使用现在已有的更高级系统。

FrameLoop 类复制了参数化 Sprite.Animate() 的现有功能，用于更新帧动画。由于 FrameLoop 复制了该功能，现在可以移除这两个方法，但我还是将它们保留下来，因为它们可能有用。接下来，FrameBounce 类处理这种情况：动画将从起始帧播放到结束帧，然后反向方向再次向起始帧播放，而不是循环。

图 15.3 展示了一条动画龙，也将在示例中使用。

图 15.3 用于演示 OrbitalMovement 和 FrameBounce 的动画龙。

![](img/d41fcfb94f02022f7416ccf67661ae3f_238_0.png)

如前一小时所示，我们有一个更新的 Draw() 方法，用于处理精灵帧动画，如下所示：

```
foreach (Sprite spr in objects)
{
    spr.Animate(); // /mods
    spr.Animate(gameTime.ElapsedGameTime.Milliseconds); //frames
    spr.Draw();
}
```

在方法中，第二行，即第二次调用 Animate()，现在可以移除，前提是已将 FrameLoop 或 FrameBounce 添加为动画。但如果你移除该行，必须确保在精灵创建后将 FrameLoop 或 FrameBounce（或其变体）添加到动画列表中。例如：

```
//create dragon sprite
dragon = new Sprite(Content, spriteBatch);
dragon.Load("dragon");
dragon.animations.Add(new FrameLoop(48, 56, 48, 1));
```

## 动画修改演示

我们需要一个完整示例来演示动画系统的新改进是如何工作的。图 15.4 显示了本小时演示的最终输出。左侧是使用 FrameLoop 和 ThrobBounce 动画的剑士角色。

![](img/d41fcfb94f02022f7416ccf67661ae3f_239_0.png)

图 15.4 最终的动画修改演示程序同时使用多个动画对三个精灵进行动画处理。

### 新的 ThrobBounce 类

ThrobBounce 类继承自 Throb，通过重写 animating 属性来延续“搏动”动画（使其在动画正常结束时继续运行）。作为参考，原始 Throb 类也在此处的清单 15.4 中显示，因为它被继承。

### 清单 15.4 新的 ThrobBounce 类（Throb 重复以供参考）

```csharp
public class Throb : Animation
{
    private float startScale, endScale, speed;
    private bool p_started;

    public Throb(float startScale, float endScale, float speed)
    : base()
    {
        p_started = false;
        animating = true;
        this.startScale = startScale;
        this.endScale = endScale;
        this.speed = speed;
    }

    public override Vector2 ModifyScale(Vector2 original)
    {
        if (!animating) return original;

        Vector2 modified = original;

        if (!p_started)
        {
            modified.X = startScale;
            modified.Y = startScale;
            p_started = true;
        }
        modified.X += speed;
        modified.Y += speed;

        if (modified.X >= endScale)
            speed *= -1;
        else if (modified.X <= startScale)
            animating = false;

        return modified;
    }
}

public class ThrobBounce : Throb
{
    public ThrobBounce(float startScale, float endScale, float speed)
        : base(startScale, endScale, speed)
    {
    }

    public override Vector2 ModifyScale(Vector2 original)
    {
        //keep it going
        Vector2 scale = base.ModifyScale(original);
        if (!animating)
        {
            animating = true;
            speed *= -1;
        }

        return scale;
    }
}
```

### 动画修改演示源代码

此处的清单 15.5 是动画修改演示的完整源代码，将本小时的所有技术包含在一个简短示例中。

### 清单 15.5 动画修改演示程序源代码

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    TouchLocation oldTouch;
    Random rand;
    SpriteFont font;
    List<Sprite> objects;
    Sprite swordsman, skelly, dragon;
    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        rand = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        //create object list
        objects = new List<Sprite>();

        //create swordsman sprite
        swordsman = new Sprite(Content, spriteBatch);
        swordsman.Load("swordsman_walking");
        swordsman.position = new Vector2(150, 240);
        swordsman.size = new Vector2(96, 96);
        swordsman.scale = 0.8f;
        swordsman.totalFrames = 64;
        swordsman.animations.Add(new FrameLoop(0, 63, 1));
        swordsman.animations.Add(new ThrobBounce(0.5f, 4.0f, 0.1f));
        objects.Add(swordsman);

        //create skeleton sprite
        skelly = new Sprite(Content, spriteBatch);
        skelly.Load("skeleton_attack");
        skelly.position = new Vector2(425, 240);
        skelly.size = new Vector2(96,96);
        skelly.scale = 2.0f;
        skelly.columns = 10;
        skelly.totalFrames = 80;
        skelly.animations.Add(new FrameLoop(0, 79, 1));
        skelly.animations.Add(new CycleColorBounce(1, 2, 2, 0));
        objects.Add(skelly);

        //create dragon sprite
        dragon = new Sprite(Content, spriteBatch);
        dragon.Load("dragon_idle");
        dragon.position = new Vector2(700, 240);
        dragon.size = new Vector2(128, 128);
        dragon.scale = 1.5f;
        dragon.columns = 8;
        dragon.totalFrames = 64;
        dragon.animations.Add(new FrameBounce(48, 55, 1));
        dragon.animations.Add(new OrbitalMovement(
            dragon.position, 50, 0.0f));
        objects.Add(dragon);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();
    }

    //update all objects
    foreach (Sprite spr in objects)
    {
        spr.Rotate();
        spr.Move();
    }
    base.Update(gameTime);

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        foreach (Sprite spr in objects)
        {
            spr.Animate();
            spr.Draw();
        }

        spriteBatch.DrawString(font, "", Vector2.Zero, Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

## 摘要

精灵动画系统现在已完全功能，有很大的增长空间，并支持自定义 Animation 子类。在专业游戏中，这些子类将由设计师使用 Lua 脚本代码进行编程，使设计师能够制作自己的自定义动画，而程序员的工作在 Animation 和 Sprite 类方面基本上到此为止。但我们不涉及脚本，所以请随意创建自己的很棒的新动画类，看看你能想出什么有趣的效果！在下一小时，我们将研究与精灵相关的最后一个主题：z-index 排序。这将允许我们的精灵互相绘制，其中一些具有比其他更高的优先级。

## 问答

问：颜色动画、变换动画和帧动画之间有什么区别？

答：这些是不同的主题。本章创建的新系统可能被称为动画帧动画，因为“帧动画”是由于


sprite sheet image drawing code，而可应用的 Animation 修改与通过 Animation 类进行的颜色和变换动画相关。这是一组不幸且容易引起混淆的术语。

Q. 我没有意识到精灵动画可以做这么多事情。接下来呢？

A. 这取决于你！创建一些新动画！

## 研讨会

### 测验

- 1. 影响精灵帧的 Animation 方法名称是什么？
- 2. 哪个 Animation 子类有助于循环帧动画？
- 3. 哪个 Animation 子类有助于弹跳帧动画？

### 答案

- 1. ModifyFrame()
- 2. FrameLoop
- 3. FrameBounce

### 练习

本章的练习是创建你自己的新帧动画类，在本章示例的精灵上做一些有趣的事情！这里有一个建议：使用户能够上下左右移动英雄角色，并在移动时让他向正确方向执行走路动画。

This page intentionally left blank

## 使用 Z 索引顺序绘制

本小时你将学到：

- 优先级绘制
- Sprite 类更改
- SpriteBatch 更改
- Z-Index 演示

这将是讨论精灵编程的最后一小时，因为我们在第二部分“精灵编程”中已经通过许多详细示例彻底探讨了该主题。不言而喻，无法将书籍示例构建为商业质量的游戏，但我们至少将拥有构建此类游戏所需的工具，重点放在 2D 游戏玩法上。关于完全渲染的 3D 游戏有很多可说的，即使是在 WP7 这样的小平台上，但与其两者都做得不彻底，不如本书全面深入地探讨 2D 精灵编程，这是大多数新平台程序员无论如何都想从这里开始的地方。除了这些概念和技术之外，任何涵盖 3D 渲染的 XNA 书籍在 WP7 上也可用（尽管此手持设备不支持自定义着色器）。

## 优先级绘制

我们已经能够使用 SpriteBatch.Draw() 方法对精灵图像进行带优先级的“z-index”绘制，并且我们一直在使用 z-index 参数，只是将其设置为零。这实际上赋予了每个精灵相同的优先级。在这种情况下，优先级将完全基于绘制精灵的顺序（在游戏代码中）。SpriteBatch.Draw() 有能力使用此 z-index 缓冲区自动将某些精灵的绘制优先级置于其他精灵之上。

你可能在想，“z-index”是什么意思？在进行 2D 精灵编程时，我们只处理屏幕上的 X 和 Y 坐标。那么 Z 坐标是精灵与其他重叠精灵之间的相对位置。z-index 的范围从 0.0 到 1.0。因此，z-index 优先级为 0.6 的精灵将绘制在 z-index 优先级为 0.3 的精灵之上。请注意，1.0 是最高的，0.0 是最低的。

## 精灵类更改

## 亲自试一试

## 向 Sprite 类添加 Z 缓冲支持

要在我们的 Sprite 类中启用 z-index 绘制，只需要进行非常小的更改。我们将在这里介绍这些更改。

- 1. 向类添加 zindex 变量：

  public float zindex;

- 2. 在 Sprite 类构造函数中，初始化新变量：

  zindex = 0.0f;

- 3. 将 Sprite.Draw() 内 SpriteBatch.Draw() 调用中的硬编码零替换为 zindex 变量（共有两处）：

  public void Draw()
  {
      if (!visible) return;
      if (totalFrames > 1)
      {
          Rectangle source = new Rectangle();
          source.X = (frame % columns) * (int)size.X;
          source.Y = (frame / columns) * (int)size.Y;
          source.Width = (int)size.X;
          source.Height = (int)size.Y;
          p_spriteBatch.Draw(image, position, source, color,
              rotation, origin, scale, SpriteEffects.None, zindex);
      }
      else
      {
          p_spriteBatch.Draw(image, position, null, color, rotation,
              origin, scaleV, SpriteEffects.None, zindex);
      }
  }

## 添加 Z 缓冲渲染支持

要使用 z-buffer 进行优先级绘制，必须更改主程序代码中启动绘制的 SpriteBatch.Begin() 调用。SpriteBatch.End() 不做更改。SpriteBatch.Begin() 实际上有五个重载！我们需要的版本只需要两个参数：SpriteSortMode 和 BlendState。表 16.1 显示了 SpriteSortMode 枚举值。

表 16.1 SpriteSortMode 枚举

| 项目 | 描述 |
| :--- | :--- |
| Deferred | 当调用 End 时，精灵会以一个批次绘制。 |
| Immediate | 每次调用 Draw 时都会绘制精灵。 |
| Texture | 精灵在绘制前按纹理排序。 |
| BackToFront | 精灵在绘制前按从后到前的深度顺序排序。 |
| FrontToBack | 精灵在绘制前按从前到后的深度顺序排序。 |

默认排序模式是 Deferred，即调用默认 Begin() 时 SpriteBatch 使用的模式。对于 z-index 排序，我们将使用 BackToFront 或 FrontToBack。这两者之间差异很小，仅在于每个精灵 z-index 的权重方向。

使用 BackToFront 时，较小的 z-index 值具有更高优先级，0.0 将在范围内绘制在其他精灵之上，直到 1.0。

使用 FrontToBack 时，情况正好相反：较大的 z-index 值（例如 1.0）被视为比较小的值（例如 0.0）具有更高优先级。

最好只选择一个并坚持使用，以避免混淆。如果你认为 z-index 值 1.0 在屏幕深度中是“更高”的，请使用 FrontToBack。如果 0.0 似乎具有更高优先级，请使用 BackToFront。

在我们的示例中，我们将使用 FrontToBack，较大的 z-index 值具有更高优先级。

## Z 索引演示

为了演示 z-index 排序对场景的影响，我准备了一个示例，它绘制一屏精灵，然后将一个较大的精灵移过屏幕。根据每个精灵的 z-index 值，较大的精灵将出现在其他精灵之上或之下。在此示例中，屏幕上充满了动画小行星精灵，较大的精灵是一架航天飞机的图像。图 16.1 显示了航天飞机精灵绘制在前半部分小行星之上的演示。

![](img/d41fcfb94f02022f7416ccf67661ae3f_248_0.png)

图 16.2 显示航天飞机精灵移到屏幕更远处，此时它出现在后半部分小行星精灵行之下（这些小行星精灵的 z-index 高于航天飞机精灵）。

![](img/d41fcfb94f02022f7416ccf67661ae3f_248_1.png)

## 屏幕边缘环绕

为了协助此演示，编写了一个新的 Animation 子类，用于自动将精灵环绕到屏幕边缘。这完全消除了否则必须添加到 Update() 方法中的任何游戏代码。这被称为协同效应——当简单事物的组合产生惊人结果时！我们现在开始看到我们的精灵和动画代码会发生什么了。屏幕边缘环绕可能被视为一种行为，而非动画。

```
public class WrapBoundary : Animation
{
    Rectangle boundary;

    public WrapBoundary(Rectangle boundary)
        : base()
    {
        animating = true;
        this.boundary = boundary;
    }

    public override Vector2 ModifyPosition(Vector2 original)
    {
        Vector2 pos = original;

        if (pos.X < boundary.Left)
            pos.X = boundary.Right;
        else if (pos.X > boundary.Right)
            pos.X = boundary.Left;

        if (pos.Y < boundary.Top)
            pos.Y = boundary.Bottom;
        else if (pos.Y > boundary.Bottom)
            pos.Y = boundary.Top;

        return pos;
    }
}
```

## Z 索引演示源代码

清单 16.1 包含 Z-Index 演示的源代码。请注意加粗的代码——这些行与我们关于 z 缓冲的讨论相关。

清单 16.1 Z-Index 演示的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    TouchLocation oldTouch;
```



```
Random rand;
SpriteFont font;
List<Sprite> objects;
Texture2D asteroidImage;
```

```
public Game1()
{
    graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
    TargetElapsedTime = TimeSpan.FromTicks(333333);
    oldTouch = new TouchLocation();
}
```

```
protected override void Initialize()
{
    base.Initialize();
}
```

```
protected override void LoadContent()
{
    rand = new Random();
    spriteBatch = new SpriteBatch(GraphicsDevice);
    font = Content.Load<SpriteFont>("VascoSans");
    //create object list
    objects = new List<Sprite>();
    //create shuttle sprite
    Sprite shuttle = new Sprite(Content, spriteBatch);
    shuttle.Load("shuttle");
    shuttle.scale = 0.4f;
    shuttle.position = new Vector2(0, 240);
    shuttle.rotation = MathHelper.ToRadians(90);
    shuttle.velocityLinear = new Vector2(4, 0);
    shuttle.animations.Add(new Rectangle(0, 0, 800 + 180, 480));
    objects.Add(shuttle);
    //Load asteroid image
    asteroidImage = Content.Load<Texture2D>("asteroid");
    //create asteroid sprites with increasing z-index
    for (int row = 0; row < 13; row++)
    {
        float zIndex = row / 12.0f;
        for (int col = 0; col < 8; col++)
        {
            Sprite spr = new Sprite(Content, spriteBatch);
            spr.image = asteroidImage;
            spr.columns = 8;
            spr.totalFrames = 64;
            spr.animations.Add(new FrameLoop(0, 63, 1));
            spr.position = new Vector2(30 + 60 * row, 30 + col * 60);
            spr.size = new Vector2(60, 60);
            spr.zIndex = zIndex;
            objects.Add(spr);
        }
    }
}
```

```
}

protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
        this.Exit();

    foreach (Sprite spr in objects)
    {
        spr.Rotate();
        spr.Move();
    }

    base.Update(gameTime);
}

protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin(SpriteSortMode.FrontToBack, BlendState.AlphaBlend);

    foreach (Sprite spr in objects)
    {
        spr.Animate();
        spr.Draw();
    }

    spriteBatch.End();
    base.Draw(gameTime);
}
}
```

## 摘要

本小时为 Sprite 类添加了 z-index 排序支持，并演示了精灵的 z-index 值如何影响其在场景中绘制在其他精灵之上或之下时的优先级。使用 z-index 时，精灵绘制的先后顺序（即 Sprite.Draw() 调用）无关紧要；它们将根据其 z-index 值进行排序。在本小时共享的示例中，我们使用了 FrontToBack 的 z-index 排序，这会导致 z-index 值较高的精灵具有更高的优先级。

## 问答

Q. 使用 z-buffering 让角色看起来在桥梁和隧道下方行走，怎么样？
A. 这是这种技术的一个非常好的用途！

Q. 在一个带有飞机的横向卷轴射击游戏中，如何使用 z-buffering 让云层始终出现在所有其他精灵之上，无论它们的 z-index 值是多少？
A. 请记住，精灵是分批绘制的！你可以随时启动第二个或第三个 SpriteBatch。Begin() 和 SpriteBatch.End() 成对用于绘制，与先前使用的 z-buffering 无关。只需记住，每一对调用都会给渲染系统增加开销，这会减慢游戏速度。

## 工作坊

### 测验

- 1. 必须向 SpriteBatch.Begin() 传递什么参数才能启用前后排序的 z-buffering？
- 2. 同样，什么参数会导致精灵绘制被延迟？
- 3. 对于第二个参数，如果图像有 alpha 通道，哪种混合状态会使用它？

### 答案

- 1. SpriteSortMode.FrontToBack
- 2. SpriteSortMode.Deferred
- 3. BlendState.AlphaBlend

### 练习

尝试对本章介绍的 Z-Index 演示进行以下修改。为屏幕上的每个小行星精灵分配一个 0.0 到 1.0 之间的随机 z-index 值，然后像以前一样运行程序，使飞船穿过屏幕。将飞船保持在中间值 0.5。随机性如何影响小行星场的外观？接下来，如果小行星缓慢向随机方向移动，会怎样？

# 第三部分

## 游戏玩法

- 第 17 小时 使用位置服务 (GPS) 241
- 第 18 小时 播放音频 255
- 第 19 小时 使用存储读写文件 265
- 第 20 小时 创建图形用户界面 277
- 第 21 小时 有限状态游戏玩法 295
- 第 22 小时 重力物理 311
- 第 23 小时 火箭科学：加速度 323
- 第 24 小时 黑洞游戏 337

此页故意留空

## 使用位置服务 (GPS)

### 本小时你将学到：

- GPS 基础
- Windows Phone 位置服务
- 模拟位置变化
- 创建地理位置演示

本小时，我们将了解 Windows Phone GPS 接收器可供我们的 XNA 程序使用的位置服务。GPS 是全球定位系统（Global Positioning System）的缩写。最初由美国国防部开发，GPS 现在被广泛使用，以至于许多人和服务都依赖 GPS 谋生。WP7 配备 GPS 接收器，因此硬件中可用位置信息。但是，我们无法使用 WP7 模拟器访问 GPS，因为，嗯，它是模拟器——需要 GPS 接收器来接收 GPS 数据，因此没有硬件替代方案。不过，我们可以编写一些代码来模拟 GPS 数据，通过 XNA 库提供的位置服务。如果你有用于开发的实体 WP7 设备，你将能够测试真实的位置坐标。否则，模拟坐标也效果不错。

### GPS 基础

让我们花几分钟时间先了解 GPS 的基础知识，以便更好地在代码中使用它。GPS 归根结底——具体来说——是两个表示地球上 X 和 Y 位置的浮点数。X 值传统上称为经度，Y 值称为纬度。从游戏编程角度来看，这是一种更容易理解这些术语的方法，但海军老兵可能会对这种过度简化的呈现方式嗤之以鼻。我们将先搁置精度问题，以便先掌握概念。

经度表示地球表面的“X”或水平坐标，从零点向东或向西延伸。

纬度表示地球表面的“Y”或垂直坐标，从零点向北或向南延伸。

原点 (0,0) 位于非洲西海岸约 400 英里处，在尼日利亚西南方、加纳南方。从该原点开始，经度向右（东）增加，向左（西）减少；纬度向上（北）增加，向下（南）减少。换句话说，它的方向与我们一直用于三角密集示例的笛卡尔坐标系完全相同。这使得为了制作现实游戏而转换 GPS 坐标变得轻而易举！

为了帮助理解坐标系统，表 17.1 显示了世界几个主要城市的近似纬度和经度值，格式符合游戏程序员的习惯（即经度在纬度之前——记住，我们不是在导航）。请注意，这些值远非精确，只是粗略估计，用于展示每个城市的大致位置。更精确的 GPS 坐标将包括最多六位小数的递增精度，精度可达 10 英尺或更小。

### 表 17.1 主要城市 GPS 数据

| 城市 | 经度 | 纬度 |
|---|---|---|
| 亚特兰大 | -84 | 34 |
| 北京 | 116 | 40 |
| 柏林 | 13 | 53 |
| 伦敦 | 0 | 51 |
| 洛杉矶 | -118 | 34 |
| 墨西哥城 | -99 | 19 |
| 莫斯科 | 38 | 56 |
| 纽约 | -74 | 41 |
| 巴黎 | 2 | 49 |
| 凤凰城 | -112 | 33 |
| 罗马 | 12 | 42 |
| 萨克拉门托 | -121 | 38 |
| 东京 | -140 | 36 |
| 华盛顿特区 | -77 | 39 |





如果你想了解更多关于纬度和经度坐标的信息，可以在线访问 http://itouchmap.com/latlong.html 上的交互式世界地图。

### Windows Phone 位置服务

XNA 在名为 System.Device.Location 的命名空间中的一个库中为我们提供了地理位置服务。默认情况下，此库未包含在项目的引用中，因此我们必须将其添加到项目中才能在程序中使用此库。

### 亲自动手

### 添加位置服务库

- 1. 在解决方案资源管理器中右键单击“引用”，然后选择“添加引用”。
- 2. 在弹出的对话框中，有一个已显示 .NET 选项卡的列表，如图 17.1 所示。从列表中选择 System.Device，然后单击“确定”按钮。
- 3. 地理位置服务库位于名为 System.Device.Location 的命名空间中，任何需要这些服务的程序都必须使用 using 语句将其添加：
  ```
  using System.Device.Location;
  ```

### 使用位置服务

要读取当前设备的 GPS 位置，我们使用 GeoCoordinateWatcher 类创建一个对象：
`GeoCoordinateWatcherSim watcher;`

可以在 Initialize() 或 LoadContent() 中创建 watcher 对象，也可以响应用户事件来创建：
`watcher = new GeoCoordinateWatcher(GeoPositionAccuracy.Default);`

此时，对象已创建但尚未接收任何 GPS 数据。我们必须创建一个事件处理程序来处理位置状态变更事件。引发此类事件的触发因素是设备的移动，可以通过 MovementThreshold 属性进行微调：

```
watcher.MovementThreshold = 20;
```

图 17.1 向 System.Device 库添加引用。

![](img/d41fcfb94f02022f7416ccf67661ae3f_258_0.png)

我们将监听的第一个事件是 StatusChanged。需要创建一个新的事件方法，以对应传递给此新事件对象的方法名称。在此示例中，使用了一个名为 statusText 的字符串，可以从主 Draw() 调用中将其打印出来。可选地，程序员定义的状态可以在此处设置并在游戏的其他位置使用：

```
watcher.StatusChanged += new EventHandler<GeoPositionStatusChangedEventArgs>(watcher_StatusChanged);

void watcher_StatusChanged(object sender,
    GeoPositionStatusChangedEventArgs e)
{
    switch (e.Status)
    {
        case GeoPositionStatus.Disabled:
            statusText += "Location service has been disabled\n";
            break;
        case GeoPositionStatus.Initializing:
            statusText += "Location service is initializing\n";
            break;
        case GeoPositionStatus.NoData:
            statusText += "Location service is not returning any data\n";
            break;
        case GeoPositionStatus.Ready:
            statusText += "Location service is receiving data\n";
            break;
    }
}
```

GPS 设备的实际移动会触发位置变更事件，我们可以通过 PositionChanged 事件来监听这些事件。此事件也需要创建类似的事件方法。在此示例中，使用包含 GPS 位置数据的传递参数来设置一个名为 coord 的 GeoCoordinate 变量：

```
watcher.PositionChanged += new EventHandler<GeoPositionChangedEventArgs<GeoCoordinate>>(watcher_PositionChanged);

void watcher_PositionChanged(object sender,
    GeoPositionChangedEventArgs<GeoCoordinate> e)
{
    coord = e.Position.Location;
}
```

### 模拟位置变更

WP7 模拟器没有 GPS 接收器，即使你的 PC 有一个，模拟器也不知道如何使用它——模拟器是一个独立系统，仅使用你的 PC 的网络来模拟连接。之所以说“模拟”，是因为在真正的 WP7 设备上，该 Internet 连接将通过空中波传输，可能是 3G 或 4G，具体取决于服务提供商支持的内容。

针对这一限制，有一种变通方法。如果你想创建一个使用位置服务的游戏，理所当然你必须能够对其进行广泛测试，即使使用真正的 WP7 设备，测试 GPS 代码也可能是一项挑战。因此，即使有硬件，也可能更倾向于使用 GPS 模拟而非真实设备来开发此代码。通过模拟，你可以自行定义位置数据，并编写游戏玩法代码以可预测的方式响应位置数据。只有游戏的最终测试阶段才需要“在现场”进行。

那么，一个问题出现了：我们如何模拟 GPS 数据？

解决方案是编写一个继承自 GeoCoordinateWatcher 的类，然后使用定时器通过 GeoLocation 事件生成实时更新来填充数据事件。大功告成！

### GeoLocationSim

地理位置模拟器涉及三个类。第一个是 GeoLocationSim，它直接继承自 GeoCoordinateWatcher，即 XNA 中的主 GPS 类。这个抽象类中定义了相当多的属性、事件和方法，这些都是将其伪装成合法的 GeoLocation 类所必需的，以便它能与普通的 GeoLocation 代码一起工作，但出于测试目的，我们不需要所有这些内容。尽管如此，它们都是必需的。在本节的示例项目中，我已将所有三个类添加到名为 GeoLocationSim.cs 的源文件中。首先，请查看清单 17.1，即模拟类的代码。

### 清单 17.1 基础 GeoLocation 模拟类

```
abstract public class GeoLocationSim : GeoCoordinateWatcher
{
    private GeoPosition<GeoCoordinate> current;
    private Timer timer;

    public GeoLocationSim()
    {
        current = new GeoPosition<GeoCoordinate>();
        Status = GeoPositionStatus.Initializing;
        RaiseStatusChanged();
    }

    private void RaiseStatusChanged()
    {
        GeoPositionStatusChangedEventArgs args =
            new GeoPositionStatusChangedEventArgs(Status);
        if (StatusChanged != null)
        {
            StatusChanged(this, args);
        }
    }

    private void RaisePositionChanged()
    {
        GeoPositionChangedEventArgs<GeoCoordinate> args =
            new GeoPositionChangedEventArgs<GeoCoordinate>(current);
        if (PositionChanged != null)
        {
            PositionChanged(this, args);
        }
    }

    public void OnTimerCallback(object state)
    {
        try
        {
            if (Status == GeoPositionStatus.Initializing)
            {
                Status = GeoPositionStatus.NoData;
                RaiseStatusChanged();
            }
            StartGetCurrentPosition();
            TimeSpan next = GetNextInterval();
            timer.Change(next, next);
        }
        catch (Exception)
        {
            throw;
        }
    }

    protected void UpdateLocation(double longitude, double latitude)
    {
        GeoCoordinate location = new GeoCoordinate(latitude, longitude);
        if (location.Equals(current.Location))
        {
            current = new GeoPosition<GeoCoordinate>(
                DateTimeOffset.Now, location);
            if (Status == GeoPositionStatus.Ready)
            {
                Status = GeoPositionStatus.Ready;
                RaiseStatusChanged();
            }
            RaisePositionChanged();
        }
    }
}
```

```
abstract protected TimeSpan GetNextInterval();
abstract protected void StartGetCurrentPosition();
```

```
//override base property
public GeoPositionPermission Permission
{
    get { return GeoPositionPermission.Granted; }
}
```

```
//override base property
public GeoPosition<GeoCoordinate> Position
{
    get { return current; }
}
```

```
//override base event
public event EventHandler<GeoPositionChangedEventArgs<GeoCoordinate>> PositionChanged;
```

```
//override base method
public void Start(bool suppressPermissionPrompt)
{
    Start();
}
```

```
//override base method
public void Start()
{
    TimeSpan span = GetNextInterval();
    timer = new Timer(OnTimerCallback, null, span, span);
}
```

```
//override base property
public GeoPositionStatus Status
{
    get;
    protected set;
}
```

```
//override base event
public event EventHandler<GeoPositionStatusChangedEventArgs> StatusChanged;
```

```
//override base method
public void Stop()
```





```
{
    timer.Change(Timeout.Infinite, Timeout.Infinite);
    Status = GeoPositionStatus.Disabled;
    RaiseStatusChanged();
}

//override base method
public bool TryStart(bool suppressPermissionPrompt, TimeSpan timeout)
{
    Start();
    return true;
}
}
```

### 使用时间填充 GPS 数据

SampleGeoCoord 是一个辅助类，用于填充带 *时间* 的 GPS 位置数据。每个位置坐标对应触发位置更新事件的一秒间隔。因此，此类提供经度、纬度和时间。

```
public class SampleGeoCoord
{
    public double Longitude { get; set; }
    public double Latitude { get; set; }
    public TimeSpan Time { get; set; }

    public SampleGeoCoord(double Longitude, double Latitude, int seconds)
    {
        this.Longitude = Longitude;
        this.Latitude = Latitude;
        this.Time = new TimeSpan(0, 0, seconds);
    }
}
```

### GeoCoordinateWatcherSim

GeoCoordinateWatcherSim 是我们的主力模拟类，直接继承自 GeoLocationSim。此类 *using* 在 SampleGeoCoord 对象数组中发布的数据，将 GeoLocationSim 的属性、方法和事件付诸实践。在即将出现的使用此类的示例中，我将坐标以洛杉矶为中心，在城市坐标 (-118, 34) 附近约 100 英里半径内随机生成 60 秒的位置。清单 17.2 包含 GeoCoordinateWatcherSim 类的代码。

### 清单 17.2 可用的 GeoCoordinateWatcherSim 工作类

```
public class GeoCoordinateWatcherSim : GeoLocationSim
{
    List<SampleGeoCoord> events;
    int currentEventId;

    Random rand = new Random();

    public GeoCoordinateWatcherSim(GeoPositionAccuracy accuracy)
    {
        currentEventId = 0;
        events = new List<SampleGeoCoord>();

        //create random coordinates in Los Angeles
        for (int n = 1; n < 60; n++)
        {
            double Long = -118 + rand.Next(2) * rand.NextDouble();
            double Lat = 33 + rand.Next(2) + rand.NextDouble();
            events.Add(new SampleGeoCoord(Long, Lat, n));
        }
    }

    private SampleGeoCoord Current
    {
        get
        {
            return events[currentEventId % events.Count];
        }
    }

    protected override void StartGetCurrentPosition()
    {
        this.UpdateLocation(Current.Longitude, Current.Latitude);
        currentEventId++;
    }

    protected override TimeSpan GetNextInterval()
    {
        return Current.Time;
    }
}
```

### 创建地理位置演示

让我们编写一个程序来演示 GeoCoordinateWatcherSim 类的实际运行情况。该示例只需要一种字体，因为它只是打印地理坐标数据的经度和纬度以及监视器的状态。Geo Position Demo 程序的代码在清单 17.3 中，图 17.2 显示了程序运行情况。请注意，此示例在 WP7 设备上无需模拟数据即可运行，只需将一行从

```
to = new GeoCoordinateWatcherSim(...);
watcher = new GeoCoordinateWatcher(...);
```

### 清单 17.3 地理位置演示程序

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    TouchLocation oldTouch;
    Random random;
    SpriteFont font;
    string statusText = "";
    GeoCoordinateWatcherSim watcher = null;
    GeoCoordinate coord = null;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
    }

    protected override void Initialize()
    {
        base.Initialize();
        StartGeoLocation();
    }

    protected override void LoadContent()
    {
        random = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");
    }

    protected override void UnloadContent()
    {
        base.UnloadContent();
        watcher.Stop();
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin(SpriteSortMode.FrontToBack,
            BlendState.AlphaBlend);

        spriteBatch.DrawString(font, "Latitude: " +
            coord.Latitude.ToString("0.000"),
            new Vector2(100, 10), Color.White);

        spriteBatch.DrawString(font, "Longitude: " +
            coord.Longitude.ToString("0.000"),
            new Vector2(100, 30), Color.White);

        spriteBatch.DrawString(font, statusText,
            new Vector2(100, 100), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }

    void StartGeoLocation()
    {
        coord = new GeoCoordinate();

        //try to create geo coordinate watcher
        if (watcher == null)
        {
            statusText = "Starting location service...\n";
            watcher = new GeoCoordinateWatcher(GeoPositionAccuracy.Default);
            watcher.MovementThreshold = 20;
            watcher.StatusChanged += new EventHandler
            <GeoPositionStatusChangedEventArgs>(
            watcher_StatusChanged);
            watcher.PositionChanged += new EventHandler
            <GeoPositionChangedEventArgs<GeoCoordinate>>
            (watcher_PositionChanged);
            watcher.Start();
        }
    }

    void watcher_StatusChanged(object sender,
        GeoPositionStatusChangedEventArgs e)
    {
        switch (e.Status)
        {
            case GeoPositionStatus.Disabled:
                statusText = "Location service has been disabled\n";
                break;
            case GeoPositionStatus.Initializing:
                statusText += "Location service is initializing\n";
                break;
            case GeoPositionStatus.NoData:
                statusText += "Location service is not returning any data\n";
                break;
            case GeoPositionStatus.Ready:
                statusText += "Location service is receiving data\n";
                break;
        }
    }

    void watcher_PositionChanged(object sender,
        GeoPositionChangedEventArgs<GeoCoordinate> e)
    {
        coord = e.Position.Location;
    }
}
```

## 总结

GPS 追踪有很多用途，更不用说潜在的多人游戏了，但需要牢记的一点是，GPS 只提供位置数据，但不会传输这些数据。接收到位置后，就结束了——它只是数据，不会传输到任何地方。GPS 是只读的。因此，如果你想开发一款游戏，仍然需要一个连接所有玩家的网络基础设施，每个玩家都会通过网络将自己的 GPS 位置传输给其他玩家。WP7 平台支持 Xbox Live 进行联网，因此如果你有兴趣制作联网游戏，这很可能是接下来要学习的主题。

## 问答

Q. 如何使用 GPS 数据来追踪玩家并制作多人游戏？

A. 玩家之一或单独的专用服务器必须传输每个玩家的 GPS 数据，以便将位置数据发送给所有其他玩家。

Q. 是否可以在代码中计算两个携带 WP7 设备的用户之间的距离？

A. 可以，方法是将经度和纬度分别视为 X 和 Y，然后使用常规距离函数计算两个用户之间的距离。不过，将坐标转换为可用的度量单位需要一些关于 GPS 单位测量的研究。

## 工作坊

### 测验

- 1. 必须添加到项目以支持 GPS 的库引用名称是什么？
- 2. 我们使用哪个 XNA 类来读取内置 GPS 接收器的数据？
- 3. 使用 GPS 服务的程序必须包含哪个库命名空间？

### 答案

- 1. System.Device
- 2. GeoCoordinateWatcher
- 3. System.Device.Location

### 练习

使用网站 http://itouchmap.com/latlong.html，查找你家乡的经度和纬度坐标，并将它们代入 GeoCoordinateWatcherSim 类，替换现有的洛杉矶坐标，以便你可以在当前位置尝试模拟移动。这大约是我们使用模拟数据实现实际 GPS 位置追踪所能做到的最接近的方法。





## 第 18 小时

## 播放音频

本小时你将学到：

- Windows Phone 音频
- 简单音频播放
- 添加音频内容
- 播放音频片段
- 音频片段长度

本小时介绍在 WP7 上加载和播放音频文件。所有代码对于已经有 XNA 经验的人来说都会很熟悉，因为相同的 SoundEffect 代码可用于 Windows Phone 游戏中的音频播放。XNA 音频系统位于 Microsoft.Xna.Framework.Audio 命名空间。对于音频播放，我们使用 SoundEffect 和 SoundEffectInstance。WP7 不支持跨平台音频创建工具（XACT）或 XACT 项目，因此在 WP7 上只有音频文件的简单加载和播放。

### 开始使用 Windows Phone 音频

XNA 中的音频系统可以以两种不同的方式再现音效和音乐，但 WP7 平台仅支持其中一种。首先，我们可以直接从运行时加载的音频文件播放音频片段，支持最常见的音频文件格式。其次，在 XNA 中，我们可以使用 Microsoft 的跨平台音频创建工具，也称为 XACT，它更常用于具有许多音频文件的复杂游戏。第一种方法涉及在我们自己的代码中加载和管理音频对象。第二种方法将大部分细节留给用于处理在编译时构建并随后从对象容器中提供的 XACT 资源的类。但我们不能在 WP7 项目中使用 XACT，因此我们将改为了解第一种也是唯一的选项。我们将以音频系统的示例介绍 Microsoft.Xna.Framework.Audio 命名空间中的音频系统。

### 简单音频播放

在 XNA 项目中让音频播放有一种非常简单的方法：使用 SoundEffect 类。使用 SoundEffect 资源有一个确实无法避免的缺点：内容项目容易被资源文件弄得杂乱无章。即便如此，SoundEffect 类仍然方便且易于使用。一个名为 SoundEffectInstance 的辅助类也与 SoundEffect 配合用于音频播放。SoundEffect 本身有一个 Play() 方法，但它很基础。SoundEffectInstance.Play() 更强大且更通用。

### 添加音频内容

### 亲自动手

在播放音频片段之前，我们必须将其添加到内容系统中。

1. 首先，在解决方案资源管理器中右键单击 Content 项目，选择 Add，然后选择 Existing Item，如图 18.1 所示。这将打开添加现有文件对话框。

图 18.1 将现有音频文件添加到内容项目。

![](img/d41fcfb94f02022f7416ccf67661ae3f_270_0.png)

2. 找到要添加到项目的音频文件。在文件浏览器中选择该文件，然后单击 OK 按钮。

### 加载音频资源文件

以下音频文件类型可以添加到 XNA 项目中以与 SoundEffect 类一起使用，但请记住 WP7 不支持 XACT：

- XAP
- WAV
- WMA
- MP3

你可以按照如下方式在类顶部的全局部分中声明变量来创建 SoundEffect 类的实例：

```
SoundEffect clip;
```

SoundEffect 对象在通常的 LoadContent() 函数中创建，与所有其他资源文件一起加载：

```
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    font = Content.Load<SpriteFont>("Arial");
    clip = Content.Load<SoundEffect>("sound_clip");
}
```

### 播放音频片段

可以使用 SoundEffect.Play() 方法播放音频片段。Play() 有简单版本和重载版本，后者让你可以控制 Volume、Pitch 和 Pan 属性。音频片段直接从对象播放，如下所示：

```
clip.Play();
```

### 音频片段长度

SoundEffect 类中真正有用的属性只有一个：Duration。此属性以秒为单位给出音频片段的长度。在示例程序（简单音频演示）的 Draw() 函数中，你可以打印出音频片段的长度。

```
string text = "Clip length: " + clip.Duration.ToString();
spriteBatch.DrawString(font, text, Vector2.Zero, Color.White);
```

说到在游戏代码中播放音频片段，这个类几乎没什么帮助。我们需要一个功能更多的类。

### SoundEffectInstance

SoundEffect 类可以工作，但单独使用效果不佳。一方面，播放的 SoundEffect 片段在复杂的音频环境中（同时播放音乐和不同的音效）效果不佳。为此，我们需要一个支持混音的重复播放辅助类。该类称为 SoundEffectInstance。这才是我们播放音频片段时真正想要使用的类。

SoundEffectInstance 类通过额外的属性和方法增强了 SoundEffect 的基本功能，使其在现实世界的游戏中更有用。在 LoadContent() 中加载 SoundEffect 后，我们可以从其 CreateInstance() 方法创建 SoundEffectInstance 类的实例：

```
SoundEffect clip = Content.Load<SoundEffect>("sound_clip");
SoundEffectInstance clipInst = clip.CreateInstance();
```

此类提供了几个有用的方法：Play()、Stop()、Pause() 和 Resume()。并且 Volume、Pitch 和 Pan 属性已从参数移至真正的类属性，我们可以在 Play() 方法之外修改它们。此外，我们可以使用 IsLooping 属性在播放期间使音频片段循环。

### MySoundEffect 类

我准备了一个辅助类，其唯一目的就是将 SoundEffect 和 SoundEffectInstance 对象与一个 Load() 方法结合起来。我们将在接下来的示例中使用这个辅助类。该类的源代码在清单 18.1 中。

### 清单 18.1 MySoundEffect 类的源代码

```
public class MySoundEffect
{
 private ContentManager p_content;
 private SoundEffect effect;
 public SoundEffectInstance instance;

 public MySoundEffect(ContentManager content)
 {
 p_content = content;
 effect = null;
 instance = null;
 }

 public void Load(string assetName)
 {
     effect = p_content.Load<SoundEffect>(assetName);
     instance = effect.CreateInstance();
 }
}
```

### 创建音频演示程序

音频演示程序是 WP7 音频的完整示例，还带有一些用户输入功能，如图 18.2 所示。屏幕上有五个按钮，可以触摸来播放加载到程序中的五个音频片段。

![](img/d41fcfb94f02022f7416ccf67661ae3f_273_0.png)

图 18.2 音频演示程序。

### Button 类

音频示例项目使用一个名为 Button 的辅助类在屏幕上绘制带编号的按钮，这些按钮响应屏幕触摸输入事件。Button 类需要一个名为 button.png 的位图文件，它只是一个边缘带有边框的透明图像。清单 18.2 包含 Button 类的源代码。

### 清单 18.2 Button 类

```
public class Button : Sprite
{
    public string text;
    private SpriteBatch p_spriteBatch;
    private SpriteFont p_font;

    public Button(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font) : base(content, spriteBatch)
    {
        p_spriteBatch = spriteBatch;
        p_font = font;
        Load("button");
        text = "";
        color = Color.LightGreen;
    }

    public void Draw()
    {
    base.Draw();
    Vector2 size = p_font.MeasureString(text);
    Vector2 pos = position;
    pos.X -= size.X / 2;
    pos.Y -= size.Y / 2;
    p_SpriteBatch.DrawString(p_font, text, pos, color);
    }

    public bool Tapped(Vector2 pos)
    {
    Rectangle rect = new Rectangle((int)pos.X, (int)pos.Y, 1, 1);
    return Boundary().Intersects(rect);
    }
}
```

### 音频演示源代码

音频演示项目的主要源代码在清单 18.3 中。所需资源是一个按钮图像和五个名为 clip1、clip2、clip3、clip4 和 clip5 的音频文件。

### 清单 18.3 音频演示程序的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
GraphicsDeviceManager graphics;
SpriteBatch spriteBatch;
TouchLocation oldTouch;
SpriteFont font;

Button[] buttons;

MySoundEffect[] sounds;
int current = -1;

public Game1()
{
graphics = new GraphicsDeviceManager(this);
Content.RootDirectory = "Content";
TargetElapsedTime = TimeSpan.FromTicks(333333);
oldTouch = new TouchLocation();
}
}
```





```
protected override void Initialize()
{
    base.Initialize();
    this.IsMouseVisible = true;
}
```

```
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    font = Content.Load<SpriteFont>("WascoSans");
    //create buttons
    buttons = new Button[5];
    for (int n = 0; n < 5; n++)
    {
        buttons[n] = new Button(Content, spriteBatch, font);
        buttons[n].text = (n+1).ToString();
        buttons[n].position = new Vector2(100 + 110 * n, 200);
    }
    //create sound clips
    sounds = new MySoundEffect[5];
    for (int n = 0; n < 5; n++)
    {
        sounds[n] = new MySoundEffect(Content);
        sounds[n].Load("Audio/clip" + (n+1).ToString());
    }
}
```

```
protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
    this.Exit();
    TouchCollection touchInput = TouchPanel.GetState();
    if (touchInput.Count > 0)
    {
        TouchLocation touch = touchInput[0];
        if (touch.State == TouchLocationState.Pressed)
        {
            current = -1;
            int n = 0;
            foreach (Button b in buttons)
            {
                int x = (int)touch.Position.X;
                int y = (int)touch.Position.Y;
                if (b.Boundary().Contains(x,y))
                {
                    current = n;
                    sounds[current].instance.Play();
                    break;
                }
                n++;
            }
        }
    }
    oldTouch = touch;
    base.Update(gameTime);
}
```

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin(SpriteSortMode.FrontToBack,
        BlendState.AlphaBlend);

    spriteBatch.DrawString(font, "Audio Demo", Vector2.Zero,
        Color.White);

    foreach (Button b in buttons)
    {
        b.Draw();
    }

    if (current > -1)
    {
        string text = "Clip length: " +
            sounds[current].effect.Duration.ToString();
        spriteBatch.DrawString(font, text, new Vector2(0, 400),
            Color.White);
    }

    spriteBatch.End();
    base.Draw(gameTime);
}
```

## 摘要

我们现在已通过加载和播放音频文件的示例，全面介绍了 XNA 音频系统。辅助类 MySoundEffect 可以放入任何 WP7 项目中，用于更轻松地处理游戏的音频需求。

## 问答

**问：** 音频文件格式 WAV、WMA 和 MP3 之间有什么区别？

**答：** WAV 通常是一种未压缩的原始格式，包含音频样本，最常用于短音效。WMA 和 MP3 都是适合音乐的压缩音频格式。

**问：** 如果不支持 XACT，是否有可选的方式来组织项目中的声音文件？

**答。** 一项建议是将所有音频资源放入 Content 项目中的单独文件夹，例如 `.\audio` 或 `.\sound`。

## 研讨会

### 测验

- 1. 用于加载音频文件的 XNA 类名称是什么？
- 2. 具有额外音频播放功能的 XNA 辅助类名称是什么？
- 3. 使音频片段循环播放的属性名称是什么？

### 答案

- 1. SoundEffect
- 2. SoundEffectInstance
- 3. IsLooping

### 练习

找一些你自己的音效，用不同的音效替换现有的五个片段。尝试一个时长更长的音乐文件，在尝试与音乐一起播放其他音效时，该音乐将继续播放。

## 本页故意留空

## 第 19 小时

## 使用存储读取和写入文件

本小时你将学到：

- Windows Phone 隔离存储
- 保存数据文件
- 加载数据文件
- Storage Demo 示例

本小时在保存游戏和游戏设置（例如用户选项）的读写文件背景下，介绍了 WP7 上的存储系统。XNA 框架使得可以使用 System.IO.IsolatedStorage 库读取和写入文件。WP7 上的存储内存在代码中不可更改，我们无法浏览文件系统。我们所能做的就是读写各种类型的文件（尤其是 XML 文件）。本小时将重点介绍保存的游戏数据，但可以使用任何类型的数据。IsolatedStorage 库是 WP7 独有的，不与其他 XNA 平台（Windows 和 Xbox 360）共享。正如其名称所暗示的那样，隔离存储仅可供正在使用它的应用程序访问。本小时的重点是学习如何保存游戏数据（例如高分列表），然后再读取它。你可以通过运行示例、保存数据并关闭程序，然后再次运行并仅加载数据，在 WP7 模拟器上测试此功能。

### 使用 Windows Phone 隔离存储

XNA 可能支持其面向的所有游戏系统上的多种存储设备，但在 WP7 上只有一种类型：隔离存储。任何类型的游戏资产都可以通过现有的或用户创建的内容导入器导入到 Content Manager 中，这是读取不更改的游戏数据的首选方式。对于可能更改的数据，例如生成的数据文件、用户创建的游戏关卡或保存的游戏，我们可以访问文件系统，从隔离存储向游戏流式传输数据。可以使用 Storage 打开并写入或读取任何类型的数据文件。这里有 10 个类，我们将在此处了解。由于 XML 被 Content Manager 识别为资源文件，我们将在本小时的示例中使用 XML。XML 既通用又易于人类阅读，这有好处。但也可以使用二进制和文本文件。

### 保存数据文件

我们将首先学习如何在隔离存储中创建新文件，然后再从文件中读取数据。首先必须做的是通过引用将库 System.Xml.Serialization 添加到项目中。Serialization 库使得将类或结构体转换为文件并再次读取变得非常容易，而无需我们手动解码文件（通过一次设置一个属性）。让我们将其添加到项目中。

### 亲自尝试

### 向项目添加 XML 支持

- 1. 在 Content 项目中右键单击 References，从弹出的上下文菜单中选择 Add Reference。
- 2. 在列表中找到名为 System.Xml.Serialization 的库，如图 19.1 所示。

图 19.1 System.Xml.Serialization 库。

![](img/d41fcfb94f02022f7416ccf67661ae3f_280_0.png)

现在引用已设置，我们可以在项目中更轻松地使用 XML 文件。

### 隔离存储

要访问隔离存储中的文件，必须使用 IsolatedStorageFile 类创建一个文件对象：

```
IsolatedStorageFile storage =
    IsolatedStorageFile.GetUserStoreForApplication();
```

IsolatedStorageFile.GetUserStoreForApplication() 是一个相当冗长的方法，它创建与应用程序（或游戏）私有存储区域关联的新存储对象，使其可用于访问文件、目录等。如果该对象不需要在项目中全局化，可以使用简写声明：

```
var storage = IsolatedStorageFile.GetUserStoreForApplication();
```

### 创建新目录

接下来，必须执行一个必需的步骤：必须为应用程序创建一个目录来存储文件。私有或隔离存储区域有空间存储字典式键/值数据以及 SQL 数据库表，因此不能像在一个大型文件系统中那样随意丢入文件——我们必须创建一个目录。如果不先创建目录，在尝试创建新文件时会发生异常错误。我们将使用存储对象来创建目录。IsolatedStorageFile 类具有一个名为 DirectoryExists() 的方法，如果传入的目录存在，则返回 true。CreateDirectory() 用于创建新目录。因此，如果目录不存在，我们希望创建它：

```
const string directory = "StorageDemo";
if (!storage.DirectoryExists(directory))
    storage.CreateDirectory(directory);
```

### 创建新文件

现在，我们可以在目录中创建文件。首先，我们需要检查文件是否存在。WPF 不支持 FileMode.CreateNew 选项，该选项本应在文件已存在时覆盖它。尝试这样做会生成异常错误，尽管它在 Windows 和 Xbox 360 上有效。因此，我们必须先删除文件，然后再重新创建。通常这不是问题，因为大多数游戏的存档数据都相当简单。如果你正在开发一款大型复杂游戏（例如 RPG），并且有大量数据，那么游戏当然可能支持多个存档文件，并且你会在游戏中内置一个微型文件管理器。但是



我们还在摸索阶段，所以采用简单的方法来实现功能。我们使用 FileExists() 和 DeleteFile() 方法来删除旧的存档文件：

```
const string filename = directory + "\\savegame.dat";
if (storage.FileExists(filename)) {
    storage.DeleteFile(filename);
}
```

现在我们准备创建一个新的存档文件并向其中写入数据。这是通过 IsolatedStorageFileStream() 类完成的：

```
var fstream = new IsolatedStorageFileStream(
    filename, FileMode.CreateNew, storage);
```

FileMode 枚举包含以下值：

- CreateNew = 1
- Create = 2
- Open = 3
- OpenOrCreate = 4
- Truncate = 5
- Append = 6

### 使用序列化向文件写入数据

虽然可以创建任何类型的数据文件，但 XML 非常易于使用，并且只需几行代码就可以将整个类或结构体变量（包含游戏数据）写入文件。如果你只想向文件写入二进制或文本数据，那也可以，但使用序列化要简单得多！以下是本示例中可使用的简单结构：

```
public struct SaveGameData
{
    public string Name;
    public int Score;
}
```

创建一个新的 SaveGameData 变量，并将两个属性填充为数据。这就是你将在属性中存储实际游戏数据的地方，以便在以后加载存档文件时将游戏恢复到此游戏状态：

```
savedata = new SaveGameData();
savedata.Name = "John Doe";
savedata.Score = rand.Next(500, 5000);
```

现在，要将数据写入文件，我们需要创建一个 XmlSerializer 对象，然后将序列化后的对象写入文件：

```
XmlSerializer serializer = new XmlSerializer(typeof(SaveGameData));
serializer.Serialize(fstream, savedata);
```

此时，文件已创建，并且 savedata 结构体变量中包含的数据已写入其中。

### 加载数据文件

加载序列化的 XML 文件与写入过程非常相似。当然，如果更适合你的需求，你可以读取简单的文本或二进制文件并解析数据，但我使用序列化和 XML，因为它非常简单，而且很可能是大多数游戏开发者处理 WP7 存档数据的方法。将创建相同的存储对象，但我们不需要任何创建目录或删除现有文件的代码（显然），因此加载存档文件的代码要简单得多：

```
var storage = IsolatedStorageFile.GetUserStoreForApplication();
```

同样，IsolatedStorageFileStream 对象的创建方式也相同：

```
var fstream = new IsolatedStorageFileStream(
    filename, FileMode.CreateNew, storage);
```

创建 fstream 文件对象变量的第二种方法：在 using 语句中创建对象，然后在括号代码块中添加使用该对象的代码：

```
using (var fstream = new IsolatedStorageFileStream(
    filename, FileMode.Open, storage) ) { }
```

XmlSerializer 对象的创建方式也类似：

```
XmlSerializer serializer = new XmlSerializer(typeof(SaveGameData));
```

唯一的真正区别是调用 Deserialize() 而不是 Serialize()，并且该方法将我们的存档数据作为对象返回：

```
data = (SaveGameData)serializer.Deserialize(fstream);
```

出于好奇，以下是我们代码创建的 XML 文件的样子。如果你要序列化更复杂的数据类型（例如 Vector4），那么该类或结构体中的参数将成为 XML 结构中的子项。

```
<?xml version="1.0"?>
<SaveGameData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
<Name>John Doe</Name>
<Score>1245</Score>
</SaveGameData>
```

### 创建存储演示示例

我们将介绍一个完整的程序，演示如何根据一些基本的用户输入将数据保存到存档文件，然后再次加载它。两个按钮是使用我们熟悉的 Button 类（继承自 Sprite）创建和显示的。该类需要一个名为 button.png 的位图文件，因此请确保它存在于内容项目中。

为了验证示例是否正常工作，我们将运行程序，保存数据，关闭程序，然后再次运行它并选择加载选项，以查看数据是否仍然存在。因此，示例应仅在用户选择时才读取和写入数据，而不是自动读写。当使用模拟器时，退出程序仍会将其保留在内存中，但关闭模拟器将擦除程序和数据文件的所有痕迹。

> 关闭 WP7 模拟器将擦除存储内存，包括我们在此示例中创建的数据文件，以及之前从 Visual Studio 加载的任何程序。但是，关闭程序并重新运行它将显示一个完好的文件系统。这是因为模拟器在运行时会创建一个新的模拟状态系统，而该系统在关闭时不会保存。

图 19.2 显示了存储演示程序的输出。

图 19.2 存储演示示例展示了如何读取和写入数据。

![](img/d41fcfb94f02022f7416ccf67661ae3f_284_0.png)

### Button 类

为了清晰起见，清单 19.1 显示了 Button 类的源代码。
我们之前见过这段代码，但它是存储演示所必需的，因此为了清晰起见再次包含。

### 清单 19.1 Button 类的源代码

```
public class Button : Sprite
{
    public string text;
    private SpriteFont p_spriteBatch;
    private SpriteFont p_font;

    public Button(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font)
    : base(content, spriteBatch)
    {
        p_spriteBatch = spriteBatch;
        p_font = font;
        Load("button");
        text = "";
        color = Color.LightGreen;
    }

    public void Draw()
    {
        BaseDraw();
        Vector2 size = p_font.MeasureString(text);
        Vector2 pos = position;
        pos.X -= size.X / 2;
        pos.Y -= size.Y / 2;
        p_spriteBatch.DrawString(p_font, text, pos, color);
    }

    public bool Tapped(Vector2 pos)
    {
        Rectangle rect = new Rectangle((int)pos.X, (int)pos.Y, 1, 1);
        return Boundary().Intersects(rect);
    }
}
```

### 存储演示源代码

这里在清单 19.2 中，我们有存储演示程序的源代码，以及
SaveGameData 类的定义。

### 清单 19.2 存储演示程序的源代码

```
public struct SaveGameData
{
    public string Name;
    public int Score;
}

public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    SpriteFont font;
    Random rand;
    TouchLocation oldTouch;
    Button[] buttons;
    int current = 1;
    bool loaded = false;

    SaveGameData savedata;
    const string directory = "StorageDemo";
    const string filename = directory + "\\savegame.dat";

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
        rand = new Random();
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        //create save button
        buttons = new Button[2];
        buttons[0] = new Button(Content, spriteBatch, font);
        buttons[0].text = "Save";
        buttons[0].position = new Vector2(100, 100);

        //create load button
        buttons[1] = new Button(Content, spriteBatch, font);
        buttons[1].text = "Load";
        buttons[1].position = new Vector2(300, 100);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
            this.Exit();

        //get state of touch input
        TouchCollection touchInput = TouchPanel.GetState();
        if (touchInput.Count > 0)
        {
            TouchLocation touch = touchInput[0];
            if (touch.State == TouchLocationState.Pressed)
{



```csharp
current = -1;
int n = 0;
foreach (Button b in buttons)
{
    int x = (int)touch.Position.X;
    int y = (int)touch.Position.Y;
    if (b.Boundary().Contains(x, y))
    {
        current = n;
        break;
    }
    n++;
}
oldTouch = touch;
}

if (current == 0)
{
    savedata = new SaveGameData();
    savedata.Name = "John Doe";
    savedata.Score = rand.Next(500, 5000);
    SaveData(savedata);
    loaded = false;
    current = -1;
}
else if (current == 1)
{
    savedata = LoadData();
    loaded = true;
    current = -1;
}

base.Update(gameTime);
}

protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin(SpriteSortMode.FrontToBack,
        BlendState.AlphaBlend);
    print(0, 0, "Storage Demo", Color.White);
    foreach (Button b in buttons)
        b.Draw();

    if (loaded)
    {
        print(100, 200, "Loaded data:\n\n" +
            "Name: " + savedata.Name + "\n" +
            "Score: " + savedata.Score.ToString() + "\n",
            Color.White);
    }
    spriteBatch.End();
    base.Draw(gameTime);
}
```

```csharp
void print(int x, int y, string text, Color color)
{
    var pos = new Vector2((float)x, (float)y);
    spriteBatch.DrawString(font, text, pos, color);
}
```

```csharp
private void SaveData(SaveGameData data)
{
    var storage = IsolatedStorageFile.GetUserStoreForApplication();

    //create directory for data
    if (!storage.DirectoryExists(directory))
        storage.CreateDirectory(directory);

    //delete any existing file
    if (storage.FileExists(filename))
        storage.DeleteFile(filename);

    //create new savegame file
    using (var fstream = new IsolatedStorageFileStream(filename,
        FileMode.CreateNew, storage))
    {
        XmlSerializer serializer = new XmlSerializer(
            typeof(SaveGameData));
        serializer.Serialize(fstream, data);
    }
}
```

```csharp
private SaveGameData LoadData()
{
    SaveGameData data;

    var storage = IsolatedStorageFile.GetUserStoreForApplication();
    using (var fstream = new IsolatedStorageFileStream(filename,
        FileMode.Open, storage))
    {
        XmlSerializer serializer = new XmlSerializer(
            typeof(SaveGameData));
        data = (SaveGameData)serializer.Deserialize(fstream);
    }

    return data;
}
```

## 摘要

我们现在有能力创建存档文件并再次加载它！这大大增强了游戏的可重玩性，否则游戏每次运行时都会显得像是刚刚安装过一样。使用此功能来存储游戏设置、玩家名称和高分列表，以及生成的游戏关卡和游戏下次需要记住的任何其他内容。

## 问答

Q. 是否可以使用文件 I/O 代码和独立存储来读取自定义工具创建的游戏关卡的二进制数据，并在 WP7 游戏中绘制该关卡？

A. 是的，我们可以读取和解释二进制数据，但如果关卡需要位图资源（通常情况都是如此），那可能是一个难以解决的问题。不过，数据是可以读取的。你可能需要研究编辑器工具使用的数据文件格式，才能在 XNA 中读取它。

Q. 独立存储是否可用于存储自定义 WP7 游戏关卡编辑器使用的数据，从而让用户可以直接在手机上编辑自己的游戏关卡？

A. 是的，可以！

## 研讨会

### 测验

- 1. 作为引用添加到项目中的 XML 库的名称是什么？
- 2. 用于访问独立存储空间的类的名称是什么？
- 3. 返回当前应用程序独立存储空间的方法是什么？

### 答案

- 1. System.XML.Serialization
- 2. IsolatedStorageFile
- 3. GetUserStoreForApplication()

### 练习

使用本章介绍的文件 I/O 代码创建一个可与任何游戏项目一起使用的高分列表。将所有代码放入一个名为 HighScoreList 的类中，并在创建对象时自动获取当前的高分列表。添加方法来更改或替换列表中的任何项目，并将其保存回独立存储。然后你可以在未来的 WP7 游戏中使用这个类。

## 本页故意留空

## 创建图形用户界面

### 本小时你将学到：

- 创建 GUI 控件
- Sprite 类改进
- GUI 基类：Control
- 标签控件
- 按钮控件
- 水平滑块控件
- 垂直滑块控件
- 演示 GUI 控件

本小时终于要探讨一个我们已经绕了很多小时但尚未认真对待的主题——图形用户界面编程！图形用户界面（或 GUI）是一组显示在屏幕上且可交互的控件系统，允许用户与程序进行交互。在过去的几个小时里，我们已经相当频繁地使用 Button 类了，尽管其功能简单，但它非常有用。在本小时里，我们将这个简单的 GUI 控件示例提升到一个新水平，创建真正可自定义的 GUI 组件——一个按钮控件、一个标签控件和一个滑块控件。这些是更复杂 GUI 控件（如列表框或下拉组合框）的基础，可以使用我们将要开发的这些基础组件，花一点时间和精力来开发。本小时不涉及 GUI 设计理论，只介绍在触摸屏环境中必不可少的几种常用 GUI 控件的开发。

### 创建 GUI 控件

图形用户界面（GUI）对游戏的成功至关重要，即使这仅仅意味着在屏幕上使用用户可以点击的标签和按钮。

### Sprite 类改进

### 亲自尝试

### 修改 Sprite 类

为了使 GUI 控件更有效，需要对 Sprite 类进行一些小的调整。

- 1. 我们需要将 p_content 和 p_spriteBatch 的定义从 private 改为 protected，以便继承自 Sprite 的类可以访问它们。这样，我们就可以在不为每个子类创建新引用变量的情况下加载资源和绘制。打开 Sprite 类并进行更改：

  protected ContentManager p_content;
  protected SpriteBatch p_spriteBatch;

- 2. 为了确保尽管过去对该类进行了更改，我们仍然在同一页面上，这里是 Load() 方法。忽略后续更改，只需注意当前版本，它显示大小和原点属性已移出 try 块：

  ```csharp
  public virtual bool Load(string assetName)
  {
      try
      {
          image = p_content.Load<Texture2D>(assetName);
      }
      catch (Exception) { return false; }
      size = new Vector2(image.Width, image.Height);
      origin = new Vector2(image.Width / 2, image.Height / 2);
      return true;
  }
  ```

- 3. 向 Draw() 方法添加一行错误处理代码，以防止图像为 null 时程序崩溃。这是一种常见的验证。由于我们的 GUI 控件将以有趣的方式使用一些图像，我们只想确保任何未正确加载的图像不会导致程序崩溃——相反，它只是不会显示。

```csharp
public virtual void Draw()
{
    if (!visible) return;
    if (image == null) return;
    ...
}
```

### GUI 基类：Control

所有 GUI 类都将出于方便起见放在 GUI.cs 源代码文件中。在该文件中，类将被包装在 GameLibrary 命名空间内（与 Sprite 和 Animation 使用的相同命名空间）。

```csharp
namespace GameLibrary
{
    ...
}
```

基础 GUI 类称为 Control，主要用于创建对游戏中使用的 ContentManager、SpriteBatch 和 SpriteFont 对象的引用——GUI 都需要这些对象。Control 继承自 Sprite，因此它为 GUI 控件（声明为 Control 的子类）提供了 Sprite 的所有功能，包括加载和绘制。方法被声明为 virtual 或 override，以便在每个子类中使用和重写。基础类当然可以提供更多服务，例如触摸输入，但开发过程中发现，大部分代码必须位于每个单独的类中。清单 20.1 包含 Control 类的源代码。

### 清单 20.1 Control 类的源代码

```csharp
public abstract class Control : Sprite
{
    protected SpriteFont p_font;

    public Control(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font)
        : base(content, spriteBatch)
    {
        p_font = font;
    }

    public override bool Load(string filename)
    {
        return base.Load(filename);
    }

    public virtual void Update(TouchLocation touch)
    {
    }

    public override void Draw()
```



{ base.Draw(); }

### 标签控件

标签（Label）是 GUI 控件中最基本的一种，其简单任务是在屏幕上显示一条文本消息。这比乍看之下更为重要，因为标签控件可以移动到屏幕上的任何位置，而不会影响主程序对 Label.Draw() 的调用。这个 Label 类相当基础，为文本和阴影提供了可自定义颜色属性的阴影功能。本节稍后的示例项目中将使用两个标签。清单 20.2 包含了 Label 类的源代码。

### 清单 20.2 标签类的源代码

```csharp
public class Label : Control
{
    public string text;
    public Color shadowColor;
    public Color textColor;
    public bool UseShadow;

    public Label(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font)
    : base(content, spriteBatch, font)
    {
        text = "";
        color = Color.White;
        textColor = Color.White;
        shadowColor = Color.Black;
        UseShadow = true;
    }

    public override void Update(TouchLocation touch)
    {
        base.Update(touch);
    }

    public override void Draw()
    {
        if (UseShadow)
        {
            P_spriteBatch.DrawString(p_font, text,
                new Vector2(position.X - 2, position.Y - 2), shadowColor);
        }
        P_spriteBatch.DrawString(p_font, text, position, textColor);
    }

    public Vector2 TextSize()
    {
        return p_font.MeasureString(text);
    }
}
```

### 按钮控件

按钮是基础 GUI 系统中第二种最常见的控件类型。我们的 Button 类将加载一个名为 button.png 的 64x64 位图文件（该文件必须位于内容项目中）。此举的好处在于，你可以用自己的图像替换它。由于该类的工作方式，我建议使用尺寸相同但带有您自己“皮肤”主题的图像。本节示例中使用的按钮是一个带有白色轮廓的灰色方框。按钮控件的一个重要功能是显示文本并响应用户点击事件。我们的 Button 更进一步，允许独立更改其背景和文本颜色，以实现自定义外观。清单 20.3 包含了 Button 类的源代码。

### 清单 20.3 按钮类的源代码

```csharp
public class Button : Control
{
    public string text;
    public Color shadowColor;
    public Color textColor;
    public bool UseShadow;
    public bool Tapped;

    public Button(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font)
        : base(content, spriteBatch, font)
    {
        text = "";
        color = Color.White;
        textColor = Color.White;
        shadowColor = Color.Black;
        UseShadow = true;
        Load("button");
    }

    public override void Update(TouchLocation touch)
    {
        base.Update(touch);

        Tapped = false;
        if (touch.State == TouchLocationState.Pressed)
        {
            Rectangle rect = Boundary();
            Vector2 pos = touch.Position;
            Point point = new Point((int)pos.X, (int)pos.Y);
            if (rect.Contains(point))
            {
                Tapped = true;
            }
        }
    }

    public override void Draw()
    {
        base.Draw();

        Vector2 size = TextSize();
        Vector2 pos = new Vector2(position.X + 2, position.Y + 2);
        Vector2 pivot = new Vector2(size.X / 2, size.Y / 2);
        p_SpriteBatch.DrawString(p_font, text, position, shadowColor,
            0.0f, pivot, 1.0f, SpriteEffects.None, zindex);
        p_SpriteBatch.DrawString(p_font, text, pos, textColor,
            1.0f, SpriteEffects.None, zindex);
    }

    public Vector2 TextSize()
    {
        return p_font.MeasureString(text);
    }
}
```

### 水平滑块控件

滑块控件使用户能够直接调整设置或控制游戏的某些方面，类似于屏幕上可移动的滑动杠杆。滑块有两种类型：水平和垂直。虽然可以使用一个通用类来处理两种滑块方向，但这会增加更多编码工作，因此将它们分离为 HSlider 和 VSlider 控件更为有效。与标签和按钮相比，这绝对是一种复杂的控件类型。HSlider 加载三张图像，因此这些位图文件必须全部位于内容项目中，以便 GUI 代码正常运行：

- hslider_bar.png
- hslider_end.png
- button.png

请记住，在使用这些 GUI 控件创建自己的游戏时，您可以按照自己的喜好对控件进行皮肤设置。滑块按钮根本不必是圆形！它可以是任何形状，包括自定义图像或一条龙的图片——这都无所谓，由您决定！

左右端图像是共享的，因此如果您为控件创建自定义皮肤，请确保端图像可以互换。中间部分是一条宽度为 1 像素的线，缩放到控件的宽度（通过 HSlider.Limit 属性设置）。如果限制为 100，则宽度为 1 像素的图像将被缩放 100 倍以到达边缘！缩放以及其他属性都从 Control 中嵌入的 Base Sprite 类借用，并由 HSlider 继承。错误处理不多，因此如果您尝试将 Limit 设置为负数，它将无法正常工作或会崩溃。清单 20.4 包含了 HSlider 类的源代码。

### 清单 20.4 HSlider 类的源代码

```csharp
public class HSlider : Control
{
    public bool Moving;
    public Vector2 start;
    public int p_value;
    private int p_limit;
    Sprite spriteLeftEnd, spriteRightEnd, spBar;

    public HSlider(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font)
        : base(content, spriteBatch, font)
    {
        scale = 1.0f;
        start = Vector2.Zero;

        Load("slider_tab");

        spriteLeftEnd = new Sprite(content, spriteBatch);
        spriteLeftEnd.Load("hslider_end");
        spriteLeftEnd.Origin = new Vector2(0, 16);

        spriteRightEnd = new Sprite(content, spriteBatch);
        spriteRightEnd.Load("hslider_end");
        spriteRightEnd.Origin = new Vector2(0, 16);

        spBar = new Sprite(content, spriteBatch);
        spBar.Load("hslider_bar");
        spBar.Origin = new Vector2(0, 16);
        Limit = 100;
    }

    public int Value
    {
        get { return p_value; }
        set
        {
            p_value = value;
            if (p_value < 0) p_value = 0;
            if (p_value > p_limit) p_value = p_limit;
            position.X = start.X + p_value;
        }
    }

    public int Limit
    {
        get { return p_limit; }
        set
        {
            p_limit = value;
            spBar.scaleY = new Vector2((float)
                (p_limit + this.image.Width + 1), 1.0f);
        }
    }

    public override void Update(TouchLocation touch)
    {
        base.Update(touch);

        Moving = false;

        if (touch.State == TouchLocationState.Moved)
        {
            Rectangle rect = Boundary();
            Point point = new Point((int)touch.Position.X,
                (int)touch.Position.Y);
            if (rect.Contains(point))
            {
                Vector2 relative = Vector2.Zero;
                relative.X = touch.Position.X - position.X;
                position.X += relative.X;
                Value = (int)position.X - start.X;
                if (position.X < start.X)
                    position.X = start.X;
                else if (position.X > p_limit)
                    position.X = relative.X;
            }
            Moving = true;
        }
    }

    public override void Draw()
    {
        //draw ends
        spriteLeftEnd.position = new Vector2(start.X - 16, start.Y);
        spriteLeftEnd.color = this.color;
        spriteLeftEnd.Draw();
        spriteRightEnd.position = new Vector2(start.X + 16 + p_limit, start.Y);
        spriteRightEnd.color = this.color;
        spriteRightEnd.Draw();

        //draw middle bar
        spBar.position = new Vector2(start.X - 16, start.Y);
        spBar.color = this.color;
        spBar.Draw();

        //draw sliding circle
        base.Draw();

        //draw value text
        Vector2 size = p_font.MeasureString(p_value.ToString());
        p_spriteBatch.DrawString(p_font, p_value.ToString(), position,
            Color.Black, 0.0f, new Vector2(size.X / 2, size.Y / 2), 0.6f,
            SpriteEffects.None, 1.0f);
    }

    public void SetStartPosition(Vector2 pos)
    {
        position = pos;
        start = pos;
    }
}
```





### 垂直滑块控件

垂直滑块控件（即 VSlider）与 HSlider 具有完全相同的功能，但计算在垂直方向上偏移了 90 度。因此，HSlider 功能中使用的所有“X”属性在 VSlider 中都变为“Y”属性，以便其正常工作。以下是控件所需的位图（注意 button.png 是共享的）：

- vslider_bar.png
- vslider_end.png
- button.png

清单 20.5 包含了 VSlider 类的源代码。

### 清单 20.5 VSlider 类的源代码

```
public class VSlider : Control
{
    public bool MouseOver;
    public Vector2 start;
    private int p_value;
    private int p_limit;
    Sprite spTopEnd, spBottomEnd, spBar;

    public VSlider(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font) : base(content, spriteBatch, font)
    {
        scale = 1.0f;
        start = Vector2.Zero;
        Load("slider_tab");

        spTopEnd = new Sprite(content, spriteBatch);
        spTopEnd.Load("vslider_end");
        spTopEnd.origin = new Vector2(16, 9);

        spBottomEnd = new Sprite(content, spriteBatch);
        spBottomEnd.Load("vslider_end");
        spBottomEnd.origin = new Vector2(16, 0);

        spBar = new Sprite(content, spriteBatch);
        spBar.Load("vslider_bar");
        spBar.origin = new Vector2(16, 0);
        Limit = 100;
    }

    public int Value
    {
        get { return p_value; }
        set
        {
            p_value = value;
            if (p_value < 0) p_value = 0;
            if (p_value > p_limit) p_value = p_limit;
            position.Y = start.Y + p_value;
        }
    }

    public int Limit
    {
        get { return p_limit; }
        set
        {
            p_limit = value;
            spBar.scaleV = new Vector2(1.0f, (float)
                (p_limit + this.image.Height / 2));
        }
    }

    public override void Update(TouchLocation touch)
    {
        base.Update(touch);

        Moving = false;

        if (touch.State == TouchLocationState.Moved)
        {
            Rectangle rect = Boundary();
            Point point = new Point((int)touch.Position.X,
                (int)touch.Position.Y);
            if (rect.Contains(point))
            {
                Vector2 relative = Vector2.Zero;
                relative.Y = touch.Position.Y - position.Y;
                position.Y += relative.Y;
                Value = (int)(position.Y - start.Y);

                if (position.Y < start.Y)
                    position.Y = start.Y;
                else if (p_value > p_limit)
                    position.Y -= relative.Y;

                Moving = true;
            }
        }
    }

    public override void Draw()
    {
        //draw ends
        spTopEnd.position = new Vector2(start.X, start.Y - 16);
        spTopEnd.color = this.color;
        spTopEnd.Draw();

        spBottomEnd.position = new Vector2(start.X, start.Y + 16 + p_limit);
        spBottomEnd.color = this.color;
        spBottomEnd.Draw();

        //draw middle bar
        spBar.position = new Vector2(start.X, start.Y - 16);
        spBar.color = this.color;
        spBar.Draw();

        //draw sliding circle
        base.Draw();

        //draw value text
        Vector2 size = p_font.MeasureString(p_value.ToString());
        p_spriteBatch.DrawString(p_font, p_value.ToString(), position,
            Color.Black, 0.0f, new Vector2(size.X / 2, size.Y / 2), 0.6f,
            SpriteEffects.None, zindex);
    }

    public void SetStartPosition(Vector2 pos)
    {
        position = pos;
        start = pos;
    }
}
```

### 演示 GUI 控件

GUI 演示或使用 GUI 控件的游戏的初始化代码，始终比更新和绘制控件的处理代码要复杂得多且代码量更大，因为创建和自定义一个外观美观、交互性强的 GUI 涉及大量属性。本节的示例演示了带有标签、按钮、水平滑块和垂直滑块的 GUI，功能相当完善，如图 20.1 所示。GUI 演示程序的源代码见清单 20.6。

![](img/d41fcfb94f02022f7416ccf67661ae3f_301_0.png)

**图 20.1** 该示例演示了标签、按钮和滑块。

左侧是一个用于调整背景颜色的垂直滑块。为什么？只是为了展示滑块能正常工作并做一些有趣的事情。在游戏中，VSlider 可能用于调整投石机或火炮的力量级别。事实上，这些控件的用途取决于游戏设计师，仅由程序员（或团队）实现。右侧有三个标有“红色”、“绿色”和“蓝色”的按钮。每个按钮旁边都有一个滑块。

单击按钮会将颜色分量更改为 0 到 255 之间的随机值，并自动将滑块移动到该位置。滑块也可以手动移动，这反过来会更改按钮的颜色以反映该颜色分量的变化。所有这些颜色操作的最终结果体现在屏幕右下角那个不起眼的“退出”按钮中。请注意，HSlider 和 VSlider 的 Limit 属性会更改其整体大小并定义滑动按钮的范围。三个颜色滑块的范围是 0 到 255，而较小的垂直滑块的范围是 0 到 100。

### 清单 20.6 GUI 演示程序的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    SpriteFont oldFont;
    Random rand;
    TouchLocation oldTouch;

    Label lblTitle, lblColor;
    Button[] buttons;
    HSlider[] hsliders;
    VSlider[] vsliders;
    Color bcolor;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
        rand = new Random();
        bcolor = Color.CornflowerBlue;
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        lblTitle = new Label(Content, spriteBatch, font);
        lblTitle.text = "Graphical User Interface Demo";
        lblTitle.position = new Vector2(400 - lblTitle.TextSize().X / 2, 0);

        //create buttons
        buttons[0] = new Button(Content, spriteBatch, font);
        buttons[0].text = " RED ";
        buttons[0].position = new Vector2(400, 150);
        buttons[0].textColor = Color.Red;
        buttons[0].color = Color.DarkRed;
        buttons[0].scaleEV = new Vector2(1.5f, 1.0f);

        buttons[1] = new Button(Content, spriteBatch, font);
        buttons[1].text = "GREEN";
        buttons[1].position = new Vector2(400, 230);
        buttons[1].textColor = Color.Green;
        buttons[1].color = Color.DarkGreen;
        buttons[1].scaleEV = new Vector2(1.5f, 1.0f);

        buttons[2] = new Button(Content, spriteBatch, font);
        buttons[2].text = "BLUE";
        buttons[2].position = new Vector2(400, 310);
        buttons[2].textColor = Color.Cyan;
        buttons[2].color = Color.DarkCyan;
        buttons[2].scaleEV = new Vector2(1.5f, 1.0f);

        buttons[3] = new Button(Content, spriteBatch, font);
        buttons[3].text = "Exit";
        buttons[3].position = new Vector2(750, 450);
        buttons[3].scaleEV = new Vector2(1.2f, 0.8f);

        //create horizontal sliders for color editing
        hsliders[0] = new HSlider(Content, spriteBatch, font);
        hsliders[0].SetStartPosition(new Vector2(500, 150));
        hsliders[0].color = Color.Red;
        hsliders[0].limit = 255;

        hsliders[1] = new HSlider(Content, spriteBatch, font);
        hsliders[1].SetStartPosition(new Vector2(500, 230));
        hsliders[1].color = Color.LightGreen;
        hsliders[1].limit = 255;

        hsliders[2] = new HSlider(Content, spriteBatch, font);
        hsliders[2].SetStartPosition(new Vector2(500, 310));
        hsliders[2].color = Color.Cyan;
        hsliders[2].limit = 255;

        //create vertical slider for bg color editing
        vslider = new VSlider(Content, spriteBatch, font);
        vslider.SetStartPosition(new Vector2(140, 170));
        vslider.color = Color.Yellow;
        vslider.Limit = 100;

        //create label for slider
        lblColor = new Label(Content, spriteBatch, font);
        lblColor.text = "Background Color";
    }
}
```



```csharp
lblColor.position = new Vector2( 140 - lblColor.TextSize().X/2,
100);
}
```

```csharp
protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
        ButtonState.Pressed)
        this.Exit();

    TouchCollection touchInput = TouchPanel.GetState();
    if (touchInput.Count > 0)
    {
        TouchLocation touch = touchInput[0];
        oldTouch = touch;

        lblTitle.Update(touch);
        UpdateSliders(touch);
        UpdateButtons(touch);
        wiselib.Update(touch);
        lblColor.Update(touch);
    }

    base.Update(gameTime);
}
```

```csharp
void UpdateButtons(TouchLocation touch)
{
    //update buttons
    for (int n = 1; n < buttons.Length; n++)
    {
        buttons[n].Update(touch);
        if (buttons[n].Tapped) tapped = n;
    }

    //was a button tapped?
    int c = rand.Next(256);
    switch (tapped)
    {
        case 0:
            buttons[0].color = new Color(c, 0, 0);
            hsliders[0].Value = c;
            break;
        case 1:
            buttons[1].color = new Color(0, c, 0);
            hsliders[1].Value = c;
            break;
        case 2:
            buttons[2].color = new Color(0, 0, c);
            hsliders[2].Value = c;
            break;
        case 3:
            this.Exit();
            break;
    }
}
}
```

```csharp
void UpdateSliders(TouchLocation touch)
{
    //update horizontal sliders
    int moving = -1;
    for (int n = 0; n < hsliders.Length; n++)
    {
        hsliders[n].Update(touch);
        if (hsliders[n].Moving) moving = n;
    }

    switch(moving)
    {
        case 0:
            buttons[0].color = new Color(hsliders[0].Value, 0, 0);
            break;
        case 1:
            buttons[1].color = new Color(0, hsliders[1].Value, 0);
            break;
        case 2:
            buttons[2].color = new Color(0, 0, hsliders[2].Value);
            break;
    }

    //colorize Exit button based on colors
    buttons[3].Color = new Color(hsliders[0].Value,
        hsliders[1].Value, hsliders[2].Value);

    //update vertical slider
    if (vslider.Moving)
    {
        bgcolor = Color.CornflowerBlue;
        bgcolor.R = (byte)vslider.Value;
        bgcolor.G = (byte)vslider.Value;
        bgcolor.B = (byte)vslider.Value;
    }
}
```

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(bgcolor);
    spriteBatch.Begin(SpriteSortMode.Deferred,
        BlendState.AlphaBlend);

    lblTitle.Draw();

    foreach (Button b in buttons)
        b.Draw();

    foreach (HSlider hs in hsliders)
        hs.Draw();

    vslider.Draw();
    lblColor.Draw();

    spriteBatch.End();
    base.Draw(gameTime);
}
```

```csharp
void print(int x, int y, string text, Color color)
{
    var pos = new Vector2((float)x, (float)y);
    spriteBatch.DrawString(font, text, pos, color);
}
```

## 摘要

本小时为我们的WP7编程能力添加了一些极其重要的新概念，现在包括图形用户界面控件编程。仅这一主题通常就需要三A游戏工作室中一名或多名全职专家，GUI程序员通常供不应求，因为这是一项不易共享的习得技能，而且需求随每款游戏而变化，要求GUI程序员为设计师提出创造性的GUI解决方案。本小时介绍的四个GUI控件暂时应能满足我们的需求，但还有更多可能性！

## 问答

Q. 似乎需要大量初始化代码才能让GUI正常工作。有更好的方法吗？

A. 可以将GUI控件设置存储在配置文件或脚本文件中，读取并用于在游戏中创建GUI控件。要实现这一点，所有控件都应添加到一个List中（作为一种Sprite组）。

Q. 如果设置太多，无法在一屏GUI控件中容纳，你有什么建议？

A. 使用带有“上一页”(Prev)和“下一页”(Next)按钮的“选项卡”系统，循环浏览各种GUI控件屏幕。

## 研讨会

### 测验

- 1. 基础GUI类的名称是什么？
- 2. 处理绘制文本的GUI类名称是什么？
- 3. 滑动的GUI类名称是什么？

### 答案

- 1. Control
- 2. Label
- 3. HSlider 和 VSlider

### 练习

Button控件可用于创建选项列表，从多个选项中选择一个并以不同方式高亮显示，以反映它是当前选项。在游戏设置屏幕中，如果仅用于以真/假方式选择两个选项之一，这将非常有帮助。看看你能否创建一个实验性的可选列表，它不必是唯一的GUI控件，只是功能_可能_被放入可重用类的一个示例。演示如何选择选项组中的一个按钮会取消选择其他按钮。通过缩放按钮并将它们堆叠排列，可以创建一个原始的列表框/组合框样式控件。

## 本页故意留空

## 第21小时

## 有限状态游戏性

本小时你将学到：

- 有限状态游戏性
- 有限状态理论
- 状态驱动的游戏实体行为
- 自适应状态：基础 A.I.
- 测试游戏状态

本小时着手开发一个示例游戏的第一阶段，该游戏将演示本书至今所涵盖的所有概念。游戏的第一阶段将根据当前状态开发和显示游戏屏幕，以及游戏对象的早期基于状态的行为。这款游戏对我们一直使用的太空主题颇具趣味。将会有一个黑洞，游戏性将围绕它展开——简直是字面意义上的！

### 有限状态游戏性理论

有限状态是指具有有限数量可能值的条件。人的年龄是一个从0到大约80的有限状态值范围，没有例外。为确保年龄不超出界限，必须使用实际限制，而不仅仅是最常见的限制。因此，年龄实际上应该是0到120，因为即使在今天，仍然有少数出生于十九世纪的人活着。让我们学习有限状态理论，然后编写一些示例代码，看看它在游戏中工作得如何。

### 有限状态理论

汽车的速度是一个从0到大约100的有限状态范围。但如果我们面对的是一辆跑车呢？在这种情况下，速度可能达到200或更高（布加迪Veyron的最高时速为260，但售价百万美元）。那么，那些时速可超过300英里的顶级燃料拖拉机呢？正如你所见，范围不容易确定，因为规则总有例外，对我们的假设提出挑战。甚至还有陆地速度记录汽车可以比这些数字更快。因此，我们必须做的是缩小用有限状态变量描述的对象范围。例如，我们可以将范围限制在成本低于40,000美元的消费者乘用车上，从而得出0到120的安全范围（作为合理的上限）。

有限状态不必是数字，甚至不必完全由整数组成。我们可以处理非常小的数字的有限状态变量，例如计算机芯片的线宽，以米的十亿分之一（纳米）为单位，甚至是非数字状态。考虑一个灯开关。它要么开，要么关。没有中间值，因为将开关保持在中间位置仍会导致灯要么开要么关。在两态开关中，没有“有点开”或“有点关”。

枚举也可用于描述对象的可能状态。例如，杂货店中食品的状况可能有以下值：新鲜、良好、陈旧或变质。商店员工的工作是跟踪其食品的状态。通常，当比如说香蕉的状态从新鲜变为良好时，价格会打折。当状态从良好降级为陈旧时，价格会进一步降低，也许再放一天，如果仍未售出，则会被丢弃。

我们人类整天都在对项目进行分类。这是我们大脑工作的一种非常重要的方式。当我们遇到新事物时会感到惊讶，这可能带来情感上的兴奋或好奇！你是否注意到，当你发现新事物时，你常常会感觉自己又像个孩子了？对孩子来说，世界上的几乎每天都是新体验，这正是童年对大多数人来说如此有趣的原因（其他条件相同）。当发现新事物或奇怪事物时，我们首先要做的就是尝试对其进行分类。“嘿，看，是一只鸟！不，是一架飞机！不，是超人！”对许多人来说，在深林中狩猎是一项令人兴奋的运动，因为他们永远不知道在树林里会遇到什么。生物学家常常因为发现新物种并尝试对其分类的兴奋而被该领域吸引。人类学（研究古代人类遗骸）及其相关领域考古学（研究其文明）也可以说是如此。我出于同样的原因被计算机科学吸引：代码常常会产生完全意外的结果，我发现这很令人兴奋。确实，所有科学都涉及该领域根源上的发现，因此天生好奇的人就是那些喜欢对新事物进行分类的意外挑战的人。





### 状态驱动的游戏实体行为

教计算机识别新事物并对其进行分类，是当今人工智能研究领域中处于高度关注的工作方向之一。本节我们将仅探讨大规模游戏状态，但这里具备为游戏实体（示例游戏中由 Sprite 对象表示）赋予行为的潜力。这些行为在 Animation 类中已有所探讨，但该类主要旨在支持带有特效的绘制，例如旋转和 Alpha 淡入淡出。OrbitalMovement 类实际上是一个作为 Animation 子类封装的行为，因此我们可能会在游戏中再次使用该类。游戏实体的状态可以按简单的导航进行分类——选择方向和速度并移动，或以特定速度朝目标位置移动。可以添加一些决策逻辑，使实体跟随或逃离另一个实体。这些都是可以编程到可重用类中的行为，这会让游戏具有更多“脚本化”特质，而非“硬编码”特质，后者往往缺乏灵活性。

“状态”可以使用简单的数字变量在逻辑中设置和使用，其中状态是 0 到 100 之间的离散值，每个数字代表实体的不同行为。状态值可用作查找索引，用于游戏中所有实体可用的行为枚举。例如：

- IDLE = 0
- RANDOM = 1
- CHASING = 2
- FLEEING = 3
- SHADOWING = 4
- HIDING = 5

这些属性都可以编码为枚举，以便实体的行为由用作索引的简单整数变量决定。

### 自适应状态：初步人工智能

使用状态变量和枚举状态值可被视为一种简单的智能形式，但复杂系统由简单的项目和决定其交互方式的规则组成。考虑一下：一个仅具有反应性行为的蚁群，如何在没有引导智能指挥的情况下，完成从附近灌木中剥离食物的任务？有人可能会将它们简单的行为集体视为一种蜂群智能。激怒一只蚂蚁使其死亡，会释放出信息素，导致附近所有蚂蚁冲向威胁并自行释放信息素，很快蚁群的一半就会投入攻击。类似的过程也指导着蜜蜂的行为，实际上所有蜂群物种都是如此。

带有行为枚举的静态状态变量对大多数游戏效果良好。但如果需要更高级的行为，则需要改变为实体选择行为的方式。行为本身不会改变。换句话说，枚举中的操作项不会改变。改变的是索引达到枚举中有意义值的方式。

暂且考虑一下精灵的移动和动画。精灵基于 Vector2 具有位置，带有浮点 X 和 Y 属性。这些浮点数不必等于表示像素的特定整数，精灵才能继续绘制。如果仅当 X 和 Y 位置值等于整数时才绘制精灵，那么精灵大多数时候将不可见。在精灵渲染中发生的情况是一种自适应状态驱动行为的自然形式。简而言之，该值被四舍五入以得到最近的整数。问题在于该值如何从 10.00378 变为 10.00377，而不是整数部分 10 是否受到影响。小数值可能看似无关紧要，因为除非小数跨越舍入边界（0.0 或 5.0），导致求值时整数发生变化，否则精灵不会从 10 位置移动。例如，在考虑整数时，9.9 等同于 10.4，尽管这些数字在小数部分可能相差百万英里。正是值的变化方式涉及自适应状态编程。

虽然索引枚举结构不会改变，但值必须改变，自适应算法才有意义。使用先前给出的列表，将索引从 0.0 更新到 1.0 会导致实体从 IDLE 变为 RANDOM，这在游戏中可能毫无意义。但在实体处于 IDLE 状态时多次撞击它，可能会将其推入 FLEEING 状态。这只是一个示例，因为枚举需要与当前游戏相关。项目不是随意排序的，而是按“恐惧”或“攻击性”排序，并且 RANDOM 项目已被移除，因为它在此上下文中没有意义（它更多是一种漠不关心或冷漠的行为）：

- FLEEING = -2
- HIDING = -1
- IDLE = 0
- SHADOWING = 1
- CHASING = 2

在这种新排序中，请注意这些值反映了游戏实体的恐惧系数。只要没有任何事情发生，状态将保持在 IDLE。如果另一个精灵撞击它，状态可能会略微下降。变化量取决于游戏玩法，但如果 0.2 的值表示敌人扔出一块石头，那么实体从 IDLE 变为 HIDING 之前需要承受三次石头击中：

- 1. state = 0 (IDLE)
- 2. state -= 0.2 (-0.2)
- 3. state -= 0.2 (-0.4)
- 4. state -= 0.2 (-0.6)
- 5. state = -0.6 (HIDING)

HIDING 状态将持续，直到达到 -1.5，该值四舍五入为 FLEEING 状态 -2。如果我们的游戏实体开始向对方扔回石头，也许命中会使状态增加 0.3 或其他精调值。此外，游戏逻辑中必须包含一种自然回到 IDLE 或中性状态的倾向。这可能是每帧添加到状态变量的少量值，例如负数时为 0.001，正数时为 -0.001，以便在无活动时使实体返回 IDLE。自然平衡系数不应过强以至于覆盖游戏事件。被击中或命中目标的影响应始终远大于每次更新应用的平衡值（此处无双关语之意）。

### 测试游戏状态

我为本节准备了一个示例，将以有效的方式演示有限状态编程，同时也将启动我们示例游戏的开发，该游戏将在本书余下部分构建。

### IGameModule

开始时，我们将使用一个接口类来描述所有状态类的格式，以便可以从主游戏中通过通用调用来调用它们。换句话说，我们不想编写一堆条件来查找特定状态并启动该屏幕；我们希望所有屏幕都具有相同的功能，以便可以从索引数组中调用。此处列出的方法必须在所有共享此接口的类中实现。关于接口类的另一点是，它不能包含任何变量。有人主张直接使用抽象类而不是接口类。如果你确实需要类变量和一些私有项，请选择抽象类，因为这些无法在接口中定义。

接口类不能包含变量（属性）或作用域修饰符。

### TitleScreenModule

我们将介绍的第一个模块是 TitleScreenModule 类。该类继承自 IGameModule。由于它是一个接口类，TitleScreenModule 必须包含 IGameModule 中定义的所有方法。这些屏幕中的每一个都像是一个独立的小程序，这正是重点所在——我们不希望主游戏因每个游戏状态的变量而变得过于复杂。为每个状态创建一个类可能看起来有些过度，但它有助于保持游戏更有条理，从而取得更好的结果。图 21.1 显示了标题屏幕模块，源代码在清单 21.1 中。有三个按钮触发不同的游戏状态（开始游戏、选项、游戏结束），还有一个退出按钮用于结束程序。

图 21.1 标题屏幕模块。

![](img/d41fcfb94f02022f7416ccf67661ae3f_314_0.png)

### 清单 21.1 TitleScreenModule 类的源代码

```
class TitleScreenModule : IGameModule
{
    Game1 game;
    SpriteFont font;
    SpriteFont guifont;
```





```
Label lblTitle;
Button[] btnMenu;

public TitleScreenModule(Game1 game)
{
    this.game = game;
}

public void LoadContent(ContentManager content)
{
    font = content.Load<SpriteFont>("WascoSans");
    guifont = content.Load<SpriteFont>("GUIFont");

    lblTitle = new Label(content, game.spriteBatch, font);
    lblTitle.text = "Title Screen";
    Vector2 size = font.MeasureString(lblTitle.text);
    lblTitle.position = new Vector2(400 - size.X / 2, 10);

    btnMenu = new Button[4];
    btnMenu[0] = new Button(content, game.spriteBatch, guifont);
    btnMenu[0].text = "Start Game";
    btnMenu[0].position = new Vector2(400, 160);
    btnMenu[0].scaleV = new Vector2(3.0f, 1.2f);

    btnMenu[1] = new Button(content, game.spriteBatch, guifont);
    btnMenu[1].text = "Options";
    btnMenu[1].position = new Vector2(400, 250);
    btnMenu[1].scaleV = new Vector2(3.0f, 1.2f);

    btnMenu[2] = new Button(content, game.spriteBatch, guifont);
    btnMenu[2].text = "Game Over";
    btnMenu[2].position = new Vector2(400, 340);
    btnMenu[2].scaleV = new Vector2(3.0f, 1.2f);

    btnMenu[3] = new Button(content, game.spriteBatch, guifont);
    btnMenu[3].text = "Exit";
    btnMenu[3].position = new Vector2(400, 430);
    btnMenu[3].scaleV = new Vector2(3.0f, 1.2f);
}

public void Update(TouchLocation touch, GameTime gameTime)
{
    int tapped = -1;
    int n = 0;
    foreach (Button btn in btnMenu)
    {
        btn.Update(touch);
        if (btn.Tapped)
            tapped = n;

        n++;
    }

    switch (tapped)
    {
        case 0:
            game.gameState = Game1.GameStates.PLAYING;
            break;
        case 1:
            game.gameState = Game1.GameStates.OPTIONS;
            break;
        case 2:
            game.gameState = Game1.GameStates.GAMEOVER;
            break;
        case 3:
            game.Exit();
            break;
    }
}

public void Draw(GameTime gameTime)
{
    lblTitle.Draw();
    foreach (Button btn in btnMenu)
    {
        btn.Draw();
    }
}
```

### PlayingModule

PlayingModule 类表示游戏的正常游玩状态，即玩家正在进行主游戏时的状态。如果玩家选择手动退出，或者赢得游戏，或者输掉游戏，则状态将返回到标题屏幕或游戏结束屏幕。源代码位于清单 21.2，图 21.2 显示了输出。这里没什么可看的，但使用返回按钮模拟游戏流程很重要，该按钮可跳回标题屏幕。

### 图 21.2
游戏玩法模块。

![](img/d41fcfb94f02022f7416ccf67661ae3f_316_0.png)

### 清单 21.2 PlayingModule 类的源代码

```
class PlayingModule : IGameModule
{
    Game1 game;
    SpriteFont font;
    SpriteFont guifont;
    Label lblTitle;
    Button btnReturn;

    public PlayingModule(Game1 game)
    {
        this.game = game;
    }

    public void LoadContent(ContentManager content)
    {
        font = content.Load<SpriteFont>("WascoSans");
        guifont = content.Load<SpriteFont>("GUIFont");

        lblTitle = new Label(content, game.spriteBatch, font);
        lblTitle.text = "Game Play Screen";
        Vector2 size = font.MeasureString(lblTitle.text);
        lblTitle.position = new Vector2(400 - size.X / 2, 10);

        btnReturn = new Button(content, game.spriteBatch, guifont);
        btnReturn.text = "Return";
        btnReturn.position = new Vector2(400, 430);
        btnReturn.scale = new Vector2(3.0f, 1.2f);
    }

    public void Update(TouchLocation touch, GameTime gameTime)
    {
        btnReturn.Update(touch);
        if (btnReturn.Tapped)
            game.gameState = Game1.GameStates.TITLE;
    }

    public void Draw(GameTime gameTime)
    {
        lblTitle.Draw();
        btnReturn.Draw();
    }
}
```

### OptionsModule

游戏选项屏幕允许玩家更改音频电平或切换静音选项，以及其他设置。图 21.3 显示了输出，它看起来与前一个屏幕类似——这是有充分理由的，因为这些模块的行为应该相似，但包含独特内容。清单 21.3 包含该类的源代码。

### 图 21.3 游戏选项模块。

![](img/d41fcfb94f02022f7416ccf67661ae3f_318_0.png)

### 清单 21.3 OptionsModule 类的源代码

```
class OptionsModule : IGameModule
{
    Game1 game;
    SpriteFont font;
    SpriteFont guifont;
    Label lblTitle;
    Button btnReturn;

    public OptionsModule(Game1 game)
    {
        this.game = game;
    }

    public void LoadContent(ContentManager content)
    {
        font = content.Load<SpriteFont>("WascoSans");
        guifont = content.Load<SpriteFont>("GUIFont");

        lblTitle = new Label(content, game.spriteBatch, font);
        lblTitle.text = "Options Screen";
        Vector2 size = font.MeasureString(lblTitle.text);
        lblTitle.position = new Vector2(400 - size.X / 2, 10);
        btnReturn = new Button(content, game.spriteBatch, guifont);
        btnReturn.text = "Return";
        btnReturn.position = new Vector2(400, 430);
        btnReturn.scaleV = new Vector2(3.0f, 1.2f);
    }

    public void Update(TouchLocation touch, GameTime gameTime)
    {
        btnReturn.Update(touch);
        if (btnReturn.Tapped)
            game.gameState = Game1.GameStates.TITLE;
    }

    public void Draw(GameTime gameTime)
    {
        lblTitle.Draw();
        btnReturn.Draw();
    }
}
```

### GameOverModule

游戏结束屏幕如图 21.4 所示。与前两个模块一样，它只是显示模块名称（使用 Label 控件），并在底部有一个返回按钮。它将填充实际内容，以反映玩家是赢了还是输了这一轮或整个游戏。这里看起来是否有大量重复代码，包括标签、按钮、字体等等？如果你在查看这些源代码清单时担心优化问题，请不要担心。这里目前没有实际内容，但每个模块都将有其独特的逻辑和功能，目前我们看到的只是结构。清单 21.4 包含该类的源代码。

### 图 21.4 游戏结束模块。

![](img/d41fcfb94f02022f7416ccf67661ae3f_319_0.png)

### 清单 21.4 GameOverModule 类的源代码

```
class GameOverModule : IGameModule
{
    Game1 game;
    SpriteFont font;
    SpriteFont guifont;
    Label lblTitle;
    Button btnReturn;

    public GameOverModule(Game1 game)
    {
        this.game = game;
    }

    public void LoadContent(ContentManager content)
    {
        font = content.Load<SpriteFont>("WascoSans");
        guifont = content.Load<SpriteFont>("GUIFont");

        lblTitle = new Label(content, game.spriteBatch, font);
        lblTitle.text = "Game Over Screen";
        Vector2 size = font.MeasureString(lblTitle.text);
        lblTitle.position = new Vector2(400 - size.X / 2, 10);

        btnReturn = new Button(content, game.spriteBatch, guifont);
        btnReturn.text = "Return";
        btnReturn.position = new Vector2(400, 430);
        btnReturn.scale = new Vector2(3.0f, 1.2f);
    }

    public void Update(TouchLocation touch, GameTime gameTime)
    {
        btnReturn.Update(touch);
        if (btnReturn.Tapped)
            game.gameState = Game1.GameStates.TITLE;
    }

    public void Draw(GameTime gameTime)
    {
        lblTitle.Draw();
        btnReturn.Draw();
    }
}
```

### Game1

清单 21.5 包含示例的主源代码。此文件包含 GameStates 枚举，并展示了如何实例化（记住，这是一个花哨的词，意思是“从类的蓝图中创建对象”）每个模块，并调用它们各自的 Update() 和 Draw() 方法。尽管有四个不同的类对应四个模块，但它们都定义为 IGameModule 的数组！这是使用这些行为/状态类的关键——能够随时交换它们而无需重写大量代码。然后使用状态变量对该数组进行索引。

### 清单 21.5 示例的主源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    public enum GameStates
    {
        TITLE = 0,
        PLAYING = 1,
        OPTIONS = 2,
        GAMEOVER = 3
    }
```





```csharp
public GraphicsDeviceManager graphics;
public SpriteBatch spriteBatch;
SpriteFont font;
Random random;
TouchLocation oldTouch;
public GameStates gameState;
IGameModule[] modules;

public GameGame()
{
    graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
    TargetElapsedTime = TimeSpan.FromTicks(333333);
    oldTouch = new TouchLocation();
    random = new Random();
}

protected override void Initialize()
{
    base.Initialize();
}

protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    font = Content.Load<SpriteFont>("WascoSans");

    modules = new IGameModule[4];
    modules[0] = new TitleScreenModule(this);
    modules[1] = new PlayingModule(this);
    modules[2] = new OptionsModule(this);
    modules[3] = new GameOverModule(this);
    foreach (IGameModule mod in modules)
    {
        mod.LoadContent(Content);
    }
    gameState = GameStates.TITLE;
}

protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
    ButtonState.Pressed)
    this.Exit();

    TouchCollection touchInput = TouchPanel.GetState();
    TouchLocation touch = new TouchLocation();
    if (touchInput.Count > 0)
    {
        touch = touchInput[0];
        oldTouch = touch;
    }

    //update current module
    modules[(int)gameState].Update(touch, gameTime);

    base.Update(gameTime);
}
```

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);
    spriteBatch.Begin(SpriteSortMode.Deferred, BlendState.AlphaBlend);

    //draw current module
    modules[(int)gameState].Draw(gameTime);

    spriteBatch.End();
    base.Draw(gameTime);
}
```

## 摘要

本节为我们的示例游戏奠定了基础，该游戏将在剩余的三个学时中继续构建。既然我们已经有了一个基于状态的游戏，只需为每个游戏模块填充内容即可。诚然，选项模块和游戏结束模块只是用于演示，在我们的小型示例游戏中可能并不需要，但这个示例很有帮助。

## 问答

- **Q.** 当我们使用带有“离散”枚举状态列表的“模糊”状态变量时，行为在什么时候会从一个离散状态转移到另一个？
- **A.** 行为通常由浮点变量管理，该变量通过向上或向下取整从一个状态转移到另一个状态。

- **Q.** 行为系统如何修改其自身的状态变量？
- **A.** 这个问题和人工智能领域整体一样复杂，但通过探索这些想法，你可以为即使是相当简单的游戏设计出一些迷人的 A.I. 行为。

## 研讨会

### 测验

- 1. 在 C# 代码中表示状态值的好方法是什么？
- 2. 接口与普通类有什么区别？
- 3. 行为状态变量应定义为什么数据类型？

### 答案

- 1. 使用枚举（enum）
- 2. 接口类必须被实现，不能有任何变量，只有方法。
- 3. 浮点数（float 或 double）

### 练习

将你自己的游戏模块添加到本节的示例中，并在标题屏幕上通过一个新按钮为其腾出位置。接下来，为你的新模块添加一些功能，使其不像其他模块那样枯燥——也许是一个来自早先演示的移动或动画精灵？是的，通过使用这个状态系统，我们可以将所有先前的示例合并到一个程序中，并通过点击按钮来调用它们！

## 本页故意留空

## 第 22 小时

## 重力物理

本节你将学到：

- 模拟重力
- 逃逸速度
- 计算“重力”
- 重力演示

本节再次涉及一些三角知识，以探索游戏物理学这个迷人的主题。虽然总体话题很广泛，但我们将只专注于计算重力对两个巨大物体产生的一种效果的计算。本节连同前一节，正在开发将在第 24 学时完成的示例游戏中使用的代码和概念。游戏玩法将涉及模拟构建霍金辐射反应堆。斯蒂芬·霍金提出的理论指出，黑洞会从黑洞的两极发射少量辐射。游戏将涉及将能量卫星发射到黑洞周围的轨道上，目标是建立稳定轨道。当卫星运行时，它们会收集能量并将其传回玩家的飞船，就像太阳能卫星一样，但能量是从黑洞传向飞船并在那里收集的。这是一个简单的游戏概念，规则简单，但游戏玩法应该很有趣。

### 模拟重力

重力是物理学中一个有趣的现象。每时每刻，你实际上都在向地心方向坠落。地球表面阻止你继续下落，但导致从飞机上跳伞的人向下坠落的力，也就是导致轨道上的卫星逐渐丢失位置并需要不断调整的力，也让你每时每刻都在向下坠落。实际上，要对抗地球引力站立需要消耗相当多的能量。幸运的是，人体相对较小，因此施加的引力并不大到我们无法生存。但试着想象一下，将你拉向地心的同一引力也让月球保持在轨道上。顺便说一句，月球正在逐渐失去其轨道。随着时间的推移，它会越来越接近地球并最终相撞。时间跨度非常大，但这确实正在发生。

### 逃逸速度

要摆脱地球引力场需要巨大的推力！这样做所需的速度称为逃逸速度，即逃离行星或另一个大型巨大物体引力所需的速度。根据物理学，引力被称为引力势能。逃逸速度这个术语有些不准确，但这个术语多年来一直沿用。正如你在这本书中学到的，速度会影响特定方向的运动，使用余弦（用于 X）和正弦（用于 Y）来计算。逃逸速度实际上是速率，而不是速度，因为以逃逸速度移动的物体无论向哪个方向移动都会脱离轨道。

地球的逃逸速度是每秒 6.96 英里（11.2 千米）。就飞机速度而言，这是马赫 34，大约是子弹速度的 10 倍！但这些术语仅适用于弹道物体，例如从地面发射的火箭。弹道是指某物被发射或射出，然后物体在达到所需速度后惯性前进。将阿波罗宇航员送往月球的弹道火箭必须使用两个或多个火箭级达到逃逸速度，外加一个外层空间推进器，将飞船送往月球并惯性前进。但是，如果航天器从地面起飞并能更长时间地保持一致的推力，则不需要达到这种弹道逃逸速度。例如，美国空军 F-22 猛禽式战斗机拥有足够的推力，以自身重量为准进入弹道状态（意味着它可以笔直向上飞行并持续加速，而永远不会减速），唯一的限制是燃料。

### 计算“重力”

我们计算的并不是真正的“重力”，而是两个物体相互施加的力。结果看起来非常像引力的拉力。请注意，我们即将编写的代码是为游戏机制简化的，而不是用于航天器轨迹。

“火箭科学”涉及的公式并不过于复杂，但我们将使用一种更简单的技术来模拟任何两个巨大物体之间的重力。就游戏而言，最终结果会相似。我们需要关注的是每个物体的质量、位置和加速度因子。





利用这三个基本信息，我们可以让两个巨大的物体相互产生引力作用。在每次更新中，位置、加速度和速度都会被更新。当两个物体相距很远时，它们的相互作用可以忽略不计。但当它们靠近时，加速度因素会影响速度，这会导致两个物体相互加速靠近。在火箭科学术语中，这被称为“鞭打效应”。NASA和其他航天机构经常利用鞭打重力将航天器更快地推向目的地，从而节省燃料。一旦我们让模拟运行起来，就可以试试这个了！

要让两个巨大的物体相互作用，首先我们需要计算它们之间的距离。这将直接影响物体之间施加的力的大小。这段代码考虑了两个物体发生碰撞的情况，在这种情况下，距离因子会被反转：

```
double distX = this.position.X - other.position.X;
double distY = this.position.Y - other.position.Y;
double dist = distX*distX + distY*distY;
double distance = 0;
if (dist != 0) distance = 1 / dist;
```

接下来，我们使用这些距离值来计算物体的加速度。由于这直接受到与另一个物体距离的影响，随着物体靠得越近，加速度就会越大，从而进一步增加加速度。这就是鞭打效应的本质，只要物体不发生碰撞，它就能很好地工作：

```
this.acceleration.X = (float)(-1 * other.mass * distX * distance);
this.acceleration.Y = (float)(-1 * other.mass * distY * distance);
```

速度直接使用加速度值进行更新：

```
this.velocityLinear.X += this.acceleration.X;
this.velocityLinear.Y += this.acceleration.Y;
```

同样，位置直接使用速度值进行更新：

```
this.position.X += this.velocityLinear.X;
this.position.Y += this.velocityLinear.Y;
```

> 很容易丢失与这个重力代码交互的游戏对象的踪迹。如果两个物体发生碰撞，导致它们之间的距离为零，那么它们会以高速相互弹开。我建议在速度和加速度值中添加边界代码，以防止这种情况在可玩游戏中发生。

### 重力演示

示例项目可以再次在本小时的资源文件中以“黑洞游戏”的名称找到。因为在最后几章中学习的所有概念和代码都将直接应用到最后一小时的示例游戏中，项目将不断增长和演变，我们将继续使用相同的名称，以及使用之前小时开发的代码。示例将基于前一小时的游戏状态示例，我们将使用PlayingModule.cs文件，而不是以前常规使用的Game1.cs。图22.1显示了本小时示例运行的情况。

![](img/d41fcfb94f02022f7416ccf67661ae3f_328_0.png)

**图22.1** “等离子体”精灵正在沿椭圆轨道围绕黑洞旋转。

这个程序需要几个位图文件。你可以直接从图书资源文件中包含的项目复制它们，或者自己创建。对于“黑洞”图像，我只是创建了一个外部带有透明度的实心黑色圆圈。“等离子体”图像是一个我拥有已久的Alpha混合粒子，曾在一些过去的游戏中用作武器弹药。本示例中的小行星只是装饰品，用于展示带有OrbitalMovement动画的对象与MassiveObject对象计算轨迹相比的外观。为了为这个游戏所需的游戏性抢占先机，我添加了一些代码，使环绕的电力卫星（目前仅表示为一个“等离子体”球）在靠得太近时会被吸入黑洞。当这种情况发生时，重力代码将被OrbitalMovement动画类取代。在图22.2中，我们看到弹药，即“等离子体”精灵，已被黑洞捕获。

![](img/d41fcfb94f02022f7416ccf67661ae3f_329_0.png)

图22.2 "等离子体"精灵已被黑洞捕获。

### MassiveObject类

一个名为MassiveObject的新类，继承自Sprite，将处理我们的重力需求。清单22.1提供了这个新类的源代码。

### 清单22.1 MassiveObject类的源代码

```
class MassiveObject : Sprite
{
    public double mass;
    public Vector2 acceleration;
    public float radius, angle;
    public bool captured;

    public MassiveObject(ContentManager content,
        SpriteBatch spriteBatch)
        : base(content, spriteBatch)
    {
        mass = 1.0f;
        acceleration = Vector2.Zero;
        radius = 50.0f;
        angle = 0.0f;
        this.captured = false;
    }

    public void Update(GameTime gameTime)
    {
    }

    public override void Draw()
    {
        base.Draw();
    }

    public void Attract(MassiveObject other)
    {
        //calculate DISTANCE
    }
}
```

```
double distX = this.position.X - other.position.X;
double distY = this.position.Y - other.position.Y;
double dist = distX * distX + distY * distY;
double distance = 0;

if (dist != 0.0) distance = 1 / dist;
//update ACCELERATION (mass / distance)
this.acceleration.X = (float)(-1 * other.mass * distX
* distance);
this.acceleration.Y = (float)(-1 * other.mass * distY
* distance);

//update VELOCITY
this.velocityLinear.X += this.acceleration.X;
this.velocityLinear.Y += this.acceleration.Y;

//update POSITION
this.position.X += this.velocityLinear.X;
this.position.Y += this.velocityLinear.Y;
}
}
```

### PlayingModule.cs

这是重力演示的主源代码文件，黑洞和其他MassiveObject（Sprite）对象在此创建、更新和绘制。换句话说，这是我们的主源代码文件。原始游戏状态代码仍然存在于其他文件中，但已从PlayingModule.cs中删除。要返回标题屏幕，仍然可以像以前一样设置game.gameMode！清单22.2共享了该类的源代码。

### 清单22.2 PlayingModule类的源代码

```
public class PlayingModule : IGameModule
{
    Game1 game;
    SpriteFont font;
    Random rand;
    MassiveObject blackhole;
    MassiveObject asteroid;
    MassiveObject plasma;

    public PlayingModule(Game1 game)
    {
        this.game = game;
        rand = new Random();
    }

    public void LoadContent(ContentManager content)
    {
        font = content.Load<SpriteFont>("WascoSans");

        blackhole = new MassiveObject(game.Content,
        game.spriteBatch);
        blackhole.Load("blackhole");
        blackhole.position = new Vector2(400, 240);
        blackhole.velocityAngular = -.05f;
```

```csharp
blackHole.scale = 1.0f;
blackHole.mass = 100;

asteroid = new MassiveObject(game.Content,
    game.spriteBatch);
asteroid.Load("asteroid");
asteroid.columns = 8;
asteroid.totalFrames = 64;
asteroid.frameSize = new Vector2(60, 60);
asteroid.radius = 80;
asteroid.animations.Add(new OrbitalMovement(
    new Vector2(400, 240), 80, 0, 0.08f));
asteroid.scale = 0.5f;

plasma = new MassiveObject(game.Content,
    game.spriteBatch);
plasma.Load("plasma32");
plasma.Position = new Vector2(200, 240);
plasma.mass = 1;
plasma.velocityLinear = new Vector2(1.0f, 7.0f);
}
```

```csharp
public void Update(TouchLocation touch, GameTime gameTime)
{
    int time = gameTime.ElapsedGameTime.Milliseconds;

    blackHole.Update(gameTime);
    blackHole.Rotate();

    asteroid.angle += 0.001f;
    asteroid.Update(gameTime);
    asteroid.Rotate();
    asteroid.Animate(time);
    asteroid.Animate();

    plasma.Update(gameTime);
    plasma.Rotate();
    plasma.Animate();

    if (plasma.captured)
    {
        plasma.Attract(blackHole);

        if (game.RadialCollision(plasma, blackHole))
        {
            plasma.captured = true;
            OrbitalMovement anim1 = new OrbitalMovement(
                blackHole.position, 20 + rand.Next(20),
                plasma.rotation, 0.8f);
            plasma.animations.Add(anim1);
            CycleColorBounce anim2 = new CycleColorBounce(
                5, 0f, 0.9f);
            plasma.animations.Add(anim2);
        }
    }
}
```

```csharp
public void Draw(GameTime gameTime)
{
```



```
blackHole.Draw();
asteroid.Draw();
plasma.Draw();

string text = "Position " +
	((int)plasma.position.X).ToString() + ", " +
	((int)plasma.position.Y).ToString();
game.spriteBatch.DrawString(font, text,
	new Vector2(0, 0), Color.White);

float dist = game.Distance(plasma.position, blackHole.position);
text = "Distance " + ((int)dist).ToString();
game.spriteBatch.DrawString(font, text,
	new Vector2(0, 20), Color.White);
}
```

### Game1.cs

自上一节示例以来，Game1.cs 的源代码未发生变化，但我们需要将本示例中的一些可重用方法添加到 Game1.cs 文件中，以便它们更有用。我们之前都见过这段代码，但为了周全起见，清单 22.3 包含了带有添加内容的文件完整代码。

### 清单 22.3 示例的主源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
	public enum GameState
	{
		TITLE = 0,
		PLAYING = 1,
		OPTIONS = 2,
		GAMEOVER = 3
	}

	public GraphicsDeviceManager graphics;
	public SpriteBatch spriteBatch;
	public GameState gameState;
	SpriteFont font;
	Random rand;
	TouchLocation oldTouch;
	IGameModule[] modules;

	public Game1()
	{
		graphics = new GraphicsDeviceManager(this);
		Content.RootDirectory = "Content";
		TargetElapsedTime = TimeSpan.FromTicks(333333);
		IsMouseVisible = true;
		rand = new Random();
	}
}

protected override void Initialize()
{
    base.Initialize();
}

protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    font = Content.Load<SpriteFont>("MascotSana");
    modules = new IGameModule[4];
    modules[0] = new TitleScreenModule(this);
    modules[1] = new PlayingModule(this);
    modules[2] = new OptionsModule(this);
    modules[3] = new GameOverModule(this);
    foreach (IGameModule mod in modules)
        mod.LoadContent(Content);
    gameState = GameState.PLAYING;
}

protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
        ButtonState.Pressed)
        this.Exit();
    TouchCollection touchInput = TouchPanel.GetState();
    TouchLocation touch = new TouchLocation();
    if (touchInput.Count > 0)
    {
        touch = touchInput[0];
        oldTouch = touch;
    }
    // update current module
    modules[(int)gameState].Update(touch, gameTime);
    base.Update(gameTime);
}

protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);
    spriteBatch.Begin(SpriteSortMode.Deferred,
        BlendState.AlphaBlend);
    // draw current module
    modules[(int)gameState].Draw(gameTime);
    spriteBatch.End();
    base.Draw(gameTime);
}
```

```csharp
public bool BoundaryCollision(Rectangle A, Rectangle B)
{
    return A.Intersects(B);
}
```

```csharp
public bool RadialCollision(Sprite A, Sprite B)
{
    float radius1 = A.Image.Width / 2;
    float radius2 = B.Image.Width / 2;
    return RadialCollision(A.position, B.position,
    radius1, radius2);
}
```

```csharp
public bool RadialCollision(Vector2 A, Vector2 B,
float radius1, float radius2)
{
    float dist = Distance(A, B);
    return (dist < radius1 + radius2);
}
```

```csharp
public float Distance(Vector2 A, Vector2 B)
{
    double diffX = A.X - B.X;
    double diffY = A.Y - B.Y;
    double dist = Math.Sqrt(Math.Pow(diffX, 2) +
    Math.Pow(diffY, 2));
    return (float)dist;
}
```

```csharp
public float TargetAngle(Vector2 p1, Vector2 p2)
{
    return TargetAngle(p1.X, p1.Y, p2.X, p2.Y);
}
```

```csharp
public float TargetAngle(double x1, double y1, double x2,
double y2)
{
    double deltaX = (x2 - x1);
    double deltaY = (y2 - y1);
    return (float)Math.Atan2(deltaY, deltaX);
}
```

## 摘要

本小时开发了一些至关重要的新代码，这些代码将用于当前正在开发且将在第 24 小时完成的黑洞游戏。此处演示的重力代码将用于在黑洞周围移动能源卫星，为玩家收集能量，玩家必须以正确的角度和速度发射它们以维持轨道。

## 问答

Q. 当物体离黑洞太近时，它会被“吸入”并使用 OrbitMovement 类进入轨道。为什么？

A. 由于“重力”代码影响加速度的方式，任何穿过黑洞中心的精灵都会以高速被抛出屏幕。为了防止这种情况发生，我们模拟物体在低轨道被黑洞捕获。

Q. 如果游戏中的其他物体也对黑洞产生反向影响，而不是仅由黑洞对万物施加重力，会发生什么？

A. 在模拟中，质量被夸大了，黑洞的质量远小于真实黑洞应有的质量。因此，如果我们将来自所有其他物体的重力加速度代码应用于黑洞，黑洞会移动一些，甚至可能飞出屏幕。大胆尝试一下吧！

## 工作坊

### 测验

- 1. 我们使用哪些三角函数来以固定半径旋转物体？
- 2. 这些三角函数的 XNA 版本是什么？
- 3. 我们状态系统中哪个自定义类将用于主要游戏玩法？

### 答案

- 1. 正弦和余弦
- 2. Math.Sin() 和 Math.Cos()
- 3. PlayingModule

### 练习

你可能还记得第 13 小时“精灵变换动画”中的类似示例。在那个小时里，我们使用 OrbitalMovement 类以类似的方式将许多小行星精灵围绕屏幕中心旋转。但你知道什么会更真实吗？椭圆而不是圆形。看看你能否想出一种算法，让精灵沿椭圆轨道而非圆形轨道移动。提示：尝试在角度处于某个范围内时稍微调整速度。

## 第 23 小时

## 火箭科学：加速度

### 本小时你将学到：

- 构建游戏
- 重力井区域
- 增强 MassiveObject
- 游戏源代码

现在我们可以开始处理涉及用户输入和游戏逻辑的游戏玩法了。本小时开发的游戏第一部分将重点放在玩家的飞船、黑洞以及太空中移动的物体上。玩家需要定向并发射能源采集卫星，使其围绕黑洞进入轨道以收集能量，同时飞船也在消耗能量以维持位置。游戏的目标是获得足够的能量，防止飞船掉入黑洞。本小时不会进行太多打磨，仅开发主要游戏玩法。打磨工作将留到第 24 小时“黑洞游戏”进行。

### 构建游戏

黑洞游戏基于本书之前每个小时中开发的大部分代码，确实没有哪个前一个小时比其他小时更值得称赞，因为每个小时都是在之前的小时基础上构建的。让我们通过概述主要部分并快速让某些东西运行起来来深入游戏。然后我们将在下一个小时继续游戏工作，届时将对其进行一些打磨和趣味性的微调。

该游戏基于斯蒂芬·霍金的理论。如果你对黑洞物理学感兴趣，请务必阅读他的普及读物以获取更多信息！《宇宙在一个坚果壳中》是我最喜欢的书之一。

### 重力井区域

黑洞周围有三个影响游戏对象的区域。外层重力井影响经过的物体，以相对较小的力将其拉向黑洞。这种力在接下来的两个内层区域中以相同的量增加，每个区域对物体产生等效的重力“拉扯”。但是，黑洞内部区域所有三个重力井的累积效应会导致物体无可救药地被困住。

第三个也是最内层的区域可以被视为事件视界，即黑洞中事物消失在虚无中、再也无法被看到的区域。从数学上讲，这个区域无法穿透，因此虽然看起来黑洞中心的重力趋向于无穷大，但事实是，黑洞的中心点可能什么都没有！重力可能非常强大，以至于物质只是围绕质量中心旋转，而该中心点实际上并不存在物质，在黑洞中心这个点会非常小。再者，那里可能存在像中子星一样的超致密材料。物理学在这一点上就无法解释了，因为我们实际上附近没有可供研究的黑洞。即使有，也不可能派一艘飞船去调查！

图 23.1 展示了游戏中黑洞重力井的示意图。外层重力井非常大，以稳定的“重量”或“拉力”将大多数游戏对象向内拉，并得到黑洞内核施加力的一些帮助。内层重力井是“霍金”卫星可以开采能量的区域。无论如何，这是这款游戏令人愉快的方面之一，去思考无限的可能性！

模拟黑洞引力拉力的代码即将出现。现在让我们再看看本游戏中使用的一些早期辅助方法。黑洞游戏中的所有碰撞代码都围绕这个 RadialCollision() 方法及其重载的朋友展开：

```csharp
public bool RadialCollision(Sprite A, Sprite B)
{
    float radius1 = A.Image.Width / 2;
    float radius2 = B.Image.Width / 2;
    return RadialCollision(A.position, B.position,
```



radius1, radius2);

```csharp
public bool RadialCollision(Vector2 A, Vector2 B, float radius1,
    float radius2)
{
    float dist = Distance(A, B);
    return (dist < radius1 + radius2);
}
```

```csharp
public float Distance(Vector2 A, Vector2 B)
{
    double diffX = A.X - B.X;
    double diffY = A.Y - B.Y;
    double dist = Math.Sqrt(Math.Pow(diffX, 2) +
    Math.Pow(diffY, 2));
    return (float)dist;
}
```

![](img/d41fcfb94f02022f7416ccf67661ae3f_339_0.png)

图 23.1 黑洞的引力井覆盖了大部分 Windows Phone 屏幕。

### 增强 MassiveObject

需要对 MassiveObject 进行一些小的更改，以支持游戏中所需的新功能，这些功能在前一小时的示例中不存在。以下是该类现在的样子，包含新变量和更新后的构造函数：

```csharp
class MassiveObject : Sprite
{
    public string name;
    public bool captured;
    public double mass;
    public Vector2 acceleration;
    public float radius, angle;
    public int lifetime, startTime;

    public MassiveObject(ContentManager content,
        SpriteBatch spriteBatch)
        : base(content, spriteBatch)
    {
        name = "object*";
        mass = 1.0f;
        acceleration = Vector2.Zero;
        radius = 50.0f;
        angle = 0.0f;
        captured = false;
        lifetime = 0;
        startTime = 0;
    }

    // ... note: some code omitted here
}
```

### Game1.cs

无需对 Game1.cs 进行任何更改，因为主源代码文件现在是 PlayingModule.cs。在即将到来的最后一小时中，我们将再次使用游戏状态模块来获得更精良的游戏体验。

### 游戏源代码

游戏中最重要的代码位于 PlayingModule.cs 中。如果你跳读了，可能错过了第 21 小时，“有限状态游戏”，其中解释了如何以多种方式使用状态来改进游戏。PlayingModule 类是主要的游戏类，大部分游戏代码都将位于此处。类中的第一行代码声明了所有变量，包括关键的 objects 变量，定义为 MassiveObjects 的列表。我们还可以在这里看到黑洞、超级核心引力井和玩家的飞船等内容。图 23.2 显示了游戏刚开始时的样子，清单 23.1 显示了该类的源代码。

![](img/d41fcfb94f02022f7416ccf67661ae3f_341_0.png)

图 23.2 启动后不久的黑洞游戏。

### 清单 23.1 PlayingModule 类的源代码

```csharp
public class PlayingModule : IGameModule
{
    Game1 game;
    SpriteFont font;
    Random rand;
    Sprite background;
    MassiveObject blackHole;
    MassiveObject superCore;
    MassiveObject ship;
    float energy = 100.0f;
    int startTime, lifetime;
    List<MassiveObject> objects;

    public PlayingModule(Game1 game)
    {
        this.game = game;
        rand = new Random();
        startTime = 0;
        lifetime = 4000;
    }

    public void LoadContent(ContentManager content)
    {
        font = content.Load<SpriteFont>("WascoSans");
        background = new Sprite(game.Content, game.spriteBatch);
        background.Load("space");
        background.Origin = Vector2.Zero;

        blackHole = new MassiveObject(game.Content, game.spriteBatch);
        blackHole.Load("BlackHole");
        blackHole.position = new Vector2(500, 240);
        blackHole.scale = 0.6f;
        blackHole.mass = 40;
        blackHole.color = new Color(255, 100, 100, 200);
        blackHole.velocityAngular = 0.1f;

        superCore = new MassiveObject(game.Content, game.spriteBatch);
        superCore.image = blackHole.image;
        superCore.position = new Vector2(blackHole.position.X,
        blackHole.position.Y);
        superCore.scale = blackHole.scale * 0.4f;
        superCore.mass = 60;
        superCore.color = new Color(200, 100, 100, 180);
        superCore.velocityAngular = 4.0f;
        superCore.origin = new Vector2(64, 64);

        //create object list
        objects = new List<MassiveObject>();

        //create player ship
        ship = new MassiveObject(game.Content, game.spriteBatch);
        ship.Load("ship");
        ship.position = new Vector2(200, 240);
        ship.mass = 100f;
        ship.scale = 0.2f;
        ship.rotation = MathHelper.ToRadians(90);
    }
}
```

此时 Update() 方法有些庞大，但以这种方式编写代码比将其分成几个更小的方法更容易理解。当方法增长到难以维护的程度时，我通常会像这样将其拆分，但由于 PlayingModule 中的游戏代码只有 300 行长，这里一次也不会有太多内容需要消化。Update() 中有很多内容，但我们不会拆分代码清单并打断代码流，因为这可能会分散注意力。

首先，会更新 blackHole 和 superCore 对象。然后进入一个 foreach 循环，处理 objects 列表中的所有 MassiveObject 对象（这真是个绕口令）。每个对象都会被更新、旋转和动画化。foreach 内部是游戏中大部分代码所在的位置。

当某个卫星增长到一定大小（通过收集能量）时，这会触发 foreach 块中的一部分代码，其中玩家的飞船实际上会将卫星吸引向自身，使用与模拟黑洞对这些对象的引力拉力相同的代码。轻微的重力“拉扯”会导致卫星向飞船偏移，并增加被飞船捕获的机会，而不会让玩家觉得太容易。毕竟，飞船目前还不会移动，它只是原地旋转！

接下来是将对象向黑洞内部拉拢的代码，前提是它们在范围内。图 23.3 显示了游戏的另一张截图，这次有大量卫星在轨道上。请注意场景中添加了动画小行星。小行星没有任何用途，只是填充一些细节，使场景看起来更有趣。每隔几秒钟就会以随机方向和速度添加一颗新小行星，随着时间的推移，它们确实会在黑洞周围累积成相当大的旋转质量，这只会增加乐趣因素。现在，这些小行星精灵除了“好看”之外，还有潜在的用途。

![](img/d41fcfb94f02022f7416ccf67661ae3f_343_0.png)

图 23.3 大量物体正在围绕黑洞运行，并且它们倾向于相当频繁地掉入黑洞。

清单 23.2 包含 Update() 方法的源代码。

> 为黑洞、超级核心和每个对象设置质量值是一项相当大的挑战，这些值不仅要能对物体质量产生重力效应的现实模拟，还要让游戏变得有趣。趣味性比现实主义更重要，但如果可能，我们希望两者兼顾。但是，当需要权衡时，请始终选择有助于游戏销售的选项：趣味性因素。

### 清单 23.2 Update() 方法的源代码

```csharp
public void Update(TouchLocation touch, GameTime gameTime)
{
    int time = gameTime.ElapsedGameTime.Milliseconds;

    blackHole.Update(gameTime);
    blackHole.Rotate();
    superCore.Update(gameTime);
    superCore.Rotate();

    foreach (MassiveObject obj in objects)
    {
        if (!obj.alive) continue;

        obj.Update(gameTime);
        obj.Rotate();
        obj.Animate(); //frame animation
        obj.Animate(); //mod animation

        //allow ship to collect energy satellites for bonus energy
        if (obj.scale > 3.0f && obj.name == "satellite")
        {
            obj.Attach(ship);
            obj.color = Color.White;

            if (game.RadialCollision(obj.position, ship.position,
                obj.size.X, 40))
            {
                obj.alive = false;
                energy += obj.scale;
            }

            if (!obj.captured)
            {
                //attract when object is near the black hole
                if (game.RadialCollision(obj.position,
                    blackHole.position, 10, 500))
                {
                    obj.Attract(blackHole);
                    obj.Attract(superCore);
                }

                //is object touching the outer edges of the black hole?
                if (game.RadialCollision(obj.position,
                    blackHole.position, 10, 120))
                {
                    obj.color = Color.Red;

                    if (obj.name == "satellite")
                    {
                        obj.scale += 0.1f;
                        energy += 0.5f;
                    }

                    obj.Attract(blackHole); //outer black hole
                    obj.Attract(superCore); //inner black hole

                    //oh no, object is caught by the black hole!
                    if (game.RadialCollision(obj.position,
                        superCore.position, 16, 60))
                    {
                        obj.captured = true;
                        obj.lifetime = 3000;
                        obj.startTime = (int)
                            gameTime.TotalGameTime.TotalMilliseconds;
                        OrbitalMovement anim1 =
                            new OrbitalMovement(
                            blackHole.position, 10 + rand.Next(10, 40),
                            obj.position, 0.8f);
                        obj.animations.Add(anim1);
                    }
                }
                else
                {
                    obj.color = Color.White;
                }
            }
        }

        //when captured, time runs out
        if (obj.lifetime > 0)
{
```





if (obj.startTime + obj.lifetime <
    gameTime.TotalGameTime.TotalMilliseconds)
    obj.alive = false;
}

//see if object has gone too far out of bounds
if (obj.position.X < -200 || obj.position.X > 1000 ||
    obj.position.Y < -200 || obj.position.Y > 700)
    obj.alive = false;
}

//update ship
ship.Update(gameTime);
ship.Update();
ship.Animate(time);
if (energy < 0)
{
    ship.Attract(blackHole);
}

//object is caught by the black hole
if (game.RadialCollision(ship.position, superCore.position,
    64, 40))
{
    ship.captured = true;
    ship.lifetime = 3000;
    ship.startTime = (int)
        gameTime.TotalGameTime.TotalMilliseconds;
    OrbitalMovement anim1 = new OrbitalMovement(
        blackHole.position, 10 + rand.Next(40),
        ship.rotation, 0.9f);
    ship.animations.Add(anim1);
}

//done being squished?
if (ship.lifetime > 0)
{
    if (ship.startTime + ship.lifetime <
        gameTime.TotalGameTime.TotalMilliseconds)
        ship.alive = false;
}
else
{
    energy = 0.05f;
    ship.velocityLinear.X = 0.0f;
}

//check user input
if (touch.State == TouchLocationState.Released)
{
    if (touch.Position.X > ship.position.X)
    {
        CreateSatellite();
    }
    else
    {
        if (touch.Position.Y < 200)
            ship.velocityAngular = -0.01f;
        else if (touch.Position.Y > 280)
            ship.velocityAngular = 0.0f;
        else
            ship.velocityAngular = 0;
    }
}

//time to add another random asteroid?
if (startTime + lifetime < gameTime.TotalGameTime.TotalMilliseconds)
{
    startTime = (int)gameTime.TotalGameTime.TotalMilliseconds;
    CreateAsteroid();
}

//clean out the dead objects
foreach (MassiveObject obj in objects)
{
    if (obj.alive == false)
    {
        objects.Remove(obj);
        break;
    }
}
}

接下来是 Draw() 方法，其源代码在清单 23.3 中。这是一个相当小的方法，因为游戏对象已被管理。

### 清单 23.3 Draw() 方法的源代码

```csharp
public void Draw(GameTime gameTime)
{
    background.Draw();
    superCore.Draw();
    blackHole.Draw();
    ship.Draw();

    foreach (MassiveObject obj in objects)
    {
        if (obj.alive)
        obj.Draw();
    }

    string text = "Ship rot " + MathHelper.ToDegrees(ship.rotation).ToString();
    game.spriteBatch.DrawString(font, text, new Vector2(0, 0),
    Color.White);
    text = "Objects " + objects.Count.ToString();
    game.spriteBatch.DrawString(font, text, new Vector2(0, 20),
    Color.White);
    text = "Energy " + energy.ToString("N0");
    game.spriteBatch.DrawString(font, text, new Vector2(650, 0),
    Color.White);
}
```

最后，我们有两个辅助方法，CreateAsteroid() 和 CreateSatellite()，分别生成随机小行星和随机卫星。这两个方法（如清单 23.4 所示）对游戏玩法至关重要，因为它们决定屏幕上的对象是否会合理移动。我说的是“合理”而非“逼真”，因为同样，我们不想要绝对的逼真；我们想要一些逼真，再加上大量好玩的游戏性。小行星对游戏玩法并不重要，因为它们只是用来装饰的，但我们确实希望它们以某种方式开始，最终围绕黑洞旋转。同样，卫星必须以某种方式发射，使其移动得相当不错。在这个阶段，我们的卫星以恒定速度移动，但在下一个（也是最后一个）小时中，我们将添加 GUI 控件，允许玩家调整功率。

### 清单 23.4 CreateAsteroid() 和 CreateSatellite() 方法的源代码

```csharp
public void CreateAsteroid()
{
    MassiveObject obj = new MassiveObject(game.Content, game.spriteBatch);
    obj.Load("asteroid");
    obj.columns = 8;
    obj.totalFrames = 64;
    obj.scale = 0.1f + (float)rand.NextDouble();
    obj.size = new Vector2(60, 60);
    obj.radius = 80;

    // randomly place at top or bottom of screen
    obj.position = new Vector2(rand.Next(100, 800), -100);
    obj.velocityLinear = new Vector2(4.0f, (float)(rand.NextDouble() *
    6.0));
    if (rand.Next(2) == 1)
    {
        obj.position.Y = -obj.position.Y;
        obj.velocityLinear.Y = -obj.velocityLinear.Y;
    }

    obj.scale = 0.4f;
    obj.mass = 1;
    obj.velocityAngular = 0.001f;
    obj.lifetime = 0;
    obj.name = "asteroid";
    objects.Add(obj);
}

public void CreateSatellite()
{
    MassiveObject obj;
    obj = new MassiveObject(game.Content, game.spriteBatch);
    obj.Load("plasma32");
    obj.position = ship.position;
    obj.scale = 1;
    obj.scale = 0.5f;
    obj.lifetime = 0;
    obj.name = "satellite";

    //calculate velocity based on ship's angle
    float speed = 4.0f;
    float angle = ship.rotation - MathHelper.ToRadians(90);
    float x = (float)Math.Cos(angle) * accel;
    float y = (float)Math.Sin(angle) * accel;
    obj.velocityLinear = new Vector2(x,y);

    //load energy to launch
    energy -= 1;

    objects.Add(obj);
}
```

这一切听起来很有趣，但有输掉游戏的方法吗？当然有！如果玩家的能量耗尽，飞船就会掉进黑洞。在这个阶段，飞船只是失去了它的“牵引力”或定位推进器，被吸入黑洞，然后被加速度代码甩来甩去。必须添加某种精彩的动画，让飞船像其他对象一样被吸入黑洞——这是下一个小时的任务！图 23.4 显示了如果玩家能量耗尽现在会发生什么。下一个小时要做的另一项改进是添加能量条，而不仅仅是文本显示。这个游戏还有很多工作要做，但它已经显示出潜力。

![](img/d41fcfb94f02022f7416ccf67661ae3f_348_0.png)

## 总结

这个小时让我们的黑洞游戏有了一个良好的开端，基本游戏玩法已经运行，但乐趣还不够。在下一个也是最后一个小时中，我们将解决用户界面中的不足之处，并调整游戏玩法，使其更像一款游戏，而不那么像物理实验！

## 问答

Q. 黑洞精灵如何在背景星星上方似乎“闪烁”？
A. PNG 文件具有 Alpha 通道，整个图像部分半透明。

Q. 当飞船被吸入黑洞时，它应该发生什么？
A. 那是游戏的结束，但我们还没有向游戏添加这种“润色”。

## 研讨会

### 测验

- 1. 导致两个对象相互影响彼此加速度和速度（即“重力”）的方法名称是什么？注意：此方法在上一个小时中开发，并在本小时中使用。
- 2. objects 是什么类型的变量？
- 3. 使用什么碰撞函数来检测对象何时掉入黑洞？

### 答案

- 1. MassiveObject.Attract()
- 2. List<MassiveObject>
- 3. RadialCollision()

### 练习

尝试调整模拟中对象的质量值，看看会发生什么。更大的质量是否会增加对象的加速度？如果将黑洞的质量增加到一百万这样的巨大数字，会发生什么？

## 本页故意留空

## 第 24 小时

## 黑洞游戏

本小时您将学习：

- 添加最后的润色
- 修改 GameModule 接口类
- MySoundEffect 类
- GameOver 类
- OptionsModule 类
- TitleScreen 类
- Game1 类
- MassiveObject 类
- PlayingModule 类

本小时为黑洞游戏添加最后的润色，这个游戏过去五个小时或多或少一直在开发中。我们最初在第 20 小时“创建图形用户界面”中探索了 GUI 编程。然后在第 21 小时“有限状态游戏玩法”中学习了有限状态，接着在第 22 小时“重力物理学”中计算了重力。这些技术对任何类型的游戏都很有用，我们在这里为最终游戏使用它们，效果相当不错！就这些事情而言，游戏的源代码相当小。此外，由于大部分“繁重”代码是在前一个小时开发的，我们在最终小时中真的可以专注于稍微润色一下游戏！

### 添加最后的润色

从游戏机制运行良好且相当平衡的角度来看，我们的黑洞游戏是功能性的，因此现在我们可以花时间解决游戏玩法和“乐趣因素”。目标是尽可能提高重玩价值。一个不错的游戏想法可能会很快消失，除非有足够好的理由让玩家回来。是什么让游戏具有吸引力，迫使玩家



让玩家持续游玩数小时甚至数天？独立开发者或专业人士（显然）的目标是销售游戏。有些游戏如果主题足够吸引人，可以凭借短游戏时长的承诺来销售，但在这个市场中，可重玩性才是王道。所以，我们将看看可以做些什么来改进游戏性和可重玩性。

### 修改 GameModule 接口类

为了能够离开 PlayingModule 然后返回，而无需关闭并重新启动游戏，需要一项增强功能来将游戏玩法重置为起始值。因此，将对接口类 GameModule 进行更改。请注意新的 Reset() 方法。这将满足我们的需求。每个使用此接口的游戏模块都必须实现新方法：

```
interface IGameModule
{
    void Reset();
    void LoadContent(ContentManager content);
    void Update(TouchLocation touch, GameTime gameTime);
    void Draw(GameTime gameTime);
}
```

### MySoundEffect 类

MySoundEffect 类（如清单 24.1 所示）最初在第 18 小时“播放音频”中介绍过，我们在这里还需要用到它。我们需要做一点小调整，使其使用起来更加方便，即直接在类中添加一个 Play() 方法，而不是要求使用实例对象。

### 清单 24.1 MySoundEffect 类的源代码

```
public class MySoundEffect
{
    private Game1 game;
    private SoundEffect effect;
    private SoundEffectInstance instance;

    public MySoundEffect(Game1 game)
    {
        this.game = game;
        effect = null;
        instance = null;
    }

    public void Load(string assetName)
    {
        effect = game.Content.Load<SoundEffect>(assetName);
        instance = effect.CreateInstance();
    }

    public void Play()
    {
        if (game.globalAudio)
            instance.Play();
    }
}
```

黑洞游戏中只有一个音效——当飞船发射卫星时。我知道，游戏在音频方面确实匮乏。你能想到游戏中哪些事件会受益于音频片段吗？

### GameOverModule 类

GameOverModule 类不需要使用 Reset() 方法，但仍然必须将其添加到类中，因为 IGameModule 强制要求。GameOver 类在屏幕上显示一条消息，并等待用户按下 Return 按钮。这是一个不费脑筋的屏幕，但它是游戏玩法的重要组成部分，有助于将此功能与 PlayingModule 分开。图 24.1 显示了屏幕，清单 24.2 包含源代码。

![](img/d41fcfb94f02022f7416ccf67661ae3f_353_0.png)

### 图 24.1 完蛋了，伙计！完蛋了！

### 清单 24.2 GameOverModule 类的源代码

```
class GameOverModule : IGameModule
{
    Game1 game;
    Label lblTitle;
    Button btnReturn;

    public GameOverModule(Game1 game)
    {
        this.game = game;
    }

    public void Reset()
    {
    }

    public void LoadContent(ContentManager content)
    {
        lblTitle = new Label(content, game.spriteBatch,
            game.bigFont);
        lblTitle.text = "GAME OVER!";
        Vector2 size = game.font.MeasureString(lblTitle.text);
        lblTitle.position = new Vector2(400 - size.X, 200);

        btnReturn = new Button(content, game.spriteBatch,
            game.guifont);
        btnReturn.text = "Return";
        btnReturn.position = new Vector2(400, 430);
        btnReturn.scale = new Vector2(2.0f, 1.0f);
    }

    public void Update(TouchLocation touch, GameTime gameTime)
    {
        btnReturn.Update(touch);
        if (btnReturn.Tapped)
            game.gameState = Game1.GameState.TITLE;
    }

    public void Draw(GameTime gameTime)
    {
        lblTitle.Draw();
        btnReturn.Draw();
    }
}
```

### OptionsModule 类

OptionsModule 类表示游戏中的选项屏幕。这通常是更改游戏设置的地方。在这个小游戏中，我们需要一个全局设置来使屏幕有用——一个全局音频开/关开关。屏幕如图 24.2 所示。清单 24.3 显示了该类的源代码。

### 图 24.2 选项屏幕。

![](img/d41fcfb94f02022f7416ccf67661ae3f_354_0.png)

### 清单 24.3 OptionsModule 类的源代码

```
class OptionsModule : IGameModule
{
    Game1 game;
    Label lblTitle;
    Button btnReturn;
    Button btnAudio;

    public OptionsModule(Game1 game)
    {
        this.game = game;
    }

    public void Reset()
    {
    }

    public void LoadContent(ContentManager content)
    {
        lblTitle = new Label(content, game.spriteBatch,
            game.bigFont);
        lblTitle.text = "Options Screen";
        Vector2 size = game.font.MeasureString(lblTitle.text);
        lblTitle.position = new Vector2(400 - size.X, 10);

        btnAudio = new Button(game.Content, game.spriteBatch,
            game.guifont);
        btnAudio.text = "";
        btnAudio.position = new Vector2(400, 240);
        btnAudio.scale = new Vector2(4.0f, 1.0f);

        btnReturn = new Button(content, game.spriteBatch,
            game.guifont);
        btnReturn.text = "Return";
        btnReturn.position = new Vector2(400, 430);
        btnReturn.scale = new Vector2(3.0f, 1.2f);
    }

    public void Update(TouchLocation touch, GameTime gameTime)
    {
        if (game.globalAudio)
            btnAudio.text = "Turn Sound OFF";
        else
            btnAudio.text = "Turn Sound ON";

        btnAudio.Update(touch);

        if (btnAudio.Tapped)
        {
            game.globalAudio = !game.globalAudio;
        }

        btnReturn.Update(touch);
        if (btnReturn.Tapped)
            game.gameState = Game1.GameState.TITLE;
    }

    public void Draw(GameTime gameTime)
    {
        lblTitle.Draw();
        btnAudio.Draw();
        btnReturn.Draw();
    }
}
```

### TitleScreenModule 类

自早前一节展示的早期/粗糙版本以来，TitleScreenModule 类已经有了重大改进：现在按钮色彩鲜艳，并围绕着从实际游戏玩法中直接借用的巨大动画黑洞旋转。请参见图 24.3 查看图片，以及清单 24.4 查看代码。

### 图 24.3 标题屏幕带有旋转按钮。

![](img/d41fcfb94f02022f7416ccf67661ae3f_356_0.png)

> **注意**
> 
> 如果你等待太久才做出选择，按钮会发生什么？实际上，什么都不会发生！但如果玩家等待太久，按钮掉进黑洞里，那会很有趣！

### 清单 24.4 TitleScreenModule 类的源代码

```
class TitleScreenModule : IGameModule
{
    Game1 game;
    Label lblTitle;
    Button[] btnMenu;
    Random rand;
    MassiveObject blackHole;
    MassiveObject superCore;
    Sprite background;

    public TitleScreenModule(Game1 game)
    {
        this.game = game;
        rand = new Random();
    }

    public void Reset()
    {
    }

    public void LoadContent(ContentManager content)
    {
        lblTitle = new Label(content, game.spriteBatch, game.bigFont);
        lblTitle.text = "The Black Hole Game";
        Vector2 size = game.font.MeasureString(lblTitle.text);
        lblTitle.position = new Vector2(400 - size.X, 10);

        btnMenu = new Button[3];
        btnMenu[0] = new Button(content, game.spriteBatch, game.guifont);
        btnMenu[0].text = "PLAY!";
        btnMenu[0].scale = new Vector2(2.5f, 1.2f);
        btnMenu[0].color = Color.DarkRed;
        btnMenu[0].animations.Add(
            new OrbitalMovement(new Vector2(400, 240), 40, 0, 0.05f));

        btnMenu[1] = new Button(content, game.spriteBatch, game.guifont);
        btnMenu[1].text = "OPTIONS";
        btnMenu[1].color = Color.DarkRed;
        btnMenu[1].scale = new Vector2(1.2f, 1.0f);
        btnMenu[1].animations.Add(
            new OrbitalMovement(new Vector2(420, 220), 140, 0, 0.04f));

        btnMenu[2] = new Button(content, game.spriteBatch, game.guifont);
        btnMenu[2].text = "EXIT";
        btnMenu[2].color = Color.DarkSeaGreen;
        btnMenu[2].scale = new Vector2(1.6f, 0.8f);
        btnMenu[2].animations.Add(
            new OrbitalMovement(new Vector2(380, 260), 240, 0, 0.03f));

        background = new Sprite(content, game.spriteBatch);
        background.Load("space");
        background.origin = Vector2.Zero;

        blackHole = new MassiveObject(game.Content, game.spriteBatch);
        blackHole.Load("blackhole");
        blackHole.position = new Vector2(400, 240);
        blackHole.scale = 0f;
        blackHole.mass = 40;
        blackHole.color = new Color(255, 100, 100, 200);
        blackHole.velocityAngular = 0.1f;

        superCore = new MassiveObject(game.Content, game.spriteBatch);
        superCore.image = blackHole.image;
        superCore.position = new Vector2(blackHole.position.X,
            blackHole.position.Y);
        superCore.scale = blackHole.scale * 0.4f;
        superCore.mass = 60;
        superCore.color = new Color(200, 100, 100, 180);
        superCore.velocityAngular = 4.0f;
        superCore.origin = new Vector2(64, 64);
    }
}





```csharp
public void Update(TouchLocation touch, GameTime gameTime)
{
    blackHole.Update(gameTime);
    blackHole.Rotate();
    superCore.Update(gameTime);
    superCore.Rotate();

    int tapped = -1;
    int n = 0;
    foreach (Button btn in btnMenu)
    {
        btn.Update(touch);
        btn.Animate();
        if (btn.Tapped)
            tapped = n;
        n++;
    }

    switch (tapped)
    {
        case 0:
            game1.gameState = Game1.GameState.PLAYING;
            break;
        case 1:
            game1.gameState = Game1.GameState.OPTIONS;
            break;
        case 2:
            game.Exit();
            break;
    }
}

public void Draw(GameTime gameTime)
{
    background.Draw();
    superCore.Draw();
    blackHole.Draw();
    lblTitle.Draw();
    foreach (Button btn in btnMenu)
    {
        btn.Draw();
    }
}
```

### Game1 类

游戏的主要源代码位于清单 24.5 中，用于 Game1 类。只需进行微小更改即可支持新的 Reset() 方法。这样可以更轻松地管理模块之间的切换。例如，退出 PlayingModule 并返回到 TitleScreen，然后再返回到 PlayingModule，我们需要确保游戏被重置。这发生在 Game1 内部。还需要一个新的状态备份变量 oldState，以跟踪状态何时更改，从而知道何时调用 Reset()。

## 清单 24.5 Game1 类的源代码

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    public enum GameState
    {
        TITLE = 0,
        PLAYING = 1,
        OPTIONS = 2,
        GAMEOVER = 3
    }

    public GraphicsDeviceManager graphics;
    public SpriteBatch spriteBatch;
    public GameState gameState, oldState;
    public Color backColor;
    Random random;
    TouchLocation oldTouch;
    IGameModule[] modules;
    public bool globalAudio;
    public SpriteFont font, guifont, bigfont;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
        random = new Random();
        backColor = new Color(32, 32, 32);
        globalAudio = true;
        gameState = GameState.TITLE;
        oldState = gameState;
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");
        guifont = Content.Load<SpriteFont>("GUIFont");
        bigfont = Content.Load<SpriteFont>("BigFont");

        modules = new IGameModule[4];
        modules[0] = new TitleScreenModule(this);
        modules[1] = new PlayingModule(this);
        modules[2] = new OptionsModule(this);
        modules[3] = new GameOverModule(this);

        foreach (IGameModule mod in modules)
        {
            mod.LoadContent(Content);
        }
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
            this.Exit();

        TouchCollection touchInput = TouchPanel.GetState();
        TouchLocation touch = new TouchLocation();
        if (touchInput.Count > 0)
        {
            touch = touchInput[0];
            oldTouch = touch;
        }

        if (gameState != oldState)
        {
            oldState = gameState;
            modules[(int)gameState].Reset();
        }

        //update current module
        modules[(int)gameState].Update(touch, gameTime);

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(backColor);
        spriteBatch.Begin(SpriteSortMode.Deferred,
            BlendState.AlphaBlend);

        //draw current module
        modules[(int)gameState].Draw(gameTime);

        spriteBatch.End();
        base.Draw(gameTime);
    }

    public bool BoundaryCollision(Rectangle A, Rectangle B)
    {
        return A.Intersects(B);
    }

    public bool RadialCollision(Sprite A, Sprite B)
    {
        float radius1 = A.image.Width / 2;
        float radius2 = B.image.Width / 2;
        return RadialCollision(A.position, B.position, radius1,
            radius2);
    }

    public bool RadialCollision(Vector2 A, Vector2 B, float radius1,
        float radius2)
    {
        float dist = Distance(A, B);
        return (dist < radius1 + radius2);
    }

    public float Distance(Vector2 A, Vector2 B)
    {
        double diffX = A.X - B.X;
        double diffY = A.Y - B.Y;
        double dist = Math.Sqrt(Math.Pow(diffX, 2) +
        Math.Pow(diffY, 2));
        return (float)dist;
    }

    public float TargetAngle(Vector2 p1, Vector2 p2)
    {
        return TargetAngle(p1.X, p1.Y, p2.X, p2.Y);
    }

    public float TargetAngle(double x1, double y1, double x2,
        double y2)
    {
        double deltaX = (x2 - x1);
        double deltaY = (y2 - y1);
        return (float)Math.Atan2(deltaY, deltaX);
    }
}
```

### MassiveObject 类

在之前的章节中，我们介绍了新的 MassiveObject 类，以使使用“重力”计算比使用全局变量（或更糟的是，不得不修改 Sprite）要容易一些。因此，这个类只是从 Sprite 继承并添加了一些自己的新内容。嗯，该类现在是一个完整的实体，可以绘制和更新，因此我们需要查看更改。清单 24.6 显示了该类的源代码。

## 清单 24.6 MassiveObject 类的源代码

```csharp
class MassiveObject : Sprite
{
    public string name;
    public double mass;
    public float? acceleration;
    public float radius;
    public bool captured;

    public int lifetime, startTime;

    public MassiveObject(ContentManager content,
        SpriteBatch spriteBatch)
        : base(content, spriteBatch)
    {
        name = "object";
        mass = 1.0f;
        acceleration = Vector2.Zero;
        radius = 50.0f;
        angle = 0.0f;
        this.captured = false;
        lifetime = 0;
        startTime = 0;
    }

    public void Update(GameTime gameTime)
    {
        position.X += velocityLinear.X;
        position.Y += velocityLinear.Y;
    }

    public override void Draw()
    {
        base.Draw();
    }

    public void Attract(MassiveObject other)
    {
        //calculate DISTANCE
        double distX = this.position.X - other.position.X;
        double distY = this.position.Y - other.position.Y;
        double dist = distX*distX + distY*distY;
        double distance = 0;

        if (dist != 0.0) distance = 1 / dist;

        //update ACCELERATION (mass * distance)
        this.acceleration.X = (float)(-1 * other.mass * distX
            * distance);
        this.acceleration.Y = (float)(-1 * other.mass * distY
            * distance);

        //update VELOCITY
        this.velocityLinear.X += this.acceleration.X;
        this.velocityLinear.Y += this.acceleration.Y;

        //update POSITION
        this.position.X += this.velocityLinear.X;
        this.position.Y += this.velocityLinear.Y;
    }
}
```

### PlayingModule 类

现在我们来看游戏的主要游戏类 PlayingModule。这里有相当多的代码，所以我不会将其拆分；它将不间断地列出。游戏性可以进行一些微调和调整，但大致意思是玩家是一艘飞船的船长（此处插入填充故事）。飞船已被黑洞的强重力场捕获，你必须帮助它逃脱。或者飞船正在开采黑洞的能量并被捕获。无论故事如何，这是一款引人入胜的小游戏，值得你花时间研究。

就逻辑而言，当能量级别低于 50 时，飞船开始围绕黑洞旋转。当能量达到 0 时，飞船也开始失去轨道并缓慢向内移动，越来越接近事件视界。玩家通过发射卫星/探测器来收集能量，帮助飞船远离黑洞。当卫星再次被飞船捕获时，它们将从黑洞周围的辐射场中收集能量。如果飞船拥有至少 1 点或更多能量，它将开始远离黑洞向外移动。当再次积累至少 50 点能量时，飞船将停止旋转。保持固定在一个位置绝对是首选的游戏方式，因为你可以将卫星发射到“已知良好”角度，返回将维持你的能量。就这些！简短而精炼。

图 24.5 显示了游戏运行的情况。该类的源代码位于清单 24.7 中。

![](img/d41fcfb94f02022f7416ccf67661ae3f_363_0.png)

> 该游戏中模拟的黑洞总质量因子仅为 100（在 blackHole 和 superCore 对象之间），这仅比小行星和卫星大 100 倍。之所以这样做是为了游戏性，但在现实宇宙中，典型的黑洞将比典型的恒星大得多。此外，银河系中心有一个超大质量黑洞，其质量是太阳的 400 万倍！

## 清单 24.7 PlayingModule 类的源代码

```csharp
public class PlayingModule : IGameModule
{
    Game game;
    Button btnFire, btnQuit;
    Label lblAngle, lblPower;
    HSlider hsAngle, hsPower;
    Random rand;
}
```



```
Sprite background;
MassiveObject blackHole;
MassiveObject superCore;
MassiveObject ship;
float energy;
int startTime, lifetime;
MySoundEffect launchSound;
int lastLaunch, launchTime;
List<MassiveObject> objects;
```

```
public PlayingModule(Game1 game)
{
    this.game = game;
    rand = new Random();
    objects = new List<MassiveObject>();
    ship = new MassiveObject(game.Content, game.Content, game.spriteBatch);
    blackHole = new MassiveObject(game.Content, game.Content, game.spriteBatch);
    explosion = new MassiveObject(game.Content, game.Content, game.spriteBatch);
    hsAngle = new HSlider(game.Content, game.spriteBatch, game.guifont);
    lblAngle = new Label(game.Content, game.spriteBatch, game.guifont);
    hsPower = new HSlider(game.Content, game.spriteBatch, game.guifont);
    lblPower = new Label(game.Content, game.spriteBatch, game.guifont);
    btnFire = new Button(game.Content, game.spriteBatch, game.guifont);
    btnQuit = new Button(game.Content, game.spriteBatch, game.guifont);
    Reset();
}
```

```
public void Reset()
{
    startTime = 0;
    lifetime = 4000;
    lastLaunch = 0;
    launchTime = 4000;
    energy = 100.0f;
    ship.position = new Vector2(200, 240);
    hsAngle.Value = 30;
    hsPower.Value = 50;
    ship.lifetime = 250;
    ship.mass = 50;
    ship.angle = MathHelper.ToRadians(180);
    ship.rotation = MathHelper.ToRadians(90);
    objects.Clear();
}
```

```
public void LoadContent(ContentManager content)
{
    launchSound = new MySoundEffect(game);
    launchSound.Load("launch");

    background = new Sprite(game.Content, game.spriteBatch);
    background.Load("space");
    background.origin = Vector2.Zero;

    blackHole.Load("blackhole");
    blackHole.position = new Vector2(400, 240);
    blackHole.scale = 2.0f;
    blackHole.mass = 40;
    blackHole.color = new Color(255, 100, 100, 210);
    blackHole.velocityAngular = 0.1f;

    superCore.image = blackHole.image;
    superCore.position = new Vector2(blackHole.position.X,
        blackHole.position.Y);
    superCore.scale = blackHole.scale * 0.4f;
    superCore.mass = 60;
    superCore.color = new Color(200, 100, 100, 190);
    superCore.velocityAngular = 4.0f;
    superCore.origin = new Vector2(64, 64);

    //player ship
    ship.Load("ship");
    ship.mass = 20f;
    ship.scale = 0.2f;

    //angle slider
    hsAngle.SetStartPosition(new Vector2(170, 445));
    hsAngle.Color = Color.Orange;
    hsAngle.Limit = 108;

    //angle label
    lblAngle.position = new Vector2(hsAngle.X, hsAngle.Y - 40);
    lblAngle.Text = "ANGLE";

    //power slider
    hsPower.SetStartPosition(new Vector2(530, 445));
    hsPower.Color = Color.Orange;
    hsPower.Limit = 100;

    //power label
    lblPower.position = new Vector2(hsPower.X, hsPower.Y - 40);
    lblPower.Text = "POWER";

    //fire button
    btnFire.position = new Vector2(400, 440);
    btnFire.Color = Color.Orange;
    btnFire.UseShadow = false;
    btnFire.Text = "LAUNCH";
    btnFire.scaleY = new Vector2(1.5f, 0.7f);

    //quit button
    btnQuit.Text = "X";
    btnQuit.position = new Vector2(800 - 20, 480 - 20);
    btnQuit.scaleY = new Vector2(0.3f, 0.5f);
}
```

```
public void Update(TouchLocation touch, GameTime gameTime)
{
    //update user controls
    btnFire.Update(touch);
    hsAngle.Update(touch);
    hsPower.Update(touch);
    lblAngle.Update(touch);
    lblPower.Update(touch);
    btnQuit.Update(touch);
}
```

```
//update gameplay objects
blackHole.Update(gameTime);
blackHole.Rotate(gameTime);
superCore.Update(gameTime);
superCore.Rotate(gameTime);
UpdateShips(gameTime);
UpdateShip(gameTime);

//check user input
if (btnFire.Tapped)
{
    if (lastLaunch + launchTime < gameTime.TotalGameTime.TotalMilliseconds)
    {
        lastLaunch = (int)gameTime.TotalGameTime.TotalMilliseconds;
        launchSound.Play();
        CreateSatellite();
    }
}

//rotate ship with slider
float angle = hsAngle.Value * 3.9f;
ship.rotation = MathHelper.ToRadians(angle);
lblAngle.Text = "ANGLE: " + angle.ToString("N0");

//set power label
lblPower.Text = "POWER: " + hsPower.Value.ToString();

//time to add another random asteroid?
if (startTime + lifetime < gameTime.TotalGameTime.TotalMilliseconds)
{
    startTime = (int)gameTime.TotalGameTime.TotalMilliseconds;
    CreateAsteroid();
}

//user quit?
if (btnQuit.Tapped)
{
    game.gameState = Game1.GameState.TITLE;
}
```

```
public void UpdateShips(GameTime gameTime)
{
    int time = gameTime.ElapsedGameTime.Milliseconds;
    foreach (MassiveObject obj in objects)
    {
        if (!obj.alive) continue;
        obj.Update(gameTime);
        obj.Rotate();
        obj.Animate(time);

        //allow ship to collect energy satellite
        if (obj.scale >= 1.0f && obj.name == "satellite")
        {
            //when large, cause satellites to seek the ship
            obj.Attract(ship);
        }

        //reset satellite to white when seeking ship
        obj.color = Color.White;

        //look for collision with ship
        if (game.RadialCollision(obj.position, ship.position, obj.size.X, 40))
        {
            obj.alive = false;
            energy += obj.scale * 4;
            if (energy > 200) energy = 200;
        }

        if (obj.captured)
        {
            //only attract when object is near the black hole
            if (game.RadialCollision(obj.position, blackHole.position, obj.size.X, 500))
            {
                obj.Attract(blackHole);

                //touching the outer edges of the black hole?
                if (game.RadialCollision(obj.position, blackHole.position, obj.size.X, 120))
                {
                    //turn red when going through inner gravity well
                    obj.color = Color.Red;

                    if (obj.name == "satellite")
                    {
                        obj.scale += 0.1f;
                        if (obj.scale > 5.0f) obj.scale = 5.0f;
                        energy += 0.1f;
                        if (energy > 200) energy = 200;
                    }
                }

                obj.Attract(superCore);

                //object is caught by the black hole
                if (game.RadialCollision(obj.position, superCore.position, 16, 60))
                {
                    obj.captured = true;
                    //set a lifetime delay once captured
                    obj.lifetime = 3000;
                    obj.startTime = (int)gameTime.TotalGameTime.TotalMilliseconds;
                    //cause object to spin around the black hole
                    OrbitalMovement anim1 = new OrbitalMovement(
                        blackHole.position, 10 + rand.Next(40),
                        obj.rotation, -90f);
                    obj.animations.Add(anim1);
                }
            }
        }
        else
        {
            obj.color = Color.White;
        }

        //when captured, time runs out
        if (obj.lifetime > 0)
        {
            if (obj.startTime + obj.lifetime < gameTime.TotalGameTime.TotalMilliseconds)
                obj.alive = false;
        }

        //see if object has gone too far out of bounds
        if (obj.position.X < 200 || obj.position.X > 1000 ||
            obj.position.Y < 200 || obj.position.Y > 700)
            obj.alive = false;
    }
}
```

```
public void UpdateShip(GameTime gameTime)
{
    int time = gameTime.ElapsedGameTime.Milliseconds;
    ship.Update(gameTime);
    ship.Rotate();
    ship.Animate();

    //cause ship to fall into black hole
    if (ship.captured)
    {
        //update ship position
        ship.X = 400 + (float)(Math.Cos(ship.angle) * ship.radius);
        ship.Y = 240 + (float)(Math.Sin(ship.angle) * ship.radius);

        //consume energy
        energy -= 0.05f;
        if (energy > 0)
        {
            //while we have energy, try to get away
            ship.radius += 0.2f;
            if (ship.radius > 250)
                ship.radius = 250;
        }

        if (energy < 50)
        {
            //rotate ship around black hole (custom)
            ship.angle += 0.01f;
            if (energy <= 0)
            {
                energy = 0;
                ship.radius -= 0.1f;
            }
        }
    }

    //ship is caught by the black hole
    if (game.RadialCollision(ship.position, superCore.position, 64, 40))
    {
        ship.captured = true;
        ship.velocityAngular = 1.0f;
        ship.lifetime = 5000;
        ship.startTime = (int)gameTime.TotalGameTime.TotalMilliseconds;
        OrbitalMovement anim = new OrbitalMovement(
            blackHole.position,
            0, 0.4f);
        ship.animations.Add(anim);
    }

    //ship fell into black hole?
    if (ship.lifetime > 0)
    {
        if (ship.startTime + ship.lifetime <
            gameTime.TotalGameTime.TotalMilliseconds)
        {
            game.gameState = Game1.GameState.GAMEOVER;
            return;
        }
    }
}
```

```
public void Draw(GameTime gameTime)
{
    background.Draw();
    superCore.Draw();
    blackHole.Draw();
    ship.Draw();
    foreach (MassiveObject obj in objects)
    {
        if (obj.alive)
        {
            obj.Draw();
        }
    }

    btnFire.Draw();
    hsAngle.Draw();
    hsPower.Draw();
    lblAngle.Draw();
    lblPower.Draw();
    btnQuit.Draw();

    string text;
    text = "Energy + " + energy.ToString("N0");
    game.spriteBatch.DrawString(game.font, text,
        new Vector2(650, 0), Color.White);
}
```



```csharp
public void CreateAsteroid()
{
    MassiveObject obj = new MassiveObject(game.Content,
        game.spriteBatch);
    obj.Load("asteroid");
    obj.columns = 8;
    obj.totalFrames = 64;
    obj.scale = 0.1f + (float)rand.NextDouble();
    obj.size = new Vector2(60, 60);
    obj.radius = 80;

    //randomly place at top or bottom of screen
    obj.position = new Vector2(rand.Next(100, 800), -100);
    obj.velocityLinear = new Vector2(4.0f, (float)rand.NextDouble() * -6.0f);
    if (rand.Next(2) == 1)
    {
        obj.position.Y = -obj.position.Y;
        obj.velocityLinear.Y = -obj.velocityLinear.Y;
    }

    obj.scale = (0.5f + (float)rand.NextDouble()) * 0.5f;
    obj.mass = 1;
    obj.maxAngular = 0.001f;
    obj.lifetime = 0;
    obj.name = "asteroid";
    objects.Add(obj);
}
```

```csharp
public void CreateSatellite()
{
    MassiveObject obj;
    obj = new MassiveObject(game.Content, game.spriteBatch);
    obj.Load("plasma32");
    obj.position = ship.position;
    obj.mass = 1;
    obj.scale = 0.5f;
    obj.lifetime = 0;
    obj.name = "satellite";

    //calculate velocity based on ship's angle
    float accel = 1 + (float)(nsPower.Value / 10);
    float angle = ship.rotation - MathHelper.ToRadians(90);
    float x = (float)Math.Cos(angle) * accel;
    float y = (float)Math.Sin(angle) * accel;
    obj.velocityLinear = new Vector2(x, y);

    //use energy to launch satellite
    energy -= 1;

    objects.Add(obj);
}
```

## 摘要

这标志着黑洞游戏的结束，嗯，还有*整本书*！希望你享受使用 WP7 平台、模拟器和 XNA Game Studio 的过程。这些工具非常有成就感，而且价格无可挑剔！如果你有任何问题或只是想聊聊，欢迎访问我的网站 http://www.harbour.com/forum。在那里见！

## 问答

Q. 有没有办法让这成为双人游戏？

A. 在单个 WP7 设备上实现多人游戏是一项挑战，但可以使用网络来允许两名或更多玩家竞争。这需要对代码进行一些更改和添加以支持多名玩家。看着能量卫星争夺能量将会很有趣。

Q. 在添加 GUI 控件之前，这款游戏似乎更容易上手。游戏玩法可以包含触摸屏和 GUI 吗？

A. 可以。事实上，支持多种用户输入形式以迎合游戏玩家不同的游戏风格是个好主意。

## 研讨会

### 测验

- 1. 向游戏中添加新卫星的方法名称是什么？
- 2. 向游戏中添加新小行星的方法名称是什么？
- 3. 移动并吸引所有对象的方法名称是什么？

### 答案

- 1. CreateSatellite()
- 2. CreateAsteroid()
- 3. UpdateObjects()

### 练习

游戏仍有许多可以改进的地方，不仅可以微调游戏玩法，还可以更好地利用各种游戏屏幕（如选项）。尝试游戏玩法，看看你是否能想出任何新设置，使游戏玩法更加有趣。

## 索引

### SYMBOLS

- %（取模运算符）, 201
- 2D 笛卡尔坐标系，平移精灵，90

### A

- 抽象，编写可重用代码，83-85
- 自适应状态，277-299
- Alpha 通道，65
- Android（Google），WP7 硬件规格，16-17
- 到目标的角度计算，124-126
- 角速度，计算，117-118
- Apache 直升机演示，121-124
  - Sprite 类更新，119-120
- Animation 类，221-224
- Animation Mods 演示编码，226-228
- ThrobBounce 类，225-226
- 动画（精灵）
  - 动画表，198-199
  - 颜色动画
    - Animation 类，163-166
    - 颜色弹跳，174-177
    - 颜色循环，170-173
    - 纯色，167-170
    - Sprite 类，166-167
  - 帧动画
    - Animation Mods 演示，225-228
    - 颜色修改，213-218
    - 绘制帧，198-202
    - 帧率演示，202-209
    - 取模运算符（%）
      - 201
    - 空引用错误，203
    - 光栅化，197
    - Reiner's Tilesets 网站，198
    - 变换修改，218-224
  - 多个动画，编码，191-194
  - 多点触控动画演示，192-194
  - Sprite 类，189-190
  - 变换动画
    - 为 Animation 类添加支持，181
    - 编码一致性，189
    - 组合，189-194
    - 位置变换，182-185
    - 旋转变换，185-188
    - 缩放变换，186-188
    - Spin 类，190-191
    - throw 类，191-192
- Apache 直升机演示（角速度），120-124
- App Hub 网站，下载开发工具，21
- Apple
  - 游戏开发，10
  - iPhone，WP7 硬件规格，16-17
  - iTunes，开发，12
- ARM 处理器，15
- 数组，76-78
- 资产文件，将位图作为，61-63
- 音频，播放，255
- 音频内容，添加，256
- 音频演示
  - Button 类，259-260
  - 编码，260-262
- 黑洞游戏
  - MySoundEffect 类，338-339
  - 音频文件长度，确定，257
  - 加载音频文件，257
  - MySoundEffect 类，258-259
  - 简单音频播放，256
  - SoundEffect 类，256-257
  - SoundEffectInstance 类，258
  - 支持的音频文件，257

### B

- BackToFront 枚举值，SpriteSortMode 参数，233
- 基类
  - 作为 Animation 类，165-166
  - 继承，95
- 位图。另请参阅 精灵
  - 数组，76-78
  - 资产文件，将位图作为，62-63
  - 位图演示项目
    - 添加位图到，60-61
    - 创建，60
  - BMP 文件，59
  - 定义，59
  - 绘制，多个位图，74-76
  - SpriteBatch 类，63-65
  - 透明层，65, 68
  - 全局变量，限制，76-78
  - 有损压缩，59
  - 多位图演示项目，创建，75-76
  - PNG 文件，59
  - 位置变量，管理，74-76
  - Starflight - The Lost Colony，60
  - 纹理，59
- 黑洞游戏，323
  - 基础，324
  - 按钮，342-344
  - 编码，游戏玩法源代码，326-334
  - 事件视界，324
  - Game1 类，326, 344-347
  - GameModule 接口类，338
  - GameOverModule 类，339-340
  - 游戏玩法源代码，326-334
  - 目标，323
  - 重力效果，调整，347-348
  - 重力井区域，324-325
  - 逻辑，348
  - MassiveObject 类，347-348
  - MassiveObject 类调整，325-326
  - MySoundEffect 类，338-339
  - 选项，更改，340-342
  - OptionsModule 类，340-342
  - Playfield 类，334-336
  - 情节，346
  - 重置游戏玩法，338, 344-347
  - TitleScreen 类，342-344
- Blend。另请参阅 Expression Blend 4 (Microsoft)
- BMP 文件，59
- 弹跳颜色动画，174-177
- 边界碰撞检测，131-132
- 边界碰撞演示，136-139
  - 枢轴点，考虑，132
  - 缩放，考虑，133
  - Sprite 类更改，133-135
- Boundary() 方法
  - 边界碰撞检测，133-134
  - 帧动画，205
- 边界框碰撞。另请参阅 广义碰撞检测
- 确定 Silverlight 支持，27
- Button 类
  - 音频演示，259-260
  - 精灵管理，151-152
  - 存储演示，271
- Button 控件 (GUI)，281-282
- 按钮，黑洞游戏控件，342-344

### C

- 在旋转精灵中居中图像，106
- 圆形，在其中移动精灵，94-97
- 清晰地，Sprite 类创建，81-82
- 类
  - 基类继承，95
  - 定义，79
  - 组织，79
- 时钟演示，旋转变换，186-188
- ClockHand 类，旋转变换，185-188
- 碰撞
  - 边界碰撞检测，131
  - 边界碰撞演示，136-139
  - 枢轴点，132
  - 缩放，133
  - Sprite 类更改，133-135
  - 伤害评估，141-146
  - 径向碰撞检测，139-141
- 颜色动画（精灵）
  - Animation 类，163-166
  - Animation 类，174-177
  - 颜色循环，170-173
  - 纯色，167-170
  - Sprite 类，166-167
- 颜色弹跳动画，174-177
- 颜色循环动画，170-173
- 颜色修改，帧动画和，213
- CycleColorBounce 类，215-218
- 枢轴优化，214-215
- 组合动画（精灵）
  - 多动画演示，192-194
  - Sprite 类，189-190
- Conley, Ron，60
- 构造函数，Sprite 类初始化，82-83
- 内容 PC，游戏开发与，10
- 内容项目
  - 添加文件到，61
  - 定义，41
  - 字体，添加，42
  - 高亮显示，42
  - Sprite 字体，添加，42-46
- Content.Load() 方法，63, 78
- Control 类，279-280
- 控件（用户）。另请参阅 GUI
- console) 函数，98, 118
- CreateAsteroid() 方法，黑洞游戏编码，333-334
- CreateSatellite() 方法，黑洞游戏编码，333-334
- csproj 文件，XAML 和，44
- 自定义动画，219-221
- 客户需求，产品开发与，12
- 自定义项目，Expression Blend 4 (Microsoft)，26
- CycleColor 类，170-173
- CycleColorBounce 类，带颜色修改的帧动画，215-218
- Direct3D，XNA 和，30
- 目录，在隔离存储中创建，267
- DirectX，XNA 和，30
- 下载
  - 开发工具，21
  - Visual C# 2010 Express，21
- Draw() 方法
  - 黑洞游戏编码，332
  - 错误处理，87
  - 旋转精灵，105-106
- 绘制
  - 位图
    - 多个位图，74-76
    - SpriteBatch 类，63-65
    - 透明层，65, 68
  - z 索引排序，231
  - z 缓冲区渲染支持，233
  - Sprite 类，232
  - z-index 演示，234-237
- DreamBuildPlay 视频游戏控制台 (Sony)，13
- Droids (Game)，WP7 硬件规格，16-17

### E

- 编辑项目，Expression Blend 4 (Microsoft)，26
- eMbedded Visual Tools 3.0 (Microsoft)，13
- 实体分组演示，149
  - Button 类，151-152
  - 主模拟功能代码，155-157
  - 主源代码，152-155
  - 模拟群组动态，157-158
- 枚举，有限状态游戏玩法，296-298
- 错误处理，编码和，85-87
- 逃逸速度（重力模拟），312
- 事件视界（黑洞游戏），324
- 异常（编码），错误处理，85-87





Expression Blend 4 (Microsoft)
- New Project 对话框，25
项目
- 创建，25
- 编辑，26
- Visual Studio，比较项目创建，28-29

### F
文件（数据），独立存储
- 在其中创建，267-268
- 加载，269-270
- 保存，266-269
- 通过序列化写入，268-269

有限状态游戏玩法
- 自适应状态，作为基础人工智能，297-299
- 定义，295-296
- 枚举，296-298
- FLEEING 状态，298-299
- Game1 状态，306-308
- GameOverModule 类，305-306
- HIDING 状态，299
- IDLE 状态，298-299
- IGameModule 类，299-300
- OptionsModule 类，303-305
- PlayingModule 类，302-303
- RANDOM 状态，298
- 状态驱动的游戏实体行为，297
- THRUSTModule 类，300-302

FLEEING 状态（有限状态游戏玩法），298-299
fonts
- Content 项目，添加字体到，42-46
- 定义，39
- 在 XNA 项目中放大，36
- Font Demo 项目，创建，40-41
- 等宽字体，43

比例字体，43
Segoe UI Mono，43
Sprite Fonts
- 添加到 Content 项目，42-46
- 添加到 XNA 项目，32-34
- SpriteFont 类，45-46

XNA
- 定义字体，39
- 放大字体，36
- 免版税字体，44
- Sprite Fonts，32-34

for 循环，159
游戏组动态，159

foreach 循环，模拟组动态，159

帧动画
- Animation Mods demo 编码，226-228
- ThrobBounce 类，225-226

颜色修改
- CycleColorBounce 类，215-218
- 固定，214-215

绘制帧
- 计算帧位置，200
- 绘制单帧，201-202

准备动画表，198-199

帧动画演示，202-209

取模运算符 (%), 201
null 错误，203
光栅化，197

Rainer's Tilesets 网站，198

变换修改，218-219

Animation 类子类，222-224
Animation 类更新，221-222
自定义帧动画，219-221

FrameBounce 类，223-224
FrameLoop 类，223-224
FrontToBack 枚举值，SpriteSortMode 参数，233

### G
Game API，13-14
游戏开发，历史，10
Game1 类
- 黑洞游戏，326, 344-347
- Gravity 演示，318-320

Game1 演示，306-308
GameModule 接口类，黑洞游戏，338
GameOverModule 类，黑洞游戏，339-340
有限状态游戏玩法，305-306
Geo Position 演示，249-252
GeoCoordinateWatcher 类，243
GeoCoordinateWatcherSim 类，248-249
GeoLocationSim 类，245-248
手势界面，触摸屏输入，55-56
Gimp 图形编辑器，65
位图中的全局变量限制，76-78
Google Android 和 WP7 硬件规格，16-17
GPS（位置服务）
- 读取当前设备位置，243
- 定义，241
- Geo Position 演示，249-252
- GeoCoordinateWatcher 类，243
- GeoCoordinateWatcherSim 类，248-249
- GeoLocationSim 类，245-248
GeoPositionChanged 事件
- GeoCoordinateWatcher 类，248-249
- GeoLocationSim，245-248
- SampleGeoCoord 类，248
- 模拟，245-249
- 触发，245
- StatusChanged 事件，244
重力
- 模拟，311
- 调整重力效果，347-348
- BallsToWalls 游戏，324-325, 347-348
- 计算，312-313
- 逃逸速度，312
- Gravity 演示，314
  - Game1 类，318-320
  - MassiveObject 类，315-316
  - PlayingModule 类，316-318
- 重力井区域（黑洞游戏），324-325
组管理（精灵）
- 机器人垃圾收集者演示，149
- Button 类，151-152
- 操作
  - 功能代码，155-157
  - 主源代码，152-155
- 模拟组动态，157-159
GUI（图形用户界面），277
- 按钮，281-282
- Control 类，279-280
- GUI 演示，287-292
- 水平滑块控件，282-284
- 标签控件，280
- Sprite 类修改，278
- 垂直滑块控件，285-287

### H
- 斯蒂芬·霍金，324
- 隐藏属性变量，82
- HIDING 状态（有限状态游戏玩法），299
- 高亮，Content 项目，42
- 水平滑块控件（GUI），282-284

### I
- IBM PCs，游戏开发和，10
- IDLE 状态（有限状态游戏玩法），298-299
- IGameModule 类，有限状态游戏玩法，299-300
- immediate 枚举值，SpriteSortMode 参数，233
- 继承，基类，95
- 初始化 Sprite Kit，82-83
- 输入（触摸屏）
  - 输入，51
  - 手势界面，55-56
  - 多点触控输入，52-54
  - 模拟，52-54
  - TouchCollection 类，52
  - TouchPanel 类，52
- 安装 Visual Basic 2010，24
- 界面（用户界面），参见 GUI Intersects() 方法，Rectangle 结构体，132
- iPhone（Apple），WP7 硬件规格，16-17
- iPod 开发，11
- 独立存储，265
  - 加载数据文件，269-270
  - 保存数据文件，266
  - 访问文件，267
  - 创建目录，267
  - 创建文件，267-268
  - 通过序列化写入数据文件，268-269
  - Storage 演示，270
    - Button 类，271
    - 编码，271-274
- iTunes 开发，12

### J - K - L
- Label 控件（GUI），280
- 横向模式，XNA 项目，35
- 纬度（GPS），242
- 图层掩码，添加到透明图层，65, 68
- 许可，Visual Studio 2010 和，22
- 链表，模拟组动态，157-158
- 链接
- List 变量，模拟组动态，158
- 列表。参见链表
- LoadContent() 方法，62-63
  - 数组，78
  - 错误处理，85-86
- 加载
  - 将位图作为资源文件加载，62-63
  - 在独立存储中加载数据文件，269-270
- 位置服务（GPS）
  - 读取当前设备位置，243
  - 定义，241
  - Geo Position 演示，249-252
  - GeoCoordinateWatcher 类，243
  - LocationChanged 事件，242
  - 添加位置服务库，243
  - 原点，242
  - PositionChanged 事件
    - GeoCoordinateWatcherSim 类，248-249
    - GeoLocationSim，245-248
    - SampleGeoCoord 类，248
  - 模拟，245-249
  - 触发，245
  - StatusChanged 事件，244
- 经度（GPS），242
- 循环（for; foreach），模拟组动态，159
- 有损压缩，位图，59

### M
- Macintosh，游戏开发和，10
- 魔术棒工具，创建 Alpha 通道（透明图层），65
- 管理多个精灵
  - Button 类，151-152
  - 主模拟功能代码，155-157
  - 主源代码，152-155
  - 机器人垃圾收集者精灵，149-159
  - 演示，149-150
  - 精灵组动态，157-159
- 多位图演示项目，创建，75-76
- MassiveObject 类，黑洞游戏，325-326, 347-348
  - Gravity 演示，315-316
- 消息，从 XNA 项目打印，35
- 方法，重载，47
- Microsoft eMbedded Visual Tools 3.0，18
- Microsoft Expression Blend 4。参见 Expression Blend 4 (Microsoft)
- 修改
  - Animation Mods demo 编码，226-228
  - ThrobBounce 类，225-226
  - 颜色修改，帧动画，213-218
  - 变换修改，帧动画，218-224
  - ModifyFrame() 方法，绘制变换动画，220
  - 变换修改，222
  - ModifyPosition() 方法，位置变换，182
- 取模运算符 (%), 201
- 等宽字体，43
- Move() 方法，速度和，92
- 移动（平移）精灵，89-90
  - 圆形中移动，94-97
  - 指向移动方向，124-128
- MS-DOS 游戏开发和，10
- 多动画演示，192-194
- 绘制多个位图，74-76
- 多点触控输入，52-54
- MySoundEffect 类，258-259, 338-339

### N-O
- 命名空间行，XNA 编码和，80
- 新建项目对话框，Expression Blend 4，25
- Visual C# 2010 Express，查看项目模板，23-24
- XNA，31
- Nintendo DS 游戏开发和，11
  - 精灵，12
- null 错误，帧动画（精灵），203
- 选项（黑洞游戏），更改，340-342
- OptionsModule 类，黑洞游戏，340-342
  - 有限状态游戏玩法，303-305
- OrbitalMovement 类，位置变换，182-183
- 组织类，79
- 原点（GPS），242
- 原点（枢轴点）
  - 边界碰撞检测，132
  - 帧动画，颜色修改的影响，214-215
- 重载方法，47

### P-Q
- PCs
  - 游戏开发和，10
- Pocket PCs
  - ARM 处理器，15
  - 游戏开发，13-14
  - Pocket Match，14
  - Pocket Air Hockey，14-15
  - Pocket PC Game Programming: Using the Windows CE Game API (Prima-Tech)，14
  - 触控笔，12
  - WPF 开发，12-15
- Perfect Match，14
- 枢轴点（原点）
  - 边界碰撞检测，132
  - 帧动画，颜色修改的影响，214-215
- 植物大战僵尸 (PopCap Games)，11
- PlayingModule 类
  - 黑洞游戏，327-328, 349-356
  - 有限状态游戏玩法，302-303
  - Gravity 演示，316-318
- PNG 文件，59
- Pocket Air Hockey，14-15
- Pocket PC Game Programming: Using the Windows CE Game API (Prima-Tech)，14





## Pocket PCs
- ARM 处理器, 15
- 游戏开发, 13-14
- Perfect Match, 14
- Pocket Air Hockey, 14-15
- 触控笔, 12
- WP7 开发, 12-15
- 播客, 开发, 12
- PopCap Games, Plants vs Zombies, 11
- 纵向模式, XNA 项目, 35
### position transforms (sprites)
- OrbitalMovement 类, 182-183
- TransformAnimation 演示, 183-185
- 位置变量, 在位图中管理, 74-76
### PositionChanged 事件, GPS (位置服务)
- GeoCoordinateWatcherSim 类, 248-249
- GeoLocationSim 类, 245-246
- SampleGeoCoord 类, 248
- 在其中模拟, 245-249
- 在其中触发, 245
- Prima-Tech, Pocket PC 游戏编程: 使用 Windows CE 游戏 API, 14
### printing
- 消息, XNA 项目, 35
- 文本, 46-48
- 通过 z-index 排序的优先级绘制, 231
- z-buffering 渲染支持, 233
- Sprite 类, 232
### z-index 演示, 234
- 编码, 235-237
- 屏幕边缘环绕, 235
- 产品开发, 客户需求, 12
### projects
- Bitmap Demo 项目, 添加位图到, 60-61

## Content projects
- 添加文件到, 61
- 添加字体到, 42
- 添加 Sprite 字体, 42-46
- 高亮显示, 42
### Expression Blend 4 (Microsoft)
- 通过创建, 25
- 通过编辑, 26
- Font Demo 项目, 创建, 40-41
- Bitmaps Demo 项目, 创建, 75-76
### templates
- Silverlight, 27-28
- Visual C# 2010 Express, 查看项目模板在, 23-24
- XNA, 30
- Touch Demo 项目, 创建, 53-54
- 属性 (sprites), 74
- 2010 Express 窗口 (Visual C#), 23-24
- Silverlight 项目, 查看属性变量, 29
- 隐藏, 82
- 属性方法 versus, 81
- 比例字体, 43
- PSP (PlayStation Portable), 游戏开发和, 11

## R
- 径向碰撞检测, 139-141
### radians
- 旋转角度和, 118
- 速度和, 118
- RANDOM 状态 (有限状态游戏), 298
- 光栅化, 197
- Rectangle 结构体, Intersects() 方法, 132
- Reiner's Tilesets 网站, 198

## rendering, z-buffering
- 支持, 233
- 重置游戏, Black Hole 游戏, 338, 344-347
- 带抽象的鼠标代码编写, 83-85
- 机器人垃圾收集者演示 (精灵管理), 149
  - Button 类, 151-152
  - 主模拟功能代码, 155-157
  - 主源代码, 152-155
  - 模拟群体动态, 157
  - 迭代技术, 159
  - 列表对象, 158
- Rotate() 方法, 帧动画, 204
- 旋转精灵, 101
  - 居中图像, 106
  - Draw() 方法, 105-106
  - 旋转角度, 102-103
  - 旋转演示, 107-108
  - 旋转速度, 104-105
  - Sprite 类更改, 104-105
- transforms (sprites), 185-188
  - 旋转角度, 弧度, 118

## S
- SampleGeoCoord 类, 248
- 在隔离存储中保存数据文件, 266
  - 访问文件, 267
  - 创建目录, 267
  - 文件, 267-269
- 缩放边界碰撞检测, 133
- sprites, 108-114
- transforms (sprites), 185-188
- 作用域: Sprite 类创建, 81-82
- 屏幕边缘, 环绕, 235
- Sega Dreamcast 视频游戏控制台, 13
- Segoe UI Mono 字体, 43
- 序列化将数据写入文件, 268-269
- Shuttle Orbit 演示 (精灵平移), 126-128
- Silverlight 功能, 24-26
- 设计目标, 24
### Expression Blend 4 (Microsoft)
- 创建项目, 25
- 编辑项目, 26
- 新建项目对话框, 25
- 游戏开发功能, 9
- 项目模板, 27-28
- Visual C# 2010 Express, 在其中创建项目, 28-29
- Windows Phone 支持, 确定, 27
- XNA versus, 37
- sine() 函数, 98, 118
- 调整字体大小, XNA 项目, 36
### Slider controls (GUI)
- 水平滑块控件, 282-284
- 垂直滑块控件, 285-287
- sin 文件, XML 和, 44
- 纯色动画, 167-170
### Solution Explorer (Visual Studio)
- 内容项目高亮显示, 42
- Sprite 字体, 添加, 42-46
- Solutions (Visual Studio), 定义, 41
- Sony iPod 开发, 11
- PSP (PlayStation Portable), 游戏开发和, 11
- Walkman, iPod 开发, 12
- 声音, 播放, 255
  - 音频内容, 添加, 256
  ### Audio demo
  - Button 类, 259-260
  - 编码, 260-262
  - Black Hole 游戏, MySoundEffect 类, 358-359
  - 音频文件长度, 257
  - 加载音频文件, 257
  - MySoundEffect 类, 258-259
  - 简单音频播放, 256
  - SoundEffect 类, 256-257
  - SoundEffectInstance 类, 258
  - 支持的音频文件, 257
- SoundEffect 类, 256-257
- SoundEffectInstance 类, 258
- Spin 类, 190-191
- Sprite 类, 通过 z-index 排序绘制, 232
- Sprite.Animate() 方法, 自定义帧动画, 219
- Sprite.LoadContent() 方法, 219
- 处理, 85-96
- SpriteBatch 类, 绘制位图, 63-65
- SpriteBatch.Draw() 方法, 231
### sprites
- 动画表, 198-199
- 动画, 合并
  - Multiple Animation 演示, 192-194
  - Sprite 类, 189-190
- 圆形, 在其中移动, 94-97
- 颜色动画
  - Animation 类, 163-166
  - 颜色反弹, 174-177
  - 颜色循环, 170-173
  - 纯色, 167-170
  - Sprite 类, 166-167
- cosine() 函数, 98
- 字体
  - 添加到 Content 项目, 42-46
  - 添加到 XNA 项目, 32-34
  - SpriteFont 类, 45-46
- 帧动画
  - Animation Mods 演示, 225-228
  - 自定义, 213-218
  - 绘制帧, 198-202
  - Frame Animation 演示, 202-209
  - 取模运算符 (%), 201
  - null 错误, 203
  - 光栅化, 197
  - Reiner's Tilesets 网站, 198
  - 转换修改, 218-224
- 组管理
  - Bullet 类, 151-152
  - Bullet 模拟功能
    - 主源代码, 155-157
    - 主源代码, 152-155
  - 机器人垃圾收集者演示, 149-159
  - 模拟群体动态, 157-159
- 指向移动方向
  - 计算到目标的角度, 124-126
  - Shuttle Orbit 演示, 126-128
- 属性, 74
- 旋转, 101
  - 居中图像, 106
  - Draw() 方法, 105-106
  - 旋转角度, 102-103
  - 旋转演示, 107-108
  - 旋转速度, 104-105
  - Sprite 类更改, 104-105
- 缩放, 108-114, 133
- sine() 函数, 98
### Sprite class
- 清晰度, 81-82
- 颜色动画, 166-167
- 创建, 79-80
- 错误处理, 85-87
- Frame Animation 演示, 202-206
- GUI 控件修改, 278
- 初始化, 82-83
- 作用域, 81-82
- 通过继承编写可重用代码, 83-85
- SpriteBatch 类, 73
- SpriteBatch.Draw() 方法, 74
- SpriteBatch.End() 方法, 74
### transform animations
- 向 Animation 类添加支持, 181
- 编码一致性, 189
- 位置转换, 182-185
- 旋转转换, 185-186
- 缩放转换, 186-188
- Spin 类, 190-191
- Throb 类, 191-192
- 平移 (移动), 89-90, 94-97
- 速度, 91-94
  - 计算角速度, 117-124
  - 弧度和, 118
- z-index 排序, 通过优先级绘制, 231
- 缓冲区渲染器支持, 233
- Sprite 类, 232
- z-index 演示, 234-237
- SpriteSortMode 参数, 枚举值, 233
- Starflight – The Lost Colony, 60
- StatusChanged 事件, GPS (位置服务), 244

- 存储 (隔离), 265
  - 加载数据文件, 269-270
  - 保存数据文件, 266
  - 访问文件, 267
  - 创建目录, 267
  - 创建文件, 267-268
  - 通过序列化写入数据文件, 268-269
- Storage 演示, 270
  - Button 类, 271
  - 编码, 271-274
- 结构体 (structures), 81, 132
- 触控笔, 12

## T
- Tapped() 方法, 152
### templates
- 查看新项目模板, 23-24
### project templates
- Silverlight, 27-28
- XNA, 30
### text
- 向 Content 项目添加 Sprite 字体, 42-46
- 添加到 Content 项目, 42
- 创建 Font Demo 项目, 40-41
- 定义, 39
- 等宽字体, 43
- 比例字体, 43
- Segoe UI Mono, 43
- SpriteFont 类, 45-46
- XNA 免版税字体, 44
- 打印, 46-48
- Texture 枚举值, SpriteSortMode 参数, 233
- 纹理, 位图, 59
- Throb 类, 191-192
- ThrowBounce 类, 225-228
- TitleScreen 类, 342-344
- TitleScreenModule 类, 300-302
- ToString() 方法, 134
- Touch Demo 项目, 53-54
- 触摸屏输入, 51
  - 手势界面, 55-56
  - 多点触控输入, 52-54
  - 模拟, 52-54
  - TouchCollection 类, 52
  - TouchPanel 类, 52
### transform animations (sprites)
- Animation 类, 添加转换支持到, 181
- 编码一致性, 189
- 合并 Multiple Animation 演示, 192-194
- Sprite 类, 189-190
### possible transforms
- OrbitalMovement 类, 182-183
- Transform Animation 演示, 183-185
- 旋转转换, 185-188
- 缩放转换, 185-188
- Spin 类, 190-191
- Throb 类, 191-192
- 转换修改, 帧动画, 218
  - Animation 类子类, 222-224
  - Animation 类更新, 221-222
  - 自定义帧动画, 219-221
### transforming sprites
- 圆形, 在其中移动精灵, 94-97
- 旋转, 101-108
- 缩放, 108-114
- 平移精灵, 89-90
- 速度, 91-94
- 平移 (移动) 精灵, 89-90
  - 计算角速度, 117-124
  - 在其中移动, 94-97
  - 指向移动方向, 124-128




## transparency layers
- alpha 通道，创建，65
- 使用 alpha 通道绘制位图，65, 68
- 图层蒙版，添加，65, 68

## trigonometry
- 三角函数，121

## U
- 《壳中宇宙》，324
- Update() 方法，黑洞游戏编码，328-332
- 用户控件。另请参见 GUI
- 用户输入，触摸屏输入，51
  - 手势界面，55-56
  - 多点触控输入，52-54
  - 模拟，52-54
- TouchCollection 类，52
- TouchPanel 类，52
- using 语句，XNA 编码和，80

## V
- 变量
  - 位图中的全局变量限制，76-78
  - 位置变量，在位图中管理，74-76
- 速度
  - 角速度，117-118
  - Apogee 直升机演示，121-124
  - Sprite 类更新，119-120
  - 重力模拟，313
  - 弧度和，118
  - 精灵，91, 94, 104-105
- 垂直滑块控件 (GUI)，285-287
- 查看
  - Visual C# 2010 Express 中的项目模板，23-24
  - Silverlight 项目中的属性窗口 (Visual C# 2010 Express)，29
- Visual Basic 编程，24
- Visual Basic 2010 Express，安装，24
- Visual C# 2010 Express
  - 下载，21
  - 新建项目对话框，查看项目模板，23-24
  - Silverlight 窗口，在 Silverlight 项目中查看，29
  - Silverlight，在其中创建项目，28-29
- Visual Studio
  - Expression Blend 4，28-29
  - 免费版，22
  - 授权，22
  - Silverlight，项目模板和，27-28
  - 解决方案资源管理器，42-46
  - 解决方案，定义，41
  - XNA Game Studio 4.0，查找，21

## W
- Walkman (Sony)，iPod 开发，12
- Web 浏览器，确定 Silverlight 支持，27
- Windows CE，13
- Windows Mobile
  - 历史，15-16
  - WP7 开发，13
- Windows Phone 6.5，支持，12
- WP7 (Windows Phone 7)
  - 硬件规格，16-17
  - 历史，11-16
- 屏幕边缘环绕，235
- 通过序列化将数据写入数据文件，268-269

## X
- Xbox 360，11, 24
- XML
  - csproj 文件，44
  - sln 文件，44
  - 支持，266
- XNA (XNA Game Studio 4.0)
  - 资产文件，将位图加载为，61-63
  - Bitmap Demo 项目，60-61
  - Direct3D 和，30
  - DirectX 和，30
  - 通过 Visual Studio 2010 查找，21
  - 字体，39, 44
  - 命名空间行和 XNA 编码，80
  - 新建项目对话框，31
  - 项目
    - 添加 Sprite 字体，32-34
    - 创建，31, 34-36
    - 放大字体大小，36
    - 横向模式，35
    - 纵向模式，35
    - 在屏幕上打印消息，35
  - 模板，30
  - Silverlight 与，37
  - 文本，打印，46-48
  - using 语句和 XNA 编码，80
  - Visual Studio 2010 和，21

## Y-Z
- Z 缓冲，渲染支持，233
- z-index 排序
  - 优先级绘制，231
  - Z 缓冲的渲染支持，233
  - Sprite 类，232
  - z-index 演示，234-237

## Sams Teach Yourself
### 当你只有时间寻找答案时

![](img/d41fcfb94f02022f7416ccf67661ae3f_383_0.png)

无论您的需求是什么，无论您的时间框架如何，都有一本 Sams Teach Yourself 图书适合您。以 Sams Teach Yourself 图书为指南，您可以在尽可能短的时间内快速掌握几乎任何新产品或技术——保证。使用计算机学习新事物不应该枯燥或耗时。Sams Teach Yourself 让学习任何事物都变得快速、轻松，甚至还有一点乐趣。

- 24 小时学会 ASP.NET 4.0
  Scott Mitchell
  ISBN-13: 9780672333057
  ![](img/d41fcfb94f02022f7416ccf67661ae3f_383_1.png)

- 24 小时学会 SharePoint Foundation 2010
  Mike Walsh
  ISBN-13: 9780672333163
  ![](img/d41fcfb94f02022f7416ccf67661ae3f_383_2.png)

- 24 小时学会 ADO.NET Entity Framework
  Paul Kimmel
  ISBN-13: 9780672330537
  ![](img/d41fcfb94f02022f7416ccf67661ae3f_383_3.png)

- 24 小时学会 Visual Basic 2010
  James Foxall
  ISBN-13: 9780672331138
  ![](img/d41fcfb94f02022f7416ccf67661ae3f_383_4.png)

- 24 小时学会 Windows Workflow Foundation
  Robert Eisenberg
  ISBN-13: 9780321486998

![](img/d41fcfb94f02022f7416ccf67661ae3f_384_0.png)

## 免费在线版

购买《24 小时学会 Windows Phone 7 游戏编程》即可通过 Safari Books Online 订阅服务获得 45 天的免费在线版访问权限。几乎所有 Sams 图书均可通过 Safari Books Online 在线阅读，此外还有来自 Addison-Wesley Professional、Cisco Press、Exam Cram、IBM Press、O'Reilly、Prentice Hall 和 Que 等出版社的 5000 多本其他技术图书和视频。

Safari Books Online 允许您搜索特定答案、剪切和粘贴代码、下载章节，并跟上新兴技术的步伐。

## 在 www.informit.com/safarifree 激活您的免费在线版

- > 步骤 1：输入优惠券代码：TPWOLCB。
- > 步骤 2：新 Safari 用户，完成简短的注册表单。Safari 订阅者，只需登录。

如果在 Safari 上注册或访问在线版时遇到困难，请发送电子邮件至 customer-service@safaribooksonline.com

![](img/d41fcfb94f02022f7416ccf67661ae3f_384_1.png)
