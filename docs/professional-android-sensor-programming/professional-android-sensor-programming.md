# Android 传感器编程 高级指南





![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_0_0.png)

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_6_0.png)


献给 Tanya 和 Madison，我的灵感！！！
—G.M.

献给 Sabrina、Abigail 和 Elizabeth……我爱你们。
—A.S.

由 Internet Archive 于 2022 年数字化，资金由 Kahle/Austin Foundation 提供

## 关于作者

**格雷格·米莱特** 是一名专业 Android 开发者，也是 Gradison Technologies 的创始人，该公司是一家应用开发公司。他喜欢构建实用应用，如 Digital Recipe Sidekick，并为 StackOverflow 做贡献。

**亚当·斯特劳德** 是 RunKeeper Android 版的首席开发者。他是自封的“phandroid”，并在 StackOverflow 和 Android Google 群组上的 Android 虚拟社区中积极参与。

## 关于贡献者

**大卫·N·哈钦森** (http://davidhutch.com) 出生并成长于新西兰，目前是康奈尔大学物理学博士候选人，正在开发下一代惯性传感器。他喜欢在机械车间里制作带微控制器的小装置，骑摩托车，并创办公司。David 撰写了第 5 章和第 6 章，并为第 7 章和第 10 章做出了贡献。

**乔恩·韦布**，Jon's Java Imaging Library 的开发者，专业开发软件已超过三十年。他喜欢在 Android 上编程图像处理，因为这让他回忆起早期的美好时光。Jon 撰写了第 12 章和第 13 章。

**佩尔·陈** 采用跨学科方法进行工作，从 HTML 到 LED，从 Android 到 Arduino。她既是教育者也是开发者，教授编程和电子学，同时担任 http://thehungryveg.com 的 CTO。要了解 Pearl 即将举办的研讨会和 Arduino 套件的更多信息，请访问 http://xlab.ca/arduino。Pearl 撰写了第 11 章，并为第 10 章做出了贡献。





## CREDITS

| Role | Name |
|------|------|
| **EXECUTIVE EDITOR** | 罗伯特·埃利奥特 |
| **PROJECT EDITOR** | 布莱恩·赫尔曼 |
| **TECHNICAL EDITOR** | 吉姆·斯蒂尔 |
| **PRODUCTION EDITOR** | 克里斯汀·穆格诺洛 |
| **COPY EDITOR** | 金伯利·A·科弗 |
| **EDITORIAL MANAGER** | 玛丽·贝丝·韦克菲尔德 |
| **FREELANCER EDITORIAL MANAGER** | 罗斯玛丽·格雷厄姆 |
| **ASSOCIATE DIRECTOR OF MARKETING** | 大卫·梅休 |
| **MARKETING MANAGER** | 阿什莉·祖彻 |
| **BUSINESS MANAGER** | 艾米·奈斯 |
| **PRODUCTION MANAGER** | 蒂姆·泰特 |
| **VICE PRESIDENT AND EXECUTIVE GROUP PUBLISHER** | 理查德·斯瓦德利 |
| **VICE PRESIDENT AND EXECUTIVE PUBLISHER** | 尼尔·埃德 |
| **ASSOCIATE PUBLISHER** | 吉姆·米纳特尔 |
| **PROJECT COORDINATOR, COVER** | 凯蒂·克罗克 |
| **PROOFREADER** | 乔什·蔡斯，Word One New York |
| **INDEXER** | 罗伯特·斯旺森 |
| **COVER DESIGNER** | 瑞安·斯尼德 |
| **COVER IMAGE** | © Antonis Papantonion / iStockPhoto |

## ACKNOWLEDGMENTS

**WE WOULD LIKE TO THANK** David Hutchinson, Pearl Chen, and Jon Webb for providing content and guidance throughout the process of authoring this book. Their expertise in physics, AOA, NFC, and image processing allowed us to describe some exciting ways to use Android in a level of detail we would have otherwise been unable to achieve.

We would like to thank our editors for inspiring us to write the book and their hard work in making us sound more human-like and less like little green robots.

Finally, we could not have written this book without the help of people in the Android developer community who share and help us all work towards a common goal. We hope this book and its code help to repay the favor.







## 简介

**Android 设备已活过来。** 它们可以自行定位、看见、聆听并理解语音。它们可以感知无线电信号并检测方向、运动和环境属性。你的电脑能做到所有这些吗？

传感器的可用性是 Android 设备区别于其他计算机的一项功能。没有传感器，Android 设备只是一个性能不足的移动 Web 浏览器，屏幕太小且输入机制笨拙。

传感器还允许应用做出惊人的事情。例如，传感器可以帮助用户免受痛苦缓慢的手动输入和操作，并帮助用户完成以前从未做过的任务。因此，应用融入传感器可能对其成功至关重要。

传感器将继续是 Android 平台的重要组成部分。随着 Android 设备硬件规格的改进，可用传感器的数量和质量也在提高。在此期间，用户将继续期望应用在可能的情况下使用任何现有和新的传感器。因此，使用 Android 传感器是任何 Android 程序员必须掌握的关键技能。本书为您提供开发这项技术所需的知识和代码，以制作出色的传感器应用。

## 使用 Android 传感器进行编程

编写使用 Android 传感器的应用涉及了解 Android 设备的感知能力，选择在应用中使用哪些传感器，并实现能够获取传感器数据并对其进行解释的应用。

## Android 的感知能力

Android 设备可以拥有各种各样的传感器。本书采用的传感器定义涵盖了 Android 设备的许多功能。在本书中，传感器是：

> *一种可以捕获有关设备及其外部环境测量值的能力。*

感知能力源自 Android 设备上的可用硬件及其创造性使用。一种功能可能直接使用来自可测量物理量（例如磁场传感器）的硬件的值。它可能使用用户通常与之交互的硬件，例如相机和麦克风。一种功能甚至可能使用硬件和基于服务器的处理的组合，例如语音识别。无论来源如何，生成的数据都可以让应用了解设备的状态及其所处的环境。





这本书描述了如何编程处理来自以下传感器类型的信息的应用：

- **位置传感器：** 使用包括GPS在内的多种传感器确定设备的位置。
- **物理传感器：** 检测设备特定属性（如方向、加速度和旋转）以及环境属性（如光线、磁场和气压）。
- **NFC 扫描仪：** 检测近场通信（NFC）标签，并与其他支持NFC的Android设备共享数据。
- **相机：** 收集视觉图像。
- **麦克风：** 录制音频。
- **语音识别：** 使用麦克风录制的音频和识别算法的组合，将音频转换为文本。
- **外部传感器：** 使用Android Open Accessory（AOA）机制连接的任何传感器。

## 选择感知任务

了解传感器的工作原理有助于你了解应用的哪些任务可以从传感器相关输入中受益。它还能帮助你在各种条件下解读传感器的性能，并了解其局限性。例如：

- **位置：** 了解各种位置传感器的工作原理（如第1章所述），可能会让你预期设备在室内时精度较差。
- **物理传感器：** 了解物理传感器测量的内容（如第5章所述），可以帮助你理解应用可以根据传感器输出合理做出哪些推断。

## 使用API样板代码

在任何应用中，获取传感器数据都需要类似的代码。每种数据都需要不同的样板代码。在许多情况下，初始化API并获取数据并非易事。本书提供了代码示例和库，以帮助简化实现。使用API时涉及的困难示例包括：

- **相机：** 在应用分析图像之前，必须先从相机获取图像。但是，使用设备的相机需要处理设备旋转、硬件限制，并正确使用Camera和View对象。第12章和第13章描述了处理这些细节的抽象类。
- **NFC：** 使用NFC涉及了解读取和写入NFC标签所需的各种步骤以及向其中写入什么数据。第11章解释了一个易于适应的完整代码示例。

## 收集传感器数据

一旦应用能够初始化并获取传感器数据，它就需要在应用运行时利用API来收集数据。数据可以以不同的方式收集，具体取决于应用如何使用它。本书描述了针对各种任务收集数据的不同方式。一些示例包括：

- 位置：位置跟踪是位置传感器的常见用途。有些应用在执行其他任务时需要持续跟踪位置。第3章描述了几种可靠实现位置跟踪的方法。
- 语音识别：要获取语音识别结果，应用除了实际运行语音识别器外，还需要其他组件。应用还需要允许用户激活语音，并在用户可以说话与应用正在监听之间进行轮流调度。第4部分描述了实现完整语音命令所需的所有软件组件。

## 解读传感器数据

应用收集了一些传感器数据后，需要分析数据以实现所需效果。每种传感器都需要不同的分析算法。一些示例包括：

- 物理传感器：解读物理传感器的数据涉及将原始数据转换为可用值的计算，以及帮助检测变化和忽略噪声的算法。第2部分描述了如何操作。
- 相机：处理来自相机的图像涉及设置图像处理管道。应用必须将相机收集的大图像缩小到可管理的大小，否则该图像可能太大而无法放入内存，或处理速度太慢。然后，应用需要以各种方式转换收集的图像，以在其中检测某些内容。
- 麦克风：分析音频录音涉及信号处理算法。第14章描述了音量检测和频率估计的算法。
- 语音识别：执行语音命令涉及使用文本搜索方法将用户所说的内容与命令词进行匹配。第17章描述了提高匹配成功率的方法。

## 本书中的应用

本书介绍了针对特定目的利用传感器的应用程序。这些应用程序提供了解决常见问题的实用代码组件。

本书中的一些示例应用程序包括：

- 第3章：使用数据库和`BroadcastReceiver`实现持久、可靠的位置跟踪。
- 第4章：使用服务实现高效的接近警报，以节省电池寿命。
- 第7章：使用各种物理传感器来确定设备是面朝上还是面朝下。
- 第7章：使用旋转向量传感器实现增强现实应用所需的功能。
- 第8章：使用加速度传感器检测运动。
- 第9章：使用气压计检测海拔。
- 第10章：使用AOA从外部温度传感器收集数据。
- 第11章：使用带有自定义数据的NFC标签来跟踪库存。
- 第13章：使用相机检测Android徽标。
- 第14章：使用麦克风通过检测大声噪音和歌唱音调来实现拍手器。
- 第17章和第18章：使用语音识别和文本转语音（Text-to-Speech）实现语音命令，以查询和操纵食品数据库中的数据。

## 高级Android编程

本书面向熟悉Android编程的开发人员。它假设你理解Activity和Intent等基本Android概念，但可能未使用过传感器相关API。它还假设你理解一些数学概念，并将充分解释你需要知道的任何物理概念。

此外，本书专注于传感器编程。这种专注使有足够的空间充分描述如何处理每种数据，并超越对API简单用法的解释。

除了传感器编程，本书还描述了适用于任何应用的技术：例如，本书中的章节向你展示了如何使用BroadcastReceivers、Services、AsyncTasks和数据库来完成各种任务。

## 开始感知！

应用可以利用传感器创建独特且节省用户时间的惊人功能。Android的感知能力将随着时间的推移不断改进，并继续成为许多应用中的重要组成部分。本书为你提供所需的知识和代码，以使用这些功能创建出色的应用。

## Android感知游乐场应用

本书附带一个名为Android Sensing Playground的应用程序。该应用程序使你能够执行本书中的大多数应用程序和示例代码，还可以使用“游乐场”，让你在各种参数设置下观察相关API的工作情况。

从此处从Google Play下载该应用程序：https://play.google.com/store/apps/details?id=root.gast.playground。

## 伟大的Android感知工具包（GAST）

本书中的代码是名为Great Android Sensing Toolkit（GAST）的开源项目的一部分。最新的更新和代码可在以下Github链接上找到：https://github.com/gast-lib。

## 源代码

在学习本书中的示例时，你可以选择手动输入所有代码，或使用随书提供的源代码文件。本书中使用的所有源代码均可在www.wrox.com下载。进入网站后，只需找到本书的标题（使用搜索框或标题列表之一），然后单击书籍详情页上的“下载代码”链接，即可获取本书的所有源代码。网站上包含的代码由以下图标突出显示：

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_32_0.png)

清单在标题中包含文件名。如果只是代码片段，你会在类似这样的代码注释中找到文件名：

```
code snippet filename
```

> 由于许多书籍的标题相似，你可能会发现按ISBN搜索最简单；本书的ISBN是978-1-118-18348-9

下载代码后，只需使用你喜欢的压缩工具将其解压缩。或者，你可以访问Wrox主要代码下载页面www.wrox.com/dynamic/books/download.aspx，查看本书及其他所有Wrox图书可用的代码。

## 约定

为了帮助你充分利用文本并跟踪正在发生的事情，我们在整本书中使用了一系列约定。

> 警告包含与周围文本直接相关的重要、不可忘记的信息。

> 注释表示与当前讨论相关的注释、提示、暗示、技巧和旁白。

## 尝试一下

全书中的“尝试一下”部分突出了你如何使用本书的应用程序来了解正在讨论的概念。





关于文本中的样式：

- > 我们在介绍新术语和重要单词时会加以突出显示。
- > 我们按如下方式显示键盘操作：Ctrl+A。
- > 我们按如下方式在文本中显示文件名、URL 和代码：persistence.properties。
- > 我们以两种不同的方式呈现代码：

我们对大多数代码示例使用无高亮的等宽字体。

我们使用粗体来强调在当前上下文中特别重要的代码，或显示与先前代码片段的更改。

## 勘误

我们会竭力确保文本和代码中没有错误。然而，没有人是完美的，错误确实会发生。如果您在我们的某本书中发现错误，例如拼写错误或有缺陷的代码片段，我们将不胜感激地接收您的反馈。通过提交勘误，您可能会让其他读者免于数小时的沮丧，同时也将帮助我们提供更高质量的信息。

要查找本书的勘误页面，请访问 www.wrox.com，并使用搜索框或书籍列表之一查找书名。然后，在图书搜索结果页面上，单击勘误链接。在此页面上，您可以查看已提交并由 Wrox 编辑发布的本书的所有勘误。

> 包含勘误链接的完整书籍列表也可在 www.wrox.com/misc-pages/booklist.shtml 上查阅。

如果您在勘误页面上未发现“您”的错误，请单击勘误表单链接并填写表单，将您发现的错误发送给我们。我们将检查信息，如果合适，会在本书的勘误页面上发布消息，并在书籍后续版本中修复问题。

## P2P.WROX.COM

如需参与作者和同行讨论，请加入 p2p.wrox.com 上的 P2P 论坛。论坛是一个基于 Web 的系统，供您发布与 Wrox 图书及相关技术相关的消息，并与其他读者和技术用户互动。论坛提供订阅功能，当论坛上有新帖子时，会向您发送您选择的感兴趣主题的电子邮件。Wrox 作者、编辑、其他行业专家以及您的同行读者都出现在这些论坛上。

在 p2p.wrox.com 上，您会发现许多不同的论坛，它们不仅能在您阅读本书时提供帮助，还能在您开发自己的应用程序时提供帮助。要加入论坛，只需按照以下步骤操作：

- 1. 访问 p2p.wrox.com 并单击注册链接。
- 2. 阅读使用条款并单击同意。
- 3. 填写加入所需的信息，以及您希望提供的任何可选信息，然后单击提交。
- 4. 您将收到一封电子邮件，其中包含有关如何验证帐户并完成加入流程的信息。

> 您可以在不加入 P2P 的情况下阅读论坛中的消息，但若要发布自己的消息，则必须加入。

加入后，您可以发布新消息并回复其他用户发布的消息。您可以随时在网上阅读消息。如果您希望特定论坛的新消息通过电子邮件发送给您，请在论坛列表中单击论坛名称旁的“订阅此论坛”图标。

有关如何使用 Wrox P2P 的更多信息，请务必阅读 P2P 常见问题解答，以了解论坛软件的工作原理，以及许多特定于 P2P 和 Wrox 图书的常见问题。要阅读常见问题解答，请单击任何 P2P 页面上的常见问题解答链接。

# 第一部分

# 位置服务

- 第 1 章：介绍 Android 位置服务
- 第 2 章：确定设备的当前位置
- 第 3 章：跟踪设备移动
- 第 4 章：接近警报

## 介绍 Android 位置服务

### 本章内容

- 概述 Android 中如何提供位置信息
- 介绍 GPS 概述
- 讨论 Android 为何使用 A-GPS
- 提供网络位置提供程序概述

位置信息在移动开发领域变得越来越重要。曾经与位置无关的应用现在也利用位置信息来提供更丰富的用户体验。能够将简单的 Web 搜索引擎与实时位置信息相结合，使 Android 设备能够提供以前不可能实现的功能级别。轻松检索并向应用提供位置数据的能力正在成为当今移动平台的主要功能。Android 通过其位置服务提供此功能。

Android 的位置服务提供可用于确定设备当前位置的设施访问权限。这些信息可用于各种功能，并可使设备及其运行的软件更好地了解其周围环境。

### 用于确定位置的方法

Android 使用不同的方法向应用提供位置信息。在 Android 中，这些设施称为位置提供程序，每个都有其独特的优势和劣势。此外，由于位置提供程序具有如此独特的特性，它们各自适合在不同情况下以不同方式使用。

以下部分对不同位置获取方法的工作原理进行了一些高级别解释。尽管应用对提供程序的工作方式控制有限，但它可以决定使用哪个位置提供程序。了解每个提供程序的工作原理，有助于深入了解其局限性和特性。

### GPS 提供程序

全球定位系统（GPS）使用环绕地球运行的卫星系统，帮助接收器（在此例中为 Android 手持设备）确定其当前位置。GPS 术语指整个 GPS 系统，该系统由卫星、接收器以及监控和调整它的控制站组成。没有系统的其余部分，手机中的接收器就毫无用处。

### 工作原理

一般来说，GPS 接收器使用来自环绕地球运行的 GPS 卫星的信息来计算其当前位置。GPS 系统包含 27 颗卫星，它们不断环绕地球运行，向潜在接收器传输信息。每颗卫星都遵循定义好的路径，确保在地球上的任何点、任何给定时间，至少有四颗卫星“可见”。要使用 GPS 确定位置，必须能够与至少四颗卫星保持“视线”。图 1-1 展示了 GPS 卫星星座的示意图。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_39_0.png)

来源：http://gps.gov/multimedia/images/ 图 1-1：GPS 卫星星座

星座中的每颗 GPS 卫星都会不断传输其当前位置（星历数据）和年历数据。年历数据包括星座中每颗卫星的数据，包括轨道数据以及关于系统整体状态的信息。换句话说，星历数据是关于单颗卫星的信息，而年历数据是关于每颗卫星的信息。每颗卫星都会传输这两种数据。尽管星历数据和年历数据都为给定卫星提供位置数据，但星历数据为位置计算提供精度。

要计算其位置，GPS 接收器必须能够确定其与多颗卫星的距离。它使用星历数据来实现这一点。在从卫星传输的数据中，连同位置数据，还包括传输开始时间。每颗 GPS 卫星都包含一个高度精确的计时机制，使该卫星能够将其时间与其他卫星保持同步。为了产生准确的位置计算，GPS 卫星和 GPS 接收器的时钟必须高度同步。即使是微小的时间差异，在计算位置时也可能导致巨大的误差。

使用传输开始时间，GPS 接收器可以计算传输被接收所需的时间（接收器知道传输何时结束）。此计算基于以下假设：传输数据的无线电波在真空中以光速传播（并非总是如此）。使用开始时间、结束时间和光速常数，GPS 接收器可以计算卫星与接收器之间的距离。

使用来自多颗卫星的距离，GPS 接收器可以三角定位其当前位置。本质上，所有球体相交的点就是接收器的位置。确定二维位置（纬度和经度）至少需要三颗卫星。来自更多卫星的通信使 GPS 接收器能够确定其他位置信息，例如高度。GPS 接收器不会将自己限制在仅四颗卫星。一般来说，接收器能够接收数据的卫星数量越多，位置的精度就越高（不过存在上限）。

GPS 可用于确定当前位置，但它确实存在一些缺点（尤其是对于移动平台），其中之一是计算当前位置所需的时间。在计算位置之前，必须找到多颗卫星。许多卫星正在环绕地球运行，但任何给定时间只能“看到”少数几颗，因为大多数卫星都在地平线以下并被地球阻挡（请记住，需要视线）。GPS 系统使用的年历可以帮助确定在特定时间、特定位置应使用哪些卫星。但是，如果 GPS 没有相对最新的年历，则需要 GPS 卫星传输年历数据。这可能是一个缓慢的过程。

### GPS 改进

尽管标准 GPS 可以提供准确的位置数据，但其施加的限制使得移动设备难以使用它。为了帮助规避标准 GPS 的一些限制，现代移动设备使用辅助 GPS（A-GPS）和可能的同步 GPS（S-GPS）。

### A-GPS

A-GPS 使用移动网络将 GPS 年历连同其他信息传输到移动设备。使用移动网络可以加快年历的传输速度，从而可能加快设备当前位置的确定速度。此外，由于年历包含所有 GPS 卫星的信息，设备将知道其视线范围内 GPS 卫星的大致位置。这也将缩短获取 GPS 位置所需的时间。

检查 GPS 配置文件可以了解 A-GPS 数据的来源。清单 1-1 显示了一个 GPS 配置文件示例，该文件用于 Android 中位于北美的设备。





## LISTING 1-1: 位于 /system/etc/gps.conf 的 GPS 配置文件示例

```
NTP_SERVER=north-america.pool.ntp.org
XTRA_SERVER_1=http://xtra1.gpsonextra.net/xtra.bin
XTRA_SERVER_2=http://xtra2.gpsonextra.net/xtra.bin
XTRA_SERVER_3=http://xtra3.gpsonextra.net/xtra.bin
```

Listing 1-1 显示，GPS 配置文件可以指定要下载的 A-GPS 数据的位置（XTRA_SERVER_1、XTRA_SERVER_2 和 XTRA_SERVER_3），以及可用于协调时间的网络时间协议（NTP）服务器（NTP_SERVER）。NTP 可用于强制时间协调。这一点很重要，因为 GPS 高度依赖于 GPS 接收机和 GPS 卫星的时钟保持同步。虽然使用 NTP 不能保证真正的毫秒级时间同步，但它确实有助于防止较大的时间差异。由于计算时间时使用的数字（例如光速），微小的时间差异可能导致位置计算出现较大的不准确。

虽然大多数用户可以读取 /system/etc/gps.conf，但写入文件需要更高的权限。通常，用户不需要编辑此文件。

## S-GPS

使用标准 GPS 的设备可能使用相同的硬件与 GPS 卫星通信并进行移动电话呼叫。这意味着这些操作一次只能进行其中一项。S-GPS 通过添加额外硬件来解决此问题，该硬件允许 GPS 无线电和蜂窝网络无线电同时运行。能够同时激活两个无线电可以加快 GPS 数据传输，因为它允许在蜂窝网络无线电处于活动状态时接收数据。

## 局限性

虽然 GPS 可以提供最准确的位置数据，但它确实存在可能难以规避的局限性。首先，GPS 接收机需要与 GPS 卫星之间有清晰的路径。这意味着 GPS 接收机不太可能在室内工作，甚至在天空不可见的户外区域（例如密林）也可能出现问题。此外，由于需要多颗 GPS 卫星来生成位置信息，获取位置可能需要相当长的时间。设备可能包含低功耗 GPS 无线电，这使情况更加恶化。出于这些原因，有时需要其他位置信息来源。

阻挡 GPS 信号的物体可能导致信号在到达 GPS 接收机之前被反射。如前所述，信号到达 GPS 接收机所需的时间用于计算 GPS 卫星与 GPS 接收机之间的距离。从物体反射的 GPS 信号从 GPS 卫星到 GPS 接收机的路径不同，会导致距离计算出错。这类错误称为多径错误，可能导致位置看起来从一个地方跳到另一个地方。这种情况在城市地区经常出现，因为 GPS 信号经常从高楼上反弹。

## 控制 GPS

就应用开发者而言，在大多数情况下，GPS 应该“开箱即用”。通常，没有理由干预 A-GPS 数据的来源，或者 A-GPS 数据何时应被清除并重新初始化。

但是，Android 确实提供了一个用于控制 GPS 数据某些方面的 API。LocationManager 类（将在下一章中详细介绍）包含一个 sendExtraCommand() 方法，可用于操纵设备 GPS 状态。LocationManager.sendExtraCommand() 方法接受三个参数：一个指定位置提供程序的字符串、额外命令，以及一个用于执行命令所需附加信息的 Bundle。

编写本文时，GPS 位置提供程序仅支持三个额外命令：

- delete_aiding_data
- force_time_injection
- force_extra_injection

delete_aiding_data 命令用于删除先前下载的 A-GPS 数据。它是唯一使用 Bundle 参数的额外命令，用于控制应删除哪些 A-GPS 数据。Bundle 可以包含带有键的布尔值，以指示要删除哪些数据。键可以是以下字符串中的任意一个：

- ephemeris
- almanac
- position
- time
- iono
- utc
- health
- svdir
- scsteer
- sadata
- rti
- celldb-info
- all

为 Bundle 传递 null 会导致删除所有 A-GPS 数据。

force_time_injection 命令会从配置的 NTP 服务器检索当前时间，并将其更新用于 GPS 计算。

force_extra_injection 命令会从配置的服务器之一下载 A-GPS 数据，并由 GPS 位置提供程序使用。

## 网络提供程序

在 Android 中，基于网络的定位可以使用不同的方法来确定设备的位置。编写本文时，网络位置提供程序可以使用基站或基于无线网络信息来提供位置信息。

### 使用无线网络接入点

基于无线网络接入点提供位置信息是 Android 支持使用网络提供程序进行位置解析的方式之一。虽然这需要 Wi-Fi 无线电处于活动状态，但 Wi-Fi 无线电通常比 GPS 硬件消耗更少的电池电量。

### 工作原理

基于 Wi-Fi 的位置检测通过让设备跟踪其可检测到的 Wi-Fi 接入点及其当前信号强度来工作。然后设备向 Google 位置服务发出查询（该服务不同于基于 Wi-Fi 信息提供位置数据的 Android 位置服务）。设备收集的 Wi-Fi 信息包括在范围内的 Wi-Fi 接入点的媒体访问控制（MAC）地址以及从这些接入点接收到的信号强度。

为了基于可见的 Wi-Fi 接入点提供位置信息，Google 位置服务必须获取有关 Wi-Fi 接入点及其位置的信息。当用户在位置设置屏幕上启用 Google 位置服务时，Android 设备会收集这些信息。图 1-2 显示了在将 Google 位置服务启用为位置数据来源时向用户展示的确认屏幕。

在此屏幕上按 Agree 将允许设备记录 Wi-Fi 信息以及当前位置信息（可能由 GPS 提供），并将此信息传输到 Google。这基本上允许 Google 使用每一台 Android 设备来更新 Wi-Fi 位置信息并不断保持数据最新。

Wi-Fi 位置来源的主要好处之一是，它允许设备在 GPS 无法提供位置数据的区域获取位置信息。如前一节所述，GPS 在室内使用甚至在高楼可能导致信号问题的城市环境中都存在问题。相比之下，城市环境可能会提高基于 Wi-Fi 的定位精度，因为可用于确定设备当前位置的 Wi-Fi 网络非常丰富。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_43_0.png)

图 1-2：启用 Google 位置服务时显示的确认屏幕

### 局限性

与 GPS 类似，使用 Wi-Fi 网络作为位置信息来源也有其局限性。首先，要确定位置，Wi-Fi 网络必须在范围内。此外，网络必须有一个公开广播的服务集标识符（SSID），且未配置为被 Android 忽略。SSID 以 _nomap 结尾的接入点的信息不会发送到 Google 位置服务。

此外，Wi-Fi 接入点位置的变化可能会导致生成的位置数据不准确。例如，许多人现在在家中拥有用于日常使用的无线网络。假设 Android 设备已配置为使用 Google 位置服务，Android 会将接入点 MAC 地址和位置发送到 Google 位置服务。如果用户更改了该接入点的位置（例如将其带到度假屋），则在使用 Wi-Fi 位置来源时，位置服务可能会将设备定位到错误的位置。

虽然位置服务确实允许通过 Android 设备更新接入点位置，但 Google 不允许用户显式设置接入点的位置。Android 设备会将信息推送到位置服务，该服务可能会等到其他设备可以确认更改后才更新位置服务。

### 使用小区 ID

除了使用 Wi-Fi 信息来确定设备位置外，Android 还可以使用蜂窝网络。蜂窝网络的使用方式与 Wi-Fi 接入点类似，用于确定设备位置。

### 工作原理

要正常工作，蜂窝设备必须与基站保持联系。随着设备移动，当接近的基站信号强度变强时，它可能会连接到不同的基站。知道设备当前连接的基站的唯一 ID，以及可能之前连接过的基站，可以在已知给定基站位置的前提下，提供设备位置的线索。

Android 和 Google 位置服务协同工作，以类似于 Wi-Fi 数据的方式将基站 ID 映射到位置数据。一旦设备配置为使用网络提供程序，它除了收集可见无线网络的数据外，还会收集当前基站 ID 的数据。对于基站，这些数据包括设备当前连接的基站和设备的当前 GPS 位置。有了这些信息，Google 位置服务可以开发一个包含基站位置的“基站地图”。

通过再次允许 Android 设备更新小区 ID 信息，Google 位置服务可以维护一个不断更新的信息存储，其准确性会随着条目数量的增加而提高。

当设备需要查找其当前位置时，它会将当前连接的基站 ID 以及过去使用过的基站的历史记录发送到 Google 位置服务。有了这些信息，Google 位置服务可以提供有关



## 限制

使用基站 ID 的限制与使用 Wi-Fi 网络确定位置时存在的限制类似。但是，由于基站的位置比无线接入点的位置更不容易改变，因此使用 Wi-Fi 接入点时可能存在的一些复杂情况被消除了。

但是，就像 Wi-Fi 接入点数据一样，Google 位置服务必须拥有设备发送的基站 ID 数据，才能提供位置数据。

## 摘要

本章介绍了 Android 中可用位置提供程序的工作原理，并讨论了它们的局限性。在什么情况下使用哪个位置提供程序可能是一个复杂的话题，并在后面的章节中详细讨论。

## 确定设备的当前位置

### 本章内容

- Android Location API 组件简介
- Android 中不同位置信息来源简介
- 使用 Location API 确定设备当前位置的示例用法

移动应用开发者通常需要确定设备的当前位置。了解设备位置使应用开发者能够为各种应用添加更多功能。位置数据是 Google 地图和 Google 导航等应用的关键组件，也用于 Google 搜索、Twitter 和 Facebook，为它们已经收集的数据增加另一个维度。

对于决定包含位置数据的开发者，Android 提供了一个相当强大的位置服务 API。尽管表面上看这个 API 似乎很简单，但电池寿命和位置数据准确性等许多细节都需要考虑。

作为 Android 位置服务主题的入门，本章提供了 API 位置部分的导览。此外，本章介绍了一个回答最基本的 Android 问题（“我在哪里？”）的应用，并在屏幕上显示位置数据。图 2-1 显示了该应用的屏幕。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_47_0.png)

图 2-1：当前位置应用

### 了解工具

本章首先从鸟瞰 Android 提供的一些工具的角度开始讨论位置服务。当我需要解决问题时，首先要做的事情之一就是查看我有哪些工具可用。对于 Android，处理位置数据时需要的大多数类都位于 android.location 包中。对于示例应用，您需要使用位置包中的五个成员。这些正好是您在处理 Android 位置数据时经常使用的五个成员。

类：
- LocationManager
- LocationProvider
- Location
- Criteria

接口：
- LocationListener

图 2-2 显示了位置组件如何协同工作的高级概览。由于这些成员非常重要且使用频繁，以下各节将更详细地讨论每个成员。

### LocationManager

在 Android 中使用位置服务时，主要的入口点是 LocationManager。LocationManager 允许应用告知 Android 何时有兴趣接收更新的位置信息，以及何时不再需要位置更新。此外，LocationManager 提供关于位置系统当前状态的信息，例如可用的位置提供程序、已启用的位置提供程序和 GPS 状态信息。LocationManager 还可以提供设备的最后已知（缓存）位置。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_48_0.png)

### LocationProvider

LocationProvider 是 Android 中不同位置信息来源的抽象。Android 提供具有截然不同特性的不同位置数据来源。尽管每个提供程序生成位置数据的方式不同，但它们与应用通信的方式相同，并以相同的方式向应用提供类似的数据。

### Location

Location 类封装了从位置提供程序提供给应用的实际位置数据。它包含纬度、经度和高度等可量化的数据。一旦应用接收到 Location 对象，就可以开始对该数据执行特定于应用程序的处理。

关于 Location 类的一个重要点是，尽管它具有广泛位置数据的属性，但并非所有位置提供程序都会填充所有属性。例如，如果应用使用不提供高度信息的位置提供程序，则 Location 实例将不包含高度信息。Location 类还提供方法，允许应用检查实例是否包含该信息（本例中为 hasAltitude()）。

### Criteria

应用可以使用 Criteria 类查询 LocationManager，以获取包含某些特性的位置提供程序。当应用不太关心使用哪个实际提供程序，而更关心位置提供程序是否具有一些共同特性时，这很有用。Criteria 类使应用无需担心直接使用单个位置提供程序的实现细节。实例化后，应用可以在 Criteria 类上设置/取消设置属性，以反映其感兴趣的位置提供程序的特性。表 2-1 提供了可用于选择位置提供程序的 Criteria 类属性列表。

### 表 2-1：位置条件属性

| 属性 | 说明 | 可能的值 |
| :--- | :--- | :--- |
| accuracy | 指示位置提供程序的总体准确性级别。 | Criteria.ACCURACY_FINE 或 Criteria.ACCURACY_COARSE |
| altitudeRequired | 指示位置提供程序是否需要提供高度信息。 | True 或 false |
| bearingRequired | 指示位置提供程序是否需要提供方位（正在行进的方向）信息。 | True 或 false |
| bearingAccuracy | 方位信息所需的准确性。 | Criteria.ACCURACY_HIGH 或 Criteria.ACCURACY_LOW |
| costAllowed | 指示位置提供程序是否允许向用户收费。 | True 或 false |
| horizontalAccuracy | 纬度和经度值所需的准确性。 | Criteria.ACCURACY_LOW、Criteria.ACCURACY_MEDIUM 或 Criteria.ACCURACY_HIGH |
| powerRequirement | 位置提供程序所需的电池电量。 | Criteria.POWER_LOW、Criteria.POWER_MEDIUM 或 Criteria.POWER_HIGH |
| speedRequired | 指示位置提供程序是否需要提供速度信息。 | True 或 false |
| speedAccuracy | 速度信息所需的准确性。 | Criteria.ACCURACY_HIGH 或 Criteria.ACCURACY_LOW |
| verticalAccuracy | 高度信息所需的准确性。 | Criteria.ACCURACY_HIGH 或 Criteria.ACCURACY_LOW |

### LocationListener

LocationListener 接口包含一组回调方法，这些方法会响应设备当前位置的变化或位置服务状态的变化而被调用。LocationManager 使应用能够注册/注销位置监听器实现，以便处理状态变化。

从位置服务接收位置更新有两种方式：LocationListener 和 PendingIntent。本章专注于使用 LocationListener；PendingIntent 的使用推迟到下一章讨论。

现在实现应用所需的工具已介绍完毕，以下各节将深入探讨请求和处理位置信息的机制。

### 设置 Android 清单

与 Android 提供的许多服务一样，位置服务要求应用在 Android 清单中声明其使用意图。Android 清单声明必须定义将要请求的位置数据的精度。与任何其他 Android 权限一样，最终用户在安装时会看到请求的权限列表，并在看到该列表后可以拒绝安装。如果不清楚应用为何需要这些信息，一些用户对允许应用确定其位置感到有些不安。添加多余的权限是吓跑用户的好方法。

处理实时位置数据的两个权限是 android.permission.ACCESS_FINE_LOCATION 和 android.permission.ACCESS_COARSE_LOCATION。正如名称所暗示的那样，这些权限定义了位置服务将提供给应用的准确性级别。最终，这些权限定义了应用中可以使用哪些位置提供程序。由于 android.permission.ACCESS_FINE_LOCATION 权限提供更准确的位置数据，因此可以在不明确指定 android.permission.ACCESS_COARSE_LOCATION 的情况下使用它，以同时授予精细位置数据和粗糙位置数据的权限。但是，android.permission.ACCESS_COARSE_LOCATION 仅允许向应用提供粗糙位置数据。

对于本章中的应用，需要高度准确的位置数据。因此，将以下代码片段添加到 AndroidManifest.xml：

```
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_50_0.png)

### 确定合适的位置提供程序

Android 中的多个位置数据来源提供不同级别的准确性和电池消耗。确定何时使用不同的提供程序会对应用的整体用户体验产生重大影响。Android 中可用的位置提供程序有：



- GPS 位置提供程序
- 网络位置提供程序
- 被动位置提供程序

应用可以通过两种方式之一声明要使用的位置提供程序：通过显式向 `LocationManager` 注册每个所需的位置提供程序，或在 `Criteria` 对象中指定属性并将该对象传递给 `LocationManager`。使用 `Criteria` 对象有助于允许用户在运行时自定义位置数据源。这对用户可能很重要，因为使用某些位置提供程序可能会花费他们的钱。

## GPS 位置提供程序

GPS 位置提供程序使用环绕卫星和时间来确定设备的当前位置，并倾向于产生最准确的位置数据。但是，因为它依赖于独立的无线电，GPS 提供程序也可能比其他位置提供程序消耗更多电池电量。这可能是一个主要问题，具体取决于应用需要主动接收和处理位置数据的时间长度。

除了消耗更多电池电量外，GPS 位置提供程序获取定位（位置数据）也可能需要很长时间。首次定位时间（TTFF）超过一分钟的情况很常见，并且在不同设备之间或不同 Android 版本之间可能会有很大差异。此外，在室内获取 GPS 定位不太可能，因为通常需要直接视线到天空。TTFF 值值得关注，因为当应用正在等待位置数据时，阻止用户执行任务通常不是个好主意。

## 网络位置提供程序

网络位置提供程序使用两个数据源来提供定位：Wi-Fi 网络位置和基站位置。网络提供程序的 TTFF 可能比 GPS 提供程序的 TTFF 短得多。但是，网络提供程序产生的位置数据准确度要低得多。取决于应用的需求，用网络提供程序的低 TTFF 值来换取 GPS 提供程序的位置准确性可能是值得的。网络提供程序也可能比 GPS 提供程序消耗更少的电池电量，因为它允许用户关闭 GPS 无线电和（可能）Wi-Fi 无线电。

## 被动位置提供程序

被动位置提供程序允许应用接收位置信息，而无需从 `LocationManager` 显式请求位置更新信息。当另一个应用已使用 GPS 或网络提供程序显式请求位置更新时，被动提供程序会提供位置更新。这允许应用依托另一个应用请求的位置信息，并防止 Android 发出特殊的位置数据请求。

乍一看，可能不明显如何使用此提供程序。本质上，被动位置提供程序允许应用在后台接收位置更新，而不会消耗任何额外的电池电量，因为它仅在其他内容正在接收更新时才接收更新。

这意味着应用无法控制用于接收位置更新的其他提供程序，也无法控制更新到达的频率（其他应用在设置 LocationManager 时已定义了这一点）。因此，使用被动提供程序强制要求使用 android.permission.ACCESS_FINE_LOCATION 权限，以便可以接收来自 GPS 和网络提供程序的数据。接收到的 Location 对象将包含有关位置数据源的信息。

被动提供程序不保证接收任何位置更新。如果没有其他应用正在接收位置更新，被动提供程序也不会接收任何更新。因此，当应用在前台并与用户积极交互时，被动提供程序通常不适合使用。使用被动位置提供程序可以在后台运行且不显式请求位置数据的情况下保持应用数据的最新状态。

应用在 Android 设备上做一个“好公民”是很好的做法，即在应用退出时移除位置更新请求。如果应用区分了关闭与后台运行（用户点击“返回”而不是用户按下“主页”），那么即使使用被动提供程序，应用也应该注销更新。

## 准确性与电池寿命

选择位置提供程序时的共同主题是在提高准确性和增加电池消耗之间做出决定。虽然大多数需要位置数据的应用都可以从更准确的数据中受益，但其中许多并不真正需要这种准确性，尤其是以额外的电池电量为代价时。

表 2-2 提供了 Android 中可用位置提供程序的摘要。

表 2-2：位置提供程序

| 位置提供程序 | 所需权限 | 电池消耗 | 准确性 |
| :--- | :--- | :--- | :--- |
| GPS 提供程序 | android.permission.ACCESS_FINE_LOCATION 或 android.permission.ACCESS_COARSE_LOCATION | 比其他位置提供程序消耗更多电池电量 | 提供最准确的位置数据 |
| 网络提供程序 | android.permission.ACCESS_COARSE_LOCATION | 比 GPS 提供程序消耗更少电池电量 | 提供的准确性低于 GPS 提供程序 |
| 被动提供程序 | android.permission.ACCESS_FINE_LOCATION | N/A | N/A |

确定哪些位置提供程序是位置数据的适当来源是使用位置服务时的重要决策。与许多其他开发决策一样，存在需要考虑的权衡。

## 接收位置更新

在深入 Java 代码之前，还有一个话题值得讨论：应用如何实际接收位置更新通知。回顾之前的讨论，位置数据可以通过两种方式传递给应用：直接调用 LocationListener，或通过广播 Intent。LocationListener 方法是更简单的方法（也是本章示例应用中使用的方法），但广播 Intent 方法可以提供更多灵活性，尤其是当位置更新信息需要提供给多个应用组件时。

无论哪种情况，应用都必须告诉 LocationManager 何时准备好开始接收更新，以及何时不再需要位置更新。位置更新如何发送到应用由应用如何向 LocationManager 注册位置更新来定义。

## 使用 LocationListener 接收位置更新

实现 LocationListener 的对象通过调用其 onLocationChanged() 方法来接收位置更新通知。将接收位置更新通知的特定 LocationListener 实例会注册到 LocationManager。当 LocationManager 有新位置可提供时，它会为每个监听器调用 onLocationChanged()。关于 LocationListener 用法的进一步讨论推迟到在“实现 LocationListener”部分介绍示例应用的 Java 代码时再进行。

## 使用广播 Intent 接收位置更新

在需要将位置更新接收给多个应用组件的情况下，广播带有位置更新的 Intent 可以提供更高的灵活性。要使用广播 Intent，应用需要实现一个广播接收器并将其注册以接收位置更新 Intent。这可以在 Android 清单中或在运行时完成。第 4 章中创建的应用包含使用广播 Intent。

## 实现示例应用

本节提供了如何将位置 API 的所有部分整合在一起并开始获取位置数据的详细信息。

示例应用有一个名为 CurrentLocationActivity 的 activity，它显示当前位置，并包含一个允许用户启用/禁用位置提供程序的按钮。一旦应用获取到单个位置，它就会在屏幕上显示一些位置详细信息。这将使用户能够在实际设备上看到位置服务的运行情况，并开始了解各种位置提供程序的准确性以及它们的 TTFF 值有何不同。在做出应用开发决策时，了解准确性/TTFF 的详细信息以及它们与不同提供程序的关联非常重要。

## 实现 LocationListener

要实现 LocationListener，类必须包含以下方法的具体实现：


abstract void onLocationChanged(Location location)
abstract void onProviderDisabled(String provider)
abstract void onProviderEnabled(String provider)
abstract void onStatusChanged(String provider, int status, Bundle extras)

这些方法在以下各节中讨论。

## onLocationChanged()

应用最可能交互的方法是 onLocationChanged()。当有新位置可供应用使用时，会调用此方法。该方法的唯一参数是一个 Location 对象，其中包含位置的详细信息（纬度、经度、海拔等）。有时，这是应用需要从 LocationListener 实现的唯一方法。但是，应用需要为其他方法提供实现，以避免编译错误。这些实现可以留空（我喜欢添加注释，表明它们是为未来开发者故意留空的）。对于此应用，onLocationChanged() 方法只是获取传入的 Location 对象，并使用其数据填充 UI 视图（参见清单 2-1）。

## 清单 2-1：接收位置更新

```
@Override
public void onLocationChanged(Location location) {
    latitudeValue.setText(String.valueOf(location.getLatitude()));
    longitudeValue.setText(String.valueOf(location.getLongitude()));
    providerValue.setText(String.valueOf(location.getProvider()));
    accuracyValue.setText(String.valueOf(location.getAccuracy()));

    long timeToFix = SystemClock.uptimeMillis() - uptimeAtResume;
    timeToFixValue.setText(String.valueOf(timeToFix / 1000));

    findViewById(R.id.timeToFixUnits).setVisibility(View.VISIBLE);
    findViewById(R.id.accuracyUnits).setVisibility(View.VISIBLE);
}
```

## onProviderDisabled() 和 onProviderEnabled()

onProviderDisabled() 和 onProviderEnabled() 方法提供了一种方式，让应用在用户从位置设置菜单启用或禁用位置提供程序时收到通知。例如，假设用户当前正在运行一个应用，并决定通过按主页按钮并返回桌面将应用置于后台。之后，用户可以导航到设备设置并启用或禁用不同的位置提供程序。这些操作可能对应用有所帮助。如果用户启用了 GPS 提供程序，应用将能够获取更准确的设备位置信息。

onProviderDisabled() 和 onProviderEnabled() 方法是 Android 让应用知道提供程序状态何时更改的方式。每个方法都提供一个字符串参数，用于指定已启用或禁用的位置提供程序的名称。可以将 String 提供程序名称与 LocationManager 中的静态常量匹配，以确定哪个提供程序的状态发生了变化。这些方法与 LocationManager.getProviders() 配合使用效果良好，可用于最初注册当前启用的提供程序，并在调用 onProviderEnabled() 或 onProviderDisabled() 时，根据提供程序的启用或禁用动态添加或删除更多提供程序。

## onStatusChanged()

当提供程序离线或重新上线时，会调用 onStatusChanged() 方法。这与上一节中的场景不同，在上一节中，用户启用或禁用了提供程序。在此场景中，用户未更改位置设置；相反，实际提供程序的状态已更改。

此方法的参数是一个表示提供程序的字符串、一个表示当前状态的 int，以及一个包含可选数据的 Bundle。提供程序名称是传递给 onProviderEnabled() 和 onProviderDisabled() 的同一字符串。状态将是表 2-3 中列出的三个值之一。

| 值 | 状态 |
| :--- | :--- |
| LocationProvider.OUT_OF_SERVICE | LocationProvider 当前处于离线状态，并且可能在短期内不会重新上线。 |
| LocationProvider.TEMPORARILY_UNAVAILABLE | LocationProvider 当前处于离线状态，并应很快重新上线。 |
| LocationProvider.AVAILABLE | LocationProvider 当前处于在线状态。 |

Bundle 参数包含特定于提供程序的可选信息。例如，GPS 提供程序的 bundle 将包含用于生成位置更新的卫星数量。

## 获取 LocationManager 的引用

由于 LocationManager 是进入位置服务的入口，应用需要获取其引用。这是通过调用 Activity.getSystemService(LOCATION_SERVICE) 完成的。这通常在 Activity 的 onCreate() 方法中完成，因为在 Activity 生命周期内多次调用 LocationManager 是常见的。由于 onCreate() 方法是 activity 生命周期中首先被调用的方法，因此在此处获取 location manager 引用非常合适。对于本章中的示例应用，onCreate() 方法的其余部分用于获取将保存和呈现位置数据的 UI 视图的引用。清单 2-2 显示了 onCreate() 方法的实现。

## 清单 2-2：获取 LocationManager 的引用

```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.current_location);

    locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);

    latitudeValue = (TextView) findViewById(R.id.latitudeValue);
    longitudeValue = (TextView) findViewById(R.id.longitudeValue);
    providerValue = (TextView) findViewById(R.id.providerValue);
    accuracyValue = (TextView) findViewById(R.id.accuracyValue);
    timeToFixValue = (TextView) findViewById(R.id.timeToFixValue);
    enabledProvidersValue = (TextView) findViewById(R.id.enabledProvidersValue);
}
```

清单 2-3 显示了将显示当前位置数据的 activity 的布局：
latitudeValue、longitudeValue、providerValue、accuracyValue、timeToFixValue 和 enabledProviderValue。

## 清单 2-3：CurrentLocationActivity 的布局

```
<?xml version='1.0' encoding='utf-8'?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

<TextView android:id="@+id/latitudeLabel"
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:text="@string/latitudeLabel"
    android:layout_alignParentTop="true"
    android:layout_marginRight="4dip" />

<TextView android:id="@+id/latitudeValue"
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:layout_alignTop="@id/latitudeLabel"
    android:layout_toRightOf="@id/latitudeLabel" />

<TextView android:id="@+id/longitudeLabel"
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:text="@string/longitudeLabel"
    android:layout_below="@id/latitudeLabel"
    android:layout_marginRight="4dip" />

<TextView android:id="@+id/longitudeValue"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:layout_alignTop="@id/longitudeLabel"
android:text="@string/accuracyLabel" />
<TextView android:id="@+id/providerLabel"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:layout_alignRight="@id/providerLabel"
android:layout_toRightOf="@id/providerLabel" />
<TextView android:id="@+id/accuracyLabel"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:text="@string/accuracyLabel"
android:layout_marginLeft="4dip" />
<TextView android:id="@+id/accuracyValue"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:layout_alignTop="@id/accuracyLabel"
android:layout_toRightOf="@id/accuracyLabel" />
<TextView android:id="@+id/accuracyUnits"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:text="@string/meters"
android:layout_alignTop="@id/accuracyValue"
android:layout_toRightOf="@id/accuracyValue" />
<TextView android:id="@+id/timeToFixLabel"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:text="@string/timeToFixLabel"
android:layout_marginRight="4dip" />
<TextView android:id="@+id/timeToFixValue"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:layout_alignTop="@id/timeToFixLabel"
android:layout_toRightOf="@id/timeToFixLabel" />
<TextView android:id="@+id/timeToFixUnits"


```xml
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:text="@string/secondsLimit"
android:layout_alignTop="@id/timeToFixLabel"
android:layout_toRightOf="@id/timeToFixValue"
android:layout_marginEnd="@dip" />

<TextView android:id="@+id/enabledProvidersLabel"
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:text="@string/enabledProvidersLabel"
    android:layout_below="@id/timeToFixLabel"
    android:layout_marginEnd="@dip" />

<TextView android:id="@+id/enabledProvidersValue"
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:layout_alignTop="@id/enabledProvidersLabel"
    android:layout_toRightOf="@id/enabledProvidersLabel" />

<Button android:id="@+id/changeLocationProviderSettings"
    android:layout_height="wrap_content"
    android:layout_width="match_parent"
    android:text="@string/changeLocationProviderSettingsText"
    android:onClick="onChangeLocationProvidersSettingsClick"
    android:layout_alignParentBottom="true" />

</RelativeLayout>
```

代码片段 current_location.xml

现在该应用已持有 LocationManager 的引用，可以为 Location Service 请求位置信息了。

## 请求位置更新

该应用现在已准备好请求 Android 在位置信息可用时提供位置数据。需要理解的是，应用无法要求 Android 提供按需位置信息。应用只能请求在更新后的位置信息可用时收到通知。

此应用只需一次位置更新，因此需要调用 LocationManager.requestSingleLocation() 方法之一。查阅 Android 参考文档可知，LocationManager.requestSingleLocation() 方法有两种形式。一种形式传递 PendingIntent 以广播包含位置数据的 Intent，另一种形式传递 LocationListener 以接收直接回调。同样，此应用采用 LocationListener 方式。CurrentLocationActivity 已通过实现 LocationListener 接口成为 LocationListener。这样，应用可以将所有位置代码保留在一个类中。

在将 LocationListener 注册到 LocationManager 之前，应用开发者必须决定应用将使用哪些位置提供程序。对于此应用，决定权留给最终用户，因为应用将仅使用用户已启用的位置提供程序。要获取已启用位置提供程序的列表，需创建一个 Criteria 对象并设置其属性，以同时包含网络和 GPS 位置提供程序。网络和 GPS 提供程序都至少提供粗略位置修正，因此向 Criteria.setAccuracy() 传递 Criteria.ACCURACY_COARSE 会将两个提供程序都纳入考虑。然后，将初始化的 Criteria 实例连同一个布尔值（硬编码为 true）传递给 getProviders() 方法，以指示仅返回已启用的位置提供程序。返回列表中的每个位置提供程序随后用于获取位置数据。

由于应用在每次向用户展示 CurrentLocationActivity 时都需要新位置（因为用户可以在应用内启用或禁用位置提供程序），因此 onResume() 方法是应用正式请求 LocationManager 在位置信息可用时提供位置更新的地方，如清单 2-4 所示。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_59_0.png)

### 清单 2-4：向 LocationManager 注册

```
protected void onResume() {
    super.onResume();

    StringBuffer stringBuffer = new StringBuffer();

    Criteria criteria = new Criteria();
    criteria.setAccuracy(Criteria.ACCURACY_COARSE);

    enabledProviders = locationManager.getProviders(criteria, true);

    if (enabledProviders.isEmpty())
    {
        enabledProvidersValue.setText("**");
    }
    else
    {
        for (String enabledProvider : enabledProviders)
        {
            stringBuffer.append(enabledProvider).append(" ");

            locationManager.requestSingleUpdate(enabledProvider,
                    this,
                    null);
        }
        enabledProvidersValue.setText(stringBuffer);
    }

    uptimeAtResume = SystemClock.uptimeMillis();

    latitudeValue.setText("**");
    longitudeValue.setText("**");
    providerValue.setText("**");
    accuracyValue.setText("**");
    timeToFixValue.setText("**");

    findViewById(R.id.timeToFixUnits).setVisibility(View.GONE);
    findViewById(R.id.accuracyUnits).setVisibility(View.GONE);
}
```

迄今，本章已讨论如何注册 `LocationListener` 以接收更新。最后一步是在应用不再需要这些位置更新时注销它们。

## 清理工作

此时，应用已准备好在 `CurrentLocationActivity` 中开始接收和处理位置数据。实现的最后一部分是让应用在不再需要位置更新时注销位置监听器，从而清理工作。忘记注销位置监听器可能导致提供程序和底层硬件保持活动状态，从而浪费电池寿命。不移除 GPS 提供程序的位置监听器注册会导致（已启用的）GPS 提供程序主动检索和计算位置数据。用户可以看到这一点，因为 GPS 提供程序有自己的图标来提醒用户注意此问题。在不再需要 GPS 时让其保持运行是不良做法，可能导致 Android Market 中出现负面反馈。

当 `CurrentLocationActivity` 未与用户交互时，应用不需要任何位置更新。如清单 2-5 所示，它将在 `onPause()` 方法中注销 `LocationListener`。

### 清单 2-5：移除 LocationListener

```
@Override
protected void onPause() {
    super.onPause();
    locationManager.removeUpdates(this);
}
```

如果使用了 `BroadcastReceiver` 方式，应用也会再次调用 `locationManager.removeUpdates()`，并传递传递给 `registerSingleUpdate()` 的 `PendingIntent`。

现在，应用已具有用于初始化自身、处理位置更新和清理自身的代码。示例应用实现的下一步是响应用户在应用运行期间启用/禁用位置权限。

## 启动位置设置 Activity

值得讨论的应用最后一个细节是屏幕上允许用户更改位置提供程序设置的按钮。为了从特定位置提供程序接收位置数据，应用应确保该位置提供程序已由用户启用。如果用户当前未启用该提供程序，位置设置 Activity 可以为用户显示，并允许他们在不离开应用的情况下启用提供程序。当示例应用中的“更改位置提供程序设置”按钮被按下时，就会发生这种情况。实现这一点实际上非常简单，如清单 2-6 所示，并且发生在按钮点击的处理程序中。

### 清单 2-6：启动位置设置 Activity

```
public void onChangeLocationProvidersSettingsClick(View view)
{
    startActivity(new Intent(Settings.ACTION_LOCATION_SOURCE_SETTINGS));
}
```

位置设置 Activity 屏幕如图 2-3 所示。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_61_0.png)

图 2-3：位置设置屏幕

现在你已拥有一个能够确定当前位置的应用，尝试将应用加载到实际设备上，花些时间尝试不同的位置提供程序，特别注意 TTF 和精度差异。尝试在不同环境下运行应用（室内和室外，晴天和阴天，城市和农村），以查看它们如何影响各种位置提供程序。花些时间了解提供程序的工作原理，将让你了解它们的局限性。

## 摘要

本章介绍了使用 Android 位置服务所需的一些基本 SDK 元素。本章讨论了一些基础类，并研究了用于确定设备当前位置的简单应用的实现。这个应用确实是“晴天”场景，并未处理应用在使用位置服务时会面临的一些现实问题。尽管本章的信息足以让你上手，但接下来的几章将介绍如何充分利用 Android 位置服务。





## 追踪设备移动

## 本章内容

- 使用 Android 位置服务持续追踪设备位置
- 使用 Google Maps 库将位置数据绘制在地图上
- 使用广播接收器在后台追踪位置
- 考虑对电池寿命的影响

作为 Android 位置服务的介绍，第 2 章讨论了如何获取设备的当前位置。本章展示了其他功能，并介绍了一个示例应用，该应用可追踪设备移动过程中的位置。本章构建的应用演示了如何接收设备的当前位置，将该位置持久化到数据库中，并使用适用于 Android 的 Google Maps 外部库在地图上绘制行进路径——即所有持久化的位置。

随着功能的增加，复杂性也随之增加。持续追踪设备位置数据意味着保持更多设备硬件（例如 Wi-Fi 无线电或 GPS 无线电）处于活动状态，这可能会对电池寿命产生不利影响。此外，应用需要处理接收到错误位置数据的情况，以及一个或所有位置提供程序不可用的情况。

本章的示例应用由三个 Android 应用组件组成：一个用于显示当前位置和先前位置的 activity，一个在后台接收位置数据并将新位置存储在数据库中的广播接收器，以及另一个仅在应用处于前台时接收位置更新以更新显示的广播接收器。

应用的主屏幕如图 3-1 所示。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_63_0.png)

图 3-1：示例应用的主屏幕，显示地图以及开始和停止按钮

## 收集位置数据

示例应用需要执行的任务之一是收集和持久化位置数据。此外，即使不在前台，应用也应继续收集和保存位置数据。仅仅因为用户接到电话或决定回复电子邮件，应用就不应停止追踪位置数据。

可用于执行后台任务的两个 Android 应用组件是服务和广播接收器。每个组件都有针对追踪位置数据的独特优缺点列表。使用哪一个的决定将很大程度上取决于应用的需求。

本章的示例应用使用广播接收器在后台接收位置更新。但是，本章还提供了用于在后台接收位置更新的服务框架，并提供了关于何时使用广播接收器和何时使用服务的指导。

## 使用广播接收器接收位置更新

使用广播接收器获取位置信息与使用广播接收器接收其他 Android 事件的通知类似。根据过滤器将 intent 传递给接收器，这些 intent 包含广播接收器读取和处理的数据。

要使用广播接收器接收位置更新，开发人员必须（顺序不限）：

- 创建扩展 BroadcastReceiver 的类。
- 将子类作为 BroadcastReceiver 在 Android 中注册。
- 在 LocationManager 接收到新位置信息时注册要广播的 intent。

以下各部分将处理这三个必要步骤。

### 扩展 BroadcastReceiver

如前所述，示例应用使用两个广播接收器来追踪和显示设备位置。由于这两个类将共享一些常见功能，两个广播接收器都扩展了 LocationBroadcastReceiver。LocationBroadcastReceiver 包含从 intent 中检索位置数据并将其传递给子类的功能。

传递给 LocationBroadcastReceiver 的 intent 可以包含不仅仅是更新的位置信息。回顾第 2 章，LocationListener 接口提供的方法不仅允许 Android 位置服务发送位置更新，还允许向 LocationListener 发送关于位置提供程序状态的消息，以及位置提供程序何时启用或禁用的消息。相同的信息可以从传递给广播接收器的 intent 中检索。表 3-1 列出了当 intent 从 Android 位置服务发送时可以驻留在 intent 的 extras bundle 中的 extras。

### 表 3-1：Intent 额外常量

| 常量 | 数据类型 | 提供的数据 |
| :--- | :--- | :--- |
| LocationManager.KEY_LOCATION_CHANGED | Location | 更新的位置信息 |
| LocationManager.KEY_PROVIDER_ENABLED | boolean | 提供程序启用/禁用时的广播事件标志 |
| LocationManager.KEY_PROXIMITY_ENTERING | boolean | 指示接近警报是进入还是退出 |
| LocationManager.KEY_STATUS_CHANGED | int | 广播状态变更时位置提供程序的更新状态 |

查询 intent extras 中表 3-1 所示的值，可以提供广播 intent 的原因。例如，如果 extras 中存在 LocationManager.KEY_LOCATION_CHANGED，则该 intent 是在新设备位置可用时作为响应发送的。

### 清单 3-1：读取位置 intent

```
@Override
public void onReceive(Context context, Intent intent)
{
    if (intent.hasExtra(LocationManager.KEY_LOCATION_CHANGED))
    {
        // ...
    }
    else if (intent.hasExtra(LocationManager.KEY_PROVIDER_ENABLED))
    {
        // ...
    }
    else if (intent.hasExtra(LocationManager.KEY_PROXIMITY_ENTERING))
    {
        // ...
    }
    else if (intent.hasExtra(LocationManager.KEY_STATUS_CHANGED))
    {
        // ...
    }
}
```

### 将 BroadcastReceiver 与 Android 注册

要使广播接收器接收已广播的 intents，它需要与 Android 注册。有两种方法可以执行注册：在应用的清单中，或在 Context 上调用 registerReceiver()。尽管每种注册方法最终都会达到相同的结果，但它们会导致 Android 与广播接收器以不同方式交互。

### 清单注册

清单注册方法允许广播接收器在 intents 可用时接收它们，即使当前没有其他应用组件运行。对于位置 intents，这意味着在 LocationManager 通过调用 LocationManager.requestLocationUpdates() 得知希望接收位置信息后，即可接收。清单注册提供了一种简便方法，让应用在后台接收位置更新通知，这是本章示例应用的要求之一。

示例应用中将在后台接收位置更新的广播接收器是 TrackLocationBroadcastReceiver。要在应用清单中注册广播接收器，必须在 AndroidManifest.xml 的 <application> 部分中放置一个 <receiver> 元素。虽然只需指定扩展 BroadcastReceiver 的类的名称，但也应该在清单中指定过滤器，这样广播接收器只会接收与应用相关的 intents。追踪位置更新的广播接收器的应用清单声明如清单 3-2 所示。

### 清单 3-2：广播接收器清单声明

```
<receiver android:name=".location.TrackLocationBroadcastReceiver">
    <intent-filter >
        <action android:name="root.gast.playground.location.ACTION_LOCATION_CHANGED"/>
    </intent-filter>
</receiver>
```

在清单 3-2 中，接收器的 android:name 属性用于声明哪个类是应该接收位置更新的广播接收器。代码还通过在 intent 过滤器元素中声明一个操作，指定操作 "root.gast.playground.location.ACTION_LOCATION_CHANGED" 的 intents 应该发送到接收器。

指定的操作名称是此应用独有的。在清单中声明为名称的字符串将与用于设置将为位置更新广播的 intent 的字符串匹配。

在清单中注册广播接收器使您能够将广播接收器“挂钩”到 Android，以便接收 intents，而无需在代码中对广播接收器做任何操作。如果您扫描示例应用中对 TrackLocationBroadcastReceiver 的引用，您将找不到任何引用。代码甚至不需要实例化 TrackLocationBroadcastReceiver 实例，因为 Android 将负责创建实例并管理其生命周期。当待处理 intent 与 LocationManager 注册时（并且位置更新由位置提供程序提供），TrackLocationBroadcastReceiver 会自动开始接收位置更新，并在待处理 intent 从 LocationManager 注销时停止接收更新。在示例应用中，当用户按下主 activity 中的“开始追踪”按钮时注册待处理 intent，当用户按下“停止追踪”按钮时注销。

使用清单注册的广播接收器时，需要牢记的一个重要点是，接收 onReceive() 调用的实际实例仅在 onReceive() 调用期间有效。事实上，每次对 onReceive() 的调用可能都在广播接收器的不同实例上。这意味着您应该避免向其他类进行异步调用，或存储可能在后续对 onReceive() 的调用中需要的类级别状态。

### 手动 BroadcastReceiver 注册

要在应用清单之外注册广播接收器，应用需要在 Context 实例上调用 registerReceiver()。这应在同时具有启动和停止组件的生命周期方法的应用组件中执行（例如服务和 activity），因为广播接收器还需要通过调用 unregisterReceiver() 来注销。在 activity 中未能重新注册广播接收器会导致异常，Android 会警告内存泄漏。这是基于清单的注册和手动注册之间的区别之一。使用手动注册时，应用负责广播接收器的生命周期，而在基于清单的注册中，Android 负责生命周期。

基于清单的注册和手动注册之间的另一个更显著的区别是，手动注册会导致 Android 使用相同的广播接收器实例。对于基于清单注册的广播接收器，这意味着应用可以存储类级别状态，以供后续对 onReceive() 的调用使用。

示例应用使用手动注册的广播接收器，在新位置数据到达时更新显示。TrackLocationActivity 负责维护显示的状态并确保将新位置添加到地图。由于 TrackLocationActivity 需要了解位置更新，它包含一个内部类广播接收器，该接收器将接收位置更新。





由于广播接收器仅在活动位于前台时才需要，因此在活动的 onResume() 方法中注册广播接收器并在 onPause() 方法中注销它是合理的。清单 3-3 显示了 TrackLocationActivity.onPause() 和 TrackLocationActivity.onResume() 生命周期方法的部分实现。

## LISTING 3-3: 注册/注销广播接收器

```
@Override
protected void onResume() {
    super.onResume();
    registerReceiver(broadcastReceiver, new IntentFilter(ADD_LOCATION_ACTION));
    // perform additional onResume tasks
}

@Override
protected void onPause() {
    super.onPause();
    unregisterReceiver(broadcastReceiver);
    // perform additional onPause tasks
}
```

代码片段 TrackLocationActivity.java

注册和注销广播接收器不会影响以 intent 形式的位置更新是否被广播。它只影响广播接收器接收这些 intent 的能力。

## 使用 PendingIntent 请求位置更新

广播接收器实现并向 Android 注册后，应用需要在位置数据更新可用时请求广播 intent。在提出此请求之前，需要创建一个 PendingIntent。示例应用在 createPendingIntent() 中创建挂起 intent，如清单 3-4 所示。

## LISTING 3-4: PendingIntent 创建

```
private PendingIntent createPendingIntent() {
    Intent intent = new Intent(ADD_LOCATION_ACTION);
    return PendingIntent.getBroadcast(getApplicationContext(),
    REQUEST_CODE,
    intent,
    PendingIntent.FLAG_UPDATE_CURRENT);
}
```

代码片段 TrackLocationActivity.java

传递给 getBroadcast() 的参数包括：应执行广播的上下文、用户定义的请求代码（未使用）、要广播的 intent，以及控制广播 intent 时可以设置哪些部分的标志。将要广播的 intent 在创建时会在其构造函数中传递一个操作。此字符串必须与声明用于接收此 intent 的任何 intent 过滤器中的操作匹配；无论它是在清单注册的广播接收器中，还是在手动注册的广播接收器中。

创建挂起 intent 后，通过调用 LocationManager.requestLocationUpdates() 请求位置更新，其方式与第 2 章中注册 LocationListener 类似。注册位置更新的代码显示在清单 3-5 中。

## LISTING 3-5: 注册启用的位置提供程序

```
Criteria criteria = new Criteria();
criteria.setAccuracy(Criteria.ACCURACY_COARSE);
for (String provider : locationManager.getProviders(criteria, true))
{
    Log.d(TAG, "Enabling provider " + provider);
    locationManager.requestLocationUpdates(provider, 0, 0, pendingIntent);
}
```

与第 2 章一样，代码使用条件对象来指定要使用的位置提供程序的特征，并将可能的位置提供程序列表限制为用户当前启用的那些。

## 一个 Intent，多个接收器

仔细检查示例应用后，您会发现它使用了两个广播接收器：一个是清单注册的，将在后台收集位置更新；另一个是手动注册/注销的，将在前台收集位置数据以更新 UI。由于两个广播接收器都应以类似方式处理传入的位置数据，因此两个广播接收器都不直接扩展 BroadcastReceiver。TrackLocationBroadcastReceiver 和 UpdateViewBroadcastReceiver 都改为扩展 LocationBroadcastReceiver。

LocationBroadcastReceiver 提供了接收已广播 intent 的代码，提取相关位置数据，并调用两个广播接收器上的正确回调方法（参见图 3-2）。这看起来可能有点多余，但这使应用能够通过 FilteringLocationBroadcastReceiver 统一提供位置过滤，该内容将在本章后面讨论。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_68_0.png)

### 图 3-2：BroadcastReceiver 类图

虽然在这种情况下使用广播接收器来获取后台位置更新是合理的，但也可以使用服务。下一节将介绍如何实现服务以接收后台位置更新。

## 为什么不使用服务？

服务是 Android 中用于在后台执行任务的常用应用组件。允许服务接收位置更新，就像实现 LocationListener 并在服务的 onStartCommand() 和 onDestroy() 生命周期方法中分别注册或注销服务以从 LocationManager 接收位置更新一样简单。后台跟踪位置的服务将类似于清单 3-6。

## LISTING 3-6: 实现 LocationListener 的骨架服务

```
public class LocationTrackingService extends Service implements LocationListener
{
    private LocationManager locationManager;

    @Override
    public IBinder onBind(Intent intent)
    {
        // ...
    }

    @Override
    public void onLocationChanged(Location location)
    {
        // ...
    }

    @Override
    public void onProviderDisabled(String provider)
    {
        // ...
    }

    @Override
    public void onProviderEnabled(String provider)
    {
        locationManager.requestLocationUpdates(provider, 0, 0, this);
    }

    @Override
    public void onStatusChanged(String provider, int status, Bundle extras)
    {
        // ...
    }

    @Override
    public void onCreate()
    {
        super.onCreate();

        locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);
    }
    @Override
    public int onStartCommand(Intent intent, int flags, int startId)
    {
        for (String provider : locationManager.getProviders(true))
        {
            locationManager.requestLocationUpdates(provider, 0, 0, this);
        }

        return super.onStartCommand(intent, flags, startId);
    }

    @Override
    public void onDestroy()
    {
        super.onDestroy();

        locationManager.removeUpdates(this);
    }
}
```

这与第 2 章中注册 Activity 以接收位置更新通知的示例非常相似。当应用启动服务时，服务将开始在其回调方法中接收位置数据。当服务被销毁时，它将从 LocationManager 注销自己，不再接收位置更新。

如果广播接收器和服务都可以为此用例提供类似功能，为什么要二选一？为某些后台任务选择广播接收器而非服务的一个原因是，与服务相比，广播接收器可以是用于被动收集位置数据的更轻量级应用组件。清单注册的广播接收器不需要在 onReceive() 调用之外存在，因此在方法返回后即可立即进行垃圾回收。此外，由于广播接收器可以在应用清单中声明，因此广播接收器可能需要更少的设置代码。在本应用中，清单注册的广播接收器在清单之外的应用中根本没有被引用。

使用清单注册的广播接收器的主要缺点是，它们不应在 onReceive() 的多次调用之间保持状态。一旦 onReceive() 方法返回，实际实例就成为垃圾回收的候选对象。这可能阻止实例数据为下一次对 onReceive() 的调用而保留。这可能是一项难以克服的限制。如果应用需要在多次位置更新之间存储状态，服务可能是更好的应用组件。广播接收器对于简单计算可能更方便，但服务更适合需要大量状态的复杂例程。

既然应用可以接收数据，下一步就是向用户展示位置数据。这将在下一节中讨论。

## 查看跟踪数据

为了向用户展示位置数据，TrackLocationActivity 将显示一个 Google 地图，并在上面绘制跟踪点。当活动位于前台时，应用还将在接收到新点时更新屏幕，以向用户提供最新的位置信息。





## Google Map 库组件

要使用点数据显示 Google 地图，TrackLocationActivity 使用 Google Maps 外部库中的以下类：

- MapView
- OverlayItem
- ItemizedOverlay
- MapActivity

要使用地图库，应用程序清单需要包含以下代码：`<uses-library android:name="com.google.android.maps" />`。除了清单条目外，还必须引用 maps .jar 文件。在 Eclipse 中，这是通过将项目构建设置为 Google APIs 的一个版本而不是标准 Android 平台的一个版本来完成的。图 3-3 显示了 Eclipse 中的目标构建选择屏幕。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_71_0.png)

图 3-3: 在 Eclipse 中选择 Google API 构建目标

### MapView

MapView 是 TrackLocationActivity 中显示地图的视图。活动的布局包含带有 android:apiKey 属性的 `<com.google.android.maps.MapView` 元素（参见清单 3-7）。使用地图视图需要 API key 属性。该 key 由用于为您的应用签名 APK 的证书生成，可以从 Google Maps 外部库主页获取，该主页位于 http://code.google.com/android/add-ons/google-apis/maps-overview.html（参见清单 3-7）。

### 清单 3-7: TrackLocationActivity 布局

```
<com.google.android.maps.MapView
    android:id="@+id/mapView"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:clickable="true"
    android:apiKey="<app_api_key>"
    android:layout_alignParentTop="true"
    android:layout_above="@id/buttonsLayout" />
```

### OverlayItem

OverlayItem 是绘制在地图上的对象。叠加项是地图上需要表示的位置数据（纬度、经度和精度）的容器。

类 PointOverlayItem 扩展 OverlayItem，并在示例应用中用作从 Android 位置服务接收的位置信息的容器。PointOverlayItem 的实现如清单 3-8 所示。

### 清单 3-8: PointOverlayItem

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_72_0.png)

```
public class PointOverlayItem extends OverlayItem
{
    private float accuracy;

    public PointOverlayItem(double latitude, double longitude, float accuracy)
    {
        super(createGeoPoint(latitude, longitude),
        String.format("(%f, %f)", latitude, longitude),
        "");
        this.accuracy = accuracy;
    }

    private static GeoPoint createGeoPoint(double latitude, double longitude)
    {
        int e6Latitude = (int) (latitude * 1E6);
        int e6Longitude = (int) (longitude * 1E6);
        return new GeoPoint(e6Latitude, e6Longitude);
    }

    public float getAccuracy()
    {
```

### 清单 3-8（续）

```
return accuracy;
}
}
```

### ItemizedOverlay

ItemizedOverlay 保存需要绘制在叠加层上的叠加项列表，并定义如何绘制这些项。因为 ItemizedOverlay 是抽象的，示例应用创建了扩展 ItemizedOverlay 的类 TrackLocationOverlay。TrackLocationOverlay 维护一个 PointOverlayItems 列表，这些项将由 draw() 方法在地图上绘制。

draw() 方法定义如何绘制每个叠加项，在此情况下，它将遍历 PointOverlayItems 列表并在地图上绘制每一项。此外，该方法还将在每个点之间绘制一条线，以便用户轻松确定跟踪的路径。此外，每个点周围还绘制了一个圆，指示从位置服务接收的位置的精度。清单 3-9 显示了 draw() 方法的实现以及用于在地图上绘制的初始化 paint 实例的构造函数。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_73_0.png)

### 清单 3-9: TrackLocationOverlay

```
public class TrackLocationOverlay extends ItemizedOverlay<OverlayItem>
{
    private List<PointOverlayItem> pointOverlayList =
        new ArrayList<PointOverlayItem>();
    private Paint trackingPaint;
    private Paint strokePaint;
    private Paint fillPaint;
    private MapView mapView;

    public TrackLocationOverlay(Drawable defaultMarker, MapView mapView)
    {
        super(boundCenterBottom(defaultMarker));

        trackingPaint = new Paint();
        trackingPaint.setColor(Color.RED);
        trackingPaint.setStrokeWidth(7);

        strokePaint = new Paint();
        strokePaint.setColor(Color.BLUE);
        strokePaint.setStrokeWidth(2);
        strokePaint.setStyle(Style.STROKE);

        fillPaint = new Paint();
        fillPaint.setColor(Color.BLUE);
        fillPaint.setStyle(Style.FILL);
        fillPaint.setAlpha(32);

        this.mapView = mapView;
    }

    @Override
```

```
protected OverlayItem createItem(int i)
{
    return pointOverlayList.get(i);
}

@Override
public int size()
{
    return pointOverlayList.size();
}

public void addPoint(double latitude, double longitude, float accuracy)
{
    pointOverlayList.add(new PointOverlayItem(latitude,
                                          longitude, accuracy));
    mapView.invalidate();
}

@Override
public void draw(Canvas canvas, MapView mapView, boolean shadow)
{
    super.draw(canvas, mapView, shadow);

    // If list is empty, then there is nothing to draw
    // (if(pointOverlayList.isEmpty())
    {
        PointOverlayItem previous = null;

        for (PointOverlayItem pointOverlayItem : pointOverlayList)
        {
            if (previous != null)
            {
                Projection projection = mapView.getProjection();

                android.graphics.PointF previousPoint =
                    projection.toPixels(previous.getPoint(), null);

                android.graphics.Point currentPoint =
                    projection.toPixels(pointOverlayItem.getPoint(), null);

                canvas.drawLine(previousPoint.x,
                                previousPoint.y,
                                currentPoint.x,
                                currentPoint.y,
                                trackingPaint);
            }

            previous = pointOverlayItem;
        }

        PointOverlayItem last =
            pointOverlayList.get(pointOverlayList.size() - 1);
        android.graphics.Point lastPoint =
            mapView.getProjection().toPixels(last.getPoint(), null);
```

```
// Draw circle(s) for accuracy. The inner circle will be translucent
// so it does not cover up the point marker.
canvas.drawCircle(lastPoint.x,
        lastPoint.y,
        last.getAccuracy(),
        strokePaint);

canvas.drawCircle(lastPoint.x,
        lastPoint.y,
        last.getAccuracy(),
        fillPaint);
}
}
```

### MapActivity

要使用 Google Maps 外部库，TrackLocationActivity 需要扩展 MapActivity。MapActivity 添加了两个值得特别关注的方法：isRouteDisplayed() 和 isLocationDisplayed()。这些方法由 Google Maps 库用于计费目的，需要准确反映活动当前是否分别显示路线和位置信息。如果 MapActivity 用于提供路线导航，isRouteDisplayed() 方法应返回 true。由于此应用仅显示从 GPS 接收的历史点，将返回 false。未能准确提供此信息违反了该库的服务条款（ToS）。

MapView 是显示屏幕上地图和点的组件。MapActivity 及其任何扩展类将负责 MapView 的初始化和清理。

迄今为止，本书的配套应用可以接收和显示位置数据。下一节讨论了如何以及为什么需要过滤位置数据。

## 过滤位置数据

通常，有必要过滤从 Android 位置服务获取的原始位置数据。提供位置数据过滤的动机之一是多个位置提供程序可能同时提供位置数据。虽然这确实增加了应用的健壮性，但也增加了复杂性，因为应用必须确定接受哪些位置更新，忽略哪些。

例如，如果应用正在从 GPS 提供程序接收高精度的位置更新，然后又从网络提供程序接收低精度的位置更新，那么该应用可能希望忽略来自网络提供程序的位置更新。或者，如果应用长时间未接收到任何位置更新，它可能希望接受来自任何位置提供程序的任何精度的位置更新，因为不准确的数据通常比没有数据好。

示例应用在 FilteringLocationBroadcastReceiver 类中提供过滤算法。这是应用中直接使用的两个广播接收器的父类，因此为两个接收器提供通用过滤。这对应用至关重要，因为用户不希望位置被持久化到数据库但未在屏幕上更新。这



架构允许两个广播接收器使用相同的过滤算法，而无需直接相互通信。

过滤代码位于 FilteringLocationBroadcastReceiver.onLocationChanged()（参见清单 3-10），这是 LocationBroadcastReceiver 在接收到新位置时会调用的回调方法。

## 清单 3-10: FilteringLocationBroadcastReceiver

```java
public abstract class FilteringLocationBroadcastReceiver extends
LocationBroadcastReceiver
{
    private static final String TAG = "FilteringLocationBroadcastReceiver";
    private static final int TIME_THRESHOLD = 30000; // 30 sec.
    private static final int ACCURACY_PERCENT = 10;
    private static final int VELOCITY_THRESHOLD = 200; // m/s

    @Override
    public void onLocationChanged(Context context, Location location)
    {
        Point lastPoint =
                PointDatabaseManager.getInstance(context).retrieveLatestPoint();
        if (lastPoint == null)
        {
            Log.d(TAG, "Adding point");
            onFilteredLocationChanged(context, location);
        }
        else
        {
            float currentAccuracy = location.getAccuracy();
            float previousAccuracy = lastPoint.getAccuracy();
            Point point =
                    PointDatabaseManager.getInstance(context).retrieveLatestPoint();
            // True IFF accuracy is greater, but limited to 10% of the previous
            // accuracy and new point was generated by the same provider
            float accuracyDifference = Math.abs(previousAccuracy - currentAccuracy);
            boolean lowerAccuracyAcceptable = currentAccuracy > previousAccuracy
                    && lastPoint.getProvider().equals(location.getProvider())
                    && (accuracyDifference < previousAccuracy / ACCURACY_PERCENT);
            float[] results = new float[1];
            Location.distanceBetween(point.getLatitude(),
                    point.getLongitude(),
                    location.getLatitude(),
                    location.getLongitude(),
                    results);
            float velocity =
                    results[0] / ((location.getTime() - point.getTime()) / 1000);
            // Accept the new point if:
            // * The velocity seems reasonable (point did not jump) and one of the
            // *   following
            // *   * It has a better accuracy
            // *   * The app has not accepted a point in TIME_THRESHOLD
            // *   * Its wrong accuracy is still acceptable
            if (velocity <= VELOCITY_THRESHOLD
                    && (currentAccuracy < previousAccuracy
                    || (location.getTime() - lastPoint.getTime()) > TIME_THRESHOLD
                    || lowerAccuracyAcceptable)
            {
                Log.d(TAG, "Adding point");
                onFilteredLocationChanged(context, location);
            }
            else
            {
                Log.d(TAG, "Ignoring point");
            }
        }
    }
    protected abstract void onFilteredLocationChanged(Context context,
            Location location);
}
```

清单 3-10 提供了应用程序执行位置过滤的代码。它将最近接收到的位置更新与上一个持久化的位置更新进行比较，后者需要从内部应用数据库中检索，因为清单注册的广播接收器无法在对 onLocationChanged() 的调用之间存储任何实例状态。只有在以下情况下，才会持久化新位置：

- 尚未持久化任何其他点。
- 新点的精度优于前一个点的精度。
- 在定义的时间阈值内未接收到任何点（本示例中为 30 秒）。
- 新点的精度略差于前一个点的精度，且新点来自同一提供程序。

前两个要点的理由显而易见。这些分别是应用程序接收其第一个位置和应用程序接收到更精确位置数据的场景。

第三个要点是设备可能一直在使用 GPS 提供程序的位置更新，但突然失去接收进一步更新的能力的场景。由于应用程序正在从所有启用的位置提供程序接收位置更新，因此在无法获得更精确数据时，应使用精度较低的数据。

第四个要点处理给定位置提供程序继续提供位置更新的情况。位置精度可能会波动，只要精度在可接受范围内，应用程序就不应忽略精度较低的更新。

FilteringLocationBroadcastReceiver 中应用的另一个过滤器是速度过滤器。该过滤器将通过计算速度并将其与阈值进行比较，忽略那些位置似乎在非常短的时间内“跳转”到另一个位置的位置更新。

速度是通过计算最近持久化点与当前位置之间的距离，以及最近持久化点与当前位置之间的时间差来确定的。两点之间的距离通过调用 Location.distanceBetween() 检索。该方法接受两点的纬度和经度坐标以及一个浮点数组，该数组将保存计算结果。结果数组的大小必须至少为 1，并将在数组的零号位置返回近似距离（米）。距离计算使用 WGS84 椭球体定义。

对于示例应用，速度阈值设置为 200 m/s，时间阈值设置为 30 秒，这意味着任何到达所需速度大于 200 m/秒的位置都将被忽略。

至此，本章示例应用已完全功能正常。然而，有必要讨论持续位置跟踪如何影响电池寿命，因为持续保持设备硬件处于活动状态会对电池寿命产生不利影响。

## 持续位置跟踪与电池寿命

持续跟踪设备位置会对电池寿命产生巨大影响。这主要是由于启用了 GPS 无线电和 Wi-Fi 无线电等硬件组件。第 2 章简要讨论了位置和电池寿命，但确实淡化了这些问题，因为该应用只收集了一个点。由于本章示例应用在用户酌情下收集多个点，电池寿命问题已无法再被忽略。

### 降低位置更新频率

在接收位置数据时，降低电池消耗的最简单方法之一是减少从位置服务获取位置更新的频率。您可以通过配置传递给 LocationManager.requestLocationUpdates() 的参数来实现这一点。请回想，当用户按下“开始跟踪”按钮时，点击处理程序向 locationManager 发出了以下调用：

```
locationManager.requestLocationUpdates(provider, 0, 0, pendingIntent);
```

第二个和第三个参数定义了接收位置更新的最小时间和最小距离。通过为参数传递零，位置服务将尽可能频繁地提供位置更新。虽然这种方法可能产生最完整的数据集，但从电池寿命的角度来看，它也是效率最低的。指定大于零的值可能会阻止位置提供程序的无线电保持持续开启，从而节省电池寿命。虽然某些应用可能绝对需要尽可能频繁地接收位置更新，但情况并非总是如此。限制更新之间的时间并允许无线电休息是改善应用电池消耗的简单方法。

最小时间和最小距离值不必统一应用于每个位置提供程序，因为 requestLocationUpdates() 方法允许按位置提供程序指定最小时间和最小距离。

### 限制位置提供程序

改善电池寿命的另一种方法是限制用于获取位置更新的位置提供程序。虽然用户可能启用了所有位置提供程序，但应用不需要从所有提供程序请求更新。在某些情况下，应用可以使用低功耗位置提供程序来执行所需任务，并绕过精度降低的问题。

请回想第 2 章，选择位置提供程序的参数可以在 Criteria 类中设置。Criteria.setPowerRequirement() 将通过传递 POWER_LOW、POWER_MEDIUM 或 POWER_HIGH 来定义可以使用哪些位置提供程序。

## 摘要

本章描述了使用位置数据的更复杂用例，并提供了一个可运行的解决方案，演示了如何使用 Android 跟踪位置数据。通过使用广播接收器和 Google Maps 外部库，示例应用既可以记录也可以向用户展示位置信息。本章还介绍了跟踪位置数据时可能出现的常见问题的一些解决方案，例如处理错误的位置点以及与位置提供程序失去连接。





## 邻近提醒

### 本章内容

- 使用地理编码 API 将位置转换为纬度和经度点
- 使用 Android 邻近提醒
- 了解邻近提醒 API 的局限性
- 通过替代的邻近提醒实现获得更好的电池续航

前几章讨论了 Android 位置服务的基础知识：如何获取设备的当前位置以及如何跟踪移动中的设备。本章讨论位置服务的邻近提醒功能。邻近提醒呈现出一种略有不同的范式，即它们允许应用在设备进入或离开定义区域时收到通知，而不是在有新位置数据可用时通知应用。除了展示邻近提醒功能外，本章还介绍了与邻近提醒相关的一些局限性。

为了演示 Android 邻近提醒功能，本章提供了一个应用，允许用户为目标区域设置邻近提醒。一旦设备进入或离开目标区域，应用就会显示通知，提醒用户设备已进入或离开目标区域。

### 应用结构

示例应用必须执行三项主要任务，以实现当设备进入或离开用户定义区域时通知用户的总体目标。这些任务是：

- 允许用户以 LocationManager 可用于设置邻近提醒的方式定义目标位置
- 调用 LocationManager 以设置邻近提醒
- 响应邻近提醒以设置通知

为了完成第一项任务（即允许用户为邻近提醒定义目标区域），应用必须将用户输入的位置转换为 LocationManager 可用的形式。这里的复杂性在于，LocationManager 需要纬度和经度坐标来设置邻近提醒，而人类倾向于按名称引用位置。为了帮助弥补这一差距，Android 支持地理编码。

### 地理编码

地理编码是将位置名称转换为其纬度和经度坐标的行为。Android 原生提供地理编码和逆地理编码（将纬度和经度坐标转换为位置信息）的功能，无需第三方库。为了代表用户为某个位置设置邻近提醒，应用将允许用户搜索位置，然后对该位置进行地理编码，以获取邻近提醒所需的纬度和经度坐标。

示例应用包含 GeocodeActivity，该活动负责从用户处收集目标位置信息，并为 LocationManager 对位置进行地理编码。图 4-1 描绘了用于收集用户输入的 GeocodeActivity 类布局。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_81_0.png)

图 4-1：GeocodeActivity 屏幕

GeocodeActivity 的 UI 允许用户输入自由格式文本，并通过按“查找位置”按钮执行位置查询。随后，用户将根据其输入看到一系列可能的匹配项。从此处，用户可以为邻近提醒选择目标位置。图 4-1 显示了在用户输入位置字符串并按“查找位置”按钮后正在运行 GeocodeActivity 的应用。请注意，用户在输入位置时不需要非常具体。在此示例中，用户仅输入了 Springfield，应用呈现了一系列 Springfield 位置作为邻近提醒的候选目标位置。这一系列可能的位置匹配项是通过将用户提供的位置字符串传递给 Geocoder 类生成的。

### android.location.Geocoder

Geocoder 类负责 Android 中的地理编码和逆地理编码。在示例应用中，当用户单击“查找位置”按钮时，会调用 Geocoder。GeocodeActivity 的清单指定，单击按钮时将运行方法 onLookupLocationClick()。onLookupLocationClick() 的实现如清单 4-1 所示。

### 清单 4-1：使用 Geocoder

```
private static final int MAX_ADDRESSES = 30;
public void onLookupLocationClick(View view)
{
    if (Geocoder.isPresent())
    {
        EditText location =
        (EditText) findViewById(R.id.enterLocationValue);

        try
        {
            Geocoder geocoder = new Geocoder(this);
            List<Address> addressList =
            geocoder.getFromLocationName(location.getText().toString(),
            MAX_ADDRESSES);

            List<AddressWrapper> addressWrapperList =
            new ArrayList<AddressWrapper>();

            for (Address address : addressList)
            {
                addressWrapperList.add(new AddressWrapper(address));
            }

            ArrayAdapter<AddressWrapper> arrayAdapter =
            new ArrayAdapter<AddressWrapper>(this,
            android.R.layout.simple_list_item_single_choice,
            addressWrapperList);
            setListAdapter(arrayAdapter);
        }
        catch (IOException e)
        {
            Log.e(TAG, "Could not geocode address", e);

            new AlertDialog.Builder(this)
            .setMessage(R.string.geocodeErrorMessage)
            .setTitle(R.string.geocodeErrorTitle)
            .setPositiveButton(android.R.string.ok,
            new DialogInterface.OnClickListener()
            {
                @Override
                public void onClick(DialogInterface dialog, int which)
                {
                    dialog.dismiss();
                }
            }).show();
        }
    }
}
```

该方法首先调用 `Geocoder.isPresent()`，以确保执行地理编码和逆地理编码所需的方法（`Geocoder.getFromLocationName()` 和 `Geocoder.getFromLocation()`）在设备运行的 Android 版本中具有具体实现。`isPresent()` 方法仅在 API 级别 9 及更高版本中可用。需要注意的是，即使 `Geocoder.isPresent()` 返回 true，执行地理编码的方法仍可能返回空列表。虽然 `Geocoder.isPresent()` 方法提供了一些关于是否可以执行地理编码的指导，但它不提供任何保证。

在检查 `Geocoder.isPresent()` 的返回值后，将从 `EditText` 视图中读取用户输入的位置字符串，并连同要返回的最大位置数（`MAX_ADDRESSES`）一起传递给 `Geocoder.getFromLocationName()`。示例应用将 `Geocoder.getFromLocationName()` 限制为 30 个地址。此值应确保用户想要的位置包含在返回值中。

传递给 `Geocoder.getFromLocationName()` 的字符串参数不需要是正确的地址即可执行地理编码。如图 4-1 所示，用户可以输入松散定义的位置，例如城市名称。在此示例中，`Geocoder.getFromLocationName()` 将返回一系列可能的匹配项。自然，位置字符串越具体，返回的位置数量就越少。例如，包含门牌号、街道名称、城市、州和国家的常规街道地址将产生少量匹配项（很可能只有一个）。另一方面，简单的城市名称将产生大量匹配项，因为可能存在同名的多个城市。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_83_0.png)

图 4-2：地理编码自由女神像

`Geocoder.getFromLocationName()` 方法在可解析的查询字符串方面非常灵活。除了位置外，它还可以解析地标的坐标，如图 4-2 所示。

`Geocoder.getFromLocationName()` 依赖于网络查找来解析查询字符串的位置坐标。如果由于连接问题导致网络查找失败，`Geocoder.getFromLocationName()` 将抛出 `IOException`。在示例应用中，随后会显示一个 `AlertDialog` 以告知用户问题并建议他们重新提交查询。显示 `AlertDialog` 将提供一些关于调用失败频率的洞察。

### 读取地理编码响应

`Geocoder.getFromLocationName()` 的输出是一系列 `Address` 对象，表示作为参数传递的字符串的可能位置。`Address` 类包含关于位置的多个信息，包括特定于区域设置的地址表示以及位置的纬度和经度坐标。`Address` 中包含的数据基于



用于表示地址的 xAL（可扩展地址语言）规范（http://www.oasis-open.org/committees/ciq/ciq.html#6）。

由于 Address 类和 xAL 规范旨在支持多个区域设置（格式不同）中的地址，因此 Address 类中包含大量成员数据。对于示例应用，只需要纬度和经度坐标以及足够的地址信息来构建向用户显示的有意义字符串。

示例应用需要文本地址信息（街道号码、州和城市），以便向用户显示有意义的位置地址。访问文本地址信息的最简单方式是通过 Address 类的地址行列表成员。地址行列表包含适合在任何区域设置下显示的地址行。xAL 文档指出，地址列表是保持顺序的文本地址行的自由形式列表。这样，应用只需遍历地址行列表并按顺序追加每一行，即可生成适合在任何区域设置下向用户显示的字符串。图 4-3 和 4-4 显示了在不同区域设置中地理编码的位置示例。请注意世界各地不同地区的地址表示方式。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_84_0.png)

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_84_1.png)

由于返回的 Address 列表在 ListView 中显示，GeocodeActivity 包含一个内部类，用于封装每个返回的 Address 对象。之所以需要这样做，是因为 Address 提供的默认 toString() 方法会返回对象的完整字符串表示。虽然这对开发者调试很有用，但不适合向用户显示。在示例应用中，需要将地址行追加在一起，以生成适合向用户显示的字符串。因此，AddressWrapper.toString() 方法的实现如下：

```
@Override
public String toString()
{
    StringBuilder stringBuilder = new StringBuilder();
    for (int i = 0; i < address.getMaxAddressLineIndex(); i++)
    {
        stringBuilder.append(address.getAddressLine(i));
        if ((i + 1) < address.getMaxAddressLineIndex())
        {
            stringBuilder.append(", ");
        }
    }
    return stringBuilder.toString();
}
```

现在应用拥有一个 Address 实例，其中还包含位置的纬度和经度，因此可以设置近接提醒，以便在设备靠近目标位置时通知用户。

## 设置近接提醒

与 Android 中许多其他使用位置数据的操作一样，应用通过 LocationManager 设置近接提醒。获取 LocationManager 引用的内容已在前面章节中讨论过，因此本章不再赘述详细信息。

在示例应用中，近接提醒在 ProximityAlertActivity 类中设置。ProximityAlertActivity 启动 GeocoderActivity 以生成位置的纬度和经度坐标。这些纬度和经度坐标通过 Intent 返回到 ProximityAlertActivity，以便设置近接提醒。图 4-5 显示了 ProximityAlertActivity 的屏幕。

图 4-5 描绘了 ProximityAlertActivity 在从 GeocoderActivity 接收到地理编码位置信息后的状态。从此处，一旦用户按下“设置近接提醒”按钮，ProximityAlertActivity 即可设置近接提醒。代码随后处理按钮点击并设置近接提醒，如清单 4-2 所示。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_85_0.png)

图 4-5：ProximityAlertActivity 屏幕

## 清单 4-2：添加近接提醒

```
public void onSetProximityAlertClick(View view)
{
    EditText radiusView = (EditText)findViewById(R.id.radiusValue);
    int radius =
        Integer.parseInt(radiusView.getText().toString());

    if (androidProximityTypeRadioButton.isChecked())
    {
        locationManager.addProximityAlert(latitude,
            longitude,
            radius,
            -1,
            pendingIntent);
    }
    else
    {
        Criteria criteria = new Criteria();
        criteria.setAccuracy(Criteria.ACCURACY_COARSE);
        Intent intent = new Intent(this, ProximityAlertService.class);
        intent.putExtra(ProximityAlertService.LATITUDE_INTENT_KEY, latitude);
        intent.putExtra(ProximityAlertService.LONGITUDE_INTENT_KEY, longitude);
        intent.putExtra(ProximityAlertService.RADIUS_INTENT_KEY, (float)radius);
        startService(intent);
    }

    setProximityAlert.setEnabled(false);
    clearProximityAlert.setEnabled(true);
}
```

清单 4-2 中的 else 子句用于设置自定义近接提醒服务，该服务将在本章后面讨论。

在设置近接提醒之前，onSetProximityAlertClick() 首先必须读取用户输入的半径值。之所以需要这样做，是因为要为近接提醒定义目标区域，LocationManager 需要位置的纬度和经度坐标，以及一个用于定义该位置周围半径（以米为单位）的值。读取半径后，会调用 LocationManager.addProximityAlert()。传递给 LocationManager.addProximityAlert() 的参数列于表 4-1 中。

清单 4-2 中的代码为用户指定的位置和半径设置一个永不过期的近接提醒。

要关闭近接提醒，应用提供了一个“清除近接提醒”按钮。之所以需要这样做，是因为创建的近接提醒没有过期时间。ProximityAlertActivity.onClearProximityAlertClick() 是该按钮点击事件的处理程序。该方法通过调用 LocationManager.removeProximityAlert() 来清除近接提醒。该方法的实现如清单 4-3 所示。

| 类型 | 名称 | 说明 |
|---|---|---|
| double | latitude | 纬度坐标。 |
| double | longitude | 经度坐标。 |
| float | radius | 位置周围应触发近接提醒的半径（以米为单位）。 |
| long | expiration | 过期时间限制。经过给定的时间后，近接提醒将不再触发。值为 –1 表示近接提醒没有过期时间。 |
| PendingIntent | intent | 近接提醒触发时要广播的 intent。 |

## 清单 4-3：清除近接提醒

```
public void onClearProximityAlertClick(View view)
{
    if (androidProximityTypeRadioButton.isChecked())
    {
        locationManager.removeProximityAlert(pendingIntent);
    }

    setProximityAlert.setEnabled(true);
    clearProximityAlert.setEnabled(false);
}
```

清单 4-3 中需要注意的是传递给 removeProximityAlert() 的 pendingIntent。它是创建近接提醒时使用的同一个 intent。由于该 intent 需要在类的多个区域中使用，因此它在 onCreate() 方法中创建并存储在成员变量中。清单 4-4 显示了 onCreate() 方法的实现以及用于设置和清除近接提醒的 PendingIntent 的创建。

## 清单 4-4：创建并设置近接提醒所用 PendingIntent 的 onCreate()

```
@Override
protected void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.proximity_alert);

    locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);

    pendingIntent = ProximityPendingIntentFactory.createPendingIntent(this);

    preferences = getPreferences(MODE_PRIVATE);
    androidProximityTypeRadioButton =
    (RadioButton) findViewById(R.id.androidProximityAlert);

    setProximityAlert = (Button) findViewById(R.id.setProximityAlert);
    clearProximityAlert = (Button) findViewById(R.id.clearProximityAlert);
}
```

应用现在已成功添加近接提醒，当设备位于指定位置的半径范围内时将收到通知。为了接收将要广播的注册 intent，应用需要有一个 BroadcastReceiver。

## 响应近接提醒

一旦设置，当检测到设备已进入或离开由位置坐标和半径定义的区域时，近接提醒会广播一个 intent。这意味着，要处理近接提醒，示例应用需要一个配置为接收传递给 LocationManager.addProximityAlert() 的 intent 的广播接收器。示例应用中使用的广播接收器扩展了前面章节中使用的 LocationBroadcastReceiver。同样，LocationBroadcastReceiver 通过确定广播 intent 的原因以及应调用哪个处理程序方法，为该应用省去了一些麻烦。清单 4-5 显示了 LocationBroadcastReceiver.onReceive() 方法的实现，并突出了负责处理代表近接提醒发送的 Intent 的代码。

## 清单 4-5：LocationBroadcastReceiver.onReceive()

```
@Override
public void onReceive(Context context, Intent intent)
{
    Log.d(TAG, "Received Intent");

    if (intent.hasExtra(LocationManager.KEY_LOCATION_CHANGED))
    {
        Log.d(TAG, "* Received KEY_LOCATION_CHANGED*");

        Location location =
        (Location) intent.
        getExtras().
        get(LocationManager.KEY_LOCATION_CHANGED);

        onLocationChanged(context, location);
    }
    else if (intent.hasExtra(LocationManager.KEY_PROVIDER_ENABLED))
    {
        Log.d(TAG, "* Received KEY_PROVIDER_ENABLED*");

        if (intent.
        getExtras().
        getBoolean(LocationManager.KEY_PROVIDER_ENABLED))
        {
        onProviderEnabled(null);
    }
}
```




```java
else
{
    onProviderDisabled(null);
}
else if (intent.hasExtra(LocationManager.KEY_PROXIMITY_ENTERING))
{
    Log.d(TAG, "Received KEY_PROXIMITY_ENTERING");
    if (intent.getBooleanExtra(LocationManager.KEY_PROXIMITY_ENTERING,
            false))
    {
        onEnteringProximity(context);
    }
    else
    {
        onExitingProximity(context);
    }
}
}
```

代码片段 LocationBroadcastReceiver.java

在清单 4-5 中，系统会检查 intent 是否包含 LocationManager.KEY_PROXIMITY_ENTERING 附加项。此附加项指示触发接近提醒的原因。接近提醒可能是因为设备进入目标区域，也可能是因为设备退出目标区域而触发。LocationManager.KEY_PROXIMITY_ENTERING 附加项的布尔值指示设备是进入还是离开定义的区域。

onEnteringProximity() 和 onExitingProximity() 的具体实现可在 ProximityAlertBroadcastReceiver 中找到。在这两种情况下，示例应用仅显示一条通知，以提醒用户已接收到接近提醒。这两个方法均在清单 4-6 中显示。

### 清单 4-6: ProximityAlertBroadcastReceiver

```java
public class ProximityAlertBroadcastReceiver extends LocationBroadcastReceiver
{
    private static final int NOTIFICATION_ID = 9999;

    @Override
    public void onEnteringProximity(Context context)
    {
        displayNotification(context, "Entering Proximity*");
    }

    @Override
    public void onExitingProximity(Context context)
    {
        displayNotification(context, "Exiting Proximity");
    }

    private void displayNotification(Context context, String message)
    {
        String systemService = Context.NOTIFICATION_SERVICE;
        NotificationManager notificationManager =
        (NotificationManager)context.getSystemService(systemService);

        PendingIntent pi =
        PendingIntent.getActivity(context, 0, new Intent(), 0);

        Notification notification =
        new Notification(R.drawable.icon,
        message,
        System.currentTimeMillis());

        notification.setLatestEventInfo(context, "GAST", "Proximity Alert", pi);
        notificationManager.notify(NOTIFICATION_ID, notification);
    }
}
```

当设备进入定义的位置以及退出该位置时，示例应用现在将显示一条通知。

## 接近提醒的局限性

迄今为止，本章已介绍了在 Android 中实现接近提醒的机制。尽管接近提醒可以是 Android 开发者工具箱中的有用工具，但了解使用它们的局限性和副作用非常重要。使用接近提醒可能会对电池寿命产生不利影响，并且可能需要额外的权限。

### 电池寿命

虽然 Android 的默认接近提醒实现可能使用简单，但就电池寿命而言，它也可能代价高昂。请注意，ProximityAlertActivity 和 GeocodeActivity 均不包含对 LocationManager.requestLocationUpdates() 的调用。回顾前几章，LocationManager.requestLocationUpdates() 的参数包括控制位置更新频率和所需位置提供程序的值。请记住，请求频繁的位置更新（尤其是使用 GPS 位置提供程序时）会消耗大量电池电量。默认接近实现不需要调用 LocationManager.requestLocationUpdates() 这一事实意味着，应用无法控制位置更新频率或将要使用的位置提供程序。在内部（至少在编写本书时是这样），Android 为每个设置的接近提醒设置了一个 LocationListener。每个接近提醒都会使用设备上的每个位置提供程序，并调用 LocationManager.requestLocationUpdates()，同时将最小距离和最小时间参数均设置为 1。这意味着，具有长过期时间的接近提醒会消耗大量电池电量，因为设备将频繁接收位置更新并持续使用 GPS 位置提供程序。虽然这对于过期时间短的接近提醒可能是可以接受的，但对于过期时间长的接近提醒则可能会出现问题。

### 权限

请记住，根据第 2 章，应用需要在清单中包含 android.permission.ACCESS_FINE_LOCATION 权限才能使用 GPS 提供程序。由于 Android 的接近提醒实现使用 GPS 提供程序，因此应用需要在其清单中包含此权限。如果不这样做，在调用 LocationManager.addProximityAlert() 方法时会抛出 SecurityException。

虽然这本身并非问题，但它并未为应用开发者提供太多灵活性。就 Android 中的权限而言，经验法则是尽可能限制所需权限的列表。使用默认接近提醒实现时，即使应用只需要粗粒度位置数据，也必须拥有 android.permission.ACCESS_FINE_LOCATION 权限。

## 更高效的接近提醒

由于默认接近提醒功能存在局限性，示例应用提供了用户可选择的替代实现。ProximityAlertActivity 屏幕提供单选按钮，允许用户在默认接近提醒实现和自定义实现（稍后将介绍）之间切换。自定义实现的理念是减少确定设备距离目标位置有多近所需的位置更新次数，并限制 GPS 位置提供程序处于活动状态的时间。通过显式调用 LocationManager.requestLocationUpdates()，应用可以更好地控制使用哪些位置提供程序以及接收位置更新的频率。

### ProximityAlertService

示例应用使用 ProximityAlertService 以比默认 Android 实现更高效的方式通知用户接近提醒。如预期，ProximityAlertService 扩展 Service 类并重写 onCreate() 和 onStart() 方法。如以下代码片段所示，onCreate() 方法非常简单，仅初始化一个 LocationManager 成员变量，该变量将提供对位置服务的访问：

```java
@Override
public void onCreate()
{
    super.onCreate();
    locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);
}
```

代码片段 ProximityAlertService.java



启动后，服务初始化会读取启动服务的 intent 中传递的 extras。在 intent 中，调用者必须为近距离提醒设置纬度、经度和半径。这些值定义近距离提醒的方式与 LocationManager.addProximityAlert() 相同。在示例应用中，这些 extras 在 ProximityAlertActivity.onSetProximityAlertClick() 的 else 子句中设置。

成员数据初始化后，服务会尝试通过为每个激活的位置提供程序调用 LocationManager.getLastLocation() 来确定设备是在目标区域内还是在目标区域外。会比较每个提供程序最后位置的准确度。使用准确度最高的位置来确定设备当前是否在目标区域内。

不应盲目使用 LocationManager.getLastLocation() 方法。虽然该方法是立即获取位置信息的便捷方式，但返回的位置信息是缓存的。如果设备长时间未接收任何位置更新，这可能导致位置数据过时。用户有可能关闭所有位置提供程序，然后移动几英里远后再重新启用提供程序。为应对过时数据的可能性，服务会通过 Location.getTime() 方法检查 LocationManager.getLastLocation() 返回的每个缓存位置的时间。如果位置是在最近三小时内接收到的，在这种情况下使用它可能是安全的。

服务启动后，它会开始尽可能频繁地从网络提供程序接收位置更新。因为服务实现了 LocationListener，所以需要实现 onLocationChanged() 方法。核心业务逻辑位于此。onLocationChanged() 如清单 4-8 所示。

## 清单 4-8: ProximityAlertService.onLocationChanged() 和 ProximityAlertService.getDistance()

```
@Override
public void onLocationChanged(Location location)
{
    float distance = getDistance(location);
    if (distance <= radius && !inProximity)
    {
        inProximity = true;
        Log.d(TAG, "Entering Proximity");
        Intent intent =
            new Intent(ProximityPendingIntentFactory.PROXIMITY_ACTION);
        intent.putExtra(LocationManager.KEY_PROXIMITY_ENTERING, true);
        sendBroadcast(intent);
    }
    else if (distance > radius && inProximity)
    {
        inProximity = false;
        Log.d(TAG, "Exiting Proximity");
        Intent intent =
            new Intent(ProximityPendingIntentFactory.PROXIMITY_ACTION);
        intent.putExtra(LocationManager.KEY_PROXIMITY_ENTERING, true);
        sendBroadcast(intent);
    }
    else
    {
        float distanceFromRadius = Math.abs(distance - radius);
        // Calculate the distance to the edge of the user-defined radius
        // around the target location
        float locationEvaluationDistance =
            (distanceFromRadius - location.getAccuracy()) / 2;

        locationManager.removeUpdates(this);
        float updateDistance = Math.max(1, locationEvaluationDistance);

        String provider;
        if (distanceFromRadius < location.getAccuracy())
        {
            // LocationManager.GPS_PROVIDER.equals(location.getProvider()))
            provider = LocationManager.GPS_PROVIDER;
        }
        else
        {
            provider = LocationManager.NETWORK_PROVIDER;
        }
        locationManager.requestLocationUpdates(provider,
            0,
            updateDistance,
            this);
    }
}

private float getDistance(Location location)
{
    float[] results = new float[1];

    Location.distanceBetween(latitude,
        longitude,
        location.getLatitude(),
        location.getLongitude(),
        results);

    return results[0];
}
```

代码片段 ProximityAlertService.java

该服务通过对默认近距离提醒实现的两项优化，实现了更好的电池续航。首先，它限制了 GPS 的使用。其次，它降低了请求位置更新的频率。

清单 4-7 中 onStartCommand() 方法的最后一行将服务注册为从网络提供程序接收位置更新。目标是尽可能长时间地使用网络提供程序，仅在网络提供程序的准确度无法再提供设备与目标区域之间距离的准确估计时才启用 GPS 提供程序。onLocationChanged() 首先通过调用 getDistance() 计算最新位置与目标位置之间的距离，如以下代码片段所示：

```
private float getDistance(Location location)
{
    float[] results = new float[1];

    Location.distanceBetween(latitude,
            longitude,
            location.getLatitude(),
            location.getLongitude(),
            results);

    return results[0];
}
```

计算距离后，onLocationChanged() 可以将当前距离与提供给服务的半径进行比较，以确定是否应广播 intent 以发出近距离提醒信号。如果不需要广播提醒，该方法会取消当前的位置更新请求，计算新的最小距离，并使用新的最小距离重新注册位置更新。

最小距离计算如下所示：

```
float distanceFromRadius = Math.abs(distance - radius);

// Calculate the distance to the edge of the user-defined radius
// around the target location
float locationEvaluationDistance =
        (distanceFromRadius - location.getAccuracy()) / 2;
```

进行此计算时，该方法首先计算到围绕目标区域的半径的距离。此计算需要绝对值，以支持进入和退出由半径定义的目标区域。计算出到目标区域半径的距离后，新的最小距离可以计算为 ((distanceFromRadius - 位置准确度) / 2。将位置到半径的距离减半（减去准确度后）允许该方法在设备接近目标区域时请求更频繁的位置更新。仅此一点就应该比 Android 中包含的默认近距离提醒实现产生更好的电池续航，因为对于需要跨越大距离的近距离提醒，位置更新频率将大幅降低。

为进一步改善电池续航，该服务还限制了使用 GPS 位置提供程序的时机。在重新注册位置更新之前，服务会将最新点的准确度与到半径的距离进行比较。仅当最新点的准确度大于到目标区域的距离时，才会启用 GPS 提供程序。换句话说，尽管网络提供程序的准确度低于 GPS 提供程序，但如果设备距离目标区域较远，它仍然足够好。

这应该使服务仅在网络提供程序不再足够精确以进行任何额外的近距离判断时才启用 GPS 提供程序。如果最新位置来自 GPS 提供程序，则将继续使用 GPS 提供程序，因为设备可能已足够接近目标位置，值得使用它。

## 摘要

本章讨论了位置 API 中往往比前几章讨论的部分更不受关注的部分。地理编码和近距离提醒功能可以成为开发者 Android 工具箱中宝贵的工具。

地理编码允许用户以对人类来说自然的方式向应用传达位置信息。能够双向转换位置以及纬度和经度坐标信息，为开发者提供了另一种方式，可以在仅使用地图之外与人类传达位置信息。

近距离提醒 API 为 Android 提供了一种快速方式，在设备接近或离开给定位置时通知应用。尽管它可能对电池寿命产生负面影响，但简单的 API 使其在合适的条件下仍然有用。

本章提供的替代近距离提醒实现提供了一个强大（且更复杂）的解决方案，将降低应用的电池寿命成本。




# 第二部分

# 从物理传感器推断信息

- 第5章：物理传感器概述
- 第6章：误差与传感器信号处理
- 第7章：确定设备方向
- 第8章：检测运动
- 第9章：环境感知
- 第10章：Android开放配件

## 物理传感器概述

### 本章内容

- 了解可用传感器及其实际工作原理。
- 解释传感器测量的物理值，并提供关于这些值含义的物理直觉。
- 了解每个传感器的潜在应用及常见用例的代码。

在智能手机问世之前，人们在日常生活中会与一系列功能单一的传感器进行交互。每个传感器通常集成在单个设备中，并且通常为单一目的而设计（烤箱温度传感器、轮胎压力传感器、电视遥控系统等）。智能手机的出现将一系列令人兴奋的传感器交到了用户和开发者手中。此前，传感器很少以如此大的数量存在，或如此接近且持续地靠近用户。单个设备上多种传感器的可用性为设备增加了广泛的用途。

从Android 1.5（API级别3）开始，一组标准传感器及其相关的传感器API已可用。在Android 2.3（API级别9）中，Android开发者工具箱中添加了新的传感器和工具。标准传感器现在包括加速度计、陀螺仪、磁力计（指南针）、光传感器、近距离传感器、相对湿度传感器和压力传感器。API级别9中添加的工具包括获取旋转矩阵、四元数（旋转的另一种表示）和“合成”传感器的方法。这些为开发者提供了丰富的选项，用于物理导航、游戏控制、增强现实以及许多其他用途。

了解传感器API很有用，但仅此不足以开发创新应用。为了避免陷阱和常见误解，开发者必须超越典型的“黑盒”方法，即应用程序对传感器数据进行消化，却很少了解数据代表什么或数据是如何产生的。充分了解传感器的工作原理，可以让你为应用程序的任务选择合适的传感器，这可能很困难，因为存在功能重叠的传感器和配备不同传感器的设备。它还能帮助你更好地使用传感器，让你知道如何正确解释传感器输出。此外，了解传感器的工作原理可以让你在应用程序中识别使用传感器的新方法。

本章的目标是提供对Android传感器工作原理及其产生的数据类型的更深入理解。

本章部分内容摘录自Android开源项目创建并共享的作品，并根据Creative Commons 2.5 Attribution License中描述的条款使用。

### 定义

在深入讨论传感器之前，需要介绍本章中使用的一些术语。

- 微机电系统传感器（MEMS）是微型制造的传感器，通常在硅芯片上使用借鉴计算机芯片制造技术制作。所有Android传感器都使用这些技术制造，但从技术上讲，MEMS传感器一词指的是设计中包含物理移动或振动部分的传感器：压力传感器、加速度计、陀螺仪，以及可能的指南针是真正的MEMS传感器。

通过Sensor类引用的传感器可能有两种类型：原始传感器或合成（或复合或虚拟）传感器。原始传感器提供来自传感器的原始数据，一个原始传感器对应Android设备内的一个实际物理组件。合成传感器在应用程序代码和低级设备组件之间提供抽象层，要么通过合并多个原始传感器的原始数据，要么通过修改原始传感器数据来使其更易于使用。它们可以通过引用两个或三个传感器来报告物理量（例如，通过引用指南针来报告方向，指南针提供南北东西方位，加速度计提供倾斜度）。合成传感器在报告前可能会操纵传感器读数；例如，在将陀螺仪数据与磁力计和加速度计一起使用以获得更好的方向确定之前，先对陀螺仪数据进行积分。无论传感器类型如何，程序员都以相同的方式使用传感器API访问任何类型的传感器。

- 原始传感器：
  - `Sensor.TYPE_LIGHT`
  - `Sensor.TYPE_PROXIMITY`
  - `Sensor.TYPE_PRESSURE`
  - `Sensor.TYPE_TEMPERATURE`（已弃用）
  - `Sensor.TYPE_ACCELEROMETER`
  - `Sensor.TYPE_GYROSCOPE`
  - `Sensor.TYPE_MAGNETIC_FIELD`
  - `Sensor.TYPE_RELATIVE_HUMIDITY`
  - `Sensor.TYPE_AMBIENT_TEMPERATURE`

- 合成传感器：
  - `Sensor.TYPE_ROTATION_VECTOR`
  - `Sensor.TYPE_LINEAR_ACCELERATION`
  - `Sensor.TYPE_GRAVITY`
  - `Sensor.TYPE_ORIENTATION`（已弃用）

合成传感器在不同设备上的实现不一定一致。例如，某些设备可能使用陀螺仪来确定旋转矢量值，而其他设备则不会。硬件或传感器合成实现的差异可能导致某些设备上的合成传感器提供的读数优于其他设备上的合成传感器。尽管存在这些差异，但通常仍然更倾向于使用合成传感器数据而非原始传感器数据。传感器通常设计用于为设备的特定传感器硬件提供良好的结果。

但是，并非所有合成传感器都存在于所有Android版本中。早于2.3的Android版本不支持`Sensor.TYPE_ROTATION_VECTOR`、`Sensor.TYPE_LINEAR_ACCELERATION`或`Sensor.TYPE_GRAVITY`传感器。

- 二进制传感器是仅报告两个值之一的传感器。大多数近距离传感器和一些光传感器是二进制传感器，仅报告近和远两种测量值。

- 连续传感器测量从最小值到最大值之间的任意范围值。

- 动态范围是传感器可以测量的值的范围。例如，光传感器的动态范围可能为1到10,000勒克斯。

- 饱和是指传感器尝试感应大于其最大可测量值的输入时发生的情况。例如，明亮的卤素灯可能会使Android设备的光传感器饱和。在这种情况下，传感器仅报告最大值。当刺激移除后，信号返回接近零的值（传感器噪声防止恒定零值）。

- 在许多其他情况下，分辨率是指实际物理值之间最小可检测的差异。这种可检测差异受噪声限制。但是，在Android中，分辨率（由`Sensor.getResolution()`报告）是指传感器可能报告的可能数字之间的最小差异，即使噪声更大。例如，最大量程为39.24 m/s²的8位加速度计将报告分辨率为39.24 / 2^8 = 0.15328125 m/s²。

- 采样频率是测量之间时间的倒数，以赫兹为单位（相当于1/s，其中s为秒单位）。在Android中，传感器的最高可能采样频率使用公共方法`Sensor.getMinDelay()`进行测量，该方法以微秒为单位测量两次测量之间的最短时间。报告最短延迟是因为设备不一定会以物理上可能的最快速度进行测量，但这个最短延迟代表了传感器可能的最大采样频率。最短延迟也可能因不同的硬件传感器实现而异，因此可能因设备而异。





在介绍了一些基本的传感器概念和定义之后，本章将重点转向 Android 支持的不同传感器。

## Android 传感器 API

Android 传感器 API 由用于请求和处理设备硬件传感器信息的类组成。本节概述了 Android 传感器 API 中的类，并通过以代码形式提供的示例说明如何使用这些类。

API 的入口点是 SensorManager 类，它允许应用请求传感器信息并注册以接收传感器数据。注册后，传感器数据值会以 SensorEvent 的形式发送到 SensorEventListener，SensorEvent 包含来自给定传感器的信息。

## 传感器管理器

传感器管理器是 Android 系统服务，可让应用访问硬件传感器。与其他系统服务一样，它允许应用注册和注销与传感器相关的事件。注册后，应用将从硬件接收传感器数据。

除了允许应用注册传感器数据外，传感器管理器还提供处理传感器数据的方法。SensorManager.getOrientation() 就是这种方法的示例，它使用传感器数据生成设备方向信息。

## 传感器

传感器类是设备上硬件传感器的 Android 表示。此类公开有关传感器的信息，例如：

- 最大范围
- 最小延迟
- 名称
- 功耗
- 分辨率
- 类型
- 厂商
- 版本

传感器管理器提供两种方法来访问 Sensor 对象：getSensorList() 和 getDefaultSensor()。getSensorList() 方法检索给定类型的所有传感器，而 getDefaultSensor() 返回指定类型的默认传感器。getDefaultSensor() 返回的传感器可能是原始传感器，也可能是操纵原始传感器数据的合成传感器。

应用检查这些方法的输出非常重要，因为设备可能支持也可能不支持应用需要的特定传感器。以下代码示例是使用 getSensorList() 检查加速度计的一种通常可靠的方法。检查其他传感器遵循类似的模式。

```java
public static boolean isAccelerometerSupported(Context context)
{
    SensorManager sm =
        (SensorManager) context
        .getSystemService(Context.SENSOR_SERVICE);
    List<Sensor> sensors = sm.getSensorList(Sensor.TYPE_ACCELEROMETER);
    return sensors.size() > 0;
}
```

## 传感器速率

当你注册监听器时，需要为监听器指定延迟或测量速率。预定义的速率如下：

- SENSOR_DELAY_FASTEST
- SENSOR_DELAY_GAME
- SENSOR_DELAY_UI（适用于常规用户界面功能，例如旋转屏幕方向。）
- SENSOR_DELAY_NORMAL（默认值。）

在 Android 4.0.3 中，这些值被硬编码为 0、20、67 和 200 毫秒。你也可以通过向注册传递一个不是上述常量之一的传感器速率值来指定以微秒为单位的自定义延迟。但是，这些速率仅旨在作为系统的提示，因为事件可能会比指定的延迟更快或更慢地接收。如果硬件和垃圾回收能够跟上，通常会更快地接收事件。

设备配置也可能影响事件触发的速率。例如，运行 Android 2.3 且传感器速率为 SENSOR_DELAY_GAME 的 Nexus S 上的加速度计，在设备方向快速变化时可能会快速触发，在设备方向缓慢变化时则会缓慢触发。但是，运行相同 Android 版本（2.3）且使用相同传感器速率（SENSOR_DELAY_GAME）的 Droid 2 上的加速度计会以大约恒定的速率生成传感器事件。在许多情况下，不同设备之间触发时间的这种不一致性实际上对开发人员有利。传感器事件的时机针对特定设备进行了优化，并根据不同类别的应用程序所需的频率返回传感器数据（如传感器速率常量的名称所暗示的那样），而不会造成不必要的滞后。这使得传感器轮询过程可以与设备无关且具有未来兼容性，即使发布更新、更好的传感器硬件也是如此。

由于数据值不一定在时间上均匀分布，因此 SensorEvent.timestamp 字段非常重要，它允许你以纳秒为单位访问与数据（存储在 SensorEvent.values 字段中）关联的时间戳。

要查找两个事件之间允许的最小延迟（以微秒为单位），请使用 Sensor.getMinDelay() 方法。如果该传感器仅在其测量的数据发生变化时才返回值（例如，对于二进制近距离传感器），则该方法返回零。

## 传感器范围和分辨率

传感器类最有用的方法可能是 Sensor.getMaximumRange() 和 Sensor.getResolution()，这两个方法都不接受参数并返回一个浮点数。

getMaximumRange() 返回传感器可以测量的最大范围，单位为传感器报告的常规单位。例如，STMicroelectronics 的 K3DM3D 三轴加速度计测得的 19.6133 m/s²（相当于 2 g，其中 g 是加速度单位）的值，意味着传感器可以测量 +2g 到 -2g 的加速度。如果传感器受到的信号大于此处报告的最大范围，它将简单地饱和并报告此最大范围值。

二进制传感器（例如仅报告近或远测量值的二进制近距离传感器）应在远状态下报告其最大范围值，在近状态下报告较小的值（此值通常恰好是 0.0 或某个小数，例如 2E-6）。虽然在大多数情况下这是正确的，但 getMaximumRange() 的值并不总是在二进制近距离传感器上作为远测量值报告。例如，OSRAM SFH7743 近距离传感器（在 Motorola Droid 2 中）的最大范围为 6 厘米，但报告的“远”值为 23.8 x 107 厘米！为了捕捉这种情况，通常应用可以将接近零的任何值视为近测量值（接近零可能是某个小于 getMaximumRange() 约 1/100 的数），并将等于或大于 getMaximumRange() 的任何值视为远测量值。

getResolution() 报告传感器的分辨率，单位为传感器报告的常规单位。

如前所述，分辨率有时用于描述两个信号之间的最小可检测差异，这种描述考虑了系统中的噪声。但是，这里的分辨率是一个与传感器噪声无关的数字分辨率数值。Android 传感器输出数字信号，例如，8 位（256 个可能值）、10 位（1024 个可能值）和 12 位（4096 个可能值）加速度计很常见。最大范围除以可能值的数量即可得出此处报告的分辨率。

还有其他方法可用于访问传感器的通用类型、传感器的名称字符串、厂商和版本，以及其处于活动状态时消耗的功率。这些数据对开发人员通常不太有用，因此此处不予介绍。

在继续之前，重要的是要明白，更多数据并不总是更好的数据。一般来说，应用应仅按必要的速度收集数据，并且仅按必要的频率让数据影响显示（如果适用）。这听起来可能显而易见，但考虑这一点可以显著帮助或损害应用。有些传感器产生数据的速度快于 GUI 显示数据的速度。如果应用在每个事件上都更新 GUI，应用的响应能力将受到影响，并且应用可能会崩溃。

例如，如果应用仅需要在每 500 毫秒或更长时间间隔接收到的事件上更新其 UI（无论实际何时接收传感器事件），则可以使用以下方法。请记住，应用也可以如“传感器速率”部分中所述指定传感器速率。但是，指定的数字仅是系统的指导方针，应用无法保证以该速率接收事件。

```java
public void onSensorChanged(SensorEvent event)
{
    if (event.sensor.getType() == Sensor.TYPE_ACCELEROMETER)
    {
        long actualTime = System.currentTimeMillis();
```



```
if (actualTime - lastUpdate > 500)
{
    lastUpdate = actualTime;
    // update values for app
}
}
```

## SensorEventListener

SensorEventListener 是一个接口，它提供回调以提醒应用有关传感器相关事件。为了感知这些事件，应用会向 SensorManager 注册一个实现 SensorEventListener 的具体类。

## SensorEvent

SensorEvent 是一种数据结构，包含当硬件传感器有信息需要报告时传递给应用的信息。SensorEvent 对象由传感器系统服务传递给 SensorEventListener 上的回调方法。然后，监听器以应用特定的方式处理 SensorEvent 对象中的数据。接下来将描述 SensorEvent 的数据成员。

- SensorEvent.accuracy：每个传感器将其精度报告为四个级别之一。在这里，精度是指报告值的可靠性或“可信度”，而不一定是每个值实际与物理值的接近程度。

  - SensorEvent 对于 SensorEvent.accuracy 可以具有以下值：

    - SensorManager.SENSOR_STATUS_ACCURACY_HIGH
    - SensorManager.SENSOR_STATUS_ACCURACY_MEDIUM
    - SensorManager.SENSOR_STATUS_ACCURACY_LOW
    - SensorManager.SENSOR_STATUS_UNRELIABLE

精度不可靠并不意味着传感器已损坏。例如，如果磁力计需要校准，它会报告不可靠状态，并且精度级别会相对频繁地变化。

如果传感器是二进制传感器，因此无法给出绝对测量值，它会报告 SensorManager.SENSOR_STATUS_UNRELIABLE。例如，二进制近接传感器可能分别报告约 0.0 厘米和 5.0 厘米的近距离和远距离测量值，但这些值可能不符合现实，因为最近的物体可能距离有一段距离，而不仅仅是这两个值。相反，近距离或远距离测量值仅表示已达到近接阈值。因此，二进制传感器始终报告不可靠的精度。

- SensorEvent.sensor：生成 SensorEvent 的 Sensor 类的实例。

- SensorEvent.timestamp：SensorEvent 发生的时间（以毫秒为单位）。

- SensorEvent.values：表示传感器数据的值数组。数组的大小和数组值的含义取决于生成数据的传感器类型。

## 传感器列表

要使用前面各节中描述的 Sensor API，应用需要注册一个 `SensorEventListener` 以接收传感器数据，根据传感器类型从 `SensorEvent` 提取数据，并确保应用在适当的时间注销。每种类型的传感器都需要类似的代码。本节通过解释一个名为 Sensor List 的应用来描述您需要的样板代码。Sensor List 收集并显示其从所有可用传感器获得的数据。除了突出显示如何操作传感器 API 之外，它也是探索传感器产生的数据以及不同延迟率影响的绝佳方式。

`SensorListActivity` 使用两个屏幕与用户交互，下图展示了这些屏幕。图 5-2 所示的屏幕向用户展示设备上的传感器列表。单击某个传感器后，图 5-3 所示的屏幕会显示所选传感器的详细信息。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_107_0.png)

图 5-1：显示设备上的传感器列表

图 5-2：显示所选传感器详细信息的屏幕截图

## 清单文件

实现示例应用的第一步是在清单文件中声明使用特定传感器的意图。这是通过 `<uses-feature>` 声明完成的，并且可以包含可选的 `android:required` 属性，以指示应用是希望拥有该功能还是没有该功能就无法运行。此声明的目的是向任何外部实体告知应用将使用的传感器。这仅供参考；操作系统在安装应用之前不会检查功能，但 Google Play 等其他服务会检查应用的 `<uses-feature>` 声明，因此最好声明应用将使用的所有传感器。（Google Play 不会显示与用户设备不兼容的应用）。每个传感器必须在单独的标签中指定。示例应用的 AndroidManifest.xml 片段如下：

```
<uses-feature android:name="android.hardware.sensor.accelerometer"
 android:required="true" />
<uses-feature android:name="android.hardware.sensor.compass"
 android:required="false" />
```

android:required 属性的默认值为 true，表示没有它应用无法运行。false 值表示如果可用，应用倾向于使用该功能，但设计为在没有该功能的情况下也能运行。

以下是适用于 Android 传感器的 android:name 属性的一些可能参数：

- android.hardware.sensor.accelerometer
- android.hardware.sensor.barometer
- android.hardware.sensor.compass
- android.hardware.sensor.gyroscope
- android.hardware.sensor.light
- android.hardware.sensor.proximity

如果应用需要合成传感器 GRAVITY 或 LINEAR_ACCELERATION，则应用还应将 android.hardware.sensor.accelerometer 设为必需。如果应用需要合成传感器 ROTATION_VECTOR，则还应将加速度计和罗盘设为必需，并将陀螺仪设为可选，因为陀螺仪有时但并非总是用于计算此项。（如果可用，应使用陀螺仪，但仅其存在并不要求将其实现在旋转矢量传感器中。）

## SensorListActivity

SensorListActivity 允许用户选择要检查的传感器，然后以交互方式显示其生成的数据。要实现此功能，SensorListActivity 使用两个 Fragment。它使用 SensorSelectorFragment 允许用户从列表中选择传感器，并使用 SensorDisplayFragment 显示所选传感器的数据值。

SensorListActivity 类的实现很简短。代码创建 Fragment，然后将它们连接在一起，以便当用户选择传感器时，SensorSelectorFragment 可以显示 SensorDisplayFragment。清单 5-1 显示了 SensorListActivity 的代码。

### 清单 5-1：设置用于选择传感器和查看其数据的 Fragment

```
public class SensorListActivity extends FragmentActivity
{
 @Override
 protected void onCreate(Bundle savedInstanceState)
 {
 super.onCreate(savedInstanceState);
 setContentView(R.layout.sensor_main);

// wire up the fragments so selector
// can call display
SensorDisplayFragment sensorDisplay =
    (SensorDisplayFragment) getSupportFragmentManager()
    .findFragmentById(R.id.frag_sensor_view);
SensorSelectorFragment sensorSelector =
    (SensorSelectorFragment) getSupportFragmentManager()
    .findFragmentById(R.id.frag_sensor_select);
sensorSelector.setSensorDisplay(sensorDisplay);
}
```

代码片段 SensorListActivity.java

## SensorSelectorFragment

启动时，SensorSelectorFragment 向用户显示传感器列表。要构建此列表，它会在 setSensorDisplay() 方法中从 SensorManager 获取所有可用传感器。setSensorDisplay() 还会创建一个 SensorListAdapter 以显示传感器名称并注册一个 OnClickListener。当用户单击时，OnClickListener 会调用 showSensorFragment() 以正确显示 SensorDisplayFragment。SensorSelectorFragment 的实现如清单 5-2 所示。

### 清单 5-2：允许用户选择要检查的传感器

```
public class SensorSelectorFragment extends ListFragment
{
    private static final String TAG = "SensorSelectorFragment";

    private SensorDisplayFragment sensorDisplay;

    /*
     * connect with a display fragment to call later when user clicks a sensor
     * name, also setup the ListAdapter to show all the Sensors
     */
    public void setSensorDisplay(SensorDisplayFragment sensorDisplay)
    {
        this.sensorDisplay = sensorDisplay;

        SensorManager sensorManager =
            (SensorManager) getActivity().getSystemService(
                Activity.SENSOR_SERVICE);

        List<Sensor> sensors = sensorManager.getSensorList(Sensor.TYPE_ALL);
        this.setListAdapter(new SensorListAdapter(getActivity(),
            android.R.layout.simple_list_item_1,
            sensors));
    }
```





## 清单 5-2（续）

```java
/**
 * hide the list of sensors and show the sensor display fragment
 * add these changes to the backstack
 */
private void showSensorFragment(Sensor sensor) {
    sensorDisplay.displaySensor(sensor);
    FragmentTransaction ft =
            getActivity().getSupportFragmentManager().beginTransaction();
    ft.hide(this);
    ft.show(sensorDisplay);
    ft.addToBackStack("Showing sensor: " + sensor.getName());
    ft.commit();
}

/**
 * list view adapter to show sensor names and respond to clicks.
 */
private class SensorListAdapter extends ArrayAdapter<Sensor> {
    public SensorListAdapter(Context context, int textViewResourceId,
            List<Sensor> sensors) {
        super(context, textViewResourceId, sensors);
    }

    /**
     * create a text view containing the sensor name
     */
    @Override
    public View getView(final int position, View convertView,
            ViewGroup parent) {
        final Sensor selectedSensor = getItem(position);
        if (convertView == null) {
            convertView =
                    LayoutInflater.from(getContext()).inflate(
                            android.R.layout.simple_list_item_1, null);
        }

        ((TextView) convertView).setText(selectedSensor.getName());

        convertView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (BuildConfig.DEBUG) {
                    Log.d(TAG,
                            "display sensor! " + selectedSensor.getName());
                }
                showSensorFragment(selectedSensor);
            }
        });
        return convertView;
    }
}
```

代码片段 SensorSelectFragment.java

## SensorDisplayFragment

SensorDisplayFragment 接收所选传感器，开始监听数据，并显示其接收到的数据。onCreateView() 方法完成大部分初始化工作，例如获取 SensorManager 的引用。onCreateView() 完成后，SensorDisplayFragment 即可准备就绪，供 SensorSelectorFragment 使用用户所选的传感器调用 displaySensor()。

要接收传感器数据，SensorDisplayFragment 向 SensorManager 注册 SensorEventListener。由于 SensorDisplayFragment 实现了 SensorEventListener，它可以自行注册以接收传感器事件。为了实现 SensorEventListener，SensorDisplayFragment 为 onAccuracyChanged() 和 onSensorChanged() 提供了具体实现。每当传感器报告新数据或其精度发生变化时，这两个方法都会更新显示。

由于 SensorDisplayFragment 仅在显示时才应接收更新，因此它会在 displaySensor() 中向 SensorManager 注册自身，并在不再显示时注销自身。当 SensorSelectorFragment 隐藏它，或 Android 暂停 SensorListActivity 时，SensorDisplayFragment 将不再显示。由于隐藏片段不会触发对 onPause() 的调用，因此对 SensorManager.unregisterListener() 的调用必须同时在 onPause()（用于处理任何暂停，例如用户按下主页按钮时）和 onHiddenChanged()（用于处理被隐藏的情况）中进行。某些应用可能需要在部分内容从隐藏或暂停状态返回时重新开始监听传感器。为此，应用可能希望通过在 onResume() 方法中（以及可能在 onHiddenChanged() 中）重新注册 SensorEventListener 来重新启动感应。

重要的是，请记住在传感器监听器不使用时随时注销它们。不这样做会耗尽电池并占用系统资源（包括垃圾回收器）。当另一个 Activity 进入前台或屏幕关闭时，Android 不会自行处理此事——合理控制监听器取决于应用开发者。但是，如果 Android 终止了应用，它也会注销监听器。

注册后，SensorManager 会定期以 SensorEvent 的形式将数据传递给 onSensorChanged() 方法。SensorDisplayFragment 中 onSensorChanged() 方法的实现会使用 SensorEvent 中的数据更新显示。由于 SensorEvent.values 数组包含基于生成该数据的传感器的不同数据，onSensorChanged() 必须首先确定数据的来源传感器。确定来源后，它会通过设置相应 TextView 的值和标签来显示传感器数据。

清单 5-3 展示了 SensorDisplayFragment 的完整实现。

## 清单 5-3：为特定传感器收集并显示数据。

```java
public class SensorDisplayFragment extends Fragment implements SensorEventListener
{
    private static final String TAG = "SensorDisplayFragment";
    private static final String THETA = "\u03B8";
    private static final String ACCELERATION_UNITS = "m/s²";

    private SensorManager sensorManager;
    private Sensor sensor;
    private TextView name;
    private TextView type;
    private TextView maxRange;
    private TextView minDelay;
    private TextView power;
    private TextView resolution;
    private TextView vendor;
    private TextView maximum;
    private TextView minimum;
    private TextView version;
    private TextView accuracy;
    private TextView timestampLabel;
    private TextView timestamp;
    private TextView timestampUnits;
    private TextView dataLabel;
    private TextView dataUnits;
    private TextView xAxis;
    private TextView xAxisLabel;
    private TextView yAxis;
    private TextView yAxisLabel;
    private TextView zAxis;
    private TextView zAxisLabel;
    private TextView singleValue;
    private TextView cosLabel;
    private TextView cos;

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
        Bundle savedInstanceState)
    {
        View layout = inflater.inflate(R.layout.sensor_view, null);

        sensorManager =
            (SensorManager) getActivity().getSystemService(Context.SENSOR_SERVICE);

        name = (TextView) layout.findViewById(R.id.name);
        type = (TextView) layout.findViewById(R.id.type);
        maxRange = (TextView) layout.findViewById(R.id.maxRange);
        minDelay = (TextView) layout.findViewById(R.id.minDelay);
        power = (TextView) layout.findViewById(R.id.power);
        resolution = (TextView) layout.findViewById(R.id.resolution);
        vendor = (TextView) layout.findViewById(R.id.vendor);
        version = (TextView) layout.findViewById(R.id.version);
        accuracy = (TextView) layout.findViewById(R.id.accuracy);
        timestampLabel = (TextView) layout.findViewById(R.id.timestampLabel);
        timestamp = (TextView) layout.findViewById(R.id.timestamp);
        timestampUnits = (TextView) layout.findViewById(R.id.timestampUnits);
        dataLabel = (TextView) layout.findViewById(R.id.dataLabel);
        dataUnits = (TextView) layout.findViewById(R.id.dataUnits);
        xAxis = (TextView) layout.findViewById(R.id.xAxis);
        xAxisLabel = (TextView) layout.findViewById(R.id.xAxisLabel);
        yAxis = (TextView) layout.findViewById(R.id.yAxis);
        yAxisLabel = (TextView) layout.findViewById(R.id.yAxisLabel);
        zAxis = (TextView) layout.findViewById(R.id.zAxis);
        zAxisLabel = (TextView) layout.findViewById(R.id.zAxisLabel);
        singleValue = (TextView) layout.findViewById(R.id.singleValue);
        cosLabel = (TextView) layout.findViewById(R.id.cosLabel);
        cos = (TextView) layout.findViewById(R.id.cos);

        layout.findViewById(R.id.delayFastest).setOnClickListener(new OnClickListener(){
            @Override
            public void onClick(View v)
            {
                sensorManager.unregisterListener(SensorDisplayFragment.this);
                sensorManager.registerListener(SensorDisplayFragment.this,
                        sensor,
                        SensorManager.SENSOR_DELAY_FASTEST);
            }
        });

        layout.findViewById(R.id.delayGame).setOnClickListener(new OnClickListener(){
            @Override
            public void onClick(View v)
            {
                sensorManager.unregisterListener(SensorDisplayFragment.this);
                sensorManager.registerListener(SensorDisplayFragment.this,
                        sensor,
                        SensorManager.SENSOR_DELAY_GAME);
            }
        });

        layout.findViewById(R.id.delayNormal).setOnClickListener(new OnClickListener(){
            @Override
            public void onClick(View v)
            {
                sensorManager.unregisterListener(SensorDisplayFragment.this);
                sensorManager.registerListener(SensorDisplayFragment.this,
                        sensor,
                        SensorManager.SENSOR_DELAY_NORMAL);
            }
        });
    }
}
```





```
));
})
```

```
layout.findViewById(R.id.delayQI).setOnClickListener(new OnClickListener()
{
    @Override
    public void onClick(View v)
    {
        sensorManager.unregisterListener(SensorDisplayFragment.this);
        sensorManager.registerListener(SensorDisplayFragment.this,
            sensor,
            SensorManager.SENSOR_DELAY_UI);
    }
});
return layout;
}
```

```
public void displaySensor(Sensor sensor)
{
    if (BuildConfig.DEBUG)
    {
        Log.d(TAG, "display the sensor");
    }

    this.sensor = sensor;

    name.setText(String.valueOf(sensor.getName()));
    type.setText(String.valueOf(sensor.getType()));
    maxRange.setText(String.valueOf(sensor.getMaximumRange()));
    minDelay.setText(String.valueOf(sensor.getMinDelay()));
    power.setText(String.valueOf(sensor.getPower()));
    resolution.setText(String.valueOf(sensor.getResolution()));
    vendor.setText(String.valueOf(sensor.getVendor()));
    version.setText(String.valueOf(sensor.getVersion()));

    sensorManager.registerListener(this,
        sensor,
        SensorManager.SENSOR_DELAY_NORMAL);
}
```

## 清单 5-3（续）

```
@Override
public void onAccuracyChanged(Sensor sensor, int accuracy)
{
    switch(accuracy)
    {
        case SensorManager.SENSOR_STATUS_ACCURACY_HIGH:
            this.accuracy.setText("SENSOR_STATUS_ACCURACY_HIGH");
            break;
        case SensorManager.SENSOR_STATUS_ACCURACY_MEDIUM:
            this.accuracy.setText("SENSOR_STATUS_ACCURACY_MEDIUM");
            break;
        case SensorManager.SENSOR_STATUS_ACCURACY_LOW:
            this.accuracy.setText("SENSOR_STATUS_ACCURACY_LOW");
            break;
        case SensorManager.SENSOR_STATUS_UNRELIABLE:
            this.accuracy.setText("SENSOR_STATUS_UNRELIABLE");
            break;
    }
}
```

```
@Override
public void onSensorChanged(SensorEvent event) {
    onAccuracyChanged(event.sensor, event.accuracy);

    timestampLabel.setVisibility(View.VISIBLE);
    timestamp.setVisibility(View.VISIBLE);
    timestamp.setText(String.valueOf(event.timestamp));
    timestampUnits.setVisibility(View.VISIBLE);

    switch (event.sensor.getType()) {
    case Sensor.TYPE_ACCELEROMETER:
        showEventData("Acceleration - gravity on axis",
            ACCELERATION_UNITS,
            event.values[0],
            event.values[1],
            event.values[2]);
        break;

    case Sensor.TYPE_MAGNETIC_FIELD:
        showEventData("Ambient Magnetic Field",
            "uT",
            event.values[0],
            event.values[1],
            event.values[2]);
        break;

    case Sensor.TYPE_GYROSCOPE:
        showEventData("Angular speed around axis",
            "radians/sec",
            event.values[0],
            event.values[1],
            event.values[2]);
        break;

    case Sensor.TYPE_LIGHT:
        showEventData("Ambient light",
            "lux",
            event.values[0]);
        break;

    case Sensor.TYPE_PRESSURE:
        showEventData("Atmospheric pressure",
            "hPa",
            event.values[0]);
        break;

    case Sensor.TYPE_PROXIMITY:
        showEventData("Distance",
            "cm",
            event.values[0]);
        break;
    case Sensor.TYPE_GRAVITY:
        showEventData("Gravity",
            ACCELERATION_UNITS,
            event.values[0],
            event.values[1],
            event.values[2]);
        break;
    case Sensor.TYPE_LINEAR_ACCELERATION:
        showEventData("Acceleration (not including gravity)",
            ACCELERATION_UNITS,
            event.values[0],
            event.values[1],
            event.values[2]);
        break;
    case Sensor.TYPE_ROTATION_VECTOR:
        showEventData("Rotation Vector",
            null,
            event.values[0],
            event.values[1],
            event.values[2]);
        xAxisLabel.setText("x' sin(" + THETA + " / 2)");
        yAxisLabel.setText("y' sin(" + THETA + " / 2)");
        zAxisLabel.setText("z' sin(" + THETA + " / 2)");
        if (event.values.length == 4)
        {
            cosLabel.setVisibility(View.VISIBLE);
            cos.setVisibility(View.VISIBLE);
            cos.setText(String.valueOf(event.values[3]));
        }
        break;
    case Sensor.TYPE_ORIENTATION:
        showEventData("Angle",
            "Degrees",
            event.values[0],
            event.values[1],
            event.values[2]);
        xAxisLabel.setText(R.string.azimuthLabel);
        yAxisLabel.setText(R.string.pitchLabel);
        zAxisLabel.setText(R.string.rollLabel);
        break;
    case Sensor.TYPE_RELATIVE_HUMIDITY:
        showEventData("Relative ambient air humidity",
            "%",
            event.values[0]);
        break;
    case Sensor.TYPE_AMBIENT_TEMPERATURE:
        showEventData("Ambient temperature",
            "degree Celsius",
            event.values[0]);
        break;
    }
}
```

```
private void showEventData(String label, String units, float x, float y, float z)
{
    dataLabel.setVisibility(View.VISIBLE);
    dataLabel.setText(label);

    if (units == null)
    {
        dataUnits.setVisibility(View.GONE);
    }
    else
    {
        dataUnits.setVisibility(View.VISIBLE);
        dataUnits.setText("(" + units + ")");
    }

    singleValue.setVisibility(View.GONE);

    xAxisLabel.setVisibility(View.VISIBLE);
    xAxisLabel.setText(R.string.xAxisLabel);
    xAxis.setVisibility(View.VISIBLE);
    xAxis.setText(String.valueOf(x));

    yAxisLabel.setVisibility(View.VISIBLE);
    yAxisLabel.setText(R.string.yAxisLabel);
    yAxis.setVisibility(View.VISIBLE);
    yAxis.setText(String.valueOf(y));

    zAxisLabel.setVisibility(View.VISIBLE);
    zAxisLabel.setText(R.string.zAxisLabel);
    zAxis.setVisibility(View.VISIBLE);
    zAxis.setText(String.valueOf(z));
}

private void showEventData(String label, String units, float value)
{
    dataLabel.setVisibility(View.VISIBLE);
    dataLabel.setText(label);

    dataUnits.setVisibility(View.VISIBLE);
    dataUnits.setText("(" + units + ")");

    singleValue.setVisibility(View.VISIBLE);
    singleValue.setText(String.valueOf(value));
    xAxisLabel.setVisibility(View.GONE);
    xAxis.setVisibility(View.GONE);
    yAxisLabel.setVisibility(View.GONE);
    yAxis.setVisibility(View.GONE);
    zAxisLabel.setVisibility(View.GONE);
    zAxis.setVisibility(View.GONE);
}
```

```
@Override
public void onHiddenChanged(boolean hidden)
{
    super.onHiddenChanged(hidden);
    if (hidden)
    {
        if (BuildConfig.DEBUG)
        {
            Log.d(TAG, "Unregistering listener");
        }
        sensorManager.unregisterListener(this);
    }
}
```

```
@Override
public void onPause()
{
    super.onPause();
    if (BuildConfig.DEBUG)
    {
        Log.d(TAG, "onPause");
        Log.d(TAG, "Unregistering listener");
    }
    sensorManager.unregisterListener(this);
}
```

代码片段 SensorDisplayFragment.java

至此，本章已讨论了 Android 中的 Sensor API。本章剩余部分将专门讨论实际传感器及其提供的数据。

## 试一试

选择“传感器列表”按钮以运行 SensorListActivity 并观察实时传感器值。

## 感知环境

本节介绍可用于感知设备当前所在物理环境属性的传感器。下一节将描述如何在环境中感知设备的运动和方向。

## Sensor.TYPE_LIGHT

光传感器通常可见于设备正面，位于玻璃黑色着色下的一个小开口处。它本质上是一个光二极管，其工作物理原理与 LED（发光二极管）相同，但方向相反。它不是在施加电压时产生光，而是在光照射到它时产生电压。

光传感器以 lux 报告其值，典型动态范围在 1 到 30,000 lux 之间。光传感器的分辨率也为 1 lux。0.25 lux 的值类似于满月的间接亮度；足以看清事物，但没有闪光灯的基本相机无法捕捉足够的光线来拍照。阴天为 10,000 lux，全日光（间接阳光）约为 20,000 lux，直射阳光约为 110,000 lux。这些值跨度很大，无法用诸如“阴天”这样的定性人为度量来准确表示（其亮度可能因云层厚度、太阳在天空中的高度等因素而异）。然而，这些数字确实代表了可以预期的值。以下是光传感器的常量值（单位为 lux）：

- SensorManager.LIGHT_NO_MOON: 0.001
- SensorManager.LIGHT_FULLMOON: 0.25
- SensorManager.LIGHT_CLOUDY: 100
- SensorManager.LIGHT_SUNRISE: 400
- SensorManager.LIGHT_OVERCAST: 10000
- SensorManager.LIGHT_SHADE: 20000
- SensorManager.LIGHT_SUNLIGHT: 110000
- SensorManager.LIGHT_SUNLIGHT_MAX: 120000

光传感器主要用于根据环境光调整屏幕亮度。由于屏幕亮度由操作系统和 Android 设置管理，开发者通常不需要直接访问此功能。





一些早期设备没有近距离传感器，因此一些开发者编写了程序，利用光传感器作为近距离传感器，在通话期间锁定并熄灭屏幕。

## Sensor.TYPE_PROXIMITY

近距离传感器通常只在强光下才能在设备表面看到。它通常看起来像玻璃变黑部分下方的一个黑色小孔，通常位于智能手机正面顶部。它由一个靠近光电探测器的弱红外 LED（发光二极管）组成。当某物（例如打电话的人的耳朵）靠近传感器时，光电探测器会检测到反射的红外光。

LED 不会持续发光，而是以脉冲方式开关。光电探测器会锁定这种闪烁频率，以使传感器对任何不以该精确频率变化的光线不敏感。例如，传感器不在乎你是从明亮房间进入黑暗房间，因为明暗只是背景光照水平，不会被锁定的光电探测器系统识别出来。光电探测器寻找的是以 LED 精确频率闪烁的光线。闪烁频率不可控，因为近距离探测器通常是第三方硬件，它内部测量光电探测器的信号，决定近距离状态，并仅向应用提供近或远状态。

一些近距离传感器以厘米为单位报告到物体的距离。另一些传感器并非设计用于测量到物体的 *距离*，而是仅检测物体在某个阈值距离以内的存在或不存在（这是当今许多智能手机中近距离传感器的情况）。二进制传感器的典型动态范围（由 `getMaximumRange()` 方法报告）约为 5 cm；然而，更有价值的数字是近似阈值距离，通常约为 2–4 cm。

由于近距离探测器设计用于检测反射，实际报告的距离取决于物体的反射率。对于仅报告物体存在或不存在的传感器，LED 的亮度、探测器的灵敏度和物体的反射率组合在一起，可提供约 2–3 cm 的范围。对于该范围之外的测量，传感器应报告其最大值（该数字可以使用 `getMaximumRange()` 方法与最大范围进行比较）。对于该范围内的测量，传感器将报告如前所述的较小数值。

仅具有二进制输出的近距离传感器是基于中断的，不采用轮询方式。使用这类传感器的应用在发生近距离状态转换（从近到远或从远到近）时，会收到 `onSensorChanged()` 回调。

近距离传感器的主要应用是在通话期间检测用户的耳朵，以便关闭或锁定屏幕。

为了防止物体正好位于距离阈值时传感器状态在近远之间快速切换，传感器从远态切换到近态的阈值通常设计得比从近态切换到远态的阈值更靠近设备。

典型的近距离传感器 LED 工作波长约为 900 纳米（nm），这比人类能看到的波长（通常为 750 nm）更长，但比许多遥控器（约 1000 nm）更短，并且可以穿透玻璃上的黑色着色。

有人报告说，非常明亮的光线可能会使探测器饱和，并诱骗传感器给出错误读数。不过，除非你特意寻找，否则这通常不是问题。如果发现这是一个问题，可以通过调用独立的光传感器进行二次读数来规避，前提是该光传感器未饱和。

## Sensor.TYPE_PRESSURE

该常量指 MEMS 气压计，用于测量气压。其主要用途是在设备无法获取 GPS 定位的地方（例如建筑物内部）确定海拔高度。该传感器目前仅在少数设备上可用。

> 关于该传感器是测量手指在屏幕上的压力还是环境气压，存在一些误解。这种误解可能源于这样一个事实：还有一个 `MotionEvent.getPressure()` 方法，旨在返回手指在屏幕上的压力。

在最简单的形式中，MEMS 压力传感器看起来像是一个内部已知压力的腔室上覆着鼓膜。随着外部压力变化，鼓膜会随压差向内或向外鼓出。更精确的 MEMS 压力传感器涉及设置为共振运动的鼓膜或其他结构，并测量空气阻碍其运动的程度。这与空气密度有关，而空气密度在给定温度下与气压有关。

气压每小时漂移约 0.5 毫巴（mbar）是正常的。增强的风暴可能导致气压在同一方向上每小时漂移 1 mbar，持续数小时。由于大气潮汐以及温度变化等其他影响，气压通常每天上下循环两次。

可以使用 `SensorManager.getAltitude()` 方法从气压计算海拔，该方法返回相对于海平面的海拔高度（单位：米）。这使用标准物理公式，根据测得的气压 p 和海平面气压 p0 计算海拔（高度）。海平面气压可以是以下两者之一：

- 由关联常量 `PRESSURE_STANDARD_ATMOSPHERE` 给出的标准气压，适用于相对海拔，但不适用于绝对海拔。
- 机场或其他气象站报告的有效（或平均）海平面气压，对相对和绝对海拔测量均能提供最佳结果。

由于后一种选项实现难度大得多，因此在大多数情况下建议使用 `PRESSURE_STANDARD_ATMOSPHERE`，仅在需要更高绝对精度和准确度时才使用后一种选项。不过，后一种选项在“平均海平面气压”部分中有详细介绍，可供你入门。

## 绝对海拔

`SensorManager.getAltitude()` 使用图 5-3 中所示的公式。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_122_0.png)

图 5-3：根据大气压计算海拔

在图 5-3 所示的方程中，b 表示海拔，T0 表示海平面标准温度，L 表示温度递减率，R 表示通用气体常数，g 表示重力加速度，M 表示干空气的摩尔质量。如有必要，可以在线查找这些常量，但通常不需要查找，因为简化公式出现在方程的右侧。

## 相对海拔

使用前一节中的公式，你可以计算相对海拔差，例如购物中心不同楼层之间的海拔差。由于气压随时间漂移，应用应查找发生在足够短时间尺度上的相对差异（例如，对应于一个人上楼梯的时间尺度）。重要的是先计算海拔，然后再相减，而不是试图比较气压。即使绝对海拔不准确，这种方法也能很好地工作。例如：

```
float altitudeDifference =
    getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE, pressureAtPoint2)
    -
    getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE, pressureAtPoint1);
```

例如，气压从 1010 变化到 1011 mbar 对应于下降 8.34 米，（反转公式）海拔变化 10 米对应于海平面处 1.2 mbar 的气压变化。

## 平均海平面气压 (MSLP)

假设你不想使用 `PRESSURE_STANDARD_ATMOSPHERE`，因此需要查找有效海平面气压。首先，什么是有效（或平均）海平面气压 (MSLP)？

考虑芝加哥的一个特定气象站，它测得的大气压为 1000.0 mbar。它将计算并报告 1010.0 mbar 的 MSLP（有时也称为海平面气压，或 SLP）。MSLP 的计算结果是，如果芝加哥气象站实际上位于海平面，气压会是多少。我们预计它会更高，因为随着海拔降低，气压会升高。这种后一种气压实际上是电视、报纸和在线天气预报中通常给出的气压，因为这样你就可以在不同地形和海拔的国家范围内展示天气模式。此外，家用气压计通常由用户校准以跟踪 MSLP，而不是报告实际测得的气压——因此，在这个示例中，如果用户像通常情况那样将其与 MSLP 进行校准，家用气压计将测得 1010 mbar。这可能会导致一些混淆，因为 Android 中的 MEMS 气压计是原始传感器，在芝加哥会返回 1000 mbar（假设它是一个好的传感器，并且以与芝加哥报告站相同的方式响应气压）。为避免混淆，请忽略任何家用气压计，它们



可能散落在一旁，并信任来自 Android 设备的值，参考最近报告站报告的 MSLP 来计算高度。以下代码展示了如何计算高度：

```
float altitude =
mSensorManager.getAltitude(pressure, LocalReportingStationMSLP, pressure_measuredOnDevice);
```

### 查找 MSLP 的位置

您可以在网上找到许多气象站数据源。例如，对于美国，请访问 ADDS 网站 (http://aviationweather.gov/adds/metars/)。可以发送一个简单的 Web 请求（详情请参阅网站），并为给定站点接收一个字符串。例如，主要的芝加哥站点可能会返回以下内容：

KMDW 171815Z 25010423KT 10SM SCT015 BKN020 BKN250 12/10 A2984 RMK AO2 SLP106 T01221006

您需要解析该字符串以找到有效的海平面气压。您可以在 ADDS 网站上找到详细解释，但简而言之：KMDW 是唯一标识芝加哥特定站点的代码（您可以在 http://aviationweather.gov/adds/metars/stations.txt 上找到纬度和经度），“SLP”代表海平面气压，106 是截断的 1010.6 mbar。请注意，小数点和前两位数字被删除了——这是一种标准表示法。要了解被删除的前两位数字是 09 还是 10，请使用最接近 1000 的数字，因为另一个数字是不合物理的。

### 传感器单位

虽然压力传感器以毫巴（mbar）报告压力，但可能会遇到许多不同的压力单位。例如，所有美国报告站都将以英寸汞柱（inHg）报告压力。其他常见的压力单位为：1 mbar（毫巴）= 0.001 bar = 0.1 kPa（千帕）= 1 hPa（百帕）= 1,000 dyn/cm2（每平方厘米达因）= 0.000987 atm（标准大气压）= 0.0295 inHg（英寸汞柱）= 0.750 mmHg（毫米汞柱）= 0.0145 psi（每平方英寸磅）。

### 传感器范围

MEMS 压力传感器的典型动态范围为 300–1100 mbar，典型分辨率为 0.01 mbar（例如，摩托罗拉 Xoom 中的 Bosch BMP085）。压力传感器有一个常量 SensorManager.PRESSURE_STANDARD_ATMOSPHERE，其值（以 mbar 为单位）为 1013.25。

### 常见用例

压力传感器的主要预期用途是测量海拔。这可以是绝对海拔测量（即测量相对于海平面的绝对高度）或相对海拔测量（即由于海拔的快速但微小变化而进行的相对海拔测量——例如，检测楼层变化，用于购物中心等室内导航，或其他 GPS 使用会出现问题的区域）。

- 绝对海拔测量：GPS 定位可能需要较长时间。读取压力传感器很快，因此应用可以使用压力传感器提供的精度较低的海拔测量值，并在 GPS 可用时使用（可能）更准确的基于 GPS 的海拔值。或者，您可能只是想在 GPS 关闭或 GPS 信号不可用时查找绝对高度。

- 相对海拔测量：虽然 GPS 提供高度数据，但 GPS 信号并不总是可用。然而，使用压力传感器，您可能能够确定设备位于建筑物的哪一层，而不仅仅是位于哪个建筑物中。当前的 MEMS 压力传感器足够灵敏，可以检测建筑物不同楼层之间的气压差（典型住宅建筑通常为 3.0–3.4 mbar 左右，购物中心等建筑物则更大，可根据先前给出的公式计算），尤其是购物中心等每层楼高度高于住宅建筑的建筑物。不过，气压随时间可能会自然波动超过 0.3–0.4 mbar，但上下楼梯引起的气压变化通常是更快的变化，可以被检测到。根据位置不同，气压在一年内可能从约 995 变化到 1030 mbar，平均值为 1013 mbar。然而，气压通常在一小时内漂移不足 1 mbar。

- 天气感应：虽然气压计通常与天气测量相关联，但这对用户或开发者来说，其实不像最初看起来那么有用。国家天气报告系统拥有更好的气压计，Android 设备通常可以通过互联网查询此类数据，而且天气在足够小的空间尺度上变化不大，以至于气压计测量对于天气测量来说并不十分有用。

### Sensor.TYPE_RELATIVE_HUMIDITY

相对湿度传感器以空气中水蒸气的百分比提供当前环境湿度。更具体地说，相对湿度是空气中水蒸气的量与空气在给定温度下能容纳的最大水蒸气量的比较。100% 的值表示空气已完全饱和。此传感器返回的值是天气预报中常用的湿度。

相对湿度可以与环境温度一起用于计算露点和绝对湿度。露点是水蒸气凝结的温度。绝对湿度是给定体积空气中水的质量。

### Sensor.TYPE_AMBIENT_TEMPERATURE

环境温度传感器以摄氏度提供室温。此传感器旨在替代已弃用的 Sensor.TYPE_TEMPERATURE。

### Sensor.TYPE_TEMPERATURE

Android 设备中的温度传感器旨在检测 CPU 温度以进行内部硬件校准。它不是为测量环境温度而设计的，因此对开发者通常没有用处。从 4.0 版本开始，该传感器已被弃用，改用环境温度传感器。

尽管在线文档可能未将温度传感器列为弃用，但官方 Android 4.0 兼容性定义指出：

> 设备实现可以包含温度计（即温度传感器），但不应该包含。如果设备实现确实包含温度计，则必须测量设备 CPU 的温度。它不得测量任何其他温度。（注意，此传感器类型在 Android 4.0 API 中已弃用。）
> （来源：http://source.android.com/compatibility/android-4.0-cdd.pdf。）

弃用的原因似乎是它是一个内部系统传感器，在应用中没有通用用途。

至此，本章已讨论了围绕传感器和 Android 平台的各种概念，并列举了给定 Android 设备上可能可用的传感器。本章剩余部分将专门用于实现利用传感器数据的应用程序代码。

## 感知设备方向和运动

本节深入描述 Android 惯性传感器。惯性只是指运动测量的一个术语。这些传感器与上一节中的传感器不同，因为它们描述设备在其环境中正在做什么，而不是描述环境本身。

### 坐标系统

在 Android 中使用方向和运动传感器时，定义了两个坐标系统：全局坐标系统 xE、yE、zE 和设备坐标系统 x、y、z。这两个坐标系统在图 5-4 中有所插图。该图显示设备位于地球赤道处，相对于地球有一定倾斜。三轴传感器的所有坐标系统都遵循这些坐标系统，但已弃用的 Sensor.TYPE_ORIENTATION 除外。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_125_0.png)

来源：HTTP://DEVELOPER.ANDROID.COM/REFERENCE/ ANDROID/HARDWARE/SENSOR.EVENT.HTML 图 5-4：Android 坐标系统

请注意，SensorManager.getOrientation() 相对于此处所示的全局坐标系统，x 轴和 z 轴是颠倒的。

### 全局坐标系统

所有参考相对于地球的绝对方向（方向传感器除外）的传感器和方法都使用全局坐标系统。这些包括：

- 旋转矢量传感器，它使用加速度计、磁强计和可能的陀螺仪来感知设备相对于地球的方向。

- getRotationMatrix()、getRotationMatrixFromVector() 和 getQuaternionFromVector()，它们获取可以将设备坐标系映射到全局坐标系的旋转矩阵或四元数。

- getOrientation()，它获取从 getRotationMatrix() 生成的旋转矩阵并返回一个方向矢量。

- getInclination()，它获取来自 getOrientation() 方法的旋转矩阵并返回磁倾角。磁倾角是指指南针针相对于地球表面平行平面的垂直偏差程度。

在全局坐标系统中：

- y<sub>E</sub> 指向磁北，大约是真北。

- x<sub>E</sub> 大约指向东——平行于地球表面，但与 y<sub>E</sub> 相差 90 度。

- z<sub>E</sub> 指向远离地球中心的方向。

### 设备坐标系统

原始三轴惯性传感器（加速度计、磁强计和陀螺仪）报告对应于设备坐标系统的值。设备坐标系统部分由默认方向定义，具体取决于设备类型。例如，手机的默认方向为纵向，而平板电脑的默认方向为横向。当以默认方向查看设备时，轴的方向如下

- x 轴为水平，正值向右。

- y 轴为垂直，正值向上。

- z 轴正值在屏幕前方。

坐标系统固定于设备——当设备从纵向模式切换到横向模式时，轴的方向不会改变。

Android 2D API 使用不同的坐标系统，其中原点位于左上角，而不是屏幕中心。

### 角度

围绕轴的角量由三维向量、旋转矩阵或四元数给出，这些可以将设备坐标系映射到全局坐标系。四元数是一种替代



旋转矩阵的表示超出了本书的范围。例如，3 向量陀螺仪读数 (0.1, -0.2, 0.0) 表示绕 x 轴的旋转速率为每秒 +0.1 弧度，绕 y 轴的旋转速率为每秒 -0.2 弧度，且不绕 z 轴旋转。

角三向量的方向由所谓的右手定则决定：如果你右手的拇指沿轴的正方向指向，你的手指将沿正角方向弯曲。角三向量的分量也可称为方位角（或航向或偏航）、俯仰角和横滚角。这将在后文中详细介绍。

## Sensor.TYPE_ACCELEROMETER、TYPE_GRAVITY 和 TYPE_LINEAR_ACCELERATION

MEMS 加速度计（图 5-5）是安装在微小弹簧上的微小质量。这些设备可以感知：

- 在直线上加速或减速（例如扔设备或接住设备的动作，在释放设备前或接住设备后的短时间内）
- 摇动设备
- 在汽车过急弯时握住设备
- 地球的重力，向下为 1 g（g 是加速度单位，等于 9.8 m/s²）

由于加速度通常与踩下汽车油门时被推入车座的感觉相关联，因此当质量物体静止时，很难理解为什么会有由重力引起的恒定向下加速度。但是，请记住 F=ma 表明加速度 a 与力 F 实质相同，两者通过质量的比例常数 m 相关联。因此，只要存在力，就会存在成比例的加速度，即使在日常用语中我们可能不称其为加速度。作用于质量上的力如何测量？通过将质量连接到弹簧并观察弹簧变形的程度（参见图 5-5）。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_127_0.png)

图 5-5：作用于连接弹簧的质量上的力

加速度通过将质量连接到弹簧并观察质量偏离其平衡位置的距离来测量。在图 5-5 中，A 对应设备放在桌上的情况。B 对应设备被向右抛出、在离开用户手之前的瞬间。C 对应用户掉落设备、在其自由下落运动期间。有了这个认识，就不难理解为什么加速度计既测量重力也测量线性加速度。同样不难理解，为什么处于自由下落状态的加速度计会报告零加速度，尽管它仍受地球重力影响——这是因为质量及其悬挂的框架受到相同的加速度作用，因此弹簧不会变形。

地球上的每个粒子都感受到向下的重力，并通过弹性分子力（以及可能的宏观弹簧）抵抗重力。MEMS 质量同样受重力向下拉动，其微小弹簧发生变形，从而可以测量重力加速度。

当设备被摇动或在圆周上摆动时，会产生相同的惯性力，MEMS 弹簧也会弯曲（尽管在后一种情况下，加速度是向内的，由拉动设备向内的力引起），因此这被测量为加速度。

由于力与物理学中的加速度定义相关，加速度计可以被视为测量作用于 MEMS 质量之力的力计。在静止状态下，它们测量向下的重力。在加速时，它们测量导致加速的力（通过矢量叠加叠加在重力之上）。

在自由下落期间，重力仍然向下作用，但是 MEMS 质量及其通过弹簧连接的周围框架都受到相同的重力加速度均匀作用，因此 MEMS 弹簧不再弯曲，加速度计测量值为 0 g。

从 Android 2.3 开始，为方便起见，开发者还可以使用合成传感器 Sensor.TYPE_GRAVITY 和 Sensor.TYPE_LINEAR_ACCELERATION。这些传感器会剔除重力及其他加速度的影响。重力传感器和线性加速度传感器的数值之和等于加速度计 Sensor.TYPE_ACCELEROMETER 的数值。

## 传感器单位和分辨率

Android 使用 m/s² 报告加速度。地球重力为 9.8 m/s² 或 1 g（重力单位），方向向下。但是在静止状态下，传感器会报告其 z 值为 +9.8 m/s²，因为它对向下加速度报告正值。对于所有三个加速度，约定如下：

- values[0]: x 轴上的负 gx
- values[1]: y 轴上的负 gy
- values[2]: z 轴上的负 gz

其中 gx、gy 和 gz 是测量加速度矢量的三个分量。

典型的动态范围为 0 ± 2 或 4 g，典型分辨率为 0.1 m/s²。静止设备通常会报告约 1/20 g 的噪声。内部设备振动器（通知振动器）的振动可能会以 1 g 的幅度摇动它。手动剧烈摇动设备会导致约 1–10 g 的变化。以下是加速度计的相关常数及其对应的 m/s² 值：

- SensorManager.GRAVITY_EARTH: 9.80665
- SensorManager.STANDARD_GRAVITY: 9.80665

还存在其他一些常数，例如 SensorManager.GRAVITY_SATURN，但这些通常不太有用。

## Sensor.TYPE_GYROSCOPE

MEMS 陀螺仪也是安装在微小弹簧上的微小质量，但它们不是测量加速度，而是设计用来测量另一种力——由于旋转产生的所谓的 _科里奥利力_。科里奥利力是指从旋转参考系观察时，自由物体偏离航向的趋势。例如，当你坐在旋转木马上并将球远离自己滚动时，球看起来似乎偏离了直线，仿佛有一个力作用在它上面。这种虚构的力称为科里奥利力。它被称为“虚构力”，是因为从站在旋转木马旁边的人看来，球上没有任何力作用——它只是按牛顿物理学所期望的那样沿直线滚动。

在 MEMS 领域，陀螺仪通过沿一个轴来回推动微小质量来工作。当陀螺仪旋转时，科里奥利力会使质量偏离其振动方向，并开始沿另一个轴移动。沿这个新轴的运动通过电容板在电上被感应——一个电容板固定在框架上，另一个固定在移动的质量上。

科里奥利力仅在设备旋转时作用，因此陀螺仪仅测量 _角速度_，即设备旋转的 _速度_。当设备静止时，无论设备指向哪个方向，陀螺仪的所有三个轴都将测量为零。

无法直接使用陀螺仪测量角度。但是，通常会对陀螺仪数值随时间进行积分以计算角度。陀螺仪的噪声和偏移会在计算的角度中引入较大误差，如果不加以处理，积分数据在一秒左右就会变得无用。这些误差可以使用其他传感器的信息进行补偿，并将在第 6 章中介绍。

## 传感器单位

Android 按图 5-4 所示的标准 x、y、z 轴，以每秒弧度报告数值。遵循标准数学惯例：如果相关轴指向你，正值表示逆时针旋转。这由之前讨论过的右手定则给出。

## 传感器量程

典型的最大量程约为 35 度/秒（0.61 rad/s），典型分辨率约为 0.001 度/秒（2E-5 rad/s）。

## Sensor.TYPE_MAGNETIC_FIELD

磁场传感器可能根据制造商和架构采用多种不同的工作方法——它们可能使用霍尔效应、磁阻材料或洛伦兹力。霍尔效应传感器目前占据磁强计最大的市场份额，其工作原理是简单地让电流通过导线。垂直于该导线的磁场分量会导致电子在导线一侧的密度高于另一侧，从而在导线宽度上产生与磁场成正比的电压。洛伦兹力传感器类似，但测量的是导线的机械偏转，而不是导线两端的电压





导线的宽度。无论物理机制如何，磁场传感器都会报告 x、y 和 z 方向的磁场（通过三个分别沿每个轴对齐的独立传感器来实现）。

你可能会注意到磁场读数相当跳变，且看起来可能不如其他传感器准确。磁强计无疑将继续改进，但在撰写本文时，制造低噪声、灵敏、准确、廉价的 MEMS 磁场传感器仍然是 MEMS 领域的一个未解决问题。

## 传感器单位、量程和分辨率

Android 以微特斯拉为单位报告磁场。典型的动态范围约为 2000 微特斯拉。磁场传感器的分辨率为 0.1 微特斯拉。地球磁场可在 30 微特斯拉至 60 微特斯拉之间变化，在美国，该数值从北达科他州的约 58 微特斯拉到南德克萨斯州的约 48 微特斯拉不等，并且这些数值会随时间漂移。然而，绝对值并不重要，这些只应被视为粗略估计——基于 MEMS 的磁强计既存在绝对精度差的问题，也会根据局部环境而变化。局部环境（附近存在金属，即使是许多非磁性金属）、滞后效应（环境历史的影响；例如，如果金属物体或磁体曾靠近传感器然后被移除，可能改变了传感器的读数）以及漂移都会导致测量值随时间变化。

如果需要更精确的测量幅度，类 android.hardware.GeomagneticField 将估计地球上给定点的磁场幅度和方向。你提供纬度、经度、高度和时间来实例化它，然后可以访问以下字段：

- float getDeclination()（磁偏角是指给定位置磁北与真北之间的夹角。）
- float getFieldStrength()
- float getHorizontalStrength()
- float getInclination()（磁倾角是指与地平线相比，磁场应指向向下或向上的程度。）
- float getX(), float getY(), float getZ()（这些分别给出预期磁场的北向、东向和向下分量，单位为纳特斯拉（乘以 1000 得到微特斯拉。））

以下是 Sensor.TYPE_MAGNETIC_FIELD 的相关常量及其值（单位：微特斯拉）：

| 常量 | 值 |
| --- | --- |
| SensorManager.MAGNETIC_FIELD_EARTH_MAX | 60.0 |
| SensorManager.MAGNETIC_FIELD_EARTH_MIN | 30.0 |

理想情况下，MEMS 磁强计将始终测量地球的绝对磁场。在现实中，测量值会随当前局部磁环境和设备的历史而随时间变化。例如，附近磁体或非磁性金属物体的存在会扭曲地球磁场，导致读数与磁北不同（参见图 5-6）。

由于磁场传感器可能受附近金属影响，有些人已使用该传感器将 Android 设备变成简易金属探测器。这些应用会在你将一块金属移过静止的 Android 设备时，监测磁场的大幅变化。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_131_0.png)

图 5-6：（A）以手动以大约恒定速率旋转设备，绘制磁传感器读数（归一化方位角图）（B）以相同方式旋转设备，但附近有金属物体

在引入附近金属物体或磁体之前与移除之后，传感器可能会报告不同的值（这种效应称为滞后——即传感器读数取决于传感器环境的历史，而不总是你想要测量的真实值）。

有时在读取指南针时，数据可能会出现一些“跳变”或较大的偏移。以八字形挥动设备（远离任何金属物体）通常会使磁强计报告更好的读数。八字形本身并无特别之处，只是它确保了数据的广泛快速变化，从而使磁强计重新回归正轨。八字形不应仅在一个平面上进行（这不就像在平面八字形赛道上驾驶玩具赛车那么简单），用户应沿所有三个轴挥动设备，以校准磁强计的所有轴。

要确定何时需要进行八字形校准，请使用 SensorEventListener.onAccuracyChanged(Sensor sensor, int accuracy) 监控精度。如前所述，精度分为四个级别：SENSOR_STATUS_ACCURACY_HIGH、SENSOR_STATUS_ACCURACY_MEDIUM、SENSOR_STATUS_ACCURACY_LOW 和 SENSOR_STATUS_UNRELIABLE。有些应用在磁强计报告不可靠状态时提醒用户执行此操作，而其他应用则假设精度始终足够，或者用户了解校准程序及何时校准。（另一种校准方法可能要求用户将设备平放在桌面上并指向磁北，随后将该读数作为后续测量的恒定偏移量；然而，用户不太可能执行此程序。）

最后，一些报告指南针卡住（始终指向一个方向）的人表示，通过在设备周围挥动磁铁，磁强计可以“脱困”。磁场传感器通常位于智能手机顶部附近。可以通过将一个弱磁铁（例如一小块柔性冰箱磁贴）移过设备并观察传感器读数来找到传感器。

## Sensor.TYPE_ROTATION_VECTOR

自 API 级别 9 起可用，Sensor.TYPE_ROTATION_VECTOR 是一个合成传感器，它使用加速度计、磁强计以及（如果可用）陀螺仪来计算全局坐标系相对于设备坐标系的旋转角度。

该传感器的输出形式类似于四元数，四元数是旋转的另一种表示方法。与用典型欧几里得术语表示旋转相比，四元数具有某些数学优势，但不易可视化。要从该传感器的输出中获取真正的归一化四元数，请使用 SensorManager.getQuaternionFromVector() 方法。然而，四元数超出了本书的范围，因此我们将简单地回避该问题，继续使用欧几里得表示，并使用 getRotationMatrixFromVector() 方法立即将输出转换为旋转矩阵，如下面的代码片段所示：

```
private float[] rotationMatrix = new float[16];
private float[] rotationVector = new float[3];
public void onSensorChanged(SensorEvent event) {
    switch (event.sensor.getType()) {
        case Sensor.TYPE_ROTATION_VECTOR: {
            rotationVals = event.values.clone();
            break;
        }
        case ...
    }
    getRotationMatrixFromVector(rotationMatrix, rotationVector);
}
```

如所述，旋转矩阵可以被视为方向向量的另一种表示——换句话说，你可以使用 rotationVector 指定方向，也可以使用将 rotationVector 映射到全局坐标系的 rotationMatrix。因此，它可以用于例如增强现实应用，以计算虚拟现实对象应以什么角度出现在屏幕上。

SensorManager.getRotationMatrixFromVector() 接受两个参数。第一个是用于保存所需旋转矩阵的 9 或 16 元素矩阵。第二个是旋转向量传感器的输出。矩阵 rotationMatrix 描述了将全局坐标系旋转到设备坐标系所需的旋转（参见图 5-4）——因此，它描述了设备的方向。

该合成传感器可能会根据实现进行大量处理，并且未来设备的处理量可能会更多。本章后面的“传感器融合方案”部分将更详细地介绍。

在进行图形用途的密集三维向量计算时（例如，增强现实应用），请查看 OpenGL（开放图形库）——这也超出了本书的范围，但值得学习，因为它专为这类计算而设计。





## SensorManager.getOrientation()

旋转矩阵可以通过 getRotationMatrix() 或 getRotationMatrixFromVector() 获得，然后传递给 getOrientation() 以获取方位角（弧度制的方位角、俯仰角和滚转角）。请注意，此处的方位角既指南北东西方位角，也指倾斜角。它是一个描述设备相对于地球方向的矢量。它不同于在 getResources().getConfiguration().orientation 字段中定义的屏幕方向（竖屏或横屏方向）。

应避免使用已弃用的 Sensor.TYPE_ORIENTATION，它以角度报告方位角、俯仰角和滚转角。但是，Sensor.TYPE_ORIENTATION 仍然被开发者广泛实现，并且在一段时间内可能仍在大多数设备上工作。

此处使用的坐标系如图 5-7 所示。令人恼火的是，x 轴和 z 轴相对于图 5-4 中的常规全局坐标系是颠倒的。报告的值均遵循右手定则：如果你的右手拇指沿着某个轴的正方向指向，你的手指就会向角度增加的方向弯曲。

getOrientation() 返回以下值：

- values[0] = 方位角（或航向角或偏航角）= 绕 z 轴旋转：假设设备在竖屏模式下平放，顶部朝北。在此方向下，设备报告 0 弧度；朝东时报告 PI/2 弧度；朝西时报告 -PI/2 弧度；朝南时报告 PI 弧度。

- values[1] = 俯仰角 = 绕 x 轴旋转：假设设备在竖屏模式下平放。在此方向下，设备报告 0 弧度；当你向上抬起顶部使其屏幕朝向你并竖直站立时报告 -PI/2 弧度；当你向下放下顶部使其屏幕背向你并竖直站立时报告 +PI/2 弧度；当设备面朝下时报告 PI 弧度。

- values[2] = 滚转角 = 绕 y 轴旋转：假设设备在竖屏模式下平放。在此方向下，设备报告 0 弧度；当你抬起右侧使其屏幕朝西并侧面竖直站立时报告 -PI/2 弧度；当你抬起左侧使其屏幕朝东并竖直站立时报告 PI/2 弧度；当设备面朝下时报告 PI 弧度。

确定设备方向的过程在清单 5-3 中给出。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_133_0.png)

图 5-7：getOrientation() 的坐标轴。球体代表地球，设备位于赤道上。y 轴指向磁北，x 轴指向西，z 轴指向地球中心。（x 轴和 z 轴相对于图 5-4 颠倒。）俯仰角、滚转角和方位角分别由围绕 x、y 和 z 轴的右手定则定义。

## 清单 5-4：确定设备方向

```
private SensorManager sm;
private float[] accelVals;
private float[] magVals;
private float[] rotationMatrix = new float[16];
private float[] orientationVals = new float[3];
/*
 * Construct the SensorManager objects and register sensor listeners. Not
 * show here.
 */
// Sensor reading
public void onSensorChanged(SensorEvent event)
{
    switch (event.sensor.getType())
    {
    case Sensor.TYPE_ACCELEROMETER:
    {
        accelVals = event.values.clone();
        break;
    }
    case Sensor.TYPE_MAGNETIC_FIELD:
    {
        magVals = event.values.clone();
        break;
    }
    }
    SensorManager.getRotationMatrix(rotationMatrix, null, accelVals,
    magVals);
    SensorManager.getOrientation(rotationMatrix, orientationVals);
    // Optionally convert the result from radians to degrees
    orientationVals[0] = (float) Math.toDegrees(orientationVals[0]);
    orientationVals[1] = (float) Math.toDegrees(orientationVals[1]);
    orientationVals[2] = (float) Math.toDegrees(orientationVals[2]);
});
```

清单 5-4 中的代码将加速度计和磁强计测量值传入 getRotationMatrix()，后者会填充 rotationMatrix。生成的旋转矩阵随后传入 getOrientation() 以获取偏航角、俯仰角和滚转角。在大多数情况下（但本示例除外），应用可能需要检查 getRotationMatrix() 是否返回 true——成功时返回 true，失败时返回 false。

在本示例中，getRotationMatrix() 的调用将 null 倾斜矩阵作为第二个参数传入。这是因为计算不需要倾斜矩阵，这样可以节省执行时间。

rotationMatrix 是满足以下条件的矩阵：

[0 0 g] = rotationMatrix * accelVals，而倾斜矩阵 inclinationMatrix（我们将在下一节中讨论）是满足以下条件的矩阵：

[0 m 0] = inclinationMatrix * rotationMatrix * magVals，其中 g = 9.8 m/s^2，m = 磁强计读数的幅值（要获取幅值，需将 mx、my 和 mz 的平方相加，然后开平方）。

换句话说，rotationMatrix 假设除了 1 g 向地球下方的加速度外没有显著的外部加速度（这意味着它假设设备没有被摇晃），并简单地将 accelVals（在固定于设备的设备坐标系中获取）映射到图 5-4 中固定于地球的坐标系。当设备平放背面朝下且竖屏模式下顶部朝北时，设备的坐标系与地球的坐标系对齐，rotationMatrix 就是单位矩阵。

该方法成功时返回 true，失败时返回 false。如果设备处于自由落体状态，则会失败，因为加速度计的向下测量未定义。（如果设备靠近地球的磁北或磁南，也会失败，尽管承认这种情况不太可能发生。）失败时，输出矩阵不会被修改。

orientationVals 是将保存弧度制方位角、俯仰角和滚转角的矢量。

请注意，传入 onSensorChanged() 的值在被赋给类成员数据之前会被克隆。这是因为传递给 onSensorChanged() 的 SensorEvent 对象在后续调用中可能会被重复使用。使用 clone() 是为了避免值被覆盖，因为数组指向一个引用。

获取方向的这种方法不会失败，但如果设备正在加速或附近的磁铁正在影响磁强计，可能会给出错误的结果。

一旦你找到了 rotationMatrix，就可以使用 remapCoordinateSystem() 将 rotationMatrix 转换为更方便的形式。例如，getRotationMatrix() 返回的矩阵定义为 y 轴指向设备顶部，因此当设备平放在桌子上并朝北时，它将读取 (0,0,0)。如果某个特定应用需要在朝北且竖直放置时读取 (0,0,0)，则该应用只需重新映射坐标系，使 x 轴为负。这可以通过在 onSensorChanged() 中 getRotationMatrix() 之后立即使用以下代码来实现。矩阵 outR 保存结果，但如果你只想用结果覆盖 rotationMatrix，应用可以直接在 rotationMatrix 中进行此操作。换句话说，以下代码获取 rotationMatrix，如上所述重新映射坐标系，并将生成的旋转矩阵输出到 outR。在后续代码中，outR 可以代替 rotationMatrix 使用，就好像全局坐标轴已如图 5-4 所示重新定义一样：

```
SensorManager.remapCoordinateSystem(rotationMatrix,
SensorManager.AXIS_X,
SensorManager.AXIS_MINUS_X,
outR);
```

使用旋转矢量传感器与使用 getOrientation() 方法的区别在于，getOrientation() 没有数据平滑，而旋转矢量传感器可能具有一些平滑。一般来说，如果需要设备方向，通常也需要一些平滑。

## SensorManager.getInclination()

地球磁场在地球上的每个点都不是完全水平的——指南针针在北半球会向下指，在南半球会向上指，不过由于指南针针被限制在水平平面内移动，因此不会被注意到。磁倾角或磁倾斜角是指南针针与水平面所成的角度，由 getInclination() 方法给出。在美国本土，倾角可能从德克萨斯州的约 60 度到北达科他州的约 70 度不等。

根据前一节中提供的 getInclination() 定义，很明显，如果设备平放背面朝下且竖屏模式下屏幕顶部朝向磁北，那么 inclinationMatrix 将是单位矩阵。一般来说，inclinationMatrix 将磁场矢量（表示为 rotationMatrix * magvals，因此表示在全局坐标系中而不是设备坐标系中）映射到 (0 m 0)。

磁强计总是会被发现指向图 5-4 中的全局 y_z-z_x 平面，因为设备知道 y_i 是哪个方向的唯一方法是查询磁强计。换句话说，图 5-4 中的全局 y_z 轴实际上是由磁强计对磁北的测量设定的，而不是实际的磁北。因此，倾角是磁强计在 y_z-z_x 平面中相对于 y_z 轴的偏差。

## Sensor Fusion Schemes

传感器融合描述了结合多个传感器以获得更好结果的过程。例如，加速度计对变化响应迅速但存在噪声。平滑会导致响应滞后。陀螺仪测量值随时间积分后，可提供低噪声角度测量，但单独使用无用，因为陀螺仪漂移意味着积分后的陀螺仪数据会迅速变得非物理（非物理意味着它不符合设备的实际方向）。因此，传感器融合系统可能主要使用积分后的陀螺仪数据，并通过不断将其与加速度计（不漂移）进行比较来防止其漂移。

Invensense（加速度计和陀螺仪制造商）已与使用其传感器的硬件制造商（例如，三星 Galaxy Tab 10.1、HTC Sensation、EVO 3D 和 Galaxy Nexus）合作，在 ROTATION_VECTOR 传感器上实现其专有传感器融合算法。（GRAVITY 和 LINEAR_ACCELERATION 传感器也经过大量处理。）其他供应商可能很快会效仿，开源传感器融合算法总有一天可能会可用。在此之前，如果你需要确定设备是否使用 Invensense 的传感器融合算法，可以检测陀螺仪的制造商（使用 Sensor.getVendor() 方法）——如果是 Invensense，那么很可能已实现。有关传感器融合的更多详情，请参见第 6 章。





核心要点是：尽可能使用合成传感器而非原始传感器，因为随着传感器融合算法在各种硬件设备中实现，这些传感器会随时间不断改进。

## SUMMARY

本章详细介绍了 Android 设备上的物理传感器，帮助你正确使用物理传感器。本章介绍了如何使用 Sensor API 收集传感器数据。本章还介绍了传感器硬件的工作原理。最后，本章介绍了传感器值的含义以及如何解读它们。

本部分的下一章将介绍传感器应用。这些应用将详细说明如何将本章中的信息应用于创建使用物理传感器的有用功能。

## Errors and Sensor Signal Processing

### WHAT'S IN THIS CHAPTER?

- 概述传感器数据中出现的错误
- 解释数据滤波算法
- 了解传感器融合方案

传感器无法完美测量数值。相反，它们经常会因噪声或随时间发生的退化而产生不正确的数据。这两种问题都可能在结果数据中引入错误。

幸运的是，存在算法和技术来解决这些错误。为了减少错误，应用可以过滤单个传感器读数的输出，或融合多个传感器的结果。此外，Android 的某些合成传感器会执行滤波算法或为你执行传感器融合。

本章首先探讨可能发生哪些类型的错误。然后，它介绍了可以帮助从单个传感器读数中删除错误的滤波技术。最后，它介绍了一些传感器融合方案，以合并多个传感器的输出并创建改进的结果。

如果 Android 未提供你需要的合成传感器，本章将为你提供开发方法并提高传感器数据输出质量所需的理解。如果 Android 提供了你需要的合成传感器，本章将帮助你理解此类传感器的工作原理。

## DEFINITIONS

### Accuracy and Precision

要判断传感器的准确度和精度，你需要两个相关数值。一个是传感器试图测量的实际值（例如实际湿度或实际加速度），另一个是传感器报告的测量值。高准确度意味着测量值接近实际值。相比之下，高精度意味着测量值更紧密地聚集在某个特定值周围，无论它是否接近实际值。

图 6-1 显示了在不同准确度和精度条件下数据值的呈现方式。请注意，在高精度或低精度情况下，值会形成簇，而低精度测量会使数据点分散。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_139_0.png)

图 6-1：准确度 vs. 精度

> 有时，精度一词可能用于描述测量返回的总位数；然而，在当前用法中，它仅与测量中的有效数字位数相关。

## Types of Errors

读取传感器数据时，了解可能遇到的错误类型非常重要。熟悉传感器读数可能返回错误数据的原因，对于开发检测和处理错误数据的算法可能起关键作用。以下部分将讨论传感器数据中常见的错误原因。

### Human Error, Systematic Error, and Random Error

人为误差是人类在进行测量时犯的错误（例如从图表中错误读取数值），本书不予讨论。系统误差是影响测量准确度的误差——它们是相对于真实值的恒定偏移（例如，在磁铁附近使用磁强计进行测量）。在某些情况下，可以通过校准或更改测量方案来预测或消除它们。另一方面，噪声等随机误差会导致不精确的测量，无法通过这些技术消除。

### Noise

噪声是测量值的随机波动。尽管噪声可以分类（布朗噪声、白噪声等）并进行统计量化，但这些细节通常对于使用 Android 传感器进行编程不是必需的，因此不在本章讨论范围内。相反，本章将在必要时向你介绍低通滤波器，以减轻噪声的影响。

### Drift

漂移描述了数据远离现实世界值的缓慢、长期漂移。漂移可能是由于传感器读数本身随时间退化而引起的。如果对传感器值进行积分，也可能发生漂移。在这种情况下，微小的偏移（见下一节）将在每次积分迭代中累加，导致结果读数远离实际测量值。

### Zero Offset (or “Offset,” or “Bias”)

当被测属性为零时，如果输出信号不为零，则传感器具有偏移或偏差。例如，如果设备平放在桌子上时加速度计的平均测量值不完全是 (0, 0, –9.80665 m/s²)，则加速度计具有偏移。

如果陀螺仪在静止时不精确测量 (0, 0, 0) rad/s，即使是微小的零偏移，在将陀螺仪数据积分以求角度时也会表现为积分误差。

### Time Delays and Dropped Data

由于 Android 不是实时操作系统 (RTOS)，某些测量数据值可能会延迟，导致时间戳不正确。当设备繁忙时，数据甚至有时会丢失。通常这对开发者来说不是问题，但在关于错误的章节中值得注意。

### Integration Error

陀螺仪以弧度每秒报告角旋转速率，但在许多应用中，了解设备旋转的角度更有用。要找到这个量，你可以对陀螺仪的读数进行积分，并找到弧度中的旋转角度。

清单 6-1 显示了查找弧度中旋转角度所需的代码。event.values 以每秒角度报告旋转速率。首先，代码计算传感器读数之间的时间变化，将其从纳秒转换为秒，并将其存储在 dt 中。要将每秒角度值转换为角度，代码将 event.values 中的每个角度乘以 dt。此转换有效，因为将每秒角度值乘以以秒为单位的时间会产生具有角度单位的测量值。结果输出是陀螺仪在 dt 时间段内旋转的角度。

### LISTING 6-1: Integrates gyroscope readings to determine rotation angle in radians

```
//NS2S converts nanoseconds to seconds
private static final float NS2S = 1.0f / 1000000000.0f;

private float timestamp;
public void onSensorChanged(SensorEvent event) {
    float[] valuesClone = event.values.clone();

    if (timestamp != 0) {
        final float dt = (event.timestamp - timestamp) * NS2S;
        angle[0] += valuesClone[0] * dt;
        angle[1] += valuesClone[1] * dt;
        angle[2] += valuesClone[2] * dt;
    }
    timestamp = event.timestamp;
}
```

然而，陀螺仪测量中的零偏移和漂移意味着简单积分会给出较差的结果。随着时间的推移，即使没有实际旋转，它也会迅速爆炸并给出巨大的非物理数值，因为偏移和漂移在每次积分执行时都会在积分下累积。如果你想使用陀螺仪数据来查找方位角，必须使用后面讨论的“传感器融合”方法，利用其他传感器的读数来补偿这些错误。

累积的偏移和漂移是你无法通过对加速度计测量进行二次积分来测量距离的原因之一。另一个原因是，除非设备在所有时间点都在加速或减速，否则恒定非零速度和恒定零速度对二次积分都没有贡献，因此你无法区分非零速度和零速度，所以计算出的距离没有意义。例如，如果你在设备放在桌子上时测量加速度，它将测量 0.0g，其中 g 是重力引起的恒定加速度。如果你在它以 x 方向恒定速度 5 米/秒行驶时测量，它也将测量 0.0g，因为它没有“加速”。相反，它以恒定速度行驶，因此没有加速。所以，以恒定速度行驶的部分对任何积分测量都没有贡献。





## 针对错误的技术

上一节讨论了使用 Android 传感器数据时可能遇到的错误类型。在大多数情况下，应用还需要处理存在传感器错误的情况。接下来的几节将讨论可用于解决传感器错误的一些方法。

### 重置零点

如果存在影响应用的偏移量，重置传感器测量值可能会很有用。这只需存储一个校准值（可能在用户点击“校准”按钮时存储），并从每个测量值中减去它即可。例如，设备可以平放在表面上，并可以校准加速度计测得的“向下”方向。这足够简单，不需要代码示例；然而，诀窍在于让用户实际执行校准，并知道如何以及何时执行。

### 滤波器

低通滤波器会滤除任何高频信号或噪声，并对数据产生“平滑”效果。高通滤波器会滤除缓慢漂移和偏移，仅提供高频变化。“截止频率”是适当的过渡频率，其上方或下方的数据会被滤除。带通滤波器会拒绝低频和高频数据，仅保留感兴趣频率范围内的数据。

### 传感器融合

传感器融合是指使用多个传感器，以充分发挥每个传感器的优势并减轻其劣势的影响。例如，加速度计可以提供相对准确的“向下”方向测量，但其缺点是永远无法告诉我们设备的东西南北偏航角。然而，指南针可以补充该测量值以提供偏航角。更复杂的传感器融合方法可能是添加集成陀螺仪数据，让应用能够获得比加速度计和指南针更快、噪声更小的变化，但使用加速度计和指南针来减少陀螺仪正常漂移的影响。实际上，应用将主要使用高质量的陀螺仪数据来获取方向信息，但通过不断将其与零漂移的加速度计和指南针数据进行比较，将其“固定”并防止其漂移。

## 滤波器

滤波传感器数据是另一种可用于克服错误数据的技术。以下几节将讨论几种滤波方法。

### 低通滤波

尽管移动设备中的传感器在不断改进，但在许多情况下，应用可能依赖于某种形式的平滑或平均，也称为低通滤波（因为它滤除高频噪声并“通过”低频或缓慢变化的变化）。

如果你只想获取加速度计测量值中的重力分量，请改用 Sensor.TYPE_GRAVITY。这是一个合成传感器，由低通滤波后的加速度计数据组成。使用重力传感器比自己滤波加速度计数据更可取，因为它更简单，并且很可能已针对运行应用的每个设备上的特定加速度计进行了优化。

### 加权平滑

实现低通滤波器以平滑数据的常见方法涉及将最新值与旧平均值进行加权。使用平滑参数（或加权值）a，使得：

(新值) = (上一个值) + x_i * a - (上一个值) * a

换句话说，最后计算的值被加到 x_i（最近收集的值）上，x_i 由 a 加权，然后从总和中减去加权的先前值。如果 a 接近 1，则新值将是 x_i，如果 a 接近 0，则新值不会随计算而改变——这允许 x_i 对新值具有任何所需的影响程度。为了编程目的更简洁，但也许不太易于理解，算法可以写成：

(新平均值) = (上一个值) * (1-a) + x_i * a

或者在 Java 中：

```
float a = 0.1f;

public void onSensorChanged(SensorEvent event) {
  x = event.values[0];
  y = event.values[1];
  z = event.values[2];
  mLowPassX = lowPass(x, mLowPassX);
  mLowPassY = lowPass(y, mLowPassY);
  mLowPassZ = lowPass(z, mLowPassZ);
}

// simple low-pass filter
float lowPass(float current, float last)
{
  return last * (1.0f - a) + current * a;
}
```

a 的值可能需要调整以找到适合应用的最佳值。但是，此处将 a 定义为 0.1，这通常是使用加速度计控制游戏角色时典型采样率的不错选择。如代码片段所示，a = 0 会导致平均值永不改变（最新数据无影响），而 a = 1 会导致平均值每次计算时都等于最新数据点（最新数据完全控制平均值）。0 和 1 之间的值会产生平滑数据。

### 简单移动平均 (SMA)

添加几行代码来计算简单移动平均 (SMA) 可以更好地平滑单个数据点的尖峰。SMA 有时也称为滚动平均或运行平均。这只是找出流中最近 k 个数据值的算术平均值。整数 k 表示平均“窗口”的大小。

在收集 k 个值之前，此方法不起作用。对于前 k-1 个值，可以为平均值提供任意值（例如 0），或者可以推迟 SMA 计算，直到收集了 k 个值。

### 清单 6-2：SMA 实现

```
public class MovingAverage
{
    private float circularBuffer[];
    private float avg;
    private int circularIndex;
    private int count;

    public MovingAverage(int k)
    {
        circularBuffer = new float[k];
        count = 0;
        circularIndex = 0;
        avg = 0;
    }

    /* Get the current moving average. */
    public float getValue()
    {
        return avg;
    }

    public void pushValue(float x)
    {
        if (count++ == 0)
        {
            primeBuffer(x);
        }
        float lastValue = circularBuffer[circularIndex];
        avg = avg + (x - lastValue) / circularBuffer.length;
        circularBuffer[circularIndex] = x;
        circularIndex = nextIndex(circularIndex);
    }

    public long getCount()
    {
        return count;
    }

    private void primeBuffer(float val)
    {
        for (int i = 0; i < circularBuffer.length; ++i)
        {
            circularBuffer[i] = val;
        }
        avg = val;
    }

    private int nextIndex(int curIndex)
    {
        if (curIndex + 1 >= circularBuffer.length)
            return 0;
        return curIndex + 1;
    }
}
```

> 此代码根据 Apache 2.0 许可证提供，来源为 http://code.google.com/p/bigwords。

图 6-2 显示了 SMA 和加权平滑的效果。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_145_0.png)

图 6-2：低通滤波对模拟加速度计数据的影响，适用于加权平滑和 SMA 方法。请注意响应时间和平滑度之间的权衡。还请注意，加权平滑（a = 0.02）在阶跃后具有曲线响应，而 SMA（k = 100）则具有线性响应。

### 选择平滑参数

滤波器的时间常数给出了它将作用的信号持续时间。低通滤波器会滤除远短于时间常数的信号，而高通滤波器会滤除远长于时间常数的信号。先前讨论的第一个低通滤波器的时间常数为，

(新平均值) = (上一个值) * (1 - a) + x_i * a

带有系数 a 和采样周期 dt，为：

\(\tau = \frac{adt}{1-a} \Leftrightarrow a = \frac{\tau}{\tau + dt}\)

如果已知所需的时间常数和采样率，则可以选择滤波常数 a。尽管可以指定传感器的采样率（如第 5 章所述），但 Android 会将请求的采样率视为建议，并不保证传感器数据将以指定速率传送。但是，近似采样率对于我们的目的来说已经足够，因为截止频率也是软限制。

### 平均：平滑度 vs. 响应时间

从图 6-1 可以清楚地看出，选择平滑参数或窗口大小涉及权衡。一方面，较大的平滑参数或窗口大小意味着数据值的突然变化可能需要太长时间才能在移动平均中反映出来；另一方面，应选择足够大的平滑参数和窗口大小，以充分平滑数据。此外，过大的窗口大小可能会因需要更长的计算时间而降低响应时间。较大的窗口大小还意味着，在有足够数据填充窗口之前，应用无法获取读数。因此，如果填充窗口大小所需的数据需要一分钟，那么应用必须等待那么长时间才能获得测量值。

此外，数据值在时间上可能不是均匀分布的，且时间间隔可能因设备而异。因此，在定义合适的窗口大小时，最好平滑在给定时间段内收集的所有数据值，而不仅仅是最后，比如说，20 个值。

### 简单移动中位数 (SMM)

简单移动中位数，不出所料，是最近 k 个数据点的中位数。可以通过按大小对值进行排序并选择最接近中心的值来找到中位数。与 SMA 相比，这对尖锐数据尖峰的容忍度更好——如果数据尖峰比 k 个数据点更窄，它们甚至不会显示出来。另一方面，它编码难度大得多，相对耗费处理器，通常不值得，因此此处未显示。

### 高通滤波

高通滤波器会弱化静态或缓慢变化的背景，并强调高频或瞬态分量。请注意，如果你只想滤除加速度计数据中的恒定向下重力分量并保留高频瞬态变化，请改用 Sensor.TYPE_LINEAR_ACCELERATION。线性加速度传感器是一个合成



由高通滤波后的加速度计数据组成的传感器，并已针对运行您的应用的每个设备上的特定硬件传感器进行了优化。

## 反低通滤波器

执行高通滤波的最简单方法是先进行低通滤波，然后从传感器数据中减去结果。例如，要过滤加速度计数据，可以使用清单 6-3 中的代码分离和调整数据的各个分量。

```
LISTING 6-3: Applies low-pass-filter to sensor data

public void onSensorChanged(SensorEvent event) {
    final float alpha = 0.8;

    gravity[0] = alpha * gravity[0] + (1 - alpha) * event.values[0];
    gravity[1] = alpha * gravity[1] + (1 - alpha) * event.values[1];
    gravity[2] = alpha * gravity[2] + (1 - alpha) * event.values[2];

    linear_acceleration[0] = event.values[0] - gravity[0];
    linear_acceleration[1] = event.values[1] - gravity[1];
    linear_acceleration[2] = event.values[2] - gravity[2];
}
```

> 此代码片段源自 http://developer.android.com/reference/android/hardware/SensorEvent.html，该内容根据 Apache 2.0 许可证提供。

您可以按照“加权平滑”部分中所述选择参数 α。此外，您需要从初始测量值开始，或丢弃使用初始零值的任何初始测量值。一种方法是使用第一个测量值来初始化值。

清单 6-4 显示了高通滤波器的一个简单实现。

```
LISTING 6-4: Applies high-pass filter to sensor data

public void onSensorChanged(SensorEvent event) {
    x = event.values[0];
    y = event.values[1];
    z = event.values[2];

    mHighPassX = highPass(x, mLastX, mHighPassX);
    mHighPassY = highPass(y, mLastY, mHighPassY);
    mHighPassZ = highPass(z, mLastZ, mHighPassZ);

    mLastX = x;
    mLastY = y;
    mLastZ = z;
}

// simple high-pass filter
float highPass(float current, float last, float filtered)
{
    return a * (filtered + current - last);
}
```

要了解其工作原理，请注意，如果存在某些背景偏移量，它将同时出现在当前值和上一个值中，并会被滤除。如果存在缓慢的背景漂移，当前值仍将大约等于上一个值，并会被滤除。但是，如果值发生快速变化，当前值将不等于上一个值，波动将通过滤波器保留下来。

您需要与前一个值保持连接（因此需要 filtered 变量出现在返回语句中），但您也需要 filtered 的贡献随时间消散到零。为了使贡献随时间消散，并且数据在长时间尺度上最终围绕零中心（如高通滤波数据所应），您需要将 filtered 乘以 a，a 是 0 和 1 之间的某个数字。

图 6-3 显示了高通滤波的效果。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_148_0.png)

图 6-3：不同 a 值下模拟加速度计数据的高通滤波效果。请注意，(A) 中的高频震动会通过，但 (A) 和 (B) 中的低频漂移和偏移量不会通过。(C) 和 (D) 给出了 a 的两个极端值以供比较，并与 (A) 和 (B) 分别绘制在单独的图表中以便清晰展示。

## 带通滤波

带通滤波器（或其反向，即带阻滤波器或陷波滤波器）可用于强调（或弱化）某个频率信号，并弱化（或强化）更高和更低的频率。

在其最简单的形式中，并且在大多数 Android 传感器应用中最有用的形式中，它只是低通滤波器和高通滤波器的组合。数据首先被过滤以保留高频分量，然后使用低通平滑滤波器滤除非常高频的噪声。

## 介绍卡尔曼滤波器

卡尔曼滤波器可以提供出色的信号处理结果，但对于除最简单示例以外的所有情况，其实现都很复杂。要使用卡尔曼滤波器，需要事先了解数据源。该算法输入带噪声的测量值、关于测量真实值如何变化的一些预测、可能关于导致系统变化的力的一些知识，卡尔曼滤波器算法可以高效地找到某物真实值的准确估计。卡尔曼滤波器非常灵活，可用于平滑高频噪声或隔离周期信号（例如计步器信号）。

关于该主题已有整本教材编写，而且很容易在线性代数中迷失方向。本章包含一个简单的介绍，以便初步了解卡尔曼滤波器。在此示例中，将处理来自压力传感器（内部 Sensor.TYPE_PRESSURE 或通过 Android 开放配件的外部传感器）的信号。但是，卡尔曼滤波器可以应用于任何传感器的任何信号。

在此示例中，假设当前实际气压约为 1010.0 mbar，正负 0.5 mbar，而压力传感器在真实气压 ±1.5 mbar 的范围内给出均匀随机结果。卡尔曼滤波器选择猜测值和实际测量值的加权平均值。权重由以下公式计算：

```
weight = guess_variance / (guess_variance + sensor_variance);
```

在此示例中，权重计算结果为 0.5 / (0.5 + 1.5) = 0.25。接近 1 的权重意味着可以信任传感器的读数，而接近 0 的值意味着信任猜测值。0.25 的值是合理的，因为传感器方差大于猜测方差，因此应更信任猜测值。

假设压力传感器提供 1011.0 mbar 的测量值。首先计算加权平均值：

```
estimate = guess + weight * (measurement - guess);
```

或等价地：

```
estimate = (1-weight) * guess + weight * measurement;
```

您计算 1010 + 0.25 * (1011 - 1010) = 1010.25 mbar。请注意，此值从 1010 到 1011 mbar 的 25% 处，如预期。

其次，计算 1010.25 mbar 值的置信度：

```
estimate_variance = guess_variance*sensor_variance / (guess_variance+sensor_variance)
```

结果为 0.5 * 1.5 / (0.5 + 1.5) = 0.375 mbar。算法现在猜测气压为 1010.25 ± 0.375 mbar，而传感器指示气压为正负 1.5 mbar。算法现在基本回到了起点，可以再次运行。假设另一次读数为 1010.5 mbar。然后算法再次计算三个量：

```
weight = 0.375 / (0.375 + 1.5) = 0.2
```

```
estimate = 1010.25 + 0.2 * (1010.5 - 1010.25) = 1010.3
```

```
estimate_variance = 0.375 * 1.5 / (0.375 + 1.5) = 0.3
```

因此现在它猜测气压为 1010.3 ± 0.3 mbar。

在实践中，如此简单的示例相比于仅使用低通滤波器平滑数据，优势甚微，并且不包含任何会导致实际气压变化的外部“力”（例如气压漂移，或由于大气潮汐导致的每天两次的气压波动）。然而，它确实提供了关于卡尔曼滤波器如何将测量值与您使用估计值和权重定义的预期物理模型进行比较的见解。完整的解释将填满一本教科书，但如果需要超出简单平滑和简单高通滤波的功能，卡尔曼滤波器将提供最佳结果。

## 使用传感器融合更好地确定方向

多个应用需要知道设备的当前方向。设备的角速度也可能有用，因此问题是将传感器输出映射到这些所需量上（参见图 6-4）。传感器输出可以指示哪个方向是“北”和“下”（从而提供俯仰角、横滚角和偏航角）以及角速度，因此自然而然地认为问题已解决（参见图 6-5）。但是，加速度计和磁罗盘本身带有噪声，结果较差。请注意，如果设备在移动，可以使用 GPS 获取航向，而不是使用磁罗盘——移动汽车中的车载支架设备就是一个很好的例子。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_150_0.png)

## 传感器融合：简单 vs. 专有

自 API 级别 9 起，SensorManager 就有了 getOrientation() 方法，并且有一个“旋转传感器”（由 Sensor.TYPE_ROTATION 引用），允许开发者轻松找到设备的方向（参见第 5 章）。但是，这些合成传感器的实际实现可能因硬件传感器和设备制造商而异。例如，自 2010 年左右以来，包含 Invensense 品牌陀螺仪（以及可能的 Invensense 加速度计）的设备，如 Galaxy Nexus、Samsung Galaxy Tab 10.1 和 HTC EVO 3D，可能还会包含 Invensense 的传感器融合算法。简而言之，这意味着


它们主要从集成陀螺仪数据中获取低噪声的方向数据，但通过不断将该数据与加速度计和罗盘报告的俯仰角、横滚角和偏航角进行比较，来减轻陀螺仪漂移的影响，因为加速度计和罗盘不会漂移。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_151_0.png)

图 6-5：通过直接将传感器输入映射到所需输出来确定方向

## 专有传感器融合

Invensense 的传感器融合算法是专有的——Invensense 作为一家公司与智能手机制造商合作，以实现其传感器和算法——相关操作在产品开发期间幕后进行，因此这些算法不供开发者使用。开发者仅在参与的设备上使用 Sensor.TYPE_ROTATION。旧设备、非参与设备或使用不同品牌陀螺仪（包括当今大多数设备）的设备使用图 6-5 或图 6-6 中描绘的算法来查找方向。然而，API 中存在 SensorManager.getOrientation() 和 Sensor.TYPE_ROTATION，以及 Invensense 方法的成功，意味着其他陀螺仪和 Android 设备制造商将效仿，可比的开源 Android 传感器融合算法可能会推出。这意味着，只要有可能，最好始终使用旋转传感器或 getOrientation()，而不是使用原始加速度计和罗盘数据，这样在未来设备中，您的应用将无需任何额外工作即可使用更出色的传感器融合算法。

SensorManager.getOrientation() 将旋转矩阵作为参数。在 Android API 中，有多种方法可以生成旋转矩阵。但是，对于 getOrientation() 的使用，不应通过将加速度计和磁场传感器的读数传递给 getRotationMatrix() 方法来生成旋转矩阵。避免使用此方法生成旋转矩阵的原因是，方向应相对静态。应用通常想知道手机指向哪个方向，而不考虑手机的任何快速晃动。加速度计的任何读数都会包含设备的晃动。

由于大多数开发者无法使用传感器融合算法，开发者们继续考虑其他方法来确定方向。他们可能天真地期望，如果知道初始方向，通过积分陀螺仪测量值（见图 6-7），就可以计算出任何最终方向。不幸的是，如果陀螺仪在静止时读数并非完美的零（实际上并非如此），这种偏移和漂移会不断累加到计算出的角度上，一两秒钟内可能会产生一个完全不符合物理规律的结果。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_152_0.png)

图 6-6：使用低通滤波器快速粗糙地确定方向

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_152_1.png)

图 6-7：通过积分陀螺仪读数来确定方向

## 简单传感器融合：平衡滤波器

一种名为平衡滤波器或互补滤波器（尽管从技术意义上讲它并不是互补滤波器）的简单传感器融合算法，已由 MIT 的 Shane Colton 推广（见图 6-8）。它通过积分陀螺仪来获取角度，然后对结果进行高通滤波以去除漂移，并将其与平滑后的加速度计和罗盘结果相加。积分后的高通滤波陀螺仪数据与加速度计/罗盘数据以两部分相加为一的方式相加，因此输出是一个单位合理的准确估计值。

对于平衡滤波器，可以调整时间常数来调节响应。时间常数越短，响应越好，但允许通过的加速度噪声也越多。

要了解其工作原理，假设您将最新的陀螺仪数据点（单位为 rad/s）存储在 gyro 中，加速度计的最新角度测量值存储在 angle_acc 中，dt 是从上一个陀螺仪数据到现在的时间。那么您的新角度将使用以下公式计算：

```
angle = b * (angle + gyro*dt) + (1 - b) * angle_acc;
```

例如，您可以先尝试 b = 0.98，因为您希望主要使用陀螺仪数据。您可能还希望使用较快的陀螺仪测量时间 dt，以便在下一次测量之前，陀螺仪的漂移不会超过几度。

平衡滤波器有用且易于实现，但并非理想的传感器融合方法。Invensense 的方法涉及一些巧妙的算法，可能还包含某种形式的卡尔曼滤波器（见图 6-9），并将提供更出色的方向结果。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_153_0.png)

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_153_1.png)

## 摘要

传感器会产生来自不同来源的各种类型的错误。为了使用传感器提供的数据，应用必须能够检测并规避这些错误数据。本章介绍了一些以滤波和传感器融合技术形式处理传感器错误的技术。

了解各种滤波算法之间的差异，将使您能够确定何时使用每种算法合适。例如，高通滤波器和低通滤波器的行为不同，并用于不同场景。能够识别何时使用各种滤波算法和融合技术，是利用传感器提供的数据的重要部分。

此外，了解专有传感器融合技术何时可能被“内置”到现有 Android API 调用中，可以防止作者实现或使用像平衡滤波器这样自制的融合技术。

本章中的方法在解释物理传感器数据的广泛场景中很有用。然而，这些方法也可用于应用正在处理的任何传感器数据。第 7–10 章描述了为各种任务处理不同类型的传感器数据，并在适当时使用本章中描述的算法和概念。

## 确定设备方向

## 本章内容

- 使用重力传感器确定方向
- 使用加速度计和磁强计确定设备方向
- 使用旋转矢量合成传感器确定设备方向
- 使用 OpenGL 执行简单的屏幕绘制

确定设备方向对许多应用都很有用。例如，游戏可以利用设备方向的变化，让人类能够与设备交互并控制设备。人类可以改变设备的方向，应用可以对该方向变化做出反应。用于确定设备方向的传感器在第 5 章中已介绍。本章将更详细地介绍如何有效使用其中一些传感器，并提供一个示例应用以进一步演示其用法。

本章描述的示例应用功能用于确定设备是面朝上还是面朝下。可以使用多种传感器来确定这种性质的设备方向，本章介绍的代码使用多个传感器来检测所需的方向变化。

## 预览示例应用

当设备感知到设备方向发生变化（相对于设备的面）时，本章的示例应用使用文本转语音（TTS）功能宣布设备是面朝上还是面朝下，并在屏幕上显示当前方向。除了当前方向外，应用还在屏幕上显示传感器数据，以便用户查看操作设备如何影响传感器数据。

该应用允许用户选择不同的传感器来检测方向变化，并提供一组单选按钮，用户可以切换这些按钮以选择所需的传感器。




由于音频反馈并不总是方便（尤其是在咖啡馆工作时），该应用还允许用户禁用 TTS 警报，并使用标准 Android 音量键控制其音量。该应用的主屏幕如图 7-1 所示。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_157_0.png)

图 7-1：确定方向屏幕

既然已经讨论了示例应用将执行的操作，本章将继续介绍示例应用如何执行确定设备方向的任务。

## 确定设备方向

如前一节所讨论的，示例应用使用多个不同的传感器来确定设备方向。该应用允许用户选择以下传感器之一来确定设备方向：

- 重力传感器
- 加速度计和磁力计
- 重力传感器和磁力计
- 旋转传感器

你可能会注意到 TYPE_ORIENTATION 传感器缺失。该传感器已被弃用，因此不会在示例应用中使用。

接下来的几个节将讨论列出的每个传感器将如何使用。

### 重力传感器

使用重力传感器（API 级别 9 及更高版本可用）来确定设备是面朝上还是面朝下，可以是本章中讨论的较简单的方法之一。但是，它提供的关于设备整体方向的数据较少。重力传感器会产生作用在 X、Y 和 Z 轴上的重力。请参阅图 5-4，了解 X、Y 和 Z 轴相对于 Android 设备的定义方式。

关于图 5-4 的一个重要说明是，描绘的是处于默认方向的设备。手机的默认方向是竖屏，但大多数平板电脑并非如此。但是，即使对于默认方向为横屏的设备，轴的方向仍然是 Y 轴向上，X 轴向右，Z 轴指向屏幕外。

从图 5-4 可以看出，要确定设备是面朝上还是面朝下，需要考虑 Z 轴的值。Z 轴的箭头指示正值的方向。因此，当设备面朝上时，值为正；当设备面朝下时，值为负。

重力传感器的大小由作用于设备的重力定义。从技术上讲，这取决于设备所在的位置。设备很可能位于地球上，那里的重力约为 9.8 m/sec²。因此，当设备面朝上放在桌子上时，重力传感器应在 Z 轴上报告 9.8 的大小。当设备面朝下放在桌子上时，重力传感器应在 Z 轴上报告 -9.8 的大小。

如第 5 章所讨论的，传感器报告的值会受到噪声影响，因此使用传感器的代码在尝试确定设备方向时需要考虑噪声。对于重力传感器的此类应用，这意味着当设备面朝上或面朝下放置时报告的值不会正好是 9.8 和 -9.8 m/sec²。此外，硬件偏移也可能阻止传感器报告 9.8 m/sec² 的值。

### 加速度计和磁力计

加速度计和磁力计可以一起用于确定设备方向。这两个传感器提供的数据可以通过调用 SensorManager.getRotationMatrix() 生成旋转矩阵。然后可以将生成的旋转矩阵传递给 SensorManager.getOrientation()，它将计算围绕 X、Y 和 Z 轴的旋转。

如第 5 章中所述，附近的磁铁可能会影响磁力计。磁力计也可能非常嘈杂且可能未正确校准。所有这些情况都可能导致错误的传感器数据。

SensorManager.getOrientation() 调用的输出是一个包含设备方位角、俯仰角和横滚角的值列表。请参阅图 5-9，了解 SensorManager.getOrientation() 调用中地球轴的定义方式。

在图 5-9 中，方位角是 Z 轴，俯仰角是 X 轴，横滚角是 Y 轴。要确定设备是面朝上还是面朝下，只需考虑 X 和 Y 轴（俯仰角和横滚角值）。Z 轴（方位角）给出设备顶部相对于北方的方向。虽然这可能有用，但该应用不关心该方向。

X 轴的值指示设备围绕其短边向上或向下旋转的程度。因为设备需要平放才被视为面朝上或面朝下位置，所以代码会查找小值。π/2 弧度或 –π/2 弧度的值表示设备分别正垂直于地面立在其顶部或底部。

同样，Y 轴的值指示设备是否正立在其一条长边上。–π/2 弧度的值表示设备正垂直于地面立在其左边缘，π/2 弧度的值表示设备正垂直于地面立在其右侧。0 或 –π 的值表示设备正平放。

对于此应用，只有当设备相对平放在表面上时，才被视为处于面朝上或面朝下位置。因此，面朝上时俯仰角需要为 0 弧度，横滚角需要为 0 弧度；面朝下时横滚角需要为 π 弧度。再次强调，用于计算的传感器会受到噪声影响，应用需要考虑这一点。

虽然加速度计提供的值可以用于生成可输入到 SensorManager.getRotationMatrix() 的旋转矩阵，但加速度计数据可能不是最佳选择。这是因为方向应该是相对静态的，这意味着应用通常想知道手机指向哪个方向，而不考虑手机的任何快速晃动。因此，与其使用会包含这种快速晃动的加速度计，不如使用重力传感器可能是更好的选择，因为它可以隔离手机的整体方向。

### 重力传感器和磁力计

使用重力传感器和磁力计传感器来确定方向与使用加速度计和磁力计类似。在两种情况下，都会通过调用 SensorManager.getRotationMatrix() 生成旋转矩阵，并将生成的旋转矩阵传递给 SensorManager.getOrientation()。唯一的区别是，来自重力传感器的值被传递给 SensorManager.getRotationMatrix() 调用，而不是来自加速度计的值。

### 旋转矢量

如第 5 章所讨论的，旋转矢量传感器是一种合成传感器，它利用加速度计、磁力计，以及可能的陀螺仪来生成设备方向信息。由于旋转矢量传感器使用的原始传感器，其输出可以与前一节讨论的加速度计和磁力计的输出以非常相似的方式使用。从传感器返回的旋转矢量可以通过调用 SensorManager.getRotationMatrixFromVector() 转换为旋转矩阵，然后将生成的旋转矩阵传递给 SensorManager.getOrientation()。

使用旋转矢量通常比使用加速度计和磁力计来确定设备方向更简单。旋转矢量合成传感器隐藏了使用多个传感器共同生成传递给 SensorManager.getOrientation() 所需旋转矩阵数据的一些复杂性。因此，通常更倾向于使用旋转矢量合成传感器，而不是加速度计和磁力计，来确定设备方向。

虽然 SensorManager.getOrientation() 生成的角度可以是设备旋转的一种方便表示，但存在相关限制。旋转的欧几里得表示可能不


适用于可能出现万向锁等问题的更复杂的应用。由于这些限制，使用四元数表示当前旋转可能更可取。对于此类情况，可以使用 SensorManager.getQuaternionFromVector() 生成四元数表示。

## 实现详情

现在是时候深入了解应用的更多实现细节了。示例应用中这部分的实现完全位于 DetermineOrientationActivity 中。

DetermineOrientationActivity 使用的布局向用户展示了一组单选按钮，并在屏幕上显示所选传感器返回的数据。清单 7-1 显示了该活动的布局。

### 清单 7-1: DetermineOrientationActivity 的布局

```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical" >

<RadioGroup android:id="@+id/sensorSelector"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_weight="wrap_content"
    android:layout_alignParentTop="true" >

<RadioButton android:id="@+id/gravitySensor"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/gravitySensorLabel"
    android:checked="true"
    android:onClick="onSensorSelectorClick" />

<RadioButton android:id="@+id/accelerometerMagnetometer"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/accelerometerMagnetometerLabel"
    android:checked="false"
    android:onClick="onSensorSelectorClick" />

<RadioButton android:id="@+id/gravityMagnetometer"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/gravityMagnetometerLabel"
    android:checked="false"
    android:onClick="onSensorSelectorClick" />

<RadioButton android:id="@+id/rotationVector"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/rotationVectorLabel"
    android:checked="false"
    android:onClick="onSensorSelectorClick" />
</RadioGroup>

<ToggleButton android:id="@+id/ttsNotificationsToggleButton"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/speakOrientationLabel"
    android:checked="true"
    android:layout_below="@id/sensorSelector"
    android:textOn="@string/ttsNotificationsOn"
    android:textOff="@string/ttsNotificationsOff"
    android:onClick="onTtsNotificationsToggleButtonClicked" />

<TextView android:id="@+id/selectedSensorLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/selectedSensorLabel"
    android:layout_below="@id/ttsNotificationsToggleButton"
    android:layout_marginRight="5dip" />

<TextView android:id="@+id/selectedSensorValue"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_toRightOf="@id/selectedSensorLabel"
    android:layout_alignTop="@id/selectedSensorLabel"
    android:layout_alignBottom="@id/selectedSensorLabel" />

<TextView android:id="@+id/orientationLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/orientationLabel"
    android:layout_below="@id/selectedSensorValue"
    android:layout_marginRight="5dip" />

<TextView android:id="@+id/orientationValue"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_toRightOf="@id/orientationLabel"
    android:layout_alignTop="@id/orientationLabel"
    android:layout_alignBottom="@id/orientationLabel" />

<TextView android:id="@+id/sensorXLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_below="@id/orientationValue"
    android:layout_marginRight="5dip" />

<TextView android:id="@+id/sensorXValue"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_toRightOf="@id/sensorXLabel"
    android:layout_alignTop="@id/sensorXLabel"
    android:layout_alignBottom="@id/sensorXLabel" />

<TextView android:id="@+id/sensorYLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_below="@id/sensorXLabel"
    android:layout_marginRight="5dip" />
<TextView android:id="@+id/sensorYValue"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_toRightOf="@id/sensorYLabel"
    android:layout_alignTop="@id/sensorYLabel"
    android:layout_alignBottom="@id/sensorYLabel" />
<TextView android:id="@+id/sensorZLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_below="@id/sensorYLabel"
    android:layout_marginRight="5dip" />
<TextView android:id="@+id/sensorZValue"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_toRightOf="@id/sensorZLabel"
    android:layout_alignTop="@id/sensorZLabel"
    android:layout_alignBottom="@id/sensorZLabel" />
</RelativeLayout>
```

DetermineOrientationActivity 需要执行的初始化步骤如下：

- 获取 SensorManager 的引用
- 初始化文本转语音功能（用于向用户通知设备的方向）

与大多数活动一样，此操作在 DetermineOrientationActivity.onCreate() 中完成，如清单 7-2 所示。

### 清单 7-2: DetermineOrientationActivity.onCreate()

```
@Override
protected void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    super.setContentView(R.layout.determine_orientation);

    // Keep the screen on so that changes in orientation can be easily
    // observed
    getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);

    // Set up stream to use for Text-To-Speech
    ttsParams = new HashMap<String, String>();
    ttsParams.put(Engine.KEY_PARAM_STREAM, String.valueOf(TTS_STREAM));

    // Set the volume control to use the same stream as TTS which allows
    // the user to easily adjust the TTS volume
    this.setVolumeControlStream(TTS_STREAM);

    // Get a reference to the sensor service
    sensorManager = (SensorManager)getSystemService(SENSOR_SERVICE);

    // Initialize references to the UI views that will be updated in the
    // code
    selector = (RadioGroup) findViewById(R.id.sensorSelector);
    sensorSelectorValue = (TextView) findViewById(R.id.sensorSelectorValue);
    sensorXLabel = (TextView) findViewById(R.id.sensorXLabel);
    sensorYLabel = (TextView) findViewById(R.id.sensorYLabel);
    sensorZLabel = (TextView) findViewById(R.id.sensorZLabel);
    sensorXValue = (TextView) findViewById(R.id.sensorXValue);
    sensorYValue = (TextView) findViewById(R.id.sensorYValue);
    sensorZValue = (TextView) findViewById(R.id.sensorZValue);
    ttsNotificationsToggleButton =
        (ToggleButton) findViewById(R.id.ttsNotificationsToggleButton);

    // Retrieve stored preferences
    preferences = getPreferences(MODE_PRIVATE);
    ttsNotifications =
        preferences.getBoolean(TTS_NOTIFICATION_PREFERENCES_KEY, true);
}
```

初始化完成后，下一步是根据用户的偏好设置注册相应的传感器。回顾图 7-1，用户可以切换用于确定设备方向的方法。代码需要根据用户的选择注册相应的传感器事件。`determineOrientationActivity.updateSelectedSensor()` 方法负责根据用户的选择启用和禁用相应的传感器。该方法既从 `determineOrientationActivity.onResume()` 中调用，也从处理单选按钮单击的代码中调用。清单 7-3 显示了 `updateSelectedSensor()` 方法的实现。

### 清单 7-3: DetermineOrientationActivity.updateSelectedSensor()

```
private void updateSelectedSensor()
{
    // Clear any current registrations
    sensorManager.unregisterListener(this);

    // Determine which radio button is currently selected and enable the
    // appropriate sensors
    selectedSensorId = sensorSelector.getCheckedRadioButtonId();
    if (selectedSensorId == R.id.accelerometerMagnetometer)
    {

```





```
sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER),
        RATE);

sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD),
        RATE);
}
else if (selectedSensorId == R.id.gravityMagnetometer)
{
    sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY),
        RATE);

    sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD),
        RATE);
}
else if ((selectedSensorId == R.id.gravitySensor))
{
    sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY),
        RATE);
}
else
{
    sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR),
        RATE);
}

// Update the label with the currently selected sensor
RadioButton selectedSensorRadioButton =
        (RadioButton) findViewById(selectedSensorId);
selectedSensorValue.setText(selectedSensorRadioButton.getText());
}
```

代码片段 DetermineOrientationActivity.java

请注意，该方法首先会调用 `SensorManager.unregister()` 来关闭可能已注册的任何传感器更新。这样做是为了让用户可以随心所欲地更改确定方向所使用的方法，并且应用会做出适当响应。

由于 `updateSelectedSensor()` 注册了 `DetermineOrientationActivity` 的当前实例，该类必须实现 `SensorEventListener`，并包含 `onSensorChanged()` 和 `onAccuracyChanged()` 的实现。

此确定设备方向的实现不使用传感器精度，因此 `onAccuracyChanged()` 的实现除了一条日志注释外保持空白。

`onSensorChanged()` 方法必须处理来自多个不同传感器的 `SensorEvent`。实际接收到的传感器数据取决于用户的选择。因为当用户选择不同的传感器时会更新传感器注册，所以 `onSensorChanged()` 方法无需关心用户的选择。该方法只会接收相关的传感器数据。

传感器数据位于 `SensorEvent.values` 数组中。由于数据可能根据生成它的传感器表示不同的量，因此 `onSensorChanged()` 必须先确定数据的来源，然后才能确定如何处理数据。

## 处理重力传感器数据

对于重力传感器，`SensorEvent.values` 数组分别在数组的第零、第一和第二个位置包含作用于 X、Y 和 Z 轴上的重力大小。由于 Z 轴穿过设备屏幕并从设备背面延伸出去，因此代码需要使用数组中的第三个值（偏移量 2）。当设备背面朝下放置时，作用于 Z 轴上的重力应等于 1 G（9.8 m/sec²），该值存储在常量 `SensorManager.STANDARD_GRAVITY` 中。当手机正面朝下放置时，Z 轴上的重力应为 –1 * `SensorManager.STANDARD_GRAVITY`（–9.8 m/sec²）。但是，请记住传感器确实会产生相当多的噪声，导致传感器报告的实际值波动。为应对噪声，该应用使用 `SensorManager.STANDARD_GRAVITY/2` 的值作为判断设备是正面朝上还是正面朝下的阈值。这还带来了额外的好处，即用户无需将设备完全平行于地面即可触发正面朝上和正面朝下的处理程序，使用户更容易触发这些操作。

处理重力传感器数据的代码片段在清单 7-4 中显示。

```
LISTING 7-4: Determining orientation with the gravity sensor
private static final double GRAVITY_THRESHOLD =
SensorManager.STANDARD_GRAVITY / 2;
...
case Sensor.TYPE_GRAVITY:
...
if (event.values[2] >= GRAVITY_THRESHOLD)
{
onFaceUp();
}
else if (event.values[2] <= (GRAVITY_THRESHOLD * -1))
{
onFaceDown();
}
...
break;
...
code snippet DetermineOrientationActivity.java
```

## 处理加速度计和磁场数据

来自加速度计和磁传感器的值将传递给 `SensorManager.getRotationMatrix()` 以生成旋转矩阵，该矩阵作为输入传递给 `SensorManager.getOrientation()` 以生成设备方向。

由于确定设备方向需要两组值，`DetermineOrientationActivity` 将两个传感器的最新值数组作为类的成员数据进行维护。在读取可能在下一次调用 `onSensorChanged()` 之前未被消耗的传感器数据时，重要的是复制 `event.values`，而不仅仅是分配另一个引用。这是因为应用代码不“拥有” `SensorEvent`，无法确定值不会被更改。克隆 `event.values` 数组可确保应用代码即使在被 Android 覆盖的情况下，也能保留传递给 `onSensorChanged()` 的 `event.values` 数组的值。

当 `onSensorChanged()` 使用来自加速度计或磁传感器的更新传感器信息被调用时，该方法会更新正确的成员数据，并通过调用 `generateRotationMatrix()` 生成旋转矩阵。计算出旋转矩阵后，将其传递给 `determineOrientation()`，后者计算方向。依赖于两个不同来源的传感器数据会使使用 `SensorManager.getOrientation()` 不如使用来自单个传感器（例如重力传感器）的数据来检测简单的设备方向变化那么方便。

清单 7-5 显示了 `generateRotationMatrix()` 的实现。该方法仅在两组值都已填充传感器数据时，才使用最新的加速度计和磁力计值来计算旋转矩阵。

```
LISTING 7-5: generateRotationMatrix()

private float[] generateRotationMatrix()
{
    float[] rotationMatrix = null;

    if (accelerationValues != null && magneticValues != null)
    {
        rotationMatrix = new float[16];
        boolean rotationMatrixGenerated =
        SensorManager.getRotationMatrix(rotationMatrix,
        null,
        accelerationValues,
        magneticValues);

        if (!rotationMatrixGenerated)
        {
            Log.w(TAG, getString(R.string.rotationMatrixGenFailureMessage));
            rotationMatrix = null;
        }
    }

    return rotationMatrix;
}
```

在验证 `accelerationValues` 和 `magneticValues`（在 `onSensorChanged()` 中更新）非空后，`generateRotationMatrix()` 将加速度和磁场值数组传递给 `SensorManager.getRotationMatrix()`。对加速度和磁场值进行初始空检查可确保两者都已在 `onSensorChanged()` 中更新，这意味着该类已从两个传感器接收到数据。对 `SensorManager.getRotationMatrix()` 的调用采用四个参数。前两个参数是保存计算出的旋转矩阵和倾斜矩阵的浮点数组。对于此应用，倾斜矩阵（参数二）传递 `null`，因为不需要这些值。第三和第四个参数是在 `onSensorChanged()` 方法中设置的加速度和磁场值。

`getRotationMatrix()` 调用返回后，作为第一个参数传递的数组将包含可用于计算设备方向的旋转矩阵。检查 `getRotationMatrix()` 的返回值是良好的做法。如果返回 `false`，则输出数组将保持不变。

## 处理旋转向量数据

来自旋转向量传感器的传感器数据的处理方式与来自加速度计和磁力计的数据大致相同。主要区别在于只使用一个传感器，从而无需保留克隆的成员数据，并且旋转矩阵的生成方式不同。

处理加速度计以及重力和磁场传感器的 `SensorEvent` 的 `onSensorChanged()` 的完整实现如清单 7-6 所示。

```
LISTING 7-6: DetermineOrientationActivity.onSensorChanged()

@Override
public void onSensorChanged(SensorEvent event)
{
    float[] rotationMatrix;

    switch (event.sensor.getType())
    {
        case Sensor.TYPE_GRAVITY:
            sensorXLabel.setText(R.string.xAxisLabel);
            sensorXValue.setText(String.valueOf(event.values[0]));

            sensorYLabel.setText(R.string.yAxisLabel);
            sensorYValue.setText(String.valueOf(event.values[1]));

            sensorZLabel.setText(R.string.zAxisLabel);
            sensorZValue.setText(String.valueOf(event.values[2]));

            sensorRLabel.setVisibility(View.VISIBLE);
            sensorValue.setVisibility(View.VISIBLE);
            sensorZLabel.setVisibility(View.VISIBLE);
            sensorZValue.setVisibility(View.VISIBLE);

            if (selectedSensorId == R.id.gravitySensor)
            {
                if (event.values[2] >= GRAVITY_THRESHOLD)
                {
```





onFaceUp();
}
else if (event.values[2] < (GRAVITY_THRESHOLD * -1))
{
    onFaceDown();
}
}
else
{
    accelerationValues = event.values.clone();
    rotationMatrix = generateRotationMatrix();

    if (rotationMatrix != null)
    {
        determineOrientation(rotationMatrix);
    }
}

break;
case Sensor.TYPE_ACCELEROMETER:
    accelerationValues = event.values.clone();
    rotationMatrix = generateRotationMatrix();

    if (rotationMatrix != null)
    {
        determineOrientation(rotationMatrix);
    }

    break;
case Sensor.TYPE_MAGNETIC_FIELD:
    magneticValues = event.values.clone();
    rotationMatrix = generateRotationMatrix();

    if (rotationMatrix != null)
    {
        determineOrientation(rotationMatrix);
    }

    break;
case Sensor.TYPE_ROTATION_VECTOR:

    rotationMatrix = new float[16];
    SensorManager.getRotationMatrixFromVector(rotationMatrix,
            event.values);
    determineOrientation(rotationMatrix);
    break;
}
```

代码片段 DetermineOrientationActivity.java

当用户切换加速度计和磁力计或旋转矢量传感器时，会调用 determineOrientation() 来从给定的旋转矩阵计算方向。清单 7-7 显示了 determineOrientation() 的实现。

### 清单 7-7: DetermineOrientationActivity.determineOrientation()

```
private void determineOrientation(float[] rotationMatrix)
{
    float[] orientationValues = new float[3];
    SensorManager.getOrientation(rotationMatrix, orientationValues);

    double azimuth = Math.toDegrees(orientationValues[0]);
    double pitch = Math.toDegrees(orientationValues[1]);
    double roll = Math.toDegrees(orientationValues[2]);

    sensorXLabel.setText(R.string.azimuthLabel);
    sensorXValue.setText(String.valueOf(azimuth));

    sensorYLabel.setText(R.string.pitchLabel);
    sensorYValue.setText(String.valueOf(pitch));

    sensorZLabel.setText(R.string.rollLabel);
    sensorZValue.setText(String.valueOf(roll));

    sensorYLabel.setVisibility(View.VISIBLE);
    sensorValue.setVisibility(View.VISIBLE);
    sensorZLabel.setVisibility(View.VISIBLE);
    sensorZValue.setVisibility(View.VISIBLE);

    if (pitch <= 10)
    {
        if (Math.abs(roll) >= 170)
        {
            onFaceDown();
        }
        else if (Math.abs(roll) <= 10)
        {
            onFaceUp();
        }
    }
}
```

代码片段 DetermineOrientationActivity.java

SensorManager.getOrientation() 接受两个参数：一个包含旋转矩阵的 float[]，以及一个第二个 float[]，该数组在方法返回时将包含计算出的值。调用返回后，应用便拥有确定设备方向所需的值。

由 SensorManager.getOrientation() 调用填充的 float[] 在数组的槽位 0、1 和 2 中分别包含方位角、俯仰角和滚转角。这些值全部以弧度表示。主要为了显示目的，应用会通过调用 Math.toDegrees() 将值转换为角度。转换后的值将写入 UI 视图，以便用户在更改设备方向时可以看到值的变化。转换后的值还将用于确定设备是面朝上还是面朝下。

如前所述，确定设备是面朝上还是面朝下所需的唯一值是俯仰角和滚转角。如果设备垂直于地面，俯仰角应为零。然而，与重力传感器一样，传感器的噪声必须纳入算法中。此外，扩大面朝上处理程序和面朝下处理程序被调用的窗口可能是可取的，以便用户可以轻松触发处理程序。因此，在处理俯仰角值时使用 10 度的俯仰角阈值。另外，由于此应用不关心设备向哪个方向倾斜，因此使用俯仰角的绝对值。

出于类似原因，滚转角的阈值也是 10 度。这意味着当滚转角的绝对值小于或等于 10 度时，设备可以被视为面朝上。当滚转角的绝对值大于或等于 170 度时，设备可以被视为面朝下。

前面的部分解释了如何接收用于确定设备方向的传感器数据，以及如何对其进行处理以确定设备是面朝上还是面朝下。剩下的唯一事情是在方向发生变化时通知用户。`DetermineOrientationActivity` 包含两个方法，`onFaceDown()` 和 `onFaceUp()`，当设备方向改变时会调用它们。

## 通知用户方向变化

一旦应用确定设备是面朝上还是面朝下，它就会使用文本转语音（TTS）来提醒用户。这使用户无需查看屏幕即可轻松收到方向变化的提醒。其他更常见的用例可能会让处理程序禁用铃声或启用/禁用其他设备功能。朗读方向只是让用户更轻松地操作应用。清单 7-8 显示了 `onFaceUp()` 和 `onFaceDown()` 的实现。

### 清单 7-8: onFaceUp() 和 onFaceDown()

```
/**
 * Handler for device being face up.
 */
private void onFaceUp()
{
    if (isFaceUp)
    {
        if (tts != null && ttsNotificationsToggleButton.isChecked())
        {
            tts.speak(getString(R.string.faceUpText),
                    TextToSpeech.QUEUE_FLUSH,
                    ttsParams);
        }

        orientationValue.setText(R.string.faceUpText);
        isFaceUp = true;
    }
}

/**
 * Handler for device being face down.
 */
```

### 清单 7-8（续）

```
private void onFaceDown()
{
    if (isFaceUp)
    {
        if (tts != null && ttsNotificationsToggleButton.isChecked())
        {
            tts.speak(getString(R.string.faceDownText),
            TextToSpeech.QUEUE_FLUSH,
            ttsParams);
        }

        orientationValue.setText(R.string.faceDownText);
        isFaceUp = false;
    }
}
```

代码片段 DetermineOrientationActivity.java

迄今为止，仅讨论了 DetermineOrientationActivity 中涉及 Android 传感器数据初始化的部分。该活动还有一些其他技巧，用于保持屏幕常亮并允许音量按钮控制 TTS 输出流的音量。由于这些内容超出了 Android 传感器讨论的范围，本章未解释该代码。

为了支持 TTS 的使用，DetermineOrientationActivity 继承自 SpeechRecognizingAndSpeakingActivity，这使得 DetermineOrientationActivity 可以轻松支持多种语言。SpeechRecognitionAndSpeechActivity 在第 18 章中讨论。

清单 7-9 显示了 DetermineOrientationActivity 的完整实现。

### 清单 7-9: DetermineOrientationActivity 的完整实现

```
public class DetermineOrientationActivity
        extends SpeechRecognizingAndSpeakingActivity implements
        SensorEventListener
{
    private static final String TAG = "DetermineOrientationActivity";
    private static final int RATES = SensorManager.SENSOR_DELAY_NORMAL;
    private static final int TTS_STREAM = AudioManager.STREAM_NOTIFICATION;
    private static final String TTS_NOTIFICATION_PREFERENCES_KEY =
            "TTS_NOTIFICATION_PREFERENCES_KEY";
    private static final double GRAVITY_THRESHOLD =
            SensorManager.STANDARD_GRAVITY / 2;

    private SensorManager sensorManager;
    private float[] accelerationValues;
    private float[] magneticValues;
    private TextToSpeech tts;
    private Boolean isSpeaking;
    private Boolean isFaceUp;
    private RadioGroup sensorSelector;
    private TextView selectedSensorValue;
    private TextView orientationValue;
    private TextView sensorXLabel;
    private TextView sensorXValue;
    private TextView sensorYLabel;
    private TextView sensorYValue;
    private TextView sensorZLabel;
    private TextView sensorZValue;
    private TextView sensor2Label;
    private TextView sensor2Value;
    ToggleButton ttsNotificationsToggleButton;
    private SharedPreferences preferences;
    private boolean ttsNotifications;
    private int selectedSensorId;

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
        super.setContentView(R.layout.determine_orientation);

        // Keep the screen on so that changes in orientation can be easily
        // observed
        getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);

        // Set up stream to use for Text-To-Speech
        ttsParams = new HashMap<String, String>();
        ttsParams.put(Engine.KEY_PARAM_STREAM,
        String.valueOf(TTS_STREAM));

        // Set the volume control to use the same stream as TTS which allows
        // the user to easily adjust the TTS volume
        this.setVolumeControlStream(TTS_STREAM);

        // Get a reference to the sensor service
        sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);

        // Initialize references to the UI views that will be updated in the
        // code
        sensorSelector = (RadioGroup) findViewById(R.id.sensorSelector);
        selectedSensorValue = (TextView) findViewById(R.id.selectedSensorValue);
        orientationValue = (TextView) findViewById(R.id.orientationValue);
        sensorXLabel = (TextView) findViewById(R.id.sensorXLabel);
        sensorXValue = (TextView) findViewById(R.id.sensorXValue);
        sensorYLabel = (TextView) findViewById(R.id.sensorYLabel);
        sensorYValue = (TextView) findViewById(R.id.sensorYValue);
        sensorZLabel = (TextView) findViewById(R.id.sensorZLabel);
        sensorZValue = (TextView) findViewById(R.id.sensorZValue);
        sensor2Value = (TextView) findViewById(R.id.sensor2Value);
        ttsNotificationsToggleButton =
        (ToggleButton) findViewById(R.id.ttsNotificationsToggleButton);

        // Retrieve stored preferences
        preferences = getPreferences(MODE_PRIVATE);
        ttsNotifications =
        preferences.getBoolean(TTS_NOTIFICATION_PREFERENCES_KEY, true);
    }
}




## LISTING 7-9（续）

```java
@Override
protected void onResume()
{
    super.onResume();

    ttsNotificationsToggleButton.setChecked(ttsNotifications);
    updateSelectedSensor();
}

@Override
protected void onPause()
{
    super.onPause();

    // Unregister updates from sensors
    sensorManager.unregisterListener(this);

    // Shutdown TTS facility
    if (tts != null)
        tts.shutdown();
}

@Override
public void onSensorChanged(SensorEvent event)
{
    float[] rotationMatrix;

    switch (event.sensor.getType())
    {
        case Sensor.TYPE_GRAVITY:
            sensorLabel.setText(R.string.xAxisLabel);
            sensorValue.setText(String.valueOf(event.values[0]));

            sensorYLabel.setText(R.string.yAxisLabel);
            sensorYValue.setText(String.valueOf(event.values[1]));

            sensorZLabel.setText(R.string.zAxisLabel);
            sensorZValue.setText(String.valueOf(event.values[2]));

            sensorLabel.setVisibility(View.VISIBLE);
            sensorValue.setVisibility(View.VISIBLE);
            sensorYLabel.setVisibility(View.VISIBLE);
            sensorYValue.setVisibility(View.VISIBLE);
            sensorZLabel.setVisibility(View.VISIBLE);
            sensorZValue.setVisibility(View.VISIBLE);

            if (selectedSensorId == R.id.gravitySensor)
            {
                if (event.values[2] >= GRAVITY_THRESHOLD)
                    onFaceUp();
            }
            else if (event.values[2] <= (GRAVITY_THRESHOLD * -1))
            {
                onFaceDown();
            }
            break;
        case Sensor.TYPE_ACCELEROMETER:
            accelerationValues = event.values.clone();
            rotationMatrix = generateRotationMatrix();

            if (rotationMatrix != null)
            {
                determineOrientation(rotationMatrix);
            }
            break;
        case Sensor.TYPE_MAGNETIC_FIELD:
            magneticValues = event.values.clone();
            rotationMatrix = generateRotationMatrix();

            if (rotationMatrix != null)
            {
                determineOrientation(rotationMatrix);
            }
            break;
        case Sensor.TYPE_ROTATION_VECTOR:
            rotationMatrix = new float[16];
            SensorManager.getRotationMatrixFromVector(rotationMatrix,
                    event.values);
            determineOrientation(rotationMatrix);
            break;
    }
}

@Override
public void onAccuracyChanged(Sensor sensor, int accuracy)
{
    Log.d(TAG,
            String.format("Accuracy for sensor %s = %d",
                    sensor.getName(), accuracy));
}

private float[] generateRotationMatrix()
{
    float[] rotationMatrix = null;

    if (accelerationValues != null && magneticValues != null)
    {
        rotationMatrix = new float[16];
        boolean rotationMatrixGenerated =
        SensorManager.getRotationMatrix(rotationMatrix,
        null,
        accelerationValues,
        magneticValues);

        if (!rotationMatrixGenerated)
        {
            Log.w(TAG, getString(R.string.rotationMatrixXGenFailureMessage));
            rotationMatrix = null;
        }
    }

    return rotationMatrix;
}

private void determineOrientation(float[] rotationMatrix)
{
    float[] orientationValues = new float[3];
    SensorManager.getOrientation(rotationMatrix, orientationValues);

    double azimuth = Math.toDegrees(orientationValues[0]);
    double pitch = Math.toDegrees(orientationValues[1]);
    double roll = Math.toDegrees(orientationValues[2]);

    sensorXLabel.setText(R.string.azimuthLabel);
    sensorValue.setText(String.valueOf(azimuth));

    sensorYLabel.setText(R.string.pitchLabel);
    sensorValue.setText(String.valueOf(pitch));

    sensorZLabel.setText(R.string.rollLabel);
    sensorValue.setText(String.valueOf(roll));

    sensorXLabel.setVisibility(View.VISIBLE);
    sensorValue.setVisibility(View.VISIBLE);
    sensorYLabel.setVisibility(View.VISIBLE);
    sensorValue.setVisibility(View.VISIBLE);
    sensorZLabel.setVisibility(View.VISIBLE);
    sensorValue.setVisibility(View.VISIBLE);

    if (pitch < 10)
    {
        if (Math.abs(roll) > 170)
        {
            onFaceDown();
        }
    }
    else if (Math.abs(roll) <= 10)
    {
        onFaceUp();
    }
}

private void onFaceUp()
{
    if (!isFaceUp)
    {
        if (tts != null && ttsNotificationsToggleButton.isChecked())
        {
            tts.speak(getString(R.string.faceUpText),
            TextToSpeech.QUEUE_FLUSH,
            ttsParams);
        }

        orientationValue.setText(R.string.faceUpText);
        isFaceUp = true;
    }
}

private void onFaceDown()
{
    if (isFaceUp)
    {
        if (tts != null && ttsNotificationsToggleButton.isChecked())
        {
            tts.speak(getString(R.string.faceDownText),
            TextToSpeech.QUEUE_FLUSH,
            ttsParams);
        }

        orientationValue.setText(R.string.faceDownText);
        isFaceUp = false;
    }
}

private void updateSelectedSensor()
{
    // Clear any current registrations
    sensorManager.unregisterListener(this);

    // Determine which radio button is currently selected and enable the
    // appropriate sensors
    selectedSensorId = sensorSelector.getCheckedRadioButtonId();
    if (selectedSensorId == R.id.accelerometerMagnetometer)
    {
        sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER),
        RATE);

        sensorManager.registerListener(this,
        sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD),
        RATE);
    }

    else if (selectedSensorId == R.id.gravityMagnetometer)
    {
        sensorManager.registerListener(this,
                sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY),
                RATE);

        sensorManager.registerListener(this,
                sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD),
                RATE);
    }

    else if (selectedSensorId == R.id.gravitySensor)
    {
        sensorManager.registerListener(this,
                sensorManager.getDefaultSensor(Sensor.TYPE_GRAVITY),
                RATE);
    }

    else
    {
        sensorManager.registerListener(this,
                sensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR),
                RATE);
    }

    // Update the label with the currently selected sensor
    RadioButton selectedSensorRadioButton =
            (RadioButton) findViewById(selectedSensorId);
    selectedSensorValue.setText(selectedSensorRadioButton.getText());
}

public void onSensorSelectorClick(View view)
{
    updateSelectedSensor();
}

public void onTtsNotificationsToggleButtonClicked(View view)
{
    ttsNotifications = ((ToggleButton) view).isChecked();
    preferences.edit()
            .putBoolean(TTS_NOTIFICATION_PREFERENCES_KEY, ttsNotifications)
            .commit();
}

@Override
public void onSuccessfulInit(TextToSpeech tts)
{
    super.onSuccessfulInit(tts);
    this.tts = tts;
}

@Override
protected void receiveWhatWasHeard(List<String> heard,
    float[] confidenceScores)
{
    // no-op
}
```

代码片段 DetermineOrientationActivity.java

## 北向查找器

北向查找器应用演示了如何使用旋转矢量传感器实现增强现实应用，以及如何使用 OpenGL 更改屏幕颜色。当后置摄像头朝向北偏 20 度以内时，应用会将屏幕颜色从红色更改为绿色。因为应用知道用户将摄像头朝向哪个方向，它可以添加摄像头视图或其他叠加层，从而构建一个完整的增强现实应用。

获取正确的方向需要两个步骤：获取设备的旋转矢量，并将旋转矢量的坐标重新映射到摄像头的轴上。onSensorChanged() 方法使用 SensorManager.getRotationMatrixFromVector() 和 SensorManager.remapCoordinateSystem() 执行这两个步骤。如果删除对 remapCoordinateSystem() 的调用，应用将测量设备顶部朝向北的时间，而不是设备后置摄像头朝向北的时间。清单 7-10 包含完整实现。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_178_0.png)

## LISTING 7-10: 北向查找器

```java
public class NorthFinder extends Activity implements SensorEventListener
{
    private static final int ANGLE = 20;

    private TextView tv;
    private GLSurfaceView mGLSurfaceView;
    private MyRenderer mRenderer;
    private SensorManager mSensorManager;
    private Sensor mRotVectSensor;
    private float[] orientationVals = new float[3];

    private final float[] mRotationMatrix = new float[16];

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);

        setContentView(R.layout.sensors_north_main);

        mRenderer = new MyRenderer();
        mGLSurfaceView = (GLSurfaceView) findViewById(R.id.glsurfaceview);
```



## 清单 7-10（续）

```
mGLSurfaceView.setRenderer(mRenderer);

tv = (TextView) findViewById(R.id.tv);

mSensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
mRotVectSensor =
    mSensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR);
}

@Override
protected void onResume()
{
    super.onResume();
    mSensorManager.registerListener(this, mRotVectSensor, 10000);
}

@Override
protected void onPause()
{
    super.onPause();
    mSensorManager.unregisterListener(this);
}

@Override
public void onSensorChanged(SensorEvent event)
{
    // It is good practice to check that we received the proper sensor event
    // (event.sensor.getType() == Sensor.TYPE_ROTATION_VECTOR)
    {
        // Convert the rotation-vector to a 4x4 matrix.
        SensorManager.getRotationMatrixFromVector(mRotationMatrix,
            event.values());

        SensorManager.remapCoordinateSystem(mRotationMatrix,
            SensorManager.AXIS_X,
            SensorManager.AXIS_Z,
            mRotationMatrix);

        SensorManager.getOrientation(mRotationMatrix, orientationVals);

        // Optionally convert the result from radians to degrees
        orientationVals[0] = (float) Math.toDegrees(orientationVals[0]);
        orientationVals[1] = (float) Math.toDegrees(orientationVals[1]);
        orientationVals[2] = (float) Math.toDegrees(orientationVals[2]);

        tv.setText("Yaw: " + orientationVals[0] + "°\n Pitch: " +
            orientationVals[1] + "°\n Roll (not used): " +
            orientationVals[2]);
    }
}
}
@Override
public void onAccuracyChanged(Sensor sensor, int accuracy)
{
    // no-op
}

class MyRenderer implements GLSurfaceView.Renderer
{
    public void onDrawFrame(GL10 gl)
    {
        // Clear screen
        gl.glClear(GL10.GL_COLOR_BUFFER_BIT);

        // Detect if the device is pointing within +/- ANGLE of north
        if ((orientationVals[0] < ANGLE && orientationVals[0] > -ANGLE
            && orientationVals[1] < ANGLE
            && orientationVals[1] > -ANGLE)
        {
            gl.glClearColor(0, 1, 0, 1); // Make background green
        }
        else
        {
            gl.glClearColor(1, 0, 0, 1); // Make background red
        }
    }

    @Override
    public void onSurfaceChanged(GL10 gl, int width, int height)
    {
        // no-op
    }

    @Override
    public void onSurfaceCreated(GL10 gl, EGLConfig config)
    {
        // no-op
    }
}
```

旋转矢量传感器可用于控制游戏或用于增强现实应用程序。OpenGL（Open Graphics Library，开放图形库）在两种情况下也可以使用。本示例包含了一个基本示例，展示了如何使用 OpenGL 执行将屏幕从红色更改为绿色的简单任务。

## 摘要

本章提供了一个如何进行简单方向判断（无论设备是面朝上还是面朝下）的示例。为此，本章中的示例使用了多个传感器，包括加速度计、磁力计、旋转矢量传感器和重力传感器。

除了在设备方向从面朝上变为面朝下时使用 TTS 通知用户之外，DetermineOrientationActivity 还会将用于做出判断的值显示到屏幕上。这还允许用户在移动手机时查看值的变化情况。在尝试使用传感器之前，花些时间运行应用并观察值的变化是很有价值的。熟悉移动设备时不同轴的旋转值如何变化，在实现过程中可以节省大量时间。

## 检测移动

### 本章内容？

- 解释加速度计和线性加速度传感器之间的区别
- 介绍在 Android 中使用加速度数据涉及的一些问题
- 提供一种平滑加速度数据的方法
- 提供一个收集和处理加速度数据以检测设备移动的功能示例

第 7 章讨论了使用重力传感器和 SensorManager.getOrientation() 确定设备当前方向的方法。本章讨论了使用加速度计和线性加速度传感器检测设备移动的方法。虽然两种传感器都提供加速度数据，但数据存在差异，在某些情况下可能使一种传感器优于另一种。本章说明了每种传感器的加速度数据表示方式的差异。

为了帮助说明这些传感器的用法，本章提供了一个运动检测器形式的示例，该检测器使用文本转语音（Text-To-Speech）来指示何时检测到设备移动。本章中的示例应用将以类似于在第 7 章中读取传感器数据的方式获取传感器信息。主要区别在于本章中使用的实际传感器——加速度计和线性加速度传感器。如在第 5 章中解释的，加速度计为 X、Y 和 Z 轴提供原始加速度数据，而线性加速度是一种合成传感器，在将数据提供给应用之前会对原始传感器数据进行处理。

本章提供的示例将检测线性移动，并与第 7 章中的示例类似，使用 Android TTS 功能宣布设备已检测到移动。除了设备移动的音频提示之外，示例应用还将实时在图表上绘制 X、Y 和 Z 轴的值以及净加速度值。用于绘图的数据还将存储在外部存储区域，以便在应用结束后可以对数据进行分析（应用之外）。

虽然绘制数据与移动检测无关，但它确实有助于讲述加速度计和线性加速度传感器提供的数据背后的故事。能够分析分量加速度值（X、Y 和 Z 轴）的变化以及它们如何影响净加速度，在尝试使用数据时非常有用。图 8-1 显示了示例应用收集和绘制加速度数据的屏幕截图。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_183_0.png)

虽然第 5 章对这两个传感器进行了广泛的概述，但本章深入探讨了使用传感器以及理解其提供的数据的细节。

### 加速度数据

加速度计和线性加速度传感器都为 X、Y 和 Z 轴提供加速度数据。加速度数据不仅提供加速度的大小（以 m/sec² 为单位），还提供加速度的方向。对于每个轴，正加速度表示一个方向的加速度，负值表示相反方向的加速度。请参阅图 5-4，了解设备轴的定义方式。

图 8-1：运行和绘制加速度数据

例如，如果设备平放在表面上并从左向右移动，将生成 X 轴的正加速度。相反，如果设备从右向左移动，将生成负加速度值。同样的逻辑也可应用于 Y 轴和 Z 轴。

虽然加速度计和线性加速度传感器都生成加速度数据，但两者之间的主要区别在于重力如何影响数据值。加速度计生成原始加速度数据并受重力影响，而线性加速度传感器会剔除由重力引起的加速度。

### 加速度计数据

图 8-2 显示了设备屏幕朝上平放在桌子上时从加速度计接收到的原始加速度数据图。请注意，Z 轴的值持续读取约为 9.8 m/sec²。这是因为即使设备静止不动，也受到重力的影响。

如果将设备向上旋转，使 Y 轴与地面形成 90° 角，则 Z 轴上的加速度值将降至 0，而 Y 轴上的加速度将跳升至 9.8 m/sec²。以这种方式，原始加速度计数据与第 7 章中重力传感器提供的数据相关。




![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_184_0.png)

FIGURE 8-2: 设备背面朝下放置时的加速度计数据

要消除重力对加速度值的影响，可以对原始加速度计数据应用高通滤波器。高通滤波器将减少由设备持续受到的重力恒力引起的偏移。在使用加速度计数据时，这对于应用程序来说很可能是必需的，因为包含重力可能会导致错误的计算。图 8-3 显示了对原始数据应用了高通滤波器的加速度计数据图。请注意，在应用高通滤波器后，当设备静止不动时，所有轴的值都约为 0。

第 6 章将深入探讨传感器数据滤波的详细信息。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_184_1.png)

FIGURE 8-3: 应用了高通滤波器的加速度计图

## 线性加速度传感器数据

将图 5-4 与图 8-4 进行比较，图 8-4 显示了来自线性加速度传感器的未过滤数据图。数据同样是在设备背面朝下静止放置时收集的。请注意，X、Y 和 Z 轴都显示接近零的连续值。这是因为线性加速度传感器会剔除由重力引起的加速度，而无需应用任何额外的滤波。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_185_0.png)

FIGURE 8-4: 线性加速度传感器绘制的数据

如第 5 章中所述，如果您的应用需要访问不受重力影响的加速度数据，那么使用线性加速度传感器并让其过滤数据，比使用原始加速度计数据更好。

尽管当设备静止时接收到的数据说明了原始加速度计数据与来自线性加速度传感器的数据之间的差异（以及过滤的必要性），但示例应用真正关心的是设备在加速/减速时的数据。因为线性加速度传感器数据和经过滤波的加速度计数据相似，后续大多数图表只描绘来自其中一个传感器的数据。

## 设备运动时的数据

在使用加速度计或线性加速度传感器时，应用通常会关注设备在加速或减速时接收到的数据。例如，本章的示例将监视其中一个传感器（用户可选择），并使用该传感器提供的数据来检测设备运动的变化。图 8-5 显示了设备经历以下一系列事件时记录的数据图：

- 1. 将设备平放在背面 10 秒。
- 2. 沿 X 轴将设备从左向右移动。
- 3. 使设备保持静止 10 秒。
- 4. 沿 X 轴将设备从右向左移动。
- 5. 使设备保持静止 10 秒。
- 6. 沿 X 轴将设备从左向右移动。
- 7. 使设备保持静止 10 秒。
- 8. 沿 X 轴将设备从右向左移动。
- 9. 使设备保持静止 10 秒。

从图 8-5 中，您可以看到设备从静止变为运动时的“尖峰”。X 轴上的加速度值从约 0 的值变为大于或小于 0 的值。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_186_0.png)

FIGURE 8-5: 沿 X 轴移动设备的加速度数据

请记住，两个加速度传感器不仅提供加速度的大小，还提供由加速度符号决定的方向。在图 8-5 中，从左向右的移动显示为加速度值在正方向上急剧变化，随后在负方向上急剧变化。正值表示设备加速时沿 X 轴正方向施加了力，负值表示设备减速时沿 X 轴负方向施加了力。相反，当设备从右向左移动时，传感器首先提供负加速度值，随后提供正值。

相同的逻辑可以应用于 Y 轴和 Z 轴，如图 8-6 所示，该图显示了示例应用记录的绘制数据。此图的数据来自执行以下操作的设备：

- 1. 将设备平放在背面并保持静止 10 秒。
- 2. 沿 X 轴摇晃设备左右方向 10 秒。
- 3. 将设备平放在背面并保持静止 10 秒。
- 4. 沿 Y 轴摇晃设备前后方向 10 秒。
- 5. 将设备平放在背面并保持静止 10 秒。
- 6. 沿 Z 轴摇晃设备上下方向 10 秒。
- 7. 将设备平放在背面并保持静止 10 秒。

从图 8-6 中，您可以看到当设备被摇晃时，每个轴上的加速度值发生剧烈变化。这为检测运动所需的内容提供了基础。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_187_0.png)

FIGURE 8-6: 沿三个轴方向移动设备的数据图

加速度计和线性加速度传感器提供三维空间中每个方向的加速度。下一节将描述如何计算总加速度。

## 总加速度

本章的示例不关心设备加速的方向，而关心它是否在加速。要确定设备是否在加速，可以使用 X、Y 和 Z 轴的加速度值，通过计算轴值平方和的平方根来计算总加速度。

要检测一般设备加速，这种方法比单独查看每个轴更好，因为这将允许您设置应用将响应的加速度阈值。这将使应用能够区分人碰撞静止设备产生的偶然加速度与人摇晃设备产生的故意加速度。

现在已经介绍了一些概念，是时候深入代码细节了。

## 实现

实现示例应用运动检测部分的类位于 root_gast_playground.movement 包中，该包包含 DetermineMovementActivity 和 AccelerationEventListener。DetermineMovementActivity 负责加载 UI、获取 SensorManager 的句柄以及注册传感器更新。AccelerationEventListener 实现 SensorEventListener，并将接收和响应来自加速度传感器的更新。

## DetermineMovementActivity

请回顾图 8-1，本章的示例应用允许用户选择要用于检测运动的传感器，指示是否过滤数据，并显示 X、Y 和 Z 轴加速度数据的图表。使用第三方库 (http://androidplot.com) 生成图表，但这不是本章的重点。然而，对于感兴趣的人，完整的源代码可在此书的配套网站 www.wrox.com 上获取。

一旦用户选择了用于报告加速度数据的传感器，并配置了处理传感器数据的选项，他们就可以触摸屏幕底部的切换按钮以开始接收加速度数据。切换按钮点击事件的处理程序根据按钮的当前状态启动或停止数据收集。切换按钮点击处理程序的代码如清单 8-1 所示。

## 清单 8-1：切换按钮处理程序

```
public void onReadAccelerationDataToggleButtonClicked(View view)
{
    ToggleButton toggleButton = (ToggleButton)view;
    if (toggleButton.isChecked())
    {
```





```java
startReadingAccelerationData();
}
else
{
stopReadingAccelerationData();
}
}
```

绘图操作在 startReadingAcceleration() 方法中启动，如清单 8-2 所示。在清单 8-2 中，成员变量 sensorSelector 是对 RadioGroup 的引用，允许用户选择所需的传感器。成员变量 useHighPassFilter 反映用户是否在活动的主屏幕上选中了“使用高通滤波器”（参见图 8-1）。

## 清单 8-2：初始化 AccelerationSensorEventListeners

```java
private void startReadingAccelerationData()
{
    if (readingAccelerationData)
    {
        // Clear any plot that may already exist on the chart
        xyPlot.clear();
        xyPlot.redraw();
        // Disable UI components so they cannot be changed while plotting
        for (int i = 0; i < sensorSelector.getChildCount(); i++)
        {
            sensorSelector.getChildAt(i).setEnabled(false);
        }
        ttsNotificationsCheckBox.setEnabled(false);
        highPassFilterCheckBox.setEnabled(false);
        // Data files are stored on the external cache directory so they can
        // be pulled off of the device by the user
        File accelerometerDataFile =
            new File(getExternalCacheDir(), "accelerometer.csv");
        File linearAccelerationDataFile =
            new File(getExternalCacheDir(), "linearAcceleration.csv");
        if (selectedSensorType == SENSOR_TYPE_ACCELEROMETER)
        {
            xyPlot.setTitle("sensor: TYPE_ACCELEROMETER");
            accelerometerListener =
                new AccelerationEventListener(xyPlot,
                    useHighPassFilter,
                    accelerometerDataFile,
                    useTtsNotification ? tts : null,
                    ttsParams,
                    getString(R.string.movementDetectedText));
        }
        linearAccelerationListener =
            new AccelerationEventListener(null,
                useHighPassFilter,
                linearAccelerationDataFile,
                useTtsNotification ? tts : null,
                ttsParams,
                getString(R.string.movementDetectedText));
        else
        {
            xyPlot.setTitle("Sensor.TYPE_LINEAR_ACCELERATION");
            accelerometerListener =
                new AccelerationEventListener(null,
                    useHighPassFilter,
                    accelerometerDataFile,
                    (useTtsNotification ? tts : null),
                    ttsParams,
                    getString(R.string.movementDetectedText));
        }
        linearAccelerationListener =
            new AccelerationEventListener(xyPlot,
                useHighPassFilter,
                linearAccelerationDataFile,
                (useTtsNotification ? tts : null),
                ttsParams,
                getString(R.string.movementDetectedText));
    }
    sensorManager.registerListener(accelerometerListener,
        sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER),
        RATE);
    sensorManager.registerListener(linearAccelerationListener,
        sensorManager.getDefaultSensor(Sensor.TYPE_LINEAR_ACCELERATION),
        RATE);
    readingAccelerationData = true;
    Log.d(TAG, "Started reading acceleration data");
}
```

代码片段 DetermineMovementActivity.java

清单 8-2 显示 startReadingAcceleration() 创建了两个 AccelerationEventListener 实例，并通过 SensorManager.registerListener() 将它们都注册进去。既有加速度计的监听器，也有线性加速度传感器的监听器，因为两个传感器将同时接收加速度数据，并将数据写入两个不同的 CSV 文件。然而，只有其中一个传感器的数据会被绘制到图表上，或用于检测运动。

写入的 CSV 文件可在应用关闭后用于分析传感器数据。正是这些 CSV 文件用于生成本章前面显示的图表。

从传感器角度来看，DetectMovementActivity.java 中唯一其他值得注意的方法是 stopReadingAccelerationData()，当用户触摸已激活的切换按钮或按下返回按钮时会调用该方法。stopReadingAccelerationData() 是应用调用 SensorManager.unregisterListener() 以停止读取加速度数据并自行清理的地方。清单 8-3 显示了 stopReadingAccelerationData() 的实现。

## 清单 8-3：停止应用接收加速度数据

```java
private void stopReadingAccelerationData()
{
    if (readingAccelerationData)
    {
        // Re-enable sensor and options UI views
        for (int i = 0; i < sensorSelector.getChildCount(); i++)
        {
            sensorSelector.getChildAt(i).setEnabled(true);
        }
        ttsNotificationsCheckBox.setEnabled(true);
        highPassFilterCheckBox.setEnabled(true);
        sensorManager.unregisterListener(accelerometerListener);
        sensorManager.unregisterListener(linearAccelerationListener);
        // Tell listeners to clean up after themselves
        accelerometerListener.stop();
        linearAccelerationListener.stop();
        readingAccelerationData = false;
        Log.d(TAG, "Stopped reading acceleration data");
    }
}
```

DetermineMovementActivity 包含用于初始化应用以接收传感器数据的样板代码。该代码与前几章中用于设置 SensorEventListener 的代码类似，包括获取 SensorManager 的引用并注册 SensorEventListener 以接收更新的传感器数据。这两个主题在第 5 章中已详细讨论，因此本章不包含对代码的深入讨论。

相反，本章继续介绍处理和处理加速度数据以完成当前任务（即检测运动）的具体细节，这些细节位于 AccelerationEventListener 类中。

## AccelerationEventListener

AccelerationEventListener 负责接收和处理加速度数据。例如，监控加速度数据的应用会计算加速度，将数据写入 CSV 文件，在图表上绘制数据，并检测运动。

由于 AccelerationEventListener 需要接收传感器数据，因此它实现了 SensorEventListener。因此，它必须为 onSensorChanged() 和 onAccuracyChanged() 方法提供实现。对于示例应用，onAccuracyChanged() 具有空实现。onSensorChanged() 是应用主要业务逻辑所在的位置，如清单 8-4 所示。

## 清单 8-4：onSensorChanged()

```java
private static final int THRESHOLD = 2;
@Override
public void onSensorChanged(SensorEvent event)
{
    float[] values = event.values.clone();

    // Pass values through high-pass filter if enabled
    if (useHighPassFilter)
    {
        values = highPass(values[0],
                values[1],
                values[2]);
    }

    // Ignore data if the high-pass filter is enabled, has not yet received
    // some data to set it
    if (useHighPassFilter || (++highPassCount > HIGH_PASS_MINIMUM))
    {
        double sumOfSquares = (values[0] * values[0])
                + (values[1] * values[1])
                + (values[2] * values[2]);
        double acceleration = Math.sqrt(sumOfSquares);

        // Write to data file
        writeSensorEvent(printWriter,
                values[0],
                values[1],
                values[2],
                acceleration,
                event.timestamp);
    }

    // If the plot is null, the sensor is not active. Do not plot the
    // data or used the data to determine if the device is moving
    if (xyPlot != null)
    {
        long current = SystemClock.uptimeMillis();

        // Limit how much the chart gets updated
        if ((current - lastChartRefresh) > CHART_REFRESH)
        {
            long timestamp = (event.timestamp / 1000000) - startTime;

            // Plot data
            addDataPoint(xAxisSeries, timestamp, values[0]);
            addDataPoint(yAxisSeries, timestamp, values[1]);
            addDataPoint(zAxisSeries, timestamp, values[2]);
        }
    }
}
```





## 清单 8-4（续）

```
addDataPoint(accelerationSeries, timestamp, acceleration);
xyPlot.redraw();
lastChartRefresh = current;
}
// A "movement" is only triggered if the total acceleration is
// above a threshold
if (acceleration > THRESHOLD)
{
    Log.i(TAG, "Movement detected");
    if (tts != null)
    {
        tts.speak(movementText,
        TextToSpeech.QUEUE_FLUSH,
        ttsParams);
    }
}
}
}
```

codesnippet AccelerationEventListener.java

传递给 `onSensorChanged()` 的数据位于 `SensorEvent.values` 中。`values` 成员包含一个三元素的 `float` 数组，分别包含 X、Y 和 Z 轴的值。加速度计和线性加速度传感器传递的数据格式相同，这使得示例应用可以以相同的方式处理来自不同来源的数据（甚至使用同一个类）。

第一步是（如果用户已启用）应用高通滤波器。如果用户启用了高通滤波器，`SensorEvent.values` 中的值将被传递给 `HighPass()`，它将应用高通滤波器并返回结果。本章使用的高通滤波器算法是 Google 提供的 `SensorEvent` 类 Android javadoc 中介绍的算法。回顾第 6 章，执行高通滤波的一种简单方法是先执行低通滤波，然后从传感器数据中减去结果。清单 8-5 显示了执行高通滤波操作的 `highPass()` 方法的实现。

## 清单 8-5：Google 的高通滤波器算法

```
private static final float ALPHA = 0.8f;
private float[] highPass(float x, float y, float z)
{
    float[] filteredValues = new float[3];

    gravity[0] = ALPHA * gravity[0] + (1 - ALPHA) * x;
    gravity[1] = ALPHA * gravity[1] + (1 - ALPHA) * y;
    gravity[2] = ALPHA * gravity[2] + (1 - ALPHA) * z;

    filteredValues[0] = x - gravity[0];
    filteredValues[1] = y - gravity[1];
    filteredValues[2] = z - gravity[2];

    return filteredValues;
}
```

> 此代码片段源自 http://developer.android.com/reference/android/hardware/SensorEvent.html，该内容根据 Apache 2.0 许可证提供。

高通滤波器的工作原理在第 6 章中有详细讨论。

数据（有条件地）滤波后，可以通过 X、Y 和 Z 轴加速度值的平方和的平方根来计算总加速度。然后将三个轴的值和加速度写入数据文件。

如果监听器持有对图表的引用，它还将绘制数据，并使用加速度来确定设备是否在移动。计算出总加速度后，可以通过与阈值进行简单比较来检测运动。如果检测到运动，将使用 TTS 向用户指示检测到的运动。

## 摘要

本章讨论了如何在 Android 中通过加速度计和线性加速度合成传感器获取加速度数据。此外，还讨论了各传感器提供的数据之间的差异，主要是重力如何影响数据。

检测一般运动是使用加速度数据执行许多更复杂任务的基础。从本章提供的数据可以轻松看出，检测设备是否被摇晃与检测一般运动相同，只需将总加速度阈值设置为更高的值。

使用实时图表查看移动设备如何实时影响加速度传感器，对于理解加速度传感器的工作原理非常有用。鼓励读者花些时间运行示例应用，并查看应用内图表和保存的数据 CSV 文件，以更熟悉加速度传感器的工作原理。

## 感知环境

- 提供使用气压计生成高度的示例实现
- 比较 GPS 生成的高度和使用气压压力生成的高度
- 展示如何从 Web 服务获取外部海平面压力数据
- 解释气压数据的用例

过去几章讨论了如何确定设备在环境中的方向以及是否在移动。本章讨论了设备如何理解环境本身。如第 5 章所述，Android 支持许多可用于理解环境的不同传感器。本章重点介绍 Android 支持的最新环境传感器之一：气压计。

回顾第 5 章，气压计的主要用途是检测给定设备的高度。当设备无法获取 GPS 信号但仍需提供高度数据时，此传感器非常有用。

为了展示气压计传感器，本章为本书的示例应用添加了高度计功能。高度计能够确定设备的当前高度，并随着设备高度的变化计算相对高度。由于它不完全依赖 GPS 数据（GPS 也提供高度数据），因此在 GPS 信号可能丢失的室内，高度计仍能保持完全功能。

如第 5 章所述，可以通过将气压计读数传递给 `SensorManager.getAltitude()` 方法来计算高度。`SensorManager.getAltitude()` 接受两个 `float` 参数，分别表示海平面当前大气压力和气压计报告的大气压力，并返回以米为单位的高度。海平面压力可以通过使用 `SensorManager.PRESSURE_STANDARD_ATMOSPHERE` 常量获取，也可以从外部来源获取该信息。示例应用将同时使用标准大气压常量和从 Web 服务检索的当前压力来计算高度。同时使用这两个值进行高度计算，既展示了两个值之间的差异，也说明了如何获取和处理这两个值。

## 气压计与 GPS 高度数据对比

虽然从编码角度来看，从 GPS 接收高度很方便，但并不总是可行。例如，如果设备位于无法获取 GPS 定位的位置（例如室内），应用将不会收到对 `onLocationChanged()` 的调用。此外，由于获取 GPS 定位可能需要相当长的时间，GPS 高度数据可能无法及时获得。使用 GPS 还可能比气压计消耗更多电池电量，仅这一点就足以使气压计成为接收高度信息的有吸引力的选择。

另一方面，气压计几乎可以立即报告压力读数，并且几乎总是能够产生相对准确的读数。尽管它在所有情况下可能都不是高度数据的理想来源，但该传感器在大量需要高度的应用场景中无疑非常有用。

## 示例应用概览

图 9-1 显示了配套应用中高度计活动 `DetermineAltitudeActivity` 的屏幕截图。

高度计使用 GPS 和气压计的数据显示绝对高度和相对高度。由于可以使用标准压力常量和外部提供的海平面压力读数从气压计读数计算高度，因此该活动会执行这两项计算并在 UI 中显示它们。

获取气压计数据与获取设备上其他传感器的数据类似；该活动将获取 `SensorManager` 的句柄并注册 `SensorEventListener`，以便在传感器数据准备好被消耗时接收回调。接收到气压计数据后，可以将其传递给 `SensorManager.getAltitude()` 以计算可在屏幕上显示的高度。

`DetermineAltitudeActivity` 还提供位置服务提供的高度，以便可以在基于气压计的高度值和基于位置服务的高度值之间进行比较。为了实现此目的，该活动还需要对位置服务的引用，并必须注册 `LocationListener` 以接收位置更新。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_197_0.png)

图 9-1：DetermineAltitudeActivity 屏幕

除了计算绝对高度外，`DetermineAltitudeActivity` 还计算相对高度。相对高度是两个时间点之间高度值的差值。要计算相对高度，用户首先按下“标记起始高度”按钮。这样会记录


使用GPS和气压计数值获取设备的当前海拔。当用户准备好计算相对海拔时，他们再次按下切换按钮。相对海拔使用GPS和气压计计算，并显示在屏幕上。

## 实现详情

清单9-1显示了DetermineAltitudeActivity使用的布局。该布局为将显示给用户的每个数据项都设有TextView，以及一个用于计算相对海拔的切换按钮。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_198_0.png)

### 清单9-1：DetermineAltitudeActivity布局

```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical" >

    <!-- GPS Altitude -->
    <TextView android:id="@+id/gpsAltitudeSectionHeading"
        style="@style/apptext"
        android:text="@string/gpsAltitudeLabel"
        android:layout_alignParentTop="true" />

    <TextView android:id="@+id/gpsAltitudeSectionDivider"
        style="@style/line_separator"
        android:layout_below="@id/gpsAltitudeSectionHeading" />

    <TextView android:id="@+id/gpsAltitudeLabel"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/gpsAltitudeLabel"
        android:layout_below="@id/gpsAltitudeSectionDivider"/>

    <TextView android:id="@+id/gpsAltitude"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignTop="@id/gpsAltitudeLabel"
        android:layout_alignBottom="@id/gpsAltitudeLabel"
        android:layout_toRightOf="@id/gpsAltitudeLabel"
        android:text="@string/notAvailable" />

    <TextView android:id="@+id/gpsRelativeAltitudeLabel"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/relativeAltitudeLabel"
        android:layout_below="@id/gpsAltitude"/>

    <TextView android:id="@+id/gpsRelativeAltitude"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignTop="@id/gpsRelativeAltitudeLabel"
        android:layout_alignBottom="@id/gpsRelativeAltitudeLabel"
        android:layout_toRightOf="@id/gpsRelativeAltitudeLabel"
        android:text="@string/not_available" />
```

### 清单9-1（续）

```
<!-- Standard Pressure Barometer Altitude -->
<TextView android:id="@+id/barometerAltitudeSectionHeading"
    style="@style/apptext"
    android:text="@string/barometerAltitudeLabel"
    android:layout_below="@id/gpsRelativeAltitudeLabel"
    android:layout_marginTop="10dip" />

<TextView android:id="@+id/barometerAltitudeSectionDivider"
    style="@style/line_separator"
    android:layout_below="@id/barometerAltitudeSectionHeading" />

<TextView android:id="@+id/barometerAltitudeLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/altitudeLabel"
    android:layout_below="@id/barometerAltitudeSectionDivider" />

<TextView android:id="@+id/barometerAltitude"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/barometerAltitudeLabel"
    android:layout_alignBottom="@id/barometerAltitudeLabel"
    android:layout_toRightOf="@id/barometerAltitudeLabel" />

<TextView android:id="@+id/barometerRelativeAltitudeLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/relativeAltitudeLabel"
    android:layout_below="@id/barometerAltitude" />

<TextView android:id="@+id/barometerRelativeAltitude"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/barometerRelativeAltitudeLabel"
    android:layout_alignBottom="@id/barometerRelativeAltitudeLabel"
    android:layout_toRightOf="@id/barometerRelativeAltitudeLabel" />

<TextView android:id="@+id/standardPressureLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/standardPressureLabel"
    android:layout_below="@id/barometerRelativeAltitude" />

<TextView android:id="@+id/standardPressure"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/standardPressureLabel"
    android:layout_alignBottom="@id/standardPressureLabel"
    android:layout_toRightOf="@id/standardPressureLabel"
    android:text="@string/notAvailable" />
```

```
<!-- MSLP Barometer Altitude -->
<TextView android:id="@+id/mslpBarometerAltitudeSectionHeading"
    style="@style/apptext"
    android:text="@string/mslpBarometerAltitudeLabel"
    android:layout_below="@id/standardPressureLabel"
    android:layout_marginTop="10dip" />
```

```
<TextView android:id="@+id/mslpBarometerAltitudeSectionDivider"
    style="@style/line_separator"
    android:layout_below="@id/mslpBarometerAltitudeSectionHeading" />
```

```
<TextView android:id="@+id/mslpBarometerAltitudeLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/altitudeLabel"
    android:layout_below="@id/mslpBarometerAltitudeSectionDivider"/>
```

```
<TextView android:id="@+id/mslpBarometerAltitude"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/mslpBarometerAltitudeLabel"
    android:layout_marginLeft="10dip"
    android:layout_toRightOf="@id/mslpBarometerAltitudeLabel"
    android:text="@string/notAvailable" />
```

```
<TextView android:id="@+id/mslpRelativeAltitudeLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/relativeAltitudeLabel"
    android:layout_below="@id/mslpBarometerAltitude"/>
```

```
<TextView android:id="@+id/mslpBarometerRelativeAltitude"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/mslpRelativeAltitudeLabel"
    android:layout_marginLeft="10dip"
    android:layout_toRightOf="@id/mslpRelativeAltitudeLabel"
    android:text="@string/notAvailable" />
```

```
<TextView android:id="@+id/mslpLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/mslpLabel"
    android:layout_below="@id/mslpBarometerRelativeAltitude"/>
```

```
<TextView android:id="@+id/mlp"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/mslpLabel"
    android:layout_alignBottom="@id/mslpLabel"
    android:layout_toRightOf="@id/mslpLabel"
    android:text="@string/notAvailable" />
```

### 清单9-1（续）

```
<ToggleButton
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_below="@id/mslpLabel"
    android:onClick="onToggleClick"
    android:textOff="Start Altitude"
    android:textOn="Compute Relative Altitude" />
</RelativeLayout>
```

代码片段 determine_altitude.xml

清单9-2显示了贯穿DetermineAltitudeActivity使用的成员数据和常量。这些内容在本章其余代码清单中进行介绍和引用。

### 清单9-2：DetermineAltitudeActivity成员数据和常量

```
private static final String TAG = "DetermineAltitudeActivity";
private static final int TIMEOUT = 1000; // 1 second
private static final long NS_TO_MS_CONVERSION = (long)1E6;

// System services
private SensorManager sensorManager;
private LocationManager locationManager;

// UI Views
private TextView gpsAltitudeView;
private TextView gpsRelativeAltitude;
private TextView barometerAltitudeView;
private TextView barometerRelativeAltitude;
private TextView mslpBarometerRelativeAltitude;
private TextView mslpView;

// Member state
private float gpsAlt;
private long lastGpsAltitudeTimestamp = -1;
private long lastBarometerAltitudeTimestamp = -1;
private float bestLocationAccuracy = -1;
private float lastBarometerAltitudeValue;
private float lastBarometerValue;
private double lastGpsAltitude;
private double currentGpsAltitude;
private boolean webServiceFetching;
private long lastErrorMessageTimestamp = -1;
```

清单9-3显示了DetermineAltitudeActivity的onCreate()方法。到目前为止，onCreate()中的大部分代码应该都很熟悉，因为它遵循已使用过的相同模式。



贯穿全书。该方法获取将要更新的UI视图的引用，并检索位置和传感器服务的句柄。

### Listing 9-3: DetermineAltitudeActivity.onCreate()

```
@Override
protected void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.determine_altitude);
    getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);

    sensorManager =
    (SensorManager) getSystemService(Context.SENSOR_SERVICE);
    locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);

    gpsAltitudeView = (TextView) findViewById(R.id.gpsAltitude);

    gpsRelativeAltitude =
    (TextView) findViewById(R.id.gpsRelativeAltitude);

    barometerAltitudeView = (TextView) findViewById(R.id.barometerAltitude);
    barometerRelativeAltitude =
    (TextView) findViewById(R.id.barometerRelativeAltitude);
    mslBarometerAltitudeView =
    (TextView) findViewById(R.id.mslBarometerAltitude);
    mslBarometerRelativeAltitude =
    (TextView) findViewById(R.id.mslBarometerRelativeAltitude);
    mslpView = (TextView) findViewById(R.id.mslp);

    webServiceFetching = false;

    TextView standardPressure =
    (TextView) findViewById(R.id.standardPressure);
    String standardPressureString =
    String.valueOf(SensorManager.PRESSURE_STANDARD_ATMOSPHERE);
    standardPressure.setText(standardPressureString);
}
```

onCreate() 方法的最后三条语句将标准大气压常数的值显示给用户。回顾图 9-1，除了高度值之外，该活动还显示用于海平面的值。由于标准大气压是一个常数，因此在创建活动时可以只设置一次视图，因为它不需要更新（外部访问的海平面值除外，该值将在活动中稍后更新）。

由于 DetermineAltitudeActivity 同时需要传感器数据和位置数据，该活动同时实现了 LocationListener 和 SensorEventListener。这使得活动可以注册自身以接收位置和传感器更新，并方便地更新 UI。位置和传感器数据的注册都在 onResume() 方法中进行，该方法在清单 9-4 中所示。

### Listing 9-4: DetermineAltitudeActivity.onResume()

```
@Override
protected void onResume() {
    super.onResume();

    List<String> enabledProviders = locationManager.getProviders(true);

    if (enabledProviders.isEmpty())
    {
        Toast.makeText(this,
            R.string.gpsNotEnabledMessage,
            Toast.LENGTH_LONG).show();
    }
    else
    {
        // Register every location provider returned from LocationManager
        for (String provider : enabledProviders)
        {
            // Register for updates every minute
            locationManager.requestLocationUpdates(provider,
                60000, // minimum time of 60000 ms (1 minute)
                0, // Minimum distance of 0
                this,
                null);
        }
    }

    Sensor sensor = sensorManager.getDefaultSensor(Sensor.TYPE_PRESSURE);

    // Only make registration call if device has a pressure sensor
    if (sensor != null)
    {
        sensorManager.registerListener(this,
            sensor,
            SensorManager.SENSOR_DELAY_NORMAL);
    }
}
```

由于用户可以禁用位置提供程序，onResume() 方法通过遍历 getProviders(true) 调用返回的数组，仅注册活动的位置提供程序。传递 true 值可确保仅返回活动的位置提供程序。此外，代码会检查 GPS 位置提供程序是否存在。在撰写本文时，GPS 提供程序是唯一可以提供高度信息的位置提供程序。

在注册来自气压计的更新时必须小心，因为并非每个设备都有气压计。为弥补这一不足，该方法会调用 getDefaultSensor()，并传递气压传感器的常量。如果该方法返回 null，则表示设备不包含气压计，可以跳过注册。

现在活动已注册以接收位置和传感器信息，当可用更新的位置和/或气压计读数时，它将接收回调。接下来的几节将深入探讨处理接收到的信息的详细信息。

## 基于 GPS 的高度

GPS 位置提供程序提供的高度可以通过简单调用 Location.getAltitude() 来读取。该方法调用以米为单位返回高度。在本章的示例中，GPS 高度在调用 onLocationChanged() 时读取。清单 9-5 显示了 DetermineAltitudeActivity.onLocationChanged() 的实现。

### Listing 9-5: Retrieving the altitude provided by GPS

```
@Override
public void onLocationChanged(Location location)
{
    if (LocationManager.GPS_PROVIDER.equals(location.getProvider())
        && (lastGpsAltitudeTimestamp == -1
        || location.getTime() - lastGpsAltitudeTimestamp > TIMEOUT))
    {
        double altitude = location.getAltitude();
        gpsAltitudeView.setText(String.valueOf(altitude));
        lastGpsAltitudeTimestamp = location.getTime();
        currentGpsAltitude = altitude;
    }

    float accuracy = location.getAccuracy();
    boolean betterAccuracy = accuracy < bestLocationAccuracy;
    if (mNlp == null || (bestLocationAccuracy > -1 && betterAccuracy))
    {
        bestLocationAccuracy = accuracy;

        if (isWebServiceFetching)
        {
            webServiceFetching = true;
            new MetarAsyncTask().execute(location.getLatitude(),
                location.getLongitude());
        }
    }
}
```

在读取高度之前，该方法会通过调用 Location.hasAltitude() 验证位置对象是否包含高度信息。需要此检查是因为活动在切换到前台时会注册所有启用的位置提供程序（参见清单 9-4），但并非每个位置提供程序都提供高度数据。使用不提供高度数据的位置提供程序的原因将在本章后面解释。

在验证高度数据存在的同时，代码还会检查 lastGpsAltitudeTimestamp 是否包含值 -1，表示它从未被设置过（清单 9-2 显示了该变量的声明及其初始化为 -1 的值）。此外，代码会比较当前位置的时间戳与上次使用基于位置的高度数据更新 UI 时设置的时间戳之间的差值。如果差值大于 TIMEOUT 的值（表示 1 秒的常数），则使用当前高度值更新 UI，并将当前高度存储在类成员变量 currentGpsAltitude 中。此检查确保屏幕不会每秒更新超过一次位置服务高度数据。

在清单 9-5 中，只有高亮代码处理基于位置的高度。方法的其余部分支持外部获取海平面气压，这将在本章后面讨论。

## 基于气压计气压的高度

使用气压计计算高度相对简单。要获得相当准确的高度读数，应用只需以与其他传感器类似的方式读取气压计，并将读取的值传递给 SensorManager.getAltitude()。SensorManager.getAltitude() 封装了执行实际计算所需的公式，并以米为单位返回高度。

在示例中，气压计的读取和对 SensorManager.getAltitude() 的调用发生在 onSensorEvent() 方法中，该方法在传感器数据可用时被调用。该方法在清单 9-6 中所示。

### Listing 9-6: Reading barometer data and calculating altitude

```
@Override
public void onSensorChanged(SensorEvent event)
{
    float altitude;
    currentBarometerValue = event.values[0];

    double currentTimestamp = event.timestamp / NS_TO_MS_CONVERSION;
    double elapsedTime = currentTimestamp - lastBarometerAltitudeTimestamp;
    if (lastBarometerAltitudeTimestamp == -1 || elapsedTime > TIMEOUT)
    {
        altitude =
            SensorManager
            .getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE,
            currentBarometerValue);
        barometerAltitudeView.setText(String.valueOf(altitude));
    }

    if (mslp != null)
    {
        altitude = SensorManager.getAltitude(mslp,
        currentBarometerValue);
        mslpBarometerAltitudeView.setText(String.valueOf(altitude));
        mslpView.setText(String.valueOf(mslp));
    }

    lastBarometerAltitudeTimestamp = (long)currentTimestamp;
}
```




该方法首先读取 `event.values` 数组以获取原始气压计读数。`event.values` 是浮点数数组，对于气压计，传感器数据位于第一个（第零个）位置。

清单 9-6 对 `SensorManager.getAltitude()` 进行了两次调用。第一次调用使用 `SensorManager.PRESSURE_STANDARD_ATMOSPHERE` 常量，第二次调用将 `mslp` 变量作为第一个参数传递。回顾本章前面的内容，`SensorManager.getAltitude()` 的第一个参数是海平面高度。第一次调用使用标准压力常量，在计算相对高度时可得出相当准确的高度结果。

然而，如果需要更准确的高度数据，应使用平均海平面气压（MSLP）。如第 5 章所述，MSLP 是由气象站等外部来源报告的气压。虽然使用 MSLP 可以在计算高度时提供更高的精度，但必须先从该外部来源获取。幸运的是，互联网上的许多地方通过 Web 服务提供 MSLP 信息。

`DetermineAltitudeActivity` 利用此类 Web 服务之一，根据设备的当前位置获取 MSLP。设置该值后，可在 `onSensorChanged()` 中使用，以用 MSLP 计算的高度更新 UI。因为 Web 服务应异步访问（且不在主线程上），`onSensorChanged()` 在访问前需要验证 `mslp` 变量是否已设置。因此，在使用其值之前需要检查 `mslp` 是否为 null。

下一节将讨论如何获取 MSLP 值。

## 获取 MSLP 值

要使用 MSLP，`DetermineAltitudeActivity` 会连接到远程 Web 服务，并将设备的当前位置作为参数提供给 Web 服务调用。Web 服务会响应包含所发送位置的 MSLP 的天气数据。为了方便访问 Web 服务，`DetermineAltitudeActivity` 包含一个私有内部类 `MetarAsyncTask`，它在另一个线程中调用 Web 服务（以避免阻塞主线程，这可能导致“应用程序无响应”错误）并处理响应。清单 9-7 显示了 `MetarAsyncTask` 的实现。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_206_0.png)

## 清单 9-7：访问天气 Web 服务并获取 MSLP 数据的类

```java
private class MetarAsyncTask extends AsyncTask<Number, Void, Float>
{
    private static final String WS_URL =
            "http://ws.geonames.org/findNearByWeatherJSON";
    private static final String SLP_STRING = "slp";

    @Override
    protected Float doInBackground(Number... params)
    {
        Float mslp = null;
        HttpURLConnection urlConnection = null;
        try
        {
            // Generate URL with parameters for web service
            Uri uri =
                Uri.parse(WS_URL)
                .buildUpon()
                .appendQueryParameter("lat", String.valueOf(params[0]))
                .appendQueryParameter("lng", String.valueOf(params[1]))
                .build();
            // Connect to web service
            URL url = new URL(uri.toString());
            urlConnection = (HttpURLConnection) url.openConnection();
            // Read web service response and convert to a string
            InputStream inputStream =
                new BufferedInputStream(urlConnection.getInputStream());
            // Convert InputStream to String using a Scanner
            Scanner inputStreamScanner =
                new Scanner(inputStream).useDelimiter("\\A");
            String response = inputStreamScanner.next();
            inputStreamScanner.close();
            Log.d(TAG, "*Web Service Response -> * " + response);
            JSONObject json = new JSONObject(response);
            String observation =
                json
                .getJSONObject("weatherObservation")
                .getString("observation");
            // Split on whitespace
            String[] values = observation.split("\\s+");
            // Iterate over METAR string until SLP string is found
            String slpString = null;
            for (int i = 1; i < values.length; i++)
            {
                String value = values[i];
                if (value.startsWith(SLP_STRING.toLowerCase())
                    || value.startsWith(SLP_STRING.toUpperCase()))
                {
                    slpString =
                        value.substring(SLP_STRING.length());
                    break;
                }
            }
            // Decode SLP string into numerical representation
            StringBuffer sb = new StringBuffer(slpString);

            sb.insert(sb.length() - 1, '*');

            float val1 = Float.parseFloat("10" + sb);
            float val2 = Float.parseFloat("09" + sb);

            mslp =
                (Math.abs((1000 - val1)) < Math.abs((1000 - val2)))
                    ? val1
                    : val2;
        }
        catch (Exception e)
        {
            Log.e(TAG, "Could not communicate with web service", e);
        }
        finally
        {
            if (urlConnection != null)
            {
                urlConnection.disconnect();
            }
        }
        return mslp;
    }

    @Override
    protected void onPostExecute(Float result)
    {
        long uptime = SystemClock.uptimeMillis();

        if (result == null
            && (lastErrorMessage == -1
            || (uptime - lastErrorMessageTimestamp) > 30000))
        {
            Toast.makeText(DetermineAltitudeActivity.this,
                R.string.webServiceConnectionFailureMessage,
                Toast.LENGTH_LONG).show();

            lastErrorMessageTimestamp = uptime;
        }
        else
        {
            DetermineAltitudeActivity.this.mslp = result;
        }

        DetermineAltitudeActivity.this.webServiceFetching = false;
    }
}
```

本章示例中使用的 Web 服务由 www.geonames.org 提供。GeoNames 提供一个简单的 Web 服务（以及其他服务），它以坐标值（纬度和经度）作为参数并返回天气数据。GeoNames Web 服务可以返回 XML 和 JSON 格式的数据。在本示例中，Web 服务以 JSON 格式返回响应。有关 GeoNames 提供的其他服务的更多信息，请查看其网站。

GeoNames 天气 Web 服务以 METAR 字符串编码的形式返回天气数据。METAR 是一种常用于格式化天气数据的标准。它被飞行员和气象学家用于进行天气预测，并通过国际民航组织（ICAO）进行标准化。

包含天气数据的典型 METAR 字符串如下：

```
KNQU 021756Z 30004KT 10SM CLR 13/07 A3017 RMK AO2 SLP218 T01280072 10128 20500 58004
```

METAR 字符串由空格分隔，包含各种天气数据组件。第一个字符串（本例中为 KNQU）是数据来源报告站的唯一标识符。报告站之后是编码的天气数据。METAR 字符串的完整内容超出了本章的范围。目前只需知道，METAR 字符串中包含海平面气压的部分以 SLP 开头。对于前面的 METAR 字符串，编码的海平面气压为 SLP218。

尽管 METAR 是标准化的，但世界各地的不同地区确实会对标准进行特定于本地的补充。例如，前面 METAR 字符串中位于 SLP 的数据仅适用于北美，可能不存在于世界其他地区的 METAR 字符串中。

要从 GeoNames Web 服务接收 METAR 编码的天气数据，MetarAsyncTask 必须生成 HTTP 请求并将其发送到 Web 服务。它在 MetarAsyncTask.doInBackground() 的第一部分中使用以下代码执行此操作：

```java
// Generate URL with parameters for web service
Uri uri =
    Uri.parse(WS_URL)
    .buildUpon()
    .appendQueryParameter("lat", String.valueOf(params[0]))
    .appendQueryParameter("lng", String.valueOf(params[1]))
    .build();
```

```java
// Connect to web service
URL url = new URL(uri.toString());
urlConnection = (HttpURLConnection) url.openConnection();
```

```java
// Read web service response and convert to a string
InputStream inputStream =
    new BufferedInputStream(urlConnection.getInputStream());
```

```java
// Convert InputStream to String using a Scanner
Scanner inputStreamScanner =
    new Scanner(inputStream).useDelimiter("\\A");
String response = inputStreamScanner.next();
inputStreamScanner.close();
```



代码执行后，Web 服务的响应位于名为 response 的变量中。GeoNames Web 服务的典型响应如清单 9-8 所示。

## 清单 9-8：GeoNames METAR Web 服务响应

```
{
    "weatherObservation": {
        "weatherCondition": "n/a",
        "clouds": "n/a",
        "observation": "KNQI 021756Z 30004KT 10SM CLR 13/07 A3017 RMK AO2 SLP218",
        "windDirection": 300,
        "ICAO": "KNQI",
        "elevation": 12,
        "seaLevelPressure": 1021.8,
        "countryCode": "US",
        "lng": "-122.03333333333333",
        "dewPoint": "-7.2",
        "temperature": "12.8",
        "windSpeed": "04",
        "hectoPascal": 68,
        "datetime": "2012-02-02 17:56:00",
        "stationName": "Mountain View, Moffett Field",
        "lat": 37.416666666666664
    }
}
```

Web 服务的响应不仅包含 METAR 字符串。实际上，它在名为 seaLevelPressure 的字段中包含了解码后的海平面气压。尽管此字段确实表示海平面气压，但本章重点介绍如何解码 METAR 字符串。了解如何解码 METAR 字符串的 SLP 部分，将使应用能够利用许多不同的天气数据源，这些数据源可能不会返回解码后的海平面气压。

天气 METAR 字符串位于 JSON Web 服务响应的 "observation" 字段中。收到响应后，MetarAsyncTask.doInBackground() 方法使用 Android 中的 JSON 库来解析 METAR 字符串并定位海平面气压数据。它通过以下代码实现此功能：

```
JSONObject json = new JSONObject(response);

String observation = json
    .getJSONObject("weatherObservation")
    .getString("observation");

// Split on whitespace
String[] values = observation.split("\\s+");

// Iterate over METAR string until SLP string is found
String slpString = null;
for (int i = 1; i < values.length; i++)
{
    String value = values[i];
    if (value.startsWith(SLP_STRING.toLowerCase())
    || value.startsWith(SLP_STRING.toUpperCase()))
    {
    slpString =
    value.substring(SLP_STRING.length());
    break;
    }
}
```

代码执行完毕后，METAR 字符串的海平面部分位于 `slpString` 变量中。如清单 9-8 中的示例 JSON 响应所验证，`slpString` 应具有值 218，这是海平面气压的编码值。

要解码海平面气压，代码在最后一个字符前添加一个小数点，并将字符串前面加上 10 或 09。确定要将什么添加到字符串前面的方法是，确定哪个值能使海平面气压更接近 1000。以下代码片段解码 SLP METAR 字符串：

```
// Decode SLP string into numerical representation
StringBuffer sb = new StringBuffer(slpString);

sb.insert(sb.length() - 1, ".");

float val1 = Float.parseFloat("10" + sb);
float val2 = Float.parseFloat("09" + sb);

mSlp =
(Math.abs((1000 - val1)) < Math.abs((1000 - val2)))
? val1
: val2;
```

此时，`MetarAsyncTask.doInBackground()` 已完成处理来自 GeoNames Web 服务的海平面气压，并已传递响应。Android `AsyncTask` 处理将返回值传递给 `MetarAsyncTask.onPostExecute()`，后者要么将平均海平面气压作为 `DetermineAltitudeActivity` 成员数据的一部分进行存储，要么在出现错误时向用户显示 toast。

## 启动 MetarAsyncTask

由于需要设备位置才能从 GeoNames Web 服务检索 MSLP 数据，因此在应用接收到位置数据之前，无法发出 Web 服务请求。回顾前几章，某些位置提供程序（尤其是 GPS 提供程序）可能需要几分钟才能返回一次位置修正。通常不希望在接收到位置之前阻止用户在应用中执行任务。为应对长时间的首次定位（TTFF），`DetermineAltitudeActivity` 使用当前启用的所有位置提供程序（如清单 9-4 所示）。假设用户已启用 GPS 提供程序以外的位置提供程序，则应用应在相对较短的时间内从位置服务接收位置。一旦在 `DetermineAltitudeActivity.onLocationChanged()` 中接收到位置，该方法就会确定是否需要向 Web 服务发送请求以刷新 MSLP。除了处理位置服务高度数据外，onLocationChanged() 还会启动对 Web 服务的调用。清单 9-9 再次显示了 DetermineAltitudeActivity.onLocationChanged() 的实现，但这次突出了该方法中调用 Web 服务的部分。

## 清单 9-9：从 onLocationChanged() 发出 Web 服务调用

```
@Override
public void onLocationChanged(Location location)
{
    if (locationManager.GPS_PROVIDER.equals(location.getProvider())
        && (lastGpsAltitudeTimestamp == -1
        || location.getTime() - lastGpsAltitudeTimestamp > TIMEOUT))
    {
        double altitude = location.getAltitude();
        gpsAltitudeView.setText(String.valueOf(altitude));
        lastGpsAltitudeTimestamp = location.getTime();
        currentGpsAltitude = altitude;
    }

    float accuracy = location.getAccuracy();
    boolean betterAccuracy = accuracy < bestLocationAccuracy;
    if (map1 == null || (bestLocationAccuracy > -1 && betterAccuracy))
    {
        bestLocationAccuracy = accuracy;

        if (!webServiceFetching)
        {
            webServiceFetching = true;
            new MetarAsyncTask().execute(location.getLatitude(),
                location.getLongitude());
        }
    }
}
```

清单 9-9 显示了对 MetarAsyncTask.execute() 的条件调用（该调用会在另一个线程上调用 MetarAsyncTask.doInBackground()），但仅在尚未检索 MSLP，或者最新位置的精度优于用于检索 MSLP 的先前位置时才会调用。还有一个检查，以确保同一时间只发出一次 Web 服务调用。

迄今为止，本章的主题一直是计算绝对高度。这在某些用例中很有用，但气压计更常见的用例是计算相对高度。

## 相对高度

相对高度用于确定高度变化。例如，通过计算结束高度和起始高度之间的差值，应用可以确定设备是否在建筑物内更换了楼层。在执行导航等任务时，这可能是另一条有用信息。应用可以使用 GPS 为用户提供前往建筑物的大致路线，然后使用气压计在建筑物内生成精细导航。虽然 GPS 也可以提供高度信息，但在室内不太可能提供任何位置信息。

回顾图 9-1，DetermineAltitudeActivity 的屏幕有一个切换按钮，用户按下时可以标记起始高度，再次按下时计算相对高度。相对高度计算在切换按钮点击的处理程序中完成。布局（如清单 9-1 所示）将点击处理程序定义为 DetermineAltitudeActivity.onToggleClick()，如清单 9-10 所示。

## 清单 9-10：计算相对高度

```
public void onToggleClick(View view)
{
    if (((ToggleButton)view).isChecked())
    {
        lastGpsAltitude = currentGpsAltitude;
        lastBarometerValue = currentBarometerValue;
        gpsRelativeAltitude.setVisibility(View.INVISIBLE);
        barometerRelativeAltitude.setVisibility(View.INVISIBLE);

        if (mSlp != null)
        {
            mSlpBarometerRelativeAltitude.setVisibility(View.INVISIBLE);
        }
    }
    else
    {
        double delta;

        delta = currentGpsAltitude - lastGpsAltitude;
        gpsRelativeAltitude.setText(String.valueOf(delta));
        gpsRelativeAltitude.setVisibility(View.VISIBLE);

        delta = SensorManager
                .getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE,
                        currentBarometerValue)
                - SensorManager
                        .getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE,
                                lastBarometerValue);
        barometerRelativeAltitude.setText(String.valueOf(delta));
        barometerRelativeAltitude.setVisibility(View.VISIBLE);

        if (mSlp != null)
        {
            delta = SensorManager.getAltitude(mSlp, currentBarometerValue)
                    - SensorManager.getAltitude(mSlp, lastBarometerValue);
            mSlpBarometerRelativeAltitude.setText(String.valueOf(delta));
            mSlpBarometerRelativeAltitude.setVisibility(View.VISIBLE);
        }
    }
}




方法中的第一个 if 块在用户想要标记当前高度时执行。标记当前高度就像为 GPS 高度将 `lastGpsAltitude` 赋值为 `currentGpsAltitude`，并为气压计数据将 `lastBarometerValue` 赋值为 `currentBarometerValue` 一简单。每当对 `onLocationChanged()` 和 `onSensorEvent()` 分别进行新调用时，`currentGpsAltitude` 和 `currentBarometerValue` 都会不断更新。这意味着这两个值始终保持其各自传感器的当前值。

当应用已标记起始高度且用户按下切换按钮时，将执行 else 块。由于 `DetermineAltitudeActivity` 将当前 GPS 和气压计值作为其成员数据的一部分来维护，因此计算相对高度就像计算 GPS 和气压计数据中当前高度与起始高度之间的差值一样简单。

与 `onSensorEvent()` 类似，`onToggleClick()` 使用标准压力常数和 MSLP（如果已填充）来计算高度。完成所有计算后，UI 会使用这些值进行更新以告知用户。

图 9-2 显示了用户标记当前高度、走上一段楼梯并计算相对高度后的 `DetermineAltitudeActivity` 屏幕截图。图 9-3 也显示了 `DetermineAltitudeActivity` 的屏幕截图，但这次是在用户走下同一段楼梯时计算的相对高度。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_214_0.png)

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_214_1.png)

图 9-2：相对高度增加

图 9-3：相对高度减少

请注意，随着高度增加，相对高度值为正；随着高度降低，相对高度值为负。

为完整起见，清单 9-11 显示了 DetermineAltitudeActivity 的完整实现。代码也可在本书的配套网站上找到。

## 清单 9-11：DetermineAltitudeActivity 的完整实现

```java
public class DetermineAltitudeActivity extends Activity
    implements SensorEventListener, LocationListener
{
    private static final String TAG = "DetermineAltitudeActivity";
    private static final int TIMEOUT = 1000; // 1 second
    private static final long MIN_TIME_SM_CONVERSION = (long)1E6;

    // System services
    private SensorManager sensorManager;
    private LocationManager locationManager;

    // UI Views
    private TextView gpsAltitudeView;
    private TextView gpsRelativeAltitudeView;
    private TextView barometerAltitudeView;
    private TextView barometerRelativeAltitudeView;
    private TextView mslBarometerAltitudeView;
    private TextView mslBarometerRelativeAltitudeView;
    private TextView mslpView;

    // Member state
    private Float mslp;
    private long lastGpsAltitudeTimestamp = -1;
    private long lastBarometerAltitudeTimestamp = -1;
    private float lastBarometerAccuracy = -1;
    private float lastLocationAccuracy = -1;
    private float lastBarometerValue;
    private double lastGpsAltitude;
    private double currentGpsAltitude;
    private boolean webServiceFetching;
    private long lastErrorMessageTimestamp = -1;

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.determine_altitude);
        getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);

        sensorManager =
            (SensorManager) getSystemService(Context.SENSOR_SERVICE);
        locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);

        gpsAltitudeView = (TextView) findViewById(R.id.gpsAltitude);
        gpsRelativeAltitudeView = (TextView) findViewById(R.id.gpsRelativeAltitude);
        barometerAltitudeView = (TextView) findViewById(R.id.barometerAltitude);
        barometerRelativeAltitudeView = (TextView) findViewById(R.id.barometerRelativeAltitude);
        mslBarometerAltitudeView = (TextView) findViewById(R.id.mslBarometerAltitude);
        mslBarometerRelativeAltitudeView = (TextView) findViewById(R.id.mslBarometerRelativeAltitude);
        mslpView = (TextView) findViewById(R.id.mslp);

        webServiceFetching = false;

        TextView standardPressure =
            (TextView) findViewById(R.id.standardPressure);
        String standardPressureString =
            String.valueOf(SensorManager.PRESSURE_STANDARD_ATMOSPHERE);
        standardPressure.setText(standardPressureString);
    }

    @Override
    protected void onResume()
    {
        super.onResume();

        List<String> enabledProviders = locationManager.getProviders(true);

        if (enabledProviders.isEmpty() || enabledProviders.contains(LocationManager.GPS_PROVIDER))
        {
            Toast.makeText(this,
                R.string.gpsNotEnabledMessage,
                Toast.LENGTH_LONG).show();
        }
        else
        {
            // Register every location provider returned from LocationManager
            for (String provider : enabledProviders)
            {
                // Register for updates every minute
                locationManager.requestLocationUpdates(provider,
                    60000, // minimum time of 60000 ms (1 minute)
                    0, // Minimum distance of 0
                    this,
                    null);
            }
        }

        Sensor sensor = sensorManager.getDefaultSensor(Sensor.TYPE_PRESSURE);

        // Only make registration call if device has a pressure sensor
        if (sensor != null)
        {
            sensorManager.registerListener(this,
                sensor,
                SensorManager.SENSOR_DELAY_NORMAL);
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
        locationManager.removeUpdates(this);
    }

    @Override
    public void onSensorChanged(SensorEvent event)
    {
        float altitude;
        currentBarometerValue = event.values[0];

        double currentTimestamp = event.timestamp / NS_TO_MS_CONVERSION;
        double elapsedTime = currentTimestamp - lastBarometerAltitudeTimestamp;
        if (lastBarometerAltitudeTimestamp == -1 || elapsedTime > TIMEOUT)
        {
            altitude = SensorManager
                    .getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE,
                            currentBarometerValue);
            barometerAltitudeView.setText(String.valueOf(altitude));
        }

        if (mslp != null)
        {
            altitude = SensorManager.getAltitude(mslp,
                    currentBarometerValue);
            mslBarometerAltitudeView.setText(String.valueOf(altitude));
            mslpView.setText(String.valueOf(mslp));
        }

        lastBarometerAltitudeTimestamp = (long) currentTimestamp;
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy)
    {
        // no-op
    }

    @Override
    public void onLocationChanged(Location location)
    {
        if (LocationManager.GPS_PROVIDER.equals(location.getProvider()))
        {
            if ((lastGpsAltitudeTimestamp == -1
                    || location.getTime() - lastGpsAltitudeTimestamp > TIMEOUT))
            {
                double altitude = location.getAltitude();
                gpsAltitudeView.setText(String.valueOf(altitude));
                lastGpsAltitudeTimestamp = location.getTime();
                currentGpsAltitude = altitude;
            }
        }

        float accuracy = location.getAccuracy();
        boolean betterAccuracy = accuracy < lastLocationAccuracy;
        if (mslp == null || (lastLocationAccuracy > -1 && betterAccuracy))
        {
            lastLocationAccuracy = accuracy;
            if (!webServiceFetching)
            {
                webServiceFetching = true;
                new MetarAsyncTask().execute(location.getLatitude(),
                        location.getLongitude());
            }
        }
    }

    @Override
    public void onProviderDisabled(String provider)
    {
        // no-op
    }

    @Override
    public void onProviderEnabled(String provider)
    {
        // no-op
    }

    @Override
    public void onStatusChanged(String provider, int status, Bundle extras)
    {
        // no-op
    }

    public void onToggleClick(View view)
    {
        if (((ToggleButton)view).isChecked())
        {
            lastGpsAltitude = currentGpsAltitude;
            lastBarometerValue = currentBarometerValue;
            gpsRelativeAltitudeView.setVisibility(View.INVISIBLE);
            barometerRelativeAltitudeView.setVisibility(View.INVISIBLE);
        }
        if (mslp == null)
        {
            mslBarometerRelativeAltitudeView.setVisibility(View.INVISIBLE);
        }
        else
        {
            double delta;

            delta = currentGpsAltitude - lastGpsAltitude;
            gpsRelativeAltitudeView.setText(String.valueOf(delta));
            gpsRelativeAltitudeView.setVisibility(View.VISIBLE);

            delta = SensorManager
                    .getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE,
                            currentBarometerValue)
                    - SensorManager
                            .getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE,
                                    lastBarometerValue);

            barometerRelativeAltitudeView.setText(String.valueOf(delta));
            barometerRelativeAltitudeView.setVisibility(View.VISIBLE);

            if (mslp != null) {
                delta = SensorManager.getAltitude(mslp, currentBarometerValue)
                        - SensorManager.getAltitude(mslp, lastBarometerValue);
                mslBarometerRelativeAltitudeView.setText(String.valueOf(delta));
                mslBarometerRelativeAltitudeView.setVisibility(View.VISIBLE);
            }
        }
    }

    private class MetarAsyncTask extends AsyncTask<Number, Void, Float>
    {
        private static final String WS_URL =
                "http://ws.geonames.org/findNearByWeatherJSON";

        private static final String SLP_STRING = "slp";

        /**
         * @see android.os.AsyncTask#doInBackground(Params[])
         */
        @Override
        protected Float doInBackground(Number... params)
        {
            Float mslp = null;
            HttpURLConnection urlConnection = null;

            try
            {
                // Generate URL with parameters for web service
                Uri uri =
``` 



### 清单 9-11（续）

```
Uri.parse(WS_URL)
.buildUpon()
.appendQueryParameter("lat", String.valueOf(params[0]))
.appendQueryParameter("lng", String.valueOf(params[1]))
.build();

// Connect to web service
URL url = new URL(uri.toString());
urlConnection = (HttpURLConnection) url.openConnection();

// Read web service response and convert to a string
InputStream inputStream =
new BufferedInputStream(urlConnection.getInputStream());

// Convert InputStream to String using a Scanner
Scanner inputStreamScanner =
new Scanner(inputStream).useDelimiter("\\A");
String response = inputStreamScanner.next();
inputStreamScanner.close();

Log.d(TAG, "Web Service Response -> " + response);

JSONObject json = new JSONObject(response);

String observation =
json.getJSONObject("weatherObservation")
.getString("observation");

// Split on whitespace
String[] values = observation.split("\\s+");

// Iterate of METAR string until SLP string is found
String slpString = null;
for (int i = 1; i < values.length; i++)
{
String value = values[i];

if (value.startsWith(SLP_STRING.toLowerCase())
|| value.startsWith(SLP_STRING.toUpperCase()))
{
slpString =
value.substring(SLP_STRING.length());
break;
}
}
}

// Decode SLP string into numerical representation
StringBuffer sb = new StringBuffer(slpString);
sb.insert(sb.length() - 1, ". ");

float val1 = Float.parseFloat("10" + sb);
float val2 = Float.parseFloat("09" + sb);

mslp =
        (Math.abs((1000 - val1)) < Math.abs((1000 - val2))) ?
                val1 :
                val2;
    }
    catch (Exception e)
    {
        Log.e(TAG, "Could not communicate with web service", e);
    }
    finally
    {
        if (urlConnection != null)
        {
            urlConnection.disconnect();
        }
    }

    return mslp;
}

@Override
protected void onPostExecute(Float result)
{
    long uptime = SystemClock.uptimeMillis();

    if (result == null
            && (lastErrorMessageTimestamp == -1
            || ((uptime - lastErrorMessageTimestamp) > 30000)))
    {
        Toast.makeText(DetermineAltitudeActivity.this,
                R.string.webServiceConnectionFailureMessage,
                Toast.LENGTH_LONG).show();
    }

    lastErrorMessageTimestamp = uptime;
    else
    {
        DetermineAltitudeActivity.this.mslp = result;
    }

    DetermineAltitudeActivity.this.webServiceFetching = false;
}
```

### 摘要

本章扩展了第 5 章中关于气压计的信息，并提供了利用压力数据计算高度的实现。这只是气压计的一个用途，但很可能会成为压力数据最常见的用例之一。

使用基于气压计的高度数据可以为位置数据增加另一个维度，因为它允许设备在不使用 GPS 的情况下提供更精细的位置信息。

本章展示的应用程序足够健壮，使用户可以立即开始尝试使用气压计，前提是他们拥有带有该传感器的设备。借助传感器 API、标准大气压常量和 SensorManager.getAltitude() 方法，使用气压计数据相当简单。

下一章将介绍 Android 开放配件开发套件 (AOA)。AOA 允许外部硬件通过 USB 与 Android 设备通信。

## 10

## Android 开放配件

## 本章内容

- 介绍 AOA
- 解释 AOA 的工作原理以及开发者为何可能希望使用它
- 介绍 AOA 的一些局限性
- 提供使用 AOA 的代码示例

Android 开放配件 (AOA) 是一种协议，允许 Android 设备通过 USB 与外部传感器和执行器交互。这一对 Android SDK 的补充对电子爱好者和移动专业人士都很令人兴奋，因为它打开了对现实世界输入（如温度变化）做出反应以及控制现实世界对象（如灯光）的可能性，而不受移动电话当前外形规格或其当前硬件传感器的限制。

## AOA 简史

AOA 是 Android SDK 中一个相对较新且未被充分利用的功能，仅由 Google 在 2011 年 5 月的 Google I/O 开发者大会上宣布。Android SDK 对外部硬件（如 USB 设备，以及在某种程度上 NFC）的官方支持仍处于早期阶段，API 的初级状态可能有助于解释为什么会存在一些特性（例如电源要求，将在后面章节中描述）。

在宣布 Android SDK 中的 AOA API 同时，Google 还宣布了基于流行 Arduino 硬件平台的 Android 开发套件 (ADK) 微控制器可用。结合外部硬件，不难看出移动电话如何从仅仅是蜂窝功能手机转变为“口袋里的小型计算机”，这些计算机可以作为从可穿戴计算到家庭自动化等各种应用程序的“大脑”。

目前，AOA 项目大多仍停留在爱好者领域，但随着 AOA 平台的成熟和开源硬件运动的发展，我们应该开始看到更多基于此协议构建的商业项目，这很像 Apple 的 MFi（Made for iPhone/iPad/iPod Touch）计划，该计划允许第三方开发者创建 30 针 dock 接口配件。而且，与 Apple 的 MFi 计划不同，AOA 免费使用，没有许可费，也无需签署保密协议。根据我们的经验，似乎 AOA 开发存在两个主要障碍：缺乏支持 AOA 的 Android 设备和缺乏具有电子经验的 Android 开发者；希望本章能帮助解决后一个问题！

## USB 主机与 USB 配件

如果没有 AOA，由于 USB 协议的性质，大多数 Android 设备的 USB 端口无法充当 USB 主机，因此无法向外部配件发送命令。AOA 采用了一种巧妙的变通方法：Android 设备进入一种特殊的配件模式，在该模式下，虽然它从技术上讲充当外部硬件的配件，但它向外部硬件发送信息，硬件将其解释为命令。与此同时，外部硬件可以向 Android 设备发送传感器信息。

在实际物理配置中，外部硬件是 USB 主机（它为总线供电并枚举连接的设备），而 Android 设备是 USB 配件。但是，为了避免混淆，本书将外部硬件称为配件，将 Android 设备称为设备，尽管主从角色基本上是颠倒的。

## 电源要求

配件必须以 5V 提供 500mA 的充电电源给 Android 设备。虽然像温度传感器这样的小型外部设备在连接时需要为 Android 智能手机或平板电脑充电似乎很奇怪，但这只是底层 USB 协议的局限性，而非 AOA 开发人员的疏忽。AOA 的这一部分几乎肯定会在未来发生变化，因为会开发出协议变通方法，或者会有更多设备原生支持充当 USB 主机。

## 支持的 Android 设备

尽管大多数未来的 Android 设备将支持 AOA，但即使 Android 硬件拥有足够的操作系统版本，也不需要支持配件模式。尽管 AOA 最初随 Android 3.1 针对平板电脑发布，并回移植到手机的 2.3.4 版本，但是否将 AOA 包含在操作系统中的决定由设备制造商做出。许多由 CyanogenMod 等流行固件分发商构建的自定义 Android ROM 不支持 AOA（尽管某些版本的 CyanogenMod 支持它）。

要确保 AOA 支持，建议使用运行 2.3.4、3.1、4.0 及更高版本的 Google Nexus 系列手机。如果您使用的是非 Nexus 手机或 Android 平板电脑，一种快速检查兼容性的方法是在...中搜索 Microchip Technology, Inc. 的 Basic Accessory Demo 应用。在

Android Market。（直接链接：https://play.google.com/store/apps/details?id=com.microchip.android.BasicAccessoryDemo_API12 用于平板电脑，https://play.google.com/store/apps/details?id=com.microchip.android.BasicAccessoryDemo 用于手机）。如果您无法查看或安装此应用，这表明您的手机不支持 AOA。Microchip 还在其网站上维护了一份兼容设备列表：http://microchip.com/android。

虽然这看起来可能是 Android 碎片化问题的最糟糕表现，但可以使用替代的外部硬件微控制器，例如 SparkFun IOIO，它向后兼容 Android 1.5。或者，您可以考虑放弃有线 USB 连接和当前的 AOA API，而是使用合适的 Arduino 扩展板通过 Bluetooth 或 WiFi 进行通信。继续阅读，了解 Android 支持哪些微控制器以及何时应该寻找其他解决方案。

## Android 开发套件 (ADK)

如前所述，Google 在发布 Android SDK 中的 AOA 支持的同时，宣布了一款基于 Arduino 的 ADK。Arduino 是一个开源单板微控制器系统，由于其易于学习的高级编程语言和不令人生畏的 IDE，简化了在多学科项目中使用电子设备的过程，因此在爱好者中变得流行。Arduino 有多种尺寸和外形规格，这增加了其作为微控制器平台的吸引力。有关各种 Arduino 的示例，请参阅图 10-1。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_226_0.png)

图 10-1：各种 Arduino 外形规格。LilyPad（左侧）用于可穿戴和柔性电子项目，典型的 Uno（右上角），以及 Mega ADK（右下角）。只有 Mega ADK 与 AOA 兼容。

最易于使用的 AOA 兼容 Arduino 是 Mega ADK。然而，尽管其主流流行度可能使 Arduino“品牌”与电子 DIY 等同，但重要的是要理解，ADK 也是一个开源平台（制作 Android 兼容开发套件的协议根据 Creative Commons 和 Apache 2.0 许可证授权），因此任何人都可以创建自己的自定义硬件。只要硬件具有集成的 USB 主机支持，并按照 Google 概述的 Android Accessory Protocol 实现，以便与通过 USB 连接的 Android 设备建立通信，并指示设备使用特殊的 AOA 配件模式，那么它就可以被视为 ADK 兼容。

Android 开发者门户在其 ADK 信息页面（http://accessories.android.com）上列出了一些供应商，但以下是一些值得注意的开发套件：

- Arduino Mega ADK (http://store.arduino.cc)：按照当今的标准，“典型”的 Arduino 是 Arduino Uno。Arduino Mega 2560 的编程方式与 Uno 完全相同，但 Mega 2560 的物理尺寸是其两倍，并拥有更多的闪存、SRAM 和 EEPROM 以实现更快的性能。更进一步的是，Mega ADK 是一款带有集成 USB 主机控制器的 Mega 2560。

本章的说明和代码示例将使用 Mega ADK。

- Seeed Studio Seeeduino (www.seedstudio.com/depot/seeeduino-adk-main-board-846.html)、SparkFun Electric Sheep (www.sparkfun.com/products/10745) 和 Modern Device Freeduino USB Host Board (http://shop.moderndevice.com/products/freeduino-usb-host-board)：Arduino 规范是开源的，因此任何人都可以制作 Arduino 兼容硬件，并使用 Arduino IDE 对其进行编程，而无需为每个微控制器学习新的编程语言。这些开发板是开源硬件优势的绝佳示例，因为这意味着可以提供具有不同规格的各种 ADK，具有竞争力的价格，甚至可以同时使用非 AOA API 向后兼容 1.5+ Android 设备。

- Microchip PIC24F Accessory Development Starter Kit (www.microchip.com/stellent/idcplg?IdcService=SS_GET_PAGE&nodeId=1406&dcDocName=en535673)：Microchip Technology 从事半导体芯片业务已有很长时间。相比之下，Arduino 才七岁（成立于 2005 年），仍是新来者，而 Microchip 则是 25 岁的资深老手（成立于 1987 年，作为现已倒闭的 General Instrument 的分拆公司）。

Microchip 的 PIC 微控制器系列广泛应用于嵌入式系统行业，可能出现在您今天使用的一些商业电子设备中。然而，这段悠久的历史可能解释了为什么大多数新电子爱好者以前从未听说过 PIC 芯片——Microchip 面向电气工程师，并且没有对其网站做太多改变来反映开源硬件运动日益增长的受欢迎程度。在 Microchip 网站上购物可能会令人困惑，PIC 开发环境（C 编程语言和名为 MPLAB 的 Microchip IDE）不如 Arduino IDE 友好。

因此，尽管有人认为 PIC24F 和即将推出的 PIC32 由于具有更好、更紧密集成的 USB 主机支持，在规格上更优，但许多其他因素使得很难向电子新手推荐 PIC 芯片。然而，如果您已经熟悉 PIC 芯片，那么这将是一个值得入手的优秀开发板。

另一方面，经验更丰富的硬件开发人员已经为我们完成了所有“艰苦工作”，许多基于 PIC 芯片组的衍生 ADK 已经创建，例如即将讨论的 IOIO，以及即将支持 ADK 的开发板，例如 Pinguino (http://pinguino.cc/)，它们允许您使用 BASIC 或 C 语言编写固件代码，甚至可以使用与 Arduino 编程语言匹配的语言。

## Arduino 兼容

想知道官方 Arduino 产品与标有“Arduino 兼容”的产品之间有什么区别吗？官方 Arduino 开发板仍由各种公司设计和制造，但他们支付许可费以资助 Arduino 平台的持续工作。他们还与 Arduino 团队合作，以确保兼容性和质量。但是，话虽如此，请不要认为这意味着非官方 Arduino 开发板必然是劣质产品——它们只是开源生态系统的一部分。

- SparkFun IOIO (www.sparkfun.com/products/10748)：IOIO（发音为“yo-yo”）是一个非常有趣的 Android 兼容微控制器，因为它比 Google AOA 宣布早一个月，并且使用完全不同的通信协议。IOIO 没有使用 ADK 所需的 Android Accessory Protocol，而是巧妙地使用了 Android Debug Bridge (ADB) 传输的信息，ADB 常用于在测试连接到计算机的 Android 应用程序时记录调试消息。最近，已添加了测试版 AOA 支持，为 IOIO 构建的应用程序会先尝试使用 AOA，然后优雅地回退到 ADB，用于非 AOA 手机和平板电脑。

就价格而言，IOIO 为 50 美元，而 Mega ADK 为 80 美元，这对钱包非常有吸引力。IOIO 基于前一条要点中讨论的 Microchip PIC 芯片组，这部分解释了价格差异。IOIO 开发板上已预装固件（与基于 Arduino 的 ADK 不同），因此您需要编写的唯一代码是 Android 应用中的 Java 代码。

出于所有这些原因，IOIO 听起来可能明显优于 AOA，但 IOIO 有两个主要缺点。首先，ADB 功能非常强大——您可以通过 ADB 做几乎所有事情。配件可能会通过 ADB 损坏 Android 设备，无论是出于恶意还是由于编码不佳。因此，我个人不会愿意将我的设备连接到我自己未构建的基于 IOIO 的配件。如果您想大规模生产并销售 Android 配件，这将是一个严重问题。其次，要连接到基于 IOIO 的配件，用户必须打开 Settings ➞ Applications ➞ Development，并勾选允许 USB 调试的复选框（虽然这只需做一次）。要向非技术背景的公众销售基于 IOIO 的产品，您必须向他们展示如何启用该功能，并让他们放心地启用它。Google 可以更改 ADB 来绕过这些问题，但在这个阶段，这似乎不太可能，而且可能不明智。

如需更详细的比较，请参阅 IOIO 创建者 Ytai Ben-Tsvi 的这篇博客文章：http://ytai-mer.blogspot.com/2011/06/ioio-over-openaccessory-adk-available.html。

除了这些设备之外，还可以通过添加预装的 USB 主机扩展板（例如 Circuits@Home 上列出的那些）来使几乎任何微控制器支持 AOA。




网站：www.circuitsathome.com/products-page/arduino-shields/. 请参阅图 10-3，了解面包板扩展板如何置于 Arduino Mega 之上。

## 硬件组件

Arduino 微控制器开发板（参见图 10-2）通常由微控制器芯片、USB 或其他连接接口，以及带有通知 LED（发光二极管）的支持电路组成。传感器可以通过开发板的引脚排头进行接口连接，通常使用扩展板。扩展板可能是裸露的面包板（没有电子元件，但有一排用于焊接元件的孔），或者带有预焊元件。（参见图 10-3。）例如，扩展板可以提供 Ethernet/WiFi/USB/XBee 连接、提供 SD 卡存储，或容纳各种传感器和执行器。尽管微控制器的可能电源电平较低，但较大的设备（例如大型电机）可以使用继电器进行控制。继电器是电子开关——它们允许控制器仅通过一个小控制电压信号就打开或关闭大的外部电流。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_229_0.png)

图 10-2：Arduino ADK 开发板的特写视图

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_229_1.png)

图 10-3：Arduino Mega“面包板”扩展板。扩展板与引脚排头接口并置于微控制器开发板之上。传感器或其他设备可以置于扩展板上。

## 软件组件

对于 Android Open Accessory，您需要两个程序：一个在 Android 设备上运行的 Android 程序，以及另一个在 Arduino 上运行的程序。在 Arduino 上运行的程序在在线 Android SDK 文档中被称为 *固件*，但大多数 Arduino 用户会将此程序称为 *草图*。（草图这个术语类似于能够拿起铅笔快速画出某物的想法；Arduino 开发旨在快速和简单。）

Arduino 开发板连接到 Android 设备后，通信立即开始，相关应用程序启动（如果未安装该应用，用户将被引导至 Google Play 下载该应用）。

Arduino 平台既是硬件也是软件。Arduino 软件组件由一个简化的 IDE 组成，包含标准编程语言编译器和运行在开发板上的引导加载程序。Arduino 草图使用 Arduino 编程语言编写，该语言是 C++ 上的一个薄层。具有 C、C++、Java 或名为 Processing (www.processing.org) 的类似开源项目经验的程序员应该会发现 Arduino 语法非常容易学习。

草图通过单击 Arduino IDE 上的 Upload 按钮上传到开发板。（Arduino IDE 不是 Eclipse 的一部分，它是一个独立程序，需要从 www.arduino.cc 下载。）上传后，草图首先运行 setup 函数，然后只要 Arduino 正在接收电源且代码中没有错误，就会无限循环。如果移除电源，开发板在下次通电时会保留草图。图 10-4 显示了 Arduino IDE 和一个包含两个必需方法（出人意料地名为 `setup()` 和 `loop()`）的精简草图。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_230_0.png)

图 10-4：Arduino IDE 和一个基本的 Arduino 草图

有关 Arduino 环境的更多信息将在本章后面的“使用 Arduino 软件入门”部分中讨论。

## AOA 传感器与原生设备传感器对比

开发者可以仅使用 Android 设备中的原生传感器（例如加速度计）完成许多事情。但是，有时设备上的传感器无法提供应用程序所需的数据。设备可能没有提供所需数据的传感器，或者设备上的传感器在其报告的数据中可能不提供足够的精度和/或灵敏度。例如，无法使用 Android 设备很好地测量风速、血液酒精水平或环境温度。（Android 设备中的温度传感器测量 CPU 温度——如果您想要室温，则需要外部传感器。）此外，尽管较新设备的设备内传感器灵敏度有所提高，但总会存在这样一些情况：存在灵敏度远高的传感器，但无法集成到 Android 设备中。例如，MEMS 陀螺仪远不如大型、笨重的光纤陀螺仪，外部光传感器可能检测到比内置光传感器所能测量的更广泛的光照水平。总的来说，AOA 传感器具有远大得多的感知可能性。

## 超越传感器的 AOA

易于与 AOA 接口的常见传感器包括温度、光、电容（触摸）传感器、加速度计、陀螺仪和磁力计。操纵杆或其他输入设备也很常见。

当然，Arduino 不仅限于收集传感器信息——它还可以作用于环境。传感器的对应物是执行器。执行器包括电机、灯光和蜂鸣器，以及许多可以使用继电器切换的较大组件。

## AOA 局限性

Arduino 具有有限的采样频率，这限制了处理快速变化的传感器信号的能力。该频率对于模拟（波形类）和数字（阶梯类）输入不同，并且因 Arduino 开发板的品牌和型号而异。例如，Arduino Mega 的模拟输入可采样高达 10 kHz（每秒 10,000 次），而其数字输入可以每条指令周期读取一次，即 16 MHz（每秒 1,600 万次）。当然，无法测量变化速度快于采样频率的信号（甚至无法测量采样频率的五分之一或十分之一，因为您通常需要多个数据点才能充分定义快速值波动）。这意味着，例如，模拟输入不能直接用于感知 FM 无线电波频率（~100 MHz）甚至通过麦克风感知高音可听声音（人类听觉的频率上限约为 20 kHz）。以低于您试图测量的频率进行采样所引起的问题称为混叠错误。例如，您可以想象，如果海浪每 10 秒拍打一次海滩，而我每 60 秒只测量最近一次海浪的波高一次，我将无法确切知道每个海浪的位置，甚至不知道它们每 10 秒拍打一次——我完全不知道。可以使用巧妙的电气工程变通方法，但这些是高级主题，不在本讨论范围内。

此外，尽管 AOA 可以直接感知许多数字和一些模拟传感器的输出，但并非所有传感器都可以简单地插入微控制器。通常需要某种电路来将传感器与 Arduino 接口。这些电路可能会对传感器的信号进行缩放或其他操作，以将其转换为 Arduino 可以处理的电压。

## AOA 与温度感知

作为使用 AOA 的一个简单示例，本章讨论如何使用 AOA 从外部温度传感器收集读数。在示例中，使用带有 10 位模数转换器的 Arduino 开发板。这意味着，当传感器在模拟输入引脚上施加 0 到 5 伏特之间的电压时，它将被映射到 0 到 1023 之间的值。这产生了读数之间的分辨率，即 5 伏特 / 1024 个单位，或每个单位 0.0049 伏特（4.9 毫伏）。

假设您使用的是由 Microchip (www.microchip.com/wwwproducts/Devices.aspx?DocName=en222230) 制造的 MCP9700/9701A 温度传感器。如果您购买此元件，您需要选择后缀为 TO 而非 LT 或 TT 的型号。这些指的是封装和外形尺寸——TO 具有长引线，易于为您的目的连接，而其他型号则是表面贴装且只有短短的引脚。您可以通过搜索这些元件的图片（例如，在类似 http://digikey.com 的元件供应商网站上）来验证这一点。

接下来，从 Microchip 网页下载数据手册，方法是在该网页文档部分的蓝色数据手册标题正下方查找（下载链接名为 MCP9700/01 - 低功耗线性有源热敏电阻 IC），或使用元件的型号进行网页搜索。如果您不熟悉技术数据手册，Sparkfun 网站 (www.sparkfun.com/tutorials/223) 上有一个简短教程。

查看数据手册时，会看到传感器的图片（您需要的是带有长引线的那个，在数据手册中称为 3-Pin TO-92）。引脚标记为 VDD、VOUT 和 GND。VDD 引脚是获取电源的地方——通过将其连接到 Arduino 开发板上标记的任何 +5V 输出，将 +5 伏特连接到该引脚。GND 引脚是接地引脚，即电路的另一端——将其连接到 Arduino 开发板上的 GND 引脚排头。VOUT 引脚是信号输出的地方。该信号是一个电压，您将对其进行测量，然后如稍后所述将其映射回现实世界温度。您可以将此引脚连接到任何标记为 Analog In 的编号引脚排头。在本示例中，您可以将其连接到引脚编号 A3。

要建立这三个电气连接，您可以将三根长线剪切或焊接到引线上，并将自由端推入引脚排头。或者，如果您有一块 +5V、GND 和模拟输入引脚靠得很近的开发板，您可以直接将未修改传感器的三个引线推入引脚排头（例如，您可以在 Arduino Mega 上使用模拟输入编号 0 来执行此操作）。

在数据手册中，您会注意到电压被缩放为温度系数 19.5 mV/°C（此处列出为典型值——如果您愿意，可以校准单个传感器）。0°C 时的输出电压也缩放为 400 mV（典型值）。因此，传感器输出的电压为 Vout[mV] = k[mV/°C] * [T(°C) + 400 mV]（单位写在方括号中），其中 k 是温度系数，T 是您要测量的温度，V0 是 0 °C 时的输出电压。

换句话说，当实际室温为 25°C 时，温度传感器输出的电压为 Vout[mV] = 19.5 * 25 + 400 = 887.5 mV。如果将其从毫伏转换为伏特，887.5


mV = 0.8875 V。接下来，假设此温度传感器直接插入本节第一段中描述的模拟输入引脚。你会发现 (0.8875 伏特 / 5 伏特) * 1024 单位 = 181.8。因此，887.5 mV 介于可能的数字值 181 和 182 之间，并且更接近 182。因此，在 0 到 1023 单位的范围内，微控制器会将来自传感器的信号注册为 182 单位。在代码中查找温度就像从微控制器获取该 182 数字并反向计算以发现温度为 25°C 一样简单。

## 实现

本章已介绍示例应用，现在是讨论实际实现的时候了。实现包括 Arduino 草图代码以及在 Android 设备上运行的代码。该代码基于可从 http://developer.android.com/guide/topics/usb/adk.html 下载的 ADK 包。ADK 包包含用于与多种输入和输出交互的代码。本节简化了 ADK 包的应用，以便解释一个完整、简单的代码示例，该示例从特定温度传感器收集数据。在讨论代码之前，需要简要讨论使用 AOA 所需的条件以及如何启动 Android 软件。

## 要求

以下是使用 AOA 所需的最低要求列表：

- 兼容 AOA 的 Android 设备。在尝试此示例之前测试兼容性，请参阅“受支持的 Android 设备”部分，以获取 Google Play 上可用的 Microchip AOA 演示应用的链接。
- 与 Arduino 兼容的微控制器开发板，如前面“Android 开发套件 (ADK)”部分所述。如果您不确定，我们推荐 Arduino Mega ADK。
- 一个“面包板”或面包板扩展板（参见图 10-3）。许多供应商都有面包板扩展板出售；只需搜索“适用于 Arduino Mega 的原型面包板扩展板”。例如，www.bizoner.com/prototype-shield-protoshield-with-bread-board-for-arduino-mega-p-1383.html 上显示的“带面包板的 ProtoShield”已预装引脚排，并提供将元件焊接到裸板上的选项，或者将元件（无需焊接）推入白色原型面包板的孔中，以便在元件半永久焊固到位之前进行快速原型制作。
- 一个温度传感器。此示例使用 Microchip MCP9701/9701A 温度传感器。如果您选择不同的温度传感器，可能需要调整计算。

## 开始使用 Arduino 软件

在使用 AOA 之前，必须下载 Arduino IDE。您可以在 http://arduino.cc 的 Download 选项卡下找到 Arduino 开发软件。重要警告是 Arduino 最近发布了 1.0 版并进行了许多重大升级；一些 API 方法名称已更改。Google 提供的 Android AOA 库未升级，因此不同步，Arduino 编译器在 1.0 版中会产生许多错误。对于这些示例，您应该下载 Arduino IDE 的 0023 版本，而不是 Arduino 1.0 版本——在下载页面，向下滚动到 Previous IDE Versions 部分。

根据入门页面（http://arduino.cc/en/Guide/HomePage）中链接的特定计算机平台说明，将 Arduino IDE 安装到您的 Mac、Windows 或 Linux 机器上。Windows 的驱动程序安装可能有点棘手，请特别注意说明的那部分。

Arduino 对初学者非常友好，并预打包了代码示例，可通过顶部菜单栏的 File ➤ Examples 在 IDE 中查看。Arduino 网站上还提供其他教程和参考指南。一旦您熟悉将示例草图上传到开发板，请继续阅读。

下一步是设置用于 AOA 的 Android 开发环境。您可以按照网页上“安装 Arduino 软件和必要库”部分的说明，在 http://developer.android.com/guide/topics/usb/adk.html 进行操作。

既然开发环境已设置好，讨论将转向实际实现。首先讨论 Arduino 代码（参见清单 10-1），然后讨论 Android 代码。在其余实现部分，假设温度传感器已连接到引脚。

### Arduino 草图

通过在 Arduino IDE 顶部菜单中选择 File ➤ New 创建 Arduino 项目。将出现一个新的空白窗口。将此文件另存为 Arduino_Temp_Sensor.pde。

所有 Arduino 项目都必须声明 setup() 和 loop() 方法。您最初应各运行一次，以确保微控制器没有之前的程序，并且 loop() 方法还会检查开发板的存在。

```
/* The two essential methods for any Arduino sketch:
setup() and loop(). Run both of them once to ensure a
clear and functional board. */
void setup();
void loop();

/* Now declare setup() for real. This method will run
once after the board has been powered on or reset. */
void setup()
{
}

/* Now declare loop() for real. This method will continue
to loop until Arduino is powered down or reset. */
void loop()
{
}
```

用于调试和消息日志记录，请使用 Arduino 的串行通信监视器。当您的 Arduino 通过 USB 连接到计算机时，您可以使用 Serial.print() 或 Serial.println() 命令从微控制器获取有用信息。要打开串行监视器，请从顶部菜单选择 Tools > Serial Monitor，并确保它与您在 Arduino 草图中使用 Serial.begin() 命令定义的波特率匹配。有关串行通信的更多信息，请访问 Arduino 文档：http://arduino.cc/en/Serial/Begin。有关 Serial.print() 命令的更多信息，请访问：http://arduino.cc/en/Serial/Print。

### 以下是更新后的 setup() 方法：

```
void setup()
{
    // start serial debugging
    Serial.begin(115200);
    Serial.print("AOA has run setup().");
    Serial.print("Ready to start reading the temp...");
}
```

如前所述，我们将把温度传感器的输入引脚插入标记为 A3 的 Arduino ADK 模拟输入引脚。常量很有用，因为如果您重新组织电路布局，只需更改一个数字即可。以下代码行定义了一个名为 TEMP_SENSOR 的常量，并将其设置为引脚 A3。与 Java 编程类似，Arduino 常量通常在文件开头声明。

```
#define TEMP_SENSOR A3 // the temperature sensor pin
```

要从传感器获取数据，在 loop() 方法中，使用 Arduino 的 analogRead() 方法读取温度传感器模拟输入引脚的电压，并将其存储为无符号 16 位变量（uint16）。

读取可能需要 100 微秒，具体取决于微控制器，因此在这种情况下，最大读取速率将为 10kHz。您可以在制造商网站上查询特定 Arduino 的模拟引脚读取速度。但是，温度在一秒钟的几分之一内变化不大，因此如果您不想以最大读取速率获取数据，可以使用 delay() 方法通过时间延迟来减慢速度。使用延迟也有好处，可以避免不必要地使用系统资源；但是，Arduino 设备需要一定的及时性才能维持 AOA 连接，因此 100 ms 的延迟是理想的。

### 以下是带有串行调试的更新后的 loop() 方法：

```
void loop()
{
    // Read the voltage from the sensor
    uint16_t val;
    val = analogRead(TEMP_SENSOR);
    Serial.println(val, HEX);
    Serial.write(val);
    // Delay for 100 milliseconds.
    delay(100);
}
```

从温度传感器获取数据只需这些！清单 10-1 显示了完整的 Arduino 草图。正如您所见，这就是它们被称为草图的原因！

要测试草图，请上传到您的 Arduino ADK 并打开 Arduino 串行监视器。您将看到监视器输出 ADK has run setup()，后跟 Ready to start reading the temp...，然后是一系列“val=##”，其中 ## 将是 0 到 1023 之间的数字。这不是实际温度，而是基于传感器温度系数的数字。即将在后续部分讨论的 Android 应用将处理数学计算，将传感器数据转换为摄氏度读数。

触摸温度传感器或将暖灯泡对准您的可变电路，以查看温度系数增加。移除热源并观察 val 变量减少。如果您看不到此变化，请确认您的电路接线正确。根据将元件插入面包板的方向，很容易混淆 5V 和 GND 引脚，或者将引脚 A3 的插槽与附近的引脚混淆。

### 清单 10-1：用于在没有 AOA 设备的情况下读取温度数据的 Arduino 草图 Arduino_Temp_Sensor.pde

```
#define TEMP_SENSOR A3 // the temperature sensor pin

/* The two essential methods for any Arduino sketch:
setup() and loop(). Run both of them once to ensure a
clear and functional board. */
void setup();
void loop();

/* Now declare setup() for real. This method will run
once after the board has been powered on or reset. */
void setup(){
// start serial debugging
Serial.begin(115200);
Serial.println("AOA ADK has run setup().");
Serial.println("Ready to start reading the temp...");
}

/* Now declare loop() for real. This method will continue
to loop until Arduino is powered down or reset. */
void loop(){
// Read the voltage from the sensor
uint16_t val;
val = analogRead(TEMP_SENSOR);
Serial.print("val=");
Serial.println(val, HEX);

// Delay for 100 milliseconds.
delay(100);
}
```

在之前的草图基础上，让我们添加 AOA 功能。首先，您必须使用 #include 指令包含一些 Arduino 库和类。您应该已经安装了这些库

ies 作为设置的一部分。这些语句放在草图的最顶部。Max3421e 和 Usb 库用于 USB 主机控制：

```
// the USB Host libraries
#include <Max3421e.h>
#include <Usb.h>
```

AndroidAccessory 是 Google 提供的 C++ 类，用于实例化 Android 配件协议：

```
// the AOA library
#include <AndroidAccessory.h>
```

现在你已准备好在 Arduino 代码中实现 AOA 功能！实例化一个名为 acc 的 AndroidAccessory 类新实例，并定义与开发板关联的元数据。

```
// create an instance of the AndroidAccessory class
AndroidAccessory acc("Manufacturer name",
    "Model",
    "Description",
    "Version",
    "URI",
    "http://www.example.com",
    "Serial number");
```

通过使用 Android 意图过滤器，Android 设备可以读取此元数据，以确定当手机或平板电脑通过 USB 插入 ADK 开发板时启动哪个应用。Android 应用仅使用制造商、型号和版本信息来确定配件何时连接；描述、URI 和序列号未被意图过滤器使用。

继续，如果你还记得本章前面提到的内容，Arduino 正在作为 Android 设备的 USB 主机，因此 Arduino 有义务向手机供电 5V。AndroidAccessory 类的 powerOn() 方法是一个便捷方法，它只是调用 Max3421e 库中的 powerOn() 方法。在你的 setup() 方法中调用 powerOn()：

```
void setup()
{
    // start serial debugging
    Serial.begin(115200);
    Serial.print("\n\rADK has run setup().");
    Serial.print("Ready to start reading the temp...");
    // Power up the USB host controller
    acc.powerOn();
}
```

要检查 Android 设备是否通过 USB 连接且 Android 应用已启动，请在 loop() 中使用 AndroidAccessory 类的 isConnected() 方法。对于我们的温度传感器示例代码，如果 AOA 设备已连接，则开始读取温度传感器。否则，不执行任何操作。

```
void loop()
{
    if (acc.isConnected())
    {
        // Read the voltage from the sensor
        uint16_t val;
        val = analogRead(TEMP_SENSOR);
        Serial.print("val=");
        Serial.println(val, HEX);
    }
    // Delay for 100 milliseconds.
    delay(100);
}
```

对于其他 Arduino 项目，你可能希望使用 else 条件来检测最近断开连接的设备，并将 Arduino 电路重置为默认状态。例如，如果你的 Android 应用上的按钮打开一个 LED，那么当设备从 Arduino 开发板断开连接时，关闭 LED 是合理的。

```
if (acc.isConnected())
{
    // turn on LED
}
else {
    // device may have been disconnected so turn off LED
}
```

最后，让 Arduino 和 Android 双向发送数据。AndroidAccessory 类中有两个方法，顾名思义：read() 和 write()。对于温度传感器，数据被打包为三个字节。这样做的原因是模拟输入引脚报告的值将是 0 到 1023 之间的数字，因此我们需要至少两个字节来容纳最大 1023 的值。（一个字节（8 位）最多可容纳 2^8 - 1 = 255 的值。）将两个较小的字节打包和解包为较大数字的方法分别在 Arduino 草图和 Android 代码中显示。第三个字节（实际上，我们发送的第一个字节）只是用于指定读数指的是哪个传感器或执行器。我们只有一个传感器，因此在这个简单示例中，我们将此字节设置为零，但很明显我们可以选择其他数字来指代其他传感器或执行器。

```
if (acc.isConnected())
{
    // Read the voltage from the sensor
    uint16_t val;
    val = analogRead(TEMP_SENSOR);
    Serial.print("val=");
    Serial.println(val, HEX);
}
// Declare a message to be sent to the Android device
byte msg[3];
// default to 0 for the first sensor
msg[0] = 0x0;

/* Repack val into two bytes. (This is unpackaged
by the composite method in the Android code.)
>> is a right-shift operator, so >> 8 moves all the
bits in val to the right by 8 places.
For more information, look up bitwise operations in
the C programming language. */
msg[1] = val >> 8;
msg[2] = val & 0xff;

// Finally, send the message to the Android device
acc.write(msg, 3);
}
```

温度传感器示例不使用 read()，但对于你的其他 Arduino 项目，你可以使用它来读取来自 Android 手机的输入，例如 UI 按钮上的开/关按压、UI 滑块中的一组数字，或者你的应用想要发送到 Arduino 的任何其他内容。

## LISTING 10-2: 用于在没有 AOA 设备的情况下读取温度数据的 Arduino 草图 Arduino_Temp_Sensor_with_AOA.pde

```
// the USB Host libraries
#include <Max3421e.h>
#include <Usb.h>

// the AOA library
#include <AndroidAccessory.h>

#define TEMP_SENSOR A3 // the temperature sensor pin

// create an instance of the AndroidAccessory class
AndroidAccessory acc("Manufacturer name",
    "Model",
    "Description",
    "1.0",
    "http://www.example.com",
    "Serial number");

/* The two essential methods for any Arduino sketch:
setup() and loop(). Run both of them once to ensure a
clear and functional board. */
void setup();
void loop();

// Now declare setup() for real. This method will run
once after the board has been powered on or reset. */
void setup()
{
    // start serial debugging
    Serial.begin(115200);
    Serial.println("\r\nADK has run setup().");
    Serial.println("Ready to start reading the temp...");

    // Power up the Android device.
    acc.powerOn();
}

/* Now declare loop() for real. This method will continue
to loop until Arduino is powered down or reset. */
void loop()
{
 if (acc.isConnected())
 {
 // Read the voltage from the sensor
 uint16_t val;
 val = analogRead(TEMP_SENSOR);
 Serial.print("val=");
 Serial.println(val, HEX);

 // Declare a message to be sent to the Android device
 byte msg[3];

 // default to 0 for the first sensor
 msg[0] = 0x0;

 /* Repackage val into two bytes. (This is unpackaged
 by the composeInt method in the Android code.)
 >> is a right-shift operator, so >> 8 moves all the
 bits in val to the right by 8 places.
 For more information, look up bitwise operations in
 the C programming language. */
 msg[1] = val >> 8;
 msg[2] = val & 0xff;

 // Finally, send the message to the Android device
 acc.write(msg, 3);
 }

 // Delay for 100 milliseconds.
 delay(100);
}
```

正如你在 LISTING 10-2 中加粗的代码区域所见，在 Arduino 固件中实现 Android 配件协议只需大约六行代码——其中三行是预存在库的导入。与 Android 设备通信只需使用 acc.write() 发送数据或 acc.read() 写入数据。在 Arduino 端入门就这么简单！

单击 Verify 按钮编译草图，并确认没有错误。当 Arduino IDE 的状态栏指示编译完成时，确保你的 Arduino 已插入计算机，并通过单击 Upload 按钮将草图上传到 Arduino。当状态栏指示上传完成时，就可以转到 Android 代码了。

## Android 代码

首先概述一下：Android 代码位于 BaseActivity 中。在 BaseActivity 访问任何 USB 配件之前，它必须获得这样做的权限。在获得用户许可后，BaseActivity 初始化 USBManager 并使用它连接到温度传感器。连接后，BaseActivity 从传感器读取数据并更新用户界面。

首先，创建一个名为 accessory_filter.xml 的 XML 文件，它提供制造商、型号和版本信息，以便在连接正确配件时启动应用。

将此文件保存到项目的 res/xml 文件夹中。这必须与你在 Arduino 草图中创建 AndroidAccessory 实例时提供的制造商、型号和版本信息元数据完全匹配。XML 文件的内容在 LISTING 10-3 中有示意。

## LISTING 10-3: xml/accessory_filter.xml

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <usb-accessory manufacturer="Manufacturer name" model="Model" version="1.0" />
</resources>
```

如果用户运行应用时未连接配件，应用会显示提示以连接配件。如果在应用未运行时连接了配件，Android 会运行该应用。

其次，确保应用的最低 SDK 设置为至少 API 级别 10。如果你仅针对 2.3.4+ Android 手机部署，请再次检查你是否定位到 2.3.3 Google API 库，如图 10-5 所示，因为 AOA 是通过库从 3.1 回移植的。（设置面板中不存在 2.3.4 的复选框！）

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_241_0.png)

### 图 10-5：部署到手机时，请确保已勾选 2.3.3 Google 库。

在清单文件中，检查设备是否支持 AOA。如果你使用的是 2.3.4+ Android 手机，请在清单中包含这两个元素：

```
<uses-sdk android:minSdkVersion="10" />
<uses-library android:name="com.android.future.usb.accessory" />
```


如果你使用的是 3.1+ 的 Android 手机或平板，则 `<uses-library>` 不是必需的——相反，只需将最低 SDK 设置为至少 12。在这种情况下，应用将使用平台 API 而不是附加库：

```
<uses-sdk android:minSdkVersion="12" />
<uses-feature android:name="android.hardware.usb.accessory" />
```

此外，对于所有 Android OS 版本，添加一个 intent 过滤器，以便在通过 USB 连接到配件过滤器 XML 中列出的匹配设备时立即启动应用：

```
<intent-filter>
<action android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED" />
</intent-filter>
<meta-data
android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED"
android:resource="@xml/accessory_filter" />
```

清单 10-4 显示了适用于 3.1+ AOA 兼容设备的完整 AndroidManifest.xml 文件，其中针对 2.3.4+ 设备的变体已被注释掉，供你参考。

## 清单 10-4: AndroidManifest.xml

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
package="com.example.temperaturesensor"
android:versionCode="1"
android:versionName="1.0" >
<-- Android 2.3.4+ devices: -->
<-- <uses-sdk android:minSdkVersion="10" /> -->
<-- Android 3.1+ devices -->
<uses-sdk android:minSdkVersion="12" />
<-- Android 3.1+ devices: -->
<uses-feature android:name="android.hardware.usb.accessory" />
<application android:icon="@drawable/icon" android:label="@string/app_name">
<-- Android 2.3.4+ devices: -->
<-- <uses-library android:name="com.android.future.usb.accessory" /> -->
<activity android:name="BaseActivity"
android:label="@string/app_name">
<intent-filter>
<action android:name="android.intent.action.MAIN" />
<category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
<intent-filter>
<action android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED" />
</intent-filter>
<meta-data
android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED"
(UsbAccessory) intent.getParcelableExtra(UsbManager.EXTRA_ACCESSORY);
```

## 清单 10-4（续）

```
android:resource="@xml/accessory_filter" />
</activity>
</application>
</manifest>
```

在 BaseActivity 类中，2.3.4 和 3.1 设备之间还有另外两个区别，因为 android.hardware.usb 包的编写方式要求以与使用库时不同的方式实例化 UsbManager 和 UsbAccessory 对象。

如果你使用的是 2.3.4 Android 手机，应以以下方式获取 UsbManager 和 UsbAccessory 的引用：

```
import com.android.future.usb.UsbAccessory;
import com.android.future.usb.UsbManager;
UsbManager manager = UsbManager.getInstance(this);
UsbAccessory accessory = UsbManager.getAccessory(intent);
```

如果你使用的是 3.1+ Android 手机或平板，应以以下方式获取 UsbManager 和 UsbAccessory 的引用：

```
import com.android.hardware.usb.UsbAccessory;
import com.android.hardware.usb.UsbManager;
UsbManager manager = (UsbManager) getSystemService(Context.USB_SERVICE);
UsbAccessory accessory = (UsbAccessory)
intent.getParcelableExtra(UsbManager.EXTRA_ACCESSORY);
```

完整代码见清单 10-5，但以下是一些可能需要为所有 AOA 项目进一步阐述的要点。

## Arduino 与 Android 之间的通信

如果你在好奇允许 Arduino 与 Android 设备双向通信的协议是什么，你可能会感兴趣地知道，它在从连接的 Arduino 设备读取传感器数据时，只是使用了 Android FileInputStream 的一个实例（向 Arduino 设备写入命令时则使用 FileOutputStream）。这非常类似于使用原生 OS 协议从系统文件或缓冲区读写数据，只不过这里不是文件，而是一个微控制器！

由于这些代码语句不在同一个方法中，以下是 BaseActivity.java 中需要留意的一些语句：

- 在 openAccessory() 方法中：

```
mFileDescriptor = mUsbManager.openAccessory(accessory);
// ...
FileDescriptor fd = mFileDescriptor.getFileDescriptor();
mInputStream = new FileInputStream(fd);
```

- 以及在 run() 方法中：

```
ret = mInputStream.read(buffer);
```

## 清单 10-5: BaseActivity.java

```
package com.example.temperaturesensor;

import java.io.FileDescriptor;
import java.io.FileInputStream;
import java.io.IOException;
import java.text.DecimalFormat;

import android.app.Activity;
import android.app.PendingIntent;
import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.content.IntentFilter;
import android.os.Bundle;
import android.os.Handler;
import android.os.Message;
import android.os.ParcelFileDescriptor;
import android.util.Log;
import android.widget.TextView;

// for Android 2.3.4+ devices:
/*
import com.android.future.usb.UsbAccessory;
import com.android.future.usb.UsbManager;
*/

// for Android 3.1+ devices
import android.hardware.usb.UsbAccessory;
import android.hardware.usb.UsbManager;

public class BaseActivity extends Activity implements Runnable
{
    private static final String TAG = "AOA_BaseActivity";
    private static final String ACTION_USB_PERMISSION =
        "com.example.aoa_tempsensor.action.USB_PERMISSION";
    private static final int MESSAGE_TEMPERATURE = 2;
    private static final DecimalFormat TEMP_FORMATTER =
        new DecimalFormat("###.# " + (char) 0x00B0 + "C");

    private UsbManager mUsbManager;
    private PendingIntent mPermissionIntent;
    private boolean mPermissionRequestPending;
    private UsbAccessory mAccessory;
    private ParcelFileDescriptor mFileDescriptor;
    private FileInputStream mInputStream;
    private TextView mTemperatureValue;

    private Handler mHandler = new Handler()
    {
        @Override
```

## 清单 10-5（续）

```
public void handleMessage(Message msg)
{
    if (msg.what == MESSAGE_TEMPERATURE)
    {
        handleTemperatureMessage((Integer) msg.obj);
    }
}
private final BroadcastReceiver mUsbReceiver = new BroadcastReceiver()
{
    @Override
    public void onReceive(Context context, Intent intent)
    {
    String action = intent.getAction();
    if (ACTION_USB_PERMISSION.equals(action))
    {
        synchronized (this)
        {
        // 2.3.4 devices:
        // UsbAccessory accessory = UsbManager.getAccessory(intent);
        // 3.1+ devices:
        UsbAccessory accessory = (UsbAccessory)
        intent.getParcelableExtra(UsbManager.EXTRA_ACCESSORY);
        boolean hasPermission =
        intent.getBooleanExtra(UsbManager.EXTRA_PERMISSION_GRANTED,
        false);
        if (hasPermission)
        {
        openAccessory(accessory);
        }
        else
        {
        Log.d(TAG,
        "permission denied for accessory " + accessory);
        mPermissionRequestPending = false;
        }
    }
    else if (UsbManager.ACTION_USB_ACCESSORY_DETACHED.equals(action))
    {
    // 2.3.4 devices:
    // UsbAccessory accessory = UsbManager.getAccessory(intent);
    // 3.1+ devices
    UsbAccessory accessory = (UsbAccessory)
    intent.getParcelableExtra(UsbManager.EXTRA_ACCESSORY);
    if (accessory != null && accessory.equals(mAccessory))
    {
    closeAccessory();
    }
}

});

@Override
public void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.aua);

    temperatureValue = (TextView) findViewById(R.id.temperatureValue);

    // 2.3.4+ devices:
    // mUsbManager = UsbManager.getInstance(this);

    // 3.1+ devices:
    mUsbManager = (UsbManager) getSystemService(Context.USB_SERVICE);

    mPermissionIntent = PendingIntent.getBroadcast(this,
            0,
            new Intent(ACTION_USB_PERMISSION),
            0);

    IntentFilter filter = new IntentFilter(ACTION_USB_PERMISSION);
    filter.addAction(UsbManager.ACTION_USB_ACCESSORY_DETACHED);
    registerReceiver(mUsbReceiver, filter);

    if (getLastNonConfigurationInstance() == null)
    {
        mAccessory = (UsbAccessory) getLastNonConfigurationInstance();
        openAccessory(mAccessory);
    }

    if (mAccessory == null)
    {
        showTemp();
    }
    else
    {
        hideTemp();
    }
}

@Override
public void onResume()
{
    super.onResume();

    UsbAccessory[] accessories = mUsbManager.getAccessoryList();
    UsbAccessory accessory = (accessories == null ? null : accessories[0]);
    if (accessory == null)
    {
```





### 清单 10-5（续）

```java
if (mUsbManager.hasPermission(accessory)) {
    openAccessory(accessory);
}
else {
    synchronized (mUsbReceiver) {
        if (!mPermissionRequestPending) {
            mUsbManager.requestPermission(accessory,
                    mPermissionIntent);
            mPermissionRequestPending = true;
        }
    }
}
else {
    Log.d(TAG, "*Accessory is null*");
}

@Override
public void onPause() {
    super.onPause();
    closeAccessory();
}

@Override
public void onDestroy() {
    unregisterReceiver(mUsbReceiver);
    super.onDestroy();
}

@Override
public Object onRetainNonConfigurationInstance() {
    if (mAccessory != null) {
        return mAccessory;
    } else {
        return super.onRetainNonConfigurationInstance();
    }
}

private void handleTemperatureMessage(Integer temperature)
{
if (temperature != null)
{
// The calibration factors below (4.9, 400, 19.5) come from the
temperature sensor’s datasheet
double voltagemv = temperature * 4.9;
double kVoltageAtZeroCmv = 400;
double kTemperatureCoefficientmvperC = 19.5;
double temperatureC = ((double) voltagemv - kVoltageAtZeroCmv)
/ kTemperatureCoefficientmvperC;
temperatureValue.setText(TEMP_FORMATTER.format(temperatureC));
}
}
```

```java
private Integer composeInt(byte hi, byte lo)
{
int val = (int) hi & 0xff;
val *= 256;
val += (int) lo & 0xff;
return val;
}
```

```java
public void run()
{
int ret = 0;
// As explained on http://developer.android.com/guide/topics/usb/accessory.html,
// "The Android accessory protocol supports packet buffers up to 16384 bytes,
// so you can choose to always declare your buffer to be of this size for
// simplicity."
byte[] buffer = new byte[16384];
int i;
while (ret >= 0)
{
try
{
ret = mInputStream.read(buffer);
}
catch (IOException e)
{
break;
}
i = 0;
while (i < ret)
{
int len = ret - i;
switch (buffer[i])
{
case 0x0:
if (len > 3)
{
Message m = Message.obtain(mHandler,
        MESSAGE_TEMPERATURE);
    mObj = composeInt(buffer[i + 1], buffer[i + 2]);
    mHandler.sendMessage(m);
    }
    i += 3;
    break;

    default:
    Log.d(TAG, "unknown msg: " + buffer[i]);
    i = len;
    break;
    }
    }
}
}
```

```java
private void openAccessory(UsbAccessory accessory)
{
    mFileDescriptor = mUsbManager.openAccessory(accessory);
    if (mFileDescriptor != null)
    {
    mAccessory = accessory;
    FileDescriptor fd = mFileDescriptor.getFileDescriptor();
    mInputStream = new FileInputStream(fd);
    new Thread(null, this, "AOA TempSensor").start();
    Log.d(TAG, "accessory opened");
    showTemp();
    }
    else
    {
    Log.d(TAG, "accessory open fail");
    }
}
```

```java
private void closeAccessory()
{
    hideTemp();

    try
    {
    if (mFileDescriptor != null)
    {
    mFileDescriptor.close();
    }
    }
    catch (IOException e)
    {
    Log.e(TAG, "Error closing file", e);
    }
    finally
    {
    mFileDescriptor = null;
    }
}
mAccessory = null;
}
private void showTemp()
{
    temperatureValue.setText("**");
}
private void hideTemp()
{
    temperatureValue.setText("Please connect the accessory.");
}
}
```

代码片段 <BaseActivity.java>

## 将 Android 配件推向消费市场

所以，虽然 ADK 的平均价格为 80 美元，为构建你一直梦想打造的 Android 动力猫砂盆购买一个似乎很容易说服自己，但在医疗设备或家庭自动化系统等商业项目中包含完整的 ADK 则不合理。在考虑为 Android 设备开发商业外部硬件产品时，需要牢记的重要一点是，ADK 应仅被视为原型制作工具。如果你计划制造超过一百件的产品批次，随每件产品附带 ADK 并不具成本效益。

将实物推向市场的主题超出了本章的范围，但在 ADK 上完成原型制作后，以下是一些可帮助你进一步前进的建议：

- 首先，确保你的产品有可行的商业模式和目标受众。为了抵消为你的猫砂盆想法准备生产批次所需的高昂启动成本，请确保不仅你的爸爸妈妈会购买它。

- 确定普通人愿意为你的产品支付的零售价格。例如，一位想要记录跑步的常跑者可能愿意花 100 美元购买运动配件。然而，Nike+ 传感器和 iPod 适配器合起来仅 50 美元，因此请通过调整价格或功能来确保你的产品具有竞争力。

- 与前一点相关，将产品精简为基本组件，以便你能生产并仍然获利。如果你计划通过零售店销售产品，请从预期零售价中减去至少 50% 以得到这个盈亏平衡点，因为加价涉及很多因素。

- 在电子方面，如果你考虑 Arduino Mega ADK，它上有近 60 个引脚，而你的产品不太可能全部用到。印刷电路板应该小得多；你也不需要用于给 ADK 编程的额外 USB 接口。Mega ADK 的大脑是一款名为 ATmega2560 的 Atmel 芯片，单独购买每个 20 美元；但是，批量购买 100 个 ATmega2560 芯片，每个只需 10 美元。如果你改用 Microchip 的 PIC，可以将价格降至每个 4 美元，并且同一芯片中还集成了 USB 主机控制器。其理念是，你必须在削减制造成本方面采取激进策略。另一方面，如果你拥有一款非常独特的产品，值得高额加价（例如，限量生产并带有著名艺术家作品的版本），那么你可以在削减成本方面更宽松一些，但这就是前两点重要的原因——了解你的受众！

- 这一条建议在没有一些先前经验的情况下会更难实现，但你需要找到一家制造商。取决于你的产品，你可能可以找当地的创作者或工匠，或者将设计发送出去进行 3D 打印或激光切割。对于某些产品，你可能需要提升你的粤语或普通话水平，正如 Make Magazine 的硬件开发人员和撰稿人 Philip Torrone 在其博客文章《为什么每个制造者都应该学习中文》中所述：http://blog.makezine.com/2011/07/07/why-every-maker-should-learn-chinese/。

- 作为传统制造渠道和生产周期的替代方案，Kickstarter (www.kickstarter.com) 类网站层出不穷，Quirky (www.quirky.com) 等公司正在将众包理念付诸实践，将其工业设计和制造知识投入到任何人提出的经过大众投票的项目中。

所以，虽然这些建议并非为你的 AOA 应用变现提供全面的计划，但它们应该能让你开始思考如何将 AOA 从爱好活动提升到更高层次。

## 摘要

本章介绍了 Android AOA。它讨论了 AOA 的工作原理、能够实现什么，以及为什么它与 Android 传感器开发相关。本章的目标是向你介绍创建 Android 配件所需的各个部分。在硬件方面，你了解了多种 ADK，包括 Arduino Mega ADK，以及它们之间的差异，还有温度传感器等额外的外部硬件组件。在软件方面：你了解了 ADK 固件，即 Arduino 草图，以及 Android 应用所需的 API。

虽然本章深入探讨了足够多的细节来提供如何使用 AOA 的示例，但它远非使用 AOA 可以创建的所有事物的完整概述。希望这能激发你增加对基本电子元件的了解，包括电机等其他执行器和温度传感器等其他传感器，然后将其与你在本书中获得的 Android 编程知识相结合。

本章完成了关于从物理传感器推断信息的讨论。它表明 Android 设备上有各种各样的传感器，使其能够了解自身状态和周围环境。你可以使用 AOA 机制扩展这些功能。

本书的下一部分描述了使用 Android 的其他一些感知能力来进一步提高其感知能力。通过使用 NFC 扫描仪、摄像头和麦克风，Android 应用可以查找世界中发出或显示识别信息的事物，并检测设备可以看到和听到的模式。





# PART III

# 感知增强的、模式丰富的外部世界

- CHAPTER 11: 近场通信 (NFC)
- CHAPTER 12: 使用相机
- CHAPTER 13: 图像处理技术
- CHAPTER 14: 使用麦克风

## 近场通信 (NFC)

### 本章包含什么？

- 描述 NFC 及其与 RFID 的关系
- 描述 NFC 的工作原理
- 解释示例代码

如果你曾经在杂货店结账终端前挥动信用卡，用钥匙扣轻触进入公寓或办公楼，或者在汽车下安装电子收费设备以便快速通过收费站车道，那么你就熟悉这种看似无形的技术，称为射频识别 (RFID) 及其子集技术近场通信 (NFC)。

借助三星 Nexus S 和三星 Galaxy Nexus 上的 NFC 硬件，你可以感知进入设备近距离范围内的电子启用对象，并从这些对象读取数据。此外，当两台支持 NFC 的 Android 设备相遇时，它们可以使用 NFC 进行点对点数据提交。在 Android 设备中加入 NFC 使开发者能够创建低摩擦交互，例如本章中描述的那些交互。

本章还概述了这两种非接触式技术是什么，概述了 NFC 与 Android 的优缺点，指导你使用 Android SDK 构建一个小型 NFC 启用库存系统所需的工具和代码，并通过讨论 Android 上 NFC 的未来来收尾。作为额外福利，本章末尾列出了一些建议的用例场景，以帮助你启动自己的 NFC 开发。

### 什么是 RFID？

如果不先探索射频识别，就不可能讨论 NFC，因为 NFC 是 RFID 的子集。射频识别标签有多种形态，例如卡片和钥匙扣，但你在 Walgreens (美国) 或 Shoppers Drug Mart (加拿大) 等大型药店购物时，很可能遇到过非常常见的 RFID 贴纸。它们通常是 2.5 厘米见方的白色贴纸，附着在货架上几乎所有产品上。主要零售商店使用 RFID 进行库存跟踪和防盗。

如果你仔细观察，将贴纸举到光下或撕掉白色塑料，你会看到一扁平的矩形金属条线圈，很像图 11-1 所示；这些线圈是“监听”射频的*天线*。线圈内部有其他较大的金属块：电路布局各不相同，但这些金属块是由硅制成的非常小的集成电路 (IC)。这些 IC 可以存储少量制造商定义的识别数据，并包含允许标签通过天线将数据传回 RFID 读取器的逻辑。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_255_0.png)

图 11-1: RFID 贴纸的内部组件

存在多种类型的 RFID 标签，主要类别为*主动式或被动式*，或两者的组合。主动式 RFID 标签内置电池，其优势在于能够从比被动式标签远得多的距离（最多 10 米或更远）接收和传输。被动式标签，如你可能已经猜到的，没有板载电源，最远只能在几英尺范围内工作。

被动式标签的优点在于它们可以更便宜、更小，并且只要电路保持良好状态（即未被切断或严重弯曲），就可以一直保持可读性。

没有板载电源，被动式 RFID 标签在被 RFID 读取器或扫描器“询问”时被激活。扫描器（必须始终有电源供应）发射短距离射频信号，标签中的天线可以检测并将其转换为电力。

一个看似无害的物体（如贴纸）如何凭空产生电力？如果这听起来难以置信，回想一下高中科学课的日子。你的老师可能曾让你尝试一个实验：将磁线缠绕在磁铁上并连接到灯泡，制作一个 DIY 发电机。当你以高速将电线绕过磁铁旋转时，会导致电子变得兴奋并点亮灯泡。这种电力是通过称为*电磁*感应的过程产生的。

如果你以前从未做过这个实验，或者只是想复习一下，请访问 www.anasc1.com/amateur/coilgen.html 观看 DIY 发电机运行的视频并阅读如何制作自己的说明。然后看看图 11-2 中 RFID 标签的天线线圈。差别不大，对吧？

肉眼不可见，RFID 扫描器生成的无线电波足以导致 RFID 标签的线圈振荡，这些振荡可以转换为能量。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_256_0.png)

图 11-2: 带有透明塑料外壳的 RFID 标签可让你轻松看到线圈。

如果你拥有三星 Nexus S，取下后盖电池盖。粘在塑料上的一个灰色矩形就是你手机 NFC 读取器的硬件天线，如图 11-3 所示。仅靠后盖无法扫描任何东西，但当它通过两个金属触点从手机接收电力时，就有能量开始扫描。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_256_1.png)

图 11-3: Nexus S 的 NFC 硬件天线位于后盖内侧。

相比之下，三星 Galaxy Nexus 的天线内置于电池中；撕掉电池盖会显露 NFC 天线。因此，如果你更换 Galaxy Nexus 的电池，请确保替换电池具有 NFC 功能！

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_257_0.png)

图 11-4: Galaxy Nexus 的 NFC 天线作为电池的一部分（右侧）。

NFC 控制器（零件编号 PN65N）由电子元件制造公司 NXP Semiconductors 开发，焊接在印刷电路板上，与手机的其他内部组件一起。

大多数 RFID 标签仅存储一个 40 位唯一标识符，例如 0x123456^8AB。当扫描器激活 RFID 标签时，标签会传输这个唯一 ID，扫描器的中间件会对其进行解释。中间件可能会使用此信息将其传递到在库存系统中查找的软件，或者在商场安防系统的情况下，触发警报以表明你携带的产品标签未被解除激活。RFID 扫描器到其标签的读取时间可以在 100 毫秒以内完成！

### 什么是 NFC？

NFC 标签与前面提到的零售 RFID 贴纸共享相同的基本技术，即它们是被动式的，并且用于短距离扫描，具体频率为 13.56MHz。NFC 与更广泛的 RFID 标签谱之间最大的比较在于，近场通信，正如其名称所暗示的那样，用于非常短距离的扫描，即 1–4 厘米。NFC 标签宣称可在高达 10 厘米的距离下扫描，但这仅在理想条件下才会发生。

RFID 与 NFC 之间的另一个重大区别是数据事务的大小。如前所述，大多数 RFID 标签包含一个 40 位唯一标识符且为只读。相比之下，一个小型 NFC 标签可以存储 48 字节的数据，平均约为 144 字节，较大的标签可高达 8 千字节（8,152 字节）。如果标签未受写保护，其数据也可以被任何读取器重写。

### NDEF 数据格式

与 RFID 技术不同，RFID 技术用于数据交换的许多专有实现，NFC 标准由包括国际标准化组织 (ISO)、国际电工委员会 (IEC)、欧洲电信标准化研究所 (ETSI) 和 ECMA（用于标准化信息和通信系统的欧洲协会）在内的各种机构监管。此外，NFC Forum (www.nfc-forum.org) 是由制造商、应用程序开发者、金融服务机构和其他利益相关方组成的联盟，旨在推广 NFC 技术并制定 NFC 标准。

根据 NFC Forum 的定义，NFC 兼容设备和标签的标准数据格式是一种名为 NFC 数据交换格式（NDEF）的轻量级二进制消息格式。这种数据格式由一个包含的 NDEF 消息容器组成，该容器可以包含一个或多个 NDEF 记录。

NDEF 记录承载应用程序数据（通常称为有效载荷）以及额外的元数据，以帮助 NFC 应用程序在数据事务期间快速解析有效载荷。除了有效载荷，每个 NDEF 记录必须为有效载荷定义元数据值，例如类型和长度。附加标识符 URI 是可选的。

以下列表总结了这些元数据字段，并简要说明每个字段如何与 Android NFC API 相关联。这些参数在构建库存跟踪系统代码示例的“NdefMessage 和 NdefRecord”部分中讨论。

- 有效载荷长度：一个无符号整数，指示以八位字节为单位测量的有效载荷大小。（一个八位字节是 8 位计算机存储。）

Android 操作系统负责生成长度值，因此你不需要自己定义它。

- 有效载荷类型：开发者为其特定应用程序声明的任意类型。

示例类型包括：URI，例如网页地址；MIME 媒体格式，例如用于纯文本的 text/plain 或用于电子名片的 text/x-vCard；或 NFC 特定的记录类型，例如 NFC 智能海报记录类型定义（能够在 NFC 标签上编码 URL、SMS 和电话号码）或 NFC 签名记录类型定义（用于对 NFC 标签进行数字签名）。

Android API 期望将有效载荷类型转换为字节数组。此外，Android API 还通过使用 Android SDK 定义的类型名称格式 (TNF) 值，请求对有效载荷类型进行更高级别的分类。这些 TNF 常量向解释器指示应从有效载荷类型期望什么结构，以便它知道如何处理它。示例 TNF 可能是用于 URI 的 NdefRecord.TNF_ABSOLUTE_URI 或用于纯文本的 NdefRecord.TNF_WELL_KNOWN。

- 有效载荷标识符：开发者设置的可选且任意的基于 URI 的值。

在实践中，有效载荷标识符很少使用，但是 NDEF 消息可以包含多个 NDEF 记录的能力意味着，如果出现这种情况，你可以交叉引用记录。

Android API 会将编码为字节数组的任何内容作为标识符接受。





应当注意的是，NDEF 规范不提供错误处理支持，因此由接收应用程序解析器来确定有效载荷的有效性。有关 NDEF 格式的更多信息，一份名为 NFC Data Exchange Format (NDEF) Technical Specification 的 25 页 PDF 文档可在 NFC Forum 网站上通过填写 www.nfc-forum.org/specs/spec_list#license 处的表格获取。

请记住，NFC 是一项 15 年历史的不断发展的技术，NDEF 数据规范是在 NFC 硬件创建之后定义的；存在不支持 NDEF 并实现其自身专有格式的 NFC 标签，尤其是旧版标签。您可以使用非 NDEF 格式向标签写入数据，但这需要您编写自己的自定义协议栈来处理标签上的原始数据读写。因此，推荐使用 NDEF 和 NDEF 兼容标签，以便更快速地开发并获得最广泛的 Android 支持——尤其是当您想利用 Android 强大的 intent filter 功能来为标签上存储的内容启动最合适的应用时。

## 如何以及在哪里购买 NFC 标签

您应该获取的 NFC 标签类型取决于其预期用途。三个重要问题是：您想在其中存储多少数据？您是否希望能够对其进行写保护？NFC 标签将部署到什么环境中？

## NDEF 兼容的 NFC 标签

请参见表 11-1，了解兼容且商业上可购买的 NFC 标签图表。图表中还标明了每种类型的重写功能、可用内存、通信速度和价格范围。

为了与 Android 设备和 Android SDK 保持最佳兼容性，请购买标记为 NFC Forum Type 1、2、3 或 4 的标签，因为它们与前一节讨论的 NDEF 规范兼容性最好。

## 存储大小、价格与安全性的权衡

在设计应用程序时，请考虑标签成本及其安全功能，尽可能降低 NFC 标签的存储占用。

假设您想分享一张图片。即使尝试编码一张非常小的 JPEG 缩略图照片，也会导致存储需求激增至 3000 字节，从而增加 NFC 贴纸的成本。相反，更好的做法是嵌入一个指向在线资源的链接，Android 应用程序在扫描 NFC 标签后即可下载该资源。

Type 1 和 Type 2 标签非常相似，但最便宜且最广泛可用的 NFC 芯片是由 NXP Semiconductors 拥有的 MIFARE UltraLight 品牌下销售的 NFC Forum Type 2 标签。不过，许多在线零售商只销售 48 字节和 144 字节的变体。较小的存储大小使得 MIFARE UltraLight 适合存储链接或纯文本。缩短的 URL 可能消耗 23 字节，包含“The quick brown fox jumps over the lazy dog”的纯文本句子使用 51 字节，而用于深度链接到应用内内容的自定义 MIME 类型可能使用约 100 字节。

## 表 11-1：兼容且商业上可购买的 NFC 标签

| NFC FORUM TYPE | 此类型的热门产品 | 操作规格 | 重写功能 | 可用内存 | 通信速度 | 价格范围（单价） |
|---|---|---|---|---|---|---|
| 1 | Broadcom Topaz | ISO 14443A | 用户可重写；用户可将其标记为只读 | 96 字节，可扩展至 2KB | 106kbit/s | 低（约 1-2 美元） |
| 2 | MIFARE UltraLight | ISO 14443A | 用户可重写；用户可将其标记为只读 | 48 字节，144 字节很常见，可扩展至 2KB | 106kbit/s | 低（约 1-2 美元） |
| 3 | Sony FeliCa | JIS X 6319-4 | 出厂预配置为只读或可重写。 | 可变，理论上 1MB | 212kbit/s 或 424kbit/s | 高（约 8-10 美元或更高） |
| 4 | NXP DESFire, NXP SmartFX | ISO 14443A, ISO 14443B | 出厂预配置为只读或可重写。 | DESFire 为 4KB，SmartFX 高达 32KB | 高达 424kbit/s | 中高（约 3-4 美元） |

包含您联系信息的 vCard 格式电子名片可能高达 300 字节，因此典型的 Type 2 标签可能不足。当您需要更多存储空间时，可探索的两个选项是购买 Type 3 或 4 NFC 卡或 MIFARE Classic 标签。

Type 3 Sony FeliCa（Felicity Card 的缩写）标签拥有更高的存储容量，但现货订购较为困难。FeliCa 技术已被广泛接受为一种安全的 NFC 形式，并用于高知名度的电子支付系统，例如香港的八达通交通卡系统。不过，额外的安全性意味着更高的单价。

相反，Type 4 NXP DESFire 有 4K 和 8K 变体可供购买，但其加密方案最近被证明不安全，因此额外成本不值得。

当您需要更多空间但又不想支付更多费用时，可以找到一些贴有“Classic”标签（有时称为 MIFARE Standard）的 MIFARE 标签，目前这些标签受 Nexus 系列手机支持。它们最多可容纳 4KB，但未来可能不再被其他 Android 设备或 SDK 支持，因为 MIFARE Classic 标签使用专有协议来格式化 NDEF 消息，这要求设备制造商支付许可费。

如果您控制着 NFC 应用程序部署所在的环境和设备，那么目前使用 MIFARE Classic 标签不应有任何可预见的问题。表 11-2 包含关于 MIFARE Classic 芯片的图表。

## 写保护

如表 11-1 和 11-2 的重写功能列所示，某些标签更适合原型开发或受控环境，因为它们的数据可以使用任何 NFC 读写器（包括手机上的读写器）重写。如果您计划将这些标签投入公开使用，请购买 Type 1 或 Type 2 标签，以便您可以自行设置只读权限。（不过，请记住这些标签的大小限制。）

MIFARE Classic 标签只能由制造商进行写保护。如果您已超出原型开发阶段，可以直接与 NXP 或 Sony 等制造商合作，创建出厂即带有只读功能的标签。

## 外形规格

购买 NFC 贴纸时还需考虑的另一点是您将要粘贴的表面。纸张、织物、木材、塑料及其他非导电材料不应造成任何问题，但如果要粘贴在金属表面上，请小心。因为金属是导电的，您应寻找比普通贴纸更厚的“金属隔离”标签。

为给 NFC 贴纸提供额外的环境保护，请购买“室外”或“洗衣”类型的防水或防水标签。如果您不想使用贴纸，塑料封装的非接触式信用卡和钥匙扣外形规格的 NFC 标签也是一种替代方案。

在非常罕见的部署场景中，请注意，存在可以用特定金属涂层来屏蔽无线电波（包括 NFC 标签和读取器发出的无线电波）的织物和材料；这可能对您有利，也可能不利。这种织物的使用示例是特殊的 RFID 屏蔽护照钱包。最后，在科学或医疗实验室中部署 NFC 时要注意，这些实验室可能正在积极屏蔽无线电波。

## 表 11-2：关于 Classic MIFARE 芯片的信息

| MIFARE 类型 | 操作规格 | 重写功能 | 可用内存 | 通信速度 | 价格范围（单价） |
|---|---|---|---|---|---|
| Classic 1K | 与 ISO 14443A 兼容，但 NDEF 使用专有协议格式化。 | 用户可重写；仅制造商可将其标记为只读 | 752 字节 | 106kbit/s | 低（约 1 美元） |
| Classic 4K | 与 ISO 14443A 兼容，但 NDEF 使用专有协议格式化。 | 用户可重写；仅制造商可将其标记为只读 | 3440 字节 | 106kbit/s | 低-中（约 2 美元） |

## 零售商

对于爱好者或新手来说，购买 NFC 标签可能有点令人不知所措，因此以下是一些建议的在线零售商：

- 面向美国开发者，Tagstand (www.tagstand.com) 提供包含 15 张四种不同尺寸 NFC 贴纸的 NFC 入门套件。您可以订购带有自定义徽标的 NFC 贴纸，最小批量为 50 张贴纸。
- 面向欧洲用户，芬兰公司 UPM 也直接或通过其 TagAge 网站 (www.tagage.net) 提供普通和定制印刷的 NFC 贴纸。
- 您可以直接从 NXP Semiconductors 订购大批量的 NFC 贴纸或卡片；尤其是当您希望让 MIFARE Classic 标签进行写保护时，值得探索。
- 如果您是开源硬件爱好者，Adafruit Industries 销售卡片和钥匙扣形式的 NFC 标签。它还销售 PN532 NFC/RFID 控制器扩展板，可用于在 Android 设备之外尝试 NFC，例如与 Arduino 微控制器一起使用。您可以在此处查找 Adafruit 的 NFC 库存：www.adafruit.com/category/55。

许多其他在线零售商也销售 NFC 标签，您可以通过网络搜索找到它们。购买 NFC 标签时需要记住的重要一点是，一些零售商会简单地将其列为 RFID 标签，因此请留意特定的 NFC 频率 13.56 MHz。

## NFC 的一般优缺点

为什么为您的应用程序选择 NFC 技术？您又在什么情况下应该选择 QR 条形码或 Bluetooth 等替代方案？本节将深入探讨优缺点



NFC。有关任何 Android 应用程序的引用都可以通过在 Google Play 中搜索来找到和下载。

## 低功耗和基于近距离

NFC 交互最大的卖点是 Google 喜欢称之为“低摩擦”的东西，因为使用 NFC 的体验应该是即时满足——轻触即走。

为设备打开 NFC 扫描的方法将在后文“在设置中启用 NFC”部分中描述，启用后，只要屏幕开启，设备就可以一直扫描标签，对电池电量的消耗非常小。

NFC 标签相对于条形码或二维码（又称 3D 条形码）的优势在于，你不需要视线对齐。一个 2-D 条形码需要与读取它的激光器或摄像头对齐，而二维码需要足够的光照才能让相机应用读取。只要 Android 设备的屏幕已打开，并在 Android 设置中设置为检测 NFC 标签，NFC 标签只需靠近读取器（无论方向如何）即可被检测到，并且可以穿透薄材料（如钱包的织物或 Samsung Nexus S 背面的塑料）进行检测。

## 小型、短暂的数据突发

虽然像 Nexus S 这样的 NFC 设备确实支持点对点交易，但 NFC 不应用于两台设备之间的冗长通信。对于需要传输超过 1KB 数据的场景，请考虑使用 Bluetooth 或 Wi-Fi 来处理大量数据传输，而让 NFC 仅用于启动交互。

NFC 标准目前支持 106kbit/s、212kbit/s 和 424kbit/s 的数据速率，足以应对 4KB 以下的数据交易。Bluetooth 是一种中距离无线技术，工作范围在 10 米以内，数据传输速率为 2.1Mbps。这种更高的数据传输速率使其非常适合持续的点对点通信，例如在没有可靠 Wi-Fi 的场景下，在两部不同的 Android 手机之间同步同一应用的屏幕。

然而，Bluetooth 需要一个可能相当繁琐的配对过程，因此使用 NFC 来帮助快速验证配对过程，然后将其交给 Bluetooth 继续通信是合理的。一个这样的示例是 Fruit Ninja 提议的双人游戏模式，其中两部支持 NFC 的 Android 设备可以轻触并快速启动对战模式。（遗憾的是，这种对战模式仅在 Google I/O 2011 开发者大会上作为演示概念展示；Google Play 中的 Fruit Ninja 不使用 NFC。）

当 Internet 或 3G 网络可用时，NFC 可以执行设备握手，然后应用可以继续在云端进行交易。例如，Hashable 移动应用让你轻触手机，以便立即与他人在 http://hashable.com 上签到。

## 单一扫描

如果你考虑使用 NFC 同时跟踪多个物品的库存，或者进行“推车结账”（即尝试一次扫描多个物品），你应该知道，一次只能可靠地扫描一个 NFC 标签；并且考虑到不到 10 厘米或更短的距离限制，除非物品像一叠牌一样堆叠，否则可扫描空间不太可能允许超过一个物品在范围内。

## 安全性

NFC 芯片的短距离是其最大的安全特性。考虑到一些 RFID 标签用于数英里外的动物追踪，因此这些标签可以从远处读取。相比之下，NFC 芯片必须靠近读取器几厘米，这使得“嗅探者”更难发现你是否携带支持 NFC 的设备。NFC 芯片制造商还采取了额外措施对标签进行屏蔽，以进一步降低其被专用长距离 RFID 读取器读取的能力。

当屏幕关闭时，手机上的 NFC 也会关闭，因此“嗅探者”无法直接读取手机上的数据。

NFC 标签上的数据在写入前也可以使用你自己的加密方案（如 MD5 或 AES）进行加密，并且某些标签可以由用户或制造商设置为只读。

## 卡片模拟

卡片模拟是移动设备上 NFC 芯片的一种功能，可在零售店终端上像非接触式智能卡（如 PayPass™ 或 payWave™ 信用卡）一样工作。安装在 Nexus 系列手机上的 PN65N NFC 控制器芯片有一个名为安全元件（或 SmartMX）的组件，它是智能卡的嵌入式版本。

Google Wallet 使用安全元件，但需要注意的是，Google 保留不开放任何公共 API 来在 Android 手机上模拟卡片。Google 主张开发者设计具有点对点功能的应用，而不是试图使用设备的安全元件硬件来模拟卡片。

## Android 特有优势：Intent

Android Intent 过滤器系统是构建低摩擦 NFC 交互的巨大优势。你不需要像二维码那样被重定向到 URL。NFC 标签的检测可以深度链接到手机上已安装的应用，或将你重定向到 Google Play 以下载该应用。

一个很好的示例是名为 Touchonote 的 Evernote 插件应用，它可以启动特定的 Evernote 条目。例如，你可以将 NFC 贴纸粘在教科书上，并使用 Evernote 来输入和记录笔记。现在，每次你从书架上取下那本书，扫描一下即可继续你上次停止的地方。

## 所需硬件

NFC 在 Android 生态系统中最大的劣势是目前内置 NFC 读取器的手机和平板电脑的可用性。目前可以读取和写入 NFC 标签的 Android 设备包括：Google Nexus 系列手机（Samsung Nexus S 和 Samsung Galaxy Nexus）、Samsung Galaxy SII 和 HTC Amaze 4G 等。

目前没有现成的方法为未出厂配备 NFC 的手机添加 NFC 支持。作为开发者，建议获取 Nexus S 或 Galaxy Nexus 以充分测试 NFC 交互，因为没有桌面模拟器。

你可能听说过可以为手机购买被动式 NFC 贴纸或支持 NFC 的 SIM 卡，但这些附加组件仅能与 Google Wallet 等 NFC 支付系统兼容，并不能让你的手机读取其他 NFC 标签。

对于极端的硬件爱好者，你可能能够利用新的 Android Open Accessory API 和 Android ADK 将 Android 手机连接到自定义的外部 USB NFC 标签读取器（例如 PN532），但此选项并非胆小者所为。（有关 Android Open Accessory 的更多信息，请参见第 10 章。）

不太可能购买到运行低于 Gingerbread 版本 Android 的支持 NFC 的设备，但值得注意的是，NFC API 仅适用于运行 Android 2.3（API 级别 9）及更高版本的设备。

## 构建库存跟踪系统

在本节中，你将应用所读的 NFC 理论知识，开始处理示例 Android 项目。

### 场景

考虑这个场景：你是一名 IT 支持专业人员。你负责各种计算机系统的库存，但你经常更换内存和其他内部组件，并希望跟踪它们。你想要一个自定义应用，让你可以给台式机机箱贴上标签，这样当你扫描它们时，就可以快速查看内部内容，而无需拿出螺丝刀。

### NFC 库存演示应用

图 11-5 显示了本书示例源代码和应用中提供的 NFC 库存演示应用的屏幕。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_266_0.png)

图 11-5：演示 NFC 应用的主活动（左）；使用更新规格更新 NFC 标签（右）

在主活动屏幕上，输入要跟踪的计算机名称、内存大小和处理器速度。单击 Update 按钮会将手机设置为允许你将 NDEF 数据写入兼容 NFC 标签的模式。

扫描带有库存 NDEF 数据的标签会用当前记录的规格更新三个文本字段。如果你升级计算机或更换部件，请扫描附在计算机上的标签，编辑文本字段，然后单击 Update 以用最新规格覆盖标签。

### 在设置中启用 NFC

除了启用通常的开发者模式设置外，你还必须打开 NFC。在运行 Gingerbread 的设备上：进入 Settings > Wireless & Network 设置。向下滚动并查找底部附近的 NFC 列表项。如图 11-6 所示，确保 NFC 复选框已勾选，以便读取和交换标签。

在运行 Ice Cream Sandwich 的设备上：从任何屏幕顶部向下滑动以拉下通知栏。在日期旁边，单击设置图标（三个滑块）。在 Wireless & Networks 标题下，单击 More。如图 11-6 所示，确保 NFC 复选框已勾选。





![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_267_0.png)

图 11-6：在设置中打开 NFC。对于 Gingerbread（左）和 Ice Cream Sandwich（右），请确保 NFC 选项已勾选

启用 NFC 设置后，只要设备屏幕处于开启状态，进入感应范围的 NFC 标签就会被检测到。出于安全考虑，当屏幕关闭时，Android 操作系统不会响应 NFC 标签。奇怪的是，即使屏幕处于开启但锁定状态，Android 操作系统仍会扫描标签。

开启 NFC 选项的功耗可忽略不计，因此开发完成后无需关闭 NFC。

## 使用应用调试您的标签

作为测试，您可能需要下载并尝试由 NXP Semiconductor 创建的这两个应用，以练习读取和写入您的标签：

- NFC TagWriter by NXP (https://play.google.com/store/apps/details?id=com.nxp.nfc.tagwriter) 提供了一个一体化界面，用于读取 NFC 贴纸和写入未锁定的标签。TagWriter 提供了四种内置的 NDEF 记录数据类型可供写入，例如 vCard、URL、纯文本和 SMS。

- NFC TagInfo by NXP (https://play.google.com/store/apps/details?id=com.nxp.taginfolite) 提供的标签信息比 TagWriter 应用更详细。除了显示保存到贴纸的任何可用原始数据外，TagInfo 还会总结 NFC 标签的类型（例如 MIFARE Classic）、制造商（例如 NXP）、已用/可用数据量，以及 ISO/IEC 兼容性和协议信息等其他有趣细节。您还可以使用此应用分析您已拥有的信用卡和其他非接触式智能标签的 NFC 兼容性，尽管其中的数据可能已加密。

## Android API

现在您已准备就绪，本节将深入探讨一些代码！本节中的代码基于 http://nfc.android.com/StickyNotes.zip，该代码采用 Apache 2.0 许可证。

## 在您的 AndroidManifest.xml 文件中

每个 Android 项目都有一个清单文件，本项目也不例外。以下是您需要对项目的 AndroidManifest.xml 进行的一些基本添加，以使您的应用支持 NFC。

## 权限和最低 API 级别

要面向支持 NFC API 的设备，您必须将 android.hardware.nfc 声明为一个功能。根据您的应用，您可能还希望将其声明为必需功能。您还需要通过添加类似以下的代码来指示您的应用需要使用 NFC 读卡器硬件的权限：

```
<uses-feature
    android:name="android.hardware.nfc"
    android:required="true" />
```

```
<uses-permission android:name="android.permission.NFC" />
```

如果 NFC 是您应用的必需功能，请务必同时声明最低 SDK 版本为 2.3.3（级别 10）或 4.0（级别 14）。虽然 API 级别 9 支持 NFC，但标签分发选项有限且不支持标签写入，因此不建议面向级别 9。API 级别 10 包括读取器/写入器支持和前台 NDEF 推送。

最新的 Ice Cream Sandwich Android SDK 通过 Android Beam 提供了向其他 Android 设备推送 NDEF 的改进功能，并改进了 NDEF 创建。您可以在本章后面的“Peer-to-Peer NFC Sharing”部分中找到特定于 Android 4.0 Beam 功能的 API。

此库存示例面向 SDK 版本 2.3.3，因此您需要以下代码：

```
<uses-sdk android:minSdkVersion="10" />
```

## Intent 过滤器

对于您的 Activity，添加一个 IntentFilter 来处理 NFC 标签扫描事件。有三种可用的 Intent，Android 标签分发系统会对它们进行优先级排序。从最高到最低优先级，它们是：

- android.nfc.action.NDEF_DISCOVERED
- android.nfc.action.ACTION_TECH_DISCOVERED
- android.nfc.action.ACTION_TAG_DISCOVERED

最高优先级的 IntentFilter `NDEF_DISCOVERED` 应用于大多数场景，因为它为将标签内容与应处理该标签的应用进行匹配提供了最精确的过滤器。

最低优先级的 IntentFilter `ACTION_TAG_DISCOVERED` 是随 API 级别 9 中的 NFC 支持引入的，更多是一种遗留 Intent。如果设置了 `NDEF_DISCOVERED` 或 `ACTION_TECH_DISCOVERED`，则 `ACTION_TAG_DISCOVERED` IntentFilter 在应用不在前台时触发您的应用的可能性不大，因此 Google Android 文档不建议在清单文件中使用它。

其余的 IntentFilter `ACTION_TECH_DISCOVERED` 通常用作后备，当 NFC 标签未使用 NDEF 格式化时。如果您控制写入标签的内容并已选择 NDEF，那么您可能永远不需要在应用的清单中使用 `ACTION_TECH_DISCOVERED`。如果您正在使用遗留标签和/或非 NDEF 数据，请参阅 `http://developer.android.com/guide/topics/nfc/advanced-nfc.html` 中的高级 NFC 文档。

使用首选的 `NDEF_DISCOVERED` IntentFilter，如果您的 NFC 标签包含纯文本，则您的声明将如下所示：

```
<intent-filter>
    <action android:name="android.nfc.action.NDEF_DISCOVERED" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType="text/plain" />
</intent-filter>
```

然而，监听如此通用的 MIME 类型将不允许其他 NFC 支持的应用通过扫描此标签被触发。或者，如果您省略 `IntentFilter`，NFC 标签的扫描将由预安装的 Tags 应用处理，该应用将尝试读取您标签的内容。如果安装了多个 NFC 支持的应用，则很有可能会弹出选择 Android 活动的选择器。

为了为用户创造无摩擦的扫描体验，请为您的应用使用尽可能精确的 `IntentFilter`。做到这一点的最佳方法是为您的 `IntentFilter` 创建自定义 MIME 类型，而不是使用像纯文本这样通用的类型。

## 自定义 MIME 类型 Intent 过滤器

例如，以下代码正在为自定义 MIME 类型“application/root.gast.playground.nfc”注册 `IntentFilter`，该类型特定于本章的演示应用：

```
<intent-filter>
    <action android:name="android.nfc.action.NDEF_DISCOVERED" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType="application/root.gast.playground.nfc" />
</intent-filter>
```

请注意，MIME 类型 `application/root.gast.playground.nfc` 是由开发者任意定义的。它可以是任何内容，但是您必须在 Android 清单中定义的 `IntentFilter` 与写入标签的内容之间保持一致。

以下是使用自定义 application/root.gast.playground.nfc MIME 类型创建 NDEF 记录的示例。此示例已简化以提高可读性；“NdefMessage 和 NdefRecord”部分将更详细地介绍此代码。

```
String mimeType = "application/vnd.com.example.android.beam";
byte[] mimeBytes = mimeType.getBytes(Charset.forName("UTF-8"));
//...
NdefRecord r = new NdefRecord(NdefRecord.TNF_MIME_MEDIA,
                      mimeBytes, id, dataBytes);
```

## 基于 URI 的 Intent 过滤器

如果您希望避免将 NFC 标签创建锁定到特定应用，那么使用 URI MIME 类型来注册 IntentFilters 非常有用。Android 版 Foursquare 应用利用此优势，允许个别场所所有者使用任何 NFC 写入器（包括之前在“使用应用调试您的标签”部分中提到的 NFC TagWriter 应用）创建他们自己的 NFC 启用的位置签到标签。

如 Foursquare 开发者文档（https://developer.foursquare.com/client/）中所述，场所所有者只需创建一个链接到其场所页面的 NFC 标签，例如 http://m.foursquare.com/venue/VENUE_ID，其中 VENUE_ID 是一个 ID 字符串，如 128530，即 Foursquare 位于纽约的总部的 ID。

如果您已安装 Foursquare 应用并扫描其中一个标签，该特定场所页面将自动在 Foursquare 应用中启动，这要归功于 IntentFilters 的强大功能。使用 URI MIME 类型还允许交互优雅地回退到使用预安装的 Tags 应用来读取 URL，并为用户提供启动网络浏览器以查看移动网站的选项。

为域名内的所有内容声明基于 URI 的 IntentFilter 时，请设置 URL 的 scheme、host 和（如需要）port。例如：

```
<data
    android:scheme="http"
    android:host="localhost"
    android:port="8080" />
```

如果有更具体的内容需要过滤，例如 Web 文件夹，您可以向 data 元素添加 path、pathPattern 或 pathPrefix 属性。有关 data 元素的更多信息，请访问 Android 开发者文档：http://developer.android.com/guide/topics/manifest/data-element.html

IntentFilter 在 Foursquare 的清单文件中将如下所示，因为 Foursquare 应用希望响应所有包含 URL 的标签：http://m.foursquare.com/venue/：

```
<intent-filter>
    <action android:name="android.nfc.action.NDEF_DISCOVERED" />
    <category android:name="android.intent.category.DEFAULT" />
    <data
        android:host="m.foursquare.com"
        android:pathPrefix="/venue/"
        android:scheme="http" />
</intent-filter>





本章的NFC库存演示应用主要用于读写NFC标签，因此本章代码示例使用了自定义MIME类型。清单11-1包含了供您参考的完整AndroidManifest.xml文件。

## 清单11-1：运行NFC示例所需的清单文件

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_271_0.png)

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="root.gast.playground.nfc"
    android:versionCode="1"
    android:versionName="1.0" >

    <uses-sdk android:minSdkVersion="10" />

    <uses-feature
        android:name="android.hardware.nfc"
        android:required="true" />

    <uses-permission android:name="android.permission.NFC" />

    <application
        android:icon="@drawable/icon"
        android:launchMode="singleTask"
        android:label="@string/app_name" >
        <activity
            android:label="@string/app_name"
            android:name=".NFCInventoryActivity" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

            <!-- Handle NFC tags detected from outside our application -->
            <intent-filter>
                <action android:name="android.nfc.action.NDEF_DISCOVERED" />
                <category android:name="android.intent.category.DEFAULT" />
                <data android:mimeType="application/root.gast.playground.nfc" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

代码片段 AndroidManifest.xml

现在您的清单文件已设置完毕，下一节将探讨演示应用的主Activity类。

## 在您的主Activity类中

您可以在本书源代码的root_gast_playground.nfc.NFCInventoryActivity.java文件中找到此演示应用的完整主Activity代码，但本节将介绍一些关键的NFC相关API。

### NfcManager

NfcManager是一个高级管理器，用于获取NFC适配器实例的引用。此类已冗余，因此请继续阅读下一节以了解真正的核心内容。

### NfcAdapter

NFC适配器是您与NFC硬件之间的桥梁。它允许您检查NFC选项是否已打开，并控制向NFC标签推送NDEF数据以及从NFC标签接收NDEF数据。

您不应自行实例化NfcAdapter实例；而是应调用静态辅助方法getDefaultAdapter()，它是getSystemService()的快捷方式，以利用上下文中缓存的NfcAdapter。请参见以下代码，了解它在演示NFC库存应用中的用法：

```java
public class NFCInventoryActivity extends Activity
{
    //...

    NfcAdapter mNfcAdapter;

    //...

    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState)
    {
        //...

        // Get an instance of the context's cached NfcAdapter
        mNfcAdapter = NfcAdapter.getDefaultAdapter(this);

        // check if NFC is enabled
        Boolean nfcEnabled = mNfcAdapter.isEnabled();
        if (nfcEnabled)
        {
            // show off your fancy NFC feature!
        }
        else
        {
            // let the user know how to turn NFC on in the Settings
        }
        //...
    }
    //...
}
```

除了isEnabled()之外，NfcAdapter类中需要了解的两组主要方法是enableForegroundDispatch()和disableForegroundDispatch()，以及enableForegroundNdefPush()和disableForegroundNdefPush()，下一节将对其进行描述。

### 前台分发

enableForegroundDispatch()和disableForegroundDispatch()用于在扫描NFC标签时打开和关闭前台活动接收Intent分发的优先级。

为了说明这一点，假设您有两个NFC标签：一个编码了URI（http://m.foursquare.com），另一个是自定义MIME类型（application/root.gast.playground.nfc）。此外，主Activity类仅为root.gast.playground.nfc自定义MIME类型创建了IntentFilter。当启用前台分发且应用正在运行并处于焦点状态时，尝试扫描带有URI的标签将不会产生任何可见结果——甚至Activity选择器也不会被触发。

同样，如果像NXP的TagInfo这样的应用正在监听所有类型的标签扫描，当TagInfo应用在您的设备上运行并处于焦点状态时，它会将所有NFC扫描标签事件重定向到自身，因为它启用了前台分发。即使其他应用正在监听root.gast.playground.nfc标签分发事件，Android操作系统也不会通知它们。

### 在哪里声明Intent Filter：清单文件与Activity类

您可能会想：在AndroidManifest.xml中声明的NFC相关IntentFilter与在Activity类中声明的IntentFilter有什么区别？为什么要声明两个独立的实例，尤其是当它们监听同一事物时？

以下是NFC相关Intent在Android操作系统中的一些反应场景。所有场景都假设在我们演示应用的Android清单中设置了NDEF_DISCOVERED IntentFilter，并注册为每当标签匹配MIME类型root.gast.playground.nfc且不匹配其他类型时进行分发。所有场景还包含一个主Activity类，其中定义了onResume()方法并检查ACTION_NDEF_DISCOVERED Intent，以填充一组文本字段。

### 场景#1：Android设备已打开并正在等待主屏幕。未启用前台分发：

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_273_0.png)

图11-7：NFC场景#1

### 场景#2：演示应用已打开且未启用前台分发：

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_273_1.png)

图11-8：NFC场景#2

### 场景#3：演示应用已打开且已启用前台分发：

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_274_0.png)

图11-9：NFC场景#3

如场景#3所示，在允许Android操作系统处理清单文件中声明的Intent与通过前台分发处理它们之间，存在一些微妙但重要的差异。

### 在NFCInventoryActivity.java中实现Intent Filter

最佳实践是在Activity类的onPause()方法中禁用前台分发。在onResume()中启用前台分发。

在准备向标签写入数据时，启用前台分发尤其重要，否则当您将设备靠近基于URI的NFC标签时，它会直接将您带到Foursquare应用，而您将永远无法向该标签写入数据。

以下代码示例是演示库存应用实现前台分发方式的修改版本（为提高可读性而简化）：

```java
public class NFCInventoryActivity extends Activity
{
    // NFC-related variables
    NfcAdapter mNfcAdapter;
    PendingIntent mNfcPendingIntent;
    IntentFilter[] mReadTagFilters;

    /* Called when the activity will start interacting with the user. */
    @Override
    protected void onResume()
    {
        //...

        // Handle foreground NFC scanning in this activity by creating a
        // PendingIntent with FLAG_ACTIVITY_SINGLE_TOP flag
        mNfcPendingIntent = PendingIntent.getActivity(this, 0, new Intent(this, getClass()).addFlags(Intent.FLAG_ACTIVITY_SINGLE_TOP), 0);

        // Create intent filter to handle NDEF NFC tags detected from inside our application when in "read mode":
        IntentFilter ndefDetected = new IntentFilter(
            NfcAdapter.ACTION_NDEF_DISCOVERED);
        try {
            ndefDetected.addDataType("application/root.gast.playground.nfc");
        } catch (MalformedMimeTypeException e) {
            throw new RuntimeException("Could not add MIME type.", e);
        }
        mReadTagFilters = new IntentFilter[]{ ndefDetected };
        // Enable priority for current activity to detect scanned tags
        // enableForegroundDispatch( activity, pendingIntent,
        // intentFiltersArray, techListsArray );
        mNfcAdapter.enableForegroundDispatch(this, mNfcPendingIntent,
            mReadTagFilters, null);
        //...
    }
    /* Called when the system is about to start resuming a previous activity. */
    @Override
    protected void onPause() {
        //...
        mNfcAdapter.disableForegroundDispatch(this);
        //...
    }
}
```

要总结前面的代码：

- 1. 创建一个IntentFilter（ndefDetected）以监听root.gast.playground.nfc NDEF NFC标签。
- 2. 创建一个IntentFilter数组（mReadTagFilters），并使用之前的ndefDetected填充它。
- 3. 创建一个PendingIntent（mNfcPendingIntent）并设置FLAG_ACTIVITY_SINGLE_TOP标志，以便每次新的NFC扫描都不会创建多个主Activity实例。（这样做可确保Android返回按钮立即退出应用，而不是需要依次关闭几个最近扫描的NFC标签屏幕。）

与设置FLAG_ACTIVITY_SINGLE_TOP标志相关，您可能注意到也可能没有注意到，Activity的启动模式已设置为“singleTask”，以避免多个Activity实例。

```xml
<activity
    android:label="@string/app_name"
    android:launchMode="singleTask"
    android:name=".NFCInventoryActivity" >
```

有关Android返回栈的更多信息，请访问Android开发者网站：http://developer.android.com/guide/topics/fundamentals/tasks-and-back-stack.html。

- 4. 使用enableForegroundDispatch()方法启用前台分发。





## 通用标签过滤

如果你想为通用标签创建 IntentFilter，可以像下面的代码所示添加通配符数据类型 (*/*)，或者为 intentFiltersArray 参数使用 null。以下两个示例几乎等效，区别在于后者将默认使用 NfcAdapter.ACTION_TAG_DISCOVERED 而非 NfcAdapter.ACTION_NDEF_DISCOVERED，并且它会捕获所有标签。

### 使用通配符：

```
IntentFilter ndefDetected = new IntentFilter(
    NfcAdapter.ACTION_NDEF_DISCOVERED);
ndefDetected.addDataType("*/*"); //catch all MIME types
mNfcAdapter.enableForegroundDispatch(this, mNfcPendingIntent,
    mNdefExchangeFilters, null);
```

### 使用 null：

```
mNfcAdapter.enableForegroundDispatch(this, mNfcPendingIntent,
    null, null);
```

在清单文件中，使用 NDEF_DISCOVERED 更为可取，因为 TAG_DISCOVERED 是优先级最低的 IntentFilter，会对所有扫描到的 NFC 标签做出反应。不过，在 Activity 类中（意味着你的应用正在运行并拥有焦点），前两个 IntentFilter 示例之间差别不大，因为启用前台分发时，其他 Activity 无法接收该 intent。

如果你想在应用中为之前提到的 Foursquare 示例那样的 URI 创建 IntentFilter，可能如下所示：

```
IntentFilter ndefDetected = new IntentFilter(
    NfcAdapter.ACTION_NDEF_DISCOVERED);
ndefDetected.addDataScheme("http");
ndefDetected.addDataAuthority("m.foursquare.com", null);
ndefDetected.addDataPath("/venue/", 0);
```

## 前台 NDEF 推送

方法 enableForegroundNdefPush() 和 disableForegroundNdefPush() 在 API 级别 10 中提供，用于在 Android 设备之间共享 NDEF 数据。随着 Ice Cream Sandwich 的新功能，这两个方法已被弃用，较新设备应改用 setNdefPushMessage() 或 setNdefPushCallbackMessage()。这两种方法将在“点对点 NFC 共享”部分中进一步介绍。

## 响应 NDEF 标签

如“在 AndroidManifest.xml 文件中”部分所述，你可以在清单文件中创建 IntentFilter 来检测 NDEF 标签，也可以如“前台分发”部分所述，在应用的主 Activity 中创建它们。

要处理应用不在前台时分发的 Intents，请在 onResume() 方法中使用 getIntent().getAction() 来判断是否是 ACTION_NDEF_DISCOVERED 导致应用启动。

要处理前台 Intents，请在 `Activity` 中创建一个 `onNewIntent()` 方法。以下代码展示了使用 `ACTION_NDEF_DISCOVERED` 处理 NDEF 标签以及使用 `ACTION_TAG_DISCOVERED` Intent 处理非 NDEF 标签的逻辑。

```
public class NFCInventoryActivity extends Activity
{
    //...

    /** Called when the activity will start interacting with the user. */
    @Override
    protected void onResume()
    {
        //...

        // tag received when app is not running and not in the foreground:
        if ((getIntent().getAction()).equals(NfcAdapter.ACTION_NDEF_DISCOVERED))
        {
            NdefMessage[] msgs = getNdefMessagesFromIntent(getIntent());
            //do something with the NDEF messages here
        }

        //...
    }

    /**
     * This is called for activities that set launchMode to "singleTop" or
     * "singleTask" in their manifest package, or if a client used the
     * FLAG_ACTIVITY_SINGLE_TOP flag when calling startActivity(Intent).
     *
     * @Override
     protected void onNewIntent(Intent intent)
     {
         //...

         if (intent.getAction().equals(NfcAdapter.ACTION_NDEF_DISCOVERED))
         {
             NdefMessage[] msgs = getNdefMessagesFromIntent(intent);
             // Do something with the NDEF messages here
         } else if (intent.getAction().equals(NfcAdapter.ACTION_TAG_DISCOVERED))
         {
             Toast.makeText(this,
                 "This NFC tag currently has no inventory NDEF data.",
                 Toast.LENGTH_LONG).show();
         }

         //...
     }
    //...
}
```

请注意，`getNdefMessagesFromIntent()` 是一个自定义方法，将在下一节关于读取标签的内容中讨论。

## NdefMessage 和 NdefRecord

Android SDK 的 android.nfc.tech 包中的 NdefMessage 和 NdefRecord 类与前面“NDEF 数据格式”部分讨论的 NFC Forum 规范密切相关。作为回顾，NDEF 消息是一个容器，可以包含一个或多个 NDEF 记录。NDEF 记录包含有效载荷以及诸如类型、长度和可选有效载荷标识符等附加元数据。

在 Intent 对象上使用 getParcelableArrayExtra() 并指定项关键字 NfcAdapter.EXTRA_NDEF_MESSAGES，以获取 Parcel 中的原始数据。假设原始数据不为 null，你可以通过遍历原始 Parcelable 对象来创建 NdefMessage 对象。或者，由于在使用 NDEF 时通常只有一条消息，可以使用第一个索引处的值，例如 msgs[0]。

```
Parcelable[] rawMsgs = intent
    .getParcelableArrayExtra(NfcAdapter.EXTRA_NDEF_MESSAGES);

NdefMessage[] msgs = new NdefMessage[rawMsgs.length];
for (int i = 0; i < rawMsgs.length; i++) {
    msgs[i] = (NdefMessage) rawMsgs[i];
}
```

NdefMessage 的方法不多，但最重要的是 getRecords()，它只需返回一个 NdefRecords 数组。同样，对于 NDEF 通常只有一条记录，因此除非你另有所知，否则应从第一个索引处的值创建 NdefRecord。

getPayload() 很可能是你最常用的 NdefRecord 方法，但以下是 NdefRecord 的一些常用 getter 方法及其用法示例：

```
NdefRecord record = msgs[0].getRecords()[0];

//Returns the variable length payload
byte[] payload = record.getPayload();
Log.d(TAG, new String(payload));

// Returns the optional variable length ID
byte[] id = record.getId();
Log.d(TAG, "id: " + new String(id));

// Returns the variable length Type field
byte[] type = record.getType();
Log.d(TAG, "type: " + new String(type));

// Returns the 3-bit TNF. TNF is the top-level type.
short tnf = record.getTnf();
Log.d(TAG, Short.toString(tnf));
```

这就是读取 NDEF 数据的示例，但如果要创建自己的数据呢？在演示应用中，它有三个可编辑的文本字段，可以输入自由格式的文本字符串。为了可读性，演示应用在将值编码为字节数组以成为 NDEF 记录的有效载荷之前，会先根据文本字段输入创建一个 JSON 对象。

```
```java
JSONObject computerSpecs = new JSONObject();
// use computerSpecs.put("specTypeName", specTypeFieldValue); to populate JSONObject
String data = computerSpecs.toString();
byte[] dataBytes = data.getBytes(Charset.forName("UTF-8"));
```
```

NdefRecord 的实例化参数是字节数组，因此你还必须将自定义 MIME 类型编码为字节数组：

```
```java
String mimeType = "application/root.gast.playground.nfc";
byte[] mimeBytes = mimeType.getBytes(Charset.forName("UTF-8"));
```
```

由于你不会使用可选的 NDEF 记录标识符，请将其设置为空字节：

```
```java
byte[] id = new byte[0];
```
```

之后，只需实例化一个新的 NdefRecord 并传入以下内容：

- 一个 3 位 TNF 常量，这是一个更高级别的常量，用于指示正在编码的有效载荷类型。在此示例中，Ndef.TNF_MIME_MEDIA 的值为 0x00000002，表示它将遵循基于标准的 MIME 类型规范。其他选项包括：
  - TNF_ABSOLUTE_URI (0x00000003)
  - TNF_EMPTY (0x00000000)
  - TNF_EXTERNAL_TYPE (0x00000004)
  - TNF_UNKNOWN (0x00000005)
  - TNF_WELL_KNOWN (0x00000001)

- 作为字节数组的 MIME 类型

- 作为字节数组的 ID

- 作为字节数组的有效载荷数据

此代码通过将新创建的 NdefRecord 作为参数传入来创建一个 NdefMessage：

```
```java
NdefRecord record = new NdefRecord(NdefRecord.TNF_MIME_MEDIA,
mimeBytes, id, dataBytes);
NdefMessage m = new NdefMessage(new NdefRecord[] { record });
```
```

为 URI 创建 NdefRecord 的示例如下所示：

```
```java
byte[] uriBytes = "http://m.foursquare.com/venue/128530"
.getBytes(Charset.forName("US-ASCII"));
byte[] id = new byte[0];
byte[] emptyPayload = new byte[0];
NdefRecord record = new NdefRecord(NdefRecord.TNF_MIME_MEDIA,
uriBytes, id, emptyPayload);
NdefMessage m = new NdefMessage(new NdefRecord[] { record });
```
```

供你参考，清单 11-2 提供了完整的 createNdefFromJson() 自定义方法。

## 清单 11-2：NDEF 创建方法

```
```java
public class NFCInventoryActivity extends Activity {
...
private NdefMessage createNdefFromJson()
```
```



## 解析和读取 NDEF 标签

前面的示例使用 JSON 对象，但您可以以适合自己独特应用程序的任何方式定义数据负载。请记住要考虑将要写入的 NFC 标签的存储大小，并选择合适的负载架构以适应大小限制。

当扫描 NFC 标签时，Android 操作系统会自动解析标签上的元数据和负载数据，并将其封装到 Intent 中。在 Intent 对象上使用 `getParcelableExtra()`，并指定关键字名称 `NfcAdapter.EXTRA_TAG` 来读取 Tag 对象。

```
Tag detectedTag = intent
    .getParcelableExtra(NfcAdapter.EXTRA_TAG);

Log.d(TAG, tag.getId()); // log tag identifier if one is available
```

要了解有关此 Tag 对象的更多信息，例如其类型、大小或读写能力，需要为给定标签获取 ndef 对象的实例。如果您的标签使用的是非 NDEF 数据，则应改为获取另一受支持标签技术（例如 IsoDep 或 NfcV）的实例，如高级 NFC 文档中所述，网址为 http://developer.android.com/guide/topics/nfc/advanced-nfc.html。

以下代码片段展示了输出 Ndef 对象一些更有用的属性 getter 的示例，例如 getType()、getMaxSize()、isWritable() 和 canMakeReadOnly()：

```
Ndef ndef = Ndef.get(detectedTag);

// Get the NDEF tag type (such as NFC_FORUM_TYPE_1 through
// NFC_FORUM_TYPE_4 and MIFARE_CLASSIC)
Log.d(TAG, ndef.getType().toString());

// Get the maximum NDEF message size in bytes
Log.d(TAG, Integer.toString(ndef.getMaxSize()));

// Determine if the tag is writable.
Log.d(TAG, ndef.isWritable() ? "true" : "false");

// Indicates whether a tag can be made read-only
Log.d(TAG, ndef.canMakeReadOnly() ? "true" : "false");
```

作为从 Intent 解析 NDEF 消息的替代方案（例如，您正在存储对标签的引用而不是 Intent），可以在 Ndef 实例上使用 getNdefMessage() 方法，但在处理 Intent 时立即读取 NDEF 消息更方便，如下一个示例所示。供参考，getNdefMessage() 的用法如下所示：

```
Ndef ndef = Ndef.get(detectedTag);
// Read the current NdefMessage on this tag.
try {
    ndef.connect();
    NdefMessage ndefMessage = ndef.getNdefMessage();
    Log.d(TAG, ndefMessage.toString());
    NdefRecord record = ndefMessage.getRecords()[0];
    byte[] payload = record.getPayload();
    Log.d(TAG, new String(payload));
    // Do something with the payload here
} catch (IOException e) {
    Log.e(TAG, "IOException reading tag");
} catch (FormatException e) {
    Log.e(TAG, "FormatException reading tag");
}
```

## 准备向标签写入

由于 Android 手机上的 NFC 芯片位于移动设备上，而移动设备容易移动，因此最好在标签移入扫描范围并触发 Intent 时立即尝试向 NFC 贴纸写入。如果标签超出范围而您尝试向其写入，将会出现 I/O 错误。

与其注册更具体的 ACTION_NDEF_DISCOVERED IntentFilter，不如监听更通用的 ACTION_TAG_DISCOVERED IntentFilter。这样将使您能够格式化尚未采用 NDEF 格式的标签。

与您之前为读取标签创建前台分发所做的操作类似，为准备向标签写入也会执行类似操作。示例 NFC Inventory 应用有一个“更新”按钮，用于启用前台分发。

自定义 createNdefFromJson() 方法在清单 11-2 中介绍，自定义 writeTag() 方法在本代码片段后紧随其后的章节中介绍。

```
public class NFCInventoryActivity extends Activity {
    // ...

    // NFC-related variables
    NfcAdapter mNfcAdapter;
    PendingIntent mNfcPendingIntent;
    IntentFilter[] mWriteTagFilters;
    IntentFilter[] mNdefExchangeFilters;
    private boolean mWriteMode = false;

    /**
     * Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        // ...

        // write_tag element is the Update button
        findViewById(R.id.write_tag).setOnClickListener(mTagWriter);

        // Handle foreground NFC scanning in this activity by creating a
        // PendingIntent with FLAG_ACTIVITY_SINGLE_TOP flag
        mNfcPendingIntent = PendingIntent.getActivity(this, 0, new Intent(this,
                getClass()).addFlags(Intent.FLAG_ACTIVITY_SINGLE_TOP), 0);

        // Create intent filters to detect any NFC tag when attempting to write
        // to a tag in "write mode"
        IntentFilter tagDetected = new IntentFilter(
                NfcAdapter.ACTION_TAG_DISCOVERED);

        // Create IntentFilter arrays:
        mWriteTagFilters = new IntentFilter[] { tagDetected };
    }

    /*
     * This is called for activities that set launchMode to "singleTop" in their
     * package, or if a client used the FLAG_ACTIVITY_SINGLE_TOP flag when
     * calling startActivity(Intent). */
    @Override
    protected void onNewIntent(Intent intent) {
        // ...

        if (intent.getAction().equals(NfcAdapter.ACTION_TAG_DISCOVERED)) {
            Tag detectedTag = intent
                    .getParcelableExtra(NfcAdapter.EXTRA_TAG);
            writeTag(createNdefFromJson(), detectedTag);
        }
    }
}
```

```
//...
}
private void enableTagWriteMode()
{
    mWriteMode = true;
    mNfcAdapter.enableForegroundDispatch(this, mNfcPendingIntent,
            mWriteTagFilters, null);
}

private View.OnClickListener mTagWriter = new View.OnClickListener()
{
    @Override
    public void onClick(View arg0)
    {
        enableTagWriteMode();
    }
};

//...
}
```

## 向标签写入

一旦您拥有 NdefMessage 对象（无论是自行创建，请参阅“NdefMessage 和 NdefRecord”章节，还是存储之前扫描的 NFC 标签中的 NdefMessage），使用 Android SDK 向标签写入就非常简单了。

首先，必须使用 connect() 方法打开与 Tag 的 Ndef 对象的连接，以允许对 NFC 标签进行 I/O 操作。建立连接后，可以使用 writeNdefMessage() 方法并传入 NdefMessage 对象来向标签写入。可选地，如果标签技术支持，可以使用 makeReadOnly() 将标签设置为写保护。最后，使用 close() 方法关闭 I/O 连接。

以下是最简单形式的工作流：

```
Ndef ndef = Ndef.get(detectedTag);
// Read the current NdefMessage on this tag.
try {
    ndef.connect();

    // Overwrite the NdefMessage on this tag
    ndef.writeNdefMessage(ndefMessage);

    // Make a tag read-only.
    ndef.makeReadOnly();
} catch (IOException e) {
    Log.e(TAG, "IOException reading tag");
} catch (FormatException e) {
    Log.e(TAG, "FormatException reading tag");
}
```

但是，与任何需要 I/O 通信的操作一样，许多场景都可能导致写入过程失败，例如：

- 尝试向已设置为只读的标签写入。
- 尝试向无法容纳 NdefMessage 对象中数据的标签写入。
- 尝试向不支持 NDEF 的标签写入。
- I/O 错误，例如在写入过程中将设备从 NFC 标签上移开。

另外，如果要写入的标签尚未格式化为接受 NDEF 数据（例如 MIFARE Classic 标签），则必须先对其进行格式化。以下是示例 NFC Inventory 应用中使用的自定义 writeTag() 方法，您也可以在所有项目中使用：

## 清单 11-3：向标签写入 NDEF 数据的方法

```
boolean writeTag(NdefMessage message, Tag tag)
{
    int size = message.toByteArray().length;

    try
    {
        Ndef ndef = Ndef.get(tag);
        if (ndef != null)
        {
            ndef.connect();

            if (!ndef.isWritable())
            {
                Toast.makeText(this,
                "Cannot write to this tag. This tag is read-only.",
                Toast.LENGTH_LONG).show();
                return false;
            }
            if (ndef.getMaxSize() < size)
            {
                Toast.makeText(
                this,
                "Cannot write to this tag. Message size (" + size
                + " bytes) exceeds this tag's capacity of "
                + ndef.getMaxSize() + " bytes.",
                Toast.LENGTH_LONG).show();
                return false;
            }
        }

        ndef.writeNdefMessage(message);
        Toast.makeText(this,
```





## LISTING 11-3（续）

```
"A pre-formatted tag was successfully updated.",
Toast.LENGTH_LONG).show();
return true;
} else {
NdefFormattable format = NdefFormattable.get(tag);
if (format != null)
{
try {
format.connect();
format.format(message);
Toast.makeText(
this,
"This tag was successfully formatted and updated.",
Toast.LENGTH_LONG).show();
return true;
} catch (IOException e)
{
Toast.makeText(
this,
"Cannot write to this tag due to I/O Exception.",
Toast.LENGTH_LONG).show();
return false;
} else {
Toast.makeText(
this,
"Cannot write to this tag. This tag does not support NDEF.",
Toast.LENGTH_LONG).show();
return false;
}
} catch (Exception e)
{
Toast.makeText(this,
"Cannot write to this tag due to an Exception.",
Toast.LENGTH_LONG).show();
}
return false;
}
```

如果你想探索写入非 NDEF 数据，请参阅位于 developer.android.com 的 Android SDK 文档中的 android.nfc.tech 类。

## 把所有内容整合在一起

在本章中，你一直在收集构建一个简单的 NFC 库存追踪器所需的零碎内容，下面是一个快速回顾。

在 Android 清单 XML 文件中，使用 `<uses-feature android:name="android.hardware.nfc" />` 和 `<uses-permission android:name="android.permission.NFC" />` 选项来允许你的应用使用 NFC。另外，创建一个操作名为 `"android.nfc.action.NDEF_DISCOVERED"` 的意图过滤器，以便在应用未在设备上打开时处理 NDEF 格式的 NFC 标签。

在你的主 Activity 中，获取 NfcAdapter 的引用，并通过向 `enableForegroundDispatch()` 方法传递一个 PendingIntent 和一组 IntentFilter 数组来启用扫描标签的前台分发。

扫描的 NFC 标签会自动被封装到 Intent 中，因此通过对这些 Intent 应用 `getParcelableArrayExtra(NfcAdapter.EXTRA_NDEF_MESSAGES)` 来读取其中的数据，以提取 NDEF 消息。由于你将要写入的标签通常只有一个 NDEF 消息和一个 NDEF 记录，你可以通过获取 NdefMessage 的第一条记录来快速得到 NdefRecord 负载，例如 `ndefMessage.getRecords()[0].getPayload()`。

向标签写入通常意味着将 TNF 常量、MIME 类型和负载编码为单独的字节数组，并从中创建 NdefRecord 和 NdefMessage。使用 Tag 的 Ndef 对象上的 `writeNdefMessage()` 方法将内容写入标签。

NFC 库存演示应用程序将所有这些内容整合在一起，唯一的额外代码与处理 UI 元素有关。开始使用 NFC API 很简单！在本书提供的示例源代码和应用中查找完整的清单、主 Activity 代码以及支持的布局和字符串 XML 文件。

## 未来考虑

除了之前介绍的 Android API 之外，为了使 NFC 项目取得成功，你还应该考虑哪些方面？

## NFC N-Mark

为了让你的 NFC 应用程序或产品更加显眼，你可能希望从 NFC Forum 下载 N-Mark，如图 11-10 所示。这个徽标的使用方式与你可能使用 WiFi 或 Bluetooth 徽标的方式非常相似。考虑将 N-Mark 放在实际的 NFC 贴纸上，以帮助用户找到将移动设备放置以进行扫描的最佳位置。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_286_0.png)

图 11-10：NFC Forum 的 N-Mark。“N-Mark”徽标是 NFC Forum, Inc. 的商标或注册商标。

访问 http://www.nfc-forum.org/resources/N-Mark/ 了解更多信息。你必须同意点击通过许可才能下载各种图像格式的 zip 包。

## 对等 NFC 共享

随着 NXP Semiconductors 在 2011 年 11 月的一份新闻稿中宣布，他们已被设计进 90 部移动设备，NFC 启用交互的未来只会从新颖变为主流。

随着越来越多的设备支持 NFC，我们可以从仅仅将 NFC 视为一种被动的、单方面的对话，转变为一种对等交互。Android Beam 随最新的 Android 4.0 版本发布，应该为随时随地的交互开辟新的可能性。

使用最新的 Android API，如果指定的 `activity` 在前台，并且它与另一台屏幕已解锁的 NFC 启用设备接触，运行该 activity 的设备上将出现提示，请求“光束”到另一台设备。接收方随后可以接受或拒绝光束请求。

取决于数据格式，接收手机甚至不需要运行 Ice Cream Sandwich。它可以是运行 Gingerbread 的 Nexus S！

### 对等 Android API

以库存追踪示例为例，想象你正在更新一台计算机，但被紧急情况打断。你必须立即离开，但又不想丢失已经在文本字段中所做的编辑。你让同事过来，把你当前的文本字段值光束给他或她。

你只需要了解几个新 API 就能让你的应用支持发送对等 NFC 数据，所以如果你已经有一个 NFC 就绪的应用，只需几行代码就能让你的 NFC 数据共享正常工作。

在 API 级别 10 中，`NfcAdapter` 类引入了一对用于对等共享的方法：`enableForegroundNdefPush()` 和 `disableForegroundNdefPush()`。这两个方法自 API 级别 14 起已被弃用，以便为 `setNdefPushMessage()` 让路，后者可以自动光束预定义的 NDEF 消息，以及 `setNdefPushMessageCallback()`，用于在光束前按需构建 `NdefMessage` 对象。

要利用 Android Beam，你的 activity 必须实现 `android.nfc.NfcAdapter.CreateNdefMessageCallback` 接口，这意味着你必须在你的 `Activity` 中实现 `createNdefMessage()` 方法。

下面展示了你需要添加多少代码才能让库存演示应用通过利用已有的 `createNdefMessage()` 方法实现对等工作。接收手机将读取光束手机，就像读取普通 NFC 贴纸一样。

```
import android.nfc.NfcAdapter.CreateNdefMessageCallback;

public class NFCInventoryActivity extends implements
CreateNdefMessageCallback
{
    //...

    NfcAdapter mNfcAdapter;

    //...

    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        //...

// get an instance of the context's cached NfcAdapter
// check if NFC is enabled

// register the callback
// usage: setNdefPushMessageCallback( callback, activity,
// optionalExtraActivities)
mNfcAdapter.setNdefPushMessageCallback(this, this);
//...
}

@Override
public NdefMessage createNdefMessage(NfcEvent event) {
    NdefMessage msg = createNdefFromJson();
    return msg;
}
//...
}
```

## 勇往直前，拥抱 NFC！

本章介绍了已经存在的一些有趣的 NFC 实现，例如 Fruit Ninja 的战斗模式、Hashable 的社交握手、Touchanote 快速启动 Evernote 功能、Foursquare 签到以及 Android Beam。

以下是一些额外的想法，让你兴奋地为 Android 构建更多 NFC 启用的应用程序！

- 其他库存追踪系统。
- 无钥匙门禁系统。
- 两步验证身份验证，要求输入密码加上物理 NFC 启用对象，例如手机或标签。
- 时间追踪系统：想象将手机放在桌边以签到，取下以签退。
- 通知警报消音器：当你已经在桌面电脑上收到电子邮件和日历通知时，自动禁用手机发出的多余声音。
- 货币兑换应用程序：与朋友保持账目，或在酒吧或小企业中使用。
- 客户和桌号追踪应用程序：非常适合使用基于编号的点餐系统的餐厅。
- 使用对等模式替代常客和忠诚卡。
- 用于高端商品的安全优惠券，以防止假冒。
- 创新的零售购物体验：Best Buy 已经在其产品展示上附带链接到 Best Buy 移动网站产品页面的 QR 码，想象一下如果它也添加 NFC 贴纸会怎样。其他零售商应该考虑在店内使用贴纸为其产品添加元数据，以便潜在买家可以构建产品并排比较图表，或者将产品添加到在线购物车和愿望清单中。




- 加速基于位置的签到，以 Foursquare、Gowalla 或 Google Places 等服务为例。
- 互动玩具。
- 支持 NFC 的媒体（音乐和视频）中心。
- “智能”海报和广告。
- 特别活动促销：想象让人们前往实体位置以解锁内容，例如游戏关卡或免费音乐曲目。

你会用这些新的 NFC 功能做什么？

## SUMMARY

那是一次穿越 RFID 和 NFC 技术崎岖地貌的漫长旅程。希望到现在，你应该记住关于该技术本身的两个关键点：

- NFC 是特殊的 RFID 无线电频率 13.56MHz，以及
- 始终使用 NDEF 数据，以便在 Android 平台上轻松开发！

在将 NFC 实现到你的 Android 应用程序时，你应该牢牢掌握添加 intent 过滤器的多个位置以及如何读取/写入 NFC 标签。并且，始终记住启用前台分发的重要性。

展望未来，请记住使用 Android NFC 创建点对点体验是多么容易，并让你的应用程序为未来 1–3 年内即将进入消费市场的 NFC 支持设备的稳步增长做好准备。NFC 的未来前景非常光明！

尽管 NFC 技术潜在有用，但很可能会有一些应用程序需要检测的对象，这些对象并未配备 NFC 标签。接下来的两章将描述如何使用相机检测此类对象。

## 使用相机

## 本章内容

- 使用 Android 相机拍摄图像
- 创建你自己的 `Activity` 来控制相机
- 在相机预览期间连续拍摄图像
- 创建使用相机预览的简单条形码阅读器

Android 平台为图像处理创造了一个绝佳的机会，因为它提供了一种普遍可用、手持、廉价、易于编程、联网且提供相当于低端个人计算机处理能力的图像处理系统。本章将向你展示如何开始利用这个非凡的平台，重点介绍拍摄图像后立即进行的图像处理。

## 使用相机 Activity

如果你只想拍摄一张图像，事情再简单不过了。你所要做的就是创建一个操作 MediaStore.ACTION_IMAGE_CAPTURE 的 Intent，将文件名作为扩展数据传递给它，名称是 MediaStore.EXTRA_OUTPUT。然后调用 startActivityForResult()，将你的 Intent 和一个标识此 Intent 的标识符传递给你的 onActivityResult() 方法。

这样做会启动相机应用程序，让用户有机会自己控制相机参数并拍摄照片。照片将存储到你选择的文件中，完成后会调用你的 onActivityResult() 方法。

清单 12-1 展示了关键步骤，提供的代码中的 SimpleCaptureActivity 为你提供了完整的应用程序。

## 清单 12-1：拍摄照片

```
private final int PICTURE_ACTIVITY_CODE = 1;
private final String FILENAME = "sdcard/photo.jpg";
private void launchTakePhoto()
{
    Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
    mFile = new File(FILENAME);
    Uri outputFileUri = Uri.fromFile(mFile);
    intent.putExtra(MediaStore.EXTRA_OUTPUT, outputFileUri);
    startActivityForResult(intent, PICTURE_ACTIVITY_CODE);
}
protected void onActivityResult(int requestCode, int resultCode,
    Intent data)
{
    if (requestCode == PICTURE_ACTIVITY_CODE)
    {
        if (resultCode == RESULT_OK)
        {
            ImageView imageView =
                (ImageView) findViewById(R.id.imageview1);
            Uri inputFileUri = Uri.fromFile(mFile);
            imageView.setImageURI(inputFileUri);
        }
    }
}
```

如果你只需要一张照片，那么你只需要做这些。但你可能想做更多，而这正是本章其余部分要讲的内容。通过阅读，你将学习如何编写一个控制相机各个方面（对焦、闪光灯、白平衡等等）的 Activity，并为用户提供实时预览以供反馈。然后你将学习如何捕获和使用预览图像，最终理解一个完整的图像处理程序（用于条形码捕获）的工作原理。

## 使用你自己的 Activity 控制相机

编写你自己的相机 Activity 让你有机会控制相机的方方面面。Android 开发人员在 API Demos 示例代码（http://developer.android.com/resources/samples/ApiDemos/src/com/example/android/apis/graphics/index.html）中包含的 CameraPreview Activity 提供了一个有用的起点，它是本章第一个控制相机的程序 LiveCapture 的基础。本节展示了如何构建此 Activity，然后将其扩展以控制更多相机功能。

Android 为硬件开发人员提供了最大的实现自由度，这一点在相机方面体现得淋漓尽致。不同的 Android 平台可能有零个、一个或多个相机，每个相机可能具有不同的功能。因此，以一种能够适应可用相机的方式编写你的 Activity 是至关重要的。如果你不这样做，最好的情况是你会限制 Activity 的功能——更可能的是，当 Activity 遇到意外情况时会崩溃。

## 获取和释放相机

LiveCaptureActivity 必须做的第一件事是确定它将使用哪个相机进行捕获——记住，可能不止一个！基本过程在清单 12-2 中显示。

## 清单 12-2：选择相机

```
mNumberOfCameras = Camera.getNumberOfCameras();
CameraInfo cameraInfo = new CameraInfo();
for (int i = 0; i < mNumberOfCameras; i++)
{
Camera.getCameraInfo(i, cameraInfo);
if (cameraInfo.facing == CameraInfo.CAMERA_FACING_BACK)
{
mDefaultCameraId = i;
}
}
if (mDefaultCameraId == -1)
{
// test for no cameras
if (mNumberOfCameras > 0)
{
mDefaultCameraId = 0;
}
else
{
// nothing can be done; tell the user then exit
Toast toast = Toast.makeText(getApplicationContext(),
R.string.no_cameras, Toast.LENGTH_LONG);
toast.show();
finish();
}
}
```

如清单 12-2 所示，你首先使用 getNumberOfCameras() 确定相机数量。然后你测试每个相机，将其特性读入为此目的创建的 CameraInfo 对象实例中。如果至少有一个相机背对用户（即朝向 Android 设备的背面），LiveCapture 会选择它。

相机测试循环后的 if 语句处理找不到合适相机的情况。如果这是因为没有相机背对，而你使用第一个相机（如果有的话）。如果设备根本没有相机，你就放弃了。

在深入了解如何向用户显示预览的内部机制之前，设置中还有一个额外部分。相机程序必须表现良好，因为许多程序可能想要使用相机，但同一时间只能有一个程序使用它。作为 Android 程序员，你知道当你的 Activity 被暂停时，它可能会被永久停止。这就是为什么在 Activity 暂停时释放相机至关重要，如清单 12-3 所示。

## 清单 12-3：释放相机

```
protected void onPause() {
    super.onPause();
    if (mCamera != null) {
        mPreview.setCamera(null);
        mCamera.release();
        mCamera = null;
    }
}
```

如果你不释放相机，你的 Activity 可能会在仍然拥有相机时被终止——这不是一个好情况，而且很可能导致难以解释的 RuntimeException（因为它会在你的程序不再运行时发生）。

同样，当你的 Activity 启动时，你会想要恢复相机所有权，如清单 12-4 所示。

## 清单 12-4：打开相机

```
protected void onResume() {
    super.onResume();
    mCamera = Camera.open(mDefaultCameraId);
    mPreview.setCamera(mCamera);
}
```

这就是管理相机选择和所有权所需做的一切。下一节将讨论相机预览显示的工作原理。

## 预览视图

Preview 是一个显示相机图像实时预览的 View。完整代码在本章末尾的清单 12-11 中。你可以像使用任何其他 View 一样使用它，通过在 XML 布局描述文件中包含它将其插入到 Layout 中，就像 LiveCapture 在其 main.xml 中所做的那样：

```
<?xml version="1.0" encoding="utf-8"?>
<jill.android.Preview
    android:id="@+id/preview1"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >
</jill.android.Preview>
```

关于 Preview（以及在 Android 中显示相机预览）需要理解的关键是，它在 SurfaceView 字段中显示相机预览。SurfaceView 是 Android 中唯一可以显示相机预览的类。如果你要使用相机预览，必须有一个 SurfaceView。

Preview 在其构造函数中创建其 SurfaceView，如清单 12-5 所示。




## LISTING 12-5: 创建 SurfaceView

```
public class Preview extends ViewGroup implements SurfaceHolder.Callback {
    private SurfaceHolder mHolder;
    private SurfaceView mSurfaceView;

    public Preview(Context context, AttributeSet attributeSet) {
        super(context, attributeSet);
        mSurfaceView = new SurfaceView(context, attributeSet);
        addView(mSurfaceView);
        // Install a SurfaceHolder.Callback so we get notified when the
        // underlying surface is created and destroyed.
        mHolder = mSurfaceView.getHolder();
        mHolder.addCallback(this);
        mHolder.setType(SurfaceHolder.SURFACE_TYPE_PUSH_BUFFERS);
    }
}
```

关于 Preview 的构造函数，你还会注意到它创建了一个 SurfaceHolder（mHolder）来管理 SurfaceView。mHolder 是用于与摄像头通信（通过 Preview 中的回调）并将其连接到 SurfaceView 的对象。请注意，mHolder 的类型被设置为 SurfaceHolder.SURFACE_TYPE_PUSH_BUFFERS。在某些 Android 版本中，对于用于显示摄像头预览的 SurfaceView，这是必需的（在后续版本中会被忽略）。

接下来查看 Preview 中的 surfaceCreated() 和 surfaceDestroyed() 方法，如 Listing 12-6 所示。这些是 SurfaceHolder 用于与 Preview 类通信的回调方法。当你在 Listing 12-5 中调用 mHolder 的 addCallback() 方法时，已将这些方法告知 SurfaceHolder。摄像头无法在 SurfaceView 创建之前开始使用它，而创建并非立即完成。因此，surfaceCreated() 回调通过其 SurfaceHolder 将摄像头连接到 SurfaceView，而 surfaceDestroyed() 会终止正在进行的任何摄像头预览。

## LISTING 12-6: SurfaceHolder 回调方法

```
public void surfaceCreated(SurfaceHolder holder) {
    try {
        if (mCamera == null) {
            mCamera.setPreviewDisplay(holder);
        }
    } catch (IOException exception) {
        Log.e(TAG, "*IOException caused by setPreviewDisplay()", exception);
    }
}
```

```
public void surfaceDestroyed(SurfaceHolder holder) {
    if (mCamera == null) {
        mCamera.stopPreview();
    }
}
```

Preview 类的其余部分涉及连接到特定摄像头，尤其是选择合适的预览大小。重要的是要意识到，当你使用摄像头预览时，你实际上是将部分 Android 显示控制权交给了摄像头。这就是使用 SurfaceHolder 及其回调的原因，这些回调允许它在 SurfaceView 准备就绪时通知 Preview。SurfaceHolder 在应用程序（由 Preview 类体现）和摄像头之间充当中介。

摄像头提供给 SurfaceHolder 用于显示（稍后你还将看到，也用于图像处理）的图像，由摄像头以几种固定大小之一提供，称为预览大小。摄像头支持不同的预览大小，因为图像的用途决定了其形状和大小（例如，标准电视图像尺寸较小，宽高比为 4:3，而高清电视图像尺寸较大，宽高比为 16:9）。Android 的图形硬件可以拉伸预览图像以适应你提供的任何 View —— 但你不希望改变其宽高比（这会导致图像失真），并且如果可能，你希望正好填充 Preview 可用的空间。换句话说，摄像头图像的宽高比应与 Preview 的宽高比匹配。

要使宽高比匹配是棘手的，因为预览中显示的摄像头可能会因调用 setCamera() 方法而改变，并且每个摄像头支持不同的预览大小。同时，当显示旋转且 Android 重建用户界面时，Surface 对象的大小也可能发生变化。

Preview 提供 setCamera() 来选择要预览的特定摄像头，如 Listing 12-7 所示。setCamera() 所做的全部工作是从摄像头读取支持的预览大小，然后调用 requestLayout()。Preview 对 onLayout() 和 onMeasure() 的重写完成了实际工作：根据 mSupportedPreviewSizes 选择合适的预览大小并使用它启动摄像头。

## LISTING 12-7: setCamera

```
public void setCamera(Camera camera) {
    mCamera = camera;
    if (mCamera != null) {
        mSupportedPreviewSizes =
            mCamera.getParameters().getSupportedPreviewSizes();
        requestLayout();
    }
}
```

从摄像头支持的预览大小中选择最佳预览大小所需的计算在 getOptimalPreviewSize() 中完成，它会选择与宽高比匹配的预览大小（如果可能），否则选择最接近所需高度的大小（这至少会提供与显示区域分辨率大致相同的预览图像）。每当摄像头更改时，你都会从 switchCamera() 调用 getOptimalPreviewSize()，并使用计算出的大小来重写 onLayout() 和 onMeasure()。onLayout() 会尽可能将摄像头预览图像拉伸以填充 Preview 区域，如果图像未完全填充空间，则将其居中。最后，surfaceChanged() 将摄像头参数设置为该大小，并开始预览。

> 切勿在摄像头预览运行时尝试更改预览大小。如果这样做，你将会得到一个 RuntimeException。

请注意，你实际上并不会以任何方式与摄像头绘制代码交互，例如通过重写 `onDraw()`。这是不可访问的，并由 `SurfaceHolder` 控制。你能够更改预览图像区域显示的唯一方法是在 z-order 中将另一个（透明）视图放在其前面并在其上绘制。你也不允许以 Android 中常见的其他方式修改摄像头预览图像，例如将其设为半透明。

## 控制摄像头

LiveCapture 仅控制一个摄像头参数，即预览大小，但你可能希望控制许多摄像头参数。每个摄像头允许你控制其中一些或全部参数。控制它们的方法与 LiveCapture 中使用的技术类似：

- 控制摄像头并使用 `getParameters()` 为其获取一个 `Camera.Parameters` 对象。
- 使用 get 方法询问 `Camera.Parameters` 对象，以确定摄像头支持什么。
- 根据应用程序和用户的要求选择合适的设置。
- 通过使用 set 方法修改 `Camera.Parameters` 对象来分配所选值，然后调用 `setParameters()`。

大多数摄像头参数可以在摄像头预览运行时更改而不会出现问题，但每当你切换摄像头时，都必须停止并重新启动摄像头预览 —— 否则你会收到令人头疼的 `RuntimeException`。

下一节将探讨 LiveCapturePlus 如何控制更多摄像头参数。为了保持简单，你为每个不同的参数提供一个按钮；按下按钮会将参数推进到下一个合法值。

## 方向

如果你在 Android 设备上使用 LiveCapture，你会注意到一些令人困惑的行为：在某些方向下，预览图像是横向的。这是因为 Android 会自动旋转屏幕上的所有内容——文本等等——但它不会自动对摄像头预览执行此操作。这留给应用程序来控制。你将在 LiveCapture 的改进版本 LiveCapturePlus 中完成此操作，该版本还将允许你控制更多摄像头硬件。

显示方向与摄像头方向之间的关系难以理解，因为它涉及绕两个不同轴（摄像头和显示屏）的旋转。Android 提供两个测量值来确定如何定向图像：

- 显示屏的当前方向，来自 `getDefaultDisplay().getRotation()`。它是面向显示屏时顺时针测量的。
- 摄像头方向，在 Android 文档中定义为“摄像头图像需要顺时针旋转的角度，以便在显示屏的自然方向下正确显示”。它是 `CameraInfo` 对象中的一个字段，是摄像头固有的——随着 Android 设备旋转而不改变。





相机方向需要更多解释。数码相机使用图像传感器，它捕获图像并将其作为像素数组提供，你可以将坐标 (0, 0) 视为左上角，如图 12-1 所示。但是，(0, 0) 处的像素可能来自图像传感器的任何角落，具体取决于相机设计——图 12-1 显示了一个图像传感器，其中 (0, 0) 处的像素来自传感器的右上角。因此，你需要知道像素数组必须旋转多少度，才能再次与图像传感器对齐。这就是相机方向。

你可能会认为图 12-1 中的相机方向是 90°，但这实际上取决于相机位于 Android 设备的前面还是后面。如果相机在设备背面，则围绕相机轴顺时针旋转图像 90° 是正确的。但如果相机在设备正面，相机轴指向相反方向，因此 90° 顺时针旋转会导致图像倒置显示。你实际上需要进行 90° 逆时针旋转，这与顺时针旋转 270° 是同一件事。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_297_0.png)

这些计算在 setCameraDisplayOrientation() 中完成，来自 ManagedCamera Activity（这是 http://developer.android.com/reference/android/hardware/Camera.html#setDisplayOrientation(int) 的简化版本，如清单 12-8 所示。（LiveCapturePlus 和本章中的其他示例通过从中派生自己的活动来使用此 Activity。）你首先将当前显示方向从枚举值转换为数值。现在，可以将显示方向视为完成部分工作，以使相机图像正确定向——毕竟，用户已经为你旋转了显示屏（和图像）。你需要计算还需要什么额外旋转。对于后置相机，你只需计算你想要的旋转（即相机方向）与显示方向之间的差值即可。前置相机的计算相同，但你先按相机方向进行逆时针旋转（即 360 减去相机方向）。然后你调用 setDisplayOrientation() 将计算出的旋转应用到相机图像。

### 清单 12-8：setCameraDisplayOrientation

```
public void setCameraDisplayOrientation() {
    CameraInfo cameraInfo = new CameraInfo();
    Camera.getCameraInfo(mCameraCurrentlyLocked, cameraInfo);
    int rotation = getWindowManager().getDefaultDisplay()
    .getRotation();
    int degrees = 0;
    switch (rotation) {
    case Surface.ROTATION_0: degrees = 0; break;
    case Surface.ROTATION_90: degrees = 90; break;
    case Surface.ROTATION_180: degrees = 180; break;
    case Surface.ROTATION_270: degrees = 270; break;
    }

    int desiredRotation =
    (cameraInfo.facing == Camera.CameraInfo.CAMERA_FACING_FRONT) ?
    (360 - cameraInfo.orientation) : cameraInfo.orientation;
    int result = (desiredRotation - degrees + 360) % 360;
    mCamera.setDisplayOrientation(result);
}
```

## 缩放

LiveCapturePlus 通过在 switchCamera() 中进行简单测试来确定是否应启用相机缩放按钮：

```
mButtonZoom.setEnabled(cameraParameters.isZoomSupported()
&& cameraParameters.getMaxZoom() > 0);
```

getMaxZoom() 返回的值可能会因预览大小而异，这就是为什么 LiveCapturePlus 在确定如何显示预览以及预览大小之后（在 setCameraDisplayOrientation() 中）调用它。

> 你绝不应该在先调用 isZoomSupported() 确保其被允许之前调用 getMaxZoom()。某些相机在使用特定相机预览大小根本不支持缩放，因此在设置预览大小后，始终要测试 isZoomSupported()。另外，某些相机对 getMaxZoom() 返回 0 以指示不支持缩放，而不是对 isZoomSupported() 返回 false。

在此示例中，缩放的实际控制是在缩放按钮的 OnClickListener 中完成的：

```
Camera.Parameters cameraParameters = mCamera.getParameters();
cameraParameters.setZoom(cameraParameters.getZoom() + 1)
% cameraParameters.getMaxZoom() + 1);
mCamera.setParameters(cameraParameters);
```

这里发生的一切就是：每次用户按下缩放按钮时，你都会将缩放推进到下一级。缩放值是一个任意整数值。缩放的实际放大比率可在 getZoomRatios() 中获得。

## 对焦

对焦定义为物体成像尽可能清晰的距离。在 Android 设备中，对焦由一个字符串控制，这使得可以描述许多不同的对焦设置选项。你可以将其设置为无穷远、固定值，或用于微距镜头的近距离拍摄（你将在本章后面了解如何使用自动对焦）。

首先，说说微距镜头的重要性。在 Android 上进行图像处理时，你通常需要查看靠近相机的物体——条形码、文本等等。使用普通镜头做这几乎是不可能的，因为当你将相机移近物体时，它就会失去对焦。你要么将相机移得足够远以使物体对焦（但此时图像很小），要么将其移近以获得足够大的图像（但此时它又失去了对焦）。这就是为什么 Android 设备通常配备微距镜头非常棒的原因，微距镜头设计用于在近距离对焦良好，并提供良好的放大效果。

使用对焦的过程与缩放类似。当你切换到新相机时，如果存在任何支持的对焦模式，则启用对焦：

```
mFocusModes = cameraParameters.getSupportedFocusModes();
mButtonFocus.setEnabled(mFocusModes.size() > 0);
```

然后你在 mButtonFocus 的 onClick() 处理程序中遍历相机支持的各种对焦模式：

```
Camera.Parameters cameraParameters = mCamera.getParameters();
mFocusMode = (mFocusMode + 1) % mFocusModes.size();
cameraParameters.setFocusMode(mFocusModes.get(mFocusMode));
mCamera.setParameters(cameraParameters);
```

## 切换相机

mButtonSwitch 的 onClick() 代码使用 Preview 类中的 switchCamera() 方法在一个相机和下一个相机之间切换。它还管理其内部状态（哪些按钮已启用等等）。这里重要的是：在切换相机之前停止相机预览，并在打开下一个相机之前释放前一个相机。

只有在设置相机预览大小和显示方向后，才应重新启动相机预览。onClick() 调用 MainCameraActivity 中的 advanceCamera() 方法来执行此操作：

```
protected void advanceCamera()
{
    mCamera.stopPreview();
    mCamera.release();
    mDefaultCameraId = (mDefaultCameraId + 1) % mNumberOfCameras;
    mCamera = Camera.open(mDefaultCameraId);
    setCameraDisplayOrientation();
}
```

## 闪光灯

Android 相机上可能可用的闪光灯模式如表 12-1 所示。闪光灯通常在实时捕获中不可用，因此 LiveCapturePlus 中控制它的代码通常没有任何效果，但控制闪光灯的过程已得到说明。

## 设置相机参数时的 RuntimeExceptions

闪光灯的一个特性——以及其他一些相机参数，例如白平衡——是：即使你使用的是“合法”模式，设置它们也可能生成 RuntimeException。这显然是因为相机处于与请求参数不一致的状态。这种 RuntimeException 的使用似乎大多未被记录。是否生成 RuntimeException 的决定可能取决于相机制造商。这就是在 onClick 监听器中捕获（并忽略）RuntimeException 的原因。该应用程序也可以向用户报告设置相机参数失败，或记录该相机不支持请求的参数，并在将来避免使用它。

### 表 12-1：Android 闪光灯模式

| FLASH MODE | DESCRIPTION |
|---|---|
| FLASH_MODE_AUTO | 如果需要，则使用闪光灯 |
| FLASH_MODE_OFF | 闪光灯永远不会被使用 |
| FLASH_MODE_ON | 拍摄快照时将触发闪光灯 |
| FLASH_MODE_RED_EYE | 如果需要，闪光灯将在捕获前预先触发以减少红眼，然后在拍摄快照时触发 |
| FLASH_MODE_TORCH | 闪光灯持续开启 |

## 其他相机参数

相机支持许多其他可控参数，这些参数也在 LiveCapturePlus 中进行控制。

## 白平衡

环境光对捕获图像颜色的影响非常显著——如果没有白平衡补偿，在白炽灯照明下的室内场景看起来会发橙色——补偿这一点的一种方法是使用相机的白平衡功能。

Camera.Parameters 类中支持的白平衡设置如下列表所示。LiveCapturePlus 以与对焦、闪光灯和缩放相同的方式控制白平衡。

- WHITE_BALANCE_AUTO
- WHITE_BALANCE_CLOUDY_DAYLIGHT
- WHITE_BALANCE_DAYLIGHT
- WHITE_BALANCE_FLUORESCENT
- WHITE_BALANCE_INCANDESCENT



- WHITE_BALANCE_SHADE
- WHITE_BALANCE_TWILIGHT
- WHITE_BALANCE_WARM_FLUORESCENT

除非在您对场景非常了解的特定情况下，否则最好保留默认白平衡设置（`WHITE_BALANCE_AUTO`，如果支持），因为您通常不知道环境光是什么。如果您非常在意颜色，应该使用算法白平衡来尝试补偿相机自动设置可能无法检测到的光照变化。如果没有补偿，颜色可能会偏向光线的颜色，因此难以识别。后面将讨论一些此类技术。

## 高级对焦和测光设置

更高级的相机允许定义图像中的特定区域来控制对焦和曝光，以便获得感兴趣区域的最佳图像。

我们将把这些设置的选择留给专业摄影师，他们在拍摄场景的最佳图像时会使用类似的设置。您的程序可能无法访问选择适当设置所需的信息。

## 场景模式

一些相机允许您使用“场景模式”来选择白平衡、对焦、测光和闪光灯等预设值的集合。这样，无论您是在拍摄人像、在黑暗的剧院里，还是在派对上，都能拍摄出最佳照片。Android 中可用的场景模式如下：

- SCENE_MODE_ACTION
- SCENE_MODE_AUTO
- SCENE_MODE_BARCODE
- SCENE_MODE_BEACH
- SCENE_MODE_CANDLELIGHT
- SCENE_MODE_FIREWORKS
- SCENE_MODE_LANDSCAPE
- SCENE_MODE_NIGHT
- SCENE_MODE_NIGHT_PORTRAIT
- SCENE_MODE_PARTY
- SCENE_MODE_PORTRAIT
- SCENE_MODE_SNOW
- SCENE_MODE_SPORTS
- SCENE_MODE_STEADYPHOTO
- SCENE_MODE_SUNSET
- SCENE_MODE_THEATRE

您将在后面的条形码示例程序中了解如何使用场景模式。如果已知要捕获的图像类型，则最好在可用时使用适当的场景模式，因为您可以期望相机制造商为该场景类型做出了合理的选择。例如，SCENE_MODE_FIREWORKS 会关闭闪光灯并设置最大曝光时间。SCENE_MODE_PARTY 会将闪光灯设置为 FLASH_MODE_RED_EYE，并设置对焦参数以拍摄人像和合影。

## GPS

在 Android 中捕获并存储在文件中的图像包含嵌入的 GPS 坐标，这对于与 Web 上的地图应用集成很有用。setGps* 调用使您能够控制写入图像的 GPS 值。

## 颜色效果

出于娱乐目的，一些相机允许以各种方式操作图像中的颜色值，例如赋予一切棕褐色调，或使其看起来像照片底片。这些模式对于本章的目的来说用处不大。

## 创建一个简单的条形码阅读器

现在是时候享受乐趣并构建一个有趣的图像处理应用程序了。当您的应用程序试图解释某个“希望”被解释的东西时，图像处理要容易得多，而使用图像处理技术设计用于解释的最常见事物是条形码。BarcodeReaderActivity 是一个完整的应用程序，它捕获相机预览图像，对其进行解码，并尝试从中读取 EAN-13 条形码（最常见的条形码类型）。

BarcodeReaderActivity 包含四个先前未讨论过的有趣特性：

- 解码条形码
- 自动对焦
- 处理（而不仅仅是显示）相机预览图像
- 检测条形码并将其提取以进行解码

以下各部分将逐一探讨这些特性。

## 了解条形码

您在许多产品上都见过条形码。最常见的条形码类型是一维条形码，由若干垂直的黑白条纹组成。EAN-13 条形码（正式名称为国际物品编号，最初“International”意为“European”）编码 13 位十进制数字。它们是美国使用的通用产品代码（UPC）条形码的超集，因此示例条形码阅读器也适用于 UPC 代码。此类条形码通常用于通过编号识别产品。

在 EAN-13 条形码中，除了第一位（稍后讨论）之外，每个数字都用七个垂直条（此处及代码注释中称为基本条）编码，每个条可以是白色或黑色。条之间没有间距，因此两个相邻的同色条看起来像一个宽条。每个数字有两种不同的编码，一种是偶校验（即黑色条纹数为偶数），另一种是奇校验。

例如，数字 0 的奇校验编码模式为 0001101，其中 0 代表白色条，1 代表黑色条。如图 12-2 所示。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_303_0.png)

图 12-2: 零的奇校验条形码

BarcodeReader 在 Ean13Barcode1D 类中保存了描述 EAN-13 条形码的所有信息。不同奇校验数字的数字代码存储在 HashMap 中，如清单 12-9 所示。

### 清单 12-9: 奇校验数字代码

```java
/* The odd parity left (character set A) barcodes for the ten digits are:
0 = 3-2-1-1 = 0001101 = 0x0d
1 = 2-2-2-1 = 0011001 = 0x19
2 = 2-1-2-2 = 0010011 = 0x13
3 = 1-4-1-1 = 0111101 = 0x3d
4 = 1-1-3-2 = 0100011 = 0x23
5 = 1-2-3-1 = 0110001 = 0x31
6 = 1-1-1-4 = 0101111 = 0x2f
7 = 1-3-1-2 = 0111011 = 0x3b
8 = 1-2-1-3 = 0110111 = 0x37
9 = 3-1-1-2 = 0001011 = 0x0b
*/
mhOddLeft = new HashMap<Integer, Character>();
mhOddLeft.put(0x0d, '0');
mhOddLeft.put(0x19, '1');
mhOddLeft.put(0x13, '2');
mhOddLeft.put(0x23, '4');
mhOddLeft.put(0x3d, '3');
mhOddLeft.put(0x31, '6');
mhOddLeft.put(0x2f, '5');
mhOddLeft.put(0x3b, '7');
mhOddLeft.put(0x37, '8');
mhOddLeft.put(0x0b, '9');
```

### 变量命名约定

关于本及后续代码中使用的变量命名约定的简要说明：前缀 n 表示该变量是成员变量或字段，随后的小写字符指示变量的类型，n 表示 int，sz 表示 string，b 表示 byte，h 表示 HashMap，以此类推。

EAN-13 条形码由两组六个单独数字条形码组成，前后排列，并带有一些额外的装饰来标记条形码的开头、中间和结尾。

Ean13Barcode1D 在 public static final 变量中描述了条形码的整体结构：

开头和结尾的三条图案，由一个黑色条、一个白色条和一个黑色条组成：

```java
public static final int LEFT_WIDTH = 3; // number of elementary bars in the
                                          // left-side pattern
public static final int RIGHT_WIDTH = 3; // number of elementary bars in
                                           // the right-side pattern
```

中间的五条图案，由交替的白色和黑色条组成，并以黑色条开头和结尾，用于分隔两组六个数字：

```java
public static final int MID_WIDTH = 5; // number of elementary bars in the
                                         // middle pattern
```

整个条形码周围保证留有一些空白。这就是为什么在图像中搜索条形码时，您可以寻找一些空白，后跟开头和结尾的黑-白-黑图案。

EAN-13 条形码中存在以下三种复杂情况：

- 隐含的第一位数字，它在模式左半部分的数字校验中编码（但左半部分的第一位数字始终保证具有奇校验）。
- 条形码中的最后一位是校验位，其值由基于其他数字的简单计算确定。
- 模式的右半部分仅使用奇校验编码，并且白色和黑色条被反转。

以下各部分将探讨 Ean13Barcode1D 如何处理每种复杂情况。

## 校验与隐含的第一位数字

在解码条形码左半部分时，您会在 decodeBarcode() 方法中检测并记录每个数字的校验。此时，bStripes 是图像的二进制编码（0 = 黑色，1 = 白色），nCurr 是 bStripes 中当前正在解释的条纹位置的索引：

```java
for (int nDigit = 0; nDigit < LEFT_DIGITS; nDigit++) {
    int nSum = 0;
    // build an index into digitCodes for this pattern
    for (int i = 0; i < DIGIT_WIDTH; i++) {
        nSum = nSum * 2 + bCompressed[nCurr++];
    }
    if (nDigit == 0) {
        // in EAN-13 the first digit always has odd parity
        if (mbOddLeft.containsKey(nSum)) {
            sbBarcode.append(mbOddLeft.get(nSum));
            nLeftParity = 1;
        } else {
```





```
// the first digit didn't match any of the codes
    return null;
}
// else {
//     // determine the parity of the digit
//     if (mOddLeft.containsKey(nSum)) {
//         sbBarcode.append(mhOddLeft.get(nSum));
//         nLeftParity = (nLeftParity * 2) + 1;
//     } else if (mhEvenLeft.containsKey(nSum)) {
//         sbBarcode.append(mhEvenLeft.get(nSum));
//         nLeftParity = nLeftParity * 2;
//     } else {
//         return sbBarcode.toString();
//     }
// }
}
```

decodeBarcode() 首先在 nSum 整数中构建一个索引，该索引对图像中的位模式进行编码，黑色条纹用 1 表示，白色条纹用 0 表示。数字 0 以奇偶校验编码，其位模式为 0001101，如图 12-2 所示，并在 nSum 中编码为十六进制值 0x0d。然后 decodeBarcode() 在 mhOddLeft（奇偶校验编码的数字）和 mhEvenLeft（偶偶校验编码的数字）中查找编码值。如果编码值在两个 HashMap 中都找不到，它将返回找到的内容。

```
if (mhFirstDigit.containsKey(nLeftParity)) {
    sbBarcode.insert(0, mhFirstDigit.get(nLeftParity));
} else {
    return sbBarcode.toString();
}
```

同样，如果 decodeBarcode() 找不到编码的奇偶校验，它将返回已找到的条形码。Ean13BarcodeID 作为演示程序背后的理念是返回已读取的条形码的任何部分，以便向用户提供正在读取的内容的反馈。这样可以更好地演示条形码读取，因为用户可以看到条形码读取过程的一部分。在“真正的”条形码读取程序中，只有在读取并验证校验位后，才会返回完整的条形码。

## 校验位

校验位在 verifyCheckDigit() 方法中计算，该方法由 decodeBarcode() 调用，如清单 12-10 所示。

## 清单 12-10：verifyCheckDigit

```
private static boolean verifyCheckDigit(String digits) {
    // compute check digit
    // add odd digits
    int nOddSum = 0;
    for (int i=1; i<digits.length()-1; i+=2) {
        nOddSum += Character.digit(digits.charAt(i), 10);
    }
    // add even digits
    int nEvenSum = 0;
    for (int i=0; i<digits.length()-1; i+=2) {
        nEvenSum += Character.digit(digits.charAt(i), 10);
    }
    // compute odd digit sum * 3 + even digit sum;
    int nTotal = nOddSum*3 + nEvenSum;
    // check digit is this sum subtracted from the next higher
    // multiple of 10
    int checkDigit = (nTotal/10 + 1) * 10 - nTotal;
    return Character.digit(
        digits.charAt(digits.length()-1), 10) == checkDigit;
}
```

该计算由 EAN-13 条形码的设计规定。先分别求和奇数位和偶数位，然后将奇数和乘以三并加上偶数和。接着计算下一个更高的 10 的倍数与该总和的差。结果将是 0-9 之间的一个数字。这应该与条形码中的最后一位数字匹配。如果匹配，ReadBarcode 将在条形码显示中设置一个对勾：

```
mTextViewResult.setText(szBarcode);
mFoundBarcode = Ean13BarcodeID.verifyCheckDigit(szBarcode);
mCheckBoxResult.setChecked(mFoundBarcode);
```

## 条形码右半部分

条形码右半部分的解码与左半部分类似，有两点不同：1) 在右半部分，白色和黑色条形是反转的；2) 右半部分专用奇偶校验。这大大简化了代码；你只需将白色条形编码为 1，将黑色条形编码为 0，然后使用奇偶校验查找表：

```
// nCurr points to the end of the left digits
nCurr += MID_WIDTH;
for (int nDigit = 0; nDigit < RIGHT_DIGITS; nDigit++) {
    int nSum = 0;
    // build an index into digitCodes for this pattern
    for (int n = 0; n < DIGIT_WIDTH; n++) {
        nSum = nSum * 2 + (1 - bCompressed[nCurr++]);
    }
    if (mOddDigitLeft.containsKey(nSum)) {
        sbBarcode.append(mOddDigitLeft.get(nSum));
    } else {
        // the first digit didn't match any of the codes
        return sbBarcode.toString();
    }
}
```

同样，如果 decodeBarcode() 找不到匹配项，它只会返回部分匹配以供显示。现在是时候退一步再次查看相机控制，并讨论自动对焦，这对于处理条形码至关重要。

## 自动对焦

要拍摄用于处理的条形码的好图像，必须确保其对焦准确。与预览大小或闪光灯等相机属性不同，自动对焦不是你只需设置一次然后就忘记、让相机无限期处于自动对焦模式的属性。相反，它是你发送给相机的命令，最终会完成。自动对焦期间实际发生的情况是，相机正在物理上移动镜头进出，并测量其在某些定义区域内捕获图像的清晰度（在某些相机上，可以通过使用 setFocusAreas() 设置对焦区域来控制这些区域）。这会持续一段时间，之后相机会报告其测量结果是否表明已实现良好对焦。

BarcodeReaderActivity 在其 onResume() 方法中启动自动对焦，并将其传递给 mReadBarcode，后者实现了 Camera.AutoFocusCallback：

```
mCamera.autoFocus(mReadBarcode);
```

ReadBarcode 对回调的实现非常简单：

```
@Override
public void onAutoFocus(boolean success, Camera camera) {
    if (success) {
        // try again
        camera.autoFocus(this);
    } else {
        mFocused = 5;
    }
}
```

当相机调用回调时，相机已对焦或未对焦，这由 success 变量的状态显示。如果自动对焦失败，自动对焦回调会重新启动自动对焦。如果成功，它会设置一个值（mFocused），该值将递减读取条形码的尝试次数。假设是，当用户移动相机时，条形码会保持对焦一段时间，因此你会进行多次读取尝试，给用户时间将条形码读取器定位到合适的位置。

onPreviewCallback() 将很快更详细地讨论。但为了完善自动对焦的讨论，onPreviewCallback() 执行的最后一件事是重新启动自动对焦：

```
finally {
    if (--mFocused == 0) {
        camera.autoFocus(this);
    }
}
```

mFocused 会被递减，因此在放弃并重新启动自动对焦之前，它会尝试识别条形码几次。（只要 mFocused 非零，相机就会不断调用 onCameraPreview()，你也会不断处理图像。）

因此，整个过程的工作方式如下：

- 1. 启动自动对焦。
- 2. 自动对焦完成时：如果失败，则重新启动；否则，进行多次尝试以检测条形码。
- 3. 完成条形码检测尝试后，重新启动自动对焦。

## 停止回调

每次释放相机时，都应该手动停止所有回调——否则，回调可能会在相机释放后被调用，你会得到一个难以解释的 RuntimeException。ManageCameraActivity 在其 onPause 实现中执行此操作：

```
mCamera.autoFocus(null);
mCamera.setErrorCallback(null);
mCamera.setOneShotPreviewCallback(null);
mCamera.setPreviewCallback(null);
mCamera.setPreviewCallbackWithBuffer(null);
mCamera.setZoomChangeListener(null);
mCamera.release();
mCamera = null;
```

请注意，无需先确定回调是否已设置为其他值，就可以安全地将回调设置为 null。

## 使用相机预览图像并检测条形码

当相机预览图像准备好进行处理时，Android 会调用 onPreviewFrame()。这是在 BarcodeReaderActivity 的 onResume() 方法中设置的：

```
mCamera.setPreviewCallback(mReadBarcode);
```

关于 onPreviewFrame() 请牢记两点：

- > 相机预览大小、相机方向甚至相机本身可能会在每次调用时有所不同，例如当用户更改设备方向时。因此，不要假设上一张预览图像与当前预览图像有任何共同点，这一点很重要。
- > 所有预览图像格式都是非常简单的未压缩像素布局。预览格式由控制相机的程序控制，可能可以选择一种格式来简化你的工作。但是，只有 NV21 格式得到所有相机的支持，因此除非你有充分理由使用其他格式，否则应使用 NV21，这是默认格式。

让我们来看看 NV21 格式，因为它非常重要。它基于 YUV 颜色空间，这是从黑白电视转向彩色电视的遗留物——YUV 中的 Y 是原始黑白电视亮度值。U 和 V 被添加到黑白信号中，以便可以对颜色进行编码。为了与黑白电视兼容，Y 信号首先发送，然后发送 U 和 V 信号，信号结构使得现有黑白电视会忽略 U 和 V 信号而仅显示 Y。彩色电视可以解码 U 和 V 信号，并将它们与 Y 一起用于创建红绿蓝（RGB）颜色值，然后显示该值。





NV21的结构与早期彩色电视信号非常相似。Y首先出现，然后是U和V，分辨率降低。（U和V的分辨率不必像Y那样高，因为人眼对亮度变化的敏感度高于对颜色变化的敏感度。通过以降低分辨率提供U和V，NV21节省了空间，几乎没有可观察的图像质量损失。）

图12-3详细展示了NV21布局。该格式由NxN U像素数组组成，后跟N/2xN/2 V和U像素对数组，每对中V排在前面。所有像素均作为8位无符号字节存储，最小值为0x00，最大值为0xff。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_309_0.png)

在条码阅读中，你不关心颜色（使用相机预览图像中的颜色值将在下一章讨论），因此你可以忽略VU矩阵，并将相机预览图像视为NxN无符号字节数组。

查看ReadBarcode中onPreviewFrame()实现的代码，该代码使用输入相机预览图像。它首先使用相机参数来确定预览图像的尺寸：

```
Parameters cameraParameters = camera.getParameters();
int imageFormat = cameraParameters.getPreviewFormat();
if (imageFormat != ImageFormat.NV21) {
    Size size = camera.getParameters().getPreviewSize();
}
```

在条码阅读程序中，你尽可能灵活，允许用户水平或垂直读取条码。这意味着你必须从图像中按列或按行读取条码。水平读取图像值（按列）的代码很简单：

```
int i = 0;
for (nCol = nStartCol; nCol < nEndCol; nCol++) {
    int nValue = 0xff & (int) data[nRowOffset + nCol];
    nValues[i++] = nValue;
}
```

这段代码唯一有趣的地方在于，通过与掩码0xff进行按位与运算，将输入字节值转换为整数。这样做的原因是，图像字节值范围从0（十六进制0x00，黑色）到255（十六进制0xff，白色）。Java中的字节值是有符号的，因此如果直接将此值用作字节值，任何大于128（0x80）的值都会被符号扩展为负数——换句话说，大于128的亮度值会被误解。通过与0xff执行按位与运算，你可以移除符号扩展位，并将图像字节转换为无符号整数值。例如，如果图像值为0xff，它将在Java中被解释为有符号字节值-1，并转换为整数值-1，即0xffffff。将其与0xff进行按位与运算，得到整数值0x000000ff，即255，这是你计算所需的值。

你很快就会进行实际的条码搜索。如果水平方向未找到条码，则垂直重复搜索，按行获取图像值：

```
i = 0;
for (nRow = nStartRow; nRow < nEndRow; nRow++) {
    int nValue = 0xff & (int) data[nColOffset + nRow
    * width];
    nValues[i++] = nValue;
}
```

你可能注意到了此方法中对DebugImage的奇怪（不可用）调用。下一节将讨论这些内容。

## 在Android上调试图像处理程序

大部分情况下，Android出色的调试工具——模拟器以及能够进入在Android设备上运行的程序、检查变量等功能——对图像处理效果很好。然而，如果不控制正在处理的图像，几乎不可能调试图像处理程序。如果你尝试使用相机捕获的实时图像作为程序输入，要确保可靠、一致的输入数据就太困难了。此外，有时需要将人工图像输入图像处理程序进行测试。使用模拟器调试图像处理程序也非常困难，因为没有实时相机可用。

为此，你需要一种方法来捕获良好的测试图像，然后在测试运行期间替换它们。onPreviewFrame()通过使用DebugImage来实现这一点。DebugImage中的方法使你能够捕获相机预览图像并重复使用它，甚至可以用人工相机预览图像替换相机将提供的图像。

onPreviewFrame()使用两次对DebugImage方法的调用：

```
boolean bWrite = false, bRead = false;
if (bWrite) {
    DebugImage.writeGrayImage(data, width, height,
    "barcode.png");
}
if (bRead) {
    data = DebugImage.readGrayImage(width, height,
    "barcode.png");
}
```

DebugImage中的两个方法（均为静态，使其易于插入程序）是：

```
boolean writeGrayImage(byte[] bData,
int nWidth, int nHeight, String szFilename)
```

和

```
byte[] readGrayImage(Integer nWidth, Integer nHeight, String szFilename)
```

你可以使用writeGrayImage()方法将所选的灰度图像写入Android文件系统。你所要做的就是在调试器中，在bWrite的条件测试之前设置一个断点，并在拥有良好测试图像时将值设置为true（当然，你也可以通过在应用程序源代码中将值设置为true，或通过调试按钮来实现这一点）。一旦图像位于Android文件系统中，你就可以将其上传到PC并详细检查，甚至可以修改它以生成最佳测试数据。你可以通过将bRead值设置为true（无论是在调试器中还是通过编辑代码），简单地用此图像替换相机预览图像。

应当注意的是，这些例程远非快速。它们仅旨在用于调试目的。使用这些例程读取和写入图像，比在设备上捕获和显示分辨率高得多的图像，或将其写入SD卡要慢得多。这是因为将压缩图像写入SD卡的Android例程已针对硬件支持进行了优化。

请注意，writeGrayImage()和readGrayImage()仅读取和写入NV21相机预览图像的灰度分量。下一章将讨论处理颜色分量。

现在让我们回到讨论条码的检测和解码。

## 检测条码

EAN13BarcodeID类提供了一个名为searchForBarcode()的方法，该方法在图像值的一维数组中搜索条码。searchForBarcode()利用一些重要的图像处理概念来查找条码：

- 局部阈值处理
- 多分辨率图像处理

查看这些概念在searchForBarcode()中是如何应用的。

人眼在补偿照明变化方面表现出色，因此你可以观察一个被阳光明亮照亮的场景，同时仍能分辨出阴影中的物体——尽管来自阳光下物体的光线比来自阴影中物体的光线强几个数量级。事实上，人眼做得如此之好，以至于你都意识不到场景中存在多大的变化。但是，当你试图教计算机进行图像处理时，就会显而易见我们的眼睛做了多么了不起的工作。相机捕获的图像值范围非常窄（0到255），且呈线性分布。当你观察相机拍摄的图像时，即使是一张白纸的图像，你也会看到亮度的显著变化，这是照明变化的结果，尽管白纸在你眼中看起来是完美的白色。你需要找到方法来忽略这些不重要的亮度变化，以便找到你要寻找的东西。

像Android设备中使用的相机那样，相机通过改变捕获图像的传感器曝光时间来补偿场景中的亮度变化——更长的曝光时间会提供更高的光敏感度。你可能注意到，当从拍摄明亮场景切换到较暗场景时，相机需要一秒钟左右来调整这一点。但这只影响整体场景亮度；你需要做更多工作来处理场景内部的亮度变化。例如，条码的一侧可能比另一侧亮得多。如果你在整个条码上使用“白色”和“黑色”的恒定定义，你可能无法分辨出一侧或另一侧的条形，因为它们看起来会全白或全黑。

searchForBarcode()使用一种简单的局部平均技术，将每个像素的亮度与其周围像素的平均亮度进行比较，以确定它是白色条还是黑色条。如果亮度大于局部平均值，则为白色；否则为黑色。局部平均值的高效计算方法是先计算一行中像素的累积和：

```
int[] nCumulativeSum = new int[nValues.length];
nCumulativeSum[0] = nValues[0];
for (int i = 1; i < nValues.length; i++) {
    nCumulativeSum[i] = nCumulativeSum[i - 1] + nValues[i];
}
```

nCumulativeSum[i]随后包含像素0、1、...、i的和。要计算任何一系列像素的和，例如从i+1到j，你只需计算nCumulativeSum[j]和nCumulativeSum[i]之间的差值即可。因此，要计算给定像素i周围像素的平均值，你只需取nCumulativeSum中适当值的差值，然后除以平均值中的像素数量。这提供了一种简单、快速的方法来计算局部阈值：

```
int nPixelValue = nPixelSum / nPixCount;
int nLocalAverage = (nCumulativeSum[nEnd] - nCumulativeSum[nStart])
    / (nEnd - nStart);
if (nPixelValue > nLocalAverage) {
    bCompressed[j++] = 0;
} else {
    bCompressed[j++] = 1;
}
```

searchForBarcode()中使用的另一个图像处理概念是多分辨率处理数据。你不知道条码距离相机有多近。为了调整这一点，你使用局部阈值处理，将图像行压缩为一系列白色或黑色的基本条（0或1值），先每个基本条取一个像素，然后每个基本条取两个像素，以此类推。这是以简单的方式完成的：

```
// this is the number of pixels we look left and right to determine
final int LOCAL_THRESH = 32;
for (int nPixelsPerBar = 1;
     nPixelsPerBar < nValues.length / TotalWidth;
     nPixelsPerBar++) {
    int nPixVal = 0, nPixCount = 0, j = 0;
    byte[] bCompressed = new byte[nValues.length];
    for (int i = 0; i < nValues.length; i++) {
        nPixVal += nValues[i];
        nPixCount++;
        if (nPixCount == nPixelsPerBar) {
            int nEnd = Math.min(nValues.length - 1,



i + LOCAL_THRESH);
int nStart = Math.max(0, i - LOCAL_THRESH);
// the code for computing BCompressed goes here ...
nPixVal = 0;
nPixCount = 0;
}

条码起始位置的扫描非常简单——你只需在 bCompressed 数组中查找模式 "00101"（条码开头的黑-白-黑条形图案前面总会有一些空白）。找到它后，你在对应条码末尾的位置查找相应的模式 ("10100")。如果两个模式都找到了，则尝试解码条码。

使用所有这些代码，你可以扫描像图 12-4 中所示的条码。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_313_0.png)

**试试看**
选择条码按钮，并将摄像头对准图 12-4 中的条码。

虽然这种方法展示了一些基本的图像处理概念，速度非常快，并且适用于规范的条码图像，但它远非完美。假设条码的位置使得其白色和深色基本条的宽度都完全相同且为整数，并且大约从图像中的整数位置开始。这两个假设都可能不成立——尤其是假设所有基本条宽度都相同。当打印条码图案的纸张不垂直于摄像头的视线时，条码一端的基本条会比另一端更宽。这一点在扫描时摄像头距离条码非常近的情况下尤其成立。换句话说，你需要考虑条码的透视畸变。

要进一步了解如何处理条码，最佳去处是 Zxing Google 代码网站（http://code.google.com/p/zxing/）。那里的代码不仅能正确高效地处理透视畸变和其他图像处理问题，还能处理非常广泛的各种条码，包括一维码和二维码。而且它为 Android、J2ME 以及许多其他平台提供了条码扫描实现。这段代码已成为条码扫描的开源标准——你很可能已经在 Android 设备上使用过它了。

## 摘要

在本章中，你学习了如何构建一个控制摄像头的 `Activity`，包括摄像头选择、缩放、对焦以及其他硬件摄像头参数。该 `Activity` 使用摄像头预览来显示摄像头图像，你学习了如何控制摄像头的自动对焦，以及如何捕获预览图像并在简单的条码识别程序中使用它。你还了解了 NV21 格式的结构，这是 Android 的默认预览图像格式，以及 EAN-13 条码的设计。

下一章将深入探讨图像处理，描述图像处理程序的结构，并介绍 JJIL，这是一个专为移动设备图像处理设计的库。你将学习如何使用 JJIL 构建图像处理程序。本章以一个 Android 标志识别程序结束，该程序展示了如何从彩色预览图像开始，将其转换为适合处理的形式，检测特定颜色的像素，提取这些像素的区域，根据大小和颜色挑出最可能的 Android 标志，并显示其位置——速度足够快，可以在用户移动设备时跟踪标志。

## 图像处理技术

### 本章内容？

- 解释图像处理程序的工作原理
- 使用 JJIL 进行图像处理
- 示例图像处理管道

在第 12 章中，你学习了如何访问和控制 Android 摄像头以及如何捕获和处理图像。但是，图像处理远不止于知道如何捕获图像。几十年来，人们为处理图像处理中的各种问题开发了技术，这些技术可以直接应用于 Android 的图像处理，只需稍加注意。本章将向你展示如何运用这些技术，首先通过描述图像处理程序的一般结构，然后通过示例程序说明图像处理程序的开发。

### 图像处理程序的结构

图像处理程序具有一种特征结构，这种结构源于将大型输入图像转换为更小的有意义结果集合的需求。图像处理程序的设计者以两种方式利用这种特征结构：第一，设计与这种特征结构相匹配的数据和控制结构；第二，开发可以在不同图像处理程序中反复使用的算法。

### 图像处理管道

图像处理程序通常结构化为图像处理管道：也就是说，它们作为一系列对图像的操作步骤，从输入图像开始，在每个阶段将图像转换为更有用——而且通常更小——的图像，或者可能转换为不同的数据结构。例如，在 Android 图像处理程序中，你可能从 NV21 颜色图像格式的输入图像开始，将该图像转换为 RGB 图像，在该图像上进行一些测量（例如白平衡测量），将该测量应用到 RGB 图像以生成新的 RGB 图像（例如，使用白平衡测量进行颜色校正），然后进行进一步处理以提取感兴趣的对象。

借助图像处理管道，可以将每个步骤视为一个独立的单元，以确保它做对了事情，并替换其他步骤以提高性能。在刚才提到的颜色校正示例中，一个白平衡测量可以替换为另一个，对其他阶段几乎没有影响，除非可能提高性能。

### 常见图像处理操作

广义上讲，存在两种不同类型的图像处理操作：一种是以图像为输入并生成新图像的操作，另一种是以图像为输入并生成不同类型数据结构的操作。本节将探讨这两类操作的不同种类，大致按从最简单的计算到最复杂的计算的顺序排列。你通常会在图像管道中按此顺序看到它们的应用，因为你希望在图像较大时尽早应用最简单的操作，将更复杂的操作留到数据量减少后再进行。

### 图像到图像操作

点操作对单个图像像素应用数学运算。示例包括：

- 阈值处理：简单的阈值操作将小于某个值（称为阈值）的值赋为 0，将大于阈值的值赋为 1。你在第 12 章中使用了阈值处理，将输入图像值（范围从 0 到 255）更改为二进制值以识别条码。图 13-1 显示了一个阈值处理操作。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_317_0.png)

图 13-1：对图像进行阈值处理

直方图均衡化：直方图均衡化是改善图像对比度的一种方法。直方图是像素值的频率计数。对比度较差的图像往往具有直方图，这些直方图“聚集”在潜在图像值的一小部分中。图 13-2 给出了一个示例。在原始图像中，草莓的对比度较低，像素值仅在中间范围内，如直方图所示。直方图均衡化重新分配像素值，使直方图跨越整个像素值范围。结果图像具有更高的对比度，更容易识别可能感兴趣的特征，例如种子。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_318_0.png)

图 13-2：直方图均衡化

转换：转换操作是一种特殊的点操作：你将一种类型的图像转换为另一种类型，而不以任何其他方式解释图像像素的内容。例如，你可以将 Android NV21 颜色图像转换为 RGB 颜色图像，或将 RGB 颜色图像转换为灰度图像。转换操作通常非常快，可以通过查找表或高度优化的计算来实现。例如，用于将 NV21 图像（使用 YUV 表示颜色，输入整数值 nY、nU 和 nV）转换为 RGB 颜色空间（输出整数值 nR、nG 和 nB）的计算如下：

```
int ny = nY - 16;
int nu = nU - 128;
int nv = nV - 128;
int nR = Math.max(0, Math.min(255, (( 298 * ny + 409 * nv + 128) >> 8)));
int nG = Math.max(0, Math.min(255, (( 298 * ny - 100 * nu - 208 * nv + 128) >> 8)));
int nB = Math.max(0, Math.min(255, (( 298 * ny + 516 * nu + 128) >> 8)));
```

你将在本章后面了解更多关于 NV21 图像的内容。

缩减：在缩减操作中，你按常数因子减小图像大小，例如通过对 2×2 方形像素区域求平均值来将图像宽度和高度减半。这些操作通常使用数学技巧进行优化，例如在第 12 章条码检测中用于计算局部阈值的技巧。计算了像素的累积和，因此你可以通过从 cumulativeSum[j] 减去 cumulativeSum[i] 来计算从 1+i 到 j 的像素和。

空间变换：空间变换操作重新排列像素的位置而不改变其值，例如通过旋转或拉伸像素。你可以使用查找表高效地实现这些操作。





- 过滤：过滤操作将二维数学滤波器应用于图像，以增强感兴趣的某些特征，或滤除某些不需要的伪影。这些操作包括边缘检测、平滑、降噪、对比度增强等等。关于这些操作有大量文献，它们既适合数学分析，也适合计算分析和优化。

- 分组：分组操作是将图像归约为一小组特征的重要步骤，但它们仍然输出图像。一个示例是连通分量，它对输入二值图像进行标记，使得两个像素具有相同的值仅当它们在输入中之间存在连通路径时。这些操作通常代价相对较高，并且仅在其他代价较低的操作应用以减小图像尺寸之后才应用。

接下来，你将查看将图像转换为另一种数据结构的操作。这是从图像中提取有用信息的关键步骤。这些操作不自然地分为组，因此你将只看到一些重要示例。

## 图像到对象操作

也许最重要的图像到对象操作是计算直方图。直方图是像素值的频率计数。对于灰度字节图像，它只是一个包含256个整数值的数组，值i等于像素值i出现的次数。直方图用于增强图像的对比度并为阈值选择选择适当的值。

在图像中查找对象的一个重要操作是Hough变换。这种操作对一种特殊的图像执行空间变换，旨在定位特定形状的对象。最简单、也是最初的Hough变换旨在在云室照片中查找直线。直线在二维数组中由斜率和y轴截距参数化。每个通过阈值测试的像素都被映射到可能经过该点的所有可能直线，并对对应于这些直线的数组元素进行递增。数组中的峰值对应于图像中的直线。Hough变换已被开发用于检测各种形状。

在使用连通分量对图像进行标记后，下一步通常是使用特征提取来提取连通区域的描述。该算法生成图像中连通区域的列表，并测量它们的面积、中心、周长以及可能的其他有用特征。你可以使用这些特征来确定你要查找的特定对象的位置。

由于这些图像处理操作非常重要并且执行相同类型的处理，因此使用数据和控制结构来组织它们是有意义的，这些结构使它们易于使用和开发。我构建了这样的一个库，称为Jon的Java成像库（JJIL），这是下一节的主题。

## Jon的Java成像库（JJIL）

JJIL专门针对计算和内存供应有限的设备（例如Android设备）上的图像处理进行了优化。JJIL是开源的，可在http://code.google.com/p/jjil/上获得，并包含前几节中描述的所有图像处理操作。本节探讨JJIL的结构。

## 图像

JJIL中的两个核心概念在jjil.core中定义：Image和PipelineStage。Image是一个存储图像数据并具有确定宽度和高度的对象。图像还支持以数组形式访问其数据。存在多种不同类型的图像：灰度（8位、16位和32位像素）；彩色（8位像素）；以及复数（32位像素）。还存在更专业的图像，例如用于获取输入图像的一部分并跟踪该部分位置的子图像类型。

所有Image类型都支持这些方法：

- 构造函数Image(int cWidth, int cHeight)创建给定宽度和高度的新图像。

- Image clone()返回图像的“深”副本，即实际创建图像像素副本的副本。请注意，在管道阶段中处理的图像通常使用“浅”副本传递，允许重用其像素，以提高空间效率。

- int getHeight()返回图像高度。

- int getWidth()返回图像宽度。

Image类型还支持访问其像素的方法。为了尽可能提高效率，图像数据可以直接作为一维数组访问。此方法称为getData()。例如，Gray8Image（支持有符号8位图像像素的图像）实现了此方法：

```
byte[] getData()
```

## 管道阶段

PipelineStage是图像到图像的操作。它将单个图像作为参数并生成另一个图像作为输出。其他参数必须通过构造函数或辅助方法提供。PipelineStage的输入和输出类型均为Image；这使得将多个阶段组合成序列变得更容易（尤其是在没有泛型的情况下），但使得在运行时检查参数类型成为必要。

PipelineStage必须实现此方法：

```
void push(Image in)
```

它还可以实现这些方法，或使用默认实现：

```
boolean isEmpty()
Image getFront()
```

这些方法的语义如下：

- push(Image)：将Image作为输入。在验证其为正确类型（例如，Gray8Image或RgbImage）后，对该输入执行所需的任何处理。输出（如果有）被保存，以便可以使用getFront()检索，并且输出的存在（如果有）被设置，以便可以使用isEmpty()检索。

- isEmpty()：返回一个布尔值，指示是否可以从PipelineStage获取输出。每个管道阶段在给定输入时可以返回零个、一个或任意数量的输出。PipelineStage的用户必须在尝试检索输出之前使用isEmpty()测试输出的存在情况——否则，在调用getFront()时会生成异常。

- getFront()：返回使用push()处理输入后得到的下一个Image。调用getFront()时，当前图像会从PipelineStage的内部存储中“弹出”；再次调用getFront()会返回一个新图像（如果有的话，可以使用isEmpty()确定）。如果没有图像，则抛出IllegalStateException。当管道阶段提供多个图像时，每个新图像都通过新的getFront()调用检索，在使用isEmpty()检测图像存在后进行。

除了这些公共方法外，PipelineStage还实现了一个受保护的方法，以帮助PipelineStage派生类的实现者。这是：

```
setOutput(Image imageResult)
```

此方法用于常见情况，即push()操作返回单个Image。push()的实现者调用setOutput(Image imageResult)将push()操作的输出设置为imageResult，然后isEmpty()和getFront()的默认实现会将图像正确提供给调用者。

以下代码展示了一个简单PipelineStage的完整示例（来自jhlabs的算法）。它实现了一个转换操作，将有符号字节图像（Gray8Image）转换为32位图像（Gray32Image）：

```
public class Gray8toGray32 extends PipelineStage {
/** Creates a new instance of Gray8toGray32 */
public Gray8toGray32() {
}
/** Converts an 8-bit gray image into a 32-bit image by replicating,
* changing the data range of the bytes from -128 to 127 to 0 to 255.
*
* @param image the input image.
* @throws IllegalArgumentException if the input is not a
* Gray8Image
*/
public void push(Image image) throws IllegalArgumentException {
if (!(image instanceof Gray8Image)) {
throw new IllegalArgumentException(image.toString() + " should be a Gray8Image, but isn't");
}
Gray8Image gray = (Gray8Image) image;
byte[] grayData = gray.getData();
Gray32Image gray32 = new Gray32Image(image.getWidth(), image.getHeight());
int[] gray32Data = gray32.getData();
for (int i=0; i<gray.getWidth() * gray.getHeight(); i++) {
/* Convert from signed byte value to unsigned byte for
* storage in the 32-bit image.
*/
```




int grayUnsigned = ((int)grayData[i]) - Byte.MIN_VALUE;
/* Assign 32-bit output */
gray32Data[i] = grayUnsigned;
}
super.setOutput(gray32);
}

这个 PipelineStage 仅实现 push() 方法。它依赖 isEmpty() 和 getFront() 的默认实现。

push() 的第一步是验证参数类型是否正确。必须在运行时执行此测试，因为所有 PipelineStages 都接受图像参数：

```
if (!(image instanceof Gray8Image)) {
throw new IllegalArgumentException(image.toString() + " * " +
" should be a Gray8Image, but isn't");
}
```

此测试之后，您可以安全地将输入参数作为 Gray8Image 的引用获取：

```
Gray8Image gray = (Gray8Image) image;
```

拥有 Gray8Image 引用后，您可以访问图像中的数据（像素）：

```
byte[] grayData = gray.getData();
```

您需要一个输出图像来存储结果。如果输出也是 Gray8Image，通常的做法是重用输入。（为了节省内存，PipelineStages 可以修改其输入。调用者不应假设输入不会被修改，如果需要保留原始数据，必须使用 clone() 对输入进行副本）。但此输出是 Gray32Image，而非 Gray8Image。因此，您必须创建一个新图像来存储结果：

```
Gray32Image gray32 = new Gray32Image(image.getWidth(), image.getHeight());
```

您可以像处理输入图像一样获取输出数据的指针：

```
int[] gray32Data = gray32.getData();
```

现在您将设置输出像素。循环通过将所有像素视为一个大数组来遍历它们（请注意，由于输入和输出图像大小相同，不会出现越界访问的可能性）。您不需要执行将图像视为二维数组所需的算术运算，因为这是一个点操作：

```
for (int i=0; i<gray.getWidth() * gray.getHeight(); i++) {
```

将 8 位有符号值转换为 32 位整数的实际操作会添加一个偏移量，因此有符号像素中的最小值（即 -128）映射到 0。按照惯例，图像处理算法将图像数据作为无符号整数值进行操作，其中 0 表示黑色，255（在 8 位图像数据中）表示白色。将该特殊值与最小字节值相互映射可以简化某些算法：

```
int grayUnsigned = ((int)grayData[i]) - Byte.MIN_VALUE;
/* Assign 32-bit output */
gray32Data[i] = grayUnsigned;
```

请注意，Byte.MIN_VALUE = -128，因此第一条语句中的减法实际上是在将有符号字节值转换为整数后向其添加 128。

算法的最后一步是将输出提供给调用者。您可以使用 PipelineStage 的受保护 setOutput() 方法来完成此操作：

```
super.setOutput(gray32);
```

您按以下方式使用该类：

```
Gray8Image ImgGray8 = new Gray8Image(cWidth, cHeight);
/* ... initialize ImgGray8 ... */
Gray82Gray32 g232 = new Gray82Gray32();
g232.push(imgGray8);
if (g232.isEmpty()) {
/* error, this should never happen */
}
Image imgResult = g232.getFront();
if (!(imgResult instanceof Gray32Image)) {
/* error, Gray82Gray32 returned wrong type */
}
Image imgGray32 = (Gray32Image) imgResult;
/* ... use ImgGray32 ... */
```

既然您了解了如何在 JJIL 中构建图像到图像的操作，请看看如何使用两个 JJIL 控制结构 Sequence 和 Ladder 将它们组装成图像处理流水线。

## Sequence

Sequence 正如其名称所暗示的那样，是一系列图像到图像的操作，换句话说，是一系列 PipelineStage 操作。Sequence 本身也是一个 PipelineStage，因此只需构建 Sequence 并在 Sequence 上使用 push()，即可将图像传递给一系列图像处理算法。

以下代码显示了一个示例。这个序列（来自条码阅读系统）通过选择绿色分量将彩色图像转换为灰度图，裁剪灰度图，然后对结果应用水平 Canny 边缘检测操作：

```
Sequence seq = new Sequence();
seq.add(new RgbSelect2Gray(RgbSelect2Gray.GREEN));
seq.add(new GrayCrop(topLeftX, topLeftY, cWidth, cHeight));
seq.add(new CannyHoriz(cCannyWidth));
seq.push(imageInput.clone());
if (seq.isEmpty()) {
/* error -- no output from Canny */
}
Image imageResult = seq.getFront();
```

构建 Sequence 后，可以反复用于处理图像。Sequence 类中 push() 实现的逻辑会正确处理 isEmpty() 和 getFront()，因此如果某个 PipelineStage 产生多个输出，每个输出都会传递给 Sequence 中的后续阶段，这样 Sequence 可以产生与其组成的 PipelineStages 所提供的输出数量一样多的输出。

## Ladder

某些图像处理流水线比简单的线性顺序更复杂；它们组合多个图像以产生结果。Ladder 提供了一种简单机制，用于将两个 PipelineStages（当然，也可以是 Sequences）组合成一个新的 PipelineStage。它接受两个 PipelineStage 对象以及一个从抽象类 Ladder.Join 派生的特殊类。构造方法如下：

```
Ladder(PipelineStage pipeFirst, PipelineStage pipeSecond, Ladder.Join join)
```

继承自 Ladder.Join 的类必须实现此方法：

```
Image doJoin(Image imageFirst, Image imageSecond)
```

此方法接受两个图像作为参数，并将它们组合以生成单个图像作为输出。

Ladder 本身也是一个 PipelineStage。其 push() 方法的工作原理如图 13-3 所示。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_324_0.png)

图 13-3：Ladder

如图 13-3 所示，Ladder 的 push() 实现首先复制输入图像（使用 clone()），以便每个 PipelineStage 都获得自己的副本。这样，一个 PipelineStage 可以自由修改图像数据而不影响另一个。处理后，生成的 Image 对象会使用 doJoin() 操作进行组合。

两个 Sequences 不需要具有相同数量的步骤。一个可以对其输入执行一系列操作，而另一个可能执行更简单的操作。Ladder 在操作其 PipelineStages 的输出时会正确处理 isEmpty() 和 push()，但它要求每当一个 PipelineStage 中有输出图像可用时，另一个 PipelineStage 中也必须有输出图像可用，因此对每个流水线执行 push() 操作所产生的图像数量必须相同。否则，它将无法在适当的时间调用 doJoin()。

作为 Ladder 使用的一个简单示例，假设您想在图像中检测条码，但必须在没有自动对焦相机（如 Android 设备所具有的）的设备上执行此操作。您需要以某种方式锐化模糊图像以获得更好的识别效果。您可以先要求用户水平扫描条码，使条码边缘呈垂直方向，然后尝试锐化图像中的垂直边缘。实现此目的的一种方法是使用高斯模糊。该技术的思路是水平模糊图像，然后从原始图像中减去模糊后的图像。结果如图 13-4 所示。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_325_0.png)

图 13-4：增强失焦条码

此 Ladder 的代码使用 jhl_algorithm 中的 GraySub 类，该类通过计算两个 GrayImage 输入的差值来实现 doJoin()。它还使用 GaussHoriz，该类对其 GrayImage 执行水平模糊操作，以及 copy() 方法，该方法将输入浅拷贝（即不创建新像素；无需替换像素，因为 Ladder 的 push 操作会执行此操作）到输出。它还使用 Copy，一个空 PipelineStage（注意大小写——这与前面提到的 copy 方法不同），它只是将输入复制到输出，以便可以从原始图像中减去模糊图像：

```
/* Create Copy PipelineStage */
Copy c = new Copy();
/* Create Gauss blur PipelineStage */
GaussHoriz gh = new GaussHoriz(10);
/* Create Join object */
GraySub gs = new GraySub();
/* Create Ladder */
Ladder lad = new Ladder(c, gh, gs);
```

可以使用此 Ladder 简单地调试图像，方法如下：

```
lad.push(imageIn);
if (lad.isEmpty()) {
/* error, no output */
}
Image imageOut = lad.getFront();
```

使用此 Ladder 一段时间后，您可能会注意到输出往往相当暗。这是因为您正在减去两个值几乎相同的图像，结果接近 0（黑色）。修复此问题的简单方法是执行直方图均衡化，使用 jhl_algorithm 中的 GrayHistEq。您只需创建一个新 Sequence，将 Ladder 放在前面，然后添加一个直方图均衡化阶段。生成的代码可以简单地写成：

```
/* Create Ladder */
Ladder lad = new Ladder(


new Copy();
new GaussFilter(10);
new GraySub();
/* Create Sequence */
Sequence seq = new Sequence(lad);
seq.add(new GrayHistEq());

整个序列可以简单地通过执行：

```
seq.push(imageIn);
if (seq.isEmpty()) {
// error, no output
}
Image imageOut = seq.getFront();
```

当然，一旦像这样构建了一个Ladder，就可以反复用来处理图像，就像Sequence一样。

既然你了解了JJIL的结构，退后一步，看看如何将使用JJIL的图像处理集成到旨在检测Android徽标的Android应用程序中。

## JJIL与检测Android徽标

作为一个简单的示例，编写一个程序来检测图像中的Android徽标，依据徽标的颜色和紧凑性。从你在第12章开发的简单ReadBarcode程序开始，展示如何将JJIL集成到onPreviewFrame()方法中以显示徽标的位置。

从简单的方法开始——太简单而无法很好地工作，但这是一个开始：

- 1. 获取一张彩色图像。
- 2. 查找接近绿色的像素。
- 3. 找到这些像素的最大连通区域。
- 4. 你已经找到了徽标。在其周围绘制一个绿色矩形。

我在DetectLogo中构建了一个开发此图像处理程序的简单框架，如图13-5所示。你将把它作为开发其他图像处理程序的基础。它在顶部窗口中显示相机预览图像，并提供另一个屏幕区域来显示处理后的图像和任何结果。你使用一个派生自ImageView的类（称为LogoView）来显示图像位图和任何处理结果——在此例中，是一个绿色矩形，显示你认为徽标所在的位置。

快速查看一些用于调试图像处理程序的工具。就像在上一章中，你提供了一种读写灰度图像以进行调试的方法，在这里，你在DebugImages.writeNv21Image和DebugImages.readImageNv21中提供了一种读写彩色图像的方法。它们执行Android中使用的YUV颜色空间与你进行处理的RGB颜色空间之间所需的转换。RGB与Android的YUV之间转换的实际代码在jjil.android.AndroidColors中给出。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_327_0.png)

图13-5：DetectLogo

查看DetectLogo中的图像处理管道，看看前面的每个步骤是如何实现的。主要图像处理是在你在构造函数中设置的管道中完成的：

```
RgbAbsDiffGray radg = new RgbAbsDiffGray(Color.GREEN);
Gray8Threshold gtb = new Gray8Threshold(-48, true);
mSeqThreshold = new Sequence(radg);
mSeqThreshold.add(gtb);
```

mSeqThreshold有两个步骤：使用RgbAbsDiffGray计算RGB像素颜色与目标颜色之间的差异，在此例中为绿色（因为Android徽标是绿色的）。这被输出为一个Gray8Image，其中Byte.MIN_VALUE（即-128）表示零差异，Byte.MAX_VALUE表示最大差异。管道中的下一阶段使用Gray8Threshold将此图像在-48处进行阈值处理，传递（即设置为255）所有小于阈值的像素，并将大于阈值的像素设置为0（黑色）。（-48的值是通过实验选择的——它分离了图像的绿色部分。）结果类似于图13-5下半部分所示：注意Android徽标的绿色部分以及绿色苹果如何显示为斑块。

你只需将输入图像推入管道来处理它：

```
mSeqThreshold.push(rgb);
Image imThresholded = mSeqThreshold.getFront();
```

然后将生成的阈值图像传递给mGbcc，一个Gray8ConnComp类型的对象，以计算图像的连通分量：

```
mGbcc.push(imThresholded);
```

连通分量是查找徽标的关键步骤（就像在许多图像处理程序中一样），因为它将图像转换为一小组区域。输入图像中的每个连通像素斑块最终都成为Gray8ConnComp输出中的一个独立项目。输出还按大小（连通像素数量）排序，因此你可以非常简单地选择最大的连通区域并获取其边界矩形：

```
if (mGbcc.getComponentCount() > 0)
{
    Rect r = mGbcc.getComponent(0);
}
```

此边界矩形被传递给LogoView对象以供显示。

在深入算法之前，先尝试运行该程序。你可以通过单击图书应用中的“Detect Logo”按钮来运行它。你可能会注意到两点：1）它慢得像糖浆；2）它效果不太好。

该程序速度的根本问题是它在处理能力有限的计算机上处理大图像。智能手机的性能远不及现代台式计算机——考虑到设计师必须应对的所有限制，你也不应该指望它们如此。但是，事实上，它们确实拥有足够的图像处理能力。如果你看图像处理的历史，台式机在20世纪80年代初开始在实时系统的图像处理中发挥重要作用——而智能手机的处理能力可与20世纪80年代初台式机上可用的处理能力相媲美，在许多情况下甚至更强。问题出在哪里？

简单地说，问题是你正在处理的图像对于当前任务来说太大了。当台式机在20世纪80年代接管图像处理时，它们处理的图像大小为512×512甚至256×256（这是当时电子相机能够生成的全部）。Android相机生成的图像要大得多。你必须限制图像大小，才能在Android应用程序中实现所需的速度。

### 选择合适的图像大小

要用简单粗暴的方法检测Android徽标，你不需要高分辨率图像。事实上，因为你并不关注徽标的内部结构，图像稍微模糊一点也没关系——高分辨率图像反而会拖慢你的速度。因此，你需要尽可能减小图像大小，以便快速处理图像。

你有多种方法来做到这一点。最明显的方法，因为你正在使用相机的图像预览功能，就是设置适当的预览大小。将DetectLogoActivity的switchCamera()方法更改为ManageCameraPasterActivity中使用的版本：

```
Camera.Parameters cameraParameters = mCamera.getParameters();
List<Size> sizes = cameraParameters.getSupportedPreviewSizes();
int width = Integer.MAX_VALUE, height = Integer.MAX_VALUE;
for (int i=0; i<sizes.size(); i++) {
    Size s = sizes.get(i);
    if (s.width < width) {
        width = s.width;
        height = s.height;
    }
}
cameraParameters.setPreviewSize(width, height);
mCamera.setParameters(cameraParameters);
```

这段代码读取相机可用的预览大小，并选择宽度最小的那个，这通常会给你最小的可用图像大小。

现在DetectLogoFaster将相机预览大小设置为尽可能小，但它仍然太大。为什么？嗯，使用我测试这段代码的设备，相机可用的预览大小为1280 x 720、960 x 544、800 x 400、640 x 480和480 x 320。即使是480 x 320的图像也有153,600个像素。这要处理的像素太多了！

减小图像大小的另一种方法是使用图像处理操作，例如平均值。你将在DetectLogoFaster中这样做。看看这里使用的图像处理管道：

```
RgbAbsDiffGray radg = new RgbAbsDiffGray(Color.GREEN);
Gray8Reduce g8r;
try {
    g8r = new Gray8Reduce(2,2);
} catch (Error e) {
    return;
}
// then pass all pixels less than -84
Gray8Threshold g8t = new Gray8Threshold(-84, true);
// Now build the pipeline
mSeqThreshold = new Sequence(radg);
mSeqThreshold.add(g8r);
mSeqThreshold.add(g8t);
```

你之前已经看到如何使用JJIL构建图像处理管道，所以简单来说，这个管道首先使用RgbAbsDiffGray将每个彩色像素的颜色与绿色进行比较（当然，它是绿色，因为你正在寻找绿色的Android徽标），它计算指定颜色与每个像素之间在颜色空间中的差异的绝对值。这被作为一个有符号字节值返回，偏移量为-128。然后你使用Gray8Reduce对这个字节图像进行平均，将其水平和垂直方向的大小减小两倍。然后你使用Gray8Threshold以固定阈值（-84）对图像进行阈值处理。这将绿色像素变为白色，使其易于检测，并将其他所有内容设置为黑色，使其易于忽略。

现在DetectLogoFaster正在应用两种提高速度的技术——选择最适合任务的最接近的图像大小，以及在计算上减小图像大小。但它仍然不够快。你还能做什么？

如果Android操作系统能给我们提供一种使用硬件加速更改图像大小的好方法就好了——但它没有，至少目前没有（暗示，暗示）。你只能自谋出路。

首先，修改Nv212RgbImage中NV21到RgbImage的转换例程，使其一开始就不会创建一个过大的RgbImage。请记住，NV21图像以Y亮度平面一半的分辨率对V和U颜色平面进行子采样。将getRgbImage()更改为返回按颜色平面分辨率而非亮度平面分辨率采样的图像，getRgbImageReduced()就是这样做的：

```
public static RgbImage getRgbImageReduced(byte[] data, int width, int height) {
    RgbImage rgb = new RgbImage(width / 2, height / 2);
    int nvOffset = width * height;
    for (int i = 0; i < height; i += 2) {
        for (int j = 0; j < width; j += 2) {
            int nv = 0xff & data[i * width + j];
            nv += 0xff & data[i * width + j + 1];
```





nV += 0xfff & data[(i + 1) * width + j];
nV += 0xfff & data[(i + 1) * width + j + 1];
nV /= 4;
int nV = 0xfff & data[nUOffset + (i / 2) * width + j];
int nU = 0xfff & data[nUoffset + (i / 2) * width + j + 1];
rgb.getData()[(i / 2 * width / 2 + j / 2)] = AndroidColors.yuv2Color(
    nV, nU, nV);
}
}
return rgb;

内层循环首先获取将用于生成一个输出像素的四个亮度像素，并将它们在变量 nV 中求和。将 nV 除以四得到平均亮度值。然后它访问颜色平面，将 nV 和 nU 设置为颜色值。接着它调用 yuv2Color() 来计算 RGB 颜色值。在调用 yuv2Color() 之前对亮度值进行平均，代码避免了三次相对昂贵的颜色计算——换句话说，通过将图像缩减移至尽可能早的阶段，总计算量显著减少。

有了这些更改，DetectLogoFaster 运行速度合理——更新时间在一秒或更少。但是，如果还不够快，这里有一些其他技术可以减小图像大小并提高处理速度：

- **不进行平均的子采样**：在 getRgbImageReduced() 中，你会花时间对每个 2 x 2 块中的四个亮度像素进行平均。你可以简单地使用其中四个像素之一而不进行平均。这在某些情况下可能有效，但必须小心使用此技术，因为你可能会在子采样图像中引入混叠。

图 13-6 显示了在缩小图像大小时，混叠如何导致错误结果。输入图像具有对角条纹图案，条纹从左下角运行到右上角。当通过正确平均输入像素来缩小图像大小时，你会得到类似右上角的图像。对角条纹图案仍然存在。当你不平均输入像素时，你会得到类似右下角的图像。在这里，对角条纹图案已被交叉网格图案取代。原始图像内容已被完全不同的内容取代——一些条纹的运行方向相反。

在 Android 标志识别程序中，你不必担心这种效果，因为你不关心标志的内部结构，因此子采样引入的任何特征都不会影响你的程序。但是，如果你详细查看图像特征（例如识别文本），混叠将起重要作用。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_330_0.png)

- **裁剪**：你可以将图像裁剪到感兴趣区域。此技术不适用于在图像中搜索 Android 标志，因为你不知道它在哪里，但它是图像处理中的关键步骤，你可以在其中直接向用户提供如何定位相机的反馈，就像在 Android 中一样。实际上，条形码扫描程序就是这样工作的——用户知道将相机定位到条形码位于图像中央，从而避免在整个图像中搜索它。

向用户提供此反馈的一种简单方法是在相机预览图像前面添加一个半透明层（即，在 Preview 对象前面）。（请记住，你不能实际在相机预览图像上绘图。你必须在其前面添加一个层来修改它在 Android 屏幕上的显示方式。）你可以遮挡不想处理的图像部分，并勾勒感兴趣区域。

当然，如果你这样做，你只想转换感兴趣区域中的图像像素，这意味着你需要 getRgbImage() 的不同版本。

既然 DetectLogoFaster 已经足够快，请看看你可以在名为 DetectLogoBetter 的新程序中做些什么来提高其性能。

## 提高图像处理的可靠性

图像处理工程师为提高程序可靠性所做的最重要的事情是控制环境。也就是说，他们设置相机、照明以及拍摄对象，使图像尽可能少地变化。然后，一旦图像处理程序针对这种情况进行了优化，同样的优化将适用于未来的所有图像。条形码检测使用这种技术——条形码符号的设计旨在使条形码的图像处理尽可能容易。

不幸的是，使用 Android 时，你对成像环境的控制有限。任何 Android 图像处理程序都必须尽力应对以下方面的变化：

- 相机定位
- 相机设备本身
- 亮度
- 色彩平衡

你已经允许用户随意定位相机，并支持不同的相机，因此请看看处理亮度和色彩平衡的一些方法。你将在 DetectLogoFaster 的名为 detectLogoBetter 的新版本中完成此操作。

为处理亮度变化，你对灰度图像进行归一化，以便无论输入照明如何，都应用相同的阈值。这样，同一场景的暗图像和亮图像将以相同的方式被识别。你通过向代码添加直方图均衡化步骤来实现这一点，使用 GrayHistEq：

```
mSeqThreshold = new Sequence(rgb);
mSeqThreshold.add(gbr);
mSeqThreshold.add(new GrayHistEq());
mSeqThreshold.add(gbt);
```

这使你能够将阈值设置为固定值，并有相当的把握它会起作用。

你可以做的第二件事是补偿场景中光线的颜色。如在第 12 章中所见，你可以设置相机的白平衡以自动补偿不同类型的光源——白炽灯、荧光灯、日光等等。但是，一般来说，你不想让用户为选择正确的设置来使你的程序工作而感到负担——而且，并非所有 Android 相机都支持白平衡。你可以在算法上做什么？

存在许多自动白平衡技术，但一般来说，它们归结为两个步骤：

- 检查场景，通过查看图像的亮区域来猜测亮度颜色。在大多数情况下，图像中最亮的区域是白色的东西，所以如果它看起来有颜色，那一定是由于光线的颜色。
- 修改颜色值以进行补偿。

你将在 DetectLogoBetter 中尝试一种非常简单的方法来解决这个问题。首先，你在图像中找到最亮的像素。接下来，在搜索绿色像素之前，你调整颜色值。

你使用 FindBrightestPoint 来搜索最亮的像素。你通过简单地求和像素的红、绿、蓝值来计算像素亮度。然后你找到最大的和，保存该像素的颜色：

```java
int nLuminance = Integer.MIN_VALUE;
for (int i = 0; i < rgb.getHeight(); i += mSkipVert)
{
    for (int j = 0; j < rgb.getWidth(); j += mSkipHoriz)
    {
        int cColor = rgb.getData()[i * rgb.getHeight() + j];
        int nThisLuminance = RgbVal.getR(cColor) + RgbVal.getG(cColor)
                + RgbVal.getB(cColor);
        if (nThisLuminance > nLuminance)
        {
            nLuminance = nThisLuminance;
            mcBrightestColor = cColor;
        }
    }
}
```

请注意，FindBrightestPoint 并不实际测试图像中的每个像素——你在水平方向（mSkipHoriz）和垂直方向（mSkipVert）上跳过若干个像素。场景照明从一点到另一点逐渐变化，因此你可能会以这种方式找到最亮的像素——或者足够接近的像素——并且节省了大量计算。mSkipHoriz 和 mSkipVert 的典型值为 8，这意味着每 64 个像素中采样一个（略多于 1%）。统计学中的大数定律使你即使在如此小的样本下也有很大机会做出合理的猜测。

接下来，你更改 RgbAbsDiffGray 以接受一个额外的参数，你可以在创建管道后设置该参数，以便设置白平衡。新的 PipelineState 是



RgbAbsDiffGrayWb。在构建图像处理管道时，您将保留对 RgbAbsDiffGrayWb 的引用，以便在处理前设置白平衡值：

```
mRgbd = new RgbaAbsDiffGrayWb(Color.GREEN);
gbr = new GrayReduce(2, 2);
Gray8Threshold gbt = new Gray8Threshold(-96, true);
mSeqThreshold = new Sequence(mRgbd);
mSeqThreshold.add(gbr);
mSeqThreshold.add(new GrayHistEq());
mSeqThreshold.add(gbt);
```

您将输入的 RgbImage 推送到 mFxp（FindBrightestPoint 类型的对象），以获取白平衡颜色。然后在处理前通过调用 mRgbd 的 setWhiteBalance() 方法设置白平衡颜色：

```
mFxp.push(rgb);
int nBrightestColor = mFxp.getBrightestColor();
mRgbd.setWhiteBalance(nBrightestColor);
...
mSeqThreshold.push(rgb);
```

要使用白平衡颜色，您需要通过修改每个 RGB 像素的颜色来补偿照明的颜色，使其呈现出在照明为白色时应有的颜色。图 13-7 显示了一个示例。假设照明带有橙色色调，就像在白炽灯下一样。那么白平衡 RGB 颜色可能为 (255, 228, 190) 之类。在这种光线下，绿色物体（如 Android 徽标的颜色，其官方 RGB 颜色为 (164, 198, 57)）的绿色，尤其是蓝色，会变得暗淡。光线颜色对表面的影响是乘法关系。因此，Android 徽标的 RGB 颜色可能为 (168, 146, 42)，如图 13-7 所示。Android 徽标不再是绿色，而更接近橄榄棕色。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_333_0.png)

### 图 13-7：光线对 Android 徽标的影响

您在 RgbAbsDiffGrayWb 中通过撤销光线的乘法效应来补偿这一点——即除以光线本身的颜色，再乘以其应有的值（即白色）：

```
int nR = (r * Byte.MAX_VALUE) / mBrightestR;
int nG = (g * Byte.MAX_VALUE) / mBrightestG;
int nB = (b * Byte.MAX_VALUE) / mBrightestB;
```

改进 DetectLogoBetter 性能的最后一步是考虑 Android 徽标的近似形状——它近似呈矩形。您可以通过使用一个易于计算的数字来检查这一点，即周长的平方除以面积。这个无量纲数字常用于图像处理中为此目的，它是形状紧凑度的度量。一个更长、更细的区域相比其面积会有更长的周长，因此会有较高的值。

鉴于来自 GrayConnComp 的周长和像素计数度量，此实现非常直接：

```
int perimeter = mG8cc.getPerimeter(i);
int area = mG8cc.getPixelCount(i);
int compactness = perimeter * perimeter / area;
if (compactness < nBestCompactness) {
    nBestCompactness = compactness;
    nBestComponent = i;
}
```

结果会查找一个近似矩形且大小超过某个最小阈值的偏绿色块。从图像处理的角度来看，这对 Android 徽标是一个相当准确的描述。

在改进 DetectLogoBetter 性能方面，您将走到这一步。如果您想进一步改进，可以修改代码以使用 Android 徽标的实际目标颜色，而不是系统 Color.GREEN，并对白平衡做更仔细的处理，而不仅仅是将最亮像素作为亮度颜色的参考。您还可以通过查看图像中每个可疑的偏绿色块来考虑 Android 徽标的详细形状——例如，您可以返回到原始彩色图像以检查相应的全分辨率图像，并寻找您预期在 Android 徽标中发现的细节——形状轮廓、眼睛和手臂。

## 人脸检测

本章一直专注于从简单的通用操作开始编写图像处理程序。但 Android 还包含一些用于人脸检测的复杂图像处理例程，您也应该了解这些内容。

顺便提一下，请不要将人脸检测与人脸识别混淆。Android 在操作系统的 Ice Cream Sandwich 版本中通过提供 Face Unlock 程序引入了一些用于人脸识别的专有代码。您可以训练设备识别您的面部，并在看到您时解锁。这与人脸检测不同，而且就本文撰写时而言，没有用于人脸识别的公共 API——您无法训练它识别多个面部，也无法让它执行除解锁设备之外的任何操作。这些功能无疑将在未来的 Android 版本中推出。

在人脸检测中，您只是确定图像中是否存在人脸，如果存在，则在哪里。检测人脸的基本过程使用 android.media.FaceDetector 类。

要使用它，您必须先创建一个 FaceDetector 对象：

```
FaceDetector fd = new FaceDetector(nWidth, nHeight, nFaces);
```

这里 nWidth 和 nHeight 是要处理的图像的大小，nFaces 给出将要搜索的人脸数量。只要图像大小不变，您可以反复使用同一个 FaceDetector 对象。

要检测人脸，您只需调用 FaceDetector 中的 findFaces() 方法：

```
int nFaces = fd.findFaces(bmp, faces);
```

这里 bmp 是您要在其中查找人脸的 Bitmap 图像，faces 是 FaceDetector.Face 对象数组，将被设置为检测到的人脸。nFaces 设置为检测到的人脸数量。

FaceDetector.Face 对象包含关于检测到的人脸的以下有用信息：

- 检测的置信度，以浮点数值返回。任何高于 0.3 的值都被视为“良好”。
- 眼睛中点的位置。
- 眼睛之间的距离。
- 面部的方向。

请注意，不会返回面部的实际大小——您需要从眼睛之间的距离来估计。而且，面部方向以三维形式返回，按围绕 x、y 和 z 轴的角度来衡量。

## 图像处理资源

图像处理本身就是一个工程领域，第 12 章和第 13 章仅作为简要介绍，专注于在移动平台上可能最有用的技术。幸运的是，网上有许多免费资源可用：

- [OpenCV](http://tech.groups.yahoo.com/group/openCV/) 是图像处理和计算机视觉领域最著名的互联网讨论组。它包括一个活跃的邮件列表和一个庞大（超过 500 个算法）的图像处理程序库，以及用于测试的图像资源和一本名为《Learning OpenCV: Computer Vision with the OpenCV Library》的图书，介绍使用该库进行计算机视觉。OpenCV 的图像处理库是用 C++ 编写的，但对于 Android 程序员来说，它仍然是一个有用的起点。

- 网上有许多图像处理教程；例如，范德比尔特大学的 Alan Peters 提供了一个 18 部分的讲座系列，网址为 www.archive.org/details/Lectures_on_Image_Processing，卡内基梅隆大学的 Srinivas Narasimhan 和 Tai-Sing Lee 提供了他们的讲座笔记，网址为 www.cs.cmu.edu/afs/cs.cmu.edu/academic/class/15385-s06/lectures/ppts/。

- 许多图像处理期刊可在线查阅，例如 [Image Processing On Line](www.ipol.im/)。

还有许多优秀的教材介绍了图像处理领域，其中包括：

- 《数字图像处理》（第 3 版），作者：Rafael C. Gonzalez 和 Robert E. Woods。
- 《数字图像处理基础》，作者：Anil K. Jain。
- 《数字图像处理》，作者：William K. Pratt。

## 总结

本章带领您从熟悉 Android 相机和 Android 编程，到基本理解使用 Android 进行图像处理。本章介绍了图像处理管道，这是图像处理程序的基本结构方式，并描述了一些重要的图像处理算法。接下来，您了解了如何捕获和使用 Android 彩色图像。您了解了用于检测 Android 徽标的简单程序的结构，并学习了如何通过限制要处理的图像大小来提高程序的速度。然后，您了解了如何通过考虑照明和白平衡的变化来提高程序的可靠性，最终使用徽标的形状来帮助指导检测。您还了解了 Android 的人脸检测功能。最后，您获得了了解更多图像处理知识的起点，包括网上众多免费资源。

图像并非 Android 设备可以感知的唯一外部数据。设备还可以使用麦克风来感知音频数据。下一章将向您展示如何在音频录音中检测模式，就像本章向您展示如何在捕获的图像中检测模式一样。





## 使用麦克风

### 本章内容

- 记录最大振幅和原始音频数据
- 异步处理
- 实现拍手器
- 用于确定音量和频率的信号处理

许多 Android 设备也是手机，因此为用户提供麦克风。应用可以将麦克风作为传感器来录制音频，然后分析录制结果。

许多应用可能从分析音频录制中受益。例如，应用可以检测拍手声或某种声音，以帮助用户传达命令。乐器调音器和其他实用工具也是可能的。

本章描述了如何使用 `MediaRecorder` 和 `AudioRecord` API 来录制和分析音频以检测模式。它描述了一些实用类，以帮助你使用这些 API。为了演示，本章展示了如何创建几个版本的拍手器。

### 介绍 Android 拍手器

如图 14-1 所示，拍手器是一种于 1986 年发明的设备，它连接到电源插座，并根据人的拍手声打开和关闭插座。你可以在 Android 上实现类似的东西，以改进原始拍手器的功能。不过，你的应用可能会采取另一种操作，而不是激活电源插座。

表 14-1 显示了本章中拍手器的不同实现。拍手器和大声噪音拍手器的工作方式与原始拍手器类似：用户通过发出大声响来触发它们。歌唱拍手器通过仅在听到一致频率（例如用户唱歌时可能发出的频率）时触发，改进了大声噪音拍手器。通过仅响应一致频率，改进后的拍手器忽略来自狗吠、烟花爆炸和其他大声噪音等声音的不必要触发。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_339_0.png)

**图 14-1：** 拍手器插到墙上，控制电源插座的开启和关闭。

拍手器实现展示了如何使用 MediaRecorder 和 AudioRecord，并描述了用于估计信号音量和频率的信号处理技术。

## 表 14-1：拍手器的不同实现

| 名称 | 方式 | 触发条件 | 检测时机 |
| :--- | :--- | :--- | :--- |
| 拍手器 | MediaRecorder | 拍手 | 最大振幅较高 |
| 大声噪音 | AudioRecord | 拍手 | 持续的高振幅。 |
| 歌唱 | AudioRecord | 唱 "oooooo" | 一致的频率，例如人唱同一声调时可能产生的频率。不会被拍手、关门、狗吠或人说话触发。 |

## 尝试一下

你可以通过访问图书应用中的“拍手器”按钮来尝试三个拍手器。该应用使你可以尝试每个拍手器，查看日志输出，并使用一些提供的声音样本进行实验。

## 使用 MediaRecorder 分析最大振幅

在从 Android 收集音频信息的两种方式中，MediaRecorder 是最受限且最简单的，但也相当可靠。MediaRecorder 处理许多录制细节，例如获取音频数据和计算最大振幅，因此易于使用。

最大振幅对于检测音频录制中的模式非常有用。要访问它，应用调用 MediaRecorder.getMaxAmplitude()，该方法返回自上次调用以来的值。该值范围为 0 到 32767（short 类型可容纳的最大值），不代表特定单位。应用可以定期调用该方法来记录随时间变化的最大振幅值。此外，应用需要异步监控最大振幅，以便在录制的同时执行其他任务并保持对用户的响应。

你可以使用以下三个类和接口的集合来收集和分析最大振幅：

- MaxAmplitudeRecorder：执行 MediaRecorder，收集最大振幅，并将其传递给 AmplitudeClipListener。
- AmplitudeClipListener：监听新的最大振幅，并可能停止录制。
- RecordAmplitudeTask：一个 AsyncTask，异步执行 MaxAmplitudeRecorder，并在执行前后更新用户界面。

### 记录最大振幅

首先，应用需要正确的权限和硬件。然后，它可以准备 MediaRecorder 以供使用并开始录制。

要录制音频，应用需要以下权限：

```
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

可选地，应用可以使用清单 14-1 中的代码检查设备是否有麦克风。

## 清单 14-1：检查设备是否有麦克风

```
public static boolean hasMicrophone(Context context)
{
    return context.getPackageManager().hasSystemFeature(
            PackageManager.FEATURE_MICROPHONE);
}
```

在拥有正确权限和麦克风的情况下，应用可以安全地创建和准备 MediaRecorder 以供使用。创建 MediaRecorder 需要按特定顺序执行多个步骤。清单 14-2 显示了一个使用典型参数创建它的实用方法。

## 清单 14-2：创建并准备 MediaRecorder 以供使用

```
public static MediaRecorder prepareRecorder(String sdCardPath)
        throws IOException
{
    if (!isStorageReady())
    {
        throw new IOException("SD card is not available");
    }
    MediaRecorder recorder = new MediaRecorder();
    // set a custom listener that just logs any messages
    RecorderErrorLogger recorderLogger = new RecorderErrorLogger();
    recorder.setOnErrorListener(recorderLogger);
    recorder.setOnInfoListener(recorderLogger);
    recorder.setAudioSource(MediaRecorder.AudioSource.MIC);
    recorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
    Log.d(TAG, "recording to: " + sdCardPath);
    recorder.setOutputFile(sdCardPath);
    recorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);
    recorder.prepare();
    return recorder;
}
```

准备 MediaRecorder 经历以下步骤：

- 1. 检查 SD 卡是否可用。因为 MediaRecorder 需要一个文件来录制音频数据，且路径位于 SD 卡上，因此设备必须有可用的 SD 卡。如果不可用，则抛出 IOException。
- 2. 创建 MediaRecorder 对象。
- 3. 设置默认的 OnError 和 OnInfo 监听器以记录输出。
- 4. 将音频源设置为 MediaRecorder.AudioSource.MIC。
- 5. 将输出格式设置为 MediaRecorder.OutputFormat.THREE_GPP。Android 文档推荐此格式，但也可以使用其他格式。
- 6. 设置输出文件。MediaRecorder 使用此文件存储所有录制输出。即使你的应用不使用录制文件，MediaRecorder 仍然需要它来保存临时数据。
- 7. 将音频编码器设置为 MediaRecorder.AudioEncoder.AMR_NB。音频的输出格式。
- 8. 调用 prepare()。调用此方法后，录音机即可开始录制。

你可以在 http://developer.android.com/guide/appendix/media-formats.html#core 上找到有关音频格式的更多信息。

在准备 MediaRecorder 时，代码可能会生成多个异常。如果代码按错误顺序执行设置，可能会发生 IllegalStateException。除非调用代码滥用设置例程，否则此异常不应发生。如果 SD 卡不可用，也可能发生 IOException。

一旦应用获得正确初始化的 MediaRecorder，它就可以开始录制，在循环中检查最大振幅，并分析生成的振幅。你可以使用清单 14-3 中的 MaxAmplitudeRecorder 和清单 14-4 中的 AmplitudeClipListener 来实现此过程。MaxAmplitudeRecorder 具有一个包含录制循环的 startRecording()。在运行循环之前，代码会调用 getMaxAmplitude()。代码这样做是因为第一次 getMaxAmplitude() 调用返回零，而后续调用会报告自上次调用以来的值。因此，通过在循环开始前调用一次 getMaxAmplitude()，代码确保返回的第一个值是有用的。循环等待一段时间（如果外部代码在等待期间指示，则可能停止），记录 getMaxAmplitude() 值，将其传递给 AmplitudeClipListener 进行分析，如果 AmplitudeClipListener 返回 true，则停止录制。使用此过程，循环会定期收集和分析最大振幅，并在出现以下三种情况之一时结束：

- AmplitudeClipListener 返回 true。
- 外部代码调用 stopRecording()，该方法将 continueRecording 设置为 false。
- 外部代码取消 AsyncTask。

## 清单 14-3：定期记录最大振幅

```
public class MaxAmplitudeRecorder
{
    private static final String TAG = "MaxAmplitudeRecorder";

    private static final long DEFAULT_CLIP_TIME = 1000;
    private long clipTime = DEFAULT_CLIP_TIME;

    private AmplitudeClipListener cliplistener;

    private boolean continueRecording;

    private MediaRecorder recorder;

    private String tmpAudioFile;

    private AsyncTask task;

    /**
     * @param clipTime
     *            time to wait in between maxAmplitude checks
     * @param tmpAudioFile
     *            should be a file where the MediaRecorder can write
     *            temporary audio data
     * @param cliplistener
     *            called periodically to analyze the max amplitude
     * @param task
     *            stop recording if the task is canceled
     */
    public MaxAmplitudeRecorder(long clipTime, String tmpAudioFile,
            AmplitudeClipListener cliplistener, AsyncTask task)
    {
        this.clipTime = clipTime;
        this.clipListener = cliplistener;
    }
```





## 清单 14-3（续）

```
this.tmpAudioFile = tmpAudioFile;
this.task = task;
}
/**
 * start recording maximum amplitude and passing it to the
 * {@link #clipListener} <br>
 * @throws {@link IllegalStateException} if there is trouble creating
 * the recorder
 * @throws {@link IOException} if the SD card is not available
 * @throws {@link RuntimeException} if audio recording channel is occupied
 * @return true if {@link #clipListener} succeeded in detecting something
 * false if it failed or the recording stopped for some other reason
 */
public boolean startRecording() throws IOException
{
    Log.d(TAG, "recording maxAmplitude");
    recorder = AudioUtil.prepareRecorder(tmpAudioFile);
    // when an error occurs just stop recording
    recorder.setOnErrorListener(new MediaRecorder.OnErrorListener()
    {
        @Override
        public void onError(MediaRecorder mr, int what, int extra)
        {
            // Log it
            new RecorderErrorLoggerListener().onError(mr, what, extra);
            // stop recording
            stopRecording();
        }
    });
    //possible RuntimeException if Audio recording channel is occupied
    recorder.start();
    continueRecording = true;
    boolean heard = false;
    recorder.getMaxAmplitude();
    while (continueRecording)
    {
        Log.d(TAG, "waiting while recording...");
        waitClipTime();
        //in case external code stopped this while read was happening
        if ((!continueRecording) || ((task != null) && task.isCancelled()))
        {
            break;
        }
    }
    int maxAmplitude = recorder.getMaxAmplitude();
    Log.d(TAG, "current max amplitude: " + maxAmplitude);
    heard = clipListener.heard(maxAmplitude);
    if (heard)
    {
        stopRecording();
    }
    Log.d(TAG, "stopped recording max amplitude");
    done();
    return heard;
}

private void waitClipTime()
{
    try
    {
        Thread.sleep(clipTime);
    } catch (InterruptedException e)
    {
        Log.d(TAG, "interrupted");
    }
}

/**
 * stop recorder and clean up resources
 */
public void done()
{
    Log.d(TAG, "stop recording on done");
    if (recorder != null)
    {
        try
        {
            recorder.stop();
        } catch (Exception e)
        {
            Log.d(TAG, "failed to stop");
            return;
        }
        recorder.release();
    }
}

public boolean isRecording()
{
    return continueRecording;
}

public void stopRecording()
{
    continueRecording = false;
}
}
```

## 清单 14-4：监听最大振幅

```
public interface AmplitudeClipListener
{
    /**
     * return true if recording should stop
     */
    public boolean heard(int maxAmplitude);
}
```

可以使用 MaxAmplitudeRecorder 和 AmplitudeClipListener 来分析随时间变化的最大振幅。一个重要的实现细节是，MaxAmplitudeRecorder 中的录音循环应异步运行，否则应用在等待录制另一个最大振幅值期间将无响应。下一节将介绍如何使用 AsyncTask 异步运行 MaxAmplitudeRecorder。

## 异步音频录制

在录制音频时，应用很可能需要做其他事情。例如，它可能需要保持 UI 响应。要实现这一点，应用需要异步录制音频。此外，应用在录音完成后需要处理录音结果。对于这两个功能，应用可以使用诸如 RecordAmplitudeTask 之类的 AsyncTask。

清单 14-5 显示了 RecordAmplitudeTask 的代码。当外部代码调用 execute() 时，Android 会调用 doInBackground()。在该方法中，RecordAmplitudeTask 调用 MaxAmplitudeRecorder 并运行它，直到 startRecording() 方法返回。其 onPostExecute() 方法接收录音结果，并通过设置 status 和 log TextViews 的文本来更新 UI。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_345_0.png)

## 清单 14-5：执行 MaxAmplitudeRecorder，将结果传递给 AmplitudeClipListener，并在录音前后更新用户界面

```
public class RecordAmplitudeTask extends
    AsyncTask<AmplitudeClipListener, Void, Boolean>
{
    private static final String TAG = "RecordAmplitudeTask";

    private TextView status;
    private TextView log;
    private Context context;
    private String taskName;

    private static final String TEMP_AUDIO_DIR_NAME = "temp_audio";

    /**
     * time between amplitude checks
     */
    private static final int CLIP_TIME = 1000;

    public RecordAmplitudeTask(Context context, TextView status, TextView log,
        String taskName)
    {
        this.context = context;
        this.status = status;
        this.log = log;
        this.taskName = taskName;
    }

    @Override
    protected void onPreExecute() {
        // tell UI recording is starting
        status.setText(context.getResources().getString(
            R.string.audio_status_recording)
            + " for " + taskName);
        AudioTaskUtil.appendToStartOfLog(log, "*started * " + taskName);
        super.onPreExecute();
    }

    */
    /* note: only uses the first listener passed in */

    @Override
    protected Boolean doInBackground(AmplitudeClipListener... listeners) {
        if (listeners.length == 0)
            return false;

        Log.d(TAG, "recording amplitude");
        // construct recorder, using only the first listener passed in
        AmplitudeClipListener listener = listeners[0];
        String appStorageLocation =
            context.getExternalFilesDir(Environment.AUDIO_DIR_NAME).getAbsolutePath()
            + File.separator + "audio.3gp";
        MaxAmplitudeRecorder recorder =
            new MaxAmplitudeRecorder(CLIP_TIME, appStorageLocation,
                listener, this);

        //set to true if the recorder successfully detected something
        //false if it was canceled or otherwise stopped
        Boolean heard = false;
        try {
            // start recording
            heard = recorder.startRecording();
        } catch (IOException io) {
            Log.e(TAG, "failed to record", io);
            heard = false;
        } catch (IllegalStateException se) {
            Log.e(TAG, "failed to record, recorder not setup properly", se);
            heard = false;
        } catch (RuntimeException se)
        {
            Log.e(TAG, "failed to record, recorder already being used", se);
            heard = false;
        }
        return heard;
    }

    @Override
    protected void onPostExecute(Boolean result)
    {
        // update UI
        if (result)
        {
            AudioTaskUtil.appendToStartOfLog(log, "heard clap at "
            + AudioTaskUtil.getNow());
        }
        else
        {
            AudioTaskUtil.appendToStartOfLog(log, "heard no claps");
            setDoneMessage();
            super.onPostExecute(result);
        }
    }

    @Override
    protected void onCancelled()
    {
        AudioTaskUtil.appendToStartOfLog(log, "cancelled " + taskName);
        setDoneMessage();
        super.onCancelled();
    }

    private void setDoneMessage()
    {
        status.setText(context.getResources().getString(
        R.string.audio_status_stopped));
    }
}
```

现在你已了解如何录制最大振幅，下一节将展示如何分析最大振幅以实现拍手检测器。

## 实现拍手检测器

前面几节介绍了如何录制最大振幅。要使用所述代码，应用需要提供一个 AmplitudeClipListener。清单 14-6 显示了监听单次拍声的实现。heard() 方法将 maxAmplitude 值与阈值进行比较，以确定是否检测到拍声。

选择阈值取决于多个因素。较低的值会使应用非常灵敏，使用户容易触发，但也会增加误触发的可能性。较高的值会使应用不那么灵敏，但可能要求用户发出非常大的声音才能激活它。

环境也有助于确定合适的阈值。如果用户在嘈杂的地方，阈值应设置较高，以最大限度地减少误触发。另一方面，如果用户在安静的地方且无法发出太大噪音，较低的值可能是允许用户文雅地触发它的唯一方式。有经验的用户可根据自身情况调整灵敏度。根据我的经验，18000 的值（略高于最大值的 50%）是在过于敏感和使用户容易触发拍声之间取得的良好折中。

## 清单 14-6：报告最大振幅是否超过某个阈值

```
public class SingleClapDetector implements AmplitudeClipListener
{
    private static final String TAG = "SingleClapDetector";

    /**
     * required loudness to determine it is a clap
     */
    private int amplitudeThreshold;

    /**
     * requires a little of noise by the user to trigger, background noise may
     * trigger it
     */
    public static final int AMPLITUDE_DIFF_LOW = 10000;
    public static final int AMPLITUDE_DIFF_MED = 18000;

    /**
     * requires a lot of noise by the user to trigger, background noise isn't
     * likely to be this loud
     */
    public static final int AMPLITUDE_DIFF_HIGH = 25000;

    private static final int DEFAULT_AMPLITUDE_DIFF = AMPLITUDE_DIFF_MED;

    public SingleClapDetector()
    {
        this(DEFAULT_AMPLITUDE_DIFF);
    }

    public SingleClapDetector(int amplitudeThreshold)
    {
        this.amplitudeThreshold = amplitudeThreshold;
    }

    @Override
    public boolean heard(int maxAmplitude)
    {
        boolean clapDetected = false;

        if (maxAmplitude >= amplitudeThreshold)
```





## LISTING 14-6（续）

```
{
    Log.d(TAG, "heard a clap");
    clapDetected = true;
}
return clapDetected;
}
```

应用可以使用 MediaRecorder 随时间收集最大振幅值。此值非常有用且易于获取。然而，对于需要访问原始音频信号并对录制过程拥有更大控制权的更高级音频分析，应用必须使用 AudioRecord，下一节将对其进行描述。

## 分析原始音频

有时，MediaRecorder 的最大振幅值不足以完成某些任务。首先，MediaRecorder 没有直接检索原始音频数据的方法，这使得即时分析不太方便。其次，MediaRecorder 会压缩音频。如果应用分析的是最大振幅，这不是问题。然而，如果应用分析的是原始音频信号，可能会引入一些不需要的失真。因此，为了分析超出最大振幅之外的音频数据信息，应用应使用 AudioRecord 的数据，而不是 MediaRecorder。

使用 AudioRecord 可让应用收集原始、未压缩的音频字节。这些字节包含信号随时间变化的振幅采样。您可以将多种信号处理算法应用于此数据。本节展示如何实现两种拍手检测器，它们执行两种信号处理：一种用于确定音量，另一种用于估计频率。此外，本节利用多个类来帮助您使用 AudioRecord：

- AudioClipRecorder：执行 AudioRecord 以录制音频片段，并将生成的音频数据传递给 AudioClipListener。
- AudioClipListener：监听音频数据，并可能停止录制。
- RecordAudioTask：一个 AsyncTask，用于异步执行 AudioClipRecorder，并在执行前后更新用户界面。类似于 Listing 14-5 中的代码。

Listing 14-7 显示完整的 AudioClipRecorder，Listings 14-8 和 14-10 显示两种拍手检测器的 AudioClipListener 实现。

要了解这些类的工作原理，您需要了解如何设置输入参数、录制循环如何工作，以及如何分析生成的音频数据。

## 设置音频输入参数

AudioRecord 提供了应用可设置的多个参数，以实现特定效果：

- 通过设置采样率和编码来实现特定音频质量。
- 录制特定时长的音频片段。
- 避免缓冲区溢出。

## 表 14-2：AudioRecord 的输入参数

| 值 | 可能的值 | 描述 |
| :--- | :--- | :--- |
| 编码 | AudioFormat.ENCODING_PCM_16BIT 或 AudioFormat.ENCODING_PCM_8BIT | 指定每个音频数据字节的大小。16 位的范围比 8 位大。Android 文档将一个音频样本称为“帧”。 |
| 采样率 | 根据 Android 源代码，4000 到 48000 之间的任何值均有效。对于电话中使用的低质量声音，请使用 8000。对于 CD 录音质量，请使用 44100。44100 是唯一保证在所有设备上都能工作的值。 | 每秒要录制的样本数（Hz）。 |
| 缓冲区大小 | 大于 AudioRecord.getMinBufferSize() 返回的值 | 录制缓冲区中的字节数。如果缓冲区大小太小且应用读取速度不够快，则会发生缓冲区溢出，应用会丢失数据。应用通常会根据应用场景，将缓冲区设置为所需大小的 3 倍或 10 倍。此外，对于 16 位编码，每个样本占用两个字节，因此应用可能需要增加缓冲区大小以容纳足够的样本。 |
| 声道 | AudioFormat.CHANNEL_IN_MONO、AudioFormat.CHANNEL_IN_STEREO 或 AudioFormat 中其他更具体的单声道或立体声声道。 | 要录制的音频声道。单声道使用单个音频流，立体声使用两个。使用立体声会使收集的数据翻倍。除非您的音频分析需要，否则单声道对大多数用途来说已足够。 |

为了说明如何设置这些参数，请考虑如何设置它们以录制包含特定时长数据的音频片段。例如，如果您希望应用收集包含约 2 秒音频数据的音频片段，采样率为 8000Hz，编码为 AudioFormat.ENCODING_PCM_16BIT，且为单声道，则参数设置应为：

- 编码：AudioFormat.ENCODING_PCM_16BIT
- 采样率：8000
- 缓冲区大小：采样率 * 2 * 2 * 3 = 192000
- 将采样率乘以 2，因为 2 秒的样本将是 16000 个样本。
- 再乘以 2，因为每个样本大小为 2 字节，且缓冲区大小以字节为单位指定。
- 乘以 3 以提供额外缓冲区空间并避免缓冲区溢出。
- 声道：AudioFormat.CHANNEL_IN_MONO

如果应用需要尽快分析数据，可以使用最小大小的缓冲区。一些示例参数可能是：

- 编码：AudioFormat.ENCODING_PCM_16BIT
- 采样率：8000
- 缓冲区大小：AudioRecord.getMinBufferSize() * 3。使用最小缓冲区大小，但增加 3 倍以防止缓冲区溢出。
- 声道：AudioFormat.CHANNEL_IN_MONO

AudioClipRecorder 具有帮助计算录制缓冲区大小的方法。特别是，startRecordingForTime() 执行实现录制包含特定时长数据的片段所需的计算。

## 准备 AudioRecord

AudioClipRecorder 中的两个 startRecording() 方法确定录制缓冲区和读取缓冲区的大小，然后创建可供使用的 AudioRecord。这些方法执行以下步骤：

- 1. 确定最小录制缓冲区和读取缓冲区大小：
  - 使用最小值：startRecording() 将 AudioRecord.getMinBufferSize() 用作录制缓冲区大小，也用作读取缓冲区大小。
  - 计算值：startRecordingForTime() 计算创建读取缓冲区所需的样本数，以容纳所需时长的足够样本。它使用 determineCalculatedBufferSize() 调整录制缓冲区大小，使其能够容纳给定编码的足够样本，且大于最小大小。
- 2. 在 `doRecording()` 中创建 AudioRecord：
  - 检查录制缓冲区大小是否为错误值。如果是，则不继续。
  - 按比例增加录制缓冲区的大小。
  - 设置采样率、编码、声道、录制缓冲区。
- 3. 创建读取音频缓冲区：
  - 将读取缓冲区分配为 `short [readBufferSize]`。

## 录制音频

一旦 AudioClipRecorder 正确创建了可供使用的 AudioRecord，`doRecording()` 就会通过将 `continueRecording` 状态变量设置为 true 并执行 `AudioRecord.startRecording()` 来开始录制。然后它开始以下录制循环：

- 1. 读取音频数据：执行 `AudioRecord.read()`，它会阻塞，直到有足够数据填充读取缓冲区。
- 2. 可能停止录制：如果外部代码在代码阻塞期间指示应停止录制，则退出循环。外部代码可以通过调用 `stopRecording()` 或取消用于构建 `AudioClipRecorder` 的 `AsyncTask` 来指示这一点。
- 3. 检查错误：如果 `read()` 导致错误，则创建日志。
- 4. 执行处理：`AudioClipRecorder` 的 `clipListener` 根据接收到的数据进行一些处理。与此同时，`AudioRecord` 继续向录制缓冲区添加数据。如果 `clipListener` 耗时过长，`AudioRecord` 可能会填满缓冲区并记录缓冲区溢出错误，因此应尽快完成。
- 5. 可能停止录制：如果 `AudioClipListener` 返回 true，则停止循环。

## 使用 OnRecordPositionUpdateListener

作为替代方案，应用也可以使用 `OnRecordPositionUpdateListener` 来处理音频数据。要使用它，应用需指定要等待的样本数（Android 文档将其称为帧）。当 AudioRecord 录制了那么多样本时，它会调用监听器。录制循环仍必须调用 `read()`，但无需处理结果。

例如，应用可以指定 `AudioRecord` 每 8000 个样本通过调用 `setPositionNotificationPeriod(8000)` 更新一次 `OnRecordPositionUpdateListener`。如果采样率为 8000，这会导致 `AudioRecord` 大约每秒调用一次监听器。此外，应用必须确保录制缓冲区足够大，能够容纳 8000 个样本。为此，`AudioClipRecorder.startRecordingForTime()` 非常有用。





清单 14-7 包含一个 setOnPositionUpdate() 方法，演示了如何创建和设置 OnRecordPositionUpdateListener。它还包含 AudioClipRecorder 的完整源代码。

## 清单 14-7：使用 AudioRecord 录制音频

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_353_0.png)

```java
public class AudioClipRecorder
{
    private static final String TAG = "AudioClipRecorder";

    private AudioRecord recorder;
    private AudioClipListener clipListener;

    /**
     * state variable to control starting and stopping recording
     */
    private boolean continueRecording;

    public static final int RECORDER_SAMPLERATE_CD = 44100;
    public static final int RECORDER_SAMPLERATE_8000 = 8000;

    private static final int DEFAULT_BUFFER_INCREASE_FACTOR = 3;

    private AsyncTask task;

    private boolean heard;

    public AudioClipRecorder(AudioClipListener clipListener)
    {
        this.clipListener = clipListener;
        heard = false;
        task = null;
    }

    public AudioClipRecorder(AudioClipListener clipListener, AsyncTask task)
    {
        this(clipListener);
        this.task = task;
    }

    /**
     * records with some default parameters
     */
    public boolean startRecording()
    {
        return startRecording(RECORDER_SAMPLERATE_8000,
                AudioFormat.ENCODING_PCM_16BIT);
    }

    /**
     * start recording: set the parameters that correspond to a buffer that
     * contains millisecondsPerAudioClip milliseconds of samples
     */
    public boolean startRecordingForTime(int millisecondsPerAudioClip,
        int sampleRate, int encoding)
    {
        float percentOfASecond = (float) millisecondsPerAudioClip / 1000.0f;
        int numSamplesRequired = (int) ((float) sampleRate * percentOfASecond);
        int bufferSize =
            determineCalculatedBufferSize(sampleRate, encoding,
                numSamplesRequired);

        return doRecording(sampleRate, encoding, bufferSize,
            numSamplesRequired, DEFAULT_BUFFER_INCREASE_FACTOR);
    }

    /**
     * start recording: Use a minimum audio buffer and a read buffer of the same
     * size.
     *
     */
    public boolean startRecording(final int sampleRate, int encoding)
    {
        int bufferSize = determineMinimumBufferSize(sampleRate, encoding);
        return doRecording(sampleRate, encoding, bufferSize, bufferSize,
            DEFAULT_BUFFER_INCREASE_FACTOR);
    }

    private int determineMinimumBufferSize(final int sampleRate, int encoding)
    {
        int minBufferSize =
            AudioRecord.getMinBufferSize(sampleRate,
                AudioFormat.CHANNEL_IN_MONO, encoding);

        return minBufferSize;
    }

    /**
     * Calculate audio buffer size such that it holds numSamplesInBuffer and is
     * bigger than the minimum size<br>
     * @param numSamplesInBuffer
     * Make the audio buffer size big enough to hold this many
     * samples
     */
    private int determineCalculatedBufferSize(final int sampleRate,
        int encoding, int numSamplesInBuffer)
    {
        int minBufferSize = determineMinimumBufferSize(sampleRate, encoding);

        int bufferSize;
        // each sample takes two bytes, need a bigger buffer
        if (encoding == AudioFormat.ENCODING_PCM_16BIT)
            bufferSize = numSamplesInBuffer * 2;
        else
        {
            bufferSize = numSamplesInBuffer;
        }

        if (bufferSize < minBufferSize)
        {
            Log.w(TAG, "Increasing buffer to hold enough samples "
                + minBufferSize + " was: " + bufferSize);
            bufferSize = minBufferSize;
        }

        return bufferSize;
    }

    /**
     * Records audio until stopped the {@link #task} is canceled,
     * {@link #continueRecording} is false, or {@link #clipListener} returns
     * true <br>
     * records audio to a short [readBufferSize] and passes it to
     * {@link #clipListener} <br>
     * uses an audio buffer of size bufferSize * bufferIncreaseFactor
     *
     * @param recordingBufferSize
     * minimum audio buffer size
     * @param readBufferSize
     * reads a buffer of this size
     * @param bufferIncreaseFactor
     * to increase recording buffer size beyond the minimum needed
     */
    private boolean doRecording(final int sampleRate, int encoding,
        int recordingBufferSize, int readBufferSize,
        int bufferIncreaseFactor)
    {
        if (recordingBufferSize == AudioRecord.ERROR_BAD_VALUE)
        {
            Log.e(TAG, "Bad encoding value, see logcat:");
            return false;
        }
        else if (recordingBufferSize == AudioRecord.ERROR)
        {
            Log.e(TAG, "Error creating buffer size");
            return false;
        }

        // give it extra space to prevent overflow
        int recordingBufferSize =
            recordingBufferSize * bufferIncreaseFactor;

        recorder =
            new AudioRecord(AudioSource.MIC, sampleRate,
                AudioFormat.CHANNEL_IN_MONO, encoding,
                recordingBufferSize);

        final short[] readBuffer = new short[readBufferSize];

        continueRecording = true;
        Log.d(TAG, "start recording, recording bufferSize: "
                + "increasedRecordingBufferSize: "
                + " read buffer size: " + readBufferSize);

        //Note: possible IllegalStateException
        //if audio recording is already started or otherwise not available
        //AudioRecord.getState() will be AudioRecord.STATE_UNINITIALIZED
        recorder.startRecording();

        while (continueRecording)
        {
            int bufferResult = recorder.read(readBuffer, 0, readBufferSize);
            //in case external code stopped this while read was happening
            if (((!continueRecording) || ((task == null) && task.isCancelled())))
            {
                break;
            }

            // check for error conditions
            // if (bufferResult == AudioRecord.ERROR_INVALID_OPERATION)
            {
                Log.e(TAG, "error reading: ERROR_INVALID_OPERATION");
            }
            else if (bufferResult == AudioRecord.ERROR_BAD_VALUE)
            {
                Log.e(TAG, "error reading: ERROR_BAD_VALUE");
            }
            else // no errors, do processing
            {
                heard = clipListener.heard(readBuffer, sampleRate);

                if (heard)
                {
                    stopRecording();
                }
            }
        }
        return heard;
    }

    public boolean isRecording()
    {
        return continueRecording;
    }

    public void stopRecording()
    {
        continueRecording = false;
    }

    /***
     * need to call this when completely done with recording
     */
    public void done()
    {
        Log.d(TAG, "shut down recorder");
        if (recorder != null)
        {
            recorder.stop();
            recorder.release();
            recorder = null;
        }
    }

    /***
     * @param audioData
     * will be filled when reading the audio data
     */
    private void setOnPositionUpdateData(final short[] audioData,
        final int sampleRate, int numSamplesInBuffer)
    {
        OnRecordPositionUpdateListener positionUpdater =
            new OnRecordPositionUpdateListener()
            {
                @Override
                public void onPeriodicNotification(AudioRecord recorder)
                {
                    // no need to read the audioData again since it was just
                    // read
                    heard = clipListener.heard(audioData, sampleRate);
                    if (heard)
                    {
                        Log.d(TAG, "heard audio");
                        stopRecording();
                    }
                }

                @Override
                public void onMarkerReached(AudioRecord recorder)
                {
                    Log.d(TAG, "marker reached");
                }
            };

        // get notified after so many samples collected
        recorder.setPositionNotificationPeriod(numSamplesInBuffer);
        recorder.setRecordPositionUpdateListener(positionUpdater);
    }
}
```

现在你已经知道如何录制原始音频数据了，接下来的两个部分将展示如何分析数据以实现不同版本的拍手器。

## 使用大声噪声检测

实现拍手器的一种方法是判断应用是否听到了大声噪声。LoudNoiseDetector 是实现所需处理的 AudioClipRecorder。清单 14-8 显示了其实现。

具体来说，LoudNoiseDetector 执行两项任务：

- 计算当前音量：LoudNoiseDetector 计算录制信号的均方根。均方根计算一个“二次平均”值。与查找最大值相比，使用均方根的优势在于均方根会考虑所有数据点。这使得计算对单次或短暂的高振幅时间段具有鲁棒性，并允许只有有意义的高振幅信号产生影响。

- 判断录制的声音是否足够大：LoudNoiseDetector 将当前音量与固定阈值（例如 2000）进行比较。音量可能在 0 到 32767 之间。然而，由于录制中的所有值都被考虑在内，要达到最大范围要困难得多。因此，根据我的经验，2000 这个值似乎效果不错。

## 清单 14-8：确定音频数据是否包含大声噪声

```java
public class LoudNoiseDetector implements AudioClipListener
{
    private static final String TAG = "LoudNoiseDetector";
    private static double volumeThreshold;
    public static final int DEFAULT_LOUDNESS_THRESHOLD = 2000;
    public LoudNoiseDetector()
    {
        volumeThreshold = DEFAULT_LOUDNESS_THRESHOLD;
    }
    public LoudNoiseDetector(double volumeThreshold)
    {
        this.volumeThreshold = volumeThreshold;
    }
```





## 清单14-8（续）

```
@Override
public boolean heard(short[] data, int sampleRate)
{
    boolean heard = false;

    // use rms to take the entire audio signal into account
    // and detect any one single high amplitude
    double currentVolume = rootMeanSquared(data);

    if (currentVolume > volumeThreshold)
    {
        Log.d(TAG, "heard");
        heard = true;
    }

    return heard;
}

private double rootMeanSquared(short[] nums)
{
    double ms = 0;
    for (int i = 0; i < nums.length; i++)
    {
        ms += nums[i] * nums[i];
    }

    ms /= nums.length;
    return Math.sqrt(ms);
}
}
```

本节介绍的大声噪音拍手器比前面介绍的拍手器稍微更强健，因为它使用整个录制信号来确定音量。尽管如此，它仍然使用音量来检测拍手声，任何这样做的方法都可能导致来自多余噪音的意外触发。下一节描述了一种更复杂的信号处理算法，使拍手器更强健。

## 使用一致频率检测

除拍手声以外的声音可能会意外触发原始拍手器。例如，狗叫或烟花爆炸可能会意外激活它，这可能导致灯在半夜亮起。本节描述了ConsistentFrequencyDetector，它是一个AudioClipListener。ConsistentFrequencyDetector实现了一种方法，该方法创建一个拍手器，只有在听到有意声音时才触发，且在听到其他大声噪音时不容易触发。

与其检测大声噪音，不如说ConsistentFrequencyDetector检测一段具有一致频率的时间。通过这样做，ConsistentFrequencyDetector忽略说话声和大声噪音，只有在听到一个人可以通过歌唱轻松创造的持续音调时才触发。

要实现这种方法，ConsistentFrequencyDetector分析音频以估计频率，并记录先前频率的历史，以便它可以检测是否听到一致的频率。

## 估计频率

分析频率的一种简单方法是零交叉方法。清单14-9显示了使用此方法计算频率的代码。存在更准确的算法，例如自相关和快速傅里叶变换，但是ConsistentFrequencyDetector使用零交叉方法，因为它不需要精确频率且该方法简单易实现。

零交叉方法计算音频信号从正到负或从负到正交叉的次数。两个零交叉表示信号中的一个周期。因此，Hz频率是每秒发生的零交叉对数。

计算零交叉的算法如下：

- 1. 计算零交叉次数。
- 2. 确定样本表示的数据秒数。
- 3. 确定周期数。
- 4. 将周期数除以数据秒数来计算频率。

例如，如果样本大小为8000且有16000个样本，则录制的秒数为2。如果数据中的交叉次数为2204，则周期数为1102，检测到的频率为551。

## 清单14-9：使用零交叉方法估计频率

```
public class ZeroCrossing
{
    public static int calculate(int sampleRate, short [] audioData)
    {
        int numSamples = audioData.length;
        int numCrossing = 0;
        for (int p = 0; p < numSamples-1; p++)
        {
            if ((audioData[p] > 0 && audioData[p + 1] <= 0) ||
                (audioData[p] < 0 && audioData[p + 1] >= 0))
            {
                numCrossing++;
            }
        }

        float numSecondsRecorded = (float)numSamples/(float)sampleRate;
        float numCycles = numCrossing/2;
        float frequency = numCycles/numSecondsRecorded;

        return (int)frequency;
    }
}
```

零交叉方法适用于噪声很小的声波。为了强调这一点，请考虑图14-2中的声波。它显示了由音调生成器生成并在Android设备上录制的440Hz正弦波。由于声音是由音调生成器创建的，因此它噪声很小。

可以通过一些附加信息准确确定该信号的频率。首先，通过查看图14-2，您可以看到信号大约每100个样本重复一次。其次，该应用以44100Hz的速率采样。有了这些信息，您可以确定100个数据点表示0.0023秒。然后，要确定信号在1秒内重复多少次，请计算1/0.0023。结果等于435Hz，接近录制的440Hz频率。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_361_0.png)

图14-2：在Android手机上录制的440Hz正弦波音调

真实音频信号很少像音调生成器生成的那样纯净。图14-3显示了一个人唱440Hz音调的音频数据。即使此人唱的音调与音调生成器相同，信号也复杂得多，变化也不那么规律。它的零交叉次数太多，零交叉方法无法确定精确频率。

然而，当一个人唱同一个音调时，零交叉方法得到的频率值保持在同一个很小的范围内。当一个人说话时，频率变化很大。当发生大声噪音时，频率只会短暂变化。因此，尽管零交叉方法无法产生精确的频率测量值，但它仍然可以确定声音是否为歌唱，而这正是您实现歌唱拍手器所需要的。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_362_0.png)

图14-3：在Android手机上录制的一个人唱440Hz音调的音频

## 实现歌唱拍手器

如前一节所述，零交叉方法是您实现歌唱拍手器所需的音频处理技术，但要创建一个在用户唱出大声且一致的音调时触发的拍手器，还需要几个其他步骤。清单14-10显示了ConsistentFrequencyDetector类对歌唱拍手器的实现。ConsistentFrequencyDetector执行以下几个步骤：

- 保留先前频率的历史记录。
- 使用零交叉方法计算给定音频录制的频率。
- 当历史记录中包含在范围阈值（例如100）内的频率时进行检测。
- 忽略任何静音录制，因为静音本身也可能具有一致频率。静音是指均方根值低于阈值（例如2000）的任何录制。

除了ConsistentFrequencyDetector中的代码外，应用程序配置AudioClipRecorder以录制特定时长的音频也很有用。通过这样做，应用程序可以定义在触发前必须听到一致频率的时长。

要以这种方式设置AudioClipRecorder，AudioClipRecorder具有一个startRecordingForTime()方法。使用millisecondsPerAudioClip等于1000调用它，可设置AudioRecord，使其在AudioClipRecorder每次调用时向ConsistentFrequencyDetector传递大约1秒的数据。

如果ConsistentFrequencyDetector的历史记录大小为3，则意味着用户必须唱3秒钟的音调才能触发拍手器。

## 清单14-10：分析音频数据以检测一致频率

```
public class ConsistentFrequencyDetector implements AudioClipListener
{
	private static final String TAG = "ConsistentFrequencyDetector";

	private LinkedList<Integer> frequencyHistory;

	private int rangeThreshold;
	private int silenceThreshold;

	public static final int DEFAULT_SILENCE_THRESHOLD = 2000;

	public ConsistentFrequencyDetector(int historySize, int rangeThreshold,
		int silenceThreshold)
	{
		frequencyHistory = new LinkedList<Integer>();
		// pre-fill so modification is easy
		for (int i = 0; i < historySize; i++)
		{
			frequencyHistory.add(Integer.MAX_VALUE);
		}
		this.rangeThreshold = rangeThreshold;
		this.silenceThreshold = silenceThreshold;
	}

	@Override
	public boolean heard(short[] audioData, int sampleRate)
	{
		int frequency = ZeroCrossing.calculate(sampleRate, audioData);
		frequencyHistory.addFirst(frequency);
		// since history is always full, just remove the last
		frequencyHistory.removeLast();
		int range = calculateRange();

		boolean heard = false;
		if (range < rangeThreshold)
		{
			// only trigger it isn't silence
			if (AudioUtil.rootMeanSquared(audioData) > silenceThreshold)
			{
				Log.d(TAG, "heard");
				heard = true;
			}
		}
		else
		{
			Log.d(TAG, "not loud enough");
		}
	}
}
```





```
return heard;
}

private int calculateRange()
{
    int min = Integer.MAX_VALUE;
    int max = Integer.MIN_VALUE;
    for (Integer val : frequencyHistory)
    {
        if (val >= max)
        {
            max = val;
        }

        if (val < min)
        {
            min = val;
        }
    }

    return max - min;
}
}
```

代码片段 ConsistentFrequencyDetector.java

本节展示了如何使用 AudioRecord 录制原始音频数据，以及可用于创建拍手器改进版本的一些信号处理算法。讨论的算法只是你可用于分析录制音频的众多算法中的一部分。了解 AudioRecord 的工作原理后，你可以复用本章讨论的录音代码来收集实现其他信号处理算法并检测录制音频中其他特征所需的音频数据。

## 摘要

本章描述了如何将麦克风用作音频传感器。它展示了如何使用 MediaRecorder 和 AudioRecord 录制音频，并介绍了一些实用类。使用 MediaRecorder，应用可以分析一段时间内录制音频的最大振幅。使用 AudioRecord，应用可以分析原始音频数据并对其进行信号处理。

本章包含一个音频处理的潜在应用：拍手器。它介绍了三种不同的实现：一种使用 MediaRecorder 检测高最大振幅，一种使用 AudioRecord 检测持续的高振幅，还有一种使用 AudioRecord 检测稳定的歌唱音调。这些示例突出了如何使用 API、实用类和一些简单的信号处理技术。

使用麦克风结束了本部分关于如何使用 NFC 扫描仪、相机和麦克风感知增强对象和非增强对象的讨论。借助合适的算法和 API 使用技术，Android 设备可以轻松检测本应被检测的对象，例如 NFC 标签和条形码。此外，Android 设备功能强大，足以识别一些视觉和音频模式，例如 Android 徽标图像或歌唱音调，而无需在现实世界的对象中添加线索来增强它们。能够检测这些事物是 Android 的一项强大功能！

本书的下一部分也是最后一部分，将探讨语音识别。就像本部分描述的传感器一样，语音识别增强了应用的感知能力。它允许应用从音频录音中识别特定类型的信息：口语单词。

# 第四部分

# 对 Android 说话

- 第 15 章：设计语音启用型应用
- 第 16 章：使用语音识别和文本转语音 API
- 第 17 章：匹配所说内容
- 第 18 章：执行语音操作
- 第 19 章：实现语音激活

## 设计语音启用型应用

### 本章内容

- 了解 Android 的语音功能
- 介绍用户界面屏幕流程
- 设计语音用户界面
- 征求用户反馈

人们喜欢使用语音来控制手机，原因有很多。一个原因是，他们有时更喜欢口述，而不是笨拙地在小键盘上输入文本。另一个原因是，他们需要在外出时访问自己的设备。例如，当他们可以开车的同时仍然给朋友撰写消息时，他们会很高兴。

这些理由可能看似是个例，但下载量证明了一切。一些使用语音的应用很受欢迎。例如，Google Voice Actions 是一款允许用户通过单个语音提示执行各种任务的应用。它拥有超过一百万次下载。

然而，下载量并非轻而易举就能获得。允许用户与设备对话在设计和实现上都具有挑战性。Android 支持带有语音识别和文本转语音（TTS）API 的语音输入和输出。有效使用 API 只是任务的一部分。另一部分是设计和实现带有所有支持组件的完整语音用户界面（VUI）。

VUI 是一种利用用户语音作为输入、使用预录制或合成语音作为输出，或两者兼有的用户界面。VUI 由一组语音操作组成，每个语音操作允许用户执行某项任务。

设计良好且实现得当的 VUI 可以最大限度地降低语音识别错误的可能性，拥有直观的命令，并使用户即使在发生错误时也能优雅地控制设备。设计不良的 VUI 包含晦涩、难以记忆和难以识别的命令，会导致大量错误。

设计 VUI 的最终目标是防止用户感到沮丧，并帮助他们成为专家用户。本章将向你展示如何做到这一点。

Android 提供 API 和用户界面组件，为你构建 VUI 所需的构建块。你的设计任务是将它们组装成一个帮助用户完成特定任务的 VUI。首先，你必须决定包含哪些类型的语音操作。你可以决定创建单向命令，或者根据任务的复杂程度，在应用和用户之间创建更复杂的来回对话。选择语音操作后，你的下一项任务是设计口语对话。这包括决定用户可以说什么以及设备如何响应。你的设计应考虑人类和机器如何处理语言。对于人类，设计应注意提供合适的口头提示；对于机器，设计应确保应用能轻松理解人类所说的话。最后，你可以使用各种技术测试你的设计，这些技术可帮助你根据用户的反应来改进 VUI。总体而言，你可以使用本章中的建议来设计一个经过测试、设计良好的 VUI，并使用第 17–19 章中的技术来实现它。

### 了解你的工具

Android 内置了语音识别和 TTS API。语音识别 API 允许设备收集用户音频并将其转换为文本。TTS 允许设备进行反向转换，将文本转换为音频。大多数设备都支持语音识别和 TTS。功能有限的设备（如 Nook）或没有互联网连接的设备不支持其中一项或两项。此外，必要的语言数据并非在所有设备上都预安装，有些设备可能需要配置。尽管如此，开发者可以假设大多数设备支持这些 API。要在不支持的设备上使语音识别和 TTS 工作，开发者必须使用第三方提供商，例如 iSpeech (www.ispeech.org) 或 Nuance (www.nuance.com/for-partners/by-solution/mobile-developer-program/index.htm)。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_369_0.png)

图 15-1：收集语音时显示给用户的语音输入对话框

以下是语音识别功能列表：

- 它利用远程服务器处理设备录制的音频。这会在识别过程中产生少量延迟，并需要互联网访问才能运行。
- Android 的语音输入对话框（如图 15-1 所示）是收集语音的标准界面，但可以自定义语音收集过程。
- Android 将识别结果打包为一个 List<String>，包含潜在的语音转文本转换，每个转换都附带置信度分数。第 17 章描述了如何解释这些转换。

以下是 TTS 功能列表：

- 支持有限的一组语言。
- 每种语言只有一种声音。
- 在设备上运行，无需互联网连接。
- 有时会误读单词，但无法更改发音。例如，目前它读“environment”时重读单词中的“ron”部分。幸运的是，有时 Android 的新版本包含对 TTS 功能的更新，可改进发音。

### 尝试一下

尝试“说出神奇词语”按钮。点击“说话”按钮，尝试说出神奇词语“tree”。

“说出神奇词语”向你展示了语音识别和 TTS 如何协同工作以创建一个简单的应用。它还突出了语音识别的一个局限性：有时不准确。

在“说出神奇词语”屏幕中，用户必须说出神奇词语“tree”。图 15-2 左侧显示一次成功的尝试，右侧显示一次失败的尝试。如果应用无法识别该词，它会报告它认为用户说了什么。在图 15-2 的失败尝试中，应用认为用户说了“three”。神奇词语屏幕总能听懂你吗？

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_370_0.png)

图 15-2：“说出神奇词语”屏幕让用户说出“tree”。

总结来说，Android 设备可以理解用户说的话并做出回应。大多数设备都具备这些功能。第 16 章描述了使用 API 的机制。本章其余部分描述了如何在考虑这些功能的前提下设计 VUI。





## 用户界面屏幕流程

Android提供语音识别和TTS，但应用需要其他用户界面元素来实现完整的VUI。VUI可以有一个或多个语音动作。每个语音动作需要一个或多个轮次来完成任务。一个轮次由用户动作或语句，随后是系统动作和/或语句组成。图15-3显示了用户在Android设备上完成一个轮次时看到的屏幕。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_371_0.png)

图15-3：完成一次用户语句和应用响应的屏幕序列。

在轮次期间，用户激活语音、说话、等待，然后听到并看到响应。并非所有轮次都有这些步骤。（例如，有些只有语音输出）。

图15-3，屏幕1，激活：应用提供了一种方式让用户激活语音识别。在此示例中，它是一个按钮，但还有其他选项可用，当用户希望无需查看屏幕或无需使用双手操作设备时可能有效。

图15-3，屏幕2，提示：用户点击按钮后，应用通过显示“说出魔法单词”对话框来指示它正在等待语音输入。然后用户说话。该对话框是Android的默认语音识别对话框，用户应该觉得很熟悉。对话框中有可自定义的文本，应用可以将其作为提示来提醒用户可以说什么。您的设计应包含提示的词语以及用户在看到对话框时可以说的词语。

图15-3，屏幕3，处理：语音API在用户等待时控制音频转文本。为此，API记录音频，将其发送到Google服务器，并返回一系列可能的文本识别结果。应用处理这些可能的识别结果以确定用户实际说了哪一个。

图15-3，屏幕4，采取行动：应用决定响应时应该做什么。对于图15-3中的应用，应用显示“正确！你说的魔法单词是：tree”并使用TTS朗读。您的设计部分涉及构建这些响应。

如您所见，用户经历一个四步过程来完成一个轮次。您的语音动作可能有一个或多个这样的轮次。下一节描述了决定时应考虑的一些因素。

### 语音动作类型

使用语音识别和TTS，开发者可以在其应用中为VUI构建各种类型的语音动作。表15-1列出了四种类型。Reader动作大声朗读文本，Listener动作仅记录用户说的话。Command是单轮次动作，多轮次Command可以持续多个轮次。应用可能包含这些语音动作的混合。

### 表15-1：不同复杂程度的语音动作类型

| 动作类型 | TTS | 语音 | 无状态 | 描述 | 示例任务类型和命令词 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reader | 是 | 否 | 是 | 大声朗读文本。 | 电子邮件阅读器，GPS导航器 |
| Listener | 否 | 是 | 是 | 将用户说的所有内容转录为文本。 | 电子邮件撰写器 |
| Command | 可能 | 是 | 是 | 用户通过语音使用单轮次向应用发出命令。如果命令失败，用户必须重试。应用可能会用文本回复，但不会提出后续问题。 | 食谱阅读器：“下一步” 电子邮件阅读器：“阅读第一封” |
| Multi-turn Command | 是 | 是 | 否 | 用户向应用发出语音命令，应用可能会回复额外的信息请求。因为用户和应用之间的对话可能有多个轮次，应用必须维护状态。 | 待办事项列表管理 “用户：添加面包” “应用：哪个列表？” “用户：杂货” |

Reader、Listener、Command和Multi-turn Command动作之间的主要权衡是自然性和能力与准确性之间的权衡。用户可以用来完成目标的单词和短语越多，动作就越自然。动作完成的事情越多，动作就越强大。动作越准确，应用就越容易理解用户。当应用限制语音输入的词汇和复杂性时，它会以牺牲自然性和能力为代价变得更准确。

四种动作类型涵盖了这种权衡的各种程度。Reader动作始终准确，因为用户使用传统输入方法。Listener不太准确，因为语音识别可能无法理解用户并转录错误文本。但是，Listener在执行转录用户所说所有内容的正确功能方面始终准确。Command动作不太准确，因为，与Listener动作一样，语音识别可能无法理解口语输入。但是，如果用户没有说出正确的命令词，Command动作也可能导致应用执行错误任务或彻底失败。尽管存在失败的可能性，口语单词比点击按钮更自然，语音动作可能只需几个词就能完成很多事情。Multi-turn Command动作甚至不那么准确，因为完成任务可能需要用户和应用之间多个轮次。轮次越多，识别错误和任务失败的可能性就越高。但是，Multi-turn Command动作可以支持需要多个输入才能完全完成的复杂任务。此外，在某些情况下，Multi-turn Command动作可能更高效，因为它们可以在需要时提出后续问题。使用Command将要求用户重试，而不记得之前的尝试。

除此之外，还有开放式对话系统。此类系统旨在完全自然，因此可以接受领域内任何惯常的语音输入。它们功能强大，因为它们旨在允许用户使用各种语言完成复杂任务。例如，航空公司调度系统可能会先问：“我可以如何帮助您？”之后，用户可以按任何他们喜欢的顺序指定旅行的各种限制和愿望。用户使用的语言与对人类交谈时相同。系统理解所有用户语句并跟踪用户已指定的旅行部分。如果存在任何缺口，系统会向用户查询更多信息。由此产生的对话可能采用许多不同的路径，包含各种词汇，并且可能很长。因此，设计过程比这里描述的更复杂。

> 有关开放式对话系统设计的更多信息，请参阅Randy Harris的书《语音交互设计》。

仅使用Reader、Listener、Command和Multi-turn Command动作，就可以构建许多有用的应用。

## 语音用户界面（VUI）设计

开发自然且强大的语音界面需要经过深思熟虑并经过测试的设计。本节重点介绍您需要设计VUI的设计技术。使用这些技术后，您的设计将包括一组在真实用户上进行过测试的语音动作。您仅剩下的任务就是实现该设计，以便Android的语音识别准确。

应用使用户能够传统上使用图形用户界面（GUI）执行各种任务，GUI允许他们点击并查看屏幕。添加VUI可能会增强或替换其中任何任务。在VUI中，用户正在说话、聆听，并且可能没有在看屏幕。

这两种交互方法适用于不同的任务，应使用不同的技术进行设计。本节探讨哪些方法最适合VUI，并将其与更适合GUI的一些方法进行对比。首先，它检查是否应该首先添加语音动作。

### 确定适合语音动作的任务

在确定任务是否适合语音动作时，您有几个需要考虑的因素。决定部分取决于语音输入和输出的属性。

使用语音输入会给用户带来几个可能乏味的任务。激活语音识别、说话和等待响应的过程需要额外的时间。语音识别也可能失败并要求用户重试。但是，在某些场景中，语音输入的好处超过了使用它的负担。

语音输出是短暂的且容易被遗忘。如果没有显示屏，用户必须记住应用说的一切。因此，用户可能会忘记应用片刻前说过的话。

鉴于这些属性，本节包含一些关于哪些任务适合语音动作的建议。有关更多建议，请参见 http://java.sun.com/products/java-media/speech/forDevelopers/jsapi-guide/UserInterface.html。首先，如果您的应用解决了以下两个问题之一，则应考虑语音动作：

- 没有其他方法来收集输入或查看输出：当用户的手或眼睛忙碌时，安全使用应用的唯一方式可能是语音输入和输出。当用户执行驾驶、烹饪或作战等某些活动时，可能会出现这些情况。

- 与使用GUI相比，用户获得了巨大的生产力提升：语音动作非常强大，可以让用户通过单次语音输入完成大量工作。如果语音动作不提供这样的好处，用户将更喜欢使用可靠且更快的GUI替代方案。例如，强大的语音动作可能允许用户说一句话，而不是从五个不同的选择框中选择项目，或者说一个词来选择动作，而不是向下滚动一个长达100项的列表。

如果您的应用有一个满足上述问题之一的任务，则VUI可能合适。但是，您的应用任务可能有其他要求，使得VUI不可行。因此，您应考虑以下几点：

- 仅在用户能容忍偶尔错误时才使用语音输入：任何语音输入都可能导致偶尔错误。对于某些任务，例如阅读电子邮件，错误是可以接受的。如果读取电子邮件命令偶尔失败，用户可以重试而不会过于沮丧。对于其他任务，例如紧急救援应用，错误是不可接受的。在时间紧迫的紧急救援应用中，即使延迟一秒钟也可能危及生命。

- 仅在传达少量信息时使用语音输出：保持语音输出简短，不要用它来传达大量信息。语音输出不擅长传达大量信息，因为用户容易忘记。例如，要对数据表做出某些结论，用户需要分析它。要传达数据表，VUI需要说出每个数据项。当应用说出最后一个数据项时，用户可能已经全部忘记，无法真正进行任何分析。相比之下，用户一次性思考GUI中空间组织的数据没有任何问题。





考虑环境：语音输入和输出可能不适合该环境。应用的预期环境可能导致语音输入或输出功能不佳。特别是，嘈杂的环境可能会出现问题。它可能不允许用户听到语音输出。嘈杂的环境还可能导致语音输入失败，因为任何多余的声音都可能进入语音录音。安静的环境也可能是个问题，因为它们不利于聆听或大声说话。

## 设计应用和用户将说的话

在决定哪些任务需要语音操作后，您还必须决定用户和应用将说什么。这里描述的技术为您提供了一些关于如何设计命令和对话的想法。

## 限制语音输入以提高准确性

应用无法轻松理解不受限制的语音。人类的语言高度多变，且包含大量词汇。尽管这种广泛性使语言极具表现力，但也使应用难以理解，因此无法充分利用人类的沟通能力。即使使用最好的自然语言处理技术，应用也无法理解不受限制的语言。

开发者在设计 VUI 时应考虑允许的语音输入的复杂性。限制语音输入会以牺牲表现力为代价提高识别准确性。例如，表示肯定回复的方式有很多——yes、right、OK、sure、fine、sure thing、you got it 等等——但如果将应用限制为只说“yes”，应用会更容易识别。然而，结果是，用户必须学会只说“yes”，而不能说其他词。

## 培训用户了解他们可以说什么

在 VUI 中，用户不知道自己可以说什么，也不知道应用能理解什么。当应用将语音输入限制为几个命令词时，这一点尤其明显。有些用户期望应用能理解他们说的任何话，而另一些用户则会被语音提示弄得不知所措。这些问题在 GUI 中不存在，GUI 具有按钮和菜单等可视元素，使用户能够轻松发现自己可以做什么。

因此，VUI 必须培训用户了解其能够和不能够理解的边界，尤其是当应用是免提和免屏幕时。现有应用通过多种方式实现这一目标。

一种方法是设置不同类型的帮助屏幕，显示命令是什么或用户可以说什么。图 15-4 展示了三个不同语音应用的示例：Google Voice Search、Vlingo 和 Edwin。每个应用都有不同的帮助屏幕。Google Voice Search 一次向用户显示一个命令，并以粗体突出显示命令词。Vlingo 提供一个列表并将命令词以蓝色突出显示，Edwin 提供示例短语。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_376_0.png)

图 15-4：Google Voice Search、Vlingo 和 Edwin 的三个帮助屏幕展示了向用户解释他们可以说什么的不同方式。

培训用户的另一种方法是在语音中包含建议。例如，Nuance 的 Voice Commands 应用会引导用户完成一系列简短命令，然后在命令完成后教用户快捷方式。例如，用户可以说“check”，然后说“missed calls”来听取任何未接来电。听取一些结果后，应用会说：“下次只需说 check missed calls。”

另一种培训方式涉及鼓励用户使用某些词或以某种方式说话。这被称为“隐蔽培训”，其工作原理如下。假设您有一个允许用户“check”或“uncheck”复选框的 VUI，但您更希望他们说“mark”和“clear”，因为这些词更容易被识别。为了实现这一点，应用仍然识别“uncheck”。但是，当应用响应时，它会在响应中包含“clear”，例如说：“cleared item 1。”听到几次“cleared”后，用户可能会开始使用“clear”而不是“uncheck”，这是可取的，因为应用识别“clear”的次数会比识别“uncheck”多。

除了培训之外，应用还可以使用提示来让用户知道他们可以说什么。

## 提示用户，让他们知道该说什么

提示是向用户说出或显示的文本。存在几种不同类型的提示：

- 显式提示：如果可能的输入受到高度限制，应用可以直接告诉用户可以说什么，并且只接受这些输入。例如，提示“Say yes or no”只接受“yes”或“no”。

- 隐式提示：提示可以使用语言惯例来暗示用户在回复时应该说什么。例如，像“Would you like e-mail or voicemail？”这样的提示会鼓励用户以“e-mail”或“voicemail”作为回复。

- 渐进式提示：有时用户不需要提示来确定自己可以说什么。过多的提示会使 VUI 使用起来枯燥且重复。为了避免这种情况，应用可以使用渐进式提示。例如，如果应用需要向用户提出一系列问题，那么生成的对话很容易变得重复。在渐进式提示中，随着对话的进展，应用会删除重复的部分，而用户仍然知道该说什么。例如，如果应用正在提示输入地址，可能会是这样：

```
App: Please say your street.
User: 1 Main St.
App: Please say your state.
User: Massachusetts
App: Please say your zip code.
User: 01808
```

对话中不断说“Please say your X”，第二次和第三次时这是不必要的。以下渐进式提示同样有效且更短：

```
App: Please say your street.
User: 1 Main St.
App: Your state?
User: Massachusetts
App: Zip code?
User: 01808
```

一旦用户学会了可以说什么，他们就必须学会信任应用能做出正确的回应。下一节将描述如何通过正确确认操作和处理错误来建立这种信任。

## 确认成功并帮助用户从错误中恢复

说出语音命令有风险，因为它可能因多种原因而失败。VUI 中可能出现的错误在 GUI 中几乎从不发生。在 GUI 中，如果用户想要点击按钮，他们几乎总能成功。例如，在典型的 GUI 对话框中，当您试图点击 Cancel 按钮时，意外点击 OK 按钮的情况相对较少。然而，在 VUI 中，单个对话框中可能的选择数量可能很大。考虑到这一点以及识别准确性的不确定性，意外选择错误按钮的情况可能要常见得多。

此外，在 GUI 中，当某个操作失败或成功后，屏幕可以直观地显示操作结果。在免屏幕 VUI 中，用户需要另一种方式来确定其命令是否成功。

出于这两个原因，您需要提供一种方式，让用户能够从自己或应用犯下的任何错误中恢复。同时，您不想用太多确认来压倒用户，这可能会很麻烦。您还需要允许用户确认其语音命令是否成功。以下是几条建议：

- 视觉确认：如果可用，在屏幕上显示操作结果。

- 使用隐式确认：对于非关键操作，应用应假设识别成功。它应在响应中隐式确认操作结果。例如，响应“Add apple”时，应用应响应“Added apple”，以便用户知道应用正确识别了“apple”。如果应用说“Added pumpkin”，用户将知道它误识别了“apple”。如果应用只说“OK”，用户将不知道应用是否成功或失败。

- 显式确认并非总是必要。例如，如果系统响应“Would you like to add Apple？”然后要求用户说 yes 或 no，显式确认将既累人又耗时。

- 通过假设用户成功并隐式确认，用户可以高效工作，充分了解其操作结果，而无需任何不必要的确认。

- 必要时使用显式确认：对于无法撤销的操作，明确要求用户确认。例如，“Are you sure you want to delete X？”

- 允许撤销：当应用执行错误操作时，允许用户通过另一个命令撤销它。这样可以让您的应用大多数时间继续运行，并在应用失败时给用户一种纠正应用的方法。

- 为用户提供非语音方法来完成相同任务：用户可能感到沮丧，或者根本没有时间去弄清楚如何使用语音。在这种情况下，提供一种手动操作用户界面的方法很好，即使这对用户来说需要大量工作。用户会很高兴知道，如果需要，他们可以使用一种 100% 有效的方法。

- 使用渐进式辅助提供帮助：系统失败次数越多，提供的帮助越多。例如，第一次失败时，应用可以说“What？”，第二次说，“I don’t understand”，第三次则明确说，“Sorry, you can say, send e-mail or cancel to exit。”

- 回退到更容易识别的命令：如果用户无法执行命令，应用可以回退到另一个容易识别的语音命令。例如，如果用户多次说“check voicemail”但都不成功，应用可以提供一个列表选择语音操作，例如“Would you like to check voicemail or e-mail？”虽然列表可能更麻烦，但可能的响应更少，因此更有可能导致成功。

## 帮助用户从意外语音激活中恢复

当应用不理解用户时会发生识别错误，但如果用户意外激活语音识别，应用也可能失败。意外触发可能会发生，尤其是当语音触发基于传入声音时。在这种情况下，应用每当听到某个声音时就会启动语音输入。用户也可能意外点击“Speak now”按钮。

当发生意外语音激活时，会让用户陷入尴尬的境地：应用提示用户输入，但用户无话可说。为了补偿，VUI 应提供一个口头词，例如“cancel”，以便在发生此类错误时允许用户退出语音提示。





在某些情况下，可以通过指导用户如何正确地与语音识别器交谈，从一开始就防止识别错误。

## 教用户正确的语音卫生习惯

任何导致人们说话方式与平时不同的行为都会使语音识别器的准确性降低。不幸的是，当出现更多错误时，这些行为通常会变得更糟。然而，有些说话方式虽然别扭，但能改善语音识别效果，在用户遇到困难时很有用。为了帮助用户成为与设备交谈的专家，他们应该学习以下技巧：

- 尽量正常说话：当人们感到沮丧时，他们会开始过度发音。他们可能会过度强调某个词，例如：“what’s NEXT?”，并且说“next”的音量远高于正常。他们可能会拉长某个元音，例如：“what’s neeeext?” 他们可能只是大声说话。这些失真使语音识别器更难识别，因为它是用来识别正常语音的。不幸的是，用户越生气，出现的识别问题就越多。出现的问题越多，用户就越沮丧。

- 如果遇到困难，在单词之间留出短暂停顿：在单词之间留出短暂停顿有助于识别。这使识别器无需确定一个单词在哪里结束、另一个单词在哪里开始，同时也减少了连读两个单词时产生的失真。说话这种方式需要更长时间且显得别扭，但在用户确实遇到困难的情况下很有用。

### 试试看

要查看在单词之间留出短暂停顿的效果，请尝试使用键盘语音输入。要访问语音输入，请打开任何文本软键盘（例如，在邮件程序中），然后点击空格键左侧的麦克风图标。像平时一样说出“It’s not easy to wreck a nice beach”。然后再试一次，但在单词之间留出短暂停顿。在不改变任何单词的情况下，设备哪次识别得最好？

## 谨慎使用菜单

限制语音输入、处理输入并避免错误，可以帮助用户可靠地执行语音操作。然而，语音操作所需的轮流对话序列也会影响用户执行该操作的能力。在设计应用的语音操作时，你应该考虑到VUI是时间性的而非空间性的，这使得某些交互模式非常费力。例如，导航菜单是一种常见的GUI技术，但不太适合VUI，因为菜单本应被查看，并允许用户扫描分区内容以快速找到所需内容。在VUI中，用户无法做到这一点，因此必须努力将菜单层次结构和分区全部保存在短期记忆中，以知道去往何处。

如果VUI迫使用户“返回”或“转到步骤5”，则是在迫使用户进行空间思考，这很困难。任何列表选择序列都可能导致这种情况。

对话最好围绕构建共同理解来构建，而不是导航菜单结构。VUI越接近这种交互方式，操作就越容易。

因此，如果可能，VUI不应迫使用户进入这种列表选择层次结构。然而，要做到这一点需要为许多不同的可能输入打开提示。这可能不可行，因为提示能接受的输入越多，识别就越困难。

例如，考虑一个听起来像这样的披萨订购VUI：

- App：首先选择尺寸。你可以选择小、中或大。
- 用户：大
- App：选择配料。你可以选择蘑菇或意大利辣香肠。
- 用户：蘑菇
- App：选择饼皮。你可以选择深盘披萨或普通饼皮。
- 用户：深盘披萨
- App：订单完成了吗？
- 用户：返回开始
- ... 重新进行整个对话。

在这个VUI中，用户一次指定披萨订单的某个部分。如果用户走到最后并想更改尺寸，他将不得不“返回”两次才能回到尺寸选择步骤，或者“返回开始”重新开始。希望用户能记住两步之前在哪里。设计这个VUI的另一种方式是听起来像这样：

- 用户：尺寸，大
- App：好的，大。
- 用户：配料，蘑菇。
- App：好的，蘑菇。
- 用户：饼皮，深盘披萨。
- App：好的，深盘披萨。
- 用户：尺寸，小。
- App：好的，小。

在这个其他版本中，应用接受提示中的三个披萨属性中的任何一个。因此，用户可以一次指定一个属性，并且以类似的方式，在最后一步中更改一个属性，而无需“返回”。这种方法的缺点是，应用更难识别用户的语音，因为提示中存在更多可能的输入。

## 设计之后

使用本节中的建议，你可以设计用户想要的、易于学习且能可靠运行的语音操作。在发布应用之前，你应该先考虑测试你的设计。这样可以发现用户在尝试使用你的VUI时遇到的意外障碍。下一节描述了一些实现该目标的方法。

## 测试你的设计

在设计VUI时，用户可以帮助你识别标准词汇和交互模式，以及用户期望应用理解的内容。本节讨论了三种可帮助从用户那里收集信息的技术：自然对话研究、Oz巫师研究和Beta测试。

学习词汇和交互模式需要你观察用户谈论主题并尝试与你的应用交互。例如，如果你正在为电子邮件应用添加“compose”命令，你想知道人们用来启动发送电子邮件的所有不同词汇。你可能会发现，有些人更喜欢说“write”而不是“compose”，并决定将“write”作为激活“compose”命令的另一种方式。此外，你可能会发现语音识别器更容易理解“write”而不是“compose”，并决定仅将“write”作为命令支持。

观察用户的一种方法称为自然对话研究。在这项研究中，你要求一群人就你感兴趣的主题进行对话并记录逐字稿。你也可以检查任何现有的语料库。对于电子邮件应用，你可以让一个人试图请另一个人为他们发送电子邮件。对于烹饪应用，你可以观察一个人帮助另一个人遵循食谱。

自然对话研究的优势在于，你可以观察到更多样化的词汇和交互，因为参与者受到任何实验环境的影响较小。

自然对话研究有助于大致了解人们说什么，但不允许你测试人们可能会对已实现的应用说什么，或者他们会如何响应应用的回复。为此，你可以使用Oz巫师研究。

在Oz巫师研究中，用户与一个逼真的应用交互，但任何应用回复都是由人类（也称为巫师）生成的。用户不知道回复来自人类。他们认为是应用生成的。

实施这种研究涉及多个细节。首先，巫师的回复方式应让用户无法判断自己正在与人类交谈。例如，为了使应用更逼真，实验可能包含一种方式，让巫师通过机器生成的语音传递回复。其次，为了准确了解真实应用的运作方式，巫师应尽量表现得像机器一样。巫师应遵循一个最能接近应用将具备功能的脚本。此外，巫师不应赋予应用不合理的理解能力。例如，如果用户对应用说一些它无法理解的话，比如讽刺性陈述，巫师应回复应用不理解。

Oz巫师研究提供了一种在设计和实施VUI期间对其进行测试的方法。你可以衡量用户对应用话语的反应，并发现用户可能有的其他需求。例如，在为Digital Recipe Sidekick的语音控制食谱阅读器进行此类研究时，我注意到用户希望以随机顺序而不是按顺序导航食谱步骤。最初，我将用户限制为依次听取步骤，但在研究之后，我允许用户通过步骤号进行导航。





除了执行实验之外，您还可以通过从 beta 测试或已部署的应用用户那里收集转录文本来观察应用性能。此类信息可让您进一步微调 VUI。特别是，当由于各种环境中实时语音识别而导致识别错误增加时，它有助于揭示您的设计有多有效。

完成其中一些或全部研究后，您将很好地了解人们想要哪些命令以及他们想要使用哪些词语来激活这些命令。从此，您可以使用剩余章节中讨论的技术来实现它们。

## 摘要

本章概述了如何设计一个利用 Android 提供的语音识别和 TTS 工具的 VUI。您的设计应包括需要语音操作的任务以及完成这些任务所需的口头对话。如果考虑到本章中的建议，您的 VUI 将仅针对适当的任务使用语音操作，并且易于用户使用。

您的剩余任务是实现您设计的语音操作。这可能涉及在了解哪些词语和交互在实践中效果最好时调整设计。具体来说，您需要解决几个挑战：实现代码以操作 Android API（第 16 章），实现识别用户口语单词的代码（第 17 章），以模块化且用户友好的方式执行语音操作（第 18 章），并选择适当的语音激活方法（第 19 章）。

## 参考文献

Harris, Randy Allen. 2005. Voice Interaction Design: Crafting the New Conversational Speech Systems. San Francisco: Elsevier Inc.

http://java.sun.com/products/java-media/speech/forDevelopers/jsapi-guide/UserInterface.html (访问日期：2011 年 10 月 10 日)。

## 使用语音识别和文本转语音 API

## 本章内容

- 使用文本转语音和语音识别 API
- 检查设备兼容性和语言支持
- 使用可重用的帮助器类
- 共同使用文本转语音和语音识别

语音识别使用户能够对 Android 设备说话，而文本转语音 (TTS) 使设备能够回复。本章探讨如何使用语音识别和 TTS API，以及如何正确处理初始化和执行其各种功能的细节。此外，本章还描述了可用于处理常见过程的可重用代码。

## 文本转语音

要使用 TTS，应用必须执行以下步骤：

- 1. 初始化 TextToSpeech 对象。验证设备是否支持所需语言，如有需要下载其他数据，并等待异步 TTS 引擎初始化过程完成。
- 2. 操作 TextToSpeech API 以播放语音、声音和静音。
- 3. 实现一个 Activity，用于管理 TextToSpeech 生命周期以及在初始化或说话期间所需的任何用户交互。

本章介绍了一个涉及多个类的 `TextToSpeech` 实现。这些类实现了两组功能：初始化和使用 TTS。该设计使用三个类以及它们之间的一个接口来实现这些功能。具体来说，以下是各类及其功能：

- `TextToSpeechStartupListener`: 包含初始化过程可能结果的方法的接口。
- `TextToSpeechInitializer`: 执行初始化过程并回调到 `TextToSpeechStartupListener` 的类。
- `LanguageDataInstallBroadcastReceiver`: 处理跟踪用户完成语言数据安装的时间。
- `TextToSpeechDemo`: 一个 Activity，用于实现 `TextToSpeech` 的简单用法来读取简短脚本。它管理 `TextToSpeech` 对象的生命周期，并实现与用户的任何必要交互。

这些类使您能够在自己的 `Activity` 中重用 `TextToSpeechInitializer` 和 `LanguageDataInstallBroadcastReceiver`，并可能将 `TextToSpeechDemo` 用作模板。

除了这些类之外，三个演示 Activity 有助于展示 `TextToSpeech` 的所有功能。它们位于配套应用的“文本转语音”标题下。它们是：

- **Demo:** `TextToSpeechDemo` Activity。如前面列表中所述，它展示了 TTS 的简单用法。
- **Try Text to Speech:** 一个游乐场，您可以在其中设置 `TextToSpeech` 对象的所有不同参数，并观察它们如何影响输出。
- **Diagnostics:** 包含一些显示特定设备 TTS 引擎详细信息的功能。

## 初始化

在应用可以使用 TTS 之前，它需要创建一个 `TextToSpeech` 对象。为对象做好使用准备需要两个部分异步过程中的一个。两个过程之间的区别在于应用如何检查语言支持。一个过程使用 `TextToSpeechInitializer` 实现，它使用 `onLocales` 和对 `TextToSpeech` 的 API 调用。另一个过程使用 `TextToSpeechInitializerByAction` 实现，它使用语音描述和带有 `ACTION_CHECK_TTS_DATA` 操作的 `Intent`。`TextToSpeechInitializer` 中的过程更简单，但在某些情况下，您可能需要 `TextToSpeechInitializerByAction` 中的过程。两个过程都会检查语言支持，并使用 `TextToSpeechStartupListener` 返回结果。

`TextToSpeechStartupListener` 包含表示初始化过程各种结果的方法。清单 16-1 显示了其代码。当初始化程序成功时，它会调用 onSuccessfulInit() 来传递一个已完全初始化并可供使用的 TextToSpeech 对象。在此过程中，初始化程序可能会调用任何其他方法来处理意外情况。

使用 TextToSpeech 的代码是实现 TextToSpeechStartupListener 的好地方。例如，本章后面清单 16-22 中显示的 SayMagicWordDemo 包含一个示例实现。SayMagicWordDemo 是主 Activity，它使用 TextToSpeech。通过实现 TextToSpeechStartupListener，它可以在 TextToSpeech 对象准备就绪时接收它。此外，SayMagicWordDemo 可以适当响应任何错误或需要用户干预的初始化步骤。

## 清单 16-1：用于处理各种初始化结果的回调接口

```
public interface TextToSpeechStartupListener
{
 /**
  * tts is initialized and ready for use
  *
  * @param tts
  * the fully initialized object
  */
 public void onSuccessfulInit(TextToSpeech tts);

 /**
  * language data is required, to install call
  * {@link TextToSpeechInitializer#installLanguageData()}
  *
  */
 public void onRequireLanguageData();

 /**
  * The app has already requested language data, and is waiting for it.
  */
 public void onWaitingForLanguageData();

 /**
  * initialization failed and can never complete.
  */
 public void onFailedToInit();
}
```

## 使用区域设置进行初始化

初始化 TextToSpeech 涉及等待异步 TTS 引擎启动完成，然后设置 TextToSpeech 设置。设置语言设置比较复杂，因为需要先进行检查，并可能下载语言数据。

图 16-1 描述了 TextToSpeechInitializer 的过程。圆圈表示初始化步骤，方形表示四种可能的结束状态。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_387_0.png)

图 16-1：创建和配置 TTS 的异步初始化过程

首先，应用创建一个新的 TextToSpeech 并传入一个 OnInitListener。Android 立即将控制权返回给应用，并开始异步初始化过程。在此期间，对 TextToSpeech 的任何调用（例如 setLanguage()）都将无效。因此，为了可靠地初始化 TextToSpeech，您的应用应在初始化过程中禁用 TTS 功能，并在初始化完成后再对其进行配置。

其次，TextToSpeech 完成其异步初始化并调用 OnInitListener.onInit()。代码需要在 onInit() 期间执行两个任务。

应用必须检查 onInit() 中传入的 success 变量。如果它是 TextToSpeech.FAILURE，则初始化失败，TTS 无法初始化。

然后，设备必须检查是否支持所需语言。如果设备支持该语言，TextToSpeech 即可使用。如果设备永远无法支持该语言，则失败。如果设备支持该语言但缺少语言数据，用户必须通过 Google Play 下载它。如果用户已开始下载语言数据，应用可以通过报告数据安装正在进行来结束。当用户完成语言数据安装时，安装程序会广播 android.speech.tts.engine.TTS_DATA_INSTALLED。

## 实现 TTS 初始化

TextToSpeechInitializer 管理刚才描述的初始化过程。初始化过程从其 createTextToSpeech() 开始（如清单 16-2 所示），并在其 setTextToSpeechSettings() 方法中继续（如清单 16-3 所示）。这些方法异步执行。完成后，它们会回调到 TextToSpeechStartupListener 中的一个方法。

如果外部代码确定需要语言数据，它可以选择安装该数据。如果是这样，清单 16-5 和 16-6 中的代码展示了如何通过启动 Intent、使用共享偏好设置并等待广播结果，仅激活一次语言安装。

以下各部分将详细探讨这些步骤。

## 启动 TTS 初始化

首先，初始化代码必须创建 TextToSpeech 对象。createTextToSpeech() 方法处理此操作。它将所需语言的区域设置作为输入，以便初始化



可以在 setTextToSpeechSettings() 方法中稍后设置它。它还创建一个匿名 OnInitListener 类作为 OnInitListener 来处理来自 TextToSpeech 的 onInit() 回调。

### LISTING 16-2: 使用 OnInitListener 创建 TextToSpeech 对象

```java
private void createTextToSpeech(final Locale locale)
{
    tts = new TextToSpeech(context, new OnInitListener()
    {
        @Override
        public void onInit(int status)
        {
            if (status == TextToSpeech.SUCCESS)
            {
                setTextToSpeechSettings(locale);
            }
            else
            {
                Log.e(TAG, "error creating text to speech");
                callback.onFailedToInit();
            }
        }
    });
}
```

setTextToSpeechSettings() 要么成功配置 TextToSpeech 并报告成功，要么根据设备是否支持所需语言进行回调。

## 使用 Locale 检查语言支持

如 LISTING 16-3 所示，setTextToSpeechSettings() 检查语言可用性。它通过检查 TextToSpeech.isLanguageAvailable() 的输出来实现这一点。根据结果，它会向 TextToSpeech.Initializer 进行不同的回调。

TextToSpeech.isLanguageAvailable() 接受 Locale 作为输入，并返回五个可能的值。如果您的应用未更改默认语言，则应传入 Locale.getDefault()。以下是五个可能返回值及其含义的摘要。

- TextToSpeech.LANG_AVAILABLE: TTS 已就绪，并支持该语言。
- TextToSpeech.LANG_COUNTRY_AVAILABLE: TTS 已就绪，并支持该语言和国家/地区。
- TextToSpeech.LANG_COUNTRY_VAR_AVAILABLE: TTS 已就绪，并支持语言、国家/地区和变体。
- TextToSpeech.LANG_NOT_SUPPORTED: TTS 失败。应用无法支持该语言。
- TextToSpeech.LANG_MISSING_DATA: TTS 尚未就绪。应用需要先让用户下载语言数据。

### LISTING 16-3: 根据语言数据可用性设置 TextToSpeech 设置或回调以处理意外情况

```java
private void setTextToSpeechSettings(final Locale locale)
{
    Locale defaultOrPassedIn = locale;
    if (locale == null)
    {
        defaultOrPassedIn = Locale.getDefault();
    }
    // check if language is available
    switch (tts.isLanguageAvailable(defaultOrPassedIn))
    {
        case TextToSpeech.LANG_AVAILABLE:
        case TextToSpeech.LANG_COUNTRY_AVAILABLE:
        case TextToSpeech.LANG_COUNTRY_VAR_AVAILABLE:
            Log.d(TAG, "SUPPORTED");
            tts.setLanguage(locale);
            callback.onSuccessfulInit(tts);
            break;
        case TextToSpeech.LANG_MISSING_DATA:
            Log.d(TAG, "MISSING_DATA");
            // check if waiting, by checking
            // a shared preference
            if (LanguageDataInstallBroadcastReceiver
                    .isWaiting(context))
            {
                Log.d(TAG, "waiting for data...");
                callback.onWaitingForLanguageData();
            }
            else
            {
                Log.d(TAG, "require data...");
                callback.onRequireLanguageData();
            }
            break;
        case TextToSpeech.LANG_NOT_SUPPORTED:
            Log.d(TAG, "NOT SUPPORTED");
            callback.onFailedToInit();
            break;
    }
}
```

代码片段 TextToSpeechInitializer.java

在继续本讨论之前，请考虑需要语言数据的可能原因以及设备下载语言数据时会发生什么。在任何给定设备上，应用可以为每个可能的 Locale 从 isLanguageAvailable() 获取不同的值。这些值取决于设备上安装了多少（如果有的话）语言数据。

图 16-2 显示了 LISTING 16-4 代码的一些输出。它包含设备部分或完全支持的任何 Locale 的语言、国家/地区和变体，并用下划线分隔。Locale 描述后的文本输出描述了设备支持的任何缺失。如果文本显示 NOT_SUPPORTED，则表示设备根本不支持该 Locale。如果显示 MISSING_DATA，则表示如果设备有 TTS 数据，则可以支持该 Locale。

如果设备部分支持该 Locale，则输出将描述它支持的部分。例如，图 16-2 中的输出显示设备支持带有 ES 国家/地区的西班牙语，但不支持 AR 国家/地区。如果设备支持 AR 国家/地区，则会打印 es_AR COUNTRY AVAILABLE。此外，输出显示设备不支持 en_US_POSIX 的 POSIX 变体，但支持语言和国家/地区。无论哪种情况，设备都支持某种形式的英语和西班牙语，即使不是 Locale 指定的那种。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_390_0.png)

FIGURE 16-2: 特定设备上各种 Locale 的 isLanguageAvailable() 输出

### LISTING 16-4: 描述设备支持哪些 Locale 所需的代码

```java
public static String getLanguageAvailableDescription(TextToSpeech tts)
{
    StringBuilder sb = new StringBuilder();
    for (Locale loc : Locale.getAvailableLocales())
    {
        int availableCheck = tts.isLanguageAvailable(loc);
        sb.append(loc.toString()).append(" : ");
        switch (availableCheck)
        {
            case TextToSpeech.LANG_AVAILABLE:
                break;
            case TextToSpeech.LANG_COUNTRY_AVAILABLE:
                sb.append("COUNTRY_AVAILABLE");
                break;
            case TextToSpeech.LANG_COUNTRY_VAR_AVAILABLE:
                sb.append("COUNTRY_VAR_AVAILABLE");
                break;
            case TextToSpeech.LANG_MISSING_DATA:
                sb.append("MISSING_DATA");
                break;
            case TextToSpeech.LANG_NOT_SUPPORTED:
                sb.append("NOT_SUPPORTED");
                break;
        }
        sb.append("\\n");
    }
    return sb.toString();
}
```

下载语言数据仅为某些语言添加支持。在图 16-2 的示例中，设备对 fr Locale 返回 NOT_SUPPORTED。NOT_SUPPORTED 表示设备永远不会支持给定的 Locale，即使用户下载了语言数据。fr Locale 具有 MISSING_DATA 值。MISSING_DATA 表示设备需要下载语言数据，然后才能以适当的法语口音说出“Bonjour”。

> **试试此操作**
>
> 在“诊断”屏幕中，单击“查看 Locale 状态”。生成的对话框将显示 LISTING 16-4 代码的输出。

## 处理语言检查结果和安装语言数据

现在，在调用 isLanguageAvailable() 之后，初始化可能以两种方式失败：通过 onInit() 的成功整数，或通过 isLanguageAvailable() 返回 LANG_NOT_SUPPORTED。这只剩下一种意外情况：设备需要安装语言数据。大多数设备不需要下载语言数据，因为它是预安装的，或者因为它们已经运行过您的应用的初始化。但是，您仍然必须包含下载语言数据的代码，以处理仅为某些语言或根本没有安装数据的设备。

如果设备需要语言数据，则应用必须将用户发送到 Google Play 以下载和安装 SpeechSynthesis Data 应用。在安装期间，应用会将必要的语言数据复制到 SD 卡。与此同时，如果用户再次启动应用，最好通知用户等待安装完成。图 16-3 显示了用户在需要下载语言数据时看到的屏幕，使用的是本节描述的实现。

首先，在屏幕 1 中，应用语言检查失败，并通过对话框提示用户。

其次，用户在屏幕 1 上单击“是”，应用将用户发送到 Google Play 以下载语言数据。屏幕 2 显示 Google Play 页面，用户已在其中开始下载。

第三，如果用户在下载完成前返回应用，则用户会看到屏幕 3。用户将继续看到屏幕 3，直到安装通知应用。完成安装并重新启动应用后，用户将不再看到这三个屏幕，TextToSpeech 将可供应用使用。





![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_392_0.png)

图 16-3 应用初始化 TextToSpeech 时用户可能看到的屏幕

Android 使应用能够通过发送带有 TextToSpeech.Engine.ACTION_INSTALL_TTS_DATA 操作的 Intent，轻松将用户导向 Google Play。该操作会为 market://search?q=pname:com.svox.langpack.installer 执行 android.intent.action.VIEW 操作。

要使用该 Intent，外部代码需响应 onRequireLanguageData() 回调。在该回调中，外部代码可以可选地提示用户，并决定是否继续安装语言数据。如果应用决定应安装语言数据，它会调用 TextToSpeechInitializer.installLanguage() 方法。清单 16-5 展示了该方法如何发送带有 ACTION_INSTALL_TTS_DATA 操作的 Intent。

### 清单 16-5：启动安装语言数据

```java
public void installLanguageData() {
    // waiting for the download
    LanguageDataInstallBroadcastReceiver.setWaiting(context, true);

    Intent installIntent = new Intent();
    installIntent.setAction(TextToSpeech.Engine.ACTION_INSTALL_TTS_DATA);
    context.startActivity(installIntent);
}
```

应用发送 Intent 后，Android 应将用户带到 Google Play，用户可在此开始下载语言数据。但是，您的应用应处理用户在设备完成数据安装前重启应用的情况。这种情况会导致应用的语言数据检查失败，并可能触发再次将用户送至 Google Play。

再次将用户送至 Google Play 既无法加快下载速度，也无法帮助用户开始使用您的应用。结果可能是一个让用户困惑和沮丧的循环。

为处理这一难题，语言安装程序在完成安装时会使用 TextToSpeech.Engine.ACTION_TTS_DATA_INSTALLED 引导一个 Intent。您的应用可以监听此 Intent，并在语言安装完成后通知用户重试。

本章代码通过使用共享偏好设置来处理此问题。它在将用户送至 Google Play 之前设置一个“等待”共享偏好设置。然后，BroadcastReceiver 在安装完成时切换该偏好设置。当用户启动数据检查时，应用会检查“等待”共享偏好设置，并在适当的时候通知用户，随后再次将用户送至 Google Play。

实施此计划涉及设置和检查共享偏好设置、一个新的 LanguageDataInstallBroadcastReceiver 类，以及 TextToSpeechInitializer 中两个部分的代码。首先，清单 16-5 中的 installLanguageData() 方法在启动安装前设置“等待”偏好设置。其次，清单 16-6 中所示的 LanguageDataInstallBroadcastReceiver 类在收到相应广播时会清除“等待”偏好设置。它需要清单 16-7 中所示的清单条目来接收正确的广播。第三，清单 16-3 中的 isLanguageAvailable() 方法使用 LanguageDataInstallBroadcastReceiver.isWaiting() 检查偏好设置，并将结果报告给 TextToSpeechStartupListener。

### 清单 16-6：用于跟踪语言数据安装时间的广播监听器

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_393_0.png)

```java
public class LanguageDataInstallBroadcastReceiver extends BroadcastReceiver
{
    private static final String TAG = "LanguageDataInstallBroadcastReceiver";

    private static final String PREFERENCES_NAME = "installedLanguageData";

    private static final String WAITING_PREFERENCE_NAME =
        "WAITING_PREFERENCE_NAME";

    private static final Boolean WAITING_DEFAULT = false;

    public LanguageDataInstallBroadcastReceiver()
    {
    }

    @Override
    public void onReceive(Context context, Intent intent)
    {
        if (intent.getAction().equals(
            TextToSpeech.Engine.ACTION_TTS_DATA_INSTALLED))
        {
            Log.d(TAG, "language data preference: " + intent.getAction());
            // clear waiting state
            setWaiting(context, false);
        }
    }

    /**
     * check if the receiver is waiting for a language data install
     */
    public static boolean isWaiting(Context context) {
        SharedPreferences preferences;
        preferences =
            context.getSharedPreferences(PREFERENCES_NAME,
                    Context.MODE_WORLD_READABLE);
        boolean waiting =
            preferences
                .getBoolean(WAITING_PREFERENCE_NAME, WAITING_DEFAULT);
        return waiting;
    }

    /**
     * start waiting by setting a flag
     */
    public static void setWaiting(Context context, boolean waitingStatus) {
        SharedPreferences preferences;
        preferences =
            context.getSharedPreferences(PREFERENCES_NAME,
                    Context.MODE_WORLD_WRITEABLE);
        Editor editor = preferences.edit();
        editor.putBoolean(WAITING_PREFERENCE_NAME, waitingStatus);
        editor.commit();
    }
}
```

代码片段 LanguageDataInstallBroadcastReceiver.java

### 清单 16-7：用于激活 BroadcastReceiver 的 AndroidManifest.xml 条目

```xml
<receiver
    android:name="root.gast.speech.tts.LanguageDataInstallBroadcastReceiver">
    <intent-filter>
        <action
            android:name="android.speech.tts.engine.TTS_DATA_INSTALLED" />
    </intent-filter>
</receiver>
```

## 设置 TTS 监听器

设置的最后一部分是可选地设置 OnProgressUpdatedListener。TextToSpeech 在开始说话或出现错误时会调用 OnProgressUpdatedListener。这些方法包含一个 utteranceId 参数，该参数以多种方式很有用，可帮助应用知道某个语句何时说完。本章及其他章节的后续部分将以多种方式使用它。

目前，设置监听器有些笨拙。首先，它是一个应用必须扩展的抽象类。这意味着您的 Activity 不能扩展它。一种绕过方法是使用匿名类。其次，设置监听器还可能产生应用可检查的一些错误代码。第三，应用只需在初始化后设置监听器。第四，UtteranceProgressListener 是 Android 4.0.3 中的新类。为了向后兼容，应用需要插入构建版本检查。所有这些意味着，要以方便使用且向后兼容的方式设置监听器，需要几行代码。

清单 16-22 展示了在 setTtsListener() 方法中于成功初始化后设置监听器的代码。如果应用的 API 级别大于或等于 15（即版本 4.0.3 或更高），则应用使用 UtteranceProgressListener。否则，它使用较旧的 OnUtteranceCompletedListener 接口。无论哪种情况，生成的监听器都会调用 onDone() 方法。

## 初始化流程总结

总而言之，迄今描述的类实现了一种流程，该流程使用 Locale 和回调到接口实现来初始化 TextToSpeech 对象，以决定如何处理可能的结果。使用该流程，应用可以可靠地获得可直接使用的已初始化 TextToSpeech 对象。“测试 TTS 初始化”注释展示了如何在模拟器上测试初始化过程的说明。

下一节讨论了一种替代初始化流程，它使用与本节相同的代码，但采用不同的方法来检查语言可用性。该检查使用 TextToSpeech.Engine.ACTION_CHECK_TTS_DATA 操作。下一节还描述了该操作除初始化之外的其他用途。

## 测试 TTS 初始化

初始化过程难以调试或测试。您的设备很可能已经安装了语言数据。如果是这样，您的设备将永远不需要初始化流程。即使您的设备没有语言数据，一旦安装了它，也无法通过 Android 用户界面卸载它。幸运的是，您仍然可以使用模拟器进行测试。

语言数据文件位于 Android 操作系统的受保护区域内。因此，您需要使用模拟器来访问它。请按照此处概述的流程使用 adb 来完成此操作。

## 手动卸载语言数据流程：

- 1. 启动版本大于 2 的模拟器
- 2. 执行：adb remount
- 3. 执行：adb shell rm -r /system/tts/lang_pico/*

接下来，模拟器需要一些额外步骤，因为它无法运行 Google Play。没有 Google Play，模拟器必须从其他地方获取语言数据。您可以通过使用以下流程手动安装数据来模拟安装。





在模拟器上手动安装语言数据的步骤：

- 1. 从 http://code.google.com/p/eyes-free/downloads/list 下载 com.svox.langpack.installer_1.0.1.apk
- 2. 执行：adb install com.svox.langpack.installer_1.0.1.apk

此安装与从 Google Play 安装的行为完全相同，并将语言数据安装到 SD 卡。

总之，通过这些手动步骤，可以使用模拟器测试 TTS 初始化过程。

## 检查 TTS 数据操作

TextToSpeech.Engine.ACTION_CHECK_TTS_DATA 有两种用途。首先，可以使用它来检查支持的语言。其次，可以使用它来查询有关 TTS 引擎的详细信息。因此，它可以作为替代初始化过程的一部分，或用于收集信息。

**试试这个**
在“诊断”下，点击“数据检查”以查看 ACTION_CHECK_TTS_DATA 操作的输出。

## 语音

该操作使用“语音”而不是区域设置。语音是一个三部分字符串，格式为 lang-COUNTRY-variant，其中 COUNTRY 和 variant 为可选。例如，美国英语为 eng-USA。Variant 是一个完全未指定的字段，但可能采用 FEMALE 等值。

语音的格式与 Locale.toString 返回的不同，且无法直接从区域设置可靠地推导出来。因此，应用必须事先在区域设置的 ISO3Country 和 ISO3Language 字段与所有可用语音字符串之间进行最佳匹配，或者您的应用必须事先知道哪些区域设置可以轻松映射。

清单 16-8 执行从区域设置到语音的简单映射。但是，它可能会生成名为 eng-AU5 的语音，该语音无法通过语言检查，因为可用语音名为 eng-USA 而不是 eng-AU5。

## 清单 16-8：将区域设置转换为语音，仅适用于某些区域设置

```
public static String convertLocaleToVoice(Locale loc)
{
    String country = loc.getISO3Country();
    String language = loc.getISO3Language();
    StringBuilder sb = new StringBuilder();
    sb.append(language);
    if (country.length() > 0)
    {
        sb.append("-");
        sb.append(country);
    }
    return sb.toString();
}
```

## 使用 ACTION_CHECK_TTS_DATA 操作进行初始化

ACTION_CHECK_TTS_DATA 操作与基于区域设置的初始化不同，它不需要 Locale，也不需要检查 isLanguageDataAvailable()。相反，应用检查操作的结果代码，以确定用户是否需要下载语言数据。这导致了不同的控制流，如图 16-4 所示。TextToSpeechInitializerByAction 使用该操作实现初始化过程。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_397_0.png)

图 16-4：使用 ACTION_CHECK_TTS_DATA 操作的初始化工作流

要启动初始化，应用发送带有 TextToSpeech.Engine.ACTION_CHECK_TTS_DATA 操作的 Intent，并在 OnActivityResult() 中处理结果。之后，应用以与基于区域设置的初始化期间相同的方式继续。它要么创建一个新的 TextToSpeech 对象，要么如果应用需要语言数据，则将用户发送到 Google Play。唯一的区别是，此过程不需要在 onInit() 之后检查语言数据，因为该过程已通过检查 Intent 结果完成了该操作。

responseCode 描述检查结果。如果它返回 TextToSpeech.Engine.CHECK_VOICE_DATA_PASS，则设备拥有所有语言数据，并可以继续创建新的 TextToSpeech 对象。

如果 Intent 返回其他任何内容，则设备没有足够的语言数据。例如，如果设备拥有 eng-USA 和 spa-ESP 语音但缺少 deu-DEU 语音，则数据检查将返回 TextToSpeech.Engine.CHECK_VOICE_DATA_PASS 以外的内容并失败。

如果应用仅关心特定语音，它可以传入一个可选的 ArrayList 语音字符串用于 EXTRA_CHECK_VOICE_DATA_FOR 以检查特定语音。例如，应用可以使用此功能检查设备是否仅支持 eng-USA 语音。即使应用支持 eng-USA 但不支持 deu-DEU，数据检查仍将成功并返回 CHECK_VOICE_DATA_PASS。

TextToSpeechInitializerByAction 实现了刚才描述的初始化过程。它首先发送带有可能要检查的语音的 TextToSpeech.Engine.ACTION_CHECK_TTS_DATA Intent。清单 16-9 显示了 TextToSpeechInitializer 的 startDataCheck() 方法。该方法接受一个 Activity，因为它需要调用 startActivityForResult()。

## 清单 16-9：发送带有 ACTION_CHECK_TTS_DATA 操作和可选 EXTRA_CHECK_VOICE_DATA_FOR 额外数据的 Intent

```
public void startDataCheck(Activity activity, String voiceToCheck)
{
    Intent check = new Intent();
    check.setAction(TextToSpeech.Engine.ACTION_CHECK_TTS_DATA);
    Log.d(TAG, "launching speech check");
    if (voiceToCheck != null && voiceToCheck.length() > 0)
    {
        Log.d(TAG, "adding voice check for: " + voiceToCheck);
        // needs to be in an ArrayList
        ArrayList<String> voicesToCheck = new ArrayList<String>();
        voicesToCheck.add(voiceToCheck);
        check.putExtra(TextToSpeech.Engine.EXTRA_CHECK_VOICE_DATA_FOR,
        voicesToCheck);
    }
    activity.startActivityForResult(check,
    CommonTtsMethods.SPEECH_DATA_CHECK_CODE);
}
```

当 Activity 返回结果时，调用 Activity 必须执行 handleOnActivityResult() 方法以完成初始化。清单 16-10 显示了 handleOnActivityResult() 方法。请注意，它在不检查 isLanguageAvailable() 的情况下设置语言。它还假设调用 Activity 为特定语音传入了正确的 Locale。调用 Activity 在其构造函数中为 TextToSpeechInitializerByAction 设置 targetLocale。

## 清单 16-10：处理 ACTION_CHECK_TTS_DATA 的结果

```java
private Locale targetLocale;
public void handleOnActivityResult(Context launchFrom,
        int requestCode, int resultCode, Intent data)
{
    if (requestCode == CommonTtsMethods.SPEECH_DATA_CHECK_CODE)
    {
        switch (resultCode)
        {
            case TextToSpeech.Engine.CHECK_VOICE_DATA_PASS:
                // success, create the TTS instance
                Log.d(TAG, "has language data");
                tts = new TextToSpeech(launchFrom, new OnInitListener()
                {
                    @Override
                    public void onInit(int status)
                    {
                        if (targetLocale != null)
                        {
                            tts.setLanguage(targetLocale);
                        }
                        if (status == TextToSpeech.SUCCESS)
                        {
                            callback.onSuccessfulInit(tts);
                        }
                        else
                        {
                            callback.onFailedToInit();
                        }
                    }
                });
                break;
            case TextToSpeech.Engine.CHECK_VOICE_DATA_MISSING_VOLUME:
            case TextToSpeech.Engine.CHECK_VOICE_DATA_FAIL:
            case TextToSpeech.Engine.CHECK_VOICE_DATA_BAD_DATA:
            case TextToSpeech.Engine.CHECK_VOICE_DATA_MISSING_DATA:
                Log.d(TAG, "no language data");
                callback.onRequireLanguageData();
            }
        }
    }
}
```

代码片段 TextToSpeechInitializerByAction.java

基于 Intent 的过程或基于区域设置的初始化，其中一种可能更适合您的应用。基于 Intent 的过程的优势在于，它允许您的应用在不创建 TextToSpeech 对象的情况下检查语言数据。它还允许您的应用轻松查询可用的语音。例如，应用可以使用返回值向用户提出“您想说哪种语言？”。

但是，这种方法也有一些缺点。首先，基于 Intent 的过程涉及两个异步过程。它必须等待 Intent 完成，然后等待 TextToSpeech 初始化。这增加了过程的复杂性。其次，它需要一个 Activity 并处理 onActivityResult()，这使得将功能分离到单独的类中变得尴尬。最后，基于 Intent 的过程需要一个 Locale 来设置其语言。由于它已经需要一个 Locale，不如直接使用基于区域设置的初始化，而不是处理语音字符串。

## 使用 ACTION_CHECK_TTS_DATA 操作收集 TTS 引擎信息

除了检查语言数据外，ACTION_CHECK_TTS_DATA 还通过各种额外数据返回关于 TTS 引擎的其他信息。这些信息对于调试 TTS 引擎和了解设备支持哪些语言很有用。结果可能因实现而异。Android 文档仅指定 EXTRA_AVAILABLE_VOICES 和 EXTRA_UNAVAILABLE_VOICES 的格式；其他内容由 TTS 引擎决定。

表 16-1 总结了输出类型，并显示了 Android 上默认 TTS 引擎的一些可能结果。

## 表 16-1：与 ACTION_CHECK_TTS_DATA 一起提供的默认 TTS 引擎的额外信息

| RETURN | MEANING | EXAMPLE OUTPUT |
| :--- | :--- | :--- |
| EXTRA_AVAILABLE_VOICES | 设备上安装的语音，格式为 lang-country-variant，其中 country 和 variant 为可选。 | eng-USA, spa-ESP, eng-USA-FEMALE |
| EXTRA_UNAVAILABLE_VOICES | 设备不支持的语音。 | deu-DEU, eng-GBR, fra-FRA, ita-ITA |
| EXTRA_VOICE_DATA_ROOT_DIRECTORY | 语音数据位置。 | /mnt/sdcard/vox |
| EXTRA_VOICE_DATA_FILES | 列出数据文件名。 | de-DE_gl0_sg.bin, de-DE_ta.bin, en-GB_kh0_SG.bin, en-GB_ta.bin, en-US_lh0_sg.bin |
| EXTRA_VOICE_DATA_FILES_INFO | 语音列表，可能与数据文件相关联。 | deu-DEU, deu-DEU, eng-GBR, eng-GBR, ... |

图 16-5 显示了使用本书应用中“数据状态”按钮的设备的输出。图示表明，该设备未通过“数据状态”检查，因为它只安装了六种语言中的四种，并描述了哪些语音可用、哪些缺失。





应用可以使用 `ACTION_CHECK_TTS_DATA` 操作来初始化 TTS，并收集 TTS 实现详情。如前所述，应用也可以仅使用一个 `Locale` 来初始化 TTS。前面章节中描述的代码可帮助你快速实现 TTS 初始化，从而专注于使用 TTS。下一节将说明如何操作。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_401_0.png)

## 语音播报

初始化完成后，应用即可使用 `TextToSpeech` 对象播放语音、预录制音频和静音。本节将介绍其各种方法，并演示它们在本书应用的 `TextToSpeechDemo` Activity 和“试用文本转语音”按钮中的用法。

进行语音播报时，`TextToSpeech` 对象会经历以下步骤：

- 1. 应用调用 `speak()`、`playSilence()` 或 `playEarcon()`。
- 2. 开始播报。
- 3. 如果应用调用 `stop()`，则中断播报；如果应用调用 `isSpeaking()`，则返回 true。
- 4. 播放结束。
- 5. `TextToSpeech` 可能会在其 `UtteranceProgressListener` 上调用 `onDone()`。

第一步涉及播放四种可能的音频类型之一。你可以使用各种“播报”或“播放”方法。表 16-2 描述了 `TextToSpeech` 可以播放的音频类型以及所需的方法。

| 类型 | 描述 | 如何配置 | TTS API |
|---|---|---|---|
| 语音 | 从任意文本输入合成的语音。 | 无 | speak(text) |
| 预录制语音 | 针对特定文本输入播放的音频文件。 | addSpeech(key, 音频文件) | speak(key) |
| 耳标音 | 通常在语句开始时用于引起注意的声音。在 Android 4.0 之前的版本中，不会触发 onDone()。 | addEarcon(name, 音频文件) | playEarcon(name) |
| 静音 | 一段静音时长。 | 无 | playSilence() |

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_401_1.png)

不过，TextToSpeech 可能不会立即播放音频。它管理一个播放队列，并在接收到每段音频时依次播放。“播报”和“播放”方法会将内容添加到队列中。应用可以通过传入 queueMode 参数来控制队列行为。如果应用传入 QUEUE_ADD，TextToSpeech 会将音频添加到其队列中。如果应用使用 QUEUE_FLUSH，TextToSpeech 会停止当前正在播放的任何内容，并立即开始播放音频。

图 16-6 显示了在本书配套应用中依次播放一个耳标音、两段静音，最后播放文本“Heart”的结果。

播报和播放方法还接受 Map<String, String> 作为输入。Map 中的值表示音频播放的其他参数。Android 为参数定义了四个可能的键，但特定的 TTS 引擎可能有其他参数。可能的参数如下：

- KEY_PARAM_STREAM：AudioManager 中的任意 STREAM 常量。TextToSpeech 会将任何音频输出发送到指定的流。
- KEY_PARAM_UTTERANCE_ID：TTS 完成播报时传递给 onDone() 的 ID。如果不存在此键，TextToSpeech 不会调用 onDone()。
- KEY_PARAM_VOLUME：0 到 1 之间的值，表示相对于当前流的语音文本相对音量。
- KEY_PARAM_PAN：-1 到 +1 之间的值，表示将语音文本发送到左侧还是右侧的程度。

关于流的一个说明：你还可以通过执行 Activity 的 setVolumeControlStream() 方法来设置 Activity 的全局音量流。例如，要使 Activity 将所有声音输出到“音乐”音频流，请执行此行：setVolumeControlStream(AudioManager.STREAM_MUSIC);

耳标音和预录制语音在应用使用前需要“添加”。要添加，必须调用 addSpeech() 和 addEarcon()。两者都需要一个文本名称，以便在后续调用 speak() 和 playEarcon() 时引用，以及对音频资源或音频文件路径的引用。音频格式必须是 Android 支持的格式，例如 .wav 和 .mp3。此外，所有音频资源应位于 res 目录中，最可能位于 res/raw 中。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_402_0.png)

图 16-6：本书应用的输出，展示了 TextToSpeech 如何排队、开始播放，然后完成播放各种音频的过程。

## 试试看

“试用文本转语音”屏幕已预设一个耳标音。点击耳标音按钮会播放一个听起来像提示音的 .wav 文件。

当 TextToSpeech 正在播放音频时，你的应用可以中断或监控播报过程。如果应用调用 stop()，TextToSpeech 会停止播报。如果你的应用调用 isSpeaking()，它会报告应用当前是否正在播报。

应用使用 TextToSpeech 的另一种方式是将文本合成到文件中。而不是立即播报传入的文本，你可以使用 TextToSpeech 引擎通过 synthesizeToFile() 方法将其写入 .wav 文件。

TextToSpeech 有一些其他参数，应用在播报前可能需要设置。这些参数是 speechRate 和 pitch，如下列表所示。应用可以在 TextToSpeech 调用 onInit() 后设置这些值。

- speechRate：播报速度。1 是正常值，2 是两倍速度。0.5 是一半速度。
- pitch：声音音调。1.0 是正常值。较低的值会降低音调；较高的值会提高音调。具体的 TextToSpeech 引擎决定这种变化的程度。

还有一个最后需要注意的事项。此事项仅适用于运行 Android 4.0 之前版本的设备。在这些版本中，用户最终控制其 TTS 设置。他们可以配置某些 TTS 设置，如果这样做，你的应用无法覆盖它们。图 16-7 显示了 Android 2.3 设备的“文本转语音设置”Activity。

如果用户选择“始终使用我的设置”，则配置的设置将覆盖你的应用所做的任何更改。在这种情况下，即使你的应用调用 setSpeechRate() 或 setLanguage()，TTS 也会使用用户的设置。你的应用能做的唯一操作是检查用户是否已替换默认值。如果是，TextToSpeech.areDefaultsEnforced() 将返回 true。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_403_0.png)

图 16-7：Android 4.0 之前设备的 TTS 设置屏幕。

## 试试看

“试用文本转语音”按钮允许你尝试所有 TTS 参数。以下是一些可以尝试的具体实验：

查看播报队列。Speak、Earcon 和 Silence 按钮各自会向队列中添加内容。要演示队列，首先选择一些要播报的文本。然后，多次点击这三个按钮，并聆听 TextToSpeech 逐个播报它们。你还可以通过查看底部的结果输出来了解各次点击何时被加入队列。

- 预录制语音：要听预录制语音，请从“要播报的文本”列表中选择“android”。当你点击 Speak 时，你会听到一个预录制的低音说“android”，而不是正常的合成语音。
- 停止播报：选择 (whatsandroid.txt) 来选择一些长文本进行播报。然后点击 Speak 按钮。在播报期间，停止播报按钮将被启用。如果你点击它，应用会在完成语句之前停止播报。
- 更改设置：通过点击 Parameters 菜单选项来更改 TextToSpeech 设置。测试更改音量、声像、speechRate、pitch 和文件合成。如果你勾选“文件合成”然后点击 Speak，应用会在 \sdcard\Android\data\root.gast.playground\tts 中输出一个 .wav 文件。

## 播放脚本

TextToSpeechDemo 将各种 TextToSpeech 方法调用组合在一起，以播报以下脚本：

- 1. 使用耳标音提醒用户。
- 2. 等待 1000 毫秒，让用户开始聆听。否则，信息会在没有停顿的情况下过早开始。
- 3. 播报信息。
- 4. 等待 500 毫秒。
- 5. 播报预录制语音，以使用作者的声音个性化播报。

播放此脚本的代码如清单 16-10 所示。所需的任何耳标音或预录制语音都是包含在应用资源中的 .wav 文件。





## 清单 16-10: 播放由耳标、静默、合成语音和预录语音组成的演示脚本

```java
private static final String LAST_SPOKEN = "lastSpoken";

private void playScript()
{
    Log.d(TAG, "started script");
    //setup
    //// to send back when saying the last phrase
    ////so the app can re-enable the "speak" button
    HashMap<String, String> lastSpokenWord = new HashMap<String, String>();
    lastSpokenWord.put(TextToSpeech.Engine.KEY_PARAM_UTTERANCE_ID, LAST_SPOKEN);

    ////add earcon
    final String EARCON_NAME = "*[tone]*";
    tts.addEarcon(EARCON_NAME, "*root.gast.playground*", R.raw.tone);
    ////add prerecorded speech
    final String CLOSING = "*[Thank you]*";
    tts.addSpeech(CLOSING, "*root.gast.playground*", R.raw.enjoytesapplication);

    ////pass in null to most of these because we do not want a callback to
    ////onDone
    tts.playEarcon(EARCON_NAME, TextToSpeech.QUEUE_ADD, null);
    tts.playSilence(1000, TextToSpeech.QUEUE_ADD, null);
    tts.speak(
        " Attention readers: Use the try button to experiment with' " +
        " Text to Speech. Use the diagnostics button to see ' " +
        " detailed Text to Speech engine information.",
        TextToSpeech.QUEUE_ADD, null);
    tts.playSilence(100, TextToSpeech.QUEUE_ADD, null);
    tts.speak(CLOSING, TextToSpeech.QUEUE_ADD, lastSpokenWord);
}
```

代码片段 TextToSpeechDemo.java

首先，playScript() 方法代码定义 lastSpokenWord 以保存语句 ID。如清单 16-11 所示的 onDone() 方法使用该 ID 来知道何时重新启用“Speak”按钮。对于其他语句，playScript() 为参数传递 null。不指定语句 ID 会导致 TextToSpeech 在这些语句结束时不调用 onDone()。

## 清单 16-11: onDone 重新启用视图

```java
private void onDone(final String utteranceId)
{
    Log.d(TAG, "utterance completed: " + utteranceId);
    runOnUiThread(new Runnable()
    {
        @Override
        public void run()
        {
            if (utteranceId.equals(LAST_SPOKEN))
            {
                setViewToDoneSpeaking();
            }
        }
    });
}
```

接下来，playScript() 为一个耳标和一个预录语音实例添加映射。耳标名为“tone1”，来源于 raw 目录中名为 tone 的资源 .wav 文件。语音名为“Thank you!”，引用名为 enjoytextappstation 的资源。

添加耳标和预录语音后，代码将音频添加到 TextToSpeech 队列。首先，它通过传递“tone1”名称调用 playEarcon() 来播放耳标。然后，它播放 1000 毫秒的静默。接下来，它带一些文本调用 speak()。这会导致 TextToSpeech 将文本转换为音频并播放。之后，应用再次播放静默，并通过向 speak() 传入“Thank you!”来结束预录语音的播放。

### 尝试一下

点击文本转语音“demo”按钮，然后点击 Speak 以听取脚本。

至此，您已考察了 TextToSpeech API 的两个部分：初始化和语音合成。您需要一些其他代码片段来创建可使用 TTS 的应用。清单 16-12 显示了 TextToSpeechDemo 的完整代码，其中包含您需要的其他代码。该代码执行以下操作：

- 在 onDestroy() 方法中调用 shutdown
- 在初始化期间使用各种对话框向用户说明正在发生的情况
- 根据应用是否正在语音合成，打开和关闭“Speak”按钮
- 在 TextToSpeech 初始化期间停用“Speak”按钮

## 清单 16-12: 演示初始化和使用 TTS 播放脚本

```java
public class TextToSpeechDemo extends Activity implements
TextToSpeech.OnInitListener
{
    private static final String TAG = "TextToSpeechDemo";
    private Button speak;
    private Button stopSpeak;
    private static final String LAST_SPOKEN = "lastSpoken";
```

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_406_0.png)

```java
private TextToSpeechInitializer ttsInit;
private TextToSpeech tts;

@Override
public void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.ttsdemo);
    hookButtons();
    init();
}

private void hookButtons()
{
    speak = (Button) findViewById(R.id.btn_speak);
    speak.setOnClickListener(new View.OnClickListener()
    {
        @Override
        public void onClick(View v)
        {
            setViewToWhileSpeaking();
            playScript();
        }
    });

    stopSpeak = (Button) findViewById(R.id.btn_stop_speak);
    stopSpeak.setOnClickListener(new View.OnClickListener()
    {
        @Override
        public void onClick(View v)
        {
            setViewToDoneSpeaking();
            tts.stop();
        }
    });
}

private void init()
{
    deactivateUI();
    ttsInit = new TextToSpeechInitializer(this, Locale.getDefault(), this);
}

@Override
public void onSuccessfulInit(TextToSpeech tts)
{
    Log.d(TAG, "successful init");
    this.tts = tts;
    activateUI();
    speechListener()
)
/**
 * set the TTS listener to call (@link #onDone(String)) depending on the
 * Build.VERSION.SDK_INT
 */
private void setTtsListener()
{
    if (Build.VERSION.SDK_INT >= 15)
    {
        int listenerResult =
            tts.setOnUtteranceProgressListener(new UtteranceProgressListener()
            {
                @Override
                public void onDone(String utteranceId)
                {
                    TextToSpeechDemo.this.onDone(utteranceId);
                }

                @Override
                public void onError(String utteranceId)
                {
                    Log.e(TAG, "TTS error");
                }

                @Override
                public void onStart(String utteranceId)
                {
                    Log.d(TAG, "TTS start");
                }
            });
        if (listenerResult != TextToSpeech.SUCCESS)
        {
            Log.e(TAG, "failed to add utterance progress listener");
        }
    }
    else
    {
        int listenerResult =
            tts.setOnUtteranceCompletedListener(
            new OnUtteranceCompletedListener()
            {
                @Override
                public void onUtteranceCompleted(String utteranceId)
                {
                    TextToSpeechDemo.this.onDone(utteranceId);
                }
            });
        if (listenerResult != TextToSpeech.SUCCESS)
        {
            Log.e(TAG, "failed to add utterance completed listener");
        }
    }
}

private void onDone(final String utteranceId)
{
    Log.d(TAG, "utterance completed: " + utteranceId);
    runOnUiThread(new Runnable()
    {
        @Override
        public void run()
        {
            if (utteranceId.equals(LAST_SPOKEN))
            {
                setViewToDoneSpeaking();
            }
        }
    });
}

@Override
public void onFailedToInit()
{
    DialogInterface.OnClickListener onClickOk = makeOnFailedToInitHandler();
    AlertDialog a =
        new AlertDialog.Builder(this).setTitle("Error")
        .setMessage("Unable to create text to speech")
        .setNeutralButton("OK", onClickOk).create();
    a.show();
}

@Override
public void onRequireLanguageData()
{
    DialogInterface.OnClickListener onClickOk =
        makeOnClickInstallDialogListener();
    DialogInterface.OnClickListener onClickCancel =
        makeOnFailedToInitHandler();
    AlertDialog a =
        new AlertDialog.Builder(this)
        .setTitle("Error")
        .setMessage(
            "Requires Language data to proceed, " +
            "would you like to install?")
        .setPositiveButton("OK", onClickOk)
        .setNegativeButton("Cancel", onClickCancel).create();
    a.show();
}

@Override
public void onWaitingForLanguageData()
{
    // either wait for install
    DialogInterface.OnClickListener onClickWait =
        makeOnFailedToInitHandler();
    DialogInterface.OnClickListener onClickInstall =
        makeOnClickInstallDialogListener();
}
```





```java
AlertDialog a =
    new AlertDialog.Builder(this)
    .setTitle("Info")
    .setMessage(
        "Please wait for the language data to finish" +
        " installing and try again.")
    .setNegativeButton("Wait", onClickWait)
    .setPositiveButton("Retry", onClickInstall).create();
    a.show();
}
```

```java
private DialogInterface.OnClickListener makeOnClickInstallDialogListener()
{
    return new DialogInterface.OnClickListener()
    {
        @Override
        public void onClick(DialogInterface dialog, int which)
        {
            ttsInit.installLanguageData();
        }
    };
}
```

```java
private DialogInterface.OnClickListener makeOnFailedToInitHandler()
{
    return new DialogInterface.OnClickListener()
    {
        @Override
        public void onClick(DialogInterface dialog, int which)
        {
            finish();
        }
    };
}
```

```java
private void playScript()
{
    Log.d(TAG, "started script");
    // setup
    // id to send back when saying the last phrase
    // so the app can re-enable the "speak" button
    HashMap<String, String> lastSpokenWord = new HashMap<String, String>();
    lastSpokenWord.put(TextToSpeech.Engine.KEY_PARAM_UTTERANCE_ID,
        LAST_SPOKEN);
    // add earcon
    final String EARCON_NAME = "tone1";
    tts.addEarcon(EARCON_NAME, "root.gaat.playground", R.raw.tone);
    // add prerecorded speech
    final String CLOSING = "Thank you";
    tts.addSpeech(CLOSING, "root.gast.playground",
        R.raw.enjoytestapplication);
```
## LISTING 16-12（续）

```java
// pass in null to most of these because we do not want a callback to
// onDone
tts.playEarcon(EARCON_NAME, TextToSpeech.QUEUE_ADD, null);
tts.playSilence(1000, TextToSpeech.QUEUE_ADD, null);
tts.speak("Attention readers: Use the try button to experiment with*"
    + "* Text to Speech. Use the diagnostics button to see *"
    + "detailed Text to Speech engine information.*",
    TextToSpeech.QUEUE_ADD, null);
tts.playSilence(500, TextToSpeech.QUEUE_ADD, null);
tts.speak(DIAGNOSTIC, TextToSpeech.QUEUE_ADD, lastSpokenWord);
}
```

```java
// activate and deactivate the UI based on various states
private void deactivateUI() {
    Log.d(TAG, "*deactivate ui*");
    // don't enable until the initialization is complete
    speak.setEnabled(false);
}

private void activateUI() {
    Log.d(TAG, "*activate ui*");
    speak.setEnabled(true);
}

public void setViewToWhileSpeaking() {
    stopSpeak.setVisibility(View.VISIBLE);
    speak.setVisibility(View.GONE);
}

public void setViewToDoneSpeaking() {
    stopSpeak.setVisibility(View.GONE);
    speak.setVisibility(View.VISIBLE);
}

@Override
protected void onDestroy() {
    if (tts != null) {
        tts.shutdown();
    }
    super.onDestroy();
}
```

## SPEECH RECOGNITION

使用语音识别 API 需要发送一个 Intent，其中包含在 RecognizerIntent 中定义的各种操作和额外数据。尽管代码从未实例化 RecognizerIntent，但本节仍将具有其常量的 Intent 称为 RecognizerIntent。RecognizerIntent 可以完成许多任务，本节描述了其各种用例。

此外，本节描述了一组六个类，用于演示和实现常见的语音识别方法：

- SpeechRecognizingActivity：用于处理 onActivityResult() 响应并执行其他样板代码的抽象 Activity。
- SpeechRecognizerUtil：包含常用语音识别方法。
- LanguageDetailsChecker：用于接收 RecognizerIntent.ACTION_GET_LANGUAGE_DETAILS 结果的 BroadcastReceiver。
- OnLanguageDetailsListener：LanguageDetailsChecker 在接收语言详细信息后调用的接口。
- SpeechRecognitionResultsActivity：处理在 PendingIntent 中接收识别结果的 Activity 示例。
- SayMagicWordDemo：使用语音识别和 TTS 的演示 Activity。

如果您的应用扩展了 SpeechRecognizerActivity 或使用了 SpeechRecognizerUtil 中的方法，那么应用的其余任务是配置适当的 RecognizerIntent、解释识别结果并处理任何错误。解释识别结果和创建完整语音命令的主题在第 17 章和第 18 章中介绍。第 19 章描述了除了使用按钮之外，帮助用户启动 RecognizerIntent 的不同方法。本章将向您展示如何让应用达到接收识别结果的阶段，从而帮助您入门。

### 初始化

在应用可以使用语音识别之前，它需要执行两项检查。首先，它需要检查设备是否支持语音识别。要进行检查，应用必须执行清单 16-13 中的代码。

### LISTING 16-13：检查设备是否支持语音识别

```java
public boolean isSpeechAvailable(Context context)
{
    PackageManager pm = context.getPackageManager();
    List<ResolveInfo> activities = pm.queryIntentActivities(
        new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH), 0);
boolean available = true;
if (activities.size() == 0)
{
    available = false;
}
return available;
}
```

其次，应用可以选择检查 Android 是否支持所需的语言。如果不支持，则无法修复。不幸的是，RecognizerIntent 使应用可以轻松设置语言，但无法检查 Android 是否支持某种语言。要执行语言检查，您的应用必须获取支持的语言列表，然后在列表与所需语言的 Locale 之间执行字符串匹配。

语言检查的第一部分是获取支持的语言列表和识别器的首选语言。为此，您的应用可以发送一个带有 RecognizerIntent.ACTION_GET_LANGUAGE_DETAILS 操作的 Intent。当应用未指定语言或不支持应用指定的语言时，识别器会使用首选语言。图 16-8 显示了某台设备上语言检查的输出。

语言检查使用异步调用和 BroadcastIntent。LanguageDetailsChecker 在接收到语言检查结果时通过回调 OnLanguageDetailsListener 来处理调用的异步特性。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_413_0.png)

图 16-8：ACTION_GET_LANGUAGE_DETAILS 输出

### LISTING 16-14：用于接收语言详细信息结果的 BroadcastReceiver

```java
public class LanguageDetailsChecker extends BroadcastReceiver
{
    private static final String TAG = "LanguageDetailsChecker";
    private List<String> supportedLanguages;
    private String languagePreference;
    private OnLanguageDetailsListener doAfterReceive;
    public LanguageDetailsChecker(OnLanguageDetailsListener doAfterReceive)
    {
        supportedLanguages = new ArrayList<String>();
        this.doAfterReceive = doAfterReceive;
    }

    @Override
    public void onReceive(Context context, Intent intent)
    {
        Bundle results = getResultExtras(true);
        if (results.containsKey(RecognizerIntent.EXTRA_LANGUAGE_PREFERENCE))
        {
            languagePreference =
                results.getString(RecognizerIntent.EXTRA_LANGUAGE_PREFERENCE);
        }
        if (results.containsKey(RecognizerIntent.EXTRA_SUPPORTED_LANGUAGES))
        {
            supportedLanguages =
                results.getStringArrayList(
                    RecognizerIntent.EXTRA_SUPPORTED_LANGUAGES);
        }

        if (doAfterReceive != null)
        {
            doAfterReceive.onLanguageDetailsReceived(this);
        }
    }

    public String matchLanguage(Locale toCheck)
    {
        String matchedLanguage = null;

        // String matchedLanguage = null;
        // modify the returned languages to look like the output from
        // Locale.toString()
        String targetLanguage = toCheck.toString().replace("_", "-");
        for (String supportedLanguage : supportedLanguages)
        {
            // use contains, so that partial matches are possible
            // for example, if the locale is
            // en-US-POSIX, it will still match en-US
            // and that if the target language is en, it will match something
            // like de-DE because language.contains(" + supportedLanguage);
            if ((targetLanguage.contains(supportedLanguage))
                || supportedLanguage.contains(targetLanguage))
            {
                matchedLanguage = supportedLanguage;
            }
        }

        return matchedLanguage;
    }

    /**
     * @return the supportedLanguages
     */
    public List<String> getSupportedLanguages()
    {
        return supportedLanguages;
    }
}
```





## 清单 16-14（续）

```
/**
 * @return the languagePreference
 */
public String getLanguagePreference()
{
    return languagePreference;
}

public String toString()
{
    StringBuilder sb = new StringBuilder();
    sb.append("Language Preference: ").append(getLanguagePreference())
        .append("\n");
    sb.append("Languages supported: ").append("\n");
    for (String lang : getSupportedLanguages())
    {
        sb.append(" * ").append(lang).append("\n");
    }
    return sb.toString();
}
}
```

清单 16-15 显示了 OnLanguageDetailsListener，它接收语言检查的结果。

## 清单 16-15：由 LanguageDetailsChecker 带语言数据调用

```
public interface OnLanguageDetailsListener
{
    public void onLanguageDetailsReceived(LanguageDetailsChecker data);
}
```

清单 16-16 显示了 SpeechRecognizingActivity.checkForLanguage() 方法，该方法用于检查语言支持。它执行以下操作：

- 定义 OnLanguageDetailsListener，它使用语言检查结果来判断设备是否支持某个区域设置。OnLanguageDetailsListener 将语言检查结果传递给抽象的 languageCheckResult() 方法。
- 创建 LanguageDetailsChecker 以接收语言检查结果并将其转发给 OnLanguageDetailsListener。
- 发送带有 RecognizerIntent.ACTION_GET_LANGUAGE_DETAILS 操作的 Intent，以供 LanguageDetailsChecker 接收。

## 清单 16-16：为给定区域设置执行语言检查

```
protected void checkForLanguage(final Locale language)
{
    OnLanguageDetailsListener andThen = new OnLanguageDetailsListener()
{
    @Override
    public void onLanguageDetailsReceived(LanguageDetailsChecker data)
    {
        // do a best match
        String languageToUse = data.matchLanguage(language);
        languageCheckResult(languageToUse);
    }
};
Intent detailsIntent = new Intent();
    RecognizerIntent.ACTION_GET_LANGUAGE_DETAILS);
    LanguageDetailsChecker checker = new LanguageDetailsChecker(andThen);
    sendOrderedBroadcast(detailsIntent, null, checker, null,
        Activity.RESULT_OK, null, null);
}
}
```

## 试试看

点击“试试语音”，然后选择“语言详情”菜单选项，以查看设备的输出。

该操作返回的“语言”并不完全符合任何标准。API 未指定这些“语言”字符串的格式。如图 16-8 所示，RecognizerIntent.GET_LANGUAGE_DETAILS 输出中的受支持语言格式混杂。它们倾向于遵循语言-国家格式，与 Locale.toString() 提供的非常相似，但并不完全相同。例如，语言列表包含 cmn-Hans-CN 和 Pig-latin 等字符串，这些字符串不符合任何标准。

这给你带来了一个问题。应用没有直接的方式来检查 Android 是否支持识别特定区域设置的语言。你的应用可以在 RecognizerIntent 中将 Locale.toString() 作为参数发送，以指定语言偏好。但是，如果你的应用向 Android 发送了它不支持的 Locale.toString()，识别器将只使用默认值。没有编程方式可以知道 Android 是使用默认值还是忽略了你的应用传入的 Locale.toString()。

幸运的是，Android 支持许多语言，因此 Google 很可能会支持你需要的语言。但是，它并不支持所有语言，例如冰岛语，其区域设置为 is_IS。在 Android 提供更多 API 之前，如果你的应用需要执行语言检查，则需要一些字符串匹配代码，例如清单 16-14 中的 matchLanguage() 方法。

## 试试看

在“试试语音”按钮中，使用“设置语言”菜单选项来测试不同的语言支持。你可以将语言更改为其他语言，例如 es-US。然后，你可以从预设列表中选择“Vamos a playa”并尝试说出该短语。此外，你可以使用“测试区域设置”菜单选项。它显示所有可用的区域设置，并将它们传递给 matchLanguage() 方法，以确定 Android 是否支持它们。

一旦应用检查了设备是否支持语音识别，并可选地检查了 Android 是否支持特定语言，它就可以使用语音识别了。下一节将描述如何通过发送 RecognizerIntent 来实现这一点。

## 使用 RecognizerIntent

要使用语音识别，应用必须创建并发送 RecognizerIntent。RecognizerIntent 类具有一组复杂的 extras 和操作，这些 extras 和操作仅在特定组合下有效。各种用途分为几个类别，涵盖三个可能的操作，每个操作都有其自身的 extras 用法。表 6-2 描述了 RecognizerIntent 中的三个可能操作。上一节介绍了 getLanguageDetails，本节将重点介绍其他两个操作。

## 表 16-3：RecognizerIntent 中使用的三种不同操作

| 操作 | 随同发送 | 描述 |
| :--- | :--- | :--- |
| RECOGNIZE_SPEECH | startActivityForResult() | 启动语音识别。 |
| WEB_SEARCH | startActivityForResult() | 启动语音识别，但允许 Android 对结果采取行动。通常，Android 决定执行网络搜索。 |
| GET_LANGUAGE_DETAILS | sendBroadcast() | 返回有关受支持和首选语言的一些信息。 |

要执行交互式语音识别并处理结果，应用可以使用 ACTION_RECOGNIZE_SPEECH。表 16-4 显示了相关的 extras。

## 表 16-4：ACTION_RECOGNIZE_SPEECH 的 extras

| 用途 | EXTRA |
| :--- | :--- |
| 如何收集 | PROMPT<br>SPEECH_INPUT_COMPLETE_SILENCE_LENGTH_MILLIS<br>SPEECH_INPUT_MINIMUM_LENGTH_MILLIS<br>SPEECH_INPUT_POSSIBLY_COMPLETE_SILENCE_LENGTH_MILLIS |
| 返回什么 | LANGUAGE_MODEL (必需)<br>LANGUAGE<br>MAX_RESULTS |
| 结果发送到哪里 | RESULTS_PENDINGINTENT<br>RESULTS_PENDINGINTENT_BUNDLE |
| 结果 | RESULTS<br>CONFIDENCE_SCORES |

要允许 Android 根据语音而不是应用采取行动，应用可以使用 ACTION_WEB_SEARCH。表 16-5 显示了相关的 extras。

## 表 16-5：ACTION_WEB_SEARCH 的 extras

| 用途 | EXTRA |
|---|---|
| 如何收集 | PROMPT<br>SPEECH_INPUT_COMPLETE_SILENCE_LENGTH_MILLIS<br>SPEECH_INPUT_MINIMUM_LENGTH_MILLIS<br>SPEECH_INPUT_POSSIBLY_COMPLETE_SILENCE_LENGTH_MILLIS |
| 返回什么 | LANGUAGE_MODEL (必需)<br>LANGUAGE<br>MAX_RESULTS<br>PARTIAL_RESULTS<br>ORIGIN |
| 结果发送到哪里 | WEB_SEARCH_ONLY |
| 结果 | RESULTS<br>CONFIDENCE_SCORES |

要执行语言详情检查（如前一节所述），应用可以使用 ACTION_GET_LANGUAGE_DETAILS。表 16-6 显示了相关的 extras。

## 表 16-6：ACTION_GET_LANGUAGE_DETAILS 的 extras

| 用途 | EXTRA |
|---|---|
| 如何收集 | (无) |
| 返回什么 | ONLY_RETURN_LANGUAGE_PREFERENCE |
| 结果发送到哪里 | (无) |
| 结果 | LANGUAGE_PREFERENCE<br>SUPPORTED_LANGUAGES |

表 16-4 和 16-5 中的“如何收集” extras 控制 Android 如何录制语音以及在执行此操作时向用户显示什么。“返回什么” extras 更改识别器返回的值。“结果发送到哪里” extras 确定谁接收结果。对于 ACTION_RECOGNIZE_SPEECH，extras 使开发者能够指定一个 PendingIntent 以接收识别结果。在 ACTION_WEB_SEARCH 中，应用可以选择强制 Android 将结果发送到网络浏览器。最后，应用使用“结果” extras 来提取数据，例如从 RecognizerIntent 返回的语音转文本内容。

## 语音录制过程

一旦应用发送 RecognizerIntent，Android 就会经历一个过程，显示对话框、录制音频并等待静音，以记录语音语句。如前所述，应用可以在 Intent 中使用 extras 来控制识别器执行此过程的某些方面。语音录制过程涉及以下步骤：

- 1. 应用发送 RecognizerIntent。
- 2. 用户等待最多几秒钟。
- 3. 语音提示对话框出现，带有可选提示。
- 4. 用户开始说话。
- 5. 应用录制，直到经过最短时间并且听到足够长的静音。
- 6. 语音提示对话框变为“工作中”，而应用与 Google 服务器通信。
- 7. 如果发生错误，设备会发出蜂鸣声、振动，并显示三个重试对话框中的一个。
- 8. Android 通过 onActivityResult() 将结果返回给应用。

影响语音录制的 extras 有几个类别：

- > 提示：调整用户在第一个提示中看到的词语。如图 16-9 所示，左侧的提示显示“Speak: My android and I went to the store.”。要设置提示，请设置以下 extra：
- > > PROMPT：要放入语音提示对话框中的文本。

- > 时序：识别器根据其听到的静音量和最小录制时间参数来确定何时停止录制。如图 16-9 所示，“工作中”提示显示了用户随时间录制的波形图片。中间的水平线在用户说话时是颠簸的，在静音时是平坦的。通常，应用不会更改时序参数。如果需要更改，应用可以设置以下 extras：
- > > MINIMUM_LENGTH：无论识别器听到多少静音，都控制其录制的最短时间。图 16-9 中的框 1 显示了最短时间。
- > > COMPLETE_SILENCE_LENGTH：识别器停止录制所需的静音量。如图 16-9 所示，在框 2 期间有静音，但不足以停止录制，直到框 3 期间。
- > > POSSIBLY_COMPLETE_SILENCE_LENGTH：识别器考虑停止录制所需的静音量。此 extra 的工作方式与 COMPLETE_SILENCE_LENGTH 类似。如果你的应用同时指定两个值，识别器将使用较小的值作为所需的静音量。





错误：可能会发生各种错误。图 16-9 显示了 Android 出现错误时显示的对话框。各种错误为“无匹配项”、“未检测到语音”和“连接问题”。这些条件都会返回 resultCode 为 0，而成功执行则返回 resultCode 为 RESULT_OK。Android 不会返回 RecognizerIntent 文档中引用的错误代码。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_420_0.png)

图 16-9：显示以四种可能结果结束的语音对话流程的图表

## 配置和处理结果

除了配置识别器如何录制语音之外，您的应用还可以指定识别器应如何解释录制的语音以及应返回什么内容。可能的额外参数如下：

- LANGUAGE_MODEL：必需的额外参数，其值为 LANGUAGE_MODEL_FREE_FORM 或 LANGUAGE_MODEL_WEB_SEARCH。每个值都会导致识别器使用特定的“语言模型”。

使用任一语言模型的结果非常相似，识别器可以使用任一选项识别任何语音。但是，返回的可能语音转文本转换及其顺序会略有不同。

- 每种语言模型最适合识别某种说话方式的词汇。您应选择最符合用户在应用中说话方式的模型。Android 的语音输入文档建议，自由格式用于听写，网络搜索用于较短的搜索类短语。（http://developer.android.com/resources/articles/speech-input.html）

- LANGUAGE：语音字符串或 Locale.toString()。

- MAX_RESULTS：要返回的可能语音转文本转换的最大数量。

当用户完成识别时，识别器会在包含两个可能额外参数的 Intent 中返回一些结果：

- RESULTS：一个 ArrayList<String>，包含表示可能语音转文本转换的字符串。它按识别置信度降序列出字符串。例如，如果你说“next step”，结果可能包含以下内容：“next step, next steps, next stat, next that, next best, nah that, yes that, neck that, next that。”正确的转换恰好排在第一位，其他可能性随之而来。另外，如果您的应用设置了 RESULTS_PENDINGINTENT，且 RESULTS 额外参数为空，则表示识别失败。

- CONFIDENCE_SCORES：一个可选的 float []，范围从 0.0 到 1.0 或 -1.0，表示识别置信度。每个值都对应 RESULTS 数组中相同数组位置的语音转文本转换。值为 0 表示置信度低，1.0 表示置信度高。如果值为 -1，则表示置信度值不可用。置信度值有助于应用在无法理解用户语句时决定如何响应。例如，如果置信度分数较低且可能的转换与任何预期值都不匹配，可能表明应用未理解。如果置信度分数较高且可能的转换不匹配，可能表明用户说错了。两者都暗示不同的应用响应。第 19 章将详细介绍如何使用置信度分数。

## RecognizerIntent 用例

根据应用计划如何处理结果，可以以三种方式使用 RecognizerIntent。要激活不同的用例，应用使用动作类型的组合以及可能超出已描述的常见参数的其他额外参数。

用例 1 是将结果返回到调用 Activity 的 onActivityResult() 方法。

这是一个基本用例，Activity 发送 RecognizerIntent 并接收结果。清单 16-17 显示了构建带有两个额外参数（LANGUAGE_MODEL 和 PROMPT）的 Intent 的代码。

### 清单 16-17：创建典型的 RecognizerIntent

```
public static Intent getSimpleRecognizerIntent(String prompt)
{
    Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
    intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
            RecognizerIntent.LANGUAGE_MODEL_WEB_SEARCH);
    intent.putExtra(RecognizerIntent.EXTRA_PROMPT, prompt);
    return intent;
}
```

用例 2 是使用 PendingIntent 处理结果。

通常，识别器将结果返回给 startActivityForResult() 的调用者。但是，应用可以让识别器随 PendingIntent 一起发送结果。为此，应用设置以下额外参数：

- RESULTS_PENDINGINTENT：识别器随识别结果一起发送的 PendingIntent。
- RESULTS_PENDINGINTENT_BUNDLE：包含随 PendingIntent 一起传递的其他额外参数的 Bundle。如果应用设置了此额外参数，Intent 的接收器将接收识别结果额外参数以及 Bundle 的内容。

使用 PendingIntent 可能很有用，例如处理显示搜索查询结果。在此场景中，您的应用将启动带有 PendingIntent 的 RecognizerIntent，该 PendingIntent 会启动另一个 Activity。另一个 Activity 将解释识别结果并显示匹配的数据库条目列表。

清单 16-18 和 16-19 展示了如何使用 PendingIntent 接收并显示识别结果。清单 16-18 中的代码配置了名为 intentToSend 的 RecognizerIntent，以随名为 WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT 的额外参数内的数据一起发送 PendingIntent。

### 清单 16-18：配置 PendingIntent 以接收识别结果及另一个额外参数

```
Intent pendingIntentSource =
    new Intent(this, SpeechRecognitionResultsActivity.class);
PendingIntent pi =
    PendingIntent.getActivity(this, 0, pendingIntentSource, 0);
Bundle extraInfoBundle = new Bundle();
// pass in what you are trying to say so the results activity can
// show it
extraInfoBundle
    .putString(
    SpeechRecognitionResultsActivity.
    WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT,
    whatYouAreTryingToSay.getText().toString());
```

### 清单 16-18（续）

```
// set the variables in the intent this is sending
intentToSend.putExtra(RecognizerIntent.EXTRA_RESULTS_PENDINGINTENT, pi);
intentToSend.putExtra(
    RecognizerIntent.EXTRA_RESULTS_PENDINGINTENT_BUNDLE,
    extraInfoBundle);
```

清单 16-19 中的代码是一个 Activity，用于接收 Intent 并显示识别结果和 WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT 值。如果传入的 Intent 不包含 EXTRA_RESULTS，则 Activity 会报告错误对话框。

图 16-10 显示了运行代码的可能结果。

### 清单 16-19：接收 PendingIntent 并显示其内容的 Activity

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_423_0.png)

```
public class SpeechRecognitionResultsActivity extends Activity
{
    private static final String TAG = "SpeechRecognitionResultsActivity";

    /**
     * for passing in the input
     */
    public static String WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT =
            "WHAT_YOU_ARE_TRYING_TO_SAY_INPUT";

    private ListView log;

    private TextView resultsSummary;

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.speechrecognition_result);
        Log.d(TAG, "SpeechRecognition Pending intent received");
        hookButtons();
        init();
    }

    private void hookButtons()
    {
        log = (ListView) findViewById(R.id.lv_resultlog);
        resultsSummary = (TextView) findViewById(R.id.tv_speechResultsSummary);
    }

    private void init()
    {
        if (getIntent() != null)
        {
            if (getIntent().hasExtra(WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT))
            {
                String whatSayFromIntent =
                getIntent().getStringExtra(
                    WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT);
                resultsSummary.setText(whatSayFromIntent);
            }

            if (getIntent().hasExtra(RecognizerIntent.EXTRA_RESULTS))
            {
                List<String> results =
                getIntent().getStringArrayListExtra(
                RecognizerIntent.EXTRA_RESULTS);
                ArrayAdapter<String> adapter =
                new ArrayAdapter<String>(this,
                R.layout.speechrecursivity_listitem,
                R.id.tv_speech_activity_result, results);
                log.setAdapter(adapter);
            }
            else
            {
                // if RESULT_EXTRA is not present, the recognition had an
                // error.
                DialogInterface.OnClickListener onClickFinish =
                new DialogInterface.OnClickListener()
                {
                @Override
                public void onClick(DialogInterface dialog,
                int which)
                {
                finish();
                }
                };

                AlertDialog a =
                new AlertDialog.Builder(this)
                .setTitle(
                getResources().getString(
                R.string.d_info)
                .setMessage(
                getResources()
                .getString(
                R.string.
                speechRecognitionFailed))
                .setPositiveButton(
                getResources().getString(R.string.d_ok),
                onClickFinish).create();
                a.show();
            }
        }
    }
}
```





用例 3 是让 Android 设备决定如何处理结果。很可能，它会决定启动网络搜索。

你的应用可以基于识别结果，使用 ACTION_WEB_SEARCH 操作而非 ACTION_RECOGNIZE_SPEECH 操作，指示 Android 发起其选择的操作。通常，识别器会携带识别出的语音将用户发送到网络浏览器。然而，Android 文档指出它可能会“触发另一种类型的操作”。你的应用可以通过包含 WEB_SEARCH_ONLY 额外项来禁用其他操作，并强制用户进入网络浏览器。

Android 确实会根据用户说的话触发其他操作。例如，如果用户说“e-mail programming is fun”，Android 会打开一个带有文本“programming is fun”的电子邮件提示。如果用户只说“programming is fun”，Android 会将“programming is fun”发送到网络浏览器。图 16-11 显示了这两种结果。

你可以在 ACTION_WEB_SEARCH 中使用一些其他额外项。如果你设置了 ORIGIN 字段，识别器会将该值作为引用 URL 包含在生成的 HTML 请求中。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_425_0.png)

图 16-10：显示在 PendingIntent 中发送的识别结果

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_425_1.png)

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_425_2.png)

图 16-11：执行 ACTION_WEB_SEARCH 时的两个结果，分别对应说出“e-mail programming is fun”（左）或“Programming is fun”（右）。

你还可以设置 PARTIAL_RESULTS 额外项，希望在用户说话时获得部分结果。然而，它可能在所有情况下都不起作用，因为正如 Android 文档所述：“服务器在某些或所有情况下可能会忽略对部分结果的请求。”根据我的经验，服务器经常会忽略。

总之，通过使用这三个用例，应用可以对识别结果的处理方式有一定控制。使用典型用例时，Activity 会发送 RecognizerIntent 并自行处理结果。然而，应用也可以通过指定一个 PendingIntent 并使用 ACTION_WEB_SEARCH 将结果转发给 Android。下一节将介绍一些帮助你实现这些用例的代码。

## 试试看

使用“试试语音”按钮调整各种参数，并观察 Android 识别你的语音的准确程度。以下是一些可以尝试的实验：

- 难以识别的短语：尝试选择“Cumin seeds”或“It’s not easy to wreck a nice beach”预设，然后尝试说出这些词。观察结果与你说的内容匹配的程度。
- 时序：尝试设置三个时序参数，查看它允许你暂停语音的时间以及语音录音持续的时间。
- 网络搜索：在设置中勾选“网络搜索”。然后说些什么。
- PendingIntent：勾选“结果的 Pending intent”。然后说些什么，并观察识别器如何启动另一个 Activity 来显示结果。

## 实现

执行语音识别需要大量样板代码。本节描述了你在两个类中需要的可复用代码。SpeechRecognizingActivity 和 SpeechRecognitionUtil 结合了本节描述的各个部分，以构建一个可复用库。另外，SayTheMagicWordDemo 演示了如何使用这些新类。

SpeechRecognitionUtil 包含常见的语音识别相关方法，例如初始化。SpeechRecognizingActivity 是一个抽象类，用于执行初始化、发送 RecognizerIntent，并从识别结果中提取数据。

使用这两个类的最简单方法是扩展 SpeechRecognizingActivity。如果你的应用可以这样做，几乎所有样板代码都将位于抽象类中。如果不能，你的应用可以将 SpeechRecognizingActivity 用作模板。

## 语音识别与语音合成 Activity

如果你的应用需要使用语音识别和 TTS，它可以扩展 SpeechRecognizingAndSpeakingActivity，该类扩展 SpeechRecognizingActivity 以包含 TTS。如果需要，它还会在初始化期间处理提示用户。本书的源代码包含这个方便的类供你使用。

清单 16-20 包含 SpeechRecognitionUtil 的一部分。除了其他便捷方法外，它还有两个用于初始化的方法。isSpeechAvailable() 确定设备是否支持语音。getLanguageDetails() 发送带有 ACTION_GET_LANGUAGE_DETAILS 操作的 Intent，并使用结果回调到 OnLanguageDetailsListener 实现。

## 清单 16-20：包含一些常见语音识别方法的实用类

```
public class SpeechRecognitionUtil
{
/**
* checks if the device supports speech recognition
* at all
*/
public static boolean isSpeechAvailable(Context context)
{
PackageManager pm = context.getPackageManager();
List<ResolveInfo> activities = pm.queryIntentActivities(
new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH), 0);
boolean available = true;
if (activities.size() == 0)
available = false;
return available;
}
/**
* collects language details and returns result to andThen
*/
public static void getLanguageDetails(Context context,
OnLanguageDetailsListener andThen)
{
Intent recognizerIntent = new Intent(
RecognizerIntent.ACTION_GET_LANGUAGE_DETAILS);
LanguageDetailsChecker checker = new LanguageDetailsChecker(andThen);
context.sendOrderedBroadcast(detailsIntent, null, checker, null,
Activity.RESULT_OK, null, null);
}
}
```

清单 16-21 包含抽象 SpeechRecognizingActivity 类。它有四个方法是扩展类必须实现的，用于处理初始化和接收识别结果时的各种回调。它还有两个方法是扩展类可以调用的。

在初始化期间，SpeechRecognizingActivity 在 onCreate() 中执行语音可用性检查。如果设备不支持语音识别，SpeechRecognizingActivity 会调用 speechNotAvailable()。如果扩展的 Activity 通过 checkForLanguage() 方法请求语言检查，SpeechRecognizingActivity 会带着结果调用 languageCheckResult()。

在执行期间，SpeechRecognizingActivity 提供一个 recognize() 方法来发送传入的 RecognizeIntent。使用 recognize() 可确保 onActivityResult() 能够正确处理识别结果。当 onActivityResult() 接收到识别结果时，它要么带着结果调用 receiveWhatWasHeard()，要么在出现识别问题时调用 recognitionFailure()。

SpeechRecognizingActivity 还提供了使用 SpeechRecognizer 而非 RecognitionIntent 进行直接语音识别的不同方法。下一节将描述如何使用这些方法。

## 清单 16-21：处理常见语音识别过程的抽象 Activity

```
public abstract class SpeechRecognizingActivity extends Activity implements RecognitionListener
{
    private static final String TAG = "SpeechRecognizingActivity";

    /**
     * code to identify return recognition results
     */
    public static final int VOICE_RECOGNITION_REQUEST_CODE = 1234;

    public static final int UNKNOWN_ERROR = -1;

    private SpeechRecognizer recognizer;

    // private VoiceAction active;

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);

        boolean recognizerIntent =
                SpeechRecognizer.isSpeechAvailable(this);
        if (!recognizerIntent)
        {
            speechNotAvailable();
        }
        boolean direct = SpeechRecognizer.isRecognitionAvailable(this);
        if (!direct)
        {
            directSpeechNotAvailable();
        }
    }
}
```

## 清单 16-21（续）

```
protected void checkForLanguage(final Locale language)
{
    OnLanguageDetailsListener andThen = new OnLanguageDetailsListener()
    {
        @Override
        public void onLanguageDetailsReceived(LanguageDetailsChecker data)
        {
            // do a best match
            String languageToUse = data.matchLanguage(language);
            languageCheckResult(languageToUse);
        }
    };
    SpeechRecognitionUtil.getLanguageDetails(this, andThen);
}
/**
 * execute the RecognizerIntent, then call
 * {@link #receiveWhatWasHeard(List, List)} when done
 */
public void recognize(Intent recognizerIntent)
{
    startActivityForResult(recognizerIntent,
            VOICE_RECOGNITION_REQUEST_CODE);
}
/**
 * Handle the results from the RecognizerIntent.
 */
@Override
protected void
onActivityResult(int requestCode, int resultCode, Intent data)
{
    if (requestCode == VOICE_RECOGNITION_REQUEST_CODE)
    {
        if (resultCode == RESULT_OK)
        {
            List<String> heard =
                    data.getStringArrayListExtra
                    (RecognizerIntent.EXTRA_RESULTS);
            float[] scores =
                    data.
                    getFloatArrayExtra
                    (RecognizerIntent.EXTRA_CONFIDENCE_SCORES);
        if (heard != null)
        {
            for (int i = 0; i < heard.size(); i++)
            {
                Log.d(TAG, i + ": " + heard.get(i));
            }
        }
        else
        {
            for (int i = 0; i < heard.size(); i++)
```




```java
(
    Log.d(TAG, i + " : " + heard.get(i) + " score: " + scores[i]);
})
receiveWhatWasHeard(heard, scores);
else
{
    Log.d(TAG, "error code: " + resultCode);
    recognitionFailure(UNKNOWN_ERROR);
}
super.onActivityResult(requestCode, resultCode, data);
}
```

```java
/**
 * called when speech is not available on this device, and when
 * {@link #recognize(Intent)} will not work
 */
abstract protected void speechNotAvailable();
```

```java
/**
 * called when {@link SpeechRecognizer} cannot be used on this device and
 * {@link #recognizeDirectly(Intent)} will not work
 */
abstract protected void directSpeechNotAvailable();
```

```java
/**
 * call back the result from {@link #checkForLanguage(Locale)}
 * @param languageToUse
 * the language string to use or null if failure
 */
abstract protected void languageCheckResult(String languageToUse);
```

```java
/**
 * result of speech recognition
 * @param heard
 * possible speech to text conversions
 * @param confidenceScores
 * the confidence for the strings in heard
 */
abstract protected void receiveWhatWasHeard(List<String> heard,
        float[] confidenceScores);
```

```java
/**
 * @param code
 * If using {@link #recognizeDirectly(Intent)} it will be
 * the error code from {@link SpeechRecognizer}
 * if using {@link #recognize(Intent)}
 * it will be {@link #UNKNOWN_ERROR}.
 */
abstract protected void recognitionFailure(int errorCode);
```

## 清单 16-21（续）

```java
//direct speech recognition methods follow

/**
 * Uses {@link SpeechRecognizer} to perform recognition and then calls
 * {@link #receiveWhatWasHeard(List, float[])} with the results <br>
 * check {@link SpeechRecognizer#isRecognitionAvailable(Context)} before
 * calling this method otherwise if it isn't available the code will report
 * an error
 */
public void recognizeDirectly(Intent recognizerIntent)
{
    // SpeechRecognizer requires EXTRA_CALLING_PACKAGE, so add it if it's not
    // here
    if (recognizerIntent.hasExtra(RecognizerIntent.EXTRA_CALLING_PACKAGE))
    {
        recognizerIntent.putExtra(RecognizerIntent.EXTRA_CALLING_PACKAGE,
                "com.dummy");
    }
    SpeechRecognizer recognizer = getSpeechRecognizer();
    recognizer.startListening(recognizerIntent);
}

@Override
public void onResults(Bundle results)
{
    Log.d(TAG, "full results");
    receiveResults(results);
}

@Override
public void onPartialResults(Bundle partialResults)
{
    Log.d(TAG, "partial results");
    receiveResults(partialResults);
}

/**
 * common method to proceed any results bundle from {@link SpeechRecognizer}
 */
private void receiveResults(Bundle results)
{
    if (results != null)
    {
        // results.containsKey(SpeechRecognizer.RESULTS_RECOGNITION)
        {
            List<String> heard =
                    results.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION);
            Float[] scores =
                    results.getFloatArray(SpeechRecognizer.CONFIDENCE_SCORES);
            receiveWhatWasHeard(heard, scores);
        }
    }
}
```

```java
@Override
public void onError(int errorCode)
{
    recognitionFailure(errorCode);
}

/**
 * stop the speech recognizer
 */
@Override
protected void onPause()
{
    if (getSpeechRecognizer() != null)
    {
        getSpeechRecognizer().stopListening();
        getSpeechRecognizer().cancel();
        getSpeechRecognizer().destroy();
    }

    super.onPause();
}

/**
 * lazy initialize the speech recognizer
 */
private SpeechRecognizer getSpeechRecognizer()
{
    if (recognizer == null)
    {
        recognizer = SpeechRecognizer.createSpeechRecognizer(this);
        recognizer.setRecognitionListener(this);
    }

    return recognizer;
}

// other unused methods from RecognitionListener...
}
```

代码片段 SpeechRecognizingActivity.java

清单 16-22 展示了 SayMagicWordDemo，它同时使用了 TTS 和语音识别。它包含与 TextToSpeechDemo 类似的代码，只不过不是播放脚本，而是 Activity 录制语音并向用户说出回复。

该类扩展了 SpeechRecognizingActivity。因此，大部分语音识别细节都在 SpeechRecognizingActivity 中。要执行语音识别，acquireGuess() 方法会配置一个 Intent 并调用 recognize() 来发送它。然后，SpeechRecognizingActivity 会带着结果调用 receiveWhatWasHeard()。receiveWhatWasHeard() 通过执行一个简单的 if 语句来处理识别结果。

在 SayMagicWordDemo 中，TTS 和语音识别有一个简单的交互。通过激活和停用 Speak 按钮，SayMagicWordDemo 不允许语音识别在 TTS 说完话之前启动。如果应用同时使用 TTS 和语音识别，这是一个重要的功能，因为这可能导致应用自说自话。

## 清单 16-22：使用 TTS 和语音识别的演示 Activity

```java
public class SayMagicWordDemo extends SpeechRecognizingActivity implements
        TextToSpeech.StartupListener
{
    private static final String TAG = "SayMagicWordDemo";
    private Button speak;
    private TextToSpeechInitializer ttsInit;
    private TextToSpeech tts;

    @Override
    public void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.magicworddemo);
        hookButtons();
        init();
    }

    private void hookButtons()
    {
        speak = (Button) findViewById(R.id.btn_speak);
        speak.setOnClickListener(new View.OnClickListener()
        {
            @Override
            public void onClick(View v)
            {
                acquireGps();
            }
        });
    }

    private void init()
    {
        deactivateUi();
        ttsInit = new TextToSpeechInitializer(this, Locale.getDefault(), this);
    }

    @Override
    public void onSuccessfulInit(TextToSpeech tts)
    {
        Log.d(TAG, "successful init");
        this.tts = tts;
        activateUi();
        setTtsListener();
    }

    /**
     * set the TTS listener to call {@link #onDone(String)} depending on the
     * * Build.Version
     */
```

```java
private void setTtsListener() {
    final SayMagicWordDemo callWithResult = this;
    if (Build.VERSION.SDK_INT >= 15)
    {
        int listenerResult =
            tts.setOnUtteranceProgressListener(
                new UtteranceProgressListener()
                {
                    @Override
                    public void onDone(String utteranceId)
                    {
                        callWithResult.onDone(utteranceId);
                    }

                    @Override
                    public void onError(String utteranceId)
                    {
                        Log.e(TAG, "TTS error");
                    }

                    @Override
                    public void onStart(String utteranceId)
                    {
                        Log.d(TAG, "TTS start");
                    }
                });
        if (listenerResult != TextToSpeech.SUCCESS)
        {
            Log.e(TAG, "failed to add utterance progress listener");
        }
    }
    else
    {
        int listenerResult =
            tts.setOnUtteranceCompletedListener(
                new OnUtteranceCompletedListener()
                {
                    @Override
                    public void onUtteranceCompleted(String utteranceId)
                    {
                        callWithResult.onDone(utteranceId);
                    }
                });
        if (listenerResult != TextToSpeech.SUCCESS)
        {
            Log.e(TAG, "failed to add utterance completed listener");
        }
    }
}
public void onDone(String utteranceId)
{
```

## 清单 16-22（续）

```java
Log.d(TAG, "utterance completed: " + utteranceId);
runOnUiThread(new Runnable()
{
    @Override
    public void run()
    {
        activateUi();
    }
});

@Override
public void onFailedToInit()
{
    DialogInterface.OnClickListener onClickOk =
        makeOnFailedToInitHandler();
    AlertDialog a =
        new AlertDialog.Builder(this)
        .setTitle("Error")
        .setMessage("Unable to create text to speech")
        .setNeutralButton("OK", onClickOk).create();
    a.show();
}

@Override
public void onRequireLanguageData()
{
    DialogInterface.OnClickListener onClickOk =
        makeOnClickInstallDialogListener();
    DialogInterface.OnClickListener onClickCancel =
        makeOnFailedToInitHandler();
    AlertDialog a =
        new AlertDialog.Builder(this)
        .setTitle("Error")
        .setMessage("Requires Language data to proceed, " +
            "would you like to install?")
        .setPositiveButton("OK", onClickOk)
        .setNegativeButton("Cancel", onClickCancel).create();
    a.show();
}

@Override
public void onWaitingForLanguageData()
{
    // either wait for install
    DialogInterface.OnClickListener onClickWait =
        makeOnFailedToInitHandler();
    DialogInterface.OnClickListener onClickInstall =
        makeOnClickInstallDialogListener();

    AlertDialog a =
        new AlertDialog.Builder(this)
```




```java
.setTitle("Info")
.setMessage(
    "Please wait for the language data " +
    "to finish installing and try again.")
.setNegativeButton("Wait", onClickWait)
.setPositiveButton("Retry", onClickInstall).create();
a.show();
```

```java
private DialogInterface.OnClickListener makeOnClickInstallDialogListener()
{
    return new DialogInterface.OnClickListener()
    {
        @Override
        public void onClick(DialogInterface dialog, int which)
        {
            ttsInit.installLanguageData();
        }
    };
}
```

```java
private DialogInterface.OnClickListener makeOnFailedToInitHandler()
{
    return new DialogInterface.OnClickListener()
    {
        @Override
        public void onClick(DialogInterface dialog, int which)
        {
            finish();
        }
    };
}
```

```java
private void acquireGuess()
{
    Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
    intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
    RecognizerIntent.LANGUAGE_MODEL_WEB_SEARCH);
    intent.putExtra(RecognizerIntent.EXTRA_PROMPT,
    "What is the magic word?");
    recognize(intent);
}
```

## 清单 16-22（续）

```java
public void speechNotAvailable()
{
    DialogInterface.OnClickListener onClickOk =
    makeOnFailedToInitHandler();
    AlertDialog a =
    new AlertDialog.Builder(this)
    .setTitle("Error")
    .setMessage(
    "This device does not support " +
    "speech recognition. Click ok to quit.")
    .setPositiveButton("Ok", onClickOk).create();
}

@Override
protected void directSpeechNotAvailable()
{
    // not using it
}

protected void languageCheckResult(String languageToUse)
{
    // not used
}

/**
 * determine if the user said the magic word and speak the result
 */
protected void receiveWhatWasHeard(List<String> heard,
        float[] confidenceScores)
{
    String magicWord = "tree";
    String mostLikelyThingHeard = heard.get(0);
    String message = "";
    if (mostLikelyThingHeard.equals(magicWord))
    {
        message =
                "Correct! You said the magic word: " + mostLikelyThingHeard;
    }
    else
    {
        message = "Wrong! The magic word is not: " + mostLikelyThingHeard;
    }

    AlertDialog a =
            new AlertDialog.Builder(this).setTitle("Result")
                    .setMessage(message).setPositiveButton("Ok", null)
                    .create();
    a.show();

    deactivateUi();
    HashMap<String, String> params = new HashMap<String, String>();
    params.put(TextToSpeech.Engine.KEY_PARAM_UTTERANCE_ID, "anyid");
    tts.speak(message, TextToSpeech.QUEUE_ADD, params);
}

protected void recognitionFailure(int errorCode)
{
    AlertDialog a =
            new AlertDialog.Builder(this)
                    .setTitle("Error")
                    .setMessage(
    SpeechRecognitionUtil
    .diagnoseErrorCode(errorCode)
    .setPositiveButton("OK", null).create();
a.show();
}

// activate and deactivate the UI based on various states
private void deactivateUi()
{
    Log.d(TAG, "deactivate ui");
    // don't enable until the initialization is complete
    speak.setEnabled(false);
}

private void activateUi()
{
    Log.d(TAG, "activate ui");
    speak.setEnabled(true);
}

@Override
protected void onDestroy()
{
    tts.shutdown();
    super.onDestroy();
}
}
```

至此，本章已介绍如何使用 `recognize()` 方法发送 `RecognizerIntent`。使用语音识别的另一种方法是使用 `SpeechRecognizer` 类而不是 `RecognizerIntent`。除了支持 `RecognizerIntent` 之外，本节刚才描述的代码还通过 `recognizeDirectly()` 方法支持另一种 `SpeechRecognizer` 方法。下一节将详细介绍如何使用它，以及 `SpeechRecognizingActivity` 用于实现 `recognizeDirectly()` 方法的代码。

## 使用 SpeechRecognizer 进行直接语音识别

前几节讨论了如何发送 `RecognizerIntent` 来执行语音识别。发送 `RecognizerIntent` 简化了你需要编写的代码，因为它将语音识别过程委托给接收 `Activity`。但是，对于某些应用来说，此过程可能不够。

或者，应用可以使用 `SpeechRecognizer` API 来访问较低级别的信息，并在设备执行语音识别时获得更严格的控制。本书将使用该 API 称为“直接语音识别”。

特别是，直接语音识别在以下情况很有用：

- 你希望在录制语音时显示不同的对话框或不显示对话框。
- 你希望应用在识别进行时做出响应。
- 你希望应用在用户做其他事情时在后台运行语音识别。
- 你希望更好地诊断语音识别器的错误。
- 你希望访问语音处理的一些低级别详细信息。

### 试试看

在“试试语音”屏幕中，你可以通过在“语音参数”菜单选项中打开“使用 SpeechRecognizer”参数来尝试 `SpeechRecognizer`。你可以看到 `SpeechRecognizer` 给出的输出与发送 `RecognizerIntent` 相同。一个可见的区别是，应用不是显示对话框，而是弹出一个 toast 来提醒用户语音识别正在进行。

要使用 `SpeechRecognizer`，应用需要执行几个步骤。前一节所示的清单 16-21 展示了 `SpeechRecognizingActivity` 如何执行此操作。必要步骤如下。

### 设置：

- 通过调用 `SpeechRecognizer.isRecognitionAvailable()` 检查 `SpeechRecognizer` 是否可用。
- 通过调用 `SpeechRecognizer.createSpeechRecognizer()` 创建 `SpeechRecognizer`。
- 使用完毕后销毁 `SpeechRecognizer`。
- 设置 `RecognitionListener`。

### 执行：

- 设置 `recognizerIntent.EXTRA_CALLING_PACKAGE`。
- 使用配置好的 `RecognizerIntent` 调用 `startListening()`。
- 可选：提醒用户语音识别正在进行。

设置的第一部分是使用 `SpeechRecognizer.createSpeechRecognizer()` 创建 `SpeechRecognizer` 对象。`SpeechRecognizingActivity` 创建一个 `SpeechRecognizer` 并维护单个实例。它还在 `onPause()` 期间清理该对象。

设置的第二部分是检查设备是否支持使用 `SpeechRecognizer`。为此，应用需要调用 `SpeechRecognizer.isRecognitionAvailable()`。该方法检查应用是否可以响应 `RecognitionService.SERVICE_INTERFACE` 操作。此操作不同于应用在发送 `RecognizerIntent` 之前需要检查的 `ACTION_RECOGNIZE_SPEECH` 操作。通常，如果设备支持 `ACTION_RECOGNIZE_SPEECH`，它也将支持 `RecognitionService.SERVICE_INTERFACE`。Google Voice 和其他语音识别器都支持两者。但是，用户可能会激活一个不支持其中之一的语音识别器。

`SpeechRecognizingActivity` 在 `onCreate()` 期间检查 `ACTION_RECOGNIZE_SPEECH` 时会调用 `SpeechRecognizer.isRecognitionAvailable()`。如果失败，它会调用 `directSpeechNotAvailable()`。

要执行 `SpeechRecognizer`，应用注册一个 `RecognitionListener` 并使用配置好的 `recognizerIntent` 调用 `startListening()`。应用可以通过设置各种可用的 extras（如前一节所述的 `EXTRA_SPEECH_INPUT_MINIMUM_LENGTH_MILLIS`）来配置 `RecognizerIntent`。

当 `SpeechRecognizer` 收集语音时，它会通过各种回调调用 `RecognitionListener`。这些回调让你的应用可以访问低级别详细信息，例如提供原始声音字节的 `onBufferReceived()`。回调还具有状态回调，例如 `onBeginningOfSpeech()` 和 `onEndOfSpeech()`，并通过 `onError()` 报告错误。发送 `RecognizerIntent` 时，这些函数都不可用。`RecognitionListener` 通过 `onPartialResults()` 或 `onResults()` 接收结果。相比之下，发送 `recognizerIntent` 时，应用在 `onActivityResult()` 方法中接收结果。

要实现此功能，`SpeechRecognizingActivity` 包含一个方便的 `recognizeDirectly()` 方法并实现了 `RecognitionListener` 接口的一部分。执行时，`recognizeDirectly()` 设置调用包并启动语音识别。然后，当识别完成、部分完成或出现错误时，`SpeechRecognizer` 会回调到 `SpeechRecognizingActivity`。`SpeechRecognizingActivity` 通过在两种情况下将结果转发到抽象 `receiveWhatWasHeard()` 方法来响应。

## 摘要

本章向你展示了使用 TTS 和语音识别 API 的机制。它介绍了如何初始化和检查语言支持，并为你提供了可重用代码，以帮助你以各种方式使用这些 API。本章还包含一个同时使用这两种技术的完整 `Activity`。

然而，仅仅知道如何使用 API 还不足以实现语音操作。应用还必须处理识别列表和置信度，以得出用户最可能说的话，从而让你的应用可以采取适当的操作。它还必须组织语音操作实现，以在单个提示中支持多个命令，并在必要时执行一系列语音操作。通过使用第 17–19 章中描述的方法以及本章学到的机制，你将能够在应用中完全实现复杂的语音操作。





## 匹配所说内容

### 本章内容

- 使用词语定位进行匹配
- 与持久存储中的命令词进行匹配
- 匹配单部分和多部分命令

上一章展示了如何使用语音识别和 TTS API。该章提供了从 onActivityResult() 提取语音识别结果并将其传递给以下方法的代码：

```
abstract protected void receiveWhatWasHeard(
    List<String> heard, float[] confidenceScores);
```

你对抽象 receiveWhatWasHeard() 方法的实现必须决定你的应用是否听到了任何命令。为此，你的实现必须遍历识别结果，并尝试将其与命令词匹配。你可以使用 Set<String> 实现 receiveWhatWasHeard()，只要任何听到的字符串在 Set 中即可成功。然而，这不允许你实现可能想要的所有类型的命令，也不允许你处理所有可能降低准确性的语音识别问题。

本章回顾了可靠地将命令与用户的语句匹配所涉及的问题。此外，本章介绍了一种用于匹配的词语定位算法及其实现，该实现可以匹配各种命令类型。词语定位适用于简单命令以及 Android 返回的信息类型。

### 语音命令的组成部分

设计命令需要确定命令需要识别哪些文本才能激活它并提供信息，命令有多少个不同的部分，以及各部分是否需要按特定顺序出现。在执行时，应用必须将命令词与用户的语句匹配。

以下是命令可能包含的不同类型的命令词：

- 静态：应用在部署前就知道的词。例如，命令名称，如“add”或“delete”。
- 动态：应用在部署前不知道，但仍需要匹配的词，例如用户添加到列表中的项目名称。
- 自由文本：用户指定作为输入的语句部分——例如新项目的名称。

如所述，你在部署前知道静态词，但不知道动态词。如果你的应用允许用户在列表中输入项目，那么可能的语音命令是查询这些项目。在这种情况下，你的语音命令可以是“find <something in list>”，其中 <something in list> 包含动态词，而 find 是静态词。在这样的命令中，应用必须将 <something in list> 与用户可能输入的任何列表项目匹配，并匹配静态词 find。

动态词和静态词之间的两个差异会影响你在命令中包含哪种类型的词以及如何实现它们。首先，动态词比静态词更难识别。对于静态词，你可以仔细选择应用更容易理解的词。对于动态词，你没有这样的奢侈。这些词可以包含任何文本，其中一些可能难以识别。

第二个差异是，匹配这两种类型的词可能需要不同的存储和查询机制。静态词通常数量足够少，可以放入内存中，而动态命令可能有许多词，并需要查询持久存储。

自由文本可能是语音命令的另一部分。想象一个语音命令，用户说“add <something to adds>”以将新项目添加到列表中。在这种情况下，<something to add> 可以是任何文本。要捕获自由文本，你的应用必须选择“add”之后的任何词作为新项目文本。因此，捕获自由文本涉及按位置界定用户的语句，以便你的应用知道哪部分是自由文本。

与尝试通过位置在用户的语句中定位自由文本相比，另一种更强大的处理自由文本的方法是将整个命令设为自由文本。例如，要实现 add 命令，你可以创建一个两步命令，用户使用语音识别提示两次。第一次，用户说“add”。第二次，用户说出自由文本。这种方法的缺点是用户指定整个命令所需的时间要长得多。

刚才讨论的每种命令词类型——静态词、动态词和自由文本——都可以组合在一起，创建具有多个部分的命令。例如，“add”是单部分命令，但“add <something to adds>”是多部分命令。只有一个部分的命令更容易识别，因为它只有一个部分需要匹配。相比之下，多部分命令会带来额外的困难，例如会增加识别错误的冲突。

多部分命令可以是有序或无序的，具体取决于是否要求一个词在另一个词之前。要求用户按特定顺序说出词语会对用户的语音和应用的处理提出额外要求。结果是一个更具表现力、可以完成更多任务的命令，但它可能比单部分或无序命令更难理解。

为了应对这些挑战，应用需要一种算法，使其在必要时能够准确识别具有多个部分的表达性命令。下一节将介绍如何使用词语定位算法来实现这一点。

### 词语定位

为了识别静态和动态命令词，应用可以使用词语定位算法。词语定位算法扫描文本以查找特定的完整命令词，忽略所有其他词。例如，如果命令词是“add”，词语定位算法会在诸如“add”或“I’d uh like to add maybe”等语句中找到它，但不会在“I am addicted to Android”中找到它，尽管“addicted”包含“add”作为子字符串。

词语定位是确定用户是否说了特定命令的一种强大方法。用户的语音可能语法不正确，包含多余词语，或词语顺序错误。使用词语定位时，只要口语语句中存在正确的词，这些异常就无关紧要。

词语定位的一个问题是，它无法理解用户所说内容的语义含义。例如，词语定位算法无法理解否定。如果用户说“do not add”，词语定位算法可能会发现“add”一词，并假设用户想要添加某物，而实际上他想要的是相反的结果。

另一个潜在问题是，任何命令词都会成为关键字，不能在命令的其他地方使用。例如，你的应用可能有一个两部分命令，如“add <item>”和另一个命令“remove <item>”，其中“add”和“remove”都是命令词。如果用户尝试删除名为“add”的项目，他可能会说“remove add”。然而，词语定位算法可能会先检测到“add”，并假设用户的意思是“add”而不是“remove”。你可以修改基本的词语定位算法来处理此类错误，通过处理有序命令，但这会使处理变得复杂。

总之，词语定位擅长在用户的语句中扫描命令词。它对添加的词、错误的词序和语法不正确的语音具有强大的鲁棒性。词语定位无法理解任何复杂的语义含义，而多部分命令会引入额外的误识别可能性。

清单 17-1 和 17-2 中的两个类展示了如何通过使用内存中 Set 对象检测单个静态命令词来执行词语定位。清单 17-1 中的 WordMatcher 处理在 Set<String> 中表示命令词，然后检查 Set。

### 清单 17-1：用于将词匹配到预定义 Set 的实用程序类

```
public class WordMatcher
{
    private Set<String> words;

    public WordMatcher(String ... wordsIn)
    {
        this(Arrays.asList(wordsIn));
    }

    public WordMatcher(List<String> wordsIn)
    {
        words = new LinkedHashSet<String>(wordsIn);
    }

    public Set<String> getWords()
    {
        return words;
    }

    public boolean isIn(String word)
    {
        return words.contains(word);
    }

    public boolean isIn(String [] wordsIn)
    {
        boolean wordIn = false;
        for (String word : wordsIn)
        {
            if (isIn(word))
            {
                wordIn = true;
                break;
            }
        }
        return wordIn;
    }
}
```

清单 17-2 中的代码包含一个 receiveWhatWasHeard() 方法，它创建一个 WordMatcher 并使用它来检查 heard 中的可能识别结果。

### 清单 17-2：使用 WordMatcher 解释“add”命令的识别结果

```
protected void receiveWhatWasHeard(List<String> heard,
        float[] confidenceScores)
{
    WordMatcher command = new WordMatcher("add");
    for (String said : heard)
    {
        if (command.isIn(said.split("\\s+")))
        {
            Log.d(TAG, "heard add");
            break;
        }
    }
}
```





## 通过索引改进单词识别

单词识别的效果取决于语音识别器成功理解用户语音的程度。识别器受到限制，因为它无法理解所有单词。此外，识别器成功识别的几率还受到这样一个事实的复杂影响：识别器倾向于更容易识别某些单词而非其他单词。你的应用对识别器偏向性的唯一控制是选择最合适的 LANGUAGE_MODEL 参数。通常，识别器的偏向性有所帮助，因为它让 Android 能够理解用户常说的话。然而，有时应用需要理解不常见的单词。

识别器的偏向性和单词识别准确性可能导致应用根本无法识别某些单词，或很难识别某些单词。如果用户期望应用识别其无法识别的单词，用户可能会陷入应用不理解且用户不知道原因的无休止的令人沮丧的循环中。

如果你事先知道静态命令字，就可以避免这类难以理解的单词。然而，你无法事先知道动态命令，因此你的应用最终可能会遇到生僻单词。如果你希望应用在这些情况下正常工作，你需要对命令字进行索引，以便你的应用可以无论怎样都匹配它们。

不幸的是，确定哪些单词难以理解的唯一方法是试错。Android 不会发布必要的信息，而且更重要的是，识别器的性能可能会随时间而变化。

### 某些类型的单词难以理解：

- 生僻单词：人们不常使用的单词。例如，Android 几乎从不理解单词“cumin”。图 17-1 展示了尝试说出“cumin”以及 Android 识别的内容。如图 17-1 所示，应用无法精确匹配“cumin”，不过第六个结果附近的与符号（&）表明，通过使用索引，应用能够将“cumin”与“canon”匹配。

- 造词：用户可能会说出造词或缩写，并期望应用理解。识别器能识别许多短语，甚至似乎会用它不认识的单词的语音解释来回复。不过，有时语音识别器要么不理解某些单词，要么不能以你期望的方式准确理解。这种情况比你想象的更容易遇到。例如，常见的缩写“decaf”对识别器来说难以理解，即使理解了，它也会返回带有多余 f 的“decaff”。添加 f 的这种细微差异会导致清单 17-1 中的 WordMatcher 失败。要获得正确匹配，你需要改用 StemmedWordMatcher 或 SoundsLikeWordMatcher，本章后面将对其进行描述。

- 同音词：同音词是拼写不同但发音相同的两个单词。如果你的应用正在搜索一个同音词，且所需含义是生僻的，那么它可能需要进行更多处理。幸运的是，Android 通常会返回同音词的所有版本。例如，说出“thyme”时，识别器会返回“time, timer, times, thyme”。如你所见，正确单词出现在返回的值中。然而，正确单词使用频率较低，因此位于列表末尾。

  不过，Android 不一定总是返回所有同音词。例如，如果你说“feint”，识别器会返回“faint”而从不返回“feint”。“raze”的情况也是如此。

- 录制质量差的单词：用户可能说话不清楚，或引入其他音频干扰。在这种情况下，识别出的单词可能与命令字相似，但不会完全相同。

如前所述，某些类型的单词和条件会阻止识别器理解用户说的话。在某些情况下，如果用户再试一次，问题可以解决。在其他情况下，无论用户尝试多少次，识别器都根本无法工作。此外，你可能更希望你的应用对用户说的话做出最佳猜测，而不是让他们重试。

识别无法识别的内容或做出最佳猜测的唯一方法是通过索引将命令字归约为更通用的形式。索引可以导致两个略有不同的单词映射到同一通用形式。结果是，字符串不完全相同的单词仍然可以匹配。例如，一个简单的索引方案可能是将所有单词归约为其首字母。这样的方案会将“apple, apples, and appeal”索引为“a”，这将允许应用将它们视为相同。

使用索引需要考虑以下权衡：允许对单词的索引形式进行匹配会降低识别失败率，但可能会增加识别错误命令的可能性。用户有时可能会容忍或对应用做出错误响应感到恼火。你从用户那里得到的反馈取决于语音命令的任务。例如，如果命令的结果是更改难以撤销的内容，用户将不愿容忍失败，索引可能不合适。然而，如果命令的结果仅是说出一个短语，用户很可能轻易忽略说出的文本，而不会对任何错误响应感到恼火。

你可以使用多种字符串操作来进行索引。两种特别有用的方法是词干提取和语音索引。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_447_0.png)

FIGURE 17-4: 说出“cumin”时的识别和语音匹配结果

## 词干提取

词干提取是一种依赖于语言的语言处理类型，通过去除后缀将单词归约为其词根。例如，词干提取器将所有这些单词归约为同一词根：“walk, walks, walked, walking”。虽然识别器有时会在其识别结果中包含单词变体，例如“walk and walks”，但它可能无法提供你的应用所需的变体。

幸运的是，各种语言的词干提取器代码可免费获得。许多实现提供标准的 Porter 词干提取器，但有些提供性能更好的词干提取器。像 Lucene 的 analyzers 项目 (http://lucene.apache.org/core/old_versioned_docs/versions/3_5_0/api/contrib-analyzers/) 这样的第三方库为许多语言提供了词干提取器，而 SQLite 为其全文搜索（FTS）机制提供了词干提取器选项。清单 17-3 展示了利用 Lucene 的 org.tartarus.snowball.ext.EnglishStemmer 实现 WordMatcher 的代码。

### 应该使用哪个 Lucene 词干提取器

org.tartarus.snowball.ext.EnglishStemmer 作为 Lucene snowball contrib 项目中的一个小 jar 包提供。你可以从 http://archive.apache.org/dist/lucene/java/3.0.3 下载它。在较新版本的 Lucene 中，同一个类作为 Lucene analyzers contrib 项目的一部分提供。使用 analyzers 的缺点是它的体积比 3.0.3 的 snowball jar 更大。然而，使用较新版本的 Lucene 允许你使用不同的词干提取器实现，例如 KStemmer，以及其他文本索引方法，例如 EnglishPossessiveFilter。因此，将较大的 analyzer jar 包包含在你的应用中可能是值得的。

### 清单 17-3: 按词干比较单词

```
//Note: org.tartarus is part of the lucene snowball contrib project in 3.0.3 and
//analyzers contrib project in versions 3.1.0 and greater
import org.tartarus.snowball.ext.EnglishStemmer;

public class StemmedWordMatcher extends WordMatcher
{
    public StemmedWordMatcher(String... wordsIn)
    {
        this(Arrays.asList(wordsIn));
    }

    public StemmedWordMatcher(List<String> wordsIn)
    {
        super(encode(wordsIn));
    }

    private static List<String> encode(List<String> input)
    {
        List<String> encoded = new ArrayList<String>();
        for (String in : input)
        {
            encoded.add(stem(in));
        }
        return encoded;
    }

    @Override
    public boolean isIn(String word)
    {
        return super.isIn(stem(word));
    }
```



### 清单 17-3（续）

```java
/**
 * run the stemmer from Lucene
 */
private static String stem(String word) {
    EnglishStemmer stemmer = new EnglishStemmer();
    stemmer.setCurrent(word);
    boolean result = stemmer.stem();
    if (!result) {
        return word;
    }
    return stemmer.getCurrent();
}
```

词干提取有助于应用匹配单词，即使识别器出错并识别出所需单词的不同形式。例如，如果识别器识别出单数动词，使用词干提取器允许应用将识别出的单数形式与复数形式匹配。识别器可能犯的另一种错误是识别出听起来像用户说的单词而不是实际单词的单词。在这样的情况下，匹配单词的应用需要使用语音索引。

## 语音索引

语音索引允许您的应用根据单词的发音而非字符来确定单词相似度。语音索引特别适用于处理识别器结果，因为当识别器无法准确理解用户说的话时，它通常会返回听起来像用户说的单词而不是实际单词的单词。例如，如果用户试图说 "apple"，但识别器出错并识别为 "appeal"，语音索引将允许您的应用仍然将 "apple" 与 "appeal" 匹配。

有一套以各种方式执行语音索引的算法。您可以在 http://commons.apache.org/codec/ 和 www.tangent.biz/en/products/phonetix/index.html 处找到实现。Apache 的实现具有以下语音匹配算法：Soundex、RefinedSoundex、Metaphone、DoubleMetaphone 和 Caverphone。Phonetix 有替代实现。这些实现在某种程度上取决于语言，并且都是基于规则的。

Soundex 是最简单的语音索引算法。其他算法更复杂，并在 Soundex 开发后出现。本节解释 Soundex，以让您了解这些算法的工作原理。

Soundex 最初设计用于帮助比较美国人口普查中的姓名，但它也可以帮助比较任何两个字符串。该算法将任何字符串缩减为一个四字符代码，由一个字母后跟三个数字组成。您可以在此处找到更多详细信息：www.archives.gov/research/census/soundex.html。

Soundex 执行以下规则来计算代码：

- 1. 第一个字母是字符串的第一个字母。
- 2. 使用此处显示的字母到数字映射替换其余字母，忽略 a、e、h、i、o、u、w 和 y：
  - 1: B, F, P, V
  - 2: C, G, J, K, Q, S, X, Z
  - 3: D, T
  - 4: L
  - 5: M, N
  - 6: R
- 3. 将双字母视为一个字母。例如，"ss" 将为 2。
- 4. 如果两个相邻字母具有相同的代码，则仅包含一个代码。
- 5. 如果两个具有相同代码的辅音字母由 "H" 或 "W" 分隔，则使用第一个辅音字母的代码。
- 6. 如果两个具有相同代码的辅音字母由元音字母分隔，则使用第二个辅音字母的代码。
- 7. 当只有一个字母和三个数字时停止。如果最终代码的数字少于三个，则添加额外的 0，直到有三个数字。

您可以调整 Soundex 算法，以牺牲增加误匹配的代价来增加匹配数量。例如，您可以决定如果 Soundex 代码仅部分重叠一个或多个字符，则报告匹配。另一种可能性是通过在计算四字符代码后不停止来计算可变长度的 Soundex 代码。

例如，调整有助于将单词 "cumin" 与 "human" 匹配。cumin 的 Soundex 代码是 C550，human 的 Soundex 代码是 H550。如果代码丢弃 Soundex 代码的第一个字母，则可以匹配这两个单词。

清单 17-4 显示了一个修改后的 SoundsLikeWordMatcher，用于利用 Apache Commons Codec 基于 Soundex 代码进行比较。

## 清单 17-4：使用 Soundex 比较的 WordMatcher 变体

```java
import org.apache.commons.codec.language.Soundex;
public class SoundsLikeWordMatcher extends WordMatcher
{
   protected static Soundex soundex;

   static
   {
      soundex = new Soundex();
   }

   public SoundsLikeWordMatcher(String... wordsIn)
   {
       this(Arrays.asList(wordsIn));
   }

   public SoundsLikeWordMatcher(List<String> wordsIn)
   {
       super(encode(wordsIn));
   }

   @Override
   public boolean isIn(String word)
   {
       return super.isIn(encode(word));
   }

   protected static List<String> encode(List<String> input)
   {
       List<String> encoded = new ArrayList<String>();
       for (String in : input)
           encoded.add(encode(in));
       return encoded;
   }

   private static String encode(String in)
   {
       return soundex.encode(in);
   }
}
```

清单 17-5 显示了测试 SoundsLikeWordMatcher 的代码。测试表明，Soundex 允许代码确定 beat、faint 和 thyme 的同音词发音相同。

## 清单 17-5：SoundsLikeMatcher 的测试代码

```java
public class TestSoundsLikeWordMatcher extends TestCase
{
    public void testSoundsLikeMatcher()
    {
        SoundsLikeWordMatcher wd =
            new SoundsLikeWordMatcher("beat", "faint", "thyme");
        assertTrue(wd.isIn("beat"));
        assertTrue(wd.isIn("faint"));
        assertTrue(wd.isIn("thyme"));
        assertTrue(wd.isIn("beet"));
        assertTrue(wd.isIn("feint"));
        assertTrue(wd.isIn("time"));
        assertFalse(wd.isIn("thy"));
        assertFalse(wd.isIn("trine"));
    }
}
```

清单 17-6 显示了一个扩展，允许使用 Soundex 更轻松地识别 "cumin" 所需的部分匹配。

## 清单 17-6：如果两个单词发音相似，则允许部分匹配

```java
public class SoundsLikeThresholdWordMatcher extends SoundsLikeWordMatcher
{
    private int minimumCharactersSame;
    public SoundsLikeThresholdWordMatcher(int minimumCharactersSame,
    String... wordsIn)
    {
    super(wordsIn);
    this.minimumCharactersSame = minimumCharactersSame;
    }
    @Override
    public boolean isIn(String wordCheck)
    {
    boolean in = false;
    String compareTo = soundex.encode(wordCheck);
    for (String word : getWords())
    {
    if (sameEncodedString(word, compareTo))
    {
    in = true;
    break;
    }
    }
    return in;
    }
    private boolean sameEncodedString(String s1, String s2)
    {
    int numSame = 0;
    for (int i = 0; i < s1.length(); i++)
    {
    char c1 = s1.charAt(i);
    char c2 = s2.charAt(i);
    if (c1 == c2)
    {
    numSame++;
    }
    }
    return (numSame >= minimumCharactersSame);
    }
}
```

## 试试看

“试试语音”按钮提供了一个游乐场，您可以在其中尝试语音识别。选择或输入一些单词，单击“说话”，然后查看识别结果。应用会在右列中标记任何成功的匹配。

您能否成功让识别器识别 "cumin" 或 "cumin seeds"？

您还可以通过在菜单中单击“语音参数”来更改各种参数。将匹配方法更改为“语音”或“词干提取”，然后重试说话。这是否改善了匹配？

菜单还包含“计算索引”选项，允许您查看任何单词的 Soundex 代码和词干。

## 在持久存储中匹配命令字

有时，语音命令包含存储在持久存储中的动态字。如果命令中的字列表足够小，可以放入内存，则可以使用内存方法；例如 WordMatcher。否则，您的应用必须查询持久存储，并依赖它来索引和匹配字。

本节探讨使用两种持久存储机制：Android 的 SQLite 数据库和 Lucene（一种文本搜索引擎）。使用 SQLite 数据库对 Android 来说很方便，因为它是 Android 操作系统的一部分，并且应用可能已将其数据存储在其中以供其他用途。通过使用全文搜索（FTS）选项，您可以添加可用于匹配的搜索功能。

Lucene 是一种与 FTS 功能略有不同但能实现相同目标的搜索引擎。如果您的应用可以处理维护命令字 Lucene 索引的复杂性，则它可能是更好的选择。Lucene 具有更多配置选项，并允许跨多种语言进行扩展。

## SQLite 全文搜索

FTS 允许您的应用搜索其 SQLite 数据库中的所有文本。您可以使用 FTS 在数据库的一个或多个列中找到与用户语句的最佳匹配。本节将向您展示如何创建 FTS 索引，然后如何最佳查询它以匹配用户语句。

Android 的 SQLite 数据库支持 FTS，但要使用它，您需要先创建一个虚拟表。清单 17-7 显示了如何创建此类表。该代码创建一个带有两个字段的表：一个由 Porter 词干提取器索引的食品名称文本字段和一个数值卡路里字段。





## LISTING 17-7: 创建虚拟 FTS 表

```java
private static final String TABLE_FOOD = "foodlist";
public static final String COLUMN_FOOD = "food";
public static final String COLUMN_CALORIE = "calorie";

public void createTables(SQLiteDatabase db)
{
    db.execSQL("CREATE VIRTUAL TABLE " +
            TABLE_FOOD + " USING fts3(tokenize=porter," +
            COLUMN_FOOD + " TEXT, " +
            COLUMN_CALORIE + " REAL);");
}
```

一旦您的应用创建了数据库，除了正常的 SQLite 查询外，还可以使用各种 FTS 命令。本讨论中的示例假设存在一个包含以下数据的食物数据库：

- * Red Concord Grapes
- * red grape
- * grape leaves
- * orangegrapefruit juice
- * Grapes
- * Grape
- * Grapefruit
- * Red Grapefruit

## 使用 LIKE 运算符

在解释 FTS 的工作原理之前，了解替代方案很有用，即使用普通 SQLite 及其 LIKE 运算符。在 SQLite 中，可以使用 LIKE 在字符串和模式之间进行模式匹配比较。模式由文本和两个可能的运算符组成。如果包含百分号（%），SQLite 将匹配字符串中的文本加上零个或多个字符。如果包含下划线（_），它将匹配字符串中的任何单个字符。

例如，查询 Q1 匹配任何以 "grape" 开头的项目，即 grape leaves、Grapes、Grape 和 Grapefruit：

```
Q1: SELECT * from Food WHERE food LIKE 'grape%';
```

查询 Q2 匹配所有数据，因为 grape 是所有字符串的一部分：

```
Q2: SELECT * from Food WHERE food LIKE '%grape%';
```

LIKE 运算符的问题在于，它在模式与每个数据库字段中的整个文本之间执行字符串比较，而不是将模式与每个完整单词进行比较。这可能导致匹配单词内部的字符串，例如将 grape 模式与 Grapefruit 匹配。这种匹配对于匹配用户的语句没有帮助。LIKE 运算符的另一个弱点是，它返回的结果没有特定顺序。

## 使用 FTS MATCH 运算符

FTS 执行文本搜索查询以查找数据库中的匹配行。它匹配单个的完整搜索词。此外，FTS 还有其他函数，可返回可用于对搜索查询结果进行排名的信息。

查询 Q1 可以在 FTS 中写成前缀查询 Q3，结果略有不同：

```
Q3: SELECT * FROM Food WHERE food MATCH 'grape*'
```

与 LIKE 不同，FTS 使用 MATCH。查询 Q3 匹配除 orangegrapefruit juice 之外的所有内容，因为所有其他行都包含以 grape 开头的单词。您可以对 MATCH 表达式进行多种变体，以更改匹配的严格程度。一些可能的变体如下：

- 术语查询：不添加任何其他语法，查询可能如 Q4 所示：

```
Q4: SELECT * FROM Food WHERE food MATCH 'red grape'
```

Q4 搜索包含单词“red”和“grape”的文本字段。因此，它匹配 red grape 和 Red Concord Grapes，但不匹配 Red Grapefruit。

- 短语查询：短语查询允许查询匹配连续的多个单词，中间没有其他单词。要指定短语查询，请用引号括起要匹配的短语。

短语查询比术语查询更严格。如果用户在命令中碰巧添加了一个单词，例如“red uh grape”，FTS 将无法与“red grape”匹配。

Q5 匹配 red grape，但不匹配 Red Grapefruit 或 Red Concord Grapes：

```
Q5: SELECT * FROM Food WHERE food MATCH 'red grape'
```

- 前缀查询：前缀查询匹配具有可变结尾的字符串。如果在模式末尾添加星号（*），FTS 匹配任何在 * 之前具有初始字符的标记。例如，查询 Q6 匹配 red grape、Red Grapefruit 和 Red Concord Grapes。它匹配 Red Grapefruit 是因为 grape* 模式表示只要字符串以 grape 开头就匹配。它不匹配 grape leaves，因为它不包含以 red 开头的单词：

Q6: SELECT * FROM Food WHERE food MATCH 'red* grape*'

- 限制列：不搜索所有列，而是可以通过在每个搜索词之前指定“column:”来搜索数据库中的特定列。例如，Q7 仅搜索 food 列：

Q7: SELECT * FROM Food WHERE food MATCH 'food:grape'

- OR 运算符：通常 match 在标记之间使用 AND 运算符。如果改用 OR，查询可以返回部分匹配。部分匹配对于对用户所说的话做出最佳猜测可能很有用。查询 Q8 返回 Red Concord Grapes、red grape、grape leaves、Grapes、Grape 和 Red Grapefruit。它不匹配 orangegrapefruit juice，因为匹配项必须包含 red 或 grape。它匹配其他单词，因为它们包含 red 或 grape 中的任意一个。

```
Q8: SELECT * from Food WHERE food MATCH 'red OR grape'
```

此外，正如本节描述的查询所示，FTS 查询不区分大小写。更改此设置的唯一方法是更改 FTS 使用的分词器。但是，Android SQLite 中默认可用的分词器都不区分大小写。因此，要创建区分大小写的 FTS 分词器，您需要以某种方式修改默认的 Android SQLite 以添加用 C 编写的新分词器，或者使用您自己的 SQLite 版本。

## 实现 FTS

要为语音识别实现 FTS，您的应用需要两段代码。首先，它需要用于查询主 SQLite 数据库的代码。其次，它需要用于将查询结果与用户的语句进行匹配的代码。

清单 17-8 显示了 FtsIndexedFoodDatabase 类。它包含创建、访问和查询数据库的所有代码。对于查询，该类包含 retrieveBestMatch() 方法：

```
public List<Food> retrieveBestMatch(String input,
boolean prefix, boolean or,
boolean phrase)
```

retrieveBestMatch() 允许应用指定前面描述的不同类型的查询。该方法使用输入文本创建查询。然后，该方法以多种方式修改查询，以根据方法参数添加查询运算符。例如，如果将 or 参数设置为 true，该方法通过在每个输入单词之间添加 OR 运算符，将查询从 AND 查询转换为 OR 查询。

除了允许应用指定查询之外，retrieveBestMatch() 还会对查询结果进行排名，以便最佳匹配排在第一位。为此，该方法为每个查询请求一个名为 offsets 的特殊 FTS 返回值。offsets 中的信息允许代码确定查询中匹配了哪些术语。retrieveBestMatch() 使用匹配术语的数量来对结果进行排名。

## LISTING 17-8: 查询 FTS 索引的食物数据库。

```java
public class FtsIndexedFoodDatabase
{
private static final String TAG = "FtsIndexedFoodDatabase";
private static final int DATABASE_VERSION = 1;
private static final String DATABASE_NAME = "FoodDatabaseFts";
private static final String TABLE_FOOD = "foodlist";

public static final String COLUMN_FOOD = "food";
public static final String COLUMN_CALORIE = "calorie";

private static FtsIndexedFoodDatabase instance;

private DatabaseHelper databaseHelper;
private SQLiteDatabase database;

private FtsIndexedFoodDatabase(Context context)
{
    databaseHelper = new DatabaseHelper(context.getApplicationContext());
    database = databaseHelper.getWritableDatabase();
}

public static synchronized FtsIndexedFoodDatabase getInstance(
        Context context)
{
    if (instance == null)
    {
        instance =
                new FtsIndexedFoodDatabase(context.getApplicationContext());
    }

    return instance;
}

public List<MatchedFood> retrieveBestMatch(String input)
{
    return retrieveBestMatch(input, false, false, false);
}

/**
 * return a list of best matching Foods ordered by best match
 */
public List<MatchedFood> retrieveBestMatch(String input, boolean prefix,
        boolean or, boolean phrase)
{
    final String[] columns = {
            COLUMN_FOOD, COLUMN_CALORIE, "*offsets(foodlist) as offsets *";

    // sort the food by a score
    TreeMap<Integer, List<MatchedFood>> scoredMatches =
            new TreeMap<Integer, List<MatchedFood>>();

    input = input.trim();
    // handle different types
    if (prefix)
    {
        // add start at end of the input words
        input = input.replaceAll("\\s+", " * ");
        input = input + " *";
    }
    if (or)
    {
        input = input.replaceAll("\\s+", " * OR ");
    }
    if (phrase)
    {
        input = "\"" + input + "\"";
    }
    Log.d(TAG, "query: " + input);
}
```





### 清单 17-8

```java
String query = COLUMN_FOOD + " MATCH ?";
Cursor cursor =
    database.query(TABLE_FOOD, columns, query,
        new String[] { input }, null, null, null);
try
{
    if (cursor.getCount() > 0)
    {
        cursor.moveToFirst();
        while (cursor.isAfterLast() == false)
        {
            String food =
                cursor.getString(cursor.getColumnIndex(COLUMN_FOOD));
            float cal =
                cursor.getFloat(cursor
                    .getColumnIndex(COLUMN_CALORIE));
            String offsets =
                cursor.getString(cursor.getColumnIndex("offsets"));
            // each matching term consists of 4 integers separated by
            // spaces
            // offsetTokens[0]: db column number, unused
            // offsetTokens[1]: term number of matching term
            // offsetTokens[2:3]: byte values, unused
            // for more info, see: http://sqlite.org/fts3.html#offsets
            // add 1 because the last integer has no space after it
            // divide by 2 because each integer takes up two characters
            // divide by 4 because each matching term has 4 integers
            int numMatches = (offsets.length() + 1) / 2 / 4;
            // find which tokens matched
            String[] offsetTokens = offsets.split("\\s*");
            int firstMatchTerm = Integer.valueOf(offsetTokens[1]);
            int lastMatchTerm =
                Integer.valueOf(offsetTokens[offsetTokens.length - 3]);
            Log.d(TAG, "food found: * " + food + " * num matches: * "
                + numMatches + " * offsets: * " + offsets);
            MatchedFood found =
                new MatchedFood(firstMatchTerm, lastMatchTerm,
                    new Food(food, cal));
            List<MatchedFood> foodsAt;
            if ((!scoredMatches.containsKey(numMatches)))
            {
                foodsAt = new ArrayList<MatchedFood>();
                scoredMatches.put(numMatches, foodsAt);
            }
            else
                foodsAt = scoredMatches.get(numMatches);
            foodsAt.add(found);
            cursor.moveToNext();
        }
    }
} finally {
    cursor.close();
}

List<MatchedFood> match = new ArrayList<MatchedFood>();
for (List<MatchedFood> foodLists : scoredMatches.descendingMap()
        .values())
{
    match.addAll(foodLists);
}
Log.d(TAG, match.size() + " matches:");
for (MatchedFood matchedFood : match)
{
    Log.d(TAG, matchedFood.getFood().toString());
}
return match;
}

public boolean isEmpty()
{
    Cursor cursor = database.rawQuery("SELECT * FROM " + TABLE_FOOD, null);
    boolean isEmpty = (cursor.getCount() == 0);
    cursor.close();
    return isEmpty;
}

public void loadFrom(InputStream csvFile) throws IOException
{
    BufferedReader is =
            new BufferedReader(new InputStreamReader(csvFile, "UTF8"));
    String line;

    line = is.readLine();
    while (line != null)
    {
        String[] parts = line.split(",");
        String food = parts[0];
        float cals = Float.valueOf(parts[1]);
        insertFood(food, cals);
        Log.d(TAG, "inserted " + food + " * " + cals);
        line = is.readLine();
    }
}

public long insertFood(String food, float calorie)
{
    ContentValues contentValues = new ContentValues();
    contentValues.put(COLUMN_FOOD, food);
    contentValues.put(COLUMN_CALORIE, calorie);
    return database.insert(TABLE_FOOD, null, contentValues);
}

public int removeFood(String food)
{
    return database.delete(TABLE_FOOD, COLUMN_FOOD + " = ?",
            new String[] { food });
}

public void close()
{
    synchronized (FtsIndexedFoodDatabase.class)
    {
        databaseHelper.close();
        instance = null;
        database = null;
    }
}

public Cursor getAllFood()
{
    Cursor cursor = database.rawQuery("SELECT * FROM " + TABLE_FOOD, null);
    return cursor;
}

public void clean(Context context)
{
    databaseHelper.dropTables(database);
    databaseHelper.createTables(database);
    instance = new FtsIndexedFoodDatabase(context.getApplicationContext());
}

private static final class DatabaseHelper extends SQLiteOpenHelper
{
    public DatabaseHelper(Context context)
    {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db)
    {
        createTables(db);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion)
    {
        dropTables(db);
        createTables(db);
    }

    public void dropTables(SQLiteDatabase db)
    {
        db.execSQL("DROP TABLE IF EXISTS " + TABLE_FOOD + ";");
    }

    public void createTables(SQLiteDatabase db)
    {
        db.execSQL("CREATE VIRTUAL TABLE " + TABLE_FOOD
        + " USING fts3(tokenize=porter, " + BaseColumns._ID
        + " INTEGER PRIMARY KEY AUTOINCREMENT, " + COLUMN_FOOD
        + " TEXT, " + COLUMN_CALORIE + " REAL);");
    }
}
```

代码片段 FtsIndexedFoodDatabase.java

要执行 FtsIndexedFoodDatabase，应用需要实现一个 receiveWhatWasHeard() 方法，该方法使用每个潜在的识别结果查询数据库，直到找到匹配项或失败。清单 17-9 显示了所需的代码。

### 清单 17-9: 使用 FTS 匹配食物查询

```java
protected void receiveWhatWasHeard(List<String> heard,
    float[] confidenceScores)
{
    FtsIndexedFoodDatabase food = FtsIndexedFoodDatabase.getInstance(this);
    for (String said : heard)
    {
        if (food.retrieveBestMatch(said).size() > 0)
        {
            Log.d(TAG, "heard a food");
            break;
        }
    }
}
```

正如本节所示，FTS 是匹配语音识别结果的有用工具。它具有一个词干提取器和不同的查询选项，允许它灵活地将可能的用户语句与 SQLite 数据库中的值进行匹配。然而，它不是唯一可用的持久存储机制。下一节描述了 Lucene，这是一个专门为搜索和排名文本而构建的搜索引擎库，特别适用于匹配。

## 使用 Lucene 进行单词搜索

FTS 为 SQLite 数据库提供搜索功能，但在索引和搜索能力方面有些有限。相比之下，Lucene 是一个专门为搜索文本而设计的搜索引擎库。因此，Lucene 提供了多种选项，用于将文本用户语句与语音命令的部分进行匹配。

Lucene 可扩展，提供的索引和查询类型比 FTS 更广泛，并具有内置的搜索结果排名方法。Lucene 具有文本过滤器，可执行索引功能，例如将查询文本转换为小写、词干提取以及删除某些不相关的字符和词。本书的源代码包含一个 Lucene 过滤器，可将查询转换为其语音表示。

Lucene 还比 FTS 具有更多额外的查询运算符。例如，FTS 允许应用通过 * 运算符执行前缀查询。Lucene 也支持前缀查询，不过查询还可以将运算符视为通配符，并将其放置在搜索字符串中的任何位置，而不仅仅是末尾。查询还可以使用 ? 运算符，只要求一个通配符字符而不是多个字符。Lucene 库和第三方还支持其他类型的查询。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_462_0.png)

### 图 17-2: 创建和搜索食物对话索引所需的实用程序和域类。箭头表示类之间的依赖关系。

要使用 Lucene，您的应用需要创建一个索引，然后对其进行搜索。索引可以是内存索引，也可以位于 SD 卡上。图 17-2 显示了实现食物对话所需的类的块图。

清单 17-10 显示创建索引并在单元测试中执行一些搜索器的代码。清单 17-11 和 17-12 显示与食物相关的类。

### 清单 17-10: 创建索引并执行一些查询

```java
public void testRunLuceneQuery() {
    boolean overwrite = false;
    String outputDir = "testDir";
    boolean phonetic = true;
    boolean doStem = true;
    FoodIndexBuilder builder =
        new FoodIndexBuilder(getContext()
            .getExternalFilesDir(outputDir).getAbsolutePath(),
            overwrite, phonetic, doStem);
    builder.addFood("Apple", 100.01);
    FoodSearcher searcher = null;
    try {
        searcher = builder.get();
    } catch (IOException e) {
        Log.e(TAG, "error", e);
    }
}
```





## LISTING 17-10 (continued)

```
}
assertTrue(searcher.findMatching("Apple").size() > 0);
assertTrue("stem", searcher.findMatching("Apples").size() > 0);
assertTrue("sounds like", searcher.findMatching("Appeal").size() > 0);
assertFalse("not close enough",
    searcher.findMatching("peel").size() > 0);
}
```

首先，测试代码创建一个 FoodIndexBuilder。FoodIndexBuilder 允许设置多个选项。你可以更改在磁盘上存储索引的路径。如果为 overwrite 参数传递 true，则该类会覆盖现有索引；否则，如果索引已存在，FoodIndexBuilder 不执行任何操作。如果传递 null，FoodIndexBuilder 使用内存索引。

创建后，代码将一些 Food 对象添加到索引中。在幕后，FoodIndexBuilder 使用 FoodDocumentTranslator 将 Food 对象转换为 Lucene 文档。FoodIndexBuilder 使用一个名为 RecognitionIndexer 的类来预处理任何文本，并可选地执行之前讨论的两种索引策略：词干提取和语音索引。完成后，测试调用 get 来提交所有更改并创建 FoodIndexSearcher。

FoodIndexSearcher 包含用于在索引中搜索 Food 对象的方法。要初始化，FoodIndexSearcher 使用 LuceneSearcher 中的方法来加载 FoodIndexBuilder 使用的任何 Lucene 目录中之前构建的索引。从那里，测试可以执行一些搜索。

## LISTING 17-11: 构建 Food 索引

```
public class FoodIndexBuilder
{
    private static final String TAG = "FoodIndexBuilder";
    private LuceneIndexBuilder builder;
    private Analyzer analyzer;
    public FoodIndexBuilder(boolean phonetic, boolean doStem)
    {
        analyzer = new RecognitionIndexer(phonetic, doStem);
        builder =
            new LuceneIndexBuilder(new RecognitionIndexer(phonetic, doStem));
    }
    public FoodIndexBuilder(String outputDir, boolean overwrite,
        boolean phonetic, boolean doStem)
    {
        analyzer = new RecognitionIndexer(phonetic, doStem);
        builder =
            new LuceneIndexBuilder(outputDir, overwrite,
                new RecognitionIndexer(phonetic, doStem));
    }

    public void addFood(String name, float calories)
    {
        Document doc =
            FoodDocumentTranslator.toDocument(new Food(name, calories));
        builder.addDocument(doc);
        Log.d(TAG, "added: " + doc);
    }

    public FoodSearcher get() throws IOException
    {
        builder.doneWriting();
        return new FoodSearcher(builder.getDirectory(), analyzer);
    }
}
```

## LISTING 17-12: 搜索之前构建的 Food 索引

```
public class FoodSearcher
{
    private static final String TAG = "FoodSearcher";
    private static final int MAX_NUM_RESULTS = 10000;
    private LuceneIndexSearcher searcher;
    private Analyzer analyzer;

    public FoodSearcher(Directory dir, Analyzer analyzer) throws IOException
    {
        // load the index
        searcher = new LuceneIndexSearcher(dir);
        this.analyzer = analyzer;
    }

    /**
     * if any documents match return true
     */
    public boolean matches(String target)
    {
        return findMatching(target).size() > 0;
    }

    public List<Food> findMatching(String target)
    {
        try
        {
            //Note: this creates a query using the Lucene query syntax
            //by default it OR's all terms in the query
            QueryParser parser =
                new QueryParser(LuceneParameters.VERSION,
                FoodDocumentTranslator.FOOD_NAME, analyzer);
            Query query = parser.parse(target);
            return executeQuery(query);
        }
        catch (ParseException e)
        {
            Log.e(TAG, "error", e);
            return new ArrayList<Food>();
        }
    }

    private List<Food> executeQuery(Query query)
    {
        Log.d(TAG, "searching...");

        List<Food> result = new ArrayList<Food>();

        TopDocs rs = null;
        try
        {
            Log.d(TAG, "query: " + query);
            rs = searcher.getSearcher().search(query, null, MAX_NUM_RESULTS);
            Log.d(TAG, "Found this many documents: " + rs.totalHits);
        }
        catch (IOException e)
        {
            Log.e(TAG, "failed to search", e);
            return result;
        }

        // retrieve search docs
        List<Document> docs = searcher.getDocs(rs, searcher.getSearcher());

        // convert to food objects
        for (Document document : docs)
        {
            result.add(FoodDocumentTranslator.getFood(document));
        }

        return result;
    }
}
```

一旦应用创建了 Lucene 索引，就需要使用它来匹配用户的语音。清单 17-13 显示了使用 Lucene 实现食物查询所需的代码。

## LISTING 17-13: 使用 Lucene 索引匹配食物查询

```
protected void receiveWhatWasHeardLuceneFood(List<String> heard,
        float[] confidenceScores)
{
    // create the food index only once
    if (luceneSearcher == null)
    {
        // don't overwrite, but do stemming
        FoodIndexBuilder builder =
                new FoodIndexBuilder(getExternalFilesDir("foodindex")
                        .getAbsolutePath(), false, false, true);
        try {
            // read the foods file and add foods to the builder
            loadLuceneIndex(builder);
        } catch (IOException e) {
            Log.e(TAG, "unable to load index", e);
        }
        try {
            luceneSearcher = builder.get();
        } catch (IOException e) {
            Log.e(TAG, "error", e);
        }
    }
    for (String said : heard) {
        if (luceneSearcher.findMatching(said).size() > 0) {
            Log.d(TAG, "heard a food!");
            break;
        }
    }
}
```

## 试试看

本节展示了匹配技术在测试用例中的表现。然而，观察这些技术对实际语音的响应也很有趣。尝试点击“食物对话匹配器游乐场”按钮来测试持久匹配。使用“匹配偏好设置”菜单选项来更改各种设置。当你点击“查找”按钮时，可以说出它认识的一种水果或蔬菜，应用将报告其卡路里数。

## 多部分命令

此处描述的技术假设用户语音中只有一个要匹配的命令词。虽然这会使事情变得复杂，但有时应用需要接受多个命令词来创建更具表现力的命令。每个命令词构成多部分命令的一部分。

本节讨论了在单个可能的语音中匹配多个命令词的代码所涉及的问题，并提出了一些可能的解决方案。它考虑了两种方法：忽略冲突和考虑顺序。为了说明如何实现多部分命令，本节讨论了如何实现表 17-1 中显示的几个示例多部分命令。示例命令包含自由文本、静态词和动态词以供匹配。

| 语音命令 | 形式 | 描述 |
|---|---|---|
| Add | Add <新食物名称> | 用户说“add”，然后说一些用于新食物名称的自由文本。 |
| Remove | Remove <食物名称> | 用户说“remove”，然后说一个已知的食物名称。 |
| Compare | <食物名称 1> <食物名称 2> | 用户说两种食物，系统将报告哪种食物的卡路里更多。 |

## 忽略潜在冲突

当用户语音中的一个词匹配多个命令词时，就会发生冲突。如果对于你特定的语音命令来说，此类冲突很少，那么忽略它们是安全的。例如，如果你有一个需要两个部分的命令，“add”和“list”，那么词语识别算法不太可能混淆这两个词，因此你的代码可以扫描两次输入，每次针对一个命令词，这是可以的。然而，对于动态词，很容易看出用户的语音可能匹配多个。例如，如果用户说“green”，他或她可能是指“green onion”或“green bean”。

清单 17-14 显示了匹配“remove”的实现。首先，代码使用 WordMatcher 来匹配“remove”，然后代码使用 FtsIndexedFoodDatabase 来查找任何食物。此代码假设“remove”不太可能是食物词的一部分，因此不会干扰食物名称查找。

## LISTING 17-14: 匹配 remove

```
public Food removeExistingFood(String toMatch)
{
    Food removed = null;
    WordMatcher dc = new WordMatcher("remove");
    String[] tokens = toMatch.split("\\s*");
    if (dc.isIn(tokens) && tokens.length > 1)
    {
        FtsIndexedFoodDatabase food =
            FtsIndexedFoodDatabase.getInstance(null);
        List<MatchedFood> match =
            food.retrieveBestMatch(toMatch, false, true, false);
        if (match.size() > 0)
        {
            Food toRemove = match.get(0).getFood();
            Log.d(TAG, "matched remove " + toRemove);
        }
    }
}





```
removed = toRemove;
        }
    }
    return removed;
}
```

清单 17-15 展示了“比较”的一个实现。它执行 `PtsIndexedFoodDatabase` 然后选择前两个匹配项。它假设食物名称不容易互相混淆，并且通常没有重叠单词。

### 清单 17-15：比较匹配

```
public String compareCalories(String toMatch)
{
    String comparison = null;
    PtsIndexedFoodDatabase food = PtsIndexedFoodDatabase.getInstance(null);
    //do or match
    List<MatchedFood> match = food.retrieveBestMatch(toMatch, false, true, false);
    if (match.size() > 1)
    {
        Food firstMatch = match.get(0).getFood();
        Food secondMatch = match.get(1).getFood();
        Log.d(TAG, "matched compare: " + firstMatch + " * with * " + secondMatch);
        comparison = makeComparisonResultString(firstMatch, secondMatch);
    }
    return comparison;
}
```

最后，清单 17-16 显示了“添加”的代码。首先，代码使用 `WordMatcher` 匹配“添加”；如果匹配，代码将第一个字符串之后的所有文本作为自由文本。然后它使用自由文本作为要添加的食物名称。代码假设“添加”始终是用户语句中的第一个单词。

### 清单 17-16：添加匹配

```
public Food addFreeText(String toMatch)
{
    Food toAdd = null;
    WordMatcher dc = new WordMatcher("add");
    String [] tokens = toMatch.split("\\s");
    if (dc.isIn(tokens) && tokens.length > 1)
    {
        //after the first space
        String freeText = toMatch.substring(toMatch.indexOf(" ") + 1);
        Log.d(TAG, "matched add " + freeText);
        toAdd = new Food(freeText);
    }
    return toAdd;
}
```

虽然这些实现所做的假设可能使它们看起来不够理想，但它们在真实语音输入上表现稳健。这些实现具有单词识别的优势，即能抵抗插入的单词以及单词出现的顺序。这些优势可能意味着用户输入更加容易。

## 考虑顺序

上一节展示了不需要应用程序考虑顺序的多部分命令的实现。该方法忽略了冲突的可能性，并做出了可能导致某些识别失败的假设。本节探讨了几种考虑顺序的方法。这些方法需要一些处理，并对用户输入施加更多约束。

考虑顺序来匹配多部分命令要求您的应用程序引入一个新对象 WordList。WordList 的源代码在清单 17-17 中。WordList 将字符串拆分为标记，然后 `getStringAfter()` 允许匹配方法检索源字符串中某个索引之后的字符串。`getStringWithout()` 允许代码检索不包含某些单词的字符串版本。

### 清单 17-17：按位置提取语句部分

```
public class WordList
{
    private String [] words;

    private String source;

    public WordList(String source)
    {
        this.source = source;
        words = source.split("\\s*");
    }

    public String getStringAfter(int wordIndex)
    {
        int startAt = wordIndex + 1;
        if (startAt >= words.length)
            return "";

        StringBuilder sb = new StringBuilder();
        for (int i = startAt; i < words.length; i++)
        {
            sb.append(words[i]).append(" ");
        }
        return sb.toString();
    }

    public String getStringWithout(int indexToRemove)
    {
        if (indexToRemove >= words.length)
        {
            return "";
        }
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < words.length; i++)
            if (i != indexToRemove)
                sb.append(words[i]).append(" ");
        return sb.toString();
    }
}
```

您还需要在 WordMatcher 内部添加一些方法来帮助识别任何匹配的位置。清单 17-18 显示了必要的方法，清单 17-1 显示了 WordMatcher 的其余部分。

### 清单 17-18：WordMatcher 中用于识别匹配位置的其他方法

```
public int isInAt(String [] wordsIn)
{
    int which = NOT_IN;
    for (String word : wordsIn)
        which = isInAt(word);
    if (which != NOT_IN)
    {
        break;
    }
    return which;
}

public int isInAt(String wordCheck)
{
    int which = NOT_IN;
    int ct = 0;
    for (String word : words)
        if (word.equals(wordCheck))
        {
            which = ct;
            break;
        }
    ct++;
    return which;
}
```

使用这两个实用工具，您可以实现位置感知匹配。清单 17-19 显示了“添加”，清单 17-20 显示了“移除”，清单 17-21 显示了“比较卡路里”。

匹配“移除”和“添加”需要相同的第一步。首先，代码识别“添加”或“移除”。然后，代码处理“添加”或“移除”单词之后的剩余文本。对于“添加”，代码将所有剩余字符串作为自由文本，并将其用作新食物名称。对于“移除”，代码将剩余字符串与食物数据库匹配，并将最佳匹配识别为要移除的食物。例如，在处理用户语句“移除红葡萄”时，代码将识别“移除”，然后将剩余的“红葡萄”字符串传递给食物数据库。

选择命令单词之后的文本允许代码忽略用户在静态命令单词之前可能添加的任何单词。例如，用户可能会说“苹果 移除 葡萄”之类的话。如果语音提示在用户说别的话时出现，就可能发生这种情况。非顺序方法可能会出现问题，移除苹果而不是葡萄，因为苹果出现的次数和葡萄一样多，而且它出现在前面。相比之下，使用顺序方法，代码可以忽略命令单词之前的任何单词，从而正确地忽略苹果并仅考虑葡萄。

对于比较食物，代码需要在同一搜索字符串中识别两种食物。如果没有顺序，可能会导致错误匹配。例如，如果用户通过说“apple avocado”来执行比较命令，FTS 查询可能会返回两种 apple，而不是 apple 和 avocado。为处理此问题，清单 17-21 中的代码执行两次查询。代码在第二次查询之前移除第一个匹配的单词。对于输入“apple avocado”，移除第一个匹配项 apple，允许代码在第一次查询中识别 apple，在第二次查询中识别 avocado。

### 清单 17-19：使用命令“添加”之后的自由文本作为食物名称创建新 Food

```
public Food addFreeText(String toMatch)
{
    Food toAdd = null;
    WordList wordList = new WordList(toMatch);
    WordMatcher dc = new WordMatcher("add");
    int matchIndex = dc.isInAt(wordList.getWords());
    if (matchIndex >= 0)
    {
        String freeText = wordList.getStringAfter(matchIndex);
        if (freeText.length() > 0)
        {
            Log.d(TAG, "matched add " + freeText);
            toAdd = new Food(freeText);
        }
    }
    return toAdd;
}
```

### 清单 17-20：选择命令“移除”之后提到的食物作为要移除的食物

```
public Food removeExistingFood(String toMatch)
{
    Food removed = null;
    WordList wordList = new WordList(toMatch);
    WordMatcher dc = new WordMatcher("remove");
    int matchIndex = dc.isInAt(wordList.getWords());
    if (matchIndex > 0) {
        String freeText = wordList.getStringAfter(matchIndex);
        FtsIndexedFoodDatabase food = 
            FtsIndexedFoodDatabase.getInstance(null);
        List<MatchedFood> match = 
            food.retrieveBestMatch(freeText, false, true, false);
        if (match.size() > 0) {
            Food toRemove = match.get(0).getFood();
            Log.d(TAG, "matched remove " + toRemove);
            removed = toRemove;
        }
    }
    return removed;
}
```

### 清单 17-21：通过运行两次查询比较两种食物

```
public String compareCalories(String toMatch) {
    String comparison = null;
    FtsIndexedFoodDatabase food = FtsIndexedFoodDatabase.getInstance(null);
    List<MatchedFood> match = 
        food.retrieveBestMatch(toMatch, false, true, false);
    if (match.size() > 0) {
        MatchedFood matchedFood = match.get(0);
        Food firstMatch = matchedFood.getFood();
        // remove the first term of the matched string so
        // that the food won't be matched again
        WordList wordlist = new WordList(toMatch);
        String withoutFirstMatch = 
            wordlist.getWordsWithoutFirstWord(
                matchedFood.getFirstMatchTermIndex());
        List<MatchedFood> matchSecond = 
            food.retrieveBestMatch(withoutFirstMatch, false, true,
                false);
        if (matchSecond.size() > 0) {
            Food secondMatch = matchSecond.get(0).getFood();
            Log.d(TAG, "matched compare: " + firstMatch + " with "
                + secondMatch);
            comparison = 
                makeComparisonResultString(firstMatch, secondMatch);
        }
    }
    return comparison;
}





### 试试看

选择“Food Dialogue Matcher Playground”按钮。单击“Edit and Compare”按钮后，您可以说本节中描述的三个命令中的任何一个。您可以使用“Matching Preferences”菜单选项来尝试使用有序和无序匹配。

## 使用语法

单词识别不是唯一的匹配算法。您可以考虑的一种替代方案是使用语法。语法适用于本章所述场景之外的场景。本节简要介绍如何使用语法，并提供了更多信息的链接。

您可以使用的一种语法是 JSGF（Java Speech 语法格式）（http://java.sun.com/products/java-media/speech/forDevelopers/JSGF/）。像 Sphinx（http://cmusphinx.sourceforge.net/2011/05/building-pocketsphinx-on-android/）这样的项目包含用于处理 JSGF 语法的代码。

使用 JSGF 语法，您可以使用以下规则定义 add 命令：

`<addcommand> = <add> <apple | pear | grape>`

前面的语法指定了一个名为“addcommand”的规则，该规则匹配单词“add”，后面跟着“apple”、“pear”或“grape”。使用带有该规则的语法，当用户想要添加三种指定食物中的一种时，应用可以匹配。

JSGF 语法非常灵活。您可以使用通配符运算符进一步扩展它，以便处理预期命令单词之间插入的单词。您可以创建一组可组合、可重用的规则。您可以对某些单词加权，使其比其他单词更重要。您可以对某些规则打标记，以帮助代码识别结果。

使用语法的优势在于它可以处理复杂的语音模式。如果您正在尝试实现一个具有多个部分和多种变体的多部分命令，或者希望从一个提示中提供许多语音命令，那么使用语法可能比单词识别更好的方法。对于简单的命令，例如本章讨论过的命令，限制用户遵循语法规范以及使用语法的处理开销可能不值得。

## 摘要

执行语音识别后，Android 会返回一系列字符串，表示用户可能说的话。本章介绍了各种方法来确定这些字符串是否与所需的命令单词匹配。要实现此匹配，您的应用可能需要使用内存匹配、查询持久化存储、匹配多个命令部分，或确定各部分出现的顺序。

要处理内存匹配，本章介绍了使用内存类，该类使用 `Set` 来表示静态关键字。要处理查询持久化存储，本章介绍了如何使用 Android 内置的 FTS 搜索或 Lucene。要处理有序和无序的多部分命令，本章展示了一些可能的实现方法。要捕获自由文本并以更高的准确性处理多部分命令，本章展示了如何根据用户语句中单词出现的顺序来匹配命令单词。此外，本章介绍了如何使用两种索引策略（词干提取和语音索引）来简化匹配。

本章介绍的技术描述了如何匹配识别结果以创建语音命令。这些语音命令表示用户可以激活的单个功能。下一章描述了将这些命令组合在一起以创建语音动作的技术，这些语音动作可以具有多个功能并跨越多个轮次。此外，它还描述了以用户友好且模块化的方式执行语音动作所需的软件组件。

## 执行语音动作

### 本章内容

- 用于定义和执行语音动作的软件组件
- 用于语音动作的 AlertDialog
- 多轮语音动作
- 最大程度降低识别失败的最佳猜测
- 诊断识别失败

第 17 章详细介绍了匹配。Android 的语音识别器很少返回单个结果。相反，它返回一系列可能的字符串，表示用户可能说的话。匹配涉及将这些字符串与语音用户界面（VUI）期望的所需命令单词进行比较。

如果您的 VUI 足够简单，可以直接在 receiveWhatWasHeard() 方法中以第 17 章的方式实现匹配。但是，要包含改善可用性的功能并组织多轮语音动作，您可以从本章描述的一些额外代码中受益。

本章中的代码可帮助您将 VUI 组织为 VoiceAction 对象并执行它们。该代码还提供了一些方法来改善 VUI 的可用性，展示了您的应用如何在识别失败时做出最佳猜测并做出响应。为了说明这些概念，本章中的代码创建了第 17 章介绍的食物对话示例的改进版本。

## 食物对话 VUI 设计

第 17 章实现的食物 VUI 设计存在多个缺陷：

- 它未使用任何索引，因此应用程序无法理解命令的频率高于必要。
- 它没有多轮语音动作，因此用户永远无法为任何新食物添加卡路里，也无法取消删除操作。
- 应用程序在任何命令后从不说出任何回复，因此，例如，用户无法知道是否成功添加或删除了食物。
- 如果识别失败，代码只会报告“我不知道”，而不是尝试诊断原因或做出最佳猜测。

为解决这些不足，改进后的食物 VUI 设计包含两个语音动作：食物查找和食物编辑。用户通过按钮按下激活其中任何一个。表 18-1 描述了语音动作中命令的轮次。

### 表 18-1：多轮食物对话的 VUI 设计

| 语音动作 | 命令 | 轮次 |
| :--- | :--- | :--- |
| 食物查找 | FoodLookup | 轮次 1：用户说“<foodname>。”应用回复“<foodname> 有 X 卡路里。” |
| 食物编辑 | AddFood | 轮次 1：用户说“add <new food name>。”<br>轮次 2：应用说“<new food name> 有多少卡路里？”<br>用户说一个数字或“cancel。”应用回复“已添加 <new food name>，卡路里为 <calories>”或“已取消”（如果用户说“cancel”）。 |
| 食物编辑 | RemoveFood | 轮次 1：用户说“remove <foodname>。”<br>轮次 2：应用说“您确定要删除 <foodname> 吗？”<br>用户说“Yes”或“No”或“Cancel。”应用回复“已删除 <foodname>”或“已取消”（如果用户说“cancel”）。 |

此外，VUI 添加了几项更友好对话所需的功能：

- 使用隐式提示：为了让用户了解其语音动作的结果，设计在删除和添加命令中使用隐式提示来报告删除了或添加了哪种食物。
- 识别失败时提供反馈：如果应用无法将用户说的话与任何预期输入匹配，它会做出最佳猜测。如果无法猜测，它会尝试诊断识别失败的原因，并向用户提供反馈。
- 允许取消：在任何语音提示时，都允许用户说“cancel”来结束对话。

本章的其余部分将向您展示如何实现此 VUI 设计。

### 试试看

使用“多轮食物对话”按钮来探索 VUI 的工作原理。

## 定义和执行语音动作

在 GUI 中，应用有各种 API 来帮助创建带有按钮的 Dialog、显示它们，并在用户单击时做出响应。对于 VUI，则不存在这些内容。此外，Dialog 运行在 UI 线程上，这使得它们互不干扰。同样，VUI 必须确保语音动作不会互相干扰彼此的音频输入和输出。应用必须确保不会同时监听和说话，否则它可能会自说自话。本节描述了定义和执行语音动作所需的缺失代码。

执行语音动作是指图 18-1 所示的五步过程。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_478_0.png)

图 18-1：执行语音动作的各个步骤流程。

执行语音动作涉及的五个步骤如下：

- 1. 激活：用户启动语音动作。用户可以通过按下按钮来完成此操作，但第 19 章描述了其他选项。
- 2. 说话提示：可选地说出一些内容。
- 3. 监听：启动语音识别。
- 4. 说话回复：可选地作为回复说出一些内容。
- 5. 动作：执行某项操作，然后可能开始另一个说话提示或监听步骤。

执行语音动作需要几个类。图 18-2 显示了它们之间的关系。VoiceActionExecutor 控制说话提示、监听，并一次激活一个活动的 VoiceAction。VoiceAction 使用一个或多个 VoiceActionCommands 来解释识别结果。如果 VoiceActionCommands 与识别结果匹配，它们可以采取任何必要操作或说出任何回复。应用以特定于应用的方式激活 VoiceActionExecutor，例如向用户展示一个“按住说话”按钮。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_478_1.png)

图 18-2：语音动作相关类之间的关系





VoiceAction 类似于 GUI 对话框，VoiceActionCommand 类似于 GUI 对话框中的按钮。VoiceActionExecutor 为 VoiceActions 提供了相当于对话框 show() 方法的方法。清单 18-1 显示了 VoiceAction 和 VoiceActionCommand 接口，清单 18-2 显示了 VoiceActionExecutor 的实现。

实现 VUI 需要所有这些组件。例如，实现“食物编辑”语音操作涉及配置 VoiceAction 并使用 VoiceActionExecutor 执行。配置的 VoiceAction 为用户可能说出的每个可能命令（添加食物、移除食物或取消）使用一个 VoiceActionCommand 实现。如果三个 VoiceActionCommand 中的任何一个与识别结果匹配，它们将采取适当操作。接下来，本节描述 VoiceActionExecutor 实现。本章后续章节将探讨如何实现 VoiceAction 和 VoiceActionCommands。

VoiceActionExecutor 使用多种方法控制单个活动 VoiceAction 的语音识别和语音合成执行。要使 VoiceActionExecutor 工作，使用它的代码必须将其 receiveWhatWasHeard() 的结果传递给它。execute() 和 reExecute() 方法允许应用启动和重新启动 VoiceActions。如果 VoiceActionCommand 需要说出某些内容，它可以方便地调用 speak()。在说话提示时，VoiceActionExecutor 确保应用不会同时监听和说话。为实现此功能，它将 EXECUTE_AFTER_SPEAK 作为 utteranceId 传递给其 TTS，使用以下代码：

```
tts.speak(voiceAction.getSpokenPrompt(), TextToSpeech.QUEUE_ADD, null,
TextToSpeechUtils.makeParamsWith(EXECUTE_AFTER_SPEAK));
```

TTS 在说完话后会调用 onDone() 方法，VoiceActionExecutor 将其转发到 onDoneSpeaking()。当 onDoneSpeaking() 接收到等于 EXECUTE_AFTER_SPEAK 的 utteranceId 时，它可以重新启动语音识别，因为它知道应用已完成语音提示的播放。

## 清单 18-1：VoiceAction 和 VoiceActionCommand 的接口

```
public interface VoiceAction
{
/**
* match String in heard, optionally take action and
* call OnNotUnderstoodListener if cannot match.
* @param heard recognition results
* @param confidenceScores score for each String in heard
* /
Boolean interpret(List<String> heard, float[] confidenceScores);
/**
* return the text to show as a prompt when executing <br>
* if there is no prompt, then return null or an empty string
* /
public String getPrompt();
public void setPrompt(String prompt);
/**
* the prompt to speak before presenting the recognition dialog
* /
public String getSpokenPrompt();

public void setSpokenPrompt(String prompt);
public boolean hasSpokenPrompt();

/**
 * to call when interpret cannot understand
 */
public void setNotUnderstood(OnNotUnderstoodListener notUnderstood);
public OnNotUnderstoodListener getNotUnderstood();

/**
 * ignore any responses below this minimum confidence
 */
public float getMinConfidenceRequired();

/**
 * confidence greater than this means
 * {@link OnNotUnderstoodListener#REASON_NOT_A_COMMAND}
 */
public float getNotACommandConfidenceThreshold();
public void setNotACommandConfidenceThreshold(
        float notACommandConfidenceThreshold);

/**
 * confidence less than this means
 * {@link OnNotUnderstoodListener#REASON_INACCURATE_RECOGNITION}
 */
public float getInaccurateConfidenceThreshold();
public void setInaccurateConfidenceThreshold(
        float inaccurateConfidenceThreshold);
}
public interface VoiceActionCommand
{
    boolean interpret(WordList heard, float[] confidenceScores);
}
```

## 清单 18-2：执行 VoiceActions

```
public class VoiceActionExecutor
{
    private static final String TAG = "VoiceActionExecutor";

    private VoiceAction active;
    private SpeechRecognizingActivity speech;

    /**
     * parameter for TTS to identify utterance
     */
    private final String EXECUTE_AFTER_SPEAK = "EXECUTE_AFTER_SPEAK";

    private TextToSpeech tts;

    public VoiceActionExecutor(SpeechRecognizingActivity speech)
{
    this.speech = speech;
    active = null;
}

/**
 * set the tts when it is ready to complete initialization
 */
public void setTts(TextToSpeech tts)
{
    this.tts = tts;
    if (Build.VERSION.SDK_INT >= 15)
    {
        tts.setOnUtteranceProgressListener(new UtteranceProgressListener()
        {
            @Override
            public void onDone(String utteranceId)
            {
                onDoneSpeaking(utteranceId);
            }

            @Override
            public void onError(String utteranceId)
            {
            }

            @Override
            public void onStart(String utteranceId)
            {
            }
        });
    }
    else
    {
        tts.setOnUtteranceCompletedListener(new OnUtteranceCompletedListener()
        {
            @Override
            public void onUtteranceCompleted(String utteranceId)
            {
                onDoneSpeaking(utteranceId);
            }
        });
    }
}

/**
 * external handleReceiveWhatWasHeard must call this
 */
public void handleReceiveWhatWasHeard(List<String> heard,
        float[] confidenceScores)
{
    active.interpret(heard, confidenceScores);
}

private void onDoneSpeaking(String utteranceId)
{
    if (utteranceId.equals(EXECUTE_AFTER_SPEAK))
    {
        doRecognitionOnActive();
    }
}

/**
 * convenient way to just reply with something spoken
 */
public void speak(String toSay)
{
    tts.speak(toSay, TextToSpeech.QUEUE_FLUSH,
                TextToSpeechUtils.EMPTY_PARAMS);
}

/**
 * execute the current active (@link VoiceAction) again speaking
 * extraPrompt before
 */
public void reExecute(String extraPrompt)
{
    if ((extraPrompt != null) && (extraPrompt.length() > 0))
    {
        tts.speak(extraPrompt, TextToSpeech.QUEUE_FLUSH,
                  TextToSpeechUtils.makeParamsWith(EXECUTE_AFTER_SPEAK));
    }
    else
    {
        execute(getActive());
    }
}

/**
 * change the current voice action to this and then execute it, optionally
 * saying a prompt first
 */
public void execute(VoiceAction voiceAction)
{
    if (tts == null)
    {
        throw new RuntimeException("Text to speech not initialized");
    }

    setActive(voiceAction);

    if (voiceAction.hasSpokenPrompt())
    {
        tts.speak(voiceAction.getSpokenPrompt(), TextToSpeech.QUEUE_FLUSH,
                  TextToSpeechUtils.makeParamsWith(EXECUTE_AFTER_SPEAK));
    }
    else
LISTING 18-2 (continued)
{
    doRecognitionOnActive();
}

private void doRecognitionOnActive()
{
    Intent recognizerIntent =
        new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
    recognizerIntent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
        RecognizerIntent.LANGUAGE_MODEL_WEB_SEARCH);
    recognizerIntent.putExtra(RecognizerIntent.EXTRA_PROMPT, getActive()
        .getPrompt());
    speech.recognize(recognizerIntent);
}

private VoiceAction getActive()
{
    return active;
}

private void setActive(VoiceAction active)
{
    this.active = active;
}

code snippet VoiceActionExecutor.java
```

本节描述了如何使用 VoiceActions 和 VoiceActionCommands 定义 VUI。它还描述了 VoiceActionExecutor 及其如何执行 VoiceActions。既然你已经了解了如何运行 VoiceActions，接下来的两个部分将描述实现它们的方法。

## 执行 VoiceActionCommands

VoiceAction 负责匹配识别结果。如果无法匹配结果，它会回调到 OnNotUnderstoodListener（将在清单 18-12 中描述）。

可以使用 MultiCommandVoiceAction 实现 VoiceAction。清单 18-3 显示了其实现。该实现使用 AbstractVoiceAction，其中包含 VoiceAction 接口所需的简单 getter 和 setter 实现。MultiCommandVoiceAction 需要执行多个功能。

- 首先，MultiCommandVoiceAction 使用给定的 VoiceActionCommand 列表来匹配识别结果。它针对每个可能的识别结果遍历每个命令，直到有一个匹配。当多个 VoiceActionCommand 可以匹配特定语句时，VoiceAction 强制执行一项策略，即第一个匹配的命令生效。

- 其次，当没有 VoiceActionCommand 匹配时，MultiCommandVoiceAction 必须通过回调到 OnNotUnderstoodListener 来处理。本章后续章节将解释如何尽量减少这种情况发生的次数，以及在发生时如何处理。





第三，对识别结果进行重复分词以将单个字符串拆分为独立的单词可能效率低下。因此，MultiCommandVoiceAction 使用一个名为 WordList 的辅助类来一次性执行分词。上一章在清单 17-17 中介绍了 WordList。

### 清单 18-3：执行一个或多个 VoiceActionCommands

```java
public class MultiCommandVoiceAction extends AbstractVoiceAction
{
    private static final String TAG = "MultiCommandVoiceAction";

    private List<VoiceActionCommand> commands;

    public MultiCommandVoiceAction(List<VoiceActionCommand> commands)
    {
        this.commands = commands;
    }

    @Override
    public boolean interpret(List<String> heard, float[] confidenceScores)
    {
        boolean understood = false;

        //Android version 4.0 and less devices will have null
        //boolean hasConfidenceScores = (confidenceScores != null);

        // halt after understood something
        for (int i = 0; i < heard.size() && !understood; i++)
        {
            String said = heard.get(i);

            //only check confidence if the app supports it
            boolean exceedsMinConfidence = true;
            if (hasConfidenceScores)
            {
                exceedsMinConfidence =
                    (confidenceScores[i] > getMinConfidenceRequired());
            }

            if (exceedsMinConfidence)
            {
                WordList saidWords = new WordList(said);
                for (VoiceActionCommand command : commands)
                {
                    understood = command.interpret(
                        saidWords, confidenceScores);
                    if (understood)
                    {
                        Log.d(TAG, "Command successful: "
                            + command.getClass().getSimpleName());
                        break;
                    }
                }
            }
        }

        if (!understood)
        {
            if (hasConfidenceScores())
            {
                Log.d(TAG, "VoiceAction unsuccessful: " + getPrompt());
                // interpret confidence so as to provide a reason to
                // notUnderstood

                // check only the highest confidence score, which should be the
                // first
                float highestConfidenceScore = confidenceScores[0];
                if (highestConfidenceScore < 0.0)
                {
                    getNotUnderstood().notUnderstood(heard,
                            OnNotUnderstoodListener.REASON_UNKNOWN);
                }
                else
                {
                    if (highestConfidenceScore <
                            getInaccurateConfidenceThreshold())
                    {
                        getNotUnderstood()
                                .notUnderstood(
                                        heard,
                                        OnNotUnderstoodListener.
                                        REASON_INACCURATE_RECOGNITION);
                    }
                    else if (highestConfidenceScore >=
                            getNotACommandConfidenceThreshold())
                    {
                        getNotUnderstood().notUnderstood(heard,
                                OnNotUnderstoodListener.REASON_NOT_A_COMMAND);
                    }
                    else
                    {
                        getNotUnderstood().notUnderstood(heard,
                                OnNotUnderstoodListener.REASON_UNKNOWN);
                    }
                }
            }
            else
            {
                getNotUnderstood().notUnderstood(heard,
                        OnNotUnderstoodListener.REASON_UNKNOWN);
            }
        }
        return understood;
    }

    protected void add(VoiceActionCommand command)
    {
        commands.add(command);
    }
}
```

MultiCommandVoiceAction 允许你执行自己开发的一组给定的 VoiceActionCommands。但是，某些类型的 VoiceActions 在多个应用中都很有用。拥有一个帮助实现这些功能的实用类会很有帮助。

在开发 GUI 对话框时，开发者并不总是为想要显示的每个对话框创建带有新按钮的新视图。相反，有一个 AlertDialog 类有助于创建常见的对话框。下一节将描述如何扩展 MultiCommandVoiceAction 以实现一个类似于 AlertDialog 但专为语音操作设计的类。该类可帮助你实现常见的语音操作。

## 为语音操作实现 AlertDialog

AlertDialog 在 GUI 中是一个有用的类，因为它们可以轻松创建应用中需要的多种对话框。为语音操作拥有同类类也很有用。为此，你可以使用 VoiceAlertDialog，它扩展了 MultiCommandVoiceAction，并与 MatcherCommand 辅助类和 OnUnderstoodListener 一起使用。

VoiceAlertDialog 不是使用 AlertDialog 拥有的按钮，而是使用口头命令词。它不是使用 OnClickListener 来指示结果，而是使用 OnUnderstoodListener。

要使用 VoiceAlertDialog，应用需为正面、负面或中性词指定 OnUnderstoodListener。此外，应用可以修改以下参数：

- 更改正面、负面和中性命令词。
- 使用“宽松”匹配，该匹配使用诸如词干提取和语音匹配等索引，以更轻松地匹配用户所说的内容。第 17 章更详细地解释了这些工作原理。
- 添加正面、负面和中性之外的新命令。

使用这些类，你可以使用以下代码创建语音命令，该代码摘自 RemoveFood VoiceActionCommand：

```java
final VoiceAlertDialog confirmDialog = new VoiceAlertDialog();
// positive, try all possible ways to find it
confirmDialog.addRelaxedPositive(new OnUnderstoodListener()
{
    @Override
    public void understood()
    {
        Log.d(TAG, "REMOVE: " + foodToRemove);
        FtsIndexedFoodDatabase.getInstance(context).removeFood(
                foodToRemove.getName());
        String toSayRemoved =
                String.format(
                        context.getResources().getString(
                                R.string.food_remove_complete),
                        foodToRemove.getName());
        executor.speak(toSayRemoved);
    });
    String toSay =
            String.format(
                    context.getResources().getString(
                            R.string.food_remove_confirm_prompt),
                    foodToRemove.getName());
    confirmDialog.setPrompt(toSay);
    confirmDialog.setSpokenPrompt(toSay);
```

该代码创建一个语音控制的确认对话框，当用户通过说 "yes" 或 "ok" 做出正面回应时会做出响应。它还通过使用 setPrompt() 和 setSpokenPrompt() 方法更改对话框中原本会是 "title" 字段的内容。

清单 18-4 显示了 VoiceAlertDialog 的实现。清单 18-5 显示了 MatcherCommand 和 OnUnderstoodListener 的实现。

### 清单 18-4：实现是/否/取消 VoiceAction

```java
public class VoiceAlertDialog extends MultiCommandVoiceAction
{
    // use match levels to indicate when you want less
    // to allow less strict matches
    public static final int MATCH_LEVEL_STRICT = 0;
    public static final int MATCH_LEVEL_STEM = 1;
    public static final int MATCH_LEVEL_PHONETIC = 2;
    public static final int MATCH_LEVEL_PHONETIC_LESS_STRICT = 3;

    private String[] yesWords = new String[] { "yes", "ok" };
    private String[] noWords = new String[] { "no" };
    private String[] neutralWords = new String[] { "cancel", "done" };

    public VoiceAlertDialog()
    {
        super(new ArrayList<VoiceActionCommand>());
    }

    /**
     * get the command words from resources
     */
    public VoiceAlertDialog(Context context)
    {
        super(new ArrayList<VoiceActionCommand>());

        yesWords =
            context.getResources().getStringArray(
            R.array.voiceaction_yeswords);

        noWords =
            context.getResources().getStringArray(
            R.array.voiceaction_nowords);

        neutralWords =
            context.getResources().getStringArray(
            R.array.voiceaction_neutralwords);
    }

    /**
     * add your own command to the dialog here if it consists of words
     */
    public void add(OnUnderstoodListener listener, String... words)
    {
        add(new MatcherCommand(new WordMatcher(words), listener));
    }

    public void addPositive(OnUnderstoodListener listener)
    {
        add(listener, yesWords);
    }

    public void addNegative(OnUnderstoodListener listener)
    {
        add(listener, noWords);
    }

    public void addNeutral(OnUnderstoodListener listener)
    {
        add(listener, neutralWords);
    }

    public void addRelaxedPositive(OnUnderstoodListener listener)
    {
        addRelaxedAll(listener, yesWords);
    }

    public void addRelaxedNegative(OnUnderstoodListener listener)
    {
        addRelaxedAll(listener, noWords);
    }

    public void addRelaxedNeutral(OnUnderstoodListener listener)
    {
        addRelaxedAll(listener, neutralWords);
    }
}
```





### 清单 18-4（续）

```java
/**
 * add some command words, but allow for less strict matching
 */
public void addRelaxedAllOnUnderstoodListener(OnUnderstoodListener listener, String... words) {
    add(listener, MATCH_LEVEL_STRICT, words);
    add(listener, MATCH_LEVEL_STEM, words);
    add(listener, MATCH_LEVEL_PHONETIC, words);
    add(listener, MATCH_LEVEL_PHONETIC_LESS_STRICT, words);
}

/**
 * allow matching at different levels of confidence
 */
private void add(OnUnderstoodListener listener, int matchType,
        String... words) {
    WordMatcher matcher;
    switch (matchType) {
    case MATCH_LEVEL_STEM:
        matcher = new StemmedWordMatcher(words);
        break;
    case MATCH_LEVEL_PHONETIC:
        matcher = new SoundsLikeWordMatcher(words);
        break;
    case MATCH_LEVEL_PHONETIC_LESS_STRICT:
        matcher = new SoundsLikeThresholdWordMatcher(3, words);
        break;
    case MATCH_LEVEL_STRICT:
    default:
        matcher = new WordMatcher(words);
        break;
    }
    add(new MatcherCommand(matcher, listener));
}
```
代码片段 VoiceAlertDialog.java

### 清单 18-5：实现 VoiceAlertDialog 所需的辅助类和接口

```java
public class MatcherCommand implements VoiceActionCommand
{
    private WordMatcher matcher;

    private OnUnderstoodListener onUnderstood;

    public MatcherCommand(WordMatcher matcher,
            OnUnderstoodListener onUnderstood)
    {
        this.matcher = matcher;
        this.onUnderstood = onUnderstood;
    }

    @Override
    public boolean interpret(WordList heard, float[] confidence)
    {
        boolean understood = false;
        if (matcher.isIn(heard.getWords()))
        {
            understood = true;
            if (onUnderstood != null)
                onUnderstood.understood();
        }
        return understood;
    }

    public OnUnderstoodListener getOnUnderstood()
    {
        return onUnderstood;
    }

    public interface OnUnderstoodListener
    {
        public void understood();
    }
}
```

VoiceAlertDialog 类是实现多个语音操作的便捷方式。您可以使用它或之前描述的 MultiCommandVoiceAction 类来构建单轮对话。下一节将讨论将语音操作组合在一起以生成多轮对话。

## 实现多轮语音操作

某些语音操作需要多轮交互。例如，语音操作可能需要第二轮来允许用户在继续之前进行确认。除了请求确认之外，某些语音操作还需要多轮交互，以便用户输入所需的所有信息。

本节将探讨如何为食物对话的“编辑食物”语音操作实现此类多轮语音操作。在对话的第一轮中，用户激活 AddFood 或 RemoveFood VoiceActionCommands 并指定每个命令所需的部分输入。然后 VoiceActionCommands 通过执行 VoiceAction 启动第二轮，以收集剩余所需的输入。

### 实现多轮 AddFood

添加食物需要两个信息：名称和卡路里数量。用户使用两轮来一次指定一条信息。AddFood（如清单 18-6 所示）实现了第一轮。

### 清单 18-6：匹配添加命令词，然后启动新一轮以询问卡路里数量。

```java
public class AddFood implements VoiceActionCommand
{
    private static final String TAG = "AddFood";

    private WordMatcher match;
    private VoiceActionExecutor executor;

    private FtsIndexedFoodDatabase foodFts;
    private Context context;

    public AddFood(Context context, VoiceActionExecutor executor,
            FtsIndexedFoodDatabase foodFts, boolean relaxed)
    {
        String[] commandWords =
                context.getResources().getStringArray(R.array.food_add_command);
        Log.d(TAG, "add words: " + Arrays.toString(commandWords));

        if (relaxed)
        {
            // match "add" if 3 of the 4 soundex characters match
            // allows it to match add (code: A300) with bad (code: B300)
            match = new SoundsLikeThresholdWordMatcher(3, commandWords);
        }
        else
        {
            // match only if the use says "add" exactly
            match = new WordMatcher(commandWords);
        }

        this.context = context;
        this.executor = executor;
        this.foodFts = foodFts;
    }

    @Override
    public boolean interpret(WordList heard, float[] confidenceScores)
    {
        boolean understood = false;

        //match first part: "add"
        int matchIndex = match.isInAt(heard.getWords());
        if (matchIndex >= 0)
        {
            //match second part: the food name
            String freeText = heard.getStringAfter(matchIndex);
            if (freeText.length() > 0)
            {
                String foodToAdd = freeText;

                // first command
                VoiceActionCommand askForCalories =
                new AskForCalories(context, executor, foodFts,
                foodToAdd);
                String calPromptFormat =
                context.getString(R.string.food_add_calories_prompt);
                String calPrompt = String.format(calPromptFormat, foodToAdd);
                // second command
                CancelCommand cancel = new CancelCommand(context, executor);
                // match either command, cancel first
                MultiCommandVoiceAction responseAction =
                new MultiCommandVoiceAction(Arrays.asList(cancel,
                askForCalories));
                // speak and display the same prompt when executing
                responseAction.setPrompt(calPrompt);
                responseAction.setSpokenPrompt(calPrompt);
                // retry if did not understand
                responseAction.setNotUnderstood(new WhyNotUnderstoodListener(
                context, executor, true));
                understood = true;
                executor.execute(responseAction);
            }
        }
        return understood;
    }
}
```
代码片段 AddFood.java

第一轮涉及用户通过说“add”激活命令，并通过说出食物名称来指定所需信息的一部分。如果 AddFood 的 interpret() 方法找不到其中任何一项，它将返回 false 并失败。否则，它将启动第二轮，使用包含两个 VoiceActionCommands 的 MultiCommandVoiceAction。一个是 CancelCommand，用于允许用户停止当前轮次；另一个是 AskForCalories，用于查询用户卡路里数量。

此 VoiceAction 具有两个有助于改善可用性的功能。首先，它会朗读提示：“<食物名称> 有多少卡路里？” 提示完成两件事：它让用户知道下一步说什么，并且它隐含地确认应用程序了解用户想要添加哪种食物。

其次，如果用户不认识卡路里提示中使用的食物名称，他们可以取消，因为他们知道语音识别失败了。

清单 18-7 显示了 AskForCalories 的代码。AskForCalories 匹配识别结果中的任何数字，完成将食物添加到数据库，并在完成时朗读提示以通知用户。

### 清单 18-7：匹配卡路里数量并添加新食物

```java
public class AskForCalories implements VoiceActionCommand
{
    private String foodToAdd;
    private FtsIndexedFoodDatabase foodFts;
    private VoiceActionExecutor executor;
    private Context context;

    public AskForCalories(Context context, VoiceActionExecutor executor,
            FtsIndexedFoodDatabase foodFts, String foodToAdd)
    {
        this.context = context;
        this.executor = executor;
        this.foodFts = foodFts;
        this.foodToAdd = foodToAdd;
    }

    @Override
    public boolean interpret(WordList heard, float[] confidenceScores)
    {
        boolean understood = false;
        // look for a number within "heard"
        for (String word : heard.getWords())
        {
            if (isNumber(word))
            {
                String responseFormat =
                        context.getResources().getString(
                                R.string.food_add_result);

                String response =
                        String.format(responseFormat, foodToAdd, word);

                // insert food
                foodFts.insertFood(foodToAdd, Float.parseFloat(word));
                executor.speak(response);
                understood = true;
            }
        }
        return understood;
    }

    private boolean isNumber(String word)
    {
        boolean isNumber = false;
        try
        {
            Integer.parseInt(word);
            isNumber = true;
        }
        catch (NumberFormatException e)
        {
            isNumber = false;
        }
        return isNumber;
    }
}
```




## 实现多轮 RemoveFood

用户通过说出“remove”和食物名称来移除食物。RemoveFood 通过匹配“remove”命令词并使用数据库匹配口述的食物名称来识别此操作。由于用户无法撤销移除食物的操作，RemoveFood 会启动 VoiceAlertDialog，以便用户在删除前进行确认。

清单 18-8 展示了 RemoveFood 的实现。

### 清单 18-8：匹配 remove 命令词并在采取行动前确认

```java
public class RemoveFood implements VoiceActionCommand
{
   private static final String TAG = "RemoveFood";
   private WordMatcher match;
   private Context context;
   private VoiceActionExecutor executor;
   private FtsIndexedFoodDatabase foodFts;
   private boolean relaxed;
   public RemoveFood(Context context, VoiceActionExecutor executor,
         FtsIndexedFoodDatabase foodFts, boolean relaxed)
   {
      String[] commandWords =
         context.getResources().getStringArray(
         R.array.food_remove_command);
      if (relaxed)
      {
         // match "remove" if 3 of the 4 soundex characters match
         match = new SoundsLikeThresholdWordMatcher(3, commandWords);
      }
      else
      {
         //exact match
         match = new WordMatcher(commandWords);
      }
      this.context = context;
      this.executor = executor;
      this.foodFts = foodFts;
      this.relaxed = relaxed;
   }
   public boolean interpret(WordList heard, float[] confidence)
   {
      Food toRemove = null;
      //match "remove"
      int matchIndex = match.isInAt(heard.getWords());
      //match the food to remove
      if (matchIndex > 0)
      {
         String freeText = heard.getStringAfter(matchIndex);
         List<MatchedFood> match;
         if (relaxed)
             // for relaxed add prefix matching
             match = foodFts.retrieveBestMatch(freeText, true, true, false);
         else
             match = foodFts.retrieveBestMatch(freeText, false, true, false);
         if (match.size() > 0)
             toRemove = match.get(0).getFood();
      }

      //start another VoiceAction
      //to confirm before removing
      if (toRemove != null) {
          final Food foodToRemove = toRemove;
          final VoiceAlertDialog confirmDialog = new VoiceAlertDialog();
          // add listener for positive response
          // use relaxed matching to increase chance of understanding user
          confirmDialog.addRelaxedPositive(new OnUnderstoodListener() {
              @Override
              public void understood() {
                  Log.d(TAG, "REMOVE!: " + foodToRemove);
                  FtsIndexedFoodDatabase.getInstance(context).removeFood(
                      foodToRemove.getName());
                  String toSayRemoved =
                      String.format(
                          context.getResources().getString(
                              R.string.food_remove_complete),
                          foodToRemove.getName()));
                  executor.speak(toSayRemoved);
              }
          });

          //prompt for the confirm VoiceAction
          String toSay = String.format(
              context.getResources().getString(
                  R.string.food_remove_confirm_prompt),
              foodToRemove.getName());
          confirmDialog.setPrompt(toSay);
          confirmDialog.setSpokenPrompt(toSay);

          // if the user says anything else besides the yes words cancel
          confirmDialog.setNotUnderstood(new OnNotUnderstoodListener() {
              @Override
              public void notUnderstood(List<String> heard, int reason) {
                  String toSayCancelled = context.getResources().getString(
                      R.string.voiceaction_cancelled_response);
                  executor.speak(toSayCancelled);
              }
          });
          executor.execute(confirmDialog);
      }
      return (toRemove != null);
   }
}
```

> 使用 Android 资源来定义所有提示和命令词。此外，使用 String.format 语法来构建任何提示。这样做可以利用 Android 的资源机制来支持多种语言，即使它们具有不同的语法结构。

AddFood 和 RemoveFood 是实现 Food Edit 语音操作的两个 VoiceActionCommands。成功使用后，这些命令允许用户操作食物数据库。然而，本章尚未描述应用可以做什么来帮助用户成功。接下来的两个部分展示了如何降低失败的可能性，以及如果发生失败如何响应，以免失败重复发生。

## 做出最佳猜测

如果应用无法精确匹配用户所说的话，也许可以做出最佳猜测。当猜测正确时，应用看起来会正常工作。当不正确时，用户将不得不等待，因为应用做出了错误的响应。只要应用猜对的次数多于猜错的次数，且错误响应不会过度惹恼用户，继续做出最佳猜测就是个好主意。应用可以通过放宽匹配严格性或利用领域知识做出有根据的猜测来进行最佳猜测。

### 放宽匹配严格性

为了说明放宽匹配严格性的工作原理，请考虑 FoodLookup VoiceActionCommand。FoodLookup 是一个 VoiceActionCommand 示例，很可能难以理解用户说的话。它需要匹配动态命令词，这些词由食物数据库中的任何食物组成。数据库中可能有大量食物，有些可能难以理解。因此，FoodLookup 必须做额外工作来找到匹配项。如果它依赖过于严格的匹配，由于 FoodLookup 无法理解，用户将不得不经常重试。

为了提高匹配的机会，FoodLookup 执行多次数据库搜索，每次使用更宽松的搜索条件。条件越宽松，正确结果越依赖数据库的排名机制。此外，数据库索引对所有食物名称使用 FTS 的词干提取器。第 17 章描述了使用 FTS 数据库和词干提取器。这两种策略都允许 FoodLookup 做出最佳猜测，并增加其理解用户的次数。清单 18-9 展示了代码。

### 清单 18-9：在必要时使用宽松条件搜索匹配项

```java
public class FoodLookup implements VoiceActionCommand
{
    private static final String TAG = "FoodLookup";
    private VoiceActionExecutor executor;
    private FtsIndexedFoodDatabase foodFts;
    private Context context;

    public FoodLookup(Context context, VoiceActionExecutor executor,
                      FtsIndexedFoodDatabase foodFts)
    {
        this.context = context;
        this.executor = executor;
        this.foodFts = foodFts;
    }

    public boolean interpret(WordList heard, float[] confidence)
    {
        boolean success = false;
        boolean or = false;
        boolean prefix = false;
        boolean phrase = true;
        String said = heard.getSource();
        List<MatchedFood> foods =
                foodFts.retrieveBestMatch(said, prefix, or, phrase);

        // phrase query
        if (foods.size() == 0)
        {
            or = false;
            prefix = false;
            phrase = true;
            foods = foodFts.retrieveBestMatch(said, prefix, or, phrase);
        }

        // word query
        if (foods.size() == 0)
        {
            or = false;
            prefix = false;
            phrase = false;
            foods = foodFts.retrieveBestMatch(said, prefix, or, phrase);
        }

        // word or query
        if (foods.size() == 0)
        {
            or = true;
            prefix = false;
            phrase = false;
            foods = foodFts.retrieveBestMatch(said, prefix, or, phrase);
        }

        // word, prefix, or query
        if (foods.size() == 0)
        {
            or = true;
            prefix = true;
            phrase = false;
            foods = foodFts.retrieveBestMatch(said, prefix, or, phrase);
        }

        if (foods.size() > 0)
        {
            Food heardFood = foods.get(0).getFood();
            String resultFormat =
            context.getResources().getString(
            R.string.food_lookup_result);
            String toSay =
            String.format(resultFormat, heardFood.getName(),
            heardFood.getFormattedCalories());
            Log.d(TAG, "heard a food " + heardFood);
            success = true;
            executor.speak(toSay);
        }
        return success;
    }
}
```

FoodLookup 按以下顺序执行一系列查询：

- 1. 短语查询：将整个识别短语与数据库中的食物进行匹配。
- 2. 单词查询：放宽短语要求，但所有单词仍必须匹配。
- 3. 单词或查询：将查询从 AND 查询转换为 OR 查询。
- 4. 单词、前缀或查询：添加前缀匹配。

除了这些放宽之外，代码还可以在单词的语音形式上使用相同的查询。这将需要创建并填充新的数据库字段或使用 Lucene 的索引机制。

这些多次数据库搜索的结果是一个 VoiceActionCommand，它使用数据库提供的功能来对用户说的话做出最佳猜测。

### 放宽命令之间的严格性

FoodLookup 展示了一个放宽其搜索条件的单个命令示例。当应用具有多个命令的 VoiceAction 时，您可能希望它先使用严格条件尝试所有可能的命令，然后仅在必要时再使用更宽松的条件重试。这样，每个命令在求助于宽松匹配之前都有平等的匹配机会。要实现此功能，您的


app can create multiple versions of a VoiceCommandAction, each with different levels of relaxed matching, and call them in order.

Listing 18-10 shows code that creates the Food Edit voice action. It includes two instances of addCommand and removeCommand with different values of relaxed. The commands that have relaxed set to true use less strict matching criteria. Including both in the list of VoiceActionCommands causes the voiceAction to match strict add and remove first. If it cannot match the strict versions, it then tries the relaxed versions.

### LISTING 18-10: Creates a VoiceAction that uses two levels of matching strictness

```
private VoiceAction makeFoodEdit() {
    FtsIndexedFoodDatabase foodDb =
        FtsIndexedFoodDatabase
            .getInstance(MultiFurnFoodDialogActivity.this);

    // match it with two levels of strictness
    boolean relaxed = false;

    VoiceActionCommand cancelCommand = new CancelCommand(this, executor);
    VoiceActionCommand removeCommand = new RemoveFood(this, executor, foodDb, relaxed);
    VoiceActionCommand addCommand = new AddFood(this, executor, foodDb, relaxed);

    relaxed = true;
    VoiceActionCommand removeCommandRelaxed =
        new RemoveFood(this, executor, foodDb, relaxed);
    VoiceActionCommand addCommandRelaxed =
        new AddFood(this, executor, foodDb, relaxed);

    VoiceAction voiceAction =
        new MultiCommandVoiceAction(Arrays.asList(cancelCommand,
            addCommand, removeCommand, addCommandRelaxed,
            removeCommandRelaxed));

    // don't retry
    voiceAction.setNotUnderstood(new WhyNotUnderstandListener(this,
        executor, false));
    final String EDIT_PROMPT =
        getResources().getString(R.string.food_edit_prompt);
    // no spoken prompt
    voiceAction.setPrompt(EDIT_PROMPT);

    return voiceAction;
}
```

## Making an Educated Guess

Beyond relaxing matching criteria, your app may be able to make an intelligent guess if it takes into account the other information it knows. For example, a calendar app might guess what the user meant based on the current date. How you use such information is dependent on your app. However, it may allow your app to make an educated guess at what the user said when your app has no other way of guessing.

For example, in Digital Recipe Sidekick's voice-controlled recipe reader I utilized knowledge of the user's current progress in the recipe to determine how to respond in ambiguous situations. One example of this is what I call the "green beans problem."

The "green beans problem" occurs when the app does not know what kind of beans the user is referring to in a recipe that has multiple bean types. For example, minestrone soup has three kinds of beans: kidney beans, white beans, and green beans. If a user says "beans," to which bean does it refer?

The app could report three answers — one for each bean type — but it could do better because the app knows which step in the recipe the user is most likely on. For example, if the app thinks the user is cooking a step that contains green beans, it can guess that the user meant "green beans" and not the other two.

In the food dialogue example you might use knowledge of what foods a user dislikes to make an educated guess during a food lookup. For example, if the recognizer only recognized "green," the food database would return "Green Beans," "Green Cabbage," and "Green Onion" and FoodLookup would pick the first to speak to the user. If the app knows that the user does not like beans or onions, it can guess that the user meant cabbage. You could use code such as the code below to filter food lookup results if there are more than one. The code returns the first food, unless it is part of the foods that the user dislikes or if the user dislikes all the recognized foods.

```
private static final Set<String> foodsDislike;

static
{
    foodsDislike = new HashSet<String>();
    foodsDislike.add("Green Onion");
    foodsDislike.add("Green Beans");
}

public static Food pickMostLikelyFood(List<Food> possibleFoods)
{
    if (possibleFoods.size() == 0)
    {
        return null;
    }

    Food mostLikely = possibleFoods.get(0);
    for (Food food : possibleFoods)
    {
        if (!foodsDislike.contains(food.getName()))
        {
            mostLikely = food;
            break;
        }
    }
    return mostLikely;
}
```

A best guess can be a way to disambiguate when there are multiple possible matches and to respond when matching is difficult. However, there are scenarios when a best guess is not possible such as when recognition failure occurs because of external factors. The next section describes how to diagnose and respond in those situations.

## RESPONDING WHEN RECOGNITION FAILS

If an active voice action cannot match any of the recognition results, it fails. In such cases, your app should report failure to the user while providing feedback, if possible, about why it thinks it could not understand. The feedback can help the user be more successful in the future. Without it, a user may continue to make the same mistakes repeatedly and become frustrated.

It is important that an app be conservative when diagnosing why recognition failed. It should send feedback only if it is sure the app will be correct. The trouble is that if an app continually reports feedback to users, they will eventually ignore it, or even worse, become annoyed and uninstall your app.

An app might make several responses when recognition failure occurs:

- > “That is not a command”: The user said something accurate, but it wasn’t a command.
- > “I didn’t hear you well”: The user spoke, but the recognizer was not able to clearly recognize what the user said.
- > “I don’t understand, please try again”: The app cannot determine reliably why it did not understand what the user said. Optionally, the app can show the speech prompt again immediately without requiring the user to reactivate speech recognition.

To handle recognition failure, MultiCommandVoiceAction diagnoses why and WhyNotUnderstoodListener reports feedback to the user. MultiCommandVoiceAction diagnoses the cause of the failure by examining the highest confidence score from the EXTRA_CONFIDENCE_SCORES recognizer output and using the thresholds shown in Table 18-2. You saw MultiCommandVoiceAction in Listing 18-3. Listing 18-11 shows WhyNotUnderstoodListener. Listing 18-12 shows the OnNotUnderstoodListener interface.

### TABLE 18-2: Which Confidence Scores Result in which Diagnosis and Feedback

| DIAGNOSIS | CONFIDENCE RANGE | FEEDBACK |
| :--- | :--- | :--- |
| Inaccurate recognition | 0.0 to 0.3 | I did not understand because I did not hear you well. |
| Don't understand | 0.3 to 0.9 | I did not understand. |
| Not a command | 0.9 to 1.0 | <most likely recognition> is not a command. |

### LISTING 18-11: Determines how to reply if recognition failed

```
public class WhyNotUnderstoodListener implements OnNotUnderstoodListener
{
    private Context context;
    private boolean retry;
    private VoiceActionExecutor executor;

    public WhyNotUnderstoodListener(Context context,
            VoiceActionExecutor executor, boolean retry)
    {
        this.context = context;
        this.executor = executor;
        this.retry = retry;
    }

    @Override
    public void onNotUnderstood(List<String> heard, int reason)
    {
        String prompt;
        switch (reason)
        {
            case OnNotUnderstoodListener.REASON_INACCURATE_RECOGNITION:
                prompt =
                        context.getResources().getString(
                                R.string.voiceaction_inaccurate);
                break;

            case OnNotUnderstoodListener.REASON_NOT_A_COMMAND:
                String firstMatchingWord = heard.get(0);
                String promptFormat =
                        context.getResources().getString(
                                R.string.voiceaction_not_command);
                prompt = String.format(promptFormat, firstMatchingWord);
                break;

            case OnNotUnderstoodListener.REASON_UNKNOWN:
            default:
                prompt =
                        context.getResources().getString(
                                R.string.voiceaction_unknown);
                break;
        }

        if (retry)
        {
            String retryPrompt =
                    context.getResources().getString(
                            R.string.voiceaction_retry);
            prompt = prompt + retryPrompt;
            executor.reExecute(prompt);
        }

}
```





### 清单 18-11（续）

```
} else
    executor.speak(prompt);
}
}
```

### 清单 18-12：当 VoiceAction 未匹配时调用

```
public interface OnNotUnderstoodListener
{
/**
 * no explanation
 */
public static final int REASON_UNKNOWN = 0;
/**
 * Recognition was inaccurate, perhaps because of poor audio quality
 */
public static final int REASON_INACCURATE_RECOGNITION = 1;
/**
 * Recognition was accurate, but no match was found
 */
public static final int REASON_NOT_A_COMMAND = 2;
/**
 * didn't understand the user's utterance for a particular reason
 * and provide some contextual information to construct useful feedback
 */
public void notUnderstood(List<String> heard, int reason);
}
```

以下各部分将详细描述每种诊断。

### 确定不是命令

如果用户说出的内容具有较高的识别置信度，他们可能说的并非命令。高置信度意味着他们讲得足够清晰，识别器能够理解。这意味着，如果语音操作未匹配用户所说的内容，原因不太可能是识别不准确。相反，很可能是因为用户说错了词。

此外，由于用户讲得清晰，当用户重试时，识别器很可能会返回相似的结果。这可能导致一种令人沮丧的情况：用户一遍又一遍地重复同一命令，而语音识别器每次都能识别出来。因为用户说的并非真正的命令，应用永远无法识别它。

为避免此问题，您的应用应告知用户他们所说的内容不是命令。提供反馈的两种可能方式是：

- 纠正用户：应用可以告诉用户他们所说的内容不是命令。为此，它必须从可能的识别结果中选择一条作为用户想要表达的文本，然后说明识别出的文本不是命令。问题是，通常第一个识别结果并非用户想要表达的内容。在这种情况下，反馈将不包含用户所说的词语。

- 指导用户：应用可以告诉用户可能的命令有哪些。这避免了纠正用户的问题，但可能会导致用户觉得烦人的长篇大论。

使用这两种反馈方式中的任何一种，如果识别器将“broccoli”识别为“brooklyn, rocklin, or rockledge”（按此顺序），应用可以回复“Brooklyn 不是命令”或“请说出食物名称。”

要确定用户说出的词是否不是命令，MultiCommandVoiceAction 检查识别器返回的最高置信度是否大于 0.9。如果是，OnNotUnderstoodListener 会告诉用户第一个可能的识别结果不是命令。

### 确定识别不准确

识别不准确可能由多种原因引起。如果应用接收到的音频质量较差，可能会导致识别不准确。也可能是因为用户没有使用正确的语音卫生习惯——例如大喊大叫或过度发音。另一个原因可能是用户身处嘈杂环境，环境干扰降低了识别器的准确性。无论原因是什么，告诉用户识别不准确是失败的原因，可能会提高后续尝试的成功率，因为如果用户下次说话更正确，识别准确性将得到提高。

要检查识别是否不准确，MultiCommandVoiceAction 检查识别器返回的最高置信度是否低于 0.3 的阈值。

### 未理解

如果置信度分数介于识别不准确和非命令诊断的阈值之间，应用无法确定识别失败的原因，必须报告未知原因的失败。一种可能帮助用户恢复的方法是重新启动语音操作。当激活语音需要花费相当长时间时，自动重试很有用。此外，如果用户正在进行多轮语音操作，重新启动当前轮次很有用，因为如果失败导致他们必须从头开始，他们可能会感到沮丧。另一方面，一个拒绝停止提问的语音识别提示会让用户不安。为避免这种情况，您应该提供一种方式让用户取消语音操作。

### 摘要

本章为您提供了利用第 17 章学到的匹配技术创建模块化、用户友好型 VUI 所需的所有代码。使用本章描述的技术，您的应用可以定义和执行多轮语音操作。为了在语音识别器识别不佳时提高可用性，本章展示了应用如何做出最佳猜测并提供关于识别失败原因的有用反馈。本章还强调了如何通过向 VUI 添加其他功能（例如允许用户取消）来进一步提高可用性。

在设计 VUI 时，本部分需要解决的一个可用性问题仍然存在：如何激活语音识别。使用按钮启动语音操作对于某些任务可能有局限性。为了在更广泛的场景中使用 Android 的 TTS 和语音识别功能，有时不需要用户触摸按钮来激活它是有用的。幸运的是，应用可以通过按钮按压之外的许多其他方式来激活语音。第 19 章描述了您可以用来创建免提和免眼 VUI 的几种技术。

## 19

## 实现语音激活

### 本章内容

- 使用 Android 传感器和连续语音识别激活语音
- 使用 Service 持续运行语音激活

用户要使用语音识别，必须做的第一件事是告诉应用开始识别。用户可以采用的一种方式（前几章依赖的方式）是按下按钮。然而，按下按钮假设用户正在查看屏幕并能触摸它。情况并非总是如此。对于某些任务，例如开车时发送电子邮件，用户需要以免提和免眼的方式激活语音识别。在这种情况下，应用需要超越按钮的不同语音激活技术。幸运的是，Android 的传感器为您提供了多种实现语音激活的方式。

除了决定应用如何实现语音激活外，您还必须决定用户何时可以激活它。用户可能只需要在使用应用时激活语音，或者可能需要在任何时候激活语音，即使应用未运行。

本章介绍了四种语音激活实现（如表 19-1 所示），这些实现使用本书其他章节讨论的传感器技术。它还描述了如何使用服务持续运行语音激活。

### 表 19-1：使用 Android 传感器进行语音激活的四种不同方式

| 名称 | 技术 | 如何操作 |
|---|---|---|
| 移动 | 物理传感器 | 以足够加速度移动手机 |
| 拍手 | 麦克风 | 发出一次拍手声或大声噪音 |
| 说 Hello | 直接语音识别 | 说 "hello" |
| NFC 扫描 | NFC | 扫描具有特定 MIME 类型的 NFC |

### 试试看

您可以通过使用“试试语音”按钮并将激活方法更改为其他选项来尝试不同的语音激活方法。您还可以使用“写入语音激活标签”菜单选项来写入一个 NFC，扫描它时即可激活语音。

### 实现语音激活

要实现语音激活，应用需要监听，并在检测到激活时启动语音识别。本节描述了响应检测到的激活启动语音识别所涉及的问题。它描述了四种使用 Android 传感器和前几章概念的语音激活器实现。本节还描述了如何在 Activity 中使用这些实现。

本章描述的语音激活器使用户能够以多种方式激活语音。每种都需要略有不同的实现。大多数语音激活器使用 SpeechActivator 接口指定的回调机制，一些使用特定于传感器的回调，例如 MovementDetectionListener。清单 19-1 显示了 SpeechActivator 接口。SpeechActivator 的行为是：

- > 外部代码调用 detectActivation()。
- > SpeechActivator 开始监听单次语音激活。
- > 如果外部代码调用 stop()，SpeechActivator 停止监听并调用 SpeechActivationListener.activated(false)。
- > 如果 SpeechActivator 检测到激活，它会调用 SpeechActivationListener.activated(true) 并停止。
- > 如果 SpeechActivator 出现错误或以其他方式停止，它会调用 SpeechActivationListener.activated(false)。

### 清单 19-1：用于监听语音激活的类的接口

```
public interface SpeechActivator
{
    /**
     * listen for speech activation, when heard, call a {@link SpeechActivationListener}
     * and stop listening
     */
    public void detectActivation();

    /**
     * stop waiting for activation.
     */
    public void stop();
}
```





## 启动语音识别

After a SpeechActivator detects an activation, the app must begin the speech recognition process. However, not all users will be able to see the screen when this occurs. This presents a difficulty: the app must make users aware that their speech activation was successful and that the app is now recording speech. This difficulty is complicated by two time delays that occur between when the user activates speech and when the app starts recording. Additionally, the time delays have different lengths depending on the device and its current workflow.

The first time delay occurs after the user successfully activates speech and before the app speaks a prompt. The prompt is useful to tell users that their speech activation was successful and that the app is about to start speech recognition, but it is not required. Until users hear the prompt, they do not have any way to know that their activation was successful. This could result in users activating speech multiple times while waiting to hear the prompt. To avoid multiple activations, code that calls the SpeechActivator implementations must respond to only one activation at a time.

The second time delay occurs after the app decides to start the speech recognizer. It occurs after the app finishes speaking the prompt and before recognition starts. The delay can result in the user speaking before the app is listening. Unfortunately, it is not easy to address this problem. Here are two ways an app might do it:

- Train the user to wait a short amount of time after the prompt completes before speaking.
- Make your voice commands long enough so that if the user happens to speak only part of the command, your app can still recognize it.

Delays inserted within voice commands are periods of awkward inactivity that are not intuitive for the user because they do not occur in normal speech. For example, a person might greet someone else by saying, “Hi, how are you?” When interacting with an app, a user might say, “Hi, send an e-mail” where “Hi” activates the speech recognition and “send an e-mail” is the voice command. However, when interacting with an Android device, the user has to say “Hi, (one second pause) send an e-mail” to give the app enough time to detect a speech activation and start speech recognition. This dialogue between the user and the app can be even slower if there is a prompt. Using a prompt, the dialogue would be:

> User: Hi
> 
> (one second pause)
> 
> App: Say a command
> 
> (one second pause)
> 
> User: Send an e-mail

The dialogue is awkward because if the user were interacting with another person, neither of the two pauses would exist. Prompts are usually necessary to help remind users what they can say, so most likely your app must have both of these pauses and the awkward speech pattern it causes.

Your code has to bring users through the process of activating speech, waiting through the app’s delays, and finally, recording speech for recognition. Apps could handle this in various ways. SpeechActivationLauncher, shown in Listing 19-2, is an example of one way to do it.

SpeechActivator implementations can use it to trigger speech recognition from an Intent. SpeechActivationLauncher relies on a prompt to tell the user that speech recognition is about to occur and shows recognition results by forwarding them to SpeechRecognitionResultsActivity. The implementation uses the abstract SpeechRecognizingAndSpeakingActivity to handle using speech recognition and TextToSpeech.

SpeechRecognitionLauncher processes an incoming Intent with several steps:

- 1. Wait for TextToSpeech initialization.
- 2. Say a prompt.
- 3. When the prompt completes, TextToSpeech calls onDone(). onDone() starts speech recognition.
- 4. When Android finishes recognizing speech it calls onActivityResult(), which forwards the recognition results to SpeechRecognitionResultsActivity for display.
- 5. onActivityResult() calls finish() to remove the SpeechActivationLauncher Activity from the user’s view.

## LISTING 19-2: Speaks a prompt and then sends results to SpeechRecognitionResultsActivity for display

```
public class SpeechRecognitionLauncher extends
    SpeechRecognizingAndSpeakingActivity
{
    private static final String TAG = "SpeechRecognitionLauncher";

    private static final String ON_DONE_PROMPT_TTS_PARAM = "ON_DONE_PROMPT";

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
    }

    @Override
    public void onSuccessfullInit(TextToSpeech tts)
    {
        super.onSuccessfullInit(tts);
        prompt();
    }

    private void prompt()
    {
        Log.d(TAG, "Speak prompt");
        getTts().speak(getString(R.string.speech_launcher_prompt),
            TextToSpeech.QUEUE_FLUSH,
            TextToSpeechUtils.makeParamsWith(ON_DONE_PROMPT_TTS_PARAM));
    }

    /**
* super class handles registering the UtteranceProgressListener
* and calling this
*/
public void onDone(String utteranceId)
{
    if (utteranceId.equals(ON_DONE_PROMPT_TTS_PARAM))
    {
        Intent recognizerIntent =
            new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
        recognizerIntent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
            RecognizerIntent.LANGUAGE_MODEL_WEB_SEARCH);
        recognizerIntent.putExtra(RecognizerIntent.EXTRA_PROMPT,
            getString(R.string.speech_launcher_prompt));
        recognize(recognizerIntent);
    }
}

@Override
protected void
onActivityResult(int requestCode, int resultCode, Intent data)
{
    super.onActivityResult(requestCode, resultCode, data);

    if (requestCode == VOICE_RECOGNITION_REQUEST_CODE)
    {
        if (resultCode == RESULT_OK)
        {
            Intent showResults = new Intent(data);
            showResults.setClass(this,
                SpeechRecognitionResultsActivity.class);
            startActivity(showResults);
        }
    }

    finish();
}

@Override
protected void receiveWhatWasHeard(List<String> heard,
    float[] confidenceScores)
{
    // satisfy abstract class, this class handles the results directly
    // instead of using this method
}
```

code snippet SpeechRecognitionLauncher.java

## Implementing Speech Activation within an Activity

Using a SpeechActivator in an Activity requires several features to make it work in the way users expect. The Activity has to run SpeechActivator asynchronously so the user can perform other tasks and it must not allow the user to accidentally activate speech recognition twice.

Additionally, the Activity has to manage lifecycle events to handle when the user switches away from the Activity while it is running a SpeechActivator. If this occurs, the Activity needs to stop the SpeechActivator while the user is away and restart it when he or she returns. The SpeechActivatorStartStop class, shown in Listing 19-3, implements the required code.

First, SpeechActivatorStartStop ensures the user cannot accidentally activate speech recognition twice by allowing only one SpeechActivator to run at a time. It also makes sure that it does not execute its complete activated() method multiple times for a single intended activation. SpeechActivatorStartStop accomplishes this by using the isListeningForActivation state variable. The code checks it before starting a SpeechActivator in the startActivator() method and before responding to an activation in the activated() method. SpeechActivatorStartStop needs the check within activated() to make it more robust to errors that could occur due to the asynchronous nature of running the SpeechActivator. The check ensures that if a SpeechActivator happens to call activated() twice before it stops itself, SpeechActivatorStartStop will still respond only once. Also, the check handles the race condition that can occur when the SpeechActivator is in the process of calling activated() while the app has intended to stop it. This could occur, for example, when a user hits the Home button and pressing the Home button makes enough sound to trigger a sound based SpeechActivator. In this example, the SpeechActivator may call activated() while the SpeechActivatorStartStop is in the middle of shutting down.

Second, SpeechActivatorStartStop starts and stops an active SpeechActivator according to the appropriate Activity lifecycle events. It does this by remembering whether or not the SpeechActivator was running when it was paused or destroyed. The onPause() method stores this state within the wasListeningForActivation variable. onResume() restarts the SpeechActivator depending on the value of wasListeningForActivation. If Android destroys SpeechActivatorStartStop, the onSaveInstanceState() and onRestoreInstanceState() methods work to save and restore the wasListeningForActivation value so that onResume() can sufficiently restart the SpeechActivator if necessary.

## LISTING 19-3: Activity to execute a SpeechActivator

```
public class SpeechActivatorStartStop extends Activity implements
SpeechActivationListener
{
    private static final String TAG = "SpeechActivatorStartStop";

    /**
     * store if currently listening
     */
    private boolean isListeningForActivation;

    /**
     * if paused, store what was happening so that onResume can restart it
     */
    private boolean wasListeningForActivation;

    private SpeechActivator speechActivator;
```





```java
/**
 * for saving (@link #wasListeningForActivation)
 * in the saved instance state
 */
private static final String WAS_LISTENING_STATE = "WAS_LISTENING";
```

```java
@Override
protected void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.speechactivationstart_stop);

    isListeningForActivation = false;
    speechActivator = new MovementActivator(this, this);

    // start and stop buttons
    Button start = (Button) findViewById(R.id.btn_start);
    start.setOnClickListener(new View.OnClickListener()
    {
        @Override
        public void onClick(View v)
        {
            startActivator();
        }
    });

    Button stop = (Button) findViewById(R.id.btn_stop);
    stop.setOnClickListener(new View.OnClickListener()
    {
        @Override
        public void onClick(View v)
        {
            stopActivator();
        }
    });
}
```

private void startActivator()
{
    if (isListeningForActivation)
    {
        Toast.makeText(this, "Not started: already started",
            Toast.LENGTH_SHORT).show();
        Log.d(TAG, "not started, already started");
        // only activate once
        return;
    }

    if (speechActivator != null)
    {
        isListeningForActivation = true;
        Toast.makeText(this, "Started movement activator",
            Toast.LENGTH_SHORT).show();
        Log.d(TAG, "started");
    }
}
```

## LISTING 19-3（续）

```java
speechActivator.detectActivation();
}

private void stopActivator() {
    if (speechActivator != null) {
        Toast.makeText(this, "Stopped", Toast.LENGTH_SHORT).show();
        Log.d(TAG, "stopped");
        speechActivator.stop();
    }
    isListeningForActivation = false;
}

@Override
public void activated(boolean success) {
    Log.d(TAG, "activated...");

    //don't allow multiple activations
    if (!isListeningForActivation) {
        Toast.makeText(this, "Not activated because stopped",
                Toast.LENGTH_SHORT).show();
        return;
    }

    if (success) {
        Toast.makeText(this, "*Activated, no longer listening",
                Toast.LENGTH_SHORT).show();
        //start speech recognition here
    }
    else {
        Toast.makeText(this, "* activation failed, no longer listening",
                Toast.LENGTH_SHORT).show();
    }

    isListeningForActivation = false;
}

@Override
protected void onPause() {
    super.onPause();
    Log.d(TAG, "ON PAUSE stop");
    // save before stopping
    wasListeningForActivation = isListeningForActivation;
    stopActivator();
}
```

```java
@Override
protected void onResume()
{
    super.onResume();
    Log.d(TAG, "ON RESUME was listening: " + wasListeningForActivation);
    if (wasListeningForActivation)
    {
        startActivator();
    }
}
```

```java
// Note: onDestroy not needed since the activator was
// stopped during onPause()

// if the activity was destroyed these two methods are needed
// to restore when listening
@Override
protected void onSaveInstanceState(Bundle outState)
{
    outState.putBoolean(WAS_LISTENING_STATE, isListeningForActivation);
    Log.d(TAG, "saved state: " + isListeningForActivation);
    super.onSaveInstanceState(outState);
}
```

```java
@Override
protected void onRestoreInstanceState(Bundle savedInstanceState)
{
    wasListeningForActivation =
        savedInstanceState.getBoolean(WAS_LISTENING_STATE);
    Log.d(TAG, "restored state: " + wasListeningForActivation);
    super.onRestoreInstanceState(savedInstanceState);
}
```

SpeechActivatorStartStop 展示了如何在 Activity 中运行 SpeechActivator。接下来的几个部分将讨论如何实现各种 SpeechActivators。

## 使用运动检测激活语音识别

要使用运动来激活语音识别，用户以足够的加速度移动其设备。运动需要用手操作，但用户不必触摸屏幕。因此，使用运动进行语音激活可能比使用按钮激活更快，因为它不需要用户的眼睛去屏幕上寻找按钮。用户只需拿起设备并移动它即可。

要实现运动检测，需要以下几个类：

- MovementActivator（LISTING 19-4）：实现 SpeechActivator。
- MovementDetectionListener（LISTING 19-5）：来自 AccelerationEventListener 的回调。
- MovementDetector（参见第 8 章）：启动和停止传感器，与第 8 章中的 DetermineMovementActivity 相同。
- AccelerationEventListener（参见第 8 章）：处理传感器数据以确定是否发生了运动。

执行这些类需要几个步骤：

1. 外部代码调用 MovementActivator.detectActivation()。
2. MovementActivator 启动 MovementDetector。
3. MovementDetector 启动一个 AccelerationEventListener。
4. 当 AccelerationEventListener 检测到运动时，它通过其 MovementDetectionListener 接口回调到 MovementActivator。
5. MovementActivator 停止检测运动，并回调到其 SpeechActivationListener。

## LISTING 19-4：基于运动检测语音激活

```java
public class MovementActivator implements SpeechActivator,
    MovementDetectionListener
{
    private MovementDetector detector;

    private SpeechActivationListener resultListener;

    public MovementActivator(Context context,
        SpeechActivationListener resultListener)
    {
        detector = new MovementDetector(context);
        this.resultListener = resultListener;
    }

    @Override
    public void detectActivation()
    {
        detector.startReadingAccelerationData(this);
    }

    @Override
    public void stop()
    {
        detector.stopReadingAccelerationData();
    }

    @Override
    public void movementDetected(boolean success)
    {
        stop();
        resultListener.activated(success);
    }
}
```

## LISTING 19-5：AccelerationEventListener 检测到运动时的回调

```java
public interface MovementDetectionListener
{
    public void movementDetected(boolean success);
}
```

## 使用麦克风激活语音识别

要使用麦克风激活语音识别，应用可以使用拍手检测器（如第 14 章所述）来检测用户何时发出单次拍手声或其他大声噪音。拍手检测器是激活语音的可靠方式，因为用户很容易激活它。但是，它可能容易发生误触发，因为其他非预期的大声噪音也可能触发它。

拍手检测器必须异步运行，以持续检查 MediaRecorder 是否发生了任何大声噪音。因此，你需要两个类：ClapperActivator 用于实现 SpeechActivator 接口，以及 ClapperSpeechActivationTask 用于使用 AsyncTask 异步执行拍手检测器。当任务完成时，它会调用 SpeechActivationListener 回调。LISTING 19-6 和 LISTING 19-7 展示了这两个实现。

## LISTING 19-6：通过启动 ClapperSpeechActivationTask 来检测语音激活

```java
public class ClapperActivator implements SpeechActivator
{
    private static final String TAG = "ClapperActivator";

    private ClapperSpeechActivationTask activeTask;
    private SpeechActivationListener listener;
    private Context context;

    public ClapperActivator(Context context, SpeechActivationListener listener)
    {
        this.context = context;
        this.listener = listener;
    }

    @Override
    public void detectActivation()
    {
        Log.d(TAG, "started clapper activation");
        activeTask = new ClapperSpeechActivationTask(context, listener);
        activeTask.execute();
    }

    @Override
    public void stop()
    {
        if (activeTask != null)
            activeTask.cancel(true);
    }
}
```

## LISTING 19-7：听到单次拍手时报告语音激活

```java
public class ClapperSpeechActivationTask extends AsyncTask<Void, Void, Boolean>
{
    private static final String TAG = "ClapperSpeechActivationTask";
```





### 清单 19-7（续）

```java
private SpeechActivationListener listener;

private Context context;

private MaxAmplitudeRecorder recorder;

private static final String TEMP_AUDIO_DIRECTORY = "tempaudio";

/**
 * time between amplitude checks
 */
private static final int CLIP_TIME = 1000;

public ClapperSpeechActivationTask(Context context,
        SpeechActivationListener listener)
{
    this.context = context;
    this.listener = listener;
}

@Override
protected void onPreExecute()
{
    super.onPreExecute();
}

@Override
protected Boolean doInBackground(Void... params)
{
    boolean heard = detectClap();
    return heard;
}

/**
 * start detecting a clap, return when done
 */
private boolean detectClap()
{
    SingleClapDetector clapper =
            new SingleClapDetector(SingleClapDetector.AMPLITUDE_DIFF_MED);
    Log.d(TAG, "recording amplitude");
    String audioStorageDirectory =
            context.getExternalFilesDir(TEMP_AUDIO_DIRECTORY)
                    + File.separator + "audio.3gp";
    // pass in this so recording can stop if this task is canceled
    MaxAmplitudeRecorder recorder =
            new MaxAmplitudeRecorder(CLIP_TIME, audioStorageDirectory,
                    clapper, this);

// start recording
boolean heard = false;
try
{
    heard = recorder.startRecording();
}
catch (IOException io)
{
    Log.e(TAG, "failed to record", io);
    heard = false;
}
catch (IllegalStateException se)
{
    Log.e(TAG, "failed to record, recorder not setup properly", se);
    heard = false;
}
catch (RuntimeException se)
{
    Log.e(TAG, "failed to record, recorder already being used", se);
    heard = false;
}
return heard;
}

@Override
protected void onPostExecute(Boolean result)
{
    listener.activated(result);
    super.onPostExecute(result);
}

@Override
protected void onCancelled()
{
    Log.d(TAG, "cancelled");
    super.onCancelled();
}
}
```

代码片段 ClapperSpeechActivationTask.java

## 使用连续语音识别激活语音识别

使用连续语音识别激活语音识别时，应用会持续监听用户说出某个特定目标词，例如 "hello"。连续语音识别很有价值，因为说出某个词是一种非常特定的声音。其他所有声音和噪音都不会导致误触发。然而，用户可能难以触发，因为他们必须清晰地说出目标词，以便应用能听到。如果用户是在无屏幕或免提模式下使用应用，他们可能离设备较远，或者设备可能在口袋里。如果是这样，音频录音质量可能较差，语音识别器可能难以识别目标词。

实现需要使用直接语音识别来录制语音，而不显示语音识别器对话框。第 16 章提供了关于使用 SpeechRecognizer 实现直接语音识别的更多详细信息。但是，要将直接语音识别用于语音激活，应用需要进一步扩展第 16 章中的示例，使识别持续进行，直到应用听到某个词，而不是在一次录制后停止。

清单 19-8 显示了 WordActivator 的代码，它使用连续语音识别实现语音激活。该代码具有多个功能，可帮助将识别出的语音与目标词匹配并保持运行：

- 使用索引匹配：SoundsLikeWordMatcher 匹配任何听起来像目标词的识别结果。
- 持续重启：如果没有匹配项，receiveWhatWasHeard() 方法会重启语音识别器。因为识别器在停止并返回结果之前只运行固定的时间，所以 receiveWhatWasHeard() 需要重启识别以使其持续运行。
- 在特定错误时重启：WordActivator 无法从某些 SpeechRecognizer 错误中恢复，但当发生其他错误时，语音识别器可以继续。这些错误可能发生在用户说话不清或根本不说话时。因此，当识别器未找到匹配项或识别器超时时，onError() 方法会重启语音识别。

### 清单 19-8：通过持续监听目标词来检测语音激活

```java
public class WordActivator implements SpeechActivator, RecognitionListener
{
    private static final String TAG = "WordActivator";

    private Context context;
    private SpeechRecognizer recognizer;
    private SoundsLikeWordMatcher matcher;

    private SpeechActivationListener resultlistener;

    public WordActivator(Context context,
                         SpeechActivationListener resultlistener, String... targetWords)
    {
        this.context = context;
        this.matcher = new SoundsLikeWordMatcher(targetWords);
        this.resultlistener = resultlistener;
    }

    @Override
    public void detectActivation()
    {
        recognizeSpeechDirectly();
    }

    private void recognizeSpeechDirectly()
    {
        Intent recognizerIntent =
                new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
        recognizerIntent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
                RecognizerIntent.LANGUAGE_MODEL_WEB_SEARCH);
        // accept partial results if they come
        recognizerIntent.putExtra(RecognizerIntent.EXTRA_PARTIAL_RESULTS, true);
        SpeechRecognizerUtil.recognizeSpeechDirectly(context,
                recognizerIntent, this, getSpeechRecognizer());
    }

    public void stop()
    {
        if (getSpeechRecognizer() != null)
        {
            getSpeechRecognizer().stopListening();
            getSpeechRecognizer().cancel();
            getSpeechRecognizer().destroy();
        }
    }

    @Override
    public void onResults(Bundle results)
    {
        Log.d(TAG, "full results");
        receiveResults(results);
    }

    @Override
    public void onPartialResults(Bundle partialResults)
    {
        Log.d(TAG, "partial results");
        receiveResults(partialResults);
    }

    /**
     * common method to process any results bundle from {@link SpeechRecognizer}
     */
    private void receiveResults(Bundle results)
    {
        if ((results != null)
                && results.containsKey(SpeechRecognizer.RESULTS_RECOGNITION))
        {
            List<String> heard =
                    results.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION);
            float[] scores =
                    results.getFloatArray(SpeechRecognizer.CONFIDENCE_SCORES);
            receiveWhatWasHeard(heard, scores);
        }
        else
        {
            Log.d(TAG, "no results");
        }
    }

    private void receiveWhatWasHeard(List<String> heard, float[] scores)
    {
        boolean heardTargetWord = false;
        // find the target word
        for (String possible : heard)
        {
            Wordlist wordlist = new Wordlist(possible);
            if (matcher.isIn(wordlist.getWords()))
            {
                Log.d(TAG, "HEARD IT!");
                heardTargetWord = true;
                break;
            }
        }
        if (heardTargetWord)
        {
            stop();
            resultlistener.activated(true);
        }
        else
        {
            // keep going
            recognizeSpeechDirectly();
        }
    }

    @Override
    public void onError(int errorCode)
    {
        if ((errorCode == SpeechRecognizer.ERROR_NO_MATCH)
            || (errorCode == SpeechRecognizer.ERROR_SPEECH_TIMEOUT))
        {
            Log.d(TAG, "didn't recognize anything");
            // keep going
            recognizeSpeechDirectly();
        }
        else
        {
            Log.d(TAG,
                "FAILED "
                + SpeechRecognizerUtil
                .diagnoseErrorCode(errorCode));
        }
    }

    /**
     * lazy initialize the speech recognizer
     */
    private SpeechRecognizer getSpeechRecognizer()
    {
        if (recognizer == null)
        {
            recognizer = SpeechRecognizer.createSpeechRecognizer(context);
        }
        return recognizer;
    }
    // other unused methods from RecognitionListener...
}
```

代码片段 WordActivator.java

## 使用 NFC 激活语音识别

用户可以扫描自定义 NFC 标签，从应用内部或外部触发语音识别。扫描 NFC 标签是激活语音识别的快速方式，因为用户无需启动应用即可触发语音识别提示。

与本节中的其他语音激活技术不同，使用 NFC 标签不需要 SpeechActivator 实现。相反，应用会写入和读取具有 `application/root.gast.speech.activation` 作为 MIME 类型的标签。

要使用自定义 MIME 类型进行语音激活，应用需要一个清单条目来定义 MIME 类型、一个接收 Activity、一个帮助用户写入带有该 MIME 类型标签的 Activity，以及一个在用户扫描标签时可激活语音的 Activity。

清单需要一个条目来定义接收任何具有自定义 MIME 类型的 NFC 的 Activity。清单 19-9 展示了如何将 SpeechActivationNfcTagReceiver 指定为任何具有 `application/root.gast.speech.activation` MIME 类型的标签的接收 Activity。

### 清单 19-9：定义新 MIME 类型并指定接收语音激活标签的 Activity 的清单条目

```xml
<activity android:name=
    "root.gast.playground.speech.activation.SpeechActivationNfcTagReceiver">
    <intent-filter>
        <action android:name="android.nfc.action.NDEF_DISCOVERED" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="application/root.gast.speech.activation"/>
    </intent-filter>
</activity>
```

当用户扫描具有正确 MIME 类型的 NFC 标签时，Android 会启动清单 19-10 中所示的 SpeechActivationNfcTagReceiver。启动后，它通过启动 SpeechRecognitionLauncher 来激活语音识别。





### LISTING 19-10: 接收语音激活 NFC 标签并启动 SpeechRecognitionLauncher

```java
public class SpeechActivationNfcTagReceiver extends Activity
{
    private static final String TAG = "SpeechActivationNfcTagReceiver";

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);

        // manifest filters the intent to make sure it is the
        // correct type so it is safe to launch
        launchSpeech();
    }

    private void launchSpeech()
    {
        Log.d(TAG, "Launching speech activation");
        Intent i = new Intent(this, SpeechRecognitionLauncher.class);
        i.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        this.startActivity(i);
    }
}
```

为了帮助用户创建 NFC 标签，应用可以使用第 11 章中库存 Activity 的修改版本。该 Activity 使用户在点击按钮时可以写入标签。为了重用该实现，你需要修改代码，使用以下方法写入带有自定义 MIME 类型且无其他数据的标签：

```java
private NdefMessage createNdefFromJson()
{
    String mimeType = "application/root.gast.speech.activation";
    byte[] mimeBytes = mimeType.getBytes(Charset.forName("UTF-8"));
    byte[] id = new byte[0];
    byte[] data = new byte[0];
    NdefRecord record =
        new NdefRecord(NdefRecord.TNF_MIME_MEDIA, mimeBytes, id, data);
    NdefMessage m = new NdefMessage(new NdefRecord[] { record });
    return m;
}
```

至此，本章已介绍如何实现各种 SpeechActivator 并在 Activity 中运行它们。在 Activity 中运行并不总是方便。下一节将讨论如何使用相同的 SpeechActivator 实现以更持久的方式执行语音激活，该方式可超出任何特定 Activity 的生命周期。

## 实现持久语音激活

上一节介绍了如何使用 SpeechActivator 实现来在单个 Activity 中异步实现语音激活。但是，在某些情况下，当应用未运行或用户在同一应用内切换 Activity 时，应用监听语音激活很有用。要实现这一点，应用可以使用 Service。

### 使用 Service 实现持久语音激活

语音激活 Service 需要执行两个功能。首先，它必须启动和停止语音激活，并将生成的激活结果通知给应用。其次，它需要在处于活动或非活动状态时让用户知晓。

SpeechActivationService（如清单 19-11 所示）实现了一个语音激活 Service。外部代码使用 Intents 启动和停止服务，并使用 BroadcastReceiver（如清单 19-12 所示）接收结果。当 SpeechActivationService 正在主动监听激活时，它会显示一条通知。如果用户点击通知，它将停止服务。

SpeechActivationService 具有以下功能：

- 它保持服务运行：Android 可能随时停止 Service。如果 Android 停止了 SpeechActivationService，可能会导致用户在应用未监听时尝试激活语音。如果用户没有查看设备且不知道应用已停止监听，这可能会特别令人困惑。SpeechActivationService 有两个功能有助于减少潜在的困惑。首先，为了降低 Android 停止服务的可能性，SpeechActivationService 使用 startForeground() 使其拥有与活动 Activity 相同的优先级。其次，为了在服务未经用户干预被停止时自动重启，该服务从 onStartCommand() 返回 START_REDELIVER_INTENT 设置。
- 它一次只允许一个激活：外部代码可能多次启动服务，但同一时间只能运行一个 SpeechActivator。为了防止多个 SpeechActivator 运行，SpeechActivationService 使用 isStarted 来判断当前是否有 SpeechActivator 正在运行。另外，如果 SpeechActivationService 收到启动当前正在运行的 SpeechActivator 类型的 Intent，它将忽略该 Intent。如果 Intent 指示的 SpeechActivator 类型与当前运行的不同，SpeechActivationService 会在启动新的之前停止当前的 SpeechActivator。
- 它允许用户停止服务：通过点击通知，用户可以停止服务。要实现此功能，SpeechActivationService 需要接收一个特殊的 Intent extra。makeServiceStopIntent() 方法创建停止服务所需的 Intent。通知在被点击时发送该 Intent。

### LISTING 19-11: 持续监听语音激活

```java
public class SpeechActivationService extends Service implements
SpeechActivationListener
{
    private static final String TAG = "SpeechActivationService";
    public static final String ACTIVATION_TYPE_INTENT_KEY =
        "ACTIVATION_TYPE_INTENT_KEY";
    public static final String ACTIVATION_RESULT_INTENT_KEY =
        "ACTIVATION_RESULT_INTENT_KEY";
    public static final String ACTIVATION_RESULT_BROADCAST_NAME =
        "root.gast.playground.speech.ACTIVATION";

    /**
     * send this when external code wants the Service to stop
     */
    public static final String ACTIVATION_STOP_INTENT_KEY =
        "ACTIVATION_STOP_INTENT_KEY";

    public static final int NOTIFICATION_ID = 10298;

    private boolean isStarted;

    private SpeechActivator activator;

    @Override
    public void onCreate()
    {
        super.onCreate();
        isStarted = false;
    }

    public static Intent makeStartServiceIntent(Context context,
                                                String activationType)
    {
        Intent i = new Intent(context, SpeechActivationService.class);
        i.putExtra(ACTIVATION_TYPE_INTENT_KEY, activationType);
        return i;
    }

    public static Intent makeServiceStopIntent(Context context)
    {
        Intent i = new Intent(context, SpeechActivationService.class);
        i.putExtra(ACTIVATION_STOP_INTENT_KEY, true);
        return i;
    }

    /**
     * stop or start an activator based on the activator type and if an
     * activator is currently running
     */
    @Override
    public int onStartCommand(Intent intent, int flags, int startId)
    {
        if (intent != null)
        {
            if (intent.hasExtra(ACTIVATION_STOP_INTENT_KEY))
            {
                Log.d(TAG, "stop service intent");
                activated(false);
            }
            else
            {
                if (isStarted)
                {
                    // the activator is currently started
                    // if the intent is requesting a new activator
                    // stop the current activator and start
                    // the new one
                    if (isDifferentType(intent))
                    {
                        Log.d(TAG, "is different type");
                        stopActivator();
                        startDetecting(intent);
                    }
                    else
                    {
                        Log.d(TAG, "already started this type");
                    }
                }
                else
                {
                    // activator not started, start it
                    startDetecting(intent);
                }
            }
        }

        // restart in case the Service gets canceled
        return START_REDELIVER_INTENT;
    }

    private void startDetecting(Intent intent)
    {
        activator = getRequestedActivator(intent);
        Log.d(TAG, "started: " + activator.getClass().getSimpleName());
        isStarted = true;
        activateDetectActivation();
        startForeground(NOTIFICATION_ID, getNotification());
    }

    private SpeechActivator getRequestedActivator(Intent intent)
    {
        String type = intent.getStringExtra(ACTIVATION_TYPE_INTENT_KEY);
        // create based on a type name
        SpeechActivator speechActivator =
            SpeechActivatorFactory.createSpeechActivator(this, this, type);
        return speechActivator;
    }

    /**
     * determine if the intent contains an activator type
     * that is different than the currently running type
     */
    private boolean isDifferentType(Intent intent)
    {
        boolean different = false;
```

### LISTING 19-11（续）

```java
        if (activator == null)
        {
            return true;
        }
        else
        {
            SpeechActivator possibleOther = getRequestedActivator(intent);
            different = !(possibleOther.getClass().getName().
                equals(activator.getClass().getName()));
            return different;
        }
    }

    @Override
    public void activated(boolean success)
    {
        // make sure the activator is stopped before doing anything else
        stopActivator();

        // broadcast result
        Intent intent = new Intent(ACTIVATION_RESULT_BROADCAST_NAME);
        intent.putExtra(ACTIVATION_RESULT_INTENT_KEY, success);
        sendBroadcast(intent);

        // always stop after receive an activation
        stopSelf();
    }

    @Override
    public void onDestroy()
    {
        Log.d(TAG, "On destroy");
        super.onDestroy();
        stopActivator();
        stopForeground(true);
    }

    private void stopActivator()
    {
        if (activator != null)
        {
            Log.d(TAG, "stopped: " + activator.getClass().getSimpleName());
            activator.stop();
            isStarted = false;
        }
    }

    private Notification getNotification()
    {
        // determine label based on the class
        String name = SpeechActivatorFactory.getLabel(this, activator);
        String message =
```



```
getString(R.string.speech_activation_notification_listening)
String title = getString(R.string.speech_activation_notification_title);
PendingIntent pi =
        PendingIntent.getService(this, 0, makeServiceStopIntent(this),
                0);

Notification notification;
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) {
    Notification.Builder builder = new Notification.Builder(this);
    builder.setSmallIcon(R.drawable.icon)
            .setWhen(System.currentTimeMillis()).setTicker(message)
            .setContentTitle(title).setContentText(message)
            .setContentIntent(pi);
    notification = builder.getNotification();
} else {
    notification =
            new Notification(R.drawable.icon, message,
                    System.currentTimeMillis());
    notification.setLatestEventInfo(this, title, message, pi);
}
return notification;
}
```

```
@Override
public IBinder onBind(Intent intent)
{
    return null;
}
```

代码片段 SpeechActivationService.java

### LISTING 19-12：接收激活广播，如果成功则启动 SpeechRecognitionLauncher

```
public class ShowResultsSpeechActivationBroadcastReceiver extends
BroadcastReceiver
{
    private static final String TAG =
            "ShowResultsSpeechActivationBroadcastReceiver";
    @Override
    public void onReceive(Context context, Intent intent)
    {
        if (intent.getAction().equals(
                SpeechActivationService.ACTIVATION_RESULT_BROADCAST_NAME))
```

### LISTING 19-12（续）

```
{
    if (intent
        .getBooleanExtra(
        SpeechActivationService.ACTIVATION_RESULT_INTENT_KEY,
        false))
    {
        Log.d(TAG,
        "ShowResultsSpeechActivationBroadcastReceiver taking action");
        // launch something that prompts the user...
        Intent i = new Intent(context, SpeechRecognitionLauncher.class);
        i.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        context.startActivity(i);
    }
}
}
```

### 试试看

你可以为不同的激活方法使用“...”激活服务控制按钮来打开或关闭服务。

## 摘要

语音激活启动语音识别过程。要实现它，应用需要允许用户启动 SpeechActivator，检测语音激活何时发生，并在发生时启动语音识别器。

应用可以允许用户仅在 Activity 中激活语音，或允许用户随时使用服务激活语音。本章介绍了如何实现这两种场景。

应用可以通过多种方式检测语音激活。要实现某些语音操作，尤其是免手或免眼操作，应用必须允许用户使用按钮以外的其他方式激活语音。本章介绍了四种使用设备传感器的替代技术。

除了实现细节，启动语音识别还涉及在应用检测到语音激活与开始录制语音之间的时间延迟时进行智能处理。延迟可能会使语音激活使用起来很别扭。提示和用户培训是帮助用户在存在延迟的情况下取得成功的可能方法。

本章关于语音激活的讨论结束了本书中描述如何使用语音识别和文本转语音（Text-To-Speech）实现语音用户界面（VUI）的部分。本部分的章节表明，实现 VUI 远不止启动一个 RecognizerIntent。它需要适当的设计来创建可用的 VUI，需要匹配技术来可靠地解释识别器的响应，还需要支持代码来组织语音操作执行和处理语音激活。本部分描述了你在应用中明智且快速实现 VUI 所需的策略和代码库。使用它们，让你的用户享受与他们的 Android 交谈的好处。

## 索引

- 绝对高度
- DetermineAltitudeActivity, 170–177
- 公式, 87
- 绝对高程测量，压力传感器, 88
- AbstractVoiceAction, 448, 449
- 加速度数据。另请参阅 设备移动检测
- 加速度计数据, 148–149
- 设备背面朝下放置, 149
- 应用高通滤波器, 149
- 描述, 148
- 线性加速度传感器数据, 150
- 移动设备, 150–152
- 沿 X 轴, 151–152
- 沿 Y 和 Z 轴, 152
- 运行/绘图, 148
- 总加速度, 153
- AccelerationEventListener, 153–159, 479, 480。另请参阅 设备移动检测
- 加速度计, 92–93
- 设备移动检测（示例应用）, 148–149
- 设备方向确定（示例应用）, 123–124, 130–132
- getSensorList(), 69
- 数据上的高通滤波, 113
- 与线性加速度传感器相比, 150
- MEMs, 92–93
- 分辨率, 93
- 传感器单位, 93
- 标准传感器, 65
- 配件模式，AOA, 190
- accessory_filter.xml, 206–207
- 意外语音激活，VUI 设计, 343–344
- 准确性
- 电池寿命/准确性，位置提供程序, 17
- 传感器精度/准确性, 104
- 准确性，Criteria 类, 14
- 操作，语音执行步骤, 336, 443
- ACTION_CHECK_TTS_DATA, 360, 361–366
- ACTION_GET_LANGUAGE_DETAILS, 377, 378, 380, 381, 383, 392
- ACTION_INSTALL_TTS_DATA, 357
- ACTION_RECOGNIZE_SPEECH, 382, 383, 390, 404, 405
- ACTION_TTS_DATA_INSTALLED, 358
- ACTION_WEB_SEARCH, 383, 390, 391
- 激活，语音执行步骤, 336, 443
- 激活服务控制按钮, 494
- 有源 RFID 标签, 220
- Activity
- 相机, 256–261
- 语音激活实现, 472, 475–479, 494
- Activity 类，NFC 库存跟踪系统, 236–250
- Adafruit Industries, 227
- "add" 命令，WordMatcher, 410
- "add" 多部分语音命令, 432–433, 436
- addEarcon(), 366, 367
- addFood, 442, 445, 455–459, 461
- addProximityAlert(), 51, 52, 53, 56, 58
- Address 类, 48–49
- addSpeech(), 366, 367
- ADKs (Android 开发套件), 191–196
- AOA 支持, 189, 191
- 列表, 192–193
- advanceCamera(), 264
- 高级对焦，相机, 266
- A-GPS, 5–6
- AlertDialogs, 451–455
- 混叠，子采样图像, 295
- 混叠错误, 196
- 高度。另请参阅 DetermineAltitudeActivity
- 绝对高度
- DetermineAltitudeActivity, 170–177
- 公式, 87
- 基于 GPS, 169–170
- 相对高度
- DetermineAltitudeActivity, 177–180
- 公式, 87
- altitudeRequired。Criteria 类, 14
- 环境温度传感器, 89
- AmplitudeClipListener, 305, 306, 307, 310, 311, 312, 313
- analogRead(), 200
- Android 配件协议, 192, 193, 202, 205
- Android API
- 点对点, 252–253
- Android Beam 功能, 233, 252, 253
- Android 代码，AOA 温度传感器
- AndroidManifest.xml, 207–208
- BaseActivity.java, 209–215
- 概述, 205–206
- xml/accessory_filter.xml, 206–207
- Android 开发套件。另请参阅 ADKs
- Android 意图过滤器系统, 229–230
- Android 徽标检测程序, 291–299
- 调试工具, 291
- DetectLogo, 291–292
- DetectLogoActivity, 293
- DetectLogoBetter, 296–299
- DetectLogoFaster, 294–296
- 图像大小缩减, 293–296
- 提高图像处理的可靠性, 296–299
- onPreviewFrame(), 291
- 处理速度提升, 293–296
- ReadBarcode, 291
- 简单框架, 291–293
- Android 市场, 25, 191。另请参阅 Google Play
- Android 开放配件。另请参阅 AOA
- Android 传感器 API。另请参阅 传感器 API
- AndroidAccessory, 202, 203, 204, 206
- Android 硬件。GeomagneticField, 95
- AndroidManifest.xml
- AOA 温度传感器, 207–208
- 当前位置应用, 15
- NFC 库存跟踪系统（示例应用）, 233–236
- 传感器列表, 72–73
- TextToSpeech 对象初始化, 359
- android.nfc.NfcAdapter.CreateNdefMessageCallback, 252
- android.permission.ACCESS_COARSE_LOCATION, 15, 17
- android.permission.ACCESS_FINE_LOCATION, 15, 17, 56
- 角度，设备坐标系, 91–92
- 角三维向量, 91, 92
- 角速度, 94
- 天线，RFID 标签, 220
- AOA (Android 开放配件), 189–216
- 与原生设备传感器相比的 AOA 传感器, 196
- 开发障碍, 190
- 定义, 189
- 电源要求, 190
- 历史, 189–190
- 局限性, 196–197
- NFC 技术, 230
- 支持的 Android 设备, 190–191
- 面向消费市场, 215
- 与 USB 配件相比的 USB 主机, 190
- AOA 和温度传感器（示例）, 197–215
- Android 代码
- AndroidManifest.xml, 207–208
- BaseActivity.java, 209–215
- 概述, 205–206
- xml/accessory_filter.xml, 206–207
- Arduino 草图, 199–205
- Arduino 软件, 198–199
- Arduino 与 Android 之间的通信, 208–215
- 实现, 198–215
- Microchip MCP9700/9701A 温度传感器, 197, 198
- 要求, 198
- Apache 2.0 许可证, 192, 233
- Apache Commons Codec, 415
- Apache 语音匹配算法, 414
- Apple 的 MFi, 190
- 适当任务，语音操作, 339–340
- Arduinos, 191–196。另请参阅 AOA 和温度传感器
- AOA, 189




- 固件, 195
- 外形尺寸, 191
- 硬件组件, 194
- IDE, 198–199
- Mega ADK, 191, 192, 193, 198, 215, 216
- 微控制器开发板, 194
- 草图, 193, 199–205
- 软件组件, 195–196
- Arduino_Temp_Sensor.pde, 199, 201
- Arduino_Temp_Sensor_with_A0.pde, 204–205
- AskForCalories, 457–458
- 宽高比, 260
- 异步音频录制, MediaRecorder, 310–312
- ATmega2560 芯片, 215
- AudioClipListener
  - ConsistentFrequencyDetector, 324–329
  - 响亮噪音拍手器, 304, 314, 323–324
  - 用途, 314
  - 唱歌拍手器, 304, 327–329
- AudioClipRecorder
  - 完整代码清单, 318–323
  - 用途, 314
- AudioRecord
  - doRecording(), 317
  - 输入参数, 315–316
  - 与 MediaRecorder 的比较, 304, 314
  - OnRecordPositionUpdateListener, 317–323
  - 准备, 316–317
  - 原始音频信号分析, 314–323
  - RecordAudioTask, 314
  - 录制音频, 317–323
  - startRecording(), 316–317
  - startRecordingForTime(), 316–317
- 平均化, 平滑度与响应时间的比较, 111
- 条形码
  - 相机预览图像, 273–275
  - Ean13BarcodeId, 268, 269, 270, 271, 276
  - ReadBarcode, 271, 274, 291
  - searchForBarcode(), 276–278
- 条形码
  - 检测, 276–278
- EAN-13 条形码
  - 校验位, 270–271
  - 复杂情况, 269–271
  - 组件, 269
  - 基本条, 267–268
  - 隐含的首位数字, 269–270
  - 条形码右半部分, 271
- QR
  - 理解, 267–276
- Zxing Google 代码站点, 278
- 气压计。参见 压力传感器
- BaseActivity, 205, 208
- BaseActivity.java, 209–215
- 基本配件演示应用, 190–191
- 电池消耗
  - 位置提供程序
    - 精度/电池寿命, 17
    - 限制, 44
    - 近接警报, 55–56
    - 降低位置更新频率, 43–44
    - 跟踪设备移动 (应用), 27, 43–44
- Beam 功能, Android, 233, 252, 253
- bearingAccuracy, Criteria 类, 14
- bearingRequired, Criteria 类, 14
- 本-茨维，亚泰, 193
- 最佳猜测, 匹配
  - 做出有根据的猜测, 464–466
  - 放宽匹配严格程度, 461–463
  - 放宽命令之间的严格程度, 463–464
- Beta 测试, VUI 设计, 347
- 大本钟, 地理编码, 49
- 二进制传感器, 67
- 黑盒方法, 传感器, 65
- 蓝牙
  - 与 AOA API 的比较, 191
  - 与 NFC 的比较, 227–228, 251
- 面包板, 194, 198
- 广播接收器
  - 扩展, 29–30
  - 多个, 一个 Intent, 33
  - 注册, 与 Android, 30–32
  - 基于清单的, 30–31
  - 手动, 31–32
  - 与服务的比较, 34–35
- BroadcastReceiver 类图, 33
- Broadcom Tapoz, 225
- BufferSize, AudioRecord, 315–316
- 相机预览图像, NV21 格式, 273–274, 276, 279, 282, 283, 294
- 相机使用, 255–279. 另参见 图像处理
  - Activity, 256–261
  - 高级对焦, 266
  - 宽高比, 260
  - 自动对焦, 272–276
  - 相机预览显示, 258–261
  - 捕获图像, 255–256
  - 选择相机, 257
  - 颜色效果, 267
  - 控制相机参数, 256–267
  - 闪光灯模式, 264–265
  - 对焦, 264, 266
  - GPS 值, 267
  - 图像传感器, 262
  - LiveCapture, 256, 257, 258, 261
  - LiveCapturePlus, 261, 262, 263, 264, 265
  - 微距镜头, 264
  - 打开相机, 258
  - 方向, 显示/相机, 261–263
  - 释放相机, 258
  - RuntimeException, 258, 260, 261, 265, 273
  - 场景模式, 266–267
  - SimpleCaptureActivity, 255–256
  - 切换相机, 264
  - 白平衡, 265–266
  - 缩放按钮, 263
- CameraParameters 类, 265
- CameraPreview Activity, 256
- CancelCommand, 457
- 取消, 食物对话多轮 VUI 设计, 442
- 取消/是/否 语音操作, 452–454
- 粤语, 216
- 捕获图像, 255–256
- 卡模拟, NFC, 229
- 卡内基梅隆大学, 300
- Caverphone, 414
- 基站 ID, 9–10
- 更改位置提供程序设置按钮, 25
- Channel, AudioRecord, 315–316
- 校验位, EAN-13 条形码, 270–271
- 检查相机, 257
- Circuits@Home 网站, 193–194
- 拍手器
  - 描述, 304
  - 实现, 312–314
- ClapperActivator, 481
- 拍手器
  - 一致频率检测, 324–329
  - 响亮噪音拍手器
    - AudioClipListener, 304, 314, 323–324
    - 描述, 304
  - 唱歌拍手器
    - AudioClipListener, 304, 327–329
    - 描述, 304
    - 实现, 327–329
  - 零交叉法, 325–327
  - 带麦克风的语音激活实现, 471, 481–483
  - 类型, 304
- ClapperSpeechActivationTag, 481–483
- 清除近接警报, 52
- 碰撞, 432–434
- 色彩平衡, 图像处理程序, 297–299
- 颜色效果, 相机, 267
- 颜色空间, YUV, 273, 283, 291, 295
- 科尔顿，谢恩, 117
- 命令语音操作, 337–338
- 命令字。参见 语音命令
- 通信, Arduino 与 Android 之间, 208–215
- “compare”多部分语音命令, 432–433, 437
- 指南针。参见 磁场传感器
- 置信度分数, 382, 383, 386, 394, 396, 450, 466, 469
- CONFIDENCE_SCORES, 382, 383, 386, 394, 396, 466
- 一致频率检测, 324–329
- ConsistentFrequencyDetector, 324–329
- 限制语音输入, VUI 设计, 340
- 消费市场, AOA 与, 215–216
- 非接触式技术, 219. 另参见 NFC; RFID
- 连续传感器, 67
- 连续语音识别, 471, 483–487
- 持续跟踪设备位置数据, 27, 43–44. 另参见 跟踪设备移动
- 控制环境, 图像处理, 296–299
- 转换操作, 图像处理, 283
- 坐标系, 90–92
- 科里奥利力, 94
- costAllowed, Criteria 类, 14
- createDefFromJson(), 244–245, 252
- createTextToSpeech(), 352
- Creative Commons, 192
- Criteria 类
  - 属性, 14
  - 描述, 13–14
  - 位置组件高级概述, 13
- 裁剪, 296
- 孜然, 391, 411, 412, 415, 417, 418
- 当前位置 (示例应用)
  - AndroidManifest.xml, 15
  - 更改位置提供程序设置按钮, 25
  - 实现, 18–26
  - 位置组件, 12–15
  - 位置设置 Activity 屏幕, 25–26
  - 请求位置更新, 23–25
  - 屏幕, 12
- currentGpsAltitude, 170, 179
- CurrentLocationActivity, 18, 21–23, 24, 25
- 自定义 MIME 类型 Intent 过滤器, 234–235
- CyanogenMod, 190
- DetectLogoActivity, 293
- DetectLogoBetter, 296–299
- DetectLogoFaster, 294–296
- 确定设备方向。参见 设备方向确定
- DetermineAltitudeActivity (示例应用), 161–187
  - 高度计功能, 161
  - 完整实现, 180–186
  - 常量, 166
  - 基于 GPS 的高度, 169–170
  - 实现细节, 163–177
  - 布局, 163–166
  - 成员数据, 166
  - MSLP 值, 171–174
  - onCreate(), 166–167
  - onLocationChanged(), 169
  - onResume(), 168
  - onToggleClick(), 178, 179
  - 概述, 162–163
  - 压力传感器
    - 绝对高度, 170–177
    - 相对高度, 177–180
  - 屏幕, 162
- DetermineMovementActivity, 153–156, 479
- DetermineOrientationActivity
  - 完整实现, 136–143
  - determineOrientation(), 134–135
  - 初始化步骤, 127–128
  - 布局, 125–127
  - onCreate(), 127–128
  - onSensorChanged(), 132–133
  - UpdateSelectedSensor(), 128–130
- 设备坐标系, 90–92
- 设备移动检测 (示例应用), 147–159
  - 加速度数据
    - 加速度计数据, 148–149
    - 描述, 148
    - 线性加速度传感器数据, 150
    - 移动设备, 150–152
    - 运行/绘图, 148
    - 总加速度, 153
  - AccelerationEventListener, 153–159
  - DetermineMovementActivity, 153–156
  - 功能概述, 147–148
  - 高通滤波器算法, 158–159
  - 实现, 153–159
  - 传感器选择, 148, 153
  - 切换按钮处理程序, 153–154
  - TTS 设施, 147
- 设备方向确定 (示例应用), 121–146
  - DetermineOrientationActivity
    - 完整实现, 136–143
    - determineOrientation(), 134–135
    - 初始化步骤, 127–128
    - 布局, 125–127
    - onCreate(), 127–128
    - onSensorChanged(), 132–133
    - UpdateSelectedSensor(), 128–130
  - 实现细节, 125–143
  - 主屏幕, 122
  - NorthFinder 应用, 143–145
  - 预览, 121–122
  - 处理传感器数据
    - 加速度计和磁场数据, 130–132
    - 重力传感器数据, 130
    - 旋转向量数据, 132–135
  - 传感器选择
    - 加速度计和磁力计, 123–124
    - 重力传感器, 123
    - 重力传感器和磁力计, 124
    - 旋转向量, 124–125
  - TTS 设施, 121, 122, 135–143, 146
- 设备方向/移动, 感知, 90–102
- Diagnostics, 350, 356, 361
- 数字代码, 奇偶校验, 268
- 数字图像处理。参见 图像处理
- 《数字图像处理》(Gonzalez & Woods), 301
- 《数字图像处理》(Pratt), 301
- 数字食谱助手的语音控制食谱阅读器, 346, 465
- 直接语音识别
  - 与连续语音识别的比较, 471, 483–487
  - SpeechRecognizer, 403–405, 484
- disableForegroundDispatch(), 237–238
- disableForegroundNdefPush(), 252
- 显示/相机方向, 261–263
- distanceBetween(), 43
- DIY 发电机, 220, 221
- doRecording(), 317
- DoubleMetaphone, 414
- 漂移, 105
- 丢失的数据, 105
- 动态命令字, 408
- 动态范围, 67
- EAN-13 条形码
  - 校验位, 270–271
  - 复杂情况, 269–271
  - 组件, 269
  - 基本条, 267–268
  - 隐含的首位数字, 269–270
  - 条形码右半部分, 271
- Ean13BarcodeId, 268, 269, 270, 271, 276
- 音频图标, 366, 367, 369
- Eclipse, 36, 195
- 有根据的猜测, 匹配, 464–466
- Electric Sheep, SparkFun, 192
- 电源需求, AOA, 190
- 电磁感应, 221
- 基本条, 267–268
- enableForegroundDispatch(), 237–238, 240
- enableForegroundNdefPush(), 252
- Encoding, AudioRecord, 315–316
- EnglishPossessiveFilter, 413
- 环境, 感知, 84–90
- 均衡化, 直方图, 283
- 错误。参见 传感器数据错误
- 错误附加项, 语音录制, 385
- Errno, 229–230, 253
- 显式提示, 341
- 扩展广播接收器, 29–30
- 可扩展地址语言 (xAL) 规范, 49
- 额外项
  - RecognizerIntent 操作, 382–383
  - 语音录制, 384–385
- 无需视觉/免手 UI, 336, 340, 470, 471, 483, 494
- 人脸检测, 299–300
- 人脸识别, 299–300
- 人脸解锁程序, 299
- 快速傅里叶变换, 325




- 特征提取, 284
- FeliCa, Sony, 225, 226
- FileInputStream, 208
- FileOutputStream, 208
- 过滤位置数据, 40–43
- 过滤操作, 图像处理, 284
- FilteringLocationBroadcastReceiver, 33, 40–43
- 滤波器, 107–115
  - 平衡, 117–118
  - 带通, 113
  - 带阻, 113
  - 高通, 111–113
  - 反低通, 112–113
  - 卡尔曼, 114–115, 118
  - 低通, 107–111
  - 陷波, 113
- finish(), 474
- 固件, Arduino, 195
- 闪光模式, 相机, 264–265
- 对焦, 相机, 264
  - 高级, 266
  - 自动对焦, 272–276
- 食物数据库
  - 数据, 419
  - FTS 实现, 421–426
  - FTS MATCH 运算符, 420–421
  - LIKE 运算符, 419–420
- 食物对话匹配器游乐场按钮, 431, 438
- 食物对话多轮 VUI 设计
  - AddFood, 442, 445, 455–459, 461
  - FoodLookup, 442, 461–463, 465
  - RemoveFood, 442, 451, 455, 459–461
  - 轮次, 用于语音操作命令, 442
  - 语音操作, 442
- 食物对话 VUI 设计
  - 用于实现的类, 427
  - 缺陷, 442
  - 使用 Lucene 进行单词搜索, 427–431
- 食物编辑语音操作, 442, 444, 461, 464
- 食物查找语音操作, 442, 465
- FoodDocumentTranslator, 428
- FoodIndexBuilder, 428
- FoodIndexSearcher, 428
- FoodLookup, 442, 461–463, 465
- force_extra_injection, 8
- force_meters, 93
- force_time_injection, 7
- 前台分发, 237–241
- 外形规格
  - Arduino, 191
  - NFC 标签, 226
- 自由文本, 408
- Fruit Ninja, 228, 253
- FTS (全文搜索), 418–426. 另请参见 匹配
  - 实现, 421–426
  - MATCH 运算符, 420–421
  - 虚拟表, 418–419
- 《数字图像处理基础》(Jain), 301
- GaussHoriz, 290
- 高斯模糊, 289
- generateRotationMatrix(), 131–132
- 通用标签, NFC 意图过滤器, 241
- GeocodeActivity, 46, 47, 49, 50, 55
- Geocoder 类, 46–48
- Geocoder.fromLocationName(), 48
- Geocoder.getFromLocation(), 48
- Geocoder.getFromLocationName(), 48
- Geocoder.getLocationFromName(), 48
- Geocoder.isPresent(), 48
- 地理编码, 46–50, 61. 另请参见 邻近提醒
  - 大本钟, 49
  - 定义, 46
  - 读取地理编码响应, 48–50
  - 逆地理编码, 46, 48
  - 自由女神像, 48
  - 泰姬陵, 49
- GeoNames METAR Web 服务响应, 175–176
- GeoNames Web 服务, 174
- getData(), 285
- getDefaultDisplay().getRotation(), 261
- getDefaultSensor(), 68, 168
- getDistance(), 58–59
- getFront(), 286
- getLanguageDetails(), 392
- getMaxAmplitude(), 304, 307, 308
- getMaxZoom(), 263
- getNumberOfCameras(), 257
- getOptimalPreviewSize(), 260
- getParameters(), 261
- getProviders(), 24
- getRgbImage(), 294
- getRgbImageReduced(), 294–295, 296
- getSensorList(), 68, 69
- getStringAfter(), 434
- getStringWithout(), 434
- getZoomRatios(), 263
- Gingerbread, 230, 231, 232, 252
- 全局坐标系, 90–91
- 全球定位系统. 另请参见 GPS
- Gonzalez, Rafael, C., 301
- Google. 另请参见 AOA
  - 高通滤波器算法, 158–159
  - 位置服务, 8–10
  - 地图库组件, 36–40
  - Navigator, 11
  - Zxing Google 代码站点, 278
- Google Play
  - Android 意图过滤器系统, 229
  - AOA 兼容 Android 设备, 195, 198
  - Fruit Ninja, 228
  - NFC, 228
  - SpeechSynthesis Data 应用, 356
  - TextToSpeech Engine.ACTION_INSTALL_TTS_DATA, 357
  - TTS 初始化, 352, 360
  - "uses-feature 声明", 72
  - "waiting" 共享偏好设置, 358
- GPS (全球定位系统), 4–8
  - A-GPS, 5–6
  - 高度, DetermineAltitudeActivity, 169–170
  - 电池消耗/精度, 17
  - 相机参数, 267
  - 控制, 7–8
  - 工作原理, 4–5, 16
  - 改进, 5–6
  - 局限性, 5, 6
  - 与压力传感器相比, 162
  - 卫星星座, 4
  - S-GPS, 6
- 语法匹配算法, 438
- 重力传感器, 67, 108
  - 描述, 92–93
  - 设备方向确定 (示例应用), 123, 124, 130
- Gray8ConnComp, 293
- Gray8Threshold, 292
- GraySub, 290
- 分组操作, 图像处理, 284
- GUI, 与 VUI 相比, 342, 344, 443
- 陀螺仪
  - 描述, 94
  - 集成陀螺仪读数, 方向, 117
  - 集成误差, 106
  - MEMS, 94, 196
  - Sensor.TYPE_GYROSCOPE, 66, 94
- 霍尔效应, 94–95
- 免手/免眼 VUI, 336, 340, 470, 471, 483, 494
- 难以理解的词, 411–412
- Harris, Randy, 338, 347
- hasAttribute(), 13, 169
- Hashable 移动应用, 228, 253
- heard(), 312
- 高通滤波器算法, 158–159
- 高通滤波器, 111–113
- 直方图
  - 定义, 283, 284
  - 均衡化, 283
- 同音词, 411–412, 416
- horizontalAccuracy, Criteria 类, 14
- 霍夫变换, 284
- "如何收集" 附加项, 382–383
- 人为错误, 105
- 滞后, 96
- Ice Cream Sandwich, 231, 232, 233, 241, 252, 299
- Image 对象, 285
- 图像处理, 255–301
  - 相机使用, 255–279
    - Activity, 256–261
    - 高级对焦, 266
    - 宽高比, 260
    - 自动对焦, 272–276
    - 相机预览显示, 258–261
    - 捕获图像, 255–256
    - 选择相机, 257
    - 颜色效果, 267
    - 控制相机参数, 256–267
    - 闪光模式, 264–265
    - 对焦, 264, 266
    - GPS 值, 267
    - 图像传感器, 262
    - LiveCapture, 256, 257, 258, 261
    - LiveCapturePlus, 261, 262, 263, 264, 265
    - 微距镜头, 264
    - 打开相机, 258
    - 方向, 显示/相机, 261–263
    - 释放相机, 258
    - RuntimeException, 258, 260, 261, 265, 273
    - 场景模式, 266–267
    - SimpleCaptureActivity, 255–256
    - 切换相机, 264
    - 白平衡, 265–266
    - 缩放按钮, 263
  - 控制环境, 296–299
  - 转换操作, 283
  - 裁剪, 296
  - 《数字图像处理》(Gonzalez & Woods), 301
  - 《数字图像处理》(Pratt), 301
  - 过滤操作, 284
  - 《数字图像处理基础》(Jain), 301
  - 分组操作, 284
  - 直方图
    - 定义, 283, 284
    - 均衡化, 283
  - 历史, 293
  - 图像到图像操作
    - 构建, JIJI, 284–288
    - 描述, 282–284
  - 图像到对象操作, 284
  - 操作, 282–284
  - 点操作, 282–283
  - 归约操作, 283
  - 资源, 300–301
  - 空间变换操作, 283
  - 教材, 301
  - 阈值操作, 282
  - Image Processing On Line, 301
  - 图像传感器, 相机, 262
  - 图像处理期刊, 301
  - 图像处理管道
    - 定义, 281–282
    - Ladder, 289–291
    - Sequence, 288
  - 图像处理程序
    - Android 标志检测程序, 291–299
    - 调试工具, 291
    - DetectLogo, 291–292
    - DetectLogoActivity, 293
    - DetectLogoBetter, 296–299
    - DetectLogoFaster, 294–296
    - 图像大小缩减, 293–296
    - 提高图像处理可靠性, 296–299
    - onPreviewFrame(), 291
    - 处理速度提升, 293–296
    - ReadBarcode, 291
    - 简单框架, 291–293
  - 条形码阅读器程序, 267–278
    - 自动对焦, 272–276
    - BarcodeReaderActivity, 267, 272, 273
    - 条形码, 267–278
    - 相机预览图像, 273–275
    - Ean13BarcodeID, 268, 269, 270, 271, 276
    - ReadBarcode, 271, 274, 291
    - searchforBarcode(), 276–278
  - 色彩平衡, 297–299
  - 调试, 275–276
  - 人脸检测, 299–300
  - 亮度变化, 296–297
  - 结构, 281–291
  - 图像到图像操作
    - 构建, JIJI, 284–288
    - 描述, 282–284
  - 图像到对象操作, 284
  - 隐式提示, 342
  - 隐含首位数字, EAN-13 条形码, 269–270
  - 不准确的识别判定, 469
  - 索引策略, 411–417
    - 语音索引, 414–417
    - 词干提取, 412–414
- 电磁感应, 221
- 惯性传感器, 90–102
- 初始化过程
  - 语音识别 API, 377–382
  - TTS API, 349, 350–366
- 内存匹配, 409–410, 418, 439
- 输入参数, AudioRecord, 315–316
- installLanguageData(), 358
- 集成误差, 106
- 意图过滤器
  - NFC 交互, 229–230
  - NFC 库存跟踪系统, 233–236, 238–240
    - 自定义 MIME 类型, 234–235
    - 声明, 清单文件与 Activity 类相比, 238–239
    - 用于通用标签, 241
    - 实现, 在 NFCInventoryActivity.java 中, 239–240
    - 基于 URI, 235–236
- 意图. 另请参见 RecognizerIntent
  - 意图的 extras 包, 29
  - 与 LocationListener 方法相比, 18
  - 一个意图, 多个广播接收器, 33
  - PendingIntent, 15, 32–33, 52–53
- 国际民用航空组织, 174
- InvenSense, 101, 115, 116, 118
- 人造词, 411
- 库存跟踪系统. 另请参见 NFC 库存跟踪系统
- 反低通滤波器, 112–113
- IOIO, SparkFun, 193
- iPhone/iPad/iPod Touch, MFI, 190
- isConnected(), 202
- isEmpty(), 286
- isLocationDisplayed(), 40
- isRouteDisplayed(), 40
- isWaiting(), 358
- isZoomSupported(), 263
- ItemizedOverlay, 38–40
- Jain, Anil K., 301
- Java 语法格式 (JSGF), 438
- JIIL (Jon's Java 成像库)
  - Android 标志检测程序, 291–299
  - 调试工具, 291
  - DetectLogo, 291–292
  - DetectLogoActivity, 293
  - DetectLogoBetter, 296–299
  - DetectLogoFaster, 294–296
  - 图像大小缩减, 293–296
  - 提高图像处理可靠性, 296–299
  - onPreviewFrame(), 291
  - 处理速度提升, 293–296
  - ReadBarcode, 291
  - 简单框架, 291–293
- Image 对象, 285
- Ladder, 289–291
- PipelineStage, 285–288
  - 示例, 286–288
  - getFront(), 286
  - isEmpty(), 286
  - push(), 285, 287
  - setOutput(), 286, 288
- 结构, 284–291
- JIIL, android.AndroidColors, 291
- Jon's Java 成像库. 另请参见 JIIL
- JSGF (Java 语法格式), 438
- JSON 格式, GeoNames Web 服务, 174
- 卡尔曼滤波器, 114–115, 118
- Kickstarter.com, 216
- KStemmer, 413
- Ladder, 289–291
- LANGUAGE, 382, 386
- 语言支持, TTS API 初始化, 353–356
- LanguageDataInInstallBroadcastReceiver, 350, 354, 357, 358–359
- LanguageDetailsChecker, 377, 378–380, 381, 392
- LANGUAGE_MODEL, 382, 383, 386, 411
- LANGUAGE_PREFERENCE, 383
- lastGpsAltitudeTimestamp, 169
- 《Learning OpenCV: 使用 OpenCV 库进行计算机视觉》, 300
- Lee, Tai-sing, 300
- 光传感器, 65, 84–85
- LIKE 运算符, 419–420
- LilyPad Arduino 外形规格, 191
- 线性加速度传感器
  - 与加速度计相比, 150
  - 描述, 92–93
  - 设备移动检测 (示例应用), 150
  - 高通滤波器, 111–112





- 列表, 传感器, 72–83
- 监听, 语音执行步骤, 336, 443
- 监听器语音操作, 337–338
- LiveCapture, 256, 257, 258, 261
- LiveCaptureActivity, 257
- LiveCapturePlus, 261, 262, 263, 264, 265
- 基于区域设置的初始化, 353–362
- 位置应用。另请参阅当前位置
- Location 类, 13
- 位置数据。另请参阅跟踪设备移动
  - 持续跟踪, 27, 43–44
  - 过滤, 40–43
  - 接收, 28–35
  - 查看, 35–40
- 位置提供程序, 3–10。另请参阅 GPS
  - 电池寿命
  - 精度/电池寿命, 17
  - 限制位置提供程序, 44
  - 选择, 3–4, 10, 15–17
  - 定义, 3
  - 网络位置提供程序, 8–10, 16, 17
  - 被动位置提供程序, 16–17
  - 权限, 17
  - 摘要列表, 17
- 位置服务, 3–61
  - 定义, 3
  - 工具, 12–15
- 位置设置活动, 25–26
- 位置更新
  - 接收, 18
  - 请求, 23–25
  - 请求, 使用 PendingIntent, 32–33
- LocationBroadcastReceiver, 29, 33, 41, 53–54
- Location.hasAltitude(), 13, 169
- LocationListener 接口
  - 描述, 15
  - 实现, 18–20
  - 服务, 34–35
  - 与意图相比, 18
- 位置组件高级概览, 13
- 接收位置更新, 18
- 移除, 25
- LocationManager 类
  - addProximityAlert(), 51, 52, 53, 56, 58
  - 描述, 12–13
  - 位置组件高级概览, 13
  - 获取对...的引用, 20–23
  - 与...注册, 24–25
  - sendExtraCommand(), 7
  - 设置近距离警报, 50–53
- LocationManager.KEY_LOCATION_CHANGED, 29
- LocationManager.KEY_PROVIDER_ENABLED, 29
- LocationManager.KEY_PROXIMITY_ENTERING, 29, 54
- LocationManager.KEY_STATUS_CHANGED, 29
- LocationManager.requestLocationUpdates(), 30, 33, 43, 44, 55, 56
- LocationProvider 类, 13
- loop() 和 setup(), 195, 199, 200, 201, 202, 204
- 大声噪音拍手器
  - AudioClipListener, 304, 314, 323–324
  - 描述, 304
  - LoudNoiseDetector, 323–324
- 低摩擦交互, 219, 228
- 低功耗/基于近距离, NFC, 228
- 低通滤波器, 107–111
- Lucene 搜索引擎库
  - 分析器项目, 413
  - org.tartarus.snowball.ext.EnglishStemmer, 413–414
  - 词干提取器, 413
  - 单词搜索, 426–431
- 亮度变化, 296–297
- 勒克斯值, 84
- MAC 地址, 8, 9
- 微距镜头, 264
- 专为 iPhone/iPad/iPod Touch 设计 (MFi), 190
- 魔术单词屏幕, 335, 336
- 磁场传感器, 94–97
  - 设备方向确定 (示例应用), 123–124, 130–132
  - MEMs, 95
  - 标准传感器, 65
  - 单位/范围/分辨率, 95–97
- 磁强计。另请参阅磁场传感器
- Make 杂志, 216
- ManageCameraActivity, 262, 264, 273
- ManageCameraFasterActivity, 293
- 普通话, 216
- 清单文件。另请参阅 AndroidManifest.xml
- 清单注册的广播接收器, 30–31

- 手动注册的广播接收器, 31–32
- MapActivity, 40
- MapView, 37
- MATCH 运算符, FTS, 420–421
- 匹配 (语音命令与用户语句), 407–439
  - 最佳猜测, 461–466
  - 做出有根据的猜测, 464–466
  - 放宽匹配严格性, 461–463
  - 放宽命令之间的严格性, 463–464
  - 冲突, 432–434
  - 定义, 441
  - FTS, 418–426
  - 实现, 421–426
  - MATCH 运算符, 420–421
  - 虚拟表, 418–419
  - 语法匹配算法, 438
  - 难以理解的单词, 411–412
  - 索引策略, 411–417
  - 语音索引, 414–417
  - 词干提取, 412–414
  - 内存中, 408, 409–410, 418, 439
  - Lucene 搜索引擎库分析器项目, 413
  - org.tartarus.snowball.ext.EnglishStemmer, 413–414
  - 词干提取器, 413
  - 单词搜索, 426–431
  - 多部分语音命令, 431–437
    - "add", 432–433, 436
    - "compare", 432–433, 437
    - 示例命令, 432–433
    - 有序, 408, 434–437
    - "remove", 432–433, 436–437
    - 无序, 408
  - 查询持久化存储, 418, 439
  - 语音命令部分, 407–409
  - 单词识别算法, 409–417
- MaxAmplitudeRecorder, 305, 306, 307–311
- 最大振幅录制, MediaRecorder, 305–310
- MAX_RESULTS, 382, 383, 386
- MCP7940/7901A 温度传感器, 197, 198
- 平均海平面气压。另请参阅 MSLP
- MediaRecorder, 304–314
  - AmplitudeClipListener, 305, 306, 307, 310, 311, 312, 313
  - 异步音频录制, 310–312
  - 与 AudioRecord 相比, 304, 314
  - Clapper, 304, 312–314
  - MaxAmplitudeRecorder, 305, 306, 307–311
  - 最大振幅值, 305–314
  - 准备, 305–307
  - RecordAmplitudeTask, 305, 310–312
  - 语音激活实现, 471, 481–483
- Mega ADK Arduino, 191, 192, 193, 198, 215, 216
- MEMs (微机电传感器)
  - 加速度计, 92–93
  - 定义, 66
  - 陀螺仪, 94, 196
  - 磁场传感器, 94–97
  - 磁强计, 95
  - 压力传感器, 86–89
- 菜单用法, VUI 设计, 344–345
- Metaphone, 414
- MetarAsyncTask, 171, 174, 176, 177
- MetarAsyncTask.doInBackground(), 174, 175, 176, 177
- MFi (专为 iPhone/iPad/iPod Touch 设计), 190
- Microchip MCP9700/9701A 温度传感器, 197, 198
- Microchip PIC24F 配件开发入门, 192–193
- Microchip Technology, 190, 191, 192
- 微控制器板, Arduino, 194
- 微机电传感器。另请参阅 MEMs
- 麦克风, 303–330。另请参阅拍手器
  - 作为音频传感器, 303, 329–330
  - AudioRecord.doRecording(), 317
  - 输入参数, 315–316
  - 与 MediaRecorder 相比, 304, 314
  - OnRecordPositionUpdateListener, 317–323
  - 准备, 316–317
  - 原始音频信号分析, 314–323
  - RecordAudioTask, 314
  - 录制音频, 317–323
  - startRecording(), 316–317
  - startRecordingForTime(), 316–317
- MIFARE Classic 标签, 226, 227, 249
- MIFARE UltraLights, 224, 225
- MIME 类型
  - 意图过滤器, 234–235
  - 与 NFC 语音激活, 487–488
- 最低 API 级别, NFC 库存跟踪系统, 233
- 最小延迟, 67
- Modern Device Freeduino USB 主机板, 192
- 运动检测器。另请参阅设备移动检测
- MovementActivator, 479, 480
- MovementDetectionListener, 472, 479, 480
- MovementDetector, 479, 480。另请参阅设备移动检测
- MPLAB, 192
- MSLP (平均海平面气压), 87–88, 171–174
- MultiCommandVoiceAction, 448–451
- 多部分语音命令, 431–437
  - "add", 432–433, 436
  - "compare", 432–433, 437
  - 示例命令, 432–433
  - 有序, 408, 434–437
  - "remove", 432–433, 436–437
  - 无序, 408
- 多种分辨率, searchForBarcode(), 277–278
- 多轮命令语音操作, 337–338
- 多轮食物对话 VUI 设计。另请参阅食物对话多轮 VUI 设计
- 多轮语音操作
  - AddFood, 442, 445, 455–459, 461
  - 食物对话 VUI 设计, 442
  - FoodLookup, 442, 461–463, 465
  - 实现, 455–461
  - RemoveFood, 442, 451, 455, 459–461
- 命名约定, 变量, 268
- Narasimhan, Srinivasa, 300
- 原生设备传感器, 与 AOA 传感器相比, 196
- 自然对话研究, 346
- Google 导航器, 11
- NDEF (NFC 数据交换格式), 223–224
- NDEF 消息, 223, 243–244
- NDEF 记录, 223, 243–244
- NDEF 兼容的 NFC 标签描述, 224, 225
- NFC 库存跟踪系统
  - 解析/读取 NDEF 标签, 245–246
  - 准备写入标签, 246–248
  - 响应 NDEF 标签, 241–242
  - 写入标签, 248–250
- NdefMessage, 243–244
- NdefRecord, 243–244
- 近场通信。另请参阅 NFC
- 网络位置提供程序, 8–10, 16, 17
- 网络时间协议 (NTP) 服务器, 6, 7
- NFC (近场通信), 219–254
  - 优势, 227–230
  - Android 意图过滤器系统, 229–230
  - AOA, 230
  - 应用, 创意, 253–254
  - 与 Bluetooth 相比, 227–228, 251
  - 卡模拟, 229
  - 描述, 222
  - 劣势, 227–230
  - 示例, 219
  - 低功耗/基于近距离, 228
  - PN532 NFC/RFID 控制器扩展板, 227, 230
  - 与 QR 条码相比, 227–228
  - 所需硬件, 230
  - 与 RFID 相比, 220–222
  - 安全性, 224, 226, 229
  - 单次扫描, 229
  - 小型短数据突发, 228
  - 语音激活实现, 471, 487–488
- NFC 控制器芯片, PN65N, 222, 229
- NFC 数据交换格式 (NDEF), 223–224
- NFC 库存跟踪系统 (示例应用), 230–253
  - Activity 类, 236–250
  - Android API, 233–250
  - AndroidManifest.xml, 233–236
  - 使用应用调试 NFC 标签, 232–233
  - 在设置中启用 NFC, 231–232





### NFC
- 前台分发, 237–241
- 未来注意事项, 251–253
- intent 过滤器, 233–236, 238–240
  - 自定义 MIME 类型, 234–235
  - 声明, 清单文件与 Activity 类相比, 238–239
  - 用于通用标签, 241
  - 实现, 在 NFCInventoryActivity.java 中, 239–240
  - 基于 URI 的, 235–236
- 主活动屏幕, 231
- 最低 API 级别, 233
- NDEF 标签
  - 解析/读取 NDEF 标签, 245–246
  - 准备写入标签, 246–248
  - 响应 NDEF 标签, 241–242
  - 写入标签, 248–250
- 权限, 233
- 场景, 230
- 总结回顾, 250–251
- 更新 NFC 标签 (屏幕), 231

### NFC N-Mark 标志
251

### NFC 共享, 对等
251–252

### NFC TagInfo
232–233

### NFC 标签
224–227
- 选择, 224–227
- 在线零售商, 227
- 存储大小, 价格, 安全性, 224, 226
- 写保护, 226
- MIFARE Classic, 226, 227, 249
- MIFARE UltraLights, 224, 225
- NDEF 兼容, 224, 225

### NFC TagWriter
232

### NFCAdapter
237

### NFCInventoryActivity.java
239–240

### NFCManager
237

### N-Mark 标志, NFC
251

### 噪声
105

### NorthFinder 应用
143–145

### 不是语音命令判定
468–469

### 陷波器
113

### 否/是/取消语音操作
452–454

### NTP (网络时间协议) 服务器
6, 7

### NV21 格式, 相机预览图像
273–274, 276, 279, 282, 283, 294

### NXP DESFire
225, 226

### NXP Semiconductors
222, 224, 226, 227, 232, 238, 251

### NXP SmartFX
225

### 获取 LocationManager 的引用
20–23

### 奇偶校验位数字代码
268

### onAccuracyChanged()
76, 129, 157

### onActivityResult()
255, 362, 365, 377, 384, 386, 393, 405, 407, 474

### onCameraPreview()
256, 272

### onClickListener
263, 451

### onCreate()
- DetermineAltitudeActivity, 166–167
- DetermineOrientationActivity, 127–128
- 获取 LocationManager 的引用, 20–21
- 近距离警报使用的 PendingIntent, 52–53

### onDestroy()
34, 371

### onDone()
360, 366, 367, 370, 444, 474

### onDraw()
261

### onEnteringProximity()
54

### onExitingProximity()
54

### onFaceDown()
135–136

### onFaceUp()
135–136

### onInit()
352, 353, 356, 362, 368

### onInitListener
352, 353

### OnLanguageDetailsListener
377, 378, 380, 392, 394

### onLayout()
260

### 在线零售商, NFC 标签
227

### onLocationChanged()
19, 41, 42, 58–59, 60, 62, 169, 177, 179

### onLookupLocationClick()
46

### ONLY_RETURN_LANGUAGE_PREFERENCE
383

### onMeasure()
260

### OnNotUnderstoodListener
448, 450, 466

### onPause()
25, 32, 44, 76, 239, 476

### onPreviewCallback()
272

### onPreviewFrame()
273, 274, 275, 291

### onProgressUpdatedListener
359

### onProviderDisabled()
19–20

### onProviderEnabled()
19–20

### onReceive()
30, 31, 35, 53

### OnRecordPositionUpdateListener
317–323

### onRestoreInstanceState()
476

### onResume()
272
- BroadcastReceiver 活动, 272
- 广播接收器, 32
- DetermineAltitudeActivity, 168
- LocationManager, 24
- SpeechActivator, 476

### onSaveInstanceState()
476

### onSensorChanged()
132–133, 157–158

### onSetProximityAlertClick()
51

### onStartCommand()
34, 56–58, 59, 489

### onStatusChanged()
20

### onSuccessFullInit()
351

### onToggleClick()
178, 179

### OnUtteranceCompletedListener
360

### OpenCV 讨论组
300

### 开放式对话系统
338

### OpenGL
97, 121, 143, 145

### 打开相机
258

### 有序多部分语音命令
408, 434–437

### org.tartarus.snowball.ext.
- EnglishStemmer, Lucene, 413–414

### 方向判定
另请参阅 设备方向判定

### OverlayItem
37

### 解析/读取 NDEF 标签
245–246

### PARTIAL_RESULTS
383, 391, 485

### 被动位置提供程序
16–17

### 被动 RFID 标签
220

### 有效载荷标识符
223

### 有效载荷长度
223

### 有效载荷类型
223

### PC 性能, 与智能手机相比
293

### 对等 Android API
252–253

### 对等 NFC 共享
251–252

### PendingIntent
15, 32–33, 52–53

### 权限
- android.permission.ACCESS_COARSE_LOCATION, 15, 17
- android.permission.ACCESS_FINE_LOCATION, 15, 17, 56
- 位置提供程序, 17
- NFC 库存跟踪系统, 233
- 近距离警报, 56

### 持久语音激活实现
489–494

### 持久存储机制
另请参阅 匹配
- FTS, 418–426
  - 实现, 421–426
  - MATCH 运算符, 420–421
  - 虚拟表, 418–419
- Lucene 搜索引擎库
  - 分析器项目, 413
  - org.tartarus.snowball.ext. EnglishStemmer, 413–414
  - 词干提取器, 413
  - 单词搜索, 426–431

### Peters, Alan
300

### Phonetix
414

### PIC24F 芯片
192

### PIC32 芯片
192

### 排针
194

### PipelineStage
285–288
- 示例, 286–288
- getFront(), 286
- isEmpty(), 286
- push(), 285, 287
- setOutput(), 286, 288

### playEarcon()
366, 367, 371

### playScript()
370, 371

### Pn65N NFC 控制器芯片
222, 229

### PN532 NFC/RFID 控制器扩展板
227, 230

### 点操作, 图像处理
282–283

### PointOverlayItem
37–38

### 录制质量差的单词
412

### Porter 词干提取器
412

### power()
202

### powerRequirement. Criteria 类
14

### Pratt, William K.
301

### 精度/准确度, 传感器
104–105

### 预录制语音
366, 369, 370–371

### 压力传感器
86–89. 另请参阅 DetermineAltitudeActivity
- 绝对高度, 公式, 87
- DetermineAltitudeActivity
  - 绝对高度, 170–177
  - 相对高度, 177–180
- 与 GPS 相比, 162
- MEMs, 86–89
- MSLP, 87–88
- 范围, 88
- 相对高度, 公式, 87
- 标准传感器, 65
- 单位, 88
- 用例, 88–89

### 预览
258–261

### 预览显示, 相机
258–261

### 提示
341–342
- 食物对话多轮 VUI 设计, 442
- Prompt 额外项, 语音录制, 384
- 语音执行步骤, 336, 443

### 专有传感器融合
115–118

### ProtoShield, 带面包板
198

### 近距离警报 (示例应用)
- 替代高效实现, 26–61
- GeocodeActivity 屏幕, 46
- ProximityAlertService, 56–61
  - getDistance(), 58–59
  - onLocationChanged(), 58–59
  - onStart(), 57–58
- 结构, 45–53

### 近距离警报
45–61
- 清除, 52
- 地理编码, 46–50, 61
  - 大本钟, 49
  - 定义, 46
  - 读取地理编码响应, 48–50
  - 反向, 46, 48
  - 自由女神像, 48
  - 泰姬陵, 49
- 局限性, 55–56
- PendingIntent, 52–53
- 权限, 56
- 响应, 53–55
- 设置, 50–53

### 基于近距离/低功耗, NFC
228

### 近距离传感器
65, 85–86

### ProximityAlertActivity
50–51, 55, 56, 58

### ProximityAlertBroadcastReceiver
54–55

### ProximityAlertService
56–61
- getDistance(), 58–59
- onLocationChanged(), 58–59
- onStart(), 57–58

### push()
285, 287

### QR 条形码
227–228. 另请参阅 NFC

### 四元数
65, 91, 97–98, 125

### 查询持久存储
另请参阅 匹配
- FTS, 418–426
  - 实现, 421–426
  - MATCH 运算符, 420–421
  - 虚拟表, 418–419
- Lucene 搜索引擎库
  - 分析器项目, 413
  - org.tartarus.snowball.ext. EnglishStemmer, 413–414
  - 词干提取器, 413
  - 单词搜索, 426–431

### Quirky.com
216

### 射频识别
另请参阅 RFID

### 随机误差
105

### 范围, 传感器
70–71

### 生僻词
411

### 速率, 传感器
69

### 原始音频信号分析
314–323

### 原始传感器
66–67

### 响应 NDEF 标签
241–242

### read()
203, 204, 205, 317

### ReadBarcode
271, 274, 291. 另请参阅 条形码阅读器程序

### Reader 语音操作
337–338

### readGray/image()
276

### 读取/解析 NDEF 标签
245–246

### receiveWhatHeard()
397, 405, 407, 410, 426, 441, 444, 484

### 接收位置数据
28–35

### 接收位置更新
18

### 识别失败
- 食物对话多轮 VUI 设计, 442
- 食物对话 VUI 设计, 442
- 索引, 412

### RecognizerIntent
386
- 响应, 466–468
- ACTION_GET_LANGUAGE_DETAILS, 377, 378, 380, 381, 383, 392
- ACTION_RECOGNIZE_SPEECH, 382, 383, 390, 404, 405
  - 操作
    - 额外项, 382–383
    - 类型, 382
- ACTION_WEB_SEARCH, 383, 390, 391
- 配置/处理语音结果, 385–396
- 语音识别实现, 391–403
- 语音录制过程, 374–385
- 与 SpeechRecognizer 相比, 403–405
- 用例, 386–391

### RecognizerIndexer
428

### recognizeDirectly()
403, 405

### RecordAmplitudeTask
305, 310–312

### RecordAudioTask
304

### 录制音频
另请参阅 AudioRecord

### 降低位置更新频率, 电池寿命
43–44

### 归约操作, 图像处理
283

### RefinedSoundex
414

### 注册广播接收器, 使用 Android
30–32
- 基于清单, 30–31
- 手动, 31–32

### registerReceiver()
30, 31

### 相对高度
- DetermineAltitudeActivity, 177–180
- 公式, 87

### 相对高程测量, 压力传感器
89

### 相对湿度传感器
65, 89

### 放宽匹配严格性
461–463

### 放宽命令之间的严格性
463–464

### 继电器
194

### 释放相机
258

### “remove”多部分语音命令
432–433, 436–437

### RemoveFood
442, 451, 455, 459–461

### 请求位置更新
23–25

### requestLocationUpdates()
30, 33, 43, 44, 55, 56

### requestSingleLocation()
23

### 分辨率, 传感器
67, 70–71, 93

### 响应时间, 与平滑度相比
111

### RESULTS
382

### “results” 额外项
382–383

### RESULTS_PENDINGINTENT
382, 386, 387, 388

### RESULTS_PENDINGINTENT_BUNDLE
382, 387, 388

### 零售商, NFC 标签
227

### 反向地理编码
46, 48

### 重置零点
107

### RFID (射频识别)
- 描述, 220–222
- 示例, 219
- 与 NFC 相比, 220–222
- PN532 NFC/RFID 控制器扩展板, 227, 230

### RgbAbsDiffGray
292, 294, 297

### 条形码右半部分, EAN-13 条形码
271

### 右手定则
92, 94, 98

### 旋转矩阵
91–92, 97, 98, 99, 100, 116, 123, 124, 130, 131, 132, 133, 134

### 旋转矢量传感器
- 描述, 97
- 设备方向判定 (示例应用)
  - 旋转矢量数据, 132–135
  - 传感器选择, 124–125
- NorthFinder 应用, 143–145

### RuntimeException
258, 260, 261, 265, 273

### 采样频率
67

### 采样率, AudioRecord
315–316

### 卫星星座, GPS
4

### 饱和度
67

### 说出魔法词
335, 336

### SayMagicWordDemo
351, 357, 397, 398–403

### 场景模式, 相机
266–267

### SD 卡
194, 276, 305, 306, 308, 356, 361, 427

### searchforBarcode()
276–278

### 安全元件
229

### 安全性, NFC
224, 226, 229

### SecurityException
15, 56

### Seeed Studio Seeeduino
192

### 半导体
另请参阅 Microchip Technology; NXP Semiconductors

### sendBroadcast()
382

### sendExtraCommand()
7



- 黑盒方法, 65
- 连续, 67
- 已弃用
- Sensor.TYPE_ORIENTATION, 67, 90, 98, 122
- Sensor.TYPE_TEMPERATURE, 66, 89–90
- 重力, 67, 92–93, 108, 123, 124, 130
- 惯性, 90–102
- 光, 65, 84–85
- 线性加速度, 92–93, 150
- MEMs
- 加速度计, 92–93
- 已定义, 66
- 陀螺仪, 94, 196
- 磁场传感器, 94–97
- 磁强计, 95
- 压力传感器, 86–89
- 精度/准确度, 104
- 范围, 70–71
- 速率, 69
- 原始, 66–67
- 相对湿度, 65, 89
- 分辨率, 67, 70–71, 93
- 感知设备方向/移动, 90–102
- 感知环境, 84–90
- 智能手机
  - AOA温度传感器, 190
  - 磁场传感器, 97
  - 与PC性能相比, 293
  - 物理传感器, 65
  - 近距离传感器, 85
  - 语音激活实现, 471, 479–480
- 合成, 66–67
- 温度, 89–90
- 术语/概念, 66–68
- Sensor API, Android, 68–84
- Sensor类, 68–69
- 传感器数据错误, 103–119
  - 寻址, 107–118
  - 恢复, VUI设计, 342–343
  - 类型, 105–106
- 传感器融合
  - 已定义, 101, 107
  - 图形表示, 115
  - 与专有方案相比简单, 115–118
- 传感器列表（示例应用）, 72–84
  - AndroidManifest.xml, 72–73
  - 屏幕, 72
  - SensorDisplayFragment, 76–83
  - SensorListActivity, 73–74
  - SensorSelectorFragment, 74–76
- 传感器单位
  - 加速度计, 93
  - 重力传感器, 93
  - 陀螺仪传感器, 94
  - 线性加速度传感器, 93
  - 磁场传感器, 95
  - 压力传感器, 88
- SENSOR_DELAY_FASTEST, 69
- SENSOR_DELAY_GAME, 69
- SENSOR_DELAY_NORMAL, 69
- SENSOR_DELAY_UI, 69
- SensorDisplayFragment, 76–83
- SensorEvent, 71
- SensorEvent.accuracy, 71
- SensorEventListener, 71
- SensorEvent.sensor, 71
- SensorEvent.timestamp, 71
- SensorEvent.values, 69, 71, 76, 130, 158
- Sensor.getMaximumRange(), 70–71
- Sensor.getResolution(), 67, 70–71
- SensorListActivity, 73–74
- SensorManager, 68
- SensorManager.getAltitude(), 86–87, 161–162, 169, 170–171, 187
- SensorManager.getInclination(), 101
- SensorManager.getOrientation(), 68, 91, 98–101, 116, 123, 124, 131, 134, 147
- SensorSelectorFragment, 74–76
- Sensor.TYPE_ACCELEROMETER, 66, 92–93
- Sensor.TYPE_AMBIENT_TEMPERATURE, 67, 89
- Sensor.TYPE_GRAVITY, 67, 92–93, 108
- Sensor.TYPE_GYROSCOPE, 66, 94
- Sensor.TYPE_LIGHT, 66, 84–85
- Sensor.TYPE_LINEAR_ACCELERATION, 67, 92–93, 111
- Sensor.TYPE_ORIENTATION, 67, 90, 98, 122
- Sensor.TYPE_PRESSURE, 66, 86–89, 114
- Sensor.TYPE_PROXIMITY, 66, 85–86
- Sensor.TYPE_ROTATION_VECTOR, 67, 97
- Sensor.TYPE_TEMPERATURE, 66, 89–90
- 序列, 288
- Serial.begin(), 200
- Serial.print(), 200
- Serial.println(), 200
- 服务集标识符 (SSID), 9
- 服务
  - 持久语音激活, 489–494
  - 位置移动跟踪应用, 34–35
- 设置语言菜单选项, 381
- Set对象, 内存匹配, 408, 409–410, 418, 439
- setCamera(), 260
- setCameraDisplayOrientation(), 262–263
- setFocusAreas(), 272
- setLanguage(), 352, 368
- setNdefPushMessage(), 252
- setNdefPushMessageCallback(), 252
- setOnPositionUpdate(), 381
- setOutput(), 286, 288
- setParameters(), 261
- setPrompt(), 452
- setSpokenPrompt(), 452
- setTextToSpeechSettings(), 352, 353
- setTtsListener(), 360
- setup() 和 loop(), 195, 199, 200, 201, 202, 204
- setWhiteBalance(), 298
- S-GPS, 6
- 共享偏好设置, 352, 354, 358
- 扩展板, 194
- 静默, 366, 367
- 简单移动平均, 低通滤波器, 108–110
- 简单移动中位数, 低通滤波器, 111
- 简单传感器融合, 115–118
- SimpleCaptureActivity, 255–256
- 歌唱削波器
  - AudioClipListener, 304, 327–329
  - 描述, 304
  - 实现, 327–329
  - 零交叉法, 325–327
- 单次扫描, NFC, 229
- 草图, Arduino, 195, 199–205
- SLP METER字符串, 176
- 小短数据突发, NFC, 228
- SmartFX, NXP, 225
- 智能手机
  - AOA温度传感器, 190
  - 磁场传感器, 97
  - 与PC性能相比, 293
  - 物理传感器, 65
  - 近距离传感器, 85
  - 传感器融合, 116
- 平滑参数, 低通滤波器, 111
- 平滑度, 与响应时间相比, 111
- Sony Felica, 225, 226
- Soundex语音索引算法, 414–416, 417
- SoundsLikeWordMatcher, 411, 416–417, 484
- SparkFun Electric Sheep, 192
- SparkFun IOIO, 193
- 空间变换操作, 图像处理, 283
- speak(), 366, 367, 371, 444
- 语音响应（可选）, 语音执行步骤, 443
- 语音合成, TTS API, 366–377
- 语音激活实现, 471–494
  - Activity, 472, 475–479, 494
  - 连续语音识别, 471, 483–487
  - 麦克风, 471, 481–483
  - 移动检测（物理传感器）, 471, 479–480
  - MovementDetectionListener, 472, 479, 480
  - NFC, 471, 487–488
  - 持久语音激活服务, 489–494
  - 启动语音识别, 473–475, 494
  - 摘要列表, 471
  - 流程摘要, 472, 494
  - 时间延迟处理, 473–475, 494
- 语音卫生, VUI设计, 344
- 语音识别, 333–494. 另请参见语音激活实现
  - 直接语音识别 连续语音识别相比, 471, 483–487
  - SpeechRecognizer, 403–405, 484 功能, 334 流行度, 333 启动, 473–475, 494
  - 语音识别 API, 377–405 初始化过程, 377–382 TTS和语音识别, 演示活动, 398–403
  - 语音录制过程, RecognizerIntent, 384
  - SpeechActivationLauncher, 473–474
  - SpeechActivationListener, 472, 480, 481–482
  - SpeechActivationNfcTagReceiver, 487–488
  - SpeechActivatorService, 489–493
  - SpeechActivator. 另请参见语音激活实现
  - Activity, 472, 475–479, 494
  - 行为, 472
  - 接口, 472
  - SpeechActivationRecognizer.startStop, 476, 479
- SPEECH_INPUT_COMPLETE_SILENCE_LENGTH_MILLIS, 382, 383
- SPEECH_INPUT_MINIMUM_LENGTH_MILLIS, 382, 383, 405
- SPEECH_INPUT_POSSIBLY_COMPLETE_SILENCE_LENGTH_MILLIS, 382, 383
- SpeechRecognitionLauncher, 474–475, 487–488, 493–494
- SpeechRecognitionResultsActivity, 377, 387–389, 474–475
- SpeechRecognizerUtil, 377, 391, 392, 393
- SpeechRecognizer, 403–405. 另请参见 RecognizerIntent
- SpeechRecognizingActivity, 377, 380, 391, 392, 393–398, 403, 404, 405
- SpeechRecognizingActivity. checkForLanguage(), 380
- SpeechRecognizingAndSpeakingActivity, 474
- 语音合成数据应用, 356
- speechAccuracy. 条件类, 14
- speechRequired. 条件类, 14
- SQLite FTS. 另请参见 FTS
- SSID (服务集标识符), 9
- startActivity(), 476
- startActivityForResult(), 255, 363, 382, 387
- startRecordingAcceleration(), 154, 155
- startRecording(), 316–317
- startRecordingForTime(), 316–317
- 静态命令字, 408, 411
- 自由女神像, 地理编码, 48
- StemmedWordMatcher, 411, 413–414
- 词干提取, 412–414
- stopReadingAccelerationData(), 156
- 存储大小, NFC标签, 224, 226
- 子采样图像, 混叠, 295
- 成功确认, VUI设计, 342–343
- SUPPORTED_LANGUAGES, 383
- surfaceChanged(), 260
- surfaceCreated(), 259
- surfaceDestroyed(), 259
- SurfaceHolder, 259–260
- SurfaceView, 258–259
- switchCamera(), 260, 263, 264, 293
- 切换摄像头, 264
- synthesizeToFile(), 368
- 合成传感器, 66–67
- 系统误差, 105
- TagAge.net, 227
- TagInfo, 232–233
- Tagstand, 227
- TagWriter, 232
- 泰姬陵, 地理编码, 49
- 预录提示, 342
- 任务, 语音操作, 339–340
- 温度传感器, 89–90. 另请参见 AOA和温度传感器测试
- TTS初始化, 360–361
- VUI设计, 346–347
- TextToSpeech, 358
  - 类, 350
  - 对象初始化, 349, 350–366
  - SayMagicWordDemo, 351, 377, 397, 398–403
- 文本转语音. 另请参见 TTS
- TextToSpeechDemo, 350, 366, 369–370, 371–376, 397
- TextToSpeech.areDefaultsEnforced(), 368
- TextToSpeech.Engine.ACTION_CHECK_TTS_DATA, 360, 361–366
- TextToSpeech.Engine.ACTION_INSTALL_TTS_DATA, 357
- TextToSpeech.Engine.ACTION_TTS_DATA_INSTALLED, 358
- TextToSpeech.FAILURE, 352
- TextToSpeechInitializer, 350, 351, 352, 353, 354, 372, 398
- TextToSpeechInitializerByAction, 360, 362, 363, 364
- TextToSpeechInitializer.installLanguage(), 357
- TextToSpeech.isLanguageAvailable(), 353, 354, 355, 356, 383
- TextToSpeech.LANG_AVAILABLE, 353
- TextToSpeech.LANG_COUNTRY_AVAILABLE, 353





- TextToSpeech.LANG_COUNTRY_VAR_AVAILABLE, 353
- TextToSpeech.LANG_MISSING_DATA, 353
- TextToSpeech.LANG_NOT_SUPPORTED, 353
- TextToSpeech.StartupListener, 350, 351, 352, 358, 371, 398
- 三维向量, 角度, 91, 92
- 阈值, 最大振幅, 313–314
- 阈值处理
  - 已定义, 282
- searchforBarcode(), 276–277
- 时间延迟
  - 传感器错误, 105
- 语音激活实现, 473–475, 494
- 首次定位时间 (TTFF) 值, 16, 18, 26, 176
- Timing extra, 语音录制, 384
- 切换按钮处理程序, 设备移动检测, 153–154
- Topaz, Broadcom, 225
- Torreno, Phillip, 216
- toString(), 49–50
- 总加速度, 153
- Touchacone, 229, 253
- 跟踪设备移动 (示例应用), 27–44
  - Android 应用程序组件, 27
  - 电池消耗, 27, 43–44
  - 广播接收器, 28–34
  - 持续跟踪设备位置数据, 27, 43–44
  - 过滤位置数据, 40–43
  - 功能概览, 27
  - Google 地图库组件, 36–40
  - 主屏幕, 28
  - 接收位置数据, 28–35
  - 服务, 34–35
  - 查看位置数据, 35–40
- TrackLocationActivity, 31, 32, 35, 36, 37, 40
- TrackLocationBroadcastReceiver, 30, 31, 33
- TrackLocationOverlay, 38–40
- 培训用户, VUI 设计, 340–341
- 三角测量, 5, 10
- "试试语音" 按钮
  - RecognizerIntent 用例, 391
  - 设置语言菜单选项, 381
  - 语音激活方法, 472
  - 语音识别实验, 418
- "试试文本转语音", 350, 366, 368, 369
- TTFF (首次修复时间) 值, 16, 18, 26, 176
- TTS (文本转语音)
  - 设备移动检测 (示例应用), 147
  - 设备方向确定 (示例应用), 121, 122, 135–143, 146
  - 功能, 335
  - TTS API, 349–377
    - 初始化过程, 349, 350–366
    - LanguageDataInstallBroadcastReceiver, 350, 354, 357, 358–359
    - 语音合成, 366–377
    - 使用步骤, 349
    - TextToSpeech.areDefaultsEnforced(), 368
    - TextToSpeechDemo, 350, 366, 369–370, 371–376, 397
    - TextToSpeech.Engine.ACTION_CHECK_TTS_DATA, 360, 361–366
    - TextToSpeech.Engine.ACTION_INSTALL_TTS_DATA, 357
    - TextToSpeech.Engine.ACTION_TTS_DATA_INSTALLED, 358
    - TextToSpeech.FAILURE, 352
    - TextToSpeechInitializer, 350, 351, 352, 353, 354, 372, 398
    - TextToSpeechInitializerByAction, 350, 362, 363, 364
    - TextToSpeechInitializer.installLanguage(), 357
    - TextToSpeech.isLanguageAvailable(), 353, 354, 355, 356, 358, 363
    - TextToSpeech.LANG_AVAILABLE, 353
    - TextToSpeech.LANG_COUNTRY_AVAILABLE, 353
    - TextToSpeech.LANG_COUNTRY_VAR_AVAILABLE, 353
    - TextToSpeech.LANG_MISSING_DATA, 353
    - TextToSpeech.LANG_NOT_SUPPORTED, 353
    - TextToSpeech.StartupListener, 350, 351, 352, 358, 371, 398
  - TTS 和语音识别, 演示活动, 398–403
- 轮次
  - 完成, 用户界面屏幕流程, 336
  - 多轮语音操作
    - AddFood, 442, 445, 455–459, 461
    - 食物对话 VUI 设计, 442
    - FoodLookup, 442, 461–463, 465
    - 实现, 455–461
    - RemoveFood, 442, 451, 455, 459–461
- Uno Arduino 外形规格, 191
- 无序多部分语音命令, 408
- unregisterReceiver(), 31
- UpdateSelectedSensor(), 128–130
- UpdateViewBroadcastReceiver, 33
- UPM, 227
- 基于 URI 的意图过滤器, 235–236
- USB 主机/USB 配件, AOA, 190
- UsbAccessory, 208
- UsbManager, 205, 208
- useHighPassFilter, 154
- 用户隐式提示, 食物对话多轮 VUI 设计, 422
- 用户界面屏幕流程, VUI, 336
- 用户的语句。另见 匹配; VUI 设计
- 'uses-feature' 声明., 72
- UtteranceProgressListener, 360, 366, 377, 399
- 范德比尔特大学, 300
- 变量命名约定, 268
- 速度滤波器, 43
- verifyClickDialog(), 270–271
- verticalAccuracy, Criteria 类, 14
- 查看位置数据, 35–40
- 虚拟 FTS 表, 418–419
- VIRTUAL_TABLE, 418–419
- 语音操作, 441–470
  - AlertDialogs, 451–455
  - 适当任务, 339–340
  - 执行
    - 步骤, 336, 443
  - 与语音操作相关的类, 443–444
    - Food Edit, 442, 444, 461, 464
    - Food Lookup, 442, 465
  - 多轮
    - AddFood, 442, 445, 455–459, 461
    - 食物对话 VUI 设计, 442
    - FoodLookup, 442, 461–463, 465
    - 实现, 455–461
    - RemoveFood, 442, 451, 455, 459–461
  - 开放式对话系统, 338
  - 轮次完成, 336
  - 类型, 337–338
  - 是/否/取消, 452–454
- 语音命令。另见 匹配
  - 多部分, 431–437
    - "添加," 432–433, 436
    - "比较," 432–433, 437
    - 示例命令, 432–433
    - 有序, 408, 434–437
    - "移除," 432–433, 436–437
  - 无序, 408
  - 非语音命令判定, 468–469
  - 部分, 407–409
- 语音交互设计 (Harris), 338, 347
- 语音用户界面。另见 VUIs
- 语音操作
  - 接口 (代码), 444–445
  - 与语音操作相关的类关系, 443–444
- 语音操作命令
  - AddFood, 442, 445, 455–459, 461
  - 执行, 448–451
  - FoodLookup, 442, 461–463, 465
  - 接口 (代码), 444–445
  - RemoveFood, 442, 451, 455, 459–461
  - 与语音操作相关的类关系, 443–444
- 语音操作执行器
  - 实现 (代码), 445–448
  - 与语音操作相关的类关系, 443–444
- Voice AlertDialog, 451–455, 459–460
- VUI 设计, 338–347
  - Beta 测试, 347
  - 食物对话多轮 VUI 设计
    - AddFood, 442, 445, 455–459, 461
    - FoodLookup, 442, 461–463, 465
    - RemoveFood, 442, 451, 455, 459–461
  - 轮次, 用于语音操作命令, 442
  - 语音操作, 442
  - 食物对话 VUI 设计
    - 用于实现的类, 427
    - 缺陷, 442
    - 使用 Lucene 进行单词搜索, 427–431
  - 目标, 334
  - 免手/免眼, 336, 340, 470, 471, 483, 494
  - 自然对话研究, 346
  - 测试, 346–347
  - 语音操作任务, 339–340
  - 应用/用户将说什么, 340–345
    - 意外语音激活, 343–344
    - 确认成功, 342–343
    - 限制语音输入, 340
    - 错误恢复, 342–343
    - 菜单用法, 344–345
    - 提示用户, 341–342
    - 语音卫生, 344
    - 培训用户, 340–341
  - 奥兹巫师研究, 346
- VUIs (语音用户界面)
  - 已定义, 333
  - 与 GUI 相比, 338, 344, 443
  - 用户界面屏幕流程, 336

### W
- "等待" 共享偏好设置, 352, 354, 358
- wasListeningForActivation, 476
- 天气感应, 压力传感器, 89
- WEB_SEARCH_ONLY, 383, 390
- 加权平滑, 低通滤波器, 108
- "返回什么" 额外数据, 382–383
- "发送结果到哪里" 额外数据, 382–383
- 白平衡, 265–266
- "每个创客都应该学中文," 216
- Wi-Fi 接入点, 8–9
- 奥兹巫师研究, 346
- Words, Robert E., 301
- 难以理解的单词, 411–412。另见 语音命令
- 单词搜索, 使用 Lucene, 426–431
- 单词识别算法, 409–417
- WordActivator, 484–487
- Wordlist, 434, 449
- WordMatcher
  - "添加" 命令, 410
  - "添加" 多部分命令, 433
  - 其他方法, 435
  - Lucene’s org.tartarus.snowball.ext.EnglishStemmer, 413–414
  - 将单词匹配到预定义 Set, 409–410
  - "移除" 多部分命令, 432–433
  - Soundex 比较, 415–416
  - SoundsLikeWordMatcher, 411, 416–417, 484
  - StemmedWordMatcher, 411, 413–414
- write(), 203, 205
- 写保护, NFC 标签, 226
- 写入 NDEF 标签, 246–250
- writeGrayImage(), 276

### X
- X 轴, 加速度数据, 151–152
- xAL (可扩展地址语言) 规范, 49
- xml/accessory_filter.xml, 206–207

### Y
- Y 轴, 加速度数据, 152
- 是/否/取消 语音操作, 452–454
- YUV 颜色空间, 273, 283, 291, 295

### Z
- Z 轴, 加速度数据, 152
- 零偏移, 105
- 零交叉法, 歌唱拍手器, 325–327
- 缩放按钮, 相机, 263
- Zxing Google 代码站点, 278

## 免费试用 Safari Books Online 15 天 + 最多 12 个月 15% 折扣*

通过此 15 天试用优惠，免费在线阅读本书——以及成千上万的其他书籍。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_553_0.png)

使用 Safari Books Online，您可以搜索并无限访问数十家领先出版商提供的数千本技术、数字媒体和专业发展书籍及视频。以一项低廉的月度或年度订阅价格，您将获得：

- 可访问数百个由专家主讲的当前热门主题教学视频。
- 示例代码，帮助加速各种软件项目
- 功能强大的组织功能，包括收藏夹高亮、标签、笔记、混搭等
- 使用任何带浏览器的设备进行移动访问
- Rough Cuts 预出版手稿

### 立即开始您的免费试用！

访问 www.safaribooksonline.com/wrox46 以获取 st

*仅限新订阅者。折扣适用于 Safari Library，且有效期为首 12 个连续月度计费周期。Safari Library 在部分国家/地区不可用。





## 相关 Wrox 图书

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_554_0.png)

### 专业 Android 4 应用开发
ISBN: 978-1-118-10227-5
本书深入介绍了 Android SDK，让现有 Android 开发者能够利用新功能，同时也为新 Android 开发者入门提供所需基础。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_554_1.png)

### 使用 Mono for Android 和 .NET/C# 进行专业 Android 编程
ISBN: 978-1-118-02643-4
本书旨在为读者提供一本全面可靠的资源，指导他们深入 Android 应用编程领域，是必备之作，展示了如何使用 Mono 和 C# 编写可在 Android 设备系列上运行的应用程序。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_554_2.png)

### Ivor Horton 的 Java 入门经典，Java 7 版
ISBN: 978-0-470-40414-0
无论您是初学者还是转向 Java 的有经验程序员，都将学习如何使用 Java SE 7 构建现实世界的 Java 应用程序。

## 利用丰富的 Android 传感器构建全感知应用

如果您想为 Android 创建真正惊人的应用，就必须知道如何充分利用其所有功能。本书通过为您提供所需的知识和代码，帮助您充分利用 Android 传感器，从而实现这一目标。从确定智能手机位置和解读物理传感器，到处理图像、音频和语音识别，您将学习如何有效地应用与传感器相关的 API。有了这些信息，您不仅能在开发过程中节省时间，还能构建功能齐全的应用，集成全新的交互和自动化水平。

### 专业 Android 传感器编程：

- 展示实现位置跟踪和接近警报的各种方式
- 揭示 SensorManager API 中可用物理传感器背后的物理原理，让您知道如何恰当地应用它们
- 展示用于解读噪声传感器数据和检测变化的算法代码
- 演示如何测量设备属性（如方向和运动）以及环境属性（如相对高度）
- 探讨使用 Android Open Accessory (AOA) 访问外部传感器
- 描述近场通信 (NFC) 技术及其 API
- 提供图像和信号处理代码，用于检测相机和麦克风捕获的模式
- 公开使用 Android 语音识别和文本转语音 API 创建可靠、用户友好、支持语音的应用所需的所有组件

Greg Milette 是一名专业 Android 开发者，也是 Gradion Technologies（一家应用开发公司）的创始人。他喜欢构建像 Digital Recipe Sidekick 这样的实用应用，并为 StackOverflow 做出贡献。

Adam Stroud 是 RunKeeper Android 版的首席开发者。他自称“phandroid”，并活跃于 StackOverflow 和 Android Google 群组上的 Android 虚拟社区。

Wrox Professional 指南由在职开发者编写，旨在满足日常需求。它们提供示例、实用解决方案和新技术的专家教育，所有内容均旨在帮助程序员做出更好的工作。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_555_0.png)

## wrox.com

## 程序员论坛

加入我们的程序员对程序员论坛，就本书提出并回答编程问题，参与行业最热话题的讨论，并与来自世界各地的程序员交流。

## 代码下载

充分利用本书以及其他数百本书籍中的免费代码示例，所有代码均可直接使用。

## 阅读更多

查找数百本书籍的文章、电子书、样章和目录，以及更多与您关心的编程主题相关的参考资源。

ISBN 978-1-118-16346-9 59.99

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_555_1.png)

Wrox™ 是 WILEY 的出版品牌

同时提供电子书版本

$49.99 美元 $59.99 加元

编程 / 移动与无线 / Android

