# 模块化 Java：OSGi 与 Spring 灵活应用构建指南 (Pragmatic Programmers)






## 读者对《模块化 Java》的评价

克雷格·沃尔斯在这本书中出色地涵盖了这个非常重要的主题。无论你是在开发企业应用程序还是运行在手机上的应用程序，模块化都是你必须掌握的东西，我想不出比你手中拿着的这本书更好的资源了。

- 文卡特·苏布拉马尼安博士
  乔尔特奖获奖作者，Agile Developer, Inc. 创始人

写作精彩，内容有趣。我发现“动手实践”的风格很吸引人。感觉就像你正在参加一个 OSGi 工作坊，尝试所有工具并查看结果。……做得好，克雷格！

- 弗雷德里克·道乌
  作者，《Stripes……Java Web 开发再次变得有趣》

克雷格在这本书中出色地讲解了使用 OSGi 编写模块化 Java Web 应用程序的“为什么”和“怎么做”。

- 埃里克·韦布斯特
  资深架构师，Ceredera

克雷格将许多人认为是复杂主题的内容立即去除了 FUD（恐惧、不确定性和疑虑），然后展示了 OSGi 的强大和优雅，尤其是在使用 Spring 构建企业级 Java 应用程序时。通过让 OSGi 和 Spring 对全球 Java 开发者更加易于使用，克雷格为整个行业做出了巨大贡献，我计划继续成为使用这些技术构建模块化和灵活应用程序的开发者浪潮的一部分！也许这本书价值的最好证明是，即使在书完全写完之前，它就已在我现实世界的项目中立即可行和适用！这将是开发者充分利用软件开发这些进步的首选书籍。

- 迈克·纳什
  总裁，JGlobal Ltd.

克雷格的风格有趣且易于阅读，同时他处理非常技术性的材料。这本书揭开了一个即使是经验丰富的开发者也苦苦挣扎的主题的神秘面纱。即使你不使用 Java 编程，这本书也会改善你的设计思维，帮助你更好地使用组件。

> 德里克·莱恩
> 首席技术官，Semantra, Inc.

克雷格又做到了！就像他过去在 Spring Framework 等技术上所做的那样，他精心打造了一本清晰、简洁且全面的书籍。开发者和架构师都会发现这是一个宝贵的工具，当他们将 Java 模块化提升到新水平时。

> 保罗·纳尔逊
> 软件工匠



## 简介

欢迎来到模块化 Java 的世界！

构建和部署单体应用程序已成为过去。由多个较小且定义明确的模块组成的应用程序是更好的选择。通过将可能更改的设计和实现细节隐藏在稳定的 API 之后，每个模块都更容易维护、测试和理解。这最终影响整个应用程序的可维护性和可测试性。

不幸的是，截至 Java 6，Java 内置的模块化设施受到严重限制。命令式指令被模块化为方法，然后被模块化为类。类可以进一步收集到包中，包提供了一种弱形式的模块化。但 Java 的模块化到此为止。Java 没有提供将类或类包模块化为粗粒度模块的手段。

在 Java 不足之处，OSGi 介入。OSGi 是一个将模块化带到 Java 平台的框架规范¹。在本书中，我们将看到 OSGi 如何能够实现定义明确、松耦合模块的开发，这些模块可以组装成完整的应用程序。

但在我们过于兴奋之前，让我们通过偷听两位同事去吃午餐路上的对话，来了解 OSGi 解决的问题类型。

1. 可以从 http://www.osgi.org/Specifications/HomePage 下载 OSGi 框架和服务补全规范。

## 1.1 新轮子

**吉姆：** 嘿，这是新车吗？

**布赖恩：** 是啊。漂亮的座驾，对吧？

**吉姆：** 真的很不错。但你不是上周才买了新车吗？

**布赖恩：** 是啊……这都是作为负责任的车主的一部分。

**吉姆：** 什么？

**布赖恩：** 你知道……换新机油、新空气滤清器、新雨刮器片。而且一箱油只能开大约一周。你知道的。

**吉姆：** 其实，我不知道。

**布赖恩：** 你当然知道！每辆车最终都会油量不足。是时候换一辆油箱满的了，对吧？

**吉姆：** 不。当我的车油量不足时，我会去加油站加满油。

**布赖恩：** 好吧，也许……但你打算怎么办？开同一辆车几年？至少轮胎会磨损。那时你打算怎么办？你不能只是买新轮胎然后替换掉旧的。

**吉姆：** 好吧，其实……

（吉姆停顿了一下，意识到自己已经失去了继续谈话的兴趣。）

**吉姆：** （尴尬的沉默停顿后）那么，你这个周末有什么安排？

**布赖恩：** 收拾箱子。我们要搬新房子了。

**吉姆：** 真的吗？你没提过。

**布赖恩：** 好吧，这是最近的决定。我们厨房的灯泡烧坏了，所以……

## 1.2 模块化

布赖恩的问题是缺乏模块化——或者更准确地说，是他未能认识到汽车的模块化。汽车不是单体——它们由几个不同的独立组件组成。通常是



比起更换整辆车，在需要更换或升级那些部件时单独更换它们更具成本效益。

如果在像汽车这样坚硬的东西中都可以替换和升级组件，那么为什么不能在像软件这样柔软的东西中这样做呢？

我知道你在想什么。你认为自己已经将应用程序设计为模块化的。你将类和接口放入按功能组织的包中。你将应用程序设计为功能层。你通过将功能抽象到接口背后来保持低耦合。也许你使用诸如Spring之类的依赖注入框架来实现替换一个实现类为另一个。你甚至可能已经将应用程序拆分为两个或多个单独构建的项目。

这些都是很棒的事情。但是，如果你的应用程序如此模块化，那么为什么你仍然将其作为一个巨大的单体WAR文件部署呢？

我认为你的应用程序可能没有你想象的那么模块化。

## 什么是模块化？

简单来说，模块是一个更大系统中的自包含组件。然而，超越这个陈词滥调的定义，一个设计良好的模块的两个关键属性是高内聚和低耦合。

专注于一件事并把它做好是内聚的本质。一个高度内聚的模块专注于一个明确的任务，不包含任何不有助于该焦点的内容。因此，内聚的模块往往是细粒度的、健壮的、可重用的，并且更容易理解。

内聚是模块关注点的内部度量，而耦合是模块与其他模块交互方式的外部度量。松耦合模块仅通过稳定的抽象依赖于其他模块，而不了解底层的实现。因此，对一个模块实现的更改很少会影响与其交互的模块。

应用程序可以从模块化中以多种方式受益：

- 可变性：如果应用程序中的每个模块仅通过其发布的接口（而不是通过其内部实现）来知晓，那么只要它们发布相同的接口，就很容易用另一个模块替换一个模块。正如我的朋友Mike Nash所说，模块化“使我们能够更快地改变主意”。
- 可理解性：具有明确边界的内聚模块单独研究和理解要容易得多，最终这会导致对整个应用程序更深入的理解。
- 并行开发：模块可以几乎相互独立地开发，使开发团队能够沿着模块边界拆分任务。
- 改进的可测试性：虽然单元测试和集成测试都是良好的实践，但通过将每个模块作为一个内聚单元进行测试，可以实现另一层次的测试。
- 重用和灵活性：取决于模块的范围及其功能抽象得有多好，将为一个应用程序设计的模块重用于完全不同的应用程序是非常可能的。在更大的范围内，甚至可以想象一个应用程序中使用的一组模块可以在另一个上下文中重新组装以生成不同的应用程序。

模块化并非新概念，这可能不会让你感到太惊讶。它是制造各种系统（无论是软件还是其他）的常见策略。事实上，在他们的1970年著作（参见《设计系统程序》[GP70]）中，Richard Gauthier和Steve Ponto总结了模块化的优点：

对项目工作进行明确的分段可以确保系统的模块化。每个任务形成一个独立的、明确的程序模块。在实现时，每个模块及其输入和输出都明确定义；与其他系统模块的预期接口没有混淆。在检查时，模块的完整性被独立测试；在开始检查之前同步多个任务的完成时，几乎没有调度问题。最后，系统以模块化的方式进行维护；系统错误和缺陷可以追溯到特定的系统模块，从而限制了详细错误搜索的范围。

大多数编程语言都在某种程度上支持模块化。甚至有一些旧的编程语言，例如Modula-2和MIL，是以模块化为核心关注点创建的。

![](img/1e753e1355d8d3dca5fccacb660e00a3_13_0.png)

图1.1：JAR文件提供的边界是人为的，并在运行时消失。

但是Java呢？Java在开发模块化应用程序方面提供任何帮助吗？

## Java中的模块化

Java存档（JAR）文件通常被视为Java中的模块化单元。然而，不幸的是，JAR文件只提供一种模块化的薄薄幻象。

一个典型的JAR文件实际上只是一种部署时的便利，为给定的一组类、接口和其他资源提供容器。如图1.1所示，一旦JAR被放入类路径，JAR边界就会消失——连同任何模块化概念一起。JAR的所有内容都与类路径中每个其他JAR文件的内容一起位于应用程序的类空间中。因此，JAR文件中的每个公共类都可以被类空间中的每个其他类访问。

此外，除了在文件名中嵌入版本号之外，JAR文件没有提供实用的版本控制概念。很难确切知道你正在处理给定JAR文件的哪个版本。

### 关注OSGi 4.2

在我写作时，版本4.1是OSGi规范的最新版本。但是，版本4.2正在开发中，并且很快就会最终定稿。那里有一些好东西，例如分布式OSGi、通用命令行外壳以及基于Spring动态模块的新声明式服务模型。

因此，虽然JAR文件可能表现出支持模块化的外观，但其薄弱的边界无法限制对其内部实现的访问。这使得它们容易被滥用，并且JAR文件之间存在紧密耦合。

需要的是一种加固JAR文件边界的方法，使外部人员只能看到和使用库的发布API。正巧，OSGi就是为此而生的。

## 1.3 OSGi简介

OSGi是一个组件框架规范，为Java平台带来了模块化。OSGi使能够创建高度内聚、松耦合的模块，这些模块可以组合成更大的应用程序。此外，每个模块都可以单独开发、测试、部署、更新和管理，对其他模块的影响最小或没有影响。

让我们来看看构成OSGi 4.1规范的要素，并看看它们如何支持Java中的模块化应用程序开发。

### OSGi的关键要素

从下一页的图1.2中可以看出，OSGi在Java平台之上构建了模块定义、模块生命周期、服务注册表、服务和安全层。

在最低级别，OSGi规范为基于Java的模块定义了部署模型。OSGi中的部署单元称为bundle。OSGi没有创建完全新的部署机制，而是利用现有的JAR文件格式作为bundle。OSGi bundle与常见的JAR文件非常相似，只是它们的META-INF/MANIFEST.MF

![](img/1e753e1355d8d3dca5fccacb660e00a3_15_0.png)

图1.2：OSGi框架为模块提供生命周期、服务注册表以及用于构建模块化应用程序的服务集合。

文件包含OSGi特定的元数据，包括确定的名称、版本、依赖项和其他部署详细信息。

一旦bundle被安装到OSGi框架中，OSGi生命周期就管理bundle的状态。bundle可以从框架中安装、启动、停止和卸载，遵循OSGi规范规定的生命周期。

OSGi还提供一个服务注册表，bundle可以使用它发布和/或消费服务。如下一页图1.3中的三联图所示，OSGi的服务注册表支持一种面向服务架构（SOA）。然而，与许多依赖Web服务进行通信的SOA解释不同，OSGi服务在同一个Java虚拟机中发布和消费。因此，OSGi有时被描述为“JVM中的SOA”。

利用服务注册表，OSGi规范还定义了框架中可能提供的几个核心服务。这些包括日志服务、HTTP服务和配置服务等。

最后，OSGi规范定义了一个跨越其他层的可选安全层。该层确保bundle被部署



![](img/1e753e1355d8d3dca5fccacb660e00a3_16_0.png)

图 1.3: OSGi bundles 既可以发布服务，也可以消费服务。一个在 JVM 中的 SOA！

通过使用数字签名对其进行身份验证，或验证 bundle 更新仅发生在 bundle 最初安装的位置，从而安全地进行。此外，安全层可能支持 Java 2 风格的权限，以控制 bundle 类的加载和执行。

## OSGi 如何解决模块化问题？

当我们考虑 Java 内置的模块化支持时，我们发现它有所不足。现在让我们来看看 OSGi 的特性，看看它如何将模块化带到 Java 平台。

## 内容提要

在 OSGi 中，每个 bundle 都被加载到其自己的类空间中。因此，bundle 的内容是私有的，除非显式导出。这使得 bundle 的内部实现可以在不影响依赖其相对稳定的公共 API 的其他 bundle 的情况下进行演变。

这与普通 JAR 文件形成对比，后者的全部内容都会被倾倒到应用程序的类空间中，供其他每个类查看。

![](img/1e753e1355d8d3dca5fccacb660e00a3_17_0.png)

图 1.4: 可以同时将多个版本的 bundle 安装到 OSGi 中。

## 服务注册表

通过提供“在 JVM 中的 SOA”，OSGi 使模块能够发布服务，并依赖于其他 bundle 发布的服务。服务通过其发布的接口来识别，而不是通过实现。这意味着服务发布者和消费者之间的耦合度保持较低。

## 并行 Bundle 版本

因为每个 bundle 都有自己的类空间，所以同一个 bundle 的两个或多个版本可以同时存在于 OSGi 框架中。如果没有 OSGi，像图 1.4 这样的依赖图会带来两难困境：你必须选择使用哪个版本的 Zab，并希望它能与两个依赖库一起工作。然而在 OSGi 中，你不需要选择——两个版本可以同时存在，每个依赖 bundle 都可以使用满足其需求的 Zab 版本。

即使你的应用程序不太可能直接依赖于库的多个版本，它也可能通过其直接依赖间接地依赖于两个或多个版本。OSGi 使所有 bundle 都能够依赖于最适合它们的其他 bundle 的版本。

## 动态模块化

将 bundle 隔离在各自的类空间中的另一个后果是，任何给定的 bundle 都可以独立于框架中的其他 bundle 进行安装、停止、启动、更新或卸载。其中，这使得在应用程序继续运行的同时，可以用同一 bundle 的较新版本替换掉一个 bundle。

## 强命名

与传统的 JAR 文件不同，传统 JAR 文件无法明确地标识自身，OSGi bundle 通过 bundle 清单中的名称（称为 bundle 的 *符号名称*）和版本号进行离散标识。

需要注意的是，OSGi 并非模块化的银弹。仅仅将 OSGi 采纳到你的应用程序架构中，并不一定会使你的应用程序更加模块化。你仍然需要确保你创建的模块遵循良好的模块化设计。不过，OSGi 确实通过使创建定义明确的模块变得容易，并在某些情况下使不这样做变得更加困难，从而鼓励模块化编程实践。

## 1.4 路线图

我们将采取循序渐进的方法来探索 OSGi，从 OSGi 基础开始。在第 2 章，*入门*，第 24 页中，我们将通过了解两个最流行的 OSGi 框架实现 Apache Felix 和 Eclipse Equinox 来初步探索 OSGi。我们还将开始开发一些简单的 OSGi bundle，并在将它们部署到 OSGi 框架中时看到它们的运行情况。

第 3 章，*老兄，我的 JAR 在哪里？*，第 45 页将为本书的其余部分设置舞台，描述 *老兄，我的 JAR 在哪里？*，即我们在学习 OSGi 和 Spring Dynamic Modules 时将构建的示例应用程序。在本章中，我们将介绍应用程序的基本功能，以及如何使用 OSGi 来开发它的高级设计概述。我们还将了解一个名为 Pax Construct 的 OSGi 开发工具包。[^2]

[^2]: http://wiki.ops4j.org/display/ops4j/Pax+Construct

在第 4 章，*使用 Bundle*，第 59 页中，我们将通过构建将定义领域对象的 bundle 之一来开始示例应用程序。在此过程中，我们将学习如何将 bundle 的内容与其他 bundle 共享，以及如何从我们的 bundle 依赖的 bundle 中导入内容。我们还将看到如何处理未作为 OSGi bundle 分发的第三方库。

第 5 章，OSGi 服务，第 80 页将事情提升到一个新的层次，我们将开发两个新的 bundle 来发布和消费服务。我们将看到 OSGi 如何为 VM 内的面向服务架构提供一个简单的框架。

第 1 章到第 5 章奠定了基础，使你能够开始开发基于 OSGi 的组件和应用程序。在此基础上，接下来的几章将叠加 Spring Dynamic Modules（也称为 Spring-DM）。Spring-DM 是 OSGi 的扩展，它将 Spring 风格的编程模型带到 OSGi 中，包括依赖注入和服务的声明式发布。

我们将在第 6 章，Spring 和 OSGi，第 110 页开始探索 Spring-DM，了解 Spring-DM 如何实现另一种常见的 OSGi 模式，即 bundle 扩展器模式，为每个 bundle 创建和启动 Spring 应用程序上下文。我们还将看到如何在 Spring 上下文配置中声明式地发布和消费 OSGi 服务。

在第 7 章，创建 Web Bundle，第 129 页中，我们将通过构建 Web 前端并将其部署为 OSGi bundle，终于为示例应用程序“披上外衣”。在本章中，我们将看到如何使用 Spring-DM 的 Web 扩展器将普通的 WAR 文件转换为精简、高效（且模块化）的 WAR bundle，这些 bundle 可以部署到在 OSGi 框架中运行的 Apache Tomcat 或 Jetty。

在第 8 章，扩展 Bundle，第 159 页中，我们将探讨一种称为 fragment 的特殊 bundle，并了解如何使用 fragment 将我们应用程序的外观和感觉提取到其自己的模块中。

到本书的这一点，我们的示例应用程序将完全功能。但这只是开始。在第 9 章，OSGi 在生产环境中，第 172 页中，我们将采取措施，为应用程序从开发过渡到生产环境做好准备。

最后，在第 10 章，配置应用程序，第 186 页中，我们将通过配置分发的各个方面，完成为将应用程序部署到生产环境所做的工作。

## 本书不包含的内容

与本书包含的内容同样重要的是，我应该明确什么不会包含在这本书中。具体来说，我将避免容器主义——即仅在特定 OSGi 框架实现中才可能实现的任何事情。我在许多示例中将使用 Eclipse Equinox，但你应该能够使用 Felix、Knopflerfish 或任何你喜欢的其他 OSGi 实现来跟进。

此外，尽管 Eclipse 通过其插件开发环境（PDE）为 OSGi 开发提供了大量 IDE 便利，但我会确保你在本书中学到的内容可以使用你偏好的任何 IDE 来应用。如果你是 IntelliJ IDEA 或 NetBeans 用户，我不会强迫你切换 IDE 来构建 OSGi 应用程序。

最后，本书的范围将侧重于将 OSGi bundle 组装成 Web 应用程序。我们不会花任何时间深入探讨 OSGi 的原始用途——嵌入式软件，或讨论 OSGi 的其他用途，例如为 Eclipse 构建插件。而且，由于 OSGi 的世界广阔且不断扩大，我们将避免任何会分散我们核心目标的旁支，即使用 OSGi 构建模块化的 Java Web 应用程序。

## 1.5 本书适合谁阅读？

本书适合已经熟悉面向对象编程的程序员和应用程序架构师。他们希望通过将应用程序拆分为几个定义明确的模块，来简化部署和更新、提高可测试性，并促进并行开发。

## 1.6 致谢

大量的思考、沮丧、辛勤工作和深夜都投入到了本书的编写中。虽然除了我自己之外，很少有人为此失眠，但有许多人投入的时间、鼓励和意见对最终结果产生了巨大影响。

首先，我想感谢出版商 Dave Thomas 和 Andy Hunt，为本书项目绿灯。我从一开始就知道，我想要讲述的 OSGi 故事最好以 Pragmatic 风格呈现。我很高兴他们同意了。





我也要感谢 Jackie Carter，她是我在这一过程中一直合作的编辑。她非常擅长提出那些需要被问到的问题，把我脑海中最好的想法引导出来并转化为文字。能再次与她合作是我的荣幸，希望未来有更多机会一起参与项目。

感谢 Frederic Daoud、Venkat Subramaniam、Rod Coffin、Paul Barry、Ryan Breidenbach、Erik Weibust、Derek Lane 和 Paul Nelson 在书稿尚未完成时抽出时间审阅并提供了急需的反馈。

特别感谢 SpringSource 的朋友和联系人。我尤其要感谢 Rod Johnson，感谢他与我进行过的众多精彩的电子邮件和面对面交流，也要感谢 Costin Leau 对我关于 Spring-DM 的众多问题和建议的回复。

向 Semantra 团队致谢：Mike Nash、Ryan Breidenbach、Matt Smith、Ben Rady、Ben Poweski、Greg Vaughn、Tom McGraw、Derek Lane 和 Paul Holser。感谢你们忍受我关于 OSGi 的絮絮叨叨。

最后，但同样重要的是，感谢我美丽的妻子 Raymie，以及我两个可爱的小女儿 Maisy 和 Maddie。感谢你们包容我又一个书籍项目，并一路给予爱与鼓励。

# 第一部分

## OSGi 基础

## 入门

既然我们已经了解了模块化的好处以及 OSGi 如何将模块化带到 Java 中，那么是时候着手使用 OSGi 了。在本章中，我们将初步接触 OSGi，了解构建 OSGi 模块所涉及的一些基础内容。这将为我们在接下来的几章中深入 OSGi 包和服务做好准备。之后，一旦我们熟悉了 OSGi 的基础知识，我们将从第 6 章 _Spring 与 OSGi_（第 110 页）开始深入探讨 Spring-DM。

不过，首先要解决首要问题。让我们先摆弄一下两个最流行的 OSGi 框架 Equinox 和 Felix，看看它们是如何运作的。

## 2.1 了解 OSGi 容器

所有基于 OSGi 的应用程序都在 OSGi 容器中运行（有时也称为 OSGi _框架_）。有几个开源和商业的 OSGi 容器可供选择，包括以下几个：

- Eclipse Equinox
- Apache Felix (formerly ObjectWeb Oscar)
- Knopflerfish
- Concierge

每个容器都有其优缺点，但大部分情况下，你可以自由选择自己最喜欢且许可证符合你需求的容器。Equinox 和 Felix 可能是目前最流行的两个 OSGi 容器，所以让我们先分别试用一下。

1. 有关 OSGi Alliance 认证为符合 Release 4 标准的 OSGi 实现的完整列表，请访问 http://www.osgi.org/Markets/Certified。

## Joe 问道...

### Eclipse 和 Equinox 是同一个东西吗？

值得指出的是，Eclipse IDE 和 Eclipse Equinox 是两个不同的东西。然而，它们之间关系非常密切。

Equinox 是一个 OSGi 框架，适用于部署组合成模块化应用程序的 OSGi 包。

Eclipse IDE 就是这样一个应用程序的典型示例。Eclipse IDE 是一个基于 OSGi 的应用程序，由几百个包组成——或者甚至超过一千个包，具体取决于安装了哪些插件。

你不必使用 Eclipse IDE 才能使用 Equinox。但是，如果你使用 Eclipse IDE，那么你肯定也在使用 Equinox（无论你是否意识到）。

## Eclipse Equinox

如果你使用 Java 编程有一段时间了，那么很有可能你以前用过 Equinox（即使你不知道）。Eclipse IDE 是建立在 Equinox 之上的，利用 OSGi 的模块化特性创建一个以插件概念为中心的开发环境，其中每个插件都定义为一个或多个 OSGi 包。

要开始试用 Equinox，我们先下载 Equinox 运行时。在我写作时，最新的稳定版本是 3.4。选择下载 3.4 版本后，你会看到几个下载选项，包括完整的 Equinox ZIP 文件和一个独立的 Equinox Framework JAR 文件（org.eclipse.osgi_3.4.0.v20080605-1900.jar）。就本节而言，你只需要 JAR 文件，但你也可以下载 ZIP 文件中的完整 Equinox 平台（它将包含我们需要的 JAR）。

2. http://download.eclipse.org/eclipse/equinox/

拿到 JAR 文件后，你可以在命令行中运行以下命令来启动 Equinox 容器：

```
equinox$ java -jar org.eclipse.osgi_3.4.0.v20080605-1900.jar
```

稍作停顿后，你会看到命令行提示符。Equinox 启动了吗？嗯，是的，也不是……

Equinox 确实启动了。但它无事可做，因此立即关闭了。如果我们希望 Equinox 运行一段时间，就需要给它一些事情做。至少，让我们要求 Equinox 显示其控制台，以便我们可以与容器交互：

```
equinox$ java -jar org.eclipse.osgi_3.4.0.v20080605-1900.jar -console
```

```
osgi>
```

啊哈！这次我们看到了 `osgi>` 提示符，表明 Equinox 运行正常，正在等待我们的指令。这里有很多事情可以做，但让我们先向 Equinox 请求一些帮助：

```
osgi> help
```

```
--Eclipse Runtime commands--
diag - Displays unsatisfied constraints for the specified bundle(s).
enableBundle - enable the specified bundle(s)
disableBundle - disable the specified bundle(s)
disabledBundles - List disabled bundles in the system
...
osgi>
```

Equinox 通过列出其理解的所有命令来响应。我们现在不会尝试所有这些命令——事实上，为了简洁，我已缩短了列表。但我们会在本书后面有机会使用其中几个。目前，让我们通过发出一个非常基本的命令来了解 Equinox 的行为：

```
osgi> ss
```

Framework is launched.

| id | State | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |

osgi>

`ss` 命令表示 _简短状态_，可能是你最常使用的 Equinox 命令。它列出 OSGi 容器中安装的所有包。在这种情况下，只安装了一个包（Equinox 运行时本身）。从这个列表中，我们知道 Equinox 运行时包的 ID 为 0，处于 ACTIVE 状态，并描述为 org.eclipse.osgi_3.4.0.v20080605-1900。

## 进入 Eclipse 的 OSGi 后门

正常启动 Eclipse IDE 时，所有 Eclipse 插件（包）都会启动，并向你显示用户界面。但在表面之下，仍有一个 Equinox 容器使这一切成为可能。而且，就像我们正在玩耍的 Equinox 容器一样，你可以以控制台模式启动 Eclipse 的 Equinox 容器并与其交互。

不要从图标启动 Eclipse，而是需要从命令行启动，以便可以指定 -console 参数。在 Windows 机器上，找到 eclipse.exe 可执行文件并使用 -console 参数启动它：
c:\eclipse> eclipse.exe -console

在 Mac OS X 上，找到 Eclipse 可执行文件（安装根目录下可能有一个指向 Eclipse.app/Contents/MacOS/eclipse 的符号链接），并按如下方式执行：
$ eclipse -console

无论哪种情况，Eclipse IDE 应该会启动，并且你应该在命令行中看到 Equinox osgi> 提示符。随意使用 ss 探索容器。但要小心，不要操作任何包（例如卸载或停止它们），除非你确定自己知道自己在做什么。

如前所述，所有 OSGi 包都包含带有特殊标头的 MANIFEST.MF 文件。如果你想知道包的清单中定义了哪些标头，可以使用 headers 命令。headers 命令接受一个参数——你感兴趣的包的 ID。例如，要查看 Equinox 的标头，可以这样发出 headers 命令：

```
osgi> headers 0
Bundle headers:
Bundle-Activator = org.eclipse.osgi.framework.internal.core.SystemBundleActivator
Bundle-Copyright = Copyright (c) 2003, 2004 IBM Corporation and others.
All rights reserved. This program and the accompanying materials are
made available under the terms of the Eclipse Public License v1.0
which accompanies this distribution, and is available at
http://www.eclipse.org/legal/epl-v10.html
Bundle-Description = OSGi System Bundle
```



```
Bundle-DocUrl = http://www.eclipse.org
Bundle-Localization = systembundle
Bundle-ManifestVersion = 2
Bundle-Name = OSGi System Bundle
Bundle-RequiredExecutionEnvironment = J2SE-1.4,OSGi/Minimum-1.1
Bundle-SymbolicName = org.eclipse.osgi; singleton:=true
Bundle-Vendor = Eclipse.org
Bundle-Version = 3.4.0.v20080605-1900
Eclipse-ExtensibleAPI = true
Eclipse-SystemBundle = true
Export-Package = org.eclipse.osgi.event;version="1.0",...
Export-Service = org.osgi.service.packageadmin.PackageAdmin,...
Main-Class = org.eclipse.core.runtime.adaptor.EclipseStarter
Manifest-Version = 1.0
osgi>
```

执行该命令后，您将了解大量关于 Equinox 的信息，包括它是使用 Apache Ant 1.7.0 构建的，IBM Corporation 拥有版权，并且它导出了多个包，包括 OSGi Alliance 包（org.osgi.*），我们可以在创建的 bundle 中导入和使用它们。

在开发和安装我们自己的 bundle 时，您将了解更多关于 Equinox 以及与之交互的命令。但在查看 Apache Felix 之前，让我们先发布另一条命令：

```
osgi> exit
```

```
equinox%
```

Equinox 是一个非常强大的 OSGi 容器（事实上，它是我个人最喜欢使用的容器）。但它是在 Eclipse 公共许可证 (EPL) 下授权的，这可能与其他许可证（例如 GNU 通用公共许可证）不兼容。如果许可证兼容性是一个问题，您可能需要考虑另一个容器，例如 Apache Felix，它是在 Apache 许可证 2.0 下授权的。让我们来了解一下 Felix。

## Felix

首先要做的是下载 Felix。3 就我撰写本文时，Felix 的最新版本是 1.4.1。下载 felix-1.4.1.zip 或 felix-1.4.1.tar.gz，并将其解压到系统上的一个文件夹中。

3. http://felix.apache.org/site/downloads.cgi

接下来，进入 Felix 文件夹，并在命令行中执行以下命令以启动 Felix：

```
felix% java -jar bin/felix.jar
```

```
Welcome to Felix.
===============
```

```
->
```

当我们启动 Equinox 时，会立即看到 `osgi>` 提示符。同样，Felix 会以 `->` 提示我们。从此处，我们可以使用 `help` 命令查看 Felix 命令列表：

```
-> help
bundlelevel <level> <id> ... | <id> - set or get bundle start level.
cd <base-URL>] - change or display base URL.
headers [<id> ...] - display bundle header properties.
help - display impl commands.
install <URL> [<URL> ...] - install bundle(s).
obr help - query bundle repository.
packages [<id> ...] - list exported packages.
ps [-l | -s | -u] - list installed bundles.
refresh [<id> ...] - refresh packages.
resolve [<id> ...] - attempt to resolve the specified bundles.
services [<id> ...] - list registered or used services.
shutdown [-a] [<id> ...] - shutdown framework.
start <id> [<id> <URL> ...] - start bundle(s).
startlevel [<levels>] - get or set framework start level.
stop <id> [<id> ...] - stop bundle(s).
uninstall <id> [<id> ...] - uninstall bundle(s).
update <id> [<URL>] - update bundle.
version - display version of framework.
->
```

您首先会注意到，Felix 的命令集比 Equinox 小得多。不过，不用担心……您会发现 Felix 为大多数基本 OSGi 需求都提供了命令。例如，要查看已安装 bundle 的列表，请使用 `ps` 命令：

```
-> ps
START LEVEL 1
ID|State      Level|Name
[] 0|Active   [] 0|System Bundle (1.4.1)
[] 1|Active   [] 1|Apache Felix Shell Service (1.0.2)
[] 2|Active   [] 1|Apache Felix Shell TUI (1.0.2)
[] 3|Active   [] 1|Apache Felix Bundle Repository (1.2.1)
->
```

如您所见，基础 Felix 设置涉及四个 bundle。大部分情况下，了解这些 bundle 的作用并不重要。但如果您好奇，可以随意使用 headers 命令查看每个 bundle 清单中的头信息。例如，要检查 System Bundle 的头信息，请执行以下操作：

```
-> headers 0

System Bundle (0)
Bundle-Description = This bundle is system specific; it
implements various system services.
Bundle-SymbolicName = org.apache.felix.framework
Export-Package = org.osgi.framework; version="1.4.0" ...
Export-Service = org.osgi.service.packageadmin.PackageAdmin,
                 org.osgi.service.startlevel.StartLevel,
                 org.osgi.service.url.URLHandlers

Bundle-Version = 1.4.1
Bundle-Name = System Bundle
->
```

Bundle-Description 头信息表明该 bundle 实现了各种系统服务。仔细查看 Export-Package 头信息会发现，除其他外，该 bundle 导出了核心 OSGi 包（org.osgi.*）。对其他 bundle 的类似检查显示，bundle 1 是一个简单的 OSGi 命令 shell 服务，bundle 2 是 shell 服务的文本用户界面，bundle 3 提供了 bundle 仓库服务。

如果您愿意，可以随意进一步探索 Felix。完成后，使用 shutdown 命令关闭 Felix：

```
-> shutdown
-> felix%
```

在基础 OSGi 容器中摸索的乐趣是有限的。真正的乐趣始于我们安装和操作自己的 bundle。因此，不再耽搁，让我们创建一个自己的 bundle 来摆弄一下：必不可少的 Hello World bundle。

## 2.2 Hello, OSGi

所有技术书籍都包含 Hello World 示例这一不成文规则，旨在温和地向读者介绍本书的主题。我不愿打破传统，感到有必要遵循这一规则，并分享一个 Hello World 示例——OSGi 风格。

### 创建 Bundle

您会回想起，OSGi bundle 只不过是一个带有 META-INF/MANIFEST.MF 文件中一些特殊条目的 JAR 文件。因此，使用您喜欢的 IDE 或文本编辑器，让我们先为我们的 Hello World bundle 创建一个 MANIFEST.MF 文件：

```
Bundle-ManifestVersion: 2
Bundle-SymbolicName: com.pragprog.HelloWorld
Bundle-Name: HelloWorld
Bundle-Version: 1.0.0
Bundle-Activator: com.pragprog.hello.HelloWorld
Import-Package: org.osgi.framework
```

这些头信息中包含几条重要内容，因此让我们逐一查看：

### Bundle-ManifestVersion

此头信息指定用于读取 bundle 的 OSGi 规范。奇怪的是，默认值 1 表示 OSGi 3 版，而 2 表示 OSGi 4 版及更高版本。令人困惑吗？确实如此！为简单起见，只需记住它应始终为 2。

### Bundle-SymbolicName

此头信息是唯一必需的头信息，用于指定 bundle 的唯一标识符。该值几乎可以是任何内容，但在决定 bundle 的符号名称时，强烈建议您遵循反向域名约定（就像 Java 包名一样），以帮助确保其唯一性。

### Bundle-Name

此头信息为 bundle 指定一个人类可读的名称，比符号名称更易读。您可以随意为 bundle 命名，只要不包含空格即可。

### Bundle-Version

这是 bundle 的版本。我们将在后面详细讨论版本控制。

### Bundle-Activator

这是名为 activator 的特殊 bundle 生命周期类的完全限定类名。该类实现 BundleActivator 接口，其 start() 和 stop() 方法将在 bundle 启动和停止时分别被调用。我们稍后将看到 com.pragprog.hello.HelloWorld 的样子。

### Import-Package

此头信息列出了此 bundle 所需的一个或多个包（包含在其他 bundle 中）。由于我们的 bundle 激活器依赖于 org.osgi.framework 包中的一些项目，而该包定义在另一个 bundle 中，因此我们必须在此处导入它。

仅在清单中添加 Bundle-SymbolicName 头信息，就可以将任何 JAR 文件变成 OSGi bundle。但是，在我们正在创建的这个特定 bundle 中，我们指定了 Bundle-Activator，因此还有更多工作要做。

bundle 激活器是 bundle 中的一个特殊类，它会挂钩到 bundle 生命周期的一部分，并在 bundle 启动和停止时触发。使用 bundle 激活器，我们可以为 bundle 开发启动和停止行为。要成为 bundle 激活器，该类必须实现 org.osgi.framework.BundleActivator 接口，该接口定义了在 bundle 启动和停止时调用的 start() 和 stop() 方法。至于我们的 HelloWorld 激活器，它如下所示：

```
Download Hello/src/main/java/com/pragprog/Hello/HelloWorld.java
package com.pragprog.hello;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;

public class HelloWorld implements BundleActivator {
    public void start(BundleContext ctx) throws Exception {
        System.out.println("Hello World!");
    }

    public void stop(BundleContext ctx) throws Exception {
        System.out.println("Goodbye World!");
    }
}
```

为保持简单（所有优秀 Hello World 示例的原则），start() 方法在 bundle 启动时仅打印 "Hello World!"（如下一页的图 2.1 所示）。同样，stop() 方法在 bundle 停止时打印 "Goodbye World!"。请注意，两个方法都会获得一个 BundleContext，可用于与 OSGi 容器交互。我们稍后将了解如何使用 BundleContext，但本示例中不需要它。





![](img/1e753e1355d8d3dca5fccacb660e00a3_32_0.png)

图 2.1：HelloWorld 激活器在包启动时输出 "Hello World!"，在包停止时输出 "Goodbye World!"。

我们几乎准备好看到包在行动中了。但首先，我们必须创建包 JAR 文件。为此，编译 HelloWorld.java，然后创建一个具有下一页图 2.2 所示结构的 JAR 文件。由于我使用 Maven，可以使用 Maven 的 package 目标创建 JAR 文件：

```
hello1% mvn package
[INFO] Scanning for projects...
[INFO]
[INFO] Building Hello World - OSGi Activator
[INFO]    task-segment: [package]
[INFO] -------------------------------------------
[INFO]
...
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] -------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Tue Mar 03 00:19:56 CST 2009
[INFO] Final Memory: 7M/13M
[INFO] -------------------------------------------
hello1%
```

随本书提供的示例代码可以使用 Maven 2 构建为包 JAR 文件。

4. http://progprog.com/files/cwosg/source_code

## Joe 问道……我必须使用 Maven 吗？

OSGi 本身并没有什么强制要求使用 Maven。不过，我认为 Maven 的编译时依赖管理与 OSGi 的运行时依赖管理之间存在大量协同效应。因此，使用 Maven 构建 OSGi 包项目似乎非常自然。

如果你不是 Maven 专家，也请放心。要跟随本书中的示例进行操作，你不需要知道太多关于 Maven 的内容。我们将只使用以下少数几个 Maven 目标：

- test：编译所有 Java 代码并运行单元测试。
- package：编译并测试 Java 代码，然后将项目类和资源打包为 JAR 或 WAR 文件。
- install：与 package 相同，但还会将 JAR/WAR 安装到本地 Maven 仓库中。

如果你想了解更多关于 Maven 的信息，我建议阅读 Sonatype 的《Maven：权威指南》（Com08）。*

* http://www.sonatype.com/products/maven/documentation/book-defguide

```
/
|-- com
|   |-- pragprog
|   |   |-- hello
|   |   |   |-- HelloWorld.class
|   |-- META-INF
|   |   |-- MANIFEST.MF
```

图 2.2：Hello World 激活器包的结构

## 安装包

创建好 JAR 包后，我们现在准备启动一个 OSGi 容器并尝试使用它。贯穿全书，我将使用 Equinox。我主要出于个人偏好选择了 Equinox。此外，我们稍后将使用 OSGi 片段，而 Felix 目前尚不支持片段。5 即便如此，你也欢迎使用 Felix 或任何你想要的其他 OSGi 容器。

5. 有关 Felix 中片段状态的信息，请参见 Felix 问题跟踪系统中的 FELIX-29。

首先，让我们启动 Equinox。如前所述，你可以以控制台模式启动 Equinox，如下所示：

```
equinox% java -jar org.eclipse.osgi_3.4.0.v20080605-1900.jar -console
```

```
osgi>
```

接下来，从 Equinox 提示符处，我们将安装 Hello World 包：

```
osgi> install file:target/hello-activator-1.0.0.jar
Bundle id is 1
```

```
osgi> ss
```

Framework is launched.

| id | 状态 | 包 |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | INSTALLED | com.pragprog.HelloWorld_1.0.0 |

```
osgi>
```

执行 ss 命令后，我们看到我们的包正处于 INSTALLED 状态，等待启动。那么，就不让它等待了。要启动它，请发出 start 命令：

```
osgi> start 1
Hello World!
```

```
osgi>
```

start 命令以包 ID 作为其参数。请注意，一旦我们启动了包，熟悉的 "Hello World!" 问候语就被打印出来了。不仅如此，我们的小包现在处于 ACTIVE 状态，再次发出 ss 命令即可证明：

```
osgi> ss
```

Framework is launched.

| id | 状态 | 包 |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | ACTIVE | com.pragprog.HelloWorld_1.0.0 |

这很酷。但这只展示了我们包能做的一半。现在让我们停止包并看看会发生什么：

```
osgi> stop 1
Goodbye World!
```

如预期，停止包在屏幕上输出了“Goodbye World！”消息。如果我们再次发出 ss 命令，将看到其状态不再是 ACTIVE：

```
osgi> ss
```

Framework is launched.

| id | 状态 | 包 |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | RESOLVED | com.pragprog.HelloWorld_1.0.0 |

看到包处于 RESOLVED 状态，你是否有点惊讶？也许你期望它回到 INSTALLED 状态。目前，不用太担心包的状态——只需知道包不再处于活动状态即可。我们将在稍后的第 4.3 节“跟踪包生命周期”（第 78 页）中更详细地探讨包生命周期。

我激动不已！我们刚刚构建了第一个 OSGi 包，将其部署到 OSGi 容器中，并看到了它的运行效果。如果你愿意，可以继续摆弄它。随意启动和停止它多少次都可以。但不要过分沉迷……Hello World 示例还有更多有趣的内容等着你。

## 2.3 Hello World 服务包

包可以做很多事情。它可以简单地充当库，为其他包提供类和接口供其使用。或者，如前面的示例所示，包可以包含一个激活器，在包启动和停止时执行某些操作。包还可以做的另一件事是发布服务，供其他包消费。为了说明，让我们将 Hello World 示例拆分为两部分：一个发布提供问候服务的包，以及另一个包含服务消费者并打印这些问候的包。

## 发布 Hello 服务

创建服务的第一步是决定其接口的样子。在 OSGi 中，服务的接口不仅定义了其他组件如何与服务交互，还定义了其他组件如何查找服务。对于我们的 Hello World 服务，我们需要两个方法：一个用于返回问候消息，另一个用于返回告别消息。以下接口应该可以：

```
package com.pragprog.hello.service;

public interface HelloService {
    String getHelloMessage();
    String getGoodbyeMessage();
}
```

现在我们编写服务实现类。为了使事情更有趣，以下服务实现带有国际风格：

```
package com.pragprog.hello.service.impl;

import com.pragprog.hello.service.HelloService;

public class HelloImpl implements HelloService {
    public String getHelloMessage() {
        return "Bonjour!";
    }

    public String getGoodbyeMessage() {
        return "Arrivederci!";
    }
}
```

请注意服务实现的包及其与接口包的不同之处。虽然两者可以位于同一个包中，但将它们分开是一种良好的做法。正如我们很快将看到的，将它们分开将使得可以在导出的接口下发布服务供其他包使用，同时对服务的消费者隐藏其实现。

在 OSGi 中，服务被发布到容器内的服务注册表中，并由其实现的接口标识。因此，我们需要一种方法将 HelloImpl 注册到服务注册表。为此，让我们创建 HelloPublisher：

```
Download hello-service/src/main/java/com/pragprog/hello/service/impl/HelloPublisher.java

package com.pragprog.hello.service.impl;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;
import org.osgi.framework.ServiceRegistration;

import com.pragprog.hello.service.HelloService;

public class HelloPublisher implements BundleActivator {
	private ServiceRegistration registration;

	public void start(BundleContext context) throws Exception {
		registration = context.registerService(HelloService.class.getName(),
						new HelloImpl(), null);
	}

	public void stop(BundleContext context) throws Exception {
		registration.unregister();
	}
}
```

HelloPublisher 是一个包激活器，与我们之前创建的 HelloWorld 激活器类似。不过，这个激活器使用给定的 BundleContext 将 HelloImpl 的一个实例注册为服务。它通过调用 BundleContext 的 registerService() 方法来实现，传递服务接口（作为调用接口的 class.getName() 方法返回的 String）、HelloImpl 的一个实例，以及一组与服务关联的服务属性（就我们的目的而言，可以为 null）。

我们需要创建的最后一件事是包的 META-INF/MANIFEST.MF 文件：

```
Download hello-service/src/main/resources/META-INF/MANIFEST.MF

Bundle-ManifestVersion: 2
Bundle-SymbolicName: com.pragprog.HelloWorldService
Bundle-Name: HelloWorldService
Bundle-Version: 1.0.0
Bundle-Activator: com.pragprog.hello.service.impl.HelloPublisher
Import-Package: org.osgi.framework
Export-Package: com.pragprog.hello.service
```





```
/
├── com
│   └── pragprog
│       └── hello
│           └── service
│               ├── HelloService.class
│               └── impl
│                   ├── HelloPublisher.class
│                   └── HelloImpl.class
└── META-INF
    └── MANIFEST.MF
```

图 2.3: HelloWorld 服务包的结构

此包的清单与我们之前创建的清单没有显著不同，但有一个新标头需要注意。Export-Package 标头将一个或多个包的内容发布给其他包使用。在这里，我们导出了 com.pragprog.hello.service 包，以便我们的服务的消费者可以看到并使用 HelloService 接口。

关于 Export-Package 特别有趣的是它不导出的包。具体来说，我们不导出 com.pragprog.hello.service.impl 包。这是因为服务的实现（还有 HelloPublisher）是最好保密的实现细节。不导出它们，实际上相当于将它们声明为私有或未发布。这可以防止如果另一个包尝试直接使用 HelloImpl 而不是通过其接口而可能发生的不良耦合。

现在我们准备将所有内容编译并打包到 JAR 文件中。在图 2.3 中，我们可以看到捆绑 JAR 的结构。

最后，让我们在 Equinox 中安装它：

```
osgi> install file:target/hello-service-1.0.0.jar
Bundle id is 2
osgi> ss
```

框架已启动。

| id | 状态 | 包 |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | 活动 | com.pragprog.HelloWorld_1.0.0 |
| 2 | 已安装 | com.pragprog.HelloWorldService_1.0.0 |

```
osgi>
```

服务包现已安装，与我们先前部署的第一个 Hello World 包并存。但在启动该包之前，该服务对我们毫无用处：

```
osgi> start 2
```

```
osgi> ss
```

框架已启动。

| id | 状态 | 包 |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | 活动 | com.pragprog.HelloWorld_1.0.0 |
| 2 | 活动 | com.pragprog.HelloWorldService_1.0.0 |

```
osgi>
```

当服务包启动时，Equinox 将调用 HelloPublisher 中的 start() 方法，从而在服务注册表中发布该服务。为了证明服务已发布，我们可以发出 Equinox 的 bundle 命令：

```
osgi> bundle 2
file:target/hello-service-1.0.0-SNAPSHOT.jar [2]
Id=2, Status=ACTIVE
Data Roots:/Users/wallsc/osgi/configuration/org.eclipse.osgi/bundles/2/data
Registered Services
{com.pragprog.hello.service.HelloService}={service.id=21}
No services in use.
Exported packages
com.pragprog.hello.service; version="0.0.0"[exported]
Imported packages
org.osgi.framework; version="1.4.0"<System Bundle [0]>
No fragment bundles
Named Class space
com.pragprog.HelloWorldService; bundle-version="1.0.0"[provided]
No required bundles
```

```
osgi>
```

请注意，我们的服务位于“已注册服务”标题下。同样，请注意 com.pragprog.hello.service 位于“已导出包”标题下。

在继续之前，值得注意的是，尽管 HelloPublisher 大量使用 OSGi API 来发布服务，但 HelloImpl 和 HelloService 完全不依赖 OSGi。

此时，服务已部署，但没有人在使用它。我们最初的 _你好世界_ 包仍在容器中，但其激活器仍在打印硬编码的问候语。让我们通过为其提供一个客户端来让服务包发挥作用。

## 消费服务

与其创建一个新包来消费 hello 服务，不如回头看看我们先前创建的原始 HelloWorld 激活器，并将其修改为使用 HelloWorld 服务：

```
Download HelloConsumer/src/main/java/com/pragprog/HelloWorld.java

package com.pragprog.hello;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;
import org.osgi.framework.ServiceReference;

import com.pragprog.hello.HelloService;

public class HelloWorld implements BundleActivator {

    public void start(BundleContext context) throws Exception {
        HelloService helloService = getHelloService(context);
        System.out.println(helloService.getHelloMessage());
    }

    public void stop(BundleContext context) throws Exception {
        HelloService helloService = getHelloService(context);
        System.out.println(helloService.getGoodbyeMessage());
    }

    private HelloService getHelloService(BundleContext context) {
        ServiceReference ref = context.getServiceReference(HelloService.class
                .getName());

        HelloService helloService = (HelloService) context.getService(ref);
        return helloService;
    }
}
```

这个新的 HelloWorld 激活器比第一个更有趣一些。新的 start() 和 stop() 方法不再打印硬编码的问候语，而是使用从 getHelloService() 返回的 HelloService。getHelloService() 方法只是一个便捷方法，用于在 OSGi 服务注册表中查找服务。它通过使用服务的类

![](img/1e753e1355d8d3dca5fccacb660e00a3_41_0.png)

图 2.4: 新的面向服务的 HelloWorld 激活器依赖于一个服务（部署在单独的包中）来提供其问候语。

乍一看可能不明显，但 getHelloService() 方法相当天真。在 OSGi 中，随着包的安装、更新、启动、停止和卸载，服务可以随时出现和消失。如果服务的包未处于活动状态或未安装，BundleContext 的 getService() 将返回什么？事实证明，如果服务不可用，getHelloService() 将返回 null，而对 getHelloMessage() 和 getGoodbyeMessage() 的调用将以 NullPointerException 的方式精彩地失败。

目前，我们假设服务始终可用。我们将在第 5 章“OSGi 服务”（第 80 页）中探讨更优雅地处理缺失服务的一些策略。

剩下要做的唯一事情是修改清单以反映对 HelloWorld 激活器所做的更改。由于激活器现在使用 HelloService 接口，我们必须将其包添加到 Import-Package 标头中：

```
Download hello-consumer/src/main/resources/META-INF/MANIFEST.MF

Bundle-ManifestVersion: 2
Bundle-SymbolicName: com.pragprog.HelloWorld
Bundle-Name: HelloWorld
Bundle-Version: 1.0.1
Bundle-Activator: com.pragprog.hello.HelloWorld
Import-Package: org.osgi.framework,
 org.osgi.util.tracker,
 com.pragprog.hello.service
```

除了导入服务的接口包之外，我还将 Bundle-Version 提升到了 1.0.1，只是为了表明这是一个与我们已安装的包略有不同的包。

所有部件现在都已就绪。要查看效果，首先编译并将包打包为 JAR，然后将其安装到 Equinox。假设新版本的 JAR 文件位于与之前相同的位置，我们可以发出 update 命令：

```
osgi> update 1
Goodbye World!
Bonjour!
```

当我们要求 Equinox 更新包时，会发生很多事情。它首先停止包——这就是我们看到“再见，世界！”消息的原因。然后它卸载旧包，并从原始位置重新安装新包。最后，它启动包，从而打印问候消息。而且，这一切都无需重启 Equinox！

您是否注意到问候消息现在是“Bonjour!”了？这证明激活器正在使用服务，而不仅仅是打印旧的硬编码“Hello World！”消息。如果您需要进一步证据证明包已更新，请通过发出 ss 命令来检查状态：

```
osgi> ss
Framework is launched.

| id | 状态 | 包 |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | 活动 | com.pragprog.HelloWorld_1.0.1 |
| 2 | 活动 | com.pragprog.HelloWorldService_1.0.0 |
```

```
osgi>
```

需要注意的是，版本号现在是 1.0.1，而之前是 1.0.0。

为了证明激活器确实在使用服务，bundle 命令再次派上用场：

```
osgi> bundle 1
file:../hello/target/hello-activator-1.0.0.jar [1]
Id=1, Status=ACTIVE
 Data Root=/Users/wallsc/osgi/configuration/org.eclipse.osgi/bundles/1/data
No registered services.
Services in use:



```
{com.pragprog.hello.service.HelloService}={service.id=21}
No exported packages
Imported packages
org.osgi.framework; version="1.4.0"<System Bundle [0]>
org.osgi.util.tracker; version="1.3.3"<System Bundle [0]>
com.pragprog.hello.service; version="0.0.0"
<file:../hello-service/target/hello-service-1.0.0.jar [2]>
No fragment bundles
Named class space
com.pragprog.HelloWorld; bundle-version="1.0.1"[provided]
No required bundles
osgi>
```

如果你在 *正在使用的服务：* 标题下查看，你会发现这个 bundle 正在使用由 service bundle 发布的服务。并且，它导入了由 service bundle 导出的 com.pragprog.hello.service 包。

我们已经看到了 hello 消息。现在让我们通过停止 bundle 并看到 goodbye 消息来完整这个故事：

```
osgi> stop 1
Arrivederci!
osgi> ss
```

框架已启动。

| ID | 状态 | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.0.v20080605-1900 |
| 1 | RESOLVED | com.pragprog.HelloWorld_1.0.1 |
| 2 | ACTIVE | com.pragprog.HelloWorldService_1.0.0 |

至此，我们结束了在 OSGi 中的第一次冒险。虽然我们保持了简单，但已经涵盖了大量内容。我们已经了解了两个不同的 OSGi 容器（Equinox 和 Felix）。我们还在 OSGi 容器中部署了一个简单的 *你好世界* bundle 并看到它在运行。并且，我们将 *你好世界* 示例扩展为跨越两个 bundle，一个消费由另一个发布的服务。所有这些都将作为未来更多 OSGi 冒险的基础。

## 老兄，我的 JAR 在哪里？

构建 Hello World bundle 虽然很有趣，但那些过于简单的示例并不适合充分展示 OSGi 的强大功能。如果我们想真正了解构建基于 OSGi 的现实世界应用程序是什么感觉，那么我们需要处理一个更现实的示例。

我们可以构建第 N 个宠物商店应用程序，或者另一个 MySpace 仿制品，最终除了另一项学术练习的残余之外，没有任何成果可展示。如果在学习 OSGi 的过程中，我们能开发出真正有用的东西，那该多好？

为此，本书其余部分的主要示例将是一个以 Java 开发者为目标用户群的搜索引擎。我们将称其为老兄，我的 JAR 在哪里？在本短章中，我们将勾勒应用程序的基本设计，并开始思考如何使用 OSGi 来实现该计划。

## 3.1 搜索 JAR 文件

你有多少次花费好几分钟精心打造下一个伟大的软件作品，却在将工作提交给编译器时面对神秘的 ClassNotFoundException。

你是一名熟练的 Java 程序员。你知道该怎么做，对吧？这里需要的解决方案仅仅是将某个 JAR 文件添加到类路径中。但是哪一个呢？有这么多 Java 类分散在如此多的 Java 库中，你如何确定应该添加哪个 JAR 文件？即使你认为你知道需要哪个 JAR 文件，你又去哪里获取它？

老兄，我的 JAR 在哪里？正是为此而生。它是一个面向 Java 库的搜索引擎。给定一个类、接口、枚举或注解名称，它将在 Maven 仓库中搜索所有匹配的 JAR 文件。然后，它将通过提供要添加到项目 pom.xml 文件中的适当 `<dependency>` 和仓库信息，帮助你在 Maven 2 构建中包含该 JAR。

此外，如果你是 OSGi 开发者，老兄，我的 JAR 在哪里？将索引 JAR 的 META-INF/MANIFEST.MF 文件中包含的信息，以便你可以找到最合适的 OSGi bundle 来满足你的需求。

## 3.2 设计应用程序组件

首先，让我们思考一下应用程序需要的功能。在最基本的层面上，我们将需要以下内容：

- 一个可以在一个或多个 Maven 仓库中爬行并查找要添加到索引的 JAR 文件的组件
- 一种索引 JAR 文件元信息的方法，以便以后可以找到它
- 一个或多个表示 JAR 文件的领域对象，用于保存元信息
- 一种查询匹配特定条件的 JAR 文件的方法
- 一个 Web 前端，以便广大 Java 开发者可以使用该应用程序查找他们的库

让我们详细阐述每一项，从仓库爬虫开始。

### Maven 仓库爬虫

如果你每次去最喜欢的书店时都发现书架空空如也，那它可能很快就不会是你最喜欢的书店了。同样，一个在搜索结果中没有任何信息可呈现的搜索引擎也不是一个好的搜索引擎。因此，我们需要一种方法来填充应用程序的索引。为此，我们需要开发一个爬虫，在一个或多个 Maven 仓库中爬行以查找 JAR 文件。

当爬虫找到一个 JAR 文件时，它将收集该 JAR 文件的元信息（例如其 Maven 组、工件和版本，以及它包含的类的名称）。它将把元信息发送到索引服务（稍后详述）以添加到索引中，然后继续查找更多 JAR 文件。

### JAR 文件领域

JAR 文件可能非常大，因此 _老兄，我的 JAR 在哪里？_ 在索引之后保留 JAR 文件既不可取也没必要。相反，我们只需要收集每个 JAR 的一组基本信息，以便以后进行搜索。

关于 JAR 可能有趣的一些信息如下：

- 找到 JAR 的 Maven 仓库的 URL。
- JAR 的 Maven 组 ID、工件 ID 和版本。
- JAR 内容的列表（例如，JAR 中包含的 .class 文件列表）。
- 了解 JAR 是否是一个合适的 OSGi bundle 可能很有用（也就是说，其 META-INF/MANIFEST.MF 是否有 Bundle-SymbolicName 标头？）。

这些信息可以收集到一个简单的领域对象中。

### 索引服务

一旦爬虫收集了 JAR 文件的元信息，它就需要将其移交给某个服务进行索引。后来，当用户搜索 JAR 文件时，我们还需要一种方法来搜索该索引并生成结果集。

为了索引和搜索，我们将创建一个索引服务。它将提供两个功能：

- 给定 JAR 文件元信息，它将把信息添加到索引中。
- 给定搜索字符串，它将生成与搜索条件匹配的 JAR 文件元信息集合。

在底层，索引服务使用 Compass（基于 Lucene 的对象映射抽象）来填充和搜索索引。

### Web 应用程序

最后，我们需要一种方法让用户告诉老兄，我的 JAR 在哪里？他们在寻找什么，并让应用程序响应一组匹配的 JAR 文件。

为了构建应用程序前端，我们将使用 Spring MVC，这是一个基于 Spring Framework 的简单且功能强大的 Web 框架。Web 应用程序中的控制器将与索引服务交互，以搜索与用户条件匹配的 JAR。

## 3.3 为 OSGi 打包应用程序组件

如果这是一个典型的应用程序，我们可能会为每个组件在整体应用程序结构中分配自己的包，并称其为模块化。如果我们心境特别开明，我们甚至可能将每个组件打包成自己的 JAR 文件，最终封装在 Web 应用程序的 WAR 文件中。

但这不是一个典型的应用程序。为了从易于部署、版本控制、并行开发、可测试性以及模块化的其他优势中受益，我们将把这个应用程序构建为一组 OSGi bundle。¹

更具体地说，我们将定义以下 bundle，如下页图 3.1 所示：

- 领域 bundle：这个相当简单的 bundle 将包含定义 JAR 文件的领域类。这个 bundle 将简单地导出单个领域包，供所有其他 bundle 使用。它不会消耗或发布任何服务。我们将在第 4 章（使用 bundle，第 59 页）开始处理这个 bundle。
- 爬虫 bundle：这个 bundle 将包含仓库爬行爬虫组件。它不会导出任何包，也不会发布任何服务。爬虫几乎自主工作，仅从领域 bundle 导入领域包，并调用索引服务将 JAR 文件数据添加到索引中。我们将在第 5 章（OSGi 服务，第 80 页）对爬虫组件进行首次打包，然后在第 6 章（Spring 和 OSGi，第 110 页）再次回顾它，届时我们将研究 Spring-DM 以及如何将依赖注入与 OSGi 服务结合使用。

1. 再说……这是一本 OSGi 书，对吧？我们为什么要用其他方式呢？





![](img/1e753e1355d8d3dca5fccacb660e00a3_48_0.png)

图 3.1: “Dude, Where's My JAR?”应用程序的组件将被构建并部署为 OSGi 包。

- 索引包：此包是“Dude, Where's My JAR?”的核心，包含索引服务，该服务既对 JAR 文件元素进行索引，也代表用户搜索索引。它将导入域包并发布索引服务。我们将在第 5 章“OSGi 服务”，第 80 页开始构建索引包，然后在第 6 章“Spring 与 OSGi”，第 110 页再次回顾它，以了解 Spring-DM 如何简化 OSGi 服务的发布。

- Web 包：此包是我们将创建的所有包中最不寻常的一个。这是因为它与传统 WAR 文件的相似度，比与 OSGi 包的相似度更高。但我们将在第 7 章“创建 Web 包”，第 129 页了解如何将 WAR 文件部署为 OSGi 包。

在此过程中，我们还将了解如何使用片段扩展包（在第 8 章“扩展包”，第 159 页中），如何测试包（在第 4 章“使用包”，第 59 页中），以及如何执行其他 OSGi 技术，例如版本控制和热部署。

但在过于兴奋之前，我们需要对本书中将要构建的项目结构进行一些设置。

## 了解 Pax 工具

Pax Construct 只是 Pax 伞形项目下众多工具中的一个。Pax 项目* 包含十几个子项目，为 OSGi 开发提供工具和实用包。

在本章中，你将了解 Pax Construct，这是一个用于 OSGi 的开发工具包。在本书结束之前，你将看到一些其他 Pax 项目，包括以下内容：

- Pax Exam：用于在 OSGi 框架内测试包的 JUnit 扩展
- Pax Logging：OSGi 日志服务的实现
- Pax Runner：用于启动带有预定义包集的 OSGi 框架的实用程序
- Pax ConfMan：OSGi 配置管理服务的实现

* http://wiki.ops4j.org/display/ops4j/Pax

## 3.4 设置项目

由于我们要构建四个独立的包，似乎合乎逻辑的是，我们可能需要创建四个不同的项目目录，每个目录都有自己的构建说明。此外，为了能够一起构建整个包集，我们可能希望将这些项目全部组织在一个父项目下。

设置这样的项目结构是一项相当简单的工作，涉及创建一个项目目录和四个子目录（每个单独包项目一个）。然后，在每个目录中，我们需要确定源代码的位置、构建输出的位置，以及与项目相关的其他资源的位置。而且，我们需要为父项目和每个包子项目创建构建说明，可以使用 Ant 或 Maven。

创建项目目录和编写构建说明并不太复杂。但这也非常乏味且容易出错——听起来像是一项大量的工作。我有个更好的主意……

## 乔问……

## 我必须使用 Pax Construct 吗？

你其实不需要多少工具来构建 OSGi 包。事实上，你真正需要的只是一个文本编辑器、一个 Java 编译器和 Java jar 实用程序。但如果你想省去一些麻烦，应该考虑利用一些面向 OSGi 的工具。

我喜欢使用 Pax Construct，因为它简化了构建 OSGi 包的许多工作，并且它利用了 Maven，正如我之前所述，Maven 与 OSGi 有很多协同效应。我也非常喜欢 Pax Construct 的脚本化类 Rails 开发模型。最后，我决定使用 Pax Construct 并不排除使用 Eclipse PDE 或大多数其他 OSGi 开发工具的可能性。

如果 Pax Construct 不符合你的风格，请随意找到一个更适合你的 OSGi 工具。

让我向你介绍 Pax Construct，这是 OSGi 开发人员可以拥有的最实用的工具之一。Pax Construct 是一组由 Maven 插件支持的脚本，用于自动化 OSGi 项目的创建、构建和执行。在许多方面，Pax Construct 提供的脚本与开发 Ruby on Rails（或 Grails）应用程序时使用的脚本相似。它不仅为你设置项目，还帮助你管理包的清单并处理第三方依赖项，甚至将你的包部署到 OSGi 框架中。

## 安装 Pax Construct

要开始使用 Pax Construct，你需要下载脚本并将其安装在系统路径中。就我撰写本文时，Pax Construct 的当前版本是 1.4。

下载分发文件后，将其解压到系统上的一个文件夹中。然后，将解压文件夹的 bin 目录添加到系统路径中。

2. http://wiki.ops4j.org/display/ops4j/Pax+Construct
3. http://repo1.maven.org/maven2/org/ops4j/pax/construct/scripts/1.4/scripts-1.4.zip

| 脚本 | 功能 |
| :--- | :--- |
| pax-add-repository | 将 Maven 仓库添加到项目的仓库列表中。 |
| pax-clone | 克隆现有的 Pax Construct 项目，以便在其他地方重新创建。 |
| pax-create-bundle | 在 OSGi 项目或模块中创建新的包项目。 |
| pax-create-module | 在另一个模块或 OSGi 项目中创建新模块。模块是用于将相关包分组在一起的组织实体。 |
| pax-create-project | 创建新的父级 OSGi 项目。这是你将使用的第一个 Pax Construct 脚本。在它创建的项目中，你将使用其他脚本来创建新的包子项目。 |
| pax-embed-jar | 将第三方 JAR 文件嵌入包中，确保它被添加到包的类路径中。 |
| pax-import-bundle | 添加 Import-Package 指令，以确保包导入依赖包。 |
| pax-move-bundle | 将包项目移动到新目录，根据需要更新 Maven POM。 |
| pax-provision | 启动 OSGi 框架（默认为 Felix），安装项目的所有包和依赖项，并启动包。 |
| pax-remove-bundle | 从 OSGi 项目中删除包。 |
| pax-update | 检查并安装 Pax Construct 的新版本。 |
| pax-wrap-jar | 在 OSGi 项目或模块中创建包项目，将第三方 JAR 文件封装为 OSGi 包。 |

图 3.2: Pax Construct 提供多个脚本来自动化 OSGi 项目的开发。

现在你可以开始使用 Pax Construct 了。Pax Construct 提供的所有脚本均在图 3.2 中描述。

由于我们尚未设置项目，因此首先需要的脚本是 pax-create-project。我们将使用它来为“Dude, Where's My JAR?”项目奠定基础。

## 更新 Pax Construct

在我仍在编写本书时，Pax Construct 1.4 已发布，修复了与部署 Web 包相关的一个重大错误（我们将在后面第 7 章“创建 Web 包”，第 129 页中详细讨论）。为了利用此错误修复，我需要将 Pax Construct 从 1.3 版本更新到 1.4 版本。

没问题。pax-update 脚本正是为此而设。它会检查 Pax Construct 的新版本，并自动更新当前项目使用的版本。要使用它，只需在启用了 Pax Construct 的项目的命令行中键入 pax-update 即可。

## 创建顶级项目

使用 Pax Construct 创建新项目的最简单方法是在命令行中运行 pax-create-project 脚本：

```
projects% pax-create-project

pax-create-project -g groupId -a artifactId [-v version] [-o] [-- mvnOpts ...]
groupId (examples) ? com.dudewheresmyjar
artifactId (myProject) ? dwmj
version (1.0.0-SNAPSHOT) ? 1.0.0-SNAPSHOT

[INFO] Scanning for projects...
[INFO] Scanning for projects...
-------------------------------------------------------------
[INFO] Building Maven Default Project
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:create-project]
[INFO]    (aggregator-style)
-------------------------------------------------------------
[INFO] Setting property: classpath.resource.loader.class => 'org.codehaus.plexus.velocity.ContextClassLoaderResourceLoader'.
[INFO] Setting property: velocimacro.messages.on => 'false'.
[INFO] Setting property: resource.loader => 'classpath'.
[INFO] Setting property: resource.manager.logwhenfound => 'false'.
...
[INFO] Archetype created in dir: /Users/wallsc/Projects/projects/dwmj
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Thu Mar 05 23:57:34 CST 2009
[INFO] Final Memory: 10M/19M
[INFO] ------------------------------------------------------------------------
projects%
```



dwmj/
|-- pom.xml
|-- poms
|   |-- pom.xml
|   |-- compiled
|   |   |-- pom.xml
|   |-- wrappers
|   |   |-- pom.xml
|-- provision
    |-- pom.xml

图 3.3：pax-create-project 脚本使用基本项目结构和 Maven 2 POM 文件启动 OSGi 项目开发。

实际上，pax-create-project 使用 Maven 2 原型来创建项目结构。因此，当你不带任何参数运行 pax-create-project 时，它会提示你输入要应用于所创建项目的 Maven group ID、artifact ID 和版本号。如果你不想回答任何问题，也可以在命令行上提供这些详细信息：

```
projects% pax-create-project -g com.dudewheresmyjar -a dwmj -v 1.0.0-SNAPSHOT
```

pax-create-project 完成后，你会在 dwmj 目录中找到 Dude, Where’s My JAR? 的顶级项目。在此目录中，你会找到图 3.3 所示的目录结构。

如你所见，项目中有多个 Maven 2 pom.xml 文件。目前最重要的是顶级（就在 dwmj 目录内）的那个，它用于构建整个项目。poms 目录下的 pom.xml 文件将作为我们稍后创建的 bundle 子项目的父 POM。

至于 provision 目录中的 pom.xml 文件，Pax Construct 将使用它来决定在使用 pax-provision 脚本启动 OSGi 框架时安装哪些 bundles。由于我们才刚刚开始，里面目前内容不多。但如果你想试试，请随时立即启动 pax-provision。

```
projects% cd dwmj
dwmj% pax-provision
[INFO] Scanning for projects...
[INFO] Reactor build order:
[INFO] com.dudewheresmyjar.dwmj (OSGi project)
[INFO] dwmj - plugin configuration
[INFO] dwmj - wrapper instructions
[INFO] dwmj - bundle instructions
[INFO] dwmj - imported bundles
[INFO] --------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:provision]
(aggregator-style)
[INFO] --------------------------------------------------------------
[INFO] [pax:provision]
[INFO]
[INFO] No bundles found!
[INFO]
[INFO] Installing /Users/wallsc/Projects/projects/dwmj/runner/deploy-pom.xml to
/Users/wallsc/m2/repository/com/dudewheresmyjar/dwmj/build/deployment/
1.0.0-SNAPSHOT/deployment-1.0.0-SNAPSHOT.pom
[INFO] artifact org.ops4j.pax.runner:pax-runner: checking for updates from central
```

![](img/1e753e1355d8d3dca5fccacb660e00a3_54_0.png)

Pax Runner (0.14.1) 来自 OPS4J - http://www.ops4j.org

```
-> Using config [classpath:META-INF/runner.properties]
-> Provision from [[/Users/wallsc/Projects/projects/dwmj/runner/deploy-pom.xml]]
-> Provision from [scan-pom:file:/Users/wallsc/Projects/projects/dwmj/runner/
deploy-pom.xml]
-> Using property [org.osgi.service.http.port=8080]
-> Using property [org.opsgi.service.http.port.secure=8443]
-> Using default executor
-> Downloading bundles...
-> Felix 1.2.2 : 56815 bytes @ [ 641Kb ]
-> org.osgi.compendium (4.1.0) : 514214 bytes @ [ 331Kb ]
-> org.apache.felix.shell (1.0.2) : 51390 bytes @ [ 1167Kb ]
-> org.apache.felix.shell.tui.plugin (1.0.2) : 12237 bytes @ [ 108Kb ]
-> Execution environment [J2SE-1.5]
-> Starting platform [Felix 1.2.2]. Runner has successfully finished his job!
Welcome to Felix.
--------------------------------------------------------------
```

如你所见，pax-provision 启动了 Felix。需要注意的关键是显示“未找到任何 bundles！”的那一行。这是因为我们尚未在项目中创建任何 bundles。我们很快就会讲到这一点。但首先，我想你可能有兴趣了解可以自定义项目的几种方法。（请务必发出 shutdown 命令以退出 Felix。）

## 自定义项目

项目的所有行为都包含在顶级 pom.xml 文件中。如果你在文本编辑器中打开该文件，会发现几个可以自定义项目的位置。

这是一个标准的 Maven 2 POM 文件，因此你可以向此文件添加几乎任何你会添加到其他 pom.xml 文件中的内容。我不会花时间讲解基本的 Maven 配置，但我确实想对项目做一些简单的调整，使其按我希望的方式工作。

在开发 Dude, Where’s My JAR? 的代码时，我们可能会使用 Java 5 语言结构，例如注解和泛型。但是，默认情况下，Maven 只编译 Java 1.4 级别的源代码。因此，为了让 Maven 支持 Java 5，我们将在 pom.xml 的 <build>/<plugins> 部分添加以下配置：

```
Download dwm/pom.xml

<plugin>
  <artifactId>maven-compiler-plugin</artifactId>
  <configuration>
    <source>1.5</source>
    <target>1.5</target>
  </configuration>
</plugin>
```

这告诉 Maven 编译包含 Java 5 结构的代码，并针对 Java 5 虚拟机进行编译。

你可能想做的另一更改是在运行 pax-provision 时使用不同的 OSGi 框架。如我们之前所见，pax-provision 默认使用 Felix。但你可以通过调整 --platform 参数将其更改为使用其他实现，例如 Equinox：

```
Download dwm/pom.xml

<plugin>
  <groupId>org.ops4j</groupId>
  <artifactId>maven-pax-plugin</artifactId>
  <version>1.4</version>
  <configuration>
  <provision>
  <param>--platform=equinox</param>
  <param>--profiles=minimal</param>
  </provision>
  </configuration>
  </plugin>
```

--platform 参数告诉 Pax 使用哪个 OSGi 框架。如果你宁愿使用 Knopflerfish，请随时将其设置为 knopflerfish（或简称 kf）。

最后，如果你和我一样是 Eclipse 用户，你会想要取消注释 pom.xml 末尾附近写着“取消注释以自动生成 IDE 文件”的行，保留以下 Maven 声明不被注释：

```
<execution>
<id>ide-support</id>
<goals>
<goal>eclipse</goal>
</goals>
</execution>
```

这些行指示 Pax Construct 自动生成 Eclipse 项目文件，以便你可以轻松地将 bundle 项目导入 Eclipse。除了确保所有必要的依赖项都在 Eclipse 项目类路径中之外，Pax Construct 还会确保项目具有 Eclipse 的插件开发环境（PDE）性质——因此包可见性将仅限于项目清单中导入的包。

本书其余部分的舞台现已搭好。我们已确定一个使用 OSGi 开发的示例应用程序。并且我们花点时间按功能边界将其分解为将作为 OSGi bundles 开发的片段。

为即将到来的内容做准备，我们还为 Dude, Where's My JAR? 应用程序创建了顶级项目结构。我们本可以手动设置项目，但相反，我们使用了 Pax Construct 项目提供的脚本生成了它，Pax Construct 是一个用于开发 OSGi 应用程序的开源工具包。随着我们继续完善构成应用程序的 bundles，我们将更多地使用 Pax Construct。

事实上，我们现在准备好创建应用程序的第一个 bundle 了。在下一章中，我们将创建一个简单的库 bundle，它包含应用程序的领域对象。在这样做的过程中，我们将学习一些 Pax Construct 的新技巧，并弄清楚如何处理尚未完全 OSGi 就绪的第三方库。

## 使用 Bundles

OSGi 关注模块化。而 OSGi 中的模块化单元是 bundle。如我们之前讨论过的，OSGi bundles 无非是带有清单中一些额外信息的老式 JAR 文件。

我们已经创建了几个简单的 bundles。但现在我们准备提升一个档次，开发一些更现实的 bundles，它们将共同构成 Dude, Where's My JAR? 应用程序。

在本章中，我们将为应用程序创建第一个 bundle。它将是一个简单的 bundle，仅导出一个包，并且不发布或消费任何服务。尽管它很简单，但我们将面临几个有趣的问题，包括如何处理对尚未完全 OSGi 就绪的第三方 JAR 文件的依赖。

## 4.1 创建领域 Bundle

在上一章中，我们使用 Pax Construct 的 pax-create-project 脚本为我们的应用程序创建了顶级项目。现在我们将使用 pax-create-bundle 脚本生成一个 bundle 子项目来承载应用程序中的领域对象。从 dwmj 项目目录中，执行 pax-create-bundle。1

1. 为提高可读性，我使用了一个 Unix shell 技巧，通过以反斜杠 (\) 结尾来换行长行。后续行上的问号 (?) 表示这些行是上一行的延续。如果你在 Windows 上（或者如果你只是想这样做），可以将命令及其参数输入在单行中。如果你选择使用此技巧，必须输入反斜杠，但 Unix shell 会提供问号。





dwmj% pax-create-bundle -p dwmj.domain -n domain \
> -g com.dudewheresmyjar -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar:dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:create-bundle]
[INFO] (aggregator-style)
[INFO]
[INFO] -----------------------------------------
[INFO] Archetype created in dir: /Users/wallsc/Projects/projects/dwmj/domain
[INFO] -----------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] -----------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 06 00:04:11 CST 2009
[INFO] Final Memory: 10M/19M
[INFO] -----------------------------------------
dwmj%

这里，我使用 `-p` 参数指定了 bundle 的根包，使用 `-n` 参数指定了 bundle 的名称，使用 `-g` 参数指定了 bundle 的 Maven 组 ID，并使用 `-v` 参数指定了版本号。可选地，我本可以不在命令行中提供这些信息，但脚本会提示我输入 bundle 的详细信息。

无论如何，一旦 `pax-create-bundle` 完成，你就会在 `dwmj` 下的 `domain` 目录中找到 domain bundle 项目。如果你在 `domain` 目录中查看，会发现几个有趣的项目，包括以下内容：

- 一个 pom.xml 文件：它包含构建 bundle 项目的 Maven 构建说明。请注意，此构建将顶级 `dwmj` 项目作为其父项目。此外，如果你查看顶级项目的 `pom.xml` 文件，你会发现 `domain` 项目已被添加为子项目。
- 一个 osgi.bnd 文件：Pax Construct 在幕后依赖一个名为 BND² 的工具，为 bundle 项目自动生成清单。osgi.bnd 文件包含一组指令，用于指导 BND 在生成清单时的操作。通过允许 Pax Construct 生成清单（使用 BND），我们摆脱了自己维护清单文件的负担。对于 domain bundle，此文件开始时为空。
- 一个包含一些 Java 类文件的 src 目录结构：当 Pax Construct 创建新的 bundle 项目时，它会在那里放置一些示例代码作为占位符。ExampleService.java 定义了一个接口，用于公开 ExampleServiceImpl.java 中定义的 OSGi 服务。ExampleActivator.java 包含一个 OSGi 激活器，用于将服务注册到 OSGi 服务注册表中。

随意查看生成的 domain 项目目录。你可能会有兴趣仔细查看 Java 源代码，以了解 OSGi 服务的另一个示例，以及 bundle 激活器如何将其注册到服务注册表中。

示例服务和激活器 Java 文件非常适合教育目的。然而，它们在我们的 domain bundle 中没有任何用途，所以当你查看完毕后，请放心删除它们。取而代之，我们需要创建一个表示索引中 JAR 文件的 domain 类。

### 定义 Domain 类

如你从上一章中回忆的那样，该应用程序的主要功能是为 JAR 文件提供搜索引擎。在内部，JAR 文件将由一个名为 JarFile 的 domain 类表示：

```
Download dwmj/domain/src/main/java/dwmj/domain/JarFile.java
```

```
package dwmj.domain;

public class JarFile {
  private String repository;
  private String groupId;
  private String artifactId;
  private String version;
  private boolean snapshot;
  private String rawUrl;
  private boolean hasSource;
  private boolean hasJavadoc;
  private String bundleSymbolicName;

  private Set<String> packages;

  public String getPackageNames() {
    if (packages == null) return "";

    String packageNames = "";
    for (String p : packages) {
      packageNames += (p + " ");
    }

    return packageNames;
  }

  private Set<String> classes;

  public String getClassNames() {
    if (classes == null) return "";

    String classNames = "";
    for (String c : classes) {
      classNames += (c + " ");
    }
    return classNames;
  }
}

// NOTE: property setter/getter methods left out
// for brevity's sake
```

如你所见，JarFile 会携带关于其索引的工件的几条有用信息。由于该应用程序将使用 Maven 仓库作为 JAR 文件的来源，JarFile 类保存了可用于在 Maven 仓库中查找 JAR 文件的信息：仓库、组 ID、工件 ID 和版本。此外，JarFile 有两个布尔属性，分别指示 JAR 文件是否为快照版本，以及是否为 OSGi bundle（即，其清单中是否包含 Bundle-SymbolicName 标头）。

目前，JarFile 是一个用于保存 JAR 文件元数据的足够类。但最终，我们希望将 JarFile 中保存的信息写入可供搜索的索引。在下一章中，我们将构建索引服务，它使用名为 Compass 的开源搜索框架来执行索引和搜索。与此同时，我们可以先为类添加注解，以便 Compass 在索引 JarFile 时使用。

```
Download dwmj/domain/src/main/java/dwmj/domain/JarFile.java
```

```
@Searchable(alias = "jar")
public class JarFile {
    @SearchableProperty(store = Store.YES, index = Index.UN_TOKENIZED)
    private String repository;

    @SearchableProperty(store = Store.YES, index = Index.UN_TOKENIZED)
    private String groupId;

    @SearchableProperty(store = Store.YES, index = Index.UN_TOKENIZED)
    private String artifactId;

    @SearchableProperty(store = Store.YES, index = Index.UN_TOKENIZED)
    private String version;

    @SearchableProperty(store = Store.YES, index = Index.UN_TOKENIZED)
    private boolean snapshot;

    @SearchableProperty(store = Store.YES, index = Index.UN_TOKENIZED)
    private String rawUrl;

    @SearchableProperty(store = Store.YES, index = Index.UN_TOKENIZED)
    private boolean hasSource;

    @SearchableProperty(store = Store.YES, index = Index.UN_TOKENIZED)
    private boolean hasJavadoc;

    @SearchableProperty(store = Store.YES, index = Index.UN_TOKENIZED)
    private String bundleSymbolicName;

    private Set<String> packages;

    @SearchableProperty(store = Store.YES, index = Index.TOKENIZED)
    public String getPackageNames() {
        if(packages == null) return "";

        String packageNames = "";
        for (String p : packages) {
            packageNames += (p + " ");
        }
        return packageNames;
    }

    private Set<String> classes;

    @SearchableProperty(store = Store.YES, index = Index.TOKENIZED)
    public String getClassNames() {
        if(classes == null) return "";

        String classNames = "";
        for (String c : classes) {
            classNames += (c + " ");
        }
        return classNames;
    }

    // NOTE: property setter/getter methods left out
    // for brevity's sake

    @SearchableId
    public String getRawUrl() {
        return rawUrl;
    }
}
```

我使用 @Searchable 注解来指示我希望 JarFile 可搜索（因此会被 Compass 索引）。我还使用 @SearchableProperty 注解了 JarFile 的成员变量，以告知 Compass 这些值可搜索。最后，我使用 @SearchableId 注解了 getRawUrl() 方法，以指示该方法返回的值应用作 JarFile 的唯一标识符（可以将其视为主键）。

由于 Compass 超出了本书的范围，我不会进一步详细讨论这些注解。在下一章开发索引服务时，我们会做一些更多的 Compass 工作，但如果你想了解更多关于 Compass 的信息，可以访问项目主页。3

3. http://www.compass-project.org/

JarFile 类是我们在 domain bundle 中需要的唯一类。由于我们已经编写了此 bundle 所需的所有代码，我们现在可以将其构建为可部署的 bundle JAR 文件。

### 构建 Domain bundle

Pax Construct 创建的项目基于 Maven。因此，我们可以使用普通的 Maven 生命周期目标来构建 domain bundle。更具体地说，让我们使用 Maven 的 install 目标来构建 bundle 并将其部署到本地 Maven 仓库中：

```
domain% mvn install
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.domain [dwmj.domain]
[INFO]    task-segment: [install]
[INFO] ------------------------------------------------------------------------
[INFO] [resources:resources]
[INFO] Using default encoding to copy filtered resources.
[INFO] [process-classes]
[INFO] Compiling 1 source file to
/Users/walls/Projects/projects/dwmj/domain/target/classes
[INFO] [recovering meta-data]
[INFO] ------------------------------------------------------------------------
[ERROR] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Compilation failure
/Users/walls/Projects/projects/dwmj/domain/src/main/java/dwmj/domain/JarFile.java:
[7,31] package org.compass.annotations does not exist
...
[INFO] ------------------------------------------------------------------------
[INFO] For more information, run Maven with the -e switch
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 06 00:06:51 CST 2009
[INFO] Final Memory: 12M/23M
[INFO] ------------------------------------------------------------------------
domain%
```

哎呀！看来我们已经遇到了一些麻烦。Maven 似乎在编译 JarFile.java 时遇到困难，因为它找不到 Compass



annotations。这是因为我们还没有将 Compass 添加为项目的依赖。让我们通过在 pom.xml 中添加 Compass 作为依赖来修复这个问题。在编辑器中打开 domain bundle 项目的 pom.xml，并将以下 `<dependency>` 添加到 `<dependencies>` 块中：

```
<dependency>
<groupId>org.compass-project</groupId>
<artifactId>compass</artifactId>
<version>2.1.1</version>
</dependency>
```

你可能在想我是怎么知道 group ID 和 artifact ID 应该是什么的。嗯，要是有某种搜索引擎能帮我们找到这些东西就好了。但既然还没有人开发出这样的工具，我是通过阅读 Compass 网站来弄清楚的。

与此同时，我还碰巧得知 Compass 不在中央 Maven 仓库中——Compass 有自己的仓库。按照典型的 Maven 做法，我们可以将以下 `<repository>` 条目添加到 pom.xml 文件中：

```
<repository>
<id>compass-project.org</id>
<name>Compass</name>
<url>http://repo.compass-project.org/url>
</repository>
```

或者，由于我们使用的是 Pax Construct，可以使用 pax-add-repository 脚本：

```
dwmj% pax-add-repository -i compass -u http://repo.compass-project.org
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:add-repository]
[INFO] (aggregator-style)
[INFO]
[INFO] [pax:add-repository]
[INFO] Adding repository http://repo.compass-project.org to
com.dudewheresmyjar.dwmj:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 06 00:08:57 CST 2009
[INFO] Final Memory: 9M/18M
[INFO]
-------------------------------------------------
dwmj%
```

在 Maven 中将 Compass 添加为依赖后，我们准备再次尝试构建。这次，事情似乎好了一点：

```
domain% mvn install
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.domain [dwmj.domain]
[INFO]    task-segment: [install]
[INFO] ------------------------------------------------------------------------
[INFO]
...
```

就这样，我们为应用程序构建了第一个 bundle。但在过度庆祝之前，我们应该将其部署到 OSGi 框架中，看看会发生什么。

## 部署 Bundle

在第 2 章中，我们创建并部署了一个包含 activator 类的 bundle。因此，当 bundle 启动（以及停止）时，我们会立即从 bundle 中获得反馈。另一方面，domain bundle 要简单得多，不包含任何可执行代码。但这不会阻止我们将其部署到容器中并对其进行探查，以查看会发生什么。

事实证明，Pax Construct 的功能不仅限于创建项目和 bundles。Pax Construct 还附带 pax-provision 脚本，它会自动启动 OSGi 框架并部署项目关联的所有 bundles。要试一试，请从顶级项目目录运行它：

```
dwmj% pax-provision
[INFO] Scanning for projects...
[INFO] Reactor build order:
[INFO]   com.dudewheresmyjar.dwmj (OSGi project)
[INFO]   dwmj - plugin configuration
[INFO]   dwmj - wrapper instructions
[INFO]   dwmj - bundle instructions
[INFO]   dwmj - imported bundles
[INFO]   com.dudewheresmyjar.domain [dwmj.domain]
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:provision (aggregator-style)]
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:provision]
[INFO] Installing /Users/wallsc/Projects/projects/dwmj/runner/deploy-pom.xml to
/Users/wallsc/.m2/repository/com/dudewheresmyjar/dwmj/build/
deployment/1.0.0-SNAPSHOT/deployment-1.0.0-SNAPSHOT.pom
```

## Pax Runner

来自 OPS4j 的 Pax Runner (0.14.1) - http://www.ops4j.org

```
-> Using config [classpath:META-INF/runner.properties]
-> Provision from [/Users/wallsc/Projects/projects/dwm/runner/deploy-pom.xml]
-> Provision from [scan-pom:file:/Users/wallsc/Projects/projects/dwm/runner/deploy-pom.xml]
-> Using property [org.osgi.service.http.port=8080]
-> Using property [org.osgi.service.http.port.secure=8443]
-> Installing bundle [[filename=mvn:com.dudewheresmyjar.domain/1.0.0-SNAPSHOT,
startlevel=null,shouldStart=true,shouldUpdate=false]]
-> Installing bundle [[filename=mvn:org.compass.project/compass/2.1.1,
startlevel=null,shouldStart=true,shouldUpdate=false]]
-> Using default executor
-> Downloading bundles...
-> mvn:com.dudewheresmyjar.domain/1.0.0-SNAPSHOT : 4186 bytes @ [ 2093Kbps ]
-> mvn:org.compass-project/compass/2.1.1 : 2195374 bytes @ [ 6290Kbps ]
-> Execution environment [J2SE-1.5]
-> Starting platform [Equinox 3.4.1]. Runner has successfully finished his job!
```

osgi>

在底层，pax-provision 使用另一个 Pax 项目 Pax Runner 来完成其脏活累活。Pax Runner 负责下载 OSGi 框架（在此例中为 Equinox 3.4.0），启动它，然后安装并启动一组 bundles。当与 Pax Construct 一起使用时，该组 bundles 由 Pax Construct 管理的 OSGi 项目中的 bundle 项目和依赖集合确定。

请注意，一旦 Pax Runner 完成任务，我们就会见到老朋友 osgi> 提示符。让我们使用它来查看部署了什么：

```
osgi> ss
```

Framework is launched.

| ID | 状态 | Bundle |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | 活动 | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | 活动 | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | 已安装 | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 4 | 活动 | org.compass-project.compass_2.1.1 |

```
osgi>
```

看来，除了几个核心 Equinox bundle 之外，Pax Runner 还安装了我们的 domain bundle（id=3）和 Compass（id=4）。这真聪明：Pax Runner 不仅知道要安装我们的 bundle，还能从 Maven POM 中推断出我们还需要 Compass。

我们的 bundle 已安装，一切看起来都正常，除了我们的 bundle 不是活动状态。嗯。为什么 Pax Runner 没有像对待其他 bundle 那样为我们启动它呢？算了，让我们自己启动它：

```
osgi> start 3
org.osgi.framework.BundleException: The bundle could not be resolved. Reason: Missing Constraint: Import-Package: org.compass.annotations; version="0.0.0"
 at org.eclipse.osgi.framework.internal.core.BundleHost.startWorker
 at org.eclipse.osgi.framework.internal.core.AbstractBundle.start
 at org.eclipse.osgi.framework.internal.core.AbstractBundle.start
 at org.eclipse.osgi.framework.internal.core.FrameworkCommandProvider._start
 at sun.reflect.NativeMethodAccessorImpl.invoke0
 at sun.reflect.NativeMethodAccessorImpl.invoke
 at sun.reflect.DelegatingMethodAccessorImpl.invoke
 at java.lang.reflect.Method.invoke
...
 osgi>
```

哇！这出乎意料。显然，我们的 bundle 无法启动，因为它找不到 org.compass.annotations 包。真奇怪……我不记得在 bundle 的清单中添加过 Import-Package: 头。无论如何，如果我们的 bundle 正在导入该包，你不觉得 Compass bundle 应该导出它吗？让我们看看 Compass bundle 提供了什么来检查一下：

```
osgi> bundle 4
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Id=4, Status=ACTIVE Data Root=/Users/wallsc/Projects/projects/dwmj/runner/
equinox/org.eclipse.osgi/bundles/4/data
No registered services.
No services in use.
No exported packages
No imported packages
No fragment bundles
Named class space
org.compass-project.compass; bundle-version="2.1.1"[provided]
No required bundles
osgi>
```

"No exported packages" 行看起来是问题的根源。事实上，Compass bundle 目前看起来几乎没什么用。看来我们需要修改 Compass bundle 的清单，以便能够访问其内容。

## 4.2 应对非 bundle 依赖

在完美的世界里，披萨会被归类为健康食品，我们会用无线电源为笔记本电脑供电，所有 JAR 文件都已经是 OSGi bundle 了。

不幸的是，这并非理想世界，你遇到的每个 JAR 文件都不是完整的 OSGi bundle。事实上，大量你可能想在应用程序中使用的库都没有合适的 OSGi 启用 MANIFEST.MF 文件。

我们已经遇到一个不是 OSGi bundle 的 JAR 文件的例子：Compass。实际上，Compass 2.1.1 JAR 文件确实包含带有 Bundle-SymbolicName: 头的清单（这满足了 OSGi bundle 的最低要求）。然而，奇怪的是，虽然 Compass JAR 有合适的 OSGi 清单，但它似乎不完整。这是因为 Compass 清单没有导出任何包。因此，尽管我们可以将 Compass 作为 bundle 安装到 OSGi 框架中，但我们无法使用它包含的任何类、接口或注解。所以，尽管存在 Bundle-SymbolicName: 头，我们仍需要将 Compass 当作非 bundle JAR 文件来处理。

虽然我们不在完美的世界里开发软件，但如果你的基于 OSGi 的应用程序依赖于不提供 OSGi bundle 的库，也不要失去希望。修复 Compass bundle 的一种方法是将其展开，编辑其清单，然后将内容重新组装回新的 JAR 文件。但这似乎有点极端，尤其是如果是手动操作的话。

相反，让我们考虑两种不那么极端的方法，将非 bundle JAR 引入我们的 OSGi 应用程序：

- 将 JAR 文件嵌入需要它们的 bundle 中。
- 使用 OSGi 清单封装 JAR 文件。

让我们看看如何使用每种技术，以便能够在我们的应用程序中使用 Compass。

### 嵌入 JAR

在 OSGi 应用程序中使用非 bundle JAR 的第一个选项是直接将 JAR 文件嵌入 bundle 中。但等等。难道不是



该 bundle 是一个 JAR 文件吗？我是在建议我们将一个 JAR 文件打包到另一个 JAR 文件中吗？

是的，我知道这听起来很奇怪，但将 JAR 文件嵌入到 OSGi bundle 中是向 OSGi 应用程序添加非 bundle 库的一种完全有效的方法。这个技巧涉及向 domain bundle 的清单中添加 Bundle-ClassPath: 标头。

Bundle-ClassPath: 标头定义了 bundle 的类路径。默认情况下，它被设置为 "."（这表示 bundle 的自身内容在类路径上），此外还包括它可能从其他 bundle 导入的任何包。但是，如果我们将 Compass JAR 文件嵌入到 domain bundle JAR 中，那么我们可以在 Bundle-ClassPath: 中添加对嵌入 JAR 的引用，Compass 就会被包含在 domain bundle 的类路径中。例如，如果我们将 Compass 放在 JAR 文件的 lib 目录下，那么我们可以将 Bundle-ClassPath: 设置为 ".,lib/compass-2.1.1.jar"。

一切听起来都很好，但也听起来像是很多工作。别担心——Pax Construct 正在使用其 pax-embed-jar 脚本执行这项任务。这个方便的小脚本将处理在 bundle 中嵌入 JAR 文件所需的一切。要嵌入 Compass JAR，请在 domain 目录中运行 pax-embed-jar：

```
domain% pax-embed-jar -g org.compass-project -a compass -v 2.1.1
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.domain [dwm:domain]
[INFO]    task-segment: [org.osgi4j:maven-pax-plugin:1.4:embed-jar]
[INFO]    (aggregator-style)
[INFO] ---------------------------------------------------
[INFO] [pax:embed-jar]
[INFO] Embedding org.compass-project:compass:2.1.1 in
[INFO]   com.dudewheresmyjar.domain:bundle:1.0.0-SNAPSHOT
[INFO] ---------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ---------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 06 00:29:16 CST 2009
[INFO] Final Memory: 9M/17M
[INFO] ---------------------------------------------------
domain%
```

这样一来，Compass 就会被嵌入到 domain bundle 中。但是怎么做到的呢？pax-embed-jar 到底做了什么？

实际上，pax-embed-jar 并没有真正嵌入任何东西。相反，它更改了 domain 项目的几个文件，以便在构建 domain bundle 时嵌入 Compass。更具体地说，pax-embed-jar 进行了以下更改：

- 向 osgi.bnd 添加了一个 Embed-Dependency 条目。Embed-Dependency 条目声明清单应当具有一个适当的 Bundle-ClassPath: 标头，指向将在 domain bundle 中嵌入的 Compass JAR 文件。
- 向 POM 文件添加了一个 <dependency> 条目，以确保 Compass 被计为项目的依赖项。

现在当我们构建 domain bundle 时，它应该不仅包含我们的 JarInfo 类，还包含 Compass 库的内容。让我们尝试构建它：

```
domain% mvn install
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.domain [dwmj.domain]
[INFO]    task-segment: [install]
[INFO]
[INFO] --------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------
[INFO] Total time: 9 seconds
[INFO] Finished at: Fri Mar 06 00:30:13 CST 2009
[INFO] Final Memory: 14M/33M
[INFO] --------------------------------------------------
domain%
```

目前为止一切顺利。让我们再次启动它，看看添加 Compass bundle 是否能使 domain bundle 启动：

```
domain% pax-provision
[INFO] Scanning for projects...
...
osgi> ss

Framework is launched.

id   State   Bundle
0    ACTIVE  org.eclipse.osgi_3.4.2.R34x_v20080826-1230
1    ACTIVE  org.eclipse.osgi.util_3.1.1.300.v20080303
2    ACTIVE  org.eclipse.osgi.services_3.1.200.v20070605
3    INSTALLED com.dudewheresmyjar.domain_1.0.0.SNAPSHOT

osgi>
```

如你所见，domain bundle 仍然无法启动。为了弄清楚发生了什么，让我们使用 Eclipse 的 diag 命令：

```
osgi> diag 3
initial@reference:file:com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [3]
Direct constraints which are unresolved:
Missing imported package com.gigaspaces.datasource_0.0.0.
Missing imported package com.gigaspaces.events_0.0.0.
Missing imported package com.gigaspaces.events.batchng_0.0.0.
Missing imported package com.ibatis.sqlmap.client_0.0.0.
Missing imported package com.ibatis.sqlmap.client.event_0.0.0.
Missing imported package com.ibatis.sqlmap.engine.impl_0.0.0.
Missing imported package com.ibatis.sqlmap.engine.mapping.result_0.0.0.
Missing imported package com.ibatis.sqlmap.engine.mapping.statement_0.0.0.
Missing imported package com.j_spaces.core_0.0.0.
...
```

哇！看来我们的 domain bundle 现在依赖于许多其他包，包括 Gigaspaces 和 iBATIS 等库中的包。但我不记得做过任何会导致 domain bundle 依赖这些包的更改。发生了什么？

事情正好是这样，尽管我们的 domain bundle 不需要其中任何包，但 Compass 需要。当我们将 Compass 嵌入到 domain bundle 中时，这意味着 domain bundle 必须代表嵌入的 Compass 库声明这些导入。但这是否意味着我们必须将这些其他库作为 bundle 安装到 OSGi 框架中？不一定……

默认情况下，Pax Construct 指示 BND 生成一个清单，该清单导入 bundle 所需的每个包（在此例中，还包括 bundle 中嵌入的任何库所需的包）。这就是 Equinox 无法启动 domain bundle 的原因——嵌入的 Compass 库正在要求其他 bundle 未提供的包。

不过，好消息是 Compass 的大多数依赖项都是可选的。Compass 自带对 Gigaspaces、TopLink、iBATIS 和许多其他第三方库的支持。除非我们使用 Compass 的那些部分，否则不需要在 OSGi 中安装它们。

我们需要一种方法来告诉 OSGi 框架不要要求那些包。为此，我们可以将以下指令添加到 domain bundle 的 BND 指令文件 (osgi.bnd) 中：

```
Download dwm/domain/osgi-embedded.bnd

Import-Package: *;resolution:=optional
```

这告诉 BND 导入它需要的所有包，但与默认值不同之处在于，它将这些包的解析指定为可选。换句话说，BND 将生成一个清单，告诉 OSGi 框架尝试解析这些包，但如果找不到导出它们的 bundle，也不要报错。这应该使我们能够启动 domain bundle。在重建 domain bundle（使用 mvn install）后，让我们试一下：

```
domain% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
```

Framework is launched.

| ID | 状态 | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | ACTIVE | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | ACTIVE | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | ACTIVE | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |

```
osgi>
```

看来这招管用了。我们的 domain bundle 已安装并启动，其中嵌入了 Compass。此时，我们准备继续开发索引服务 bundle。

等等！在 domain bundle 中嵌入 Compass 满足了 domain bundle 对 Compass 的依赖。但是，我们的索引服务 bundle 也需要使用 Compass 来向索引添加 JarFile 条目，并代表用户搜索它们。如果 Compass 嵌入在 domain bundle 中，索引服务 bundle 将无法使用它——也就是说，除非 domain bundle 也导出 Compass 包。

domain bundle 并非不能导出 Compass 包。但它可能不应该这样做，因为这会创建一种尴尬的依赖安排。如果我们后来决定升级到较新版本的 Compass，我们将不得不使用新版本重建 domain bundle，以替换旧版本。简而言之，通过在 domain bundle 中嵌入 Compass，我们牺牲了一点模块化。

在决定采用在 domain bundle 中嵌入 Compass 的方法之前，让我们看看如何通过将其包装为合适的 OSGi bundle 来使 Compass 对 domain bundle 可用。





## Joe 问道...

## 我该如何决定是嵌入 JAR 还是将其包装？

这是一个非常好的问题。答案归结为简单性与精细控制之间的选择。

当你包装一个 JAR 文件时，你实际上将其转换为一个 OSGi bundle。这意味着你可以在 OSGi 框架中像其他任何 bundle 一样安装、启动、停止、更新和卸载它。你只需安装一次，所有依赖的 bundle 都能使用它。

另一方面，嵌入的 JAR 只能在其被嵌入的 bundle 范围内进行管理。这意味着你不能在不重新构建承载 bundle 的情况下升级到嵌入 JAR 文件的较新版本。此外，如果多个 bundle 依赖于同一个库，那么该库的 JAR 文件必须嵌入到每个需要它的 bundle 中。

话虽如此，在 bundle 中嵌入 JAR 遵循一种熟悉的部署模型，类似于 Web 应用 WAR 文件中嵌入 JAR 文件的方式。

经验法则是，如果某个库只被一个 bundle 需要，并且你只会在依赖 bundle 的范围内管理该库，那么你可能应该将其嵌入。但如果该库被多个 bundle 需要，或者你希望在 OSGi 框架中独立于其他 bundle 来管理该库，那么将库包装并部署为完整的 bundle 可能更合理。

## 包装 JARs

处理未准备好 OSGi 的 JAR 的另一种方法是将其包装，使其包含正确的 OSGi 清单。在 Pax Construct 项目中，最简单的方法是使用 pax-wrap-jar 脚本。要包装 Compass JAR，请从顶级项目目录（dwmj 目录）运行 pax-wrap-jar，如下所示：

```
dwmj% pax-wrap-jar -g org.compass.project -a compass -v 2.1.1
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:wrap-jar] (aggregator-style)
[INFO]
...
```

```
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 06 00:37:50 CST 2009
[INFO] Final Memory: 10M/19M
[INFO] --------------------------------------------------------------
dwmj%
```

像大多数其他 Pax Construct 脚本一样，pax-wrap-jar 在命令行中获取 Maven 构件信息（如果你没有在命令行中输入，它会提示你输入信息）。在此示例中，我指定了组 ID（org.compass-project）、构件 ID（compass）和版本号（2.1.1）。

pax-wrap-jar 完成后，你会在 dwmj 目录下的 org.compass-project.compass 中找到一个新的 bundle 项目。你还会发现这个新项目已作为模块添加到顶级 pom.xml 文件中。但这个项目包含什么？

其实不多。它只包含一个 Maven pom.xml 文件和一个 osgi.bnd 文件。这两个文件中最有趣的是 osgi.bnd 文件：

```
Download dwmj/org/compass-project/osgi.bnd
Embed-Dependency:\
;scope=compile|runtime;type=*pom;inline=true,\
lucene-core;groupId=org.apache.lucene;inline=false
```

该文件指示 BND（通过 Pax Construct）在创建 bundle 时自动将 Compass 解包到此 bundle 中。实际上，这意味着解包 Compass JAR 文件，添加清单，然后将其重新打包为 OSGi bundle。

请注意每行末尾的反斜杠。它们用于拆分异常长的行。

现在让我们重新构建 bundle（使用 mvn install），然后再次尝试 pax-provision：

```
dwmj% pax-provision
[INFO] Scanning for projects...
[INFO] Reactor build order:
[INFO] com.dudewheresmyjar.dwmj (OSGi project)
[INFO] dwmj - plugin configuration
[INFO] dwmj - wrapper instructions
[INFO] dwmj - bundle instructions
[INFO] dwmj - imported bundles
[INFO] com.dudewheresmyjar.domain [dwmj.domain]
[INFO] org.compass-project.compass 2.1.1 [osgi]
[INFO] -------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:provision]
[INFO] (aggregator-style)
[INFO] -------------------------------------------------------------
[INFO]
...
osgi> ss
```

框架已启动。

| id | 状态 | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | ACTIVE | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | ACTIVE | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | INSTALLED | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 4 | INSTALLED | org.compass-project.compass_2.1.1 |

```
osgi>
```

看起来 Compass bundle 已经安装，但它和 domain bundle 都没有启动。让我们使用 Equinox 的 diag 命令来看看问题可能出在哪里：

```
osgi> diag 3
```

```
initial@reference:file:com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [3]
Direct constraints which are unresolved:
Missing imported package dwmj.domain_1.0.0.SNAPSHOT.
Missing imported package org.compass.annotations_0.0.0.
Leaf constraints in the dependency chain which are unresolved:
initial@reference:file:com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [4]
Missing imported package javax.transaction.ManagerEngine.result_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package javax.jdo.listener_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package org.hibernate.cfg_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package com.gigaspaces.events.batching_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package org.apache.openjpa.lib.log_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package org.jdom.xpath_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package net.jini.core.transaction_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package org.doj4j.io_0.0.0.
initial@reference:file:org.compass-project.compass_2.1.1.jar/ [4]
Missing imported package com.j_spaces.core_0.0.0.
...
```

嗯……这看起来很眼熟。似乎 Compass bundle 无法启动，因为它依赖于几个已安装的 bundle 中未导出的第三方包。如你所记得，当我们尝试将 Compass 嵌入 domain bundle 时，我们遇到了同样的问题。这里的解决方案与之前相同，只不过我们将在包装的 Compass bundle 项目的 osgi.bnd 文件中声明可选包：

```
Download dwmj/org/compass-project/compass/osgi.bnd
Import-Package: *;resolution:=optional
```

就像在嵌入 Compass 的情况中一样，这告诉 BND 创建一个尝试导入包但如果无法导入也不报错的清单。

好吧，让我们再次构建 bundle（使用 mvn install），然后交叉手指并对其进行部署：

```
dwmj% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
Framework is launched.

id  State       Bundle
0  ACTIVE      org.eclipse.osgi_3.4.2.R34x_v20080826-1230
1  ACTIVE      org.eclipse.osgi.util_3.1.300.v20080303
2  ACTIVE      org.eclipse.osgi.services_3.1.200.v20070605
3  ACTIVE      com.dudewheresmyjar.domain_1.0.0.SNAPSHOT
4  ACTIVE      org.compass-project.compass_2.1.1
osgi>
```

瞧！看起来 Compass bundle 和我们的 domain bundle 都已成功安装并启动。Compass 能够启动是因为框架能够解析其所有必需的依赖项（实际上没有任何依赖项）。在 Compass 启动后，domain bundle 的所有必需依赖项都已解析，domain bundle 也已启动。

由于 Compass 是作为与 domain bundle 分离的 bundle 安装的，我们可以独立于应用程序中的任何其他 bundle（包括 domain bundle）来管理它。因此，与嵌入 Compass 相比，包装 Compass 为我们找回了 domain bundle 与 Compass 之间失去的模块化。出于这个原因，我认为我们应该继续使用包装的 Compass。





![](img/1e753e1355d8d3dca5fccacb660e00a3_77_0.png)

图 4.1：在 OSGi 中，包的生命周期由一系列定义明确的状态组成。

## 4.3 跟踪包的生命周期

到目前为止，我一直略过的一件事是包如何从一个状态转移到另一个状态。安装我们的包后，Equinox ss 命令告诉我们它们处于 INSTALLED 状态。随后，启动它们后，我们看到它们处于 ACTIVE 状态。然后，当我们停止它们时，它们最终处于 RESOLVED 状态。但是这些状态是什么意思，以及什么转换会将包从一个状态带到另一个状态？

为了帮助澄清这一点，请考虑图 4.1 中的状态图，它追踪了包生命周期的各个阶段。

当你首次将包安装到 OSGi 框架中时，其状态为 INSTALLED。如果包的所有依赖项（导入的包或所需的包）在框架中已经可用，它将自动转换到 RESOLVED 状态。否则，它将保持在 INSTALLED 状态，直到其所有依赖项都满足或直到它被卸载。

如果你选择卸载一个包，它将从框架中移除。一旦被移除，框架中将不再有其存在的任何痕迹。因此，你不太可能看到包处于 UNINSTALLED 状态。UNINSTALLED 仅仅是不再可用的包的占位符。

处于 RESOLVED 状态的包已满足所有依赖项，但尚未启动。如我们已经看到的，start 命令启动一个包，通过 STARTING 状态将其转换到 ACTIVE。同样，对包发出 stop 命令会通过 STOPPING 状态将其转换回 RESOLVED 状态。启动和停止包通常是一项快速活动。这意味着，虽然有可能看到包处于 STARTING 或 STOPPING 状态，但不太可能抓住大多数包处于这些过渡状态之一。

状态图中不明显的是，大多数 OSGi 框架实现都允许你卸载一个活动包。但是即使包在卸载时处于 ACTIVE 状态，它仍然会从 ACTIVE 通过 STOPPING 到 RESOLVED，然后到 UNINSTALLED 进行转换。这一系列转换很重要，因为在卸载之前可能需要调用包激活器的 stop() 方法，以便包可以释放资源或执行其他关闭活动。

现在我们已经构建了应用程序的第一个包。它不做太多事情，但尽管如此，它仍然是应用程序中的关键模块。在此过程中，我们更多地了解了 Pax Construct，学会了如何处理不可避免的非包依赖项，并了解了包的生命周期。

在下一章中，我们将向 Dude, Where's My JAR? 添加另一个包，以构建应用程序的核心：索引服务。在此过程中，我们将看到如何从 OSGi 包发布服务。

## OSGi 服务

在上一章中，我们创建并安装了一个简单的 OSGi 包，该包为 Dude, Where's My JAR? 定义了一个领域类。现在我们将把该领域类投入使用。因为本章的重点是 OSGi 的服务层，我们将通过构建一个发布索引服务的包来继续完善应用程序。如你可能记得，索引服务负责将 JarFile 条目添加到索引中，并搜索索引以查找符合给定搜索条件的任何 JarFile。然后我们将创建 spider 包，它将使用索引服务来索引在搜索 Maven 仓库时找到的 JAR 文件。

## 5.1 创建 OSGi 服务

要开始使用索引服务，我们将使用 Pax Construct 的 pax-create-bundle 脚本来生成索引包子项目。从顶级 dwm 目录中，运行 pax-create-bundle，指定包项目的名称、基础包、Maven 组 ID 和版本：

```
dwmj% pax-create-bundle -n index -p dwmj.index -g com.dudewheresmyjar
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:create-bundle]
[INFO] (aggregator-style)
--------------------------------------------------------------------------------
[INFO]
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 7 seconds
[INFO] Finished at: Fri Mar 06 15:58:08 CST 2009
[INFO] Final Memory: 10M/19M
--------------------------------------------------------------------------------
[INFO]
dwmj%
```

就像我们创建领域包时一样，pax-create-bundle 将创建一个示例激活器、服务类和服务接口。我们不需要这些，所以请直接删除它们。取而代之，我们将为索引服务创建一个新的激活器、服务类和接口。让我们从 IndexService 接口开始：

```
Download dwm/index/src/main/java/dwm/index/IndexService.java

package dwm.index;

import java.util.List;

import dwm.domain.JarFile;

public interface IndexService {
    void addJarFile(JarFile jarFile);

    List<JarFile> findJarFiles(String searchString);

    void removeJarFile(JarFile jarFile);
}
```

如 IndexService 接口所反映的，索引服务做三件基本事情：它索引 JAR 文件，搜索 JAR 文件，并从索引中删除 JAR 文件。本章稍后，我们将看到 spider 包如何调用 addJarFile() 将 JAR 文件元数据添加到索引中。至于 findJarFiles() 方法，我们将在构建应用程序的 Web 层时使用它。

但首先要解决首要问题。IndexService 接口本身并不十分有用。我们还需要一个实现类：

```
Download dwm/index/src/main/java/dwm/index/internal/IndexServiceImpl.java

package dwm.index.internal;

import java.util.ArrayList;
import java.util.List;

import org.compass.core.Compass;
import org.compass.core.CompassException;
import org.compass.core.CompassHits;
import org.compass.core.CompassSession;
import org.compass.core.CompassTransaction;

import dwm.domain.JarFile;
import dwm.index.IndexService;

public class IndexServiceImpl implements IndexService {
    private final Compass compass;

    public IndexServiceImpl(Compass compass) {
        this.compass = compass;
    }

    public void addJarFile(JarFile jarFile) {
        CompassSession session = null;
        CompassTransaction transaction = null;
        try {
            session = compass.openSession();
            transaction = session.beginTransaction();

            session.create(jarFile);
            transaction.commit();
        } catch (CompassException e) {
            if (transaction != null) {
                transaction.rollback();
            }
        } finally {
            if (session != null) {
                session.close();
            }
        }
    }

    public List<JarFile> findJarFiles(String searchString) {
        CompassSession session = compass.openSession();
        CompassTransaction transaction = session.beginTransaction();
        CompassHits hits = session.find(searchString);

        List<JarFile> jarFiles = new ArrayList<JarFile>(hits.getLength());
        for (CompassHit hit : hits) {
            jarFiles.add((JarFile) hit.getData());
        }

        transaction.commit();
        session.close();

        return jarFiles;
    }

    public void removeJarFile(JarFile jarFile) {
        CompassSession session = null;
        CompassTransaction transaction = null;
        try {
            session = compass.openSession();
            transaction = session.beginTransaction();
            session.delete(jarFile);
            transaction.commit();
        } catch (CompassException e) {
            if (transaction != null) {
                transaction.rollback();
            }
        } finally {
            if (session != null) {
                session.close();
            }
        }
    }
}
```

如果你愿意，欢迎仔细审查 IndexServiceImpl 的内部细节——大部分与我们对 OSGi 的探索无关。但这里需要注意的是，IndexServiceImpl 大量使用了 Compass 和领域包的 JarFile 类。这意味着这个包需要在其清单中导入那些包中的包。我们还需要将那些包添加到项目的 pom.xml 文件中，以便它们的类在编译时可用。

好消息是，Pax Construct 的 Maven 插件将在构建包时自动添加我们需要的 Import-Package 头。但我们仍然需要将依赖项添加到 pom.xml 文件中。为此，我们将使用 Pax Construct 的 pax-import-bundle 脚本。首先，Compass 包：

```
index% pax-import-bundle -g com.dudewheresmyjar.dwmj -a org.compass-project.compass -v 2.1.1-001-SNAPSHOT
[INFO] Scanning for projects...
[INFO] ------------------------------------------
[INFO] Building com.dudewheresmyjar.index [dwmj.index]
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] ------------------------------------------
[INFO] [aggregator-style]
------------------------------------------
[INFO] [pax:import-bundle]
[WARNING] Problem resolving project
com.dudewheresmyjar.dwmj:org.compass-project.compass:pom:2.1.1-001-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 06 16:18:56 CST 2009
[INFO] Final Memory: 8M/15M
------------------------------------------
index%


然后是域包：

```
index% pax-import-bundle -g com.dudewheresmyjar -a domain -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.index [dwmj.index]
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
	(aggregator-style)]
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.domain [dwmj.domain] as dependency to
	com.dudewheresmyjar.index:bundle:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 06 16:20:32 CST 2009
[INFO] Final Memory: 8M/19M
[INFO]-------------------------------------------------------------
index%
```

现在我们有了服务接口和实现类。但如果你再看看这些类，你会发现它们并没有什么特别之处使其成为 OSGi 服务。它们只是一个普通的旧式 Java 类和一个普通的旧式 Java 接口（POJO/POJI）。这是件好事，因为它展示了轻量级特性——OSGi API 并未渗入我们的服务实现。但这也意味着，仅仅编写一个服务类并不能使其成为 OSGi 服务。我们需要更多东西来发布服务。

### 使用 Bundle 激活器发布服务

发布服务的关键是 bundle 激活器。我们之前在这本书中已经见过一个 bundle 激活器（参见第 2.3 节，发布 Hello 服务，第 37 页）。我们将创建用于发布索引服务的激活器与该激活器非常相似：

![](img/1e753e1355d8d3dca5fccacb660e00a3_83_0.png)

```
package dwmj.index.internal;

import org.compass.core.Compass;
import org.compass.core.config.CompassConfiguration;
import org.compass.core.config.CompassEnvironment;
import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;

import dwmj.domain.JarFile;
import dwmj.Index.IndexService;

public final class IndexServiceActivator implements BundleActivator {
    public void start(BundleContext bc) throws Exception {
        IndexService indexService = new IndexServiceImpl(getCompass());
        bc.registerService(IndexService.class.getName(), indexService, null);
    }

    public void stop(BundleContext bc) throws Exception {
        // nothing to do!
    }

    private Compass getCompass() {
        String tempDir = System.getProperty("java.io.tmpdir");
        CompassConfiguration config = new CompassConfiguration().setSetting(
            CompassEnvironment.CONNECTION, tempDir + "/dukeindex")
            .addClass(JarFile.class);
        return config.buildCompass();
    }
}
```

当索引 bundle 安装到 OSGi 框架并启动时，激活器上的 start() 方法将被调用。在这种情况下，激活器将使用传递给 start() 方法的 BundleContext 来注册索引服务。

传递给 registerService() 的第一个参数是我们将注册服务所使用的名称。实际上，我们可以使用任何名称来注册服务。但如果我们选择任何任意名称，就会增加与另一个恰好注册在同一任意名称下的服务发生名称冲突的机会。因此，商定的惯例是使用服务所实现的接口的完全限定名来注册服务。除了避免名称冲突之外，这个惯例还为服务消费者提供了一种按功能（由接口定义）定位服务的方式。

至于第二个参数，它是服务实现的一个实例。在这种情况下，没有什么特别的——只是 IndexServiceImpl 的一个新实例。但你可以利用这个机会，在将服务注册到 OSGi 服务注册表之前，将其他服务的引用注入到服务中。

第三个参数是一组可选的属性（java.util.Properties），这些属性将在服务注册时附加到服务上。在这种情况下，我们不需要任何额外的属性。但如果我们使用属性注册了服务，服务消费者在从服务注册表中查找服务时可以使用这些属性。

## 我必须针对 OSGi API 进行开发吗？

如果导入 OSGi 特定的类和接口让你感到困扰，那么请耐心等待。你只差一章就能学习如何从 Java 代码中消除 OSGi。

为了确保我们的索引服务会被发布，我们还需要做一件事：在 bundle 的清单中添加 Bundle-Activator: 头。但由于我们依赖 Pax Construct 的 Maven 插件为我们自动生成清单，因此我们需要将 Bundle-Activator: 条目添加到 osgi.bnd 文件中：

```
Download dwm/index/osgi.bnd
```

```
Bundle-Activator: dwm.index.internal.IndexServiceActivator
```

在编辑 osgi.bnd 时，我们还要删除现有的引用 dwm.index.internal.ExampleActivator 的 Bundle-Activator: 条目。这只是 pax-create-bundle 首次创建子项目时留下的残留条目。

## 使用日志服务

现在看来，我们的索引服务的所有部件都已就绪。那么，让我们构建它（使用 mvn install）并部署它：

```
index% cd ..
dwm% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
Framework is launched.

| id | State | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | ACTIVE | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | ACTIVE | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | ACTIVE | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 4 | ACTIVE | org.compass-project.compass_2.1.1 |
| 5 | RESOLVED | com.dudewheresmyjar.index_1.0.0.SNAPSHOT |

osgi>
```

哎呀！索引服务已安装到框架中，虽然它解析了（这意味着它找到了所有显式依赖项），但启动失败了。并且没有明显的迹象表明为什么它没有启动。我们该怎么办？

不幸的是，答案并不那么明显。异常和堆栈跟踪中没有任何内容能清楚地说明发生了什么。但我确实知道一件事：Compass 使用 Jakarta Commons Logging。如果我们开始使用 Compass 而 Commons Logging 不可用，我们将会遇到一些麻烦。

目前，Compass bundle 没有显式导入 Commons Logging 的包，因此它可以无问题地解析和启动。但当我们的索引服务启动时，它会创建 IndexServiceImpl 的实例，该实例会立即开始使用 Compass。由于没有 Commons Logging 可用，会抛出异常，我们的索引 bundle 启动失败。

那么，如果我的合理推测是正确的，添加 Commons Logging 应该能解决我们的问题……对吧？

是的……也不完全是。你看，Commons Logging（以及其他日志库）加载其日志记录器的方式，使得在 OSGi 中使用它变得棘手。即便如此，许多第三方库（例如 Compass）已经编码为使用 Commons Logging 或 Log4J。

与此同时，OSGi 规范定义了一个中央日志服务。但大多数 OSGi 日志服务的实现都过于简单，无法实际使用。而且，Compass 和其他库并不是为使用 OSGi 日志服务而开发的。

如果 Commons Logging 不对 OSGi 友好，而 Compass 不知道如何使用 OSGi 日志服务，那么我们是否陷入了僵局？

绝对不是！Pax Logging 是 OPS4J 团队提供的另一个开源 OSGi 产品，前来解围。Pax Logging 是 OSGi 日志服务的一个实现和扩展，它还提供了熟悉的日志接口，例如 Commons Logging 和 Log4J 的接口。简而言之，它既是 OSGi 日志服务的更好实现（因为它提供了熟悉的接口），也是 Jakarta Commons Logging 的更好实现（因为它对 OSGi 友好）。当我这样说时，它听起来就像是我们当前情况可能有用的东西。

那么，让我们将它添加到我们的项目中。首先，我们需要添加 Pax Logging API，它为我们提供所需的熟悉的 Commons Logging 接口。




在顶级 dwmj 目录中，我们将使用 pax-import-bundle 将 Pax Logging 添加到我们的项目中。

```
dwmj% pax-import-bundle -g org.ops4j.pax.logging -a pax-logging-api -v 1.3.0
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO]    task-segment: [org.os4j:maven-pax-plugin:1.4:import-bundle (aggregator-style)]
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Ops4J Pax Logging - API to
com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 06 16:31:37 CST 2009
[INFO] Final Memory: 8M/19M
[INFO] ---------------------------------------------------
dwmj%
```

至于 Pax Logging 对 OSGi 日志服务的实现，它包含在一个单独的 bundle 中。因此，我们还需要将日志服务 bundle 添加到我们的项目中：

```
dwmj% pax-import-bundle -g org.ops4j.pax.logging -a pax-logging-service -v 1.3.0
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO]    task-segment: [org.os4j:maven-pax-plugin:1.4:import-bundle (aggregator-style)]
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Ops4J Pax Logging - Service to
com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 06 16:32:29 CST 2009
[INFO] Final Memory: 9M/16M
[INFO] ---------------------------------------------------
dwmj%
```

现在来看看是否成功，让我们尝试再次构建和预配置索引 bundle：

```
dwmj% pax-provision
[INFO] Scanning for projects...
...
[Start Level Event Dispatcher]
DEBUG org.compass.core.util.reflection.ReflectionFactory -
Failed to generate ASM (should have worked...) for constructor
[public dwmj.domain.JarFile()]
java.lang.NoSuchMethodException: Can't create ASM constructor reflection
helper for [public dwmj.domain.JarFile()]
...
Caused by: java.lang.NoClassDefFoundError: org/apache/lucene/index/IndexWriter
at org.compass.core.lucene.LuceneSettings.configure()
at org.compass.core.LuceneEngine.LuceneSearchEngineFactory.<init>()
at org.compass.core.impl.DefaultCompass.<init>()
at org.compass.core.impl.DefaultCompass.<init>()
at org.compass.core.impl.CompassConfiguration.buildCompass()
at dwmj.Index.internal.IndexServiceActivator.getCompass()
at dwmj.Index.internal.IndexServiceActivator.start()
at org.eclipse.osgi.framework.internal.core.BundleContextImpl$2.run()
at java.security.AccessController.doPrivileged()
at org.eclipse.osgi.framework.internal.core.BundleContextImpl.start()
at org.eclipse.osgi.framework.internal.core.BundleContextImpl.start()
BundleContextImpl.startActivator()
... 10 more
[Framework Event Dispatcher] DEBUG org.eclipse.osgi - FrameworkEvent STARTLEVEL CHANGED
```

```
osgi>
```

好消息是，添加 Pax Logging 似乎解决了我们关于日志的顾虑。坏消息是，我们的索引 bundle 仍然无法启动。但这次失败的原因不同，并且有一个可供处理的异常。似乎 Compass 在查找 Apache Lucene 的 IndexWriter 类时遇到了困难。

## 嵌入 Lucene

Compass 抱怨找不到 Lucene 的类也是情理之中。毕竟，Compass 是一个对象到 Lucene 的映射框架。在底层，它使用 Lucene 来执行实际的索引和搜索工作。由于我们尚未将 Lucene 安装到 OSGi 框架中，Compass 将无法找到它。

没问题！让我们使用 pax-wrap-jar 将 Lucene JAR 包装成一个 OSGi bundle，以便与我们的其他 bundle 一起预配置。

但等等。在我们过于兴奋之前，让我们再仔细考虑一下。Compass 确实依赖 Lucene——但我们的应用程序不依赖（至少不是直接依赖）。此外，Compass 2.1.1 是针对特定版本的 Lucene（2.4.0）构建和测试的，因此我们不太可能想要使用不同版本的 Lucene。因此，既然 Compass 是我们应用程序中唯一需要 Lucene 的 bundle，并且它基于特定版本的 Lucene，那么为什么不将 Lucene 嵌入 Compass 中，而不是将其包装起来呢？至少，嵌入 Lucene 会让我们少管理一个 bundle。

如您从上一章中回忆的那样，pax-embed-jar 脚本是 Pax Construct 脚本，用于将 JAR 嵌入 bundle 项目中。从 org.compass-project.compass 子项目目录内，我们请求 pax-embed-jar 执行它的魔法：

```
org.compass-project.compass% pax-embed-jar -g org.apache.lucene -a lucene-core \
[INFO] Scanning for projects...
[INFO] ---------------------------------------------------
[INFO] Building compass-project.compass 2.1.1 [osgi]
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:embed-jar]
[INFO] (aggregator-style)
[INFO] ---------------------------------------------------
[INFO] [pax:embed-jar]
[INFO] Embedding org.apache.lucene:lucene-core:2.4.0 in
com.dudewheresmyjar.dwn:j:org.compass-project.compass:bundle:2.1.1-001-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] ---------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 06 16:34:40 CST 2009
[INFO] Final Memory: 8M/16M
[INFO] ---------------------------------------------------
org.compass-project.compass%
```

几秒钟后，pax-embed-jar 成功完成。Lucene 2.4.0 应该包含在 Compass bundle 中。构建 Compass bundle（使用 mvn install）后，祈祷一下，再次尝试预配置我们应用程序的所有 bundle：

```
dwmj% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
```

Framework is launched.

| ID | 状态 | Bundle |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | 活动 | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | 活动 | org.eclipse.osgi.services_3.1.2.v20070605 |
| 3 | 活动 | org.ops4j.pax.logging.pax-logging-api_1.3.0 |
| 4 | 活动 | org.ops4j.pax.logging.pax-logging-service_1.3.0 |
| 5 | 活动 | com.dudewheresmyjar.domain_1.0.0-SNAPSHOT |
| 6 | 活动 | org.compass-project.compass_2.1.1 |
| 7 | 活动 | com.dudewheresmyjar.index_1.0.0-SNAPSHOT |

```
osgi>
```

太棒了！如您所见，我们所有的 bundle 都处于活动状态。但是索引服务已发布了吗？让我们使用 Equinox 中的 bundle 命令来查明：

```
osgi> bundle 7
initial\reference:file:com.dudewheresmyjar.index_1.0.0.SNAPSHOT.jar/ [7]
Id=7, Status=ACTIVE
 Data Root:/Users/wallsc/Projects/projects/dwmi/runner/
 equinox/org.eclipse.osgi/bundles/7/data
Registered Services
 {dwmj.index.IndexService}={service.id=24}
No services in use.
Exported packages
 dwmj.index; version="1.0.0.SNAPSHOT"[exported]
Imported packages
 dwmj.domain; version="1.0.0.SNAPSHOT"<initial\reference:file:
 com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [5]>
 org.compass.core; version="0.0.0"<initial\reference:file:
 org.compass.project-compass_2.1.1.jar/ [6]>
 org.compass.core.config; version="0.0.0"<initial\reference:file:
 org.compass.project-compass_2.1.1.jar/ [6]>
 org.osgi.framework; version="1.4.0"<System Bundle [0]>
No fragment bundles
Named class space
 com.dudewheresmyjar.index; bundle-version="1.0.0.SNAPSHOT"[provided]
No required bundles
osgi>
```

就是这样！在“已注册服务”标题下，我们发现一个服务实际上已使用 IndexService 接口的完全限定名进行了注册。索引服务已开张营业。

本章稍后，我们将构建 spider bundle，一个将使用索引服务的 bundle。稍后，我们将构建应用程序的 Web 前端，它将使用索引服务来搜索工件。但首先，让我们编写一个集成测试来驱动索引服务，并断言它按我们想要的方式工作。

## 5.2 测试服务

在测试索引服务时，我们可以（也许应该）针对 IndexServiceImpl 编写一个单元测试，模拟传递给构造函数的 Compass 对象。但这类测试只能确认 IndexServiceImpl 与 Compass 的交互方式符合我们的预期。它不能断言这些交互实现了我们希望从索引服务中获得的功能。





### Pax Exam 与 Spring-DM 的测试支持对比

我应该提到，Pax Exam 并不是在 OSGi 框架内测试 OSGi bundle 的唯一方式。Spring-DM 也提供了 bundle 级别的测试支持，其概念与 Pax Exam 所提供的非常相似。

事实上，有人可能会认为 Spring-DM 的测试支持优于 Pax Exam，因为它利用 Spring 的自动装配消除了从 OSGi 服务注册表中查找服务的需要。

虽然将服务自动装配到测试中当然是一件好事，但 Spring-DM 的测试支持基于 JUnit 3，（依我看来）这使得使用起来相当别扭。Spring-DM 已计划在 2.0.0 版本中支持 JUnit 4（以及 TestNG）。但在此之前，我更倾向于使用 Pax Exam 的 JUnit 4 风格测试，而非 Spring-DM 的服务自动装配。

为了确保索引服务确实按我们预期的方式工作，我们应该在包含其协作对象的上下文中测试索引服务。更具体地说，我们应该在 OSGi 框架内，连同其依赖的其他 bundle 一起测试索引服务 bundle。简而言之，我们应该编写一个集成测试。

这时我们就将 Pax Exam 加入我们的 OSGi 工具箱了。Pax Exam 是一个基于 JUnit 的集成测试框架，能够在框架内对 OSGi bundle 进行测试。正如你很快就会看到的，Pax Exam 特别有趣的地方在于，它不是将 bundle 部署到框架中然后从外部观察它们，而是将 Pax Exam 测试用例与被测 bundle 一起部署到框架内。

正如我们很快就会看到的，Pax Exam 测试用例依赖于可直接部署的 bundle。因此，我们不能将测试添加到索引服务 bundle 项目中——在运行测试用例时，索引服务 bundle 尚未构建。相反，我们将创建一个独立项目来拥有 bundle 的测试。

## 设置测试项目

首先，让我们进行一些基本的项目设置，从项目目录结构开始。由于测试将作为 Maven 2 构建的一部分运行，我们需要设置基本的 Maven 2 项目结构来容纳测试：

```
dwn% mkdir -p bundle-tests/src/test/java
```

接下来，让我们创建 Maven pom.xml 文件：

下载 dwn/bundle-tests/pom.xml

```
<project xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
http://maven.apache.org/maven-v4_0_0.xsd"
xmlns="http://maven.apache.org/POM/4.0.0"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<parent>
<relativePath>../poms/compiled</relativePath>
<groupId>com.dudewheresmyjar.dude.build</groupId>
<artifactId>compiled-bundle-settings</artifactId>
<version>1.0.0-SNAPSHOT</version>
</parent>
<modelVersion>4.0.0</modelVersion>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>bundle-tests</artifactId>
<version>1.0.0-SNAPSHOT</version>
<packaging>jar</packaging>
<dependencies>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>index</artifactId>
<version>1.0.0-SNAPSHOT</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>domain</artifactId>
<version>1.0.0-SNAPSHOT</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar.dude</groupId>
<artifactId>org.compass-project.compass</artifactId>
<version>2.1.1-SNAPSHOT</version>
<scope>test</scope>
</dependency>
</dependencies>
</project>
```

此 pom.xml 文件的关键部分是依赖项。这里我包含了迄今为止创建的两个 bundle（因为测试将使用这些 bundle 中的类）以及 Compass bundle（因为测试与 Compass 之间会存在传递依赖）。

我们还需要添加 Pax Exam。这包括以下 Maven 依赖项：

```
<dependency>
<groupId>org.ops4j.pax.exam</groupId>
<artifactId>pax-exam</artifactId>
<version>0.3.0</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>org.ops4j.pax.exam</groupId>
<artifactId>pax-exam-container-default</artifactId>
<version>0.3.0</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>org.ops4j.pax.exam</groupId>
<artifactId>pax-exam-junit</artifactId>
<version>0.3.0</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>org.ops4j.pax.exam</groupId>
<artifactId>pax-exam-junit-extender-impl</artifactId>
<version>0.3.0</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>org.ops4j.pax.url</groupId>
<artifactId>pax-url-dir</artifactId>
<version>0.4.0</version>
<scope>test</scope>
</dependency>
</dependencies>

<repositories>
<repository>
<id>OPS4J</id>
<url>http://repository.ops4j.org/maven2/</url>
<snapshots>
<enabled>true</enabled>
</snapshots>
</repository>
</repositories>
```

## 测试 Bundle 上下文

现在基本项目结构已经设置好，我们准备好编写 bundle 测试 IndexServiceBundleTest 了：

下载 dwm/bundle-test/src/test/java/dwm/index/IndexServiceBundleTest.java

```
package dwm.index.test;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;
import static org.ops4j.pax.exam.CoreOptions.equinox;
import static org.ops4j.pax.exam.CoreOptions.mavenBundle;
import static org.ops4j.pax.exam.CoreOptions.options;
import static org.ops4j.pax.exam.CoreOptions.provision;

import java.util.List;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.ops4j.pax.exam.Inject;
import org.ops4j.pax.exam.Option;
import org.ops4j.pax.exam.junit.JUnit4TestRunner;
import org.osgi.framework.BundleContext;
import org.osgi.util.tracker.ServiceTracker;

import dwm.domain.JarFile;
import dwm.index.IndexService;

@RunWith(JUnit4TestRunner.class)
public class IndexServiceBundleTest {
    @Inject
    private BundleContext bundleContext;

    // ...
}
```

Pax Exam 测试用例只是使用名为 JUnit4TestRunner 的特殊测试运行器的 JUnit 4 测试用例。该测试运行器旨在启动一个或多个 OSGi 框架实现，安装一组 bundle，然后将测试类本身包装在一个临时生成的 bundle 中，该 bundle 在 OSGi 框架内与被测 bundle 一起运行。

此测试类的第一个元素是一个带有 @Inject 注解的私有 BundleContext 变量。@Inject 注解告诉 Pax Exam 自动注入临时生成 bundle 的 BundleContext，以便我们可以在测试中使用它。

为了告诉 Pax Exam 如何设置 OSGi 框架和 bundle，我们必须创建一个返回 Options 数组的方法，并用 @Configuration 注解它。对于我们的测试用例，我们将在 Equinox 中运行测试，使用我们的 domain 和 index bundle。我们还需要安装包装后的 Compass bundle 和 Pax Logging。以下是设置测试用例的配置方法：

```
@Configuration
public static Option[] configuration() {
 return options(equinox(),
 mavenBundle().groupId("org.ops4j.pax.logging").
 artifactId("pax-logging-service"),
 mavenBundle().groupId("org.ops4j.pax.logging").artifactId("pax-logging-api"),
 mavenBundle().groupId("com.dudewheresmyjar").artifactId("domain"),
 mavenBundle().groupId("com.dudewheresmyjar").artifactId("index"),
 mavenBundle().groupId("com.dudewheresmyjar.dude").
 artifactId("org.compass-project.compass").version("2.1.1-SNAPSHOT")
 ));
}
```

Pax Exam 通过以 options() 方法开头的流式接口提供测试配置。该方法接受一个或多个配置项。

在此示例中，我们提供了两个这样的配置项：一次对 equinox() 的调用，以指示我们希望测试在最新受支持版本的 Equinox 中运行；以及一次对 provision() 的调用，以列出要安装的 bundle。作为 provision() 的参数，我们使用 mavenBundle()，它根据 Maven 的 group ID、artifact ID 和（可选）version 来标识要安装的 bundle。

此处未显示的是，我们也可以通过将 felix() 和/或 knopflerfish() 作为参数添加到 options() 中，在 Felix 或 Knopflerfish 中运行这些测试。例如：

```
@Configuration
public static Option[] configuration() {
 return options(equinox(), felix(), knopflerfish(), provision(
 ...
 ));
}
```




配置方法就绪后，让我们编写第一个测试方法。我们先从一个简单的测试开始，该测试断言 BundleContext 已被注入：

```
Download dwm/bundle-tests/src/test/java/dwm/index/test/IndexServiceBundleTest.java

@Test
public void bundleContextShouldNotBeNull() {
    assertNotNull(bundleContext);
}
```

与任何 JUnit 4 测试用例一样，Pax Exam 测试用例中的测试方法都使用 @Test 注解。bundleContextShouldNotBeNull() 方法仅断言 BundleContext 不为 null。如果测试设置因任何原因失败，即时生成的 bundle 将不会被创建和安装，该测试也将失败。

这个不起眼的小测试方法实际上几乎没有测试任何内容——当然也不会对索引服务做任何断言。但在编写更多测试方法之前，让我们先运行测试并看到它通过，以获得一些快速的满足感。该测试应该可以在你选择的 IDE 中运行，但我留给你自己在 IDE 中尝试。相反，我将通过 Maven 的 test 目标来运行测试：

```
bundle-tests% mvn test
[INFO] Scanning for projects...
...
[PaxRunnerTestContainer] - Starting up the test container (Pax Runner 0.17.2 )
[ConfigurationImpl] - Using config [classpath:META-INF/runner.properties]
[ Run ] - Using only arguments from command line
...
[ PlatformImpl ] - Preparing framework [Equinox 3.4.1]
[ PlatformImpl ] - Downloading bundles...
[ StreamUtils ] - Equinox 3.4.1 (v20080826) : downloading...
[ StreamUtils ] - Equinox 3.4.1 (v20080826) : 997883 bytes @ [ 6929kbps ]
...
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 17.551 sec
```

结果：

```
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

-------------------------------------------------------
[INFO] BUILD SUCCESSFUL
-------------------------------------------------------
[INFO] Total time: 21 seconds
[INFO] Finished at: Fri Mar 06 16:54:53 CST 2009
[INFO] Final Memory: 10M/23M
-------------------------------------------------------
bundle-tests%
```

测试看起来通过得很漂亮。但如果你仔细看，会发现更有趣的事情。测试运行时，Pax Exam 启动 OSGi 框架（在这里是 Equinox），然后安装并启动多个 bundle。其中启动的 bundle 包括 Pax Exam 即时生成的一个包含 IndexServiceBundleTest 的 bundle。因此，IndexServiceBundleTest 将能够通过 OSGi 框架与索引服务交互，就像索引服务的真实消费者一样。

说到测试索引服务，我们需要编写另一个测试方法来断言索引服务确实在履行其职责。

## 测试索引服务

要测试索引服务，我们需要编写一个测试方法，通过 OSGi 服务注册表获取对服务的引用，然后调用索引服务上的方法。下面的测试方法正是这样做的：

```
@Test
public void shouldIndexAndFindAJarFileObject() throws Exception {
    IndexService indexService = retrieveIndexService();

    JarFile jarFile = new JarFile();
    jarFile.setRepository("http://repo1.maven.org/maven2");
    jarFile.setGroupId("com.dudewheresmyjar");
    jarFile.setArtifactId("domain");
    jarFile.setVersion("1.0.0");
    jarFile.setRawUrl(
        "http://repo1.maven.org/maven2/com/dudewheresmyjar/domain/1.0.0");

    indexService.addJarFile(jarFile);

    List<JarFile> foundJarFiles = indexService.findJarFiles("domain");
    assertEquals(1, foundJarFiles.size());

    JarFile foundJarFile = foundJarFiles.get(0);
    assertEquals(jarFile.getRepository(), foundJarFile.getRepository());
    assertEquals(jarFile.getGroupId(), foundJarFile.getGroupId());
    assertEquals(jarFile.getArtifactId(), foundJarFile.getArtifactId());
    assertEquals(jarFile.getVersion(), foundJarFile.getVersion());

    indexService.removeJarFile(foundJarFile);
    foundJarFiles = indexService.findJarFiles("domain");
    assertEquals(0, foundJarFiles.size());
}
```

这个测试方法比第一个更有趣一些。它首先通过调用 retrieveIndexService() 获取对索引服务的引用（我们稍后会看到），并断言它不为 null。然后它创建一个测试 JAR 文件并请求索引服务对其进行索引。接下来，它搜索索引并断言最初被索引的 JAR 文件可以被找到。最后，它通过从索引中删除 JAR 文件并断言再次搜索时找不到它来清理自身。

至于 retrieveIndexService() 方法，它如下所示：

```
private IndexService retrieveIndexService() throws InterruptedException {
    ServiceTracker tracker = new ServiceTracker(bundleContext,
        IndexService.class.getName(), null);
    tracker.open();
    IndexService indexService = (IndexService) tracker.waitForService(5000);
    tracker.close();
    assertNotNull(indexService);
    return indexService;
}
```

此方法使用服务跟踪器从 OSGi 服务仓库中查找索引服务。我们将在第 5.3 节 _使用服务跟踪器_ 第 101 页中更多地讨论服务跟踪器。

但目前，剩下要做的就是看这个测试通过。所以，让我们再次启动 Maven test 目标：

```
bundle-tests% mvn test
[INFO] Scanning for projects...
...
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 22.442 sec

Results :

Tests run: 2, Failures: 0, Errors: 0, Skipped: 0

-------------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] -------------------------------------------------------
[INFO] Total time: 26 seconds
[INFO] Finished at: Fri Mar 06 16:59:08 CST 2009
[INFO] Final Memory: 10M/22M
[INFO] -------------------------------------------------------
bundle-tests%
```

为了简洁起见，我删除了运行测试时产生的大部分输出。但重点是一样的：测试通过。因此，我们知道我们的索引服务工作正常（或者至少在 shouldIndexAndFindJarFileObject() 方法的预期范围内）。随着我们继续开发应用程序，如果我们所做的更改破坏了索引服务，我们会知道，因为这个测试将是第一个报错的。

我们的应用程序正在逐渐成形。在本章中，我们向混合中添加了另一个 bundle——这次是在 OSGi 服务注册表中发布了一个服务。尽管我们尚未开发任何消费该服务的 bundle，但我们已经能够使用由 Pax Exam 驱动的集成测试对其进行测试。

但如果没有人使用，服务也没什么用。让我们构建一个使用索引服务的东西。

## 5.3 消费 OSGi 服务

如你从第 3 章 Dude, Where's My JAR? 第 45 页中回忆的那样，索引服务最终将有两个消费者：Web 前端和仓库蜘蛛。Web 前端将使用索引服务来搜索满足用户标准的 JAR 文件。蜘蛛将使用索引服务将其在 Maven 仓库中找到的 JAR 文件填充到搜索引擎的索引中。我们将在稍后的第 7 章 Creating Web Bundles 第 129 页中介绍 Web 前端。但我们现在先构建蜘蛛。

首先……仓库蜘蛛代表我们应用程序的另一个模块，因此将包含在其自己的 bundle 中。因此，我们需要创建一个新的 bundle 项目。再次，我们调用 pax-create-bundle 脚本：

```
dwmj% pax-create-bundle -g com.dudewheresmyjar -p dwmj.spider -n spider \
    -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
...
[INFO] Archetype created in dir: /Users/wallsc/Projects/projects/dwmj/spider
-------------------------------------------------------
[INFO] BUILD SUCCESSFUL
-------------------------------------------------------
[INFO] Total time: 8 seconds
[INFO] Finished at: Sat Mar 07 16:43:22 CST 2009
[INFO] Final Memory: 10M/19M
-------------------------------------------------------
dwmj%



和往常一样，pax-create-bundle 会向生成的项目添加一个示例服务、服务接口和激活器。请放心将它们删除，之后我们就可以开始开发 spider bundle 了。

### 使用服务追踪器

我们首先需要做的是创建 spider 实现类。爬取 Maven 仓库相当复杂。就我们的应用而言，这包括解析 POM 文件、读取 JAR 文件内容以及从 JAR 的 META-INF/MANIFEST.MF 文件中提取信息等多个步骤。不过，spider 的功能大部分与 OSGi 无关。因此，为了节省篇幅并将注意力集中在消费服务上，我将只展示 spider 中与消费 OSGi 服务主题相关的部分。

```
Download dwm/spider/src/main/java/dwm/spider/internal/MavenSpider.java

package dwm.spider.internal;

import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.URL;

import javax.swing.text.MutableAttributeSet;
import javax.swing.text.html.HTML;
import javax.swing.text.html.HTMLEditorKit;
import javax.swing.text.html.HTML.Tag;
import javax.swing.text.html.HTMLEditorKit.ParserCallback;

import org.osgi.util.tracker.ServiceTracker;

import dwm.domain.JarFile;
import dwm.index.IndexService;

public class MavenSpider implements Runnable {
  private JarFilePopulator[] jarFilePopulators = new JarFilePopulator[] {};
  private final ServiceTracker indexServiceTracker;
  private String repositoryUrl;
  private boolean active;

  public MavenSpider(ServiceTracker indexServiceTracker) {
    this.indexServiceTracker = indexServiceTracker;
  }
}
```

- 请记住，您可以从 http://www.pragprog.com/titles/cwosgi/source_code 下载完整的源代码。

MavenSpider 类是通过传入一个服务追踪器来构建的。你可能在想这个奇怪的小类是干什么用的。归根结底，MavenSpider 难道不需要索引服务吗？为什么不直接把索引服务给它呢？为什么要这么多间接层？

OSGi 服务是一群棘手的家伙。它们随时可能出现或消失。我们无法确定，如果在创建时将索引服务交给 MavenSpider，当我们准备使用它时，索引服务仍然存在。而且，在创建 MavenSpider 时，索引服务甚至可能根本不可用。

与其让 MavenSpider 处于不得不管理索引服务来来去去的尴尬境地，不如我们使用一个服务追踪器。服务追踪器包含了所有跟踪服务是否可用的“魔法”，并隐藏了通过低级 API 处理 OSGi 服务注册表的复杂性。MavenSpider 获得一个服务追踪器，用于跟踪索引服务，并在通过 getService() 方法请求时提供索引服务，以便我们可以将 JarFile 添加到索引中。

尽管服务追踪器抽象了处理服务注册表低级 API 的任何不愉快之处，但如果服务不可用，getService() 仍可能返回 null。因此，在调用 addJarFile() 之前，我们需要检查服务是否为 null。但如果你宁愿等待服务可用，我们可以调用 waitForService() 而不是 getService()。

```
Download dwm/spider/src/main/java/dwm/spider/internal/MavenSpider.java

public void setRepositoryUrl(String repositoryUrl) {
    this.repositoryUrl = repositoryUrl;
}

// ...
private void handleJarFile(String jarUrl) {
    // ...
    IndexService indexService =
        (IndexService) indexServiceTracker.getService();

    if(indexService != null) {
        indexService.addJarFile(jarFile);
    }
}

// ...
```

> **注意：不要在激活器中磨蹭**
> 
> waitForService() 方法会阻塞，直到服务可用或指定的超时时间过去。因此，在激活器的 start()（或 stop()）方法中使用 waitForService() 时，避免指定长超时。如果服务不可用，bundle 在过渡到或从 ACTIVE 状态时，会卡在 STARTING 或 STOPPING 状态中。

```
Download dwm/spider/src/main/java/dwm/spider/internal/MavenSpider.java

try {
  IndexService indexService =
      (IndexService) indexServiceTracker.waitForService(10000);
  // ...
} catch (InterruptedException e) {
  // handle exception
}
```

与立即返回的 getService() 不同，waitForService() 会等待服务可用，最长等待指定的超时时间（以毫秒为单位）。在此示例中，waitForService() 会在放弃前最多等待十秒，直到服务可用。超时为零表示让 waitForService() 无限期等待。

现在我们花了一些时间了解如何使用服务追踪器从 OSGi 注册表中查找服务，你可能在想这个服务追踪器从哪里来。要找到答案，无需他求，看看 SpiderActivator，即 spider bundle 的激活器：

```
Download dwm/spider/src/main/java/dwm/spider/internal/SpiderActivator.java

package dwm.spider.internal;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;
import org.osgi.util.tracker.ServiceTracker;

import dwm.index.IndexService;

public final class SpiderActivator implements BundleActivator {
  private ServiceTracker indexServiceTracker;

  private static String[] REPOSITORIES = new String[] {
      "http://www.dudewheresmyjar.com/repo/" };

  private static JarFilePopulator[] POPULATORS = new JarFilePopulator[] {
      new PomBasedJarFilePopulator(), new JarContentBasedJarFilePopulator() {
  };

  private final MavenSpider[] spiders = new MavenSpider[REPOSITORIES.length];

  public void start(BundleContext context) throws Exception {
      indexServiceTracker = new ServiceTracker(context, IndexService.class
          .getName(), null);
      indexServiceTracker.open();

  for (int i = 0; i < REPOSITORIES.length; i++) {
      MavenSpider spider = new MavenSpider(indexServiceTracker);
      spider.setRepositoryUrl(REPOSITORIES[i]);
      spider.setJarFilePopulators(POPULATORS);

  Thread thread = new Thread(spider);
      thread.start();
  }

  public void stop(BundleContext context) throws Exception {
      for (int i = 0; i < spiders.length; i++) {
          spiders[i].stop();
      }

      indexServiceTracker.close();
  }
}
```

SpiderActivator 的主要工作是为每个将被爬取的 Maven 仓库（在此示例中为一个人工仓库）创建一个 MavenSpider 实例。但首先，它会创建一个服务追踪器来跟踪索引服务。ServiceTracker 的构造函数接受三个参数：

- bundle 上下文
- 要追踪的服务名称
- 可选的服务追踪器自定义器（org.osgi.util.tracker.ServiceTrackerCustomizer）

由于我们需要跟踪索引服务，我们传入 bundle 上下文和 IndexService 接口的完全限定名。

至于第三个参数，ServiceTrackerCustomizer 是一个奇怪的小接口，它允许我们挂钩到服务追踪器，以监控服务何时被添加、删除或修改。不过，我们不需要服务追踪器自定义器——因此我们将传入一个 null 服务追踪器自定义器。

激活器做的最后一件事是为每个仓库创建一个 MavenSpider 实例并派遣它们去爬取。这样 start() 方法就可以在不等待爬虫的情况下完成（Maven 仓库很大——可能需要一段时间）。SpiderActivator 为每个 spider 启动一个线程来进行爬取。

## 请不要爬取 Biblio

爬取仓库的后果是，spider 会产生大量流量。Maven 仓库旨在处理对 Java 库的偶尔请求，但可能无法应对我们 spider 发起的大量请求。

请做个好公民，不要将 spider 配置为爬取 |Biblio 中央仓库或其他你没有明确权限爬取的仓库。或者更好的做法是，设置一个本地仓库，并将 spider bundle 配置为爬取它。

spider bundle 几乎完成了。剩下要做的唯一事情是通过在 BND 指令文件中添加一行，将 SpiderActivator 注册为 bundle 的激活器：

```
Download file: dwm/spider/osgi.bnd
Bundle-Activator: dwm.spider.internal.SpiderActivator
```

bundle 的所有部分都已就位。我们几乎准备好构建和部署 spider bundle，并观察它爬取仓库了。

## 部署 spider bundle

在构建 spider bundle 之前，还有一件事要做。由于 spider 直接依赖于 domain 和 index bundles 中的类和接口，我们需要确保它们位于编译时类路径中。为此，我们将使用 Pax Construct 的 pax-add-dependency 脚本。首先，我们将 domain bundle 作为依赖项添加到 spider bundle：

```
spider% pax-import-bundle -g com.dudewheresmyjar -a domain -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.spider [dwm.spider]
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] (aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.domain [dwm.domain] as dependency to
[INFO] com.dudewheresmyjar:spider:bundle:1.0.0-SNAPSHOT
```





```
[INFO] -----------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] -----------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Sat Mar 07 21:52:40 CST 2009
[INFO] Final Memory: 8M/18M
[INFO] -----------------------------------------------
[INFO]
spider%
```

然后我们将添加索引包：

```
spider% pax-import-bundle -g com.dudewheresmyjar -a index -v 1.0.0-SNAPSHOT
Scanning for projects...
[INFO] -----------------------------------------------
[INFO] Building com.dudewheresmyjar.spider [dwmj.spider]
[INFO] task-segment: (org.ops4j:maven-pax-plugin:1.4:import-bundle
(aggregator-style)
[INFO] -----------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.index [dwmj.index] as dependency to
com.dudewheresmyjar.spider:spider:bundle:1.0.0-SNAPSHOT
[INFO] -----------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] -----------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Sat Mar 07 21:53:00 CST 2009
[INFO] Final Memory: 8M/18M
[INFO] -----------------------------------------------
[INFO]
spider%
```

pax-add-dependency 脚本应该已将 domain 和 index 包作为 <dependency>s 添加到 spider 包的 pom.xml 文件中。既然 spider 包在依赖方面已就绪，让我们尝试构建它：

```
spider% mvn install
[INFO] Scanning for projects...
[INFO] -----------------------------------------------
[INFO] Building com.dudewheresmyjar.spider [dwmj.spider]
[INFO] task-segment: [install]
[INFO] -----------------------------------------------
...
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] -----------------------------------------------
[INFO] Total time: 9 seconds
[INFO] Finished at: Sat Mar 07 22:01:03 CST 2009
[INFO] Final Memory: 14M/31M
[INFO] -----------------------------------------------
[INFO]
spider%
```

太棒了！spider 包已成功构建。

现在我们准备对其进行配置并查看是否正常工作：

```
dwmj% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
```

框架已启动。

| ID | 状态 | 包 |
|---|---|---|
| 0 | 活动 | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | 活动 | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | 活动 | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | 活动 | org.ops4j.pax.logging.pax-logging-api_1.3.0 |
| 4 | 活动 | org.ops4j.pax.logging.pax-logging-service_1.3.0 |
| 5 | 活动 | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 6 | 活动 | org.compass-project.compass_2.1.1 |
| 7 | 活动 | com.dudewheresmyjar.index_1.0.0.SNAPSHOT |
| 8 | 活动 | com.dudewheresmyjar.spider_1.0.0.SNAPSHOT |

osgi>

运行 pax-provision 并使用 Equinox ss 命令后，您将看到 spider 包已安装并启动。此外，如果您执行 bundle 命令来查看 spider 包的信息...

```
osgi> bundle 8
initial@reference:file:com.dudewheresmyjar.spider_1.0.0.SNAPSHOT.jar/ [8]
Id=8, Status=ACTIVE
        Data Root: /Users/wallsc/Projects/projects/dwmj/runner/
        equinox/org.eclipse.osgi/bundles/8/data

No registered services
Services in use:
  {dwmj.index.IndexService}={service.id=24}
Exported packages
  dwmj.spider.impl; version="1.0.0.SNAPSHOT"[exported]
Imported packages
  dwmj.domain; version="1.0.0.SNAPSHOT"<initial@reference:file:
    com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [5]>
  dwmj.index; version="1.0.0.SNAPSHOT"<initial@reference:file:
    com.dudewheresmyjar.index_1.0.0.SNAPSHOT.jar/ [7]>
  javax.swing.text; version="0.0.0.<System Bundle [0]>
  javax.swing.text.html; version="0.0.0.<System Bundle [0]>
  javax.xml.parsers; version="0.0.0.<System Bundle [0]>
  javax.xml.xpath; version="0.0.0.<System Bundle [0]>
  org.osgi.framework; version="1.4.0.<System Bundle [0]>
  org.osgi.util.tracker; version="1.3.3.<System Bundle [0]>
  org.w3c.dom; version="0.0.0.<System Bundle [0]>

No fragment bundles
Named class space
  com.dudewheresmyjar.spider; bundle-version="1.0.0.SNAPSHOT"[provided]
No required bundles
osgi>
```

...您将发现 spider 包使用名为 dwmj.index.IndexService 的服务（请查看“Services in use:”标题下方）。另外，如果您等待一两秒，您将看到 spider 在 Maven 仓库中查找 JAR 文件时与索引服务进行交互。

最后，作为索引服务正在代表 spider 索引 JAR 文件的又一证据，请前往索引目录（Unix 上可能是 /tmp/duelindex，Windows 上可能是 c:\temp\duelindex）查看。该目录包含构成 Lucene 索引的一组文件。在 spider 运行期间，文件的选择和大小会波动，表明新条目正在写入索引。

在本章中，我们开发了应用程序的两个核心包。索引包发布了一个服务，消费者可以通过该服务在索引中添加和搜索 JAR 文件条目。spider 包是索引服务的一个此类消费者，它爬取 Maven 仓库并将其发现的内容提交给索引服务进行索引。

当我们在第 7 章“创建 Web 包”（第 129 页）中开发 Web 前端时，我们将编写一些代码来搜索该索引。但在到达那里之前，让我们倒回项目，看看 Spring Dynamic Modules for OSGi（Spring-DM）如何将基于 POJO 的编程模型引入 OSGi，简化我们迄今编写的部分 OSGi 样板代码。

# 第二部分

## Spring Dynamic Modules 和 Web 包

## Spring 和 OSGi

我们在 *伙计，我的 JAR 在哪里？* 应用程序方面取得了很大进展。在上一章中，我们开发了应用程序的大部分功能。我们创建了索引包，该包将服务发布到 OSGi 服务注册表。并且我们从爬取 Maven 仓库以查找 JAR 文件的 spider 包中消费了该服务。

看起来我们已准备好大部分组件，剩下的唯一工作就是构建 Web 前端以向用户展示应用程序。

但首先，让我们思考一下发布和消费服务时不得不做什么。发布索引服务并不算太糟糕——我们不得不创建一个包激活器，但至少我们与 OSGi API 的工作仅限于激活器类。然而，如果你和我一样，在编写处理 ServiceTracker 以查找索引服务的 MavenSpider 类时，可能会觉得有点别扭。

要是有办法将我们的应用程序代码编写为 POJO，然后声明它们要消费或发布为 OSGi 服务，那该多好。

在本章中，我们将看到如何使用 Spring Dynamic Modules for OSGi（Spring-DM）来消除我们用于发布和消费服务的所有 OSGi 特定代码。同时，我们将把 Spring Framework 的全部功能带到 OSGi。与上一章中针对 OSGi API 进行编程不同，这次我们将 *声明* Spring bean 为 OSGi 服务，并将服务注入到其他 bean 中。

### 原生 OSGi 服务与 Spring-DM

如您在本章中将看到的，Spring-DM 大大简化了使用 OSGi 服务的工作。但这并不意味着我们通过 OSGi API 原生管理服务的练习是浪费时间。经历过这一过程后，您将能够理解任何以这种方式使用服务的包。并且您将能够充分欣赏 Spring-DM 所提供的内容。

## 6.1 Spring-DM 简介

除非你与世隔绝或经历过某种多年的独居禁闭练习，否则你可能听说过 Spring Framework。你甚至可能参与过一两个基于 Spring 的项目。Spring 对企业 Java 开发产生了巨大影响，这是事实。

Spring 为任何应用程序带来了很多好处，包括：

- Spring 对依赖注入的支持促进了应用程序对象的松耦合和高可测试性。
- Spring 对面向切面编程的支持为开发人员提供了将事务、安全性和缓存等横切关注点与核心应用程序代码分离的机会。
- Spring 使使用 JDBC 和其他持久性框架（如 Hibernate、JPA 和 iBATIS）进行数据持久性变得容易。
- Spring 支持使用多种远程处理选项（包括 RMI、Hessian、Burlap 和 Web 服务）以声明方式创建和消费远程服务。
- Spring 将 POJO 与企业 Java 堆栈的许多部分（包括 Enterprise JavaBeans (EJB)、Java Messaging Service (JMS)、Java Naming and Directory Interface (JNDI) 和 JavaMail）进行了清晰集成。
- Spring 为构建 Web 应用程序提供了一个非常简单但功能强大的 MVC 框架。
- 而且 Spring 提供的远不止我在此能列举的那么多。





## 了解 Spring Framework

本章将重点介绍 Spring-DM，它是 Spring Framework 的一个 OSGi 扩展。我假设你已经熟悉 Spring，因此不会详细介绍如何在 Spring 应用上下文中声明和装配 bean。不过，如果你需要更多 Spring 入门知识，市面上有很多优秀的书籍可供参考，包括我个人最喜欢的：Spring in Action, Second Edition (Wal07)。

虽然在特定应用中使用 Spring 的每个部分不太常见，但在任何应用中，你很可能都能找到 Spring 某个子集的用武之地。

## OSGi 与 Spring 的协同作用

Spring 与 OSGi 都能为对方提供很多价值。

Spring 能做很多事情，但其核心是一个通过依赖注入和面向接口设计来促进松耦合的框架。然而，尽管 Spring 的依赖注入在很大程度上解耦了应用对象，但它对应用模块的支持却很少。

与此同时，正如我们已经看到的，OSGi 非常适合将应用拆分为多个模块。但在发布和消费服务方面，OSGi 显得有些笨拙。而且 OSGi 对在 bundle 内部装配对象一无所提供。

Spring-DM 是 OSGi 对模块化的支持与 Spring 依赖注入模型的融合。使用 Spring-DM，我们不仅能在 bundle 内部装配对象，还能声明式地发布和消费 OSGi 服务。而且，因为它是 Spring，在开发 OSGi 应用时，我们可以充分利用 Spring 的全部功能。

## Spring-DM 扩展器

Spring-DM 的核心是 Spring-DM 扩展器。Spring-DM 扩展器的使命是监视其他 bundle 的启动，

## Joe 问道...

## OSGi 声明式服务或 iPOJO 怎么样？

在声明 OSGi 服务方面，Spring-DM 并非唯一选择。除了 Spring-DM 之外，声明式服务还有至少另外两种选择。其中一种名为 Declarative Services（简称 DS），是 OSGi Compendium 规范（第 112 节）的一部分。另一种是 Apache Felix 项目的一部分，名为 iPOJO。

DS 和 iPOJO 并无本质缺陷。两者各有优点，在任何 OSGi 项目中都值得考虑。然而，尽管 DS 和 iPOJO 专注于声明服务，Spring-DM 还为构成服务的 bean 之间提供了依赖注入。不仅如此，Spring-DM 还将 Spring 及其相关项目的全部功能带到了 OSGi 领域。如果你想在 OSGi 项目中利用 Spring 的其他特性，那么我推荐使用 Spring-DM，而不是其他选项。

如果这些 bundle 是 Spring-enabled 的，它将为它们创建一个 Spring 应用上下文。这里，Spring-enabled 是指 bundle 包含一个或多个 Spring 上下文定义文件。

默认情况下，Spring-DM 扩展器会在 META-INF/spring 目录中查找 Spring 上下文定义文件。它假设该文件夹中的所有 XML 文件都是 Spring 上下文定义文件，并将使用这些文件在 bundle 的 Spring 应用上下文中创建 bean。

如下一页的图 6.1 所示，Spring-DM 扩展器为每个 Spring-enabled bundle 创建一个独立的 Spring 应用上下文。这意味着一个 bundle 中的 bean 无法访问任何其他 bundle 中的 bean。这与 OSGi 倡导的封装一致。

## 设置 Spring-DM

Spring-DM 以少量 OSGi bundle 的形式分发，其中包含 Spring-DM 扩展器的 bundle。

![](img/1e753e1355d8d3dca5fccacb660e00a3_113_0.png)

图 6.1: Spring-DM 的 <osgix:cm-properties> 从 OSGi 配置管理服务中提取配置详细信息，并使其可供 Spring 的属性占位符功能使用。

## 移动 Spring 上下文文件

如果你不想将 Spring 上下文定义文件放在 META-INF/spring 下，也可以。但你需要通过在清单中提供 Spring-Context: 头来告诉 Spring-DM 它们在哪里（因为我们使用 Pax Construct，所以是通过 osgi.bnd 实现的）。

例如，如果你希望将它们放在 bundle JAR 根目录下名为 spring-config 的目录中，则将以下内容添加到 bundle 的 META-INF/MANIFEST.MF 文件中：

```
Spring-Context: spring-config/*.xml
```

或者，如果你愿意，可以明确列出用于定义 Spring 上下文的 XML 文件：

```
Spring-Context: spring-config/some-beans.xml \
spring-config/some-more-beans.xml
```

要开始使用 Spring-DM，我们需要将这些 bundle 添加到项目中：

```
dmjs% pax-import-bundle -g org.springframework.osgi -a spring-osgi-extender \
-v 1.2.0 -DimportTransitive -DwidenScope
[INFO] Scanning for projects...
...
[INFO]
[INFO] -----------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] -----------------------------------------------------
[INFO] Total time: 8 seconds
[INFO] Finished at: Fri Mar 20 15:33:34 CDT 2009
[INFO] Final Memory: 9M/18M
[INFO] -----------------------------------------------------
dmjs%
```

在这里，我们要求 Pax Construct 将 Spring-DM 扩展器 bundle 的 1.2.0 版本（其 group ID 为 org.springframework.osgi，artifact ID 为 org.springframework.osgi.extender）添加到项目中。除了 Spring-DM 扩展器 bundle 本身之外，我们还要求 pax-import-bundle 拉入传递依赖项（-DimportTransitive），并将所有编译和运行时依赖项视为潜在 bundle（-DwidenScope）。

Spring-DM bundle 现已就位，准备帮助我们声明式地发布索引服务。

## 6.2 声明服务

在 Spring-DM 中声明服务的第一步是在 Spring 应用上下文中装配一个 bean。在 Spring 中，bean 是由 Spring Framework 实例化和管理的任何对象（不一定是 JavaBean）。配置 Spring 创建的 bean 的常见方法是在 XML 文件中定义 Spring 应用上下文。例如，考虑这个 Spring 配置 XML（index-context.xml），我们将使用它为索引服务 bundle 定义应用上下文：

```
dmjs% dmjs/index/src/main/resources/META-INF/spring/index-context.xml
```

```
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:compass="http://www.compass-project.org/schema/compass-core-config"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
       http://www.compass-project.org/schema/compass-core-config
       http://www.compass-project.org/schema/spring-compass-config-2.0.xsd">
  <bean id="indexService"
        class="dmjs.index.internal.IndexServiceImpl">
    <constructor-arg ref="compass" />
  </bean>
</beans>
```

```
<compass:compass name="compass" >
<compass:connection>
<compass:file path="/tmp/dukeindex" />
</compass:connection>
<compass:mappings>
<compass:class name="wdmj.domain.JarFile"/>
</compass:mappings>
</compass:compass>
<compass:session id="compassSession" />
</beans:beans>
```

这里我们声明了两个 bean。第一个是用 `<bean>` 元素定义的。这个 bean 告诉 Spring 创建 IndexServiceImpl 的一个实例，并为其指定 ID 为 indexService。这个 bean 特别有趣的地方在于，我们告诉 Spring 通过调用单参数构造函数并传入另一个 bean 的引用来实例化它。具体来说，Spring 应该使用 ID 为 compass 的 bean 的引用来构建 IndexServiceImpl。

这就引出了第二个 bean。我们没有使用通用的 `<bean>` 元素来声明 `compass` bean，而是使用 Compass 库提供的 Compass 特定配置命名空间中的元素。最终，此声明创建了一个 org.compass.core.Compass 类型的 bean，适合作为 IndexServiceImpl 构造函数的第一个参数。

如前所述，Spring-DM 通过读取 META-INF/spring 目录中的所有 XML 文件来创建应用上下文。由于我们使用 Maven 构建 bundle，因此需要将 index-context.xml 放在 Index bundle 项目的 src/main/resources/META-INF/spring 目录中。

但它不会孤单。除了核心 Spring 配置文件之外，我们还将创建一个单独的 Spring 配置文件（index-osgi.xml），告诉 Spring-DM 将 IndexService bean 发布到 OSGi 服务注册表中：

下载 wdmj/index/src/main/resources/META-INF/spring/index-osgi.xml

```
<beans:beans xmlns="http://www.springframework.org/schema/osgi"
xmlns:beans="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://www.springframework.org/schema/osgi
http://www.springframework.org/schema/osgi/spring-osgi.xsd
http://www.springframework.org/schema/beans
http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">
<service ref="indexService"
interface="wdmj.index.IndexService" />
</beans:beans>
```





## 将 Spring-DM 与 Java 1.4 配合使用

在 Spring-DM 中，来自不同应用上下文的 Bean 经常需要并发交互。为避免在从应用上下文请求 Bean 时发生死锁，Spring-DM 需要并发集合。Java 1.5 及更高版本原生提供并发集合。但 Java 1.4 不提供。

要为 Java 1.4 添加并发集合类，你需要添加 Backport bundle。首先，由于中央 Maven 仓库中的 Backport 库不是 OSGi 就绪的 bundle，你需要添加 Spring-DM 仓库：

```
dwmjs% pax-add-repository -i spring-osgi -u \
https://s3.amazonaws.com/maven.springframework.org/osgi \
--snapshots
```

然后将 Backport bundle 导入项目：

```
dwmjs% pax-import-bundle -g org.springframework.osgi -a \
backport-util-concurrent-osgi -v 3.0-SNAPSHOT -- \
"-DimportPackage=sun.misc,resolution:=optional," \
...
dwmjs%
```

为将 OSGi 特定配置与通用 Bean 定义分开，我将此服务声明放在了单独的配置文件中。<service> 元素声明 ref= 属性引用的 Bean 应使用 interface= 属性指定的接口发布到 OSGi 服务注册表。在此例中，是我们在 index-context.xml 中声明的索引服务 Bean，它应使用 dwmjs.index.IndexService 接口发布。

仅需这简单的 Spring 配置，即可将索引服务 Bean 声明为 OSGi 服务。你无疑已经注意到，这比使用 bundle activator 以编程方式发布它更简单。所有直接使用 OSGi API 的麻烦都消失了，取而代之的是 Spring 应用上下文配置文件中的一个简单条目。

说到不必处理 OSGi API，我们不再需要索引 bundle 的 activator 了。我们之前只需要它来创建和发布索引服务。

但既然 Spring-DM 现在为我们处理了这些，我们可以删除它：

```
dwmjs% cd index
index% rm src/main/java/dwmj/index/internal/IndexServiceActivator.java
index%
```

我们还需要从 osgi.bnd 文件中删除 Bundle-Activator 条目。

现在我们已将 bundle activator 替换为 Spring-DM 服务声明，让我们重新构建索引服务...

```
index% mvn install
[INFO] Scanning for projects...
...
--------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
--------------------------------------------------
[INFO]
[INFO] Total time: 7 seconds
[INFO] Finished at: Fri Mar 20 15:47:34 CDT 2009
[INFO] Final Memory: 13M/31M
--------------------------------------------------
[INFO]
index%
```

... 然后对其进行配置：

```
index% cd ..
dwmjs% pax-provision
[INFO] Scanning for projects...
...
Caused by: java.lang.ClassNotFoundException:
org.compass.core.config.binding.metadata.AsmMetaDataReader
not found from bundle [com.dudewheresmyjar.index]
...
osgi>
```

哎呀！看来我们的索引 bundle 启动时遇到了一点小麻烦。

现在我们使用 Compass 的 Spring 配置命名空间，我们的 bundle 需要导入一些当前未导入的包。但等等——索引服务在某种程度上已经在使用 Compass，而我们之前从未需要导入任何 Compass 包。为什么现在必须导入 Compass 包了？

答案有点不明显。如你所记得，我们的构建使用 BND 工具从 osgi.bnd 文件生成 MANIFEST.MF 文件。当我们之前在 bundle activator 中以编程方式使用 Compass 时，BND 能够通过分析 activator 和服务类来确定需要导入哪些包。但现在 activator 类已不存在，我们在 Spring 配置文件中声明了大部分 Compass 相关内容。

不幸的是，BND 在整理其导入包列表时不会分析 Spring 配置文件。因此，我们需要自己将这些导入添加到 osgi.bnd 中：

```
Import-Package: * , \
org.compass.core.engine.naming, \
org.compass.core.executor.concurrent, \
org.compass.core.cache.first, \
org.compass.core.lucene.engine.analyzer, \
org.compass.core.lucene.engine.optimizer, \
org.compass.core.transaction, \
org.apache.lucene.index, \
org.apache.lucene, \
org.apache.lucene.document, \
org.apache.lucene.queryParser, \
org.apache.lucene.search, \
org.apache.lucene.store, \
org.compass.core.util, \
org.compass.core.config.binding.metadata, \
org.compass.core.json.impl.converter
```

导入列表中的第一项是 * ，它告诉 BND 导入在分析 Java 类时找到的所有包——这是默认的导入行为。其后的是 Compass 所需的包。¹

```
dwmjs% pax-provision
[INFO] Scanning for projects...
...
Caused by: java.lang.NoClassDefFoundError:
org/springframework/transaction/PlatformTransactionManager
...
osgi>
```

我们还有一个障碍需要克服。看来 Spring 无法创建 compass bean，因为它找不到 org.springframework.transaction.PlatformTransactionManager。什么？Spring 连它自己的类都找不到？

事实证明，PlatformTransactionManager 位于与我们已安装的 Spring bundle 分开的 bundle 中。要解决这个问题，我们需要将 Spring 的事务支持 bundle 添加到项目中。

1. 我通过繁琐的试错过程找出了所需的包。我省去了你逐步演习的麻烦。但如果你想亲自尝试，可以从导入 org.compass.core.engine.naming 开始——这是包含我们遇到的 ClassNotFoundException 所涉类的包——然后从那里顺着线索查找。

dwmjs% pax-import-bundle -g org.springframework -a spring-tx -v 2.5.6
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] -aggregator-style
------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Spring Framework: Transaction to
com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] ----------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
------------------------------------------------------------
[INFO] ----------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 15:54:07 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ----------------------------------------------------------------
dwmjs%

有了 Spring 事务支持 bundle，让我们再次尝试配置所有 bundle：

```
dwmjs% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
```

Framework is launched.

| id | 状态 | Bundle |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | ACTIVE | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | ACTIVE | org.eclipse.osgi.services_3.1.200.v20070605 |
| 3 | ACTIVE | org.ops4j.pax.logging.pax-logging-api_1.3.0 |
| 4 | ACTIVE | org.ops4j.pax.logging.pax-logging-service_1.3.0 |
| 5 | ACTIVE | org.springframework.osgi.extender_1.2.0 |
| 6 | ACTIVE | org.springframework.osgi.core_1.2.0 |
| 7 | ACTIVE | org.springframework.osgi.io_1.2.0 |
| 8 | ACTIVE | com.mchange.slf4j.api.apache.commons.logging_1.5.0 |
| 9 | ACTIVE | com.springsource.slf4j.api_1.5.0<br>Fragments=10 |
| 10 | RESOLVED | com.springsource.slf4j.log4j_1.5.0<br>Master=9 |
| 11 | ACTIVE | org.springframework.aop_2.5.6 |
| 12 | ACTIVE | org.springframework.beans_2.5.6 |
| 13 | ACTIVE | org.springframework.context_2.5.6 |
| 14 | ACTIVE | org.springframework.core_2.5.6 |
| 15 | ACTIVE | org.springframework.test_2.5.6 |
| 16 | ACTIVE | org.springframework.aopalliance_1.0.0 |
| 17 | ACTIVE | org.springframework.transaction_2.5.6 |
| 18 | ACTIVE | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 19 | ACTIVE | org.compass-project.compass_2.1.1 |
| 20 | ACTIVE | com.dudewheresmyjar.index_1.0.0.SNAPSHOT |
| 21 | ACTIVE | com.dudewheresmyjar.spider_1.0.0.SNAPSHOT |

osgi>

目前为止一切顺利。那次没有抛出异常，所有 bundle 都处于活动状态。让我们使用 bundle 命令深入了解索引 bundle，看看它是否正在发布索引服务：

```
osgi> bundle 20
initial@reference:file:com.dudewheresmyjar.index_1.0.0.SNAPSHOT.jar/ [20]
ID=20, Status=ACTIVE Data Root=/Users/wallsc/Projects/projects/dwmjs/runner/equinox/org.eclipse.osgi/bundles/20/data
Registered Services
▶ {dwmj.index.IndexService}=[org.springframework.osgi.bean.name=indexService,
▶ Bundle-SymbolicName=com.dudewheresmyjar.index,
Bundle-Version=1.0.0.SNAPSHOT, service.id=26}
{org.springframework.osgi.context.DelegateExecutionOsgiBundleApplicationContext,
org.springframework.osgi.context.ConfigurableOsgiBundleApplicationContext,
org.springframework.context.ConfigurableApplicationContext,
org.springframework.context.ApplicationContext,
org.springframework.context.Lifecycle,
org.springframework.beans.factory.ListableBeanFactory,
org.springframework.beans.factory.HierarchicalBeanFactory,
org.springframework.context.MessageSource,
org.springframework.context.ApplicationEventPublisher,
org.springframework.core.io.support.ResourcePatternResolver,
org.springframework.beans.factory.BeanFactory,
org.springframework.core.io.ResourceLoader,
org.springframework.beans.factory.DisposableBean}=
(org.springframework.context.service.name=com.dudewheresmyjar.index,
Bundle-SymbolicName=com.dudewheresmyjar.index,
Bundle-Version=1.0.0.SNAPSHOT, service.id=27)
...
osgi>
```

看来这奏效了，Registered Services 标题下的第一个条目就是证明。请注意，服务有大量信息，包括其发布所使用的接口、发布服务的 bundle 以及提供服务的 Spring bean。

你可能注意到 Registered Services 下还有另一个条目——那是从哪里来的？除了使用 <service> 元素声明的服务外，Spring-DM 还将 Spring 应用上下文作为服务发布。并且，它是在一个



## 如何不将 Spring 上下文发布为服务

如果你不希望某个 bundle 的 Spring 上下文被发布为服务，则需要通过 Spring-Context: 头部说明：Spring-Context: META-INF/spring/*.xml;publish-context:=false 通过将 publish-context 指令设置为 false，我们要求 Spring-DM 加载 META-INF/spring 中的 XML 文件来初始化 Spring 上下文，但不要将该上下文发布到 OSGi 服务注册表中。

一打接口，你可以使用其中任何一个来检索 bundle 的 Spring 上下文。

既然我们已经将 index bundle 转换为使用 Spring-DM，现在让我们把注意力转向 spider bundle，看看 Spring-DM 是否能帮助我们消除所有编写用于消费 index 服务的代码。

## 6.3 将服务注入消费者

还记得吗，消费服务比发布服务要复杂得多。服务消费者必须小心处理服务的传递性，以确保它不会尝试使用已经消失或已被新版本替换的服务。所有这些服务管理工作都导致 spider bundle 的激活器和 spider 实现类中出现了大量代码。

Spring-DM 能够消除我们 index bundle 中的 OSGi 特定代码。它能对 spider bundle 做同样的事吗？当然可以！事实上，你很快就会发现，使用 Spring-DM 消费服务与发布服务并无太大区别。

首先... 与 index bundle 一样，我们不再需要 spider bundle 的 bundle 激活器。那么，我们直接把它删掉：

```
dwmj% cd spider
spider% rm src/main/java/dwmj/spider/impl/SpiderActivator.java
```

别忘了也从 osgi.bnd 中移除 Bundle-Activator: 条目。

既然 spider 的 bundle 激活器已经不存在了，我们就不再有办法给 MavenSpider 提供一个服务追踪器来查找 index 服务。但这没关系，因为我们不是要给 MavenSpider 提供获取 index 服务的方式，而是要将 index 服务注入到 MavenSpider 中：

```
Download dwmj/spider/src/main/java/dwmj/spider/internal/MavenSpider.java

public class MavenSpider {
  private static final Logger LOGGER = Logger.getLogger("MavenSpider");
  private JarFilePopulator[] jarFilePopulators = new JarFilePopulator[0] {};
  private String repositoryUrl;
  private boolean active = true;
  private IndexService indexService;

  public MavenSpider(IndexService indexService) {
    this.indexService = indexService;
  }
}
```

我们用一个对 IndexService 的引用替换了 ServiceTracker。实际上，我们将向 MavenSpider 注入 index 服务的代理（它会自动处理服务的瞬态特性）。但就所有实际目的而言，你可以假装它就是真正的服务——MavenSpider 感知不到区别。

请注意，MavenSpider 不再实现 java.lang.Runnable。最初，我们必须在单独的线程中启动 MavenSpider，以免它阻塞 spider bundle 的启动。但现在 Spring 将启动 MavenSpider，因此它不再需要实现 Runnable。

为了让 MavenSpider 准备好使用 Spring-DM，我们还需要做一个小调整。既然我们正在将 IndexService 引用注入 MavenSpider，我们需要修改它，使其直接使用 IndexService，而不是尝试从 ServiceTracker 中查找它。以前，MavenSpider 中有一段类似这样的代码：

```
Download dwmj/spider/src/main/java/dwmj/spider/internal/MavenSpider.java

if (jarFile.isEnabled()) {
  IndexService indexService =
      (IndexService) IndexServiceTracker.getService();

  if(indexService != null) {
    indexService.addJarFile(jarFile);
  }
}
```

但既然 ServiceTracker 已不存在，这就简单多了：

```
if (jarFile.isIndexable()) {
  IndexService.addJarFile(jarFile);
}
```

太棒了！我们已经成功将 MavenSpider 转换为 POJO，消除了所有 OSGi API 的痕迹。为了完成 spider bundle 向 Spring-DM 的转换，我们需要将 MavenSpider 配置为 Spring bean，并向其注入对 index 服务的引用。首先，我们将配置对 index 服务的引用：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans:beans xmlns="http://www.springframework.org/schema/osgi"
  xmlns:beans="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/osgi
  http://www.springframework.org/schema/osgi/spring-osgi.xsd
  http://www.springframework.org/schema/beans
  http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">

  <reference id="indexService"
    interface="dwmj.index.IndexService" />

</beans:beans>
```

<reference> 元素与 <service> 元素并无太大区别，只是方向相反。interface= 属性告诉 Spring 使用 dwmj.index.IndexService 接口从 OSGi 服务注册表中查找服务。id= 属性实际上是 <service> 元素 ref= 属性的另一面——但与引用另一个 Spring bean 不同，id= 属性为 index 服务代理提供一个名称，以便我们可以将其注入到 MavenSpider 中。

说到将 index 服务注入 MavenSpider，让我们来配置 spider bean：

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/beans
  http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">

  <bean class="dwmj.spider.internal.MavenSpider"
    init-method="run" destroy-method="stop">
    <constructor-arg ref="indexService" />
    <property name="repositoryUrl" value="http://repo2.maven.org/maven2/" />
    <property name="jarFilePopulators">
      <list>
        <bean class="dwmj.spider.internal.PomBasedJarFilePopulator" />
        <bean class="dwmj.spider.internal.JarContentBasedJarFilePopulator" />
      </list>
    </property>
  </bean>
</beans>
```

第三个 <constructor-arg> 在构建 MavenSpider 时将名为 indexService 的 bean 注入其中。构建完成后，Spring 将通过调用 run() 方法启动 spider，如 <bean> 元素的 init-method= 属性所示。之后，当 Spring 上下文关闭（即 bundle 停止时），Spring 将调用 stop() 方法停止 spider，如 destroy-method= 属性所示。

spider bundle 现在已经从一个 Java 代码中到处都是 OSGi API 片段的 bundle，转变为一个包含由 Spring 管理的简单 POJO 的 bundle。在继续之前，还有一件事要做……让我们构建 spider bundle 并看看它是否能正常工作。首先，构建……

```
spider% mvn install
[INFO] Scanning for projects...
...
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 7 seconds
[INFO] Finished at: Fri Mar 20 18:00:13 CDT 2009
[INFO] Final Memory: 14M/31M
[INFO] --------------------------------------------------------------
spider%
```

……然后进行部署：

```
spider% cd ..
dwmj% pax-provision
[INFO] Scanning for projects...
...
osgi> ss
Framework is launched.
```

## Joe 问道...

### 如果服务不可用怎么办？

当我们使用 <reference> 元素来消费 index 服务时，我们假设该服务随时可用。但如果它不可用呢？

默认情况下，Spring-DM 会等待五分钟，直到服务可用，之后才会抛出未检查的 ServiceUnavailableException。如果你想更改超时时间，有两种选择。

首先，你可以在 <reference> 元素上设置 timeout= 属性，以按引用调整超时时间：

```xml
<reference id="indexService"
  interface="com.dudewheresmyjar.index.IndexService"
  timeout="60000"/>
```

或者，你可以通过在 XML 文件根元素上设置 osgi:default-timeout= 来更改默认超时值：

```xml
<beans xmlns="http://www.springframework.org/schema/osgi"
  xmlns:osgi="http://www.springframework.org/schema/osgi"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/osgi
  http://www.springframework.org/schema/osgi/spring-osgi.xsd
  http://www.springframework.org/schema/beans
  http://www.springframework.org/schema/beans/spring-beans.xsd"
  osgi:default-timeout="60000">
  <reference id="indexService"
    interface="com.dudewheresmyjar.index.IndexService" />
</beans>
```



| id | 状态 | 包 |
|:---|:---|:---|
| 0 | 活动 | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | 活动 | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | 活动 | org.eclipse.osgi.services_3.1.2.v2007060605 |
| 3 | 活动 | org.osgi:javax.logging.pax.logging-api_1.3.0 |
| 4 | 活动 | org.ops4j.pax.logging.pax-logging-service_1.3.0 |
| 5 | 活动 | org.springframework.osgi.extender_1.2.0 |
| 6 | 活动 | org.springframework.framework.osgi.core_1.2.0 |
| 7 | 活动 | org.springframework.osgi.io_1.2.0 |
| 8 | 活动 | com.dudewheresmyjar.osgi.apache.commons.logging_1.5.0 |
| 9 | 活动 | com.dudewheresmyjar.osgi.slf4j.api_1.5.0 |
| | | Fragments=10 |
| 10 | 已解析 | com.springsource.slf4j.log4j_1.5.0 |
| | | Master=9 |
| 11 | 活动 | org.springframework.aop_2.5.6 |
| 12 | 活动 | org.springframework.beans_2.5.6 |
| 13 | 活动 | org.springframework.context_2.5.6 |
| 14 | 活动 | org.springframework.core_2.5.6 |
| 15 | 活动 | org.springframework.test_2.5.6 |
| 16 | 活动 | com.dudewheresmyjar.org.apache.commons.alliance_1.0.0 |
| 17 | 活动 | org.springframework.transaction_2.5.6 |
| 18 | 活动 | com.dudewheresmyjar.domain_1.0.0.SNAPSHOT |
| 19 | 活动 | org.compass-project.compass_2.1.1 |
| 20 | 活动 | com.dudewheresmyjar.index_1.0.0.SNAPSHOT |
| 21 | 活动 | com.dudewheresmyjar.spider_1.0.0.SNAPSHOT |

到目前为止，一切顺利。没有抛出异常，一切似乎都在正常工作。让我们检查一下爬虫包，确保它正在使用索引服务：

```
osgi> bundle 21
initial@reference:file:com.dudewheresmyjar.spider_1.0.0.SNAPSHOT.jar/ [21]
Id=21, Status=ACTIVE      Data Root=/Users/wallsc/Projects/projects/dwjms/runner/
        equinox/org.eclipse.osgi/bundles/21/data
No registered services.
Services in use:
{org.springframework.beans.factory.xml.NamespaceHandlerResolver}={service.id=24}
{org.xml.sax.EntityResolver}={service.id=25}
{dwmj.index.IndexService}={org.springframework.osgi.bean.name=indexService,
        Bundle-SymbolicName=com.dudewheresmyjar.index, Bundle-Version=1.0.0.SNAPSHOT,
        service.id=26}
Exported packages
dwmj.spider.impl; version="1.0.0.SNAPSHOT"[exported]
Imported packages
dwmj.domain; version="1.0.0.SNAPSHOT"<initial@reference:file:
        com.dudewheresmyjar.domain_1.0.0.SNAPSHOT.jar/ [18]>
dwmj.index; version="1.0.0.SNAPSHOT"<initial@reference:file:
        com.dudewheresmyjar.index_1.0.0.SNAPSHOT.jar/ [20]>
javax.swing.text; version="0.0.0"<System Bundle [0]>
javax.swing.text.html; version="0.0.0"<System Bundle [0]>
javax.xml.parsers; version="0.0.0"<System Bundle [0]>
javax.xml.xpath; version="0.0.0"<System Bundle [0]>
org.w3c.dom; version="0.0.0"<System Bundle [0]>
No fragment bundles
Named class space
com.dudewheresmyjar.spider; bundle-version="1.0.0.SNAPSHOT"[provided]
No required bundles
osgi>
```

## Spring-DM 将成为 OSGi 规范的一部分

在撰写本文时，OSGi 4.2 规范的草案已可用。该规范中包含 RFC 124：OSGi 组件模型。它通常被称为 Blueprint 服务。

关于 Blueprint 服务 curious 的地方在于，它看起来惊人地像 Spring-DM。少数名称和术语已更改，但大部分情况下，Blueprint 服务就是 Spring-DM。任何仔细查看规范的人都不应对此感到惊讶——该规范由 SpringSource 的员工编写，SpringSource 是 Spring Framework 和 Spring-DM 背后的公司。

有关 Blueprint 服务与 Spring-DM 对比的更多信息，请参见第 216 页的附录 C。

事情就是这样。在“正在使用的服务：”标题下的第三个条目告诉我们，爬虫包正在使用索引服务——多亏了 Spring-DM 和 <reference> 元素。

到此为止，我们已经两次开发了“Dude, Where's My JAR?”应用程序的所有包：一次使用核心 OSGi API，一次使用 Spring-DM。在继续之前，让我们花点时间回顾一下 Spring-DM 为我们做了什么。

没有 Spring-DM，服务的发布和消费都需要直接编写 OSGi API。在这两种情况下，我们都必须编写一个激活器类，以便在 OSGi 服务注册表中注册或检索服务。另一方面，使用 Spring-DM，我们能够以声明方式发布和消费服务，无需直接与 OSGi API 交互。

现在我们准备为这个应用程序添加界面了。在下一章中，我们将开发应用程序的 Web 前端。

## 创建 Web 包

到目前为止，我们创建的所有模块都是基本的普通 OSGi 包。它们都是带有 MANIFEST.MF 中一些额外元数据的 JAR 文件，用于指导 OSGi 框架进行部署和启动。在某些情况下，它们会发布和/或消费服务。

现在当我们开始为应用程序添加界面时，我们将创建一种不同类型的 OSGi 包。在本章中，我们将构建一个 Web 包——一个看起来像 WAR 文件的包（或者说是一个看起来像包的 WAR 文件？）。

但在构建 Web 包之前，首要任务是为其设置运行环境。让我们先向 OSGi 框架添加 Web 服务器功能。

## 7.1 组装 Web 服务器

如果我们要构建一个普通的 Java Web 应用程序，可能会将应用程序部署到 Web 容器中，例如几乎每个 Java 应用服务器都包含的容器。但我们正在构建 OSGi Web 应用程序，所以事情会有点不同。我们不是将应用程序部署到 Web 容器中，而是将 Web 容器安装到我们的应用程序中——或者更准确地说，我们将在 OSGi 框架中与应用程序一起部署 Web 容器。

在 OSGi 中安装 Web 容器时，我们有两种选择：Tomcat 和 Jetty。让我们看看如何组装一小组包，以构建一个 OSGi 就绪的 Web 应用服务器。

### 安装 Tomcat 包

Tomcat 无疑是最流行的 Java Web 应用服务器之一。因此，如果你想用它来托管 Web 应用程序，也不足为奇。不幸的是，构成 Tomcat 服务器的 JAR 文件并非现成适用于 OSGi。也就是说，它们不是 OSGi 包，因此我们无法在 OSGi 上下文中使用它们。

但我们不会让这阻止我们。

在这个看似阴暗的 Tomcat-in-OSGi 云层背后，有一线希望：Spring-DM 团队已将 Tomcat JAR 文件转换为 OSGi 包，并在 Spring-DM 包存储库中提供了它们。如果你尚未为 Java 1.4 支持将 Spring-DM 存储库添加到项目中（参见第 117 页的侧边栏），那么你现在需要添加它，才能使用 OSGi 化的 Tomcat 包。

以下是添加 Spring-DM 存储库的方法：

```
dwmjs% pax-add-repository -i spring-osgi \
? -- http://s3.amazonaws.com/maven.springframework.org/osgi \
? --Dsnapshots
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:add-repository (aggregator-style)]
[INFO]
[INFO] [pax-add-repository]
[INFO] Adding repository http://s3.amazonaws.com/maven.springframework.org/osgi to com.dudewheresmyjar.dwmj:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:25:41 CDT 2009
[INFO] Final Memory: 8M/16M
[INFO] ---------------------------------------------------
dwmjs%
```

请注意，我们已将 Spring-DM 存储库声明为 SNAPSHOT 存储库。这是因为 Spring-DM 团队从非包 JAR 转换的许多包都版本化为 SNAPSHOT 版本，以便与其非包对应物区分开来。

现在我们准备添加包。我们为 Tomcat 支持需要的第一个包是包含 servlet 引擎的包——Catalina 包。

### Spring-DM 存储库的未来

你应该知道，Spring-DM 团队将其自己的存储库称为临时存储库。这是因为 SpringSource 还有一个 Maven 存储库，其中充满了 OSGi 包，称为 SpringSource 企业包存储库* 或其昵称 BRITS（Bundle Repository in the Sky 的缩写）。

由于 Spring-DM 存储库的临时性质，Spring-DM 团队建议你使用 BRITS 而不是 Spring-DM 存储库。然而，在撰写本文时，BRITS 中仍缺少我们需要的几个包来使应用程序工作。具体来说，它缺少 Tomcat 和 Jetty 启动包。

因此，我将在示例中使用临时存储库，但建议你密切关注两个存储库，并在缺少的包在 BRITS 中可用时准备好切换。

* http://www.springsource.com/repository/app/

```
dwmjs% pax-import-bundle -g org.springframework.osgi \
?
-a catalina.osgi -v 6.0.16-SNAPSHOT
-------------------------------------------------
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
-------------------------------------------------
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] (aggregator-style)
-------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
-------------------------------------------------
[INFO] Importing Apache Catalina Container (OSGi version) to
com.dudewheresmyjar.dwmj:build:provision:pom:1.0.0-SNAPSHOT
-------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
-------------------------------------------------
[INFO]
[INFO] Total time: 6 seconds
[INFO] Finished at: Fri Mar 20 20:26:42 CDT 2009
[INFO] Final Memory: 9M/16M
-------------------------------------------------
[INFO]
dwmjs%
```

为支持 Catalina servlet 引擎，我们还需要导入包含 Java Servlet API 的包。




dwmj%$ pax-import-bundle -g org.springframework.osgi -a servlet-api.osgi \
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle] (aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Servlet API 2.5 (OSGi version) to
com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:27:34 CDT 2009
[INFO] Final Memory: 9M/16M
[INFO]
------------------------------------------------------------
dwmj%$

当我们开发应用程序的 Web 部分时，将使用 JSP 来开发视图。因此，我们还需要添加 Jasper，即 Tomcat 的 JSP 引擎：

dwmj%$ pax-import-bundle -g org.springframework.osgi -a jasper.osgi \
-v 6.0.16-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle] (aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Tomcat 6.x JSP Jasper (OSGi version) to
com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 6 seconds
[INFO] Finished at: Fri Mar 20 20:28:24 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO]
------------------------------------------------------------
dwmj%$

作为 JSP 引擎，Jasper 依赖于 JSP API。因此，我们还需要为其添加一个 bundle：

dwmj%$ pax-import-bundle -g org.mortbay.jetty -a jsp-api-2.1 -v 6.1.14
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle] (aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Glassfish Jasper API to
[INFO] com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:28:58 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
dwmjs%

仔细看，你会发现我们使用的是 Jetty 提供的 JSP API bundle。虽然将 Jetty 的 JSP API 与 Tomcat 一起使用可能看起来很奇怪，但请放心，其中没有任何 Jetty 特定的内容，并且它可以与 Tomcat 配合使用。我们使用 Jetty 的 JSP API 的原因是，它是 2.1 版中唯一可用的 API，而 Jasper 6.0.16 依赖的正是该版本。

接下来，为了支持 JSP 表达式语言语法，我们需要表达式语言 API：

dwmjs% pax-import-bundle -g org.springframework.osgi -a el-api.osgi \
-v 2.1-SNAPSHOT
[INFO] Scanning for projects...
[INFO] --------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle] (aggregator-style)
[INFO] --------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing EL API (OSGi version) to
[INFO] com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:29:33 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
dwmjs%

Tomcat 服务器的所有核心组件现在都已就位。如果我们想将 Tomcat 用作 Web 服务器，还需要向项目中添加一个 bundle。除了将 Tomcat JAR 转换为 OSGi bundle 之外，Spring-DM 团队还提供了一个包含启动 Tomcat 的 activator 的 bundle。让我们将其添加进去。

dwmj%$ pax-import-bundle -g org.springframework.osgi -a catalina.start.osgi \
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle] (aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Tomcat Catalina OSGi Activator to
com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:30:22 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ------------------------------------------------------------------------
dwmj%$

现在，如果你启动应用程序（使用 pax-provision），然后将浏览器指向 http://localhost:8080，你会看到一个空白页面。你没有收到无法连接到服务器的错误，这一事实表明 Tomcat 正在 8080 端口上监听请求。空白页面表明没有可用的 servlet 来响应请求。不用担心；到本章结束时，Tomcat 将有大量内容可供提供。

但首先，让我们先放下 Tomcat，看看 Jetty，即我们可以在 OSGi 中使用的另一个 Web 服务器。

## 安装 Jetty Bundles

Jetty 的特殊之处在于它已经以 OSGi bundle 的形式分发。因此，除了将 Jetty bundle 添加到我们的项目之外，没什么可做的。具体来说，我们需要导入六个 bundle，从 Jetty 服务器 bundle 开始：

dwmj%$ pax-import-bundle -g org.mortbay.jetty -a jetty -v 6.1.14
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle] (aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Jetty Server to
com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] BUILD SUCCESSFUL
[INFO]-------------------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:33:15 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO]-------------------------------------------------------------
dwmjs%

Jetty 服务器 bundle 依赖于包含在单独的 Jetty 实用工具 bundle 中的几个实用类，因此我们还需要添加该 bundle：

dwmjs% pax-import-bundle -g org.mortbay.jetty -a jetty-util -v 6.1.14
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle] (aggregator-style)
[INFO] --------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Jetty Utilities to
[INFO] com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:33:49 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
dwmjs%

我们迄今添加的两个 bundle 构成了 Jetty 服务器的主体。但是，服务器不会自行启动。幸运的是，Spring-DM 团队提供了一个 activator bundle 来启动 Jetty：

dwmjs% pax-import-bundle -g org.springframework.osgi -a jetty.start.osgi \
-v 1.0.0
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dwmj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle] (aggregator-style)
[INFO] --------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Jetty OSGi Activator to
[INFO] com.dudewheresmyjar.dwmj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:34:19 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
dwmjs%

接下来，就像我们对 Tomcat 所做的那样，我们需要安装包含 Java Servlet API 的 bundle：

```
dwms% pax-import-bundle -g org.springframework.osgi -a servlet-api.osgi
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle
(aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Servlet API 2.5 (OSGi version) to
com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:35:11 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ------------------------------------------------------------------------
dwms%
```

最后，我们需要添加一个 JSP 引擎。事实证明，Jetty 也使用 Jasper，因此我们需要添加 Jasper...

```
dwms% pax-import-bundle -g org.springframework.osgi -a jasper.osgi
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle
(aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Tomcat 6.x JSP Jasper (OSGi version) to
com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:35:48 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ------------------------------------------------------------------------
dwms%
```

... 和 JSP API...

```
dwms% pax-import-bundle -g org.mortbay.jetty -a jsp-api-2.1 -v 6.1.14
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
```

### Joe 问道...

### Tomcat 还是 Jetty？

在 OSGi 中，无论你选择使用 Tomcat 还是 Jetty 来提供 Web 应用程序，其实都无关紧要。两者都应该能正常工作；决定主要取决于个人偏好。

在本书剩余部分，我将假设使用 Jetty。但如果你更愿意使用 Tomcat，请大可放心。应该只有很少的差异（我会在过程中指出它们）。

```
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO] --------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing Classfish Jasper API to
com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:36:15 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] --------------------------------------------------------------
dwms%
```

让我们启动它来看看是否有效。首先，使用 pax-provision 启动 Equinox、我们应用程序的所有 bundle 以及 Jetty bundle。将 Web 浏览器指向 http://localhost:8080，你将看到 ... HTTP 404 错误。

不要惊慌。收到 HTTP 404 错误其实是个好迹象。它证明 Web 服务器正在运行并响应浏览器请求。我们收到错误消息的唯一原因是 Jetty 服务器上没有部署任何 Web 应用程序。我们将在本章结束前解决这个问题。

## 7.2 Spring-DM Web 扩展器

虽然我们将在 OSGi 框架中部署的大多数 bundle 只是带有 META-INF/MANIFEST.MF 文件中某些 OSGi 元数据的 JAR 文件，但 Web bundle 是带有 META-INF/MANIFEST.MF 文件中某些 OSGi 元数据的 WAR 文件。

### Joe 问道...

### 在 OSGi 中部署 Web 应用程序是否需要 Spring-DM？

简短的回答是不需要。

事实上，OSGi Service Compendium 定义了一个 HTTP Service，它能够在 OSGi 框架中部署 servlet。然而，HTTP Service 的问题在于，它要求你通过 OSGi API 以编程方式部署 servlet。对于习惯于通过 web.xml 文件注册 servlet 的大多数 Java Web 开发人员来说，这种方法非常不自然。

此外，HTTP Service 仅定义为支持 servlet，而不支持 Java Servlet 规范的全部功能。这意味着它不支持过滤器、监听器，甚至不支持 JSP。

Spring-DM Web 扩展器的好处在于，它允许你在类似于传统 WAR 文件的 bundle 中部署 Web 应用程序，一直到注册 servlet 的 web.xml 文件。而且，因为它将你的 Web 应用程序部署到 Tomcat 或 Jetty 等真正的 Web 应用程序服务器上，你可以随意使用 servlet 规范的任何部分。

我知道你在想什么——有什么区别呢？嗯，在开发 Web bundle 时，有几个微妙的因素需要考虑：

- JAR bundle 的类空间根植于 JAR 文件的根目录。但 WAR 文件的类空间根植于 WEB-INF/classes（以及，如果有任何嵌入库，则为 WEB-INF/lib）。
- JAR 文件是库，只需要在应用程序的类空间中可用即可有用。然而，WAR 文件除非安装到 servlet 容器中，否则几乎没什么用。

当我们构建 Web bundle 时，我们将解决第一个差异。现在我们需要考虑的是第二个差异——将 WAR bundle 部署到 servlet 容器。为此，我们将使用 Spring-DM 的 Web 扩展器。

## 它是如何工作的

当 WAR 文件安装到 OSGi 框架中时，框架只知道将其视为任何其他 bundle。也就是说，框架将管理其生命周期，并且如果 manifest 指示，则导入和导出包。但是，OSGi 框架不太了解如何提供 Web 应用程序。而且，即使我们安装了 Tomcat 或 Jetty，OSGi 框架也不知道如何将 WAR 文件移交给 servlet 容器。

Spring-DM 的 Web 扩展器正是为此而来。Web 扩展器是一个 bundle，它带有一个 activator，其工作是监视安装到 OSGi 框架中的 bundle，如果它看到一个 Web bundle，则将该 bundle 部署到 Tomcat 或 Jetty 中。

## 安装 Web 扩展器

Spring-DM 对 Web 应用程序的支持以两个 bundle 的形式提供，我们需要将它们添加到我们的应用程序中。第一个就是 Spring-DM Web 扩展器本身：

```
dwms% pax-import-bundle -g org.springframework.osgi
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO]    (aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Spring OSGi Web Extender to
[INFO] com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:39:42 CDT 2009
[INFO] Final Memory: 9M/16M
[INFO]
-----------------------------------------------
dwms%
```

Web 扩展器 bundle 只监视 OSGi 框架中安装的 WAR bundle。对于实际工作——将 WAR 部署到 Web 容器并创建 Spring 应用程序上下文——扩展器将其委托给包含在单独的 Spring-DM Web 支持 bundle 中的类。

```
dwms% pax-import-bundle -g org.springframework.osgi -a spring-osgi-web \
-v 1.2.0
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle
(aggregator-style)]
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Spring OSGi Web Support to
com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:40:38 CDT 2009
[INFO] Final Memory: 9M/18M
[INFO]
------------------------------------------------------------
dwms%
```

这个 Web 支持 bundle 包含（除其他外）Spring 的 WebApplicationContext 接口的一个特殊 OSGi 就绪实现。这意味着这个 bundle 依赖于 Spring Framework 的 Web bundle。因此，我们还需要确保添加那个 bundle：

```
dwms% pax-import-bundle -g org.springframework -a spring-web -v 2.5.6
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle
(aggregator-style)]
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing Spring Framework: Web to
com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:41:12 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO]
------------------------------------------------------------
dwms%
```

Spring-DM Web 扩展器现在已就位，并准备将 WAR bundle 部署到 Tomcat。但是，如果你选择使用 Jetty 而不是 Tomcat 呢？




## 为 Jetty 配置 Web 扩展器

默认情况下，Web 扩展器假设你使用 Tomcat 来提供 Web 应用程序。但如果 Jetty 更合你的口味，那么你需要告诉 Web 扩展器将 Web 包部署到 Jetty 而不是 Tomcat。为 Jetty 配置 Web 扩展器的诀窍是安装一种称为片段（fragment）的特殊包。我们将在下一章中详细介绍片段，但目前只需知道，片段是一种用于向 OSGi 包添加额外内容的机制。

在这种情况下，片段需要两样东西：

- 其清单必须包含 Fragment-Host，且设置为 org.springframework.bundle.osgi.web.extender。这告诉 OSGi 框架，该片段将由 Web 扩展器包托管。

- META-INF/spring/extender 目录中必须存在一个 Spring 上下文定义文件，用于定义类型为 org.springframework.osgi.web.deployer.jetty.JettyWarDeployer 的 warDeployer Bean。这将覆盖 Web 扩展器使用的默认 TomcatWarDeployer。

我可以向你展示如何构建一个符合要求的片段。但如果你可以直接从 Spring-DM 仓库安装一个现成的片段，为什么还要费心自己构建呢？导入 Jetty Web 扩展器片段应该就能解决问题：

```
dwnjs% pax-import-bundle -g org.springframework.osgi \
? > -a jetty.web.extender.fragment.osgi -v 1.0.1
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwnjs (OSGi project)
task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] [pax:import-bundle] Importing Jetty Spring-DM Web Fragment (OSGi version) to
[INFO] com.dudewheresmyjar.dwnjs.build:provision:pom:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:48:30 CDT 2009
[INFO] Final Memory: 8M/16M
[INFO] ------------------------------------------------------------------------
dwnjs%
```

要让 Web 扩展器部署到 Jetty，你还需要设置一个包。在内部，Jetty WAR 部署器使用 CGLIB 来创建 Jetty 服务器的代理。该交互的细节并不重要，但重要的是我们要让 Jetty WAR 部署器可以使用 CGLIB。为此，我们将向混合中添加一个 CGLIB 包：

```
dmwj% pax-import-bundle -g org.springframework.osgi -a cglib-nodep.osgi \
? > -v 2.1.3-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.dmwj (OSGi project)
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO]
[INFO] [pax:import-bundle]
[INFO] Importing cglib no dependencies (OSGi version) to
com.dudewheresmyjar.dmwj.build:provision:pom:1.0.0-SNAPSHOT
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO]
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:49:53 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ---------------------------------------------------
dmwj%
```

现在我们已经为 Web 包设置了应用程序所需的所有基础设施，是时候创建 Web 包本身了。

## 7.3 开发 Web 包

如我之前所述，Web 包是一种奇特的品种。在很多方面，它们类似于传统的 WAR 文件，但还包含一个 OSGi 就绪的清单，以便在 OSGi 框架中部署。但是，虽然向 WAR 文件添加清单可能使其成为 OSGi 包，但仅此还不足以充分利用 OSGi 的优势。

典型的 WAR 文件不仅包含应用程序的 Web 部分，还包含应用程序的完整功能。即使应用程序以模块化方式开发，这些模块最终也会作为 JAR 文件位于 WAR 的 WEB-INF/lib 目录中，如下一页的图 7.1 所示。

另一方面，OSGi Web 包不需要携带比应用程序 Web 部分更多的内容。应用程序的其余功能包含在单独的包中，如下一页的图 7.2 所示。Web 包从其他包中消费服务。

![](img/1e753e1355d8d3dca5fccacb660e00a3_142_0.png)

图 7.1：在传统的 Java Web 应用程序中，应用程序的所有模块最终都被打包在一个 WAR 文件中。

![](img/1e753e1355d8d3dca5fccacb660e00a3_142_1.png)

图 7.2：OSGi Web 包类似于 WAR 文件，但与其他包协作，而不是携带其自身的依赖项。

我们将使用 Spring 的 Web MVC 框架为我们的应用程序开发 Web 前端。这是一个相当轻量级的框架，并且与 Spring 自然集成。尽管如此，我们创建 Web 包所做的大部分工作也适用于几乎任何 Java Web 框架。

让我们从设置一个新的包项目开始。

### 设置 Web 包项目

创建 Web 包的第一步与创建任何其他包的第一步相同。我们必须创建包项目。因此，从 Dude 项目的顶级目录中，我们将再次使用 pax-create-bundle 来设置一个骨架包项目。

```
dwnjs% pax-create-bundle -p dwmj.web -n web -g com.dudewheresmyjar \
? > -v 1.0.0-SNAPSHOT -- -Dspring
[INFO] Scanning for projects...
...
[INFO] ------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:55:50 CDT 2009
[INFO] Final Memory: 10M/18M
[INFO] ------------------------------------------------------
dwmjs%
```

你会注意到，这次我与之前稍有不同。
除了标准的组 ID、工件 ID 和版本信息外，我还通过在命令行中包含 -Dspring 指定该项目是一个 Spring-DM 项目。第一个两个破折号表示后面跟的是 Maven 选项。-Dspring 选项告诉 Pax Construct Maven 插件在 META-INF/spring 目录中包含 Spring 上下文配置文件。

和之前一样，pax-create-bundle 在项目中放置了一些示例类。我们不需要这些类，所以将删除它们以便腾出空间：

```
dwmjs% cd web
web% rm src/main/java/dwmj/web/ExampleBean.java
web% rm src/main/java/dwmj/web/internal/ExampleBeanImpl.java
web%
```

但是，我们需要的是 Web 包将依赖的包。我们已经知道，应用程序的 Web 部分将使用索引服务来搜索 JAR 文件。因此，让我们导入索引包：

```
web% pax-import-bundle -g com.dudewheresmyjar -a index -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
...
[INFO] ------------------------------------------------------
[INFO] Building com.dudewheresmyjar.web [dwmj.web]
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
[INFO] (aggregator-style)
[INFO] ------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.index [dwmj.index] as dependency to
[INFO] com.dudewheresmyjar.web:bundle:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------
[INFO] Total time: 4 seconds
[INFO] Finished at: Fri Mar 20 20:57:29 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ------------------------------------------------------
web%
```

Web 包还将处理 JarFile 实例，因此我们需要导入域包：

```
web% pax-import-bundle -g com.dudewheresmyjar -a domain -v 1.0.0-SNAPSHOT
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.web [dwmj.web]
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.domain [dwmj.domain] as dependency to
com.dudewheresmyjar:web:bundle:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:58:00 CDT 2009
[INFO] Final Memory: 8M/18M
[INFO] ------------------------------------------------------------------------
web%
```

由于我们将使用 Spring MVC Web 框架，我们还需要将其添加到混合中：

```
web% pax-import-bundle -g org.springframework -a spring-webmvc -v 2.5.6
[INFO] Scanning for projects...
[INFO]
[INFO] Building com.dudewheresmyjar.web [dwmj.web]
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle]
(aggregator-style)
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] [pax:import-bundle]
[INFO] Adding Spring Framework: Web MVC as dependency to
com.dudewheresmyjar:web:bundle:1.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 21:23:45 CDT 2009
[INFO] Final Memory: 8M/19M
[INFO] ------------------------------------------------------------------------
web%
```

最后，就像我们从蜘蛛包中学到的那样，JarFile 类带有对 Compass 注解的传递依赖。这意味着我们将需要 Compass 包。




web% pax-import-bundle -g com.dudewheresmyjar.dwmj \
[INFO] Scanning for projects...
[INFO] --------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.web [dwm.web]
[INFO]    task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle (aggregator-style)]
[INFO] --------------------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Adding com.dudewheresmyjar.dwmj:org.compass-project.compass:
jar:2.1.1-001-SNAPSHOT as dependency to
com.dudewheresmyjar.web:bundle:1.0.0-SNAPSHOT
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 20:58:43 CDT 2009
[INFO] Final Memory: 8M/16M
[INFO] --------------------------------------------------------------
web%

现在我们准备好开发 Web bundle 代码了。

### 构建 Web 应用程序

我们可以使用无数可供 Java 开发者使用的 Web 框架中的任意一个来开发 Web bundle，包括 JavaServer Faces、Struts 和 Tapestry。但由于我们已经在使用 Spring 进行依赖注入，使用 Spring-MVC 似乎很自然。

### 处理 Web 请求

在 Spring MVC 中，Web 请求由称为控制器的对象处理。对于我们的应用程序，我们只需要一个控制器，它通过搜索表单响应 HTTP GET 请求，并处理 HTTP POST 请求中提交的数据。SearchController.java 中的类正是如此。

![](img/1e753e1355d8d3dca5fccacb660e00a3_145_0.png)

```
package dwm.web;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.ModelMap;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;

import dwm.domain.JarFile;
import dwmj.index.IndexService;

@Controller
@RequestMapping("/search.htm")
public class SearchController {

	@RequestMapping(method = RequestMethod.GET)
	public String showSearchForm(String searchString, ModelMap model) {
		if(searchString == null) return doSearch(searchString, model);
		return "searchForm";
	}

	@RequestMapping(method = RequestMethod.POST)
	public String doSearch(String searchString, ModelMap model) {
		List jarFiles = indexService.findJarFiles(searchString);
		model.addAttribute("matches");
		return "searchResults";
	}

	@Autowired
	IndexService indexService;
}
```

从 Spring 2.5 开始，可以通过给普通 Java 类添加标识请求处理方法的注解来编写控制器。在此示例中，SearchController 在四个位置使用了三种不同的注解，使其能够作为 Spring MVC 控制器工作：

- 在类级别，SearchController 被 @Controller 注解，以将类标识为控制器。稍后，我们将看到此注解如何用于自动将 SearchController 注册为 Spring 应用程序上下文中的 bean。

- SearchController 在类级别上也使用了 @RequestMapping 注解。如这里所示，@RequestMapping 告诉 Spring MVC，此控制器将处理 URL 模式为 /search.htm 的请求。

- showSearchForm() 方法使用了 @RequestMapping 注解。但在此情况下，@RequestMapping 用于指示 showSearchForm() 方法将处理对 /search.htm 的 HTTP GET 请求。如果 GET 请求携带 searchString 参数，则它会调用 doSearch() 方法来执行搜索。否则，它将返回逻辑视图名称 searchForm，以告诉 Spring MVC 显示搜索表单。

- 同样，doSearch() 方法使用了 @RequestMapping 注解，以声明它将处理 HTTP POST 请求。它使用 IndexService 来查找匹配的 JarFiles。它将找到的内容放入模型中，然后将 searchResults 作为显示结果的视图的逻辑名称返回。

- 至于 IndexService，它是一个使用 @Autowired 注解的实例变量，以便 Spring 自动将其与匹配的 bean 注入（我们预期该 bean 将是索引 bundle 发布的服务）。

关于 showSearchForm() 和 doSearch() 方法，两者都返回一个包含逻辑视图名称的 String，该视图将在请求处理后在用户的浏览器中显示。我们很快就会看到该逻辑视图名称如何映射到实际视图。但首先，让我们看看定义这些视图的两个 JSP 文件。

### 创建 Web 视图

当针对 SearchController 的 HTTP GET 请求到达时，showSearchForm() 方法通过返回 searchForm 来处理该请求。该值是一个逻辑视图名称，最终将映射到实际视图实现。/WEB-INF/jsp/searchForm.jsp:

```
Download dwm/app/src/main/webapp/WEB-INF/jsp/searchForm.jsp

<html>
<head>
<title>Dude, Where's My JAR?</title>
</head>

<body>
<h2>Dude, Where's My JAR?</h2>
<form method="POST" action="search.htm">
<input type="text" name="searchString"/>&nbsp;
<input type="submit" value="Search"/>
</form>
</body>
</html>
```

此 JSP 文件包含一个简单的表单，要求用户输入搜索字符串，然后通过 HTTP POST 将条目提交到 /search.htm。

doSearch() 方法正是在此处发挥作用。在从索引服务收集完匹配的 JarFiles 后，它将返回 searchResults，这是一个对应于 /WEB-INF/jsp/searchResults.jsp 的逻辑视图名称。

```
Download dwm/jsp/web/src/main/webapp/WEB-INF/jsp/searchResults.jsp
<%@ page info="Search results page" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>

<%@page import="dwmj.domain.JarFile"%>
<html>
<head><title>Dude, Where's My JAR?</title></head>
<body>
<form method="POST" action="search.htm">
<input type="text" name="searchString"/>&nbsp;
<input type="submit" value="Search"/>
</form>
<c:choose>
<c:when test="${empty jarFileList}">
<h2>Where's your JAR, dude?</h2>
<p>I couldn't find the JARs you were asking for.</p>
</c:when>
<c:otherwise>
<h2>Here's your JAR(s), dude!</h2>
<p>I found these JAR files:</p>
<table border="1">
<thead>
<tr>
<td><b>Repository</b></td>
<td><b>Group</b></td>
<td><b>Artifact</b></td>
<td><b>Version</b></td>
<td><b>Snapshot?</b></td>
<td><b>Source?</b></td>
<td><b>Javadoc?</b></td>
<td><b>Symbolic Name</b></td>
</tr>
</thead>
<tbody>
<c:forEach items="${jarFileList}" var="jarFile">
<tr>
<td><c:out value="${jarFile.repository}"/> </td>
<td><c:out value="${jarFile.groupId}"/> </td>
<td><c:out value="${jarFile.artifactId}"/> </td>
<td><c:out value="${jarFile.version}"/> </td>
<td><c:out value="${jarFile.snapshot}"/> </td>
<td><c:out value="${jarFile.hasSource}"/> </td>
<td><c:out value="${jarFile.hasJavadoc}"/> </td>
<td><c:out value="${jarFile.bundleSymbolicName}"/> </td>
<td><a href="${c:url value="${jarFile.rawUrl}"}"/> >Download</a></td>
</tr>
</c:forEach>
</tbody>
</table>
</c:otherwise>
</c:choose>
</body>
</html>
```

此 JSP 会遍历找到的 JarFiles 列表，并将其显示给用户。同时，它还为用户提供另一个搜索表单，以便他们可以再次搜索。

关于这些 Web 视图，仍有一个小细节需要解决。由于 searchResults.jsp 使用了 JSTL，我们还需要确保在运行时使其可用：

```
dwmjs% pax-import-bundle -g org.springframework.osgi -a jstl.osgi \
-v 1.1.2-SNAPSHOT
[INFO] Scanning for projects...
-----------------------------------------------------
[INFO] Building com.dudewheresmyjar.dwmjs (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:import-bundle (aggregator-style)]
-----------------------------------------------------
[INFO] [pax:import-bundle]
[INFO] Importing JSTL 1.1.x (OSGi version) to
com.dudewheresmyjar.dwmjs.build:provision:pom:1.0.0-SNAPSHOT
-----------------------------------------------------
[INFO] BUILD SUCCESSFUL
-----------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 21:25:11 CDT 2009
[INFO] Final Memory: 8M/17M
-----------------------------------------------------
dwmjs%
```

此时，我们已创建 Web bundle 项目，并为其配备了 Spring MVC 控制器和几个 JSP 文件。但 Web bundle 的功能内容只是故事的一半。在我们能够在 Web 浏览器中看到应用程序之前，需要解决一些配置细节。

## 7.4 部署 Web Bundle

在传统的 Java Web 应用程序中，WEB-INF/web.xml 文件配置应用程序中包含的任何 servlet、过滤器和/或监听器。如果该 Web 应用程序是 Spring MVC 应用程序，还将至少有一个 Spring 上下文定义文件来声明 Spring 控制器、URL 处理程序和视图解析器。




OSGi Web Bundle 与其他 bundle 并无不同。我们仍然需要一个 web.xml 文件，还需要一个 Spring 上下文文件。不过，Web Bundle 与常规 WAR 文件不同，它还需要一个 MANIFEST.MF 文件才能成为 OSGi Bundle。此外，Spring 上下文还需要包含对它将使用的索引服务的 <reference> 引用。

### 配置 Web Bundle

与任何 Web 应用程序一样，我们需要通过创建 web.xml 文件来配置 Web Bundle。更具体地说，因为我们使用 Spring MVC，所以需要配置 ContextLoaderListener 和 DispatcherServlet：

```
<web-app xmlns="http://java.sun.com/xml/ns/j2ee"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
  http://java.sun.com/xml/ns/javaee/web-app_2_4.xsd"
  version="2.4">

<display-name>Dude Where's My Jar? Web Application</display-name>

<context-param>
  <param-name>contextClass</param-name>
  <param-value>
  org.springframework.osgi.web.context.support.OsgiBundleXmlWebApplicationContext
  </param-value>
</context-param>

<context-param>
  <param-name>contextConfigLocation</param-name>
  <param-value>/WEB-INF/dude-osgi.xml</param-value>
</context-param>

<listener>
  <listener-class>
  org.springframework.web.context.ContextLoaderListener
  </listener-class>
</listener>

<servlet>
  <servlet-name>dude</servlet-name>
  <servlet-class>
  org.springframework.web.servlet.DispatcherServlet
  </servlet-class>
  <init-param>
    <param-name>contextClass</param-name>
    <param-value>
    org.springframework.osgi.web.context.support.OsgiBundleXmlWebApplicationContext
    </param-value>
</init-param>
<load-on-startup>1</load-on-startup>
</servlet>

<servlet-mapping>
<servlet-name>dude</servlet-name>
<url-pattern>*.htm</url-pattern>
</servlet-mapping>
</web-app>
```

DispatcherServlet 是 Spring 的前端控制器，处理传入的 HTTP 请求，并将其指派给相应的控制器类进行处理。这里的 `<servlet-mapping>` 将其配置为响应任何以 .htm 结尾的请求。

启动 DispatcherServlet 时，它会从基于 servlet 名称（由 `<servlet-name>` 元素指定）的 XML 文件加载其 Spring 上下文。在此示例中，DispatcherServlet 将从 WEB-INF/dude-servlet.xml 加载其 Spring 上下文：

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:mvc="http://www.springframework.org/schema/mvc"
xsi:schemaLocation="http://www.springframework.org/schema/beans
http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
http://www.springframework.org/schema/context
http://www.springframework.org/schema/context/spring-context-2.5.xsd">
<bean class="org.springframework.web.servlet.mvc.annotation.DefaultAnnotationHandlerMapping"/>
<bean id="viewResolver"
class="org.springframework.web.servlet.view.InternalResourceViewResolver">
<property name="prefix" value="/WEB-INF/jsp/" />
<property name="suffix" value=".jsp" />
</bean>
<context:component-scan base-package="dmwj.web" />
</beans>
```

此 Spring 配置声明了两个 `<bean>`。当 DispatcherServlet 接收到请求时，DefaultAnnotationHandlerMapping bean 会将使用 @RequestMapping 声明的 URL 模式映射到 SearchController 的方法。控制器处理完成后，DispatcherServlet 将使用 InternalResourceViewResolver 将控制器返回的逻辑视图名称映射到 /WEB-INF/jsp 目录中的 JSP 视图实现。

Spring 上下文命名空间中的 `<component-scan>` 元素完成了 Spring 配置文件。这个近乎神奇的元素被配置为扫描 `dmwj.web` 包，查找使用 `@Component`、`@Controller`、`@Aspect`、`@Repository` 或 `@Service` 注解的类，并自动将这些类注册为 Spring 上下文中的 bean。事实证明，`SearchController` 位于该包中并使用了 `@Controller` 注解——因此将创建一个 `SearchController` bean。

此外，`<component-scan>` 将安排 `SearchController` bean 的 `indexService` 属性自动装配 `IndexService` 的实现。这是因为 `IndexService` 属性使用了 `@Autowired` 注解。但是，将被注入到 `indexService` 属性的 `IndexService` bean 在哪里呢？

### 定义其他 Spring 配置

为了将 OSGi 特定的 Spring 配置与其他 bean 分开，我将对索引服务的引用放在了一个单独的 Spring 配置文件中。这就是 `ContextLoaderListener` 的用途。与仅从单个配置文件加载 Spring 应用程序上下文的 `DispatcherServlet` 不同，`ContextLoaderListener` 从一个或多个其他文件加载更多上下文配置。在此示例中，`contextConfigLocation` 上下文参数将 `/WEB-INF/dude-osgi.xml` 标识为包含其他 Spring 配置详细信息的文件：

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:osgi="http://www.springframework.org/schema/osgi"
 xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
 http://www.springframework.org/schema/osgi http://www.springframework.org/schema/osgi/spring-osgi.xsd">
 <osgi:reference id="indexService"
  interface="dmwj.index.IndexService" />
</beans>
```

这个 Spring 配置应该看起来有点熟悉，因为它与我们为 spider bundle 使用的 OSGi 配置文件并无太大区别。在这两种情况下，`<reference>` 元素都用于从 OSGi 服务注册表中查找索引服务，并将其作为 bean 添加到 Spring 中。因为被引用的服务实现了 `IndexService`，所以它会自动装配到 `SearchController` 的 `IndexService` 属性中。

### 完善 Web Bundle 的清单

我们几乎准备好再次运行应用程序并查看 Web Bundle 的运行情况了。但是，关于 bundle 的清单，还有几个悬而未决的问题需要解决：

- 与典型的 bundle 不同，Web Bundle 遵循 WAR 文件约定，将类路径根设置在 WEB-INF/classes 和 WEB-INF/lib。我们需要告知 OSGi 框架此事。
- 我们在非 Java 文件中使用了多个 Spring 类（例如 DispatcherServlet 和 DefaultAnnotationHandlerMapping）。BND 会自动为其在 Java 代码中找到的依赖项在清单中创建 Import-Package 条目。但是，我们需要帮助它处理仅在 web.xml 或 Spring 配置文件中使用的依赖项。
- 我们在 JSP 中还使用了 JSTL 标签库。我们还需要将这些包提供给我们的 bundle。
- 当 Web Bundle 安装在 Jetty 或 Tomcat 中时，它将获得一个基于 bundle 符号名称的上下文路径（应用程序 URL 中的路径）。我们最好给它一个更友好的上下文路径。也许可以简单地称为 dude。

以下 osgi.bnd 文件应该能处理上述所有问题：

```
### Use this file to add customized Bnd instructions for the bundle
#
Bundle-Classpath: .,WEB-INF/classes
Import-Package: *,\\
 org.springframework.osgi.web.context.support,\\
 org.springframework.web.servlet,\\
 org.springframework.web.servlet.handler,\\
 org.springframework.web.servlet.mvc,\\
 org.springframework.web.servlet.view,\\
 dwmj.domain,\\
 org.springframework.web.servlet.mvc.annotation,\\
 org.springframework.web.context
Require-Bundle: org.springframework.osgi.jstl.osgi
Web-ContextPath: dude
```

Bundle-Classpath 标头指定了相对于 bundle JAR 文件根目录、应包含在 bundle 类路径中的路径。默认情况下，Bundle-Classpath: 设置为 .，以指示类路径应为 bundle JAR 的根目录。在此，我还将其设置为包含 WEB-INF/classes，因为编译后的 SearchController 类将位于该目录。





## 谨慎使用 Require-Bundle

在 JSTL 的情况下，Require-Bundle: 是一种使整个标签库可用并减少显式导入包数量的便捷方式。但应谨慎使用 Require-Bundle:。

Require-Bundle: 的效果大约相当于使用 Import-Package: 导入给定 bundle 中的所有包。Import-Package: 声明 bundle 需要导入某些包，但不在乎它们来自哪个 bundle。另一方面，Require-Bundle: 强制导入特定 bundle 的所有导出包，这通常会与特定 bundle 产生不希望的耦合。

Import-Package: 设置为包含我们在 Java 代码之外使用的所有 Spring 包。它还包括 * 以表示我们还希望包含 BND 在扫描 Java 代码以查找依赖项时会导入的任何包。

为了使 JSTL 库可用，我添加了 Require-Bundle:。虽然我本可以使用 Import-Package: 导入 JSTL 类，但在这种情况下，Require-Bundle: 要方便得多，因为它会导入 JSTL bundle 中的所有包。

最后，Web-ContextPath: 指定应用程序将部署到 Web 容器的上下文路径。通过将其设置为 dude，我们将能够使用 http://localhost:8080/dude 这样的 URL 访问应用程序。

事实上，我认为我们已经准备好启动应用程序并在 Web 浏览器中查看它了。

## 启动它

首先第一步。在启动应用程序和对 Web bundle 进行测试之前，我们需要先构建它。但在构建之前，我们需要调整 Maven pom.xml 文件。

你看，当我们使用 pax-create-bundle 创建 Web bundle 项目时，得到的是一个具有 bundle 打包方式的 pom.xml 文件。也就是说，Maven 生成的产物将是一个 OSGi bundle。这正是我们想要的，但我们还想要更多。我们还希望 Web bundle 是一个 WAR 文件，并具有 WAR 文件的内部结构。

因此，似乎我们面临两难。我们是告诉 Maven 创建 bundle 还是创建 WAR 文件？

幸运的是，我们可以两者兼得。Maven WAR 插件擅长生成 WAR 文件，因此我们将项目的打包方式设置为 war：

```
<packaging>war</packaging>
```

然后我们需要添加 Felix Bundle 插件，以便为 Web bundle 创建 OSGi 清单：

```
<plugin>
<groupId>org.apache.felix</groupId>
<artifactId>maven-bundle-plugin</artifactId>
<executions>
<execution>
<id>bundle-manifest</id>
<phase>process-classes</phase>
<goals>
<goal>manifest</goal>
</goals>
</execution>
</executions>
<configuration>
<supportedProjectTypes>
<supportedProjectType>jar</supportedProjectType>
<supportedProjectType>bundle</supportedProjectType>
<supportedProjectType>war</supportedProjectType>
</supportedProjectTypes>
<![ ... -->
</configuration>
</plugin>
```

最后，我们需要调整 WAR 插件的配置，以便它包含 bundle 插件生成的清单：

```
<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-war-plugin</artifactId>
<configuration>
<archive>
<manifestFile>
${project.build.outputDirectory}/META-INF/MANIFEST.MF
</manifestFile>
</archive>
</configuration>
</plugin>
```

现在我们已经安排好让 Maven 构建一个同时也是 WAR 文件的 bundle，让我们启动构建：

```
web% mvn install
[INFO] Scanning for projects...
...
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 8 seconds
[INFO] Finished at: Fri Mar 20 21:30:19 CDT 2009
[INFO] Final Memory: 14M/28M
[INFO] --------------------------------------------------------------
web%
```

看起来构建成功。现在让我们使用 pax-provision 启动它，并在 Web 浏览器中打开应用程序看看会发生什么。如你所记得，我们将上下文路径设置为 *dude*，并将 SearchController 映射到响应 /search.htm。因此，我们需要将浏览器指向 http://localhost:8080/dude/search.htm。你应该在 Web 浏览器中看到应用程序的主页，上面有一个简单的搜索表单。

好哇！应用程序要求我们输入一些搜索条件。目前为止一切顺利。让我们试着搜索点什么。比如搜索 *spring* 怎么样？

取决于蜘蛛在索引仓库方面进展到什么程度，应用程序可能会返回一些结果，如下一页的图 7.3 所示。当然，如果蜘蛛还没有来得及索引任何与搜索条件匹配的 JAR，你可能会对它找到的（或找不到的）东西感到失望。

我们的应用程序似乎可以工作。但在继续之前，让我们退后一步，思考一下我们做了什么。在本章中，我们做了以下事情：

- 在 OSGi 框架内设置 Web 服务器（Tomcat 或 Jetty）
- 安装 Spring-DM Web 扩展器，以便我们可以将 WAR 文件部署为 bundle
- 将我们应用程序的 Web 部分作为 WAR bundle 开发并部署

最后一项值得详细展开。虽然我们部署了一个 WAR 文件，但这并不是一个传统的 Web 应用程序。它只是借用了一些 WAR 文件特性的 OSGi bundle。

![](img/1e753e1355d8d3dca5fccacb660e00a3_157_0.png)

图 7.3: 搜索 spring 后的搜索结果页面

与传统的 WAR 文件不同，这个 Web bundle 不会在内部携带所有依赖项。相反，它将从其部署所在的 OSGi 运行时中消费服务。这不仅使 Web bundle 比传统的 WAR 文件更精简，还将应用程序的 Web 部分与其余部分解耦。

你无疑已经注意到，外观和体验还有很大的改进空间。不幸的是，OSGi 无法帮助你让应用程序看起来更漂亮。但如你将在下一章中看到，它可以帮助你将应用程序的外观和体验（JSP、样式表和图像）与 Web 层的其余代码分离开来。所以，尽情庆祝我们的进展，喝杯你喜欢的冷饮吧。然后回来，让我们看看如何使用称为片段（fragments）的东西将外观和体验打包到其自己的 bundle 中。

## 扩展 Bundles

面向对象编程最重要的原则之一是，软件实体应该对扩展开放，对修改关闭。开闭原则常被引用于类，但实际上同样适用于模块。

在 OSGi 中，扩展 bundle 的机制是创建一种称为片段 bundle（或简称片段）的特殊 bundle。片段提供了一种在运行时向已建立的 bundle 添加新内容的方式，而无需重新构建 bundle。

在本章中，我们将创建一个片段，扩展我们在上一章中创建的 Web bundle，为应用程序提供外观和体验。这将有效地将我们应用程序的客户端表现与响应用户输入的服务器端控制器解耦。

## 8.1 介绍片段

片段与常规 bundle 很相似，因为它们是 OSGi 中的部署单元。它们被打包为 JAR 文件，并在 META-INF/MANIFEST.MF 文件的元数据中描述。然而，与常规 bundle 不同，片段本身是无用的。它们必须连接到另一个 bundle。

将 bundle 与片段之间的关系想象成家庭娱乐系统与 DVD 之间的关系。典型的现代家庭娱乐系统可能至少包括一台电视和一个 DVD 播放机。虽然娱乐系统本身用于观看广播节目可能很有用，但没有 DVD 播放机，DVD 除了作为闪亮的饮料杯垫之外几乎没什么用。将 DVD 放入播放机，你就赋予了 DVD 目的，同时扩展了娱乐系统的功能。

同样，片段在被交给 bundle 之前只不过是一个 JAR 文件。然而，与可以在任何兼容的 DVD 播放机中播放的 DVD 不同，片段通过其清单中的 Fragment-Host: 条目指定它应该关联的 bundle。例如，如果我们将 DVD 示例作为 OSGi bundle 来开发，DVD 片段的 MANIFEST.MF 可能如下所示：

```
Bundle-ManifestVersion: 2
Bundle-SymbolicName: com.lucasfilm.movies.starwars4
Bundle-Description: Star Wars, Episode 4: A New Hope
Bundle-Version: 1.0.0
Fragment-Host: com.sony.dvd.player
```

在这个构造的示例中，DVD 片段请求加入到符号名为 com.sony.dvd.player 的 bundle 中，如图 8.1 所示。

指定 Fragment-Host: 几乎就是创建片段所需的全部内容。剩下的唯一事情就是用内容填充片段的 JAR 文件。当 OSGi 框架在运行时将片段连接到 bundle 时，片段的内容实际上就变成了内容





## 使用 Felix？那么就没有片段可用了

我之前提到过，但值得再次重申。在撰写本文时，Felix 的当前版本（1.4）不支持片段。这意味着如果你使用的是 Felix，本章不适用于你。（不过，如果你使用的是 Equinox，那么你就没问题了——Equinox 支持片段。）

Felix 的问题跟踪系统中有一个条目，用于为 Felix 添加片段支持。你可以在 http://issues.apache.org/jira/browse/FELIX-29 上关注 Felix 片段问题的进展。

of the hosting bundle. They become one logical runtime bundle, even though their contents are spread across two (or more) physical JAR files.

既然你知道片段是什么了，让我们看看如何使用它们来管理应用程序的外观和感觉。

## 8.2 创建 UI 片段

不幸的是，OSGi 规范中没有任何内容可以直接影响我们应用程序的可用性和美观性。我们仍然需要发挥创造力，为应用程序赋予精美的外观和感觉。但 OSGi 可以通过片段提供一种方法，将应用程序的外观和感觉与应用程序本身分离，以便两者可以相互独立地开发和修改。将应用程序的用户界面与其功能分离通常称为 _外观定制_。

OSGi 规范指出，片段的一个关键用例是为不同区域设置提供翻译文件。虽然本地化与外观和感觉不完全相同，但它们都是一种外观定制。本地化只是使用特定语言对应用程序进行外观定制的一种方式。如果片段可用于本地化，那么它们当然也可用于对我们的应用程序进行外观定制，使其看起来更美观。

我们将从创建片段项目开始。

### 设置片段项目

因为片段只是一种特殊的捆绑包，我们可以使用 Pax Construct 的 pax-create-bundle 命令来设置我们的片段项目：

```
dwmj5% pax-create-bundle -p dwmj.web -n ui -v 1.0.0-SNAPSHOT \
  --Directory=false -Dinternals=false
[INFO] Scanning for projects...
...
[INFO]
-------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
-------------------------------------------------------------
[INFO] Total time: 5 seconds
[INFO] Finished at: Fri Mar 20 22:15:12 CDT 2009
[INFO] Final Memory: 10M/19M
-------------------------------------------------------------
dwmj5%
```

一如既往，-p、-n 和 -v 参数分别指定捆绑包的基础包、名称和版本。但请注意双破折号 (--) 及其后面的两个项目。双破折号表示后面的所有参数都是 Maven 参数（而不是 pax-create-bundle 的参数）。

在此示例中，我使用双破折号来设置 pax-create-bundle 背后 Maven 原型使用的两个属性。通过将 interface 属性设置为 false，我告知原型不要创建示例 OSGi 服务接口。同样，将 internals 设置为 false 告诉原型不要在 internals 包中创建相同的代码。我们的用户界面片段不需要任何这些东西。

事实上，由于片段将仅包含 JSP、CSS 和图像文件等 Web 工件，我们根本不需要创建任何 Java 内容。因此，-p 参数给出的包名无关紧要。但是，pax-create-bundle 将其视为必填参数，所以我不得不提供它。

现在让我们向用户界面（UI）片段添加一些 Web 内容。

### 添加 Web 文件

Web 捆绑包只有三个 JSP 文件——一个在根目录（index.jsp 欢迎文件），两个在 WEB-INF/jsp 中（搜索表单页面和搜索结果页面）。index.jsp 文件仅将应用程序根目录的请求重定向到搜索页面，没有外观和感觉方面的内容。因此，它保持原样即可。但我们需要将另外两个 JSP 文件移动到 UI 片段中。

在移动它们的过程中，让我们对其进行美化，使其更具美感。首先，这是新的 searchForm.jsp：

```
Downloaded dwmj/src/main/resources/WEB-INF/jsp/searchForm.jsp

<html>
<head>
<title>Dude, Where's My JAR?</title>
</head>

<body style="text-align:center;">
<br/>
<br/>
<br/>
<br/>
<img src="images/dwmj-logo.png" />
<br/>
<br/>
<form method="POST" action="search.html">
<input type="text" name="searchString" size="55" />
<br/>
<br/>
<input type="submit" value=" Find My JAR " />
</form>
<br/>
<br/>
<br/>
<br/>
<span style="font-family:arial;font-size:8pt;">Copyright &copy; 2009</span>
</body>
</html>
```

这里的关键变化是添加了一些用于布局的 HTML 以及一个  标签来显示 Dude. Where's My JAR? 标志。我们需要记住将图像文件 (dwmj-logo.png) 放在 src/main/resources/images 中，以便在构建项目时它会出现在片段 JAR 文件中。如果你的平面设计技巧不足，请不要担心——我在示例下载中包含了一个标志图像文件。

接下来是 searchResults.jsp 文件（此处为节省空间而缩写）：

```
Downloaded dwmj/src/main/resources/WEB-INF/jsp/searchResults.jsp

<%@ page info="Search results page"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<%@ taglib prefix="fn" uri="http://java.sun.com/jsp/jstl/functions"%>

<%@page import="dwmj.domain.JarFile"%>
<html>
<head>
<title>Dude, Where's My JAR?</title>
<link href="css/dude.css" rel="stylesheet" type="text/css">
<script src="jquery/jquery.js"></script>
<script>
$(document).ready(function(){
  $(".summaryRow").click(function() {
    $(this).siblings().slideToggle("slow");
  });
  $(".downloadLink").click(function() {});
});
</script>
</head>
<body>
<form method="POST" action="search.html">
  <a href="search.html"><img src="images/dwj1-logo-50.png"
   align="middle" border="0"/></a>
  <input type="text" name="searchString" size="55"
   value="${param.searchString}" />&nbsp;
  <input type="submit" value=" Find My JAR " />
</form>
<div class="resultsHeader">
  Dude, I found <c:out value="${fn:length(jarFileList)}"/> JARs
</div>
<c:choose>
  <c:when test="${empty jarFileList}">
    <div style="text-align:center;">
      <h2>Where's your JAR, dude?</h2>
      <p>I couldn't find any JARs that match "<c:out
       value="${param.searchString}"/>".</p>
      <p>Try searching again with new search criteria.</p>
    </div>
  </c:when>
  <c:otherwise>
    <div>
      <div class="resultsList">
        <c:forEach items="${jarFileList}" var="jarFile">
          ...
        </c:forEach>
      </div>
    </div>
  </c:otherwise>
</c:choose>
</body>
</html>
```

如你所见，这个 JSP 比我们之前创建的要先进得多。除了布局更改和添加标志之外，这个 JSP 使用 jQuery[^1] 为结果列表添加了一些动态功能。它还使用外部样式表来定义结果页面的整体样式。因此，我们需要确保将 jQuery 文件和 CSS 文件包含在项目中。

[^1]: http://www.jquery.com

我使用的是打包的 jQuery JavaScript 文件的 1.2.6 版本。将 jquery-1.2.6.pack.js 放在 src/main/resources/jquery 中，以便它出现在片段内的 jquery 目录中。

至于 CSS 文件，它应该放在 src/main/resources/css 中。dude.css 文件如下：

```
Downloaded dwmj/src/main/resources/css/dude.css
body {
 font-family:arial;
}

.firstEntry {
 border-top: 1px solid #999999;
}

.entry {
 border-bottom: 1px solid #999999;
 font-size:small;
}

.summaryRow {
 font-weight:bold;
 font-size:small;
 width:100%;
}

.detailsRow {
 font-size:small;
 display:none;
 background-color:#eeeeee;
 width:100%;
}

.resultsList {
 margin-left:50px;
 margin-right:50px;
}

.resultsHeader {
 width:100%;
 background-color:#eeeeee;
 border-top:1px solid #000099;
 padding:1px;
 font-size:small;
}





.label {
 text-align:right;
 font-weight:bold;
}

.pomDependency {
 font-family:monospace;
 white-space: pre;
 border-top: 1px solid black;
 border-bottom: 1px solid black;
}

现在所有Web工件都已就位，我们几乎可以构建片段并尝试使用它了。但首先，我们需要确保构建的是片段，而不是常规包。

## 指定片段主机

到目前为止，本章中我们所做的大部分工作都是典型的Web设计工作。无论我们是否使用OSGi，在创建任何Web应用程序时，可能都会创建CSS和HTML文件，使用JavaScript，并设计Logo图形。

但是现在，在构建片段之前，我们需要最终完成那一点与OSGi相关的工作，将此包变成片段包。我们需要在osgi.bnd文件中指定Fragment-Host:：

```
### Use this file to add customized Bnd instructions for the bundle
#
```

```
Fragment-Host: com.dudewheresmyjar.web
```

在这种情况下，我们指定片段将由符号名为com.dudewheresmyjar.web的包托管。这恰好是我们Web包的符号名。因此，当我们将片段与Web包一起部署时（如下一页的图8.2所示），包中的JSP、CSS和图像文件将在运行时合并到Web包中——就好像它们一直都在Web包中一样。

同样，Fragment-Host:（除了必需的Bundle-SymbolicName:标头之外）是创建片段包所需的全部内容。现在让我们构建它并尝试一下。

![](img/1e753e1355d8d3dca5fccacb660e00a3_166_0.png)

图8.2：在OSGi框架中一起部署时，UI片段将JSP、CSS和图像文件附加到Web包。

## 8.3 尝试一下

在启动OSGi框架并看到UI片段应用到Web包之前，我们需要构建它：

```
ui% mvn install
[INFO] Scanning for projects...
...
[INFO]
-------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
-------------------------------------------------------------
[INFO] Total time: 7 seconds
[INFO] Finished at: Fri Mar 20 22:22:40 CDT 2009
[INFO] Final Memory: 13M/30M
-------------------------------------------------------------
ui%
```

构建成功，所以我们准备好了，对吧？不完全是。我们首先需要做一点清理工作。

## 清理Web包

关于片段，我还没告诉你的一件事是，它们只能向其托管包添加新内容。它们不能替换主机的任何现有内容。由于我们的Web包在其WEB-INF/jsp目录中已经有searchForm.jsp和searchResults.jsp，UI片段将无法用新的JSP文件替换它们。因此，如果我们的UI片段要产生任何效果，我们需要清理Web包，删除应用程序JSP文件的旧版本：

```
ui% cd ../web
web% rm -R src/main/webapp/WEB-INF/jsp
web%
```

重建Web包后，我们终于可以试试我们的UI片段了。

## 启动应用程序

与往常一样，我们将使用pax-provision启动OSGi框架，安装并启动我们的包，从而启动我们的应用程序。一切启动后，让我们发出ss命令来查看OSGi框架中的包，重点关注Web包和我们的UI片段：

```
osgi> ss
```

框架已启动。

| id | 状态 | 包 |
|---|---|---|
| 0 | ACTIVE | org.eclipse.osgi_3.4.2.R34x_v20080826-1230 |
| 1 | ACTIVE | org.eclipse.osgi.util_3.1.300.v20080303 |
| 2 | ACTIVE | org.eclipse.osgi.services_3.1.200.v20070605 |
| ... | ... | ... |
| 35 | ACTIVE | com.dudewheresmyjar.web_1.0.0.SNAPSHOT |
| 36 | RESOLVED | com.dudewheresmyjar.dwmj.ui_1.0.0.SNAPSHOT<br>Master=35 |

```
osgi>
```

请注意，Web包（id=32）和UI片段（id=33）相互引用。Web包的条目包含Fragments=33，这表明Web包由ID为33的片段增强。至于片段，它包含Master=32，表明该项目是一个片段，并由ID为32的包托管。

2. 还要注意，“Fragments”是复数。这是因为一个包可以托管多个片段。另一方面，一个片段只能由一个包托管。

![](img/1e753e1355d8d3dca5fccacb660e00a3_168_0.png)

图8.3：应用UI片段后的搜索结果页面

你可能还注意到，UI片段似乎卡在RESOLVED状态，而不是ACTIVE。这是因为片段本身不执行任何操作，因此永远不会真正启动。与常规包一样，RESOLVED状态表示片段的依赖项已满足，但片段在包生命周期中只能走到这里。

让我们看看我们劳动的成果。打开Web浏览器，将其指向http://localhost:8080/dude。你应该会看到新的、更具视觉吸引力的主页。现在让我们尝试提交搜索。我搜索*spring*时找到的结果如图8.3所示。

结果集中的每一行都包括Maven组ID、工件ID和版本号，以及下载JAR文件的链接。此外，由于我们使用了jQuery的slide-toggle动画，你可以单击一行来展开它以查看更多信息。再次单击将折叠该行。

3. 请注意，我在此搜索中使用的索引是通过仅爬取存储库的一个子集创建的。你的结果可能会有所不同，具体取决于你爬取的存储库以及提交搜索时索引中包含的项目。

当然，我们还可以在应用程序的表现层做很多事情（比如对结果集进行分页），但本章的主要主题是如何开发片段包，其次是如何使用片段将应用程序的外观与其功能分开。

在本章中，我们了解了如何使用OSGi片段用额外内容扩展包。具体来说，我们用视觉内容扩展了应用程序的Web包，将应用程序视图与其控制器解耦。实际上，本章中创建的片段包含了我们应用程序的“皮肤”。

然而，除了将片段用作JSP和CSS的容器之外，我们还可以用片段做很多事情。什么样的事情？在上一章中，是一个片段告诉Spring-DM，我们更愿意使用Jetty而不是Tomcat作为Web容器。在本书结束之前，我们还将看到另外两个解决截然不同问题的片段。

说到完成本书，该应用程序在功能和视觉上都已完善。我们没有理由不能将其部署到生产环境——除了我们还不知道如何部署OSGi应用程序。这就是我们将在下一章中弄清楚的事情。

# 第三部分

## 收尾工作

## 生产环境中的OSGi

到目前为止，我们一直使用Pax Construct开发我们的包——它一直很好地为我们服务。我们不仅使用它来构建应用程序的项目结构，还严重依赖其pax-provision命令来运行应用程序。

但是Pax Construct是一个开发工具，期望它在生产环境中可用是不合适的，甚至可能是不合理的。随着我们的应用程序从开发阶段进入QA或生产环境，我们需要一种不依赖pax-provision来运行应用程序的方法。

在本章中，我们将从Pax Construct项目中提取包到一个可直接运行的分发版中。在此过程中，我们还将解决一些问题，使我们的应用程序走出开发阶段并具备生产就绪能力。

## 9.1 分发应用程序

表面之下，Pax Construct的pax-provision脚本使用了一个名为Pax Runner的不同OSGi项目。Pax Runner的使命是启动OSGi框架，并安装和启动一组包。这听起来正是我们需要的。幸运的是，Pax Runner可以在没有Pax Construct的情况下使用，所以我们将使用它。

但首先，我们需要一种方法将我们的应用程序包从Pax Construct环境中提取出来，放入Pax Runner可用的分发版中。




### 发布一个版本

到目前为止，我们一直处于开发模式，并将项目版本保持在 1.0.0-SNAPSHOT。但现在，当我们创建一个分发版以将项目投入生产时，最好将版本号提升到最终的 1.0.0，然后从 1.0.0 项目构建我们的分发 zip 文件。

由于我们的项目基于 Pax Construct（而 Pax Construct 本身基于 Maven），我建议使用 Maven 发布插件。该插件负责提升版本号的工作，甚至在执行发布之前确保项目处于可发布状态。发布插件的详细信息超出了本书的范围，但如果您想了解更多，请访问发布插件主页。

- http://maven.apache.org/plugins/maven-release-plugin

### 创建分发项目

由于我们的项目基于 Maven（多亏了 Pax Construct），我们有机会使用 Maven 的 assembly 插件。assembly 插件是将项目构件和依赖收集到 zip 文件中以进行分发的完美方式。我们只需要一个项目，其中包含 assembly 插件要收集的所有 bundle 作为依赖。

幸运的是，我们的应用程序需要的绝大多数 bundle 已经在一个 Maven POM 文件中列出。每次我们使用 pax-import-bundle 将依赖 bundle 添加到项目时，它都会在 provision 目录的 pom.xml 文件中添加一个 dependency 元素。因此，我们将以 provisioning pom.xml 为基础创建分发项目的 pom.xml 文件，以便它继承其依赖。

首先，创建分发项目。Pax Construct 在这里帮不了我们太多，因此我们将求助于标准 DOS/shell 命令：

```
dwm$% mkdir dist
dwm$% cd dist
dist%
```

然后，我们将在 dist 目录中开始创建 Maven pom.xml 文件。

下载 wmps-dst/pom.xml

```
<project xmlns="http://maven.apache.org/POM/4.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
    http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <relativePath>../provision/</relativePath>
    <groupId>com.dudewheresmyjar.dude.build</groupId>
    <artifactId>provision</artifactId>
    <version>1.0.0</version>
  </parent>

  <groupId>com.dudewheresmyjar</groupId>
  <artifactId>distribution</artifactId>
  <packaging>pom</packaging>
  <name>Dude, Where's My JAR? Application Packager</name>

  <version>1.0.0</version>

  <repositories>
    <repository>
      <id>OPS4J</id>
      <url>http://repository.ops4j.org/maven2/</url>
    </repository>
    <repository>
      <id>com.springsource.repository.bundles.external</id>
      <name>SpringSource Enterprise Bundle Repository (External Bundles)</name>
      <url>http://repository.springsource.com/maven/bundles/external/</url>
    </repository>
  </repositories>

  <build>
    <plugins>
      <plugin>
        <artifactId>maven-assembly-plugin</artifactId>
        <configuration>
          <finalName>dude-${project.version}</finalName>
          <descriptors>
            <descriptor>src/main/assembly/assembly.xml</descriptor>
          </descriptors>
        </configuration>
      </plugin>
    </plugins>
  </build>

  <dependencies>
  </dependencies>
</project>
```

通过将分发 pom.xml 基于 provisioning pom.xml，分发项目将继承 provisioning pom.xml 中的所有依赖。这将使这些依赖可供 assembly 插件用于放置在分发 zip 文件中。

但这还不够。虽然项目的许多依赖都在 provisioning pom.xml 文件中列出，但也有一些没有。首先，我们自己的项目 bundle（domain、spider、index、web 和 ui）不在 provisioning pom.xml 文件中。因此，我们需要自己将这些依赖添加到分发 pom.xml 中：

下载 dwms/pom/dist/pom.xml

```
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>domain</artifactId>
<version>${project.version}</version>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>spider</artifactId>
<version>${project.version}</version>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>index</artifactId>
<version>${project.version}</version>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>web</artifactId>
<version>${project.version}</version>
<type>war</type>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar.duke</groupId>
<artifactId>ui</artifactId>
<version>${project.version}</version>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar.duke</groupId>
<artifactId>org.compass-project.compass</artifactId>
<version>2.1.1-SNAPSHOT</version>
</dependency>
```

由于我们将使用 Pax Runner，需要确保它可用。

下载 dwmp/dist/pom.xml

```
<dependency>
<groupId>org.ops4j.pax.runner</groupId>
<artifactId>pax-runner</artifactId>
<version>0.17.0</version>
</dependency>
```

最后，我们需要确保包含 OSGi 框架本身。如果不包含 Equinox bundle，Pax Runner 在启动应用程序时会尝试自行获取它们。但如果我们将这些 bundle 包含在分发中，就可以省去它的麻烦：

下载 dwmp/dist/pom.xml

```
<dependency>
<groupId>org.eclipse</groupId>
<artifactId>osgi</artifactId>
<version>3.4.2.v20080826-1230</version>
</dependency>
<dependency>
<groupId>org.eclipse.osgi</groupId>
<artifactId>equinox.util</artifactId>
<version>3.1.300.v20080303</version>
</dependency>
<dependency>
<groupId>org.eclipse.osgi</groupId>
<artifactId>services</artifactId>
<version>3.1.200.v20070605</version>
</dependency>
```

现在让我们将注意力转向 assembly 插件。请注意，它被配置为创建一个基名称包含 "dude-" 和项目版本的 assembly。至于 assembly 中包含的内容，插件会参考 src/main/assembly/assembly.xml 中的描述符文件。接下来，让我们创建该描述符文件。

### 定义分发

同样，我们需要手动创建存放 assembly 描述符的目录。使用 Unix mkdir 命令：

```
dist% mkdir -p src/main/assembly
dist%
```

现在，在 src/main/assembly 目录中，我们将创建以下 assembly.xml 文件：

```
<assembly>
  <formats>
    <format>zip</format>
  </formats>
  <dependencySets>
    <dependencySet>
      <useTransitiveDependencies>false</useTransitiveDependencies>
      <outputDirectory>/lib</outputDirectory>
      <includes>
        <include>*:*:*</include>
        <include>org.eclipse.osgi:org.eclipse.equinox.cm:*</include>
      </includes>
      <excludes>
        <exclude>org.eclipse.*</exclude>
        <exclude>org.eclipse.osgi:org.eclipse.osgi</exclude>
        <exclude>org.eclipse.osgi:org.eclipse.osgi.services</exclude>
        <exclude>org.eclipse.osgi:services</exclude>
        <exclude>org.eclipse.osgi:util:*</exclude>
        <exclude>org.ops4j.pax.runner:*</exclude>
      </excludes>
    </dependencySet>
    <dependencySet>
      <outputDirectory>/bin</outputDirectory>
      <includes>
        <include>org.ops4j.pax.runner:*</include>
      </includes>
    </dependencySet>
  </dependencySets>
  <repositories>
    <repository>
      <outputDirectory>/equinox</outputDirectory>
      <includes>
        <include>org.eclipse:*</include>
        <include>org.eclipse.osgi:*</include>
      </includes>
    </repository>
  </repositories>
  <fileSets>
    <fileSet>
      <directory>src/main/etc</directory>
      <fileMode>0755</fileMode>
      <outputDirectory></outputDirectory>
    </fileSet>
  </fileSets>
</assembly>
```

这个 assembly 描述符有点复杂，所以让我们逐行分析它。

首先，第 2 到 4 行告诉 assembly 插件我们想要创建一个 zip 文件。由于我们将 assembly 插件配置为最终名称为 dude-${project.version}，这意味着 assembly 插件将生成一个名为 dude-1.0.0.zip 的文件。

接下来是两个依赖集（第 6 到 29 行），用于将项目依赖拉入 assembly。第一个依赖集（第 7 到 22 行）将把项目的所有依赖放在 assembly 的 lib 目录中。也就是说，它会放置所有依赖，除了 group ID 为 org.eclipse、org.eclipse.osgi 或 org.ops4j.pax.runner 的依赖。我们需要将这些依赖放在 assembly 的其他位置。

第二个依赖集（第 23 到 28 行）将 Pax Runner JAR 文件放在 assembly 的 bin 目录中。稍后，我们将创建一个执行此 JAR 以启动应用程序的脚本。

但首先，我们继续使用 <repositories> 元素（第 31 到 39 行）探索 assembly 描述符。当 Pax Runner 启动时，它会尝试从 Maven 仓库安装 Equinox bundle。通常，该仓库会位于互联网上的某个位置。但为了避免启动期间不必要的网络通信，我正在使用 <repositories> 在 assembly 内部创建一个微型 Maven 仓库。这样，Pax Runner 就能从 equinox 目录中找到 Equinox bundle，而无需访问互联网。

最后，<fileSets> 元素（第 41 到 47 行）会收集 src/main/etc 目录中的所有构件，并使其在 assembly 的根目录中可用。具体来说，这将收集启动脚本。并且它会将其模式设置为 0755，使其在 Unix 文件系统中可执行。

说到启动脚本，那是我们要添加到分发项目的最后一件事了。

### 启动脚本

请回顾，assembly 描述符中的一个依赖集将 Pax Runner JAR 文件放在 assembly 的 bin 目录中。Pax Runner 作为可执行 JAR 文件提供，但它无法自行启动。因此，我们需要创建一个运行该 JAR 文件的脚本：

下载 wdmj/start/etc/main/etc/bin/start.sh

```
exec java -jar pax-runner-0.17.0.jar
```




这是一个相当简单的脚本，它只是将 JAR 文件作为参数传递给 Java 的 -jar 参数。从那里，JVM 启动，加载 Pax Runner，并开始运行 OSGi 框架。

但事情远不止于此。默认情况下，Pax Runner 从同一目录中名为 runner.args 的文件读取其参数。所以，让我们启动编辑器，在 dist/src/main/etc/bin 中创建以下 runner.args 文件：

```
--platform=equinox
--repositories=file:../equinox
scan-dir:../lib
```

第一个参数 --platform=equinox 告诉 Pax Runner 我们想要使用 Equinox（而不是其默认值 Felix）。我们使用 --repositories=file:../equinox 告诉它，从我们让 assembly 插件为我们创建的迷你仓库中检索 Equinox bundle。最后，scan-dir:../lib 告诉 Pax Runner 扫描 lib 目录，并安装和启动它在那里找到的所有 bundle。

### 分发打包

既然我们已经定义了分发包的外观，现在可以让 Maven 来创建它。为此，我们需要让 Maven 运行 assembly:assembly 目标：

```
dist% mvn assembly:assembly
[INFO] Scanning for projects...
...
[INFO]
[INFO] BUILD SUCCESSFUL
...
[INFO] Total time: 36 seconds
[INFO] Finished at: Fri Mar 20 23:00:12 CDT 2009
[INFO] Final Memory: 11M/30M
...
dist%
```

Maven 完成后，target 目录中会有一个 ZIP 文件。你可以将该 ZIP 文件解压到任何想要安装应用程序的地方。不过，现在让我们先将其解压到 target 目录中进行试用：

```
dist% cd target/
target% unzip dude-1.0.0.zip
Archive:  dude-1.0.0.zip
...
dude-1.0.0%
```

```
dude/
|--bin/
|  |--start.sh
|  |--pax-runner-0.16.0.jar
|--equinox/
|  |--org/eclipse/osgi/...
|--lib/
```

图 9.1：分发 ZIP 文件的结构

解压分发包后，你会得到一个名为 dude-1.0.0 的新目录。目录内容如图 9.1 所示。

在分发目录中，我们找到三个子目录：

- bin：此目录包含 start.sh 启动脚本以及 Pax Runner JAR 文件
- equinox：此目录是 Maven 迷你仓库，包含 Pax Runner 将加载的 Equinox bundle
- lib：此目录包含我们的应用程序所需的所有其他 bundle。这包括第三方库以及我们自己的 domain、index、spider、web 和 ui bundle。

一切看起来都正常，所以让我们尝试启动应用程序。在开发时，我们会使用 pax-provision 来启动它。但这是一个生产分发包，因此我们将改用 start.sh 脚本：

```
dude-1.0.0% cd bin
bin% start.sh
```

![](img/1e753e1355d8d3dca5fccacb660e00a3_179_0.png)

Pax Runner (0.17.2) 来自 OPS4J - http://www.ops4j.org

...

osgi>

从 osgi> 提示符可以看出，一切似乎都已成功启动。你也可以发出 ss 命令来查看我们所有的 bundle 都已启动。但检查应用程序是否成功启动的最佳方法是打开网页浏览器，将其指向 http://localhost:8080/dude/。请放心试试——我等着。除非出现任何意外（毕竟这是软件，总有出乎意料的可能），你应该会看到“Dude. Where’s My JAR?”主页。

一切看起来都准备就绪。那么，让我们发布它！对吧？好吧，先抑制一下热情。我看到至少有一个我们需要解决的问题。

启动应用程序后，我们会看到熟悉的 Equinox osgi> 提示符。在开发期间这很方便，但我们不确定是否希望在生产运行时暴露它。这为捣乱者提供了走到服务器前并随意停止或卸载我们 bundle 的可能性——或者更糟，安装他们自己的 bundle 来捣乱。我们需要锁定 Equinox 控制台。

## 9.2 添加管理控制台

幸运的是，通过向 Pax Runner 参数添加 --noConsole 参数，可以非常简单地关闭 Equinox 控制台：

```
--noConsole
--platform=equinox
--repositories=file:../equinox
scan-dir:../lib
```

如果现在启动应用程序，任何坏蛋都无法访问 Equinox 控制台并对我们的应用程序造成破坏。唯一的缺点是，虽然坏人无法访问控制台，我们也无法访问。如果我们需要更新 bundle 或执行其他管理任务怎么办？

如果有办法为 OSGi 框架提供安全访问，那该多好？

### 安装 Felix Web Console

如你可能已经猜到，有一种比标准 Equinox 控制台更安全的方法来管理 OSGi 框架。Felix 项目提供了 Felix Web Console，1 它为 OSGi 提供了基于 Web 的管理控制台。

1. http://felix.apache.org/site/apache-felix-web-console.html

### 通过 Telnet 访问 Equinox 控制台

访问 Equinox 控制台的另一个选项是让它监听一个 Telnet 端口。为此，我们需要将端口号传递给 Equinox 的 -console 选项。但由于 Pax Runner 隐藏了底层 OSGi 框架的细节，因此不太明显如何设置该选项。

诀窍是将 FRAMEWORK_OPTS 设置为包含 -console 选项。例如，如果我们希望 Equinox 控制台在端口 8888 上可用，我们的 runner.args 文件可能如下所示：

```
-DFRAMEWORK_OPTS="-console 8888" --platform=equinox --repositories=file:../equinox scan-dir:../lib
```

请注意，尽管这提供了一种访问 Equinox 控制台的替代方法，但它不涉及任何形式的安全性。任何拥有 Telnet 客户端并知道端口号的人都可以访问 Equinox 控制台。

等等。我们使用的是 Equinox，而不是 Felix。如果我们不使用 Felix，如何使用 Felix Web Console？

事实证明，Felix Web Console 并不特定于 Felix OSGi 实现，可以与任何 OSGi 框架实现一起使用。这一事实证明了 OSGi bundle 在所有 OSGi 实现之间的可移植性。

要添加 Felix Web Console，你需要做的就是向 OSGi 运行时添加几个 bundle。就我们的应用程序分发而言，这意味着将这些 bundle 作为 <dependency> 添加到分发项目的 pom.xml 文件中。首先，我们需要添加 Web 控制台 bundle 本身：

下载 wmps/dal/pom.xml
```
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.webconsole</artifactId>
<version>1.2.2</version>
</dependency>
```

Web 控制台 bundle 依赖于 Felix 服务组件运行时 (SCR)、Felix 首选项服务和 Felix Shell。

因此，我们还需要将这些依赖项添加到 pom.xml：

下载 wmps/dal/pom.xml
```
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.prefs</artifactId>
<version>1.0.2</version>
</dependency>
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.scr</artifactId>
<version>1.0.6</version>
</dependency>
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.shell</artifactId>
<version>1.0.2</version>
</dependency>
```

最后，Web 控制台需要一个 Web 服务器。我们已经安装了 Jetty bundle 来为应用程序提供 Web 前端。但 Web 控制台需要的是 OSGi HTTP Service 的实现，如 OSGi Service Compendium 第 102 节所定义。Jetty 本身不实现 HTTP Service，因此不适合提供 Web 控制台服务。

幸运的是，OPS4J 的朋友们提供了 Pax Web，这是 OSGi HTTP Service 的一个实现，应该能解决问题。我们将使用以下 `<dependency>` XML 将其添加到 pom.xml：

下载 wmps/dal/pom.xml
```
<dependency>
<groupId>org.ops4j.pax.web</groupId>
<artifactId>pax-web-service</artifactId>
<version>0.5.1</version>
</dependency>
```

由于 Pax Web 不在中央 Maven 仓库中，我们还需要将 OPS4J Maven 仓库添加到分发的 pom.xml 文件中：

下载 wmps/dal/pom.xml
```
<repositories>
<repository>
<id>OPS4J</id>
<url>http://repository.ops4j.org/maven2/</url>
</repository>
</repositories>
```





## 更改 Web 控制台的默认端口

Web 控制台的所有包都已就位，我们几乎准备好尝试 Web 控制台了。但首先，我们需要解决 Pax Web 和 Jetty 之间的一个小冲突。

将 Pax Web 加入后，我们有两个 Web 服务器在运行：Jetty 和 Pax Web。它们都默认监听端口 8080。如果现在启动应用程序，我们肯定会看到端口冲突，两个 Web 服务器中有一个将无法启动。

所以，让我们要求 Pax Web 监听端口 8888 而不是 8080。做到这一点的方法是将 org.osgi.service.http.port 系统属性设置为 8888（或您喜欢的任何端口号）。我们通常在启动 JVM 时使用 -D 选项来完成此操作。这里的问题是，我们需要确保在正确的 JVM 上设置该变量。

当我们在 start.sh 中启动 Pax Runner 时，我们启动了一个运行 Pax Runner 的 JVM。但随后，Pax Runner 启动另一个 JVM 来运行 Equinox。在 Pax Runner JVM 上设置 org.osgi.service.http.port 对我们没有任何好处，因为 Pax Runner 不了解 HTTP Service。我们需要在运行 Equinox 的 JVM 上设置该变量。为此，我们必须使用 Pax Runner 的 -vmOptions（在 runner.args 中）：

```
--noConsole
-vmOptions=-Dorg.osgi.service.http.port=8888
--platform=equinox
--repository=file:.../equinox
scan-dir:.../lib
```

如您所见，--vmOptions 告诉 Pax Runner 我们希望将一些选项传递给它启动以运行 Equinox 的 JVM。更具体地说，我们要求它传递 -Dorg.osgi.service.http.port=8888。

## 使用 Web 控制台

现在我们准备好尝试使用 Web 控制台了。首先，我们需要重新构建分发版（使用 mvn assembly:assembly）并解压生成的 ZIP 文件。然后，当我们启动应用程序（通过运行 start.sh 脚本）时，您应该能够导航到 http://localhost:8888/system/console 以访问 Web 控制台。输入用户名和密码后（默认情况下，用户名和密码均为 "admin"），您应该会看到一个看起来有点像下一页图 9.2 的页面。

![](img/1e753e1355d8d3dca5fccacb660e00a3_184_0.png)

图 9.2：Felix Web 控制台

从 Web 控制台，您将能够停止、启动、卸载和安装包。

总结一下，在本章中，我们将应用程序从其开发时的 Pax Construct 栖息地释放到了野外。我们将其所有包连同 Pax Runner 和启动脚本一起打包在一个准备分发的 ZIP 文件中。

到此为止，我们应该有一个可运行、可直接安装的应用程序和一个用于管理其包的 Web 控制台。但如果您和我一样，可能对 Web 控制台的安全性有点不安。当然，它受用户名和密码保护——但一个足够机灵的黑客很容易猜到 admin/admin 就能进入。我们需要一种方法来配置 Web 控制台以设置其用户名和密码。

但事实是，Web 控制台只是我们需要能够配置的应用程序的几个方面之一。我们还需要调整日志设置以及配置蜘蛛将爬取的仓库。

当我们在最后一章结束我们的 OSGi 冒险时，我们将看到如何通过使用 OSGi 配置管理服务来为我们的应用程序添加可配置性。

## 配置应用程序

OSGi 规范附带了一套标准服务的汇编，这些服务可能在 OSGi 框架中可用。我们已经提到了汇编中描述的几个服务：日志服务和 HTTP 服务。在本章中，我们将重点关注配置管理服务，以了解它如何用于配置我们应用程序的各个方面。

配置管理服务是负责向需要外部化配置的包和其他服务提供配置信息的服务。我不想用配置管理服务的低级细节来烦您，因为我们不会编写低级 OSGi API 来访问该服务。但是，如果您对配置管理服务的内部工作原理感兴趣，那么我将您引荐至 OSGi 服务汇编的第 104 节。1

1. http://www.osgi.org/Download/Release4V41

将配置管理服务添加到我们的应用程序中，只需在分发项目的 pom.xml 中添加一个 <dependency>：

```
Download wmps/data/pom.xml
<dependency>
    <groupId>org.eclipse.osgi</groupId>
    <artifactId>org.eclipse.equinox.cm</artifactId>
    <version>1.0.0.v20080509-1800</version>
</dependency>
```

这里我选择了配置管理服务的 Equinox 实现。但是，我同样可以轻松选择另一个配置管理服务的实现，例如 Felix 实现。

```
<dependency>
<groupId>org.apache.felix</groupId>
<artifactId>org.apache.felix.configadmin</artifactId>
<version>1.0.4</version>
</dependency>
```

配置管理服务已就位，准备开始向包提供配置数据。但是，它从哪里获取这些配置数据呢？为了回答这个问题，我们将转向 Pax 项目提供的另一个实用程序包：Pax ConfMan。

## 10.1 安装 Pax ConfMan

配置管理服务的一个优点是，它对配置数据的来源并不特定。不同的配置管理代理实现可能允许您从 LDAP、关系数据库或基于 Web 的控制台等来源向配置管理服务提供配置数据。请原谅我老派，但我喜欢使用基本的 Java 属性文件来配置我的应用程序。因此，我偏爱 Pax ConfMan，一个基于属性文件的配置管理代理。

要将 Pax ConfMan 添加到我们的应用程序中，我们必须将其作为 <dependency> 添加到分发项目的 pom.xml 中：

```
<dependency>
<groupId>org.ops4j.pax.confman</groupId>
<artifactId>pax-confman-propsloader</artifactId>
<version>0.2.2</version>
</dependency>
```

我们还需要告诉 ConfMan 在哪里查找属性文件。默认情况下，ConfMan 在名为 runner/configurations 的目录中查找。问题是，runner 目录是 Pax Runner 的工作目录，在我们第一次启动应用程序之前不存在。这使得它成为我们放置配置详细信息的一个非常不方便的地方。

相反，让我们让 ConfMan 在名为 conf 的目录中查找，该目录与 bin、lib 和 equinox 目录同级。为此，我们将通过 Pax Runner 的 --vmOptions 添加一个额外的系统属性值：

```
--noConsole
--vmOptions=-Dorg.osgi.service.http.port=8888
--bundles=configuration.location=.../../conf
--platform=equinox
--repository=file:.../equinox
scan-dir:../lib
```

（请注意，--vmOptions 定义被分成两行以适应页面，在实际的 runner.args 文件中应为单行。）

请注意，由于 ConfMan 的基目录最终是 Pax Runner 工作目录（位于 bin/runner），我们必须使用相对路径，向上回溯两个目录到应用程序分发的根目录。

## 10.2 配置 Web 控制台

现在 ConfMan 已就位，配置 Felix Web 控制台只需为 ConfMan 创建一个属性文件即可。具体来说，我们需要在 conf 目录下名为 services 的目录中创建一个名为 org.apache.felix.webconsole.internal.servlet.OsgiManager.properties 的文件。

这真是一个拗口的名字。让我解释一下该属性文件是如何命名的。

当包使用配置管理服务时，它使用持久标识符（PID）向配置管理服务标识自身。ConfMan 通过查找基名为要配置的包的 PID 的属性文件来查找配置详细信息。事实证明，Web 控制台的 PID 是 org.apache.felix.webconsole.internal.servlet.OsgiManager——这解释了我们将赋予属性文件的名称。然而，为了解释 services 目录，我必须先解释一下配置管理服务的工作原理。

简而言之，配置管理服务可以配置两种类型的东西：托管服务和托管服务工厂。托管服务是配置管理服务向包提供其配置数据的类。通常，配置的包只需要一个托管服务的实例（ConfMan 使用 services 目录中的属性文件对其进行配置）。但如果，



| 属性 | 默认值 | 作用 |
| :--- | :--- | :--- |
| realm | OSGi Management Console | 提示用户输入管理员凭据时 HTTP 身份验证域的名称 |
| username | admin | 管理员用户名 |
| password | admin | 管理员密码 |
| manager.root | /system/console | Web 控制台应用程序的上下文根 |
| default.render | bundles | 要在 Web 控制台中显示的默认页面名称 |

图 10.1: 用于配置 Felix Web Console 的属性

出于某种原因，它需要许多托管服务，您将通过托管服务工厂（ConfMan 使用工厂目录中的属性文件对其进行配置）来配置该 bundle。

由于 Web 控制台通过单个托管服务进行配置，其属性文件将位于 services 目录中。

在 Web 控制台属性文件中，我们可以配置多项内容。Felix Web Console 可配置的属性如图 10.1 所示。

还记得我们对 Web 控制台的默认用户名和密码不太满意吗。那么，先来配置它们：

```
username=dudeadmin
password=letmein01
```

现在，仅为了好玩，我们还可以调整身份验证域，使登录框更适合我们的应用程序：

```
realm=Dude, Where's My JAR? Administration
```

并且，让我们将应用程序路径调短一些：

```
manager.root=/admin
```

这就搞定了。现在，当我们重新构建分发版并重启应用程序（使用 start.sh）时，Web 控制台将可在 http://localhost:8888/admin 上使用，我们需要使用用户名 "dude-admin" 和密码 "letmein01" 登录。您还会注意到，登录对话框将应用程序标识为 Dude, Where's My JAR? Administration。

Web 控制台并非我们可以使用配置管理服务和 Pax ConfigMan 配置的唯一东西。让我们看看如何使用它们来调整应用程序的日志记录。

## 10.3 调整日志记录

您可能已经注意到，启动应用程序后，控制台会输出大量信息。造成这种情况有三个原因：

- 我们没有要求 Pax Runner 不要告诉我们它所做的一切。
- 我们没有配置 Pax Logging 将日志记录到文件而不是控制台。
- 默认日志级别为 TRACE。

Pax Runner 的冗长输出易于修复。要让 Pax Runner 运行得更安静一些，我们需要向 Pax Runner 参数文件添加两行：

```
--downloadFeedback=false
--log=NONE
--noConsole
--vmOptions=-Dorg.osgi.service.http.port=8888
-Dbundles.configuration.location=../conf
--platform=equinox
--repositories=file:./equinox
scan-dir:../lib
```

（与之前一样，--vmOptions 定义被分成两行以适应页面，在实际的 runner.args 文件中应为单行。）

第一个参数 --downloadFeedback 告诉 Pax Runner 在下载 bundle 时不要告诉我们它在做什么。这包括关于将 bundle 从 lib 目录复制到 Pax Runner 工作目录的任何反馈。至于 --log=NONE，这将告诉 Pax Runner 不要自行记录任何日志。

这两个参数会让 Pax Runner 运行得更安静，但不会阻止我们的 bundle（或任何依赖 bundle）记录其活动。要控制应用程序及其依赖 bundle 的日志记录，我们需要配置 Pax Logging。事实证明，Pax Logging 可以通过配置管理服务进行配置。

Pax Logging 的 PID 是 "org.ops4j.pax.logging"，因此我们需要在 conf/services 下创建一个名为 org.ops4j.pax.logging.properties 的文件。由于我们通过其 Log4j API 使用 Pax Logging，可以通过用 Log4j 配置填充 org.ops4j.pax.logging.properties 来配置 Pax Logging。例如：

```
Domain load: file:lib/etc/org.ops4j.pax.logging.properties
log4j.rootLogger=WARN, file
log4j.appender.file=org.apache.log4j.DailyRollingFileAppender
log4j.appender.file.threshold=INFO
log4j.appender.file.File=/Users/wallsc/logs/dude.log
log4j.appender.file.MaxBackupIndex=20
log4j.appender.file.MaxFileSize=20MB
log4j.appender.file.layout=org.apache.log4j.PatternLayout
log4j.appender.file.layout.ConversionPattern=%d [%t] %-5p %c - %m%n
```

在这里，我不仅将日志级别收紧到了 WARN，还将其配置为记录到滚动日志文件而不是控制台。重新构建分发 ZIP、解压缩并启动应用程序后，您会注意到输出到控制台的噪音大大减少。（在 Pax Logging bundle 启动之前，仍会有一些日志输出到控制台。）

配置 Web 控制台和日志框架是一回事。但是配置我们自己的应用程序部分呢？让我们看看如何通过配置 spider 和 index 服务，将配置贴近实际。

## 10.4 配置应用程序详细信息

在开发 index bundle 时，我们稍微作弊了一下，在 Spring 上下文定义中硬编码了 Compass 索引的路径。我们在 spider bundle 中又作弊了一次，硬编码了 Maven 仓库的 URL。这让我们度过了本书的大部分内容。但现在，当我们准备将应用程序部署到生产环境时，我们真的需要能够外部配置这些详细信息。

幸运的是，Spring-DM 可以以两种不同的方式帮助我们：

- 通过使用 OSGi 配置管理服务中的值来补充 Spring 的属性占位符功能
- 通过使用从 OSGi 配置管理服务获取的值来自动装配 Spring bean 属性

让我们先看看如何使用 Spring 的属性占位符功能来配置 index bundle 的索引路径。然后，我们将使用 Spring-DM 对从配置管理服务自动装配 bean 属性的支持来配置 spider bundle 的 Maven 仓库 URL。

### 使用属性占位符配置 Spring Bean

Spring 框架支持使用名为 <util:property-placeholder> 的实用元素来外部化配置详细信息。这个方便的元素使得可以将 Spring 上下文定义中的硬编码值替换为占位符变量。然后，在运行时，Spring 会将这些占位符替换为来自某个独立属性值源的值。

例如，使用 <util:property-placeholder>，我们可以用占位符变量替换掉 Compass 索引的硬编码路径：

```
<compass:compass name="compass" >
<compass:connection>
<compass:file path="${index.location}"/>
</compass:connection>
<compass:mappings>
<compass:class name="dwmj.domain.JarFile"/>
</compass:mappings>
</compass:compass>
```

我们没有为索引配置特定路径来配置 Compass，而是给它一个名为 ${index.location} 的占位符变量。我们将使用 <util:property-placeholder> 将该占位符变量替换为在其他地方配置的值。

通常，<util:property-placeholder> 从其 location= 属性指定的属性文件中提取属性值。但我们希望它从 OSGi 配置管理服务中提取配置详细信息。这意味着我们将使用一些特殊的 Spring 技巧。

从 Spring 2.5.6 开始，<util:property-placeholder> 具有一个新的 properties-ref= 属性，用于指示它应从另一个类型为 java.util.Properties 的 Spring bean 中提取其属性值。

例如，我们可以将以下 XML 添加到 index bundle 的 index-context.xml 中：

```
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:compass="http://www.compass-project.org/schema/spring-core-config"
xmlns:ctx="http://www.springframework.org/schema/context"
xsi:schemaLocation="http://www.springframework.org/schema/beans
http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
http://www.compass-project.org/schema/spring-core-config
http://www.compass-project.org/schema/spring-compass-core-config-2.0.xsd
http://www.springframework.org/schema/context
http://www.springframework.org/schema/context/spring-context.xsd">
<!-- ... -->
<ctx:property-placeholder properties-ref="cmProps" />
<!-- ... -->
</beans>
```

在这种情况下，properties-ref 属性指定 <util:property-placeholder> 应引用 ID 为 cmProps 的另一个 Spring bean。推测，cmProps bean 是 java.util.Properties 的一个实例。

但是，配置管理服务从何介入？

事实证明，Spring-DM 在一个 compendium Spring 命名空间中提供了一个 <osgix:cm-properties> 元素。该元素从配置管理服务读取属性，并在 Spring 上下文中创建一个保存这些属性值的 bean。巧合的是，<osgix:cm-properties> 创建的 bean 是 java.util.Properties 类型——非常适合注入到 <util:property-placeholder> 中。

因此，如果我们打算使用 OSGi 配置管理服务为 <util:property-placeholder> 提供属性，那么我们需要将以下 <osgix:cm-properties> 添加到 index-osgi.xml 中：

```
<beans xmlns="http://www.springframework.org/schema/osgi"
xmlns:osgi="http://www.springframework.org/schema/osgi-compendium"
xmlns:beans="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://www.springframework.org/schema/osgi
http://www.springframework.org/schema/osgi/spring-osgi.xsd
http://www.springframework.org/schema/osgi-compendium
http://www.springframework.org/schema/osgi-compendium/spring-osgi-1.2.xsd
http://www.springframework.org/schema/beans
http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">
```





![](img/1e753e1355d8d3dca5fccacb660e00a3_193_0.png)

图 10.2：Spring-DM 的 <osgix:cm-properties> 从 OSGi 配置管理服务中拉取配置详细信息，并使其可供 Spring 的属性占位符功能使用。

```xml
<osgix:cm-properties id="cmProps" persistent-id="dwmj.index">
  <beans:prop key="index.location">/tmp/dude/index</beans:prop>
</osgix:cm-properties>
<service ref="indexService"
   interface="dwmj.index.IndexService" />
</beans:beans>
```

如图 10.2 所示，persistent-id= 属性指定 <osgix:cm-properties> 应使用 dwmj.index 作为其 PID 来查询配置管理服务。因此，我们需要创建一个新的 dwmj.index 属性文件：

```
Download dwmj/ds/aria/main/etc/cfg/services/dwmj.index.properties
index.location=/tmp/dude/index
```

## 使用 util:property-override 工具！

Spring 的 <util:property-placeholder> 不是在 Spring 中外部化配置的唯一方式。还有一个 <util:property-override> 元素，它可以覆盖 bean 的属性值，其中属性的键由 bean ID 和属性名称组成。

例如，使用 <util:property-override> 时，如果属性的键为 spider.repositoryUrl，则该属性的值将被注入到 ID 为 spider 的 bean 的 repositoryUrl 属性中。

如果你觉得 <util:property-override> 很有用，那么你可能会感兴趣的是，它还有一个 properties-ref 属性。这意味着你可以将 <osgix:cm-properties> 生成的 java.util.Properties 写入 properties-ref 属性，从而将 <util:property-override> 与 OSGi 配置管理服务一起使用。

还有 Spring 的 <util:property-placeholder> 在配置 Compass 时会插入到 ${index.location} 变量中的值。

请记住，我们只将 Pax ConfMan 添加到了分发构建中，而没有添加到 provisioning pom.xml。这意味着如果我们在开发环境中使用 pax-provision 运行应用程序，将不会有配置管理服务。这也意味着索引位置不会被填充。

换句话说，除非我们提供一个默认值，否则它不会被填充。这就是为什么我在 <osgix:cm-properties> 元素中嵌套了一个 <beans:prop> 元素。<beans:prop-element> 为 index.location 属性定义了一个默认值，以防配置管理服务不可用或未为该属性定义值。

## 从配置管理服务自动装配 bean 属性

在 OSGi 中配置 Spring bean 的更直接方法是使用 Spring-DM 的 <osgix:managed-service> 元素。当在 Spring <bean> 声明中嵌套时，这个方便的元素将使用从配置管理服务获取的值来自动装配 bean 的属性。

![](img/1e753e1355d8d3dca5fccacb660e00a3_195_0.png)

图 10.3：Spring-DM 的 <osgi:managed-service> 使用从 OSGi 配置管理服务拉取的值来自动装配 bean 的属性。

例如，考虑对 MavenSpider bean 进行以下更改：

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:osgi="http://www.springframework.org/schema/osgi-compendium"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/beans"
    http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
    http://www.springframework.org/schema/osgi-compendium
    http://www.springframework.org/schema/osgi-compendium
    spring-osgi-compendium-1.2.xsd">

<bean class="dmj.spider.internal.MavenSpider"
  init-method="run" destroy-method="stop">
  <osgi:managed-service persistent-id="dmj.spider"
    update-strategy="container-managed" />
  <constructor-arg ref="indexService" />
  <property name="repositoryUrl" value="http://repo2.maven.org/maven2/" />
  <property name="jarFilePopulators">
    <list>
      <bean class=
        "dmj.spider.internal.PomBasedJarFilePopulator" />
      <bean class=
        "dmj.spider.internal.JarContentBasedJarFilePopulator" />
    </list>
  </property>
</bean>
</beans>
```

通过在 bean 声明下添加 <osgi:managed-service>，我们要求 Spring-DM 自动将来自配置管理服务（PID 为 dmwj.spider）的值注入到 MavenSpider 的属性中。更具体地说，我们希望 Spring-DM 注入 repositoryUrl 属性。因此，我们需要确保在 dmwj.spider.properties 文件中包含 repositoryUrl 的值：

```
Download dmwj/dmwj/src/main/etc/conf/services/dmwj.spider.properties
repositoryUrl=http://www.dudewheresmyjar.com/repo/
```

Spring 上下文文件与属性文件之间的关系在上一页的图 10.3 中有所说明。

同样，配置管理服务仅在分发构建中可用。因此，如果无法从配置管理服务自动装配值（例如在使用 pax-provision 运行应用程序时），我们可以通过简单地使用 <property> 元素为属性提供默认值。<osgi:managed-service> 找到的任何值都将始终覆盖 <property> 指定的值。

## 10.5 配置 Web 服务器

我们已配置日志、Felix Web 控制台和应用程序的 Spring bean。在结束配置话题之前，我们还可以配置一件事：Web 服务器本身。

我们已配置为 Felix Web 控制台提供服务的 HTTP Service。但请记住，我们的应用程序是由单独的 Jetty 实例提供服务，而不是由 HTTP Service 提供服务。为我们的应用程序提供服务的 Web 服务器是一个完整的 Jetty（或 Tomcat）服务器，并且与 HTTP Service 分别配置。

配置应用程序 Web 服务器的诀窍是将配置文件封装在由 Web 服务器启动 bundle 托管的片段中。对于 Jetty，这意味着创建一个 jetty.xml 文件，并将其打包在由 Jetty 启动 bundle 托管的片段中。

我们需要做的第一件事是为我们的片段创建一个新的 bundle 项目。我们再次求助于老朋友 pax-create-bundle 脚本。由于我们不需要 pax-create-bundle 生成的示例 Java 文件，我们将确保将 interface 和 internals 设置设置为 false。

```
dwnjs% pax-create-bundle -p jetty -n jetty-config -g com.dudewheresmyjar
-v 1.0.0 --Dinterface=false
-Dinternals=false
[INFO] Scanning for projects...
[INFO] --------------------------------------------------------------
[INFO] Building com.dudewheresmyjar.dude (OSGi project)
[INFO] task-segment: [org.ops4j:maven-pax-plugin:1.4:create-bundle]
[INFO] --------------------------------------------------------------
[INFO] [aggregator:style
[INFO]
[INFO] Setting property: classpath.resource.loader.class => 'org.codehaus.plexus.velocity.ContextClassLoaderResourceLoader'.
[INFO] Setting property: velocimacro.messages.on => 'false'.
[INFO] Setting property: resource.loader => 'classpath'.
[INFO] Setting property: resource.manager.logwhenfound => 'false'.
[INFO] ************************************************************************
[INFO] Archetype created in dir: /Users/wallsc/Projects/bookProjects/CWOSC/Book/code/dwnjs/jetty-config
[INFO] --------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] --------------------------------------------------------------
[INFO] Total time: 9 seconds
[INFO] Finished at: Mon Jan 05 23:14:29 CST 2009
[INFO] Final Memory: 10M/19M
[INFO] --------------------------------------------------------------
dwnjs%
```

pax-create-bundle 完成后，项目中将只有两个文件：Maven pom.xml 文件和 osgi.bnd 文件。我们将保留 pom.xml 不变，但需要编辑 osgi.bnd 以包含一个 Fragment-Host 标头，用于标识托管片段的 bundle。因此，我们将用以下一行替换生成的 osgi.bnd 文件的全部内容：

```
Download dwnjs/jetty-config/osgi.bnd
Fragment-Host: org.springframework.osgi.jetty.start.osgi
```

Jetty 启动 bundle2 中包含一个默认的 Jetty 配置文件。但是，当启动 bundle 托管包含 /etc/jetty/xml 文件的片段时，它将优先使用片段的 Jetty 配置，而不是其自己的配置。

至于 /etc/jetty/jetty.xml 文件的内容，它是一个标准的 Jetty 配置文件，与你在非 OSGi 环境中用来配置 Jetty 的 jetty.xml 文件没有区别。这意味着你可以配置几乎

2. Jetty 启动 bundle 是符号名为 org.springframework.osgi.jetty.start.osgi 的那个 bundle。





Jetty的方方面面。例如，假设我们想要将Jetty监听HTTP请求的端口从8080（默认值）更改为8180。那么我们需要按照如下方式更改Jetty的通道连接器设置：

```
Download jetty/jetty-config/src/main/resources/etc/jetty.xml

<Call name="addConnector">
  <New class="org.mortbay.jetty.nio.SelectChannelConnector">
    <Set name="host"><SystemProperty name="jetty.host" /></Set>
    <Set name="port"><SystemProperty name="jetty.port" default="8180"/></Set>
    <Set name="maxIdleTime">30000</Set>
    <Set name="Acceptors">2</Set>
    <Set name="statsOn">false</Set>
    <Set name="confidentialPort">8143</Set>
    <Set name="lowResourcesConnections">5000</Set>
    <Set name="lowResourcesMaxIdleTime">5000</Set>
  </New>
</Call>
```

或者，假设我们想要调整Jetty的线程池设置。在这种情况下，我们将调整jetty.xml的以下部分：

```
Download jetty/jetty-config/src/main/resources/etc/jetty.xml

<Set name="ThreadPool">
  <!-- Default bounded blocking threadpool
  -->
  <New class="org.mortbay.thread.BoundedThreadPool">
    <Set name="minThreads">10</Set>
    <Set name="maxThreads">250</Set>
    <Set name="lowThreads">25</Set>
  </New>
</Set>
```

HTTP端口和线程池只是配置Jetty的两个示例，这些示例只是较大jetty.xml配置中的摘录。有关可以放入jetty.xml的内容的更多信息，请参阅Jetty的文档3。

3. http://docs.codehaus.org/display/JETTY/Jetty+Documentation

Jetty配置片段即将完成。剩下要做的唯一事情就是构建它。

```
jetty-config% mvn clean install
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Building jetty-config [jetty]
[INFO]    task-segment: [clean, install]
[INFO] ------------------------------------------------------------------------
...
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 9 seconds
[INFO] Finished at: Tue Jan 06 13:21:59 CST 2009
[INFO] Final Memory: 15M/27M
[INFO] ------------------------------------------------------------------------
jetty-config%
```

片段（以及我们在jetty.xml中的设置）就位后，下次启动应用程序时（无论是使用pax-provision还是运行发行版中的start-Dude.sh脚本），Jetty将在端口8180上为其提供服务，并应用我们可能做的任何其他调整。

在本章中，我们利用OSGi配置管理服务来配置应用程序的各个方面。这包括使用Spring-DM的配置支持，用配置管理服务中的配置详细信息替换Spring应用程序上下文中的值。

现在我们的应用程序已完成。此外，它由多个模块组成，每个模块都有内聚的目的，并与其他模块松散耦合。回顾模块化的优点，我们现在可以独立地开发和测试应用程序的每个模块。我们甚至可以用新版本或不同的实现替换任何模块，而不会对应用程序的其余部分产生影响。

我们的应用程序不仅已完成，我们使用OSGi和Spring创建模块化应用程序的冒险也已结束。这过程非常有趣，我想我们一路学到了一些东西。随着模块化在Java平台上越来越受到重视，您将准备好开发下一代利用OSGi的Web应用程序。

## Tomcat怎么样？

如果您选择Tomcat作为Web服务器而不是Jetty，则配置方式大致相同。您仍然需要创建一个片段。但是，Tomcat配置片段不应由名为org.springframework.osgi.jetty.start.osgi的bundle托管，而应由符号名为org.springframework.osgi.catalina.start.osgi的bundle托管。并且，Tomcat的配置不应在etc/jetty.xml中，而应在片段内的conf/server.xml中。conf/server.xml文件应是一个标准的Tomcat配置文件。

## 清单头

## A.1 OSGi R4头

- **Bundle-激活策略**
  指定框架在bundle启动后应如何激活它。

- **Bundle-激活器**
  标识用于启动和停止bundle的类的完全限定名。

- **Bundle-类别**
  类别名称的逗号分隔列表。

- **Bundle-类路径**
  包含在bundle中的一个或多个路径规范（JAR文件或目录）的逗号分隔列表。默认值为"."，表示bundle JAR文件的根目录。

- **Bundle-联系地址**
  提供bundle供应商的联系地址。

- **Bundle-版权**
  详细说明bundle的版权规范。

- **Bundle-描述**
  提供bundle的简要描述。

- **Bundle-文档URL**
  指定指向bundle文档的URL。

- **Bundle-本地化**
  标识bundle中可以找到本地化文件的位置。默认值为OSGI-INF/l10n/bundle。

- **Bundle-清单版本**
  声明此bundle遵循的OSGi规范版本。值为1（默认值）表示OSGi R3，而2表示OSGi R4。

- **Bundle-名称**
  为bundle定义简短、人类可读的名称。

- **Bundle-本机代码**
  指定包含在bundle中的本机代码库。

- **Bundle-必需执行环境**
  标识必须可用的一个或多个执行环境。

- **Bundle-符号名称**
  bundle的唯一、不可本地化的名称。按惯例，名称应基于反向域名。

- **Bundle-更新位置**
  指定可以从此处找到此bundle更新的URL。

- **Bundle-供应商**
  标识bundle的供应商。

- **Bundle-版本**
  指定bundle的版本。

- **动态导入-包**
  需要时动态导入的包的逗号分隔列表。

- **导出-包**
  指定由bundle导出的一个或多个包。

- **片段-主机**
  用于标识将作为bundle片段主机的bundle（通过其符号名称）。

- **导入-包**
  指定bundle用于导入的一个或多个包。

- **要求-包**
  指定此bundle所需的bundle。除非所需的bundle可用，否则无法解析此bundle。

# Spring-DM配置

Spring动态模块（Spring-DM）在消除发布和消费OSGi服务的麻烦方面效果显著，等等。它通过提供一些配置命名空间来实现大部分魔力，这些命名空间允许以声明方式将Spring bean发布为OSGi服务，并将消费的服务注入到Spring bean的属性中。

本附录列出了Spring-DM（截至1.2版）提供的配置命名空间。

## B.1 Spring-DM核心配置元素

Spring-DM的核心命名空间提供了一些用于在Spring中发布和消费OSGi服务的元素。要使用Spring-DM命名空间，请按如下方式将其包含在根元素中：

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:beans="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/osgi http://www.springframework.org/schema/osgi/spring-osgi.xsd
    http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">
...
</beans>
```

在这种情况下，它使用osgi前缀。或者，如果给定Spring上下文定义文件中的所有（或大部分）配置都是面向OSGi的，则应考虑将Spring-DM命名空间设为默认命名空间。这样，您就不需要为任何元素添加前缀，除非那些不属于Spring-DM命名空间的元素。





```
<beans:beans xmlns:beans="http://www.springframework.org/schema/beans"
    xmlns="http://www.springframework.org/schema/osgi"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/osgi
    http://www.springframework.org/schema/osgi/spring-osgi.xsd
    http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">
...
</beans:beans>
```

### <osgi:bundle>

定义表示 bundle 的 bean。当您需要以编程方式与 bundle 交互时，这很有用，因为您可以将 bundle bean 注入到将与 bundle 交互的 bean 中。

### Attributes

**action**
对 bundle 执行的生命周期操作。有效值：start, stop, install, uninstall, update。

**depends-on**
指定此 bundle 依赖的 bean。在命名的 bean 创建之前，不应创建 bundle bean。

**destroy-action**
当 bean 从 Spring 容器中移除时，对 bundle 执行的生命周期操作。有效值：start, stop, install, uninstall, update。

**location**
用于安装、更新和/或标识 bundle 的位置。

**start-level**
指定 bundle 的启动级别。默认值为 0。

**symbolic-name**
bundle 的符号名称。通常用于标识已安装的 bundle 以进行交互。

### <osgi:comparator>

定义用于对服务列表或集合进行排序的比较器。比较器可以是类型为 java.util.Comparator 的嵌套 Spring `<bean>`，也可以是 `<natural>` 元素以指示自然排序。

**Included in:** <osgi:list>, <osgi:set>。

**May contain:** <bean>, <osgi:natural>。

### <osgi:interfaces>

服务接口名称的集合。当嵌套在 <osgi:service> 中时，此元素定义服务应在 OSGi 服务注册表中宣传的一个或多个接口。当与 <osgi:reference>、<osgi:list> 或 <osgi:set> 一起使用时，它标识要消费的服务的接口。

**Included in:** <osgi:list>, <osgi:reference>, <osgi:service>, <osgi:set>。

**May contain:** <value>。

### <osgi:list>

定义与给定条件匹配的服务列表。列表成员是动态管理的，因为服务可能会来也可能会走。

**Included in:** <beans>。

**May contain:** <osgi:comparator>, <osgi:interfaces>, <osgi:listener>。

### Attributes

**bean-name**
指定与 bean-name 属性匹配的过滤表达式，该属性会自动为使用 <osgi:service> 元素发布的 bean 宣传。

**cardinality**
定义与服务的关系的基数。可以是 1..N，表示至少必须存在一个服务，或者 0..N，表示服务是可选的。如果未指定，则使用默认基数。

**comparator-ref**
引用实现用于对匹配服务进行排序的 Comparator 接口的 bean。

**context-class-loader**
定义在对引用的服务调用方法时如何管理上下文类加载器。如果为 client，上下文类加载器可以看到此 bundle 类路径中的所有类。如果为 service-provider，上下文类加载器可以看到导出服务的 bundle 的 bundle 类路径。如果为 unmanaged，则没有上下文类加载器管理。

有效值：client, service-provider, unmanaged。

默认值：client。

**depends-on**
指定此服务列表依赖的 bean。必须在创建服务列表之前创建命名的 bean。

**filter**
定义用于在服务注册表中选择匹配服务列表的 OSGi 过滤表达式。

**greedy-proxying**
指示是否将为服务导出的所有类（true）创建代理并对 bundle 可见，还是仅为指定的类（false）创建代理。默认值：false。

**interface**
获得的服务必须支持的服务接口。

### <osgi:listener>

定义在服务绑定或解绑时将收到通知的监听器。

**Included in:** <osgi:list>, <osgi:reference>, <osgi:set>。

### Attributes

**bind-method**
当服务绑定时，在引用的 <bean> 上调用的方法名称。

**ref**
对作为服务监听器的 <bean> 的引用。

**unbind-method**
当服务解绑时，在引用的 <bean> 上调用的方法名称。

### <osgi:natural>

为服务列表或集合指定自然排序。

**Included in:** <osgi:comparator>。

### Attributes

**basis**
选择自然排序是应用于服务本身还是应用于服务引用。

有效值：service, service-reference。

### <osgi:reference>

定义对 OSGi 服务注册表中服务的引用。

**Included in:** <beans>。

**May contain:** <osgi:interfaces>, <osgi:listener>。

### Attributes

**bean-name**
指定与服务宣传的 bean 名称匹配的过滤器的快捷方式，如果服务是使用 Spring-DM 的 <service> 元素发布的。

**cardinality**
规定服务引用的基数。基数可以是 0..1，表示可选引用（即，服务不必可用），或者 1..1，表示必需引用（服务必须可用）。

有效值：0..1, 1..1。

**context-class-loader**
定义在对引用的服务调用方法时如何管理上下文类加载器。如果为 client，上下文类加载器可以看到此 bundle 类路径中的所有类。如果为 service-provider，上下文类加载器可以看到导出服务的 bundle 的 bundle 类路径。如果为 unmanaged，则没有上下文类加载器管理。

有效值：client, service-provider, unmanaged。

默认值：client。

**depends-on**
指定此服务列表依赖的 bean。

**filter**
定义用于在服务注册表中选择匹配服务列表的 OSGi 过滤表达式。

**greedy-proxying**
指示是否将为服务导出的所有类（true）创建代理并对 bundle 可见，还是仅为指定的类（false）创建代理。默认值：false。

**timeout**
指定等待引用的服务可用时的超时时间（以毫秒为单位）。

### <osgi:registration-listener>

定义在服务注册或注销时将收到通知的监听器。

**Included in:** <osgi:service>。

### Attributes

**ref**
标识作为注册监听器的 Spring <bean>。

**registration-method**
服务注册时要调用的方法名称。

**unregistration-method**
服务注销时要调用的方法名称。

### <osgi:service>

将 Spring bean 作为服务发布到 OSGi 服务注册表中。

**Included in:** <beans>。

**May contain:** <osgi:interfaces>, <osgi:registration-listener>, <osgi:service-properties>。

### Attributes

**auto-export**
启用 Spring-DM 以自动确定此服务将为其宣传的服务接口集。如果设置为 interfaces，则服务将在其实现的所有接口下宣传。如果设置为 class-hierarchy，则服务将在服务实现的类层次结构中的所有类下宣传。如果设置为 all-classes，则将同时使用接口和服务类层次结构中的类。

有效值：all-classes, class-hierarchy, disabled, 和 interfaces。

默认值：disabled。

**context-class-loader**
指定在对发布的服务调用方法时如何管理上下文类加载器。默认情况下，上下文类加载器是 unmanaged。如果设置为 service-provider，则上下文类加载器将能够看到发布服务的 bundle 的类路径。

有效值：service-provider, unmanaged。

默认值：unmanaged。

**depends-on**
标识在将服务发布到服务注册表之前必须创建的 <bean>。

**interface**
服务在发布到服务注册表时应在其下宣传的接口。

**ranking**
指定宣传服务时使用的服务排名。

默认值：0。

**ref**
对实现服务的 Spring <bean> 的引用。

### <osgi:service-properties>

为发布的服务定义属性。

**Included in:** <osgi:service>。

**May contain:** <entry>（来自 Spring beans 命名空间）。

### <osgi:set>

定义与给定条件匹配的服务集合。集合成员是动态管理的，因为服务可能会来也可能会走。

**Included in:** <beans>。





可能包含：<osgi:comparator>, <osgi:interfaces>, <osgi:listener>.

### 属性：

### bean-name

指定一个过滤表达式，用于匹配 *bean-name* 属性，该属性会为使用 `<osgi:service>` 元素发布的 bean 自动公开。

### cardinality

定义与服务之间关系的基数。可以是 1..N，表示必须至少存在一个服务；或 0..N，表示服务是可选的。如果未指定，则使用默认基数。

### comparator-ref

引用实现用于排序匹配服务的 Comparator 接口的 bean。

### context-class-loader

定义在对引用服务调用方法时如何管理上下文类加载器。如果为 client，上下文类加载器可以看到此 bundle 类路径中的所有类。如果为 service-provider，上下文类加载器可以看到导出服务的 bundle 的 bundle 类路径。如果为 unmanaged，则不进行上下文类加载器管理。

有效值：client, service-provider, unmanaged。
默认值：client。

### depends-on

指定此服务列表所依赖的 bean。命名的 bean 必须在创建服务列表之前创建。

### filter

定义一个 OSGi 过滤表达式，用于在服务注册表中选择匹配的服务列表。

### greedy-proxying

指示是否为服务导出的所有类（true）创建代理并对 bundle 可见，或仅为指定的类（false）创建代理。默认值：false。

### interface

所获得的服务必须支持的服务接口。

## B.2 Spring-DM 补编配置元素

除了核心命名空间外，Spring-DM 还提供一个补编命名空间，主要用于从 OSGi 配置管理服务启用 `<bean>` 配置。通常通过在根元素下声明 `osgix` 前缀来使用：

```
<beans:beans xmlns="http://www.springframework.org/schema/osgi"
       xmlns:osgix="http://www.springframework.org/schema/osgi-compendium"
       xmlns:beans="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/osgi
           http://www.springframework.org/schema/osgi/spring-osgi.xsd
           http://www.springframework.org/schema/osgi/compendium
           http://www.springframework.org/schema/osgi/compendium/
           spring-osgi-compendium-1.2.xsd
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">
...
</beans:beans>
```

```
<osgix:cm-properties>
```

将 OSGi 配置管理服务中的属性作为 java.util.Properties 类型的 Spring bean 公开。有用于将属性注入 Spring 的属性占位符配置器

包含在：`<beans>` 中。

### 属性：

### id

bean 的 ID。

### local-override

如果为 true，本地属性将覆盖来自配置管理服务的属性。默认值为 false。

有效值：true, false。
默认值：false。

### persistent-id

从 OSGi 配置管理服务检索属性时绑定的持久 ID。

### <osgi:interfaces>

要在服务注册表中公开的服务接口集。

包含在：<osgi:managed-service-factory> 中。

### <osgi:managed-service>

定义一个 bean，使用给定持久 ID 的 OSGi 配置管理服务中的属性按名称自动装配。

包含在：<bean>（来自 Spring beans 命名空间）中。

### 属性：

### persistent-id

<bean> 的配置在配置管理服务中存储的持久 ID。

### update-method

当配置管理服务中的值更新时要在 bean 上调用的方法。与 bean 管理的更新策略一起使用。

### update-strategy

当后备配置更改时，用于更新 <bean> 属性的策略。默认情况下，bean 初始装配后不应用任何更新。bean 管理策略意味着将调用由 update-method 标识的方法。容器管理意味着容器将自动装配 <bean> 属性。

有效值：bean-managed, container-managed, none。
默认值：none。

### <osgi:managed-service-factory>

定义一个或多个 <bean> 的集合，其属性应使用给定持久 ID 的 OSGi 配置管理服务中的值自动装配。它还类似于 <osgi:service>，因为它将 <bean> 发布为服务。

可能包含：<bean>（来自 Spring bean 命名空间）。

### 属性：

### auto-export

启用 Spring-DM 自动确定此服务将在其下公开的服务接口集。如果设置为 interfaces，服务将在其实现的所有接口下公开。如果设置为 class-hierarchy，服务将在服务实现的类层次结构中的所有类下公开。如果设置为 all-classes，则将同时使用接口和服务类层次结构中的类。

有效值：all-classes, class-hierarchy, disabled, 和 interfaces。
默认值：disabled。

### context-class-loader

指定在对已发布服务调用方法时如何管理上下文类加载器。默认情况下，上下文类加载器是 unmanaged。如果设置为 service-provider，则上下文类加载器将能够看到发布服务的 bundle 的类路径。

有效值：service-provider, unmanaged。
默认值：unmanaged。

### depends-on

标识在将服务发布到服务注册表之前必须创建的 <bean>。

### factory-pid

<bean> 的配置在配置管理服务中存储的持久 ID。

### update-method

当配置管理服务中的值更新时要在 bean 上调用的方法。与 bean 管理的更新策略一起使用。

### update-strategy

当后备配置更改时，用于更新 <bean> 属性的策略。默认情况下，bean 初始装配后不应用任何更新。bean 管理策略意味着将调用由 update-method 标识的方法。容器管理意味着容器将自动装配 <bean> 属性。

有效值：bean-managed, container-managed, none。
默认值：none。

### <osgi:registration-listener>

定义一个监听器，在服务注册或注销时将收到通知。

包含在：<osgi:managed-service-factory> 中。

### 属性：

- **ref**: 标识作为注册监听器的 Spring <bean>。
- **registration-method**: 服务注册时要调用的方法名称。
- **unregistration-method**: 服务注销时要调用的方法名称。

# OSGi Blueprint 服务

在本书中，我们花了大量时间来了解 Spring Dynamic Modules。Spring-DM 的声明式模型在我们需要发布和消费服务时，免去了编写 OSGi API 代码的需求，这对我们来说是一个真正的好处。

事实上，Spring-DM 是一个如此好的主意，以至于它正在被形式化为 OSGi 规范的一部分，即 OSGi Blueprint Service。在 OSGi 4.2 中，OSGi Blueprint Service 将包含 Spring-DM 的声明式服务模型以及 Spring 的核心部分。至于这对 Spring-DM 意味着什么，Spring-DM 将成为 Blueprint Service 的参考实现。

## C.1 将 Blueprint Service 与 Spring-DM 进行比较

Blueprint Service 的设计借鉴了 Spring-DM 的许多思想。因此，如果你已经了解 Spring-DM，应该能够相当容易地适应 Blueprint Service 模型。然而，有一些微妙的差异使其与 Spring 有所区别。

首先，Spring-DM 的扩展器在 META-INF/spring 中查找 Spring 上下文定义文件，而 Blueprint Service 将在 META-INF/ module-context 中查找模块上下文定义文件。同样，Spring-DM 允许你使用清单中的 Spring-Context: 头来覆盖默认上下文加载行为，而 Blueprint Service 提供了类似的 Module-Context: 头。

这些上下文定义文件的内容也将不同。虽然 Spring-DM 上下文定义文件利用了 Spring 配置模型，但 Blueprint Service 上下文定义文件使用一个不同的



XML 命名空间，以采用更中立（即，与 Spring 无关）的感觉。例如，spider bundle 的组件上下文可能如下所示，使用 Blueprint Service 架构：

```
<?xml version="1.0" encoding="UTF-8"?>
<components xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.osgi.org/xmlns/blueprint/v1.0.0
    http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd">

<component class="com.dudewheresmyjar.spider.internal.MavenSpider"
    init-method="run" destroy-method="stop">
    <constructor-arg ref="indexService" />
    <property name="repositoryUrl" value="http://repo2.maven.org/maven2/" />
    <property name="jarFilePopulators">
        <list>
            <component class=
                "com.dudewheresmyjar.spider.internal.PomBasedJarFilePopulator" />
            <component class=
                "com.dudewheresmyjar.spider.internal.JarContentBasedJarFilePopulator" />
        </list>
    </property>
</component>
</components>
```

引用 index 服务的上下文定义可能如下所示：

```
<?xml version="1.0" encoding="UTF-8"?>
<components xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.osgi.org/xmlns/blueprint/v1.0.0
    http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd">

    <reference id="indexService"
        interface="com.dudewheresmyjar.index.IndexService" />

</components>
```

为了帮助跟踪 Spring-DM 与 Blueprint Service 之间的差异，并指导您平稳过渡到使用 Blueprint Service，本附录的其余部分列出了 Blueprint Service 架构中的元素。

## C.2 OSGi Blueprint Services (RFC-124) 元素

Blueprint Service 的核心配置命名空间提供用于声明式发布和消费服务的元素（类似于 Spring-DM 的核心命名空间）。此外，它还包括一些重新创建 Spring Framework beans 命名空间核心元素的元素。关键区别在于这些元素的命名。例如，`<beans>` 元素变为 `<components>`，`<bean>` 变为 `<component>`（等等）。

要使用 Blueprint Service 的核心命名空间，请按如下方式在配置 XML 的根元素中声明它：

```
<components xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://www.osgi.org/xmlns/blueprint/v1.0.0 http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd">
...
</components>
```

请注意，由于 Blueprint Service 替换了 Spring 和 Spring-DM 的大部分功能，您将不会使用任何 Spring 特定的命名空间。相反，`<components>` 元素将成为根元素。

### <component>

在组件上下文中定义一个组件。类似于 Spring 的 `<bean>` 元素。

包含于：`<components>`。

可包含：`<constructor-arg>`、`<description>`、`<property>`。

属性：

**class**

组件的完全限定类名。

**depends-on**

必须在此组件创建之前创建的另一个组件的 ID。

**destroy-method**

当此组件从上下文中移除时要调用的方法。

**factory-method**

用于替代构造函数创建 bean 的工厂方法。工厂方法可以是 factory-component 属性引用的组件上的方法，或者，如果未指定 factory-component，则是此组件类上的静态方法。

**factory-component**

与 factory-method 连用，用于标识提供 factory-method 的另一个组件。

**id**

组件的 ID。

**init-method**

容器在组件创建后要调用的初始化方法。

**lazy-init**

指定组件是随上下文创建而立即创建，还是在首次需要时延迟创建。

有效值：true, false。

默认值：<components> 的 default-lazy-init 值。

**scope**

定义组件的作用域。单例作用域的组件只创建一个实例。相比之下，原型作用域的组件会创建多个实例，每次请求组件时创建一个。对于将作为服务发布的组件，bundle 作用域将确保为每个消费该服务的客户端创建一个组件实例。

有效值：bundle, prototype, singleton。

默认值：singleton。

### <components>

组件上下文定义的根元素。类似于 Spring 的 <beans> 元素。

可包含：<description>、<type-converters>、<component>、<ref-list>、<ref-set>、<reference>、<service>。

属性：

**default-availability**

定义 <reference>s 的默认可用性。

**default-destroy-method**

指定 <component>s 的默认销毁方法。

**default-init-method**

指定 <component>s 的默认初始化方法。

**default-lazy-init**

<component>s 的默认延迟初始化设置。

有效值：true, false。

默认值：false。

**default-timeout**

定义获取服务引用的默认超时。

### <constructor-arg>

为 <component> 提供构造函数（或工厂方法）参数值。类似于 Spring 的 <constructor-arg> 元素。

包含于：<component>。

可包含：<description>、<component>、<idref>、<value>、<null>、<list>、<set>、<map>、<props>、<ref-list>、<ref-set>、<reference>、<service>。

属性：

**index**

构造函数参数的索引。（有助于解决构造函数参数歧义。）

**ref**

要注入到构造函数参数中的 <component> 的 ID。

**type**

构造函数参数的类型。（有助于解决构造函数参数歧义。）

**value**

要注入到构造函数参数中的简单值。

### <description>

描述组件上下文、组件、构造函数参数或属性。类似于 Spring 的 <description> 元素。

包含于：<component>、<components>、<constructor-arg>、<property>。

### <entry>

定义 `<map>` 的一个条目。类似于 Spring 的 `<entry>` 元素。

包含于：`<map>`。

可包含：`<key>`、`<component>`、`<idref>`、`<value>`、`<null>`、`<list>`、`<set>`、`<map>`、`<props>`、`<ref-list>`、`<ref-set>`、`<reference>`、`<service>`。

属性：

**key**

为条目指定键。

**key-ref**

引用一个 `<component>`（按其 ID）作为条目的键。

**value**

为条目指定值。

**value-ref**

引用一个 `<component>`（按其 ID）作为条目的值。

### <idref>

一种将对另一个 `<component>` 的引用注入到属性或构造函数参数中的防错方式。类似于 Spring 的 `<idref>` 元素。

属性：

**component**

引用要注入到属性或构造函数参数值中的 `<component>` 的 ID。

### <key>

为 `<map>` 或 `<prop>` 定义键。类似于 Spring 的 `<key>` 元素。

可包含：`<component>`、`<idref>`、`<value>`、`<list>`、`<set>`、`<map>`、`<props>`、`<ref-list>`、`<ref-set>`、`<reference>`、`<service>`。

### <list>

定义列表组件。类似于 Spring 的 `<list>` 元素。

可包含：<component>、<idref>、<value>、<null>、<list>、<set>、<map>、<props>、<ref-list>、<ref-set>、<reference>、<service>。

### <map>

定义映射组件。类似于 Spring 的 <map> 元素。

可包含：条目。

属性：

**key-type**

指定条目键的类型。

### <null>

定义 null 值。用于将 null 注入到 <component> 的属性或构造函数参数中。类似于 Spring 的 <null> 元素。

### <prop>

定义 <props> 元素的一个条目。类似于 Spring 的 <prop> 元素。

属性：

**key**

属性的键。

**value**

属性的值。

### <property>

将值或组件引用注入到组件属性中。类似于 Spring 的 <property> 元素。

可包含：<description>、<component>、<idref>、<value>、<null>、<list>、<set>、<map>、<props>、<ref-list>、<ref-set>、<reference>、<service>。

属性：

**name**

属性的名称。

**ref**

要注入到属性中的 <component> 的 ID 的引用。




### <value>
要注入到属性中的值。

### <props>
定义一个属性（java.util.Properties）集合。类似于 Spring 的 `<props>` 元素。

可包含：`<prop>`

### 
定义对 `<component>` 的引用。类似于 Spring 的 `` 元素。

属性：

- **组件**：被引用的 `<component>` 的 ID。

### <reference>
创建对已发布 OSGi 服务的引用。类似于 Spring-DM 的 `<osgi:reference>` 元素。

属性：

- **可用性**：指定引用服务的预期可用性。
  - 有效值：required, optional。
  - 默认值：required。

- **组件名称**：如果服务由 Blueprint Service 发布，则使用组件名称作为属性来创建筛选器以选择服务的便捷快捷方式。

- **过滤器**：定义用于在服务注册表中选择匹配服务列表的 OSGi 筛选器表达式。

- **接口**：所获得服务必须支持的服务接口。

- **超时**：等待引用服务可用的超时时间。

### <ref-list>
定义引用服务的列表集合。类似于 Spring-DM 的 `<osgi:list>` 元素。

可包含：`<comparator>`。

属性：

- **可用性**：指定引用服务的预期可用性。
  - 有效值：required, optional。
  - 默认值：required。

- **比较器引用**：对实现 java.util.Comparator 的 `<component>` 的引用。用于对集合进行排序。

- **组件名称**：如果服务由 Blueprint Service 发布，则使用组件名称作为属性来创建筛选器以选择服务的便捷快捷方式。

- **过滤器**：定义用于在服务注册表中选择匹配服务列表的 OSGi 筛选器表达式。

- **接口**：所获得服务必须支持的服务接口。

### <ref-set>
定义引用服务的列表集合。类似于 Spring-DM 的 `<osgi:list>` 元素。

可包含：`<comparator>`。

属性：

- **可用性**：指定引用服务的预期可用性。
  - 有效值：required, optional。
  - 默认值：required。

- **比较器引用**：对实现 java.util.Comparator 的 `<component>` 的引用。用于对集合进行排序。

- **组件名称**：如果服务由 Blueprint Service 发布，则使用组件名称作为属性来创建筛选器以选择服务的便捷快捷方式。

- **过滤器**：定义用于在服务注册表中选择匹配服务列表的 OSGi 筛选器表达式。

- **接口**：所获得服务必须支持的服务接口。

### <service>
将 `<component>` 作为服务发布到 OSGi 服务注册表中。

包含于：`<components>`。类似于 Spring-DM 的 `<osgi:service>` 元素。

属性：

- **自动导出**：启用容器以自动确定此服务将宣传的服务接口集。如果设置为 interfaces，则该服务将在其实现的所有接口下宣传。如果设置为 class-hierarchy，则该服务将在服务实现的类层次结构中的所有类下宣传。如果设置为 all-classes，则将同时使用接口和服务类层次结构中的类。
  - 有效值：all-classes, class-hierarchy, disabled, 和 interfaces。
  - 默认值：disabled。

- **依赖于**：标识在将服务发布到服务注册表之前必须先创建的 `<component>`。

- **接口**：服务在发布到服务注册表时应在其下宣传的接口。

- **排名**：指定宣传服务时使用的服务排名。
  - 默认值：0。

- **引用**：对实现该服务的 `<component>` 的引用。

### <set>
定义一个 set 组件。类似于 Spring 的 `<set>` 元素。

可包含：`<component>`、``、`<idref>`、`<value>`、`<null>`、`<list>`、`<set>`、`<map>`、`<props>`、`<ref-list>`、`<ref-set>`、`<reference>`、`<service>`。

### <type-converters>
将一个或多个嵌入的 `<component>` 声明为类型转换器。类型转换器允许使用更简单的 String 表示形式来配置复杂属性。这类似于 Spring 通过 java.beans.PropertyEditor 支持属性编辑器的方式。但是，在 OSGi 的 blueprint 服务中，类型转换器必须实现 org.osgi.module.context.convert.Converter。

包含于：`<components>`。

可包含：`<component>`、`<entry>`、`<list>`、``、`<set>`。

### <value>
定义要注入到属性或构造函数参数中的值。类似于 Spring 的 `<value>` 元素。

包含于：`<constructor-arg>`、`<property>`。

属性：

- **类型**：规定值的类型。

## C.3 OSGi Blueprint Services (RFC-124) Compendium 元素

与 Spring-DM compendium 命名空间一样，OSGi Blueprint Service 的 compendium 命名空间提供用于协调组件配置与 OSGi 配置管理服务的元素。

要使用 Blueprint Service compendium 命名空间，请将其包含在 Blueprint Service 上下文定义 XML 的 `<components>` 元素中：

```xml
<components xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns:osgix="http://www.osgi.org/xmlns/blueprint/compendium/v1.0.0"
            xsi:schemaLocation="http://www.osgi.org/xmlns/blueprint/v1.0.0
            http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd
            http://www.osgi.org/xmlns/blueprint/compendium/v1.0.0
            http://www.osgi.org/xmlns/blueprint/compendium/v1.0.0/
            blueprint-compendium.xsd">
...
</components>
```

用于使用来自 OSGi 配置管理服务的值来配置导出服务的 service-properties。

包含于：`<service-properties>`。

属性：

- **持久性 ID**：应从 OSGi 配置管理服务中提取值的持久性 ID。

- **更新**：指定如果 Configuration Admin Service 中的属性发生更改，是否会更新属性。
  - 有效值：true, false。
  - 默认值：false。

### <default-properties>
这是一组默认属性，用于应用于 `<property-placeholder>` 中。

包含于：`<property-placeholder>`。

可包含：`<prop>`（来自 Blueprint Service 命名空间）。

属性：

- **持久性 ID**：`<component>` 的配置在 Configuration Admin Service 中存储的持久性 ID。

- **更新**：指定如果 Configuration Admin Service 中的属性发生更改，是否会更新属性。
  - 有效值：true, false。
  - 默认值：false。

### <managed-component>
在 `<managed-component-factory>` 下管理的组件。

属性：

- **类**：组件的完全限定类名。

- **销毁方法**：当此组件从上下文中移除时要调用的方法。

- **工厂组件**：与 factory-method 连用，用于标识提供工厂方法的另一个组件。

- **工厂方法**：用于创建 bean 的工厂方法，以替代构造函数。工厂方法要么是 factory-component 属性引用的组件上的方法，要么（如果未指定 factory-component）是此组件类上的静态方法。

- **初始化方法**：容器在组件创建后要调用的初始化方法。

### <managed-properties>
定义一个组件，该组件将使用给定持久性 ID 的 OSGi 配置管理服务中的属性按名称自动装配。

包含于：`<component>`。

属性：

- **持久性 ID**：`<component>` 的配置在 Configuration Admin Service 中存储的持久性 ID。

- **更新方法**：当 Configuration Admin Service 中的值更新时，要在组件上调用的方法。与 bean 管理的更新策略连用。

- **更新策略**：当后备配置发生更改时，用于更新 `<component>` 属性的策略。默认情况下，组件初始连线后不应用任何更新。bean 管理策略意味着将调用由 update-method 标识的方法。容器管理意味着容器将自动装配 `<component>` 属性。
  - 有效值：bean-managed, container-managed, none。
  - 默认值：none。

### <managed-service-factory>
定义一个或多个 `<component>` 的集合，其属性应使用给定持久性 ID 的 OSGi 配置管理服务中的值自动装配。它还类似于 `<service>`，因为它将 `<component>` 发布为服务。

可包含：`<managed-component>`。

属性：

- **自动导出**：启用 Spring-DM 以自动确定此服务将宣传的服务接口集。如果设置为 interfaces，则该服务将在其实现的所有接口下宣传。如果设置为 class-hierarchy，则该服务将在服务实现的类层次结构中的所有类下宣传。如果设置为 all-classes，则将同时使用接口和服务类层次结构中的类。
  - 有效值：all-classes, class-hierarchy, disabled, 和 interfaces。
  - 默认值：disabled。

- **工厂持久性 ID**：`<bean>` 的配置在 Configuration Admin Service 中存储的持久性 ID。

- **接口**：服务将在其下宣传的接口。




### ranking

指定在发布服务时使用的服务排名。

```
<property-placeholder>
```

配置一个属性占位符，用于从 OSGi Configuration Admin Service 中提取配置详细信息。与 Spring-DM 的 `<osgi:cm-properties>` 一起使用时，大致相当于 Spring 的 `<util:property-placeholder>`。

包含于：`<components>`。

可能包含：`<default-properties>`。

## 属性

### 持久 ID

从 OSGi Configuration Admin Service 中提取配置属性时要绑定的持久 ID。

### 占位符前缀

占位符分隔符的前缀。

默认值：${.

### 占位符后缀

占位符分隔符的后缀。

默认值：}.

### 默认引用

引用一个类型为 `java.util.Properties` 的 `<component>`，其中包含占位符的默认属性值。

## 资源

**Apache Felix** http://felix.apache.org
Felix 是 Apache 软件基金会领先的开源 OSGi 框架实现之一。Felix 最初称为 Oscar，并从 ObjectWeb 提交给了 Apache。

**BND** http://www.aqute.biz/Code/Bnd
OSGi 的创始人之一 Peter Kriens 创建了一个名为 BND 的工具，它提供了多种用于处理 bundle 的功能，包括使用 OSGi 元数据封装非 bundle JAR。BND 是 Felix Maven Bundle Plugin 的基础。

**Compass** http://www.compass-project.org
Compass 是一个用于在 Java 对象上启用关键字搜索的框架。

**Eclipse Equinox** http://www.eclipse.org/equinox/
Equinox 是领先的开源 OSGi 框架实现之一，是 Eclipse IDE 的基础。

**Maven: 权威指南。** http://www.sonatype.com/products/maven/documentation/book-defguide
Sonatype 已将其 Maven 图书作为免费供下载。这是一本出色的“入门”指南，也是使用 Maven 的便捷参考。

**jQuery** http://www.jquery.com
jQuery 是一个 JavaScript 库，可用于简单操作网页的 DOM。

**OPS4J** http://www.ops4j.org
面向 Java 的开放参与软件（OPS4J）项目是一个面向社区的开源项目，为 OSGi 开发开发了多种非常有用的库、bundle、工具和实用程序。

## OSGi 联盟
http://www.osgi.org
OSGi 联盟是一个由重要技术参与者组成的开放标准组织；它定义了 OSGi 规范。

## Pax Construct
http://wiki.ops4j.org/display/ops4j/Pax+Construct
Pax Construct 是一个基于 Maven 的命令行工具包，用于开发基于 OSGi bundle 的项目。

## Pax Exam
http://wiki.ops4j.org/display/ops4j/Pax+Exam
Pax Exam 是 JUnit 4 的扩展，用于在一个或多个 OSGi 框架中测试 OSGi bundle。

## Pax Runner
http://wiki.ops4j.org/display/ops4j/Pax+Runner
Pax Runner 是一个用于启动 OSGi 框架、安装一组 bundle 并启动这些 bundle 的工具。

## Spring 动态模块（Spring-DM）
http://www.springframework.org/osgi
Spring 动态模块为 OSGi 提供了一个基于 Spring Framework 的声明式服务模型。

## SpringSource 企业 bundle 仓库
http://www.springsource.com/repository
SpringSource（Spring 和 Spring 动态模块背后的公司）提供了一个常用开源库的仓库，以 OSGi bundle 形式提供。

## 附录 E
参考文献

- [Com08] Sonatype 公司。《Maven: 权威指南》。O'Reilly & Associates, Inc., Sebastopol, CA, 2008.
- [GP70] Richard Gauthier 和 Stephen Pont。《设计系统程序》。Prentice Hall, Englewood Cliffs, NJ, 1970.
- [Wal07] Craig Walls。《Spring 实战》，第 2 版。Manning Publications Co., Greenwich, CT, 2007.

## 符号
- .classpath，154
- Dude，我的 JAR 在哪里应用程序
  - 另请参阅：Configuration Admin
  - 服务：Spring-DM：Web bundle
- * 符号，119
- – 命令选项，162

## A
- addRef(file)，81
- 管理控制台，181–185
- Apache Felix，另见 Felix
- Apache Lucene，89–91
- 应用程序，另见 Dude，我的 JAR 在哪里应用程序
- 组装描述符，176

## B
- 回移 bundle，117
- 反斜杠，75
- Beans
  - 自动装配，192, 195
  - 在 Spring-DM 中声明，116
  - 定义，205
  - 在 Spring-DM 中的交互，117
- MavenSpider，196
- 爬虫，124
- Blueprint 服务，126, 216-230
- BND 工具，60, 72, 118, 231
- BRITS，131
- bundle 命令，43, 121
- Bundle 激活器，38, 42
  - 发布服务，84–86
  - 用于爬虫，103
  - 超时，103
  - 用于 Tomcat，133
- 天空中的 Bundle 仓库，131
- bundleContextShouldNotBeNull()，97

- Bundles，59-79
  - Hello World 示例，33, 34f
    - 创建，31-33
    - 安装，35-36
    - 服务，36-44
  - 内容，17
  - 上下文，17
  - 上下文，测试，95
  - 描述，15
  - 域 bundle，创建，59-69
    - 构建，64-66
    - 部署，66-69
    - 域类，定义，61-64
  - Dude，我的 JAR 在哪里应用程序，49f, 48-49
  - 扩展，159-170
    - 片段，构建和清理，167-170
    - 片段，创建，161-166, 167f
  - 片段，介绍，160f, 159-161
  - Felix，29
  - 片段，159
  - JAR，封装 vs. 嵌入，69-77
  - Jetty 启动器，198
  - Jetty，安装，134-137
  - 生命周期，78f, 78-79
  - 在 Equinox 中列出，26
  - 清单，39
  - 命名，19
  - OSGi，17f
  - 并行版本，18f, 18
  - 根包，60
  - Spring-DM 设置，115
  - Spring-DM Web 扩展器，138-142
  - 任务，36
  - Tomcat，安装，130-134
  - Web bundle，部署，158f. 150-158
  - Web bundle，开发，143f. 142-150
  - 另请参阅：生产：Web bundle

## C
- Catalina bundle，130
- CGLIB bundle，142
- 可变性，13
- 集合，Spring-DM 和，117
- Commons Logging，87
- Compass，47
- 熊和，116
- 依赖项，72, 89
- 作为依赖项，65
- 索引文件，62
- Jakarta Commons Logging，87
- 仓库，65
- 资源，231
- 网站信息，65
- 可理解性，模块，13
- 并发集合，117
- Configuration Admin 服务，186
  - 添加到应用程序，186
  - 应用程序配置，194f, 196f, 191-197
  - Beans，自动装配，195
  - 描述，186
  - 日志调整，190-191
  - Pax ComMan 和，187-188
  - Tomcat vs. Jetty，137, 201
  - Web 控制台配置，189f, 188-190
  - Web 服务器配置，197-201
- 控制台，管理，181-185
- 容器，24-30
  - Eclipse Equinox，25-28
  - Felix，28-30
- 内容隐藏，17
- 上下文文件，Spring-DM，114
- 上下文，测试，95
- 控制器，146-148
- 自定义，56-58

## D
- 声明式服务 (DS)，113
- 依赖项
  - Commons Logging，87
  - Compass 和 Lucene，89
  - 用于分发项目，175, 178
  - 域 bundle，84
  - Jetty 服务器，135
  - Maven，94
  - OSGi Web bundle，143f
  - Pax ConMan，187
  - Pax Construct 和，115
  - Pax Logging，88
  - Pax Runner 和 Equinox，178
  - pom.xml 文件，94
  - Tomcat 和 Jasper，133
- 依赖注入，Spring 和，111
- 《设计系统程序》（Gauthier & Ponto），13
- dialog 命令，72, 76
- 分发，172-181
  - 分发 ZIP 文件，结构，180f
- 域 bundle，48
  - 创建，59-69
    - 构建，64-66
    - 部署，66-69
    - 域类，定义，61-64
  - 依赖项，84
  - 目录，61
- 域类，定义，61-64
- doSearch()，147, 148
- 双破折号，162
- Dude，我的 JAR 在哪里应用程序，45-58
  - 管理控制台，181-185
  - Bundle 生命周期，78f, 78-79
  - 组件打包，49f, 48-49
  - 自定义，56-58
  - 分发，180f, 172-181
  - 域 bundle，创建，59-69
  - 文件搜索，45-46
  - 索引服务组件，47
  - JAR 文件域组件，47
  - Maven 仓库爬虫组件，46-47
  - 非 bundle 依赖项，69-77
  - Pax Construct 安装，52f, 51-53
  - 项目设置，50-51
  - 顶级项目，创建，54f, 53-56
  - Web 应用程序组件，48
- 动态模块化，19

## E
- Eclipse Equinox，25-28
  - vs. Eclipse IDE，25
  - 帮助命令，26




- IDE 文件和, 57
- 许可, 28
- OSGi 后门进入, 27
- 提示符, 26
- 资源, 231
- 运行时下载, 25
- 服务包安装, 39
- Eclipse IDE 与 Eclipse Equinox, 25
- 嵌入 JAR 文件, 70-74
- equinox[], 96
- 扩展包, 159-170
  - 片段, 构建和清理, 167-170
  - 片段, 创建, 161-166, 167f
  - 片段, 介绍, 160f, 159-161
- getRawUrl[], 63
- getService[], 102

## H
- 包标头, 31
- 清单标头, 202
- Hello World 示例, 30-44
  - 包, 创建, 31-33
  - 包, 安装, 35-36
  - 包, 服务, 36-44
- HTTP 服务与 Spring-DM, 138

## I
- IBiblio, 105
- 索引包, 49
- 索引服务, 发布, 86, 121
- Spring-DM 与, 115-122
- store [], 85
- 索引目录, 108
- 索引服务, 47, 62
  - bean, 声明, 117
  - 检查使用情况, 127
  - 注入到 MavenSpider, 123
  - 重建, 118
  - 测试, 91, 98-100
  - 故障排除, 87
- IndexService 接口, 81
- IndexServiceImpl 类, 83
- install (Maven), 34
- 集成测试, 92
- 服务接口, 37
- IPOJO, 113

## J
- Jakarta Commons Logging, 87
- JAR (Java Archive) 文件, 141, 14
  - 域包, 构建, 64-66
  - 域包, 部署, 66-69
  - 域类, 定义, 61-64
  - 嵌入与封装, 69-90
- Equinox, 25
- Hello World 示例, 33, 39
- 索引服务, 47
- JAR-File 域, 47
- Maven 仓库爬虫, 46-47
- Pax Runner 脚本, 178
- 搜索, 45-46
- Web 应用程序与, 48
- 另请参阅 片段
- Jasper, 132, 136

## F
- Felix, 28-30
  - 包中, 30
  - 片段支持与, 161
  - 帮助命令, 29
  - 提示符, 29
  - 资源, 231
  - 测试, 96
  - 版本, 28
- felix[], 96
- Felix Web 控制台, 181-184, 185f
  - 配置, 189f, 188-190
  - 日志调整, 190-191
- 在 Spring 中移动文件, 114
  - 另请参阅 JAR (Java Archive) 文件; WAR 文件
- findFile[], 81
- 片段, 167f
  - 应用程序启动, 168-170
  - 构建, 167
  - 定义, 141
- Felix 与, 161
- 主机包与, 166f
- 主机, 指定, 166
- 概述, 159-161
- 项目设置, 161-162
- 目的, 159
- 搜索结果页面, 169f
- Web 包清理, 168
- Web 文件, 添加, 162-166

## G
- Gauthier, Richard, 13

## Java
- 缺点, 10
- Maven 与, 56
- 模块化, 14
- Open Participation Software, 231
- OSGi 代码, 消除, 86
- 另请参阅 POJOs

## Jetty
- 134-137, 141, 184, 197, 199, 201

## jQuery
- 231

## JUnit4TestRunner
- 95
- 在 OSGi 中, 17-19
- Spring-DM 与, 112
- mvn install 命令, 75, 77, 86, 125

## K
- Knopflerfish, 57, 96
- knopflerfish.sh, 96
- Kriens, Peter, 231

## L
- 包生命周期, 78f, 78-79
- Log4j, 87
- 日志调整, 190-191
- 日志服务, 86-89
- Lucene, 嵌入, 89-91

## M
- 清单, 154, 202
- Maven
  - 34
  - assembly 插件, 173, 178
  - 构建说明, 包项目, 60
  - 依赖项, 94
  - 分发, 组装, 179
  - Pax Construct 与, 64
  - 插件, 56
  - 发布插件, 173
  - 仓库爬虫, 46
  - 爬虫与, 105
  - test 命令, 97, 99
  - 测试设置, 93-94
  - WAR 文件与, 156
- Maven: 权威指南 (Sonatype).
  - 34, 231
- maven-bundle, 96
- 缺失的服务, 42
- mixin(), 176
- 模块化, 11-15
  - 优点, 12-14
  - 定义, 12
  - Eclipse Equinox 与, 25
  - 在 Java 中, 14

## N
- 命名包, 19
- Nash, Michael, 13
- 非包依赖项, 69-77

## O
- OS4J, 231
- options[], 96
- OSGi
  - 包中, 17f
  - 容器, 24-30
  - Eclipse Equinox, 25-28
  - Felix, 28-30
  - 声明式服务, 113
  - 描述, 10, 15
  - 4.2 规范, 128
  - 框架, 16f, 176
  - Hello World 示例, 30-44
    - 包, 创建, 33f, 31-33, 34f
    - 包, 安装, 35-36
    - 包, 服务, 36-44
  - 关键元素, 15-17
  - 清单标头, 202
  - Maven 与, 34
  - 模块化, 11-15, 17-19
  - 图书源代码, 101n
  - 规范, 10n
  - 版本, 15
- OSGi Alliance, 232
- OSGi Blueprint 服务, 216-230
  - <osgix:cm-properties>, 193, 194f
  - <osgix:managed-service>, 195, 196f, 197

## P
- package (Maven), 34
- 并行包版本, 18f, 18
- 并行开发, 13
- Pax ConfMan, 187-188
- Pax Construct
  - 50, 51
  - BND 工具, 60, 72
  - 安装, 51-53
  - Maven 与, 64
  - 新项目, 创建, 54f, 53-56
  - 生产环境设置, 172
  - 使用理由, 51
  - 资源, 232
  - 脚本, 52f
  - Spring-DM 与, 115
  - 版本, 更新, 53
- Pax Exam, 92, 95, 97, 232
- Pax Logging, 87, 88, 190, 191
- Pax Runner
  - 67, 68, 172, 175, 178, 232
  - 日志级别, 190
  - 另请参阅 生产环境
- Pax 工具, 50
- Pax Web, 184
- pax-add-dependency 脚本, 105, 106
- pax-create-bundle 脚本, 59, 60, 80, 162
- pax-create-project 脚本, 53
- pax-embed-jcr 脚本, 70, 90
- pax-import-bundle 脚本, 83, 115
- pax-provision 脚本, 54, 56, 66, 67, 75, 125, 168
- pax-update 命令, 53
- pax-wrap-jsp 脚本, 75, 89
- 属性占位符, 192, 193, 194f, 196f
- 普通旧式 Java 对象, 另请参阅 POJOs
- Plugins
  - 组装, Maven, 173, 178
  - 描述符文件, 176
  - 用于 Maven, 56
  - 发布, Maven, 173
  - WAR 文件, 156
- POJOs, 84, 124
  - Spring 与, 111
- Ponto, Richard, 13
- 端口, 更改, 184
- 生产环境
  - 172-185
  - 管理控制台, 181-185
  - 应用程序分发, 180f, 172-181
- 属性占位符, 192, 193, 194f, 196f
- provision(), 96
- 发布, 使用包激活器, 84-86

## S
- @Searchable 关键字, 63
- 安全
  - 管理控制台, 181-185
  - Felix Web 控制台, 181-184
  - Telnet 控制台访问, 182
  - 用户名和密码, 189
- 安全层, 16
- 服务包
  - Hello World 示例, 39f, 36-44
- 服务消费者, 100-108, 122-128
- 服务注册表, 16, 18, 38, 42, 61
  - bean, 在其中发布, 116
- 服务跟踪器, 101-105
- 服务, 80-108
  - 可用性, 126
  - 消费, 100-108
  - 创建, 80-86
  - 声明, 115-122
  - 注入到消费者, 122-128
  - 日志, 86-89
  - Lucene, 嵌入, 89-91
  - 发布, 使用包激活器, 84-86
  - 测试, 91-100
- showSearchForm(), 147, 148
- 跳过, 161
- SNAPSHOT 仓库, 130
- 源代码, 101n
- Spring 包, 48, 100
  - 部署, 105-108
  - 爬取权限, 105
- 爬虫实现类, 101-105
- Spring Dynamic Modules, 232
- Spring in Action, 第 2 版 (Walls & Breidenbach), 112
- Spring-DM
  - 110-128
  - 应用程序配置, 194f, 196f, 191-197
  - 优点和特性, 111-112
  - 与 Blueprint 服务相比, 216-217
  - 配置, 204-215
  - 上下文文件, 移动, 114
  - 控制器, 146
  - 声明式服务, 113
  - 扩展器, 114f, 112-114, 115
  - 框架和背景, 112
  - 与 HTTP 服务相比, 138
  - 与本机 OSGi 服务相比, 111
  - 与 OSGi 规范相比, 128
  - <osgix:cm-properties>, 114f
  - 与 Pax Exam 测试支持相比, 92
  - 属性占位符, 192, 193, 194f, 196f
  - publish-context 指令, 122
  - 仓库, 添加, 130
  - 仓库, 未来, 131
  - 服务可用性, 126
  - 服务, 声明, 115-122
  - 服务, 注入到消费者, 122-128
  - 设置, 115
  - 与 OSGi 的协同, 112
  - 版本, 115
  - Web 扩展器, 138-142
  - 另请参阅 Web 包
- SpringSource, 作为资源, 232
- ss 命令, 26, 35, 36, 43, 107, 168, 181
- start(), 85, 105
- start.sh 脚本, 180
- stop(), 79, 125
- 强命名, 19

## T
- Telnet, 控制台访问, 182
- test (Maven), 34
- 测试
  - 包上下文, 95-98
  - 索引服务, 98-100
  - 模块化与, 13
  - Pax Exam 与, 92
  - Pax Exam 与 Spring-DM 相比, 92
  - 服务, 91-100
- 超时, 103
- Tomcat, 130-134, 137, 197, 201
- 服务跟踪器, 101-105

## U
- UI 片段, 另请参阅 片段
- <util:property-override>, 195
- <util:property-placeholder>, 192, 193

## V
- 版本
  - 包, 18f, 18
  - Compass, 69
  - Equinox, 25
  - Felix, 28, 161
  - Jetty 的 JSP API, 133
  - Lucene, 89
  - OSGi, 15
  - Pax Construct, 53
  - Pax Exam 和 Spring-DM, 92
  - 项目, 173
  - Spring-DM, 115, 147
  - Spring-DM 和 Java, 117
  - -vmOptions 命令选项, 184

## W
- waitForService(), 103
- WAR 文件, 138, 139, 143f, 154, 156
  - 另请参阅 Web 包
- Web 包, 49, 129-158
  - 构建, 158f, 155-158
  - 部署, 158f, 150-158
  - 开发, 143f, 142-150
  - Jetty 安装, 134-137
  - 清单, 154
  - Spring-DM Web 扩展器, 138-142
  - Tomcat 安装, 130-134
  - Web 服务器, 组装, 129-137
  - 另请参阅 包
- Web 控制台配置, 189f, 188-190
  - 应用程序详情, 194f, 196f, 191-197
  - 日志调整, 190-191
- Web 服务器, 197-201
- Web 扩展器, 另请参阅 Spring-DM, Web 扩展器
- Web 请求, 146-148
- Web 服务器配置, 197-201
- Web 服务器, 184
  - 组装, 129-137
  - Jetty 包, 安装, 134-137
  - Spring-DM Web 扩展器, 138-142
  - Tomcat 包, 安装, 130-134
- Web 视图, 148-150
- 封装 JAR 文件, 74-77





## 实用程序员图书系列

提供平装本和无DRM PDF版本。我们的书籍旨在帮助您保持竞争力。以下书籍截至2009年6月已出版：请务必访问我们的网站pragprog.com了解更新书籍。

| 书名 | 年份 | ISBN | 页码 |
|---|---|---|---|
| Rails高级食谱：构建精彩Rails应用的84种新方法 | 2008 | 9780978739225 | 464 |
| 敏捷回顾：让优秀团队更出色 | 2006 | 9780977616640 | 200 |
| Rails敏捷Web开发（第3版） | 2009 | 9781934356166 | 784 |
| 增强现实：实用指南 | 2008 | 9781934356036 | 328 |
| 闭门之外：优秀管理的秘密 | 2005 | 9780976694021 | 192 |
| Ruby测验精选 | 2006 | 9780976694076 | 304 |
| Mac OS X和iPhone的核心动画：创建引人注目的动态用户界面 | 2008 | 9781934356104 | 200 |
| 数据处理：使用Java、Python等解决日常问题 | 2005 | 9780974514079 | 208 |
| 部署Rails应用：分步指南 | 2008 | 9780978739201 | 280 |
| 设计无障碍网站：面向所有受众和平台创建内容的36个关键 | 2007 | 9781934356029 | 336 |
| 桌面GIS：使用开源工具绘制地球图谱 | 2008 | 9781934356067 | 368 |
| 使用Rails开发Facebook平台应用 | 2008 | 9781934356128 | 200 |
| 使用Ruby进行企业集成 | 2006 | 9780976694069 | 360 |
| 使用Ruby和Rails的企业食谱 | 2008 | 9781934356234 | 416 |
| 日常Ruby脚本编写：面向团队、测试人员和你 | 2007 | 9780977616619 | 320 |
| FXRuby：使用Ruby创建精简高效的GUI | 2008 | 9781934356074 | 240 |
| 从Java到Ruby：每位经理都应知道的事 | 2006 | 9780976694090 | 160 |
| 面向Web开发者的GIS：为Web应用添加位置信息 | 2007 | 9780974514093 | 275 |
| Google Maps API，V2：为应用添加位置信息 | 2006 | PDF-Only | 83 |
| Groovy食谱：为Java润滑 | 2008 | 9780978739294 | 264 |
| Hello, Android：介绍Google移动开发平台 | 2008 | 9781934356173 | 200 |
| 面向接口设计 | 2006 | 9780976694052 | 240 |
| 获得你热爱的技术工作 | 2009 | 9781934356265 | 280 |
| 学习编程（第2版） | 2009 | 9781934356364 | 230 |
| 搞定它！你的现代实用项目管理指南 | 2007 | 9780978739249 | 360 |
| 精通Dojo：用于出色Web体验的JavaScript和Ajax工具 | 2008 | 9781934356111 | 568 |
| 无废话只干货2006年文选 | 2006 | 9780977616664 | 240 |
| 无废话只干货2007年文选 | 2007 | 9780978739287 | 320 |
| 实用编程：使用Python的计算机科学导论 | 2009 | 9781934356272 | 350 |
| 敏捷开发者的实践 | 2006 | 9780974514086 | 208 |
| 实用项目自动化：如何构建、部署和监控Java应用 | 2004 | 9780974514031 | 176 |
| 实用思考与学习：重构你的大脑 | 2008 | 9781934356050 | 288 |
| 使用NUnit的C#实用单元测试 | 2007 | 9780977616671 | 176 |
| 使用JUnit的Java实用单元测试 | 2003 | 9780974514017 | 160 |
| 使用Git的实用版本控制 | 2008 | 9781934356159 | 200 |
| 使用CVS的实用版本控制 | 2003 | 9780974514000 | 176 |
| 使用Subversion的实用版本控制 | 2006 | 9780977616657 | 248 |
| Clojure编程 | 2009 | 9781934356333 | 304 |
| Erlang编程：面向并发世界的软件 | 2007 | 9781934356005 | 536 |
| Groovy编程：Java开发者的动态生产力 | 2008 | 9781934356098 | 320 |
| Ruby编程：实用程序员指南（第2版） | 2004 | 9780974514055 | 864 |
| Ruby 1.9编程：实用程序员指南 | 2009 | 9781934356081 | 960 |
| Prototype和script.aculo.us：你从未知道JavaScript能做到这一点！ | 2007 | 9781934356012 | 448 |
| Rails食谱 | 2006 | 9780977616602 | 350 |
| 面向.NET开发者的Rails | 2008 | 9781934356203 | 300 |
| 面向Java开发者的Rails | 2007 | 9780977616695 | 336 |
| 面向PHP开发者的Rails | 2008 | 9781934356043 | 432 |
| 使用QtRuby进行快速GUI开发 | 2005 | PDF-Only | 83 |
| 发布它！设计和部署生产就绪软件 | 2007 | 9780978739218 | 368 |
| 使用Ruby进行脚本化GUI测试 | 2008 | 9781934356180 | 192 |
| 交付它！成功软件项目的实用指南 | 2005 | 9780974514048 | 224 |
| Stripes……Java Web开发再次变得有趣 | 2008 | 9781934356210 | 375 |
| TextMate：Mac上的强大编辑 | 2007 | 9780978739232 | 208 |
| ANTLR权威指南：构建领域特定语言 | 2007 | 9780978739256 | 384 |
| 充满激情的程序员：在软件开发中创造非凡职业生涯 | 2009 | 9781934356340 | 200 |
| ThoughtWorks文选 | 2008 | 9781934356142 | 240 |
| Ubuntu功夫：技巧、窍门、提示和黑客 | 2008 | 9781934356227 | 400 |

## 更多关于Java

### Stripes

厌倦了那些只会妨碍你的复杂Java Web框架吗？Stripes是一个轻量级、实用的框架，让你无需大量XML配置文件即可编写精简高效的代码。Stripes的设计旨在为你处理大部分常见工作，同时足够灵活以适应你的需求。本书将向你展示如何充分利用Stripes，从而轻松开发专业、功能齐全的Web应用程序。作为额外福利，你还将获得Stripes创建者Tim Fennell的专家建议。

- Stripes：……Java Web开发再次变得有趣
- Frederic Daoud
- (375页) ISBN: 978-1934356-21-0。$36.95
- http://pragprog.com/titles/fdsfr

![](img/1e753e1355d8d3dca5fccacb660e00a3_242_0.png)

### 发布它！

无论是Java、.NET还是Ruby on Rails，让你的应用程序准备好发布只是战斗的一半。你是否设计过系统来应对来自Digg或Slashdot的突然访问高峰？或者来自100多个不同国家的真实客户涌入？你是否准备好面对充满不可靠网络、混乱数据库和急躁用户的世界？

如果你是开发人员，不想余生都在凌晨3点待命，这本书将帮助你。

- 发布它！设计和部署生产就绪软件
- Michael T. Nygard
- (368页) ISBN: 9780978739218。$34.95
- http://pragprog.com/titles/mnre

![](img/1e753e1355d8d3dca5fccacb660e00a3_242_1.png)

## 拓展视野

## 充满激情的程序员

本书关于在软件开发中创造非凡职业生涯。非凡职业并非偶然获得。它们需要思考、意图、行动，以及在犯错时愿意改变方向的意愿。我们中的大多数人一直摸爬滚打，让职业生涯随波逐流。是时候掌控局面了。

这本修订并更新的第二版制定了一项策略，用于规划和创建软件开发中极其成功的生活（第一版曾以《我的工作去了印度：52种拯救工作的方法》出版）。

**充满激情的程序员：在软件开发中创造非凡职业生涯**
Chad Fowler
(200页) ISBN: 978-1934356-34-0。$23.95
http://pragprog.com/titles/cfcar2

![](img/1e753e1355d8d3dca5fccacb660e00a3_243_0.png)

## 实用思考与学习

软件开发发生在你的大脑中，而非编辑器、IDE或设计工具中。在这本由实用程序员Andy Hunt撰写的书中，你将了解我们的大脑如何运作，以及如何利用大脑的架构。你将掌握新的技巧和窍门，以更快、更多地学习，并记住更多所学内容。

- 使用德雷福斯技能获取模型成为更专业的人才
- 利用大脑架构增强不同的思维模式
- 避免心智中的常见“错误”
- 更有意识、更有效地学习
- 更高效地管理知识

**实用思考与学习：重构你的大脑**
Andy Hunt
(286页) ISBN: 978-1-934356-50-0。$34.95
http://pragprog.com/titles/ahptl

![](img/1e753e1355d8d3dca5fccacb660e00a3_243_1.png)





## 实用主义书架

实用主义书架推出的图书均由开发者为开发者编写。这些书籍延续了广为人知的“实用程序员”风格，并不断获得奖项和热烈好评。随着开发工作变得越来越困难，实用程序员们将随时提供更多书籍和产品，助您始终保持最佳状态。

## 在线访问我们

- **模块化 Java 的主页**
  http://pragprog.com/files/cwosg
  本书的源代码、勘误表及其他资源。欢迎向我们反馈！

- **注册获取更新**
  http://pragprog.com/updates
  当有更新和新书发布时，您将收到通知。

- **加入社区**
  http://pragprog.com/community
  阅读我们的博客，参与在线讨论，加入我们的邮件列表，与我们的 wiki 互动，并从其他实用程序员的经验中受益。

- **新书与推荐**
  http://pragprog.com/news
  查看最新的实用主义动态、新书及其他产品。

## 购买本书

如果您喜欢这本电子书，或许希望拥有本书的纸质版。本书可在我们的商店购买：pragprog.com/files/cwosg。

## 联系我们

- **在线订购：** www.pragprog.com/catalog
- **客户服务：** support@pragprog.com
- **非英文版本：** translations@pragprog.com
- **实用主义教学：** academic@pragprog.com
- **作者提案：** proposals@pragprog.com
- **联系我们：** 1-800-699-PROG (+1 919 847 3884)

