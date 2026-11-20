# Unity 3D C# 编程学习 第2版





![](img/c2d973d966e3bd0374c67db0671bafd0_0_0.png)


![](img/c2d973d966e3bd0374c67db0671bafd0_18_0.png)

## 泰勒·弗朗西斯

泰勒·弗朗西斯集团

http://taylorandfrancis.com

## 1 引言：本书讲述的内容

本书的编写旨在帮助任何人上手一门现代编程语言并高效开发。你将能够从零开始在 Unity 3D 中制作一个简单的游戏。读完本书后，你将掌握基本技能，最终能够成为一名合格的 Unity 游戏程序员，或者至少了解读写代码所涉及的内容。

开始之前，你应当具备基本的计算机操作技能。做好准备；你需要一台能够运行现代软件并联网的现代 Windows 或 OSX 计算机。读完本书后，你应当掌握所需知识，对继续深入学习充满信心。

每一章都包含按章节和部分组织的示例代码。我们将尝试从典型游戏的基本功能入手，制作一个有趣的项目，了解基础游戏如何扩展，并初步了解大型项目所涉及的内容。

### 1.1 为什么读书：本书是否适合你

你可以上网寻找视频和教程来学习；然而，在按顺序、在同一地点学习方面存在劣势。大多数互联网视频或教程网站可能会浅尝辄止，或过分纠结于某个主题。你可以跳过前面内容，但那样你付费图什么？

在线内容通常简短，对任何给定主题都不深入。它可能不完整，或仍在制作中。你常常需要等待数周才能等到下一个视频或教程发布。你需要知道，学习过程本身应该让你感到兴奋。否则，你将很难读完本书。学习任何新技能都需要大量耐心。

我记得曾问一位专家程序员如何学习编程。他让我写一个编译器。当时这似乎很不公平，但现在我明白了他为什么这么说。这就像告诉一个想学开方程式赛车的人去参加比赛。在这两种情况下，“学习”部分都被排除在过程之外了。

很难告诉一个想学写代码的人从哪里开始。然而，这一切确实始于你学习的准备。你的动机必须超出本书的内容。你对编程是什么可能也有一些先入为主的观念。我无法改变这一点，但如果你发现与已有知识相悖的情况，应该愿意改变对这个话题的看法。保持开放的心态。

作为游戏开发者，你应该觉得制作游戏，或者仅仅是学习如何制作游戏，和玩游戏一样有趣。如果你的主要目标只是制作多年来脑海中构思的那个游戏，那么你可能会遇到问题。如果学习 C# 只是制作游戏路上的绊脚石，你可能会觉得本书枯燥乏味。

计算机艺术家常常认为编程是一门与艺术不兼容的技术学科。我认为事实恰恰相反。编程是一门艺术，就像文学和设计是艺术一样。编程只是有很多需要理解的晦涩规则，任何东西才能运作。

不，编程并不难学。编写一款大型多人在线角色扮演游戏相当困难。学习如何编写简单行为并不难；就像绘画一样，你从绘制球体和立方体等基础开始。经过大量练习，你将能够创作出真正的艺术作品。这也适用于编写代码，也就是说，你从基本计算开始，然后进入驱动复杂游戏的逻辑。





#### 1.1.1 我需要知道数学吗？

心中牢记复杂规则，编程是否需要复杂数学知识？除非你在编写数学软件，否则只需要一点几何知识。此处的大多数示例仅使用少量数学来实现其目的。数学和编程在方法论上确实有相当大的重叠。

学校教授的数学提供一种“最佳”解决方案。编程结果的表现有点像数学证明，但证明本身并不只是另一部分数学。相反，你的代码证明意味着你的僵尸会追逐人类。计算机已经为你完成了所需的大部分数学工作。你只需要知道使用什么数学，然后代入正确的变量即可。

#### 1.1.2 编程作为一种表达形式

编程中单词与含义之间存在更深层的联系。这种联系更具机械性，但同时也灵活。在编程语言方面，程序员喜欢称其为“表达力”。

在文学作品中写作时，你推断出大部分甚至所有含义。在编程中，如果推断不是隐含的，那么你就可以自由地为单词定义自己的含义，并自由地创造新词。

艺术与代码的一种常见融合出现在电子游戏中。每当角色能够相互反应并对用户交互做出反应时，都能传达更丰富的体验。艺术家、动画师或环境设计师应当具备向观众传达更丰富体验的能力。角色艺术家可以向观众展示一个怪物；但要真正体验这个生物，怪物应该对观众做出怒视、咆哮和攻击的反应。

#### 1.1.3 带灯光的舞台游戏

为此，我们将使用 Unity 3D，一个游戏引擎。如果你要写一出戏，你不必为你的表演建造礼堂。建造灯光并发电来运行它们会分散你写戏的注意力。剧作家通常不会从零开始建造灯光和礼堂，而且有很多场地可以用作你的舞台，这就是游戏引擎的用武之地。

像 Unity 3D、Unreal Engine、Crytek，甚至 Game Maker 或 Godot 这样的游戏引擎，为你内置了许多基本游戏和数学相关功能。它们是现成的舞台，让你能专注于制作游戏。渲染和物理所需的代码已经为你完成。

### 1.2 个人信息

我于20世纪90年代开始为Atari清理精灵图。那时候工作资格基本上就是拥有Photoshop和一块Wacom数位板。哦，时代变化真大！

我曾为许多不同的游戏工作室工作，作为一名艺术家，涉足2D和3D领域。我接触过许多不同的软件包，包括Mac上的Strata 3D和SGI（Silicon Graphics International，硅图国际公司）上的Alias（PowerAnimator），还有许多其他软件。我喜欢学习新的3D建模、渲染和动画应用程序。在担任艺术家期间，我使用了Maya，一个流行的3D建模软件包。在使用Maya期间，我接触到了Maya嵌入式语言（MEL）脚本。今天我使用带有Python的Modo。

在担任角色绑定师和技术美术之后，我学习了许多编程语言，包括MAXScript、MEL和Python，这些语言帮助我为同行艺术家编写工具，以加快生产速度。

我最终转为以程序员为主要工作职能。我使用UnrealScript（一种类似JavaScript的编程语言）在Unreal中为Microsoft编写原型。这个游戏工作室由John Gaeta和Peter Oberdorfer经营，他们是获奖的电影特效导演。

我作为艺术家开始职业生涯，然后成为技术美术，最后成为程序员。这似乎是像我这样的一小部分3D艺术家中常见的趋势。我认识不少走过同样职业道路的人。

在从艺术家转型为程序员的过程中，我发现几乎没有帮助、文档、网页或类似资源来完成从艺术家到程序员的转型。许多人认为你要么本来就是程序员，要么对这种转型不感兴趣。在与我当时的女朋友——现在的妻子——就什么是变量进行长时间讨论后，我决定是时候写一本书了。

### 1.3 计算机编程简史：编程是如何产生的

深入了解计算机的内部工作原理，可能有助于理解为什么以及如何将某些文本转换为计算机指令。构成C#或任何其他编程语言的单词会被转换成所谓的字节码。熟练的程序员往往更了解自己计算机的内部工作原理。像任何行业或学习的技能一样，你对工具工作原理了解得越多，就越能更好地理解整个过程。要理解编程工具之所以现在这样工作，源于了解它们过去是如何工作的。要理解当前工具是如何出现的，意味着要了解一些计算机历史以及计算机过去是如何工作的。

### 1.3.1 机械计算机

第一台可编程计算机可以说是查尔斯·巴贝奇在1820年代建造的巴贝奇机器。它由数以万计的运动部件组成，重达数吨，是一台巨大的机械计算器，能够显示31位数字。它被称为差分机。1824年，巴贝奇利用他巨大的计算器，为更正一组用于绘制行星在天空中运动的表格，赢得了英国皇家天文学会颁发的金质奖章。1833年，一位名为奥古斯塔·埃达·金·洛夫莱斯的伯爵夫人，通常称为艾达·洛夫莱斯，在一次聚会上遇到了巴贝奇，并在那里被介绍给了差分机。几年后，显然她对这台机器的理解比查尔斯本人还要深。尽管她是洛夫莱斯伯爵的家庭主妇，但她撰写了关于差分机运行及其升级版分析机的若干文档。由于她在差分机及其文档方面的工作，她常被认为是第一位计算机程序员。

### 1.3.2 逻辑

1848年，乔治·布尔向我们介绍了布尔逻辑。从差分机到第一台通用可编程计算机出现，中间隔了近一个世纪。多亏了乔治，今天我们的计算机使用二进制（1和0）进行计数，我们的软件以真或假来思考。1887年，多尔·尤金·费尔特制造了一台带按钮的计算机器；多亏了他，我们的计算机有了键盘。在19世纪90年代，一台穿孔卡片机使用打有孔的纸片来表示1和0，以记录美国人口普查。那时它节省了200万美元和6年的工作时间。曾有一段时间存在二进制计算机。1840年，托马斯·福勒制造了一台竞争性的机械计算机，它使用-1、0和+1进行工作。即使在1958年，苏联也制造了一个电子版本，但其实用性不如二进制，因为二进制更容易构建且耗电更少。在20世纪，在尼古拉·特斯拉和亚历山大·格雷厄姆·贝尔之间，随着晶体管的发明，现代计算机即将问世。1936年，康拉德·楚塞制造了Z1计算机；另一台类似巴贝奇的机械计算机，但这次它使用了一条打有孔的纸带，就像穿孔卡片机一样。他后来继续制造了1941年的Z3。

### 1.3.3 计算机科学

在20世纪40年代，英国计算机科学家艾伦·图灵设计并制造了一种名为Bombe的加密消息解码机，它使用电机械开关来帮助盟军在第二次世界大战期间。

在20世纪30年代到50年代之间，图灵向计算机科学家指出，计算机在理论上可以解决任何可计算的问题，他将这一概念称为图灵完备性。所有这些组件都在指向我们的现代计算机。

在20世纪40年代中期，约翰·冯·诺依曼借助他的理论证明，计算机可以使用简单的组件构建。这样一来，控制硬件的软件就可以添加复杂的行为。多亏了特斯拉和贝尔，Z3完全由电子元件组成。它在计算过程中首次使用了逻辑，使其成为第一台完整的图灵完备计算机。1954年，德州仪器的戈登·蒂尔引入了基于硅的晶体管，这是构建当今每台计算机都在使用的固态电子设备的关键组件。

### 1.3.4 软件的起源

Z3使用Plankalkül进行编程，这是楚塞在完成机器构建后不久发明的第一种高级编程语言。1952年，格蕾丝·霍珀创建了第一个编译器软件，可以将人类可读的单词转换为机器操作。程序员第一次不需要知道晶体管在硬件中是如何工作的，就能为计算机构建可运行的软件。这使计算机编程面向了全新的受众。

在20世纪50年代到70年代之间，计算机及其受众在复杂性和能力方面都在增长。1958年，约翰·麦卡锡在麻省理工学院（MIT）发明了LISP（LISt Processor的缩写）。面向对象编程出现在1967年的Simula 67中。命令式和过程式编程出现在1970年的Pascal中。

### 1.3.5 现代计算机语言

贝尔实验室由贝尔在20世纪20年代创立，于1967年雇佣了丹尼斯·里奇。1974年，里奇发布了C编程语言，它已成为最流行的计算机编程语言。1983年，比雅尼·斯特劳斯特鲁普将C++引入为“带类的C”。

2001年，微软发布了C#，它结合了多种编程语言范式，汲取了C、C++、LISP、Haskell等语言的概念，并将这些思想和概念融合到一种语言中。今天，C#处于第七个主要修订版，而C++处于第十七个修订版。C#是一种不断发展的语言，具有新特性和新概念。每次修订都使语言更加灵活，最重要的是，更具表达力。

### 1.3.6 计算机语言的未来

国际商业机器公司（IBM），一家成立于20世纪20年代的美国公司，目前正在利用近一个世纪前发现的粒子物理学来研发新技术。现代自旋电子学源于20世纪20年代末德国物理学家的工作。

如果没有粒子物理学以及像弗里德里希·赫尔曼·洪德这样的物理学家，我们就不会理解量子隧穿效应，固态存储或通用串行总线（USB）闪存盘也不会存在。在发现并确认希格斯玻色子之后，你可能会问“何必费事？”这个问题在未来一百年内可能得不到很好的答案，但它是值得的。

C#不是最后一种计算机语言；最近刚刚引入了许多其他语言。谷歌专门为开发Android应用推出了Kotlin，苹果为其iOS平台推出了Swift。微软也不甘示弱，推出了Q#用于量子计算的未来。

使用Q#进行游戏开发不太可能，至少目前不太可能。编程语言在不同学科中有优势和劣势。编程语言的目的是允许人类可读的文本转换为在计算机CPU上运行的指令。

## 1.4 C#：一种灵活的编程语言

有很多编程语言，每种语言都是为了完成不同的角色而创建的。当今使用的现代编程语言通常按其范式来描述。范式可以解释为一种写作风格；每种风格遵循一套不同的规则。





## 1.4.1 C# 范式

在诗歌中，俳句遵循 5-7-5 音节节奏。十四行诗遵循抑扬格五音步，每行 10 个音节，并按特定模式押韵。并非所有散文都需要像俳句那样以押韵结尾，但许多散文确实如此。押韵和节奏是诗歌中使用的范式。

现代编程范式包括面向对象、函数式、命令式和逻辑编程。有些编程语言会同时使用其中一种或多种范式。例如，F# 是一种命令式、面向对象和函数式语言。然而，Haskell 是纯函数式的。

C#（读作“see sharp”）是多种不同范式的组合。正如名称所暗示的那样，C# 是一种 C 风格语言，主要使用面向对象范式来表达。C# 如何表达其不同范式，以及你选择如何使用它编写代码，很大程度上取决于你。由于这种灵活性，C# 提供了远远超出游戏开发的各种用途。

你可能听说过 C++，另一种多范式语言。它通常被需要对内存管理和最终产品的许多其他方面进行详细控制的程序员使用。这种对细节和设计的关注是生产精良最终产品所必需的。

C# 是一种命令式语言，也就是说，它按顺序执行操作。它也是面向对象的，因此每个对象都可以自行执行操作。最后，它也是内存托管的，也就是垃圾回收，因此你的计算机内存会为你组织好。但是，如果你需要那种控制级别，它确实提供了管理内存的灵活性。同样，C++ 最近也添加了垃圾回收功能以与 C# 匹配。

## 1.4.2 Unity 3D：游戏引擎简史

游戏引擎基本上是一种软件，提供构建视频游戏时常用的许多基本功能。大多数游戏引擎允许通过导入在第三方软件（如 Blender、3D Studio Max 或 Maya，如果你买得起的话）中生成的文件来渲染 2D 或 3D 形状。游戏引擎中常见的另一个功能是能够为游戏引擎编写可运行的软件。Unity 3D 允许你使用 C# 编写软件来运行你的游戏。

3D 游戏引擎在通用计算领域的历史相对较短。它们的发展迅速而迅猛。始于 20 世纪 90 年代左右，486 处理器终于进入了普通大众，作为一种足够快的处理器，让每个人都能玩 3D 游戏。或者至少是伪 3D，即以三维几何形状绘制的 2D 图像。真正的 3D 多边形技术还需要几年时间才能进入普通人的桌面。

伪 3D 用于描述倾斜和缩放平面精灵或 2D 图像，使其看起来像是在 3D 空间中。真正的顶点变换直到 1995 年才出现在 PC 上的流行视频游戏引擎中，例如《雷神之锤 1》。这在很大程度上得益于更快、更强大的图形处理器。模组社区采用了《雷神之锤 1》并创建了许多新插件和完全转换。

当强大的图形处理单元（GPU）推出时，它为更多 3D 游戏的出现打开了闸门。起初，这些游戏只能在价值数百万美元的计算机上运行，但得益于 20 世纪 90 年代末的 3dfx、Nvidia、Matrox 和 ATI，GPU 迅速成为任何 3D 游戏的必备条件。当时，由约翰·卡马克运营的 id Software 迅速成为 3D 游戏引擎技术的前沿，随着《雷神之锤 2》引入了许多概念，如样条曲面、复杂阴影和光照。

大约在 1998 年，Epic Games 的虚幻引擎和 Valve Software 的 Source 引擎随着《虚幻竞技场》和《半条命》的推出而兴起。更多模组和转换涌现出来。许多成功的游戏修改，包括《反恐精英》，后来成为 Valve Software 多年来发布的最受欢迎的在线多人游戏之一。

在专用 GPU 和廉价 RAM 可用之前，计算机没有足够的空闲资源来支持带有编辑工具的游戏引擎。通常游戏本身就占用了计算机的大部分资源，几乎没有空间用于任何额外功能，例如粒子编辑器或即时编译。模组社区影响了商业领域，使虚幻 2 和 Source 更加模组友好。

Garry's Mod 和虚幻编辑器通过添加大量用户友好的工具改变了游戏引擎的制作方式。许多用户专门购买游戏来“模组”，即修改并创建新游戏。

毫不奇怪，在这个时候，许多游戏引擎涌现出来，以迎合模组社区和独立游戏开发者。大型游戏引擎因专注于大型发行商而变得头重脚轻。RenderWare 和 Gamebryo 等公司发现自己定位不佳，难以与专注于独立开发者（如 Unity 3D）的新来者竞争。

考虑到独立游戏开发者，许多游戏引擎专注于经济性和跨平台开发。Game Maker、虚幻引擎和当然还有 Unity 3D 等工具，让更多人能够在不需要以前游戏制作所需的数百万美元投资的情况下学习和构建游戏。

## 1.4.3 为什么使用 Unity 3D 学习？

制作游戏比制作会计软件更有趣。

有趣地学习比取得高分更重要。考试后，你基本上会忘记通宵学习的痛苦以及学习的目的。因此，没有理由让学习变成苦差事，因为学习不应该枯燥。

一旦学习变成娱乐，课程就变成了你想要记住的东西。作为一种有趣的体验，你会更长久地记住这段经历。我发现，学习如何编写游戏人工智能（AI）和行为是保留编程经验的最佳方式。

编程课程通常使用生硬的图表和简单的数学问题来教授，几乎没有或没有直接或明显的实际用途。你实际上有多少次需要知道两列火车以不同速度从两个不同城市出发会在哪里相遇？经验表明，读者对任何涉及绩点平均分或从纽约出发的火车的示例都会失去兴趣。

Unity 3D 通过爆炸东西来提供示例。微积分和向量分析通常使用网格和线条来解释。这些概念被缺乏意义或应用的抽象图片所掩盖。在这种情况下，我们将使用数学来求解坏人需要在哪里投掷手榴弹才能击中移动目标。

最后，我们将同时获得帮助构建游戏的知识以及在 Unity 3D 之外编写软件所需的技能。运气好的话，我们在学习过程中也会玩得开心。其中一些示例甚至可能帮助你的数学课。

Unity 3D 还为我们提供了一整套工具，我们可以快速轻松地在代码中使用。这些工具是 Unity 3D 应用程序编程接口（API）的一部分。Unity 3D API 包含许多有用的东西，例如常用例程、数据结构和类。API 的这些部分通常被称为库。我们将在剩余章节中学习所有这些含义。

## 1.4.4 Unity 3D 如何使用 C#？

不久之后，Unity 3D 支持三种编程语言。首先是 Boo，随后是 JavaScript，然后是 C#。截至最新版本的 Unity 3D，C# 被视为主要或一流的编程语言。JavaScript 和 Boo 都已被淘汰。

总的来说，C# 在许多开源项目中获得了越来越多的支持，并且拥有不断增长的用户基础。维护 .NET Core 的 .NET 基金会是一个在多个平台上受支持的开源项目。

你可能会惊讶地发现，编程语言有版本号。每种语言的每个新版本都带来新功能。就本书撰写时而言，Unity 2018 及更高版本支持 .NET 4.7，即 C# 7.0 版。这意味着什么？其实并不简单。微软创建了 .NET（dot net）：一个框架或标准化环境，代码可以在其中用更少的框架完成常见任务。在没有框架的情况下使用软件通常意味着重新发明已经写过多次的代码。该框架也旨在易于扩展。Unity 3D 包含许多与游戏相关的附加功能，以帮助更轻松地构建游戏。





The progression looks something like this table:

| 日期 | C# 版本 | .NET 版本 | Unity 版本 |
| :--- | :--- | :--- | :--- |
| 2002 年 1 月 | C# 1.0 | .NET 1.0 | |
| 2003 年 4 月 | C# 1.2 | .NET 1.1 | |
| 2005 年 11 月 | C# 2.0 | .NET 2.0 | |
| 2007 年 11 月 | C# 3.0 | .NET 3.5 | Unity 3D 4.1 |
| 2010 年 4 月 | C# 4.0 | .NET 4.0 | Unity 3D 5.6 |
| 2012 年 8 月 | C# 5.0 | .NET 4.5 | |
| 2015 年 7 月 | C# 6.0 | .NET 4.6 | Unity 3D 2017.1 |
| 2017 年 3 月 | C# 7.0 | .NET 4.7 | Unity 3D 2018.1 |
| 2017 年 8 月 | C# 7.1 | .NET 4.7.1 | |

As new versions of .NET were introduced, the language that went along with it was also upgraded, though with different version numbers. Confusing? Yes. Unfortunately, to add to the confusion there's also three versions of .NET that include: .NET Standard, .NET Framework, and .NET Core. The difference between these have no effect on what we'll be learning in this book, so I'll leave that research up to you to do on your own. For now, we're not so concerned with the version of either so long as the features we learn about the C# language work within the context of Unity.

C# is used by a large community of general application programmers, not just game engineers. Unity is also a cross-platform game engine, and a developer working on either OSX or Windows can both share and use files for Unity 3D. C# is the same on both Mac and PC as well as Android and iOS for mobile, so there is no concern over what operating system you're going to use.

## 1.4.4.1 如何指示 Unity 3D 执行操作

Unity 3D 和 Microsoft Visual Studio 将是我们的集成开发环境（IDE）。IDE 有多种不同的形式。许多专业的 Windows 程序员使用 Visual Studio，而 Apple 开发者通常在 OSX 上使用 Xcode。Microsoft 也为 OSX 提供了 Visual Studio。IDE 提供了许多工具，通过高亮显示代码行并自动完成许多常见重复任务，使编程更加容易。

When it comes to learning about the nuts and bolts of programming, you're basically learning about how your computer thinks, or in more general terms, how your computer does what it is told. Somewhere along the way you'll realize how unintelligent your computer is and how smart good programmers are. Programming is basically writing detailed instructions on what to do and when. In short, get data then do something with the data. A big part of programming is figuring out where to get information, we'll call this data management. Then you use logic to determine what to do with the data once you have it. Programming logic is organized into algorithms found in statements organized into functions.

Unity 3D 提供工具，让你通过代码移动角色和对象。这些资产都作为独立文件或实体存在于项目目录中，你可以通过代码控制它们。Unity 3D 提供场景来为你的资产（3D 模型、用于爆炸、火焰和其他特效的粒子系统）提供结构，并提供创建和编辑所有这些内容的工具。很大程度上，你需要自行学习这些不同的系统，但本书涵盖了代码部分。

Unity doesn't provide a set of 3D modeling or 2D image editing tools. For this you'll want to find something like Blender 3D which is free or use another 3D modeling and texturing tools set. You'll also want to look into Gimp or Dogwaffle to paint 2D images to import into Unity.

## 1.5 什么是编程？

It's all about writing code.

Programming is a process in which we organize data and use logic to do something with the data. The data is everything a computer can store; they can range from numbers to zombie characters in a video game. You do this by writing text into many files called source code. Source code written into text files replaces punch cards used by the computing machines half a century ago.

When data is combined with logic and then written into a single file, it's called a class. Classes are also data and, as such, can be managed with more logic. Classes are used to create objects in the computer's memory and can be duplicated to have a life of their own.

Classes are used to build objects. Each piece of data within the class becomes a part of that object. Different chunks of data inside of a class are called class members. Class members can also be chunks of logic called functions or methods. If that is not clear right now, don't worry, we'll go into detail on that in Chapter 2.

Objects created from a class are called instances. In a game with a horde of zombies, each zombie is duplicated or instantiated from a zombie class. Each zombie has unique values for each attribute or data element in the class. This means hit points and positions are unique for each duplicate zombie object.

Similar to families, objects can inherit properties from one another. The child, sometimes called a subclass, inherits attributes from its parent. For instance, the child created from a zombie may inherit the parent's hunger for brains. To be useful, the child zombie can also add new objects and change the objects it inherited from its parent class. As a result, now the zombie child might have tentacles that the parent didn't have.

Objects talk to each other through events and messages. Shooting at zombies can create an event, or in programmer terms, it "raises" an event. The bullet impact event tells the zombie class to then take necessary steps when hit by a bullet. Events command the class to take actions on its data, which is where functions come in.

Functions, also known as methods, are sections of logic that act on data. They allow your class to create additional events and talk to yet more objects. As the player presses the trigger and moves the joystick around, yet more events can be raised and messages can be sent. Events and messages allow the player to interact with your world; logic events and objects together build your game.

### 1.5.1 C# 长什么样？

A game in Unity 3D is made up of many different C# files. Each file can be referred to as a "class" and ends with the .cs file extension (which stands for C Sharp). This isn't a class like those that are taught. It is more akin to biology in which classes are categories that define different groups of organisms.

- Controller.cs
  - Visual C# 源文件
  - 260 KB
- Explosion.cs
  - Visual C# 源文件
  - 33.7 KB
- Monster.cs
  - Visual C# 源文件
  - 100 KB
- Player.cs
  - Visual C# 源文件
  - 67.2 KB
- Projectile.cs
  - Visual C# 源文件
  - 33.8 KB
- Weapon.cs
  - Visual C# 源文件
  - 67.1 KB

A basic game might have several different classes, each one named according to its purpose. Each one of these classes contains the text that is your actual C# code. Just so you know, by default Windows will hide the extensions of your files. As a result, if classes appear as simply Weapon or Monster and there is no extensions, then you should go into the Tools menu, select Folder Options/View, and enable file extensions.

As an exercise, we'll be building a simple game involving monsters and shooting. We'll start with a basic skeleton with simple object classes and simple movement behaviors. From this we'll build on some basic events when the player presses keys, moves the mouse, and shoots at targets.

### 1.5.2 学习复制和粘贴

A good artist creates, a great artist steals.

Code examples exist for you to copy and paste into your project. The content for this book and all downloadable content are no different. You'll have to understand what the code does and fit it to your needs.

Every programmer copies code habitually. Whether it is from code written in a previous project, or code found on the internet. Programmers copy code to learn. Of course, it's still important to know how to write new code from scratch; most programming classes in school will prefer that you do this for all your assignments. With practice, being able to recognize what to copy and where to paste is something you'll only know from writing code to begin with.

Programming is a constant learning process. It is a language to command computers. Anytime you learn a new language, there will be plenty of words which you'll have to look up. Add to this the fact that every programmer gets to make up new words, and you've got a language that always needs a dictionary.

This is one reason why programmers are usually fast typists. This is also cause for programmers to be picky about what keyboard they prefer.

In most cases, the projects in this book will be in some state where you can read text that is already in place. Most of the projects are a more complete state where you'll be able to run them and see an intended result.

As a programmer, I've gotten used to searching the internet for example code. Once I've discovered something that looks useful, I copy that code and paste it into a simple test case. After I've wrapped my head around what the code is doing, I rewrite it in a form that is more suited for my specific case.

Even if the code involves some fun trick, I'll learn from that code. As I learn new tricks, I grow as a programmer. The only way to learn new tricks is finding the necessity to solve a new problem for which I haven't already figured out a solution. Finding solutions to problems is a fundamental part of being a programmer.

### 1.5.3 迭代

Programming is an iterative process. It's irregular to write an entire class or function without testing it many times. The general flow is to write a part of a function, test it, add a bit more, test again, and repeat until the function accomplishes its goal. Even then, many functions often work together in sequence. Often, you'll write a function, verify that it's working, write another function, and verify some more. Then you'll have them work with one another and test again, all the while you'll be changing and rearranging your code to fix mistakes.

Most of the time you'll start off with a bunch of placeholders until you get around to finishing your code. As you're adding features and finishing code, you'll have chunks of work that aren't finished. This is a part of game development and a part of learning as well.

### 1.6 编译：将文字转换为计算机指令

To test and use your code, it is time to compile. Compiling is the process of taking all of your source files and building bytecode. Unity 3D uses .NET, as it is a compiler to generate the bytecode, but Unity 3D does this automatically. Mono is an open-source compiler that runs on many different processors and operating systems.





中央处理器（CPU）与操作系统的组合通常被称为平台。每个平台都需要独特的原生机器码来执行或运行。为每个平台构建代码称为目标。Unity 3D 将字节码转换为原生机器码，并可以面向 Mac、PC、Android 和 iOS。

原生机器码是直接与 CPU 和操作系统通信的一组指令（想象一下打孔卡上的孔被送入机器）。Unity 3D 是为计算机生成复杂指令集的一种简单方式。直接与硬件通信的代码被称为“低级”编程。

你与计算机硬件之间存在多层软件。使用 Unity 3D 为游戏编写 C# 时，你的代码由 .NET 编译。Unity 3D 随后获取 .NET 的字节码，并将目标平台编译为原生机器码。

Unity 3D 和 .NET 都位于你的代码和计算机硬件之下，使你处于更高层级。这通常被称为计算机层抽象。这就是为什么 C# 通常被视为高级编程语言。

低级编程需要对内存管理以及包括显卡、物理、声音和运行游戏的其他所有内容在内的各种 API 有更深入的了解。为某一层编写代码需要深入了解你所编写层之上和之下的层。

计算机硬件（如 CPU、显卡、内存和存储）位于最低层。其上是基本输入/输出系统（BIOS）以及你按下电源按钮时启动硬件的软件。再上层是计算机的操作系统以及与硬件通信的驱动程序。最后，Unity 3D 位于操作系统之上，而你的代码位于 Unity 3D 之上。

这就是为什么我们将使用 Unity 3D 来编写游戏，而不是从原生 C++ 开始。否则，我们将不得不花几年时间学习物理、渲染、汇编语言或 CPU 用于运行的指令集。

### 1.7 我们所学的

我们应该了解 C# 是什么，以及学习它需要什么。如果你还没有这样做，请下载并安装所需的软件。

Unity 3D 是免费的；只要你不构建任何商业产品，就无需向 Unity 3D 开发者支付任何费用或版税。Git 也是免费使用的，你需要它来跟随 Git 章节。

你甚至可以将项目部署到 Unity 可以面向的任何平台。在准备好商业发布之前，免费许可证足以供你在计算机上学习并与同伴共享游戏。

可选地，如果你想下载并使用 Asset Store 中的任何资源，你可能还想在 Unity 3D 网站上设置一个帐户。Visual Studio Community 帐户和 GitHub 帐户以后也可能派上用场。

### 1.8 升级：前方之路

当今的计算机系统已从带有活动部件的机器演变而来。指示这些机器该做什么涉及设置旋钮和开关。今天，我们使用组织成语句和逻辑的文本。

很难想象计算机曾经如此慢，以至于简单的计算需要等待嘎啦作响的开关移动完毕才能得出答案。今天，计算机在一秒钟内完成数十亿次计算。我们常常理所当然地认为，计算机依赖的是近一个世纪前设计的相同概念和系统。

了解计算机的工作原理可以为我们编写软件提供背景。没有这种理解也可以编写软件，但更难欣赏其工作原理。

## 开始之前

本书侧重于学习 C# 以及编程计算机语言所涉及的基础知识。本书不一定侧重于使用 Unity 3D 完成特定游戏。你不需要进行任何购买，因为本书假设你使用的是 Unity 3D 和其他软件的免费版本。

你需要互联网连接来下载软件。在某些情况下，你可能想为某些网站创建帐户。这是可选的，不是必需的。建议的服务是免费的，并且在游戏开发者中很受欢迎，因此新手游戏开发者很可能应该学习使用这些服务。

本书教程中包含用于游戏开发的有用代码构建块。最终产品绝不会是一款完成的游戏；至少不是可以发布的游戏。本书附带免费资源的访问权限。你可以自由将其用于任何你想到的项目。

除了 Unity 3D，你还需要使用 Git SCM，通常简称为“Git”。Git 是源代码控制管理器，有时也称为版本控制系统。这意味着你可以存储项目的不同版本，并保留修订历史记录。需要组织对文件的更改以防止工作丢失。为了协调，开发者使用 git 合并更改并跟踪项目中每个源文件的历史记录。

作为一名新软件开发者，你会很高兴学会使用 Git。数百万软件开发者依赖 GitHub.com 或 BitBucket.org 等网站来管理和共享他们的代码，既与团队成员共享，也与世界其他人共享。即使作为单独开发者，你也会发现源代码控制的好处不可或缺。

## 2.1 本章将涵盖的内容

在了解 C# 之前，我们需要确保你已准备好 Unity、Git 和 Visual Studio；否则你将无法跟上本书其余部分的内容。

如果你已经熟悉 Unity 和 Git，那么本章可能是一个复习。如果你认为自己已经了解场景的工作原理以及如何将脚本附加到对象，那么你可以跳到下一章。为确保你已安装所有必要内容，让我们预览本章将涵盖的内容：

- 安装 Unity 编辑器
- 什么是 Git SCM 即“Git”，以及它在本书中的用法
- 在 Unity 编辑器中导航
- 如何阅读 C#
- GitHub 以及如何保存代码
- 如何在 Unity 3D 中使用 C#

讨论 Unity 3D 的章节将继续关注代码的工作原理及其与通常涉及 C# 的软件的交互方式。有许多书籍侧重于 Unity 3D 用于特效和美术的游戏开发工具。建议你还获取一些阅读材料，以帮助你学习其余的 Unity 3D 工具集。

Microsoft Visual Studio 与 Unity 3D 一起安装。Unity 3D 的免费版和专业版使用相同的版本。Visual Studio 通常被称为集成开发环境，或 IDE。你可以使用其他文本编辑器，例如 Notepad；后续章节中的示例将需要 Visual Studio 才能获得完整体验。

本书未涵盖 Unity 3D 工具的大部分元素，例如粒子系统、动画系统以及其他组件，如照明和声音。但是，本书使你能够在引擎中为这些系统添加任何交互。读完本书后，你应该能够直观地知道如何查找当玩家单击按钮和开火时播放声音所涉及的内容。

我们将查看大量源代码。源代码是程序员输入到文件中的文本的术语。源代码片段，在许多情况下是完整的源代码，作为完成 Git SCM 教程的一部分提供。源代码示例如下所示：

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class NewBehaviourScript : MonoBehaviour {
    // Use this for initialization
    void Start () {

    }

    // Update is called once per frame
    void Update () {

    }
}
```

如果示例完全不明白，不要担心；几章之后，你就会更习惯查看新的标点和格式。每个字符、空格、颜色和单词都有特殊含义。对程序员来说，这种字符格式称为语法。如果你写过 HTML 甚至 JavaScript，其中一些可能很熟悉。

Unity 将源代码称为脚本。就像戏剧中的演员遵循脚本一样，Unity 中的对象遵循分配给它们的脚本。Web 程序员使用 JavaScript 编写；在 Unreal Engine 4 之前，Unreal Engine 使用 UnrealScript。Unity 只是将 C# 用作其脚本语言。

不要犯 C# 仅仅是脚本语言而不是编程语言的错误。C# 用于从头编写许多桌面和移动应用程序。Unity 将 C# 称为脚本语言，但这并不意味着你没有在编程。

重要的是，你要注意语法——单词和标点的位置。每个花括号、冒号和句点都很重要。忘记一个句点或分号会导致所有代码停止工作。

语法由 Visual Studio 着色，称为语法高亮。颜色根据单词或特殊字符使用的上下文自动选择。颜色也可以根据 Visual Studio 中的设置自定义为个人偏好。因此，如果你偏好深色主题，该选项可以在首选项中找到。

我们将花大量时间编写代码并检查每一行以了解发生了什么。更重要的是，我们将思考代码为什么有效以及完成相同任务的替代方法。我们还将探讨的一个重要主题是代码行如何中断以及如何修复它。所有程序员都会犯许多常见错误，我们可能也会尽早习惯它们。





同样重要的是，我们将探讨代码如何出错以及可能发生哪些常见错误。错误信息不是问题，它们是指引你在哪里修复代码的线索。刚开始时你可能会遇到很多错误；在许多情况下，单行代码可能包含多个错误，因此在能够继续之前可能需要多次修复。

替代方法很重要，你知道你处理的每个任务都不是用单一解决方案解决的。面对问题比在再次遇到类似问题时死记硬背和机械重复相同解决方案更重要。在现实世界中，没有两种情况会完全相同。每次你需要解决问题时，都需要发明一个独特的解决方案。

编程是一个创造性过程，允许使用任意数量的不同方法来完成单一任务。每种代码变体都有优缺点。每行代码可能因程序员而异；在这种情况下，你可能对使用什么代码以及为什么偏好它有不同的看法。始终使用你觉得更易读、更易理解的版本。

毫无疑问，如果你打算真正使用Unity 3D开发游戏，你会想要一本专注于构建资产、场景和效果的额外书籍。如果你还不熟悉Unity 3D，我们应该简要介绍一下在编写脚本时最关心的Unity 3D界面。

## 2.2 Unity 3D 安装

需要安装大量软件，希望这不会花太长时间。有时选项很多，因此最好再次核对本书，以确保你没有遗漏任何内容。

如果你还没有，请从 https://store.unity.com/ 下载 Unity 3D。

![](img/c2d973d966e3bd0374c67db0671bafd0_31_0.png)

这将显示一个选项菜单。在下一页选择免费版本，然后为你的操作系统下载 Unity Hub。

### 接受条款

- 年度总收入不得超过 100,000 美元，无论 Unity Personal 是用于商业目的、内部项目还是原型开发。
- 未筹集超过 100,000 美元的资金。
- 当前未使用 Unity Plus 或 Pro。

![](img/c2d973d966e3bd0374c67db0671bafd0_31_1.png)

![](img/c2d973d966e3bd0374c67db0671bafd0_31_2.png)

![](img/c2d973d966e3bd0374c67db0671bafd0_31_3.png)

想要下载 Mac OS X 的安装程序？选择 Mac OS X

Unity Hub 是一个辅助应用程序，列出了 Unity 的最新构建版本。列表包括测试版以及不同版本的 Unity。取决于你的下载速度，这可能需要一段时间才能下载完成。值得获取最新版本，因为每次新更新都会添加许多功能和选项。

Unity Hub 安装完成后，就可以从 Unity Hub 安装 Unity 了。当 Hub 打开时，它会询问你是否要登录现有帐户或创建新的 Unity ID。如果你未连接到互联网，还有一个第三个选项。按照必要步骤登录 Unity Hub。安装 Unity 不需要费用，只需一个有效的电子邮件地址。

![](img/c2d973d966e3bd0374c67db0671bafd0_32_0.png)

许可证管理面板会询问你将使用哪个版本的 Unity；除非你已购买许可证，否则请选择 Unity Personal。你会看到一个对话框，需要承诺你不是以专业身份使用 Unity。个人许可证激活后，你就可以下载 Unity 了。在“Installs”选项卡下，你会看到“On My Machine”、“Official Releases”和“Beta Releases”的选项。

团队通常出于兼容性原因会确定使用特定版本的 Unity。某些自定义工具或插件针对特定版本的编辑器。因此，升级编辑器也可能意味着升级插件并修复版本之间的错误。为了避免强制用户升级，Unity 继续为无法轻松升级的开发者支持过去版本的编辑器。

作为新手，你会想要所有最新功能，这意味着要从官方发布版列表中选择最新版本。除了编辑器本身，你还需要安装开发工具：Microsoft Visual Studio Community 以及官方文档。耐心点，我们才刚刚开始。

![](img/c2d973d966e3bd0374c67db0671bafd0_32_1.png)

如果你使用 OSX，你会看到以下内容：

![](img/c2d973d966e3bd0374c67db0671bafd0_33_0.png)

要继续，请允许各种安装弹出窗口并同意额外的许可协议。最终，你会看到进度条替换下载按钮，Unity 安装正式开始。安装完 Unity 编辑器后，Visual Studio 安装程序将自动启动。

#### 2.2.1 Visual Studio 安装

![](img/c2d973d966e3bd0374c67db0671bafd0_33_1.png)

Visual Studio 安装程序会自动打开。完成后，Unity 3D 安装程序会弹回前台。使用 Visual Studio Community，你还可以在 Unity 3D 之外编写和构建应用程序！Visual Studio 不仅仅是 Unity 3D 的编辑器。你可以从头开始为 Windows、Android 等创建几乎任何应用！

如果你的机器在安装时出现问题，你可以从 Hub 中选择一个安装项并重试。Hub 中还有一个“Add Component”选项，可以尝试从 Hub 重新安装 Visual Studio。

### 下载和安装

请等待 Unity 下载和安装完成。

![](img/c2d973d966e3bd0374c67db0671bafd0_34_0.png)

安装完成后，启动 Unity 3D。如果你的启动画面与下面的不同，那只是因为发布了较新版本并且他们更新了启动画面图片。别担心，这只是外观上的变化。

### 2.2.2 Unity 版本编号

![](img/c2d973d966e3bd0374c67db0671bafd0_34_1.png)

你可能会好奇为什么有这么多不同版本的 Unity 可供下载。公司出于各种原因保留了过去的版本。官方发布版列表中的最新 Unity 版本将是推荐版本。旧版本并不都支持相同版本的 C# 和 .NET 框架，因此本书中显示的一些示例代码可能无法在旧版本的 Unity 中运行。

Unity 版本按年份编号，后跟主版本和次版本更新号。你还会在次版本号的最后部分看到字母 "a"、"b" 或 "f"。这分别代表 alpha、beta 或最终版本。某些版本后缀为 LTS（长期支持版）；这些版本已知是最稳定的。

主要更新通常包括可能干扰自定义插件或可能要求在主版本之间进行一些 C# 代码更改的引擎更改。次版本更新通常不包括引擎更改，但会修复一些用户可能未按预期运行的行为。

Alpha 版本意味着该版本正在开发中或功能不完整。并非所有 Alpha 版本都可通过 Hub 获得。Unity 经常在其论坛上发布预览版。Beta 版本意味着功能在最终发布前需要更多测试。Unity 依赖用户测试，在最终发布前充分验证其编辑器的功能。

最终版本更新意味着已集成错误修复，但未添加新功能。当大部分已知错误修复后，会发布新的 LTS 版本。当然，没有什么是完美的，因此随着新错误被发现和修复，新的 LTS 版本将被更新和发布。

为了获得最佳体验，建议使用官方发布版列表中的最新 LTS 版本。虽然为了获得最新功能，官方发布版列表中的最新最终版本也是安全的。对于所有最前沿的技术，请选择测试版发布版。升级说明和发行说明随每个版本一起提供。在某些情况下，旧功能会被新功能取代。2018 年，以前包含的 MonoDevelop 工具不再受支持，Javascript 和 Boo 支持等旧编程功能也不再受支持。

## 2.3 Git SCM 安装

为了明确起见，没有必要下载和安装 Git。Git 是一个独立的源代码管理器，非常出色。GitHub（不要与 Git 混淆）是一个免费的 Web 服务，用于促进共享和存储 Git 代码仓库。注册 GitHub 帐户也不是必须的。Git 软件和 GitHub.com Web 服务都是极好的资源，欢迎你尝试，但两者都不是必须的。

作为程序员，你最终需要知道如何使用 Git。遗憾的是，源代码管理在课堂上很少，甚至从不教授。无法说源代码管理拯救了多少次项目。如果你编写代码，你会需要 Git。

如果有机会，我希望你能跟随学习一点 Git。在程序员协作的每个环境中都会使用某种形式的代码管理。至少接触一下 Git 会有帮助。个人项目和合作项目都可以利用 Git 的强大功能。

如果你想跳过 Git，只需访问 "BookContents" URL 并下载 Zip 文件。

https://github.com/CSharpWithUnity/BookContents

单击“Clone or Download”按钮，然后在弹出窗口中选择 Download ZIP。这包含本书每一章的内容、Unity 项目和资产。解压到你电脑上的某个位置，然后继续。

![](img/c2d973d966e3bd0374c67db0671bafd0_35_0.png)

### 2.3.1 Git-SCM.com Git 软件（可选）

如果你有兴趣加入数百万使用 Git 的程序员行列，请下载 Git SCM 软件。导航至：

https://git-scm.com/downloads




下载并安装软件。下载和安装软件不需要账户。安装过程中只需使用默认设置点击通过几个对话框即可完成。

Git 改变了你保存文件的方式。如果没有 Git，你经常不得不将文件保存为 Character1.cs，接着是 Character2.cs，最终变成 Character2Final_Final2.cs，这远非最佳方案。还要考虑文件内容可能会互相干扰。使用 Git 时，文件名保持不变，但 Git 会保留每个文件的内容历史记录。随时都可以检索任何文件的任何版本。

## 2.3.2 GitHub.com 注册！（也可选）

要充分发挥 Git 的强大功能，你需要创建自己的 GitHub.com 账户。如果出于某种原因你不需要 GitHub，可以跳到下一节，直接学习 Git 软件的基础知识。

GitHub 是一个与 Git 集成的独立服务。它是一个在线存储系统，可将源代码发布到互联网上，并可作为你项目的备份。它也是许多程序员用来与世界分享示例代码和开源项目的资源。你会在 GitHub 上找到成千上万个 Unity 和 C# 项目，本书的内容只是其中一部分。

访问 https://github.com/ 并填写新账户表单。

![](img/c2d973d966e3bd0374c67db0671bafd0_36_0.png)

请务必记下你的信息，因为我们需要将其与前一章刚刚安装的 Git 软件进行匹配。

### 免费

面向每位开发者的 GitHub 基础功能

每月 0 美元

### 包括：

- 无限公共和私有仓库
- 私有仓库 3 位协作者
- 问题和错误跟踪
- 项目管理

你是学生吗？通过 GitHub 学生开发者包免费获取最佳开发者工具。

开始时，选择免费选项；这将为你提供无限私有仓库。然后，选择继续。你可能需要等待 GitHub 发来的验证邮件以验证你是人类。完成此操作后，你将能够将本书内容克隆到你自己的 GitHub 账户中。

用你觉得舒适的任何回答填写问卷。这些回答不会改变你与软件的交互方式，因此此步骤是可选的。

接下来，你需要找到本书的仓库。在登录新 GitHub 账户的同时，访问 https://github.com/CSharpWithUnity/BookContents 以查找本书的内容。在该页面上你会看到几个选项；我们要找的选项称为 fork。

![](img/c2d973d966e3bd0374c67db0671bafd0_37_0.png)

点击此按钮将告诉 GitHub，你想在 GitHub 网站上制作 BookContents 的个人副本。这意味着你将拥有自己的版本，可以对其进行编辑和修改，而不会干扰原始版本。

### 复刻 CSharpWithUnity/BookContents

这只需要几秒钟。

![](img/c2d973d966e3bd0374c67db0671bafd0_38_0.png)

上图表明 GitHub 正在忙于制作副本。完成后，你将获得一个新 URL，该 URL 指向你自己的本书内容副本。这是你的版本；本书内容的完全独立副本，你可以随意玩耍、修改和共享。

![](img/c2d973d966e3bd0374c67db0671bafd0_38_1.png)

## 2.3.3 Git：基础知识

Git 运行在所谓的控制台中。控制台有时被称为命令行，在 OSX 中称为终端。控制台看起来像一个文本窗口，但它是一个使用文本命令（通常称为 shell 命令）来执行操作的工具。Git Bash 是一个控制台窗口，在 Windows 机器上使用类似 Unix 的 shell 命令。这些命令的示例将很快出现。

Mac 用户拥有内置的终端。Windows 用户也可以使用原生 Windows 控制台或 PowerShell。对于本书，我们将使用 Git Bash，因为 OSX 终端软件中的命令是相同的。

![](img/c2d973d966e3bd0374c67db0671bafd0_38_2.png)

Git 安装完成后，应会弹出一个新窗口。开始菜单或桌面上也应该有 Git Bash 的快捷方式。这个新窗口是一个 shell，有时人们也称其为终端。“$” 符号称为“提示符”，表示 shell 已准备好执行 shell 命令。我们的第一个命令将询问 Git 正在运行的版本。在窗口中输入以下内容：

```
git --version
```

行首的“git”调用 Git 软件。双横杠（或减号减号）表示 Git 要运行的命令的开始。末尾的回车键告诉 Git 执行命令。运行后，Git 应该会返回类似以下的内容：

```
git version 2.18.0.windows.1
```

![](img/c2d973d966e3bd0374c67db0671bafd0_39_0.png)

Git 应该会返回已安装的任何版本。毫无疑问，自本章撰写以来，已经有更新的版本发布。Git 经常更新，所以预期会看到比这里显示的更高的版本号。

只需输入以下内容：

```
git
```

这将在不带任何命令的情况下启动 Git 软件。Git 会返回它能够运行的命令列表。列表中包含“clone”，我们将使用它来制作本书内容的副本。

输入 shell 命令：

```
git clone
```

这将显示 Git clone 命令的帮助文本。第一行是“fatal: You must specify a repository to clone.”别担心，没有什么出问题：“fatal”只是 Git 在意外停止某个操作时使用的一个夸张词。从这里你还应该输入：

```
pwd
```

“pwd” 命令是一个常规 shell 命令，用于打印出你当前正在执行操作的目录。当你想知道自己在计算机上的位置时，“pwd” 命令会告诉你。对我来说，我得到的是“/c/Users/alexokita”，表示我处于用户主目录。如果你打开文件浏览器，也可以找到同一目录。接下来，使用此命令进入我们的 Documents 目录：

```
cd Documents
```

“cd” 是另一个常规 Unix shell 命令，意思是“更改目录”，其后的单词是你想要更改到的目录。此命令还会更改我们在命令提示符上方看到的提示符。你会看到你的用户名 @ 计算机名，后跟 "~/Documents"，这告诉你你现在正在 Documents 目录中运行命令。要获取 Documents 目录中内容的列表，请使用 shell 命令：

```
ls
```

这将以文本形式打印出 Documents 目录中可见的目录和文件的名称。如果没有名为 BookContents 的内容，我们将在此处克隆本书的内容。如果你希望将 "BookContents" 目录放在其他地方，可以使用 cd 或更改目录命令导航到那里。要返回上一级目录，请使用 cd .. 或 cd 后跟一个空格和两个点。

```
git clone https://github.com/CSharpWithUnity/BookContents.git
```

此命令开始将仓库下载到 Documents 中的一个目录，并自动创建一个名为 "BookContents" 的目录，其名称取自 Git 中的仓库。

```
alexokita@Buggy MINGW64 ~/Documents
$ git clone https://github.com/CSharpWithUnity/BookContents.git
Cloning into 'BookContents'...
remote: Enumerating objects: 91, done.
remote: Counting objects: 100% (91/91), done.
remote: Compressing objects: 100% (66/66), done.
remote: Total 91 (delta 22), reused 60 (delta 22), pack-reused 2176
Receiving objects: 100% (2267/2267), 4.80 MiB | 1.45 MiB/s, done.
Resolving deltas: 100% (1403/1403), done.
Checking out files: 100% (725/725), done.
```

你的结果可能略有不同，但只要你连接到互联网并可以访问 GitHub，就会获得这些内容。

## 2.3.4 你的第一个仓库

在打开书籍内容仓库的 GitHub 账户中，查找位于内容右侧的“克隆或下载”按钮。这就是 Git 定位你代码在线版本的方式。如果你没有创建自己的账户并跳过了创建复刻，可以直接从此 URL 克隆：https://github.com/CSharpWithUnity/BookContents。

![](img/c2d973d966e3bd0374c67db0671bafd0_40_0.png)

复制弹出框中的 URL。从你自己的复刻和你可能复刻的原始仓库，操作方式相同。你可以通过点击右侧的剪贴板图标来完成此操作。现在回到那个 Git Bash 窗口。




![](img/c2d973d966e3bd0374c67db0671bafd0_41_0.png)

如果你不在 ~/Documents 目录中，请使用 cd 返回该目录。我们将在此处克隆本书的内容。这个目录与在 Windows 文件资源管理器中打开“文档”文件夹是一样的。如果你熟悉使用命令行，并且喜欢使用 `cd` 命令，则可以自由地将 GitHub 仓库克隆到其他目录。

当我们从弹出对话框中复制 URL 时，无法使用 CTRL+V 将其粘贴到 Git Bash 中；相反，我们使用鼠标中键单击。这可能看起来不寻常，是的，但这就是 Git Bash 的工作方式。

在 bash 窗口中输入命令：

```
git clone followed by the middle click which should look a bit like the following:

git clone https://github.com/NewUnityUser/BookContents.git
```

应将 NewUnityUser 替换为你在 GitHub 上的用户名。

![](img/c2d973d966e3bd0374c67db0671bafd0_41_1.png)

这将从 GitHub 的远程数据源复制你的 fork 到你的 Documents 目录中的数据副本。一个名为 BookContents 的新文件夹将存储本书所需的所有文件和项目目录。使用你自己的 GitHub 账户，你还可以将工作保存到 GitHub。如果你已经克隆了 BookContents，则在克隆自己的仓库之前应将其删除。

Git Bash 将成为我们与 GitHub 交互的界面。有许多新的实用 Git GUI 版本，它们各有优缺点。命令行工具是唯一保持一致且不会为每个可能的按钮使用不同名称和图标的版本。为了保持一致性，我们将继续使用 Git 的命令行版本。

![](img/c2d973d966e3bd0374c67db0671bafd0_42_0.png)

暂时就这些；所有设置已完成！
Fork 是从原始内容分离出来的内容副本。你已经创建了本书原始内容的唯一原始版本。你可以自由地以任何方式进行更改和修改代码。你所做的任何更改都不会意外地应用到你 fork 的原始源上。

这也意味着，如果原始源进行了更新，你需要将这些更改“拉取”到你的版本中以获取最新更新。使用以下命令：

```
git remote add upstream http://github.com/CSharpWithUnity/BookContents
```

这会从你的仓库的 fork 建立到你最初分离出的原始源的连接。正如命令所暗示的，存在一个远程仓库，即与你的仓库相隔较远的仓库。你正在添加其上游的内容。上游意味着远程源有你可能需要跟进的更新。你正在添加的 URL 是你希望建立远程连接的源。
要查看远程仓库是否有进展，请使用以下命令：

```
git fetch upstream
```

这会指示 Git 收集远程仓库中可能已更新的数据。这尚未合并或更新你的本地数据到远程版本。这会保存已更新内容的本地隐藏预览。要使你的本地数据与远程版本匹配，请使用：

```
git merge upstream/master
```

这会将远程仓库中已更新的数据合并到你的本地副本中。如果有大量更新，可能会弹出一个新的文本窗口，询问你是否要对合并的内容发表评论。保存并关闭窗口，合并将继续进行。

如果一切顺利，你的本地流已跟上上游仓库。你计算机上的本地副本已更新，但你在 GitHub 上的 fork 仍然落后。要更新你在 GitHub 上的 fork，请使用以下命令：

```
git push
```

这会将你的本地数据上传到 GitHub 以安全保存。现在，你已更新你的仓库！

### 2.3.5 继续之前

Visual Studio 与 Unity 和 Git 一样，会定期更新。与 Unity Hub 类似，Visual Studio 安装程序是一个用于检查更新的独立应用程序。此外，当 Visual Studio 打开时，右上角有一个小旗帜。

![](img/c2d973d966e3bd0374c67db0671bafd0_43_0.png)

如果你发现旗帜亮起，就是升级的时候了，或者至少可以点击它查看有哪些可用的升级。Visual Studio 内置了可用更新和更改的列表。

在继续之前，我们应该回顾已安装的内容。我们还应该记下新创建的账户的用户名和密码。以下是继续后你应该达到的清单：

- 已安装 Unity 3D
- Visual Studio Community 已随 Unity 3D 一起安装
- 已安装带有 Git-Bash shell 的 Git SCM（可选）
- 已创建你的 GitHub.com 账户（可选）
- 你已通过以下任一方式获取了 BookContents：
- 将 https://github.com/CSharpWithUnity/BookContents fork 到你的 GitHub 账户（可选）
- 将你 fork 的 BookContents 克隆到本地 Documents 目录
- 或你下载了 ZIP 文件并将其解压到 BookContents

在磁盘上拥有本书源代码和所有示例的副本，并安装了 Unity 3D 和 Visual Studio，你就可以继续了。关于 Git 还有很多东西要学，但我们将留到以后再讲。

如果你需要一个方便的地方来保存这些信息，这里有一个供你填写信息的位置。

| Unity 3D 账户信息 | |
|---|---|
| 用户名： | |
| 密码： | |
| GitHub 账户信息（可选） | |
| 用户名： | |
| 密码： | |
| Visual Studio 账户信息（可选） | |
| 用户名： | |
| 密码： | |

## 2.4 Unity 总览

让我们先简要了解 Unity 编辑器的用户界面（UI）。每个章节都有一个准备好的 Unity 项目，其中包含以各章节命名的 C# 文件和场景。Unity 的个人版和专业版与 C# 的交互方式相同。

当你第一次启动 Unity Hub 时，可能会被要求使用你的 Unity 用户账户登录。如果你已经完成了上一章，那么你应该已经拥有登录名和密码。希望你已经记下了登录信息。

![](img/c2d973d966e3bd0374c67db0671bafd0_44_0.png)

顶部你会看到菜单选项卡 Projects、Learn 和 Installs。这些是主要选项卡；在右侧，你还会找到 New、Open、一个齿轮图标和一个账户图标。Projects 图标会显示任何本地项目的列表，或者如果你使用 Unity Cloud 项目服务，你会在那里看到列出的项目。Learn 选项卡将显示一些官方 Unity 教程，指导你如何使用已添加到 Unity 编辑器的不同工具。Installs 选项卡显示不同 Unity 版本的安装程序。

要开始，请单击“打开 Unity 项目”图标，导航到 BookContents/Chapters/Chapter2 并选择文件夹。

![](img/c2d973d966e3bd0374c67db0671bafd0_44_1.png)

打开项目时，可能会询问你是否要升级。指定 Unity 的最新版本并使用当前生成目标。按 Open 并将项目升级到较新版本的 Unity。Unity 会更新项目并生成一些用于构建游戏的临时文件的新目录。纹理、网格和声音等资源均已为构建游戏做好准备。完成此操作后，主编辑器视图将打开。

#### 2.4.1 主窗口

默认的 Unity 编辑器界面分为五个主要部分：(1) 工具栏、(2) 层级面板、(3) 场景和游戏视图、(4) 检查器面板和 (5) 项目和控制台面板。

![](img/c2d973d966e3bd0374c67db0671bafd0_45_0.png)

任何视图的选项卡都可以在编辑器中拖出并重新排列。将选项卡拖出会将其从主 UI 分离。自由选项卡可以保持为单独的窗口，也可以重新附加或与其他选项卡分组。要恢复默认布局，请选择 Windows-->布局-->默认。

### 2.4.1.1 工具栏

![](img/c2d973d966e3bd0374c67db0671bafd0_45_1.png)

图中标签 1 显示了工具栏。左侧的图标是导航和操作工具。工具栏中央是播放、暂停和单步前进按钮。我们将使用编辑器内播放按钮来测试代码。右侧有各种登录和视图筛选器，以帮助识别场景中的特定对象。

![](img/c2d973d966e3bd0374c67db0671bafd0_45_2.png)





当按下 Play-in-Editor 按钮时，Game 视图面板会自动置于前景。附加到打开场景中的游戏对象的脚本将被执行，输出写入 Console 面板。本书的内容依赖于打开场景、检查场景中的代码，并按下 Play 按钮以查看代码的作用。这种模式贯穿本书的始终。

## 2.4.1.2 场景、游戏视图和资产商店

![](img/c2d973d966e3bd0374c67db0671bafd0_46_0.png)

标签 2 向我们展示了刚才提到的场景和游戏视图。随着场景的更新，主摄像机的视图通过游戏视图显示。当游戏视图置于前景时，场景选项卡会退到后台。单击场景选项卡，我们可以查看游戏更新时幕后发生的情况。在游戏运行时，您还可以使用工具栏中的工具移动游戏对象。本书中有些练习可能要求您在游戏进行时移动游戏对象。

场景更像是游戏的构建视图。Game 面板是通过主摄像机看到的游戏视图。这里的区别在于，场景面板对玩家不可见，只有身为游戏创建者的您才能访问场景视图。使用此视图，您可以随意排列任何对象、光照或僵尸。

## 2.4.1.3 层级面板

标签 3 向我们展示了层级面板。在新场景中，您将拥有一个主摄像机和一个平行光。层级面板显示构成游戏场景的所有游戏对象。添加任何僵尸、环境、摄像机、灯光和声音后，都可以在此面板中找到它们。当任何对象被设为另一个对象的子对象时，可以通过展开带有三角形的父对象来找到它。在以下示例中，您会发现一只小猪被设为一座房子的子对象。

![](img/c2d973d966e3bd0374c67db0671bafd0_47_0.png)

场景的层级包含当前打开场景中的游戏对象。

## 2.4.1.4 检查器面板

标签 4 向我们展示了检查器面板。通过在层级面板或场景视图中选择对象，您可以查看其各种属性，例如 Transform（显示对象在场景中的位置、旋转和缩放）。场景中的对象会随检查器进行更新。
请注意此面板中的 Add Component 按钮。这是我们可以将 C# 文件分配给场景中对象的众多方式之一。如果这看起来有点令人困惑，请不要担心，我们稍后会再次介绍组件和游戏对象是什么。

![](img/c2d973d966e3bd0374c67db0671bafd0_47_1.png)

## 2.4.1.5 项目和控制台面板

最后，标签 5 向我们展示了项目和控制台面板。项目视图显示项目中的所有资产。当我们保存场景时，它会变成一个资产，以便我们从项目视图中打开。添加新的 C# 文件后，它们会显示在这里。要读取项目窗口中的文件名，请使用位于窗口右下角的滑块。将滑块向左移动，以使文件名清晰可读。

![](img/c2d973d966e3bd0374c67db0671bafd0_48_0.png)

最后但最重要的是控制台面板。单击控制台选项卡，控制台视图将被置于前景。此视图显示我们编写的 C# 代码生成的输出文本。任何问题、警告和错误也将在控制台面板中显示。

![](img/c2d973d966e3bd0374c67db0671bafd0_48_1.png)

![](img/c2d973d966e3bd0374c67db0671bafd0_48_2.png)

Unity 3D 安装程序还安装了 Visual Studio Community，即用于编辑代码的 IDE。我们尚未编写任何 C# 代码，因此尚未接触 Visual Studio，但很快就会用到。在此之前，我们希望确保自己不会对即将面临的内容感到过于惊讶。

## 2.4.1.6 资产目录

Unity 项目是存储用于构建游戏的设置和资产的许多文件和目录的集合。编程项目由许多称为源文件的小型文本文件组成。除了这些文件，Unity 还包括用于构建游戏的 3D 模型、纹理、声音和其他资源。

所有 C# 文件和资产的主要位置是 Assets 目录。如果在此目录之外添加文件，您的游戏将无法访问它。当项目变大时，Assets 目录中的子目录有助于保持游戏的组织性。如何组织取决于您和您的团队；但是，移动或重命名文件时，最好在 Unity 3D 内部进行。

Assets 目录中的每个文件旁边都有一个元文件。此元文件帮助 Unity 3D 识别文件，并跟踪与该文件相关的任何设置。例如，使用新 Unity 项目生成的 SampleScene.unity 旁边有一个如下所示的元文件：

![](img/c2d973d966e3bd0374c67db0671bafd0_49_0.png)

在 Visual Studio 中打开该元文件，您将看到类似以下内容：

```
SampleScene.unity.meta   x
1 fileFormatVersion: 2
2 guid: 99c9720ab35a60a642a771bea13969a05
3 DefaultImporter:
4   externalObjects: {}
5   userData:
6   assetBundleName:
7   assetBundleVariant:
8
```

您永远不需要直接编辑元文件，但了解它存在的原因很重要。当您共享游戏项目时，您会希望包含所有生成的 .meta 文件。否则，场景中每个对象的设置可能会丢失！

![](img/c2d973d966e3bd0374c67db0671bafd0_49_1.png)

在启动自己的项目时，请再次检查编辑器在项目设置对话框的版本控制中是否选择了可见元文件模式。这将确保文件在场景和资产之间保持其链接。

## 2.4.1.7 项目设置目录

编辑器本身存储了大量设置，以准备构建到不同平台的环境，例如 Windows 与 Android。插件、编辑器扩展、许可证等使用的全局设置均存储在项目设置目录中。由于质量设置等许多内容应与团队共享，因此共享项目时应包含项目设置目录。

## 2.4.1.8 包目录

在计算机文件浏览器中，Assets 目录旁边是 Library 目录。这里包含 Unity 3D 用于在幕后将资产和逻辑连接在一起的粘合剂。您的编辑器偏好设置、平台设置以及游戏引擎需要的许多其他内容都放在这里。极少有用户需要进入此目录进行修改，因此最好避免修改此目录的内容。

## 2.4.2 Git 忽略

当 Unity 打开项目时，会创建多个目录。使用 Git 时，在检查要添加的更改时，需要排除生成的文件。Git 使用名为 `.gitignore` 的文本文件作为模板来筛选要忽略的文件。

该文件使用文本模式，如果文件名或目录与 `.gitignore` 文件中的模式匹配，则在搜索更改时将跳过该文件。如果 `.gitignore` 文件包含 `log.txt`，则任何位置名为 `log.txt` 的所有文件都将被忽略。

幸运的是，有许多 Unity 用户也使用 Git，且 `.gitignore` 示例易于获取。在互联网上快速搜索会发现 GitHub 上名为 Unity.gitignore 的东西。拥有几十位贡献者，它很有前景，也是我包含在 BookContents 的 Git 仓库中的内容。

要检查 `.gitignore` 文件，请使用文本编辑器——Visual Studio 即可——并导航到 BookContents 目录的根目录。打开 `.gitignore`，您将看到大约 40 行文本。

## 2.4.3 我们所学到的

Unity 3D 拥有一套多样化的工具，一旦您决定构建游戏，这些工具都非常有用。该引擎已被用于创建从 2D 横向卷轴游戏到 3D 第一人称射击游戏的各种内容。奇幻角色扮演游戏和俯视策略游戏均已使用 Unity 3D 游戏引擎制作并发布。

最好在网上查找有关编辑器本身的更多信息。一旦您跟随一些涵盖编辑器基础知识的在线教程，就可以做很多酷炫的事情。

本书不会涵盖材质、粒子和动画等主题。在阅读完本书的一部分后，深入了解编辑器的不同方面以充分理解 Unity 3D 是个好主意。

Unity 项目是一个目录。在此目录中，Unity 启动时生成了几个子目录。只有 Assets、项目设置和包目录需要备份。Visual Studio 和 Unity 启动时生成的新目录可能包括隐藏的“.vs”目录、“.obj”以及各种其他文件，但它们在启动 Unity 或 Visual Studio 时会更新，这些文件不需要备份。

要成为独立游戏开发者，您需要掌握通常在大型游戏制作周期中由不同团队成员承担的广泛技能。作为“独狼”游戏开发者，您必须承担各种任务，而不仅仅是编写代码。





如果你是一名艺术家，希望在现有技能基础上增加编程能力，那么编辑器的其余功能将更容易上手。如果你是这款游戏引擎的新手，了解 Unity 3D 仍然是个好主意。

## 2.5 示例代码

在本书中，代码示例将以所谓的“代码片段”形式展示。代码片段，顾名思义，是完整代码示例的一小部分。当有必要展示完成的源文件长什么样时，会提供完整的代码示例。如果完整文件中只有一两行发生变化，则只会将更改的行显示为代码片段。以下是一个完整源文件的示例：

![](img/c2d973d966e3bd0374c67db0671bafd0_51_0.png)

上述示例显示了由 Unity 3D 生成的新 C# 文件。我们稍后将观察它是如何创建的。重要的是，你可以小心地将文本复制到名为 Example.cs 的新文件中，并直接使用。首先，让我们看看片段长什么样，然后再介绍如何操作。

### 2.5.1 代码片段

以下示例显示了从完整源文件中提取的代码片段：

```
16      // Update is called once per frame
17      void Update()
18      {
19
20      }
```

你应该能够识别代码的来源位置，代码左侧的行号应有助于指示在文件中查找的位置。在确定其原始位置后，你应该能够看到更改或添加了什么。这意味着你应该在源代码的版本中进行相同的更改。

片段旨在展示完整代码示例中较小、更重要的组件。与其阅读完整的源文件并查找更改，不如使用片段来帮助你在展示新概念时找到重要的差异。

本书中并非所有示例都会以完整的源文件开始。通常，代码片段只需要一行来表示所解释的概念。当你开始看到这些示例时，代码示例的上下文以及你理解上下文的能力应该就足够了。

大多数编程片段不会在 Unity 3D 内部的场景中产生视觉影响。没有一个命令能让怪物出现或让龙喷火。编程是使用逻辑操作数据，而不是魔法。

如果更改添加正确，你的版本将以你所阅读的教程描述的相同方式运行。代码片段无法独立运行。其余代码是 Unity 3D 无错误运行所必需的。

一旦引入了某个概念，你就需要记住如何使用它。后续课程将再次强调，学习编程是一个技能构建过程。要编程一个完整的游戏，你需要结合这里教授的不同想法并编写自己的代码。在自己的技能基础上构建不仅会扩展你对 C# 的理解，而且一旦概念被学习，你就能将它们应用到其他编程语言中。

偶尔，我会提到 C# 与其他编程语言的不同之处。我会留给你自己去调查其他语言的样子。这提供了背景，解释了为什么 C# 以特定方式外观或行为，以及其他编程语言如何解决相同的问题。在大多数情况下，你可能会发现许多编程语言的外观和行为非常相似。

### 2.5.2 错误是坏事吗？

不，错误和警告是用来帮助你的。不要害怕犯错。你编写的代码无法损坏 Unity 3D 或你的计算机。至少你从本书中学到的东西不会让你做到这一点。

事实上，产生错误通常是件好事。错误告诉我们能做什么和不能做什么。程序员经常问自己：“编译器会让我这样做吗？”这可能会产生一个错误。如果不会，那么程序员会继续他的想法：“嗯，我想它会，所以这意味着我可以……”

创建和修复错误告诉我们代码期望我们做什么。这就像程序员和计算机之间的一种对话；例如，程序员以代码语句的形式提出问题，而计算机则用错误回复那些要求计算机无法完成的事情的程序员。

多年前，编程杂志曾以印刷形式共享代码。这意味着你必须逐字复制文章中写的内容才能让程序运行。那时，编译器不会告诉你错误在哪里。

你的代码中可能隐藏着一个 1（数字一）代替了 l（小写字母 L），在输入几百行文本后，你需要自己找到它。要感谢现代 IDE，它不仅会告诉你有错误，还经常会告诉你错误在哪里。

#### 2.5.2.1 编译时错误和运行时错误

错误有两种一般情况：编译时错误和运行时错误。编译时错误通常包括语法错误，Unity 3D 通常在代码运行前就会立即发现这些错误。这些错误显示在我们在上一章中看到的控制台面板中。

如果特定单词拼写错误，或者代码中放置了错误的字符，将导致你的代码出现语法错误。

编译时错误可能出现的情况很多，远多于此处能列举的。然而，当代码本身编写错误时，就会发生编译时错误（有时称为解析器错误）。

运行时错误发生在游戏运行且代码执行期间。这些错误通常是由于对代码功能的误解而引起的。当 Unity 3D 遇到包含意外数据或尝试执行数学上不可能操作的语句时（例如，除以零），就会发生运行时错误。此类错误通常较难修复，因为它们仅在游戏中出现特定条件时才会显示。对于这些情况，我们可以在 Visual Studio 中标记该语句，并告诉 Unity 3D 到达那里时停止。一旦发生这种情况，我们就可以检查每一位数据及其值。这将有助于查找和修复任何存在的问题。

错误只是阻止 Unity 3D 运行你的代码。一些编写正确的代码可能遵循正确的语法，但可能需要你使用任务管理器强制关闭 Unity 3D。然而，这种情况很少见，而且通常容易修复。在将代码输入 Visual Studio 时，请仔细阅读代码示例。

要修复错误，你需要找到输入错误的字符并将其替换为正确的字符。要测试错误是否已修复，请从 Visual Studio 返回到 Unity 3D。如果没有产生错误或警告，那么你的代码就没有语法错误。

### 2.5.3 如何跟进学习

许多示例将要求你同时使用 Visual Studio 并阅读 Unity 3D 的控制台窗口。我们将在每个部分中频繁地来回切换。在使用 Unity 3D 时，你可能需要让编辑器占用大量屏幕空间，以便访问 Unity 3D 界面的所有不同部分。主要我们需要同时看到控制台和检查器面板。这通常就是为什么程序员喜欢使用多个显示器。一个显示器显示他们的代码，另一个显示器打开编辑器，向他们展示结果行为。

每个部分可能都有对应的 Unity 3D 场景。打开 Unity Hub 以打开不同章节的练习。

![](img/c2d973d966e3bd0374c67db0671bafd0_53_0.png)

Hub 是与 Unity 3D 编辑器分开的应用程序。它用于安装 Unity 的新版本和测试版，以及创建和打开项目。在此处，选择 Hub 应用程序右上角的“打开”图标。

![](img/c2d973d966e3bd0374c67db0671bafd0_54_0.png)

选择你当前正在阅读的章节的目录，然后单击“选择文件夹”。可能会打开一个额外的窗口询问使用哪个版本的 Unity；选择最新版本并继续。如果有其他窗口打开询问关于将项目升级到你正在使用的 Unity 版本，请选择继续。

每个章节的每个项目中都有 Unity 场景，每个场景都按部分命名。我建议一次学习一个章节，然后让信息沉淀一下。你还应该自行进行实验，以便更好地理解刚刚学到的内容。如果你能对所学内容做出假设并超越章节中教授的内容，那么我认为你已经掌握了该章节的实用知识。

如果不按章节顺序学习而跳来跳去，你可能会发现自己在阅读不熟悉的术语。我尽力从一个章节构建到下一个章节。所以，尽量不要跳得太远，除非你发现自己感到无聊且缺乏挑战；在这种情况下，你可以浏览每个章节，直到找到你不熟悉的内容。

### 2.5.4 注释：初探

在代码中，你会看到 IDE 中文本前面的一些标记。通常你会看到 `//` 或 `/*`，后面跟一些文本，末尾跟 `*`。这些表示所谓的注释。注释使文本对编译器不可见。

如果编译器不知道文本存在，那它有什么用？在本书提供的示例中，注释被放置在示例代码附近的项目中。正是通过注释，才呈现了额外的帮助和信息。

```
7      // Use this for initialization
8      void Start () {
9          Debug.Log("Everything is working!");
10     }
```




即使是 Unity 的工程师也会在代码中留下有用的“面包屑”，暗示文件中的代码有什么作用。上图显示了注释 "// Use this for initialization"，用于说明以下代码的用途。注释很有用，学习时请记住使用它们来为自己做笔记。

注释就像深林中的“面包屑”一样。注释有助于保留你的代码之所以这样编写的一些思考过程。

### 2.5.5 我们学到了什么

我们将需要进行大量的阅读和编写。抱歉，涉及代码时情况就是这样。如果这不影响学习体验，那就太好了！否则，你只得接受编程同时涉及大量打字和思考这一事实。如果你习惯做这种事，那就太好了！

## 2.6 使用 C#：游戏引擎

Unity 3D 是一个游戏引擎。你将编写在该游戏引擎内部运行的代码。因此，你编写的是在另一段软件内部运行的软件。这意味着你的代码运行在离计算机硬件资源更远的一层。

> 注意：我所说的“离计算机硬件资源更远”是什么意思？这就是“高级编程”一词的由来。在最底层是实际的计算机硬件。这一层的程序员正在构建硅芯片。

![](img/c2d973d966e3bd0374c67db0671bafd0_55_0.png)

在硅之上的一层是总线和主板等东西，所有东西要么插接在上面，要么焊接在上面。再往上一层是组件，它们告诉主板在通电时该做什么，如何查找数据存储以启动操作系统，以及计算机开机时发生的几乎所有其他事情。

一旦这一层找到操作系统，它就会将任务移交给计算机操作系统的最底层，在那里驱动程序和其他硬件到软件的接口开始发挥作用，使计算机运行起来。一旦计算机启动并且你的操作系统正在与所有硬件组件正常通信，它就准备好让软件应用程序开始运行了。在这个层面，你的软件通常不直接与任何计算机硬件通信，而是与运行操作系统的软件通信。

Unity 3D 是一种与操作系统通信的软件。当你编写游戏软件时，你的代码通常直接与 Unity 3D 通信，而不是与操作系统或计算机硬件通信。你的代码在你和硬件之间有许多其他软件层的情况下运行。这就像你和地板之间有很多床垫一样，你和运行计算机的任何复杂性之间都有更多的缓冲层。

当你的代码被编译时，它会转换成机器语言。这里的细节被简化了，因为底层发生的事情比我们在这里能解释的要多一些。游戏代码由许多称为类的不同对象组成。类由数据（也称为变量）、逻辑（也称为函数或方法）和名称（也称为标识符）组成。

函数和数据在 Unity 3D 内部协同工作，使你的游戏体验栩栩如生。这种协调努力可以被打包并转换成一个新程序，你可以将其发布到包括浏览器、游戏主机和移动设备在内的多种计算机平台。

C# 有几个简单的部分，我们将在本章后面学习。作为练习的一部分，我们需要学习如何阅读一些代码。通过在 BookContents/Chapter2 项目的 Assets 目录中双击它来打开 LineNumbers.cs 类。

![](img/c2d973d966e3bd0374c67db0671bafd0_56_0.png)

阅读代码中一个被低估的部分是行号。这些数字位于代码的左侧。

```
1       using System.Collections;
2       using System.Collections.Generic;
3       using UnityEngine;
4
5       public class LineNumbers : MonoBehaviour
6       {
7           public int SomeInt = 1;
8           public int OtherInt = 7;
9
10          // Use this for initialization
11          void Start ()
12          {
13              print(MyFunction(SomeInt, OtherInt));
14          }
15
16          // Update is called once per frame
17          void Update () {
18
19          }
20
21          int MyFunction(int a, int b)
22          {
23              return a + b;
24          }
25      }
```

每行代码从顶部的 1 开始编号，随着向下滚动而递增。在这里我们可以看到，代码的第 1–3 行是访问许多工程师已经编写的库或软件所必需的，以便为你的代码赋予丰富的软件资源。

在第 5 行，你会找到所谓的类声明。这对剩余章节的内容提供了很好的概览，所以如果这看起来像是大量陌生的信息，请不要担心。

继续向下，你会在第 7 行和第 8 行找到一些公共变量。在第 10 行，你会找到一个描述 `void Start()` 用法的注释，它是声明函数的第一行代码。在函数内部的第 12 行，你会找到一个语句，当 `Start()` 函数被调用时将执行该语句。

在第 16–18 行，你会找到另一个名为 `Update()` 的函数，它目前什么也不做，在第 20 行，你会找到另一个名为 `MyFunction()` 的函数。在第 24 行，你会找到关闭 `LineNumbers` 类的右花括号。

当 Visual Studio 遇到错误时，错误列表会指示错误的类型和出现的行。在代码中放置一个随机字母，Visual Studio 会迅速指出有东西放错了位置。

![](img/c2d973d966e3bd0374c67db0671bafd0_57_0.png)

### 2.6.1 创建和分配新 C# 文件：现在轮到你了

让我们从我们一直在使用的 BookContents/Chapters/Chapter2 项目开始。C# 文件是基本的文本文件。可以打开记事本或任何其他简单的文本编辑器从头创建一个新文件，但最好让 Unity 3D 创建一个干净、无错误的起始文件来使用。右键单击 Project 面板，并在弹出菜单中选择 Create→C# Script。

![](img/c2d973d966e3bd0374c67db0671bafd0_58_0.png)

这将在你的项目的 Assets 目录中创建一个新的 C# 文件。我们稍后会更详细地介绍如何组织这些文件，但目前我们将把它留在 Assets 目录中。或者，你可以使用菜单并选择 Assets→Create→C# Script 来在 Assets 目录中创建脚本。

![](img/c2d973d966e3bd0374c67db0671bafd0_58_1.png)

注意：你可以使用右下角的滑块调整文件显示的大小。这将使较长的文件名更易于阅读。

这将创建一个名为 NewBehaviourScript 的文件，需要将其重命名为 MyScript 才能跟进。如果你取消选择该文件，它将被创建为 NewBehaviourScript。这意味着你需要在 Assets 目录中以及在 Visual Studio 中打开后的类中更改文件名。我们稍后会介绍如何操作。在使用 Unity 3D 的 Asset 面板时，不需要在文件名末尾添加 .cs；编辑器会跟踪文件类型并添加正确的文件扩展名。

在右侧的 Inspector 面板中，你会注意到面板中显示了一些代码。这是你新文件内容的预览。在 Assets 面板和游戏场景中选择不同的对象都会在 Inspector 面板中提示不同的选项。

![](img/c2d973d966e3bd0374c67db0671bafd0_59_0.png)

Inspector 面板将对许多不同的事情有用，所以我们会经常使用它。不要费心尝试在 Inspector 面板中编辑代码。这仅作为你代码的预览，因此你可能会了解代码的用途。编辑代码最好在 IDE 中进行，我们将马上进入该部分。

双击 Project 面板中的 C# Example 文件以打开 Visual Studio。





这是我们将花费大部分时间的地方。IDE 是专门用于编辑代码的软件。Visual Studio 是一个流行的 IDE，具有许多现代功能，例如自动代码补全和语法高亮，最重要的是，调试器。随着我们继续阅读，将了解如何使用这些功能。

## 2.6.2 为新文件命名

为确保开局顺利，C# 文件的名称应与类名匹配。例如，如果文件名为 PeanutButter.cs，则需要确保类名与之匹配。

观察读取为 `public class Chocolate : MonoBehaviour {` 的行。“当我说到文件名时，我是指位于操作系统磁盘上的实际文件。要访问这些文件，请在 Unity 3D 的项目面板中右键单击对象以获取更多选项。在 Windows 中，从右键窗口中选择在资源管理器中显示。”

![](img/c2d973d966e3bd0374c67db0671bafd0_60_0.png)

如果文件名与类名不匹配，在游戏中使用脚本时会出现类定义错误。此外，可以直接单击 Unity 3D 项目面板中的文件名对其进行重命名。

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
```

```
public class Chocolate : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {

    }
}
```

如果文件名与类名匹配，我们就可以开始了。保留此文件，因为我们将在第 3 章中使用它。一旦类名和文件名匹配，即可继续。如果文件名为 NewMonoBehaviour，请将其名称更改为与类名匹配。

![](img/c2d973d966e3bd0374c67db0671bafd0_61_0.png)

## 2.6.3 使用新文件

要将 C# 文件分配给场景中的对象，可以将其从项目面板拖动到场景中的对象上。这看起来很简单，但对象可能不在视图中，或者太小而难以选择。

![](img/c2d973d966e3bd0374c67db0671bafd0_61_1.png)

还可以将其拖放到层级面板中的对象上。场景中的所有内容都位于层级面板中。

![](img/c2d973d966e3bd0374c67db0671bafd0_62_0.png)

在场景中选中对象后，检查器面板将更新其属性。

![](img/c2d973d966e3bd0374c67db0671bafd0_62_1.png)

将 Chocolate.cs 文件拖放到检查器面板中其他属性下的任何位置，也会将其添加到所选对象。如果这还不够，则可以在场景中选中对象并按下添加组件按钮，选择脚本以选择项目中可用的任何脚本。

![](img/c2d973d966e3bd0374c67db0671bafd0_63_0.png)

使用添加组件按钮，您甚至可以一次性创建、命名并添加脚本！这已成为我在场景中创建和添加脚本到对象的首选系统。它一次性完成所有操作。之后，只需将脚本从 Assets 目录的根目录移动到更有条理的目录中即可。

![](img/c2d973d966e3bd0374c67db0671bafd0_63_1.png)

使用编辑器有很多方法，但将脚本分配给场景中对象的任何一种方法都可以正常工作。最终结果是我们的脚本将附加到场景中的对象。一旦按下开始游戏按钮，您的代码就会运行。

![](img/c2d973d966e3bd0374c67db0671bafd0_64_0.png)

再次按下该按钮以停止游戏和代码运行。

将脚本添加到场景中的对象后，它将成为该对象的一个组件。对象的所有组件都将显示为检查器面板中的其他展开项。要编辑添加到场景中对象的脚本组件，可以双击该组件。

![](img/c2d973d966e3bd0374c67db0671bafd0_64_1.png)

或者，可以单击齿轮图标，从弹出菜单中选择编辑脚本。

![](img/c2d973d966e3bd0374c67db0671bafd0_64_2.png)

最后，单击组件上附加的脚本，资源目录中的文件将被高亮显示，指示脚本在项目中的位置。

![](img/c2d973d966e3bd0374c67db0671bafd0_65_0.png)

如果脚本与脚本组件分离，可以通过单击脚本名称右侧的小圆圈来替换或更改脚本。

![](img/c2d973d966e3bd0374c67db0671bafd0_65_1.png)

单击此小型界面控件将打开以下对话框，显示项目中所有可用的脚本。

![](img/c2d973d966e3bd0374c67db0671bafd0_65_2.png)

通过在面板中双击选择脚本，将把脚本分配给检查器面板中缺失的插槽。要删除不需要的脚本或脚本组件，请右键单击组件标题并选择移除组件。

![](img/c2d973d966e3bd0374c67db0671bafd0_66_0.png)

## 2.6.4 其他 Unity 3D 工具

为了了解剩余章节的内容，可以将几个简单的形状放入场景。选择 GameObject→Create Other→Cube 将立方体放入场景视口。要在场景中平移，请按 Q 键。在场景视口中使用左键平移。鼠标滚轮缩放立方体，右键启用常见的“第一人称射击风格”导航，使用 WASD 键盘按键和鼠标观察模式。

![](img/c2d973d966e3bd0374c67db0671bafd0_66_1.png)

W 键启用对象平移模式。除视图工具外选择任何工具，即可在场景中框选或直接单击对象。Shift + 框选会添加到您的选择中。在进行选择时按住 CTRL 键，将取消选择下一个选定的项目。

![](img/c2d973d966e3bd0374c67db0671bafd0_66_2.png)

Transform 工具允许您在场景中拾取并拖动对象。在检查器中向左或向右拖动属性将更改单个值。

![](img/c2d973d966e3bd0374c67db0671bafd0_67_0.png)

在操作立方体时，可以在检查器面板的 Transform 选项卡下观察 Position 值的变化。如果希望对对象的位置进行精确控制，也可以直接将数字输入到检查器面板的 X、Y 和 Z 字段中。

![](img/c2d973d966e3bd0374c67db0671bafd0_67_1.png)

E 键将打开旋转工具。与 Transform 工具一样，在操作场景中的对象时，可以在检查器面板中观察对象旋转的更新。

![](img/c2d973d966e3bd0374c67db0671bafd0_67_2.png)

R 键激活缩放工具，您可以更改对象的大小或在检查器面板中输入数值。这三种工具都允许您在场景中拾取并拖动操作工具的各个部分。这会通过将操作限制在一两个自由度轴上来更改操作的行为。

![](img/c2d973d966e3bd0374c67db0671bafd0_68_0.png)

在场景视口的右上角有一个小部件，可让您在场景的各种视图之间切换。通过单击小部件立方体上的一个锥体，可以快速访问顶视图、前视图和侧视图。要在透视视图和平行视图之间切换，请单击 Persp/Iso 图标以切换场景的渲染方式。

## 2.6.5 在实时场景中工作

游戏运行时，可以通过场景面板进入游戏。在代码更新期间，可以选择和移动对象。还可以使用检查器面板来操作所选对象的参数和变量。

一旦停止游戏，对场景中任何内容所做的更改都会立即恢复到启动游戏前的设置。这可能意味着丢失在游戏过程中调整过的一些设置。

如果每次停止场景时都保存设置，那么测试场景将更加麻烦。通关并射杀所有僵尸意味着下次再次启动关卡时，一切都已经死亡。

## 2.6.6 保存场景

我们所做的所有更改都已创建并应用于场景中的对象。向场景添加灯光、摄像机和其他对象后，就该保存场景了。标准保存对话框会指示您保存并命名场景。场景的默认位置是项目中的 Assets 目录。可以在 Assets 目录中创建名为 Scenes 或类似的子目录；但是，为了我们的用途，我们将场景保存在项目的 Assets 目录中。

## 2.6.7 打开场景

![](img/c2d973d966e3bd0374c67db0671bafd0_68_1.png)





## 2.6.8 我们学到了什么

为对象创建并分配新的 C# 文件不需要太多工作。在 Unity 3D 编辑器中有很多方法可以做到这一点。一旦我们向新的 C# 文件添加一些代码，只需按一下按钮就能看到代码运行的效果。本书中的一些教程要求你创建新项目、创建新脚本，并将脚本分配给场景中的对象。在一些更详细的教程中，会为你提供场景的完成版本。

惊人的是，用于为 Windows、Linux 或 OSX 构建东西的其他专业工具，在创建桌面软件时都涉及类似的过程。入门通常需要大量的准备工作。在甚至能够向控制台面板输出内容之前，需要模板、框架和其他 IDE 设置过程。

使用 Unity 3D 学习 C# 是我所能想到的从输入到执行最短的路径之一，并且具有最交互式的结果。编辑器本身允许你实时与变量和值进行交互。在场景编辑器中选择对象并在检查器面板中更改数字，可以让你与代码建立直接连接，并实时查看行为变化。这种交互仅在游戏引擎的实时特性中才有可能实现。

到目前为止，我们已经做了一些设置和准备工作。让 Unity 3D 运行起来是必要的，如果你在某个地方卡住了，请务必上网寻找解决方案。正确命名文件和类也是让代码正常工作所必需的。一个拼写错误就可能破坏你的代码，导致无法运行。还要记住，大小写字母非常重要。将文件命名为与包含的类相同也很重要，因为不匹配也会破坏你的代码并产生错误。

编程是一项非常有回报的事业。不要让小挫折打击你。随着知识的积累，编写代码只会变得更容易。学会一种编程语言后，学习另一种就会容易得多。

希望在你掌握 C# 之后，能够将在这里获得的知识应用到其他编程语言中，并产生学习更多的需求。如果你是一名艺术家，将编程能提供的酷炫技巧添加到你的技能调色板中，只会让你更加丰富。我的意思是，这种丰富不仅体现在技能的深度上。

## 2.7 升级：旅程才刚刚开始

准备好学习一些新概念吧。告诉计算机做什么以及如何做需要大量工作。计算机并不聪明；它们实际上非常笨拙。它们完全按照你告诉它们的去做。如果出现意外行为，责任在于你自己让表达更清晰。

当然，这一切都涉及用计算机的语言与它交流，这在本书进行到一半时我们应该能够做到。一旦我们学完基础知识，就应该能够向计算机发送简单的命令并获得预期结果。

如果你在阅读本书时感到达到饱和点，可以把本书放一旁，练习一下刚学到的概念。如果你觉得自己已经独立探索了所有能探索的内容，那么是时候回来，从你离开的地方继续了。

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

## 初步入门：刚刚起步

本节将介绍许多基本术语以及编写代码背后的一些基本理念。C# 是众多共享词汇和概念以向计算机传达指令的编程语言之一。学完前几章后，你将接触到一些与读写代码直接相关的更多基础知识。

在进入那部分之前，我们需要介绍一些适用于多种不同编程语言（而不仅仅是 C#）的术语和概念。将单词转换为可执行代码的方法和系统需要严格的规则。

用英文写作或在线聊天时，我们往往会忽略格式和标点。简洁性允许更快的交流；但这仅仅是因为人类已经学习了许多新单词，并能利用上下文更好地解释在线或短信中使用的英文书面形式里的缩写和首字母缩略词。计算机不够智能，无法精确解读意图。

Unity 3D 是一个 3D 游戏引擎。这里的 3D 指三维，意味着我们拥有 x、y 和 z 坐标空间。像 Game Maker 这样的 2D 或二维游戏引擎只使用 x 和 y。这就是立方体和正方形之间的区别。一个给每个形状增加了深度，而另一个没有。

稍后，我们将使用三维向量。Unity 3D 使用欧几里得向量来描述对象在 3D 场景中的位置。当位置用 x = 1、y = 2 和 z = 3 来描述时，你应该理解这描述的是 3D 空间中的一个位置。Unity 3D 不局限于 3D 空间。许多游戏使用 x 和 y 坐标来制作大量 2D 游戏，但 Unity 3D 默认是一个 3D 游戏引擎。

## 3.1 本章将涵盖的内容

我们将概述 C# 编程语言背后最基本概念的具体内容。C# 与其他许多编程语言有很多共同之处，因此这里的大部分知识可以迁移到许多其他编程语言。为了开始我们理解 C# 的旅程，我们将探讨以下内容：

- 标记，C# 的最小元素
- 语句如何赋予标记意义
- 具有特定含义的 C# 关键字
- 如何使用空格和正确的格式
- 语句如何组合成代码块
- 类如何组织及其用途
- 什么是变量以及如何使用
- 类型及其在相互转换时的行为
- 对代码进行注释，并在代码中为自己和他人留下消息

本章的每个部分都将结合示例详细介绍每个新术语。有很多词汇需要学习。如果你和程序员交谈，可能会觉得他们在说另一种语言。他们使用的词汇在编程领域有特定含义。要继续阅读本书的其余部分，你需要了解这些新词汇在编写代码中的含义。

## 3.2 复习

在第 2 章中，我们了解了代码的样子。在深入之前，我们要确保能够在 Unity 3D 中打开每个不同的项目以便跟进。

在第 2 章开始时，你可能创建了一个新的 GitHub 账户。在 GitHub 上，本书仓库的一个分支被创建到了你的账户下。从该分支，内容被拉取到了你的电脑上。

你的仓库分支对公众可见。只有你有权限对你的分支进行更改。如果你发现拼写错误或任何错误或“漏洞”，欢迎在原始仓库上发表评论。

如果你没有创建 GitHub 账户，只是下载了内容的 zip 压缩包，那也没关系。只需注意，有几章介绍 Git，你仍然应该查看，因为 Git 是不可或缺的，即使你现在不使用它。

在继续之前，你应该能够运行 Unity 3D，创建和打开 C# 文件，并将 C# 文件附加到场景中的对象或将其移除。你的电脑上也应该有 BookContents 仓库。完成所有这些后，你应该能够从任何章节打开一个项目，然后从项目中打开一个场景。最后，使用编辑器内播放按钮测试场景，并在控制台窗口中读取输出。

通过打开 BookContents/Chapters/Chapter2 项目进行双重检查。打开示例场景并按下编辑器内播放按钮，通过在控制台窗口中查找输出来确保一切正常。

![](img/c2d973d966e3bd0374c67db0671bafd0_72_0.png)

如果其中任何内容看起来陌生，请回去复习第 2 章；我们在这里将做很多事情，这取决于你能够移动对象以及创建和编辑 C# 文件。是时候深入了解什么是代码了，所以保持冷静，继续前进！

### 3.2.1 向 Git 提交更改

为了充分利用 Git，你会想要对文件做一些更改并将其提交以安全保存。在 BookContents 的根目录下有一个 README.md 或 markdown 文件。这基本上是一个带有一些巧妙格式的文本文件。使用 Visual Studio 打开它并添加一些信息。

```
README.md
1 # This is My version of the README
2
3 Make sure to personalize it with your own welcome message!
```

在第一行我添加了上述两行。确保你的欢迎语比我更有创意。完成欢迎语后，打开 Git Bash。输入以下命令：



```
git status
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$ git status
```

```
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
```

状态命令要求 Git 向你显示已更改的内容。显示的更改反映了 BookContents 仓库中所有内容的文件修改情况。"Changes not staged for commit" 行会显示哪些文件已被修改、添加或删除。

在更改中，你会看到 modified: `README.md` 以及如果要重置文件而丢弃更改的说明。要保留更改，请输入命令：

```
git add README.md
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$ git add README.md
```

这会将 README.md 添加到将与更改检查点一起包含的文件列表中。在 Git 术语中，这会将文件"暂存"以供提交。你可以将此视为游戏中的存档点。如果搞砸了，可以从检查点加载游戏并重新开始。Git 为你的代码赋予了同样的能力。要保存检查点，我们需要使用以下命令提交更改：

```
git commit -m "message to record changes to readme"
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$ git commit -m "Adding changes to README.md"
```

```
[master 58a4fb7] Adding changes to README.md
 1 file changed, 5 insertions(+), 2 deletions(-)
```

`git commit` 命令包含两部分：`-m` 表示我们要向存档点添加备注，以及 "Adding changes to README.md"，即用于标识提交创建目的的消息。

这将变成一个我们可以返回的存档点。你还会注意到显示 `[master 58a4fb7];` 的部分，这是存档点的代号。Git 正是通过这种方式记住你添加到仓库的所有内容。这些数字和字母称为哈希码。你的提交将有不同的哈希，所以如果看起来不同，请不要担心。每个提交都是唯一的。

当你想要将更改保存到 GitHub 账户时，GitHub 就派上用场了。要上传提交，请使用命令：

```
git push

alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$ git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 4 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 402 bytes | 402.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/SharpWithUnity/BookContents.git
f016455..70a7a4  master -> master

alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$
```

取决于你如何设置安全设置，你可能需要输入用户名和密码。完成后，你的提交将被推送到 GitHub。这意味着即使你的电脑被僵尸吃掉，你的工作在 GitHub 上也是安全的。

我们重复的模式是 Add Commit Push。每次想要为工作创建存档点时，请记住“Add. Commit. Push”来创建检查点。

要检查你的工作，请在网页浏览器中打开你的 GitHub 页面。

![](img/c2d973d966e3bd0374c67db0671bafd0_74_0.png)

你对 README.md 所做的更改将出现在你 fork 的仓库中。

## 3.3 让我们构建一个游戏——第 1 部分

另一个可供你使用的资源是 BookContents Git 仓库 SampleGame 目录中的 Unity “SampleGame”。一小组可免费使用的资产已准备好供你在自己的项目中使用。此项目还包含许多辅助对象，将向你展示游戏是如何构建的。

通常，小型游戏工作室会将美术资产与游戏源代码一起存储在 Git 仓库中。我已将一些资产文件存储在 Unity 项目旁边的 Art Assets 目录中。请随意在 Blender 中检查 3D 模型，在 Gimp 中检查 2D 资产。Blender 和 Git 都是开源的，可免费用于非商业用途。

在名为 Unity-SampleGame 的 Unity 项目目录中，你会发现 Assets 拥有各种目录，以使 Assets 目录保持相对有序。专门用于示例游戏的所有资产都位于 SampleGame 子目录下。在那里，你会发现 Meshes、Prefabs、Materials、Textures、Scripts 等各有归属。在 Unity 3D 中启动许多项目已形成组织习惯。你的项目不需要遵循相同的模式，但任何类似的做法在未来都会有所帮助。

从 Unity 资产商店下载资产时，你通常会发现它位于自己的目录中，这与为 SampleGame 创建的目录类似。在 Assets 中为自己的工作创建目录的惯例是标准的，应予以遵循，以避免文件冲突。

要开始新的 Unity 3D 项目，在使用源代码控制之前，你需要查看几个设置的清单。首先是元文件。Unity 3D 创建额外的文本文件，帮助将不同资产相互关联。为了在 Git 中记住这些关联，你需要将它们设为可见。元文件允许编辑器在打开项目时恢复关联。选择 Edit → Project Settings → Editor，找到 Version Control 部分下的下拉菜单，并将 Mode 设置为 Visible Meta Files。

![](img/c2d973d966e3bd0374c67db0671bafd0_75_0.png)

游戏开发周期始于游戏设计文档。这包括玩家所做的事情以及概念艺术，展示玩家体验你的游戏时游戏的外观。游戏设计通常还包括一些故事和世界描述。假设所有这些都已完成，工程工作便开始了。程序员从 Unity 项目开始，有时会开始编写某种技术文档。大型游戏通常涉及特定的编程目标，例如库存数据库管理、自动战利品箱生成或多人匹配策略。在所有这些之前，是原型设计和实验。

实验改变游戏设计是很常见的。通过实验，可能会出现意外的游戏体验。随着代码的编写，新的游戏元素会出现，意外结果也常常因意外或灵感而出现。在 Unity 3D 中进行实验意味着阅读 Unity 3D 工具包中的内容。网上可用的文档通常对每个 Unity 3D 函数给出一般描述，但如果不了解函数的工作原理或其功能，这些描述几乎没有意义。

### 3.3.1 移动实验

在 SampleGame Unity 项目中打开 Assets/SampleGame/Scenes/Chapter3 Unity 场景。场景中央应该放置一个由彩色箭头组成的奇怪小物体。它是通过附加盒体碰撞器和刚体创建的。这使物体具有物理属性，使其在下方地面上落下并停稳而不会翻倒。

![](img/c2d973d966e3bd0374c67db0671bafd0_75_1.png)

此对象已命名为 TransformPrimitive，以表示我们将使用它来展示如何使用游戏对象的 Transform 组件。这个小物体在每个坐标方向上都有箭头，+ 号指向该轴的正方向。附加到此对象上的是一个名为 MovementExperiment.cs 的脚本，我们将在 Visual Studio 中打开它进行检查。它可以在项目的 Assets/SampleGame/Scripts 目录中找到。

Start 函数包含一行代码：

```
// Use this for initialization
void Start () {
    gameObject.transform.position = new Vector3(0, 0, 1);
}
```

这一行告诉对象将 GameObject 的 transform.position 设置为一个新的 Vector3，其中 x 和 y 的值设置为 0，z 设置为 1。作为提示，由于我们是 Unity 3D 新手，场景层级中的大多数对象都是 GameObject。GameObject 是构成游戏场景中可相互作用的不同元素的基本“东西”类型。这是通过阅读 Unity 文档发现的。

### 3.3.2 阅读程序员文档

编程文档已大致标准化，程序员在共享其代码使用方式时倾向于使用类似格式。不幸的是，它仍然由程序员编写，因此对于不熟悉的人来说，定义很晦涩。

大多数时候，会有一种大纲，包含描述 API（即应用程序编程接口）中所有可用内容的条目。你可以直接从 Unity 的 Help → Scripting Reference 菜单中打开网页。

![](img/c2d973d966e3bd0374c67db0671bafd0_76_0.png)

以下页面是 Unity 脚本参考。左侧列显示了 Unity 3D 工程师编写的所有内容，预设了你可能想在游戏中做的事情。这假设你知道如何使用这些信息。

在 UnityEngine 下是你最终会发现对游戏有用的大多数不同系统。在 UnityEngine/Classes/GameObject 中，你会找到描述 GameObject 的条目。

### 脚本 API

- UnityEngine
- UnityEngine.Accessibility
- UnityEngine.Advertisements
- UnityEngine.AI
- UnityEngine.Analytics
- UnityEngine.Animations
- UnityEngine.Apple
- UnityEngine.Assertions





在描述之后，你将看到对象内部可访问的不同事物，即对象的成员。每个成员都是你可以访问、读取或要求对象执行的内容。成员被分为属性、构造函数、公共方法等。

## GameObject
class in UnityEngine / Inherits from:Object / Implemented in:UnityEngine.CoreModule

### Description

Unity场景中所有实体的基类。

**注意：** GameObject 类中的许多变量已被移除。例如，要在 C# 中访问 GameObject.renderer，请使用 GetComponent。JS 脚本使用 GetComponent.Renderer()。

另请参阅 Component。

### Properties

| 属性 | 描述 |
|---|---|
| activeInHierarchy | 定义 GameObject 是否在场景中处于活动状态。 |
| activeSelf | 此 GameObject 的本地活动状态。（**只读**） |
| isStatic | 仅编辑器 API，用于指定游戏对象是否为静态。 |
| layer | 游戏对象所在的层。 |
| scene | GameObject 所属的场景。 |
| tag | 此游戏对象的标签。 |
| transform | 附加到此 GameObject 的 Transform。 |

### Constructors

| 构造函数 | 描述 |
|---|---|
| GameObject | 创建一个新游戏对象，命名为 name。 |

### Public Methods

| 公共方法 | 描述 |
|---|---|
| AddComponent | 向游戏对象添加名为 classname 的组件类。 |
| BroadcastMessage | 在此游戏对象或其任何子对象上的每个 MonoBehaviour 上调用名为 methodName 的方法。 |
| CompareTag | 此游戏对象是否带有标签 tag？ |
| GetComponent | 如果游戏对象附加了类型 type 的组件，则返回该组件；否则返回 null。 |
| GetComponentsInChildren | 使用深度优先搜索，返回 GameObject 或其任何子对象中类型 type 的组件。 |

单击对象的成员通常会显示一个类似页面，上面有函数名称，有时后面跟有使用该成员的示例。GameObject 的文档告诉我们，创建 GameObject 时始终会添加 Transform。

除了在线文档，Visual Studio 还内置了有用信息。打开 SampleGame/Chapter3/Scripts/MovementExperiment.cs 脚本，在 Visual Studio 中右键单击单词 position，从弹出菜单中选择 Peek Definition Alt+F12。在 Visual Studio for Mac 中，你将选择 Go To Declaration ⌘D 以查看类似描述。

```
gameObject.transform.position = new Vector3(0, 0, 1);
```

![](img/c2d973d966e3bd0374c67db0671bafd0_77_0.png)

![](img/c2d973d966e3bd0374c67db0671bafd0_78_0.png)

一个新窗口或窗口的一部分将出现在我们正在查看的代码行下方。此窗口允许我们滚动浏览 position 与之相关的 Transform 类的不同成员。在滚动浏览不同列表时，你会看到一些成员旁边有 `get;` 和 `set;`，而其他成员下仅列出 `get;`。带有 `set;` 的成员意味着这是一个可更改的属性，而仅有 `get;` 的成员则只能读取。

继续向下滚动，你会看到一些以 `();` 结尾的列表，其中一些在括号内包含额外代码，这些称为函数成员。单击左侧边距中带有 + 号的小方框，将展开程序员留下的注释，其中概述了函数或属性成员的用途。

```
// Summary:
// The position of the transform in world space.
public Vector3 position
```

展开 Position 旁边的注释会揭示摘要：世界空间中变换的位置。成员名称前面是 Vector3，表示该属性表示的类型。有了这个，你就开始了解如何在 Visual Studio 中导航，足以开始进行实验。按 Escape 关闭窗口，或单击选项卡右上角的关闭图标。

如果我们想尝试旋转，可能会查看 localEulerAngles，看看是否可以在游戏开始时更改 transform 原始体的旋转。按下 Play 会显示 transform 原始体暂时向上倾斜，然后掉落。随着我们学习更多词汇，文档中的不同部分将更有意义。目前，Static Methods、Inherited Members 等标题可能意义不大，但随着阅读的深入，你会明白。

你为游戏创建的脚本应放在各自的目录中。从 Asset Store 下载的其他 Unity 包通常也会放在各自的项目目录中。诸如 Materials、Prefabs、Scenes 等资源也应各自放在自己的目录中，以保持井井有条。

![](img/c2d973d966e3bd0374c67db0671bafd0_78_1.png)

Unity 3D 还包含一些用于应用内购买和分析的内置包，它们位于项目中 Packages 目录下的子目录中，与 Assets 目录相邻。

当你更有信心时，可以自行继续一些实验。如果不能立即让事情运行起来，不要气馁。随着你对 C# 了解得更多，你也会拥有更多可供实验的知识。当你对这门语言更加熟悉时，你还将学会阅读和理解 Unity 3D 程序员留下的注释的含义。

至少目前，我们有一个项目设置，可以在其中构建我们的示例游戏。

## 3.4 标记

要开始，请打开 BookContents/Chapters/Chapter3 Unity 项目。要查看示例代码，请在 Assets 中查找并打开以各部分命名的 C# 文件。要跟随本章学习，你应该在 Visual Studio 中打开 Tokens.cs 文件，以查看代码的样子。

在书面英语中，语言的最小元素是字母、数字和标点。单独来看，大多数字母和数字缺乏特定含义。字母之后的下一个更大元素是单词。每个单词都有更多含义，但复杂的想法很难用单个单词表达。

为了传达一个想法，我们使用句子。句子中的每个单词都对意图有特定贡献，如下图所示。为了传达一个概念，我们使用分组成段落的句子集合。而要传达一个故事，我们使用组织成章节并整合成书的许多段落集合。

![](img/c2d973d966e3bd0374c67db0671bafd0_79_0.png)

编程具有类似的组织机制。最小的有意义元素是标记（token），接着是语句、代码块和函数，然后是类和命名空间，最终是程序，在我们的例子中，程序就是游戏。在编写 C# 过程中创建的每个文件都称为编译单元（Compilation Unit）或源文件。

我们将从最小的元素开始，逐步编写自己的类。然而，在开始编写复杂代码之前，了解最小的元素以理解所有部分如何组合在一起非常重要。

### 3.4.1 编写 C#

C# 是一种基于英语的编程语言：像任何其他类 C 编程语言一样，它可以分解为标记，即计算机可以理解的最小有意义文本片段。从机械思维的角度来看，写故事是安排单词以传达意义的过程。同样，编写代码是安排标记以指示计算机执行一个过程。标记由单个字符或一系列字符组成。例如，在下面这样的简单语句中，有五个标记。

![](img/c2d973d966e3bd0374c67db0671bafd0_80_0.png)

标记可以分类为关键字、标识符、字面量、赋值运算符和分隔符。上述语句包含五个标记，它们之间由空白字符分隔。这些标记共同构成一条赋值语句。

关键字 int 后面跟着标识符 i。接着是运算符 =，它将运算符左侧的标识符与右侧字面量 0 的值进行赋值。最后一个标记 ; 是一个分隔符，用于结束语句。空白字符和注释（我们尚未介绍）不被视为标记，尽管它们可以充当分隔符。一次性吸收这些内容可能有点多，但随着我们继续，这些术语中的每一个都会得到进一步解释。

```
int j = 0; int k = 1;
```

上面显示的代码是两条语句，分隔符防止计算机将代码误读为单条语句。然而，编写代码涉及人类，因此代码需要人类（或任何可能阅读你代码的其他生命形式）可读。规范代码意味着遵循特定的格式样式。我们将在本章后面深入探讨规范代码样式。

计算机中的每组字符或文本都由词法分析器（有时称为词法器，lexer）转换并转换为符号。这个过程称为标记化（tokenization），或者像计算机科学家所说，词法器将你的代码标记化为符号。标记化后，符号会被解析；这个过程将标记组织成计算机遵循的指令。这种独特的词汇确实将程序员描绘成一群拥有自己语言的奇怪外星人；但是，我保证，在与大多数程序员交谈时，关于词法分析器的谈话并不常见。

这可能看起来是一项大量工作，我们似乎跳入了更复杂的计算机科学主题，但所有这些都在幕后发生，因此你不需要看到任何这些过程。理解编译器的作用及其工作原理很重要，这样你才能以计算机能理解的方式编写代码。因此，一个简单的拼写错误就会阻止词法器构建代码。





计算机无法理解或猜测你想要做什么。因此，如果你错误输入 int i = 0; 而不是 int i = 0;，最后一个标记无法被词法分析器转换为正确的符号，因此该语句根本不会被解析。这段代码在编译之前就会产生错误。

## 3.4.2 注释初探

在 Assets 目录中打开 Comments 脚本。我们想要调查的第一种标记类型之一是注释。代码中的每个部分都会有对应的注释，如下所示。

```
/* *******************************
 * Section 3.15 Comments a first look *
 ******************************* */
```

我们将在第 3.14 节中详细介绍各种注释类型及其用法，但在继续之前，了解它们的外观很重要。在每个 C# 源文件中，你会看到以 // 开头的各种行。这告诉词法分析器忽略该行 // 之后出现的任何内容。

```
//This is a single line comment.
```

```
// <- the two forward slashes make
// any line invisible to the lexer
```

注释允许 C# 脚本的作者向其他读者提供代码本身未包含的任何信息。除了 // 注释之外，还有 /* 注释 */，/* 注释 的开始和结束 */ 之间的任何内容也会对词法分析器不可见。

```
/*
↑
└ This is a multiline comment.
    everything between the opening
    token slash star stays hidden
    until you get to the closing
└ slash star
↓
*/
```

两种注释类型在每章提供的所有代码示例中都被广泛使用。

```
/* not hidden */
/*
 ↓
/*hidden*/ int i = 0; /*hidden*/
```

在某些情况下，可用代码会隐藏在注释后面。要查看代码的工作原理，请删除代码行开头的 //，以便将语句暴露给词法分析器进行编译。要隐藏代码，只需将 / 放回行首即可。程序员经常将正在处理的代码留在注释中，以保留工作进度，因为他们知道代码尚未完全正常工作。

```
/* uncomment one of the three someInt lines
 * below by deleting the //
 * then make sure that only one
 * is visible to the lexer by commenting
 * the others out.
 */
int someInt = 0;//I print 0 through 10
//int someInt = 3; //starts at 3
//int someInt = 11; //this won't print
while (someInt < 10)
{
    System.Console.WriteLine(someInt);
    someInt++;
}
```

以 // 开头的单行注释在代码中被广泛使用，目的是让你取消注释以查看代码的工作原理。取消注释一行并注释掉另一行是测试解决问题的各种方法的常见策略。

在干净的代码库中，代码本身会清楚地说明它在做什么。注释应保持最少。如果一个函数需要注释来解释其工作原理，那么该函数可以重写得更易于理解。

## 3.4.3 分隔符标记

最常见的分隔符是分号 (;)。这个标点符号用于结束代码语句。其他分隔符标记成对出现。花括号成对用于分隔代码语句组。开始花括号是 {，其尖端指向组的外部；这与 } 配对，} 关闭花括号对。

```
/* [ Opening           *
 *                   Closing ] *
 *                   }           *
 * { Curly braces    }           *
 * [ Square Brackets ]           *
 * ( Parenthesis     )           *
 * < Angle Brackets  >           */
```

圆括号以 ( 开始，以 ) 结束，而方括号以 [ 开始，以 ] 结束。不同的开始和结束花括号、方括号和圆括号有特定用途，用于帮助识别它们的用途。还有尖括号 < 和 >；这些用于括起数据类型。不要忘记单引号 ' 和双引号 "，它们也成对使用，用于括起称为字符串的符号。

> 注意：在许多文字处理器中，经常使用开始引号和结束引号（“和”）。词法分析器不识别这些智能引号，因此编程文本编辑器使用直引号（"）代替。一旦你意识到编程中使用的字母、数字和每个字符都被解析为美国信息交换标准代码（ASCII）或 Unicode 转换格式（UTF）-8、-16 或 -32，这些微妙的变化就不那么微妙了。ASCII 和 UTF 都是计算机用于读取文本的字符数据库的名称。计算机不使用眼睛来阅读。相反，它们使用数字数据库来查找正在使用的每个字符。因此，对于计算机来说，如果使用 UTF-16，“ 看起来更像 0x201C，而 ” 看起来像 0x0022（预期的引号）。

花括号在代码中用于分隔语句。圆括号通常用于接受数据。方括号通常用于帮助识别数组。我们稍后将介绍数组；在得到解释之前，可以把它想象成电子表格或方格纸。

```
int[] arrayOfNumbers = { 1, (int)3.0, 9000 };
```

上述语句将三个数字赋值给数组。花括号包含由逗号分隔的一对语句。花括号中的第二条语句将带有点号 (.) 的数字转换为不带点号的数字。这需要一些解释，但习惯看到这种情况是件好事。我们很快就会了解什么是数组，以及点运算符。

![](img/c2d973d966e3bd0374c67db0671bafd0_83_0.png)

在学习编程时，你经常会看到许多看起来可能没有任何含义的奇怪标记。由你来观察遇到的每个标记，并尝试理解它的作用。如果没有任何语句说得通，那也没关系。目前你不需要理解所有这些的含义，但你很快就会明白。

## 3.4.4 运算符标记

运算符类似于关键字，但仅使用少数非单词字符。冒号或分号是运算符；与关键字不同，运算符会根据其出现的位置或使用方式改变其功能。这种行为转换称为运算符重载，是我们稍后将介绍的一个复杂主题。同样重要的是要知道，在需要时可以自定义运算符。

在 C# 中，逗号有不同的含义。逗号用于分隔不同的数据值。另一个特殊的运算符标记是分号。

```
/* semicolon operator */
/*
↓
public class Example : MonoBehaviour
{
}
```

在这里，冒号用于类名之后，以通知编译器我们将要添加到名为 MonoBehaviour 的预先存在的类中。在这种情况下，冒号会告诉我们的类向 MonoBehaviour 添加新行为。这意味着在已存在的类基础上进行构建。我们正在创建与 MonoBehaviour 相关的新子对象；这是由 Unity 3D 开发人员创建的类。以下是你在 C# 中可能遇到的各种数学相关运算符的列表。

| 符号 | 描述 |
| :--- | :--- |
| = | 赋值运算符 |
| + | 加法运算符 |
| - | 减法运算符 |
| * | 乘法运算符 |
| / | 除法运算符 |
| % | 取余运算符 |

运算符提供了我们在代码中进行数学运算的基本能力。运算符是处理变量之间特定操作的特殊字符。运算符和变量出现的顺序或记号通常使用以下记号或数学语法来教授：a + b = c。然而，在编程中，更倾向于使用以下形式：c = a + b；之所以做出更改，是因为 C# 中的 = 运算符与数学课上通常教授的功能不同。

### 结果 = 操作

```
c = a + b;
```

= 运算符的左侧是赋值侧，右侧是操作侧。这强调的是分配的值，而不是如何分配。结果比如何解决问题更重要，因为计算机在进行数学运算。在编程中，上述示例应读作“c 被赋值为 a 加 b。”

## 3.4.5 字面量

字面量有多种不同形式的值。字面量是你赋值给变量或用于与变量比较的内容。字面量可以被视为以字面方式使用的标记。数字可以称为数值字面量。像 “This is a string” 这样的词也被视为字面量。

数字也是字面量。int 或整数是像 1 或 100 这样的整数。我们习惯看到像 10,000 或一万这样的大数字，每千位用逗号分隔。然而，在 C# 中，逗号有不同的含义。对编译器来说，10,000 是一个值 10，后面跟着一个不同的值 000，即第二个数字。这会导致问题，因此大数字需要不带逗号地编写。所以，在 C# 中，一万需要写成 10000，不带逗号。

```
Vector3 vector = new Vector3()
{
    /* commas separate terms */
    /*
    ↓ ↓
    ↓ ↓
    */
    x = 1, y = 2, z = 3
};
```

```
/*
   commas separate terms
*/
/*
   ↓ ↓
   ↓ ↓
*/
for (int i = 0, j = 1 ; i++, j++)
{
}





在为变量赋值时，我们经常使用字面量来为特定内容设置值。例如，如果我们想将弧度转换为角度，我们使用公式 degrees = (radians × π) / 180 来得到答案。在 C# 中，这看起来如下：

```
float degrees;
float radians = 3.14159f;

degrees = (radians * Mathf.PI) / 180;
Debug.Log("Degrees from 3.14..." + degrees);
```

示例显示 float radians = 3.14159f;，其中 3.14159f 是赋给 radians 的字面量。稍后 Mathf.PI 不是字面量，而是一种称为 const 的不同类型的数字；稍后会详细介绍。radians 是一个被赋予字面量的变量。然后我们用 180（也是一个字面量）将其除。

当像 180 这样的值直接在代码中使用时，有时被称为“硬编码”值。在数学不会改变的情况下，例如弧度转角度，这并不是一种不良做法。但是，在某些情况下，例如屏幕分辨率，硬编码的值可能会适得其反。

如果你想检查鼠标指针相对于屏幕中心的位置，你可能会使用屏幕宽度的一半和屏幕高度的一半来获取屏幕中心。假设你使用的计算机屏幕宽度为 1920 像素，高度为 1080 像素，你可能会使用 x = 960 y = 540 作为屏幕中心。如果屏幕分辨率发生变化，这就不对了。一旦你将项目构建为可分发的游戏，就无法更改硬编码的值。

当某内容放入引号中，例如 “I’m a literal”，你正在编写字符串字面量。字面量在几乎所有编程语言中都很常见，并构成了 C# 数据类型的基础。目前，我们只涉及几种不同类型的字面量，但很快我们就会了解更多。

## 3.4.6 传递性和非传递性操作

在数学课上，有时会讲到某些操作具有传递性，而另一些则没有。例如，2 + 3 + 4 和 4 + 3 + 2 得到相同的值。每个数字出现在运算符之间的位置无关紧要，因此 + 运算符被认为是传递性的。这一概念在 C# 中也成立。当我们开始混合运算符时，结果会发生变化。

```
int a = 1 + 2 - 4 + 7;
int b = 7 + 4 - 2 + 1;
int c = (7 + 4) - (2 + 1);
int d = (1 + 2) - (4 + 7);
```

这段代码片段展示了使用相同运算符但数字位置不同而得到两种不同结果的情况。稍后当我们开始在游戏中使用它们时，我们将看到如何克服这些问题。运算符顺序是需要注意的事项，在构建计算时测试每个步骤非常重要，以确保最终结果符合我们的预期。

为了确保操作按预期发生，你可以使用括号来包含操作数，也可以分别进行每个计算。我们稍后会更深入地探讨运算符，但这要等到我们对 C# 基础有更深入的理解之后才能进行。

## 3.4.7 综合运用

Unity 3D 工程师准备了许多专门针对游戏开发的数据类型、函数、对象和类。类通常协同工作以共享和操作数据。这条规则有例外，但 C# 允许多种不同的编写风格和范式。

创建数据会产生对象的组件。通常，你创建了一个可以多次重复使用的东西。一旦你通过添加寻脑逻辑和停止僵尸所需的子弹数量来创建一个僵尸，只需复制该僵尸即可创建一群来恐吓你的玩家。

随着我们继续深入，我们将更熟悉将类用作对象的含义；教程将致力于确保这一切都清晰明了。

```
public void Start()
{
    int i = 0;
    while (i < 10)
    {
        Debug.Log(i);
        i++;
    }
}
```

在第 3 章的 Assets 目录中，你会找到一个名为 Tokens_Scene 的 Unity 场景。打开它并按下编辑器内播放按钮。打开 Console 窗口，你将看到以下输出。

![](img/c2d973d966e3bd0374c67db0671bafd0_86_0.png)

让我们来分解这个代码示例。第一个单词是 public，它是一个关键字，后面跟着另一个关键字 token void。Start() 是一个标识符。Unity 场景中的一个名为 Tokens 的游戏对象附加了 Tokens.cs 脚本，Unity 在游戏开始时执行 Start() 函数。

Start 后面的括号是运算符，当我们需要为函数提供参数时使用。参数将在第 3.3.2 节中讨论。目前，请记住函数标识符后必须同时包含开括号和闭括号。它们很有用；相信我。

要开始函数的内容，我们从花括号开始，即开花括号 { 和闭花括号 }。函数将执行的所有内容都必须包含在这两个花括号之间。出现在它们之外的任何文本都不会成为 Start() 函数的一部分。花括号中包含的代码成为函数代码块，或代码块。

函数代码块中的第一条语句是 `int i = 0;`，这是一个赋值语句，我们声明 `int i` 然后使用 `=` 为 `i` 赋予字面量值 `0`。然后它用 `;` 运算符与下一条语句分隔。

赋值语句后面是 `while (i < 10)`，这被称为循环条件。我们将在稍后的第 4.12 节中了解更多关于循环条件的内容。这个循环语句后面跟着一个开花括号 `{`。这表示专门为 while 循环编写的代码块。

代码块包含语句 `Debug.Log(i);`，这是一个使用 `i` 作为参数或实参的函数调用。在打印函数调用之后是 `i++;`，它对变量 `i` 应用后自增运算符 `++`。这个代码块以闭花括号 `}` 结束。

while 代码块和 `int i = 0;` 都位于 `Start()` 代码块内。为了使代码更易读，添加了制表符以指示各部分代码之间的分隔。现在，请享受我们拥有描述上述代码示例中所有内容的词汇这一知识。我们可能不理解所写的一切，但我们已经拥有了一些可以开始的词汇。

## 3.4.8 我们学到了什么

程序员对语法非常讲究。他们必须如此。以下两条语句非常不同：`int myInt0 = -1;` 和 `Int myInt0 = -1;`。第一条可以编译；第二条至少有五个错误。你可能无法发现第二条语句中的问题，但在下一节结束时你会发现。

互联网论坛是学习编写代码时寻求帮助的绝佳来源。向程序员寻求帮助时，最好限定主题并仔细斟酌用词。询问“我该如何编写一个你用火焰喷射器射杀僵尸的视频游戏”涉及如此多不同的概念，以至于没有人能告诉你从哪里开始。最好的结果可能是你得到一本亚马逊图书的链接。在一条帖子中，你要求太多了。

如果你提出一个更小的问题，例如“我该如何在僵尸被弹丸击中后给它附加火焰？”，你更有可能得到答案。在与程序员交谈时，使用正确的语法，并提供你的代码是什么样子的上下文，询问为什么它不起作用，你更有可能得到你想要的答案。

## 3.5 语句和表达式

要继续，请打开 `StatementsAndExpressions.cs` 文件以跟随学习。阅读书籍或故事时，你从有序的单词链中提取含义。同样，计算机从有序指令链中提取命令。在英语中，我们称之为句子；程序员称之为 `statement`（语句）。语句被认为是任何由分号分隔的、完成某种任务的代码块。

任何给定任务的核心是 `algorithm`（算法），不要与 logarithm（对数）混淆。算法是完成任务的系统化过程。从许多方面来说，你可以将其视为食谱，或者更确切地说，食谱是制作食物的算法。

完成一项任务可能只需要一两条语句，也可能需要数百条语句。这完全取决于给定任务的难度。每个单独的语句都是迈向目标的一步。这就是花几分钟煎鸡蛋和花一小时烤舒芙蕾之间的区别。每个单独的步骤通常都很简单；重要的是最终结果。

这些句子，即语句，有不同的形式。语句可以声明变量并为其赋值。这些被称为 `declaration`（声明）和 `assignment`（赋值）语句。这些语句用于设置各种类型的数据并为其命名。





## 3.5.1 Expressions

The subjects of your statements are called identifiers. An assignment statement is used to give an identifier a value. When you read “The menu has kale for lunch and broccoli for dinner.” The C# version might look a bit like the following:

```
private enum Food
{
    kale,
    broccoli
}
Food lunch = Food.kale;
Food dinner = Food.broccoli;
```

Assignment statements often incorporate some sort of operation. These are called expressive statements. Different from expressing an emotion, expressions in code look more like “x + y.” Expressions process data. After processing, the result of an expression can be assigned to a variable. We’ll learn more about variables and assignments in Section 3.10.2. Literals can also be used in an expression, for example myInt = x + 1; where 1 is a literal, but x may be a variable assigned before this expression. Together, x + 1; is an expressive statement, but x and 1 alone are not.

A collection of statements is called a code block, like a building block, something that’s used to build. When writing a story, we call a collection of sentences a paragraph. The statements in a block of code work with each other to accomplish a task. An expression can also ask a block of code to execute. This is called an invocation expression or an expression that invokes a method.

## 3.5.2 How Unity 3D Executes Your Code

When a class is created, the contained instructions are not carried out at the same time. As it’s been explained, each collection of parts in a class is made up of lines of text called statements. Each statement is carried out in order. Where the computer starts is usually depending on which collection of statements it’s told to start with. You’re in charge of how the code is started.

Unity 3D provides us with a function called Start(), which we’ll go into later. However, this is the preferred place to begin our code using Unity 3D. Once Start() is called, the computer goes to the first line in Start() and begins to carry out the instructions written there. As the computer gets to each statement the computer starts on the left of the statement and works its way to the right. Basically, a computer reads code like you’re reading this sentence. In our examples we’ll add code to the Start() method provided by Unity to run code when a scene is first started. If we want to repeat our code with every frame then we’ll use the Update() method.

This is different from other development environments which often use Main() as their first place to begin running the code. When you start writing software in other environments you’ll most likely start with Main(). We don’t have to get into that right now, but it’s good to know once you’re done with this book.

## 3.5.3 Thinking in Algorithms

An algorithm is a step-by-step process. This lends itself to being written in an imperative programming language like C#, which executes operations one at a time and in order. Algorithms are written with statements starting at a beginning statement and finishing that statement before moving on to the next.

Just because we know what an algorithm doesn’t mean it’s any easier to create one. Therefore, how do we go about writing the all-important algorithms? The first thing should be how you might accomplish any given task by hand.

As an example, say we’re a computer surrounded by a mob of zombies. Thankfully, computers are very fast so we can do a lot before the zombies can get to us. With this in mind, we’re going to want to focus on the zombie closest to us. Unfortunately, computers are also very dumb, so there's nothing which allows us to just guess at which one is the closest.

First, we're going to need to know how far away every zombie is from our point of view. Therefore, the computer would probably start with measuring the distance from itself to every zombie available to make a measurement to. After that we're going to have to compare zombies and distances, so we'll start with the first zombie we found and compare its distance to the next zombie we found.

If the next zombie is closer, we'll have to remember that one as being the closest one we've come across. Otherwise, if the next one is farther away, then we can forget about him and move on to the next zombie and compare numbers again. Once we've gone through all the zombies, we should have identified the zombie who is the closest one to us.

The process which we just thought through is an algorithm for finding the zombie closest to us. It's not complex, but we had to do a few steps to get it. First, we needed to get a list of all the zombies we needed to sort through. After that it was an iterative process, by which we needed to remember one zombie as the closest one, then compare others against him to decide whether he would retain the status of being the zombie nearest to us. We'll be going over many of these problem-solving thought processes as we learn how to program.

This algorithm would look something like the following code block:

```
void Update()
{
    // Gather Data
    float closestDistance = Mathf.Infinity;
    GameObject closestGameObject = null;
    GameObject[] allGameObjects = FindObjectsOfType<GameObject>();

    // Process Data
    foreach(GameObject g in allGameObjects)
    {
        // Gather Data
        bool notMe = g is this.gameObject;

        // Process Data
        if (notMe)
        {
            // Gather Data
            Vector3 otherPosition = g.transform.position;
            Vector3 mPosition = transform.position;
            Vector3 difference = otherPosition - mPosition;
            float distance = difference.magnitude;

            // Process Data
            if(distance < closestDistance)
            {
                closestDistance = distance;
                closestGameObject = g;
            }
        }
    }

    // Gather Data
    Vector3 myPosition = transform.position;
    Vector3 closestPosition = closestGameObject.transform.position;
    Color red = Color.red;

    // Process Data
    Debug.DrawLine(myPosition, closestPosition , red);
}
```

We won't cover the entirety of how this code works, as we are yet to discuss the bulk of what's going on here, but in short, we gather data, then process data. We repeat the pattern of gathering data, then processing it. At the beginning, we gather data; a starting distance, a close game object and all the game objects in the scene. Then we process it with `foreach(GameObject g in allGameObjects)`. This happens again once in the foreach loop. You can see the pattern in this example, but this pattern exists throughout most programming tasks. Gather the data you need, then process it.

Just for a proof of concept we draw a line from the object. Because the script is attached to the object, we draw a line from the object the script is attached to toward the object selected as the closest. The scene will look something like this:

![](img/c2d973d966e3bd0374c67db0671bafd0_90_0.png)

To view this open the StatementsAndExpression_Scene in the Editor and press the Play-in-Editor button, then switch over to the Scene panel. The Debug.DrawLine is not visible in the Game view and is only visible in the Scene editor. You can move some of the objects around the sphere to see the red line switch to different objects as they change distances. We put the code in the Update() method to make sure that the line is always visible, and the closest object can change if you move the objects around.

Programming is a lot more about thought process than it is about processing. In other words, programming is less about how to do multiplication as it is about what to do with the result of a multiplication. In our everyday life we take for granted the everyday things we do on a regular basis. However, take a moment and really consider the complexity involved with something as simple as breathing. Your diaphragm is receiving signals from your autonomic nervous system, causing several chemical reactions in the diaphragm's muscle tissue, which then pull proteins toward one another causing it to contract. This in turn creates a lowered air pressure in your lungs, which pulls in air. A number of chemical processes allow the oxygen in the atmosphere to enter your blood stream. Thankfully, all of this happens without our thinking of it because of chemistry and physics. In programming, nothing is so automatic.

### 3.5.3.1 Wash, Rinse, Repeat

In our everyday life we see instructions written everywhere. However, if we follow instructions too closely we'd run into problems. If you interpreted, for example, the instructions on most shampoo labels like a computer we'd run out of shampoo the first time we used it.

To interpret the “wash, rinse, repeat” instructions like a computer we’d wash our hair, rinse it, then wash our hair, then rinse it, then wash our hair, then rinse it, ... you get the picture. You’d continue the process until you run out of shampoo. Because there are no further instructions, once the shampoo has run out, a computer would send out an error of some kind. There wasn’t a number given for how many times the instructions should be followed; there was no way to terminate the process, as a programmer would say. A computer would need to have the “shampooing” process killed to stop washing its hair. Simply put, computers lack common sense.

Here’s a simple scenario: A spouse tells the programmer to go to the grocery store and says “Get some bacon, if there’s milk get three.” The programmer comes home with three packs of bacon, and no milk. If this makes sense, then you’re thinking like a programmer. There are conditions to tell the programmer to get three packs of bacon if milk was available; just the fact that there was milk meant bringing home 3 x bacon.

## 3.5.4 What We've Learned

Programmers are often a group of literal thinkers. A programmer uses a different thought process from the artist. In terms of order of operation, programmers take things one step at a time. An artist tends to start with a broad picture, then refines detail where necessary. This process in programming terms is an imperative procedure, a step-by-step process where operations are carried out in a linear fashion.

As an artist or newcomer to programming, this imperative process can be a bit out of the ordinary. With some time and practice, however, this paradigm of thinking will become second nature. The approaches a programmer and an artist would take to solve a problem often diverge.

To learn how to write code is to learn how to think like a programmer. This may sound a bit awkward, but perhaps after some work, you’ll understand why some programmers seem to think differently than everyone else.

## 3.6 Keywords

Keywords are special words, or symbols, that tell the compiler to do specific things. For instance, the keyword class at the beginning of a line tells the compiler you are creating a class. A class declaration is the line of code that tells the compiler you’re about to create a new class.

```
class ClassName
{
}
```

The order in which words appear is important. English requires sentences and grammar to properly convey our thoughts to the reader. In code, C# or otherwise, programming requires statements and syntax to properly convey instructions to the computer.





![](img/c2d973d966e3bd0374c67db0671bafd0_92_0.png)

每个类都需要一个名称；在上面的示例中，我们将类命名为 ClassName，虽然我们也很容易将类命名为 Charles。当一个新类被命名时，该名称就成为一个新标识符。这也适用于每个变量的名称，尽管作用域限制了变量标识符存在的时间长度和位置。我们很快将学习更多关于变量和作用域的内容。

关键字只能用于 C# 预期的用途，不能用于其他任何目的。这些被称为保留关键字。有些关键字仅在与其他关键字一起使用时才会出现。虽然存在例外，但一般来说，关键字会向词法分析器传达特定命令。因为关键字是出于特定原因被保留的，所以你不能将它们用于预期目的之外的任何事情。在 C# 中，总共有大约 80 个你应该了解的关键字。我们现在不需要逐一讲解，而是会在遇到它们时再学习。

```
int abstract = 0;
```

因为 abstract 这个词是保留关键字，所以你不能将其用作变量名。上面的类包含一个错误，用于告知你 abstract 关键字的正确用法。

## 3.6.1 class 关键字

要创建一个名为 Charles 的类，我们使用了关键字 class。该关键字指示 C# 期待一个用于标识新类的单词。接下来的单词将成为类的新标识符。在此示例中，class 用于为类命名。关键字通常位于一个单词之前，计算机会将其后的单词用作标识符。

Charles 的内容定义在花括号之间。在类定义之后，左花括号 { 后面跟着任何使 Charles 成为一个合法类所需的语句。当你完成 Charles 内容的定义后，使用右花括号 } 表示你已完成 Charles 类的定义。

```
class Charles { }
```

需要注意的是，类和关键字都以小写字母开头。C# 是一种区分大小写的编程语言，因此 Class 和 class 是两个不同的东西。在 C# 中，没有 Class 关键字；只有以小写 c 开头的 class 才可以使用。C# 中的每个关键字都适用此规则。

不过，编程的工作方式是这样的：class Charles { } 以左花括号 { 指示的类开始和右花括号 } 指示的类结束，之后我们再回头添加主体。并非所有事情都以这种方式工作，在理解流程之前需要花一点时间适应。不过，经过一些练习后，这自然会变得熟悉。

现在我们有了一个名为 Charles 的新类，它没有数据且不执行任何操作。这是可以预期的，因为我们尚未添加任何数据或函数。你也可以使用这样的术语：这个类被标识为 Charles。

Unity 3D 无法直接使用这个类。它缺少 Unity 3D 游戏引擎直接与该类交互所需的一些必要补充。具体来说，这个类没有足够的信息来让 Unity 3D 知道该如何处理它。然而，有一些方法可以使最小类（例如 `Characters`）在 Unity 3D 中非常有用，但在做到这一点之前，我们需要学习大量内容。

在第 2.4 节中，我们查看了一个完整的源文件 `Example.cs`，它已准备好在 Unity 3D 中使用。然而，在添加所有其余关键字和声明以使其在 Unity 3D（我们的游戏引擎）中发挥作用之前，了解什么构成了最小类非常重要。

请记住，没有两个类可以共享相同的名称。我们稍后将详细介绍类名称以及所谓的命名空间。类的内容包含在以下一对花括号中。位于左花括号 `{` 和右花括号 `}` 之间的所有变量和函数都成为类对象的内容。

本章中我们将遇到的其他关键字包括用于指示变量类型的关键字。接下来几章中将介绍的一些变量关键字如下：

- int
- float
- string

这些关键字指示一种变量类型。还有更多，但我们将仅以这些为例。int 变量类似于以下内容：

```
int i = 0;
```

float 类似于以下内容：

```
float f = 3.14159f;
```

string 用于存储类似以下内容的单词：

```
string s = "some words in quotes";
```

如果 int 和 float 看起来相似，那是因为它们都处理数字，但正如我们将看到的，当计算机使用它们时，数字的行为会有很大不同。关键字使用非常频繁，并且它们区分大小写。因此，`int` 和 `Int` 是不同的东西，所以使用 `int i = 0;` 将不起作用。只有 `int` 被识别为关键字，并且没有编写任何定义来告诉 C# `Int` 是什么。关键字也用于指示代码行为的特殊变化。关键字 `if` 用于根据条件语句控制代码执行。

![](img/c2d973d966e3bd0374c67db0671bafd0_93_0.png)

```
if ( i < 10 )
{
    // Code goes here.
}
```

随着你接触越来越多的关键字，你创建新代码的能力也将随之扩展。关键字构成了使用 C# 所需的复杂词汇。

## 3.6.2 我们学到了什么

这是一个简短的章节，但它涵盖了 C# 构造的一个基本组成部分。类既是构建指令，也是对象必须遵守的规则。编写复杂类需要循序渐进的方法。关键字是任何编程语言的重要组成部分。有些语言的关键字非常少。LISP 只有区区 18 个关键字，C# 有大约 76 个，而 COBOL 有超过 400 个保留用于特殊用途的单词。

大多数编程语言为相似目的使用相同的关键字。var 关键字通常用于指示正在声明一个变量。由于编程语言之间存在相似之处，一旦你学会了一门语言，通常就很容易上手并学习新语言。

## 3.7 空白字符

打开 Chapter3 Unity 项目 Assets 中的 WhiteSpace.cs 脚本。空白字符是指单词和行之间的空格。在打字机仍然流行时，换行是通过推动一个杠杆来实现的，该杠杆推动固定纸张的滚筒，将带有字母的锤子重新定位到下一行的开头。这就是“回车字符”这一术语的起源，其中固定纸张的机构被称为回车架。现在，这些被称为换行符、下一行字符、行分隔符或段落分隔符。还值得注意的是，这些是唯一的 Unicode 字符。在 Windows 上，你可以在“编辑” → “高级” → “查看空白字符”下找到该选项。

![](img/c2d973d966e3bd0374c67db0671bafd0_94_0.png)

在 OSX 的 Visual Studio Community 中，你可以在“首选项” → “标记和标尺” → “显示不可见字符”中找到该选项，并选择“始终”。

![](img/c2d973d966e3bd0374c67db0671bafd0_95_0.png)

与字母和数字一样，空白字符也是你在代码中输入的字符。在编辑器中，你会看到淡淡的点和箭头，在 OSX 上，你会看到代码中间散布的 \n 标记。

```
1 // Chapter - 3.6 - White Space
2
3 class WhiteSpace {
4
5     // Use this for initialization
6     void Start () {
7
8     }
9
10    // Update is called once per frame
11    void Update () {
12
13    }
14
15 }
```

在许多情况下，换行符、空格和制表符仅存在以帮助使代码更易读。并且，取决于程序员接受过什么样的培训，空白字符的使用方式会有所不同。例如，在函数声明后添加空白字符是不必要的，花括号的位置几乎可以移动到函数内容之前或之后的任何位置。显示空白字符并非必要，但在与程序员交谈时了解空白字符的含义是件好事。如果现在这些都说不通，以后会明白的。花括号的位置很容易更改；这些决定常常导致程序员之间关于标准的争论。无论哪种方式，差异都很小。但是，保持自己的代码一致性有助于你更快地阅读代码并发现错误。





重要的是要记住，如果你将与更多受过正统训练的程序员一起工作，他们在阅读格式糟糕的代码时可能会头疼。在制定自己的类和函数格式化方式之前，最好先模仿你程序员朋友的风格。毫无疑问，在读完本书之前，你在空格使用和格式化自己的代码方面会形成自己的看法。

通常，代码可能看起来像下面这样：

```
void MyFunction()
{
    int i = 0;
    while (i < 10)
    {
        System.Console.Write(i);
        i++;
    }
}
```

这看起来像是一组可读的语句。然而，编译器对你如何使用空格毫不在意。因此，下面是这段代码示例去掉不必要的空格后的样子：

函数中仍然使用了一些必要的空格字符来分隔不同的标记。void 和 MyOtherFunction 之间有一个空格，int 和 i 之间也有一个空格。无论如何，在使用关键字后都需要空格。关键字是 C# 保留的唯一单词。如果我们使用 voidMyFunction()，则会出现错误，指出不知道 voidMyFunction() 是什么。空格也用于使代码更易读。没有空格，代码就更难理解。

```
imagineforamentwhatenglishwouldlooklikewithoutanyspacesorpunctuation
```

空格也应根据需要使用。我曾经和一个程序员合作，他在不同函数之间插入几页的空格。他说，当屏幕上一次只显示一行代码时，这样更容易专注于他正在查看的内容。当然，这让其他程序员抓狂。这几乎不是一种常见做法。

虽然他有道理，一次专注于一个代码块很重要，但有一种叫做代码折叠的功能，我们稍后会学习，它可以帮助你更好地组织代码。

## 3.7.1 代码风格

程序员之间经常讨论代码风格。基于空格的使用，可能会爆发许多激烈的争论。这些差异完全基于风格，在大多数情况下对代码的效果没有影响。在以下片段中，{ 的位置不同。

```
void SomeFunction() {
    // Some Code here...
}
```

```
void SomeOtherFunction()
{
    // Some Other Code here...
}
```

两个函数的执行效果相同，但第一个花括号 { 的位置会使代码更易读或更难读，这取决于你的习惯。Unity 的开发人员为我们提供了第一个版本，但为了清晰起见，我们将坚持使用第二个版本。

变量在语句中出现的位置或单行中可以出现多少条语句等细节，通常取决于程序员学习编码的方式。老派程序员更喜欢代码行不超过 80 个字符。这一限制形成于 1928 年，当时 IBM 打孔卡在纸上只有 80 列可以打孔。虽然你不太可能需要与老顽固合作，但至少现在你知道他们为什么可能会脾气坏了。

今天，除了使语句难以阅读之外，没有物理限制。如果一行代码横跨屏幕的多个宽度，那它可能很难阅读。在这种情况下，最好将语句拆分成几个较小的语句。这有助于保持代码更易读。在本书的篇幅限制内，我们也受到一定限制，因此我们也将根据书页边距的宽度来限制语句的长度。

同样，如果你有一个漂亮的 4K 显示器，你可能习惯阅读超长的行，但如果你被困在低分辨率的笔记本电脑上，你可能讨厌为了阅读单个语句而不得不左右滚动。请考虑这样一个事实：不是每个人都有巨大的显示器。

在写完代码几天后或几周后解读自己的代码，与将代码交给他人并让其能够阅读同样重要。我曾多次回到几周前写的项目，花几分钟试图弄清楚自己写代码时在想什么。有时，只需几天我就会忘记自己写的代码。更糟糕的是，如果我在半睡半醒之间写代码，我可能在到达语句末尾之前就忘记自己在做什么了。

归根结底，由你决定坚持什么。然而，挑剔他人的代码并重新格式化被认为是失礼的。代码有时会变得非常私人化，重新格式化代码可能会让人感觉像有人偷偷溜进你的卧室，重新整理你的袜子抽屉。

另一个常见的争论在于使用制表符还是空格。在你的 IDE（集成开发环境）中，你可以告诉编辑器一个制表符代表多少个空格，通常这个数字是 4 个或 2 个空格。风格指南经常提到这一点，在大型企业环境中，通常会强制执行某些偏好。这不是你需要立即关心的事情，但了解外面有些程序员对什么效果最好有强烈的看法是件好事。

## 3.7.2 我们学到了什么

空格和格式对于创建整洁易读的类很重要。每家大公司都会有一套程序员需要遵守的规则。这些被称为编码标准的规则，通常由首席程序员维护，并且因公司而异。

较小的工程师团队可以有一套限制较少的规则，但这往往会导致一些令人困惑且大量不可读的代码。每个人都有自己的编码风格和偏好。如果有一套既定的编码标准，那么最好遵循它。

就本书而言，最好先学习如何让代码运行，再担心严格的编码规则。代码格式和风格很重要。你如何通过代码表达自己由你决定，只要它能运行即可。让代码运行起来已经是足够大的挑战；随着时间的推移，当你看到不同代码风格的好处以及它们如何有助于代码的可读性时，风格和正确的格式会自然而然地掌握。

## 3.8 代码块

为了跟进，请打开 Chapter3 Unity 项目中的 CodeBlocks.cs 文件。代码块，或称为“代码块”，是分组在一起的语句集合。该块或段由起始花括号 { 分隔，并以结束花括号 } 结束。C# 程序员通常使用制表符来缩进代码块的内容。

这使不同的块更易读。当我们有嵌套块时，这会更加明显。像 Python 这样的某些语言依赖制表符来指示独立的代码块。代码块有助于将语句组织在一起，形成一组连续的步骤。

习惯间距的使用对于编写可读代码至关重要。接下来，我们将使用一个逻辑控制语句，后跟一个代码块。这个 `if` 语句的块向右缩进，以表明它被限制在逻辑控制语句内。

```
// im outside of the block of code below
if (true)
{
    // code goes here
    // im also in this block of code
}
// im outside of the block of code above
```

如果我们查看更复杂的代码部分，就可以看出使用制表符来区分代码为什么很重要。查看代码时可能不明显，但程序员对文本布局非常讲究。每个程序员都有自己偏好的风格，但可以肯定的是，大多数，如果不是全部，程序员都讨厌看到格式糟糕的代码。

```
int i = 7;
int j = 13;
if (i < j){
    j = 7;}
```

在上面的示例中，我们可以清楚地看到 `int j` 被设置了两次。不明显的是为什么它被声明了两次。所有行都从同一位置开始，看起来很拥挤。编程工具提供了许多文本布局选项，因此使用空格来分隔不同的代码块。

```
int k = 8;
int l = 9;
```

```
if (k < 1)
{
    l = 8;
}
```

通过添加一些空格，我们可以使 `if` 语句更加显眼。在代码块周围添加空格对于保持可读性很重要。还有一些代码块可以位于另一个代码块内。一般来说，它们都与同一个块相关。块中的块称为嵌套代码块。空格用于将嵌套代码与其所在的块分开。





```
if (true)
{
    //code here
    if (true)
    {
        //another block of code.
    }
}
```

第二个 `if` 语句后面的代码块被认为嵌套在第一个代码块内。这是因为第一个左花括号 `{` 和相关的右花括号 `}` 的位置。你通过将不同的花括号相互嵌套来形成层次结构。

```
if (true)
{//code here
if (true)
{//another block of code.
}
}
```

缩进不当的花括号会导致代码令人困惑；上述代码仍然有效，但与之前的版本相比可读性较低。大多数代码编辑工具会自动为你添加适当数量的缩进。在编写自己的代码时，你需要习惯这一点。我们稍后会详细说明这一切的含义。从这次讨论中你只需了解，一对花括号之间出现的一堆语句被视为一个代码块。

### 3.8.1 我们学到了什么

编程很大程度上涉及正确使用样式以及大量空白来实现该样式。到目前为止，我们只是在介绍词汇；然而，如果没有这些词汇，我们就无法进行关于编程的适当交流。这包括与其他程序员朋友交谈，如果你不能说他们的语言，他们会很难理解你。

## 3.9 类：初探

要跟随学习，请打开第3章 Unity 项目中找到的 Classes.cs 文件。任何 C# 程序中最重要的部分是类。这里的类不是指学生上课的那种类；相反，它们是分类意义上的类。C# 中的类有几种不同的形式。有些称为分部类，有些类甚至可以出现在另一个类之内；这些类称为嵌套类。

类是数据和指令的集合。指令可以称为函数、方法，有时也称为过程。存储在类中的数据称为字段或属性。类中的所有内容统称为类的成员。不论命名如何，重要的是类的作用及其使用方式。

```
/* Class Stuff has Things, */
/* and can Do A Thing. */
class Stuff
{
    int Things;    /* <- Data member     */
    void DoAThing() /* <- Function member */
    {
        //Do the thing!
    }
}
```

类灵活且易于更改，但这种灵活性并非没有复杂性。如前所述，类声明可以包含比以下示例多得多的内容。然而，大部分复杂性将在本书后面需要时再介绍。

当你处理游戏或任何编程任务时，首先收集数据；然后确定数据的用途；最后，对数据采取行动。在大多数编程范式中，最好在新类的开头使用变量。例如，在这个伪代码中，我们可能想在出门前知道今天是星期几：

```
bool PartyTonight = false;/* <- Collect your */
void DoParty()/* \________ data.     */
{
    /*|           */
    DateTime today = DateTime.Now;
    /*   test your data   */
    /*|           */
    if (today.DayOfWeek == DayOfWeek.Friday)
    {
        /* act on your data   */
        PartyTonight = true;
    }
}
```

我们先获取一天，然后根据这一天决定今晚做什么。我们应该根据今天是星期几来决定是否参加派对，除非我们想迟到上班。几乎每个操作都遵循这个模式：获取数据、检查数据、设置数据。我们将在稍后详细介绍这个话题，在学习如何在类中正确使用变量之后。

### 3.9.1 对象

面向对象编程（OOP）被发明出来是为了将数据和逻辑关联到精心打包的代码束中。当你在 C# 中编写类时，你正在为新对象创建蓝图和指令。然后可以根据你的蓝图构建任意数量的对象。程序员在谈论从类蓝图创建对象时使用 *实例化* 这个术语。

每个实例化的对象是其构建所来的类的一个 *实例*。类本身并不是它创建的对象之一。新创建的对象包含写入类中的所有函数和数据。

```
class Zombie
{
}

void MakeZombie()/* */
{
    /* */
    Zombie zombie = new Zombie();
}
```

为了说明这一点，类本身不是对象，只是制作对象的计划。我们从一个 C# 类开始，该类包含构建其自身实例的指令。当你将脚本附加到场景中的对象时，Unity 3D 会向你隐藏部分实例化过程。场景中附加到 GameObject 的脚本告诉 Unity 在游戏开始时实例化该类。

![](img/c2d973d966e3bd0374c67db0671bafd0_101_0.png)

一个类可能只不过是某些数据的容器。例如，我们的僵尸射击游戏可能有一个假设的拾取弹药类。在拾取弹药中，我们可以存储一种弹药类型，以及其中存储的弹药数量。当玩家发现一堆弹药时，可以为任意数量的拾取物随机化种类和数量。

```
class Ammunition
{
    AmmoType ammoType;
    int ammoCount = 10;
}
```

另一方面，类还可以包含复杂老板的行为，该老板计划将彗星撞向地球，或任何其他世界统治的指令。这些内容超出了本书的范围。

![](img/c2d973d966e3bd0374c67db0671bafd0_102_0.png)

同样重要的是，一个类可以创建多个对象实例。这个过程称为实例化。每个实例都是从同一蓝图创建的，因此与同一类的所有其他实例的行为相同。每个实例可以具有唯一值。在 Unity 3D 中，对象的每个实例可以在 3D 空间中具有唯一位置。

OOP 对视频游戏特别有用。单个类可以处理游戏的不同方面。僵尸类可以被实例化多次来创建一群没有意识的僵尸。同样，可以编写一个单独的类来管理当按下按键或按钮时如何移动玩家角色。另一个单独的类可以管理你的背包以及如何处理物品。

![](img/c2d973d966e3bd0374c67db0671bafd0_102_1.png)

怪物、子弹、摄像机和灯光都有用于创建它们的类。Unity 3D 中任何关卡里你看到的几乎每个对象都可以从类实例化。对象的实例通过消息和事件与另一个对象通信。

在现实世界中，人们处理家居用品时很少关心它们如何工作。了解烤面包机如何工作对烤面包机的性能影响不大。我们把面包放入烤面包机，按下按钮，然后等待美味的吐司。

然而，烤面包机不仅仅是一个按钮和一个放面包的容器。它是一组隐藏在光亮外壳下的电线、加热元件、变压器和其他电气元件。我们与烤面包机的抽象进行交互，从不亲自处理内部。抽象只呈现完成特定任务所需的部分并隐藏其余部分。要制作吐司，我们需要一个放面包的地方和一个启动机器的按钮。烤面包机完成它的工作，吐司就出来了，或者至少应该是这样。

不建议干涉烤面包机类的内部；这就是为什么有标签告诉我们不要把叉子放进烤面包机。为了保护人类类不去摆弄烤面包机类的内部，烤面包机受到封装的保护。

封装是用于定义类如何向外部世界隐藏数据和函数的术语。要与烤面包机交互，我们必须使用烤面包机的接口，但厨房中还有其他带有按钮的对象，而人类类非常擅长按按钮。

![](img/c2d973d966e3bd0374c67db0671bafd0_103_0.png)

当你把面包放入搅拌机并按下按钮时，你会得到与烤面包机非常不同的结果，但它们都是厨房电器并使用同一个电源插座。它们都由金属制成并使用相同的电力，但它们的功能不同。

![](img/c2d973d966e3bd0374c67db0671bafd0_103_1.png)

在可能的情况下，程序员会尽可能重用代码。搅拌机和烤面包机可以共享类似的组件，只有在使用时对一片面包进行的操作不同。改变操作内容的能力被称为多态性。

![](img/c2d973d966e3bd0374c67db0671bafd0_103_2.png)





通用厨房电器是一个放置食物并按下按钮来处理食物的地方。每个版本的厨房电器对食物做不同的事情。明智的程序员会确保所有电器都继承自通用厨房电器。

继承允许多个类共享通用属性和行为。如果你想要一个带有多个插槽和用于调整烤面包深度旋钮的烤面包机，你首先会想要继承原始烤面包机的功能。这意味着烤面包机和搅拌机的基础都是厨房电器。双插槽烤面包机继承自烤面包机，而烤面包机继承自厨房电器。这反过来意味着，如果对厨房电器进行任何更改，该更改或添加都会被所有继承自厨房电器的子类继承。

这意味着将继承原始烤面包机的电子系统、外壳和原始按钮。所有这些组件也可能由其他类构成。这意味着只需更改一个电子部件，就可以将烤面包机调整为在欧洲等地销售。

将许多不同的类聚合到一个类中允许另一层灵活性。通过将许多独立的组件或类聚合到一个有用的烤面包机或搅拌机中，你可以更轻松地替换单个部件以实现新行为。烤面包机是许多较小部件的聚合总和。

你可能会发现自己在为僵尸或烤面包机编写代码，并看到这些东西与游戏中其他对象之间的一些相似之处。当你的玩家攻击僵尸或烤面包机时，它们都可能会破碎。僵尸和烤面包机都可以共享与被攻击相关的功能。

就你的代码而言，一个对象追赶你试图吃掉你的大脑，而另一个对象将面包变成美味的烤面包。当你开始编写自己的代码时，请记住这一点。即使有些事物看起来无关，也许人类和僵尸都可以享受烤面包。

## 3.9.2 我们学到了什么

我会让你稍微消化一下。初次接触编程通常是一种非常令人生畏的经历。不得不学习任何新语言都是一项艰巨的任务。因为大部分编程都是用英语教授的，所以我们略占优势。至少提到的80个关键字不是用外语编写的。

本章的主要收获是，OOP是构建对象、实例化它们，然后使用它们的过程。使用对象涉及读取数据、对数据应用逻辑，然后根据逻辑执行任务。

随着我们继续前进，如果有你可能忘记的概念，请随时在章节之间跳转来刷新你的记忆。按照自己的节奏前进很重要；在弄清某个主题之前跳得太远会导致困惑，然后是沮丧，最终导致彻底放弃。

我们在这里是为了学习并在学习过程中享受乐趣。一旦你掌握了整个C#的概念，为现代游戏平台构建游戏就很容易了，所以坚持下去，你会有所收获。你不仅能够从零开始编写自己的游戏，还能够使用其他使用C#的开发工具编写大量其他应用程序。

我们还遇到了大量与类相关的词汇。如果你不完全清楚这些词的意思，我们将介绍专门针对这些更复杂概念的章节。当你准备好了，是时候继续学习并准备制作一些游戏了。

## 3.10 变量

要跟进，请打开Chapter3 Unity项目中的Variables.cs脚本。编程只有在能够读取、操作和创建数据后才能完成任务。变量是构成游戏世界的小数据或信息片段。你在游戏场景中看到的一切，甚至像重力这样被默认假设的事物，都可以解释为可以存储到变量中的数据。逻辑行为可以通过比较变量中存储的值来控制。

变量的概念是你在日常生活中可能会视为理所当然的事情。当你在手机中保存一个联系人时，你已经为一个名称分配了值；你将“妈妈”及其电话号码添加到了通讯录中。

变量可以是不断变化的东西，也可以是你设置一次且不应更改的东西。例如，如果一个对象正在下落或受到世界中其他力量的推动，其位置应该在更新。这个对象的位置是一个变量，Unity的程序员将其命名为transform.position。Position值有三个部分，即x、y和z组件。

![](img/c2d973d966e3bd0374c67db0671bafd0_105_0.png)

常用数学运算中使用的各种数字都有了易于记忆的标识符。像PI这样不需要更改的值存在于Unity 3D的API中。它可以作为UnityEngine.Mathf.PI找到。

### 3.10.1 标识符

标识符（被视为符号或标记）是你发明并赋予意义的单词。标识符可以简单如字母i，也可以复杂如@OHAiCanHasIdentifier01。我们稍后会介绍如何正确创建名称，但标识符是用于命名你创建的任何函数、变量或数据类型的术语。从上面的通讯录示例中，条目“Mom”是标识符，其值是你分配的电话号码。

在Unity场景中的GameObject或Camera上，可以在Inspector面板中看到一组变量。Camera有一个Transform组件，Transform具有Position、Rotation和Scale。每个内部都有X、Y和Z变量。Camera组件有一个更长的变量列表，从Clear Flags开始，到Target Display结束。每个标识符都命名了一种你可以在场景中修改和保存的不同类型的数据。

![](img/c2d973d966e3bd0374c67db0671bafd0_105_1.png)

### 3.10.2 数据

从一般意义上说，数据有点像名词。像名词一样，数据可以是人、地点或事物。程序员将这些名词称为对象，这些对象作为变量存储在内存中。变量一词暗示着可能会变化的东西，但并非总是如此。最好将变量视为计算机内存中用于存放信息的空间。

当你玩像疯狂填词这样的文字游戏时，你可能会要求别人提供某人的姓名、一个对象、一个副词和一个地点。你的结果可能会变成“Garth吃了一件夹克，并认真地在洗衣店玩耍。”在这种情况下，姓名、对象、副词和地点是变量类型。数据是你用来为变量赋值的单词。

程序员使用单词type来表示将存储什么类型的数据。计算机不精通英语，通常不知道英语中名词和形容词的区别，但它们知道字母和各种数字之间的区别。Unity 3D知道许多预定义的类型。如果再加上创建新数据类型的能力，我们可以存储的数据类型几乎是无限的。

C#内置类型有时被称为POD，即简单旧数据。POD一词源自原始C++标准，其起源可追溯到1979年。POD类型从其原始实现以来并未根本改变。

程序员定义单词type来描述要存储的数据种类。变量是使用声明创建的。声明被定义为正式的陈述或公告。

程序员编写的每组单词称为语句。在英语中我们会使用单词sentence，但程序员喜欢使用自己的词汇。变量的声明语句同时定义了变量的类型和标识符。

![](img/c2d973d966e3bd0374c67db0671bafd0_106_0.png)

Unity Inspector面板让我们看到变量的实际作用。在选择Variables_Scene中的Variables GameObject后，Inspector面板会揭示三个已声明的变量，如下示例代码所示。

```
public float MultiplyBy;/* */
public float InputValue;/* */ values are
public float Result;/* */ assigned
void Update()/* */
/* *
/* *
Result = InputValue * MultiplyBy;/*
/* */ result is
/* */ operation
/* */ updated is performed
}
```





三个标识符 InputValue、MultiplyBy 和 Result 被声明并对编辑器可见。在 Update() 函数中，我们通过将 InputValue 乘以 MultiplyBy 来为 Result 赋值。如果你更改 InputValue 或 MultiplyBy 中的任意一个，你会看到 Result 自动更新标识符右侧显示的值。

![](img/c2d973d966e3bd0374c67db0671bafd0_107_0.png)

你可能已经注意到 float 前面的关键字 public；我们将在讨论访问修饰符的第 4 章中稍后解释。在这种情况下，这会告诉 Unity 3D 在附带脚本的检查器面板中显示该变量。通过将 Result 计算放在 Update() 函数中，我们确保计算每帧都会更新。

## 3.10.3 变量操作

声明变量会在计算机内存中为值创建空间。这种表现形式可以在 Unity 3D 的检查器面板中，声明的标识符右侧的方框中看到。在之前的示例中，我们为三个值创建了空间。Unity 3D 取了前两个值并修改了存储为 Result 的值。

既然我们知道变量声明所需的部分，我们可以用它们做什么呢？一旦变量被声明并赋值，它随时可以被重新赋值。

```
int i = 0;
System.Console.Write(i);
// i has been assigned 0

i = 1;
System.Console.Write(i);
// i reassigned to 1
```

在第二行，变量 i 不再是 0；现在它是 1 了。如果我们检查 i 中存储的值，会发现是 1。只要 i 不再被赋值，i 就会保留其值。

```
int i = 1;
```

```
CS0128 (local variable) int i
A local variable or function named 'i' is already defined in this scope
The variable 'i' is assigned but its value is never used
Show potential fixes (Alt+Enter or Ctrl+.)
```

在同一代码块中再次声明 i 会产生错误，因为我们试图为 i 创建两次声明。i 的声明已经存在，标识符不能声明多次。

## 3.10.3.1 声明位置示例

有效的变量声明只能出现在代码的少数几个位置。变量声明的有效位置的一些条件与称为作用域的概念相关，这将在第 4 章中详细介绍。为了逐步深入变量声明，我们将关注点限制在向单个类声明变量。someInt 的声明应出现在类的开闭花括号之间。

```
int outerInt;
```

```
CS0516 (field) int <invalid-global-code>.outerInt
A namespace cannot directly contain members such as fields or methods
Show potential fixes (Alt+Enter or Ctrl+.)
```

```
class SomeClass
{
    int innerInt;
}
```

上面的代码显示了第一个 outerInt 声明发生在 class SomeClass 定义之上的问题。在 SomeClass 内部声明 int innerInt 是允许的，就像我们之前看到的那样。

新老程序员常犯的一个错误是忘记在语句末尾添加分号。Visual Studio 会通过类似上面的弹出窗口提供很大帮助。红色波浪线会标出问题并突出显示错误，这些错误会阻止 Unity 运行你的代码。

我们现在已经完成了两项重要任务。我们创建了一个变量标识符，使变量能够访问其内容。C# 在底层为该变量在计算机内存中分配了一些空间来存储整数。int 变量现在定义为 SomeNumber；这是一个我们可以用几乎任何 int 值填充的对象。

在 C# 中，变量首次声明或初始化时，通常会立即被赋予一个值。这并不适用于所有类型的变量，但数值在创建时会被赋为 0。对于更复杂的数据类型，它们在初始化时的默认值是 null。当我们开始检查变量值时，这种初始化行为将变得有用。

## 3.10.4 动态初始化

当我们同时定义和赋值一个变量时，我们使用术语动态初始化。某些数据类型在未赋值的情况下初始化时会自动赋予自身一个默认值。例如，布尔值在创建时会自动假定为 false。

```
bool SomeBool;
bool AnotherBool = false;
```

在这种情况下，如果在赋值前使用 SomeBool，结果会表现得好像它被初始化为 false。在上面的示例中，SomeBool 和 AnotherBool 具有相同的值。同样，大多数数字都初始化为 0（零）。

```
int SomeInt;
int AnotherInt = 0;
```

在这种情况下，SomeInt 和 AnotherInt 具有相同的值。但是，当我们在初始化时动态为变量赋值时，情况就会改变。

```
int OtherInt = 7;
int LastInt = 11;
```

当我们在初始化 int 时为其赋值，我们会跳过默认初始化，值会在创建时采用其赋值。

## 3.10.5 我们学到了什么

变量存储在计算机内存中。通过按类型定义变量，你指示计算机在计算机的 RAM（随机存取存储器）中划出一块内存来存储数据。要访问数据，你需要为它命名，即标识符。

一旦标识符被定义，你就可以通过其标识符分配或读取内存中存储的数据。在许多情况下，标识符需要是唯一的。根据创建时间，标识符可能与之前创建的标识符具有相同的名称。

当这种情况发生时，你会收到一个错误，告知该标识符的变量已经被定义。更改其中一个名称即可解决问题。创建标识符时，我们需要考虑它们的用途以及如何命名。

某些代码规范对标识符的命名有规定。例如，bool 可能总是以 is 开头以指示其用途。因此，一个僵尸可能有 isWalking 或 isRunning，指示它正在做什么。其他规范可能对 bool 使用前缀 b，因此可以使用 bWalking 或 bRunning 来指示相同的事情。你如何决定命名变量由你决定，但了解我们即将涉及的变量命名内容是件好事，我们将在下一部分介绍。

## 3.11 变量名

在 Variables_Scene 中继续，打开 Chapter3 Unity 3D 项目 Assets 目录中的 VariableNames.cs 脚本。需要知道的是，变量标识符和类标识符几乎可以是任何内容。编程时命名任何事物都有规则。以下是一些有助于命名的指南。长名称更容易出错，因此请保持标识符简短。变量命名规范应考虑以下几点：

- 简短且易于记忆
- 简洁明了
- 有意义但不过长
- 唯一
- 避免特殊字符
- 描述其用途

变量名应指示其用途，或者至少指示你打算用它做什么。这应该是显而易见的，但变量名不应该具有误导性。或者换句话说，如果你使用一个名为 radius 的变量，就不应该将其用作角色的速度。如果你能读出变量名，那也很有帮助；否则，当你试图向另一位程序员解释代码时，可能会遇到问题。

```
public int SomeLongComplexHardToRememberVariableName;
```

如果你使用一个长、复杂、难以记住的变量名，Unity 3D 将无法在检查器面板中显示完整的名称。

![](img/c2d973d966e3bd0374c67db0671bafd0_110_0.png)

保持名称尽可能短但仍然清晰是有好处的。你的电脑屏幕，以及大多数电脑，单行只能容纳有限数量的字符。你可以将字体调小，但当字母太小时，就会遇到可读性问题。

考虑以下函数，它需要多个变量才能工作。

```
SomeCleverFunction(TopLeftCorner - SomeThickness + OffsetFromSomePosition,
BottomRightCorner - SomeThickness + OffsetFromSomePosition);
```

上面的代码使用了许多长变量名。由于每个变量的长度，语句占据多行，使得单个语句更难阅读。我们可以缩短变量名，但很容易缩短得太过。

```
CleverFunc(TL-Thk+Ofst, LR-Thk+Ofst);
```

变量名应具有描述性，这样你知道要用它们做什么；太短了它们可能会失去含义。

```
int a;
```

虽然简短且易于记忆，但其他人阅读你的代码时很难知道你使用变量 a 是为了什么。在与其他程序员协作时，这尤其困难。变量命名并非完全没有规则。

```
int 8;
```

变量名不能是一个数字。这很糟糕；数字在编程中有特殊地位，因为它们有许多其他用途。MonoDevelop 会尝试帮助你发现问题。它发现的任何问题下方都会出现红色波浪线。说到带数字的变量名，你可以将数字用作变量名的一部分。

```
int varNumber2;
```

上面的名称完全有效，而且可能很有用，但反过来，请考虑以下内容。

```
int 13thInt;
```


变量名不能以任何数字开头。坦白说，我不确定为什么这种情况会导致编译器出错，但它似乎与单独使用数字作为变量名的原因有关。

```
int $;
```

```
int $;
int this-that;
int (^^);
```

大多数特殊字符也有含义，并为其他用途保留。例如，在 C# 中，减号或破折号字符 (-) 用于减法；在这种情况下，C# 可能会认为你正在尝试用 this 减去 that。请记住，关键字也是无效的变量名，因为它们在 C# 中已经有特殊含义。在 MonoDevelop 中，你可能会注意到单词 this 被高亮显示，表明它是一个关键字。变量中间的空格也是无效的。

```
int spaces are bad;
```

很可能，添加非字母字符会导致编译器出错。只有下划线和字母可用于标识符名称。虽然使用表情符号作为变量名可能很有趣，但在与其余代码一起使用时，它会相当难以阅读。

```
int ADifferenceInCase;
int adifferenceincase;
```

这里的两个变量不同。像 C# 这样的区分大小写的语言确实会注意字符的大小写；这一点适用于一切，即使是按名称调用事物时也是如此。考虑到这一点，A 与 a 不同。

> 注意：受过训练的程序员通常会学习命名约定的变体，这能产生更易读的代码。其中大部分取决于作用域，我们将在第 4.4.4 节中讨论。还有约定总是在变量名前加上指示该变量存储什么类型数据的前缀。

作为程序员，你需要考虑变量应该命名为什么。它必须对你以及与你共享工作的任何其他人都清晰明了。你还会多次输入变量名，因此它们应该简短且易于记忆和输入。

我们在此讨论的最后一个字符是有点奇怪的 @ 或 at 符号。@ 只能在它是变量名的第一个字符时使用。

```
int @home;
int noone@home;
int nobodyhome@;
```

在这里声明的第二个变量会报错。这些不太规则的字符中的一些在代码中容易发现。当你有一长串变量时，有时最好让它们在视觉上突出显示。一些受过古典训练的程序员喜欢使用下划线来表示类作用域变量。仅存在于函数内的变量中省略了下划线。当你使用 int（作为关键字保留）时，你会发现关于 @ 的旧规则的原因。你可以使用 int @int，之后你可以给 @int 赋任何整数值。然而，许多程序员倾向于根据他们的编程背景使用 MyInt、mint 或 _int 而不是 @int。

优秀的程序员会花大量时间为他们的变量和函数想出有用的名称。想出简短的描述性名称需要一些时间来适应，但这里有一些有用的提示。变量通常使用名词或形容词命名，因为它们描述与其用途相关的属性。

一个人类角色通常可以有一个健康属性。将此命名为 HealthPoints 或 NumberOfHealthPoints 有时被认为过于冗长，甚至多余。然而，如果你和你的朋友习惯于纸质角色扮演游戏，那么也许 HitPoints 会更受欢迎。

归根结底，一旦你在代码的其余部分开始使用变量名，就更难更改它，因为它需要在使用的每个地方都更改。进行这样的全局更改称为重构。Visual Studio 可以通过重构你的代码来帮助更改整个项目中类、变量或函数的名称。

注意：你可能还会注意到大写和小写字母使用的模式。这被称为 BumpyCase 或 CamelCase。有时，首字母是小写，在这种情况下，它看起来像 headlessCamelCase 而不是 NormalCamelCase。

程序员之间关于哪种正确会产生许多长期争论，但归根结底，两种都可以。因为 C# 区分大小写，你和任何帮助你的人都应该同意是否使用大写字母开头。

这些差异通常源于一个人学习编写软件的地方或是谁教了那个人。大小写混合使用是编程风格的一部分。风格还包括空格的使用方式。

在 Unity 3D 中命名变量时，使用 CamelCase 或 BumpyCase 会在检查器面板中自动分隔由大写字母指示的不同单词。这并不实际影响声明的编写方式。这只会更改变量名在 Unity 3D 编辑器中的显示方式。

## 3.11.1 Unity 3D 中的有用变量

打开 Chapter3/Assets 中的 UsefulVariables_Scene。打开场景中同名游戏对象上附加的 UsefulVariables.cs 脚本。
Unity 3D 是演示变量外观和行为的好方法。当将不同类型的变量添加到脚本时，检查器会以多种不同的方式表示数据类型。

```
public bool MyBool;
public int MyInt;
public int MyOtherInt = 700;
public float MyFloat;
public string MyString;
public Vector3 MyVector3;
```

在类型和标识符前添加关键字 public 会通知 Unity 3D 编辑器将变量暴露给检查器面板。不同的类型会更改变量在检查器中的表示方式。你可能还会注意到，MyBool 在复选框旁边添加了一个空格以显示“My Bool”。Unity 3D 将颠簸文本格式化为不同的单词以提高可读性，但它不会实际更改代码中的文本。

![](img/c2d973d966e3bd0374c67db0671bafd0_113_0.png)

通过在检查器面板中设置值，我们告诉脚本在运行时从什么值开始。我们声明的 `Int` 和 `Float` 在出现在检查器时默认初始化为 0。

![](img/c2d973d966e3bd0374c67db0671bafd0_113_1.png)

在检查器面板中向左或向右拖动 `My Float` 项会调整场景中对象上存储的值。如果声明时未提供任何值，许多变量类型都会初始化为默认值。

![](img/c2d973d966e3bd0374c67db0671bafd0_113_2.png)

初始化是变量和其他数据块首次在类对象中创建和存储的过程。初始化可以是自动声明的，例如 `MyInt` 或 `MyFloat`，也可以是在变量初始化时声明的。或者它们可以动态分配，例如 `MyOtherInt`，我们为其分配了 700。当在检查器面板中编辑时，默认值会被覆盖。

如果你更改了默认值并保存场景，更改将保存到使用脚本的场景中。要恢复默认值，请右键单击脚本的组件标题栏并选择 Reset，以将值恢复为脚本中声明的值。

整数或 int 是整数。带有小数的数字不是整数值。这样的数字，带有分数值，有几个不同的名称，例如 float 或 double。我们将在第 4 章中更深入地探讨数字类型的含义。你会注意到你无法将 MyInt 更改为 0.1 或任何带有小数点的数字。为每个参数提供的字段仅限于允许输入的值类型。我们将在下一章中研究为什么会这样。

## 3.11.2 变量赋值

我们了解了关于变量赋值的一些基本准则，但当我们更改赋值时会发生什么？变量的赋值是一行一行进行的。计算机从代码顶部开始，一行一行地向下执行。这意味着，变量的值仅在赋值发生后才会显示其变化。

例如，在以下代码示例中，我们将从一个变量开始，多次更改其赋值并打印结果。

```
/* int declares a new thing     */
/* assignment operator = assigns */
/*     the new int thing a value */
/*                             */
/*             =               */
/*            /   \            */
/*           /     \           */
int MyVariable = 7;
/*             \             */
/*              \            */
/*               \           */
Debug.Log(MyVariable);
/* Debug.Log prints to the console */
/* what is in it's argument list () */
// 7
/*      ___________           */
/*     /           \          */
/*    v             ^ MyVariable gets a new value */
MyVariable = 13;
Debug.Log(MyVariable);
// 13
/* the new value is printed     */

MyVariable = 3;
Debug.Log(MyVariable);
// 3
MyVariable = 73;
Debug.Log(MyVariable);
// 73
```

将代码包含在名为 Variables 的新 C# 脚本中，并分配给同名场景中的 GameObject，我们将在控制台面板中得到以下输出。




![](img/c2d973d966e3bd0374c67db0671bafd0_115_0.png)

使用同名变量 MyVariable，并在为其赋予不同值后，我们会在 Console 面板中看到不同的打印数字。这是因为标识符 MyVariable 无非就是其值；它只是一个数字。换句话说，我们可以使用以下代码片段，从两个打印输出中获得相同的结果。

```
int MyVariable = 7;
/* terms are       then the */
/* evaluated     ◎ ( 7 + 7 ) result is*/
/* first         ◎=( 14 )   printed    */
Debug.Log(MyVariable + MyVariable);
// 14         ◎ 14 appears in the console
/* this is functionally the same as */
Debug.Log(7 + 7);/* this         */
// 14
```

如果我们想混合使用变量，也可以做到。因为 MyVariable 是一个整数值，我们可以像对待任何其他整数（或整数）一样对待它。这可以通过另一个 int 变量来最好地演示。

```
int MyVariable = 7;
int MyOtherVariable = 3;
/* terms are   ( 7 * 3)         */
Debug.Log(MyVariable * MyOtherVariable);
// 21
/* the same as   ( 7 * 3)        */
Debug.Log(MyVariable * 3);
// 21
```

这里，两个 Debug.Log 函数都会在 Console 面板中打印出预期的 21。为了清楚起见，MyVariable * MyOtherVariable 和 MyVariable * 3 是等价的。接下来，让我们考虑当我们将一个变量赋值给另一个变量时会发生什么：

```
int MyVariable = 7;
int MyOtherVariable = 3;
Debug.Log(MyVariable * MyOtherVariable);
// 21
/* <--=(3) MyVariable */
/* ↓ ↑ gets a new value */
MyVariable = MyOtherVariable;
/* terms are ( 3 * 3 ) */
Debug.Log(MyVariable * MyOtherVariable);
// 9
```

现在 MyVariable 被赋予了 MyOtherVariable 的值。因此，让我们理清这个逻辑。MyOtherVariable 被赋值为 3，所以如果我们将 MyVariable 赋值为 3，第二个打印函数将返回 MyVariable * MyOtherVariable。这意味着它实际上只是 3 * 3，因此 9 将被打印到 Console 面板中。

## 3.11.1.3 合并使用：使用变量

我们已经为变量命名并赋予了值。是时候开始考虑如何将这些新概念应用到 Unity 3D 中的有用事物上了。在 Chapter3 Unity 项目中打开 UsingTheVariables_Scene。

我们将从一个带有实用 TransformPrimitive 的基本场景开始；我们会经常看到这个小工具。接下来，在 Visual Studio 中打开附加到 TransformPrimitive 的 UsingTheVariables 脚本。首先，我们将在类级别添加一个 public 变量。我们将在第 4.4.3 节中解释这一切的含义，但目前我们所做的是使该变量可供其余函数以及编辑器使用。

```
public float RotationSpeed;
public float Rotation;
```

你的代码应该如上所示。现在，回到 Unity 3D，你应该在 Inspector 面板中看到 RotationSpeed 和 Rotation。

![](img/c2d973d966e3bd0374c67db0671bafd0_116_0.png)

这个小东西里有一个 0；这就是我们想要的。我们将在类中找到的 Update() 函数中使用这个变量。让我们将以下代码添加到 Update() 函数并看看它是如何工作的。

```
Rotation += RotationSpeed * Time.deltaTime;
```

Time.deltaTime 对象是一个有用的值。该值的计算来自两次更新之间经过的时间量。Update() 方法每帧运行一次。慢速计算机难以像快速计算机那样频繁地更新。

在慢速机器上，两次更新之间经过的时间更多。如果你希望值在慢速和快速机器上以相同的速度更新，Time.deltaTime 是调节值在更新时变化量的一个好方法。例如，如果你有一台每秒运行 100 帧的机器，那么两次 Update() 调用之间会经过 1/100 秒。在每秒运行 10 帧的机器上，两帧之间会经过 1/10 秒。你不能依赖 Update() 在两种情况下以相同的速度递增一个值。

当按下 Play-in-Editor 按钮时，我们会看到 Rotation 值基于 Rotation Speed 值递增。

![](img/c2d973d966e3bd0374c67db0671bafd0_117_0.png)

有了这个，我们可以使用以下代码将 Rotation 值应用到对象的旋转中：

```
transform.localEulerAngles = new Vector3(0, Rotation, 0);
```

RotationSpeed 中的小值会使对象非常缓慢地旋转。在 Inspector 中，你可以观察 Transform 组件中 Rotation 的 Y 值与 Rotation 中显示的相同值一起更新。另外，尝试赋予负值以使 transform primitive 向另一个方向旋转。

![](img/c2d973d966e3bd0374c67db0671bafd0_117_1.png)

玩一会儿这个；只需确保 RotationSpeed 是一个非 0 的值。

为了使这更有趣，我们将在 Rotation Speed 和 Rotation 变量之后添加 public float ForwardSpeed；。

```
public float RotationSpeed;
public float Rotation;
public float ForwardSpeed;
```

有了这个，我们可以修改 Transform primitive 对象的位置。

```
transform.position += transform.forward * (ForwardSpeed * Time.deltaTime);
```

上述行应在 transform.localEulerAngles 更新后出现。通过三行代码和两个输入（ForwardSpeed 和 RotationSpeed 变量），我们创建了一个小型可操控对象。

我们还没有完全创建一个驾驶模拟器，但我们只写了三行代码来移动一个看起来滑稽的彩色箭头网格。总的来说，这里实际上有很多有趣的东西可以玩。

## 3.11.4 我们学到了什么

我们一开始迈出的步伐非常小。有很多新概念需要你吸收，还有许多问题需要提出。如果有什么不清楚的地方，请花点时间回去复习。

到目前为止，我们主要涵盖了与编写 C# 相关的术语。学习编程在某种程度上是学习新词汇，我们已经涵盖了关键字、一些运算符和变量。我们刚刚将变量写入 C# 类对象，并将其添加到 Unity 3D 场景中的一个对象。

C# 是一种 OOP 范式。每个类都是一个对象。一旦我们学会如何编写自己的对象，我们将学会如何读取其他对象，并可能开始理解 Unity 3D 库中所呈现的复杂性。

## 3.12 类型：初探

在本章中，我们将查看 Chapter3 Project Assets 目录中找到的 Types 脚本。当我们给变量赋值如 int i = 1；时，我们做了一个有趣的假设。我们假设使用 1 会自动推断出与变量类型匹配的值类型。计算机使用各种不同的数据类型来存储数字。

我们一直在看到关键字 int 被随意提及，仿佛你知道 int 是什么。在日常生活中，我们几乎不会认为数字 1 和 1.0 甚至单词 one 之间有任何区别。作为人类，我们可以轻松地将数字概念化为计量单位并在它们之间进行转换。单词 one 与数字 1 之间的转换对计算机来说并不容易。

关键字 int 是 integer 的缩写。整数是整数值。整数是 C# 内置类型，如前所述，它被视为普通旧数据。基本上，这意味着整数是 C# 的基本组成部分。其他内置类型包括 float、double、string、bool 和 object。较少使用的内置类型是 char、short 和 byte。总共有 15 种不同的内置类型。所有这些，除了 object 和 string，都是值类型。

你能构建的每种数据类型都必须基于内置类型。创建 float、double 和 bool 的系统根植于计算的起源。还记得带孔的穿孔带和纸片吗？它们是 1 和 0 的记录，被输入计算机，以机械开关的形式存储，要么开启，要么关闭。这些模式代表数字或指令和逻辑。

今天，我们仍然使用相同的 1 和 0 系统，即二进制，只是我们不再需要在纸上打孔来告诉计算机该做什么。创建和存储指令的方法已经复杂得多，但 1 和 0 的原理仍然相同。这些被称为位；这个名称的一个可能来源是打孔纸卡时留下的小纸屑。

### 3.12.1 值类型和引用类型

int、float、double 和 bool 是常用的值类型。这种用法模式的基础与存储和组织计算机内存的系统有关。当你谈论计算机存储时，你会使用兆字节或千兆字节这个词。值类型存储有一个非常具体的目的：跟踪数值。

> 注意：mega 这个词指的是计算机中一个组件可以存储多少百万字节。Giga 表示正在存储多少十亿字节。你有没有想过字节实际上是什么？

字节被称为 8 位无符号整数，或者是使用 8 位来形成一个数字的系统。这意味着它是一个整数，例如 0、7 或 32,767。unsigned 这个词表示该数字不能是负数，例如 -512。

在计算机术语中，1 或 0 称为一位。我们不会详细介绍计算机如何使用位来计数，这本身是一件相当有趣的事情，值得你自己去学习。然而，重要的是要知道字节



范围有限，从 0 到 255。我只想留给你一个想法：如果你使用二进制而不是十进制，你可以用 10 根手指头数到 1023。你的手指可以用来表示一个 10 位无符号整数。计算机的计算能力曾远不如今天。20 世纪 80 年代制造的 8 位游戏机颜色数量有限，确切地说是 256 种。这种限制基于处理器能处理的位数。处理器一次能使用的晶体管数量有限。不久之后，浮点协处理器被引入，它们拥有更大的数值范围，因为可以使用接近 32 位来进行运算。

在所有这些情况下，当你使用值类型时，该数字实际上以 1 和 0 存储在计算机的 RAM 中。这应该被视为非凡。在过去，你需要费尽周折才能存储一个值。现在你只需输入 float f = 3.1415926535;，就可以精确到单个原子的宽度来测量银河系的周长。

所有这些类型的共同点是它们作为单个元素存储。像 double gigawatts = 12100000000.0 和 double mint = 2.0 这样的大值使用相同的内存量。

你的计算机不会给其中一个 double 分配比另一个更多的内存空间。这些类型被称为原始类型。int 和 float 之间的唯一区别是它们一次使用的位数，分别为 8 和 32；double 使用 64 位。

string 和 object 类型在存储方式上略有不同。这些类型是由任意数量较小元素组成的。字符串或对象越大，计算机为放置该对象或字符串而打开的内存块就越大。这些被称为引用类型，有时也被称为可空类型，因为 C# 不会查看内存中的单个元素来从中获取数据。

我们将在 4.4.1.2 节中解释可空类型，但简而言之，可空类型是内存中为尚未填充的数据保留的空间。原始类型或值类型通常同时保留和分配。有些系统允许更改这一点，但目前我们还为时过早。

在 Unity 3D 中，一种常用的类型是 Vector3。在数学世界中，矢量是带有长度的 x、y 和 z 方向。Unity 3D 使用矢量来跟踪 3D 空间中的位置。Vector3 类型由三个 float 变量组成。这意味着 Vector3 由不同的组件组成。由此，我们可以推断 Vector3 是一个可空类型。每个 float 都标记为 x、y 和 z。但是，与原始类型不同，Vector3 需要实例化。这意味着你不能简单地使用以下语法：

```
int i = 0;//a valid initialization of an int.
Vector3 v1 = (x = 0, y = 0, z = 0);//not valid initialization.
Vector3 v2 = new Vector3();//this is how it’s done.
```

可空类型需要初始化；也就是说，它们需要某种形式的初始值。我们将在稍后详细介绍这一点。重要的是要记住，类型在初始化时存在差异。稍后，当你开始创建和使用对象及变量时，记住如何初始化不同的变量类型将很重要。

### 3.12.2 我们学到了什么

数据可以采用多种不同的形式。每种形式称为一种类型。不同的形式取决于它们的组织方式和初始化方式。引用类型或可空类型在使用前需要某种形式的初始参数。值类型或原始类型在创建时通常具有初始值。

当声明变量时，会为其分配一种类型。类型改变了变量的行为以及它允许存储的值。随着我们向前推进，记住类型的行为很重要。C# 以及许多其他类 C 编程语言，都有针对处理不同类型数据的特定规则。

## 3.13 强类型

继续使用上一章中的同一个 Types 脚本。强类型与你敲击键盘的力度无关！C# 根据数字的书写方式看到它们之间的差异。像 1 这样的整数与 1.0 不同，尽管我们可以认为它们具有相同的值。通过添加一个字母可以产生一些这些差异。因此，1.0 和 1.0f 也是不同的数字。

C# 是一种强类型编程语言。当编程语言使用强类型时，你需要将不同的类型分开。这意味着 1 + 1.0f 可能会产生问题。因为这两个数字实际上是不同类型的数字，我们必须在操作进行之前将其中一个转换为与另一个匹配。

要从一种类型转换为另一种类型，我们必须告诉 C# 我们打算使用所谓的强制转换运算符来进行从 1 到 1.0 的转换。因此，1 + 1.0 将变成 1 + 1 或 1.0 + 1.0，具体取决于你选择的操作。除了改变内存使用方式外，类型还限制了在程序员团队合作时可能出现的任何问题。

如果一个程序员是你游戏的新手，并且假设生命值是浮点数值，他一看就会很快发现你使用的是整数值，并改变他打算使用这些数字的方式。值类型不仅存储分配给它们的值，还为阅读代码的程序员提供大量可推断的信息。

```
Vector3 vec = new Vector3(1.0, 1.0, 1.0);
```

在 Unity 中，语句 Vector3 vec = new Vector3(1.0, 1.0, 1.0) 会抛出错误。数字 1.0 称为 double，使用 64 位，而 1.0f 是 float，使用 32 位。这意味着内存中 float 1.0f 的大小是 double 1.0 的一半。Vector3 由三个 float 值组成，而不是三个 double。

```
float f = 1.0f;
double d = 1.0;
```

因此，在声明变量并为其赋值 float f = 1.0f 和 double d = 1.0; 时，与赋值由三个不同 float 值组成的 Vector3() 存在相同的类型问题。要正确地告诉 C# 你指的是 1.0 的 32 位版本，可以在数字后加上 f：1.0f 表示你想使用 1.0 的 32 位版本，而不是 64 位版本。因此，声明 Vector3 vec = new Vector3 (1.0f, 1.0f, 1.0f); 是分配正确 Vector3() 的方式。

困惑吗？我可以想象，我们稍后会澄清。坚持住。

就我们学习编程的目的而言，了解位可能意义不大。但是，如果你曾与程序员交谈，了解这些差异将非常重要。在深入之前，我们应该知道 Unity 3D 经常使用 float 和 int。不同数据类型之间也存在差异，它们不能简单地互换使用而不产生后果。

### 3.13.1 动态类型

并非所有编程语言都对类型如此严格，但在学习更宽松类型的编程语言（如 Lua (http://www.lua.org/)）之前，先习惯使用严格类型是个好主意。这些语言有时被称为“鸭子”类型语言；这指的是谚语“如果它看起来像鸭子，听起来像鸭子，那它可能就是一只鸭子。”类型转换对于学习 C 或 C++ 等更复杂的语言很重要。这些语言提供更广泛的平台和更详细的控制级别。

使用 Lua 或 UnrealScript 等动态类型语言时，你可能会遇到奇怪且难以追踪的 bug。但是，说到类型，我们可能会看到这样的情况：

```
var i = 1; // int?
if(i) // bool?
{
    Console.WriteLine("is " + i + " is true or a 12"); // int string or a bool?
    i = i * 0.1; // now is i a double?
}
```

在上面的例子中，不清楚变量 i 应该是什么，它是 bool、int 还是 double？当上面的 var 开始是整数，但我们将其用作 bool 然后乘以浮点值时，它是什么？如果我们想将其用作其他东西，我们把它变成了什么，或者如何将其转换回来？

如我们将在 7.14.4 节中看到，我们可以对变量的类型做一些例外。关键字 var 和 dynamic 确实意味着你预期会出现意外类型，但一旦出现，你最好知道该如何处理它。

### 3.13.2 我们学到了什么

我们略过了数字在计算机内存中工作的具体细节，但我们将在 6.20.2 节中深入探讨。表面上，我们应该知道并非所有数字都相同。一个字节是 8 位，一个半字节是 4 位。int 是 32 位，int64 是 64 位，但这还不是全部。float 也是 32 位，double 是 64 位，但它们不能保存与 int 或 int64 相同的值。

float 和 double 使用一些称为尾数的位来保存小数点后的数字。因此，1.01 需要一些位来表示 1，这些称为有效数字。尾数使用一些位来表示数字中的另一个 1。然后还有更多位被保留用于告诉 C# 小数点（.）在数字中的位置，这些位称为指数。因此，对于 1.02，指数告诉尾数 2 在小数点后移动一个额外的零，所以 1.02 是最终结果。

我们理所当然地接受存储一个简单数字背后所进行的工作。这一切都要归功于过去几十年中许多计算机科学家的工作。康拉德·楚泽和约翰·冯·诺依曼在 20 世纪 40 年代通过 Z1 和后来的 Z3 将浮点表示系统引入计算机。他们的系统与今天使用的系统大致相同。

## 3.14 类型转换，数字

继续使用上一章中的 Types 脚本。C# 中的数据有多种形式。不仅仅是数字类型，类或任何对象都成为一种新的数据类型。至少，数字可以被认为具有可比较的值。强制转换是一个棘手的话题，我们还会多次回到它。

以下是一个简单的练习，但这仍然很重要。当你开始处理记分或记录怪物受伤时，行为可预测很重要。如果你使用的数学涉及将带有小数值的数字（如 float 或 double）或没有小数部分的整数混合在一起，许多问题就会开始出现。

```
int hundredInt = 100;
```

int 值不允许有小数。在这种情况下，100.2 不是 int 数据类型。

```
float hundredFloat = 100.0f;
double hundredDouble = 100.0;
```

float 和 double 都允许有小数。唯一的注意事项是，float 在赋值时要求数字后加上 f 后缀。





在处理数字时，在不同类型之间进行转换很简单。当我们开始创建自己的类时，强制转换的任务会变得更详细一些，但不一定更困难；只是涉及的工作稍微多一点。我们很快就会讲到这一点。

在数字类型或内置值类型（POD）之间转换时，我们使用的是似乎随 C# 一起提供的东西。到目前为止，我们已经看到了诸如 `int` 和 `float` 之类的东西。像 1、7 和 19 这样的整数值对于计数很有用。例如，我们使用这些来计算数组中的项目数量，或者场景中有多少个僵尸。整数是整数，即使我们可能在计数完整的或不完整的僵尸。

一旦我们开始需要带有小数的数字，就需要使用浮点数值。要获取对象的速度或空间中的 x、y 和 z 坐标，我们需要使用诸如 12.612f 或 x = 13.33f 之类的值，以准确地在空间中放置对象。否则，对象在场景中移动时会像被锁定在网格上的棋子一样。

当浮点数值为 0.9f 时，在将浮点值转换为整数时，我们会丢失小数点后的一些值。

```
float a = 0.9f;
int b = (int)a;
Debug.Log(b);
```

如果我们在 Unity 3D 中通过点击编辑器播放按钮运行 Types_Scene 中的上述代码，我们将在控制台面板中看到以下输出。

![](img/c2d973d966e3bd0374c67db0671bafd0_122_0.png)

如果没有强制转换运算符 `int b = a;`，我们会收到一个错误，告诉我们需要在赋值之前对值进行强制转换。

```
Assets/Types.cs(75,17): error CS0266: Cannot implicitly convert type `float' to `int'. An explicit conversion exists (are you missing a cast?)
```

错误消息的第一部分说“Cannot implicitly convert type”，这有一个非常具体的含义，我们将在本章结束前讨论，但首先让我们介绍显式类型转换。

## 3.14.1 显式转换与隐式转换

正如我们所看到的，在声明 `float a = 0.9f;` 的 Start() 函数中，a 被转换为 0。尽管我们离 1f 只有 0.1f，离 0 只有 0.9f，但分配给 `int b` 的却是 0。要进行这些转换，我们使用显式转换方法，如 `(int) a` 所示，这明确告诉 C# 将存储在 a 中的值转换为浮点值。当我们需要使用显式转换时，我们也会被警告转换过程中可能会丢失一些数据。

强制转换是 C# 将变量的类型更改为另一种类型的过程。这可能涉及信息丢失，也可能不涉及。在某些情况下，转换不需要显式转换运算符。以下代码将 int 转换为 float。

```
int c = 3;
float d = c;
Debug.Log(d);
```

使用上述代码，控制台面板中会打印出 3。我们不需要使用显式转换运算符。这是因为当我们从 int（本例中为 3）转换时，将其转换为 float 不会丢失数据。这是通过隐式转换实现的。只有在从一种类型转换为另一种类型的过程中没有数据丢失时，才允许使用隐式转换。

没有任何整数值在转换为 float 时会导致值的丢失。从技术上讲，0 和 1 之间的浮点数比 0 和 1 之间的整数（或任何其他两个数字序列）都要多。

### 3.14.1.1 基本示例

继续使用我们在过去几章中一直在使用的 Types 脚本。

```
int mInt = 1;
double mDub = 0.9;
int c = mInt * mDub;
```

如果我们看看这里发生了什么，我们会想要花点时间思考它的含义。整数 mInt 被赋值为 1，double mDub 被赋值为 0.9。我们本应假设乘法后 0.9 会被赋值给 c，但这个赋值被类型转换错误阻止了。C# 通常会为其错误提供相当清晰的原因。在这种情况下，我们知道 int 和 double 之间缺少一个转换。我们会收到“Cannot implicitly convert type 'double' to 'int’”错误。

错误指出我们不能将 double 隐式转换为 int。为什么不行？1 看起来确实像 1.0，或者似乎是这样。但是，0.9 不能转换为整数。0 和 1 之间没有整数。尽管 0.9 非常接近 1，但它不是。

```
int c = mInt * (int)mDub;
```

我们使用类型转换来告诉 C# 显式地将 b 从 double 改为 int，方法是在 b 前面加上 (int)。如果 c 不能是 0.9，那么将分配给 c 的值是什么？(int) 运算符是一个显式转换。使用显式运算符进行转换的工作方式是使用目标类型，并用 () 运算符将其括起来。

如果我们读取 (int)mDub 的转换值为 0，这意味着从 double 到整数值的过程中丢失了数据。尽管 0.9 几乎是 1，但第一个 int 值是 0，后面的值被类型转换截断了。现在我们明白了类型转换为什么很重要。

![](img/c2d973d966e3bd0374c67db0671bafd0_123_0.png)

在简单情况下，观察由 (float) 运算符前置的 double 类型 1.0。分配给运算符的类型与目标 float f 匹配。我们将在第 6.14 节和第 6.20 节中找到其他类似的转换，但我们尽早介绍这个概念，因为这是一个非常常见的问题。语法 (int) 将此运算符后面的数字转换为 int。同样，int i = 0; double d = (double) i; 是将 int 转换为 double 的一种方法。但是，这并不总是必要的。

某些转换会作为隐式转换自动发生。在上面的示例中，我们可以使用以下代码而不会出现任何问题。

```
int anotherInt = 1;
double anotherDouble = 0.9;
int yetAnotherInt = anotherInt * (int)anotherDouble;
Debug.Log("yetAnotherInt: " + yetAnotherInt);
double yetAnotherDouble = yetAnotherInt;
// this doesn't need a cast
Debug.Log("yetAnotherDouble: " + yetAnotherDouble);
```

在这里，我们将 double d = a; 赋值，其中 a 是 int 1，我们知道它不是 double。这不会产生错误。如果我们再添加一行 float f = a;，情况也是如此，在这种情况下 f 是 float。这些被称为隐式转换。整数值没有尾数或指数。double 和 float 都有这两个可能很大且重要的值。这两个术语在第 2 章末尾进行了解释。

当将 double 压缩为 int 时，我们会丢失尾数和指数。通过使用显式转换，我们可以告诉 C# 我们不介意丢失数据。这并不意味着隐式转换也不会丢失任何数据。int 可以容纳比 float 更多的有效值。我们可以通过将以下代码行添加到 Start() 函数来观察这一点。

```
int largeInt = 2147483647;
Debug.Log("largeInt: " + largeInt);
float largeFloat = largeInt;
Debug.Log("largeFloat: " + largeFloat);
int backAgain = (int)largeFloat;
Debug.Log("backAgain: " + backAgain);
```

这段代码在稍作整理后会产生以下控制台输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_124_0.png)

当我们从分配给 int 的值 2147483647 开始时，我们处于整数值的一个极端。这是 int 能容纳的最大数字，原因在第 3.11.1 节中有讨论，但简而言之，这是因为它只使用 32 位来存储这个数字。

如果我们将其转换为 largeFloat，可以使用隐式转换，它将值从 int 转换为 float。在这种情况下，我们只看到 2.147484，后面跟着指数 E+09，这告诉我们小数点（.）实际上向右移动了九位。

当我们使用显式转换将 float 转换回 int 时，我们会得到 –2147483648，这当然不是我们开始时的值。这告诉我们，从 float 到 int 的转换中丢失了一些重要信息，但在从 int 到 float 的隐式转换中也丢失了一些数字。
即使我们从末尾删除一个数字，这种情况仍然会发生。

```
int largeIntAgain = 214748364;
Debug.Log("largeIntAgain: " + largeIntAgain);
float largeFloatAgain = largeIntAgain;
Debug.Log("largeFloatAgain: " + largeFloatAgain);
int backAgainAgain = (int)largeFloatAgain;
Debug.Log("backAgainAgain: " + backAgainAgain);
```

这会将以下数字发送到控制台：

![](img/c2d973d966e3bd0374c67db0671bafd0_125_0.png)

最后一位数字从 1 变成了 8。这个 8 是在从 int 转换为 float 时发生的某种奇怪转换产生的。即使我们查看存储在 float 值中的数字，也能看出值已经发生了变化。这告诉我们，一般来说，在一种类型转换为另一种类型时，我们需要非常小心。

从逻辑上讲，另一个棘手的问题是将字符串转换为数值。当你使用 string s = "1"; 时，你无法使用 (int)s 将字符串转换为 int。数据类型非常不同，因为字符串也可以包含字母和符号。转换 (int) "five" 对计算机来说没有意义。C# 中没有内置字典来进行此转换。但这并不意味着没有选择。

```
string s = "1";
int fromString = int.Parse(s);
Debug.Log("fromString: " + fromString);
```

添加到 Start() 函数的代码将产生以下数字：

![](img/c2d973d966e3bd0374c67db0671bafd0_125_1.png)

在处理截然不同的类型时，有很多选择。int.Parse() 函数是我们可以用来将一个值转换为另一个值的一个选项。同样，我们可能有点超前，但重要的是要看到，在不同类型之间转换有不同的方法。

## 3.14.2 我们学到了什么

在本章中，我们使用了一些以前未介绍过的语法。为了查看转换过程中数字会发生什么，我们需要这样做。在第 6.20 节中，我们将介绍本章中发生的事情的细节，所以不用担心。本章中的所有内容很快就会详细解释。




我们仍有大量关于类型的内容需要讲解。现在探讨它们之间如何关联以及为何存在差异还为时过早。一旦我们开始计算数字，就会开始看到不同类型是如何交互的。精度是我们开始看到类型转换影响的一个方面。值为 0.9 的浮点数在转换为整数时会变成 0。

本章只是对类型的粗略介绍。类型转换远不止丢失一些数字那么简单。稍后我们将看到，当需要在不同的游戏角色（如僵尸和人类）之间进行转换时会发生什么。许多属性需要特定的转换，但它们都是二足生物。

## 3.15 注释

我们在代码中已经见过大量注释。/* 和 */ 之间的所有文本以及 // 后面的文本都是注释。注释被当作面包屑留下，以帮助在代码中保存笔记。一旦开始新行，// 就不再适用，下一行就会对词法分析器可见。

```
//these are not the lines you are looking for...
```

程序员出于多种原因使用注释。大多数情况下，注释用于描述函数的用途。注释经常被留作给编写代码的人和其他人的笔记。有时，当函数令人困惑或无法始终正常工作时，可以将注释留作“待办事项”列表。为了方便程序员，Visual Studio 甚至有一个窗口可以读取注释并查找注释 // "TODO:"，并将其添加到任务列表中。你可以在“视图” → “任务列表”窗口中找到此功能。你可能会看到以下内容：

| 描述 | 项目 | 文件 | 行 |
|---|---|---|---|
| TODO: 编写构建表格的说明。 | Assembly-CSharp | Class1.cs | 51 |
| TODO: 清理注释。 | Assembly-CSharp | Types.cs | 134 |

如果你在窗口中查看，可以通过双击任务列表项跳转到突出显示文件中的行。该行上出现的任何文本都会显示在任务列表中。

一旦我们开始编写自己的函数，就会希望留下注释，以帮助记住编写时的想法。有时，如果我们需要帮助，可以向朋友们表明意图。如果你仍在处理某些代码，可以留下类似 // 我还在处理这个，明天再回来... 的注释。

> 或者你可以寻求帮助：// help, 我无法弄清楚如何旋转玩家，有没有其他人能做这个？是一个简单的短注释。即使是专业程序员也会为同事留下注释，让所有可能查看他们工作的人了解他们代码中发生了什么。

不止一例，在大型代码库发布到公众之前，其中的注释需要被清理。负责的工程师需要从注释中删除粗言秽语，以避免任何公开嘲笑。在某些情况下，代码中的注释还诋毁了竞争对手的游戏引擎。当注释需要多于一行时，请使用以下表示法：

```
/* this is a multiline comment
which can carry on to other lines
you can keep on writing anything
until you get to the following */
```

对于多行注释，你可以遵循多种样式。

```
/* this is also a multiline comment
 * but we have little * at the start
 * of each line and we finish this
 * with the closing comment on it's
 * own line
 */
```

/* 和 */ 之间的任何内容都会被 C# 编译器忽略。程序员在文件顶部留下注释来介绍类，通常是个好习惯。例如，在为他人编辑而编写的类中，常见以下内容：

```
/* Player class written by Alex Okita
 * This class manages the player's data and logic
 */
```

注释的使用不仅限于简单的语句。它们通常会被额外的元素装饰，以帮助它们突出显示。

```
/********************************************************************
 * This comment was written by Alex Okita *
 ********************************************************************/
```

注释还有其他几种用途非常有用；例如，在测试代码时，你可以注释掉一段已知可用的代码，然后在旁边测试新代码。如果测试不奏效，你可以随时清除它并取消注释掉可用的代码。我们将在本章后面探讨这个想法。

在同一行代码上使用注释也是一种常见做法。

```
void MyFunction()
{
    int someInt = 0; // declaring some regular int as 0
}
```

我们可以告知阅读我们代码的任何人特定语句在做什么。虽然我们希望在编写注释时聪明一些，但如果代码中添加了太多注释，真正重要的语句就会在大量无关紧要的文字中丢失。

注释对于测试不同的代码集也很有用。当你学习不同的行为如何影响函数结果时，保留不同版本的代码通常很有用。在尝试调试问题并消除代码行而无需完全删除它们时，情况常常如此。

```
void MyOtherFunction()
{
    int someInt = 0;// I print 0 through 10
    //int someInt = 3; //starts at 3
    //int someInt = 11; //this won't print
    while (someInt < 10)
    {
        System.Console.WriteLine(someInt);
        someInt++;
    }
}
```

可以使用注释来测试各种测试用例，以便在不同语句之间进行选择。在上面的代码片段中，someInt 有三种不同的声明方式。取决于哪一行未被注释，我们可以在不同值之间进行选择。我们可以在语句后的下一行留下另一条注释，提醒我们结果是什么。对于覆盖整个代码段，使用 /* */ 形式的注释更容易。

```
void AnotherFunction()
{
    int someInt = 0; //I print 0 through 10
    //int someInt = 3;//starts at 3
    //int someInt = 11;//this won't work, so leave me out.
    //trying out new code here

    for (int i = 0; i < 5; i++) {
        System.Console.WriteLine(someInt);
    }

    /*The code below will do the same thing.
    while(someInt < 10) {
        System.Console.WriteLine(someInt);
        someInt++;
    }
    */
}
```

在上面的代码中，我们注释掉了 for 循环后面的 while 循环，它完成相同的任务。通过这种方式，我们可以通过切换哪个循环被注释来轻松在两个不同的循环之间切换。程序员经常在函数中留下被注释掉的代码段，以便验证他们添加的新代码的有效性。/* */ 注释表示法也可以用于较小的位置。每当出现 // 表示法时，同一行上的所有内容都会被注释掉。使用 /* */ 表示法，我们可以隐藏一行代码中的一段。

```
void InLineComment()
{
    int someInt = 0;

    while (someInt </*10*/100)
    {
        System.Console.WriteLine(someInt);
        someInt++;
    }
}
```

例如，我们可以隐藏 while 循环中的 10，并将其替换为完全不同的数字。/*10*/ 对计算机是隐藏的，因此 100 是条件中计算机看到的唯一部分。这很容易变得有点丑陋，因为单个语句可能会开始拉长并变得难以阅读。

```
Vector3/* this is the x variable */1.0f,
2.0f/* <- that was the Y variable*/,
/* the z */3.0f/*variable is here*/);
```

虽然上面的代码完全有效，但不建议在代码中出现类似这样的内容。当混入太多注释时，一个简单的声明会变得丑陋。

### 3.15.1 行号

Visual Studio 中的每行代码都在编辑器左侧的边距中指示。当 Unity 3D 或 Visual Studio 遇到拼写错误或某些意外字符时，它会在控制台面板或 Visual Studio 错误列表中指示。

```
94 | private void Vector3(float v1, float v2, float v3)
95 | {
96 | .
97 | ?
98 | }
99 | }
```

![](img/c2d973d966e3bd0374c67db0671bafd0_129_0.png)

Visual Studio 中的错误列表告诉我们代码中可能发生错误的位置。第 95 行有一个预期的 ]。在带有红色波浪线的行之后，你会在函数中间看到一个孤独的 ?。Unity 显示了类似的错误。

![](img/c2d973d966e3bd0374c67db0671bafd0_129_1.png)

错误告诉我们：Comments.cs(96,8): error CS1525: Unexpected symbol '?'。(96,8) 告诉我们错误发生的位置。第一个数字是行号。在提到的源代码中，我们在第 96 行添加了 ?。8 告诉我们字符位于第 8 列，即从左边数的第 8 个字符位置。如果你从左边数空格数，会数到 8 并找到 ?，Unity 3D 正在对此报错。

这是一个更精确的错误示例，但我们可能并不总是如此幸运。一般来说，指示的行或多或少是开始查找错误的起点。很难说代码中何时以及如何发生各种错误，但一般来说，语法错误通常相当容易修复。当代码本身使用正确的语法但结果错误或偏离预期行为时，就会出现困难。

当这种情况发生时，我们将不得不使用其他技术来追踪错误。我们将把这些技术留到准备好时再使用。目前，我们只专注于学习正确的语法和注释。

### 3.15.2 代码折叠

![](img/c2d973d966e3bd0374c67db0671bafd0_129_2.png)

当你使用 /* */ 表示法添加长注释时，MonoDevelop 会识别你的注释。

![](img/c2d973d966e3bd0374c67db0671bafd0_129_3.png)




点击行号列中的小方框会将注释折叠为单行。此功能在大多数用于编写 C# 的现代 IDE 中都有。当你重写大段代码时，此功能也很方便，因为它减少了任何干扰。

```csharp
void FunctionsCanFold()
{
    int someInt = 0;
    while( someInt < /*10*/ 100)
    {
        someInt++;
    }
}
```

我们可以将许多代码块折叠为单行。如果你查看 Update() 函数后面的行号，你会看到数字从 79 跳到 93。这种折叠过程隐藏了三行代码；此外，当你需要查看两个可能之间有大量代码的不同函数时，此功能尤其方便。

```csharp
void FunctionsCanFold()...
/* clicking on the (+) in the left margin next
 * to the function above will turn the function into
 * void FunctionsCanFold()[...]
 */
```

这也适用于任何左花括号 { 后面紧跟右花括号 } 的情况。这会将 for 语句折叠为更紧凑的形式，因此我们不必查看它在做什么。这使我们能够专注于我们最感兴趣的代码块。

一种特殊的注释类型是区域。它使用 # 字符后跟单词 region 来创建可折叠的文本区域。区域开始后面的单词表示可折叠文本区域的起始点。

```csharp
#region Special Area of Interest
void SomeFunction()
{
    // doing things in area of interest
}
int SomeInt = 0;
class SomeClass
{
    int SomeClassesInt = 1;
}
#endregion
```

区域的结束由 #endregion 指示，以关闭可折叠文本区域。当区域被折叠时，第一行文本仍然可见，以识别折叠区域的内容。

![](img/c2d973d966e3bd0374c67db0671bafd0_130_0.png)

区域中也可以包含其他区域。当你将光标停留在区域的开始或结束处之一时，Visual Studio 将帮助突出显示区域层次结构。

```csharp
#region Special Area of Interest
void SomeFunction()
{
    // doing things in area of interest
}
int SomeInt = 0;
#region Sub Section in the area
class SomeClass
{
    int SomeClassesInt = 1;
}
#endregion
#endregion
```

通过添加区域，大型 C# 文件可以更容易导航。这些区域旨在帮助折叠函数或变量组，以使同一文件的其他部分更易于阅读。要专注于较小的代码部分，创建区域来隐藏你不太感兴趣的部分通常很有用。

```csharp
#region Special Area of Interest
void SomeFunction()
{
    // doing things in area of interest
}
int SomeInt = 0;
#region Sub Section in the area
#endregion
```

通常，区域会设置在类中执行特定功能的部分周围。这为工程师提供了一种巧妙而优雅的方式来帮助组织代码。在某种程度上，优秀程序员模糊的组织技能是通过注释、区域和函数分组来体现的。

本书的代码示例使用区域来划分每章的代码部分。

## 3.15.3 摘要注释

```csharp
/// <summary>
/// A Vector3 function of my own!
/// </summary>
/// <param name="v1"></param>
/// <param name="v2"></param>
/// <param name="v3"></param>
private void Vector3(float v1, float v2, float v3)
{
    //?
    /* uncomment the ? above to see the error
    * produced in the book.
    */
}
```

如果你在函数上方输入三个斜杠 (///)，Visual Studio 将自动添加摘要注释。与其他注释一样，摘要注释也可折叠。Visual Studio 还识别多种不同形式的注释标记。

![](img/c2d973d966e3bd0374c67db0671bafd0_132_0.png)

当你添加一个 < 时，上述自动代码完成弹出对话框将出现。你可以添加描述示例或其他标记。Visual Studio 的这一功能表明注释在编写良好的源文件中有多么重要。注释和注释标记有许多不同的选项。为了避免在本书余下部分中写关于注释的内容，我将让你自己尝试注释标记。它们很重要，但对于学习 C# 如何工作来说并非必不可少。

## 3.15.4 在代码中导航

![](img/c2d973d966e3bd0374c67db0671bafd0_132_1.png)

在源文件中导航也有巧妙的方法。在 Visual Studio 面板顶部有一个方便的下拉菜单，其中列出了类中的每个函数。你还会注意到每个列表旁边有一个图标。

在 void MyPublicMethod() 函数前添加 public 关键字，锁图标将消失。这表明 CleverComments() 函数是公共的。选择该项会将光标跳转到函数开头。在处理可能包含许多不同函数的大型源文件时，这尤其方便。

![](img/c2d973d966e3bd0374c67db0671bafd0_132_2.png)

## 3.15.5 我们学到了什么

注释是任何优秀源文件的必要组成部分。可用的在线工具将解析你的源文件，查找摘要注释，并生成记录你代码的整个网站。有组织的代码和注释是你代码风格的一部分。你的代码越有条理，它就越易读。

```csharp
public class Comments
{
    Chapter 3.15 Comments
    Chapter 3.15.1 LineNumbers
    Chapter 3.15.2 Code Folding
    Chapter 3.15.3 Summary Comments
    Chapter 3.15.4 Navigating in Code
}
```

当你写了几十个不同的 C# 文件后，你会发现几个月前写的代码可能看起来很陌生。当我打开几个月前的文件时，我常常会问自己：“我写这段代码时在想什么？”

在这种情况下，我希望自己写了详细的注释，至少留下一些线索，说明导致所写代码的情况；然而，通常我没有，我需要阅读其余代码来了解当时的情况。

是时候回到 Unity 3D 并开始编写比注释更有趣的东西了。我们在本章花了大量时间编写计算机忽略的内容。是时候开始编写重要的代码了。

## 3.16 升级：进入基础

到目前为止，我们已经了解了构成 C# 的组件。我们应该能够查看代码并识别不同的标记以及它们大致的作用。; 是结束代码语句的分隔符标记。同样，我们应该理解 : 和 ; 在代码中有不同的作用，不能互换使用。

变量有类型，该类型决定了变量的使用方式。我们还应该知道，不同类型在没有显式转换的情况下无法相互作用。在不同类型之间转换可能导致数据丢失，因此这样做时应当小心。

当我们查看一个语句时，应该能够识别出语句由哪些不同的标记组成。在像 `int a = 6;` 这样的语句中，我们应该能够看到我们正在使用五个不同的标记。

不同标记的用途可能不清楚，但随着我们继续，这些信息将被介绍。学习编程语言与学习任何其他语言一样复杂。就像任何语言都有语法和词汇一样，C# 也有语法、关键字和结构。

### 3.16.1 Git 修订历史

使用 Git 保存文件历史记录是其主要优势。每次提交和推送时，你都会为提交中更新的文件创建一个新的检查点。更改不需要包含提交中受影响的每个文件。

打开 Git Bash 后，你可以浏览每个文件的历史记录。可以使用以下命令查看 README.md 文件的修订版本：

```
git log README.md
```

该命令会打印出一个提交，后跟一个长哈希值，然后是提交的作者、日期和注释。如果有很多提交，则使用：

```
git log --oneline README.md
```

这将生成更易读的文件历史记录。较短的哈希值也使选择文件版本更加容易。

```
git checkout 38cd1c9 README.md
```

这将把 README.md 还原到其初始提交版本。在文本文件中打开文件以确认。

```
git status
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$ git status
On branch master
Your branch is up to date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	modified:   README.md
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$
```

这将显示 README.md 的状态为已修改。要再次获取 README.md 文件的最新版本，请使用：

```
git checkout HEAD README.md
```

文件将恢复到最新的检入版本。Git log 和 checkout 是容易记住的简单命令。使用 add、commit 和 push 命令，你将能够跟踪文件并查看修订版本之间的变化。Git 太棒了！





## 基础：代码的构建模块

在了解构成代码的小部分之后，是时候开始学习所有部分如何结合起来创建行为了。创建数据很容易：保持数据有条理更难。为数据添加逻辑以执行某些操作更难。话虽如此，这并非不可能；否则，没有人会编写代码。

本章介绍代码语句的工作原理以及驱动代码的动力源头。当你理解驱动编程的机制时，编程就不那么神秘了。要理解代码为何以这种方式行为，了解该语言至关重要。

### 4.1 本章将涵盖的内容

本章旨在超越简单细节，深入探讨代码结构。这一过程有点类似于学习C#编程语言的语法。我们将介绍不同类型的逻辑语句和循环语句的基础知识。

逻辑允许你根据计算结果选择不同的操作。如果你想让人类远离僵尸或向人类求助，你需要逻辑来控制人类的行为。逻辑获取数据，进行比较，并选择执行哪部分代码。

循环语句可以读取并响应多个数据集。如果你在一个房间里，里面有任意数量的僵尸，你需要一次性考虑它们全部。循环语句是任何编程语言的组成部分。我们将在本章中了解它们为何如此有用，本章将讨论以下主题：

- 从输入开始构建游戏
- 创建新类
- 指令：关键字 `using`
- 函数
- 运算顺序
- 作用域
- 关键字 `This`
- 逻辑和运算符
- 循环
- 警告和错误

### 4.2 回顾

在自以为是的之前，记住我们刚才涵盖的内容很重要。本章我们将学习许多新的标记。正如我们所知，标记是构成语句的最小元素。

语句是为完成任务而组织的标记。标记可以是关键字，或是C#为特殊目的保留的字。有些标记用于分隔语句，另一些用于为变量赋值。

关键字不能用于除其保留用途以外的任何用途。某些关键字只能在特定上下文中使用。只有在定义了特定库（其中已定义这些关键字）时，才会使用几个关键字；我们将在本章后面讨论其中一些主题。

当你创建变量时，你就创建了一个标记。有些变量仅存在于其创建的上下文中；对这种存在的控制称为作用域，本节也将涉及。提醒一下，当你发明一个词来标识变量时，该词就成为一个新标记。

创建后，标记可以以多种方式使用：你可以对标记应用操作，并用它为其他变量赋值。这些操作都按照非常特定的顺序发生。创建变量，执行操作或表达式，赋值。这就是使C#成为命令式语言的原因。

### 4.3 构建游戏——第1部分

毫无疑问，构建一个完整的游戏是一项庞大的工程。创建核心游戏机制应该以不同形式进行原型设计。简而言之，在学习时，最好制作许多简单的小游戏或测试用例来探索单一机制。然后你为输入、导航、库存、分数等编写的类。最好编写可以复制到更大项目中的代码。

设计具有背景故事和角色发展的完整游戏可以与玩家即时所做的核心功能并行进行。通常，作为工程师你能完成的工作会影响你能传达的故事类型。一个拥有许多不同故事的庞大开放世界需要数百小时来构建内容。缩小项目范围很重要。

几乎每个游戏开发项目开始时，都是输入。这也很有趣，因为Unity 3D有很多处理输入的选项。键盘、游戏控制器、鼠标、触摸屏以及任意数量的替代系统在广义上都算作“输入”。但让我们先让简单的东西运行起来。

在Unity-SampleGame项目中，打开Scenes/Section 4.3 Unity场景。在层级中，找到名为TransformPrimitive并附加了DirectMousePosition脚本的游戏对象。在Visual Studio中打开DirectMousePosition.cs以跟随学习。这已经尽可能简单了。

```
// Update is called once per frame
void Update() {
    gameObject.transform.position = Input.mousePosition;
}
```

这可能不是最有用的输入系统，但查看Input.mousePosition在做什么很有用。按下Play-In-Editor按钮后，你可能会观察到Unity场景中的TransformPrimitive随着鼠标在Game窗口上移动而相当快速地移动。选择游戏对象并查看Inspector面板的transform值。当鼠标远离游戏窗口左下角时，x和y值会增加。

Game窗口的左下角会将较小的数值放入GameObject的Transform中，右上角会放入较大的数值。如果游戏相机只观察世界中心附近的内容，那么除非你的鼠标靠近游戏视图的左下角，否则你很少能在视图中看到TransformPrimitive；这确实不是一个有用的输入系统。

我们学到了一些东西，你可以用鼠标移动对象，尽管移动不规则。鼠标X和Y变成游戏对象的X和Y。游戏视图的原点或x = y = 0坐标位于左下角，最大值位于右上角。

![](img/c2d973d966e3bd0374c67db0671bafd0_137_0.png)

上图显示了分配给Inspector中TransformPrimitive的Transform的一些值。在编辑器中运行游戏时，光标移向游戏视图中间，显示来自鼠标坐标的数百数值。如预期，当鼠标在游戏视图中移动时，X和Y值会变化。Z保持为0，因为屏幕是2D图像。

#### 4.3.1 鼠标点

为了更好地利用输入值，我们想使用mousePosition数据。打开Section 4.3.1 Unity场景以观察使用鼠标位置的更好方法。选择对象、指向位置和绘制线条都需要将鼠标位置转换为世界坐标才能工作。许多常见任务在Unity 3D中都有内置的起点。

我们要跟随的Unity场景有一个附加了MousePoint.cs脚本的MousePointController对象。首先，代码获取用于查看游戏的相机。一种快速方法是使用Main Camera，或者在这种情况下代码`myCamera = Camera.main;`为我们完成此操作。要将transform primitive移动到鼠标光标指向的位置，我们使用`myTransformObject = GameObject.Find("TransformPrimitive");`来查找场景中的对象。

```
myCamera = Camera.main;
myTransformObject = GameObject.Find("TransformPrimitive");
```

现在我们有了对每帧更新的两个对象的引用，我们将开始在Unity提供的Update()函数中使用它们。在Update()函数中，我们将使用所谓的射线，这是一种数学类型，基本上是3D空间中带有方向的起点。该射线将从场景中的Main Camera开始，指向屏幕上的鼠标位置到世界。

一旦射线发射，Unity提供了一个物理系统，它获取射线并检查它是否与世界中的任何东西发生碰撞。该方法称为`Physics.Raycast();`，它使用`Physics.Raycast();`的结果更新所谓的`RaycastHit`。物理系统使用mousePosition从游戏相机中心通过屏幕上的mousePosition创建一条线进入游戏世界。如果物理系统告诉我们与某物相交，我们就将TransformPrimitive放置在命中发生的位置。

```
Ray ray = myCamera.ScreenPointToRay(Input.mousePosition, Camera.MonoOrStereoscopicEye.Mono);
RaycastHit hit;
if (Physics.Raycast(ray, out hit))
{
    myTransformObject.transform.position = hit.point;
}
```





当 Physics.Raycast() 更新时，transform 原始体的位置会被赋值为 hit.point。这会在每一帧发生；此时运行游戏，我们会看到 transform 原始体在 Game 视图中随鼠标移动，表现得像鼠标下方的光标。

![](img/c2d973d966e3bd0374c67db0671bafd0_138_0.png)

游戏通常不会让角色在场景中移动得像移动鼠标那样快。但世界位置很重要。如果我们想让角色移动到光标位置，就需要知道鼠标在世界中指向的位置。

## 4.3.2 移动到点

Unity 场景“第 4.3.2 节”与前一节的设置相同，只是附加了一个带有 MoveToPoint.cs 脚本的小角色。这将让小机器人指向 transform 原始体所在的世界位置。当我们单击鼠标左键时，机器人将移动到 transform 原始体的位置。

首先，我们需要一个 Vector3，表示需要让机器人指向的方向。这是通过用 transform 原始体的位置减去机器人的位置来完成的。

```
Vector3 lookTarget = myTransformObject.transform.position - transform.position;
```

有了这个 Vector3，我们需要获取一个旋转值。Unity 中的旋转存储为 Quaternion，这是一种存储方向角度的数学类型。四元数可能比较棘手，但 Unity 的工程师为我们提供了一种使用 Quaternion.LookRotation() 计算正确四元数值的方法。这是使用看向目标的位置和机器人的向上角度来计算的。向上方向来自 transform.up，因此我们知道围绕哪个轴旋转机器人，而 lookTarget 则给出了旋转到的方向。

要使用方向值，我们想用 Quaternion.Slerp() 来旋转机器人，它的意思是平滑线性插值。插值意味着我们将使用时间，以小数值从一个值（即机器人的 transform.rotation）逐步过渡到目标旋转，在这里就是我们从 LookRotation() 函数得到的方向。

```
Quaternion direction = Quaternion.LookRotation(lookTarget, transform.up);
transform.rotation = Quaternion.Slerp(transform.rotation, direction, Time.deltaTime * 5f);
```

由于此代码位于 Update() 函数中，此旋转会在每一帧更新。现在我们将使用 Input.GetMouseButton(0) 来判断鼠标左键是否被按下。GetMouseButton(1) 则对应鼠标右键。我们将使用 if() 语句来更新名为 moveToPosition 的移动目标。

当鼠标左键按下时，我们将 moveToPosition 的值设置为 transform 原始体的位置，即 myTransformObject.transform.position，如代码所示。

```
if (Input.GetMouseButton(0))
{
    moveToPosition = myTransformObject.transform.position;
}
```

只要鼠标左键保持按下，此值就会持续更新。为了让机器人实际移动到该位置，我们将把机器人的 `transform.position` 赋值为另一个插值位置的结果，使用 `Vector3.Lerp()`，其中当前位置和目标位置作为值。

现在运行游戏时，我们会得到一个机器人，它会面向世界中鼠标的位置，并且只要鼠标左键被按下就会移动到那里。

![](img/c2d973d966e3bd0374c67db0671bafd0_139_0.png)

这可以视为角色在场景中移动的一个非常简单的导航系统。这将作为我们的起点。随着我们接触新系统，将能够更多地了解刚才使用的函数，并添加新系统，使机器人能够在更复杂的环境中导航。

## 4.3.3 我们学到了什么

我们才刚刚起步。我们通往僵尸毁灭之路需要大量的实践和学习。我们即将接触的一些内容可能看起来有点平凡，但这仅仅是开始。

我们正在学习一门带有新词汇和新概念的语言。借助 Unity 3D，我们将拥有一个基础，几乎可以用它来构建任何游戏。坚持下去，你很快就会写出大量代码。

直接输入实验的目的是发现数据是如何呈现给你的。同样，移动设备上的触摸和陀螺仪等系统可能会以意外的格式呈现数据。你不一定能改变数据的给定方式，但可以改变使用数据的方式。

## 4.4 类构造

作为新的 Unity C# 工程师，类对象是关注的重点。在上一章中，我们看到了 `MousePoint` 和 `MoveToPoint` 类，但这些类是如何创建的？作为 Unity 3D 工程师，所有工作都投入到构建类的内容中。这在第 3.8 节中提到过，但我们没有查看编写新类所涉及的内容。要查看类创建的实际操作，请查看 `ClassConstruction_Scene` 以及场景中同名对象上的 ClassConstruction 脚本。

为了理解什么是类，我们将在一个类内部编写一个类声明。这被称为嵌套类。编写类时，你从 `class declaration` 开始。

```
/*
 * A nested class can appear down below this comment.
 *
 *       keyword   Identifier
 *       |         |
 *       |         |
 *       v         v
 * class MyNewClass
 * {
 * }
 *
 *       separators
 *
 * Don't forget the { and } separators following the class declaration.
 */
```

ClassConstruction.cs 是从哪里来的？当你让 Unity 为你创建 C# 脚本时，Unity 3D 编辑器会为你完成大部分工作。或者，你也可以让 Visual Studio 为你创建脚本。

![](img/c2d973d966e3bd0374c67db0671bafd0_140_0.png)

解决方案资源管理器中 Assembly-CSharp 项目的右键弹出菜单将显示一个菜单，供你选择“添加->类...”项。这将打开以下对话框：

![](img/c2d973d966e3bd0374c67db0671bafd0_140_1.png)

在这里，你可以选择新的 CSharp MonoBehaviour 或 Editor 脚本来构建新脚本。默认情况下，文件名为 NewBehaviourScript.cs。在这里，Unity 3D 编写了一些指令，声明了一个名为 NewBehaviourScript 的类，然后添加了一些基础函数以供入门。我们将经历相同的步骤，以了解文件为何如此编写。我们将从类声明开始。将 NewBehaviourScript 与 ClassConstruction 脚本进行比较，看看它们有什么不同。

```
Debug.Log(dataOne.myNumber);
// 1
Debug.Log(dataTwo.myNumber);
// 7
Debug.Log(dataThree.myNumber);
// 11
```

### 4.4.1 类声明

“类声明”会发出声明，告知 Unity 3D 你的对象存在。在前面的示例中，我们使用关键字 class 后跟标识符 MyNewClass 来声明 MyNewClass 对象。合起来，class MyNewClass{} 向整个项目声明存在一个名为 MyNewClass 的对象。此声明还意味着 MyNewClass 作为标识符是特殊的，如果你为另一个对象重复使用该名称，将会创建一个错误。

```
class MyNewClass
{
}
```

类是可以包含更多对象（称为成员或类成员）的对象。通常，属性、字段、属性和组件等词语也可用于描述类的成员。在所有情况下，类的每个成员都会被赋予标识符。当你向手机添加联系人时，你会在空框中添加姓名、号码和电子邮件地址；程序员通常将这些称为字段。它们是计算机内存中的开放空间，用于存放数据。包含逻辑和代码语句的类部分称为函数成员。这些也通过其标识符访问。根据函数对类的作用，它可以分类为方法、构造函数、析构函数、索引器、运算符、属性或事件。这些函数之间的差异将在第 4.7.1.1 节、5.4.3 节、7.5 节、7.13 节和 7.15 节中讨论。类出于各种原因需要相互通信。僵尸需要知道人类在哪里，子弹需要从僵尸身上取下几块。假设一个僵尸在被消灭前还剩下几块，而人类在世界中有一个僵尸需要追赶的位置；这些信息需要共享。信息的可用性称为可访问性。数据和函数成员可以使用 public 关键字相互访问。我们稍后将观察这如何工作。在继承自 MonoBehaviour 的类中，将变量设为 public 会使标识符在编辑器的 Inspector 面板中可见。继承是在第 5.3 节中介绍的内容，在此之前还有些内容需要讲解。但是，重要的是要知道可访问性对类之间的交互有各种影响。

### 4.4.1.1 基本示例

考虑 MyNewClass() 所示的类声明。这是 ClassConstruction 类内部的一个嵌套类。嵌套类封装了声明在其父类内特定目的的目的。Zombie 和 Player 类可能拥有独立的嵌套库存类。这将允许每个中的库存以不同方式行为。





看看正下方，你会找到一行包含语句 `void Start();`；该语句创建一个作为 Example 类成员的函数。要创建此类的实例，我们将 `MyNewClass mClass = new MyNewClass();` 添加到 `Start();` 函数中。

![](img/c2d973d966e3bd0374c67db0671bafd0_142_0.png)

让我们来看看前两个单词，或者说是标记。第一个标记 MyNewClass 指示我们打算创建的对象类型。我们创建的类现在是一种新的数据类型。一旦 MyNewClass 被声明为类，它就成为创建一种由其标识符标识的新数据类型的指令。
我们知道变量是通过关键字后跟标识符来声明的，例如 int i；类变量的声明方式类似：MyNewClass mClass。但是，与 int 不同，类不能被赋予普通数据。

区分 int 和类的在于类型的创建和赋值方式。我们稍后会详细讨论，届时我们会对数据类型有更深入的理解，但目前，我们将 int 视为基本类型。

在实践中，你创建的几乎每个新行为都将以一个新类开始。在项目开始时，你可能会为每个游戏物品、角色、效果等创建唯一的类。这并不意味着你会为相似的物品创建不同的类。例如，蓝色钥匙和红色钥匙可能以类似的方式工作，它们之间唯一的区别是颜色。在这种情况下，你的类可以包含任何所需颜色的选项。

## 4.4.1.2 值类型和引用类型

虽然我们声明了 class MyNewClass，但还没有给它任何要做的事情。目前，MyNewClass 中没有任何内容。一旦我们开始向 MyNewClass 添加功能，给类赋值的任务就会变得模糊。例如：

```
MyNewClass newClass = 1;
```

![](img/c2d973d966e3bd0374c67db0671bafd0_142_1.png)

如果 MyNewClass 是一个僵尸，那这意味着什么？1 是他的名字吗？他有多少生命值？或者他的护甲值是多少？因为 C# 无法确定，计算机无法猜测。
这区分了像 int 这样的值类型和像 MyClass 这样的引用类型。但是，在进入关于类型的章节之前，我们需要更多地了解类，所以我们回到当前主题。
因此，在创建引用类型的新实例时，我们需要使用 new MyNewClass(); 形式来分配 MyNewClass 类型的变量。因此，MyNewClass newClass = new MyNewClass(); 用于为 MyNewClass 创建变量，并将变量 newClass 分配给正确类的新实例。

为了说明清楚，int i 的赋值方式与我们给 newClass 赋值完全相同。

```
int i = new System.Int32();
```

如果我们希望 int 声明看起来与类声明相同，可以使用上述语句。这不合常规且没有必要，但是可行的。重要的是要知道这样的事情确实存在，并且 C# 足够灵活，允许我们这样做。

## 4.4.2 添加数据字段

数据字段是类内部的任何类型的信息。我们将在第 6.5.3 节中介绍数据类型的真正含义，但目前我们假设数据可以是几乎任何东西，包括数字。当类添加了数据字段时，我们为类提供了一个保存信息的地方，并允许类记住或存储一些数据。例如，如果我们要为游戏编写一个僵尸，我们需要僵尸知道或存储它吃了多少个大脑，或者它被玩家击中了多少次。

```
class DataFields
{
    int myNumber;
}
```

要向 DataFields 类添加数据字段，我们使用与任何其他变量相同的声明。这应该很明显，但由于我们在类中编写类，这可能有点令人困惑。但是，当它声明为 int myNumber; 时，我们暂时不允许使用它。

## 4.4.3 访问修饰符和点运算符

要查看类的成员，我们使用点运算符 (.) 来告诉 C# 我们想要访问类的成员。当向类添加新数据字段时，会为其分配类型和标识符。标识符变成了我们在点之后用来请求访问该数据或函数的单词。

```
class DataFields
{
    int myNumber;
}
```

```
void TestAccess()
{
    DataFields data = new DataFields();
    data.
```

![](img/c2d973d966e3bd0374c67db0671bafd0_143_0.png)

如果我们在使用 Visual Studio 时尝试查找 myNumber 数据字段，我们不会在成员列表中看到 myNumber 数据字段。要使 int myNumber 可访问，我们需要 public 关键字。public 关键字与其他几个更改类中变量可访问性的关键字类似；这样的关键字称为访问修饰符。我们将使用多个访问修饰符，但目前我们只需熟悉 public 访问修饰符。

在 int myNumber 之前添加 public 关键字会更改对 DataFields 外部类的可访问性，并允许其他对象看到该数据字段。以这种方式更改的数据字段称为实例变量，它们是类的每个实例所独有的。

实例是基于其创建所依据的类的唯一版本或对象。每个实例都作为从其依据的类创建的新对象独立存在。所有类成员对每个实例都是唯一的。有一些系统可以绕过这种行为，但我们将在第 5.5 节中讨论。

为了说明这一点，我们将创建该类的几个实例，并将数据字段设置为不同的值。

```
DataFields dataOne = new DataFields();
dataOne.myNumber = 1;
DataFields dataTwo = new DataFields();
dataTwo.myNumber = 7;
DataFields dataThree = new DataFields();
dataThree.myNumber = 11;
```

在这里，我们创建了三个 DataFields 实例。每个实例都有自己的 myNumber 数据字段，并且每个实例都可以被赋予唯一的值。为了验证这一点，我们使用 Unity Debug.Log 来打印每个 DataFields 实例的 myNumber 字段的值。

```
Debug.Log(dataOne.myNumber);
// 1
Debug.Log(dataTwo.myNumber);
// 7
Debug.Log(dataThree.myNumber);
// 11
```

在 dataThree.myNumber 赋值后添加这三行。我们可以通过向类中添加一个为我们执行此操作的函数来做一些有用的事情。类成员可以包含不止变量。作为成员的函数可以通过点运算符访问。

```
class DataFields
{
    public int myNumber;

    public void PrintMyNumber()
    {
        Debug.Log(myNumber);
    }
}
```

向 PrintMyNumber() 函数中添加一个使用 Debug.Log(myNumber); 打印的函数，以与 myNumber 相同的方式设为 public。我们将在第 5 章更详细地了解函数，但这个示例作为一个快速简便的介绍，我们仍会回到一个简单的函数。

PrintMyNumber 函数和 myNumber 字段都存在于 DataFields 类中并共享相同的作用域。点运算符仅在需要访问对象内部的成员时才需要。DataFields 的成员在类内部相互邻近。

```
DataFields firstData = new DataFields();
firstData.myNumber = 3;
firstData.PrintMyNumber();
// 3
```

上面示例中的 firstData 实例包含 myNumber 和 PrintMyNumber() 成员。要访问 firstData 内部的成员，你确实需要点运算符。点运算符允许你使用特定对象的特定成员。对象的每个实例都是唯一的。这允许你指定 DataFields 对象的每个唯一实例会发生什么。

## 4.4.4 类作用域

类的成员可以在类定义中以任何顺序出现。数据和函数的排列取决于风格和惯例。一种惯例可能是将数据字段与使用它们的函数放在一起。

```
class DataFunctionPairGrouping
{
    public int MyCounter;
    public void UseMyCounter()
    {
        MyCounter += 1;
        Debug.Log(MyCounter);
    }

    public float MyFloat;
    public void UseMyFloat()
    {
        MyFloat += 1.0f;
        Debug.Log(MyFloat);
    }
}





通过上面的示例我们可以看到，MyCounter 与 UseMyCounter() 相邻，MyFloat 与 UseMyFloat() 也是如此。在这里我们看到数据和函数被组合在一起。

```
class DefineVariablesFirst
{
    public int FirstInt;
    public int SecondInt;
    public int ThirdInt;

    public void UseFirstInt()
    {
        Debug.Log(FirstInt);
    }
    public void UseSecondInt()
    {
        Debug.Log(SecondInt);
    }
    public void UseThirdInt()
    {
        Debug.Log(ThirdInt);
    }
}
```

C# 允许函数和变量在类定义中以任何顺序出现。C# 忽略不同成员的排列方式。这并不总是成立，尤其是当我们深入了解代码本身是如何执行时，但在类级别，或者说在类作用域内，正如程序员们喜欢说的那样，顺序并不那么重要。

并非所有编程语言都允许这样做。例如，UnrealScript 强制要求所有变量都位于函数开头。在其他位置声明它们会引发错误。C# 理解格式不如清晰度重要。然而，在变量使用位置附近声明变量对于可读性很重要。

## 4.4.5 类成员

当我们向类添加函数和变量时，我们就在向类添加成员。在前面的示例中，num 是 MyClass 的成员。PrintNum() 以及类中包含的任何其他函数或变量也是如此。我们可以将某些成员称为 public，这意味着其他类可以访问它们，而不可访问的成员则是 private。

在大多数情况下，如果未使用 public，则可以假设该成员属于 private。私有成员无法从类外部访问，至少不能直接访问。然而，类内部或局部于类的函数可以自由修改它们。

## 4.4.6 我们所学的内容

我们刚刚介绍了构成类的一些非常基本的概念。还有许多其他关键字和一些复杂概念我们尚未涉及。稍后，我们将深入探讨类允许的一些额外巧妙技巧。

你应该自己动手练习，创建不同的数据字段，并向类中添加更多函数，以了解它们的工作原理。当你学习如何使用更多关键字时，应该将它们添加到自己的类中，以验证你是否理解关键字的工作方式。

在本章中，我们在 ClassConstruction 类中创建了 MyNewClass 以及另外几个类。MyNewClass 是嵌套类的示例，即类中的类。C# 允许多个嵌套类，并且嵌套类可以嵌套在嵌套类中，如果你真的想那么做的话。

使用点运算符，我们可以访问类中的字段和函数。C# 依赖于类和类成员的特性。我们将在第 5 章中了解如何访问可用的众多函数。

我们一直在嵌套类中工作。为了展示这在另一个类中如何工作，我们可以回到 Unity 3D，在 ClassConstruction.cs 旁边创建一个名为 DifferentClass.cs 的新类。

![](img/c2d973d966e3bd0374c67db0671bafd0_147_0.png)

上述类在 Visual Studio 中会自动对 ClassConstruction 可见。ClassConstruction 脚本中的 AccessOtherClass() 函数可以看到 DifferentClass，并可以像访问嵌套类一样访问它。

```
void AccessOtherClass()
{
    DifferentClass someOther = new DifferentClass();
    someOther.myInt = 1;
}
```

有了这些基本概念，我们将想要探索 Unity 3D 和 Microsoft 创建的不同类，以便访问 Unity 3D 游戏引擎中包含的各种功能。访问 Unity 3D 提供的类和字段非常简单，正如我们在第 5 章中将看到的那样。

## 4.5 指令

让我们打开第 4 章项目中的 Directives.cs 脚本。当你开始在 Unity 3D 或任何其他编程环境中编写代码时，你会考虑开始所需的工具。例如，使用 .NET（读作“dot net”）框架，我们可以获得 int、bool、float 和 double 等工具。通过向代码中添加 using System;，这些工具就可供我们使用。

我们也一直理所当然地使用 using UnityEngine；这为我们提供了另一套庞大的工具，包括大量工作，允许我们使用由 Unity 3D 游戏引擎本身触发的函数和事件。

所有这些类、函数和事件都存储在库软件中。基本上，这是为使你的代码能够与 Unity 3D 通信而编写的代码。这些资源为构建游戏提供了巨大的基础。与 Unity 3D 相关的许多困难的数学和数据管理函数都已经为你编写好了。

了解它们是什么以及如何使用它们很重要。这就像知道你的工具箱里有什么工具一样。在第 5 章中，我们将介绍它们的基本用法以及如何了解更多它们提供的内容。

指令在你的类和所选库之间提供连接。由创建 Unity 3D 的程序员编写的数百个类，允许你在玩家、角色和游戏中的每个其他对象之间进行通信。简而言之，库是为你的软件提供的软件。当我们让 Unity 3D 创建一个新的 C# 类时，生成的文件包含几个代码块。

```
1    using System.Collections;
2    using System.Collections.Generic;
3    using UnityEngine;
```

Unity 3D 为我们准备的类中前三行是我们入门所需的指令。Unity 3D 与你的代码之间的连接部分是通过使用指令建立的。指令与称为库的外部资源建立连接。

指令必须出现在文件开头，位于要使用它们的类之前。这与变量可以在类作用域内使用的方式不同。虽然有一些方法可以稍微打破规则，但我们将把这留给第 6.10 节，在那里我们会更详细地介绍命名空间。

指令调用的库与编译后的代码相连接。Unity 3D 也与你的代码使用的库相连接。连接是通过在关键字 using 之后标识库名称来建立的。

库存在于路径中，就像你计算机文件夹中的文件一样，只不过它们被编译成几个紧密打包的二进制文件。

注意：缩写 DLL 指的是动态链接库，这是为你预先编译好的一套完整的软件。如今发布的几乎所有软件都包含许多不同的 DLL，这些 DLL 允许通过仅更新随软件附带的 DLL 来更新和修改软件。通常，一些 DLL 位于计算机的操作系统目录中，但根据涉及的软件，它也会随附自己的 DLL。

第一行，using UnityEngine;，加载所有处理特定 Unity 3D 函数调用的资源。例如，移动对象、播放声音和激活粒子系统都位于 UnityEngine 库中。使子弹和魔法咒语正常工作所需的函数都内置于 UnityEngine 中。

当构成游戏的资源被导入 Unity 3D 时，它们会对你的代码可用。Unity 3D 提供的库以一种方式暴露所有导入的资产，使它们可以像计算机上的文件一样被找到。

Unity 3D 的程序员为你承担了这些复杂任务的大部分，因此你不必处理所有物理和渲染 3D 图形的博士级科学。关键字 using 是我们告诉 C# 我们将请求特定库以进行访问的方式。

许多其他编程语言也做同样的事情；例如，Python 使用 import module 语句来做同样的事情；JavaScript 则更啰嗦，需要像 src = "otherScripts/externalLibrary.js" 这样的路径来访问外部代码。

C++ 和 C 都与 C# 一样，使用关键字 using 来访问外部库。最终，你的代码可以与存储在精心打包的库中的预先存在的代码一起工作。对于 Unity 3D，这几乎是必需的。

## 4.5.1 库

库是与 Unity 3D 一起打包成便捷包的类和数据的集合。你可以将它们视为类似于已编译的应用程序。库包含可通过点运算符访问的所有类，就像我们在第 3 章中编写的类一样。在 Visual Studio 内，你可以查看我们可以使用的一些其他库。

![](img/c2d973d966e3bd0374c67db0671bafd0_148_0.png)





在 MonoDevelop 中，展开解决方案资源管理器中的“引用”图标。如果“解决方案资源管理器”面板未打开，请使用以下菜单显示该面板：视图 → 解决方案资源管理器。

![](img/c2d973d966e3bd0374c67db0671bafd0_149_0.png)

滚动浏览列表以阅读列出的众多条目。这些是可供您使用的 Unity 3D 内置工具。在 Directives.cs 类中，输入 using UnityEngine. 将弹出一个窗口。弹出窗口会向您显示可供 Unity 3D 使用的众多不同库。

我们不会过于深入地探讨如何使用这些其他函数。我们现在只是开始了解已有的函数。在 UnityEngine 和 System.Collections 之间，我们已经拥有相当大的一组工具。之后，我们将能够创建自己的库。在我们自己的库中，我们将能够编写有用的函数，这些函数可以像 UnityEngine 中的任何内容一样使用。

在我们的 Directives.cs 类中，我们将使用 Start() 函数并查找 StreamWriter 函数。StreamWriter 是一个类，可帮助我们将一些文本写入新文本文件。但是，当我们开始输入要查找的类时，自动完成弹出窗口会显示“无匹配项”。

```
// Use this for initialization
void Start() {
    StreamWriter
}
// Update is called once per frame
void Update() {
    ...
```

单击左侧的帮助程序图标将展开一些选项以修复问题。选择第二个选项，让 Visual Studio 使用 System.IO.StreamWriter 替换 StreamWriter。

![](img/c2d973d966e3bd0374c67db0671bafd0_149_1.png)

可选地，我们可以让 Visual Studio 在类定义的开头添加 using System.IO;。

![](img/c2d973d966e3bd0374c67db0671bafd0_149_2.png)

向我们的类添加 using `System.IO;` 可让我们连接到 System.IO 库中的所有内容。StreamWriter 用于写入文本文件。

```
// Use this for initialization
void Start() {
    StreamWriter writer = new StreamWriter("MyFile.txt");
    writer.WriteLine("This is a new file...");
    writer.Flush();
}
```

使用 StreamWriter 我们创建一个名为 writer 的新对象。在实例化 StreamWriter 时，我们传递一个用作文件名的字符串参数；在此示例中，“MyFile.txt”被传递给新的 writer 对象。

将对象实例化为 writer 后，我们使用该对象并调用 WriteLine 成员函数，向其提供一些文本以写入新文件。文本“This is a new file...”将出现在 Unity 3D 为我们写入的 MyFile.txt 文件中。之后，我们需要使用 Flush(); 调用来告诉 writer 完成其工作。

打开 Directives_Scene 并按下播放按钮，以执行 C# 类中的 Start() 函数。要查找文件，请在 Project 视图中右键单击 Assets 目录，然后从弹出菜单中选择“在资源管理器中显示”。

![](img/c2d973d966e3bd0374c67db0671bafd0_150_0.png)

此操作应打开写入新 MyFile.txt 的目录。

| 名称 | 修改日期 | 类型 | 大小 |
|---|---|---|---|
| Assets | 7/21/2013 4:06 AM | 文件夹 | |
| Library | 7/21/2013 4:06 AM | 文件夹 | |
| ProjectSettings | 7/21/2013 2:48 AM | 文件夹 | |
| Temp | 7/21/2013 4:06 AM | 文件夹 | |
| Assembly-CSharp.csproj | 7/21/2013 2:49 AM | Visual C# 项目... | 3 KB |
| Assembly-CSharp-vs.csproj | 7/21/2013 2:49 AM | Visual C# 项目... | 3 KB |
| DirectX.sln | 7/21/2013 2:48 AM | Microsoft Visual Studio... | 2 KB |
| DirectX.vcxproj | 7/21/2013 2:48 AM | Microsoft Visual Studio... | 2 KB |
| DirectX.vcxproj.filters | 7/21/2013 2:48 AM | Microsoft Visual Studio... | 2 KB |
| MyFile.txt | 7/21/2013 4:06 AM | 文本文档 | 1 KB |

![](img/c2d973d966e3bd0374c67db0671bafd0_151_0.png)

打开 MyFile.txt 将在您通常的文本编辑器中打开该文件；在我的例子中，是记事本。您可以想象在此文件中写入各种信息，甚至开始从文本文件读取内容到您的游戏中！这可能会使为 RPG（角色扮演游戏）游戏编写对话变得容易一些。您不必将所有文本写入每个对象，甚至不必在游戏中编写代码。从文本文件读取会更合理。

当然，我们需要做更多工作才能充分利用文本文件的读写，但这只是个开始。我们稍后将学习更高级的技巧。这只是我们通过访问可用库的不同部分所能做到的事情的一瞥。

## 4.5.2 歧义命名空间

库中的函数名称应当为每个函数保持唯一。但是，如果 Unity 3D 和 System 使用了相同的名称，会发生什么情况呢？

众多工具之一是一个简单的随机数生成器。`Random.Range();` 函数由 Unity 3D 程序员编写，需要一个最小值和一个最大值。System 内部还有一个由 Microsoft 提供的 Random，功能类似。

```
using UnityEngine;
using System;
```

但是，如果我们将 `using System;` 添加到指令列表中，如上述代码示例所示，将会收到一条错误消息，指出 `UnityEngine.Random` 和 `System.Random` 之间存在歧义引用。

```
int rand = Random.Range(0, 10);
```

![](img/c2d973d966e3bd0374c67db0671bafd0_151_1.png)

这意味着 System 和 UnityEngine 中都有一个同名的 Random 函数。要解决此错误，我们在使用 Random 时需要更加具体。由于我们可能需要使用 System 库的其他部分，因此我们希望保留此包含；否则，我们根本不会遇到这个问题。

```
int randUnity = UnityEngine.Random.Range(0, 10);
```

如果将 Random.Range() 更改为 UnityEngine.Random.Range()，我们将修复冲突函数的问题。在许多情况下，您可能还需要更改特定库的名称。

命名空间是为变量和函数名称创建保留空间的系统。该系统并不总是有效，但您仍然可以通过写出要使用的名称的完整路径来绕过名称冲突。

通过在 Visual Studio 的解决方案资源管理器中展开 Assembly-CSharp 项目的“引用”选项卡，您可以阅读与 Unity 项目一起包含的命名空间的长列表。

![](img/c2d973d966e3bd0374c67db0671bafd0_152_0.png)

Unity 生成的新 MonoBehaviour 脚本中仅包含其中少数几个。仅 .NET 框架就包含从网络到文件系统、从诊断到安全等数十种工具。Unity 还包括从精灵寻路和地形到车辆物理、照明和粒子等工具。

将类限定为单一用途意味着在选择用于完成任务的工具时需要谨慎。可用工具被分为不同的类别，以避免包含不相关的代码。

## 4.5.3 我们所学到的

知道在哪里查找这些函数，只有凭借调查直觉才能做到。通常，在互联网上快速搜索可以提供一些线索，告诉您需要搜索哪个函数才能完成特定任务。

不同的库为我们提供系统，帮助我们向类添加额外功能。默认情况下，我们获得一组丰富的工具来构建游戏。还可以编写自己的 DLL 来为游戏创建库。这可能允许您添加平台特定的函数，以加速内置 Unity 3D 工具或引擎无法实现的游戏的各个方面。

作为一个整体，.NET 框架拥有多个命名空间，用于划分不同的工具集。

## 4.6 函数

要跟进学习，请打开 Functions_Scene 和相应的 Functions.cs 脚本。函数（有时称为方法）包含可以处理数据的语句。这些语句可以处理数据，也可以不处理。方法可以被其他语句访问。此操作称为调用函数或进行函数调用。在本章中，我们涉及了 Start()，但我们尚未弄清楚 Start() 函数为什么能工作。





到目前为止，我们已经创建了一个类，并为该类提供了一些存储数据的位置。我们甚至在 Unity 3D 中使用了一些这些变量。然后我们将一些变量暴露给编辑器，以便在检查器面板中操作时进行更新。我们还编写了一个简单的函数来打印一个数字，但我们并没有深入了解它的工作原理，也不明白语法为什么是这个样子。

要为我们的游戏添加有用的行为，我们需要加入逻辑。逻辑需要处理数据，游戏中任何事情的发生都离不开数据处理。为了协调数据和逻辑的这种融合，我们需要编写一些函数。

## 4.6.1 什么是函数？

在第 3 章中，我们讨论了洗发的过程。再次审视函数的概念，是为了更深入地理解 _洗涤_、_冲洗_ 和 _重复_ 这些词。如果你以前从未听说过 _洗涤_ 这个词，那你可能很脏，或者是一台计算机。计算机需要在理解之前对每个词都进行定义。

```
void Wash()
{
}

void Rinse()
{
}

void Repeat()
{
}
```

从表面上看，我们使用上面的代码来定义洗发时使用的三个词。然而，这些定义中都不包含任何操作。它们定义了词或标识符，但当被使用时，什么也不会发生。然而，现在计算机可以毫无问题地执行 `Wash(); Rinse(); Repeat();` 了。

在上一章中，我们在 `DataFields` 中编写了：

```
public void PrintMyNumber()
{
    Debug.Log(myNumber);
}
```

`PrintMyNumber()` 是一个简单的函数。既然我们现在可以编写用于 Unity 3D 的函数了，让我们开始进行真正的编码。

**注意：** 函数在不同的编程语言中可能看起来不同，但其工作原理大体相同。常见的模式是接收数据并使用逻辑来操作这些数据。函数也可能被称作其他名称，例如，方法。

主要差异来自语言使用语法的不同方式。语法基本上是指空格或制表符、运算符或关键字的使用。归根结底，你所做的就是告诉编译器如何将你的指令转换为计算机可解释的命令。

变量和函数构成了编程的主体。你想要记住的任何数据都存储在变量中。变量由你的函数来操作。通常，当你将变量和函数组合在一起时，你称之为一个类。

在第 3 章中，我们讨论了编写类的一些内容，从声明开始，以及构成函数体的大括号。函数的编写方式类似。

我们从声明 `void MyFunction` 开始；然后添加圆括号 `( )` 和花括号 `{ }`，提示我们稍后可能会填充这里，也可能不会。第一对圆括号 `( )` 不一定总是需要添加任何内容。然而，花括号 `{ }`，即函数体，需要添加代码，函数才能有任何用途。

编写新函数时，最好在继续其他任务之前先填充完整的函数结构。这样可以让编译器安心，如果你将函数留在 `void MyFunction` 的形式中，然后转而编写另一个函数，编译器就会困惑你打算做什么。

集成开发环境（在这里是 Visual Studio）会不断读取和解释你所编写的内容，有点像文字处理器中的拼写检查器。当它遇到没有明确形式的语句时，例如变量、函数或类定义，它对你所编写代码的解释会引发警告或错误。Visual Studio 可能看起来有点挑剔，但它正在尽力提供帮助。

## 4.6.2 Unity 3D 入口点

Unity 3D 开发人员为我们提供了 MonoBehaviour，这是一个类，它授予我们的 C# 类直接访问 Unity 3D 游戏场景内部工作机制的权限。MonoBehaviour 类是 Unity 3D 中可用的每个函数和数据类型的集合。我们将在后续教程中学习如何使用 Unity 3D 的这些部分。

注意：了解 Unity 3D 的具体内容时，也需要知道，这些特定于 Unity 3D 的课程可以应用于其他开发环境。当你将 C# 与 Windows 或 OSX 一起使用时，你将能够为 Unity 3D 以外的软件编写其他操作系统的应用程序。

将 MonoBehaviour 视为一组与 Unity 3D 通信的工具。其他系统有不同的工具集，用于为其他目的制作应用程序。阅读本书并学习如何与 Unity 3D 通信后，学习如何使用其他系统应该会容易得多。

在处理大多数其他 C# 应用程序时，你需要使用 `Main()` 作为 C# 应用程序的起点。这与许多其他使用 C++ 和 C 的开发环境类似。

当 Unity 3D 创建一个类时，它会自动将 `void Start()` 和 `void Update()` 添加到类的主体中。这两个函数称为入口点。基本上，基础 MonoBehaviour 类包含几个函数，其中包括 `Start()` 和 `Update()`，它们根据游戏运行时发生的事件被调用。

使用 MonoBehaviour 时，还会自动调用其他函数：`Awake()`、`OnEnable()`、`Start()`、`OnApplicationPause()`、`Update()`、`FixedUpdate()` 和 `LateUpdate()`；当对象被创建且游戏运行时，通常会调用这些函数。

当对象被销毁时，会调用 `OnDestroy()`。还有各种可以调用的渲染函数，但我们不需要在这里逐一介绍。

为了更好地理解游戏每一帧中发生的事情，最好将游戏想象成有点像电影。在游戏开始时，当玩家按下 Start 时，场景中每个基于 MonoBehaviour 脚本的角色都会调用其 `Start()` 函数。

调用函数基本上就是执行函数声明后面花括号内的代码行。在第一帧结束之前，场景中每个脚本的 `Update()` 函数会以无特定顺序被调用。

在下一帧开始时，如果场景中没有新脚本，则不会调用 `Start()` 函数。从那时起，只会调用 `Update()` 函数。只有当新脚本被引入场景时，才会对场景中新的脚本调用 `Start()` 函数。如果 `Start()` 函数中没有代码，或者脚本中没有 `Start()` 函数，那么什么也不会发生。

为了从每一帧中发生的事情中获益，你需要将代码放入 `Update()` 函数中。当类首次引入游戏世界时，你需要将代码添加到 `Start()` 函数中。还有几个其他入口点我们将使用。你可以根据需要使用它们。需要知道的是，如果没有这些入口点，你的类将独立运行。

函数都有特定的名称或标识符。到目前为止，我们已经看到了 Start() 和 Update()，但本书中我们将使用更多函数。我们将使用的第一个函数是 Log()，它是 Debug 类中找到的一个函数。我们稍后将回到如何使用这个函数，但首先我们将演示如何使用它。

如果 Debug 是一个类，这意味着 Log() 是 Debug 的成员。点运算符允许我们访问 Debug 类中找到的 Log() 函数。

```
Debug.Log("Start");
```

在 Start() 函数中添加 Debug.Log("Start");，如上面的示例所示。当游戏开始时，类将执行 Start() 函数内的代码。这意味着 Debug.Log("Start"); 语句被执行。

继续在 Functions_Scene 中，单击播放按钮，然后单击控制台面板将其置于顶部。你应该在控制台面板中看到以下文本行。

![](img/c2d973d966e3bd0374c67db0671bafd0_155_0.png)

前几行显示 Start，后跟 UnityEngine.Debug.Log(Object)，这是预期的结果。如果不是，请再次检查几个不同的地方。首先检查你编写的代码行是否以分号 (;) 结尾，并且没有留空。接下来，确保你在单词周围使用了引号："Start"。

然后，检查拼写和大小写是否正确：Debug 和 Log。还要确保你没有忘记 Debug 和 Log 之间的点运算符 (.)。标点符号非常重要。缺少其中任何一项都会改变代码的结果。语法对编程很重要。缺少一个细节就会让一切都出错。

这里发生了一些重要的事情，尽管目前省略了许多细节。到本章结束时，一切应该都会变得清晰。

## 4.6.3 编写函数

函数由声明和函数体组成。一些程序员喜欢将这些称为方法，但不论术语如何，函数基本上是一组语句的容器。让我们继续使用第 4 章资源目录中的 Functions.cs 脚本。

```
/*
 * function declaration   parameters
 *      |                   |
 *      |                   |
 *      |                   |
 *      |                   |
void MyFunction()
{
    // Function Body
}
```





这是一个名为 MyFunction 的基本函数。我们可以添加其他关键字来修改函数的可见性。我们很快就会遇到的一个常见修饰符是 public。我们将在 4.13 节（关于可访问性）中进一步介绍 public 关键字。

```
public void MyPublicFunction()
{
}
```

public 关键字需要出现在函数的返回类型之前。在这里，它是 void，这意味着该函数不返回任何内容。返回类型是我们将在 6.3.3 节中讨论的另一回事，但函数可以以几种不同的方式充当值。作为参考，返回 int 的函数看起来像这样。任何具有返回类型的函数中，必须始终存在某种 return 语句。

```
public int MyIntFunction()
{
 return 1;
}
```

public 修饰符并非总是必要，除非你需要使此函数可供其他类使用。如果这一点目前说不通，很快就会明白。函数中始终需要的最后一部分是参数列表。将其留空是有效的，但要了解参数列表中的 arg（即参数）长什么样，请继续看下一个示例。

```
public void MyArgFunction(int i)
{
}
```

目前，我们将暂缓使用参数列表，但了解你正在查看的内容很重要，以免以后感到意外。参数列表用于将信息从函数外部传递到函数内部。这就是类之间相互传递信息的方式。

我们一直在使用 Debug 类传递参数。Debug 类的 Log 成员函数接受一个参数。在 Debug.Log("start") 中，"start" 是我们传递给 Log 函数的参数。Debug 类位于 UnityEngine 库中，并通过 using UnityEngine; 语句提供。

随着我们逐步深入，将了解函数的所有这些不同部分如何协同工作。函数功能多样但需要设置。幸运的是，代码可以一行一行地轻松构建。值得注意的是，很少有人能在测试之前一次编写超过几行代码。

要使用函数，只需输入标识符，后跟其参数列表即可。

```
void SimpleFunction()
{
 Debug.Log("Simple function called.");
}
```

```
// Update is called once per frame
void Update ()
{
 SimpleFunction();
}
```

SimpleFunction() 在类中的位置不影响其调用方式。就论证而言，只要在类作用域中声明过，我们就可以在类中的任何位置使用 SimpleFunction()。

要使函数工作，我们需要给它一些指令。如果我们声明一个 int a 并将其设置为 0，我们就有了一些初始数据。在名为 SetAtoThree() 的函数中，我们将 a 设置为 3。如果我们在 Start() 函数中调用 CheckOnA()，我们将得到 0，即开始时设置的值。然后调用 SetAtoThree() 函数，它将 a 设置为 3，因此当 a 再次被记录时，其新输出为 3。

![](img/c2d973d966e3bd0374c67db0671bafd0_157_0.png)

## 4.6.4 关于空白符和制表符的更多内容

制表符用于分隔函数的内容。到目前为止，我们看到的每个函数都使用单个制表符将其内容向右缩进。

```
120 ... void MoreTabs()
121 ... {
122 ... ... //tabbed-over-once!
123 ... ... int i = 0;
124 ... ... //while statement tabbed-over as well
125 ... ... while (i < 10)
126 ... ... {
127 ... ... ... ... //tabbed over even more
128 ... ... ... Debug.Log(i);
129 ... ... ... i++;
130 ... ... }
131 ... }
```

函数的内容缩进一次。函数内 while 语句的内容缩进两次，如更多空格所示。这种表示有助于澄清 while 语句的内容与函数其余部分的执行方式不同。

为了帮助理解计算机如何读取前面的代码片段，我们将逐行执行代码。这模拟了函数被调用时的运行方式。当然，计算机执行速度非常快，但我们有必要了解计算机正在以比我们能理解的快得多（数百万甚至数十亿倍）的速度执行什么操作。

> 注意：请暂时想象你的中央处理器（CPU）是由每秒旋转超过 20 亿次的齿轮组成的。2.4 GHz 表示每秒 2,400,000,000 个周期。一个周期是芯片上硅中每个晶体管的更新，每秒钟有超过 20 亿个电子脉冲穿过硅，根据你的指令开启和关闭各种晶体管。当然，并非所有更新都专门用于你的游戏；许多周期被运行 Unity 3D 的操作系统占用，因此性能并不总是如预期。

编译器会识别第一行 void MoreTabs()，并用其来定位要执行的代码。函数启动后，代码内容从第一条语句开始。在这里，我们到达 // tabbed over once!，这是一条注释，会被忽略。

接下来我们到达 int i = 0;，这是一个声明并赋值给名为 i 的变量的语句，i 是常用于整数的标识符。此声明告诉计算机在内存中为整数值创建一个小空间，并且我们将使用 i 来定位该数据。

在变量声明之后，我们遇到另一条也会被计算机忽略的注释。注释后面是 while (i < 10) 代码行，它在内存中为某些操作打开另一个空间。这也会与 `i` 变量建立连接，以检查 `while` 语句是否会执行。如果 `i` 的值小于 10，则将执行后续（花括号）中的语句；否则，while 语句的内容将被忽略。

计算机找到的另一个重要字符是左花括号 (`{`)，它告诉计算机识别一个新的执行上下文。计算机将读取并执行 while 语句中的每一行，直到找到右花括号 (`}`)。在这个新上下文中，我们将返回到第一个花括号，直到 while 语句的条件为 false。

因为 `i` 小于 10，所以 while 语句的条件为 `true`，因此我们将继续执行 while 语句的第一行。在这里，这是一条会被忽略的注释。接下来是一个 `Debug.Log()` 函数，它也与 `i` 变量相关联。因此，这一行将 `i` 中存储的值打印到控制台。值打印到控制台后，计算机移到下一行。

`i++;` 语句告诉计算机查看 `i` 的内容，向该值加 1，并将新值重新赋给 `i`。这意味着 `i` 的新值为 1，因为我们从 0 开始。一旦计算机到达右花括号，我们就跳回 while 语句的顶部。

花括号中的内容将重复，直到 `i` 的值达到 10；一旦迭代返回 11，while 语句的条件将从 `true` 变为 `false`。因为 11 不小于 10，花括号之间的语句将不会被读取。因此，while 语句中的代码将被跳过。一旦计算机到达 `MoreTabs()` 的右花括号，计算机将停止运行该函数。

计算机只会执行它被告知的操作，绝不多做。编译器使用非常明确的规则运行，并坚定地遵守这些规则。因此，任何你可能归因于 bug 的奇怪行为，都应指向你编写代码的方式。在许多情况下，微小的语法错误会导致计算机无法解释的错误。

很大程度上取决于你，以确保你的所有代码都符合计算机能够理解的格式。用英语写作时，你倾注于文字中的大量情感和思想可能会被每位读者以不同方式解读。对于计算机来说，解释你的代码只有一种方式，所以它要么工作，要么不工作。

## 4.6.5 我们学到了什么

函数声明有点像类声明。函数是处理变量逻辑的主体。变量如何进入和退出函数将在 6.18 节中介绍。处理此问题有许多不同的方法，但我们必须逐一处理。

请自行尝试像下面这样的函数：

```
void ATimesA()
{
    a = a * a;
}
```

你可能希望将 int a 设置为 0 或 1 以外的值，以便从中得到有趣的结果。以后，我们将能够看到如何使用逻辑和循环使函数更强大。

## 4.7 运算顺序：何时计算什么

变量和函数协同工作，使你的类作为游戏的一部分运行。例如，我们将使用一些简单的数学来在空间中移动对象。为了正确使用数字，我们需要非常具体。请记住，计算机只会执行它被告知的操作，绝不多做。

只有在包含该代码的函数被调用时，代码才会执行。如果函数从未被调用，则函数中的任何内容都不会运行。一旦函数被调用，操作将从顶部开始评估代码，并逐行向下执行到函数末尾。





```
int a = 1;
Debug.Log(a); // 1
a = a + 3;
Debug.Log(a); // 4
a = a * 7;
Debug.Log(a); // 28
```

目前为止我们一直使用的顺序是按行号。当代码被求值时，每一行从上到下依次处理，然后依次向下。在下面的示例中，我们从一个整数变量开始，执行简单的数学运算并打印结果。

如你所料，第一行打印 1，接着是 4，然后是 28。这是一种相当冗长的方法来得到最终结果。但是，如果我们尝试将其缩短为一行，事情就会变得有点奇怪，因为数学运算符的工作顺序与我们刚才使用的不同。

```
int b = 1 + 3 * 7;
Debug.Log(b); // 22
```

像本示例这样将代码缩短为一行后，我们得到一个不同的结果，22，这意味着 3 和 7 先被相乘，然后 1 被相加。数学运算符在求值时具有优先级，遵循优先级顺序。乘法和除法运算符的优先级高于加法和减法。

在求值 `int a` 时，C# 首先查看数学运算符，然后按以下顺序进行数学运算。因为 `*` 比 `+` 更重要，所以先计算 3 * 7，将该行变为 `1 + 21`；然后，求值 `+` 两侧的剩余数字，最终将 a 赋值为 22，并将其打印到控制台输出。

我们将观察其他行为，并学习如何控制数学的求值方式。本节可能不那么激动人心，但将本节作为参考是值得的。当你的计算开始出现意外结果时，通常是因为运算顺序起作用，并以不同于你预期的方式对数字进行求值。

## 4.7.1 求值数字

变量的计算称为求值。如前所述，在 Unity 3D 编辑器中添加到场景的每个对象在首次创建时都会自动添加多个组件。要使用这些组件，你只需在代码中使用它们的名称。我们将使用的第一个组件是 transform 属性。Transform 包含对象的位置、旋转和缩放。当你在场景中选择对象并移动它时，可以看到这些属性是如何变化的。

你也可以使用 Inspector 面板输入数字，甚至可以单击变量名称并像滑块一样向左或向右拖动来修改字段中的数据。使用代码移动对象的工作方式与在 Inspector 面板中输入值类似。对象的位置存储为三个名为 `Vector3` 的 float 值。

C# 中的运算符是执行代码中所有工作的工具。我们将讨论的第一组运算符是算术运算符。

### 4.7.1.1 数学

+ - / * and %

+ 和 - 大致按你预期的方式工作：1 + 3 = 4 和 1 - 3 = -2；这并不令人意外。除法使用 /，将第一个数字放在第二个数字之上。然而，在深入探讨之前，有必要先理清数字类型。

```
Debug.Log(10 / 3);
Debug.Log(10f / 3f);
Debug.Log(10.0 / 3.0);
```

上面的第一行是 10/3，可能不会返回你期望的结果。编写不带小数的数字会告诉编译器你使用的是整数，这将给出整数结果。因此，结果仅为 3，剩余的三分之一被舍去，因为它被向下舍入。第二行在数字后带有 f，表示我们想要 float 值。第三行没有 f，表示 double 值。它的位数是 float 的两倍。

![](img/c2d973d966e3bd0374c67db0671bafd0_160_0.png)

这里的结果显示小数点后尾随 3 的数量不同。我们在 4.4.1.2 节中提到过有不同类型的数字。这里是一个真正意味着什么的示例。整数是没有任何小数值的整数。float 是数字中只有 7 位的小数类型；double 大得多，数字总共有 15 位。

![](img/c2d973d966e3bd0374c67db0671bafd0_160_1.png)

用更大的数字再次做这个实验，揭示了我们的数字有一些限制。

![](img/c2d973d966e3bd0374c67db0671bafd0_160_2.png)

与整数一样，大的 double 和 float 也只有有限的小数出现位置。double 的数字一开始就很大，但我们本应在数字后看到比小数显示的更多的 3。它们去哪了？请记住，*应该*有无限多个尾随 3，但计算机不擅长处理无限数字。

注意：没有特殊软件的计算机无法处理位数无限的数字。为了显示更大的数字，计算机使用科学计数法，例如 E+15，以指示从小数点开始的有效数字位置。特别是，游戏很少需要处理如此大的数字。并且为了保持进程运行快速，数字是受限的。

专门用于处理特别巨大数字的软件应用程序往往运行得更慢，因为它们需要在相同的限制下运行，但会对数字的第一部分执行操作，然后对数字的第二半部分执行另一项操作。如果数字更大，此过程可以重复必要的次数。科学计算经常这样做，并且它们有特殊的数字类型来补偿。还有一些其他数字类型，以及不是数字的其他数据类型。我们将把其他数据类型留到以后（5.3.4 节）。我们在这里处理的运算符主要用于数字。

接下来是乘法运算符 (*)。适用于除法运算符的所有限制也适用于乘法运算符。这里需要考虑的一个重要点是，乘法在技术上比除法更快。因此，在想要执行 1000/4 的情况下，如果使用 1000 * 0.25，计算机会更快。

这种差异是计算机硬件设计的结果。老实说，现代 CPU 比过去快得多，因此使用 / 与 * 通常不会有明显的区别。老派程序员可能会持不同意见，但今天我们不需要担心这个技术细节，尽管我感觉每个受过古典训练的程序员现在都想挖出我的眼睛。

最后是 %，在编程中称为模运算（modulo），而不是你可能猜测的百分号（percent）。这个运算符用于有时被称为时钟数学的东西。模拟时钟周围有 12 个小时。因此，时钟的小时可以被视为 %12，或者程序员可能会说的模十二。

要使用此运算符，请考虑在 12 小时时钟上数 13 个小时并想知道第 13 个小时时钟指针会在哪里时会发生什么。可以使用以下术语计算：13%12；该操作计算后产生值 1。模运算在操作中观察起来远比描述它容易。

下面代码的输出会反复从 0 重复到 11。时钟不是从 0 开始的，但计算机是。因此，尽管 i 没有被重置并继续增加其值。在每次更新中，i 不会被重置为 0，而是继续递增，直到你停止游戏。程序员会说 "int i mod twelve" 来描述这里显示的 1%12。

```
// Update is called once per frame
int mod = 1;
void Update ()
{
    int mod12 = mod % 12;
    Debug.Log(mod + " mod 12 = " + mod12);
    mod++;
}
```

程序员对词汇和语法很讲究，因此最好理解如何像程序员一样思考和交谈。程序员通常会假设你已经知道这样的事情，但详细阐述这个话题是有价值的。然而，编译器并不都以相同的方式思考。因此，如果你好奇并且觉得将来想学习其他编程语言，你可能会发现其他语言的行为会有所不同。





## 4.7.1.2 运算符求值

如前所述，对于 1 + 3 * 7，您可能会得到不同的结果，具体取决于您对数字求值的顺序。为了防止对计算产生任何人为误解，您可以将前面的数字减少为 4 * 7 或 1 + 21。为了明确我们的意图，我们可以使用括号。

为了获得控制权，我们使用开括号和闭括号来改变求值顺序。例如，我们可以这样做：1 - 2 - (3 + 4)，它变成 1 - 2 - 7，结果完全不同：-1 - 7 得出 -8。对运算顺序的简单改变在求值时可能会导致完全不同的数字。一旦你开始射击僵尸并造成伤害，这种事情就变得更加重要。有些怪物可能皮肤更厚，你会希望根据他被击中的位置，按特定数量减少造成的伤害。

## 4.7.1.2.1 基本示例

如前所述，1 + 3 * 7 将得到 22。我们可以使用冗长的版本，先从 a 开始，然后加 1，再加 3，然后乘以 7 得到 24。有一种更简单的方法。

```
int c = (1 + 3) * 7;
Debug.Log(c);
```

通过用括号括起一对数字，我们可以告诉编译器在乘法之前先求值括号内的那对数字。这将得到 28，与相同数学的冗长版本一样。为了详细说明，我们可以在数学中再添加一个步骤，以看到更有趣的结果。

```
int d = 1 + 3 * 7 + 9;
Debug.Log(d);
```

上述代码将在控制台面板中打印 31。我们可以通过将 7 + 9 用括号括起来，将结果更改为 49，如下所示。

```
int e = 1 + 3 * (7 + 9);
Debug.Log(e);
```

编译器在计算其余数学之前先计算 7 + 9。括号优先于乘法，无论它们出现在哪里。括号出现在数字的开头或结尾都无关紧要：括号首先被计算。

添加另一组括号也可以改变计算顺序。括号中的括号告诉计算机先从最内层的一对开始，然后再继续。例如，(11 * ((9 * 3) * 2)) 从 9 * 3 开始；这变成 (11 * ((27) * 2)，然后得到 27 * 2，变成 (11 * (54))；11 * 54 变成 594。通过将括号的位置移动到不同的数字，可以改变这种顺序。试试看！

```
int f = (11 * ((9 * 3) * 2));
Debug.Log(f);
```

此时，您需要非常小心括号的位置。每个左括号都需要一个对应的右括号。如果缺少一个，Unity 3D 会提醒您。了解应该使用哪种数学以及何时使用非常重要。

在这种情况下，括号封装了整个表达式，它们的存在是多余的。去掉第一个和最后一个括号不会对最终结果产生任何影响。这对大多数操作都成立，但为了清晰起见，了解它们确实是可选的很有用。为了明确这一点，我们可以向操作添加任意数量的额外括号，结果不会有其他影响，尽管看起来可能有点奇怪。

```
int g = (((11 * ((9 * 3) * 2))));
Debug.Log(g);
```

为了使事情更清晰，我们可以通过设置不同的变量来重新排列这个表达式，使其更易读。对于每组操作，我们可以创建一个新变量。操作从第一个变量开始；然后，在值存储后，该值会传递到下一次使用时。请记住，变量在创建之前不能使用。

```
int h = 9 * 3;
int i = h * 2;
int j = i * 11;
Debug.Log(j);
```

在这个示例中，我们为数学操作的每个部分创建了不同的变量。首先，我们创建了一个 9 * 3 变量并赋值给 h。之后，我们将 h 乘以 2 并赋值给 i。最后，我们将 i 乘以 11 并将该结果赋值给 j。要查看结果，我们打印出 j 以得到 594，与我们开始时的那个冗长且相当晦涩的操作结果相同。这个示例展示了使用变量使代码更易读的简单方法。

这似乎让我们回到了本节开始时的起点。老实说，两种方法都完全有效。选择哪种系统完全取决于您觉得哪种更容易理解。

我们应该从中汲取的是行被读取的顺序。操作从顶部开始，逐行向下直到函数底部。当变量被赋予新值时，它们会被保留，直到被重新赋值。

需要注意的是，创建多个变量意味着要求计算机在内存中使用更多空间。此时，我们谈论的是非常少量的内存。受过古典训练的程序员在阅读这段代码后可能会想要修复它，然后将其转换为单行。老实说，它确实占用更多空间，而且不仅仅是视觉上的。

在开始一组新操作时，有时使用更详细的指令集（使用更多变量）会有所帮助。当您更确定代码按预期运行时，可以花时间减少所需的行数并进行一些优化。先让事情运行起来，稍后再清理，这没有任何问题。

## 4.7.2 我们学到了什么

因此，您已了解变量并学习了函数，这是制作游戏所需的编程两大组成部分。指令将允许您的代码与 Unity 3D 通信，并为您的变量和函数赋予意义。

我们正在使用 C# 和 .NET，这是一个面向对象的编程环境。我们刚刚了解到，对象是构成您不同 C# 类的所有小信息片段。当我们写完一些代码后，Unity 3D 会自动为您的游戏解释代码。

此时，我们对代码的样子以及代码编写的不同部分有了相当扎实的基础掌握。我们尚未在函数中使用任何逻辑，但我们应该能够阅读代码并知道函数中包含什么和不包含什么。

作为复习，创建几个其他类并熟悉启动新项目、创建类以及将它们添加到 Unity 3D 场景中的对象的过程是个好主意。一旦您在 Unity 3D 中熟悉创建和使用新类，就可以继续前进了。

## 4.8 作用域：初探

封装是指数据可以从哪里访问的术语。可访问性的程度称为作用域。变量对您的逻辑的可见性取决于它出现的位置。

封装可以隐藏或更改语句、函数和类之间数据的可访问性。另一种思考方式是按需要知道的基础保留数据。这种不可见性旨在出于几个原因。一个原因是减少重用变量名的可能性。

```
// Use this for initialization
void Start ()
{
    for (int i = 0; i < 10; i++)
    {
        Debug.Log(i);
    }
}
```

## 4.8.1 类作用域

为了更好地了解作用域和封装如何协同工作，请在第 4 章 Unity 项目中打开 Scope_Scene。附加到 Scope GameObject 上的是 Scope 脚本。当场景运行时，附加到 Scope GameObject 上的代码将正常运行。

```
// Use this for initialization
void Start ()
{
    for (int i = 0; i < 10; i++)
    {
        Debug.Log(i);
    }
}
```

MyInt 变量存在于类作用域级别。MyInt 可以在类作用域中存在的任何函数中使用。您正在查看的示例代码将产生以下控制台输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_164_0.png)

Start() 和 Update() 都存在于类作用域中，因此两者都可以看到 MyInt 变量。因此，以下代码将向控制台发送一个 1。Start() 和 Update() 函数都将继续向控制台窗口发送 1。





int myInt = 1;

void Start ()
{
    Debug.Log(myInt);
}

void Update ()
{
    Debug.Log(myInt);
}

在类作用域中放置变量对其使用位置影响不大。上面的代码可以轻松重新排列。下面的代码将与上面的代码表现相同。

```
void Start ()
{
    Debug.Log(myInt);
}

void Update ()
{
    Debug.Log(myInt);
}

int myInt = 1;
```

函数和变量的行为方式相同，无论它们在类中出现的位置如何。但是，类作用域很容易被同名的其他变量覆盖。这称为变量碰撞，你应该了解其影响，如第 7.4 节所述。

```
int myInt = 2;
Debug.Log(myInt);
```

![](img/c2d973d966e3bd0374c67db0671bafd0_165_0.png)

如果在多个位置声明同名变量，它将被我们变量的最新版本覆盖。如果在场景中运行此脚本，控制台将输出 2，因为打印函数调用之前的那一行。

变量之间可能会相互碰撞，这会带来问题。避免此问题的最佳方法是为变量起好名字。如果我们尝试同时使用 myInt 的两个版本，会发生什么？

```
Debug.Log(myInt);
int myInt = 2; // stomps on class scoped myInt
Debug.Log(myInt);
```

新 myInt 声明所在的作用域会抹除在类作用域中定义的 myInt 的存在。此类声明的结果将是一个错误："在声明之前不能使用局部变量 myInt。" 你可能期望第一个打印函数输出类作用域版本的 myInt，但事实并非如此。

即使在函数中重用名称并定义新变量，在类作用域中命名的变量仍然存在。单词 "this" 是一个关键字。如果 "this" 在变量之前，C# 将理解为使用类作用域中命名的变量，而不是函数作用域中命名的变量。

```
Debug.Log(this.myInt);
int myInt = 2; // stomps on class scoped myInt
Debug.Log(myInt);
```

通过在类的 Start() 函数内创建一个 myInt，你实际上隐藏了函数中的类作用域 myInt。虽然可以通过 this.myInt 访问它，但函数中函数作用域版本的 myInt 优先级更高。

此示例还应强调，变量只能在初始化后才能使用。最好避免这种情况，因此最好记住你使用过的变量名，以免再次使用。

具体来说，函数从第一个左花括号（{）开始，一次计算一行，从上到下，直到遇到右花括号（}）。如果在声明变量之前在语句中使用变量，将发生错误。

```
int myInt = 1;
float myInt = 1; //nope.
```

可能显而易见但值得提及的是，你不能重用变量名。即使第二个变量是不同的类型，MonoDevelop 也会报出以下错误来说明我们的错误。

在函数内创建变量的另一个影响是，另一个函数无法看到正在发生的事情。在以下代码中，我们在 Start() 函数中声明了一个 StartInt。之后，我们尝试在 Update() 函数中再次使用它，这会导致错误。

```
void Start ()
{
    int declaredInStart = 1;
    Debug.Log(declaredInStart);
}
```

```
void Update ()
{
    Debug.Log(declaredInStart);
}
```

C# 告诉我们，不能在声明变量之前使用它。当然，我们确实声明过一次，但那是在另一个函数中。Update() 函数无法查看 Start() 函数内部以找到在 Start() 函数中声明的 declaredInStart 变量。

一旦你开始编写自己的函数，就必须牢记这一点。处理变量声明有两种常见方法。第一种是将所有变量放在函数顶部。

这样可以确保你可能需要使用的所有内容在需要之前都已声明。第二种方法是在需要变量之前立即声明它。

```
int firstInt = 100;
int secondInt = 200;
Debug.Log(firstInt);
Debug.Log(secondInt);
```

在这种情况下，我们在函数内部非常明确可能使用哪些变量。对于短函数，这有时更容易处理。你可以轻松地对变量进行排序并在一个位置更改它们的值。检查是否意外重用变量名也更容易。

```
int thirdInt = 300;
Debug.Log(thirdInt);
int fourthInt = 400;
Debug.Log(fourthInt);
```

在这种情况下，我们只在创建变量后才使用它。编写长函数时，你可能会发现第二种方法更清晰，因为你可以将变量与将使用它们的逻辑和函数放在一起。

这是代码风格的一个小示例。阅读他人代码时，你需要弄清楚他们的思路。在某些情况下，最好尝试匹配现有代码的风格。但是，当你自己编写所有内容时，最好坚持自己的风格并决定如何安排代码。

如果在类作用域中声明变量，类内的所有函数都可以看到并访问该变量。一旦进入函数，任何新声明的变量仅对该函数可见。某些语句也可以声明变量，这些变量仅在声明它们的语句内可见。一旦我们了解更多语句，就会看到它们的工作原理，但到那时我们需要牢记作用域。

## 4.8.2 函数作用域

变量的生命通常很短暂。有些变量只存在几行代码。变量可能仅在函数开始时存在，并在函数结束时消失。类作用域中的变量存在的时间与类存在的时间一样长。变量的生命周期取决于它在哪里创建。

在之前的练习中，我们专注于声明变量并在 Unity 3D 的 Inspector 面板中显示它们。然后我们观察了变量需要在何时声明才能在不出现任何错误的情况下使用。变量的位置和 public 关键字对于将变量暴露给 Unity 3D 编辑器是必要的。

public 关键字只能在类作用域中使用。这被称为类作用域，因为变量对类中找到的所有函数都可见。将变量设为 public 意味着任何可以看到此类的其他类也可以访问该变量。我们稍后将详细介绍这意味着什么以及如何使用它。

```
void SomeFunction()
{
   public int fifthInt;
}
```

在函数中添加 public int 会产生错误。不允许从函数内部将变量提升到类作用域。Visual Studio 不会给你最有信息量的错误消息，但 Unity 会给你不同的消息。`Unexpected symbol "public";` 原因是函数内的变量不能在函数外部访问。

![](img/c2d973d966e3bd0374c67db0671bafd0_168_0.png)

C# 中有系统可以使函数内的数据可访问，但使用关键字 `public` 并非如此。我们将在第 6.1 节中了解如何实现这一点。在函数内声明的变量仅在函数使用时存在。在类中声明的函数也是类作用域的一部分，并且与类作用域级别声明的变量处于同一级别。如果类中的函数前面有 `public` 关键字，则可以通过名称访问它，就像变量一样。没有 `public` 关键字，函数将保持隐藏。我们将在第 6.3.2 节中使用 `public` 函数，但重要的是要知道，函数可以像变量一样公开可用。

引用本章创建的 Scope 脚本，我们将使用 Unity 3D 程序员提供给我们的函数。代码中变量的位置会改变它可以从哪里看到以及如何使用。

如前所述，限制任何变量的可访问性称为封装。花括号 {} 和圆括号 () 有特定的上下文。这个上下文可以将其内容对代码的其他部分隐藏。这意味着 `Start()` 可以有一个 myInt 值，如果你在 `Update()` 中使用不同的 myInt，它不会受到 `Start()` 中 myInt 的影响。

![](img/c2d973d966e3bd0374c67db0671bafd0_168_1.png)

如果查看上图，我们可以可视化作用域是如何划分的。外部框表示谁可以看到 `ClassInt`。在 `Start()` 函数中，我们有一个仅存在于 `Start()` 函数内的 `StartInt`。`UpdateInt` 也是如此，仅存在于 `Update()` 函数中。这意味着 `Start()` 可以使用 `ClassInt` 和 `StartInt`，但不能使用 `UpdateInt`。同样，`Update()` 可以看到 `ClassInt` 和 `UpdateInt`，但不能看到 `StartInt`。

下图中的框表示不同级别的作用域。

![](img/c2d973d966e3bd0374c67db0671bafd0_168_2.png)





在 Start() 函数中有一个 while 循环。while() 循环可以同时使用 ClassInt 和 myInt。接下来的 Update() 函数可以看到 ClassInt 但看不到 myInt，myInt 存在于 Start() 函数中。变量 ClassInt 在类作用域中声明，而 myInt 变量仅在 Start() 函数的作用域内声明，在 Start() 函数之外不可访问。

### 4.8.3 空作用域

空作用域比较晦涩，不常用，但值得一提。花括号用于封装代码，我们已经观察到类和函数中大量的这种用法。然而，一对花括号可以在没有特定原因的情况下封装代码。

```
void BlankScope()
{
    int a = 0;
    {
        int b;
        Debug.Log(a);
    }
    Debug.Log(b);
}
```

在上面的代码中，我们有一个名为 BlankScope 的函数，但还有一对花括号，其中声明了 int b;。这被称为空作用域。Debug.Log(b); 无法在空作用域之外看到 int b。在处理特别棘手的代码可能需要一定隔离的情况下，这确实有帮助。

```
{
    int b = 0;
    Debug.Log(b);
}
{
    int b = 1;
    Debug.Log(b);
}
```

使用空作用域，你可以声明与代码中其他地方已使用的标识符相同的变量。如果你正在测试不同的算法，可能希望使用空作用域来隔离不同的想法。如果你使用空作用域，还可以折叠由花括号括起来的代码。

```
{
    Debug.Log("blank scope...");
}// put a label of what the code is doing here.
```

一个巧妙的技巧是在花括号底部放置一个注释。

![](img/c2d973d966e3bd0374c67db0671bafd0_170_0.png)

在底部添加注释后，当代码被折叠时，它会有一个标题，以便你识别代码的功能。组织代码是在大量实践之后才会掌握的事情。最终，你会想出自己的方案来帮助保持代码的组织性。关于如何组织代码，没有提出任何建议。已介绍工具和系统，但未推荐任何风格。具体风格留给你自己做决定。

### 4.8.4 我们学到了什么

封装描述了定义变量作用域的系统。根据变量声明的位置，变量的作用域会发生变化。封装防止变量在使用时相互重叠。因此，封装允许一个函数独立于另一个函数运行，而无需担心变量名被重复使用。

我们将介绍更多场景，其中作用域成为帮助类相互通信的有用工具。封装和作用域定义了面向对象编程的一个主要原则，理解这一概念对于学习如何编写 C# 很重要。

## 4.9 this

当一个类需要引用自身中的对象时会发生什么？在大多数情况下，类可以使用自己的属性和字段，而不会混淆正在引用哪个变量。例如，我们可以看一个具有以下内容的基本类。

```
int someInt = 0;
void AssignInt(int i)
{
    someInt = i;
}
```

在这里，someInt 在类作用域中定义。我们有一个函数将 someInt 赋值给 i。这种设置没有问题。另一方面，如果将 AssignInt 修改为如下所示：

### 4.9.1 基本示例

在 KeywordThis 场景中，打开 KeywordThis 对象上的 KeywordThis 脚本。查看 AssignInt 函数时，someInt 的赋值没有混淆。当 AssignInt 中的参数名更改为 someInt 时，情况会发生变化。

```
void AssignSomeInt(int someInt)
{
    someInt = someInt;
}
```

AssignSomeInt(int someInt) 函数没有错误，项目可以构建。预期是 someInt 将被分配通过参数传入函数的值。但是，我们得到的结果不同。

```
private void Start()
{
    Debug.Log(someInt); // 0
    AssignSomeInt(3);
    Debug.Log(someInt); // still 0?
}
```

如果在 Start() 函数中使用 this 来为 someInt 赋值，那么在使用函数前后，日志输出都是 0。将鼠标悬停在 AssignSomeInt 函数的赋值上，你会观察到消息 "Assignment made to same variable; did you mean to assign something else?"。要解决这个问题，我们将看一下简单的解决方案。

```
void AssignThisSomeInt(int someInt)
{
    this.someInt = someInt;
}
```

这将传入参数 someInt 的值分配给类作用域的 someInt。这是因为在函数 AssignThisSomeInt 中，我们将参数 someInt 变量赋值给 this.someInt。如果没有关键字 this，函数的局部作用域将覆盖类作用域中 someInt 的使用。

### 4.9.2 何时需要 this

在上面的函数中添加关键字 this 后，我们可以指定正在讨论的 someInt 变量的哪个版本。很容易避免使用 this 关键字的要求。只需使用与类变量不同的唯一参数名，就不需要使用 this 关键字。

如果我们随意使用 this 关键字，不会出现意外行为。

```
void AssignThisInt(int i)
{
    this.someInt = i;
}
```

使用 this 可以帮助使代码更易读。在一个拥有许多不同变量和函数的复杂类中，有时有助于澄清正在赋值的变量是我们正在阅读的函数的局部变量，还是类作用域变量。使用 this，我们可以确定变量被分配给类变量，而不是仅存在于函数中的内容。

涉及到一些晦涩但值得一提的内容是自引用。在某些情况下，对象可能需要将自身作为变量来引用。为此，你需要让对象将自身存储为变量。

```
class ThisThing
{
    ThisThing myThing;
    public void AssignThing()
    {
        myThing = this;
    }
}
```

```
void AssignAThingToItself()
{
    ThisThing thing = new ThisThing();
    thing.AssignThing();
}
```

上面的示例显示了一个名为 `ThisThing` 的类。在其中有一个名为 `myThing` 的变量声明，其类型与自身相同。要将类本身分配给 `myThing` 变量，有一个名为 `AssignThing()` 的函数，该函数的内容将 this 分配给 `myThing`。

函数 `AssignAThingToItself()` 执行代码并创建一个对象，使其将自身分配给 `myThing` 变量。对于某些数据类型，对象需要同时引用自身和类似组件，我们将创建所谓的链表。链表的组成部分之一是能够引用自身，以及它可能链接的其他对象。

我们可能过早地涉足了一些复杂的数据结构，因此暂时搁置更复杂的主题。对象需要以这种方式引用自身的情况并不常见，但 C# 允许这样做。

### 4.9.3 我们学到了什么

总的来说，this 是一个有些笨拙的关键字。使用关键字 `this` 的必要性只在极少数用例中出现。

在命名变量和函数时，最好保持一致的模式。一般来说，许多人在类作用域中使用较长的名称。例如，以下代码根据变量的作用域使用越来越短的变量名称模式：

```
class MyClass
{
    int MyInt;
    void MyFunction(int mInt)
    {
        int m = mInt;
        MyInt = m;
    }
}
```

在整个类的作用域中，int 是 MyInt。在 MyClass 中的函数 MyFunction 内部，参数列表中对 MyFunction 可见的局部变量称为 mInt。在函数内部定义的变量简单称为 m。

使用缩短变量名称等约定有明显的局限性。很容易用完字母并最终得到不明确的变量名称，但这是一个简单的起点。

这绝不是一种常见的实践约定；这是我个人习惯使用的一种约定。这种个人约定是每个人都需要为自己发明的。我期望你能为命名变量找到自己的约定。

C# 的灵活性允许每个人拥有自己编写代码的风格。标识符不是通过代码找到自我表达的唯一场所。通过代码表达自我的另一种方式是决定使用 for-while 还是 do-while 循环。两者都可用于非常相似的任务，但最终决定权留给编写代码的程序员。

出于任何原因，如果你觉得更喜欢一种方法而非另一种，你应该遵循自己的直觉，按喜欢的方式编写。编程是一个创造性过程，编写富有表现力的代码就像任何其他形式的艺术一样是一个过程。

## 4.10 构建游戏——第 2 部分

此前，我们致力于让一个小机器人角色使用点击移动系统移动。Unity 3D 允许我们将多个脚本附加到场景中的 GameObject。附加到游戏对象的其他组件会添加额外的行为。

具有行为的实体是一种概念关系，即实体组件模型。程序员像科学家一样，使用分类来对工作进行分类。领域驱动设计 (DDD)、模型-视图-视图模型 (MVVM) 或组件对象模型 (COM) 等术语是技术。设计模式旨在帮助组织哪些类包含哪些函数以及在哪里存储数据。

大多数游戏引擎（包括 Unity 3D）都遵循实体组件模型，其中场景中的对象附加了各种组件。组件包括声音、粒子效果、3D 模型等。每个组件反过来也可以附加更多组件。武器可以有音效和模型，然后附加到角色上。将工作划分为将组件拆分为多个部分，取决于提出驱动游戏系统的工程师。拆分得太细，你会得到大量具有不同接口和函数的类，这可能会令人困惑。组件和类太少，类会变成大量复杂代码的庞大集合。

何时将类拆分为多个组件等决策只有通过经验才能得出。编写几个不同的游戏后，组件之间的自然界限会变得更加明显。然而，我们还没有编写过一个游戏，所以让我们回到这一点。

如果我们想给角色添加一些射击行为，应该使用右键。之前的练习使用左键告诉角色向鼠标位置移动。大量的弹丸比一个更有趣，因此右键按下应开始在鼠标点处发射一堆弹丸，当我们释放时射击停止。

我们还应该有一些可以射击的目标，因此我们还需要一个系统来弹出可射击的东西。当目标承受足够的命中后，我们会让它们爆炸并消失。这意味着我们需要构建某种目标伤害系统。

### 4.10.1 其他组件

向场景中的实体添加行为层可以更轻松地创建复杂行为。替代方案是创建一个单一脚本来一次性管理场景中的每个实体。让我们避免这种情况，编写一个系统来让我们的小家伙进行一些目标练习。





![](img/c2d973d966e3bd0374c67db0671bafd0_174_0.png)

继续使用 Unity-SampleGame，打开第 4.10 节场景以查看正在发生的事情。该过程始于需要从角色发射投射物。投射物将从 Robo 角色发出，因此脚本应从该处开始。按照逻辑，我们需要一种方法来确定投射物应如何以及何时创建。游戏中的武器通常具有射速，即每分钟创建的投射物数量。

```
// convert RPM to tenthsOfSeconds
float NextShot(float rpm)
{
    // 600 rounds per minute
    // +/- 60 minute
    //________
    //= 10 rounds per second
    float perSecond = rpm / 60;

    // tenths of a second
    // between each round
    //
    // 1 second
    // +/- 10 rounds per second
    //=0.1 seconds

    float tenths = 1 / perSecond;
    return tenths;
}
```

要在 Unity 中使用此功能，我们需要将每分钟发射的子弹数转换为十分之一秒。示例中的转换将假设的 600 rpm 转换为 0.1f 秒，使用一些基本数学。

```
if (Input.GetMouseButton(1) && Time.time > NextTime)
{
    // calculate how soon we can fire the next shot
    NextTime = Time.time + NextShot(RateOfFire);
}
```

在 Update 函数中，我们检查 GetMouseButton(1) 以获取右键。我们使用 NextShot 函数设置 NextTime 以调节武器发射的频率。为了给自己一个要创建的子弹，我们使用 GameObject ProjectileObject 并将场景中 Robo 的一个投射物预制体分配给它。预制体是存储在 Assets 目录中的游戏对象集合。这些是添加了组件的游戏对象，因此可以独立运行。

```
public GameObject ProjectileObject;
public GameObject ProjectileStart;
public AudioClip BlasterShotClip;
```

投射物需要有一个变换来进行实例化。没有起始位置和方向的实例化对象将出现在场景原点。为了为投射物提供 Robo 前方的位置，已添加一个名为“ProjectileStart”的空游戏对象。这将分配给 ProjectileWeapon 脚本。最后是一个 SoundClip，在武器发射时播放。要播放音频，Robo 上附加了 AudioSource 组件，因此音频剪辑有东西可供播放。

![](img/c2d973d966e3bd0374c67db0671bafd0_175_0.png)

现在可以填充 Update() 函数的其余部分。

```
// get the position of the "barrel" of the weapon
Vector3 pos = ProjectileStart.transform.position;
// get the rotation of the "barrel" of the weapon
Quaternion rot = ProjectileStart.transform.rotation;
// create a new projectile with the barrel position
// and rotation.
Instantiate(ProjectileObject, pos, rot);
// make a pew noise
GetComponent<AudioSource>().PlayOneShot(BlasterShotClip);
```

我们从 ProjectileStart 对象获取一个 Vector3 和一个 Quaternion，并将其分配给 Instantiate 函数，该函数使用“原始对象”作为模板来创建新投射物。创建对象后，我们播放“砰！”声音。那么投射物是什么？

### 4.10.2 投射物

投射物具有三个特性。首先，它具有移动速度；其次，它具有生命周期；最后，它具有伤害值。为了确保世界不会被太多从未击中任何东西的子弹填满，我们分配一个数字来在时间限制后终止投射物。

![](img/c2d973d966e3bd0374c67db0671bafd0_176_0.png)

在 Start() 函数中，我们使用生命周期的值来同时获取和设置时间限制。

```
LifeTime = Time.time + LifeTime;
```

这里，想象一下，如果时间是 3，它只是被分配 3 加上当前时间，当前时间可能是游戏进行了 21 秒。通过该数学，生命周期 3 变为当前时间 21 + 生命周期 3。这将生命结束时间设置为 24。因此在 Update 中我们检查以下内容：

```
if (Time.time >= LifeTime)
{
    Destroy(this.gameObject);
}
```

当当前时间超过投射物游戏对象的生命周期时，投射物会销毁自身。速度值用于在创建时设置其初始速度。

```
GetComponent<Rigidbody>().velocity = transform.forward * Speed;
```

实例化投射物时，它会获得一个起始位置和方向。transform.forward 乘以其速度的速度将简单地将投射物向前推。为了使 Unity 中的物理更易于处理，我们关闭附加到投射物游戏对象的刚体上的重力。

![](img/c2d973d966e3bd0374c67db0671bafd0_177_0.png)

诸如插值和碰撞检测等功能被设置为外推和连续推测性，这是 Unity 文档针对快速移动投射物推荐的。这确保了投射物不会在没有碰撞检测的情况下穿过静止对象。如果对象移动得足够快，Update() 函数可能会错过碰撞。我们的投射物还附加了一个多彩的尾迹以增加视觉效果。

![](img/c2d973d966e3bd0374c67db0671bafd0_177_1.png)

### 4.10.3 目标

我们需要有东西可以射击。场景中分布的大红盒子附加了 DamageSystem 脚本。这也有三个值，一个伤害数字，以及两个在被投射物击中时生成的游戏对象。

```
public int Damage;
// Prefabs to instantiate when a hit is recorded
public GameObject ExplosionSmall;
public GameObject ExplosionLarge;
```

记录命中时会实例化第一个爆炸，但目标不会被销毁。目标被销毁时会实例化第二个爆炸。伤害值会被投射物递减。

```
private void OnCollisionEnter(Collision collision)
{
    ProjectileShape other = collision.gameObject.GetComponent<ProjectileShape>();
    if (other != null)
    {
        // make the projectile go away.
        Destroy(other.gameObject);
        Vector3 pos = collision.contacts[0].point;
        Vector3 dir = collision.contacts[0].normal;
        Quaternion rot = Quaternion.LookRotation(dir);

        Damage -= other.Damage;
        if (Damage <= 0)
        {
            Instantiate(ExplosionLarge, pos, rot);
            // make this thing go away.
            Destroy(this.gameObject);
        }
        else
        {
            Instantiate(ExplosionSmall, pos, rot);
        }
    }
}
```

要记录碰撞事件，我们使用 MonoBehaviour OnCollisionEnter 事件委托。要检查与目标碰撞的是什么，我们使用 ProjectileShape other。触摸目标的所有内容都将触发 OnCollisionEnter 委托。通过对任何接触目标使用 GetComponent()，我们可以检查碰撞对象是否是投射物。当碰撞发生在附加了 ProjectileShape 脚本的对象上时，语句 if (other != null) 为真。

我们将目标伤害减少投射物的伤害值，并检查该值是否小于或等于 0。如果不在 0 或以下，我们创建一个小爆炸，否则我们创建一个大爆炸并销毁目标游戏对象。大爆炸和小爆炸是附加了声音源的粒子系统，用于播放爆炸声音。当粒子系统完成时，对象设置为自行销毁。

![](img/c2d973d966e3bd0374c67db0671bafd0_179_0.png)

你可能会问为什么目标不播放声音。音频源组件需要在场景中才能听到音频。如果目标销毁自身，它会带走音频源。音频剪辑永远不会在不存在的对象上播放。

### 4.10.4 我们学到了什么

这里我们有点哲学。心中想着爆炸对象播放爆炸声音，这是否意味着投射物也应该播放爆射声？当前设置由武器播放爆射声，但我们可以轻松更改音频源的责任。要彻底更改事物，我们可以在场景中有一个第三个对象来播放所有声音。声音管理对象可以标记为不销毁，因此这确保了在对象被销毁时所有声音都会播放。

使用非常简单的行为已经完成了相当多的工作。我们依赖 Unity 3D 内置的事件和选项。毕竟 Unity 3D 是一个游戏引擎，因此我们应该利用所有为制作游戏准备的功能。

我们花了一些时间来了解如何将简单的语言特性汇集在一起以创建复杂行为，因此让我们继续了解 C# 的工作原理，以便更多地了解本章刚刚查看的内容。





## 4.11 逻辑与运算符

![](img/c2d973d966e3bd0374c67db0671bafd0_180_0.png)

逻辑允许你根据变量的变化来控制函数中哪部分被求值。使用逻辑，你将能够改变代码中哪些语句会运行。简单来说，你编写的所有内容都必须覆盖你计划覆盖的每种情况。逻辑通过几个简单的系统来控制，主要是 if 关键字及其“if”的变体。

### 4.11.1 布尔值

在 Visual Studio 中打开 LogicAndOperators.cs 脚本，同时在 Unity 编辑器中打开 LogicAndOperators_ 场景。使用乔治·布尔的逻辑是几乎每种编程范式中的基本工具。这是一个相当详细的部分，因为有很多内容需要涵盖。那么，让我们深入探讨吧！

在编程中，布尔值（简称 bools）是表示 true 或 false 的值，在某些情况下为 1 或 0。将这些视为开关（开启或关闭位置）是最容易理解的。要将变量声明为 bool，可以使用类似以下的内容。

```
public class LogicAndOperators : MonoBehaviour
{
    /* This value appears in the Inspector */
    /* panel. */
    public bool someBool;
}
```

使用 public 会将布尔变量暴露给 Unity 3D 编辑器。此声明将使变量出现在 Inspector 面板中。布尔值需要出现在这里，以便 Unity 3D 中类的其余部分可以看到它。我们将在 4.13 节（关于作用域）中了解原因，但目前我们先不深入。

![](img/c2d973d966e3bd0374c67db0671bafd0_180_1.png)

`Some Bool` 的值在 Inspector 中显示为一个空复选框。这意味着你可以通过勾选或取消勾选来将 `bool` 设置为 true 或 false。你的代码也可以通过运行游戏来设置 `public` 变量。

```
void Start()
{
    someBool = (1 == 1);
}
```

注意：C# 在自动初始化许多内置类型方面做得相当出色。当未赋值时，数值始终初始化为 0。布尔值在未赋值时初始化为 false。了解这一点很有帮助，因为并非所有语言都这样做。

例如，Lua 是另一种常用的游戏编程语言，在赋值之前对值不做任何假设。因此，当任何变量首次声明时，它会被初始化为 nil，这类似于 C# 在创建更复杂数据类型变量时的行为。尽管 C# 将此未初始化状态称为 `null`，但这意味着与 nothing 相同。此外，UnrealScript 使用关键字 `none` 来表示与 `null` 相同的含义。

在运行游戏之前所做的更改将保存在该对象上。例如，在制作游戏时，你可以在地牢中放置宝箱，并设置每个宝箱中的金币数量。这很棒，因为你不需要为每个宝箱制作不同的脚本。

```
public int Gold;
```

例如，为宝箱中的金币设置一个数值，将允许你更改场景中每个实例的金币数量。

![](img/c2d973d966e3bd0374c67db0671bafd0_181_0.png)

### 4.11.2 相等运算符

相等运算符创建布尔条件。设置布尔变量有多种方法。例如，值之间的比较是设置变量的有用手段。确定相等性的最基本方法是使用以下运算符：`==`。

单个等号和双等号的用法有所不同。= 用于赋值，而 == 用于比较值。读取 == 的另一种方式是说左侧值“等同于”右侧值。

当你需要比较两个值时，可以使用以下概念。如果你需要与程序员交谈，请记住这些运算符称为相等运算符。这里的语法起初可能有点令人困惑，但有办法绕过它。

```
/*
 * value 1 compared to value 1
 * 1 == 1 is true
 */
someBool = (1 == 1);
```

还有其他运算符需要注意。你将在本章后面了解其他逻辑运算符。在这里，我们询问两个数值是否相同。当游戏启动时，你将能够观察 someBool 自身检查为 true，如果不是，则运算符返回 false。这与以下内容相同。

```
someBool = true;
someBool = false;
```

为了解释这是如何工作的，我们需要查看刚刚发生的运算顺序。首先，计算了第一个单个等号右侧的内容。1 == 1 是一个简单的比较，询问 1 是否与 1 相同，结果为 true 值。请尝试此操作并在 Unity 3D 中检查结果。

为了使这一点更清晰，我们可以将代码拆分为更多行。现在，我们正在比较 a 和 b。显然，它们看起来不一样；毕竟它们是不同的字母。然而，它们确实包含相同的整数值，而这才是这里真正被比较的内容。

```
/* values in a and b are compared     */
/*  a is assigned 1                   */
/*  b is assigned 1                   */
int a = 1; /* 1 == 1 is true         */
int b = 1; /* ↓  ◎                   */
someBool = (a == b);
/*      ↑ true                        */
/* someBool is assigned               */
/* true                               */
```

求值具有左侧和右侧。单个等号运算符 (=) 分隔不同的两侧。= 的左侧会被计算，并查看右侧的值以获取其赋值。因为 1 == 1，也就是说，1 等同于 1，该语句的最终结果是 someBool 为 true。复选框被打开，求值语句完成。

```
/* values in a and b are compared     */
/*  a is assigned 1                   */
/*  b is assigned 3                   */
int a = 1; /* 1 == 3 is false          */
int b = 3; /* ↓ ◎                    */
someBool = (a == b);
/*      ↑ false                       */
/* someBool is assigned               */
/* false                              */
```

如你所料，更改其中一个变量的值将改变此相等性测试的结果。someBool 将被取消勾选，因为该语句不再为 true。或者用大白话来说，a 是否等于 b？答案是 no，或者就 someBool 而言，是 false。

### 4.11.3 逻辑非！

如果我们比较相等的值，将得到一个 true 值。如果我们需要一个 false 值，! 符号会翻转结果。如上面的语句所示，1 == 3 是 false，我们也可以使用 1 不等于 3 来得到 true。

```
bool a_IsNot_b;
/* values in a and b are compared             */
/*     a is assigned 1                        */
/*     b is assigned 3                        */
int a = 1; /* 1 != 3 is true                 */
int b = 3; /*   <- e                         */
a_IsNot_b = (a != b);
/*      ↑           true                    */
/*      └─────────┘                         */
/*                                          */
/*     a_IsNot_b is assigned                */
/*     true                                 */
Debug.Log("a_IsNot_b:" + a_IsNot_b);
// a_IsNot_b:true
```

运算符 != 表示不相等。在 (1 != 3) 中，我们得到 true，因为 1 不等于 3。从逻辑上讲，这也意味着 1 == 1 是 false。1 不等于 1 并不为 true。

```
/* values in a and b are compared             */
/*     a is assigned 1                        */
/*     b is assigned 1                        */
bool a_IsNot_b;
int a = 1; /* 1 != 1 is false                */
int b = 1; /*   <- e                         */
a_IsNot_b = (a != b);
/*      ↑           false                   */
/*      └─────────┘                         */
/*                                          */
/*     a_IsNot_b is assigned                */
/*     false                                */
Debug.Log("a_IsNot_b:" + a_IsNot_b);
// a_IsNot_b:False
```

非运算符 ! 也可以在计算后赋值给一个值。求值结果为 true 或 false 后，可以对该值应用 ! 以将结果从 true 翻转为 false。

```
bool not_a_is_b;
int a = 1; /* 1 == 1 is true                 */
int b = 1; /*   ↓                            */
not_a_is_b = !(a == b);
/*      ↑ false                           */
/*      └── true                            */
/*                                          */
/*     e not true                           */
/*     false is assigned                    */
Debug.Log("not_a_is_b:" + not_a_is_b);
// not_a_is_b:false





在上文中，1 == 1 的值返回 true。在将其赋值给 not_a_isNot_b 之前，! 被应用于 true，导致 not_a_isNot_b 被设置为 false。这也可以应用于任何其他值。

```
bool not_a_isNot_b;
int a = 1;/* 1 != 1 is false     */
int b = 1;/*     */
not_a_isNot_b = !(a != b);
/* @1        ↑ false   */
/* *********************/
/* ● not false         */
/* ● true is assigned  */
Debug.Log("not_a_isNot_b:" + not_a_isNot_b);
// not_a_isNot_b:true
```

1 is not 1 的逻辑评估为 false，然后应用 not，因此 false 变为 true。将 not ! 运算符应用于不等运算会使语句难以阅读。简化运算符的使用方式和时机很重要。能使用的运算符越少越好。

### 4.11.4 大于和小于运算符

为了进一步增强比较功能，我们可以使用 > 和 < 运算符。这些是大于和小于运算符。该运算符比较值。在语句 (3 > 0) 中，我们询问 3 是否大于 0，其评估结果为 true。

```
/* this compares the values of numbers */
/* -5 -4 -3 -2 -1 ±0 +1 +2 +3 +4 +5   */
/* ********************************   */
/*                                  3   */
bool greaterThan = (3 > 0);
Debug.Log("greaterThan:" + greaterThan);
// greaterThan:true
```

运算符周围的顺序很重要，其评估结果符合预期。如果你颠倒顺序，询问 (0 > 3) 零是否大于 3，则结果为 false。

```
/* this compares the values of numbers */
/* -5 -4 -3 -2 -1 ±0 +1 +2 +3 +4 +5   */
/* ********************************   */
/*                                  0   */
bool greaterThan = (0 > 3);
Debug.Log("greaterThan:" + greaterThan);
// greaterThan:false
```

这可以像之前的 == 操作一样，由 ! not 运算符修改。它对操作做了与之前相同的事情。

```
bool greaterThan = !(0 > 3);
/*     ! not operator     */
Debug.Log("greaterThan: " + greaterThan);
// greaterThan:true
```

相比之下，我们也可以使用 < 运算符来查看左操作数是否小于右操作数。

```
bool lessThan = (0 < 3);
Debug.Log("lessThan: " + lessThan);
// lessThan:true
```

与大于运算符一样，小于运算符的工作方式相同，即比较左值和右值。可能不太预期的是，当值相同时。

```
/* -5 -4 -3 -2 -1 ±0 +1 +2 +3 +4 +5     */
/*|----------------|----|----|----|----|*/
/*             3 vs 3 ?                 */
bool lessThan = (3 < 3);
Debug.Log("lessThan: " + lessThan);
// lessThan:false
bool greaterThan = (3 > 3);
Debug.Log("greaterThan: " + greaterThan);
// greaterThan:false
```

(3 < 3) 和 (3 > 3) 都为 false。评估结果仅在比较时检查值是否大于或小于。如果值相等，则操作的值为 false。要检查大于或等于，或小于或等于，我们使用 >= 和 <= 运算符。

```
bool lessThanOrEqual = (3 <= 3);
Debug.Log("lessThanOrEqual:" + lessThanOrEqual);
// lessThanOrEqual:true
bool greaterThanOrEqual = (3 >= 3);
Debug.Log("greaterThanOrEqual:" + greaterThanOrEqual);
// greaterThanOrEqual:true
```

将 < 和 > 改为 <= 和 >=，对 3 与 3 的相同检查将返回 true，因为值评估为相等。< 和 >= 运算符将 > 或 < 与 == 运算符组合成一个运算符。还有运算符可以实现进一步的逻辑组合。

### 4.11.5 逻辑与和或运算符

当我们使用 <= 和 >= 运算符时，我们是在询问是否小于或等于。这是使用 < || == 的缩写，其中 || 是逻辑 "or" 运算符。这也可以读作 "double bar"，但 "or operator" 更可取。

```
bool lessThanOrEqual = (3 < 3 || 3 == 3);
Debug.Log("lessThanOrEqual:" + lessThanOrEqual);
// lessThanOrEqual:true
bool greaterThanOrEqual = (3 > 3 || 3 == 3);
Debug.Log("greaterThanOrEqual:" + greaterThanOrEqual);
// greaterThanOrEqual:true
```

如果任何一个操作数返回 true，逻辑运算符就返回 true。上面显示左侧 3 > 3 为 false，但 3 == 3 为 true。lessThanOrEqual 的赋值为 true，因为 || 运算符右侧为 true。如果我们使用 true false 语句的组合，这会更清晰。

```
/* logical || or operator */
bool logicalOr = (false || true);
Debug.Log("logicalOr:" + logicalOr);
// logicalOr:true
bool logicalOrs = (false || false || false || true);
Debug.Log("logicalOrs:" + logicalOrs);
// logicalOr:true
bool oneFalse = (false || true || true || true);
Debug.Log("oneFalse:" + oneFalse);
// oneFalse:True
```

逻辑或的评估要求语句中至少有一个 true 值才能返回 true 评估。在所示的第二个语句中，你可以看到四个不同的值，只有最右边的一个是 true，但 logicalOrs 的值被赋为 true。在语句中可以使用任意数量的 || 运算符。

```
/* logical && and operator */
bool falseTrue = (false && true);
Debug.Log("falseTrue:" + falseTrue);
// falseTrue:False
bool falseFalse = (false && false);
Debug.Log("falseFalse:" + falseFalse);
// falseFalse:False
bool trueTrue = (true && true);
Debug.Log("trueTrue:" + trueTrue);
// trueTrue:True
bool notTrueEnough = (false && true && true && true);
Debug.Log("notTrueEnough:" + notTrueEnough);
// notTrueEnough:False
```

逻辑 && 与运算符要求语句中的所有值都为 true 才能返回 true。如果语句中任何一个值为 false，则最终评估为 false。在实践中，使用逻辑运算符通常是为了比较一组值。

```
/* this compares the values of numbers */
/* -5 -4 -3 -2 -1 0 +1 +2 +3 +4 +5 */
/*                                      */
/*                                      */
/*             -3 < x     x < 3         */
/*             -3 < x     x < 3         */
int x = -5;
while(x < 5)
{
    bool inRange = (-3 < x && x < 3);
    Debug.Log(x + " inRange:" + inRange);
    x++;
}
/* -5 inRange:False
 * -4 inRange:False
 * -3 inRange:False
 * -2 inRange:True
 * -1 inRange:True
 *  0 inRange:True
 *  1 inRange:True
 *  2 inRange:True
 *  3 inRange:False
 *  4 inRange:False
 */
```

使用类似 "-3 is less than x and x is less than 3" 的语句，我们可以创建一个从 -2 到 2 的范围来返回 true，而其他所有数字返回 false。while 循环也使用 < 运算符来控制语句的终止。我们将在下一章更详细地介绍循环语句。无论如何，对值的检查方式没有限制。

```
bool ranges = (x < 3 && -3 < x) &&
              (x > -3 && 3 > x) &&
              (x > -3 && x < 3) &&
              (x < 3 && x > -3);
```

上述语句返回与之前形式相同的值。范围稍微难以阅读一些，但结果相同。检查 -2 到 2 之间范围的每种变体都作为 True。

### 4.11.6 If 和分支

布尔值允许函数基于 true false 条件做出决策。“if”语句根据包含的条件控制何时调用代码块。

```
if(true)
{
    Debug.Log("Do the thing!");
}
```

```
if(false)
{
    // unreachable code.
    Debug.Log("Won't do a thing. ")
}
```

“if”语句参数中的条件控制语句后的代码是否被调用。这也表明，如果语句永远为 true，可能会导致不可达代码。为了将刚才看到的内容付诸实践，我们将生成一个立方体网格。然后，我们将使用“if”语句根据每个立方体与 LogicAndOperators 游戏对象的距离来设置其颜色。

```
// change the color with the if statement
if (2 < distance && distance < 4)
{
    mat.color = Color.red;
}
else
{
    mat.color = Color.white;
}
```

上述语句使用“if”语句，当到立方体的距离大于 2 且小于 4 时，将立方体颜色设置为红色。else 语句在“if”语句不为 true 时将颜色更改为白色。

![](img/c2d973d966e3bd0374c67db0671bafd0_188_0.png)





if-else 语句使用频繁。else 情况发生在 if 语句不为真时。我们可以扩展此逻辑以包含额外的 "if" 语句。通过将立方体的 x 值与 LogicAndOperators.position.x 进行比较，我们将颜色设置为蓝色。

```
if(cubePos.x > myPos.x)
{
    mat.color = Color.blue;
}
```

如果立方体的 x 值大于 myPos.x，则立方体为蓝色，否则之前语句的值保持不变。

![](img/c2d973d966e3bd0374c67db0671bafd0_189_0.png)

当游戏对象围绕世界中心运行时，可以看到蓝色分界线穿过白色立方体对象。else 语句不能单独存在，它只能出现在有效的 if 语句之后。在蓝色之后添加 if-else-if 会创建另一种模式。

```
if(cubePos.x > myPos.x)
{
    mat.color = Color.blue;
}

if(cubePos.z > myPos.z)
{
    mat.color = Color.green;
}
else if(cubePos.x < myPos.x)
{
    mat.color = Color.yellow;
}
```

上述内容将立方体的着色改为另一种模式：

![](img/c2d973d966e3bd0374c67db0671bafd0_190_0.png)

在 "if" 语句中尝试不同的值会极大地改变立方体数组的颜色。不可达代码很容易潜入嵌套的 if-else 语句中。

```csharp
if (2 < distance && distance < 4)
{
    mat.color = Color.red;
}
else
{
    mat.color = Color.white;
    if (cubePos.x > myPos.x)
    {
        mat.color = Color.blue;
        if (cubePos.z > myPos.z)
        {
            mat.color = Color.green;
        }
    }
    else if (cubePos.x < myPos.x)
    {
        mat.color = Color.yellow;
    }
}
```

仔细观察会发现，在第二个 "else" 语句中，我们有一个条件 if(cubePos.x > myPos.x)，并且在该 else 内部还询问 if(cubePos.x < myPos.x)。第二个语句永远不会为真。第二个语句被第一个语句排除了。不幸的是，Visual Studio 没有捕捉到这一点，也没有将其标记为不可达代码。

尝试不同的 `if-else` 语句组合来为彩色立方体着色会很有趣。结果会围绕 LogicAndOperators 游戏对象形成颜色图案。一个有趣的挑战是将颜色分割为红色、蓝色、绿色和白色，并配合红色圆圈。你觉得这你能做到吗？

## 4.11.7 我们学到了什么

理清逻辑是编程中最困难的部分之一。目前，逻辑比较直接，但逻辑可能会变得非常复杂。一旦事情变得更困难，提前设置和计算值可能更容易，而不是在使用时才处理。与其链式编写冗长的 if-else 语句，不如一次使用一个并分层效果，这有时比多个嵌套的 if-else 语句更容易。

## 4.12 循环

为跟进本节内容，我们将使用第 4 章 Unity 项目中 Loops 场景中同名对象上的 Loops 脚本。

本节内容你可能需要多次回顾参考。学习这些不同的循环各有差异。它们大多完成相同的事情，但存在细微差别。一般来说，`for(i; j)` 循环最容易使用，有时也是最快的。

`Update()` 函数每帧运行一次。在该函数中，我们的逻辑从上到下进行求值。函数完成后，下一帧开始，`Update()` 函数再次被调用以从顶部重新开始求值。在游戏运行期间，此过程对每一帧都会重复。

为了进一步了解此过程如何影响我们的代码，我们应该能够计算帧数，从而知道 `Update()` 函数被调用的次数。为此，我们只需创建一个 `public int` 来计算 `Update()` 函数被调用的次数。

### 4.12.1 一元运算符

`unary operator` 这个术语意味着只需要一个操作。在 C# 和许多其他编程语言中，一元运算符仅用于整数。整数最适合计算整数值。在此示例中，我们将跟踪 `Update()` 函数被调用的次数。

整数是整数，例如 1、2 和 1234。与书面英语中数字的常见用法不同，在代码中不使用逗号：例如 "1234" 应该写作 "1234"。逗号在 C# 中是特殊字符，因此计算机会将 1,234 视为 1 后跟另一个数字 234。我们将进一步探讨数字之间的差异，但在继续之前，我们需要了解一些关于整数的知识。在 Unity 3D 的新项目中，从 Loops 项目开始。

```
// Update is called once per frame
void Update () {
    counter = counter + 1;
}
```

首先，我们应该看看长形式的过程是什么样子。添加 `counter = counter + 1` 意味着我们将取 `counter` 的先前值并加 1。某些编程语言要求这种计数方法。例如，Lua 需要以这种方式递增变量。

像 C# 这样的更复杂的语言可以使用一元运算符将其缩短为单个语句。

```
counter++;
```

一元运算符 ++ 的工作方式与前面语句中的长形式版本相同。运行游戏时，你可以在 Unity 3D 的 Inspector 面板中观察计数器值的更新。仅几秒钟后，你就能看到计数器迅速增加。每次调用 Update() 函数时，计数器都会加 1。

![](img/c2d973d966e3bd0374c67db0671bafd0_192_0.png)

另一个一元运算符是 --，它递减值而不是递增。将 ++ 替换为 --，你可以观察计数器递减到负数。每个运算符都有其重要用途。

### 4.12.2 While

如果我们想在循环中多次运行特定语句，则需要另一种方法。为此，C# 提供了 while 和 for 两个关键字。while() 语句相对更容易使用。它只需要一个 bool 参数来确定是否应继续执行。

此语句有点类似于 if() 语句，只是 Unity 3D 会返回到 while() 语句的开头，检查包含的语句是否为真，然后再次重复代码块。

```
void Update ()
{
    while (counter < 10)
    {
        Debug.Log(counter);
        counter++;
    }
}
```

我们再次从 public int counter 开始。while() 循环检查计数器是否小于 10。只要计数器小于 10，我们就会运行 while 语句的内容来递增计数器。一旦计数器大于 10，while 语句就不会求值其内容。作为程序员，你可以说，while 循环的代码块将不会被执行。

使用 while 语句存在一个危险。如果 while 语句始终为真，它将不会停止。在这种情况下，这意味着 Update() 函数不会结束，游戏会在当前帧冻结，直到 while(false)。这也意味着对 Unity 3D 的任何输入都会响应非常缓慢，因为它仍在等待 Update() 函数结束。我们将在本章后面观察失控循环的行为。

一个重要的观察是，在上面的代码示例中，counter++ 位于 while 内部。这意味着 Update() 不再递增计数器值。while 循环递增该值。

```
void Update ()
{
    counter++;
    int i = 0;
    while (i < 10)
    {
        Debug.Log(i);
        i++;
    }
    Debug.Log(counter);
}
```

上面的形式在 while() 语句之前创建了一个 int i = 0;。在 while() 语句内部，i 的值像之前一样递增。循环结束后，计数器值会打印到 Unity 控制台。上面的输出会发送 0 到 9 的一串数字，然后是来自 counter 的一个数字。这意味着 counter 在 Update() 函数开始时递增，while() 循环执行 10 次，然后 counter 再次递增。

### 4.12.3 For

为了对循环执行有更多控制，我们有另一个选择。for() 循环需要三个不同的语句才能运行。第一个语句称为初始化，第二个是条件，第三个是操作。

```
for( initialization ; condition ; operation )
{
    code goes here...
}
```

第一个参数允许我们设置一个整数。之后，我们需要某种布尔条件来告知 for 循环何时停止。最后一个参数是对 for 循环第一个语句中初始化变量进行操作的内容。以下代码块是 for() 循环语句的典型示例。

```
for (int i = 0; i < 10; i++)
{
    Debug.Log(i);
}
```

在 Update() 循环内部，for() 语句包含 int i = 0;，其作用域限定在自身范围内。三个参数由分号 (;) 分隔。第一部分 int i = 0 是初始化。条件检查 i < 10 以返回 true 或 false。for() 循环的操作使用一元运算符并递增 i 的值。





```
for (int i = 0; i < 10; i++)
{
    Debug.Log(i);
}
Debug.Log(i);
```

我们在 `for` 循环中写入的变量 `i` 在离开 `for` 循环后就消失了。在 `for` 循环语句之后尝试 `Debug.Log(i);` 会失败，因为 `i` 在 `for()` 语句的上下文之外不再存在。

同时，你也不希望在 `for` 循环中使用 `int i` 之前就声明一个 `int i`。

```
int i = 0;
for (int i = 0; i < 10; i++)
{
}
```

`for` 循环的第二部分是 `i < 10`，这是让 `for` 循环知道何时停止运行的条件。这与我们刚才看过的 `while` 循环类似。`for` 循环提供了其参数的替代用法，有些用法可能显得别扭。这很不寻常，但如果在循环之前已经声明了 `int` 值，则可以省略初始化部分。

```
int i = 0;
for (; i < 10; i++)
{
    Debug.Log(i);
}
```

这样做没什么大理由，但也不会出任何问题。`for` 循环的最后一个参数是在前两个参数求值后运行的操作。如果 `for` 循环的第二部分为真，则会对花括号中的内容求值。表达式的最后部分是 `i++`，它也可以移动位置。

```
int i = 0;
for (; i < 10;)
{
    Debug.Log(i);
    i++;
}
```

与依赖外部变量的 `while` 循环不同，`for` 循环包含其运行所需的一切，尽管，正如我们刚才看到的，我们仍然可以移动 `for` 循环的各个部分。如果只使用 `for` 循环的条件参数，那么 `for` 循环的行为与 `while` 循环相同。虽然不建议这样重新排列 `for` 循环的各个部分，但这确实展示了 C# 有多么灵活。

```
int i = 0;
bool loop = true;
for ( ; loop; )
{
    Debug.Log(i);
    i++;
    if ( i > 10)
        loop = false;
}
```

顺便说一句，受过传统训练的程序员看到这个 `for()` 语句后可能会偏头痛，所以让他或她休息一下，照常做事即可。

计数器达到 10 后，`while` 循环在第一次求值时只运行一次。每次调用 `Update()` 函数时，`for` 循环都会重新开始。我们可以使用浮点值对其进行略微变体，尽管这与使用整数没有区别。同样，在 `for` 循环中最好使用整数值，这只是为了展示 C# 可以多么自由地更改。

```
for (float f = 0; f < 10f; f = f + 1.0f)
{
    Debug.Log("float: " + f);
}
```

尽量不要在循环中耍太多小聪明。是的，你可以做很多事情，C# 非常宽松，会允许你使用上面的代码。我绝不会建议你在 `for()` 语句中使用浮点值。不过，我不会告诉你在 `for()` 循环中*永远*不要使用浮点值。我只是好奇为什么。

## 4.12.4 Do-While 循环

Do-While 是要添加到我们工具箱中的另一种循环。我们在 4.12.3 节中看到了 `for()` 和 `while()` 循环语句。`for()` 和 `while()` 循环是最常用、最简单的。然而，同一主题的变体可能会派上用场。

绝大多数任务都可以由简单的 `for()` 循环处理。然而，循环语句的变体是为了支持不同的编程风格，或为了符合不同编程风格下不断变化的需求，或为了允许不同的条件来终止循环而创建的。

`while()` 和 `for()` 循环都会在执行循环内容之前在其参数列表中检查各种条件。如果我们需要在循环执行后进行检查，那么就需要反转循环的运行方式。

```
int i = 0;
do
{
    Debug.Log(i);
    i++;
} while ( i < 10);
```

Do-While 循环有一些细微的差别。对大多数程序员来说，语法变化意义不大，而且大部分情况下，Do-While 可以重写为简单的 while 循环。

值得注意的是，大多数编程语言对同类任务使用相同的关键字。例如，Lua 的用法类似：

```
for int i = 1, 10 do
    print(i)
end
```

但是，Lua 倾向于通过在条件和 `i` 的操作中假设几件不同的事情来缩短 `for` 循环的条件。Java 或 JavaScript 等其他语言使用 for 和 while 更像 C#。只有当你看到类似 F# 的东西时，事情才会变得真的奇怪：

```
for I = 1 to 10 do
printfn "%d" i
```

语法问题不谈，一旦你了解了一种 for 循环版本，就更容易弄清楚另一种语言如何做同样的事情。布尔值和运算符等更基本的概念在不同语言中的行为也相同。因此，既然你知道在 C# 中如何使用运算符，就不必重新学习如何使用运算符了。

## 4.12.5 后缀和前缀表示法

一元运算符的位置会影响操作发生的时间。因此，位置对运算符的最佳使用方式有重要影响。这是一个在不看到实际应用的情况下难以解释的概念，所以我们直接跳到一些示例代码。

```
int i = 0;
Debug.Log(i);    // 0
while (i < 1)
{
    Debug.Log(i++); // 0
    Debug.Log(i);   // 1
}
```

出于各种原因，`i++` 是一元运算符更标准的用法。执行此代码时，while() 循环之前的第一个 `Debug.Log(i);` 会产生一个 0，就像 `i` 第一次初始化时一样。当 while 循环内部的 `Debug.Log(i++);` 第一次被调用时，Unity 3D 控制台面板中会产生另一个 0。事情变得有趣的地方在于第三个 `Debug.Log(i);` 语句，那里我们会得到一个不同的数字。

出现 `i++` 的语句将使用 `i` 在递增之前持有的值。在出现 `i++` 的语句之后，`i` 的值将已被递增。这就是后缀和前缀之间的区别，其中 `i++` 是后缀表示法，`++i` 是前缀表示法。为了说明这一区别，请观察使用前缀表示法时的变化：

```
int i = 0;
Debug.Log(i); // 0
while (i < 1)
{
    Debug.Log(++i); // 1
    Debug.Log(i); // 1
}
```

第一个版本（使用后缀表示法）在 while 循环终止前会产生两个 0 和一个 1。第二个版本在 while 循环终止前会产生一个 0 和两个 1。选择使用哪种表示法主要取决于你在使用时需要 i 采用什么值。语法差异很微妙，但一旦理解，效果就可以控制。为了使差异更明显，我们可以移动一元操作发生的位置。

```
int i = 0;
Debug.Log(i);
while (++i < 1)
{
    Debug.Log(i); //unreachable code
}
```

上述语句将在 Unity 3D 控制台面板中产生一个 0。执行 while 循环的条件开始时为假，即 i 的值不小于 1，因此 Debug.Log() 语句永远不会被调用。但是，如果我们改变一下，控制台面板中会打印出一个 0 和一个 1。

```
int i = 0;
Debug.Log(i);
while (i++ < 1)
{
    Debug.Log(i); // 1
}
```

这段代码块意味着 while 循环开始时为真，因为求值时 i 的值为 0，并且仅在求值完成后 i 才被递增。以这种方式使用 while 循环是不寻常的，即使很巧妙，最好还是避免使用。

## 4.12.6 使用循环

要继续跟进，我们将在第 4 章 Unity 项目中打开 UsingLoops_Scene。在场景中打开 UsingLoops 脚本。循环用于完成重复性任务。在下面的 while 循环用法中，我们会统计立方体的数量。为了看到 while 循环的结果，我们将在每次执行 while 循环时创建一个新立方体。为此，我们将创建一个名为 cube 的新 GameObject。要初始化该盒子，我们从 GameObject.CreatePrimitive(PrimitiveType.Cube) 开始。此初始化涉及几个新概念。第一个是 GameObject.CreatePrimitive() 函数。CreatePrimitive() 是 GameObject 类中找到的一个函数。





为了让 CreatePrimitive 知道要创建什么，我们使用 PrimitiveType.Cube，它属于 PrimitiveType；从技术上讲，它是一个枚举，但稍后会详细介绍。然后，如前面在 while 循环中所见，我们正在递增 numCubes 变量，以确保 while 循环不会失控运行。

```csharp
public class UsingLoops : MonoBehaviour
{
    int numCubes = 0;
    private void Start()
    {
        while (numCubes < 10)
        {
            GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
            box.transform.position = new Vector3(numCubes * 2.0f, 0, 0);
            numCubes++;
        }
    }
}
```

要告诉每个立方体在哪里创建，我们通过将 box 设置为 new Vector3() 来移动每个立方体到新位置。在 Vector3() 中，我们将取 numCubes 的值并将其乘以 2.0f，以确保每个立方体被移动到不同的 x 位置。从逻辑上讲，numCubes 的每次迭代都会递增 1。因此，在第一次执行时，我们将得到 0 * 2.0f，结果为 0。然后，在 while 循环的第二次迭代中，结果将是 1 * 2.0f，接着是 2 * 2.0f，依此类推，直到 numCubes 大于 10。

每次评估 while 循环时，box 都会指向一个新的立方体原始体实例。while 循环的上一次迭代会忘记之前的 box 实例，box 引用的是哪个实例变得非常重要，因为当我们考虑不一定想要处理我们思考的每个 box 游戏对象实例时，这一点很关键。

![](img/c2d973d966e3bd0374c67db0671bafd0_198_0.png)

在场景中运行代码会产生一长串 10 个立方体。

一个好奇的人应该会问，“CreatePrimitive 是从哪里来的？”答案在 UnityEngine.dll 中。GameObject 将是创建游戏中任何对象的主要关注点，正如名称所暗示的那样。通过在 Visual Studio 的解决方案资源管理器中右键单击 GameObject 来查看其定义，我们发现一个有前途的 CreatePrimitive() 函数。这与我们在前面章节中找到 Vector3() 的方式相关。

```csharp
GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);

// Parameters:
// type
// The type of primitive object to create.
[FreeFunction("GameObjectBindings::CreatePrimitive")]
public static GameObject CreatePrimitive(PrimitiveType type);
//
```

CreatePrimitive() 函数期望一个 PrimitiveType 作为参数。单击程序集浏览器窗口中找到的 PrimitiveType，您将看到以下代码集。

```csharp
GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);

// Summary:
// The various primitives that can be created using the GameObject function.
public enum PrimitiveType
{
    // Summary:
    // A sphere primitive.
    Sphere = 0,

    // Summary:
    // A capsule primitive.
    Capsule = 1,
    // ...
```

这里有一个名为 PrimitiveType 的枚举。其中包含 Sphere、Capsule、Cylinder、Cube 和 Plane。每个都是 PrimitiveType 内的一个值。枚举是 C# 大量使用的另一种通用类型，我们将在第 6.6.1 节中介绍。GameObject 类中的 CreatePrimitive 函数后面跟着：GameObject。这意味着它正在为您创建一个 GameObject 以供访问。我们将在开始编写自己的类和带有返回类型的函数时了解这一点。

NOTE: 在互联网上查找事物也是很大的帮助。有很多人在问与您相同的问题。如果您找不到所需内容，那么您可能只是问错了问题，或者以晦涩的方式表述。要查找 CreatePrimitive 的信息，请使用 Google 搜索 “CreatePrimitive Unity” 以获得一些快速的可能答案。

在大多数情况下，答案将是简短且晦涩的，但它们至少可以作为您可能需要在自己的代码中查找的示例，以完成您试图完成的任务。

这次讨论现在可能有点难以消化，所以我们将坚持我们开始时的小块内容，稍后再回到更深层次的图景。目前，让我们回到弄清楚更多关于循环的内容。

## 4.12.7 循环嵌套

我们创建了一排立方体，但如何创建一个立方体网格呢？

我们将编写两个 for 循环，一个嵌套在另一个之中。第一个 for 循环将使用 int i = 0，第二个将使用 int j = 0 作为它们的初始化参数。然后我们将 numCubes 保留为可在编辑器中更改的 public int。如果我们在检查器中将 numCubes 设置为 10，那么每个 for 循环将迭代 10 次。

```csharp
public int numCubes = 10;
private void Start()
{
    ...
    for (int i = 0; i < numCubes; i++)
    {
        for (int j = 0; j < numCubes; j++)
        {
            GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
            box.transform.position = new Vector3(i * 2.0f, j * 2.0f, 0);
        }
    }
}
```

只有在第二个 for 循环中才需要创建 box；然后，在 Vector3 的 x 和 y 值中，我们将做一些之前做过的相同数学运算。这次我们将使用 int y 变量作为 x，使用 j 作为 y 来创建网格。此声明在两个 for 循环之间创建行和列关系。当一个循环遍历行时，行内的另一个循环会用立方体填充列。

![](img/c2d973d966e3bd0374c67db0671bafd0_200_0.png)

跳转到 Unity 3D 编辑器的场景面板，查看按下播放按钮时生成的立方体网格。当第一个 for 循环开始时，它会进入其内部的第二个 for 循环。只有在第二个 for 循环完成创建 10 个 box 的语句后，它才会返回第一个 for 循环并进入下一次迭代。另外，由于我们将 numBoxes 改为 10，我们编写的第一个 while() 循环将被跳过，因为 numCubes 不小于 10。还值得注意的，while() 循环中出现的 numCubes++ 不在 for() 循环中。for() 循环中的这一行会创建一个失控循环，因为循环终止条件永远不会满足。

## 4.12.8 失控循环

循环经常会导致失控函数。没有任何停止条件的 while 循环会导致 Unity 3D 冻结。以下显示了一些条件，这些条件会立即导致 Unity 3D 在该行停止且永远不会完成帧。添加任何这些条件都会停止 Unity 3D，您将不得不通过任务管理器结束 Unity 3D 应用程序。

```csharp
while (true)
{
}
```

```csharp
for ( ; ; )
{
}
```

在某些情况下，这些条件被一些程序员出于特定原因使用，但他们总是有某种方法跳出函数。使用 return 或 break 可以防止循环永远运行。这些关键字被称为跳转语句。值得注意的是，return 关键字通常用于将数据发送到另一个函数。如果没有函数等待数据，最好使用 break。

```csharp
while (true)
{
    return;
}
```

```csharp
for ( ; ; )
{
    break;
}
```

return 和 break 之间存在特定的行为差异。使用 return 时，您正在停止整个函数。使用 break 时，您只停止 break 所在的代码块。

```csharp
Debug.Log("Starting");
for ( ; ; )
{
    Debug.Log("before break");
    break;
    Debug.Log("after the break");
}
Debug.Log("Ending");
```

首先，我们会收到几条警告，告知我们有些不可达代码。然而，这并不妨碍我们测试在控制台面板上打印的结果。

![](img/c2d973d966e3bd0374c67db0671bafd0_202_0.png)

我们确实得到了 `for()` 循环之前的第一行以及 `break` 命令之前的行。但是，`break` 之后的行未被执行。如果我们将 `break` 替换为 `return`，这种行为就会改变。

```csharp
Debug.Log("Starting");
for ( ; ; )
{
    Debug.Log("before break");
    //break;
    return;
    Debug.Log("after the break");
}
Debug.Log("Ending");
```

我们只收到一条不可达代码的警告，但我们确实在控制台窗口中得到了第三行打印。

![](img/c2d973d966e3bd0374c67db0671bafd0_202_1.png)

我们在控制台中看不到打印 "Ending"。我们将稍后详细介绍这些函数的具体用法，这为 break 提供了一个非常简短的示例：例如，我们可以使用以下代码来查看如何用特定指令停止 `while (true)`。

```csharp
int counter = 0;
while (true)
{
    counter++;
    if (counter > 10)
    {
        Debug.Log("Break!");
        break;
    }
}





计数器在我们被困在 while 循环中时会不断增加。一旦计数器大于 10，我们就会使用 break 关键字跳出 while 循环。

### 4.12.9 断点：初探

为了更好地理解这里看到的内容，我们将使用 IDE 的一个非常重要的功能。使用我们在前一个 Update() 函数中输入的代码，我们有一个 while (true) 和一个在其中递增的 counter++。

```
while (true)
{
    counter++;
    if (counter > 10)
    {
        Debug.Log("Break!");
        break;
    }
}
```

数字左侧有一个狭窄的边距。边距用于添加断点。断点是小书签，可帮助你准确查看代码内部的运行情况。在带有 counter++; 的行上点击边距，你会看到该行被高亮显示。在 Visual Studio 中选择 Debug->Attach Unity Debugger。此操作将打开一个对话框，列出你可能打开的 Unity 3D 游戏引擎。在大多数情况下，你只会有一个。

![](img/c2d973d966e3bd0374c67db0671bafd0_203_0.png)

在以下对话框中选择 Unity 并单击 OK。回到 Unity，按下 Play-in-Editor 按钮，等待 Visual Studio 命中断点。

```
while (true)
{
    counter++;
    if (counter > 10)
    {
        Debug.Log("Break!");
        break;
    }
}
```

你会看到 Visual Studio 中的行现在被高亮显示，并且面板底部出现了一组新窗口。选择 Locals 面板并查看 counter。有三列：Name、Value 和 Type，它们告诉你 counter 为 0，这将告诉你 counter 的值以及它是 int 类型。

按 F5 释放断点，你会看到计数器每次加 1。一旦代码回到断点，它就会再次停止。你所看到的是代码仅在按下 F11 键时才更新。这称为逐行执行代码。这也是 Visual Studio 应像 Unity 3D 一样使用，而不是像 Notepad 那样使用的一个非常重要的原因。

```
{
    counter++;
    if (counter > 10)
    {
        Debug.Log("Break!");
        break;
    }
}
```

通过敲击几次 F11，你可以观察代码一行一行地执行。你可以将光标悬停在每个值上并观察它们的值如何变化。

调试代码是观察代码实际运行方式的重要部分。断点和像这样的调试工具以及像 Locals 选项卡这样的工具在编写复杂代码时是不可或缺的。

要停止调试代码并让 Unity 3D 正常工作，请按下 Stop 按钮。

![](img/c2d973d966e3bd0374c67db0671bafd0_204_0.png)

按下小的 Stop 图标将取消 Visual Studio 与 Unity 3D 的链接，我们正在观察的信息将停止更新。Unity 3D 也将恢复正常工作顺序。

### 4.12.10 我们学到了什么

for 循环是一种使用数字进行迭代的紧凑自包含方法。while 循环可能更短，使用的参数更少，但其简单性需要更多外部变量来控制。面对不同的编程任务，在两个循环之间做出选择可能很困难。

归根结底，每个循环都可以使用我们尚未介绍的各种技术来做同样的事。别担心，我们很快就会学到它们。不过，在这一点上，我们已经学到了足够多的内容，可以开始以不同的方式思考我们所学的内容。

我们学到的最后一个主要概念是断点，用于检查循环内部的情况。断点可以设置在任何地方，在代码运行时可以挑选出并检查信息片段。

调试代码是程序员日常工作的一部分。使用允许你逐行执行代码的调试器，可以更好地理解代码的活动涉及什么。调试器向你展示代码实际在做什么。

## 4.13 ScopeAgain

作用域在第 4.8 节中简要探讨过，但还有些内容需要解释。我们知道有些变量只存在于它们被声明的作用域中。其他变量最终会显示在 Unity 3D 属性编辑器中。这一点并没有解释一个类如何通过变量与另一个类通信，甚至是否可能实现。

### 4.13.1 可见性或可访问性

通常，变量和类定义被视为私有。这通常是隐含的，如果你不告诉 C# 否则，它会假设你希望每个变量都是私有信息。

- private
- public
- protected
- internal

只有四个关键字用于更改变量的可访问性。每个都有特定的用途和存在的原因。目前，我们将更深入地研究前两个关键字。关键字 private 和 public 是更改变量可访问性的两种最简单易懂的方式。

当我们希望 bool 在 Unity 3D 的 Inspector 面板中显示时，我们之前使用过 public。

```
public bool SomeBool;
private void Start()
{
    SomeBool = true;
}
```

我们在 ScopeAgain 脚本开头声明了一个 public bool SomeBool;。因为默认是 private，我们可以通过简单地删除 public 关键字来隐藏它。同时，我们可以通过添加 private 关键字来非常明确地隐藏这个 bool。

```
private bool hiddenBool;
bool alsoHidden;
```

对编辑器来说，hiddenBool 和 alsoHidden 之间没有真正的区别。当我们稍后研究继承时，区别才会显现出来。了解可以同时出现在类和变量语句前面的其他关键字很重要。

#### 4.13.1.1 基本示例

为了更好地观察变量的作用域，我们想要从之前不同的作用域项目开始。这次，我们将从 MoreScope 项目开始。在这个项目中，我们有一个场景文件，其中 Main Camera 添加了 MoreScope 组件。在同一场景中的一个立方体上，我们添加了另一个名为 OtherScope 的脚本组件。

事情变得有趣了。从相机，我们可以看到 OtherScope 类。这由 MonoDevelop 在我们输入时允许访问 OtherScope 类来指示。

![](img/c2d973d966e3bd0374c67db0671bafd0_206_0.png)

当我们开始输入 Other 时，类 OtherScope 会出现在自动补全弹出窗口中。这告诉我们有可访问的对象，我们可以从类访问到类。这被称为全局作用域。

### 4.13.2 全局作用域

当在 Unity 3D 中创建每个类时，C# 用于向项目的全局作用域添加内容。这意味着在整个项目中，每个类都能看到每个其他类。这也意味着我们不能有两个同名的类文件。如果我们设法创建两个同名的脚本，我们会得到以下错误。

> Assets/OtherScopes/OtherScope.cs(4,14): error CS0101: The namespace 'global::' already contains a definition for 'OtherScope'

通过创建两个同名的类，每个类都被添加到全局命名空间。如果我们在类中定义两个同名的变量，也会发生这种情况。更改其中一个类的名称可以解决问题。还有涉及命名空间的其他解决方法，但我们将在第 6.10 节中讨论。

回到教程开头的 ScopeAgain 脚本，我们添加了一个 OtherScope other; 变量。接下来，我们想要给 other 内的一个变量赋值。在游戏场景中，在运行游戏之前将 OtherScope.cs 类分配给新的 Cube GameObject。在 MoreScope 的 Start() 函数中，使用以下语句。

```csharp
OtherScope other;
private void Start()
{
    SomeBool = true;
    other = (OtherScope)GameObject.FindObjectOfType(typeof(OtherScope));
    Debug.Log(other.gameObject.name);
}
```

Unity 的 GameObject 类有一个名为 FindObjectOfType() 的函数，它将搜索场景中任何我们请求的类型的对象。赋值给 other 之后的语句是 Debug.Log(other.gameObject.name)，它在 Console 面板中打印组件附加到的 gameObject 的名称。当游戏运行时，我们得到以下输出。

![](img/c2d973d966e3bd0374c67db0671bafd0_206_1.png)

此输出表明我们已正确找到并将变量 other 分配给场景中立方体对象附加的组件。现在让我们向 OtherScope 添加一些有意义的变量。

```csharp
public float Size;
Vector3 mScale;
```





在 OtherScope 类中，我们将创建两个变量：一个名为 Size 的公共 float 和一个名为 mScale 的 Vector3。程序员通常使用 "m" 表示法作为 "my" 的缩写。因此，"mScale" 指的是 "MyScale"。在 OtherScope 类的 Update() 函数中，我们将添加以下语句：

```csharp
private void Update()
{
    mScale = new Vector3(Size, Size, Size);
    transform.localScale = mScale;
}
```

这将把立方体对象的 transform.localScale 设置为公共 Size 变量在 x、y 和 z 轴上的值。而一个名为 otherScale 的新公共变量用于更新尺寸。

```csharp
public float otherScale;
private void Update()
{
    other.Size = otherScale;
}
```

因为 OtherScope 类中的 Size 变量已设为公共，现在可以通过点运算符访问。当场景运行时，立方体的大小由分配给 Inspector 面板中 ScopeAgain 类的 otherScale 变量控制。

你可以在选中 ScopeAgain 游戏对象的情况下，单击拖动已暴露到 Inspector 面板中的 otherScale 变量。此操作会直接影响场景中立方体的大小。尽管两个对象之间没有可见的连接，但它们的变量已通过全局连接相互连接。

![](img/c2d973d966e3bd0374c67db0671bafd0_207_0.png)

访问变量不是类操纵另一个类的唯一方式。如果函数已设为公共，也可以被另一个类访问。

这里的关键是 ScopeAgain 可以看到 OtherScope 中的属性。一旦它们能互相看到，如果变量设为公共，则一个类内的变量可以被另一个类访问。是否可以声明全局可访问的变量？我们可以尝试将变量放在类之外。这可能使任何想要访问它的类都能看到它。不幸的是，这行不通。然而，这并不意味着没有系统可以使变量全局可访问。不过，我们暂时只能讲到这里。允许全局可访问变量的系统需要一些步骤才能完全理解，所以我们很快就会讲到这些内容。

### 4.13.3 我们学到了什么

定义公共变量允许对象间通信，这是面向对象编程的原理之一。这使对象能够以多种独特的方式相互通信。

作用域与面向对象编程相关。变量作用域与面向对象编程的工作方式相关。通过定义和维护作用域，你将能更好地控制其他对象如何进行通信。

在与程序员团队合作时，向所有人说明你的代码行为很重要。你应该说明你的类中哪些变量可以根据其定义进行修改。将变量设为公共会告知所有人，这些是允许修改的变量。

通过保护它们，你可以告诉其他人哪些变量不允许触碰。大多数时候，在测试并决定哪些需要设为公共时，简单地将内容保持为公共即可。一旦你隔离了哪些可以修改、哪些不可以修改，最好隐藏不应被外部对象更改的变量。

## 4.14 警告与错误

在 C# 早期我们会遇到两种基本事件。第一种是错误，然后我们将介绍许多警告。编译时错误会阻止所有类编译。因为一个类可以查看并与另一个类交互，我们需要确保每个类都没有错误，然后代码才能编译。

这些编译时错误大多源于拼写错误，或者尝试对词法分析器无法解释的代码执行某些操作。这些错误大多涉及语法或类型转换错误，这会阻止其余代码工作，因此最好在继续之前先修复这些错误。

同时，我们会收到许多警告。其中一些警告可以被视为相对无害。如果你声明了一个变量，但既没有给它赋值也没有以任何方式使用它，那么词法分析器会认为你在浪费该变量的资源。这会产生一个简单的未使用变量警告。

在某些情况下，代码仍然可以编译，但会有一些次要警告。警告通常会告知我们要么编写了未使用的代码，要么可能做出了某些意外的操作。带有少量警告的代码不会停止编译过程，但会让我们知道我们做了一些在 Unity 3D 中未必能正常工作的事情。

### 4.14.1 警告

打开 Warnings_Scene，找到场景中 Warnings GameObject 上挂载的 Warnings 脚本。最常见的警告是提示变量声明未被使用的警报。这可能是你在之前的项目中见过的情况。Visual Studio IDE 非常擅长读取你的代码并解释其用法。像下面这样的函数会产生警告：

![](img/c2d973d966e3bd0374c67db0671bafd0_209_0.png)

Visual Studio 甚至提供一个帮助程序来移除未使用的变量。这只是指出 `i` 未被使用，这是事实。没有任何东西在使用它，所以有必要吗？通常，在编写代码时，你会收集和准备数据以供以后使用。当我们这样做时，可能会忘记我们创建了一些可能有用但从未使用过的数据。

在这种情况下，我们以后可能会用到它，因此有时将其注释掉很有用。

```csharp
void MyFunction()
{
    //int j = 0;
}
```

这样做会保留变量以备需要时使用，同时也能清除警告。大多数警告不会导致任何严重问题。

### 4.14.2 错误

最常见的错误之一发生在处理缺失变量或错误类型时。当我们刚开始编写自己的函数，还不习惯使用不同的数据类型或不知道它们如何交互时，这些错误经常出现。

```csharp
float f = 1.0;
```

这是一个常见的语句，会产生以下错误：

> CS0606 类型 double 的文本不能隐式转换为类型 'float'；使用 'F' 后缀创建此类型的文本

错误消息中包含了修复方法。消息中包含“添加后缀 'f' 以创建此类型的文本”，这意味着我们需要执行以下操作。

```csharp
float f = 1.0f;
```

这修复了错误。许多错误消息会提示发生了什么以及如何修复错误。许多这些错误在游戏运行前就会出现。这些被称为编译时错误。在游戏运行期间出现的错误称为运行时错误。运行时错误更难追踪。通常，这需要一次调试会话来找出错误发生的位置和原因。

### 4.14.3 理解调试器

编写可工作的代码已经够难了。为了确保代码可工作，通常使其可读更容易。为了理解代码的工作原理，我们通常需要添加额外的语句，以便更容易调试。

我们还没有介绍在一行中声明多个变量；这是因为这是不良实践，但并不违法。我们可以在一个语句中声明 a 和 b。在上面的例子中，a 保持未赋值，而 b 现在存储 0。

```csharp
int a, b = 0;
Debug.Log(a);
```

这现在会产生一个错误，即 a 在赋值前被使用；然而，错误可能不清楚，因为该行确实有一个声明和一个赋值。由于所有内容都在一行上完成，赋值更难阅读。

```csharp
int a = 0, b = 0;
Debug.Log(a + b);
```

这也是有效的，但我们没有为可读性或调试做任何事情。

![](img/c2d973d966e3bd0374c67db0671bafd0_210_0.png)

在这一行上设置断点会突出显示第一个变量，但如果我们想突出显示同一行上的第二个声明，则没有帮助。如果我们试图找出仅一个变量的问题，这会造成问题。这也突出了为什么我们需要改变编写风格来帮助调试代码。

![](img/c2d973d966e3bd0374c67db0671bafd0_210_1.png)

将声明拆分到多行上允许针对特定语句设置断点，而不是针对多重声明语句。同样，调试像下面这样的语句也没什么好处。

```csharp
int c = a; int d = b;
```

这一行有两个语句，但它们之间没有换行。这造成了可读性和可调试性的问题。当你试图隔离问题时，重要的是将每个语句保持在自己的行上，以便可以对其应用断点。

如果我们继续这个练习，可以查看一个包含不同类型数据的 ArrayList。





```csharp
ArrayList list = new ArrayList();
list.Add(1);
list.Add(1.0f);
list.Add(1.0);
list.Add("1");
/* Lists can have pretty much anything
 * added to them. The foreach loop
 * doesn't know what is in the list.
 */
foreach (int i in list)
{
    Debug.Log(i);
}
```

在列表中，我们有一个值为 1 的 int，一个字符串 this，一个 float 1.0f，以及一个 double 1.0 和一个字符串 "1"。foreach 循环假设是 int，第一次迭代时这工作正常。在此处设置断点会在局部变量面板中显示一个值为 1 的 int i。目前为止一切正常。当我们按 F11 逐行执行代码以获取列表中的下一项时，会出现一个错误。

> InvalidCastException: 无法从源类型强制转换为目标类型。警告：Start () (at Assets/Warnings.cs:93)

InvalidCastException 会在 Unity 控制台面板中显示。由于 float this 不是 int，我们会收到一个错误，告诉我们引发了什么错误以及在哪一行发生了错误。这种调试只是一个人为设置的、在已知位置失败的示例。

在大多数情况下，这类问题并不那么容易发现。警告和错误通常会附带行号，但并不总是容易知道为什么会引发异常。进入代码并检查值，是我们真正用来查找问题的唯一工具。为了让自己更轻松，有时将代码拆分得更细会更好。

![](img/c2d973d966e3bd0374c67db0671bafd0_211_0.png)

为了更好地查看每个变量，请在 foreach 循环中高亮显示 i。这会将变量“固定”到窗口中。如果我们逐步执行代码的每一步，Visual Studio 将打开以下弹出窗口。

![](img/c2d973d966e3bd0374c67db0671bafd0_211_1.png)

我们可以看到 `i` 正在存储无法转换为 `int` 的值 this。在调试器中逐步执行代码应该成为常规做法。每当出现任何稍微令人困惑的情况时，在重新阅读代码之后，你的第一步应该是启动调试器。

### 4.14.4 我们学到了什么

解决问题需要循序渐进的方法。为调试设置代码需要对代码进行一些格式更改，以帮助调试器完成工作。一旦代码为调试做好了布局，有时更容易阅读，但我们的代码可能会失去一些效率。

保持代码整洁易读始终是个好主意，但帮助调试器完成工作同样重要。观察调试器逐步执行你的代码，也有助于你理解自己的函数是如何工作的。

当你有机会观察代码运行时，有时更容易看出代码可以在哪里进行优化——例如，当你看到同一数据被反复使用时。以可视化方式在变量之间传递值可以帮助揭示模式。一旦发现模式，就更容易生成代码，减少创建和重复使用相同值的次数。

## 4.15 升级：基础

到这一点，我可以说你已经掌握了足够的基本技能，能够有信心阅读代码并开始提出正确的问题。同样重要的是，我们所涵盖的基础知识在大多数编程语言中都是共享的。

提出控制数据的巧妙系统只是编程任务的一部分。大量工作即将到来。为变量想出清晰简洁的名称也很重要。可以肯定的是，已经有许多人写了大量页面，试图规范混乱的标识符名称。

最坏的情况是，你可能会遇到这样的情况：人类使用生命值，僵尸使用命中点，吸血鬼使用血液单位，狼人使用银伤害，而每个都只是记录他们在倒下之前受到多少次伤害。如果你不得不为每个人类编写针对每种其他怪物的射击函数，反之亦然，那将很不幸。

如果有人提出帮助你的游戏，查看你的代码，然后你再也没有收到那个人的消息，那肯定是因为他或她看到的代码是一团令人困惑的混乱。各种团队多次概述了一些简单的命名指南。

### 4.15.1 风格指南

当面临你的代码最终必须被其他程序员看到的事实时，最好尽量避免解释你编写的每个标识符所带来的尴尬。此外，作为初学者，了解受过古典训练的程序员在其职业生涯中使用过的常见做法非常重要。幸运的是，书籍将帮助你跟上步伐。

风格指南是一个参考，通常涉及从空格位置到标识符命名约定的各种偏好。微软官方的 C# 风格指南详细说明了如何命名每种不同类型的标识符。这使我们能够根据标识符用于变量、函数或 C# 使用的任何其他结构来区分它们。

当我们了解标识符的不同用途时，我们还想知道如何最好地命名我们正在创建的结构。简单搜索“C# 风格指南”会带来各种链接，例如编码标准、指南和编码指南。

一旦你开始与若干程序员一起工作，最好就你们将遵循的做法达成一些协议。每个人在接触编程语言时学习的方法和意识形态略有不同，即使 C# 不是那个人学习的第一种编程语言。这导致了许多不同的风格和约定。

## 基础：打好基础

我们已经介绍了通常教给新程序员的许多基本概念和术语。是时候学习一些运行代码所需的基本概念了。到现在，你应该知道代码长什么样了；现在是时候开始编写代码了。

将 C# 与其他编程语言进行比较很重要。这种比较有助于将 C# 与可能以略有不同方式执行类似任务的语言进行对比。有了这样的比较结果，我们就能更好地理解 C# 为什么是这个样子，如果我们在互联网上以其他语言为例查找某个概念，我们也能更好地理解它。互联网上找到的示例可能是另一种语言。掌握一些知识后，你将有更好的机会将发现转换为 C#。

Unity 3D 资产商店上的一些资产可能仍然是用 JavaScript 编写的。这可能是一个很好的迹象，表明它很久没有更新了。在必要时，你可能想要阅读代码以了解如何使用下载的资产。如果你以前从未见过 JavaScript，你可能会注意到一些代码看起来很熟悉，但你也可能发现其中大部分非常陌生。

互联网为我们提供了多种语言的示例代码。搜索“如何对列表进行排序”将显示许多编程语言的示例。能够阅读各种编程语言，了解它们试图做什么，然后将其转换为 C# 供自己使用，这不是一个坏主意。

## 5.1 本章将涵盖的内容

学习如何为代码添加复杂性需要时间。我们将介绍如何让类在更全局的范围内相互通信。然后我们将学习如何以更全面的方式控制数据流。最后，我们将想要了解 C# 中更有用的结构之一——数组，以及它的所有相关形式。为了利用我们迄今所学的概念，我们将想要调查以下几点：

- 类回顾
- 类继承
- 关键字 static
- 跳转语句，return、continue、break
- 条件运算符
- 各种类型的数组、数组列表、锯齿数组、字典
- 字符串

本章中的一些具体内容将需要使用 Unity 中设置的最新版本的 .NET。为了避免与内置包的兼容性问题，每个章节中不包含播放器设置和包目录。当第一次打开项目时，Unity 编辑器会创建



新建目录。之后启动 Visual Studio 时，会创建更多目录。要在 Unity 中更改 .NET 版本，请打开位于编辑 > 项目设置中的 Player Settings 面板。

![](img/c2d973d966e3bd0374c67db0671bafd0_214_0.png)

在此处，将 API（应用程序编程接口）兼容性级别更改为 .NET 4.x，以启用 C# 编程语言的最新功能。如果项目中出现错误，这可能是原因之一。在继续每一章之前，请务必再次检查此项。

很可能，对旧版 .NET 的支持将被逐步淘汰，这将不再是问题。Unity 最终会弃用或完全排除该选项。在此之前，您需要检查项目设置选项，以确保使用正确的 .NET API 版本。

## 5.2 复习

要进行复习，请打开第 5 章 Unity 项目，在挂载到 Review 游戏对象上的 Review_Scene 中找到 Review 脚本。迄今为止涵盖的主题与 JavaScript、UnrealScript、Lua 和 Java 等编程语言有很多共同之处。有些语法可能看起来不同，但变量的创建和赋值的基本机制操作是相同的。例如，在 C# 中，我们理解变量赋值类似于以下语句。

```
int a = 10;
```

在 Lua（另一种常用的游戏编程语言）中，您可能会看到类似这样的内容：

```
local a = 10
```

在 JavaScript 中，我们可能会看到类似以下内容：

```
var a = 10;
```

一种语言可能不使用我们在 C# 中习惯看到的某些标记，但使用关键字、标识符和带值的赋值运算符是相同的。此规则也适用于 for 循环等结构。在 C# 和许多其他 C 风格语言中，我们习惯使用以下内容：

```
for (int i = 0; i < 10; i++)
{
    // Code Here
}
```

JavaScript 将上述语句更改为使用 var 代替 int，其余部分保持不变。但是，在 Lua 中，我们又会看到类似以下内容：

```
for i = 0, 10, i++
do
    // Code Here
end
```

像 Lua 这样的编程语言倾向于省略许多用于帮助显示代码语句如何封装的标记：有些人更喜欢语言的简洁性。对于 C 风格语言，使用花括号有助于更清晰地在视觉上分隔语句。

通常，达到这一点是一项艰难且不容松懈的任务。希望您有同学、同事、朋友或家人帮助您完成一些练习。如果您对某些概念仍感到模糊，可能需要回去复习。迄今为止，我们已经学习了许多有趣的内容。例如，您应该能够识别以下代码是什么。为了跟随本节内容，请打开 Review_Scene 中挂载到 SomeNewClass 游戏对象上的 SomeNewClass 脚本。

```
class SomeNewClass
{
}
```

如果您理解这是 SomeNewClass 的类声明，那么您就是正确的。我们还应该知道，为了使类对 Unity 3D 有用，我们需要添加一些指令，它们将如下所示。要添加指令，我们从类声明之前开始。我们使用关键字 using，后跟库路径，并添加 UnityEngine 和 System.Collections。

```
using UnityEngine;
using System.Collections;
class SomeNewClass
{
}
```

指令允许我们的类访问 .NET 提供的工具。为了让应用程序访问磁盘上的数据存储，您需要使用类似的指令。如果您想打开到服务器的互联网连接并请求网页，您将包含 System.Net.Sockets。如果您想获取一些数据并将其保存到磁盘上的文件，您将添加 System.IO。

```
using System.IO;
using System.Net.Sockets;
```

不过，距离在 Unity 3D 中可用的类还差几个关键字。首先，我们需要使此类对 Unity 3D 的其余部分可见。要更改类的可见性，我们需要添加一些可访问性关键字。

```
using UnityEngine;
using System.Collections;
using System.IO;
using System.Net.Sockets;
public class SomeNewClass
{
}
```

我们快完成了，现在来到了一个可能令人困惑的部分。

```
using UnityEngine;
using System.Collections;
using System.IO;
using System.Net.Sockets;
public class SomeNewClass : MonoBehaviour
{
}
```

这是什么：在类标识符之后出现的 MonoBehaviour 相关内容？您应该提出这样的问题。我们将在第 6 章中更深入地解答这个问题。MonoBehaviour 是 Unity 3D 程序员编写的另一个类。SomeNewClass 现在正在从 MonoBehaviour 类继承；我们将在第 6 章中深入探讨这意味着什么。

类是 C# 的基本系统。您可以编写空类；例如，class NothingClass{} 是一个完整的类结构。您可以在类中添加单一数据类型并为其指定标识符。在此示例中，class MyData{int SomeNumber;} 是一个包含名为 SomeNumber 的单个整数值的完整对象。另一方面，除了 int NothingInParticular; 之外什么都没有的文件是没有意义的。

类也可以是一个复杂的怪物，具有许多不同的行为。一个类包含几百行甚至几千行代码并不罕见。一般做法是让类尽可能小。一旦类超过几百行，通常就需要考虑将类拆分为几个更小的可重用代码类。

目的是减少可能导致错误的代码量。复杂代码意味着难以调试的代码。

所有这些与 Unity 3D 相关的意思是，我们需要编写几个短类并将它们添加到同一个游戏对象上。任何其他编程项目也是如此。您的代码越模块化，就越容易通过创建不同的代码组合来实现复杂行为。

在 Microsoft 的 .NET Framework API 参考中搜索将帮助您查找想要添加到类中的功能。using UnityEngine; 指令使您可以访问 Unity 特定的函数。using System.IO; 使您可以访问读写本地存储的数据。在线参考将向您展示可以在 Unity 项目中包含的许多数百个命名空间。

API 浏览器位于：
https://docs.microsoft.com/en-us/dotnet/api/

您需要导航到最新的 .NET Framework 以查看可用工具，这是一个很长的列表！

### 5.2.1 模块化代码

许多不同类型的游戏使用游戏控制器在屏幕上移动角色。您可能希望重用一些代码来移动玩家的敌人。更模块化的方法提供了减少需要重写代码量的机会。

函数也是如此。与其在 Update() 函数中运行长算法，不如对算法本身进行模块化。首先，您可能有一些初始化操作，用于获取角色的网格和动画系统。这应该在单独的函数调用中完成，而不是在每帧开始时重复。我们将在 7.18 节中探讨更好的方法。

![](img/c2d973d966e3bd0374c67db0671bafd0_217_0.png)

目前，我们正在复习所学的所有不同内容。接下来，我们想要添加由 Unity 3D 程序员创建的名为 Start() 的入口点，为此，我们只需将其添加到类代码块中。

```
public class SomeNewClass : MonoBehaviour
{
    private void Start()
    {
    }
}
```

UnityEngine 库中包含一个 EventSystem，它是您正在继承的 MonoBehaviour 类的一部分。该 EventSystem 会在适当的时机向每个 MonoBehaviour 类实例发送消息，以调用各种方法，只要它们命名正确。在此示例中，Start() 是我们可以依赖作为 MonoBehaviour 子类被调用的方法。

为了回顾我们对 MonoBehaviour EventSystem 将调用的函数的理解，让我们看看 void Start() { } 的含义。关键字 void 意味着函数在调用完成时不返回任何值。您应该注意 Start() 以大写字母开头，字母大小写很重要，因为 C# 区分大小写，因此 start 和 Start 是不同的。打开和关闭的括号意味着 Start() 调用时不需要提供任何参数。

```
private void Start()
{
    Debug.Log(MyFunction(7));
}
```

```
int MyFunction(int input)
{
    return input;
}
```

如果我们检查添加的函数，就会发现我们创建了一个名为 MyFunction 的新函数。该函数返回 int，并接受类型为 int 的参数。在 Start() 函数中，我们使用来自 UnityEngine 库中 Debug 类的 Debug.Log() 函数。Start() 函数将 int 7 传递给 MyFunction() 的参数列表。MyFunction 返回值 input，然后将其发送回 Debug.Log()，Debug.Log() 将 7 发送到 Unity 3D 中的 Console 面板。

如果返回值和参数列表的任何信息令人困惑，我们将在 5.7 节中进一步详细介绍。

在继续之前，我们将添加最后一个 for 循环。如果您能猜到这段代码会在 Unity 3D 的 Console 输出面板中打印出 0 到 10，那么您做得很好。如果您能跟上这个示例，那么您在理解 C# 基础方面已经走得很远了。

```
void MyLoopFunction(int loops)
{
    for (int i = 0; i < loops; i++)
    {
        Debug.Log(i);
    }
}
```

现在我们已经掌握了大部分基础知识，是时候转向更有趣的内容，这些内容使 C# 成为一门强大的语言。使 C# 与旧编程范式不同的事实是，它是一门面向对象的编程语言。对象使编程强大，并且——如果您不完全了解——也令人困惑。

模块化是指代码可以重用或在对象之间共享的能力。这意味着您可以有一个通用的帮助器类，其中包含您打算在其他地方使用的函数。回到 Review 脚本，我们也可以从那里使用它们。





```csharp
private void Start()
{
    SomeNewClass newclass = (SomeNewClass)FindObjectOfType(typeof(SomeNewClass));
    Debug.Log(newClass.MyFunction(11));
}
```

要使这种模块化更正式，有几种策略，但我们才刚刚开始学习基础知识。每个 MonoBehaviour 也可以采用更直接的模块化方法。

```csharp
public class RotateX : MonoBehaviour
{
    void Update ()
    {
        transform.Rotate(new Vector3(1f * Time.deltaTime, 0, 0));
    }
}
```

```csharp
public class RotateY : MonoBehaviour
{
    void Update ()
    {
        transform.Rotate(new Vector3(0, 1f * Time.deltaTime, 0));
    }
}
```

```csharp
public class RotateZ : MonoBehaviour
{
    void Update ()
    {
        transform.Rotate(new Vector3(0, 0, 1f * Time.deltaTime));
    }
}
```

将上述三个脚本附加到同一个对象上，它们将各自以自己的方式影响对象的旋转。

![](img/c2d973d966e3bd0374c67db0671bafd0_219_0.png)

该对象会翻滚，仿佛这三个效果都在一个脚本中应用一样。这意味着你可以使用多个脚本来叠加多个效果。每个脚本都可以对场景中的同一个 GameObject 进行修改。

从现在开始，你将深入了解 C# 背后更有趣的功能。我们所涵盖的基础知识在大多数编程语言中都有类似的实用性。在许多不同的语言中，声明函数和变量的方式看起来都差不多。运算顺序和逻辑在大多数现代编程语言中的表现也相似。

尽量不要将自己局限于学习单一编程语言。计算机科学始终在变化。新语言不断被编写，新的商业模式依赖于了解最新进展的人。

## 5.3 继承：初探

编写完一个新类后，我们应该考虑如何概括类能做什么。当我们开始类声明时，类名后面总是会添加 ". MonoBehaviour"。这意味着我们的类正在继承另一个名为 MonoBehaviour 的类。

![](img/c2d973d966e3bd0374c67db0671bafd0_220_0.png)

在该单词上方会弹出一个带有几个有趣选项的弹出窗口。选择“转到定义”（Go To Definition）将打开 MonoBehaviour 程序集文件。这里使用的“声明”一词，与我们使用声明语句来创建新标识符时的含义相同。声明语句用于为变量分配新标识符。

```csharp
using ...

namespace UnityEngine
{
    ...public class MonoBehaviour : Behaviour
    {
        public MonoBehaviour();

        ...public bool useGUILayout { get; set; }
        ...public bool runInEditMode { get; set; }

        ...
        ...public static void print(object message);
        ...public void CancelInvoke(string methodName);
        ...public float Invoke(string methodName, float time);
        ...public void InvokeRepeating(string methodName, float time, float repeatRate);
        ...public bool IsInvoking(string methodName);
        ...public bool IsInvoking();
        ...public Coroutine StartCoroutine(IEnumerator routine);
        ...public Coroutine StartCoroutine(string methodName);
        ...public Coroutine StartCoroutine(string methodName, [DefaultValue("null")] object value);
        ...public Coroutine StartCoroutine_Auto(IEnumerator routine);
        ...public void StopAllCoroutines();
        ...public void StopCoroutine(IEnumerator routine);
        ...public void StopCoroutine(Coroutine routine);
        ...public void StopCoroutine(string methodName);
    }
}
```

这表明 MonoBehaviour 是 Unity 3D 程序员为我们编写的供我们使用的类。仔细查看 MonoBehaviour，你会发现它继承自 Behaviour。我们可以深入探究。

```csharp
using ...

namespace UnityEngine
{
    ...public class Behaviour : Component
    {
        public Behaviour();

        ...public bool enabled { get; set; }
        ...public bool isActiveAndEnabled { get; set; }
    }
}
```

看到 Behaviour，我们可以发现它也在继承另一个名为 Component 的对象。Component 继承自 Object。而 Object 不继承任何东西。程序员喜欢将为许多其他类奠定基础的类称为基类。

你还会发现，每个类中都描述了一些函数。例如，在 Behaviour 中，你会看到两个名为 enabled 和 isActiveAndEnabled 的函数。这些是 Behaviour 具有而 Component 不具备的功能。

这目前可能是一些过多的信息，但这向你展示了在 MonoBehaviour 类中可以访问的所有公共成员。更有趣的是，Behaviour、Component 和 Object 所做的一切，MonoBehaviour 也都有。每个新子类都会继承其父类的重要函数，这包括其所有祖先类。

MonoBehaviour 是一个藏匿在 DLL（动态链接库）中的类。DLL 是 Unity 3D 与你之间共享的可引用代码容器。在这种情况下，该代码是由 Unity 的工程师编写的。

using 关键字允许我们访问 MonoDevelop 所在库的内容。为了允许我们从 MonoBehaviour 继承，我们需要使用语句 `using UnityEngine;` 添加 UnityEngine 库。

在 Visual Studio 中，在“视图” >> “解决方案资源管理器”下打开解决方案资源管理器。

![](img/c2d973d966e3bd0374c67db0671bafd0_222_0.png)

然后展开“引用”层次结构，并双击选择 UnityEngine。将打开一个对象查看器面板，其中列出了 UnityEngine 库中存在的大量对象。通过右键单击 UnityEngine 对象并将其展开，将对象查看器切换到命名空间视图，以揭示 UnityEngine 中包含的所有不同对象类型。

![](img/c2d973d966e3bd0374c67db0671bafd0_222_1.png)

总结来说，UnityEngine 是由 Unity 程序员编写的一个库。该库包含 MonoBehaviour，这是一个类，我们的 C# 代码需要它来与 Unity 的游戏对象相关功能进行通信。要使用 MonoBehaviour 函数，我们告诉我们的类从它继承。带有你行为的 gameObject 将通过 MonoBehaviour 类中的代码连接到 Unity 的其余部分。

## 5.3.1 类成员

为了了解类和继承如何协同工作以创建有用的东西，我们将研究构建一个简单的角色类。为角色创建基类的一个重要原因是减少编写冗余代码的必要性。如果所有角色都会有名字，那么让所有角色都使用相同的字符串变量来存储他们的名字当然很有用。

使用程序员术语，从 'BaseCharacter.cs' 开始，用于存储游戏中所有角色共有的属性。你可以在第 5 章 Unity 项目的 Assets 目录中找到此文件。

```csharp
public class BaseCharacter : MonoBehaviour
{
}
```

这个 BaseCharacter.cs 现在是一个对象。当你声明一个类时，其标识符是用于识别该类的重要名称。class 关键字告诉计算机将以下单词作为一种新的数据类型保留。每个类的标识符基本上都会成为一个新的保留字，类似于关键字，具有特殊含义。

除了类名之外，所有包含的变量和函数都应被视为该新对象的特殊组件。封装和可访问性决定了这些包含对象可以被使用的难易程度。

Visual Studio 提供的一个有趣系统位于“项目”视图中。你可以显示正在编写的类的成员。

类的成员不仅限于其函数。任何公共变量或函数都会成为该类的可访问成员。要了解这一切如何工作，我们需要在 Visual Studio 中编写一些非常简单的类。我们稍后会回到此处。

### 5.3.1.1 继承成员

首先，在 Chapter5 Unity 项目中打开 InheritingMembers 脚本。

```csharp
public class InheritingMembers : MonoBehaviour
{
    public class Cat
    {
    }

    public class PianoCat : Cat
    {
    }
}
```

PianoCat 类继承自 Cat。从编程术语来看，PianoCat 继承自基类 Cat。到目前为止，没有什么有趣的事情发生，至少没有什么值得发布到互联网上的内容。

为了了解继承属性的含义，我们需要向 Cat 添加一些属性。让我们给基础 Cat 添加喵喵叫的能力。在 Cat 类中以 Debug.Log("Meow"); 开头。由于这是在 InheritingMembers 类中作为嵌套类发生的，Cat 和 PianoCat 都能引用此文件开头声明的库。

```csharp
public class Cat
{
    int paws = 4;
    public void Meow()
    {
        Debug.Log("Meow");
    }
}
```

```csharp
public class PianoCat : Cat
{
    public void PlayPiano()
    {
        Meow(); // inherited from Cat
    }
}
```

因此，虽然 PianoCat 在一个新函数中弹钢琴，但他也可以喵喵叫 Meow()，这是一个从 Cat 继承的函数。PianoCat 和任何其他继承自 Cat 的类都是 Cat。PianoCat 是一只 Cat。

术语 "is-a" 和 "has-a" 与面向对象编程中的组件模型和继承模型相关。PianoCat 对象 "is-a" Cat。在 Unity 中，你可以观察到场景中的游戏对象具有一个 "Transform" 组件。因此，你可以说 GameObject "has-a" Transform 组件。PianoCat 对象可以执行 Cat 能做的事情，例如 Meow()。




## 5.3.1.2 Is-A and Has-A

在创建类时，你会创建一个新对象。对象可以从另一个对象继承。一个对象可以拥有任意数量的成员。每个成员都算作类所“拥有”的东西，但它们不算作类所“是”的东西。

```
public class LaptopComponent : Component
{
}
```

/** ComputerCat Is-A Cat */
public class ComputerCat : Cat
{
    /** ComputerCat Has-A LaptopComponent */
    LaptopComponent Laptop;
}

is 关键字允许你检查一个 PianoCat 是否是 Cat。

```
Cat cat = new Cat();
PianoCat pianocat = new PianoCat();
ComputerCat computerCat = new ComputerCat();
bool pianoCatsIsCat = pianocat is Cat;
Debug.Log("PianoCat is a Cat?" + (pianoCatsIsCat ? "True" : "False"));
// PianoCat is a Cat? True
bool pianoCatsIsComputerCat = pianocat is ComputerCat;
Debug.Log("PianoCat is a ComputerCat?" + (pianoCatsIsComputerCat ? "True" : "False"));
// PianoCat is a ComputerCat False
```

上文显示，可以通过检查 pianoCat 的实例是否是 Cat 来设置 bool 值。这并不意味着 PianoCat 对象是 ComputerCat，这会返回 false。Visual Studio 也会标记此问题，因为它知道 pianoCat 永远不会是 ComputerCat。检查 Cat 是否具有各种属性是可能的，但我们需要等到关于反射的章节来遍历类的成员。

## 5.3.2 实例化

要使用这两个类，我们需要对它们做点有用的事情。在 InheritingMembers.cs 类的第一部分中，我们仍然有可以开始添加代码的 void Start()。当我们开始输入 PianoCat 时，自动完成弹出窗口会为我们提供一个 PianoCat 选项。

```
private void Start()
{
    PianoCat famousCat = new PianoCat();
    famousCat.PlayPiano();
}
```

要使用一个类，我们需要创建该类的一个实例。实例化一个类意味着从蓝图构建它。每个实例都是从类中创建的新对象；你对实例化版本所做的任何更改都仅适用于该实例。

我们创建了一个具有 PianoCat 属性的 famousCat。要让这只新猫（famousCat）弹钢琴，我们调用 PianoCat 类中找到的成员函数。famousCat.PlayPiano() 可以通过 Visual Studio 提供的方便弹出窗口轻松添加。一旦在 famousCat 后添加点运算符，我们就会得到几个选项，其中一个是 PlayPiano，但我们也获得起源于 Cat 的 Meow() 函数。

```
PianoCat famousCat = new PianoCat();
famousCat.PlayPiano();
famousCat.Meow();
```

Meow() 是 PianoCat 的成员函数，因为 PianoCat 继承自 Cat。同样，如果我们基于 Cat 创建 NyanCat 或 HipsterCat，它们也会从 Cat 继承 Meow() 函数。在 Unity 3D 中运行代码会在 Console 面板中返回预期的喵叫声。

![](img/c2d973d966e3bd0374c67db0671bafd0_225_0.png)

Cat 上还有一个 paws 数量；我们可以通过 famousCat 访问该值。在我们最初使用的类的 Start() 函数中，我们可以使用 Debug.Log() 来显示 famousCat 从 Cat 继承了多少只爪子。但是，我们忘记添加一些东西。

```
Debug.Log(famousCat.paws);
```

![](img/c2d973d966e3bd0374c67db0671bafd0_225_1.png)

将 Cat 中 paws 值的可访问性更改为 public。这样 Debug.Log 就可以从 InheritingMembers 脚本的 Start() 函数中访问 paws 值了。

```
public int paws = 4;
```

在我们最初使用的 InheritingMembers 类的 Start() 函数中，我们可以使用 Debug.Log() 来显示 famousCat 从 Cat 继承了多少只爪子。

![](img/c2d973d966e3bd0374c67db0671bafd0_225_2.png)

当你创建的任何类在类声明中添加了 : MonoBehaviour 标记时，你将继承大量函数和属性。这种继承的工作方式与 PianoCat 通过 :Cat 标记从 Cat 继承 paws 和 Meow() 的方式相同。

我们已经来到了一个想要在整个场景中搜索特定对象的地步。在这种情况下，我们应该查找场景中的每个玩家。有用的函数定义位于 GameObject 类中。我们可以使用对象的名称或标签来查找对象。如果我们想查找碰巧带有 player.cs 组件的任何对象，我们需要知道它首先附加到哪个 GameObject 上。如果我们只了解关于它的一件事，就很难知道我们要查找的对象的名称。但是，有一种更通用的方法来查找事物。

当然，我们可以直接使用 Unity 3D 的编辑器并分配标签，但我们不会学习如何仅通过代码来完成事情。在更现实的情况下，我们可以让游戏设计师为所有内容分配标签，使用 FindWithTag() 函数，然后就完成了。

为了更好地理解对象和类型，我们应该在不使用标签的情况下完成此过程。这样，我们将更多地了解定义对象和类型的内容，以及如何使用 null。null 关键字基本上意味着“无”；我们稍后将看到它的用法。

## 5.3.3 父子

要查看对象类型工作原理的示例，我们将检查两个类。第一个是 ObjectParent.cs，第二个是 ObjectChild.cs。它们都位于 Chapter5 Unity 项目的 Assets 目录中，并且一起位于 Parent_Child_Scene 中。

两个脚本都附加到 ParentChild_Scene 中的 GameObject 上。ObjectChild.cs 中的类声明应如下所示：

```
public class ObjectChild : ObjectParent
{

}
```

请注意，通常跟在冒号 (:) 后面的 MonoBehaviour 被 ObjectParent 取代。现在，为了证明子类继承了其父类中的函数，我们应该为子类添加一个可用的函数。此代码出现在父类中。

```
public void ParentAbility()
{
    Debug.Log("inheritable function.");
}
```

要查看该函数可以被 Child.cs 使用，我们将在 ObjectChild.cs 的 Start() 函数中使用它，如下所示。

```
private void Start()
{
    ParentAbility();
}
```

ParentAbility() 是父类中找到的公共函数，而不是子类中的函数。当将此脚本附加到游戏中的对象上并运行时，会在 Console 面板中生成预期的可继承函数输出。请记住，子类内部目前尚未添加任何新的成员函数或变量。如果我们继续向 Parent 添加新的公共函数，Child 将始终能够使用它们。

为了验证这一点，ObjectChild 类包含以下内容。

```
public void ChildAbility()
{
    Debug.Log("My parent doesn't get me.");
}
```

然后，检查父类是否可以使用该函数。ObjectParent 的 Start() 函数中的 ChildAbility() 函数会产生一个错误。

```
private void Start()
{
    ChildAbility();
}
```

事实证明，父类不能从子类继承。ChildAbility 在当前上下文中不存在。

![](img/c2d973d966e3bd0374c67db0671bafd0_227_0.png)

尽管该函数是公共的，但父类无法访问子类具有的函数。这是一个重要的区别。本教程的另一个主要收获是要记住，Parent 继承自 MonoBehaviour，到目前为止我们使用过的所有其他脚本也是如此。

此讨论背后的意义在于，Child.cs 拥有不仅在 Parent.cs 中找到的所有函数，还包括 MonoBehaviour 中的所有函数。还有一点需要注意：

```
public int ParentInt;
```

向 Parent 类添加公共 int 也将允许子类使用 ParentInt 变量。这包括编辑器中 Inspector Panel 可见的内容。

![](img/c2d973d966e3bd0374c67db0671bafd0_227_1.png)

ParentInt 可用，就好像它是作为 Child 的一部分声明的一样，因为它确实是。需要知道的是，对子类所做的任何更改都永远不会影响父类。继承只能单向进行：父类的子类永远无法更改父类中的函数。这种情况在现实生活中和 C# 中都很少发生。

## 5.3.4 Object

GameObject 是一个继承自 Object 的类。然后 GameObject 在 Object 中已存在的任何内容之上添加新函数。正如我们从简单的继承示例中观察到的那样，如果我们在 Object 中找到一个函数，我们可以在 GameObject 中使用它。

这意味着我们还可以使用 Object 中 Assembly Browser 内的任何有趣函数。要查看 Visual Studio 中可用的所有不同类，请选择 View->Object Browser Ctrl + Alt + J。然后在 Options 中选择命名空间。左列中有各种项目。其中有一个 UnityEngine 条目，展开它会打开数百个更多对象。在该列表中是 Object，或者更确切地说是 UnityEngine.Object。选择 UnityEngine 下的 Object，你将看到右侧面板填充 Object 中的成员。




Object 的成员也非常多，且许多看起来功能相似，只是使用方式略有不同。列表中包含一组 FindObjectsOfType 成员。

![](img/c2d973d966e3bd0374c67db0671bafd0_228_0.png)

高亮显示后，下方面板将填充一些附加信息。此处的文本由原程序员在编写函数时留在代码中的注释生成。

```
public static UnityEngine.Object[] FindObjectsOfType(System.Type type)
Member of UnityEngine.Object

Summary:
Returns a list of all active loaded objects of Type type.

Parameters:
type: The type of object to find.

Returns:
The array of objects found matching the type specified.
```

习惯在库中搜索有用的函数非常重要。你常常会在 Unity 3D 的海量资源中发现某些隐藏的解决方案。许多常见的游戏相关任务都已有现成代码，等待你在项目中使用。

理清这个思路后，我们从“我想在场景中找到一个对象，但可能不知道它叫什么”开始。基于此，我可能会寻找名为 FindObjects 的东西。我需要查找的对象将是 GameObjects，因此范围缩小了一些。在 Object 内部，我们找到一个名为 FindObjectsOfType() 的函数，这很可能就是我们要找的。其摘要写着“返回所有活动加载的 Type 类型对象的列表”。随后是一些参数和返回值。

参数是传入括号 () 中的参数。返回值意味着该函数可以赋值给变量。我们尚未涵盖完全理解所有这些内容所需的一切，但我们将展示函数的使用方法，假设你很快就能掌握。

延续上一章的 ParentChild_Scene，打开场景中挂载到 ObjectFinder GameObject 上的 ObjectFinder 脚本。在 Start() 函数中，我们需要为场景中的每个 Object 设置一个数组。使用 Object[]；方括号告诉变量这是一个数组。我们将在第 5.9 节更深入地介绍数组。然后给它起个简短的名字，比如 objects。接着，让 Object 运行其 FindObjectsOfType 函数，用场景中的每个 Object 填充我们的数组。

```
void Start ()
{
    Object[] objects = FindObjectsOfType(typeof(object));
    foreach (Object o in objects)
    {
        Debug.Log(o);
    }
}
```

FindObjectsOfType() 的工作方式与 Object.FindGameObjectsOfType() 类似，这应该很有趣。C# 中的继承使事情变得复杂而巧妙。在以下示例中请记住这种行为。不幸的是，System 包含类型 object，它与 UnityEngine.Object 类型不同（大写 O）。关键字 typeof() 将参数告知为 Object 的类型，而不是 Object 本身。这部分有点令人困惑，但我们将在第 6.5.3 节再次详细介绍。

该函数将 objects 变量赋值为场景中所有对象的数组。至于 foreach。为此，我们将重用 foreach 循环来打印出它找到的所有内容，数量相当多。

![](img/c2d973d966e3bd0374c67db0671bafd0_229_0.png)

场景中总共找到了 30 多个 Objects。这包括场景中每个 GameObject 的每个组件。Camera、light、transform 组件等都已列出。那么，我们如何找到特定的 Object，例如 Parent 或 Child 呢？

```
ObjectParent parent = o as ObjectParent;
if (parent != null)
{
    Debug.Log("FoundParent:" + parent);
}
```

对循环的添加将现在查找场景中所有 Parents。奇怪的是，这也包括 ObjectChild，因为它继承自 ObjectParent，因此被计为 ParentType。第一行 Object parent = o as ObjectParent; 称为强制转换。我们将在第 6.5.3 节再次详细了解这一点，但重要的是要知道 Object 是所有 Unity Objects 的基类，而 Parent 是 Child 继承的基类。

![](img/c2d973d966e3bd0374c67db0671bafd0_230_0.png)

NOTE: 你可以输入 Component.FindObjectsOfType()，其效果与从 Object 或 GameObjects 调用相同。继承是一个复杂的话题，目前我们只观察函数如何从父类共享到子类，但当子类尝试共享时会出现问题。我们使用过 GameObject.CreatePrimitive() 来创建立方体和球体。我们知道 Object 拥有 FindObjectsOfType，GameObject 和 Component 都可以使用它，因为继承。因此，这是否意味着 Object.CreatePrimitive 也能工作？

实际上，不会；Object 不会从其子类继承变量。在编程中，父类不会向子类学习。假设 GameObject.CreatePrimitive() 是 GameObject 中的一个函数，且 GameObject 和 Component 都继承自 Object；这是否意味着 Component.CreatePrimitive() 也能工作？同样，不会；在 C# 中，子类不喜欢共享。C# 是个相当严格的家族，但规则就是规则。

现在我们掌握了如何获取场景中的 ObjectChild 或 ObjectParent。例如，我们可以添加一个 ParentObject parent；当在场景中找到一个时，我们将 Object o 赋值给 parent。

## 5.3.4.1 类型不是对象

如前所述，Type 是赋予对象类的名称。就像元音或名词一样，type 指的是事物的分类，而非事物本身。在处理编程时，语义很重要，很容易忽略词语使用背后的含义。例如，如果我们需要告诉函数一个类的类型，不能简单地使用类的名称。

```
FindObjectsOfType(Object);
```

如果函数期望的是 Object 的类型而不是 Object 的对象，你会得到一个错误。这里有一个微妙的区别。对象的类型不是对象本身。然而，很难说“这是 Child 的类型”而不是“Child”类对象。两者使用相同的词，因此容易混淆。有一个函数可以获取对象的类型，并满足需要类型而非对象的函数。这就是 typeof(Object) 派上用场的地方。如果我们有对象 Object typeof(Object)，我们可以将 Object 放入 typeof() 函数中，并使用该函数作为 Object 的类型，而不是类 Object。

向 FindObjectsOfType() 函数提供 typeof(Object)，它将返回场景中每个 Object 实例的数组。我们可以给 ObjectFinder.cs 一个 Player 让它追踪。为了不混淆我们要找的 Player 的哪个版本，我们应该非常清楚我们要找什么。

## 5.3.5 != null

要查找带有 ObjectChild 脚本的 GameObject，请在类作用域中为 ObjectFinder 添加一个 GameObject 变量。非空检查很重要。我们将在第 5.7.4 节了解原因，但目前我们只观察其用法。

```
GameObject foundObject;
void Update ()
{
    if (foundObject == null)
    {

    }
}
```

游戏启动时，foundObject 初始未分配任何内容。由于它不是 POD（Plain Old Data，旧式普通数据），GameObject 的初始化为 null。这一点很重要，因为我们将在 ObjectFinder 脚本的 Update() 函数中检查此赋值。

```
if (foundObject == null)
{
    Object[] objects = FindObjectsOfType(typeof(GameObject));
    // a list of all game objects in the scene

    foreach (GameObject o in objects)
    {
        Debug.Log(o);
        ObjectChild child = o.GetComponent(typeof(ObjectChild)) as ObjectChild;
        if (child != null)
        {
            foundObject = o;
        }
    }
}
```

与之前的代码类似，我们使用 FindObjectsOfType，但使用 GameObject 作为类型。随后使用相同的 foreach，但使用 GameObject o 来列出数组中的每个对象。然后我们使用 ObjectChild child = o.GetComponent(typeof(ObjectChild)) as ObjectChild 来查找附加到 GameObject o 上的各个组件。

最后也是最重要的是，我们使用 if (child != null) 将 foundObject 赋值给 foreach 循环中的 o。如果 child 已赋值，child == null 语句为真。当 GameObject 没有与 GetComponent 语句匹配的组件时，assigned 被赋值为 null，或者更准确地说，child 保持为 null。

![](img/c2d973d966e3bd0374c67db0671bafd0_231_0.png)





我们可以运行游戏，并检查 foundObject 变量。我们会发现它是 ObjectChild，即场景层级中的游戏对象。

语句 (thing == null) 常用于判断某物是否已被找到。当该物不为空时，你就找到了要找的东西。这是一个可应用于多种场景的实用技巧。语句 (null != thing) 也可以使用。在某些语言中这可能执行得更快，但由于不够常用，看起来可能别扭。

### 5.3.6 我们学到了什么

使用数据查找数据是编程中常见的任务。在 Unity 3D 中，我们有大量可用的函数，使得在场景中查找对象变得非常容易。当怪物追逐玩家时，我们需要一个简单的类来让它们能够相互找到。

计算机不像我们一样使用感官。它们对游戏有另一种视角，无法与我们作为玩家对世界的感知相比。通过搜索数据和使用算法，计算机控制的角色需要一组不同的参数来运行。

从某种意义上说，计算机对游戏世界拥有完全的了解。计算机如何感知那个世界需要我们的指导。怪物理解其环境的能力取决于我们的代码。

## 5.4 实例化

在 Instantiating_Scene 中打开附加到同名游戏对象上的 Instantiating 脚本。

C# 及许多类 C 编程范式的一个重要特性是将类用作变量。当我们将类用作变量时，它会被创建为一个新对象。其中一些类是值，这意味着函数本身可以用于赋值给变量，且许多类被用作值。将类用作本身就是值的对象是面向对象编程的核心。

要使用类或对象，我们通常需要创建该类的新实例。实例化基本上是在内存中为更复杂的数据类型的类创建空间。我们以与为简单数据类型创建变量相同的方式来做这一点。但是，在向此类变量赋值时，我们需要稍微改变一下做法。

![](img/c2d973d966e3bd0374c67db0671bafd0_232_0.png)

Vector3 类位于 UnityEngine 库的核心部分。打开对象浏览器。在其中，更改选项以查看命名空间并找到 Vector3 对象。

```
Angle(UnityEngine.Vector3, UnityEngine.Vector3)
AngleBetween(UnityEngine.Vector3, UnityEngine.Vector3)
ClampMagnitude(UnityEngine.Vector3, float)
Cross(UnityEngine.Vector3, UnityEngine.Vector3)
Distance(UnityEngine.Vector3, UnityEngine.Vector3)
Dot(UnityEngine.Vector3, UnityEngine.Vector3)
Equals(object)
Equals(UnityEngine.Vector3)
Exclude(UnityEngine.Vector3, UnityEngine.Vector3)
GetHashCode()
Lerp(UnityEngine.Vector3, UnityEngine.Vector3, float)
LerpUnclamped(UnityEngine.Vector3, UnityEngine.Vector3, float)
```

选择 `Vector3` 对象后，你会发现内容按字母顺序排列，以便更容易查找。

不要让这些信息的喧嚣让你困惑。我们只需要处理其中一小部分对象就可以开始。稍后，我们将能够浏览每个 DLL 中的类，并寻找可以包含在代码中的类。

### 5.4.1 类初始化

之所以不需要为 int 或 bool 创建实例，是因为它们是系统库中内置的类型。我们每次编写新类时也会创建自己的类型。为了我们自己的游戏。是的，我们可以发明新的数据类型。例如，你需要一个玩家类型和一个怪物类型。

对于这些新类型，我们希望存储它们的健康状态，可能还有弹药。这些信息可以是任何值；然而，它们通常是 int 或 float。当然，为了存储玩家在世界中的位置，我们希望包含一个 Vector3，这表明一个类型可以包含许多其他非原始类型。最终，游戏中的一切都将拥有自己的类和类型。

在 C# 中，内置类型不需要构造函数。我们将在本章后面开始实例化对象时讨论构造函数。旧式普通数据类型（PODs）不仅包括内置类型，还包括结构体和数组。该术语来自 C++ 标准委员会，用于描述 C 和 C++ 之间相似的数据类型。该术语可以扩展到共享相同 POD 类型的 C#。

### 5.4.2 new

new 关键字用于创建对象的新实例。一些赋值给变量的数据类型不需要 new 关键字。例如，当你声明一个 int 时，只需将其设置为一个数字，如 `int i = 7;`。此声明在内存中为名为 `i` 的 int 创建空间，然后将值设置为 7。但是，对于更复杂的数据类型，如 Vector3，你可能需要提供三个不同的 float 值。Unity 3D 将 3D 向量称为 Vector3，因为其中存储了三个值：x、y 和 z。

```
// creates new int i assigns 7
int i = 7;

/* creates new int j and assigns *
 * a new int, but it's not given *
 * any value.                    */
int j = new int();
```

MonoBehaviour 的行为略有不同。MonoBehaviour 中有几个使用 new 关键字构造的结构，但 MonoBehaviour 是通过不同方法添加的组件。

与 MonoBehaviour 相关的脚本是附加到场景中 gameObject 的东西。附加到 Instantiating_Scene 中 gameObject 的 Instantiating.cs 脚本是附加到游戏对象上的。以下示例将一个示例分配给 Instantiating 脚本已附加到的同一游戏对象：

```
/* creates and assigns   *
 * Thing t to a new Thing */
Thing t = new Thing();
```

```
/* creates and assigns   *
 * Example e to new Example : MonoBehaviour */
Example e = gameObject.AddComponent<Example>();
```

所见的记法不是实例化对象的常规 C# 脚本惯例，但这没关系。C# 允许很大的灵活性，Unity 的惯例利用了这一点。上述解释将不得不等到讨论完其他几个概念后再说。重要的是要理解，创建类实例不止一种系统。

注意：Unity 3D 还具有 Vector2 和 Vector4 类型。它们的实例化方式与 Vector3 相同，但用途更具体。Vector2 只有 x 和 y 值；Vector4 在 x、y 和 z 之后有一个额外的向量 w。

通常，在 3D 空间中，你只需要一个 Vector3，但当处理称为四元数的东西时，你需要向量中的额外第四个数字；我们稍后会讨论这一点。

请记住，声明变量以类型开头，后跟我们要分配给变量的名称。通常，你会以类似 Vector3 SomeVector; 的内容开始。区别在于向变量赋值时。为此，我们以 new 关键字开头，后跟 Vector3 的初始化。

### 5.4.3 构造函数

使用派生自对象类的变量类型时，构造函数增加了一个额外但必要的步骤。对于许多类，有不同的方式可以使用构造函数对其进行初始化。大多数初始化可以在没有任何参数的情况下完成，如以下示例所示。

```
void Start()
{
    Vector3 vector = new Vector3();
    Debug.Log(vector);
}
```

类型后面的一对括号指的是构造函数，或者是在创建实例时可用于构建实例的一组参数。查看 Vector3 对象，你会在打开的窗口中看到一些名为 public Vector3(float x, float y); 和 public Vector3(float x, float y, float z); 的定义。

```
Vector3 vector = new Vector3(1.0f, 1.0f);
```

![](img/c2d973d966e3bd0374c67db0671bafd0_235_0.png)

构造函数与类同名。总是会有一个假设的 () 版本，没有用于构造的参数。可以有任意数量的备用构造函数。在此例中，为 Vector3() 创建了两个额外的构造函数。

我们还应该注意，float 是 single 的另一个名称，如在程序集浏览器中所见。我们在第 4.5 节中提到的 double 一词，用于存储值的内存空间是 single 的两倍；single 是 32 位浮点数，double 是 64 位浮点数值。

在初始化新的 Vector3 类型变量时，我们可以添加信息或参数。参数，也称为参数，是添加到函数括号中的值。不同的参数用于设置我们正在实例化的类中的变量。在 Vector3 内部，有一个 x、y 和 z 变量。就像我们一直在使用的变量一样。使用参数时，我们可以从集成开发环境 (IDE) 中获得一些指导。

在 Visual Studio 中键入时将鼠标悬停在 Vector3() 上，你将看到以下帮助对话框。

![](img/c2d973d966e3bd0374c67db0671bafd0_235_1.png)

弹出窗口指示 Vector3 有备用构造函数可用。要使用我们创建的向量，我们将 Unity 的 Transform 中的 Position 组件中的对象分配给我们刚刚分配的向量变量。此分配将把对象移动到分配的 Vector3 位置。当我们开始探索 Unity 3D 为我们编写的类时，我们将详细介绍如何知道在分配变量时组件期望什么。

```
Vector3 vector = new Vector3(1.0f, 2.0f, 3.0f);
transform.position = vector;
```

当此类附加到场景中的 Main Camera 并按下 Play-in-Editor 按钮时，我们将在 Unity 3D 中看到以下内容。注意 Inspector 中 Transform 的 Position 条目展开。





![](img/c2d973d966e3bd0374c67db0671bafd0_236_0.png)

The declaration and initialization of a new vector requires an extra step. For instance, this situation can be translated into English as follows: “I’m making a new Vector3, and I’m naming it to vector. Then I’m assigning the x, y, and z to 1.0f, 2.0f, and 3.0f. Then, I’m setting the position in the Transform component to vector.” Likewise, the shorter version could simply be “I’m setting the Position in the Transform component to a Vector3, with x, y, and z set to 1.0f, 2.0f, and 3.0f.”

**NOTE:** Natural language programming, like the English translation above, has been tried before. However, the compiler’s job would be to both interpret and translate English into byte code, and this has proven to be quite tricky. Interpretation of English is part intuition and part assumption. Neither of these abilities can be easily programmed into software to work consistently and perfectly predictably.

Various ways to program computers using different formatting options to make code more humanly readable have been tried many times. In the end, the formatting almost always ends up using more and more keywords, which restrains the programmer by taking away the options and freedoms that are allowed when fewer rules are applied.

You can also use an initialized vector without assigning it to a variable name first. This is perfectly valid; when Position in the object’s Transform component is set, it’s automatically assigned a Vector3 that’s created just for the position.

```
transform.position = new Vector3(1.0f, 2.0f, 3.0f);
```

Once a new class has been initialized, you can modify the individual variables found inside of the Vector3 class. A variable found in a class is referred to as a member variable of the class. We’ll go into more detail in Section 6.3.2 about what sort of variables and functions can be found in a class that Unity 3D has written for your benefit. To change one of these variables inside of a class, you simply need to assign it a value like any other variable.

```
Vector3 vector = new Vector3(1.0f, 2.0f, 3.0f);
vector.x = 3.0f;
transform.position = vector;
```

There's an interesting difference here. An f has been used: the 3.0f is assigned to the x member of vector. This informs the compiler that we're assigning a float type number to vector.x and not a double. By default, any number with a decimal with no special designation is assumed to be a double number type.

Some parameters for constructors could be expanded into their own scope. For some clarity, you're able to add a scope for the constructor of the Vector3() instantiation. In the scope live the parameter names that are used in the object being instanced.

```
Vector3 vector = new Vector3()
{
    x = 1.0f,
    y = 2.0f,
    z = 3.0f
};
transform.position = vector;
```

To tell Unity 3D we're assigning a float to the x member of vector, we need to add the suffix f after the number. This changes the number's type to float. This is related to type casting, which we will cover in Section 6.5.3. It's also worth noting that you're allowed to omit some initializations using this notation. In this form, x and y are left at 0.

```
Vector3 vector = new Vector3()
{
    z = 3.0f
};
transform.position = vector;
```

We can also assign POD as an object.

```
int i = new int();
Debug.Log("new int(): " + i); // new int(): 0
```

Adding this after the previous code block, we'll get 0 sent to the Unity 3D Console panel. We don't need to do things like this for all data types, but it's interesting to see that it's possible. Most data types can be initialized in this way. There are some tricky constructors, like string, which need some additional work for us, to understand the parameter list. The details here will have to wait till Section 6.4 in the book.

## 5.4.4 What We've Learned

The examples in this section created Vector3s in various ways. Setting variables in an object is controlled by how that object was written. The visibility of the variables in the Vector3 class is determined in the same fashion as we have declared variables in the objects that we have been writing. We can make changes to the x, y, and z float variables in the Vector3 class because of their public declaration.

Each nuance and use of the C# language takes some time to get used to. When certain tasks are shortened into easier-to-write code, the code ends up being harder to read. However, most of the harder tasks often have a commonly used format. These shorthand formats are sometimes called idioms.

Idioms in English do not often make the most sense when logically analyzed, but they do have specific meanings. Much like in English, programming idioms might not make sense when you look at them, but they do have a specific meaning when in use. As we make further progress, you'll be introduced to some of the more commonly used idioms in C#.

Complex objects like MonoBehaviours require several steps for the Editor and Game to come together. For this reason, MonoBehaviours do several things behind the scenes that take care of special case constructors. When you drag a script onto a game object in the scene it's not simply calling on a Constructor to attach the script. Updating the UI (user interface), creating meta files, and the like also need to take place. None of this is required of the scripts you're going to be writing, but it's important to know why we don't use new when instantiating a MonoBehaviour derived class.

## 5.5 Static

Open the Chapter 5 Unity Project's Static_Scene and open the Static script on the game object of the same name. The static keyword is a keyword that ties all instances of a class together. This allows all instances of a class to share a common variable or function. When you see static next to a function, this means you don't need to make a new instance of the class to use it. Because static functions and variables are class-wide, we access them in a slightly different way than an instance of a variable or function.

There is a static function found inside of Input called GetKey(), which we will use. The last keyword is bool, after public and static. We've seen bool before, but this is used as a return type. When we write our own functions, we'll also include our own return type, but just so you know, return types are not limited to bool. Functions can return any data type, and now we'll take a look at how this all works.

### 5.5.1 A Basic Example

Let's start with the Static_Scene in Chapter 5 Unity Project and open the Static script attached to the Static Game Object in the scene. The code here will send the following to the Console panel in Unity 3D.

```
void Update()
{
    bool aKey = Input.GetKey(KeyCode.A);
    if (aKey)
    {
        Debug.Log("aKey");
    }
}
```

The KeyCode object has a public variable for each key on your computer's keyboard. The Input.GetKey() function returns the bool value based on which the key is checked in the KeyCode object. We assign the bool aKey to the returned value from the Input.GetKey(KeyCode.A) function.

The statement for if (aKey) executes the Debug.Log("aKey"); which then prints out "aKey" to the Unity Console window. The GetKey() function is a member of the Input class and is accessed by using the dot operator (.). Now that we're reading libraries we need to know how to get to the members of the classes we're looking at. Peek at the definition and you'll see other static accessible members in the Input class.

```
public static bool GetKey(KeyCode key);
... public static bool GetKeyDown(KeyCode key);
... public static bool GetKeyDown(string name);
... public static bool GetKeyUp(KeyCode key);
... public static bool GetKeyUp(string name);
... public static bool GetMouseButton(int button);
... public static bool GetMouseButtonDown(int button);
... public static bool GetMouseButtonUp(int button);
... public static bool GetJoystickButtonUp(int button);
... public static bool GetJoystickButtonDown(int button);
... public static void TouchGetTouch(int index);
... public static bool IsJoystickPreconfigured(string joystickName);
... public static void ResetInputAxes();
```

We've shown public static bool GetKey(KeyCode key) as the function's definition. You'll notice that we never made an instance of Input. To use the Input class, we didn't need to create an Instance of the Input object first. The static members of a class don't need to be initialized before they're used.

This process provides us with the beginnings of a player controller script. Filling in the rest of the WASD keys on the keyboard will allow you to log the rest of the most common movement keys on your keyboard. The Input class is found in UnityEngine that was included in this class with the using UnityEngine directive at the top of the class.

From previous chapter lessons, you might imagine that we'd need to create an instance of Input to make use of its member functions or fields. This might look like the following:

```
Input input = new Input();
bool aKey = input.GetKey(KeyCode.A);
```

![](img/c2d973d966e3bd0374c67db0671bafd0_239_0.png)

While this syntactically makes sense, and the practice so far has been to make an instance to use its members. The GetKey() function is static, so we get an error when we try to use a static function. This will make more sense once we write our own static function later in this chapter.

![](img/c2d973d966e3bd0374c67db0671bafd0_239_1.png)

When we check for any functions in the input object after it's been instantiated, we won't find much. The only things available are universal among all things inheriting from the object class.

The lack of functions or variables is because all the functions and variables have been marked as static, so they're inaccessible through an instance of Input. Statically marked functions and variables became inaccessible through an instance. This inaccessibility is related to an object's interface and encapsulation. This doesn't mean that they are completely inaccessible, however, but to see them, we'll need to write our own class with our own functions and variables.





## 5.5.2 静态变量

让我们从一个简单的概念开始：静态变量。沿用我们之前的烤面包机类比，工厂中制造的每台新烤面包机都有唯一的身份。每个制造出的单元都会有不同的序列号。一旦进入某人的家中，烤面包机被使用的次数、它们何时被打开并开始烤面包，以及它们在世界上的位置，都各自独特。它们共享的是存在的烤面包机总数。

static 关键字意味着函数或变量对其声明所在的类是全局的。为了说明这一点，通过将变量声明为 static，例如 static int i;，你表示想要使用 int i，而无需创建变量所在类的实例。对类的每个实例都唯一的变量称为实例变量。类的所有实例都会共享静态变量的值，无论它们的实例化值如何。

如果我们创建一群僵尸，可能会发现维持一定数量的僵尸很重要。太多的话，计算机会跟不上；太少的话，玩家会到处找不到射击目标。为了方便起见，我们可以让每个僵尸与所有其他僵尸建立心灵感应连接。程序员会称其为静态变量或静态函数。

正如我们所见，变量通常生命短暂且相互隔离。例如，在强大的 for 循环中使用的变量仅存在于 for 循环的代码块内。一旦循环结束，for 循环中的变量就不再使用，也无法在循环外访问。

```
for (int i = 0; i < 10; i++)
{
    Debug.Log(i); // prints 1 to 10
}
// i no longer exists.
Debug.Log(i); // i is undefined.
```

现在我们基于类创建对象，需要让这些类以更方便的方式相互交互。为了跟踪场景中不死僵尸的数量，我们可以让玩家来跟踪；每当创建或销毁一个僵尸时，都可以向玩家发送一条消息。

让 Player 类来跟踪重要的僵尸数据很别扭。与僵尸相关的数据应保留在僵尸类中，不相关的类不应该以这种方式相互依赖。你的代码越分散，调试时遇到的问题就越多。创建自包含的类很重要，可以防止形成相互依赖的代码网络，有时被称为意大利面条代码。

请记住，当创建对象时，它是从单个原始蓝图实例化的，该蓝图可以包含类中每个实例之间共享的一些变量。使用静态变量，实例化的情况可以与蓝图通信，从而从中创建的任何新实例之间建立共同连接。

### 5.5.2.1 基本示例

```
public class Zombie : MonoBehaviour
{
    public static int numZombies;
    void Start ()
    {
        numZombies++;
    }
}
```

在这里，在一个看起来相当简单的僵尸类中，我们在标识为 numZombies 的 int 之前放置了 static 关键字。这条语句将 int numZombies（通常仅限于此类）转换为在所有僵尸之间共享的 int。随着 Unity 3D 创建更多僵尸，每个僵尸在类被实例化后都会调用一次其 Start() 函数：numZombies 递增 1。

![](img/c2d973d966e3bd0374c67db0671bafd0_241_0.png)

将上述代码附加到一组不同的胶囊上后，我们将能够更好地通过代码查看场景中有多少僵尸。只需确保每个胶囊都附加了僵尸脚本即可。

```
void Start ()
{
    numZombies++;
    Debug.Log(numZombies);
}
```

每个 Zombie 的 Start() 函数中的 Debug.Log() 函数会打印出 numZombies 的值。每个新的 Zombie 实例都会递增同一个 numZombies 变量。

![](img/c2d973d966e3bd0374c67db0671bafd0_241_1.png)

通过了解周围有多少僵尸，你可以改变僵尸的行为，也许会让它们更具攻击性。也许只有在生成五个僵尸后，它们才会聚在一起表演一段舞蹈。拥有共享属性使跟踪类似变量变得容易得多。

当运行相同的代码但在 numZombies 变量前没有 static 时，结果如下：

![](img/c2d973d966e3bd0374c67db0671bafd0_242_0.png)

numZombies 的值对僵尸类的每个实例都是独立的。当创建每个新的 Zombie 实例时，其 numZombies int 会独立初始化为 0。当在每个僵尸实例中调用 Start() 函数时，numZombies 值会独立地从 0 递增到 1。因此，当 white、rob 和 stubbs 调用各自的 Start() 函数时，它们各自的 numZombies int 实例会被递增，numZombies 不会为所有僵尸递增，因为它不是 static 的。

这是一个有趣的概念。到目前为止，我们一直将类视为封装的独立实体。使用 static 关键字，有一种方法可以通过变量让分离的对象相互连接。这就引发了一个问题：函数也能这样做吗？

## 5.5.3 静态函数

静态函数代表其所属类的所有实例行动。它们仅与类的静态变量一起工作。如果我们用一个新的静态函数扩展僵尸类，就可以使用僵尸类来调用可以读取静态变量的静态函数。为了使静态函数对其他类可访问，我们还需要将静态函数设为 public。

```
public static void CountZombies()
{
    Debug.Log(numZombies);
}
```

然后我们将添加对 Zombie.CountZombies(); 的调用，以便在静态类的 Update() 函数中找出已创建多少僵尸，方法是将其添加到 if (aKey) 代码块中。

```
bool aKey = Input.GetKey(KeyCode.A);
if (aKey)
{
    Zombie.CountZombies();
}
```

现在，当键盘上的 A 键被按下时，我们会在控制台面板中打印出一个计数，指示场景中僵尸的数量，并伴随 Debug.Log("Akey"); 控制台日志。

![](img/c2d973d966e3bd0374c67db0671bafd0_243_0.png)

打印出的数字来自对 Zombie 的 `public static void CountZombies();` 函数调用，而不是来自场景中附加到胶囊上的任何僵尸类实例。

要调用静态函数，你使用类名，而不是由僵尸类创建的实例化对象的名称。如你所见，类标识符的使用方式不止一种。到目前为止，我们主要使用类名来创建该类的实例。使用静态函数或变量时，类标识符用于访问该类的静态成员。

## 5.5.4 综合示例

要使用我们的僵尸构建一个简单的示例，我们希望它在场景中追逐玩家。为此，我们将打开 Chapter5 项目中的 Zombie_Scene，并添加到我们一直在使用的僵尸脚本中。场景中 Robo 角色附加了一个 Player 脚本。为了找到玩家，我们将使用与之前相同的技术，即使用 FindObjectsOfType()。

```
public Player player;
private void Update()
{
    if (player == null)
    {
        /* Find the player */
        player = FindObjectsOfType(typeof(Player)) as Player;
    }
}
```

一旦我们掌握了附加到 Player GameObject 上的脚本，现在就可以添加一个方法来移动我们的僵尸到玩家处。为了使用 MoveToPlayer 函数，我们将以下内容添加到 Update() 中。

```
if (player != null)
{
    MoveToPlayer();
}
```

通过检查玩家不为 null，我们确保对玩家对象的引用存在且不为 null。开始时，我们的 MoveToPlayer 将如下所示：

```
void MoveToPlayer()
{
}
```

如果你还记得我们为 MoveToPoint 脚本使用的系统，我们在这里也会做同样的事情。

```
void MoveToPlayer()
{
 Vector3 playerPos = player.gameObject.transform.position;
 Vector3 towardPlayer = playerPos - transform.position;
 transform.position = Vector3.Lerp(transform.position, playerPos, Time.deltaTime);
 Quaternion direction = Quaternion.LookRotation(towardPlayer, transform.up);
 transform.rotation = Quaternion.Slerp(transform.rotation, direction, Time.deltaTime * 5f);
}
```

此时，按下编辑器中的播放按钮应该会有一群僵尸向玩家行进。

![](img/c2d973d966e3bd0374c67db0671bafd0_244_0.png)

既然僵尸已经在移动，是时候让玩家移动了。为此，我们将使用简单的 WASD 来移动机器人。

```
public class Player : MonoBehaviour
{
 void Update()
 {
 bool w = Input.GetKey(KeyCode.W);
 bool a = Input.GetKey(KeyCode.A);
 bool s = Input.GetKey(KeyCode.S);
 bool d = Input.GetKey(KeyCode.D);
 }
}
```

接下来，为输入的 x 轴和 y 轴创建一个值。这些值用于添加到角色的位置上。




float xAxis = 0;
float yAxis = 0;
```

接下来，我们将使用为输入创建的布尔值，并用它们来对每个轴进行加减。

```
if (w)
{
    yAxis += 1;
}
if (a)
{
    xAxis -= 1;
}
if (s)
{
    yAxis -= 1;
}
if (d)
{
    xAxis += 1;
}
```

最后，我们将新值应用到我们想要移动的方向上。transform 组件具有 forward 值以及 right 值。当按键按下时，将这些值乘以 +1 或 -1。如果没有按键按下，则将 forward 或 right 值乘以 0，这不会向当前方向添加新值。

```
Vector3 direction = transform.position;
direction += transform.forward * yAxis;
direction += transform.right * xAxis;
```

一旦我们有了一个表示我们想去向的向量，就可以将其应用到我们当前所在位置。

```
transform.position = Vector3.Lerp(transform.position, direction, Time.deltaTime * 5f);
```

接下来，为了让机器人使用 Q 和 E 进行旋转：

```
bool q = Input.GetKey(KeyCode.Q);
bool e = Input.GetKey(KeyCode.E);
float rot = 0;
if (q)
{
    rot -= 10;
}
if (e)
{
    rot += 10;
}
transform.Rotate(new Vector3(0, rot, 0));
```

我们处理旋转的方式与处理定位的方式非常相似。

## 5.5.5 我们学到了什么

使用静态函数无疑会在对类已经复杂的理解之上增加一层独特的复杂性。类不仅有彼此通信的函数，还可以共享信息。

只有当同类型的所有类都需要共享一个共同参数时，才应该使用静态变量。静态函数也是如此。我们将在第 6.11 节中进一步探讨静态函数如何提供帮助，届时我们将回到一些更复杂的行为，但目前我们就到这里。

向前看，我们要牢记 C# 有静态变量和函数是出于特定原因。还有效率和优化方面的考虑需要牢记。例如，玩家的 transform.position 对每个僵尸都是相同的。每个僵尸不需要为玩家拥有自己的实例变量。我们本可以轻松地将玩家类中的 `Vector3 position;` 转换为静态值。

```
public static Vector3 position;
```

然后，僵尸可以以如下方式使用静态 `Vector3 position;` 变量。

```
Vector3 direction = (Player.position - transform.position).normalized;
float distance = (Player.position - transform.position).magnitude;
```

这当然可行，并且可能被认为更易于阅读。这甚至会使 GameObject player; 过时，因为 Player.position 是静态值，而且你一开始就不需要使用 GameObject.Find()。在查看代码并发现使其更高效、更易读的新方法时，应该考虑这种优化。

## 5.6 构建游戏——第 3 部分

在之前的游戏构建章节中，我们首先在第 4.3 节中查看了角色移动。然后在第 4.10 节中查看了发射弹丸。不动的红色方块在快速发射导弹发射器面前毫无机会。为了增加挑战性，目标应该移动并还击。

首先，我们需要一个系统让我们的坏人能够找到玩家。我们刚刚介绍了静态，这是存储变量以供任何人访问的好方法。

### 5.6.1 玩家

```
public class Player : MonoBehaviour
{
    public static GameObject ThePlayer;

    private void Start()
    {
        ThePlayer = this.gameObject;
        // assign the static
        // to this gameObject
    }
}
```

静态变量对任何其他对象都可访问。这使坏人能够找到玩家。场景中的 Start() 函数在场景中任何其他对象调用第一个 Update() 之前完成。

### 5.6.2 移动器

```
private GameObject _Target;
protected GameObject Target
{
    get
    {
        if (_Target == null)
        {
            // find the player, keep
            // a reference to it.
            _Target = Player.ThePlayer;
        }
        return _Target;
    }
}
```

在 Mover.cs 脚本中，我们将使用 Player.ThePlayer 变量并将其作为局部变量保留。为了限制问题，使用了一个访问器，其中排除了 set 语句。

```
protected virtual void Update()
{
    if (Target == null)
        return;
    Vector3 TargetDirection = GetDirection(Target);
    MoveTo(TargetDirection);
    LookAt(TargetDirection);
}
```

在玩家消失或为 null 后停止追踪目标时，我们通过 null 检查停止 Update()。只要 Target 不为 null，我们就获取 TargetDirection，然后对 TargetDirection 调用 MoveTo() 和 LookAt()。

```
private Vector3 GetDirection(GameObject target)
{
    Vector3 myPosition = transform.position;
    Vector3 otherPosition = target.transform.position;
    return otherPosition - myPosition;
}
```

GetDirection() 函数返回指向给定 GameObject 的 Vector3。此值由随后的 MoveTo() 和 LookAt() 函数使用。方向在每次更新期间可能会发生变化，因此在 Update() 函数开始时刷新。

```
private void MoveTo(Vector3 targetDirection)
{
    Rigidbody rb = GetComponent<Rigidbody>();
    rb.AddForce(targetDirection, ForceMode.Force);
}
```

MoveTo() 函数在目标方向施加力。获取附加到玩家的刚体组件，并朝该方向给它一个推力。刚体有一些设置需要检查，以确保此操作顺利进行。

![](img/c2d973d966e3bd0374c67db0671bafd0_248_0.png)

胶囊碰撞体和刚体协同工作。碰撞体为刚体提供形状，然后刚体为碰撞体提供质量和阻力等物理属性。此处将阻力设置为 1，以确保坏人不会像在冰上滑行一样。

```
private void LookAt(Vector3 targetDirection)
{
    Quaternion look = Quaternion.LookRotation(targetDirection);
    transform.rotation = Quaternion.RotateTowards(transform.rotation, look, 15f);
}
```

我们要做的最后一件事是转动坏人，让他面向玩家。Quaternion 中的 LookRotation() 函数为我们提供一个旋转值。然后我们将观察方向传入 RotateTowards() 函数。结果被赋值给坏人的旋转值。

### 5.6.3 射手

继承意味着我们不需要复制太多代码。尽管我们可以看到在非常相似的类之间可能存在一些重叠。ProjectileWeapon 类并不复杂。但我们仍应观察一些优化。

```
public class Shooter : Mover
{
    public GameObject ProjectileObject;
    public GameObject ProjectileStart;
    public AudioClip BlasterShotClip;
    private float NextTime;
    public float RateOfFire;
}
```

Shooter 继承自 Mover。我们还看到一些看起来是从 ProjectileWeapon 类复制出来的成员。确实如此。无论如何，我们继承自 Mover 是出于更具体的原因。

```
protected override void Update()
{
    base.Update();
    ShootAt();
}
```

在 Mover 中，Update() 函数是一个受保护的虚函数。这并不改变它在游戏的 Update() 循环期间由 MonoBehaviour 调用这一事实。我们通过使用 Mover 的 base.Update() 来利用这一点。Shooter 继承了 MoveTo() 和 LookAt() 函数。在调用 base.Update() 之后，我们接着调用 ShootAt() 函数。

```
private void ShootAt()
{
    if (Time.time > NextTime)
    {
        NextTime = Time.time + NextShot(RateOfFire);
        Vector3 pos = ProjectileStart.transform.position;
        Quaternion rot = ProjectileStart.transform.rotation;
        Instantiate(ProjectileObject, pos, rot);
        GetComponent<AudioSource>().PlayOneShot(BlasterShotClip);
    }
}
```

这里的一个小变化是 ShootAt() 与 ProjectileWeapon 类中的 Update() 循环具有相同的设置。我们排除了关键的 Input.GetMouseButton() 检查，以查看是否正在按下鼠标右键。

![](img/c2d973d966e3bd0374c67db0671bafd0_249_0.png)

Shooter 的脚本组件具有大幅降低的射速。一旦场景中有多个武器，游戏结束得会快得多。如果所有弹丸都瞄准玩家，尤其如此。




## 5.6.4 物理设置

![](img/c2d973d966e3bd0374c67db0671bafd0_250_0.png)

为了让物理效果保持可控，坏人和玩家身上的碰撞体都被设置为 Target 标签。弹丸被设置为 Projectile 标签。标签允许过滤器给予物理效果一定的余地，以便特定对象可以穿过某些碰撞体并击中其他对象。在上方的网格中，Projectile/Target 复选框已被勾选。这意味着弹丸只能接触目标。Target/Target 复选框也被勾选，以防止角色互相穿过。

![](img/c2d973d966e3bd0374c67db0671bafd0_250_1.png)

起点被放置在远离角色的位置。这是为了确保弹丸在实例化时不会接触 BadGuy 或玩家。z 轴（蓝色箭头）指示起点的前进方向。

![](img/c2d973d966e3bd0374c67db0671bafd0_251_0.png)

一旦场景中有几个以上的射手，就会发生大量误伤。我们可以添加更多物理过滤器来防止这种情况，但在玩家也被消灭之前，最好先享受片刻疯狂的爆炸。

## 5.6.5 我们学到了什么

物理层、继承以及简单的小型类是快速构建有趣游戏的关键。将 ProjectileWeapon 设计得更加模块化和可重用可能是值得的，但代码在类之间很容易复制和粘贴。

处理多种职责的单体类很笨重。创建职责较少的小型类允许我们将多个行为附加到 GameObject 上。小型类使添加新的行为层变得容易得多。

这里我们看到了许多术语，这些术语尚未得到更正式的讲解。理解代码在比我们在这里看到的更多情况下的工作原理很重要。这个项目只是无限可能性中的一个示例。

## 5.7 跳转语句和返回

请跟随 Chapter5 Unity 项目中的 JumpStatements_Scene Unity 3D 场景进行操作。然后打开场景中 JumpStatements 游戏对象上的 JumpStatements 脚本。假设你正在大量美术工具中寻找特定颜色的蜡笔。抓起一把又一把不同的铅笔和钢笔后，你找到了想要的蜡笔，并停止翻找其余的工具盒。你刚刚使用了一条跳转语句，并带着心仪的彩色蜡笔回到了工作中。

在遍历对象列表时，break 和 continue 关键字特别有用。与 return 类似，这些关键字会停止函数的进一步执行，或跳转到同一函数的不同部分。return 还具有带值退出函数的附加功能。我们之前简要地看过这些关键字，但深入理解 break、continue 和 return 在实际中的用法很重要。

continue 关键字从循环顶部重新启动循环，然后继续执行函数，而 break 则完全停止代码块。

## 5.7.1 返回

我们需要喜爱 return 关键字。这个关键字将函数变成数据。在它起作用之前，需要满足几个条件。迄今为止，我们一直使用 void 关键字来声明函数的返回类型。这看起来如下代码片段所示。

```
void Function()
{
}
```

在这种情况下，使用 return 很简单。

```
void MyFunction()
{
    // code here...
    return;
}
```

这个函数返回 void。这个语句有更深层的含义。当实际返回一个真实值（即非 void 的值）时，返回值的意义就更大了。让我们看看一个更有意义的函数。

函数声明开头的 void 关键字意味着该函数没有返回类型。如果我们更改声明，需要确保有一个与声明匹配的返回值。这可以像下面的代码片段一样简单。

```
int MyIntFunction()
{
    //return 1.0f;
    return 1; // 1 is an int
}
```

这个函数返回 int。声明带有返回值的函数要求返回类型与声明匹配。使用函数时，应将其视为与函数返回类型匹配的数据类型。

### 5.7.1.1 基本示例

这是一个快速复习类，其中在 `Start()` 函数中声明了一个名为 `int MyNumber()` 的函数。

```
int MyNumber()
{
    return 7;
}

void Start()
{
    int a = MyNumber();
    Debug.Log(a);
}
```

当此代码块在场景中执行时，7 会打印到控制台面板。调用 MyNumber() 函数时，它返回了 7。当我们向函数添加一些参数时，可以使 return 语句更加有用。

```
int MyAdd(int a, int b)
{
    return a + b;
}
```

```
void Start()
{
    int add = MyAdd(6, 7);
    Debug.Log(add);
}
```

在此片段中，我们有 `int MyAdd(int a, int b)`，然后将其赋值给 `Start()` 函数中的 `int a`。运行时，这会向控制台打印 13。我们可以跳过一步，使代码更简短。

```
Debug.Log(MyAdd(11, 12));
```

这段代码会在控制台面板中打印相同的 13，并应清楚表明函数可以轻松用作一个值。

## 5.7.2 返回对象

当函数开始返回比简单数字更有实质内容的东西时，我们就能从中获得更有趣的东西——这将是 return 的更重要用途。

![](img/c2d973d966e3bd0374c67db0671bafd0_254_0.png)

在 Chapter5 Unity 项目的 JumpStatements_Scene 中，我们有一个单一的僵尸。在 JumpStatements 游戏对象上的 JumpStatements 脚本中，我们将添加一个返回 Zombie 类型的函数。

```
Zombie GetZombie()
{
    return (Zombie)FindObjectOfType(typeof(Zombie));
}
```

向 Start() 函数中添加 Debug.Log(GetZombie());，Unity 3D 的控制台面板将收到以下文本。

> ZombiePrimitive (Zombie)
> UnityEngine.Debug:Log(Object)

## 5.7.3 类即类型

返回 Zombie 的我们的函数位于 Unity 3D C# 默认模板的末尾。我们将函数命名为 GetZombie()，并使用 GameObject 中提供的一个名为 FindObjectOfType() 的简单函数，该函数需要一个类型来返回。我们创建的不同类将成为新类型。就像 int 是一种类型一样，Zombie 现在是一个我们在名为 Zombie 的新类中创建的类型。我们创建的每个类都是如此，它们都是类型。

为了向 FindObjectOfType() 函数告知类型，我们使用 typeof(Zombie) 函数，这告诉函数我们要查找的是 Zombie 类型，而不是一个实际的僵尸。告诉别人我们想要一种僵尸类型的东西，而不是特定的僵尸，这之间有微妙的差别。我们将在第 6.5.3 节中详细探讨类型，该节专注于处理类型，但我们更感兴趣的是 return，因此我们将回到该主题。

```
public Zombie myZombie;
Zombie GetZombie()
{
    return (Zombie)FindObjectOfType(typeof(Zombie));
}

void Update()
{
    Debug.DrawLine(transform.position, myZombie.transform.position);
}
```

我们将在类中保留一个名为 myZombie 的变量，并在 Update() 中从 transform.position 绘制一条线到 myZombie.transform.position。Debug.DrawLine() 从一个位置开始并到达另一个位置。第二个位置是一个函数的 transform.position。

```
myZombie = GetZombie();
Debug.Log(myZombie);
```

在 Start() 函数中，GetZombie() 函数将 myZombie 变量赋值。在编辑器中运行场景时，查看场景面板，你会看到一条白线在推针和添加了 Zombie 组件的 Zombie Primitive 之间绘制出来。

![](img/c2d973d966e3bd0374c67db0671bafd0_255_0.png)

另一种可能的方法是询问场景中有多少个僵尸。如果有僵尸，则获取一个来绘制一条线。使用以下方法，我们使用静态 numZombies 来计算场景中有多少个僵尸。然后我们使用 GetZombie() 作为一个对象，绘制一条线到它返回的 Zombie 的位置。

```
if (Zombie.numZombies > 0)
{
    Debug.DrawLine(transform.position, GetZombie().transform.position);
}
```





这意味着 `GetZombie().transform.position` 返回的值，就好像该函数本身就是僵尸一样，这会带来一些有趣的后果。让类，或者更确切地说是对象，相互通信是任何编程语言中特别重要的功能。通过函数访问另一个类的成员，只是我们的对象相互交流的一种方式。

如果场景中没有僵尸，这种对函数的依赖就会失效。如果在代码运行时通过在 Inspector 面板中取消勾选来停用僵尸，会发生什么呢？

![](img/c2d973d966e3bd0374c67db0671bafd0_256_0.png)

在游戏运行时在此处取消勾选会立即出现错误。

> NullReferenceException: 对象引用未设置到对象的实例
> JumpStatements.Update () (at Assets/JumpStatements.cs:103)

当函数的返回类型没有可返回的内容时，就会发生 Null Reference 异常。错误对性能不利，我们应该更有效地处理问题。我们需要使对函数的使用更加健壮。同样，如果在游戏运行时删除 ZombiePrimitive，也会出现此错误。

> MissingReferenceException: 类型为 'Zombie' 的对象已被销毁，但你仍在尝试访问它。
> 你的脚本应该检查它是否为 null，或者你不应该销毁该对象。

如果我们需要添加一个检查以查看 Zombie 是否为 null，这样做将避免向 `Debug.DrawLine()` 函数提供不存在的数据。我们可以保留一个 Zombie 变量，并每帧检查该变量是否不为 null。更好的做法是，我们可以将以下代码添加到 Zombie 脚本中。

```
private void OnDestroy()
{
    numZombies--;
}
```

上述代码会递减 `numZombies` 静态值。这意味着检查僵尸数量是否大于 0 将返回 false，当最后一个僵尸消失时，我们将停止绘制线条。

## 5.7.4 元组

像 Lua 这样的各种语言允许从函数中返回多个值。对于 C# 来说，要返回一个僵尸和一个数字，你需要创建一个包含僵尸和数字的结构体。

```
struct ZombieNumber
{
    public Zombie Zombie;
    public int SomeNumber;
}
```

```
ZombieNumber ReturnZombieAndNumber()
{
    ZombieNumber zombieNumber = new ZombieNumber();
    zombieNumber.Zombie = (Zombie)FindObjectOfType(typeof(Zombie));
    zombieNumber.SomeNumber = 1;
    return zombieNumber;
}
```

每次函数需要返回各种信息时都要创建并填充结构体，这会很麻烦。最终填充大量结构体会变得混乱；每个结构体都成为一种新类型。上面的代码确实返回了所需的结果：

```
ZombieNumber zn = ReturnZombieAndNumber();
Debug.Log("Zombie: " + zn.Zombie + " Num:" + zn.SomeNumber);
// Zombie: ZombiePrimitive (Zombie) Num:1
```

使用元组（或称 "too-ple"）可以避免为返回多个值而创建额外的结构体。元组是一种类似于结构体的、用名称组织数据的系统。当返回元组时，函数的返回值会发生很大变化。

```
(Zombie zombie, int number) ReturnsTuple()
{
    Zombie z = (Zombie)FindObjectOfType(typeof(Zombie));
    int n = 1;
    var zombieNumber = (zombie: z, number: n);
    return zombieNumber;
}
```

元组值看起来很像函数的参数签名，而不是 void 或某个类型。语法的工作方式相同，即类型后跟标识符。上面的元组是 (Zombie zombie, int number)，这意味着调用函数时将返回一个 Zombie 和一个 int。

```
var zn = ReturnsTuple();
Debug.Log("Zombie: " + zn.zombie + " Num:" + zn.number);
// Zombie: ZombiePrimitive (Zombie) Num:1
```

调用函数时，数据将作为 var 存储。var 类型是即时类型，因此 var 可以接受几乎任何类型的值。一旦赋值，其类型就被确定。在 var zn = ReturnsTuple(); 的情况下，var zn 现在是一个包含来自 ReturnsTuple() 函数的僵尸和数字的类型。

```
(string outString, int outInt, float outFloat ) ReturnsStringIntFloat()
{
    return (outString: "SomeString", outInt: 1, outFloat: 1f);
}
```

Visual Studio 在你输入时会帮助填充元组。

```
return (outString: inString, ),
(string outString, int outInt, float outFloat)
```

元组要求你用冒号填写输出标签。这些有点像可选参数，将在后面的章节中介绍。元组中存储的值可以从 var 中解构，但打印时包含的数据会被识别，如下所示：

```
Debug.Log(ReturnsStringIntFloat());
// (SomeString, 1, 1)
```

元组通过将数据组合成即时类型，具有多种用途。元组作为简单返回值的用法只是元组的几种用途之一。我们将在深入第 8.8 节的 Linq 后再回到此话题，因为其中涉及复杂的技巧。

## 5.7.5 Null 并非 Void

void（即无）和 null（更像是“非某物”）之间存在概念上的区别。void 一词意味着没有呈现任何东西的意图，而 null 暗示可能存在某物。我们可以添加 if (target != null)，并可以说 target 可以为空，也可以是 Zombie。当 target 不是僵尸时，target 为 null；当它存在时，它就是 Zombie。

```
Zombie target = GetZombie();
if (target != null)
    Debug.Log(target);
```

我们可以添加 if(target != null)——用更易读的英语来说就是“如果目标不为 null”——然后有条件地执行以下代码块。在有目标的情况下，我们可以从摄像机的 transform.position 绘制一条线到目标的 transform.position。这段代码缓解了错误，因此我们不必担心向 Draw.DebugLine 发送会导致错误的 null 引用。

## 5.7.6 我们学到了什么

返回类对象的函数非常有用。与类关联的属性可以通过返回该类的函数来访问。有各种不同结果的跳转语句。

return 语句在跳出函数时有明确的目的。并非所有 return 跳转语句都需要后跟一个值。如果函数声明为 void MyFunction()，则 return 语句只需是 return;，后面不需要跟任何值。

我们将在后面的章节中介绍更多跳转语句。

## 5.8 数组：初探

打开 ArraysAFirstLoop_Scene 场景，并在场景中打开 ArraysAFirstLoop 脚本。数组是组织良好的数据列表。可以把它想象成一个从零开始的编号列表，每次向列表中添加内容时就会多出一行。数组在许多情况下都很有用，因为它们被视为一个整体数据块。

例如，如果你想存储一堆高分，你会想使用数组来完成。最初，你可能想要一个包含 10 个项目的列表。理论上，你可以使用以下代码来存储每个分数。

```
int score1;
int score2;
int score3;
int score4;
int score5;
int score6;
int score7;
int score8;
int score9;
int score10;
/* if you've guessed there's a much better way
 * to store lots of data like that then
 * you'd be correct.
 */
```

更糟糕的是，如果你需要处理每个值，你需要创建一组按名称处理每个变量的代码。要检查 score2 是否高于 score1，你需要专门编写一个函数来检查这两个变量，然后再交换它们。幸好有数组。

### 5.8.1 固定大小数组

数组可以初始化为固定大小数组，或者创建为可调整大小的数组；我们将在第 5.12 节中介绍这些类型的数组。固定大小数组更容易创建，因此我们将先介绍它。动态数组需要一个更有趣的步骤，即在使用之前先实例化数组对象。

总的来说，数组是计算机编程的基础部分。没有数组，计算机就无法发挥其擅长的事情：快速且一致地重复执行简单任务。我们将在第 5.11 节和第 5.12 节中介绍几种不同类型的数组，并将从最简单的类型开始：固定大小数组。

### 5.8.1.1 基本示例

让我们从 Arrays 项目开始并打开场景。从理论上讲，这个概念很简单，但如果你使用以下代码并查看 Unity 3D Inspector 面板中发生的情况，就会容易得多。将此脚本附加到空场景中的 Main Camera 上，然后看看显示了什么。





```csharp
public class ArraysAFirstLook : MonoBehaviour
{
    public int[] scores = new int[10];
}
```

方括号的加入告诉编译器你正在创建一个 int 数组并将其命名为 scores。由于我们使用的是内置的 int 类型，数组中存储的每个值都将初始化为 0。在将新的 int[] 数组分配给 scores 数组之前，需要先创建它。

![](img/c2d973d966e3bd0374c67db0671bafd0_260_0.png)

最棒的是，scores 数组被视为一个单一对象；稍后我们会解释这意味着什么。与其编写一个函数一次处理一个数值，不如编写一个函数来处理数组并一次处理所有数值。我们将在第 7.9.4 节中介绍一种简单的排序方法。

将 scores 分配给 int[10] 会创建一个包含 10 个元素的数组。如你所料，通过更改方括号中的数字，可以创建更大或更小的数组。分配给数组的大小没有任何限制。不过，应当遵循一些常识；包含万亿级数值的数组可能没什么用。

数组中的每个数据块通过所谓的索引来定位。索引号是一个整数值，因为在数组的第一个和第二个条目之间请求一个值是没有意义的。数组也可以基于 int 以外的类型创建。

```csharp
public string[] strings = new string[10];
public float[] floats = new float[10];
```

这两条语句都会创建有效的数组类型。你也可以创建新的数据类型，并为这些类型创建数组。数组可以针对任何类型创建，而不仅仅是数字和字符串。这并非必然要求。我们可以使用任何有效的标识符来命名数组。

![](img/c2d973d966e3bd0374c67db0671bafd0_261_0.png)

需要注意类型之间的区别。浮点数、整数以及一般数字在创建时，数组中的默认值都为 0。而字符串则不同，数组中初始化为空；它们是 null，或者说没有分配任何值。你需要记住，数组的所有条目只能包含单一类型。因此，字符串数组只能包含字符串，整数数组只能包含整数，以此类推。

```
public string[] TopScoreList = new string[10];
```

使用复数命名确实能让变量名更易读，但绝非识别数组所必需。同样，由你来决定可读的变量名，使用复数来标识数组是个不错的选择。

```
public class MyClass
{
}
public MyClass[] MyClasses = new MyClass[10];
```

这会创建一个名为 MyClass 的新类，在本示例中它是一个空类。MyClasses 语句两边必须匹配。在上面的示例中，为 MyClass 类型创建了一个数组。不幸的是，由于 Unity 不知道如何处理 MyClass，该数组不会显示在 Inspector 面板中。稍后，我们会想出一些方法，使此类信息在 Unity 中显示出来。

在 Unity 中，当不为数组分配数字来设置大小时，数组会变得更加有趣。我们可以将以下语句添加到已添加的其他变量列表中。

```
public GameObject[] GameObjects;
```

如果只是让数组保持未分配状态，我们可以稍后再设置大小。选择 Main Camera，然后单击 Inspector 面板右上角的锁定图标。这样可以防止在场景中选择其他对象时 Inspector 面板发生变化。然后，选择场景中的其他对象，并将它们拖放到 Inspector 面板中的 GameObjects 变量上。

![](img/c2d973d966e3bd0374c67db0671bafd0_262_0.png)

一旦对象被拖入数组，此操作就会设置数组的大小。然而，这并不意味着代码知道数组的大小。数组一旦创建，其大小就不容易更改。因此，我们如何知道数组中有多少个对象？可以通过数组类型的 .Length 属性来访问。

在 Start() 函数中，我们可以使用以下语句：

```
void Start()
{
    Debug.Log(GameObjects.Length);
}
```

单击播放图标并观察 Console 面板。Debug.Log() 命令将打印出拖入数组的对象数量。

![](img/c2d973d966e3bd0374c67db0671bafd0_263_0.png)

该数字应反映 Inspector 面板中观察到的内容，即我们将对象拖入了数组。

![](img/c2d973d966e3bd0374c67db0671bafd0_263_1.png)

目前为止一切顺利，但我们该如何使用它呢？既然我们有了场景中的游戏对象数组，就可以在 for 循环中操作它们了。

```
for (int i = 0; i < GameObjects.Length; i++)
{
    GameObjects[i].name = i.ToString();
}
```

这段代码将数组中游戏对象的名称更改为数字。数组的 Length 属性返回一个整数值，我们可以出于几个不同的原因使用它，最实际的用途是设置 for 循环的迭代次数。

![](img/c2d973d966e3bd0374c67db0671bafd0_263_2.png)

## 5.8.2 Foreach 循环

这个循环也恰好反映了对象在数组中的组织方式。如前面在循环中所尝试的，我们可以用多种方式使用数组。我们也可以使用 foreach 循环遍历数组。一旦更改了每个对象的名称，就可以通过名称来区分它们。

### 5.8.2.1 基本示例

```
foreach (GameObject go in GameObjects)
{
	Debug.Log(go.name);
}
```

foreach 语句取决于数组内部的数据类型。因此，我们使用 GameObject go 在 foreach 循环中为 GameObjects 数组的每个成员设置一个存储位置。如果我们想遍历另一种类型的数组，就需要更改 foreach 循环的参数。因此，要遍历声明为 int[] MyInts 的整数数组，需要使用 foreach(int i in MyInts) 来遍历该数组的每个成员。

当然，变量名可以是任何名称，但保持简短更方便。例如，使用 foreach(int anIntegerMemberFromAnArray in MyInts) 如果要对数组中的每个整数执行多个操作，输入起来会有点麻烦。不过，也没有什么能阻止我们花时间写得冗长。我们将在第 6.11.5 节中更详细地介绍 foreach 循环。

## 5.8.3 动态初始化

```
float[] dynamicFloats = new float[10];
```

我们也可以在函数中初始化一个新数组。这意味着数组仅在函数作用域内存在，无法从函数外部访问。需要知道的是，数组的大小在使用前就已确定。以这种方式声明数组时，其大小（即数组可以包含的对象数量）就已设定。

在这里，我们将初始化拆分为两条语句。第一行告诉 C# 我们正在创建一个名为 dynamicFloats 的 float[] 变量。然后，我们需要用一个新数组填充这个 floats 数组。floats 数组随后被分配一个包含 10 个索引的新 float 数组。我们不能将此赋值切换为不同的类型。

```
float[] dynamicFloats;
dynamicFloats = new float[10];
```

更改类型会导致错误，我们需要修复它。有巧妙的方法可以避免这个问题，但我们将在第 6.14 节中讨论。

我们也可以使用变量来设置数组的长度。

```
float[] dynamicFloats;
int numFloats = 10;
dynamicFloats = new float[numFloats];
```

这段代码设置了动态定义数组的长度。当我们需要使代码更灵活以适应各种游戏设计设置时，这会很有帮助。另一方面，我们可以用预定义的信息填充数组。

```
public int[] primes = new int[] { 1, 3, 5, 7, 11, 13, 17 };
```

上述语句声明并设置了一个包含七个成员的数组，并将每个数字分配给一个小质数值。这些值甚至会在 Unity 3D 的 Inspector 面板中显示出来。

![](img/c2d973d966e3bd0374c67db0671bafd0_265_0.png)

## 5.8.4 将 While 循环与数组一起使用

遍历数组非常简单。我们已经介绍了一些处理数组的基本循环。如果使用简单的 while 循环，可以处理固定数组中存储的每个值。

```
int[] scores = new int[10];
int i = 0;
while (i < 10)
{
    Debug.Log(scores[i]);
    i++;
}
```

此时，所有值确实都是零，因此我们会在 Console 面板中看到 10 个零被打印出来。不过，这里有几个有趣的点值得指出。首先，int i 在 while 循环之前初始化为 0。稍后我们会解释这意味着什么，但请记住，数组从零开始。下一个有趣的点是 scores[] 中存储的数字是如何被访问的。

### 5.8.4.1 设置数组值

```
scores[0] = 10;
```

我们可以通过索引访问 scores，将 scores 中每个索引的值设置为特定值。当 scores 数组初始化为 int[10] 时，scores 现在有 10 个不同的 int 数值空间。要访问每个值，我们使用方括号中的 0 到 9 的数字来获取和设置每个值。while 循环从 0 开始，是因为我们在进入 while 循环之前就以 int i = 0 开始。





```
int[] scores = new int[10];
int i = 0;
while (i < 10)
{
    scores[i] = UnityEngine.Random.Range(0, 100);
    Debug.Log(scores[i]);
    i++;
}
```

使用这段代码，我们使用了一个名为 Random 的函数，并使用其成员函数 Range，将其设置为 0 到 100 之间的值。索引是通过在循环开始前设置为 0 的 i 来选择的。循环从 scores[0] 被设置为 0 到 100 之间的随机数开始。在 while 块结束时，i 会加 1，然后 while 循环重新开始。不过，下一次，我们将 scores[1] 设置为 0 到 100 之间的随机数。

## 5.8.4.2 获取数组值

每次，我们都会从 scores[i] 获取值进行打印。我们可以通过以下示例使其更加清晰。

```
int[] scores = new int[10];
scores[0] = 10;
int i = 0;
while (i < 10)
{
    scores[i] = UnityEngine.Random.Range(0, 100);
    int score = scores[i];
    Debug.Log(score);
    i++;
}
```

如果添加 int score = scores[i]; 这一行，我们将获取到 scores[i] 中找到的值作为分数。数组中的每个值都独立于存储在数组中的其他值。因为我们能够将 scores[1] 条目作为带有索引值的单个对象来使用，所以我们能够用更少的代码行完成大量工作。

数组是具有多种用途的简单对象。我们将在第 5.11.3 节中探讨一个相当有趣的用途，但目前，我们只能在数组中玩一些数字了。

## 5.8.5 我们学到了什么

数组不仅用于存储分数，而且很有用。场景中每个怪物的数组将使找到离玩家最近的怪物变得更容易。与处理许多单独的变量相比，将它们分组在一起更容易。数组使用得非常频繁，以至于有专门的循环使处理数组变得非常简单。

## 5.9 跳转语句：Break 和 Continue

打开 JumpStatementsBreakAndContinue_Scene 并打开场景中的相应脚本。循环通常用于遍历一系列匹配的数据。在许多情况下，我们正在数据中查找特定模式，并将根据我们筛选的数据更改想要执行的操作。在大多数情况下，常规 if 语句是最容易使用的。当我们的逻辑变得更详细并且需要向代码添加更复杂的行为时，我们需要开始添加特殊关键字。

当我们遇到正在寻找的那一件事，或者也许是正在寻找的第一件事时，我们可能希望停止可能更改结果的 for 循环。在这种情况下，我们使用 break; 关键字。

## 5.9.1 基本示例

添加到脚本中 BreakAndContinue() 函数的以下代码演示了 break 关键字的基本效果。

```
for (int i = 0; i < 100; i++)
{
    Debug.Log(i);
    if (i > 10)
    {
        break;
    }
}
```

运行这段代码时，我们会得到从 1 到 11 的打印输出，并且由于 11 大于 10，for 循环将停止。在 for 循环的第二个参数中，我们有 i < 100，因为我们假设 Debug.Log(i); 会一直工作到我们达到 99 之前 for 循环正常退出。但是，由于我们有在 i 达到 100 之前将我们从 for 循环中跳出的 if 语句，我们只在控制台中得到 1–11 的打印输出。当然，使用 break 的原因不仅仅是缩短 for 循环。

## 5.9.1.1 Continue

```
for (int i = 0; i < 100; i++)
{
    Debug.Log(i);
    if (i > 10)
    {
        Debug.Log("i is greater than 10!");
        continue;
    }
}
```

continue 关键字更改循环开始下一次迭代的时间。与 break 终止循环不同，continue 关键字告诉循环跳过其余代码并正常继续。在上面的循环中，Debug.Log("Got Past Continue"); 仅在循环的前 10 次迭代中出现。一旦 i 大于 10，continue 关键字就会中断循环执行并跳过 for 循环中的其余代码。

continue 允许 for 循环完成迭代，而 break 在循环完成迭代之前逃出 for 循环。

## 5.9.2 ZombieData

break 关键字通常用于停止一个过程。通常，当我们遍历一组数据时，我们可能正在寻找特定的东西；当我们找到它时，我们需要对其进行处理。如果我们创建一个僵尸数组，我们需要为它们分配一些特定的僵尸行为。因此，我们可能会创建一个新的 ZombieData.cs 类，其中可能包含一些僵尸信息。

```
using UnityEngine;
public class Zombie : MonoBehaviour
{
    public int HitPoints;
}
```

这是一个非常简单的僵尸类，除了一些 HitPoints 之外什么都没有。其余部分留给你的游戏设计来填充。然后，在新的 JumpStatementsBreakAndContinue.cs 脚本的 UseZombieData() 函数中，将创建并放置 gameObjects。其中一些带有 Zombie 数据，有些则没有。

```
gameObjects = new GameObject[10];
for (int i = 0; i < 10; i++)
{
    //make a game object
    GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube);
    //find a random place for it
    Vector3 position = new Vector3();
    position.x = UnityEngine.Random.Range(-10, 10);
    position.z = UnityEngine.Random.Range(-10, 10);
    go.transform.position = position;
    //name it something unique
    go.name = i.ToString();
    if (i % 2 == 0)
    {
        // pick every other one to be a zombie
        Zombie z = go.AddComponent(typeof(Zombie)) as Zombie;
        // assign a random value to the hit points
        z.hitPoints = UnityEngine.Random.Range(1, 20);
    }
    //add the game object to the array
    gameObjects[i] = go;
}
```

Start() 中的 for 循环创建 10 个新游戏对象，暂时存储为 go。这是通过 GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube); 完成的，我们正在创建 10 个立方体原始体。然后，我们使用 Vector3 position = new Vector3(); 创建一个新的 Vector3()。一旦 position 被创建，我们使用 Random.Range (-10, 10); 为 x 和 z 赋予 -10 到 10 之间的新值，然后使用 transform.position = position 将位置分配给新游戏对象 go。为了清晰起见，我们使用 go.name = i.ToString(); 为每个 go 命名，名称取自 for 循环中的迭代编号。一旦新游戏对象被创建，我们将其分配给类级别的名为 gameObjects 的数组。

然后，我们遇到 if (i % 2 == 0) go.AddComponent(typeof(Zombie));，如果 i % 2 为 0，则为每个 go 分配一个新的 Zombie 对象。i % 2 是检查数字是偶数还是奇数的巧妙方法。因此，在这种情况下，如果数字是偶数，则分配一个新的 Zombie。否则，不分配 Zombie。这意味着一半的立方体不是僵尸。创建僵尸后，我们为其分配一个随机的 hitPoints 值。

## 5.9.3 再次使用 Foreach

在正常的游戏设置中，场景中可能有多种不同类型的对象。有些对象可能是僵尸，而其他对象可能是正在逃离僵尸的无辜人类。我们正在创建一些游戏对象来模拟更正常的游戏设置。

```
foreach (GameObject go in gameObjects)
{
    Zombie z = (Zombie)go.GetComponent(typeof(Zombie));
    if (z == null)
    {
        /* if we don't find a zombie skip
         * the game object and move on to
         * the next one in the array.
         */
        continue;
    }

    if (z.hitPoints > 10)
    {
        Debug.Log("This has more than 10 hit points: " + z.name);
        break;
    }
}
```

现在，仅为了以某种逻辑方式同时使用 continue 和 break，我们使用数组通过 foreach (GameObject go in gameObjects) 检查我们的游戏对象列表。第一行 Zombie z = (Zombie)go.GetComponent(typeof(Zombie)) 将一个 Zombie 分配给变量 z。下一行做了一件有趣的事情。

在这里，z 很有用，在这种情况下，如果数组中的对象没有 Zombie，那么 z 不会被分配任何内容。当 z 没有被分配任何内容时，其数据保持为 null。因此，在这种情况下，如果数组中我们正在查看的对象没有分配僵尸数据，那么我们将执行 continue，或者在这种情况下，返回循环顶部，并移动到数组中的下一项。Continue 意味着留在循环中，但跳过数组中的下一项。

如果 Zombie z 存在，那么我们移动到下一行，并且不会触发 continue。因此，我们可以检查 z.hitPoints 是否大于 10；如果是，那么我们将完全停止循环。这让我们知道至少有一个僵尸拥有超过 10 点生命值。

此循环的结果会打印出偶数编号的游戏对象，如果遇到拥有超过 10 点生命值的对象，则停止命名它们。

对于 AI（人工智能）角色，了解场景中哪些对象是僵尸会很有用。你的僵尸也应该知道场景中哪些对象是玩家。在你的僵尸行为代码中，你可能会使用类似以下的内容。

```
foreach (Player p in players)
{
    if (p == null)
    {
        continue;
    }
}
```





这段代码用于跳过场景中的下一个对象，该对象可能是玩家。同样，你也可以对 null 执行以下操作。

```
if (p != null)
{
    AttackPlayer();
}
```

这条语句同样有用。同样，你可以在使用 continue 之前做一些事情。如果你的僵尸需要场景中角色列表，你会想将它们添加到一个数组列表中，它与数组不同，并且你会想先将它们添加到数组中。

```
foreach (GameObject go in gameObjects)
{
    Player player = go.GetComponent(typeof(Player)) as Player;
    if (player != null)
    {
        players.Add(player);
        continue;
    }
}
```

在上面的示例中，我们会检查 go 是否具有 Player 组件。如果有，则将其添加到名为 players 的数组列表中，然后 continue; 到列表中的下一个对象。

## 5.9.4 我们学到了什么

上一节展示了 break 和 continue 的简单用法。当出现更复杂的情况时，使用跳转语句非常有用。跳转语句在搜索包含多种对象的数组时经常被使用。

阅读他人代码时，当你有兴趣了解关键字的用法时，搜索各种关键字通常很有用。通过搜索 continue; 或 break;，你可能会发现几种不同的用法，这些用法可能不会立即出现在你脑海中。

发现代码的不同用法需要经验，这是一本教材无法教授的内容。学习不同编程特性的过程就像查看工具箱并知道螺丝刀长什么样。理解如何最好地使用它则是一个完全不同的过程。

## 5.10 多维数组

```
int[,] TwoDimensionalArray;
```

打开场景中的 MultidimensionalArrays_Scene 以及对应的 MultidimensionalArrays 脚本。数组是对象的单一列表。数组中的每个条目通过索引来标识。通过添加额外的索引，我们可以为数组创建额外的深度。在处理一维数组时，我们可以获取该数组内容的几个简单属性。

```
Object[] objects = new Object[10];
for (int i = 0; i < objects.Length; i++)
{
    Debug.Log(objects[i]);
}
```

使用上述语句，我们会在 Unity 3D 的 Console 面板中打印出 10 个对象。使用 oneDimension.Length，我们可以获取表示数组中项目数量的值。但是，目前我们尚未向每个索引的内容中添加任何内容。通过对数组声明进行以下更改，这种情况会发生改变。

```
Object[,] objects = new Object[2, 3];
for (int i = 0; i < objects.Length; i++)
{
    Debug.Log(i);
    /* how do we address
     * two parameters in
     * a multi dimensional
     * array?
     */
}
```

```
GameObject a = new GameObject("a");
GameObject b = new GameObject("b");
GameObject c = new GameObject("c");
GameObject d = new GameObject("d");
GameObject e = new GameObject("e");
GameObject f = new GameObject("f");
GameObject[,] twoDimensions = new GameObject[2, 3] {{ a, b, c }, { d, e, f }};
```

使用上述语句，我们会在 Unity 3D 的 Console 面板中打印出 0–5。Array.Length 参数只是返回数组中项目的总数，但我们无法获取有关索引排列方式的任何具体信息。为了更好地了解数组的内容，我们可以考虑 TwoDimensionalArray；一个两列三行的网格。

### 5.10.1 列和行

如下图所示，我们有一个 2×3 网格作为 GameObject[2, 3] 数组的表示。每个框中都持有一个 GameObject。多维数组在编程中有其用途，尽管很少见，通常使用几个一维数组来处理代码更好。但是，将单个多维数组传递给函数比传递两个不同的一维数组更方便。要使用此数组，我们需要用一些 GameObject 填充数组。

![](img/c2d973d966e3bd0374c67db0671bafd0_272_0.png)

### 5.10.1.1 基本示例

让我们从 Unity 3D 中的 MultiDimensionalArray 项目开始并打开场景。

```
GameObject a = new GameObject("a");
GameObject b = new GameObject("b");
GameObject c = new GameObject("c");
GameObject d = new GameObject("d");
GameObject e = new GameObject("e");
GameObject f = new GameObject("f");
GameObject[,] twoDimensions = new GameObject[2,3] { { a, b, c }, { d, e, f } };
```

注意数组的赋值方式。有两组花括号，一组花括号中包含一对花括号。我们将三个项目分组为两个子组，并将它们分配给二维数组。符号 ({}, {}) 用于为包含 6 个 GameObject 的 2×3 数组赋值。

接下来，我们将添加一个函数来遍历二维数组。

```
void InspectArray(GameObject[,] gameObjects)
{
    int columns = gameObjects.GetLength(0);
    Debug.Log("columns:" + columns);
    int rows = gameObjects.GetLength(1);
    Debug.Log("rows:" + rows);
    for (int column = 0; column < columns; column++)
    {
        for (int row = 0; row < rows; row++)
        {
            Debug.Log(gameObjects[column, row].name);
        }
    }
}
```

使用这段代码，我们可以了解哪种循环最适合二维数组。首先，我们有一个带有一个参数的函数。函数 InspectArray(GameObject[,] gameObjects) 接受任意大小的二维数组。因此，GameObject[37,41] 与我们在本教程中使用的 GameObject[2, 3] 同样合适。

然后我们使用 GameObjects (gos) 的 GetLength() 来分配列数。GetLength() 数组函数会查看数组的维度。在 [2, 3] 的索引 0 处，我们有 2，它被分配给列。接下来，我们使用 GetLength(1) 来获取二维数组中的行数。

使用两个嵌套的 for 循环，我们可以更有序地遍历二维数组中的每个对象。如果没有这样的系统，我们会陷入更困难的境地，不知道自己在数组中的位置。

```
InspectArray(twoDimensions);
```

在 Start() 函数的末尾，我们可以使用 InspectArray() 函数并获取二维数组中每个位置的项目日志。

![](img/c2d973d966e3bd0374c67db0671bafd0_273_0.png)

### 5.10.2 拼图板

在同一个 MultiDimensionalArrays_Scene 中，层级面板里有一个 Grid2D 游戏对象。附带了 Grid2D 脚本供你跟随学习。益智游戏通常需要大量的二维数组操作。要启动项目，我们可以使用 Grid2D 项目。Grid2D.cs 类中的代码将以以下内容开始：

```
public int Width;
public int Height;
public GameObject PuzzlePiece;
public GameObject[,] Grid;
```

几个公共变量将允许我们在编辑器中进行更改。我们可以为网格创建各种大小，并且还可以更改益智游戏中使用的拼图块。

```
void Start()
{
    Grid = new GameObject[Width, Height];
    for (int x = 0; x < Width; x++)
    {
        for (int y = 0; y < Height; y++)
        {
            Vector3 position = new Vector3(x, y, 0);
            GameObject go = new GameObject("x:" + x + "y:" + y);
            go.transform.position = position;
            Grid[x, y] = go;
        }
    }
}
```

脚本上的 PuzzlePiece 需要分配一个对象。这意味着你需要将 Project 中 Meshes 目录下的拼图块对象拖动到 Inspector 面板中的 Puzzle Piece 变量。

![](img/c2d973d966e3bd0374c67db0671bafd0_274_0.png)

在 Grid2D.cs 类中，我们将首先查看的变量是 public int Width 和 public int Height。这两个变量在 Unity 3D 编辑器的 Inspector 中可见。如果我们在 Inspector 面板中将两者都设置为 8。接下来是一个 GameObject，我们将用它来填充网格。最后一个变量是一个二维数组，我们将用 GameObject PuzzlePiece 填充它。

在 Start() 函数中，我们将使用 Grid = new GameObject[Width, Height]; 为网格添加初始化，以设置二维数组以便我们可以使用它。每个固定大小的数组，无论是一维的（如 GameObject[]）还是二维的（如上述 GameObject[][]），在使用前都需要初始化。在初始化之前，数组为 null，这意味着它没有任何大小或任何地方让我们放入内容。

要填充数组，我们使用添加到 Start() 函数中的以下代码块。

```
Vector3 position = new Vector3(x, y, 0);
GameObject go = GameObject.Instantiate(PuzzlePiece) as GameObject;
go.transform.position = position;
Grid[x, y] = go;
```

这段代码有两个功能；第一个 for 循环遍历 x 轴上的每个位置；在每个 x 位置内部，我们使用另一个 for 循环为 y 创建一列。在每个位置，我们创建一个新的 GameObject.Instantiate(PuzzlePiece) as GameObject；并将其分配给 GameObject go。当使用 GameObject.Instantiate() 时，会创建一个 object 类型的对象。要将其用作 GameObject 类型，必须进行强制转换。如果不进行强制转换，你会在 Unity 3D Console 面板中看到以下警告：

> Assets/Grid2D.cs(4,28): error CS0266: 无法将类型 'UnityEngine.Object' 隐式转换为 'UnityEngine.GameObject'。存在显式转换（是否缺少强制转换？）

这个错误告诉我们需要从 Object 强制转换为 GameObject，即使你事先忘记这样做，修复起来也很简单。

创建新实例后，我们需要使用 x 和 y 创建一个新的 Vector3 来设置每个拼图块的位置。使用 Vector3 position = new Vector3(x, y, 0); 来创建一个新的



每个位置的 Vector3。一旦创建并分配了新的 Vector3 位置，我们就可以告诉游戏对象 go 它在世界中的位置。这是通过以下语句完成的：`go.transform.position = position`;

一旦创建并定位了 GameObject，我们就可以使用 `Grid[x, y] = go;` 将其分配给 GameObject[,] 数组，其中我们使用 x 和 y 来选择 GameObject 要分配到的二维数组中的索引。完成此操作后，我们可以使用 `Grid[x, y]` 获取拼图块的引用。

## 5.10.3 摄像机与屏幕设置

要使用鼠标选取拼图块，我们需要修改摄像机的设置。

![](img/c2d973d966e3bd0374c67db0671bafd0_275_0.png)

需要进行三项更改；第一项是 Projection，我们将把它从 Perspective 改为 Orthographic。这意味着线条不会在空间中汇聚到一点。正射投影意味着鼠标在游戏上出现的线条将与摄像机所看内容平行。我们还希望调整摄像机大小以匹配游戏。

```
Camera.main.orthographic = true;
Camera.main.orthographicSize = Width/2;
Camera.main.farClipPlane = 20;
```

然后设置摄像机的位置以匹配拼图网格的中心。我们将一半宽度用于 x，一半高度用于 y。然后从每个值中减去半个单位，以将摄像机定位到拼图块的中间，而不是网格方块的右上角。

```csharp
float xPos = (Width * 0.5f) - 0.5f;
float yPos = (Height * 0.5f) - 0.5f;
Camera.main.transform.position = new Vector3(xPos, yPos, -5);
```

要在世界中捕获鼠标指针位置，还需要向网格添加某种碰撞体。这将使我们能够在游戏运行时找到鼠标悬停的位置。

```csharp
GameObject collider = GameObject.CreatePrimitive(PrimitiveType.Plane);
collider.transform.localScale = new Vector3(Width * 0.1f, 1, Height * 0.1f);
collider.transform.eulerAngles = new Vector3(-90, 0, 0);
collider.transform.position = new Vector3(xPos, yPos, 0);
```

Plane 原始体宽 10 个单位，深 10 个单位。为了修改它以匹配我们的网格大小，我们使用 Width 和 Height 乘以 0.1f 来更改其大小。然后将其旋转以匹配网格方向，再移动其中心以匹配网格中心，重复使用 xPos 和 yPos。

在 Grid2D.cs 类的 Update() 函数中，我们可以使用与示例游戏中相同的射线投射到鼠标位置。

```csharp
Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
RaycastHit hit;
if (Physics.Raycast(ray, out hit))
{
    mousePosition = hit.point;
}
```

这给我们一个 x 和 y 坐标，大致对应一个拼图块。为了获得更好的匹配，我们需要将位置从 float 值转换为 int 值，但我们需要记住，即使值高于 0.5，值也会被舍入到 0。

```csharp
public int xGrid;
public int yGrid;
void PickPuzzlePiece(Vector3 position)
{
    int x = (int)(position.x + 0.5f);
    int y = (int)(position.y + 0.5f);
    if (x >= 0 && x < Width)
    {
        xGrid = x;
    }
    if (y >= 0 && y < Height)
    {
        yGrid = y;
    }
}
```

通过粗略评估，我们可以检查 x 和 y 是否在用于构建网格的宽度和高度值范围内。为了存储这些值，创建了 xGrid 和 yGrid 以帮助我们可视化正在设置的值。

![](img/c2d973d966e3bd0374c67db0671bafd0_277_0.png)

将 x 和 y 的 float 值转换为对应网格值的 int 后，我们可以根据鼠标位置更改网格中拼图块的颜色。

```
GameObject go = Grid[xGrid, yGrid];
Renderer renderer = go.GetComponent(typeof(Renderer)) as Renderer;
renderer.material.color = Color.red;
```

GameObject go = Grid[x, y]; 可用，但仅当光标位于拼图块上时才可用。当光标位于拼图块上时，我们将其材质颜色设为红色。当光标不再位于拼图块上时，我们会收到一堆警告，告知我们正在选择一个超出范围的索引。

## 5.10.4 检查范围

```
IndexOutOfRangeException: Array index is out of range.
Grid2D.Update () (at Assets/Grid2D.cs:27)
```

当光标位于 -4,7 时情况属实；Grid[-4,7] 没有分配的对象；我们在 x 和 y 上只分配了从 0 到 6 的值。在继续之前，应解决这些错误。这可以通过一两个 if 语句来完成。

```
if (x >= 0)
{
    if (x < Width)
    {
        if (y >= 0)
        {
            if (y < Height)
            {
                GameObject gameobject = Grid[x, y];
            }
        }
    }
}
```

此代码首先检查 x 至少为 0，然后对 y 做同样的检查。之后，我们检查 x 是否小于最初选择的宽度，并对 y 做同样的检查。然而，这是一段混乱的代码。它有效，但我们可以清理一下。如果仅 x <= 0，则不会发生任何事情；没有任何 if 语句需要发生特殊操作。它们都对最后的相同赋值和颜色更改语句有所贡献。这就是我们知道它们可以减少到一个 if 语句的原因。

缩减后的语句如下所示：

```csharp
if (x >= 0 && x < Width && y >= 0 && y < Height)
{
    xGrid = x;
    yGrid = y;
}
```

然而，在单个语句中有这么多 && 时，应将正在检查和分配的值的清晰度分开。

```csharp
if (x >= 0 && x < Width)
{
    xGrid = x;
}

if (y >= 0 && y < Height)
{
    yGrid = y;
}
```

好多了。因此，此代码可用于高亮我们触摸的每个游戏对象，但对象仍保持红色。当鼠标不再悬停在拼图块上时，拼图块应恢复为白色；我们该如何做到呢？逻辑并不那么简单。我们可以选择每个其他对象并将其设为白色，但这不切实际。奇怪的是，解决方案是将所有对象设为白色，然后将当前对象设为红色。

```csharp
// set all of the game objects to white
for (int w = 0; w < Width; w++)
{
    for (int h = 0; h < Height; h++)
    {
        GameObject go = Grid[w, h];
        Renderer renderer = go.GetComponent(typeof(Renderer)) as Renderer;
        renderer.material.color = Color.white;
    }
}
```

以类似于实例化它们的方式遍历所有游戏对象。因为此代码与 x 和 y 共享一个函数，在该函数中我们将 float 转换为 int，所以需要为此函数创建新版本的 x 和 y；因此，我们将使用 _x 和 _y 为 for 循环创建新变量。这样一来，我们将它们全部设为白色。在将所有拼图块重置为白色后，我们转到下一个将其设为红色的函数。

我们不太关心 Update() 函数中途场景是什么样子，只关心场景最终是什么样子。在 Update() 函数完成之前，中间步骤都不会出现在场景中。这意味着在 Update() 函数过程中可以执行各种不直观的操作，只要最终结果符合我们的需求即可。

```
//set the one that the mouse is near to red
GameObject go = Grid[xGrid, yGrid];
Renderer renderer = go.GetComponent(typeof(Renderer)) as Renderer;
renderer.material.color = Color.red;
```

现在，我们有一种非常简单的方法，可以使用二维数组和 Vector3 检测并选取对象网格中的哪个拼图块。当然，此处使用的策略可能不适合所有情况。此外，应用各种偏移量来更改每个对象之间的间距可能有助于制作比例不同的网格。稍后，您可能希望添加其他系统来检查颜色以确定匹配项，但这将不得不等到第 5.11.4 节。

![](img/c2d973d966e3bd0374c67db0671bafd0_279_0.png)

将代码移至其自己的函数后，我们的 Update() 循环更易于阅读。我们对更新所选拼图块所需的内容非常具体。我们只需要记住将 mousePosition 重命名为新函数内的 position。我们还可以扩展新函数以返回已选取的拼图块。通过将长代码字符串拆分为更小、更简化的函数，我们能够获得更大的灵活性并更容易地进行更改。

## 5.10.5 我们学到了什么

回到 MultidimensionalArrays 脚本中，数组使用起来有点麻烦，但经过一些练习后，逻辑会变得更加直观。使用彩色对象网格进行匹配的拼图游戏通常使用二维数组来检查模式。




我们还可以将概念扩展到两个以上的维度。使用之前定义的 GameObjects，我们可以创建一个如下所示的 3D 数组：

```
GameObject[,] threeDimensions = new GameObject[4, 3, 2]
{
    { { a, b }, { c, d }, { e, f } },
    { { a, b }, { c, d }, { e, f } },
    { { a, b }, { c, d }, { e, f } },
    { { a, b }, { c, d }, { e, f } }
};
```

像这样通过代码填充每个值来生成更容易，但能够可视化 [4,3,2] 数组实际长什么样很重要。虽然有点不切实际，但这类数据结构在一般计算中很重要。除了视频游戏开发之外，多维数组在数据分析中变得更加重要。

大型数据库系统通常具有内部函数，可以以更合理的方式加速对数据数组的排序。当然，如果你正在考虑构建一个复杂的 RPG，那么多维数组可能会在你的角色物品和属性之间的关系中发挥作用。

## 5.11 列表数组

固定大小的数组很棒。当你创建一个带有 10 个索引的数组时，添加第 11 个分数或更多将需要重新考虑。你得回去修改代码以包含另一个索引。这至少可以说是非常低效的。这时列表数组就派上用场了。ArrayList 的初始化方式与更常见的固定大小数组略有不同。

```
ArrayList arrayList = new ArrayList();
```

ArrayList 是一个 C# 类，它具有用于构建列表的特殊函数，允许存储的值的数量发生变化。ArrayList 不设定为特定大小。与其不得不选择一个索引来放置值，不如我们只需使用 ArrayList 函数 Add(); 来增加 ArrayList 中对象的数量。此外，数组具有与之关联的类型。

像 int[] numbers 这样的数组只能存储一堆 int。ArrayList 可以存储任何多种对象类型。我们稍后会发现的另一个特性是，数组而不是 ArrayList 可以具有多个维度，例如 int[,] grid = new int[8,8]，它创建一个 8x8 的数组。ArrayList 不能这样使用。

ArrayList 的缺点在于我们无法预先填充列表。使用我们正在熟悉的固定大小数组，我们可以预先为每个索引分配值；例如，考虑以下内容：

```
int[] primeNumbers = new int[] { 1, 3, 5, 7, 11, 13, 17 };
```

我们知道此语句将在 Inspector 面板中以漂亮的 UI 展开显示七个数字。列表数组不允许这种行为，因为它需要先创建，然后在创建后填充。Unity 3D 允许我们为场景中的对象分配值的原因是场景文件。场景本身已添加到场景中的特殊数据或元数据。场景现在有特定的绑定，用于将你创建的数据与附加到对象的类关联起来。

要在更常见的 Windows 应用中模拟此功能，你需要创建一个存储特定设置的辅助文件。启动应用时，需要读取设置，然后在类实例化到场景时将其分配给类。Unity 3D 已为你完成了大部分特定绑定，这使你的游戏可以具有带有排列好的对象和每个对象独特设置的场景。

```
int i = 3;
arrayList.Add(i);
```

标识符继承 ArrayList 成员方法。Add 方法用于将值追加到 ArrayList 对象的末尾。上面的代码片段中的 arrayList 现在是一个带有一个项目的 ArrayList 类型。有了这个，我们就可以将 arrayList 用作对象。

```
Debug.Log(arrayList[0]);
```

如你所料，此语句将把 3 发送到 Console 面板。在实践中，ArrayList 类型通常用于将未知数量的对象收集到更易于管理的东西中。一旦我们收集到所需的对象，处理大量对象就会更容易。因此，如果房间里有 0 到 100 个僵尸，我们可以根据找到的僵尸数量采取不同的行为。如果我们想将 ArrayList 转换为常规数组，我们需要从 ArrayList 到数组进行一些复制。除了允许任何数量的对象之外，我们还可以在数组中使用任何多种类型。

## 5.11.1 基本示例

要观察 ArrayList 的用法，最好亲眼看到它运行；因此，我们将从 Unity 3D 中的 ArrayLists 项目开始。在场景中，我们可以有任意数量的立方体游戏对象。如果对象数量无法预先确定，我们希望使用 ArrayList 来存储它们的列表。

```
ArrayList arrayList = new ArrayList();
Object[] allObjects = FindObjectsOfType(typeof(Object));
foreach (Object o in allObjects)
{
    GameObject go = o as GameObject;
    if (go != null)
    {
        arrayList.Add(go);
    }
}
//initialize GameObjects Array
GameObject[] gameObjects = new GameObject[arrayList.Count];
arrayList.CopyTo(gameObjects);
foreach (GameObject go in gameObjects)
{
    Debug.Log(go.name);
}
```

上面的代码附加到 ArrayLists 游戏对象。此行为将场景中的所有内容添加到数组中。如果它是对象，则我们将其添加到数组中。之后，我们使用 foreach(Object o in allObjects) 遍历数组，这允许我们检查 allObjects 数组中的对象是否是 GameObject。此检查使用 GameObject go = o as GameObject; 完成，下一行检查转换是否有效。如果转换有效，则我们将对象添加到我们的列表数组 arrayList 中。这是使用我们之前使用的相同 arrayList.Add(go) 函数完成的。

遍历列表后，我们最终完成最后两个步骤。第一步是将常规 GameObject 数组初始化为 ArrayList 的大小。然后，我们需要使用 arrayList.CopyTo() 将 arrayList 复制到新初始化的 GameObject 数组中。

![](img/c2d973d966e3bd0374c67db0671bafd0_282_0.png)

最终结果是场景中每个游戏对象的 ArrayList。如果我们跳过检查 Object o 是否为 GameObject 的转换检查，则会得到无效转换错误。这仅在我们尝试将 arrayList 复制到 GameObject 数组时发生。我们可以在遍历中执行以下操作，以毫无问题地填充 arrayList。

```
foreach (Object o in allObjects)
{
    arrayList.Add(o);
}
```

此代码只是将 FindObjectsOfType() 找到的所有内容添加到 arrayList。这告诉我们 arrayList 忽略它正在填充的类型。要查看此 foreach 循环在做什么，我们可以使用以下修改：

```
foreach (Object o in allObjects)
{
    Debug.Log(o);
    arrayList.Add(o);
}
```

在这里，我们将每个 o 记录到控制台。我们得到的对象比你想象的多得多。在我创建的场景中，有 76 行不同的内容打印到 Console 面板。列表包括游戏对象以及添加到 ArrayList 的几十个其他对象；在此情况下太多，无法一一列举。常规数组一次只能容纳一种类型。而 GameObject[] 数组只能为每个索引分配 GameObject。

由于我们不一定知道最终列表中有多少个 GameObject，我们需要动态地将每个对象添加到 ArrayList，并等到不再发现新的 GameObject 可添加为止。列表遍历完成后，我们可以使用 arrayList 的最终计数（即 arrayList.Count）来初始化 GameObject 数组。ArrayList 有一个名为 CopyTo 的函数，旨在将其内容复制到固定大小的数组；因此，我们使用它来做到这一点，使用最后两条语句：

```
gameObjects = new GameObject[arrayList.Count];
// copy the list to the array
arrayList.CopyTo(gameObjects);
```

### 5.11.2 ArrayList.Contains()

ArrayList.Contains() 是 ArrayList 的静态函数。ArrayList 类型除了复制到数组之外，还有几个有用的函数。假设，我们向 ArrayLists 类添加一个 public GameObject SpecificObject;。然后我们可以将场景中的一个立方体拖到 Inspector 面板中的变量。

![](img/c2d973d966e3bd0374c67db0671bafd0_283_0.png)




现在，我们有一个对象和一个已填充的数组列表。这允许我们在数组列表中搜索该对象。

```
if (arraylist.Contains(specificObject))
{
    Debug.Log("SpecificObject:");
    Debug.Log(specificObject);
    Debug.Log("is in arraylist at index ");
    Debug.Log(arraylist.IndexOf(specificObject));
}
```

我们可以使用两个不同的数组列表函数。第一个是 Contains()，第二个是 IndexOf()。Contains() 函数会搜索整个数组列表，如果找到对象则返回 true，如果对象不在列表中则返回 false。IndexOf() 函数返回找到 SpecificObject 的索引。因此，如果数组列表在索引 5 处有 specificObject，则上面的 Debug.Log 将返回 5。

## 5.11.3 移除

该脚本所挂载的对象通过 this.gameObject（或简称为 gameObject）来查找。因此，我们可以使用 Remove() 函数从列表中移除正在执行搜索的对象。影响此行为的语句如下所示：

```
if (arraylist.Contains(specificObject))
{
    arraylist.Remove(specificObject);
    //now update the list in the inspector panel
    gameObjects = new GameObject[arraylist.Count];
    arrayList.CopyTo(gameObjects);
}
```

此语句会减小数组列表的大小，并移除附带该数组列表组件的主摄像机。移除摄像机后，复制的数组中现在仅包含立方体。

![](img/c2d973d966e3bd0374c67db0671bafd0_284_0.png)

如果目标是筛选场景中的特定对象，那么数组列表就像一张很好的网，可以用来装载你需要的数据类型。如果你事先不知道将找到多少个对象，那么数组列表是一个有用的实用工具类，允许使用一些有趣的技巧。因此，我们已经了解了如何在数组列表中移除和查找对象，但不必止步于此。

## 5.11.4 排序与反转

![](img/c2d973d966e3bd0374c67db0671bafd0_285_0.png)

让我们将 public int[] messyInts = {12,14,6,1,0,123,92,8}; 添加到类作用域中。这应该会出现在 Inspector 面板中，我们可以看到 messyInts 确实是一组杂乱的整数。要将 messyInts 复制到新的 ArrayList 中，我们使用 AddRange()；

```
ArrayList sorted = new ArrayList();
sorted.AddRange(messyInts);
sorted.Sort();
sorted.CopyTo(messyInts);
```

将上述代码添加到 Start() 函数后，运行游戏时会得到以下结果。

![](img/c2d973d966e3bd0374c67db0671bafd0_285_1.png)

数组的元素已被排序，从最小到最大。排序函数是一个经过良好优化的排序函数。你可能会期望来自使用的 C# 库中经验丰富的计算机科学家们的这种表现。如果我们想要反转数字的排序顺序，则可以使用 sorted Reverse(); 函数。

```
sorted.Reverse();
sorted.CopyTo(messyInts);
```

重新排列一些数字固然很好，但如果场景中没有与数值相关联的对象，这些数字本身就没有多少固有价值。`Sort()` 函数适用于简单情况，即排序的数据与数组之外的任何特定事物都没有关联。但是，如果我们想要比较场景中的 GameObjects，可能需要做一些更有用的事情。

## 5.11.5 我们学到了什么

创建自定义排序系统需要一些新概念，我们尚未接触到。创建我们自己的排序系统需要一种称为接口的特定类类型。我们可以以多种不同的方式使用这个类，并利用 C# 库背后的强大功能。

数组列表会带来一个性能问题。我们可以简单地使用 `MyArrayList.Add(someObject);` 将对象添加到 ArrayList 中，这很容易。当我们需要查看数组列表中包含的内容时，就会开始出现一些问题。

如本章开头所述，我们尚未发现如果使用以下代码会发生什么。

```
ArrayList arraylist = new ArrayList();
...
arraylist.Add(123);
arraylist.Add("strings");
```

上述代码片段存在问题。如果我们假设 ArrayList 只包含数字，那么将 123 与 “strings” 相乘会导致错误。当然，我们无法将这两种截然不同的类型相乘。我们需要使用一些技巧来检查是否允许相乘 ArrayList 中的两个对象。首先，我们会检查两者是否确实是数字，如果是，则可以继续执行乘法语句。如果不是，则必须找到另两个是数字的对象，否则会出现错误。

这个过程需要时间，如果数组列表很大，我们将花费大量时间来检查对象类型。如果使用常规数组，我们可以确定数组中的每个对象都是相同类型，或者可能是 null。对列表中的每个对象检查 null 是过程中的额外步骤。减少函数工作所需的步骤数量将加快你的函数速度，代码运行也会更快。

在处理数组时，我们可能需要将一个数组放入另一个数组中。数组中的每个数组可以有不同的大小。假设数组 A 长度为 10 个元素。在 A[0] 处，你可以创建另一个长度为 3 个元素的数组 B。如果 A 的每个索引大小都不同，那么你就创建了所谓的锯齿数组。

## 5.12 字符串

字符串是字母的集合。C# 没有“单词”的概念，因此字符串只不过是一组无意义的字母。使用字符串时，重要的是要记住其中存储的数据不像单词。

### 5.12.1 声明字符串

基本上，字符串通过使用 " 或 ' 运算符呈现给计算机。字符串在某种程度上表现得像数组，因此我们在查看数组后才讨论字符串。之后，当我们开始命名 GameObjects 时，字符串会变得更有用一些。

字符串可用作用户名，如果你想在与角色扮演游戏中的角色对话时用于对话窗口，它们也会很有用。能够处理字符串是许多通用编程任务中有用的技能。

### 5.12.1.1 基本示例

让我们从第5章 Unity 项目中的 Strings_Scene 开始。打开场景中挂载到 Strings 游戏对象上的 Strings.cs 脚本。

```
string s = "Something in quotes.";
```

此语句创建一个标识符为 s 的字符串，然后将 Something in quotes 赋值给 s。字符串有几个重要的附加函数。要小心不要使用文字处理器喜欢使用的智能引号。带有方向的引号与编译器期望的引号不同。在文字处理器中写入的特殊引号（“words”）实际上使用不同的字符。编译器期望不同的字符。大多数文字处理器使用的字符集与 C# 用于编译的字符集不同。例如，如果你按住 ALT 键并在小键盘上输入四个数字，你会得到一个特殊字符。

```
string s = "Something in quotes.";
Debug.Log(s);
```

打印 s 会在 Console 面板中产生可预测的输出。

![](img/c2d973d966e3bd0374c67db0671bafd0_287_0.png)

这里没有太多意外发生。但是，我们可以对字符串做一些可能出乎意料的事情。

```
s += "more words.";
```

我们可以将此语句添加到 print (s); 之前，得到不同的结果。运行游戏时，我们得到以下 Console 输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_287_1.png)

我们忘记在 “more words” 中的 more 前面加一个空格，因此它与 quotes 连在一起了。空格对于我们使用字符串很重要。向字符串添加更多单词时发生的事情没有逻辑可言。要纠正这一点，我们需要在 more 前面加一个空格，这样就会得到更符合预期的结果：“more words”。字符串确实有一些让它们非常有用的技巧。string 类有许多我们可以使用的成员函数，例如 Contains。

```
bool hasSomething = s.Contains("Something");
Debug.Log(hasSomething);
```




这将返回 true；单词 "Something" 包含在变量 s 存储的字符串中。使用任何不出现在我们字符串中的其他字母组合，控制台将打印 false。

我们也可以执行以下操作。

```
s = "First Word " + "Second Word";
Debug.Log(s);
```

对 s 重新赋值将打印出你可能预期的结果。

![](img/c2d973d966e3bd0374c67db0671bafd0_288_0.png)

为了论证，我们将在字符串声明中尝试另一个运算符。

```
s = "First Word " - "Second Word";
```

在这里，我们将尝试从第一个字符串中减去 "Second word"。当然，这行不通，我们会得到以下错误。

![](img/c2d973d966e3bd0374c67db0671bafd0_288_1.png)

那么，为什么在我们的声明中 + 能用而 - 不行呢？答案是运算符重载。运算符的含义会根据其出现的上下文而改变。当 + 放置在两个字符串之间时，得到的结果与将 + 放置在两个数字之间不同。然而，字符串相当特殊。很难确切地说从一个单词中减去另一个单词意味着什么。计算机在猜测方面非常糟糕。

## 5.12.2 转义序列

C# 中的字符串需要与普通文字处理器有非常不同的处理方式。如果将 C# 视为任何其他文本格式，格式化字符串可能会有些令人困惑。

```
string s = "test a \ line return \ ";
```

如果要添加换行，可能会像上面的图片中所示弄得一团糟。这些换行有时称为换行符或回车符，往往会以意想不到的方式破坏 C#。要在字符串中添加换行符，你需要使用特殊字符。

```
string s = "First line. \n Second Line";
Debug.Log(s);
```

转义序列的作用是将两个普通文本字符转换为更专业的字符，而无需破坏代码的格式。\n 在字符串中出现的位置会创建一个“新行”。\t 在出现的任何位置都会添加一个制表符。

![](img/c2d973d966e3bd0374c67db0671bafd0_288_2.png)

Unity 3D 与大多数 C# 库略有不同，因为它没有实现通常包含的所有不同转义序列。例如，\r 是回车符，\f 也是，这些通常包含在其他常见的 .NET 开发环境中。\n（创建新行序列）更为人所知。

在旧式机械打字机中，回车是一个杠杆，它既能推动纸卷，又能同时添加新行；如今很少见到，除非你是街头诗人。并非所有这些转义字符都有效，但还有几个你会发现很有用。

```
Debug.Log("\"I Want Quotes!\"");
```

因此，如果你想要引号：

![](img/c2d973d966e3bd0374c67db0671bafd0_289_0.png)

你会得到引号。要在控制台中打印双引号，你将使用 '\' 转义序列。以下是常规转义序列列表。

- \a (提示音)
- \b 退格
- \f 换页
- \n 新行
- \r 回车
- \t 制表符
- \v 垂直制表符
- \' 单引号
- \" 双引号
- \\ 反斜杠
- \? 文本问号

除了这些转义序列外，还有另外三种使用频率较低但同样重要的类型。C# 和 Unity 3D 会识别一些通过 \x 后跟两个十六进制值来访问的十六进制字符。我们将在后续章节中了解这些十六进制值和其他转义序列的更多内容。使用十六进制是获取其他语言中常见的更特殊字符的另一种方式。

## 5.12.3 逐字字符串：@

在某些情况下，在字符串前使用 @ 运算符很有用。这告诉 C# 我们实际上不关心格式化，或者无法对字符串进行修改，例如 string s = "This\nThat";，与使用 @ 运算符的 string s = @"This\nThat"; 相反。

```
s = "This\nThat";
Debug.Log(s);
s = @"This\nThat";
Debug.Log(s);
```

这段代码会产生以下结果：

![](img/c2d973d966e3bd0374c67db0671bafd0_290_0.png)

这也意味着一些看起来奇怪的东西：

```
Debug.Log(s);
s = @"this
that and
the other";
Debug.Log(s);
```

打印到控制台

![](img/c2d973d966e3bd0374c67db0671bafd0_290_1.png)

请注意，控制台输出包含在 Visual Studio 中使用的完全相同的内容。如果单词使用缩进对齐，则空白字符会包含在逐字字符串中。之所以允许，是因为逐字运算符。使用 Debug.Log() 时，可以使用逐字运算符来格式化字符串，以便在需要的任何位置包含新行。可以轻松创建包含信息的字符串；在尝试跟踪场景中生物的行为时，情况常常如此。

## 5.12.4 我们学到了什么

我们不会在 Unity 3D 中构建任何文字处理软件。这听起来不太有趣，而且有更好的环境可以做这件事。就字符串而言，我们最好尽可能少地使用它们。

极少数游戏引擎会专注于其文本编辑功能，Unity 3D 也不例外。如果你计划让玩家进行大量书写和格式化来游玩你的游戏，那么你可能会遇到困难。对于大多数用途，例如输入角色名称或设置氏族名称，提供的 string 类将能满足你的需求。

## 5.13 结合所学内容

我们刚刚介绍了循环的一些基本用法。for 循环和 while 循环用途相似，但 for 循环有一些额外参数，可以使其更加通用。我们还介绍了一些关系运算符、一元运算符和条件运算符。结合 if、else if 和 else，我们已经有足够的部分来进行一些有趣的逻辑测试。我们可以开始为语句赋予一些有趣的行为。例如，我们可以使用随时间增长的立方体来构建城市景观。

## 5.13.1 计时器

在 Chapter5 Unity 项目的 Timers_Scene 项目中，我们将从附加到场景中 Timers 游戏对象的 Timers.cs 脚本开始。假设我们想要创建若干座塔，但希望一次创建一座。为此，我们应该使用计时器；因此，我们应该从计时器开始。

```csharp
void Update()
{
    Debug.Log(Time.fixedTime);
}
```

如果我们从 Time.fixedTime 开始，应该看看它单独表现如何。我们会得到一个从 0 开始的控制台输出，然后以每秒一个单位的速度递增。因此，如果我们想在 3 秒后执行某种操作，可以将计时器设置为从 0 开始的 3 秒。

```csharp
if (Time.fixedTime > 3)
{
    Debug.Log("Times Up");
}
```

如果 Time.fixedTime 大于 3，“Times Up”会反复打印到控制台。然而，我们希望它只打印一次，因为我们希望在 if 语句执行时只发生一件事。为此，我们应该添加一种方式来递增我们正在与 Time.fixedTime 比较的数字。

```csharp
if (Time.fixedTime > NextTime)
{
    NextTime = Time.fixedTime + 3;
    Debug.Log("Times Up");
}
```

使用一个名为 NextTime 的类作用域变量，我们可以存储下一次“Times Up”时间，并在达到时更新它。运行此代码会在游戏开始时打印一次“Times Up”。如果 NextTime 被声明为 3，那么我们需要等待 3 秒，第一次 Times Up 才会打印到控制台。

```csharp
public float NextTime;
public int Counter = 10;
```

因此，现在我们有了一个计时器。接下来应该添加某种计数器，以便知道 if 语句执行了多少次。

```csharp
if (Counter > 0)
{
    if (Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + 3;
        Counter--;
        Debug.Log("Times Up");
    }
}
```

首先，添加 `int Counter = 10` 来存储我们想要运行 if 语句的次数。如果 Counter 大于 0，那么我们需要检查我们的 `Time.fixedTime` if 语句。一旦计时器重置，我们需要将 Counter 减 1。一旦计数器不再大于 0，我们就停止。还有更简洁的方法来做到这一点。

```csharp
if (Time.fixedTime > NextTime)
{
    NextTime = Time.fixedTime + 3;
    Counter--;
    Debug.Log("Times Up");
}
```

我们可以减少检查计数器值的额外 if 语句。要合并 if 语句，请使用 `&&` 条件运算符。如果 `&&` 的任一侧为 false，则不会评估 if 语句。因为 if 语句中没有检查计数器的代码，所以没有理由不将其与它包含的 if 语句合并。

现在，我们有了计时器和计数器。我们可以通过将一些变量暴露给编辑器来使其更有用。

```csharp
if (Counter > 0 && Time.fixedTime > NextTime)
{
    NextTime = Time.fixedTime + Delay;
    Counter--;
    Debug.Log("Times Up");
}
```

在一些现有变量前添加 public，而且，让我们去掉添加到 `Time.fixedTime` 的 3，并将其也变成一个变量。这是常见做法；使用一些数字来测试功能，然后一旦功能大致可用，就将一些数字更改为可编辑的参数，这些参数可以交给设计师。

![](img/c2d973d966e3bd0374c67db0671bafd0_292_0.png)


现在我们可以用一个更有用的函数来替换 print ("Time Up");。一旦我们掌握了诀窍，就会开始用建筑块替换方块，但我们将把这留给艺术家，下面的代码目前可以作为一个很好的示例。

```
GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
box.transform.position = new Vector3(Counter * 2f, 0, 0);
NextTime = Time.fixedTime + Delay;
Counter--;
Debug.Log("Times Up");
```

这小段代码会在场景原点周围缓慢地生成一个新立方体。我们使用 Counter 乘以 2，因此每个盒子对象将沿 x 坐标出现在不同的位置。

![](img/c2d973d966e3bd0374c67db0671bafd0_293_0.png)

你可以通过降低我们刚刚添加的 Delay 值来加快过程。如果我们希望在每个计数器间隔创建多个盒子，该怎么办？这个目标可以通过在 if 语句内运行 while 或 for 语句来实现。

```
public float NextTime;
public float Delay = 0.5f;
public int Counter = 10;
```

添加 for 循环是实现这一点的最简单方法。UnityEngine.Random.Range(); 是一个新函数，它返回介于第一个参数和第二个参数之间的数字。我们只是在测试这个，所以可以用任何数字开始。

![](img/c2d973d966e3bd0374c67db0671bafd0_294_0.png)

好的，看起来一切都按我们预期的那样工作。我们应该取出在 Random.Range() 中使用的数字，并将它们转换为更多可在编辑器中使用的公共参数。

```
public float NextTime;
public float Delay = 0.5f;
public int Counter = 10;
public int MinimumHeight = 1;
public int MaximumHeight = 10;
public float XSpacing = 0.5f;
public float YSpacing = 0.5f;
```

添加更多变量来控制间距也会使这更加有趣。

![](img/c2d973d966e3bd0374c67db0671bafd0_294_1.png)

通过调整一些参数，你可以仅用代码构建出这样的东西！我们应该将这么多变量暴露给编辑器的原因是为了允许创作自由。我们对任何系统做得越参数化，就能对数字的含义进行越多的探索。

```
if (Counter > 0 && Time.fixedTime > NextTime)
{
    int vertical = UnityEngine.Random.Range(MinimumHeight, MaximumHeight);
    for (int i = 0; i < vertical; i++)
    {
        GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
        box.transform.position = new Vector3(Counter * XSpacing, i * YSpacing, 0);
    }
    NextTime = Time.fixedTime + Delay;
    Counter--;
    Debug.Log("Times Up");
}
```

如果你觉得大胆冒险，可以给立方体堆叠添加第二个维度。

![](img/c2d973d966e3bd0374c67db0671bafd0_295_0.png)

看看这个。最初只是一个立方体生成系统，现在变成了一个3D像素艺术城市生成器。

```
if (Counter > 0 && Time.fixedTime > NextTime)
{
    for (int i = 0; i < 10 ; i++)
    {
        int vertical = UnityEngine.Random.Range(MinimumHeight, MaximumHeight);
        for (int j = 0; j < vertical; j++)
        {
            GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
            Vector3 position = new Vector3()
            {
                x = Counter * XSpacing,
                y = j * YSpacing,
                z = i * ZSpacing
            };
            box.transform.position = position;
        }
    }
    NextTime = Time.fixedTime + Delay;
    Counter--;
    Debug.Log("Times Up");
}
```

如果我们在这上面花更多时间，甚至可以在生成每个立方体时通过设置其周围的缩放和位置，在大立方体上添加小立方体。我们现在不深入探讨这个；我把这留给你自己去玩。

## 5.13.2 我们学到了什么

我们开始构建更复杂的系统。向类添加函数并在 for 循环中使用它们是一种相当灵活且可重用的设置。这里重要的是要了解编写复杂系统的思考过程。我们从一行代码开始，确保那行代码可用，然后再添加一两行。经过几次迭代，我们从一个简单的计时器变成了一个小立方体形状的像素城市景观。

我们在阅读论坛和下载的资源中的函数时，应该能更自如地阅读复杂的算法。如果遇到新事物，我们应该能够想出一些搜索词来弄清楚我们在看什么。

## 5.14 升级：进入酷炫内容

我们比大多数开始学习编程的人走得更远。到现在，你应该能够阅读一些代码并大致了解它的工作原理。我们已经度过了学习编写 C# 的一些艰难开端，但事情即将变得更加有趣。

程序员用来节省时间的巧妙技巧即将开始发挥作用。如果你有时间，应该回顾第 1 章到第 4 章，以加强对我们一直在学习的核心概念的掌握。

还有一个有趣的话题尚未在任何章节中找到位置。如果你在 Unity 3D 中打开 MagicComponent 项目，你将能够看到一些有趣的行为。假设场景中有一个附加了组件的对象。我们将看一下称为 FirstComponents 的东西，它附加在一个立方体上。

如果主相机有一个附加的组件，其中有几个变量分别设置为 FirstComponent 和 SecondComponent，我们如何将 GameObject 的组件添加到检查器面板中的那个槽位？当然，我们拖动它！

![](img/c2d973d966e3bd0374c67db0671bafd0_296_0.png)

因此，即使变量不是 GameObject，你仍然可以将场景中的对象拖入检查器面板。Unity 3D 足够聪明，能够找到与检查器中槽位相同类型的组件。

此功能还意味着，场景中对象上的任何变量更改都将与持有该变量的 Magic.cs 类建立直接连接。这意味着几件奇怪的事情。首先，场景中的对象是实例，但它们处于一种相当奇怪的悬置状态。其次，变量之间的连接存储在场景文件中的某些魔法数据中。

这种奇怪的悬置状态意味着，当你在编辑器中将一个类拖到对象上时，它会立即被实例化。这种行为不寻常，因为这只发生在 Unity 3D 编辑器中，你的播放器和完成的游戏从未有过这种行为。该类实例化一个对象并将其附加到场景中的 GameObject 上，就好像你使用了 GameObject.Instance() 甚至 new FirstComponent()，或者也许是 Component.Add()，并将其添加到了场景中的 GameObject 上。

Start() 和 Update() 函数没有被调用这一事实意味着游戏没有在运行。然而，该类仍然是由 Assets 目录中的 .cs 文件创建的实例化对象。有一些编辑器脚本在游戏可能未运行时也会运行。编辑器脚本通常用于帮助游戏设计师。

编辑器脚本可以用于专门为 Unity 3D 编辑器创建工具和其他有趣的界面。这些通常在游戏运行时不会运行。我们不应该过度深入 Unity 3D 特定的技巧，因为这会分散我们学习更多 C# 的精力，但如果我们想为 Unity 3D 构建自己的 C# 工具，知道该寻找什么也是很有趣的。

Magic.cs 中的变量在不需要运行 GameObject.Find() 或 Transform.Find() 的情况下就对场景中的对象有一个句柄，这一奇怪事实意味着场景文件中有很多事情在发生。所有这些实际上都存储在 meta 文件中，这些文件在你与他人合作处理 Unity 3D 项目时似乎会出现。

这些 meta 文件是 Unity 3D 场景文件中对象之间这些魔法数据连接所必需的。当然，其他文件设置和项目设置也存储在这些 meta 文件中。如果你打开其中一个，你会发现许多称为 GUIDs 的东西，它代表全局唯一标识符，它们在 meta 文件中用于查找场景中的特定对象并向其应用设置。

不久以前，游戏引擎仅通过 GUID 引用场景中的一切。今天，它们至少从视图中隐藏了，但它们仍然影响着我们作为游戏程序员的生活。我们不能仅通过名称来引用特定对象。如果你有几个名为 GameObject 的对象，那么你将很难记住哪个对象实际上拥有你要找的数据。正因为如此，一切都被分配了 GUID，事情就是这样。





## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 6 中级：行业窍门

接下来的章节内容庞大、深入且令人兴奋。进入一种编程语言意味着发现许多酷炫的技巧。大多数编程语言的基础知识已经介绍过了。从现在开始，你将学习一些让 C# 语言优雅且简洁的更巧妙的系统。与其使用冗长的 if-else 语句链，不如使用 switch 语句。与其拥有一个庞大且失控的不同变量嵌套，不如将它们分组放在结构体中。别担心进步不够快；学习更多关乎旅程而非目标。当然，如果你的目标是开发一款功能丰富的手机游戏，那么请全速向目标前进。只是尽量不要跳着学；这里解释的内容都是有原因的。

### 6.1 本章将涵盖的内容

*漫长的旅程开始了。我们将在这里介绍一些重要概念，包括以下内容：*

- 类作为对象
- 类构造函数
- 数组
- 枚举
- Switch 语句
- 结构体
- 命名空间
- 函数进阶
- 继承进阶
- 类型转换进阶
- 向量相关工作
- Goto
- Out 参数
- Ref 参数
- 运算符重载

本章会多次讨论某些概念，或者更准确地说，我们会从不同角度探讨某些概念，例如类型转换，但我们会将该概念分散到多个章节中。在章节之间，我们还会介绍一些与该主题相关的其他概念。学习单个概念可能意味着在回到原始主题之前，先吸收几个独立的概念。

### 6.2 复习

到现在为止，你已经掌握了相当丰富的术语词汇和一套实用工具，足以应付几乎任何基本任务。向前发展，你将不断扩展自己的能力，并意识到自己还有很长的路要走。即使在软件工程领域工作多年之后，总有更多东西需要学习。即使你觉得已经掌握了一种编程语言，新版本也会发布，这时你需要学习更多功能。

除了学习一种语言之外，大多数公司最终都会布置一项涉及学习另一种编程语言的任务。在现代环境中，你很可能需要在工作中学习一些编程语言。这可能涉及了解诸如 Scala 或 PHP 之类的语言，又是一种你需要学习的编程语言。

学习更多编程语言并没有你想象中那么令人生畏。一旦你掌握了一种语言，学习另一种就会容易得多。关键字 var 在许多其他编程语言中用于完全相同的上下文。它是用于存储变量的关键字。在 C# 中，我们看到 `var v = "things"`，这与 JavaScript 中的 `var v = "things"` 类似。

到目前为止，本书中介绍的原理足够通用，以至于几乎所有其他编程语言都有类似的概念。几乎所有语言都有条件和运算符。大多数语言使用标记和空白的方式也相同。

### 6.2.1 类成员

当你在 C# 代码顶部添加 using UnityEngine 时，Unity 3D 提供的类将变得可访问。该库中找到的所有类都有名称，你可以直接在自己的代码中使用。这包括 Input，Input 的所有成员都已导入到你的代码中。

### 6.2.1.1 基本示例

跟随第 6 章 Unity 3D 项目中的 ClassMembers_Scene 和 ClassMembers 脚本进行操作。让我们先从一个新类开始，这个类将包含一些函数。我们之前通过在项目面板中创建新的 C# 类来做过这件事。

```csharp
public class Members
{
    public void FirstFunction()
    {
        Debug.Log("FirstFunction");
    }
}
```

创建一个名为 Members.cs 的新类，因为我们将使用 Members 类的成员。然后我们将添加 public void FirstFunction() 并携带 Debug.Log("First Function")，以便在调用时向控制台面板打印内容。

类所包含的内容有两种分类：数据成员和函数成员。如你所料，函数成员是执行并对数据运行逻辑的代码行。数据成员是类中可访问的变量。

在我们一直滥用的示例类中，我们将在 Start() 函数中添加以下行：

```csharp
void Start()
{
    Members m = new Members();
}
```

这创建了所谓的实例。我们将标识符 m 赋值为 Members 类的新副本或实例。关键字 new 用于创建新实例。Members(); 用于告诉 new 关键字我们使用的是哪个类。看起来我们像是在将类用作函数，在某种程度上确实如此，但我们将把这些细节留到第 6.3.3.1 节。

m 变量是 Members 类的一个实例，现在是我们可以在函数中使用的东西。当我们使用 m 时，可以访问其成员。

```
28 | void Start()
29 | {
30 | Members m = new Members();
31 | m.
32 | }

void Members.FirstFunction()
34 | {
35 | }
```

输入 "m." 后，Visual Studio 中会弹出一个新窗口，显示 m 可以执行的操作列表。FirstFunction 以及一些其他项目都在列表中。这些其他项目是 Object 能够执行的操作。访问类中的不同函数只是使用点运算器的简单问题。

```csharp
void Start()
{
    Members m = new Members();
    m.FirstFunction();
}
```

在 m. 后面添加 FirstFunction(); 完成。当脚本附加到场景中的立方体或其他对象上运行时，将产生以下控制台输出。对象及其成员有许多用途；不过，仅凭这一个示例可能不够清楚。

![](img/c2d973d966e3bd0374c67db0671bafd0_301_0.png)

### 6.2.1.2 以程序员的思维思考

窥探程序员的思维过程，会发现一个逐步评估情况并为每个步骤找到解决方案的过程。计划始于一个总体目标，但找到达到目标的微小增量步骤同样重要。

收集数据，然后对数据进行一些操作。然后逻辑在这种情况下占据主导地位，因为程序员不仅需要调查他或她必须使用的每个函数，还必须在编写代码时理清思维过程。

直觉和演绎是编程的重要组成部分。程序员需要猜测他或她应该寻找什么样的函数。随着每个新开发环境的出现，程序员需要学习软件的应用程序编程接口，即你（程序员）与你正在使用的应用程序（在此例中为 Unity 3D）之间的接口。

在这一点上，我们有一些基本工具可以为我们的游戏场景做一些有趣的事情。但是，要制作游戏，我们将从键盘、鼠标以及玩家可能想要使用的任何其他输入设备读取输入。一个合适的起点是在 Visual Studio 的解决方案资源管理器中查找单词 "input"。

深入 UnityEngine.dll 并展开 UnityEngine 库。你应该会发现一个看起来非常有希望的 Input 类。从此，我们可以开始在 input 中寻找对我们有用的函数。在这一点上，我应该提到，程序员似乎都使用一套独特的词汇。

单词“Get”和“Set”通常被程序员用于获取和设置值。对于获取键盘命令，我们应该寻找一个为我们获取东西的函数。我们可以在 Input 的众多函数中找到“GetKey”。

```
public static bool GetKey (string name) ...
public static bool GetKey (KeyCode key) ...
public static bool GetKeyDown (string name) ...
public static bool GetKeyDown (KeyCode key) ...
public static bool GetKeyUp (string name) ...
public static bool GetKeyUp (KeyCode key) ...
```

每个函数似乎都有一个 string name 和 KeyCode key。我们确实提到过，重复使用名称意味着擦除先前使用过的名称。然而，这并不总是成立。在函数的情况下，当你重复一个名称时，你可以共享该名称，只要你对括号中的参数做一些不同的事情。这称为重载，我们将在第 6.13.1 节中了解更多相关内容。了解你正在查看的内容是件好事，这样你就不会迷失方向。

既然我们找到了看起来有用的东西，那么如何使用它呢？“GetKey”函数看起来是一个公共函数，这很好。带有 public 关键字的函数是我们被允许使用的函数。

在数字中使用点运算符时，如果在数字末尾添加 f，会将 int 转换为 double 或 float。当你在 UnityEngine 中找到的类名称后面添加点运算符时，你是在请求访问类成员。在此例中，我们在 Input 中找到了 GetKey，因此我们在 Input 后面使用点运算符来访问该函数。

有两个 GetKey 函数。第一个的参数中写有“KeyCode key”，第二个的参数中写有“string name”。这意味着我们有两个可用的选项。当你添加第一个左括号时，MonoDevelop 会弹出一些帮助项。

![](img/c2d973d966e3bd0374c67db0671bafd0_302_0.png)

这些帮助项帮助你填空。有许多 KeyCode 选项可供选择。你可以通过滚动弹出窗口查看它们全部。我选择了 KeyCode.A。为了测试这一点，我猜测按下键盘上的 A 键将会改变某些东西。在 Example.cs 文件中，添加以下内容：

```csharp
bool AKey = Input.GetKey(KeyCode.A);
Debug.Log(AKey);
```

我们将 bool AKey 设置为这个函数；为什么是 bool，为什么要这样做？请记住，该函数被指定为 public static bool。最后一个词就是我们使用 bool AKey 的原因。我们设置的变量类型与函数的返回类型匹配。





最后，我们正在打印 AKey 的值。运行游戏并按下键盘上的 A 键，读取 Unity 3D 的 Console 输出。

![](img/c2d973d966e3bd0374c67db0671bafd0_303_0.png)

当 A 键按下时，我们得到 True；当它未按下时，我们得到 False。看来我们的猜测是正确的。我们的 AKey 布尔值现在由 Input 类的成员函数 GetKey 控制。我们知道 GetKey 的返回类型，因为在函数名称之前写了 bool。我们也知道如何通过点运算符访问 Input 内部的函数。

让我们继续。为 WKey、SKey 和 DKey 创建布尔值。这将允许我们使用许多不同游戏中常见的经典 WASD 键盘输入。然后我们将它们设置为我们将从 Input 使用的不同 GetKey。

现在我们要让立方体移动，所以我们将查看 Transform 类。为了移动立方体，我们将跟踪当前位置。为此，我们将创建一个名为 pos 的 Vector3 作为类作用域变量。

```
position = transform.position;
```

我们要做的第一件事是在游戏开始时将 pos 设置为对象的当前位置。这意味着我们可以在游戏开始时将立方体放置在场景中的任何位置，而 pos 会知道我们从哪里开始。

```
bool AKey = Input.GetKey(KeyCode.A);
bool WKey = Input.GetKey(KeyCode.W);
bool SKey = Input.GetKey(KeyCode.S);
bool DKey = Input.GetKey(KeyCode.D);
```

在名为 Update() 的函数中，我们将在每一帧将立方体的 transform.position 设置为 pos。这意味着如果我们更改 pos Vector3 变量的 x、y 或 z，立方体将移动到该 Vector3。现在我们需要做的就是在按下某个键时更改 position.x 和 position.z。

```
if (AKey)
{
    position.x = position.x - 0.1f;
}
if (DKey)
{
    position.x = position.x + 0.1f;
}
if (WKey)
{
    position.z = position.z + 0.1f;
}
if (SKey)
{
    position.z = position.z - 0.1f;
}
transform.position = position;
```

我在 Update() 函数开头创建的每个布尔值控制下添加了一个 if 语句。然后我们根据希望立方体移动的方向，通过添加或减去一个小值来更改 position.x 和 position.z。试试这个，并尝试一些不同的值。

这不是唯一的解决方案，也不是最好的。这是一个简单且相当受限的解决方案。速度是恒定的，立方体的旋转也是固定的。如果我们想改进这个解决方案，我们需要一种更好的方法来处理许多变量。

编程很大一部分是从基础开始，然后在以后进行改进。你从已知的事物开始，添加你弄明白的东西。一旦你学到更多，你就回去做出更改。这是一个永无止境的过程。随着程序员学到更多并弄明白更多巧妙的技巧，他们的新代码将使用更多巧妙的技巧编写。

## 6.2.2 返回

return 关键字很强大，是一个非常巧妙的技巧。它有几种不同的用法，但最有用的无疑是将函数转换为数据。如果一个函数不输出数据，它的返回类型就是 void。例如，我们一直在使用 void Start() 和 void Update()。

void 表示该函数不需要返回任何数据；在这样的函数中使用关键字 return 返回 void 或无。任何位于返回类型之前的关键字都会修改函数的操作方式；例如，如果我们想让函数对其他类可用，我们需要在返回类型之前加上关键字 public。

### 6.2.2.1 基本示例

使用 return 关键字为函数赋予一个值。你可以使用函数名，就好像它是函数的返回值一样。

```
int ImANumber()
{
    return 3;
}
```

在 Start() 函数中，以下代码将 3 发送到控制台。

```
Debug.Log(ImANumber());
```

运行这个基本示例时，你会在 Console 面板中看到打印出的 3。为了证明 ImANumber() 就是一个 3，你甚至可以对该函数进行数学运算。在以下示例中，你会在 Console 面板中看到许多打印出的 6。

```
Debug.Log(ImANumber() + ImANumber());
```

当我们想要减少单个函数中的复杂性时，通常需要将代码分离到其他更小的函数中。这样做可以使我们的工作更不杂乱，更易于管理。一旦代码被分离到不同的小函数中，它们就成为可以包含自身复杂性的独立命令。

我们将减少 Update 循环中所需的行数。为此，我们将编写一个返回类型为 Vector3 的自定义函数。减少你需要理清的代码行数有时是整洁代码的目标。

ImANumber() 不是变量；它是一个函数；更确切地说，它是一个返回值的函数。换句话说，你无法像以下示例那样向 ImANumber() 赋值：

```
ImANumber() = 7;
```

有方法可以做类似的事情。我们需要使用括号中的内容为 ImANumber() 赋值，以便它返回该值。

## 6.2.3 参数，又称“Args”（与海盗无关）

我们之前在用三个参数初始化“Vector3 (x, y, z)”时就见过参数（又称 args）的用法。现在来看一个非常简单且接受一个参数的函数。

### 6.2.3.1 基本示例

这个函数接受一个数字并返回它。

```
int INeedANumber(int number)
{
    return number;
}
```

函数 int INeedANumber(int number) 在我们的 Start() 函数中被使用。参数字段填充了 int number，表明两件事。第一是我们期望出现在函数参数列表中的类型，以及 int 参数的名称或标识符。参数列表中的标识符 number 在函数的作用域内都存在。

```
Debug.Log(INeedANumber(1));
int val = INeedANumber(3) + INeedANumber(7);
Debug.Log(val);
```

在这个第二个示例中，我们将 `INeedANumber()` 函数用作一个数字。碰巧的是，它与我们在其参数列表中使用的数字相同。当我们打印 val 时，Console 面板会打印出 10。然而，情况不一定如此。

```
Debug.Log(INeedANumber(1));
int val = INeedANumber(3) + INeedANumber(7);
Debug.Log(val);
```

如果我们将返回值修改为 number +1 并运行前面的示例，Console 面板将打印出 12。这等同于将 4 和 8 相加，或者函数内部发生的 3 + 1 和 7 + 1。

### 6.2.3.2 多个参数

当你看到括号中没有任何内容的函数时，程序员说该函数不接受参数。或者更确切地说，该函数不需要任何参数来完成其工作。我们可以通过向函数添加另一个参数来扩展这一点。要告诉 C# 你的两个参数是什么，你用逗号将它们分开，并遵循相同的类型后跟标识符的约定。

```
int INeedTwoNumbers(int a, int b)
{
    return a + b;
}
```

这在 `Start()` 函数中被使用，如下所示：

```
Debug.Log(INeedTwoNumbers(7, 10));
```

该函数接受两个参数，将它们相加，然后将结果打印到 Unity 3D 的 Console 面板。仅为了清晰起见，你可以为参数使用任何类型的参数。唯一的条件是最终结果需要与返回值的类型相同。更简单地说，当函数被声明时，其返回类型由声明时使用的关键字设置。这也包括你自己编写的数据类型。我们稍后会看看这一点，但目前我们将使用一些已经见过的数据类型。

```
int INeedTwoNumbersOfDifferentTypes(int a, float b)
{
    return a + (int)b;
}
```

混合不同类型可能会产生一些有趣的效果，其中一些可能是意想不到的。我们将在开始学习类型转换时稍后研究混合类型的后果，但目前请自行观察这种行为并做一些笔记。要将 float 值转换为 int 值，你在 float 前面加上你想要转换成的数字类型，使用 `(ToType) DifferentType`，但我们稍后会再讨论类型转换。到目前为止，我们一直返回与进入函数的相同数据类型；情况不一定如此。一个返回布尔值的函数不需要在其参数列表中接受布尔值。





bool NumbersAreTheSame(int a, int b)
{
    bool returnValue;
    if (a == b)
    {
        returnValue = true;
    }
    else
    {
        returnValue = false;
    }
    return returnValue;
}

在这种情况下，如果 a 和 b 是相同的数字，则函数返回 true。如果两个数字不同，则函数返回 false。这工作良好，但如果我们使用多个 return，也可以将代码缩短几行。

bool NumbersAreTheSameSimple(int a, int b)
{
    if (a == b)
    {
        return true;
    }
    else
    {
        return false;
    }
}

return 关键字可以出现在多个位置。然而，这可能会导致一些问题。如果我们仅基于有限的情况返回一个值，编译器会捕获此问题。

bool ~~NumbersAreTheSameSimple~~(int a, int b)
{
    if (a == b)
    {
        return true;
    }
    // else
    // {
    //     return false;
    // }
}

此示例将导致以下错误：

```
Assets/Example.cs(16,6): error CS0161: `Example.NumbersAreTheSame(int, int)': not all code paths return a value
```

上述内容最简单的形式是在单行上返回。

bool NumbersAreTheSameMostSimple(int a, int b)
{
    return a == b;
}

其余的可能性都需要有一个返回值。就 Unity 3D 所期望的而言，代码的所有路径都需要返回一个有效的 bool。返回值始终需要被满足，否则代码将无法编译。

### 6.2.3.3 使用参数

反复进行这些小更改变得麻烦，因此他们将一些事情留给其他人更改，直到他们喜欢结果为止。Input 类中的每个函数都返回一个唯一值。我们可以通过查看 `Input.GetKey()` 的结果来观察这些。

输入 Input 后，将显示带有 Input 类成员的弹出窗口。其中包括 GetKey。输入 GetKey 并添加第一个括号后，将显示带有各种输入列表的另一个弹出窗口。选择 KeyCode.A。还有许多其他输入选项可用，请随意尝试它们。

要测试此代码，请运行游戏并观察 Console 面板中的输出。按住键盘上的 "a" 键，并在按下按键时观察 false 输出被替换为 true。使用 `print()` 函数一次测试一件事是检查各种函数功能的简单方法。测试 `Input.GetKey()` 函数中找到的各种其他按键。

```
Vector3 Movement(float dist)
{
    Vector3 vector = Vector3.zero;
    if (Input.GetKey(KeyCode.A))
    {
        vector.x -= dist;
    }
    if (Input.GetKey(KeyCode.D))
    {
        vector.x += dist;
    }
    if (Input.GetKey(KeyCode.W))
    {
        vector.z += dist;
    }
    if (Input.GetKey(KeyCode.S))
    {
        vector.z -= dist;
    }
    return vector;
}
```

我们应该向 Movement() 函数添加一个参数。通过这种方式，我们可以以简单的方式更改 Movement() 函数内部的变量，并保持函数的可移植性。用参数名称替换 0.1f 值。这意味着放入函数参数列表中的任何内容都将复制到使用它的每个语句中。

这意味着我们需要向 Movement() 函数的参数列表传入一个参数。我们可以通过输入一个简单的 float 来测试，这是 Movement() 参数列表所期望的。

```
transform.position += Movement(0.2f);
```

这意味着我们只是减少输入数字的次数。我们希望使这个数字更易于编辑，并且可以在编辑器中修改。

```
public float Speed;
```

添加一个 public float，以便 Inspector 面板可以看到它。然后将变量添加到 Movement() 的参数列表中。

![](img/c2d973d966e3bd0374c67db0671bafd0_309_0.png)

在 Inspector 面板中更改 Delta 的值并运行游戏。现在，WASD 键将以不同的速度移动立方体，这要归功于使用公共变量。有几种不同的方法可以做到同样的事情。例如，我们可以忽略使用参数，并用 Delta 代替 Dist。然而，这意味着函数将依赖于函数外部的一行代码才能工作。在您想要使用函数的每个地方，都必须在类级别编写 public float Delta 语句。

## 6.2.4 赋值运算符

用于向变量填充数据的运算符称为赋值运算符。在之前的章节中，我们一直使用 = 为变量赋值。有不同类型的赋值运算符具有附加功能。

```
void UpdateAssignmentOperators()
{
    transform.position += new Vector3(0.1f, 0, 0);
}
```

向 Vector3 介绍 += 运算符。当成对使用运算符时，它们之间没有空格。+ 运算符将两个值相加。= 运算符将值赋给变量。如果 + 和 = 之间有空格，将引发语法错误。+= 运算符允许您将两个向量相加，而无需再次使用原始变量名。这也适用于单个数字。An int MyInt += 1; 同样有效。与其使用 position.z = position.z + 0.1f，不如使用 position.z += 0.1f，这样输入更少。如果您运行上面的代码，您将看到立方体向正 x 方向滑动。

### 6.2.4.1 基本示例

该示例使用在 ClassMembers 脚本的 Update() 函数中调用的函数。正如我们在 ++ 和 -- 一元运算符中所见，+= 运算符及其负向版本 -= 的工作方式类似。一个重要且容易忘记的区别是，++ 和 -- 仅适用于整数数据类型。+= 和 -= 适用于整数和浮点数据类型。

```
float f = 0;
void UpdateAssignmentOperators()
{
    f += 0.25f;
    Debug.Log(f);
}
```

在此示例中，f 变量将在每次调用 update 时增加 0.25f。在上面的代码片段中，这种增加是整数无法完成的。这就像说 f = f + 0.25f；虽然 += 看起来更整洁，或者程序员可能会说“更简洁”。更改主要是出于美观考虑，程序员是一群挑剔的人，因此 += 是增量值的首选方法。

学习编程的一部分是解读晦涩运算符背后的含义，这只是一个例子。我们肯定会遇到更多神秘的运算符，但如果您慢慢学习并练习使用它们，您会很快掌握它们。

```
transform.position += Movement(Speed);
```

与其使用新的 Vector3 来添加到 transform.position，不如使用一个函数。要使其工作，函数必须具有 Vector3 返回类型。为了使函数返回该类型，我们需要在函数中包含 return 关键字。

```
void UpdateAssignmentOperators()
{
    transform.position += Offset();
}
```

```
Vector3 Offset()
{
    return new Vector3(0.1f, 0.2f, 0.3f);
}
```

此函数现在是一个 Vector3 值。基于任何外部更改，返回的值也可以更改。这使我们的函数非常灵活且更加实用。同样，如果您运行此代码，立方体将向 x 轴滑动。此示例和之前的示例正在做完全相同的事情。不要忘记 C# 区分大小写，因此请确保整个函数中向量的名称相同。

```
Vector3 vector = Vector3.zero;
if (Input.GetKey(KeyCode.A))
{
    vector.x -= dist;
}
if (Input.GetKey(KeyCode.D))
{
    vector.x += dist;
}
if (Input.GetKey(KeyCode.W))
{
    vector.z += dist;
}
if (Input.GetKey(KeyCode.S))
{
    vector.z -= dist;
}
return vector;
```

如果 += 用于向值添加数字，则 -= 从数字中减去一个值。还有更多此类变体，但它们将不得不等到第 8.9 节。

Movement() 函数是可移植的。如果您将函数复制到另一个类，您就创建了可重用代码。正如任何程序员都会告诉您的，您应该始终编写可重用代码。该函数大部分独立运行。它依赖于函数外部的很少几行代码。它不依赖任何类作用域变量，因此您只需复制函数中现有的代码行。

此函数并非完全没有外部依赖。Input.GetKey 函数确实依赖于 UnityEngine 库，但有方法可以进一步减少这种依赖。要找出其他降低复杂性和依赖性的方法，我们需要学习更多技巧。

无论您何时需要读取输入并返回一个 Vector3 来移动某物，都可以使用此函数。将函数复制并粘贴到任何类中，然后将 transform.position += Movement(); 添加到该对象的 Update() 函数中，按下 WASD 键时它就会移动。

## 6.2.5 我们学到了什么

之前的讨论是对参数和返回值的介绍。我们开始学习如何使用类成员以及如何查找它们。还有很多东西要学，但我认为我们有了一个相当不错的开端，并有足够的基础通过在游戏引擎中摸索来构建。

是时候开始让函数与其他函数通信了，为此，我们将开始编写一些可以相互通信的更多类。访问其他类将需要一些更有趣的技巧，随着我们学到的一切，我们扩展了可以用来构建工具的范围。

## 6.3 构建游戏—第 4 部分

玩家在游戏中看到的内容是游戏玩法的重要部分。摄像机控制与玩家控制同样重要。我们为玩家创建了一个简单的输入系统来移动和射击。接下来应该添加一些基本的摄像机行为。

### 6.3.1 ChaseCamera

如果目标是让摄像机简单地跟随玩家，我们可以使用一个简单的脚本，该脚本使用玩家的 x 和 z 坐标并将其添加到摄像机。我们需要查看一些技巧，以获得符合预期的效果。首先，我们将从一个类似于第 5 章中 Mover 脚本的脚本开始。

```
```csharp
public class ChaseCamera : MonoBehaviour
{
    private GameObject _Target;
    private GameObject Target...

    private void Update()
    {
        if (Target == null)
            return;
    }
}
```
```





一个跟随玩家的摄像机应保持与 Player 的相对位置。帧与帧之间目标位置的差值可用于移动摄像机。

```
private Vector3 Offset;
private void Update()
{
    if (Target == null)
        return;
    // Calculate the difference between previous position
    // and the new position.
    Vector3 diff = Target.transform.position - Offset;
    // Move the camera to that difference.
    transform.position += diff;
    // update the Offset value.
    Offset = Target.transform.position;
}
```

随着玩家移动和调用更新，我们通过维护一个 Vector3 Offset 来计算该移动。当 Player 对象移动时，Target.transform.position 会发生变化。我们将玩家位置减去 Offset 作为差值进行跟踪。计算完成后，将该差值加到摄像机的位置上。摄像机位置更新后，Offset 会使用 Target 的当前位置进行更新。

## 6.3.2 瓷砖地板生成器

这就是一个简单的摄像机跟随系统示例。但环境呢？在单调的白色地板上跑来跑去并不有趣。程序生成的地板平面可能会更有趣。

```
[ExecuteInEditMode]
public class FloorGenerator : MonoBehaviour
{
    // Trigger in the Inspector Panel to
    // generate tiles
    public bool GenerateTiles;
    // Original prefab objects to make
    // a tile floor from
    public GameObject[] TileOriginals;
    // A list of tiles to store if
    // we want to make new tiles
    public GameObject[,] TileObjects;
    // How many tiles to make
    public int Width;
    public int Depth;
    private List<GameObject> TileObjectList;
}
```

脚本中的各种系统可以在游戏开始前在编辑器中更新。这些系统通过所谓的 Attribute 添加。名为 [ExecuteInEditMode] 的 Attribute 可以添加到脚本中，以便在游戏开始前启用其执行。我们将在第 8.10 节中详细介绍这一点。简而言之，这个特定的 Attribute 允许在设置场景时计算 Update()。

```
if (GenerateTiles)
{
	GenerateTiles = false;
}
```

为了控制生成瓷砖的频率，我们使用一个名为 GenerateTiles 的 bool。这样可以防止 Update() 每帧都生成新瓷砖。使用数组来保存对几个预制体的引用，我们将使用这些预制体来生成瓷砖地板。在这里，我们有一个浅色瓷砖和一个深色瓷砖。一个名为 TileObjectList 的 <GameObject> 列表用于存储生成的瓷砖。通过它，我们可以存储生成的瓷砖。这用于记住生成的瓷砖，以便在生成新瓷砖之前清除它们。该列表用于遍历所有生成的瓷砖对象。

```
//clear any tiles that might already be there
foreach (GameObject tile in TileObjectList)
{
	DestroyImmediate(tile);
}
TileObjectList = new List<GameObject>();
```

Width 和 Depth 参数用于将 TileObjects 存储在二维数组中。使用一个简单的系统在不同瓷砖之间交替，以选择要实例化哪个原始瓷砖。

```
TileObjects = new GameObject[Width, Depth];
for (int x = 0; x < Width; x++)
{
	for (int z = 0; z < Depth; z++)
	{
		int o = (z + x) % TileOriginals.Length;
		TileObjects[x, z] = GameObject.Instantiate(TileOriginals[o], transform);
		TileObjects[x, z].transform.position = new Vector3()
		{
			x = x - (Width / 2),
			z = z - (Depth / 2)
		};
		// keep track of what to delete when we
		// need to make a new set of tiles.
		TileObjectList.Add(TileObjects[x, z]);
	}
}
```

值 int o = (z + x) % TileOriginals.Length; 会随每个对象递增。然后返回一个随每个瓷砖递增的值。该值限制为原始列表中的瓷砖数量。然后使用 x - (Width/2) 和 z - (Depth/2) 定位每个瓷砖实例。这样可以使瓷砖围绕原点生成。如果没有这个，瓷砖将从原点开始，但只向原点周围的正象限扩展。随着瓷砖的创建，它们会被添加到列表中，以便在更改大小并创建新一组瓷砖时轻松删除它们。

生成瓷砖后，列表会将它们复制到 TileObjects 数组中，以便在创建新一组之前删除它们。

![](img/c2d973d966e3bd0374c67db0671bafd0_315_0.png)

现在可以生成小型或大型瓷砖数组。更改 Width 和 Depth 参数，并单击 GenerateTiles 布尔复选框以更改网格大小。

![](img/c2d973d966e3bd0374c67db0671bafd0_315_1.png)

使用脚本在场景编辑中生成结果很有用。当生成的数据保存在场景中时，除非运行编辑器，否则不会再次生成。手动复制和放置瓷砖会很乏味。与其放置瓷砖，不如花时间构思新的游戏元素。

在使用系统生成瓷砖时，有一些需要考虑的事项。首先，我们需要保存已创建对象的列表。当复选框触发创建许多对象时，我们应该删除场景中已存在的对象。

## 6.3.3 我们学到了什么

本章展示了大量新语法。随着后续章节的学习，你对关键字和变量类型创建及使用方式的熟悉程度将赶上刚才看到的内容。本项目应作为拆解和实验的起点。

这里的代码故意编写成小而易于消化的块。每个类都有清晰且专注的目的。在实践中，代码应编写成小而易于分离的组件。这使得编辑和更改每个组件的工作方式更加容易。在开始自己的项目时，请牢记这一点。

## 6.4 类构造函数

跟随 Chapter6 Unity 3D 项目中 ClassConstructors 对象上的 ClassConstructors_Scene 中的 ClassConstructors 脚本。脚本中编写了以下示例：

```
class Zombie
{
}
```

我们一开始信息很少。随着分配成员字段和成员函数，我们为类创建存储数据的位置，并为类提供功能。

```
class Zombie
{
    public string Name;
    public int BrainsEaten;
    public int HitPoints;
}
```

这些参数的用途可通过其名称和用途推断。当我们在游戏中创建一个新的 Zombie() 时，可以花接下来的几行来初始化他的参数。当然，我们可以根据需要添加尽可能多的参数，但对于本示例，我们将限制自己只使用几个不同的对象。

```
void Start()
{
    Zombie rob = new Zombie();
    rob.Name = "Zombie";
    rob.HitPoints = 10;
    rob.BrainsEaten = 0;
}
```

C# 提供的一种简单方法是在一组花括号中添加类的参数。Zombie 中的每个字段都可以通过此方法访问。每个字段之间用逗号分隔，而不是分号。

```
Zombie rob = new Zombie()
{
    Name = "Zombie",
    HitPoints = 10,
    BrainsEaten = 0
};
```

请注意右花括号后的尾随“;”。这种系统并不能大大减少所需的工作量。对于 Zombie 类中提供的每个公共数据字段，我们需要使用字段名称并为其赋值。为每个新僵尸这样做可能看起来有点额外的工作。

在构建原型和快速拼凑代码时，像这样的快捷方式可以指示我们打算如何使用类对象。与其想出所有可能性并试图预测类将如何使用，通常最好先使用类，尝试各种方法，然后稍后再进行更改。

### 6.4.1 基本示例

类构造函数可以节省一些额外的工作。你可能已经注意到，语句 `Zombie rob = new Zombie()` 在其正在实例化的类后面有一对括号。当实例化类 `Zombie()` 时，我们可以为此行提供额外信息。要启用此功能，我们需要向 `Zombie()` 的类添加一个构造函数。这看起来如下：

![](img/c2d973d966e3bd0374c67db0671bafd0_317_0.png)

为了使此示例更有意义，我们将使用以下代码：

```
class Zombie
{
    public string Name;
    public int BrainsEaten;
    public int HitPoints;
    /* ... */
    public Zombie()
    {
        Name = "Zombie";
        BrainsEaten = 0;
        HitPoints = 10;
    }
}





在数据字段之后，我们创建一个以类命名的新函数。这个函数称为类构造函数。函数 `public Zombie()` 包含赋值语句，其作用与我们之前使用的类实例化代码相同。

```
Zombie rob = new Zombie();
```

这条语句 `Zombie rob = new Zombie();` 在 `Zombie` 类中调用 `Zombie()` 构造函数。当构造函数被调用时，`Name`、`BrainsEaten` 和 `HitPoints` 会同时被赋值。然而，这会假设每个僵尸都叫 "Zombie"，没有吃过脑子，并且有 10 点生命值。这不太可能适用于所有僵尸。因此，我们希望为类构造函数提供一些参数。

```
public Zombie(string name, int hitPoints)
{
    Name = name;
    BrainsEaten = 0;
    HitPoints = hitPoints;
}
```

通过向接口添加一些参数，我们在类实例化时可以接收一些数据。

```
Zombie rob = new Zombie("Rob", 10);
```

当我们创建一个新僵尸时，可以同时为其命名并分配生命值，而无需记住类的数据字段标识符。当构造函数被调用时，第一个字段对应一个字符串名称，然后通过 `Name = name;` 语句将其赋值给 `Name`。假设新僵尸还没有机会吃任何脑子，因此我们可以在实例化时将其赋值为 0。最后，我们可以使用第二个参数 `int hitPoints`，并通过构造函数中的 `HitPoints = hitPoints;` 语句将其赋值给实例的 `HitPoints`。

类构造函数允许我们在每次实例化新类时，使用唯一的数据来实例化类。

将此投入使用需要几个额外的步骤。

```
public Zombie(string name, int hitPoints, Vector3 startPosition)
{
    Name = name;
    BrainsEaten = 0;
    HitPoints = hitPoints;

    // find the zombie from the Resources folder.
    gameObject = Resources.Load("ZombiePrimitive") as GameObject;
    // add the resource to the scene.
    Instantiate(gameObject);

    gameObject.name = Name;
    gameObject.transform.position = startPosition;
    height = Random.Range(1f, 3f);
    gameObject.transform.localScale = new Vector3()
    {
        x = 1,
        y = height, // give him a random height
        z = 1
    };
}
```

通过给每个僵尸添加网格，我们可以更直接地在场景中观察新僵尸的实例化。为了更清晰，我们创建一个具有随机 x 和随机 z 位置的向量，这样它们就可以出现在不同的位置。

```csharp
string[] names = new string[] { "Stubbs", "Rob", "White" };
for (int i = 0; i < names.Length; i++)
{
    Vector3 startPosition = new Vector3(i, 0, 0);
    Zombie z = new Zombie(names[i], Random.Range(5, 10), startPosition);
}
```

为了使用不同的参数，我们创建一个新的僵尸名称列表。然后在 for 循环中，为列表中的每个名称创建一个新僵尸。此外，我们使用 `Random.Range(10, 15)` 为每个僵尸分配一个随机的生命值，该函数会为每个僵尸分配 10 到 15 之间的随机数字。

![](img/c2d973d966e3bd0374c67db0671bafd0_319_0.png)

### 6.4.2 我们学到了什么

类构造函数非常有用，在创建新类时几乎应该始终创建它。我们也被允许创建多个系统来使用构造函数。我们将在 6.13.1 节关于函数重写的内容中介绍这一点，但现在我们只能到此为止。

在构建类时，重要的是要思考每个对象之间可能会有什么变化。这些变化可以转化为构建到构造函数中的选项。赋予每个对象使用不同选项进行创建的能力，可以实现更多的游戏玩法和外观变化。使用构造函数可以更轻松地设置初始颜色、行为和起始变量。替代方案是先创建新对象，然后在对象已经在场景中后更改其值。

## 6.5 数组回顾

到目前为止，我们已经熟悉了开始编写代码所需的知识点。在第 7 章中，我们将更熟悉名为 Visual Studio 的集成开发环境，并深入学习变量和函数。

让我们从一个任务开始。程序员通常需要做一些特定的事情，为了扩展我们的知识并迫使自己学习更多，我们将做一件需要一些新技巧才能完成的简单事情。如果我们要制作一个包含大量角色的游戏，我们将制作并跟踪许多不同的信息，例如位置、大小和类型。

### 6.5.1 在 Unity 3D 中使用数组

要跟随学习，请打开第 6 章 Unity 项目，打开 ArraysRevisited_Scene，并打开附加到同名游戏对象上的 ArraysRevisited 脚本。

到目前为止，我们处理过的变量都只保存一个值。例如，`int i = 0;` 中的变量 `i` 只保存一个值。在一次只处理一件事时，这工作得很好。但是，如果我们想要一大堆对象协同工作，我们需要将它们在内存中分组在一起。

如果需要，我们可以为每个箱子 `GameObject` 设置一个单独的变量，如下所示：

```
public GameObject box1;
public GameObject box2;
public GameObject box3;
public GameObject box4;
public GameObject box5;
public GameObject box6;
public GameObject box7;
public GameObject box8;
public GameObject box9;
public GameObject box10;
```

虽然这样可行，但这会让程序员在 3 秒内头疼不已，更不用说如果你想对一个箱子做些什么，就得为其他每个箱子重复代码。这太糟糕了，编程本应让事情变得更简单，而不是更难。这时数组就派上用场了。

```
public GameObject[] boxes;
```

啊，太好了，10 行变成了一行。这里有一个非常重要的区别。`GameObject` 后面有一对方括号，表示我们要创建一个游戏对象数组。方括号用于告诉变量，我们要将变量的单数形式变为复数形式。这对任何其他类型的数据都适用。

```
// a single int
int MyInt;
// an array of ints
int[] MyInts;
// a single object
object MyObject;
// an array of objects
object[] MyObjects;
```

要告诉 `boxes` 变量它将容纳多少个元素，我们需要在开始填充数据之前用其大小初始化数组。这有点像我们在 3.10.2 节中初始化的 `Vector3`。我们有几种选择。我们可以直接告诉 boxes 它将容纳多少个元素。

```
public GameObject[] TenGameObjects = new GameObject[10];
```

或者，我们可以使用 `Start()` 函数和一个公共 int 变量来初始化箱子的数量。

```
public int numBoxes = 10;
public GameObject[] SomeBoxes;
private void Start()
{
    SomeBoxes = new GameObject[numBoxes];
}
```

在上面的代码中，我们将添加一个 `numBoxes` 变量，然后将 `boxes` 变量的初始化移动到 `Start()` 函数中，使用 `numBoxes` 来满足数组大小。在 Unity Inspector 面板中，您会看到一个名为 "Num Boxes" 的字段，而不是 `numBoxes`。Unity 会自动将变量名更改为更易于人类阅读的形式，但它是同一个变量。

![](img/c2d973d966e3bd0374c67db0671bafd0_321_0.png)

在编辑器中，我们可以选择需要的任意数量的箱子，而无需更改任何代码。游戏设计师喜欢这种东西。一旦运行游戏，`boxes` 数组就会被初始化。要查看数组中包含的内容，可以在 Inspector 面板中展开 `boxes` 变量，得到如下结果：

![](img/c2d973d966e3bd0374c67db0671bafd0_321_1.png)

我们得到了一个充满大量“无”的数组，当然。不过，它是正确数量的“无”。既然我们还没有向 GameObject 数组中放入任何东西，也不应该感到惊讶。到目前为止，一切都按计划进行。在编写代码时进行测试很重要。对于我们编写的几乎每条语句，都应该确认它是否按我们预期的方式工作。接下来，我们应该在这个数组的每个部分中放入一个新的立方体原始体。

### 6.5.1.1 从 0 开始

第零个。一些较旧的编程语言从 1 开始。这是从 1957 年创建的 FORTRAN 继承下来的。一些较旧的编程语言模仿这种行为。例如，Lua 是一种更现代的编程语言，从 1 开始。C# 不像这些旧语言。这里我们从 0 开始，然后计数到 1；我们不从 1 开始。因此，一个包含 10 个项目的数组编号为 0 到 9。

现在我们有一个空数组，并且知道里面需要多少个东西。这非常适合使用 for 循环。C# 中的编号可能看起来有点奇怪，但编程编号的一部分是 0 通常是计数时的第一个数字。

我们习惯于从 1 开始计数，但在许多编程范式中，计数从第一个数字 0 开始。你可以考虑一下，0 在你开始计数之前就已经存在了。因此，`boxes` 数组中的第一个项目是第 0 个或“第零个”项目，而不是第一个。在处理数组时，要注意使用方括号。

```
SomeBoxes = new GameObject[numBoxes];
for (int i = 0; i < numBoxes; i++)
{
}
```

在初始化 `boxes` 数组后，我们应该立即编写 for 循环。然后我们将创建一个新的箱子游戏对象并将其分配给 boxes。

```
SomeBoxes = new GameObject[numBoxes];
for (int i = 0; i < numBoxes; i++)
{
    GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
    SomeBoxes[i] = box;
}
```

注意 `boxes` 使用的表示法。`SomeBoxes[i]` 表示我们正在分配刚刚创建的箱子的数组槽位。当 `i = 0` 时，我们将箱子放入 `SomeBoxes[0]`；当 `i = 1` 时，我们将箱子分配给 `SomeBoxes[1]`，以此类推。

数组中的项目通过在方括号中使用 int 值来访问。为了检查我们是否做得正确，让我们运行代码并检查数组是否像我们要求的那样填满了一堆立方体原始体。因此，如果你想获取第四个立方体的一些信息，应该使用 `SomeBoxes[3]`；同样，第 0 个（读作“zeroth”）项目很容易让人忘记我们正在引用的数组索引。





![](img/c2d973d966e3bd0374c67db0671bafd0_323_0.png)

目前为止，这看起来很有希望。我们创建了一个名为 boxes、包含 10 个元素的数组。然后我们编写了一个 for 循环，在每次迭代时创建一个方块，并将该方块添加到 boxes 数组中带编号的槽位中。这运行良好。数组非常适合用于遍历。

我们需要将变量类型与数组内部的类型匹配。因为数组 boxes[] 中填充的是 GameObject 类型，所以我们需要在 in 关键字左侧使用 GameObject。关键字右侧是我们要遍历的数组。

我们访问的是整个数组，而不是其中的单个元素，因此不需要使用类似 foreach(GameObject g in boxes[0]) 的东西，因为那会推断 boxes 索引 0 处有一个供我们遍历的数组。虽然嵌套数组是可能的，但这不是我们在这里的目标。

使用 foreach 遍历数组无法像 for 循环那样提供计数器的优势，因此我们需要提前设置一个计数器，就像使用 while 循环或经过大幅重组的 for 循环一样。

让我们检查编辑器中的 Console 面板，确保这能正常工作。循环看起来正在按预期重复。在 Update() 函数开始时，int i 被设置为 0；然后在 foreach 循环迭代期间，它将值每次加 1，直到 boxes 中的每个项目都被遍历完毕。

![](img/c2d973d966e3bd0374c67db0671bafd0_323_1.png)

在 foreach() 循环语句中通过将向量的 x 乘以 i * 1.0f 来让 i 派上用场，以便将每个立方体移动到不同的 x 位置。请注意，将任何数字乘以 1 都不太有趣，但这只是演示的一部分。再次，通过运行游戏并在编辑器中检查，确保每个立方体都被放置在不同的 x 位置。

```
int i = 0;
foreach (GameObject go in SomeBoxes)
{
    go.transform.position = new Vector3(i * 1.0f, 0, 0);
    i++;
    Debug.Log("Box: " + i);
}
```

目前为止，一切应该都运行良好。你可以通过更改 i 所乘以的值来更改偏移量。或者，更好的做是，我们应该创建一个公共变量来乘以 i 变量。

```
public float Spacing;
```

如果你在类作用域中创建一个新的公共 float spacing，你可以在 foreach 循环中使用它。

```
go.transform.position = new Vector3(i * Spacing, 0, 0);
```

通过在此处添加此内容，你现在可以编辑 spacing 并实时观察立方体分开。这开始变得更有趣了！接下来让我们玩点数学，或者更具体地说，Mathf。

### 6.5.1.2 Mathf

Mathf 类中充满了许多常用的数学辅助函数。Mathf 包含许多函数，例如用于求绝对值的 abs，以及用于正弦和余弦的 Sin 和 Cos。首先，我们将创建一个名为 wave 的 float，并将其赋值为 Mathf.Sin(i)；当我们将 wave 放入 Vector3 的 y 位置时，这将产生一个正弦波。

![](img/c2d973d966e3bd0374c67db0671bafd0_324_0.png)

为了使其动画化，我们可以使用 Time 类中的另一个有用技巧。让我们花点时间感谢所有懂得如何实现我们在此处使用的数学函数的忙碌程序员。这些函数不仅仅是了解像 Sin 这样简单概念背后的数学。还投入了大量优化来使函数正常工作。这种优化仅来自多年的计算机科学经验以及大量的知识和实践。这些东西背后的机制远远超出了本书的范围，因此我们将通过使用 Mathf 来利用他们的知识。

```
int i = 0;
foreach (GameObject go in SomeBoxes)
{
    float wave = Mathf.Sin(Time.fixedTime + i);
    go.transform.position = new Vector3(i * Spacing, wave, 0);
    i++;
}
```

### 6.5.1.3 Time

Time.fixedTime 是一个在游戏开始时开始运行的时钟。它所做的就是不断计数。使用 Debug.Log(Time.fixedTime); 打印出来查看它在做什么，你将只看到一个计秒的计时器。秒数对所有立方体都相同，但通过在每个立方体的 wave 版本中添加 int i，每个立方体的 wave 值都会不同。

我们本可以有一个值为 1.0 的公共 double，并用一个小值（例如 0.01）来递增它。这将产生与 Time.fixedTime 类似的效果。这里的区别在于 fixedTime 与计算机时钟绑定。任何减速或帧率问题都会导致你的 Sin 函数也随之减速。

你应该得到一排缓慢起伏的立方体。这也是一些基本数学原理在行动中的一个相当酷的例子。我们可以继续使用这种扩展 foreach 语句的方法，为数组中的每个立方体添加越来越多的行为，但这只能让我们走这么远。

一旦我们希望每个立方体都有自己控制自身的独立逻辑集，就该开始创建一个新类了。有了新类，重要的是我们能够与它正常通信。最终，这些其他立方体将变成攻击玩家的僵尸，所以我们走在正确的道路上。

## 6.5.2 使用 AddComponent() 进行实例化

项目中包含一个名为 Monster 的脚本，它使用 GameObject 类中找到的 AddComponent() 函数添加到数组中。GameObject 是一个编写用于处理 Unity 3D 在场景中管理角色、物品和环境的所有内容的类。如果你离开这个舒适的游戏开发工具，转而进行其他应用程序开发，你很可能需要使用不同的函数来执行类似的任务。

当你在游戏编辑器中选中一个 GameObject 时，你可以在 Inspector 面板底部附近找到添加组件的选项。我们使用此方法将 ArraysRevised 脚本添加到了我们的第一个立方体上。这应该让你想到，你也可以通过代码添加组件。查看 GameObject，你可以找到带有几个不同选项的 AddComponent() 函数。

```
MonsterBoxes = new GameObject[numBoxes];
for (int i = 0; i < numBoxes; i++)
{
    GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
    box.AddComponent(typeof(Monster));
    MonsterBoxes[i] = box;
}
```

你可以使用 box.AddComponent(typeof(Monster)); 来告诉方块添加同名脚本。如果没有 Monster 脚本，你会得到一个错误，但 Visual Studio 可以通过生成一个类来修复这个问题。

![](img/c2d973d966e3bd0374c67db0671bafd0_326_0.png)

生成类后，添加 using UnityEngine 和 : MonoBehaviour；将 internal 改为 public，你就将泛型类转换为了可在场景中使用的 Unity 3D 组件。

```csharp
using UnityEngine;
public class Monster : MonoBehaviour
{
}
```

为了证明脚本行为正确，在 Monster.cs 文件的 Start() 函数中添加一个打印函数。

```csharp
void Start()
{
    Debug.Log("Im Alive!");
}
```

当游戏开始时，ArraysRevisited.cs 将创建许多附加到每个立方体上的 Monster.cs 的新实例。当脚本被实例化时，ArraysRevisited 执行 Start() 函数。Console 应该反映出在 Monster 脚本被实例化时调用了 Start() 函数。

![](img/c2d973d966e3bd0374c67db0671bafd0_327_0.png)

这减少了单个脚本需要完成的工作量。每个对象应该管理自己的移动。为此，每个对象都需要自己的脚本。在 Monster.cs 文件中，我们需要复制在 ArraysRevisited.cs 文件中创建的一些变量。

```
public int ID;
public float Spacing = 1.1f;
```

请记住，我们需要将这些设为 public，否则另一个脚本无法找到它们。MonoDevelop 已经知道这些变量。

创建方块后，我们需要将“Monster”类添加到其中。但这只是让我们的脚本运行起来所需任务的一半。我们向 Monster.cs 添加了 ID 和 spacing 值，但尚未初始化它们。我们需要获取到刚刚添加到方块对象上的组件的连接。为此，我们需要使用 GetComponent()，但这不止这么简单。

## 6.5.3 Unity 3D 对象的类型转换

GetComponent() 返回一个组件类型，但它不知道我们要查找的特定类型。我们使用一些类型转换来将一种类型转换为另一种类型。还记得之前，我们可以通过类型转换将 int 转换为 float 1.0f。

在对象或引用类型之间进行类型转换时，事情变得棘手。组件是 Unity 3D 能达到的最通用的类型。但是，当我们获取该组件时，我们想要的是 Monster 类型。因此，我们需要说：“我希望将方块中的这个组件作为 Monster 类型。”为此，C# 有 as 关键字用于一些基本的类型转换。

```
MonsterBoxes = new GameObject[numBoxes];
for (int i = 0; i < numBoxes; i++)
{
    GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
    box.AddComponent(typeof(Monster));
    Monster m = box.GetComponent(typeof(Monster)) as Monster;
    MonsterBoxes[i] = box;
}
```




添加组件后，我们需要访问它。因此，我们创建一个名为 m 的 Monster 变量。然后我们使用 GetComponent() 函数获取一种 Monster 类型，并在请求后添加 as Monster 来请求将其作为 Monster 类型获取。

此类是必要的，因为 GetComponent() 不一定知道它正在获取什么；除了它是某种组件类型之外，你必须告诉它正在获取什么。Monster 和 typeof Monster 出现在不同的位置。这是单词 "Monster" 与名为 Monster 的实际类对象之间的区别。在 as 关键字之后使用的是对象，因为我们指的是类型，而不是它的名称。这可能有点令人困惑，但 GetComponent() 期望的参数是类型，而不是对象。

![](img/c2d973d966e3bd0374c67db0671bafd0_328_0.png)

当你输入 m. 时，Visual Studio 中会弹出一个对话框。这是一个方便的助手，显示对象中的所有成员。这也显示你可能已添加到类中的任何公共变量。现在我们已连接到附加到方框上的 Monster 脚本，可以设置几个参数。

```
Monster m = box.GetComponent(typeof(Monster)) as Monster;
m.ID = i;
```

我们使用点表示法来访问 m 中找到的 Monster 类的成员。因此，m.ID 是 i，随着每个新方框的创建而递增。然后间距将在 Example.cs 文件中设置。

```
// Update is called once per frame
void Update () {
    float wave = Mathf.Sin (Time.fixedTime + ID);
    transform.position = new Vector3(ID * spacing, wave, 0.0f);
}
```

向 Monster.cs 文件中的 Update() 添加一行非常相似的代码，然后从 ArraysRevisited.cs 文件中的 Update() 中删除它。间距仅在创建对象时设置一次，你无法通过在 ArraysRevisited.cs 文件中滑动来更新它。但是，每个对象都在独立运行，执行自己的脚本。

使用 GetComponent() 有几种不同的方法，但我们将在第 6.14 节中查看这些方法，届时需要进行更多类型转换。并非所有转换操作都以相同方式工作。我们还将更改其他一些做法，使移动行为更加有趣，但在达到那一步之前，我们需要学习一些更多技巧。

或者，我们可以使用以下表示法同时分配和获取 `Monster` m 变量：

```
Monster m = box.AddComponent(typeof(Monster)) as Monster;
```

这会自动将 m 分配给方框组件。组件分配和变量分配节省了一步。

## 6.5.4 我们学到了什么

这是一个相当沉重的章节。新数组类型用于存储一堆游戏对象，但也可以轻松用于存储一堆数字或任何其他东西。我们学习了 foreach 循环，它对于处理数组很有用。

在本章中，我们还使用了一些数学知识，并在 Time 类中找到了一个很好的计时器函数。之后，我们弄明白了如何通过代码附加脚本组件，然后我们能够通过 `GetComponent()` 和类型转换来访问该组件，以确保它不仅仅是一个通用组件。

我们仍然需要研究几种不同的数据类型。既然我们正在处理如此多的类型，我们还将学习更多关于类型转换的内容。

## 6.6 枚举

从 Chapter6 Unity 项目的 Enum_Scene 开始，并在同名对象上打开 Enum 脚本。我们有两个类，一个是 Example.cs，一个是 Monster.cs，Example.cs 正在创建和分配对象，实际上是在生成一个 Monster。我们可以将我们编写的旧版 Example.cs 转换为 Player.cs，这样总共会有三个对象。

```
public class Player : MonoBehaviour
{
    public float Speed = 1;

    // Update is called once per frame
    void Update()
    {
        gameObject.transform.position += Movement(Speed);
    }

    Vector3 Movement(float dist)
    {
        Vector3 vec = Vector3.zero;
        if (Input.GetKey(KeyCode.A))
        {
            vec.x -= dist;
        }
        if (Input.GetKey(KeyCode.D))
        {
            vec.x += dist;
        }
        if (Input.GetKey(KeyCode.W))
        {
            vec.z += dist;
        }
        if (Input.GetKey(KeyCode.S))
        {
            vec.z -= dist;
        }
        return vec;
    }
}
```

因此，这是我本章使用的 Player.cs；我们将使用它在场景中移动小方框。我们假装这个方框是一个看起来很酷的怪物猎人，手持剑、霰弹枪或双管霰弹枪。

我们可能想将 Example.cs 重命名为类似 MonsterSpawner.cs 或 MonsterGenerator.cs 的名称，但我将此留给你。只需记住重命名类声明以匹配文件名。这将生成怪物来追逐玩家。然后，附加到 MonsterSpawner 创建的每个对象上的 Monster.cs 将寻找玩家并追逐他。至少这是计划。

注意：使用原始形状进行游戏原型设计是游戏开发的常规部分。这与所谓的“程序员艺术”有些相关。代码更改通常意味着美术更改。在保持美术和代码同步的同时构建游戏是困难的。代码中的简单更改通常意味着几天的美术更改。通常，不向艺术家提出任何请求来原型设计游戏更容易。大多数时候，程序员自己甚至不知道该向艺术家提出什么要求。

### 6.6.1 使用枚举

关键字 "enum" 是 enumeration 的缩写。程序员可能会说，枚举是一组命名常量的列表。其含义可能显得晦涩。翻译过来，枚举是你挑选的一组单词列表。为了让我们的 Monster 具有一组更好的行为函数，我们将创建一个名为 MonsterState 的新枚举类型。

我们已经与 PrimitiveType 枚举进行过交互。

```csharp
namespace UnityEngine
{
    ...
    public enum PrimitiveType
    {
        Sphere = 0,
        ...
        Capsule = 1,
        ...
        Cylinder = 2,
        ...
        Cube = 3,
        ...
        Plane = 4,
        ...
        Quad = 5
    }
}
```

枚举用人类可读的值替换模糊的值。从技术上讲，你不需要使用枚举来比较值以控制逻辑语句。

```
enum YesOrNo
{
    yes,
    no
};
YesOrNo yesOrNoEnum;
```

具有两个值的枚举不一定比 `bool yesNoBool` 更清晰，因为两者只有两个值。在实践中，你会看到类似这样的内容：

```
if (yesOrNoEnum == YesOrNo.yes)
{
    Debug.Log("yes");
}
```

```
bool yesOrNoBool = true;
if (yesOrNoBool == true)
{
    Debug.Log("yes");
}
```

如果你看到 `if(primitiveInt == 0){Debug.Log("Sphere");}`，你可以用类似的方式仅使用整数值来做出反应，但你必须记住每个值应该代表什么。如果你认为 `primitiveInt == 2` 可能是 Capsule，这最终容易出错。

```
int primitiveInt = 0;
/* 0 = Sphere, *
 * 1 = Capsule, *
 * 2 = Cylinder, *
 * 3 = Cube, *
 * 4 = Plane, *
 * 5 = Quad */
```

```
if (primitiveInt == 0)
{
    Debug.Log("Sphere");
}
```

相反，具有数百个值的枚举也不一定比更可用的东西（例如作为名称的字符串）更清晰。尽管我们已经看到枚举可以存储许多不同的名称。例如，InputType 枚举为键盘上的每个键以及鼠标、触控板和控制器的每个输入都有不同的枚举值。

遍历长长的定义对象列表是为了用比简单数字索引更有用的东西来命名每种可能性。重要的是要记住，枚举不需要遵循任何模式。由你决定如何组织以保持枚举的有序。

在 Enums 类的顶部有一个 public PrimitiveType MyPrimitiveType；

```
public PrimitiveType MyPrimitiveType;
/* Right Click on PrimitiveType to go to the *
 * definition and see what the enum looks like. */
```

在编辑器中，你将看到不同 PrimitiveTypes 的新弹出窗口可用。在 Start() 函数中，我们使用 GameObject 中的 CreatePrimitive 成员函数来创建所选类型的新对象。




![](img/c2d973d966e3bd0374c67db0671bafd0_332_0.png)

我们可以通过创建自己的枚举来进一步深入了解枚举的工作方式。新枚举是一种新的数据类型。新数据类型很容易创建，尤其是枚举。

```csharp
public enum MyColors
{
    red,
    blue,
    green
};
```

在此示例中，我们使用 public 关键字后跟 enum 来告诉编译器我们正在创建一个可以供其他类访问的新枚举。在声明后跟一个名称。在此示例中，MyColors 是我们新枚举的名称。在枚举名称之后，我们需要启动一个新的代码块，其中包含任意数量的用逗号分隔的单词。只需不要在列表中的最后一个单词后添加逗号。

```csharp
/* also valid
* public enum MyColors {red, blue, green }; */
public enum MyColors MyColor;
```

需要澄清的是，声明枚举不需要在每个单词之间换行。空白字符对枚举（或实际上任何变量）的声明没有影响。创建新数据类型后，我们需要创建一个使用该数据类型的变量。

在枚举声明之后跟一个名为 MyColor 的 public MyColors。在编辑器中，我们将能够从我们添加到枚举 MyColors 的新单词列表中选择想要的枚举。

![](img/c2d973d966e3bd0374c67db0671bafd0_332_1.png)

要使用枚举，我们可以使用几种不同的方法。我们可能已经熟悉的系统是使用一堆不同的 if 语句。

```csharp
gameObject = GameObject.CreatePrimitive(MyPrimitiveType);
MeshRenderer meshRenderer = gameObject.GetComponent(typeof(MeshRenderer)) as MeshRenderer;
Material material = meshRenderer.material;
if (MyColor == MyColors.red)
{
    material.color = Color.red;
}
if (MyColor == MyColors.blue)
{
    material.color = Color.blue;
}
if (MyColor == MyColors.green)
{
    material.color = Color.green;
}
```

这种设置很笨拙；创建对象后，我们检查 MyColor 设置为哪个单词。将其与 MyColors 的选项进行比较，并在匹配时采取行动。一个稍微更清晰的解决方案是使用 `switch()` 语句。

顺便说一句，如果你查看场景且只看到一个黑色球体，可能需要添加一个方向光。没有任何灯光时，场景中的每个对象都会显得昏暗，因为没有光来照亮它们。你可以通过选择 GameObject → 创建其他 → 方向光 来添加一个灯光。这将放置一个灯光，照亮场景中的任何对象。

## 6.6.2 结合所学知识

我们一直使用 PrimitiveType.Cube 来生成示例怪物。我们也可以轻松地将其更改为球体或 PrimitiveType 枚举中的任何其他内容。如我们所见，PrimitiveType 有一些反映我们可以选择的 Primitive 类型的单词。同样，我们将为怪物创建一个状态列表供其选择。

```csharp
public enum MonsterStates
{
    standing,
    wandering,
    chasing,
    attacking
}

public MonsterStates MonsterState;
```

枚举在类作用域可见性级别声明。MonsterState 现在是另一种新数据类型。设置枚举名称时，制定一个易于记住的约定非常重要。

如果将枚举 MonsterState 和 mState 都设为 public，你将能够使用 Unity  Inspector 面板中的菜单来选择状态。你应该考虑使用枚举来设置各种事物，例如武器拾取类型或选择陷阱类型。

![](img/c2d973d966e3bd0374c67db0671bafd0_334_0.png)

然后，就像定义任何其他变量一样，我们声明变量类型并为类型命名。这是通过行 `MonsterState mState;` 完成的，它为我们提供了可在 Monster 类其余部分中使用的 mState。mState 是一种类型为 MonsterState 的变量。在某些情况下，我们可能需要忽略编辑器中设置的内容。要在代码中而不是弹出窗口中设置枚举，我们可以使用以下代码。要使用 mState，我们需要在 Monster.cs 启动时对其进行设置。

```csharp
void Start()
{
    Debug.Log("I'm Alive!");
    mState = MonsterStates.standing;
}
```

mState 被设置为 MonsterStates.standing；这使我们能够在 Update() 函数中使用 mState 来确定应采取什么操作。与之前一样，我们可以使用一系列 if 语句来选择可采取的操作。例如，我们可以执行以下代码：

```csharp
if (MonsterState == MonsterStates.standing)
{
    Debug.Log("Standing monster is standing...");
}
if (MonsterState == MonsterStates.wandering)
{
    Debug.Log("Wandering monster is wandering...");
}
if (MonsterState == MonsterStates.chasing)
{
    Debug.Log("Chasing monster is chasing...");
}
if (MonsterState == MonsterStates.attacking)
{
    Debug.Log("Attacking monster is attacking...");
}
```

这完全可行，但相当混乱。如果向 MonsterState 添加更多枚举，我们将需要更多 if 语句。然而，处理枚举有一种更简单的方法，所以是时候学习一项新技巧了。

## 6.6.3 我们所学的内容

到目前为止，枚举已被用来创建选项列表。通常，枚举仅限于单个选项，但情况并不总是如此。枚举支持多个选项，这一点在本节中已有讨论。

使用枚举意味着根据选择采取行动。枚举实际上基于数字。你可以将枚举强制转换为 int 并获得可用值。这样做时，枚举中的第一个名称是 0，之后的任何内容都是基于其在枚举列表中的位置递增的值。因此，根据以下代码，记录的值是 3，因为第一个状态是 0，第四个状态是 3。

```csharp
int number = (int)MonsterState;
Debug.Log(number);
```

操作枚举还有其他方法，但为了了解这种方法的工作原理和原因，我们在深入之前需要先介绍一些其他主题。

## 6.7 Switch

要跟随学习，请打开 Switch_Scene 并从挂载到 switch 游戏对象上的 Switch 脚本开始。当我们一次面对多个条件时，switch 语句常常会派上用场。例如，我们可能会遇到一种情况，即面对一长串 if-else 语句。

```csharp
public int intValue;
void IfElseLadder()
{
    if (intValue == 0)
    {
        Debug.Log("int is Zero");
    }
    else if (intValue == 1)
    {
        Debug.Log("int is One");
    }
    else if (intValue == 2)
    {
        Debug.Log("int is Two");
    }
    else if (intValue == 3)
    {
        Debug.Log("int is Three");
    }
    else if (intValue == 4)
    {
        Debug.Log("int is Four");
    }
    else
    {
        Debug.Log("int is greater than 4 or less than 0");
    }
}
```

这段代码应该有点别扭。事实上，有一种叫做 switch 语句的系统，旨在缓解这长串 if-else 语句的别扭之处。switch 以关键字 switch 开头，后跟一个参数 ( )，该参数控制由一对花括号 { } 封装的代码块。

```csharp
void SwitchStructure()
{
    switch (someVariable)
    {

    }
}
```

switch 语句的内容使用关键字 case。每个 case 都由与 switch 参数中的参数匹配的预期选项来满足。

## 6.7.1 基本示例

switch 语句可以与参数中的任意数量的类型一起使用。我们刚才看到的笨拙的 if-else 阶梯可以被一个更简单的 switch() 语句所取代。

```csharp
void SwitchStatement()
{
    switch (intValue)
    {
        case 0:
            Debug.Log("int is Zero");
            break;
        case 1:
            Debug.Log("int is One");
            break;
        case 2:
            Debug.Log("int is Two");
            break;
        case 3:
            Debug.Log("int is Three");
            break;
        case 4:
            Debug.Log("int is Four");
            break;
        default:
            Debug.Log("int is greater than 4 or less than 0");
            break;
    }
}
```

这是一个带有 case 的基本 switch。case 后跟 1 或 2 个以冒号结尾的内容。在另一个 case 之前，有一些语句，最后一条语句是 break;，它结束 case：第一个 case 1; 被执行是因为 i == 1; 或者更直白地说，i 是 1，满足执行 case 后面代码的条件。语句后面的 break; 会让计算机跳出 switch 语句，并停止在 switch 语句内部的任何进一步执行。





```
switch (intValue)
{
    case 0: Debug.Log("int is Zero"); break;
    case 1: Debug.Log("int is One"); break;
}
```

当你处理简短的 case 语句时，有时去掉多余的空白并使用更紧凑的写法会更容易。每个 case 都称为一个标签；我们可以在 switch 语句之外使用标签，但关于这一点我们将在第 6.7.5 节中了解更多。

switch 语句是管理一组不同情况的更好方式。初次看到 switch 语句时，可能会有点困惑。这里涉及一些新内容。switch 的一般情况基本上是接收一个变量，几乎可以是任何 POD（Plain Old Data）类型。然后代码会选择要开始的 case 语句。主要条件是所有 case 必须使用 switch() 参数中使用的类型。例如，如果 switch 语句看到一个 enum 参数，你不能使用将 enum 与 int 比较的 case。

switch 的优势在查看此处编写的代码块时可能不明显。switch 有用的重要原因是速度。要逐个检查许多不同的 if 语句，需要计算每个参数的内容。

拥有十几个“if”语句意味着每个都需要被测试，即使语句的内容将被跳过。使用 switch 时，语句在评估 case 内容之前只需要一次测试。

switch 语句可以使用几种不同的数据类型，具体来说是整型。整型，即可以转换为整数的数据，包括布尔值（bools）、字符（chars）、字符串（strings）和枚举（enums）。在一个简单的布尔示例中，我们可以使用以下内容：

```
bool someBool = true;
switch (someBool)
{
    case true: Debug.Log("true"); break;
    case false: Debug.Log("false"); break;
}
```

在使用整数时，int i = 1; switch(i) { } 用于选择要使用的 case。使用整数允许在 switch 语句中拥有一长串 case。

使用 switch 语句时，如果参数与 case 匹配，则代码会执行直到 break; 跳出 switch。每次出现关键字 case 都称为一个 case 标签。case 是通过使用关键字后跟我们要在 switch 中使用的变量中查找的值来构建的。在声明 case 标签后，可以添加任意数量的语句。case 语句后冒号之后的代码会被评估，直到 break; 语句停止 switch。break 语句必须在添加另一个 case 标签之前出现。

## 6.7.2 默认情况

如果有一个 case 未包含在 switch 语句中怎么办？为整数覆盖每个 case 会很困难。你需要为每个数字编写一个 case。这时 default: case 就派上用场了。在处理任何 switch 语句时，当出现未处理的 case 时，可以添加一个 default 条件。

```
int i = 3;
switch (i)
{
    case 0:
        Debug.Log("i is Zero");
        break;
    case 1:
        Debug.Log("i is One");
        break;
    case 2:
        Debug.Log("i is Two");
        break;
    default:
        Debug.Log("Every other number");
        break;
}
```

添加 default 后，任何未处理的条件都可以被处理。如果没有添加 default，则任何未处理的 case 都将被忽略，switch 将跳过任何 case 中的代码。default case 是使用 switch 语句时的一个可选条件。

```
public enum Cases
{
    First,
    Second,
    Third,
    Fourth,
    Fifth,
    Sixth,
    Seventh
}
```

```
public Cases MyCase;
```

当然，switch 语句与 enum 一起使用时似乎最得心应手。enum 本身外观的一个略有不同的变体是，我们需要使用点运算符将传入的值与枚举值之一进行比较。

![](img/c2d973d966e3bd0374c67db0671bafd0_339_0.png)

这里我们有一个精心排列的 case 数组，每个 case 都按 Cases 的枚举值顺序排列。编写所有 case 可能会感到乏味，因此 Visual Studio 为你提供了一些快捷方式。在 switch 语句中突出显示 MyCase，然后单击左侧边距中等待的灯泡。从此处，你可以选择仅添加缺失的 case、一个 default case 或两者都添加。

```
switch (MyCase)
{
    case Cases.First:
        break;
    case Cases.Second:
        break;
    case Cases.Third:
        break;
    case Cases.Fourth:
        break;
    case Cases.Fifth:
        break;
    case Cases.Sixth:
        break;
    case Cases.Seventh:
        break;
    default:
        break;
}
```

从弹出窗口中选择“Add both”选项，以自动用枚举的所有可能 case 标签填充 switch case case。从此处，只需填充每个 case 中发生的情况即可。在 Unity 3D 编辑器内，当 C# 类分配给 GameObject 时，它在 Inspector 面板中提供一个有用的展开。

![](img/c2d973d966e3bd0374c67db0671bafd0_340_0.png)

这方便地让我们有机会选择一个枚举，并观看 Debug.Log() 将不同的字符串发送到 Console 面板。重要的是，你要注意 switch 语句参数中使用的是什么变量。人们常错误地在参数中使用类型来调用 switch(Cases)。这当然不能按预期工作。这里我们得到以下错误：
"Assets/SwitchStatements.cs(21,25): error CS0119: Expression denotes a 'type' where a 'variable,' 'value' or 'method group' was expected"

每个 case 语句必须在下一个 case 出现之前有一个 break; 语句。在 case 和 break 之间可以有任意数量的语句，但必须在末尾 break。这可以防止每个 case 流入另一个。如果你忘记在第一个 case 语句后添加 break，那么你会得到以下警告：
Assets/SwitchStatements.cs(21,17): error CS0163: Control cannot fall through from one case label to another

很容易忘记添加这些 break，但至少我们会被告知缺少一个。然而，我们被引导到 switch 语句的开头。由你来确保每个 case 的末尾都有一个 break 语句。在 default case 之后也需要它。

通常，default 标签是一系列 case 标签末尾的最后一个 case。然而，这不是一个要求。你可以在 switch 语句中的任何位置编写 default 标签。风格指南通常要求你将 default 放在 switch 的最末尾。不这样做可能会招来同行程序员的一些严厉言辞，或者如果他或她发现一个位置不当的 default 标签。

作为一种便利，C# 可以将每个 case 解码为字符串。这可能看起来是一个显而易见的功能，但这是尚未出现在 C++ 等更成熟语言中的东西。

```
case Cases.First:
    Debug.Log(MyCase);
    break;
```

上面的 case 将简单地在 Console 窗口中打印以下内容：

![](img/c2d973d966e3bd0374c67db0671bafd0_340_1.png)

## 6.7.3 关于 case 的更多内容

switch 语句是一种常见的组合。每个标签都很清晰，switch 的参数也相当清晰。我们知道预期是什么，并且很明显每个 case 需要针对什么条件来编写。

```
enum MoreCases
{
    FirstCase,
    SecondCase,
    ThirdCase
}
```

上面的 enum 可能有些牵强，但我们知道如果在 switch 中使用这个 case，需要多少个标签。很明显，我们的第一个 case 标签应该是 case cases.firstCase: 这样的形式，并且我们应该按顺序填写其余的 case 语句。switch 语句仅限于几种特定的数据类型。

```
float f = 2.0f;
switch (f)
{
    case f < 1.0f:
        Debug.Log("less than 1");
        break;
}
```

上面的代码看起来可能有效，但我们会得到以下错误：

> Assets/Test.cs(15,1): error CS0151: A switch expression of type "float" cannot be converted to an integral type, bool, char, string, enum or nullable type

switch 只允许使用 "integral, bool, char, string, enum, or nullable" 类型的数据。我们尚未介绍其中一些不同的数据类型，但至少我们知道什么是数据类型。我们确实知道可以使用 ints 和 enums。在大多数情况下，这应该足够了。当基于单个参数需要且只需要发生一件事时，应该使用 switch 语句。

```
int a = 0;
int b = 1;
switch (a)
{
    case 0:
        switch (b)
        {
            case 1:
                Debug.Log("might be more confusing...");
                break;
        }
        break;
}
```





在另一个switch语句的某个case中嵌套switch语句并不常见。并没有什么真正阻止你这样做，但最好还是寻找更优雅的解决方案。

```
int c = 0;
switch (c)
{
    case 0:
        ZerothFunction();
        break;
    case 1:
        FirstFunction();
        break;
}
```

每个case可以简单地调用一个更复杂的函数。

```
void FirstFunction()
{
    Debug.Log("First Case");
}

void ZerothFunction()
{
    Debug.Log("Zeroth Case");
}
```

在每个case中使用函数是保持代码整洁的简单方法，不过不一定总能清楚发生了什么。阅读代码的任何人都将被迫在switch和不同的函数之间来回跳转。不过，这也意味着你可能能够在switch语句中的每个函数内创建更多的switch case。

```
int a = 0;
switch (a)
{
    case 0:
        a = 1;
        FirstFunction(a);
        break;
    case 1:
        SecondFunction();
        break;
}
```

一旦进入某个case，switch()语句就结束了。switch语句中的参数在进入case后不再被求值。这也意味着参数可以在用于case之前被操纵。

![](img/c2d973d966e3bd0374c67db0671bafd0_343_0.png)

当我们进入case 0:时，我们将进入case的值设置为1。这意味着在该更改后传入函数的数据将为a获得一个新值。

```
void FirstFunction(int i)
{
    switch (i)
    {
    case 0:
        Debug.Log("I won't get called.");
        break;
    case 1:
        Debug.Log("incoming case is 1");
        break;
    }
}
```

因为a = 1出现在进入case之后，并且后面跟着break;，所以case 1:不会被触发，我们也不会跳到第二个case。逻辑可能看起来有些模糊，但我们真的需要理解这里发生了什么。

在switch语句内部，一旦我们到达了标签，switch就无法改变我们的目标。到达标签后，我们可以更改带我们到达那里的数据。一旦到达case末尾的break;，我们就离开switch并移动到switch语句代码块之后的任何语句。

```
switch (a)
{
case 0:
    FirstFunction(a);
    continue;
}
```

> 没有可以break或continue的封闭循环

switch不是循环，所以我们不能使用continue;回到switch的开头；实际上，这只是一个错误，告诉你没有可继续的循环。switch语句不打算被循环；有些系统允许这样做，但总的来说，这类语句是单向逻辑控制。switch只能使用单个参数。

像switch (a, b)这样的东西可能有意义，但事实并非如此。保持简单不仅是你的目标，你还受到允许内容的限制。在某些情况下，语言可以强制简单。在实践中，最好尽可能保持简单，哪怕只是为了让其他人理解你的工作。

### 6.7.4 贯穿（Fall Through）

使用break;语句会跳出switch。因此，类似下面的内容将在条件之后执行其中一个语句并跳出switch。

```
switch(condition)
{
    case firstCondition:
    //Do things
    break;
    case secondCondition:
    //Do something else
    break;
}
```

如果需要，一个case可以留空，并且不包含break;，那么case中的任何内容都会"贯穿"到下一个case，直到执行代码并找到break;语句。

```
switch(condition)
{
    case firstCondition:
    case secondCondition:
    //Do something else
    break;
}
```

在上面的示例中，如果我们到达case first condition:，我们将简单地找到之后的下一个case并运行那里的代码，直到遇到下一个break;语句。在实践中很少这样使用，因为包含的条件表现相同；在这里，第一个和第二个条件做的是同一件事。但是，如果我们需要做类似下面的事情，事情就会变得有点尴尬：

```
switch(condition)
{
    case firstCondition:
    case secondCondition:
    //Do something else
    break;
    case thirdCondition:
    case fourthCondition:
    case fifthCondition:
    //Do another thing
    break;
}
```

这里基于五个不同的条件有两种不同的行为。前两个和接下来的三个case可能导致两种不同的行为。虽然你可能不会立即使用这种行为，但如果看到它，了解自己在看什么很重要。这种用法有一些陷阱。

```
switch(condition)
{
    case firstCondition:
        //Do Something
    case secondCondition:
        //Do something else
        break;
    case thirdCondition:
        //Do another thing
        break;
}
```

在上面的示例中，我们的第一个条件在第二个条件之前可能有一些附加代码。这在视觉上可能有意义；转到第一个条件，执行一些指令，贯穿到下一个case，执行更多指令，然后break。但是，这种行为在C#中是不允许的。

为了完成上述描述的内容，我们需要更明确。

### 6.7.5 goto Case

```
Cases someCases = Cases.First;
switch (someCases)
{
    case Cases.First:
        FirstFunction();
        goto case Cases.Second; // Jumps to next case
    case Cases.Second:
        SecondFunction();
        break;
}
```

使用goto关键字允许我们在switch语句的一个case之间跳转。这允许预期的类似贯穿的行为，但也给我们提供了在进入switch语句后转到任何其他case的附加功能。

```
switch (someCases)
{
    case Cases.First:
        FirstFunction();
        goto case Cases.Third;
    case Cases.Second:
        SecondFunction();
        break;
    case Cases.Third:
        ThirdFunction();
        goto case Cases.Second;
}
```

上述语句的实用性值得怀疑。虽然该语句是有效的，但这几乎不是任何程序员想要阅读的东西。不谈坏习惯，如果你在别人的代码中看到这种情况，它很可能是由不熟悉原始case的人作为变通方法编写的。

除了笨拙和奇怪之外，重要的是switch case最终要导向break，否则我们将无限期地被困在switch语句中。调试这种情况很困难，因此最好避免在switch语句中停留超过必要的时间。

在switch语句内部工作时，奇怪和不寻常的代码做法并不常见，因为switch语句的常规用法非常简单。如果你需要做更巧妙的事情，最好是有一个指向带有额外逻辑的函数的switch语句，以处理更具体的条件集。

### 6.7.6 有限状态机（Finite State Machine）

有限状态机是用于控制复杂系统中进程流程的系统。在某种程度上，Unity通过MonoBehaviour中的Start()和Update()方法为我们提供了各种方式来控制对象何时以及如何启动和更新。枚举将帮助跟踪特定的角色更新状态，如"Updating Idle""Updating walk"等。如果你使用过Unity 3D的动画系统，其中很多内容可能听起来很熟悉。

管理状态之间转换的一个简单系统是附加到Switch_Scene中同名对象上的FiniteStateMachine脚本。一个过程的每个步骤，或角色的每种心态，都可以表示为一个进入和退出的"状态"。角色或对象一次只能处于一种状态。这就是有限状态的由来。该机器推断存在某种控制状态转换的机制。

对于我们的圆柱体，有限状态包括等待、更改颜色、选择颜色和颜色已更改。这些在枚举中表示：

```
public enum ChangingStates
{
    Waiting,
    PickingColor,
    ChangingColor,
    ColorChanged
}
public ChangingStates MyState;
```

该变量存储为MyState，它是public的，因此在编辑器的Inspector面板中可见。我们还设置了一些额外变量来存储颜色和时间。

```
private float ColorTime;
private Color MyColor, NextColor;
private Material MyMaterial;
```

```
// Start is called before the first frame update
void Start()
{
    MyMaterial = GetComponent<MeshRenderer>().material;
    ColorTime = Time.time + 1;
}
```

这些在状态更新时设置和使用。要更改颜色，我们通过为要过渡到的颜色选择随机值来设置NextColor。PickColor()函数创建一个新颜色并将值存储在NextColor变量中。





```csharp
private void PickColor()
{
    float r = Random.Range(0f, 1f);
    float b = Random.Range(0f, 1f);
    float g = Random.Range(0f, 1f);
    NextColor = new Color(r, g, b);
    ColorTime = Time.time + 3;
}
```

当状态决定该选取颜色时会调用此方法，随后有限状态机切换到颜色变更状态，在该状态下我们使用 `ChangeColor()` 函数从上一种颜色平滑过渡到下一种颜色：

```csharp
private void ChangeColor()
{
    MyColor = Color.Lerp(MyColor, NextColor, Time.deltaTime);
    MyMaterial.color = MyColor;
}
```

颜色混合完成后，我们会设定一段时间来欣赏所选颜色，处于名为 Waiting 的空闲状态：

```csharp
private void ColorChanged()
{
    ColorTime = Time.time + 1;
}
```

可以在 `Update()` 函数中通过 switch 语句看到状态的更新：

```csharp
switch (MyState)
{
    // Hold onto color here for a second
    // then pick a color
    case WaitingStates.Waiting:
        if(Time.time > ColorTime)
        {
            Debug.Log("Finished Waiting...");
            MyState = ChangingStates.PickingColor;
        }
        break;
    // pick a random color, then go to changing color.
    case ChangingStates.PickingColor:
        PickColor();
        Debug.Log("Color Picked...");
        MyState = ChangingStates.ChangingColor;
        break;
    // allow some time to lerp between colors
    case ChangingStates.ChangingColor:
        ChangeColor();
        if(Time.time > ColorTime)
        {
            Debug.Log("Color Changed...");
            MyState = ChangingStates.ColorChanged;
        }
        break;
    // finish color change
    case ChangingStates.ColorChanged:
        Debug.Log("Finished Color Change...");
        MyState = ChangingStates.Waiting;
        break;
    default:
        break;
}
```

不同的状态 Waiting、PickingColor、ChangingColor 和 ColorChanged 会被依次调用。当 switch 语句进入某个 case 时，设置会被更新，并且 MyState 会被设置为下一个要进入的状态。这种模式适用于许多不同的场景。角色说话、行走、停止和奔跑都可以有类似的有限状态来进入和离开。

这是一种简单的有限状态机形式，并且是线性工作的。一种常见的变体是存储一个“前一”状态。这使得我们在知道离开了什么状态的情况下，能够对即将进入的状态做出反应。例如，角色从受击反应进入空闲状态，意味着我们可以选择不同的动画在两个状态之间进行混合。这是一种简单但强大的设计模式。

### 6.7.7 我们学到了什么

switch 语句功能强大且灵活。通过使用特殊的 case 条件（无论是 fall-through 行为还是 goto case 语句），我们能够在 switch 语句中发现更多实用功能。

仅仅因为我们可以，并不意味着就应该使用 fall-through 或 goto case。通常，这会导致代码令人困惑且难以阅读。离奇且难以理解的 fall-through 或 goto case 应该仅保留给最离奇、最难以理解的条件。为了避免养成不良习惯，最好连 goto case 语句都忘掉比较好。

在发出警告之后，尝试和玩弄代码依然很有趣。使用独特参数查找和解决问题是编程技能的一部分。使用奇怪和外观古怪的结构在很多方面都有帮助。如果我们能理解一段奇怪的代码，我们就能更好地应对更常规的语法。

switch 语句可以与任意数量的不同参数一起使用。字符串、整数和其他类型都可以轻松地在 switch 语句中使用。

```csharp
string s = "Some Condition";
switch (s)
{
    case "Some Condition":
        // Do things
        break;
    case "Other Condition":
        // Do something else
        break;
}
```

## 6.8 结构体

数据结构为信息提供了具体且简洁的组织方式。单独来看，float、int 和 Vector3 很有用。然而，逐个复制和移动每个变量看起来相当糟糕。这种缺乏组织的方式更容易导致错误。

```csharp
float X;
float Y;
float Z;
void SetX(float x)
{
    X = x;
}
void SetY(float y)
{
    Y = y;
}
void SetZ(float z)
{
    Z = z;
}

void SetValues()
{
    SetX(1.0f);
    SetY(1.0f);
    SetZ(1.0f);
}
```

在处理复杂的角色或怪物类型时，数据集合应该被组织在一起。做到这一点的最佳方式是使用 struct（结构体）。Vector3 是三个相似数据类型的基本集合：分别用于 X、Y 和 Z 的 float。这绝不是结构体所能做到的全部。

```csharp
Vector3 Vector;
void SetVector()
{
    Vector = new Vector3(1, 1, 1);
}
```

### 6.8.1 构建结构体

首先从第6章 Unity 项目中的 Structs_Scene 开始。在场景中，打开场景中 Structs 游戏对象上的 Structs 脚本。玩家角色的结构体可能包括位置、生命值、弹药、手持武器、背包中的武器和护甲，以及其他应包含在 player.cs 中而不应排除的相关内容。要构建一个 struct，你使用关键字 struct 后跟一个标识符。这与声明 enum 非常相似。使结构体与众不同的是，我们可以将结构体中的每个变量声明为不同的数据类型。

构建结构体后，要访问结构体的任何公共组件，你使用点表示法。例如，playerDataStruct.HitPoints 允许你访问结构体中存储的 HitPoints 的 int 值。PlayerData 现在包含与玩家相关的重要数值。

```csharp
public struct PlayerDataStruct
{
    public Vector3 Position;
    public int HitPoints;
    public int Ammunition;
    public float RunSpeed;
    public float WalkSpeed;
}
PlayerDataStruct playerDataStruct;
```

当你第一次查看声明和使用结构体时，可能会觉得有一些多余的部分。首先，有一个 public struct PlayerData，然后声明一个名为 playerData 的 PlayerData，并注意标识符与类型之间的大小写差异。PlayerData 第一次出现时，你正在创建一种新的数据类型并编写它的描述。

### 6.8.2 结构体与类

同时，结构体看起来很像类，在很多方面确实如此。结构体与类的主要区别在于它们在计算机内存中的位置以及它们的创建方式。我们稍后会详细讨论这一点。

你在新数据类型内部填充一些变量，并为新类型内部的数据命名。这个新数据类型需要有一个名称，这样我们才能识别这种新的封装数据形式。因此，PlayerDataStruct 是我们为这种新数据形式赋予的名称。这与类的情况相同。

如果我们想使用新编写的数据形式，PlayerDataStruct 这个词的第二次出现是必需的。要使用数据，我们像编写任何其他变量语句一样编写一个变量语句。先从数据类型开始——在这里，PlayerDataStruct 是我们的类型——然后为变量赋予一个名称或标识符，以调用所述类型的变量。在这里，我们使用小写 p 的 playerDataStruct 来保存 PlayerDataStruct 类型的变量。

结构体是一种包含多种数据类型的数据类型。将各种信息打包到单个对象中非常方便。这意味着在使用结构体时，你可以用单个参数传递和获取大量信息。当你需要在各处传递这些信息时，这一点尤为重要。

将结构体用作数据的这种系统意味着结构体是值类型，而类是引用类型。你可能会问值类型和引用类型之间有什么区别。简而言之，当你创建一个结构体并为其赋值时，会创建该结构体的一个新副本。例如，考虑以下情况：

```csharp
PlayerDataStruct otherPlayerStruct = playerStruct;
```

在这种情况下，otherPlayerStruct 是一个新结构体，我们创建 playerStruct 的另一个版本并将内容复制到 otherPlayerStruct 中。因此，如果我们创建 PlayerDataStruct pd2 并将 playerStruct 赋值给它，或者甚至赋值给 otherPlayerStruct，我们就会在一个新变量中拥有同一数据的又一个副本。每个变量 otherPlayerStruct、pd2 和 playerDataStruct 现在都拥有该数据的唯一版本。

然而，如果我们将 struct 改为 class，情况就会有所不同。





```csharp
public class PlayerDataClass
{
    public Vector3 Position;
    public int HitPoints;
    public int Ammunition;
    public float RunSpeed;
    public float WalkSpeed;
}

PlayerDataClass playerDataClass;
```

对上述代码唯一的更改是将 struct 改为 class。这仍然是一个完全有效的 C# 类，看起来与 struct 相同，但一旦变量被赋值，相似之处就终止了。差异可以在以下简单示例中看到。

```csharp
void Start()
{
    PlayerDataStruct playerStruct = new PlayerDataStruct();
    PlayerDataClass playerClass = new PlayerDataClass();
    playerStruct.HitPoints = 1;
    playerClass.HitPoints = 1;

    PlayerDataStruct otherPlayerStruct = playerStruct;
    otherPlayerStruct.HitPoints = 3;
    Debug.Log(playerStruct.HitPoints + " and " + otherPlayerStruct.HitPoints);
    // 1 and 3
    PlayerDataClass otherPlayerClass = playerClass;
    otherPlayerClass.HitPoints = 3;
    Debug.Log(playerClass.HitPoints + " and " + otherPlayerClass.HitPoints);
    // 3 and 3
}
```

在上述代码中，我们同时使用了 PlayerDataStruct 和 PlayerDataClass。两者都有一个名为 int HitPoints 的公共字段；一旦在 Start() 函数中创建了一个新的 PlayerDataStruct() 和一个新的 PlayerDataClass()，我们就会在结构体和类中都将 1 赋值给 .HitPoints 字段。

之后，会出现一个有趣的变化。使用 PlayerDataStruct otherPlayerStruct = playerStruct，我们从 playerStruct 创建一个 PlayerDataStruct 的副本，并将该副本赋值给 otherPlayerStruct。对 PlayerDataClass otherPlayerClass 做同样的操作，我们将 playerClass 赋值给 otherPlayerClass。如果检查 playerClass.HitPoints 和 otherPlayerClass.HitPoints 的值，我们分别得到 3 和 3。

![](img/c2d973d966e3bd0374c67db0671bafd0_351_0.png)

对 playerClass.HitPoints 和 otherPlayerClass.HitPoints 做同样的操作，我们分别得到 3 和 3。这是怎么发生的，为什么 mc.a 会改变 mClass.a 的值？当将类赋值给变量时，只赋值类的引用。不会创建新副本并赋值给变量 mc。

在语句 PlayerDataClass otherPlayerClass = playerClass; 中，我们将 playerClass 的引用赋值给 otherPlayerClass。这与 PlayerDataStruct otherPlayerStruct = playerStruct 形成对比，后者结构体获得 playerStruct 中存储值的副本。结构体被赋值后，它成为被赋值给它的结构体的独立副本。要打破引用，我们不能使用 mc = mClass，否则将创建一个引用。

```csharp
PlayerDataClass anotherPlayerClass = new PlayerDataClass();
anotherPlayerClass.HitPoints = playerClass.HitPoints;
anotherPlayerClass.HitPoints = 7;
Debug.Log(playerClass.HitPoints + " : " +
otherPlayerClass.HitPoints + " : " +
anotherPlayerClass.HitPoints);
// 3:3:7
```

通过创建名为 anotherPlayerClass 的 PlayerDataClass 新实例，我们可以将 playerClass.HitPoints 的值赋给 anotherPlayerClass.HitPoints，从而避免在 anotherPlayerClass 和 playerClass 之间创建引用。上述代码将打印出以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_352_0.png)

尽管我们将 anotherPlayerClass 的 .HitPoints 字段赋值给了 playerClass.HitPoints，但我们丢失了 anotherPlayerClass 和 playerClass 之间的引用。当我们将 anotherPlayerClass.HitPoints 改为 7 时，它对 otherPlayerClass.HitPoints 和 playerClass.HitPoints 没有影响。结构体和类之间的差异微妙但明显。

当以 otherPlayerStruct = playerStruct 的方式赋值时，结构体的值会被复制。要使用类实现相同的行为，我们需要分别为每个字段赋值，例如 anotherPlayerClass.HitPoints = playerClass.HitPoints;。只有这样，我们才能实际从 playerClass.HitPoints 将值的副本获取到 anotherPlayerClass.HitPoints，而不是引用。

## 6.8.3 没有结构体

结构体的替代方案是使用数组等另一种数据封装形式。数组中的每个对象可以保存不同的数据类型，但必须通过其在数组中的索引号来寻址。你需要记住速度是在数组索引 4 还是 3 上。组织问题使得这非常容易搞混并忘记哪个索引保存了哪些数据。

一旦开始向这种记录保存方法添加新的数据类型，很可能会遗漏某些内容导致代码出错。有些语言没有结构体，而这是管理一组数据类型的唯一方法。应该庆幸有结构体。

```csharp
object[] playerDataArray = new object[5]
{
    new Vector3(), // Position
    10, // HitPoints
    13, // Ammunition
    6.5f, // Run Speed
    1.2f // Walk Speed
};
object[] copyOfPlayerDataArray = playerDataArray;
Debug.Log(playerDataArray[1]);
// 10
copyOfPlayerDataArray[1] = 1;
Debug.Log(playerDataArray[1] + " + " + copyOfPlayerDataArray[1]);
// 1:1
```

对象数组允许将不同类型的数据混合在一起。在将一个数组复制到另一个数组的情况下，我们会得到一个引用。因此在上面我们检查 `playerDataArray[1]` 并得到 10，反映了数组的初始化方式。当我们创建一个新数组并将 `copyOfPlayerDataArray` 设置为 `playerDataArray`，然后将副本的第二个值更改为 1 时，这也会更改原始数组。

当另一个生物与玩家接触时，应该给它一份存储的整个 `PlayerData` 的副本。这将所有数据限制在单个对象中，并减少了为传递不同数据而进行单独操作的需求。要对类做同样的事，我们必须使用逐个复制每个参数的相同想法，因为前面提到的类和结构体赋值之间的行为差异。

## 6.8.4 处理结构体

结构体最适合用于包含对象的一组数据。如果我们想为一个盒子创建一组简单的参数，可以使用以下结构体：

```csharp
struct BoxParams
{
    public float width;
    public float height;
    public float depth;
    public Color color;
}
```

将此添加到 Unity 3D 场景中附加到盒子的新类后，我们就有了一个使用单个对象来存储和移动一组数据的系统。在这个对象中，我们为宽度、高度、深度和颜色分配了公共变量。

要使用它，我们可以使用点运算符在结构体内单独调整每个参数。

```csharp
BoxParams box = new BoxParams();
box.width = 2;
box.height = 3;
box.depth = 4;
box.color = Color.red;
```

我们可以访问盒子变量并为其赋值。一旦为 BoxParams box 分配了可用值，我们就可以将它们作为变量传递给函数。

```csharp
void CreateCube(BoxParams b)
{
    GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube);
    go.transform.localScale = new Vector3(b.width, b.height, b.depth);
    go.GetComponent<MeshRenderer>().material.color = b.color;
}
```

函数可以使用相同的点访问器访问传递给它的 BoxParams，并公开分配给它的值；点是一个运算符，不仅限于访问器，还包括属性、函数以及所有结构体和类成员。第一条语句创建一个新的 Vector3 大小。然后将大小赋值为一个新的 Vector3()，其中我们提取宽度、高度和深度，并将这些值分配给 Vector3 的 x、y 和 z 参数。

创建 Vector3() 后，我们将值分配给 gameObject.transform.localScale。之后，我们还可以通过将 renderer.material.color 分配给 BoxParams 值中的 b.color 来更改 gameObject 的材质颜色。

## 6.8.5 访问结构体

如果结构体仅限于创建它的类，那么对于可能需要查看它的其他类来说，它就不那么有用了。通过创建另一个类来控制摄像机，我们可以更好地理解为什么其他类需要访问立方体的 BoxParams。

```csharp
public class OtherClass
{
    //BoxParams Not accessible
}
```

通过将结构体移到类外部，我们打破了类的封装。

```csharp
// not inside of the Structs script
public struct PublicBoxParams
{
    public float width;
    public float height;
    public float depth;
    public Color color;
}
```

```csharp
public class OtherClass
{
    //BoxParams Not accessible
    PublicBoxParams box;
    //Public Box Params is visible!
}
```





一个名为 PublicBoxParams 的新结构体位于 Structs 类作用域之外。这将 PublicBoxParams 变成了一个全局可访问的结构体。

创建类时，其内容会被封装在花括号内。在类内容中创建的变量或函数是该类的成员。如果将任何新的枚举或结构体移出该类，它将成为一个全局声明的对象。

### 6.8.6 全局访问

在实践中，为你的全局可访问结构体和枚举设置一个更集中的位置是个好主意。全局一词的意思只是指可被整个项目访问。项目中名为 Globals.cs 的附加类可以包含以下代码：

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
/* ... */
public struct BoxParameters
{
    public float width;
    public float height;
    public float depth;
    public Color color;
}
```

像这样简单的东西，就能为所有全局可访问的信息创建一个集中位置。从 public struct BoxParameters 这样的简单事物开始，我们可以不断向全局可访问数据添加更多有用信息。每个 C# 脚本文件不需要声明类。虽然这很常见，但并非强制要求 C# 脚本文件必须包含一个类。像 Globals.cs 这样的实用文件很方便，可以提供一个干净的系统，让团队中的每个程序员都能找到可在场景中不同对象之间共享的有用结构。

### 6.8.7 我们学到了什么

在 6.8.6 节中，我们讨论了全局访问。这个概念并不新鲜。当你编写一个类时，例如 Structs，它可以被任何其他类访问。因此，当我们将 Structs 分配给场景中的 Struct 游戏对象时，它可以使用 BoxParameters 的全局版本。

```csharp
public class OtherClass
{
    // BoxParams Not accessible
    BoxParameters box;
    // Public Box Params is visible!

    BoxParameters globalBox;
    // Found in Global.cs
}
```

## 6.9 类数据

打开 ClassData_Scene，在层级结构中找到附加到 ClassData 游戏对象上的 ClassData 脚本以跟随学习。由于计算机管理内存的方式，使用结构体优于使用类。不深入细节，一种内存称为堆，另一种称为栈。一般来说，栈是分配给游戏的内存中较小、更有组织、更快速的部分。堆通常更大，访问速度可能比栈慢。

值可以分配到栈上，结构体是值类型；因此，栈的访问速度比类快。虽然结构体和其他值类型经常以不允许其分配到栈的方式使用，它们反而会进入堆中。类和其他引用数据类型无论如何都会进入堆中。

在简单的函数调用中，其中出现的变量都会被压入栈中。一旦函数完成，函数内部创建和使用的任何临时值在函数执行完毕后会立即被销毁。

```csharp
void DoThings()
{
    int[] arrayOfInts = new int[100];
    for (int i = 0; i < 100; i++)
    {
        arrayOfInts[i] = i;
    }
}
```

DoThings() 函数几乎什么也不做，但会创建一个添加到栈中的 int 数组。一旦此函数完成，int 数组就会被清除。一般来说，栈的增长和收缩速度非常快。添加到栈中的第二个对象是 for 循环内部使用的 int i。

类相对于结构体的主要优势在于增加了构造函数和类继承。除此之外，你可以在创建类时为每个变量添加赋值。

```csharp
struct MyStruct
{
    public int a = 0;
    public MyStruct()
    {
    }
}
```

结构体不能有无参构造函数。此外，结构体不能在声明变量时对其进行初始化。

```csharp
struct MyStruct
{
    public int a = 0;
}
```

![](img/c2d973d966e3bd0374c67db0671bafd0_356_1.png)

另一方面，如前面所见，类允许这样做。

```csharp
class MyClass
{
    public int a = 0;
    public MyClass()
    {
    }
}
```

在结构体中，不允许为字段赋值。因此，`public a = 0;` 仅在类中允许。默认值仅在类中允许。同样，构造函数 `public MyStruct()` 不被允许，但在类中允许。此外，结构体不能从另一个结构体继承属性。

```csharp
struct AddingToMyStruct : MyStruct
{
}
```

![](img/c2d973d966e3bd0374c67db0671bafd0_357_0.png)

我们可以轻松声明一个仅包含数据的类；这看起来与任何结构体非常相似。

```csharp
class PlayerData
{
    public Vector3 Position;
    public int HitPoints;
    public int Ammo;
    public float RunSpeed;
    public float WalkSpeed;
}
```

这在功能上与同等复杂度的结构体相同。但是，结构体访问速度可能比类快一些。结构体也是相对于枚举的进步。声明可能看起来有些相似，但枚举不允许为其组成声明分配任何值。

### 6.9.1 角色基类

为了让所有怪物和玩家能够相互平等地理解，它们需要共享一个共同的基类。这意味着它们都需要共享同一个包含数据结构的父类，并且它们都了解这个父类。这个概念称为继承，而这是只有类才能做到的。

```csharp
public class BaseMonster
{
}
```

```csharp
public class Zombie : BaseMonster
{
}
```

Zombie 使用 : BaseMonster 语句告诉 C# Zombie 正在从 BaseMonster 继承。我们将在 6.13 节和 6.23 节中再次讨论这一点，但重要的是我们要习惯看到这种表示法及其用途。

一旦每种角色共享相同的父类，它们就可以使用相同的数据。这很重要，这样僵尸才能理解构成人类的数据，吸血鬼才能知道要避开僵尸血液。为此，僵尸需要知道如何处理玩家的数据结构，玩家需要知道如何处理僵尸和吸血鬼。

当我们开始游戏时，将为玩家和每个怪物设置一个起始点。类是在游戏开始时存储数据的一种干净方式。起始数据可以包括不变的基本信息块，例如最小值和最大值。结构体不允许在创建变量时为其声明值。而类则允许你赋值。更重要的是，我们可以使它们不可更改。

### 6.9.2 Const

const 关键字用于告诉阅读类的任何人，分配的值在游戏期间不能更改。该关键字是 constant 的缩写，意味着你也不应该尝试更改它。有几种不同的方法可以让值表现得像 const 一样，但仅通过查看代码，你就应该知道以下代码中有一个值在游戏过程中不应该更改。

```csharp
public class BaseMonster
{
    /* ... */
    const int MaxHitPoints = 10;
}
```

如果一个值被声明为 const，那么你应该记住它的用途。这些值适合用于比较，因此，如果一个值大于 MaxHitPoints，那么你就有非常明确的理由来解释为什么设置这个值。

当你声明了一个类并设置了多个 const 值时，这为类提供了一个存储各种“刻在石头上的”数字的有目的位置。给类设置 const 值的一个问题是，它们一旦设置后就无法更改。因此，请确保这些值在游戏运行后不需要更改。

这允许你为类创建一个常量值。为了使值可访问，我们需要更改声明。此外，const 值必须初始化。这意味着 const int MaxHitPoints; 是无效的。Visual Studio 会警告：

```csharp
public const int MaxHitPoints; // = 10;
```

![](img/c2d973d966e3bd0374c67db0671bafd0_358_0.png)

正确的声明如下所示：

```csharp
public const int MaxHitPoints = 10;
```

![](img/c2d973d966e3bd0374c67db0671bafd0_358_1.png)

访问修饰符必须位于变量可见性之前。同样，这也可以设为 private const int MaxHitPoints = 10;。这允许你在编写类代码时设置值。但是，如果你想让变量的设置可用性受到限制，那么我们可以使用不同的声明。





## 6.9.3 Readonly

The readonly declaration allows you to change the variable only when a class is declared or as it's written when it was initialized.

```csharp
public readonly int MaxMagicPoints = 10;
public void SetMaxMagicPoints(int mp)
{
    MaxMagicPoints = mp;
}
```

![](img/c2d973d966e3bd0374c67db0671bafd0_359_0.png)

This means that a readonly variable can only be set in a variable, an initializer, or a constructor. This means that the only way to set MaxHitPoints can be with the following code:

```csharp
public BaseMonster(int maxMP)
{
    MaxMagicPoints = maxMP;
    // this is valid
}
```

By using a constructor, we can set the MaxMagicPoints once, or we can use the value when the variable is declared. Therefore, the first way MaxMagicPoints can be set is when we use the initialization line `public readonly int MaxMagicPoints = 10;` where we set MaxMagicPoints to 10, or in the constructor where we set the value to the (int maxMP) in the argument list. This differs from the const keyword, where we can use the initializer only to set the value of the variable MaxMagicPoints.

When you add in constructors to a base class, or a class that you're expecting other classes to inherit from, it's important to remember that each child class needs to build corresponding inheriting functions.

![](img/c2d973d966e3bd0374c67db0671bafd0_359_1.png)

A quick fix for this is to allow Visual Studio to write the required functions for you.

![](img/c2d973d966e3bd0374c67db0671bafd0_359_2.png)

You'll notice a very similar use of: base(maxMP) following the Zombie() constructor.

```csharp
public class Zombie : BaseMonster
{
    public Zombie(int maxMP) : base(maxMP)
    {
    }
}
```

There are other consequences to the inheriting from different classes. There will be more in-depth study of these effects in a later chapter when we look at functions again in Section 6.11.

These are only simple uses of the const and readonly variable declarators. Once you begin reading other programmer's code you've downloaded online or observed from team members, you'll get a better idea of the various reasons for using these keywords. It's impossible to cover every context in a single chapter.

The primary reason that we use these keywords is to prevent misunderstanding between engineers. If you have a good reason for setting a value that should never change then you'll use const. If you have a reason to make a value only change when an object is first created, then you'll use readonly. If you write code that depends on the value and assumes it's never going to change then it's good to prevent anyone from changing it.

## 6.9.4 What We've Learned

Using these keywords is quite simple, and it makes quite clear what you're allowed to do with them. Understanding what keywords mean to the accessibility of the variable, you'll gain insight into how the value is intended to be used.

Keywords const and readonly mean that the variable cannot be changed either outside of an initial declaration or as the code is written. This means that the value needs to remain unchanged for a reason. Of course, knowing that reason requires a great deal of context, so it's impossible to lay out every reason here. However, it's safe to assume someone added the declaratory keyword for a reason.

## 6.10 Namespaces

Follow along with the Namespaces_Scene and open the NameSpaces script on the game object of the same name. Classes are organized by their namespace. A namespace is a system used to sort classes and their contained functions into named groups. This helps isolate classes with the same name which would conflict without a namespace.

```csharp
/* Section namespaces protect the contents of this section *
 * from interfering with the contents of another section   */
namespace Chapter6_10_1
{
}
```

It will be problematic if programmers in the world come up with unique names for their classes and functions. Namespaces are used to control scope. By encapsulating functions and variables within a namespace, you're allowed to use names within the namespace that might already be in use in other namespaces.

### 6.10.1 A Basic Example

A namespace is basically an identifier for a group of classes and everything contained in the classes. The same rules as variable naming applies to namespace identifiers. Within that namespace, we can declare any number of classes. Starting in the Chapter6 Unity Project, we'll look at the NameSpaces_Scene and the NameSpaces.cs class in the scene on the object of the same name.

```csharp
namespace MyNamespace
{
}
```

A namespace is declared as seen above. This assigns the identifier following the key word to a new namespace. A namespace gives us a way to group objects under a unique identifier. In this case, MyNamespace.
A namespace doesn't collide with another namespace in the same scope. Instead, the contents of a namespace can collide with one another. A namespace only expands the scope of an existing namespace. Inside of a second MyNamespace, we can add in a new class with its own functions. However, to make the class available to anyone who wants to use the class in the namespace, we need to make it public.

```csharp
namespace MyNamespace
{
    public class SomeClass
    {
    }
}
```

The using directives haven't been added to any of the namespaces in the file. In the above MyNamespace SomeClass exists without access to UnityEngine functions like Debug.Log(). To enable this a directive needs to be added to the namespace.

```csharp
namespace MyNamespace
{
    /* Adds the UnityEngine library *
     * to this scope of MyNamespace */
    using UnityEngine;
    public class MyClass
    {
        public void MyFunction()
        {
            //Debug.Log() comes from UnityEngine
            Debug.Log("MyClass says Hello from MyNamespace");
        }
    }
}
```

The directives can exist at the beginning of any namespace. The scope of each directive added to a namespace is limited to the scope where it was declared. In this case, MyClass has access to Debug.Log where as the previous SomeClass does not.

As was said in an earlier chapter, we can slightly bend the rules for directives always appearing at the top of a file. The objects written in a file exists in a global unnamed namespace. The class and directives appear in the unnamed namespace and can be access globally without a directive.

```csharp
namespace MyNamespace
{
    public class AnotherClass
    {
        void SomeFunction()
        {
            global::UnityEngine.Debug.Log("Using Global");
        }
    }
}
```

NOTE: Not that this is commonly used, but `global::` can be prefixed ahead of a function or type in a declaration. This only really matters if you want to use a namespace that's already in use in a library like System, for instance. This means that if you create your own namespace System, to use libraries in the .NET system then you'd need to prefix `global::` to access them.

### 6.10.2 Directives in Namespaces

As a namespace is created the contents become accessible through directives. The previous chapter created a namespace called MyNamespace inside of a Chapter6_10_1 namespace. To access the objects in that namespace using MyNamespace can be added to any other namespace like adding using UnityEngine.

```csharp
namespace SecondNamespace
{
    using UnityEngine;
    using Chapter6_10_1.MyNamespace;
    public class UniqueClass
    {
        private Chapter6_10_1.MyNamespace.MyClass myClass;
        public void UseOtherNamespace()
        {
            myClass = new MyClass();
            myClass.MyFunction();
        }
    }
}
```

In the Chapter6_10_2 namespace we use a SecondNamespace to declare a new scope. This allows UniqueClass to access the directives present in the SecondNamespace. Here, both UnityEngine and the previous chapter's MyNamespace are accessible. The UseOtherNamespace() function in UniqueClass is allowed to instantiate a new MyClass from the Chapter6_10_1.MyNamespace scope. It should also be noted that the lighter shading of some of the directives indicate that they are not necessary. Visual Studio knows where MyClass comes from and indicates the use of unnecessary keywords by shading them lighter.

```csharp
namespace SecondNamespace
{
    using UnityEngine;
    /* Unity finds the only MonoBehaviour that matches the file name *
     * and uses this as the component to attach to the gameObject *
     * in the scene. */
    public class NameSpaces : MonoBehaviour
    {
        private void Start()
        {
            UniqueClass uniqueClass = new UniqueClass();
            uniqueClass.UseOtherNamespace();
        }
    }
}
```

By wrapping the NameSpaces: MonoBehaviour in the SecondNamespace the UniqueClass() is accessible without adding a directive. Within a namespace the objects are accessible without adding any directives.





这显示了函数被调用的位置以及函数所在的命名空间。在大多数情况下，你会为新游戏中的类创建一个新的命名空间。当你需要使用第三方库时，这变得尤为重要。你可能有一个名为 Random() 的函数，但另一个库也可能有一个同名的函数。

## 6.10.3 模糊引用

为每个变量、类或函数想出唯一的名称可能会很困难。另一个类可能已经使用了 speed、radius 或 vector 等常用词。命名空间提供了一种系统，帮助将你的类成员名称与可能已经在使用相同名称的另一个类分开。在同一命名空间场景中，打开 NameSpaces 游戏对象上的 AmbiguousNamespaces.cs 脚本。

```
using UnityEngine;
using Chapter6_10_2.SecondNamespace; // has UniqueClass
using AnotherNamespace; // has UniqueClass
```

这会导致 UniqueClass 出现重复，从而引发一些问题。随后 Unity 3D 会显示以下错误：

```
// which uniqueClass to use?
UniqueClass uniqueClass = new AnotherNamespace.UniqueClass();
// Error CS0104: 'AmbiguousReference.UniqueClass' is an ambiguous reference between 'Chapter6_10_2.AnotherNamespace.UniqueClass' and 'Chapter6_10_2.SecondNamespace.UniqueClass'
// Show potential fixes (Alt+Enter or Ctrl+.)
```

当我们包含许多不同的命名空间时，模糊引用会成为一个常见问题。我们可能通过更改其中一个函数中的类名称来修复这个问题，但如果引用来自动态链接库（DLL）或另一位作者的代码，那就不可能了。我们也可以更改正在使用的命名空间，但同样，这只是一种权宜之计，而非解决方案。

如果在 Visual Studio 中将光标悬停在类上，我们会得到一个弹出窗口，告诉我们当前正在使用哪个版本。当然，这只是一个猜测，而且是一个糟糕的猜测。可以通过使用命名空间点运算符扩展声明来解决这个问题，从另一个命名空间中选择我们想要的 UniqueClass 以唯一标识它。

```
/* this is more specific */
AnotherNamespace.UniqueClass uniqueClass = new AnotherNamespace.UniqueClass();
Chapter6_10_2.SecondNamespace.UniqueClass secondUniqueClass = new Chapter6_10_2.SecondNamespace.UniqueClass();
```

当然，这并不最美观，但这是修复我们请求 UniqueClass() 对象所在命名空间的最正确方法。如果我们需要在命名空间内嵌套更多命名空间，事情可能会变得太长。

长命名空间在某种程度上代表了一个样式问题。使用简短的语句更干净。那么，我们如何避免使用点运算符来访问具有较短名称的指令呢？

## 6.10.4 别名指令

附加到同一 NameSpaces 游戏对象上的还有一个名为 UsingAliasDirectives 的脚本。打开它以跟随学习。有时命名空间可能会变得相当长。当你需要直接引用命名空间时，你通常希望将名称缩短为更易于输入的内容。别名指令使这变得更容易。

```
using UnityEngine;
/* This allows you to shorten the name of a      *
 * namespace to something easier to use.     */
using Sub = Chapter6_10_3.AnotherNamespace.SubSpace;
```

指令的别名使用 using x = UnityEngine; 等语法。当我们有一个嵌套在另一个命名空间中的命名空间时，我们也可以将其分配给一个标识符。要将 AnotherNamespace.SubSpace 缩短为 Sub，我们使用类似 using Sub = AnotherNamespace.SubSpace; 的语句，以减少我们需要输入的内容来表达我们正在使用哪个命名空间。

```
/* uses Sub rather than
 * Chapter6_10_3.AnotherNamespace.SubSpace
 */
Sub.SubSpaceClass subClass = new Sub.SubSpaceClass();
subClass.UseSubSpaceFunction();
```

现在我们可以将声明缩短为更简短的语句。当然，除非我们需要担心模糊名称，否则没有必要对我们特别想要调用的函数如此明确。通过使用描述性的函数和变量名称，我们可以避免使用指令别名。

## 6.10.5 我们学到了什么

这是一种简单的方法，允许多个类通过命名空间共享一个类来协同工作。关于如何组织游戏代码的决策应包括如何按命名空间分离类。从实际意义上讲，命名空间遵循功能。Utilities 命名空间将包含你用作游戏工具的类。游戏标题是一个很好的根命名空间。

你游戏的 Utilities 命名空间将是游戏命名空间的一个成员。该命名空间还应包含每个类都需要使用的常见结构体。因此，game.dataTypes 命名空间将有助于组织这些内容的存储位置。这些只是一些有助于组织游戏的命名空间示例。

## 6.11 再谈函数

到目前为止，我们一直在 Start() 函数或 Update() 函数中工作，因为它们是入点。正因为如此，它们会被引擎自动调用。在非 Unity 3D 引擎程序中，默认入点将类似于 public static void Main()。

### 6.11.1 参数列表

当函数被调用时，其标识符后跟参数列表会被添加到代码中。参数就像房子前门上的小邮件插槽。可能有一个用于整数、浮点数和数组的插槽。门上的每个插槽，或参数列表中的每个参数，都是一个类型后跟一个标识符。

如果我们看一个基本示例，就会看到这一切是如何工作的。

```
public class FunctionsAgain : MonoBehaviour
{
    int a = 0;
    void SetA(int i)
    {
        a = i;
    }
}
```

函数声明 `void SetA (int i)` 接受一个类型为 `int` 的参数。这是值参数的一个简单示例；还有其他类型的参数，我们将在下一节介绍。值参数声明类型和一个标识符，其作用域限于声明它的函数内容。

```
void Start()
{
    Debug.Log("a:" + a); //0
    SetA(3);
    Debug.Log("a:" + a); //3
}
```

要使用我们的函数，请将前面几行代码添加到 Unity 3D 中的 `Start()` 函数。当你启动游戏时，你会看到一个 0，后面跟着一个 3。我们可以这样做任意次数，每次都可以更改我们设置 A 的值。当然，在 `Start()` 函数中使用 a = 3 更容易，但那样我们就学不到任何东西了。

### 6.11.2 副作用

当函数直接设置函数所在类中的变量时，程序员喜欢称之为副作用。副作用通常是程序员试图避免的事情，但并不总是可行的。编写带有副作用的函数往往会阻止函数在其他类中有用。我们将找到其他系统来避免使用副作用，但在某些情况下，这是必要的。

```
int b;
void SetBToFive()
{
    b = 5;
}
```

上面的 `SetBToFive()` 函数将 `int b` 设置为 5。`SetBToFive()` 函数确实有一个明确的目的，即将 b 设置为 5，但函数中没有任何内容指示被设置的变量所在的位置。如果变量位于 `FunctionsAgain` 继承的另一个类中，那么你甚至不会在这个类中看到该变量。

一旦类的复杂性增加，变量在何时何地被更改或读取就会变得更加晦涩。如果函数保持自包含，测试和修复该函数就会容易得多。阅读函数的功能不应该涉及跳来跳去去查找它正在更改的变量。这让我们回到了作用域的话题。限制函数的作用域或范围有助于限制可能出错的地方。

```
int b;
void SetBToFive()
{
    b = 5;
}
public void SetBAgain()
{
    b = new int();
}
```

具有副作用的函数越多，可能出现的奇怪行为就越多。如果 Update() 函数期望一个值但得到完全不同的东西，你可能会开始出现意外行为。更糟的是，如果 SetBAgain() 从另一个类调用，而你期望 a 为 5，你将会遇到更多奇怪的行为。

### 6.11.3 多个参数

函数可以接受的参数数量没有限制。有些语言将你限制在不超过 16 个参数，这似乎是可以接受的。如果你的逻辑需要超过 16 个参数，那么将函数分成不同的部分可能会更容易。但是，如果我们要做一些简单的事情，我们可能仍然想要使用多个参数。

```
int c = 0;
void SetCtoLeftPlusRight(int left, int right)
{
    c = left + right;
}
```

我们可以向 SetCtoLeftPlusRight() 添加第二个参数。逗号标记告诉函数在参数列表中接受另一个变量。在这个示例中，我们使用两个 int 相互相加并将值赋给 c。没有任何东西限制我们在参数列表中允许使用的类型。

```
void SetAtoLeftBtoRight(int left, int right)
{
    a = left;
    b = right;
}
```

带有多个参数的函数可以做更多事情。值参数是将数据传入函数以完成某种简单任务的有用方式。我们将通过在 Unity 3D 中创建一些有用的东西来更详细地阐述这一点。

### 6.11.4 有用的参数

通常，我们需要在使用之前先测试一下。假设我们想在场景中创建一个新的原始立方体，给它一个有用的名称，然后设置其位置。这是一个简单的任务，我们的代码可能如下所示：

```
GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube);
go.name = "MrCube";
go.transform.position = new Vector3(0, 1, 0);
```

我们的立方体被赋予了一个名称，并在世界中被分配了一个位置。接下来，假设我们想以同样的方式制作一堆不同的立方体。我们可以做类似下面的事情：

```
GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube);
go.name = "MrCube";
go.transform.position = new Vector3(0, 1, 0);
GameObject go1 = GameObject.CreatePrimitive(PrimitiveType.Cube);
go1.name = "MrsCube";
go1.transform.position = new Vector3(0, 2, 0);
GameObject go2 = GameObject.CreatePrimitive(PrimitiveType.Cube);
go2.name = "MissCube";
go2.transform.position = new Vector3(0, 3, 0);
GameObject go3 = GameObject.CreatePrimitive(PrimitiveType.Cube);
go3.name = "CubeJr";
go3.transform.position = new Vector3(0, 4, 0);
```




如果这段代码看起来很糟糕，那说明你在学习。它能正确完成任务，但从编程角度来看，它很糟糕。当你打算多次执行一个简单任务时，最好将其转化为一个函数。这有时被称为“三次法则”，这个术语源自一本早期关于代码重构的编程书籍。

## 6.11.4.1 三次法则

三次法则是一个简单的观点：当你需要手动执行某项任务超过三次时，最好创建一个新的单一过程来完成该任务。这能减少编写相同代码超过三次时出错的几率。这也意味着修改该过程只需在一个位置进行。

```
void CreateANamedObject(PrimitiveType pType, string name, Vector3 pos)
{
    GameObject go = GameObject.CreatePrimitive(pType);
    go.name = name;
    go.transform.position = pos;
}
```

我们将重复的代码提取到一个函数中。然后，我们将每次迭代中变化的值转换为参数。通常，最好按照参数被使用的顺序来排列参数。这不是强制性的，但这样在程序员看来更易于接受。

```
CreateANamedObject(PrimitiveType.Cube, "MrCube", new Vector3(0, 1, 0));
CreateANamedObject(PrimitiveType.Cube, "MrsCube", new Vector3(1, 1, 0));
CreateANamedObject(PrimitiveType.Cube, "MissCube", new Vector3(0, 2, 0));
CreateANamedObject(PrimitiveType.Cube, "CubeJr", new Vector3(3, 4, 0));
CreateANamedObject(PrimitiveType.Cube, "CubeJr", new Vector3(0, 4, 0));
```

不过，我们又看到了大量重复的工作。我们之前已经使用过数组，现在正是使用它们的好时机。通过观察，这里变化的主要内容是名称。因此，我们需要将每个名称添加到一个数组中。

```
string[] names = new string[]
{
    "MrCube",
    "MrsCube",
    "MissCube",
    "CubeJr"
};
```

对于数组，变量声明需要稍作更改。首先，不再使用类型标识符，而是在类型后使用一对方括号。语句以`string[]`开头，而不是string。随后是我们将用来存储字符串数组的常用标识符。

与整数类型不同，这个字符串数组没有可以添加的默认值。为了完成语句，我们需要在语句结束前添加数据。new关键字用于表示即将使用一个新数组。数组是C#内置的特殊类。因此，它具有一些我们稍后将介绍的特殊功能。

现在我们已经声明了一个名称数组，需要使用它们。

## 6.11.5 Foreach与For

foreach循环通常是我们遍历任意数量对象的首选循环。

```
foreach (string s in names)
{
    Debug.Log(s);
}
```

foreach的参数还引入了in关键字，用于告诉foreach迭代器要查看哪个数组。in关键字之前的第一个参数表示我们期望在数组中找到什么。因此，对于foreach迭代器的这种用法，我们将在下一页看到输出。

![](img/c2d973d966e3bd0374c67db0671bafd0_368_0.png)

如预期，我们得到了添加到数组中的名称列表。当我们添加新函数和变量时，一次测试一个非常重要。这有助于确保我们一步一个脚印地朝着正确的方向前进。现在，我们可以用刚才编写的巧妙函数来替换打印函数。

```
foreach (string s in names)
{
    CreateANamedObject(PrimitiveType.Cube, s, new Vector3(0, 1, 0));
}
```

在某些方面，foreach循环的运作方式与while循环相同。

```
float y = 1.0f;
foreach (string s in names)
{
    CreateANamedObject(PrimitiveType.Cube, s, new Vector3(0, y, 0));
    y += 1.0f;
}
```

在循环外添加一个可在循环内递增的变量非常简单。

是时候欣赏我们的巧妙函数了。foreach意味着我们可以向数组中添加任意数量的名称，立方体塔将随着命名的方框而变得更高。

![](img/c2d973d966e3bd0374c67db0671bafd0_369_0.png)

## 6.11.6 我们学到了什么

foreach循环在很多方面都很有用，但也有些局限。如果我们需要同时遍历多个数组，就会遇到一些困难。在某些情况下，使用常规for循环更容易。数组是对象列表，但它们也是带编号的。

数组无处不在。请自行尝试，向函数添加更多参数，向列表添加更多名称。我们将在第7章中学习如何将其他循环与多维数组甚至交错数组一起使用。

## 6.12 Unity 3D 执行顺序

C#是一种命令式语言，这意味着操作按顺序执行，先做一件事，再做另一件事。当Unity 3D为带有MonoBehaviour组件的新gameObject创建实例时，每个组件在其创建所在帧结束前至少会被调用五个函数。还可以调用其他渲染调用。

具体来说，Unity 3D中的Start()和Update()函数会在每个MonoBehaviour中按特定顺序调用。Unity 3D还使用几个其他函数，它们各自有特定的调用时机。在Visual Studio中，按键组合CTRL+Shift+M将打开“实现Unity消息”对话框：

![](img/c2d973d966e3bd0374c67db0671bafd0_370_0.png)

在游戏中所有MonoBehaviour将接收的69条消息中，以下是使用最频繁的8条：

- Awake()
- OnEnable()
- Start()
- FixedUpdate()
- Update()
- LateUpdate()
- OnDisable()
- OnDestroy()

考虑到C#会按顺序执行语句，这个顺序应该是合理的。但是，如果在Awake()函数中实例化另一个类，而该类也有自己的Awake()、OnEnable()和Start()函数，会发生什么情况呢？

## 6.12.1 基本示例

首先查看ExecutionOrder项目；ExecutionOrderFirst.cs类大致如下所示：

```
public class ExecutionOrderFirst : MonoBehaviour
{
    void Awake()
    {
        Debug.Log("First Awake");
    }

    void OnEnable()
    {
        Debug.Log("First OnEnable");
    }

    void Start()
    {
        Debug.Log("First Start");
    }

    void FixedUpdate()
    {
        Debug.Log("First FixedUpdate");
    }

    void Update()
    {
        Debug.Log("First Update");
    }

    private void LateUpdate()
    {
        Debug.Log("First LateUpdate");
        Destroy(this);
    }

    private void OnDisable()
    {
        Debug.Log("First OnDisable");
    }

    private void OnDestroy()
    {
        Debug.Log("First OnDestroy");
    }
}
```

这将打印出以下内容：

![](img/c2d973d966e3bd0374c67db0671bafd0_372_0.png)

控制台显示，代码的执行顺序与我们在类中编写的顺序相同。当调用LateUpdate()函数时，我们使用Destroy(this);开始从场景中删除该类。当类开始自行删除时，它首先被禁用，然后被删除。

当创建一个MonoBehaviour的新实例时，它也会调用其Awake()、OnEnable()和Start()函数。直觉上，如果你在Awake()函数中创建一个对象，新对象可能会等到Awake()结束后才开始其自身的Awake()函数，这似乎合理。但情况并非总是如此。

```
void Awake()
{
    Debug.Log("Awake Start");
    this.gameObject.AddComponent(typeof(Second));
    Debug.Log("Awake Done");
}
```

假设我们创建一个名为Second.cs的新类，并让它也记录其Awake()和Start()函数。然后，在Second.cs类中，我们有以下代码：

```
void Awake()
{
    Debug.Log("Second Awake");
}
```

```
void OnEnable()
{
    Debug.Log("Second OnEnable");
}
```

这将产生以下输出：

```
First Awake
UnityEngine.Debug.Log(Object)
First Awake Start
UnityEngine.Debug.Log(Object)
Second Awake
UnityEngine.Debug.Log(Object)
Second OnEnable
UnityEngine.Debug.Log(Object)
First Awake Done
UnityEngine.Debug.Log(Object)
First OnEnable
UnityEngine.Debug.Log(Object)
First Start
UnityEngine.Debug.Log(Object)
Second Start
UnityEngine.Debug.Log(Object)
```

在First类被创建之前，Second已经能够完成其Awake()并继续执行OnEnable()，而没有中断。First等待Second完成其Awake()和OnEnable()函数，然后才完成其自身的Awake()函数。之后，First的OnEnable()终于被调用，即使Second花了自己的时间来完成其Awake()函数。

```
Debug.Log("Second Awake Start");
for(int i = 0; i < 1000; i++)
{
    Debug.Log("Wait!");
}
Debug.Log("Second Awake Done.");
```

![](img/c2d973d966e3bd0374c67db0671bafd0_373_0.png)




ExecutionOrderFirst.cs 类完成其 Awake() 函数，然后 ExecutionOrderSecond.cs 类完成其 Awake() 函数并启动其 OnEnable()。之后，ExecutionOrderFirst 完成其 Awake() 并启动其 OnEnable() 函数。First 和 Second 开始它们的 Start() 函数。请注意，“First Awake Done” 在 “Second OnEnable” 之后才出现。只有在打印 “Second Awake Done” 后才会打印 “Second OnEnable”，这表明 for 循环已完成。

当创建更多对象时，这些函数被调用的顺序变得更难理清。如果你创建了多个不同的对象，其中一些完成其 Awake()、OnEnable() 和 Start() 函数可能需要更长或更短的时间。理清所有这些需要花点时间思考。

### 6.12.2.2 组件执行顺序

当类作为预制体附加到 gameObject 上时，类的执行会变得有点令人困惑。在场景中，将 Second 和 Third 类添加到主摄像机会显示一些意外的结果。

![](img/c2d973d966e3bd0374c67db0671bafd0_374_0.png)

一旦所有三个 MonoBehaviour 都附加到主摄像机上，我们就可以观察每个类中函数的执行顺序。

![](img/c2d973d966e3bd0374c67db0671bafd0_374_1.png)

即使组件在附加的游戏对象上看起来已被反向重新排序，Third 的 Awake() 和 OnEnable() 仍会在 Second 和 First 之前被调用。然而，情况并非总是如此。

![](img/c2d973d966e3bd0374c67db0671bafd0_375_0.png)

在上面的截图中，我们交换了 First 组件和 Second 组件。即使在组件列表中更改了它们出现的顺序，控制台的日志输出也没有任何变化。这告诉我们，对象的创建顺序以及它们在 gameObject 组件列表中的排列没有特定顺序。然而，有一个简单的系统可以让我们手动更改执行顺序。在项目资产目录中选择 ExecutionOrderFirst.cs 文件。右上角有一个标记为“执行顺序...”的按钮。

![](img/c2d973d966e3bd0374c67db0671bafd0_375_1.png)

将类添加到列表后，可以通过更改右侧框中的数字进行任何更改。单击 — 图标可将其从列表中移除。将所有类添加到列表后，按应用。

![](img/c2d973d966e3bd0374c67db0671bafd0_375_2.png)

一旦脚本添加到此列表中，就保证会按此顺序调用，忽略它们在添加到的 gameObject 的组件列表中的排列方式。以任何顺序将组件附加到主摄像机并运行场景，始终会产生以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_376_0.png)

设置脚本顺序后，控制台会显示更符合预期的结果。你可以使用一个名为 GameController.cs 的类，它作为更新的中央分发器。这将是一个单体更新系统，其他每个类都在等待其更新。

目前，重要的是我们要观察函数的运作方式，以及如何最好地利用这些行为来为我们服务。通过观察，我们知道可以控制每个函数的调用时间。

## 6.13 再论继承

在本章中，我们探讨了如何管理多个类之间的执行顺序。对于简单的项目，此执行顺序系统应该足够。然而，当你不从 MonoBehaviour 继承时，此管理系统将不再有效。

一旦进入不继承自 MonoBehaviour 的更复杂系统，我们将构建自己的系统来管理执行顺序。有一些系统允许你更好地控制调用哪些函数以及何时调用，但在达到那一步之前，我们还需要学习一些其他内容。

当你从 MonoBehaviour 继承时，Unity 3D 对你的类有许多不同的要求。如果你包含一个 `Update()` 函数，它将在每一帧自动调用。然而，当场景中运行太多类上的太多 `Update()` 函数时，Unity 的帧率可能会受到影响。

一旦游戏开始运行，生物和角色不断生成和死亡，就不可能知道每个函数何时以及以什么顺序执行。场景中的每个对象都应该能够独立运行。如果一个对象依赖于一个变量，该变量的值需要在使用前更新，那么你可能会读取到过时数据的问题。

关键区别在于，子类可以根据这些行为决定发生什么。收集的数据可以以任何方式使用。子类继承其父类的函数。当子类的函数执行时，它的操作方式与父类相同。让子类的函数与继承的函数版本表现不同，可能会更有趣。

### 6.13.1 函数重写

函数声明中 public 关键字后面的 override 关键字告诉子类版本的函数清除旧行为并实现新版本。我们已经看到当成员函数被另一个类使用时是如何工作的。现在我们将看到如何影响继承函数的操作。

#### 6.13.1.1 基本示例

再次回到第 6 章 Unity 项目中的 InheritanceAgain_Scene 里的父子关系。我们在 ParentClass 中找到以下代码：

```csharp
public class ParentClass
{
    public void ParentFunction()
    {
        Debug.Log("Parent Says Hello.");
        FunctionA();
        FunctionB();
    }

    public void FunctionA()
    {
        Debug.Log("Parent Function A Says Hello.");
    }

    public void FunctionB()
    {
        Debug.Log("Parent Function B Says Hello.");
    }
}
```

当在 InheritanceAgain_Scene 中 InheritanceAgain 脚本的 Start() 函数中调用 ParentFunction() 时，控制台将产生预期的“Parent says Hello.”，接着是“Parent Function A says Hello.”，然后是“Parent Function B says Hello.”。

ChildClass 基于 ParentClass，我们有机会通过添加代码层来进行修改。要查看此修改，我们需要在 ChildClass 中重用 ParentClass 类的代码。ParentFunction() 从子类的 ChildFunction() 中调用。

```csharp
public class ChildClass : ParentClass
{
    public void ChildFunction()
    {
        ParentFunction();
    }
}
```

运行此代码将在控制台中产生与父类相同的输出。目前，没有进行函数重写。如果我们打算继承一个函数并对其进行修改，应该通过在计划重写的函数中添加 virtual 关键字，使父类允许函数被重写。

```csharp
public virtual void FunctionA()
{
    Debug.Log("Parent Function A Says Hello.");
}
```

在 public 声明之后、返回数据类型之前添加 virtual 关键字，我们可以告诉该函数允许被任何继承其函数的类重写。回到 ChildClass，我们有选择重写该虚函数的选项。

```csharp
public override void FunctionA()
{
    base.FunctionA();
    Debug.Log("Child's Addition to Function A.");
}
```

这为 FunctionA() 添加了一条指令。正如你所料，控制台的输出有了新增内容。子类将向控制台发送新数据，应显示为：

![](img/c2d973d966e3bd0374c67db0671bafd0_378_0.png)

如果没有 override 和 virtual 关键字，我们会得到以下警告：

![](img/c2d973d966e3bd0374c67db0671bafd0_378_1.png)

我们可以在 ChildClass 的 FunctionB() 中看到这一点，并观察结果输出。在 ChildClass 中，我们将添加 new 关键字。然而，输出将保持不变，仿佛正在使用父类的 FunctionB() 版本。这是因为 ChildClass 中的 FunctionB() 是一个新函数，而不是被 ParentFunction() 使用的那个。

```csharp
public new void FunctionB()
{
    Debug.Log("Child's New FunctionB? I'm too new and not called from anywhere.");
}
```

为了更详细地解释调用 ParentFunction() 时发生了什么。





![](img/c2d973d966e3bd0374c67db0671bafd0_379_0.png)

ChildClass 拥有一个新的 FunctionB()，这打破了与 ParentClass 版本 FunctionB() 的关系。因此，当调用 ParentFunction() 时，会调用 Parent 的 FunctionA 和 FunctionB 版本。通过在虚函数上使用 override，我们为 ParentClass 中调用的 FunctionA 添加了新行为。

但是，当我们使用 override 时，会发生以下情况。

![](img/c2d973d966e3bd0374c67db0671bafd0_379_1.png)

因此，当 ChildFunction() 调用 ParentFunction() 来运行 FunctionA() 时，我们会得到在 ChildClass 版本的 FunctionA() 中创建的附加行为。在从父类继承函数或变量时，override 与 new 之间的区别会产生非常不同的行为。

### 6.13.1.1 基类

ChildClass 版本的 FunctionB 隐藏了从其 ParentClass 继承的成员。隐藏意味着 ParentClass 的 FunctionB 版本不能直接由 ChildClass 调用。当子类调用新的 FunctionB() 时，只有 ChildClass 版本可见。另一方面，我们已从 ParentClass 重写了 FunctionA()。要使用原始版本，可以添加关键字 base 来调用被重写的 FunctionA 的原始版本。

```
public override void FunctionA()
{
    base.FunctionA();
    //"Parent Function A Says Hello."
}
```

这将在 Console 面板中输出预期的 "Parent Says Hello."。要让 ChildClass 接管 FunctionA() 并创建其自身版本的函数，请省略 base FunctionA()，则父版本 FunctionA() 的内容将被跳过。因此，当 InheritanceAgain 脚本的 Start() 函数调用 ParentClass 的 ParentFunction() 时，将调用 ParentClass 版本的 FunctionA() 并打印 "Parent Function A Says Hello."。当 ChildClass 的 ChildFunction() 调用 ParentFunction() 时，将调用被重写的 FunctionA()，但不会调用新的 FunctionB()。

## 6.13.2 类继承

我们已经了解过函数如何从类的父版本继承一些成员。为了看看这是如何工作的，让我们为一些新的怪物调查一些嵌套类。

```
class BaseMonsterClass
{
    public int HitPoints;
}
class ZombieClass : BaseMonsterClass
{
    public int BrainsEaten;
}
class VampireClass : BaseMonsterClass
{
    public int BloodSucked;
}
```

在 InheritanceAgain 脚本中，我们添加了 BaseMonsterClass、ZombieClass 和 VampireClass。ZombieClass 和 VampireClass 后面都跟有：BaseMonsterClass，以指示它们都从 BaseMonsterClass 继承函数和字段。

### 6.13.2.1 共享公共属性

继承的整个要点在于能够创建一个通用的对象类，子对象可以从中继承相同的属性。如果游戏中的所有角色都将共享一个受伤系统，那么它们都应该使用同一套系统。游戏使用“mechanics”作为游戏规则的统称。常用于类似“this game’s mechanics are fun.”的表达。恢复生命值、受到伤害以及与对象交互，都应添加到所谓的基类中。

考虑为可破坏对象和怪物等事物构建基类。基类允许游戏中的大量对象拥有像生命值这样明显的共享属性，并共享玩家与它们交互的能力。砸开一扇门和消灭一个僵尸不应该需要不同的代码来完成同一件事。

通过向 BaseMonsterClass 添加 public int HitPoints，我们为 Zombie 和 Vampire 都提供了一个 HitPoints 变量。这就是我们需要使用继承的主要优势。共享公共属性的对象应该能够共享该数据。我们需要将其设为 public，以便在使用类时，可以从类外部访问 HitPoints 变量。为了演示，我们需要为僵尸和吸血鬼分别创建一些实例。

```
ZombieClass zombie = new ZombieClass();
VampireClass vampire = new VampireClass();
zombie.HitPoints = 10;
vampire.HitPoints = 10;
/* Assignment of HitPoints = 10
 * every time might be redundant.
 */
```

现在吸血鬼和僵尸都有了 HitPoints。在 Start() 函数中，我们将创建一个新的 Zombie 和一个新的 Vampire。然后，我们将使用标识符并添加 .HitPoints = 10; 来为它们赋予初始 HitPoints。

但是，如果我们添加一个构造函数，可以将 HitPoints = 10; 放入 Monster 的构造函数中。顺便提一下，通过添加一个胶囊体来扩展 Monster 的外观。我们还会让他在创建时自我介绍。

```
public int HitPoints;
public GameObject gameObject;
public BaseMonsterClass()
{
    HitPoints = 10;
    gameObject = GameObject.CreatePrimitive(PrimitiveType.Capsule);
    Debug.Log("A New Monster Rises!");
}
```

为了使用 HitPoints 变量，我们将创建一个处理对 Monster 造成的伤害的函数。添加一个名为 TakeDamage 且返回 int 的新公共函数将是一个很好的开始。

```
public virtual int TakeDamage(int damage)
{
    return HitPoints - damage;
}
```

在 TakeDamage() 的参数列表中是 (int damage)，它将返回 HitPoints - damage，以让我们知道怪物受到伤害后还剩多少 HitPoints。现在 Zombie 和 Vampire 都可以受到伤害了。为了允许 Zombie 和 Vampire 重用该函数并重写其行为，我们在 public 关键字后添加 virtual。

```
class VampireClass : BaseMonsterClass
{
    public int BloodSucked;
    public override int TakeDamage(int damage)
    {
        return HitPoints - (damage / 2);
    }
}
```

也许我们决定吸血鬼比僵尸更耐打，我们将让吸血鬼只承受一半伤害。使用 public override 告诉函数接管 Monster.TakeDamage() 函数的原始用途。这使我们可以在僵尸和吸血鬼上重用相同的函数调用。对于 Zombie，我们将通过使用 return base.TakeDamage(damage); 来返回 Monster.TakeDamage() 函数的默认结果。请记住，关键字 base 允许我们引用代码的原始实现。Zombie 中出现的代码如下：

```
public override int TakeDamage(int damage)
{
    return base.TakeDamage(damage);
}
```

在 Start() 函数中，我们将对 zombie 和 vampire 进行以下使用。以下代码将产生 5 和 8：

```
Debug.Log(zombie.TakeDamage(5));
Debug.Log(vampire.TakeDamage(5));
```

这看起来很有用，不过请记住，我们处理的是 int 值而不是 float。当我们用 int 进行除法运算，例如 5 除以 2 时，得到 3 而不是 2.5。构建新对象时，目标是尽可能重用代码。同样，如果我们不需要做任何更改，可以完全不在 Zombie 中包含 TakeDamage()。

然而，有时不清楚发生了什么，在对两个怪物造成伤害时可能会变得不那么明显。但归根结底，由你来决定如何设置从基础怪物类继承的任何函数。

这应该能作为一个公平的示例，说明对象和类是以这种方式创建的。当函数和变量在类中分离时，它们允许你为非常特定的目的进行模块化。在设计类时，牢记面向对象概念很重要。

## 6.13.3 对象

更改先前实现的函数的行为是面向对象编程（OOP）的基础。Unity 3D 中所有类继承的基类是 object。.NET Framework 将 object 作为创建任何其他类的基础。这使得每个新对象都有共同的基础来相互通信。

![](img/c2d973d966e3bd0374c67db0671bafd0_383_0.png)

在 Visual Studio 中，解决方案资源管理器面板是默认布局中的常见组件。从此处可以从解决方案中的每个文件创建类图。选择“View Class Diagram”将显示一个视图，允许你以更可视化的方式进一步编辑工作。

![](img/c2d973d966e3bd0374c67db0671bafd0_383_1.png)





已有许多尝试来构建更具可视化的代码系统。查看 InheritanceAgain.cs 类的类图，你会得到类似下面的视图：单击每个框右上角的图标可展开对象并显示其内容。使用此视图，你可以添加新功能，即方法、属性、字段、事件、构造函数、析构函数和常量。此外，在“类详细信息”面板中，你可以为每个添加的功能添加类型、参数等。这是一个有趣的功能，可能有助于为你的下一个游戏功能快速构建一个有用的起点。

![](img/c2d973d966e3bd0374c67db0671bafd0_384_0.png)

除了此视图外，你还需要关注 View→Class View CTRL+Shift+C 中找到的“类视图”。这将允许你展开每个类以查看对象继承的基类型。

![](img/c2d973d966e3bd0374c67db0671bafd0_384_1.png)

从此处，你可以双击 InheritanceAgain 所基于的最底层类。将打开以下 Object Browser 视图，以揭示 System 的 public class Object 成员。

![](img/c2d973d966e3bd0374c67db0671bafd0_385_0.png)

Object 揭示了每个继承自它的类都可用的几个函数。每当我们在 Unity 3D 的 Debug.Log() 函数中使用非字符串值时，都会使用 ToString() 函数。在 ZombieClass 中，我们可以为 ToString() 添加一个带自定义值的重写。

```
public override string ToString()
{
    return "I'm a Zombie!";
}
```

使用重写后，我们可以在 Unity 编辑器的控制台面板中看到以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_385_1.png)

在你自己的项目中，你可能希望向 ToString() 重写添加更多有用信息，但这可以作为一个起点。

查找已使用的函数并将其更新以适应我们当前的类是很有用的。object 类是带有 ToString() 创建的，它为 C# 中的每个对象提供某种 ToString() 行为。这也意味着，我们可以为几乎创建的任何类重写 ToString()。

## 6.13.4 我们学到了什么

到此为止，我们已经掌握了大量基础知识。我们可以编写类，并了解继承的基本工作原理。这一点很重要，因为我们将越来越多地使用继承的属性和方法。我们使用 if 和 switch 学习了一些流程控制系统，这些是不可或缺的语句。

我们已经创建了几个类，但尚未真正将类用作对象。在第 7 章和第 8 章中，我们将学习 OOP 的核心内容。

## 6.14 再谈类型转换

类型转换是将一种数据类型转换为另一种数据类型的过程。要跟进，请打开第 6 章 Unity 项目的 CastingAgain_Scene，并在场景中的 CastingAgain 游戏对象上打开 CastingAgain 脚本。当程序员使用 *整数类型* 一词时，他们指的是可以编号的事物。

```
enum SimpleEnums
{
    FirstValue,
    SecondValue,
    ThirdValue
}
```

```
void Start()
{
    SimpleEnums simpleEnum = SimpleEnums.SecondValue;
    int convertedEnum = simpleEnum as int;
}
```

如我们所见，我们编写了一个带有三个选项的枚举。使用 simpleEnums.SecondValue，我们尝试将其更改为 int。

当我们尝试将 simpleEnum 转换为 int 时，我们会得到一个错误！

![](img/c2d973d966e3bd0374c67db0671bafd0_386_0.png)

as 运算符不能用于此，因为 int 实际上不是枚举。因此，这里会出现冲突。我们试图将枚举当作已经是 int 来使用，但实际上并非如此。有一种方法可以在不同类型之间进行转换。

```
void Start()
{
    SimpleEnums simpleEnum = SimpleEnums.SecondValue;
    int convertedEnum = (int)simpleEnum;
    Debug.Log("convertedEnum: " + convertedEnum);
    // convertedEnum: 1
}
```

行 int convertedEnum = (int)simpleEnum; 使用显式转换 (int) 将 SimpleEnums 值转换为 int 值。这并不总是可行的，但在定义了显式转换的某些情况下，这将起作用。显式转换要求目标类型已被预期。当程序员创建新数据类型时，他们可能期望转换为另一种类型。在此例中，从 enum 到 int，C# 开发人员创建了一个定义以启用显式类型转换。因此得名：显式类型转换运算符。

那么，当我们运行游戏时，为什么控制台中会出现 "convertedEnum: 1" 呢？请记住，C# 中的列表编号从 0 开始，因此列表中的第二项将索引为 1。当然，并非所有显式转换都有效。例如，你不能将 Monster GameObject 转换为 float 值。僵尸不只是数字！

### 6.14.1 (<Type>) 与 “as” 的对比

我们开始看到类型转换方法之间的区别。(<Type>) 转换和 as 转换之间的区别，在你试图获得程序员工作的面试过程中可能会被提及。

我们还应该注意，当我们使用 float f = 1; 时，也会发生一些转换，其中 1 是 int 值，但它会被无条件接受到 float 中。这是一种隐式转换，或者更确切地说，这是一种无需任何显式转换操作即可接受的转换。这也适用于 double d = 1.0f;，其中 1.0f 是 float 值，d 是 double。

我们可以使用的两种不同方法称为前缀转换和 as 转换。前缀转换就是 (int) 语法所指的内容；这也被称为显式转换运算符。as 运算符的工作方式与显式转换运算符略有不同。

```
class Humanoid
{
}
```

```
class Zombie : Humanoid
{
}
```

```
class Person : Humanoid
{
}
```

这里有三个类：Humanoid、Zombie 和 Person。Zombie 和 Person 继承自 Humanoid 类。只有当我们开始深入处理类型转换结果时，发现 as 和 (Type) 之间的差异才具有重要意义。

```
void CastingHumanoids()
{
    Humanoid h = new Humanoid();
    Zombie z = h as Zombie;
    Debug.Log(z);
    //"Null"
}
```

在 CastingAgain 脚本中，Start() 函数调用 CastingHumanoids()，我们在其中使用 as 转换方法执行上述转换。一个新的 Humanoid h 实例化一个标识为 h 的新 Humanoid 类型对象。然后，一个标识为 z 的 Zombie 被分配为 h as Zombie。这假设 Humanoid 是可转换为 Zombie 类型的。当我们使用 Debug.Log(z) 时，我们得到 Null。

![](img/c2d973d966e3bd0374c67db0671bafd0_387_0.png)

将此结果与以下显式转换运算符进行比较。如果我们使用如下示例代码中的前缀系统：

```
Zombie x = (Zombie)h;
Debug.Log(x);
```

我们得到不同的结果，这次是一个错误：

```
InvalidCastException: Cannot cast from source type to destination type.
CastingAgain.CastingHumanoids () (at Assets/CastingAgain.cs:74)
```

这告诉我们，类型 Humanoid 无法转换为类型 Zombie。在 Person 和 Zombie 之间转换时也是如此。要创建显式转换，我们需要实现一个函数以允许转换工作。

```
Person p = new Person();
Zombie zombieFromPerson = p as Zombie;
```

与之前一样，我们得到类似的错误。

```
Assets/CastingAgain.cs(79,23): error CS0039: Cannot convert type 'CastingAgain.Person' to 'CastingAgain.Zombie' via a built-in conversion
```

错误的最后一部分指示了一些内置转换。我们需要添加一些代码行，以允许我们在 Zombie 和 Person 之间构建转换。

你可以想象，在玩僵尸游戏时这种情况会发生很多次。C# 正在尝试对数据进行更改，使其符合我们要求转换的类型。在某些情况下，as 运算符比前缀运算符更合适。Null 比错误更容易处理。只有在类型不兼容且无法进行转换时，这种转换才有意义。

我们可以在 int 和 float 之间进行转换，除了丢失小数点后的数字外，没有问题。C# 中有可用的转换，但尚未努力将 Humanoid 转换为 Zombie。应该提供一种方法来实现这一点。内置数据类型的转换工作已经编写完成。Person 和 Zombie 之间的转换工作尚未完成，因此我们将执行此操作。

### 6.14.2 用户定义的类型转换

继续，观察 CastableHumanoid 的代码，它具有一些 HitPoints。

```
class CastableHumanoid
{
    public int HitPoints;
}
```

这样，我们可以为 Person 和 Zombie 之间的转换提供一些重要意义。在本示例中，假设僵尸使用负命中点，而人类使用正命中点。得益于继承，我们可以安全地假设，当 Person 和 Zombie 派生自 CastableHumanoid 类时，两者都将具有 HitPoints 属性。

现在，我们将在 CastablePerson 中创建一个新函数，以便将他转换为 CastableZombie。





```
class CastablePerson : CastableHumanoid
{
    static public implicit operator CastableZombie(CastablePerson person)
    {
        CastableZombie castable = new CastableZombie();
        castable.HitPoints = person.HitPoints * -1;
        return castable;
    }
}
```

由此可见，我们需要添加几个新关键字。关键字 `implicit` 和 `operator` 协同工作，允许我们在处理 `CastablePerson` 类型对象时使用 `CastableZombie` 强制转换。现在我们可以检查如果将 Person 视为 Zombie 类型对象，其生命值是多少。

```
void CastingCastableHumanoids()
{
    CastablePerson p = new CastablePerson();
    p.HitPoints = 10;
    CastableZombie z = p as CastablePerson;
    Debug.Log("Cast Zombie: " + z.HitPoints);
    //"Cast Zombie: -10"
}
```

通过 `implicit` 关键字，我们可以非常方便地将僵尸 `z` 分配给 Person 类型。我们还可以执行非常简单的操作，如下面的代码示例所示：

```
CastableZombie personZombie = new CastablePerson();
Debug.Log(personZombie);
```

这会自动为 `personZombie` 分配一个新的 `CastablePerson()`，并在赋值时隐式转换为 `CastableZombie`。同样，我们可以使用前缀转换，并通过运算符获得相同的结果。

```
CastablePerson p = new CastablePerson();
p.HitPoints = 10;
CastableZombie z = (CastableZombie)p;
Debug.Log(z + " " + z.HitPoints);
// CastAgain+CastableZombie -10
```

如果你想获取场景中所有生物（僵尸、吸血鬼、木乃伊和人类）的平均生命值，你需要遍历单一数据类型。获取场景中的所有 GameObject，然后将每个组件转换为人型生物。场景中的每个僵尸、吸血鬼、木乃伊和人类都会对应一个人型生物。如果无法转换为人型生物，你将得到一个 null 对象。可以忽略并跳过 null 对象。剩下要做的就是计算平均生命值。

### 6.14.3 隐式与显式类型转换

如果转换可能导致数据丢失，则使用显式转换。隐式转换假设在一种类型转换为另一种类型时不会丢失数据。显式意味着你理解转换不会完美。

例如，如果僵尸具有再生能力，那么当你通过显式类型转换将僵尸转换为人型生物时，该功能将丢失。你可以将人型生物转换为僵尸，因为假设人型生物的所有属性在僵尸中仍然存在。请考虑以下内容：

```
CastableHumanoid[] humanoids = new CastableHumanoid[]
{
    new CastableZombie(),
    new CastablePerson(),
    new CastableHumanoid(),
    new CastableZombie(),
    new CastablePerson()
};
```

```
foreach (CastableHumanoid humanoid in humanoids)
{
    Debug.Log(humanoid + " is a humanoid");
}
```

一个人型生物数组中填充了僵尸、人型生物和人类。这些每一个确实都是 CastableHumanoid 类型。它们都共享 CastableHumanoid 的相同属性。向僵尸添加 `public bool isZombie;` 使 CastableZombie 与 CastablePerson 有所不同。

```
class CastableZombie : CastableHumanoid
{
    public bool isZombie;
    static public implicit operator CastablePerson(CastableZombie zombie)
    {
        CastablePerson castable = new CastablePerson();
        castable.HitPoints = 1;
        // imply you’ve revived someone
        // and they’re barely alive.
        return castable;
    }
}
```

派生类中出现而基类中没有的变量是新数据。CastableHumanoid 不具备此添加内容。因此，如果你尝试从 CastableHumanoid 类型访问 CastableZombie 的 isZombie 布尔值，将会报错：

```
foreach (CastableHumanoid humanoid in humanoids)
{
    Debug.Log(humanoid + " is a humanoid");
    Debug.Log("humanoid has: " + humanoid.HitPoints + "HP");
    if (humanoid.isZombie)//variable could not be found!
    {
        Debug.Log("humanoid is a zombie?");
    }
}
```

变量 `isZombie` 在 `CastableHumanoid` 中找不到。在基类和派生类之间上下转换的过程称为向上转换和向下转换。精美的类图可以揭示，`CastablePerson` 和 `CastableZombie` 都可以“向上转换”为 `CastableHuman`，而 `CastableHuman` 可以“向下转换”为 `CastablePerson` 或 `CastableZombie`。

![](img/c2d973d966e3bd0374c67db0671bafd0_391_0.png)

在将 int 转换为 float 时，也可以看到这种向上转换和向下转换。int 值 1 与 float 值 1.0 相同，隐式转换推断没有任何东西丢失。在某些边缘情况下，可能会丢失数据，因此隐式转换并不完美，尽管它们通常很可靠。

这一切也正好是所谓“多态性”的效果；这是一个编程术语，涵盖了类型之间转换和类型转换的主题。单词“Poly”的词根是希腊语，意为“许多”，第二个词根是“morph”或“shape”。

### 6.14.4 我们学到了什么

使用显式和隐式类型转换需要一些思考。在处理大量不同类型时，我们需要牢记通过类型转换试图完成什么。在许多情况下，我们应该避免不必要的转换操作。

如果数据需要在不同类之间共享，最好创建一个父类或基类，让子类继承。与其要求在人类和僵尸之间进行特定转换，不如在两者之间实例化一个新版本，而不使用转换。

大多数转换应仅在特定数据类型之间进行。还应注意，结构体之间允许转换。

```
struct A
{
    public static explicit operator B(A a)
    {
        return new B();
    }
}
```

```
struct B
{
    static public explicit operator A(B b)
    {
        return new A();
    }
}
```

在这里，我们可以从 a 到 b 进行显式转换，然后再转换回来。虽然这里没有实际发生什么，结构体与类有些不同，但提供了许多相同的功能。定义显式转换运算符是类和结构体之间共享的能力之一。

## 6.15 使用向量

向量数学是一些高中数学课程教授的内容。不用担心，不需要你记得太多。在 C# 中，使用 Unity 3D 库可以轻松计算向量数学，因为向量数学常用于视频游戏中移动对象。

在 Unity 3D 中，向量的加法、减法和乘法都很简单。本节将使用 Vector3() 对象来查看 Unity 3D 中向量数学有多简单。

我们一直在继承的 MonoBehaviour 类中还添加了许多工具。我们一直在使用的预构建类中只添加了 Start() 和 Update()，但还有许多我们尚未看到的工具。

### 6.15.1 向量是对象

从 Chapter6 Unity 项目中 WorkingWithVectors.Scene 中同名游戏对象附加的 WorkingWithVectors 脚本开始。在同一章节 6 项目的第 6.5 节“数组回顾”中，我们处理了一个 Monster: MonoBehaviour，其中制作了一些简单的浮动立方体。

```
public int numMonsters;
//Use this for initialization
void Start()
{
    for (int i = 0; i < numMonsters; i++)
    {
        GameObject sphere = GameObject.CreatePrimitive(PrimitiveType.Sphere);
        sphere.AddComponent<Monster>();
        Vector3 pos = new Vector3()
        {
            x = Random.Range(-10, 10),
            z = Random.Range(-10, 10)
        };
        sphere.transform.position = pos;
    }
}
```

Random.Range() 是一个新函数。Random 是位于 UnityEngine 命名空间中的类。我们使用它来获取 -10 到 10 之间的数字。两个参数由逗号分隔。第一个参数是最小值，第二个参数是我们想要的最大值。然后 Random 将 x 和 z 设置为这两个值之间的数字。





![](img/c2d973d966e3bd0374c67db0671bafd0_393_0.png)

假设 NumMonsters 设置为 10 左右，运行游戏，MonsterGenerator 会在 x 和 z 方向随机放置一片球形怪物。作为替代方案，我们本可以使用 Start() 函数将定位信息放在怪物自身内部。

## 6.15.2 单步执行 MonsterGenerator

我们在第 4.12.9 节中介绍了断点，但这里是回顾如何使用断点来查看代码运行情况的好时机。为什么每个怪物都出现在不同的位置？让我们在“for”语句内的第一行附近添加一个断点。

```
GameObject sphere = GameObject.CreatePrimitive(PrimitiveType.Sp
sphere.AddComponent<
Vector3 pos = ne
x = Random.Ran
z = Random.Ran
};
sphere.transform
```

- 快速操作和重构... Ctrl+.
- 重命名... Ctrl+R, Ctrl+R
- 删除和排序 using 语句 Ctrl+R, Ctrl+G
- 查看定义 Alt+F12
- 转到定义 F12
- 转到实现 Ctrl+F12
- 查找所有引用 Shift+F12
- 查看调用层次结构 Ctrl+K, Ctrl+T
- 创建单元测试
- 断点 >
- 运行到光标处 Ctrl+F10
- 在交互窗口中执行 Ctrl+E, Ctrl+E
- 代码片段 >

这里，我在添加 Monster 组件的那一行上设置了断点。按下运行按钮，并将 Visual Studio 附加到 Unity 3D。

![](img/c2d973d966e3bd0374c67db0671bafd0_394_0.png)

在 MonoDevelop 中，选择“运行”→“开始调试”，然后在弹出的面板中选择 Unity 3D。返回 Unity 3D 编辑器并按下播放按钮。你可能会发现 Unity 3D 中没有太多动静，这意味着 MonoDevelop 已经获取了 Unity 3D 的线程，并在断点处将其保持住。

开始单步执行代码。按下键盘上的 F10 键，箭头将逐行通过“for”语句。按下一次后，你会注意到高亮行开始在你的代码上移动。同时注意，在代码下方打开的调用堆栈和局部变量窗口中填充了数据。

单击单词“sphere”。该单词的每个实例都会被高亮显示，并打开一个新对话框，显示新 sphere 对象的详细信息。将光标悬停在“sphere”上方，以调出包含 sphere 对象信息的弹出窗口。

```
for (int i = 0; i < numMonsters; i++)
{
    GameObject sphere = GameObject.CreatePrimitive(PrimitiveType.Sphere);
    sphere.AddComponent<Monster>();
    Vector3 pos = new Vector3
    {
        x = Random.Range(-10, 10),
        y = Random.Range(-10, 10),
        z = Random.Range(-10, 10)
    };
    sphere.transform.position = pos;
}
```

再次单步执行，我们将获得名为 pos 的新 Vector3 的详细信息，我将其用作“position”的缩写。按 F10 单步执行一次，移动到下一行。

![](img/c2d973d966e3bd0374c67db0671bafd0_394_1.png)

重要的是要理解，数据并不是在创建它的那一行上就被填充的。只有在使用 F10 再单步执行一行后，数据才会被填充。

![](img/c2d973d966e3bd0374c67db0671bafd0_394_2.png)

再单步执行几次，并允许创建几个怪物。在每次迭代中，pos 的值都会变为不同的值。

![](img/c2d973d966e3bd0374c67db0671bafd0_395_0.png)

继续按 F10，你将能够跟踪代码的执行流程，因为每一行都会再次高亮。每次执行该行时，来自 Random.Range() 函数的值都会不同。因此，代码会在 MonsterGenerator() 周围散布怪物。Unity 和 Visual Studio 相当紧密地绑定在一起。Unity 陷入调试模式，而 Visual Studio 正在保持对 Unity 活动的控制。要释放 Unity，脱离 Visual Studio 的控制，请按下“停止调试”按钮。

![](img/c2d973d966e3bd0374c67db0671bafd0_395_1.png)

这将使 Unity 从 Visual Studio 的调试器中释放出来，两个应用程序将再次独立运行。将 Visual Studio 连接到 Unity 可以让你在游戏运行时彻底检查代码是如何更新的，这是一个查找 bug 并确定其来源的强大工具。

设置对象初始位置的选项取决于程序员。由你来决定在何处设置新对象的位置。这种灵活性让你可以决定代码如何以及何时执行。

## 6.15.3 Gizmos

单步执行代码对理解代码如何执行大有帮助，但可视化事物的移动过程可能更有帮助。正因如此，Unity 3D 为我们提供了大量工具来实现这一目标。

Unity 3D 将其辅助对象称为“Gizmos”。可视化数据是通过使用 Gizmos 在场景中绘制线条和形状来实现的。在其他游戏引擎中，这可能被称为 DrawDebugLine 或 DrawDebugBox。在 Unity 3D 中，工程师添加了 Gizmos 类。该类的成员包括 DrawLine 和 DrawBox。

可以通过代码构建彩色线条、盒子、球体和其他对象。如果我们想从怪物绘制一条线到目标，可以在两者之间使用一条线，这样我们知道怪物可以“看到”它的下一顿饭。在脑海中可视化向量在做什么是很困难的。让 Unity 3D 在场景中显示它们，使向量数学更容易理解。

### 6.15.3.1 基本示例

在 Working With Vectors_Scene 中打开附加到同名游戏对象上的 Gizmo 脚本，查看需要两个参数或引数的 DrawLine() 函数。第一个参数是起始向量，后跟结束向量。在 Gizmo 脚本中，OnDrawGizmos() 位于 Start() 和 Update() 函数之后。OnDrawGizmos() 可以放在 Start() 或 Update() 函数之前或之后，但为了保持条理，我们将在预构造函数之后添加它。

```
public class Gizmos : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
    }

    // Update is called once per frame
    void Update()
    {
    }

    private void OnDrawGizmos()
    {
    }
}
```

为了了解发生了什么，请使用“游戏对象”→“创建其他”→“球体”菜单创建一个新的 Sphere 游戏对象，然后在 Inspector 面板中添加 Gizmos.cs 组件。要绘制 Gizmo，我们需要选择要使用的 Gizmo。

![](img/c2d973d966e3bd0374c67db0671bafd0_396_0.png)

当我们以“Gizmos.”开头时，会看到一个可以尝试的相当长的列表。多亏了 MonoDevelop，很容易弄清楚这些是如何使用的。每个函数都有相当明确的线索，说明使用了什么数据类型以及它们的用途。

```
void Gizmos.DrawCube(Vector3 center, Vector3 size)
Draw a solid box with center and size.
```

从“DrawCube”开始，系统会提示输入一个用于立方体中心的 Vector3 和另一个用于立方体大小的 Vector3。要在 Gizmos 中实现 DrawCube 成员函数，请输入以下参数：

![](img/c2d973d966e3bd0374c67db0671bafd0_397_0.png)

Gizmo 将以 Vector3.zero（即场景原点）作为中心点进行绘制，大小为 Vector3 (1, 2, 3)，使对象宽 1 个单位、高 2 个单位、深 3 个单位。Gizmo 很有趣，因为它们代表了一些非常有用的调试工具。Gizmo 不会在游戏中绘制，它们仅在编辑器的场景视图中可见。

### 6.15.3.2 DrawRay

其他一些 Gizmo 函数需要我们尚未遇到的数据类型，例如矩形和射线。稍加探测，我们就能弄清楚它们的工作原理。让我们从 DrawRay 开始。我们会看到（Ray ray 作为其参数。我们可以从一个新的 Ray 开始（我们将获得一个 Vector3 原点和一个 Vector3 方向））。

```
Ray ray = new Ray();
ray.origin = Vector3.zero;
ray.direction = Vector3.up;
Gizmos.DrawRay(ray);
```



这段代码将生成一条从原点开始并沿 y 轴单位方向向上指向的简单白线。射线是有用的工具，可显示对象的方向或移动角度。等我们更熟悉 Gizmos 的用法后，会深入探讨。假设应用了脚本的对象是场景原点处的立方体，你将看到类似下图的效果：

![](img/c2d973d966e3bd0374c67db0671bafd0_398_0.png)

## 6.15.4 使用 Gizmos

```
Gizmos.DrawLine(transform.position, Vector3.zero);
```

Gizmos.DrawLine() 从 transform.position 到 Vector3.zero 会绘制一条从对象中心到场景原点的线。Gizmos 类的显示只能在 OnDrawGizmos() 函数内正常工作。在 Update() 函数中使用 Gizmos 类不会产生任何结果。

![](img/c2d973d966e3bd0374c67db0671bafd0_398_1.png)

现在我们正在从 Gizmo 游戏对象的中心向世界中心绘制一堆白线。为了利用这一点，我们可以将 Player 类附加到场景中的某个对象上，并让球体向其绘制一条线。

Gizmos 的用途是帮助调试场景，并为游戏设计师提供各种可视化辅助，以帮助设置场景。

## 6.15.5 我们学到了什么

Unity 3D 内置了许多用于执行向量数学函数的工具。了解它们的用法是个好主意。我们会尽可能探索这些工具的各种不同用途，但要全部见识到可能比较困难。

Gizmo 是一个方便的工具，可帮助查看代码试图实现的效果。Gizmos 可以绘制线条、方框和其他形状。你甚至可以将文本打印到 3D 场景中用于调试目的。同样，我们会尽可能多地使用不同的 Gizmos。

此处进行的优化仅限于减少代码行数。这里执行代码的速度并没有实际变化。在某些情况下，添加一两行代码可以加快运行速度。

目前，我们将专注于保持代码清晰易读。稍后，我们将学习一些基本的编程惯用法。编程惯用法是程序员常用的小技巧，可将复杂任务简化为一两行代码。它们有时相当晦涩，但一旦理解，就非常有用。

## 6.16 goto 标签

我们在 4.11.3 节中介绍了几种常用的逻辑控制。这次我们来介绍 goto 关键字。它是一种常被滥用的控制语句，是时候了解一下它的用法了。

goto 关键字允许你在语句中跳转。这种非线性行为是大多数程序员建议在非必要时避免使用 goto 的原因之一。使用过多的 goto 语句会导致代码难以阅读，因为你需要跳来跳去才能跟踪流程。即便如此，如果你遇到 goto，了解它的工作原理仍然很重要，所以让我们继续学习 goto 的工作原理。

goto 语句是 goto 关键字后跟一个标识符，该标识符称为 _标签_。这看起来像 `goto MyLabel;`，它告诉 C# 要跳转到哪个标签，在这里即 `MyLabel;`，它是后跟冒号的标识符。

要跟进学习，请在 Chapter6 Unity 项目中打开 GotoLabels_Scene，然后打开场景中 GotoLabels 游戏对象上的 GotoLabels 脚本。goto 语句应由某种逻辑语句封装。使用 goto 语句很容易陷入循环。这种行为与 `for(;;)` 和 `while (true)` 类似，会使 Unity 3D 陷入无限循环，迫使你从任务管理器中终止进程。

```
StartOver:
    goto StartOver;
```

以这种方式使用标签和 goto 会创建一个无限循环，你需要从任务管理器中终止 Unity 3D。

![](img/c2d973d966e3bd0374c67db0671bafd0_400_0.png)

- 标签最初被忽略。
- 正常执行标签后面可能存在的内容。
- goto 告诉 C# 跳转到 StartOver:。
- 正常执行标签后面可能存在的内容。
- 没有退出条件时，这会无限重复。

语句 `StartOver:` 充当书签。最初，书签对代码的执行方式没有任何影响。标识的标签后面的任何内容都按正常方式执行。当到达 `goto` 时，执行会跳转到书签，并从该点继续执行代码。上述语句在语法上没有问题，只是不太有用。在标签和 `goto` 语句之间，可以通过其他方式控制执行流程。

```csharp
int num = 0;

StartOver:

num++;
if (num > 3)
{
    goto Stop;
}

Debug.Log("Looping: " + num + " times.");
goto StartOver;

Stop:

Debug.Log("Stopped.");
```

这段代码会运行，直到 num 递增到大于 3。然后到达 `goto Stop;`，我们会跳过 `Debug.Log();` 和 `goto StartOver;` 语句，继续执行 `Stop:` 标签后面的内容。Unity 3D 控制台的输出如下。在此示例中，`goto Stop;` 是我们从重复循环中跳出的方式。

![](img/c2d973d966e3bd0374c67db0671bafd0_401_0.png)

这与 `for(int i = 0; i < 3; i++)` 相同；只是有些人可能觉得它稍微难读一些。当然，何时使用 goto 语句由你决定，但确实有一些有用的情况。找到使用 goto 语句的好理由需要经验，能够识别出它何时可能有用。因为它们难以使用和阅读，大多数程序员都尽量避免使用它们。我们在这本书中学习尽可能多的内容，因此也可能会学习它的用法。

## 6.16.1 跳过下方

在非常简单的形式中，goto 标签可以根据条件跳过代码。

```
int num = 0;/* setting this to 1 */
if (num > 0)/* will jump our code */
{
    /*
     * /
    goto FirstLabel; /* from here--> */
} /* /
Debug.Log("Before FirstLabel:"); /* skipped */
FirstLabel: /* */
Debug.Log("After FirstLabel:"); /*--> to here */
```

通过向类中添加 public int num，我们可以选择使用的 goto 标签。如果将 num 设置为 0，则两条打印语句都会执行。如果数字大于 0，则只会执行第二条“After FirstLabel.”打印函数。

在最初介绍 switch 语句时，我们了解了 case 关键字。case 关键字设置条件，语句会跳过直到某个 case 匹配该语句。然后它会执行 case 后面的代码。

switch 和 goto 语句共用冒号 (:) 标记标签。但是，goto 允许你在代码块中的任何位置设置标签，而 switch 语句仅允许在 switch 语句内使用标签。使用 goto 时，它会将软件发送到被指示跳转的标签后面的行。

## 6.16.2 僵尸状态机

在 GoToLabels_Scene 中有一些 ZombieWithStates 游戏对象。这些对象上挂载了 ZombieWithStates 脚本。该脚本有一个名为 MovementStates 的枚举，我们在其中定义了 Idleing、Wandering、Looking、Chasing 和 Feeding。

在这个项目中，我们将创建一个僵尸，它会站立片刻。过一段时间后，僵尸可能决定去寻找食物，或者只是四处游荡后再站立。如果僵尸遇到了食物，它会追逐片刻，然后进食或放弃并回到站立状态。

```csharp
public enum MovementStates
{
    Idleing,
    Wandering,
    Looking,
    Chasing,
    Feeding,
}
```

```csharp
public MovementStates MovementState;
public float StateTimer;
```

标签允许我们将语句分组在单个函数中。其意图是让我们能够快速原型化不同的行为。在状态变更检查后，我们使用 switch 语句将执行跳转到同一函数中稍后的不同标签。这充当一个枢纽，用于确定在函数中跳转到哪里。

```csharp
switch (MovementState)
{
    case MovementStates.Idleing: goto Idle;
    case MovementStates.Wandering: goto Wander;
    case MovementStates.Looking: goto Look;
    case MovementStates.Chasing: goto Chase;
    case MovementStates.Feeding: goto Feed;
}
```

这些标签位于 Update() 函数的底部，等待填充其行为。目前，我们只是添加了一个 Debug.Log() 来更新僵尸所处的状态。

```csharp
Idle:
Debug.Log("Idle");
goto UpdateTimer;

Look:
Debug.Log("Look");
...
goto UpdateTimer;

Wander:
Debug.Log("Wander");
...
goto Look;

Chase:
Debug.Log("Chase");
...
goto UpdateTimer;

Feed:
Debug.Log("Feed");
...
goto UpdateTimer;
```





在每种模式下花费一些时间后，语句会跳转到 UpdateTimer: 标签。在同一函数的 UpdateTimer 标签下，我们检查 StateTimer。一旦游戏时间超过了 StateTimer，我们就会为 StateTimer 选择一个新的时间长度，并选择一个新的 MovementState。

```
UpdateTimer:
if (Time.time > StateTimer)
{
    StateTimer = Time.time + Random.Range(3.0f, 7.0f);
    switch (MovementState)
    {
    case MovementStates.Idleing:
        switch (Random.Range(0, 3))
        {
        case 0:
            MovementState = MovementStates.Idleing;
            break;
        case 1:
            MovementState = MovementStates.Looking;
            break;
        case 2:
            MovementState = MovementStates.Wandering;
            break;
        }
        break;
    case MovementStates.Wandering:
    case MovementStates.Looking:
    case MovementStates.Chasing:
    case MovementStates.Feeding:
        MovementState = MovementStates.Idleing;
        break;
    }
}
// escape from Update()
return;
```

在 UpdateTimer: 标签中，我们决定如果僵尸处于 Idle 状态，那么我们可以选择一个不同的状态，要么继续保持 Idle，要么切换到 Looking，要么切换到 Wandering。这为我们提供了一些行为变化的机会。

游戏运行超过 StateTimer 后，我们返回到 Idle。第一个要检查的标签是 Look: 标签。这是一个基本函数，我们想用它来更新僵尸面向的方向。

要旋转角色，我们创建一个 targetRotation 值。即我们希望角色面向的方向。为了平滑地将角色旋转到 targetRotation，我们调用 RotateTowards()。为了检查 RotateTowards() 是否完成了角色的旋转，我们使用 Quaternion.Angle() 检查角色当前面向与目标之间的角度。一旦角度小于一度的一小部分，我们就选择一个新的 targetRotation 值。

```
// update rotation
transform.rotation = Quaternion.RotateTowards(transform.rotation, targetRotation, 5f);
```

如果我们接着查看 Wander: 标签，会看到僵尸向其前进方向移动。然后代码会跳回 Look: 标签，以继续选择新的观察方向。

```
Wander:
transform.position += transform.forward * 0.01f;
goto Look;
```

通过添加一行代码并跳回 Look: 标签，我们能够快速轻松地添加新的行为层。无需太多努力，我们就能使用简单的 goto 跳转语句添加更多行为层。跳转语句也可以在循环中使用。

如果我们遇到一个人类，僵尸应该追赶他。为了实现这一点，场景中的人类对象上挂载了 HumanWithStates 脚本。HumanWithStates 脚本基于 ZombieWithStates 类。这意味着它也将继承带有追逐和进食行为的 Update() 函数。

## 6.16.3 将 this 作为对自身的引用

可以通过检查类是否为 HumanWithStates，跳出 Update 循环，并提前跳转到 UpdateTimer 标签来跳过此部分。

```
if (this.GetType() == typeof(HumanWithStates))
goto UpdateTimer;
```

上述代码做了两件事，语句的第一部分是 this。GetType() 如果数据是 ZombieWithStates 类型，将返回 ZombieWithStates 类型。然后它将其与 typeof(HumanWithStates) 进行比较。继承的脚本版本是 HumanWithStates，if 语句返回 true，而僵尸则不是。

当为 true 时，goto 会将脚本的执行跳转到 UpdateTimer 标签。僵尸将继续执行跳转语句之后的代码，并继续更新其寻找人类作为猎物的行为。

this 关键字的行为就好像它是所在的类一样。在很多方面，这个关键字是多余的，但它确实作为一种视觉提醒，让程序员知道我们正在检查什么。该语句本可以简单地写成 GetType() == typeof(HumanWithStates)。通过在 GetType() 前使用 this 关键字，我们更清楚地表明我们正在获取哪个对象的类型。

## 6.16.4 仅限僵尸

通过类型检查，我们可以阻止人类访问僵尸动作。为了让僵尸做出僵尸般的行为，我们应该遍历场景，找到人类，并追赶范围内最近的一个。

```
HumanWithStates closestHuman = null;
GameObject[] allGameObjects = GameObject.FindObjectsOfType<GameObject>();
float closest = Mathf.Infinity;
Vector3 direction = Vector3.zero;
foreach (GameObject go in allGameObjects)
{
    HumanWithStates human = go.GetComponent<HumanWithStates>();
    if (human != null)
    {
        float distance = (go.transform.position - transform.position).magnitude;
        //check if it's a zombie
        //if (distance < closest)
        {
            closestHuman = human;
            direction = go.transform.position - transform.position;
            closest = distance;
        }
    }
}
```

在每个 Update() 循环开始时的第一个代码块中，我们用所有 GameObjects 填充一个列表。为了只检查场景中的人类，我们使用 GetComponent<HumanWithStates>() 来检查对象是否挂载了人类脚本。如果对象是人类，那么我们计算到它的距离。

通过存储最近距离，我们可以检查是否有比之前检查过的人类更近的人类。在更新值的过程中，我们会记录到最近人类的最短距离，以及该人类所在的方向。

```
if (closest < 5)
{
    targetRotation = Quaternion.LookRotation(direction, transform.up);
    transform.rotation = Quaternion.RotateTowards(transform.rotation, targetRotation, 5f);
    MovementState = MovementStates.Chasing;
}
```

在僵尸允许访问的代码部分中，我们检查是否有人类在 5 单位范围内。如果有，我们使用存储的方向并更新 targetRotation 以面向该人类。一旦瞄准了人类，我们就切换到 MovementState.Chasing。

一旦我们跳转到 Chase: 标签，我们就检查最近的人类是否在进食范围内。如果不在，我们继续向目标移动。

```
if (closest < 0.25f)
{
    MovementState = MovementStates.Feeding;
}
transform.position += transform.forward * 0.01f;
```

一旦进入进食范围，我们会通过空检查确保有人类可供吃掉。最后，我们替换一个 ZombieWithStates 组件以及角色网格。

```
if (closestHuman != null && closest < 0.25f)
{
    // convert human to zombie
    Transform zombiePrimitive = transform.Find("ZombiePrimitive");
    if (zombiePrimitive == null)
    {
        return;
    }
    Destroy(closestHuman.transform.Find("HumanPrimitive").gameObject);
    GameObject newZombie = GameObject.Instantiate(zombiePrimitive.gameObject);
    newZombie.transform.parent = closestHuman.gameObject.transform;
    newZombie.transform.localPosition = Vector3.zero;
    newZombie.transform.localRotation = Quaternion.identity;
    closestHuman.gameObject.AddComponent<ZombieWithStates>();
    Destroy(closestHuman);
    return;
}
```

## 6.16.5 我们学到了什么

![](img/c2d973d966e3bd0374c67db0671bafd0_406_0.png)

Goto 标签不必繁琐也能有用。作为长 Update() 函数的简单分隔符，只要标签之间的切换机制清晰且集中在一个地方（例如 switch 语句中），它们就能为你工作并保持清晰。

你很容易会主张将所有逻辑都留在 switch 语句中，完全避免使用标签，但这也很容易让 switch 语句变得比必要时更大、更臃肿。归根结底，唯一的区别在于可读性。如果使用标签能让你的代码更易于跟随，那么使用标签是可以的。如果你的 switch 语句开始因不同的 case 而溢出，那么你可能需要尝试 switch 之外的另一种系统，而标签可能是一个不错的选择。

自己动手尝试一下，看看添加不同状态后这段代码会是什么样子。也许当僵尸靠近人类足够近时，那个人类可能会变成僵尸。当一对人类靠近僵尸时，僵尸可能会变成人类。像这样的简单机制可以迅速增加非常不可预测的行为层级，并仅仅通过对代码本身的实验，就演变成一种游戏机制。





## 6.17 关于数组的更多内容

在上一章中，我们通过使用 FindAllObjectsOfType() 函数生成了一个数组。这返回了一个填充了场景中所有内容的数组，包括摄像机和灯光。要遍历数组，我们使用了 foreach() 函数并搜索每个游戏对象是否有人类组件。使用该数组，我们还能够找到离僵尸最近的人类。

数组有几种不同的描述。你的标准数组称为一维数组。前一示例中的游戏对象数组是一个一维数组。其他数组类型包括多维数组和交错数组。数组可以存储任何数据类型；这包括其他数组。

### 6.17.1 长度和计数

声明数组很简单，它使用的运算符与类或函数用于包含其数据的运算符不同。方括号 [ 和 ] 用于告诉编译器你的标识符将用于数组。以下语句声明了一个整数数组：

```csharp
int i;
/* a single int value */
int[] ints;
/* array of ints without any values */
Debug.Log(i + ints[0]);
/* Cannot use i or ints without values */
```

我们可以使用以下表示法动态声明一个 int 数组。使用花括号 { } 来包含分配给 primes 的数组内容。

```csharp
int[] primes = new int[] { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
/*
/*
/* brackets tell lexer to
/* create array for given type
/*
*/
```

数组有几个相关的函数，我们可以配合不同的循环使用。要获取数组中的项目数，我们使用数组的 Length 属性。

#### 6.17.1.1 基本示例

在 MoreOnArrays 场景中，首先将 MoreOnArrays.cs 脚本附加到场景中的 MoreOnArrays 游戏对象上。

```csharp
int[] primes = new int[] { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
int primeLength = primes.Length;
```

在此示例中，我们将 primeLength 赋值为 primes 数组的 Length。稍后我们将看到，这比预先创建固定长度的数组更有用。要在 for 循环中使用此方法，我们使用下面添加到 Start() 函数中的代码片段所示的语法：

```csharp
for (int i = 0; i < primesLength; i++)
{
    Debug.Log(primes[i]);
}
```

此代码为数组中存储的每个数字打印一行。每次 for 循环迭代时，int i 从零索引开始移动到数组中的下一个项目。一旦到达列表末尾，for 循环就会退出。我们也可以使用 while 循环来做同样的事情。

```csharp
int j = 0;
while (j < primesLength)
{
    Debug.Log(primes[j++]);
}
```

这使用 while 语法的简洁性产生了相同的输出，但 while 循环所需的计数器 j 需要位于 while 语句代码块之外。值得考虑的是，出于性能原因，我们为什么要存储 Length 属性。

请考虑，查找数组的 Length 属性可能需要几纳秒。for 循环和 while 循环的每次迭代都需要向数组请求 Length 属性。通过存储 arrayLength，只请求一次 Length 属性，你就节省了几纳秒的计算时间。

```csharp
/*
 *
 *      Length needs to be
 *      requested every loop
 *
 */
for (int i = 0; i < primes.Length; i++)
{
    Debug.Log(primes[i]);
}
```

另一个选项，也是一种略微针对数组定制的选项，是 foreach。

### 6.17.2 Foreach：提醒

在我们的 primes 变量中有一个 int 数组，我们可以使用以下语法打印数组中的每个项目：

```csharp
int[] primes = new int[] { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
foreach (int p in primes)
{
    Debug.Log(p);
}
```

此语法非常简短、简单且易于使用。关键字 in 将 int p 变量分配给给定的 primes 数组中的每个元素。使用 foreach 循环，我们失去了用于跟踪已循环遍历语句次数的计数器。

你使用哪种形式由你决定，但要知道你不止一种选择。当然，你可以使用任何标识符来计算索引；int j 同样可以是 int i 或任何其他有意义的东西。尽管计数惯例是使用 for (int i = 0; i < items; i++) 形式来遍历数组，但在 for 循环的参数列表中初始化的 int i 变量可以用于与我们正在遍历的数组元素相关的各种事情。我们通常需要知道自己在数组中的位置。如果不需要此信息，那么在使用数组时坚持使用 foreach 迭代器会更容易。

我们可以通过使用不同的数据来声明不同长度的数组。每个数组的长度都不同。使用每个数组的 Length 属性，我们可以在不知道每个数组中存储了多少项目的情况下更轻松地打印出每个数组。

```csharp
int[] primes = { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
int[] fibonacci = { 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144 };
int[] powersOfTwo = { 1, 2, 4, 8, 16, 32, 64, 128, 255, 512, 1024 };
```

当然，这些不是完整的数字集，但这不是重点。它们长度不同，我们不需要跟踪每个数组中存储了多少项目来打印它们的内容。

```csharp
int[] primes = { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
int[] fibonacci = { 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144 };
int[] powersOfTwo = { 0, 1, 2, 4, 8, 16, 32, 64, 128, 255, 512, 1024 };
ArrayList numbers = new ArrayList(primes, fibonacci, powersOfTwo);
int numArrays = numbers.Count; /* ArrayList uses .Count, not .Length */
for (int i = 0; i < numArrays; i++)
{
    int[] nums = numbers[i] as int[];
    int items = nums.Length;
    for (int j = 0; j < items; j++)
    {
        Debug.Log(nums[j]);
    }
}
```

在上面的代码片段中，我们添加了三个不同的整数数组。之后，我们声明了一个名为 numbers 的新 ArrayList，其中包含新的 ArrayList { primes, fibonacci, powersOfTwo }。这将三个不同的 int[] 数组填充到新的 ArrayList 中，其中每个 int[] 都有不同的 Length 属性。

ArrayList 与常规数组不同，其 Length 属性称为 Count。因此，要获取 ArrayList 中存储的项目数，我们使用 numbers.Count 而不是 Length。这被赋值给 int numArrays 以供循环使用。

要了解区别，我们可以在论坛上发帖，“如何获取 ArrayList 的大小？”或者，我们可以右键单击 ArrayList 类型，并在弹出的菜单中选择“转到定义 F12”：

![](img/c2d973d966e3bd0374c67db0671bafd0_409_0.png)

这将我们带到类的声明以及 ArrayList 允许我们做的所有事情中。浏览选项，直到找到可用的内容。

```csharp
public virtual int Count
{
    get;
}
```

在程序集浏览器中，我们会找到一个听起来相当可用的 Count 属性。可以使用 ArrayList 类中找到的其他选项做许多不同的事情，因此我们将在下一步对它们进行实验。

记住 Visual Studio 中的“转到定义”功能对于成为自给自足的程序员很重要。如果是深夜，而你早上有期末考试或截止日期，你可能没有足够的时间等待论坛上的回答。

不幸的是，`int[]` 的选项不多，因为这只会带你了解 `int32` 的定义。幸运的是，关于如何在 C# 中处理数组的大多数问题都已经被问过了。但是，有一个 Array 的类定义。可以通过使用程序集浏览器中的搜索字段找到它。

从此处，你可以找到可用于 Array 类型的所有函数和属性。ArrayList 的计数可以用作停止 for 循环的条件。一旦我们有了 ArrayList 的计数，它就用于以下 for 循环中作为停止循环的条件。

```csharp
int numArrays = numbers.Count;
for (int i = 0; i < numArrays; i++)
{
}
```

此代码将允许我们遍历 numbers 列表中存储的每个数组。接下来，我们需要获取存储在列表当前索引处的 `int[]` 数组。这是通过使用 for 循环初始化器的 `int i` 变量和强制转换来完成的。`ArrayList` 将每个项目存储为泛型 `object` 类型。这意味着 `numbers[i]` 处的项目是未声明类型的 `object`。在此情况下，索引处存储的 `object` 是 `int[]` 类型。

```csharp
int[] nums = numbers[i] as int[];
```

将 object 强制转换为 `int[]` 就像 `numbers[i] as int[]` 一样简单。如果没有此强制转换，我们会得到以下错误：

![](img/c2d973d966e3bd0374c67db0671bafd0_410_0.png)

这假设一个对象正在尝试用作 `int[]`，如声明 `int[] nums` 所示，要做到这一点，我们需要使用 `as int[]` 强制转换。一旦 nums 成为 `int[]` 数组，我们就可以将其用作常规数组。这意味着我们可以获取 `nums.Length` 来启动另一个 for 循环。

```csharp
/*  nums assumes the type array of ints
    *
    *
    */
int[] nums = numbers[i] as int[];
int items = nums.Length;
/*
    *
    *   this allows
    *   the use of
    *   .Length
    *
    */
```

此循环将开始下一个循环，打印 nums 整数数组中存储的每个项目。与之前一样，我们使用以下片段：

```csharp
for (int j = 0; j < items; j++)
{
    Debug.Log(nums[j]);
}
```





这段代码位于第一个循环内部。使用它，我们可以获取 numbers 数组列表中每个索引处每个数组的每个项目。这看起来工作量很大，但事实上这一切都是必要的，一旦你习惯了处理数组所涉及的步骤，这就会变得驾轻就熟。

ArrayList 允许你存储任何种类的对象。要存储数组的数组，你需要使用 ArrayList。乍看之下可能正确的做法可能如下所示：

```
int notAvailable = numbers.Length;
```

事实上，这在语法上是正确的，直觉可能会告诉你这没有问题。但是，Array 类在未指定任何类型的情况下并非如此定义。但是，我们可以使用以下内容：

```
object[] obj_numbers = { primes, fibonacci, powersOfTwo };
```

这将每个 int[] 转换为一个对象，numbers 现在是一个对象数组。从效果上讲，我们创建了与之前使用 ArrayList 时相同的东西；只是我们通过在花括号之间输入三个元素来定义了 Numbers 数组的长度。

为了澄清，我们可以同时对 ArrayList 和 int[] 数组使用 foreach 迭代器。

```
object[] obj_numbers = { primes, fibonacci, powersOfTwo };
foreach (int[] nums in obj_numbers)
{
    foreach (int n in nums)
    {
        Debug.Log(n);
    }
}
```

这与之前的版本在 Unity 3D 的 Console 面板中产生相同的输出；只是它短得多。重要的是要认识到第一个 foreach 语句包含 obj_numbers 中的 int[] nums，因为 obj_numbers 数组中的每个元素都是 int[] 数组类型。

## 6.17.3 探索

了解一个类能提供什么需要进行大量测试。例如，我们在 ArrayList 中看到了许多其他我们未使用的函数。我们看到了返回整数值的 Count。当列表在 Assembly Browser 中向我们显示 Count: int 时，这一点已被指明。

不过，了解 ArrayList 中的其他函数是件好事。让我们选择 ToArray(): object[] 函数；这听起来很有用，但它有什么作用？更重要的是，我们如何发现它的作用？这里的步骤是一次测试一个功能。

返回类型表明它给我们一个对象，所以让我们从这里开始。

```
ArrayList numbers = new ArrayList( { primes, fibonacci, powersOfTwo } );
object thing = numbers.ToArray();
Debug.Log("thing is: " + thing);
```

这会向 Console 面板发送以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_411_0.png)

thing 显然是一个 System.Object[]，它被发送到了 Console 输出面板。由此，我们了解到 thing 确实是一个 object[]，或者更确切地说是一个对象数组。我们能用它做什么？让我们将其更改以符合我们观察到的内容。

```
object[] anotherThing = numbers.ToArray() as object[];
Debug.Log("anotherThing Length: " + anotherThing.Length);
```

既然我们知道它是一个数组，让我们通过添加强制转换将其转换为一个合适的数组。现在 thing 返回一个长度。当我们按下 Play 游戏按钮时，Unity 3D 的 Console 面板会收到 3。但这里发生了什么？请记住，之前我们必须使用 numbers.Count 来获取 ArrayList 的大小。现在我们处理的是常规数组，而不是 ArrayList。因此，如果我们需要使用数组而不是 ArrayList，这个函数可能会派上用场！值得知道。

这个小练习很重要：学习任何新语言的一部分是测试你在浏览类函数时发现的代码。Assembly Browser 中列出的任何东西都有其存在的理由。在某个时刻，有人认为该函数是必要的，所以他或她添加了它。

## 6.17.4 综合运用

数组用于存储许多对象并以协调的方式指挥它们。我们之前通过制作一排起伏的立方体来做到这一点。但是，如果我们想要跟踪大量向玩家逼近的怪物呢？

你可能会遇到设计师提出功能请求的情况：一种用来射击僵尸的武器；一台自动操作的枪塔。枪塔有两个功能。首先，它应该只射击最近的僵尸。其次，它只会射击不靠近任何人类的僵尸，以免意外用弹丸击中人类。

该项目始于 Chapter0 Unity Projects 中的 MoreOnArrays _Continued_ 场景。在这个场景中有一个新的 GunTurret 游戏对象。上面挂载了 GunTurretController 和 GunTurretLogic 脚本。我们将关注用于选择目标的逻辑，因此我们将打开 GunTurretLogic 脚本，看看数组在那里是如何使用的。

我们首先需要做的是想出如何找到僵尸和人类。我们将从几个数组开始。

```
GameObject[] allObjects = FindObjectsOfType<GameObject>();
ArrayList zombies = new ArrayList();
ArrayList humans = new ArrayList();
```

这三个数组的排列方式是，我们拥有 allObjects，它查找场景中的所有 GameObject。之后，我们为僵尸设置了一个空的 ArrayList，另一个用于人类。正如你所料，我们需要搜索 allObjects 数组来查找人类和僵尸。

```
foreach (GameObject go in allObjects)
{
	HumanWithStates ahuman = go.GetComponent<HumanWithStates>();
	ZombieWithStates azombie = go.GetComponent<ZombieWithStates>();
	bool isHuman = ahuman != null;
	bool isZombie = azombie != null;
	{
		if (isHuman)
		{
			humans.Add(go);
		}
		if (isZombie)
		{
			zombies.Add(go);
		}
	}
}
```

使用我们的第一段代码，我们将使用检查来查看 allObjects 数组中的游戏对象是否挂载了人类或僵尸组件。要确认组件，请对 !isHuman 和 isZombie 使用空检查。我们以前使用过这种方法来查找特定游戏对象，当时我们有僵尸在搜索人类。但是，我们必须检查它们有何不同，但实际上非常相似。

### 6.17.4.1 断点，观察继承

要观察类继承和强制转换的行为，请添加一个断点。要查看添加到 zombies ArrayList 中的内容，我们需要在填充之后添加一个断点。学习如何使用断点调试代码的重要性很难充分表达。可能会浪费数小时来查找一个通过逐行执行代码就能轻松发现的 bug。

![](img/c2d973d966e3bd0374c67db0671bafd0_413_0.png)

为了观察容易被忽略的内容，我们将在使用僵尸数组列表的位置添加断点。为了让 Visual Studio 中的调试器工作，请在后台运行 Unity，其中场景包含添加了断点的脚本。

![](img/c2d973d966e3bd0374c67db0671bafd0_413_1.png)

单击 Attach to Unity 按钮，等待 Visual Studio 与 Unity 建立连接。片刻之后，Visual Studio 将生成源代码并指示已准备好在编辑器中开始运行场景。在 Unity 编辑器中，按下 Play 按钮之前先按下 Pause 按钮。以暂停状态启动游戏将确保我们捕获场景的第一个更新循环。如果我们没有命中断点，那么 Unity 将等待按下单步执行按钮。

![](img/c2d973d966e3bd0374c67db0671bafd0_413_2.png)

第三个按钮将一次一个更新周期地单步执行 Unity。Visual Studio 的调试器应该能捕获僵尸 ArrayList 的更新。

```
if (isHuman)
{
    humans.Add(go);
    if (isZombie)
    {
        zombies.Add(go);
    }
}
GameObject[] theZombies = new GameObject[zombies.Count];
zombies.CopyTo(theZombies);
foreach (GameObject z in theZombies)
{
    //check distance in zombie to all humans
    foreach (GameObject h in humans)
```

在数组列表中，你会注意到人类被添加了。isZombie 门控必须为真，人类才会被添加到僵尸列表中。HumansWithStates 类继承自 ZombieWithStates，因此从某种意义上说，它们是带有添加或修改功能的僵尸。在人类和僵尸从游戏对象获取组件的语句中，对人类来说两者都为真。从僵尸到人类的强制转换被推断，因此 isZombie 始终为真。

isHuman 强制转换仅在组件是 Human 时才为真，因为它是 Zombie 的演化。如果你使用 object 而不是 ZombieWithStates，那么你会添加场景中的每种类型的组件和对象，变换、灯光、摄像机等。object 类是场景中每个构造的基类。HumansWithStates 类基于 ZombieWithStates，因此 isZombie 门控将人类添加到 zombies ArrayList。因此，在第一次更新后，你会在第一次 Update 中得到一个包含 22 个对象的数组，其中既有人类也有僵尸。

```
if (isHuman)
{
    humans.Add(go);
    continue; // added to skip the zombies.Add(go); statement.
}
```

为了避免这种情况，你可以添加一个 continue; 跳转语句来提前结束循环并跳过 foreach 循环中的任何后续语句。作为替代方案，你也可以使用以下条件将游戏对象添加到 zombies ArrayList。

```
if (isHuman && isZombie)
{
    zombies.Add(go);
}
```

该语句可以读作：如果 isHuman 为假且 isZombie 为真；将 go 添加到僵尸列表中。在调试器中再次运行代码需要重新生成代码。

![](img/c2d973d966e3bd0374c67db0671bafd0_414_0.png)





按下停止调试 (Shift+F5) 以释放断点。修改代码，再次按下附加到 Unity 以检查更改，在 Unity 中按下播放。这一次，而不是所有人类和僵尸，zombies ArrayList 应该仅包含 11 个僵尸对象。Visual Studio 中的 Autos 视图也会显示与断点相关的变量。

```
46      GameObject[] theZombies = new GameObject[zombies.Count];
47      zombies.CopyTo(theZombies);
48      foreach (GameObject z in theZombies)
```

| 名称 | 值 | 类型 |
|---|---|---|
| theZombies | null | UnityEngine.Ga... |
| this | "GunTurret (GunTurretLogic)" | GunTurretLogic |
| zombies | Count = 11 | System.Collectio... |
| [0] | "ZombieWithStates (10) (UnityEngine.GameObject)" | System.Object |
| [1] | "ZombieWithStates (3) (UnityEngine.GameObject)" | System.Object |
| [2] | "ZombieWithStates (UnityEngine.GameObject)" | System.Object |
| [3] | "ZombieWithStates (4) (UnityEngine.GameObject)" | System.Object |
| [4] | "ZombieWithStates (8) (UnityEngine.GameObject)" | System.Object |
| [5] | "ZombieWithStates (6) (UnityEngine.GameObject)" | System.Object |
| [6] | "ZombieWithStates (1) (UnityEngine.GameObject)" | System.Object |
| [7] | "ZombieWithStates (9) (UnityEngine.GameObject)" | System.Object |
| [8] | "ZombieWithStates (2) (UnityEngine.GameObject)" | System.Object |
| [9] | "ZombieWithStates (5) (UnityEngine.GameObject)" | System.Object |
| [10] | "ZombieWithStates (7) (UnityEngine.GameObject)" | System.Object |
| Raw View | Count = 11 | System.Collectio... |

调试会话结束且对结果满意后，您可以选中高亮行，从右键菜单中选择“删除断点”来删除断点。

![](img/c2d973d966e3bd0374c67db0671bafd0_415_0.png)

现在我们有了一个干净的僵尸列表，可以遍历它们并检查每个僵尸与人类的距离。

```
GameObject[] theZombies = new GameObject[zombies.Count];
zombies.CopyTo(theZombies);
foreach (GameObject z in theZombies)
{
    //check distance from zombie to all humans
    foreach (GameObject h in humans)
    {
        float dist = (z.transform.position - h.transform.position).magnitude;
        float tooCloseToZombie = 1.0f;
        if (dist < tooCloseToZombie)
        {
            zombies.Remove(z);
        }
    }
}
```

首先，我们任意决定 1.0f 单位是人类靠近僵尸时被视为过近、从而成为炮塔瞄准有效目标的阈值。语句 dist < tooCloseToZombie 会将僵尸游戏对象从 zombies ArrayList 中移除。使用缩减后的列表，我们再在其中搜索离炮塔最近的僵尸。

使用 ArrayList 可以使用 Remove() 对象方法。对于像 GameObject[] theZombies 这样的固定大小数组，没有 Remove 功能。你可以从固定大小数组中移除一个对象，但空位仍会以 null 形式存在。最后，使用缩减后的 ArrayList，我们能够搜索到离炮塔最近的僵尸。

```
float closestDistance = Mathf.Infinity;
GameObject closestTarget = null;
foreach (GameObject zombie in zombies)
{
    float dist = (zombie.transform.position - transform.position).magnitude;
    if (dist < closestDistance)
    {
        closestDistance = dist;
        closestTarget = zombie;
    }
}
```

找到最近的僵尸后，我们将其分配给 GameObject closestTarget，并将其交给 GunTurretController。

```
if (closestTarget != null)
{
    GunTurretController controller = GetComponent<GunTurretController>();
    controller.ShootAtTarget(closestTarget);
    Debug.DrawLine(closestTarget.transform.position, transform.position, Color.red);
}
```

此处的控制器对象具有一个 ShootAtTarget(GameObject target) 函数，用于执行将炮塔瞄准目标并发射弹丸所需的操作。

![](img/c2d973d966e3bd0374c67db0671bafd0_417_0.png)

在完成设计师要求的功能后，站在人类旁边的僵尸不被瞄准可能似乎很遗憾。也许这应该提请设计师注意。

## 6.17.5 我们学到的内容

我们暂时到此为止，下次再转到另一个主题。数组是编程的基础部分。数据库无非是不同类型数据的复杂数组。主要区别在于，数据库在元素之间具有一些关系连接。没有这种关系数据的数组意味着你需要跟踪不同的关系。

对对象进行排序是通用计算的重要组成部分，许多算法无非是对值进行排序和组织。计算机科学家花费多年时间来加速这些排序过程。在这本书中，我们不一定能花太多时间比较这些不同的排序方法，因为该研究领域已填满了无数卷文本。如果不是因为这种重要性，公司就不会将其整个业务建立在存储、排序和组织数据之上。

你可以想象处理几十种怪物类型；每种都有不同的数据、属性和成员集合，处理起来很快就会变得棘手。有方法可以保持一定的控制；这就是数据结构发挥作用的地方。

## 6.18 out 参数

我们一直认为函数只能返回一个值。从函数中获取多个值的另一种方法是在参数中使用 out 关键字。即使只需要一个返回值，out 关键字也可在大多数情况下使用，尽管其用法与 return 的用法不同。

```
int GetSeven()
{
    return 7;
}
```

上面是一个仅返回 7 的函数。在使用中，你可能会看到类似以下的代码片段：

```
void GettingSeven()
{
    int Seven = GetSeven();
}
```

限制我们的是返回多个值的能力。我们希望能够做到类似 Lua 的事情，如下所示：

```
function ReturnsSevenAndEleven()
    return 7, 11
end
local seven, eleven = ReturnsSevenAndEleven()
```

Lua 有一些巧妙的技巧，比如返回多个值。在 C# 中经过一些额外工作，我们可以模拟各种变通方法，或者像在第 5.7.4 节中看到的元组。这至少说不上优雅，更不用说如果这种做法过于频繁，还会出现性能问题。

```
ArrayList GetSevenEleven()
{
    ArrayList list = new ArrayList();
    list.Add(7);
    list.Add(11);
    list.Add("Eleven");//not an int?
    return list;
}
```

```
void GettingSevenEleven()
{
    ArrayList list = GetSevenEleven();
    int seven = (int)list[0];
    int eleven = (int)list[1];
}
```

从上面的示例中，我们创建了一个名为 GetSevenEleven() 的函数，它返回了一个 7。return 用于提供一种将函数转换为某种值的系统，该值可以是数组，但随后我们就开始失去数组内部包含什么类型的数据。因此，我们会遇到类型安全问题。例如，我们可以将 GetSevenEleven() 中的语句修改为如下所示：

```
ArrayList GetSevenEleven()
{
    ArrayList list = new ArrayList();
    list.Add(7);
    list.Add("Eleven");//not an int?
    return list;
}
```

解析器不会捕获此错误，直到游戏开始运行并调用 GetSevenEleven() 函数，且 int eleven 尝试从数组中获取数据。您将在控制面板中看到以下输出：

> InvalidCastException: Specified cast is not valid.
> OutParameter.GettingSevenEleven() (at Assets/OutParameter.cs:36)

当使用数组处理数字时，这种错误不是我们想要追踪的类型。模糊的错误很少有趣。最好避免使用类上述提到的代码。

元组的优势在于知道传入返回值的参数。但是，元组通常会增加函数签名的复杂性。最终，选择哪种系统的原因在于可读性。out 参数使用起来很顺畅，值进入函数后即可立即使用。元组需要先赋值给一个变量，然后才能使用该变量的成员。

### 6.18.1 基本示例

在 OutParameter 脚本中，参数 seven 在 GetSevenOut() 函数的参数中定义。在函数体中，int 7 被赋值给 seven 参数，然后发送到 out 参数。用于 out 参数的值需要在函数体中创建。传入的值会被忽略，新值会被赋给变量。out 参数是单向的——向外。

```
void GetSevenOut(out int seven)
{
    /*
                                        */
    seven = 7;   /*
    */
    /*
        variable given to seven       */
    /*
        gets assigned 7               */
    */
}
```

使用函数时，您会看到类似以下的内容：

```
int i = 0;/* int i goes in as 0 */
/*
i = 0
*/
GetSevenOut(out i);
/*
i = 7
*/
Debug.Log(i);/* comes out as 7 */
```

在使用 out 关键字之前，需要做几件事。首先，需要创建一个新变量来赋值给函数。然后，要使用该函数，需要将该变量放入参数列表中，并加上相同的 out 关键字。执行函数时，它会查看变量内部的值，并将其新值发送回参数列表。当然，我们可以添加多个 out 值。

```
void GetThreeValuesOut(out int first, out int second, out int third)
{
    /*
    first = 1;/ assigned 1
    */
    /*
    second = 2;/ assigned 2
    */
    /*
    third = 3;/ assigned 3
    */
}



使用多个 out 参数可以让你创建多个值。

```
/* this works with multiple values */
int i, j, k;
/* */
/* */
/* GetThreeValuesOut(out i, out j, out k);
/* */
/* */
/* */
/* Debug.Log("i: " + i + " j: " + j + " k: " + k);*/
```

上述代码在控制台中产生以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_420_0.png)

以这种方式使用函数还可以对传入的值执行许多有用的操作。额外的好处是，该函数可以充当纯函数。这意味着，只要函数内部的任何变量都不依赖于类级别的任何内容，代码就可以很容易地复制粘贴或移动到任何其他类中。

```
void GoingInAndOut(int inValue, out int outValue)
{
/* */
outValue = inValue * 2;
/* */
}/* outValue is set to inValue multiplied by 2 */
```

outValue 可以基于传入的参数。

```
int i = 0;
/* */
GoingInAndOut(6, out i);
/* */
Debug.Log(i);/* comes out as 12 */
```

此示例展示了一个传入参数，在赋值给 outValue 参数之前先乘以 2。out 关键字非常方便，允许编写更整洁的函数。Unity 中的一个简单函数称为 Physics.Raycast() 函数。

```
Ray ray = new Ray(transform.position, transform.forward);
RaycastHit raycastHit;
/* */
if(Physics.Raycast(
/* */
/* conditional statement */
/* if there's anything */
/* actually hit by the ray */
AimPoint.transform.position = raycastHit.point;
Quaternion normal = Quaternion.LookRotation(raycastHit.normal, AimPoint.transform.up);
AimPoint.transform.rotation = normal;
}
```

该函数返回一个布尔值，如果射线检测击中某物则为 true，否则为 false。在场景中，OutParameters 对象指向球体的下方区域。

![](img/c2d973d966e3bd0374c67db0671bafd0_421_0.png)

当我们运行场景时，AimPoint 对象会跳转到射线与物理对象相交于球体上的点。

将 out 参数与元组的工作方式进行比较。可读性并未指明 var abc 中包含哪些值。这些值被掩盖了，你需要将函数放在附近，以便在赋值前读取 abc 变量中隐藏的内容。

```csharp
(int a, int b, int c) GetThreeValuesOut()
{
    return (a: 1, b: 2, c: 3);
}
/*
    var abc = GetThreeValuesOut();
    Debug.Log("a: " + abc.a + " b: " + abc.b + " c: " + abc.c);
*/
```

这绝不应削弱元组的可用性，这只是在选择 out 参数或元组返回值时需要牢记的一点。元组需要从 var 中解箱，而 out 是显式的。

## 6.18.2 简单排序（冒泡排序）

场景中有更多的球体需要处理。怪物和值的列表在决定环境中要做什么时，是任何数据列表的重要组成部分。

![](img/c2d973d966e3bd0374c67db0671bafd0_422_0.png)

在我们的 OutParameter 对象周围，有几个从我们发射射线的球体复制而来的其他游戏对象。我们将创建一个简单的 ArrayList，将场景中的所有对象添加到其中。然后，我们将创建一个新的 GameObject[] 数组，该数组将根据与胶囊体的距离进行排序。

排序算法在计算机编程中有着悠久的历史。关于这个主题已经写了许多论文。然而，我们将使用一个简单的排序算法，将一组游戏对象按从最短距离到最长距离的顺序排列。

我们将从一个简单的系统开始，以获取场景中对象的 ArrayList。

```
GameObject[] allObjects = FindObjectsOfType<GameObject>();
ArrayList sphereList = new ArrayList();
foreach(GameObject go in allObjects)
{
    bool isSphere = go.name.Contains("Sphere");
    if(isSphere)
    {
        sphereList.Add(go);
    }
}
```

allObjects GameObject[] 数组收集场景中的所有 GameObject。然后创建一个名为 sphereList 的 ArrayList，用于存储名称中包含 "sphere" 的任何对象。

在 sphereList 被填充后，将创建一个新的 GameObject[] 数组来存储未排序的 sphereList。

```
/* now we have some objects to sort*/
GameObject[] spheres = new GameObject[sphereList.Count];
/* copy the list to the array */
sphereList.CopyTo(spheres);
```

现在我们准备好通过将目标游戏对象、未排序数组和排序后的数组插入到 SortDistanceFromObject 函数中，根据距离对 sphereList 进行排序了。

```
bool SortDistanceFromObject(GameObject target, GameObject[] unsorted, out GameObject[] sorted)
{
    int len = unsorted.Length;
    for (int i = 0; i < len; i++)
    {
        /* start at the beginning of the array */
        for (int j = 0; j < len - i - 1; j++)
        {
            /* then compare everyone against every other one */
            /* get positions of an object in the array */
            /* and the following one. */
            Vector3 posA = unsorted[j].transform.position;
            Vector3 posB = unsorted[j + 1].transform.position;

            /* get the distance from the target */
            float distA = (posA - target.transform.position).magnitude;
            float distB = (posB - target.transform.position).magnitude;

            /* compare distances */
            if (distA > distB)
            {
                /* if B is further than A then swap them */
                GameObject temp = unsorted[j];
                unsorted[j] = unsorted[j + 1];
                unsorted[j + 1] = temp;
            }
        }
    }
    sorted = unsorted;
    return sorted.Length > 0;
}
```

第一个外层循环 for(int i = 0; i < len; i++) 从未排序列表中的第一个对象开始。内层循环 for(int j = 0; j < len - i - 1; j++) 遍历数组的其余部分。

为了澄清，假设我们有一个包含 4 个项目的数组。外层循环从第 1 个项目开始，然后内层循环将第一个项目与第二个项目进行比较。第二个与第三个，第三个与第四个。外层循环加 1，然后内层循环将第一个与第二个比较，第二个与第三个比较。然后最后一次迭代再次比较第一个和第二个。每次都将较小的值向数组的第一个值交换。

未排序数组现在已排序，因此我们可以将数组分配给 out 参数的 sorted GameObject[] 数组。

```
sorted = unsorted;
return sorted.Length > 0;
```

## 6.18.3 简单排序验证

要测试我们的排序，我们将使用一个 for 循环。数组中每个更高的值将保留一个不同的模型。最远的模型将位于数组的最后，因此在数组中具有最高索引。最近的对象将位于 GameObjectArray[0]，而最远的对象将位于数组的末尾。因此，如果场景中有 10 个对象，最远的对象将位于 GameObjectArray[9]。请记住，数组从 0 开始，而不是 1。

```
/* now send the unsorted array to the function, then get a sorted array out */
if(SortDistanceFromObject(gameObject, spheres, out spheres))
{
    int lineHeight = 1;
    foreach(GameObject go in spheres)
    {
        Vector3 up = new Vector3(){ y = lineHeight++ * 0.5f};
        Debug.DrawRay(go.transform.position, up, Color.red);
    }
}
```

为了帮助可视化对象在数组中的排列方式，我们将根据对象在数组中的位置绘制一条更长的线。第一个项目将有一条短红线，最后一个项目将从游戏对象向上绘制最长的线。

![](img/c2d973d966e3bd0374c67db0671bafd0_424_0.png)

当你在场景中移动 OutParameter 游戏对象时，你会注意到线条的长度会根据与胶囊体的距离而变化。这意味着你可以使用此排序算法，根据对象在数组中的索引来确定哪个对象最近、哪个对象最远。

## 6.18.4 我们学到了什么

我们暂时到此为止；排序是一个非常深入的主题，深入到计算机科学非常混乱的内部。该算法不完整且缺乏任何效率。它有效，但仅限于表面。它之所以能工作，唯一的原因是 Update() 每秒被调用多次。

冒泡排序很慢。对于场景中仅有的少数几个项目，其性能不会妨碍计算机的帧率。但是，如果有更多对象，性能会变差。最常用的排序算法名称如冒泡排序、堆排序或快速排序。这意味着我们查看了数组中的前两个元素，如果其中一个比另一个值更大，我们就交换它们。

对于塔防游戏，或者任何角色需要射击最近目标然后转向下一个最近目标的情况，我们可以使用排序来帮助角色表现出更有趣的行为。也许他可以同时用不同武器攻击多个对象。也许角色可以简单地射击最近的三个对象。编写自己的游戏的好处在于，你可以自由探索这样的行为，但前提是你要了解如何使用你正在编写的代码。

最终，我们被要求保持代码尽可能简单。当无法返回单个值时，out 关键字最适合使用。在只有一个返回值的情况下，sortObjects 的后续版本（直接返回排序后的数组）更具可读性。





## 6.19 ref 参数

ref 关键字（reference 的缩写）处理变量的方式比我们到目前为止经历过的方式稍微不那么直观。这与我们思考变量的方式有关。在通常情况下，我们使用语句 `int x = 1;`，现在当我们使用 `x` 时，可以假设我们正在处理它所存储的值。

使用 `ref` 时的区别在于，当我们开始操作标识符下存储的数据时会显现出来。如果我们使用类似 `x = 1; y = x;` 的语句，我们并不是真正地取 `x` 并将其放入 `y`。实际情况是，`y` 查看 `x` 所持有的值，并将自己的值更改为与 `x` 所存储的值匹配。

```csharp
int x = 1; /* Initial assignment of the value 1 is put into x */
int y = x; /* The value 1 in x is copied into y */
/* y is assigned 1, the value from x */
/* no link to x has been made. */
y = 3; /* y is assigned 3, x is still 1 */
Debug.Log("x: " + x); // "x: 1"
Debug.Log("y: " + y); // "y: 3"
```

在内存中，`y` 存储着一个 `1`，而 `x` 存储着另一个 `1`。但是，函数可以在其参数列表中使用 `ref`。这保持了与原始变量的链接。

这可能看起来难以理解，老实说，确实如此。这个概念需要一段时间才能习惯，这就是为什么有些编程语言比其他语言更难学习的原因。但是，当我们看到代码实际运行时，这个概念会变得更加明显。

### 6.19.1 基本示例

`ref` 关键字在某种程度上类似于 `out` 关键字。在实践中，我们将通过以下示例代码片段了解它们之间的区别。

```csharp
void UseRefManipulateValue()
{
    int x = 3;
    int y = 3;
    /*
    RefManipulateValue(ref x, y);
    Debug.Log("Using RefManipulation x: " + x + " y: " + y);
    // "UsingRefManipulation: x: 4 y: 3"
    */
}
void RefManipulateValue(ref int refValue, int notRefValue)
{
    refValue++;
    notRefValue++;
}
```

上面的代码接收 `x` 的引用，该引用由函数的参数传入。现在传入的参数与 `x` 的内容有直接连接。当执行 `refValue++;` 时，`x` 所持有的值会被递增。原始值的链接被保持。函数完成后，原始 `x` 的值已被修改。

另一方面，`y` 的值在 `RefManipulateValue()` 函数中被当作普通变量处理。`notRefValue++;` 会被执行，但递增不会改变存储在 `y` 中的值。没有 `ref` 关键字，就不会保持与原始变量的链接。

当将 `ref` 和 `out` 放在一起查看时，它们之间的区别会变得明显。使用 `ref` 时，可以假设该值在函数中使用前已经初始化。使用 `out` 关键字时，有必要在函数体内初始化一个值，然后再为 `out` 参数赋值。

```csharp
void UseRefAndOut()
{
    int x = 3;
    int y = 3;
    RefAndOut(ref x, out y);
    Debug.Log("UsingRefAndOut: x: " + x + " y:" + y);
    /* "UsingRefAndOut: x: 4 y: 1" */
}
```

```csharp
void RefAndOut(ref int refValue, out int outValue)
{
    refValue++;
    outValue = 0;
    outValue++;
}
```

要使用 `out` 获得与 `ref` 类似的效果，还需要提供一个 `in` 参数。以下示例显示第一个 `refValue` 被递增，第二个值在函数体中被操作，然后再赋值给 `outValue`。

```csharp
void UseRefAndInAndOut()
{
    int x = 1;
    int y = 1;
    int z = 1;
    RefAndInAndOut(ref x, y, out z);
    Debug.Log("UsingRefAndInAndOut: x: " + x + " y:" + y + " z:" + z );
    /* "UsingRefAndInAndOut: x: 2 y: 1 z: 2" */
}
```

```csharp
void RefAndInAndOut(ref int refValue, int value, out int outValue)
{
    refValue++;
    outValue = value + 1;
}
```

### 6.19.2 代码可移植性副作用

副作用是函数操作不直接在函数作用域内的值所产生的结果。

```csharp
public int publicX;
void IncrementX()
{
    publicX += 1;
}
```

当使用 `IncrementX()` 函数时，类作用域中的 `publicX` 变量会被递增。

```csharp
Debug.Log(publicX); // "0"
IncrementX();
Debug.Log(publicX); // "1"
```

使用这样的函数没有问题。`Increment` 函数仅针对 `publicX` 变量工作这一事实意味着，你确切地知道它被允许做什么，以及它的限制是什么。重用代码可以帮助加速你自己的开发。通常，你会发现一些有助于各种任务的简单技巧。当我们谈论重用代码时，需要考虑函数如何与其输入和输出交互，以考虑可移植性。如果函数依赖于其编写所在的类，那么它的可移植性就会降低。当函数可以独立运行时，它会变得更加实用且更具可移植性。考虑前一章中的 `SortDistanceFromObject` 代码。我们将 `in` 和 `out` 参数替换为 `ref`。这减少了传入参数所需的工作量。

```csharp
bool SortDistanceFromObject(GameObject target, ref GameObject[] sortableObjects)
{
    int len = sortableObjects.Length;
    for (int i = 0; i < len; i++)
    {
        int restlen = len - i - 1;
        /* start at the beginning of the array */
        for (int j = 0; j < restlen; j++)
        {
            /* then compare everyone against every other one */
            /* get positions of an object in the array */
            /* and the following one. */
            Vector3 posA = sortableObjects[j].transform.position;
            Vector3 posB = sortableObjects[j + 1].transform.position;

            /* get the distance of each object from the target */
            float distA = (posA - target.transform.position).magnitude;
            float distB = (posB - target.transform.position).magnitude;

            /* compare distances */
            if (distA > distB)
            {
                /* if B is further than A then swap them */
                GameObject temp = sortableObjects[j];
                sortableObjects[j] = sortableObjects[j + 1];
                sortableObjects[j + 1] = temp;
            }
        }
    }
    return sortableObjects.Length > 0;
}
```

这个版本的可移植性要高得多；你只需要给它一个用于排序距离的 gameObject 和一个要排序的 game object 数组。从一个地方复制粘贴代码比重新输入要容易得多。大多数编程工具甚至都带有内置的代码片段管理工具。Visual Studio 的代码片段管理器位于 Tools→Code Snippets Manager...

![](img/c2d973d966e3bd0374c67db0671bafd0_428_0.png)

### 6.19.3 我们学到了什么

在第 6.18 节中，我们介绍了 `out` 关键字，在这里我们学习了 `ref` 关键字。使用 `out` 关键字传入参数的值没有被初始化为任何值。

```csharp
void OutFunction(out int outValue)
{
    outValue++;
    /* the above doesn't work since *
     * it assumes outValue already  *
     * has a value.                 */
}
```

同样，你无法递增一个没有赋值的 int。

```csharp
int noValue;
noValue++;
/* works the same way, you can't   *
 * increment an int that has no value *
 * assigned yet.                      *
 */
```

由于 int 中没有可递增的值，你无法向无中生有地加 1。尽管如此，你仍然可以给 `outValue` 赋值，并将其传递给传给该参数的变量。当然，前提是类型匹配。

```csharp
void OutFunction(out int outValue)
{
  outValue = 7;
}
void UsingOutFunction()
{
  int localInt;
  /*
   * unassigned int */
  OutFunction(out localInt);
  /*
   * assigned value 7 */
  Debug.Log("localInt: " + localInt);
}
```

另一方面，`ref` 关键字假设传入的数据已经初始化。

```csharp
void RefFunction(ref int refValue)
{
  refValue++;
}
void UsingRefFunction()
{
  int localInt;
  RefFunction(ref localInt);
  Debug.Log("UsingRefFunction: " + localInt);
}
```

如果传给 `ref` 的变量没有值，你会得到使用未赋值局部变量的相同错误。这里的区别在于，错误发生在进入 `RefFunction()` 函数体之前。要使其中任何一个工作，使用的变量在使用前需要有一个值。

```csharp
int localInt = 0;
RefFunction(ref localInt);
Debug.Log("UsingRefFunction: " + localInt);
```

有很多选择，每种都有其用途。了解如何使用不同方法来完成任务很重要。可读、易于理解的代码应始终是目标。

最终，你的技能决定了你自己的代码会有多复杂。你阅读自己代码的能力甚至可能帮助遇到你工作的其他人。你通过代码表达你的想法和方法。不同的编程语言具有不同的表达能力水平。基本上，有些语言更严格，而另一些语言允许执行任何给定任务的不止一种方式。

C# 的表达能力很高，允许你尝试许多不同的方法来做同一件事。有更常用的系统，但绝不应该让你感到局限于常用语法。如果你觉得不太常用的语法更有帮助，就使用它。

## 6.20 数字类型转换

在开始理解类型转换为什么重要以及如何进行之前，我们需要了解更多关于各种不同数据类型及其用法的知识。此时，我们需要更多地将一种数据类型转换为另一种类型。既然我们已经有机会使用各种不同的数据类型，是时候开始学习为什么从一种类型转换为另一种类型是必要的了。





在数组练习中，我们使用了从对象到浮点数的转换，但为什么需要这样做？C# 是一种类型安全的编程语言。这意味着你的代码在编译成机器可读代码之前会检查混合类型。这样做是为了防止代码运行时出现任何错误。在转换相似类型时，我们通常不会看到太多错误。在以下代码示例中，我们演示了为什么不想使用整数来设置对象的位置或旋转。

```
FloatRotationY += Time.deltaTime;
/*
      ^
      |      |
      |      The amount of time that's passed between Updates
      |      slowly increases FloatRotationY
*/
/*
     cast to int
     |
     |
*/
IntRotationY = (int)FloatRotationY;
/*
   [ X.000...000 ]   only the whole digit of float gets carried through
   |              the cast from float to int
   |
   only numbers past the decimal
   are carried over
*/
```

```
IntPointer.transform.localEulerAngles = new Vector3(0, IntRotationY, 0);
FloatPointer.transform.localEulerAngles = new Vector3(0, FloatRotationY, 0);
```

在 TypeCastingNumbers_Scene 中有一个旋转指示游戏对象。控制脚本附加到 TypeCastingNumbers 游戏对象上。白色指针的旋转由一个随 Time.deltaTime 递增的浮点数值控制。红色指针由从驱动白色指针的值转换而来的整数值控制。

![](img/c2d973d966e3bd0374c67db0671bafd0_430_0.png)

随着时间的推移，白色指针平滑旋转，红色指针跳动，直接跳到旋转指示器上的下一个度数标记。

简单来说，整数是像 1、2 和 3 这样的整数。分数可以介于 1 和 2 之间，例如 1.5625。因此，如果我们从 int 改为 float，就会得到平滑移动。当我们在编辑器的 Inspector 面板中查看数值时，这一点会更加明显。

| 脚本 | TypeCastingNumbers |
|---|---|
| Int 旋转 Y | 0 |
| Float 旋转 Y | 0.5687202 |
| Int 指针 | Pointer_Int |
| Float 指针 | Pointer_Float |

反之，从 int 转换为 float，我们不需要使用转换运算符。这是因为没有值丢失。

```
float FloatFromInt = IntRotationY;
/*
    going from int to float doesn't require a cast */
/*
    ( x, ???)
    since we don't lose any values in the cast */
```

从 int 到 float 的转换仍在进行，只是这是一个隐式转换操作。

## 6.20.1 数字类型

这引出了数字具有大小的问题。事实上，到目前为止我们使用了 int 和 float，甚至还提到了 double。然而，为什么这些类型与大小相关，int 又怎么会比 float 小呢？这是一个计算机科学问题，要解释这一点，我们需要回顾计算机是如何计数的。

在过去，当计算机有活动部件时，指令是通过一张带有打孔的平面物理介质输入到计算机中的。介质上的每个孔代表 0 或 1，然后转换回我们日常生活中使用的十进制数字。这些旧计算机的主要限制是大小，要存储大数字，计算机需要物理上更大。

每个数字都存储在一系列开关中。1946年，电子数值积分计算机（ENIAC）使用触发开关来存储数字；想象一下灯开关，开为 1，关为 0。每组开关被称为累加器，它可以存储一个 10 位数字用于计算。尽管 ENIAC 拥有 18,000 个电子管，重量超过 25 吨，但一次最多只能存储 20 个数字。

由于编程语言与有限数据空间有着深厚的历史渊源，今天的数字仍然有类似的限制。在你的 PC 上，你可能有足够的内存来存储数千亿个数字，但这并不适用于每个设备。每年都会有更小、更便携的新设备出现在市场上，因此了解养成浪费数据空间的坏习惯会限制你可以编写软件的平台是件好事。

## 6.20.2 整数

了解计算机如何将 1 和 0 转换为十进制数字很重要。为了解释，让我们从一个 4 位数字开始。这将是一系列四个 1 或 0。零可以简单表示为 0000。数字中的每个位代表不同的值。第一位是 1 或 0，第二位是 2 或 0，第三位是 4 或 0，第四位是 8 或 0。0 到 15 之间的每个整数都可以用这 4 位表示。

翻译 0101 意味着 2 + 8 或 10。一个有趣的变化是将两个 1 都向左移动以得到 1010，它翻译为 1 + 4 或 5。这被称为位移，或者在这种情况下是左移。数字 15 看起来像 1111。碰巧的是，4 位数字被称为半字节。半字节也碰巧可以轻松表示一个十六进制数字。

在处理网页颜色分配时，经常使用十六进制数字。十六进制数字范围从 0 到 9，并包含额外的 A 到 F 来填充最后六位数字。颜色由三个 8 位数字表示，分别对应红色、蓝色和绿色。一个 8 位数字称为字节。每种颜色的范围从 0 到 255。这变成了一个两位十六进制数字。因此，0 是 00，255 在十六进制中是 FF。

### 6.20.2.1 有符号数字

今天 C# 使用从 sbyte 到 decimal 的数字。sbyte 是 -127 到 127 的数字，byte 是 0 到 255 的数字。sbyte 中的 s 是 signed 一词的缩写。因此，你实际上可以将 sbyte 称为有符号字节。

这是一个重要的区别：给数字加符号意味着它可以是正数或负数。然而，你会失去数字最大范围的一半，因为一个 1 或 0 用于告诉计算机数字是正还是负。如果我们使用第一位来表示半字节中数字的有符号性，那么 0100 变为正 1，而 1100 变为负 1。负 3 是 1110，负 7 是 1111，即“负 1 + 1 + 4”。

| sbyte | 8 位 | –128 ~ 127 |
| Byte | 8 位 | 0 ~ 255 |
| Short | 16 位 | –32,768 ~ 32,767 |
| Unsigned short | 16 位 | 0 ~ 65,535 |
| Int | 32 位 | –2,147,483,648 ~ 2,147,483,647 |
| Unsigned int | 32 位 | 0 ~ 4,294,967,295 |
| Long | 64 位 | –9,223,372,036,854,775,808 ~ 9,223,372,036,854,775,807 |
| Unsigned long | 64 位 | 0 ~ 18,446,744,073,709,551,615 |

上面的表格代表了大多数有用的整数类型。这些类型中没有一个包含小数点来表示分数。带有小数点的数字称为浮点数。我们也使用过 float 和 double；只是不那么明显。

## 6.20.3 浮点数

浮点数多年来一直是计算机关注的焦点。获得浮点精度是许多早期计算机科学家的目标。因为小数点后可以跟随的数字有无限可能，因此使用二进制计算无法真正完全表示任何分数。

一个常见的例子是 π，我们称之为 pi。人们认为 3.14 后面有无限多的数字。即使在今天，计算机也难以计算小数点后数千亿位的数字。计算机会预留浮点数的一些位来表示小数点在数字中的位置，但即使这样也是有限的。

第一位通常是符号位，设置数字的负或正范围。接下来的 8 位是称为尾数的指数。剩余的位是小数点周围数字的其余部分。float 值可以向任一方向移动小数点 38 位，但它受限于能够存储的值。

我们将在第 8.9 节中进一步探讨数字实际上是如何以 1 和 0 的形式存储的。目前只需理解数字只能表示有限数量的位数。如果没有特别考虑，计算机无法处理任意大的数字。

要将 float 转换为 int，你需要更加显式。这就是为什么 C# 要求你使用转换，并且需要在 int IntToRotation = (int)FloatYRotation; 中添加 (int)。(int) 是一个转换运算符；或者更确切地说，(type) 充当从右侧类型到左侧所需类型的转换器。





## 6.20.4 我们学到了什么

数字方面还有些内容需要讲解，但我们暂时到这里为止。CPU 是一组晶体管的集合。计算机将每个晶体管传来的信号解释为一个开关，要么开启，要么关闭。

计算机将这些晶体管分组，以完成常见任务。浮点运算单元（FPU）是一组用于协助浮点数处理的晶体管集合。图形处理单元（GPU）是专门用于计算计算机图形的不同晶体管组的集合。

这些晶体管组采用高度复杂的设计构建。它们的组织结构由软件设计，以快速完成任务。软件被用来构建用于运行更多软件的硬件。这一切听起来有点两难，但至少我们有一些历史参考，说明这一切的来源。

## 6.21 类型和运算符

我们一直在使用的大多数运算符都用于相等比较。在处理数字时，这工作得很好。然而，我们可以对非数字类型使用运算符，但我们可以使用哪些比较运算符呢？

对于数字类型，我们可以使用关系运算符。这使我们能够通过使用大于 >、小于 <、大于或等于 >= 和小于或等于 <= 来设置布尔值。所有这些运算符都会产生布尔结果。

```csharp
float a = 1.0f;
float b = 3.0f;
bool c = a > b; // false
bool d = a < b; // true
```

```csharp
Debug.Log("c: " + c + " d: " + d);
```

正如你所想象的，数学运算符，如 + 加法、- 减法、* 乘法、/ 除法 和 % 取模，适用于任何数字类型数据。然而，我们也可以在字符串类型上使用 +。

```csharp
string a = "hello, ";
string b = "world.";
string c = a + b;
```

```csharp
Debug.Log("c: " + c);
```

在所示片段中，字符串 c 被赋值为 a + b。当发送到 Unity 控制台时，我们会从 Debug.Log() 函数中得到 "hello, world."。我们还可以对字符串进行其他操作，例如比较。

```csharp
string a = "hello, ";
string b = "world.";
bool c = a == b; // false
bool d = a == "world."; // true
bool e = a == "hello, "; // false
bool f = a != b; // true
string g = a + b; // hello, world.
```

其中 c 被赋值为 (a == b)，结果为 false。同样，我们可以使用数字并比较它们的值。我们还可以在 f 的赋值中对字符串使用不等 != 运算符。比较运算符 == 或不等运算符，既适用于字符串也适用于数字。知道使用哪些运算符需要一点直觉，但重要的是要进行实验，了解类型之间如何相互作用。字符串可以使用的另一个系统是 switch 语句。

```csharp
string a = "hello";
switch (a)
{
    case "hello":
        Debug.Log("a was hello");
        break;
    case "world":
        Debug.Log("a was world");
        break;
    default:
        break;
}
```

在 switch 语句中，输入值会与每个 case 进行比较。在之前的代码片段中，我们使用了 d = a == "hello"；其中 d 被赋值为 true。在 switch 语句中，证明为 true 的值将被执行。在这里的 switch 语句中，我们将执行 Debug.Log("a was hello")。

### 6.21.1 GetType()

我们还可以比较数据类型。当我们开始创建自己的数据类型时，这将变得更加重要。要了解其工作原理，我们可以使用 C# 中已有的数据类型。

```csharp
int a = 7;
string b = "hello";
bool c = a.GetType() == b.GetType();
Debug.Log("a and b are the same type?" + c);
// "a and b are the same type? False"
```

C# 中的内置类型有一个名为 GetType() 的函数，允许我们检查每个变量是什么数据类型。在这里，int a 是 System.Int32，它与 System.String 不同。

```csharp
int a = 7;
string b = "7";
bool c = a.ToString() == b;
Debug.Log("a as a string is the same as b?" + c);
// "a as a string is the same as b? True"
```

尽管这里有两种不同的类型，但我们可以通过在 Int32 数据类中使用 ToString() 函数将 int 转换为字符串。这里我们有一个 int 7，并将其与字符串 "7" 进行比较；当 int 转换为字符串时，比较结果为 True。

```csharp
int a = 7;
float b = 7.0f;
bool c = a == b;
Debug.Log("int a == float b? " + c);
// "int a == float b? True"
```

只要没有小数点值的精度问题，不同的数值也可以进行比较。int 7 和 float 7.0f 仍然相等。

### 6.21.2 更多类型转换

我们可以在不转换的情况下比较 int 和 float。这之所以有效，是因为 C# 在进行比较之前会隐式地将 int 转换为 float。然而，C# 知道它们是不同的类型。

```csharp
int a = 7;
float b = 7.9f;
bool c = a == b; // false
bool d = a == (int)b;
Debug.Log("c: " + c + " d: " + d);
// c: False d: True
```

我们可以使用 (int) 对 b 进行强制转换，b 被赋值为 7.9f，我们知道它明显大于 7。然而，当我们将 float 7.9f 转换为 int 时，我们会丢失小数点后的数字。这使得转换后的比较结果为 true。

我们可以将字符串转换为数字数据类型吗？

```csharp
int a = 7;
string b = "7";
bool c = a == (int)b;
// Cannot convert type 'string' to 'int'
```

不，没有内置方法允许我们将字符串数据类型更改为 int 或任何其他数字类型。因此，类型转换有局限性。然而，不要让这成为阻碍。比较值一开始应该使用相同的类型。我们还可以比较什么？

```csharp
GameObject a = GameObject.CreatePrimitive(PrimitiveType.Capsule);
GameObject b = GameObject.CreatePrimitive(PrimitiveType.Capsule);
bool c = a == b;
Debug.Log("GameObjects a == b? " + c);
// GameObjects a == b? False
```

这里比较的是什么？嗯，这些是场景中的两个不同对象。尽管它们共享许多属性，但它们不是同一个对象。比较两个游戏对象实例的清晰方法是使用以下片段：

```csharp
int a_InstanceID = a.GetInstanceID();
int b_InstanceID = b.GetInstanceID();
Debug.Log("a_InstanceID: " + a_InstanceID);
// a_InstanceID: -2500
// though the number itself will change every time you run the game
Debug.Log("b_InstanceID: " + b_InstanceID);
// b_InstanceID: -2510
// though the number itself will change every time you run the game
Debug.Log("GameObjects a_InstanceID == b_InstanceID? " + c);
// GameObjects a_InstanceID == b_InstanceID? False
```

在这里，我们更具体地说明了正在比较的内容。如果场景中的每个对象都有唯一的实例 ID，那么当我们需要检查场景中的对象是否匹配时，我们将能够更清晰地调试和测试正在比较的内容。当我们比较场景中没有明确比较方式的对象时，通常有一种方法可以让我们更容易地区分对象。

```csharp
GameObject a = GameObject.CreatePrimitive(PrimitiveType.Capsule);
GameObject b;
b = a;
bool c = a == b;
Debug.Log("GameObject a == b? " + c);
// GameObject a == b? True
```

在这种情况下，是的，它们是同一个对象，因此行为是正确的。然而，同样，我们应该执行以下操作，以确保我们比较的是更容易调试的内容。

```csharp
GameObject gameObject = GameObject.CreatePrimitive(PrimitiveType.Capsule);
int a = gameObject.GetInstanceID();
int b;
b = a;
bool c = a == b;
Debug.Log("InstanceIDs a == b? " + c);
// InstanceIDs a == b? True
```

理解我们的代码在做什么始终很重要。相互比较类型在许多情况下都很有用。检查目标上的弹射物类型、拼图碎片类型或特定环境道具。

在我们想查看它们是否为 GameObjects 的情况下，我们需要检查类型。这意味着我们可以确保我们正在查找 GameObjects。为此，我们需要检查一个对象的类型是否与另一个对象的类型匹配。

```csharp
GameObject a = GameObject.CreatePrimitive(PrimitiveType.Capsule);
GameObject b = GameObject.CreatePrimitive(PrimitiveType.Capsule);
Type aType = a.GetType();
Type bType = b.GetType();
bool c = aType == bType;
Debug.Log("c = " + bType + " bType: " + bType + " aType == bType? " + c);
// cType: UnityEngine.GameObject bType: UnityEngine.GameObject aType == bType? True
```

这里有一个非常重要的区别。我们从两个 GameObjects 开始。这比 int 类型提供了更多选项。GameObjects 可能附带许多组件或脚本，用于更具体的比较。

```csharp
GameObject a = GameObject.CreatePrimitive(PrimitiveType.Capsule);
a.AddComponent<ZombieComponent>();
// check if the GameObject is a zombie by looking for the attached zombie component
Component c = a.GetComponent<ZombieComponent>();
Type cType = c.GetType();
Type b = typeof(ZombieComponent);
bool d = b == c;
Debug.Log("b type: " + b + " c type: " + c + " b == c? " + d);
```

使用 AddComponent()，我们在游戏启动时将 ZombieComponent: MonoBehaviour 附加到 GameObject 实例上。接下来，我们使用 GetComponent() 函数询问 GameObject 是否附加了 ZombieComponent。然后我们检查组件的类型，并将其与 typeof(ZombieComponent) 进行比较，结果为 True。

在 Unity 3D 中，当带有物理组件的游戏对象之间发生碰撞时，OnCollisionEnter() 事件将提供参与碰撞的 GameObjects。要发现是什么击中了 GameObject，你使用相同的 GetComponent()，并根据特定附加脚本的存在情况采取行动。这里的重要启示是，内存中的数据类型具有类型，或者更确切地说，每个数据在计算机内存中都有一种形式或形状。

我们已经习惯于某些对象的名称就是我们写的那样。当我们使用 Debug 将 int 的类型写入控制台时。

```csharp
System.Int32 a = 1;
int b = 3;
bool c = a.GetType() == b.GetType();
Debug.Log("a == b? " + c);
// "a == b? True"
```

```csharp
System.Single d = 1.0f;
float e = 3.0f;
bool f = d.GetType() == e.GetType();
Debug.Log("d == e? " + f);
// "d == e? True"
```

该片段显示 System.Int32 和 int 是等效类型。System.Single 和 float 也是如此。这些当然表现相同，但是它们是如何以不同的名称来定义相同类型的呢？





## 6.21.3 类型别名

我们可以使用上面的代码来代替 float，但 float 是起源于 C# 的命名惯例。因此，我们将遵循惯例，使用 float 而不是 System.Single，尽管 C# 两者都可接受。单词 float 源自 C# 早期的某人，他决定添加一个类型别名。我们可以使用 using 语句添加自己的类型别名。

```
using MyOwnType = System.Int16;
/*  new name for an old type */
```

与 TypesAndOperatives.cs 文件顶部的指令一起，我们可以添加另一个 using 指令。添加 using MyOwnType，我们可以将其分配给 System.Int16；这将我们的标识符 MyOwnType 转换为 System.Int16。

```
MyOwnType a = 1;
Debug.Log("a is a: " + a.GetType());
// "a is a: System.Int16"
```

使用上面的片段告诉我们 a 是 System.Int16。因此，float 在 Unity 3D 的某个深处被分配给了 System.Single。我们不太可能找到使用 float 作为 Single 的惯例是在哪里，但了解关键字是如何被分配的很重要。事实是，float 关键字，尽管在编程中已经变得多余，但仍然只是分配给 System.Single 的别名。

同样，int 或 double 以及我们常用的一些其他关键字只是用于简化代码的别名。其他系统已使用 bigint、smallint 和 tinyint 等词对系统类型进行了别名映射，以映射用于整数值的不同字节数。

因此，既然我们了解了类型的来源以及如何将一种类型转换为另一种类型，是时候将这些知识付诸实践了。

## 6.21.4 装箱和拆箱

装箱是程序员使用泛型容器来分配多种类型时使用的术语。一旦发现“盒子里放了什么”，我们就可以决定下一步做什么。当数据从变量中提取时，一旦你知道数据是什么以及要如何处理，就可以“拆箱”该数据。

当初我们创建 HumanWithStates 时，它继承自 ZombieWithStates。可以将 HumanWithStates 描述为具有新功能的 ZombieWithStates。因此，我们可以将任何子类型分配给其父类型。

```
GameObject a = GameObject.CreatePrimitive(PrimitiveType.Capsule);
// remember, HumanWithStates : ZombieWithStates?
ZombieWithStates b = a.AddComponent<HumanWithStates>();
```

```
/*
 *
 *   types don't match
 *   but HumanWithStates
 *   inherits from
 *   ZombieWithStates
 *
 */
```

就像 HumanWithStates 继承自 ZombieWithStates 一样，ZombieWithStates 也继承自 MonoBehaviour。因此，ZombieWithStates 可以分配给 MonoBehaviour 类型的对象。

```
GameObject c = GameObject.CreatePrimitive(PrimitiveType.Capsule);
MonoBehaviour d = c.AddComponent<ZombieWithStates>();
/*
 * types don't match
 * either but
 * ZombieWithStates
 * inherits from
 * MonoBehaviour
 */
```

这也意味着，既然我们迄今看到的所有内容都继承自 object，我们就可以将任何内容分配给 object。

```
object e = GameObject.CreatePrimitive(PrimitiveType.Capsule);
/*
 * GameObject inherits
 * from object
 * but every class in
 * C# inherits from
 * object
 */
object f = 1;
object g = 1.0f;
object h = new object[]{ 1, 1.0f, e, d, c, b, a};
```

在此示例中，e、d、c、b 和 a 是我们在前两个代码片段中使用的对象，以及一个 int 1 和一个 float 1.0f。请注意最后一行。我们将 object h 分配给了数组 object[]。如果仔细考虑这里发生的情况，object[] 和 object 应该是不同的类型。

```
object h = new object[]{ 1, 1.0f, e, d, c, b, a};
Debug.Log("what is h really? " + h);
// what is h really? System.Object[]
```

Debug.Log 告诉我们 object h 实际上是 System.Object[]，因此它确实是装箱在 object 中的数组。要从 object 中拆箱数组，我们使用 as object[] 运算符。

```
object[] objArray = h as object[];
foreach(object o in objArray)
{
    Debug.Log("got object from objArray: " + o);
}
```

要发现盒子中隐藏的类型，我们需要检查作为 object 分配的类型。

```
foreach(object o in objArray)
{
    if(o is GameObject)
    {
        Debug.Log("got a GameObject!");
    }
}
```

```
// got a GameObject!
// got a GameObject!
// got a GameObject!
```

is 运算符可用于比较对象的类型。在此示例中，我们检查 objArray 中的 object o 是否为 GameObject。如果语句为真，则打印 "got a GameObject!"，并且控制台会打印三次。由于 e 和 c 是 GameObjects，这是正确的。可能会让你惊讶的是，场景中你可能不知道的一些东西。

```
UnityEngine.Object[] allobjectsInTheScene = FindObjectsOfType<UnityEngine.Object>();
foreach(UnityEngine.Object o in allobjectsInTheScene)
{
    Debug.Log("Object: " + o);
}
```

上面的片段揭示了场景中潜伏的隐藏对象。像 NavMeshSettings、LightMapSettings、RenderSettings、StreamingManager 和 ResourceManagers 这样的对象都在你的场景幕后工作。还需要注意的是，object 和 Object 不是同一回事。System.Object 和 UnityEngine.Object 在某些层面上存在冲突。UnityEngine 版本与实际游戏引擎本身更相关。系统版本与数据类型更相关，即使 UnityEngine.Object 也继承自这些类型。不幸的是，函数 FindObjectsOfType() 来自 UnityEngine。因此，这是 System.Object 中不存在的功能。你可以使用装箱进行的功能仅限于最顶层的父类。

## 6.22 运算符重载

在我们发现类型并了解它们如何互换的所有工作之后，了解如何更明确地使用它们很重要。在将 int 转换为 float 等情况下，我们可以应用数学运算符。int 和 float 都是继承自 object 的类型。

如果你想在将一个僵尸添加到另一个僵尸时执行特定操作，会发生什么？运算符，就像 C# 中的其他东西一样，可以添加额外的功能。在处理新类时，我们需要使用我们认为合适的方法来管理数据。在大多数情况下，运算符重载应被视为一种巫术。

```
Zombie a = new Zombie();
Zombie b = new Zombie();
Zombie c = a + b;
// Operator '+' cannot be applied to operands of type 'Zombie' and 'Zombie'
```

从更实际的角度来看，益智游戏可以有一个特殊类来处理每个拼图块。为了方便拼图如何组合点数和位置，该类可以存储 x 和 y 位置以及点数值。

```
public class Puzzle
{
    public int x;
    public int y;
    public int points;
}
```

对非数值进行运算符重载可能会导致可读性下降。为了学习如何操作，我们将忽略这一点。在大多数情况下，数学运算应应用于类中的数值。当有意义时，数学运算可以用于新类并产生合理的结果。

### 6.22.1 基本示例

在 Operator Overloading Game Object 的 Operator Overloading_Scene 中的 Operator Overloading 脚本中，让我们跳到 public class Puzzle。在类中，我们有一个新的函数签名。

![](img/c2d973d966e3bd0374c67db0671bafd0_441_0.png)

在类结构中，将 Puzzle 片段相加的新函数需要新语法。重要的新部分是函数中的 operator + 部分。函数参数是要相加的操作数。关键字 public 和 static 与函数的可访问性有关，Puzzle 关键字指示函数的返回类型。

要创建要返回的 Puzzle 对象，我们将每个参数参数的成员相加以创建新的 Puzzle 对象。

```
Puzzle a = new Puzzle()
{
    x = 1,
    y = 2,
    points = 1
};
```

```
Puzzle b = new Puzzle()
{
    x = 0,
    y = 1,
    points = 3
};
```

```
Puzzle c = a + b;
Debug.Log("c.x: " + c.x + " c.y: " + c.y + " c.points: " + c.points);
// c.x: 1 c.y: 3 c.points: 4
```

当我们将 Puzzle a 添加到 Puzzle b 时，我们得到 Puzzle c，结果由在运算符重载函数中创建 Puzzle p 时的操作指示。概念上，现在存在三个 Puzzle 对象，分别对应每个操作数 a 和 b，以及加法结果 c。使用完毕且加法完成后，除非你存储结果，否则在使用它们的函数完成后，所有三个对象都会被删除。

通过包含 + 重载，我们还应该包含 – 重载。仅仅因为为类创建了 +，并不一定意味着应该存在 – 重载。string 类有 + 但没有 –，因为从另一个字符串中减去一个字符串要做什么并不那么明显。

```
public static Puzzle operator -(Puzzle a, Puzzle b)
{
    Puzzle p = new Puzzle()
    {
        x = a.x - b.x,
        y = a.y - b.y,
        points = a.points - b.points
    };
    return p;
}
```

### 6.22.2 重载*

我们不仅限于用类重载类。我们可以用数字重载 Puzzle 运算符 *。要使 Puzzle 片段翻倍，我们可以概念上使用以下内容：

```
public static Puzzle operator *(Puzzle a, int b)
{
    Puzzle p = new Puzzle()
    {
        x = a.x * b,
        y = a.y * b,
        points = a.points * b
    };
    return p;
}
```



在上面的示例中，我们获取 Puzzle a 并将其乘以 int b。要使用新运算符，我们的代码将类似于以下内容：

```csharp
Puzzle a = new Puzzle() { x = 1, y = 2, points = 3 };
int b = 3;
Puzzle c = a * b;
Debug.Log("c.x: " + c.x + " c.y: " + c.y + " c.points: " + c.points);
// c.x: 3 c.y: 6 c.points: 9
```

在这种情况下，c = a * b; 获取原始值，然后将其乘以 3，并将新值赋给 c。在重写中将 * 与 int 一起使用的另一个效果是能够使用 *= 运算符。

```csharp
c *= 3;
Debug.Log("c.x: " + c.x + " c.y: " + c.y + " c.points: " + c.points);
// c.x: 9 c.y: 18 c.points: 27
```

这可能会引发一个问题，我们可以使用 += 吗？

```csharp
public static Puzzle operator +(Puzzle a, int b)
{
    Puzzle p = new Puzzle()
    {
        x = a.x + b,
        y = a.y + b,
        points = a.points + b
    };
    return p;
}
```

使用不同的参数集，我们可以添加将 int 加到 Puzzle 值的功能。

```csharp
c += 1;
Debug.Log("c.x: " + c.x + " c.y: " + c.y + " c.points: " + c.points);
// c.x: 10 c.y: 19 c.points: 28
```

将 1 加到 Puzzle 中所有值的结果，在使用时可能会产生你所猜测的效果。将 1 加到 Puzzle 的所有三个成员的实用性可能值得商榷，但当然它可以仅用于 points。一旦我们开始使用它们，这个问题就会变得更加明显。如果我们假设 c += 1 仅用于给 points 添加值，我们可以这样做。我们也可以假设，将 puzzle c += a Vector2Int 只是修改 Puzzle 对象中的两个参数。

```csharp
public static Puzzle operator +(Puzzle a, Vector2Int b)
{
    Puzzle p = new Puzzle()
    {
        x = a.x + b.x,
        y = a.y + b.y,
        points = a.points
    };
    return p;
}
```

我们可以省略向 a.points 添加值，但在返回之前，我们确实需要在 new Puzzle p 中包含 a.points。否则，+ 操作后的新值将具有 0 个 points。+ 重载的修订版本也应该如下所示。

```csharp
public static Puzzle operator +(Puzzle a, int b)
{
    Puzzle p = new Puzzle()
    {
        //x = a.x + b,
        //y = a.y + b,
        x = a.x,
        y = a.y,
        points = a.points + b
    };
    return p;
}
```

通过对代码的修改，我们现在可以使用 Vector2Int 移动 puzzle 对象，并使用单个 int 调整值。从概念上讲，跟踪正在发生的事情可能很困难。以不同方式使用不同值进行添加、乘法和递增令人困惑。这意味着我们失去了一些可读性；这并不总是最佳选择。但是，鉴于此，这是否意味着我们永远不应该使用运算符重载？我们需要质疑的唯一事情是代码的可读性。

直到最近，Unity 3D 中才没有可用的 Vector2Int 对象，只有使用 float 值作为 x 和 y 的 Vector2。Puzzle 游戏作者通常会创建他们自己的 Vector2Int 版本，以帮助将对象保留在网格中。这意味着要为他们自己的整数版本复制 Vector2 中可用的运算符重载。也许，如果你为自己的游戏需要特定类型，了解如何编写运算符重载很重要。

除了之前使用 + 和 * 的示例之外，我们还可以重载 true 和 false 关键字。对于 > 和 < 等运算符，我们可以测试一个 puzzle 对象是否比另一个更有价值。

### 6.22.3 重载 < 和 >

与返回新 Puzzle 不同，运算符返回 bool 值。可以重载 < 和 > 运算符以返回 true 或 false 值。实现此功能的代码片段如下：

```csharp
public static bool operator <(Puzzle a, Puzzle b)
{
    return a.points < b.points;
}
```

在使用此功能之前，Unity 3D 可能会通过以下错误消息提醒我们遗漏了某些内容：“运算符‘OperatorOverloading.Puzzle.operator <(OperatorOverloading.Puzzle, OperatorOverloading.Puzzle)’还需要定义匹配的运算符‘>’。”

```csharp
public static bool operator >(Puzzle a, Puzzle b)
{
    return a.points > b.points;
}
```

为了遵守此要求，我们将添加小于 < 运算符重载的相反版本。只需快速复制/粘贴并将小于 < 替换为大于 >，即可允许我们使用小于 < 和大于 > 重载。

为了继续我们的示例，我们可以使用以下几条语句来检查我们的重载是否正常工作。

```csharp
Puzzle a = new Puzzle() { points = 1 };
Puzzle b = new Puzzle() { points = 7 };
bool c = a > b;
Debug.Log("a > b? " + c);
// a > b? False

bool d = a < b;
Debug.Log("a < b? " + d);
// a < b? True
```

Puzzle 的初始化将 a 的 points 设置为 1，b 的 points 设置为 7。然后 Puzzle 对象 a 确实比 Puzzle 对象 b 的 points 少。在此 if 语句中，我们确实得到 a 不大于 b，且 a 小于 b。但是，你决定如何使用重载运算符，取决于你决定如何使用你的类。在许多情况下，如果你发现自己在两个同类对象之间比较几个变量以执行某段代码，那么你应该考虑使用运算符重载。同样，如果你发现自己使用 + 将多个属性相加，那么这也是重载的另一个候选者。

### 6.22.4 我们学到了什么

在学习了所有这些内容之后，你应该能够看到重载小于 < 和大于 > 在排序方面的用处。你将能够根据类之间的特定属性进行排序。比较距离和威胁等级可能是一种非常有趣的行为。

我们在这里做的一些事情有点别扭，而且大多是人为构造的。通常，大于 > 和小于 < 应该用于比较更多数值。在上面的代码中，直接比较两个僵尸具有误导性。我们是在比较体型、护甲还是吃掉的大脑数量？仅凭运算符本身无法得知。在这种情况下，a.armor > b.armor 会更有意义。

始终保持代码处于可读状态很重要。仅仅比较两个类会使我们无法确切知道正在比较什么。这也适用于任何其他数学运算符。通常，数学运算最适合数字，而不是僵尸。

## 6.23 控制继承

理解继承的细节是使用任何面向对象编程（OOP）的关键。多态性、专门化和封装被认为是 OOP 的三大支柱。多态性与类如何相互继承特性有关。公平地说，有些人认为继承本身就是一个支柱。

如果有人需要向类添加行为，但你要求诸如移动之类的内容在游戏中的所有角色之间保持一致，那么你将不得不实施各种系统来防止人们破坏你的代码。sealed 类（通常称为 final 类）不能被继承。就继承而言，这种数据终止了继承链。当你想要最终化类并防止任何进一步继承时，会使用此类。

用来描述继承的常见比喻是家谱；然而，更贴切地描述类继承的是生物分类或科学分类学。这是一种将生物组织和分类为物种、科和类等群体的系统。每个类别是一个分类等级。

对于生物学家来说，物种 Agaricus bisporus（普通褐菇）属于真菌界（Fungi）担子菌门（Basidiomycota）菇目（Agaricales）蘑菇科（Agaricaceae）蘑菇属（Agaricus）。即使你不喜欢把它们放在披萨上，这也是个拗口的名称。

以非常相似的方式，当你创建 Zombie: MonoBehaviour 时，你正在基于 MonoBehaviour、Behaviour、Component、Object 和 object 创建一个名为 Zombie 的类。请注意，大写 O 的 Object 基于小写 o 的 object。

在蘑菇和僵尸的这种分级和分类中，形成的层次结构意味着对象之间存在共享的共同特性。致命鹅膏是一种真菌，就像褐菇一样。两者都共享共同特性，通过孢子繁殖，并具有由几丁质构成的相似结构。其中一种会让披萨变得致命，而另一种只是让披萨变得美味。

以类似的方式，我们基于 MonoBehaviour 编写的所有类都共享常见功能，例如 Start() 和 Update()。从 Behavior 继承，它们获得 enabled 属性。从 Component 继承，它们继承各种消息和组件属性。UnityEngine.Object 赋予它们实例化或销毁自身以及相互查找的能力。最后，System.Object 赋予它们 ToString() 方法。

大自然可能需要几个纪元才能创造一个新的生命类别。对于程序员来说，在 Unity 3D 中创建一个新类只需点击几下鼠标。程序员还可以重写继承函数的行为。然而，意外行为通常会导致错误。为了控制这一点，最好通过封装和特殊控制对继承函数采取预防措施。

### 6.23.1 Sealed

函数上的 sealed 前缀是允许你控制函数如何被继承的系统之一。编写完构建良好的类后，最好回头检查并防止任何人破坏它。sealed 关键字防止子类滥用继承的成员。

一个常见的 sealed 类是计时器。计时器应具备一些功能，例如设置计时器时长、询问剩余时间、暂停和重新启动计时器，以及计时器结束和开始时的事件。

如果你希望所有计时器的行为完全相同，那么就必须防止任何人对计时器类进行不必要的修改。这就是为什么需要 sealed 的原因。sealed 类旨在从被密封的那一点起防止任何进一步的修改。

### 6.23.1.1 基本示例

在 class 关键字之前添加 sealed 关键字即可。添加后，没有类可以从此类继承。在 ControllingInheritance_Scene 中，打开适当命名游戏对象上的 ControllingInheritance 脚本。

```csharp
sealed class FinalizedObject
{
}

class InheritFromSealed : FinalizedObject
{
}
/* cannot derive from sealed type 'ControllingInheritance.FinalizedObject' */
```

一旦就位，你可以创建另一个类来尝试从中继承。以下类试图从 sealed 类继承。从类中删除 sealed 关键字并将其开放以供更多类基于它会很容易。然而，这确实会通知你，你正在进行一项非预期的更改。这种行为旨在限制对为特定目的编写的类的篡改量。通常，使用 sealed 编写的类用于非常基本且非常广泛可用的功能，不应要求任何其他类从中继承。

我们确实有一个选项可以用于向 sealed 类添加额外功能。





## 6.23.2 扩展函数

扩展是一个次要类，包含我们打算用来添加到密封类的函数。

```csharp
static class FinalizedObjectExtension
{
    public static void ExtensionFunction(this FinalizedObject finalObj)
    {
        Debug.Log("Extending the finalizedObject.");
    }
}
```

静态类意味着类成员可全局访问。这是必需的，以便 ExtensionFunction 对任何 FinalizedObject 都可用。传递给 ExtensionFunction 的第一个参数是 this FinalizedObject finalObj，其中 this 表示该函数与标识为 finalObj 的 FinalizedObject 相关。要将 ExtensionFunction 用作密封类的成员，请使用常规点运算符，就像它是 FinalizedObject 的成员一样。

```csharp
void UsingControllingInheritance()
{
    FinalizedObject finalizedObject = new FinalizedObject();
    finalizedObject.ExtensionFunction();
    /* function not actually written in
       the FinalizedObject class. */
}
```

标识为 finalizedObject 的 FinalizedObject 实例可以访问在静态类 FinalizedObjectExtension 中编写的新 ExtensionFunction()。要向函数添加参数，请在第一个参数之后添加它们。

```csharp
public static void AnotherExtension(this FinalizedObject finalObj, int someArg)
{
    Debug.Log("AnotherExtension: " + someArg);
}
```

在上面的示例中，someArg 采用 int 类型并将其添加到 Debug.Log 输出的末尾。为了更有趣，可以在同一个 FinalizedObjectExtension 静态类中向其他类添加扩展。

```csharp
sealed class AnotherSealedClass
{
    public void SealedFunction(int sealedArg)
    {
        Debug.Log("SealedFunction's sealedArg: " + sealedArg);
    }
}
```

添加 AnotherSealedClass 后，我们还添加了一个打印输入参数的函数。扩展可以访问扩展函数体中的类成员。

```csharp
public static void AnotherExtension(this FinalizedObject finalObj, int someArg)
{
    Debug.Log("AnotherExtension: " + someArg);
}

public static void AnotherExtension(this AnotherSealedClass anotherClass, int anotherArg)
{
    anotherClass.SealedFunction(anotherArg);
}
```

AnotherExtension 的第二个版本只是更改了第一个参数的类型。从技术角度讲，这是具有不同签名的同一函数，这是允许的，因为它现在是常规函数重写。

finalizedObject.AnotherExtension(7);
// AnotherExtension: 7

AnotherSealedClass another = new AnotherSealedClass();
another.AnotherExtension(3);
// SealedFunction's sealedArg: 3

在同一个 FinalizedObjectExtension 静态类中，ExtendingAnotherSealedClass 函数使用不同的签名。这允许 finalized object 的第一个示例和 anotherSealedClass 都能访问同名的 AnotherExtension() 扩展函数。

关键概念是，广泛可用的类应该是稳定且不变的。可靠性是防止太多错误潜入代码的关键。诸如 sealed 之类的不同可访问性修改旨在帮助防止意外行为。当然，这绝不意味着它能完全防止错误。

### 6.23.3 抽象

如果密封类意味着不打算被扩展，那么抽象则恰恰相反。抽象是必须被扩展的类。abstract 关键字用于告诉继承类有一个需要实现的函数。如果你忘记实现标记为 abstract 的函数，Unity 3D 会提醒你并抛出错误。

### 6.23.3.1 基本示例

为了通知另一位程序员或你自己需要实现特定函数，使用 abstract 关键字。设置一个用于继承的类有助于你规划类及其预期用途。

```csharp
abstract class BaseCounter
{
    public int Counter;
    public abstract void IncrementCounter();
}
```

一个抽象 `BaseCounter` 类定义了抽象 `void IncrementCounter();`。当类实现 `BaseCounter` 时，Visual Studio 会立即警告你实现抽象类。

![](img/c2d973d966e3bd0374c67db0671bafd0_449_0.png)

```csharp
class ImplementsCounter : BaseCounter
{
}
```

![](img/c2d973d966e3bd0374c67db0671bafd0_449_1.png)

实现使用 override 来指示它正在实现抽象函数。如果你向抽象函数添加函数体，会出现另一个错误，告诉你不允许为抽象函数添加函数体。

```csharp
public abstract void IncrementCounter()
{
}
```

`abstract` 关键字意味着声明的函数应由其继承类实现。从 `BaseClass` 实现的程序员，有必须填写的重要函数。然而，实现由继承类的作者决定。

这仅表示通知你无法实现抽象函数。你必须依赖子类来进行实现。这里的意图是为所有继承自 `BaseClass` 的类提供清晰且具体的结构。这假设所有使用抽象类的类之间存在共同结构。

继续，我们应该创建一个类似于 ChildClass 的兄弟类，对 `IncrementCounter()` 调用有不同的实现。

```csharp
public override void IncrementCounter()
{
    Counter++;
    Debug.Log("Counter: " + Counter);
}
```

这样一来，每次调用函数时 Counter 都会加 1。`UseCounter()` 函数在 `Start()` 中被调用，我们会得到一些递增的数字。

```csharp
void UseCounter()
{
    ImplementsCounter counter = new ImplementsCounter();
    counter.IncrementCounter();
    counter.IncrementCounter();
    counter.IncrementCounter();
    counter.IncrementCounter();
    counter.IncrementCounter();
}
```

这会产生以下控制台输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_450_0.png)

如果类被视为最终类，则可以将其密封。

```csharp
sealed class ImplementsCounter : BaseCounter
{
    public override void IncrementCounter()
    {
        Counter++;
        Debug.Log("Counter: " + Counter);
    }
}
```

这意味着 IncrementCounter 不再可被派生。然而，这不适用于未密封的任何兄弟类。兄弟类被视为 BaseClass 的一个分支。C# 正在告知我们，无法创建抽象类或接口 BaseClass 的实例。接口的工作方式与抽象类类似，但有更多限制。所有这些机制都是为了防止不同语言中出现的问题。我们将在 7.6.4 节中深入探讨接口的方方面面。

### 6.23.4 抽象：抽象

应扩展抽象主题，以查看从抽象类继承的其他抽象类。这些可以用于为简单的基类增加更多多样性。通过创建也是抽象的分支，你可以添加更多数据字段和函数，以对最初的想法提供变体。

```csharp
abstract class BaseLimitCounter : BaseCounter
{
    public int Limit;
    public abstract bool AtLimit();
    public abstract void SetLimit(int l);
    public override void IncrementCounter()
    {
        Counter++;
        Debug.Log("Counter: " + Counter);
    }
}

class LimitCounter : BaseLimitCounter
{
    public override bool AtLimit()
    {
        return Counter >= Limit;
    }

    public override void SetLimit(int l)
    {
        Limit = 1;
    }
}
```

使用抽象类的关键功能是在所有派生类之间创建共性。它们都将使用相同的 IncrementCounter() 函数。BaseLimitCounter 以与基于 BaseCounter 抽象类的任何其他类相同的方式实现 IncrementCounter() 函数。组织 LimitCounter 只有两个新函数：一个是检查是否达到限制，另一个是设置限制。通过将类拆分到单独的文件中，我们将每个类中包含的代码量保持在最低限度。这防止单个类变得过于复杂，并允许专注于目标。在程序员团队中，分离文件还提供了一种隔离工作的方式。当多人在同一个文件上工作时，工作更改可能会冲突，工作可能会丢失。在基于抽象类 BaseCounter 的抽象类 BaseLimitCounter 中添加了额外的字段和函数。这避免了对 BaseCounter 进行修改，因为可能有其他类依赖其稳定性。保持正在使用的代码完整是避免冲突所必需的。对基类的修改可能会导致问题波及项目的其余部分。实现抽象成员 AtLimit() 和 SetLimit(int) 意味着我们可以保留当前的 IncrementCounter() 实现，只需添加缺少的函数。

```csharp
void UseLimitCounter()
{
    LimitCounter limitCounter = new LimitCounter();
    limitCounter.SetLimit(3);
    Debug.Log("at limit: " + limitCounter.AtLimit());
    // "At limit: False"
    limitCounter.IncrementCounter(); //already implemented in BaseLimitCounter
    // "Counter: 1"
    limitCounter.IncrementCounter();
    // "Counter: 2"
    limitCounter.IncrementCounter();
    // "Counter: 3"
    Debug.Log("at limit: " + limitCounter.AtLimit());
    // "At limit: True"
}
```





## 6.23.5 将此付诸实践

我们将从一个在许多不同游戏系统中经常使用的构造开始。

```csharp
abstract class BaseTimer
{
    public float EndTime;
    public float Timer;
    public abstract void SetTime(float time);
    public abstract void BeginTimer();
    public abstract bool Ended();
}
```

抽象 BaseTimer 为我们提供了几个可用的抽象成员。这三个函数分别用于设置计时器结束的时间、开始的时间以及是否已结束。此外，BaseTimer 类中还包含用于 Timer 和 EndTime 值的 float 变量。

该抽象类的实现称为 GameTimer，在其中我们可以设置秒数并检查 `Ended()` 布尔值是否变为 true。

```csharp
class GameTimer : BaseTimer
{
    public override void SetTime(float time)
    {
        throw new System.NotImplementedException();
    }

    public override void BeginTimer()
    {
        throw new System.NotImplementedException();
    }

    public override bool Ended()
    {
        throw new System.NotImplementedException();
    }
}
```

GameTimer 可以利用 Visual Studio 方便的自动补全工具来创建相应的重写。

```csharp
class GameTimer : BaseTimer
{
    public override void SetTime(float time)
    {
        Timer = time;
        Debug.Log("GameTimer set for: " + Timer + " seconds.");
    }

    public override void BeginTimer()
    {
        EndTime = Time.fixedTime + Timer;
        Debug.Log("GameTimer EndTime: " + EndTime);
    }

    public override bool Ended()
    {
        return Time.fixedTime >= EndTime;
    }
}
```

每个函数都需要思考如何最佳地实现每个函数。每个函数的意图可以由工程师来解释。重要的是类按预期工作，而不一定是它如何工作。

`SetTime` 将参数 `time` 赋值给 `Timer` 值。除非再次使用 `SetTime` 来更改 `Timer` 的值，否则该值不会改变。`BeginTimer` 函数将 `EndTime` 设置为当前时间加上 `Timer` 的值。因此，如果 `Timer` 设置为 3 秒，`EndTime` 就变为当前时间 + 3 秒，即 3 秒后。最后，`Ended()` 函数检查当前时间是否等于或超过了 `EndTime` 值。只要当前时间小于 `EndTime` 值，该函数就返回 false。

要使用新类，当游戏开始时在场景中的 `MonoBehaviour` 脚本中使用 `Start()` 来实例化它。脚本中存储了一个 `gameTimer` 对象，并将其分配给 `GameTimer` 类的新实例。

```csharp
GameTimer gameTimer;
void UseGameTimer()
{
    gameTimer = new GameTimer();
    gameTimer.SetTime(3);
    gameTimer.BeginTimer();
}
```

`Update()` 然后在每一帧检查计时器的 `Ended()` 函数。通过选择不继承自 `MonoBehaviour`，`GameTimer` 类不需要依赖其自身的 `Update()` 函数。由于使用它的类通过 `Update()` 进行检查，`GameTimer` 最终会在每一帧更新。

```csharp
void Update()
{
    if (gameTimer.Ended())
    {
        Debug.Log("GameTimer Ended.");
    }
}
```

一旦 `gameTimer.Ended()` 返回 true，我们就记录 "GameTimer Ended." 运行场景时，`GameTimer` 会在场景开始时立即实例化。三秒后，"GameTimer Ended." 将在控制台窗口中重复出现。

## 6.23.6 我们学到了什么

我们可以轻松地继续对 `BaseTimer` 类进行变体。我们可以创建一个在计时器结束前一直返回 true 的实现。我们只需要在 `Ended()` 中切换一个运算符即可。

```csharp
class NotGameTimer : GameTimer
{
    public override bool Ended()
    {
        return !(Time.fixedTime >= EndTime);
    }
}
```

在 `NotGameTimer` 中我们需要重写的唯一函数是 `Ended()` 函数。当 `NotGameTimer` 继承自 `GameTimer` 时，`BeginTimer` 和 `SetTime` 函数已经就位。

```csharp
notGameTimer = new NotGameTimer();
notGameTimer.SetTime(3);
notGameTimer.BeginTimer();
```

场景中使用的脚本中的 `Update()` 函数使用非常相似的 if 语句进行检查。

```csharp
if (notGameTimer.Ended())
{
    Debug.Log("NotGameTimer has not Ended");
}
```

一旦调用 `BeginTimer()` 函数，`notGameTimer.Ended()` 就会在时间结束前一直为 true。对基于继承函数构建的类进行小修改，使得测试和创建新行为变得容易得多。如果不加检查，对基类的任何单独更改都可能产生广泛的问题。C# 总体上是为了允许这种行为而构建的，无论好坏。

## 6.24 构建游戏——第 5 部分

当我们在场景中的环境或角色上叠加越来越多的行为时，我们就开始看到游戏成形了。在墙面砖块上添加伤害系统可以立即制造出门。怪物仍然可以进入，但需要更长时间。找出什么让游戏变得有趣部分是设计师的工作。作为程序员，你在发现有趣的事物并将其变成有趣的事物方面至关重要。

## 6.24.1 生成房间

在构建生成地板的系统后，是时候设置一个带墙壁的房间构建系统了。地板砖块二维数组为我们提供了一个网格，可以在其中切割出房间。存在各种构建地牢关卡的系统，并且 C# 中有许多示例可用。作为起点，我们将介绍构建一组房间墙壁的一些基本步骤。

```csharp
[ExecuteInEditMode]
public class RoomGenerator : MonoBehaviour
{
    public bool GenerateRooms;
    public GameObject WallObject;
    public int RoomCount = 5;
    // minimum is 5.
    public int MaxRoomWidth = 7;
    public int MaxRoomDepth = 7;
    private List<GameObject> WallObjectList;
}
```

我们从 `[ExecuteInEditMode]` 标记开始。这允许我们构建房间并在场景中保存它们。像这样的标记也能加快代码测试速度，因为我们不需要等待游戏运行来测试代码。在编辑代码时保持编辑器打开可以缩短迭代时间。

```csharp
// Update is called once per frame
void Update()
{
    if (GenerateRooms)
    {
        GenerateRooms = false;

        // clear any walls
        if (WallObjectList != null)
        {
            foreach (GameObject wall in WallObjectList)
            {
                DestroyImmediate(wall);
            }
        }

        // create list to remember objects to clear
        WallObjectList = new List<GameObject>();
    }
}
```

在 `Update()` 循环中使用类似的布尔值来防止连续迭代。我们还在创建一个墙壁对象列表，在重新生成时需要清除这些对象。`DestroyImmediate()` 是一个编辑器特定的函数，用于游戏循环之外。这会跳过对象的 `OnDestroy()` 函数，该函数在对象销毁时可能会播放粒子效果。对象清除后，我们创建一个新列表以便在函数稍后填充。

```
/*
 * 14-6 = 8
 * *
 * xxxxxxxxxxxxx
 * 12345678901234
 * *
 * +1
 * 2 0 0 0 0 0 0 0 0 0 0 0 0 0 0
 * 3 . . . . . . . . . . . . . .
 * 4 . . . . . . . . . . . . . .
 * 13 5 . . . . . . . . . . . .
 * -6 6 . . . . . . . . . . . .
 * 7 . . . . . . . . . . . . . .
 * -8 8 . . . . . . . . . . . .
 * 9 . . . . . . . . . . . . . .
 * +0 . . . . . . . . . . . . . .
 * 1 . . . . . . . . . . . . . .
 * +2 . . . . . . . . . . . . . .
 * +3 . . . . . . . . . . . . . .
 * *
 *  if a room is going to be a
 *  maximum size of 5x5 then the
 *  last point we can select in
 *  each row is 5 away from the
 *  edge.
 */
Width = 14
Height = 13
@ is the first valid point
to start a room.
if MaxRoomWidth/Depth = 5
@ Last point in the area that
can fit a 5x5 room
```

关于选择房间创建位置的部分逻辑在代码注释中以图表形式展示。我们希望为房间提供最大宽度，这样像 `7x7` 这样的尺寸就很容易处理。接下来，我们需要知道每个房间都从同一个角落开始。在图表中是左上角。这意味着我们需要承认存在一个可以安全创建房间的空间。





```
// get some data for floor size
FloorGenerator generator = GetComponent<FloorGenerator>();
// get safe area
int maxW = 1 + generator.Width - MaxRoomWidth;
int maxD = 1 + generator.Depth - MaxRoomDepth;
```

收集计算安全区域所需的数据。生成器对象是上一章中用于创建地板瓷砖的 FloorGenerator。它为我们提供了最大尺寸减去房间最大尺寸。

```
for (int i = 0; i < RoomCount; i++)
{
    // a point somewhere in the safe zone
    int x = Random.Range(1, maxW);
    int z = Random.Range(1, maxD);
    MakeRoom(x, z, generator);
}
```

使用最大尺寸，我们可以用请求的房间数量填充场景。函数 MakeRoom 在安全区域中获取一个随机位置并在安全区域中创建一个随机位置。

```
void MakeRoom(int x, int z, FloorGenerator generator)
{
    // make a room size startPoint + width/height
    int sizeX = x + Random.Range(5, MaxRoomWidth);
    int sizeZ = z + Random.Range(5, MaxRoomDepth);
```

MakeRoom 函数获取起始点并生成一个随机大小的房间，其最小值为 5，最大值为编辑器中指定的值。然后将大小值用于嵌入的 for 循环中。逻辑从以下内容开始：

```
// generate walls for the room
for (int sX = x; sX < sizeX; sX++)
{
    for (int sZ = z; sZ < sizeZ; sZ++)
    {
```

一个 for 循环用于横向迭代，每横向移动一步，Z 轴就向下移动一步。会检查南北边缘或东西边缘以生成墙壁。

```
bool isEdge = sX == x || sX == sizeX - 1 || sZ == z || sZ == sizeZ - 1;
if (isEdge)
{
    GameObject wall = Instantiate(WallObject, transform);
    WallObjectList.Add(wall);
    wall.transform.position = new Vector3()
    {
        x = sX - (generator.Width / 2),
        z = sZ - (generator.Depth / 2)
    };
}
```

此逻辑出现在一长串 if 语句中。我们检查 x 是起始边缘还是结束边缘。这也可以读作“是左或是上或是下或是右”；创建墙壁。

![](img/c2d973d966e3bd0374c67db0671bafd0_457_0.png)

多次点击 GenerateRooms 复选框会创建重叠的房间。不过，相当经常可以生成一组不相互接触的随机房间。

还可以创建更复杂的系统来执行此重叠检查。系统可以查看每个角并将其与其他角进行比较，以检查房间是否覆盖相同的空间。我将此留给你去实验。

### 6.24.2 我们学到了什么

类 Rogue 地下城生成器有大量可用的代码资源。生成带墙壁的房间是迈向完整地下城的第一步之一。接下来是添加走廊和门。从每个房间的中心点开始，然后从一个房间画线到另一个房间，这会创建一个用于生成走廊的数组。

弄清楚墙壁放置位置所需的逻辑可以先在纸上绘制出来。这里的图表旨在帮助可视化代码将要做什么。实话实说，这里的代码最初是作为需要完成的工作的图表，然后才创建逻辑来执行创建房间所需的步骤。

## 6.25 升级

积累一些技能。我们正在深入 C#。本节包含了使 C# 强大且灵活的许多内容。到目前为止我们学到的大量代码使我们能够实现功能并完成一些基本工作。即使是一些更复杂的任务，也可以用我们已有的知识完成。

我们简要介绍了构成 C# 的一些更有趣的结构。是时候简要回顾一下构造函数、命名空间和继承了。我们还将探讨数组、枚举和 goto 标签的更多用途。所有这些系统都构成了每个 C# 程序员所使用的技能的一部分。

## 7 高级

第 6 章很复杂，涵盖了许多有趣的主题。毫无疑问，如果你已经学到这里，你一定想了解 C# 能做什么。掌握第 1 到第 5 章的内容，你就能做很多事情。继续学习更多巧妙的技巧。

大多数游戏逻辑和控制系统只需要第 3 到第 6 章提供的基础知识。一旦行为需要更多协调的事件和同时动作，你就需要学习一些更多技巧。

为了使你的工作更具可预测性并防止错误，你需要练习；还有一些功能使 C# 更加精确。也就是说，你可以强制执行自己的结构，以便他人按照你预期的方式使用你的代码。

由于编程本质上就是读写文本，因此有很多事情可能出错。一个简单的拼写错误或放错位置的点运算符就可能破坏一切。有许多系统可供你使用，帮助你的同行程序员通过与你所写内容的交互来遵循你的指示。

### 7.1 本章将涵盖的内容

多层简单代码与多层基本逻辑结合会产生复杂行为。C# 允许以不同的方式将代码封装在简单的类和函数中。简单的类和函数更容易编写和调试。游戏交互所需的复杂行为是在将许多简单行为与有趣的逻辑结合时产生的。

本章将介绍以下功能：

- Visual Studio 的用户界面 (UI) 及其部分界面小部件的导航
- 对注释的进一步探索
- 更多函数重载
- 关于基类的更多内容
- 函数参数列表中的可选参数
- 委托函数和事件
- 类接口
- 类构造函数（再次）
- 基本预处理器指令
- 异常
- 泛型
- 事件
- Unity 3D 友好类
- 析构函数
- 并发和协程，甚至线程！
- Dictionary、栈和队列类型
- 回调
- Lambda 表达式
- 访问器或属性

## 7.2 复习

在上一章中，我们研究了一些有趣的材料。我们能够用一些新功能重载常规 + 和 - 运算符。我们研究了在函数中使用参数列表并编写循环的几种新方法。

有一些值得提及的其他概念。有几篇关于将对象分配到栈或堆的在线文章。堆是按顺序构建的，但不会经常重新排列。当对象添加到堆时，堆的大小会增长。当对象被销毁时，它们会在堆中留下空洞。这会在未删除的对象之间留下空隙。假设我们有 100 个内存空间，对象 A 占用地址 1 到 20，B 占用 21 到 40，C 占用 40 到 60。当对象 B 被移除时，21 到 40 的空间为空，位于 A 和 C 之间。如果新对象 D 只比 20 个空间大一点，比如说 22，它需要在末尾找到下一个最大的位置，因此 D 使用 61 到 82。如果创建另一个对象 D，我们就没办法了，游戏会因内存不足而停止运行。

然而，栈是根据代码的执行方式更有组织的。当启动 for 循环时，int i = 0; 参数总是被压入栈顶；一旦不再需要，它就会被弹出，为下一个对象添加到栈中腾出空间。

归根结底，内存管理是你安排数据的结果。只要你使用 struct 来传递大量复杂数据，你很可能会将它们分配到栈中。通过实例化太多类，你将自己暴露在堆中，这最终可能导致内存问题。如果在类中传递栈，就会出现问题，在这种情况下，你仍然在堆中工作。

### 7.2.1 向前迈进

我们不想将经验局限于刚刚学完的课程。在 C# 的有趣部分，还有很多东西需要学习。在本章中，我们将学习如何让 C# 听从我们的指挥。或者至少，我们将了解一些更复杂概念的样子。

我们将了解函数如何可以有不同数量的参数。我们甚至会学习如何让变量成为一个函数。接口是类的特殊部分，作为其他类遵循的模板。然后我们将探讨这些接口的一些更有趣的用途。

稍后，我们将探讨数组处理的一些更多可能性，以及一些使数组更易于管理的简单技巧。在处理数组时，接口再次发挥作用。毕竟，计算机擅长的很多事情就是遍历长长的数据列表。

说到数据，因为并非所有数据都相同，我们需要学习如何使函数更能接受不同类型的数据，并仍然按我们预期的方式工作。我们可以将函数泛化，以便在几乎任何类型的数据上操作。

在此之后，我们将完成 C# 工作原理的一些功能，然后继续学习如何充分利用 C#。后续章节中的许多课程可以迁移到其他语言。委托和 Lambda 函数等现代功能在许多其他语言中也很常见。学习 C# 中现代功能的工作原理，对任何其他现代编程语言都有用。

编程语言既是与计算机通信，也是将你的思考过程传达给阅读你代码的另一位程序员。

## 7.3 Visual Studio

Visual Studio Community 是 Visual Studio 软件的免费版本，该软件由微软开发了几十年。早期版本的 Unity 3D 捆绑了 MonoDevelop，如果你想尝试，它仍然是一个选项。

Visual Studio 安装程序应用程序有助于安装插件和组件。其中一个组件是使用 Unity 进行游戏开发的插件。除了 Unity 之外，还有许多其他插件可用。





单独的组件支持使用 C++、Python 和 F# 进行开发。这也支持 Web、机器学习和数据库软件开发。

## 移动与游戏 (4)

![](img/c2d973d966e3bd0374c67db0671bafd0_461_0.png)

Visual Studio 的优势在于面向广泛受众，可让你创建远不止 Unity 3D 的软件。另一个选择是 Visual Studio Code，这是 Visual Studio 的轻量级版本，最初面向 Web 开发。你可以在计算机上并排安装多个集成开发环境 (IDE)。要选择从 Unity 启动哪个 IDE，请打开首选项面板：

![](img/c2d973d966e3bd0374c67db0671bafd0_461_1.png)

在此处选择已安装的编辑器，如果不在列表中，则需要选择“浏览”并找到你打算用于编辑脚本的应用。

使用类似 Visual Studio 的 IDE 软件相较于纯文本编辑器的主要优势是一个名为调试器的功能。除此之外，还有语法高亮、自动补全和语法错误检查等功能。调试器允许你观察变量随游戏中的实时值更新，并逐行查看代码，以便在错误发生时发现它们。

在接下来的章节中，我们将介绍 IDE 的一些更有用的功能，因为这是成为熟练游戏开发者的重要部分。调试器也非常有助于以更直观的方式了解你的代码在做什么。

### 7.3.1 调试器

当你的代码编译后，游戏在编辑器中运行，但你仍然得到意外结果；这时该怎么办？调试器可以让你看到代码的实际运行情况。Visual Studio 能够在游戏运行时直接连接到 Unity 3D 编辑器，并在执行你编写的每一行代码时暂停游戏。

让我们来看看这是如何工作的。

### 7.3.2 Mono 历史

Mono 是开源、免费使用的软件。Mono 是 .NET Framework 的一个实现。Microsoft 将其针对 C# 语言的 .NET Framework 基于欧洲标准化信息和通信系统协会 (ECMA)。与许多欧洲缩写一样，由于语言翻译，这些字母与缩写中的单词无关。

用于在 Unity 中构建游戏的组件包括 C# 语言版本和 .NET 运行时版本。语言和 .NET 都有不同的更新计划和版本号。截至 2018 年 10 月，.NET 已更新至 4.7.2 版，因此 Unity 支持 4.x 版本以跟上最新功能。C# 同时在 2018 年 5 月发布了更新，将其提升至 7.3 版，以匹配最新 .NET 支持的功能。

尽管这可能看起来令人困惑，但 Unity 的工程师现在正努力使其 Unity.NET 运行时版本保持最新。2017 年之前情况并非如此。Unity 当时使用的是 Mono 运行时，它落后于官方标准，因此多年来 Unity 一直停留在 .NET 2 版本，许多编程语言功能被省略。幸运的是，情况不再如此。

Mono 编译器最初由 Miguel de Icaza、Ravi Pratap、Martin Baulig 和 Raja Harinath 开发。该编译器还有许多其他贡献者帮助改进和标准化其内部工作方式。每年都会持续添加许多改进。

Unity 使用其自己的 .NET 运行时。Unity 的最新版本与 C# 语言的最新功能兼容。在查看跨平台兼容性时，有几点需要牢记。既然你正在学习 C#，你将能够使用新的语言技能为几乎每个现代平台构建应用，但需注意一些限制。

为保持跨平台兼容性，Unity 3D 使用 Mono 4.x，尽管这是最近新增的功能。正是这种广泛的平台兼容性使 Unity 3D 能够支持几乎所有形式的分发，包括浏览器、手机以及最常见的 PC 操作系统。

另一种常用框架是 Oracle Systems 的 Java。Java 有多种不同形式，支持多种不同设备，包括 Blu-ray 播放器和其他更具体的嵌入式系统。由于 Apple 的严格平台要求，Java 在很大程度上被禁止在 iOS 上使用。由于这一限制，C# 是开发移动游戏的更好选择。如果你打算专门为 iOS 编写程序，则需要学习 Objective-C 或 Swift。这些语言仅限于 Apple 产品。

编写代码后，编译器会解释代码并将其转换为机器可读语言。编译器首先将人类可读的代码解析或转换为一种称为中间语言的计算机可读格式。

解析代码后，会对其进行错误和语法扫描。通过此步骤后，会应用各种优化。在此转换过程中，会省略冗余注释、不可达代码和未使用的变量。最后，生成中间语言，然后将其转换为特定于中央处理器 (CPU) 和操作系统的机器代码。

在 Unity 3D 中，C# 编译器最终会构建一个在游戏开始前编译的文件。此库的工作方式类似于你在自己的 C# 代码中包含的库。因为为 Unity 3D 编写的代码基于 MonoBehaviour，Unity 3D 能够与你的代码建立连接。

你可能已经习惯了这样一个事实：一个操作系统通常无法运行为另一个操作系统构建的应用程序。例如，你无法在 PC 上原生运行为 Android 构建的应用程序。更困难的是完全模拟另一种 CPU 架构。这是因为编译器生成的二进制可执行文件需要预先知道将你的语言转换成什么。

## 7.4 函数重载

从编程角度来看，重载是指使用相同的函数名但不同的参数值。到目前为止，函数在编写后只有一个用途。这与我们给函数的参数最直接相关。例如，请考虑以下内容。

### 7.4.1 函数深入探讨

打开 FunctionOverloading_Scene 并找到附加到 FunctionOverloading 游戏对象的脚本。如果我们暂时考虑以下代码，看起来我们正在尝试编写一个函数，该函数返回传入参数的数值的一半。

```
void UseDifferentFunctions()
{
    int a = 8;
    float b = 7f;
    int halfA = HalfInt(a);
    float halfB = HalfFloat(b);
    Debug.Log("halfA: " + halfA + " halfB: " + halfB);
} // halfA: 4 halfB: 3.5

int HalfInt(int a)
{
    return a / 2;
}

float HalfFloat(float a)
{
    return a / 2;
}
```

函数 HalfInt() 接受一个 int 并返回该 int 值除以 2 的结果。HalfFloat() 接受一个 float 值并返回其参数值的一半的 float。

如果我们想为两者使用相同的函数名，那将更容易记住函数名。函数名 HalfValue() 比 HalfInt()、HalfFloat()、HalfDouble() 以及我们可能想要二等分的任何其他内容更容易记住。我们实际上可以使用函数重载非常轻松地做到这一点。

### 7.4.1.1 基本示例

```
void UseFunctionOverloading()
{
    int a = 8;
    float b = 7f;
    int halfA = HalfValue(a);/* */
    float halfB = HalfValue(b);/* */
    Debug.Log("halfA: " + halfA + " halfB: " + halfB);//
    // halfA: 4 halfB: 3.5
}/* */
int HalfValue(int i) // a is an int so it uses this version
{
    return i / 2; //
}/* */
float HalfValue(float f)
{
    return f / 2f;
}
```

这段代码可能看起来有点别扭，因为在我们的学习中，一旦标识符被使用，就不能再用于不同的目的。在 C# 中，我们可以对函数这样做。这是允许这样做的少数几个地方之一。在许多情况下，返回值会相同，以避免来自同名函数的意外返回类型。






/* Both return int, but use different parameters */
// uses a float
/* HalfToInt(float f)
{
     return (int)f / 2;
}
// uses an int
/* HalfToInt(int i)
{
     return i / 2;
}

在这种情况下，两个函数的输入参数和返回值都匹配。唯一的区别在于值的计算方式。在这种情况下，C# 会抱怨这两个函数没有区别。

```
int HalfFull(int i)
{
    return i / 2;
}

int HalfFull(int i)
{
    return i * 0.5f;
}
```

## 7.4.2 函数签名

在这里，我们两次编写了相同的函数，但这次收到了函数已定义的错误！事实上，是的，它之前已经定义过一次。函数不仅由其标识符定义，还由其参数定义。函数名及其参数列表合称为签名。

返回类型不是函数签名的一部分。以下代码片段最能说明这一点。

```
int ReturnValue()
{
    return 1;
}
// return value doesn't count
// as a part of the signature
float ReturnValue()
{
    return 1f;
}
```

不幸的是，C# 不够智能，无法理解我们在这里要求的是两个不同函数中的一个。因为在查看函数签名时不包括返回类型，所以这两个函数在 C# 看来是相同的。上面的代码片段会导致错误。

## 7.4.3 不同的签名

迄今为止，上述示例中我们使用了单个参数。情况不必如此。我们可以使用所需的任意数量的不同参数。

```
public static int Overloaded()
{
    return 1;
}
public static int Overloaded(int a)
{
    return a + 1;
}
public static float Overloaded(int a, float b)
{
    return a / b;
}
public void UseOverloads()
{
    int a = Overloaded();
    int b = Overloaded(1);
    float c = Overloaded(1, 3f);
    Debug.Log("a: " + a + " b: " + b + " c: " + c);
}
```

上述代码在函数 Overloaded() 的第一个版本中不使用参数；接着是一个单独的 int，然后我们使用一个 int 和一个 float。然而，这三个版本都有返回值。我们可以对 ref 和 out 做同样的事情吗？让我们将以下代码添加到上述提到的函数版本中，看看接下来会发生什么。

```
public static void Overloaded(int a, ref float b)
{
    b = (float)a / 3;
}
```

重要的是要记住，有两个以 int 开头并使用 float 的 Overloaded 函数。

```
float d = 7; /* initialized to 7 */
Overloaded(3, d); /* doesn't use ref in signature */
Debug.Log("d: " + d); /* doesn't change from initialized version */
// d: 7
Overloaded(3, ref d); /* this one uses ref which is a different signature */
Debug.Log("d: " + d); /* d has been modified by ref */
// d: 1 /* prints 1 since it's been modified 3/3 */
```

一个 int 后跟一个 float 将使用与 int 和 ref float 不同的 Overloaded 函数版本。

```
public static double staticDouble;
public static void Overloaded(double d)
{
    staticDouble = d;
}
```

同样，重要的是要记住，使用不带 f 的 9.0 表示 double 9.0 而不是 float 9.0f。因此，当你使用以下内容时：

```
Debug.Log("staticDouble: " + staticDouble);
// staticDouble: 0
Overloaded(9.0);
Debug.Log("staticDouble: " + staticDouble);
// staticDouble: 9
```

我们得到了预期的结果：一个重载为使用 double 而不是 float 的函数。函数签名是函数名和参数列表。为了使函数重载工作，我们可以使用相同的函数名，但重载要求每个函数具有相同的名称但不同的参数列表。

这为什么如此重要；使用相同的名称但不同的结果不会最终令人困惑吗？如果意图保持不变，这很容易调和；我们将在本章结束前了解这如何工作。

## 7.4.4 综合运用

通过创建带有重载的函数，在使用相同函数名时我们可以为自己提供一些选项。对函数进行极少的更改，就有可能在不增加复杂性的情况下使我们的代码更加灵活。

```
GameObject CreateObject()
{
    GameObject g = GameObject.CreatePrimitive(PrimitiveType.Cube);
    return g;
}
GameObject CreateObject(PrimitiveType primitive)
{
    GameObject g = GameObject.CreatePrimitive(primitive);
    return g;
}
GameObject CreateObject(PrimitiveType primitive, Vector3 position)
{
    GameObject g = GameObject.CreatePrimitive(primitive);
    g.transform.position = position;
    return g;
}
void UseCreateObject()
{
    GameObject a = CreateObject();
    // makes a cube
    GameObject b = CreateObject(PrimitiveType.Capsule);
    // makes a capsule
    Vector3 position = new Vector3(0, 0, 1f);
    GameObject c = CreateObject(PrimitiveType.Sphere, position);
    // makes a sphere at x:0, y:0, z:1
}
```

此代码示例是为分配给场景中对象的 Example.cs 创建的。我在 Unity 3D 编辑器的空新场景中将其分配给了 Main Camera。CreateObject() 有三个版本，每个版本都有不同的签名。在 UseCreateObject() 函数中，每个版本都用于演示从无参数到两个参数。当然，你可以添加你认为可管理的任意数量的参数。

![](img/c2d973d966e3bd0374c67db0671bafd0_467_0.png)

图像中的对象将基于我们刚刚编写的三个函数在场景中创建。我们可以在 Start() 函数中访问分配为 a、b 和 c 的三个对象，因此可以在 Start() 函数中对它们进行更多更改。

## 7.4.5 不完全递归

函数重载变得有趣的地方在于，当函数引用其自身的重载版本时。这里的逻辑是，函数可以以两种不同的形式之一被访问，而无需编写另一个函数。当你有一个简单的函数时，例如，使用一些调试行将单词绘制到屏幕上，就会出现这种情况。

任务从绘制一个字母开始，因此我们首先要构建一个存储字母的系统。我们还想创建一个系统，将字母的点数组集合提供给任何请求它的人。我们将从两个字母开始；其余部分我让你自己解决。

## 7.4.6 DrawWords

此 DrawWord 项目示例可与从 GitHub 下载的 Unity 3D 项目中提供的完整字母表一起使用，以及本书的其余内容，但这里我们将查看从 DrawWords C# 类中提取的较短代码片段。

```
public static Vector3[] A = new[]
{
    new Vector3(-1, -1, 0),
    new Vector3(-1, 0, 0),
    new Vector3(0, 1, 0),
    new Vector3(0, 1, 0),
    new Vector3(1, 0, 0),
    new Vector3(1, -1, 0),
    new Vector3(1, -1, 0)
};
```

```
public static Vector3[] B = new[]
{
    new Vector3(-1, -1, 0),
    new Vector3(-1, 1, 0),
    new Vector3(0, 1, 0),
    new Vector3(0, 1, 0),
    new Vector3(-1, 0, 0),
    new Vector3(0, 0, 0),
    new Vector3(1, -1, 0),
    new Vector3(-1, -1, 0)
};
```

在这里，我们查看以空间中 3D 点形式存储的两个字母 A 和 B。Vector3[] 是 Vector3 的数组，A 或 B 标识数组。它们看起来相当方正，因为每个只由几个点组成。

```
public static Vector3[] ToVectorArray(char c)
{
    switch (c)
    {
        case 'A':
            return A;
        case 'B':
            return B;
        OtherLetters
    }
}
```

在同一个类中，ToVectorArray 根据传入的 char 类型返回哪组点。我们稍后将了解什么是 char。

```
public static void DrawWord(char c, float scale, Vector3 position, Color color)
{
    Vector3[] lines = ToVectorArray(c);
    for (int i = 1; i < lines.Length; i++)
    {
        Vector3 start = (lines[i - 1] * scale);
        start.x *= spacing;
        Vector3 end = (lines[i] * scale);
        end.x *= spacing;
        Debug.DrawLine(start + position, end + position, color);
    }
}
```

在上述代码中，函数 DrawWord() 接受一个 char c，以及 scale、position 和 color。然后它使用 ToVectorArray 函数请求要绘制的线条。一旦向量被分配给名为 lines 的数组，for() 循环将遍历每个线段。

char 类型是 character 的缩写。char 是字符串中的单个字符。或者说，字符串是 char 的数组。char 只能是字母、数字或符号；当我们使用 "hello" 时，我们正在组装 char 来组成一个单词。

为了可读性，我们在 for 循环中创建 start 和 end 两个 Vector3。这会获取前一个 Vector3 并将其分配给 start。这里一个重要但有些不太明显的步骤是，循环应从 int i = 1; 开始，而不是 0。线条的开始是 lines[i-1]，这意味着如果循环从 i = 0; 开始，第一个线条点将是 lines[-1]，这会导致索引超出范围错误。请记住，数组总是从 0 开始。

此函数不仅用于绘制单个字母。相反，我们将使用以下代码编写完全相同函数的另一个版本：

```
public static void DrawWord(string word, float scale, Vector3 position, Color color)
{
    //convert to uppercase first
    string uletters = word.ToUpper();
    char[] letters = uletters.ToCharArray();
    if (letters.Length > 0)
    {
        for (int i = 0; i < letters.Length; i++)
        {
            float offset = (i * scale);
            Vector3 offsetPosition = new Vector3()
            {
                x = position.x + offset,
                y = position.y,
                z = position.z
            };
            DrawWord(letters[i], scale, offsetPosition, color);
        }
    }
}
```

同一函数的这个版本做了几件事。首先，我们更改了函数的签名，这意味着第一个参数不再是 char c，而是使用 string word。这以这样的方式更改了签名，使得这个 DrawWord() 函数现在是第一个 DrawWord() 函数的重载版本。我们应该将 string word 转换为大写。这种转换为大写


有必要将任何小写字母转换为大写，以便 ToVectorArray() 函数能够将每个字母转换为向量数组。一旦我们使用 string uLetters = word.ToUpper() 将类似 "abba" 的字符串转换为 "ABBA"，我们就准备好进行下一步了。

要将此字符串转换为字符数组，我们使用语句 char[] letters = uLetters.ToCharArray()，其中 string 中的 ToCharArray() 函数返回一个大写字符数组。只要数组返回至少一个结果，我们就继续进入下一个 for 循环。

在这个 for 循环中，我们从 char 数组的开头开始。为了防止字母重叠堆叠，我们创建一个偏移量，以便每个字母可以从新位置开始。这是通过 float offset = (i * scale) 完成的，然后我们使用它来创建一个新的 offsetPosition Vector3。offsetPosition 的 x 是唯一需要此 offset + position.x 的地方；y 和 z 将直接使用函数开头的参数。

当在函数中使用函数的重载版本时，我们使用 char 参数 DrawWord(letters[i], scale, offsetPosition, color)，其中 letters[i] 向函数传递的是 char 而不是 string。将自动使用重载版本。

要查看我们的代码实际运行效果，请在 Unity 编辑器的新场景中将 DrawWords.cs 类作为组件添加到 Main Camera。

```
void UseDrawWords()
{
    DrawWords.DrawWord("Words Are Being Drawn", 1, Vector3.zero, Color.red);
}
```

```
private void Update()
{
    UseDrawWords();
}
```

在 Update() 函数中，我们调用 UseDrawWords()。在该函数中，我们使用 Vector3.zero 在原点调用 DrawWord() 来绘制单词，scale 为 1，颜色为 Color.red，这样它们更容易看到。

![](img/c2d973d966e3bd0374c67db0671bafd0_470_0.png)

Letters 类在同一文件中添加在 DrawWords 类之后。请确保 Game 视图右上角的 Gizmos 按钮已打开；否则，Debug.DrawLine() 函数将不会在 Game 视图面板中可见。

## 7.4.7 我们学到了什么

上述讨论也可作为代码可移植性的一个有趣示例。Letters 类是自包含的，除了用于 Vector3 数据类型和 Debug.DrawLine() 函数的 UnityEngine 之外，不依赖任何其他内容。当你想要在不同函数中使用相同的函数时，函数重载应该是自然而然的事。这也意味着你可以简单地使用 DrawWord("A", 1.0f, Vector3.zero, Color.red); 来绘制单个字符。

## 7.5 访问器（或属性）

封装是任何类的重要属性。如果你希望在调试任何东西时保持理智，保护类免受误用至关重要。请考虑以下类：

```
class MyNumberProperty
{
    public int PositiveNumbersOnly;
}
```

public int PositiveNumbersOnly 对任何想要进行更改的人都开放。大部分情况下，这完全没问题。任何对象都可以随时进入并更改 MyNumberProperty 类中存储的 PositiveNumbersOnly 值。这包括将正数更改为负数。如果正数对于 MyNumberProperty 的任何函数都至关重要，我们可能会开始遇到问题。为了保护这个数字，你可以使用以下内容：

```
class MyReadOnlyProperty
{
    public readonly int PositiveNumbersOnly;
}
```

此语句将 PositiveNumbersOnly 的读写能力更改为只读。这也意味着存储该值的类本身也不能自由更改该值。从类外部也不允许更改该值。设置该值的唯一时间是在构造函数中创建时。

```
class MySetOnceNumbers
{
    public readonly int ReadOnlyOne = 1;//set on initialization
    public readonly int SetByParamOnCreation;
    public readonly int SetOnCreation;

    /* Constructor */
    MySetOnceNumbers(int numberParameter)
    {
        /* Set once by parameter */
        SetByParamOnCreation = numberParameter;
        /* Set by assignment in constructor */
        SetOnCreation = 7;
    }
}
```

此示例展示了设置 readonly 值的三种方式。第一种是 ReadOnlyOne，它在初始化时赋值。这成为一个硬编码值，即编写代码后不允许更改的值。第二种值 SetByParamOnCreation 是在实例化类时通过参数中的值设置的。一旦类被实例化，该值就不能更改了。最后一种是 SetOnCreation，它在构造函数中作为硬编码值赋值。一旦赋值，就不能再更改了。

如果我们想要在内部保护一个值，应该将其设为私有，然后创建一个公开可用的版本，其中包含一些检查以阻止我们不想要的值。

```
class MyPositiveAccessor
{
    /* This value isn't visible
    /* outside of this class
    /* this is internal to this
    /* class alone.
    /* */
    private int privatePositiveNumber;

    /* This value is visible
    /* outside of the class.
    /* */
    public int publicPositiveNumber
    {
        get
        {
            return privatePositiveNumber;
        }
        set
        {
            if (value >= 0)
            {
                privatePositiveNumber = value;
            }
            else
            {
                privatePositiveNumber = 0;
            }
        }
    }
}
```

这里我们有一个名为 privatePositiveNumber 的私有值和一个名为 publicPositiveNumber 的公开值。我们计划在类内部使用其中一个，而将另一个公开可用。假设正数的值永远不应该是负数。为了防止 privatePositiveNumber 被错误地设置为负数，访问器允许在 publicPositiveNumber 的 set 参数中加入逻辑，以保持有效值。

### 7.5.1 值

代码中 privatePositiveNumber = value; 的位置很重要。value 关键字是 privatePositiveNumber 被赋值的输入。在使用 get{} set{} 表示法时，value 就像一个接球手的手套，用来接收传入的数据。这涵盖了进入变量的任何值。这可以是一个结构体、一个字符串，或者任何东西，只要类型匹配即可。

### 7.5.1.1 基本示例

在最简单的形式中，get;set; 表示法可以如下简单：

```
class GetSet
{
    public int MyInt{get;set;}
}
```

```
void UseGetSet()
{
    GetSet getset = new GetSet();
    getset.MyInt = 10;
    Debug.Log("getset.MyInt: " + getset.MyInt);
    // "getset.MyInt: 10"
}
```

此时，public int myInt; 和 public int myInt{get;set;} 之间没有区别；两者的操作本质上相同。我们在这里开始构建一个简单的系统，允许我们为值的赋值添加一些逻辑。

为了充分利用访问器，我们需要有两个版本的变量：公共访问器和一个在类范围内保持私有的值。这确保了一定程度的封装，定义了面向对象编程的核心。

```
class GetSetWithValues
{
    private int privateInt;
    public int publicInt
    {
        get
        {
            return privateInt;
        }
        set
        {
            privateInt = value;
        }
    }
}
```

上述代码有一个私有 int privateInt 和带有访问器的公共 int publicInt。这是定义变量的标准表示法，用于创建干净封装的类。这也与之前的 {get;set;} 操作相同，只是其理念是将来自公共变量的传入数据值重定向到类内部隐藏的私有变量。

### 7.5.2 Set 事件

访问器的一个优势是能够为数字的设置添加逻辑。除了逻辑之外，还能够引发事件。与之前的第 7.5.1 节一样，我们将向 GetSet 类添加委托和事件。在访问器的 set 元素内部，我们将检查是否有委托给处理程序的函数，然后引发事件。





```csharp
class GetSetWithEvent
{
    private int privateInt;
    public int publicInt
    {
        get
        {
            return privateInt;
        }
        set
        {
            if (value <= 0)
            {
                privateInt = 0;
            }
            else
            {
                privateInt = value;
                if (IntSetEvent != null)
                {
                    IntSetEvent(privateInt);
                }
            }
        }
    }
    public delegate void SetIntEventHandler(int i);
    public event SetIntEventHandler IntSetEvent;
}
```

```csharp
void UseGetSetWithEvent()
{
    GetSetWithEvent getset = new GetSetWithEvent();
    getset.IntSetEvent += OnIntSet;
    getset.publicInt = 7;
    getset.publicInt = -13;
}
```

```csharp
void OnIntSet(int i)
{
    Debug.Log("OnIntSet Called: " + i);
}
```

上述代码实例化了新类，然后将 OnIntSet() 函数添加到 GetSetWithEvent 类中的 getset.IntSetEvent。一旦在下一行设置了值，我们将从控制台获得以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_474_0.png)

设置值的这一结果非常有用。仔细查看事件是如何引发的，能让我们对这个事件的用途有一些想法。

```csharp
if (IntSetEvent != null)
{
    IntSetEvent(privateInt);
}
```

当事件引发时，我们传入 `privateInt` 的值。这意味着每当设置 `privateInt` 时，我们都会将新值传递给事件。因此，如果 `privateInt` 设置为 7，事件会在知道新值 7 的情况下引发。如果值设置为负值，则事件会再次以值 0 引发。一旦为受保护变量创建了适当的访问器，我们就可以用新设置做一些更多技巧了。

## 7.5.3 只读访问器

编写类时，防止某些值被意外设置通常是个好主意。如果变量的值是由函数计算得出的，则无法设置该变量。在这些情况下，我们需要将该变量设为只读访问器。

```csharp
class GetSetReadOnly
{
    public int Int;
    // Read only value
    public int doubleInt
    {
        get
        {
            return Int * 2;
        }
    }
}
```

`GetSetReadOnly` 类中的上述代码有一个简单系统，用于获取 `Int` 值两倍的值。还要注意，访问器中不包含 `set`。如果我们尝试用类似 `doubleInt = 2;` 的方式设置 `doubleInt`，将会得到以下错误：

![](img/c2d973d966e3bd0374c67db0671bafd0_475_0.png)

通过省略 `set`，我们将 `doubleInt` 变成了只读变量。这对变量的效果与 `readonly` 访问器类似。区别在于，类在初始化后仍可以在内部对该值进行更改。

```csharp
GetSetReadOnly getset = new GetSetReadOnly();
getset.Int = 7;
Debug.Log("getset.doubleInt: " + getset.doubleInt);
```

这段代码产生以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_476_0.png)

这些带有 get;set; 的示例可以扩展到各种有用的技巧。我们可以保护内部值免受不良值的影响。当值更改时，我们可以引发事件。并且，通过从访问器中省略 set;，我们可以使值变为只读。

## 7.5.4 简化

从类获取信息有几种选择。使用访问器时，在从类或结构体请求值时，我们可以省略括号的使用。

```csharp
struct AccessorStruct
{
    private int privateInt;
    public int publicInt
    {
        get
        {
            return privateInt;
        }
        set
        {
            privateInt = value;
        }
    }
    public int GetInt()
    {
        return privateInt;
    }
    public void SetInt(int i)
    {
        privateInt = i;
    }
}
```

对于上面的结构体，我们有几种选择。可以通过访问器或一对函数来设置结构体中 privateInt 变量的值。可以使用 SetInt(3); 或 publicInt = 3 将 privateInt 的值设置为 3。在实践中这看起来如何：

```csharp
AccessorStruct accessorStruct = new AccessorStruct();
accessorStruct.publicInt = 3;
Debug.Log("accessorStruct.publicInt: " + accessorStruct.publicInt);
// accessorStruct.publicInt: 3
accessorStruct.SetInt(7);
Debug.Log("accessorStruct.GetInt(): " + accessorStruct.GetInt());
// accessorStruct.GetInt(): 7
```

`publicInt = 3` 的简单性意义重大。这是我们习惯看到的表示法；然而，由于访问器的特性，我们对访问器逻辑中可以执行的操作有很大的控制权。

## 7.5.5 我们学到了什么

访问器之所以有用，有很多原因。它们提供了已经被大量覆盖的功能，尽管是在一个更简单的系统中。访问器为我们提供了许多能力。我们将探索一些其他让编码更容易的技巧。

C# 中的许多技巧都是为了让你的工作更轻松。便利性不仅仅带来简单性。如果一个技巧让事情变得更容易，那么你就可以做出更重要的决策。与其纠结于函数名和参数，你可以专注于游戏玩法。毕竟，如果你在制作游戏，你最不想做的事情就是把所有时间都花在重写代码上。

## 7.6 基类：再次审视

当我们开始使用继承，并将 `virtual` 和 `override` 等关键字添加到函数上时，我们就在类的使用上增加了许多新的复杂层次。我们编写这些类成员的方式很大程度上取决于我们希望它们如何被使用。

取决于你与谁合作，你可能会发现自己的代码被以意想不到的方式使用。当你编写了具有相似标识符的函数时，这种情况经常发生。甚至误用函数名也可能是造成大量混淆的原因。

最初保持代码有条理取决于你；然而，考虑到紧迫的截止日期和不良的睡眠习惯，这并不总是可能的。你可以添加描述性注释，但这些注释往往被忽略。你的最佳选择是完全不允许其他代码看到变量和函数，从而防止错误悄悄进入。

这个话题引发了这样一个问题：为什么需要这些技术中的任何一个。继承是一种系统，你可以编写一个基类，并让该类的变体扩展功能。其意图是创建一个允许共享一组基础级函数的系统。基于已编写的内容，你可以对该功能进行添加或变体。

首先，我们将看看构建一些不派生或基于 MonoBehaviour 的类。这使它们成为常规 C# 类，不受 Unity 3D 中大多数 C# 类通常看到的常规 `Update()` 和 `Start()` 行为的影响。

Unity 3D 的 `MonoBehaviour` 不是抽象类，这意味着我们不能基于它创建抽象类。抽象类确定每个派生类都需要实现和使用的必要数据集合。要了解基类如何为我们完成一些工作，我们将查看附加到同名游戏对象上的 BaseClassesAnotherLook_Scene 中的 BaseClassesAnotherLook 脚本。

### 7.6.1 泛化——基类

泛化允许我们为类创建一些广泛的用例，然后以后允许更具体的用例。一般来说，如果你正在开发一款带有怪物图鉴的游戏，仍然会有许多共享属性。如果我们的行为仅仅是向前移动并向左或向右转弯，我们可以添加一些允许此操作的变量，并为它们命名。

一个好的基类将包含一些原始变量，但同时提供构建我们想要的行为类型的系统。这几乎就像在编写代码之前就写好代码，但至少你可以在类之间跳转并在必要时进行更改。对于我们的下一个行为，我们希望一些由两个数字驱动的通用形状：前进速度和转弯速度。除此之外，对象应该有一组非常最小的指令，以防止对其活动进行不必要的干预。





```
public abstract class BaseClass
{
    BaseProperties
    BaseFunctions
}
```

BaseClassesAnotherLook.cs 脚本是一个详细的类。由于我们没有通常的从 MonoBehaviour 继承的对象，因此需要这些数据。你可以在源代码中查看其完整内容，此处已折叠。由于我们不得不从头生成大量这些信息，因此需要在不同的数据成员周围添加一些访问器和其他保护措施，以确保不会发生任何意外情况。

```
public virtual void Speak()
{
    Debug.Log("Base Hello.");
}
```

作为抽象类，没有任何内容被实现。我们有一个名为 Speak() 的函数，它会输出 "Base Hello."。其他所有内容都已打桩，以确保任何继承自 BaseClass 的类都有大量工作要做。第一个区域已为许多受保护和私有变量设置好。

在上面的类中，我们使用了 abstract 关键字以及 virtual。在许多情况下，我们可能会预先添加许多变量，以防将来需要。这些变量可以在需要时声明，或者我们可以留下一堆占位符，认为以后可能会用到它们。通常，最好是在需要时创建它们，并决定它们是否特定于子类，之后再将其移入父类。然而，在这个示例中，可以看到可以向此类添加任意数量的变量以供以后使用，即使它们并非所有子类都需要使用。

通过为这些变量创建访问器，我们在变量的设置方式和谁可以设置它们之间建立了一道屏障。受保护的变量仅对类的兄弟类可访问。其他试图更改这些类移动模式的类必须通过函数来更改这些变量。它们无法直接通过点运算符访问这些变量。

在基类之后，我们有一个继承自基类的 ChildA 类。此处简要展示：

```
public class ChildA : BaseClass
{
    #region ChildA_Properties
    protected GameObject Me;
    protected Mesh m_Mesh;
    protected MeshRenderer m_MeshRenderer;

    public override bool Equals(object obj)...
    public override int GetHashCode()...
    #endregion
    public override void Initialize(MeshFilter meshFilter, Material material)...
    public override void MoveForward(float speed, float turn)...
    public override void Speak()...
    public override string ToString()...
    public override void UpdateChild()...
}
```

这个类有两个重要函数：MoveForward() 和 ChildUpdate()。由于我们绕过了 MonoBehaviour 类，因此无法使用其中任何一个。同样重要的是，我们有一个 Initialize() 函数，它取代了 Start() 的功能。

## 7.6.2 专门化

```
public override void Initialize(MeshFilter meshFilter, Material material)
{
    MeshFilter = meshFilter;
    Material = material;
    Me = new GameObject(this.ToString());
    Mesh = meshFilter.mesh;
    MeshRenderer = Me.AddComponent<MeshRenderer>();
    MeshRenderer.material = Material;
    MeshFilter = Me.AddComponent<MeshFilter>();
    MeshFilter.mesh = Mesh;
}
```

Initialize() 函数有两个参数：meshFilter 和 material。这些参数随后应用于新的 GameObject Me。ChildA 开始在 BaseClass 之上添加专门化层的地方就是这里。每当我们添加基类中不存在的新属性或行为时，就会使用“专门化”这一术语。基类应尽可能通用。在我们的例子中，我们的基类称为 BaseClass，只是为了不让我们忘记。

当我们向第二个 ChildB 添加额外行为时，我们有另一个机会添加另一层专门化。在以下示例中，我们向 Material 属性添加了颜色。

```
public class ChildB : ChildA
{
    #region ChildB properties
    private Color mColor;
    public Color MyColor
    {
        get { return mColor; }
        set { mColor = value; }
    }
    #endregion

    public override void Initialize(MeshFilter meshFilter, Material material)
    {
        base.Initialize(meshFilter, material);
        this.MyColor = new Color(1, 0, 0, 1);
        m_MeshRenderer.material.color = this.MyColor;
    }
}
```

## 7.6.3 基类

随着新类相互派生，它们只需要越来越小的调整来获得附加功能。专门化仅在基类及其下方的任何类之上添加薄薄的额外代码层。当从已有一些重要函数的类派生时，有一些重要变化需要注意。

```
public override void Initialize(MeshFilter meshFilter, Material material)
{
    base.Initialize(meshFilter, material);
    this.MyColor = new Color(1, 0, 0, 1);
    m_MeshRenderer.material.color = this.MyColor;
}
```

在 override void Initialize() 函数中，第一行是 base.Initialize(mesh, material); 这里有一些重要的新技巧需要检查。当在函数中调用 base 关键字时，这表明我们正在告知 C# 我们想要执行该代码之前层中已经完成的操作。我们可以探索 base.Initialize() 正在执行的操作，看看代码是什么样子。

base 关键字告诉 C# 在点运算符之后执行父类的函数版本。上面的代码是该函数在 Unity 3D 中的样子。多亏了 base.Initialize()，我们完成了等效的工作，而无需担心任何类型。如果不调用 base.Initialize()，我们将失去网格材质和 gameObject 创建及设置过程。

ChildB 基于 ChildA，ChildB 基于 BaseClass。这意味着 ChildB 和 ChildA 互相关联，因为它们都派生自 BaseClass。这意味着我们可以将它们都视为 BaseClass 对象。如果我们查看 ManageChildren.cs 类，将看到以下代码：

```
public MeshFilter ChildMesh;
public Material ChildMaterial;
BaseClass[] children;

public void Initialize()
{
    children = new BaseClass[2];
    children[0] = new ChildA();
    children[0].Initialize(ChildMesh, ChildMaterial);
    children[1] = new ChildB();
    children[1].Initialize(ChildMesh, ChildMaterial);
}
//Update is called once per frame
private void Update()
{
    for (int i = 0; i < children.Length; i++)
    {
        children[i].MoveForward(i * 0.1f + 0.1f, i * 3.0f + 1.5f);
        children[i].UpdateChild();
        children[i].Speak();
    }
}
```

这个类派生自 MonoBehaviour，我们可以使用 Start() 和 Update() 函数。值得注意的是，这是我们添加代码的场景中唯一基于 MonoBehaviour 的活动类。在 ManageChildren 类中，我们有一个 BaseClass[] 数组和一个名为 children 的标识符。这意味着该数组可以接受任意数量的 BaseClass 类型对象。

在 Start() 函数中，我们实例化 ChildA() 和 ChildB()，并将它们都分配给 BaseClass[] 数组。这是有效的，因为它们都派生自 BaseClass。由于 BaseClass 具有抽象方法 MoveForward() 和 ChildUpdate()，它们可以在 Manager 的 Update() 函数中被调用。这个 for 循环提供了一些动力，让这两个小家伙移动起来。

这也为它们提供了一个说话系统。这里重要的是 ChildA() 和 ChildB() 类是如何被锁定的。只有公开的函数对外部类可用。

```
children[i].MoveForward(i * 0.:
children[i].
children[i].
}
}
public class BaseClasses
public MeshFilter Ch
public Material Chil
void BaseClass.UpdateChild()|
Equals
GetHashCode
GetType
Initialize
MoveForward
Speak
ToString
UpdateChild
```

在 Manager 中，它们只有少数几个公开的函数或变量。除了 UpdateChild()、Initialize()、MoveForward() 和 Speak() 之外，其余函数都派生自 object。这有几个不同的好处。首先是，一旦代码开始工作，就很难被破坏。

当变量被太多对象访问时，代码就会变成意大利面条。由于选项现在受到限制，你的代码必须对类的内部进行更改，因此代码不太可能崩溃。如果我们没有为这两个子对象提供 BaseClass，我们就必须像下面这样编写代码：

```
if (FirstChild != null)
{
    FirstChild.MoveForward(0.1f, 3.0f);
    FirstChild.UpdateChild();
    FirstChild.Speak();
}

if (SecondChild != null)
{
    SecondChild.MoveForward(0.05f, -3.0f);
    SecondChild.UpdateChild();
    SecondChild.Speak();
}
```

每个都必须分别初始化和更新。这完全违背了基类的目的。仍然有一些巧妙而危险的技巧，我们可以用来为 ChildA 添加功能，而无需扩大该类可能想要变得多大的规模。

## 7.6.4 部分类

如果我们扩展一个类到足以让函数开始感到拥挤，我们可以将工作拆分到不同的 partial 类中。一个可能的原因是将所有访问器和属性存储在一个 partial 类中。另一个 partial 类可以存储受保护的函数。还有一个可以存储



Unity 特定函数。每个分部类可以位于不同的 .cs 脚本中。在团队协作时，复杂的代码合并可能会引发小问题。避免此问题的一种方法是将工作分割到多个文件中。

```
public partial class ChildC : ChildA
{
}

public partial class ChildC : ChildA
{
}
```

在 ChildC 类中，我们可以在 class 关键字前加上 partial 前缀来扩展 ChildA: BaseClass，从而得到 public partial class ChildD: BaseClass。这样我们就能为 ChildA 类添加最后时刻的功能。

```
// ChildCProperties.cs
public partial class ChildC : ChildA
{
    private float _scale;
    protected float Scale
    {
        get { return _scale; }
        set { _scale = value; }
    }
}
```

```
// ChildCFunctions.cs
public partial class ChildC : ChildA
{
    protected void SetScale(float scale)
    {
        Scale = scale;
        Me.transform.localScale = Vector3.one * Scale;
    }
    public override void Initialize(MeshFilter meshFilter, Material material)
    {
        base.Initialize(meshFilter, material);
        SetScale(2.0f);
    }
}
```

因此，假设我们需要一个系统让 ChildB 将其缩放设置为某个任意的新大小，我们可以通过将代码本地添加到 ChildB 来实现，也可以确保任何从 ChildA 派生的其他类也具备此能力。这也意味着 ChildA 也拥有该新能力。

以这种方式使用分部类往往会导致代码散落各处。这很快就会导致调试代码的痛苦夜晚。尽管在某些情况下这非常有帮助，但最好还是心中有分部类的最佳用例。

```
// ShapeProperties.cs
public abstract partial class BaseShape
{
    public enum Shapes
    {
        Cube,
        Sphere
    };
    Shapes MyShape;
}
```

```
// ShapeFunctions.cs
public abstract partial class BaseShape
{
    public abstract void SetShape(Shapes shape);
}
```

为了便于职责分离，BaseShape 已被拆分为不同的分部类。这里的概念是将属性存储在一个抽象类中，将抽象函数存储在另一个类中。当分部类被实现时，这种分离对于继承自抽象分部类的类来说是不可见的。

```
public class SomeShape : BaseShape
{
    public GameObject Me;
    public override void SetShape(Shapes shape)
    {
        switch(shape)
        {
        case Shapes.Cube:
            Me = GameObject.CreatePrimitive(PrimitiveType.Cube);
            break;
        case Shapes.Sphere:
            Me = GameObject.CreatePrimitive(PrimitiveType.Sphere);
            break;
        }
    }
}
```

同时设置基类和直接子类可以减少你需要查找代码中问题区域的位置数量。这仍然不是最佳用例；但是，在实现各种接口时，你可以为每个正在实现的接口使用不同的类作为辅助类。这当然有助于分离不同的任务。例如，假设 BaseClass 类似于以下内容：

```
// ShapeCollection.cs
public abstract partial class BaseShape : System.Collections.ICollection
{
    public void CopyTo(Array array, int index)...
    public int Count => throw new NotImplementedException();
    public bool IsSynchronized => throw new NotImplementedException();
    public object SyncRoot => throw new NotImplementedException();
    public IEnumerator GetEnumerator()
    {
        throw new NotImplementedException();
    }
}
```

IEnumerator 和 ICollection 接口都相当复杂。拥有 ShapeEnumerator.cs 和 ShapeCollection.cs 会有所帮助。每个文件的开头都与 Shape 相同，但每个文件的内容都与它们正在实现的接口相关。多亏了 Visual Studio，我们有一种快速生成所需代码的方法。

![](img/c2d973d966e3bd0374c67db0671bafd0_484_0.png)

在函数左侧的边距中有一个小灯泡图标，这是一个代码助手，我们可以在其中选择各种菜单选项，以编写实现接口所需的占位符或抽象函数。通过将不同的分部类添加到这些不同的文件中，Shape 已经变得相当大。然而，原始文件的复杂度并未增加。每个分部添加只为类的自身部分增加了复杂度。我们一直在添加的新行为都被 ChildA 和 ChildB 继承。多亏了我们简化了类按需合并的方式，这是一项可以用更少努力完成的大量工作。

通常，Unity 3D 会抱怨类名与文件名不匹配。此例外适用于不从 MonoBehaviour 派生的类。通过避免 MonoBehaviour，我们能够更自由地使用 C# 语言。分部、抽象和虚函数及类提供了大量在从 MonoBehaviour 派生时不允许的灵活性。

### 7.6.5 受保护、私有和公有

可访问性关键字包括 protected，用于帮助保护你的代码免受其他类的影响。只有相关类才能看到 protected 成员。下面我们展示了一个具有 private、protected 和 public 字符串的 Base 类。继承自 Base 的 Child 类只能看到 protected 和 public 字符串。

```
class Base : System.Object
{
    private string MyPrivateString;
    protected string MyProtectedString;
    public string MyPublicString;
}
class Child : Base
{
    void VisibleProperties()
    {
    }
}
```

为了让类对任何其他类隐藏属性，使用 private 关键字来屏蔽成员免受外部影响。protected 可访问性属性确保只有继承成员才能看到变量。一旦属性设为 public，任何人都可以看到变量。

```
partial class Half : System.Object
{
    private string MyPrivateString;
}
```

```
partial class Half : System.Object
{
    void SeesPrivates()
    {
        MyPrivateString = "";
    }
}
```

分部类可以看到自身其他部分的 private 成员。分部类仍然是同一个类，因此 private 成员是分部类所有部分的成员。private、public 和 protected 访问器属性可以应用于类的变量和函数。

### 7.6.6 我们学到了什么

为将类拆分为基类和子类成员制定严格规则很困难。这种设计行为的原因有三个。第一是通过减少重写代码的必要性来实现更快的开发。第二是为了维护。如果你在一个地方修复了代码，那么所有继承该修复的人都修复了。第三是为了代码复用。可用的代码应该到处使用。

如果你发现多个类都在查找特定对象，请创建一个查找该对象的基类，那么该基类的每个子类都将继承该代码。将类拆分为多个部分需要一些时间，因为你需要重写多个函数以适应多种专用化。每个类可能需要以不同的方式继承代码。

这通常很痛苦，但值得。不过，第二次几乎总是比第一次快。一旦你更好地了解自己最初想要做什么，将一切组织成一个干净简单的组并分支出更可靠的行为总会到来。

### 7.7 可选参数

我们一直在思考函数的工作原理以及如何通过继承和重写使它们更灵活。不同的功能不是为了增加复杂性；它们是为了增加灵活性。一旦你习惯了功能的工作原理，你就可以用更少的工作做更多的事情。这只是理解功能工作原理的问题。

希望你能跟上我们添加这些功能的飞快速度。如果不能，那么在继续之前是时候练习你所知道的内容了。这是一个相当简单的章节，为我们的 C# 工具箱添加了一个相当简单的功能。添加可选功能是我们函数中经常用到的一个简单技巧。通常，当我们声明函数时，会使用类似以下的语法：

```
void MyFunction()
{
    // some code here...
}
```





因此，我们使用了几种不同的方法来操作函数的参数列表，以便从单个函数中获得几种不同的用途。我们可以使用一些其他技巧，在进行许多更改时帮助使事情变得更容易处理。当编写代码的过程进入白热化阶段时，你将需要快速编写大量代码，并且会发现自己需要反复回去修复很多东西。

假设你编写了一个在许多不同地方出现的函数，但你想更改它。这意味着要花时间在所有使用它的地方进行修复，这可能是一项枯燥且耗时的苦差事。

因此，你编写了一个可能如下所示的函数：

```csharp
GameObject CreateACube(string name, Vector3 position)
{
    GameObject cube = GameObject.CreatePrimitive(PrimitiveType.Cube);
    cube.name = name;
    cube.transform.position = position;
    return cube;
}
```

在使用时，你可能会这样做来使用该函数：

```csharp
GameObject bobCube = CreateACube("bob", new Vector3(10, 0, 0));
Debug.Log("Created a cube named + " + bobCube.name + "at: " + bobCube.transform.position);
// "Created a cube named + bob:(10.0, 0.0, 0.0)"
```

暂且假设使用 CreateACube() 的函数修改起来工作量太大，而且我们非常懒惰。当我们需要对参数列表进行一些更改，但又不想在函数出现的每个地方都做很多更改时会发生什么？暂时，我们希望函数的所有当前用途都使用相同的代码，这意味着重写将不起作用。

假设有一个请求要求对 CreateACube() 函数进行根本性更改，这告诉我们需要添加第三个参数来设置立方体的缩放；我们有几个已经介绍过的选项。简单的选项是简单地创建一个新名称的新函数。如果我们这样做，就错过了使用 C# 特性的要点了。

更好的选项是创建 CreateACube() 函数的第二个版本，具有不同的签名，可能如下所示：

```csharp
GameObject CreateACube(string name, Vector3 position, float scale)
{
    GameObject cube = GameObject.CreatePrimitive(PrimitiveType.Cube);
    cube.name = name;
    cube.transform.position = position;
    cube.transform.localScale = new Vector3(scale, scale, scale);
    return cube;
}
```

这意味着我们有两个相同函数的不同版本，只有第二个版本有一些额外的语句来处理第三个参数。这应该引发一个问题：难道没有更清晰的方法来处理任何额外参数，而无需创建同一函数的多个版本吗？答案是可选参数。

## 7.7.1 使用可选参数

当使用函数时，参数列表允许默认值。如果你想使参数列表中的某些参数可选，需要遵循一些简单的规则。

```csharp
GameObject CreateCubeWithOptions(string name = "bob", Vector3 position = new Vector3(), float scale = 1.0f)
{
    GameObject cube = GameObject.CreatePrimitive(PrimitiveType.Cube);
    cube.name = name;
    cube.transform.position = position;
    cube.transform.localScale = new Vector3(scale, scale, scale);
    return cube;
}
```

第三个参数是 float scale = 1.0f。添加 = 1.0f 预定义了传入值，除非它被第三个参数的值覆盖。简而言之，如果没有给出第三个参数，则 float scale 参数默认为 1.0f，不需要满足所有三个参数。第一个和第二个参数也是如此，只要它们在参数列表中设置了默认赋值。

在不修改 Start() 函数中对 CreateACube 的使用的情况下，我们添加了一个简单的重写，以用很少的额外工作处理两种情况。但是，关于如何使用可选参数，有一些限制。

为防止参数列表中未使用的情况而设置变量，是避免编写同一函数多个版本的简单方法；以防你打算以不同方式使用该函数。即使有一个预定义参数，它们也会保留其顺序和值类型。

```csharp
void ParamUsage(int i)
{
    Debug.Log("using an int " + i);
    // "using an int 5"
}
```

```csharp
void ParamUsage(string words)
{
    Debug.Log("using a string " + words);
    // "using a string not a number"
}
```

例如，我们应该记住，使用两种完全不同的签名可以毫无额外麻烦地使用。

这将导致使用两种不同类型并获得可预测的结果。这适用于从一开始就预期并使用了不同类型的情况，因为函数差异的行为有预定义的原因。然而，这是否意味着我们可以向其中任何一个函数添加可选参数？

### 7.7.1.1 基本示例

让我们从 Chapter7 Unity 项目中的 OptionalParameters 场景开始，查看同名游戏对象的 OptionalParameters 脚本。

```csharp
void MoreParamUsage(int i)
{
    Debug.Log("using int i, " + i + " no optional floats here.");
}
```

```csharp
void MoreParamUsage(int i, float optionalFloat = 1f)
{
    Debug.Log("using an int " + i + " and a float " + optionalFloat);
}
```

选项之所以存在，仅仅是因为参数在参数列表中有赋值。这并不意味着我们不能将常规重写与函数的常规用法一起使用。你实际上不需要一开始就编写任何类型的重写，尽管我们添加一个只是为了表明这样做是可能的，且不会产生任何不利或意外的结果。

上面的两个函数显示了一种行为，即 optionalFloat 参数被赋予默认值。重写永远不会被调用。

```csharp
MoreParamUsage(7);
// using int i, 7 no optional floats here.
MoreParamUsage(5, Mathf.PI);
// using an int 5 and a float 3.141593
```

没有第二个参数的函数将优先于带有可选参数的重写。最合适的版本将优先。在所有给第二个参数赋值的情况下，optionalFloat 的默认值永远不会被使用。

## 7.7.2 可选参数

我们应该检查是否可以在同一函数的不同版本中将可选参数变为必需参数；这将类似于以下内容：

```csharp
void MoreParamUsage(int i, float requiredFloat)
{
    Debug.Log("using an int " + i + " and a float " + requiredFloat);
}
```

Unity 3D 给出以下错误：

CS0111 Type 'OptionalParameters' already defines a member called 'MoreParamUsage' with the same parameter types

函数 (int, float) 的签名组合在两个版本中是相同的。因此，不，我们不允许用一个使用可选参数和另一个使用相同类型必需参数的方式重新定义函数。这应该说得通。当你使用函数时，使用的外观看起来会一样。为什么只停留在一个可选参数上？

```csharp
void UsingOptionals(int i = 1, float f = 1f)
{
    Debug.Log("using an int " + i + " using a float " + f);
}
```

我们可以在函数的一个版本中为所有参数设置定义的值，这意味着我们可以在 Start() 函数中执行以下操作：

```csharp
void UsingUsingOptionals()
{
    UsingOptionals();
    // "using an int 1 using a float 1"
    UsingOptionals(7);
    // "using an int 7 using a float 1"
    UsingOptionals(9, 13f);
    // "using an int 9 using a float 13"

    /* the following are not valid uses */
    /* of optionals */
    UsingOptionals(23f);
    UsingOptionals(, 31f);
}
```

第一次使用没有参数，第二次使用第一个参数是 int，第三次使用有一个 int 和一个 float。函数的最后两次使用无效。没有 UsingOptionals() 函数的版本只有一个 float 参数。空 int 空格后跟一个 float 也是无效的，因为在列表可用之前，所有参数字段都需要某种形式的输入。

为了防止进一步复杂化，在为参数赋予默认值时，也不允许使用我们之前在参数中使用过的 ref 和 out 前缀。从左到右要求每个参数都有一个值的行为也意味着，默认值只能在必需值赋予之后才能赋予。

```csharp
void UsingOptionals(int i = 1, int j)
{
    Debug.Log("using an int " + i + " Optional parameters must appear after all required parameters
}
```

## 7.7.3 命名参数

为参数命名可以是使参数更易读的简单方法。在 CreateACube (string name, Vector3 position) 的情况下，这两个参数的用途非常清楚。并且得益于 MonoDevelop 中有用的弹出窗口，我们可以获得有用的提示，告诉我们每个参数的用途。

![](img/c2d973d966e3bd0374c67db0671bafd0_489_0.png)

一个不太常用但能给我们带来额外灵活性的功能是命名参数。如果我们考虑一个可能有多个不同参数的函数，其中一些可能是可选的，那么很容易忘记它们预期的顺序。此外，如果你只想使用其中一个可选参数，但不一定想覆盖其他任何参数，那么我们在尝试表达这一点时就会遇到问题。





考虑以下函数签名：

```
void LotsOfParams(int a = 0, int b = 1, int c = 2, int d = 3)
{
    Debug.Log("a: " + a + " b: " + b + " c: " + c + " d: " + d);
}
```

```
void UseLotsOfParams()
{
    LotsOfParams();
    //"a: 0 b: 1 c: 2 d: 3"
}
```

所有参数都是可选的，如果不使用任何参数，则会将以下输出行打印到控制台。

a: 0 b: 1 c: 2 d: 3
UnityEngine.Debug.Log(Object)

这应该是预期的，但如果我们只是想让 b 为 99，并将其余参数保留为提供的默认值，那该怎么办？

```
LotsOfParams(0, 99);
//"a: 0 b: 99 c: 2 d: 3"
```

从这个结果，我们推断 a 不是可选参数。不幸的是，LotsOfParams(null, 99); 甚至不是一个选项。我们因为不使用命名参数而错失了机会。如果 LotsOfParams 的参数有名称，在此例中为 a、b、c 和 d，我们可以按以下方式使用它们。

### 7.7.3.1 基本示例

命名参数的外观略有不同。当参数非常多时，很容易忘记哪个是哪个。通过使用命名参数，可以更清楚地了解值的用途和赋值内容。

```
LotsOfParams(b: 99);
```

```
void OptionalParameters.LotsOfParams([int a = 0], [int b = 1], [int c = 2], [int d = 3])
```

只需使用要为其赋值的参数名，后跟冒号和要赋予的值即可。只要使用了标识符，顺序也会被忽略。

```
LotsOfParams(b: 99, a: 88, d: 777, c: 1234);
//"a: 88 b: 99 c: 1234 d: 777"
```

b 后跟 a，然后 d 在 c 之前，看起来相当令人困惑，在实践中，如此糟糕地混合参数也不是最佳形式。然而，没有什么能阻止你在阅读代码时让其他人感到困惑。从之前的 CreateACube 示例中，我们可以执行以下操作：

```
CreateACube(scale: 6.0f, name: "Henry", position: new Vector3(2f, z: 0, y: 1));
```

此外，命名参数也适用于 Unity 3D 自身的数据类型，例如 Vector3，其中我们可以按乱序命名 z 和 y。

开始使用命名参数后，我们将不得不使用其余的名称。它们可以按任何顺序排列，但一旦在赋值前开始命名参数，在完成函数之前就必须命名所有参数。一旦顺序被打乱，我们就无法向函数说明参数列表中不同槽位传入数据的意图。例如，考虑以下三条语句：

```
CreateACube("Bob", new Vector3(3f, 0, 0));
CreateACube("Henry", position: new Vector3(4f, 0, 0));
CreateACube(position: new Vector3(5f, 0, 0), "Jack");
```

> (i) (参数) Vector3 position
> 命名参数 'position' 位置不当，但后面跟着一个未命名的参数

在第一条语句中，我们像之前一样创建了一个名为 Bob 的立方体；我们没有在第二个参数中使用名称。当我们创建 Henry 时，我们在第一个参数中没有使用名称，而该参数期望的是字符串。

由于顺序保持不变，这工作正常。但是，如果我们将 position: 作为第一个参数，然后使用 "Jack" 将字符串分配给乱序位置，我们会得到以下错误：

> CS8323 命名参数 'position' 位置不当，但后面跟着一个未命名的参数

基本上，未命名参数的位置或顺序必须与函数签名对齐。之后，名称可以用于列表中的任何其余参数。

## 7.7.4 结合所学内容

我们已经了解了 out 和 ref 参数，现在还涵盖了与参数和函数相关的可选参数和命名参数。我们应该了解它们如何一起使用。如果我们编写 out、ref 和一些可选参数的奇怪组合，可能会得到类似下面的内容：

void Variations(ref float a, out float b, float c = 10.0f, float d = 11.0f)

```
void Variations(ref float a, out float b, float c = 10.0f, float d = 11.0f)
{
    b = c / a;
    a = c / d;
}
```

关于这一点有几条重要说明：首先是 ref 不能有默认值。它可能看起来像下面这样：

```
void Bad(ref int a = 1)
{
}
```

导致此错误的逻辑很简单。ref 关键字保留用于告诉参数，它将占据另一个已存在变量的位置。这意味着参数列表中的值不能被定义为 ref，因为 ref 告诉该值必须修改函数外部已存在的某个东西。

> CS1741 ref 或 out 参数不能有默认值

## 7.7.5 我们学到了什么

我们有很多选择。到这一点为止，在函数参数列表中你可能遇到的、会让你感到惊讶的事情已经很少了。保持代码可控在很大程度上取决于你的酌情决定和团队的决策。制定标准可能包含也可能不包含使用命名参数或可选参数，这些参数并不太常见。

可选参数当然很巧妙，当正确使用时，它们可读且易于理解。无论这些类型的参数是否出现在你的代码中，生活都可以继续。毫无疑问，没有它们你也能做任何事情。

可选参数减少了编写额外重载函数的必要性，从而节省了一些时间。这可能最适合于跨越大量代码行的较长函数。在这些情况下，重复的代码块更容易出错。

每当你需要重新编写代码时，就是另一个让 bug 趁虚而入的机会。重载函数（一个版本可用而另一个版本不可用）可能会导致长夜搜索正在调用哪个版本以及为什么它坏了。

即使在修复 bug 时，我们也会学习如何编写更好的代码。经常让其他人检查你的工作是一种良好的做法，可以让你与团队其他成员保持一致。代码审查是大公司的常见做法，尤其是在高知名度项目中，一个小 bug 可能会引起大问题。

## 7.8 委托函数

委托像一个数据类型；就像 int 和 double 都是数字类型一样，委托是一种函数类型。委托的想法有点奇怪。到目前为止，我们一直将函数视为处理数据的构造。

委托允许我们在变量中使用函数。如果你能将变量分配给函数，你就可以像使用数据一样使用它。这意味着可以通过参数或赋值在函数、结构体或类之间传递它。

### 7.8.1 委托

C# 能够完成的一个巧妙技巧是将函数存储到变量中，就像存储数据一样。这样做有一些规则。第一个重要步骤是确保存储函数的变量的签名与即将委托的函数的签名匹配。

### 7.8.1.1 基本示例

从 Delegates 项目开始，我们将查看 DelegateFunctions.cs 类。首先，我们需要编写一个新的委托函数，它是任何要委托的函数的一种模板签名。在代码中比在解释中更容易看到这一点。在类级别，添加以下代码语句：

```
delegate void MyDelegate();
```

我们已经定义了一个委托，这很简单；但如果你看签名，里面没有太多内容。我们定义了 MyDelegate()，返回类型为 void，并在括号中没有分配任何参数。不过，我们将以此作为基本示例，稍后再看更复杂的委托。

既然我们已经定义了委托，就需要创建一些与签名匹配的函数。

```
void FirstDelegate()
{
    Debug.Log("First Delegate Called.");
}
```

```
void SecondDelegate()
{
    Debug.Log("Second Delegate Called.");
}
```

任何将与 MyDelegate() 一起使用的函数都必须具有匹配的签名。否则，代码在编译前就会报错。要使用委托，你需要像创建类对象一样创建该函数的实例。

```
void UseDelegates()
{
    MyDelegate myDelegate = new MyDelegate(FirstDelegate);
}
```

查看添加到 UseDelegates() 的语句，你应该注意几件事。MyDelegate() 是我们在类作用域中定义的委托的名称。这不仅定义了我们要匹配的签名，还定义了我们要使用的委托的标识符。要创建该委托的实例，我们使用其定义的名称。

后面跟着一个像任何其他变量一样定义的标识符。在这里，我们使用短标识符 del 来标识 MyDelegate 函数。然后是一个赋值。我们使用 new 关键字创建委托函数 MyDelegate() 的实例，但随后在一组括号中添加了一个参数。

我们编写了两个具有匹配签名的函数：FirstDelegate() 和 SecondDelegate()。选择 FirstDelegate() 并将其名称添加到委托参数中。这有点奇怪，但这是委托对括号的重载用法。赋值之后，del 现在是一个 FirstDelegate()。要使用它，只需添加以下语句：

```
//call on function assigned to delegate
myDelegate();
//" First Delegate Called."
```

当计算机运行 myDelegate() 时，我们会在控制台中看到 "First Delegate Called."。现在，有趣的部分来了。

```
// reassign who is assigned to myDelegate
myDelegate = SecondDelegate;
// call on function assigned to delegate
myDelegate();
//" Second Delegate Called."
```

我们可以给 myDelegate 一个新的赋值。为此，我们添加 myDelegate = SecondDelegate; 来更改分配给委托 myDelegate 的函数。当再次使用 myDelegate(); 时，我们会在 Unity 3D 的控制台中看到 "Second Delegate Called."。





## 7.8.2 委托签名

现在来看一个更有趣的例子，让我们添加一个具有更有趣签名的委托。

```csharp
delegate int OtherDelegate(int a, int b);

public int ThirdDelegate(int a, int b)
{
    return a + b;
}

public int FourthDelegate(int a, int b)
{
    return a - b;
}
```

这里我们为委托 MyDelegate() 分配了一个返回值和两个参数。为了使用这个签名，我们编写了两个使用相同签名的不同函数：第一个函数返回 a + b，第二个函数返回 a - b，正如你所期望的那样。

```csharp
OtherDelegate myDelegate = new OtherDelegate(ThirdDelegate);
int added = myDelegate(1, 2);
Debug.Log("added: " + added);
// "added: 3"

myDelegate = FourthDelegate;
int subtracted = myDelegate(5, 6);
Debug.Log("subtracted: " + subtracted);
// "subtracted: -1"
```

当 del 被指派为函数的委托时，它应当被视作一个函数。巧妙之处在于，现在我们被允许更改 myDelegate 委托的函数。委托有一个更重要的底层用途，但首先理解委托的基本设置和用法很重要。使用委托涉及首先匹配所有签名以确保类型安全。完成此操作后，你可以在某些严格规则下进行一些更改，但只能在严格规则下。我们将在后续章节中回到这一点。在那之前，我们有大量内容可供处理。到目前为止，我们使用 del = SecondDelegate 来分配在 Start() 函数中创建的委托。有一种更有趣的方式来分配和使用委托函数。

## 7.8.3 堆叠委托

当委托首次声明时，在类作用域中添加一个变量来存储它很有用。这允许场景中的其他对象访问该委托。

```csharp
delegate void StackedDelegates(int i);
StackedDelegates stacked;

void FifthDelegate(int i)
{
    Debug.Log("FifthDelegate: " + i);
}
```

委托的默认初始化为 null。第一次赋值可以像之前一样使用 `stacked = FifthDelegate;` 语法。你可以使用 `+=` 表示法将多个函数分配给委托。当堆栈被调用时，分配的函数会被调用。随着我们编写更多符合委托签名的函数，我们可以链式添加更多函数，供 del 在调用时执行。

```csharp
void SixthDelegate(int i)
{
    Debug.Log("SixthDelegate: " + i);
}
```

```csharp
void UseStackedDelegates()
{
    stacked = FifthDelegate;
    stacked += FifthDelegate;
    stacked(5);
    // "FifthDelegate: 5"
    // "FifthDelegate: 5"
    stacked += SixthDelegate;
    stacked += SixthDelegate;
    stacked(6);
    // "FifthDelegate: 6"
    // "FifthDelegate: 6"
    // "FifthDelegate: 6"
    // "FifthDelegate: 6"
}
```

这段代码将更多函数堆叠到我们的委托上。当运行此代码时，我们会在 Unity 3D 的 Console 面板中看到先打印 `FifthDelegate: 5`，接着是两次 `FifthDelegate: 6`，然后是两次 `SixthDelegate`。这个功能听起来很酷，但它在什么时候使用呢？更重要的是，这个功能如何让 C# 更有用？

一旦我们深入事件和事件管理，就会更清楚地了解委托函数的真正用途，但在进入事件之前，了解如何创建和分配委托很重要。事件基本上是在特定内容被触发时调用其他函数的函数。通常，碰撞事件和输入事件需要触发用户定义的事件。

这就是委托变得重要的地方。最初由 Unity 3D 程序员编写的事件没有特定任务，因为他们不知道当按下按键或游戏对象上发生碰撞时你心中想的是什么。他们将事件上要做什么的定义留给你在自己的函数中定义。要使用事件，我们需要将事件的签名与我们自己的函数匹配。然后，我们将编写的函数分配给 Unity 3D 程序员编写的事件。

## 7.8.4 使用委托

委托基本上是一种类型，就像任何其他 int 或 float 一样。函数 GetSeven 和 GetThree 做不同的事情，但它们都与 `IntDelegate();` 提供的签名匹配，因为两者都返回一个整数值且没有参数。

```csharp
delegate int IntDelegate();
int GetSeven()
{
    return 7;
}
int GetThree()
{
    return 3;
}
```

这也意味着我们可以像传递变量一样将它们传递给函数。UseDelegate 忽略 IntDelegate 的内容，只要它们返回一个 int 即可。

```csharp
void UseDelegate(IntDelegate intDelegate)
{
    IntDelegate intFromDelegate = intDelegate;
    int i = intFromDelegate();
    Debug.Log("int from intDelegate: " + i);
}
```

当 GetSeven 或 GetThree 被传递到 UseDelegate 时，它们会返回一个值并将其打印出来。

```csharp
void UseIntDelegates()
{
    UseDelegate(GetSeven);
    UseDelegate(GetThree);
}
```

日志产生以下结果：

![](img/c2d973d966e3bd0374c67db0671bafd0_496_0.png)

## 7.8.5 更新委托

委托常用于从中央函数更新多个对象。基本形式中，Counter 类会从单个函数获取更新。给定如下的 Counter 类：

```csharp
class Counter
{
    private int Count;
    private int Limit;
    public Counter(int countLimit)
    {
        Limit = countLimit;
    }

    public void UpdateCount()
    {
        if(Count < Limit)
        {
            Count++;
            if (Count >= Limit)
            ReportCount();
        }
    }

    void ReportCount()
    {
        Debug.Log("Counts: " + Count + " Limit: " + Limit);
    }
}
```

我们有一个名为 UpdateCount() 的函数，其中我们递增内部 Count 值并检查是否已达到限制，然后报告已达到限制。如果没有委托函数，我们可以使用以下表示法对多个计数器调用更新。

```csharp
foreach (Counter c in Counters)
{
    c.UpdateCount();
}
```

委托为我们提供了一种选择，即通过对函数的委托进行单次调用来更新它们：

```csharp
bool CountersInitialized = false;
Counter[] Counters = new Counter[10];
delegate void UpdateCounters();
UpdateCounters CounterUpdate;
void CreateAndUpdateCounters()
{
    if (!CountersInitialized)
    {
        for (int i = 0; i < 10; i++)
        {
            Counters[i] = new Counter(Random.Range(10, 30));
            CounterUpdate += Counters[i].UpdateCount;
        }
        CountersInitialized = true;
    }
    CounterUpdate();
}
```

在 Counter 被创建并设置一个随机计数上限后，我们将 Counter 的 UpdateCount() 函数分配给 CounterUpdate() 委托。然后，当 CounterUpdate() 委托被调用时，每个分配的 Counter.UpdateCount() 函数会一次性全部被调用。

函数 CreateAndUpdateCounters() 在脚本的 Update() 方法中被调用，该方法每帧调用一次。这实际上变成了一个系统，在达到随机计数后会调用 Debug.Log()。

## 7.8.6 我们学到了什么

在 Unity 3D 中，委托常用于更新场景中已创建对象的状态。作为框架的 Unity 3D 通常会导致 MonoBehaviour 对象，其 Start() 和 Update() 被以未指定的顺序调用。

这意味着你不能依赖某个特定函数在另一个函数之前或之后执行，正如你可能期望的那样。更具体地说，你可以在一次更新期间检查一个值并做出将影响下一次更新中游戏的决策。你无法确保在更新开始时检查一个值，并期望在更新结束前影响场景。

这最好通过事件来完成。我们将在几个章节中了解更多相关内容。现在我让你先玩玩委托；使用事件将占用一个章节，所以我们将其留到以后。

## 7.9 接口

接口是一个承诺，即你的新类将实现其基类中的一个函数。接口的实现可以针对任何方法、事件或委托。任何带有标识符和参数列表的签名都可以转换为基类的接口。新类实现接口的承诺与类实现抽象类的承诺不相上下。

```csharp
abstract class ThisClass
{
    public abstract void DoAThing();
}
```

```csharp
abstract class ThatClass
{
    public abstract void DoAThing();
}
```

C# 不支持多重继承，以避免行为可能重叠时的混淆。考虑上面的两个类，如果同时实现两者，那么将继承哪个版本的 DoAThing() 呢？

你的代码结构取决于是否有一个计划。每新增一个函数和每个新数据结构，你都在增加游戏或软件的整体复杂度。你协作的人越多，事情就会变得越复杂，因此需要某种方式来保持组织并维持一定的一致性。你的游戏成功与否取决于你的代码是否保持一致和稳定。

接口为派生类实现提供了一个框架。接口是一种组织工具，在进行大规模更改时能帮助我们。比如说，你决定所有僵尸现在都需要一个新功能，例如，他们的手臂需要被切断；如果你在开始时就为构建僵尸的身体创建了一个接口，那到最后会很有帮助。

### 7.9.1 早期规划

使用接口可以考虑在早期进行。在许多类已经编写完成后再创建它们，如果你的不同怪物采用了各种各样的实现，这可能会变成一场噩梦，但这正是接口的强大之处。





接口是一种构造，可帮助其他程序员理解你编写的内容。这些工具旨在提供理解基础，无需围着团队其余成员转来转去解释你的代码是做什么的。接口提供了一种构建实现你代码的类的系统。

当我们思考面向对象编程为何帮助而非阻碍我们时，需要记住几点。首先，我们需要将每个新类视为相对于前一个类的渐进式演化过程。我们对游戏所做的每项根本性变更，都应尽可能广泛地体现出来。其次，我们需要记住每个对象应尽可能共享更多数据。最后，我们需要确保所有对象之间尽可能紧密地交互。

为了传达这种交互并巩固游戏世界中角色与属性之间的统一性，你需要设定一些基础规则。这些规则最好通过使用接口来传达。为了让接口有意义，我们应该创建一个类，游戏中的其余对象应将其作为基础，作为游戏中所有对象共享的共同基础。一旦我们开始学习一些基本设计模式，就会真正理解接口为何重要，但目前，我们只看一个基本实现。

## 7.9.1.1 基本示例

我们将从 Interface_scene 开始，其中有一个名为 Interfaces.cs 的脚本附加到同名游戏对象上。与许多其他类不同，接口不会直接在 Unity 3D 中使用。命名约定始终以大写 I 开头，以指示该类是接口，而不一定是游戏中可用的对象。

```
interface IThis
{
    string ThisName
    {
        get;
        set;
    }

    void ThisFunction();
}
```

作为常见做法，我们会在接口前加上大写 I 前缀，尽管这并非强制。在我们的接口中，添加了一个名为 ThisName 的任意字符串，以及一个名为 ThisFunction 的函数。万物皆需名称，不是吗？当然，你可以在接口中使用任何类型作为示例，但字符串易于测试，因此我们的示例将从 string ThisName 开始。

我们看到的这种新语法称为接口属性，我们看到的格式即为在接口中创建属性的方式。接口属性是一致的标识符，所有实现该接口的类都会拥有。你常常会看到以下这种写法：

```
string ThisName { get; set; }
```

这样看起来更简洁，因此我们应习惯看到 get; set; 语法，如上述语句所示。接口属性用作一种系统，允许每个接口实现更改属性的使用方式。我们可以根据每个实现的目标，更改 get 和 set 的工作方式。接口实现需要设为 public。

在完全实现 IThis 接口之前，Unity 3D 会提示存在一些错误，因为它未实现 IThis 的所有成员。通过添加接口成员即可纠正此问题。

![](img/c2d973d966e3bd0374c67db0671bafd0_500_0.png)

可以使用 Visual Studio 中的助手图标自动生成存根。选择“实现接口”将生成以下代码：

```csharp
class ImplementsThis : IThis
{
    public string ThisName
    {
        get => throw new System.NotImplementedException();
        set => throw new System.NotImplementedException();
    }

    public void ThisFunction()
    {
        throw new System.NotImplementedException();
    }
}
```

这不应是最终代码，但它告诉我们需要提供什么来完成实现。

```csharp
class ImplementsThis : IThis
{
    private string thisName;
    public string ThisName
    {
        get
        {
            return thisName;
        }
        set
        {
            thisName = value;
        }
    }

    public void ThisFunction()
    {
        Debug.Log("Hello, my name is " + thisName);
    }
}
```

我们需要一个特定于类的私有局部变量，用于在类中存储接口中提供的 string ThisName。在此示例中，我们在 Toaster 类中使用 thisName。这隔离了局部数据，但为 IThis 接口中创建的变量 ThisName 使用了接口属性。

我们如何知道 ThisFunction() 应该做什么？在大多数情况下，函数命名应更清晰。在许多情况下，名称无法充分描述函数的意图。在大多数情况下，会提供一个基础实现作为示例，说明接口的预期内容。对于类 ImplementsThis，我们可以将其视为 IThis 应如何实现的示例。

## 7.9.1.2 使用访问器

关键字 value 用于在 get; set; {} 函数中访问接口的变量。get; set; 语句称为访问器语句，用于接口实现。在实现接口的类中出现 get; set; 时，现在需要代码完整。最后，我们可以在 Interfaces 场景的 Interfaces.cs 脚本的 Start() 函数中使用对象的实例。

```
void UseToaster()
{
    Toaster toaster = new Toaster();
    toaster.ThisName = "Talkie";
    toaster.ThisFunction();
} // Howdy, my name is Talkie
```

作为示例，我们创建一个新的 Toaster T，将其名称赋值为 "Talkie"，然后打印出名称以双重检查访问器是否正确实现。请注意，我们并未使用 Toaster 类中设为私有的 ToasterName。使用 ThisName 而非 ToasterName，正是接口重要的关键原因。对于每个实现 IThis 接口的类，我们都必须有一个设置 ThisName 的系统。

如果有程序员添加新怪物，应指导他们实现 IThis 接口。根据此规则，除非他们的怪物拥有 ThisName，否则代码将无法工作。如果你制定了永不提交损坏代码的规则，则应在提交前始终确认代码可正常工作。要求每个新对象都实现接口，可确保每个对象都有 ThisName。因此，如果我们要使用相同的接口创建一个新僵尸，则需要类似于以下示例的操作：

```
class Zombie : MonoBehaviour, IThis
{
    private string ZombieName;
    public string ThisName
    {
        get { return ZombieName; }
        set { ZombieName = value; }
    }
    public void ThisFunction()
    {
    }
}
```

这是一个基于 MonoBehaviour 的新僵尸类。这意味着我们正在创建一个新的 ZombieGame 对象，因为我们继承自 MonoBehaviour。我们还实现了名称访问器以遵循 IThis 接口。如果未定义 `public string ThisName{get;set;}`，则会出现以下错误：

```
class Zombie : MonoBehaviour, IThis
{
    private string ZombieName;
    //public string ThisName
    //{
    //    get { return ZombieName; }
    //    set { ZombieName = value; }
    //}
}
```

程序员需要在错误发生时迅速得知。我听过人们说“快速失败，频繁失败”来描述小型游戏工作室的快速开发。这样做有很多原因，其中之一就是在代码中发现 bug。接口可确保新游戏对象遵循你可能希望在游戏中使用的正确设置。在实例化基于 MonoBehaviour 的类时应当小心。使用以下代码片段会导致错误：

```
void UseZombie()
{
    Zombie zombie = new Zombie();
}
```

错误如下所示：

![](img/c2d973d966e3bd0374c67db0671bafd0_502_0.png)

```
UnityEngine.MonoBehaviour:.ctor()
Zombie:.ctor()
Example:Start () (at Assets/Example.cs:11)
```

为修复由此产生的错误，我们需要使用 gameObject.AddComponent()。因此，代码应更像以下这样：

```
void UseZombie()
{
    //Zombie zombie = new Zombie();
    Zombie zombie = gameObject.AddComponent<Zombie>();
}
```

现在 Zombie MonoBehaviour 已添加到 gameObject，我们也可以填充 Zombie 的 ThisFunction()。

```
public void ThisFunction()
{
    Debug.Log("mmmuhh name is " + ZombieName);
}
```

现在我们已创建一个使用 IThis 接口的 gameObject。Toaster 和 Zombie 都实现了相同的接口。因此，我们可以为两者都赋予名称并打印出该名称。如果在运行代码时检查 Unity 属性编辑器，你会注意到一个新组件已添加到 Interfaces 游戏对象。

![](img/c2d973d966e3bd0374c67db0671bafd0_503_0.png)





## 7.9.2 多个接口

在 C# 中，我们无法从多个类继承。但是，我们可以实现多个接口。

```
interface FirstInterface
{
    string FirstString {get;set;}
    void FirstFunction();
    void SameFunction();
}
```

```
interface SecondInterface
{
    string SecondString { get; set; }
    void SecondFunction();
    void SameFunction();
}
```

当多个接口使用同名函数时，会出现一种特殊情况。两个接口都建议需要实现 SameFunction()，但我们如何区分它们呢？

```
class ImplementsFirstAndSecond : FirstInterface, SecondInterface
{
    private string firstString;
    public string FirstString
    {
        get { return firstString; }
        set { firstString = value; }
    }

    public void FirstFunction()
    {
        Debug.Log("First Function Called");
    }
    private string secondString;
    public string SecondString
    {
        get { return secondString; }
        set { secondString = value; }
    }

    public void SecondFunction()
    {
        Debug.Log("Second Function Called");
    }

    public void SameFunction()
    {
        Debug.Log("Which version is Called");
    }
}
```

需要显式声明接口，以告知类正在实现哪两个接口中的哪一个。

```csharp
void FirstInterface.SameFunction()
{
    Debug.Log("First SameFunction Called.");
}
void SecondInterface.SameFunction()
{
    Debug.Log("Second SameFunction Called.");
}
```

显式声明在函数声明中使用接口名称，后跟点运算符和函数名称。为此，需要调用每个接口函数。

```csharp
public virtual void SameFunction()
{
    Debug.Log("Which version is Called?");
    ((FirstInterface)this).SameFunction();
    ((SecondInterface)this).SameFunction();
}
```

非显式实现需要通过在实现它们的类中转换为接口来调用函数的显式形式。对类本身的引用使用 this 关键字完成。从类本身到特定接口的转换使用 (FirstInterface) 或 (SecondInterface) 语法。这提供了到实现该接口的类中特定接口的连接。转换后，使用点运算符调用特定接口中的函数。

```
((SecondInterface)this).SameFunction();
/*
    *
    *
    *
    *   reference
    *   to this class
    *   which implements
    *   the interfaces
    *
    *
    *   the interface to      the function in
    *   cast into from        the interface
    *   this class            to call
    *
*/
```

当实现类将 SameFunction() 标记为 virtual 时，任何实现类都将调用该函数的所有三个版本。

```
class ImplementsBoth : ImplementsFirstAndSecond
{
    public override void SameFunction()
    {
        base.SameFunction();
    }
}
```

ImplementsBoth 类继承自 ImplementsFirstAndSecond。这成为一个将两个接口合并为单一实现的类。

```
void UsingMultipleInterfaces()
{
 ImplementsBoth fromBoth = new ImplementsBoth();
 fromBoth.SameFunction();
}
```

从实现两个接口的类中调用 SameFunction()（这两个接口是在前一个类的 SameFunction() 中被调用的），会在 Unity 3D 控制台中产生以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_506_0.png)

当我们从实现 SameFunction() 的类继承，然后引用两个额外函数（每个接口一个）时，我们会调用 SameFunction() 的每个版本。这不常见，但你应该了解这种边缘情况。

大多数接口是作为系统编写的，以符合已实现的各种系统。通常，可以使用接口来允许常用的 C# 构造与你的自定义脚本类一起工作。

## 7.9.3 IComparer

只要接口提供必要的功能，构建一组接口就很有意义。C# 提供的接口提供了更有趣的可能性，因为它们可以针对任何合适的目的进行自定义。

C# 内置的 System.Collections 库中有一个名为 ArrayList 的类。首先从一个填充了 0 到 1000 之间 int 值的列表开始。

```
ArrayList numberList = new ArrayList();
for (int i = 0; i < 100; i++)
{
 numberList.Add(UnityEngine.Random.Range(0, 1000));
}
```

要显示此列表，我们只需使用 Debug.Log() 命令将它们逐个读取到 Unity 3D 控制台中。

```
Debug.Log("Unsorted list.");
foreach (int i in numberList)
{
 // show list as generated by
 // a random number generator
 Debug.Log(i);
}
```

此片段打印出 0 到 1000 之间的一百个随机数。ArrayList 有一个名为 Sort() 的函数，用于重新排列其中存储的值。在 ArrayList 中使用 Sort() 函数后，值将从低到高重新排列。

```
numberList.Sort();
Debug.Log("Sorted list.");
foreach (int i in numberList)
{
    // show list sorted
    Debug.Log(i);
}
```

如果没有我们自己的对象可供排序，ArrayList 就不完整。排序需要 IComparer 接口的自定义版本。ArrayList 有一个用于排序整数类型的内置比较。要启用新类型的排序，我们需要创建一个。

```
class CompareDistance : IComparer
{
    public int Compare(object x, object y)
    {
        throw new System.NotImplementedException();
    }
}
```

在这个接口中，public int Compare() 函数接受两个对象。

我们可以用另一个对象扩展此 CompareDistance 类以进行比较。我们添加了一个名为 Target 的第三个术语。在 DistanceComparer 被实例化后，可以对其进行赋值。因此，在使用 new 关键字创建 DistanceComparer dc; 之后，我们将 Target 分配给场景中的另一个 GameObject。

```
class DistanceComparer : IComparer
{
    public object Target;
    public int Compare(object x, object y)
    {
        GameObject xObj = (GameObject)x;
        GameObject yObj = (GameObject)y;
        GameObject target = (GameObject)Target;
        Vector3 tPos = target.transform.position;
        Vector3 xPos = xObj.transform.position;
        Vector3 yPos = yObj.transform.position;
        float distanceX = (tPos - xPos).magnitude;
        float distanceY = (tPos - yPos).magnitude;
        if (distanceX > distanceY)
        return 1;
        else
        return -1;
    }
}
```

上述代码添加了 Target GameObject，并进行了一些数学运算来检查对象 x 到 Target 的距离以及对象 y 到 Target 的距离。找到这两个值后，我们将它们进行比较。如果到第一个对象的距离更大，则返回 1；如果值更小，则返回 -1。如果这两种情况都不满足，则返回 0，推断 x 和 y 相等。

ArrayList.Sort() 函数使用不同的 1、-1 和 0 值来移动它比较的对象。这意味着将 x 对象在数组中向上移动一位，-1 向下移动一位，最后 0 表示不移动任何对象。根据列表的长度，Sort() 使用通常被称为快速排序算法的算法。

## 7.9.4 使用 IComparer

在场景中，我们在带有 Interfaces 脚本的游戏对象周围放置了几个立方体。第一段代码片段收集一个数组并将它们添加到 ArrayList 中。

```
GameObject[] allobjects = FindObjectsOfType<GameObject>();
//get all game objects in the scene

ArrayList objectList = new ArrayList();
//make an arraylist to copy all of the game objects to

foreach (GameObject go in allobjects)
{
    objectList.Add(go);
}
```

接着，创建实现 IComparer 接口的 DistanceComparer 类的实例。

```
DistanceComparer comparer = new DistanceComparer();
// create a distance comparer

comparer.Target = this.gameObject;
// assign the comparer a target

objectList.Sort(comparer);
// sort the list with the comparer
```

然后，我们将排序后的列表复制到可以在编辑器中观察的公共 GameObject 数组中。

```
SortedByDistance = new GameObject[objectList.Count];
objectList.CopyTo(SortedByDistance, 0);
// copy to Array we can observe in the Editor.
```

通过将代码添加到 Interfaces 脚本的 Update() 中，我们可以在移动附加了脚本的 GameObject 时观察 SortedByDistance 数组的变化。





![](img/c2d973d966e3bd0374c67db0671bafd0_509_0.png)

SortedByDistance 数组现在不再按场景中的顺序排列，而是按距离排列！非常快速且简单。

## 7.9.5 我们学到了什么

本章已经包含了大量材料。接口有点像承诺，用于重复使用在接口中创建的相同标识符和相同签名。

这确保了每个使用相同接口的类始终获得相同的实现。最好尽可能少地定义接口。你不应该实现一个 IMedPack 接口和一个 IShieldPowerup 接口。应该实现的是一个 IPickup 接口。IPickup 将涵盖玩家可以拾取的任何东西。接口应该更不具体，而不是更具体。

同样，IWeapon 可以用来涵盖任何射击、需要持有弹药以及武器所用途的任何东西。IPickup 可以存储用于增加弹药、生命值、护甲或其他任何内容的信息。实现 IPickup 接口的类可以决定增加哪些内容，从而在拾取物品时调整一个或所有属性。

稍后在探讨游戏设计模式时，我们将介绍一些常见的设置。目前，请尝试自己思考你将实现什么样的接口。

## 7.10 重新探讨类构造函数

接口提供了一种系统，以确保以特定方式与类进行交互。当我们开始构建更复杂的类时，需要使用一种机制来确保类的创建保持一致。在开始一个僵尸生成并追逐玩家的游戏时，我们可能会先从单一僵尸类型开始。之后，我们希望为了更多多样性而改变这一点。修改摧毁僵尸所需的伤害量，或更改其大小、形状和模型，都需要根据特定参数进行修改。

在团队合作中，你需要确保编写的类被一致地创建。如果允许一个程序员直接设置生命值，而另一个程序员修改护甲，那么两个怪物之间可能会出现一些意外行为。这可以通过强制执行特定接口来缓解。你设置了一组必须使用的特定参数，以正确修改僵尸。

类构造函数用于设置实例化新对象所需的初始参数集。构造函数可以包含多个参数，包括创建它们的对象的引用。

### 7.10.1 基本示例

![](img/c2d973d966e3bd0374c67db0671bafd0_510_0.png)

在 Chapter 7 Unity 项目的 ClassConstructors_Scene 中的以下代码示例中，找到同名游戏对象上的 ClassConstructors 脚本。在 ClassConstructor 类中有一个嵌套类，用于创建跑步机；这是一种适用于无尽跑酷风格游戏的系统。

```
class TreadmillSegment
{
    static int Segments;
    private float Speed;
    private int StepSize;
    private int Step;
    private GameObject Segment;

    public TreadmillSegment(float speed, ObstacleType obstacle, ref TreadmillUpdate treadmillUpdater)
    {
        Speed = speed;
        Segment = Instantiate(Resources.Load(obstacle.ToString()) as GameObject);
        treadmillUpdater += TreadmillUpdated;
        StepSize = (int)(1 / Speed);
        Step = Segments * StepSize;
        Segments++;
    }

    void TreadmillUpdated()
    {
        int totalSteps = Segments * StepSize;
        Segment.transform.position = new Vector3()
        {
            z = -(float)(Step++ % totalSteps) * Speed
        };
    }
}
```

TreadmillSegment 构造函数接受三个参数。第一个是浮点数，用于指定跑步机移动的速度。第二个是枚举，用于选择跑步机将使用的形状，最后一个是委托的引用。

```
enum ObstacleType
{
    Treadmill_Empty,
    Treadmill_Center,
    Treadmill_Left,
    Treadmill_Right
}
```

仔细观察 ObstacleType 枚举，会发现有四个选项。这些选项与 Unity 3D 项目 Resources 目录中四个预制体的名称相符。Resources 目录中找到的对象可以在运行时由 Unity 3D 加载。这意味着游戏启动后，磁盘上的文件可以通过脚本加载到场景中。

![](img/c2d973d966e3bd0374c67db0671bafd0_511_0.png)

最后一个参数是 TreadmillUpdate 委托的引用。该委托位于 MonoBehaviour 脚本中，该脚本在每一帧都会调用 Update() 函数。

```
private delegate void TreadmillUpdate();
private TreadmillUpdate UpdateTreadmill;
```

这样做是为了确保像 TreadmillSegment 这样的类能够接收 Update() 调用，即使它们不继承自 MonoBehaviour。

```
int numSegments = 7;
for (int i = 0; i < numSegments; i++)
{
    ObstacleType obstacle = (ObstacleType)(i % 4);
    new TreadmillSegment(0.015f, obstacle, ref UpdateTreadmill);
}
```

要使用 TreadmillSegment 类，我们创建任意数量的段，此处为 7。这个值可以是任何值。在构造函数中需要为 TreadmillSegment 分配一个 ObstacleType。使用 for 循环中的 i，将其从 int 转换为 ObstacleType 枚举。这种方法用于快速创建简单模式。暂不考虑更有趣的逻辑，从 int 到 enum 的转换是可能的，因为 C# 理解枚举是 int 的巧妙用法。使用模 4 是因为 ObstacleType 中只有 4 个值。最后的 ref UpdateTreadmill 对委托进行引用。需要 ref，以便传入的委托值可以保留赋值。

```
public TreadmillSegment(float speed, ObstacleType obstacle, ref TreadmillUpdate treadmillUpdater)
{
    Speed = speed;
    Segment = Instantiate(Resources.Load(obstacle.ToString()) as GameObject);
    treadmillUpdater += TreadmillUpdated;

    StepSize = (int)(1 / Speed);
    Step += Segments * StepSize;
    Segments++;
}
```

仔细观察 TreadmillSegment 的构造函数，可以看到我们存储了 Speed 值。枚举被转换为字符串。然后使用该字符串从磁盘加载与枚举值同名的资源。我们将 int 转换为 enum，再转换为字符串，以从磁盘加载文件。然后，传入的 TreadmillUpdate 委托引用被分配给 TreadmillSegment 类中找到的 TreadmillUpdated 函数。之后，我们计算并存储每次更新时段移动的量、跑步机的起始位置以及跑步机段的总数。

```
void TreadmillUpdated()
{
    int totalSteps = Segments * StepSize;
    Segment.transform.position = new Vector3()
    {
        z = -(float)(Step++ % totalSteps) * Speed
    };
}
```

分配给 ClassConstructors 委托的更新函数查看总共有多少步。这是通过段数乘以每次更新移动的距离来计算的。Step 值在每次调用时递增。位置通过 Step 对 totalSteps 取模重置为 0。使用整数值来跟踪位置，因为浮点值会随时间累积小的舍入误差。

```
void Update()
{
    if (UpdateTreadmill != null)
    {
        UpdateTreadmill();
    }
}
```

更新段的最后一步是在 ClassConstructors 类的 Update() 函数中调用 UpdateTreadmill() 委托。代码中只有几个点与 TreadmillSegment 接触。与 TreadmillSegment 的唯一接触是通过构造函数进行的。

### 7.10.2 何时创建新类

在使用类几个章节后，你可能会开始思考需要多久编写一个新类。将相关函数组分离到单独的类中是个好主意。跑步机出现的模式应该是我们可以更多控制的内容。注释掉第一个跑步机系统的使用，并取消注释 UseTreadmillManager() 函数。

```
void Start()
{
    //UseTreadmillSegments();
    UseTreadmillManager();
}
```

这禁用了跑步机设置的第一个测试，以便我们检查如何使用文件来存储跑步机的模式。我们从 TreadmillManager 类的开头开始。

```
public readonly static string ProjectPath = System.IO.Directory.GetCurrentDirectory();
```

带有 ProjectPath 的 readonly static 字符串确保游戏启动后无法更改此值。这里的 static 关键字还允许我们更全局地访问该值。

```
public static void WritePatternExample()
{
    string filePath = ProjectPath + "\\pattern.txt";
    // filePath = C:\Users\<user name>\Documents\BookContents\Chapters\Chapter7\pattern.txt
    StreamWriter writer = new StreamWriter(filePath);
    string defaultPattern =
        "Treadmill left\n" +
        "Treadmill Center\n" +
        "Treadmill Right\n" +
        "Treadmill Right\n" +
        "Treadmill Center\n" +
        "Treadmill Left";
    // easier to read than a really long string.
    writer.Write(defaultPattern);
    writer.Close();
}





本类的头部还包含了 using System.IO，这是随 .NET 一起提供的众多有用 C# 库之一，为 Unity 3D 提供了大量可用工具。这为我们提供了 StreamWriter，这是一个文件实用工具，只要拥有文件路径，就可以将文件写入磁盘。在此示例中，我们使用了 ProjectPath 并添加了文件名。ProjectPath 指向计算机上存储项目的目录，因此您的路径可能与注释中所示的路径不同。

然后我们获取一个长字符串，每个值之间用 '\n' 分隔。这样以后就可以将字符串拆分成可用的部分。然后我们将 defaultPattern 字符串交给 StreamWriter 写入磁盘。写入器需要关闭才能完成对文件的写入。

```csharp
public static string ReadPattern()
{
    string filePath = ProjectPath + "\\pattern.txt";
    // filePath = C:\Users\user name\Documents\BookContents\Chapter7\pattern.txt

    StreamReader reader = new StreamReader(filePath);
    string readPattern = reader.ReadToEnd();
    // reads something like "Treadmill_Left\nTreadmill_Center\nTreadmill_Right\n"
    /* until it reaches the end of the file. */
    reader.Close();
    return readPattern;
}
```

读取该文件时，我们看到非常相似的模式。StreamReader 获取相同的路径。然后使用 ReadToEnd() 将文件内容读取到字符串中。完成后，在返回字符串之前关闭读取器。

```csharp
public static string[] PatternToArray(string pattern)
{
    //remove trailing '\n'
    pattern.TrimEnd(new char[] { '\n' });
    /* if there was a "Treadmill_Center\n" at the end this will
     * cut it off. */

    string[] patternArray = pattern.Split('\n');
    /* breaks this into string[] { "Treadmill_Center", "Treadmill_Left" }
     * an array with each string part between the \n chars. */
    return patternArray;
}
```

要将字符串拆分为数组，我们查找 "\n" 字符以将字符串拆分成更小的部分。这同时完成了几件事。首先，我们有一堆可用的较小字符串，string[] 数组中的每个对象都是字符串中写入的值之一。其次，我们知道写入字符串的段数有多少。

```csharp
string pattern = TreadmillManager.ReadPattern();
// gets the pattern of segments from disk

string[] obstacleArray = TreadmillManager.PatternToArray(pattern);
// gets the converted string to string[]{ "Treadmill_Left", "Treadmill_Center" } etc...

int numSegments = obstacleArray.Length;
// get the number of segments in the array

for (int i = 0; i < numSegments; i++)
{
    switch (obstacleArray[i])
    {
        case "Treadmill_Empty":
            new TreadmillSegment(0.015f, ObstacleType.Treadmill_Empty, ref UpdateTreadmill);
            break;
        case "Treadmill_Center":
            new TreadmillSegment(0.015f, ObstacleType.Treadmill_Center, ref UpdateTreadmill);
            break;
        case "Treadmill_Left":
            new TreadmillSegment(0.015f, ObstacleType.Treadmill_Left, ref UpdateTreadmill);
            break;
        case "Treadmill_Right":
            new TreadmillSegment(0.015f, ObstacleType.Treadmill_Right, ref UpdateTreadmill);
            break;
    }
}
```

要使用此功能，我们从 TreadmillManager.ReadPattern() 读取模式，它返回 pattern.txt 文件的内容。然后我们使用 TreadmillManager.PatternToArray() 将其转换为数组，该方法返回一个 string[] 数组。我们知道要创建多少个段，因此使用 numSegments 值的 for 循环允许我们检查数组中的每个对象是否为字符串。switch 语句使用 case "Treadmill_Empty"、"Treadmill_Center"、"Treadmill_Left" 和 "Treadmill_Right" 为 TreadmillSegment() 构造函数提供正确的 ObstacleType。

```csharp
public static void AppendPattern(ObstacleType obstacle)
{
    string previousPattern = ReadPattern();
    /* previous pattern must be like "Treadmill_Center" since we
     * trim the trailing \n */
    string newPattern = previousPattern + "\n" + obstacle.ToString();
    /* this adds a new "Treadmill_Left + "\nTreadmill_Center" */
    /* to the end of the previous string */

    string filePath = ProjectPath + "\\pattern.txt";
    // filePath = C:\Users\user name\Documents\BookContents\Chapters\Chapter7\pattern.txt
    StreamWriter writer = new StreamWriter(filePath);
    writer.Write(newPattern);
    writer.Close();
}
```

为了使事情更有趣，我们可以向 TreadmillManager 添加更多功能，例如一个向文本文件追加更多障碍物的系统。在这里，我们将 ObstacleType 转换为由 '\n' 字符开头的字符串，以便在新行上创建每个追加的对象。

当我们以以下方式使用 TreadmillManager 时：

```csharp
TreadmillManager.WritePatternExample();
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Center);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Center);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Center);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Empty);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Empty);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Empty);
```

生成的文本文件如下所示：

- 1 Treadmill_Left
- 2 Treadmill_Center
- 3 Treadmill_Right
- 4 Treadmill_Right
- 5 Treadmill_Center
- 6 Treadmill_Left
- 7 Treadmill_Center
- 8 Treadmill_Center
- 9 Treadmill_Center
- 10 Treadmill_Empty
- 11 Treadmill_Empty
- 12 Treadmill_Empty

允许您读写磁盘的工具需要使用一些额外的技巧，以避免在游戏运行时中断游戏。大文件可能导致游戏卡顿或出现故障，您会丢失一两帧。我们将在第 7.18 节中学习一些技巧，届时我们将介绍一个系统，该系统允许游戏在后台运行新任务的同时继续运行。

## 7.10.3 我们学到了什么

随着我们向工具箱中添加新技巧，我们需要考虑如何使用它们。尽管这些技巧只不过是组织性的，甚至只是为了练习，但使用它们很重要。练习是我们提高编码技艺的唯一方式。每学习一种新工具，我们都应该使用它。

这并不总是会变得更好。在许多情况下，不当使用这些技巧中的某些技巧，当其他程序员遇到您使用某些有趣的新编程技巧时，可能会给他们带来问题。只有积累了一些经验后，您才能更好地以适当的方式部署这些技巧。在此之前，请经常使用它们，直到您发现需要使用不同技巧的情况。

## 7.11 预处理器指令

我们生活在一个计算机多样化的时代，PC 和移动设备共享代码。作为游戏开发者，更重要的日常考虑是，我们必须考虑 Unity 3D 编辑器与编辑器在 Windows、OSX、iOS 和 Android 上生成的游戏之间的差异。为了进一步使开发过程复杂化，每个平台在如何访问本地存储或图形方面可能包含许多差异。

用于启用或禁用代码块的系统称为 _预处理器指令_，它有点像注释，可以使用逻辑来绕过或启用代码块。许多指令已经由 Unity 3D 编辑器定义；这些包括专门在针对特定平台（如移动设备或主机）时启用的指令。

### 7.11.1 基本示例

要跟随学习，请使用第 7 章 Unity 项目，打开 PreprocessorDirectives_Scene 并找到附加到同名游戏对象上的 PreprocessorDirectives 脚本。预处理器放置在文件通常头部的上方。PreprocessorDirectives 是通过使用井号 define（#define）后跟一个标识符来创建的。

```csharp
#define TESTING
```

指令的定义位于新 C# 文件中包含的 using UnityEngine 和其他 using 语句之前。这还提供了使用预处理器指令来定义是否在文件中包含 using 语句。

```csharp
#if TESTING
using DOTNET = System.Diagnostics;
#endif
using UnityEngine;
```

这意味着我们可以仅为了测试而包含 dot net 库中的诊断库。为了将特定代码块限制在特定任务或范围内，TESTING 的定义由 #if 和 #endif 用于创建 TESTING 允许的启用代码范围。为了使使用更加简单，System.Diagnostics 被重命名为 DOTNET 以

```csharp
void Start()
{
    Debug.Log("UNITY DEBUG TEST");
#if TESTING
    DOTNET.Debug.WriteLine("DOT NET TEST");
#endif
}
```

继续往下看，我们在 Start() 函数中看到了 #if TESTING，后跟 DOTNET.Debug.WriteLine("DOT NET TEST");，然后是 #endif 以结束指令作用域的语句。这段代码的结果使我们可以轻松选择要打开或关闭的代码块。在 Visual Studio 中，单击 Attach to Unity 按钮，或进入 Debug 菜单并选择 Start Debugging。然后返回 Unity 以启动游戏。

![](img/c2d973d966e3bd0374c67db0671bafd0_517_0.png)



我们在 Unity 控制台中看到了上述输出。在 Visual Studio 输出中，我们得到以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_518_0.png)

System.Diagnostics 版本的 Debug 将输出专门发送到 Visual Studio 输出窗口，而 Unity 版本的 Debug 将输出发送到 Unity 控制台窗口。

上述代码通过位于类顶部的 #define TESTING 启用。如果我们注释掉 //#define TESTING 并保持其余代码不变，则 Visual Studio 输出将被排除。

```
#if !TESTING
    Debug.Log("Not using TESTING");
#endif
```

运行代码时，由于 TESTING 已定义，第二条 "Not using TESTING" 日志不会发送到控制台。一旦 TESTING 被注释出，指令 #if !TESTING 或 "if not testing" 将启用带有 Not using TESTING 的 Debug.Log()，我们将得到带有第二条日志的 Unity 输出。这样的预处理器可用于根据围绕代码是否需要，从编译中完全省略代码。这就是为什么它被称为预处理器指令。根据指令的设置方式，您可以从代码的各个版本中省略整个代码部分。值得注意的是，您必须在类中出现任何其他标记之前放置所有 #define 指令语句，因此所有 #define 语句都必须出现在类文件的顶部。

使用 #if 预处理器是根据程序员添加或删除各种 #define 指令来管理哪些代码被执行的一种巧妙方法。然而，在 Unity 3D 中，我们有一组非常有用的预定义指令。

## 7.11.2 UNITY_EDITOR

继续在 PreprocessorDirectives.cs 文件中，查看出现 #if UNITY_EDITOR 的行。

```
void EditorOnly()
{
    #if UNITY_EDITOR
        Debug.Log("I'm an only editor message");
    #endif
}
```

UNITY_EDITOR 指令仅在代码在编辑器中运行时定义。有关已定义的不同符号的完整列表可以在 Unity 3D 网站上找到。其他已定义的符号包括 Unity 3D 版本号和游戏运行的平台。

```
public int Health;
/* define not allowed in body of     */
/* the class                         */
/*                                   */
#define START_LOW_HEALTH
```

重要的是要记住，您不能在代码主体中定义新指令。

当游戏在独立模式或移动设备上运行时，UNITY_EDITOR 指令不存在，因此任何 #if UNITY_EDITOR 预处理器指令内部的代码都将跳过编译到游戏中。在编辑器中运行时拥有特定行为通常很有用。如果您在编辑器中测试时发现自己在更改数字，这可以加快测试速度。

```
public int Health = 10;
void EditorCheats()
{
#if UNITY_EDITOR
    Health = 1000;
#endif
}
```

有了这样的东西，我们可以轻松地在编辑器中每次启动游戏时跳过更改数字。这也防止我们意外提交可能影响游戏最终版本的代码。我们可以在指令的使用上增加一些复杂性。

```
#if UNITY_EDITOR && START_LOW_HEALTH
    Health = 1;
#elif UNITY_EDITOR
    Health = 1000;
#endif
```

在这里，我们可以注释顶部的指令定义，并在 Low_Health 和 Unity 编辑器测试之间切换。第一个预处理器语句 #if UNITY_EDITOR && START_LOW_HEALTH 仅在我们在编辑器中运行并且已取消注释类开头的 //#define LOW_HEALTH 指令时才生效。&& 运算符的工作方式与我们在 if 语句中使用它时相同。

为了更清晰，我们可以在预处理器的条件周围使用括号 #if (UNITY_EDITOR && START_LOW_HEALTH)，这将产生相同的结果。这不是必需的；但是，编程风格可能规定您无论如何都要使用括号。在两个语句之间切换时，我们使用 #elif，它是代码其余部分中通常存在的 else if 的预处理器版本。

这种差异源于一种旧习惯，起源于一个较旧且集成度较低的系统。外部文本编辑软件在编译前会逐个文件删除文本。每个 # 命令必须是一个单词，宏才能正常工作。宏现在已被纳入解析器，但格式没有改变。我们还看到 #endif 而不是右括号或花括号。

这是一种完全不同的语言，对此有一些好处。很明显，代码上正在发生一组二级操作。与使用类似下面的东西相比：

```
public bool unityEditor = false;
public bool startLowHealth = false;

void UsingBools()
{
    if (unityEditor && startLowHealth)
    {
        Health = 1;
    }
    else if (unityEditor)
    {
        Health = 1000;
    }
}
```

在这里，不太清楚这些是否是指令。真正的问题是，此代码将被编译到发行版游戏中，有人在提交前可能会意外地让复选框保持开启状态。当然，真正的问题是，不需要的额外代码正在被检入游戏的发行版本中。

```
public bool unityEditor = false;
```

当然，我们可以根据使用情况实际让这些复选框保持开启或关闭。但是，仅添加 `#if UNITY_EDITOR` 提供的自动化更可取，也更不容易出错。在继续之前，应该提到，除了 `#define` 之外，还有 `#undef`。

```
#undef UNITY_EDITOR
/* hides the UNITY_EDITOR define from this file */
```

这会立即取消定义 UNITY_EDITOR 指令，任何依赖它的东西都将停用。

## 7.11.3 移动开发

在之前的练习中，我们将文件写入项目目录。在代码中，使用了 `StreamWriter` 来创建并向文件写入文本。

```
// something like this doesn't work for Android?!
string filePath = System.IO.Directory.GetCurrentDirectory();
filePath += "\\fileData.txt";
string contents = "Editor File Data.";
```

我们使用 `System.IO.Directory.GetCurrentDirectory()` 函数来查找 Unity 当前使用的 Assets 目录的位置。有了这个，Unity 3D 编辑器就能定位并写入文件，在这里我们写入 "Editor File Data."。但是，如果我们在移动设备上使用此方法，就会遇到一些问题。

不幸的是，iOS 要求开发者跨越多道门槛，其中一些涉及财务问题。Android 对开发的障碍较少，所以如果您是 Android 手机用户，可以亲自尝试一下。

如果您没有 Android 设备可用，请不要担心，我们将介绍最重要的部分，包括指令在移动平台上的工作原理。

如果您不是 Android 开发者，请按照以下链接将手机切换到启用开发者选项。每部手机都略有不同，因此最好从 Android 的创建者——Google 那里了解操作方法。[启用开发者选项](https://developer.android.com/studio/debug/dev-options#enable)

Android 是 Unity 可以构建的不同目标平台之一。简而言之，您需要执行以下操作：

- 1. 打开设置
- 2. 向下滚动到“系统”。（Android 8 或更高版本）
- 3. 向下滚动到“构建号”，点击它 7 次。
- 4. 返回上一屏，您将看到“开发者选项”
- 5. 选择它并启用 USB 调试。

现在您正式成为一名 Android 开发者。将手机插入计算机的 USB 端口，并允许计算机与您的手机通信。

![](img/c2d973d966e3bd0374c67db0671bafd0_521_0.png)

构建项目的列表非常广泛。Android、iOS、Xbox 和 Web 浏览器都是 Unity 3D 的目标。选择 Android 并单击“切换平台”按钮会更改启用的指令。

切换后，预处理器逻辑会更改启用的代码块。仅添加 #if UNITY_ANDROID 不足以包含该平台的代码。

在 Android 设备上运行此代码将无法工作。运行 Android 开发工具并查看控制台中的日志将显示 GetCurrentDirectory() 函数无法按预期工作。

```
Debug.Log(filePath);

// \fileData.txt
// UnityEngine.DebugLogHandler:Internal_Log(LogType, String, Object)
// UnityEngine.DebugLogHandler:LogFormat(LogType, Object, String, Object[])
// UnityEngine.Logger:Log(LogType, Object)
// UnityEngine.Debug:Log(Object)
// PreprocessorDirectives: WriteToDevice()
// PreprocessorDirectives: Start()
```

设备上的调试输出看起来有点像上面那样。文件路径看起来像 "\fileData.txt，缺少任何目录结构。要获取正确的目录路径，我们需要使用不同的方法。接下来，StreamWriter 也会遇到问题。

> 未经授权的访问异常：拒绝访问路径 "\fileData.txt"。
> 在 System.IO.FileStream..ctor (System.String path, System.IO.FileMode mode,



fileData.txt 的路径指向无效位置，因此文件无处可写。

```csharp
#if UNITY_EDITOR
    // something like this doesn't work for Android!
    string filePath = System.IO.Directory.GetCurrentDirectory();
    filePath += "\\fileData.txt";
    string contents = "Editor File Data.";
#if UNITY_ANDROID
    // Required or the path looks like "/"
    string filePath = Application.persistentDataPath;
    filePath += "/fileData.txt";
    string contents = "Device File Data.";
#endif
#endif
```

在编辑器中运行时，包含 && UNITY_EDITOR 会隐藏代码，但在 Android 上运行时会包含该代码。

```csharp
#if UNITY_ANDROID && !UNITY_EDITOR
    // Required or the path looks like "/"
    string filePath = Application.persistentDataPath;
    filePath += "/fileData.txt";
    string contents = "Device File Data.";
#endif
```

一旦适当的预处理指令将函数的编辑器版本与 Android 版本分开，两者都可以按预期运行。

/storage/emulated/0/Android/data/com.Chapar.Project/files/fileData.txt
UnityEngine.DebugLogWrapper:Internal_Log(LogType, String, Object[])
UnityEngine.DebugLogWrapper:LogMessage(String, Object[])
UnityEngine.Debug:Log(Object)
PreprocessorDirectives:Start() (at C:/Users/leexiaofei/Documents/Books/Contents/(Chapters)/(Chapter7)/Assets/PreprocessorDirectives.cs:48)
PreprocessorDirectives:Start() (at C:/Users/leexiaofei/Documents/Books/Contents/(Chapters)/(Chapter7)/Assets/PreprocessorDirectives.cs:79)

在 Android 上，使用 Application.persistentDataPath 分配的路径看起来截然不同。相同的路径分配在编辑器中可用，但会指向用户文件夹中的隐藏目录，远不如项目目录方便。

从某种意义上说，预处理指令意味着支持多个代码库。一段代码用于编辑器，另一段用于目标平台。想象一下，你需要支持多个代码项目：一个是 Objective-C 或 Swift（即 iOS 在 Xcode 中原生运行的语言），另一个是在 Android Studio 中用 Kotlin 编写的项目，还有可能是用于 Windows 的 C++ 等等。每个平台的列表可以一直列下去。

在 Unity 3D 中使用预处理指令无疑会增加一些复杂性。如果没有预处理指令，你需要在代码中为每个可能的目标操作系统使用 if else 语句。预处理指令是更好的替代方案。

### 7.11.4 警告

出于调试目的使用 #define 时，经常需要提醒自己某些指令已启用。添加一个提醒，指示某个指令处于活动状态，这很有用。在 Unity 中，UNITY_EDITOR 指令可用，不过，如果你有必要，可以在正在使用的类中隐藏它。

作为一种自我提醒，可以在 #if 之后添加 #warning，以在 Unity 3D 中提醒你正在对指令进行修改。

```csharp
void UseWarning()
{
#if UNITY_EDITOR && TESTING
#warning TESTING MODE ACTIVE
#endif
}
```

将此内容添加到代码后，当 Unity 3D 解释脚本时，你会收到一条警告，内容为 'TESTING MODE ACTIVE'：

```
Assets\PreprocessorDirectives.cs(130,10): warning CS1030: #warning: 'TESTING MODE ACTIVE'
```

这段文本可以是你喜欢的任何内容，只要你给自己的警告信息有意义即可。警告信息没有特殊格式。#warning 后面一行出现的任何内容，都会显示在 Unity 3D 控制台中。因此，你的消息需要保留在 #warning 出现的那一行。其余 #define 预处理指令也是如此。经验法则是，这些内容应简短且全大写。全大写写法并非强制，但属于常见做法。这有助于指出代码中任何此类特殊情况定义的位置。

### 7.11.5 组织

组织工作是一场持久战。在 Visual Studio 中，你有用于折叠代码的小方框。#region NAME 是一个有用的指令，可帮助保持开发环境的整洁。

```csharp
#region FirstSection
void FirstFunctionInFirstSection()
{
 //Do things here
}
void InFirstSection()
{
 //Do other things here
}
#endregion
```

向代码中添加区域可以帮助折叠代码段。添加太多不同的 #ifdef 和 #region 标签可能会适得其反。如果代码中井号标记的数量多于实际函数，就违背了最初使用它们的目的。

![](img/c2d973d966e3bd0374c67db0671bafd0_523_0.png)

在长类中明智地使用时，少量区域会很有帮助。一个 #region 可以嵌套在另一个 #region 内部。进入区域后，你可以折叠长函数的各个部分，以帮助观察可能相距甚远的变量之间的关系。

### 7.11.6 我们学到了什么

在介绍一些错误处理概念后，我们将再次回到某些预处理指令。一般来说，预处理器对代码的工作方式更接近于注释。因此，我们可以使用预处理指令，根据类开头的单个 #define 来管理不同的代码块。

指令可用于许多不同的目的：最常见的一种是管理多平台工作。使用预处理指令，你可以根据设备型号设置不同的屏幕分辨率。

## 7.12 Try Catch Finally

处理诸如未使用变量之类的少量警告足够简单；但如果这些警告太多，可能会导致重要警告被遗漏的情况。一般来说，最好将警告减少到绝对最少，或者至少不要有任何意外警告。

有些情况下，我们可能希望获得特定警告。例如，当我们尝试从网页读取统一资源定位符 (URL) 而服务器宕机时，我们不希望游戏直接崩溃或冻结。

也有些情况下，你可能预期某些值不正确。在与用户交互时，你可能期望得到一个数值，却得到一个字母。与其让游戏冻结并崩溃，不如在输入被纠正之前忽略该输入。

### 7.12.1 基本示例

从第 7 章 Unity 项目中的 TryCatchFinally_Scene 开始，打开同名游戏对象上的 TryCatchFinally 脚本。在 DontUseTryCatch() 函数中，int.Parse() 用于读取字符串并提取整数值。

```csharp
void DontUseTryCatch()
{
    int i = 0;
    i = int.Parse("1");
    // this does work, and we get 1
    Debug.Log("i is " + i);

    int j = 0;
    j = int.Parse("One");
    // throws an error

    Debug.Log("j is " + j);
    // never gets called, the game stopped.
}
```

在第一段代码中，我们解析包含 "1" 的字符串，并将 int 1 赋值给 int i。在第二段代码中，我们解析字符串 "One"，Unity（或者更准确地说是 C#）会报错，游戏停止。

你的游戏（无论是移动端还是其他平台）早已崩溃。为了防止 Unity 3D 崩溃，使用 try-catch 模式可以帮助阻止错误输入导致游戏崩溃。

```csharp
void UseTryCatch()
{
    int i = 0;
    try
    {
        i = int.Parse("One");
    }
    catch
    {
        i = 1;
    }
    Debug.Log("i is " + i);
}
```

使用上述代码后，控制台会打印 "i is 1"。将字符串 "One" 解析为 1 的尝试失败了，但没有报错，游戏也没有停止。代码使用 catch 将 1 赋值给 i，catch 仅在 try 块失败时执行。我们怎么知道它失败了？没有任何警告、调试日志或任何迹象表明 Parse("One") 失败了。

```csharp
void UseTryCatchWithException()
{
    int i = 0;
    try
    {
        i = int.Parse("One");
    }
    catch (Exception e)
    {
        Debug.Log(e.Message);
        i = 1;
    }
    Debug.Log("i is " + i);
}
```

向 catch 块添加 (Exception e) 会留出一个输入变量，供 try 用于分配异常。Exception 类型来自使用 System（一个核心 .NET 库）。e.Message 的输出可以告知我们在读取字符串时，Parse 函数的哪部分没有正常工作。

![](img/c2d973d966e3bd0374c67db0671bafd0_525_0.png)

try{} 语句会尝试处理输入值。如果成功，i 会被赋予一个有效数字。如果失败，catch{} 语句会捕获失败的内容。从此，你可以决定如何绕过该错误。





```
void UseCheckExceptions()
{
    object[] objs = new object[] { 7.0, "23", null, "seventeen" };
    Debug.Log("Check for Exception.");
    foreach (object o in objs)
    {
        CheckException(o);
    }
}
```

```
void CheckException(object o)
{
    int i = 0;
    try
    {
        i = (int)o;
        Debug.Log("I guess it wasn't an int.");
    }
    catch (Exception e)
    {
        Debug.Log(e.Message);
    }
}
```

从给定对象中，我们可以尝试将其转换为 int 以拆箱一个值。在上面的示例中，我们有四个对象，它们都不是 int，并且每个对象是否能被 C# 转换为 int 都不确定。我们可以通过向 catch{} 中传入一些参数，来获取更多关于出了什么问题的信息。首先，我们需要在类的开头添加一个新的指令。这意味着我们不仅知道 try{} 失败了，还知道失败的原因。我们可以针对失败创建特定的响应。当失败出于不同原因时，我们可以为每种情况创建不同的 catch。

## 7.12.2 异常消息

Exception 是一种用于捕获所有异常类型的通用兜底异常。更具体的 NullReferenceException 和 InvalidCastException 是上述示例中提到的两种。

```
void CheckExceptionType(object o)
{
    int i = 0;
    try
    {
        Debug.Log("Got: " + o);
        i = (int)o;
    }
    catch (NullReferenceException e)
    {
        Debug.Log("NullReferenceException " + e.Message);
    }
    catch (InvalidCastException e)
    {
        Debug.Log("InvalidCastException " + e.Message);
    }
    catch (Exception e)
    {
        Debug.Log("Unexpected Exception " + e.Message);
    }
}
```

CheckExceptionType() 函数可以检查来自对象的不同类型的输入问题。在将不同类型转换为 int 时，我们通常会得到 InvalidCastException。在数组中捕获 null 的情况下，我们会得到 NullReferenceException。在所有情况下，程序都不会像通常那样中断游戏。这在处理不可靠的数据源时提供了一定的安全保障。例如，由玩家填写的文本输入字段或调用 Web URL 可能会返回意外的数据类型。因为我们能够捕获此问题并决定如何处理它，所以可以避免游戏出现执行错误。在场景中，一个 InputText 字段居中显示在 Game 视图中。

![](img/c2d973d966e3bd0374c67db0671bafd0_527_0.png)

该字段连接到一个名为 TextInputChanged() 的函数，其中字段的文本被发送到函数的参数以进行评估。然后将文本发送到一个函数以解析为 int 值。

```
void ConvertFromStringToInt(string input)
{
    int i = 0;
    try
    {
        i = int.Parse(input);
        Debug.Log("int parse successful, got " + i);
    }
    catch (Exception e)
    {
        Debug.Log(e);
        try
        {
            i = (int)float.Parse(input);
            Debug.Log("float parse successful, got " + i);
        }
        catch{
            Debug.Log("input wasn't a float or an int.");
        }
    }
}
```

第一个 try{} 块使用 int.Parse() 来检查字符串中的整数值。如果失败，我们则尝试查找浮点值，例如 1.0。嵌套的 try-catch 将为我们提供两种将字符串转换为整数值的方法。

即使输入不是数值，我们也会得到一个异常而不是崩溃。如果我们期望的是数值，可以简单地要求玩家尝试提供数值输入。与使用 Debug.Log 不同，我们可以打开一个信息弹出窗口，要求不同的输入，并让玩家重试。

## 7.12.2.3 自定义异常

处理许多不同的条件会使调试变得复杂。查找和处理特定错误条件的最佳方法是使用自定义异常代码。

```
public class MyException : Exception
{
    public MyException()
    {

    }
    public MyException(string message) : base(message)
    {

    }
    public MyException(string message, Exception innerException)
        : base(message, innerException)
    {

    }
}
```

像 int 和 float 这样的类具有 Parse() 函数。该函数尝试读取字符串，并将字符串中的字符解释为数值。如果失败，它会创建一个新异常并抛出。在一个简单的示例中，我们将使用 ValidateRange() 函数来检查数字数组中 0 到 100 之间的整数值。

```
void ValidateRange(int i)
{
    if (i > 100)
    {
        MyException e = new MyException(i + " is above range.");
        e.Number = 100;
        throw e;
    }
    else if (i < 0)
    {
        MyException e = new MyException(i + " is below range.");
        e.Number = 0;
        throw e;
    }
}
```

```
try
{
    ValidateRange(i);
    Debug.Log("input: " + i + " is in range.");
    /* this works a little bit like this */
    /*
     MyException e;
     */
    /*
     ValidateRange(i, out e);
     */
}
catch (MyException e)
{
    Debug.Log(e.Message + "value bypassed:" + e.Number);
}
```

在我们之前见过的一些 C# 语法中，我们可能会预期 Exception 需要先进入一个函数才能出来。当我们使用 throw 时，Exception 会在没有任何可见变量来确认其存在的情况下出现，然后才在 catch 参数中使用。此外，唯一会执行的 catch 块是与匹配的 Exception 类型对应的那个。

```
void UseCustomExceptions()
{
    int[] inputs = new int[] { 0, 1, -10, 50, 100, 3000 };
    foreach (int i in inputs)
    {
        try
        {
            ValidateRange(i);
            Debug.Log("input: " + i + " is in range.");
        }
        catch (MyException e)
        {
            Debug.Log(e.Message + "value bypassed:" + e.Number);
        }
    }
}
```

如果值抛出异常，则 try{} 块退出并跳转到 catch() 块。一旦进入 catch() 块，我们就会读回消息以及输入值传递的值。如果 ValidateRange 没有抛出任何异常，那么我们会得到 try 块中的 Debug.Log()，指示输入值通过了验证。

```
input: 0 is in range.
UnityEngine.Debug.Log(Object)
input: 1 is in range.
UnityEngine.Debug.Log(Object)
-10 is below range.value bypassed:0
UnityEngine.Debug.Log(Object)
input: 50 is in range.
UnityEngine.Debug.Log(Object)
input: 100 is in range.
UnityEngine.Debug.Log(Object)
3000 is above range.value bypassed:100
UnityEngine.Debug.Log(Object)
```

我们可以为 Exception 添加多个可能的 catch。但是，我们可以抛出不同类型的异常，而不仅仅是 MyException。对于验证场景对象，如果提供的对象不是 gameObject，我们可以抛出 NullReferenceException。

一旦捕获了异常，我们就可以检查是什么情况抛出了消息，然后做出相应的反应。在无法想到每一种可想象情况的情况下，我们还有一个最后的关键字可以帮助我们。

## 7.12.4 Finally

为了完成我们的 try{}catch{} 语句，我们可以添加一个 finally{} 语句。由于这里没有做任何复杂的操作，我们只需要以下内容：

```
void UseFinally()
{
    try
    {
        ValidateRange(101);
    }
    catch (MyException e)
    {
        Debug.Log(e.Message);
    }
    finally
    {
        Debug.Log("Done.");
    }
}
```

在这种情况下，finally{} 语句是不必要的。finally 派上用场的地方是那些事后需要进行清理的函数。在解析玩家输入后，我们可能想要清除锁定输入字段，或者切换 UI（用户界面）面板到新屏幕。finally{} 块仅在 try 和 catch 完成任务后运行一次。





## 7.12.5 使用中的 Try-Catch 和 Finally

使用 System.IO 和 StreamWriter 函数时，我们经常会遇到一些 UnauthorizedAccessExceptions。这通常是因为路径写错了。

```
void UseWriteToFile()
{
 string path = System.IO.Directory.GetCurrentDirectory();
 FileStream file = null;
 FileInfo info = null;
 try
 {
 info = new FileInfo(path + "//FinalFile.txt");
 file = info.OpenWrite();
 for (int i = 0; i < 255; i++)
 {
 file.WriteByte((byte)i);
 }
 }
 catch (FileNotFoundException e)
 {
 Debug.Log(e.Message);
 }
 catch (UnauthorizedAccessException e)
 {
 Debug.Log(e.Message);
 }
 finally
 {
 if (file != null)
 {
 file.Close();
 }
 }
}
```

考虑到这一点，我们使用 try{} 在项目目录中创建一个名为 FinalFile.txt 的新文件。创建后，我们打开它进行写入，然后使用 file.WriteByte() 添加一堆字符。如果我们没有权限写入此目录，我们会使用 UnauthorizedAccessException 捕获该问题，并让 Unity 3D 告诉我们是否出现了问题。如果文件已写入，则使用 finally{} 块将其关闭。

## 7.12.6 我们学到了什么

此处使用的表示法创建了一种干净整洁的方式来创建文件、检查问题并完成文件写入过程。这些块很清晰，并且遵循了正确的程序。我们还可以有趣地了解字体中所有不同的字符。

![](img/c2d973d966e3bd0374c67db0671bafd0_532_0.png)

在 file.txt 中，在开始看到字母和数字之前，我们会得到许多奇怪的字符。除了不寻常的字符之外，了解 try-catch-finally 过程如何用于网络连接也很重要。

当通过超文本传输协议（HTTP）建立连接以从互联网获取图像或从 Web 服务器获取模型时，我们会想确保连接没有在中途断开。可能用户名和密码不正确。所有这些情况都需要在我们到达 finally{} 块并假装一切都按预期进行之前被捕获。

写入 file.txt 后，您可以获取文件属性并将其更改为只读。这将抛出异常，您将收到以下错误：

```
Access to the path "C:\file.txt" is denied.
UnityEngine. Debug.LogWarning(Object)
Warnings:Start () (at Assets/Warnings.cs:26)
```

这意味着 try{} 块失败并且 catch{} 块已被激活。当到达 finally{} 块时，文件为 null 且不需要关闭。

Unity 3D 经常会抛出许多不同类型的异常。您可能需要移动一个对象，并想捕获数字失控的情况，或者怀疑可能会抛出除以零异常。如果您使用 try{} 和 catch{}，这些情况更容易处理。

## 7.13 IEnumerator

C# 有几个内置接口。IEnumerator 只是其中之一。我们使用了 IComparer 接口来对游戏对象之间的距离进行排序。接口的实用性是减少工作的一种手段。任何出现几次以上的任务都应该导向工作简化。

枚举器是用于遍历数组的系统。前缀字母是 I，所以它是一个接口，但这到底是什么意思？IEnumerator 是我们在带有枚举器接口的对象数组上使用的东西。

问题始于一个长长的项目列表。通常的 for(int i = 0; i < arrayLength; i++) 对大多数情况都很有效，事实上你只需使用它就可以应付。有些情况下，此类数据不是以数组形式呈现，而是以 IEnumerator 形式呈现。可扩展标记语言（看起来很像数据网页）并不总是以数组形式向您呈现其数据。我们将在后面关于读写数据的章节中了解更多相关内容。

在这种情况下，我们被迫使用 foreach 或 while 循环。但是，这些循环的使用方式并不像您可能预期的那样简单。一旦您了解其工作原理，您会发现遍历大型数组非常容易。

## 7.13.1 枚举

在创建自己的枚举器之前，先看看它是如何使用的会更容易。IEnumerator 是一个带有一个属性和两个方法的接口。唯一的属性称为 Current，我们可以使用的两个方法称为 Reset 和 MoveNext。

## 7.13.1.1 基本示例

让我们在 Enums 项目的 Assets 目录中找到 Enums 类。

```
int[] intArray = new int[] { 10, 20, 30, 40, 50, 60, 70, 80, 90, 100 };
void UseIntEnumerator()
{
    IEnumerator intEnumerator = intArray.GetEnumerator();
    while (intEnumerator.MoveNext())
    {
        Debug.Log("Current int: " + intEnumerator.Current);
    }
    // Current int: 10
    // Current int: 20
    // Current int: 30
    // Current int: 40
    // Current int: 50
    // Current int: 60
    // Current int: 70
    // Current int: 80
    // Current int: 90
    // Current int: 100
}
```

这是 IEnumerator 所做工作的一个相当简短的示例。首先我们获取一个整数数组，尽管数组可以是任何类型。我们将数组命名为 intArray，只是为了保持简单。数组有一个名为 GetEnumerator() 的方法，它返回 IEnumerator 类型。要使用它，我们可以分配一个变量，在此情况下作为 IEnumerator 类型分配给 intArray.GetEnumerator()；

变量 intEnumerator 是一个 IEnumerator，具有几个简单的函数。在 Visual Studio 中查看 IEnumerator 将揭示以下内容：

![](img/c2d973d966e3bd0374c67db0671bafd0_533_0.png)

重要的是要注意，IEnumerator intEnumerator 是一个对象。要将其用于其他用途，我们需要将其强制转换为我们期望的任何类型。我们以后需要记住这一点。我们可以在 while 循环之外使用 IEnumerator o。

```
void UseWithoutLoop()
{
    IEnumerator intEnumerator = intArray.GetEnumerator();

    intEnumerator.MoveNext();
    Debug.Log("Current int: " + intEnumerator.Current);
    // Current int: 10

    intEnumerator.MoveNext();
    Debug.Log("Current int: " + intEnumerator.Current);
    // Current int: 20

    intEnumerator.MoveNext();
    Debug.Log("Current int: " + intEnumerator.Current);
    // Current int: 30

    intEnumerator.MoveNext();
    Debug.Log("Current int: " + intEnumerator.Current);
    // Current int: 40
}
```

这可能不是使用 IEnumerator 的最高效方式，但这很好地近似了 while 循环内部发生的情况。intEnumerator.MoveNext(); 函数调用告诉 intEnumerator 更改 intEnumerator.Current 的值。为了更清楚地说明，我们将补充 while 循环为什么有效。

```
void UseIfIterator()
{
    int[] someInts = new int[] { 1, 3, 7 };
    IEnumerator intEnumerator = someInts.GetEnumerator();
    if (intEnumerator.MoveNext())
    {
        Debug.Log("Current int: " + intEnumerator.Current);
    }
    if (intEnumerator.MoveNext())
    {
        Debug.Log("Current int: " + intEnumerator.Current);
    }
    if (intEnumerator.MoveNext())
    {
        Debug.Log("Current int: " + intEnumerator.Current);
    }
    if (intEnumerator.MoveNext())
    {
        Debug.Log("I won't get called.");
    }
}
```

将 int 数组缩短为仅三个项目后，我们将看到如果在数组长度之外使用 if intEnumerator.MoveNext() 会发生什么。intEnumerator.Current 有值吗？数组长度为三个项目，因此第四个 if 语句返回 false，第四个 Current 值不会被打印。数组的 IEnumerator 函数返回了一个用于涉及数组的任务的有用小技巧。

## 7.13.1.2 行不通的方法

对于涉及数组的许多基本任务，您可能会使用 foreach 语句。如果不使用 foreach 语句，以下代码片段可以独立工作。

```
void UseStringArray()
{
    string[] strings = new string[] { "A", "B", "C" };
    IEnumerator strEnumerator = strings.GetEnumerator();
    foreach (string s in strEnumerator)
    {
        Debug.Log(s);
    }
}
```

使用 foreach 语句时，我们可能会期望 IEnumerator 包含一些有用的内容，就像一个简单的数组一样。然而，事实并非如此。IEnumerator 类型实际上不提供对其内容的访问，除非通过 Current 提供。同样有趣的是，如果您请求 IEnumerator.Current，找到的第一个值中没有任何内容。

```
string[] strings = new string[] { "A", "B", "C" };
IEnumerator strEnumerator = strings.GetEnumerator();
Debug.Log(strEnumerator.Current);
```

尝试运行上面的代码示例，您将收到运行时错误消息：

![](img/c2d973d966e3bd0374c67db0671bafd0_535_0.png)

看来枚举过程尚未启动。这要求在 IEnumerator 变量的当前对象具有某种值之前至少使用一次 MoveNext()。正如我们所见，有多种方法可以使用 MoveNext() 从 IEnumerator 数据类型的 Current 属性获取值。

花点时间思考一下正在发生什么。IEnumerator 是由 C# 程序员编写的接口类。它的创建是为了为您（程序员）提供一种方法，以创建一个可以平滑集成到代码中的一致接口。一旦实现，其他程序员可以像使用任何其他 IEnumerator 一样使用您的类。您可以将其视为为类添加一个方便的功能。但是，要完全实现该功能并确保它按您的意愿工作，您需要了解其预期的工作方式。

## 7.13.2 实现 IEnumerator

实现枚举器涉及向起始类添加两个新成员。这意味着您可以获取任何现有类并向其添加枚举器。因此，您可以获取任何僵尸，并使该僵尸的数组可枚举。在此示例中，我们将查看 AZombie 类，它只是僵尸名称的包装器。





要遍历 AZombie 类，我们需要两个额外的类。一个是继承自 IEnumerator 的 ZombieEnumerator，另一个是继承自 IEnumerable 的接口类。IEnumerable 通过 AZombie 对象数组提供 GetEnumerator() 函数。我们从实现了 IEnumerator 接口的 ZombieEnumerator 类开始。这是一个存在于 System.Collections .NET 库中的接口。我们在 ZombieEnumerator 中存储两样东西：一个是即将被枚举的数组的引用，另一个是一个用于跟踪当前在数组中位置的 int。

```
class ZombieEnumerator : IEnumerator
{
    private AZombie[] AZombieArray;
    private int index;
}
```

要实例化 IEnumerator 对象，我们为其分配一个数组。

```
/* constructor saves the incoming array */
public ZombieEnumerator(AZombie[] zombieArray)
{
    AZombieArray = zombieArray;
}
```

在构造函数中分配局部存储的数组。接下来是 IEnumerator 接口要求的三个函数：MoveNext()、Reset() 和 Current 访问器。

```
/* MoveNext increments the locally stored */
/* index of the array and returns true */
/* so long as the index doesn't exceed */
/* the length of the stored array */
public bool MoveNext()
{
    index++;
    return index >= AZombieArray.Length;
}
```

```
/* put the array index back ahead of 0 */
public void Reset()
{
    index = -1;
}
```

```
/* return the object from the array at the */
/* index */
object IEnumerator.Current
{
    get
    {
        return AZombieArray[index];
    }
}
```

MoveNext() 会递增索引值，只要索引小于或等于可枚举对象存储数组的长度，就返回 true。Reset() 函数仅将索引值设置为 -1，因此在重置后调用 MoveNext() 时，它会返回存储数组中的第 0 个（即第零个）对象。IEnumerable.Current 对象为 Current 值显式实现了 IEnumerable 的接口。它仅提供 get{}，因为我们不希望任何东西更改数组中存储的内容。

在实现接口或任何继承自另一个类的类时，可以使用显式声明符。在实现 IEnumerable 接口时我们会再次看到这一点。

```
/* you then make an IEnumerable object where     */
/* an array of the enumerated object lives.      */
class Zombies : IEnumerable
{
    // the array to iterate through.
    private AZombie[] AZombieArray;

    // constructor to assign to the new Enumerator
    public Zombies(AZombie[] zombieArray)
    {
        AZombieArray = zombieArray;
    }

    // the explicit method which returns the IEnumerator
    // object to start enumeration
    IEnumerator IEnumerable.GetEnumerator()
    {
        return (IEnumerator)GetEnumerator();
    }

    // the actual Enumerator that's returned
    public ZombieEnumerator GetEnumerator()
    {
        return new ZombieEnumerator(AZombieArray);
    }
}
```

Zombies 类充当我们刚刚查看的 ZombieEnumerator 类的生成器。IEnumerator IEnumerable.GetEnumerator() 是满足 IEnumerable 接口的显式声明。该类存储一个 AZombie 数组，以便可以将其分配给创建的 ZombieEnumerator。

```
// the explicit method which returns the IEnumerator
// object to start enumeration
IEnumerator IEnumerable.GetEnumerator()
{
    return (IEnumerator)GetEnumerator();
}

public ZombieEnumerator GetEnumerator()
{
    return new ZombieEnumerator(AZombieArray);
}
```

为了更清晰地了解对 GetEnumerator() 的调用链是如何进行的，我们从 IEnumerator IEnumerable.GetEnumerator() 的第一个接口版本开始。这就是第一次调用的方式；然后它会查找局部 GetEnumerator，即 public ZombieEnumerator GetEnumerator()。第二个函数返回填充好的 ZombieEnumerator()。要使用新的 Enumerator，会创建一个不同 AZombie 对象的数组，并从该数组创建一个新的 IEnumerator。

```
AZombie Stubs = new AZombie("Stubs");
AZombie Bob = new AZombie("Bob");
AZombie Rob = new AZombie("Rob");
AZombie Freddy = new AZombie("Freddy");
AZombie Jason = new AZombie("Jason");
AZombie[] zombies = new AZombie[] { Stubs, Bob, Rob, Freddy, Jason };
IEnumerator zombieEnumerator = zombies.GetEnumerator();
```

新的 IEnumerator 的工作方式与我们从字符串或 int 数组创建的方式相同。要遍历 zombieEnumerator，我们使用带 while 循环的相同语法。

```
while (zombieEnumerator.MoveNext())
{
    Debug.Log(zombieEnumerator.Current);
}

// Enumerations+AZombie
// Enumerations+AZombie
// Enumerations+AZombie
// Enumerations+AZombie
// Enumerations+AZombie
// Enumerations+AZombie
```

这里的关键是，我们需要对 Current 值中包含的对象进行强制转换或拆箱。

```
// reset the enumerator after you've used it
zombieEnumerator.Reset();

while (zombieEnumerator.MoveNext())
{
    // don't forget to cast!
    AZombie z = (AZombie)zombieEnumerator.Current;
    Debug.Log(z.Name);
}

// Stubs
// Bob
// Rob
// Freddy
// Jason
```

在再次使用 zombieEnumerator 之前，我们需要对该对象调用 Reset()。这会将 Enumerator 的 Current 值设置为 -1，因此下次在 while 循环中看到 MoveNext() 时，会有一个对象可分配给 Current。

请注意 Enumerator 和 Enumerable 的使用方式。很容易将这两个接口搞混。

## 7.13.3 我们学到了什么

这是一个关于实现 IEnumerator 和 IEnumerable 接口的相当沉重的章节。这是很好的练习，了解如何实现 C# 库中的接口非常重要。

有很多酷炫的技巧可以添加到你的类中，使其功能更加完善。这确实需要更多的思考和时间，但最终你的类将对你可能正在与之合作的程序员团队中的其他人更有用。

何时决定实现这些编程功能之一，取决于你和你的团队。有时添加功能可能会使简单的类变得过于复杂。如果你愿意使用简单的代码来避免复杂性，那么你可以自由这样做。幸运的是，C# 允许你做语言中允许的几乎任何事情。语言中没有任何限制其使用方式的硬性规定。

接口不仅告诉你类中预期的内容，还告诉你如何完成它。你可以以任何你觉得合适的方式提供数据，但重要的是不要提供用于开始测试的东西。

你应该自己想办法在 IZombieEnumerator 中添加和删除动态数组中的项目。你已经实现了使 IEnumerator 接口满意所需的函数和属性，但没有什么限制你在类中添加超出 IEnumerator 接口的更多功能。

## 7.14 泛型

当你创建一个新的数据结构时，你正在为新数据创建严格的组织和命名。当你需要对该结构进行小修改以适应多个任务时，就会开始出现问题。随着项目变得更加复杂，你的数据也会变得更加复杂。

幸运的是，从 C# 2.0 版本开始，引入了泛型，使数据流更加顺畅。在 Unity 3D 中，我们习惯于使用以下语法进行强制转换，其中 (float) 将 int 1 转换为预期类型以赋值给 f。

```
void UseCastTypes()
{
    float f = (float)1.0d;
    Debug.Log(f);
} // 1
```

当然，如果我们从一开始就使用正确的类型进行赋值，就可以避免这种情况，即使用 1.0f 表示我们将 1.0d 用作 float 而不是 double。虽然 int 和 float 之间的许多转换是自动的，但并非所有转换都可以为你完成。

当面临为不同需求创建不同数据结构时，你最终会得到越来越多的新数据类型。这会导致越来越多的数据不匹配。新数据类型会削弱你的对象从其他对象继承的能力；因此，我们失去了面向对象编程语言的强大功能。

我们创建的所有形式的数据都基于 Object 类，因此我们可以使用 Object 作为共同基础来对它们进行强制转换。但是，当强制转换不正确或不知道将值转换为什么时，我们会遇到问题。这是类型安全编程语言的问题；使用对象是一种不幸的权宜之计，我们应该有更好的方法，以确保不会遇到数据不匹配的情况。

有一种方法可以使你的数据更加灵活，为此我们需要泛型类型。





## 7.14.1 泛型函数

现在我们已经看过并使用了委托和 lambda 表达式，泛型终于说得通了。泛型允许函数遵循 C# 的类型安全特性，但也允许你假装这点不那么重要。在构建涉及各种怪物的游戏时，我们很容易使用一个系统来组织游戏中使用的各种物品。如果我们要在没有泛型的世界中思考，我们就不得不为存储和分类物品及怪物制作几个不同的系统。泛型由一个函数后跟一个标识符表示，用于指示函数中预期的类型。

### 7.14.1.1 基本示例

以下代码会输出放入其中的内容的调试信息。

```
/*
/* the "generic"
/* type is indicated
/* starting with <T>
/* which is used again
/* in the parameter
/*
/*
/*
/*
/*
*/
```

```
void Log<T>(T thing)
{
    string s = "thing is: " + thing.ToString();
    s += " type: " + thing.GetType().ToString();
    Debug.Log(s);
}
```

要指示使用泛型，<T> 紧跟在函数标识符之后，T 在参数列表中再次使用。这样一来，我们就能在 Log<T> 函数中使用 int、GameObject 或 Vector3。或者，我们可以使用任何具有 ToString() 函数和类型的对象。函数 Log<T> (T thing)，其中 T 表示类型的占位符，同时接受 int 和 GameObject。没有 <T>，这对于各种其他数据类型又该如何工作呢？让我们看一个简单的修改，它会立即产生大量额外工作。

```
void LogInt(int i)
{
    string s = "int is: " + i.ToString();
    Debug.Log(s);
}
```

```
void UseLogInt()
{
    LogInt(13);
    LogInt(new GameObject("Zombie"));
    LogInt((int)new GameObject("Zombie"));
}
```

假设我们为 `int` 类型编写了一个 `LogInt`，它可能看起来像上面的代码。即使我们先将 `GameObject` 强制转换为 `int`，该函数也无法工作。毕竟，僵尸不只是数字。好吧，所以 `LogInt` 不喜欢在它的 int 中混入 `GameObject`；这说得通。到现在为止，我们应该知道不要混合类型。没有泛型，我们就不得不为每种可以转换为字符串并记录到控制台的类型编写不同的函数。尝试这样做将是巨大的时间浪费，最好也不切实际。多亏了 `<T>`，我们不需要这样做。

### 7.14.1.2 为什么是 T？

我们使用标识符 `T` 来表示函数中预期在其他地方重复使用的类型。这只是一个惯例，而不是严格的规则。我们可以打破惯例，用另一个类型标识符再次编写相同的函数，从而打破传统程序员的大脑。

```
void LogCat<LOL>(LOL cat)
{
    Debug.Log("I can has " + cat.GetType().ToString());
}
```

```
void UseLogCat()
{
    LogCat(new GameObject("GameObject")); // I can has UnityEngine.GameObject
}
```

这确实能正常工作，但几乎不合适。`T` 纯粹是一个自最初实现以来就一直沿用的惯例。这有点像 `for` 循环总是使用 `for (int i; i < 10; i++)` 来教学；在这种情况下，`int` `i` 似乎很合适。我最好的猜测是 `i` 要么来自 `integer`，要么可能来自 index，后者可以定义为项目列表。

因此，在这种情况下，泛型类型 `T` 似乎很匹配。与大部分数学不同，我们在编程中使用的字母内在含义要少得多。如果情况不是这样，那么我们就需要更多的字母。因此，最终，坚持使用 `T` 惯例会让任何其他程序员更容易理解你想要做什么。

应用案例通常需要特定的理由，即找不到其他解决方案。像这样创建和分配委托通常会被避免，因为需要为相同的函数调用编写特定代码的情况不常见。然而，这正是匿名表达式被使用的全部原因。

偶尔，当你有几个类相互继承行为时，你会希望一个类在调用函数时与其他类有不同的反应。将木桩刺入吸血鬼的心脏对僵尸来说效果截然不同。在两者上调用相同的 `OnStakedThroughHeart()` 函数应该导致执行不同的代码。

通常，你只希望僵尸和吸血鬼都使用包含 `OnStakedThroughHeart` 事件的接口；然而，你的玩家角色未必在乎他正在将桩子的尖端刺入哪个怪物。问题就从这里开始。

运行玩家的代码可能不想检查每种类型并根据遇到的不同类型决定该做什么。

## 7.14.2 使用泛型函数

泛型类型的一个好处是，你可以编写自己的数据类型（如吸血鬼或僵尸）来用作泛型类型。首先，我们将构建一个简单的僵尸类。之后，我们将探讨如何使用泛型函数在两个变量之间交换数据。本应是一项简单的任务，却将证明是我们迄今所学知识的一个有趣应用。我们将从泛型函数开始，然后观察它如何用于多种数据类型。

```
void Swap<T>(ref T first, ref T second)
{
    T temp = second;
    second = first;
    first = temp;
}
```

在你的代码中创建一个类似上面的简单泛型函数。我们有一个名为 Swap<T> 的函数，其中 T 可以是任何类型的数据。我们使用 ref T 来表示我们直接引用参数列表中使用的变量所存储的数据，而不是复制它。然后我们创建一个 T temp 来保存 second 的值。之后，我们告诉 second 采用 first 处存储的值。然后，我们告诉 first 采用在 temp 中局部存储的值。以下是该函数在使用时的样子。

```
void UseSwap()
{
    int[] ints = new int[]{ 7, 13 };
    foreach (int i in ints)
        Log(i);
    //thing is: 7 type: System.Int32
    //thing is: 13 type: System.Int32
    Swap(ref ints[0], ref ints[1]);
    foreach (int i in ints)
        Log(i);
    //thing is: 13 type: System.Int32
    //thing is: 7 type: System.Int32

    string[] strings = new string[]{ "First", "Second" };
    foreach (string s in strings)
        Log(s);
    //thing is: First type: System.String
    //thing is: Second type: System.String
    Swap(ref strings[0], ref strings[1]);
    foreach (string s in strings)
        Log(s);
    //thing is: Second type: System.String
    //thing is: First type: System.String
}
```

这会打印出 7 和 13，然后在交换应用后打印出 13 和 7。然后我们应用 Swap(ref first, ref second)；它交换数组中存储的值。无需对 swap 泛型函数做任何额外更改，我们就可以传入一个字符串数组。这会在控制台中发送 First 和 Second，然后是 Second 和 First，正如你所期望的那样。为了使这更有趣，我们将创建自己的数据形式。

```
class GenericHumanoid
{
    public string Name;
    public GenericHumanoid(string name)
    {
        Name = name;
    }
}
```

```
class GenericZombie : GenericHumanoid
{
    public GenericZombie(string name) : base(name)
    {
    }

    public override string ToString()
    {
        return "A Zombie named " + Name;
    }
}
```

```
class GenericVampire : GenericHumanoid
{
    public GenericVampire(string name) : base(name)
    {
    }

    public override string ToString()
    {
        return "A Vampire named " + Name;
    }
}
```

使用存储 Name 变量的 GenericHumanoid 类，我们需要一个带有字符串参数的构造函数来接受名称。然后，为了使类在转换为字符串时返回更有用的值，ToString() 函数被重写为返回 A Zombie 或 Vampire named Name。

```
void UseSwapGenerics()
{
    GenericHumanoid[] humanoids = new GenericHumanoid[2];
    humanoids[0] = new GenericZombie("Stubbs");
    humanoids[1] = new GenericVampire("D");
    Swap(ref humanoids[0], ref humanoids[1]);
    foreach (GenericHumanoid humanoid in humanoids)
        Debug.Log(humanoid);
    // A Vampire named D
    // A Zombie named Stubbs
}
```

如上述代码所示，UseSwapGenerics() 函数将打印出 A Vampire named D 和 A Zombie named Stubbs。这引发了关于 <T> 如何工作的几个问题。当我们混合数据类型时会发生什么？





```csharp
GenericZombie first = new GenericZombie("Rob");
string second = "Jackson";
Debug.Log(first + " " + second);
Swap(ref first, ref second);
// Error CS0411
// The type arguments for method 'Generics.Swap<T>(ref T, ref T)'
// cannot be inferred from the usage.
// Try specifying the type arguments explicitly.
```

例如，如果我们尝试将上述代码与 string 和 GenericZombie 一起使用，将会得到一个错误。方法 'Generics.Swap<T>(ref T, ref T)' 的类型参数无法从用法中推断。尝试显式指定类型参数。

当我们尝试混合不同类型时，将无法推断我们想要发生的事情。当我们告诉一个僵尸它现在是一个单词时，它不太可能变成任何可理解的东西。这对于 C# 能够解析你的代码非常重要。归根结底，在几乎没有共同点的不同类型之间转换并没有简单的方法。由你来以一种方式组织事物，这样你就不必担心交换不匹配的类型。

## 7.14.3 泛型类型

说到类型，可以创建泛型类型。你可以创建一个一开始没有特定类型的数据类型。特别是，当我们想要以特定方式组织数据时，这些非常有用。例如，如果我们想要创建一个包含三个僵尸的排序列表，我们可能想要创建新数据，即三个僵尸，但为什么要将此数据类型仅限于僵尸呢？

```csharp
class ThreeThings<T>
{
    public T FirstThing;
    public T SecondThing;
    public T ThirdThing;
    public ThreeThings(T first, T second, T third)
    {
        FirstThing = first;
        SecondThing = second;
        ThirdThing = third;
    }
    public override string ToString()
    {
        return "1:" + FirstThing + " 2:" + SecondThing + " 3:" + ThirdThing;
    }
}
```

首先创建一个带有构造函数的新类，用于持有三个相同类型的不同事物。ThreeThings<T> 的声明推断出我们将拥有一个对象，该对象包含单一泛型类型的对象。我们将能够创建一个名为 ThreeThings 的新类，用于持有三个 int、float、string，甚至 GenericZombie。

接下来，我们想要在 Start() 函数中创建一个新的 ThreeThings 对象，并使用其构造函数向其中分配三个不同的僵尸。

```csharp
ThreeThings things = new ThreeThings(
//Using the generic type 'Generics.ThreeThings<T>' requires 1 type arguments
```

但是等等；我们遇到了一个错误！所以，为泛型类型使用类构造函数涉及一个类型参数。这是什么意思？需要 <GenericZombie> 来声明泛型的类型。这意味着，当我们处理泛型类型时，需要告知 ThreeThings 它将是什么。因此，要修复这个问题，我们需要告诉 <> 它是什么。

```csharp
ThreeThings<GenericZombie> things = new ThreeThings<GenericZombie>(
    new GenericZombie("Bob"),
    new GenericZombie("Rob"),
    new GenericZombie("White"));
Debug.Log(things.ToString());
// 1:A Zombie named Bob 2:A Zombie named Rob 3:A Zombie named White
```

我们需要告诉 ThreeThings 它将以 <GenericZombie> 作为泛型类型进行处理。但是，处理泛型类型有一个更巧妙的技巧。

## 7.14.4 var

通常，当我们使用类型时，会通过显式赋值来创建类型。例如，zombie firstZombie = new zombie("Stubbs") 是一个显式类型。它是一个僵尸，在创建时我们知道这一点，因为它是僵尸类对象。这与 int a = 10; 相同，这意味着 a 是一个 int，并被赋值为 10。当类型可以是任何东西，并且我们不一定事先知道它将是什么时，情况就会改变。

对计算机来说，它在说“SomeThings 可能会变成的东西将是 WhatThreeThings 即将被分配的泛型。”我们必须提醒自己，计算机不足够聪明来弄清楚这一点。但是，我们可以使用 var 关键字以更直接的方式处理泛型。

```csharp
GenericZombie first = new GenericZombie("Stubbs");
GenericZombie second = new GenericZombie("Frankenstein");
GenericZombie third = new GenericZombie("Michael");
/*
 * Assumes the type after assigned */
var someThings = new ThreeThings<GenericZombie>(first, second, third);
Debug.Log(someThings);
// 1:A Zombie named Stubbs 2:A Zombie named Frankenstein 3:A Zombie named Michael
```

在这里，我们使用 var someThings 来告诉计算机期望将任何数据类型存储到 someThings 中。没错，任何数据类型。与任何与计算机相关的事情一样，确实存在一些限制，但 var 是一个非常开放的关键字。var 关键字的意思是，一旦赋值，就隐式获取类型。只有在实际对象被创建并分配给使用 var 创建的标识符后，该标识符才会变成一种类型。例如，我们可以用一个简单的整数来测试这一点。

```csharp
var whatAmI = 1;
Debug.Log(whatAmI.GetType());
// System.Int32
```

每个对象都有一个 GetType() 函数，用于返回相关变量的数据类型。因此，当我们创建 var whatAmI 并将其赋值为 1（一个整数）时，我们会在 Unity 控制台中得到以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_545_0.png)

结果发现，System.Int32 就是我们一直在使用的整数。如果我们对 someThings 做同样的事情会怎样？

```csharp
Debug.Log(someThings.GetType());
// Generics+ThreeThings'1[Generics+GenericZombie]
```

嗯，这有点不清楚，但我们确实知道它涉及一个 Generics 类、ThreeThings 和一个 1，该 1 指示涉及多少种不同类型，以及一个 Zombie。非常有信息量。因此，如果 var 允许我们处理任何不同的类型，为什么我们不更经常使用它呢？老实说，最好的理由不是因为代码效率。我们不想那么经常使用 var 的主要原因是清晰度。例如，我们可以使用以下代码，给任何试图跟随我们代码的程序员带来可怕的噩梦。

```csharp
int TellMeLies(float f)
{
    return (int)f;
}
```

```csharp
void UseTellMeLies()
{
    var imAFloat = TellMeLies(11.8f);
    Debug.Log(imAFloat);
    // 11
}
```

这将 11 发送到控制台；11.8f 肯定不是 11，因此 var imAFloat 确实在说谎。如果我们从一开始就说真话并使用 int imAFloat，我们可能会立即察觉到整数 imAFloat 的命名有问题。这应该促使与关心清晰命名变量的程序员开会。

在处理没有特定构造函数的泛型类时，这可能会变得有点模糊，但幸运的是编译器会为我们捕捉问题。

```csharp
class Stuff<T>
{
    T thing;
    public void AssignThing(T something)
    {
        thing = something;
    }
}
```

在这里，我们可以从一个名为 Stuff<T> 的泛型类开始，它持有 T thing。然后我们之后创建一个可用函数，在类被实例化后分配 T thing。

```csharp
var what = new Stuff<int>();
what.AssignThing(1.0f);
// cannot convert from 'float' to 'int'
```

如果我们尝试将 float 值 1.0F 分配给 Stuff<int>，我们会得到一个适当的错误，告诉我们无法将 float 分配给 int。

![](img/c2d973d966e3bd0374c67db0671bafd0_546_0.png)

这是一件好事，因为在将 float 转换为 int 值时，我们会丢失任何小数。因此，在处理泛型类型时，确实存在一些限制。它们一开始是泛型的，但一旦被赋值，就会变为所分配的类型，并且必须相应地使用。当创建 Stuff 或任何泛型类时，它被称为开放类型。一旦使用 <type> 进行了分配，它就被视为闭合类型。一旦泛型被分配，就不能重新分配。

## 7.14.5 多个泛型值

这一切都很好，但如果我们以后可能会分配多个类型，该怎么办？

```csharp
class TwoThings<T, U>
{
    public T FirstThing;
    public U SecondThing;
    public void AssignThings(T first, U second)
    {
        FirstThing = first;
        SecondThing = second;
    }
}
```

作为一名优秀的程序员，灵活性和预见性应该预料到在泛型类中使用多个类型。上述代码使用 <T, U> 来分配第一个和第二个类型。你可以考虑一个僵尸及其在僵尸军队中的军衔，或者一杯水及其满水百分比。这些任务可以按你觉得需要的任何方式完成。

```csharp
var twoThings = new TwoThings<int, double>();
twoThings.AssignThings(3, 30.0);
var differentThings = new TwoThings<GenericZombie, float>();
differentThings.AssignThings(new GenericZombie("Stubbs"), 1.0f);
```

一旦一个 TwoThings 实例被分配；你就可以将下一个 TwoThings 实例分配给两个不同的类型。每个实例都是独立的，但在分配后，它们不一定能以任何预期的方式相互交互。此功能不应影响泛型类型或函数的整体实用性。

这对泛型函数也以类似的方式工作。

```csharp
void LogTwoThings<T, U>(T firstThing, U secondThing)
{
    string log = "FirstThing is a " + firstThing.GetType();
    log += " SecondThing is a " + secondThing.GetType();
    Debug.Log(log);
}
```

所示函数只是获取两个任何类型的值，然后将它们打印到控制台日志中。

```csharp
void UseLogTwoThings()
{
    LogTwoThings(3, new GenericVampire("vlad"));
    // FirstThing is a System.Int32 SecondThing is a Generics+GenericVampire
}
```





第一个参数采用 T 的类型，第二个参数被赋予 U 的类型。我们可以结合本章中的示例，充分演示泛型如何避免类型混淆。

```
class GetTwoThings<T, U> : TwoThings<T, U>
{
    public T GetFirstThing()
    {
        return FirstThing;
    }

    public U GetSecondThing()
    {
        return SecondThing;
    }
}
```

在这里，我们将 T 和 U 用作 GetTwoThings<T, U> 类的返回值。我们还可以看到，继承自 TwoThings 时需要包含 <T, U> 类型声明。public T GetFirstThing() 返回 First Thing，而 public U GetSecondThing() 返回存储在 SecondThing 中的值。我们可以使用 LogTwoThings<T, U> 来记录在 GetTwoThings 类中使用的对象的类型。

```
var gotTwoThings = new GetTwoThings<GenericZombie, float>();
gotTwoThings.AssignThings(new GenericZombie("White"), 3.0f);
LogTwoThings(gotTwoThings.GetFirstThing(), gotTwoThings.GetSecondThing());
// FirstThing is a Generics.GenericZombie SecondThing is a System.Single
```

我们应该习惯 T 在其出现的函数或类中的出现位置。一旦在类或函数的声明中为 T 分配了类型，T 就变成了被分配的任何类型。

使用 var 作为返回类型可能很诱人。在传递数据时不具体化的便利性可以用来从函数获取数据。但是，C# 有其他机制允许这样做，而 var 不是其中之一。

```
var ReturnVar()
{
    The contextual keyword 'var' may only appear within a local variable declaration or in script code
}
```

## 7.14.6 匿名对象

从实际角度来看，你应该始终知道自己正在使用的数据类型。在将数据打包以在对象之间传递时，有时跳过编写结构体或类的工作，使用更方便的东西会更容易。

```
var things = new { someInt = 3, someClass = this };
Debug.Log("What is things?" + things);
// What is things?{ someInt = 3, someClass = Generics (Chapter7_14.Generics) }
```

可以使用 new {}; 语法将匿名对象分配给 var。var 中的对象使用没有类型的标识符命名。从上面的示例中可以看到，someInt = 3 跳过了其类型声明。

```
var moreThings = new
{
    someIntArray = new int[] { 1, 2, 3 },
    someZombie = new GenericZombie("Stubbs"),
    someQueue = new System.Collections.Queue()
};
```

```
Debug.Log("MoreThings: " + moreThings);
// MoreThings = { someIntArray = System.Int32[],
//     someZombie = A Zombie named Stubbs,
//     someQueue = System.Collections.Queue }
```

任何类型的数据都可以打包到匿名对象中。这包括其他匿名对象。

```
void acceptAThing(object thing)
{
    Debug.Log(thing);
}
```

```
acceptAThing(new { things, moreThings });
```

```
/* formatted for readability:
 *
 *  { things =
 *      someInt = 3,
 *      someClass = Generics(Chapter_14.Generics)
 *  },
 *  moreThings = {
 *      someIntArray = System.Int32[],
 *      someZombie = A Zombie named Stubbs,
 *      someQueue = System.Collections.Queue
 *  }
 */
```

可以通过 System.Object 类型将匿名对象传递给函数。不知道匿名对象中每个类型是什么，在拆箱数据时可能会导致错误。除了名称之外，使用不一定知道变量是什么的函数来处理匿名数据很容易。不建议以这种方式使用函数，可能会导致不良习惯，但了解这一点很有趣。

```
object returnsAThing()
{
    return new { things, moreThings };
}
```

```
Debug.Log("Can't use var, so let's try object:" + returnsAThing());
```

```
/* formatted for readability:
 * "Can't use var, so let's try object:"
 *  { things = {
 *   someInt = 3,
 *   someClass = Generics(Chapter7_14.Generics)
 *   },
 *   moreThings = {
 *   someIntArray = System.Int32[],
 *   someZombie = A Zombie named Stubbs,
 *   someQueue = System.Collections.Queue
 *   }
 * }
 */
```

这可能会让你认为可以使用 object 作为返回类型。这是可能的，也没有什么禁止这种滥用 object 的行为。在实践中，应该避免这样做；强类型是 C# 的优势之一，而滥用 object 充当了一种变通方法。最好避免像上面那样尴尬的代码，但了解这是可能的，很有趣。

```
things.someInt++;
// properties of the anonymous object are
// read only.
```

匿名对象看起来可能有很多灵活性，但是匿名对象中的属性是只读的，一旦对象创建就不能更改。匿名对象中的并非所有属性都是只读的。

```
moreThings.someQueue.Enqueue(30);
moreThings.someQueue.Enqueue(20);
moreThings.someQueue.Enqueue(10);
Debug.Log(moreThings.someQueue.Peek());
// 30
moreThings.someQueue.Dequeue();
Debug.Log(moreThings.someQueue.Peek());
// 20
moreThings.someQueue.Dequeue();
Debug.Log(moreThings.someQueue.Peek());
// 10
```

队列可以照常使用。只有 POD（旧式普通数据）类型会变为只读。引用类型对象可以按预期使用。

```
things.someClass.LogInt(10);
// int is: 10
```

```
var readOnlyThings = new { floatThing = 1.0f, intThing = 1 };
readOnlyThings.floatThing = 10f;
readOnlyThings.intThing = 10;
```

float 和 int 类型的值一旦赋值就无法修改。匿名对象在非常有限的情况下有用，此时声明类型可能会很麻烦。当需要在彼此靠近的两个函数之间传递大量数据时，匿名对象可能会更方便。只是在使用时请务必留下注释，以让其他人了解为什么需要该对象。

## 7.14.7 我们学到了什么

本章详细介绍了泛型的大量内容。简而言之，“泛型”是指一种类型，它可以在出现它的函数或类被使用时分配。

```
void LogTwoThings<T, U>(T firstThing, U secondThing)
```

我们可以更改泛型标识符声明中的签名顺序。当然，这会导致混淆，因此最好按顺序使用它们，尽管从技术上讲没有不良行为。var 关键字很方便，但主要在处理泛型类型时。尽可能使用显式类型的变量很重要。只有在没有其他替代方案时才应使用泛型。当你被自己的数据类型逼入绝境时，知道你有可用的选项，这是件好事。

为每种类型编写类来创建数据集合是低效的，并且排除了代码重用的可能性。当你需要为看起来行为几乎相同的不同情况创建不同的函数时，这是一个查看泛型方法来处理手头任务的好机会。

泛型方法的主要缺点是，一旦开始使用它们，就很难改掉这个习惯。如果你的代码开始时使用了太多泛型类型，你最终会编写依赖于 var 和 <T> 的代码，分布在无数不同的地方。

这会导致难以追踪的类型冲突。调试带有许多泛型类和方法的代码很困难，可能会浪费大量时间。简而言之，只有在不得不使用时才使用它们。

Unity 的 GameObject 将一个函数描述为 GetComponent<T>()，其中 <T> 是泛型类型。

```
var t = GetComponent<Transform>();
if (t is Transform)
{
    t.localPosition = new Vector3(1, 0, 0);
}
```

我们可能会在脚本中使用 GetComponent 函数来获取脚本所附加的游戏对象中的组件。获取 Transform 组件后，可以对其进行设置。另一种用法是 GetComponent(typeof(Transform))，这有点冗长，但作用相同。

## 7.15 事件

对于许多简单的任务，Unity 3D 提供了一些有用的函数，用于更新对象并在对象首次在世界中创建时执行。UI 中发生的任何鼠标单击都有就绪的事件处理程序。

当对象接收到要执行的条件时，任何操作通常都局限于该对象。使用我们已经知道的工具，我们可能会找到一些轻松传播消息的方法，但它们会很笨拙，并使用各种静态函数。这会导致意大利面条代码：相互依赖的函数调用导致难以调试，并彻夜困惑为什么一切都坏了。




将作为整个游戏中央开关板的单一大型代码集合很快就会变得非常笨拙。

委托允许实现许多不同的酷炫技巧。带有泛型的委托允许实现更多酷炫的功能，主要用于通知事件。事件充当容器或存放任意数量函数的便利位置。当事件被调用时，分配给它的所有函数都会被调用。这是一个非常棒的系统，用于通知另一个函数某个你一直在等待的事情已经发生。

我们使用诸如 `public void functionName() {//code statements}` 的声明来标识函数，这也是我们一直在做的事情。委托使用 `delegate void delegateName();` 进行声明，具体取决于你想要完成什么。首先，我们将从最小的部分开始解释所需内容，然后再举例说明它的用处。

## 7.15.1 基本示例

在 Unity 中启动 Events_Scene，在同名游戏对象上找到 Events 脚本。

通常，EventHandler 根据它将处理的事件类型来命名。在了解它们的用法后，我们再决定更好的名称。

```
class Dispatcher
{
/* indicates type of method */
/* we are declaring */
/* */

public delegate void Handler();

/* Handler is the type */

public Handler HandleDelegate;
public event Handler HandleEvent;

public void CallHandlers()
{
/* check if handle delegate */
/* has an assignment */
/* */

if (HandleDelegate != null)
{
/* call function assigned */
/* to the delegate handler */
/* */
HandleDelegate();
}
/* check if handle delegate */
/* has an assignment */
/* */

if (HandleEvent != null)
{
/* call function assigned */
/* to the event handler */
/* */
HandleEvent();
}
}
}
```

语句 `public delegate void Handler();` 是一个类型声明。创建类型后，将创建变量 `HandleDelegate`。为了等待委托被处理，我们将创建一个新的 Listener 类，其中包含一个将分配给 `HandleDelegate` 变量的函数。事件的声明语法与委托类似，只是添加了 `event` 关键字。

在许多情况下，我们假设只能将数据分配给变量。委托上分配了函数。当委托被调用时，分配的函数会被调用。分配有一个条件：签名必须匹配。委托的声明和分配给委托的函数都必须具有匹配的签名。让我们创建另一个名为 `Listener` 的新类，它应该如下所示：

```
class Listener
{
    private string Name;

    public Listener(string name)
    {
        Name = name;
    }

    public void OnDelegateHandled()
    {
        Debug.Log(Name + "'s Delegate Was Handled");
    }
}
```

创建 Listener 时，我们将 `OnDelegateHandled()` 事件分配给 Dispatcher 的 `HandleDelegate` 和 `HandleEvent` 变量。

```
/* attach the dispatcher to ourself. */
Dispatcher dispatcher = new Dispatcher();

/* make a couple of listeners to wait for the delegate or event */
Listener sigmund = new Listener("Sigmund");
Listener frasier = new Listener("Frasier");

dispatcher.HandleDelegate += sigmund.OnDelegateHandled;
dispatcher.HandleDelegate = new Dispatcher.Handler(frasier.OnDelegateHandled);
```

创建调度程序和监听器后，我们可以用两种方式之一分配委托。第一种是使用 `+=` 运算符，另一种是使用新的 `Dispatcher.Handler()` 函数初始化器。然而，第二种分配会发生一件有趣的事情。

```
dispatcher.CallHandlers();
// Frasier's Delegate Was Handled
```

只有 Frasier 的委托被处理了，当调用调度程序的 `CallHandlers()` 函数时，Sigmund 的 `OnDelegateHandled` 函数没有被调用。当调用 `new Dispatcher.Handler()` 时，`HandleDelegate` 丢失了之前的任何分配。清除委托是允许的。

```
dispatcher.HandleDelegate = null;
dispatcher.CallHandlers();
// nothing is called.
```

我们可以将 null 分配给 HandleDelegate 处理程序，当调用 CallHandlers() 时，什么也不会发生。HandleDelegate 已清除了要调用的任何函数。通过使用 event 关键字标记 HandleEvent 处理程序，我们防止了 HandleEvent 变量的误用。

```
dispatcher.HandleEvent = new Dispatcher.Handler(sigmund.OnDelegateHandled);
// The event "Events.Dispatcher.HandleEvent" can only appear on the
// left hand side of += or -= (except when used from within the type 'Events.Dispatcher')
```

错误告诉我们，在对事件进行赋值时只能使用 += 或 -= 运算符。因此，event 关键字更像是委托的特殊情况访问器关键字。当尝试将 HandleEvent 设置为 null 时，我们会看到相同的错误。

```
dispatcher.HandleEvent = null;
```

受 event 保护的委托只能使用 += 或 -= 来分配函数。

```
dispatcher.HandleEvent += sigmund.OnDelegateHandled;
dispatcher.HandleEvent = new Dispatcher.Handler(frasier.OnDelegateHandled);
dispatcher.CallHandlers();
// Sigmund's Delegate Was Handled
// Frasier's Delegate Was Handled
```

这保护变量免受错误处理或意外清除已分配给事件处理程序的任何内容。要从处理程序中删除函数，请使用 -= 运算符。

```
dispatcher.HandleEvent -= frasier.OnDelegateHandled;
dispatcher.CallHandlers();
// Sigmund's Delegate Was Handled
```

通过使用 -= 从 HandleEvent 中移除 Frasier.OnDelegateHandled，只有 Sigmund 的委托处理程序会被调用。委托和事件的操作方式基本相同。主要区别在于委托和事件被允许的保护级别。

## 7.15.2 规范事件

.NET Framework 有许多代码需要遵循的规范程序。Microsoft 描述了许多不同的最佳实践，涵盖从变量名到事件的方方面面。因此，如果我们想要遵循规范的代码程序，Microsoft 在某种程度上要求我们查看应该如何编写事件。

```
public delegate void ProperEventHandler(object sender, EventArgs args);
```

```
class ProperDispatcher
{
    public delegate void ProperEventHandler(object sender, EventArgs args);
    public event ProperEventHandler ProperEvent;
    public void CallProperEvent()
    {
        ProperEvent?.Invoke(this, new EventArgs());
    }
}
```

让我们将上面的委托添加到 EventDispatcher 类中，位于旧的 EventHandler 之后。这添加了 object sender 和 EventArgs args。我们稍后会介绍这些是什么。

在类作用域之外声明委托后，在类作用域内为委托添加一个处理程序。

```
class ProperListener
{
    private string Name;

    public ProperListener(string name)
    {
        Name = name;
    }

    public void OnProperEvent(object sender, EventArgs args)
    {
        Debug.Log(Name + "'s event from " + sender + " " + args);
    }
}
```

上面的代码应该遵循我的 MyEvent；仅为了保持一致性。接下来，我们希望通过添加 EventArgs（即事件参数）来使我们的事件更有用，这样我们的新事件就可以具有一些额外功能。EventArgs 用于将参数传递给任何监听事件的人。在创建自定义 EventArgs 之前，我们需要添加一个新的指令。

```
ProperDispatcher dispatcher = new ProperDispatcher();
ProperListener listener = new ProperListener("Sigmund");
dispatcher.ProperEvent += listener.OnProperEvent;
dispatcher.CallProperEvent();
// Sigmund's event from Events+ProperDispatcher System.EventArgs
```

参数对象和 EventArgs 是规范 .NET 事件的一部分，但我们应该如何使用它们呢？

## 7.15.3 EventArgs

系统指令让我们可以访问一个名为 EventArgs 的新类。

```
using System;
using UnityEngine;
```

EventArgs 类型来自 System，因此要基于它创建类，我们需要在类作用域中添加 using System;。完成此操作后，我们将在 EventDispatcher 的全局作用域中创建一个新类。

```
class MessageEventArgs : EventArgs
{
    public string Message;

    public MessageEventArgs(string message)
    {
        Message = message;
    }
}
```




这是一个相当简单的类。一旦创建或实例化了新的 MessageEventArgs 类，我们应该在构造函数中分配字符串消息。这里需要注意的是，自定义事件参数允许将特定事件信息传递给任何正在监听该事件的人。

要使用新的 MessageEventArgs 对象分发事件，我们需要更改委托签名以发送 MessageEventArgs 类型。

```
class ProperEventArgDispatcher
{
    public delegate void ProperEventHandler(object sender, MessageEventArgs args);
    public event ProperEventHandler ProperEvent;
    public void CallProperEvent()
    {
        ProperEvent?.Invoke(this, new MessageEventArgs("Listen to me."));
    }
}
```

在 ProperEventArgListener 类中，由事件调用的 OnProperEvent 函数必须与 ProperEventHandler 的签名匹配。

```
class ProperEventArgListener
{
    private string Name;
    public ProperEventArgListener(string name)
    {
        Name = name;
    }
    public void OnProperEvent(object sender, MessageEventArgs args)
    {
        Debug.Log(Name + "'s event from " + sender + " said: " + args.Message);
    }
}
```

现在，dispatcher 的 MyEvent 调用 EventListeners 的 CallMeMaybe 函数，而 ProperEvent 调用 CallMePlease 函数。最后，在 EventDispatcher 中，我们需要将 ProperEvent 添加到进行调用的 if 语句中。

```
ProperEventArgDispatcher dispatcher = new ProperEventArgDispatcher();
ProperEventArgListener listener = new ProperEventArgListener("Frasier");
dispatcher.ProperEvent += listener.OnProperEvent;
dispatcher.CallProperEvent();
// Frasier's event from Events+ProperEventArgDispatcher said: Listen to me.
```

MessageEventArgs() 对象是一个类，因此在使用前需要用 new 进行实例化。在 ProperEvent 参数列表中，我们使用 this 作为发送者，并将 new MessageEventArgs() 作为第二个参数。这两个值会被传递给监听器。

这里有一些我们可以使用的有趣概念。最理想的情况是拥有一个干净的事件驱动游戏。与其等待条件满足后执行某种任务，不如在事件发生前什么都不做。这种方法确保我们避免过多脚本同时更新。在 PC 上这可能不是问题；但是，一旦你想将游戏移植到移动设备上，处理器上限会低得多。

## 7.15.4 泛型 EventArgs

我们可以让多个事件派生自单个委托类型。要做到这一点，我们需要使用泛型类型来声明委托。

```
public delegate void EventHandler<TEventArgs>(object sender, TEventArgs args);
public event EventHandler<MessageEventArgs> MessageEvent;
public event EventHandler<NumberEventArgs> NumberEvent;
```

一旦在描述中使用 <TEventArgs> 创建了 EventHandler 委托，我们就使用泛型类型代替强类型作为参数列表。这意味着 MessageEvent 和 NumberEvent 都可以派生自委托 EventHandler。每个都将 TEventArgs 替换为其自身特定的 EventArg 类型。但为什么止步于此？

```
public event EventHandler<GenericEventArgs<string>> StringEvent;
public event EventHandler<GenericEventArgs<int>> IntEvent;

public class GenericEventArgs<T> : EventArgs
{
    public T Value;
    public GenericEventArgs(T arg)
    {
        Value = arg;
    }
}
```

在 GenericEventArgs 中使用泛型值允许我们使用 GenericEventArg 与委托 EventHandler 进行交互。创建事件时需要指定类型。创建参数时也必须包含匹配的类型。

```
public void CallGenericString()
{
    StringEvent?.Invoke(this, new GenericEventArgs<string>("Generic generic arg!"));
}

public void CallGenericInt()
{
    IntEvent?.Invoke(this, new GenericEventArgs<int>(42));
}
```

同样，泛型类型的监听器也必须包含具有匹配签名的事件监听器。

```
public void OnGenericMessage(object sender, MessageEventArgs message)
{
    Debug.Log(Name + " got message " + message.Message + " from " + sender);
}

public void OnGenericNumber(object sender, GenericEventDispatcher.NumberEventArgs number)
{
    Debug.Log(Name + " got number " + number.Number + " from " + sender);
}

public void OnGenericEvent(object sender, GenericEventDispatcher.GenericEventArgs<string> args)
{
    Debug.Log(Name + " got value " + args.Value + " from " + sender);
}

public void OnGenericEvent(object sender, GenericEventDispatcher.GenericEventArgs<int> args)
{
    Debug.Log(Name + " got value " + args.Value + " from " + sender);
}
```

使用事件时，仅通过少量类型定义就能获得相当大的灵活性。

```
GenericEventDispatcher dispatcher = new GenericEventDispatcher();
GenericListener sigmund = new GenericListener("Sigmund");
dispatcher.MessageEvent += sigmund.OnGenericMessage;
dispatcher.NumberEvent += sigmund.OnGenericNumber;
dispatcher.IntEvent += sigmund.OnGenericEvent;
dispatcher.StringEvent += sigmund.OnGenericEvent;

dispatcher.CallMessageEvent();
// Sigmund got message Generic Message from Events+GenericEventDispatcher

dispatcher.CallNumberEvent();
// Sigmund got number 3 from Events+GenericEventDispatcher

dispatcher.CallGenericInt();
// Sigmund got value 42 from Events+GenericEventDispatcher

dispatcher.CallGenericString();
// Sigmund got value Generic generic arg! from Events+GenericEventDispatcher
```

sigmund.OnGenericEvent 被分配给 IntEvent 和 StringEvent。为每个提供了适当的重载函数。GenericEventArgs<int> 和 GenericEventArgs<string> 允许分配找到在调用不同事件时调用哪个函数。

## 7.15.5 我们学到了什么

以直观的方式使用事件很重要。基于灵活的委托声明创建事件时，泛型增加了灵活性。使用事件而非委托的两个主要原因是：首先，事件增加了一层保护；其次，允许从单个委托类型派生出多个子类。

## 7.16 扩展函数

编写新类时，经典程序员的思维方式是编写一个单体类，在单个复杂算法中处理许多不同的任务。作为程序员，你可能会用单个复杂解决方案来应对许多不同的问题。更好的、更符合 Unity 风格的方法恰恰相反。

当我们考虑为复杂问题构建解决方案时，有时从通用解决方案开始更容易。例如，如果我们想要构建一个管理一群僵尸和人类互相追逐和吃掉对方的复杂行为，第一个想法可能是编写一个人群管理器类，跟踪每个僵尸和人类，然后根据一组参数移动每个个体。

这种方法可能会导致单一解决方案，因为我们了解场景中每个人的一切。编写这可能是一项艰巨的任务，但做对将是一项相当了不起的成就；不幸的是，有一些缺点。首先，现在你有一个需要调试的单一复杂算法，如果出现小问题。

接下来你会遇到不灵活的问题。为了获得不同的行为而重写任何东西，都会变成增加额外复杂性层。在已经复杂的类中增加额外层很容易引入更多错误，并使修复这些错误变得越来越困难。

单体方法最糟糕的部分在于，当其他人需要打开你的类并解释发生了什么时。你的代码越复杂，就越难解释。更糟糕的是，你的算法越长，就需要越多的解释。通常，没有人喜欢阅读每一个小注释，即使你在代码中写了详细的注释。

## 7.16.1 扩展

当使用 GameObject 等内置 Unity 3D 类型时，我们无法扩展这些类。如果尝试使用以下代码，我们会得到一个有趣的错误：

```
public class MyGameObject : GameObject
{
}
```

这会产生以下输出：'MyGameObject': 不能从密封类型 'GameObject' 派生。密封类意味着它是最终的，不允许任何人扩展或对 GameObject 类进行进一步修改。然而，这并不意味着我们不能给 GameObject 添加新函数。例如，如果我们想要 gameObject.NewTrick()，我们可以通过扩展方法来实现。

## 7.16.2 基本示例

让我们从 ExtensionFunctions_Scene 开始，打开同名类对象上的 ExtensionFunctions.cs 脚本。

在顶部添加 using Tricks;，以使 ExtensionFunctions : MonoBehaviour 类能够使用此类底部的命名空间内容。在更常规的情况下，你应该将命名空间放入另一个文件，但为了清晰起见，我们将在这一文件中将这两个对象合并在一起。

在命名空间中，我们需要添加一个新类，在其中使用我们的 GameObject 类。

```
namespace Tricks
{
    using UnityEngine;
    public static class GameObjectExtensions
    {
        public static void NewTrick(this GameObject gameObject)
        {
            /**
             *
             * reference this gameObject
             *
             */
            Debug.Log(gameObject.name + " has a new trick!");
        }
    }
}
```

这里我们使用静态类 GameObjectExtensions，但这可以是任何名称。只要名称能描述它将要做什么即可。命名空间 Tricks 表示一组新的函数或对象。.NET 库已经包含许多命名空间：System、System.Collections 和 Unity 3D 的 UnityEngine 命名空间。在静态 GameObjectExtensions 类中，我们添加一个新的静态函数，该函数将扩展密封的 GameObject 类。





public static void NewTrick() 是我们的扩展函数。要扩展 GameObject，我们使用参数 this GameObject gameObject，其中 this 关键字告知 C# 我们正在编写扩展方法。在参数列表中，我们使用标识符 gameObject，它在函数中作为 gameObject.name 出现。这个 NewTrick() 只是将 gameObject 的名称和 "has a new trick!" 打印到控制台。

```csharp
GameObject go = new GameObject("Penn");
go.NewTrick();
// Penn has a new trick!
```

回到挂载到 ExtensionFunctions_Scene 中 ExtensionFunctions 游戏对象上的 MonoBehaviour，我们在可用于 gameObject 类型的函数列表中看到了 Extension void NewTrick()。也许 NewTrick() 并不是 gameObject 最有趣的技巧，但这是一个不错的开始。选择 NewTrick(); 并运行游戏会将 "Penn has a new trick!" 打印到控制台。

任何其他参数都必须出现在使用 this 关键字的参数之后。根据第一个参数中 this 后面的类型，你可以更改函数以扩展不同的密封类。

```csharp
public static void Move(this GameObject gameObject, Vector3 position)
{
    gameObject.transform.position = position;
}
```

将 Vector3 position 作为第二个参数添加，然后使用 gameObject.transform.position = position; 将告诉 gameObject 更新其位置。在使用时，我们可以使用以下代码在使用 Move() 扩展函数时将 gameObject 移动到 Vector3(0, 1, 0)。尽管第一个参数是 gameObject 本身，但在使用时它不会显示。使用第一个参数引用对象的语法将函数更改为第一个参数中 this 关键字后面的对象的扩展函数。

```csharp
go.Move(new Vector3(0, 1, 0));
// changes position to 0, 1, 0
```

扩展函数可以应用于任何密封类。使用第三方库时，将你自己的函数添加到你没有源代码的类中通常很有用。

static 关键字是使函数出现在任何源代码中所必需的。包含扩展函数的类也是如此。函数所编写的静态类是函数无法独立存在的副作用。函数始终是类的成员，即使它可能与编写它的类无关。

从技术上讲，扩展函数可以编写在任何静态类中，尽管如果它们出现在不相关的类中会令人困惑。为与其所在类无关的函数命名时，清晰的命名规范和以往一样重要。

由于扩展，向密封类不断添加内容很容易。如果可能，将函数添加到类本身通常要好得多。这避免了编写任意数量扩展函数的必要性。这不仅仅适用于 gameObject。

```csharp
public static void Reset(this Transform transform)
{
    transform.position = Vector3.zero;
    transform.rotation = Quaternion.identity;
    transform.localScale = Vector3.one;
}
```

在上面的示例中，我们可以使用 gameObject.transform.Reset(); 将场景中带有 transform 的 gameObject 或任何其他对象移动到原点，并重置其旋转和缩放。然而，这确实凸显了 Reset() 可能应该出现在名为 TransformExtensions 的不同类中，或者应该吗？函数可以重载，因此我们可以在类中拥有多个 Reset() 扩展函数。

```csharp
public static void Reset(this GameObject gameObject)
{
    gameObject.transform.position = Vector3.zero;
    gameObject.transform.rotation = Quaternion.identity;
    gameObject.transform.localScale = Vector3.one;
}
```

这里我们有一个同时适用于 GameObject 和 Transform 类型的 Reset() 函数。也许我们应该将 GameObjectExtension 重命名为类似 GameExtensions 的名称。为类和函数命名是编写代码的重要部分。回到代码中仅为了重命名类或函数，这被称为重构。

### 7.16.3 使用扩展进行重载

除了通过扩展向 Transform 或 gameObject 添加新函数外，你还可以为现有函数创建新的重载。当调用新的 Reset() 扩展时，gameObject 会移动到场景的原点。这包括当它父级对象已移离原点的情况。

```csharp
public static void SetParent(this Transform child, Transform parent, bool resetToWorldPosition = true)
{
    child.SetParent(parent);
    if (resetToWorldPosition)
    {
        child.Reset();
    }
}
```

Transform 对象具有一些现有重载的 SetParent() 函数。第一个选项设置父级，但保留子级的本地位置、旋转和缩放。第二个设置父级选项在设置父级后保留世界位置。上面显示的函数在设置父级后将子级设置为场景原点。

```csharp
GameObject go = new GameObject("child");
Debug.Log(go.transform.localPosition);
// (0.0, 0.0, 0.0)
go.transform.position = Vector3.one;
Debug.Log(go.transform.localPosition);
// (1.0, 1.0, 1.0)
GameObject parent = new GameObject("Parent");
parent.transform.position = new Vector3(0,0,1);
go.transform.SetParent(parent: parent.transform, resetToWorldPosition: true);
Debug.Log(go.transform.localPosition);
// (0.0, 0.0, -1.0)
```

上面的代码片段显示在原点创建了一个新的 Child gameObject。创建后，它被重新定位到 1.0 1.0 1.0。现在该对象不再位于场景原点。创建一个“Parent”对象并将其移动到 0,0,1，即原点上方一个单位。当我们设置父级时，我们在 Transform 上使用我们重载的 SetParent 版本，并将 resetToWorldPosition: true 作为第二个参数写出。当我们检查子级的本地位置时，它报告 0.0 0.0 -1.0，这比父级的位置少 1，将子级放回场景原点。

```csharp
parent.transform.position = new Vector3(0,0,1);
//go.transform.SetParent(parent.transform, resetToWorldPosition: true);
go.transform.SetParent(parent.transform, true);
Debug.Log(go.transform.localPosition);
// (1.0, 1.0, 0.0)
```

有两个重载使用 (Transform, bool) 签名模式。内置版本使用 bool 来指示子级是否保留其相对世界位置。使用该选项后，设置父级后其 localPosition 将报告 1.0, 1.0, 0.0。通过写出 bool 参数名称 resetToWorldPosition:true，我们告诉 C# 我们想使用我们的扩展函数而不是内置版本。

### 7.16.4 魔法镜像

程序员做的大量工作是编写代码以编写更少的代码。这似乎很悖论，但大部分编程时间都花在编写由短函数调用的大型函数上。在降低复杂性的最终目标中，复杂性是不可避免的。

```csharp
GameObject original = GameObject.Instantiate(Resources.Load<GameObject>("TransformPrimitive"));
original.Mirror(new Vector3(-1, 1, 1));
```

这里我们在 GameObject 上使用一个名为 Mirror 的扩展函数，它接受一个 Vector3 值以提供镜像轴。在此示例中，我们反射 x 轴。

```csharp
public static GameObject Mirror(this GameObject original, Vector3 reflection)
{
    GameObject mirror = GameObject.Instantiate(original, original.transform.position, original.transform.rotation);
    Vector3 reflected = new Vector3()
    {
        x = original.transform.localScale.x * reflection.x,
        y = original.transform.localScale.y * reflection.y,
        z = original.transform.localScale.z * reflection.z,
    };
    mirror.transform.localScale = reflected;
    mirror.name = original.name + " Mirrored";
    UpdateReflection reflector = new UpdateReflection(original, mirror, reflection);
    return mirror;
}
```

Mirror 函数获取原始对象并创建一个克隆。然后将克隆设置为与原始对象相同的大小和位置。计算镜像缩放并将其应用到镜像对象。然后创建一个用于更新镜像对象的系统，该系统分配了原始对象、镜像对象以及用于创建镜像的反射值。





```csharp
public class UpdateReflection
{
    GameObject Mirror;
    Vector3 Reflection;

    public UpdateReflection(GameObject original, GameObject mirror, Vector3 reflection)
    {
        UpdatesReflected reflector = original.AddComponent<UpdatesReflected>();
        reflector.ReflectionUpdateEvent += OnReflectionUpdated;
        Mirror = mirror;
        Reflection = reflection;
    }

    public void OnReflectionUpdated(Transform t)
    {
        // update the mirrored position
        Vector3 reflectedPosition = new Vector3()
        {
            x = t.position.x * Reflection.x,
            y = t.position.y * Reflection.y,
            z = t.position.z * Reflection.z
        };
        Mirror.transform.position = reflectedPosition;

        // now update the mirrored rotation
        Vector3 reflectedRotation = new Vector3()
        {
            x = t.localEulerAngles.x * -Reflection.x,
            y = t.localEulerAngles.y * -Reflection.y,
            z = t.localEulerAngles.z * -Reflection.z
        };
        Mirror.transform.localEulerAngles = reflectedRotation;
    }
}
```

UpdateReflection 类跟踪两个事物：镜像对象和反射向量。创建时，它会向原始对象添加名为 UpdatesReflected 的组件。UpdatesReflected 对象具有一个更新事件，用于调用 OnReflectionUpdated 函数。更新会根据反射轴值设置镜像对象的位置和旋转。

```csharp
public class UpdatesReflected : MonoBehaviour
{
    public delegate void UpdateReflected(Transform transform);
    public event UpdateReflected ReflectionUpdateEvent;
    private void Update()
    {
        ReflectionUpdateEvent?.Invoke(transform);
    }
}
```

原始对象附加了 MonoBehaviour UpdatesReflected，其中 ReflectionUpdateEvent 调用 UpdateReflection 类中的 OnReflectionUpdated 函数。事件会传递原始对象的 transform，以便镜像对象知道原始对象的 transform 已更新到什么状态。

![](img/c2d973d966e3bd0374c67db0671bafd0_564_0.png)

由于更新事件通过 UpdateReflection 类发送到 Mirror 对象，我们得到了一个镜像原始对象位置和旋转的对象。

简化的 gameObject.Mirror() 函数调用在幕后执行了大量步骤，以创建看似简单的任务。这意味着，看似简单的任务可能隐藏着大量的复杂性。

## 7.16.5 我们学到了什么

在 Unity 3D 的小型 C# 类中经常出现的其他有趣技巧是限制库的使用量。当你添加 using System; 之类的指令时，你会包含大量需要访问的内存。运行游戏时不一定会使用这些内存；但是，编译代码时会使用。

为了方便使用，可以简单地使用如下示例：

```csharp
using Vec3 = UnityEngine.Vector3;
```

这将 Vector3 缩短为 Vec3。这样做有助于减少命名空间冲突，并加快在 MonoDevelop 的自动完成功能中选择名称的速度。正常行为始终在弹出列表中将 Vector3 放在 Vector3 上方。一段时间后，如果你习惯使用 Vec3，则可以轻松替换此行为。

通常的做法是使用常规名称，以防需要库的其余部分。但是，了解这种技巧是可能的，以防你遇到奇怪的情况。在 Unity 3D 中工作，对于 .NET Framework 提供的完整功能集，哪些代码可用、哪些不可用，存在特定的限制。

Unity 3D 的开发人员致力于支持多种不同的平台，最低公共分母设定了标准的高度。了解一门专注的语言很棒；这就是 Unity 3D 成为学习 C# 的绝佳平台的原因。一旦你了解了语言的工作原理，最好去探索其他开发环境，在那里你可以使用完整的 .NET Framework 来制作游戏。永远不要限制自己。

## 7.17 析构函数

当你忙着创建对象时，Unity 3D 正忙着清理它们。如果你快速清理它们，就可以限制 Unity 3D 执行此操作的频率和所需时间。我们在第 5 章和第 6 章中查看了构造函数。析构函数与构造函数相反。C# 是一种垃圾回收语言，因此在大多数情况下，当你的对象不再被引用时，你不需要对自己的数据进行特定的清理。但是，当你开始使用非安全代码时，可能需要更多的清理。

Unity 3D 在任何基于 MonoBehaviour 的对象被销毁后提供 OnDestroy() 事件。如果你想销毁一个不基于 MonoBehaviour 的对象，则没有 OnDestroy() 事件。因此，还有什么可做的呢？

### 7.17.1 基本示例

在 Destructors 项目中，打开附加到 Main Camera 的 Example.cs 组件，同时打开 DestroyMe.cs 文件。DestroyMe 同时具有构造函数和析构函数。

```csharp
public class SelfDestructor : Object
{
    string Name;

    // Constructor
    public SelfDestructor(string name)
    {
        Name = name;
        Debug.Log(Name + " says hello.");
    }

    // Destructor
    ~SelfDestructor()
    {
        Debug.Log(Name + " says goodbye.");
    }
}
```

析构函数可以通过类标识符前的 ~（波浪号）来识别。析构函数有点像一个外观非常简单的构造函数，在对象被垃圾回收时随时被调用。C# 是一个垃圾回收环境。特定的析构函数并没有专门写入语言中。如果几秒钟过去了，类中没有任何活动，也没有任何内容访问该类，则未使用的类会自动销毁。

```csharp
void UseSelfDestructor()
{
    SelfDestructor bomb = new SelfDestructor("Bob-omb");
    // Bob-omb says hello.

    // after ~5 seconds
    // Bob-omb says goodbye.
}
```

在 Destructors_Scene 中附加到 Destructors 游戏对象的 Destructors.cs 中，我们创建 SelfDestructor() 类的一个实例。创建新的 SelfDestructor 时，我们会给它一个名称，以便知道清理了什么以及何时清理。如果运行游戏场景，游戏开始时会在控制台中看到 "Bob-omb says hello."。

几秒钟后，我们看到 "Bob-omb says goodbye."。销毁对象还有其他方法。

```csharp
private UnityEngine.Object Bomber;
void UseDestroyBomber()
{
    Bomber = new SelfDestructor("Bomber");
    do
    {
        Bomber = null;
        GC.Collect(GC.MaxGeneration, GCCollectionMode.Forced, true);
    } while (Bomber != null);
}
```

在此代码函数中，我们分配并销毁 SelfDestructor Bomber。日志会立即显示 hello 和 goodbye。

![](img/c2d973d966e3bd0374c67db0671bafd0_566_0.png)

Bomber 继承自 Object，因此我们可以将变量存储为 UnityEngine.Object 类型的 Bomber。创建类级变量的一个奇怪副作用是，它们有时会在编辑器运行时创建。当 Bomber 变量更改为 SelfDestructor 类型时，可以观察到这一点。

![](img/c2d973d966e3bd0374c67db0671bafd0_566_1.png)

第一行会出现神秘的 "says goodbye."，并在 "Bomber says hello." 行之后再次出现。Unity 的一般做法是让 Unity（或者更准确地说是 .NET）在后台自行运行垃圾回收（GC）周期，不要干预。

一般来说，C# 中的 GC 是自动工作的。对于结构体之类的对象，GC 应该会非常快完成。只有在需要处理许多类对象时，才需要密切关注正在创建的对象数量。

自动 GC 在随机间隔执行。通常，GC 对 PC 影响不大。内存和 CPU 运行速度非常快，以至于 GC 发生时无法察觉。

在移动设备上，GC 可能会导致每隔几秒钟帧率突然下降。GC 周期之间的间隔可能取决于对象创建的频率而更长或更短。因此，构建某种方案来自行跟踪和销毁对象非常重要。强制垃圾回收通常不被推荐。在上面的日志中，这是否意味着内存中有三个 SelfDestructor 对象？很难确切说，但看起来确实如此。由于编辑器中这些奇怪的行为，很难确切地说明强制垃圾回收时事物会如何反应。

出于不可预测性的原因，最好创建一个对象池，这样可以避免在场景中创建和销毁几十个甚至数百个对象的问题。





## 7.17.2 Clearing Events or Delegates

One important function the destructor does have a purpose for when being cleared is to clear an event or a delegate. With a simple delegate and event dispatcher we'll add in a couple of Debug.Log functions to announce when the dispatcher class is created and destroyed.

```csharp
class EventDispatcher
{
    public EventDispatcher()
    {
        Debug.Log("Hello! from dispatcher");
    }

    public delegate void SomeDelegate();
    public event SomeDelegate SomeEvent;
    public void CallSomeEvent()
    {
        SomeEvent?.Invoke();
    }

    ~EventDispatcher()
    {
        Debug.Log("Goodbye from dispatcher");
    }
}
```

Then to make use of the function, we'll create a class which accepts the dispatcher as an argument in its constructor.

```csharp
class SelfCleaning
{
    public int CountDown = 3;
    private EventDispatcher Dispatcher;
    public SelfCleaning(EventDispatcher dispatcher)
    {
        Dispatcher = dispatcher;
        Dispatcher.SomeEvent += OnSomeEvent;
        Debug.Log("Hello!, connecting to dispatcher");
    }

    public void OnSomeEvent()
    {
        Debug.Log("I should be destroyed in " + CountDown--);
    }

    ~SelfCleaning()
    {
        Dispatcher.SomeEvent -= OnSomeEvent;
        Debug.Log("Goodbye!, cleaning up dispatcher");
    }
}
```

In this class, the dispatcher's events are assigned in the constructor, in the destructor we use the == operator to remove the reference from the SelfCleaning class to the event dispatcher.

```csharp
SelfCleaning Cleaner;
void UseDispatcherAndSelfCleaner()
{
    EventDispatcher dispatcher = new EventDispatcher();
    Cleaner = new SelfCleaning(dispatcher);
    while (Cleaner.CountDown > 0)
    {
        dispatcher.CallSomeEvent();
    }
    Cleaner = null;
}
```

The Cleaner class is updated for a count of three, then the variable is set to null. The dispatcher runs the event till the Cleaner's CountDown value reaches 0, so we've called the event which connects both the cleaner and the dispatcher.

![](img/c2d973d966e3bd0374c67db0671bafd0_568_0.png)

In the log we see the dispatcher is created followed by the cleaner being created and connecting itself to the dispatcher. We see the CountDown decrement, and then the logging stops for a moment. A few seconds later, the cleaner sees Goodbye where it removes its function from the dispatcher's event. After that, we see the dispatcher say Goodbye as well.
So this works well with very simple classes, but how do we handle GameObjects and MonoBehaviours?

### 7.17.3 OnDestroy

Classes which derive from MonoBehaviour use a slightly different function to destroy themselves. With a similar setup to a class which doesn't derive from MonoBehaviour, a class which does uses void OnDestroy() and not ~ClassName() to clean its own memory.
In a very simple example, we'll have the OnDestroy() function in the MonoBehaviour derived class.

```csharp
class DestroyMe : MonoBehaviour
{
    private void OnDestroy()
    {
        Debug.Log("I've been destroyed.");
    }
}

void DestroyDestroyMe()
{
    DestroyMe destroyme = gameObject.AddComponent<DestroyMe>();
    Destroy(destroyme);
}
```

As soon as the MonoBehaviour is destroyed the OnDestroy() function is called and "I've been destroyed." is printed to the Console. With a similar setup as before, we store a variable for the event dispatcher. Instead of a constructor assigning the dispatcher's event to a function, we use a separate function where we assign the event dispatcher.

```csharp
class UsesOnDestroy : MonoBehaviour
{
    DestroyEventDispatcher Dispatcher;
    private int CountDown = 3;
    public void AssignListenerUpdater(DestroyEventDispatcher dispatcher)
    {
        Dispatcher = dispatcher;
        Dispatcher.UpdateListenerEvent += OnupdateListener;
    }

    public void OnupdateListener()
    {
        Debug.Log("Got Updated");
        gameObject.transform.localScale = Vector3.one * CountDown;
        if (CountDown-- < 0)
        {
            Debug.Log("CountDown less than 0");
            Destroy(this);
        }
    }

    // One of the built-in MonoBehaviour functions
    private void OnDestroy()
    {
        Debug.Log("OnDestroy Called.");
        // similar to ~Destroy() function.
        Dispatcher.UpdateListenerEvent -= OnupdateListener;
    }
}
```

When we call the event dispatcher's event we send the listeners events until they are ready to destroy themselves.

```csharp
class DestroyEventDispatcher
{
    public delegate void UpdateListeners();
    public event UpdateListeners UpdateListenerEvent;

    public void CallUpdateListenerEvent()
    {
        int count = 0;
        while(count++ < 5)
        {
            UpdateListenerEvent?.Invoke();
        }
    }
}
```

The class that sends the MonoBehaviour holds, calls the event a few times to make the MonoBehaviour decrement the CountDown value.

```csharp
// cube primitive is created.
GameObject gameCube = GameObject.CreatePrimitive(PrimitiveType.Cube);
// the MonoBehaviour that scales the cube when the event is called
// then destroys itself once countdown is less than 0
UsesOnDestroy monoDestroyer = gameCube.AddComponent<UsesOnDestroy>();

// dispatcher will call the event that the self destroying MonoBehaviour
// is listening to.
DestroyEventDispatcher destroyDispatcher = new DestroyEventDispatcher();
// the event dispatcher is assigned to the MonoBehaviour
monoDestroyer.AssignListenerUpdater(destroyDispatcher);

// there will be a cube for a moment after start
// but it's destroyed almost right away.
destroyDispatcher.CallUpdateListenerEvent();
```

A cube primitive is created and the MonoBehaviour attached to the cube gameObject. Following the creation of the class, an event dispatcher is created. The MonoBehaviour derived class gets the assignment to the dispatcher where it assigns the event listener to the dispatcher's event.
We call the dispatcher's event which then raises the event enough times to trigger the UsesOnDestroy self destruction call Destroy(this). The final product is a scene with a cube of scale of -1 on the x, y, and z axis without any scripts attached to it. The only evidence that there was a script attached is the scale and the “OnDestroy Called.” printed to the Console.

### 7.17.4 The Ugly Truth

The unfortunate, or maybe fortunate truth to how garbage collection really works is a bit murky.

```csharp
void UseDestroyTooMuch()
{
    GameObject gameCube = GameObject.CreatePrimitive(PrimitiveType.Cube);
    UsesOnDestroy monoDestroyer = gameCube.AddComponent<UsesOnDestroy>();
    DestroyEventDispatcher destroyDispatcher = new DestroyEventDispatcher();
    monoDestroyer.AssignListenerUpdater(destroyDispatcher);

    // calling the event 100 times.
    destroyDispatcher.CallUpdateListenerEventTooManyTimes();
    // / it should be gone, but it's still listening?
    destroyDispatcher.UpdateListenerEvent -= monoDestroyer.OnUpdateListener;
    // lets disconnect the event listener.

    Debug.Log("Calling event again");
    // calling the event 100 times.
    destroyDispatcher.CallUpdateListenerEventTooManyTimes();

    Debug.Log("When will the UseOnDestroy script actually destroy itself?");
}
```

So with a different system to call the event the UsesOnDestroy class we call it 100 times.

```csharp
public void CallUpdateListenerEventTooManyTimes()
{
    int count = 0;
    while (count++ < 100)
    {
        Debug.Log("Calling Update Event.");
        UpdateListenerEvent?.Invoke();
    }
}
```

In theory, this should not actually get a response from the object listening to it, after the CountDown is less than 0 the object should destroy itself.

| Log Entry | Count |
|---|---|
| Calling Update Event. UnityEngine.Debug.Log(Object) | 100 |
| Got Updated. UnityEngine.Debug.Log(Object) | 100 |
| CountDown less than 0 UnityEngine.Debug.Log(Object) | 96 |
| Calling event again UnityEngine.Debug.Log(Object) | 1 |
| Calling Update Event. UnityEngine.Debug.Log(Object) | 100 |
| When will the UseOnDestroy script actually destroy itself? UnityEngine.Debug.Log(Object) | 1 |
| OnDestroy Called. UnityEngine.Debug.Log(Object) | 1 |

The UsesOnDestroy gets the call to destroy itself 96 more times after it should have destroyed itself. Then we call the event again after removing it from the dispatcher. So it doesn't get any additional calls.





将监听器与分发器断开连接是有效的，但脚本并未销毁自身。直到函数执行完毕后，才会调用 OnDestroy。

需要注意的是，垃圾回收是延迟的。对象在被销毁后通常仍会驻留在内存中几秒钟。因此，在实例化许多对象后，内存何时会被释放是不明确的。一旦释放，通常是一次性全部释放，并且常常会导致丢失一两帧。

## 7.17.5 我们学到了什么

当需要手动清理类时，会使用析构函数。当使用基于任何 Unity 3D 类对象的类时，不建议使用 OnDestroy() 函数来清除类创建的任何额外数据。建议任何不基于 Unity 3D 类的类使用析构函数，尽管创建不基于 Unity 3D 的类并不是常见做法。

当类向事件添加委托时，可以使用析构函数来移除委托。不幸的是，我们无法使用 -= 运算符来移除对事件监听器的引用。这仍会在内存中留下对已创建类的一些痕迹，并阻止 GC 清理该对象。

垃圾回收在固定间隔发生，通常每次遍历堆之间大约间隔一秒。堆是一块可能变得混乱的内存。当对象被移除时，它会留下一个空隙。在创建和销毁数百个对象后，堆可能变成一块由可用和不可用空间组成的“瑞士奶酪”。垃圾回收会尽可能频繁地缓解和清理堆。如果对堆进行更多处理，那么维护干净内存的性能开销将占据你的 CPU 周期。

性能与内存管理之间的平衡并不总是对你有利。随着改进的进行，可能会获得速度提升，但由你来尽可能精简内存使用，以便进行快速的 GC 遍历。

这是结构体优于类的原因之一。结构体被分配到游戏内存的不同区域，因此根本不需要垃圾回收。如果结构体作为类的一部分存储，则情况并非如此。结构体没有 ~Destroy() 函数，因此任何清理工作都需要在清除结构体之前完成。

```
struct SomeStruct
{
    public int MyInt;
    public SomeStruct(int myInt)
    {
        MyInt = myInt;
    }
}
```

```
void UseSomeStruct()
{
    SomeStruct[] LotsOfStructs = new SomeStruct[1000000];
    //allocates a bunch of memory.
    for(int i = 0; i < 1000000; i++)
    {
        LotsOfStructs[i] = new SomeStruct(i);
    }
    //as soon as we exit this function they're all gone.
}
```

归根结底，C# 允许以多种方式使用该语言；其优势远超内存管理的局限性。你创建游戏的任务不应被内存中挖洞并手动填补这些琐碎细节所阻碍。这种事情并不有趣，应该留给编写 C# 的人为你解决。

## 7.18 并发或协程

到目前为止，讨论的所有内容都是关于按顺序执行的代码编写。在代码执行过程中，每条语句都必须等待前一条语句完成其任务。大部分情况下，这都非常快速。

### 7.18.1 Yield

我们之前已经介绍过 IEnumerator 的用法；它是一个非常实用的接口，原因不止一个。IEnumerator 类型以遍历数组而闻名；此外，在 Unity 3D 中它还允许使用 yield。yield 关键字的主要目的是允许计算机继续执行函数，并允许类似于我们 Update() 循环的内容使用 yield 语句返回到该函数。

例如，如果有一个任务可能需要超过一个更新帧才能完成，我们可以使用带有 yield 的函数；这仅适用于 IEnumerator 函数。这意味着函数在被调用时开始，但随后允许我们再次返回并检查其进度。

例如，一个非常慢的函数，用随机放置的 40,000 个立方体填充场景，可能需要很长时间才能完成。

```
private bool UsedFillupObjects;
void FillupObjects()
{
    if (!UsedFillupObjects)
    {
        UsedFillupObjects = true;
        int numObjects = 50000;
        GameObject[] lotsOfObjects = new GameObject[numObjects];
        for (int i = 0; i < numObjects; i++)
        {
            GameObject g = GameObject.CreatePrimitive(PrimitiveType.Cube);
            g.name = i.ToString() + "_Cube";
            g.transform.position = new Vector3()
            {
                x = Random.Range(-1000, 1000),
                y = Random.Range(-1000, 1000),
                z = Random.Range(-1000, 1000),
            };
            g.transform.localScale = new Vector3()
            {
                x = Random.Range(1, 10),
                y = Random.Range(1, 10),
                z = Random.Range(1, 10)
            };
            lotsOfObjects[i] = g;
        }
        Debug.Log("Finished at: " + Time.fixedUnscaledTime);
    }
}
```

Unity 3D 会在游戏开始前等待此函数完成而卡死几秒钟。为了测量经过的时间，我们将在脚本的 Start 中记录日志，并在函数在第一个 Update() 循环中完成后再次记录日志。

```
private void Start()
{
    Debug.Log("Started at: " + Time.fixedUnscaledTime);
}

void Update()
{
    FillUpObjects();
}
```

取决于你的计算机速度，从脚本的 Start() 到 FillUpObjects 脚本结束的耗时会有所不同。

![](img/c2d973d966e3bd0374c67db0671bafd0_574_0.png)

解决此问题的一种方法是使用协程。在 System.Collections 库中有 IEnumerator。这是启用 foreach(thing in stuff) 枚举器类型的同类型类。

```
private bool UsedFillWithYield;
IEnumerator FillUpWithYield()
{
    if (!UsedFillWithYield)
    {
        UsedFillWithYield = true;
        int numObjects = 1000;
        GameObject[] lotsOfObjects = new GameObject[numObjects];
        for (int i = 0; i < numObjects; i++)
        {
            GameObject g = GameObject.CreatePrimitive(PrimitiveType.Cube);
            g.name = i.ToString() + " Cube";
            g.transform.position = new Vector3()
            {
                x = Random.Range(-1000, 1000),
                y = Random.Range(-1000, 1000),
                z = Random.Range(-1000, 1000)
            };
            g.transform.localScale = new Vector3()
            {
                x = Random.Range(1, 10),
                y = Random.Range(1, 10),
                z = Random.Range(1, 10)
            };
            lotsOfObjects[i] = g;
            /* Yield goes after an iteration */
            /* through the for loop. */
            yield return null;
        }
    }
    Debug.Log("Finished at: " + Time.fixedUnscaledTime);
}
```

与使用 void 不同，这里使用了 IEnumerator，然后在 for 循环结束处添加 yield return null；以便 IEnumerator 接口有内容可返回。这种新函数的调用方式与常规函数不同，如下面的调用所示：

```
StartCoroutine(FillUpWithYield());
```

StartCoroutine() 将 IEnumerator 作为协程调用。当游戏启动时，我们不会遇到卡死，但可以看到立方体在世界中填充。这是协程通常使用的一个简单示例。这是一种启动异常耗时函数的绝佳方法，无需等待其完成即可执行其余代码。使用此方法有一个缺点。仅生成 1000 个对象，创建立方体场所需的时间也要长得多。

![](img/c2d973d966e3bd0374c67db0671bafd0_575_0.png)

使用协程时，Update() 循环将继续运行。

```
int count;
void Update()
{
    /*
     * Section 7.18.1 Yield
     */
    //FillUpObjects();
    StartCoroutine(FillUpWithYield());
    Debug.Log(count++);
}
```

协程启动后，Debug.Log(count++); 会在 FillUpWithYield() 运行时继续打印数字。与不使用协程的相同函数形成对比。在不使用协程的情况下，你只需等待函数完成，然后才会调用 Debug.Log()。

### 7.18.1.1 基本示例

就游戏中可用的函数而言，协程有更多有趣的用途。为了了解其工作原理，我们将启动一个 Unity 3D 场景，并将一个名为 Concurrent 的新脚本附加到 Main Camera 上。

```
void UseDelayAStatement()
{
    StartCoroutine(DelayAStatement());    /*
     *                                      *
     * the function and parameter list      *
     * is added as a parameter to the       *
     * StartCoroutine function              *
     *                                      *
     */
}
```

```
IEnumerator DelayAStatement()
{
    Debug.Log("DelayAStatement Started at: " + Time.fixedTime);
    yield return new WaitForSeconds(3.0f);
    Debug.Log("DelayAStatement Finished at: " + Time.fixedTime);
}
```





有了上面的内容，我们可以看到语句 `StartCoroutine(DelayAStatement())`。这启动了 `IEnumerator` 函数。使用 `IEnumerator` 返回类型定义的函数，在函数体的某处必须有一个 `yield` 返回。

在 DelayAStatement 代码块中，我们看到它以 `Debug.Log("Started at:" + Time.fixedTime);` 开头，后跟 `yield` 语句。yield 语句 `return new WaitForSeconds();` 创建一个并发任务，然后在 yield 处暂停 DelayAStatement 代码块。一旦 yield 完成，它会释放函数的操作并允许其移动到下一条语句。查看启动多个并发协程也是值得的。

```
void UseMultipleDelayAStatements()
{
    for (int i = 0; i < 3; i++)
    {
        StartCoroutine(MultiDelayAStatement(i));
    }
}
```

```
IEnumerator MultiDelayAStatement(int i)
{
    Debug.Log(i + ") DelayAStatement Started at:" + Time.fixedTime);
    yield return new WaitForSeconds(3.0f);
    Debug.Log(i + ") DelayAStatement Finished at:" + Time.fixedTime);
}
```

使用上述代码，我们得到以下输出。请注意，我们正在更改 `Debug.Log()` 以包含索引，以便在执行 `MultiDelayAStatement()` 函数时识别每个函数。

![](img/c2d973d966e3bd0374c67db0671bafd0_576_0.png)

三个并发任务 0、1 和 2 按顺序启动。在它们的 `WaitForSeconds()` 之后，它们按相同顺序完成。并发协程对于许多任务很有用，包括事件和时序的设置。

## 7.18.2 设置计时器

作为一名游戏工程师，你将编写大量代码。编写计时函数应该是你只做一次的事情。考虑到这一点，你希望它具有灵活性；你编写的内容应该易于重用。一个好的计时函数应该是你可以用来为游戏中的爆炸计时、分隔怪物波次，甚至只是在屏幕上倒计时数字的东西。这些都有共同点，即灵活的时间量，因此我们将使用 float 来表示。以及时间耗尽时执行的某种操作。

```
void TheAction()
{
    Debug.Log("Doing the thing!");
}

void UseTimedAction()
{
    StartCoroutine(TimedAction(3f, TheAction));
}

private IEnumerator TimedAction(float time, Action action)
{
    yield return new WaitForSeconds(time);
    action?.Invoke();
    /* then gets called here after wait */
}
```

`UseTimedAction()` 在场景脚本的 `Start()` 中被调用。一个名为 `TheAction()` 的函数（执行某项操作）被赋值为协程中 `TimedAction()` 函数的变量。Action 类型来自 System，许多有用的基础类型也是如此。在此示例中，TheAction 只是将 "Doing the thing!" 打印到 Unity 3D 调试控制台。不过，它同样可以调用脚本来触发爆炸、开始比赛或释放一群僵尸。

```
/* we have two parts here, a delegate
 * and the IEnumerator ValueUpdater
 */
delegate void UpdateValue(float value);

IEnumerator ValueUpdater(float start, float finish, float time, UpdateValue valueUpdated)
{
    /* starting at 0 */
    /* we increment this */
    /* toward 1 */
    float t = 0;
    while (t < 1)
    {
        /* Lerp goes from start value to
         * the finish value using a range
         * from 0 to 1
         */
        float v = Mathf.Lerp(start, finish, t);

        /* increment the t value from
         * 0 to 1
         */
        t += Time.deltaTime / time;

        /* call the event assigned
         * valueUpdated?.Invoke(v);
         */

        /* wait till the end of the frame
         * before starting the while loop
         * again.
         */
        yield return new WaitForEndOfFrame();
    }
}
```

我们可以通过在协程的循环中添加重复事件，使计时器更有用。Mathf.Lerp 接受两个值，并使用 0 到 1 之间的值来解释它们之间的一个值。例如，你可以使用该函数快速获取 6 和 9 之间的中间值，结果是 7.5。

```
Debug.Log(Mathf.Lerp(6f, 9f, 0.5f));
// 7.5
```

我们使用相同的 `StartCoroutine()` 函数调用值更新器来调用我们的 lerp 协程。

```
/* starting at a value of 3, we go to 7 in 3 seconds */
StartCoroutine(ValueUpdater(6f, 9f, 3f, GetUpdatedValue));
```

GetUpdatedValue 函数从 6 开始，在 3 秒内递增到 9。线性插值，或 Lerp，不是唯一的选择。Mathf 库中还提供了 LerpAngle、SmoothStep 和 LerpUnclamped。这些与 Lerp 共享相似的参数，并且可以非常容易地互换。

将计时器包含在单个函数中可以使工作保持封装。协程将工作封装在单个函数中。使用以下代码，你可以拥有一个使用协程而不是常规计时器的重复计时器：

```
float delayTime = 2.0f;
int repeatCount = 5;
StartCoroutine(RepeatTimer(delayTime, repeatCount));
```

```
IEnumerator RepeatTimer(float delay, int repeats)
{
    while (repeats > 0)
    {
        Debug.Log("Starting timer");
        yield return new WaitForSeconds(delay);
        Debug.Log("Restarting Timer");
        repeats--;
    }
}
```

这在 IEnumerator RepeatTimer() 中使用了 while 循环。WaitForSeconds() 使用传入的参数 delay，让我们有灵活性来决定等待多久直到 RepeatTimer() 重新启动。当此 while 循环重新启动时，第一条语句 Debug.Log("Starting timer") 会立即执行。

在 `yield return new WaitForSeconds();` 语句之前的任何代码都将正常执行。这意味着你可以在 yield 之前设置新的 GameObjects、添加组件并构建任意数量的系统。一旦 WaitForSeconds() 语句完成，随后的所有行都将正常执行。因此，任何需要在计时器重置之前发生的事情都应该在这里发生。

协程还可以控制另一个协程。可以设置一个对两者都可见的变量作为杀死开关。协程检查 live 布尔值是否为 true 以继续执行 while 循环。另一个协程被设置为将该布尔值设为 false。

```
bool live = true;

StartCoroutine(KillCoRoutineIn(5f));
StartCoroutine(RepeatTimer(0.2f));
```

```
IEnumerator KillCoRoutineIn(float delay)
{
    Debug.Log("Kill Switch to Hit in " + delay + " seconds");
    yield return new WaitForSeconds(delay);
    live = false;
    Debug.Log("Coroutine killed.");
}
```

```
IEnumerator RepeatTimer(float delay)
{
    while (live)
    {
        Debug.Log("Repeating...");
        yield return new WaitForSeconds(delay);
    }
}
```

## 7.18.3 委托数组

在完成时调用函数的计时器在许多方面都很有用。我们可以对协程进行修改，使其接受一个委托数组。此外，委托还可以具有返回类型来更改协程的行为。

```
delegate float ThingsToDo(string thing);
IEnumerator DoingTheThings(ThingsToDo[] things)
{
    Debug.Log("Doing the things: " + Time.fixedTime);

    foreach (ThingsToDo thing in things)
    {
        float nextTime = thing.Invoke("Doing the thing.");
        yield return new WaitForSeconds(nextTime);
    }

    Debug.Log("Things done: " + Time.fixedTime);
}
```

在这个名为 DoingTheThings() 的 IEnumerator 中，我们有一个参数，它是 ThingsToDo 的数组。如前所述，委托函数在许多不同的情况下都很有用。为此，我们将使用它们来执行一些非常基本的任务。委托只是将函数作为变量的重定向。

```
float FirstThing(string thing)
{
    Debug.Log("First thing is:" + thing + " at " + Time.fixedTime);
    return 3f;
}
```

```
float SecondThing(string thing)
{
    Debug.Log("Second thing is:" + thing + " at " + Time.fixedTime);
    return 3f;
}
```

我们可以有更多变体，但在此示例中，与 ThingsToDo 委托签名匹配的两个不同函数是 FirstThing 和 SecondThing。这些函数本身并不复杂，但这并不意味着你的函数不能做更多事情。

```
void UseThingsToDo()
{
    ThingsToDo[] someThings = new ThingsToDo[2] { FirstThing, SecondThing };
    StartCoroutine(DoingTheThings(someThings));
}
```

委托 ThingsToDo 作为一种类型可以用作数组。在此示例中，我们用与委托签名匹配的两个函数填充 someThings 变量。然后我们使用 ThingsToDo 数组启动协程 DoingTheThings。

![](img/c2d973d966e3bd0374c67db0671bafd0_580_0.png)

当协程启动时，FirstThing 和 SecondThing 函数会被同一个协程调用。函数按其添加到委托数组的顺序被调用。每个函数返回一个 float 值，用于延迟调用任何后续委托。此系统允许你设置一个操作队列。每个操作可以在下一个函数被调用之前提供自己的时间。

## 7.18.4 停止协程

要终止所有协程，`StopAllCoroutines();` 函数将终止任何正在进行的协程。在某些不常使用协程的情况下，停止任何正在进行的操作可能不会产生任何意外的副作用。





```
void UseStopAllCoroutines()
{
    StartCoroutine(GetsInterrupted());
    StartCoroutine(StopsAllCoRoutines());
}
```

```
IEnumerator GetsInterrupted()
{
    Debug.Log("Started");
    yield return new WaitForSeconds(10f);

    Debug.Log("Stopped.");
    // never gets called.
}
```

```
IEnumerator StopsAllCoRoutines()
{
    yield return new WaitForSeconds(2f);
    Debug.Log("Stopping all coroutines");
    StopAllCoroutines();
}
```

在上面的示例中，我们启动一个协程，它将在10秒后记录"Stopped."。在打印之前，我们启动另一个协程，该协程在2秒后使用StopAllCoroutines()函数。当协程被中断时，"Stopped."永远不会打印到控制台。

```
void UseStopCoroutine()
{
    IEnumerator counter = Counter();
    /*      ↓      create and      */
    /*      ↓      store the Counter()   */
    /*      ↓      as a variable and pass  */
    StartCoroutine(counter);/*      the variable to be      */
    /*      ↓      used to stop it      */
    /*      ↓                      */
    StartCoroutine(StopCounter(counter));
}
```

我们也可以传递一个IEnumerator变量来启动和停止特定的协程。Counter()函数用于每秒向控制台打印一个数字。

```
IEnumerator Counter()
{
    int i = 0;
    while (true)
    {
        yield return new WaitForSeconds(1);
        Debug.Log("Counting: " + i++);
    }
}
```

只要不调用StopAllCoroutines()，这个协程就会继续计数。要停止这个特定的协程而不停止其他协程，我们需要将IEnumerator counter传递给StopCoroutine()函数。上面示例中启动的第二个协程调用如下：

```
IEnumerator StopCounter(IEnumerator counter)
{
    yield return new WaitForSeconds(3f);
    Debug.Log("Stopping Coroutine Counter()");
    StopCoroutine(counter);
}
```

这将在3秒后停止计数器。StopCoroutine可以停止特定的协程，前提是它能作为变量访问。在某些情况下，使用此方法停止协程并不总是方便。在某些情况下，协程检查一个变量以查看是否应该继续执行会更容易。

```
bool ContinueToDoTheThing = true;
IEnumerator ChecksToKeepGoing()
{
    Debug.Log("Starting to do the thing.");
    int i = 0;
    while (ContinueToDoTheThing)
    {
        yield return new WaitForSeconds(1f);
        Debug.Log("Continuing to do the thing " + i++ + " times.");
    }
    Debug.Log("Finished the things.");
}
```

可以在协程中使用一个简单的bool值来允许其继续执行。允许协程继续的条件在计算任何yield return值之前进行检查。

```
IEnumerator StopDoingTheThing()
{
    yield return new WaitForSeconds(5f);
    Debug.Log("Setting ContinueToDoTheThing to false");
    ContinueToDoTheThing = false;
}
```

```
void UseExternalInterrupt()
{
    StartCoroutine(ChecksToKeepGoing());
    StartCoroutine(StopDoingTheThing());
}
```

要使用协程，我们同时启动两个协程。第一个检查一个bool值以继续。如果值为true，它会等待一秒，然后打印运行了多少次。第二个协程将第一个协程用于继续的bool值设置为false。

```
Starting to do the thing.
UnityEngine.Debug:Log(Object)
Continuing to do the thing 0 times.
UnityEngine.Debug:Log(Object)
Continuing to do the thing 1 times.
UnityEngine.Debug:Log(Object)
Continuing to do the thing 2 times.
UnityEngine.Debug:Log(Object)
Continuing to do the thing 3 times.
UnityEngine.Debug:Log(Object)
Setting ContinueToDoTheThing to false
UnityEngine.Debug:Log(Object)
Continuing to do the thing 4 times.
UnityEngine.Debug:Log(Object)
Finished the things.
UnityEngine.Debug:Log(Object)
```

如果仔细阅读日志，你会发现，在依赖的bool值设置为false之后，控制台打印了第4条日志。在ChecksToKeepGoing协程中，请注意while循环只在开头检查是否应该继续。协程会继续执行while语句，直到while循环再次检查bool值以重复。

## 7.18.5 我们学到了什么

协程在游戏中很有用，可以管理各种计时方面。复杂的行为通常涉及移动、逻辑和感知。一般来说，生物不会不停地移动而不暂停。可以使用常规Update（--）样式计时器，但这会变得麻烦。使用协程，我们可以自由地做出有趣的行为组合和有趣的决策。我们之前研究的协程可以执行机动和战略行为。协程还可以调用其他函数，因此不必将所有逻辑都包含在一个块中。

IEnumerator还可以启动自己的协程。这可以创建重叠的行为，每个行为都有自己的计时。结合事件处理程序，你可以在协程启动和完成时触发函数。如果事件在yield之前或之后引发，你可以在协程开始或结束时触发事件。

## 7.19 字典、栈和队列

字典类型是数组的一个有趣版本。一个基本用途是设置一个项目列表，例如僵尸、吸血鬼和狼人。然后我们可以给每个项目赋予一个值：10个僵尸，13个吸血鬼，7个狼人。如果我们想知道僵尸的数量，可以询问字典"Zombies"，我们将得到存储在"Zombies"处的值为10。

该系统的工作方式与ArrayList非常相似，只是我们想要分配一些特定的类型。Dictionary数据类型位于System.Collections.Generic下。我们将启动一个新的Dictionary项目。我们将把一个简单的Dictionaries.cs组件分配给场景中的主摄像机。

### 7.19.1 基本示例

此示例从DictionariesStacksAndQueues场景及其对应的脚本开始。

```
Dictionary<string, int> MyDictionary = new Dictionary<string, int>();
MyDictionary.Add("Zombies", 10);
Debug.Log(MyDictionary["Zombies"]);
// 10
```

```
int[] UnnamedInts = new int[1] { 10 };
Debug.Log(UnnamedInts[0]);
// 10
```

名为System.Collections.Generic的指令包含Dictionary数据类型。我们可以以多种方式使用它，但最常见的是Dictionary<string, int>组合。这允许我们使用字符串来查找字典中的值。类似于int[]数组，你可以通过数组中的索引来调用数组中的值。与使用数字来调用存储的值不同，你使用字符串作为值的名称。字典按键和值组织。字符串“Zombies”是键，它的值是上面示例中分配的10。

字典声明的结构是<第一种类型，第二种类型>，其中你使用的第一种类型称为键，第二种类型是与该键关联的值。键，即第一个值，在整个字典中必须全部唯一。

```
MyDictionary.Add("Zombies", 7);
// ArgumentException: An item with the same key has already been added. Key: Zombies
```

如果尝试使用上述代码，我们会收到错误，指出相同的键已经被添加。

使用字典时，键是用于查找与第二种类型关联的值。因此，在上述代码中，如果你询问“Zombies”，字典将无法告诉你是10还是7。要将条目添加到字典中，我们使用MyDictionary.Add(“Zombies”,10)，将带有关联值的字符串推入变量。要检索它们，我们使用类似于寻址数组的方式。

MyDictionary["Zombies"]的行为就好像它是使用.Add()语句时分配的值一样。我们也可以在字典中使用不同的类型。

```
Dictionary<int, int> intObjectPair = new Dictionary<int, Object>();
Object[] allObjects = FindObjectsOfType<Object>();
for (int i = 0; i < allObjects.Length; i++)
{
    intObjectPair.Add(i, allObjects[i]);
}
foreach (int i in intObjectPair.Keys)
{
    Debug.Log("Number:" + i + " is " + intObjectPair[i]);
}
// finds 22 objects in the scene.
```

上述代码将打印场景中找到的每个Object。具体行intObjectPair[i]就是使用int提取场景中找到的对象所需的全部内容。为了更清楚，我们可以使用以下三个语句：

```
Debug.Log(intObjectPair[0]);
// NavMeshSettings (UnityEngine.NavMeshSettings)
Debug.Log(intObjectPair[8]);
// DictionariesStacksAndQueues (DictionariesStacksAndQueues)
Debug.Log(intObjectPair[13]);
// Directional Light (UnityEngine.GameObject)
```



使用 <int, object> 键值对与使用普通数组并无太大区别。字典使用泛型来帮助实现任意类型组合之间的映射，而不仅仅是通过数字来引用对象。这些可以用于任意数量的数据系统。通常，在处理多个类似关联时，我们可以大量使用字典。

使用这种数据结构，我们可以查询场景中有多少僵尸，例如 int numZombies = MyDictionary["zombies"]；以这种方式使用字典，为存储场景中任意数量的值和对象添加了一个简单的接口。

### 7.19.2 包含键

为了让字典派上用场，我们将统计场景中有多少个名称相同的 GameObject。

```
Dictionary<string, int> objectIntPair = new Dictionary<string, int>();
GameObject[] allObjects = FindObjectsOfType<GameObject>();
for (int i = 0; i < allObjects.Length; i++)
{
    // get the name of the object
    string name = allObjects[i].name;

    // check if we have a key with matching name
    if (objectIntPair.ContainsKey(name))
    {
        // found another, add 1
        objectIntPair[name]++;
    }
    else
    {
        // found at least 1
        objectIntPair.Add(name, 1);
    }
}
```

名为 objectIntPair 的字典存储一个字符串作为对象的名称，以及一个整数来统计有多少个对象具有该名称。然后我们获取场景中所有 GameObject 的数组，名为 allObjects。

一个 foreach 循环遍历 allObjects 数组中的每个对象。对 objectIntPair 进行 ContainsKey() 检查。ContainsKey() 函数检查字典，看传递给它的字符串是否已添加到字典中。

if-else 语句使用 objectIntPair.Add(name, 1) 既向字典添加新键，又将该键的值递增到 1。如果名称已在字典中，则存储在那里的值会递增。

![](img/c2d973d966e3bd0374c67db0671bafd0_585_0.png)

场景显示，场景中有 5 个立方体、一个主摄像机、一个方向光和一个 DictionariesStacksAndQueues 对象。

### 7.19.3 栈

栈本质上是一个带有一些附加功能的数组。使用栈时，你可以使用 Push()、Pop() 和 Peek() 函数。这些函数的名称可能意义不大，但可以作为它们功能的线索。

栈本质上是一个数组，你可以在脑海中将其想象成一摞实际的书。栈顶是所有函数执行操作的位置。将对象压入栈相当于在栈顶放置另一本书。查看栈顶意味着查看栈顶书籍的内容。弹出栈意味着从栈中取走顶部项目，当然，弹出一本书本身并没有多大意义。

### 7.19.3.1 基本示例

栈是一个具有特定顺序的数组。为了维护栈的顺序，你只能使用三个命令来访问栈的内容。第一个函数是 Push()，它将新对象添加到栈顶。要查看栈顶有什么，请使用 Peek()。要从栈中获取顶部对象，请使用 Pop()。

```
Stack stack = new Stack();
stack.Push("First"); /* "First" */
stack.Push("Second"); /* ["First"] */
stack.Push("Third"); /*
    "Second"[1]
    "First"[0]
    "Third"[2]
*/
object peeked = stack.Peek();/*
    "Third"[2]
*/
Debug.Log(peeked);
// Third
```

Push() 会使栈的长度增加。栈中下方的对象无法使用 Peek() 或 Pop() 访问。这强制规定 Stack 应以特定方式访问。这种行为称为“后进先出”顺序。Peek() 将返回栈顶对象的值，但不会将其移除。

```
object popped = stack.Pop();
/*
     [Diagram: Stack visualization with "Third", "Second", "First"]
*/
Debug.Log(popped); // Third
// Second
object secondPeek = stack.Peek();
Debug.Log(secondPeek); // Second
```

要获取栈顶对象的值并将其移除，请使用 Pop()。通过弹出栈，你会缩短栈，并且顶部之前的项目会被提升。

### 7.19.4 移动栈

移动系统通常最好通过将“某物如何移动”与“请求它移动”相抽象来管理。以下示例最能说明这一点：

```
public enum Moves
{
    None,
    Left,
    Right,
    Forward,
    Backward
}
```

应将任务限制在基本参数上。让复杂行为自行运作。使用上面枚举中简短的 Moves 集合，我们可以通过栈使用简短的命令集来移动对象。

```csharp
public void Move()
{
    if (Movements.Count > 0)
    {
        StartCoroutine(Movements.Pop());
    }
}
```

```csharp
private IEnumerator MoveTo(Vector3 direction)
{
    Vector3 start = transform.position;
    Vector3 finish = transform.position + direction;
    float t = 0;
    while (t < 1)
    {
        transform.position = Vector3.Lerp(start, finish, t);
        t += Time.deltaTime;
        yield return new WaitForEndOfFrame();
    }
    Move();
}
```

名为 MoveStack 的 MonoBehaviour 具有上述两个语句。公共函数 Move() 只需查看名为 Movements 的 IEnumerators 栈，并启动栈顶的协程。Movement 栈有一个名为 Count 的属性，只要栈顶有可弹出的内容，其值就大于 0。它启动的 MoveTo 协程与我们在上一章中看到的协程类似。在协程结束时，我们再次调用 Move 以检查栈中是否有另一个对象可执行。

```csharp
private Stack<IEnumerator> Movements;

public void AddMove(Moves move)
{
    if (Movements == null)
        Movements = new Stack<IEnumerator>();

    switch (move)
    {
        case Moves.None:
            Movements.Push(MoveTo(Vector3.zero));
            break;
        case Moves.Left:
            Movements.Push(MoveTo(Vector3.left));
            break;
        case Moves.Right:
            Movements.Push(MoveTo(Vector3.right));
            break;
        case Moves.Forward:
            Movements.Push(MoveTo(Vector3.forward));
            break;
        case Moves.Backward:
            Movements.Push(MoveTo(Vector3.back));
            break;
    }
}
```

要向 MonoBehaviour MoveStack 添加移动，我们有 AddMove() 函数，它接受 Moves 枚举。switch 语句根据传入的 Moves 枚举，将带有不同 Vector3 值的 IEnumerator MoveTo() 压入 Movements 栈中。

```
GameObject capsule = GameObject.CreatePrimitive(PrimitiveType.Capsule);
MoveStack mover = capsule.AddComponent<MoveStack>();
mover.AddMove(Moves.None);
mover.AddMove(Moves.Forward);
mover.AddMove(Moves.None);
mover.AddMove(Moves.None);
mover.AddMove(Moves.Right);
mover.AddMove(Moves.None);
mover.AddMove(Moves.Right);
mover.Move();
```

这简化了游戏对象的移动。只需调用 AddMove()，然后告诉脚本 Move() 即可。在场景中，一个胶囊体出现并开始根据移动命令栈进行移动。

由于顺序是“后进先出”，栈不那么直观。你添加到栈中的最后一个命令是第一个被执行的命令。撤销列表通常是一个栈，因为你希望将最近的命令保留在栈顶。为了更好地了解执行顺序，更常使用队列。

### 7.19.5 队列

队列是先进先出。因此，通过在队列开头添加对象，它们是最先从队列中出来的。因此，在下面的代码片段中，我们按 first、second、third 的顺序将它们添加到队列中。

```
Queue queue = new Queue();
queue.Enqueue("First");
queue.Enqueue("Second");
queue.Enqueue("Third");
Debug.Log(queue.Peek());
// First
Debug.Log(queue.Dequeue());
// First
Debug.Log(queue.Dequeue());
// Second
Debug.Log(queue.Dequeue());
// Third
```

出队时，我们按添加的相同顺序得到 first、second 和 third。与使用 Push() 和 Pop() 向栈添加和移除不同，我们使用 Enqueue() 和 Dequeue() 向 Queue 类型添加和移除。Peek() 函数在 Stack 和 Queue 类型之间保持相同。

将 MoveStack MonoBehaviour 修改为 MoveQueue MonoBehaviour 会将 Stack 替换为 Queue。同样，AddMove() 函数中的命令也会从 Push() 更改为 Enqueue()。





```
private Queue<IEnumerator> Movements;

public void AddMove(Moves move)
{
    if (Movements == null)
        Movements = new Queue<IEnumerator>();

    switch (move)
    {
        case Moves.None:
            Movements.Enqueue(MoveTo(Vector3.zero));
            break;
        case Moves.Left:
            Movements.Enqueue(MoveTo(Vector3.left));
            break;
        case Moves.Right:
            Movements.Enqueue(MoveTo(Vector3.right));
            break;
        case Moves.Forward:
            Movements.Enqueue(MoveTo(Vector3.forward));
            break;
        case Moves.Backward:
            Movements.Enqueue(MoveTo(Vector3.back));
            break;
    }
}
```

协程也已从 Pop() 改为 Dequeue()，以便从 Movements 队列中执行 IEnumerator 协程。

```
public void Move()
{
    if (Movements.Count > 0)
    {
        StartCoroutine(Movements.Dequeue());
    }
}
```

Movements.Count 在 Queue 和 Stack 上的工作方式相同。MoveQueue 的使用方式与 MoveStack 相同，只是使用 Queue 而不是 Stack 可能能更好地了解它将如何移动。

```
GameObject capsule = GameObject.CreatePrimitive(PrimitiveType.Capsule);
MoveQueue mover = capsule.AddComponent<MoveQueue>();
mover.AddMove(Moves.None);
mover.AddMove(Moves.Forward);
mover.AddMove(Moves.Left);
mover.AddMove(Moves.Right);
mover.AddMove(Moves.Right);
mover.AddMove(Moves.Backward);
mover.Move();
```

### 7.19.6 我们学到了什么

组织和引用数据是编程的重要组成部分。因此，编程的大部分工作是收集、组织和重组数据；已经有许多机制可供在你自己的代码中使用。

学习 C# 中的每个系统并不是我们的目标。重要的是要记住，有一个系统可能对许多不同的情况都有用。当你开始记住它们时，以后可以查阅它们的用法。

学习任何语言最重要的一点是，存在 queue、stack 和 dictionary 等词汇，它们都以不同的方式管理数据。当你遇到看起来像是一系列需要处理的事物时，你应该查阅哪种系统最适合你当时的需求。

一次不可能学完所有内容。即使是任何编程语言的一半功能，也很难记住。不难的是在互联网上查找事物，并通过阅读一些示例来记住它们的用法。

最好的做法是观察这些结构在此处的使用方式。当你独自工作并遇到看起来熟悉的东西时，最好四处查找，并尝试回忆在这里学到的内容作为复习。然后将发现应用到当前任务中。

## 7.20 Lambda 表达式

现在我们正在遍历数组，是时候让这些数组为你工作了。Lambda 表达式对 C# 来说相对较新。该概念起源于 lambda 演算，这是 20 世纪 30 年代的发明。演算形式使用箭头，表示法有点像下面这样：

(x) -> x . x

Unity 3D 现在已更新至最新版本的 C#。Lambda 表达式最初是在 C# 3.5 中引入的。Lambda 表达式是对所谓匿名函数的升级。匿名函数基本上是可以作为变量存储的代码片段。这听起来有点像委托，在某些方面确实如此。

为了澄清，我们在前几章中已经对委托进行了一些基本用法。当我们创建委托时，需要提前做一些设置才能使用它们。只有在创建委托并定义用于保存委托任务的变量后，才能使用委托。Lambda 表达式允许在一行中创建和使用委托。

主要区别在于，匿名函数可以出现在 Start() 或 Update() 函数的中间。然后在使用前将其设置为变量。匿名函数声明后，其参数在使用它的同一语句中被赋值。因为匿名表达式在 C# 中仍然有效，因此了解它们的工作原理以及为什么 lambdas 取代了它们是件好事。

需要看到的一种奇怪的语法情况是，你可以在函数内部声明函数。

```
void UseFunctionInAFunction()
{
    /* this function is hidden outside    */
    /* of this function.                  */
    void FunctionInAFunction()
    {
        Debug.Log("I'm a function in a function.");
    };
    FunctionInAFunction();
    // I'm a function in a function.
}
```

这种做法的直接效用可能不明显，但说到保持代码可移植性时，这可能会派上用场。在能够保护和隐藏函数内部工作原理的复杂情况下，使用复杂函数作为抽象类继承的基础可能会受益。

这些奇怪情况出现的地方是委托和事件可能需要特殊情况的地方。

### 7.20.1 匿名表达式

匿名表达式基本上是可以出现在函数中间的短函数。这似乎有点奇怪，但一旦我们看到代码的样子，就会更有意义。

```
delegate void SomeDelegate();
void NamedExpression()
{
    Debug.Log("Named Expression called.");
}
void UseAnonymousExpression()
{
    // unnamed function assigned to SomeDelegate();
    SomeDelegate del = () => Debug.Log("Anonymous Expression called.");
    del += NamedExpression;
    del.Invoke();
    // Anonymous Expression called.
    // Named Expression called.
}
```

在大多数情况下，你会声明一个委托作为遵循的模板。在此示例中，一个名为 SomeDelegate() 的非常简单的委托返回 void 且没有参数。由于委托可以接受多个分配给它们的函数，上述代码显示 del 被分配了一个通过 () => Debug.Log(); 语法分配的 Debug.Log() 调用。随后是我们之前见过的更常见的 += NamedExpression; 语法。当在委托上调用 Invoke() 函数时，匿名分配和命名函数都会按分配顺序被调用。

```
delegate int Multiply(int a, int b);
void UseAnotherAnonymousExpression()
{
    Multiply m = (a, b) => a * b;
    Debug.Log("m = " + m.Invoke(5, 6));
    // m = 30
}
```

根据委托定义的复杂程度，匿名表达式的形式会有所不同。上述委托返回 int 值并接受两个参数。在函数体中，我们将 m 赋值为 (a, b) => a * b；debug 会打印出数学运算的结果。当然，这并不意味着在进行赋值时必须遵循任何规则。

```
m = (a, b) => a / b;
Debug.Log("m = " + m.Invoke(50, 5));
// m = 10
```

委托的名称是 Multiply，但我们可以“弄虚作假”，并按我们想要的方式分配委托的任何用途。这允许相当大的灵活性，尽管我们应该牢记名为 Multiply 的委托应当做它所说的事。

```
/*
 *
 *      +----------------+
 *      | input parameters |
 *      +----------------+
 *           |
 *           |
SomeDelegate del = () => {};
 *
 *           |
 *           |
 *      +----------------+
 *      | lambda expression |
 *      +----------------+
 *
 */
```

```
/*
 *
 *      +----------------+
 *      | input parameters |
 *      +----------------+
 *           |
 *           |
Multiply mult = (a, b) => a + b;
 *
 *           |
 *           |
 *      +----------------+
 *      | lambda expression |
 *      +----------------+
 *
 */
```

语法涉及两个主要部分：一组用 () 指示的输入参数，后跟 => 运算符和一个表达式。表达式可以用一组花括号封装，或者如果足够简单，表达式可以与 => 运算符出现在同一行中。Lambda 表达式旨在是简短快速的语句，因此在大多数情况下，通常使用单行且不带花括号。

这些被称为匿名表达式，因为赋值的表达式部分没有名称。当将委托分配给函数时，我们使用指向函数的名称。例如 void SomeDelegatedTask() 可以分配给委托。使用匿名表达式时，没有分配命名函数，它只是没有围绕命名函数的代码。

#### 7.20.1.1 基本示例—Action Func 和 表达式

函数旨在被重复使用。在许多情况下，编写只使用一次的委托类型可能感觉有点冗长。同样，编写用于分配给只调用一次的委托的函数也可能感觉写得过多。为了避免编写不必要的代码，lambda 函数可以减少完成复杂行为所需的多余代码量。

```
void UseAction()
{
    IEnumerator delayedCall(Action del)
    {
        Debug.Log("Delayed Call Started.");
        yield return new WaitForSeconds(3f);
        Debug.Log("Delayed Call Finished.");
        del.DynamicInvoke();
    }

    StartCoroutine(delayedCall(() => Debug.Log("A Basic Action.")));
    // Delayed Call Started.
    // (3 seconds)
    // Delayed Call Finished.
    // A Basic Action.
}
```





内部函数的这种不寻常用法也可以用来创建一个作为协程使用的 IEnumerator 函数。这样可以让这个函数保持自包含。在之前的示例中，协程中使用的函数都是独立的函数。

delayedCall 的参数是一个 Action，它是一种 Delegate 类型。要启动协程，我们在 StartCoroutine() 函数的 delayedCall 参数中分配一个 lambda 函数。Action 是一种 Delegate 类型。请记住，我们通常必须先定义委托的签名才能使用它。Action 基本上是一组预定义的委托函数。

```
void UseMoreActions()
{
    int delay = 0;
    IEnumerator delayedCall(Action<int, int> action, int a, int b, float delayTime)
    {
        yield return new WaitForSeconds(delayTime);
        action(a, b);
    }
    Action<int, int> mult = (a, b) =>
    {
        Debug.Log("a * b = " + (a * b));
    };
    Action<int, int> add = (a, b) =>
    {
        Debug.Log("a + b = " + (a + b));
    };
    Action<int, int> sub = (a, b) =>
    {
        Debug.Log("a - b = " + (a - b));
    };

    StartCoroutine(delayedCall((a, b) => Debug.Log("a: " + a + " b: " + b), 2, 3, delay++));
    // a: 2 b: 3
    StartCoroutine(delayedCall(mult, 3, 5, delay++));
    // a * b = 15
    StartCoroutine(delayedCall(add, 7, 13, delay++));
    // a + b = 20
    StartCoroutine(delayedCall(sub, 23, 7, delay++));
    // a - b = 16
}
```

这里的乐趣之一是在函数内部重用代码。上面的示例中使用了三个特定的 Action：mult、add 和 sub。这些 Action 在协程提供的延迟后打印出结果。无需编写任何额外代码，上面的代码可以继续每秒打印更多行数学计算结果。

Action 为输入参数提供了许多预定义的变体。Func 是另一种具有返回值的委托类型。Func 是带有返回值的 Action。在定义 Func 时，您可能会注意到 Visual Studio 提供的自动完成功能有一些额外的语法表示。

![](img/c2d973d966e3bd0374c67db0671bafd0_594_0.png)

```
Func<int, int> intOutFunc = (x) => x * x;
int result = intOutFunc(3);
Debug.Log(result);
// 9
```

为上面的代码分配 Func 后，处理 3 后将值返回给 `int result`。Func 对输入和输出都使用泛型。泛型允许很大的灵活性。

## 7.20.2 Lambda 表达式

Lambda 表达式最容易通过 `=>` 运算符来识别。这个运算符有时被称为 *becomes* 或 *points to* 运算符。之所以这样表述，是因为左侧变成了 `=>` 运算符右侧的表达式。它的工作方式与赋值运算符 `=` 相同，只是我们将变量赋值为表达式的结果。下面的代码示例只是去掉了匿名表达式使用的一些额外语法。

## 7.20.3 Lambda 队列

Lambda 扩展了您在代码中为事件创建不同用途的能力。无需编写几十个类函数，您就可以为对象分配独特的行为，而无需编写硬编码函数。

在之前的练习中，我们编写了一个基于 Movement 枚举启动协程的函数。然后我们将不同的向量推入队列以在场景中移动对象。与其创建一个协程队列，不如创建一个 Lambda 表达式队列。

```
class DoesThings : MonoBehaviour
{
    // stored list of Delegates
    public Queue<Delegate> ThingsToDo;

    /* a single function to start    */
    /* and execute the generate    */
    /* task list.                    */
    public void StartDoingThings()
    {
        IEnumerator DoSomeThings()
        {
            int thing = 0;
            while (ThingsToDo.Count > 0)
            {
                yield return new WaitForSeconds(1);
                ThingsToDo.Dequeue().DynamicInvoke(thing++);
            }
            Debug.Log("Done doing things.");
        }
        StartCoroutine(DoSomeThings());
    }
}
```

在启动执行任务的函数中，我们包含了一个内部函数。该内部函数是一个简单的 IEnumerator，在定义后立即被调用。ThingsToDo 队列是一个委托集合，我们使用 `DynamicInvoke()` 来调用队列中包含的代码。

```
GameObject capsule = GameObject.CreatePrimitive(PrimitiveType.Capsule);
DoesThings doorOfThings = capsule.AddComponent<DoesThings>();

// assign procedural task list
doorOfThings.ThingsToDo = new Queue<Delegate>();
for (int i = 0; i < 7; i++)
{
    // Delegate functions generated
    Action<int> action = (x) =>
    {
        Debug.Log("doing #" + x);
    };
    // assign them to the MonoBehaviour
    doorOfThings.ThingsToDo.Enqueue(action);
}
// start the task list
doorOfThings.StartDoingThings();
```

`Action<int>` 被添加到 `ThingsToDo` 队列中。这里的 Lambda 是静态的，但可以为附加到胶囊体的 `MonoBehaviour` 选择不同的 Lambda 函数来分配给队列。运行上面的代码将执行 doing #1 到 #6，因为队列中的函数被调用。

## 7.20.4 我们学到了什么

Lambda 表达式不仅仅用于向控制台打印内容，它们常用于对数据数组进行排序。匿名表达式也是如此，但使用 lambda 表达式来完成此操作更为重要。

## 7.21 进阶

我们已经走到了本章的末尾，本章非常困难。涉及多次的最重要主题之一是继承。我们研究了几种关于控制类继承的不同系统。抽象类和接口等特殊类控制继承的管理方式。

我们一直在努力成为一名函数式程序员，或者至少能够与函数式程序员交流。到这一点，您应该能够构建一些有趣的行为并编写引人注目的内容。

当谈到特殊编程技巧以及学习新习语和模式时，阅读代码可以完成大量工作。在 GitHub 或任何其他开源代码共享网站上寻找有趣的项目是一个很好的起点。

研究代码不仅仅是试图理解每条语句想要做什么。困难的部分在于解释整个函数在做什么，确定它的工作原理，并检查它是否在做您以前未见过的事情。

如果代码包含新技巧，请学习它的工作原理。如果结构看起来有趣，请尝试理解它以这种方式构建的原因。如果有新语法，请查找并弄清楚它的工作原理。您读的代码越多，学到的就越多。

在第 8 章中，我们将探讨一些更有趣的技巧、一些常见模式，以及更熟练程序员经常使用的语法。当然，并非所有内容都会像应有的那样深入探讨，但这是一个起点。

## 8.1 本章将涵盖的内容

如果我们一起走到了这一步，我们就处于一个很好的位置来学习 C# 语言的一些更有趣的方面。本章并非所有内容在日常编程中都常见，但了解这些内容都是有益的，或者至少知道它们。

我们将介绍一些新技巧，包括一些风格、一些与 LINQ 相关的有趣语法，以及更多晦涩的技巧。还将介绍一些设计模式和结构理念。很容易被新技巧吸引并到处使用它们。重要的是要记住这些技巧何时有用，并适度使用。

- 可读性
- 源代码控制，再探讨
- 调试技巧
- 递归
- 反射
- LINQ
- 位运算
- 特性
- 架构
- 设计模式

与第 2 章到第 7 章相比，本章相对较短。到这一点，它应该仅作为一个起点，让您自行深入学习。将要涵盖的许多基本概念本身的范围比本书所能涵盖的要广泛得多。

架构及其相关系统等概念通常涵盖整卷文本，深入探讨优化和用例等主题。在本章中，我们将以非常浅显的方式涵盖这些主题。

这里有一些重要的技巧：位运算对于枚举和处理所谓的标志很有用。我们还将介绍特性和反射的一些更棘手的主题。我们还将介绍最后一种循环系统，即递归，其中函数调用自身。

## 8.2 回顾

之前我们研究了事件和一些接口的主题。还有数百个其他常见接口，但得益于实现其中几个并创建我们自己的接口，我们应该能够理解接口是什么以及如何使用它们。

委托函数和匿名函数是命名函数的有用缩写。当您需要处理延迟和回调时，委托和并发函数协同工作，以等待数据而不阻塞其他函数。




访问器（也称为属性）对于尽早捕获 bug 也非常有用。作为一名创意工程师，你可以决定代码如何进行通信。你可以选择使用 MyClass.property = data; 或 MyClass.SetProperty(data);。由于属性可以非常灵活，因此了解如何最好地思考它们是有好处的。

```
public class Review : MonoBehaviour
{
    void UseHasProperties()
    {
        CanIHasProperties hasProperties = new CanIHasProperties();
        hasProperties.IHasFloat = 5f;
        Debug.Log(hasProperties.IHasFloat);
        // 5
        Debug.Log(hasProperties.IHasHalfFloat);
        // 2.5
        hasProperties.IHasHalfFloat = 9f;
        Debug.Log(hasProperties.IHasFloat);
        // 18
    }
}
```

```
class CanIHasProperties
{
    protected float hasFloat;
    public float IHasFloat
    {
        get { return hasFloat; }
        set { hasFloat = value; }
    }
    public float IHasHalfFloat
    {
        get { return hasFloat * 0.5f; }
        set { hasFloat = value * 2; }
    }
}
```

在上述代码中，我们将 IHasFloat 和 IHasHalfFloat 公开给外部。我们可以获取和设置其中任意一个，并通过使用其中任意一个获得可预测的值。Debug.Log() 返回一半值，并可以将其设置为一半。这些值是否有意义取决于你打算如何使用它们。设置 IHasHalfFloat 是意味着你提供一个半值，还是提供一个需要被减半的值？

与许多事情一样，访问器的实现方式由你决定；它们很灵活，因为你可以在其中编写任何形式的逻辑。这种权力也为问题打开了机会之门。期望一件事却得到另一件事，只意味着沟通不畅或代码中存在 bug。

与许多事情一样，编写有意义的代码意味着不仅要通过代码向读者传达信息，还要向其他工程师传达信息。当你独自在家中进行项目开发时，可能会在不同的副项目之间切换。你编写的系统应该在项目之间具有可移植性和可用性。

如果你编写了一个有用的角色控制器，为另一个具有类似行为的项目重新编写一个是一件令人遗憾的事。只要你能重用优秀代码，就能节省时间和精力，并推动游戏进度的发展。为游戏制作足够多的部件；最终，你将能够通过从其他项目复制和粘贴代码来组装整个游戏！

## 8.3 可读性

降低复杂度并保持简短的表示法，是让代码更易读的简单方法。其中一些表示法遵循特定模式。例如，foreach() 循环是 for(;;) 循环的更简单版本，没有内部作用域的 int。还有其他优化可用于使代码更简洁，但在某些情况下，代码会变得稍微不那么清晰。

其中一些优化已经足够常见，被称为惯用法或常用编程模式。C# 的惯用法继承自 C 和 C++ 等其他编程语言，这些语言拥有更悠久的历史和更多时间来发展常见模式。

### 8.3.1 ?: 表示法

基于单个比较更改值的简单系统是 ?: 表示法。

```
var result = condition ? true : false;
```

上述表示法是以下代码的缩写：

```
string result;
bool condition = true;
if (condition)
{
    result = "True";
}
else
{
    result = "False";
}
Debug.Log("Result of condition = " + result);
// Result of condition = True
```

初次看到第一种表示法时可能会感到困惑；然而，其简洁性是其优势。在许多情况下，将简单的“如果为真则执行此操作，否则执行那个操作”保持在单行中是有意义的。

```
bool condition = true;
/*
*
string result = condition ? "True" : "False";
/*
first statement returned
if condition is true else
second statement is returned
*/
Debug.Log("Result of condition = " + result);
// Result of condition = True
```

### 8.3.2 If

保持代码整洁的另一种常见策略是：当 if 语句仅控制一行代码时，忽略花括号 {}。

```
if (true)
    Debug.Log("No curly braces needed");
else
    Debug.Log("Doesn't do much for me.");
Debug.Log("done with if.");
```

上述代码仅使用制表符来确定每行的执行。如果每条语句只有一行长，则可以省略花括号 {}。这对于单个 if 语句也适用。

```
int i = 0;
while (i < 3)
    Debug.Log("No curly braces needed: " + i++);
Debug.Log("while done.");
```

```
int i = 0;
do
    Debug.Log("No curly braces here either: " + i++);
while (i < 3);
Debug.Log("do done.");
```

```
for (int i = 0; i < 3; i++)
    Debug.Log("still no curly braces:" + i);
Debug.Log("for done.");
```

上述代码展示了没有常规花括号的其他语句。每种形式的可读性都会因省略花括号位置所提供的格式而发生变化。

### 8.3.3 代码异味

编程风格有时被称为风味或异味。因此，存在良好异味和不良异味。不良异味不一定意味着代码已损坏且充满 bug。然而，有异味的代码通常会导致以后出现问题。这种编程风格被分为几组。

### 8.3.3.1 注释

注释具有描述性但无用。它们和函数及变量一样，是代码的一部分。它们用于告知其他程序员函数或代码块的用途。注释不良的代码异味很重，这种不良异味会带来许多麻烦。

一旦需要对代码进行重大重构，真正的问题就开始了。格式不良或组织混乱的代码在查找和替换字段名或函数名时会变得更加棘手。符合预期格式的代码可以更快速、更轻松地更新，而有异味的代码通常会导致在称为重构（refactoring）的过程中出现错误的重命名和替换，这将在第 8.12.5 节中介绍。

### 8.3.3.2 单一职责原则

过长且极其复杂的函数通常会散发出某种不良异味。当函数过长时，它往往是许多不同问题的根源。在这里，不良异味意味着在函数中查找问题可能需要很长时间才能修复。短函数更容易调试，因为需要修复的代码行数更少。

问题通常出在单个函数试图完成太多不同任务时。换句话说，函数应包含足够的语句来完成特定任务，且不应多余。一旦函数完成了超出必要范围的工作，就该将函数拆分为两个或多个不同的函数了。

函数应始终只处理单一任务。如果存在需要重复执行的任务，则应编写另一个新函数来承担该责任。这意味着许多不同的函数也可以利用执行该单一任务的函数。




## 8.3.3.3 重复代码

长函数通常包含许多重复的代码段，导致更多问题。如果一个代码块需要修复，同样的修复也需要应用到所有外观和行为相似的其他代码块中。重复代码意味着修复 Bug 的重复工作。

长函数通常使用过多参数；函数参数列表中超过两三个参数也会导致代码异味。通常，这些冗长的参数列表会引出更长的逻辑链。

冗长的 if-else 链会变得非常难以解码和解释。单个 if 语句中过多的条件也会导致代码异味。在某些情况下，它们难以避免，但即使代码能正常工作，也会留下异味。

总有更简单、更巧妙的方法来解决参数和条件过多等问题。一旦你积累了经验，巧妙的解决方案就会出现。为了获得这种经验，你需要接触大量巧妙的代码，并阅读并理解它们的工作原理。

本书中并未展示许多巧妙的示例，只有用于解释基本概念的务实示例。有些程序员非常聪明，并愿意在互联网上分享他们的智慧。论坛是寻找复杂问题巧妙解决方案的绝佳途径。

## 8.3.3.4 命名

变量和函数都应遵循简单的命名约定。当名称变得过长且笨拙时，使用长标识符的语句就难以阅读。编程不应该感觉像是一套限制性规则，束缚你能做什么。然而，有一些通用概念有助于保持代码可读且易于理解。

对于布尔值等真假数据类型，通常将变量前缀设为 "is" 很有用，例如 bool isActive；或 bool isEnabled。如果在你自己的代码中前缀使用一致，你将能够仅凭名称就将变量识别为布尔类型。

类和结构体应命名为名词。Zombie 类是一个完美的示例。classZombie 是 Zombie 类的一个糟糕名称。如果它是名词，你就已经知道它是一个类对象，在变量名中包含类型是多余的。

继承自某些接口的类应以大写 I 开头，例如，继承自 IEnumeratable 的 Graveyard 应命名为 IGraveyard。在大多数情况下，应遵循命名标准。通常，当你加入一家公司或程序员团队时，你会希望就一套共享的编码标准达成一致。

## 8.3.4 我们学到了什么

编码标准通常被讨论和共享，因此互联网上有许多参考资料。可以轻松遵循通用概念，以避免代码异味和不一致的标识符名称。自行发现这些规则被制定的原因很重要。这只有通过实践和自行阅读代码才能实现。

## 8.4 再谈 Git

团队协作意味着不止一个人可能会修改一个文件。当更改重叠时，选择如何合并更改称为合并。在最佳情况下，你的更改将修改文件中与他人更改不同部分的代码。

通常情况下，开始一天的工作时，你会先喝杯咖啡，也许来个甜甜圈，启动电脑并打开 Unity。但是，如果你在团队中工作，你漏掉了一步。在打开 Unity 之前，首先要做的是 Git。由于 Git 作为所有人工作的仓库，首先要做的是跟上其他人贡献的工作。

### 8.4.1 Git 分支与合并

在 Git Bash shell 中，首先创建所谓的分支。Git 中的分支是一个用于隔离你即将进行的更改的系统。创建分支时，你创建了一个特殊的保存点。这可以通过 Git Bash 控制台中创建的图表更好地可视化。打开 Git Bash 并输入命令：

```
git log
```

这将以文本形式显示最近几次签入，最新的在顶部。你可以使用上下箭头键滚动日志。Q 键退出日志视图，然后你就可以再次输入命令。

```
commit 6d8227834e4d5ac0acb8ddb2f7390e624a71703 (HEAD -> AddingReadMe, origin/develop, develop)
Merge: 64c5bc e34f565
Author: Alex Okita <
Date: Tue Dec 11 22:17:20 2018 -0800

Merge remote-tracking branch 'origin/master' into develop

commit e34f5654931beb3d715a4de41de1e26764d04253 (origin/master, origin/HEAD)
Author: Alexokita <
Date: Tue Dec 11 22:16:59 2018 -0800

Update README.md
```

查看当前情况的另一种方法是使用以下命令：

```
git log --graph
```

这是两个连字符，后跟 "graph"。

```
* commit 6d8227834e4d5ac0acb8ddb2f7390e624a71703 (HEAD -> AddingReadMe, origin/develop, develop)
|
Merge: 64c5bc e34f565
|
Author: Alex Okita <
|
Date: Tue Dec 11 22:17:20 2018 -0800
|
|
Merge remote-tracking branch 'origin/master' into develop
|
* commit e34f5654931beb3d715a4de41de1e26764d04253 (origin/master, origin/HEAD)
|
Author: alexokita <
|
Date: Tue Dec 11 22:16:59 2018 -0800
|
|
Update README.md
```

这显示了 log 命令的最详细信息。提交后面的数字和字母字符串是一个唯一哈希，用于创建签入的标识符。哈希右侧是进行签入的分支。注释、日期和作者也包含在签入信息中。更清晰地查看点和线的另一种方法是使用以下命令隐藏附加信息，仅保留注释：

```
git log --graph --oneline
```

上面是 git log，后跟空格，然后是两个连字符 graph 空格，两个连字符 oneline。

```
* 6d82278 (HEAD -> AddingReadMe, origin/develop, develop) Merge remote-tracking branch 'origin/master' into develop
|
* e34f565 (origin/master, origin/HEAD) Update README.md
|
|
* 64c5bc Merge branch 'master' into develop
|
|
|
* 2f749d5 (master) Create README.md
|
8c85836 added some more stuff to chapter 8
|
4ac436 more stuff for chapter 7
|
f098904 adding some more stuff to ch7
|
5721245 more last minute additions
```

--oneline 命令告诉图表隐藏额外信息，使点和线更加明显。垂直时间线上的每个点都是更改的签入。不是针对单个文件，而是针对所有已提交和推送的内容。每条垂直线是一个分支，想象分支是带有独特事件的时间线。当分支重新汇合时，它们会合并，结合每条时间线的更改。刚开始时，你将在 master 分支上工作。为了观察分支的工作原理，我们将使用以下命令创建一个分支：

```
git branch NewReadme
```

这将创建一个名为 NewReadme 的分支。之后，我们需要跳转到创建的分支。这是通过以下命令完成的：

```
git checkout NewReadme
```

```
nothing to commit, working tree clean
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8
(master)
$ git branch NewReadme

alexokita@Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8
(master)
$ git checkout NewReadme
Switched to branch 'NewReadme'

alexokita@Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8
(NewReadme)
$
```

你所在的分支名称显示在行尾的括号中 (NewReadme)，会根据你正在工作的分支而变化。现在我们所做的更改将在 NewReadme 分支中进行。我们在此所做的更改现在处于新的时间线中。因此，当我们将以下内容添加到第 8 章的 README.md 文本文件中时，我们只影响 NewReadme 时间线。

```
#Chapter8
---
Welcome to the Chapter8 project.
```

添加了一个名为 README.md 的常规文本文件，包含上面看到的文本。命令 `git status` 显示以下内容：

```
$ git status
On branch NewReadme
Untracked files:
  (use "git add <file>..." to include in what will be committed)

        README.md

nothing added to commit but untracked files present (use "git add"
to track)
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8
(NewReadme)
$
```




创建新的 README.md 文件后，我们应该检查它。和之前一样，我们添加

```
$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
```

```
$ git push
fatal: The current branch NewReadme has no upstream branch.
To push the current branch and set the remote as upstream, use

git push --set-upstream origin NewReadme
```

因此我们输入它建议的命令，就可以将新分支推送到 GitHub 上的 fork 中。

```
* [new branch]      NewReadme -> NewReadme
Branch 'NewReadme' set up to track remote branch 'NewReadme' from 'origin'.
```

现在内容已推送并保存。我们可以继续在这个分支上进行更改，而不用担心丢失工作或干扰他人的工作。分支通常用于添加功能或修复错误。

一切正常后，我们就可以将工作合并到 master 分支。这里的想法是保存进行中的工作，当功能完成后，我们可以将工作贡献到主时间线，而不会破坏构建。

要将新的 README.md 合并到 master 分支，我们首先使用以下命令切换回 master 分支：

```
git checkout master
```

```
$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
```

接着是 git merge 命令：

```
git merge NewReadme
```

```
git merge NewReadme
Updating e34f565...4835c5e
Fast-forward
 Chapters/Chapter8/README.md | 3 +++
 1 file changed, 3 insertions(+)
 create mode 100644 Chapters/Chapter8/README.md
```

要查看工作内容，我们可以阅读日志。在这种情况下，我们没有做太多更改，所以日志看起来不太有趣。如果发生了多次签入，日志会有更有趣的细节。我们的目标不应该是制作看起来有趣的 git 图，也许本章也不会涉及这一点。

分支可以管理为 feature/NewMonster 或 bugfix/FixingScoreChart 等。添加斜杠可以更容地区分分支。为了便于此，创建了一个名为 Git flow 的 Git 插件。发布版本和开发分支用于分离工作。

不一定总是需要合并分支。这是 Git 的一个重要功能。分支可以作为主时间线的实验性分支使用。例如，你可以测试一个可能行不通的概念。这意味着你可以非常轻松地签入工作、测试并失败。如果你的实验没有成果，那也没关系。你可以切换到 master，而你的实验从未接触过 master 分支。

### 8.4.2 合并冲突

事情并不总是按计划进行。合并代码经常会导致合并冲突。当一个分支的更改与另一个分支的更改不匹配时，就会发生冲突。

```
/* original function */
void FirstFunction()
{
    // doing things here
}
/*
    |    original
    |    |
    |    |    changed in Branch A        changed in Branch B
    |    |    |    void FirstFunction()    void FirstFunction()
    |    |    |    {                        {
    |    |    |    // doing things here        // doing things here
    |    |    |    // This line changed in Branch A    // Same line changed in Branch B
    |    |    |    }                        }
    |    |    |
    */
```

在上面的示例中，我们看到 Branch A 和 Branch B 都更改了同一行。当我们在 Branch A 中工作并合并来自 Branch B 的更改时，会出现以下冲突：

![](img/c2d973d966e3bd0374c67db0671bafd0_606_0.png)

你正在处理的更改位于 HEAD 或你拥有的最新版本。合并时，更改会出现在你的更改之后。从这里开始，你需要决定保留哪一行、丢弃哪一行。为此，你可能想尝试哪个版本更好或更重要，或者你可能会保留两行。结果由你决定。

```
void FirstFunction()
{
    // doing things here
    // This line changed in Branch A (I like mine more)
}
```

在推送代码之前，始终检查一切是否正常。完成更改后，提交并推送。以 Unity 为例，我们来看以下内容：

```
// Start is called before the first frame update
void Start()
{
    Debug.Log("Player 1 Start");
}
```

简单明了。这会被添加到签入中，你提交代码。然后你从 Git 合并并收到以下消息。

```
$ git merge origin/FirstBranch
Auto-merging Chapters/Chapter8/Assets/GitRevisited.cs
CONFLICT (content): Merge conflict in Chapters/Chapter8/Assets/GitRevisited.cs
Automatic merge failed; fix conflicts and then commit the result.
```

Git 将分支标题从 (develop) 更改为 (develop|MERGING)，只是为了提醒你在推送代码之前需要解决冲突。至少我们知道哪个文件需要合并。CONFLICT 指向需要关注内容的文件。

```
// Start is called before the first frame update
void Start()
{
<<<<<<< HEAD
    Debug.Log("Player 1 Start");
=======
    Debug.Log("Player 2 Start");
>>>>>>> origin/FirstBranch
}
```

为了帮助你看到冲突，你会得到一些字符，这些字符会阻止你的 C# 代码编译。还有文本指示更改的位置和内容。HEAD 指示你更改了什么，下面的文本指示代码冲突来自哪个分支。在大多数情况下，与冲突代码的作者交谈可能很容易。讨论保留哪个更改，清理代码，然后全部签入。

这是一个简单的情况，在现实世界中肯定会有更大、更严重的冲突。为了帮助解决这些问题，寻找一个独立的 diff-merge 应用程序通常很有用。本书不会介绍这些工具，因为有太多可供选择。然而，这些工具做的事情相同，它们查找 <<<<<<< 和 >>>>>>> 以识别冲突来源。然后使用 ======= 来查找哪个块来自哪个来源。

解决冲突后，像往常一样添加、提交并推送。有时你可能更改了文件，但在拉取前忘记添加和提交。这会导致以下情况：

```
$ git merge origin/SecondBranch
error: Your local changes to the following files would be overwritten by merge:
    Chapters/Chapter8/Assets/GitRevisited.cs
Please commit your changes or stash them before you merge.
Aborting
```

这告诉你在合并前需要提交更改或将其暂存。Git 中止拉取，你可以选择其中一种操作。

暂存是一种暂时撤销文件更改的方法。为此，请输入：

```
git stash
```

这会创建一个带有哈希 ID 的本地签入。现在你可以拉取或合并，就好像你正在处理的文件没有任何更改一样。要取消暂存更改，请输入：

```
git stash pop
```

stash 之后的 pop 命令暗示了一个栈。是的，暂存可以堆叠。当你弹出暂存的更改时，更改会按顺序弹出。但是，如果你拉取并弹出暂存，仍然可能遇到合并冲突。

```
// Start is called before the first frame update
void Start()
{
    <<<<<<< HEAD
    Debug.Log("Change From Second Branch");
    =======
    Debug.Log("Merge ahead of stash pop");
    >>>>>>> bc91f5b389769cee5d49d2082034af58f347c7d9
}
```

在拉取后弹出暂存时，你会得到一个哈希，它既不是分支，也不指示冲突来源。经过所有这些分支、合并和暂存后，git 图开始变得有点有趣了：

+   * 4736461 (HEAD -> develop) Merge branch 'develop' of https://github.com/SharpMindInfinity/BookContents into develop
+   * bc91f5b (origin/development) before unstashing
+   * ccc3c27 Merge remote-tracking branch 'origin/SecondBranch' into develop
+   | * b0d6cb1 (origin/SecondBranch) Second branch Change.
+   |/
+   * 2d0b4ae my code
+   * 4d1d08f Merge remote-tracking branch 'origin/FirstBranch' into develop
+   |\
+   | * 7e18233 (origin/FirstBranch) changes 1 to Three
+   | * 2398359 fixed
+   |/
+   * 59202b4 Update GitRevisited.cs
+   * f52d463 changes 1 to Two
+   * b0d6f1d (SecondBranch) Second Change
+   * 590fc1f (FirstBranch) change to one

如果某些东西似乎发生了变化，并且你记得某一行与不同签入时的行为不同，你可以从特定哈希签出文件。图中的每个节点前面都有一个 7 位哈希。这有助于在 git 仓库的历史记录中识别特定签入。

```
git checkout <hash> <path to file>
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (develop)
$ git checkout 2398359 Chapters/Chapter8/Assets/GitRevisited.cs
```

上面的命令获取该时间点指示的文件版本并将其签出到你的目录。该文件替换目录中当前的文件。签出还会忽略当前正在进行的任何更改。要读取与特定文件相关的历史记录，请使用：

```
git log --oneline <file name>
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (develop)
$ git log --oneline Chapters/Chapter8/Assets/GitRevisited.cs
bcc91fb (origin/develop) before unstashing
b46d1d4 (SecondBranch) Second Change
508fcd1 (FirstBranch) change to one
30d7302 added git stuff
```




这会显示文件在每次更改时的哈希 ID。当你想要选取文件的特定版本时，知道要用于检出文件的特定哈希将会有所帮助。

### 8.4.3 我们学到了什么

一旦所有合并都已完成，并且你已测试代码以确保一切仍按预期工作，就可以将你的更改推送回服务器了。此时，最好提醒你的同行程序员在做太多其他更改之前先获取最新版本。

沟通仍然是解决代码冲突的最佳方式。确保你的代码集成良好需要与每个人交谈，以确保你的更改不会覆盖他人正在处理的内容。每个人都有自己的编码风格。C# 足够灵活，可以让不同的理念协同工作。

熟悉 git 很重要。即使在独立工作时，使用 Git 在每个步骤中也大有帮助。太多时候，“这几分钟前还能用；我弄坏了什么？”这句话可以通过将文件恢复到之前的版本来解决。使用带哈希的 checkout 可以节省大量时间。Git diff 可以显示签入之间的更改，因此如果你在特定哈希处签出特定文件：

```
alex@kita:Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8/Assets (develop)
$ git checkout 36b7392 GitRevisited.cs
```

你可以使用以下 git diff 命令查看该版本与另一个版本之间的区别：

```
alex@kita:Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8/Assets (develop)
$ git diff 500fcd1 GitRevisited.cs
diff --git a/Assets/Chapter8/Assets/GitRevisited.cs b/Assets/Chapter8/Assets/GitRevisited.cs
index 1946902..c3e366 100644
--- a/Assets/Chapter8/Assets/GitRevisited.cs
+++ b/Assets/Chapter8/Assets/GitRevisited.cs
@@ -9,7 +9,8 @@ namespace Chapter8.4
 // Start is called before the first frame update
 void Start()
 {
 -   Debug.Log("Player One Start");
 +   Debug.Log("Player 1 Start");
 +   Debug.Log("Slashed Line");
 }

 // Update is called once per frame
```

在你的控制台中，+ 表示添加的行，- 表示删除的行。更改上下方的行是可见的，以帮助识别更改所在的上下文。你也可以随时使用 git diff 来查看当前的更改。

这里的场景很基础，但命令是相同的。仍有许多 git 命令未被揭示，但要做到这一点需要一整本新书。Git 足够流行，大多数问题都可以通过快速的互联网搜索找到几个答案。

## 8.5 递归

> “要理解递归，你必须先理解递归。”
> ——James Teal

我们已经学习了大多数基本的迭代循环。for、while、do while、foreach，甚至 goto 都可以用于遍历任务。在这些选项中，我们只能将它们添加到函数体中。

### for 循环：

```
//for loop
for (int i = 0; i < 10; i++)
{
    Debug.Log("for:" + i);
}
```

### while 循环：

```
// while loop
int i = 0;
while (i < 10)
{
    Debug.Log("while:" + i);
    i++;
}
```

### do 循环：

```
// do loop
int i = 0;
do
{
    Debug.Log("do:" + i);
    i++;
} while (i < 10);
```

### foreach：

```
// foreach loop
int[] ints = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
foreach (int i in ints)
{
    Debug.Log("foreach:" + i);
}
```

### 枚举器：

```
// enumerator
int[] ints = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
IEnumerator enumerator = ints.GetEnumerator();
while (enumerator.MoveNext())
{
    Debug.Log("enumerator:" + enumerator.Current);
}
```

### 不太可能的 goto：

```
{ // goto
int i = 0;
BEGIN:
if (i < 10)
{
    Debug.Log("goto:" + i);
    i++;
    goto BEGIN;
}
}
```

这些循环中的每一个都会从 0 计数到 9，并且它们都在 `UseLoops()` 函数内运行。但是，如果我们想要创建一个自包含的函数，可能需要考虑递归函数。递归函数或方法是指任何会调用自身的方法。
递归常用于处理复杂的数据集。如果我们不确定一组参数中埋藏了多少层数据，就需要一个灵活的系统来处理给定的内容。

### 8.5.1 基本示例

在 Recursion_Scene 中，附加到同名游戏对象上的 Recursion 脚本包含以下内容：

```
// begin function
recurse(0); // <- start recurse
void recurse(int i)
{
    if (i < 10) // <- check i
    {
        Debug.Log("recurse:" + i);
        i++; // <- iterate i
        recurse(i); // ->
    }
}
```

### 8.5.2 理解递归

最初使用递归函数可能会有点绕。很容易让自己陷入永远不会结束的循环。理解递归为什么有效对于更有效地使用它非常重要。递归函数的第一条规则是有一个明确的条件，使函数在不调用自身的情况下返回。这就是函数跳出自身的方式。如果我们看上面的示例，if 语句有一个明确的逃逸条件，recurse 函数不会在其中调用自身。

```
int i = 11;

if (i > 10)
{
    Debug.Log(i);
    i++;
    // code isn't
    // reached.
}
```

此语句不会再次调用 recurse() 函数，因此递归在此停止。递归重复自身的原因是函数在某个时刻会调用自身。一旦函数停止调用自身，递归就终止了。要通过另一个示例观察这一点，请考虑以下内容：

CountDownRecursion(10);

```
void CountDownRecursion(int i)
{
    Debug.Log(i);
    if (i > 0)
    {
        i--;
        // Only called when
        // the if statement
        // is true.
        CountDownRecursion(i);
    }
}
```

这里可以看到，int i 在递归前刚好被减一。一旦 i 不再大于 0，函数就不会再调用自身。一旦函数停止调用自身，函数就结束了，我们到达了递归循环的末尾。

### 8.5.3 实践中

处理带有许多子对象的数据集时，我们可能需要在 for 循环中嵌套 for 循环才能遍历所有数据。如果下面还有另一层数据，我们甚至可能在不知不觉中错过它。为了开始，构建一个简单的游戏对象组将是我们的第一个目标。这样我们就有东西可以排序了。

```
GameObject top = new GameObject("6_0");
CreateHierarchy(top, 5);
void CreateHierarchy(GameObject parent, int a)
{
    GameObject[] subObjs = new GameObject[a];
    int b = 0;
    while (b < a)
    {
        subObjs[b] = new GameObject(a + "_" + b);
        subObjs[b].transform.SetParent(parent.transform);
        b++;
    }

    // decrease the iterations
    a--;
    foreach (GameObject sub in subObjs)
    {
        CreateHierarchy(sub, a);
    }
}
```

上述代码将在场景中生成游戏对象层次结构。一些游戏对象保持折叠状态。上述代码是一个递归函数，用于在父对象下创建若干个对象。每次迭代比上一次少一次。在场景中，它们以这种方式被设置了父子关系，从而创建出你在以下层次结构中看到的嵌套游戏对象：

![](img/c2d973d966e3bd0374c67db0671bafd0_613_0.png)

现在我们想要创建一个递归函数，它调用自身以通过单次调用遍历所有游戏对象。添加递归函数后，我们只需要在对象层次结构创建后调用它即可。

```
LogObjects(top.transform);
void LogObjects(Transform a)
{
    Debug.Log(a.gameObject.name);
    foreach (Transform b in a)
    {
        LogObjects(b);
    }
}
```

在场景中拥有复杂层次结构时，我们希望通过将游戏对象传递给递归函数 LogObjects()，在控制面板中打印每个游戏对象的名称。这看起来很简单，但在这个简单的函数 LogObjects() 在控制面板中的行为非常有趣。

![](img/c2d973d966e3bd0374c67db0671bafd0_614_0.png)

如果你查看日志，会注意到单个条目被列出了多次！日志的第一部分 Recursion: 指示调用源自的类。它告诉我们哪个文件正在发送控制台输出命令。

之后我们会得到正在进行调用的函数名 UseHierarchy，它指示哪个函数创建了在控制面板中高亮显示的 Debug.Log。

该函数已被调用多次！这证明递归正在正确地调用自身。在控制面板中看到这种行为也非常有趣。与其仅仅打印层次结构中每个游戏对象的名称，不如利用我们正在遍历的信息来制作更有用的东西。





为了构建更具观赏性的内容，我们将添加一些GameObject原始体，这些原始体在层级中生成的游戏对象相当空白。我们将为一些原始体添加简单的变换和旋转。为了设定目标，我们将构建一组相互父子关联的对象；就像在层级中一样，我们将让它们围绕彼此运行。

![](img/c2d973d966e3bd0374c67db0671bafd0_615_0.png)

上述示例将清晰地展示通过层级连接的旋转关系。我们将从以下GameObject开始：

```csharp
GameObject hub;
void UseObjectHierarchy()
{
    hub = new GameObject("hub");
    CreateHierarchy(hub, 5);
}
void CreateHierarchy(GameObject parent, int a)
{
    GameObject[] subObjs = new GameObject[a];
    int b = 0;
    while (b < a)
    {
        subObjs[b] = GameObject.CreatePrimitive(PrimitiveType.Cube);
        subObjs[b].name = a + "" + b;
        subObjs[b].transform.SetParent(parent.transform);
        subObjs[b].transform.localEulerAngles = new Vector3()
        {
            x = 0,
            y = (360 / a) * b,
            z = 0
        };
        subObjs[b].transform.localPosition = new Vector3()
        {
            x = 1 * a + b,
        };
        b++;
    }
    // decrease the iterations
    a--;
    foreach (GameObject sub in subObjs)
    {
        CreateHierarchy(sub, a);
    }
}
}
```

起初，GameObject hub在类作用域中使用。从这里开始，我们将尝试沿用之前的相同操作。不过，之后我们将想要设置一些本地偏移和旋转。

```csharp
subObjs[b] = GameObject.CreatePrimitive(PrimitiveType.Cube);
subObjs[b].name = a + "_" + b;
subObjs[b].transform.SetParent(parent.transform);
subObjs[b].transform.localEulerAngles = new Vector3()
{
    x = 0,
    y = (360 / a) * b,
    z = 0
};
subObjs[b].transform.localPosition = new Vector3()
{
    x = 1 * a + b,
};
b++;
```

上述代码接管了我们之前创建的层级构建。请注意，之前for循环中的父对象在子对象被设置父级之前就设置了其localEulerAngles。这使得旋转影响子对象变得至关重要。没有这个函数，子对象会原地旋转，而不是设置一个轨道。

此外，我还为每组对象创建了不同的PrimitiveType；这为最终解决方案增添了一些多样性，以使不同层级更加清晰。然后我们将添加一个简单的递归函数来旋转层级中的对象。

```csharp
void RotateHierarchy(Transform a)
{
    a.transform.Rotate(new Vector3()
    {
        y = 0.5f
    });
    foreach (Transform b in a)
    {
        RotateHierarchy(b);
    }
}
```

我们将不再使用Debug.Log()，而是使用transform.Rotate来缓慢旋转每个对象的y轴。使用第一条命令go.transform.Rotate(new Vector3(0, 0.5f, 0))，我们只需获取对象并为其添加一些旋转。现在只需将RotateHierarchy()函数添加到Update()函数中即可。

由于程序员擅长为系统起巧妙的名称，我们体验到了通常被称为线性递归（有时也称为单递归）的概念。这是一个在满足条件时仅调用自身一次的递归函数。

线性递归是最简单的递归函数类型。基本上，如果需要递归，我们就递归；否则结束递归。因为我们编写的线性递归在函数末尾调用自身，所以它属于线性递归函数的一个子类，称为尾递归。

另一种常见的递归类型称为间接递归。当两个或多个函数在结束前互相调用时就会发生这种情况。间接递归通常很有用，即调用一个函数，它从递归函数返回一组完整的数据。

```csharp
ArrayList arraylist = GetList(hub);
ArrayList GetList(GameObject go)
{
    ArrayList list = new ArrayList();
    BuildList(go, list);
    return list;
}
```

```csharp
void BuildList(GameObject go, ArrayList list)
{
    list.Add(go);
    foreach (Transform t in go.transform)
    {
        BuildList(t.gameObject, list);
    }
}
```

```csharp
Debug.Log(arraylist.Count);
```

首先调用的GetList()函数调用递归函数，并给它一个列表以填充。这个函数通常被称为包装函数。递归函数中的任务是将传入的游戏对象添加到包装函数给出的列表中。然后，如果有子对象，它会为每个子对象重复该过程。完成后，递归结束，调用它的函数将获得完整的列表。例如，可以使用以下调用来使用这两个函数：

```csharp
ArrayList arrayList = GetList(hub);
Debug.Log(arraylist.Count);
foreach (GameObject g in arrayList)
{
    Debug.Log(g);
}
```

上述代码片段创建一个列表，然后遍历该列表，并记录从GetList()函数返回的arrayList中每个对象的名称。创建原始体层级的简单迭代循环与遍历它们的递归系统之间存在相似之处。

然而，代码中存在的差异不仅限于表面外观。在许多情况下，递归函数在计算机内存中的运行速度通常比迭代函数更快。随着复杂度增加，迭代函数会变慢得多。无需深入探讨计算机内存是如何管理的，了解使用递归函数可能会加快速度（哪怕只是一点点）也是件好事。

## 8.5.4 我们学到了什么

如你所料，互联网这片广阔的海洋上有大量关于递归的信息。这是人们倾向于撰写以证明自己能力的话题之一。除了函数调用自身这一有些令人困惑的特性之外，递归函数更重要的部分是函数*不*调用自身的时候。

编写Unity的程序员一定知道递归是一个棘手的话题。许多提供的函数，如`GetComponentsInChildren()`，会进行一些递归来遍历游戏对象层级中的所有组件。这些函数取代了编写自己的函数来做同样事情的必要性。话虽如此，至少现在你知道`GetComponent()`函数的内部工作原理了。

## 8.6 LINQ

LINQ（语言集成查询）对对象和数据进行排序。

让我们先想想Unity 3D中的数据驱动游戏。这是一款跟踪和更新生命值、魔法、能力、技能等统计数据的游戏。你可能会将大量数据存储在电子表格、XML、Json文件或数据库中。这会生成一个带有相应属性的长项目列表。

那么我们该如何查找和组织这些项目呢？一种简单的方法是使用LINQ，发音为“link”。LINQ代表*语言集成查询*，这是微软几年前引入C#和.NET Framework的技术。LINQ借鉴了为SQL等数据库引擎查询创建的技术。数据库是为搜索和检索而分组和组织的信息集合。

### 8.6.1 Lambda表达式和数组

在庞大的信息数据库中筛选可能令人望而生畏。编写一个循环来搜索数组并对每个数据片段进行操作可能是一项冗长啰嗦的任务。LINQ来解救。与其说是一项相当乏味的手动任务，即在场景中筛选一大群怪物以寻找生命值最高的那些，你现在可以使用Linq库来为你筛选这些数据。

### 8.6.1.1 基本示例

我们将从在int数组中查找偶数的简单方法开始。这可以在第8章Unity项目的Linq_Scene中找到，位于同名游戏对象上的Linq脚本中。





int[] numbers = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
var evenNums = from n in numbers
where (n % 2) == 0
select n;
// Linq adds the keywords, from
// where and select.
foreach (int n in evenNums)
{
    Debug.Log(n);
}
// 0
// 2
// 4
// 6
// 8
// 10

上述代码在运行游戏时会输出偶数。语法涉及 from 关键字。随后的 n 变成了一个可重用的变量。这很类似于 foreach 语句。Linq 语句中的语法看起来不同，但见得越多，就越容易理解。

int[] numbers = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
/*      numbers is an array */
/*           ↓ n is each object in */
/*           ○ ↓ the number array. */
var evenNums = from n in numbers
/*      ↑ the result ↓ */
/*      ○ is added to ↓ an operation is performed */
/*      evenNums ↓ on each object in the array */
/*      where (n % 2) == 0 */
/*           ↓ if this operation is true */
/*      ○ the value is added to */
/*           ↓ the result of the statement */
/*      select n; */

值 n 表示数组中的每个元素。操作在提取每个元素后执行。where 语句是一个布尔操作，如果语句为真，n 会被添加到结果输出数组中。

## 8.6.2 Var

System.Linq 库引入了许多新关键字，Linq 的使用深度可能实际上超出了本书的范围。我们将介绍基础知识以及 Linq 可应用的几个场景。

如果我们查看创建的名为 evenNums 的变量，会发现它是一个 IEnumerable<int> 类型的值。虽然 var 在各处可能不同，但在代码中使用时，类型会根据使用方式动态分配。

int[] numbers = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
var evenNums = from n in numbers

![](img/c2d973d966e3bd0374c67db0671bafd0_620_0.png)

在 Visual Studio 中将鼠标悬停在每个变量上可以揭示很多信息，尤其是在使用 Linq 时，因为结果输出类型可能并不总是显而易见。例如，如果我们创建几个分配给 var 的不同内容，可以看到 C# 如何看待分配给 var 的类型。

var aThingHere = 7;
var anotherThingThere = (object)19;
var aDifferentThing = (float)23;

System.Type firstType = aThingHere.GetType();
System.Type secondType = anotherThingThere.GetType();
System.Type thirdType = aDifferentThing.GetType();

Debug.Log(firstType);
// System.Int32
Debug.Log(secondType);
// System.Int32
Debug.Log(thirdType);
// System.Single

第一个被视为 int，第二个被视为 object，第三个被视为 float。var 类型接受任何类型的赋值，甚至包括数组。GetType 是根据首次赋值时的值来分配的。一旦 var 有了类型，就不能再更改。

var someThing = 1;
var anotherThing = new GameObject();
someThing = anotherThing;

在上述代码中，someThing 已经变成了 int。另一个值 anotherThing 是 GameObject 类型。一旦赋值，int 类型的 someThing 就不能接受 GameObject 类型的 anotherThing。

## 8.6.3 LINQ From

为了更具信息量地使用 Linq，我们将以一种可能实际出现的方式，为 Linq 表达式的操作添加更多细节。

class Zombie
{
    public int hitPoints;
    public Zombie()
    {
        hitPoints = UnityEngine.Random.Range(1, 100);
    }
}

一个名为 zombie 的嵌套类具有一些生命值，在实例化新 Zombie 时会随机分配 1 到 100 之间的值。然后我们使用以下代码块创建一百个僵尸对象：

// make a bunch of zombies
Zombie[] zombieArray = new Zombie[100];
for (int i = 0; i < 100; i++)
{
    zombieArray[i] = new Zombie();
}

在数组中填充了一些 Zombie 对象后，我们可以使用以下 Linq 表达式查找生命值低于 50 的僵尸：

// select weak zombies;
var weakZombies = from z in zombieArray
                    where z.hitPoints < 50
                    select z;

然后为了证明我们得到了一个生命值低于 50 的僵尸列表，我们将打印新 weakZombies 变量中每个僵尸的 hitPoints。

foreach (Zombie z in weakZombies)
{
    Debug.Log(z.hitPoints);
}

// 一堆小于 50 的数字！

通过这个小练习，我们将在控制面板中得到以下输出。

![](img/c2d973d966e3bd0374c67db0671bafd0_622_0.png)

使用 Linq 可以部署的众多技巧足以单独写一本书。在处理大量需要筛选的对象时，Linq 通常是最灵活的选择。另一个好处是它的速度出奇地快。

## 8.6.4 LINQ 中的奇怪行为

创建 Linq 查询时，它不会立即执行。我们可以查看最初的 numbers 数组，并在使用 Linq 语句后向列表中添加内容，以观察一些有趣的行为。

//declare an array
int[] numbers = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
var divisibleByThree = from n in numbers
                       /*where (n % 3) == 0
                       */ /*select n;
                       */
numbers[0] = 1;/* */
numbers[3] = 1;/* changes made numbers not to */
numbers[6] = 30;/* divisibleByThree but divisibleByThree */
numbers[9] = 300;/* still knows it's function */
foreach (int i in divisibleByThree)
{
    Debug.Log(i);
}
// 30
// 300

创建 divisibleByThree Linq 查询后，我们可以在 Linq 操作后将数组中的数字更改为新值。创建 divisibleByThree 变量后，其源数据可以被修改。只有在 foreach 语句使用 Linq 语句中的 var 时，实际查询才会执行。上述代码打印出 30 和 300 值，这些值在将 Linq 查询应用于数组时并不在 numbers 数组中。Linq 操作赋值给变量的操作仍然保持活跃。

numbers[0] = 3000;
numbers[1] = 30000;
Debug.Log("look again!");
foreach (int i in divisibleByThree)
{
    Debug.Log(i);
}
// 3000
// 30000
// 30
// 300

即使在第一个 foreach 语句之后，我们也可以再次更改 numbers 数组，记录数组中的项目，并在输出中获得新值。

## 8.6.5 列表上的 LINQ

Linq 语句还可以通过点运算符提供额外功能。这里我们有一个数字数组，可以使用 .Where() 函数配合 lambda，而不是之前的 where select 语句。在语句之后，可以应用额外函数将结果转换为数组。

int[] setA = { 1, 2, 3, 4 };
int[] setB = setA.Where(x => x % 2 == 0).ToArray();
foreach (int i in setB)
{
    Debug.Log(i);
}
// 2
// 4

最后的 ToArray() 函数通过使用所谓的贪婪运算符将查询转换为数组，从而避免了奇怪的行为。如果我们将 Linq 语句封装在 () 中，然后添加 .ToList()，就可以调用 Linq 语句将 var 填充为数组。

这告诉我们，divisibleByThree 查询是在 numbers 数组被修改之前设置的。这对查询的操作是一个非常重要的变化。var 类型对查询很重要，但对其使用方式不重要。因为 var 很灵活，我们不必弄清楚从查询中得到了什么。

int[] setA = { 1, 2, 3, 4 };
// Lambda
Func<int, bool> even = (x) => { return x % 2 == 0; };
int[] setB = setA.Where(even).ToArray();
foreach (int i in setB)
{
    Debug.Log(i);
}
// 2
// 4

在使用不同 lambda 语句的情况下，我们还可以使用 Func 类型来赋值给数组上的 Where() 函数。Func<int, bool> even 可以用来满足 Where() 函数。除了 Where，我们还可以在数组上使用一个名为 Distinct() 的函数。

int[] setA = { 1, 1, 2, 2, 3, 3, 4, 4 };
// Distinct removes repeated values
List<int> setB = setA.Distinct().ToList();
foreach (int i in setB)
{
    Debug.Log(i);
}
// 1
// 2
// 3
// 4

Distinct() 函数会删除重复值。在末尾添加 ToList() 而不是 ToArray() 函数会创建一个 List<int>。那么我们还可以用 Linq 做什么呢？





int[] setA = { 1, 2, 3, 4 };
int[] setB = { 3, 4, 5, 6 };

// union merges the two lists together
// distinct removes duplicates
int[] setC = setA.Union(setB).Distinct().ToArray();
foreach (int i in setC)
{
    Debug.Log(i);
}
// 1
// 2
// 3
// 4
// 5
// 6

这里我们取两个数组，使用 Union() 将它们合并在一起。值 3 和 4 是重复的。要删除重复值，我们链式调用 Distinct()，最后再调用 ToArray()。结果是一个包含两个数组中所有唯一值的单一数组。

int[] setA = { 1, 2, 3, 4 };
int[] setB = { 3, 4, 5, 6 };

// only shows things unique to setA
int[] setC = setA.Except(setB).Distinct().ToArray();
foreach (int i in setC)
{
    Debug.Log(i);
}
// 1
// 2

// only shows objects unique to setB

int[] setD = setB.Except(setA).Distinct().ToArray();
foreach (int i in setD)
{
    Debug.Log(i);
}
// 5
// 6

像 Except 这样的函数可以从另一个数组中获取出现在一个数组中的值。这可以显示添加了什么或移除了哪些值。

## 8.6.6 怪物 Linq

首先定义一个怪物类，我们从一个 Alignment 枚举开始。我们还为怪物类提供一些属性，包括名称、Alignment、HP 和 Position。每个怪物在创建时都可能是唯一的。像 Distinct() 这样的函数在过滤这些对象的数组时会考虑所有属性。

public enum Alignments
{
    Good,
    Neutral,
    Evil
}

class Monster
{
    public string Name;
    public int HP;
    public Alignments Alignment;
    public Vector3 Position;
    public Monster()
    {
        string[] nameParts = { "Ba", "Ga", "Da", "Wa", "Pa", "Na", "La", "Ta", "Fa" };
        Name = "";
        for (int i = 0; i < 2; i++)
        {
            int p = UnityEngine.Random.Range(0, nameParts.Length);
            Name += nameParts[p];
        }
        Alignment = (Alignments)UnityEngine.Random.Range(0, 3);
        HP = UnityEngine.Random.Range(1, 11);
        Position = new Vector3();
        {
            x = UnityEngine.Random.Range(-1f, 1f),
            y = UnityEngine.Random.Range(-1f, 1f),
            z = UnityEngine.Random.Range(-1f, 1f)
        };
    }
}

要自定义 Linq 的使用方式，我们有几种选择。在这方面，Linq 和 C# 都非常灵活。Lambda 函数、接口类和 Linq 都以好坏参半的方式偏离了 C# 语法。为了不至于过于困惑，我们仍然可以选择一种舒适的语法，但同样重要的是，能够阅读他人以不同于你习惯的风格编写的代码。

int numMonsters = 100;
Monster[] monsters = new Monster[numMonsters];
for (int i = 0; i < numMonsters; i++)
{
    monsters[i] = new Monster();
}

var distinct = monsters.Distinct();
string log = "Distinct default: \n";
int count = 1;
foreach (Monster m in distinct)
{
    log += count++ + ") name: " + m.Name + " " + m.Alignment + "\n";
}
// odds are all 100 are still in the list.
Debug.Log(log);
}

在这个怪物数组中，我们有 100 个对象。使用默认的 Distinct() 参数，我们发现数组中没有怪物被移除。我们可以为 Monster 类型对象使用 IEqualityComparer 接口，并为 Distinct() 函数编写自定义参数。

class MonsterNameEqualityComparer : IEqualityComparer<Monster>
{
    public bool Equals(Monster x, Monster y)
    {
        return x.Name.Equals(y.Name);
    }

    public int GetHashCode(Monster obj)
    {
        return obj.Name.GetHashCode();
    }
}

要获取两个怪物对象并仅使用名称来判断两个对象相等，我们将类命名为 MonsterNameEqualityComparer。这样我们就可以使用仅将名称作为比较依据的 Distinct() 函数，而不是每个怪物的所有属性。

/* this will use the Name Comparer to filter out
 * monsters with the same name
 */
MonsterNameEqualityComparer nameEqualer = new MonsterNameEqualityComparer();
var unique = monsters.Distinct(nameEqualer).ToArray();
//about a third of the names will be removed.
string log = "";
int count = 1;
foreach (Monster m in unique)
{
    log += count++ + ") name: " + m.Name + " " + m.Alignment + "\n";
}
Debug.Log(log);

将 nameEqualer 对象传递给 Distinct() 函数后，数组中大约三分之一的对象已被移除。数组中没有两个怪物拥有相同的名称。我们还可以进行自定义排序。我们可以根据名称将数组重新排列为字母顺序。

class MonsterNameComparer : IComparer<Monster>
{
    public int Compare(Monster x, Monster y)
    {
        return string.Compare(x.Name, y.Name);
    }
}

从每个怪物中提取名称以进行比较，而不是相等性检查。可以生成一个既按字母顺序排列又仅包含唯一名称的列表。

MonsterNameComparer compareNames = new MonsterNameComparer();
MonsterNameEqualityComparer nameEqualer = new MonsterNameEqualityComparer();
var distinctOrdered = monsters.OrderBy(m => m, compareNames).Distinct(nameEqualer);
string log = "using classes to compare and filter: \n";
int count = 1;
foreach (Monster m in distinctOrdered)
{
    log += count++ + ") name: " + m.Name + " " + m.Alignment + "\n";
}
Debug.Log(log);

为了达到这一目的，我们不得不编写两个类，一个用于比较名称相等性，另一个用于比较名称顺序。我们可以通过使用 Lambda 函数来避免额外的代码。

/* this uses lambdas to sort the names
 * then we filter out repeated names but ignores
 * alignments.
 */
var distinctOrdered = monsters.OrderBy(m => m.Name)
    .GroupBy(m => m.Name)
    .Select(group => group.First());

string log = "using lambda to compare and filter: \n";
int count = 1;
foreach (Monster m in distinctOrdered)
{
    log += count++ + ") name: " + m.Name + " " + m.Alignment + "\n";
}
Debug.Log(log);

使用 OrderBy 函数，我们可以按字母顺序排列怪物数组。随后使用 GroupBy 来选择唯一名称。最后的语句 .Select() 使用 group，它是 Linq 语句内部值的一个关键字。这看起来可能凭空出现，老实说，确实如此。但这种行为类似于值在 get set 属性中出现的方式。group 上的 .First() 函数选择我们刚刚使用 GroupBy() 函数创建的隔离组。

/* this does the same name sorting and
 * also filters out repeats, but ignores
 * alignment.
 */
var distinctOrdered = from monster in monsters
    orderby monster.Name ascending
    group monster by monster.Name into uniqueNames
    select uniqueNames.First();

string log = "using linq to compare and filter \n";
int count = 1;
foreach (Monster m in distinctOrdered)
{
    log += count++ + ") name: " + m.Name + " " + m.Alignment + "\n";
}
Debug.Log(log);

同一函数的另一种形式是仅使用 Linq 命令。这个最后的版本使用了几个更多特有于 Linq 的关键字。我们将 orderby 作为关键字而不是函数。我们还看到 group monster by 和 into 出现。

into 关键字创建一个新的对象组，我们又在 uniqueNames 对象上看到了 .First()。这应该引发一个问题。是否也有 .Second() 函数？那么 Linq 语句中还隐藏着什么呢？

var distinctOrdered = from monster in monsters
    orderby monster.Name ascending
    group monster by monster.Name into uniqueNames
    select uniqueNames;

string log = "What is in uniqueNames \n";
int count = 1;
foreach (var group in distinctOrdered)
{
    var groupKey = group.Key;
    foreach (Monster m in group)
    {
        log += count++ + ") " + groupKey + " " + m.Alignment + "\n";
    }
}
Debug.Log(log);

不带 .First() 函数的 uniqueNames 值返回带有 Key 的项组，很像 Dictionary。然后新组中的每个对象都可以像字典一样访问。这里发生的情况是，所有 100 个对象仍然在 uniqueNames 对象中，但 .First() 为你提供唯一名称而不是整个数组。

## 8.6.7 我们学到了什么

Linq 库是一个通过 System.Linq 提供的强大工具。对于筛选和查找信息片段，我们可以使用 Linq 快速而轻松地查找和使用数据。与其使用 for 循环和复杂的 foreach 循环来检查数组中的每个对象，我们更能够使用 Linq 来查找我们想要的内容。

几乎任何数据类型都可以通过 Linq 表达式进行筛选，即使是僵尸、武器或颜色的列表。Linq 表达式可以使用外部函数来提供额外逻辑，或者使用 Lambda，甚至一些内置函数。

/* This produces a list of all 100 monsters
 * they are grouped together based on their
 * names and alignments.
 */
var sorted = monsters.OrderBy(
    m =>
    m.Alignment.GetHashCode() + m.Name.GetHashCode()
);

string log = "Sorted Monsters using lambda \n";
int n = 1;
foreach (Monster m in sorted)
{
    log += n++ + ") name: " + m.Name + " " + m.Alignment + "\n";
}
Debug.Log(log);





C# 的灵活性在我们开始将 lambda 与其他函数类型结合使用 LINQ 时才真正体现出来。

```csharp
/* This picks out monsters with HP above 9
 * then lists them out.
 */
var strongMonsters = monsters.Where
(
    monster =>
    monster.HP > 9
);
string log = "Strong Monsters: \n";
int n = 1;
foreach (Monster m in strongMonsters)
{
    log += n++ + ") " + m.Name + " " + m.HP + "\n";
}
Debug.Log(log);
```

我们可以继续通过 Monsters LINQ 实验探索同一事物的许多不同变体。

```csharp
/* This picks out monsters with HP above 9
 * then lists them out. This and the above
 * statements are equivalent. The only difference
 * is the syntax and use of keywords in place
 * of anonymous lambda like syntax.
 */
var strongMonsters = from monster in monsters
    where monster.HP > 9
    select monster;

string log = "Strong Monsters: \n";
int n = 1;
foreach (Monster m in strongMonsters)
{
    log += n++ + ") " + m.Name + " " + m.HP + "\n";
}
Debug.Log(log);
```

这里最重要的教训之一是使用局部 lambda 和 LINQ 可以捕获局部变量。

```csharp
/* Objects in the linq statement can see
 * variables in its immediate scope
 */
/* ComparedTo = new Monster(); ComparedTo can be used in the where statement */
var weakerThan = from monster in monsters
                 where monster.HP < ComparedTo.HP
                 select monster;
string log = "Weaker than " + ComparedTo.Name + ": " + ComparedTo.HP + "\n";
int n = 1;
foreach (Monster m in weakerThan)
{
    log += n++ + " " + m.Name + " " + m.HP + "\n";
}
Debug.Log(log);
```

使用 LINQ 的开放自然语法版本时，你可以更轻松地将局部变量集成到函数语句中。上面的函数展示了局部变量 ComparedTo 在 where 语句中与 monster.HP 进行比较。LINQ 这一主题在处理数据时允许有趣的多种用途。我们可以花更多时间讨论这个话题，但现在是时候继续前进了！

## 8.7 反射

像 int 或 string 这样的类型是明确定义的数据类型。同样，当你创建自己的类时，也会定义一个新类型。在忙于编写新类时，你通常会想要检查对象的属性。

以明确定义的参数集开始很重要。所有角色类都应具有匹配的参数。使用基类约束参数可以提供帮助。根据不同的组合对不同参数进行更改可能意味着为每种可能的组合编写一个函数。这可能会变成一个繁琐的过程。避免编写许多特殊情况函数的一种方法是，检查属性并根据类所具有的内容做出决策，这可以极大地提高你编写代码的灵活性。

```csharp
class Stuff
{
    public float PubFloat;
    public int PubInt;
    public void AFunction()
    {
    }
    public int IntFunction()
    {
        return 1;
    }
}
```

代码可以读取代码。你可以根据类的成员做出决策。反射使你能够查看类的内部并读取它包含的变量。当你查看一个类时，通常可以获取其名称；从名称中，你可能能够推断它包含的内容。像 MyZombieMonster 这样的名称可能相当清晰，但僵尸怪物到底做什么呢？

```csharp
Stuff stuff = new Stuff();
Type type = stuff.GetType();
foreach (MemberInfo member in type.GetMembers())
{
    Debug.Log(member);
}
```

借助 System.Reflection，MemberInfo 允许你读取类的公共内容。在此示例中，类型 Stuff 具有一个 float、一个 int 和两个公共函数。

```
!i Void AFunction()
UnityEngine.Debug:Log(Object)
!i Int32 IntFunction()
UnityEngine.Debug:Log(Object)
!i UnityEngine.Debug:Log(Object)
Boolean Equals(System.Object)
UnityEngine.Debug:Log(Object)
Int32 GetHashCode()
UnityEngine.Debug:Log(Object)
System.Type GetType()
UnityEngine.Debug:Log(Object)
System.String ToString()
UnityEngine.Debug:Log(Object)
Void .ctor()
UnityEngine.Debug:Log(Object)
System.Single PubFloat
UnityEngine.Debug:Log(Object)
System.Int32 PubInt
UnityEngine.Debug:Log(Object)
```

除了 ToString() 或 GetType() 等 Object 的继承函数外，AFunction()、IntFunction()、PubFloat 和 PubInt 也会被打印到控制台。这些成员都是公开可见的。如果存在私有函数，它们不会作为 MemberInfo 属性显示。

### 8.7.1 基本示例

在 Reflection_Scene 中，附加到同名游戏对象上的 Reflection 脚本使用非常简单的字符串比较来查找函数：

```csharp
class HasAFunction
{
    public void TheFunction()
    {
        Debug.Log("You found me");
    }
}
```

```csharp
void UseHasAFunction()
{
    Type hasAFunctionType = typeof(HasAFunction);
    HasAFunction hasAFunction = new HasAFunction();
    foreach(MemberInfo info in hasAFunctionType.GetMembers())
    {
        if (info.Name.Equals("TheFunction"))
        {
            hasAFunction.TheFunction();
        }
    }
}
```

这只是搜索我们要查找的名称的函数。作为一个表面示例，如果我们已经知道函数的名称，这并不能完成太多工作。如果我们知道那么多，我们可以直接调用它。然而，这确实说明了使用对象的类型而不是对象本身。反射使用对象的类型定义来发现对象的属性。

### 8.7.2 反射 MethodInfo

除了类中找到的字段外，还可以检查函数。类的复杂性会随着时间的推移而增长。随着这种增长，作用于类的函数数量也在不断增加。

如果你的游戏中有以特定方式运作的增益道具，将“ActivateExtraDamage”或“EnableHealthRecovery”等功能写入角色函数中通常很麻烦。在你希望增益道具。

在 MonoBehaviour 中，我们有一个枚举器来处理委托任务队列。

```csharp
public void DoTheThings()
{
    IEnumerator DoesThings()
    {
        while (ThingsToDo.Count > 0)
        {
            Delegate thing = ThingsToDo.Dequeue();
            string thingName = thing.Method.Name;
            // figure out which function is in the Queue.
            MethodInfo methodInfo = thing.GetMethodInfo();

            // read the name of the incoming parameter
            ParameterInfo[] paramInfos = methodInfo.GetParameters();
            switch (paramInfos[0].Name)
            {
                case "life":
                    Func<int, int> life = (Func<int, int>)thing;
                    Life = life.Invoke(Life);
                    break;
                case "money":
                    Func<int, int> money = (Func<int, int>)thing;
                    Money = money.Invoke(Money);
                    break;
            }
            Debug.Log("Did " + thingName + " Life:" + Life + " Money:" + Money);

            yield return new WaitForSeconds(1f);
            if (Life <= 0)
            {
                Destroy(this.gameObject);
            }
        }
    }
    StartCoroutine(DoesThings());
}
```

委托从队列中取出一个任务并获取其名称。然后我们使用 GetMethodInfo() 提取方法的信息。这返回了我们想要了解的关于队列中分配的方法的一切。MethodInfo 中的一个值是函数参数的名称列表。

在这个练习中，我们可以假设分配给队列的每个函数至少有一个参数，并且名为 life 或 money。Person : MonoBehaviour 有三个参数，

```csharp
class Person : MonoBehaviour
{
    public Queue<Delegate> ThingsToDo;
    public int Life = 0;
    public int Money = 0;
    private void Awake()
    {
        ThingsToDo = new Queue<Delegate>();
    }
}
```

Life、Money 和 ThingsToDo，反射这个 Person 揭示了非常简单的存在。当 Person 被创建时，它会初始化一个待办事项队列。这个人不知道自己的



life 或 money。可以肯定的是，每次循环遍历 switch 语句时，我们都会等待一秒钟，然后检查 life 是否小于等于 0，并销毁 gameObject。

当我们查看传入委托函数的参数时，我们会检查名称并将函数分配给 Life 或 Money。这可以扩展到您的类可能拥有的任意数量的属性。

```
int BeBorn(int life)
{
    Debug.Log("You've got one life...");
    return life + 10;
}
```

```
int GoToWork(int money)
{
    Debug.Log("You're Welcome.");
    return money + 10;
}
```

```
int Accident(int life)
{
    Debug.Log("Oops.");
    return life - 5;
}
```

```
int PayTaxes(int money)
{
    Debug.Log("Thankyou come again.");
    return money / 2;
}
```

```
int Die(int life)
{
    return life - life;
}
```

Person 存储了上述函数。每个函数都按您预期的方式作用于参数。不同的函数使用 enqueue 分配给 Person 的待办事项列表。

```
GameObject capsule = GameObject.CreatePrimitive(PrimitiveType.Capsule);
Person bob = capsule.AddComponent<Person>();
Func<int, int> born = BeBorn;
Func<int, int> work = GoToWork;
Func<int, int> accident = Accident;
Func<int, int> taxes = PayTaxes;
Func<int, int> death = Die;
bob.ThingsToDo.Enqueue(born);
bob.ThingsToDo.Enqueue(work);
bob.ThingsToDo.Enqueue(accident);
bob.ThingsToDo.Enqueue(taxes);
bob.ThingsToDo.Enqueue(death);
bob.DoTheThings();
```

一旦人员的队列被填充，就会调用函数 DoTheThings()，队列开始其调用过程。

![](img/c2d973d966e3bd0374c67db0671bafd0_636_0.png)

随着队列的每一次处理，我们走过 Person 短暂而悲惨的一生。尽管这里发生的事情看似平淡，但我们理所当然地认为我们知道 life 和 money 会发生什么，除了死亡和纳税。Person 完全不知道函数将要做什么。我们只掌握传入参数所请求的信息，而 Person 将其 life 和 money 分配给传入函数，却不知道它会做什么。

结果仍然很清楚，我们看到了传入函数的名称，这是我们本可以处理的内容。但如果我们事先不知道要期待什么，那也就无关紧要了。重要的收获是，我们只知道函数参数的名称。

```
void LifeInMoneyOut(int life, out int outMoney)
{
    outMoney = life * 2;
}
```

```
delegate void InOutDelegate<T, U>(T input, out U output);
InOutDelegate<int, int> lifeInMoneyOut;
```

函数中命名的其他参数可以被分配，以更改从分配函数中发现和使用函数的方式。

## 8.7.3 我们学到了什么

为了探索这样一个想法：一个类可能拥有一系列属性，而传入的委托可能希望修改这些属性，我们可以仅通过反射来实现。

```
class HasStuff
{
    public int number = 0;
    public Vector3 position = Vector3.one;
    public GameObject gameObject = new GameObject();
}
```

在 HasStuff 类中，我们有几个类成员：一个 number、一个 position 和一个 gameObject。这些是反射可以找到的成员名称。为了匹配这一点，设置了一个镜像属性名称的委托。

```
delegate void ThreeInputs<T, U, V>(T A, U B, V C);
ThreeInputs<int, Vector3, GameObject> GiveThreeInputs;
void TheThreeThings(int number, Vector3 position, GameObject gameObject)
{
    Debug.Log("Got called!");
    Debug.Log(number + " " + position + " " + gameObject);
}
```

输入参数 number、position 和 gameObject 也可以通过反射看到。我们可以遍历类的属性，并将它们与委托的属性进行比较。

```
public void CheckOnStuff()
{
    GiveThreeInputs = TheThreeThings;
    Delegate threeIns = GiveThreeInputs;

    var delegateMethodInfo = threeIns.GetMethodInfo().GetParameters();
    var myFields = this.GetType().GetFields();
    object[] pars = new object[delegateMethodInfo.Length];

    for (int i = 0; i < delegateMethodInfo.Length; i++)
    {
        for (int j = 0; j < myFields.Length; j++)
        {
            if (delegateMethodInfo[i].Name.Equals(myFields[j].Name))
            {
                pars[i] = myFields[i].GetValue(this);
            }
        }
    }

    threeIns.DynamicInvoke(pars);
}
```

这里似乎发生了一点小魔法。数组 object[] pars 通过按名称获取类的属性来填充。类的属性被转换为数组中的一个对象。threeIns 委托在 DynamicInvoke 调用中被分配参数数组。类中与委托参数名称匹配的字段被组装并调用。

```
HasStuff hasStuff = new HasStuff();
hasStuff.number = 42;
hasStuff.position = new Vector3(3, 5, 7);
hasStuff.gameObject = new GameObject("magic");
hasStuff.CheckOnStuff();
```

hasStuff 的值被设置为某个唯一值。然后分配委托。委托的值与类的字段进行名称检查。当找到匹配的字符串名称时，值被添加到数组中。委托使用填充了类属性的对象数组被调用。

```
Got called!
UnityEngine.Debug:Log(Object)
42 (3.0, 5.0, 7.0) magic (UnityEngine.GameObject)
UnityEngine.Debug:Log(Object)
```

## 8.8 动态类型

C# 通常是一种强类型语言。正如我们通过 var 所见，存储在变量中的数据类型并不总是明确定义的。var 类型在接收到值后才被定义。当分配的值被假设为会变化时（如 Linq 值的情况），这很有用。dynamic 类型则略有不同。

打开 Dynamic_Scene，找到附加到同名游戏对象上的 Dynamic 脚本。dynamic 类型与 var 不同，可以随时重新分配给任何东西。这违背了强类型语言的含义。尤其是因为 GetType() 函数不会返回任何线索表明变量存储在一个未设置类型中。

```
dynamic d = "im a string";
Debug.Log(d.GetType());
// System.String
d = 1;
Debug.Log(d.GetType());
// System.Int32
d = (Action)(() => { });
Debug.Log(d.GetType());
// System.Action
```

dynamic 不常用，为了清晰起见，不应频繁使用。定义类型的做法很重要。类型定义和使用限制了变量意外更改。即使使用泛型类型，<T> 在赋值时成为一种类型，赋值后类型无法更改。

在大多数情况下，变量一旦赋值或创建，就会保持静态或不变。dynamic 类型可以更改。这可能引入的混乱允许 Visual Studio 本可能捕获的错误。动态变量会跳过编译时错误检查；请谨慎使用。

```
d = 1;
d++;
Debug.Log(d.GetType() + " " + d);
// System.Int32 2

d = d / Mathf.PI;
Debug.Log(d.GetType() + " " + d);
// System.Single 0.6366197
```

在某些情况下，dynamic 甚至可以在没有特定赋值的情况下更改类型。通过将 int 除以 float，类型会被重新分配。类型突变发生而没有错误或警告。这种行为模仿了 LUA 或 Python 等其他语言，其中变量的类型随赋值而变化。

```
/* in Visual Studio we don't get an error     */
/* only when you run the game, will an error  */
/* be produced!                               */
d = 1;
d = "im a string again!";
d++;

// RuntimeBinderException:
// Operator '++' cannot be applied to operand of type 'string'
```

dynamic 类型引起问题的地方在于，当变量以意外的方式使用时。存储在 dynamic 变量中的数据仍然作为特定类型运行，因此 ++ 等操作无法在字符串上工作。尽管在大多数情况下，错误会在游戏运行前由 Visual Studio 捕获。

## 8.8.1 ExpandoObject

dynamic 更改类型的独特能力可以进一步扩展。System.Dynamic 命名空间包含一个名为 ExpandoObject 的奇怪对象。

```
dynamic expando = new System.Dynamic.ExpandoObject();
expando.thing = "I'm a thing";
expando.dodad = 1;
expando.widget = 1.0f;
expando.gizmo = (Action)(()=>{ Debug.Log(expando.thing);});

Debug.Log(expando.thing.GetType() + " " + expando.thing);
// System.String I'm a thing
Debug.Log(expando.dodad.GetType() + " " + expando.dodad);
// System.Int32 1
Debug.Log(expando.widget.GetType() + " " + expando.widget);
// System.Single 1
expando.gizmo();
// im a thing



点运算符允许新的 ExpandoObject() 动态地添加名称并定义成员的类型。ExpandoObject() 的近乎神奇的功能应谨慎使用。一旦赋值，ExpandoObject 中每个成员的类型和功能在使用前都无法调试。

expando 对象可以引用自身，就像我们在分配给 expando.gizmo 对象的 Action 中所见的那样。ExpandoObject 中的值也可以是某种委托，而不仅仅是普通的旧数据类型。ExpandoObject 还可以用作不同的类型。

### 8.8.2 Expando 读取器

数据通常以文本形式存储。游戏对象的属性从字符串值解析为预期的数据类型，以便在游戏场景的其他地方使用。僵尸可能有一个名称、一些生命值和世界中的位置。这些将分别存储为字符串、int 和 Vector3，但在文本形式中除了字符串之外没有类型。

```
/* some data in string format */
string data = "" +
    "Name:Rob" +
    "HP:10\n" +
    "Position:1.23,4.56,7.89";
```

数据可能来自任何地方，但我们从几行用 \n 字符分隔并用 + 字符连接的数据开始。我们将跳过读写磁盘上的文本文件，因为我们之前已经做过那件事了。

```
dynamic expando = new System.Dynamic.ExpandoObject();
// convert expando to a dictionary!
var expandoAsDictionary = (IDictionary<string, object>)expando;
```

要将 ExpandoObject 转换为我们可以动态添加新成员的类型，需将 ExpandoObject() 转换为 IDictionary<string, object>。在这种形式下，我们可以使用 Dictionary 的接口成员 Add() 来创建新成员。

```
var parts = data.Split('\n');
foreach(string part in parts)
{
    var pair = part.Split(':');
    // ExpandoObject doesn’t have Add
    // but Dictionary does!
    expandoAsDictionary.Add(pair[0], pair[1]);
}
```

当数据字符串用 \n 字符分割时，会变成三个字符串。结果是 Name:Rob、HP:10 和 Position:1.23,4.56,7.89。这三个字符串随后在 : 字符处分割成字符串对象键值对。每个键值对都会添加到 expandoAsDictionary 变量中。

```
expando = expandoAsDictionary;
Debug.Log(expando.Name + " " + expando.Name.GetType());
// Rob:System.String
```

随后将 expando 值赋为 expandoAsDictionary，以将字典转换回 ExpandoObject。expando 对象现在具有 Name、HP 和 Position 属性。对于第一对 Name，我们不需要转换值。因此 expando.Name 是字符串 Rob。

```
expando.HP = int.Parse(expando.HP);
Debug.Log(expando.HP + "::" + expando.HP.GetType());
// 10:System.Int32
```

ExpandoObject 对象的值也是动态的，因此字符串 "10" 可以被解析并转换为 int。在将 Parse 函数应用于自身后，expando.HP 现在是 int 10。

```
Vector3 toVector3(string s)
{
    var v = s.Split(',');
    return new Vector3()
    {
        x = System.Single.Parse(v[0]),
        y = System.Single.Parse(v[1]),
        z = System.Single.Parse(v[2])
    };
}
expando.Position = toVector3(expando.Position);
Debug.Log(expando.Position + "::" + expando.Position.GetType());
// (1.2, 4.6, 7.9):UnityEngine.Vector3
```

expando.Position 通过分割和更多解析进行转换。这也表明 dynamic 可以分配来自 Unity 的类型。

此处所示的示例没有错误检查。无法保证来自磁盘的文本文件不会包含意外字符或额外空格。不过，有趣的效果是将字符串转换为 int，而无需进行任何棘手的转换或类型赋值。dynamic 类型适用于如所示的情况。

### 8.8.3 我们学到了什么

dynamic 类型被添加到 C# 中，以便与 LUA 或 Python 等语言兼容。在 LUA 中，变量全都只是名称。添加到 LUA 变量的唯一定义是它的作用域，要么是 Local，要么是 Global。Python 也是如此，你只需写“bob = 10”，bob 就是一个值为 10 的变量。

通过使用 dynamic，你可以以类似的方式使用变量。这确实会在保障措施较少的情况下打开更多意外行为的机会。dynamic 也有助于解析 Json 或 XML 等更复杂的类型。在 Web 服务器上的 C# 中，dynamic 常用于读取和构建复杂的 HTML 网页。每个 <ELEMENT> 都会成为带有值的新 expando 对象。

```
expando.Transform.Position = expando.Position;
expando.Transform.Rotation = Quaternion.identity;
expando.Transform.Scale = Vector3.one;
```

事情远不止于此。ExpandoObject 中的每个对象都可以拥有带有值的成员，这些成员还可以拥有更多成员和值。ExpandoObject 名副其实，而且非常灵活。

## 8.9 位运算符

当你被教导计数时，你正在学习十进制系统。十进制系统是一种基于 10 的计数系统，但还有许多其他系统。你的计算机使用二进制或基于 2 的计数系统。计算机中的晶体管只有两种状态；它们要么开启，要么关闭。从更技术正确的角度来说，它们处于充电状态或接地状态。

操作单个位对于常见的游戏构建任务来说似乎有点低级，但一旦你掌握了翻转单个位的诀窍，它们就可以用于许多不同的技巧。回到基础，我们将回顾数字在计算机内存中是如何存储的。

```
ShowBits(1);
// bits in 1:
// 10000000
```

```
ShowBits(128);
// bits in 128:
// 00000001
```

```
ShowBits(255);
// bits in 255:
// 11111111
```

字节是由八个 1 和 0 组成的集合。因此，二进制 0000 0000 表示十进制 0。二进制表示形式是存储在计算机内存中的内容。十进制 1 存储为二进制 1000 0000，计算机将十进制 2 表示为 0100 0000。第二位是十进制 2。因此，十进制 128 是二进制 0000 0001。

```
bool isLittleEndian = System.BitConverter.IsLittleEndian;
Debug.Log("Is Little Endian? " + (isLittleEndian?"Yes":"No"));
// Is Little Endian?: Yes
```

### 8.9.1 大端和小端

我们正在查看的数字排列称为小端。这个名称来自 1 和 0 序列中最大值存储在流远端的位置。由于最低值存储在数字的开头，因此称为小端。如果我们将 128 表示为二进制 10000000，其中最大值首先存储，那么我们看到的是大端数字。

每个数字都是 2 的幂的值。第一个数字是 0 或 1；第一个值是 0 或 1 的 0 次幂。第二个数字是 0 或 2 的 1 次幂，即 2。第三个数字是 0 或 2 的 2 次幂，即 4。该模式在二进制数的每个数字中重复。

为了解释二进制的工作原理以及 1 和 0 代表什么，首先要考虑二进制由 1 和 0 组成。如果每个都代表 2 的幂，那么 1、2、4、8，接着是 16、32、64、128 就是字节中每个数字的含义。有了这些，我们就能表示 0 到 255 之间的每个数字。

作为简化示例，我们将查看一个 2 位数字。要数到 3，我们从 00、10、01 开始，然后是 11。第一个数字是 0 或 1，后面跟着 0 或 2。要数 00，我们使用 00。组合 10 表示 1。要数到 2，我们使用 01。最后，数字 3 由 10 和 01 表示，相加为 11。如果你将 1 和 2 相加，得到 3。这就是你的计算机计数的方式。

这种排列源于与旧处理器的向后兼容性，这些处理器可以追溯到 Intel 于 1972 年制造的 8008。这是一个微小的处理器，使用小端字节存储以便更轻松地与串行总线（一种用于在系统之间发送字节的计算机接口）通信。这规定了需要先计算较低值。如今大多数现代 CPU 都是大端，因为作为人类，我们首先读取最大值，而不是最后。一百一十一万一千一百一十一从大值开始，逐渐减小到最小值。现代汇编语言的组织方式也是如此。

### 8.9.2 有符号或无符号

与上面相同的系统适用于由八个 1 和 0 组成的字节。int 存储 32 个 1 和 0，但有一个陷阱。signed 和 unsigned 这两个词表示数字是否允许有负值。如果数字是有符号的，那么你会失去一个位来表示加号 + 或减号 –；虽然你通常不会在正数前面看到加号 + 符号，但它是隐含的。

回到我们的 2 位数字，我们只能再次数到三个值。首先我们可以从 10 开始，它将被翻译为 –1。当第一个位表示值时，第二个位表示符号。我们可以用 00 表示 0，用 11 表示 +1。我们仍然有三个可用值：-1、0 和 +1。是否使用一个位来表示加号或减号 – 称为有符号或无符号。当只有正值时，我们认为这是无符号数；如果可以显示正数和负数，程序员称其为有符号。

```
sbyte sbite = (sbyte)-127;
ShowBits(sbite);
// bits in -127:
// 10000001
```

有符号字节或 sbyte 是 -127 到 +127 之间的数字。使用小端位时，如果值为负，则最后一位是 1；如果值为正，则最后一位是 0。在 -1 的情况下，我们会得到很多 1。原因是，对于负数，我们改变了使用位值的方式。这个系统更像是，你需要从 128 中减去什么值才能达到有符号字节中的值？

```
ShowBits((sbyte)-1);
// bits in -1:
// 11111111
```

```
ShowBits((sbyte)1);
// bits in 1:
// 10000000
```

```
ShowBits((sbyte) 0);
// bits in 0:
// 00000000
```

```
ShowBits((sbyte)127);
// bits in -127:
// 10000000
```

```
ShowBits((sbyte)-127);
// bits in -127:
// 10000001
```




int 是 -2,147,483,648 到 2,147,483,647 之间的数字。请注意，负数比正数多一个；我们稍后会看到原因。uint 或无符号 int 是 0 到 4,294,967,295 之间的数字。要得到这些数字，最后一位是唯一控制数字符号的位。

所以普通数学运算符按预期工作，但当我们达到这些数字的极限时，会出现一种有趣的行为。

```csharp
int max = 2147483647;
Debug.Log(max);
// 2147483647
```

```csharp
max += 1;
Debug.Log(max);
// -2147483648
```

通常，你可能期望 max 打印出 2147483648；然而，我们得到的是 -2147483648，一个负数。int 还有一个无符号版本，称为 uint，其中 u 代表 unsigned。

```csharp
uint umax = 4294967295;
Debug.Log(umax);
// 4294967295
```

```csharp
umax += 1;
Debug.Log(umax);
// 0
```

从 4294967295 开始对无符号 int 加 1，结果为 0。当 umax 被赋值为 4294967295 时，你可以想象 32 个 1 填满 32 位数字。当我们加 1 时，它们会进位，结果变成 32 个 0。因此，计算机中的数字，因为是二进制，表现得很奇怪。这是计算的一个简单而尴尬的事实。在一个小例子中，我们不看 32 个数字，而只看几个数位。

4 位数字 0000，有时称为半字节，最初是四个数位的集合。如果我们加 1，得到 0001，然后 1 向左移动；当我们再加 1 时，得到 0010，即 2。请记住，第二个数位是 2。

再加 1，得到 0011，即 1 + 2 或 2^0 + 2^1，所以是 3。再加 1，得到 0100；前两个数位被重置，1 再次向左移动，所以是 4。再加 1，得到 0101，即 1 + 4。继续加 1，得到 0110；再加 1，得到 0111，即 1 + 2 + 4，也就是 7。

最后，再加 1，得到 1000，这是 8 的最后一个数位。这个过程一直持续到得到 1111，按照再加 1 的模式，1 会被推向右边，但没有空间了，所以得到 0000。4 位数字已经溢出。使用 4 位数字，范围是 0 到 15。如果是有符号 4 位数字，范围是 -7 到 7。

使用 2^0 + 2^1 + 2^2 + ... 进行计数的整套方法发明于 1679 年。一位名叫戈特弗里德·威廉·冯·莱布尼茨的数学家创造了这套系统。他也碰巧发明了微积分，所以如果你在数学课上遇到困难，可以怪戈特弗里德。

不过，没有他就不会有计算机。在他创建这套系统后，他说：“当数字被归约为 0 和 1 时，到处都会出现美妙的秩序。”的确，计算机带来了许多美妙的事物。

这套系统也适用于更大的数字。对于 32 位数字，我们会一直计数到 4294967296 才发生溢出。当使用有符号数字时，我们会牺牲第一个或最后一个数位来存储符号，即 + 或 -。从技术上讲，这是一个带符号的 31 位数字，范围是 +2^31-1 或 -2^31，即 2147483647 到 -2147483648。尽管计算机受每个数字的位数限制，但只要我们牢记这些限制，就可以使用它。

## 8.9.3 Bitwise Or |

按位运算符 |、&、^ 和 ~ 用于在位级而非数学级别上操作数字。这些被称为“Bar”，我们假设 1 + 2 = 3。我们也可以使用 1 | 2 = 3，但这并非你想象的工作方式。或运算符 | 用于合并位。观察前面的 4 位数字，我们可以使用以下表示法：

```
1248
1001 = 9
1010 = 5
|
1011 = 13
```

在 C# 中，我们可以使用以下表示法：

```csharp
uint a = 5;    // 1 + 0 + 4 = 5
uint b = 6;    // 0 + 2 + 4 = 6
uint c = a | b; // 1 + 2 + 4 = 7
Debug.Log(c);
```

上面的示例查看 1，如果任一位是 1，则结果位设置为 1。如果两个数都是 1，则结果仍然是 1。因此，在上面的示例中，我们得到的结果是 7，而不是你可能想象的 11。

乍一看，我们可能不会立即看到按数字组成的位来使用数字的优势。然而，程序员喜欢以奇怪的方式思考，学习编写代码就是要像程序员一样思考，这从来都不是一件容易的事。

## 8.9.4 Enums and Numbers

如果使用枚举，可以将每个值设置为一个数字。

```csharp
enum CharacterClasses
{
    Farmer = 0x00,
    Fighter = 0x01,
    Thief = 0x02,
    Wizard = 0x04,
    Archer = 0x08
}
```

如果使用上面的枚举，你可以看到一些数值的赋值。你还应该注意，它们被赋予的值与二进制计数时使用的值相同。因此，如果 0000 是农民，那么 0001 是战士。这意味着 0010 是盗贼，0100 是法师，1000 是弓箭手。如果我们想要一个既是战士又是法师的多职业角色，应该怎么做？

```csharp
CharacterClasses fighter = CharacterClasses.Fighter;
ShowBits((byte)fighter);
// bits in 1:
// 10000000
```

```csharp
CharacterClasses wizard = CharacterClasses.Wizard;
ShowBits((byte)wizard);
// bits in 4:
// 00100000
```

```csharp
CharacterClasses multiClass = fighter | wizard;
ShowBits((byte)multiClass);
// bits in 5:
// 10100000
```

因此，我们可以使用语句 `multiClass = fighter | wizard;` 将两个值合并到枚举中。`multiClass` 值内部隐藏着一个 `01010000`，它是通过使用 `0001 | 0100` 合并位得到的。这可能看起来很奇怪，因为结果是 5，而 `CharacterClasses` 枚举中没有分配值为 5 的数值。不过，这是假设我们将枚举用作数字而非位，或者在这种情况下，我们将它们用作标志。我们将在下一部分详细阅读这意味着什么。

## 8.9.5 Bitwise And &

要找出哪些位正在使用，我们使用按位与运算符 &。因此，要查看位是否匹配，可以使用 & 运算符来比较两组位。

```
1248
1001 = 9
1010 = 5
&
1000 = 1
```

这显示了每个位的值，然后使用 & 运算符，我们可以看到位在操作结果中是如何被修改的。使用枚举时，我们得到以下结果。

```csharp
CharacterClasses fighter = CharacterClasses.Fighter;
ShowBits((byte)fighter);
// bits in 1:
// 10000000
```

```csharp
CharacterClasses wizard = CharacterClasses.Wizard;
ShowBits((byte)wizard);
// bits in 4:
// 00100000
```

```csharp
CharacterClasses fighterAndWizard = fighter & wizard;
ShowBits((byte)fighterAndWizard);
// bits in 0:
// 00000000
```

上述表示法仅在两个值的位都匹配 1 时才返回 1。要使用此方法检查角色的职业，可以使用以下代码片段：

```csharp
CharacterClasses multiclass = fighter | wizard;
ShowBits((byte)multiClass);
// bits in 5:
// 10100000

byte andFighter = (byte)(multiClass & CharacterClasses.Fighter);
ShowBits(andFighter);
// bits in 1:
// 10000000

byte andwizard = (byte)(multiClass & CharacterClasses.Wizard);
ShowBits(andwizard);
// bits in 4:
// 01000000
```

multiClass 在字节的第一位和第三位有 1。使用 & CharacterClasses.Fighter 可以查看 multiClass 在第一位是否有值。同样适用于检查 multiClass 在第三位是否有值。

```csharp
byte andArcher = (byte)(multiClass & CharacterClasses.Archer);
ShowBits(andArcher);
// bits in 0:
// 00000000
```

使用 & CharacterClasses.Archer 检查 multiClass 是否为弓箭手，我们看到没有匹配的位。

## 8.9.6 Bitwise Exclusive Or (^xor)

我们还可以查看哪些位不匹配。

```
1248
1001 = 9
1010 = 5
^
0011 = 12
```

以下代码片段中的 ^ 运算符显示了两组位在哪里不匹配。0 被忽略，但如果有 1，则我们会采取行动。在这种情况下，第一位和第二位不匹配。以下位是相同的，因此保持为 0。

```csharp
// ^ "Xor" also known as caret
uint a = 5; // 1 + 0 + 4 = 5
uint b = 6; // 0 + 2 + 4 = 6
uint c = a ^ b; // 1 + 2 + 0 = 3
Debug.Log(c);
// 3
```

回到我们刚才使用的枚举，我们有一个多职业的战士和法师，但如何从枚举中移除战士呢？这就是异或运算符的用途。MultiClass 是位的组合


来自战士和法师的位。战士是 10000000，法师是 00100000，因此 multiClass 是 10100000。要移除法师，我们希望最终得到 10000000。

```csharp
/* using | we add in a wizard to the fighter
 * to take the wizard flag back out use ^
 */
CharacterClasses wizard = CharacterClasses.Wizard;
CharacterClasses fighter = CharacterClasses.Fighter;
CharacterClasses multiClass = wizard | fighter;
ShowBits((byte)multiClass);
// bits in 5:
// 10100000

CharacterClasses result = multiClass ^ CharacterClasses.Fighter;
ShowBits((byte)result);
// bits in 4:
// 00100000
```

对 multiClass 使用 ^，我们从 10100000 中移除了 10000000，结果是 00100000。要添加位，我们使用或运算符 |，要检查位，我们使用与运算符 &，要移除位，我们使用异或运算符 ^。在上述情况中，我们将查看 multiClass，并将 fighter 发送到控制台。这适用于任意数量的类。

```csharp
multiClass = CharacterClasses.Fighter | CharacterClasses.Thief | CharacterClasses.Wizard;
ShowBits((byte)multiClass);
// bits in 7:
// 1110000
```

| 运算符可以组合任意多个值，只要有足够的位可用。在上述代码中，multiClass 现在是一个战士、一个法师和一个盗贼。要检查 multiClass 是哪个类，我们使用与之前相同的语句。要检查 multiClass 是否包含成为盗贼所需的位，我们使用相同的语句：

```csharp
bool isThief = (multiClass & CharacterClasses.Thief) == CharacterClasses.Thief;
Debug.Log("multiClass is Thief: " + isThief);
// multiClass is Thief:True
```

因此，在这种情况下 isThief 为 true。然而，我们开始重复自己了，和任何程序员应该做的一样，我们应该通过编写一个函数来简化生活，由它来处理所有这些事情。那么我们从哪里开始？从逻辑上讲，我们希望从相同的过程开始。我们最初是向值中添加位，所以我们应该从那里开始。

## 8.9.7 设置按位标志

分配 characterClass 之后，是时候添加一个了。枚举不是我们可以扩展的东西，因此我们希望使用类似 addClass(我当前的类，我要添加的类) 的东西，如下所示：

```csharp
CharacterClasses addClass(CharacterClasses a, CharacterClasses b)
{
    return a | b;
}
CharacterClasses newbie = CharacterClasses.Farmer;
newbie = addClass(newbie, CharacterClasses.Wizard);
```

现在 newbie 是一个法师了。要继续，我们可以使用以下内容：

```csharp
newbie = addClass(newbie, CharacterClasses.Archer);
```

通过在 addClass() 函数中使用 newbie，我们正在向 newbie 枚举添加第二个值。要移除一个类，我们希望做类似的事情。

```csharp
CharacterClasses removeClass(CharacterClasses a, CharacterClasses b)
{
    return a ^ b;
}
newbie = removeClass(newbie, CharacterClasses.Wizard);
```

这意味着如果我们使用 removeClass(newbie, characterClass.archer)，我们将移除射手标志。

当然，我们可以使用 bool 来检查一个类是否包含某个值，使用以下函数：

```csharp
bool hasClass(CharacterClasses a, CharacterClasses b)
{
    return (a & b) == b;
}
```

```csharp
bool isFarmer = hasClass(newbie, CharacterClasses.Farmer);
Debug.Log("newbie is a farmer:" + isFarmer);
// newbie is a farmer:True
```

这只是检查标志是否存在，如果存在则返回 true；否则返回 false。这可以用于检查一个角色（基于其 characterClass）是否被允许射箭或开锁。这改变了枚举的性质，枚举通常旨在固定为单个值。当然，将这些存储为布尔值很容易，但那有什么意思呢？

## 8.9.8 按位快捷方式 | 和 ^ =

在分配这些枚举时，我们可以通过使用相同的运算符来缩短某些赋值。如果我们想要赋值 a = a | b;，可以使用 a |= b;。类似的语法出现在添加值时，如 a = a + b; 和 a += b;（来自第 5.6 节）。a = a ^ b; 也是如此，可以替换为 a ^= b;。

```csharp
CharacterClasses character = CharacterClasses.Farmer;
character |= CharacterClasses.Fighter;
character |= CharacterClasses.Wizard;
character |= CharacterClasses.Archer;
character |= CharacterClasses.Thief;
ShowBits((byte)character);
// bits in 15:
// 11110000
```

```csharp
character ^= CharacterClasses.Fighter;
ShowBits((byte)character);
// bits in 14:
// 01110000
```

## 8.9.9 数字中的位

请记住，我们处理的仍然是数字，而不仅仅是位。由于它们是数字，我们可以使用简单的 & 运算符来检查奇数或偶数。奇数始终包含 1，而偶数不包含。那是什么意思？我们可以使用 `bool even = (number & 1) == 0;` 来检查一个值是奇数还是偶数。

这种系统与检查 `number % 2 == 0` 的结果相同。

```csharp
int number = 758;
bool even = (number & 1) == 0;
Debug.Log("number:" + number + " is even:" + even);

bool evenMod = number % 2 == 0;
Debug.Log("number:" + number + " is even:" + evenMod);
```

这会返回 true，快速且简单。此外，执行此类检查在大多数 CPU 上都非常快。我们要记住这一点，以便在 C# 中进行一些后续的数学技巧。

## 8.9.10 位移 >> 和 <<

我们的枚举以 `farmer = 0x00`、`fighter = 0x01` 直到 `archer = 0x08` 等形式编写。但是，如果你有许多不同的类，我们很容易算错其中一个数字。记住 37 的平方是多少并不容易；你的较高数字会变成——相当难以记住的——2 的幂值。因此，按位运算符再次可以在这里提供帮助。我们可以在数字之间添加 `>>` 和 `<<` 来指示位的移动。

```csharp
enum Alignments
{
    Neutral        = 0,
    CrazyNeutral   = 1 << 0,
    NormalNeutral  = 1 << 1,
    CrazyGood      = 1 << 2,
    NormalGood     = 1 << 3,
    ReallyGood     = 1 << 4,
    CrazyEvil      = 1 << 5,
    NormalEvil     = 1 << 6,
    ReallyEvil     = 1 << 7,
    Unknown        = 1 << 8 //is this valid?
}
```

上述代码仅编号为 0–8，如果我们需要第九个类，只需在末尾添加 `monk = 1<<9`。`<<` 是做什么的？它取值为 1，并将其向右移动运算符后面数字所指示的位数。因此，在位中我们开始是 1000，即 1。然后如果我们查看 fighter，我们将位移动 0 位，结果仍然是 1。

相反的操作也是类似的方式：`0111` 或 3 在移动一位后会变成完全不同的东西。查看 3 或 `011 << 1 = 0110`，即 6。然后，`6 << 1 = 12` 或 `1100`，所以有一个模式！这与乘以 2 相同——这是另一种可以通过移位执行的有用数学运算！

当然，我们只是查看 32 位 int 值范围的低端；写出 `0011 0000 0000 0000 0000 0000 0000 0000` 来显示 12 同样简单。在用完位数之前，将值 `<<` 可以发生多次。

```csharp
Alignments neutral = Alignments.Neutral;
ShowBits((byte)neutral);
// bits in 0:
// 00000000
```

```csharp
/* 1 << 0
 * remember, 0 is the first index! or zeroth index
 */
```

```csharp
Alignments crazyNeutral = Alignments.CrazyNeutral;
ShowBits((byte)crazyNeutral);
// bits in 1:
// 10000000
```

```csharp
/* 1 << 1
 * shifted skipping the 0th index into the first
 * index, which is the second from the zeroth
 * position.
 */
```

```csharp
Alignments normalNeutral = Alignments.NormalNeutral;
ShowBits((byte)normalNeutral);
// bits in 2:
// 01000000
```

使用位移枚举时，我们可以看到位在本身中是如何移动的。事情很容易理解，尽管从概念上讲，<< 和 >> 的方向可能看起来有点奇怪。重要的是，<< 正在推向更高的值，并忽略小端或大端方向。我们推动的位似乎正在向右移动，尽管箭头 << 指向左侧以移动位。Alignments 的枚举未设置为特定类型。它是一个枚举。当我们将位推过字节范围时会发生什么？

```csharp
/* 1 << 7
 * in a byte there are only 0 to 7 positions
 * the last position for a 8 bit byte.
 */
```

```csharp
Alignments reallyEvil = Alignments.ReallyEvil;
ShowBits((byte)reallyEvil);
// bits in 128:
// 00000001
```

```csharp
/* 1 << 8
 * in a byte there are only 0 to 7 positions
 * past the last bit, we've rolled a byte!
 */
```

```csharp
Alignments unknown = Alignments.Unknown;
ShowBits((byte)unknown);
// bits in 0:
// 00000000
```

枚举中的最后一个 unknown 值使字节溢出，并在将位作为字节打印时显示 0。将相同的 alignments 枚举传递给 ShowBits 会生成一个值为 256 的 int，具有一个超出字节范围的位。





/* 1 << 8
 * in a byte there are only 0 to 7 positions
 * past the last bit, we've rolled a byte!
 */
Alignments.unknown = Alignments.Unknown;
ShowBits((byte)unknown);
// bits in 0:
// 00000000

Debug.Log("use an int?");
ShowBitInt((int)unknown);
// bits in int:256
// 00000001000000000000000000000000

void ShowBitInt(int number)
{
    int bitlen = 32;
    string log = "bits in:" + number + "\n";
    for (int i = 0; i < bitlen; i++)
    {
        int mask = 1 << i;
        if ((number & mask) == mask)
        {
            log += "1";
        }
        else
        {
            log += "0";
        }
    }
    Debug.Log(log);
}

int 是 32 位长，我们仍然可以通过使用位掩码来计算每个位置上的值。通过对每个值进行移位，检查数字中哪个位被置位。

## 8.9.11 我们学到了什么

计算机以一种独特的方式进行数学运算，这与我们习惯的方式不同。用 1 和 0 思考需要重新学习如何进行数学运算。乘法、加法、减法，甚至计数都需要一套完全独特的系统。

这些系统中的一些在数学之外也有影响。将二进制系统用作标志集合或将其用作枚举，可以更好地在单个值中控制大量信息。64 位整数允许存储 64 个唯一的布尔值。

那么，为什么要研究位是如何工作的呢？在经典视频游戏中，最高分通常以某种数字形式存储，65,575 是最大限制。再加一分，分数就会重置为 0，或者说“分数回绕了”。了解数字的局限性将有助于避免错误，或者至少，你会知道在使用某些数字类型时会发生什么。

即使在今天，许多通过蓝牙通信的硬件也使用范围非常有限的数字类型。游戏控制器通常可以使用单个 int 发送模拟摇杆值，并为每个轴掩码位。

无线控制器可能会发送一个 16 位值作为方向。前 5 位用作俯仰角，接下来的 6 位用作偏航角，最后 5 位用作滚转角。颜色也可以使用类似的红蓝绿编码压缩为一个 16 位数字。

了解如何掩码值、移位位以及解码可用数字，可以极大地扩展你的游戏开发，超越 Unity 中内置的控制器和类型。如果你知道位在做什么，像 Arduino 这样的设备可以向你的游戏发送自定义输入。

## 8.10 特性

在使用编辑器时，我们可以添加新的菜单项、窗口和其他有用工具来帮助关卡设计。许多新菜单项是通过 Unity 3D 特定的特性实现的。特性是添加到 C# 语言的另一层，用于增强计算机读取代码的方式。

在某种程度上，特性看起来有点突兀；像预处理器指令一样，它们有自己的一套规则和用途。它们使用方括号 [ ] 来指示其用途和功能。特性允许你的代码读取关于代码的其他信息。当你的代码可以查找函数或类型的其他信息时，就会发生反射。这包括类中的任何字段，以及任何函数或类本身。

在 Unity 3D 中，我们通常使用 [Serializable] 来指示你希望游戏保存的字段或值。例如，你创建了自定义数据结构和其他在编辑器中显示的公共设置；通常，任何形式的老式普通数据（POD）都会自动序列化。但是，在你编写自己的数据时，你需要告诉 Unity 3D 你的新数据类型也必须序列化才能保存。

在许多情况下，你可能习惯于使用结构体或类来存储复杂的不同类型数据集合。这没问题；但是，最好考虑使用类来保存数据，而不是结构体。

这有两个目的：首先，你能更好地处理每个变量的输入和输出数据；其次，你可以在 Unity 3D 中使用类作为变量的巧妙容器，并在检查器面板中对其进行编辑。

### 8.10.1 基本示例

开始时需要添加 using System 指令。这将为我们提供可在编辑器中使用的 [Serializable] 特性。我们的代码将如下开头：

```
[Serializable]
public class DataParameters
{
    public int Players;
    public int MinRange, MaxRange;
}
public DataParameters ParameterData;
```

这为我们提供了一个简单的公共类 DataParameters，我们将向其中添加一些数据字段。公共 int Players 将作为序列化的基本示例。之后是 public DataParameters ParameterData；我们可以在其中保存刚刚在 DataParameters 类中设置的数据。如果没有 [Serializable] 特性，编辑器的检查器面板不会显示任何新信息。

要让 ParameterData 显示出来，我们只需向类添加一个特性，而不是向变量添加。

![](img/c2d973d966e3bd0374c67db0671bafd0_654_0.png)

将 Serializable 特性添加到 DataParameters 类后，类的公共成员将在 Unity 3D 检查器面板的 ParameterData 对象下可见。编辑器中的结果是我们的 DataParameter 信息。

添加 Serializable 特性使类中存储的数据可保存。一旦我们对序列化类中的值进行更改，编辑器就可以将它们与场景一起保存。该特性告诉 Unity 3D 将类视为一块信息，它需要同时将其暴露给检查器面板并与场景一起保存。

System 提供的其他特性也出于不同的原因很有用。

如果我们在嵌套类之外向类中添加一个 int，我们将看到通常在检查器面板中预期看到的内容。

```
public int PlainOldInt;
```

这将在编辑器中显示为 int 值，就像我们之前看到的那样。

![](img/c2d973d966e3bd0374c67db0671bafd0_654_1.png)

但是，我们可以添加一个特性，使其不出现在编辑器中，同时保持变量的公共访问器设置。

```
[NonSerialized]
public int PlainOldInt;
```

添加该特性会神奇地从检查器面板中隐藏该值。这有两个效果：首先，分配给 PlainOldInt 变量的任何值都不会与场景一起保存，其次，该值无法从编辑器中设置。该变量仍然像任何普通的公共 int 一样工作，只是我们无法从编辑器内部操纵它。

为检查器添加序列化特性很方便，但是，为了让游戏具有一些额外功能，启用该数据的序列化以保存到文件是有用的。

```
[Serializable]
class CharacterData
{
    public string Name;
    public int HitPoints;
    public int Defense;
    public int Offense;
}
```

```
class GameData
{
    public CharacterData[] Characters;
    public string Town;
    public int players;
    private int GameID;
}
```

通过向 CharacterData 类添加 [Serializable] 特性，你允许 GameData 保存 Characters 数组。让我们看看这是如何工作的。

```
// make some data
GameData data = new GameData();
data.players = ParameterData.Players;
data.Characters = new CharacterData[data.players];
data.Town = "Someville";
for (int i = 0; i < data.players; i++)
{
    data.Characters[i] = new CharacterData();
    // give the character some random name.
    string[] nameParts = { "La", "Da", "Fa", "Ma" };
    for (int j = 0; j < 2; j++)
    {
        data.Characters[i].Name += nameParts[UnityEngine.Random.Range(0, 4)];
    }
    // populate the rest of the player's data with random values
    int min = ParameterData.MinRange;
    int max = ParameterData.MaxRange;
    data.Characters[i].HitPoints = UnityEngine.Random.Range(min, max);
    data.Characters[i].Defense = UnityEngine.Random.Range(min, max);
    data.Characters[i].Offense = UnityEngine.Random.Range(min, max);
}
```

```
// store the data to file!
string path = Directory.GetCurrentDirectory() + "/Data.json";
string text = JsonUtility.ToJson(data);
Debug.Log(text);
File.WriteAllText(path, text);
```





在片段中，我们创建一组新数据以供保存。在这里，我们创建了一些角色。编辑器 Inspector 面板中的 ParameterData 设置将对正在保存的数据进行修改。

| 玩家 | 5 |
| 最小范围 | 3 |
| 最大范围 | 10 |

这里的数据将转化为要保存在数据中的设置。

```
{
"Characters": [
{
"Name": "FaFa",
"HitPoints": 9,
"Defense": 5,
"Offense": 9
},
{
"Name": "MaFa",
"HitPoints": 8,
"Defense": 9,
"Offense": 8
},
{
"Name": "LaLa",
"HitPoints": 4,
"Defense": 8,
"Offense": 3
},
{
"Name": "MaMa",
"HitPoints": 8,
"Defense": 3,
"Offense": 3
},
{
"Name": "LaDa",
"HitPoints": 7,
"Defense": 9,
"Offense": 7
}
],
"Town": "Someville",
"players": 5
}
```

角色将被保存并写入第 8 章 Unity 项目目录中的 Data.json 文件。首次打开文件时，它将是一长串未中断的文本流。在 Visual Studio 中，您可以将 Json 文件重新格式化为上面所示的内容。如果省略了 [Serializable] 标记，则角色数组将被省略，不会写入正在保存的数据文件。

```
// to read the file back again
GameData ReadData(string dataPath)
{
    string dataText = File.ReadAllText(path);
    return JsonUtility.FromJson<GameData>(dataText);
}
```

```
data = ReadData(path);
```

要读取写入 Data.json 文件的数据，只需在读取回数据文本后使用 JsonUtility.FromJson()。[Serializable] 与将数据写入 Json 的组合是一种有用的组合。通过此方法，可以在会话之间保存游戏数据。

## 8.10.2 自定义特性

自定义特性允许我们准备想要应用到对象上的信息。设置看起来非常简单，但允许我们创建自己的标签。

```
[AttributeUsage(AttributeTargets.All)]
class CustomAttribute : Attribute
{
    public string customString = "A Custom Attribute";
}
```

```
[ClassSomething]
class Something
{
}
```

创建并分配给对象后，我们可以使用反射查找特定特性。

```
// using Reflection, get the custom attributes of the
// Something class.
var memberInfos = typeof(Something).GetCustomAttributes(true);
foreach (var i in memberInfos)
{
    CustomAttribute custom = i as CustomAttribute;
    Debug.Log(custom.customString);
}
// A Custom Attribute
```

GetCustomAttributes() 函数返回应用于类类型的任何标签。我们可以为想要处理的任意数量的类创建对象类别。这为我们提供了一种将某些对象标记为特殊的系统。使特性可用于类或任何其他特定类型的是，特性标签被应用到自定义特性上。在此示例中，提供了 AttributeTargets.All。

## 8.10.3 用于默认值的自定义特性

在 Unity 中为字段设置默认值通常是在预制体中设置，或在 Inspector 中设置值。这些值在运行时难以检索。

```csharp
[AttributeUsage(AttributeTargets.Field)]
class DefaultValue : Attribute
{
    public object Value;
    public string Name;
    public DefaultValue(string name, object value)
    {
        Name = name;
        Value = value;
    }
}
```

特性的另一个示例是为类值保存一个值。特性只能保存直接继承自 object 的值。这意味着 Unity 的大多数特定数据类型（如 Vector3 和 GameObject）无法存储在特性中。特性构造函数仅限于存储简单类型字面量或 POD 类型。

### Character 类

```csharp
class Character
{
    [DefaultValue("Health", 10)]
    public int HP;
    [DefaultValue("Magic", 10)]
    public int MP;
    // excluded from default settings
    public int XP;
    public float Time;
}
```

```csharp
Character character = new Character();
```

```csharp
var fields = typeof(Character).GetFields();
foreach (var f in fields)
{
    DefaultValue d = f.GetCustomAttribute(typeof(DefaultValue)) as DefaultValue;
    if (d != null)
    {
        f.SetValue(character, d.Value);
    }
}
```

```csharp
Debug.Log("character.HP " + character.HP);
// character.HP 10
Debug.Log("character.MP " + character.MP);
// character.MP 10
Debug.Log("character.XP " + character.XP);
// character.XP 0
Debug.Log("character.Time " + character.Time);
// character.Time 0
```

GetFields() 函数由 System.Reflection 提供。Character 类型揭示了类中可用字段的列表。通过简单搜索每个字段，我们可以在标签存在时检查并设置值。

作为人类，阅读像 int AddInts(int a, int b) 这样的函数时，您能够理解它是一个带有两个参数和 int 返回类型的函数。反射使我们能够读取函数的参数、返回类型及其名称。然而，这可能不足以用于操作。

反射允许您的代码基于分配给结构体或类成员的特性做出决策。一旦您的代码能够读取这些特性，您就能够应用逻辑并决定使用哪个函数。如果我们能够向函数或字段分配其他信息，我们就能更好地构思新方法，使代码更智能。

特性在使用前需要准备。自定义特性是一个继承自 System.Attribute 类的类。该类本身也被标记为用于定义自定义特性的特殊类。

## 8.10.4 多个特性

每个自定义特性都应具有特定性。您用来标记字段或函数的特殊指令或提示应针对特定用途。如果需要向类成员添加多个特性，则可以将它们堆叠。

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = true)]
```

添加 AllowMultiple = true 告诉特性，您可以在类成员上堆叠不同的特性。此外，我们还可以向此特性添加 Inherited = true 选项。这个类告诉任何检查此特性的内容，任何继承该成员的子类也将拥有相应的特性。

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = true)]
class SpecialAttribute : Attribute
{
}
```

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = false)]
class SuperficialAttribute : Attribute
{
}
```

```
[Special, Superficial]
class BaseThing
{
    SuperficialAttribute.SuperficialAttribute()
}
```

```
class SuperThing : BaseThing
{
}
```

在使用中，上述 BaseThing 类同时标记了 Special 和 Superficial 特性。表面特性的 Inherited = false。这意味着从 BaseThing 继承的 SuperThing 不会拥有表面特性。

```
Debug.Log("BaseThing's Attributes:");
var attribs = typeof(BaseThing).GetCustomAttributes(true);
foreach (var attrib in attribs)
{
    Debug.Log(attrib);
}
```

```
// BaseThing's Attributes:
// Attributes+SpecialAttribute
// Attributes+SuperficialAttribute
```

记录 BaseThing 上的自定义特性会揭示 Special 和 Superficial 特性。SuperThing 只有 Special 特性。

```
Debug.Log("SuperThing's Attributes:");
var attribs = typeof(SuperThing).GetCustomAttributes(true);
foreach (var attrib in attribs)
{
    Debug.Log(attrib);
}
```

```
// SuperThing's Attributes:
// Attributes+SpecialAttribute
```

特性也应用到 BaseThing 上，形式为 [Special, Superficial]，其中名称的 Attribute 部分已被省略。Attribute 类的一个简单特性允许修剪特性名称的末尾。您仍然可以使用 SpecialAttribute，但 C# 允许使用名称中显而易见的部分单独使用。

为了简化，我们可以检查特性的类型并在找到时将其强制转换。强制转换后，我们可以提取预期信息并加以利用。在此示例中，我们只是查看简单的强制转换来查找特性。找到特性后，我们既拥有特性的信息，也拥有特性关联的类成员。

## 8.10.5 将特性付诸实践

为了使特性有用，我们可以创建不依赖于活动 Update() 函数的特殊类。MonoBehaviour 基类使它们更加可控。为了使这些类可控，我们使用一个 MonoBehaviour 类来检查并为更简单的类启动协程。

```
[AttributeUsage(AttributeTargets.Method |
AttributeTargets.Event |
AttributeTargets.Delegate,
AllowMultiple = true,
Inherited = true)]
class UpdateAttribute : Attribute
{
    public float Delay;
    public UpdateAttribute(float delay)
    {
        Delay = delay;
    }
}





此属性名为 UpdateAttribute，它具有一个 Delay 浮点数值。在简单的类中，我们可以使用它来标记以特定频率更新的函数。

```
class HasUpdates
{
    // updates every half a second
    [Update(0.5f)]
    public void RequiresUpdateOften()
    {
        Debug.Log("Got Updated");
    }
    // updates every three seconds
    [Update(3f)]
    public void AlsoRequiresUpdateSlowly()
    {
        Debug.Log("Also Got Updated");
    }

    // doesn't get updated.
    public void DontUpdate()
    {
        Debug.Log("Exclude me.");
    }
}
```

名为 HasUpdates 的简单类包含两个带标记的函数和一个未标记的函数。第一个函数的频率为 0.5f，即每半秒更新一次。第二个函数具有 Update(3f)，表示每三秒更新一次。作为起点，当函数实际被调用时，我们只需打印出 "Got Updated" 或 "Also Got Updated"。

```
// this class has methods
// that need updating.
HasUpdates needsUpdates = new HasUpdates();

// now we know what method has the attribute
// in the class type
var updateMethods = from m in needsUpdates.GetType().GetMethods()
                    where m.GetCustomAttributes<UpdateAttribute>() is UpdateAttribute
                    select m;
```

首先，我们将创建该类的实例。只要能找到引用该对象的变量，实例可以位于任何地方。之后，我们需要基于对象类型获取一个方法列表。这包含方法名称，如果方法具有 UpdateAttribute，则我们将从 LINQ 语句中将其添加到 updateMethods 中。

```
/* hold onto the coroutines incase
 * we want to kill them later.
 */
List<IEnumerator> routinelist = new List<IEnumerator>();

// has methods with update attribute
foreach (var method in updateMethods)
{
    /* inner function for each
    * method with custom attribute
    * inner function can pretty much
    * appear anywhere.
    */
    IEnumerator updater()
    {
        while (true)
        {
            UpdateAttribute upa = method.GetCustomAttribute<UpdateAttribute>() as UpdateAttribute;
            method.Invoke(needsUpdates, new object[]{ });
            yield return new WaitForSeconds(upa.Delay);
        }
    }
    routinelist.Add(updater());
}
```

LINQ 语句筛选并选出带标记的方法后，会为每个方法创建一个新的协程。updater() 内部函数出现在 foreach 循环内部。这意味着对于类中的每个 updateMethod 实例，我们都会创建一个新的 IEnumerator 函数。List<IEnumerator> 在每个函数填充方法信息数据后存储每个函数。要查找 Delay 值，我们使用 method.GetCustomAttribute() 函数来获取方法所标记的属性中的延迟值。然后，我们将该值添加到 updater() 函数中 while 循环的 yield return WaitForSeconds 函数中。设置完成后，Updater() 会被添加到 routineList 中。

```
foreach (IEnumerator e in routineList)
{
    StartCoroutine(e);
}
```

完成 updateMethods foreach 循环后，我们会遍历 routineList 中添加的任何项目并启动协程。结果是在 Unity 控制台窗口中出现 "Got Updated" 和 "Also Got Updated"。每秒两次我们会得到 "Got GotUpdated"，每三秒我们会得到 "Also Got Got Update"，如预期。通过存储 routineList，我们还可以遍历列表并停止协程。这使得系统更加健壮。通过保留协程，如果需要，我们可以再次启动它们。在切换场景或暂停游戏等情况下，这可能很有用。

## 8.10.6 属性标志

属性可以应用于类、函数和变量。我们还应考虑跟踪属性应应用于什么，限制属性的使用位置，以防止将属性应用于你不希望分配特定属性的对象。

在声明新属性类时，我们有几个可应用的选项。

```
[AttributeUsage(AttributeTargets.Method |
 AttributeTargets.Event |
 AttributeTargets.Delegate,
 AllowMultiple = true,
 Inherited = true)]
```

可以使用按位运算符 | 添加多个标志来添加其他 AttributeTargets。此类标志在第 8.9 节中已介绍。

```
[Flags]
public enum AttributeTargets
{
    Assembly = 1,
    Module = 2,
    Class = 4,
    Struct = 8,
    Enum = 16,
    Constructor = 32,
    Method = 64,
    Property = 128,
    Field = 256,
    Event = 512,
    Interface = 1024,
    Parameter = 2048,
    Delegate = 4096,
    ReturnValue = 8192,
    GenericParameter = 16384,
    All = 32767
}
```

这将选项更改为同时包含函数和变量。正如我们在第 8.9.3 节中刚刚看到的按位运算符 |，我们知道 AttributeTargets 枚举是为按位检查设置的。

## 8.10.7 我们学到了什么

使用自定义属性，我们可以简化许多任务。带有时间延迟的 Update 属性 [UpdateAttribute (3.0f)] 有助于函数按自己的节奏更新。并非所有函数都需要在每帧开始时更新。

每个怪物可以在不同的时间值下更新其行为的不同部分。更聪明、更快的怪物可以比更新间隔有较长延迟的更慢、更笨的怪物更新得更频繁。

如果复活一个角色，各种属性可能需要重置为默认值。如果每个不同的角色都有一组不同的属性，记账可能会变得更加困难。[DefaultAttribute(int restoredAmount)] 属性将使记账自动化。只需获取所有需要恢复的字段，并将它们恢复到指示的恢复量即可。

自定义属性提供了一个易于阅读的系统，用于将重要信息附加到函数或变量。

## 8.11 位运算数学

位的奇怪之处在于，它们是使用与我们在常规数学课上学到的不同系统运作的数字。如果你想将 10 变为 -10，你可能会通常想到只需将 10 乘以 -1。然而，在计算机的二进制世界中，常用的技巧行不通。

记住当我们在二进制范围的极限值上加 1 时会发生什么。对于 4 位数的一个半字节（nibble），那将是 1111 或 15。然而，我们所看的半字节是无符号的，或者说四位数字都用于计数。如果我们使用有符号半字节，或者也许是 snibble，我们的限制将是 -8 或 7，即 1000 或 0111。也许我们谈论的是可以计数到 15 的半字节或无符号半字节。无论如何，C# 中不存在 nibbles、snibbles 和 unibbles，所以我们继续往下看。

关于二进制数字的一个有趣事实是，它们是从 0 到某个限制的范围。我们通常以十六进制观察这些值。在为网页制作颜色时，你经常会遇到这个术语。

在十进制中，我们从 0 开始到 9。要计数到 10，我们添加另一位数字来填充十位。当我们超过 99 时，我们添加另一位数字表示百位，以此类推。当计算机计数时，它们使用 16，即一个半字节；我们又回到了这一点。要表示每个十六进制数，我们使用几个字母来填充额外的数字。

要像计算机一样计数，我们使用序列 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, a, b, c, d, e, f，然后才进入另一位数字。对于计算机从 0 计数到 255，它使用八个二进制位，但如果我们使用两个半字节，我们可以用两个数字表示它。这是两个半字节，而不是一个半字节，或者一个字节。字节是计算机内存中特定数量的位。这可以告诉计算机存储十进制的 1，它实际上认为是十六进制的 "0x01"。在计算机使用十六进制 ff 的地方，我们看到十进制的 255。

```csharp
byte ff = 0xff;
Debug.Log("sff: " + ff);
// ff: 255
```

上述代码将 "ff: 255" 打印到 Unity 的 Console 面板中。这里的前缀 0x 告知 C# 我们正在表示一个字节，后跟两个十六进制数字。这种语法用于避免类似 "byte b = 11111111;" 的情况。如果我们想使用有符号字节或 sbyte，我们可以用以下方式表示负数。

```csharp
sbyte sff = -0x80;
Debug.Log("sff: " + sff);
// sff: -128
```

这显示十六进制的 -0x80 是十进制的 -128。如果我们尝试分配超出 sbyte 范围的值，我们会收到一个错误，提醒我们不能将 255 分配给 sbyte。但是，在有效分配后，任何事情都可能发生。

```csharp
sff--;
Debug.Log("sff--: " + sff);
// sff--: 127
```

如果我们从 -0x80 将 sff 减 1，我们会在 Unity 的 Console 面板中得到 127，而不是 -129。同样，即使我们使用不同的表示法，数字也会回绕。表示法的差异没有改变数据存储或计算的本质。不出所料，int 类型具有更大的范围。





int hexMax = 0x7fffffff;
Debug.Log("max in hex:" + hexMax);
// max in hex:2147483647
```

```
int intMax = int.MaxValue;
Debug.Log("max from int:" + intMax);
// max from int:2147483647
```

int 类型长度为 8 个 nibble。或者更确切地说，是 8 个十六进制数字长。其最大值为 0x7fffffff。最大值也存储在 int.MaxValue 访问器中。较小的值，例如 0xff 可以放入 int 中，因此使用较少十六进制数字的赋值是完全有效的。

## 8.11.1 补码一元运算符 ~

一元运算符 ~（称为波浪号）作用于 int 值，如果你使用 byte b = 0x01;，那么 ~b; C# 会在执行操作之前自动将 byte 上转型为 int。一般来说，int 类型是 C# 中使用的不同整数类型中更通用的一种。它仅长 8 个 nibble，即 4 个字节。除了使用 ~ 运算符的类型转换影响之外，这个运算符还有一个有趣的技巧。如果我们有 0001，将 ~ 运算符应用于这个 nibble 会得到 1110。这种补码用于许多不同的事情，包括加法。

要使用二进制操作将 int 从 10 改为 -10，我们使用一种称为补码的方法。如果我们想使用乘法，可以走那条路；然而，通过使用位运算，我们可以加快过程。从一个值开始，比如说 int -1，它看起来就像二进制的 32 个 1。

```csharp
int negOne = -1;
ShowBits(negOne);
// bits in int:-1
// 11111111111111111111111111111111
```

使用像 10 这样稍微有趣一点的数字，其十六进制为 0x0a，即 0101 后面跟着一堆 0。

```csharp
int ten = 0x0a;
ShowBits(ten);
// bits in int:10
// 01010000000000000000000000000000
```

我们可以使用补码位运算符 ~ 来翻转位。因此，如果我们查看 ~ 之后的重要值，会看到以下内容：

```csharp
int nTen = ~ten;
ShowBits(nTen);
// bits in int:-11
// 10101111111111111111111111111111
```

因此，要得到正确的值，请在 ~n 上加 1 并将其赋给 p。

```csharp
int nTenOne = ~ten + 1;
ShowBits(nTenOne);
// bits in int:-10
// 01101111111111111111111111111111
```

在非常简单的形式中，而不是 `int a = 100; a = a + -1;`，我们可以改用以下内容：

```csharp
int complement = 100;
complement = ~complement + 1;
ShowBits(complement);
// bits in int = 100
// 00110010111111111111111111111111
```

并且我们得到的结果与在该值上使用 `int p = -n;` 相同。那么为什么要这样做呢？简而言之，位运算速度快。因为位运算速度快，我们经常在一些 C++ 项目的优化代码中看到它们。语法看起来不寻常，确实如此。通过在这里看到它，你将有更好的机会阅读其他领域程序员编写的代码。

## 8.11.2 位加法和减法

计算机的 CPU 中没有内置 + 和 – 电路。它是这些位运算符的集合。正因如此，理解当你执行类似 7 + 3 这样简单的操作时实际发生了什么，是一个有趣的练习。

再次查看 nibble，十进制 7 表示为 1110，3 为 1100；将它们相加会使位看起来像 1010 或 10。没有直接的过程可以在一次操作中将 0111 和 0011 相加。要相加，我们需要将位从一个数字移动到另一个数字。

```csharp
int a = 7;
int b = 3;
int c = a & b;
int r = a ^ b;
while (c != 0)
{
    int s = c << 1;
    c = r & s;
    r = r ^ s;
}
Debug.Log(r);
```

当 while (c != 0) 时，我们完成了从进位 c 获取所有位并将其添加到结果 r 的过程。将代码逐行分解，显示了位及其十进制值发生了什么。我们只需要观察三行重要代码。第一行 int s = c << 1; 是为了清晰起见的临时存储。

循环首先查找所有匹配的数字。这个循环会告诉我们哪些数字需要进位。进位的数字是两个数字中都出现 1 的位置。因此，a & b 显示两个数字中都出现 1 的位置，我们得到 0111 & 0011 = 0011。之后，我们需要找到数字不匹配的位置，即 0111 ^ 0011 = 0100。

```csharp
int c = a & b;
//a 1100 0000
//b &1100 0000
// ==100 0000
```

```csharp
int r = a ^ b;
//a 1100 0000
//b ^1100 0000
// ==010 0000
```

在开始相加数字的第一行中，我们从一个移位的数字开始。

int s = c << 1;
//[ s = 0110 0000 << 1 ]

我们将数字移动一位，并找到下一个需要进位的数字。

c = r & s;
//[ r   0010 0000   ]
//[ s & 0110 0000   ]
//[ c = 0010 0000   ]

移位数字并找到需要进位的数字后，我们需要将 r 重新赋值为下一个要进位的数字。

r = r ^ s;
//[ r   0010 0000   ]
//[ s ^ 0110 0000   ]
//[ r = 0101 0000   ]

我们将进位数字的数量减少了 1。但是，我们仍然有一个数字需要合并，因此返回循环开头。

int s = c << 1;
//[ s = 0001 0000 << 1 ] -> actual direction

我们有一个来自上一循环的进位数字，需要将其合并回结果中。但是，我们需要检查是否有重叠的数字，以确定是否需要再次执行循环。

c = r & s;
//[ r   0100 0000   ]
//[ s & 0001 0000   ]
//[ c = 0000 0000   ](c == 0)

这里我们看到 0010 & 1000 没有重叠的数字。因此，我们可以合并到最终结果。

r = r ^ s;
//[ r   0100 0000   ]
//[ s ^ 0001 0000   ]
//[ r = 0101 0000   ](final result)

现在我们的结果是 0100 和 0001 的正确合并，即 0101 或十进制 10。在计算机的 CPU 中，有一个称为加法器的电路部分执行相同的操作。当计算机每秒运行数十亿次操作时，此操作会非常快。但是，如果你需要执行此操作一亿次，那么你会看到此操作与可能更复杂的操作之间的性能差异。

要将上述代码转换为函数，我们将使用以下内容：

```csharp
int BitwiseAdd(int a, int b)
{
    int c = a & b;
    int r = a ^ b;
    while (c != 0)
    {
        int s = c << 1; //shift digits to add
        c = r & s; //find overlapping digits
        r = r ^ s; //merge digits that don't overlap
    }
    return r;
}
```

减法是加上一个负数。要得到负数，我们使用之前的补码。因此，在以下情况下

```csharp
int a = 7;
int b = 3;
int c = BitwiseSub(a, b);
```

减法涉及使用补码将 b 翻转为负数，然后将它们相加。要使用此功能，我们可以简单地重复使用 BitwiseAdd() 函数几次。第一次基本上是补码，不使用 + 1 来获取 b 的负数版本，然后我们再次使用 BitwiseAdd() 来获取结果。

```csharp
int BitwiseSub(int a, int b)
{
    b = BitwiseAdd(~b, 1);
    return BitwiseAdd(a, b);
}
```

## 8.11.3 位乘法

位移运算符可用于乘以 2：4 << 1 = 8 或 0100 << 1 = 1000；在查找特定值的一半或两倍时，这非常方便。但是，在乘法中，我们需要做类似加法的事情。我们需要找出可以乘以 2 的次数，然后对于奇数，加上最后一个数字。因此，在 7 * 3 的情况下，我们使用 (7 * 2) + 7；可以执行此操作的代码如下所示。

```csharp
int BitwiseMultiplication(int a, int b)
{
    int r = 0;
    while (b != 0)
    {
        if ((b & 1) != 0)
        {
            r = BitwiseAdd(r, a);
        }
        a = a << 1;
        if (b == 0)
        {
            r = a;
            break;
        }
        b = b >> 1;
    }
    return r;
}
```

上述代码在 b 中找到的每个 2 的倍数都将 a << 1。每次 b 移位 >> 1 时，它都会向 0 移动。当我们使用 (b & 1) != 0 检查 b 是否为奇数时，我们将 int a 在再次移位之前的值添加到 int r。当我们完成移位（因此乘以 2）后，while 循环退出，我们就完成了。
除法可以简化为 b 可以从 a 中减去的次数。

```csharp
int BitwiseDiv(int a, int b)
{
    int divideStart = a;
    int timesDivided = 1;
    while (true)
    {
        divideStart = BitwiseSub(divideStart, b);
        if (divideStart <= 0)
        break;
        timesDivided = BitwiseAdd(timesDivided, 1);
    }
    return timesDivided;
}
```

上述代码是使用我们的 BitwiseAdd() 和 BitwiseSub() 函数的整数除法解决方案的一个非常简单版本。乘法也可以是将 a 加 b 次的简单加法。虽然不如乘法函数中使用的系统高效，但除法系统是最基本的位运算符如何用于执行日常数学函数的一个非常初级的示例。整数的问题在于不允许任何分数，因此除法会得到错误的值，除非 a 能被 b 整除。

## 8.11.4 位运算技巧

现在我们对位在更基本层面上的工作原理有了了解，可以利用它们来执行快速操作。与其使用 n % 2 == 0 检查 int 是奇数还是偶数，我们可以



使用更快的 n & 1 == 1 来检查奇数。我们可以使用一位来判断一个数是否为负数；if (someNumber & (1<<31)) != 0，那么就是负数。这检查最后一位，它位于 1<<31，并查看它是 1 还是 0。如果是 1，则是负数；否则是正数。

这些技巧不一定都比使用更常规的数学函数更快。我们可以检查 1<<31 位。但也许直接检查 someNumber > 0 来判断是否为正数更简单。不过，了解位的工作原理很有趣。

如果你需要知道两个值是否都是负数、都是正数，或者符号不同，则可以使用以下方法检查：

```csharp
int a = 20;
int b = 1;
bool same = ((a ^ b) > 0);
Debug.Log(same);
```

如果 a 和 b 都是正数，则 same 为 true；否则如果 a 和 b 符号不同，则 same 为 false。此条件仅在位 1 保存正负号时有效。像这样的简单技巧可以用于各种情况。

以下函数将通过打印每一位来帮助上述示例。

```csharp
string BitsToString(int number, int digits)
{
    char[] binary = new char[digits];
    int digit = digits - 1;
    int place = 0;
    while (place < digits)
    {
        int d = number & (1 << place);
        if (d != 0)
        {
            binary[digit] = '1';
        }
        else
        {
            binary[digit] = '0';
        }
        digit--;
        place++;
    }
    return new string(binary);
}
```

```csharp
Debug.Log(BitsToString(42, 8));
// 00101010
```

上述代码使用 int d，它用于检查给定数字中特定位置是 1 还是 0。while 循环的每次迭代都会递增 place 并递减我们正在查看的 digit。如果 d 为 0，则向 char[] 数组添加 0；否则添加 1。使用上述代码，我们可以查看 int 的前 4 位或全部 32 位。

## 8.11.5 我们学到了什么

这些教程涉及相当底层的概念。为这些概念寻找实际的游戏玩法应用可能并不明显。然而，这些概念确实为理解 C# 提供了重要基础。

能够创建复杂算法意味着能够创建更复杂、更有趣的游戏玩法场景。添加各种逻辑参数并以创造性的方式使用它们，意味着提供更有趣的谜题。

在游戏之外，其中许多谜题也有助于数据处理。现代游戏需要许多不同的任务，从收集和分析用户数据到对数据库进行排序以构建排行榜。

## 8.12 架构与组织

迄今为止，本书主要关注编写单个类或将一个类继承到另一个类。这对于学习语言机制没问题，但对构建大型项目帮助不大。花点时间，退后一步，思考所有类如何组合在一起构建整个项目。这需要完全不同的思维方式。

在为游戏构建结构时，按任务保持 C# 文件分开很重要。将任务分离到不同文件中，可以更轻松地根据需要添加或合并任务。保持的分离越多，工程师团队合作时就越不需要频繁合并文件。

如果每个类的范围仅限于几个相关任务，你也会减少需要查找的修复错误的位置。这在使用调试器时也有帮助；如果文件不长且范围有限，你可以在较小的文件中找到问题并修复它。

独自工作时，很容易对代码库拥有所有权。你知道所有东西在哪里，并且更清楚它在做什么。然而，在团队合作中，每个人都需要专注于代码库中较小、更专业的部分。当你能专注于特定任务时，你就能更好地限制范围并构建更精心设计的类。

一旦每个任务都有自己的文件，在你工作时就不太可能有太多人需要触碰该文件。这减少了使用 Git 等版本控制系统时需要合并的次数。如果单个 C# 脚本文件涵盖许多不同的操作，那么越来越多的人需要对该文件进行更改。当你检入文件时，如果合并操作不正确，将你的更改与许多其他更改合并可能会造成问题。

以构建复杂游戏为目标来处理项目需要大量思考；幸运的是，如果你编写的函数几乎没有或没有副作用，那么你就能更轻松地将类和函数重新排列并分离到不同的文件中。

以下工作可见于第 8 章 Unity 项目的 Assets 中的 GameCo 目录。

### 8.12.1 规划结构：命名空间和目录

即使是最小的项目也可能发展成一项庞大的工程。在编程方面，几乎不存在过度组织一说。当编程组织良好时，阅读和编写也会变得容易得多。你的特定任务会变得精确，有时也会更简单。

在 Assets 根目录下应该有一个用于游戏公司或游戏标题的目录。这作为项目中最通用文件夹和类的容器。我们稍后将回到应该将哪些类放在此命名空间中。

![](img/c2d973d966e3bd0374c67db0671bafd0_671_0.png)

如果你只打算制作一款游戏，那么特定于游戏的命名空间可能不是必须的，但我相信你的愿景比这更宏大。在广泛的命名空间之后，应该考虑为你的游戏创建一个稍微具体的命名空间。因此，我们可能会看到 AwesomeGameCo.ZombieGame，它将包含特别适用于僵尸游戏的类。

目录和命名空间应该匹配。在游戏中运行的脚本应该位于你的游戏脚本 ZombieGame 中。GameCo.ZombieGame 命名空间应实现游戏行为。这可以进一步细分为 GameCo.ZombieGame.Player 或 GameCo.ZombieGame.Monster，以进一步隔离和封装特定功能。

命名空间和以下目录结构的目的是划分游戏中的不同任务。为玩家、环境、效果、怪物和武器设置命名空间将确保专注和专业化。

有助于调试任务的工具可以放入 GameCo.Utilities。重复的函数和方法可以移动到较低级别的基类函数中，以便继承层次结构中更高层的实现可以实现它们。

![](img/c2d973d966e3bd0374c67db0671bafd0_672_0.png)

在 ZombieGame 目录中，有用于 ZombieGame.ZombiePlayer 对象实现的 BasePlayer。专业化还划分了需要检入 Git 的文件数量。通过分离类，工程师还可以相对独立于其他错误来查找和修复错误。

### 8.12.2 分而治之

当需要使用不同的接口类扩展特定类时，partial 类就派上用场了。考虑类似拾取物品的东西。IComparer 和 IEnumerable 等各种接口类允许 LINQ 比较场景或玩家背包中的物品。

![](img/c2d973d966e3bd0374c67db0671bafd0_672_1.png)

在类中使用 partial 允许你将单个文件拆分为多个命名适当的文件。这确保接口中的错误被限制在特定文件中。文件命名也充当划分工作的系统。

你可能已经注意到 MonoBehaviour 使用了一种在美式英语中不常见的拼写。如果这让你困扰，可以通过为自己的游戏公司创建起始命名空间来轻松修复。这里我们可以创建一个将 MonoBehaviour 重命名为 Behavior 的简单示例。

```csharp
using UnityEngine;
namespace GameCo
{
    public class Behavior : MonoBehaviour
    {
    }
}
```

### 8.12.3 重构

当你决定需要更改类或类型名称时，一旦该名称传播到许多不同的文件中，更改工作就会成倍增加。搜索特定名称出现的每个位置并不总是那么容易。

```csharp
namespace GameCo.ZombieGame
{
    public class Damage
    {
        public DamageInfo Info;
    }

    public class DamageInfo
    {
        public DamageTypes DamageType;
        public int DamageAmount;
    }

    public enum DamageTypes
    {
        Projectile = 0,
        Poison = 1,
        Fire = 2,
        Explosive = 4,
        Cutting = 8,
        Dimensional = 16,
        Freezing = 32,
        Crushing = 64,
        Falling = 128
    }
}
```

查找和替换可能会在 DamageType 和 DamageInfo 中找到类似 Damage 的内容。这意味着需要检查每个实例并决定是否更改。只要名称只出现在几个地方，这可能还不算太糟。如果这个词更常见，那么你可能会面临几十个实例，这很容易导致创建错误。





![](img/c2d973d966e3bd0374c67db0671bafd0_674_0.png)

Visual Studio 以及许多其他 IDE 中的重命名工具旨在帮助完成此过程。重命名工具能够感知名称的使用位置及其出现的位置。此外，在更改名称时，还会指出冲突。

```
public class Damage
{
    public Damage Info;
}
```

```
public class Damage
{
    public DamageTypes DamageType;
    public int DamageAmount;
}
```

重命名工具可帮助重新定义整个项目中的标识符。避免与已使用的名称冲突非常重要。如果忽略冲突，Visual Studio 将不再记住类是如何分离的。该工具还能感知命名空间，不会更改另一个具有相同标识符的命名空间中的标识符。

## 8.12.4 我们学到了什么

为游戏创建和使用结构需要大量经验和实践。在开始编写游戏代码之前，很难对结构做出最终决定。通过创建命名空间并在每个命名空间中编写小型类，你也为自己提供了一种更轻松的方式，将文件重新组织到新的命名空间和新目录中。

即使在事物确立之后，进行广泛更改也不那么困难。进行这些更改的最佳方法之一是保持类别和类型清晰分离。确保类之间的交叉仅限于特定函数是困难的，但同样重要。

每个类运行所需依赖的另一个类越少，一个对象导致错误级联的机会就越小。如果每个函数都可以独立运行，那么你就有更好的机会防止错误。如果一个类可以分解为许多不同的部分，那么将工作分配给不同团队成员就更容易。

通过将功能分配给不同的人，你也做出了使设计更清晰的决策。如果设计仍未确定以便为给定项目制定明确任务，那么在编写任何代码之前花更多时间思考你正在构建的内容可能是个好主意。

## 8.13 设计模式

除非研究过一种称为设计模式的东西，否则我们无法感觉自己已经学会了与程序员说同一种语言。计算机程序员一次又一次地解决相同的问题，因此，针对类似问题发现并共享一些常见解决方案也不足为奇。

这些反复出现问题的解决方案被称为设计模式。在悠久的编程历史中，许多复杂问题都使用已知模式来解决。问题越常见，就越有可能已经存在已知模式。这些解决方案是根据问题的解决方式来描述的。

设计模式是可重用的解决方案。当模式可重用且被证明有效时，它们就会成为既定模式。它们也足够通用，可以修改以适应你需要的情况。

通常，这些模式经过充分测试，并针对解决问题所需的最小、最快代码进行了优化。当被正确理解和应用时，模式通常可以防止边缘情况逃脱解决方案。如果一种模式经得起时间的考验，它就会成为既定模式并被依赖。

学习模式意味着你可以积累作为程序员的词汇量和整体能力。存在大量既定的设计模式。设计模式列表非常广泛，该主题涉及许多超出本书范围的事项。然而，我们仍可以讨论设计模式重要的主要原因。

计算机中有三类设计模式：创建型、结构型和行为型。第一次编写软件时，你会遇到一些任务，觉得它们都是新的。事实上，它们是你之前每个人都不得不解决过多次的相同问题。

### 8.13.1.1 创建型设计模式

创建型设计模式之所以命名，是因为它们与对象的创建和后续使用有关。这些系统在游戏中常用于实例化新的生物和物品。当你启动游戏时，最好是启动一个游戏并引用启动的那个游戏。其他模式对于创建各种相似对象很有用。

创建型设计模式代表了使用一致系统从类中创建和设置任何对象的理想。要列举一些常见的创建型设计模式，我们可以从工厂、原型、单例和生成器开始。

### 8.13.1.1.1 单例模式

单例模式是一种创建型模式，它将实例化对象的数量限制为一个实例。如果出现诸如“我想确保只有一个对象实例”之类的问题，那么你可能会在互联网上搜索有人如何解决这个特定问题。经过几次搜索后，你会遇到“单例模式”，它确保只创建一个对象实例。

第一次请求对象时，例如 `CommandCenter myCommander = CommandCenter.Commander:`，你可以使用访问器来创建并返回指挥官。如果指挥官已经创建，那么你可以直接传递他，而不创建新的。

单例模式有助于确保游戏只有一个游戏状态控制器。如果你想跟踪玩家在菜单中和进入游戏过程中的导航，最好是有一个单一类指导游戏的其余部分通过一个类来启动、停止和发布结果。

我们不简单地使用大量静态字段和函数的原因，更多是出于内存方面的影响。如果一切都是静态的，那么它们永远不会从内存中清除。如果你正在管理大量数据，那么存储它们的静态字段永远不会被释放，你的游戏内存会膨胀并占用游戏其余部分剩下的所有空间。

与“单例模式”一样，许多不同的模式都有特定的角色和描述。“工厂模式”使用一个类，其唯一目的是实例化和创建对象。这很像糖果工厂生产各种糖果。“生成器模式”类似于“工厂模式”，但需要另一个称为导演的类来控制其活动。“原型模式”是工厂模式的另一种变体，但它是从类的预先存在的副本复制来创建新对象。

### 8.13.2 结构型设计模式

结构型设计模式有助于整合数据和函数在类中如何组织和排列。在此类别中，我们有装饰器、外观、享元、适配器和代理。其中，装饰器模式在游戏中经常出现。

在将对象实例化到场景中时使用装饰器模式。我们在 Unity 3D 中广泛使用此模式。你附加到 gameObject 上的每个组件，都在用新行为装饰它。你看，你一直在使用设计模式，却浑然不觉。

当你为创建僵尸或吸血鬼创建模板时，你正在创建一个系统，用适当的组件装饰 gameObject。通过将移动、护甲、攻击模式和其他行为分离到不同的组件中，你为自己提供了更多自由来创建带有不同装饰的新对象。

给 Plymouth Fury 添加一个吸血组件，你就拥有了一辆 1980 年代的电影车。给烤面包机添加一个说话组件，你就拥有了一个发生在太空中的英国情景喜剧。各种组件允许出现意外且有时很有趣的结果。

### 8.13.3 行为型设计模式

行为型设计模式关注系统中对象之间的通信。一些行为模式包括迭代器、中介者、观察者和访问者。在本节中，我们将仔细研究迭代器和观察者模式。

观察者模式是一种常见的行为设计系统。将其与单例结合，你就拥有了一个游戏状态管理器。将其与角色结合，你就拥有了一个关卡 Boss。观察者模式意味着一个单一类协调许多子类的行为。

子类实际上是观察者；它们观察一个中心类以查看游戏中的变化。基于游戏中的事件，条件会发生变化，它们都会改变自己的行为，或者更确切地说，它们观察状态变化并相应地做出反应。

构建游戏时，确保数据不在不必要的地方重复通常是个好主意。如果每个子类都记录了玩家的健康值，那么你就在冗余数据上浪费空间。玩家的健康值只应位于玩家对象中。

当满足新条件时，可以引发一个事件来告知游戏状态玩家的健康值较低。当引发此事件时，任何观察此变化的人都应收到通知。然后，观察对象可以冲进来击败玩家。

### 8.13.4 我们学到了什么

不幸的是，本书没有再多出几百页来深入探讨不同的设计模式。每种模式不仅有优点，还有一些有趣的缺点。单例模式非常适合集中管理所有对象。这里的主要问题是，一旦单例管理许多不同的事物，它往往会变得非常庞大。

没有完美的答案说明任何情况都应该使用哪种模式。最终，最终实现通常是几种不同模式的混合。过于坚持任何单一模式只会减慢整体开发时间并限制游戏的功能。

最终产品应该是对玩家有趣的东西。即使代码在某些地方有点笨拙，你的玩家也不会阅读你的代码。只要代码运行快速、可靠且易于阅读，你就走在正确的轨道上。

## 8.14 继续独立学习





与许多游戏和软件行业的老手交谈后，我意识到工作后剩下的时间以及专门用于远离键盘生活的时间很重要。当刚接触任何新主题时，自然会想要将大部分生命奉献给学习更多知识并变得更好。然而，当这成为你生活的大部分并损害你的健康时，是时候收一收了。

只有经历过后，人们才能清楚地看出过度热忱的投入是一个错误。当然，走到那个地步才能获得必要的经验，看清问题出在哪里。这真是一个可怕的两难困境。因此，我只想最后提醒你一声，不要让电脑占据你的生活。

就我个人而言，我意识到自己不像以前那样经常画画了。我更珍惜周末，也在学习更广泛的事物，努力不过分专注于单一主题。这是在意识到将毕生精力投入单一项目很容易导致灾难之后得出的结论。虽然我并没有因为过度专注而让宏大计划夭折，但我看到朋友和同事因缺乏工作之外的生活而出现家庭问题和个人困扰。

任何事情都可能发生，一个项目可能在见天日之前就被取消。最终结果可能是数月，甚至更糟的是数年，投入到一个注定失败的事业中。没有什么比从一个巨大的项目中一无所获地离开更糟糕的了。

游戏行业充满不确定性，充斥着政治和动荡。你懂得越多，就越容易保持与时俱进。你掌握的技能越多，机会就越广阔。最终，一旦你积累了足够的技能，就该着手开发对你更有意义的个人项目了。

![](img/c2d973d966e3bd0374c67db0671bafd0_678_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

### 9 我们未能涵盖的内容

使用 C# 编写代码意味着可以为多个平台开发软件。这包括 Arduino 等嵌入式系统。尽管 Arduino 用的 C# 仅限于较旧版本的 .NET，因此也仅限于较旧的 C# 功能，但许多基本的 C# 功能仍然可用。你可以构建软件来驱动价格低廉的小型处理器，用于构建机器人或联网传感器。

你还可以为 Windows Store、Linux 和 OSX 构建独立软件应用程序。你可以使用 Xamarin 和 Visual Studio 同时为 Android 和 iOS 构建应用。你可以编写不一定是游戏的独立应用程序。C# 已达到的领域远远超出了本书的范围。

使用 C# 编写汇编语言等非常有趣的内容也是可能的。

### 9.1 extern 关键字

我们可以在 Visual Studio 中检查一个简单的动态链接库 (DLL) 项目。包含的项目还可以为 OSX 和 Linux 构建外部库。UnityEngine 是一个 DLL。DLL 是预构建的二进制文件，包含本书中涵盖的任何一种结构。

在 Visual Studio 中打开 MyUnityLibrary.sln。到目前为止，BookContents 仓库中的大多数项目都是由 Unity 创建的。这个 Visual Studio 项目是在 Visual Studio 中从 DLL 模板创建的。

```
using System;
public static class MyUnityLibrary
{
    public static string MyString()
    {
        return "Hello World.";
    }
}
```

解决方案资源管理器中的唯一 C# 文件包含一个静态类和一个静态函数。这只是一个简单的起点，但该项目的目的仅仅是作为从 DLL 导入方法的简单示例。

![](img/c2d973d966e3bd0374c67db0671bafd0_679_0.png)

从 DLL 的内容来看，你可以想象能够从 MyString() 函数获取 "Hello World." 字符串。要构建 DLL，你会在 Visual Studio 菜单中找到 "Build" 命令，路径为 Build -> Build Solution。

DLL 将被创建并存储在项目目录 MyUnityLibrary/MyUnityLibrary/bin/Debug 中，你会在那里找到 MyUnityLibrary.dll。要使用该库，将 dll 文件复制到 Unity Assets 目录中的 Plugins 目录。

```
using System.Runtime.InteropServices;
using UnityEngine;

public class Testlibrary : MonoBehaviour
{
    [DllImport("MyUnityLibrary")]
    public static extern string MyString();

    void Start()
    {
        Debug.Log(MyUnityLibrary.MyString());
    }
}
```

一旦 Unity 意识到 Plugins 目录中有一个 DLL，项目就会更新一些额外文件，反映 DLL 的使用方式。使用 C# 编写插件时，也允许跨平台兼容性。使用 .NET 构建的 C# 库可以方便地在任何运行 Unity 的平台上运行。

Unity 中的类需要知道如何与外部库交互。System.Runtime.InteropServices 启用外部库连接。[DllImport()] 属性会搜索名为 MyUnityLibrary 的 DLL。MyString() 函数被赋予 extern 访问器，指示 C# 在类外部和外部源中查找 MyString() 函数。当游戏运行时，"Hello World." 字符串会从 DLL 中提取并打印到 Unity 控制台。

这是一个外部库的非常简化的示例。DLL 也可以用 C++、C 或任何其他语言编写，前提是目标平台与你的 Unity 游戏项目的目标平台匹配。可以将特殊优化构建到 DLL 中，而这些优化无法在 Unity 的 C# 中实现。这样可以使用 C++ 或汇编语言进行更快速优化的大量计算，并将其打包到 DLL 中。

如果某些代码比较特殊，你不愿意或无法将代码与项目共享，也可以将其构建到 DLL 中，只需在 Unity 中公开代码的接口即可。

### 10 祝你好运

如果你读到这里，谢谢你。即使你已经阅读了大量材料，要成为一名合格的游戏工程师，你仍有很长的路要走。然而，不要让这削弱你的动力。

我能给你的最重要建议是，在最初的几个项目中专注于学习，而不是去完成那个大型多人在线角色扮演、第一人称二战僵尸射击游戏。了解自己的能力很重要，而要做到这一点，你需要了解自己的局限性。

你的优势不仅在于你能做什么，还在于做这些事情需要多长时间。最终，你将能够编写相当复杂的多人游戏。这可能需要几年时间，但最终会完成。如果你认为自己仍然有兴趣在一个项目上花费数千小时，那么我赞赏你的专注和投入。

对许多人来说，周末或晚上的项目应该保持相当简单和小型。益智游戏、无尽跑酷游戏或简单的冒险游戏仍然可以由一个人完成。一旦你的游戏需要几百个资源、音效、特效等，你现在面对的是一款需要大规模工作的产品。

这样的工作需要团队，仅仅是因为完成产品所需的工时。即使是不足十人的团队，也意味着投入到项目中的工时是你一个人所能投入的数倍。即使你每月为项目投入 2000 小时，也不够，因为许多大型项目需要数千万小时才能完成。

完成一个项目，即使是小项目，也意味着你有成果可展示。你可能会着手开发一款前所未见的超酷游戏，但这是你能专注数百万小时的事情吗？很可能，即使在项目投入几百小时后，你也会意识到无论如何都需要重新开始。

学习如何编写代码是一个持续的过程。在大型项目进行到一半时，你会发现项目开始时由于不良的编程习惯而存在许多错误。通常，修复所有问题意味着推倒重来。不要让这让你气馁。你学到了东西，并且已经成为了一名更好的程序员！





![](img/c2d973d966e3bd0374c67db0671bafd0_682_0.png)

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

### 索引

### A
- 无障碍, 123
- 访问流, 336–337
- 访问修饰符, 125–127
- 访问器/属性
  - 封装, 453
  - MyNumberProperty 类, 453
  - 只读, 457–458
  - set 事件, 455–457
  - 简化, 458–459
  - 值, 454–455
- Action 函子, 575–577
- AddComponent() 函数, 307–309
- 算法, 70–73
- 歧义命名空间, 133–134
- 匿名表达式, 574–577
- 应用程序编程接口 (API), 6, 10, 58, 196
- 架构与组织, 653
  - 分治法, 654–655
  - 命名空间与层次结构, 653–654
  - 重构, 655–656
- 参数 (args), 287–288
  - Input.GetKey() 函数, 290
  - Movement() 函数, 291
  - 多个, 288–290
- ArrayList
  - ArrayList.Contains(), 265–266
  - 缺点, 262
  - 固定大小数组, 262
  - GameObjects, 263–265
  - 原始类型, 268
  - Remove(), 266–267
  - set 和 reverse, 267–268
- 数组
  - AddComponent() 函数, 307–309
  - 断点，类继承, 395–399
  - 发现, 393–394
  - 动态实例化, 246–247
  - 固定大小数组, 241–245
  - foreach, 246, 390–393
  - GameObject, 302–304
  - 长度和计数, 389–390
  - Mathf, 306–307
  - 多维, 252–262
  - Time, fixedTime, 306–307
  - 类型转换, 309–311
  - while 循环, 247–248
  - 从零开始, 304–306
- 人工智能 (AI), 6, 251
- Assets 目录, 31–32
- 赋值运算符, 292–294
- 特性, 635–639
  - 自定义, 639–641
  - 标志, 644–645
  - 多个, 641–642
  - 工作, 642–644

### B
- BaseClass, 461–463
  - 泛化, 459–460
  - 部分, 463–466
  - protected、private 和 public, 466–467
  - 特化, 461
  - virtual 和 override, 459
- 行为型设计模式, 658
- 大端字节序, 624
- 二进制数系统
  - 加法/减法, 648–650
  - 乘法, 650–651
  - 技巧, 651–652
  - 一元运算符 ~, 647–648
- 位运算符, 624
  - 与, 628–629
  - 大端/小端字节序, 632–633
  - 位移 >> 和 <<, 632–634
  - 位运算符, 632
  - 枚举和数字, 627–628
  - 异或 (xor), 629–630
  - 标志, 630–631
  - 或, 627
  - 简写 || 和 &&, 631
  - 有符号/无符号, 625–627
- 空白作用域, 151–152
- Bool
  - BoolContents, 22
- 布尔字面量, 3
- 布尔值, 162–163
- BreakAndContinue() 函数, 248–249
  - foreach 循环, 251–252
  - ZombieData, 249–250
- BumpyCase, 94
- 字节码, 3

### C
- 强制转换运算符, 102
- 中央处理器 (CPU), 10
- ChaseCamera, 294–295
- ChildAbility() 函数, 209
- 类构造, 121–123
  - 访问修饰符/运算符, 125–127
  - 添加数据字段, 125
  - 声明, 123–125
  - 成员, 128
  - 作用域, 127–128, 146–149
  - 值/引用类型, 124–125
- 类, 174–190, 492
  - ReadOnlyCollection, 492
  - TreadmillSegment, 493–495
  - Zombie() 函数, 298–301
- ClassData, 338–339
  - 角色基类, 339–340
  - const, 340
  - 只读, 341–342
- 类, 74–75
  - 复杂语言, 198
  - C 风格语言, 196–197
  - 继承, 81
  - 继承, 362–364
  - 模块化代码, 199–202
  - MonoBehaviour, 198
  - 对象, 82–86
  - 部分, 81
  - UnityEngine 和 System.Collections, 197–198
- 类成员
  - 数据收集, 283
  - FirstFunction(), 283
  - GetKey(), 284–285
  - Start(), 282
  - Update(), 285–286
  - void FirstFunction(), 282
- 时钟数学, 143
- 代码
  - 块, 70, 79–81
  - 折叠, 78, 111–113
  - 片段, 33–34
  - 风格，空白, 78–79
- 代码异味
  - 注释, 583
  - 重复代码, 584
  - 命名, 584
  - 职责规则, 583
- 代码构造, 123–128
- 指令, 129–134
- 函数, 134–140
- 游戏构建, 118–121
- 升级, 194
- 逻辑与运算符, 162–173
- 循环, 173–186
- 运算符, 140–145
- 作用域, 146–152
- this, 152–155
- 命令行, 20
- 命令, 108–110
  - 代码折叠, 111–113
  - 行号, 111
  - 导航代码, 114
  - 有组织的代码, 115
  - 摘要, 113–114
- 编译单元, 61
- 编译时错误, 34–35, 192
- 编译, 9–10
- 计算机
  - 语言, 4
  - 层抽象, 10
  - 科学, 3–4
- ComputerCat, 206
- 并发-协程
  - 委托数组, 561–562
  - 设置计时器, 558–561
  - 停止, 562–565
  - yield 关键字, 555–558
- Constructors(), 567–568
- 并发继承
  - 抽象类, 430–433
  - Ended() 函数, 435–436
  - ExtensionFunction(), 429–430
  - GameTimer, 434–435
  - sealed, 128
- 创建型设计模式, 657
- CP 范式, 5
- 代码生成系统, 277
- 自定义特性, 359–361

### D
- 数据, 88–89
- 调试器, 192–194, 443
- 调试代码, 186
- Debug.Log(), 140, 200, 272, 322, 480, 574, 580
- 委托, 474
  - 委托数组, 561–562
  - 声明语句, 69
  - 析构函数, 549–550
  - 签名, 476
  - 堆叠, 476–477
  - 更新, 478–480
  - UseDelegate, 477–478
- 设计模式, 656
- 模式, 658
  - 创建型, 657
  - 结构型, 657–658
- 析构函数, 546–547
  - 清除事件/委托, 549–550
  - 垃圾回收, 552, 554
  - onDestroy(), 550–552
  - SelfDestroy(), 547–550
  - UserDataType, 548–553
  - UserDataType, 553
- Dictionary 数据类型, 565–568
- 差分机, 3
- 指令
  - 歧义命名空间, 133–134
  - 库, 130–133
  - using UnityEngine, 129–130
- 点运算符, 125–127
- do-while 循环, 177–178
- DrawRay, 379–380
- DrawWords, 450–452
- 鸭子类型语言, 102
- dynamic, 620
- Expandando, 621–622
- ExpandandoReader, 622–623
- ExpandandoLinkedLibrary (DLL), 130, 345
- 动态链接库 (DLL), 661–662
- dynamicPlots, 246–247
- 动态类型, 102–103

### E
- 8 位无符号整数, 100
- 封装, 85, 146
- 枚举 (enums), 311–312, 515–517
  - MonsterState, 315–316
  - 选项, 317
  - PrimitiveType, 312–315
- 相等运算符, 163–164
- 转义序列, 270–271
- 求值
  - 数学, 141–143
  - 运算符, 144–145
- 事件, 533
  - 委托, 534–535
  - EventArgs, 537–538
  - GenericEventArgs, 539–540
  - HandleDelegate 和 HandleEvent 变量, 535–536
  - Listener 类, 535
  - 规范, 536–537
- ExpandoObject, 621–622
- 显式转换, 104–108
- 表达式语句, 70
- 扩展函数, 540–541
  - GameObject, 541
  - Mirror, 544–546
  - 命名空间 Ticks, 541–542
  - 重载, 543–544
  - Reset(), 543
  - static 关键字, 542
- extern 关键字, 601–602

### F
- FindObjectsOfType() 函数, 212
- 有限状态机, 328–330
- 固定大小数组, 241–245
- 浮点数, 414
- 浮点单元 (FPU), 415
- 浮点数, 290–297
- foreach
  - 循环, 169–246, 381
- for, 19
- for () 循环, 175–177
- 函数重载, 444–445
  - CreateObject(), 448–449
  - DrawWords, 450–452
  - HalfValue(), 445
  - 签名, 446–448
  - UseCreateObject(), 448–449

### G
- 游戏构建, 118–119
  - 组件, 155–158
  - 鼠标点, 119–120
  - 移动, 229–230
  - 移动到点, 120–121
  - 物理, 222–233
  - 玩家, 228–229
  - 弹丸, 158–159
  - 射手, 230–231
  - 目标, 160–161
- 游戏引擎, 2, 5–6
  - 类声明, 39
  - 创建/分配，C# 文件, 40–42
  - 文件命名, 42–43
  - 高级编程, 37
  - MyFunction(), 19
  - 组织, 39
  - 操作系统, 38
  - 保存场景, 50
  - Unity 3D 工具, 48–50
  - Update(), 39
  - 使用新文件, 43–48
  - 使用实时场景, 50
- GenerateRooms(), 436–439
- GenericEventArgs, 539–540
- 泛型
  - 匿名对象, 530–533
  - 标识符 T, 522–523
  - 类型, 526–527
  - 使用, 523–526
  - 值, 529–530
  - var 关键字, 527–529
- GetComponent(), 309–311
- GetComponentInChildren(), 309
- GetLine(), 384–385, 416
- GetType(), 410–417
- Git, 584
  - 分支和合并, 585–588
  - 流程, 587
  - 合并冲突, 588–599
  - 提交更改, 54–56
  - Git SCM 安装, 11
  - 基础, 20–22
  - 第一个仓库, 22–25



- Git SCM 安装 (续)
- GitHub, 18-20
- 软件部署, 17-18
- Unity, 25
- Gizmo, 377-379
- 绘制射线, 379-380
- Gizmos DrawLine(), 380
- 排序优化, 381
- 全局访问, 结构体, 337
- 全局作用域, 188-190
- goto 关键字, 327-328, 381-383
- HumanWithStates, 386
- 向下跳过, 383
- 僵尸, 366-388
- LinuxWithStates, 383-386
- 图形处理单元 (GPUs), 5, 415
- 大于/小于运算符, 166-167
- 贪婪运算符, 606

## H

- 处理结构体, 335-336
- 硬编码值, 67
- 哈希码, 55
- 高级编程, 37

## I

- IComparator, 488-491
- 标识符, 87
- IEnumerator, 514
- 枚举, 515-517
- 类型推断, 517-520
- 接口, 521
- if 语句, 169-173
- 隐式 vs. 显式转换, 104-108, 372-373
- 间接递归, 600
- 继承, 86
- 类, 362-364
- Component, 303
- 函数索引, 359-362
- inheritingMembers, 205
- 实例化, 206-208
- Is-A 和 Has-A, 206
- MonoBehaviour, 202-203
- != null, 213-214
- 对象, 209-212, 364-367
- 父子, 208-209
- using UnityEngine, 204
- 实例变量, 84-85
- 实例化, 84, 214-215
- 类初始化, 215
- 构造函数, 216-219
- new 关键字, 215-216
- 集成开发环境 (IDE), 7, 12
- 接口
- 抽象类, 480
- 访问器, 483-485
- IComparer, 488-491
- IDisposable, 491
- IList, 481-483
- 多重, 486-488
- 命名约定, 481
- 面向对象编程, 481
- 属性, 481
- 国际商业机器公司 (IBM), 4
- 插值, 120
- 插值表达式, 70
- 迭代, 9

## J

- JumpStatements
- BreakAndContinue(), 248-252
- return, 233-240

## K

- 关键字, 73-76

## L

- Lambda 表达式, 573
- 匿名表达式, 574-577
- lambda 的队列, 577-578
- 语言集成查询 (LINQ), 601
- Distinct(), 606-607
- lambda 和数组, 601-602
- 怪物, 608-611
- 奇怪行为, 604-605
- ToArray(), 606
- var 类型, 602-603
- Where(), 605-606
- foreach, 603-604
- 词法分析器, 62
- 库, 130-133
- 许可证管理面板, 14
- 线性递归, 599
- 换行符, 76
- 行号, 111
- LINQ，参见 语言集成查询 (LINQ)
- 字面量, 66-67
- 浮点数, 624-625
- 逻辑和运算符
- 和/或, 168-169
- 布尔值, 162-163
- 相等运算符, 163-164
- 大于/小于, 166-167
- if/分支, 169-173
- 逻辑非, 165-166
- 循环条件, 69
- 断点, 185-186
- continue, 177-178
- for (), 175-177
- 循环内, 182
- 后缀/前缀表示法, 178-179
- return 和 break, 183-185
- 一元运算符, 173-174
- using, 179-181
- while(), 174-175
- 低级编程, 10

## M

- MagicComponent 项目, 278–279
- 尾数, 103
- 数学, 141–143
- Math 类, 306–307
- 机械计算机, 3
- 兆字节, 100
- 移动开发, 502–504
- 现代计算机语言, 4
- Mono 历史, 443–444
- MonsterLINQ.cs, 608–609
- Monster.cs, 608–611
- 鼠标点, 119–120
- 移动
- 实验, 57–58
- 栈, 569–571
- 多维数组, 252–253
- 摄像机和屏幕设置, 257–259
- 列和行, 253–255
- GameObject.cs, 262
- Paddle.cs, 255–257
- 范围检查, 259–261
- 多重特性, 641
- MyColor.cs, 314–315

## N

- 命名参数, 471–473
- 命名空间, 75, 342–344
- 别名指令, 345–346
- 歧义引用, 345
- 指令, 344–345
- 本机机器码, 10
- 嵌套类, 12
- 嵌套循环, 80
- NewBehaviorScript, 40
- NewUnityUser, 23
- 非传递运算, 67
- 可空类型, 101
- 数值字面量, 66

## O

- 面向对象编程 (OOP), 82–86
- OnDestroy(), 550–552
- 运算符, 422–423
- 重载, 424–426
- 重写，< 和 >, 426–427
- Puzzle.cs, 423–424
- 标记, 65–66
- 可选参数, 469–470
- 参数, 470–471
- CreateACube() 函数, 468
- 函数声明，语法, 467
- 命名参数, 471–473
- out 和 ref, 473
- OutParameter
- GetSevenEleven(), 400–401
- GetSevenOut(), 401–403
- 简单排序 (冒泡排序), 403–405
- 简单排序证明, 405–406
- override 关键字, 359–362

## P

- ParentAbility() 函数, 208
- 解析器, 35
- 分部类, 81, 463–466
- PeanutButter.cs, 42
- PianoCat, 205–207
- Planktailki, 4
- POD (普通旧数据), 88, 215
- 多态, 85, 373
- 后缀/前缀表示法, 178–179
- 预处理器指令
- 移动开发, 502–504
- 运算符, 505
- TESTING, 499–500
- UNITY_EDITOR, 500–502
- 警告, 504–505
- 原始类型, 101
- 编程
- 类, 8
- 计算机，科学, 3–4
- C# 文件, 8–9
- 定义, 58–61
- 表达式形式, 2
- 迭代, 9
- 学习，复制/粘贴, 9
- 逻辑, 3
- 机械计算机, 3
- 现代计算机语言, 4
- 软件起源, 4
- 源代码, 7
- 风格, 588
- 投射物, 158–159
- 提示符, 20
- 适当事件, 536–537

## Q

- 队列, 571–572
- lambda 表达式的队列, 577–578

## R

- 可读性, 581
- 代码异味, 583–584
- if 语句, 582–583
- ? 表示法, 581–582
- read-only 关键字, 341–342, 457–458
- 递归, 579
- do/foreach/while 循环, 592
- 枚举器, 592
- GameObject.cs, 494–601
- goto 循环, 593
- for 循环, 592
- 理解, 593–594
- 重构过程, 94, 583
- ref 关键字, 401–411
- 代码片段, 407–408
- 代码可移植性副作用, 408–410
- 反射, 613–614
- 元数据, 615–618
- 反射发射, 74
- return 关键字, 286–287
- GetZombie(), 236–238
- void 关键字, 234
- MyNumber(), 235
- null 不是 void, 240
- 对象, 235–236
- 元组, 238–240
- 三法则, 349
- 运行时错误, 34–35

## S

- 示例代码, 33
- 代码片段, 33–34
- 注释, 36–37
- 编译时/运行时错误, 34–35
- Unity Hub, 35–36
- 示例代码 (Unity 项目), 56–57
- 移动代码, 57–58
- 编程文档, 58–61
- 作用域
- 空白, 151–152
- 类, 127–128, 146–149
- 封装, 146
- 函数, 149–151
- 全局, 188–190
- 可见性, 187–188
- 可序列化性, 64–65
- 有符号数, 414
- 单行注释, 64
- 单例模式, 657
- 软件起源, 4
- 源代码, 7, 12
- 源文件, 31, 61
- 委托堆叠, 476–477
- 栈
- 移动, 569–571
- Push(), Pop() 和 Peek(), 568–569
- 语句, 88
- 算法, 70–73
- 代码执行, 70
- 声明和赋值, 69
- 统计, 70
- 静态, 222–225
- 变量, 222–225, 228
- 函数, 222–224
- 僵尸脚本, 225–227
- 字符串, 64
- 声明, 268–270
- 转义序列, 270–271
- 逐字, 271–272
- 强类型, 102–103
- 结构体, 330–336
- 访问, 336–337
- 与类对比, 332–334
- 全局访问, 337
- 处理, 335–336
- PlayerData, 332
- 不带, 334–335
- 语句, 657–658
- 样式指南
- switch 语句, 191
- switch()
- 优势, 319
- 数据类型, 323
- default, 319–322
- 贯穿, 326–327
- 有限状态机, 328–330
- goto, 327–328
- if-else, 317
- 整数范围, 319
- masters, 324–325
- 参数, 318, 330

## T

- 尾递归, 600
- this 关键字, 152–155
- 地砖生成器, 295–297
- 计时器, 273–278
- 标记化, 62
- 标记, 61, 67–69
- 注释, 63–64
- 字面量, 66–67
- 运算符, 65–66
- 分隔符, 64–65
- 传递/非传递运算, 67
- 编写 C#, 62–63
- ToString(), 367
- 传递运算, 67
- TreadmillManager, 495–498
- Treadmill.Segment, 493–495
- try-catch-finally 流程, 506–508
- 捕获异常, 510–512
- 异常消息, 508–510
- file.txt, 514
- finally() 语句, 512
- UnauthorizedAccessExceptions, 513
- 图灵完备性, 4
- 类型转换
- 显式, 103–104, 309–311, 413–417, 417–419
- 显式 vs. 隐式, 104–108, 372–373
- 浮点数, 414
- int 到 float, 413–414
- 数字, 413
- 用户定义的类型转换, 370–371
- (Type) vs. as 转换, 368–370
- 类型/运算符, 415–416
- 装箱和拆箱, 420–422
- GetType(), 416–417
- 类型别名, 420
- 类型转换, 417–419

## U

- 一元运算符 –, 173–174, 647–648
- Unity 3D
- 代码执行, 70
- C#, 6–7





- 入口点, 136-137
- 游戏引擎, 5-6
- 安装, 13-17
- 学习, 6
- Microsoft Visual Studio, 7
  - 和 MonoDevelop, 8-10
- 有用的变量, 94-100
- Unity 3D 执行顺序
  - Awake() 函数, 354-356
  - 组件, 356-358
  - ExecutionOrderFirsts 类, 353
  - Start() 和 Update() 函数, 352
  - UNITY_EDITOR 指令, 500-502
- Unity 编辑器界面
  - 资源商店, 31-32
  - Git 忽略, 31-32
  - 层级面板, 28
  - 检查器面板, 29
  - 项目目录, 32
  - 项目和控制台面板, 29-31
  - 项目设置目录, 32
  - 场景和游戏视图, 28
  - 工具栏, 27-28
  - Unity Hub, 13-14, 32
  - Unity Hub, 13-14, 35-36
  - Unity 版本编号, 16-17
- Update() 函数, 285-286, 292, 406
- 用户定义的类型转换, 370-371

### V
- 值/引用类型, 100-101
- 变量, 86-87
  - 赋值, 96-98
  - 碰撞, 147
  - 数据, 88-89
  - 动态初始化, 90-91
  - 标识符, 87
  - 操作, 89-90
  - 数学, 100
- var 关键字, 91-92
- Vector3, 101, 401
- 向量
  - Gizmos, 377-381
  - MonsterGenerator, 375-377
  - 对象, 374-375
- 逐字字符串, 271-272
- 版本控制系统, 11
- Visual Studio, 442-443
  - 调试器, 445-446
  - intellisense, 15-16
  - Mono, 443-444

### W
- 警告与错误, 190-194
- 洗/冲洗/重复, 73
- while() 循环, 174-175, 247-248
- 空白符, 76-79

### Y
- yield 关键字, 555-558

### Z
- Z1 计算机, 3

![](img/c2d973d966e3bd0374c67db0671bafd0_690_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

