# 数据结构与算法 实用 C++ 游戏编程








![](img/175d555d71dc6eb73bedfa229b3f8dfe_0_0.png)


前言：E. 温·罗伯茨博士（M.A. Ph.D (Cantab.)），语言学荣誉教授，西蒙·弗雷泽大学，加拿大本拿比

![](img/175d555d71dc6eb73bedfa229b3f8dfe_1_0.png)



# 前言

我认识并与乔治·李以不同身份合作已有20多年。

我们最初在加拿大温哥华市中心的一所私立交互艺术学院担任同事时相识。

我是该地区一所大学的语言学正教授，在大学开发认知科学项目方面拥有丰富经验。

为该项目建立课程涉及让我熟悉远超我特定学术岗位范围的领域，并与同事密切合作——特别是在认知计算机科学、心理学和哲学方面（尤其是涉及社会认识论问题，如AI）。

出于这种精神，我很高兴与一所专注于语言学习和教学的私立学院合作，同时帮助学生掌握3D计算机应用程序（例如3ds Max、3D GameStudio和Unreal），并向他们展示如何为电影、电视和游戏生成动画素材。

乔治·李负责学院的所有技术要求。

我很快意识到，他不仅极其称职且乐于助人（在移民加拿大之前，他已在中国担任过高级计算机教学/应用职位，例如软件工程师），而且在计算方面也非常称职，并且极具创新精神。

他还对游戏引擎开发特别感兴趣，并已与他的同事查尔斯·叶合作编写一本实用参考书《XNA PC和Xbox360 C#游戏编程》，并凭借自主制作的文本和游戏获得了认可。

作为学院的同事，乔治和我发现了共同且相互促进的兴趣。

最终，他和我发现自己负责为学院制定一项为期两年的交互艺术课程。

我的整个职业生涯（在英国和加拿大的大学任教，并担任一本主要学术期刊和一套非常有影响力的丛书的编委会成员）一直密切涉及对个人能力和工作的智力质量进行评估，依我看，乔治·李的天赋在其工作中清晰地闪耀出来，并在未来将继续如此。

他表达手头主题知识的能力在其所有工作、表现、表达和品格中都得到了出色的体现。

这本书由查尔斯·叶合著，旨在供独立开发者、企业培训和高等教育参考使用。

本书所呈现的知识以最智能、清晰和有效的方式呈现，以便在任何设备或平台上尽可能高效地应用并具有教学效果，从而制作出高质量的游戏、配件和修改内容。

本书无疑将经得起时间的考验，并满足游戏领域从业者的大部分需求。

然而，我确信乔治和查尔斯共同努力，将在该主题上做出进一步的、非常关键的贡献。

在此之前，本书将为您提供出色的服务，帮助您享受并从未来的活动和产品中获益。

E. 温·罗伯茨博士（M.A. Ph.D (Cantab.））
语言学荣誉教授，西蒙·弗雷泽大学，加拿大本拿比

## 贡献者

### 关于作者

李振宇（乔治·李）是一位充满热情的视频游戏开发者，在该领域拥有20多年的经验。作为一名资深软件工程师，乔治在其职业生涯中对众多游戏的开发做出了重大贡献，目前担任Unity的高级开发工程师。

乔治对视频游戏的迷恋始于他的大学学习期间，点燃了一种将塑造他职业生涯的热情。

在游戏开发的早期阶段，乔治沉浸于Visual Basic、C/C++、DirectX、OpenGL、Windows GUI、SQL等技术中。

这些基础经验为他后来在行业中的成功奠定了基础。

在整个职业生涯中，乔治对各种商业游戏做出了重大贡献。他作品集中的知名作品包括Unity演示和入门套件游戏、Sandbox、Halo Infinite、Magic Arena、Stela、Dead Rising 2、The Bigs 2等。

他参与这些项目，使他在编程、游戏引擎、游戏玩法和AI、图形、动画、多人游戏、游戏物理、前端和多平台等广泛领域获得了丰富的知识和实践经验。

在实际应用中，乔治在真实游戏项目的开发中使用了Unreal、Unity以及一些专有游戏引擎。

除了作为游戏开发者的成就外，乔治在八年的大学级教学中也磨练了他的教学能力。

他与有志于成为开发者的人分享了他的知识和专长，曾在温哥华电影学院、交互艺术学院和合肥联合大学担任讲师。

在温哥华电影学院任教期间，乔治指导学生掌握虚幻引擎的复杂之处，帮助他们在专业游戏开发方面打下坚实基础。

我向我的妻子郭丽（Alison Guo）表示感谢，感谢她在处理家庭责任方面的支持，并让我能够投入时间完成这本书。我也感谢迈克·奥克斯（Mike Oakes）和其他同事在写作过程中的鼓励和支持。

**叶世一（Charles Shih-I Yeh）**在南加州大学学习计算机科学后，于2000年代初开始了视频游戏行业的职业生涯。

他在游戏编程方面担任过各种关键角色，包括构建专有游戏引擎、制作**数字内容创建（DCC）**工具以简化生产流程，以及设计引人入胜的游戏机制，同时提供强大的多人游戏和MMORPG锦标赛服务。

查尔斯还热衷于并致力于通过在多所著名大学讲授游戏编程来分享专业知识和见解。

他还是两本游戏设计书籍的作者，以及多本著名游戏编程书籍（如*游戏编程宝典4*）的官方翻译者，将其翻译成他的母语普通话。

我要向我的妻子李敏华（Min-hwa Lee）表达衷心的感谢，感谢她始终如一的支持，也要感谢我的儿子菲利普·叶（Phillip Yeh），他的鼓励对我意义重大。我也衷心感谢我的同事迈克·奥克斯（Mike Oakes）不知疲倦的奉献，以及所有技术评审和编辑，他们在整个过程中提供的宝贵反馈和承诺不可或缺。





## 关于审稿人

**迈克尔·奥克斯** 是 Unity 的软件开发经理，在游戏行业工作了 9 年，在 IT 行业工作了 27 年。他来自英国格里姆斯比，现居加拿大卡尔加里，拥有计算机科学硕士学位，并是认证项目管理专业人士。他从事实时 3D 和游戏工作超过 9 年，专注于混合现实设计与开发、着色器编程以及 AI 和多人系统。迈克尔还担任过多部其他作品的技术顾问，包括《Unity ML-Agents – Unity 机器学习基础》、《Google Cloud Platform 上的实用 AI》以及《使用 C++ 脚本进行虚幻引擎 5 游戏开发：成为专业游戏开发者，创建功能完备的高质量游戏》。

首先，我想感谢我的妻子 Camie，感谢她在我闭门进行本书审稿期间给予的支持和耐心，也感谢我已故的母亲 Sally，感谢她在我所有努力中给予的无条件的爱与支持——我和妹妹非常想念你。最后，我想感谢 Packt 提供的机会、支持和信任。

**阿基莱什·蒂瓦里** 是 InvestCloud 的生产工程总监，拥有超过二十年的软件开发经验。他获得了印度比拉尼理工学院的 MTech 学位。阿基莱什为世界领先的组织开发过软件解决方案，例如默克、诺华、纽约梅隆银行、富士通、认知科技和持久系统等。阿基莱什是一位充满热情的软件工程师。即使在业余时间，他也和孩子们一起摆弄树莓派。阿基莱什现居美国新泽西州，享受着充实的家庭生活。

首先，我想感谢至高人格神克里希纳，感谢他赐予的一切。我想感谢我亲爱的父母，感谢他们无条件的爱与支持。如果没有我亲爱的妻子 Sanchita 和我的两个孩子 Osh 和 Radha 的支持，我无法完成本书的审稿。最后但同样重要的是，我想感谢 Packt 提供的机会和信任。

## 前言

游戏开发是一个独特而迷人的领域，创造力在此与技术专长相遇。其核心，每款游戏都建立在高效数据结构和算法的基础之上，实现流畅的游戏体验、智能AI和沉浸式世界。无论你是设计流畅的角色移动、优化渲染性能，还是实现复杂的游戏AI，对这些基础概念的深入理解都是必不可少的。

本书《使用数据结构和算法的实用C++游戏编程》旨在弥合理论知识与实用游戏编程之间的差距。虽然许多书籍从一般角度介绍数据结构和算法，但本书专门关注它们在游戏开发中的应用，提供针对交互式体验量身定制的现实世界示例和C++实现。

本书围绕实际应用而非严格的学习方法论构建，既是学习的有效指南，也是游戏开发者的宝贵参考。为巩固关键概念，它提供了示例项目，展示所介绍算法的自然、现实世界用法。这些项目使用raylib构建，raylib是一个免费且轻量级的图形库，在其之上设计了一个简单的引擎层Knight，以促进实践学习。

《使用数据结构和算法的实用C++游戏编程》专注于C++编程，使用基本的C和C++语法，同时故意避免复杂的数据类型和高级的现代C++特性。这种方法确保读者可以专注于理解游戏算法，而不会被复杂的语言细节压倒，使内容对初学者和经验丰富的开发者都易于理解。

阅读本书将带来多项关键益处，支持你的学习之旅。首先，它旨在简化学习过程，使高效掌握复杂概念变得更加容易。主题的结构化组织消除了零散搜索的需要，让你能够专注于相关信息，而不浪费时间在无关材料上。此外，本书可作为可靠的参考指南，提供全面的资源，供你随时回顾以进行深入学习和实际应用。

开始这段旅程时，我鼓励你保持好奇心，不急于求成，享受通过实践学习的过程。游戏开发有时可能感觉复杂，但你迈出的每一步都在提升你的技能，并让你更接近创造真正属于自己的东西。





本书旨在提供一条有用的捷径——一条清晰实用的路径，引导你走向更专业、更高级的游戏开发职业生涯。无论你是刚起步，还是已有一定经验，我都希望本书能为你提供工具和信心，让你不断成长和构建。让我们深入其中，创造出伟大的作品！

## 本书适合人群

本书面向有经验的游戏程序员、技术美术人员，以及希望通过实用的现实世界 C++ 解决方案来提升技能的开发者。建议具备 C++、数据结构和核心游戏开发概念的基础理解。无论你是希望深化专业知识，还是寻找可信赖的参考资料，本书都将是你构建更好游戏的伴侣。

## 有经验的游戏程序员

如果你有扎实的 C++ 背景并参与过游戏项目，本书将帮助你回顾、完善并扩展游戏系统中使用的基本算法和数据结构知识。书中呈现的示例和技术将支持在实际开发场景中实现更好的代码结构、优化和问题解决。

## 技术美术人员和工具开发者

对于从事游戏制作技术方面工作的人员——例如游戏设计、内容创建或流水线——本书提供了关于核心算法和结构如何应用于游戏机制、渲染和动画系统的见解。它为连接创意工具与高效实现提供了技术基础。

## 寻求进步的中级开发者

如果你已经熟悉游戏开发基础并希望进一步提升技能，本书提供了一条通往实用性能导向编程的结构化路径。你将更深入地了解如何将 C++ 技术应用于实时系统和游戏玩法挑战。

## 教育工作者和学生（有先前经验者）

虽然本书并非面向完全的初学者，但它可以成为高级游戏编程课程中学生和教师的宝贵资源。那些具备 C++、面向对象编程和基本游戏开发原则先验知识的人，会发现书中的示例清晰且适用于动手学习和课堂使用。

## 了解本书中的代码示例

本书中提供的示例代码片段与本书 GitHub 仓库中可用的 Knight 演示游戏项目中的代码密切相关，尽管结构或实现上可能存在细微差异。这些差异产生的原因是实际实现代码必须考虑几个关键因素：

- 支持的功能：演示游戏代码旨在容纳多个示例和用例。
- 兼容性：实现考虑了各种场景和要求，以确保灵活性。
- 错误处理：包含额外的条件检查以防止错误并确保稳定性。

相比之下，本书中的代码片段主要集中在解释与每个主题相关的核心算法和方法论。为了增强清晰度，这些示例以简化形式呈现，最大限度地减少对不相关代码的依赖。这种方法确保读者可以在没有不必要干扰的情况下掌握关键概念，从而更深入地理解所介绍的技术。

## 本书涵盖内容

本书提供了使用 C++ 进行实用游戏开发的全面指南，重点介绍驱动现代游戏的数据结构和算法。它从设置 C++ 开发环境并介绍用于高效游戏功能的基本数据结构开始。读者将探索基本游戏算法，包括随机化、排序、过程生成和对象池，随后是 2D 和 3D 渲染、摄像机控制和角色动画技术。

本书深入探讨 AI 编程，涵盖有限状态机（FSMs）、行为树、转向行为和 A* 寻路，并介绍神经网络和深度学习等现代 AI 技术。每一章都将理论见解与实用的 C++ 实现相结合，为构建高效、可扩展和智能的游戏系统提供动手经验。

以下是带有简要描述的章节列表，以便你快速了解本书的结构和涵盖的关键主题：

第 1 章，准备就绪：用于游戏开发的 C++，介绍了使用 C++ 学习游戏开发算法的实用方法。它涵盖了算法在创建高效游戏中的重要性，解释了为什么 C++ 是首选语言，并指导你设置开发环境。你还将熟悉 raylib 和 Knight 演示项目，这将作为贯穿全书的学习工具。

第 2 章，数据结构实战：构建游戏功能，探索数组、链表、栈和队列等基本数据结构，演示它们如何高效管理游戏数据。你将学习适当的数据组织如何影响游戏机制和性能。本章还解释了如何捕获和处理游戏截图以增强视觉输出。

第 3 章，游戏开发中常用的算法，介绍了包括随机化、选择、排序和过程生成在内的基本算法，以及它们如何应用于现实世界的游戏机制。本章介绍了用于内存优化的对象池，并演示了这些算法如何改进任务调度、动画处理和性能。

第 4 章，2D 渲染与效果，涵盖增强 2D 和 3D 游戏的 2D 渲染技术，包括动画、颜色混合和视差滚动。你将学习如何使用 N-patch 贴图进行 UI 设计，并实现等距地图渲染以创建视觉上引人入胜的游戏。

第 5 章，摄像机与摄像机控制，指导你探索摄像机系统如何塑造 3D 游戏中的玩家感知，从第一人称和第三人称视角到追踪摄像机和轨道摄像机。本章还涵盖用于性能优化的对象剔除以及管理多个分屏摄像机的技术。

第 6 章，3D 图形渲染，深入探讨 GPU 编程和图形管线，涵盖顶点变换、着色和光栅化。你将学习光照模型、点光源衰减和法线贴图，这些对于创建逼真的 3D 环境至关重要。

第 7 章，渲染 3D 游戏世界，介绍通过结合广告牌渲染、粒子系统和多通道渲染来渲染大型沉浸式 3D 世界的技术。本章还涵盖光照、阴影和环境设计，以增强游戏世界的视觉吸引力。

第 8 章，为你的角色制作动画，探索关键帧动画、骨骼动画和反向运动学（IK），以创建平滑自然的角色动作。你将学习如何使用分层骨骼结构和实时关节计算动态为角色制作动画。

第 9 章，构建 AI 对手，探索用于创建智能游戏对手的 AI 技术，从用于简单决策的 FSM 开始。本章介绍了用于复杂逻辑的行为树、用于现实运动的转向算法以及用于战略导航的 A* 寻路。

第 10 章，游戏 AI 的机器学习算法，介绍了游戏 AI 中的神经网络、深度学习和强化学习。你将通过构建神经网络控制的炮塔防御系统获得动手经验，展示游戏中自适应 AI 的强大功能。

第 11 章，继续你的学习之旅，回顾本书涵盖的关键 C++ 游戏开发概念、数据结构、算法、图形、动画和 AI。它强调了持续学习和实验的重要性，同时为你的游戏开发之旅中未来的方向提供指导。

## 如何从本书中获益最大

为了从本书中获益最大，你应该具备扎实的 C++ 编程基础，包括对面向对象编程（OOP）和数据结构的理解。熟悉与游戏相关的概念和知识，例如渲染、动画、物理和帧管理，也将有助于理解所介绍算法的实际应用。虽然本书避免使用过于复杂的现代 C++ 特性，但掌握基本的 C++ 语法和编程逻辑对于跟随示例至关重要。

下表概述了本书涵盖的软件和硬件要求：

| 本书涵盖的软件/硬件 | 操作系统要求 |
|---|---|
| 带有 C++ 编译器的 Microsoft Visual Studio 2022 | Microsoft Windows 10 及更高版本 |

如果你在 Windows 以外的系统（例如 macOS）上运行示例，则需要手动设置项目并将源代码复制到项目中。

如果你使用本书的数字版，我们建议你亲自输入代码或从本书的 GitHub 仓库访问代码（下一节中提供了链接）。这样做将帮助你避免与复制和粘贴代码相关的任何潜在错误。





请注意，作者承认使用了尖端 AI（例如 ChatGPT），其唯一目的是提升书中的语言表达和清晰度，从而确保读者获得流畅的阅读体验。需要注意的是，内容本身由作者撰写，并由专业出版团队编辑。

## 下载示例代码文件

本书的代码包托管在 GitHub 上，地址为 https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms。我们还提供来自丰富图书和视频目录的其他代码包，可在 https://github.com/PacktPublishing 上查看。请查阅！

## 下载彩色图片

我们还提供一个包含本书中使用的截图/图表彩色图片的 PDF 文件。您可以在此处下载：https://packt.link/gbp/9781835889862。

## 本书使用的约定

本书中使用了多种文本约定。

CodeInText：表示文本中的代码词、数据库表名、文件夹名、文件名、文件扩展名、路径名、虚拟 URL、用户输入和 Twitter 账号。例如：“然而，当我们将 CameraMode 设置为 CAMERA_FIRST_PERSON 并将其添加到场景中时，Knight 将激活第一人称模式并启用第一人称模式的输入控制。”

代码块按以下方式设置：

```
OrthogonalCamera* OrthCam = NULL;
OrthCam = _Scene->CreateSceneObject<OrthogonalCamera>("Orthogonal Camera");
OrthCam->SetUp(Vector3{ 0.0f, 15.0f, 15.0f }, Vector3{ 0.0f, 0.0f, 0.0f },
20.0f);
```

当我们希望引起您对代码块中特定部分的注意时，相关行或项目将以粗体显示：

```
//Push the sample data into the dataset
sampleData.clear();
sampleData.push_back(inputs[0]);
sampleData.push_back(inputs[1]);
sampleData.push_back(targets[0]);
sampleData.push_back(targets[1]);
dataset.push_back(sampleData);
```

粗体：表示新术语、重要单词或屏幕上显示的单词。例如：“安装 VS2022 时，请确保启用桌面开发使用 C++ 模块，以便与 IDE 一起安装 C++ 编译器。”

警告或重要说明会以如下形式出现。

提示和技巧会以如下形式出现。

此外，为保持一致性并尽量减少混淆，本书中的 C++ 示例代码主要遵循 Visual Studio C++ 编码偏好设置。有关详细指南，您可以参考 https://learn.microsoft.com/en-us/cpp/ide/how-to-set-preferences?view=msvc-170 上的官方文档。

此外，示例代码中使用的一些特殊编码约定受 OpenStack C++ 编码标准的启发。您可以在 https://wiki.openstack.org/wiki/CppCodingStandards#-:=text=Private%20member%20data%20variables%20should,all%20lowercase%20with%20underscore%20separation 上的其文档中找到更多详细信息。

在某些情况下，可能会对紧凑的下划线作出例外处理，这些下划线能增强可读性并符合页面布局限制，在不影响理解的前提下确保清晰度。

## 艺术与内容贡献致谢

我们谨向那些慷慨贡献本书全书示例中使用的艺术作品和内容的人士致以衷心的感谢。他们的创意支持为项目增添了清晰度、风格和特色，并帮助我们的演示栩栩如生。

特别感谢：

- Yi-Hong Chou
- Cheng-Yen Chou
- Cheng-Hsun Chou
- Cheng-Jung Chou of Play5 Studios
- I-Hong Chen of Agileen Inc.

您的贡献极大地提升了本书的视觉质量和整体体验。我们衷心感谢您的支持。

## 联系我们

我们始终欢迎读者的反馈。

**一般反馈：** 如果您对本书的任何方面有疑问，或有任何一般性反馈，请发送电子邮件至 customercare@packt.com，并在邮件主题中注明本书标题。

**勘误：** 尽管我们已尽力确保内容的准确性，但错误难免会发生。如果您在本书中发现了错误，我们将不胜感激如果您能将其报告给我们。请访问 http://www.packt.com/submit-errata，点击 Submit Errata，并填写表格。

**盗版：** 如果您在互联网上以任何形式发现我们作品的非法副本，我们将不胜感激如果您能向我们提供位置地址或网站名称。请联系 copyright@packt.com 并附上材料链接。

**如果您有兴趣成为作者：** 如果您在某个主题上有专长，并有兴趣撰写或参与编写一本书，请访问 http://authors.packt.com/。

## 分享您的想法

读完《使用数据结构和算法进行 C++ 游戏编程》后，我们很乐意听取您的想法！请点击此处直接前往本书的 Amazon 评论页面并分享您的反馈。

您的评论对我们和技术社区非常重要，将帮助我们确保提供高质量的内容。

## 下载本书免费 PDF 副本

感谢您购买本书！

您喜欢随时随地阅读，但无法随身携带纸质书籍吗？

您购买的电子书与您选择的设备不兼容吗？

别担心，现在每本 Packt 图书都附赠该书的 DRM-free PDF 版本，无需额外费用。

随时随地、在任何设备上阅读。直接从您喜爱的技术书籍中搜索、复制并粘贴代码到您的应用程序中。

福利远不止于此，您每天还可以在收件箱中独家获取折扣、新闻通讯和优质免费内容。

请按照以下简单步骤获取权益：

- 1. 扫描二维码或访问以下链接：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_28_0.png)

https://packt.link/free-ebook/9781835889862

- 2. 提交购买证明。

- 3. 完成！我们将把免费 PDF 和其他权益直接发送到您的电子邮件。

# 第 1 部分

## 数据结构与算法基础

本部分的主要重点是构建专为游戏开发量身定制的数据结构和算法的坚实基础。虽然许多传统的算法书籍通过伪代码强调理论，但本部分通过提供真实世界的 C++ 示例，展示了这些核心概念如何应用于实际游戏场景，从而弥合了理论与实践之间的差距。

您将首先探索算法在游戏设计中的基本作用，以及它们如何有助于创建自适应、高性能且引人入胜的游戏玩法。随后，您将学习数据结构如何高效地组织和管理游戏数据，以及算法如何操作这些数据以驱动游戏中的有意义行为。

最后，您将深入了解一组精选的实用算法——从随机化和洗牌到程序化生成和对象池——这些算法通常用于游戏开发项目。

本部分包含以下章节：

- 第 1 章，准备就绪：用于游戏开发的 C++
- 第 2 章，数据结构实战：构建游戏功能
- 第 3 章，游戏开发中常用的算法

# 准备就绪：用于游戏开发的 C++

游戏算法对于创建高性能、自适应且引人入胜的游戏至关重要。虽然许多算法书籍使用伪代码关注理论和概念，但它们往往缺乏与游戏开发相关的实用示例。本书通过提供真实世界的游戏开发示例来弥合这一差距，这些示例不仅解释了算法，还演示了如何有效地应用它们。这种方法使您能够在游戏开发的背景下掌握算法的理论和实际实现，促进更深入的理解，并便于在创建引人入胜的游戏中应用它们。

本章作为本书的介绍，概述了其目的、组织结构以及用于在实际游戏开发场景中说明算法的工具。本章涵盖的关键主题包括：

- 为什么要为游戏开发学习算法？
- 为什么本书使用 C++？
- 了解本书中介绍算法的结构
- 设置您的开发环境
- 使用 raylib 图形库
- 介绍 Knight
- 调查 Demo1.cpp





## 技术要求

作为本书的读者，您应具备基本的计算机操作技能。您还应能够安装所需的应用程序并设置编程环境。

要跟随本章学习，您需要安装 MS Visual Studio 2022 或更高版本以及 C++ 编译器。此外，请从此书的 GitHub 仓库下载示例代码。

GitHub 仓库链接如下：

https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms

此外，您可以在此处访问 Demo1 项目：https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight

运行示例项目的推荐最低开发环境如下：

- 操作系统 (OS)：Windows 10
- 中央处理器 (CPU)：Intel 第 7 代或同等性能
- 图形处理器 (GPU)：GTX1080（或 AMD 同等性能）
- 随机存取存储器 (RAM)：8GB
- 硬盘存储：20GB 可用空间
- OpenGL API：3.3

要检查系统支持的 OpenGL 版本，您可以从以下链接下载并安装免费应用程序 GPU-Z：https://www.techpowerup.com/download/techpowerup-gpu-z/。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_33_0.png)

图 1.1 - 使用 GPU-Z 检查系统上的 OpenGL 版本

## 为什么要为游戏开发学习算法？

算法在游戏开发中起着至关重要的作用，是许多核心功能和特性的支柱。以下是几个突出其重要性的关键点。

算法可用于定义游戏机制的运作方式，甚至能以高效且性能优越的方式提供问题解决方案，包括玩家交互、人工智能行为、物理模拟等。例如，寻路算法决定非玩家角色（NPC）如何在环境中导航，从而增强真实感和玩家参与度。

高效的算法对于优化游戏性能、确保流畅的游戏体验至关重要。性能是游戏开发者的重要关注点。应用于资源管理、渲染、碰撞检测及其他游戏操作的合适算法，对实现稳定的帧率和降低延迟有显著贡献。

它们还涉及内容生成，程序化技术可实现游戏世界、关卡、纹理甚至叙事元素的动态生成。这种方法不仅节省了开发时间，还能创造多样且身临其境的游戏体验，每次游玩都感觉独一无二。

高级算法驱动游戏中的模拟，例如物理、天气和复杂模拟。这些算法通过模拟现实世界的动态和交互来增强沉浸感。

**人工智能（AI）**算法是模拟 NPC 和对手智能行为、决策和战略响应的基础，使游戏对玩家来说既具挑战性又引人入胜。

从根本上说，算法在将游戏概念转化为交互体验方面至关重要。它们的高效实现和优化对于打造引人入胜、有趣且技术可靠的游戏至关重要。

## 为什么本书使用 C++？

C++ 是一种多功能编程语言，以其性能、兼容性和适应性而闻名，使其成为游戏开发的理想选择。其在资源管理方面的效率和执行速度对于游戏等高性能应用至关重要。此外，C++ 与多种平台和库兼容，为开发者提供了创建复杂且交互式游戏体验的灵活性。

C++ 因其性能、多功能性和对系统资源的精确控制而被广泛用于游戏开发。它受到许多领先游戏引擎（如 Unreal Engine 和 Unity）以及游戏工作室开发和使用的专有 SDK 的支持。

本书直接使用 C++ 解释算法，而非使用伪代码，提供功能齐全且可执行的示例代码。您可以尝试代码并观察算法的运行情况。每个示例项目均基于所涵盖的算法，展示其实际应用。这种实用方法有助于将理论概念与实践经验相结合。

我们选择使用传统的 C++ 编程语法，以确保代码易于阅读和理解。通过避免使用现代 C++ 语法，我们最大限度地提高了代码的兼容性和可重用性，使其能为更广泛的受众所用。示例代码的主要目标是简化学习过程，让您快速掌握所介绍算法的实现要点。因此，可读性具有最高优先级，而示例代码中并未严格遵循性能和代码结构规则（有关详细信息，请参见前言）。

本书提供的示例代码是加速游戏开发过程的宝贵资源。通过重用这些示例，您可以快速为项目开发出高质量、专业的解决方案。这些示例旨在作为实用参考，易于集成并适应实际应用。无论您是想了解算法基础，还是寻找可构建的基础，示例代码都提供了一个可靠的起点。

将这些代码示例纳入您的项目不仅能节省时间，还能确保您在经过验证的功能性算法基础上进行构建。代码可以根据游戏的特定需求进行修改和扩展，为您的开发工作提供灵活可靠的基础。通过利用提供的示例，您可以专注于增强游戏的功能和性能，并对底层代码的质量和可靠性充满信心。

## 了解本书中介绍算法的结构

在本书中，我们将探讨对游戏开发至关重要的各种算法。每个章节都经过结构化，旨在通过几个关键组件提供对算法的全面理解。每个算法将按照以下结构进行介绍和解释：

1. 用例和需求分析：每个算法将从一些用例示例开始，这些示例解决游戏开发中的挑战。
2. 算法解释：我们将深入探讨算法的逻辑和思考过程。本节旨在拆解算法，并介绍解释其底层原理的想法和步骤。
3. C++ 实现：基于算法理论，本书展示了 C++ 实现的关键代码块，帮助您掌握算法的核心思想。为了更好地理解源代码，您可以阅读包含有用注释的演示项目代码。
4. 代码解释：展示 C++ 代码后，如有需要，我们将详细解释重要的代码行和代码块。

某些章节将包含算法应用于实际游戏场景的示例，例如碰撞检测或 AI 行为。当特定问题不相关时，通用示例将展示算法的多功能性。这种方法确保您既获得理论见解又获得实践见解，使本书成为任何级别开发者的宝贵资源。

现在，让我们开始设置工作环境，以便开始尝试本书提供的示例和代码。

## 设置开发环境

到目前为止，您已经知道我们在本书中使用 C++ 和 Knight 来演示算法。在本章的最后一节，我们将提供设置工作环境的指南。这将使您能够探索示例代码并尝试自己的实现。

现在是时候动手实践，按照以下步骤设置您的工作环境。

## 安装 Visual Studio 2022

Microsoft Visual Studio (MSVS) 是一种集成开发环境 (IDE)，可用于创建、编辑、调试和编译 C++ 代码。安装前，您应拥有一个 Microsoft 帐户。

要安装 MSVS，您可以访问官方网站（http://visualstudio.microsoft.com/vs/）并下载 Visual Studio 2022 (VS2022) Community 版安装包。网站应该如下所示：



![](img/175d555d71dc6eb73bedfa229b3f8dfe_37_0.png)

图 1.2 – 从 Microsoft 下载 VS2022

安装 VS2022 时，请确保启用“使用 C++ 的桌面开发”模块，以便与 IDE 一起安装 C++ 编译器。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_37_1.png)

图 1.3 – 安装带有 C++ 编译器的 VS2022 IDE

接下来，让我们从 GitHub 下载 Knight。

## 从 GitHub 下载 Knight 解决方案

你可以将 Knight 解决方案从 GitHub 仓库（https://github.com/PacktPublishing/Practical-C-game-Programming-with-Data-Structures-and-Algorithms）克隆到本地计算机上的一个文件夹中，例如 C:\Knight。

克隆的根文件夹包含以下子文件夹和文件：

- /.git: 包含 Git 版本控制信息
- /Knight: 包含 Knight 和演示项目
- /raylib: 包含 raylib 库
- /resources: 包含将用于演示的 3D 模型、图像、音频资源等
- .gitignore: 指定版本控制系统应忽略哪些文件和目录
- License: 包含许可证信息
- README.md: 包含关于仓库的 README 信息

在 Visual Studio 中，打开 <Install Folder>/Knight/Knight.sln，生成解决方案，然后按播放按钮运行 Demo1。它应该打开游戏窗口并显示游戏场景。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_38_0.png)

图 1.4 – Demo1 截图

使用鼠标左键和右键在角色的 Walk 和 Run 动画之间切换。

接下来，我们将深入探讨本演示中使用的图形库和 SDK，以及其源代码。让我们先解释一下本演示中使用的图形库 raylib。

## 使用 raylib 图形库

raylib 是一个用 C 编写的简单、免费开源的编程库，主要用于视频游戏开发。它支持创建 2D 和 3D 游戏以及图形应用程序，提供广泛的函数和实用工具，用于图形处理、输入管理、音频集成和物理模拟。

raylib 轻量且跨平台，兼容 Windows、macOS、Linux 及其他操作系统。其简单性使其适合各级开发者使用，并有清晰的 API 文档和实用示例支持。虽然缺乏花哨的界面、可视化辅助工具和 GUI 工具，但 raylib 通过强大的代码示例和全面的功能弥补了这一不足。

本书提供的游戏引擎 Knight 和示例均基于 raylib 开发。当你从此书的 GitHub 仓库检出示例项目时，raylib 已集成到下载的包中并配置完善。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_39_0.png)

## 附加资源

如果你想进一步探索 raylib，可以从其仓库下载：https://github.com/raysan5/raylib。官方 raylib 示例也可访问：https://www.raylib.com/examples.html。

以下截图显示了 raylib 的主页：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_40_0.png)

图 1.5 - 访问 raylib.com 主页

在了解 raylib 及其图形渲染功能后，我们现在准备好探索专为本书示例开发的自定义图形 SDK Knight 了。

## 介绍 Knight

Knight 是一个基于 raylib 构建的用 C++ 编写的面向对象编程（OOP）封装库。作为更高级的引擎层，Knight 提供了增强的游戏开发工具，旨在通过抽象掉 raylib 特定的渲染细节来简化你的流程。让我们来查看 Knight 包含的新功能。

## Knight 中的新增功能

除了 raylib 的基本渲染和低级操作外，Knight 还引入了更高级的概念和工具。这些包括围绕 Start、Update、DrawFrame 和 EndGame 函数构建的精简游戏流程结构。Knight 还定义了 Scene、SceneObject 和 ObjectComponent 等关键概念，以便创建分层场景。

接下来，让我们开始了解游戏流程结构。

## 介绍游戏流程结构

Knight 采用非常简单的结构设计，仅包含最基本的游戏流程元素。使用 Knight 很简单：你只需继承 Knight 类并重写其四个成员函数：Start、Update、DrawFrame 和 EndGame。下面的流程图说明了这四种策略在游戏流程中是如何相互关联的：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_41_0.png)

图 1.6 - Knight 游戏流程结构

流程图中的节点代表成员函数：

- Start 函数用于初始化游戏，包括生成场景对象、设置场景相机、配置光照效果等。
- Update 函数负责处理游戏逻辑，例如处理玩家输入、非玩家角色（NPC）行为、碰撞检测、交互、网络通信等。
- DrawFrame 函数根据当前场景状态绘制所有 2D 图像和 3D 网格，以可视化游戏帧。
- EndGame 函数负责在游戏关闭前销毁场景对象、释放资源、释放内存并恢复游戏状态。

以下代码片段演示了 Demo1 类如何扩展 Knight 类并重写四个成员函数：

```
#pragma once
#include "Knight.h"
class Demo1 : public Knight
{
public:
    void Start() override;
    void EndGame() override;
protected:
    void Update(float ElapsedSeconds) override;
    void DrawFrame() override;
};
```

基于新类成员函数的声明，你可以编写代码来实现这些函数。实现的主要任务是构建游戏场景。游戏场景由按层级树结构排列的场景对象组成。

## 介绍 Scene、SceneObject 和组件

Knight 引入了场景的概念，表示一个包含各种场景对象的游戏世界。这些对象按层级树结构组织，每个对象可以有多个子对象，子对象会随其父对象一起移动、缩放和旋转。这种结构允许高效地管理和转换游戏世界中的对象。

在游戏场景中，所有对象都必须添加到层级结构中，从一个包含所有其他场景对象的单个根对象开始。此根对象充当基础，确保游戏场景具有清晰且有条理的结构。

场景角色扩展了场景对象，并包含处理其缩放、位置和旋转的转换信息。子角色根据其父对象计算相对转换，提供一致的世界转换数据。

场景对象还可以通过多个组件进行增强，例如相机、模型、基本图形、精灵、效果等。这些组件为场景对象添加功能和视觉元素，从而能够创建复杂且动态的游戏场景。

通过使用这种层级结构和组件系统，Knight 为游戏开发提供了一个灵活且强大的框架。请参阅图 1.7 以查看 Demo1 项目的场景结构：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_43_0.png)

图 1.7 - Demo1 场景结构

构建场景后，游戏将如截图所示（见图 1.4）。当城堡旋转时，连同它一起，子对象——Cube、Cylinder、Sphere 和 Cone——将围绕城堡旋转。

现在你已经了解了 Demo1 的外观，让我们揭开细节，深入探讨 Demo1 的源代码。

## 探究 Demo1.cpp

Demo1 是一个演示如何使用 Knight 引擎创建游戏场景并添加场景对象的项目。在本项目中，创建并添加了八个场景对象到场景中：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_44_0.png)

图 1.8 - Demo1 场景和场景对象

- 主相机是一个位于坐标 (60, 60, 60) 的透视相机，并指向目标坐标 (0, 10, 0)。图 1.8 是从相机视角拍摄的截图，因此相机本身在图像中不可见。

## 注意

坐标表示 3D 空间中的位置，每个分量（X、Y、Z）代表一个空间轴。详细说明如下：

- X 坐标 (60)：沿水平轴（左右）的距离
- Y 坐标 (60)：沿垂直轴（上下）的距离
- Z 坐标 (60)：沿深度轴（前后）的距离

坐标单位取决于场景的比例，例如米、厘米或像素。





- 2. Castle 是一个带有模型组件的场景角色，该模型组件加载城堡模型。
- 3. Cube 是一个带有立方体组件的场景角色。
- 4. Sphere 是一个带有球体组件的场景角色。
- 5. Cylinder 是一个带有圆柱体组件的场景角色。
- 6. Cone 是一个带有圆锥体组件的场景角色。
- 7. Plane 是一个带有平面组件的场景角色。
- 8. Character 是一个带有模型组件的场景角色，该模型组件加载机器人模型和角色的动画。

这里，Cube、Sphere、Cylinder 和 Cone 对象是 Castle 的子对象，因此它们会随着城堡的旋转而围绕城堡旋转。

在运行游戏时，玩家可以使用鼠标的左键和右键在角色的行走（Walk）和奔跑（Run）动画之间切换。城堡的旋转速度会调整以匹配所选动画。

## 实现 main() 函数

众所周知，main() 函数是 C++ 程序的入口点。要开始，我们需要创建一个名为 KnightDemo1 的 Demo1 类实例。然后，我们调用 KnightDemo1 的 Start() 和 GameLoop() 方法。最后，在退出游戏时，我们使用 delete 命令释放 KnightDemo1 实例分配的内存。

以下代码片段展示了基于 Knight 引擎编写 C++ 游戏代码是多么简单：

```
int main(int argc, char* argv[])
{
    Demo1* KnightDemo1 = new Demo1();
    KnightDemo1->Start();
    KnightDemo1->GameLoop();
    delete KnightDemo1;
    return 0;
}
```

接下来，让我们查看 Knight::Start() 函数的实现。

## 重写 Knight::Start() 函数

Knight 的子类 Demo1 应该重写 Start() 函数，Start() 中的主要任务是初始化游戏。这涉及创建所有场景对象并将它们添加到场景中。

在添加场景对象之前，我们想介绍三个有用的引擎变量：

- _Scene 变量表示游戏的当前场景，Knight 启动时默认会实例化它。你可以创建多个场景，并指定其中任何一个作为当前场景。
- ShowFPS 标志在游戏屏幕左上角显示游戏的帧率（参见图 1.8）。

要创建并向场景添加新的场景对象，可以调用模板函数 CreateSceneObject 并指定要创建的场景对象类型。以下两行代码创建一个透视相机和一个场景角色：

```
_Scene->CreateSceneObject<PerspectiveCamera>("Camera");
_Scene->CreateSceneObject<SceneActor>("Castle");
```

CreateSceneObject 的唯一参数是新对象的名称。

我们可以创建并向场景对象附加组件。例如，添加加载城堡模型的模型组件将在场景中渲染城堡。每个场景对象可以包含多个组件，但每种类型的组件都是互斥的。

调用 SceneObject::CreateAndAddComponent() 模板函数可以将组件附加到场景对象。以下代码片段创建一个 modelActor 对象，然后创建一个 modelComponent 并将组件添加到 modelActor 对象：

```
modelActor =
_Scene->CreateSceneObject<SceneActor>("Castle");
ModelComponent* modelComponent =
modelActor->CreateAndAddComponent<ModelComponent>();
modelComponent->Load3dModel(
"../../resources/models/obj/castle.obj",
"../../resources/models/obj/castle_diffuse.png");
```

向场景对象添加组件的另一种方法是先创建组件实例，然后调用 SceneObject::AddComponent()。以下代码片段演示了如何向 cubeActor 添加一个新的 cubeComponent：

```
cubeActor = new SceneActor("Cube");
cubeComponent* cubeComponent = new CubeComponent();
cubeActor->AddComponent(cubeComponent);
```

> **注意**
> 一旦将组件添加到对象中，当对象被销毁时，该组件也会被销毁。当场景本身被销毁时，场景对象也会被销毁。

## 重写 Knight::Update() 函数

游戏逻辑在 Update(float ElapsedSeconds) 函数中管理，其中 ElapsedSeconds 参数表示帧之间经过的秒数。在 Demo1 中，它执行两项任务：根据鼠标按钮按下情况设置角色动画，并递增 y 角度以旋转城堡。

要获取角色模型组件的指针，可以调用 GetComponent 模板函数：

```
ModelComponent *characterModel =
characterActor->GetComponent<ModelComponent>();
```

你可以调用 GetAnimationIndex 和 SetAnimation 函数来获取当前角色动画索引（动画索引是引用角色动画系统中特定动画剪辑的数值标识符）并设置当前角色动画。

以下代码演示了如何在角色的行走（Walk）和奔跑（Run）动画之间切换，其中索引 6 和 10 表示两个动画状态：

```
int animIndex = characterModel->GetAnimationIndex();
if (IsMouseButtonPressed(MOUSE_BUTTON_RIGHT) &&
animIndex == 6)
{
characterModel->SetAnimation(6);
spinSpeed = 20.0f;
}
if (IsMouseButtonPressed(MOUSE_BUTTON_LEFT) &&
    animIndex == 10)
{
    characterModel->SetAnimation(10);
    spinSpeed = 10.0f;
}
```

更改场景角色的缩放、位置或旋转值可以调整大小、移动或旋转场景对象。例如，每帧减小 modelActor 的 y 轴角度会导致模型角色旋转：

```
modelActor->Rotation.y -= ElapsedSeconds * spinSpeed;
```

虽然 Demo1 重写了 Knight 的 DrawFrame 和 EndGame 函数，但它不执行任何额外的进程。因此，如果你不打算添加额外的进程，则没有必要重写父类函数。

你现在可以查看完整的 Demo1.cpp 代码，以了解如何使用 Knight 开发更多演示。

Demo1.cpp 代码的完整源代码可在此处找到：

- 1. main 函数实例化演示，调用 Start 函数和 GameLoop 函数（后者反复调用演示的更新函数），并在程序结束时最终销毁演示实例：

```
#include "Knight.h"
#include "Demo1.h"
PerspectiveCamera* camera;
SceneActor* cubeActor, sphereActor;
SceneActor* cylinderActor, coneActor;
SceneActor* modelActor, characterActor;
float spinSpeed = 10.0f;
int main(int argc, char* argv[])
{
    Demo1* KnightDemo1 = new Demo1();
    KnightDemo1->Start();
    KnightDemo1->GameLoop();
    delete KnightDemo1;
    return 0;
}
```

- 2. Start 函数首先添加相机、城堡和四种形状（立方体、球体、圆柱体和圆锥体）来初始化游戏：

```
void Demo1::Start()
{
    __super::Start();
    ShowFPS = true;
    camera = _Scene->CreateSceneObject<PerspectiveCamera>(
        "Camera");
    camera->Position = Vector3{ 60, 60, 60 };
    camera->CameraMode = CameraMode::CAMERA_FIRST_PERSON;
    camera->Target = Vector3{ 0, 10, 0 };
    modelActor = _Scene->CreateSceneObject<SceneActor>(
        "Castle");
    ModelComponent* modelComponent =
        modelActor->CreateAndAddComponent<ModelComponent>();
    modelComponent->Load3DModel(
        "../../resources/models/obj/castle.obj",
        "../../resources/models/obj/castle_diffuse.png");
    CubeComponent* cubeComponent = new CubeComponent();
    cubeComponent->SetColor(RED);
    cubeActor = new SceneActor(_Scene, "Cube");
    cubeActor->SetParent(modelActor);
    cubeActor->Position = Vector3{ 40, 0, 0 };
    cubeActor->AddComponent(cubeComponent);
    cubeComponent->Size = Vector3{ 10, 10, 5 };
    sphereActor = _Scene->CreateSceneObject<SceneActor>(
        "Sphere", modelActor);
    sphereActor->Position = Vector3{ -40, 0, 0 };
    SphereComponent* sphereComponent =
        sphereActor->CreateAndAddComponent<SphereComponent>();
    sphereComponent->SetColor(BLUE);
    sphereComponent->Radius = 5.0f;
    cylinderActor = _Scene->CreateSceneObject<SceneActor>(
        "Cylinder", modelActor);
```





```
cylinderActor->Position = Vector3{ 0, 0, 40 };
CylinderComponent* cylinderComponent =
cylinderActor->CreateAndAddComponent<CylinderComponent>();
cylinderComponent->SetColor(GREEN);
cylinderComponent->Radius = 5.0f;
cylinderComponent->Height = 5.0f;
coneActor = _scene->CreateSceneObject<SceneActor>(
    "Cone", modelActor);
coneActor->Position = Vector3{ 0, 0, -40 };
ConeComponent* coneComponent =
coneActor->CreateAndAddComponent<ConeComponent>();
coneComponent->SetColor(BROWN);
coneComponent->Radius = 5.0f;
coneComponent->Height = 5.0f;
```

- 3. Start 函数的第二部分将地面平面和角色添加到场景中：

```
SceneActor* plane =
    _scene->CreateSceneObject<SceneActor>("Plane");
plane->Position = Vector3{ 0, -5, 0 };
plane->Scale = Vector3{ 100, 1, 100 };
PlaneComponent* planeComponent =
plane->CreateAndAddComponent<PlaneComponent>();
planeComponent->SetColor(DARKGREEN);
characterActor =
    _scene->CreateSceneObject<SceneActor>("Character");
characterActor->Scale = Vector3{ 3.0f, 3.0f, 3.0f };
characterActor->Position.z = 30.0f;
characterActor->Rotation.y = 90.0f;
ModelComponent* animModelComponent =
characterActor->CreateAndAddComponent<ModelComponent>();
animModelComponent->Load3DModel(
    ".../resources/models/gltf/robot.glb");
animModelComponent->SetAnimation(10);
characterActor->AddComponent(animModelComponent);
}
```

- 4. Update 函数处理玩家输入以更改角色动画。

```
void Demo1::Update(float ElapsedSeconds)
{
    ModelComponent *characterModel =
        characterActor->GetComponent<ModelComponent>();
    int animIndex = characterModel->GetAnimationIndex();
    if (IsMouseButtonPressed(MOUSE_BUTTON_RIGHT) &&
        animIndex != 6)
    {
        characterModel->SetAnimation(6);
        spinSpeed = 20.0f;
    }
    if (IsMouseButtonPressed(MOUSE_BUTTON_LEFT) &&
        animIndex != 10)
    {
        characterModel->SetAnimation(10);
        spinSpeed = 10.0f;
    }
    modelActor->Rotation.y -= ElapsedSeconds * spinSpeed;
    super::Update(ElapsedSeconds);
}
```

现在，你应该准备好通过实际游戏开发示例，深入了解本书中介绍的算法。

## 摘要

本书的第一章作为基础性介绍，旨在为你提供深入后续章节并掌握游戏开发所需的先决条件。它首先阐明了本书的目标，概述了它将如何助力你成长为一名熟练的游戏开发者。本章强调使用 C++，并指出其在阐释全书所讨论的概念和实现方面的适用性。

本章的核心是介绍全书用于呈现算法的格式。随后，我们介绍了 raylib（一个开源图形库）和 Knight（由作者开发的易于使用的面向对象游戏引擎）。我们讨论了 Knight 的结构和基础知识，强调其通过实际操作示例简化游戏开发的作用。这包括对 Demo1 的深入探索，Demo1 是一个演示项目，展示了引擎的功能，并作为其应用的具体示例。

本章的最后一部分是一份关于设置开发环境的全面指南，确保你能够无缝访问和查看演示项目的源代码，从而增强你对算法及其在游戏开发中实际应用的理解。

总体而言，第一章奠定了坚实的基础，使你能够自信而清晰地进入后续章节。

在下一章中，你将获得将基本数据结构及相关算法应用于游戏开发场景的实践经验。

# 2 数据结构实战：构建游戏功能

数据结构用于组织数据，以便高效访问和处理。数据本身只是原始信息；要解决问题或实现目标，你需要应用一种称为算法的逐步过程。

与其他任何计算机程序一样，视频游戏由一组数据结构以及作用于它们的算法组成。

想象一个典型的视频游戏战斗场景，你控制一个玩家角色与一群 NPC 怪物战斗。这些怪物本质上只是带有属性（如生命值 HP）的数据。然而，正是算法驱动怪物去寻找最近的玩家控制的英雄，并在靠近时发起攻击。在视频游戏中，数据和算法必须协同工作才能创造有趣的体验。我们安排和存储这些数据的方式——通过数据结构——在提高算法效率方面起着至关重要的作用。

本章将重点介绍创建简单可玩游戏所需的最常见数据结构（是的，你将在本章就完成一个可玩游戏）。

在本章中，我们将涵盖以下主要主题：

- 游戏中的数据结构与算法
- 破解游戏截图的秘密
- 评估数据结构与算法
- 集合的基本数据结构
- 顺序很重要 – LIFO 和 FIFO

本章结束时，你将能够使用所学的数据结构实现一个一对一格斗的简单游戏。

## 技术要求

在下载/克隆示例项目之前，请参考第一章中的技术要求。

本章介绍的所有数据结构演示均可在 GitHub 项目 https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight 中访问，具体位于以下项目名称下：

| 项目名称 | 描述 |
|---|---|
| Demo2a | 此项目实现了多个不同的 Entity 类，用于表示玩家、敌人和地形。 |
| Demo2b | 此项目演示了如何在添加/移除实体时防止实际的数组插入和删除。 |
| Demo2c | 此项目演示了如何使用 std::vector 实现数组。 |
| Demo2d | 此项目将敌人实现为列表而不是数组。 |
| Demo2e | 此项目演示了如何使用 std::stack 实现一个简单的弹出式 UI 系统。 |
| Demo2F | 此项目使用本章介绍的多种数据结构实现了一个简单的格斗游戏。 |

表 2.1 – 本章使用的项目

## 游戏中的数据结构与算法

为了了解数据结构如何应用于游戏开发以及哪些数据结构适用于特定的游戏开发场景，我们发现最直观的方法之一是观察游戏的视觉效果。

我们希望从略有不同的角度开启学习之旅。与大多数教科书那样逐一列举每种流行的数据结构不同，请想象你想要创建的游戏的精彩截图，或者简单地查看尽可能多的视频游戏截图。根据你在这些截图中观察到的内容，考虑以下问题：

- 要让该截图像真实游戏一样运行，你需要哪种数据结构？
- 操作截图背后的数据需要哪种算法？

让我们一起梳理识别视频游戏开发所需数据结构的思考过程。

## 破解游戏截图的秘密

通过简单查看图 2.1 中的示例赛车游戏截图，让我们尝试识别图像中的关键视觉元素。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_55_0.png)

图 2.1 – 典型赛车游戏的截图

对于经常玩视频游戏的人来说，你的大脑会自动开始寻找诸如主要玩家角色和其他 NPC 之类的事物；或者如果你熟悉数字绘画程序，你可以轻松地将任何视频游戏截图分解为各种视觉元素，如图 2.2 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_56_0.png)

图 2.2 – 截图中发现的视觉元素

那么，另一种完全不同的 2D 消除三连英雄卡牌战斗游戏呢？

![](img/175d555d71dc6eb73bedfa229b3f8dfe_56_1.png)

图 2.3 – 消除三连卡牌战斗益智游戏中发现的视觉元素





## 电子游戏中常见的实体

我们能在不同的电子游戏截图中识别出哪些类型的实体？

![](img/175d555d71dc6eb73bedfa229b3f8dfe_57_0.png)

图 2.4 - 赛车游戏截图中识别出的实体

那动作角色扮演类 MMO 呢？

![](img/175d555d71dc6eb73bedfa229b3f8dfe_58_0.png)

图 2.5 - 3D MMORPG 中识别出的实体

现在，让我们深入了解这些主要的实体类型，以便更好地理解它们：

- **玩家实体**：这会响应玩家的输入。有些游戏，例如策略游戏或三消益智游戏，可能没有可见的玩家实体。但是，玩家实体仍然可以存在以处理交互。
- **NPC 实体**：这些角色通常由预定义行为控制，范围从脚本命令到状态机，或者更复杂的 AI。
- **道具实体**：这些是场景中没有主要游戏玩法目的或仅仅是装饰性的对象。如果赛道旁边有欢呼的人群，那些观众就是道具实体。
- **场景/地形实体**：**场景**是容纳玩家角色、NPC 和道具的物理环境。在许多 3D 动作游戏中，**地形**或室内建筑结构充当场景。在 2D 三消益智游戏中，三消棋盘充当场景。在卡牌对战游戏中，桌子是容纳玩家和对手牌组的场景。

你几乎可以在网上找到的任何游戏截图中发现这些类型的实体。当我们用 C++ 开发游戏时，需要考虑哪些数据结构能让程序更轻松地处理它们。

### 定义 Entity C++ 类

如果我们创建一个 C++ 类来实现 *实体*，Knight 的 SceneActor 将成为这个 Entity 类的一部分，而 Entity 类的其余部分将实现该实体的游戏逻辑。

例如，NPC 实体会有一个 SceneActor 来在屏幕上将其可视化渲染，但它还需要处理交互，例如当玩家点击 NPC 时开始对话以提供下一个任务。

让我们开始使用 C++ 来表示 Entity 的数据结构：

```
class Entity {
public:
    virtual void Create(Scene* pScene, Entity* pParent) = 0;
    virtual void Update(float elapsedTime);
    SceneActor* Actor;
};
```

在前面的代码中，Entity 的基本基类包含一个 Actor，即负责渲染其图形表示（例如 3D 模型或 2D 精灵）的 SceneActor 实例。它还定义了两个关键函数：

- **Create()**: 一个抽象虚函数，必须由派生类实现。该函数负责创建和初始化实体。它应该处理 SceneActor 的创建/加载，并初始化执行该实体游戏逻辑所需的数据。
- **Update(elapsedTime)**: 一个虚函数，可以被重写以实现实体的行为逻辑。elapsedTime 参数表示自上次调用 Update() 函数以来的时间差。在重写默认的 Update() 方法时，重要的是在重写中调用基类版本的 Update()，以确保功能正确：

```
void MyEntity::Update(float diff) {
    __super::Update(diff);
    //the rest of your customized logic
}
```

现在我们可以扩展基础 Entity 类，以适应各种类型实体的不同需求：

```
class PlayerEntity : public Entity {
public:
    void Create(Scene* pScene, Entity* pParent) override;
};
// class EnemyEntity : public Entity ... (too)
// class TerrainEntity : public Entity ...
// class PropEntity : public Entity ...
```

在 Demo2a 项目中，我们还将 SceneActor 创建代码移到了 Entity 类的 Create() 函数中。这允许每个派生的 Entity 类执行其自身特定的初始化。以下是 Entities.cpp 中实体初始化的示例：

```
void PlayerEntity::Create(Scene * pScene, Entity* pParent){
    Actor = pScene->CreateSceneObject<SceneActor>("Player");
    Actor->Scale = Vector3{ 3.0f, 3.0f, 3.0f };
    Actor->Position.z = 30.0f;
    Actor->Rotation.y = 180.0f;
    //...
}

void TerrainEntity::Create(Scene* pScene, Entity* pParent)
{
    Actor = pScene->CreateSceneObject<SceneActor>("Terrain");
    //...
}
```

在前面的代码片段中，PlayerEntity 和 TerrainEntity 都继承自基础 Entity 类，但每个都有自己专门的 Create() 函数。EnemyEntity 和 PropEntity 类也采用相同的方法。

在定义了所有这些实体后，我们现在可以重构第 1 章的示例项目以开始使用实体。新的 Demo2a 应用类包含四个不同的 Entity 类：

```
class Demo2a : public Knight
{
    // ...
    PlayerEntity* player;
    EnemyEntity* enemy;
    TerrainEntity* terrain;
    PropEntity* prop;
// ...
void InitEntities();
```

InitEntities() 实用函数是一个私有函数，由 Start() 函数调用以创建和初始化前面的实体：

```
void Demo2a::InitEntities()
{
    terrain = new TerrainEntity();
    terrain->Create(_Scene, NULL);
    player = new PlayerEntity();
    player->Create(_Scene, terrain);
    // ... continue initialize other entities
}
```

在所有初始化完成后，在应用程序运行期间，我们将从 Demo2a 应用类的 Update() 函数中调用所有实体的 Update() 方法。这允许每个实体处理其自身的逻辑：

```
void Demo2a::Update(float ElapsedSeconds){
    player->Update(ElapsedSeconds);
    enemy->Update(ElapsedSeconds);
    prop->Update(ElapsedSeconds);
    terrain->Update(ElapsedSeconds);
    _super::Update(ElapsedSeconds);
}
```

运行 Demo2a 项目，查看我们的玩家、地形、敌人和道具实体的实际效果。在图 2.6 中，玩家实体使用一个不断执行跑步动画的机器人模型，地形是一个简单的平台，地形上的道具实体是一口井，敌人实体由一个绿色幽灵表示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_62_0.png)

图 2.6 - 渲染 PlayerEntity、PropEntity 和 EnemyEntity

现在，代码中存在一个问题；游戏通常不止一个 NPC 和不止一个道具。事实上，有些游戏具有包含数百个道具和敌人的复杂场景。为了管理这一点，我们需要一个集合数据结构来保存实体组。这就是不同类型的数据结构发挥作用的地方。

## 评估数据结构和算法

现在，我们需要找到一种方法来管理我们的实体集合。在过去几十年中发明了如此多不同的数据结构，我们如何评估一个数据结构是否适合我们的需求？

有些基本数据结构是为通用用途设计的，而另一些则是为解决特定场景并在这些预期情况下表现更好而创建的。正如你可能猜到的，没有一种万能的解决方案。一般经验法则是为你的特定用例选择最高效的数据结构。

## 衡量数据结构的效率

复杂性和可扩展性是确定哪种数据结构对我们的用例最高效时需要考虑的两个主要因素。




## 复杂度的度量

如何度量给定数据结构的复杂度？我们通常需要在时间、空间和实现复杂度之间权衡最佳平衡：

- 时间复杂度：良好的数据结构应允许操作（如插入、删除和搜索）快速执行。这些操作的时间复杂度应适合问题领域。

- 空间复杂度：数据结构应高效利用内存或临时存储。在内存受限的环境（如手机或掌上游戏设备）中，最小化空间复杂度尤为重要。

- 实现复杂度：数据结构应易于实现、理解和使用。虽然复杂的数据结构可能提供强大功能，但也可能难以维护或调试。

## 可扩展性的度量

在大型多人在线游戏等游戏中，可扩展性是一个需要考虑的关键因素：

- 随规模的性能：良好的数据结构应在数据规模增长时保持强劲性能。它应能处理大型数据集，而不会显著降低性能。

- 适应性：数据结构应足够灵活，以适应数据大小或结构的变化。例如，虚拟世界应能处理玩家频繁加入和离开游戏世界的情况。

选择合适的数据结构通常需要根据用例的具体需求和数据特征，在上述因素之间取得平衡。执行环境也会影响你的最终决定。例如：

- 如果游戏预期在 CPU 性能较弱的机器上流畅运行，时间复杂度在选择数据结构时成为更具决定性的因素，因为高效处理至关重要。

- 如果游戏运行在内存充足的设备上，空间复杂度可能不那么关键，从而在其他方面提供更大的灵活性。

在设计数据结构时，没有绝对的 *最佳* 选择。所有选项通常都是基于游戏需求、执行环境和开发复杂度等因素的权衡。

接下来，让我们学习如何从数学角度理解算法复杂度。

## Big O：度量数据结构和算法的效率

理解算法性能对于高度交互的实时应用（如视频游戏）至关重要，尤其是那些需要可扩展性的游戏。我们在这里关心的是如何对算法在处理越来越多的数据时的性能进行分类。

**Big O 表示法**是一种用于描述算法性能或复杂度的数学概念。它提供了算法所需时间或空间的上界，作为输入大小（通常表示为 n）的函数。

Big O 表示法帮助我们对不同算法的效率进行分类，并理解它们如何随更大的数据输入而扩展。有几种常用的 Big O 表示法用于描述算法效率：

- 常数时间 – O(1)：无论输入大小如何，算法执行所需时间相同。

- 对数时间 O(log n)：随着输入大小增加，时间复杂度以对数方式增长。这通常出现在使用分治法反复将问题分为两半的算法中。

- 线性时间 O(n)：时间复杂度随输入大小线性增长。如果输入大小翻倍，所需时间也翻倍。

- 线性对数时间 O(n log n)：时间复杂度是线性增长和对数增长的组合。这在高效排序算法中很常见。

- 平方时间 O(n^2)：时间复杂度随输入大小以平方方式增长。如果输入大小翻倍，所需时间增加四倍。

- 指数时间 O(2^n)：输入中每增加一个元素，时间复杂度就翻倍。这在探索所有可能组合的算法中很常见。

图 2.7 展示了 Big O 表示法各类别的性能差异示意：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_65_0.png)

图 2.7 – 不同 Big O 表示法的比较

右侧图表不包括 O(n^2) 和 O(2^n)，以便更轻松地比较其余性能类别。稍后，当我们开始介绍各个数据结构时，我们将使用 Big O 表示法评估其速度效率。

在下一节中，我们将从集合的最基本数据结构开始，介绍一些更高级的变体。

## 集合的基本数据结构

承接上一节中的 Demo2a 应用程序类，我们需要某种数据结构来存储一堆敌人和道具。为此目的可能适用的两种基本数据结构是：数组和列表。

### 数组

数组是一种线性数据结构，用于存储排列在相邻内存空间中的一系列数据元素。数组中的每个数据元素都可以直接使用索引访问，该索引表示其在数组中的位置。

当你需要将多个相同类型的项目存储在一起并通过索引快速访问它们时，通常会使用数组。其 Big O 表示法中的性能为 O(1)，这意味着无论数组大小如何，都不影响访问其中任何元素的速度。

数组的大小在创建后固定，这意味着它不能动态调整大小。由于其简单性和访问元素的高效性，数组被广泛使用。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_66_0.png)

图 2.8 - 数组中的数据存储在连续内存位置

现在，假设场景中最多始终有五个敌人。我们可以如下使用数组来存储敌人实体：

```
#define MAX_NUM_ENEMIES 5
EnemyEntity enemies[MAX_NUM_ENEMIES];
```

在声明上述数据结构后，下一步是学习如何使用它。

### 数组的常见操作

对数组执行的几种常见操作包括访问特定数据元素、枚举元素以及插入或删除特定元素。

### 访问特定元素

在三消卡牌战斗游戏截图中，玩家始终可以将最多五张英雄卡放置在底部的战斗位置。这意味着战斗开始时英雄的数量和位置始终是预先确定的。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_67_0.png)

图 2.9 - 将英雄团队角色存储为数组

以下代码片段演示了使用 Knight 的一种可能实现：

```
PlayerEntity PlayerHeroes[MAX_NUM_CARDS];
EnemyEntity Enemies[MAX_NUM_ENEMIES];
```

现在我们可以将 PlayerEntity 数组的每个元素分配给每个玩家英雄位置：

```
#define LEFT_MOST_HERO 0
#define MID_LEFT_HERO 1
#define CENTER_HERO 2
#define MID_RIGHT_HERO 3
#define RIGHT_MOST_HERO 4
```

我们可以简单地使用索引访问中心位置的 PlayerEntity：

```
PlayerHeroes[CENTER_HERO].Actor->Scale = Vector3{ 3.0f, 5.0f, 3.0f };
```

数组基于索引的快速访问使其非常适合需要快速随机数据访问的应用程序。

### 枚举数组中的元素

由于数组中的元素可以通过索引轻松访问，我们需要使用循环枚举所有索引，以便按任何想要的方向遍历整个数组。以下代码片段枚举数组中的所有 EnemyEntity：

```
for(int i=0;i< MAX_NUM_ENEMIES; i++)
enemies[i].DoSomething();
```

性能显然随数组大小而扩展，因此遍历数组是 O(n) 操作。在数组中搜索特定元素也适用相同的 O(n)——最坏的情况是你只在数组的最后一个元素中找到该元素。

### 元素的插入和删除

如果我们想将元素插入数组，所有后续元素都必须移动以容纳新元素，如图 2.10 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_68_0.png)

图 2.10 - 将新元素插入数组

删除操作也是如此；删除元素后的所有元素都需要移动以填补空缺。

如果数组包含数百或数千个元素，插入和删除操作需要移动许多元素。这是使用数组存储需要频繁插入或删除的数据的一个显著缺点。

然而，与许多其他更复杂、所谓更灵活的数据结构相比，数组仍然具有优势：

- 直接访问：你可以直接访问数组中的任何元素。

- 数据局部性：数组中的元素紧密地排列在连续内存位置中，这提供了一种称为数据局部性的硬件优势。现代 CPU 使用缓存内存来加速数据访问，在首次访问时加载一块内存。这使得访问附近的数据快得多，因为它可能已经加载到缓存中了。




在深入探讨其他数据结构之前，让我们再花些时间研究数组，并探讨是否可以最大限度地减少插入和删除操作期间所需的数据复制量。

## 插入/删除与启用/禁用

Demo2b 项目有一种变通方法来防止数组插入和删除。它包含一个玩家英雄，旨在与最多三个敌人战斗：

```
PlayerEntity* player;
EnemyEntity enemies[MAX_NUM_ENEMIES];
TerrainEntity* terrain;
```

然而，在战斗会话期间，敌人的数量可以通过以下方式发生变化：

- 敌人被击败：当玩家击败一个敌人时，被击败的敌人会从数据结构和屏幕中都被移除。

- 敌人重生：如果玩家无法在预定时长内击败所有敌人，游戏可能会在一段时间后重生新敌人加入战斗，我们需要向敌人数组中添加一个新的 EnemyEntity。

要创建战斗会话的基本实现，我们需要为 PlayerEntity 和 EnemyEntity 都添加 HP 值。我们可以将其添加到基类中，目前初始化为默认值 100：

```
class Entity { //...
    int HP;
    Entity();
};
Entity::Entity() { //...
    HP = 100;
}
```

任何 HP 值降至零的实体都被视为死亡。当玩家击败敌人时，我们将被击败敌人的 HP 设为 0。此外，我们需要隐藏这个被击败的敌人，可以使用 Knight 的 API 来实现：

```
Actor->IsActive = false;
```

如果 SceneActor 的 IsActive 设置为 false，它将在渲染帧时被禁用并被忽略。

现在，让我们扩展 EnemyEntity 类以支持 Die() 函数：

```
void EnemyEntity::Die() {
    HP = 0;
    Actor->IsActive = false;
}
```

现在，我们需要一种快速方法来让敌人死亡。为了演示目的，我们只是添加热键来假装已经发起攻击。按数字键 1 会通过调用 Die() 函数让第一个敌人死亡，而按键 2 会对第二个敌人做同样的事情。我们将添加一个 CheckDefeatEnemy() 函数，并在游戏每次调用 Update() 函数时调用它：

```
void Demo2b::Update(float ElapsedSeconds) {
    CheckDefeatEnemy();
    player->Update(ElapsedSeconds);
    for(int i=0; i < MAX_NUM_ENEMIES; i++)
        enemies[i].Update(ElapsedSeconds);
    //... update terrain, etc.
}

bool Demo2b::CheckDefeatEnemy() {
    if (IsKeyPressed(KEY_ONE) && enemies[0].HP > 0)
        enemies[0].Die();
    else if (IsKeyPressed(KEY_TWO) && enemies[1].HP > 0)
        enemies[1].Die();
    else if (IsKeyPressed(KEY_THREE) && enemies[2].HP > 0)
        enemies[2].Die();
    else
        return false;
    return true;
}
```

前面的代码检查按键并对任何活着的敌人调用 Die() 函数。

由于我们的例子中只有三个敌人实体，这个简单的实现足以用于测试。在真实游戏中，敌人通常不会被一击击败；相反，你会对其 HP 造成伤害并检查是否已降至零。

现在，让我们运行 Demo2b 看看它是如何工作的。在这个实现中，我们禁用敌人实体而不是删除它，如图 2.11 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_71_0.png)

图 2.11 – 被击败的敌人实体已被禁用

这种方法在有许多敌人单位的场景中特别有用，例如即时战略游戏，在敌人数组中复制许多 EnemyEntity 以进行插入或移除可能效率低下。

在许多动作游戏中，如果你没有及时击败所有敌人，被击败的敌人可能会重新出现。为了测试目的，我们可以在敌人被击败后设置一个 5 秒倒计时，然后再让它重生（不过在真实游戏中，你可不想让敌人回来得太快，以免让玩家感到沮丧！）。

要实现这一点，我们需要在 EnemyEntity 类中添加一个 Resurrect() 函数和一个用于倒计时的 respawnInterval 变量：

```
class EnemyEntity : public Entity {
public:
    void Resurrect();
private:
    float respawnInterval;
};

void EnemyEntity::Resurrect() {
    HP = 100;
    Actor->IsActive = true; //enable the SceneActor
}
```

由于这个倒计时是按每个敌人单独计算的，它需要在 EnemyEntity 的 Update() 函数中实现，而不是在 Demo2b 的 Update() 函数中：

```
void EnemyEntity::Update(float elapsedTime) {
  if (respawnInterval > 0.0f) { // waiting respawn?
    respawnInterval -= elapsedTime;
    if (respawnInterval <= 0.0f) { // countdown end!
      Resurrect();
    }
  }
}
```

运行代码并尝试按 1、2 或 3。5 秒后，你会看到被击败的敌人重新出现。在这个实现中，我们重用被击败敌人的元素来生成一个新敌人，因此没有实际执行插入或删除操作。

但是，如果单个游戏关卡中只使用 80 到 120 个道具，预先创建一个容量为 5,000 个道具的数组并不理想。在这种情况下，有更好的数据结构解决方案可用。动态数组就是其中一种解决方案。

## 动态数组的标准 C++ 实现

标准 C++ 库包含一个强大的动态数组实现，它比常规数组提供了更多功能。其最强大的功能之一是动态大小，允许数组根据需要增长并容纳更多元素。这个实现就是 std::vector。

Demo2c 项目演示了如何使用 std::vector 为我们之前的示例 Demo2b 实现数组：

```
#include <vector>
class Demo2c : public Knight {
  vector<EnemyEntity> enemies;
};
```

在这里，vector 相比普通数组提供了几个关键优势：它在动态调整容量方面更灵活，在数组边界检查方面更安全，并且更易于使用。

## std::vector 的常见操作

让我们看看使用 std::vector 而不是普通数组时的一些常见操作。

### 访问特定元素

标准库的 vector 重载了 [] 运算符，允许你像访问常规数组一样访问 vector 中的元素：

```
if (IsKeyPressed(KEY_ONE) && enemies[0].HP > 0) enemies[0].Die();
```

### 枚举元素

从 C++11 开始，标准库提供了一种方便的方式来遍历容器：

```
void Demo2c::Update(float ElapsedSeconds) { //...
    for(EnemyEntity& enemy : enemies)
        enemy.Update(ElapsedSeconds);
}
```

一个重要的细节是使用 EnemyEntity& 来获取 enemies vector 中的实际元素实例。

### 插入和删除

尽管我们在 Demo2c 中并没有实际插入任何元素，但使用迭代器可以非常轻松地完成：

```
vector<EnemyEntity>::iterator it = enemies.begin();
enemies.insert(it+2, val); //val is another EnemyEntity
```

在前面的代码中，我们首先为 vector<EnemyEntity> 获取一个迭代器。然后我们使用 it+2 将 val（另一个 EnemyEntity 实例）插入为第三个元素。

元素的删除也很简单：

```
vector<EnemyEntity>::iterator it =enemies.begin()+2;
enemies.erase(it);
```

在前面的代码片段中，我们使用迭代器从 enemies 集合中移除第三个元素。

### 排序

vector 实现还提供了一个方便的 sort() 函数来对 vector 进行排序：

```
std::vector<int> numbers = { 5, 2, 9, 1, 5, 6 };
std::sort(numbers.begin(), numbers.end());
```

这个示例将把 vector 排序为 {1 2 5 5 6 9}。

## 链表

对于我们的 Demo2b 项目，如果我们想要灵活地轻松移除一批敌人并生成几个新敌人，链表可能是更好的数据结构选择。

链表是一种线性数据结构，其中元素不存储在连续的内存位置中。相反，元素通过指针连接，如图 2.12 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_74_0.png)

图 2.12 – 链表使用“Next”指针查找下一个元素

链表可以通过创建一个指向第一个元素的头元素来初始化。每个后续元素包含其数据和指向下一个节点的指针。简单链表只有一个指向下一个元素的指针，最后一个元素的指针设置为 NULL。

链表还有其他变体。双向链表具有两个连接元素的指针：一个指向下一个元素，另一个指向前一个元素，如图 2.13 所示。这允许向前或向后快速遍历。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_74_1.png)

图 2.13 – 双向链表同时连接前一个和后一个元素





在标准 C++ 库中，我们可以使用预定义的 `std::list` 将敌人和道具的集合实现为列表。Demo2d 项目展示了如何将敌人实现为列表而不是数组：

```
list<EnemyEntity> enemies;
```

既然我们将敌人实体存储在列表中，让我们来探索列表操作。

与向量类似，常见的列表操作包括访问单个数据、插入和删除元素以及排序。

### 访问特定元素

由于链表中对元素的唯一引用是前一个元素的 `Next` 指针，因此随机访问任何元素不如通过索引访问数组中的元素那么直接。

标准库使用迭代器来遍历链表中的元素。虽然它本身不提供对特定第 N 个元素的类似索引的直接访问，但你可以使用迭代器逐步前进以到达所需位置：

```
int N = 4;
std::list<int> numbers = {10, 20, 30, 40, 50, 60, 70};
auto it = numbers.begin();
std::advance(it, N); // Now *it contains value 50
```

如你在代码中所见，`std::list` 不像数组那样可以直接访问第 N 个元素。

### 枚举列表中的元素

链表中的元素可以通过从头元素开始并跟随指向下一个元素的引用直到到达列表末尾来遍历。这显然是一个 _O(n)_ 操作，因为所需时间与列表的大小直接相关：

```
for (EnemyEntity& enemy : enemies)
    enemy.Update(ElapsedSeconds);
```

### 插入和删除元素

在链表中插入和删除元素通常是快速操作。该过程涉及遍历到所需位置（耗时 O(n)），然后执行实际的插入或删除操作（耗时 O(1)）。这是因为我们只需要更新相邻元素，而无需移动或移动插入或删除元素后的任何其他数据。

例如，假设我们有一个新的 EnemyEntity em。以下代码片段演示了如何访问列表中的数据元素：

```
enemies.push_front(em); // push enemy at the beginning
enemies.push_back(em); // add enemy at the end
auto it = enemies.begin(); // get an iterator at beginning
std::advance(it, 2); // Move iterator to the 3rd element
enemies.insert(it, em); // insert enemy as the 3rd element
enemies.erase(it); // remove enemy
```

### 排序

在链表中对元素进行排序很高效，因为它只涉及更新指针，而无需交换或移动实际数据。由于 std::list 是双向链表，排序在 O(n log n) 时间内完成，这仍然相对较快：

```
bool compare_hp(const EnemyEntity& first, const EnemyEntity & second) {
    return (first.HP > second.HP);
}
enemies.sort(compare_hp); //sort enemies list by HP value
```

与数组相比，列表在需要频繁插入和删除数据元素的场景中表现更好。

## 顺序很重要 – LIFO 和 FIFO

到目前为止，数组和列表都提供了遍历所有元素的简便方法。但是，在某些情况下，我们不需要枚举所有元素或随机访问它们；相反，我们希望确保元素按特定顺序处理。

在游戏开发中，两种顺序特别重要：LIFO 和 FIFO。

- 后进先出 (LIFO)：该原则用于这样的数据结构，即最后添加的元素是第一个被移除的。它类似于一叠盘子：最后放在顶部的盘子是第一个被拿走的。

- 先进先出 (FIFO)：该原则用于这样的数据结构，即第一个添加的元素是第一个被移除的。它类似于现实生活中的队列，例如一群人等待进入音乐厅。

虽然数组和列表可用于按特定顺序访问数据，但还有其他专门设计用于处理特定访问顺序的数据结构。栈和队列是最常用的这两种数据结构。

## 栈

栈是一种线性数据结构，遵循特定的操作顺序：LIFO。数据只能从栈的一端添加和检索。这些操作通常称为 push（用于添加数据）和 pop（用于检索数据）。图 2.14 演示了栈的工作原理：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_77_0.png)

图 2.14 – 栈在起作用

栈通常使用数组或链表实现，标准 C++ 库通过 std::stack 提供了实现。

你在玩过的几乎每款游戏中都可能遇到过栈的应用。还记得游戏内菜单吗（你可以在游戏过程中按热键打开它以暂停或更改设置）？用户界面——尤其是带有弹出对话框窗口的界面——是栈使用的完美示例。

例如，假设你想从游戏内菜单访问设置以静音游戏声音。UI 导航流程非常适合使用栈：第一个菜单对话框打开子设置对话框，设置对话框打开子声音设置对话框。当你完成更改并关闭声音设置对话框时，它会返回到设置对话框。关闭设置对话框后，会将你返回到主菜单对话框。常见弹出式 UI 的这种行为可以使用栈来实现，以跟踪当前哪个弹出窗口处于活动状态。图 2.15 说明了 UX 流程：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_78_0.png)

图 2.15 – 导航游戏内菜单系统

是时候查看示例代码了 – 打开并运行项目 Demo02e。游戏内菜单默认隐藏。如果玩家按 M 键，它会打开顶级游戏内菜单。显示此菜单后，按 S 键将打开子设置弹出窗口。按 V 键将打开子声音弹出窗口。在每个对话框中，按退格键将返回到上一个弹出窗口。

这段代码说明了如何使用 std::stack 实现如前所述的游戏内 UI 系统。在我们的演示项目中，UI 系统的行为与我们之前看到的实体非常相似：它由一组 2D 图形元素（如窗口面板和按钮）以及处理用户交互的逻辑组成。因此，它与之前示例中的 Entity 类非常相似：

```
class UIPopupManager {
    // ...
    virtual void Create() = 0;
    virtual void Update(float interval);
    virtual void Draw();
    std::stack<UIPopup*> history;
};
```

我们将继续在 Create() 函数中处理 UI 对话框的创建，在 Update() 函数中管理逻辑，并在 Draw() 函数中在屏幕上渲染对话框：

```
void UIPopupManager::Draw() {
    if (history.size()) history.top()->Draw();
}
void UIPopupManager::Update(float interval) {
    if (history.size()) history.top()->Update(interval);
}
```

只有历史栈中最顶层的活动 UIPopup 会调用其 Update() 和 Draw() 函数。这意味着当你打开子弹出窗口时，父弹出窗口实际上被隐藏。但是，当你关闭子弹出窗口时，父弹出窗口会再次显示，因为它成为栈中新的最顶层元素。

我们还定义了一个名为 UIPopup 的类来表示所有类型的实际弹出窗口。这次，我们使用 std::stack 来存储已打开对话框的历史记录。

对于每个对话框弹出窗口，即使它们不同，它们仍然以类似的方式创建、更新和绘制。因此，我们可以定义一个父类来表示各种不同 UI 弹出窗口的基础版本：

```
class UIPopup {
public:
    virtual void Create(UIPopupManager *);
    virtual void Update(float interval) = 0;
    virtual void Draw() = 0;
protected:
    static UIPopupManager* ui_manager;
};
```

你可能会注意到，我们有一个名为 ui_manager 的静态成员变量，用于存储 UIPopupManager 的实例。这是因为我们需要一种方便的方式来访问 UIPopupManager 的成员函数，它创建这些弹出窗口。通常，游戏只有一个 UI 管理器类来管理所有与 UI 相关的行为。





我们还需要一些 UI 特定的功能，而不仅仅是通常的 Entity 类：

```cpp
class UIPopupManager {
public: //...
void Show(UIPopup *);
void Show(const char *popupName);
void Close();
bool IsAnyPopupShown();
virtual UIPopup* GetPopup(const char *name) = 0;
};
```

首先，我们希望能够显示或关闭任何 UI 弹出窗口。我们为 Show() 函数提供了两种实现：一种接受 UIPopup 实例的指针，另一种通过给定名称检索它：

```cpp
void UIPopupManager::Show(UIPopup* pp){
history.push(pp);
}
void UIPopupManager::Show(const char* popupName) {
UIPopup* uip = GetPopup(popupName);
if (uip != NULL) Show(uip);
}
```

Show() 函数基本上只是将弹出窗口推入历史记录栈，并使其成为历史记录栈中的顶部元素。我们将在 UIPopupManager 类的继承实现中处理如何绘制它。

由于我们的实现专注于支持弹出窗口行为，Close() 函数始终通过从历史记录栈中移除它来关闭最近打开的弹出窗口：

```cpp
void UIPopupManager::Close(){
if (history.size() > 0) history.pop();
}
```

我们还有一个方便的函数，IsAnyPopupShown()，它指示当前屏幕上是否正在显示弹出窗口：

```cpp
bool UIPopupManager::IsAnyPopupShown() {
    return (history.size() > 0);
}
```

IsAnyPopupShown() 函数只是检查历史记录栈中是否存在弹出窗口实例。

由于 UIPopupManager 和 UIPopup 仅定义了弹出窗口及其管理器的基本行为，我们现在需要创建实际实现来生成这些弹出对话框并在游戏屏幕上呈现它们。这在 Demo2eUI.cpp 和 Demo2eUI.h 中完成：

```cpp
void InGameDialogue::Draw() {
    Rectangle r;
    if ((GuiWindowBox(CenterRectangle(r, 800, 600), "In Game Menu") == 1){
        mgr->Close();
        return;
    }

    if (GuiButton(CenterRectangle(r, 300, 60), "Settings"))
        mgr->Show(mgr->GetPopup("Settings"));
}
```

前面的代码使用 GuiWindowBox() 绘制 UI 窗口面板，并使用 GuiButton() 在窗口面板中心绘制一个 Settings 按钮。

所有三个弹出窗口：InGameDialogue、SettingsDialogue 和 SoundDialogue 都以类似的方式实现。现在，我们可以将注意力转向 UI 管理器类。我们创建了一个新类，Demo2eUIManager，它从基类 UIPopupManager 继承，以实现我们项目特定版本的弹出 UI 管理器。

首先，我们将在 Demo2eUIManager 中拥有上述三个弹出窗口：

```cpp
class Demo2eUIManager : public UIPopupManager {
    InGameDialogue Menu;
    SettingsDialogue Settings;
    SoundDialogue Sound;
};
```

因此，我们也可以提供 GetPopup() 函数的实现，以按名称检索弹出窗口：

```cpp
UIPopup* Demo2eUIManager::GetPopup(const char* name){
    if (!strcmp(name, "Menu")) return &Menu;
    else if (!strcmp(name, "Settings")) return &Settings;
    else if (!strcmp(name, "Volume")) return &Sound;
    return NULL;
}
```

使用名称来定位我们想要的对象是一种简单但不理想的方法；不过，目前这已经足够了。

接下来，我们需要呈现最顶层（当前活动）的弹出窗口。这就是 UI 元素与我们之前使用过的实体不同的地方。在大多数视频游戏中，UI 元素存在于游戏世界之外，并且始终在游戏世界中的所有内容呈现后，绘制在游戏屏幕最上方：

```cpp
void Demo2e::DrawGUI(){ Manager.Draw(); }
```

在 Demo2e 项目的 Update() 函数中，我们将检查玩家是否按下了 M 键以打开第一个顶级菜单 InGameDialogue。一旦显示此菜单，其 Update() 方法将每帧调用一次。如果按下 S 键，它将打开 SettingsDialogue 子弹出窗口，此时其 Update() 函数将每帧调用一次。如果按下 V，它将打开 SoundDialogue 子弹出窗口。在每个对话框中，如果按下退格键，它将返回到上一个弹出窗口。

### 常见的栈操作

让我们探索栈上的以下操作：访问数据和搜索整个栈等。

#### 访问特定元素

与数组或列表不同，栈只有一端访问——从栈顶弹出数据，并将数据推入栈顶。这是一个快速的 O(1) 操作。

#### 枚举栈中的元素

栈中的元素可以通过不断弹出最顶层元素直到栈为空来检索。这是一个 O(n) 操作，与栈的深度有关。

## 队列

队列是一种遵循 FIFO 原则的线性数据结构。在队列中，数据从一端进入，从另一端取出。队列的一个例子是等待资源的消费者队列，先到达的消费者先得到服务。图 2.16 演示了典型队列的工作原理：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_83_0.png)

图 2.16 - 插入和弹出操作

在视频游戏中，玩家输入（如按键或鼠标点击）和系统事件（如碰撞检测或 AI 决策）可能会异步处理。可以使用队列在事件发生时存储它们，并在游戏更新循环中按顺序处理。这确保所有重要事件都按照接收顺序进行处理。

标准 C++ 库有 std::queue 实现。

### 示例项目

Demo2f 使用队列来实现与实体的动作-事件系统，以模拟一对一实时战斗系统。这个项目也是本章的示例项目。它使用多种数据结构来实现一个真正可玩的实时动作游戏：玩家角色与敌人角色的死亡竞赛。图 2.17 展示了 Demo2f 的外观：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_84_0.png)

图 2.17 – 演示一对一战斗会话

游戏规则很简单：玩家和敌人都可以实时互相攻击。然而有个问题——在发出攻击后，在下一次攻击发出前有一个冷却时间（随机在 1 到 3 秒之间）。玩家和敌人都必须等待冷却结束才能发起另一次攻击。每次攻击造成 10 到 20 点伤害，因此在初始 100 HP 下，任何一方都可能在最少五轮攻击中被击败。

### 动作事件系统实现

由于攻击可以在冷却后的任何时间发生，我们将为玩家和敌人实体实现一个事件队列。每个实体都将有一个关联的事件队列来存储动作事件，这些事件将在实体的常规 update() 函数中处理。

事件定义为 ActionEvent 类：

```cpp
typedef enum {
    ApplyDamage = 1,
    LostLife
} ActionId;

struct ActionEvent{
    ActionId id;
    int Value;
};
```

每个事件包含一个唯一的 Id 和一个数据值。你可以扩展事件携带的数据以满足未来需求。

由于玩家和敌人都需要事件队列，但 TerraEntity 没有，我们将创建一个新类 AliveEntity，PlayerEntity 和 EnemyEntity 都将从中继承：

```cpp
class AliveEntity : public Entity {
int HP;
queue<ActionEvent*> eventsQueue;
AliveEntity* _target;
void AddAction(ActionId id, int value);
};
```

在前面的代码中，我们将 HP 从前一个示例的 Entity 类移到这个类，并定义一个新队列 eventsQueue，用于保存添加到此实体的一系列 ActionEvent 对象。一个新函数 AddAction，用于调用者将新的 ActionEvent 添加到此实体的 eventsQueue 中。该队列在此实体的 Update() 函数中处理：

```cpp
void AliveEntity::Update(float elapsedTime) {
while (!eventsQueue.empty()) {
ActionEvent* currentEvent = eventsQueue.front();
eventsQueue.pop();
switch (currentEvent->Id) {
case ApplyDamage:
DealDamage(currentEvent->Value); break;
case LostLife:
Die(); break;
}
}
__super::Update(elapsedTime);
}
```

接下来，让我们继续处理伤害和失败的方面。





## 处理伤害与击败

当接收到 ApplyDamage 事件时，我们会调用实体的 DealDamage() 函数来计算实际伤害。如果伤害导致实体的 HP 降至零，实体会将一个新的 LostLife 事件添加到自己的队列中，并在下次调用 Update() 时处理它。

以下代码片段实现了 DealDamage() 函数：

```
void AliveEntity::DealDamage(int originalValue){
    int dmgVal = originalValue;
    HP -= dmgVal;
    //...
    if (HP < 0)
        AddAction(ActionID::LostLife, 0);
}
```

你可能会好奇，为什么我们不在同一次 Update() 调用中立即处理实体的击败，而是向自身发送一个事件并在下次 Update() 中处理。

诚然，如果你选择这样做，在这个演示中几乎没有区别。然而，在真实的视频游戏中，将单次 Update() 调用中执行的任务最小化是常见的做法，以防止性能问题。向 Update() 函数加载过多任务可能会延迟下一帧的渲染。

在真实游戏中，击败一个实体通常涉及的内容远比这个简单项目所展示的要多——可能包括设置新动画、触发视觉效果、播放音效等。因此，在单次 Update() 调用中做更少的事情，并将工作量分散到多次更新中是一种良好的做法。

eventQueue 充当一个有用的待办事项列表。即使你没有在一次 Update() 调用中处理每个 ActionEvent，也可以在后续调用中继续处理它们。如果你的事件在下次 Update() 调用中被处理——通常在 1/30 秒内，具体取决于帧率——玩家会将其视为瞬间发生。

## 冷却实现

现在，让我们探索另一个有趣的功能：实现攻击冷却时间。Knight 的 Update() 函数包含一个 elapsedTime 参数，表示自上次调用以来的时间间隔。我们可以使用此功能来计算冷却时间。首先要做的是添加必要的变量：

```
class AliveEntity : public Entity { //...
    float attackCooldown;
    float rechargeTime;
};
```

每次发起攻击时，系统会随机生成一个冷却时间，将其赋值给 attackCooldown，并将 rechargeTime 重置为零。在每次 Update() 调用期间，我们将自上次 Update() 调用以来的经过时间累加到 rechargeTime 中。一旦 rechargeTime 等于或大于 attackCooldown：

- 对于 PlayerEntity，我们将检查玩家是否按下空格键以发起攻击。
- 对于 EnemyEntity，冷却期结束后，实体将自动攻击玩家。

以下代码片段实现了 PlayerEntity 和 EnemyEntity 类的 Update() 函数：

```
void PlayerEntity::Update(float elapsedTime){
    if (rechargeTime >= attackCooldown) {
        if (IsKeyPressed(KEY_SPACE) && _target != NULL && _target->HP > 0)
            DoAttack();
    } else {//still in cool down period
        rechargeTime += elapsedTime;
    }
    _super::Update(elapsedTime);
}

void EnemyEntity::Update(float elapsedTime){
    //Still in gameplay?
    if (Demo2f::gameOver == InProgress) {
        //Check if enemy can attack
        if (rechargeTime >= attackCooldown) {
            if (_target != NULL && _target->HP > 0) DoAttack();
        } else {
            rechargeTime += elapsedTime;
        }
    }
    _super::Update(elapsedTime); //process entity updates
}
```

如果你尝试玩这个演示，你会发现击败敌人非常困难。这是因为我们的 AI 对手太完美了——它在冷却期结束后立即攻击，没有任何延迟。然而，人类玩家需要时间思考和反应，因此我将调整游戏平衡作为练习留给你。

EnemyEntity 类还需要在 Update() 函数中检查当前游戏状态是否已达到胜利或失败。如果确定胜利，它将停止攻击玩家。

## 用户界面与 HUD 更新

Demo2f 还演示了实体如何更新其用户界面视觉效果。玩家和敌人都有两个进度条：左侧条用于玩家，右侧条用于敌人。顶部条表示 HP，当实体被击败时会降至零。底部条是攻击充能条，每次攻击后会重置为零，然后再次填充，以便实体可以发起下一次攻击。

PlayerEntity 和 EnemyEntity 类实现了各自的 DrawGUI() 函数版本，并在 Demo2f 游戏应用程序类的 DrawGUI() 函数中被调用：

```
void Demo2f::DrawGUI(){
player->DrawGUI();
enemy->DrawGUI();
switch (_gameOver) {
case InProgress: {
int line = 0;
for (const auto& msg : messages) {
DrawText(msg.c_str(), 150, 150 + 40 * line, 25, WHITE);
++line;
}
break;
}
//...
}
```

在这段代码中，一个新变量 _gameOver 用于指示游戏是否仍在进行，或者我们的玩家是赢了还是输了。

## 游戏结束逻辑与调试输出

Demo2f 中最后一个值得关注的点是我们如何实现游戏内调试输出。我们使用字符串列表来制作一个非常简单的版本：

```
static std::list<std::string> messages;
```

Log() 函数在 Demo2f 中被声明为静态函数，以便我们可以从代码中的任何地方方便地访问它：

```
void Demo2f::Log(const std::string& message) {
    if (messages.size() > 10)
        messages.pop_front(); // Remove the oldest message
    messages.push_back(message); // Add the new message
}
```

前面的代码片段确保日志数据中始终只有最多 10 条最新消息。

在 Demo2f 类的 DrawGUI() 调用期间，我们只保留并显示屏幕上的最后 10 条消息：

```
for (const auto& msg : messages) {
    DrawText(msg.c_str(), 150, 150 + 40 * line, 25, WHITE);
    ++line;
}
```

有了这些基础技术，你现在已准备好探索游戏开发中常用的算法，我们将在下一章中探讨这些算法。

## 总结

在本章中，我们介绍了四种基本数据结构——数组、列表、栈和队列。仅凭这些数据结构，我们就可以创建一个简单但可玩的游戏。我们可以始终从简单直接的解决方案入手。尽可能使用基本数据结构。即使是基本数据结构也可以处理游戏开发中的许多需求。

第 1 章介绍了 Knight 的工作原理的基本概念。在本章中，我们进一步利用 Knight 的能力来创建一个可玩的游戏示例。在这个简单的游戏项目中，我们介绍了如何使用 Entity 和派生类来封装游戏逻辑以及渲染玩家和敌人。在 PlayerEntity 类中，我们演示了如何处理用户输入，而在 EnemyEntity 类中，我们需要处理战斗逻辑，并在 Update() 函数中使用 elapsedTime 来实现与时间相关的功能，例如计算攻击冷却时间。

我们还利用 raylib 提供的 UI 来显示生命值和计时器条，以及胜利/失败窗口。我们还演示了如何使用列表来处理控制台消息。最后一个示例解释了如何使用多个 Entity 类来实现最简化的游戏玩法。

在下一章中，我们将深入探讨与这些数据结构协同工作的算法。

# 3 游戏开发中常用的算法

游戏开发中使用的算法可以从简单到高度复杂不等。然而，将这些算法有效且无缝地集成到实际游戏项目中对开发者来说可能具有挑战性。有些算法虽然在理论上站得住脚，但在某些情况下可能不切实际或不可行。例如，**快速排序**算法可能不是对小型数据集或近乎有序的数据集进行排序的最佳选择。因此，在实际游戏开发中选择和应用合适的算法是开发者需要考虑的关键问题。

本章重点介绍了一系列在游戏开发中被广泛采用和频繁使用的算法。这些算法旨在解决常见挑战、提升游戏性能并改善代码质量。通过掌握这些基本技术，你将更好地应对各种问题并优化你的项目。本章涵盖的主题包括：

- 探索随机化
- 选择算法
- 用于随机化的洗牌
- 排序算法
- 程序化生成
- 对象池





每个章节都会通过示例介绍一个或多个算法。为了在节省空间的同时涵盖更多内容，我们在文本中未提供所有源代码。为了更好地理解算法及其实际 C++ 实现，请参阅演示项目中提供的源代码和注释（请参阅技术要求部分）。自行使用代码进行练习也将有助于巩固你的学习。

## 技术要求

从 GitHub 下载 Knight Visual Studio 解决方案。以下是仓库链接：

https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms

本章的演示项目位于 Knight Visual Studio 解决方案中（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight），具体位于以下项目名称下：

| 项目名称 | 描述 |
|---|---|
| Demo3a | 随机和加权随机选择 |
| Demo3b | 独占随机选择 |
| Demo3c | Fisher-Yates 洗牌 |
| Demo3d | 排序卡牌 |
| Demo3e | 迷宫生成 |
| Demo3f | 对象池 |

表 3.1 – 本章使用的示例项目

这些项目演示了本章所涵盖概念的实现，是理解所讨论算法实际应用的关键。

## 探索随机化

随机化在游戏开发中起着至关重要的作用，能显著提升玩家体验并确保游戏的生命力。它常被用于创建动态且可重玩的内容，使游戏每次游玩时都保持新鲜感和吸引力。通过引入不可预测性元素，随机化增强了游戏中的挑战性和刺激感，使游戏更加激动人心且引人入胜。此外，它还用于模拟现实生活中的系统和现象，增加一层能引起玩家共鸣的真实感和复杂性。总的来说，有效运用随机化可以改变一款游戏，使其更加有趣且引人入胜。

生成随机数是随机化的基本技术。理解如何在特定范围内生成随机数至关重要，因为它构成了游戏开发中所有其他随机化算法的基础。这项基础知识使开发者能够有效地掌握和应用随机化技术，从而能够更有效地将随机性融入他们的游戏中。

虽然至关重要，但让你的游戏既不可预测又让玩家感到有趣，是游戏开发中最大的挑战之一。在《波斯王子》（首次发布于 1989 年）和早期的“街机太空”游戏（如《太空入侵者》，首次发布于 1978 年）等经典游戏中，游戏玩法遵循预先设计的线性进程，具有固定的故事板。敌人的数量及其移动、路径和速度均经过预先规划，每次游玩都保持不变。这种可预测性让玩家能够快速掌握规律，从而更容易通关，这通常会导致玩家留存率降低。

更好的方法是利用随机元素，例如敌人的数量、移动速度以及它们进入场景时的位置。在这些方面引入随机性有助于克服可预测性，提升游戏体验并使玩家更加投入。

让我们先介绍生成随机数的基本算法。

### 理解算法

一种常见且易于理解的随机数生成算法是线性同余生成器（LCG）方法。它基于以下公式使用递推关系（一种依赖于前一个数来求出后一个数的方程）生成一系列伪随机数：

$R_{n+1} = (a * R_n + c) \% m$

其中：

- $R_{n+1}$ 是生成的随机数。
- $R_n$ 是之前生成的随机数。
- $a$、$c$ 和 $m$ 是常数。
- $R_0$ 表示起始时提供的初始数字。

生成随机数的复杂度为 $O(1)$。

### 在 C++ 中实现代码

以下代码片段说明了如何实现 Random 类，以帮助更深入地理解生成随机数的过程。第一部分定义了用于生成随机数的变量：

```
#pragma once
#include <ctime>
class Random {
private:
    const unsigned long _a = 1664525; // Multiplier
    const unsigned long _c = 1013904223; // Increment
    unsigned long long _m = 0xffffff;
    unsigned long _seed;
public:
    Random(long Seed = -1) :_seed(Seed) {
        if (Seed < 0) {
            _seed = (unsigned long)std::time(0);
        }
        else {
            _seed = Seed;
        }
    }

    /*Function: Next()
    Calculate the next random number within [0, m).
    Returns: The next random unsigned long number.
    */
    unsigned long Next() {
        _seed = (unsigned long)((_a * _seed + _c) % _m);
        return _seed;
    }
    /*Function: NextInt()
    Calculate the next random number within [Min, Max).
    Returns: The next random integer number.
    */
    unsigned int NextInt(unsigned int Min, unsigned int Max) {
        if (Min >= Max) {
            return Min;
        }
        return Min + Next() % (Max - Min);
    }
    /*Function: NextFloat()
    Calculate the next random float-point number within [0.0f, 1.0f].
    Returns: The next random float-point number.
    */
    float NextFloat() {
        return static_cast<float>(Next()) / _m;
    }
    /*Function: NextFloat()
    Calculate the next random float-point number within [Min, Max].
    Returns: The next random float-point number.
    */
    float NextFloat(float Min, float Max) {
        return Min + NextFloat() * (Max - Min);
    }
};
```

上述代码片段的关键部分是 Next() 函数，它使用 _Seed 的值和公式生成下一个随机数，并将其存回 _Seed。

Random 类包含三个随机数生成函数：

- NextInt(Min, Max) 在指定范围 [Min, Max] 内生成一个随机整数。
- NextFloat() 在范围 [0.0f, 1.0f] 内生成一个随机浮点数。
- NextFloat(Min, Max) 在指定范围 [Min, Max] 内生成一个随机浮点数。

**注意**
方括号（[ 或 ]）用于表示包含端点值。
圆括号（( 或 )）用于表示不包含端点值。

现在你已经了解了如何生成随机数，让我们探讨随机数生成在选择问题中的第一个应用。

## 选择算法

选择算法用于优化游戏中的各种流程并提升玩家体验。例如，这些算法可以应用于策略游戏中高效选择最佳移动或动作，帮助 AI 对手做出模拟类人行为的决策。在寻路和导航中，选择算法也用于确定角色或对象应遵循的最短或最高效路线。此外，它们还用于过程化内容生成，其中地形、地下城或战利品等元素会动态创建，需要从可能的配置池中进行高效选择。

本节将介绍三种选择算法：简单随机选择、加权随机选择以及更高级的水塘采样概念。

### 随机选择

随机选择允许从候选列表中选择一个元素，为游戏体验增加不可预测性。随机选择的一个用例是从多个可能的生成点中随机生成一个角色。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_96_0.png)

图 3.1 - 以等概率在生成点之一生成角色





简单随机选择算法通过使用随机索引从数组中选择一个随机元素。其工作原理如下：

- 1. **生成随机索引**：算法使用随机数生成器在有效索引范围内（从 0 到数组大小 - 1）生成一个随机整数。这个随机索引表示要在数组中选择的元素的位置。
- 2. **返回所选元素**：算法使用随机索引从数组中选择并返回元素。

采用这种方法，数组中的每个元素被选中的概率相等，确保了公平且无偏的随机选择。

简单随机选择的复杂度为 O(1)。

要实现随机选择，我们首先创建一个名为 Selector 的类，其中包含一个名为 _random 的私有成员，类型为 Random，用于生成随机数。使用当前时间值作为种子传递给 _random 变量，可以提高随机化的效果：

```
class Selector
{
private:
    Random _random;
};
```

此外，我们向 Selector 类添加了一个名为 RandomSelect 的新成员函数，该函数接受两个参数：

- Options — 表示可供选择的可用选项的数组
- ArraySize — 表示 options 数组的长度

RandomSelect 函数返回所选项。

以下是 Selector 类和简单 RandomSelect 函数的实现源代码：

```
#pragma once
#include "Random.h"

class Selector
{
private:
    static Random _random;
public:
    /* Function: RandomSelect
    Parameters:
    Options: array which contains the optional items
    ArraySize: size of the Options array
    Returns the selected item.
    */
    template<typename T>
    static T RandomSelect(T Options[], int ArraySize)
    {
        int selectedIndex = _random.Next(0, ArraySize);
        return Options[selectedIndex];
    }
};
// create the random instance for generating random numbers
Random Selector::_random = (unsigned long)std::time(0);
```

该算法以相等的概率从 options 数组中选择一个项。但是，在某些情况下，选项可能需要具有不同的权重，允许某些选项具有更高的概率，而其他选项具有较低的概率。这种需求催生了加权随机选择算法。

## 加权随机选择

加权随机选择算法从数组中选择一个项，其中每个项被选中的概率（或权重）不同。这使得某些项比其他项更有可能被选中。

让我们为生成点选择示例引入一个额外条件：生成点 A 应该有 50% 的概率被选中，而生成点 B 和 C 各有 25% 的概率被选中。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_99_0.png)

图 3.2 – 按加权概率在生成点之一生成角色

加权随机选择算法的工作原理如下：

- 1. 为数组项分配权重：列表中的每个项都分配了一个权重，表示其被选中的可能性。权重值越高，表示概率越大。
- 2. 计算总权重：算法计算所有权重的总和。这个总权重表示选择的概率范围。
- 3. 生成随机数：在 0 和总权重之间生成一个随机数。这个数字决定选择将落在概率范围内的哪个位置。
- 4. 选择项：算法遍历项列表，累积它们的权重。当累积权重超过或匹配随机生成的数字时，选择相应的项。

加权随机选择的复杂度为 O(n)。

新的 WeightedRandomSelect 函数作为 Selector 类的成员函数引入。该函数接受三个参数：

- Options，表示可供选择的可用选项的数组
- Weights，表示每个选项概率的数组
- ArraySize，表示 Options 和 Weights 的长度

WeightedRandomSelect 函数返回所选项。

以下是 Selector 类中 WeightedRandomSelect 方法的代码实现：

```
#pragma once
#include "Random.h"
class Selector
{
private:
	static Random _random;
public:
	/* Function: WeightedRandomSelect
	Parameters:
	Options: array which contains the optional items
	Weights: array which contains weights for each item
	ArraySize: size of the Options array
	Returns the selected item.
	*/
	template<typename T>
	static T WeightedRandomSelect(T Options[], float Weights[], int ArraySize)
	{
		int i;
		float totalWeight = 0.0f;
		for (i = 0; i < ArraySize; ++i)
		{
			totalWeight += Weights[i];
		}
		float randomValue = _random.NextFloat() * totalWeight;
		for (i = 0; i < ArraySize - 1; ++i)
		{
			if (randomValue < Weights[i])
			{
				break;
			}
			randomValue -= Weights[i];
		}
		return Options[i];
	}
};
// create the random instance for generating random numbers
Random Selector::_random = (unsigned long)std::time(0);
```

在介绍了随机和选择器算法之后，我们将使用真实示例项目 Demo3a 来演示它们的应用。

## Demo3a：随机和加权随机选择的实际应用

打开并查看 Demo3a.cpp 的源代码。你将看到如何使用 Random 和 Selector 类，以及 WeightedRandomSelect 函数如何在选定的生成点随机生成角色（参见图 3.2）。

Demo3a 使用 SpawnPoints 数组存储生成点 A、B 和 C 的潜在候选项。然后，它将这三个点的选择概率存储在 SpawnProbabilities 数组中，为生成点 A 分配 50% 的选择概率，而生成点 B 和生成点 C 各有 25% 的概率被选中：

```
Vector3 SpawnPoints[3] = {
    {0, 0, 30}, {30, 0, 0}, {0, 0, -30}
};
float SpawnProbabilities[3] = { 0.5f, 0.25f, 0.25f };
```

为了确定角色的生成点，调用 Selector::WeightedRandomSelect 函数。该函数返回一个选定的生成点位置，然后用于更新角色的位置：

```
Character->Position =
Selector::WeightedRandomSelect<Vector3>(
    SpawnPoints, SpawnProbabilities, 3);
```

Update 函数检查玩家是否单击了鼠标左键。如果检测到单击，它会选择一个新的生成点并相应地重新定位角色：

```
void Demo3a::Update(float ElapsedSeconds)
{
    if (IsMouseButtonPressed(MOUSE_BUTTON_LEFT))
    {
        Character->Position =
        Selector::WeightedRandomSelect<Vector3>(
        SpawnPoints, SpawnProbabilities, 3);
    }
    __super::Update(ElapsedSeconds);
}
```

我们已经介绍了简单随机选择和加权随机选择算法。这两种算法都很通用，可以满足游戏开发中的大多数需求和用例。但是，它们都使用有放回的选择方法，这意味着有可能多次选择同一个选项。

例如，如果我们需要生成两个角色，那么两个角色可能出现在同一位置的几率，导致它们重叠。这种情况凸显了对无放回选择方法的需求，即一旦选项被选中，就不应供下一次选择使用。

独占选择是为解决此类问题而设计的解决方案。

## 独占选择

独占选择是一种从集合中选择项的算法，其中每个选定的项都会从可用选项池中移除，并且不会在后续选择中再次被选中。

独占选择在游戏开发中的用例包括为多个游戏角色选择不同的生成点、为玩家分配唯一角色，以及从战利品表中生成唯一奖励。

独占选择算法包括四个步骤：

- 1. 从集合中随机选择一项：
  - 如果集合大小为 n，则所选项的索引为 i，其中 0 ≤ i < n。





2. 从集合中移除选定的项目：
- 将选定的项目与列表中的最后一个项目互换，然后将列表大小减一。此操作确保移除在 O(1) 时间内完成。
- 或者，您可以使用支持高效移除的数据结构，例如链表。
3. 从修改后的集合中选择第二个项目（该集合现在的大小为 n-1）。

重复步骤 2 和 3，直到选定所需数量的项目。

加权随机选择算法的复杂度为 O(n)。

我们向 Selector 类引入一个新的成员函数 ExclusiveSelect。该函数接受四个参数：

- Options，表示可供选择的选项数组。
- ArraySize，表示 Options 数组的长度。
- Selected，是一个输出数组。选择操作完成后，所选项目将存储在此数组中。
- SelectedCount，指定函数应选择的项目数量。它还决定 Selected 数组的长度，该数组包含用于输出的所选项目。

如果 ExclusiveSelect 函数成功完成，则返回 true；否则返回 false。

以下代码片段用于 Demo3b，展示了 Selector 类中 ExclusiveSelect 函数的 C++ 实现：

```
#pragma once
#include "Random.h"

class Selector
{
...

public:
...

/* Function: ExclusiveRandomSelect
   Parameters:
   Options: array which contains the optional items
   ArraySize: size of the Options array
   Selected: array which contains the selected items
SelectedCount: size of the Selected array
Returns true if succeeded or false if failed.
*/
template<typename T>
static bool ExclusiveSelect(T Options[], int ArraySize, T Selected[],
int SelectedCount)
{
if (ArraySize <= 0 || SelectedCount > ArraySize)
{
return false;
}
//Clone the Options into a buffer
T *optionsBuffer = new T[ArraySize];
int size = sizeof(T) * ArraySize;
memcpy_s(optionsBuffer, size, Options, size);
//Loop to select the needed number of items
for (int i = 0; i < SelectedCount; ++i)
{
int index = _random.NextInt(0, ArraySize);
//Swap the selected item and the last item
T temp = optionsBuffer[index];
optionsBuffer[index] = optionsBuffer[ArraySize - 1];
optionsBuffer[ArraySize - 1] = temp;
Selected[i] = temp;
//Decrement the array size
ArraySize--;
}
//Free memory of the buffer
delete[] optionsBuffer;
return true;
};
```

让我们来看下一个演示项目 Demo3b，它使用新的 ExclusiveSelect 函数从三个生成点中随机选择两个来生成两个角色。

## Demo3b：独占随机选择

Demo3b 说明了如何使用 ExclusiveRandomSelect 函数将两个角色放置在两个不同的生成点上，且不重叠。换句话说，ExclusiveRandomSelect 函数确保角色不会在同一位置生成。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_105_0.png)

图 3.3 – 使用 ExclusiveRandomSelect 函数生成两个角色

Demo3b 的核心是 PlaceCharacter 函数，它调用 Selector 类的静态成员函数 ExclusiveRandomSelection。一旦生成点位置成功填充到 SelectedPositions 数组中，它们就会被分配给角色的 Position 字段以重新定位它们。

打开 Demo3b.cs 源代码文件，详细查看函数的实现：

```
void Demo3b::PlaceCharacters()
{
    Vector3 selectedPositions[2];

    //Select two out of the three spawn points
    if(Selector::ExclusiveRandomSelect(SpawnPoints, 3, selectedPositions,
        2))
    {
        //Relocate the two characters at positions of the two selected spawn
        points
        Character1->Position = selectedPositions[0];
        Character2->Position = selectedPositions[1];
    }
}
```

通过掌握之前介绍的与随机化相关的算法，您将能够应用动态游戏开发技能，并增强游戏对玩家的娱乐价值。现在让我们进入下一个激动人心的主题：洗牌，它仍然需要利用随机数生成功能。

## 用于随机化的洗牌

洗牌是将集合（例如数组）中的元素重新排列为随机顺序的过程。它必须确保元素的每种可能排列的可能性都相等。在游戏开发中，洗牌常用于引入不可预测性和多样性，从而增强游戏体验。以下是几个用例：

- 卡牌游戏：在像 Poker 和 Blackjack 这样的卡牌游戏中，洗牌对于随机化牌组中卡片的顺序至关重要。它确保公平性和不可预测性，为每次游戏会话提供新的体验。
- 随机战利品或物品掉落：许多游戏（尤其是 RPG 和动作冒险游戏）使用洗牌来随机化战利品或物品掉落。当玩家击败敌人或打开宝箱时，游戏可能会打乱可能奖励的列表，以确定玩家获得哪件物品。
- 随机关卡设计：在程序生成的游戏中，例如 Hades (2019)、Spelunky (2008) 或 Enter the Gungeon (2016)，洗牌常用于随机化关卡内房间、敌人和障碍物的顺序或位置。游戏可能有一组预先设计的房间或区域，这些房间或区域会被打乱，以便每次玩家开始新游戏或进入新关卡时都能创建独特的布局。

我们将介绍一个简单的洗牌算法，即 Fisher-Yates 洗牌算法，它可以随机且高效地打乱数组中的项目。该算法包括三个主要步骤：

1. 初始化：从包含 n 个元素的数组开始。
2. 洗牌：
   1. 从最后一个元素到第一个元素遍历列表。
   2. 对于每个项目 i，生成一个随机索引 j，使得 0 ≤ j ≤ i。
   3. 交换索引 i 和 j 处的项目。
3. 输出前 k 个项目。

Fisher-Yates 洗牌算法的复杂度为 O(n)。

我们创建一个新类 Shuffler，其中包含一个名为 FisherYateShuffle 的静态成员函数。该函数接受四个参数：

- Items，表示项目集合的数组。
- Size，表示 Items 数组的长度。
- SelectedItems，是一个输出数组。洗牌后，所选项目将填充到此数组中。
- SelectedSize，指定函数应选取的项目数量。它还决定 Selected 数组的长度，该数组包含用于输出的所选项目。

如果 FisherYateShuffle 函数成功完成，则返回 true；否则返回 false。

以下代码片段展示了 Shuffler 类及其成员函数 FisherYateShuffle 的 C++ 实现：

```
#pragma once
#include "Random.h"
class Shuffler
{
private:
    static Random _random;
public:
    /* Function: FisherYateShuffle
    Parameters:
    Array: array which contains the items to be shuffled
    ArraySize: size of the items array
    PickedItems: array which stores the picked items when completion
    PickedSize: size of the pickedItems array
    Returns: true-succeeded, false-failed
    */
    template<typename T>
    static bool FisherYateShuffle(T Items[], int Size, T PickedItems[], int PickedSize)
{
if (Size <= 0 || PickedSize > Size)
{
return false;
}
//Shuffle the items
for (int i = Size - 1; i >= 0; --i)
{
int j = _random.NextInt(0, i);
T temp = Items[j];
Items[j] = Items[i];
Items[i] = temp;
}
//Fill up the output array with the selected number of items
for (int k = 0; k < PickedSize; ++k)
{
PickedItems[k] = Items[k];
}
return true;
};
// create the random instance for generating random numbers
Random Shuffler::_random = (unsigned long)std::time(nullptr);
```

现在我们已经介绍了 Fisher-Yates 洗牌算法及其实现，让我们看看它的实际应用。在下一节中，我们将探索 Demo3c 项目，该项目应用此算法来高效地洗牌。

## Demo3c：Fisher-Yates 洗牌

Demo3c 说明了如何使用 Fisher-Yates 洗牌算法来随机化一副扑克牌并在屏幕上显示前 13 张牌（参见图 3.4）。单击鼠标左键将重新洗牌。





![](img/175d555d71dc6eb73bedfa229b3f8dfe_109_0.png)

图 3.4 - 洗牌并显示前 13 张牌

要使 Demo3c 正常工作，首先，将 Demo3c 设为 Knight 的子类。向 Demo3c 类添加 Shuffle 成员函数，并重写 Start、Update、DrawGUI 和 EndGame 函数。代码可在 Demo3c.h 中找到：

```cpp
#pragma once
#include "Knight.h"
class Demo3c : public Knight
{
public:
    void Start() override;
protected:
    void Update(float ElapsedSeconds) override;
    void DrawGUI() override;
    void EndGame() override;
private:
    void Shuffle();
};
```

我们重写 DrawGUI 函数是因为此演示在不使用 3D 摄像机的情况下渲染 2D 图像，因此 DrawGUI 非常适合处理绘图任务。

在深入探讨 Demo3.cpp 中的代码实现之前，我们需要定义三个数组来存储卡片信息：

- CardIDs：存储 0 到 51 的数字，代表 52 张牌
- CardImages：存放 52 张已加载的卡片图像
- PickedCardIDs：洗牌后将包含 13 张选中牌的 ID

以下是代码：

```cpp
#define IMAGE_FILENAME_BUFFER_SIZE 64
#define DECK_CARD_COUNT 52
#define PICK_CARDS_COUNT 13
int CardIDs[DECK_CARD_COUNT];
Texture2D CardImages[DECK_CARD_COUNT];
int PickedCardIDs[PICK_CARDS_COUNT];
```

在 Start 函数中，主要任务是初始化卡片 ID 并加载卡片图像。CardIDs 数组用表示卡片索引的连续数字进行初始化，这些数字稍后将被洗牌。然后，卡片图像按正确顺序加载到 CardImages 数组中。LoadTexture 函数从提供的路径加载卡片图像：

```cpp
//Initialize card IDs and load card images
for (int i = 0; i < DECK_CARD_COUNT; ++i)
{
    //Initialize the card ID
    CardIDs[i] = i;
    if (i < PICK_CARDS_COUNT)
    {
        PickedCardIDs[i] = i;
    }
    //Load card image
    sprintf_s(imageFile, IMAGE_FILENAME_BUFFER_SIZE, ".././resources/textures/PokerDeckCards/%d.png", i);
    if (FileExists(imageFile))
    {
        CardImages[i] = LoadTexture(imageFile);
    }
}
```

游戏结束时，务必卸载卡片图像。可以使用 UnloadTexture 函数完成此操作：

```cpp
void Demo3c::EndGame()
{
    for (int i = 0; i < DECK_CARD_COUNT; ++i)
    {
        UnloadTexture(CardImages[i]);
    }
    __super::EndGame();
}
```

Shuffle 函数由一行代码组成，用于调用 Shuffler 类的成员函数 FisherYateShuffle，以洗牌 CardIDs 数组并输出选中的卡片 ID：

```cpp
void Demo3c::Shuffle()
{
    Shuffler::FisherYateShuffle(CardIDs, DECK_CARD_COUNT,
                                PickedCardIDs, PICK_CARDS_COUNT);
}
```

在 DrawGUI 函数中，使用循环调用 DrawTexture 并在屏幕上显示选中的卡片：

```cpp
int x = 15;
for (int i = 0; i < PICK_CARDS_COUNT; ++i)
{
    DrawTexture(CardImages[PickedCardIDs[i]], x, 180, WHITE);
    x += 120;
}
```

有关源代码的完整详细信息，请参阅 GitHub 仓库中的 Demo3c.cpp。

洗牌过程完成后，牌组现已随机化并可供使用。让我们使用排序方法来整理手中的牌。

## 排序算法

在游戏开发中，**排序算法**在优化性能和增强游戏性方面起着至关重要的作用，无论是管理游戏对象列表、确定任务优先级，还是组织关卡数据。高效排序是基本必需的优化，有助于简化高效且响应迅速的操作，例如更流畅的游戏体验、更快的加载时间以及更有效的数据处理操作。

一组排序良好的数据能显著提升效率，实现快速数据检索。它有助于提供用户友好的列表视图，方便信息的导航和管理。此外，排序有助于有效确定任务优先级，确保关键操作得到及时处理，从而提升整体系统性能和用户体验。

游戏开发中常用多种主要排序算法来高效管理和组织数据：

- **快速排序（QuickSort）** 因其处理大型数据集的速度和效率而备受青睐。它不适用于近乎有序的数据集。该算法的平均复杂度为 _O(nlogn)_。
- **归并排序（MergeSort）** 以其稳定性和可预测的性能而闻名。该算法的平均复杂度为 _O(nlogn)_。
- **堆排序（HeapSort）** 适用于需要优先队列的场景。该算法的平均复杂度为 _O(nlogn)_。
- **插入排序（InsertionSort）** 和 **冒泡排序（BubbleSort）** 虽然在处理大型数据集时效率较低，但对于小型或近乎有序的列表很有用。该算法的平均复杂度为 _O(n²)_。

排序算法在许多数据结构与算法的课程和学习材料中都有广泛讲解，因此我们不会在此详细解释。不过，我们仍在本书中提及它们，因为它们在游戏开发中至关重要且使用频繁。

C 和 C++ **标准库（STLs）** 提供了可直接使用的内置快速排序函数，尽管命名略有不同。在 C 标准库中，该函数称为 `std::qsort`，而在 C++ 标准库中，它是 `std::sort`。

### Demo3d：排序卡片

在 Demo3c 的基础上，在 Demo3d 中，我们使用 C 标准库函数 `std::qsort` 来整理手中的已发牌。这样玩家更容易以有条理的方式查看自己的手牌。

// 左键单击：洗牌。
右键单击：对牌组进行排序。

### 已洗牌的卡片

![](img/175d555d71dc6eb73bedfa229b3f8dfe_113_0.png)

// 左键单击：洗牌。
右键单击：对牌组进行排序。

### 已排序的卡片

![](img/175d555d71dc6eb73bedfa229b3f8dfe_113_1.png)

图 3.5 – 通过排序整理已洗牌的卡片

Demo3d 与 Demo3c 的区别在于 Demo3d 类中添加了 SortDealtCards 函数，用于整理手中的牌：

```cpp
void Demo3d::SortDealtCards()
{
    std::qsort(PickedCardIDs, PICK_CARDS_COUNT, sizeof(int), [](const void*
    x, const void* y)
    {
        int arg1 = *static_cast<const int*>(x);
        int arg2 = *static_cast<const int*>(y);
        if (arg1 < arg2)
        {
            return -1;
        }
        if (arg1 > arg2)
        {
            return 1;
        }
        return 0;
    });
}
```

在探索排序算法及其在高效组织数据中的作用后，让我们进入下一个关键概念：过程生成。通过利用过程生成技术，我们创建动态游戏元素，增强体验的多样性和复杂性。

## 过程生成

游戏开发中的过程生成是指基于算法或规则创建游戏内容。例如，实时动态生成游戏关卡，而不是预先制作关卡中的每个元素，可以为游戏玩法带来变化和不可预测性。这种方法增强了可重玩性，提供了无限可能性，同时缩短了开发时间。

过程生成可基于针对特定需求和情况量身定制的各种算法和规则。根据期望的结果（无论是创建随机关卡、生成独特角色，还是构建动态环境），会采用不同的方法。算法的选择可能因复杂性、性能或审美目标等因素而异。

在本节中，我们将随机无环迷宫生成器算法作为过程生成的示例来介绍。它通过随机化生成迷宫，确保生成的迷宫无环且没有循环，同时保持迷宫的连通性和复杂性。

随机无环迷宫生成器算法接受四个参数：迷宫尺寸（行和列），以及入口和出口点。然后它使用以下步骤生成无环迷宫：

- 1. 使用墙壁对象阻塞所有网格单元来初始化迷宫。
- 2. 根据指定的行号和列号设置入口和出口单元。





- 3. 从入口点开始，使用**深度优先搜索（DFS）**方法查找下一个路点单元格，并将其标记为已访问（`FlagEmpty`）。

### 深度优先搜索

DFS 是一种算法，它通过系统地访问每个顶点及其相邻顶点来探索图，在回溯之前尽可能深入。DFS 超出了本书的范围。如果您不熟悉 DFS，请查阅在线资源或其他参考资料以获取更多信息。

访问 https://www.geeksforgeeks.org/depth-first-search-or-dfs-for-a-graph/ 以获取更多信息。

- 4. 递归调用 DFS 函数，根据当前已访问单元格定位下一个路点。如果到达死胡同，则回溯到上一个单元格。

- 5. 重复步骤 4，直到迷宫完全生成，然后返回完成的迷宫。

随机无环迷宫生成器算法的复杂度为 O(n * m)，其中 n 表示行数，m 表示迷宫的列数。

我们开发了一个新类 MazeGenerator，它在内部使用 DFS 算法来帮助从入口单元格找到出口单元格的路径，确保没有循环路径。

MazeGenerator 类的定义可在 Demo3e 项目中找到，该类主要提供了两个可调用的重载函数来生成迷宫：

- * void GenerateMaze(int Entry[2], int Exit[2])
- * void GenerateMaze()

前者接受两个参数，以指定入口和出口点生成迷宫，而后者使用当前保存的默认入口和出口点来创建新迷宫。

迷宫数据存储在一个二维数组中，该数组使用标志来指示单元格是空还是阻塞，以及标记入口和出口点。在生成新迷宫时，Generate 函数在开始时使用 `FlagWall` 标志初始化所有单元格：

```
int** _maze;
...
//Initialize the maze with wall blocks
for (int row = 0; row < _rows; ++row)
{
for (int col = 0; col < _cols; ++col)
{
_maze[row][col] = FlagWall;
}
}
```

接下来，入口和出口点的单元格分别用 FlagEntry 和 FlagExit 标志标记：

```
//Set maze entry and exit flags
_maze[_entry[1]][_entry[0]] = FlagEntry;
_maze[_exit[1]][_exit[0]] = FlagExit;
```

调用 DFS 函数执行生成迷宫的递归搜索：

```
//Find the path that starts at the entry point and leads to the exit.
DFS(_entry[0], _entry[1]);
```

迷宫生成过程的关键在于 DFS 函数。该函数首先打乱 directions 数组中的四个移动方向，然后遍历这些方向以检查当前单元格周围的相邻单元格。如果相邻单元格已被访问或超出边界，则将其忽略；否则，将相邻单元格标记为 FlagEmpty 标志。

对于新标记的相邻单元格，递归调用 DFS 函数以查找可用于继续路径的下一个单元格：

```
/* Function: DFS
 * Use Deep First Search method to visit the next cell
 * Parameters:
 * Rows: Count of rows of the maze
 * Columns: Count of columns of the maze
 */
void DFS(int row, int col)
{
int directions[] = { UP, DOWN, RIGHT, LEFT };
Shuffler::FisherYatesShuffle(directions, 4);
for (int dir = 0; dir < 4; ++dir)
{
int direction = directions[dir];
int newRow = row + 2 * dirRow[direction];
int newCol = col + 2 * dirCol[direction];
//Check if the new cell is valid
if (newRow >= 0 && newRow < _rows &&
    newCol >= 0 && newCol < _cols &&
    _maze[newRow][newCol] == FlagWall)
{
    //Carve the path by setting the cells connecting the two cells to
    //be empty
    _maze[row + dirRow[direction]][col + dirCol[direction]] =
    FlagEmpty;
    _maze[newRow][newCol] = FlagEmpty;
    //Recursively find the next waypoint on the path to the exit
    DFS(newRow, newCol);
}
}
```

为了更好地理解该算法及其在实际迷宫生成场景中的应用，请查看 Demo3e 项目中的源代码。

## Demo3e：迷宫生成

为了演示在真实可视化游戏中使用新创建的 MazeGenerator 类，Demo3e 随机生成迷宫并可视化结果。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_117_0.png)

图 3.6 – 由随机无环迷宫生成器算法生成的迷宫

Demo3e 类在调用 Start 函数时实例化 MazeGenerator，并在 EndGame 函数中将其销毁。然后可以调用 GenerateMaze 函数来创建迷宫：

```
void Demo3e::Start()
{
  ...
  _mazeGenerator = new MazeGenerator(MAZE_ROWS, MAZE_COLS);
  _mazeGenerator->GenerateMaze();
}

void Demo3e::EndGame()
{
  if (_mazeGenerator != nullptr)
  {
    delete _mazeGenerator;
    _mazeGenerator = nullptr;
  }
  __super::EndGame();
}
```

接下来，可以调用 MazeGenerator 类的 GetMaze 方法来检索迷宫的数据矩阵。Demo3e 类在渲染场景之前使用此方法：

```
void Demo3e::DrawFrame()
{
  int** maze = _mazeGenerator->GetMaze();
  ...
}
```

我们建议深入了解该算法的最佳方式是探索 Demo3e 项目的源代码。

在介绍完过程式迷宫生成后，我们现在将转向游戏开发中的另一种基本优化技术：对象池。在下一节中，我们将深入探讨池化方法及其在游戏开发中的优势。

## 对象池

对象池的策略是重用对象，而不是频繁创建和销毁它们。池化有助于减少内存开销并提高性能，尤其是在资源密集型游戏中。

在游戏中，动态生成和销毁对象很常见。在射击子弹时尤其重要。每次发射子弹时，都会创建一个对象。当子弹击中某物或其生命周期结束时，对象会被销毁。在游戏会话过程中，玩家可能会发射数千颗子弹，导致数千次内存分配和释放。这可能导致性能问题、内存碎片化、溢出，甚至潜在的错误。

对象池是避免上述问题的有效解决方案。对象池包含预定义数量的预创建子弹，每个子弹都有一个 IsActive 标志，指示子弹是可用还是正在使用。当需要生成新子弹时，可以调用池的 GetObject 函数来定位池中非活动子弹，将其 IsActive 标志设置为 true，并返回子弹对象以模拟生成过程。当子弹的生命周期结束时，它会被返回到池中，并且子弹的 IsActive 标志将重置为 false。

让我们详细探讨池化算法，以了解游戏对象在池内是如何管理的。

## 概述池化算法

ObjectPool 类的核心是池本身。要定义池，我们需要三个关键元素：

- 一个基类 PoolableObject，它作为实际对象（如 Bullet）的基类。
- 一个模板类 ObjectPool，它管理并包含对象池。
- _pool 本身，表示为指向分配内存的指针，该内存保存 PoolableObject 实例列表。

ObjectPool 类执行以下四项工作：

- GetObject：通过从池中检索非活动对象来模拟对象创建。
- ExpandPool：如果没有可用的非活动对象，则使用指数增长策略增加池大小——加倍大小并创建额外对象——然后返回一个非活动对象。
- ReturnObject：当不再需要对象时，通过将对象返回到池中来模拟对象销毁。
- Update 和 Draw：管理池中活动对象的更新和渲染。

让我们查看实际的 C++ 类声明，以更好地理解对象池：

```
//The base class which serves as a base for actual poolable objects
class PoolableObject
{
protected:
    bool _isActive;
    float _lifespan;
public:
    void Activate() { _isActive = true; }
    void Deactivate() { _isActive = false; }
    void SetLifespan(float Seconds) { _lifespan = Seconds; }
    float GetLifespan() { return _lifespan; }
    float DecreaseLifeSpan(float Seconds) {
        _lifespan -= Seconds;
    }
    bool IsActive() { return _isActive; }
    virtual void Update(float ElapsedSeconds) = 0;
    virtual void Draw() = 0;
};
```

以下是 ObjectPool 模板类的代码实现。为了清晰概述其功能，此处仅列出了方法声明。有关完整实现，请参阅 ObjectPool.h 文件：

```
//A template class which manages and contains the pool of objects
template<class T>
class ObjectPool
{
private:
    T** _pool;
    int _poolSize;
    int _activeCount;
    void ExpandPool();
    T* GetObject();
    void ReturnObject(T* objToReturn);
    void Update(float ElapsedSeconds);
    void Draw();
};
```





要了解有关ObjectPool的详细实现和实际应用，请探索Demo3f项目中的源代码。

### 应用对象池

在此演示中，场景中存在一个角色，玩家使用第三人称视角来观察它。单击鼠标左键发射子弹。每个子弹的生命周期为3秒，时间到期后将被禁用。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_121_0.png)

图 3.7 - 发射池化子弹

Demo3f定义了一个继承自PoolableObject类的Bullet类，使其能够由_pool管理，_pool是ObjectPool的一个实例。因此，_bulletPool变量在Demo3f.h文件中被定义为Demo3f类的成员：

```
ObjectPool<Bullet> _bulletPool;
```

有关Bullet类的更多详细信息，请参阅以下代码实现：

```
class Bullet : public PoolableObject
{
private:
    Vector3 _position;
    Vector3 _velocity;
    float _radius;

public:
    void SetPosition(Vector3 Position, Vector3 Velocity) {
        _position = Position;
        _velocity = Velocity;
    }
    void Update() {
        if (_isActive) {
            _lifespan -= ElapsedSeconds;
            _position.x += _velocity.x * ElapsedSeconds;
            _position.y += _velocity.y * ElapsedSeconds;
            _position.z += _velocity.z * ElapsedSeconds;
        }
    }
    void Draw() override {
        if (_isActive) {
            DrawSphere(_position, _radius, RED);
        }
    }
    void Activate() override {
        super::Activate();
        _lifespan = BULLET_LIFETIME;
    }
}
```

恭喜你完成了第3章！你现在已经了解了一些有价值的算法，并学习了如何将它们应用到游戏开发实践中。我们希望你能迫不及待地将这些新技术付诸实践，并为你的工作增添新的创造力和效率层。享受这段旅程，在让你的游戏开发项目栩栩如生的过程中玩得开心！

### 摘要

本章探讨了几种对游戏开发至关重要的关键算法和技术，从随机化开始。它介绍了在C++中生成随机数的概念。随机化是许多游戏机制的基础，确保每次游玩时体验都保持新鲜和动态。

在此基础上，本章接着介绍了选择算法。它涵盖了随机选择，这对于从数据集中选取元素很有用。还讨论了加权随机选择，允许开发者为不同结果分配不同的概率，这非常适合某些物品或事件比其他更稀有的游戏。此外，还探讨了独占选择（确保无重复），用于生成角色。这些概念通过Demo3a和Demo3b中的C++代码示例得以体现，展示了实际实现。

接下来介绍了洗牌，并详细解释了Fisher-Yates洗牌算法。该技术通过洗一副牌来演示。Demo3c展示了Fisher-Yates算法在C++中如何应用来随机化牌组中卡片顺序的逐步过程。

洗牌之后，介绍了一些C++ STL排序函数。`quick_sort`函数在Demo3d中被使用，演示了如何高效地整理手中的牌，确保它们按正确顺序排列。

本章随后将重点转移到过程生成，这是一种动态创建游戏内容的强大方法。在此部分，使用了随机亚克力迷宫生成器算法来构建一个有一个入口和一个出口的迷宫，提供了过程生成实际应用的动手示例。Demo3e说明了生成迷宫的逐步过程。

最后，本章以对象池的讨论结束，对象池是一种通过重用固定对象池而不是反复创建和销毁对象来高效管理内存的技术。此部分演示了如何在游戏中应用对象池来管理有限数量的子弹。通过采用指数增长策略，对象池会根据需要扩展。

在下一章中，重点将转移到显示2D图形和创建视觉效果的技术，为游戏开发的视觉方面奠定基础。

# 第2部分

## 图形算法实践

在此部分，重点转移到游戏开发的视觉基础：图形渲染。无论你是构建经典的2D横向卷轴游戏还是完全沉浸式的3D世界，了解如何渲染和控制视觉元素对于提供引人入胜的游戏体验至关重要。

你将从探索2D图形渲染开始，学习如何高效加载和操作图像，应用混合技术，并创建视差滚动和等距投影等视觉效果。从那里，旅程继续进入摄像机系统，这对于玩家如何查看和与游戏世界交互至关重要。你将获得构建多种摄像机类型的实践经验，包括第三人称、轨道和分屏视图。

接下来，你将深入现代3D图形的世界，涵盖从GPU角度探讨的着色器编程、照明和渲染管道等主题。随着进度的推进，你将学习如何通过高级渲染策略和自定义着色器来增强场景的真实感和性能。

最后，你将通过构建一个完整的3D游戏世界（包含地形、天空盒、动画角色、粒子效果等）将所有这些元素结合起来，并高效且逼真地进行渲染。

此部分包括以下章节：

- 第4章，2D渲染与效果
- 第5章，摄像机与摄像机控制
- 第6章，3D图形渲染
- 第7章，渲染3D游戏世界

# 4

# 2D渲染与效果

在本章中，我们将深入探讨2D图形渲染的核心原理和实用技术，了解现代GPU如何处理2D操作。虽然2D视觉常常被3D引擎所掩盖，但它在许多游戏场景中仍然至关重要——无论是独立的横向卷轴游戏，还是完全3D标题的用户界面。你将学习如何高效加载和管理图像，应用颜色和Alpha混合以创造引人注目的视觉效果，并集成N-patch纹理等实用功能来构建灵活、可调整大小的UI元素。

超越简单的精灵绘制，本章还涵盖了视差滚动，这是一种在横向卷轴背景中创造深度的流行方法，以及等距投影，它让你能够在2D网格上传达伪3D感觉。通过一个专门的示例项目，你将发现如何为精灵制作动画，合并多个图层以创建沉浸式场景，并使用加法或减法混合模式在图像之间平滑过渡。在本章中，你将学习：

- 了解幕后的2D图形操作
- 使用2D纹理渲染
- 使用屏幕滚动
- 渲染等距地图

到本章结束时，你将拥有一套用于2D游戏开发的强大工具包：从显示精灵和编排精美的类粒子效果，到创建完整的等距世界和直观、高质量的用户界面。这个基础将确保你的2D或混合2D/3D项目既具有视觉吸引力，又能高效渲染。

## 技术要求

通过GitHub URL下载并打开项目，以打开本章演示的示例项目：https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main

Knight Visual Studio解决方案（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight）中的以下项目被用作本章的示例：

| 项目名称 | 描述 |
| :--- | :--- |
| Demo4texops | 此项目包含Knight中各种纹理绘制功能的多个演示代码片段。使用回车键或鼠标左键浏览它们。 |
| Demo4ss | 此项目演示了多层背景的视差侧向滚动。 |
| Demo4iso | 此项目演示了如何渲染等距地图。 |

表 4.1 – 本章示例2D图形项目

## 了解幕后的2D图形操作

在此部分，在开始编写一行代码来处理2D图形图像之前，让我们先了解一下现代一代GPU硬件和显示驱动程序如何在幕后处理图形图像。

## 将纹理作为图像加载和渲染

GPU硬件实时渲染和处理图形图像数据。实时渲染现在主要由现代一代GPU管理。因此，了解与图形硬件相关的关键概念对于开发具有流畅视觉效果和良好运行时性能的游戏至关重要。





图 4.1 展示了如何从存储设备上的图形文件将静态图像渲染到屏幕上的过程。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_129_0.png)

图 4.1 – 在屏幕上显示图像的过程

在图 4.1 中，图像首先由 CPU 从二级存储（例如，硬盘或云端）加载到系统内存中，然后作为纹理上传到 GPU 的视频内存（VRAM）。

VRAM 被分为显示内存（驱动屏幕上显示的内容）和离屏内存（用于纹理和其他渲染数据）。要显示图像，GPU 通过 **位块传输（bit-block transfer）** 将纹理中的像素数据复制到显示内存中，这是在内存位置之间移动像素块的基本操作。

因此，渲染 2D 图像依赖于 CPU 和 GPU 之间的协调，以高效移动图像数据。

Demo4TexOps 项目包含一组与 2D 图形相关的示例代码，每个功能都在继承的 Entity 类中实现和演示。基类相对简单，如第 2 章所示：

```
class Entity {
    public:
        virtual void Create() = 0;
        virtual void Update(float elapsedTime) {};
        virtual void Draw2D() = 0;
        virtual void Release() = 0;
        bool isReady;
        string title;
        string description;
        Entity();
};
```

对于每个演示，我们通过重写上述基类中的 Create() 函数来创建和加载所需资源。

主应用程序类 Demo4TexOps 负责创建演示实体数组，并按顺序从第一个运行到最后一个。您可以按回车键或鼠标左键切换到下一个演示。

第一个演示实体是 SimpleDrawTextureDemo 类。此演示展示了如何使用 Knight 执行上述过程来加载和显示图像。如前所述，我们需要先将图像加载到系统内存中，然后将其上传到视频内存以存储为纹理。此部分在 SimpleDrawTextureDemo 的 Create() 函数中处理：

```
void SimpleDrawTextureDemo::Create()
{
    Image art = LoadImage("resources/textures/demoart.png");
    texture = LoadTextureFromImage(art);
    UnloadImage(art);
    isReady = true;
}
```

在上述代码中，Image 是 Knight 提供的用于在系统内存中存储图形文件数据的数据结构。下一步是使用 LoadTextureFromImage() 将图像数据解码并上传到 VRAM，作为 Texture2D 格式资源。

一旦在 VRAM 中准备好纹理，就无需在系统内存中保留图像数据的副本。除非您预见到近期需要重新上传相同的图像数据到 VRAM，否则调用 UnloadImage() 释放不再需要的系统内存是良好做法。

在退出 Create() 函数之前，我们将 isReady 变量设置为 true。这使主应用程序类知道是否需要调用 Create() 函数，以确保资源已全部就绪，可运行演示类。

Create() 函数的对应函数是 Release() 函数。它确保资源被正确释放，并且状态已更新：

```
void SimpleDrawTextureDemo::Release()
{
    UnloadTexture(texture);
    isReady = false;
}
```

在屏幕上绘制纹理的实际操作在 Draw2D() 函数中执行：

```
void SimpleDrawTextureDemo::Draw2D()
{
    Vector2 position = {(float)(SCREEN_WIDTH - texture.width) / 2.0f,
                        (float)(SCREEN_HEIGHT - texture.height) / 2.0f};
    DrawTextureV(texture, position, WHITE);
}
```

这里，我们使用 raylib 的纹理绘制函数 DrawTextureV()。它接受需要绘制的纹理、屏幕坐标位置（纹理的左上角）以及与纹理混合的颜色，以在屏幕上渲染结果。

由于 DrawTextureV() 使用纹理的左上角作为绘制原点，如果我们希望将图像居中显示在屏幕上，则需要计算适当的位置。在 Knight 中，两个常量 SCREEN_WIDTH 和 SCREEN_HEIGHT 定义了应用程序窗口的尺寸。raylib 中的 Texture2D 结构包含 width 和 height，表示纹理的尺寸。要找到居中纹理的正确左上角位置，我们用 SCREEN_WIDTH 减去纹理的宽度并除以 2 来获取 x 坐标；y 坐标的计算同样适用，使用 SCREEN_HEIGHT 和纹理的高度。

结果如图 4.2 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_132_0.png)

图 4.2 - 运行 SimpleDrawTextureDemo 在屏幕中心绘制纹理

为获得最佳性能，请将尽可能多的所需纹理预加载到 GPU 内存中，以最大限度减少重复上传的需求。但是，由于 GPU 内存有限，过度使用会促使驱动程序交换或丢弃纹理，从而损害性能。仔细规划内存使用情况——特别是纹理大小和格式——可确保您的场景保持在典型的 GPU 限制范围内，同时仍然看起来视觉效果丰富。

## 选择合适的纹理格式

创建纹理时，我们可以指定其格式。格式决定了单个像素的存储方式以及是否使用压缩。我们知道屏幕由像素组成，每个像素存储红、绿、蓝通道的值，可能还包括额外的透明度值。图 4.3 显示了 Knight 支持的常见像素格式及其占用的内存。

最常见的最高质量格式是 32 位全彩 R8G8B8A8 格式，但通常，根据用例，我们可以使用更节省内存的格式。

当然，这完全取决于源美术。对于卡通或动漫/漫画风格的绘图，可能使用的颜色数量少于照片级逼真的图像。

例如，如果图像用作图形掩码，每个像素可能只需要一位来表示是否应绘制。对于颜色较少或较简单的图像，R5G6B5 格式（红色和蓝色各五位，绿色六位）可能就足够了。它可立即减少 50% 的纹理内存。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_133_0.png)

现代 GPU 还支持各种压缩纹理格式，以在视频内存中存储更多图形数据。这些被称为有损压缩格式，因为它们通过牺牲人眼难以感知的细微细节来减少所需内存。在节奏快速的游戏中，丢失一些视觉细节通常不是问题。以下是一些常见的压缩纹理格式：

| 格式 | 描述 |
| :--- | :--- |
| DXT1 (*.dds) | 提供最高的压缩比，但不支持 alpha 通道（透明度），或者使用 1 位 alpha（透明或不透明）。它以大约 6:1 的比率压缩图像。 |
| DXT3 (*.dds) | 支持显式 alpha，这意味着它在不进行额外插值的情况下存储透明度信息，从而更好地控制 alpha 混合。它适用于 alpha 通道没有平滑过渡的纹理。 |
| DXT5 (*.dds) | 与 DXT3 类似，但带有插值 alpha，允许更灵活、更细腻的透明度。此格式非常适合具有透明度渐变的纹理（例如，烟雾、雾气）。 |
| ETC1 | 专为 RGB 纹理（无 alpha 通道）设计，ETC1 为移动平台提供良好的压缩。它通常用于不需要透明度的场景。 |
| ETC2 | 在 ETC1 的基础上扩展了对透明度（RGBA 纹理）的支持，为现代移动应用程序提供更好的图像质量和压缩效率。 |
| ASTC | 它允许可变比特率（从每像素 4 位到每像素 12 位），这意味着开发者可以为每个纹理选择图像质量和内存使用之间的最佳权衡。它还支持 RGB 和 RGBA 纹理，并可以高效压缩具有精细细节或复杂色彩渐变的纹理。ASTC 也具有高度可扩展性，可以在实时渲染中处理不同级别的细节（LOD）。 |
| ATC_RGB<br>ATC_RGBA | ATC 用于高通的 Adreno GPU，这些 GPU 在许多 Android 设备中很常见。它支持 RGB 和 RGBA 纹理。 |
| Crunch | Crunch 是 Unity 和其他游戏引擎用于压缩纹理的格式，尤其是用于 WebGL 或移动游戏。它通过结合 DXT 和 ETC 格式并添加额外压缩，在保持可接受的视觉保真度的同时实现更高的压缩比。 |





让我们来看第二个演示类 CompressTextureDemo（在 Demo4TexOps.cpp 中）。这次，我们加载了两个纹理。它们实际上是同一张图片，但一个是原始未压缩格式，另一个是压缩的 DXT3 格式。原始纹理大小为 3.03 MB，而压缩后的纹理减小到 896KB。在 Create() 函数中，我们加载这两个纹理：

```cpp
void CompressTextureDemo::Create()
{
    Image art_org = LoadImage(".../resources/textures/demoart.png");
    original = LoadTextureFromImage(art_org);
    UnloadImage(art_org);
    Image art_cmp = LoadImage(".../resources/textures/demoart.dds");
    compressed = LoadTextureFromImage(art_cmp);
    UnloadImage(art_cmp);
    isReady = true;
}
```

在上述代码片段中，Knight 将根据源文件的格式确定文件格式并创建纹理。在这个演示类中，我们将未压缩纹理和压缩纹理图像并排渲染，以便您可以在以下代码中进行可视化比较：

```cpp
void CompressTextureDemo::Draw2D()
{
    Vector2 position = { 0, (float)(SCREEN_HEIGHT - original.height)/ 2.0f };
    DrawTextureEx(original, position, 0, 0.5f, WHITE);
    position.x += original.width / 2+100;
    DrawTextureEx(compressed, position, 0, 0.5f, WHITE);
}
```

如图 4.4 所示，这两个纹理之间的可视差异不大：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_136_0.png)

图 4.4 - 原始和压缩纹理格式的并排可视质量比较

> **注意**
> 请记住，某些压缩纹理格式对宽度和高度有二次幂限制。例如，尺寸 512x1024 或 2048x64。

选择合适的压缩纹理格式取决于游戏或应用程序的具体需求，包括平台、内存限制和所需的可视质量。

至于压缩比，它们可能取决于算法和原始图像的内容，范围从 1/6 到 1/2。为了进行非常粗略的估算，我们可以假设平均压缩比为 1/3。这样我们就可以粗略估算所需的 GPU 内存数量。

许多视觉效果惊人的 AAA 游戏所需的图形数据远超典型显卡可用的内存。然而，它们会仔细管理每帧的内存使用量，确保所用数据量保持在普通玩家硬件的限制范围内。

除了在适当时选择压缩纹理格式外，我们还可以通过避免多次加载同一张纹理图像来减少图形内存使用量。下一节将演示缓存的概念——一种高速数据存储层，用于存储数据子集（通常是暂时性的），以便未来对该数据的请求可以比访问数据的主存储位置更快地得到服务。

## 使用缓存避免重复加载同一纹理

游戏屏幕通常使用数百个纹理，其中有许多重复项（例如森林中 50 棵相同的树）。如果没有管理，这些纹理可能会不必要地加载多次。纹理缓存是一个数据存储层，强制执行以下规则：

- 通过跟踪 VRAM 中已加载的纹理来防止重复
- 再次请求时提供现有纹理
- 仅在需要时加载新纹理
- 管理容量限制——无论是允许的最大纹理数量，还是可用 VRAM 大小。

当纹理缓存达到容量时，必须驱逐现有纹理以腾出空间给新纹理。最常见的驱逐策略称为最近最少使用（LRU），它会移除最长时间未被访问的纹理。

## 实现 LRU 纹理缓存

下一个示例项目 LRUTextureCacheDemo（位于 Demo4TexOps 的 LRUTextureCacheDemo.cpp 中）演示了如何实现 LRU 纹理缓存。以下代码定义了 LRUTextureCacheDemo.h 中的 TextureCache C++ 类：

```cpp
class TextureCache {
private:
    struct CacheEntry {
        Texture2D texture; //the actual loaded texture object
        list<string>::iterator lru_it; //the position iterator
    };
}
```

前面代码的第一部分定义了 CacheEntry 结构体中已加载纹理的数据条目。CacheEntry 存储在一种新的集合类型 unordered_map 中：

```cpp
unordered_map<string, CacheEntry> cache;
```

unordered_map 是基于哈希表的关联容器，用于存储具有唯一键的键值对形式数据，并根据关联键提供快速值检索。在这里，我们使用字符串（纹理的图像文件名）作为键，在缓存中存储 CacheEntry 类型数据。

与数组或列表相比，使用 unordered_map 的优势在于性能。在 unordered_map 中查找特定元素的时间复杂度为 O(1)。当缓存中存储了数百个纹理时，这优于数组和列表的 O(N)。

我们还需要定义一个纹理图像文件名列表，在变量 lru_list 中表示最近使用的纹理列表。列表的头元素是最近使用纹理的文件名，尾元素是最近最少使用的纹理文件名：

```cpp
list<string> lru_list; // Most recently used list
```

为简单起见，我们将限制 TextureCache 实现中可以存储的最大纹理数量。我们需要两个变量来跟踪允许的最大数量和当前加载的纹理数量：

```cpp
size_t max_size; //maximum number of textures allowed
size_t current_size = 0; //current number of textures
```

类的构造函数设置了此纹理缓存中可以存储的最大纹理数量：

```cpp
TextureCache(size_t size) : max_size(size) {}
```

最重要的是 GetTexture() 函数。该函数实现了缓存机制的核心逻辑：

```cpp
Texture2D* GetTexture(const std::string& filePath)
{
    auto it = cache.find(filePath);
    if (it != cache.end()) { //we find one!
        // Move to front of LRU list (most recently used)
        lru_list.erase(it->second.lru_it);
        lru_list.push_front(filePath);
        it->second.lru_it = lru_list.begin();
        NumHit++;
        return &it->second.texture;
    } else //nope, there is no such texture found
        NumMiss++;
}
```

前面的代码通过 NumHit（缓存命中——找到并返回纹理）和 NumMiss（缓存未命中——不存在这样的纹理）计数器来监控缓存性能。

该函数的其余部分使用 LoadTexture() 加载纹理，并检查是否仍有可用空间来存储纹理。如果达到允许的最大纹理数量，我们只需删除 lru_list 的最后一个元素，为新加载的纹理腾出空间：

```cpp
Texture2D texture = LoadTexture(filePath.c_str());
//...
if (current_size >= max_size && !lru_list.empty()) {
    string lru_key = lru_list.back(); //get the Last element
    UnloadTexture(cache[lru_key].texture); //unload texture
    cache.erase(lru_key); //remove data
    lru_list.pop_back(); //remove reference as well
    current_size--; //update current size
}
```

代码的最后一部分是将新添加的纹理加入缓存，并将其设为最近使用的纹理（lru_list 的头部）：

```cpp
lru_list.push_front(filePath);
cache[filePath] = { texture, lru_list.begin() };
current_size++;
return &cache[filePath].texture;
}
```

TextureCache() 类的演示用法在 LRUTextureCacheDemo.cpp 中实现。与其他演示一样，它重写了 Create() 和 Draw2D() 函数。与其他演示代码不同，我们在这里不预加载所需的纹理：

```cpp
void LRUTextureCacheDemo::Create()
{
    isReady = true;
}
```

相反，所有必需的纹理仅在需要时加载。textureCache 将管理新纹理的加载，并避免加载已存在的纹理：

```cpp
void LRUTextureCacheDemo::Draw2D()
{
    int index = ((int)GetTime()/2) % texturePaths.size();
}
```

前面的代码根据游戏应用程序启动以来的时间计算所需纹理的索引，并将文件名传递给 textureCache 的 GetTexture() 函数：

```cpp
Texture2D* texture=
    textureCache.GetTexture(texturePaths[index]);
```

如果没有缓存，Draw2D() 会每帧重新加载相同的纹理，迅速耗尽 VRAM。我们的纹理实现通过重用现有纹理来防止这种冗余加载。

代码的其余部分显示 lru_list 的内容，因此您可以了解该列表如何维护最近使用的纹理：

```cpp
// Draw the texture
DrawTexture(*texture, SCREEN_WIDTH / 2 - texture->width / 2, SCREEN_HEIGHT / 2 - texture->height / 2, WHITE);
// Draw cache info
DrawText(TextFormat("Cache Size: %d/%d Hit:%d, Miss:%d", textureCache.Size(), textureCache.MaxSize(), textureCache.NumHit, textureCache.NumMiss), 10, 30, 20, WHITE);
for (int i = 0; i < textureCache.Size(); i++) {
    DrawText(TextFormat("Texture:%s", textureCache.GetTexturePath(i).c_str()), 15, 75 + i * 30, 20, (i == index) ? GREEN : WHITE);
}
```





运行演示时，观察 lru_list 内容如何动态变化。虽然我们显示 4 个纹理，但故意将缓存大小限制为 3。这会强制缓存在满后持续驱逐最近最少使用的纹理。在图 4.5 中，命中次数（成功复用现有纹理而无需加载新纹理）为 403 次，未命中次数（需要加载新纹理）为 5 次。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_141_0.png)

图 4.5 - 使用纹理缓存有效管理纹理资源

在下一节中，让我们继续探索更多 2D 纹理渲染特性。

## 使用 2D 纹理渲染

到目前为止，我们只是将整个纹理图像渲染到屏幕上。不过，raylib 还提供了更详细的纹理渲染控制。在本节中，我们将探索以下内容：

- 仅渲染源纹理图像的部分区域
- 按特定角度旋转图像
- 混合源图像和目标图像的颜色

## 从源纹理渲染部分区域

下一个演示类 DrawPartialRotateDemo 演示了 Knight 提供的另外两个纹理渲染特性。

```
Rectangle sr = { 393, 6, 498-393, 431-6 };
Vector2 position = { (float)(SCREEN_WIDTH - sr.width) / 2.0f, (float)(SCREEN_HEIGHT - sr.height) / 2.0f };
Vector2 origin = { 0.0f, 0 };
DrawTextureRec(texture, sr, position, WHITE);
```

矩形 sr 仅包含源纹理中的一个小区域。position 是裁剪后纹理的左上角。有趣的是 origin 向量。它作为子纹理内部枢轴点的位置。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_142_0.png)

图 4.6 - 仅从源纹理渲染部分矩形区域

## 旋转纹理图像

第二部分是能够对纹理应用旋转：

```
position = { 300, 300 };
Rectangle dr = { position.x, position.y, fabs(sr.width), fabs(sr.height) };
currentAngle += 40 * timeDiff;
if (currentAngle > 360) currentAngle -= 360;
DrawTexturePro(texture, sr, dr, origin, currentAngle, WHITE);
```

在上述代码中，我们使用了纹理绘制函数 DrawTexturePro() 的更高级版本。这使我们能够控制纹理的旋转，并指定需要使用源纹理的哪个区域。

由于我们希望纹理持续旋转，每一帧的 currentAngle 都会增加 40 * timeDiff。这就是我们如何利用两帧之间的时间差来实现平滑的旋转动画。

当然，当 currentAngle 的值超过 360 度时，我们需要将其修剪到有效范围内。

## 颜色混合

颜色混合是计算机图形学中用于根据特定混合模式或操作将两种颜色（源颜色和目标颜色）组合以生成最终颜色的技术。它主要用于 2D 和 3D 渲染，以模拟各种视觉效果，例如透明度、光照、阴影，以及发光、加法效果或变暗等更复杂的图形样式。

在颜色混合中，每个像素都有一个源颜色（通常来自纹理或正在绘制的图形）和一个目标颜色（通常是屏幕上已存在的像素颜色）。最终输出颜色是根据特定的混合操作将这两种颜色组合而确定的。颜色混合操作的基本组件包括：

- 源颜色 (SRC)：正在绘制的像素的颜色。
- 目标颜色 (DST)：屏幕上已存在的像素颜色。
- 源 Alpha (SRC_ALPHA)：源像素的 Alpha（不透明度）值，范围从 0（完全透明）到 1（完全不透明）。
- 目标 Alpha (DST_ALPHA)：目标像素的 Alpha 值。

演示类 ColorBlendingDemo 展示了如何使用颜色混合来模拟静态图像从黎明到黄昏的不同光照周期。首先，我们需要在以下代码片段中定义一个颜色表（定义为 Color dayToNightCycle 数组），其中包含 32 种颜色，用于表示完整黎明到黄昏周期中的不同时间。对于一天中的任何时刻，我们可以从数组中选择时间最接近的颜色值来绘制图像。这样，屏幕上每个像素的最终颜色就会被 dayToNightCycle 数组中指定的颜色调制。

为了尽可能平滑地实现颜色变化，在 ColorBlendingDemo 类的以下代码片段中，我们创建了一个包含 32 种颜色的表，用于表示从黎明到黄昏的颜色变化：

```
static Color DayToNightCycle[32] = {
    // Morning (Dawn to Early Morning)
    {255, 240, 230, 255}, // Dawn (Light yellow-pink)
    {250, 220, 200, 255}, // Soft sunrise
    {240, 200, 170, 255}, // Early morning(warmer orange tones)
    //...
    {230, 240, 255, 255}, // Soft blue sky (late morning)
    //{255, 255, 255, 255} // Midday again (completes the cycle)
};
```

我们希望以稳定的速度动画化这个周期，每隔 0.5 秒到达表中的下一个颜色值。这样，我们可以在大约十六秒内循环白天和黑夜。这是在 Update() 函数中完成的：

```
void ColorBlendingDemo::Update(float elapsed)
{
    timeDiff += elapsed;
    if (timeDiff > 0.5f) {
        currentIdx++;
        timeDiff = 0.0f;
    }
    if (currentIdx >= 32)
        currentIdx = 32; // loop back to first color
}
```

我们使用变量 timeDiff 来确定是否需要增加 currentIdx 的值。这确保颜色变化不受帧率影响。

Draw2D() 中的绘图函数将使用当前颜色与纹理图像进行混合：

```
DrawTexture(texture, position.x, position.y, dayToNightCycle[currentIdx]);
```

在每一帧的 Draw2D() 调用中，我们使用 currentIdx 数组索引指示的颜色来绘制场景。场景将每 0.5 秒改变一次颜色，如图 4.7 所示。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_145_0.png)

图 4.7 - 一天中时间的过渡

现在，如果你运行此演示，结果如图 4.7 所示，你在电脑上运行示例时是否注意到哪里出了问题？

是的——虽然我们实现了所需的昼夜循环，但颜色过渡不够平滑。

问题出在我们只是从表中选取一种单一颜色。然而，表中的这些颜色无法在彼此之间提供平滑过渡。我们现在明白，仅从表中选取一种单一颜色是不够的。我们需要在 currentIdx 的颜色和 currentIdx 旁边的颜色之间进行插值，以创建中间的新颜色，从而实现更好的颜色过渡。

现在让我们继承 ColorBlendingDemo 类，并在以下代码片段中创建一个新类 SmoothColorBlendingDemo：

```
class SmoothColorBlendingDemo : public ColorBlendingDemo {
public:
    void Draw2D() override;
    SmoothColorBlendingDemo();
};
```

上述代码中的这个新派生类将重写绘图函数 Draw2D()，以实现简单平滑的颜色过渡：

```
void SmoothColorBlendingDemo::Draw2D()
{
    Vector2 position = { (float)(SCREEN_WIDTH - texture.width) / 2.0f,
                        (float)(SCREEN_HEIGHT - texture.height) / 2.0f };
    int nextIdx;
    Color c1 = dayToNightCycle[currentIdx];
    if (currentIdx < 31)
        nextIdx = currentIdx + 1;
    else
        nextIdx = 0;
    Color c2 = dayToNightCycle[nextIdx];
    float t = timeDiff / 0.5f;
    Color c = WHITE;
    c.r = (1 - t) * c1.r + t * c2.r;
    c.g = (1 - t) * c1.g + t * c2.g;
    c.b = (1 - t) * c1.b + t * c2.b;
    DrawTexture(texture, position.x, position.y, c);
}
```

在上述代码中，使用简单的线性插值来计算表中当前颜色和下一个颜色之间的过渡颜色。我们选择两个连续颜色，并使用经过的时间（存储在 timeDiff 中）来确定最终颜色，然后在 DrawTexture() 调用中将其与图像混合。

## Alpha 混合

Alpha 混合是计算机图形学中用于根据两个图像或纹理的 Alpha 值将其组合（或混合）的技术，Alpha 值表示图像中像素的不透明度或透明度。Alpha 值通常范围为 0 到 1，其中：

- 0：像素完全透明（不可见）。
- 1：像素完全不透明（完全可见）。
- 0 到 1 之间的值表示不同程度的透明度。
- 应用 Alpha 混合时，前景纹理（源）的颜色与背景纹理（目标）的颜色混合，生成的最终图像显示两者的混合，具体取决于透明度。

Alpha 混合的通用公式是：

```
FinalColor = (SourceColor * SourceAlpha) + (DestinationColor * (1 - SourceAlpha))
```

其中：

- SourceColor 是正在绘制的纹理中像素的颜色（前景）。
- SourceAlpha 是前景纹理中像素的 Alpha 值（决定透明度）。
- DestinationColor 是背景（目标）中像素的颜色。
- FinalColor 是混合操作后的结果颜色。





它的工作原理如下：

- **不透明像素（Alpha = 1）**：如果源像素完全不透明（alpha = 1），源颜色将完全覆盖目标颜色。
- **透明像素（Alpha = 0）**：如果源像素完全透明（alpha = 0），目标颜色保持不变。
- **半透明像素（0 < Alpha < 1）**：如果源像素具有半透明的alpha值，最终颜色将是源颜色和目标颜色的混合。

在许多2D和3D游戏中，alpha混合用于渲染透明或半透明纹理，例如：

- 玻璃表面
- 雾、烟或阴影
- 窗口或菜单等用户界面元素
- 粒子效果，例如爆炸或魔法咒语

alpha混合的常见用途包括：

- **透明UI元素**：alpha混合常用于在用户界面中创建透明菜单、按钮和窗口。
- **粒子效果**：火、烟或爆炸等效果通常使用alpha混合来创建逼真的视觉效果。
- **阴影和光晕**：alpha混合可用于渲染柔和阴影、光照效果或物体周围的发光光晕。
- **过渡和淡入淡出**：alpha混合通常用于将对象淡入或淡出视图，创建平滑过渡。

Alpha混合是图形编程中的一项基本技术，可用于创建视觉效果丰富且身临其境的场景。通过控制纹理的不透明度并将其与背景混合，您可以创建透明、半透明、阴影等效果。该技术广泛应用于游戏开发、UI设计和数字艺术，以提升视觉质量和深度。

演示类SceneTransitionDemo展示了如何使用默认的alpha混合功能来创建平滑过渡，以切换两张图像的显示。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_148_0.png)

图 4.8 - 使用alpha混合渲染两张图像的过渡

图 4.8 展示了五张按顺序排列的截图，从左到右说明了过渡效果。第一张图像的alpha从1.0（完全不透明）变为0.0（完全透明），而第二张图像的alpha从0.0变为1.0。因此，第一张截图仅显示第一张图像，最后一张仅显示第二张图像。中间的截图则显示两张图像重叠，透明度各不相同。

让我们来看看如何在SceneTransitionDemo.cpp中实现这种带有alpha混合的场景过渡动画。首先，我们将在Create()函数中加载scene1和scene2 Texture2D对象：

```
Image art1 = LoadImage(".../resources/textures/mga1.png");
scene1 = LoadTextureFromImage(art1);
Image art2 = LoadImage(".../resources/textures/mga2.png");
scene2 = LoadTextureFromImage(art2);
```

为了创建类似乒乓球的平滑过渡效果，我们可以使用sin()函数来生成该值。这在Update()函数中处理：

```
void SceneTransitionDemo::Update(float elapsed)
{
    elapsed_time += elapsed;
    currentProgress = (std::sin(2 * 3.14159f * 0.1f * elapsed_time) + 1) *
    0.5f;
}
```

currentProgress的结果用于在Draw2D()函数中计算两个纹理的实际alpha值：

```
void SceneTransitionDemo::Draw2D()
{
    Vector2 position = { (float)(SCREEN_WIDTH - scene1.width) / 2.0f,
        (float)(SCREEN_HEIGHT - scene1.height) / 2.0f };
    Color c1 = WHITE;
    c1.a = (int)(currentProgress * 255.9f);
    Color c2 = WHITE;
    c2.a = 255 - c1.a;
    DrawTexture(scene1, position.x, position.y, c1);
    DrawTexture(scene2, position.x, position.y, c2);
}
```

上述代码片段中，两张图像的颜色值c1和c2的最终alpha分量是从currentProgress计算得出的。

## 高级颜色和/或alpha混合模式

除了我们之前讨论的基本混合方法外，还有几种其他常用的混合方法。由于颜色通常包含alpha通道，这些方法不仅应用于颜色通道，也应用于alpha通道。

所有图形硬件支持的最常见混合方法是加法混合、乘法混合和减法混合。让我们在后续章节中了解它们的工作原理。

### 加法混合

当您在屏幕上渲染源图像时，源图像中每个像素的颜色值将被加到屏幕上像素的颜色值中，而不仅仅是覆盖屏幕上目标像素现有的颜色值。简单来说，加法混合将源颜色和目标颜色相加，产生发光或变亮的效果。

如果我们编写伪代码来实现上述行为，它将如下所示：

```
FinalColor = (SourceColor * 1) + (DestinationColor * 1)
```

在典型的24位颜色系统中，每个颜色通道（红、绿、蓝）占用8位，范围为0到255。如果FinalColor.r的红色分量超过255，则将其限制在255。

加法混合常用于渲染光、火焰、爆炸和粒子效果，在这些效果中您希望合成结果看起来更亮。

### 乘法混合

与将源像素和目标像素值相加的加法混合不同，乘法混合将每个源颜色的红/绿/蓝分量视为全亮度值的因子，以调制目标颜色的值并产生最终值。

让我们以源像素的8位红色分量为例；如果值为127，则将其视为0.5的因子（127/255）。如果目标像素中的红色分量为255，则最终值为255 * 0.5 = 127。您可以想象，乘法混合会产生更暗的效果。实现此功能的伪代码非常简单：

```
FinalColor = SourceColor * DestinationColor
```

这用于阴影效果、光照或变暗纹理。

### 减法混合

减法混合的定义与加法混合正好相反。它从目标颜色中减去源颜色，从而产生更暗的输出。

实现减法混合的伪代码相对简单：

```
FinalColor = DestinationColor - SourceColor
```

如果源颜色的分量值大于目标颜色的分量值，则结果将被限制为零。

它可用于模拟变暗或降低某些区域的亮度。

### 结合颜色和alpha混合

颜色和alpha混合将两种颜色结合以产生动态视觉效果。使用alpha、加法或乘法混合等模式，您可以实现透明度、发光粒子、阴影和光照。您选择的模式取决于您想要创建的效果。

下一个演示类GlowDemo展示了如何使用加法混合模式在其他图像上方渲染效果。这次，让我们为我们的女神角色添加一些闪亮的魔法咒语效果。发光光线效果是由带有白色光线的纹理制作的，如图4.9所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_151_0.png)

图 4.9 – 使用加法混合模式渲染光线效果

通过结合本章前面介绍的渲染纹理部分区域和颜色混合方法的功能，我们可以生成一系列连续的动作图像，并通过依次渲染它们来创建动画效果。为了避免加载多个纹理并频繁在它们之间切换，我们可以将动画的每一帧合并到一个大纹理中。例如，我们可以将1024x128闪电动画的11帧合并到一个1024x1408纹理中，如图4.10所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_152_0.png)

图 4.10 – 将11个1024x128闪电纹理合并为一个1024x1408纹理精灵表





图 4.10 中的图像实际上是由 11 条水平闪电打击图像条组合而成，每条的尺寸为 1024 像素宽、128 像素高。它将 11 条图像条分组为一个大的 1024x1408 纹理。

我们有时将这种分组纹理称为 **精灵图表**。根据每帧的特性，你可以将动画帧的图像逐行排列，或按行优先网格排列。对于我们的闪电打击效果，由于每条单独图像条的宽度远大于高度，因此适合将所有图像条逐行排列。

示例项目 Demotexops 中的 AnimatedTexDemo.cpp 演示了如何使用分组纹理来实现动画闪电效果。

让我们来查看演示类 AnimatedTexDemo。它演示了如何渲染动画纹理。动画时间在 Update() 函数中计算：

```
void AnimatedTexDemo::Update(float elapsed){
    _anim_time += elapsed;
    if (_anim_time >= _anim_length)
        _anim_time -= _anim_length;
}
```

如上述代码所示，当 _anim_time 达到动画结束时，其值会循环回到开头。由于这是闪电效果，我们选择在 Draw2D() 函数中使用加法混合模式进行渲染：

```
void AnimatedTexDemo::Draw2D(){
    int idx = (int)(_anim_time / _anim_length * 11.0f);
    Rectangle src = {0, idx * 128, 1024, 128};
    Vector2 pos = { 300, 300 };
    BeginBlendMode(BLEND_ADDITIVE);
    DrawTextureRec(_spritesheet, src, pos, WHITE);
    EndBlendMode();
}
```

局部变量 idx 用于跟踪当前正在使用的大分组纹理中的哪条图像条。我们使用 Rectangle src 来指定要渲染的源纹理区域。这是一种非常简单却有效的实现动画效果的方法。

## N-patch 纹理

N-patch（也称为 9-patch，特指 3x3 网格时）是图形编程中使用的一种技术，用于以保留特定区域的同时允许其他区域拉伸或重复的方式缩放图像或纹理。这通常用于用户界面（UI）中，你可能希望按钮、面板或其他视觉元素根据其内容动态调整大小，同时保持边框或角落不变形。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_154_0.png)

图 4.11 – N-patch 纹理被分为 9 个区域切片。

在如图 4.11 所示的 N-patch 中，它被分为一个 3x3 网格（红色虚线将整个图像分为 3x3 网格）：

- 角落：这些区域的大小固定且不会被拉伸。它们通常对于保持图像的视觉完整性很重要（例如，圆角或装饰边缘）。
- 边缘（顶部、底部、左侧、右侧）：这些区域会根据需要水平或垂直拉伸或平铺，以适应调整大小。
- 中心：这个区域通常是最灵活的部分，可以水平和垂直拉伸或平铺。

N-patch 纹理提供以下优势：

- 保留细节：它允许你拉伸图像，同时保留重要的视觉细节，如圆角、阴影或边框。
- 灵活的 UI 元素：按钮、面板和对话框等 UI 元素可以动态调整大小，而不会丢失视觉质量。
- 内存使用高效：你不需要创建多个不同尺寸的图像版本；相反，你创建一个可根据需要调整的单个可调整大小的图像。

N-patch 纹理最常见的用途是游戏内用户界面中的图形元素：

- 按钮：9-patch 按钮图形可以随文本或按钮大小的变化动态调整大小。
- 面板和框：UI 面板或对话框可以扩展，而不会扭曲装饰性边框或角落。
- 进度条：进度条的中间部分会拉伸，但两端保持固定。

我们的演示类 NPatchDemo 演示了如何设置绘制 N-patch 纹理所需的信息。在 Create() 函数中：

```
void NPatchDemo::Create()
{
    Image art = LoadImage(".../.../resources/textures/uibkgd.png");
    _npatchTex = LoadTextureFromImage(art);
    UnloadImage(art);
    Rectangle r = { 0.0f, 0.0f, 721.0f, 289.0f };
    _ninePatchInfo = { r, 63, 54, (int)r.width - 665, (int)r.height - 239,
    NPATCH_NINE_PATCH };
    //...
}
```

在上述代码片段中，将图像加载为纹理并存储在 _npatchTex 之后，C 结构体 NpatchInfo 的变量 _ninePatchInfo 指定了源纹理中的区域以及每一侧的左/上/右/下偏移量，以创建切片。

准备好图形图像和 N-patch 设置后，我们就可以在屏幕上实际渲染它。我们在以下代码片段的 Draw2D() 函数中调用 N-patch 渲染 API：

```
Vector2 origin = { _npatchTex.width * 0.5f, _npatchTex.height * 0.5f };
DrawTextureNPatch(_npatchTex, _ninePatchInfo, _dest, origin, 0.0f, WHITE);
```

在这里，DrawTextureNPatch() 函数接受 NPatchInfo 和源纹理，以按照 _dest 矩形中指定的方式渲染缩放结果。

让我们用两种不同的尺寸绘制相同的 UI 背景纹理，以展示 N-patch 纹理在图 4.12 中的工作原理：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_156_0.png)

![](img/175d555d71dc6eb73bedfa229b3f8dfe_156_1.png)

图 4.12 – 在缩放 UI 背景 N-patch 纹理时保持边框框架的适当大小

如图 4.12 所示，演示类 NPatchDemo 会自动缩放 UI，但仍保持边框沿线框架的正确大小。

N-patch 是游戏和 UI 开发中非常有用的一种技术，它允许图像灵活缩放而不扭曲重要细节。它提供了一种干净、高效的方法来创建可调整大小的元素（如按钮、面板和进度条），同时保持高质量的视觉效果。

这也是示例项目 Demo4texops 中的最后一个演示场景。在下一节中，我们将探讨许多 2D 游戏中常见的另一个功能：屏幕滚动。

## 使用屏幕滚动

在本节中，我们将介绍一种常见的全屏滚动技术，该技术广泛用于主要是侧滚动 2D 平台游戏中，如图 4.13 所示。这类游戏通常将多个图像层作为背景，每个层具有不同的滚动速度，以营造深度感。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_157_0.png)

图 4.13 – 具有多个滚动背景层的典型侧滚动平台游戏

主角水平奔跑，而城堡和远方的山脉等背景图形则向相反方向滚动，以营造主角向前奔跑的错觉。

## 视差滚动

视差滚动是一种用于 2D 游戏和视觉设计的技术，通过让背景层相对于前景以不同速度移动来创造深度和沉浸感的错觉。这种效果模拟了现实世界中物体根据其与观察者的距离而以不同速度移动的表象。

在视差滚动中：

- 靠近观察者的对象或图层（前景）移动速度更快。
- 远离观察者的对象或图层（背景）移动速度更慢。

这创造了一种更具动态性和沉浸感的体验，使 2D 场景具有深度感，尽管它本质上是平面的。

使用视差滚动有某些优势：

- **增强的视觉深度：** 视差滚动通过模拟深度来创造更具沉浸感的体验，即使是在 2D 环境中也是如此。
- **美学吸引力：** 它增加了视觉趣味性和动态运动，使静态场景因背景运动而生动起来。
- **通用性：** 它可以用于各种类型，例如平台游戏、侧滚动射击游戏，甚至冒险游戏，以创建动态环境。

视差滚动广泛用于 2D 平台游戏、侧滚动游戏，甚至俯视游戏中，以增强视觉吸引力和沉浸感。一些示例如下：

- **2D 平台游戏：** 例如 *超级马里奥兄弟*（首次发布于 1985 年）和 *雷曼*（首次发布于 1995 年）等游戏使用视差滚动来创建多个背景层（山脉、云层、远方的山丘），这些层以不同速度移动，为游戏环境增添了深度。
- **侧滚动射击游戏：** 在例如 *合金弹头*（首次发布于 1996 年）等游戏中，视差滚动用于在玩家穿越游戏不同区域时创造速度感和沉浸感。
- **无尽跑酷游戏：** 例如 *神庙逃亡*（首次发布于 2011 年）和 *喷气背包欢乐跑*（2011 年）等游戏使用视差滚动来模拟前进运动，同时保持动态背景。





## 视差滚动的工作原理

演示项目 Demo04ss 展示了如何在 Knight 中渲染三层视差滚动背景。在典型的视差设置中，游戏场景可能包含多个层，如图 4.14 所示。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_159_0.png)

图 4.14 - 使用滚动速度不同的 3 层纹理来创建视差效果

以下是各层：

- 前景层：玩家角色、平台或交互对象。
- 中景层：树木、建筑物或其他靠近玩家但不可交互的对象。
- 背景层：非常遥远的山脉、天空或云层。

这些层以不同速度移动。例如：

- 前景以全速移动。
- 中景以前景一半的速度移动。
- 背景移动得更慢，可能只有前景速度的 1/10。

滚动计算在 Update() 函数中完成（在 Demo4ss.cpp 中）：

```
void Demo4ss::Update(float ElapsedSeconds)
{
    _super::Update(ElapsedSeconds);
    scrollingBack -= 0.1f;
    scrollingMid -= 0.5f;
    scrollingFore -= 1.2f;
    if (scrollingBack <= -background.width * 2)
        scrollingBack = 0;
    if (scrollingMid <= -midground.width * 2)
        scrollingMid = 0;
    if (scrollingFore <= -foreground.width * 2)
        scrollingFore = 0;
}
```

上述代码将纹理对齐到左侧，同时考虑到纹理被缩放为两倍大小，这会影响滚动。不同的滚动速度通过让远处的物体看起来移动得更慢来创造深度的错觉。

这种视差滚动效果增加了深度和沉浸感，增强了 2D 游戏的视觉吸引力。但是，我们如何让 2D 游戏看起来更像 3D 体验呢？让我们在下一节中探讨这一点。

## 渲染等距地图

等距地图是一种用于游戏和模拟的 2D 表示类型，用于从固定倾斜视角描绘 3D 环境。等距地图在不使用真实 3D 渲染的情况下创造深度的错觉。等距投影中最常见的视角是 30 度角，此时物体和角色看起来具有体积和深度，尽管它们存在于 2D 平面上。

我们的演示项目 Demo41so 演示了等距地图渲染。图 4.15 显示了演示的运行情况。它从瓦片组纹理中随机选取可用瓦片（如图 4.15 所示），在运行时组装一个等距瓦片地图。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_161_0.png)

图 4.15 – 在等距瓦片地图上渲染

等距地图的关键特性：

- 倾斜视图：等距地图从对角视角显示环境，通常为 30 或 45 度角，使物体看起来像是从上方和侧面观察。
- 无透视缩短：与透视投影不同，等距投影不会随着物体远离观察者而缩小物体，无论距离如何，所有物体都保持相同大小。
- 网格表示：尽管视觉效果类似 3D，但等距地图通常实现为 2D 网格。这简化了定位、交互和碰撞检测。

等距地图通常用于 2D 游戏，以营造深度和 3D 世界的错觉。它们在策略游戏、角色扮演游戏（RPG）和城市建造游戏中很受欢迎。

使用等距地图有某些优势：

- 深度感知：等距地图在保持 2D 环境的同时提供深度感，使其在不需要完整 3D 渲染复杂性的情况下具有视觉吸引力。
- 实现简单：虽然等距投影提供类似 3D 的视图，但底层逻辑仍基于 2D 网格，这简化了碰撞检测、寻路和基于瓦片的移动。
- 一致性：由于等距投影不涉及透视缩放，物体无论在地图上的什么位置都保持相同大小，从而呈现出一致且简洁的外观。

## 等距投影的工作原理

在等距视图中，世界通常以菱形网格而不是典型的方形网格表示。每个瓦片代表游戏世界中的一个单元格，放置在这些瓦片上的物体（例如，角色、建筑物）看起来是 3D 的，尽管它们是以 2D 绘制的。

在这里，单元格已被旋转和倾斜，以产生深度的错觉，使瓦片地图看起来是三维的。

要从 2D 网格渲染等距地图，需要将网格坐标 (x, y) 转换为屏幕坐标 (screenX, screenY)。通常使用以下公式进行此转换：

```
int screenX = (x - y) * TILE_WIDTH / 2;
int screenY = (x + y) * TILE_HEIGHT / 2;
```

公式中各组件的含义如下：

- TILE_WIDTH 和 TILE_HEIGHT 表示屏幕上每个等距瓦片的大小。
- 公式考虑了创建等距透视所需的倾斜和旋转。

通常，瓦片大小相对较小，例如 256x128 像素，因此我们将所有瓦片变体分组到单个纹理中，如图 4.16 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_163_0.png)

图 4.16 - 将所有瓦片变体分组到单个纹理中

但是，渲染等距地图也存在一些挑战：

- **坐标转换**：在等距屏幕坐标和网格坐标之间转换需要额外的数学计算，尤其是在检测鼠标单击或确定正在交互的瓦片时。可以通过以下代码片段完成：

```
tileX = (screenY/TILE_HEIGHT+screenX/TILE_WIDTH)/2;
tileY = (screenY/TILE_HEIGHT-screenX/TILE_WIDTH)/2;
```

计算出的 (tileX, tileY) 是瓦片的行（列）坐标。

- **渲染顺序**：重叠的瓦片和物体可能需要仔细渲染以确保正确的深度顺序（例如，确保角色根据其位置绘制在树前面或后面）。

2D 游戏中的等距渲染简化了碰撞检测等游戏机制，同时提供了视觉吸引人的伪 3D 体验。您可以扩展 Demo41so 示例项目，在地图上添加角色和其他道具。

## 摘要

本章介绍了游戏开发中经常使用的 2D 图形技术。我们对游戏开发中的 2D 渲染和效果进行了深入探讨。它解释了 2D 图像如何从存储中加载，传输到系统和视频内存，然后高效地在屏幕上渲染。本章涵盖了颜色和 Alpha 混合等基本技术，这些技术允许平滑过渡、透明度和光照调整等动态视觉效果。它还讨论了各种纹理格式、压缩方法和内存管理策略，这些对于优化图形密集型应用程序的性能至关重要。

本章进一步深入探讨了高级 2D 技术，包括视差滚动、用于灵活 UI 设计的 N-patch 纹理渲染以及等距地图渲染，以创建伪 3D 视觉体验。

通过一系列实际示例和演示项目，我们说明了如何使用 Knight 实现这些方法，强调了分层、滚动速度差异和纹理操作的重要性，以在 2D 游戏中实现深度和沉浸感。

是时候从 2D 图形进入 3D 图形的世界了，从玩家如何看到游戏世界——3D 摄像机系统开始。

# 5 摄像机和摄像机控制

摄像机是向玩家展示游戏世界的重要元素——这是他们查看和与该世界交互的方式。在深入探讨 3D 场景渲染的其他方面之前，让我们先探讨摄像机的概念及其在图形渲染中的作用。

在第 1 章和第 2 章中，我们看到了 Knight 如何使用摄像机来渲染游戏场景的示例。本章介绍了摄像机的原理，并探讨了不同游戏类型中使用的各种摄像机类型，例如第一人称射击游戏（FPS）、第三人称动作 RPG、俯视视角和电影式叙事。最重要的是，我们将了解如何使用 Knight 实现这些摄像机类型。

本章将探讨以下主题：

- 摄像机 – 玩家如何通过 3D 摄像机看到游戏世界
- 定义用于渲染场景的摄像机
- 使用内置摄像机系统
- 构建第三人称跟随摄像机、轨道摄像机和 RTS 摄像机系统
- 渲染多个分屏摄像机

本章结束时，您将了解 3D 摄像机投影的工作原理，并学会如何构建不同类型的 3D 游戏经常使用的各种 3D 摄像机系统，例如第一人称射击摄像机、第三人称跟随摄像机和轨道摄像机，并能够根据自己的 3D 摄像机需求自定义 Knight，例如在屏幕上渲染多种类型的摄像机。





## 技术要求

通过以下 GitHub URL 下载并打开项目，以在 Knight 解决方案中打开本章演示的示例项目：https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms。Visual Studio 解决方案中的以下项目用作本章的示例：

| 项目名称 | 描述 |
|---|---|
| Demo5FPC | raylib 内置第一人称摄像机的示例代码 |
| Demo53PV | 实现第三人称跟随摄像机的示例代码 |
| Demo5Ortho | 3D 正交投影摄像机的示例代码 |
| Demo5TrkCam | 轨道摄像机（固定路径上的摄像机）的示例代码 |
| Demo5RTS Cam | RTS 风格游戏中摄像机导航的示例代码 |
| Demo5MultiCams | 在单个设备屏幕上实现多个摄像机视口的示例代码 |

表 5.1 – 本章使用的示例项目

## 摄像机 – 玩家如何看到游戏世界

对于初次接触 3D 游戏开发的人来说，第一个必要步骤是决定玩家将如何在屏幕上查看游戏世界。想象一下电影院里的观众：电影使用各种电影技巧，例如改变摄像机角度和距离，来讲述它的故事。

同样，设计游戏中场景的呈现方式就像导演电影。在 3D 游戏开发中，游戏设计师充当电影导演，编排不同的视角来塑造玩家的体验。在较大的开发团队中，专门的视觉导演通常会使用分镜脚本来设计每个场景的摄像机角度，创造所需的视觉叙事。以下是战斗序列的分镜脚本示例。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_167_0.png)

### 图 5.1 - 游戏内 Boss 战事件的典型视频游戏分镜脚本

一些 3D 游戏使用单一固定视角。例如，许多流行的 FPS 游戏完全从玩家的视角进行，因为这非常适合专注于瞄准和目标锁定。

其他 3D 游戏利用多种视角来丰富以故事为驱动的游戏玩法。在 _尼尔：机械纪元_（首次发布于 2017 年）中，玩家在驾驶机甲时体验电影般的视角，在近距离第三人称视角下进行剑术战斗，甚至在黑客微型游戏中使用俯瞰视角。每种视角都提供独特的体验，并增强游戏的各种游戏机制。

## 视频游戏中摄像机的常见用途

在许多 2D 和 3D 游戏中，有几种常见的摄像机视角类型：

### 第一人称摄像机

第一人称摄像机视角模拟玩家从角色眼睛的视角，创造身临其境的体验，非常适合 FPS 游戏和模拟游戏。著名作品，如《使命召唤》（首次发布于 2003 年）、《光环》（首次发布于 2001 年）和《半条命》（首次发布于 1998 年），使用这种视角来增强真实感并支持精确瞄准。它会随玩家的动作动态旋转和移动，确保逼真且引人入胜的游戏体验。

Demo5FPC 项目实现了第一人称视角摄像机，如图 5.2 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_168_0.png)

### 图 5.2 - Knight 内置的第一人称视角摄像机

打开并运行项目。你可以使用 WASD 键在场景中移动自己。此外，你可以使用上下箭头键或鼠标来倾斜和旋转摄像机，就像玩家倾斜和旋转他们的头部一样。

### 第三人称摄像机

第三人称摄像机将视角置于玩家后方并略高于上方，提供角色及其周围环境的广阔视角。它在动作冒险、平台和 RPG 游戏中很受欢迎——例如 *巫师 3*（2015 年）、《刺客信条》（首次发布于 2007 年）和 *神秘海域*（首次发布于 2007 年）——以增强情境意识并突出角色动画。这种摄像机通常跟随并围绕玩家旋转，以便在探索和交互期间获得最佳视角。

Demo53PV 项目实现了带有自动跟随功能的第三人称视角摄像机，如图 5.3 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_169_0.png)

打开并运行项目。你可以使用 WASD 键控制玩家角色并观察摄像机如何平滑地跟随玩家。你也可以按住鼠标右键的同时使用鼠标旋转跟随角度，从不同视角查看角色。

### 俯瞰摄像机

俯瞰摄像机提供游戏世界的鸟瞰视角，允许玩家同时监控和控制多个单位和结构。这种固定的高角度视角对于即时战略（RTS）游戏、模拟游戏和多人 RPG 游戏中的战略游戏至关重要，如 *星际争霸* 和 *帝国时代* 等游戏所示。它提供战场的全面概览，使大规模行动的有效管理和精确控制成为可能。

Demo5RTS Cam 项目实现了专为即时战略游戏设计的俯瞰摄像机系统，如图 5.4 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_170_0.png)

### 图 5.4 - 带有可选择战斗单位的俯瞰摄像机

打开并运行项目。你可以使用鼠标左键选择和取消选择任何战斗单位（显示为标记有团队名称和属性的红色立方体）。你也可以按住鼠标右键旋转摄像机，并使用箭头键在场景中移动摄像机。

### 轨道摄像机

轨道摄像机遵循预定路径，沿着固定的“轨道”引导玩家的视角，以增强电影序列并关注关键游戏时刻。通常用于轨道射击游戏、赛车游戏和类似作品，这种摄像机与玩家一起移动或围绕玩家移动，限制控制以确保受控的视角。其主要目的是精确引导注意力，如 *星际火狐 64*（1997 年）和 *神秘海域* 等游戏所示，它增强了动作场景的电影张力。

Demo5TrkCam 项目演示了如何使用路点控制沿预定路径的摄像机移动，同时保持玩家角色在视野中，如图 5.5 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_171_0.png)

### 图 5.5 - 沿预定路径移动的轨道摄像机

打开并运行项目。摄像机在每个路点（场景中显示为红色方框）处停止，允许游戏设置挑战或触发叙事事件。

### 飞行穿越摄像机

飞行穿越摄像机允许在游戏世界中无限制移动，模拟自由漂浮的视角。它通常用于关卡编辑器和沙盒游戏（例如 *我的世界* 的观察者模式），允许用户详细导航和检查环境。其主要优势是它不绑定到任何特定角色，因此可以自由移动和旋转，使其非常适合探索、调试和精确场景调整。

## 其他变体

除了前几个小节中提到的所有流行摄像机系统之外，还有讨论过的摄像机系统的几种变体。让我们在这里看看它们：

- 电影摄像机：摄像机角度和运动经过精心编写，以关注关键事件或角色，创造电影感以增强沉浸感和叙事。
  - 用途：游戏内过场动画和叙事序列 – 你可以通过精心编写轨道、俯瞰、第一人称或第三人称视角，将它们组合成一个连贯的序列。
  - 目的：旨在模拟现实世界中的电影摄影，它可能使用预定义的路径、角度和缩放来增强叙事体验。
- 环绕摄像机：玩家可以控制摄像机的角度和距离，以从多个视角查看对象或角色。
  - 用途：具有详细角色或对象交互的游戏（例如 *模拟人生*；首次发布于 2000 年），或需要仔细检查对象或环境的游戏。
  - 目的：摄像机围绕固定点（通常是玩家角色或感兴趣的对象）环绕。它对于创建场景的动态视图很有用。
- 超肩摄像机：这是一种类似第一人称视角的特殊摄像机，但通常用于改善瞄准或战斗聚焦，同时仍在屏幕上显示部分角色。
  - 用途：战术射击游戏和以叙事为驱动的游戏（例如 *生化危机 4*；2005 年重新发布）。
  - 目的：第三人称摄像机的一种变体，摄像机位于玩家肩膀正后方并略高于上方。这种摄像机提供了对角色周围环境更亲密、更详细的视图。





- 固定摄像机：这种类型的摄像机让开发者对玩家看到的内容有更多控制权，通过限制玩家对环境的视野来营造紧张、神秘或惊喜的感觉。

- 用途：早期生存恐怖游戏（例如《寂静岭》，首次发布于1999年）、益智游戏或平台游戏。

- 目的：摄像机放置在固定位置，玩家的移动会根据其移动位置触发摄像机切换。

- VR摄像机（用于虚拟现实）：摄像机视图会根据玩家的头部位置和方向实时更新，需要精确的跟踪和渲染以避免晕动症并保持沉浸感。

- 用途：虚拟现实游戏和体验（例如《节奏光剑》，发布于2019年）。

- 目的：摄像机模拟玩家在3D空间中的头部移动，从而实现完全沉浸式的VR体验。

介绍了3D游戏中常用的各种摄像机后，我们现在将深入探讨如何定义和实现摄像机。

## 定义用于渲染场景的摄像机

在开始为我们的游戏实现任何摄像机系统之前，我们应该了解摄像机系统的工作原理和数学知识。

## 摄像机系统的基本属性

摄像机可以放置、移动、旋转和缩放，以控制玩家对游戏场景的视图。不同类型的3D摄像机服务于不同目的，并根据游戏的玩法风格或特定需求进行实现。

然而，以下基本摄像机属性在视频游戏编程中几乎任何类型的摄像机系统实现中都是通用的：

- 位置和方向：摄像机的位置和方向（旋转）定义了玩家正在看向哪里。有时，会使用“look-at”方向一词来表示摄像机的方向。

- 视野（FOV）：这控制了玩家一次能看到的游戏世界范围，模拟周边视觉。它对于平衡游戏沉浸感和性能很重要。图5.6比较了不同FOV角度下的相同视图。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_174_0.png)

- 宽高比是视区宽度与高度的比率，通常表示为宽度：高度。在3D图形中，宽高比定义了摄像机视图的比例，并影响游戏场景如何投影到屏幕上。它对于确保物体不会显得拉伸或压缩至关重要。

- 缩放：可以放大和缩小，调整摄像机与目标的距离（通常用于策略游戏或FPS游戏中的狙击模式）。图5.7显示了同一摄像机的不同缩放级别：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_174_1.png)

- 裁剪：摄像机通常使用近裁剪平面和远裁剪平面来确定什么可见、什么不可见。裁剪平面之外的任何内容都不会被渲染。图5.8显示了近平面和远平面如何定义深度的可见范围：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_175_0.png)

在了解与摄像机相关的基本属性后，在下一节中，我们将深入探讨摄像机如何将3D世界投影到2D平面上。

## 将3D世界投影到2D屏幕上

3D图形中的摄像机投影是将3D坐标转换为2D坐标的过程，以便它们可以在平面屏幕上显示。这种转换模拟了摄像机看到3D世界的方式，对于创建场景的逼真或视觉近似视图至关重要。

在Knight中，将3D世界投影到2D屏幕上涉及两个主要的数学变换，它们将对象坐标转换为像素坐标，如我们在后续段落中将看到的。

变换的第一步涉及模型-视图矩阵，它从摄像机的角度定位和定向整个场景。模型-视图矩阵是以下内容的组合：

- **模型矩阵：** 这将对象从其局部坐标空间转换到世界坐标空间。它包括场景中每个对象的平移、旋转和缩放变换。当Knight应用类的Update()函数被调用时会执行此过程。它将调用_Scene对象的Update()函数来遍历整个场景层次结构。Knight会为你处理此计算。

- **视图矩阵：** 这将世界坐标转换为摄像机的坐标空间。此矩阵基于摄像机的位置、目标和上向量创建。Knight内部调用raylib的BeginCamera3D()来根据摄像机的位置和方向构建视图矩阵，因此你不需要手动创建视图矩阵。

变换的第二步延续上一步的结果。使用投影矩阵将摄像机空间坐标映射到裁剪空间，应用透视投影或正交投影。

在3D图形和视频游戏开发中，透视投影和正交（orthographic）投影是用于将3D对象投影到2D屏幕上的两种常见技术。两种方法具有不同的特征，并根据所需的视觉效果在不同场景中使用。

### 透视投影

透视投影模拟了人眼感知世界的方式，即物体离摄像机越远，看起来越小。这种投影引入了深度，创造出逼真的比例和距离感。图5.2和图5.4是第一人称视图和第三人称视图中透视投影的良好示例。

在透视投影中，3D空间中的每个点都根据其距离摄像机的距离进行缩放。物体越远，缩放越小，从而产生消失点效果。

透视投影可以用一个矩阵表示，该矩阵包括FOV、宽高比以及近裁剪平面和远裁剪平面，以定义3D世界中有多少部分在屏幕上可见：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_176_0.png)

有时，我们可能不希望距离摄像机不同距离的物体显示出不同的缩放比例。在这种情况下，我们使用正交投影。

### 正交投影

正交投影消除了距离对物体大小的影响，这意味着所有物体无论距离摄像机多远，看起来大小都相同。这种投影通常用于CAD、建筑可视化以及某些类型的游戏，例如2D平台游戏或等轴测视图。

在正交投影中，每个点都根据其坐标映射到屏幕上，没有任何距离缩放。

正交投影矩阵定义了一个视图盒（一个长方体），只有盒内的物体才可见：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_177_0.png)

*图5.9 - 正交投影不会产生任何缩放效果*

在正交投影中，每个点都根据其坐标映射到屏幕上，没有任何距离缩放。

正交投影矩阵定义了一个视图盒（一个长方体），只有盒内的物体才可见：

```
\begin{bmatrix} \frac{2}{right - left} & 0 & 0 & -\frac{right + left}{right - left} \\ 0 & \frac{2}{top - bottom} & 0 & -\frac{top + bottom}{top - bottom} \\ 0 & 0 & -\frac{2}{far - near} & -\frac{far + near}{far - near} \\ 0 & 0 & 0 & 1 \end{bmatrix}
```

要快速了解这两种投影之间的区别，请参阅此表格：

| | 透视投影 | 正交投影 |
|---|---|---|
| 深度感知 | 物体越远看起来越小。 | 物体无论距离多远，大小都保持不变。 |
| 近远透视 | 是，近处的物体看起来更大。 | 否，物体保持其实际大小。 |
| 真实感 | 提供逼真的深度和比例感。 | 提供平坦、一致的视图，适用于2D和技术视图。 |
| 应用 | 第一人称/第三人称游戏、3D模拟、逼真的3D环境。 | 2D游戏、等轴测视图、UI元素、技术图纸。 |
| 平行线 | 平行线汇聚于消失点。 | 平行线保持平行。 |
| 投影矩阵 | 需要视野、宽高比以及近平面和远平面。 | 需要边界（左、右、上、下、近、远）。 |

表5.2 – 透视投影与正交投影对比

在下一节中，我们将把数学应用到实际代码中来编写我们的摄像机行为。

## 使用内置摄像机系统

是时候看到各种摄像机的实际效果了。Knight附带了几个方便且可直接使用的摄像机实现。我们将首先介绍内置的第一人称视图摄像机和正交视图摄像机。然后我们将进一步创建对内置摄像机的自定义控制。

### 使用第一人称视图摄像机

演示项目Demo5FPC演示了如何使用Knight内置的第一人称视图摄像机。

使用Knight创建第一人称视图摄像机很简单：

```
FPSCamera = _Scene->CreateSceneObject<PerspectiveCamera>("Camera");
FPSCamera->SetPosition(Vector3(0.0f, 2.0f, 4.0f));
FPSCamera->SetLookAtPosition(Vector3{ 0.0f, 2.0f, 0.0f });
FPSCamera->SetFovY(60.0f);
FPSCamera->CameraMode = CAMERA_FIRST_PERSON;
```





大部分设置代码与通常情况相同。但是，当我们将 CameraMode 设置为 CAMERA_FIRST_PERSON 并将其添加到场景中时，Knight 将激活第一人称模式并启用第一人称模式的输入控制。

第一人称模式将启用在场景中移动摄像机的控制。你可以使用 WASD 移动摄像机位置，或使用方向键/鼠标让摄像机环顾四周。

Knight 在 PerspectiveCamera 的基类中自动调用 raylib 的 UpdateCamera() API。只要你在 _Scene 对象中创建并添加一个 PerspectiveCamera 对象，就无需在 Knight 应用程序中调用 UpdateCamera()。

## 使用正交摄像机

Demo5Ortho 演示项目展示了如何使用 Knight 内置的正交摄像机来显示场景：

```
OrthogonalCamera* OrthCam = NULL;
OrthCam = _Scene->CreateSceneObject<OrthogonalCamera>("Orthogonal Camera");
OrthCam->SetUp(Vector3{ 0.0f, 15.0f, 15.0f }, Vector3{ 0.0f, 0.0f, 0.0f },
20.0f);
```

这次，我们使用内置的 OrthogonalCamera 类而不是 PerspectiveCamera 类来创建正交摄像机。

Setup() 函数允许你指定摄像机的初始位置、它所看向的目标位置以及缩放因子。

正交摄像机启用鼠标滚轮输入来调整摄像机的缩放因子，同时在按住右键的情况下通过鼠标移动来改变视角。如果你尝试调整视角，你会发现场景中的物体不会像透视摄像机那样发生畸变。

鼠标和键盘输入在 OrthogonalCamera 类的 Update() 函数中处理：

```
bool OrthogonalCamera::Update(float ElapsedSeconds){
//...
// Zoom control with mouse wheel
cameraZoom -= GetMouseWheelMove() * 0.5f;
if (cameraZoom < 2.0f) cameraZoom = 2.0f; // Minimum zoom
if (cameraZoom > 50.0f) cameraZoom = 50.0f; // Maximum zoom
Camera.fovy = cameraZoom;
```

这部分代码通过读取鼠标滚轮的移动来实现缩放功能。它还对缩放值进行最小和最大限制检查。这使得缩放因子保持在合理范围内：

```
// Calculate the camera's position
_Camera.position.x = _Camera.target.x -
sin(cameraHorizontalAngleShift) * cameraZoom;
_Camera.position.z = _Camera.target.z -
cos(cameraHorizontalAngleShift) * cameraZoom;
_Camera.position.y = cameraZoom + cameraVerticalOffset;
// Panning with arrow keys
if (IsKeyDown(KEY_UP)) _Camera.target.z -= panSpeed;
if (IsKeyDown(KEY_DOWN)) _Camera.target.z += panSpeed;
if (IsKeyDown(KEY_LEFT)) _Camera.target.x -= panSpeed;
if (IsKeyDown(KEY_RIGHT)) _Camera.target.x += panSpeed;
```

代码的其余部分通过读取鼠标移动值来处理摄像机的倾斜和旋转。因此，玩家可以旋转和倾斜摄像机。这部分代码更新 cameraVerticalOffset（用于倾斜角度变化量）和 cameraHorizontalAngleShift（用于水平旋转变化量）。结果将用于计算新的摄像机位置。

## 重写内置摄像机的默认控制

Knight 在设计时就考虑了易用性，因此我们提供了一组默认的摄像机控制。但是，如果你只想使用摄像机，而不想使用输入控制，该怎么办？为此，你需要从内置摄像机类继承，并重写父摄像机类的 Update() 函数。我们将在下一个摄像机示例中演示如何实现这一点。

你也可以使用同样的方法为游戏的自定义需求创建自己的摄像机类。在接下来的几个部分中，我们将探讨如何编写具有自定义行为的摄像机系统，该系统仍能与 Knight 的整个场景层次结构良好协作。

## 构建第三人称跟随摄像机

是时候迈出步伐，尝试为我们的游戏实现自己的摄像机系统了。Knight 本身内置了对第三人称摄像机的支持。然而，它非常基础，与你在许多游戏中见过的通常第三人称摄像机相去甚远。

让我们构建一个支持以下行为的新第三人称视图摄像机：

- 它跟随在主角色后面（或 Knight 中任何指定的 SceneActor）。
- 当主角色移动时，它会自动跟随主角色的移动和朝向变化。
- 玩家可以水平和垂直控制摄像机角度。
- 玩家可以缩放摄像机与被跟随 SceneActor 之间的距离。

Knight 中的所有摄像机类型，例如 PerspectiveCamera 和 OrthogonalCamera，都继承自基类 SceneCamera。该类封装了底层 raylib 渲染器提供的 Camera3D 类。

SceneCamera 构造函数初始化摄像机的一些基本属性，并且如果 IsMainCamera 参数设置为 true（默认值），则将其分配为游戏场景的“主摄像机”。

在第 2 章的许多示例项目中，我们创建一个摄像机并将其添加为 _Scene 的子 SceneObject。这种设置允许在调用 _Scene 的 Update() 函数时自动调用摄像机的 Update() 函数。

正如我们在 OrthogonalCamera 类中观察到的那样，该类处理玩家输入以更新摄像机的位置和旋转，我们也将创建一个新的 FollowUpCamera 类。该类继承自 SceneCamera 并重写 Update() 函数以包含自定义输入处理。类声明可在 Demo5MultiCams 示例项目的 FollowUpCamera.h 中找到：

```
class FollowUpCamera : public SceneCamera {
public:
    FollowUpCamera(Scene* Scene, const char* Name = nullptr, bool
    IsMainCamera = true);
    virtual ~FollowUpCamera();
    void SetUp(SceneActor* pTarget, float fovY, float defaultDistance, int
    projType);
    bool Update(float ElapsedSeconds) override;
    //target Actor to follow up
    SceneActor *TargetActor = NULL;
    // control the camera's distance from the player
    float cameraDistance = 5.0f;
private:
    float mCameraHorizontalAngleShift = 0.0f;
    float mCameraVerticalOffset = 0.0f;
};
```

此摄像机将始终跟随特定的目标 SceneActor（通常是代表游戏主玩家角色的那个）。

cameraDistance 成员变量用于指定摄像机距离目标 SceneActor 有多远。

mCameraHorizontalAngleShift 和 mCameraVerticalOffset 仅用于摄像机倾斜和旋转计算；它们不打算在类外部访问，因此被声明为私有变量。

最重要的是重写的 Update() 函数。该函数的第一部分是计算来自鼠标滚轮移动的距离变化：

```
bool FollowUpCamera::Update(float ElapsedSeconds) {
    if (!IsActive)return false;
    // Adjust camera distance with mouse wheel
    if (processMouseInput)
        cameraDistance -= GetMouseWheelMove();
    if (cameraDistance < 2.0f) cameraDistance = 2.0f; // Minimum distance
    if (cameraDistance > 10.0f) cameraDistance = 10.0f; // Maximum distance
```

现在我们可以根据目标 SceneActor 的位置和旋转来计算新的摄像机位置。摄像机始终看向目标 SceneActor 的位置：

```
//Calculate the camera's position
_Camera.position.x = TargetActor->Position.x -
sin(mCameraHorizontalAngleShift + DegreesToRadians(TargetActor->Rotation.y)) * horizontalDistance;
_Camera.position.z = TargetActor->Position.z -
cos(mCameraHorizontalAngleShift + DegreesToRadians(TargetActor->Rotation.y)) * horizontalDistance;
_Camera.position.y = TargetActor->Position.y + 2.0f +
mCameraVerticalOffset; // Keep camera above the player
_Camera.target = TargetActor->Position; // Always focus on the player
```

代码的最后一部分根据自上一帧以来的鼠标移动变化来更新 mCameraHorizontalAngleShift 和 mCameraVerticalOffset：

```
//Rotate the camera when right mouse button is held
if (IsMouseButtonDown(MOUSE_BUTTON_RIGHT)) {
 mCameraHorizontalAngleShift += GetMouseDelta().x * 0.01f;
 mCameraVerticalOffset += GetMouseDelta().y * 0.01f;
}
return true;
}
```

现在让我们回到主应用程序类 Demo53PV。在应用程序的 Update() 函数中，我们将根据玩家输入更新 SceneActor 的位置和旋转。此更改还将使 FollowUpCamera 计算摄像机的新位置和视图方向。

当你使用 WASD 键移动主角色时，第三人称视图摄像机将跟随目标 SceneActor。同时，玩家可以使用鼠标调整跟随距离和角度。

## 构建轨道摄像机系统

现在我们想创建另一种类型的摄像机。与允许玩家控制摄像机移动不同，轨道摄像机（也称为路点摄像机）会沿着预定义路径移动，同时保持玩家角色对焦。





这种类型的摄像机通常用于赛车游戏、3D 横向卷轴游戏和平台游戏。

DemoStrkCam 项目实现了轨道摄像机。我们将创建一个新的 WaypointsCamera 来继承 SceneCamera 基类：

```
class WaypointsCamera : public SceneCamera {
public:
WaypointsCamera(Scene* Scene, const char* Name = nullptr, bool IsMainCamera = true);
virtual ~WaypointsCamera();
void SetUp(SceneActor* pTarget, float fovY, int projType);
bool Update(float ElapsedSeconds) override;
bool Draw() override;
//target SceneActor to follow up
SceneActor* TargetActor = NULL;
int currentWaypoint = 0; // Current waypoint index
float moveSpeed = 1.0f; // Speed of movement
float waypointWaitTimer = 0.0f; // Timer to handle waiting at each waypoint
private:
// Define a set of waypoints for the camera to move along
std::vector<Waypoint> waypoints = {
{{ 0.0f, 4.0f, -10.0f }, 3.0f},
{{ ... } // all the way points
{{ -5.0f, 3.0f, 5.0f }, 3.0f}
};
}
```

与第三人称视角摄像机类似，这种航点摄像机具有以下特性：

- 它沿着由航点位置定义的路径移动
- 每个航点可以指定停留时长，之后摄像机将继续移动到下一个航点

最重要的部分仍然是重写的 Update() 函数：

```
bool WaypointsCamera::Update(float ElapsedSeconds)
{
if (!IsActive) return false;
```

第一部分是检查我们是否当前正在某个航点停留，并等待延迟时间结束后移动到下一个航点：

```
// Check if we need to wait at the current waypoint
if (waypointWaitTimer > 0.0f) {
    waypointWaitTimer -= GetFrameTime();
} else {
```

如果我们当前正沿着路径移动，需要从当前位置和方向计算到下一个航点的方向和距离。

```
// Calculate direction/distance to the next waypoint
Vector3 direction = Vector3Subtract(waypoints[currentWaypoint].position, _Camera.position);
float distance = Vector3Length(direction);
// If we're close enough, move to the next one
```

如果摄像机非常接近下一个航点，它应该前进到下一个航点。如果到达最后一个航点，它应该简单地移回第一个航点。但是，如果最后一个航点与第一个航点相距较远，这可能会产生抖动效果：

```
if (distance < 0.1f) {
    currentWaypoint = (currentWaypoint + 1) % waypoints.size();
    waypointWaitTimer = waypoints[currentWaypoint].waitTime;
} else {
```

或者，我们需要根据摄像机当前位置相对于目标玩家角色位置来计算摄像机方向。摄像机位置也应根据帧时间更新：

```
// Normalize direction and move the camera
direction = Vector3Scale(Vector3Normalize(direction), moveSpeed *
GetFrameTime());
_Camera.position = Vector3Add(_Camera.position, direction);
}
// Update camera target to follow the moving cube
_Camera.target = Vector3Lerp(_Camera.target, TargetActor->Position,
0.1f);
}
return true;
}
```

目前，我们只是将航点存储为 Waypoint 结构体的数组：

```
struct Waypoint {
    Vector3 position;
    float waittime; // Optional wait time at the waypoint
};
```

在下一节中，我们将学习如何构建顶部视图摄像机。

## 为 RTS 构建顶部视图摄像机

在本节中，我们将构建一个顶部视图摄像机系统，这种系统常用于即时战略和多人游戏，其中摄像机需要提供游戏地形的广阔视图并跟踪多个角色或单位的移动。这种类型的摄像机与第三人称视角摄像机相比有不同的要求：

- 摄像机可以前进/后退并向左/向右平移
- 它可以放大以聚焦地图的特定区域，或缩小以查看整个地图的更广阔视图
- 摄像机可以倾斜和旋转，允许玩家从不同角度查看地图

以下是 DemoSRTS cam 项目中 TopDownCamera.h 中新创建的 TopDownCamera 摄像机类：

```
class TopDownCamera : public SceneCamera {
public:
    TopDownCamera(Scene* Scene, const char* Name = nullptr, bool IsMainCamera = true);
    virtual ~TopDownCamera();
    void Setup(Vector3 pos, Vector3 target, float fovY, int projType);
    bool Update(float ElapsedSeconds) override;
    float cameraZoom = 15.0f; // Initial camera distance
    float cameraPanSpeed = 0.1f; // Camera panning speed
    float zoomSpeed = 1.0f; // Zoom speed
private:
    float mCameraHorizontalAngleShift = 0.0f;
    float mCameraVerticalOffset = 0.0f;
};
```

让我们看看我们的 Update() 函数是如何处理的。第一部分也处理摄像机缩放因子：

```
bool TopDownCamera::Update(float ElapsedSeconds) {
    if (!IsActive) return false;

    // Zoom control with mouse wheel
    cameraZoom -= GetMouseWheelMove() * zoomSpeed;
    if (cameraZoom < 5.0f) cameraZoom = 5.0f;
    if (cameraZoom > 25.0f) cameraZoom = 25.0f;
}
```

第二部分是计算摄像机位置和旋转：

```
//Calculate the camera's position
_Camera.position.x = _Camera.target.x -
    sin(mCameraHorizontalAngleShift) * cameraZoom;
_Camera.position.z = _Camera.target.z -
    cos(mCameraHorizontalAngleShift) * cameraZoom;
_Camera.position.y = cameraZoom + mCameraVerticalOffset ;
```

最后一部分处理摄像机移动和旋转的键盘和鼠标输入：

```
// Pan camera with arrow keys
if (IsKeyDown(KEY_UP)) _Camera.target.z -= cameraPanSpeed;
if (IsKeyDown(KEY_DOWN)) _Camera.target.z += cameraPanSpeed;
if (IsKeyDown(KEY_LEFT)) _Camera.target.x -= cameraPanSpeed;
if (IsKeyDown(KEY_RIGHT)) _Camera.target.x += cameraPanSpeed;

// Rotate the camera around the player when right mouse button is held
if (IsMouseButtonDown(MOUSE_BUTTON_RIGHT)) {
    mCameraHorizontalAngleShift += GetMouseDelta().x * 0.01f;
    mCameraVerticalOffset += GetMouseDelta().y * 0.01f;
}

return true;
}
```

使用顶部视图摄像机的游戏通常需要允许玩家选择摄像机视图内可见的 SceneActor 对象。为了实现这一点，我们在主应用程序类 DemoSRTCam 的 Update() 函数中实现了对象拾取。

由于我们使用立方体来表示战斗单位，我们可以计算每个立方体的包围盒，并从摄像机发射一条假想射线，以测试玩家是否通过鼠标点击选择了任何单位：

```
void DemoSRTCam::Update(float ElapsedSeconds) {
    // Mouse picking: check if any unit is clicked
    if (IsMouseButtonPressed(MOUSE_LEFT_BUTTON)) {
        Ray ray = GetScreenToWorldRay(GetMousePosition(), *RTSCamera->GetCamera3D()));
        for (auto& unit : units) {
            // Check if the ray hits the cube
            BoundingBox box = {Vector3 { unit.position.x - 0.5f, unit.position.y - 0.5f, unit.position.z - 0.5f},Vector3 { unit.position.x + 0.5f, unit.position.y + 0.5f, unit.position.z + 0.5f}};
            // Check collision between ray and cube's bounding
            RayCollision rc = GetRayCollisionBox(ray, box);
            if (rc.hit)
                unit.selected = !unit.selected;
        }
        __super::Update(ElapsedSeconds);
    }
}
```

有时了解 3D 对象的 2D 包围盒很有用。当我们需要确定绘制每个战斗单位单位名称的 2D 坐标时，这尤其有用。Knight 自带一个方便的 API，可以从 3D 立方体计算 2D 屏幕坐标包围盒。这是在 DemoSRTCam 类（在 DemoSRTSCam.cpp 中）的 DrawGUI() 函数中完成的：

```
//draw all unit name on top edge of the 2D bounding box
for (auto& unit : units) {
    BoundingRect rect = Get2DBoundingRectOfCube(unit.position, 1.0f, *RTSCamera->GetCamera3D()));
    unit.LabelPos.x = rect.min.x;
    unit.LabelPos.y = rect.min.y-20;
    DrawText(unit.Name, unit.LabelPos.x, unit.LabelPos.y, 30, YELLOW);
}
```

图 5.10 显示了如下结果：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_189_0.png)

图 5.10 – 包围矩形是从立方体计算得出的

接下来，让我们探索在下一节中渲染多个分屏摄像机。

## 渲染多个分屏摄像机

我们已经看到了许多摄像机实现。但是，如果在一个屏幕上组合多个视图呢？有些游戏使用分屏，而其他游戏则混合透视——例如，用于环境的第三人称主视图与用于瞄准的画中画第一人称视图配对，或者带有顶部视图地图的 FPS 与主第一人称视图并存。

那么我们如何在 Knight 中实现这一点呢？在探讨这一点之前，重要的是要了解这种设置带来了几个直接的挑战：

- Knight 自带一个易于使用的摄像机系统，但它只是直接渲染到主显示屏幕上。如果你尝试渲染两个摄像机，第一个摄像机渲染的内容将始终被第二个摄像机渲染的内容覆盖。
- raylib 中的内置摄像机模式带有默认的鼠标和键盘支持，这对于编写示例代码很方便。但是，为不同玩家使用两个第一人称摄像机会导致输入冲突，因为两者都接收相同的控制。





在实现多摄像头功能之前，我们必须解决 Knight 中的两个关键问题。虽然 Knight 是一个用于 C++ 的简单、便捷的框架，具有基本功能，但它缺乏一些高级功能。幸运的是，它也允许开发者扩展其功能。在以下部分中，我们将解决这些挑战。

## 自定义渲染操作

Knight 的设计目标是简单易用，因此 Knight 游戏应用程序类包含一个默认的 _Scene 对象，允许开发者将其他对象添加为 SceneActor，并默认处理基本输入处理和渲染。此设置适用于使用单个摄像头和少量 3D SceneActor 快速显示场景。

但是，如果我们想要执行更复杂的渲染任务——例如使用多个摄像头从不同视角渲染同一个游戏场景——这个基本设置就太有限了。

幸运的是，Knight 提供了灵活性，允许自定义渲染过程的处理。让我们看看 Knight 如何管理游戏的渲染循环（在 Knight 项目中的 Knight.cpp 内）：

```
void Knight::GameLoop(){
    Vector2 v;
    while (!WindowShouldClose() && (!_shouldExitGameLoop)){
    //...
    BeginDrawing(); //prepare for rendering tasks
    ClearBackground(DARKGRAY);
    DrawOffscreen();
    SceneCamera*cameraActor=_Scene->GetMainCameraActor();
    if (cameraActor){
    BeginMode3D(cameraActor->Camera);
    DrawFrame();
    EndMode3D();
    }
    else
    DrawFrame();
    DrawGUI(); //draw 2D and UI
    //...
    EndDrawing(); //finish all rendering tasks
    }
    EndGame();
}
```

在每一帧中，在所有 SceneObject 上调用 Update() 函数后，实际渲染任务从 BeginDrawing() 开始，以 EndDrawing() 结束。这两个函数内的代码执行核心渲染任务。

Knight 首先调用 DrawOffscreen() 虚函数。此函数旨在处理 _Scene 渲染到屏幕帧缓冲区之前的任何预渲染设置和任务。你可以重写此函数，以确保它在 DrawFrame() 被调用之前运行。我们将在下一节中使用此功能。

在调用 DrawOffscreen() 之后，Knight 尝试获取 _Scene 对象中的主摄像头。在之前的示例中，我们是这样创建摄像头的：

```
_Scene->CreateSceneObject<PerspectiveCamera>("Camera")
```

这一行不仅创建摄像头，还将其指定为 _Scene 对象内部的“主摄像头”。一旦从 _Scene 中获取摄像头，Knight 就会遵循默认的单摄像头设置并在 DrawFrame() 中渲染游戏场景。这是我们之前带有 3D 对象的示例中的典型执行路径，其中 BeginMode3D() 和 EndMode3D() 是自动处理的。

但是，如果我们不向 _Scene 对象添加摄像头，Knight 假设我们希望手动处理所有渲染操作，因此它会直接调用 DrawFrame()，而不使用 BeginMode3D() 和 EndMode3D() 设置场景摄像头。在这种情况下，你需要自己管理所有渲染任务。

这种灵活性正是我们支持多摄像头渲染所需要的。如果 Knight 在 _Scene 中找不到摄像头，它会将每帧渲染完全交给我们。因此，我们将创建两个摄像头，但不会将它们添加到 _Scene；相反，我们将自己管理它们的渲染。Demo5MultiCams 项目演示了如何使用 Knight 支持多摄像头渲染。

## 使用 RenderTexture

让我们先从渲染多个摄像头而不让它们的输出互相覆盖开始。

到目前为止，我们一直将摄像头的视图直接渲染到整个显示屏幕上。如第 4 章开头所讨论的，屏幕本质上充当显示渲染结果的帧缓冲区。

现代图形硬件允许我们创建额外的屏幕外帧缓冲区，并将内容渲染到其中，而不是直接渲染到屏幕帧缓冲区。这些屏幕外缓冲区稍后可以用作纹理。

在现代图形 API 中，这种类型的纹理通常被称为 RenderTexture。它可以充当目标帧缓冲区，并可以像任何常规纹理一样用于显示，或在游戏场景中作为环境或 3D 模型的一部分使用。

那么这在 Knight 中是如何工作的呢？如果我们想要一个带有两种不同类型摄像头的分屏视图，每个摄像头都观察同一个游戏场景，我们需要为每个摄像头创建一个单独的 RenderTexture。然后我们可以将游戏场景分别渲染到这两个 RenderTexture 中，最后一步是使用 DrawTexture() 将两个纹理都显示在主屏幕上。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_192_0.png)

图 5.11 - 将两个渲染纹理合并为分屏渲染

Demo5MultiCams 项目演示了如何在 Knight 中使用 RenderTexture。它为第三人称跟随摄像头创建了一个 RenderTexture，并为俯瞰摄像头创建了另一个 RenderTexture。让我们将必要的对象添加到 Demo5MultiCams 类中（在 Demo5MultiCams.h 内）：

```
FollowUpCamera* pChaseCamera = nullptr;
TopDownCamera* pTopDownCamera = nullptr;
Rectangle splitScreenRect = { 0 };
RenderTexture ChaseCamRT = { 0 };
RenderTexture TopDownCamRT = { 0 };
```

我们在 Demo5MultiCams.cpp 的 Start() 函数中创建和初始化摄像头和 RenderTexture：

```
// Create camera for both render targets
pChaseCamera = new FollowUpCamera(_Scene, "Chase", false);
pTopDownCamera = new TopDownCamera(_Scene, "Map", false);
Actor = _Scene->CreateSceneObject<SceneActor>("Player");
//...
// Setup player 1 camera and screen
pChaseCamera->SetUp(Actor, 45.0f, 5.0f, CAMERA_PERSPECTIVE);
pChaseCamera->processMouseInput = false;
pTopDownCamera->SetUp(Vector3{ -3.0f, 3.0f, 0 }, Actor->Position, 45.0f, CAMERA_PERSPECTIVE);
ChaseCamRT=LoadRenderTexture(960, SCREEN_HEIGHT);
TopDownCamRT = LoadRenderTexture(960, SCREEN_HEIGHT);
```

你可能会注意到，这次我们只是创建了两个摄像头，但不像你在其他示例中看到的那样将它们添加到 _Scene。正如我们在上一节中解释的，我们希望自己处理整个渲染任务，因此不会将它们添加到 _Scene 对象中。

我们还创建一个 SceneActor 来代表我们的主玩家角色，并像往常一样将其添加到 _Scene 中。两个摄像头都将聚焦于这个玩家 SceneActor，但从不同的视角进行渲染。

在开始任何渲染操作之前，由于我们没有将两个摄像头添加到 _Scene，这意味着当 Knight 在主游戏应用程序类 Demo5MultiCams 中调用 Update() 函数时，它们的 Update() 函数不会被调用。我们需要在每一帧中手动调用每个摄像头的 Update()：

```
void Demo5MultiCams::Update(float ElapsedSeconds){
    //handle input to control player move
    ////
    //manually call Update() of both cameras
    pChaseCamera->Update(ElapsedSeconds);
    pTopDownCamera->SetLookAtPosition(Actor->Position);
    pTopDownCamera->Update(ElapsedSeconds);
    __super::Update(ElapsedSeconds);
}
```

在 Demo5MultiCams 类的 Update() 函数中，我们现在还将为 pChaseCamera 和 pTopDownCamera 调用 Update() 函数。由于俯瞰摄像头不会像第三人称摄像头那样自动跟随目标玩家 SceneActor，我们需要在每一帧中将最新的“观察位置”设置到 pTopDownCamera。

现在我们准备好为两个摄像头执行屏幕外渲染了。我们将在 DrawOffscreen() 函数的重写中渲染两个摄像头：

```
void Demo5MultiCams::DrawOffscreen(){
    // Draw Player1 view to the render texture
    BeginTextureMode(ChaseCamRT);
    ClearBackground(DARKBLUE);
    BeginMode3D(*pChaseCamera->GetCamera3D());
    DrawGameWorld();
    ////
    EndMode3D();
    EndTextureMode();
    // Draw Player2 view to the render texture
    BeginTextureMode(TopDownCamRT);
    ClearBackground(DARKPURPLE);
    BeginMode3D(*pTopDownCamera->GetCamera3D());
    DrawGameWorld();
    ////
    EndMode3D();
    EndTextureMode();
}
```

BeginTextureMode() 函数会使指定的 RenderTexture 准备就绪。在此调用后的任何渲染操作都会将结果渲染到 RenderTexture 中，而不是屏幕。EndTextureMode() 会刷新正在进行的渲染任务，并使 RenderTexture 准备好作为常规纹理使用。

现在你可以将纹理分配给任何 3D 模型，或者直接使用方便的 DrawTexture() 函数将其绘制到屏幕上。在我们的示例中，我们只是将两个 RenderTexture 作为分屏视图绘制到屏幕上，因此这是在 DrawGUI() 中处理的，我们在其中执行所有 2D 绘制操作：

```
void Demo5MultiCams::DrawGUI(){
//...
DrawTextureRec(ChaseCamRT.texture, splitScreenRect, Vector2{ 0, 0 }, WHITE);
DrawTextureRec(TopDownCamRT.texture, splitScreenRect, Vector2{ SCREEN_WIDTH / 2.0f, 0 }, WHITE);
}
```

最后一个细节涉及摄像头输入。由于我们实现了自己的 FollowUpCamera，我们添加了一个布尔值来启用或禁用鼠标输入，确保它不会与其他摄像头的鼠标输入冲突：

```
bool FollowUpCamera::Update(float ElapsedSeconds){
if (!IsActive) return false;
// Adjust camera distance with mouse wheel
if (processMouseInput)
cameraDistance -= GetMouseWheelMove();
//... (omit code not related to mouse input
// Rotate the camera around the player
if (processMouseInput && IsMouseButtonDown(MOUSE_BUTTON_RIGHT)) {
mCameraHorizontalAngleShift += GetMouseDelta().x * 0.01f;
mCameraVerticalOffset += GetMouseDelta().y * 0.01f;
}
return true;
}
```





我们可以简单地禁用其中一个相机的鼠标输入处理，以防止两个相机都响应相同的输入。在 Demo5MultiCams 类（在 Demo5MultiCams.cpp 中）的 Start() 函数内，我们禁用追踪相机的鼠标输入处理。只有顶视相机响应鼠标输入：

```
pChaseCamera->processMouseInput = false;
```

本节到此结束。

## 摘要

在本章中，我们探讨了使用 Knight 进行 3D 游戏开发时相机系统的核心原理。本章介绍了各种类型的相机，包括第一人称、第三人称、顶视及其他类型，并概述了如何为不同的游戏视角实现和配置每种相机。

与此同时，本章还介绍了位置、朝向和视野等重要相机参数，确保你了解如何有效地操作和控制游戏的视角。

此外，本章还演示了跟随目标、平移、缩放和旋转等相机技术，为创建动态的用户可控视角提供了洞察。它还涉及高级主题，例如多相机渲染、使用渲染纹理进行分屏设置。

掌握这些概念后，你可以开发灵活的 3D 相机系统，并根据不同的游戏机制和玩家偏好进行定制。

在了解如何使用相机来呈现游戏世界后，下一步是探索如何利用 GPU 的强大性能来渲染 3D 游戏世界。我们将在下一章中深入探讨。

# 6 3D 图形渲染

本章从现代 GPU 的角度介绍了基础的 3D 图形渲染技术，并演示了如何使用着色器编程来渲染带有光照效果的对象。实时 3D 渲染是一个广泛的主题，本章将从最能反映当代图形技术的视角来探讨它，作为我们学习的基础。

现代图形硬件的发展在决定我们需要投入更多时间和精力的算法方面起着至关重要的作用。例如，我们知道一个图形场景由成千上万个三角形组成。在早期（例如 2000–2005 年），我们图形工程师花费大量精力开发算法来减少实际渲染的三角形数量，因为图形硬件性能有限。20 多年后的今天，这仍然是我们需要考虑的因素，但我们不再投入那么多精力，因为现代 GPU 可以轻松处理屏幕上要渲染的大量三角形。我们宁愿将更多精力投入到更高的渲染质量中。

本章的目标是学习如何构建典型 3D 游戏场景中出现的主要 3D 图形元素。在第 1 章中，我们介绍了如何显示 3D 模型，因此我们已经了解在屏幕上渲染玩家控制的主角的基础知识。在本章和下一章中，我们都将专注于通过改进的光照效果和更好的真实感来增强这些对象的视觉表现。

在本章中，我们将涵盖以下主题：

- 使用现代 GPU 进行编程
- 照亮世界
- 实现更好的真实感

在本章结束时，你将了解 GPU 上渲染的详细过程阶段，并知道如何编写高效的着色器程序。此外，你将能够编写自己的自定义着色器，以实现更好的光照和其他效果。

## 技术要求

本书的 GitHub 项目位于：https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms。

该仓库包含 Knight 解决方案中的演示项目（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight）：

| 项目名称 | 描述 |
| --- | --- |
| Demo6LightShader | 使用着色器实现点光源的示例代码 |
| Demo6Light | 使用默认光照着色器的示例代码 |
| Demo6NormalMap | 实现法线贴图光照的示例代码 |

表 6.1 – 本章中的示例项目

本章中的所有示例代码均使用 Knight 构建。但是，对 OpenGL 图形 API 有一些基本了解（无论是来自直接经验，还是来自使用基于它构建的其他图形库，例如 raylib）将会很有用。

### 补充阅读资源

以下是一些关于 OpenGL 的优秀在线学习资源：

- 一般信息：https://www.khronos.org/opengl/wiki/Getting_Started
- 教程相关信息：https://www.opengl-tutorial.org/
- raylib 官方网站：https://www.raylib.com/

让我们开始吧！

## 使用现代 GPU 进行编程

如果我们要讨论现代游戏图形编程与十年或二十年前的最大区别，那就是越来越依赖 GPU 来处理越来越多的渲染任务。这是通过编写直接在 GPU 上运行的代码来处理图形渲染任务来实现的。这些在 GPU 上运行以执行图形渲染任务的程序称为着色器。

着色器是一种用专门的类 C 语言（例如 GLSL、HLSL 或 SPIR-V）编写的小程序，它直接在 GPU 上运行，以定义如何处理像素、顶点或其他图形元素，从而创建光照、阴影、纹理和复杂动画等视觉效果。

在将 3D 对象投影并绘制到屏幕的过程中，一个关键部分是将对象从 3D 坐标空间转换为 2D 屏幕坐标空间。

## 了解不同的坐标空间

在第 5 章中，我们学习了如何将 3D 世界投影到 2D 屏幕的基本概念。在深入编写自己的着色器之前，理解坐标空间的基本概念至关重要。这通常是理解着色器工作原理时最令人困惑的方面，也可能是着色器代码中令人沮丧的错误的主要来源。

根据我们的经验，许多着色器错误并非由逻辑缺陷引起，而是由坐标空间的误用或误解造成的。

理解不同的坐标空间是 3D 图形操作的基础。这些坐标空间在渲染的各个阶段都会被使用，用于相对于彼此、相机和屏幕来定位和转换对象。掌握不同坐标空间之间的转换不仅能帮助你编写有效的着色器，而且在事情不如预期时也能更轻松地调试问题。

让我们深入探讨着色器编程中最常用的坐标空间。

## 模型空间

第一个是模型空间，也称为局部空间。当图形艺术家在 Blender 或 3ds Max/Maya 中在原点位置创建 3D 玩家角色并将其导出为模型文件格式时，存储顶点数据中使用的坐标位于其模型空间。

在以下示例 OBJ 格式 3D 模型文件中，所有顶点位置都在模型空间中：

```
### Blender v2.90.0 OBJ File: ''
# www.blender.org
 o BODY_Material_#24_0
v 2.545141 5.783802 -25.976692 //vertex position
v 3.235504 6.677957 -13.125248 //vertex position
...
```

现在，让我们总结模型空间的用法：

- **用途**：模型空间在应用任何变换之前，表示对象在其自身的本地上下文中。
- **示例**：玩家角色的原点可能位于两脚底之间的中心。所有其他顶点位置都相对于此原点。
- **应用的变换**：此阶段没有。当你将网格数据上传到 GPU 时，网格数据中使用的坐标通常只是其原始模型空间。

## 世界空间

世界空间是一个全局坐标系统，表示场景或游戏世界中所有对象的位置。现在，让我们将之前提到的玩家角色加载到 Knight 中，作为 SceneActor 的附加 ModelComponent，并将此 SceneActor 的 Position（或世界空间坐标）值设置为 (20,10,30)。但是，实际网格数据仍然包含与模型空间相关的原始值坐标。

让我们总结世界空间的用法：

- **用途**：它将对象从其局部（模型）空间转换为场景的共享空间。
- **示例**：汽车模型被放置在停车场中。它在停车场（场景）中的位置和朝向在世界空间中描述，汽车在停车场中的位置是相对于世界空间的原点指定的。
- **应用的变换**：在 3D 图形中，模型矩阵（定义缩放、旋转和平移的矩阵，也称为世界矩阵）将对象从模型空间移动到世界空间。





在 Knight 中，我们不会在每个 SceneActor 中存储单一的模型矩阵；相反，我们分别存储平移矩阵、旋转矩阵和缩放矩阵：

```
Matrix _MatTranslation;
Matrix _MatRotation;
Matrix _MatScale;
```

我们在 Update() 函数中计算最终矩阵，以将坐标从模型空间转换到世界空间：

```
_MatTranslation = MatrixTranslate(Position.x, Position.y, Position.z);
_MatRotation = MatrixRotateXYZ(Vector3(DEG2RAD * Rotation.x, DEG2RAD * Rotation.y, DEG2RAD * Rotation.z));
_MatScale = MatrixScale(Scale.x, Scale.y, Scale.z);
MatTransform = MatrixMultiply(MatrixMultiply(_MatScale, _MatRotation),
_MatTranslation);
```

世界空间是通过将模型空间中的原始值与此 _MatTransform 变换矩阵相乘，得到世界空间坐标 (20,10,30)。

## 视图空间（相机空间/眼睛空间）

有时，我们需要知道相机视角下的相对坐标。视图空间将相机视为 (0,0,0) 处的原点。我们使用视图矩阵来表示从世界坐标到相机空间坐标的变换。

让我们总结一下视图空间的用途：

- 用途：它将场景中的所有对象定位，仿佛它们是从相机的视角观察到的。
- 示例：汽车和停车场被变换，以便相机从其特定位置和角度观察它们。
- 应用的变换：视图矩阵通过将对象相对于相机的位置和方向进行变换，将对象从世界空间移动到视图空间。视图矩阵通常在相机处理代码中从相机的位置、观察位置（目标位置）和上向量计算得出。raylib 有一个方便的函数：

```
Matrix viewMat = MatrixLookAt(camera->position, camera->target,
camera->up);
```

## 裁剪空间

裁剪空间是一种用于可见性判定和透视投影的归一化坐标系统。这是 GPU 丢弃相机视锥体外任何内容的地方。

让我们总结一下裁剪空间的用途：

- 用途：它将 3D 场景投影到适合在屏幕上渲染的 2D 视图中。
- 示例：将汽车和停车场变换到裁剪空间后，它们就准备好光栅化为像素了。停车场的一些区域可能不再从相机视角可见，并从裁剪空间中移除。
- 应用的变换：投影矩阵将坐标从视图空间转换到裁剪空间。这涉及透视除法，将 3D 点映射到 2D 平面。

## 归一化设备坐标空间（NDC）

NDC 空间几乎与裁剪空间相同，只是坐标值的范围略有不同，所有坐标都归一化到 [-1, 1] 的范围。

让我们总结一下 NDC 空间的用途：

- 用途：它通过定义场景中哪些部分在屏幕上可见，为渲染做准备。
- 示例：x、y 或 z 值在 [-1, 1] 范围之外的对象位于可见区域之外，并被裁剪。
- 应用的变换：裁剪空间坐标除以其 w 分量（透视除法）以生成 NDC。

## 屏幕空间

此坐标系统表示实际屏幕位置，以像素为单位。

让我们总结一下屏幕空间的用途：

- 用途：它将归一化设备坐标转换为屏幕上的实际像素位置。
- 示例：NDC 坐标为 (0, 0) 的点映射到屏幕中心，而 (-1, -1) 映射到屏幕左下角。
- 应用的变换：视口变换根据屏幕分辨率将 NDC 缩放和平移为屏幕坐标。

现在，通过连接上述介绍的各种坐标空间，我们形成了一个连续的坐标系统变换链，将 3D 世界中的 3D 对象投影并渲染到 2D 屏幕上。每个变换步骤都涉及应用数学矩阵或操作：

- 从模型空间到世界空间：应用模型矩阵
- 从世界空间到视图空间：应用视图矩阵
- 从视图空间到裁剪空间：应用投影矩阵
- 从裁剪空间到 NDC：执行透视除法
- 从 NDC 到屏幕空间：应用视口变换

上述坐标空间的一系列变换作为在现代图形硬件上执行的一系列任务的一部分来执行。我们将整个系列任务称为 *图形渲染管道*。让我们在下一节中探讨它。

## 介绍 3D 图形渲染管道

在现代 3D 图形编程中，**图形渲染管道**是 GPU 遵循的一系列步骤，用于将 3D 模型和场景转换为屏幕上的 2D 图像。管道高度并行化，使 GPU 能够高效处理大量数据（顶点、纹理等）。

## 图形渲染管道的阶段

让我们看看管道中的关键阶段，从最初的 3D 模型渲染 API 到最终图像显示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_203_0.png)

图 6.1 – GPU 渲染管道阶段

首先，在图 6.1 中，你会观察到整个渲染管道过程既涉及 CPU 也涉及 GPU 侧的任务。作为软件工程师，你可能会认为调用 Knight 的 DrawFrame() 函数就足以显示 3D 游戏图形。但实际上，从你的应用程序到底层图形驱动程序，内部会发生一系列阶段，最终指示 GPU 执行实际渲染：

- **顶点流处理：** 此阶段处理 3D 模型的每个顶点。每个顶点包含位置、颜色、纹理坐标和法线等信息。
- **顶点程序：** 顶点程序（或顶点着色器）是此阶段中的一个可编程步骤，允许你对每个顶点应用变换（例如平移、旋转和缩放），并计算每顶点光照等其他属性。
- **原语装配：** 顶点处理后，它们被装配成几何原语，通常是三角形，这是 3D 模型的基本构建块。
- **光栅化：** 光栅化是将三角形转换为屏幕上 2D 片段（潜在像素）网格的过程。每个三角形映射到屏幕上的一个 2D 区域，该区域内的每个片段代表三角形上的一个采样点。此阶段包括裁剪（移除相机视图外的三角形部分）和剔除（丢弃背向相机的三角形）。
- **片段程序：** 对于光栅化生成的每个片段，GPU 运行片段程序（也称为片段着色器或像素着色器）。它确定每个像素的颜色、光照和纹理效果，执行纹理映射、光照和颜色混合等计算。此阶段是应用大多数视觉效果的地方，包括阴影、反射、凹凸贴图和其他表面细节。
- **深度/模板测试：** 片段着色器计算每个片段的颜色后，深度测试检查片段是位于同一屏幕位置的其他片段前面还是后面。位于其他片段后面的片段会被丢弃。模板测试也可以应用于创建镜像或轮廓等特殊效果。此阶段确保最终图像中仅保留可见表面。
- **混合：** 混合将每个片段的颜色与帧缓冲区中已有像素的颜色（正在创建的图像）结合。这对于透明度等效果很有用，其中重叠对象的颜色需要混合。
- **输出（到帧缓冲区）：** 最终处理的像素被写入帧缓冲区，然后作为 2D 图像显示在屏幕上。

当顶点程序执行时，它在输入阶段在模型空间中运行，并在执行过程中通过多个坐标空间转换数据。





当调用片段着色器时，它在屏幕空间或NDC空间中运行，具体取决于其处理的输入上下文。片段程序本身不执行变换，而是使用来自前一管线阶段的数据。

总而言之，片段着色器通常接收插值后的世界空间或视图空间属性以及屏幕空间信息（例如内置变量gl_FragCoord）。它使用这些数据来计算每个像素的最终颜色或其他输出。

在图形编程中，顶点程序和片段程序是GPU渲染管线中的关键阶段。这些阶段通过定义顶点如何变换以及像素如何着色，让你对3D渲染进行精确控制。

在下一节中，我们将深入探讨着色器编程，以编写顶点程序和片段程序。

## 使用顶点程序和片段程序

顾名思义，顶点程序和片段程序的工作方式与标准C程序非常相似。它们包含一个入口函数main()来启动程序，并允许你声明局部变量、函数甚至简单的结构体来处理复杂数据类型。

以下是一个顶点程序的最小示例，它将3D顶点数据转换为2D屏幕坐标，为在屏幕上渲染做准备：

```
#version 330
layout(location = 0) in vec3 vertexPosition;
layout(location = 1) in vec3 vertexColor;
out vec3 FragColor;
uniform mat4 mvp;
void main()
{
    gl_Position = mvp * vec4(vertexPosition, 1.0);
    FragColor = vertexColor;
}
```

通常，我们同时拥有一个顶点程序和一个片段程序，其中片段程序接收来自顶点程序的输出，然后为屏幕上的最终像素做准备。

与上述顶点程序配套的片段程序如下：

```
#version 330
in vec3 FragColor;
out vec4 finalColor;
void main() {
    finalColor = vec4(FragColor, 1.0);
}
```

在探索顶点程序和片段程序的功能之前，我们首先需要将它们加载到图形驱动程序中。然后，这些程序会被编译并上传到GPU，在GPU上执行。

你可以将顶点程序和片段程序作为简单的C字符串存储在C/C++源代码中。以下代码片段演示了如何将这些程序编译并加载到GPU中：

```
// Load the vertex and fragment shaders
const char *vsCode = R"(The vertex program code above)";
const char *fsCode = R"(The fragment program code above)";
Shader shader = LoadShaderFromMemory(vsCode, fsCode);
```

或者你可以将顶点程序和片段程序代码放入两个文本文件中，并从文件加载着色器：

```
Shader shader = LoadShader("vertex.vs","fragment.fs");
```

LoadShader() 函数将在运行时加载并编译着色器，使其准备就绪。

现在我们将更仔细地查看如何编写顶点程序，以及它们如何访问3D模型的顶点数据。

## 顶点程序（顶点着色器）

顶点着色器处理3D模型的每个顶点。它负责：

- 将顶点位置从模型空间转换到屏幕空间，并将输出位置设置为内置变量gl_Position
- 计算每个顶点的光照值
- 将数据传递给片段着色器，例如变换后的位置、法线和纹理坐标

现在让我们回到之前的最小顶点程序。开头，我们有：

```
#version 330
```

第一行 #version 330 表示该着色器程序适用于OpenGL 3.3或更高版本。如果你的着色器专门针对OpenGL的移动版本（例如OpenGL ES 3.0）设计，则需要使用类似下面的指令来指定适当的版本：

```
#version 300 es
```

通常，在版本声明之后，我们会声明顶点程序的输入和输出数据。由于顶点程序旨在处理顶点数据，其输入由顶点数据中的一个或多个顶点属性组成：

```
layout(location = 0) in vec3 vertexPosition;
layout(location = 1) in vec3 vertexColor;
```

表6.2列出了常见的顶点属性：

| 属性 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| 顶点位置 | vec3 或 vec4 | 顶点在3D或4D空间中的3浮点或4浮点向量空间位置。 |
| 顶点法线 | vec3 | 一个3浮点向量，表示顶点处垂直于表面的方向，用于光照计算。 |
| 顶点颜色 | vec3 或 vec4 | 每个顶点的颜色数据，通常在表面上插值以产生渐变效果。vec3用于(r, g, b)颜色通道，vec4用于(r, g, b, a)颜色通道。 |
| 顶点纹理坐标 | vec2 | 用于纹理的2浮点UV映射坐标，决定纹理如何映射到顶点。 |
| 顶点切线 | vec3 | 用于高级光照和法线贴图技术。 |
| 顶点副切线 | vec3 | 也用于高级光照和法线贴图技术。与法线一起，它们形成切线空间用于转换光照数据。 |
| 骨骼权重 | vec4 | 用于骨骼动画，定义每个骨骼对顶点的影响程度。 |
| 骨骼索引 | vec4 | 对顶点有影响的骨骼索引。最大数量通常为4。 |

事实上，你也可以定义任何用途的数据，只要数据类型受以下一种支持，这些类型按维度分组，如表6.3所示：

| 类别 | 支持的数据类型 |
|---|---|
| 标量 | float, int, uint |
| 向量 | vec2, vec3, vec4, ivec2, ivec3, ivec4 |
| 矩阵数据 | mat2, mat3, mat4 |

表6.3 - 所有支持的数据类型

图形API便于将顶点数据加载到GPU并使其对顶点程序可访问，但由你决定如何解释和访问顶点数据中的属性。为此，让我们了解如何从顶点程序访问顶点数据中的属性。

由于你可以在顶点程序中自由命名变量，程序如何知道哪个输入变量对应传递给着色器的实际顶点缓冲区中的哪个顶点属性？

答案在于位置说明符。下图演示了如何将顶点程序中的输入变量映射到顶点缓冲区中的特定顶点属性：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_208_0.png)

图6.2 - 顶点程序使用位置说明符来映射顶点缓冲区内的顶点属性

这种灵活性允许顶点程序仅处理它需要的属性，即使实际顶点格式包含其他属性。例如，raylib顶点格式通常包括顶点法线。然而，在这个最小顶点程序示例中，由于我们不使用顶点法线，可以在着色器中简单地忽略它们。

输出变量指定当像素准备好在屏幕上绘制时需要传递给片段程序的数据类型。通常，至少需要两种数据——像素的颜色和坐标（位置）：

```
out vec3 FragColor;
```

这是我们想要传递给片段程序以绘制像素的颜色。它将成为片段程序中同名的输入变量。

另一个关键数据是用于绘制像素的坐标。OpenGL为顶点程序提供了几个内置变量，gl_Position是其中最重要的一个。此变量允许顶点程序存储当前顶点投影到裁剪空间后的位置。每个顶点着色器都必须写入gl_Position，以便OpenGL能正确渲染几何体。

要计算gl_Position的值，需要来自游戏代码的额外信息。具体来说，你需要来自当前SceneActor的详细信息来计算模型变换矩阵。你还需要来自3D相机的数据来计算视图矩阵和投影矩阵。

如果你正在构建自己的3D引擎，必须从游戏应用程序代码中提供这些信息。将此类数据从CPU传递到GPU的方法是通过uniform变量。当你在顶点或片段程序中定义uniform变量时，它可能如下所示：

```
uniform mat4 mvp;
```

你可以使用这样的API从C/C++代码中设置任何uniform变量的值：

```
int loc = GetShaderLocation(shader, "mvp");
SetShaderValue(shader, loc, &matrix, SHADER_UNIFORM_MAT4);
```

在主应用程序端，我们可以使用方便的函数GetShaderLocation()按名称检索任何uniform变量的ID。然后，我们可以使用SetShaderValue()将数据从CPU传递到在GPU上运行的顶点或片段程序。

更棒的是，raylib还提供了一些现成的uniform变量。每次加载顶点或片段程序时，raylib都会扫描代码并确定着色器是否需要使用引擎中的一些常见数据。然后，raylib会自动将这些uniform变量提供给你的顶点和片段程序，无需你亲自调用GetShaderLocation()并通过SetShaderValue()传递数据。





Those “ready-to-use” uniform variables supported by raylib are listed in Table 6.4:

| Attribute | Data type | Description |
|---|---|---|
| matModel | mat4 | Model matrix if you are currently rendering a vertex from a raylib 3D Model class. (Knighty uses raylib's Model as well.) However, if you define your own 3D model rendering and do not use the Model class provided by raylib, this will not be available. You need to supply your own model transformation matrix. |
| matView | mat4 | View matrix calculated from the Camera3D class of raylib. The SceneCamera of Knighty uses raylib's Camera3D internally, so you will have a view matrix ready to use if you work with Knighty's SceneCamera or any camera inherited from the SceneCamera class. |
| matProjection | mat4 | Projection matrix from the Camera3D class of raylib. Same as matView, you will have this ready if you work with SceneCamera. |
| mvp | mat4 | Another handy model-view-projection matrix, pre-calculated and ready to use if you use Knighty's SceneCamera and ModelComponent. |
| matNormal | mat4 | This is a handy version of transpose( inverse( matModelView ) ), prepared by the CPU side and ready to use in your vertex and fragment program. |
| colDiffuse | vec3 | When you specify a tint color in raylib's API, this is the tint color passed by raylib. Do not confuse it with the color assigned in each vertex. |
| texture0 texture1 texture2 | Sampler2D | This is specifically for ready-to use Sampler2D texture sampling units for the fragment program. If you use it in the fragment program, raylib will automatically enable it. |

Table 6.4 – Handy uniform variables provided by raylib

If you want to supply your own data with these predefined uniform variables, make sure the value you set is not overwritten by raylib during rendering.

Finally, the last part is the main() function of the vertex program:

```
gl_Position = mvp * vec4(vertexPosition, 1.0);
fragColor = vertexColor;
```

It simply uses the model-view-projection matrix to calculate gl_Position and also just passes the vertex color as the input to the fragment program.

## Fragment program (fragment/pixel shader)

A fragment shader processes each fragment (essentially, a potential pixel on the screen) generated by rasterizing the triangles that make up a model. It determines the final color and appearance of each pixel by:

- Applying lighting calculations, colors, and textures
- Using data from the vertex shader, such as texture coordinates and normals, to color the pixel
- Applying advanced effects such as normal mapping, shadow mapping, and reflections

Let's go back to our minimum fragment shader:

```
#version 330
```

The first versioning statement is the same as the vertex program; choose the best for your target platform.

```
in vec3 fragColor;
```

This time, we will receive the fragColor from the vertex program.

```
out vec4 finalColor;
```

Also, we define an output variable, finalColor. The fragment shader only has a single output – the final color of the pixel (with alpha). The name doesn't matter and it can only have a single color output.

```
void main()
{
    finalColor = vec4(fragColor, 1.0);
}
```

The main body of the main() function in this fragment program only copies the color passed by the vertex program and sends it to the output of the final color. Since the input color is vec3 but the output is vec4, we need to convert the format with alpha component 1.0 in the final color.

The above demonstrates a minimal fragment program. Most fragment programs involve more operations, such as sampling color from a texture map, blending, or calculating lighting. To write more complex fragment shaders, we can pass more data from the vertex program to the fragment program.

We can also pass more information from the CPU side to the vertex program of the GPU side, which we will cover in the next section.

## Passing data from CPU to GPU

In shader programming, uniform is the variable that is passed from the CPU (application code) to the GPU (shader code) and remains constant for the duration of a single draw call. They are commonly used to provide global data to shaders that multiple vertices or fragments need to access, such as transformation matrices, lighting information, or texture samplers.

Figure 6.3 demonstrates how we can pass the color of a light to the variable lightColor, accessible by the vertex program and fragment program.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_212_0.png)

Figure 6.3 - Uniform variables pass values from CPU to GPU

The example illustrated in Figure 6.3 is that on the CPU side, within your C++ code, we use the GetShaderLocation() function to obtain an integer ID representing the lightColor uniform variable. This ID allows us to call SetShaderValue() and pass a Vector3 value to the lightColor uniform variable in both the vertex and fragment shaders. However, since the CPU and GPU operate as separate worlds, uniform variables come with a few limitations:

- **Read-only:** Uniform variables are read-only in shaders. They can be set by the CPU but cannot be modified within the shader code.
- **Constant per draw call:** Uniform variables retain the same value for all vertices or fragments processed during a single draw call. This makes them ideal for information that applies to an entire object or scene, rather than data that varies per vertex or per fragment.
- **Accessible by vertex and fragment shaders:** Uniform variables can be used in both vertex and fragment shaders, making them well suited for passing data that influences all stages of rendering.

Uniform is used in daily shader programming for passing the following information:

- **Transformation matrices:** Uniform variables are often used to pass transformation matrices (such as model, view, and projection matrices) to the vertex shader. This enables each vertex to be transformed from model space to screen space:
  ```cpp
  SetShaderValueMatrix(shader, uniform_id, Matrix);
  ```
- **Lighting information:** Lighting properties, such as the direction and colors of light sources, material properties, and ambient light values, are passed as uniform variables. These values remain constant for all vertices or fragments of a rendered object, making uniform variables ideal for storing lighting data:
  ```cpp
  SetShaderValue(shader, uniform_id, (Vector3)light_dir, SHADER_UNIFORM_VEC3);
  ```
- **Camera parameters:** Uniforms often carry camera-related data such as the camera's position, direction, or view matrix. This information can be used for calculations such as distance-based effects or environment mapping:
  ```cpp
  SetShaderValue(shader, shader.locs[SHADER_LOC_VECTOR_VIEW],
  &cameraPos, SHADER_UNIFORM_VEC3);
  ```
- Time and animation data: For time-based effects or animations, the elapsed time is often passed as a uniform, enabling shaders to create animated effects such as waves or pulsing lights without recalculating time for each vertex or fragment individually:

  ```
  int elapsedTimeLoc = GetShaderLocation(shader, "elapsedTime");
  SetShaderValue(shader, elapsedTimeLoc, 3.0f, SHADER_UNIFORM_VEC3);
  //pass value 3.0 to shader
  ```
- Texture samplers: Textures are accessed in shaders through special type of uniform called a sampler (e.g., sampler2D or 2D textures). This uniform variable tells the shader which texture unit to use for fetching texture data:

  ```
  int textureLoc = GetShaderLocation(shader, "mySampler2D");
  SetShaderValueTexture(shader, textureLoc, texture);
  ```
- Material properties: Properties such as color, shininess, reflectivity, and other material-specific values can be passed as uniform to control the appearance of objects:

  ```
  SetShaderValue(shader, shader.locs[SHADER_LOC_COLOR_DIFFUSE],
  &diffuseColor, SHADER_UNIFORM_VEC4); //color as vec4 (r,g,b,a)
  ```

Uniform is a fundamental part of shader programming, providing a convenient way to pass constant data from the CPU to the GPU for each draw call. They play an essential role in controlling transformations, lighting, textures, and other parameters across the entire rendered object, allowing for efficient and flexible shader effects.

Now you have learned the basics of shader programming, let's start to harness its power by adding lighting effects to the game world.

## Lighting up the world

In computer graphics, directional lights and point lights are two fundamental types of light sources used to simulate realistic lighting effects in 3D scenes. They each have distinct characteristics and applications based on how they emit light and interact with objects in the scene.





## 理解方向光

方向光模拟一个无限远处的光源，例如太阳或月亮。因此，来自方向光的所有光线都是平行的，且光线强度在整个场景中保持一致，不受距离影响。

方向光的关键特性如下：

- 平行光线：由于光源被视为无限远处，所有光线彼此平行。
- 恒定强度：光线强度不随距离减弱，因此在整个场景中保持均匀。
- 由方向定义：方向光由方向向量指定，指示光线来自何处，而非特定位置。

方向光对表面的光照效果通常使用兰勃反射模型（漫反射着色）来计算。基本计算如下：

- 表面法向量（N）：特定点上表面的垂直法向量。
- 光线方向向量（L）：方向光来向的归一化方向，通常在整个场景中保持不变。
- 漫反射：光照的漫反射分量通过表面法向量与光线方向向量的点积计算得出：

```
Diffuse Intensity = max(0, dot(N,-L));
```

这将得到一个 0 到 1 之间的值，表示该点的亮度。

- 最终颜色：然后将此强度值乘以光线颜色和表面颜色，以得到该点的最终颜色。

在视频游戏图形渲染中，由于太阳和月亮距离遥远，其光线在室外场景中可以建模为方向光。

Demo6LightShader 演示了如何在着色器中实现方向光：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_216_0.png)

图 6.4 – 方向光着色器演示

计算方向光照所需的输入顶点属性包括顶点的世界空间位置、法向量和纹理坐标（适用于贴图对象）：

```
layout(location = 0) in vec3 vertexPosition;
layout(location = 2) in vec3 vertexNormal;
layout(location = 1) in vec2 vertexTexCoord;
```

接下来，计算方向光照所需的输入顶点属性是顶点的世界空间位置、其法向量和纹理坐标（如果对象使用贴图）：

```
uniform mat4 matModel;
uniform mat4 matView;
uniform mat4 matProjection;
```

然而，我们还需要知道方向光源的颜色和方向：

```
uniform vec3 lightDirection; // Directional Light direction (normalized)
uniform vec3 lightColor; // Color of the directional light
```

我们将传递给片元程序的数据是世界空间位置、法线和方向光。我们将在片元程序中计算最终光照强度：

```glsl
// Output to fragment shader
out vec3 FragPosition;
out vec3 FragNormal;
out vec3 directionalLight;

void main() {
  // Transform vertex position to world space
  fragPosition=vec3(matModel*vec4(vertexPosition, 1.0));
  // Transform the normal to world space and normalize
  fragNormal=mat3(transpose(inverse(matModel)))*vertexNormal;
  // Calculate the diffuse of directional lighting
  float diff = max(dot(fragNormal, -lightDirection), 0.0);
  directionalLight = lightColor * diff;
  // Transform vertex position for final position in screen space
  gl_Position=matProjection*matView*vec4(FragPosition,1.0);
}
```

前面的代码计算法线和方向光，并将值传递给片元程序。在片元程序中，我们计算受方向光影响的最终投影像素颜色：

```glsl
#version 330
in vec3 directionalLight; // Input from vertex shader
uniform vec4 colDiffuse; // The base color of the object
out vec4 fragColor; // Output color
void main() {
  // Apply lighting to the base color
  fragColor = vec4(colDiffuse.rgb * directionalLight, colDiffuse.a);
}
```

片元程序的最后一部分计算伽马校正。它调整颜色值，以考虑人眼感知光线的非线性方式。这是一种应用于颜色数据（尤其是 RGB）的幂律变换，以使值与人类的感知方式相匹配：

```glsl
//Calculate gamma correction
fragColor = pow(fragColor, vec4(1.0/2.2));
}
```

方向光照适用于室外 3D 场景。然而，它不适用于光线应随距离衰减的封闭空间。我们将为这类场景引入另一种光源：点光源。

## 理解点光源

点光源模拟一个小型、局部化的光源，例如灯泡、蜡烛或火把。点光源的光向各个方向辐射，其强度随距离递减，模拟现实生活中光线的行为。

点光源的关键特性如下：

- **全向性**：点光源从单一点向各个方向均匀发射光线。
- **衰减**：光线强度随距离递减，通常遵循平方反比定律。这种被称为衰减的效果，使近处物体看起来比远处物体更亮。
- **由位置定义**：与方向光不同，点光源由 3D 空间中的一个位置指定，并根据物体与光源的距离以不同方式影响物体。

点光源计算包括漫反射和衰减：

- **表面法向量（N）**：被照亮点上表面的垂直法向量。
- **光线方向向量（L）**：从表面点指向光源的向量，归一化为单位向量。
- **距离**：表面点与光源之间的距离。
- **衰减**：衰减通常使用平方反比定律建模：

```
float attenuation = 1.0 / (distance * distance);
```

或使用更可自定义的公式，例如：

```
float att = 1.0 / (constant + 0.5 * distance + 0.25 * (distance * distance));
```

- **漫反射**：漫反射分量与方向光一样使用兰勃反射模型计算，但包含额外的衰减因子：

```
Diffuse Intensity=max(0,dot(N,L))xAttenuation
```

- **最终颜色**：得到的强度乘以光线颜色和表面颜色。

让我们稍微修改 Demo6LightShader 以支持点光源。这次，我们加载一个不同的片元着色器程序来计算点光照：

```
shader = LoadShader(".../resources/shaders/glsl330/light_point.vs",
    ".../resources/shaders/glsl330/light_point.fs");
//...
SetShaderValue(shader, locLightPosition, &Position, SHADER_UNIFORM_VEC3);
// if light position move
```

光线围绕角色呈圆形分布，你可以看到光照效果的变化。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_219_0.png)

图 6.5 - 点光源演示

当光源移动时，你可以看到差异。光线强度根据物体到光源位置的距离而变化。

## 多光源渲染

到目前为止，我们的场景只使用了单一光源。然而，在真实游戏场景中，通常会有多个光源，包括方向光和点光源的组合。在这种情况下，所有光照计算都必须考虑多个光源。

raylib 的 rlights 模块提供对多个光源的支持。它包括专门用于光照计算的顶点着色器和片元着色器。要使用它，需要在主程序中包含 rlights.h 头文件。rlights.h 头文件定义了一个 Light 结构体，用于存储每个光源的位置、方向、类型和属性等信息。它同时支持方向光和点光源。它还提供了自己的顶点程序和片元程序。顶点程序位于 resources/shaders/glsl330/lighting.vs，而相应的片元程序位于 resources/shaders/glsl330/lighting.fs（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/resources/shaders/glsl330）。

示例项目 Demo6Light 从 raylib 的光照示例代码移植到 Knight。它展示了如何使用 rlights 模块。在图 6.6 所示的示例中，场景中使用了四个光源。按住鼠标右键，你可以旋转相机，并从不同角度观察光照如何影响机器人模型的表面。按下 Y、R、G 和 B 键可以分别开启或关闭每个单独的光源，让你看到每个光源对最终光照效果的贡献。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_220_0.png)

图 6.6 - 多光源渲染





就像在我们之前的示例项目中，主程序 Demo6Light.cpp 首先加载光照着色器，然后创建四个光源：

```cpp
void Demo6Light::Start()
{
    //...
    ////load Light shaders
    shader = LoadShader(TextFormat("../resources/shaders/glsl1i/lighting.vs", GLSL_VERSION), TextFormat("../resources/shaders/glsl1i/lighting.fs", 330));
    //...
    ////create lights
    lights[0]=CreateLight(LIGHT_POINT, Vector3 { -2, 1, -2 }, Vector3Zero(), YELLOW, shader);
    lights[1]=CreateLight(LIGHT_POINT, Vector3 { 2, 1, 2 }, Vector3Zero(), RED, shader);
    lights[2]=CreateLight(LIGHT_POINT, Vector3 { -2, 1, 2 }, Vector3Zero(), GREEN, shader);
    lights[3]=CreateLight(LIGHT_POINT, Vector3 { 2, 1, -2 }, Vector3Zero(), BLUE, shader);
    //...
}
```

raylib API CreateLight() 初始化并返回 Light 结构体。在 Update() 函数中，我们将当前相机位置传递给着色器：

```cpp
float cameraPos[3] = {pMainCamera->GetPosition().x, pMainCamera->GetPosition().y, pMainCamera->GetPosition().z};
SetShaderValue(shader, shader.locs[SHADER_LOC_VECTOR_VIEW], cameraPos, SHADER_UNIFORM_VEC3);
```

顶点程序与我们自己的光照顶点程序非常相似。计算多个光源的魔法发生在该程序中。首先，我们需要从主程序获取光照和相机信息：

```glsl
// Input lighting values
uniform Light lights[MAX_LIGHTS];
uniform vec3 viewPos; //position of camera
struct Light {
    int enabled; //non-zero means enabled
    int type; //directional or point light
    vec3 position; //world space position
    vec3 target;
    vec4 color;
};
```

上面的着色器还定义了一个简单的数据结构 Light——一个简化版本，包含光照计算所需的最少信息。不要与 rlight.h 中定义的 C++ Light 结构体混淆！

在片段着色器的 main() 函数中，我们使用循环来计算每个光源的影响并将它们相加：

```glsl
void main()
{
// ...
vec3 lightDot = vec3(0.0);
vec3 normal = normalize(fragNormal);
vec3 viewD = normalize(viewPos - fragPosition);
for (int i = 0; i < MAX_LIGHTS; i++) {
    if (lights[i].enabled == 1){
        vec3 light = vec3(0.0);
        if (lights[i].type == LIGHT_DIRECTIONAL) {
            light = -normalize(lights[i].target - lights[i].position);
        }
        if (lights[i].type == LIGHT_POINT) {
            light = normalize(lights[i].position - fragPosition);
        }
        float Ndotl = max(dot(normal, light), 0.0);
        //lightDot += lights[i].color.rgb*Ndotl;
    }
}
finalColor = (texelColor*((colDiffuse+vec4(specular, 1.0))*vec4(lightDot, 1.0)));
}
```

上面的代码片段使用循环遍历每个光源并累加结果。它与我们自己的光照实现非常相似，但增加了对环境光和镜面光的支持。

在下一节中，我们将提升光照效果以实现更好的真实感。

## 实现更好的真实感

在上一节中，我们介绍了光照的基础知识。现在，让我们深入探讨如何扩展光照技术以实现更高的真实感。

在 3D 图形中，我们通过融入两个关键属性来增强光照的真实感：

- 材质：通过描述表面如何与光线相互作用来定义表面的外观
- 阴影：增加视觉深度和空间上下文，帮助建立场景中物体之间的关系

我们将在下一章中介绍阴影，这是一个更广泛的主题。目前，让我们详细探讨材质如何定义表面与光线相互作用的属性。

## 描述表面属性

材质决定了颜色、光泽度、粗糙度和纹理等属性，使物体具有逼真的外观。材质可以包含各种类型的贴图（或纹理），这些贴图定义每个点上的特定表面特征，从而允许详细控制光线如何影响表面。

材质的以下属性在许多 3D 图形引擎中很常见：

- 漫反射颜色：这是材质的基础颜色，通常由纹理控制。它表示材质在直接光照下反射的颜色。
- 镜面高光：这决定了表面看起来有多亮或有多反光。材质的镜面强度和光泽度（高光度）影响表面上高光的大小和亮度。
- 粗糙度或高光度：粗糙度影响反射光的扩散。粗糙表面会散射光线，产生柔和的哑光外观，而高光表面会产生锐利的反射。
- 法线贴图：这是一种纹理，用于在不增加多边形数量的情况下模拟细微的表面细节，例如凸起和凹槽。法线贴图影响光线与表面的相互作用，在平面表面上创造深度和纹理的错觉。
- 凹凸贴图：这类似于法线贴图，但更简单。凹凸贴图使用灰度值修改表面法线来创造深度的错觉。它们通常不如法线贴图详细。
- 高度/位移贴图：用于调整表面的实际几何形状，高度贴图通过修改网格的顶点提供真实深度。它们比法线贴图计算开销更大。
- 环境光遮蔽（AO）：这定义了表面上不太可能到达光线的区域，通常用于在裂缝或缝隙中添加微妙的阴影，增强真实感。

我们已经探讨了漫反射颜色如何影响光照结果。现在，让我们看看一种增强表面细节的常见技术：法线贴图。

## 使用法线贴图进行渲染

法线贴图是一种专用纹理贴图，用于在不修改 3D 模型实际几何形状的情况下模拟细微的表面细节，例如凸起或凹槽。与为每个像素存储颜色信息的典型纹理贴图不同，法线贴图为每个像素存储表面法线的偏移量。

在片段程序的逐像素光照计算中，我们不仅依赖顶点程序中计算的法线，还会结合法线贴图中的法线偏移量。这种组合创造了凹凸不平表面的错觉，在不增加几何复杂度的情况下增强了视觉真实感。

通过改变每个像素上的表面法线方向，法线贴图欺骗光照计算，使其认为表面比实际更复杂。在法线贴图中：

- 红色通道 (_X_-轴) 将表面法线向左/右方向偏移。
- 绿色通道 (_Y_-轴) 将表面法线向上/下方向偏移。
- 蓝色通道 (_Z_-轴) 通常接近 1，使法线向量指向外部。

图 6.7 显示了一个法线贴图示例：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_225_0.png)

图 6.7 - 典型的法线贴图

法线贴图中存储的偏移法线坐标通常是切线空间坐标。想象你站在一个球体上。你脚下的切线空间就像一个完全平坦的平面，刚好触及球体的那个点（参见图 6.8）。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_225_1.png)

图 6.8 - 切线空间

图 6.8 中的这个平坦蓝色平面代表了你在球体表面上可能移动的所有方向，而不会相对于该点的表面立即向上或向下移动。

我们将法线偏移存储在切线空间中的最重要原因是使法线贴图与模型的特定几何形状解耦。法线贴图中的偏移信息描述了表面细节相对于表面上每个点的局部方向（由该点的切线、副切线和法线向量定义）。这意味着相同的切线空间法线贴图可以应用于不同的模型，即使它们具有不同的整体形状、方向或多边形数量。

例如，在切线空间中创建的砖块纹理法线贴图可以应用于平墙、弯曲的拱门，甚至具有不同表面法线的 3D 模型的一部分，如图 6.9 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_226_0.png)

图 6.9 - 不同表面上的法线贴图

Demo6NormalMap 项目实现了法线贴图。在程序的初始化阶段（Demo6NormalMap.cpp 中的 Create() 函数），我们加载漫反射和法线贴图纹理，并将它们分配给 raylib 模型结构：

```cpp
model = LoadModel("cylinder.obj");
diffuse = LoadTexture("wall_diffuse.png");
normalMap = LoadTexture("wall_normal.png");
model.materials[0].maps[MATERIAL_MAP_DIFFUSE].texture = diffuse;
model.materials[0].maps[MATERIAL_MAP_NORMAL].texture = normalMap;
```

在演示项目中，原始模型不包含法线贴图，因此我们为您提供了一个。您也可以使用 ShaderMap 或其他在线法线贴图生成器等工具来创建自己的法线贴图。

此外，大多数免费模型通常缺少每个顶点所需的切线数据。幸运的是，raylib 提供了一个方便的函数来为我们计算这些数据：

```cpp
for(int i=0;i<model.meshCount;++i)
GenMeshTangents(&model.meshes[i]);
```



一旦计算完成，顶点切线数组将被启用并上传，使我们的顶点着色器能够在顶点属性位置 4 访问它（由 raylib 预定义）：

```
#define RL_DEFAULT_SHADER_ATTRIB_LOCATION_TANGENT 4
```

我们还将带有世界位置的默认光源提供给着色器程序。为了更好地展示法线贴图的效果，我们将让其中一个圆柱体模型持续旋转。运行演示并旋转相机，以查看表面旋转时光照反射如何变化，如图 6.10 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_227_0.png)

图 6.10 - 法线贴图渲染

现在，让我们深入了解顶点程序（normalmap.vs）内部发生的神奇过程。顶点程序使用四个输入属性：

```
layout(location = 0) in vec3 vertexPosition_modelspace;
layout(location = 2) in vec3 vertexNormal_modelspace;
layout(location = 1) in vec2 vertexUV;
layout(location = 4) in vec3 vertexTangent_modelspace;
```

由于许多最终计算在像素级别完成，这次我们将向片元程序传递比平时多得多的信息：

```
// Output data; will be interpolated for each fragment.
out vec4 vcolor;
out vec2 UV;
out vec3 Position_worldspace;
out vec3 EyeDirection_cameraspace;
out vec3 LightDirection_cameraspace;
out vec3 LightDirection_tangentspace;
out vec3 EyeDirection_tangentspace;
```

我们还需要利用 raylib 提供的许多 uniform：

```
// Values that stay constant for the whole mesh.
uniform mat4 matView;
uniform mat4 matModel;
uniform mat4 matProjection;
uniform vec3 LightPosition_worldspace;
uniform vec4 colDiffuse;
```

首先是计算顶点的世界空间和相机空间位置，然后计算最终的 gl_Position：

```
Position_worldspace = (matModel * vec4(vertexPosition_modelspace, 1)).xyz;
vec3 vertexPosition_cameraspace = (matView * vec4(Position_worldspace, 1)).xyz;
gl_Position = matProjection * vec4(vertexPosition_cameraspace, 1);
```

到目前为止，我们只执行了标准的 3D 投影计算。接下来，我们需要在相机空间中计算几个关键元素——视线方向和相机空间中的光照方向：

```
EyeDirection_cameraspace = vertexPosition_cameraspace;
vec3 LightPosition_cameraspace = (matView * vec4(LightPosition_worldspace, 1)).xyz;
LightDirection_cameraspace = LightPosition_cameraspace + EyeDirection_cameraspace;
```

现在，我们可以计算顶点的副切线值。虽然有些实现倾向于在创建模型顶点时与切线一起预先计算此值，但我们利用 GPU 的强大性能，直接在顶点程序中计算它：

```
vec3 vertexBitangent_modelspace = cross(vertexNormal_modelspace,
vertexTangent_modelspace);
mat3 MV3x3 = mat3(matView * matModel);
vec3 vertexTangent_cameraspace = MV3x3 * vertexTangent_modelspace;
vec3 vertexBitangent_cameraspace = MV3x3 * vertexBitangent_modelspace;
vec3 vertexNormal_cameraspace = MV3x3 * vertexNormal_modelspace;
mat3 TBN = transpose(mat3(vertexTangent_cameraspace,
vertexBitangent_cameraspace, vertexNormal_cameraspace));
```

上面代码的最后一行计算了切线-副切线-法线（TBN）矩阵。TBN 矩阵是一个 3x3 变换矩阵，用于将向量从切线空间转换为世界空间，或反之亦然。

在图 6.11 中，切线（T）与法线贴图纹理的 U 方向对齐；副切线（B）与法线贴图纹理的 V 方向对齐；法线（N）垂直于表面。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_229_0.png)

图 6.11 – 法线贴图纹理和切线/副切线/法线轴

法线贴图的 RGB 值（范围从 [0,1] 到 [-1,1]）沿这些轴倾斜默认法线（[0, 0, 1]），以创建凹凸表面的效果。

一旦我们有了 TBN 矩阵，就可以在切线空间中计算视线方向和光照方向。在切线空间中计算的好处是，在物体旋转时光照计算保持一致。

```
LightDirection_tangentspace = TBN * LightDirection_cameraspace;
EyeDirection_tangentspace = TBN * EyeDirection_cameraspace;
```

哇！计算量很大！幸运的是，现代 GPU 足够强大，可以实时处理这些操作。

现在，让我们继续了解片元程序（normalmap.fs），看看它如何处理最终计算。这次，从顶点程序传递过来的数据比平时更多：

```
in vec4 vcolor;
in vec2 UV;
in vec3 Position_worldspace;
in vec3 EyeDirection_cameraspace;
in vec3 LightDirection_cameraspace;
in vec3 LightDirection_tangentspace;
in vec3 EyeDirection_tangentspace;
```

我们还需要 CPU 端传递的许多 uniform：

```
uniform sampler2D texture0;
uniform sampler2D texture1;
//uniform sampler2D texture2;
uniform mat4 matView;
uniform mat4 matModel;
uniform vec3 LightPosition_worldspace;
uniform vec3 LightColor;
uniform float LightPower;
```

第一步是计算材质的漫反射颜色和环境颜色。这里，我们使用纹理坐标 UV 来定位材质的漫反射 RGB 颜色：

```
vec3 MaterialDiffuseColor = texture(texture0, UV).rgb;
vec3 MaterialAmbientColor = vec3(0.1, 0.1, 0.1) * MaterialDiffuseColor;
```

现在我们需要计算法线与光照方向之间的夹角：

```
vec3 TextureNormal_tangentspace = normalize(texture(texture1, vec2(UV.x, UV.y)).rgb * 2.0 - 1.0);
float distance = length(LightPosition_worldspace - Position_worldspace);
vec3 n = TextureNormal_tangentspace;
vec3 l = normalize(LightDirection_tangentspace);
float cosTheta = clamp(dot(n, l), 0, 1);
```

法线与光照方向之间夹角的余弦值被计算并限制在最小值 0。此结果决定以下情况：

- cosTheta = 1：光线位于三角形正上方（垂直角度）。
- cosTheta = 0：光线与三角形垂直或位于其后面。

然后使用上一步所示的公式计算最终颜色：

```
color = vec4(MaterialAmbientColor, 1) + vcolor * vec4(MaterialDiffuseColor * LightColor * LightPower * cosTheta / (distance * distance), 1);
```

为简化起见，我们省略了高光的计算。许多实现还允许我们使用另一个高光贴图（另一种用于在像素级别控制表面反射率和光泽度的纹理贴图）。这个演示项目为您提供了法线贴图的精简实现，展示了 GPU 强大的计算能力，同时保持了不错的实时渲染效率。

使用法线贴图而不是渲染带有数百万个三角形的高度详细模型的好处是显而易见的：

- **无需额外几何体即可实现逼真细节：** 法线贴图允许详细的表面特征（例如凸起和凹槽），而无需增加多边形数量。这在保持逼真度的同时提高了性能。
- **通用性：** 法线贴图可以应用于各种表面，从墙壁和地板到角色和有机形状，增强游戏和模拟中的逼真度。
- **高效光照：** 由于法线贴图仅修改光照计算，因此它们是模拟复杂纹理而不增加几何体复杂度的高效方式。

总而言之，3D 图形中的材质定义了表面与光线的相互作用，涵盖颜色、反射率、粗糙度和纹理等属性。法线贴图是增强材质的关键工具，通过在不增加额外几何体的情况下模拟表面细节，使原本平坦的表面也能呈现逼真的光照和阴影效果。通过着色器，法线贴图改变了表面的感知形状和深度，使其在 3D 应用中实现详细且高效的图形时变得不可或缺。

## 摘要

本章介绍了 3D 图形渲染的基础知识，解释了现代 GPU 如何驱动实时视觉效果。它详细介绍了 Knight 的变换管线——从模型空间到屏幕空间——以及顶点如何被处理、组装和光栅化。我们涵盖了用于几何体操作、纹理和光照的顶点程序和片元程序。本章还概述了 GLSL 着色器编程，包括通过 uniform 进行的数据流、光照模型以及法线贴图等技术。有了这一基础，下一章将专注于渲染更多数量的对象和完整的 3D 场景。

在了解绘制单个 3D 对象的详细过程后，下一章将探讨如何在屏幕上渲染更多数量的对象和更广泛的 3D 游戏场景。





# 渲染 3D 游戏世界

构建一个视觉上令人信服的 3D 游戏世界不仅仅是显示单个 3D 模型。它包含玩家角色、多个 NPC、地形或关卡地图、光照、阴影、粒子系统等效果，以及天空或远处风景等沉浸式背景。

挑战不仅在于让这些元素看起来很好，还在于高效地渲染它们，以便游戏在大型或复杂场景中依然保持流畅。

本章将探讨几种关键的 3D 渲染技术，并展示如何将它们整合到一个连贯的游戏场景中。

在本章中，我们将涵盖以下主要主题：

- 渲染替身（广告牌）
- 使用粒子系统渲染视觉效果
- 多通道渲染效果
- 创建大型室外地形

本章结束时，你将能够渲染一个包含地形、天空盒、玩家和 NPC 以及场景道具（如树木和建筑物）的完整游戏世界，并使用粒子系统制作动画视觉效果。

## 技术要求

从 GitHub 下载 Knight Visual Studio 解决方案。仓库链接如下：https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main

本章的演示项目位于 Knight Visual Studio 解决方案中（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight），具体位于以下项目名称下，用于本章介绍的渲染功能：

| 项目名称 | 描述 |
| --- | --- |
| Demo7Billboard | 该项目在 Knight 中实现广告牌组件。 |
| Demo7Particle | 该示例项目实现粒子系统。 |
| Demo7PCFShadow | 该示例项目实现带软边的实时阴影。 |
| Demo7HMap | 该项目实现基于高度图的地形。 |
| Demo7QuadTreeTerrain | 该示例演示如何使用细节层次渲染大规模地形。 |
| Demo7SkyBox | 该项目实现天空盒的渲染。 |

表 7.1 – 本章使用的示例项目

## 渲染替身（广告牌）

许多移动生存游戏渲染成千上万的僵尸，即时战略游戏则通过不为每个单位使用完整 3D 模型，来流畅地渲染大量军队。相反，它们依赖广告牌——带有纹理的、始终面向摄像机的平面四边形。广告牌的表面通常始终与摄像机对齐，在保持几何简单且性能高的同时，营造出 3D 幻觉。

广告牌通常用于以下场景：

- 粒子：每个粒子（烟雾、火焰、爆炸、尘埃）都是一个小的、面向摄像机的四边形，在无需复杂几何体的情况下提供体积感。
- 植被/树木：远处的植物渲染为四边形以降低渲染开销；从远处看，差异几乎不可察觉。
- 光晕/发光：太阳眩光或车灯发光可以是带有加法纹理的简单广告牌，以低成本实现逼真效果。
- 人群：当不需要高度细节时，大型远处人群可以轻松用广告牌表示。
- 3D 中的 UI 叠加层：血条和图标始终面向摄像机，因此在任何角度都保持可读。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_235_0.png)

图 7.1 – 使用广告牌渲染大量对象以实现高性能

广告牌技术是渲染大量对象实例的一种简单有效的优化。在下一节中，我们将学习如何在 Knight 中实现它。

## 让 2D 看起来像 3D

使用广告牌时，对象的方向会不断更新，以确保其面向摄像机。这可以通过以下任一方式实现：

- 在 CPU 上，根据摄像机位置在每帧直接调整广告牌的方向。
- 通过 GPU 上的着色器计算，在顶点着色器或几何着色器中处理旋转。

广告牌技术可以根据应用程序以不同方式实现：

- 轴对齐广告牌：仅绕特定轴（例如垂直轴）旋转以面向摄像机，适用于即使摄像机倾斜角度变化也应保持直立的对象，例如开放世界环境中的树木或草地。
- 屏幕对齐广告牌：始终面向摄像机并忽略世界方向。

Demo7Billboard 演示了广告牌技术的基本用法。运行演示并按住鼠标右键旋转摄像机。演示默认使用轴对齐广告牌，如图 7.2 左侧所示。

打开 Demo7Billboard.cpp 并取消第 74 行的注释：

```
//billboard->AlignType = SCREEN_ALIGNED;
```

这将把对齐模式更改为屏幕对齐广告牌。现在运行演示并围绕摄像机旋转。广告牌将始终面向摄像机并像 2D 图像一样与屏幕对齐，如图 7.2 所示的截图右侧：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_236_0.png)

图 7.2 – 屏幕对齐广告牌（左）与轴对齐广告牌（右）

现在是时候学习如何在 Knight 中实现广告牌渲染了。你还记得在第 1 章中我们介绍了 Component 类——Knight 中的基础图形单元吗？

在本示例中，我们将演示如何扩展 Component 基类来渲染广告牌。这是一个绝佳的机会，可以亲手实践扩展 Knight 功能。本示例结束时，你将更清楚地了解如何自定义和增强 Knight 以满足你的特定需求。

我们通过扩展 Component 基类来定义 BillboardComponent 类（在 BillboardComponent.h 中）：

```
class BillboardComponent : public Component {
public:
    BillboardComponent();
    ~BillboardComponent();
    void Update(float ElapsedSeconds) override;
    void Draw() override;
    Texture2D texture = { 0 }; //billboard texture
    Rectangle source = { 0 }; //source rectangle
    Vector2 size = { 0 }; //size of billboard
    Vector2 origin = { 0 }; //the "pivot" point
    Color tint = WHITE; //tint color
    BillboardAlignType AlignType = UPWARD_ALIGNED;
    friend SceneActor; //for quick access related class
};
```

Component 的工作流与我们之前所有演示项目中使用的主程序结构一致。Component 类包含其自身的 Update() 函数，允许 CPU 处理更新逻辑或管理状态更改等任务。

Component 还包含 Draw() 函数，当拥有此 Component 的 SceneObject 或 SceneActor 作为 Knight 渲染过程的一部分调用其自身的 Draw() 函数时，将调用该函数。

代码实现在 BillboardComponent.cpp 中。在以下代码片段中，我们使用 billup 向量 {0,1,0} 作为默认值来渲染 Y 轴对齐广告牌。但是，如果设置为 SCREEN_ALIGNED，我们将从视图矩阵获取 up 向量。我们需要使用 raylib 的 DrawBillboardPro() 函数来绘制广告牌，以便可以正确控制对齐方式的指定：

```
void BillboardComponent::Draw()
{
    Vector3 billup = { 0, 1, 0 };
    SceneCamera* pSC = this->SceneActor->GetMainCamera();
    if (pSC != NULL) {
        if (AlignType == SCREEN_ALIGNED) {
            Matrix matView = rlGetMatrixModelview();
            billup = { matView.m1, matView.m5, matView.m9 };
        }
    }
    DrawBillboardPro(*pSC->GetCamera3D(), texture, source, this->SceneActor->Position, billup, size, origin, 0, tint);
}
```

如果不知道当前摄像机朝向哪里，广告牌将无法工作。因此，我们将从附加此广告牌组件的 SceneActor 获取它。Knight 使用 raylib 的便捷 API DrawBillboardPro() 来绘制广告牌。我们需要提供摄像机信息、位置、缩放和着色颜色。

由于 Knight 自动处理场景中所有组件的渲染，因此无需像之前其他演示项目那样在主应用程序类中显式调用其 Draw() 函数。我们只需处理广告牌 SceneActor 和 BillboardComponent 的创建，并在 Demo7Billboard.cpp 的 Start() 函数中设置初始值。

在本示例中，我们希望在随机位置创建 100 个广告牌。为此，我们可以使用标准库的随机数生成器 uniform_real_distribution，如下所示：

```
std::random_device rd;
std::mt19937 gen(rd());
std::uniform_real_distribution<float> dist(-5.0f, 5.0f);
```

上述代码将为我们准备一个随机数分布器 dist，它生成 [-5,5] 之间的随机值。让我们看看代码实现：

```
for (int i = 0; i < 100; i++) {
    SceneActor* imposter = _Scene->CreateSceneObject<SceneActor>("Billboard Object");
    imposter->Scale = Vector3{ 1, 1, 1 };
    imposter->Position = Vector3{ dist(gen), 0.5f, dist(gen) };
    imposter->Rotation = Vector3{ 0, 0, 0 };
    BillboardComponent* billboard = imposter->CreateAndAddComponent<BillboardComponent>();
    //initialize billboard
    billboard->texture = billboardImage;
    // Entire billboard texture, source is used to take a segment from a larger texture.
    billboard->source = { 0.0f, 0.0f, (float)billboard->texture.width, (float)billboard->texture.height };
}
```





```cpp
billboard->size = { billboard->source.width / billboard->source.height,
1.0f };
billboard->origin = Vector2Scale(billboard->size, 0.5f);
billboard->blendingMode = BLEND_ADDITIVE;
billboard->renderQueue = Component<RenderQueueType>::AlphaBlend;
imposters.push_back(imposter);
}
```

在上面的示例中，我们首先创建了一个名为 imposter 的空 SceneActor，然后创建并向 SceneActor 添加了一个 BillboardComponent。现在它已成为场景的一部分。Scene 类会自动处理所有 SceneActor 的更新和渲染。

一个重要的设置是上面代码示例中的混合模式。现在正是回顾我们在第 4 章中学习过的各种混合模式的好时机。为了获得更明亮、更闪亮的效果，我们使用加法混合模式。对于其他效果，例如雨滴或漂浮的灰尘，我们可以使用乘法混合。

尽管许多 3D 游戏中大量使用了广告牌，但它们并非没有缺点：

- **缺乏深度**：由于它们是平面的，广告牌无法从所有角度准确传达深度，近距离观察或从侧面看时可能会很明显。
- **细节有限**：广告牌最适合远处的物体或效果；近距离观察时，3D 的错觉可能会破裂。
- **过度绘制**：使用许多重叠的广告牌（例如在密集的粒子效果中）可能会导致过度绘制，这可能会影响性能。

然而，广告牌渲染仍然是一种有效的技术，并广泛用于 3D 游戏场景中。广告牌一个特别流行的用例是渲染粒子效果。我们将在下一节中探讨其实现。

## 使用粒子系统渲染视觉效果

在许多游戏场景中，我们渲染和管理大量的广告牌来创建爆炸（由多个火焰四边形组成）、雨滴或水花等效果——通常涉及数百或数千张小图像。这些效果通常依赖于粒子系统，这是一个管理器类，用于随时间生成、动画化和回收单个粒子。

实现视觉惊艳效果的基本概念在于如何以数学和程序化的方式对关键属性进行动画处理。这些粒子的常见关键属性包括但不限于以下内容：

| 属性 | 描述 |
|---|---|
| position | 每个粒子的位置可能会因物理（风、重力等）、数学公式（爆炸、魔法攻击）或手动创建的路径而改变——通常会结合所有这些方法。 |
| velocity | 一个 3D 向量 (x, y, z)，定义粒子的路径。例如，(1,0,0) 沿 X 轴移动，而 (0,1,0) 向上移动。 |
| initialColor | 这是粒子在创建时的色调。其他属性（例如 dimSpeed 浮点属性）通常控制这种颜色随时间的褪色方式。 |
| initialSpeed | 这设置了粒子沿其速度的移动速率，受风或水阻力等因素的影响。 |
| lifetime | 生命周期是粒子保持活动状态的持续时间。一旦过期，粒子就会消失，新的粒子可能会生成以维持效果。 |

表 7.2 - 用于对粒子进行动画处理的常见示例属性

现代游戏引擎提供了一大套可用于微调最复杂效果的属性。它们甚至允许粒子与场景中的其他物理对象交互——例如允许粒子在地面上弹跳，或受到游戏世界重力的影响，等等。

## 实现粒子动画效果

Demo7Particle 演示了将数千个广告牌用作喷泉状粒子效果的用法（参见图 7.3）。同样，我们将粒子系统实现为一个组件，以便以后可以重复使用。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_241_0.png)

图 7.3 - 使用广告牌渲染粒子

让我们从单个粒子的定义开始（在 ParticleComponent.h 中）：

```cpp
struct Particle { // Struct to represent a particle
    Vector3 position; // position in 3D world
    Vector3 velocity; // the moving velocity
    float life; // Remaining life of the particle
    float maxlife; // Total life duration of the particle
    Color color; // Particle color
};
```

在这个代码片段中，每个粒子都定义为一个 C++ 结构体 Particle，其中包含对其进行动画处理所需的属性。

这里是作为每个粒子效果管理类的新组件：

```cpp
class ParticleComponent : public Component {
public:
    bool CreateFromFile(const char* path, int maxp, Vector3 v, Color ic = WHITE, Vector3 isp = {0,0,0});
    void Update(float deltaTime) override;
    void Draw(void) override;

protected:
    int maxParticles = 500;
    Vector3 offset = Vector3{ 0,0,0 };
    Color initialColor = Color{255,255,255,255};
    Vector3 initialSpeed = Vector3{0,0,0};
    Texture2D texture = { 0 };
    std::vector<Particle> particles;
    virtual void EmitParticles(float deltaTime);
};
```

每个粒子流都有一个 particles 数组（声明为 vector）来存储所有活动粒子。maxParticles 的默认值设置为 500，以控制每个粒子系统可以生成多少个粒子。

ParticleComponent.cpp 中的虚函数 EmitParticles() 是控制在需要时如何生成新粒子的控制器：

```cpp
void ParticleComponent::EmitParticles(float deltaTime) {
    int particlesToEmit = 5; // Emit rate
    Vector3 origin = Vector3Add(_SceneActor->Position, offset);
    for (int i = 0; i < particlesToEmit && particles.size() < maxParticles; i++) {
        Particle particle;
        particle.position = origin;
        // Random velocity with some upward direction
        particle.velocity.x = (float(rand()) / RAND_MAX - 0.5f) * 2.0f;
        particle.velocity.y = (float(rand()) / RAND_MAX) * 2.0f + 2.0f; // Upward velocity
        particle.velocity.z = (float(rand()) / RAND_MAX - 0.5f) * 2.0f;
        Vector3Add(particle.velocity, initialSpeed);
        particle.life = particle.maxLife = 2.0f + float(rand()) / RAND_MAX * 2.0f; // Life in seconds
        particle.color = initialColor; // Initial color
        particles.push_back(particle);
    }
}
```

在上面的代码片段中，每帧新粒子的创建被限制为最多 5 个新粒子，如果达到最大粒子数，则不会创建新粒子。

注意 在前面的代码中，您也可以将变量 particlesToEmit 设为粒子系统的可配置属性。

所有粒子的生成位置都基于原始变量。它是 SceneActor 的位置加上一个偏移变量。这为调用者代码指定的特定位置生成粒子提供了灵活性。

当您需要在相对于 SceneActor 位置的指定位置生成粒子，并且偏移变量可能随时间变化时，这非常有用。例如，如果您有一个玩家角色，一个由 SceneActor 的 3D 角色模型表示的法师，您可以在每一帧计算法师右手的偏移位置，并添加一个火球粒子效果，该效果将始终附着在法师角色的右手上。

接下来，我们在 Update() 函数中对粒子进行动画处理：

```cpp
void ParticleComponent::Update(float deltaTime)
{
    for (auto& particle : particles) {
        // Update particle position based on velocity
        particle.position.x += particle.velocity.x * deltaTime;
        particle.position.y += particle.velocity.y * deltaTime;
        particle.position.z += particle.velocity.z * deltaTime;

        // Apply gravity
        particle.velocity.y = - 9.8f * deltaTime;

        // Decrease particle life
        particle.life -= deltaTime;
        float lifeRatio = particle.life / particle.maxLife;

        // Fade out as life decreases
        particle.color.a = static_cast<unsigned char>(255 * lifeRatio);
    }
}
```

Update() 函数负责根据粒子的速度计算所有粒子的新位置，对垂直速度应用重力，并按 deltaTime 更新生命。粒子在生命周期结束时逐渐淡出，方法是计算粒子颜色的 alpha 分量。

对于达到生命周期时长限制的粒子，它们在这里被回收：

```cpp
// Remove dead particles
particles.erase(remove_if(
    particles.begin(), particles.end(),
    [](const Particle& p){return p.life<=0;}),
    particles.end());
```

当一些粒子被移除时，我们可能需要生成一些新粒子：

```cpp
// Emit new particles
EmitParticles(deltaTime);
}
```

在前面的代码片段中，一些粒子达到了生命周期的末端并被移除，但我们将继续发射新粒子，因此粒子总数不会减少到零。

## 多通道渲染效果

在第 6 章中，我们学习了如何使用材质来获得更真实的光照效果以及法线贴图等技术。现在，让我们深入探讨如何使用阴影来实现更高的真实感。然而，我们需要学习一种新的渲染技术，即多次渲染同一对象，但每次渲染通道使用不同的设置。阴影是需要使用多通道渲染的图形效果之一。

## 渲染阴影

阴影增加了深度、真实感和空间感，但计算成本高昂。一种常见的方法是阴影贴图，它使用深度纹理来检查表面上的每个点是否被光源照亮或被物体遮挡。这种方法需要理解光线、投射阴影的物体和接收阴影的表面之间的关系。

与一次性生成所有先前项目最终图像的单通道渲染不同，实时投射阴影通常需要每帧多次通道——一次从光源的角度构建阴影贴图，然后再从相机的视角进行一次。这种多通道渲染也是泛光或运动模糊等效果的基础。





阴影映射就是这样一种技术，通常分为两个主要的渲染通道，我们将在后续章节中进行探讨。

## 阴影贴图创建（第一通道）

第一个渲染通道有时被称为光照通道，它涉及从光源将场景渲染到名为阴影贴图的深度纹理中：

- 从光源的视角渲染场景，并将每个片段相对于光源的深度存储在阴影贴图（一种深度纹理）中。
- 这个阴影贴图记录了光源到场景中任何物体在每个点上的最近距离，本质上是从光源视角捕捉场景的一个*快照*。

## 阴影应用（第二通道）

这是基于第一个渲染通道产生的深度信息来渲染阴影的实际通道。它包括以下步骤：

- 与之前一样，从摄像机的视角渲染场景。
- 对于每个片段（像素），将其位置转换到光源的坐标空间：将片段从光源视角的深度与阴影贴图中对应的值进行比较。如果片段的深度*大于*阴影贴图中存储的深度，则表示该片段位于另一个物体之后，因此处于阴影中。如果片段的深度*等于*或*小于*阴影贴图中的深度，则它对光源可见，因此被照亮。

Demo7PCFShadow 项目在 Knight 中实现了一种阴影映射算法。由于此过程需要渲染两次场景——使用不同的摄像机、着色器和设置——我们使用 Knight 中的 SceneRenderPass 类来处理这种多通道渲染。

## 使用 Knight 的 SceneRenderPass 类

SceneRenderPass 类负责管理使用特定设置（如摄像机、光源、着色器、纹理等）渲染场景所涉及的所有详细任务。它确保为特定渲染通道准备好所有必要的设置和资源。基类结构如下：

```cpp
class SceneRenderPass{
public:
	virtual bool Create(Scene *sc) = 0;
	virtual void Release() = 0;
	virtual void BeginScene(SceneCamera *cam = NULL) = 0;
	virtual void Render();
	virtual void EndScene() = 0;
	virtual void BuildRenderQueue(SceneObject *pR, Shader* pShaderOverride = nullptr);
	virtual void ClearRenderQueue();
protected:
	RenderQueues renderQueue;
	Scene* pScene = NULL;
	SceneCamera* pActiveCamera = NULL;
};
```

对于任何特定的渲染通道，你都应该通过重写默认的 Create() 函数来初始化和加载所需资源（如着色器、纹理和其他设置）。同样，请确保通过重写 Release() 函数来删除和释放这些资源。

BeginScene() 函数是你为渲染通道准备所有必要设置和资源的地方。它还允许你传递一个可选的 SceneCamera，如果你需要覆盖场景的默认主摄像机。

真正的精妙之处在于 BuildRenderQueue() 函数。该函数默认由 BeginScene() 调用，用于构建本通道需要渲染的组件列表。它提供了以下灵活性：

- 分离不同类型的组件：例如，透明对象通常根据其距离摄像机的距离进行排序渲染，从最远的物体开始，以确保正确的透明度渲染。
- 仅选择所需的组件：而不是渲染所有组件，你可以仅包含当前通道所需的组件。

Render() 函数的默认实现会遍历所有组件列表并按顺序渲染它们。

SceneRenderPass 类是管理需要使用不同设置多次渲染同一场景的理想解决方案。通过封装单个渲染通道的细节，它防止你的 Knight 应用程序类被各种摄像机、纹理和着色器设置混杂在一起而变得臃肿。

## 实现阴影映射的深度渲染通道

渲染阴影效果的第一步是定义将投射阴影的光照数据结构：

```cpp
class ShadowSceneLight : public SceneActor
{
public:
    ShadowSceneLight(Scene* Scene, const char* Name = nullptr);
    bool Update(float ElapsedSeconds) override;
    virtual void SetLight(Vector3 dir, Color col);
    // Record the light matrices for future use!
    Matrix lightView = { 0 };
    Matrix lightProj = { 0 };
    Matrix lightViewProj = { 0 };
    Vector3 lightDir = { 0 };
    Color lightColor = WHITE;
    float ambient[4] = { 0.1f, 0.1f, 0.1f, 1.0f };
};
```

在前面的代码片段中，我们声明了一个新类 ShadowSceneLight，它继承自常见的 SceneActor 基类。因此，它就像游戏场景中的所有其他 SceneActor 类一样工作，并且还保存额外的光照信息。

在主 Knight 应用程序类中，我们需要创建两个派生的 SceneRenderPass 类来处理前面描述的两个渲染通道。这在 Demo07PCFShadow.cpp 中实现：

```cpp
ShadowMapRenderPass* pShadowMapRenderer = nullptr;
DepthRenderPass* pDepthRenderer = nullptr;
//...
sceneLight = _Scene->CreateSceneObject<ShadowSceneLight>("Light");
pDepthRenderer = new DepthRenderPass(sceneLight);
pDepthRenderer->Create(_Scene);
pShadowMapRenderer = new ShadowMapRenderPass(sceneLight, pDepthRenderer->shadowMap.depth.id);
pShadowMapRenderer->Create(_Scene);
```

在这个代码片段中，DepthRenderPass 和 ShadowMapRenderPass 都访问 sceneLight 类。

第一个渲染通道，即深度渲染通道，在 DepthRenderPass 类中实现。该通道从光源的视角渲染场景，以生成深度纹理图（表示光源与每个像素之间的相对距离），利用第 5 章介绍的渲染到纹理功能。对于这个渲染通道，我们只关心每个像素的深度信息，而不是颜色分量（RGB）。因此，渲染目标纹理被创建为深度纹理，而不是带有颜色分量的完整纹理图（例如第 4 章介绍的 RGBA 纹理）。

使用一个自定义片段着色器 shadow_depth.fs，它只渲染深度信息，不渲染其他内容：

```glsl
#version 330
void main() {
    gl_FragDepth = gl_FragCoord.z; //Save depth value
}
```

这个深度渲染通道在 DepthRenderPass.cpp 中实现。以下是重写的 Create() 函数：

```cpp
bool DepthRenderPass::Create(Scene* sc)
{
    __super::Create(sc);
    depthShader = LoadShader(NULL, "shadow_depth.fs");
    shadowMap = LoadShadowmapRenderTexture(SHADOWMAP_RESOLUTION, SHADOWMAP_RESOLUTION);
    lightCam.position = Vector3Scale(light->lightDir, -15.0f);
    lightCam.target = Vector3Zero();
    lightCam.projection = CAMERA_ORTHOGRAPHIC;
    lightCam.up = Vector3{ 0.0f, 1.0f, 0.0f };
    lightCam.fovy = 20.0f;
    return true;
}
```

对于这个深度渲染通道，LoadShader() 函数的第一个参数是 NULL，因为我们将使用 raylib 的默认顶点程序。我们还创建了一个用于渲染的摄像机。光照摄像机的位置将在每个帧中稍后设置为光源的位置，因此我们在这里不为 lightCam 分配位置。

我们还需要一个离屏渲染缓冲区来存储渲染的深度信息。创建 RenderTexture2D 对象作为渲染缓冲区的代码在 DepthRenderPass::LoadShadowmapRenderTexture() 中实现：

```cpp
RenderTexture2D DepthRenderPass::LoadShadowmapRenderTexture(int width, int height)
{
    RenderTexture2D target = { 0 };
    target.id = rlLoadFramebuffer(); //Load an empty framebuffer
    target.texture.width = width;
    target.texture.height = height;
    if (target.id > 0)
    {
        rlEnableFramebuffer(target.id);
        //Create depth texture. Don't need a color texture
        target.depth.id = rlLoadTextureDepth(width, height, false);
        target.depth.width = width;
        target.depth.height = height;
        target.depth.format = 19;
        target.depth.mipmaps = 1;
        // Attach depth texture to FBO
        rlFramebufferAttach(target.id, target.depth.id, RL_ATTACHMENT_DEPTH, RL_ATTACHMENT_TEXTURE2D, 0);
        // Check if fbo is complete with attachments (valid)
        if (rlFramebufferComplete(target.id)) TRACELOG(LOG_INFO, "FBO: [ID %i] Framebuffer object created successfully", target.id);
        rlDisableFramebuffer();
    } else return { 0 };
    return target;
}
```





前面的代码片段使用了一些底层 raylib API 来创建一个自定义的 RenderTexture2D 对象，该对象仅包含一个深度纹理。不幸的是，raylib 没有为创建仅深度的 RenderTexture2D 对象提供方便的封装，因此我们需要按照以下步骤手动创建一个以满足我们的目的：

- 1. 底层 API rlLoadFramebuffer() 从 OpenGL 图形驱动程序分配一个空帧缓冲区。
- 2. rlLoadTextureDepth() API 分配一个存储深度值的 GPU 纹理。
- 3. 使用 rlFramebufferAttach() 将刚创建的深度缓冲区与帧缓冲区对象关联。

现在我们有了一个仅包含深度缓冲区的自定义 RenderTexture2D 对象。我们准备好进行一些渲染了！

深度渲染通道在 Demo7PCFShadow.cpp 的 DrawOffscreen() 中执行：

```cpp
void Demo7PCFShadow::DrawOffscreen()
{
    pDepthRenderer->BeginShadowMap(_scene);
    pDepthRenderer->BeginScene();
    pDepthRenderer->Render();
    pDepthRenderer->EndScene();
    pDepthRenderer->EndShadowMap();
}
```

DepthRenderPass.cpp 中的 BeginShadowMap() 函数准备渲染缓冲区纹理，并使用另一个 Camera3D 对象 lightCam，该对象从光线方向观察场景。

让我们看看它的作用：

```cpp
void DepthRenderPass::BeginShadowMap(Scene* sc, SceneCamera* pOverrideCamera)
{
    BeginTextureMode(shadowMap);
    ClearBackground(WHITE);
    BeginMode3D(lightCam);
    pLight->lightView = rlGetMatrixModelview();
    pLight->lightProj = rlGetMatrixProjection();
}
```

第一个渲染通道完成后，我们获得了一个存储光源视角下“深度”值的深度图。现在可以进行下一个渲染通道了。

## 实现阴影映射的阴影渲染通道

深度渲染通道完成后，第二个通道需要前一个通道生成的离屏深度缓冲区。这在第二个场景渲染通道类 ShadowMapRenderPass 的重写 BeginScene() 函数中处理，该类在 ShadowMapRenderPass.cpp 中实现：

```cpp
void ShadowMapRenderPass::BeginScene(SceneCamera* pOverrideCamera)
{
    pLight->lightViewProj = MatrixMultiply(pLight->lightView, pLight->lightProj);
    SetShaderValueMatrix(shadowShader, lightVPloc, pLight->lightViewProj);
    //Make shadow map referenced texture as 5th texture, the first four textures are commonly used by other effects
    int slot = 4;
    rlActivateTextureSlot(slot);
    rlEnableTexture(depthTextureId);
    rlSetUniform(shadowMapLoc, &slot, SHADER_UNIFORM_INT, 1);
    pScene->_CurrentRenderPass = this;
    pActiveCamera = pScene->GetMainCameraActor();
    if (pOverrideCamera == nullptr)
        pActiveCamera = pOverrideCamera;
    BuildRenderQueue(pScene->SceneRoot, &shadowShader);
}
```

在前面的代码片段中，我们在第 5 个纹理插槽（值 = 4）中启用深度纹理。由于大多数图形应用程序通常使用前四个插槽，将其分配给第五个插槽通常是安全的。

这次，我们使用通常的活动主相机进行渲染，但使用一个新的阴影映射顶点程序（在 shadowmap.vs 中）。

顶点程序很简单。它计算 gl_Position 并将以下属性传递给片段着色器：

```glsl
out vec3 FragPosition; //world position of the vertex
out vec2 FragTexCoord; //texture uv coordinates
out vec4 FragColor; //vertex color (if any)
out vec3 FragNormal; //normal in world space
```

实际的重量级部分在片段程序中（在 shadowmap.fs 中）。片段程序依赖于从主应用程序类作为 uniform 传递的以下信息：

```glsl
uniform vec3 lightDir; //Light direction
uniform vec4 lightColor; //color
uniform vec4 ambient; //the ambient light
uniform vec3 viewPos; //the camera position
uniform mat4 lightVP; //Light source view-projection matrix
uniform sampler2D shadowMap; //the depth texture in 1st pass
uniform int shadowMapResolution; //size of depth texture
```

由于场景中仍然存在方向光，第一个任务仍然是计算光照：

```glsl
vec3 lightDot = vec3(0.0);
vec3 viewD = normalize(viewPos - fragPosition);
vec3 specular = vec3(0.0);
vec3 normal = normalize(fragNormal);
vec3 l = -lightDir;
float NdotL = max(dot(normal, l), 0.0);
lightDot += lightColor.rgb*NdotL;
float specCo = 0.0;
if (NdotL > 0.0) specCo = pow(max(0.0, dot(viewD, reflect(-l, normal))), 16.0);
specular += specCo;
finalColor = (texelColor*((colDiffuse + vec4(specular, 1.0)))*vec4(lighting, 1.0));
```

在着色器中，我们通过比较深度值来确定每个像素是否对光源可见。如果另一个物体遮挡了光线，我们知道该像素位于阴影内。

以下代码将世界空间位置转换为光源相机的裁剪空间。这使我们能够确定顶点从光源的角度可见的位置：

```glsl
// Find out the position in lighting camera space
vec4 fragPosLightSpace = lightVP * vec4(fragPosition, 1);
// Perform the perspective division
fragPosLightSpace.xyz /= fragPosLightSpace.w;
```

由于光源相机的裁剪空间范围为 -1 到 1，这与纹理图的 UV 坐标范围 0 到 1 不同。为了解决这个问题，我们需要平移和缩放值范围，使纹理图采样器能够定位到对应位置的深度值：

```glsl
// Transform from [-1, 1] range to [0, 1] range
fragPosLightSpace.xyz = (fragPosLightSpace.xyz + 1.0f) / 2.0f;
vec2 sampleCoords = fragPosLightSpace.xy;
```

现在我们可以使用纹理图采样器来获取深度值：

```glsl
float sampleDepth = texture(shadowMap, sampleCoords).r;
float curDepth = fragPosLightSpace.z;
if (curDepth > sampleDepth)
finalColor = vec4(0.0, 0.0, 1.0);
```

通过将当前像素的深度与存储的深度进行比较，我们可以确定像素是否在阴影中。如果当前深度大于存储的深度，这意味着顶点被另一个物体阻挡，无法被光源看到：

```glsl
if (curDepth > sampleDepth)
finalColor = vec4(0, 0, 0, 1); //under shadow
```

在运行 Demo7PCFShadow 项目之前，我们想对代码中的一行进行一个小的临时更改。我们想向您展示如何改进相同的阴影映射片段程序，并在过程中修复一些问题。

现在让我们打开 ShadowMapRenderPass.cpp。在 Create() 函数中，我们使用 LoadShader() 默认加载片段程序 shadowmap-pcf.fs。

我们有 3 个不同版本的相同片段程序：

- shadowmap.fs：首次尝试渲染阴影，但带有不需要的视觉缺陷。
- shadowmap-bias.fs：改进版本，用于修复阴影痤疮效果。
- shadowmap-pcf.fs：带有软阴影渲染的最终版本。

让我们更改为片段程序的第一个版本 shadowmap.fs，如下所示：

```cpp
shadowShader = LoadShader(".../.../resources/shaders/glsl330/shadowmap.vs",
".../.../resources/shaders/glsl330/shadowmap.fs");
```

现在我们得到了第一个可用的阴影映射演示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_254_0.png)

图 7.4 - 带有痤疮效果的阴影映射

是的！我们现在看到了阴影，但所有物体表面都出现了非常奇怪的黑色三角形条带。

然而，这种奇怪的伪影，称为 **阴影痤疮**，是由深度计算中的精度错误引起的。缓解此问题的常见技术是应用偏差值。

Shadowmap-bias.fs 是我们应用偏差以缓解精度错误的第二个实现。确定此偏差有几种方法，最常见的是 **斜率缩放偏差**——与表面法线和光线方向之间的角度成比例的偏差：

```glsl
float bias = max(0.0002 * (1.0 - dot(normal, l)), 0.00002) + 0.0001;
```

然后，将深度值与偏差进行比较：

```glsl
if (curDepth - bias > sampleDepth)
finalColor = vec4(0, 0, 0, 1);
```

现在请打开 ShadowMapRenderPass.cpp，并在第 17 行将片段程序 shadowmap.fs 替换为 shadowmap-bias.fs：

```cpp
shadowShader = LoadShader(".../resources/shaders/glsl330/shadowmap.vs",
".../resources/shaders/glsl330/shadowmap-bias.fs");
```

保存更改并再次运行项目。现在看起来好多了：



![](img/175d555d71dc6eb73bedfa229b3f8dfe_255_0.png)

图 7.5 – 阴影边缘过于锐利

目前阴影的边缘看起来过于锐利，这会使其显得不自然。为了提升视觉质量，我们可以软化阴影边缘。

## 软化阴影边缘

在实时应用中，一种常用的技术是使用百分比更近过滤（Percentage-Closer Filtering，PCF）阴影贴图来软化阴影边缘。这种方法会将当前像素的阴影值与其相邻像素的阴影值进行平均。

在此实现中，我们将中心像素及其周围的 8 个像素进行平均，总共涉及 9 个像素。代码需要使用双重循环进行优化：

```glsl
vec2 texelSize = vec2(1.0f / float(shadowMapResolution));
for (int x = -1; x <= 1; x++)
for (int y = -1; y <= 1; y++) {
float sampleDepth = texture(shadowMap, sampleCoords + texelSize *
vec2(x, y)).r;
if (curDepth - bias > sampleDepth) shadowCounter++;
}
finalColor = mix(finalColor, vec4(0,0,0,1), float(shadowCounter) /
float(numSamples));
```

这里，我们使用内置的 mix() 函数来插值最终颜色，从而产生平滑的阴影边缘。

现在打开 ShadowMapRenderPass.cpp，并在第 17 行将片段程序 shadowmap-bias.fs 替换为 shadowmap-pcf.fs：

```cpp
shadowShader = LoadShader(".../resources/shaders/glsl330/shadowmap.vs",
".../resources/shaders/glsl330/shadowmap-pcf.fs");
```

保存更改并再次运行项目，你现在可以看到阴影边缘有了很大改善——代价是需要额外采样 8 个像素并对它们进行平均。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_256_0.png)

图 7.6 – 使用百分比更近过滤算法软化阴影

在示例项目 Demo7PCFShadow 中，我们还在屏幕右侧渲染了深度纹理的调试视图。你也可以使用 I、J、K 和 L 键移动光源，观察不同的阴影效果。

PCF 阴影贴图算法有以下直接优势：

- 灵活：PCF 适用于多种类型的光源（方向光、点光源和聚光灯）。
- 实时性能：它相对快速且高效，适用于视频游戏等实时应用。

然而，阴影贴图并非完美无缺：

- 走样：低分辨率贴图或大面积阴影区域可能会引入锯齿边缘；像 PCF 这样的技术有助于软化它们。
- 透视伪影：靠近相机但远离光源的物体可能会因非均匀深度采样而出现扭曲。级联阴影贴图（Cascaded Shadow Maps，CSMs）通过将阴影贴图分割为多个段落来缓解此问题，从而提供更精确的细节。

由于其灵活性和与各种光源类型的兼容性，阴影贴图被广泛使用，尽管它存在走样和精度问题等局限性，需要额外的技术来缓解。尽管存在这些挑战，阴影贴图仍然是实时 3D 渲染中最流行、最实用的阴影技术之一。

至此，我们已探讨了适用于场景中单个元素（如玩家角色、道具和建筑）的渲染技术。现在，我们将扩大范围，学习处理地形所需的渲染技术。

## 创建大型室外景观

在 3D 游戏开发中，有几种常用方法来创建 3D 景观。对于相对较小的地形，可以直接将其建模为 3D 对象。小地形的渲染与渲染游戏中的其他对象没有区别。本节将重点介绍创建和渲染更大型室外地形。

让我们从简单的入手：与其手动构建 3D 地形模型，不如使用一张平面图像来生成起伏不平的 3D 地形。这种技术称为高度映射。

## 高度映射 3D 地形

高度映射 3D 地形使用一张 2D 灰度图像来设置表面高度：每个像素的亮度定义了对应网格顶点的高度，如图 7.7 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_258_0.png)

图 7.7 - 高度图使用灰度值表示高度

在图 7.7 中，较亮的像素代表更高的海拔，较暗的像素代表更低的海拔。通过缩放这些值，你可以调整垂直夸张程度。这种方法既高效又流行，适用于逼真的地形，因为它可以从简单的数据结构生成复杂的形状。

示例项目 Demo7HMap 实现了高度映射地形。

HMapTerrainModelComponent.h 中的以下代码将地形设为一个组件，以便我们以后可以重复使用：

```cpp
class HMapTerrainModelComponent : public Component
{
public:
    HMapTerrainModelComponent();
    ~HMapTerrainModelComponent();
    bool CreateFromFile(Vector3 terrainDimension, Vector2 texTileSize, const char* pHeightmapFilePath, const char* pTerrainTexturePath);
    void Update(float ElapsedSeconds) override;
    void Draw() override;
    Image heightMapImage;
    Model model;
    Mesh mesh;
    Color tint = WHITE;
    friend SceneActor;
protected:
    Mesh GenMeshHeightmapEx(Image heightmap, Vector3 size, Vector2 texPatchSize);
};
```

该组件在 HMapTerrainModelComponent.cpp 中实现。CreateFromFile() 函数将图像文件中的高度图加载到 Image 对象 heightMapImage 中。我们将使用此高度图来创建实际的 3D Mesh 对象，以构建我们的 3D 地形 Model 对象。

在这个项目中，我们将构建一个部分由 raylib 支持的地形功能，因此我们会尝试根据需求对其进行定制，同时仍然充分利用 raylib。首先要做的是创建地形。它在 CreateFromFile() 中实现，以下是一个简化版本（已移除一些错误检查代码）：

```cpp
bool HMapTerrainModelComponent::CreateFromFile(Vector3 terrainDimension,
Vector2 texFileSize, const char* pHeightmapFilePath, const char* pTerrainTexturePath)
{
    heightMapImage = LoadImage(pHeightmapFilePath);
    Texture2D texture = LoadTextureFromImage(heightMapImage);
    mesh = GenMeshHeightmapEx(heightMapImage, terrainDimension,
    texFileSize);
    model = LoadModelFromMesh(mesh);
    model.materials[0].maps[MATERIAL_MAP_DIFFUSE].texture =
    LoadTexture(pTerrainTexturePath);
    return true;
}
```

在上述片段中，代码最重要的部分在于我们的自定义函数 GenMeshHeightmapEx()。raylib 已经提供了一个方便的函数 GenMeshHeightmap()，我们最初在该项目的首个实现中使用了它。然而，存在一个局限性：GenMeshHeightmap() 生成的纹理坐标是为覆盖整个地形的单个大纹理设计的。

这种方法对于快速的高度图地形演示来说没问题，但在缩放地形尺寸时会带来显著的缺点。随着地形尺寸增大，单个纹理会被拉伸和模糊，降低视觉质量，如图 7.8 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_260_0.png)

图 7.8 - 如果缩放地形尺寸，地形纹理会变得模糊

为了解决这一局限性，需要一个更灵活的实现——即提供对纹理平铺的控制。为了实现这一点，我们提供了自己的实现 GenMeshHeightmapEx()，它克服了这一局限性，并为更大的地形提供了对纹理映射的更精细控制。

与 raylib 提供的原始函数相比，关键区别在于添加了一个用于控制纹理补丁大小以进行平铺的参数。这允许在地形表面平铺可重复的纹理，而不是为整个地形使用单个大纹理。因此，纹理质量受地形尺寸变化的影响要小得多。

以下是 Demo7HeightMap 项目中 HMHeightmapModelComponent.cpp 对原始函数所做更改的重点：

```cpp
Mesh HMHeightmapModelComponent::GenMeshHeightmapEx(Image heightmap,
Vector3 size, Vector2 texPatchSize)
{
#define GRAY_VALUE(c) (((float)(c.r + c.g + c.b)/3.0f)
```





```cpp
Mesh mesh = { };
int mapX = heightmap.width;
int mapZ = heightmap.height;
//...
int px = mapX / (int)texPatchSize.x;
int pz = mapZ / (int)texPatchSize.y;
for (int z = 0; z < mapZ - 1; z++)
for (int x = 0; x < mapX - 1; x++){
// Fill vertices array with data
//...
mesh.texcoords[tcCounter] = (float)x / (px - 1);
mesh.texcoords[tcCounter + 1] = (float)z / (pz - 1);
mesh.texcoords[tcCounter + 2] = (float)x / (px - 1);
mesh.texcoords[tcCounter+3]=(float)(z+1)/(pz - 1);
mesh.texcoords[tcCounter + 4]=(float)(x+1)/(px - 1);
mesh.texcoords[tcCounter + 5] = (float)z / (pz - 1);
mesh.texcoords[tcCounter+6]=mesh.texcoords[tcCounter+4];
mesh.texcoords[tcCounter+7]=mesh.texcoords[tcCounter+5];
mesh.texcoords[tcCounter+8]=mesh.texcoords[tcCounter+2];
mesh.texcoords[tcCounter+9]=mesh.texcoords[tcCounter+3];
mesh.texcoords[tcCounter+10]=(float)(x + 1) / (px - 1);
mesh.texcoords[tcCounter+11]=(float)(z + 1) / (pz - 1);
tcCounter += 12; // 6 texcoords, 12 floats
//...
}
UnloadImageColors(pixels); // Unload pixels color data
UploadMesh(&mesh, false);
return mesh;
}
```

补丁大小指定为一个 Vector2，包含 X 轴补丁大小和 Z 轴补丁大小。每个补丁有 6 个顶点（2 个三角形）。我们在前面代码片段的双重 for 循环中手动构建网格数据。

你可以调整纹理补丁大小，使其在你的游戏中看起来更好：

```cpp
HMapTerrainModelComponent* heightMap = pTerrain->CreateAndAddComponent<HMapTerrainModelComponent>();
Vector3 terrainDimension = Vector3(32,8,32);
bool success = heightMap->CreateFromFile(terrainDimension, Vector2( 4, 4 ), ".../resources/textures/heightmap.png", ".../resources/textures/terrain_map.png");
```

我们将地形大小设置为 32x32，并使用了一个铺贴大小为 4x4 的可重复草地纹理：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_262_0.png)

图 7.9 - 通过引入铺贴来提高纹理质量

一个很好的练习是将此扩展，以允许用于地形铺贴的不止一种纹理类型。你可以拥有沙子、河流、草地等纹理的可重复铺贴。

由于我们将地形制作成了标准模型，因此可以使用方便的 DrawModel 函数来渲染地形：

```cpp
void HMapTerrainModelComponent::Draw()
{
 DrawModel(model, this->_SceneActor->Position,1.0f, tint);
}
```

这是使用单个模型创建更大地形的最简单方法。在下一节中，我们将讨论构建更大地形的各种方式。

## 使用细节层次（LOD）渲染地形

想象一下，在开放世界 MMORPG 中探索一片广阔、令人惊叹的 3D 地形，延伸至视线所及之处。起伏的丘陵、高耸的山脉和深邃的山谷——所有这些都以惊人的细节呈现。现在想象一下，你的电脑试图不断绘制整个景观中每一块微小的岩石、每一根草叶和每一颗卵石。结果是什么？即使是非常强大的现代硬件，也会变得迟缓、无响应，一团糟。

好吧，秘密在于你甚至不需要全部绘制它们。这时，细节层次（LOD）就派上用场了。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_263_0.png)

图 7.10 - 即使在大型开放世界游戏中，只有主角附近的景观才重要（由作者使用 ChatGPT 创建）

看看图 7.10 中那个虚构的开放世界游戏，玩家角色面对着广阔的景观。只有靠近玩家角色的那些树木才需要是真正的 3D 对象。对于远处的树木，甚至是山脉，与其使用真正的 3D 模型，不如使用广告牌（billboard），广告牌在本章开头介绍过。这显著减少了 GPU 需要渲染的三角形数量。地形也是如此。我们只需要以最高细节渲染靠近玩家角色的地形。远处的地形可以使用较少的细节进行渲染。

LOD 是一种根据 3D 模型与观看者的距离动态调整其复杂度的技术。当扩展以渲染更大的地形和包含众多对象和效果的更复杂场景时，这种方法至关重要。LOD 允许根据远处地形补丁与摄像机的距离，使用更少的三角形和降低的细节来渲染它们。在许多开放世界游戏中，LOD 还通过仅加载并保留当前可见地形所需的细节层次来帮助高效管理内存，从而减少内存占用。

在之前的高度图地形示例中，我们将整个地形作为单个 3D 模型加载到 GPU 中。虽然这种方法适用于小型环境，但不适合需要渲染广阔开放世界地形的游戏。在下一节中，我们将介绍四叉树——一种专门用于高效实现 LOD 的数据结构。

## 使用四叉树实现细节层次

四叉树是一种通过递归将 2D 空间细分为四个象限或区域来划分 2D 空间的树形数据结构。这种结构对于高效管理空间数据特别有用，非常适合表示为 2D 高度图的 3D 地形。

图 7.11 展示了一个四叉树数据结构的示例。树中的每个元素称为节点，每个节点最多可以细分为四个子节点。最顶层的节点作为单一入口点，称为整个四叉树的根节点。遍历始终从根节点开始，向下进行到每个子节点。没有任何子节点的节点被视为叶子节点。

节点的深度表示到达该节点必须遍历的父节点数量。例如，节点 E、F 和 G 的深度为 2，意味着从根节点到这些节点需要进行两层遍历。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_265_0.png)

图 7.11 - 使用四叉树深度表示细节层次

但是，当我们提到 LOD 时，它通常以相反的方式工作。LOD 0 表示最高细节层次或完全细节层次。LOD 1 细节较少，接着是 level 2、level 3 等等。现在回头看图 7.10。假设玩家角色（显示为相机图标）站在地形的右下角，并斜向观察游戏地形的左上角，如图 7.12 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_265_1.png)

图 7.12 - LOD 与四叉树的关系

我们可以观察到，节点 A、B、C 和 D 是离玩家摄像机最近的四个节点。它们应该以最大细节渲染，因此这四个节点的 LOD 为 level 0。节点 E、F 和 G 在摄像机视图中位于节点 A-D 之后，因此可以使用较少的细节进行渲染（level 1 LOD）。节点 H 和 J 距离摄像机视图更远，因此它们的 LOD 为 2。蓝色圆锥形区域表示玩家通过透视摄像机可以看到的范围（视锥体）；我们甚至不需要渲染节点 I，因为从玩家的位置看它是不可见的。我们可以丢弃至少四分之一的地形来节省 GPU 的渲染能力。

在了解如何使用四叉树实现 LOD 的基本思路后，让我们将上述理论应用于 LOD 地形渲染的实现中。

Demo7QuadTreeTerrain 示例项目实现了一个四叉树，以不同的 LOD 渲染整个地形。它重复使用了之前演示中的同一高度图。然而，与之前将整个地形视为单个 3D 模型的方法不同，这次地形的三角形结构是在渲染过程中动态生成的。这种方法通过根据摄像机与不同地形补丁的距离调整细节层次，实现了更高效的渲染，特别是对于大型地形。

第一部分是 Demo7QuadTreeTerrain.cpp 中的主 Knight 应用程序类。我们重写 Create() 函数，在以下代码片段中初始化一个摄像机和一个四叉树地形模型 SceneActor：

```cpp
void Demo7QuadTreeTerrain::Start(){
//... other initialization code
pTerrain = _Scene->CreateSceneObject<SceneActor>("Terrain");
pTerrain->Position = Vector3{ 0.0f, 0.0f, 0.0f };
pTerrain->Scale = Vector3{ 1,1,1 };
pQuadTreeTerrain = pTerrain->CreateAndAddComponent<QuadTreeTerrainModelComponent>();
pQuadTreeTerrain->CreateFromFile(Vector3{ 64, 13, 64 },
Vector2{ 8.0f, 8.0f }, HEIGHTMAP_FILENAME,
TERRAIN_TEXTURE_FILENAME);
pMainCamera = _Scene->CreateSceneObject<FlyThroughCamera>(
"Main Camera");
pMainCamera->SetUp(pTerrain->Position, 30, 20, 20, 45, CAMERA_PERSPECTIVE);
}
```





让我们创建自己的 QuadTreeTerrainModelComponent，就像我们在上一个示例中为 HMapTerrainModelComponent 所做的那样。代码在 QuadTreeTerrainModelComponent.cpp 中组织为三个部分。第一部分很简单：加载灰度图像并将其转换为高度图：

```
bool LoadHeightMapFromImage(const char* fileName)
{
    //file name checking ...
    Image image = LoadImage(fileName);
    // Store actual dimensions from the loaded image
    HeightMapWidth = image.width;
    HeightMapDepth = image.height;
    heightmap.resize(HeightMapWidth * HeightMapDepth);
    for (int z = 0; z < HeightMapDepth; ++z) {
        for (int x = 0; x < HeightMapWidth; ++x) {
            Color pixelColor = GetImageColor(image, x, z);
            heightmap[z * HeightMapWidth + x] = (float)pixelColor.r / 255.0f;
        }
    }
    UnloadImage(image); // Free image data from RAM
    return true;
}
```

与上一个示例类似，这里的主要区别在于高度图存储为范围从 0.0 到 1.0 的归一化浮点值。这种表示方式确保高度数据既紧凑又易于缩放，从而使地形渲染计算更加高效。

与上一个示例最显著的区别在于，我们不再创建具有固定顶点和三角形的模型。相反，要渲染的三角形是由每一帧动态选择的。这意味着三角形集合可能会因帧而异，具体取决于我们将在后续步骤中构建的四叉树的遍历结果。这种方法允许更自适应和高效的渲染，尤其是在大型复杂地形中。

## 为地形构建四叉树

QuadTreeTerrainModelComponent.cpp 的第二部分专注于为我们刚刚创建的高度图地形构建四叉树数据结构。首先是 QuadTreeTerrainModelComponent.h 中的类定义：

```
struct QuadTreeNode {
    BoundingBox bounds;
    QuadTreeNode* children[4];
    Vector2 center;
    float size;
    int depth; // Depth in the tree (0 = root)
    bool isLeaf; // Is this node a leaf?
    QuadTreeNode(BoundingBox b, int d) : bounds(b), depth(d), isLeaf(true)
    {
        for (int i = 0; i < 4; ++i) children[i] = nullptr;
        // Calculate center and size from bounds
        center.x=bounds.min.x+(bounds.max.x-bounds.min.x)/2.0f;
        center.y=bounds.min.y+(bounds.max.y-bounds.min.y)/2.0f;
        size = bounds.max.x - bounds.min.x;
    }
    // Recursive destructor
    ~QuadTreeNode() {
        for (int i = 0; i < 4; ++i) {
            delete children[i]; // recursively delete children
            children[i] = nullptr;
        }
    }
};
```

在上面的类定义中，每个节点记录其自身深度和一个布尔值 isLeaf，以便快速识别叶子节点。让我们看看如何构建四叉树：

```
void BuildQuadtreeNode(QuadTreeNode* node)
{
    // Stop subdividing if max depth is reached
    if (node->depth >= MaxQuadTreeDepth) {
        node->isLeaf = true;
        return;
    }
    // Calculate the size of potential children
    float halfSize = node->size / 2.0f;
    // Stop subdividing if the node's area is very small
    if (halfSize < terrainScale.x || halfSize < terrainScale.z)
    {
        node->isLeaf = true;
        return;
    }
    //If we are here, the node is not a leaf yet and can be subdivided
    node->isLeaf = false;
    // Get parent bounds
    Vector3 min = node->bounds.min;
    Vector3 max = node->bounds.max; // Y component of max is max terrain height
    // Define bounds for the four children
    // Child 0: Top-Left (NW)
    BoundingBox childBounds0 = { {min.x, min.y, min.z}, {min.x + halfSize, max.y, min.z + halfSize} };
    // Child 1: Top-Right (NE)
    BoundingBox childBounds1 = { {min.x + halfSize, min.y, min.z}, {max.x, max.y, min.z + halfSize} };
    // Child 2: Bottom-Left (SW)
    BoundingBox childBounds2 = { {min.x, min.y, min.z + halfSize}, {min.x + halfSize, max.y, max.z} };
    // Child 3: Bottom-Right (SE)
    BoundingBox childBounds3 = { {min.x + halfSize, min.y, min.z + halfSize}, {max.x, max.y, max.z} };
    node->children[0] = new QuadTreeNode(childBounds0, node->depth + 1);
    node->children[1] = new QuadTreeNode(childBounds1, node->depth + 1);
    node->children[2] = new QuadTreeNode(childBounds2, node->depth + 1);
    node->children[3] = new QuadTreeNode(childBounds3, node->depth + 1);
    // Recursively build children
    for (int i = 0; i < 4; ++i) {
        BuildQuadtreeNode(node->children[i]);
    }
}
```

上面代码中最关键的部分是确定当前节点是否为叶子节点（达到最大深度）并正确计算每个子节点的边界框。需要注意的是，四叉树仅在地形初始化过程中构建一次，而不是在每一帧构建。一旦四叉树结构建立，它将保持静态，我们就可以继续高效地渲染地形了。

## 遍历四叉树以进行地形渲染

第三部分是渲染四叉树地形。QuadTreeTerrainModelComponent 的 Draw() 函数是起点：

```
void QuadTreeTerrainModelComponent::Draw()
{
    __super::Draw(); // Call base class draw
    FrustumPlane frustumPlanes[6]; // Array to hold the frustum planes
    NumTriangles = 0;
    SceneActor->GetMainCamera()->ExtractFrustumPlanes(frustumPlanes);
    DrawQuadtreeNode(rootNode, SceneActor->GetMainCamera(), DebugShowBounds, frustumPlanes);
}
```

重要的一部分是，我们通过调用 Knight 的函数 SceneCamera::ExtractFrustumPlanes() 来获取当前主相机的视锥体。然后我们将此相机视锥体数据传递给递归函数 DrawQuadtreeNode()：

```
void DrawQuadtreeNode(QuadTreeNode* node, SceneCamera *pCamera, bool drawBounds, const FrustumPlane frustumPlanes[6])
{
    if (!node) return;
    if (!pCamera->IsBoundingBoxInFrustum(node->bounds, frustumPlanes)) {
    return; // Node is outside the frustum, so skip
    }
}
```

上面的代码调用 Knight 的 SceneCamera::IsBoundingBoxInFrustum() 函数来确定当前节点的边界框是否从相机可见。让我们回到图 7.12。还记得我们提到过节点 I 完全落在主相机的视锥体（浅蓝色区域）之外，可以从渲染中排除吗？这个 SceneCamera 函数测试当前节点的边界框是否可见。如果完全不可见，我们只需跳过其渲染。

代码的下一部分也至关重要，因为它计算主相机与当前节点之间的距离。此距离用于确定当前节点的深度是否符合所需的 LOD。如果深度不足，函数会递归调用自身，传入四个可能的子节点。如果深度合适，则直接调用 DrawTerrainChunk()，它执行实际的渲染任务：

```
Camera3D camera=*pCamera->GetCamera3D(); //get the camera
float dx = camera.position.x - node->center.x;
float dz = camera.position.z - node->center.y; // node->center.y stores the Z-coordinate of the node's center
float distanceToNode = sqrtf(dx * dx + dz * dz);
//LOD Threshold: if distance is greater than node_size * factor, or if it's a leaf, or max depth draw it.
//Otherwise, recurse into children.
float lodThreshold = node->size * LevelOfDetailDistance;
if (node->isLeaf || distanceToNode > lodThreshold || node->depth >= MaxQuadTreeDepth - 1) { // -1 to ensure Leaves at max depth are drawn
    DrawTerrainChunk(node);
    // Optionally draw the bounding box for debugging ...
} else {
    //Recursively draw children
    for (int i = 0; i < 4; ++i) {
        if (node->children[i]) { // Check if child exists
            DrawQuadtreeNode(node->children[i], pCamera, drawBounds, frustumPlanes);
        }
    }
    // Optionally draw bounds of the parent node ...
}
```

最后，下面的代码片段将三角形推送到 GPU 以渲染单个节点：

```
void DrawTerrainChunk(QuadTreeNode* node)
{
//Some check ...
//Calculate the dimensions of the terrain in world space
float worldTotalwidth = HeightMapWidth * terrainScale.x;
float worldTotalDepth = HeightMapDepth * terrainScale.z;
}
```



```
float worldOriginX = -worldTotalWidth / 2.0f;
float worldOriginZ = -worldTotalDepth / 2.0f;
//Convert node's bounds to heightmap grid coordinates
int mapStartX = Clamp((int)roundf((node->bounds.min.x - worldOriginX) /
terrainScale.x), 0, HeightMapWidth - 1);
int mapStartZ = Clamp((int)roundf((node->bounds.min.z - worldOriginZ) /
terrainScale.z), 0, HeightMapDepth - 1);
int mapEndX = Clamp((int)roundf((node->bounds.max.x - worldOriginX) /
terrainScale.x), 0, HeightMapWidth + 1);
int mapEndZ = Clamp((int)roundf((node->bounds.max.z - worldOriginZ) /
terrainScale.z), 0, HeightMapDepth) + 1;
//Ensure there's at least one quad to draw
if (mapEndX < mapStartX || mapEndZ <= mapStartZ)
return;
//Step determines the resolution of this chunk.
int step = 2;
```

与之前的 Demo7HMAP 示例不同，我们直接调用 raylib 的 DrawModel() 来渲染整个地形网格。在以下代码中，我们将使用 raylib 的立即模式低级 API 将原始三角形数据流式传输到 GPU。之所以这样做，是因为每一帧我们只选择少量节点子集进行渲染，因此三角形数据是逐帧动态组装的：

```
rlEnableTexture(terrainTexture.id); // Enable texturing
rlBegin(RL_TRIANGLES); // Start drawing triangles
rlColor4ub(255, 255, 255, 255); // Set vertex color to white to show original texture colors
rlSetTexture(terrainTexture.id); // Bind the texture
for (int z = mapStartZ; z < mapEndZ - step; z += step)
{
for (int x = mapStartX; x < mapEndX - step; x += step){
//Get normalized height values for the four corners
float h1 = GetHeightmapValue(x, z); // Top-Left
float h2 = GetHeightmapValue(x + step, z); // Top-right
float h3 = GetHeightmapValue(x,z+step); //Bottom-Left
float h4 = GetHeightmapValue(x+step,z+step); // Bottom-right
// Calculate world coordinates for the four corners
Vector3 p1 = { worldOriginX + x * terrainScale.x, h1 * terrainScale.y, worldOriginZ + z * terrainScale.z };
Vector3 p2 = { worldOriginX + (x + step) * terrainScale.x, h2 * terrainScale.y, worldOriginZ + z * terrainScale.z };
Vector3 p3 = { worldOriginX + x * terrainScale.x, h3 * terrainScale.y, worldOriginZ + (z + step) * terrainScale.z };
Vector3 p4 = { worldOriginX + (x + step) * terrainScale.x, h4 * terrainScale.y, worldOriginZ + (z + step) * terrainScale.z };
//Calculate UV coordinates for each vertex
//These map the texture across the entire terrain, tiled by tilingFactor
float u1 = (float)x / (HeightMapWidth - 1.0f) * tilingFactor.x;
float v1 = (float)z / (HeightMapDepth - 1.0f) * tilingFactor.y;
float u2 = (float)(x + step) / (HeightMapWidth - 1.0f) * tilingFactor.x;
float v2 = v1;
float u3 = u1;
float v3 = (float)(z + step) / (HeightMapDepth - 1.0f) * tilingFactor.y;
float u4 = u2;
float v4 = v3;
// Triangle 1: p1, p3, p4
Vector3 n1 = Vector3Normalize(Vector3CrossProduct(Vector3Subtract(p3, p1), Vector3Subtract(p4, p1)));
rlNormal3f(n1.x, n1.y, n1.z);
rlTexCoord2f(u1, v1);
rlVertex3f(p1.x, p1.y, p1.z); // p1
rlTexCoord2f(u3, v3);
rlVertex3f(p3.x, p3.y, p3.z); // p3
rlTexCoord2f(u4, v4);
rlVertex3f(p4.x, p4.y, p4.z); // p4
// Triangle 2: p1, p4, p2
Vector3 n2 = Vector3Normalize(Vector3CrossProduct(Vector3Subtract(p4, p1), Vector3Subtract(p2, p1)));
rlNormal3f(n2.x, n2.y, n2.z);
rlTexCoord2f(u1, v1);
rlVertex3f(p1.x, p1.y, p1.z); // p1
rlTexCoord2f(u4, v4);
rlVertex3f(p4.x, p4.y, p4.z); // p4
rlTexCoord2f(u2, v2);
rlVertex3f(p2.x, p2.y, p2.z); // p2
NumTriangles += 2;
}
}
rlEnd(); // Finish drawing triangles
rlDisableTexture(); // Disable texturing
}
```

前面的代码虽然较长，但易于理解。它根据节点的当前深度构建地形的三角形数据，并将其流式传输到 GPU。

### 重要提示

如果您不熟悉 raylib 低级图形 API 的工作原理，以下是一些额外的互联网资源：

- 快速参考文档：https://www.raylib.com/cheatsheet/cheatsheet.html
- 架构概述：https://github.com/raysan5/raylib/wiki/raylib-architecture

我们已介绍 QuadTreeTerrainModelComponent 类的主要部分。对于该类的其余部分，有两个重要的成员变量：

```
int MaxQuadTreeDepth = 7;
```

此值表示四叉树允许的*最大深度*。您可以根据地图大小和地形复杂度进行调整。但是，不建议将四叉树深度设置得太深，因为这会显著增加*遍历开销*，从而导致性能下降：

```
float LevelOfDetailDistance = 4.5f;
```

此值充当阈值，决定四叉树需要多快地遍历到更深层级。较低的阈值意味着树会更快下降，从而导致整个地形以最高细节渲染。

了解如何选择 LevelOfDetailDistance 的最佳方法是运行示例项目并观察不同的视觉效果。要查看四叉树和 LOD 的实际运行情况，请切换 B 键以打开每个节点包围盒的绘制，如图 7.13 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_275_0.png)

图 7.13 - 包围盒根据相机与每个节点的距离显示不同的 LOD

通过滚动鼠标滚轮并使用方向键移动相机，您可以观察到如何动态地使用不同的 LOD 来渲染地形。四叉树技术对于渲染大型地形非常有效，并且在许多游戏中被广泛使用。

除了地形渲染，下一节将介绍如何渲染天空，从而为您的游戏环境营造更具沉浸感的体验。

## 渲染天空盒

天空盒是一个大型的立方体封闭结构，用于为天空、景观或太空场景创造遥远背景的错觉。它通常使用立方体贴图——映射到立方体六个面的六张图像——形成无缝全景，或六张 2D 贴图。天空盒渲染得仿佛无限远处，会随着相机旋转，但永远不会显得更近或更远。

Demo7SkyBox 演示了使用着色器渲染天空盒立方体贴图的简单用例，如图 7.14 所示。使用鼠标旋转相机：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_276_0.png)

图 7.14 – 使用立方体贴图制作天空盒

顶点程序与默认程序大致相同，只是对于天空盒，它始终与相机视图保持相同的距离。因此，我们需要移除视图矩阵的平移部分：

```
// Remove translation from the view matrix
mat4 rotV = mat4(mat3(matView));
gl_Position = matProjection*rotV*vec4(vertexPosition,1.0);
```

片段程序使用立方体映射采样器，而不是我们通常的 sampler2D，从立方体贴图中采样像素：

```
uniform samplerCube environmentMap;
color = texture(environmentMap, fragPosition).rgb;
```

通过添加本章介绍的地形的天空盒，我们可以创建一个完整的室外游戏场景环境。

## 摘要

本章探讨了构建完整、高性能 3D 游戏世界的几种核心技术。首先解释了广告牌——面向相机的平面四边形，可降低几何复杂度，从而以最小开销渲染大量人群、远处植被或效果。粒子系统在广告牌基础上构建，在简单物理模型下模拟数百或数千个小型短暂元素（例如火花、烟雾），展示了多个轻量级广告牌如何创造生动的视觉效果。

接下来，我们介绍了多通道渲染，重点介绍了阴影映射。现代引擎不是在单个通道中绘制所有内容，而是从光源角度生成阴影贴图，以捕获物体深度。主通道中的每个像素随后都会与阴影贴图进行测试，以确定其是被照亮还是被遮挡。通过偏置解决了阴影丑陋等常见问题，PCF 有助于柔化阴影边缘。

对于大型室外场景，我们演示了如何从灰度图像生成高度映射地形，其中每个像素的亮度对应顶点高度。这种方法可以用最少的数据高效地生成逼真的地形形状。还介绍了天空盒，它涉及用大型纹理立方体包裹场景，以模拟无限远处的地平线。

虽然每个功能——广告牌、粒子、阴影、地形和天空盒——都可以单独演示，但真实的 3D 游戏必须将它们结合起来。我们鼓励您了解每种方法的权衡，并选择最符合项目要求的方法。

进入下一章，我们将专注于角色动画。正如本章介绍的粒子效果有助于营造生动的游戏场景一样，动画在让角色显得真实且充满活力方面起着至关重要的作用。





# 第3部分

## 为你的游戏注入生命

在本部分中，重点转向现代游戏开发的两个基本支柱——角色动画和 **人工智能（AI）**。这两个系统共同让游戏世界栩栩如生，将静态模型和脚本化行为转变为身临其境、响应灵敏且智能的体验。

你将首先探索核心动画技术，包括关键帧动画、骨骼层次结构以及在动作之间创建平滑、自然过渡的插值方法。本章还介绍了 **反向运动学（IK）**，这是一种实时技术，允许角色根据环境动态调整动画——这对于真实感和玩家沉浸感至关重要。

从动画开始，你将进入游戏 AI 领域，从基础系统入手，例如 **有限状态机（FSMs）**、行为树和寻向行为。这些技术构成了 NPC 决策、移动和交互的逻辑。你还将学习 A* 寻路——游戏中最广泛使用的算法之一——用于在游戏世界中实现智能导航。

最后，旅程将引向现代 AI 方法，包括神经网络、阴影学习和深度学习。你将探索如何使用这些先进技术构建能够从数据中学习的适应性强且智能的代理。通过动手 C++ 示例，你将训练一个神经网络并将其集成到 AI 控制的炮塔防御游戏中，提供机器学习在游戏中的完整实际应用。

本部分包含以下章节：

- 第8章，为你的角色制作动画
- 第9章，构建 AI 对手
- 第10章，游戏 AI 的机器学习算法

# 8

# 为你的角色制作动画

本章深入探讨增强动画流程的关键方法，提供可以显著提升游戏中角色动画质量和沉浸式体验的技术见解。它探讨了三个主要主题，每个主题对于创建平滑、响应灵敏且逼真的动画都至关重要。

第一部分介绍了基本的动画过渡方法，重点介绍插值和外推。这些技术有助于在不同动画之间平滑过渡，确保流畅的流程，从而增强游戏体验。我们讨论了各种插值类型，例如线性、缓入/缓出和指数过渡。这些方法允许开发人员在渲染帧率波动时保持平滑的动画。

第二部分转向骨骼层次结构，解释角色模型是如何结构化和动画化的。坚实的骨骼基础对于在动画之间平滑过渡至关重要，尤其是在使用先前讨论的插值方法时。该部分解决了过渡期间抖动或错位等常见挑战，并提供了避免这些问题的技术。

最后一部分介绍了一种强大的实时动画技术：反向运动学（IK）。这种方法允许角色根据环境动态调整其运动，为游戏增添另一层真实感。这种适应性为玩家创造了更具吸引力和沉浸感的体验。

本章涵盖的主题包括：

- 了解关键帧动画
- 了解骨骼动画
- 使用反向运动学

让我们开始吧！

## 技术要求

从 GitHub 下载 Knight Visual Studio 解决方案。以下是仓库链接：

https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main

本章的演示项目位于 Knight Visual Studio 解决方案中（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight），具体位于以下项目名称下：

| 项目名称 | 描述 |
| :--- | :--- |
| Demo8a | 使用插值播放动画 |
| Demo8b | 使用两个通道过渡动画 |
| Demo8c | 使用 IK 模拟机械臂 |

表 8.1 – 本章使用的示例项目

这些项目演示了本章涵盖概念的实现，对于理解所讨论算法的实际应用至关重要。

## 了解关键帧动画

动画对于在游戏中创建栩栩如生且身临其境的体验至关重要。这些动画让角色、对象和环境栩栩如生，使交互变得动态且引人入胜。在游戏开发中实现动画通常涉及随时间操纵对象的位置、旋转、缩放或其他属性。通过实时持续更新这些属性，角色可以行走、跳跃、攻击或执行任何数量的复杂动作，对象可以响应玩家交互或环境力。

我们将首先介绍关键帧动画，这是用于为角色和对象制作动画的最常用方法之一。

关键帧动画是一种通过移动、旋转或调整对象大小来制作动画的技术。动画由称为关键帧的关键帧定义。对象的运动通常包括起点（P1）和终点（P2）。

例如，要在两秒内（见图 8.1）以每秒 100 帧的渲染帧率将一个盒子从 P1 (-1, 0.5, 0) 移动到 P2 (1, 0.5, 0)，我们有两种可能的方法：

- 逐帧动画：创建一个位置数组，指定盒子在每一帧的位置，确保它在整个动画过程中绘制在正确的位置。100 帧的盒子运动位置为 (-1, 0.5, 0)、(-0.98, 0.5, 0)、(-0.08, 0.5, 0)、...、(0.08, -0.5, 0)、(0.09, 0.5, 0) 和 (1, 0.5, 0)。
- 关键帧动画：仅定义两个关键帧，一个用于起点，一个用于终点。这些点之间的位置随后根据盒子移动的时间计算出来。盒子运动的位置仅有两个关键帧：(-1, 0, 0) 和 (1, 0, 0)。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_283_0.png)

与逐帧动画相比，关键帧动画需要的数据存储更少，并减少了创建和调整动画所涉及的工作量。它还能生成中间帧，从而产生更平滑、更一致的动画。

现在问题来了：我们如何确定帧之间的位置？下一个主题将介绍可用于实现此目的的运动技术。

## 了解运动技术

在动画中，经常使用两种主要运动技术：插值和外推。插值用于随时间在关键帧之间创建平滑过渡，非常适合混合动画和计算渐变。积分是数学和计算机科学中的基本概念，涉及使用对象的速度随时间计算其位置。它特别适合基于速度的运动和物理模拟。在本章中，我们将专注于插值方法，因为它主要用于骨骼角色动画。

不同的插值方法会影响对象的运动方式或数值随时间的变化方式。让我们探讨动画中两种最常见的插值技术：线性插值和缓入/缓出插值。

### 线性插值

线性插值在两个关键帧之间产生一致的变化率，从而实现没有加速或减速的过渡。以下是公式：

P = P0 * (1 - t) + P1 * t

其中：

- t 是时间插值。t 的值在 [0, 1] 范围内。
- P0 是 t=0 时的起始位置。
- P1 是 t=1 时的结束位置。
- P 表示时间 t 时的中间位置。





![](img/175d555d71dc6eb73bedfa229b3f8dfe_285_0.png)

图 8.2 - 线性插值

对象以恒定速度从起点 P0 移动到中点 P1，再到终点 P2。

## 缓入/缓出插值

缓入/缓出（或指数）插值为运动添加逐渐加速或减速效果。与动画中间相比，过渡在开始或结束时会更慢。以下是公式。

以下是缓入公式：

```
P_in = P0 * t^n
```

以下是缓出公式：

```
P_out = P0 * (1 - t)^n
```

其中：

- t 是时间插值。t 的取值范围为 [0, 1]。
- P0 是 t=0 时的起始位置。
- P1 是 t=1 时的结束位置。
- Pin 和 Pout 分别表示时间 t 时的缓入和缓出中间位置。

当 n=2 时，公式遵循二次缓动模式：Pin = P0 * t^2 和 Pout = P0 * (1 - t)^2。

当 n=3 时，公式表示三次缓动模式：Pin = P0 * t^3 和 Pout = P0 * (1 - t)^3。

在缓入插值中，三次版本比二次版本启动更慢且加速更快。相反，在缓出中，三次版本开始更快且减速更平滑。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_286_0.png)

图 8.3 – 缓入和缓出插值曲线

虽然缓入和缓出分别提供平滑的加速和减速，但某些动画和运动需要两者的结合。这就引出了缓入-缓出，它将两者融合，创造出更自然的过渡。

## 缓入-缓出

这是一个集成缓入和缓出效果的组合过程。它可用于角色从一种动画（如待机）过渡到另一种动画（如奔跑）。在此过渡期间，可以使用两个动画时间轴通道：一个用于带有缓出插值的前一动画，另一个用于带有缓入插值的新动画。最终，这两个通道的动画数据会被混合，以实现平滑过渡。

在前面关于插值方法的讨论中，我们使用了将对象从初始位置 P1 移动到目标位置 P2 的示例。然而，这些方法也可应用于旋转和缩放动画。例如，对象可以沿一个或多个轴从初始角度 R1 旋转到目标角度 R2，或从原始大小 S1 缩放到目标大小 S2。当操作涉及缩放、旋转和平移（或移动）对象的组合过程时，这被称为变换。图 8.4 提供了一个变换示例，该示例将角色从大小 S1 缩放到 S2，沿 Y 轴将其朝向角度从 R1 旋转到 R2，并将角色从位置 P1 移动到 P2。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_287_0.png)

图 8.4 – 角色变换

虽然关键帧动画对简单变换很有效，但更复杂和动态的角色运动需要更高级的方法。这就引出了骨骼动画，这是一种允许角色动画具有更大灵活性和真实感的技术。

## 了解骨骼动画

在 3D 骨骼动画中，几个关键概念构成了角色逼真运动和变形的基础。这些概念包括骨骼、骨架和皮肤。在进入骨骼动画的更实际方面之前，让我们先深入了解这些概念：

- 骨骼是一种可变换对象，充当角色运动的主要控制结构。骨骼在最终渲染模型中不可见，但在定义角色特定部分（如头部、手臂、腿部等）的运动时至关重要。每个骨骼控制角色网格的一部分，并且通常以层级方式排列。当骨骼移动时，它会影响与其关联的网格。

- 骨架是定义 3D 模型整体结构的相互连接骨骼的完整系统。骨架中的每个骨骼都以父子关系连接，其中一个骨骼的运动会影响与其连接的骨骼。例如，旋转上臂会影响前臂和手部骨骼。骨架决定了模型在动画时的表现。

- 皮肤是指对观众可见的角色模型外部网格或表面。它是角色的外观，包括网格、材质和纹理。将皮肤附加到骨架的过程称为蒙皮。蒙皮确保当骨架移动时，皮肤遵循相同的运动。适当的蒙皮对于保持角色在弯曲或拉伸时的自然外观至关重要。

现在我们已经介绍了骨骼动画的基本概念，让我们深入了解一些对于更深入理解骨骼动画工作原理至关重要的基础数学。

## 理解与 3D 运动相关的数学

动画所需的数学基础包括向量、四元数和矩阵等概念。这些工具对于理解动画中的运动、旋转和变换至关重要。在深入探讨关键动画技术的细节之前，我们对这些基础知识进行了清晰的介绍，以确保对底层原理有扎实的理解。

### 向量

在 3D 空间中，3D 向量是由三个分量 (x, y, z) 定义的数学实体，可以表示三维空间中的点、方向、缩放或欧拉角。向量可用于数学表示对象相对于坐标系轴的缩放、旋转和位置，其中 x 表示水平轴，y 表示垂直轴，z 表示深度轴。

### 四元数

表示旋转的一种更高级方法是通过四元数，它可以表示多个旋转的组合，包括围绕任何轴的旋转，而不仅仅是 x、y 或 z 轴。要计算组合旋转，我们只需将各个旋转四元数相乘即可。

复杂旋转和轨道关系的一个例子是太阳、地球和月球系统。地球在绕太阳公转的同时自转，同时月球绕地球公转。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_289_0.png)

图 8.5 - 太阳系中太阳、地球和月球的关系

月球的四元数可以通过以下表达式计算：

```
$q_{moon} = q_{Sun} * q_{Earth} * q_{Relative moon}$
```

其中：

- $q_{Sun}$：表示太阳的旋转。
- $q_{Earth}$：表示地球相对于太阳的旋转。
- $q_{Relative moon}$：表示月球相对于地球的旋转。

### 矩阵

矩阵通常用于表示将平移、旋转和缩放组合为 3D 空间中单个数学实体的变换。变换可以链接起来，因此基于前一个变换的下一个变换可以像连接两个对象的关节一样堆叠。第一个变换上的任何运动都会影响下一个变换，而下一个变换基于第一个变换。这创建了父子运动关系，并最终形成一个复杂的层级结构，可以表示角色的骨骼系统。

在游戏开发中，4x4 矩阵被广泛用于执行变换。它们提供了一种紧凑的数学表示，将多个变换组合为单个操作：

| s_x * cos(θ) | -s_y * sin(θ) | 0 | x |
| s_x * sin(θ) | s_y * cos(θ) | 0 | y |
| 0 | 0 | s_z | z |
| 0 | 0 | 0 | 1 |

其中：

- $s_x, s_y, s_z$ 表示沿 X、Y 和 Z 轴的缩放。
- $\theta$ 表示围绕 Z 轴的旋转。
- $(x, y, z)$ 表示沿 X、Y 和 Z 轴的位置偏移。

现在我们已经介绍了 3D 数学的基础知识，可以将这些概念应用于骨骼角色动画。

## 骨骼动画关键帧

在骨骼动画中，关键帧保存角色骨架中每个骨骼的变换数据。动画剪辑由一系列这些关键帧组成，捕捉随时间变化的不同姿势。在使用特定剪辑为角色制作动画时，可以采用两种主要技术：逐帧动画，其中角色严格按照关键帧移动；以及插值动画，其中通过计算中间位置来平滑关键帧之间的过渡。由于插值允许流畅自然的运动，因此它是现代游戏开发中的常见技术。

让我们深入 C++ 项目 Demo0a，探索并比较两种动画技术（逐帧动画和插值动画）之间的差异。这个实践示例将有助于说明每种方法如何实时影响角色运动和动画质量。





## Demo8a – 使用插值播放动画

当你编译并运行 Demo8 时，可以看到屏幕中间有一个角色在行走。

以下是其应有效果的截图：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_291_0.png)

图 8.6 – 使用逐帧和插值方法为角色制作动画

Demo8a 展示了使用两种播放技术（逐帧和插值）的角色行走动画。你可以按 A 键在这两种技术之间切换，从而观察动画速度和流畅度的差异。按 1、3 和 6 键可在不同帧率（分别为 5、30、60）之间切换，并使用上下箭头键调整时间缩放以实现更快或更慢的运动。以下矩阵比较了两种播放技术，并显示了动画速度和流畅度的差异。

| | 逐帧（默认） | 插值（线性） | 插值（指数） |
|---|---|---|---|
| 取决于帧率的动画速度 | 是 | 否 | 否 |
| 动画流畅度 | 始终略显卡顿 | 流畅 | 流畅 |

表 8.2 – 动画播放技术比较

让我们更深入地了解 Demo8a 中逐帧播放的实现方式。

## 逐帧动画实现

raylib 库提供了一个名为 UpdateModelAnimation 的函数，它根据当前关键帧信息计算骨骼变换并更新皮肤网格。虽然 UpdateModelAnimation 的内部工作原理超出了本章的范围，但你可以在 raylib 项目的 models.c 源代码文件中探索其详细信息。

要查看动画如何更新，请打开 Knight 项目中的 ModelComponent.cpp 文件。在 Update 函数中，它会获取下一个关键帧的索引并调用 UpdateModelAnimation 来刷新皮肤网格：

```
void ModelComponent::Update(float ElapsedSeconds) {
    __super::Update(ElapsedSeconds);
    ...
    _CurrentFrame = GetNextFrame();
    UpdateModelAnimation(_Model,
    _Animations[_AnimationIndex], _CurrentFrame);
}
```

从这段代码可以看出，每次帧更新都会推进一个关键帧。这应用了逐帧播放策略。

## 插值播放实现

为了插值动画关键帧，我们向 ModelComponent 类引入了一个新的成员函数 UpdateModelAnimationWithInterpolation。该函数在时间从 0 进展到指定帧持续时间时，对当前帧和下一帧进行插值。这个新函数是 raylib 的 UpdateModelAnimation 函数的修改和增强版本。

UpdateModelAnimationWithInterpolation 函数与原始 UpdateModelAnimation 函数的主要区别在于，前者不仅仅是推进关键帧并将骨骼变换应用到皮肤网格上。相反，它使用通过将帧的插值时间除以其持续时间计算出的权重，对当前和下一个关键帧的骨骼变换进行插值，从而生成一个中间帧，因此使用两个变量来表示帧的插值时间和持续时间（以秒为单位）：_InterpolationTime 和 _FrameDuration。

在从一个关键帧过渡到下一个关键帧的开始时，_InterpolationTime 被初始化为 0。同时，它会累积帧更新的经过时间。当其值达到帧的持续时间时，它会重置为 0，并且当前关键帧索引会更新为下一个关键帧索引。

在这种情况下，我们对 ModelComponent 类的 Update 函数进行了轻微修改：当当前动画播放模式设置为 Default（逐帧）时调用 UpdateModelAnimation，当当前动画模式为线性或指数时调用 UpdateModelAnimationWithInterpolation：

```
void ModelComponent::Update(float ElapsedSeconds) {
    __super::Update(ElapsedSeconds);
    ...
    if (...) {
        _CurrentFrame = GetNextFrame();
        UpdateModelAnimation(_Model,
            _Animations[_AnimationIndex], _CurrentFrame);
    }
    else { //Linear interpolation or Exponential interpolation
        UpdateModelAnimationWithInterpolation(ElapsedSeconds);
        _InterpolationTime += ElapsedSeconds;
        if (_InterpolationTime > _FrameDuration) {
            _CurrentFrame = GetNextFrame();
            _InterpolationTime = 0.0f;
        }
    }
}
```

> **重要提示**
> 
> 上述代码块与实际源代码略有不同，因为完整实现包含支持多通道插值的额外逻辑。为了清晰起见，此示例仅突出显示初始阶段，即系统在达到过渡超时后转换到下一帧。

现在，让我们探索上述代码片段中插值技术的核心。首先，我们需要计算 t 的值。然后，它会检查动画模式是否设置为使用指数插值。如果是，t 会被平方以便于实现缓入插值过程。最后，该函数利用 t 值以及 Vector3Lerp 和 QuaternionLerp 函数来计算并输出中间帧的平移、旋转和缩放数据分量：

```
t = (float)_InterpolationTime / _FrameDuration;
if (_AnimationMode == eAnimMode::Exponential_interpolation)
{
    t *= t; //Square of t for exponential interpolation
}
Transform* preFrameTransform =
    &anim.framePoses[_PreFrame][boneId];
Transform* currentFrameTransform =
    &anim.framePoses[_CurrentFrame][boneId];
outTranslation = Vector3Lerp(
    preFrameTransform->translation,
    currentFrameTransform->translation, t);
outRotation = QuaternionLerp(
    preFrameTransform->rotation,
    currentFrameTransform->rotation, t);
outScale = Vector3Lerp(
    preFrameTransform->scale,
    currentFrameTransform->scale, t);
```

这段代码片段最终将插值后的平移、旋转和缩放数据存储在 outTranslation、outRotation 和 outScale 中，这些数据将用于转换网格顶点以进行渲染。

在讨论了如何在两个动画关键帧之间进行插值以创建更平滑且速度一致的动画的技术后，我们现在将探讨如何将插值技术应用于从一个动画状态过渡到另一个动画状态。

## 动画之间的过渡

动画角色通常由有限状态机（FSM）控制，这是一种计算模型，通过在预定义状态（如空闲、行走、攻击或跳跃）之间进行转换来控制角色的行为。FSM 将在下一章中详细介绍。

要将角色的动画从一个状态过渡到另一个状态（例如从 Idle 到 Walking），你只需在调用 raylib 的 UpdateModelAnimation 函数时将当前播放的动画 ID 作为参数传递即可。以下代码片段演示了从 Idle（animationIndex = 4）到 Walking（animationIndex = 6）的即时动画过渡：

```
Model model = LoadModel(...);
ModelAnimation *_Animations = LoadModelAnimations(...);
animationIndex = 6;
//current value 4 which indicates the Idle animation
//6 is the Id that indicates the Walking animation
ModelAnimation animation = _Animations[animationIndex];
frameIndex = 0;
UpdateModelAnimation(model, animation, frameIndex);
```

此代码中的过渡方法有两个主要缺点。首先，过渡是突发的，动画之间没有任何平滑混合，导致视觉效果不连贯。其次，过渡可能在 Idle 动画的任何点发生，可能会在动作中途将其截断，从而导致断断续续且不自然的玩家体验。

为了实现动画之间更平滑的过渡，采用了双通道策略。在这种方法中，当前动画片段继续在通道一上播放。同时，当发起过渡时，下一个动画片段开始在通道二上播放。这种方法确保了从一个动画到下一个动画的过渡是无缝的。

过渡本身有一个指定的持续时间，在此期间两个动画会重叠。在通道一上，当前动画会在过渡时间内逐渐淡出。同时，通道二上的新动画会逐渐淡入。这两个通道用于生成最终的混合动画。淡入淡出过程可以使用线性插值或缓入/缓出插值来控制，具体取决于对流畅度和节奏的预期效果。这种技术为在各种应用程序（特别是游戏开发）中处理动画混合提供了一种灵活且视觉效果良好的方法。





![](img/175d555d71dc6eb73bedfa229b3f8dfe_296_0.png)

## 图 8.7 – 使用两个通道从待机过渡到行走动画

图 8.7 演示了将角色从待机动画过渡到行走动画的示例。过渡对待机动画使用通道一上的缓出方法，对行走动画使用通道二上的缓入方法。如图所示，代表待机动画权重的绿色曲线从 1 减少到 0，而代表行走动画权重的蓝色曲线从 0 增加到 1。Demo8b 对实际实现进行了深入介绍。

## Demo8b – 使用两个通道过渡动画

Demo8b 演示了将角色从待机动画过渡到行走动画的三种不同模式：立即、线性插值和缓入/缓出插值。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_297_0.png)

## 图 8.8 - Demo8b 角色动画

在 Demo8b 中，你可以按 A 键启动待机和行走动画之间的过渡。使用左右箭头键进行旋转。按 +/- 键增加或减少时间缩放。按 T 键在不同的过渡模式之间切换：立即、线性和缓入/缓出。仅对线性和指数插值模式应用使用两个通道的平滑动画过渡。以下步骤概述了双通道过渡机制的实现：

- 1. 在 ModelComponent.h 头文件中，每个通道的状态使用两个元素的数组表示。第一个元素包含当前动画状态，第二个元素保存下一个动画状态：

```
int _CurrentFrame[2]; //Current frame indices for the current and
next animations
int _PrevFrame[2]; //Previous frame indices for the current and
next animations
float _InterpolationTime[2]; //Interpolation times for the current
and next animations
```

在 ModelComponent.h 头文件中，定义枚举类型 eAnimTransitionMode 和变量 _AnimTransitionMode 以指示当前活动的过渡模式：

```
enum eAnimTransitionMode {
    Immediate = 0,
    Linear,
    EaseInEaseOut
};
eAnimTransitionMode _AnimTransitionMode;
```

- 2. 在 ModelComponent.h 头文件中为 ModelComponent 类声明成员函数 SetTransitionMode 和 TransitionAnimation，并在 ModelComponent.cpp 源文件中实现它们：

- SetTransitionMode 函数设置当前活动的动画过渡模式
- TransitionAnimation 函数使用当前过渡模式开始将当前动画过渡到新动画：

```
//ModelComponent.h
void SetTransitionMode(eAnimTransitionMode TransitionMode);
bool TransitAnimation(int AnimationIndex, float
TransitionSeconds = 0.1f);
//ModelComponent.cpp
void ModelComponent::SetTransitionMode(eAnimTransitionMode
TransitionMode) {
    _AnimTransitionMode = TransitionMode;
}
bool ModelComponent::TransitionAnimation(int AnimationIndex,
float TransitionSeconds) {
    if (_AnimTransitionMode == Immediate) {
        SetAnimation(AnimationIndex); //Transition immediately
        return true;
    }
    if (AnimationIndex >= 0 && AnimationIndex < _AnimationsCount() {
    //Initialize transition variables
    _TransiteToAnimationIndex = AnimationIndex;
```

```
_TransitionDuration = TransitionSeconds;
_TransitionTime = 0.0f;

//Start playing the next animation on channel 1
_PrevFrame[1] = 0;
_CurrentFrame[1] = _Animations[_TransiteToAnimationIndex].FrameCount > 1 ? 1 : 0;
_InterpolationTime[1] = 0.0f;
return true;
}
return false;
}
```

- 3. 修改 InterpolateAnimation 函数以支持双通道动画过渡。更改主要涉及以下任务：

- 1. 在动画过渡期间，对两个通道进行动画插值。
- 2. 计算归一化的过渡时间 t。
- 3. 混合两个通道的动画。使用线性或缓入/缓出公式计算每个通道的权重，然后合并它们的动画。

该过程分为两部分：动画通道插值和两个通道之间的动画混合。以下代码片段说明了在使用第一个和第二个通道时的动画插值：

```
//Interpolate animations for the effective channels
for(int channel = 0; channel < ChannelCount; ++channel) {
anim = channel == 0 ? Animations[_AnimationIndex] : _Animations[_TransiteToAnimationIndex];
t = (Float)_InterpolationTime[channel] / _FrameDuration;
if (_AnimationMode == Exponential_interpolation) {
t *= t; //Square of t for exponential interpolation
}
Transform* preFrameTransform = &(anim.framePoses[_PrevFrame[channel]][boneId]);
Transform* currentFrameTransform = &(anim.framePoses[_CurrentFrame[channel]][boneId]);
```

```
channelOutTranslation[channel] = Vector3Lerp(preFrameTransform->translation, currentFrameTransform->translation, t);
channelOutRotation[channel] = QuaternionLerp(preFrameTransform->rotation, currentFrameTransform->rotation, t);
channelOutScale[channel] = Vector3Lerp(preFrameTransform->scale, currentFrameTransform->scale, t);
}
```

代码的第二部分在只有一个通道处于活动状态时使用插值动画。否则，它使用线性或缓入/缓出策略计算的权重来混合两个通道的动画：

```
if (ChannelCount == 1) { //No animation transition
outTranslation = channelOutTranslation[0];
outRotation = channelOutRotation[0];
outScale = channelOutScale[0];
}
else {//ChannelCount == 2. Process the animation transition
//Calculate the normalized transitioning time
t = Clamp_(TransitionTime / TransitionDuration, 0.0f, 1.0f);
//Blend the two channels' animations with t
if (_AnimTransitionMode == Linear) { //Linear transition
animation blending
outTranslation = Vector3Lerp(channelOutTranslation[0],
channelOutTranslation[1], t);
outRotation = QuaternionLerp(channelOutRotation[0],
channelOutRotation[1], t);
outScale = Vector3Lerp(channelOutScale[0], channelOutScale[1],
t);
}
else {//Ease-in/Ease-out transition animation blending
float n = 2.0f;
float easeInOut = t < 0.5 ? (float)(pow(2.0 * t, n) / 2.0) :
(float)(1.0 - pow(-2.0 * t + 2.0, n) / 2.0);
outTranslation = Vector3Add(channelOutTranslation[0],
Vector3Scale(Vector3Subtract(channelOutTranslation[1],
channelOutTranslation[0]),easeInOut));
outRotation = QuaternionAdd(channelOutRotation[0],
QuaternionScale(QuaternionSubtract(channelOutRotation[1],
```

```
channelOutRotation[0]), easeInOut));

outScale = Vector3Add(channelOutScale[0],
Vector3Scale(Vector3Subtract(channelOutScale[1],
channelOutScale[0]), easeInOut));

}
```

为了确保 Demo8b 正常运行，我们对 ModelComponent 类中的其他函数实现进行了一些小调整。有关实现的更多详细信息，请参阅项目源代码（请参阅技术要求部分）。

恭喜！你已经掌握了关键帧动画如何实现和过渡的概念。现在，让我们将注意力转移到一个新主题：反向运动学。这种技术允许我们根据环境动态调整动画，确保动作既真实又灵敏。通过探索反向运动学，我们可以进一步增强动画，使角色能够更自然地与环境交互。

## 使用反向运动学

角色骨骼可以可视化为树结构，其中每个骨骼代表与其父骨骼和子骨骼相连的节点。要计算骨骼变换，过程从根开始，遍历所有子骨骼，根据父骨骼的变换确定它们的变换。这种层次方法称为正向运动学（FK），它通过考虑当前关节角度和链接长度来计算末端执行器的位置。通过应用 FK，我们可以有效地构建动画的骨骼姿态。

在现实生活中，存在角色肢体应达到的明确端点的情况，例如当动画角色伸出手臂去抓桌子上的盒子时。在这种情况下，抓取动画必须精确地将角色的手与盒子的位置对齐，而不是依赖固定偏移量。这种适应性增强了玩家体验的真实感，使交互感觉更直观、更可信。在各种动画中也可以观察到类似情况，例如确保角色的脚步与楼梯轮廓对齐，或将格斗者的拳头准确地定位在对手身体上。这些动态调整突出了使用 IK 的重要性，IK 是一种用于机器人技术和动画的技术，用于计算实现连接对象特定位置或方向所需的关节角度，并提高整体沉浸感。





IK的典型应用场景在于机械臂，其中末端执行器需要到达特定目标。在本节中，我们将介绍一种常用的方法——雅可比转置法。在深入算法之前，有必要展示一个机械臂场景并介绍基本术语和数学概念。

## 理解机械臂场景

为了更好地理解IK算法的应用，我们将聚焦于一个具体示例——机械臂场景（参见图8.9）：

- 我们拥有一个2关节机械臂。
- 每个关节都能在3D空间中绕X、Y和Z轴旋转，总共提供6个自由度（2个关节 × 每个关节3个角度）。
- 关节1位于机器人底部，连杆长度为5个单位。
- 关节2位于第一个连杆的末端，连杆长度为4个单位。
- 我们希望末端执行器朝向目标位置移动。

现在让我们来看一些重要术语。

## 学习基本术语和数学概念

以下是与雅可比变换算法相关的基本术语和数学表示。

- 末端执行器是指手臂末端与环境交互的部件。
- 目标位置是末端执行器试图到达的3D空间中的位置。
- 误差（误差向量）表示目标位置与当前末端执行器位置在每个轴（X、Y、Z）上的差异：

  Error = \(\begin{pmatrix} error_x \\ error_y \\ error_z \end{pmatrix}\)
- 雅可比转置算法是一种通过迭代调整机械臂关节角度，使末端执行器到达空间中所需位置，从而最小化当前末端执行器位置与目标之间误差的方法。

- **雅可比矩阵**描述了关节角度与末端执行器位置之间的关系。它包含3行——分别对应每个空间维度（x、y、z）——和6列，代表两个关节，每个关节具有3个旋转自由度。矩阵中的值表示，对某个关节角度进行微小调整时，末端执行器位置在x、y和z方向上的变化量：

  \[
  J = \begin{pmatrix} j_{11} & j_{12} & j_{13} & j_{14} & j_{15} & j_{16} \\ j_{21} & j_{22} & j_{23} & j_{24} & j_{25} & j_{26} \\ j_{31} & j_{32} & j_{33} & j_{34} & j_{35} & j_{36} \end{pmatrix} = \begin{pmatrix} \frac{\partial x}{\partial \theta_{x1}} & \frac{\partial x}{\partial \theta_{y1}} & \frac{\partial x}{\partial \theta_{z1}} & \frac{\partial x}{\partial \theta_{x2}} & \frac{\partial x}{\partial \theta_{y2}} & \frac{\partial x}{\partial \theta_{z2}} \\ \frac{\partial y}{\partial \theta_{x1}} & \frac{\partial y}{\partial \theta_{y1}} & \frac{\partial y}{\partial \theta_{z1}} & \frac{\partial y}{\partial \theta_{x2}} & \frac{\partial y}{\partial \theta_{y2}} & \frac{\partial y}{\partial \theta_{z2}} \\ \frac{\partial z}{\partial \theta_{x1}} & \frac{\partial z}{\partial \theta_{y1}} & \frac{\partial z}{\partial \theta_{z1}} & \frac{\partial z}{\partial \theta_{x2}} & \frac{\partial z}{\partial \theta_{y2}} & \frac{\partial z}{\partial \theta_{z2}} \end{pmatrix}
  \]

- 每一**行**对应末端执行器的不同空间坐标（x、y、z）。

- 每一**列**对应特定关节角度对这些坐标的影响。由于每个关节有3个旋转轴（绕X、Y和Z轴），列按每个关节分为每组3列。

- **雅可比转置**是原始雅可比矩阵的转置，用于求解逆运动学问题中的关节角度。它将从关节速度到末端执行器速度的映射转换为从末端执行器速度到关节速度变化的映射：

  \[
  J^T = \begin{pmatrix} j_{11} & j_{21} & j_{31} \\ j_{12} & j_{22} & j_{32} \\ j_{13} & j_{23} & j_{33} \\ j_{14} & j_{24} & j_{34} \\ j_{15} & j_{25} & j_{35} \\ j_{16} & j_{26} & j_{36} \end{pmatrix}
  \]

- **角度增量**表示每个关节的角度（在X、Y、Z方向上）应如何变化以减小误差：

  \(DeltaAngles = J^T * Error\)

现在我们已经介绍了IK的基本术语和数学基础，可以继续了解算法在实际中的工作原理。

## 理解算法

算法的关键过程是基于当前误差和雅可比转置描述的关系，迭代调整关节角度，并逐步细化末端执行器的位置：

- 1. 使用正运动学函数计算末端执行器的当前位置。
- 2. 计算误差。
- 3. 计算当前关节角度的雅可比矩阵。
- 4. 转置雅可比矩阵并乘以误差以计算角度增量。
- 5. 使用角度增量更新关节角度以减小误差。

现在我们已经介绍了雅可比转置方法及其基本原理，可以看到该算法在实际中的应用。为了更好地说明该方法的工作原理，让我们转向Demo8c，这是一个模拟两关节机械臂的项目。

## Demo8c – 使用IK模拟机械臂

Demo8c项目展示了一个简单的两关节机械臂，它试图到达一个红色目标球（参见图8.9）。机械臂使用雅可比转置算法将其末端执行器移向目标。通过迭代调整关节角度，机械臂展示了该方法如何高效地最小化当前位置与目标之间的误差。

运行演示时，可以使用方向键将球向左、向右、向上和向下移动，并使用W和S键将球向前和向后移动。你会发现，机械臂的末端点（即末端执行器）会调整其关节角度以到达球的位置。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_305_0.png)

图8.9 - 使用IK模拟机械臂

让我们首先探索Demo8c头文件，以了解关键变量定义和函数声明：

- _JointAngles：存储两个关节角度的数组
- _JointLength：表示两个关节长度向量的数组
- _JacobianMatrix：表示雅可比矩阵的数组。该数组长度固定，由矩阵的3行（分别对应X、Y和Z轴）和每个2个关节的3列（表示绕这些轴的旋转）决定。
- _TargetPosition：红色球体的位置，表示目标位置。
- _DeltaAngles：存储两个关节角度增量的数组。
- InverseKinematics：应用雅可比转置方法来计算和调整两个关节角度的函数。
- ForwardKinematics：根据当前关节角度计算末端执行器位置的函数。
- ComputeJacobianMatrix：计算并填充雅可比矩阵的函数。

现在让我们来看代码！

```cpp
#pragma once
#include "Knight.h"
#define IK_NUMBER_OF_JOINTS 2
#define IK_MAX_ITERATIONS 5000
#define IK_TOLERANCE 0.01f
#define IK_LEARNING_RATE 0.1f
#define IK_MIN_ERROR 1.0f
class Demo8c : public Knight {
private:
Vector3 _JointAngles[IK_NUMBER_OF_JOINTS] = {
Vector3{ 0.0f, 0.0f, 0.0f }, Vector3{ 0.0f, 0.0f, 0.0f }
};
Vector3 _JointLengths[IK_NUMBER_OF_JOINTS] = {
Vector3{ 5.0f, 0.0f, 0.0f }, Vector3{ 4.0f, 0.0f, 0.0f }
};
float _JacobianMatrix[18]; // 3 rows * (3 angles * 2 joints)
Vector3 _TargetPosition;
private:
float _MinErrorLength;
Vector3 _DeltaAngles[2];
Vector3 _BestJointAngles[2];
protected:
void InverseKinematics();
Vector3 ForwardKinematics(Vector3 *Angles = nullptr);
void ComputeJacobianMatrix();
void DrawRoboticArm();
...
};
```

InverseKinematics函数的实现最多迭代MAX_ITERATIONS次。在每次迭代中，它会调用ForwardKinematics函数来计算并获取末端执行器的位置，然后使用向量减法计算误差向量。接下来，它会调用ComputeJacobianMatrix函数生成雅可比矩阵，并利用它来计算DeltaAngles。在整个迭代过程中，该函数会跟踪找到的最佳DeltaAngles，并在循环完成后将这些调整应用到JointAngles：

```cpp
void Demo8c::InverseKinematics() {
for (int i = 0; i < IK_MAX_ITERATIONS; ++i) {
Vector3 endEffector = ForwardKinematics();
Vector3 error = Vector3Subtract(_TargetPosition, endEffector);
float errorLength = Vector3Length(error);
if (errorLength <= IK_MIN_ERROR) {
break;
}
if (i == 0 || _MinErrorLength > errorLength) {
_MinErrorLength = errorLength;
_BestJointAngles[0] = _JointAngles[0];
_BestJointAngles[1] = _JointAngles[1];
}
ComputeJacobianMatrix();
_DeltaAngles[0] = Vector3 {
error.x * _JacobianMatrix[0] + error.y * _JacobianMatrix[1] +
error.z * _JacobianMatrix[2],
error.x * _JacobianMatrix[3] + error.y * _JacobianMatrix[4] +
error.z * _JacobianMatrix[5],
error.x * _JacobianMatrix[6] + error.y * _JacobianMatrix[7] +
error.z * _JacobianMatrix[8]
};
_DeltaAngles[1] = Vector3 {
error.x * _JacobianMatrix[9] + error.y * _JacobianMatrix[10] +
error.z * _JacobianMatrix[11],
error.x * _JacobianMatrix[12] + error.y * _JacobianMatrix[13] +
error.z * _JacobianMatrix[14],
error.x * _JacobianMatrix[15] + error.y * _JacobianMatrix[16] +
error.z * _JacobianMatrix[17]
};
};
```





for (int i = 0; i < IK_NUMBER_OF_JOINTS; ++i) {
    _JointAngles[i] = Vector3Add(_JointAngles[i], Vector3Scale(_DeltaAngles[i], IK_LEARNING_RATE));
}
_JointAngles[0] = _BestJointAngles[0];
_JointAngles[1] = _BestJointAngles[1];
}

在 InverseKinematics 函数的示例代码中，我们没有显式转置矩阵。相反，我们直接从数组中计算了增量角度，因为我们已经知道获取结果的公式，无需执行转置操作。

请参考以下公式，以更清晰地了解每个关节旋转角度的计算细节：

- 第一个关节：
  - Δθx1 = j11 * errorx + j21 * errory + j31 * errorz
  - Δθy1 = j12 * errorx + j22 * errory + j32 * errorz
  - Δθz1 = j13 * errorx + j23 * errory + j33 * errorz

- 第二个关节：
  - Δθx2 = j14 * errorx + j24 * errory + j34 * errorz
  - Δθy2 = j15 * errorx + j25 * errory + j35 * errorz
  - Δθz2 = j16 * errorx + j26 * errory + j36 * errorz

其余实现细节，请参考 Demo08.cpp 中的源代码。它主要包含控制机械臂和可视化所需的数学计算和逻辑。通过调整关节数量、关节限制或约束，此示例代码可以轻松适应更复杂的 3D 配置。

## 摘要

本章介绍了与角色动画相关的基本主题和技术，全面了解如何为游戏创建引人入胜且流畅的动画。

在第一部分中，我们探讨了关键帧动画，从简单的逐帧动画基础概念入手。我们了解了关键帧，以及如何使用各种插值方法（如线性插值和缓入/缓出）来平滑动画并保持一致的动画速度。这些技术对于实现角色动作的精美外观至关重要，确保它们流畅无缝并提升整体视觉体验。

第二部分深入探讨了角色动画的结构方面，重点介绍了如何使用骨骼变换和关键帧来构建和动画化角色的骨骼。两个演示，Demo8a 和 Demo8b，展示了插值技术的实现，以平滑动画并促进它们之间的过渡。此外，还引入了一种双通道机制用于混合动画，从而实现更复杂、更逼真的动画过渡。

在最后一部分，我们考察了逆运动学在将动画适应环境方面的应用。雅可比转置方法在 Demo8c 中被引入并应用，演示了两关节机械臂的功能。这种技术允许对角色动作进行动态调整，增强了与游戏世界的真实感和交互性。

通过掌握这些动画技术，您可以显著提升游戏角色动画的质量和沉浸感，创建更平滑的过渡、更逼真的动作以及与环境的动态交互。

在下一章中，我们将探讨有用且广泛使用的 AI 算法，这些算法可以进一步增强游戏性和角色行为。

# 9

# 构建 AI 对手

人工智能（AI）在塑造现代游戏玩家体验方面发挥着关键作用。从对玩家动作做出反应的敌人到具有逼真行为的 NPC，AI 是让游戏世界显得生动且充满活力的基石。从本质上讲，游戏中的 AI 涉及创建模拟决策、运动和问题解决的系统，使虚拟代理能够智能且高效地执行任务。

与其他领域（如自动驾驶汽车或机器人技术）中的 AI 不同，游戏 AI 强调创造引人入胜且有趣的行为，而非追求完美解决方案。例如，潜行游戏中的敌人可能会故意忽略玩家以营造悬念，而在现实世界的 AI 中，避免错误则是首要任务。这一独特需求要求针对游戏场景定制算法。

本章将深入探讨游戏中一些最广泛使用的 AI 技术，包括：

- 理解有限状态机
- Demo9a：使用 FSM 控制角色动画
- 使用行为树进行决策
- 用于移动的转向
- Demo9b：使用 FSM 和 BT 控制 NPC
- 理解 A* 寻路算法
- Demo9c：角色移动中的寻路实战

每种技术都有其优势，了解其实现和用例将使您能够为游戏设计智能且可适应的 AI 系统。通过详细的解释和 C++ 代码示例，本章旨在为游戏 AI 编程提供坚实的基础。

## 技术要求

本书的 GitHub 仓库位于 https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms，其中包含 Knight 解决方案中的演示项目（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight）：

| 项目名称 | 描述 |
| :--- | :--- |
| Demo9a | 使用有限状态机控制角色动画 |
| Demo9b | 实现行为树以管理 NPC 的决策 |
| Demo9c | 利用 A* 寻路算法使 NPC 能够在迷宫中导航 |

表 9.1 – 本章使用的示例项目

## 理解有限状态机

有限状态机（FSM）是实现游戏 AI 决策逻辑的最基本工具之一。FSM 在游戏开发中广泛使用。它们为管理代理的行为提供了清晰、有组织的结构，因此非常适合简单的 AI 系统。

FSM 提供了一种计算模型，用于表示和控制系统的行为。它由有限数量的状态、转换和动作组成，其中：

- 状态表示 AI 代理的当前条件或行为。
- 转换定义从一个状态切换到另一个状态的条件。
- 动作是在特定状态或转换期间执行的任务。

### FSM 示例

让我们探讨一个管理角色动画过渡的 FSM 示例（参见图 9.1）。在此示例中，FSM 控制角色在三种动画之间的过渡：待机（state = 0）、行走（state = 1）和攻击（state = 2）。状态变量充当触发这些状态之间转换的条件。

例如，当 state 的值从 0 更改为 1 时，FSM 会从待机状态转换到行走状态。同样，如果状态变量发生变化，FSM 会从当前状态切换到新状态。这种简单的结构展示了 FSM 如何以清晰且逻辑的方式有效管理动画状态。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_313_0.png)

图 9.1 - 简单的角色动画控制 FSM

FSM 中的每个状态都可以与特定动作相关联，无论是进入状态时还是保持在该状态期间。例如，考虑待机状态：如果玩家按住 W 键，FSM 会将状态值从 0（待机）更改为 1（行走）并转换到行走状态。在此转换期间，会执行一个动作以将角色的动画从待机切换到行走。

### 实现 FSM

基于 FSM 的概念，我们可以设计一个 FSM 类来管理多个预定义状态并处理它们之间的转换。在此示例中，我们需要三个表示待机、行走和攻击状态的状态。当满足某些条件时，FSM 会从一个状态转换到另一个状态。

让我们编写代码来实现 FSM 及其三个状态。首先，我们可以定义一个 FSMState 类作为各个状态的基类，以及一个 FSM 类来表示有限状态机：

```
//FSM.h
class FSMState
{
public:
    virtual void Enter(FSM* FiniteStateMachine) = 0;
    //is called when entering this state
```


```cpp
virtual void Update(FSM* FiniteStateMachine, float DeltaTime) = 0;
    //is called every frame
virtual ~FSMState() = default;
};
```

```cpp
class FSM
{
public:
    typedef enum
    {
        UNKNOWN = 0,
        IDLE = 2,
        ATTACK = 5,
        WALK = 10,
    } ECharacterState; //The enum of animation states
public:
    FSM(SceneActor* Character, ModelComponent* AnimController);
    virtual ~FSM();
    void SetState(ECharacterState NewState);
    void Update(float DeltaTime);
    ECharacterState GetPrevState(){ return _PrevState; }
    ECharacterState GetCurrentState(){ return _CurrentState; }
    SceneActor* GetCharacter(){ return _character; }
    ModelComponent* GetAnimController(){ return _AnimController; }
protected:
    FSMState* _States[15];//Stores the 15 animation states
    ECharacterState _PrevState = UNKNOWN;
    ECharacterState _CurrentState = UNKNOWN;
    SceneActor* _character;//The controlled character
    ModelComponent* _AnimController;
};
```

由于本演示中的FSM仅处理Idle、Walk和Attack三种状态之间的转换，因此仅使用ECharacterState枚举中的这三个值，尽管角色模型包含更多动画。

两个关键函数是SetState和Update。SetState函数处理转换到新状态，替换当前状态，而Update函数只是调用当前状态的更新函数：

```cpp
void FSM::SetState(ECharacterState NewState)
{
    _PrevState = _CurrentState;
    _CurrentState = NewState;
    _States[_CurrentState]->Enter(this);
}

void FSM::Update(float DeltaTime)
{
    _States[_CurrentState]->Update(this, DeltaTime);
}
```

接下来，我们可以定义三个状态——PlayerIdleState、PlayerWalkState和PlayerAttackState——它们继承自FSMState类，分别表示Idle、Walk和Attack状态。此外，我们将为玩家角色创建一个专用状态机，名为PlayerFSM，它将是FSM类的子类：

```cpp
class PlayerFSM : public FSM
{
public:
    PlayerFSM(SceneActor* Character, ModelComponent* AnimController);
};

class PlayerIdleState : public FSMState
{
public:
    void Enter(FSM* FiniteStateMachine) override;
    void Update(FSM* FiniteStateMachine, float DeltaTime) override;
};

class PlayerWalkState : public FSMState
{
public:
    void Enter(FSM* FiniteStateMachine) override;
    void Update(FSM* FiniteStateMachine, float DeltaTime) override;
};

class PlayerAttackState : public FSMState
{
private:
    float _Timer = 0.0f;
public:
    void Enter(FSM* FiniteStateMachine) override;
    void Update(FSM* FiniteStateMachine, float DeltaTime) override;
};
```

PlayerFSM类的构造函数执行三个初始任务：

- 它将角色及其动画控制器设置到_character和_AnimController变量中。
- 它为IDLE、WALK和ATTACK状态实例化动画状态。
- 它将当前状态设置为IDLE。

让我们来看看实现，如下所示：

```cpp
PlayerFSM::PlayerFSM(SceneActor* Character, ModelComponent* AnimController)
    : FSM(Character, AnimController)
{
    _character = Character;
    _AnimController = AnimController;
    _States[IDLE] = new PlayerIdleState();
    _States[WALK] = new PlayerWalkState();
    _States[ATTACK] = new PlayerAttackState();
    SetState(IDLE);
}
```

根据上面的代码，每个状态的Enter函数负责将角色转换到相应的动画。在Update函数中，我们可以定义条件，根据特定操作触发从当前状态到下一个状态的转换。

要了解如何在这些状态函数中实现操作和条件，让我们在下一部分深入探讨示例项目Demo9a。

## Demo9a：使用FSM控制角色动画

Demo9a展示了一个玩家控制的角色。玩家可以使用WASD键在地形上导航角色。按下空格键触发攻击。

下面的截图显示了一个玩家可以控制其移动和攻击的动画角色。控制键以屏幕左上角的绿色文本指示。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_317_0.png)

图9.2 – 基于FSM的玩家控制角色

基于前一部分定义的PlayerFSM以及PlayerIdle、PlayerWalk和PlayerAttack状态，我们现在可以实现状态函数。对于Enter函数，如前所述，我们只需调用角色动画控制器的TransitionAnimation函数。这确保了进入每个状态时都会播放相应的动画：

```cpp
void PlayerIdleState::Enter(FSM* FiniteStateMachine)
{
    if (FiniteStateMachine->GetPrevState() == PlayerFSM::UNKNOWN)
    {
        FiniteStateMachine->GetAnimController()->SetAnimation(PlayerFSM::IDLE);
    }
    else
    {
        FiniteStateMachine->GetAnimController()->TransitionAnimation(PlayerFSM::IDLE);
    }

......

void PlayerWalkState::Enter(FSM* FiniteStateMachine)
{
    FiniteStateMachine->GetAnimController()->TransitionAnimation(PlayerFSM::WALK);
}

......

void PlayerAttackState::Enter(FSM* FiniteStateMachine)
{
    _Timer = 0.5f;
    FiniteStateMachine->GetAnimController()->TransitionAnimation(FSM::ATTACK);
}
```

这里请注意，PlayerIdleState类中Enter函数的实现与其他类略有不同。这是因为IDLE状态最初是从UNKNOWN状态设置的，需要特殊过程来处理这个初始转换。

最后也是关键的一步是实现每个状态的Update函数。这些函数处理状态转换的条件，其结构基于以下矩阵：

| 当前状态 | 条件 | 进入状态 |
|---|---|---|
| IDLE | 按下空格键 | ATTACK |
| IDLE | 按下A、W、D或S | WALK |
| WALK | 按下空格键 | ATTACK |
| WALK | 释放A、W、D或S | IDLE |
| ATTACK | 超时（_Timer <= 0.0f） | IDLE |

表9.2 – Demo9a：状态转换矩阵

要从当前状态更改为另一个状态，可以调用FSM实例的SetState函数。要将角色转换到特定动画，我们从FSM实例中检索角色的动画控制器并调用其TransitionAnimation函数。

以下是PlayerIdleState类Update函数的示例：

```cpp
void PlayerIdleState::Update(FSM* FiniteStateMachine, float DeltaTime)
{
    if (IsKeyPressed(KEY_SPACE))
    {
        FiniteStateMachine->SetState(PlayerFSM::ATTACK);
        return;
    }

    SceneActor* character = FiniteStateMachine->GetCharacter();
    if (IsKeyDown(KEY_A))
    {
        character->Rotation.y = 90.0f;
        FiniteStateMachine->SetState(PlayerFSM::WALK);
    }
    else if (IsKeyDown(KEY_W))
    {
        character->Rotation.y = 0.0f;
        FiniteStateMachine->SetState(PlayerFSM::WALK);
    }
    else if (IsKeyDown(KEY_D))
    {
        character->Rotation.y = -90.0f;
        FiniteStateMachine->SetState(PlayerFSM::WALK);
    }
    else if (IsKeyDown(KEY_S))
    {
        character->Rotation.y = 180.0f;
        FiniteStateMachine->SetState(PlayerFSM::WALK);
    }
}
```

Demo9项目包含完整的源代码供参考。您可以编译并运行演示以探索完整实现。

现在，您已通过玩家角色动画控制示例牢固掌握了FSM的核心概念。需要注意的是，FSM方法不仅限于玩家动画系统；它还可以应用于各种AI行为模拟。这些包括敌人AI、游戏机制、对话系统、游戏状态管理和流程控制等。每当需要设计新的AI控制系统时，FSM都是一个值得考虑的多功能选项，为管理状态转换提供了一种清晰且结构化的方法。

在了解如何使用FSM控制角色动画后，我们现在可以继续探索行为树，它为处理游戏AI中复杂的决策过程提供了一种更灵活、更可扩展的解决方案。

## 使用行为树进行决策

在上一部分，我们介绍了使用FSM来控制玩家角色动画，其中移动和攻击的决策由玩家做出。但是NPC如何做决策呢？在本部分，我们将探索行为树，这是一种用于处理NPC AI决策的强大工具。

行为树（BT）是一种主要用于AI系统的层次结构决策模型。基本结构由节点组成，节点可以是不同类型：复合节点（例如选择器和序列）、装饰器和叶节点（例如任务和条件）。这些节点以树状结构组织，每个节点代表决策过程中的特定操作或条件。

以下是构成BT的关键组件的详细说明：

- 动作节点执行移动、攻击或与对象交互等任务。
- 条件节点检查是否满足某些条件，例如NPC是否能看到玩家或对象是否在范围内。
- 复合节点通过管理子节点的执行来控制树的流程。最常见的复合节点类型是序列和选择器。
- 序列节点按顺序依次运行其子节点，只有当所有子节点都成功时才会成功。如果任何子节点失败，整个序列都会失败。
- 选择器节点按顺序运行其子节点，但只要有一个子节点成功就会成功。





- 装饰器节点修改其他节点的行为，通常通过添加条件或改变执行流程来实现。
- 黑板是行为树（BTs）中的一个重要概念。它充当共享内存存储系统，存储与行为树决策过程相关的信息。黑板存储变量，例如NPC的位置、目标、健康值或环境状态，这些变量可以被树中各节点访问和修改。这使得树可以根据动态条件做出决策，从而实现更灵活、更具适应性的行为。

行为树（BTs）结合不同类型的节点以及共享黑板，使NPC能够根据游戏世界中不断变化的条件做出复杂决策。

## 行为树示例

让我们使用一个简单的行为树示例（参见图9.3）来说明NPC如何利用行为树做出决策：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_321_0.png)

图9.3 - 用于NPC决策的行为树

现在，让我们了解图9.3中行为树的工作原理。

行为树的根节点是一个选择器节点。在游戏更新期间，评估从根节点开始，从最左侧的子节点（Guard）进行到最右侧的子节点（Sequence）。如果Guard节点成功，选择器节点也成功；否则，将评估Sequence节点。

Guard节点计算自身与玩家之间的距离。如果玩家在指定范围内，则成功；否则，失败。

如果**Guard**节点失败，下一个子节点（在此例中为**Sequence**节点）开始其评估。**Sequence**节点也按顺序处理其子节点，从最左侧节点（**GotoHero**）开始，一直进行到最右侧节点（**Attack**）。一旦任何子节点失败，序列评估即终止并返回失败。

**GotoHero**节点控制角色向玩家移动，并检查玩家是否在攻击范围内。如果玩家在攻击范围之外，则节点失败。但是，当玩家进入攻击范围时，节点成功。

当**GotoHero**节点成功时，序列继续到下一个节点，即**Attack**节点，该节点指示NPC执行攻击。

此过程在每帧更新时重复，不断刷新NPC的状态。

## 行为树的实现

现在你应该对行为树的工作原理有了一些了解，让我们探讨代码实现以了解更多细节。

首先，我们需要创建一个TreeNode类，作为其他节点类型的基础：

```
typedef enum
{
    BT_SUCCESS,
    BT_FAILURE,
    BT_RUNNING,
} ETreeStatus;

class TreeNode
{
public:
    TreeNode() : _BT(nullptr) {}
    TreeNode(BehaviourTree* BT);
    virtual ~TreeNode();
    virtual ETreeStatus Update(float DeltaTime);
    BehaviourTree* GetBehaviourTree() { return _BT; }

protected:
    BehaviourTree* _BT;
};
```

接下来，我们可以定义子类，从复合类及其子类Sequence和Selector开始，如图9.4所示。之后，我们可以实现任务类，如下面的类图所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_323_0.png)

## 图9.4 – 行为树节点类图

有关TreeNode子类的声明，请参阅以下C++代码：

```
class CompositeNode : public TreeNode
{
protected:
    vector<std::shared_ptr<TreeNode>> _children;
public:
    void AddChild(shared_ptr<TreeNode> childNode);
};
class Sequence : public CompositeNode
{
public:
    ETreeStatus Update(float DeltaTime) override;
};
class Selector : public CompositeNode
{
public:
    ETreeStatus Update(float DeltaTime) override;
};
```

在上述类声明代码中，CompositeNode类包含一个vector变量_children，用于保存其子节点。它还包含一个AddChild函数用于添加子节点。AddChild函数以及两个子类Sequence和Selector的Update函数的实现如下：

```
void CompositeNode::AddChild(std::shared_ptr<TreeNode> childNode)
{
    _children.push_back(childNode);
}
```

```
ETreeStatus Sequence::Update(float DeltaTime)
{
    for (const auto& child : _children)
    {
        ETreeStatus status = child->Update(DeltaTime);
        if (status == BT_FAILURE || status == BT_RUNNING)
        {
            return status;
        }
    }
    return BT_SUCCESS;
}
```

```
ETreeStatus Selector::Update(float DeltaTime)
{
    for (const auto& child : _children)
    {
        ETreeStatus status = child->Update(DeltaTime);
        if (status == BT_SUCCESS || status == BT_RUNNING)
        {
            return status;
        }
    }
    return BT_FAILURE;
}
```

任务函数的实现将在“Demo09b：使用FSM和BT控制NPC”部分中介绍。

现在，让我们进入最后一步——定义BehaviourTree类和Blackboard类：

```
class Blackboard
{
public:
    float DistanceFromPlayer;
    SceneActor* NPC;
    EnemyFSM* FSM;
    SceneActor* Player;
    Vector3 Velocity;
    float WalkSpeed;
    float MaxSpeed;
};
...
class BehaviourTree
{
private:
    Blackboard* _blackboard;
    shared_ptr<Selector> _root;
private:
    void Steering(float DeltaTime);
public:
    BehaviourTree(SceneActor* NPC, EnemyFSM* NPC_FSM, SceneActor* Player);
    void Update(float DeltaTime);
    Blackboard& GetBlackboard() { return _blackboard; }
};
```

BehaviourTree类持有Blackboard的实例，Blackboard作为共享数据的容器和树的根节点。GetBlackboard函数为节点提供访问黑板的接口。

现在，让我们更仔细地查看BehaviourTree类的函数实现：

```
BehaviourTree::BehaviourTree(SceneActor* NPC, EnemyFSM* NPC_FSM,
SceneActor* Player)
{
    //Initialize the blackboard
    _blackboard.NPC = NPC;
    _blackboard.FSM = NPC_FSM;
    _blackboard.Player = Player;
    _blackboard.Velocity = Vector3Zero();
    _blackboard.WalkSpeed = 1.5f;
    _blackboard.MaxSpeed = 3.0f;
    //Build up the behaviour tree
    _root = make_shared<Selector>();
    _root->AddChild(make_shared<GuardTask>(this));
    auto sequence = make_shared<Sequence>();
    sequence->AddChild(make_shared<GotoHeroTask>(this));
    sequence->AddChild(make_shared<AttackTask>(this));
    _root->AddChild(sequence);
}

void BehaviourTree::Update(float DeltaTime)
{
    //Calculate the distance from the player and the enemy
    _blackboard.DistanceFromPlayer = Vector3Distance(_blackboard.NPC->Position, _blackboard.Player->Position);
    //Update the tree
    _root->Update(DeltaTime);
    //Update the finite state machine for animation control
    _blackboard.FSM->Update(DeltaTime);
    //Steering process
    Steering(DeltaTime);
}
```

BehaviourTree构造函数负责初始化黑板并通过添加子节点来构建树。此设置确保树结构在游戏更新期间准备好进行评估。

Update函数执行以下任务：

- 1. 它计算玩家与NPC之间的当前距离，并将此值存储在黑板中。此距离信息有助于敌方NPC确定是追逐玩家还是执行攻击。
- 2. 它同时更新BT和FSM，确保NPC的动画过渡平滑。
- 3. 最后一步是执行转向过程。

转向过程用于控制和调整NPC的移动。一个明显的结果是，它防止角色相互重叠。让我们在下一节中探讨此过程的工作原理。

## 移动转向

转向行为在游戏中被广泛用于管理角色（如NPC或车辆）的动态和平滑移动。典型的转向行为包括寻找、逃离、到达和游荡等任务，其中AI角色根据环境因素或特定目标调整其移动。

为了更好地了解转向如何控制NPC的移动和机动，我们使用图9.5来说明一个NPC避免与玩家角色重叠的示例：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_327_0.png)

图9.5 – NPC转向移动示例

让我们了解图9.5中发生的情况，如下：

- 1. a: 玩家和NPC分别以速度Vp和Vn移动，它们的路径相交，导致潜在碰撞。
- 2. b: 当玩家和NPC靠近到足以相互阻挡移动时，会将一个推开速度（Vpush）应用于NPC以解决阻塞。
- 3. c: 玩家继续沿其路径移动，而NPC被推向右侧为玩家让路。推开速度（Vpush）始终应用于NPC，直到它完全远离玩家。




请参考以下代码片段，了解 Steering 函数的详细实现，该实现演示了如何计算并应用转向行为以有效控制 NPC 移动：

```
void BehaviourTree::Steering(float DeltaTime)
{
    auto modelComponent = _blackboard.NPC->GetComponent<ModelComponent>();
    FSM::ECharacterState animState = (FSM::ECharacterState)modelComponent->GetAnimation();

    //Get the vector from Player to NPC
    Vector3 dir = Vector3Subtract(
        _blackboard.Player->Position,
        _blackboard.NPC->Position);
    _blackboard.Velocity = Vector3Zero();
    if (Vector3Equals(dir, Vector3Zero())) {
        dir = Vector3{ 0.0f, 0.0f, 1.0f };
    }

    //Calculate the movement velocity
    if (animState == FSM::WALK)
    {
        dir = Vector3Normalize(dir);
        _blackboard.Velocity = Vector3Scale(
            dir, _blackboard.WalkSpeed * DeltaTime);
    }

    //Add Vpush when NPC and Player are close
    if (_blackboard.DistanceFromPlayer < 2.6f)
    {
        auto Vpush = Vector3Scale(Vector3Negate(dir),
            _blackboard.MaxSpeed * DeltaTime);
        _blackboard.Velocity = Vector3Add(_blackboard.Velocity,
            Vpush);
    }

    //Move NPC to the new Location
    _blackboard.NPC->Position = Vector3Add(_blackboard.NPC->Position, _blackboard.Velocity);

    //Rotate NPC to face Player
    _blackboard.NPC->Rotation.y = RAD2DEG * atan2f(dir.x, dir.z);
}
```

上述代码片段说明了将转向过程应用于角色移动所涉及的五个步骤。它首先使用从玩家到敌人的向量来计算移动速度。如果敌人足够近，则会应用一个推开速度（vpush）来制造距离。然后移动并旋转敌人，以达到正确的位置和方向。在清晰理解行为树（BT）和转向及其如何引导 NPC 移动后，我们现在可以继续了解这些概念的实际应用。在下一节中，Demo9b 提供了一个将这些想法付诸实践的演示项目。

## Demo9b: 使用 FSM 和 BT 控制 NPC

Demo9b 在 Demo9a 的基础上增加了新元素以增强游戏体验。在此演示中，玩家可以控制主角移动和攻击。此外，战场上引入了一个 NPC。NPC 利用行为树（BT）来确定其行为，例如保持守卫状态、前往玩家位置或攻击玩家。其动画过渡通过有限状态机（FSM）进行无缝管理。

让我们探索一个典型的游戏场景，以了解 NPC 的行为。最初，NPC 保持静止，观察周围环境。当玩家角色进入 NPC 的视野范围时，NPC 会转入追击模式，朝玩家奔跑以拉近距离并进入攻击范围发起攻击。但是，如果玩家角色成功离开 NPC 的视野范围，NPC 将停止追击并返回守卫状态。此场景突显了 NPC 的 BT 与 FSM 之间的无缝交互，创造出动态且引人入胜的游戏体验。

图 9.6 说明了此游戏场景，如下所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_329_0.png)

图 9.6 – 使用 BT 进行 NPC 决策

此处：
- 1. a: 玩家向 NPC 靠近。
- 2. b: NPC 看到了玩家。
- 3. c: NPC 朝玩家移动。
- 4. d: NPC 和玩家进行攻击。

在前面的章节中，我们介绍了行为树（BT）的大部分基本代码实现。要使 Demo9b 正常工作，最后一步是定义三个任务节点：GuardTask、GotoHeroTask 和 AttackTask。这些任务节点的类声明在代码片段中提供，如下所示：

```
class GuardTask : public TreeNode
{
public:
	GuardTask(BehaviourTree* BT) : TreeNode(BT) {};
	ETreeStatus Update(float DeltaTime) override;
};
class GotoHeroTask : public TreeNode
{
public:
	GotoHeroTask(BehaviourTree* BT) : TreeNode(BT) {};
	ETreeStatus Update(float DeltaTime) override;
};
class AttackTask : public TreeNode
{
private:
	float _Interval = 0.0f;
public:
	AttackTask(BehaviourTree* BT) : TreeNode(BT) {};
	ETreeStatus Update(float DeltaTime) override;
};
```

接下来，GuardTask 类的 Update 函数会在玩家和 NPC 之间执行简单的距离检查。如果距离小于或等于 15（视野范围），则该节点返回 BT_FAILURE，提示行为树（BT）评估下一个同级节点（序列节点）。否则，它返回 BT_RUNNING 以停止树的评估。Update 函数的实现如下所示：

```
ETreeStatus GuardTask::Update(float DeltaTime)
{
    auto modelComponent = _BT->GetBlackboard().NPC->GetComponent<ModelComponent>();
    FSM::ECharacterState animState = (FSM::ECharacterState)modelComponent->GetAnimation();
    if (_BT->GetBlackboard().DistanceFromPlayer <= 15.0f)
    {
        return BT_FAILURE;
    }
    else if (animState != EnemyFSM::ECharacterState::IDLE)
    {
        auto bt = _BT->GetBlackboard().FSM;
        bt->SetState(EnemyFSM::ECharacterState::IDLE);
    }
    return BT_RUNNING;
}
```

然后，GotoHeroTask 类的 Update 函数会评估玩家和 NPC 之间的距离。如果距离小于或等于 3（攻击范围），则它返回 BT_SUCCESS，允许行为树（BT）继续到下一个同级节点（AttackTask 节点）。否则，它返回 BT_RUNNING，停止进一步的树评估：

```
ETreeStatus GotoHeroTask::Update(float DeltaTime)
{
    auto blackboard = _BT->GetBlackboard();
    auto player = blackboard.Player;
    auto npc = blackboard.NPC;
    auto modelComponent = npc->GetComponent<ModelComponent>();
    FSM::ECharacterState animState = (FSM::ECharacterState)modelComponent->GetAnimation();
    auto fsm = blackboard.FSM;
    if (blackboard.DistanceFromPlayer <= 3.0f)
    {
        return BT_SUCCESS;
    }
    else
    {
        if (animState != EnemyFSM::ECharacterState::WALK)
        {
            fsm->SetState(EnemyFSM::ECharacterState::WALK);
        }
        return BT_RUNNING;
    }
}
```

最后，AttackTask 类的 Update 函数利用 _Interval 变量作为计时器来跟踪攻击动画的持续时间。在计时器倒计时期间，该函数返回 BT_RUNNING。一旦 _Interval 达到 0，表示攻击动画已结束，该函数返回 BT_SUCCESS。

```
ETreeStatus AttackTask::Update(float DeltaTime)
{
    auto blackboard = _BT->GetBlackboard();
    auto modelComponent = blackboard.NPC->GetComponent<ModelComponent>();
    FSM::ECharacterState animState = (FSM::ECharacterState)modelComponent->GetAnimation();
    auto fsm = blackboard.FSM;
    if (animState != FSM::ECharacterState::ATTACK)
    {
        if (_Interval <= 0.0f)
        {
            fsm->SetState(FSM::ECharacterState::ATTACK);
            _Interval = 1.5f;
        }
    }
    else
    {
        _Interval -= DeltaTime;
        if (_Interval <= 0.0f)
        {
            return BT_SUCCESS;
        }
    }
    return BT_RUNNING;
}
```

现在你已经了解如何控制角色动画以及 NPC 如何做出决策，一个新的挑战出现了：导航。当 NPC 朝玩家移动时，它自然会选择最短的直线路径。但是，在大多数游戏中，障碍物通常会阻挡直接路线。NPC 如何绕过这些障碍物，遵循可通行的路径，并确定到达目标位置的最佳路线呢？

此挑战介绍了寻路的概念，这是游戏 AI 的一个基本方面。在各种寻路算法中，广泛使用的 A*（A-star）算法将是我们接下来关注的重点。

## 了解 A* 寻路

A*（A-star）是游戏开发中广泛用于寻路和决策的算法。它帮助 NPC 等角色绕过障碍物，高效地到达目标。该算法结合了两种基本策略：图遍历和启发式搜索，从而能够找到到达目的地的最短且成本最低的路径。

## A* 的工作原理

从本质上讲，A* 探索搜索空间（例如网格、图或导航网格），以找到从起点到目标的最佳路径。它通过考虑到达给定节点的成本以及从该节点到目标的预估成本来评估路径。

在下一节中，我们将首先介绍优先队列（也称为开放列表）的概念及其功能，这是 A* 算法使用的基本数据结构。

## 使用优先队列处理数据

在深入了解 A* 算法的细节之前，有必要理解优先队列的概念。

优先队列是一种专门的数据结构，其中元素根据其优先级值进行排列。与使用先进先出（FIFO）策略处理元素的标准队列不同，优先队列会先检索或删除优先级最高的元素。优先队列中的每个元素都关联一个优先级值，该值决定其在队列中的顺序。当新项目添加到队列时，它会根据其优先级值进行定位。




要更好地理解数据项如何添加到优先队列中以及如何从中检索，让我们考虑一个示例。假设我们有从点 A 到点 B 的三条路径，每条路径都有一个作为其优先级值的距离，如图 9.7 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_334_0.png)

图 9.7 - 从点 A 到点 B 的三条路径

这里，P1、P2 和 P3 是三条路径，距离分别为 20、12 和 18。图 9.8 说明了每条路径是如何被发现并入队的，随后根据距离以 P2、P3、P1 的升序出队：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_334_1.png)

图 9.8 - 使用优先队列处理 P1、P2 和 P3 路径

优先队列用于根据距离将找到的路径按升序排序。这意味着当从队列中出队第一条路径时，它始终是找到的路径中最短的。

## 计算路径节点优先级值

A* 算法维护一个路径节点的优先队列，每个节点都分配了一个按以下公式计算的分数：

```
f(n) = g(n) + h(n)
```

其中：

- g(n) 是从起点到达节点 n 的代价。
- h(n) 是从 n 到达目标的启发式估计代价。
- f(n) 是通过 n 的路径的总估计代价。

A* 优先处理 f(n) 最低的节点，确保首先探索最有希望的路径。

现在的问题是，我们如何在不同环境中采样和计算节点值？这引导我们讨论 A* 算法的通用性。

## A* 的通用性

A* 算法高度适应各种类型的环境和应用，展现了其通用性。这种适应性源于其能够自定义启发式函数和代价度量以适应特定场景。有三种常见的导航图类型作为路径查找的基础：

- 网格：这些非常适合基于方块的游戏，其中角色在 2D 平面上导航。
- 图：这些适合涉及连接和边的场景——例如交通网络。
- 导航网格：这些非常适合 3D 世界，允许角色在表面上导航、避开障碍物并遵循地形约束。

A* 不局限于物理导航。它也可以应用于基于图模型的决策场景。例如，在策略游戏中，A* 可以帮助 AI 确定实现目标（例如收集资源或建造单位）的最佳动作序列。

基于上述解释，我们将探讨一个示例，以更好地理解 A* 如何在导航图上识别最佳路径，并深入了解过程细节。

## 深入了解网格上的 A* 示例

想象一个 NPC 在充满障碍物（例如阻挡直接路径的墙壁）的基于网格的游戏世界中导航。NPC 必须从点 A 到达点 B（参见图 9.9）。每个网格单元都有关联的移动代价；例如，从一个单元移动到相邻单元会产生 1 的代价：

- 算法从点 A 开始，计算所有可达单元（例如单元 (2, 1) 和 (2, 2)）的 f(n)，并将这些单元添加到优先队列中。
- 然后它选择 f(n) 最低的节点，计算其邻居的 g(n) 和 h(n)，并更新路径。
- 该过程重复直到到达目标（点 B），并通过回溯节点重建路径。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_336_0.png)

图 9.9 - NPC 在网格地图上从点 A 走到点 B

通常有多条可能的路径可以到达目标位置，但 A* 确保选择最优路径。在图 9.9 中，绿色路径比红色路径更短，因此是最优选择。

我们已经介绍了 A* 算法的基本概念和核心机制。为了全面理解并有效应用这种路径查找方法，最好探索 Demo9c 项目中的其实现和源代码，这将是下一节的重点。

## Demo9c：带有角色移动的路径查找实战

了解 A* 路径查找的最佳方法是将其应用于实际项目。Demo9c 通过一个场景来说明这一点，其中角色必须从左上角的起点导航到右下角的目标点。环境是一个基于网格的导航图，带有随机放置的墙壁阻挡物，它们充当障碍物，阻止直接路径。

按下空格键触发迷宫生成，在地图上随机放置阻挡物。然后路径查找函数计算从起点到目标点的最短路径。一旦确定路径，角色将遵循路径，从起点移动到目标点。图 9.10 显示了一张截图，说明了角色在穿越迷宫时遵循的找到的路径。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_337_0.png)

图 9.10 - 使用 A-star 路径查找在迷宫中移动角色

我们需要首先定义的基础类是 A-Star.h 头文件中的 Node 结构体。节点表示导航网格中的一个路点，并存储路径查找所需的信息。每个节点都是构建最优路径的潜在候选项：

```
struct Node
{
    Vector3 Position; //Position of a grid cell
    int GridPos[2]; //Grid position on the grids
    float GCost, HCost; //stores G and H values
    Node* Parent; //The previous waypoint node
    Node(Vector3 pos, Node* parent = nullptr)
    : Position(pos)
    , GridPos(0, 0)
    , GCost(0)
    , HCost(0)
    , Parent(parent) {}
    //The function which calculates the F value
    float FCost() const
    {
        return GCost + HCost;
    }
};
```

其次，我们需要两个辅助函数。ManhattanDistance 函数计算启发式度量，表示在基于网格的系统中两点之间仅通过垂直和水平移动求和得到的最短路径。ReconstructPath 函数通过从目标节点使用父指针回溯到起始节点来构建最终路径，一旦到达目标。让我们按如下方式实现这些函数：

```
float ManhattanDistance(Node* p1, Node* p2)
{
    return (float)(abs(p1->GridPos[0] - p2->GridPos[0]) +
    abs(p1->GridPos[1] - p2->GridPos[1]));
}

vector<Vector3> ReconstructPath(Node* node)
{
    vector<Vector3> path;
    while (node != nullptr)
    {
        path.push_back(node->Position);
        node = node->Parent;
    }
    reverse(path.begin(), path.end());
    return path;
}
```

第三步是为优先队列定义 NodeComparer 结构体，它将比较两个节点的 FCost() 值以建立它们的顺序，确定哪个具有较低或较高的优先级：

```
struct NodeComparer
{
    bool operator()(Node* a, Node* b)
    {
        return a->FCost() > b->FCost();
    }
};
```

最后一步是实现 FindPath 函数，它是 A* 算法的核心。该函数迭代探索节点，计算它们的代价，并使用优先队列维护基于优先级的遍历。FindPath 函数从起始节点开始，通过计算 g-代价（实际代价）、h-代价（启发式估计）和 f-代价（f = g + h）来评估潜在路径，并动态更新开放列表和关闭列表。一旦到达目标节点，该函数将重建并返回最优路径。

我们将按如下方式实现：

```
vector<Vector3> AStarPathFinder::FindPath(Vector3& Start, Vector3& Target)
{
    //A priority queue containing all travelled nodes
    priority_queue<Node*, vector<Node*>, NodeComparer> OpenList;
    //A matrix indicating if a grid node has been visited
    vector<vector<bool>> ClosedList(GridSize,
    vector<bool>(GridSize, false));
    Node* startNode = new Node(Start);
    Node* targetNode = new Node(Target);
```



```
Maze::GetMazeCellRowCol(Start, startNode->GridPos[0], startNode->GridPos[1]);
Maze::GetMazeCellRowCol(Target, targetNode->GridPos[0], targetNode->GridPos[1]);
```

上面的代码初始化了所需的数据结构，包括 OpenList（优先队列）、ClosedList（用于跟踪每个网格单元是否已被访问的二维布尔矩阵）以及用于路径生成的 StartNode 和 TargetNode。

在路径查找开始之前，以下代码初始化起始节点的 GCost 和 HCost，然后将 StartNode 添加到 OpenList（实现为优先队列）中：

```
//Set the start node's G value to be 0
startNode->GCost = 0;
//Calculate the H value
startNode->HCost = ManhattanDistance(startNode, targetNode);
OpenList.push(startNode); //Enqueue the start node

int directions[4][2] = {
    {-1, 0}, {0, 1}, {0, -1}, {1, 0}};
    //These four vectors help lead to the left,
    //right, down, and up adjacent neighbours
```

在这里，directions 数组定义了用于定位当前节点周围四个相邻单元的向量。

完成这些初始步骤后，路径查找过程可以在以下代码中开始：

```
while (!OpenList.empty())
{
    //Get the shortest found neighbour node
    Node* currentNode = OpenList.top();
    OpenList.pop();

    int row = currentNode->GridPos[0];
    int col = currentNode->GridPos[1];
    ClosedList[row][col] = true; //Mark as a visited node

    //If it reaches the target node, return the found path
    if (currentNode->GridPos[0] == targetNode->GridPos[0]
    && currentNode->GridPos[1] == targetNode->GridPos[1])
    {
        return ReconstructPath(currentNode);
    }
    //Visit the four neighbour nodes
    for (const auto& dir : directions)
    {
        int row = currentNode->GridPos[0] + dir[0];
        int col = currentNode->GridPos[1] + dir[1];
        //If the neighbour node is valid and has not been visited
        if (Maze::IsValidNode(row, col)
        && !ClosedList[row][col])
        {
            float newGCost = currentNode->GCost + 1;
            Vector3 pos = Maze::GetCellPosition(row, col);
            Node* neighborNode = new Node(pos, currentNode);
            neighborNode->GridPos[0] = row;
            neighborNode->GridPos[1] = col;
            neighborNode->GCost = newGCost;
            neighborNode->HCost =
                ManhattanDistance(neighborNode, targetNode);
            //Add the new visited node to the priority queue
            OpenList.push(neighborNode);
        }
    }
    return {};
}
```

上面的代码块执行路径查找过程。FindPath 函数将当前节点标记为已访问，然后遍历其相邻节点。对于每个相邻节点，它计算 GCost 和 HCost 并将节点添加到 OpenList。然后，总成本最低的节点从 OpenList 中弹出并设置为新的当前节点。此过程持续进行，直到目标节点成为当前节点。最后，调用 ReconstructPath 函数来返回找到的路径。

你现在已经探索了 A* 路径查找算法的核心原理，包括其运作方式以及它如何应用于基于网格的环境中的导航。这些概念为理解游戏中的路径查找奠定了坚实基础。作为下一步，建议你下载并探索 Demo9c 项目，以检查和跟踪源代码，这将进一步巩固你的理解，并提供关于算法在实际场景中实现方式的实用见解。

## 摘要

本章深入探讨了传统 AI 算法及其在游戏开发中的应用。它首先介绍了用于控制玩家角色动画的有限状态机（FSM），实现了行走和攻击动作的无缝过渡，如 Demo9a 项目所示。

第二部分侧重于行为树（BT），用于指导 NPC 的决策。NPC 可以守卫区域、追逐玩家，或在玩家进入特定范围时攻击。Demo9b 展示了将行为树（BT）与有限状态机（FSM）和导航运动技术相结合，将这些工具结合起来以管理决策、动画过渡和运动。

最后，本章介绍了 A* 路径查找算法。通过使用 Demo9c，你学习了如何生成基于网格的迷宫，应用 A* 算法来寻找最优路径，并使用优先队列作为开放列表来探索相邻节点。该演示还说明了如何沿着确定的路径从起点移动角色到目标点。

在下一章中，我们将深入探讨现代 AI 技术，探索机器学习和深度学习如何改变游戏开发。

# 10 游戏 AI 的机器学习算法

AI 的快速发展释放了巨大的潜力，并在各个行业开辟了新的可能性，游戏行业也不例外。AI 技术已从基于规则的基础系统发展到机器学习和深度学习等更复杂的方法，使开发者能够创建更具动态性、响应性和智能性的游戏环境。AI 在游戏中的应用已从传统的 NPC 行为转向更复杂的系统，这些系统可以适应玩家行为、预测策略，甚至生成内容。这种演变不仅增强了游戏的真实感和沉浸感，还引入了以前难以想象的新游戏机制。

**神经网络**可以被训练来模拟复杂的决策过程，而**深度学习算法**可以处理大量数据以改进游戏性和角色交互。游戏行业的趋势越来越倾向于使用这些 AI 模型来驱动 NPC、程序化内容生成，甚至游戏设计元素。因此，玩家现在可以体验到充满活力和反应性的游戏，这些游戏会不断适应他们的策略和行为。

本章深入探讨现代 AI 技术，重点介绍神经网络、影子学习和深度学习。通过神经网络的实际 C++ 实现代码，本章提供了这些技术的实际应用，涵盖以下主题：

- 回顾 AI 的发展历程
- 学习神经网络的基本概念
- 理解神经网络如何进行预测
- 理解神经网络如何学习
- Demo10：AI 控制的炮塔防御游戏

在本章结束时，你将牢固掌握如何在游戏中应用神经网络。这包括构建网络模型、生成训练数据、训练 AI 模型，以及在游戏中使用训练好的模型来控制 NPC。

## 技术要求

从 GitHub 下载 Knight Visual Studio 解决方案。以下是仓库链接：
https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms

本章的演示项目位于 Knight Visual Studio 解决方案中（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight），具体位于以下项目名称下：

| 项目名称 | 描述 |
|---|---|
| Demo10 | AI 控制的炮塔 |

表 10.1 - 本章使用的示例项目

该项目演示了本章涵盖概念的实现，是理解所讨论算法实际应用的关键。

## 回顾 AI 的发展历程

人工智能（AI）已从早期的基于规则的系统发展为塑造当今世界的强大技术。在 20 世纪中叶，AI 始于符号推理和专家系统——这些机器遵循人类定义的规则，在有限的上下文中模拟决策。

然而，这些早期系统受限于有限的计算能力和数据，仅适用于狭窄的专业任务。20 世纪 80 年代和 90 年代发生了一场重大转变，更快的处理器、增加的存储空间以及 GPU 的兴起使 AI 能够处理复杂的计算和大型数据集。





这一进展为你即将在本章中探索的机器学习技术奠定了基础——这些系统从数据中学习，而不仅仅依赖于预先编程的规则。

计算能力的提升和数据的获取为人工智能的新时代敞开了大门：**机器学习（ML）**。一个重大突破发生在杰弗里·辛顿提出受人脑机制启发设计人工智能系统的想法时。这一想法促成了神经网络的发展，神经网络模拟大脑中神经元处理信息的方式。与传统的基于规则的人工智能不同，ML 系统从数据中学习以识别模式并进行预测。这种随时间学习和改进的能力意味着 ML 系统不需要针对每种情况进行手动编程，使它们更加灵活和强大。

**深度学习（DL）** 是 ML 的一个子集，它使用多层神经网络来处理大量非结构化数据，包括图像、音频和文本。这些先进的网络可以识别复杂模式并做出高度准确的预测。这种能力使得创新应用成为可能，例如 ChatGPT 和 DALL-E 等生成模型，它们可以生成书面内容和视觉艺术等创意输出。

即将到来的部分将探讨神经网络在游戏中的应用。通过考察其基础概念和实现，本部分旨在提供关于神经网络如何增强游戏中人工智能系统的见解，从而推动更智能的行为和更具沉浸感的交互。

在学习神经网络的工作原理之前，理解其基本构建块至关重要，包括神经元、层以及它们相互作用处理数据的方式。

## 学习神经网络的基本概念

一个**神经网络**，也称为**人工神经网络（ANN）**，是一种旨在以类似于人脑的方式处理信息的人工智能模型。它在相互连接的神经元之间传输信号，使网络能够根据输入数据学习模式并做出决策。

神经网络由相互连接的节点层组成，这些节点称为**神经元**。神经元连接也可以称为**突触**。神经元之间的每个连接都有一个**权重**，随着网络从数据中学习而调整。信号在神经元之间传输，使网络能够根据输入数据学习模式并做出决策。

神经网络基本上有三层：

- **输入层：** 此层接收原始数据或输入，例如图像、文本或数字。
- **隐藏层：** 这些层通过数学运算处理输入数据并提取模式或特征。网络可以有多个隐藏层，深度学习一词指的是具有许多此类层的网络。
- **输出层：** 此层根据输入数据输出最终结果，例如图像、文本或一组值。

让我们探索一个示例来解剖一个简单的浅层学习神经网络——一个仅包含一个隐藏层的神经网络——它有两个输入值、一个输出值，且隐藏层仅包含一个神经元：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_346_0.png)

图 10.1 - 一个简单的神经网络

基于图 10.1 中所示的概念，我们可以按如下方式在 C++ 中定义 Neuron 类：

```
class Neuron {
private:
    vector<float> _Weights; //Weights for the inputs
    float _Error; //Error
    float _Activation; //Activation
    float _Output; //Output
    float _Bias; //Bias
public:
    Neuron(size_t InputSize);
    void Activate(vector<float> inputs);
public:
    vector<float>& GetWeights() { return _Weights; }
float GetActivation() { return _Activation; }
float GetOutput() { return _Output; }
float GetError() { return _Error; }
void SetError(float Error) { _Error = Error; }
float GetBias() { return _Bias; }
void SetBias(float Bias) { return _Bias; }
}
```

在类定义中，此处的 private 部分声明了神经元所需的关键变量，包括 _Weights、_Error、_Activation、_Output 和 _Bias。您可以参考下一段中 Activate 函数的实现，以了解这些变量在预测期间如何用于调整网络。第二个 public 部分主要由类的设置器和获取器方法组成，这些方法提供对这些内部变量的访问和控制。

以下是类构造函数和 Activate 函数实现的代码：

```
Neuron::Neuron(size_t InputSize) {
//Using random values to initialize the weights and bias.
for (int i = 0; i < InputSize; i++) {
_Weights.push_back((float)((double)rand() / RAND_MAX));
}
_Bias = (float)((double)rand() / RAND_MAX);
}

void Neuron::Activate(vector<float> Inputs) {
//The number of inputs must match the weights' size
assert(Inputs.size() == _Weights.size());
//Calculate the activation value
_Activation = _Bias;
for (int i = 0; i < _Weights.size(); i++) {
_Activation += _Weights[i] * Inputs[i];
}

//Apply the activation function
_Output = NeuralNetwork::Sigmoid(_Activation);
}
```

类构造函数仅使用随机数初始化 _Weights 数组和 _Bias 变量。Activate 方法根据输入、权重和偏差值计算输出。

由于神经网络由层组成，包括输入层、输出层和一个或多个隐藏层，我们可以按如下方式定义 Layer 类：

```
class Layer
{
private:
    vector<Neuron*> _Neurons; //Neurons on this Layer
public:
    Layer(size_t NeuronSize, size_t InputSize);
    vector<Neuron*>& GetNeurons() { return _Neurons; }
};
```

最后，我们定义 NeuralNetwork 类。层数和每层中的神经元数量可以根据特定要求自定义。此外，我们可以将 Sigmoid 和 SigmoidDerivative 函数声明为类的 public 静态成员，以便方便访问：

```
class NeuralNetwork
{
public:
    static float Sigmoid(float x);
    static float SigmoidDerivative(float x);
private:
    vector<Layer*> _Layers; //The hidden and output Layers
    float LearningRate = 0.5f;
    vector<float> ForwardPropagate(vector<float>& Inputs);
    void BackPropagate(vector<float>& Targets);
    void UpdateWeights(vector<float>& Inputs);
public:
    NeuralNetwork(vector<size_t>& LayerSizes, float LearningRate = 0.5f);
    void Train(vector<float>& Inputs, vector<float>& Targets);
    vector<float> Predict(vector<float>& Inputs);
};
```

让我们澄清前面代码片段中的几点：

- Sigmoid 和 SigmoidDerivative 激活函数将在下一节中解释和实现。
- _LearningRate 变量是一个超参数，它决定了在每次更新时响应错误进行权重调整的程度。其值范围为 0 到 1，并影响模型的适应速度。较小的学习率会导致更新较慢但更精确，需要更多的训练轮次（epoch），而较大的学习率会导致更新更快且轮次更少。有关此内容的更多细节将在“训练模型”部分中介绍，同时也会涉及梯度下降的概念。
- ForwardPropagate、BackPropagate 和 UpdateWeights 函数代表训练神经网络的三个关键步骤。这些步骤在 Train 函数中执行，其详细实现将在下一节中讨论。
- Predict 函数调用 BackPropagate 函数以根据给定输入生成输出。

现在您了解了神经网络的基本组件和结构，我们将继续解释神经网络如何处理输入值以预测和生成输出。

## 理解神经网络如何预测

神经网络中用于生成输出值的预测过程称为前向传播。在此过程中，输入值通过网络的层传递，每个神经元对数据应用数学运算，例如乘以权重和加上偏差。每次运算的结果都会传递到下一层，直到产生输出。

此过程对于根据给定输入进行预测或决策至关重要，是神经网络中的关键机制。因此，每个神经元的权重在预测过程中起着至关重要的作用。

想象战场上一个防御塔，其任务是防止玩家攻占基地大门。防御塔的系统有两个输入：

- 玩家与防御塔之间的距离
- 防御塔瞄准玩家所需的角度差异



基于这些输入，系统会产生一个 0 到 1 之间的输出值，表示炮塔开火的可能性：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_350_0.png)

### 图 10.2 – 塔防游戏的截图

输入神经网络的数据通常会被归一化，以提高收敛性和训练稳定性。**归一化**确保一致的尺度，并减少不同特征幅值的影响。

让我们定义计算两个输入所使用的公式：

1. *输入 X1* 的公式将玩家与炮塔之间的距离归一化到 0 到 1 的范围内。其工作原理如下：

```
Input X1 = clamp(Distance / Vision Range, 0, 1)
```

其中：

- *距离* 是玩家与炮塔之间的当前距离。
- *输入 X1* 通过将 *距离* 除以 *视野范围*，并将归一化后的距离限制在 [0, 1] 范围内来计算，其中 0 表示玩家位于炮塔位置，1 表示玩家位于或超出最大视野范围。

2. Input X2 的公式将炮塔瞄准玩家所需的角度差异归一化到 0 到 1 的范围内。其工作原理如下：

```
Input X2 = Clamp(\frac{Angular Error}{180}, -1, 1)
```

其中：

- Angular Error 是炮塔前进方向与从炮塔指向玩家角色的向量之间的角度。
- Input X2 通过将 Angular Error 除以 180 度标度，并将归一化后的角度误差限制在 [-1, 1] 范围内来计算。

神经元的 Activate 函数使用两个输入，根据以下公式计算激活值：

```
y = b + \sigma \sum_{i=1}^{n} w_i x_i
```

其中：

- y 是输出 Y 值，即所有输入值乘以其连接权重之和。
- b 是偏置。
- w_i 是每个连接的权重。
- x_i 是输入值。
- \sigma 表示 Sigmoid 函数，用作相对于其输入的变化率。Sigmoid 函数定义如下：

```
\sigma(x) = \frac{1}{1 + e^{-x}}
```

请参阅图 10.3 所示的图表，该图表展示了 Sigmoid 函数的曲线。该函数将输入值压缩到 0 到 1 之间。当输入值远离 0（无论是正向还是负向）时，输出值分别趋近于 1 或 0，从而形成一条 S 形曲线。这种特性使得 Sigmoid 函数适用于将输入转换为概率或有界激活值。

### 图 10.3 - Sigmoid 函数图

> **延伸阅读**
> 有关激活函数的更多详细信息，请参阅 Geeks for Geeks 上的这篇文章：https://www.geeksforgeeks.org/activation-functions-neural-networks/

以下代码实现了 Predict、ForwardPropagation、Activate 和 Sigmoid 函数：

```cpp
vector<float> Predict(vector<float>& Inputs) {
    return ForwardPropagate(Inputs);
}

vector<float> ForwardPropagate(vector<float>& Inputs){
    vector<float> outputs;
    vector<float> inputs = Inputs;
    for (size_t layer = 0; layer < _layers.size(); ++layer) {
        outputs.clear();
        vector<Neuron*>& neurons = _layers[layer].GetNeurons();
        for (size_t i = 0; i < neurons.size(); ++i) {
            neurons[i].Activate(inputs);
            outputs.push_back(neurons[i].GetOutput());
        }
        inputs = outputs;
    }
    return outputs;
}

void Neuron::Activate(vector<float> Inputs) {
    _Activation = _Bias;
    for (int i = 0; i < _Weights.size(); ++i) {
        _Activation += _Weights[i] * Inputs[i];
    }
    _Output = Sigmoid(_Activation);
}

float Sigmoid(float x) {
    return (float)(1.0 / (1.0 + exp(-x)));
}
```

此代码片段实现了预测过程中使用的四个关键函数：

- Predict 函数仅调用 ForwardPropagate 函数来处理输入值并生成相应的输出。
- ForwardPropagate 函数获取输入值并逐层处理它们——从第一层开始，一直到最终层。在每一层中，它会调用 Activate 函数，根据前一层的输出计算每个神经元的值。此过程持续进行，直到最后一层神经元生成最终输出值。
- Activate 函数将输入值乘以其对应的权重，对结果求和，然后应用 Sigmoid 函数以生成神经元的输出。
- Sigmoid 函数应用 sigmoid 公式来调节神经元的激活强度。

在图 10.2 所示的示例中，单个预测输出用于控制炮塔的开火机制。例如，我们可以规定，如果输出值介于 0.6 和 1.0 之间，则会触发炮塔开火。

神经网络可以根据给定的输入生成输出，但由于误差，这些输出可能并不总是满足现实世界的需求。我们如何提高其准确性以更好地符合实际需求？解决方案在于使用训练数据来训练神经网络，这实际上会调整神经元的权重，并增强网络进行更精确预测的能力。

## 了解神经网络如何学习

预测过程表明，神经网络的输出由其输入连接的权重决定。调整这些权重以更好地适应不同的输入值，可以提高网络的准确性和性能。这种调整构成了学习过程的核心，网络会迭代更新其权重以最小化预测错误。这种对权重的迭代优化称为 **训练**。

要训练神经网络，会使用 **反向传播** 算法来有效调整权重。该过程包含四个关键步骤，我们将在后续章节中进行探讨。

### 步骤 1：预测输出

在此步骤中，神经网络使用一组训练数据输入来预测相应的输出。例如，参考图 10.2，如果训练数据包含从炮塔到玩家的距离和开火角度误差，则网络会处理归一化后的输入，以预测炮塔是否应该开火。

### 步骤 2：计算输出错误

对于每个预测输出值，使用训练数据中的目标值来计算错误。错误可以使用以下公式进行评估：

\(\delta_{output} = \hat{y} - y\)

其中：

- \(\delta_{output}\) 是输出的误差
- \(\hat{y}\) 是实际目标值
- \(y\) 是预测输出值

### 步骤 3：向后传播错误

反向传播过程从输出错误开始，逐层向后通过所有神经元传播错误，最终到达输入层。

下面的公式说明了隐藏层神经元 j 的过程，其中错误从输出层向后传播。隐藏层中每个神经元的错误计算方式为：后续层的错误之和乘以相应的权重，然后再乘以 Sigmoid 函数的导数：

\(\delta_j = \sigma'(\sum_{i=1}^{n} (\hat{y}_i - y_i) * w_i)\)

其中：

- \(\delta_j\) 是当前层中神经元 j 的误差，当前层可能是输入层或隐藏层。
- \((\hat{y}_i - y_i)\) 是后续层中神经元 i 的误差，后续层可能是隐藏层或输出层。
- \(w_i\) 是当前层神经元 j 与下一层神经元 k 之间的权重。
- \(\sigma'\) 是定义如下的 SigmoidDerivative 函数：

\(\sigma'(x) = x * (1 - x)\)

Backpropagation 和 SigmoidDerivative 函数可以使用以下代码实现：

```cpp
void BackPropagate(vector<float>& Targets) {
    size_t i;
    float error, output;
    vector<Neuron>& outputs = _Layers.back().GetNeurons();
    assert(Targets.size() == outputs.size());
    //Calculate the errors for the outputs
    for (i = 0; i < outputs.size(); ++i) {
        output = outputs[i].GetOutput();
        float derivative = SigmoidDerivative(output);
        error = Targets[i] - output;
        outputs[i].SetError(error * derivative);
    }
    //Calculate errors for hidden layers' neurons
    for (int layer = (int)_Layers.size() - 2; layer >= 0; --layer) {
        vector<Neuron>& neurons = _Layers[layer].GetNeurons();
```





```
for (size_t i = 0; i < neurons.size(); ++i) {
    error = 0.0f;
    vector<Neuron&> nextLayerNeurons = _layers[layer + 1].GetNeurons();
    for (size_t j = 0; j < nextLayerNeurons.size(); ++j) {
        error += nextLayerNeurons[j].GetWeights()[i] *
        nextLayerNeurons[j].GetError();
    }

    output = neurons[i].GetOutput();
    float derivative = SigmoidDerivative(output);
    neurons[i].SetError(error * derivative);
}
}

float SigmoidDerivative(float x) {
    return (float)(x * (1.0 - x));
}
```

前面的代码片段主要实现了 BackPropagate 函数，该函数从最后一层的神经元开始，逆向传播至第一个隐藏层。在此过程中，它利用已知的输出值计算每个神经元的误差。

SigmoidDerivative 函数通过将 sigmoid 值乘以 (1 减去 sigmoid 值) 来计算导数，遵循标准公式。

## 步骤 4：更新权重

在神经网络中更新权重的过程涉及根据反向传播过程中通过网络传回的误差来调整权重。图 10.4 说明了反向传播过程如何更新两个神经网络的神经元权重——上方的网络只有一个隐藏层，下方的网络有两个隐藏层：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_357_0.png)

![](img/175d555d71dc6eb73bedfa229b3f8dfe_357_1.png)

## 图 10.4 - 通过反向传播更新神经元权重

该过程的作用是根据从损失函数关于该权重的梯度推导出的公式，更新每个连接第 l-1 层神经元 i 与第 l 层神经元 j 的权重 $w_{ij}$：

```
$w'_{ij} = w_{ij} + \eta * \delta_j * y_i$
```

其中：

- $w'_{ij}$ 是神经元 i 与神经元 j 之间连接的新权重。
- $w_{ij}$ 是神经元 i 与神经元 j 之间连接的旧权重。
- \(\eta\) 是学习率。
- \(\delta_j\) 是后续层的误差，该层可能是隐藏层或输出层。
- \(y_j\) 是后续层中神经元 j 的输出，该层可能是隐藏层或输出层。
- \(y_i\) 是前一层中神经元 i 的输出，该层可能是隐藏层或输入层。此过程重复多次迭代（epoch），以最小化误差并提高模型的准确性。

基于上述权重计算公式，UpdateWeights 函数可以实现如下：

```
void NeuralNetwork::UpdateWeights(vector<float>& Inputs) {
    vector<float> inputs;
    for (size_t layer = 0; layer < _layers.size(); ++layer) {
        if (layer == 0) {
            inputs = Inputs;
        } else {
            inputs.clear();
            vector<Neuron>& prevLayerNeurons = _layers[layer - 1].GetNeurons();
            for (size_t i = 0; i < prevLayerNeurons.size(); ++i) {
                inputs.push_back(prevLayerNeurons[i].GetOutput());
            }
        }
        vector<Neuron>& neurons = _layers[layer].GetNeurons();
        for (size_t i = 0; i < neurons.size(); ++i) {
            vector<float>& weights = neurons[i].GetWeights();
            for (size_t j = 0; j < inputs.size(); ++j) {
                weights[j] += -_LearningRate * neurons[i].GetError() * inputs[j];
            }
            neurons[i].SetBias(neurons[i].GetBias() + _LearningRate * neurons[i].GetError());
        }
    }
}
```

UpdateWeight 函数遍历每一层中的所有神经元，利用反向传播过程中计算出的误差来更新每个神经元的输入权重。

我们已经研究了实现神经网络的细节，包括其学习和预测结果背后的理论。为了更深入地了解神经网络在游戏开发中的应用，我们将探索 Demo10，它将在下一节中介绍。

## Demo10：AI 控制的炮塔防御游戏

Demo10 演示了如何使用神经网络模型来控制游戏场景中的炮塔。这个演示不仅为探索影子学习模型提供了基础，还涉及一种更高级的 DL 模型，该模型利用多个隐藏层并可以管理多个输出，以预测和控制更复杂的系统。

在这个演示中，当玩家进入炮塔的视野范围时，炮塔可以旋转并瞄准玩家。如果玩家进入炮塔的攻击范围，它就开始开火。

为了满足这些要求，设计了一个具有两个输入的新神经网络模型（参见图 10.5）：到玩家的距离和瞄准角度误差。该模型还包括两个输出：一个用于确定炮塔是否应该开火，另一个用于控制炮塔的旋转。

为了适应此场景所需的更复杂控制，该模型增强了两个隐藏层（Neuron1x 和 Neuron2x）。两个隐藏层各包含三个神经元，为神经网络提供了适当的能力来有效处理和响应输入。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_359_0.png)

图 10.5 - 用于炮塔控制的 DL 神经网络

在图 10.5 所示的网络模型中，第一层的神经元可以分析如下：

- **Neuron1：** 该神经元同时考虑距离和角度误差因素，反映了它对这些输入综合影响的关注。
- **Neuron2：** 该神经元仅关注距离因素，忽略角度误差因素。为了实现这一点，X2（表示角度误差）与 Neuron2 之间连接的权重被设置为非常低的值甚至为零。
- **Neuron3：** 相反，该神经元仅对角度误差因素感兴趣，忽略距离因素。为了反映这一点，X1（表示距离）与 Neuron3 之间连接的权重被设置为非常小的值或零。

分析这些连接权重的目的是为了提供关于第一层神经元如何工作的见解，以及该层包含三个神经元的理由。这种理解将为您将来设计自己的神经网络模型奠定基础。

> **重要提示**
>
> 没有固定的标准或规则来确定神经网络的层数和神经元数量。架构取决于特定问题和数据特征。一般思路是从一个影子网络开始，进行实验、测试，并迭代改进网络结构。

## 开始训练和游玩 Demo10

Demo10 启动时提供两个选项，可通过按 F1 或 F2 访问。这些选项允许您在影子学习模型和 DL 模型之间进行选择。影子学习模型使炮塔仅在玩家位于其攻击范围和射击扇区内时才能开火。除了开火控制之外，DL 模型还增加了炮塔旋转并瞄准玩家的功能。

在游戏过程中，使用 WASD 键在游戏地图上导航玩家角色：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_361_0.png)

图 10.6 - AI 控制的炮塔防御

让我们先编写代码来定义 TurretController 类。

## 使用 TurretController 类控制炮塔

为了处理炮塔的训练和控制，添加到 Demo10 的核心类是 TurretController 类。以下是声明 TurretController 类的代码片段：

```
class TurretController {
private:
	NeuralNetwork* _ANN; //Artificial Neural Network
	Scene* _Scene; //The game scene
	SceneActor* _Cannon; //The turret cannon
	Vector3 _CannonDir = Vector3{ 0.0f, 0.0f, -1.0f }; //The cannon's aiming direction

	float _CannonRotAngle = 0.0f; //The cannon's rotation angle
	float _AttackRange = 15.0f; //The turret's attack range
	float _FiringArc = 20.0f; //The turret's firing arc in degrees
	float _TurnSpeed = 8.0f; //The turret's turning speed
	float _VisionRange; //The turret's vision range
	Vector3 _FiringDir; //The firing direction

private:
```





```cpp
float _Isloaded; //The cannon is loaded or not
SceneActor* _Fireball; //The Fireball actor
float _FireballDuration = 1.5f; //The fireball's lifetime
float FireballSpeed = 15.0f; //The fireball's speed
public:
int Trained = 0; //Indicates whether the ANN is trained
public:
TurretController(Scene* Scene, SceneActor* Cannon);
~TurretController();
void InitANN(int Method); //1-shadow learning, 2-deep learning
void Train(int Method, int SampleCount = 100000, int epochs = 1);
void Update(float DeltaTime);
};
```

上面的代码片段定义了 TurretController 类，包括其变量和成员函数，如构造函数、析构函数以及 InitANN 和 Train 方法。

现在，让我们来查看 InitANN 函数，以了解它如何为影子学习和 DL 方法初始化网络模型：

```cpp
void TurretController::InitANN(int Method) {
srand(time(NULL));
if (Method == 1) {
vector<size_t> layerSizes;
layerSizes.push_back(2); //Input Layers: 2 inputs
layerSizes.push_back(1); //Hidden layer: 1 neuron
layerSizes.push_back(1); //Output Layer: 1 neuron
_ANN = new NeuralNetwork(layerSizes, 0.3f, false);
}
else if (Method == 2) {
vector<size_t> layerSizes;
layerSizes.push_back(2); //Input Layers: 2 inputs
layerSizes.push_back(3); //Hidden layer 1: 3 neurons
layerSizes.push_back(3); //Hidden layer 2: 3 neurons
layerSizes.push_back(2); //Output Layers: 2 outputs
_ANN = new NeuralNetwork(layerSizes, 0.1f, true);
}
}
```

InitANN 函数根据所选方法初始化网络模型：

- Method == 1：这将创建一个具有 2 个输入、1 个输出以及仅包含 1 个神经元的单个隐藏层的影子学习模型。
- Method == 2：这将生成一个具有 2 个输入、2 个输出以及两个隐藏层（每个隐藏层包含 3 个神经元）的深度学习模型。

此外，NeuralNetwork 类的构造函数接受以下三个参数：

- LayersSizes：指定每一层的大小和每层中的神经元数量，用于定义网络架构。
- LearningRate：控制模型适应问题的速度。我们将在下一节进一步讨论。
- MinusActivation：指的是应用于网络的激活函数。它决定输入和输出范围应该是 [0,1]（如果设置为 false）还是 [-1,1]（如果设置为 true）。

虽然 Sigmoid 激活函数非常适合 0 到 1 范围的输出，但某些场景需要 [-1 到 1] 范围的输出。在这种情况下，会使用 TanH 及其导数 TanHDerivative 等激活函数：

```cpp
static float TanH(float x) {
    return tanh(x);
}

static float TanHDerivative(float x) {
    return 1.0f - x * x;
}
```

图 10.7 显示了 TanH 激活函数的曲线。如图所示，当输入值（x）小于 -0.25 时，输出接近 -1。相反，当 x 超过 0.25 时，输出接近 +1。该函数将线性输入信号转换为介于 -1 和 +1 之间的非线性输出。它显示了 TanH 激活函数的曲线。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_364_0.png)

图 10.7 - TanH 激活函数图

在完成所有 TurretController 成员函数的实现后，我们准备开始训练 AI 模型。但是，在开始训练过程之前，有必要讨论如何使用适当的学习率来控制训练和评估结果。我们将在下一节探讨此话题。

## 了解学习率、时代和训练成本

DL 神经网络使用梯度下降法进行训练，这是一种迭代学习算法，使用训练数据集更新模型。

学习率是神经网络训练中的关键超参数，通常在 0.0 到 1.0 之间。它决定模型适应问题的速度。选择合适的学习率是训练 DL 模型中最关键的挑战之一，因为它对模型性能有重大影响。

在选择学习率时，还需要进一步了解和理解两个相关概念——批次和时代：

- 批次大小：这是一个超参数，表示在更新权重之前处理的训练样本数量。
- 时代数量：这是一个超参数，表示学习过程将遍历整个训练数据集的总次数。

较小的学习率会导致每个步骤中权重的更新量较小，需要更多的时代进行训练。相比之下，较大的学习率会导致权重快速更新，这可能导致模型过快收敛甚至错过最优解，尽管它通常需要较少的训练时代。

现在你了解了调整学习率、批次大小和时代以训练模型的概念，下一步是学习如何有效地评估和评价训练过程。因此，了解如何以最优成本实现目标至关重要。这引入了训练成本和梯度下降的概念。

## 了解训练成本和梯度下降

在神经网络模型训练的反向传播过程中，学习涉及一种称为梯度下降的技术。该方法通过最小化成本来优化权重和偏差，成本衡量实际输出和预测输出之间的差异。

以下公式常用于计算权重更新的一次训练迭代的成本，引导模型实现最小化成本的目标：

```
C = \sum_{i=1}^{n} \frac{(\hat{y}_i - y_i)^2}{2}
```

其中：

- C 是总成本
- \hat{y} 是实际目标值
- y 是预测输出值

图 10.8 说明训练迭代如何逐步下降（反复沿着每个点的斜率或切线移动到较低点）以达到所需目标：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_365_0.png)

图 10.8 - 梯度下降方法

在对模型训练有扎实理解后，让我们现在探讨 TurretController 如何生成训练数据集并利用它们来训练模型。

## 训练模型

要训练模型，第一步是获取训练数据。由于炮塔的控制逻辑可以通过编程方式定义，我们编写代码随机生成两个示例训练数据集，涵盖各种场景，确保炮塔遵守以下规则：

- 对于方法 1 和方法 2，只有当玩家在其攻击范围和射击弧度内时，炮塔才会向玩家开火。
- 对于方法 2，当玩家在其视野范围内时，炮塔还会转身瞄准玩家。

首先，让我们仔细看看传递给 TurretController 类 Train 函数的参数：

```cpp
void Train(int Method, int SampleCount, int epochs);
```

让我们按如下方式分解这些元素：

- Method：一个标志，设置为 1 或 2，指示将训练和使用影子学习模型还是 DL 模型
- SampleCount：指定为训练生成的示例数据点数量
- Epochs：定义用于训练模型的时代数量

对于影子学习模型的训练，每个训练数据样本包含两个输入和一个输出：

- Distance 输入是归一化的距离值，范围从 0 到 1：
- 例如，如果炮塔的视野范围是 30，攻击范围是 15，那么在 0 到 15 之间随机生成的距离将被归一化为 0 到 0.5 之间的值。
- 如果距离在 15 到 30 之间（或更远），归一化值将在 0.5 到 1 之间。
- Angle Error 输入是归一化的角度误差：
- 例如，如果炮塔的射击弧度是 20 度，那么在 0 到 20 之间随机生成的角度将具有 0 到 0.11 之间的归一化值（计算为 20/180）。
- 此范围外的任何角度将具有大于 0.11 且最高为 1 的归一化值。
- 输出有两个可能的值：1 或 0：
- 值为 1 表示炮塔应该开火，而 0 表示不应该开火。
- 此输出是通过评估随机生成的距离和角度误差是否满足开火条件来确定的。

首先，让我们看看 Train 函数实现的整体结构：

```cpp
void Train(int Method, int SampleCount, int epochs) {
vector<float> inputs;
vector<float> targets;
vector<float> sampleData;
vector<vector<float>> dataset;
InitANN(Method);
if (Method == 1) {
//Methods 1 process
}
else if (Method == 2) {
//Method 2 process
}
Trained = Method;
}
```

Train 函数执行三项主要任务：

1. 它首先定义四个用于构建神经网络的向量数据集，并通过调用 InitANN 函数初始化网络。
2. 然后它检查 Method 的值，以确定是使用影子学习（当 Method == 1）还是 DL（当 Method == 2）来训练模型。
3. 最后，它将 Trained 标志设置为训练方法的值，指示模型已成功训练。





现在，让我们深入了解生成将用于方法1的测试数据的实际代码实现：

```
for (int i = 0; i < SampleCount; ++i) {
    inputs.clear();
    targets.clear();
    sampleData.clear();
    //Generate the distance input
    int distance = rand() % (int)_VisionRange;
    float distanceInput = Clamp((float)distance / _VisionRange, 0.0f, 1.0f);
    //Generate the angle error input
    int angleError;
    if (i % 3 == 0) {
        angleError = rand() % 181;
    }
    else {
        int firingArc = (int)_FiringArc;
        angleError = rand() % ((int)firingArc / 2 + 1);
    }
    float angleErrorInput = Clamp((float)angleError / 180.0f, 0.0f, 1.0f);
    inputs.push_back(distanceInput);
    inputs.push_back(angleErrorInput);
    //Determine the output value for firing
    if (distance > 0 && distance <= _AttackRange && angleError <= _FiringArc * 0.5f) {
        targets.push_back(1.0);
    }
    else {
        targets.push_back(0.0);
    }
    //Push the sample data into the dataset
    sampleData.clear();
    sampleData.push_back(inputs[0]);
    sampleData.push_back(inputs[1]);
    sampleData.push_back(targets[0]);
    dataset.push_back(sampleData);
}
```

上面的代码片段使用影子学习模型生成用于训练网络的训练数据。它使用循环遍历所有样本数据，并在循环体中包含以下四个步骤：

- 1. 它随机生成 distanceInput 和 angleErrorInput 的值，并将它们推入 inputs 数据集。
- 2. 它随机生成相应的 targets 输出值。
- 3. 它将生成的 inputs 和 target 对推入 sampleData。
- 4. 它将所有 sampleData 行推入 dataset 矩阵，为在模型训练中使用做准备。

为方法2生成训练数据与方法1类似，但有几个关键区别：

- 角度误差输入范围为 -180 到 180 度，因此归一化后的输入范围为 -1 到 1。
- 第二个输出使用三个值控制炮塔对玩家的瞄准：-1 表示逆时针转动，1 表示顺时针转动，0 表示无移动。

下面是说明此差异的代码：

```
//Generate the distance input
int distance = rand() % (int)_VisionRange;
float distanceInput = Clamp((float)distance / _VisionRange, 0.0f, 1.0f);
//Generate the angle error input
int angleError;
if (i % 2 == 0) {
    angleError = 180 - rand() % 361;
} else {
    int firingArc = (int)_FiringArc;
    angleError = _FiringArc / 2 - (rand() % ((int)firingArc + 1));
}
float angleErrorInput = Clamp((float)angleError / 180.0f, -1.0f, 1.0f);
inputs.push_back(distanceInput);
inputs.push_back(angleErrorInput);
//Determine the first output value for firing
float halfFiringArc = _FiringArc * 0.5f;

if (distance >= 0 && distance <= _AttackRange &&
    angleError >= -halfFiringArc && angleError <= halfFiringArc) {
    targets.push_back(1.0);
}
else {
    targets.push_back(0.0);
}
//Determine the second output value for turning the turret
targets.push_back((float)sign(angleError));
//Push the sample data into the dataset
sampleData.clear();
sampleData.push_back(inputs[0]);
sampleData.push_back(inputs[1]);
sampleData.push_back(targets[0]);
sampleData.push_back(targets[1]);
dataset.push_back(sampleData);
```

上面的代码片段演示了方法2的训练数据生成。与方法1不同的行已加粗突出显示，以强调更改。

> **注意**
> 
> 除了编写代码生成训练数据之外，还有许多不同的方法来收集训练数据。根据项目不同，数据可以通过手动标记、用户交互日志、模拟环境甚至现实世界传感器来收集。所选方法通常取决于正在训练的模型类型及其使用的上下文。

运行前面的代码后，我们可以获得训练数据。现在剩下要做的就是使用循环将训练数据输入模型，对其进行训练，然后评估每个时代的代价值：

```
for (int epoch = 0; epoch < epochs; ++epoch) {
    //Train the model.
    for (int i = 0; i < dataset.size(); ++i) {
        inputs.clear();
        targets.clear();
        inputs.push_back(dataset[i][0]);
        inputs.push_back(dataset[i][1]);
        targets.push_back(dataset[i][2]);
        if (Method == 2) {
            targets.push_back(dataset[i][3]);
        }
        _ANN->Train(inputs, targets);
    }
    //Evaluate the cost
    double overallCost = 0.0;
    for (int i = 0; i < dataset.size(); ++i) {
        inputs.clear();
        inputs.push_back(dataset[i][0]);
        inputs.push_back(dataset[i][1]);
        targets.clear();
        targets.push_back(dataset[i][2]);
        if (Method == 2) {
            targets.push_back(dataset[i][3]);
        }
        vector<float> outputs = _ANN->Predict(inputs);
        float cost = (targets[0] - outputs[0]) * (targets[0] - outputs[0]) *
        0.5f;
        if (Method == 1) {
        overallCost += cost;
        }
        else if (Method == 2) {
        float cost1 = (targets[1] - outputs[1]) * (targets[1] - outputs[1])
        * 0.5f;
        targets.push_back(dataset[i][3]);
        overallCost += cost + cost1;
        }
    }
}
```

前面的代码片段使用生成的训练数据来训练AI模型。它运行指定数量的时代，遍历数据集中的每一行。对于每个训练样本，它执行以下步骤：

- 1. 调用 ANN 的 Train 函数以更新模型。
- 2. 调用 Predict 函数以获取模型的预测。
- 3. 将预测输出与目标值进行比较以计算代价。

启动游戏并试一试。当你按下 F1 时，将选择方法1来训练影子学习模型；当你按下 F2 时，将选择方法2来训练深度学习模型。模型的初始化和训练方式不同，因此请参阅以下矩阵来比较差异：

| 方法 # | 1 | 2 |
| :--- | :--- | :--- |
| 学习类型 | 影子学习 | 深度学习 |
| 输入 | 2 | 2 |
| 输出 | 1 | 2 |
| 隐藏层 | 1 (神经元: 1) | 2 (神经元: 3, 3) |
| 学习率 | 0.3 | 0.1 |
| 训练样本 | 10000 | 10000 |
| 时代 | 1 | 3 |

表 10.2 – 两种不同训练方法的比较矩阵

有关 Demo10 的更多实现细节，请参阅下载的 Knight 解决方案并查看 Demo10 项目的源代码。

Demo10 中的训练模型有效地控制了炮塔，如预期般。为了进一步优化性能，建议调整学习率、时代数、层数和神经元数量，并分析代价，以提高训练准确性、改进预测性能并最小化代价。

## 摘要

本章探讨了最突出的人工智能技术之一——深度学习，并介绍了神经网络、影子学习、训练评估和梯度下降等基本概念。

我们首先回顾了现代人工智能的历史和演变，为当前人工智能技术的状态及其巨大潜力提供了背景。接下来，我们介绍了神经网络的基本元素和结构，并在 C++ 中实现了一个 NeuralNetwork 类来演示这些概念。

然后，我们研究了网络如何根据输入数据进行预测。提供了前向传播和激活函数的详细解释，以说明神经网络如何为每个神经元计算输出。

人工智能模型开发的一个关键方面是训练神经网络。我们介绍了反向传播过程和 Sigmoid 函数的导数，以解释如何计算错误并在训练期间用于更新权重。

最后，我们探索了 Demo10 项目，展示了如何为此演示生成训练数据，以及学习率、批量大小和时代数如何影响训练过程。我们还介绍了代价计算公式以及梯度下降在训练人工智能模型中的应用。

尽管本章涵盖了现代人工智能的基础方面，但许多值得探索的高级主题超出了本书的范围。我们鼓励你继续学习和探索在线资源，以深入人工智能领域。

在完成所有技术章节后，你现在已经建立了一个全面的工具包，包含现代游戏开发所需的实用技能和理论知识。下一章将回顾你所取得的一切成就，并探讨你如何在未来继续成长为一名游戏开发者。





# 第 4 部分

## 回顾与展望

在本书的最后一部分，是时候退后一步，回顾你所走过的旅程了——从构建数据结构和算法的坚实基础，到掌握游戏开发中的图形、动画和人工智能。本部分既是对你所学内容的回顾，也是你作为开发者持续成长的路线图。

你将重温每个章节的关键里程碑，更广泛地了解各个主题如何相互关联，形成一套完整的实用技能。更重要的是，本章展望未来，提供深化专业知识、探索高级概念的策略，并帮助你在不断发展的游戏开发世界中保持参与感。

无论你的目标是专注于 AI、成为实时渲染专家，还是带领开发团队，本部分的课程旨在激励你迈出下一步，并培养持续学习的思维模式。

本部分包含以下章节：

- *第 11 章，继续你的学习之旅*

# 11

# 继续你的学习之旅

当我们到达《使用数据结构和算法的实用 C++ 游戏编程》的最后一章时，是时候回顾我们共同走过的旅程，回顾你所获得的丰富知识和技能，并展望你游戏开发职业生涯的未来。

本章不仅是对你所学内容的总结，也是扩展专业知识、探索游戏开发新领域、在持续学习之旅中保持动力的指南。

在本章中，我们将介绍以下关键方面：

- 回顾你的旅程
- 为你的游戏项目扩展 Knight
- 展望未来

## 回顾你的旅程

我们刚刚完成了一次使用 C++、raylib 和 Knight 框架进行现代游戏开发的全面旅程。*第 1 章*通过指导你完成 C++ 游戏开发环境的基本设置，拉开了序幕。通过介绍 raylib 图形库和 *Knight*——一个自定义的面向对象 C++ 游戏框架——开篇章节确保你具备了深入参与后续章节所需的技术背景和实践工具。

冒险在第 2 章中继续，探索核心数据结构。我们发现，数组、列表、栈和队列构成了游戏逻辑的支柱，即使在最基本的可玩原型中也是如此。通过示例项目，本书展示了这些数据结构如何与实体系统集成，从而实现响应式游戏玩法、实时输入处理和简单的弹出式 UI 导航。

在此基础上，第 3 章深入探讨了赋予游戏生命的基本算法。随机化、选择、洗牌、排序和程序化生成都得到了详细介绍，每个算法都配有 C++ 示例项目。在这里，我们了解到，使游戏引人入胜的不可预测性和多样性，都建立在强大的算法思维和实现之上。

当我们深入图形和渲染领域时，你对 2D 和 3D 技术都有了了解（参见第 4–7 章）。

视觉叙事是游戏开发的核心，而转向 2D 图形技术凸显了这一点。第 4 章深入探讨了如何使用现代 GPU 高效地加载、处理和渲染图像。它解释了纹理格式和内存管理的关键重要性，使你具备优化性能和质量的知识。颜色和 Alpha 混合、视差滚动、等距渲染和动态 2D UI 元素等技术得以实现，让你有能力创造充满活力、视觉效果引人注目的 2D 世界。

在牢固掌握 2D 图形之后，你随后被引入了 3D 图形的沉浸式领域。第 5 章解释了相机系统的数学原理和实现，从第一人称视角到电影式轨道和顶部策略相机。每个相机系统都从概念和实践两个方面进行了探讨，展示了深思熟虑的视角设计如何塑造玩家在游戏世界中的体验和导航可能性。

在 3D 渲染的核心，第 6 章对图形管道进行了全面的考察，从顶点变换到片元着色。你了解了数据如何从 CPU 流向 GPU，着色器如何编写和使用，以及光照和表面细节如何计算和显示。特别关注了着色器编程，教你如何编写顶点和片元着色器，管理坐标空间，并实现法线贴图等效果以增加真实感。

随着渲染场景复杂度的增加，技术挑战也随之增多。第 7 章指导你构建完整的 3D 游戏世界，教授如何高效渲染包含多个对象的大型场景、由高度图生成的地形、天空盒带来的大气效果，以及使用多通道渲染的真实光照和阴影技术。广告牌和粒子系统等技术被无缝集成，创造出既高性能又视觉丰富的世界。

当然，角色是任何互动故事的核心。第 8 章介绍了角色动画的原理和实现，从基本的关键帧系统到高级骨骼动画和反向运动学。通过掌握动画混合和平滑过渡，你获得了创造栩栩如生、富有表现力的角色的能力，其动作既自然又动态。

没有智能行为的游戏是不完整的。在第 9 章中，我们介绍了几种经典的游戏 AI 实现：有限状态机（FSM）、行为树和 A* 寻路。它们为开发可信的 NPC 和具有挑战性的游戏场景提供了强大的框架。通过构建控制角色行为、转换和导航的 AI 系统，你获得了创造引人入胜且响应灵敏的游戏体验的技能。

最后，第 10 章打开了现代 AI 世界的大门。通过介绍神经网络、训练过程和梯度下降的基础知识——全部使用 C++ 实现——本章为将机器学习融入游戏奠定了基础。我们亲眼目睹了如何实现、训练和评估简单的神经网络，理解了学习率、批量大小和时代数等参数的影响。

到第 10 章结束时，你不仅在理论上有所了解，而且在游戏开发的每个主要学科上都掌握了实践技能：

- 使用 raylib 和 Knight 设置和使用 C++ 游戏开发环境
- 将核心数据结构和算法应用于实际游戏场景
- 实现 2D 和 3D 渲染管道，优化性能和视觉质量
- 为沉浸式游戏开发复杂的相机系统
- 编写和调试用于高级图形效果的着色器
- 构建完整的 3D 场景，包括地形、光照、阴影、粒子和天空盒
- 使用骨骼和程序化技术为角色制作动画
- 使用传统和现代方法构建 AI
- 在游戏中应用深度学习原理和神经网络编程

综合起来，这些关键学习构成了中级和高级游戏开发者全面技能的基础。

从对图形硬件和内存的底层处理，到 AI 驱动游戏的高级编排，本书提供了构建现代、交互式且视觉惊艳游戏的全面教育。无论是创建 2D 或 3D 世界、为角色制作动画，还是整合传统和深度学习 AI，你都将带着信心和专业知识，迎接任何当代游戏开发挑战。

然而，这远不是旅程的终点。我们还有很多可以进一步探索的内容。

## 为你的游戏项目扩展 Knight

继续学习之旅的最佳方式是为你的游戏项目扩展 Knight。现在，让我们将所有学习成果汇集起来，构建你的游戏项目。

## 通过组件扩展渲染功能

在第 1 章中，我们介绍了 Knight 的 Component 类的用途，在第 7 章中，我们演示了如何扩展 Component 类以实现各种渲染技术。

Component 类是创建出现在屏幕上的视觉元素的基础。Knight 的内置组件以及我们在前面章节中创建的组件，都支持一系列渲染功能，包括以下内容：

| 组件名称 | 描述 |
|---|---|
| PlaneComponent | 这些是基础组件 |
| CubeComponent | |
| SphereComponent | |
| CylinderComponent | |
| ModelComponent | 支持渲染 raylib Model 类 |
| BillboardComponent | 支持广告牌和粒子效果渲染 |
| ParticleComponent | 支持粒子效果渲染和模拟 |





| 组件名称 | 描述 |
|---|---|
| HMapTerrainModelComponent | 支持高度地图地形渲染 |
| QuadTreeTerrainComponent | 支持四叉树渲染 |

表 11.1 - 可用组件摘要

这些组件涵盖了最常见的渲染需求，通过利用场景的层级结构，你可以将它们组合起来创建更复杂的效果。

你希望你的游戏中的巫师手里握着一个魔法火球吗？或者让你的主角站在一张飞行的魔法地毯上？这些效果可以通过将火球粒子组件附加到巫师 ModelComponent 的特定手部 Mesh 上，或者将角色的 ModelComponent 设置为魔法地毯 ModelComponent 的子对象来实现。

当然，你自己的游戏项目也可能需要导入 FBX 3D 模型（一种由 Maya 和 Motion Builder 支持的流行 3D 模型格式）。在这种情况下，你需要使用诸如 Assimp 之类的第三方库，并编写自己的代码来支持 FBX 文件加载——无论是创建一个新的 FBXModelComponent 来支持 FBX 加载，还是从 ModelComponent 继承一个新的子类。

## 将游戏逻辑与渲染分离

游戏不仅仅是将视觉元素渲染到屏幕上——它们还必须处理输入以及在游戏过程中驱动这些视觉元素的逻辑。本书中的许多演示项目专注于特定的渲染功能，因此不包含完整的游戏逻辑处理。

在这些演示中，我们通常将用户输入处理和相应的逻辑直接放在每个 Component 或 SceneActor 的 Update() 函数中。这种方法对于本书中小型、专注的示例项目来说是可以的。

但是，当你开始向梦想的游戏世界添加越来越多的视觉元素时，将游戏逻辑与代码的渲染部分（由各种 Component 对象处理）分开可以带来关键好处：

- **提高代码库的可读性**：游戏是复杂的系统，通常涉及数百个类相互交互，使游戏玩法和视觉效果栩栩如生。混合游戏逻辑和渲染代码会很容易失去对事情在哪里处理的追踪。例如，当角色受到敌人伤害时，你需要更新生命值（逻辑）并触发受伤动画（视觉）。起初，将两者都放在最初编写它们的同一位置处理似乎很方便，但随着项目的增长，你可能很快就会忘记生命值是在角色的 SceneActor::Update() 函数中更新的？Draw() 函数中？还是敌人的 SceneActor::Update() 函数中？甚至是在渲染生命条的 UI 类中？

通过将游戏逻辑和视觉反应分开，代码结构变得清晰且易于理解。你不再试图记住每段逻辑位于何处，而是可以依赖简单、一致的规则，使代码库更加易读和易于维护。

这对于需要跟踪整个代码库中代码片段位置的单人开发者来说尤其重要。当你为了快速实验或概念验证而将游戏逻辑和渲染代码写在一起时，混合一切是可以的。但是，到了某个时候，你应该开始重构代码，将游戏逻辑和渲染代码分开，以获得更好的清晰度。MVC 或 MVVM 等代码设计模式也可以提供帮助。

- 团队内更大的独立性：有时，你会作为小团队的一员参与游戏开发，例如学校编程俱乐部，或者只是你最好的游戏伙伴。也许你的合作者擅长图形编程，而你更喜欢处理游戏机制。通过这种结构，你可以专注于实现 Entity（游戏逻辑），而你的队友则专注于 SceneActor 和 Component（图形和渲染）。只要你们双方都同意逻辑和视觉如何交互，代码重叠和冲突就会被最小化，从而实现更大的独立性和更顺畅的协作。

- 更好的多线程适应性：现代硬件——无论是桌面、移动设备还是游戏机——提供了越来越强大的并行处理能力。这意味着你的逻辑和渲染代码可能在不同的线程甚至不同的 CPU 核心上运行。正如第 6 章描述的 CPU 和 GPU 如何协作一样，你的 C++ 代码可能同时在不同的核心上执行。通过明确分离游戏逻辑和渲染代码，实现多线程处理并充分利用现代硬件变得容易得多。

对于真正的游戏开发，我们强烈建议将游戏逻辑与渲染代码分开。

## 将游戏逻辑与渲染解耦——方法

有两种简单的方法可以清晰地将游戏逻辑与渲染代码分开。如你在第 2 章的所有示例项目中所见，一种方法是为游戏中的每个角色或对象定义一个专门的 Entity 类来处理游戏逻辑。当每个 Entity 创建时，也会创建一个相应的 SceneActor 来在游戏中以视觉方式表示该实体。Entity 处理用户输入和游戏逻辑，而其相应的 SceneActor 负责渲染和视觉更新，如图 11.1 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_383_0.png)

图 11.1 – 将游戏逻辑与渲染代码解耦

另一种方法不需要创建单独的 Entity 数据结构。相反，你可以通过创建一个专门处理用户输入和游戏逻辑的专用 Component 来复用 Component 类。然后将这个游戏逻辑 Component 类添加到每个 SceneActor 中。只要你确保游戏逻辑组件是第一个添加的，它就会在组件更新序列中始终首先执行。如图 11.2 所示：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_384_0.png)

图 11.2 - 将游戏逻辑实现为组件

这自然引发了一个问题：这两种方法各有什么优缺点？

使用单独的 Entity 列表数据结构可以让你在管理 Entity 和 SceneActor 之间的关系时拥有更大的灵活性。例如，有时 Entity 和 SceneActor 并不严格是一对一的关系。考虑 3D MMORPG 中地形的情况：Knight 中的一个地形 Entity 可能管理三个独立的 SceneActor 对象：一个带有 QuadTreeTerrainComponent 用于渲染地形，另一个带有 SkyboxComponent 用于天空，第三个带有 ParticleComponent 用于创建冬季场景中的落雪。如图 11.1 所示，一个单一的地形管理 Entity 必须协调所有三个 SceneActor 对象的状态，根据世界时间更新它们以模拟季节变化，并在冬季季节激活 ParticleComponent 雪粒子系统。

如第 1 章所讨论，场景中的所有 SceneActor 对象都按场景层级结构确定的顺序更新：兄弟节点在子节点之前更新。如果你的游戏设计需要精确控制游戏逻辑处理的顺序，将游戏逻辑分离到独立的 Entity 列表中可以让你按任意顺序更新 Entity，而不仅限于场景图中 SceneActor 对象的更新顺序。

另一方面，通过 Component 处理游戏逻辑在使用场景图作为构建游戏世界的主要数据结构的游戏引擎中更为常见。这样的游戏引擎通常有一个编辑器，允许你从表示视觉元素的 SceneActor 对象构建游戏，游戏逻辑和渲染都通过将不同的 Component 对象附加到同一个 SceneActor 上来处理。

例如，在 Unity 游戏引擎中，用户创建和编辑 GameObject 实例，它们类似于 Knight 的 SceneActor。游戏逻辑组件和渲染组件都可以附加到同一个 GameObject 上。要使用这种方法处理前面的地形示例，你可以实现一个 TerrainLogicComponent 来管理地形的游戏逻辑，并将其与 QuadTreeTerrainComponent、SkyboxComponent 和 ParticleComponent 一起附加到表示地形的同一个 SceneActor 上（参见图 11.2）。

至于哪种方法更好，这最终取决于你的游戏设计的具体需求。在第 2 章的演示游戏中，我们使用了独立的 Entity 列表方法。但是，我们鼓励你通过修改第 2 章的示例项目来尝试使用 Component 实现游戏逻辑，以便你自己比较差异。

使用 Entity 列表或单独的 Component 对象来扩展游戏功能，并避免将游戏逻辑混入渲染组件中。这将更好地为你应对高级游戏开发日益增加的复杂性做好准备。

## 展望

既然你已经有了坚实的基础，你对自己旅程的下一步有什么设想吗？在本节中，我们将讨论你可以用来提升迄今所学专业知识的资源。我们还将深入探讨在游戏开发旅程中加强持续学习的策略。

## 扩展你的知识：成为专家

专业知识建立在持续学习和实践经验之上。考虑以更深入的焦点重新审视关键主题——尝试进一步优化数据结构，并探索可以将游戏性能推向极限的高级算法。以下是一些进一步提升专业知识的建议：

- 深入研究高级算法：虽然你已经学习了视频游戏编程的各种构建模块，但挑战自己使用更复杂的算法，例如高级搜索技术、优化方法和实时程序化生成。参与学术论文、开源项目和社区论坛，了解这些概念在行业中是如何发展的。以下资源为深化你对 C++ 中高级数据结构和算法的了解提供了坚实的起点：

- W3 学校 (https://www.w3schools.com/cpp/cpp_data_structures.asp)：该网站提供了 C++ 标准模板库支持的常用数据结构的快速教程。





- GeeksforGeeks (https://www.geeksforgeeks.org/learn-dsa-in-cpp/): 该网站涵盖了许多用于未来学习的高级算法，并可作为良好的参考。

- 掌握现代 GPU 编程：随着图形技术不断进步，精通现代 GPU 编程和着色器开发非常宝贵。尝试高级光照模型、后处理效果，甚至实时光线追踪。考虑学习其他图形 API 或框架，以补充你对 raylib 的了解。以下是一些有用的资源：

- Khronos (https://www.khronos.org/opengl/wiki/Core_Language_(GLSL)): 该网站提供 GLSL 着色器语言的完整参考

- GPU Shader Tutorial (https://shader-tutorial.dev/): 该网站提供全面的图形着色器编程教程

- 探索游戏中的机器学习：通过对神经网络的介绍，你只是看到了冰山一角。考虑参加专注于深度学习和强化学习的课程或研讨会。尝试在更复杂的游戏场景中训练模型，例如自适应 AI 对手或动态内容生成。维基百科上的“视频游戏中的机器学习”页面（https://en.wikipedia.org/wiki/Machine_learning_in_video_games）是探索各种机器学习算法如何应用于游戏开发的良好起点。

- 扩展你的动画技能：随着角色动画在沉浸式游戏体验中变得越来越核心，学习动作捕捉集成、程序化动画和基于物理的角色移动等高级技术，可以让你的游戏脱颖而出。为了增强游戏的真实感和交互性，请查看以下链接：

- Animation Programming (https://www.packtpub.com/en-us/product/hands-on-c-game-animation-programming-9781800207967): 这是另一本 Packt 出版的优秀书籍，专注于使用 C++ 和 OpenGL 进行游戏动画。详情如下：Gabor Szauer. Hands-on C++ Game Animation Programming. Packt Publishing Ltd, 12 June 2020.

- AI4Animation by Sebastian Starke (https://github.com/sebastianstarke/AI4Animation): 该仓库探讨如何将深度学习应用于角色动画。尽管它是使用 Unity 3D/PyTorch 开发的，但该概念也可以应用于你的 C++ 游戏项目。

- **参与社区**：游戏开发社区拥有丰富的资源、教程和协作项目。加入在线论坛，参加游戏开发会议，或为开源项目做贡献。与其他开发者交流将让你接触到新的想法和实践，从而进一步提升你的技能。不过，每个社区都有自己的规则；请务必先查看它们。以下平台提供了与同行开发者联系、寻求指导以及了解游戏开发实践最新动态的机会：

- **Gamedev.net** (https://gamedev.net/): 一个历史悠久却充满活力的开发者门户网站，提供活跃的论坛和丰富的学习资源。

- **raylib 的 Discord 频道** (https://discord.com/channels/426912293134270465): 这是官方的 raylib Discord 频道。这是与其他使用 raylib 的开发者交流的地方，也可以在这里提出与 raylib 相关的技术问题。

## 未来学习建议

游戏开发世界瞬息万变，新工具、新技术和新范式不断涌现。为了保持领先，请考虑以下持续学习策略：

- **关注行业趋势**：关注行业新闻，订阅新闻通讯，并参加由游戏开发和 AI 领域专家主持的网络研讨会。紧跟趋势可确保你了解新兴技术和方法论。以下网站提供了关于当前趋势、技术以及塑造游戏开发格局的讨论的见解：

- **Game Developer** (https://www.gamedeveloper.com/): 该门户网站不仅提供一般游戏行业新闻，还提供许多游戏开发学习资源

- **Gamedev.net** (https://gamedev.net/): 一个历史悠久却充满活力的开发者门户网站，提供活跃的论坛和丰富的学习资源

- **攻读高级课程和认证**：考虑报名参加高级 C++ 编程、实时图形或游戏 AI 等专业课程。许多在线平台和大学提供课程，可帮助你加深理解并获得能够增强简历的认证。**MIT OpenCourseWare** (https://ocw.mit.edu/) 提供多个本科和研究生水平的课程，涵盖从游戏设计和动画到 AI 等广泛主题。

- 构建个人项目：学习的最佳方式是实践。创建个人项目，挑战自己以新颖和创造性的方式应用所学知识。无论是小型独立游戏、复杂的模拟，还是实验性项目，实践应用都是掌握技能的关键。

- 与同行协作：与其他开发者合作开展项目或参加游戏开发马拉松。想法交流和团队合作往往能带来创新解决方案，并提供你自己可能无法发现的新视角。

游戏开发马拉松和黑客松在许多地区举办，正好提供了这类机会。DevPost (https://devpost.com/) 是查找即将举行的黑客松信息的有用资源。如果你附近没有黑客松，当地用户组或开发者俱乐部也是一个不错的起点，或者也可以参考前一节介绍的在线社区。

- 广泛多元地阅读：通过阅读游戏开发、计算机图形学和 AI 方面的书籍、研究论文和案例研究，拓展你的学习。每一种新视角都能提供见解，丰富你的理解并激发创造性的问题解决能力。这些来源提供了关于图形、游戏设计和学术视角的深入阅读：

- Real-Time Rendering (https://www.realtimerendering.com/): 该网站精选了许多关于图形渲染的免费电子书，可供阅读

- Game Studies (https://gamestudies.org/2501): Game Studies 是一本非营利、开放获取、跨学科期刊，致力于游戏研究

## 总结

在合上本书之前，请花点时间回顾你走过的旅程。你从学习 C++ 和游戏开发的基础知识开始，逐步深入复杂的数据结构和渲染技术，并攻克了角色动画和 AI 等挑战性领域。每一章都帮助你打下坚实的基础，这不仅让你成为一名更好的开发者，还让你能够在游戏行业中探索和创新。

## 为你的成功干杯！

虽然本书标志着我们共同旅程的最后一章，但绝不是你在游戏开发道路上的终点。事实上，当你翻过最后一页时，你的冒险才刚刚开始——一段充满无限可能性的旅程。

幸运的是，你并非独自驶入未知水域。除了我们在此处包含的额外资源外，Packt Publishing 还提供大量关于游戏开发的书籍，以支持你的成长。

我们希望不久的将来，我们能在学习如何创作优秀游戏的道路上再次相遇！

![](img/175d555d71dc6eb73bedfa229b3f8dfe_391_0.png)

packtpub.com

订阅我们的在线数字图书馆，即可完整访问超过 7,000 本书和视频，以及行业领先的工具，帮助你规划个人发展并推进职业生涯。如需更多信息，请访问我们的网站。

## 为什么要订阅？

- 利用来自 4,000 多名行业专业人士的实用电子书和视频，花更少时间学习，花更多时间编码

- 使用专为你量身定制的技能计划，提升你的学习效果

- 每月获赠一本免费电子书或视频

- 全文可搜索，方便获取重要信息

- 复制粘贴、打印和收藏内容

在 www.packtpub.com，你还可以阅读一系列免费技术文章，订阅多种免费新闻通讯，并获得 Packt 图书和电子书的独家折扣和优惠。





## 您可能还喜欢的其他图书

如果您喜欢这本书，可能会对 Packt 的这些其他图书感兴趣：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_393_0.png)

## C++ 游戏动画编程，第二版

Michael Dunksy, Gabor Szauer

ISBN: 978-1-80324-652-9

- 创建简单的 OpenGL 和 Vulkan 应用程序并使用着色器
- 探索 glTF 文件格式，包括其设计和数据结构
- 设计带有姿势、剪辑和蒙皮网格的动画系统
- 了解向量、矩阵、四元数和样条在游戏开发中的应用
- 发现并实现无缝混合角色动画的方法
- 使用 CCD 和 FABRIK 求解器为角色实现反向运动学
- 了解如何高效渲染大型动画人群
- 识别并解决性能问题

## 精通 C++ 游戏动画编程

Michael Dunksy

ISBN: 978-1-83588-192-7

- 掌握 Open Asset Import Library 的基础知识
- 制作数千个游戏角色的动画
- 用更高级的控件类型扩展 ImGui
- 实现简单的配置文件处理
- 探索 3D 模型与世界对象之间的碰撞检测
- 结合反向运动学和碰撞检测
- 使用状态机、行为树和交互式 NPC 行为
- 为未知地形中的 NPC 移动实现导航

## Packt 正在寻找像你这样的作者

如果您有兴趣成为 Packt 的作者，请访问 authors.packt.com 并立即申请。我们与成千上万的开发人员和技术专业人士（就像您一样）合作，帮助他们将见解分享给全球技术社区。您可以提交通用申请，申请我们正在招募作者的特定热门主题，或提交您自己的想法。

## 分享您的想法

现在您已经读完了《使用数据结构和算法的实用 C++ 游戏编程》，我们很乐意听取您的想法！如果您从 Amazon 购买了此书，请单击此处直接前往本书的 Amazon 评论页面，分享您的反馈或在您购买的网站上留下评论。

您的评论对我们和技术社区很重要，将帮助我们确保提供优质内容。

## 索引

### 符号

- **2D 图形操作** 100
- 缓存，使用，109
- 纹理格式，选择 104-108
- 纹理，作为图像加载 100-104

### 2D 纹理渲染

- Alpha 混合 118-121
- 颜色混合 115-118
- N-Patch 纹理 126-128
- 部分，从源纹理渲染 114
- 纹理图像，旋转 114
- 使用 113

### 3D 游戏开发，摄像机角度和距离 138, 139

- 第一人称摄像机 140
- 飞行穿越摄像机 143
- 轨道摄像机 142, 143
- 第三人称摄像机 141
- 俯视摄像机 141, 142
- 变体 144

### 3D 图形投影

- 投射到 2D 屏幕 147
- 正交投影 149
- 透视投影 148

### 3D 图形渲染

- 编程，使用现代 GPU 171

### 3D 图形渲染管线 175

- 混合 176
- 深度测试 176
- 片元程序 176
- 输出 176
- 原语装配 176
- 光栅化 176
- 阶段 175
- 模板测试 176
- 顶点程序 176
- 顶点流处理 176

### 3D 运动，骨骼动画

- 矩阵 262
- 四元数 261
- 向量 260

### 3D 骨骼动画 260

### 3D 地形模型

- 创建 229
- 3D 地形高度映射 230-234
- 渲染，使用细节层次 (LOD) 235, 236
- 天空盒，渲染 247, 248

### 9-patch (N-patch) 126

### A

- A* (A-star) 305
  - 网格示例 308, 309
  - 通用性 307
  - 工作原理 305
- 动作节点 292
- 激活函数
  - 参考链接 324
- 叠加混合 121, 122
- 算法 5, 25
  - 效率，衡量 36
  - 评估 34
  - 在游戏开发中 27
  - 学习，用于游戏开发 5, 6
  - 结构 7, 8
- Alpha 混合 118-121
  - 叠加混合 121, 122
  - 高级颜色 121
  - 组合，与颜色混合 122-125
  - 模式 121
  - 乘法混合 122
  - 减法混合 122
  - 用途 119
- A* 路径查找 305
  - 在行动中，与角色移动 309-314
- 数组 37, 38
  - 插入/删除，与……相比
  - 启用/禁用 41-44
- 数组，常见操作 38
  - 元素，访问 38, 39
  - 元素，删除 40
  - 元素，枚举 39
  - 元素，插入 40
- 人工智能 (AI) 6, 283
  - 演变，回顾 316

- 人工神经网络 (ANN) 317
- Assimp 库 353

### B

- 反向传播算法 326
- 批次 336
- BeginScene() 函数 218
- BeginShadowMap() 函数 222
- BeginTextureMode() 函数 167
- 行为树 (BT)
  - 动作节点 292
  - 黑板 293
  - 复合节点 292
  - 条件节点 292
  - 装饰器节点 293
  - 示例 293, 294
  - 实现 294-298
  - NPC 决策 301-304
  - 使用，以做出决策 292
- Big O 表示法 36
  - 常数时间 - O(1) 36
  - 指数时间 O(2^n) 36
  - 线性时间 O(n) 36
  - 线性对数时间 O(n log n) 36
  - 对数时间 O(log n) 36
  - 二次时间 O(n^2) 36
- 广告牌
  - 2D 视图，制作 207-211
  - 渲染 206, 207
  - 场景 206
  - 技术 208
- 位块传输 (Bitblt) 101
- 黑板 293
- 冒泡排序 84
- BuildRenderQueue() 函数 218

### 内置摄像机系统

- 默认控制，覆盖 153
- 第一人称视图摄像机，使用 150, 151
- 正交摄像机，使用 151, 152
- 使用 150

### 构建 357

- 游戏开发社区 359
- 机器学习，探索 358
- 现代 GPU 编程，掌握 358
- 策略 359, 360

### C

### 坐标空间 171

- 裁剪空间 174
- 模型空间 171
- 标准化设备坐标空间 174
- 屏幕空间 174
- 视图空间 173
- 世界空间 172, 173

### C++

- 需要 6, 7

### 缓存 109

### 立方体贴图 247

### 摄像机系统

- 3D 图形投影，投射到 2D 屏幕 147
- 基本属性 145, 146
- 定义 145

### D

- 级联阴影贴图 (CSMs) 229
- 数据局部性 40
- 角色动画
  - 控制，使用有限状态机 (FSM) 289-292
- 数据结构 25
  - 复杂度，衡量 35
  - 效率，衡量 36
  - 评估 34
  - 在游戏开发中 27
  - 可扩展性，衡量 35
- 电影摄像机 144
- 数据结构集合
  - 数组 37, 38
  - 列表 46, 47
  - 标准 C++ 动态数组，实现 44
- 裁剪空间 174
- 装饰器节点 292, 293
- 颜色混合 115-118
  - 组件 115
- 深度学习 (DL) 317
- 复杂度 34
  - 实现复杂度 35
  - 空间复杂度 35
  - 时间复杂度 35
- Demo1.cpp
  - 调查 16, 17
  - Knight::Start() 函数，覆盖 18
  - Knight::Update() 函数，覆盖 19-23
  - main() 函数，实现 17
- Component 类 352
  - 特性 352, 353
- 复合节点 292
  - 选择器节点 292
  - 序列节点 292
- 条件节点 292
- 持续学习
  - 高级算法 357
  - 动画技能，扩展 358
- Demo10 项目 331, 332
  - 模型训练 338-344
  - 游玩 332, 333
  - 训练 332
  - 塔楼，使用 TurretController 类控制 333-336
- 深度优先搜索 (DFS) 87
  - 参考链接 87
- 深度节点 236
- DevPost
  - 参考链接 360
- 方向光 187
  - 特性 187
  - 实现 188, 189
  - 光照效果 187

### E

- 缓入/缓出插值技术 257-259
- 时代 336
- 互斥选择算法 74-76
  - 在行动中 77
- 指数增长策略 91

### F

- 有限状态机 (FSM) 266, 284
  - 动作 284
  - 角色动画，控制 289-292
  - 示例 284, 285
  - 实现 285-288
  - NPC 决策 301-304
  - 状态 284
  - 转换 284
- 先进先出 (FIFO) 49, 305
- 第一人称摄像机 140
- 第一人称射击游戏 (FPS) 137
- Fisher-Yates 洗牌算法 78, 79
  - 在行动中 80-83
- 固定摄像机 145
- 飞行穿越摄像机 143
- 正向运动学 (FK) 273
- 片元程序 183
  - 使用 183, 184
- 逐帧动画 255

### G

- 游戏算法 3
- 梯度下降 321, 337, 338
- 梯度下降方法 336
- 图形渲染管线 175
- 图遍历 305

### H

- 生命值 (HP) 25
- 堆排序 84
- 高度映射 229
- 3D 地形高度映射 230-234
- 启发式搜索 305

### I

- InitEntity() 实用函数 33
- 插入排序 84
- 集成开发环境 (IDE) 8
- 集成 256
- 插值 256





## I

- 插值技术
  - 慢入/慢出插值技术 257, 258
  - 慢入-慢出插值技术 259
  - 线性插值技术 256, 257

- 逆向运动学 (IK) 253
  - 算法，工作原理 276
  - 基本术语和数学概念 274, 275
  - 机械臂场景 274
  - 使用 273
  - 使用，模拟机械臂 276-280

- IsAnyPopupShown() 函数 53

- 等距地图
  - 优势 134
  - 渲染 132-135

- 等距投影
  - 工作原理 134, 135

## J

- 雅可比转置 274

## K

- 关键帧动画 254, 255

- 骑士 12
  - 游戏流程结构 13, 14

- 骑士框架
  - Component 类 352, 353
  - 扩展，用于游戏项目 352
  - 游戏逻辑和渲染，解耦 355, 356
  - 游戏逻辑和渲染，分离 353, 354

## L

- 拉姆伯特反射模型 187

- 较大学习率 336

- 后进先出 (LIFO) 48

- 叶子节点 236, 292

- 学习过程，神经网络 326
  - 错误，反向传播 326-328
  - 输出错误，计算 326
  - 输出，预测 326
  - 权重，更新 328-330

- 学习率 336

- 最近最少使用 (LRU) 109

- 细节层次 (LOD) 235
  - 3D 地形模型，渲染 235, 236
  - 实现，使用四叉树 236-239
  - 四叉树数据结构，构建 240, 242
  - 四叉树地形，遍历 242-247

- 线性同余生成器 (LCG) 方法 65

- 线性插值技术 256, 257

- 链表 46

- 列表 46, 47
  - 元素，访问 47
  - 元素，删除 48
  - 元素，枚举 47
  - 元素，插入 48
  - 元素，排序 48

- 局部空间 171

- 有损压缩格式 105

- LRU 纹理缓存
  - 实现 109-113

## M

- 机器学习 (ML) 317

- 材质 195
  - 属性 195, 196

- 矩阵 262

- 迷宫生成
  - 实战 89, 90

- 归并排序 84

- Microsoft Visual Studio (MSVS) 8

- MIT OpenCourseWare
  - 参考链接 359

- 模型矩阵 147, 172

- 模型空间 171

- 模型视图矩阵 147

- 运动技术 256
  - 积分技术 256
  - 插值技术 256

- 多通道渲染效果 216
  - 阴影，渲染 216

- 多光源
  - 使用渲染 191-194

- 多分屏摄像机
  - 渲染 161
  - 渲染操作，自定义 162, 163
  - RenderTexture，使用 163-168

- 乘法混合 122

## N

- 导航地图，寻路
  - 图 307
  - 网格 307
  - 导航网格 307

- 神经网络 317
  - 示例 318-321
  - 隐藏层 318
  - 输入层 318
  - 学习过程 326
  - 输出层 318
  - 预测过程 321-325
  - 神经元 317

- 节点 236

- 非玩家角色 (NPC) 25

- 归一化 322

- 归一化设备坐标空间 (NDC) 174

- 法线贴图 196
  - 示例 197
  - 使用渲染 196-204

- N-patch 贴图 126
  - 优点 126
  - 用途 127

## O

- 对象池
  - 应用 93, 94

- 对象池化 90, 91

- 环绕摄像机 144

- 正交投影 149
  - 与透视投影相比 150

- 过肩摄像机 144

## P

- 视差滚动 129
  - 优势 130
  - 示例 130
  - 工作原理 130-132

- 粒子系统 211
  - 动画效果，实现 212-216
  - 使用，用于渲染视觉效果 212

- 路径节点优先级值
  - 计算 307

- 百分比更近过滤 (PCF)
  - 阴影贴图 227
  - 优点 229
  - 局限性 229

- 透视投影 148
  - 与正交投影相比 150

- 点光源 190
  - 计算 190, 191
  - 特性 190

- 池化算法 91, 92

- 弹出 49

- 优先队列 305
  - 数据，处理 306

- 程序化生成 86-89

- 使用现代 GPU 进行编程 171
  - 3D 图形渲染管线 175
  - 坐标空间 171
  - 数据传递，从 CPU 到 GPU 184-186
  - 片元程序，使用 177, 178, 183, 184
  - 顶点程序，使用 177-183

- 投影矩阵 148

## Q

- 四叉树 236
  - 使用，用于实现细节层次 (LOD) 236-239

- 四叉树数据结构
  - 构建 240, 242

- 四叉树地形
  - 遍历 242-247

- 四元数 261

- 队列 55

- 队列，项目 55, 56
  - 动作事件系统，实现 56, 57
  - 冷却时间，实现 58, 59
  - 伤害和失败，处理 58
  - HUD 更新 60
  - 逻辑和调试输出 60, 61
  - 用户界面 60

- 快速排序 84

## R

- 赛车游戏
  - 实体 29, 30
  - Entity 类，定义 31-33
  - 视觉元素，识别 27-29

- 轨道摄像机系统 142, 143
  - 构建 155-157

- 随机化 64, 65

- 随机数生成算法 65
  - 代码，在 C++ 中实现 66, 67

- 随机选择算法 68-70
  - 实战 73, 74

- raylib 11

- raylib 图形库
  - 使用 11, 12

- 即时战略 (RTS) 141

- 渲染操作
  - 自定义 162, 163

- RenderTexture 164
  - 使用 163-168

- 角色扮演游戏 (RPG) 133

- 根节点 236

## S

- 可扩展性 34
  - 适应性 35
  - 性能规模 35

- 场景 14
  - 场景角色 14
  - 场景对象 14, 15

- SceneRenderPass 类 218

- 屏幕滚动
  - 使用 128, 129

- 屏幕空间 174

- 选择算法 68
  - 互斥选择 74-76
  - 随机选择 68-70
  - 加权随机选择 70-73

- 选择器节点 292

- 序列节点 292

- 着色器 171

- ShaderMap 198

- 阴影痤疮 226

- 阴影应用 217
  - 深度渲染通道，实现 219-222
  - SceneRenderPass 类，使用 217, 218
  - 阴影渲染通道，实现 223-227

- 阴影学习神经网络 318

- 阴影贴图创建 217

- 阴影贴图 216
  - 阴影应用 217
  - 阴影边缘，软化 227, 228
  - 阴影贴图创建 217

- 洗牌 78
  - Fisher-Yates 洗牌 78-83
  - 用于随机化 78
  - 用例 78

- Sigmoid 函数 323

- 骨骼动画
  - 3D 运动 260
  - 方面 260
  - 学习 260
  - 过渡，使用通道 268-273

- 骨骼动画关键帧 262
  - 动画，过渡 266, 267
  - 逐帧动画，实现 264
  - 播放插值，实现 264-266
  - 播放，使用插值 263

- 天空盒 247
  - 渲染 247, 248

- 斜率缩放偏差 226

- 较小学习率 336

- 排序算法 84
  - 冒泡排序 84
  - 堆排序 84
  - 插入排序 84
  - 归并排序 84
  - 快速排序 84

- 排序卡片
  - 实战 84, 85

- 高光贴图 203

- 精灵图 125

- 栈 49-54
  - 栈，操作 54
  - 元素，访问 54
  - 元素，枚举 54

- 标准 C++ 动态数组
  - 实现 44

- std::array 操作 45

- 标准库 (STL) 84

- std::array 操作 45
  - 元素，访问 45
  - 元素，删除 45
  - 元素，枚举 45
  - 元素，插入 45
  - 元素，排序 46

- 转向行为 299, 301

- 字符串 110

- 减法混合 122

- 表面属性 195

- 突触 317

## U

- 统一变量 184
  - 使用 185, 186

- UpdateModelAnimation 264

- 用户界面 (UI) 126

## T

- 切线-副法线-法线 (TBN) 矩阵 201

- 切线空间坐标 197

- 纹理缓存 109

- 第三人称摄像机 141

- 第三人称跟随摄像机
  - 构建 153-155

- 俯视摄像机 141, 142

- 即时战略游戏俯视摄像机
  - 构建 158-160

- 训练 326

- 训练成本 337

- TurretController 类
  - 炮塔，使用控制 333-336

## V

- 向量 260

- 顶点程序 (顶点着色器) 178
  - 使用 178-183

- 视频内存 (VRAM) 101

- 视图矩阵 147, 173

- 视图空间 173

- 虚拟现实 (VR) 摄像机 145

- 视觉效果
  - 渲染，使用粒子系统 211, 212

## W

- 路点摄像机 155

- 加权随机选择算法 70-73
  - 实战 73, 74

- 工作环境
  - 骑士解决方案，从 GitHub 下载 10
  - 设置 8
  - Visual Studio 2022，安装 8, 9

- 世界空间 172





## 下载本书免费 PDF 副本

感谢您购买本书！

您是否喜欢随时随地阅读，却无法随身携带纸质书？

您购买的电子书是否与您选择的设备不兼容？

别担心，现在购买每一本 Packt 图书，您都可以免费获得该图书的 DRM-free PDF 版本。

随时随地、在任何设备上阅读。从您喜爱的技术图书中搜索、复制并粘贴代码到您的应用程序中。

福利远不止于此，您每天还可以在收件箱中独家获取折扣、新闻通讯和优质免费内容。

按照以下简单步骤获取权益：

- 1. 扫描二维码或访问以下链接：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_407_0.png)

https://packt.link/free-ebook/9781835889862

- 2. 提交您的购买凭证。

- 3. 完成！我们会将免费 PDF 和其他权益直接发送到您的邮箱。

