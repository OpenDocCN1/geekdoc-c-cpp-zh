# TIBCO 架构基础






由互联网档案馆于2022年数字化，由Kahle/Austin Foundation资助

## 关于《TIBCO® Architecture Fundamentals》的赞誉

> "TIBCO® Architecture Fundamentals 是任何参与分布式系统架构与设计、系统集成问题或基于服务的应用设计的人士的必读书籍。特别是，负责基于TIBCO的系统架构的解决方案架构师应该考虑阅读本书及其计划中的后续著作。"
>
> "当今TIBCO的产品组合实在太过广泛，无人能够持续详细了解其中包含的内容以及产品组合中哪些元素最适合特定的业务场景。Paul Brown在本书中提供了所需的宏观视野，帮助经验丰富的解决方案架构师和该领域的新人在TIBCO当今提供的众多技术选项中找到方向。"
>
> —Bert Hooyman, MphasiS（惠普公司）欧洲首席架构师

> "在之前的著作中，Dr. Brown 在通用环境下阐述了‘总体架构概念’。在本书中，他将其具体应用于TIBCO产品线。这将是任何使用这些工具开发解决方案的人的宝贵资源。"
>
> —Glenn Smith, Appian首席顾问

> "这份材料完全符合当今企业所需，可为所有架构团队及其交互的项目团队提供统一基准，概述期望内容以及各方角色。此外，它还及时概述了最新的TIBCO产品套件，我迫不及待想看看这方面的后续内容（侧重于BusinessEvents和BPM的材料）。"
>
> "本书详细探讨了为业务问题创建集成架构的过程。Paul试图用文字捕捉多年的项目经验，这将有助于正在熟悉建立企业架构标准的团队，也可作为当前履行此职能人员的复习材料。"
>
> "我希望我团队的所有人都阅读此书，以确保我们都在参与全球项目的架构团队所需交付成果以及TIBCO工具在实现这些解决方案中所起的作用方面保持一致。"
>
> —Joseph G. Meyer, 花旗集团架构服务与研发总监

> "Brown呈现高度复杂架构问题的方法，是迄今我遇到的最佳方法。虽然各个单独领域在其他文本中已有详细介绍，但这是我读过的唯一一本将架构问题的各个方面列出并以易读、舒适的风格描述的出版物。"
>
> —James G. Keegan Jr., Intrepico, Inc.总裁

> "我由衷推荐这本书。广度与深度的结合在技术书籍中并不常见。"
>
> —Lloyd Fischer, WellCare Health Plans高级软件架构师







献给 Jessica 和 Philip，
我最珍视的作品。






## 关于本书

本书的主题涉及三个非常广泛的主题的交汇点：架构、解决方案和 TIBCO 产品（图 P-1）。每个主题单独来看，都是许多著作的主题。本书的目的是以非常务实的方式开始将这三个主题联系起来，为使用 TIBCO 产品架构解决方案提供基础。

本书不打算对三个更广泛的主题领域中的任何一个提供全面的介绍。尽管如此，对这些主题的某些覆盖是讨论使用 TIBCO 产品架构解决方案的具体内容的必要先决条件。第一部分介绍了架构的一些基本概念。第二部分对 TIBCO 产品栈进行了简要概述，并探讨了一些最广泛使用产品的架构，

![](img/a5bd06048ef97205a9f6cf516fba3841_18_0.png)

图 P-1：TIBCO® Architecture Fundamentals 的主题内容

强调在单个产品手册中不易找到的信息。第三部分采用自底向上的方法，探讨使用 TIBCO 产品架构解决方案时最基本和最常见的设计模式。第四部分开始讨论服务和解决方案，强调前面讨论的设计模式的应用。

使用 TIBCO 产品构建的解决方案往往是涉及多个系统、多个数据存储和多个业务流程以及参与这些业务流程的人员的分布式解决方案。因此，本书的讨论涵盖了参与者和正在执行的工作的结构和组织，特别强调将工作映射到参与者。

TIBCO® Architecture Fundamentals 为架构这些系统奠定了基础。第一部分为架构和参考架构提供了简单的工作定义。它讨论了项目架构师和企业架构师的角色，以及通过适当关注架构可以实现的项目持续时间的可衡量缩短（最多 25%）。第二部分讨论了主要 TIBCO 产品的组织，并描述了解决方案如何从设计进入生产。第三部分使用设计模式来探讨数十种设计选择，定义人员和系统如何交互和协调工作。第四部分考察解决方案架构，探讨服务的概念，并讨论构建解决方案时如何应用参考架构。

## TIBCO 架构图书系列

作为系列中的第一本书，TIBCO® Architecture Fundamentals 只是开始讨论使用 TIBCO 产品架构解决方案（图 P-2）。它为架构基于 TIBCO 的解决方案奠定了基础，并作为系列的共同基础。每本更高级的书籍都探讨了一种不同风格的解决方案，所有这些都基于 TIBCO 技术。每本书都探讨了与该风格的解决方案相关的其他 TIBCO 产品。每本书都定义了与该风格相关的更大、更专业的架构模式，所有这些都建立在本书中介绍的基础设计模式之上。

![](img/a5bd06048ef97205a9f6cf516fba3841_20_0.png)

图 P-2：TIBCO 架构图书系列初始版本

## 目标读者

TIBCO® Architecture Fundamentals 面向为 TIBCO 产品发挥重要作用的解决方案设计的架构师和首席工程师编写。企业架构师也将了解如何使用参考架构来记录设计模式。此类参考架构表达了他们的设计意图，并能高效地为项目团队提供方向。

为了从本书中获取最大收益，读者最好已经对 TIBCO 产品集有一定的了解。提供的主要 TIBCO 产品及其组织概述是补充性的，旨在丰富产品手册中包含的信息。

全书中，大多数图表采用 UML 表示法，特别是类图、活动图和复合结构图，偶尔使用其他 UML 表示法。在大多数情况下，这些图表的含义应该是直观明显的，因此正式理解 UML 表示法并不是阅读本书的要求。另一方面，UML 表示法具有一定的形式性和精确性，当被正确理解时，允许读者从图表中提取更多信息。*统一建模语言参考手册，第二版，* 是这方面的优秀参考。

- 1. James Rumbaugh, Ivar Jacobson, and Grady Booch, *统一建模语言参考手册，第二版，* Boston: Addison-Wesley (2004).

## 详细学习目标

阅读本书后，您应该能够：

- 解释现代 IT 项目所需的设计视角以及总体架构、架构和参考架构的概念
- 预测架构对项目持续时间可能产生的积极影响，并解释项目架构师和企业架构师在实现这一效益中的作用
- 解释基本的 SCA 概念并读取 SCA 图
- 描述核心 TIBCO 产品：TIBCO Enterprise Message Service™、TIBCO ActiveMatrix® Service Bus、TIBCO ActiveMatrix® Service Grid、TIBCO ActiveMatrix® BPM 和 TIBCO BusinessEvents™
- 为基本系统交互选择适当的设计模式，并识别和选择要使用的适当 TIBCO 产品
- 概述 TIBCO ActiveMatrix Service Bus 中策略的功能
- 为中介、外部系统交互和活动协调选择适当的设计模式
- 解释服务的概念以及决定何时值得投资于服务的标准
- 解释解决方案架构应如何表征，以及参考架构如何应用于解决方案的构建

## 图书组织

本书分为四个部分，如图 P-3 所示。第一部分涵盖基础概念：架构、参考架构、解决方案架构、架构师的角色以及服务-组件架构 (SCA)。本书这部分的讨论相对抽象（高层次）且与技术无关。

第二部分涵盖最常用 TIBCO 产品的架构：TIBCO Enterprise Message Service (EMS)、TIBCO ActiveMatrix 产品套件和 TIBCO BusinessEvents。本节的讨论在

![](img/a5bd06048ef97205a9f6cf516fba3841_22_0.png)

图 P-3：图书结构

本节具有技术特定性和详细性，深入产品结构和架构。尽管讨论针对产品的当前版本（TIBCO Enterprise Message Service 6.x、TIBCO ActiveMatrix Service Bus 和 Service Grid 3.x、TIBCO ActiveMatrix BusinessWorks 5.9、TIBCO ActiveMatrix BPM 1.x 和 TIBCO BusinessEvents 4.x），但随着这些产品的发展，大部分讨论将保持有效。大多数产品更改将导致增补而非更改。

第三部分考察基础设计模式：组件对之间的交互、事件驱动交互、策略、中介、外部系统访问以及活动协调。本节的讨论是技术中立的设计模式和这些模式的产品特定实现选择的混合物。一些讨论，特别是围绕策略的讨论，相当详细。

第四部分着眼于构建解决方案，考察服务的概念，通过细化过程构建解决方案，并应用参考架构（设计模式）。本节的讨论再次是抽象的（高层次）且与技术无关。

本书旨在线性阅读，但对此有一定的灵活性。第一部分和第二部分可以独立阅读，但第三部分的讨论需要理解前两部分。第四部分可以在第一部分之后阅读，但如果先阅读了第二部分和第三部分，读者会发现其讨论更具说服力。





## Acknowledgments

Presenting material that touches on as many topics as this book does, to say the least, challenging. This book series, and in fact the entire approach to presenting the material, would never have occurred without the persistent combination of challenge and encouragement provided by Michael Fallon, Madan Mashalkar, and Alan Brown over the past decade. Through them I have learned a great deal about both the challenges and techniques of knowledge transfer.

The design patterns presented in this book are a synthesis of the collective experience of the TIBCO global architects with whom I have worked over the years: Dave Ashton, Pong-Ning Ching, Richard Flather, Ben Gundry, Nochum Klein, Dave Leigh, Marco Malva, and Janet Strong. It is through their collaboration and the efforts of the other field architects that these patterns have been explored, refined, and tested.

I have received much support from TIBCO Software Inc. in the production of this book. For this I would like to thank Wen Miao, Paul Asmar, Jan Plutzler, and Murray Rode.

Many people reviewed the draft manuscript and provided valuable feedback. Comments from Bert Hooyman, Ignacio Silva-Lepe, and Lee Kleir led to significant improvements in the structure and content of the book. Feedback from Jose Carlos Estefania Aulet, Michael Blaha, Massimiliano Bonaveri, Antonio Bruno, Lloyd Fischer, Alex Garrison, Yuri Gogolitsyn, Jose Maria Lopez Higuera, Brian Hinsley, Alexandre Jeong, James Keegan, Joseph Meyer, Alexander Orsini, Mohan Sidda, Mark Shelton, and Moritz Weinrich helped to further refine the content. I thank you all for your support.

Finally, I would like to thank my wife, Maria, for supporting me in the writing of yet another book. Without her support, nothing is possible.

## About the Author

![](img/a5bd06048ef97205a9f6cf516fba3841_26_0.png)

Dr. Paul C. Brown is a principal software architect at TIBCO Software Inc., author of Succeeding with SOA: Realizing Business Value Through Total Architecture (Addison-Wesley, 2007) and Implementing SOA: Total Architecture In Practice (Addison-Wesley, 2008); and a coauthor of the SOA Manifesto (soa-manifesto.org). His model-based tool architectures are the foundation of a diverse family of applications that design distributed control systems, process control interfaces, internal combustion engines, and NASA satellite missions. Dr. Brown's extensive design work on enterprise-scale information systems led him to develop the total architecture concept: Business processes and information systems are so intertwined that they must be architected together. Dr. Brown received his Ph.D. in computer science from Rensselaer Polytechnic Institute and his BSEE from Union College. He is a member of IEEE and ACM.

# Part I

## Concepts

> The obvious is that which is never seen until someone expresses it simply.
> —K. Gibran

## Chapter 1

### The IT World Is Evolving

### From Systems to Processes

Business pressures are changing the way things are done in the IT world. The system-centric design focus of the past (Figure 1-1) is no longer sufficient for today’s projects. The reason for this is that a narrow focus on individual systems leads to a proliferation of point-to-point interfaces. They are so specific in terms of implementation technology and information content that they are unusable in any other context. The resulting rat’s nest of dedicated interfaces is brittle and expensive to maintain. It impedes the enterprise’s ability to respond to changing business conditions.

Service-oriented architecture (SOA) is based on the design concept that functionality can be packaged and made accessible in a way that allows common capabilities to be implemented once and shared widely.

![](img/a5bd06048ef97205a9f6cf516fba3841_31_0.png)

**Figure 1-1: System-Centric Design Focus**

Most services end up being wrappers around functionality that already resides in one or more existing systems. The service provides access to this functionality in a platform-neutral manner, thus facilitating the usability of the service.

Conceptualizing suitable services, however, requires an expanded design focus (Figure 1-2). Consideration of the service users as well as the service providers is required to ensure that the functionality is conveniently usable. Conceptualizing the service operations requires thinking about the capabilities of the systems providing the functionality and the needs of the systems utilizing the functionality. A failure to

![](img/a5bd06048ef97205a9f6cf516fba3841_31_1.png)

**Figure 1-2: Service-Centric Design Focus**

take the consumer needs into account yields services that are not well suited to the consumer. Such failures negate all of the potential SOA benefits.

Improving the business often requires optimizing a collaborative business process (Figure 1-3). In these processes the actual structure of the business process is not explicitly represented—it is implicit in the pattern of communications between the process participants. For example, the implicit process shown in Figure 1-3 starts when a user interface action invokes a service provided by System A, which invokes a service provided by System B, which ultimately invokes a service provided by System C. Improving such processes requires a design focus that encompasses all of the process participants and their interactions.

Business process management (BPM) seeks to further improve a business process through its explicit management (Figure 1-4). In contrast with collaborative business processes, a managed business process requires an explicit representation of the business process and the resources required to execute the process. The process manager then manages the process through a series of interactions with the process participants, generally some combination of both people and systems. This type of project requires a design focus that encompasses the process definition, the process manager, and all of the process participants.

What these examples illustrate is that the focus of IT projects is evolving away from system-centric design toward process-centric

![](img/a5bd06048ef97205a9f6cf516fba3841_32_0.png)

![](img/a5bd06048ef97205a9f6cf516fba3841_33_0.png)

design. This shift certainly makes sense from the perspective of business-IT alignment since business process improvements are what bring value to the enterprise. Process definitions provide the tangible connection between the business and IT. Whether a process defines an unmanaged collaboration or a managed orchestration, it precisely identifies the participants (both people and systems) and defines their required interactions. This perspective thus defines the requirements for each participant while ensuring that these requirements, collectively, provide business value.

Many business processes will extend beyond the boundaries of the enterprise to include customers, business partners, and regulatory agencies. These processes define the role of your enterprise in the larger ecosystem in which it participates. They define the interactions between your enterprise and external entities and, in so doing, define the requirements for external-facing system interfaces.

Whether processes are fully contained within the enterprise or extend beyond its borders, it is the process perspective that is required to conduct today's IT projects and keep them focused on delivering business value. But who assembles this perspective and relates it to the systems that are involved? The answer is the architect.

## Architecture and Architects

When a design involves two or more participants (whether systems or organizations), the processes that define the required participants and their collaboration must be rationalized. The product of this effort is the solution architecture, and the responsibility for producing it belongs to the architect.

What actually comprises an architecture will be discussed in the chapters that follow, but for now we simply make an observation: It is amazing how infrequently projects consciously define their architectures. Ask yourself: Is there is anybody on your project team whose responsibility it is to define the business processes and identify the participants and their interactions? Does anybody evaluate this architecture in terms of its suitability for the task at hand? But before you answer these questions, take a look at the next few chapters to understand what we mean by architecture—you may be a bit surprised.

If the answer is no, then nobody is responsible for the overall architecture. Often you end up with an accidental architecture, the result of an accumulation of system-centric design decisions. This is the source of the chewing-gum-and-bailing-wire collection of systems that result in high IT maintenance costs and lengthy development projects.

The alternative, a well-considered architecture, is not just nice to have. As we shall see in Chapter 5, spending time on architecture consistently leads to shorter project durations—shorter by as much as 25%. You literally can’t afford to ignore architecture.

There is, however, a challenge. Individual projects rarely (if ever) implement complete architectures. Instead, each project implements or modifies only a fragment of the enterprise architecture. It takes the accumulated results of multiple projects to realize the enterprise architecture.

Two distinct architecture roles emerge from this challenge: project architects and enterprise architects. Enterprise architects define the overall vision for the enterprise and guide the projects so that each contributes to achieving the vision. Their design scope is the entire enterprise. Project architects have a narrower scope: the portion of the enterprise architecture that is impacted by the present project. They are responsible for determining exactly what this scope is and making changes in a manner that is consistent with the enterprise architecture vision. Project and enterprise architects must obviously collaborate to



实现企业架构愿景。第5章详细探讨了这两个角色及其交互。

## Summary

随着您设计IT系统的方法变得更加复杂，指导设计的视角必须不断演进。早期的设计主要关注单个系统的需求。服务迫使视角扩展，不仅包括服务提供者，还包括服务消费者。改进业务流程需要关注所有流程参与者（包括人员和系统）及其交互。业务流程管理需要流程的显式模型，以及理解流程管理者如何与所有流程参与者交互。这种演进反映了思维从系统中心设计向流程中心设计的转变。

维护包含业务流程以及流程中涉及的多个系统和组织的视角的责任在于架构师。但您不会一次性构建企业的业务流程和系统：您是逐步构建，一次一个项目。这需要架构师角色的两种变体。企业架构师保持全局视角，并定义最终的企业架构应该是什么样子。项目架构师更狭隘地关注当前项目影响的企业架构部分。企业架构师指导项目架构师非常重要，以确保各个项目的设计决策与企业架构愿景保持一致。

让我们先看看当我们说架构时是什么意思。

## Chapter 2

### The Scope of Total Architecture

当您查看当今的业务流程时，面临两个无法回避的事实：首先，业务流程参与者包括系统和人员；其次，业务流程设计与IT系统设计紧密交织，无法独立设计。

这两个事实共同主张采用全面的架构和设计方法，该方法既包含人员和系统，也包括定义其交互的流程以及流程中涉及的信息（和其他工件）。我们称这种全面的方法为全面架构（图2-1）。

不幸的是，许多项目团队和企业架构小组没有人负责这一全面架构范围的责任。相反，他们有许多专家：负责流程设计的业务分析师；负责组织流程中涉及人员的经理和主管；负责流程中涉及信息的数据库管理员和数据质量专家；以及负责这些系统各个方面的应用、服务、基础架构和网络架构师。然而，这些人中没有人负责确定所有这些部分是否能够协同工作以成功实现业务目的。

![](img/a5bd06048ef97205a9f6cf516fba3841_37_0.png)

图2-1：全面架构范围

没有人负责全面架构的后果是，这些部件通常无法很好地契合，至少在初期是这样（图2-2）。结果是需要返工来完善这些部件，以便在项目完成时它们能够正确契合。如第5章将看到的那样，如果没有充分考虑架构，由此产生的返工可能会使复杂项目的持续时间翻倍。如果适当考虑架构，这些项目的持续时间可缩短多达25%。

![](img/a5bd06048ef97205a9f6cf516fba3841_37_1.png)

图2-2：没有全面架构视角

全面架构带来的第一个挑战仅仅是保持全局视角——理解单个业务流程以及这些流程如何要求人员和系统进行交互。我们还需要理解业务流程如何相互交互，因为每个流程都会生成或消耗其他流程的工件。这种交互大部分涉及信息交换，因此您需要知道信息存储在哪里，以及业务流程在何时、以何种方式需要其移动。

理想情况下，有一个人——架构师——负责保持所有这些的焦点，并确保关于人员（组织）、系统、信息和业务流程的本地决策在整体上保持一致。有效履行这一角色还需要一定的权限来调整本地决策，以确保它们与全局保持一致。

当然，现实世界往往远非理想。在许多情况下，没有人负责维护全面架构视角。然而，这并不使该视角变得不重要。即使您的个人职责范围较窄，您越是保持全面架构的视角，就越能确保至少您自己的部分能够顺利融入全局。

维护全面架构视角还能使您识别其他部分是否契合不佳并提出问题。当然，由于您没有整体权限来强制变更，您将不得不“推销”变更是必要的这一想法。接受这个挑战，因为作为架构师，这是一项有用的技能。无论如何，您都必须说服他人，您的架构理念将解决他们的问题，所以您不如在成长为该角色的过程中培养自己的技能。

当然，仅仅说您需要考虑所有全面架构方面，并不能告诉您如何去做。让我们看看它们如何共同构成一个架构。

## Aspects of Architecture

对许多人来说，架构一词唤起的是图3-1所示的那种方框和线条图的形象。这种视角很重要，因为它显示了组件及其通信通道，但它只讲述了故事的一部分。例如，它不会告诉您正在执行的工作的性质，也不会告诉您参与者如何协作来完成该工作。

工作的组织以及参与者在执行该工作时的协作也是架构的重要方面（图3-2）。在IT世界中，工作采用流程的形式。通过将这些流程映射到架构模式的元素上，图景才算完整。除了最简单的情况之外，架构将涉及多个流程，每个流程都映射到架构模式上。

图3-1：架构模式草图

- 富互联网应用程序
- BPM
- TIBCO SOA BUS
- Web
- J2EE
- 数据仓库

### Process Models

流程模型只是活动结构，指示正在执行的活动以及交换的工件。在许多情况下，这些工件只是数据结构，但也可能存在货物和付款等物理工件。

在图3-3所示的流程模型示例中，我们看到五个活动。第一个活动只是选择要执行的工作，在此例中为检查订单状态。与第二个活动的交互涉及一条指示“已选择检查订单状态”的通信。第二个活动收集识别订单所需的信息，以便检索其状态，并将此信息传达给下一个活动。第三个活动提交订单状态请求并传达该请求。第四个活动执行订单状态请求并返回订单状态结果。最后一个活动显示状态结果。

在该流程的大多数交互中，所传达信息的性质相对简单，信息内容隐含在图中给通信工件的标签中。但术语“订单状态结果”是模糊的：它实际上传达了多少信息？这种模糊性使得有必要将通信的信息内容作为流程模型的补充进行建模。图3-4显示了此示例结果中可能包含的一些信息。请注意，实际的数据结构并未建模——只建模其信息内容。

![](img/a5bd06048ef97205a9f6cf516fba3841_42_0.png)

图3-2：IT架构的重要方面

![](img/a5bd06048ef97205a9f6cf516fba3841_42_1.png)

图3-3：检查订单状态流程模型

![](img/a5bd06048ef97205a9f6cf516fba3841_43_0.png)

图3-4：订单状态结果的可能信息内容





## 架构模式

架构模式展示了流程中参与者的结构。它标识了参与者以及它们之间可用的通信通道。它还描述了对参与者和通信通道的任何约束。

图 3-5 是当今许多企业中常见的模式示例。客户（一个人）使用键盘和显示器在本地与浏览器交互。浏览器通过 WAN 使用 HTTP 与 Apache Tomcat 应用服务器交互。应用服务器通过 JMS 上的 SOAP 访问服务，这些服务由 TIBCO ActiveMatrix BusinessWorks™ 实现提供。服务通过专有接口访问后端订单管理系统。符合总体架构概念，架构模式中既包含人员也包含系统。

![](img/a5bd06048ef97205a9f6cf516fba3841_44_0.png)

图 3-5: 架构模式示例

作为架构模式的一部分，适当指示参与者可以扮演的角色上的约束。示例显示了三个这样的约束：应用服务器将保持无状态；对后端系统的访问将通过服务中介；应用程序数据持久性将由后端系统管理。

## 进程-模式映射

将进程模型映射到架构模式涉及做出设计决策，即哪些参与者将执行流程中的哪些活动。图 3-6 的示例使用 UML 活动图来显示映射。图表中的每个泳道代表一个进程参与者。然后将进程活动叠加到泳道上，从而指示哪个参与者负责哪些活动。分配给不同参与者的活动之间的交互表明这些参与者需要交互，从而表明需要接口。在将进程活动映射到参与者时出现的一个有趣的事情是，某些进程活动变得分布在多个参与者之间。在此示例中，“查询订单状态”活动变成了分布在 Apache Tomcat、ActiveMatrix BusinessWorks™ 和订单管理系统上的三个活动。同样，“显示状态结果”变成了分布在 ActiveMatrix BusinessWorks、Apache Tomcat 和浏览器上的三个活动。

| 客户 | Internet Explorer 或 Firefox | Apache Tomcat | ActiveMatrix BusinessWorks | 订单管理系统 |
| :--- | :--- | :--- | :--- | :--- |
| | 显示选项 | | | |
| 选择“检查订单状态” | 提示输入订单 ID | | '查询订单状态' 活动 | |
| 输入 orderID | 提交查询请求 | 调用查询服务 | 询问后端系统 | |
| 读取结果 | 显示结果 | 格式化结果以供显示 | 返回查询结果 | 获取订单状态 |
| | | *显示状态结果* 活动 | | |

## 为什么你应该关心架构？

询问为什么你应该关心架构是合适的。现实是，现实世界中的流程和模式很复杂，进程模型可以映射到架构模式的方式有很多种。这些映射反映了设计决策：哪些参与者应该负责每个活动？哪些活动应该分布在多个参与者之间以及如何分布？每个交互应该使用哪些通信通道？

即使有最好的架构模式，不恰当的映射也可能导致致命故障——一种需要进行重大返工的故障。将进程映射到模式的目标是使映射显式化，以便在它仍然是纸上设计时可以对其进行检查、审查和改进。此阶段的更改成本低廉且易于适应。

无论如何，为了完成设计，必须在某个时间点进行此映射，你还需要进行映射来评估架构模式的充分性。唯一的真正问题是何时进行映射。正如我们在第 5 章中将看到的，来自实际项目的证据表明，在项目早期进行映射可以将整体项目持续时间减少多达 25%。项目越大、越复杂，架构对项目持续时间的影响就越大。

记录映射很重要：绘制图片并保存它。映射往往是口头进行的：显示架构模式，有人讲解模式中的参与者如何执行流程。不幸的是，只有参与讨论的人才会理解映射，而且这种理解可能不完整。采用这种方法，你失去了与他人共享映射的能力。未参与讨论的架构师将无法学习、审查和评论。业务人员将无法审查和验证拟议的流程执行。设计人员和开发人员将不完全了解他们的组件预期如何参与流程。

## ATM 架构示例

由于查询示例相对简单，让我们来看看一个更丰富的架构，这次是涉及自动柜员机 (ATM) 的银行系统。此架构（图 3-7）涉及四个不同的进程模型（取现、存款、查询余额和转账），它们都映射到同一架构模式。

## ATM 架构模式

此示例的架构模式（图 3-8）相对简单。ATM 系统包含两种类型的组件：ATM 机和 ATM 服务器。其余组件是使用 ATM 服务的人员（客户）以及实际管理账户余额的银行系统。

![](img/a5bd06048ef97205a9f6cf516fba3841_47_0.png)

![](img/a5bd06048ef97205a9f6cf516fba3841_48_0.png)

图 3-8: ATM 架构模式

## ATM 取现进程模型

此架构中执行有四个进程。其中之一是图 3-9 中所示的取现进程。图表显示了此进程的晴天场景。这种特定的进程描绘不一定特定于 ATM 方法，同样很好地描述了与人工柜员的交互，尽管涉及的工件有一些差异。

取现进程始于客户出示凭证（例如，ATM 卡）和某种形式的身份识别（例如，PIN 码）。第一个活动使用一些参考信息对客户进行身份验证，这些信息指示凭证和身份识别之间可接受的关联。接下来，标识账户并建立客户访问账户的授权。建立资金的可用性，如果可用，资金将发放给客户。进程以更新账户余额并向客户提供收据而结束。

除了活动的结构之外，进程还指示每个活动所需的输入和产生的结果。输入和结果很重要，因为它们通常表明需要与其他业务流程及其支持系统进行交互。交互通常需要努力来实现，因此认识到这种交互的需要澄清了项目的真实范围。

当然，此进程模型是不完整的，因为它没有显示如果资金不可用或资金未成功发放会发生什么。在真实架构中，这些和其他

![](img/a5bd06048ef97205a9f6cf516fba3841_49_0.png)

备用场景将需要从业务流程角度进行详细说明。

应仔细考虑进程模型中活动的排序。如果进程模型显示特定的活动序列，如图 3-9 所示，那么实现该进程的人除了按特定顺序执行这些活动之外别无选择。





为了在实现流程时获得最大灵活性，指明哪些活动可以并行执行非常重要。图 3-10 展示了提现流程的一个假设性重构，以显示允许的并行性。该流程表明，身份验证、授权和资金可用性验证的活动可以并行执行。同样，它表明收据打印和账户余额更新可以同时进行。

在实现流程时，以并行方式显示活动可提供最大灵活性。设计者现在意识到

![](img/a5bd06048ef97205a9f6cf516fba3841_50_0.png)

图 3-10：带并行化的提现流程模型

某些活动可以同时执行以最大限度地减少流程中的延迟。另一方面，先前所示活动的顺序执行也是完全可以接受的。

## ATM 提现流程-模式映射

将提现流程映射到 ATM 架构模式如图 3-11 所示。与前面的示例一样，某些活动分布在多个参与者之间。在这种情况下，分布本身引入了一些需要对流程进行细化的异常场景。一个值得关注的特定场景是，资金可用性验证与资金分发报告之间可能存在延迟。此处需要避免的问题是，在账户余额更新之前，资金在银行系统中仍显示为可用，并通过某种未指定的机制被提取。

解决此问题的方法是将“验证资金可用性”活动细化为获取发放授权的活动。此发放授权会在账户中冻结资金

| 客户 | ATM 机 | ATM 服务器 | 银行系统 |
| :--- | :--- | :--- | :--- |
| 插入卡并输入 PIN | 显示交易选项 | | |
| 选择提现 | 提示输入金额 | | |
| 输入金额 | 提交发放授权请求 | 确定银行并转发请求 | 识别客户、识别账户、授权发放 |
| | | 转发响应 | |
| 取走现金 | 发放现金 | | |
| | 报告资金已发放 | 转发报告 | 更新账户余额 |
| 取走卡片和收据 | 打印收据并返还 ATM 卡 | 转发确认 | |

图 3-11：提现流程-模式映射

![](img/a5bd06048ef97205a9f6cf516fba3841_52_0.png)

图 3-12：带服务的 ATM 架构模式

并授权在指定时间段内将资金交付给客户。此对话涉及随授权一起返回授权编号，并在报告资金发放时提供相同的授权编号。此时，资金冻结被解除，账户被扣除实际交付的金额。

图 3-11 中的示例说明了在将流程映射到架构模式时可能出现的设计问题类型。显式建模映射不仅提供了识别设计问题的机会，还提供了修改设计以解决该问题的机会。

## 带服务的 ATM 架构示例

涉及服务的设计可以以同样的方式轻松表示。起点是更新架构模式以指示服务在哪里发挥作用（图 3-12）。在此示例中，添加了账户管理服务，ATM 服务器提供服务实现，ATM 机使用这些服务。

仅将服务添加到架构模式并不指示服务操作如何参与流程。该信息是在将流程映射到架构模式时添加的。图 3-13 显示了修改后的流程-模式映射，以指示正在调用哪些服务操作。

增强映射以显示流程操作发生的位置，可提供大量有用信息。它既显示调用操作时幕后发生了什么，也显示该操作如何支持更大的业务流程。这两种视角都是

| 客户 | ATM 机 | ATM 服务器 | 银行系统 |
| :--- | :--- | :--- | :--- |
| 插入卡并输入 PIN | 显示交易选项 | | |
| 选择提现 | 提示输入金额 | | |
| 输入金额 | obtainDisbursalAuthorization (账户管理服务) | 验证卡并获取批准 | 识别客户/验证客户信息 |
| | | 转发响应 | |
| 取走现金 | 发放现金 | reportFundsDelivered (账户管理服务) | 转发报告 更新账户余额 |
| 取走卡片和收据 | 打印收据并返还 ATM 卡 | 转发确认 | |

图 3-13：带服务的 ATM 提现流程-模式映射

对于验证服务操作能否充分支持其预期用途至关重要。此外，如果对服务操作的重用有预期，则其他业务流程的映射应能够使用相同的操作。例如，资金转账可以由一个账户上的 obtainDisbursalAuthorization 和 reportFundsDelivered 以及第二个账户上的 depositFunds 组装而成。

## 摘要

架构有三个基本方面：架构模式、一个或多个流程模型，以及这些流程模型到架构模式的映射。架构模式显示流程中的参与者、它们之间的通信通道以及它们使用上的约束。每个流程模型显示特定类型的工作是如何组织的，以及执行该工作所涉及的工件（信息和物理实体）。

流程-模式映射显示流程中的参与者如何执行流程的工作。

将流程活动映射到流程参与者带来许多优势：

- 它暴露了许多设计决策，并使其解决方式明确化。当单个活动由单个参与者执行时，映射指明该参与者。
- 当一个活动向另一个活动提供输入，且这些活动分配给不同的参与者时，映射指明两个参与者需要交互——以及需要一个接口！
- 当活动分割到多个参与者之间时，映射指明每个参与者的详细职责，以及它们之间交互的需求。
- 分析映射可以让你识别瓶颈，并确定何处需要负载分布。
- 映射能够对故障模式（单个参与者和单个交互的丢失）进行详细检查，这可能会促使对流程进行修改，以更好地处理故障。

记录完整架构（包括流程-模式映射）非常重要。它使架构明确化，以便其他架构师可以轻松地检查和评审。它为利益相关者（尤其是业务人员）提供了验证流程定义并确认拟议实现是否适合其需求的机会。最后，它帮助负责各个参与者的设计人员清楚地理解其设计要求，包括其组件在更大设计中所扮演的角色。

架构文档澄清了服务在设计中预期扮演的角色。它展示了服务操作如何参与业务流程，而业务流程是其需求的最终来源。它展示了服务的内部架构，这是验证服务操作支持业务流程能力所必需的视角。最后，它提供了建立重用潜力的机会：同一服务操作在两个或多个流程中的参与。





## 参考架构

企业的架构可能涉及数百或数千个进程，这些进程在企业的架构模式下运行。单独记录每个进程可能是一项艰巨的任务。然而，许多进程遵循类似模式是很常见的：工作具有相似的结构，并且该结构一致地映射到架构模式上。在这种情况下，可以通过在参考架构中捕获其共同模式来记录这些进程。

将一个企业的架构与另一个企业的架构进行比较也同样复杂。单个进程和架构模式的细节经常不同，但它们的结构通常相似。同样，相似的结构可以以参考架构的形式被捕获和共享。

那么什么是参考架构？它只是一个抽象的架构（图 4-1）。参考进程模型显示工作进程的抽象结构。参考架构模式显示进程参与者的抽象结构。进程-模式映射显示抽象进程如何映射到抽象架构模式上。

- Bass 等人将参考进程模型简称为参考模型，将参考架构模式简称为架构模式。Len Bass, Paul Clements, 和 Rick Kazman, 《软件架构实践》第二版，波士顿：Addison-Wesley (2007)。

![](img/a5bd06048ef97205a9f6cf516fba3841_57_0.png)

图 4-1：IT 参考架构的基本要素

## 参考进程模型

参考进程模型是进程的抽象版本。例如，图 4-2 是图 3-3 中所示进程的抽象版本。抽象进程与更详细的模型具有完全相同的结构，传递的工件是更详细模型中传递的工件的抽象。这种结构相似性是参考进程模型的基本要素。这种相似性确保对参考模型的推理也适用于更详细的模型。

![](img/a5bd06048ef97205a9f6cf516fba3841_57_1.png)

图 4-2：参考进程模型示例

## 参考架构模式

参考架构模式是架构模式的抽象。例如，图 4-3 是图 3-5 中所示架构模式的抽象版本。请注意，结构完全相同。结构相似性既是抽象参考架构模式的基本要求，也是从参考架构模式创建实际架构模式的基本要求。

![](img/a5bd06048ef97205a9f6cf516fba3841_58_0.png)

图 4-3：参考架构模式示例

## 参考进程-模式映射

参考架构的进程-模式映射（图 4-4）如你所料：将参考进程模型映射到参考架构模式。映射明确了哪些参与者负责哪些活动，以及当活动分布在多个参与者之间时，这些单个参与者的角色。同样，结构必须与被抽象的映射的结构相同。

## 参考架构的应用

参考架构从普通架构中抽象出共同特征。通过这样做，它们提供了一种在不同架构之间展示共同结构的方法。这在多种情况下很有用：

| 人员 | 浏览器 | 应用服务器 | 服务提供商 | 后端系统 |
| :--- | :--- | :--- | :--- | :--- |
| | 显示选项 | | | |
| 选择查询 | 提示输入查询参数 | | | |
| 输入数据 | 提交查询请求 | 调用查询服务 | 查询后端系统 | 返回请求的信息 |
| 读取结果 | 显示结果 | 格式化结果以供显示 | 返回查询结果 | |

图 4-4：参考进程-模式映射

- 简化记录多个共享共同结构并映射到共同架构模式的进程。参考架构允许使用单个进程模型和单个映射来记录具有相同结构的进程集合。

- 在不同架构之间共享设计模式。在这些情况下，参考架构捕获共同的工作结构和抽象的架构模式。

- 指定解决特定类型问题的首选方法。在这些情况下，参考架构捕获解决问题的共同工作结构，并说明工作结构应如何映射到特定架构模式上。

最后一种情况在企业中很重要，因为它为企业架构师向项目架构师传达首选方法提供了手段。在这些情况下，架构模式通常非常具体，指示企业内所需的实际组件类型。相比之下，进程模型更抽象，涵盖结构相似的进程系列。例如，企业架构师可能希望指定如何使用企业首选的架构模式（图 3-5）执行查询（图 4-2）。生成的映射将类似于图 4-5，将通用进程映射到特定架构模式上。

## 摘要

参考架构是架构的抽象版本。它与架构具有相同的结构，包括进程模型、架构模式以及每个进程模型到架构模式的映射。区别在于，每个进程模型描绘一组实际进程的抽象结构，而架构模式描绘参与者及其通信渠道的（可能）抽象结构。

因为参考架构抽象了结构，它们提供了一种便捷的方式来传达结构，而不必被具体细节所束缚。它们对于总结结构很有用：

| 人员 | Internet Explorer 或 Firefox | Apache Tomcat | ActiveMatrix BusinessWorks | 订单管理系统 |
| :--- | :--- | :--- | :--- | :--- |
| | 显示选项 | | | |
| 选择查询 | 提示输入查询参数 | | | |
| 输入数据 | 提交查询请求 | 调用查询服务 | | |
| | | | 查询后端系统 | |
| | | | | 返回请求的信息 |
| 读取结果 | 显示结果 | 格式化结果以供显示 | 返回查询结果 | |

图 4-5：带有特定架构模式的参考架构映射

## 架构师及其角色

### 业务流程与组织孤岛

业务流程经常跨越多个系统及其组织孤岛（图 5-1）。在过去，对这些业务流程进行更改的大多数项目往往专注于与单个应用孤岛相关的单个活动。这些项目的设计重点是以系统为中心的。后来，另一个项目会处理另一个活动，以此类推。大部分情况下，业务流程通过一系列以系统为中心的项目逐步演变。

然而，这一图景已经发生了变化。如今，项目通常需要对多个系统进行协调更改。推动这一点的一个因素是对业务流程进行更大规模改进的需求，例如缩短流程执行的总时间范围。另一个因素是引入面向服务架构（SOA）和业务流程管理（BPM）等新的架构风格。服务通常是围绕现有系统功能的新抽象接口。业务流程管理引入了一个流程协调器来指导人员和系统的活动。因此，SOA 和 BPM 项目涉及对多个系统进行协调更改。而这带来了挑战。





![](img/a5bd06048ef97205a9f6cf516fba3841_63_0.png)

图 5-1: 业务流程与组织孤岛

## 开发流程

当项目专注于对单个系统的更改时，开发流程相对简单（图 5-2）。需求被汇总并交给负责该系统的开发团队。开发团队确定所需的更改并实现它们。结果经过质量保证（QA）测试，然后部署到生产环境。

![](img/a5bd06048ef97205a9f6cf516fba3841_63_1.png)

图 5-2: 以系统为中心的开发

![](img/a5bd06048ef97205a9f6cf516fba3841_64_0.png)

图 5-3: 以流程为中心的开发

这种开发流程对于对单个系统进行更改可能足够，但在对多个系统进行协调更改时却不足。为此，你需要图 5-3 所示的那种以流程为中心的开发。关键区别在于将有意识的架构步骤重新引入流程中。我们说是重新引入，因为经典软件工程在这里始终有一个架构步骤。然而，在许多开发团队中，这一步骤已经退化到不再存在的程度。如果是这样，则需要重新引入它。

对于使用敏捷开发的各位，你们需要特别关注架构在开发流程中是如何被处理的。在做架构决策时，很容易只关注当前构建（scrum）的需求。你们做出的决策以及为实施这些决策所做的开发投入，在后来遇到更复杂的架构挑战时，可能会让你们陷入困境。在做设计决策时，请确保将下游的架构挑战放在关注范围内。有关这些问题和权衡的更详细讨论，请参见 Boehm 和 Turner 的《平衡敏捷与纪律：给困惑者的指南》。¹

1. Barry Boehm 和 Richard Turner, 《平衡敏捷与纪律：给困惑者的指南》, Boston: Addison-Wesley (2004).

## 架构步骤

那么，这个架构步骤具体在做什么呢？这仅仅是对端到端业务流程以及支持它的端到端系统对话进行审查，梳理所需的更改，然后确定需要对各个组织和系统做出哪些更改。架构师正在主导开发流程，并确定每个开发团队需要做什么。

《实施 SOA》中描述的完整架构综合方法论，详细阐述了一种全面且高效的架构开发方法，其详细程度远非此处所能涵盖。尽管如此，退后一步，了解架构师通常面临的决策类型，仍然是有价值的。

图 5-4 说明了在面向服务架构中可能出现的一些问题。如果预期某个服务要向不同的前端系统提供功能，架构师需要考虑

![](img/a5bd06048ef97205a9f6cf516fba3841_65_0.png)

请注意，每个框通常既是组织边界，也是系统边界！

图 5-4: 架构决策

单个操作是否能支持多个前端系统。当需要访问后端系统时，服务是否应通过专有接口直接访问这些系统，还是应将这些接口本身封装为服务？服务应该是一个单体，还是应该由其他服务组成？

但最关键的问题是，哪些功能属于前端系统，哪些属于服务，哪些属于后端系统。正是在考虑这个问题时，架构责任的全部范围才变得清晰，因为这个问题无法从单个系统或服务的角度来回答。它需要对业务流程的所有参与者进行全局概览。

出于历史原因，功能应放在哪里的问题尤为重要。在面向服务架构出现之前，大多数前端系统直接与后端系统交互。前端系统最终包含两种逻辑的混合体。一种逻辑负责管理界面，另一种逻辑负责管理业务流程。业务逻辑的存在使得添加新界面变得复杂，因为业务逻辑需要被复制。多个界面的存在使得业务逻辑的维护变得复杂，因为它需要在多个前端系统中进行更新。

引入服务层或业务流程管理器，提供了通过将业务流程逻辑从前端系统移至共享服务或业务流程模型来改善局面的机会。由此产生的职责划分与旧 IBM 3270 绿屏界面中发现的类似。3270 提供了一组需要填写的字段，并管理这些字段之间的导航。用户填写字段，完成后按下“执行”键。此时，3270 收集所有数据并将其提交给执行业务逻辑的后端事务。在前端系统与其下方的服务或业务流程之间复制这种职责分离，可以显著简化企业架构的演进。

但是，重要的是你们要认识到，这种架构模式仅提供了分离界面和业务流程逻辑的机会。某人（即架构师）必须利用这个机会，企业才能实现收益。这应主动完成，在投资于这些系统和服务的设计之前，定义前端系统和各个服务的角色和职责，以及它们之间的接口。

## 架构师作为警察：一种反模式

主动的架构领导力很重要。遗憾的是，存在一种替代方法，它是一种常见的架构实践，应该避免。在这种替代方法中，架构师监管设计而不主导它。设计由开发团队协作制定——没有哪个团队负责整体业务流程和系统架构。只有在设计开始之后，架构师才会对其进行审查。这种模式的问题是，架构师此时提出的任何更改都要求开发团队进行返工。正如我们稍后将看到的，这种返工很容易使复杂项目的周期翻倍。因此，应该避免警察式方法。

## 项目章程

项目章程对项目的成功有重大影响。该章程应解决三个关键问题：

- 1. 量化业务期望
- 2. 建立成本和进度期望
- 3. 量化业务流程风险

## 量化业务期望

最佳实践是要求业务方量化他们对项目的期望。直接询问他们将如何衡量成功。答案能为设计工作带来焦点，并可能从根本上改变架构。

设想一个旨在提高业务流程中相关人员生产力的项目。但是提高多少呢？5% 的生产力提升需要自动化一些消耗人们时间的琐碎工作。50% 的生产力提升将需要自动化人们目前完成的一半工作。95% 的生产力提升要求完全自动化流程，并将少数剩余人员用于异常处理。

正如这所示，期望的量化可能对架构和设计的方法产生重大影响。因此，最佳实践不仅是量化期望，还要将度量构建到修订后的业务流程中。这


度量将确定项目在实现目标方面的成功程度，并指示是否有必要开展进一步工作。

## 确定成本和进度预期

从一开始就清楚了解关于项目成本和进度的业务预期非常重要，同样重要的是了解这些预期所代表的含义。我们都听过项目团队在项目第一天抱怨：“那些估算是从哪里来的？”这反映了一种严重的误解。虽然成本和进度数字最初可能只是估算，但到项目获批时，它们代表了业务预期，即量化的业务效益可以在项目的成本和进度指南内实现。

这意味着，架构师的首要任务应该是确定量化的业务效益是否确实可以在成本和进度指南内实现。应尽快、尽高效地做出此判断，以便如果答案是否定的，大部分时间和资源都能留而不用。这为企业在决定下一步该做什么时提供了最大的灵活性，无论是调整项目范围、增加时间和资源，还是取消项目并将资源用于实现其他目标。《Implementing SOA³》中描述的总体架构综合（TAS）方法论提供了一种高效的方法，用最少的时间和资源回答这个问题。

## 量化业务流程风险

项目章程要求的第三个关键理解是对业务风险的认识。不是与当前项目相关的风险，而是与项目影响的业务流程相关的风险。特别是，你需要了解两件事：

- 如果单次业务流程执行失败，业务影响是什么？
- 如果业务流程在某段时间内不可用，业务影响是什么？

3. Paul C. Brown, Implementing SOA: Total Architecture in Practice, Boston: Addison-Wesley (2008).

了解这些风险有助于架构师确定业务连续性在哪些方面是问题。这一点很重要，因为用于建立业务连续性的技术（容错、高可用性和站点灾难恢复）会显著增加所得系统的成本。一个完全容错且支持站点灾难恢复的解决方案，相比于仅实现所需业务功能，至少需要增加四倍的硬件和软件投资。只有在有适当业务依据时，才应进行此类投资。关于业务风险的更详细讨论可见于 *与SOA一起成功*⁴。

## 集成测试步骤

你当前开发流程中可能缺少的第三个步骤是系统集成。虽然在以系统为中心的设计中，直接部署更改并开始测试是常见做法，但对于分布式系统，这种方法可能导致混乱。原因是，在分布式系统中，往往难以确定问题的根源。

系统集成测试步骤只不过是对分布式系统元素进行组装的一个周密考虑的顺序。将A部分和B部分组合在一起，确保它们正在正常通信。然后添加C部分和D部分，确保它们正在正常通信。继续逐步添加各部分，直到整个解决方案在基本层面上运行。然后开始更高级的测试。

这个集成测试步骤听起来如此简单，以至于你可能会问自己为什么这是一件大事。答案是，在大型企业系统中，花几天时间进行周密考虑的集成过程与一次性打开一切之间的时间差异，可能长达数月之巨。这非常值得付出努力。

## 架构改善项目进度

架构不仅仅是一件好事。它对项目持续时间有可衡量的影响。图5-5展示了来自160个项目的数据摘要，显示架构和风险解决（架构分析）对项目中返工量的影响。图表上有三组曲线，一组代表来自

![](img/a5bd06048ef97205a9f6cf516fba3841_70_0.png)

Figure 5-5: 架构与项目持续时间⁵

5. Barry Boehm, “Making a Difference in the Software Century,” Computer, IEEE, March 2008, pp. 32–38. Used by permission. The data upon which the graph is based can be found in Appendix E of Barry Boehm and Richard Turner’s Balancing Agility and Discipline: A Guide for the Perplexed, Boston: Addison-Wesley (2004).

小型项目（10K行代码）、中型项目（100K行代码）和超大型项目（1000万行代码）。仔细想想，你的整个架构构成了一个大型系统的系统，其总复杂度很可能远远超过这个超大型项目阈值。寻求对企业架构进行重大更改的项目很可能属于这个超大型类别。

那么这张图表在告诉我们什么？它表明，在大型项目中，如果几乎不投入架构工作，用于返工的时间将接近项目的100%——使项目持续时间翻倍。它还表明，随着为架构投入的时间增加，返工量会急剧下降。这种效果非常显著：为架构增加40%的时间，可将返工时间降至约5%。将为架构增加的时间与这少量的返工时间相结合，使项目增加的时间减少了50%，整体项目持续时间净减少了25%。架构不仅仅是可有可无的——它具有真正可衡量的效益。

架构工作能对项目持续时间产生如此显著的影响，这很合乎常理。你在高层设计仍主要是纸上演练时对其进行定义和分析，仅在受控实验中进行开发工作以解决可行性问题。你在设计仍是纸面且易于修改时，就能发现、找出并修正错误。相比之下，在项目后期发现和修正这些错误需要更多的返工。教训是：对架构进行应有的尽职调查。它将物超所值。

## 项目架构师和企业架构师的角色

在考虑架构时，一个重要事实凸显出来：你不会在单个项目中构建整个企业架构。相反，企业架构是逐步构建的，一次一个项目。因此，有两个重要的架构角色：项目架构师和企业架构师。项目架构师的角色是合理化当前项目的总体架构，包括业务流程和系统。结果是该特定项目需要构建的架构愿景。企业架构师为企业建立架构愿景，并指导各个项目为实现该愿景做出贡献。创建和共享架构愿景对这两个角色都至关重要。

## 项目架构师职责

项目架构师负责定义和传达项目工作的总体架构——即宏观设计。这包括：

- 定义端到端的业务流程和支持系统对话
- 识别并应用适当的参考架构
- 识别可使用的现有服务并将其纳入设计
- 识别新服务的机会，并与企业架构师合作评估这些机会，在适当时指定新服务

### 定义端到端的业务流程和系统对话

项目架构师的主要职责是定义当前项目所需的业务流程和系统对话的变更。这需要了解受影响的当前端到端业务流程以及支持它们的端到端系统对话。基于这一视角，定义了实现项目目标所需的变更，并识别了每个涉及系统所需的具体变更。

这项职责的一个重要方面是记录业务流程和系统架构，以便项目中的其他利益相关者能够理解和审查。这为业务社区提供了在设计进一步推进之前审查和验证拟议变更的机会。它还帮助负责各个系统的设计团队清楚了解其特定系统的要求以及它们如何融入整体图景。第3章中描述的技术对于这种沟通至关重要。

### 识别和应用参考架构

项目架构中一个具有挑战性的方面是确保项目架构有助于实现企业架构愿景。在这项工作中，一个重要的工具是参考


架构。企业架构师创建参考架构，以说明特定的工作模式应如何在预期的企业架构中实现。

在这方面，项目架构师的职责是识别当前项目中发现的工作模式，并确定应采用的适当参考架构。同样重要的职责是确定当前没有参考架构的工作模式出现的情况。如果这些工作模式似乎可能再次出现，则应让企业架构师参与进来，以定义适当的参考架构。

### 识别和应用现有服务

实现面向服务架构的优势需要在适当时重用现有服务，以避免构建不必要的接口。这要求项目架构师审查项目影响的业务流程，确定是否有可使用的现有服务，并将这些服务纳入架构中。

此练习通常需要一些创造性。通常，现有服务无法完美契合业务流程的初始概念化。在此，架构师必须尝试业务流程定义，以确定是否能找到一种既满足业务需求又允许使用现有服务操作的变体。如果不行，架构师应考虑新服务操作或修改后的服务操作是否合适。企业架构师应参与此后续讨论。

### 识别新服务机会

项目架构师处于理想位置，可以识别新的服务机会。这通常发生在项目架构师识别出看起来可能在其他环境中可用的功能时。然而，验证拟议服务在这些其他环境中的适用性通常超出了项目的章程范围。为此，必须让企业架构师参与，并让其参与贯穿服务规范的制定。之后，项目团队可以将服务作为项目的另一个组件来实现。

## 企业架构师职责

企业架构师的职责广泛，包括：

- 为企业定义目标架构
- 定义实用的演进策略
- 定义与目标架构一致的参考架构
- 指导项目团队朝着企业架构演进
- 直接参与需要复杂设计的项目
- 培训和指导项目架构师

### 为企业定义目标架构

企业架构师的主要职责是为企业定义目标架构。这项工作需要了解企业的业务驱动因素，并确定为响应业务需求所需的架构变更。除了仅仅定义目标架构之外，企业架构师还必须阐明架构变更如何促进企业应对业务状况的能力。

传达这一架构愿景与定义它同样重要。实际上，架构将通过各个项目进行的渐进式变更来实现。因此，项目团队理解架构愿景背后的理由非常重要，以便他们能将这种思维融入日常决策中。

### 定义实用的演进策略

无论新架构愿景多么美好，现实是业务目前正在使用旧架构运行，并且在过渡期间必须继续运行。因此，企业架构师定义一个实用且负担得起的迁移策略以在过渡期间保持企业运行非常重要。这通常比定义新架构更具挑战性。

例如，企业可能决定采用面向服务架构，但第一天没有任何服务。项目该怎么办？如果项目要以返回的业务效益来证明其投资的合理性，那么它不太可能承担得起构建其能识别的每个服务。在这种情况下，企业架构师必须提供指导，以确定实际应构建哪些服务。

### 定义与目标架构一致的参考架构

企业架构通常关注架构模式——组件的排列、它们之间的通信通道以及管理其使用的准则。然而，仅凭这一点不足以指导项目架构师正确实现该架构。工作功能可以映射到架构模式的方式有很多种。其中一些是好的，另一些则是不好的。

参考架构的目的是定义工作流程应如何映射到架构模式。无论参考架构是作为一个参考架构（将许多不同的工作流程映射到单个架构模式）还是作为一系列参考架构（每个参考架构将单个工作流程映射到整体架构模式的子集），参考架构都旨在通过抽象示例来说明架构模式的预期用途。

企业架构师必须关注其参考架构在多大程度上满足各个项目的需求。参考架构是否与项目发现的工作流程相匹配？它们实际上是否被应用？是否有尚未定义参考架构的常见工作流程？关注参考架构的使用情况是确保架构愿景得到适当实现并为企业创造价值的一种方式。

### 指导项目团队朝着企业架构演进

无论围绕架构愿景和参考架构的文档质量如何，总会存在需要进行一定解释才能将愿景应用于手头问题的情况。企业架构师必须准备好在这种情况下为项目提供领导。另一种选择是事后审查项目级设计，这会导致返工和项目延误。最坏的情况下，架构准则将被搁置，因为无法容忍返工和延误的程度。在架构方面，主动领导是不可替代的！

### 直接参与需要复杂设计的项目

这在某种程度上是前一点的延伸。当您遇到现有参考架构未涵盖的复杂设计情况时，企业架构愿景如何应用于该情况可能远非显而易见。在这种情况下，资深架构师（即企业架构师）应介入并评估情况。毕竟，这是他们的愿景，他们处于最佳位置来确定当前情况应如何处理。

这种情况会产生两种结果之一（或者两者的结合）：一种是描述解决方案的架构（以及可能的参考架构），其方式与当前企业架构愿景一致；另一种是修改后的企业架构愿景，现在涵盖了当前项目提出的情况。无论哪种情况，重要的是，愿景制定者（即企业架构师）应是决定采取哪条路线的人。

### 培训和指导项目架构师

优秀的架构师不是长在树上的：他们必须经过培训和培养才能胜任该角色。这一点在项目级别尤其适用。在这里，你会发现来自技术方面的个人，他们对更高级别的设计（即架构）感兴趣，但可能不具备平衡的全面架构方法所需的业务流程熟悉度。同样，你会发现了解业务流程设计的业务分析师，但他们可能不具备所需的技术方面熟悉度。两者都是项目架构师的良好候选人。

无论是从业务方面还是技术方面入手，项目架构师都需要了解如何处理架构的完整范围：工作流程、架构模式以及流程与模式的映射。必须为他们提供工具并向其介绍方法论。最重要的是，他们需要一位导师——在特定情况下不清楚该做什么时可以联系的人。这种培训和指导是企业架构师角色的重要方面。





## 愿景的重要性

传达愿景的重要性不容低估。请考虑以下思想实验。你正在为团队及其家属策划一次野餐。为了避免让任何人负担过重，你决定分配职责，让一个人负责选择饮料，另一个人负责选择食物，第三个人负责确定野餐地点。根据这些分配，这三个人做出了图 5-6 所示的不兼容选择。

此次练习中缺少的是对最终结果的共同愿景——在此例中，即野餐。现在想象一下，如果先展示图 5-7 中的图像，结果会有所不同。这里你可以看到预期活动的愿景，包括食物类型、饮料类型和环境。

- 人员 A：选择饮料
  - 选择上等葡萄酒
- 人员 B：选择食物
  - 决定烧烤
- 人员 C：选择地点
  - 选择山上徒步路线上的一个地点
- 这些选择不兼容！

图 5-6：没有愿景的野餐规划

![](img/a5bd06048ef97205a9f6cf516fba3841_77_0.png)

图 5-7：野餐愿景

架构既关乎愿景，也关乎良好设计。项目架构师定义项目的愿景，企业架构师定义整个企业的愿景。仅仅让这些架构师将愿景留在脑海中是不够的。必须有效地共享这些愿景，否则流程中的其他参与者将无法自信地做出决策，确信自己正在积极贡献于愿景的实现。

## 摘要

架构师的工作是高层设计（即架构），无论是针对单个项目的努力还是整个企业。这些设计描述了企业执行其功能（业务流程）的方式、支持这些业务流程的系统的结构和组织（架构模式），以及业务流程到架构模式的映射。

几乎从定义上讲，架构师的工作跨越多个系统和组织。因此，架构师实际上在确定为实现项目目标而对这些系统和组织所需的变更。有效完成这项工作需要清晰理解项目章程：项目结果的量化预期、项目的成本和进度约束，以及无法正常执行的业务流程的业务影响。架构师可以通过为项目组件定义高效的组装顺序，然后监督实际的集成测试步骤，显著减少集成时间。

架构师的工作最好通过领导设计工作来完成，而不是批评他人的设计。对真实项目数据的分析表明，这种领导力可以将复杂项目的持续时间缩短多达 25%——这是一个商业和 IT 都不应忽视的数字。

企业架构并非一次性构建完成。相反，它们是通过一系列项目逐步实现的。这催生了两个协调的架构角色：项目架构师和企业架构师。项目架构师的角色是合理化当前项目范围内的业务流程和系统变更。企业架构师的角色是定义整体架构愿景，然后协调各个项目的工作以贡献于实现该愿景。

参考架构在项目架构师和企业架构师之间的对话中起着关键作用。它们为企业架构师提供了一种高效且有效的机制，以记录在预期架构中应如何执行特定的工作模式。当项目架构师识别出这些工作模式时，他们会应用适当的参考架构。这节省了时间，并确保项目工作以与企业架构愿景一致的方式进行。

广泛共享架构愿景（无论在项目层面还是企业层面）至关重要。这使业务利益相关者能够验证所提议架构的适当性。它还帮助技术利益相关者了解其组件需求的来源，以及这些组件预期如何参与更大的设计。

## SCA 概念和表示法

服务组件架构（SCA）为基于面向服务架构（SOA）构建应用程序和系统提供了一种编程模型。它既提供了服务组合的模型，也提供了服务组件创建的模型，包括在 SCA 组合中复用现有应用程序功能。SCA 规范可在 OSOA 网站上找到¹，Marino 和 Rowley 的《理解 SCA（服务组件架构）》² 提供了出色的概述。

- 1. www.oaso.org/display/Main/Service+Component+Architecture+Home
- 2. Jim Marino 和 Michael Rowley，《理解 SCA（服务组件架构）》，波士顿：Addison-Wesley（2010年）。

TIBCO ActiveMatrix™ 产品套件在很大程度上基于 SCA 概念，并将 SCA 的图形表示法作为其设计接口之一。因此，要有效地使用 TIBCO 产品，基本了解 SCA 概念和表示法至关重要。本章的目的是提供概述。但是，本章在这方面并非旨在全面。

尽管名为服务组件架构，但它并不定义我们一直在讨论的完整架构。它只提供了基于面向服务架构原则定义架构模式的机制。因此，在讨论架构和参考架构时，将使用多种统一建模语言（UML）表示法来提供更全面的视图。

在本章中，我们将探讨四个主要的 SCA 概念：组件、服务、引用和组合。我们将看到这些元素如何连接在一起形成更大的设计组件，并最终形成完整的解决方案。

## 服务设计示例

为了说明 SCA 概念和表示法的使用，我们将使用图 6-1 所示的简单架构模式。该模式显示了一个用于管理账户余额的服务，该服务在内部使用第二个数据管理服务来实际存储和检索值。账户余额管理旨在支持简单的网上银行。

仔细观察该模式，它涉及三个组件和两个服务接口。组件是 ConsumerAccountApplication、AccountBalanceManager 和 DataManager。服务是 BalanceManagementService 和 DataManagementService。以下讨论的重点将是 AccountBalanceManager 组件，它实现了 BalanceManagementService 的功能。AccountBalanceManager 反过来通过 DataManagementService 的设施使用 DataManager 的功能。

![](img/a5bd06048ef97205a9f6cf516fba3841_81_0.png)

图 6-1：账户管理示例

## 组件和组合

SCA 中功能实现的基本单元是组件。图 6-2 显示 AccountBalanceManager 作为 SCA 组件实现。该组件包含在 SCA 组合中，组合是 SCA 中的基本组装（和部署）单元。请注意，虽然此示例在技术上是正确的，但从实际角度来看并不特别有用，因为它没有用于访问 AccountBalanceManager 功能的接口。

SCA 的一个关键方面是它允许从各种类型的组件组装设计。符合这一理念，TIBCO 支持多种实现类型，包括：

- TIBCO ActiveMatrix BusinessWorks™
- TIBCO ActiveMatrix™ 服务总线中的 Mediation 实现类型

![](img/a5bd06048ef97205a9f6cf516fba3841_82_0.png)

图 6-2：组件和组合





- Java
- C++
- Spring
- WebApp
- 一个 SCA 复合

除这些可能性之外，TIBCO Business Studio™ 允许在不指定实现类型的情况下创建组件，以便在设计的形成阶段保持灵活性。设计师因此可以勾勒初始设计结构，并推迟关于将用于实现功能的实际技术的决定。

### 服务

为了使 AccountBalanceManager 组件的功能可访问，我们需要向组件添加一个服务（图 6-3）。在 ActiveMatrix Service Bus 中，服务是在 WSDL 文件中定义的接口（portType）。将服务图标放在组件边界上可将服务与组件关联。

![](img/a5bd06048ef97205a9f6cf516fba3841_83_0.png)

图 6-3: 带服务的组件

![](img/a5bd06048ef97205a9f6cf516fba3841_84_0.png)

图 6-4: 带提升服务的复合

复合服务被称为提升服务，这意味着它在复合之外可见，与仅在复合内可见的组件服务相对。请注意，要在 ActiveMatrix 中将复合服务连接到组件服务，两个服务都必须关联到同一个 WSDL portType。

当带有提升服务的复合在 ActiveMatrix Service Bus 中部署时，该服务将绑定到一个端点。这使其可作为 Web 服务使用，从而可供 ConsumerAccountApplication 或任何其他外部服务消费者访问。

### 引用

在我们的示例中，AccountBalanceManager 通过 DataManagementService 使用 DataManager 提供的某些功能。在 SCA 中，当组件引用服务时，您需要添加一个指示引用的图标到组件（图 6-5）。在 ActiveMatrix Service Bus 中，此引用与定义服务接口的 WSDL portType 关联。

该图标指示正在进行引用，但不指示服务本身的位置。在 ActiveMatrix Service Bus 中，组件引用如果未连接到任何内容则是错误的——因此图中有错误指示。解决引用的一种方法是像图 6-6 那样提升引用。通过此方法，当复合被部署或合并到更大的复合中时，提升的引用会被连接。

![](img/a5bd06048ef97205a9f6cf516fba3841_85_0.png)

图 6-5: 带引用的组件

![](img/a5bd06048ef97205a9f6cf516fba3841_85_1.png)

图 6-6: 提升的引用

### 组件类型

与组件关联的服务和引用，连同组件的参数，定义组件类型。组件类型从外部角度完全定义组件，包括其他组件与其交互的方式（服务和引用）以及对其进行配置的方式（参数）。任何符合此类型规范的实现都是可接受的实现。

### 实现类型

实现类型定义用于实现组件的技术类型。SCA 允许您从多种实现类型中进行选择。TIBCO ActiveMatrix Service Grid 和 Service Bus 中支持的实现类型在第 9 章中有所描述。请注意不要混淆组件类型与实现类型——它们是两个不同的概念！

### 复杂复合

使用提升引用的替代方案是将被引用的服务和提供该服务的组件放在与引用相同的复合中，并将两者连接在一起（图 6-7）。

复合也可以作为其他复合中的组件使用。图 6-8 将完整示例显示为由两个其他复合组成的单个复合：一个包含 ConsumerAccountApplication，另一个包含 BalanceManager 和 DataManager。

![](img/a5bd06048ef97205a9f6cf516fba3841_86_0.png)

图 6-7: 包含被引用服务的复合

![](img/a5bd06048ef97205a9f6cf516fba3841_87_0.png)

图 6-8: 复合的复合

### 摘要

服务-组件架构标准建立了用于描述架构模式的图形表示法等内容。作为 TIBCO ActiveMatrix Service Bus 一部分提供的 TIBCO Business Studio 使用此图形表示法作为其设计界面之一。

SCA 以组件、服务、引用和复合来定义设计。组件构成设计的功能元素，可以是不同类型。服务是组件公开的接口，组件通过引用访问外部服务。每个服务和引用都由定义服务接口的 WSDL portType 来描述。组件的服务和引用连同其参数定义其组件类型。组件的实现类型指示用于实现组件所选的技术类型。

SCA 将组件、服务和引用组装成复合。在复合内，服务和引用可以相互连接。服务和引用也可以提升到复合，从而使其可从复合外部访问。复合本身也可以在形成其他复合时用作组件。

# 第二部分

## TIBCO 产品架构

## TIBCO 产品套件

TIBCO 产品套件非常广泛且全面（图 7-1）。因此，在任何实际大小的书籍中都不可能涵盖整个产品套件。那么，在 TIBCO 和架构方面，您从哪里开始呢？

回答这个问题始于认识到，大多数使用 TIBCO 产品构建的解决方案都是分布式系统。这些系统涉及多种不同类型的组件，其中只有部分是 TIBCO 产品。

就其本质而言，分布式系统要求组件相互交互——连接、交互和协调。交互和协调为 TIBCO 架构基础提供了概念焦点。它们决定了本书将讨论的产品和设计模式。

交互需要通信，当今最常用的两种通信机制是超文本传输协议（HTTP）和 Java 消息服务（JMS）。使用 HTTP 的组件直接通过网络相互通信，该协议在其他地方有详细文档。另一方面，使用 JMS 进行通信的组件需要消息服务器。本书讨论了 TIBCO 企业消息服务（EMS），它提供 JMS 功能以及更多内容。

![](img/a5bd06048ef97205a9f6cf516fba3841_91_0.png)

图 7-1: TIBCO 产品套件概览

面向服务架构（SOA）是许多现代设计所遵循的一种架构风格。现代基于 TIBCO 的 SOA 设计的核心是 TIBCO ActiveMatrix® Service Bus、TIBCO ActiveMatrix® Service Grid 和 TIBCO ActiveMatrix® BusinessWorks™。补充这些产品的是一系列 TIBCO ActiveMatrix 适配器，用于促进与非 TIBCO 组件的交互。这些产品是本书的主要关注点，并将进行详细讨论。

超出基本交互之外，解决方案往往向不同方向发展：复合应用程序和服务、业务流程管理以及业务优化。这些领域中的每一个都将是专门后续图书的主题，针对该特定领域：

- *使用 TIBCO 构建复合应用程序和服务的架构
- *使用 TIBCO 构建 BPM 解决方案的架构
- *使用 TIBCO 构建复杂事件处理解决方案的架构





这些领域中的每一个都有一个核心产品，该产品是该领域中构建的大多数解决方案的核心。复合应用程序和服务在很大程度上基于 TIBCO ActiveMatrix Service Bus 和 Service Grid 构建。在业务流程管理 (BPM) 中，解决方案通常基于 TIBCO ActiveMatrix® BPM 产品构建。在复杂事件处理中，解决方案通常基于 TIBCO BusinessEvents™ 构建。为了完整起见，本书还简要介绍了后两种产品。有关所有 TIBCO 产品的信息可以在 www.tibco.com 和 www.TIBCOCommunity.com 上找到。

## TIBCO Enterprise Message Service™

TIBCO Enterprise Message Service™ (EMS) 产品在基于 TIBCO 的设计中扮演两个重要角色。一个是作为应用程序级消息传输，另一个是作为底层 TIBCO ActiveMatrix Service Bus 的内部应用程序级通信基础设施。因此，架构师有必要对该产品有一定的了解。

与 EMS 相关的大部分所需了解可以通过提供的产品文档获得。此处提供的信息仅旨在提供产品概览。如需更多信息，读者应查阅随产品提供的技术文档。

### Enterprise Message Service™ 产品结构

Enterprise Message Service 产品包含多个组件（图 8-1）。其核心组件是 EMS 服务器，这是一个操作系统可执行文件，用于管理客户端之间的消息分发。该服务器根据配置，可以将传输中的消息存储在文件或数据库中。涉及 EMS 的设计通常采用多个 EMS 服务器以实现容错或负载分发。

![](img/a5bd06048ef97205a9f6cf516fba3841_95_0.png)

Figure 8-1: TIBCO EMS 组件

EMS 服务器使用 C 编程语言实现以提高效率。需要注意的是，EMS 服务器中执行的大部分工作发生在两个线程中，一个处理网络 I/O，另一个与用于消息持久性的文件或数据库进行交互。由于大部分工作在这两个线程中进行，单个 EMS 服务器实例在满载时将消耗略多于两个 CPU 核心。

与 EMS 服务器组件配套的是为 Java、C、C#、.NET 和 COBOL 编程语言提供的 EMS 客户端库。这些库提供与 EMS 服务器交互的功能，并集成到希望发送和接收消息的客户端中。EMS Java 客户端库提供的 API 符合 Java 消息服务 (JMS) 1.1 规范。

就管理而言，有多种可能的方法。服务器本身提供管理 API，可从 Java 和 .NET 客户端库访问。这使得应用程序可以直接管理服务器。事实上，TIBCO ActiveMatrix Service Bus 正是通过这种方式管理其使用的底层 EMS 服务器的。

EMS 还提供一个独立的 EMS 管理工具，提供命令行管理界面。TIBCO Administrator™ 的某些版本还提供 EMS 管理插件。

最后，对于使用大量 EMS 服务器的情况，有 TIBCO Enterprise Message Service™ Central Administration 服务器。这提供了一种集中式机制，方便地管理多个 EMS 服务器实例。

### 消息传递传输

#### 常规消息传递

在常规 JMS 消息传递（图 8-2）中，接收应用程序与 JMS 服务器之间的每次交互都涉及单独的 TCP 协议交互。因此，向有三个订阅者的主题发布消息会导致网络上出现四条消息：发送的原始消息以及每个接收者的额外消息。它还将要求 JMS 服务器发送三条出站消息。

#### 高扇出消息传递

某些解决方案需要将相同的消息传递给许多接收者。该解决方案通常涉及带有许多订阅者的 JMS 主题。这通常被称为高扇出情况。当有大量消息以高扇出方式传递时，流量量可能受可用网络带宽限制。在某些情况下，JMS 服务器传递消息的能力也可能限制消息传递的速率。

| 消息发送者 | JMS 服务器 | 接收者 A | 接收者 B | 接收者 C |
|---|---|---|---|---|
| 发布到主题 | 消息 1 | | | |
| | 传递到接收者 A | 消息 2 | | |
| | | 接收消息 | | |
| | 传递到接收者 B | 消息 3 | 接收消息 | |
| | 传递到接收者 C | 消息 4 | | 接收消息 |

Figure 8-2: 传统 JMS 主题消息传递

#### 组播消息传递

为应对高扇出情况，EMS 提供了一种替代的消息传递方法，利用网络上的组播传输。利用此方法需要采用图 8-3 所示的特定部署模式。在此部署模式中，每个接收者应用程序在同一台机器上运行一个 EMS 组播守护进程。EMS 服务器与组播守护进程之间的通信使用组播，每条消息在网络上只出现一次。守护进程与同一机器上的应用程序之间的通信使用 TCP，但带有本地回环。这些通信不会出现在网络上。还有配置要求，在 EMS 产品手册中有说明。

当组播消息传递正确配置和部署时，消息将如图 8-4 所示传递。这种传递方法提供两种效率：其一是，无论有多少个接收者，EMS 服务器只发送每条消息一次。这减少了 EMS 服务器为每条消息需要完成的工作量。其二是，无论有多少个接收者，每条消息在网络上只出现一次。这减少了所需的网络带宽。

![](img/a5bd06048ef97205a9f6cf516fba3841_98_0.png)

Figure 8-3: 使用组播消息传递的架构模式

使用此传递模式时需要考虑一个重要限制。在传统 JMS 消息传递中，每个客户端都会明确确认每条消息的接收。因此，JMS 服务器知道消息是否成功传递，并且在传递失败的情况下，将在下次与接收应用程序建立连接时尝试重新传递消息。使用组播传递时，此确认被关闭。因此，网络问题可能导致消息丢失。

组播的另一个考虑因素是，网络本身必须支持组播。此外，如果接收应用程序和 EMS 服务器位于不同子网，则必须配置这些子网之间的组播路由。因此，与常规消息传递相比，设置组播路由在管理上更加复杂。

![](img/a5bd06048ef97205a9f6cf516fba3841_99_0.png)

Figure 8-4: 使用组播的主题消息传递

### Enterprise Message Service 功能亮点

有许多架构上值得关注的 EMS 功能。这些功能在产品手册中有详细说明，但我们在此为方便起见将其突出显示。它们包括：

- 多种消息存储选项，包括文件和数据库
- 支持 JACI 用于授权
- 支持 JAAS 用于自定义身份验证和授权
- 消息压缩
- 与 TIBCO Rendezvous® 和 TIBCO SmartSockets® 的双向连接

## TIBCO ActiveMatrix®

### TIBCO ActiveMatrix 产品套件

TIBCO ActiveMatrix® (AMX) 产品套件是一组相关产品（图 9-1）。本章概述了这些产品及其架构。

该套件的基石是 TIBCO ActiveMatrix® Service Bus，它为基于服务组件架构 (SCA) 概念构建解决方案提供了基础基础设施。TIBCO ActiveMatrix® Service Grid 在此基础上构建，添加了可用于实现组件的多种实现类型。TIBCO ActiveMatrix® BPM 增加了对业务流程管理的支持，构建在同一框架之上。

TIBCO ActiveMatrix BusinessWorks™ 是一个具有图形编程界面的集成和服务引擎，可以独立部署，也可以部署在 ActiveMatrix Service Bus 中。TIBCO ActiveMatrix 适配器为多种外部系统提供轻量级接口。所有适配器都可以独立部署，有些可以部署在 ActiveMatrix Service Bus 中。

TIBCO ActiveMatrix® Lifecycle Governance Framework 为企业提供生命周期管理、存储库和注册表功能。由于其运行与 ActiveMatrix 产品套件的其余部分相对独立，且其手册提供了良好的使用概述，因此本书不再进一步讨论此产品。





![](img/a5bd06048ef97205a9f6cf516fba3841_101_0.png)

图 9-1: ActiveMatrix 产品套件

## 基本 TIBCO ActiveMatrix 架构模式

ActiveMatrix 部署的基本架构模式如图 9-2 所示。在 ActiveMatrix 中部署的组件在节点中运行，其架构将稍后进行介绍。ActiveMatrix 组件通过外部接口与外部组件交互，并且在部署到不同节点时，通过私有 TIBCO 企业消息服务 (EMS) 实例相互交互。

ActiveMatrix 节点的内部结构如图 9-3 所示。组件实现应用程序功能，而绑定为这些组件提供服务和引用接口。组件与绑定之间的交互通过 ActiveMatrix 虚拟化基础架构进行，该基础架构支持节点内部及节点之间的通信。绑定反过来依赖于 ActiveMatrix 共享资源（例如 HTTP 客户端和服务器）来实现外部通信接口。

![](img/a5bd06048ef97205a9f6cf516fba3841_101_1.png)

图 9-2: 简化的 ActiveMatrix 架构模式

![](img/a5bd06048ef97205a9f6cf516fba3841_102_0.png)

## 实现类型

组件是 ActiveMatrix 中功能的基本单元。ActiveMatrix 为实现组件提供了多种技术选项（实现类型）。图 9-4 概述了本书出版时可用的实现类型。

最简单的实现类型之一是 Mediation。它旨在作为服务提供者和服务消费者之间的中介。为此，它提供简单高效的内容转换、增强和路由功能，并具有无需编码的简单图形设计界面。Mediation 实现类型作为 TIBCO ActiveMatrix Service Bus 的一部分提供，其用法在第 14 章中有所描述。

Java 和 C++ 实现类型提供了使用各自编程语言实现功能的能力。Spring 实现类型允许使用 Spring 框架定义功能。WebApp 实现类型允许实现具有自身 HTTP 接口的 Web 应用程序。这四种实现类型作为 TIBCO ActiveMatrix Service Grid 产品的一部分提供。

TIBCO ActiveMatrix BusinessWorks 提供了使用图形设计界面而非编码来实现复合应用程序和服务的功能。其实现可以部署在独立引擎中，也可以部署在 ActiveMatrix 节点中的 TIBCO BusinessWorks™ Service Engine (BWSE) 实现类型中。BWSE 实现类型作为 TIBCO ActiveMatrix BusinessWorks 产品的一部分提供。

![](img/a5bd06048ef97205a9f6cf516fba3841_103_0.png)

图 9-4: ActiveMatrix 实现类型

TIBCO 适配器提供了与外部系统交互的轻量级机制，可以通过图形设计界面轻松配置。与 BusinessWorks 类似，适配器设计可以作为独立适配器引擎部署，其中许多还可以部署在 ActiveMatrix 节点中的适配器实现类型内。对于可在 ActiveMatrix 中部署的 TIBCO 适配器，所需的实现类型已随适配器产品一起提供。适配器的用法在第 15 章中有所描述。

最后一种实现类型是 ActiveMatrix 复合体。复合体是一种 SCA 构造，与任何其他组件一样具有服务和引用（参见第 6 章）。然而，其内部结构由一种或多种类型的组件组成，这些组件相互连接。任何 ActiveMatrix 复合体都可以作为另一个复合体中的组件使用。

## 绑定类型

绑定将传输和协议与组件服务和引用相关联。ActiveMatrix Service Bus 提供多种绑定类型（图 9-5）。SOAP 协议支持三种不同传输的绑定类型：HTTP、JMS 和内置的 ActiveMatrix 虚拟化基础架构。请注意，虚拟化绑定仅提供 ActiveMatrix 节点内部组件之间的传输。

JMS 绑定类型支持通过 JMS 传输发送和接收 XML 数据结构。EJB 绑定类型支持与其他环境中部署的企业 JavaBean (EJB) 进行交互。适配器绑定类型支持与 TIBCO 适配器通信。所有绑定类型均随 TIBCO ActiveMatrix Service Bus 产品一起提供。

![](img/a5bd06048ef97205a9f6cf516fba3841_104_0.png)

图 9-5: ActiveMatrix 绑定类型

## ActiveMatrix 节点

部署 ActiveMatrix 复合体组件的容器是节点。ActiveMatrix 提供的默认节点是基于 Java 虚拟机 (JVM) 构建的独立可执行文件。但是，节点的架构设计使得它本身可以部署在其他环境中，例如应用程序服务器。有关节点部署选项的最新列表，请参阅当前产品文档。

节点可以包含组件、绑定和资源。当组件部署到节点时，它作为安装到节点中的 OSGi 插件进行部署。绑定和资源也是如此。

为了保持节点轻量，插件不会在组件（或绑定或资源）部署到节点之前安装到节点中。此时，ActiveMatrix 管理员会自动安装所需的插件。

不难想象，组件、绑定和资源类型的数量为 ActiveMatrix 节点提供了许多可能的配置。图 9-6 说明了一个部署了大部分可能插件的节点。虽然在生产环境中不太可能在一个节点中部署所有这些元素，但它确实说明了可能性。事实上，如果你正在尝试所有组件、绑定和资源类型，可能会在开发环境中发现这种配置。

每个 ActiveMatrix 节点都包含一个称为策略代理的元素。策略代理是节点内强制执行的所有策略的控制点。策略（将在第 13 章中讨论）管辖节点行为的许多方面，但更常见的包括管辖身份验证、授权和加密的访问控制策略。图中所示的是策略执行点 (PEP)，这些策略可以在其中强制执行。请注意，与组件和绑定类型的所有交互以及与资源的大多数交互都可以通过策略进行管控。

## TIBCO ActiveMatrix Service Bus

ActiveMatrix 产品套件中的基础产品是服务总线（图 9-7）。该产品的主要元素包括

图 9-6: ActiveMatrix 节点示例

![](img/a5bd06048ef97205a9f6cf516fba3841_106_0.png)

![](img/a5bd06048ef97205a9f6cf516fba3841_107_0.png)

图 9-7: ActiveMatrix 服务总线

ActiveMatrix 节点、ActiveMatrix 主机、EMS 服务器和 TIBCO Business Studio™ ActiveMatrix SOA 版。节点是部署组件、绑定和资源的容器。ActiveMatrix 主机安装在部署 ActiveMatrix 的每台机器上，并充当该机器上 ActiveMatrix 的管理代表。在默认配置中，节点和 ActiveMatrix 主机都是独立可执行文件，每个节点都是一个 Java 虚拟机 (JVM)。在即将发布的版本中，两者都可以选择安装在应用程序服务器中。

节点中包含策略代理、所有通信绑定和 Mediation 实现类型。Mediation 的用法在第 14 章中有所描述。

虽然 ActiveMatrix Service Bus 随附安装了 EMS 服务器，但 Service Bus 的许可不包括独立的 EMS 许可。EMS 服务器仅获准用于 ActiveMatrix Service Bus 内部的内部通信。EMS 的任何其他用途（例如将其用于 SOAP over JMS 传输）都需要单独的明确 EMS 许可。

TIBCO ActiveMatrix® 管理员提供 ActiveMatrix 环境的部署和运行时管理。从



从运行时角度来看，管理员实际上是在专用ActiveMatrix节点中运行的ActiveMatrix组件。管理员的用户界面通过Web浏览器直接与管理员交互提供。关联数据库用作部署和配置信息的暂存位置。ActiveMatrix Service Bus包含可用于此目的的HyperSQL数据库，但仅推荐在开发环境中使用。测试和生产环境应使用生产数据库，例如Oracle或Microsoft SQL Server。

TIBCO Business Studio ActiveMatrix SOA Edition为ActiveMatrix提供开发环境。Business Studio基于Eclipse，并使用服务组件架构（SCA）图形表示法来指定ActiveMatrix设计。

## TIBCO ActiveMatrix Service Grid

TIBCO ActiveMatrix Service Grid产品构建于ActiveMatrix Service Bus之上，并包含Service Bus的所有元素（图9-8）。Service Grid仅添加了四种实现类型：Java、C++、WebApp和Spring。Java实现类型使得可以创建在ActiveMatrix节点（即Java运行时环境）中执行的组件的Java实现。C++实现类型使得用C++编写的组件可以从基于Java的ActiveMatrix节点中访问。C++代码本身在单独的进程中运行。Spring实现类型允许带有Spring扩展的Java代码在ActiveMatrix节点中运行。WebApp实现类型允许由JavaServer Pages（JSP）和Java servlet组成的Web应用程序在ActiveMatrix节点中运行。WebApp实现类型公开HTTP（或HTTPS）接口，供浏览器交互。有关这些实现类型的更多详细信息，请参阅产品手册。

- 有关Spring的概述，请参阅Craig Walls，Spring in Action，Second Edition，Greenwich, CT: Manning Publications（2008）。

![](img/a5bd06048ef97205a9f6cf516fba3841_109_0.png)

图9-8：TIBCO ActiveMatrix Service Grid

## ActiveMatrix 环境和管理

### 运行时环境的视角

在部署方面，组织和管理元素通常有两种常见的思考方式：逻辑方式和物理方式。逻辑方法将以某种方式相关的元素分组。这种分组通常包括已部署的元素（来自项目）以及当前正在部署的元素。

物理方法按元素运行的特定物理环境对元素进行分组。传统上，环境一直是物理机，但技术演进已将虚拟机和潜在的单个应用服务器实例作为替代方案加入。

IT部门需要这两种分组方式。逻辑分组允许你从功能角度管理事物，而物理分组帮助你管理物理环境。出于此原因，TIBCO ActiveMatrix同时支持这两种方法。

### 逻辑环境

ActiveMatrix解决方案部署到节点中。在典型的解决方案生命周期中，相同的设计可能部署到多个不同的环境：开发、测试、生产等等。为支持这一点，ActiveMatrix提供了环境的概念，它只是节点的逻辑分组（图9-9）。每个节点恰好属于一个ActiveMatrix环境。在大多数情况下，当你在ActiveMatrix文档中看到“environment”术语时，讨论的就是这种逻辑分组。

### 物理环境

当然，AMX节点也需要位于某个物理环境中。图9-10显示了ActiveMatrix中物理环境的组织方式。物理环境包含一个或多个ActiveMatrix主机，每个主机都有若干个与其关联的节点。主机是一个管理实体，用于管理其关联的节点以及该物理环境中的所有相关文件。在TIBCO文档中，“instance”术语指物理环境。

在基础产品配置中，物理环境只是一个操作系统实例，主机和节点是在操作系统下运行的独立可执行文件。独立节点是单独的Java运行时环境（JRE）。然而，

![](img/a5bd06048ef97205a9f6cf516fba3841_110_0.png)

图9-9：ActiveMatrix逻辑环境结构

![](img/a5bd06048ef97205a9f6cf516fba3841_111_0.png)

图9-10：ActiveMatrix执行环境组织

产品的架构设计使得未来版本可能能够支持诸如应用服务器实例之类的物理环境。在这样的环境中，主机及其关联节点将是应用服务器内的逻辑实体，而不是独立可执行文件。从术语角度来看，在ActiveMatrix产品文档中，物理环境通常被称为实例。

每个节点恰好属于一个逻辑环境和一个物理环境。单个ActiveMatrix逻辑环境可以在多个物理环境中拥有节点。多台机器上的节点可以是单个逻辑环境的一部分。相反，属于多个逻辑环境的节点可以存在于同一物理环境中。如果你为开发和测试设有独立的逻辑环境，则可以在同一台机器上同时拥有开发节点和测试节点。

### 管理组织

管理任务由TIBCO ActiveMatrix Administrator管理（图9-11）。管理员本身是一个ActiveMatrix

图9-11：ActiveMatrix管理

**ActiveMatrix 环境（逻辑）**
- environments: 环境名称

**ActiveMatrix 节点**

**ActiveMatrix 主机**
- 系统主机
- 其他主机

**物理环境（实例）**

**ActiveMatrix 复合 ActiveMatrix 管理员**

**EMS 服务器**

**凭据服务器密钥库**

**数据库**
- *有效载荷服务数据库*
- *监控数据库*
- *身份验证域数据库*
- *日志服务数据库*
- *管理员数据库*

在其自身逻辑环境中运行的复合。这个逻辑环境称为系统环境，包含一个名为系统节点的单个节点，管理员部署在该节点上。该节点在物理环境中运行，该环境中的主机称为系统主机。请注意，这个物理环境，特别是在开发中，还可能包含属于其他逻辑环境的其他节点。

每个主机关联一个管理员。物理环境中的所有管理活动均由与管理员关联的主机执行。这包括属于该主机的节点的创建、配置、删除、启动和停止（稍后将详细介绍）。

管理员使用多个支持组件：凭据服务器密钥库、一个或多个数据库，以及一台或两台EMS服务器。如图所示，数据库可以扮演五种不同的角色。扮演每个角色的实际数据库是单独指定的，因此可以使用一到五个数据库。同样，EMS服务器扮演两种不同的角色，这些角色可以由单个共用服务器或独立的EMS服务器扮演。

### ActiveMatrix文件系统文件夹结构

你有时可能需要知道ActiveMatrix在文件系统中存储信息的位置。本节提供快速概述。

ActiveMatrix创建了两种文件夹结构。一种是在安装产品时创建的*安装文件夹*。安装过程中创建的所有文件都放置在此文件夹中。无论ActiveMatrix最终将在多少台机器上运行，你通常只需要一个安装文件夹。在Windows上，默认位置是`C:\Program Files\tibco`。

另一个文件夹是*配置文件夹*。其位置在安装过程结束时运行TIBCO配置工具（TCT）时指定。此工具用于创建ActiveMatrix主机及其管理员的系统节点。该工具可以将这些组件放置在任何物理环境中，配置过程中创建的所有文件都放置在该物理环境中的此文件夹中。配置文件夹的默认位置在`C:\Program Data\amx-3`下。

图9-12显示了配置文件夹的子结构。`amx-3/data/admin`下的区域分为三个部分。该



![](img/a5bd06048ef97205a9f6cf516fba3841_114_0.png)

图 9-12: 配置文件夹结构

首先，amxadmin 包含管理员实际管理的所有信息。第二，tct 包含由 TIBCO 配置工具创建的所有日志文件。如果在配置过程中遇到任何问题，这是首先要查看的位置。第三，tibcohost 包含由 TIBCO 主机管理的所有信息。在其中，您会找到每个已定义的 TIBCO 主机的子文件夹。

在特定 TIBCO 主机的文件夹中，您会找到三个子文件夹：主机文件夹包含启动主机的可执行文件、主机的配置以及主机所管理节点所需的所有插件。节点文件夹包含主机管理的每个节点的子文件夹。最后，工具文件夹包含机器模型，该模型定义了主机和所有节点的配置。

## ActiveMatrix 解决方案生命周期

AMX 管理活动的架构模式如图 9-13 所示。解决方案设计在 Business Studio 中创建，并通过文件系统与管理员交换。管理员通过发送 JMX™ 命令指导主机采取行动，如果命令需要访问文件，则该文件通过 HTTP 检索。因此，管理员与主机之间的交互与文件系统无关。

![](img/a5bd06048ef97205a9f6cf516fba3841_115_0.png)

图 9-13: ActiveMatrix 管理架构模式

主机可以通过多种方式采取行动。它可以通过 JMX 命令与节点交互，通过其接口（例如，命令行）与执行环境交互，并与本地文件系统中的配置文件交互。状态更新通过 EMS 监控和通知服务器发送给管理员。节点可以从执行环境文件系统读取配置文件，并通过 EMS 监控和通知服务器向管理员发送状态更新。

执行环境中的一个重要元素是机器模型（图 9-14）。每个环境中每个主机都有一个机器模型。机器模型是一个文件，包含主机所管理环境中所有节点的配置定义。当节点启动或受主机命令时，它会读取机器模型以获取其配置。此配置的大部分是构成节点的 OSGi 插件（和特性）列表。读取配置后，节点会加载所需的插件和特性。

图 9-15 展示了从设计到部署的 ActiveMatrix 解决方案生命周期。ActiveMatrix 解决方案在 Business Studio 中创建，并以分布式应用存档（DAA）的形式导出，该存档包含应用程序模板并存储在文件系统中。应用程序模板包含一个根复合体和一组相关配置文件，包括嵌套复合体、WSDL 文件、替换变量文件和资源模板。

在管理员中，为解决方案选择目标逻辑环境（如有必要，可创建），并导入 DAA。从

![](img/a5bd06048ef97205a9f6cf516fba3841_116_0.png)

![](img/a5bd06048ef97205a9f6cf516fba3841_117_0.png)

图 9-15: ActiveMatrix 解决方案生命周期过程

基于此，应用程序将被创建并命名。

此应用程序是带有其替换变量的根复合体的命名副本。此副本过程的原因在于，它允许同一设计（DAA）的多个实例独立命名、配置、部署和管理。

导入的 DAA 还可能包含应用程序所需资源的模板（例如 HTTP 服务器和客户端、JMS 客户端等）。如果需要，这些模板可以导入到管理员中。请注意，在许多情况下，您在管理员中已经拥有相同的模板。在这种情况下，无需导入资源模板。

使用资源模板，将在解决方案片段将要部署到的节点上创建所需资源。管理员通过指导相关主机将 OSGi 插件和特性放置在执行环境中、更新节点的机器模型，以及指导节点加载所需插件（在某些情况下，停止并启动节点）来完成此操作。

一旦资源实例就位，应用程序可以通过以下管理员操作序列进行部署：

- 1. 管理员检查应用程序，以确定是否需要任何支持的 OSGi 插件（例如特定实现类型的支持）。
- 2. 它确定解决方案的哪些片段将作为 OSGi 插件部署在节点上。
- 3. 它指导主机放置所需的 OSGi 插件并更新机器模型。
- 4. 它告诉主机命令受影响的节点重新读取机器模型并加载所需插件。
- 5. 它指导主机启动组件。

部署的一部分可能包括提供 SOAP 端点的服务。由于在服务实际部署之前可能不知道端点的详细信息，因此部署后可能需要生成包含端点定义的 WSDL。

## 在 ActiveMatrix 节点上部署 SCA 设计

ActiveMatrix Business Studio 设计环境使用 SCA 符号来指定 ActiveMatrix 设计。然而，这些设计在 ActiveMatrix 环境中有多种部署方式。本节通过示例探讨各种部署选项。

### 服务和组件部署

服务（接口）和组件（实现）在 ActiveMatrix 中可以独立部署。图 9-16 显示了一个由单个服务及其实现组成的简单设计。在此示例中，

![](img/a5bd06048ef97205a9f6cf516fba3841_119_0.png)

图 9-16: 单节点服务和组件部署

两者都部署在单个 ActiveMatrix 节点上。默认情况下，它们之间的通信完全在节点内部进行。

此设计的备选部署方式如图 9-17 所示。在此，服务和组件部署在不同的节点上。它们之间的通信通过 ActiveMatrix EMS 服务器进行。对该服务器的管理（即服务与相应组件之间的通信设置）是完全自动化的。即使服务或组件被移动到不同的节点，也不需要用户操作。

### 服务、组件和引用部署

与服务和组件一样，引用也可以显式部署。图 9-18 显示了一个由单个服务、实现该服务的组件以及组件发出的引用组成的简单设计。在此示例中，所有三个元素都部署在单个 ActiveMatrix 节点上。

![](img/a5bd06048ef97205a9f6cf516fba3841_120_0.png)

图 9-17: 双节点服务和组件部署

![](img/a5bd06048ef97205a9f6cf516fba3841_120_1.png)

图 9-18: 单节点服务、组件和引用部署

![](img/a5bd06048ef97205a9f6cf516fba3841_121_0.png)

同样，此设计也可以部署到三个不同的节点（图 9-19）。再次，部署在不同节点上的元素之间的通信通过 EMS 服务器进行。EMS 服务器由管理员作为部署的一部分自动配置。

### 复杂复合体

之前示例中的设计相对简单。图 9-20 显示了一个更复杂的设计，用于跨多个系统呈现全面的客户视图。该服务由单个组件实现，该组件引用四个不同的后端系统来组装视图。

此设计的最简单部署方式是图 9-21 所示的方式。在此，组件连同服务和所有引用都部署在单个节点上。这通常是开发过程中的部署方式。





![](img/a5bd06048ef97205a9f6cf516fba3841_122_0.png)

图 9-20: 客户 360 示例设计

图 9-22 显示了在四个不同节点上部署的相同设计。这里部署了两个客户 360 组件实例，共享客户 360 服务请求的处理。两个组件共享对外部系统的相同引用。

![](img/a5bd06048ef97205a9f6cf516fba3841_122_1.png)

图 9-21: 单节点客户 360 部署

![](img/a5bd06048ef97205a9f6cf516fba3841_123_0.png)

图 9-22: 四节点客户 360 部署

## TIBCO ActiveMatrix BPM

TIBCO ActiveMatrix BPM 产品构建在 ActiveMatrix 服务总线之上，为构建和实现 BPM 解决方案提供全面支持。构建这些解决方案的内容远超本书所能涵盖的范围，这将是即将出版的 *使用 TIBCO® 构建 BPM 解决方案* 的主题。在此，我们将仅对产品进行简要概述，并勾勒 BPM 解决方案在 ActiveMatrix 环境中的样子。

### BPM 功能组织

ActiveMatrix BPM 的功能组织如图 9-23 所示。流程管理器监督业务流程的执行，包括确定活动排序和执行条件的逻辑。工作管理器监督单个工作任务的执行，包括确定谁有资格处理每个任务。工作管理器可为此目的使用 LDAP 中的信息。流程管理器和工作管理器均提供 Web 服务接口以访问其功能。

![](img/a5bd06048ef97205a9f6cf516fba3841_124_0.png)

图 9-23: ActiveMatrix BPM 功能组织

提供了两种基于浏览器的界面。WorkSpace 客户端是一种基于 TIBCO® General Interface 技术的 BPM 应用程序。它提供了一个全面的、用户可配置的基于浏览器的环境，用于启动业务流程以及查看、打开、处理和完成流程任务。OpenSpace 客户端在功能上类似，但基于 Google Web Toolkit (GWT)。³ 这两种界面均可扩展。还可以使用流程管理器和工作管理器的 Web 服务接口构建完全自定义的用户界面。

事件收集器收集所有 BPM 活动的信息，包括用户操作、流程状态更改和工作项状态更改。它提供了监控和审计各级别流程执行所需的原始数据，详细程度从单个事件（例如，单个用户操作、单个工作项完成）到汇总流程统计信息（例如，流程的平均完成时间、活动的峰值执行速率）不等。

### BPM 解决方案部署

BPM 解决方案由两个主要复合组件组成：解决方案复合组件和 BPM 复合组件（图 9-24）。BPM 复合组件包含随 ActiveMatrix BPM 产品预定义的组件。它暴露五个公共 Web 服务接口和一个私有客户端服务 HTTP 接口。产品文档中描述的公共接口既可供 BPM 解决方案使用，也可供外部应用程序访问产品功能。专有客户端服务为产品提供的 OpenSpace 和 Workspace 客户端提供功能支持。

与 BPM 复合组件相辅相成的是解决方案复合组件。它包含在 Business Studio 设计环境中定义的所有解决方案特定组件。这些包括流程模型、组织模型以及对用户界面的自定义。

截至撰写本文时，解决方案复合组件和 BPM 复合组件都必须部署到单个特定的 ActiveMatrix 节点上。预计在即将发布的版本中将放宽此限制，不仅允许这两个复合组件部署在单独的节点上，还允许将其子组件分布到多个节点上。有关最新部署选项，请参阅产品文档。除此限制外，ActiveMatrix BPM 解决方案的部署方式与其他 ActiveMatrix 解决方案相同。

### 摘要

TIBCO ActiveMatrix 产品套件包含多种产品，包括 ActiveMatrix 服务总线、ActiveMatrix 服务网格、ActiveMatrix BusinessWorks、ActiveMatrix 适配器、ActiveMatrix 生命周期治理框架和 ActiveMatrix BPM。

ActiveMatrix 服务总线节点为产品套件提供部署环境。它可以容纳组件、服务、引用和资源。当不同节点上的实例需要相互通信时，它们通过后台自动配置的 TIBCO EMS 服务器进行通信。组件可以使用多种技术实现，包括 Mediation、Java、C++、Spring 和 WebApp。服务和引用绑定可以提供

**BPM 复合组件服务密钥:**

| 代码 | 服务 |
|------|---------|
| DE | 目录服务 |
| BRM | 业务资源管理服务 |
| EC | 事件收集器服务 |
| PM | 流程管理器服务 |
| OAC | 日历服务 |
| CS | 客户端服务 HTTP Web 应用程序接口 |

![](img/a5bd06048ef97205a9f6cf516fba3841_126_0.png)

图 9-24: ActiveMatrix BPM 部署

用于通过 HTTP、JMS 或虚拟化传输的 SOAP、通过 JMS 的 XML 以及 EJB 交互。

ActiveMatrix 部署组织为一个或多个逻辑环境，这些环境是一起管理的节点集合。每个 ActiveMatrix 管理员管理一个或多个环境。节点本身部署到执行环境中，目前执行环境是操作系统实例。单个执行环境中可能存在来自多个逻辑环境的节点。执行环境中的所有管理员工作均由单个 TIBCO 主机管理。主机管理该管理员所属的所有节点，无论它们属于哪个逻辑环境。

在 ActiveMatrix 节点上部署设计具有很大的灵活性。组件及其关联的服务和引用可以全部部署在单个节点上，或者也可以各自部署在单独的节点上——而无需更改设计。这为支持容错、高可用性和负载分布提供了最大灵活性。

ActiveMatrix BPM 为构建 BPM 解决方案并在 ActiveMatrix 平台上部署它们提供全面支持。解决方案特定组件和产品标准组件的部署和管理方式与其他 ActiveMatrix 组件相同。

## TIBCO BusinessEvents™

TIBCO BusinessEvents 是一个支持复杂事件处理的产品套件。与 BPM 类似，构建需要复杂事件处理的解决方案的主题超出了本书的范围，将是即将出版的书籍《使用 TIBCO 构建复杂事件处理解决方案》的主题。在此，我们将提供复杂事件处理的概念概述，并描述 TIBCO BusinessEvents 产品的架构。

### 复杂事件处理

事件在信息系统的许多地方发生：发送消息、创建文件、用户发起登录。这些原始事件（或通常称为技术事件）是你可以观察到的事物。其中一些本身就有意义：一条消息可能会告诉你，寄往 XYZ 系统的包裹已发货。

然而，其他事件可能不那么容易解释。解释可能需要一些额外信息——一些上下文。例如，包裹的发货可能标志着图 10-1 中（故意过度简化的）流程中订单的完成。然而，要了解刚刚发货的包裹完成了来自 XYZ 系统的订单号 948756 的履行，你需要更多信息。例如，如果你之前捕获了标记下订单、分配订单号、向仓库生成发货请求以及为发货分配跟踪号的原始事件，你可能能够推断发货标志着订单的完成。理解最终发货事件标志着订单的完成需要理解这些事件中的信息并将它们相关联。这种事件捕获、信息提取和事件相关性构成了复杂事件处理的世界。

![](img/a5bd06048ef97205a9f6cf516fba3841_129_0.png)

图 10-1: 订单生命周期事件序列

复杂事件处理建立在原始事件流之上（图 10-2）。其中一些事件按原样消费：其含义对事件消费者来说足够清晰，消费者知道它们代表什么并可以确定采取什么行动。在其他情况下，必须关联多个事件才能确定其含义。在这种情况下，事件流被馈送到复杂事件处理器。处理器被配置为分析事件流并识别特定序列或模式，这些序列或模式表明某些业务重要事件已发生：订单 948756 现已完成。然后生成一个业务事件并将其传递给事件消费者，由消费者决定采取什么行动。

![](img/a5bd06048ef97205a9f6cf516fba3841_129_1.png)

图 10-2: 基本复杂事件处理





## 信息提取、缓存和持久性

某些情况需要在仅识别业务事件之外进行额外处理。事件中的信息通常需要被提取并保存以供后续使用。在订单示例中，您可能希望捕获并保留表 10-1 中显示的信息。有了这些数据，您现在可以将初始订单与发货指令和发货通知相关联，以确定所有订购的项目是否已发货。

### 状态机建模

为正在执行的过程建立里程碑级模型通常很有用。图 10-3 显示了一个简单的订单生命周期，指示哪些事件标记订单状态（里程碑）之间的转换。状态机模型简化了过去历史记录的记录，并描绘了允许的行动路径。每当事件到来时，状态机会更新以反映当前状态。然后，状态机为解释下一个事件提供了便捷的上下文。

![](img/a5bd06048ef97205a9f6cf516fba3841_131_0.png)

### 图 10-3：订单生命周期的状态模型

BusinessEvents 作为数据建模扩展的一部分提供状态机建模。这包括状态机的 UML 1.2 建模、将状态机与概念关联以表示概念生命周期的能力，以及建模超时（在指定时间段内未执行转换的情况）的能力。

### 事件通道

TIBCO BusinessEvents 提供多个可配置的通道用于发送和接收事件。这些包括：

- JMS：发送和接收 JMS 消息，特别是通过 TIBCO Enterprise Message Service。
- HTTP（包括 SOAP）：发送和接收 HTTP 消息。
- TIBCO Rendezvous®：发送和接收 TIBCO Rendezvous 消息。
- TCP 通道：连接通过其他通道无法访问的数据源。
- 本地：连接驻留在同一 BusinessEvents 引擎中的其他代理。

当然，JMS 和 HTTP 通道也可用于与 TIBCO ActiveMatrix 组件进行交互，从而将其全部功能提供给 BusinessEvents。

### 规则和决策

复杂事件处理器的核心是一个规则引擎。规则的一般形式为 [condition]->[action]。广义上讲，条件允许您检查当前事件、缓存中的任何先前事件、缓存中的信息以及状态机的状态。操作包括从缓存中添加和删除事件；添加、删除和更新缓存中的信息；更新状态机的状态；以及生成事件。

尽管规则的基本结构功能强大，但非程序员通常难以使用。出于此原因，TIBCO BusinessEvents 提供了决策管理器，其备用界面用于设计更易于非技术人员使用的规则。它提供一种电子表格样式的格式，业务人员对此很熟悉，从而更容易编写和维护业务规则。状态机模型是另一种设计界面，它实际上会创建规则结构和概念定义（即状态本身）。

### 查询

当情况变得复杂时，有时很难用规则和状态机来表示一种情况。在这种情况下，查询缓存中的信息以确定是否存在特定条件可能更简单。通常，这些查询在规则处理周期中执行，既可以作为规则评估的一部分，也可以在规则评估之前执行。

### 可视化

复杂事件处理处理大量事件并提取更高级别的信息。有时，这些更高级别的信息用于与其他系统启动交互（例如，通过生成业务事件），但有时是人类需要了解情况。这就是 BusinessEvents Views 扩展的目的。它提供定义用户界面（通常是表格和图表）的功能，这些界面由 BusinessEvents 提供的信息驱动。这些显示通常用于显示实时状态，并为需要采取行动的情况提供可视警报。

## BusinessEvents 解决方案角色

### 复杂事件处理器的基本解决方案角色

复杂事件处理器最基本的解决方案角色是作为业务事件的生成器，这些业务事件反过来驱动其他解决方案组件的活动（图 10-4）。这些业务事件本质上是宣布某些与业务相关的事件已发生的通知。这些事件可能驱动由 BPM 引擎管理的业务流程的执行，调用特定的 SOA 服务，或者仅作为解决方案一部分的其他系统的输入。这里的关键角色是，复杂事件处理器正在解释原始事件并生成具有业务意义的事件。

### 导演角色

BusinessEvents 可以扮演的另一个主要角色是导演（图 10-5）。在此角色中，BusinessEvents 不仅识别业务事件，还决定因此要采取什么行动。这些行动可以从简单地更新状态可视化到编排完整的业务流程执行。但是，关于业务流程，这里需要谨慎：理解由规则定义的业务流程并不容易。只有在业务流程变化如此之多以至于不切实际使用 BPM 或 Business Works 来表示该流程时，才应采用这种方法。

![](img/a5bd06048ef97205a9f6cf516fba3841_133_0.png)

### 图 10-4：复杂事件处理器解决方案角色

![](img/a5bd06048ef97205a9f6cf516fba3841_134_0.png)

### 图 10-5：复杂事件处理器导演角色

## TIBCO BusinessEvents 产品套件

TIBCO BusinessEvents 产品套件包含五个产品（图 10-6）。核心产品是 TIBCO BusinessEvents。它提供基本事件处理以及概念和事件的 UML 建模。它具有一个规则引擎和一个数据网格，允许数据在多个引擎之间分布。它提供基于 Eclipse 的设计环境，带有集成调试器，并具有多种监控和管理选项。

![](img/a5bd06048ef97205a9f6cf516fba3841_134_1.png)

### 图 10-6：TIBCO BusinessEvents 产品套件

### TIBCO BusinessEvents™ Views

Views 扩展需要基础 BusinessEvents 产品，它提供在 BusinessEvents 中添加对象实时显示的功能。这些显示使可视化活动级别或处理趋势变得方便，并提供了一种使用可视警报来引起对异常注意的机制。图 10-7 是 BusinessEvents Views 显示的示例。

### TIBCO BusinessEvents™ 数据建模

此 BusinessEvents 扩展在两个领域添加了功能：数据建模和状态机建模。在数据建模方面，该扩展添加了对关系数据库架构定义进行内省并自动生成相应 BusinessEvents 概念的能力。它还添加了基于模板的查询以及与数据库进行事务性交互的能力。

在状态机方面，该扩展添加了可视 UML 1.2 状态机建模工具。生成的状态机用于建模

![](img/a5bd06048ef97205a9f6cf516fba3841_135_0.png)

### 图 10-7：TIBCO BusinessEvents Views 显示示例





![](img/a5bd06048ef97205a9f6cf516fba3841_136_0.png)

图 10-8：航空公司行李处理状态模型

概念（例如，订单）的生命周期。它还增加了建模超时（未执行转换的情况）的能力。这使得可以识别本应发生但未发生的事件，并采取适当措施。

图 10-8 显示了航空公司行李处理的状态机模型。然后可以使用此模型跟踪每件行李在系统中流转过程中的状态。

## TIBCO BusinessEvents™ Decision Manager

Decision Manager 扩展旨在使业务用户更容易定义业务规则。它允许业务用户使用电子表格样式的界面定义、测试和部署业务规则。它提供从实际电子表格导入和导出规则的功能，以便业务用户可以直接使用电子表格。该扩展可以检查规则的完整性和一致性，并可以自动从规则生成测试数据。图 10-9 显示了 Decision Manager 的用户界面。

## TIBCO BusinessEvents™ Event Stream Processing

此扩展在两个领域增加了功能：模式匹配和查询。对于模式匹配，该扩展允许以类似英语的格式描述事件流中的模式，从而更容易定义这些模式。它还提供在离散时间点之间和时间间隔之间建模时间关系的功能。关系可以在滑动或翻转分析窗口中表达。可以针对正面和负面结果启动操作。

![](img/a5bd06048ef97205a9f6cf516fba3841_137_0.png)

图 10-9：TIBCO BusinessEvents Decision Manager 用户界面

该扩展还添加了查询代理功能，在缓存引擎中放置查询对象，允许对缓存信息进行连续查询和快照查询。查询使用对象数据管理组（Object Data Management Group）的对象查询语言（OQL）表达。¹

## BusinessEvents Solution Deployment

BusinessEvents 解决方案部署在一个或多个 BusinessEvents 引擎中，这些引擎被分组到一个 BusinessEvents 集群中（图 10-10）。集群定义了一个多播组，这是引擎之间相互通信的机制。

每个引擎包含一个或多个处理单元，可以是不同类型：推理代理、缓存代理、仪表板代理和查询代理。推理代理包含基本的事件和规则处理结构。缓存代理管理事件和概念信息缓存，并协调此信息在多个引擎之间的分发。仪表板代理管理 BusinessEvents 提供的可视化内容。查询代理管理针对缓存执行的查询。

![](img/a5bd06048ef97205a9f6cf516fba3841_138_0.png)

图 10-10：BusinessEvents 部署架构模式

BusinessEvents 4 版本的早期发布对在单个引擎中可以运行的代理组合施加了一些限制。特别是，这些发布要求查询代理在其自己的引擎中运行。在此约束下，涉及所有四种代理类型的 BusinessEvents 解决方案的最小部署将涉及两个 BusinessEvents 引擎，如图 10-11 所示。

![](img/a5bd06048ef97205a9f6cf516fba3841_138_1.png)

图 10-11：早期 4.x 版本中的最小 BusinessEvents 部署

![](img/a5bd06048ef97205a9f6cf516fba3841_139_0.png)

虽然从技术上讲，可以在与推理代理和缓存代理相同的集群和引擎中运行仪表板代理，但在生产环境中，最佳实践是将其部署在自己的集群和引擎上。这是为了防止创建显示所涉及的处理对推理代理和缓存代理性能产生不利影响。图 10-12 显示了遵循此做法的生产部署示例。

## BusinessEvents Solution Life Cycle

BusinessEvents 解决方案的生命周期始于 BusinessEvents Studio（图 10-13）。在此处，创建解决方案设计并将其保存在 EAR 文件中，部署描述被捕获在 CDD 文件中。然后，这些文件由 TIBCO Administrator 拾取。在部署期间，Administrator 使用 TIBCO Rendezvous 或 EMS 与将部署 BusinessEvents 引擎的每台机器上的 TIBCO Runtime Agent™ (TRA) 进行通信。TRA 将所需的配置信息放置在本地机器的文件系统上，执行命令行以启动和停止引擎，并与引擎通信以获取状态信息。

图 10-14 详细说明了生命周期期间这些组件之间的交互。BusinessEvents Studio 用于设计应用程序并定义其部署。这些活动中的每一项都会生成一个单独的文件（EAR 和 CDD，分别）。从 TIBCO Administrator 上传这些文件。加载 EAR 文件后，可以设置其属性和全局变量，为部署做准备。同样，上传 CDD 文件后，可以指定其配置

![](img/a5bd06048ef97205a9f6cf516fba3841_140_0.png)

图 10-13：TIBCO BusinessEvents 生命周期架构模式

细节。部署后，管理员与每台涉及机器上的 TRA 通信，以将配置文件和可执行文件放置在机器上。当管理员启动应用程序时，每个涉及的 TRA 执行每个要启动的引擎的命令行。启动时，每个引擎从本地机器读取其配置文件并开始处理。

BusinessEvents 提供两种替代的部署和管理选项。一种称为 BusinessEvents Monitoring and Management。它采用相同的输入（EAR 和 CDD 文件）并直接管理集群中的引擎。它提供启动、停止和暂停单个代理，以及在代理中启用和禁用规则的功能。它还提供性能指标并监控 BusinessEvents 集群的健康状况。

另一种部署选项是使用脚本。有关这些选项的更多详细信息，请参阅产品手册。

![](img/a5bd06048ef97205a9f6cf516fba3841_141_0.png)

图 10-14：TIBCO BusinessEvents 生命周期

## Summary

复杂事件处理分析直接可观察事件的流，并使用规则识别何时发生了与业务相关的事件。在执行此工作时，可能需要其他功能：提取和缓存信息、使用状态机建模生命周期、针对缓存信息执行查询以及可视化状态信息。BusinessEvents 产品套件提供所有这些功能。

BusinessEvents 在解决方案中可以扮演两种非常不同的角色（或两者的结合）。一种角色仅仅是业务事件识别器：BusinessEvents 检查事件流，当它识别到业务事件已发生时，会将此事件通知其他应用程序。在此角色中，其他应用程序决定因识别到该事件而采取什么行动。

BusinessEvents 的另一种角色是确定在识别到业务事件后应采取的适当操作，然后启动这些操作。某些操作可能由 BusinessEvents 本身执行，而在其他情况下，BusinessEvents 会调用其他系统来启动这些操作。

BusinessEvents 产品套件由 TIBCO BusinessEvents 产品和四个扩展产品组成：TIBCO BusinessEvents Views、TIBCO BusinessEvents Data Modeling、TIBCO BusinessEvents Decision Manager 和 TIBCO BusinessEvents Event Stream Processing。BusinessEvents Views 添加可视化功能。BusinessEvents Data Modeling 捕获数据库架构并添加状态机建模功能。BusinessEvents Decision Manager 添加用于定义规则的电子表格样式界面。BusinessEvents Event Stream Processing 添加查询功能和时间关系建模。

BusinessEvents 解决方案部署在一个或多个 BusinessEvents 引擎中，这些引擎被分组到集群中。每个引擎运行一个或多个处理器，可以是推理代理、缓存代理、查询代理和仪表板代理。

BusinessEvents 解决方案在 BusinessEvents Studio 中定义。这些设计及其随附的部署描述符由 TIBCO Administrator 拾取。Administrator 用于配置设计以进行部署，并在各种机器上的 TIBCO Runtime Agents (TRA) 的帮助下部署设计并启动引擎。BusinessEvents Monitoring and Management 和脚本提供替代方法。





## 使用 TIBCO ActiveMatrix® 的设计模式

本书这部分内容介绍分布式解决方案中最常见的设计模式。这些模式的讨论遵循从最简单、最常见的设计模式开始，逐步构建到更复杂、更专业的模式。每种模式首先从抽象术语进行讨论，然后从其可能的基于 TIBCO ActiveMatrix 的实现进行讨论。

## 基本交互模式

本章考察两方之间最简单的交互。这些讨论的架构模式（图 11-1）正如您所料，非常简单。它由两方组成，这里称为服务消费方和服务提供方。尽管我们指的是服务，但所讨论的模式可以推广到表示两方之间的任何交互。

交互考察将考虑四种最常见的 ActiveMatrix 协议和传输选项：SOAP over HTTP、SOAP over JMS、SOAP over ActiveMatrix Virtualization 和 XML over JMS。

![](img/a5bd06048ef97205a9f6cf516fba3841_146_0.png)

图 11-1: 双方交互的架构模式

## 基本交互模式概述

两方之间有四种基本消息交换模式：In-Only、In-Out、Out-Only 和 Out-In。In-Only 模式如图 11-2 所示。在此模式中，服务消费方向服务提供方发送一条消息，且不期待响应。其意图通常是输入的到达将触发服务提供方执行某些有用的操作。此模式的常见示例包括电子邮件和短信。

In-Out 模式（图 11-3），也称为请求-响应模式，是 In-Only 模式的简单扩展，增加了来自服务提供方的响应（输出）。在此模式中，意图更加明确：服务消费方提供输入，并期待输入的到达触发服务提供方执行某些操作，然后发送响应。当您在线执行搜索时，就会遇到这种模式：您提交搜索词（输入），并期待一份“命中”列表作为响应（输出）。

Out-Only 模式（图 11-4）与 In-Only 模式非常相似，区别在于单条消息是从服务提供方发送到服务消费方的输出。此模式的常见示例包括各种公告。在此模式中，针对给定输入有多个服务消费方是常见的（这将在第 12 章进一步讨论）。当服务提供方是某些信息的系统记录时，此模式适合用于宣布对该信息的更改。

![](img/a5bd06048ef97205a9f6cf516fba3841_147_0.png)

图 11-2: In-Only 模式

![](img/a5bd06048ef97205a9f6cf516fba3841_147_1.png)

图 11-3: In-Out 模式

![](img/a5bd06048ef97205a9f6cf516fba3841_148_0.png)

![](img/a5bd06048ef97205a9f6cf516fba3841_148_1.png)

Out-In 模式（图 11-5）扩展了 Out-Only 模式，以包含返回给服务提供方的响应。此模式的常见示例是汽车召回通知：制造商向您发送通知，称您的汽车存在需要纠正的缺陷。制造商期待您的响应以预约并纠正缺陷。另一个示例是需要响应的报价。

## 示例案例研究：报纸

为了说明这四种交互模式及其实现选项，我们将使用基于报纸业务的简单示例（图 11-6）。在此示例中，有三个参与者：报纸本身、充当新闻源的一方以及报纸的客户。

我们将考察涉及这些参与者的四个用例（流程）：

- 新闻源向报纸发送新闻线索（In-Only）
- 客户订阅报纸（In-Out）
- 报纸以电子方式向客户发送新闻（Out-Only）
- 报纸向客户发送需要响应的报价（Out-In）

![](img/a5bd06048ef97205a9f6cf516fba3841_149_0.png)

图 11-6: 报纸示例架构模式

## In-Only 示例和实现选项

报纸中的 In-Only 示例是新闻源向报纸发送新闻线索（图 11-7）。在此示例中，新闻源调用报纸服务接口提供的 receiveTip() 操作。

如果将新闻源和报纸都实现为 ActiveMatrix 组件，并指示新闻源对报纸服务的引用，结果将是类似于图 11-8 所示的设计。

对于此设计，在 ActiveMatrix 中有四种传输选项：

- SOAP over HTTP
- SOAP over JMS
- SOAP over ActiveMatrix Virtualization
- XML over JMS

![](img/a5bd06048ef97205a9f6cf516fba3841_149_1.png)

图 11-7: 发送线索流程

![](img/a5bd06048ef97205a9f6cf516fba3841_149_2.png)

图 11-8: 发送线索流程的 ActiveMatrix 设计

这些选项中的第一个使用 HTTP 作为传输。其含义是，双方需要同时处于活动状态才能发生交互。SOAP over JMS 和 XML over JMS 选项，因为使用 JMS 服务器作为通信中介，使得新闻源可以在报纸未主动接收通信时发送线索。当报纸变为活动状态时，JMS 服务器将转发消息。

尽管 ActiveMatrix Virtualization 也使用 JMS 作为其底层通信机制，但如果在发送消息时报纸未处于活动状态，它将无法转发消息。有关说明，请参阅“ActiveMatrix Virtualization 传输限制”侧边栏。

有五种实现类型适合新闻源：TIBCO ActiveMatrix BusinessWorks、Java、C++、Spring 和 WebApp。有四种适合报纸：BusinessWorks、Java、C++ 和 Spring。请注意，WebApp 不合适，因为其输入仅是原始 HTTP 协议。

## ActiveMatrix Virtualization 传输限制

当使用 ActiveMatrix Virtualization 传输时，ActiveMatrix 确定服务消费方和服务提供方之间的路由。如果双方位于不同节点（或由策略指示），此通信将通过 ActiveMatrix 自动管理的 JMS 服务器进行。

当双方都处于活动状态时，通信将按预期进行。但是，当一方或双方停止或未部署，或节点停止时，用于它们之间通信的 JMS 目标将被销毁，任何挂起的消息都将丢失。

## In-Out 示例和实现选项

In-Out 模式有两种变体：同步和异步。在同步模式中，服务消费方（示例中的订阅者）等待来自服务提供方（报纸）的响应。在异步变体中，服务消费方不必等待响应。由于这些变体在行为和实现选项方面存在显著差异，它们将分别讨论。

### 同步变体

订阅 In-Out 流程作为同步交互实现，如图 11-9 所示。订阅者正在报纸上调用 subscribe() 操作，发送 SubscribeRequest 并期待收到 SubscribeResponse。在同步变体中，订阅者正在主动等待响应。

如果订阅者和报纸都实现为 ActiveMatrix 组件，结果将是类似于图 11-10 的设计。

对于此设计，在 ActiveMatrix 中有四种传输选项：

- SOAP over HTTP
- SOAP over JMS
- SOAP over ActiveMatrix Virtualization
- XML over JMS

对于此同步变体，假设双方在交换期间都处于活动状态。通信丢失或

![](img/a5bd06048ef97205a9f6cf516fba3841_151_0.png)

图 11-9: 同步订阅流程



![](img/a5bd06048ef97205a9f6cf516fba3841_152_0.png)

## 图 11-10：订阅流程的 ActiveMatrix 设计

任意一方重新启动都可能导致异常，双方都应设计为优雅地处理这些异常。

订阅方有五种适合的实现类型：BusinessWorks、Java、C++、Spring 和 WebApp。报社有四种适合的实现类型：BusinessWorks、Java、C++ 和 Spring。请注意，WebApp 不适用，因为其输入仅是原始 HTTP 协议。

| 订阅方 | 报社 |
| :--- | :--- |
| 请求服务并创建可恢复检查点 | : 请求 |
| (可选) 挂起进程 | subscribeMessage |
| 检查点 | 执行服务 |
| 恢复进程并处理响应 | : 响应 |

## 异步变体

请求-响应交互实际上有两种异步变体。一种是图 11-11 中所示的检查点模式。在此模式中，请求方不一定等待响应，但通常必须采取措施，以确保当响应到达时，它能够处理响应。这通常意味着创建一个检查点，即请求方状态的可恢复快照。此外，请求方（在此示例中为订阅方）必须以这样的方式实现：如果请求方因任何原因被停止，它将从检查点恢复并准备好接收响应。可选地，在等待响应期间，可以挂起进程以释放资源。

当请求的服务预计需要花费大量时间（分钟或更长）时，通常使用检查点异步入-出模式。其理念是，由于等待时间较长，请求方可能会被中断，而你不希望中断对业务流程执行产生不利影响。但是请注意，此模式会为每个未完成的请求占用一些资源。

另一种主要变体是图 11-12 中所示的第三方异步入-出模式。在此模式中，响应由第三方处理，可以是请求进程中的不同线程，也可以是完全独立的应用程序。在此情况下，通常需要发送请求的一方与接收响应的一方之间进行一些额外的通信。

这种额外的通信传达了处理响应所需的上下文信息。此上下文的内容因解决方案而异，但通常包括以下信息：

- 通知存在未完成的请求。此信息（结合响应时间 SLA）使响应处理程序能够确定响应是否丢失或过期。

| 订阅方 | | 报社 |
| :--- | :--- | :--- |
| 请求线程 | 响应线程 | |
| 请求服务 | | : 请求 |
| | | subscribeMessage |
| | «数据存储» 上下文信息 | 执行服务 |
| | 处理响应 | : 响应 |

## 图 11-12：第三方异步入-出模式

- 作为响应一部分返回的请求标识符。这使响应处理程序能够关联特定的请求-响应对。

- 关于请求性质的信息，以便正确处理响应。这可以是信息本身，也可以是对存储此信息的位置（数据库、文件等）的引用。

在选择此模式时，上下文信息的通信是一项不应被忽视的设计任务。它始终需要设计和实现工作。

目前，ActiveMatrix 中唯一支持这些异步交互模式的传输是 XML over JMS。使用此传输时，应在请求中使用 JMSCorrelationID 来唯一标识请求。此字段的值由请求方提供，并应在响应的 JMSCorrelationID 字段中返回。还需要请求中的 JMSReplyTo 字段。其值应指示应发送响应的 JMS 目标。

订阅方有四种适合的实现类型：BusinessWorks、Java、C++ 和 Spring。BusinessWorks 实现类型特别适合实现检查点异步入-出模式的请求方（例如订阅方）侧，因为产品中提供了检查点和恢复所需的所有机制。报社有四种适合的实现类型：BusinessWorks、Java、C++ 和 Spring。请注意，WebApp 对任何角色都不适用，因为其输入仅是原始 HTTP 协议。

## 仅输出示例和实现选项

报纸投递流程如图 11-13 所示。这种仅输出交互本质上是异步的——订阅方并未主动等待报纸投递。

目前，唯一支持此模式的 ActiveMatrix 传输是 XML over JMS。

![](img/a5bd06048ef97205a9f6cf516fba3841_155_0.png)

## 图 11-13：投递报纸流程

不幸的是，仅输出模式在当前版本的 SCA 表示法中表现不佳。在当前表示法中，最接近的是图 11-14 所示的设计。这种表示法有两个问题。其一是，图表暗示由订阅方提供服务、报社引用服务，而实际情况恰恰相反。其二是，对于大多数出版物，仅输出服务提供方与服务消费方之间的连线不太可能在设计时完成。换句话说，你不太可能在同一个 SCA 组合中同时显示服务提供方和服务消费者。相反，这种连线要么在部署时完成，要么在运行时完成。在 ActiveMatrix 中，你当前会创建一个仅包含服务提供方的组合（图 11-15）（直到 SCA 事件处理规范完成为止）。请注意，该

![](img/a5bd06048ef97205a9f6cf516fba3841_155_1.png)

## 图 11-14：在当前 SCA 表示法中尝试表示仅输出模式的不当尝试

![](img/a5bd06048ef97205a9f6cf516fba3841_156_0.png)

## 图 11-15：仅输出服务提供方的 SCA 近似

组合显示对服务的引用；原因是，当你生成实现时，引用会生成出站调用，这与设计意图一致。此结构（引用服务的组件）可以合并到任何希望发送仅输出通知的组合中。

同样，你可以创建一个带有提升服务的组合作为服务消费者（图 11-16）。从实现角度来看，这是合适的，因为当你生成实现时，生成的结构将适合入站调用。此结构（服务及其与组件的关联）可以合并到任何希望从服务提供方接收仅输出通知的组合中。

在此模式中，连接双方需要一些隐藏的 JMS 管理配置。必须创建 JMS 目标（或配置 JMS 服务器以自动创建目标），并且双方都必须配置为使用同一目标。当在部署时完成配置时，这通常很简单，但在运行时进行动态连接将需要额外的设计工作。例如，如果你希望订阅方动态创建订阅，则 subscribe() 操作必须返回 JMS 目标，并且订阅方必须具有代码以更改其配置以从此目标接收消息。

![](img/a5bd06048ef97205a9f6cf516fba3841_157_0.png)

## 图 11-16：仅输出服务消费者的 SCA 近似

报社有五种适合的实现类型：BusinessWorks、Java、C++、Spring 和 WebApp。订阅方有四种适合的实现类型：BusinessWorks、Java、C++ 和 Spring。请注意，WebApp 不适合订阅方，因为其输入仅是原始 HTTP 协议。

## 输出-输入示例和实现选项

报社向订阅方发出报价并处理响应的流程如图 11-17 所示。此处的交互按定义是异步的：双方都未主动等待输入。此外，服务提供方（报社）可能会有单独的线程（或应用程序）用于发送报价和处理响应。因此，很可能需要在这两个线程之间传递上下文信息，如之前在异步入-出示例中讨论的那样。

与仅输出模式一样，ActiveMatrix 中可用的唯一合适协议和传输组合是 XML over JMS。SCA 设计将类似于仅输出示例中讨论的设计，并且 JMSCorrelationID 和 JMSReplyTo 属性必须按异步入-出示例中所述使用。





![](img/a5bd06048ef97205a9f6cf516fba3841_158_0.png)

### 图 11-17：发出报价流程

报纸有五种适合的实现类型：BusinessWorks、Java、C++ 和 Spring。订阅者有四种适合的实现类型：BusinessWorks、Java、C++ 和 Spring。请注意，WebApp 对这两种角色都不合适，因为其输入仅是原始 HTTP 协议。

## 摘要

两方之间有四种基本消息交换模式：In-Only、In-Out、Out-Only 和 Out-In。In-Only 模式和 In-Out 模式的同步变体在 ActiveMatrix 中拥有多种协议和传输选项，包括 SOAP over HTTP、JMS 和 ActiveMatrix Virtualization，以及 XML over JMS。BusinessWorks、Java、C++、Spring 和 WebApp 实现类型均适用于这些交互的服务消费方，而 BusinessWorks、Java、C++ 和 Spring 实现类型适用于服务提供方。

In-Out 模式的异步变体以及 Out-Only 和 Out-In 模式都涉及异步交互。目前，ActiveMatrix 中用于异步交互的唯一合适协议和传输组合是 XML over JMS。对于异步 In-Out 和 Out-In，应使用 JMSCorrelationID 和 JMSReplyTo 属性来关联请求和回复消息，并指示回复应发送到的 JMS 目标。对于这些模式，BusinessWorks、Java、C++ 和 Spring 实现类型均适用于双方。

## 事件驱动交互模式

在前面的章节中，我们考察了双方可能进行交互的四种不同方式，但没有探究它们交互的原因。对于 In-Out 和 Out-In 模式，原因显而易见（图 12-1a）：一方正在向另一方发送请求并期待响应。然而，对于 In-Only 和 Out-Only 交互，存在两种可能性。第一种是一方正在向另一方发送请求（图 12-1b）。第二种是一方只是向另一方发送某种通知（图 12-1c）。请求与通知之间这种看似无害的差异实际上非常重要：它反映了完全不同的交互风格。请求始终指向特定的一方，并指示该方采取某些特定操作。另一方面，通知只是公告，并不一定针对任何特定方。事实上，通知可能会发送给多方（图 12-2）。接收公告的一方决定做什么，如果有什么需要做的话。

![](img/a5bd06048ef97205a9f6cf516fba3841_161_0.png)

![](img/a5bd06048ef97205a9f6cf516fba3841_161_1.png)

![](img/a5bd06048ef97205a9f6cf516fba3841_161_2.png)

### 图 12-1：交互中的消息语义

![](img/a5bd06048ef97205a9f6cf516fba3841_161_3.png)

### 图 12-2：发送至多方的通知

## 发布-订阅架构模式

通信——即消息——可能并未指向任何一方的这一想法，催生了事件驱动交互的概念。消息的发布构成了事件的公告，而

![](img/a5bd06048ef97205a9f6cf516fba3841_162_0.png)

### 图 12-3：发布-订阅架构模式

希望接收该事件的各方会为该类型消息获取订阅。结果就是发布-订阅范式，通常简称为 pub-sub。

pub-sub 范式需要一个中间通信通道，如图 12-3 所示。该通道起到多种作用：

- 它提供各方发布消息的设施。
- 它提供各方订阅消息的设施。
- 它将单个消息投递给已订阅这些消息的各方。
- 它在发布者和订阅者之间充当缓冲。

虽然文件系统和数据库可以用作 pub-sub 通信通道，但最常见的通道类型是消息系统。TIBCO 企业消息服务 (EMS) 是专门为此目的设计的消息系统示例。其核心，它提供了 Java 消息服务 (JMS) 的标准化设施。

在 JMS 中，单个通道被称为目标。发布者将消息发送到目标，发送到目标的消息构成一个事件。订阅者连接到 EMS 服务器并指示他们希望订阅的目标。当消息发布时，它会被投递给相应的订阅者。

## 队列语义

JMS 提供两种类型的目标，每种都有截然不同的消息投递范式：队列和主题。发送到队列的消息会被投递给单个订阅者，无论该队列有多少个订阅者（图 12-4）。

队列通常用于传递请求而非公告。在这种情况下，发布者是服务消费者，订阅者是服务提供者。以这种方式使用的通道是 In-Only 交互的示例。

![](img/a5bd06048ef97205a9f6cf516fba3841_163_0.png)

### 图 12-4：队列投递语义

拥有多个订阅者的原因是为了分发处理消息的负载。这意味着每个订阅者对消息执行完全相同的操作。决定哪个订阅者接收每条消息的语义取决于队列的实现。默认的 EMS 语义是消息以轮询方式在活动订阅者之间分发。

请注意，以这种方式分发负载并不能保证消息将按照其发布和投递的顺序进行处理。一个订阅者可能会接收到一条消息，但在另一个订阅者处理后续消息之前，它可能尚未完成处理。有许多设计模式可用于处理此类情况，但讨论这些模式超出了本书的范围，并在《使用 TIBCO® 构建复合应用程序和服务的架构》中进行了阐述。

当队列用于传递请求时，可能需要回复。为便于此操作，EMS 提供了多种将回复消息返回给发布者的选项。这些配置选项在产品手册中有说明。以这种方式使用的通道是 In-Out 交互的示例。

队列通常会保留消息，直到消息被投递为止。EMS 提供了多种持久化消息的选项，以便在服务器重启时不会丢失消息。同样，这些选项在产品手册中有说明。

## 主题语义

与队列不同，将消息发布到主题时，消息会被投递给所有订阅者（图 12-5）。主题通常用于传递通知（公告）而非请求。以这种方式使用的通道是 Out-Only 模式的示例。

有时通知需要响应，就像前一章中报纸向订阅者发出需要回复的报价的示例一样。为支持此功能，EMS 提供了在需要时将回复路由回发布者的设施。以这种方式使用的通道是 Out-In 模式的示例，其中单个输出消息构成对所有订阅者的广泛请求。

默认情况下，消息仅投递给在消息发布时碰巧连接的订阅者，然后消息会被丢弃。例外情况是，订阅者可以将其订阅声明为持久。当存在持久订阅者时，EMS 会保留消息，直到这些订阅者重新上线并接收到其消息。

## 桥接语义

如果你检查单个消息的设计意图，有些消息是明确的业务事件公告，而另一些则用作请求或回复。但是，广义上讲，发送任何消息本身就是一个事件。例如，从一个系统向另一个系统发送请求，以及由第二个系统发送回复，是这两个系统之间交互中发生的两个事件。

![](img/a5bd06048ef97205a9f6cf516fba3841_164_0.png)

### 图 12-5：主题投递语义





当你监控系统以查看其是否正常运行（或出于其他目的）时，这些事件是作为监控基础的原始数据片段。由于在此级别观察到的单个原始事件可能具有业务意义，也可能没有，因此它们通常被称为技术事件。理解此类事件的业务含义是复杂事件处理的领域。

复杂事件处理始于技术事件的捕获。这些技术事件中的一些是消息的发送，而另一些可能是数据库记录的更改或文件的更改。识别和捕获这些事件是复杂事件处理的基本要素。识别文件和数据库更改的机制在第15章中讨论。目前我们将重点放在识别和捕获消息上。

如果消息正在发布到主题，则捕获消息就像向主题添加订阅者一样简单。但是，如果消息正在发布到队列，你不能只是添加另一个订阅者，因为这会破坏消息的正常投递。

EMS提供了一种可用于捕获正在发布到队列（以及主题）的消息副本的设施：桥（图12-6）。EMS允许你在任何主题和队列对之间创建单向桥。当消息发布到桥的源目标（图中的队列）时，EMS会复制消息并将其放置在桥的目标目标（图中的主题）中。

![](img/a5bd06048ef97205a9f6cf516fba3841_165_0.png)

图12-6：桥消息投递语义

## 其他事件来源

本章大部分讨论都集中在消息上，因为它们是分发事件信息的最常见机制。但是，在许多情况下，你要查找的实际事件可能根本不是消息。在这些情况下，你很可能需要选择一种识别事件并生成可用于传达事件信息的消息的机制。最常见的两个示例是数据库和文件更改，两者都在第15章中讨论。

## 摘要

当两个组件交互时，每次交互代表三件事之一：请求执行某项操作、对此类请求的回复，或宣布某个业务事件已发生。

与请求和回复不同，公告不一定只发送给单个接收者。希望公告发送给多方是合理的。将单条消息发送给多方的这种方式催生了发布-订阅架构模式。

发布-订阅模式涉及第三方在发布者和订阅者之间提供通信通道。TIBCO Enterprise Message Service (EMS) 提供非常适合此通道角色的JMS通信功能。

JMS中的消息发布到目标，订阅者从这些目标接收消息。JMS提供两种不同类型的目标，即队列和主题，每种都有不同的消息投递语义。队列会将消息投递给恰好一个订阅者，并保留消息直到其被投递。队列非常适合请求和请求-回复交互：主题会在消息发布时将消息投递给所有已连接的订阅者。主题非常适合发布-订阅（广播）交互。

有时，希望将基于队列的请求（或回复）视为事件（公告）本身。EMS桥提供了一种在消息投递时自动复制消息并将副本放置到目标主题或队列的方法。这样你就可以复制请求（或回复）并将其投递到另一个目标，而不会破坏原始交互。

## ActiveMatrix策略框架

### 面向切面的设计

有时你需要将功能引入进程，但该功能并非主流进程的基本组成部分。作为示例，请考虑我们之前讨论的ATM系统架构（图13-1）中的账户管理服务。为了防止未经授权访问服务操作，你希望添加对谁能调用这些操作的控制。换句话说，你希望引入一种管理服务访问的策略。但是，你希望在不修改基本设计的情况下实现这一点。此外，你希望将与访问控制相关的问题与核心业务流程分开。这就是面向切面设计的理念。

面向切面设计是一种新兴的架构哲学，旨在实现这种关注点分离。讨论的核心是横切关注点的概念。关注点是适用于解决方案核心中多种情况的感兴趣事项。2 本示例中的关注点是安全性，核心是架构模式。

1. Siobhán Clarke and Elisa Baniassad, Aspect-Oriented Analysis and Design: The Theme Approach, Boston: Addison-Wesley (2005).

![](img/a5bd06048ef97205a9f6cf516fba3841_169_0.png)

图13-1：架构模式视角下的切面

横切的理念是，关注点需要在架构的多个位置得到处理。在示例中，需要对每个服务操作的访问进行管理。更广泛地说，对其他组件（例如银行系统）的访问也可能需要进行管理。当存在横切关注点时，适用面向切面设计。

通过向设计中添加处理关注点的某些行为来解决关注点。在面向切面术语中，此行为称为通知。在示例中，通知是决定是否授予访问权限的访问控制策略。将通知（添加的行为）与其触发位置的规范封装在一起称为切面。在示例中，指示访问控制策略需要应用于ATM机与账户管理服务之间的交互定义了切面。

如果你检查图13-2中提现流程到架构模式的映射，你可以看到这个业务流程中有两个切面——即需要应用访问控制策略的两个位置。

2. To be clear here, we are using the terminology of the asymmetric separation paradigm of aspect-oriented design.

![](img/a5bd06048ef97205a9f6cf516fba3841_170_0.png)

图13-2：映射视角下的切面

### ActiveMatrix策略方法

TIBCO ActiveMatrix® 服务总线提供了一种策略框架，将面向切面设计的抽象与服务组件架构（SCA）规范的实现方法相结合。在此框架中，通知（添加的行为）以策略的形式指定。切面（策略应用位置的规范）通过将策略与SCA设计的特定元素关联来实现。

ActiveMatrix 服务总线提供的策略和策略模板解决了许多常见的关注点，包括：

- 安全性
- 事务完整性
- 可靠性
- 启动/关闭排序
- 性能调优
- 位置独立性

本章余下部分概述了此策略框架及所提供的策略类型。做好深入了解的准备！理解策略如何与核心应用功能集成需要稍微深入内部。

## 策略和策略集

### 策略

在ActiveMatrix 服务总线的上下文中，术语*策略*是指管理应用程序执行某些方面的规则。策略的一种常见用法是通过对用户进行身份验证并授权其使用服务来管理对服务的访问。不太熟悉的可能是管理消息投递（至少一次投递，至多一次投递）以及组件及其依赖服务的启动排序的策略。

### 策略集

每个策略定义一条规则，但通常需要将两个或多个策略组合起来以描述预期行为。此类分组称为*策略集*。策略集可以包含一个或多个策略。策略集是用于在ActiveMatrix 服务总线中管理策略的主要工件。

策略集由XML文件定义。某些策略集在ActiveMatrix 服务总线中预定义，称为嵌入式策略集。你无法查看定义这些策略集的XML。其他策略集由你提供的XML文件定义。这些称为外部（即，ActiveMatrix 服务总线产品之外）策略集。

策略集可以应用于任何SCA元素：组件、服务、引用或合成。我们将稍后了解如何将策略集与这些元素关联。

TIBCO ActiveMatrix 服务总线策略实现符合SCA策略框架V1.00.3

3. www.oaso.org/display/Main/Service+Component+Architecture+Specifications





表 13-1 列出了编写本文时随 ActiveMatrix Service Bus 产品提供的策略集。

## 表 13-1：随 TIBCO ActiveMatrix Service Bus 提供的策略集

| 策略集 | 描述 |
| :--- | :--- |
| 至少一次 | 该策略集确保消息总线尝试将每条消息至少发送一次到其目标。 |
| 最多一次 | 该策略集确保消息总线尝试将每条消息最多发送一次到其目标。 |
| 托管事务 | 该策略集在运行组合或组件之前启动托管事务，因此其操作在事务环境中执行。 |
| 卸载前准备 | 该策略集确保管理员在组合或组件明确确认其准备工作已完成之前不会卸载组合或组件。 |
| 安全虚拟化 | 该策略集确保服务使用 SSL 从消息总线接收所有消息。 |
| 先启动服务 | 该策略集确保当引用连接到服务时，提供程序组件在引用组件启动之前启动。 |
| 线程 | 该策略集确保消息发送和分发操作使用线程池。 |
| 事务性单向 | 该策略集通过将消息操作（发送或接收）包装在事务中来确保单向消息的投递。 |
| 虚拟化 | 该策略集确保消息通过消息总线传输，阻止潜在优化，同时启用消息总线的有益副作用。 |
| 引用的 WS-Addressing | 该策略集确保引用使用 WS-Addressing 语义发送消息。 |
| 服务的 WS-Addressing | 该策略集确保服务使用 WS-Addressing 语义接收消息。 |
| WS-Reliable Messaging | 该策略集确保服务接收消息或引用使用 WS-RM 语义发送消息。有关详细信息，请参阅 Web Services Reliable Messaging 规范。 |

## 策略集模板

许多策略使用的值可能需要随应用程序而更改。例如，如果要执行基于角色的授权，则获准访问特定服务接口的角色列表会因服务而异。

为了方便使用此类策略，ActiveMatrix Service Bus 提供了多个策略集模板（在产品文档中简称为策略模板），其中包含值的占位符。要使用这些策略集模板，您需要编辑模板 XML 文件并保存它。提供所有值后，编辑后的文件即为完整的策略集，可用作外部策略集。这些模板的默认位置（在 Windows 上）为：

```
C:\Program Files (x86)\\TIBCO\\amx-3\\amx-3.0\\samples\\policy\\ samples.zip
```

请参阅清单 13-1 中的策略集。它包含一个定义基于角色授权的策略。当角色与角色列表中的某个条目匹配时，该策略允许访问所有操作。提供的模板中恰好只有一个角色：Manager。要使用此模板，您需要将 Manager 替换为要允许的角色的逗号分隔列表，以新名称保存此 XML 文件，然后在项目中应用它（此最后部分将在本章后面描述）。

## 清单 13-1: Samples\AuthorizationByRole\AllOperationsAllowedForRole.policysets

```
<sca:policySet
name="AuthorizationByRole_AllOperationsAllowedForRole.role"
provides="scaext:authorization.role"
appliesTo="webapp:implementation.web | soapbt:binding.soap.service">

<wsp:Policy template="tpt:AuthorizationByRole"
xmlns:tpt="http://xsd.tns.tibco.com/governance/policy/template/2009"
xmlns:xacml="urn:oasis:names:tc:xacml:2.0:policy:schema:os">
<!-- Approve all operations for users with specific roles -->
<wsp:All>
<wsp:Policy>
<wsp:All>
<tpa:Authorization>
<tpa:ByRole>
<tpa:Default>
<xacml:Rule Effect="Permit" RuleId=""/>
<xacml:Description>All operations allowed for specific
Roles</xacml:Description>
<xacml:Condition>
<xacml:Apply FunctionId="is-in">
<!-- Replace the value "Manager" below with a
valid role list. Role names are comma separated.
-->
<xacml:AttributeValue DataType="xsd:string">
Manager
</xacml:AttributeValue>
</xacml:Apply>
</xacml:Condition>
</tpa:Default>
</tpa:ByRole>
</tpa:Authorization>
</wsp:All>
</wsp:Policy>
</wsp:All>
</wsp:Policy>
</sca:policySet>
```

ActiveMatrix Service Bus 提供的一些类别和模板包括：

- 身份验证：基本 LDAP 身份验证；基于令牌的 LDAP 身份验证；SAML 身份验证（已签名和未签名）
- 基于角色的授权：允许角色的所有操作；仅允许经过身份验证的用户；允许所有人；不允许任何人；允许所有角色的特定操作；允许特定角色的特定操作
- 凭据映射：固定凭据映射；基于角色的凭据映射；已签名的 SAML 凭据映射；未签名的 SAML 凭据映射
- WSS 消费者：添加用户名、令牌、时间戳、签名和加密
- WSS 提供者：验证用户名、SAML、令牌，解密

## 策略适用性

如果浏览策略集的类型，并考虑 SCA 设计中不同类型的元素（组件、服务、引用和组合），就会显而易见：某些类型的策略集仅适用于特定类型的元素。这一概念在 SCA 策略集的 `@appliesTo` 属性中正式化，您可以在其中指定策略集适用的元素类型。

虽然您不太可能从头开始创建策略集（因此也不太可能设置 `@appliesTo` 属性的值），但这一概念仍然很重要。例如，它允许您将多个策略集与组合关联，并使这些策略集自动应用于组合中的相应元素。

## 策略强制点

顾名思义，策略强制点是实际强制执行策略的位置。TIBCO ActiveMatrix Service Bus 中的策略强制点是节点。在每个节点中，在访问控制策略方面可以更加具体。回顾图 9-6，对每个实现、绑定和通信资源的每次访问都可以由策略控制。这为计算和通信提供了极其安全的环境。

## 将策略集与设计元素关联

截至本文撰写时，策略集只能在设计时与设计元素关联。在未来版本中，计划也可以在部署时关联策略集。

![](img/a5bd06048ef97205a9f6cf516fba3841_176_0.png)

图 13-3: 在设计时将策略集与引用关联

图 13-3 说明了将策略集与引用关联的机制。您选择引用，然后在下方的“属性”选项卡中选择“策略”子选项卡。选择“策略集”图标，该图标将被高亮显示。此时，您可以选择“添加策略集”。

单击“策略集”图标后，将出现图 13-4 所示的对话框。从此对话框中，您可以选择嵌入式策略集或引用外部策略集。有关更多信息，请参阅产品手册。

值得注意的是，您引用的外部策略集不必位于定义组合的项目中：它可以位于另一个项目中。这创造了将策略集放置在随后由多个其他项目使用（引用）的项目中的机会。这可以大大简化策略的创建和管理。

![](img/a5bd06048ef97205a9f6cf516fba3841_177_0.png)

图 13-4: 选择或创建策略集

## 访问外部系统的策略

许多策略需要访问 LDAP 等外部系统。在这种情况下，必须采用图 13-5 的架构模式。对外部系统的实际访问由一种称为治理代理的特殊组件管理。创建治理代理（稍后将描述）时，您将为其命名，而该名称将出现在策略集中。

治理代理反过来需要一个 ActiveMatrix Service Bus 共享资源。该资源定义了用于与外部系统通信的通信通道的配置。配置治理代理时，您需要提供定义通信通道的共享资源的名称。





![](img/a5bd06048ef97205a9f6cf516fba3841_178_0.png)

图 13-5: 访问外部系统的架构模式

图 13-6 显示了从策略集访问外部系统的一般流程。在设计需要策略集的解决方案时，您需要将模板策略集复制到一个项目中（请记住，它不必是包含设计的项目），并编辑策略集中出现的治理代理名称。您需要记住这个名称，因为稍后会用到。然后，您可以从适用的设计元素引用该策略集，并生成分布式应用存档（DAA）。

在管理员中，您需要创建定义与外部系统连接的共享资源模板。ActiveMatrix Administrator 为所提供策略集中引用的所有类型的外部系统提供创建资源模板的对话框。您通过选择模板类型并为其命名来创建共享资源模板。

然后，您从 ActiveMatrix Service Bus 提供的模板中创建治理应用程序。为治理应用程序命名时，请务必使用与策略集中相同的名称。接下来，配置治理应用程序以引用您刚刚创建的定义连接的共享资源。最后，部署解决方案。您在将使用该策略集的设计元素部署到的目标节点上创建共享资源的实例。您将治理应用程序部署到目标节点，配置其使用您刚刚创建的共享资源实例。最后，将使用该策略集的设计元素部署到目标节点。

![](img/a5bd06048ef97205a9f6cf516fba3841_179_0.png)

图 13-6: 策略集中访问外部系统的流程

表 13-2 列出了 ActiveMatrix Service Bus 提供的需要访问外部系统的策略类型以及必须使用的相应共享资源模板。

| 涉及这些功能的策略 | 需要这些资源模板 |
| :--- | :--- |
| 签名或解密 | Identity Provider Keystore Provider |
| 签名验证或加密 | Trust Provider Keystore Provider |
| 以上两者 | Mutual Identity Provider Keystore Provider |
| WssProvider 或 WssConsumer | WSS Authentication Provider |
| 用于身份验证的 LDAP | LDAP Authentication Provider |

## 示例：实现访问 LDAP 的策略

让我们看一个具体示例，假设您要应用 BasicAuthenticationWithWebAppUsingLDAP.policysets。

首先，您需要复制策略集（实际上是一个模板）并编辑治理应用程序名称（清单 13-2）。该清单显示了此策略集，并突出显示了要替换的治理应用程序名称。在我们的示例中，我们将其命名为 LDAP_Access_Application。请记住该名称——稍后会用到！

```
Listing 13-2: BasicAuthenticationWithWebAppUsingLDAP.policysets
<?xml version="1.0" encoding="UTF-8"?>
<xp:policySetContainer
 xmlns:xp="http://www.tibco.com/amf/models/externalpolicy"
 xmlns:sca="http://www.oasis-open.org/ns/sca/1.0"
 xmlns:scaext="http://xml.tibco.com/amf/models/sca/extensions"
 xmlns:wsse="http://schemas.xmlsoap.org/ws/2004/09/policy"
 xmlns:tsp="http://xsd.tns.tibco.com/governance/policy/action/2009"
 xmlns:tpc="http://xsd.tns.tibco.com/governance/policy/common/2009"
 xmlns:jmsbt="http://xsd.tns.tibco.com/amf/models/sca/bindingtype/jms"
 xmlns:soapbt="http://xsd.tns.tibco.com/amf/models/sca/binding/soap"
 xmlns:wsappbt="http://xsd.tns.tibco.com/amf/models/sca/implementation
type="webapp"
 xmlns:wsp="http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200702"
 targetNamespace="http://www.example.com/policySets">
<xp:policySet name="BasicAuthenticationPolicySet"
appliesTo="soapbt:binding.soap.service.http/webapp:implementation.web"
provides="scaext:clientAuthentication.basic">
<wsp:Policy template="tpt:BasicAuthentication"
xmlns:tpt="http://xsd.tns.tibco.com/governance/policy/template/2009">
<wsp:All>
<wsp:Policy>
<wsp:All>
<tpa:AuthenticationByJaas>
<tpa:SecurityToken>
<tpa:ExactlyOne>
<!--- Enforce HTTP basic authentication -->
<wsp:HttpBasicAuthentication/>
</tpa:ExactlyOne>
</tpa:SecurityToken>
</tpa:AuthenticationByJaas>
<!--- Replace the sample ResourceInstance attribute value
"DefaultLdapAsp" below with the name of a TIBCO
ActiveMatrix Governance Agent application that
references an "LDAP Authentication" resource instance.
-->
<tpa:SharedResourceLoginModule
ResourceInstance="DefaultLdapAsp"/>
</tpa:AuthenticationByJaas>
</wsp:All>
</wsp:Policy>
</wsp:All>
</wsp:Policy>
</xp:policySet>
</xp:policySetContainer>
```

此文件中存在一个不幸的术语冲突，可能会导致混淆。正在编辑的元素名称为 SharedResourceLoginModule，正在编辑的属性名称为 ResourceInstance。尽管有这些名称，但您正在编辑的值指的是治理应用程序，而不是定义与外部系统连接的共享资源模板。

创建策略集后，您可以将其与要治理的服务或组合关联。请注意，如果将策略集与组合关联，它将应用于该组合中的所有 SOAP 绑定和 WebApp HTTP 接口。

在管理员中，您需要创建定义与 LDAP 服务器连接的共享资源模板。起点是管理员上的“共享对象”菜单（图 13-7）。

![](img/a5bd06048ef97205a9f6cf516fba3841_182_0.png)

图 13-7: 定义 LDAP 共享资源的起点

这将打开资源模板对话框（图 13-8）。如果您要查找的资源模板（在此示例中为 LDAP 连接）不在列表中，请单击 +New 图标。

这将打开添加资源模板对话框（图 13-9）。在类型下拉列表中选择 LDAP 连接，并为资源模板输入名称。在此，我们将其命名为 LDAP_Connection_A。适当设置参数并单击 Save。

接下来，您需要创建将管理与 LDAP 服务器交互的治理应用程序。在管理员中，单击菜单栏上的 Applications，然后单击 +New。这将打开图 13-10 所示的对话框。输入 LDAP_Access_Application，即您之前在策略集中输入的应用程序名称。确保选中“An existing application template”按钮，然后单击 Next。

这将打开图 13-11 所示的对话框。向下滚动并选择 LDAP 身份验证治理代理，然后选择 Next。

在下一个对话框中，选择 Done with Application Setup。从这一点开始，其余过程与部署任何其他应用程序相同：在目标节点上创建所需的共享资源；将治理代理部署到节点，配置其使用共享资源；以及部署需要治理代理的解决方案元素。

![](img/a5bd06048ef97205a9f6cf516fba3841_182_1.png)

图 13-8: 资源模板对话框

![](img/a5bd06048ef97205a9f6cf516fba3841_183_0.png)

图 13-9: 添加资源模板对话框

![](img/a5bd06048ef97205a9f6cf516fba3841_183_1.png)

图 13-10: 创建 LDAP_Access_Application

![](img/a5bd06048ef97205a9f6cf516fba3841_184_0.png)

图 13-11: 选择 LDAP 治理应用程序模板

## 策略意图

策略意图用于描述组件的抽象策略要求，或由服务和引用表示的组件之间交互的要求。意图表达了最终必须由策略集满足的需求。

ActiveMatrix Service Bus 在多个类别中定义策略意图，包括：

- SCA Policy Framework section 1.2.2, www.oasis.org/display/Main/Service+Component+Architecture+Specifications




- 安全性：客户端和服务器身份验证；授权；凭据映射；提供方和消费方机密性（加密）；提供方和消费方完整性（签名）
- 事务：托管事务（需要打开的事务）；事务性单向（消息在事务中发送且仅在事务提交后传递）
- 虚拟化：安全虚拟化（引用和服务使用 SSL 进行通信）
- 可靠性：至少一次消息传递；至多一次消息传递
- 生命周期：先启动服务（被引用的服务必须在引用组件启动前启动）；在反部署前准备（组件向管理员确认反部署的就绪状态）

策略意图在设计时与 SCA 元素关联（图 13-3）。每个策略意图都有一个唯一标识符，例如 scaext:clientAuthentication.basic。

通过将满足该意图的策略集与意图关联的同一元素关联来满足策略意图。每个策略集都有一个 provides 属性，用于列出该策略集满足的意图。例如，如果你查看清单 13-2，你会看到 provides 属性的值为 scaext:clientAuthentication.basic。

部署完成前必须满足策略意图。截至撰写本文时，满足意图的策略必须在设计时提供。计划在未来的 ActiveMatrix 版本中，在部署时可以实际关联策略集。

## 摘要

策略是一条规则，用于管控运行时行为的某些方面。策略集是策略的组，是策略管理的原子单元。某些策略集内置于 TIBCO ActiveMatrix Service Bus 中，称为嵌入式策略集。其他策略集由 XML 文件定义，称为外部策略集。这些外部策略集是可跨 ActiveMatrix 项目引用的资源。

策略集模板（或简称策略模板）是在应用前需要编辑的策略集。这些编辑通常涉及提供各种类型的值。随后，编辑后的策略集可在 ActiveMatrix 项目中用作外部策略集。

不同的策略集适用于不同类型的设计元素。每个策略集都会声明其适用的设计元素类型。这些声明使策略集能够应用于复合等复杂元素，并自动确定其适用的子元素。

策略在 ActiveMatrix 节点中强制执行。在每个节点中，每个组件、服务、引用和通信资源都有一个关联的逻辑策略执行点，访问控制和通信策略将在此处强制执行。

策略集与设计元素关联：组件、服务、引用和复合。目前，此关联在设计时完成。在未来版本中，将能够在部署时关联策略集。

访问 LDAP 等外部系统的策略需要特殊的 ActiveMatrix Service Bus 组件，称为治理应用程序，以中介外部系统交互。连接详细信息在共享资源模板中指定。当与策略关联的设计元素部署时，治理应用程序和共享资源也必须在同一节点上部署。

策略意图是关于所需策略的需求陈述。每个策略意图都有一个唯一标识符，每个策略集都列出了它将满足的意图。策略意图在设计时与设计元素关联。目前，相应的策略集也必须在设计时提供，但在未来版本中，将能够将策略集的提供推迟到部署时。

## 中介模式

我们将考虑的下一组设计模式涉及中介：在服务消费者和服务提供者之间插入一些简单的中间逻辑。顾名思义，中介活动会修改，但不会从根本上改变两个主要方之间的交互。典型的中介活动包括将一个接口映射到另一个接口、转换消息内容、路由请求和增强消息内容。

图 14-1 显示了我们将讨论的基本 ActiveMatrix 中介架构模式。在此模式中，中介者是一个 ActiveMatrix 复合，无论服务消费者和服务提供者位于 ActiveMatrix 内部还是环境外部均无关紧要。此模式存在一些变体，其中服务消费者和/或服务提供者也位于复合内部，但一旦理解了基本模式，这些变体就变得显而易见。

![](img/a5bd06048ef97205a9f6cf516fba3841_188_0.png)

### 直连映射

中介最简单的形式是将服务直连映射到引用（图 14-2）。此中介不涉及任何活动，仅涉及服务与引用之间的连接。此类中介的先决条件是，服务和引用的端口类型（接口）必须相同。

鉴于此映射的简单性，你可能会问为什么不能直接将复合的服务连接到其引用。答案是，SCA 组装模型不允许在复合内进行此类连接。提升的服务只能连接到复合内组件上的服务。同样，提升的引用只能连接到复合内组件上的引用。因此，需要一个组件来实现此映射。

任何 ActiveMatrix 实现类型理论上都可用于此目的，但有一种专门为此任务设计：中介实现类型。中介是一种轻量级（占用空间小、开销低）的实现类型，可轻松配置以执行最常见的中介活动——包括直连布线。图 14-3 显示了中介实现类型在复合中扮演此角色。

![](img/a5bd06048ef97205a9f6cf516fba3841_189_0.png)

图 14-2：直连架构模式

![](img/a5bd06048ef97205a9f6cf516fba3841_189_1.png)

图 14-3：复合中的中介实现类型

### 中介流程设计

查看中介实现类型的设计（图 14-4），你会发现输入、输出和故障流程有不同的视图。输入和输出流程正是你所期望的：直连线。中介输入直接映射到目标输入，目标输出直接映射到中介输出。

另一方面，故障流程暴露了中介的复杂性之一。故障可能由多种原因引起。对目标接口的调用可能会超时。目标接口可能会抛出一个

![](img/a5bd06048ef97205a9f6cf516fba3841_190_0.png)

(a) 输入流程

![](img/a5bd06048ef97205a9f6cf516fba3841_190_1.png)

(b) 输出流程

![](img/a5bd06048ef97205a9f6cf516fba3841_190_2.png)

(c) 故障流程

图 14-4：中介设计接口

未声明的故障，或抛出其接口显式声明的故障。中介流程本身中的任务（如其他流程路径中的某个映射！）可能会抛出故障，或者中介组件整体可能会抛出运行时故障。目前，请勿担心此处路径上的图标；这些将在适当的时候解释。

中介实现类型具有内置功能，用于处理所有这些变体。如果你为此或任何其他中介目的使用另一种实现类型，至少必须复制所有这些功能。这将需要大量的设计工作。这就是拥有中介实现类型的原因。

### 用例：访问控制

你可能会问自己，为什么要以这种方式将服务连接到引用，而不是让服务消费者直接访问服务提供者。答案是，服务和引用都是策略执行点。使用此模式可以在服务消费者和服务提供者之间的对话中插入访问控制策略。此外，它允许你向服务消费者隐藏实际的服务提供者接口。

### 用例：传输映射

当服务消费者和服务提供者希望为交换使用不同传输时，此模式也有用。双方使用相同的 SOAP 端口类型（接口）定义，但一方可能希望使用不同于另一方的传输。请记住，ActiveMatrix 提供三种 SOAP 传输：HTTP、JMS 和虚拟化。使用直连模式，提升的服务和提升的引用均可配置为提供不同的传输。当内部服务访问通过 JMS 或虚拟化传输提供，而外部暴露的服务通过 HTTP 提供时，这是一种常见情况。

这种情况的一种变体是，你希望通过两种不同的传输提供相同的服务（图 14-5）。在此，你有两个不同的提升服务，每个使用不同的传输，连接到同一个中介服务。中介设计完全相同——仅添加了额外的提升服务绑定。




## 内容转换

直通模式要求双方具有相同的逻辑接口，但预计接口不相同的各方仍然希望进行交互。数据转换架构模式（图 14-6）为这一问题提供了解决方案。数据转换组合中的一个组件正在提供数据转换。

同样，任何实现类型都可用于实现此组件，但为此目的使用 Mediation 实现类型尤其容易且高效。图 14-7 显示了一个中介流，其中数据转换活动已（字面意义上）拖放到两个服务操作之间的线上。窗口的下半部分显示了两个接口之间映射的拖放配置。输出方向和故障的映射以类似方式配置。

虽然 Mediation 实现类型灵活，但并不总是适合每个应用程序。当需要额外逻辑时，例如更新其他系统、调用打包库或执行复杂算法，其他实现类型可能更合适。例如，TIBCO ActiveMatrix BusinessWorks 提供了 Mediation 实现类型的设计便利性，并结合了广泛的通信和功能能力。如果要求超出 Mediation 的能力，其强大功能和灵活性值得优先考虑。

### 图 14-7：在中介流中配置数据转换

## 数据增强

有时您会发现，调用引用服务所需的信息不在入站请求中。您通常需要在外部系统中查找该额外信息，然后将其与传入信息结合起来以创建目标服务的请求。生成的架构模式如图 14-8 所示。

出于类似原因，处理响应和异常时也可能需要额外工作。完整过程如图 14-9 所示。

在 ActiveMatrix 中构建此组合将产生类似于图 14-10 的设计。

尽管任何实现类型都可能用于中介组件，但 Mediation 同样简化了实现，因为它为输入、输出和异常流提供了单独的配置。图 14-11 显示了输入流的示例实现。

### 图 14-10：数据增强组合

### 图 14-11：增强输入流实现

中介流设计界面提供了多种可用于获取增强信息的活动。这些包括：

- 对 SOAP 服务操作的调用
- 对数据库的 JDBC 查询
- 自定义 Java 任务

## 路由

在复杂环境中，可能存在多个服务实现，或两个提供基本相同功能的不同服务。在这种情况下，服务消费者的请求必须路由到适当的服务提供者。此架构模式如图 14-12 所示。

在 ActiveMatrix 中实现此组合时，结果将类似于图 14-13 所示的组合。

同样，任何 ActiveMatrix 实现类型都可用于路由器组件，但 Mediation 专为这种情况设计。图 14-14 显示了示例输入流。在此，事务根据是国内还是国外进行路由。美国事务路由到第二个服务，而所有其他事务路由到第三个服务。请注意，路由时通常需要转换。

中介流中有三种路由选项。基本 Route 活动允许您在一个或多个变量上定义简单条件。XPath Route 使您能够使用 XPath 表达式和更复杂的逻辑来确定选择。

第三个选项是动态路由，仅在使用 ActiveMatrix Virtualization 传输（图 14-15）时可用。它允许您计算即将调用的服务名称。假设您为每个外国国家都有一个服务，服务名为 Transaction.Country。您还希望能够动态添加新国家，而无需每次都重新设计中介流。在这种情况下，您会将“否则”情况的目标接口修改为动态服务引用。在“否则”路径中，您会添加 Set Dynamic Reference 活动来计算目标服务的名称。当然，您还希望为目标服务不存在的情况添加适当的故障处理程序。

### 图 14-14：路由输入流实现

### 图 14-15：动态路由

## 中介功能和限制

正如本章所阐述的，Mediation 实现类型具有一套广泛的功能，在实现中介模式时通常需要这些功能。其功能包括：

- 访问外部系统：SOAP 操作调用和 JDBC 数据库查询
- 创建日志条目
- 操作数据：XML 解析、呈现和验证
- 路由：基于 XPath 或其他条件，或动态设置引用目标
- 合成回复
- 管理请求和回复之间的上下文
- 抛出故障

Mediation 实现类型确实存在一些限制。其中最主要的是，它只能支持 In-Only 和 In-Out 交互模式。因此，使用 Out-Only 或 Out-In 模式需要使用另一种实现类型。

## 摘要

当需要在服务消费者和服务提供者之间插入逻辑时，需要中介。中介逻辑通常不会作为交互的一部分在其他系统中产生副作用更改。

最简单的 ActiveMatrix 中介模式是服务消费者和服务提供者之间的直通连接。这提供了更改传输并对交互应用访问控制策略的机会。直通中介要求消费者和提供者都具有相同的逻辑接口。Mediation 实现类型提供了此模式的最简单实现。

内容转换是另一种常见的中介要求。当服务消费者使用的接口与服务提供者的接口不同时，就会出现此要求。在这种情况下，输入和输出数据结构通常都需要映射，可能引发的异常也需要映射。Mediation 数据转换活动提供了一种简单的方法来满足此类要求。

数据增强是另一种常见要求。有时，服务消费者的数据（例如标识符）需要交叉引用以获取服务提供者所需的适当数据。在其他情况下，需要在外部系统中查找其他信息并将其添加到服务提供者输入中。Mediation SOAP 操作调用和 JDBC 查询活动为满足这些要求提供了便捷的方法。

当两个或多个服务提供者可以满足请求时，就会出现路由要求。在最简单的场景中，输入中包含足够的信息来确定哪个服务提供者应接收请求。在更复杂的场景中，可能需要在外部系统中查找以确定适当的接收者。Mediation Route、XPath Route 和 Set Dynamic Reference 活动提供了灵活的机制来实现路由。

Mediation 实现类型提供了中介通常所需的广泛功能。它提供易于配置的界面和高效的执行。但是，它只能参与 In-Only 和 In-Out 交互模式。Out-Only 和 Out-In 模式需要为中介角色使用其他实现类型。





## 第 15 章

## 系统访问模式

几乎可以肯定，无论你在 TIBCO ActiveMatrix Service Bus 中实现什么，都需要与外部系统进行交互。本章探讨了访问外部系统的不同方法。然后，它探讨了访问系统的实现选项，包括：

- 通过 ActiveMatrix 支持的协议进行直接交互（例如，SOAP 服务调用）
- 通过 ActiveMatrix 适配器进行间接交互
- 通过使用非 ActiveMatrix 支持协议的组件进行直接交互

## 访问外部系统的方法

访问外部系统通常有四种常用方法：

- 应用程序编程接口 (API) 交互
- 数据库交互
- 基于文件的交互
- 基于协议的交互

![](img/a5bd06048ef97205a9f6cf516fba3841_201_0.png)

图 15-1：外部系统交互

在考虑采用哪种方法时，您需要考虑该方法在入站（到外部系统）和出站（从外部系统）两个方向上的工作原理（图 15-1）。一个密切相关的问题是事件识别：识别应该触发交互的事件。以下各部分将从交互方向和事件识别两个方面探讨四种交互选项。

## 应用程序编程接口 (API) 交互

应用程序编程接口 (API) 是应用程序提供的一种编程语言接口，用于支持与该应用程序的交互。按定义，API 是以某种编程语言提供的。

API 提供了一种合理的方式来实现入站方向的交互。在设计 ActiveMatrix 组件时，您（a）识别出需要交互，（b）调用（直接或间接）外部系统提供的 API。

API 在出站方向上的效果不佳。让外部系统调用您的代码并非易事。这通常要求外部系统具有注册回调的机制，即当外部系统中发生特定事件时会被调用的代码片段。很少有系统具备这种能力。

## 数据库交互

许多应用程序都有用于存储信息的底层数据库。只要了解数据库架构，查询数据库并提取信息就很简单。此外，通过添加数据库触发器，您实际上可以识别数据库中是否发生了更改（即识别事件），并使用触发器提取和发布有关更改的信息。应用程序中几乎任何重要事件都会导致数据库更改，因此识别应用程序事件并发布出站通知表明这些事件已发生是一个相当简单的过程。

但是，在入站方向，数据库交互存在严重限制。一般来说，应用程序的业务逻辑要么在应用程序本身中，要么嵌入在数据库的存储过程中。通常不允许直接更改这些数据库。因此，数据库交互不提供良好的入站通信机制。

## 基于文件的交互

许多旧应用程序（以及一些新应用程序）都有生成和消耗文件的机制。在入站方向，应用程序通常会有定义明确的文件格式，您可以使用 ActiveMatrix 组件（直接或间接）创建该格式。此外，大多数应用程序都有相应的命令行接口，您可以调用该接口来促使应用程序消耗文件。

在出站方向，许多应用程序都有生成包含其信息提取内容的文件的能力。许多应用程序还具有可调用的命令行接口来生成此文件。但是，事件识别在出站方向仍然是一个问题。出站文件通常不是作为对事件的响应而生成的，而是作为对某些外部操作（例如，调用命令行实用程序）或计划活动的响应而生成的。在实践中，文件生成频率不高，不适合作为事件识别机制。

## 基于协议的交互

基于协议的交互在逻辑上是 API 与传输的组合。许多现代系统提供的 SOAP 接口是典型示例。

基于协议的交互往往具有与基于 API 的交互相同的限制：入站方向强，出站方向弱。大多数系统不具备让您注册基于协议的接口并在特定事件发生时由系统调用该接口的能力。

## 事件识别挑战

事件识别是与外部系统交互时的关键挑战。具有业务意义的事件通常会导致这些系统发生变化，识别这些变化是在事件发生时在其他地方触发活动的重要手段。在事件驱动的企业中，您希望能够在客户到达、创建新帐户、下订单或库存水平变化时触发活动。无法识别这些事件会使在其他地方触发工作变得非常困难。

事件识别的一个历史解决方案是系统之间的提取-转换-加载 (ETL) 交互。定期，一个系统会进行大量信息提取，随后将其转换并加载到第二个系统中。尽管某些源系统能够识别上次提取以来的变化，但其他系统只是提取所有内容，并将确定是否有任何变化的任务留给接收系统。

ETL 交互通常会移动大量信息（特别是当源系统未识别变化时）。处理大量信息成本高昂，因此 ETL 交互往往不频繁执行。结果可能是事件识别（和行动）延迟以及系统之间的数据不一致。

ETL 交互的替代方案是使用数据库触发器来启动系统之间的信息交换。数据库触发器识别变化并启动出站通信，该通信可以在其他地方触发工作。使用此方法，仅发布更改，并且发布的信息可以仅限于其他地方所需的内容。TIBCO ActiveMatrix Adapter for Database 提供了一种实现此类交互的简单方法。

反对使用数据库触发器的两个典型论点是效率以及需要修改数据库以插入触发器。这两点都可以轻松解决。

从效率角度来看，几乎可以肯定，通过数据库触发器传输单个记录所需的处理工作量，比通过 ETL 交互处理该记录所需的工作量更大。但是，触发器方法的峰值资源需求可能远低于 ETL 方法。换句话说，触发器方法所需的机器性能更少。为什么？因为触发器方法的工作量会随时间分散（通常——您需要针对您的情况验证这一点），而 ETL 交互则一次性完成。

至于修改数据库，许多数据库管理员不愿添加触发器，担心会影响性能。但是，如果您试图识别事件，还有什么替代方案？替代方案是查询大量记录以识别变化。此外，此查询需要定期重复，周期越长，识别事件的延迟就越大。在大多数情况下，使用数据库触发器对数据库的负担较小。

许多数据库供应商包含此类事件识别的基础架构，并使用“变更数据捕获 (Change Data Capture)”一词来标记这些功能。这些功能的概述可以在 Wikipedia 上找到。¹

## 结合 API 和数据库交互

结合 API 和数据库交互提供了一种与许多系统实现双向交互的有效方法。这两种方法互补：每种方法在另一种方法薄弱的方向上都很强。其理念是：在入站方向使用 API 方法，在出站方向使用数据库方法。

这种组合还具有一些协同效应。数据库方法需要了解数据库架构，而数据库架构通常是专有的且会发生变化。另一方面，API 倾向于公开支持的接口。您可以通过让触发器仅发布已更改记录的主键，然后使用公开支持的 API 检索其余信息并发布它，来减少架构依赖的风险。

但是，这种两步发布过程有一个小缺点：在最初发布键和随后调用 API 以检索其余信息之间存在时间延迟。如果在此期间数据库发生更改，API 调用将返回最新信息，而不是触发器被调用时存在的信息。尽管如此，该方法非常强大，实际上是许多 TIBCO ActiveMatrix 适配器用于商业系统的设计基础。

## 通过 ActiveMatrix 支持的协议进行直接交互

与使用 ActiveMatrix 支持的协议之一的外部系统进行交互很简单。有两种可能的



![](img/a5bd06048ef97205a9f6cf516fba3841_205_0.png)

图 15-2: 通过 ActiveMatrix 支持的协议进行系统发起的直接交互

patterns，具体取决于哪一方发起交互。图 15-2 显示了外部系统发起交互时的架构模式。这种模式通常出现于前端系统与用户或属于客户或业务合作伙伴的其他系统进行交互的情况。请注意，此模式要求外部系统识别触发事件并发起交互。

图 15-3 显示了当 ActiveMatrix 组件识别触发事件并发起交互时的架构模式。这种模式通常出现于外部系统是后台内部系统或外部客户/合作伙伴系统的情况。

可用于这些模式的协议如下：

- SOAP over HTTP
- SOAP over JMS
- XML over JMS

请注意，无法使用 SOAP over ActiveMatrix Virtualization，因为该协议仅可用于与 ActiveMatrix 托管的组件通信。

由于这些模式使用 ActiveMatrix 支持的协议，服务和引用均可用作访问控制策略的策略强制点。此外，ActiveMatrix 框架会收集每次交互的详细数据。这既能实现对交互的统计监控，也能实现故障的检测。

![](img/a5bd06048ef97205a9f6cf516fba3841_205_1.png)

图 15-3: 通过 ActiveMatrix 支持的协议进行 ActiveMatrix 发起的直接交互

## 通过 ActiveMatrix 适配器进行间接交互

虽然通过 ActiveMatrix 支持的协议与外部系统交互很方便，但许多外部系统不支持此类接口。不过，TIBCO 提供了多种适配器用于与外部系统交互。适配器是充当 ActiveMatrix 与外部系统之间中介的组件。它使用 ActiveMatrix 支持的协议之一与 ActiveMatrix 交互，并使用外部系统的原生接口之一与外部系统交互。通常，使用适配器所需的工作量远小于编写代码与系统交互。

所有 TIBCO 适配器均可作为独立进程运行。部分适配器还提供在 ActiveMatrix 节点内运行的选项。由此产生四种不同的架构模式。图 15-4 显示了外部系统作为交互发起方时可用的模式。除了简单的请求-响应交互外，这些模式对于系统记录宣布信息变更也非常有用。

图 15-5 显示了 ActiveMatrix 组件发起交互时可用的架构模式。

以下适配器可以托管在独立模式或旧版 TIBCO ActiveMatrix 2.x 环境中。大多数这些适配器将随着时间的推移在 3.x 环境中提供。

- TIBCO ActiveMatrix® Adapter for Database
- TIBCO ActiveMatrix® Adapter for Files (Unix/Win)
- TIBCO ActiveMatrix® Adapter for IBM i
- TIBCO ActiveMatrix® Adapter for Kenan BP

![](img/a5bd06048ef97205a9f6cf516fba3841_206_0.png)

图 15-4: 通过适配器进行系统发起的间接交互

![](img/a5bd06048ef97205a9f6cf516fba3841_207_0.png)

图 15-5: 通过适配器进行 ActiveMatrix 发起的间接交互

- TIBCO ActiveMatrix® Adapter for LDAP
- TIBCO ActiveMatrix® Adapter for Lotus Notes
- TIBCO ActiveMatrix® Adapter for PeopleSoft
- TIBCO ActiveMatrix® Adapter for SAP
- TIBCO ActiveMatrix® Adapter for Siebel
- TIBCO ActiveMatrix® Adapter for Tuxedo
- TIBCO ActiveMatrix® Adapter for WebSphere MQ

以下适配器只能在独立模式下运行。

- TIBCO® Adapter for CICS
- TIBCO® Adapter for Clarify
- TIBCO® Adapter for COM
- TIBCO® Adapter for CORBA
- TIBCO® Adapter for EJB
- TIBCO® Adapter for Files i5/OS
- TIBCO® Adapter for Files z/OS
- TIBCO® Adapter for Infornet
- TIBCO® Adapter for JDE OneWorld XE
- TIBCO® Adapter for Remedy
- TIBCO® Adapter for SWIFT
- TIBCO® Adapter for Teradata
- TIBCO® Adapter SDK：构建您自己的！

值得注意的是，最后一个适配器（即 Adapter SDK）实际上根本不是一个适配器，而是一个用于编写自定义适配器的软件开发工具包。它包含 TIBCO 用于编写其自身适配器的类库。使用这些类库可以简化接口的 Adapter-to-ActiveMatrix 侧实现过程，并构建出以与其他 TIBCO 独立适配器相同的方式进行部署、监控和管理的适配器。

最后，还应指出，其他组件也可以充当适配器。当 ActiveMatrix 通信与外部系统交互之间的映射不是一对一时，这种做法很合适。TIBCO ActiveMatrix BusinessWorks 常被用于此角色。

## 通过非 ActiveMatrix 支持的协议进行直接交互

第三类交互模式涉及直接交互，但使用的协议未由 SCA 服务和引用表示。图 15-6 显示了外部系统发起交互时的架构模式。当使用 ActiveMatrix WebApp 实现类型且外部系统（在此情况下为浏览器）正在与 WebApp 上的 HTTP 接口交互时，这是一种常见模式。

图 15-7 显示了交互由 ActiveMatrix 组件发起时的架构模式。当外部系统是数据库且 ActiveMatrix 组件通过 JDBC 访问数据库时，这是一种常见模式。

虽然简单，但通过非 ActiveMatrix 协议进行直接交互存在局限性。除少数显著例外（例如，WebApp 实现类型上的 HTTP 接口）外，大多数此类接口不能作为策略强制点，且 ActiveMatrix 不会收集有关这些接口使用情况的数据。

![](img/a5bd06048ef97205a9f6cf516fba3841_208_0.png)

图 15-6: 通过非 ActiveMatrix 协议进行系统发起的直接交互

![](img/a5bd06048ef97205a9f6cf516fba3841_209_0.png)

图 15-7: 通过非 ActiveMatrix 协议进行 ActiveMatrix 发起的直接交互

## 一般注意事项

每种交互模式都有其优势和劣势，且各有适用场景。以下是几点需要考虑的事项：

- 经验法则是，尽量减少解决方案中的活动部件数量是良好实践。这一考量倾向于直接交互模式。
- 如果单个外部系统需要两种类型的交互（系统发起和 ActiveMatrix 发起），则在两个方向上使用相同类型的模式会使设计和管理更简单。在许多情况下，这一考量倾向于使用适配器。
- 使用 ActiveMatrix 支持的协议既提供了策略强制点，也提供了收集接口使用数据的基础设施。

## 数据库交互

与数据库交互是常见需求。对此交互有两种现成选项：通过 JDBC 进行直接交互和通过 Database 适配器进行间接交互。每种模式都有适当的用途。

通过 JDBC 进行直接访问通常在 ActiveMatrix 组件在某种意义上是数据库（或其中至少部分信息）的“所有者”时适用。在这种情况下，交互仅单向发生，且始终由 ActiveMatrix 组件发起交互。当此策略与 BusinessWorks 实现类型（其带有现成配置的 JDBC 活动）结合使用时尤其有效。然而，当 ActiveMatrix 组件需要了解由其他来源引起的数据库变更时，此选项不适用。





当 ActiveMatrix 组件需要获悉数据库变更时，通常会通过数据库适配器进行间接访问。配置适配器会在数据库中放置触发器，以便在发生数据库变更时启动交互。然而，这种策略确实涉及使用一个额外的组件（即适配器）及其接口。

## 文件交互

与文件交互有两种常见选项：使用 BusinessWorks 实现类型直接与文件系统交互，以及使用文件适配器。同样，各有其适用场景。

使用 BusinessWorks 进行直接交互提供双向交互能力。BusinessWorks 可以检测文件的变更（创建和修改），并响应启动各种活动。它还可以与其他活动协调文件的创建、更新、重命名和移动。

文件适配器提供类似的功能。在出站方向（从外部系统），它可以检测文件的创建和修改，并在处理后可选择重命名或移动它们。在入站方向，它可以创建和追加文件，并可选择调用命令行可执行文件以触发系统对文件的消费。

BusinessWorks 与文件适配器之间存在一些功能差异。虽然 BusinessWorks 通常提供更简单的解决方案，但其解析能力不如文件适配器丰富。它在可处理的文件大小方面也存在限制，而文件适配器可以处理任意大小的文件。

## 摘要

与外部系统的交互取决于这些系统提供的接口。用于此类交互的四种常见机制是：应用程序编程接口 (API)、数据库、文件和协议。

API 对于入站交互很有用，但很少有系统提供回调以允许系统调用外部代码。许多应用程序都有底层数据库，这些数据库提供了另一种交互机制。数据库在出站方向通常效果较好，因为从数据库提取数据很简单（前提是你知道架构）。然而，在入站方向，绕过应用程序逻辑直接更新数据库通常是不可接受的。

许多系统既能生成文件也能消费文件。对于这些系统，基于文件的交互可以是一种良好的机制。

协议在逻辑上是与传输绑定的 API，并且具有相同的局限性。协议在入站方向通常能提供良好的机制，但在出站方向几乎没有或没有能力。

系统交互中最大的挑战之一是识别系统内的事件——即你希望触发出站通信的事件。Database 适配器为事件识别提供了一种便捷机制，在数据库中放置触发器以启动数据库变更的发布。

API 和数据库机制可以有效结合，以提供双向良好的系统交互：各自在对方薄弱的地方具有优势。这种组合为许多 TIBCO 适配器提供了架构基础。

在 ActiveMatrix 组件与外部系统之间的交互方面，存在三种主要设计模式：

- 通过 ActiveMatrix 支持的协议进行直接交互，例如通过 HTTP 或 JMS 的 SOAP，以及通过 JMS 的 XML
- 通过 TIBCO 适配器进行间接交互
- 通过 ActiveMatrix 不支持的协议进行直接交互，例如 HTTP 和 JDBC

在数据库和文件交互方面，各有两种可行策略。对于数据库，你可以使用 JDBC 直接与数据库交互，也可以使用数据库适配器。对于文件，你可以直接与文件系统交互，也可以使用文件适配器。在这两种情况下，TIBCO ActiveMatrix BusinessWorks 实现类型都能使直接交互易于实现。

## 双方协调模式

一旦双方开始相互通信，通常的下一个挑战就是协调他们的活动。协调定义了一个组件中某项活动的执行与另一个组件中另一项活动的执行之间的关系。你协调活动的方式既影响正常行为，也影响检测流程中故障的能力。就故障检测而言，你想知道哪一方（如果有的话）处于检测故障的位置，以及他们如何知道发生了故障。

本章探讨了一些可用于协调双方活动的设计模式，下一章将探讨这些模式如何推广到三方或多方。本章讨论的模式有：

- 发送即遗忘
- 请求-响应
- 委派
- 带确认的委派
- 分布式事务
- 第三方流程协调器

## 发送即遗忘协调

最简单的协调模式是发送即遗忘（图 16-1）。在这种模式中，一方只是向另一方发送一条消息，没有其他通信。请注意，可以使用 In-Out 或 Out-In 交互模式来实现这种协调。

发送即遗忘的优点是实现简单。其缺点是双方都无法知道交互是否成功。发送方不知道接收方是否收到消息或采取了适当操作。接收方不知道是否发送了消息。使用这种模式，故障检测是不可能的。改进通信通道的服务质量并不能改善故障检测——它只能降低故障发生的可能性。

这种模式可以使用任何 ActiveMatrix 支持的协议来实现：SOAP In-Only（任何传输），以及通过 JMS 的 XML In-Only 或 Out-Only。基于文件的交互也遵循这种模式，电子邮件和任何其他形式的单向消息传递也是如此。许多 TIBCO 适配器交互也是发送即遗忘。

尽管这种模式有局限性，但仍可以使用它来实现相对健壮的业务流程。考虑通过邮寄支付账单的过程。你通过邮件收到账单——一种单向通信。你通过同一单向服务支付账单。然而，该业务流程对故障具有容忍度。如果出于任何原因（账单丢失、未能支付或付款丢失），你的账单未能支付，则逾期金额将简单地添加到下个月的账单中。

![](img/a5bd06048ef97205a9f6cf516fba3841_213_0.png)

图 16-1：发送即遗忘协调

## 请求-响应协调

在请求-响应协调的同步变体中（图 16-2），服务消费者向服务提供者发送请求并等待响应。使用这种模式，收到响应表示请求的状态：要么服务提供者执行了所需服务，要么它失败了。

然而，这种交互中存在第三种可能的结果：没有响应。如果没有服务等级协议 (SLA) 指定预期响应的时间范围，则没有响应在故障检测方面是含糊不清的。服务消费者无法对流程状态得出任何结论。但是，有了 SLA，情况就变得清晰：在指定的时间范围内，没有响应是可以接受的；超过该时间范围，则存在问题。因此，在任何请求-响应交互中，为服务提供者建立响应时间 SLA 变得至关重要。

尽管请求-响应协调模式（建立了响应时间 SLA）可以检测故障，但在所有情况下它都无法提供足够的信息来确定故障的性质。例如，请求丢失、服务提供者未能完成请求或响应丢失，都会导致相同的症状：没有响应。

同步模式可以使用任何 ActiveMatrix 支持的协议来实现：SOAP In-Out（任何传输），以及通过 JMS 的 XML In-Out 或 Out-In。JDBC 交互遵循这种模式，HTTP、CORBA、COM 和 JRMI 交互也是如此。某些 TIBCO 适配器交互也是请求-响应。

![](img/a5bd06048ef97205a9f6cf516fba3841_214_0.png)

图 16-2：同步请求-响应协调





此模式的异步变体也是可能的，但可选协议有限（有关 In-Out 交互模式异步变体的讨论，请参见第 11 章）。异步设计复杂得多，通常仅在执行服务的时间足够长，以至于服务消费者不切实际地等待完成时才会采用。

## 委派

存在这样的情况：执行服务所需的时间长到使得服务消费者不切实际地等待响应。与此同时，您可能希望确保服务提供者已收到请求并同意执行服务。这就是委派模式（图 16-3）的目的。

在此模式中，服务提供者确实会回复服务消费者，但回复仅表示请求已收到，并且服务提供者承诺将在将来的某个时间点执行所请求的服务。

![](img/a5bd06048ef97205a9f6cf516fba3841_215_0.png)

图 16-3：委派模式

请注意，这比仅确认已收到请求要强一些：服务提供者应尽职调查，以一种方式记录请求，确保服务提供者不会丢失它。大概也有义务确保待处理的请求不会被忽略。在此模式中，实际结果通常会发送给第三方，而不是返回给服务消费者。

此模式可视为请求-回复模式（用于接收请求并返回承诺）和发送并忘记模式（用于执行服务并交付结果）的组合。其故障检测能力正好反映了这一点。假设存在一项管理承诺返回的响应时间服务级别协议，服务消费者有能力确定服务提供者是否同意执行工作。但是，超过这一点后，无法进行故障检测。

## 带确认的委派

带确认的委派模式将委派扩展为包括向服务消费者的最终异步响应（图 16-4）。添加此反馈（假设也为此设置了响应时间 SLA）现在使服务消费者能够验证工作是否已正确执行——但不一定能确定结果是否已正确交付。

此模式有几种值得描述的变体。图 16-4 中所示的变体使用发送并忘记来交付服务结果。因此，向服务消费者的最终确认仅表示结果已发送——而不是已接收。在另一种变体中，工作结果被发送回服务消费者，并同时作为确认。在这种情况下，服务消费者可以确定整个过程是否成功完成。在第三种变体中，服务结果仍然发送给第三方，但第三方交互使用请求-回复。再次，服务消费者现在可以确定整个过程是否成功结束。

此模式的一个挑战是向服务消费者异步交付确认的机制。理想情况下，这是一个

![](img/a5bd06048ef97205a9f6cf516fba3841_217_0.png)

仅输出（Out-Only）交互，初始请求包含应发送确认的目标。然而，这将 ActiveMatrix 传输选择限制为基于 JMS 的 XML，或要求使用非 ActiveMatrix 支持的协议，例如电子邮件。

或者，确认可以作为仅输入（In-Only）事务交付。然而，这要求服务提供者被设计为调用服务消费者提供的特定接口。换句话说，服务提供者是为特定服务消费者定制的。如果要求所有服务消费者都具有相同的逻辑接口（即相同的逻辑 WSDL），这里可以实现一定的灵活性。在这种情况下，可以使用带有动态路由的中介流（图 14-15）来返回确认。

## 分布式事务

事务的目的是提供全有或全无的行为：要么所有参与者执行其操作，要么没有一个参与者执行其操作。事务需要一个管理器来管理事务的执行。取决于实现选择，管理器角色可以由事务参与者之一扮演，也可以由第三方扮演。管理器通过某些协议与参与者交互，例如 Open Group 的 XA 标准。

## 二阶段提交

实现分布式事务的标准方法是使用二阶段提交协议（图 16-5），XA 标准是主要示例之一。事务由应用程序（使用 XA 术语）启动。在示例中，第一方扮演应用程序的角色。此时，事务管理器为事务发出一个标识符，该标识符贯穿与事务相关的所有后续交互。参与事务的各方（XA 资源管理器）分别由应用程序指示执行其操作，并各自向事务管理器注册。请注意，在此示例中，第一方也扮演资源管理器的角色。资源管理器此时不会使其工作结果可见。

当所有操作都已完成时，应用程序告诉事务管理器提交事务。事务管理器现在分两个阶段与事务参与者（XA 资源管理器）交互。在第一阶段，每一方被要求投票决定是否应提交事务。假设所有方都投票赞成，然后要求每一方使其更改永久且可见。如果有人投票反对，则要求所有方回滚事务。

一方成为 XA 协议中的参与者（资源管理器）并非易事。每个参与者必须能够在逻辑上完成工作，而不使结果可见或永久。当一方投票赞成时，它有义务为其最终提交所需的信息制作稳定（即持久）记录，同样不使结果可见。

这种复杂性的后果是，实际上，很少有系统能够参与二阶段提交事务，

![](img/a5bd06048ef97205a9f6cf516fba3841_219_0.png)

图 16-5：二阶段提交协议简化示例

数据库是最常见的。这本身就限制了二阶段提交协议的可用性。在撰写本文时，只有部署在同一节点上的交互式 ActiveMatrix 组件组合才能分组到一个事务中。

与此同时，这并不妨碍单个组件扮演应用程序的角色，并可能同时扮演资源管理器的角色。TIBCO ActiveMatrix BusinessWorks 非常适合此角色。它包括一个 XA 事务管理器和许多活动（包括 JDBC 数据库交互以及 JMS 消息的发送和接收），这些活动可以是事务参与者。这使 BusinessWorks 能够扮演应用程序、资源管理器和事务管理器的角色。它还可以与外部 XA 事务管理器协同工作。

## 消息传递和事务

事务内消息发送和接收的协调需要仔细考虑。以非事务方式发送消息，在事务回滚时不会撤回该消息。同样，以非事务方式接收消息，即使事务回滚，也会消耗该消息。TIBCO ActiveMatrix BusinessWorks 允许您将消息发送和接收作为事务的一部分。对于消息发送，消息被交给 EMS 服务器，但在事务提交之前不会释放用于交付。事务回滚或失败（例如事务中途重启 BW 引擎）将导致消息在未交付的情况下被删除。对于消息接收，消息接收确认在事务提交之前不会提供给 EMS 服务器。事务回滚或失败将导致消息重新交付给下一个合格的接收者。

就目前而言，当涉及消息传递时，事务边界的范围不超出消息服务器。特别是，作为事务一部分发送的消息的接收方的活动不在事务范围内。因此，您的设计必须考虑到这一点。值得注意的是，TIBCO ActiveMatrix Policy Framework（在第 13 章中讨论）和 WS-AtomicTransaction 等新兴公共标准正在开始为以这种方式扩展事务奠定基础，但在大多数情况下，此类事务今天并不实用。

## 分布式事务限制

事务的全有或全无行为也存在一些限制：

- 所有方都必须正常运行，事务（因此业务流程）才能继续。如果任何一方不可用（系统宕机、网络问题等），则什么都不会发生。对于许多业务流程，这不是所需的行为。

- 协议不涉及事务失败时该怎么办：事务管理器只是通知应用程序



的失败。随后，由应用程序来决定下一步该怎么做。

- 事务涉及的资源在事务期间被锁定。这限制了其仅适用于短期事务。

## 第三方流程协调器

在两阶段提交事务中，应用程序（XA 术语）发起事务，发起事务操作的执行（直接或间接），提交事务，并必须处理失败事务的后果。实际上，它正在编排事务参与者的活动并协调他们的工作。但是，流程协调器（图 16-6）的角色不一定需要使用两阶段提交事务。流程协调器可以使用这里描述的任何协调技术来编排业务流程参与者的活动。

由于流程协调器不受限于使用任何特定的协调技术，它可以应用任何适合当前情况的技术。这可以包括使用补偿事务（下一节将讨论），甚至在主业务流程无法正常执行时实施替代业务流程。

流程协调器在业务流程中的角色与任何参与者一样重要。因此，在定义解决方案架构时，必须明确扮演此角色的参与者。流程协调器至少必须出现在架构模式中，以及流程到该模式的映射中。流程协调器的活动出现在流程模型中也是常见的。

![](img/a5bd06048ef97205a9f6cf516fba3841_221_0.png)

图 16-6：流程协调器

TIBCO 有三款产品旨在扮演流程协调器的角色。TIBCO ActiveMatrix BusinessWorks 提供了一种实现短期自动化流程的简单方法。TIBCO ActiveMatrix BPM 提供了管理通常涉及人员和系统的更长期、更复杂流程的能力。TIBCO BusinessEvents 提供了实现如此复杂的流程的能力，这些流程只能由一组规则有效地表征。

## 补偿事务

补偿事务是两阶段提交事务的一种强大且有用的替代方案。补偿事务在不修改先前操作的前提下，撤销其净效果。例如，当您退货获得贷项时，初始销售事务不会被删除或修改。相反，第二笔事务会向您的账户贷记等额金额。该贷项即为补偿事务。

## 使用补偿事务模拟两阶段提交

当由流程协调器使用时，补偿事务提供了一种模拟两阶段提交事务行为的方法（图 16-7）。流程协调器要求每个参与者执行其所需的活动。请注意，这些活动实际上已被执行，结果立即可见。如果所有活动都成功（并且您需要使用适当的协调模式来确保可以检测故障），则工作已完成。但是，如果任何一方未能执行其活动，流程协调器随后会告诉其他参与者（那些报告成功的参与者）执行其补偿事务。这实际上为您提供了两阶段提交的回滚。

![](img/a5bd06048ef97205a9f6cf516fba3841_223_0.png)

图 16-7：使用补偿事务模拟两阶段提交

## 补偿事务的优势与局限性

补偿事务的优势在于，当事务成功完成时，它们几乎不带来任何开销。只有在一方未能成功执行其分配的任务时，才会进行额外工作。相比之下，无论两阶段提交事务是否成功，都会增加开销。

补偿事务还有一个显著的局限性：某些活动没有补偿事务。一旦打印了一页，就很难把墨迹从纸上弄回去。尽管如此，如果只有一个活动没有补偿事务，仍然可以模拟两阶段提交事务（图 16-8）。诀窍是将没有补偿事务的活动留到最后。如果所有其他活动都成功，则尝试执行没有补偿事务的活动。如果失败，则为其他活动执行补偿事务。

![](img/a5bd06048ef97205a9f6cf516fba3841_224_0.png)

图 16-8：应对没有补偿事务的活动

## 总结

协调定义了活动的执行与其他活动的执行之间的关系。有许多模式可用于此目的。这些模式在检测流程中故障的能力方面有所不同。

发送即忘是最简单的协调形式，但它无法检测任何形式的故障。请求-响应可以检测故障，但明确解释没有响应的情况需要响应时间服务级别协议（SLA）。

委托使用请求-响应来返回在稍后某个时间点执行服务的承诺，并对流程的其余部分使用发送即忘。它可以检测做出承诺时的故障，但不能检测随后的工作执行情况。带确认的委托添加了最终的异步确认，表明工作已完成。它将故障检测扩展到整个流程，前提是中间交互使用了适当的协调模式。

分布式事务正式化了各方之间为实现全有或全无行为所需的对话：要么所有各方都成功完成工作，要么不执行任何工作。但是，它们没有提供描述事务失败时应发生什么的机制。将流程协调器加入其中，为额外的协调逻辑提供了一个归宿，该逻辑可以使用补偿事务来模拟分布式事务的行为。某些活动没有补偿事务。尽管如此，可以将这些活动之一通过将其留到最后来纳入模拟的分布式事务中。

## 多方协调模式

上一章的双方协调模式推广到涉及三方或更多方的情况。本章探讨了其中四种推广，并对多方情况下的数据验证和故障检测提出了一些看法。本章讨论的模式包括：

- 多方发送即忘
- 多方请求-响应
- 多方带确认的委托

上一章中的其他三种协调模式——委托、分布式事务和第三方流程协调器——也扩展到多方。但是，上一章中对这些模式的讨论，加上本章的额外讨论，足以涵盖其多方扩展。因此，本章不再进一步讨论这些模式。

### 多方发送即忘

多方发送即忘模式（图 17-1）大致就是您所期望的那样。当服务提供者将其服务结果发送给第三方时，通常会出现这种模式。通常，服务结果的到达也充当第三方执行某项工作的触发器（隐式请求）。

与它的双方版本类似，多方发送即忘模式实现简单（因此成本低廉），但它在流程的任何地方都不提供故障检测。

![](img/a5bd06048ef97205a9f6cf516fba3841_227_0.png)

图 17-1：多方发送即忘

### 多方请求-响应

同步请求-响应的多方扩展如图 17-2 所示。这种扩展，如同它的双方版本一样，在故障检测方面非常可靠——同样，前提是需要响应时间服务级别协议。该模式



![](img/a5bd06048ef97205a9f6cf516fba3841_228_0.png)

## 图 17-2：同步多方请求-回复

也会延长服务消费者等待回复的时间，因为交换的每一层都会增加延迟。此外，每个等待回复的参与者都会占用资源。当请求量大，且/或嵌套深时，由此产生的资源消耗可能是设计中的一个重要因素，应仔细考虑。

## 带确认的多方委托

正如两方带确认委托模式有几种变体一样，多方模式也是如此。图 17-3 显示了一种变体，其中向第三方的交接被视为提供服务的一部分，而第三方结果的最终交接则通过“发后即忘”完成。

除了交付第三方结果之外，该模式可以检测过程中的任何故障。故障检测可以通过以请求-回复或其他故障检测模式交付第三方结果来进一步加强。

![](img/a5bd06048ef97205a9f6cf516fba3841_229_0.png)

该模式相对于多方请求-回复的主要优势在于，在执行工作期间，服务消费者和中间方的资源不会被占用。缺点是最终的确认是异步交付的，导致设计更加复杂（参见前一章中关于两方请求-回复模式的讨论）。

## 数据验证

在分布式解决方案中，一个常见的要求是必须在过程中的某个点检查信息的有效性。此类要求引出两个问题：需要哪种验证？验证应在哪里进行？

## 验证类型

验证可以从简单的语法检查到对数据的复杂分析，涵盖各种情况。一些最常见的技术如下：

- 语法验证：检查所提供信息的格式。对于 XML，该过程涉及根据其定义架构验证 XML。
- 自一致性检查：将数据元素相互比较以检查逻辑一致性。例如，订单上的请求交货日期是否在订单下单日期或之后？
- 外部引用检查：确定数据是否与某个系统中保存的信息相符。提供的 customerID 是否与客户数据库中的某个 ID 匹配？

## 验证位置影响协调模式选择

观察图 17-4 中的示例，在此过程中，初始服务请求中的信息可能在多个点进行验证。设计问题是：验证的最佳位置在哪里？

一个经验法则是尽可能靠近信息的源头进行验证。这是因为越靠近源头，纠正信息通常就越容易。基于此

![](img/a5bd06048ef97205a9f6cf516fba3841_230_0.png)

图 17-4：前后对话中可能的验证点

准则，图 17-4 示例中理想的验证位置是在前端系统本身，这很可能是用户界面。在那里，可以检测错误并立即提示用户更正错误。

次佳方案是让服务提供者验证传入服务请求中的信息。但是，一个问题立即出现：由于这是一种“发后即忘”交互，没有可用的机制来纠正无效输入。如果你想在这里修复问题，需要设计一个次要过程，用于识别、更正和重新提交无效输入。这个恢复过程可能和主流过程一样复杂！

另一种替代方案是将“发后即忘”交互替换为请求-回复或委托模式。这将为前端系统提示用户更正无效信息提供机会。虽然不如最初捕获错误那么简单，但比设计次要过程要简单。

这里有必要就使用 SOAP 故障发表一下看法。经验法则：如果你是在为异常设计，不要使用 SOAP 故障来返回它。相反，应设计返回数据结构以表示正常预期的数据和可能出现的替代结果。原因是处理 SOAP 故障通常会中断接收故障的组件的进程流。这使得该组件通过采取一些行动然后恢复进程变得非常复杂。

类似的考虑也适用于将验证放在后端系统中。“发后即忘”同样需要一个次要过程来恢复，而将其替换为多方请求-回复或多方委托模式，则使前端系统能够更正原始输入。

验证位置的决定也在一定程度上取决于所执行验证的性质。语法验证和自一致性检查通常可以在任何地方执行。例如，始终验证 XML 结构（无论组件是创建它还是接收它）是良好的做法。

另一方面，外部引用检查需要访问外部数据。在示例中，如果后端系统是数据的所有者，那么此验证可以轻松地在后端系统中执行。如果你想在服务或前端系统中执行该检查，后端系统将不得不提供另一个接口来访问数据（或者，执行实际验证）。

出于这个原因，当业务流程要求外部引用检查时，良好的做法是在进程模型中，以及最重要的是，在将该模型映射到架构模式时，明确对其进行建模。

## 多方故障检测

协调模式的选择直接影响解决方案检测业务流程中故障的能力。结论：如果无法检测，你就无能为力！

“发后即忘”模式没有提供检测故障的机会。请求-回复提供两种形式的故障检测：明确指示存在问题的回复，以及在响应时间 SLA 过期后没有收到回复。委托可以检测工作交接中的故障，但不能检测服务后续执行中的故障。添加确认可以实现对工作执行故障的检测。根据所使用的协调模式，它还可能能够检测工作结果交付中的问题。

分布式事务可以检测事务执行中的故障，但不能检测其他故障。进程协调器可以检测流程中任何位置的问题，前提是它在与流程参与者交互时，也使用适当的协调模式。

## 添加反馈以改进故障检测

在流程中添加反馈可以大大改进故障检测。考虑图 17-5 所示的流程。这本质上是一种多方“发后即忘”模式，只有一个补充：流程中的最后一个参与者向第一个参与者发送确认，确认工作已执行。这立即使第一个参与者能够检测流程中任何位置的故障（第三方工作结果交付可能除外，具体取决于为此使用的协调模式）。

这里的含义是，你可以通过有选择地添加反馈，大大改进任何流程的故障检测。

![](img/a5bd06048ef97205a9f6cf516fba3841_233_0.png)

图 17-5：添加反馈以改进故障检测

## 第三方进程监控

检测故障的另一种方法是添加进程监视器（图 17-6）。监视器捕获在流程各个点生成的事件，并使用它们来确定是否

![](img/a5bd06048ef97205a9f6cf516fba3841_233_1.png)

图 17-6：第三方进程监控





该进程正在正常执行。TIBCO BusinessEvents 非常适合承担此监控角色。

## 评估用于故障检测的架构

如果您已按所述方式将业务流程映射到架构模式，那么评估架构以进行故障检测就是一个简单直接的过程。对于每个参与者（泳道），请问自己：如果该参与者失败，会产生什么影响？哪个其他参与者（如果有）会注意到，症状又是什么？然后对每个交互提出同样的问题：影响是什么？哪些参与者（如果有）会注意到，症状又是什么？

执行此分析时，您会观察到一个有趣的现象。许多不同的故障通常会导致少量症状。查看图 17-5，服务提供方、第三方接收方、服务请求、服务结果或确认的丢失都会导致相同的症状——服务消费方不会收到确认。这使得服务消费方能够检测流程中任何位置的故障，尽管它不提供足够的信息来确定问题的性质。

最后，您应该考虑检测到故障的组件应如何处理这些信息。您很可能希望将这些信息记录在日志文件中，但没有人会知道发生了错误。最佳做法是宣布故障的存在，以便至少有人意识到存在问题。这样做需要了解您组织的运维团队以及可用于向其通报问题的机制。

## 摘要

双方协调模式以一致的方式扩展到多方交互。多方发送即忘模式很简单，但同样没有提供故障检测的机会。多方请求-响应模式可以检测所有故障，但长响应时间和高请求量会占用大量资源。带确认的多方委派模式在执行工作期间不会占用资源，但仍提供与多方请求-响应模式相同的故障检测级别。

数据验证是分布式设计中的一个重要考虑因素。可能需要不同类型的验证，包括语法检查、自一致性检查和外部引用检查。数据验证的位置会影响从验证失败中恢复流程的难易程度。协调模式的选择会影响恢复的难易程度。

故障检测是另一个重要考虑因素，同样受协调模式选择的影响。向流程添加反馈可以大大改善故障检测。通过考虑单个流程参与者和通信的丢失，然后确定剩余参与者（如果有）是否处于检测流程失败的位置，可以轻松评估架构的故障检测能力。

# 第四部分

## 构建解决方案

## 服务

服务和面向服务的架构是广泛且备受讨论的话题。本章涉及一些要点，探讨服务的概念以及为什么服务比传统实现成本更高。鉴于创建服务需要投资，本章探讨了服务何时有意义并能带来投资回报的条件。

### 传统方法

服务是具有标准化（抽象）接口的可重用功能单元。如果没有服务，如图 18-1(a) 所示，希望使用某些功能的组件会以多种方式与该功能的提供方绑定。它与提供方的技术绑定。如果该功能是 COBOL 大型机事务，那么使用该功能的组件需要知道如何调用 COBOL 大型机事务。如果该功能是一段 Java 代码，那么使用该功能的组件需要知道如何调用它。

除了技术依赖之外，传统的使用组件还需要理解使用原生接口所需的数据结构的语义。例如，如果组件正在使用 SAP 的 BAPI 接口，设计师最好理解 IDOC 数据结构的结构和组织。

与原生操作语义也存在类似的绑定。例如，使用 BAPI 接口在 SAP 中下订单需要两个

![](img/a5bd06048ef97205a9f6cf516fba3841_239_0.png)

操作：第一个操作接收订单并将其放入暂存表；第二个操作从另一个表中检索结果。此外，在调用第一个操作后需要等待一段时间，然后才能期望通过第二个操作找到结果。

### 面向服务架构（SOA）方法

服务为该接口带来了一定程度的标准化。几乎总是希望标准化访问技术，以便无论服务提供方运行在大型机、Unix 机器、Windows 机器还是其他平台上，都能从服务消费方所运行的任何平台访问该接口。平台中立性通过使用平台无关标准实现，而这些标准的平台特定实现通常是获取的。

除了标准化访问技术之外，您可能希望也可能不希望标准化数据语义和操作语义。与通常需要获取的访问技术不同，标准化的数据结构和操作（少数例外情况除外）通常需要经过工程设计和实现。这需要投资，因此每个服务都需要做出投资决策，以判断标准化数据和操作语义的成本是否合理。并且，不同服务的决策可以不同，这完全合适。

### 标准化数据语义：通用数据模型

关于标准化数据语义的争论，实际上是关于是否应为服务消费方和服务提供方之间交换的信息创建通用数据模型的决策。争论通常归结为确定有多少方将使用生成的数据模型。如果只有两方参与（一个服务消费方和一个服务提供方），通常设计一个对双方都陌生的数据结构几乎没有好处。另一方面，如果有三方或更多方参与，经过良好工程设计的数据结构可以在很大程度上简化各方之间的信息交换。

### 标准化操作语义

标准化操作语义意味着定义对服务提供方和消费方都有意义的操作。使用前面的 SAP 示例，从服务消费方的角度来看，定义一个下订单操作可能有意义，从而隐藏与 SAP 之间的底层两个交互。

然而，标准化操作语义（如同标准化数据语义一样）需要工程工作。如果只有两方参与，可能难以证明投资的合理性。但是，当有三方或更多方参与时，投资通常是合理的。

### 服务的优势

如果您查阅围绕 SOA 和服务的大量文献，将会遇到四个常被引用的优势：

- 平台中立性：无论服务消费方和服务提供方位于何种平台，它们都可以互操作。

- 隔离性：服务消费方和服务提供方的实现由服务接口隔离。这种隔离允许各自独立演进，缩小（从而降低）需要变更的项目范围（及成本）。

- 重用性：对于每个新的服务消费方，无需为服务功能构建新接口，而是可以使用现有的服务操作。这避免了开发工作，降低成本并缩短进度。

- 灵活性：服务可以以新颖且独特的方式组合，以创建新的业务流程。这实际上是重用的延伸，预期收益主要是缩短实现新流程所需的时间。

### 大多数 SOA 优势都需要服务接口稳定性

值得注意的是，四个常被引用的 SOA 优势中有三个源自单一属性：接口稳定性。隔离性、重用性和灵活性都假设服务接口不会改变，或者至少不会经常改变。

这一观察很重要，因为您不会白白获得接口稳定性。您获得的稳定性水平反映了您在分析服务将如何使用时所投入的工作量。

接口稳定性是相对的。您永远无法获得完美的服务：您既无法承担追求完美所需的时间，也无法承担所需的工作量。好消息是，您不需要完美——您只需要接口的变化速度比其两侧的实现慢即可。

话虽如此，您必须为接口的变化做计划。从实际意义上讲，这意味着您需要能够同时部署同一接口的两个或多个版本。这将使服务消费方能够在一段时间内迁移到新版本。替代方案是“大爆炸”式的同时升级服务及其消费者，这是一个昂贵且风险高的提议，应坚决避免。

### 服务在哪些情况下有意义？

构建服务需要投资。必须投入时间和精力来打造一个随时间保持相对稳定的接口。必须准备文档以帮助首次用户理解



服务的用途及其使用方法。必须建立查找合适服务的机制。由于更多组件将依赖于该服务，将需要更高级别的测试。所有这些都需要时间和精力。

出于本次讨论的目的，那些碰巧使用提供平台中立性的技术但不追求接口稳定性的点对点接口将不被视为服务。非服务的常见示例是使用 JMS 传输在一对应用程序之间移动特定于应用程序的数据结构。

认识到构建服务需要投资，这引发了这样一个问题：何时这样的投资是合理的，也就是说，何时会有投资回报。两组情况是回报的指标。第一种情况出现时，有两个或更多不同的服务功能消费者（图 18-2）。在这里，服务投资的回报来自避免为额外客户端构建额外接口的需求。相反，现有的服务接口被重复使用。在实践中，随着为触达客户和业务伙伴而添加新渠道，这种情况经常出现。

提供投资回报的另一种模式是存在两个或更多提供基本相同功能的服务提供者（图 18-3）。这种情况经常是由于合并和收购而产生的。这里的回报是向客户端隐藏在特定情况下确定使用哪个服务提供者所需的逻辑。这允许该逻辑演变（当信息和责任从一个提供者迁移到另一个提供者时），而不会影响客户端。

结合这两种模式，提供服务投资回报（ROI）的一般模式如图 18-4 所示。在统计客户端和提供者时，请务必考虑未来计划。今天您可能只有一个客户端和一个提供者。然而，在不久的将来，您可能计划添加一个新客户端

![](img/a5bd06048ef97205a9f6cf516fba3841_242_0.png)

### 图 18-2：多个服务客户端

![](img/a5bd06048ef97205a9f6cf516fba3841_243_0.png)

### 图 18-3：多个服务提供者

![](img/a5bd06048ef97205a9f6cf516fba3841_243_1.png)

### 图 18-4：提供服务 ROI 的一般模式

（新渠道），或者您可能计划用另一个提供者替换当前的提供者。还要将重大修改视为新系统。这些情况也证明开发服务的投资是合理的。

## 服务粒度

服务的粒度——即每个服务操作封装的工作量——是在概念化服务时的一个重要考虑因素。请记住，服务通常在另一个操作系统进程中运行，并可能在另一台机器上运行。这意味着调用服务涉及一些开销。因此，您希望确保与服务执行的工作相比，这种开销相对较小。例如，将算术运算（加法、减法、乘法和除法）抽象为服务是没有意义的：调用每个操作的开销将远远超过执行该操作的计算成本。

另一方面，服务中封装的功能越多，服务操作就越专业化。高度专业化的操作不太可能被重复使用。因此，在概念化您的服务时，您需要取得平衡——足够大以至于可以忽略开销，又足够小以至于可以被重复使用。

## 摘要

服务为服务消费者和服务提供者之间的接口带来了一定程度的抽象。几乎总是，这意味着标准化交互的技术，以便服务消费者和服务提供者可以无论运行在哪个平台上都能进行通信。实现此目的的技术通常由企业获取。

此外，您可能希望标准化数据和操作语义。与获取的访问技术标准化不同，标准化数据和操作语义通常需要企业投入工程工作。换句话说，必须进行投资。

面向服务架构通常被归因于四种常见的好处：平台中立性、服务消费者和提供者的隔离、服务重用，以及从现有服务构建新业务流程的灵活性。隔离、重用和灵活性都取决于服务接口的相对稳定性。

实现接口稳定性需要在其概念化上进行投资。当接口被重用或存在多个服务提供者时，这项投资就会产生回报。还需要考虑服务操作的粒度。如果执行的工作量很小，调用服务的开销就不合理。如果操作中封装了大量工作，它往往会变得非常专业化，因此不太可能被重用。

## 解决方案

解决方案提供满足业务需求并为企业创造价值的手段。本书整体关注解决方案的架构，本章探讨将已涵盖的材料应用于解决方案架构。

为了便于讨论，我们将使用两个示例。一个是基于第 4 章讨论的查询参考架构查询图书数据库。这个示例足够简单，不需要太多解释。另一个是验证个人在特定日期是否属于医疗计划成员的服务。这个示例要复杂得多，需要一些解释。

### 解决方案架构

解决方案架构阐述了解决方案的结构和组织。其主要元素与任何架构相同：进程模型、架构模式以及进程模型到架构模式的映射。

解决方案架构识别项目影响的业务流程，并定义其在解决方案中的结构。它识别参与者（包括人员和系统），并通过架构模式定义他们将如何组织以及如何相互通信。最后，解决方案架构定义业务流程如何映射到架构模式中的参与者，详细说明参与者的角色和职责。

此时，让我们来看看我们其中一个示例——成员验证服务的解决方案架构。

## 成员验证服务

### 成员验证服务需求

在医疗保健领域，有时需要确定特定个人在特定日期是否受特定医疗计划的覆盖。这可能发生在处理医疗索赔期间，或者当医疗保健提供者在执行服务之前需要确定个人是否当前受保时。

成员验证服务将由 Nouveau Health Care 提供，该企业既是医疗计划发行人（即保险公司），也是其他医疗计划发行人的行政处理机构。

该服务将提供给多方：企业内部的索赔处理人员、企业外部的索赔处理人员以及医疗保健提供者。内部访问将通过带有 JMS 传输的 SOAP 提供，外部访问通过带有 HTTP 传输的 SOAP 提供。使用该服务的各方必须提供凭据并经过身份验证和授权。该服务必须支持多种类型的凭据，包括用户 ID/密码对和数字证书。

成员验证服务在其接口中提供单个操作（图 19-1）。该操作的输入包括关于医疗计划发行人、计划本身、正在检查其成员资格的成员以及正在请求验证覆盖的服务日期的标识信息。该操作通过指示成员标识符是否已找到与指示的医疗计划关联，以及计划中的成员资格在指定日期是否有效来响应。

该服务旨在围绕现有的成员验证功能进行封装。因此，该服务必须能够与多个后端系统交互。其中一些系统位于 Nouveau Health Care 本地。其他系统属于第三方业务合作伙伴，Nouveau 为其充当行政处理中心。





![](img/a5bd06048ef97205a9f6cf516fba3841_248_0.png)

本地系统是将通过 JDBC 访问的数据库。存在多个此类系统，每个系统支持一组不同的健康计划。其中一个外部系统已经被识别，并将通过 SOAP over HTTP 接口访问。其他系统目前尚未识别，但必须为未来某个时间点纳入这些系统做出准备。尽管未来接口的细节尚未定义，但应假设 ValidateMembershipRequest 的信息内容足以支持交互。访问所有后端系统都需要用于身份验证和授权的凭据。凭据将是用户 ID/密码或数字证书。

## 成员验证解决方案架构

在成员验证示例中，只有一个业务流程：验证成员（图 19-2）。该流程非常简单直接。它接收查询信息，并使用服务维护的交叉引用表，确定请求应指向的后端系统。然后，它根据后端系统的要求重新格式化请求，提交后端查询，并获得答案。随后，答案将转换为服务指定的格式并返回。

请注意，该流程还指示如果发生异常时应如何处理。这定义了针对问题的业务流程响应。在此示例中，业务流程响应仅是简单地宣布出了问题。然而，在许多业务流程中，当特定问题出现时，预期会采取替代行动方案。将这些作为流程定义的一部分予以捕获非常重要。

![](img/a5bd06048ef97205a9f6cf516fba3841_249_0.png)

## 图 19-2：验证成员流程

服务的架构模式如图 19-3 所示。服务消费者将使用 SOAP 与服务进行交互，传输方式可以是 JMS 或 HTTP。服务以多种方式与后端系统交互。本地系统是将通过 JDBC 访问的数据库。目前已定义的合作伙伴系统具有一个使用 HTTP 作为传输方式的 SOAP 接口。其他合作伙伴系统尚未定义，但服务架构应设计为能够轻松容纳新的后端交互。

将流程映射到架构模式的过程如图 19-4 所示。在定义此映射时，做出了三项重要的设计决策。其一是，从服务消费者到发行系统再返回的整个交互将遵循第 17 章中描述的多方请求-响应模式。其二是，发行系统交叉引用将作为成员验证服务的一部分。其三是，服务内部引发的任何异常都将导致返回 SOAP 故障。

![](img/a5bd06048ef97205a9f6cf516fba3841_250_0.png)

## 图 19-3：成员验证架构模式

| 服务消费者 | 成员验证服务 | 发行系统 |
| :--- | :--- | :--- |
| 提交成员验证请求 | 确定用于回答查询的发行方 | 发行系统交叉引用 |
| | 将请求转换为发行方格式并提交 | 执行查询并返回答案 |
| | 等待答案 | |
| 等待响应 | 将答案转换为标准格式并返回 | |
| | 返回 SOAP 故障 | 任何异常 |

## 图 19-4：成员验证流程-模式映射

## 细化

当然，解决方案架构并非完整的解决方案。为了获得可工作的解决方案，必须添加大量细节。但与此同时，添加细节不应改变架构。这就提出了如何在添加细节的同时，确保不改变架构的问题。答案是使用细化过程。

细化意味着在不改变结构的前提下添加细节。将此概念一致地应用于三种架构视角，可确保架构本身不被改变。进而，这确保了应用于架构的任何推理和分析对完成的解决方案仍然有效。

在现实中，并非总是可以通过细化来完成解决方案的实现。实现过程中可能会出现架构未考虑的问题，需要修改架构才能解决。当出现此类情况时，应将问题提交给架构师，并让架构师确定对架构的适当修改。这样做很重要，因为如果没有完整的架构视角，这些修改可能会产生无法预见的后果。

### 流程模型细化

细化流程模型会向单个活动添加内部细节，但不会改变活动的原始结构。图 19-5 展示了一个架构流程模型及其实现中的适当细化。活动 B 已添加内部结构，但该活动仍在活动 A 之后，并且无论在活动内部采取哪条路径，都会被活动 C 所继承。

流程细化最常见的违规情况通常源于未在流程模型中指定处理方式的异常。此时，重要的是重新让架构师介入（其可能反过来回到业务方）来确定针对异常的适当业务流程响应。

### 架构模式细化

细化架构模式会向架构模式的元素添加内部细节，但不会改变原始结构。图 19-6 再次审视了第 3 章中讨论的 ATM 示例。它假设原始架构规范仅指示将有一个 ATM 系统，并未指定该系统的内部结构。用于实现的细化表明，ATM 系统包含两种类型的组件：ATM 机和 ATM 服务器。ATM 机与 ATM 服务器交互，而 ATM 服务器又与银行服务器交互。

架构模式细化禁止添加不是现有元素子组件的组件。例如，您不能将其他系统添加为 ATM 系统的用户——这将是架构变更。同样，您不能添加另一个通信通道，例如人员手机与 ATM 系统之间的蓝牙连接。这也将是架构变更。

![](img/a5bd06048ef97205a9f6cf516fba3841_252_0.png)

## 图 19-5：流程细化示例

![](img/a5bd06048ef97205a9f6cf516fba3841_253_0.png)

### 映射细化

如我们在第 3 章中所述，在创建流程模型与架构模式之间的映射过程中，会做出许多设计决策。因此，在此处同样应用细化概念非常重要，以便这些设计决策背后的推理仍然有效。

图 19-7 显示了架构早期阶段 ATM 示例的映射，此时 ATM 系统没有子结构。

图 19-8 显示了 ATM 系统结构细化以纳入 ATM 机和 ATM 服务器子结构后的映射。请注意，尽管原始 ATM 系统活动中的一些仅被分配给了 ATM 机或 ATM 服务器，但其他活动已被分解。这种分解要求子活动之间进行交互，从而需要 ATM 机与 ATM 服务器之间的通信。

| 客户 | ATM 系统 | 银行系统 |
|---|---|---|
| 插入卡并输入 PIN | 显示交易选项 | |
| 选择提取现金 | 提示输入金额 | |
| 输入金额 | 确定银行并提交发放授权请求 | 识别客户、识别账户、授权发放 |
| | 获批？是，发放现金 | |
| 取走现金 | 报告资金已发放 | 更新账户余额 |
| | 打印收据并返还 ATM 卡 | |
| 取走卡和收据 | | |

## 图 19-7：细化前的流程-模式映射

此分解的一个关键要素是，从客户和银行系统的角度来看，没有任何变化。尽管 ATM 系统被分解，但它们的交互保持不变。这是映射细化的核心要求。





## 作为整体解决方案的参考架构

在定义解决方案时，利用参考架构有两种可能的方法。一种是当参考架构涵盖整个解决方案时发生。另一种（将在下一节中讨论）是当参考架构仅代表解决方案的一部分时发生。

当参考架构涵盖整个解决方案时，解决方案可以完全通过细化过程从参考架构开发而来。请考虑第4章中讨论过的查询参考架构。让我们来看看如何构建一个基于作者姓名查找图书的查询。

## 进程模型细化

将查询参考架构进程模型细化为特定的图书查询相对简单（图19-9）。大部分细化工作涉及使术语特定于查询类型。

也许进程细化中最有趣的方面是详细说明查询结果。图19-10显示了细化后的结果。

![](img/a5bd06048ef97205a9f6cf516fba3841_256_0.png)

### 图 19-9：细化查询进程模型

![](img/a5bd06048ef97205a9f6cf516fba3841_256_1.png)

### 图 19-10：细化查询结果

## 架构模式细化

对查询的架构模式进行细化再次增加了细节（参见图19-11）。支持的浏览器是Internet Explorer 8版本和Firefox。应用服务器将是WebSphere服务器。该服务将被称为图书搜索服务，后端系统将是Oracle数据库。

## 映射细化

查询示例的映射细化也很简单。参考架构映射如图19-12所示（这实际上是图4-4的副本，此处重复以方便参考）。

细化后的映射如图19-13所示。

这个特定示例的显著之处在于，从参考架构构建解决方案时没有变化。这实际上是个好消息——这意味着在应用参考架构时不需要做出重大设计决策。所有决策都已经做出。从项目角度来看，结果是降低成本并加快完成时间。从企业角度来看，结果是在多个项目中一致实施经过深思熟虑的设计。在创建参考架构方面的前期投资有值得的回报。

![](img/a5bd06048ef97205a9f6cf516fba3841_257_0.png)

### 图 19-11：细化架构模式

| 人员 | 浏览器 | 应用服务器 | 服务提供者 | 后端系统 |
|---|---|---|---|---|
| | 显示选项 | | | |
| 选择查询 | 提示输入查询参数 | | | |
| 输入数据 | 提交查询请求 | 调用查询服务 | 查询后端系统 | |
| | | | | 返回请求的信息 |
| 读取结果 | 显示结果 | 格式化结果以供显示 | 返回查询结果 | |

### 图 19-12：参考架构映射

| 客户：人员 | 浏览器 | 企业网站：WebSphere | 图书搜索服务：TIBCO BusinessWorks | 图书数据库 |
|---|---|---|---|---|
| | 显示选项 | | | |
| 选择按作者搜索图书 | 提示输入作者姓名 | | | |
| 输入作者姓名 | 提交按作者搜索图书请求 | 在图书服务上调用按作者搜索图书操作 | 执行JDBC查询 | |
| | | | | 执行JDBC查询 |
| 读取结果 | 显示结果 | 格式化结果以供显示 | 返回查询结果 | |

### 图 19-13：细化后的解决方案映射

## 作为解决方案片段的参考架构

当参考架构被用作解决方案的一部分时，就会出现应用参考架构的另一种场景。让我们以这种方式来看看成员验证服务的细化。

## 架构模式细化

图19-14显示了成员验证服务的一种可能细化。所提议的细化使用一个包含两个组件的ActiveMatrix复合体：一个用于路由的中介流和一个用于访问本地数据库的BusinessWorks进程。

这种细化采用了前几章中的多个参考架构。由中介流提供的验证成员服务接口，已使用两种不同的传输方式提升了两次。这是第14章中直通映射模式的传输映射用例的细化。提升的服务为访问控制策略提供了适当的策略执行点（第13章）。

将中介流用作路由器是第14章路由模式的细化。使用BusinessWorks访问本地数据库是第15章中通过BusinessWorks发起交互的非ActiveMatrix支持协议的ActiveMatrix发起的直接交互的细化。对合作伙伴系统的直接访问是同一章中通过ActiveMatrix支持协议的直接交互的一个实例。

将服务的细化结构插入初始架构模式，得到了图19-15的细化架构模式。这是对原始模式的严格细化。没有新的设计元素或通信通道。请注意，此架构可以轻松扩展以容纳其他后端系统：中介流可以轻松修改为通过直接交互或使用适配器路由到其他系统。

## 映射细化

原始架构中提供的映射对后端系统来说是通用的。随着服务结构的细化，现在需要在每种情况下具体说明映射细节。图19-16显示了后端系统为本地数据库时的映射。在这里，数据库访问组件（BusinessWorks）具有与整体服务相同的接口，请求转换为数据库查询的操作在此组件内进行。

图19-17显示了后端系统为合作伙伴系统时的映射。它具有自己的SOAP over HTTP接口，转换和调用活动由中介组件执行。

### 图 19-14：应用参考架构后的成员验证服务

class Membership Validation Service : Membership Validation Service

*ActiveMembership Composite : Membership Validation Composite

SOAP/JMS
SOAP/HTTP

Validate Membership Service Interface
*ActiveMembership Mediator : Membership Validation Router

Validate Membership Interface
ActiveMembership BusinessWorks Interface
*Local Issuer Database Access
JDBC

Partner Service Reference

![](img/a5bd06048ef97205a9f6cf516fba3841_261_0.png)

### 图 19-15：细化的成员验证架构模式

| 服务消费者 | 成员验证路由器 | 本地发行商数据库访问 | 会员数据库 |
|---|---|---|---|
| 提交成员验证请求 | 确定回答查询的发行商 | 将请求转换为发行商格式并提交 | 执行查询并返回答案 |
| 等待响应 | 转发响应 | 等待答案<br>将答案转换为标准格式并通知 | |

### 图 19-16：细化映射—本地数据库变体





| 服务消费者 | 成员资格验证服务 | 合作伙伴系统 |
|---|---|---|
| | 成员资格验证路由器 | |
| 提交成员资格验证请求 | 确定响应查询的发行方 | |
| | 将请求转换为发行方格式并提交 | 执行查询并返回答案 |
| | 等待答复 | |
| 等待响应 | 将答复转换为标准格式并返回 | |

图 19-17：细化映射——合作伙伴变体

## 摘要

解决方案架构定义了解决方案的结构和组织。它呈现与任何架构相同的三种视图：进程模型、架构模式和进程模式映射。

要获得完整的解决方案，必须向解决方案架构添加大量细节。为了保持定义架构时所用推理的有效性，实施必须通过细化过程进行。细化在不改变结构的前提下添加细节。这是通过在进程模型中的活动和架构模式中的参与者上添加子结构来实现的。这些细化还需要对映射进行细化。

参考架构可以以两种方式用于解决方案的创建。当参考架构涵盖解决方案的整个范围时，解决方案可以完全通过细化过程从参考架构构建而来。当参考架构仅涵盖解决方案的一部分时，对参考架构的细化将产生解决方案的一部分。

本书中介绍的大多数参考架构旨在作为解决方案的一部分使用。本章中的成员资格验证服务示例包含多个此类参考架构使用的示例。

## 超越基础

尽管本书涵盖了大量材料，但在构建解决方案方面，它只是皮毛。本书的主要重点在于理解架构以及可用于解决方案的架构构建块。

### 回顾

探索始于考察项目设计的重点如何从系统中心演变为流程中心。设计的范围也更大，包括人员和系统：即总体架构。探索了三种重要的架构视图：进程模型、架构模式和进程模式映射。参考架构被探索为抽象架构，为通用问题提供通用解决方案。

确定了架构作为开发过程中必要活动的需求。提出了信息，表明架构活动可以将项目持续时间缩短多达 25%。探索了项目架构师和企业架构师的角色，强调了企业角色在指导多个项目汇聚于单一连贯架构方面的重要性。

介绍了通常用于分布式解决方案的主要 TIBCO 产品概述。介绍了 TIBCO Enterprise Message Service、TIBCO ActiveMatrix 产品套件和 TIBCO BusinessEvents 的架构亮点，以及基于这些产品构建的解决方案的典型生命周期。还包括了 SCA 表示法的概述，该表示法用作 TIBCO ActiveMatrix Service Bus 中的设计接口。

探索了一系列设计模式，涵盖多种主题：双方交互、策略、中介、系统访问、双方协调和多方协调。介绍了服务的简要概述。

探索以考察如何将这些信息应用于构建解决方案而结束。细化概念被引入为一种在不从根本上改变架构的情况下向架构添加细节的过程。概述了将参考架构应用于构建解决方案的两种不同方法，并通过多个示例进行了说明。

## 展望

本书中的材料为基于 TIBCO 产品构建的解决方案提供了共同基础。重点主要在于组合少量组件，以解决与组件交互、访问系统和协调其活动相关的常见问题。观察现实世界中的解决方案，这些仅仅是构建块。还有更多内容有待探索。

为此，本书只是旨在探索更全面解决方案的一系列图书中的第一本。Addison-Wesley 系列中计划的图书包括：

- 使用 TIBCO 构建复合应用程序和服务的架构
- 使用 TIBCO 构建 BPM 解决方案的架构
- 使用 TIBCO 构建复杂事件处理解决方案的架构

请留意它们！

## 索引

### A

- 抽象。参见参考架构
- 访问控制
- 面向切面设计注意事项，141–143
- 通过 ActiveMatrix 支持的协议进行直接交互，178
- 其中的策略强制点，78–79, 148
- 使用服务进行标准化，212
- 直通映射中介模式，164
- 意外架构，7
- ActiveMatrix 适配器，178–179
- ActiveMatrix 复合实现类型，76
- ActiveMatrix 主机
- 管理组织，84–86
- 架构模式，88–89
- 配置文件夹，87
- 使用 TIBCO 配置工具创建，86–87
- 文件夹，87
- 概述，80
- 物理环境，83–84
- 仅与之配合使用的 SOAP ActiveMatrix 虚拟化，178
- 解决方案生命周期，88–91
- ActiveMatrix 节点
- 在其上部署 SCA 设计，91–96
- 在其中强制执行策略，148, 159
- 示例，78–79
- 内部结构，74–75
- 在逻辑环境中，83–84
- 概述，78
- 在物理环境中，83–84
- 作为服务总线元素，80
- ActiveMatrix 策略框架访问外部系统，150–153
- 访问 LDAP，153–157
- 方法，143–144
- 面向切面设计，141–143
- 将策略集与设计元素关联，148–150
- 策略适用性，148
- 策略强制点，148
- 策略意图，157–158
- 策略集模板，146–148
- 策略集，144–146
- 摘要回顾，158–159
- ActiveMatrix 虚拟化传输，123
- 活动
- ATM 取现流程示例，21–22
- 并行实现，23–24
- 进程模式映射，18–19
- 通过进程模型构建结构，13–16
- 适配器绑定类型，77
- 适配器 SDK，TIBCO®，180–181
- 适配器。参见 TIBCO ActiveMatrix 适配器
- 添加资源对话框，LDAP 中的策略，155–156
- 管理
- 用于管理的独立 EMS 工具，69
- 使用管理员。参见 TIBCO ActiveMatrix® 管理员
- 通知，在面向切面设计中，142
- 敏捷开发过程，37
- AMX 主机。参见 ActiveMatrix 主机
- 公告
- 桥接交付语义，137–138
- Out-Only 消息模式，120–121
- 请求与公告，133
- 主题交付语义，137
- API（应用程序编程接口）
- 访问外部系统，174
- 与数据库交互结合，177
- 应用程序，两阶段提交事务，191–193
- 应用程序
- 策略，148
- 参考架构，32–33
- 架构师
- 架构，7
- 保持全局视角，11
- 项目与企业，7–8
- 架构师，角色
- 避免警察式方法，40
- 业务流程和组织孤岛，35–36
- 创建架构步骤，38–39
- 开发过程，36–37
- 企业架构师，47–49
- 远景的重要性，50–51
- 改进项目进度，42–44
- 集成测试步骤，42
- 项目架构师，44–46
- 项目章程，40–42
- 摘要回顾，51–52
- 架构，方面
- 架构模式，17–18
- ATM 架构示例，20–25
- 带服务的 ATM 架构示例，25–26
- 概述，13
- 进程模型，13–16
- 进程模式映射，18–19
- 关注架构的原因，19–20
- 摘要回顾，26–27
- 架构概念
- 架构师。参见架构师
- 业务流程管理，5–6
- 协作业务流程设计重点，5
- 面向服务架构设计重点，3–5
- 摘要回顾，8
- 过去的系统中心设计重点，3–4
- 架构模式
- 访问外部系统，151
- ActiveMatrix 管理，88–89
- 数据增强，166–167
- 数据转换，165–166
- 通过 ActiveMatrix 支持的协议进行直接交互，178
- 评估故障检测，207–208
- 中介，161
- Mediatrix 发布-订阅验证服务，222
- 组播消息传递，69–71
- 概述，17–18
- 进程模式映射。参见映射，进程模式
- 发布-订阅，134–135
- 参考，31–33
- 用作整个解决方案的参考架构，230
- 用作解决方案片段的参考架构，232
- 路由，168–169
- 草图，13–14
- 解决方案架构，219, 224–226
- 直通映射，162
- 系统发起的通过非 ActiveMatrix 协议的直接交互，181–182
- 系统发起的通过适配器的间接交互，179
- TIBCO ActiveMatrix®，74–78
- TIBCO BusinessEvents 部署，111
- TIBCO BusinessEvents® 生命周期，113
- 双方交互，119
- 为什么你应该关心，19–20
- 架构，解决方案。参见解决方案架构
- 架构步骤，37–39
- 架构远景，企业架构师，47
- 面向切面设计，141–143
- 带确认的异步委托模式，189–190
- 异步入-出消息模式，125–127
- 异步出-入消息模式，130–131





### A
- 异步请求-答复协调，188
- ATM（自动柜员机）
  - 架构示例
  - 架构模式，20-21
  - 架构模式细化，224-226
  - 面向切面设计，141-142
  - 定义，20
  - 细化后的进程-模式映射，226-228
  - 与服务，25-26
  - 取现进程模型，21-24
  - 取现进程-模式映射，24-25
- 身份验证
  - ATM取现进程示例，21-22
  - EMS支持JAAS，72
  - 服务总线策略模板，147
  - 使用策略，144
- 授权
  - ATM取现进程示例，21-22
  - 拨付，24-25
  - EMS支持JAAS和JACI，72
  - 服务总线策略模板，147
  - 使用策略，144
- 自动柜员机。参见ATM（自动柜员机）架构示例
- 汽车召回通知示例，Out-In模式，121

### B
- 后端系统
  - 在架构步骤中，38-39
  - 在其中放置验证，204
- 《敏捷与纪律的平衡：困惑者指南》（Boehm和Turner），37
- 基本路由，调解流，169
- 行为，在设计中用于解决关注点，142
- 绑定类型，77, 80
- BPM（业务流程管理）。另见TIBCO ActiveMatrix® BPM
  - 业务流程和组织孤岛，35-36
  - 设计重点，5-6
  - TIBCO产品套件用于，64-65
- BPM复合体，TIBCO ActiveMatrix® BPM，98
- 故障检测，多方
  - 添加反馈以改进，205
  - 协调模式，205-208
  - 带确认的委托模式，201-202
  - 评估架构，207-208
  - 请求-答复确认模式，200-201
  - 第三方进程监控用于，206-207
- 故障检测，双方
  - 补偿事务，195
  - 可委托模式，189
  - 不可变与发送即忘协调，186
  - 概述，185
  - 请求-答复确认模式，187
- 桥语义，事件驱动交互模式，137-138
- 基于浏览器的界面，TIBCO ActiveMatrix® BPM，97
- 业务期望，项目章程，40-42
- 业务流程管理。参见BPM（业务流程管理）；TIBCO ActiveMatrix® BPM
- 业务流程
  - 在架构步骤中，38-39
  - 协作，5
  - 在解决方案架构中识别，219
  - 成员验证解决方案架构，221-222
  - 组织孤岛与，35-36
  - 项目架构师职责，45
  - 项目章程量化其中的风险，41-42
  - 总体架构范围，9-11
  - TIBCO产品套件用于，64
- Business Studio。参见TIBCO Business Studio

### C
- Business Works。参见TIBCO ActiveMatrix® BusinessWorks™
- BusinessEvents。参见TIBCO BusinessEvents™
- BWSE（TIBCO Business Works™服务引擎），76
- C++实现类型已定义，75
  - TIBCO ActiveMatrix®服务网格与，81-82
  - TIBCO支持，56
- C编程语言，EMS客户端库用于，68-69
- C#编程语言，EMS客户端库用于，66-69
- 类别，服务总线策略模板，147-148
- 中央管理服务器，69
- 变更数据捕获，177
- 更改订单状态进程模型，15-16
  - 进程模型映射，18
- 检查点，异步In-Out模式，125-126
- 云平台，TIBCO产品套件用于，64
- COBOL，EMS客户端库用于，68-69
- 协作业务流程，5-6
- 结合API和数据库交互，177
- 架构愿景沟通，50-51
  - TIBCO架构基础，63
- 补偿事务，195-197
- 复杂复合体，SCA，59-60, 94-96
- 复杂设计，与企业架构师，49
- 复杂事件处理，Business Events基本解决方案中的角色，106
  - 在其中捕获技术事件，138
  - 定义，65
  - 事件通道，104-105
  - 信息提取、缓存和持久性，103
  - 概述，101-102
  - 查询，105
  - 规则和决策，105
  - 状态机建模，103-104
  - 可视化，105
- 组件类型，SCA，58-59
- 组件
  - 管理员，86
  - SCA
    - 在ActiveMatrix节点上部署SCA设计，91-94
    - 概述，55-56
    - 带引用，57-58
    - 服务，56-57
    - 总结回顾，60
  - TIBCO ActiveMatrix® BPM，98
  - TIBCO Enterprise Message Service™，67-69
- 复合体，SCA
  - ActiveMatrix复合体实现类型，76
  - 带断言策略集，154-155
  - BPM解决，98
  - 复杂，59-60
  - 包含的组件，55-56
  - 中的调解流，162
  - 带提升服务，56-57
  - 总结回顾，60
- TIBCO ActiveMatrix产品套件用于，64-65
- 关注点
  - 面向切面设计解决，141-142
  - 服务总线策略解决，143-144
- 配置文件夹，ActiveMatrix，86-87
- 内容转换，调解，165-166, 171
- 常规传递，TIBCO Enterprise Message Service™，69-70
- 协调模式
  - 多方，参见多方协调模式
  - 双方，参见双方协调模式
- 成本，项目业务期望，41
- 凭证映射，服务总线策略模板用于，148

### D
- 凭证服务器密钥库，管理员，86
- 凭证，ATM取现进程，21-22
- 横切关注点，在面向切面设计中，141-142
- DAA（分布式应用存档），89-90, 151
- 数据增强，调解，166-168, 171-172
- 数据转换调解流，165-166
- 数据验证，多方协调模式，202-205
- 数据库管理员，86
  - 使用其实现两阶段提交事务，191
- 数据库适配器，176, 182-183
- 数据库交互系统，174-175
  - 访问外部系统，174-175
  - 结合API交互与，177
  - 针对的策略，182-183
- 数据库触发器，174, 176-177
- 委托模式，双方协调，188-189, 198
- 带确认的委托模式
  - 多方，201-202
  - 双方，189-190
- 业务流程管理设计，5-6
  - 协作业务流程的，5
  - 面向服务架构的，3-5
  - 系统中心，3-4
  - 为什么你应该关心架构，19-20
- 设计模式，TIBCO ActiveMatrix基本交互。参见交互模式
  - 事件驱动交互。参见事件驱动交互模式
  - 调解。参见调解模式
  - 概述，117
  - 策略框架。参见ActiveMatrix策略框架
  - 系统访问。参见系统访问模式
  - 双方协调。参见双方协调模式
- 开发流程，36-37
- 与数据库直接交互，182-183
  - 与文件，183
  - 通过ActiveMatrix支持的协议，178
  - 通过非ActiveMatrix支持的协议，181-182
- 导演角色，BusinessEvents，106-107
- 拨付授权，进程-模式映射，24-25
- 分布式应用存档（DAA），89-90, 151
- 分布式系统，TIBCO产品用于，63
- 分布式事务
  - 局限性，193-194
  - 消息传递与，193
  - 概述，190-191
  - 总结回顾，198
  - 两阶段提交协议，191-193
- 文档
  - 优势，27
  - 项目架构职责，45
  - 参考架构优势，33
- 动态路由，调解流，169-170

### E
- 电子邮件，In-Only模式，120
- EJB绑定类型，77
- EJBs（Enterprise JavaBeans），77
- EMS（Enterprise Message Service）。参见TIBCO Enterprise Message Service™（EMS）
- EMS服务器
  - ActiveMatrix架构模式，88-89
  - 管理，69, 86
  - 与之交互的EMS客户端库，68-69
  - 概述，67-68
  - 作为服务总线元素，80
- 端到端业务流程，由项目架构师定义，45
- 企业架构师
  - 概述，7-8
  - 职责，47-49
  - 角色，44
- Enterprise Java beans（EJBs），77
- Enterprise Message Service。参见TIBCO Enterprise Message Service™（EMS）
- 环境，TIBCO ActiveMatrix®，82-84
- ETL（提取-转换-加载）交互，176
- 事件收集器，TIBCO ActiveMatrix® BPM，97
- 事件驱动交互模式
  - 桥语义，137-138
  - 定义，134-135
  - 其他事件来源，139
  - 概述，133-134
  - 发布-订阅架构模式，134-135
  - 队列语义，135-136
  - 总结回顾，139
  - 主题语义，137
- 事件。参见TIBCO BusinessEvents™
- 演进策略，企业架构师定义，47-48
- 执行环境，AMX，89
- 外部引用检查，数据验证，203-205
- 访问外部系统
  - API交互，174
  - 结合API和数据库交互用于，177
  - 数据库交互，174-175
  - 通过ActiveMatrix支持的协议直接交互，177-178
  - 事件识别挑战，175-177
  - 基于文件的交互，175
  - 通过ActiveMatrix适配器间接交互，179-181
  - 概述，173-174
  - 针对的策略，150-153
  - 基于协议的交互，175
- 提取-转换-加载（ETL）交互，176

### F
- 故障，事务。另见故障检测，193-194
- 故障映射，调解流设计，163-164
- 故障容忍，EMS服务器用于，67-68
- 反馈，使用反馈改进故障检测，205-206
- 文件适配器，183
- 基于文件的交互
  - 访问外部系统，175
  - 概述，183
- 文件系统文件夹结构，ActiveMatrix，86-87
- 发送即忘协调模式
  - 使用的委托模式，189
  - 带确认模式的委托模式，189-190
  - 双方，200
- 灵活方，186, 197
- 服务灵活性，213
- 文件夹结构，ActiveMatrix，86-87
- 前端系统架构，ActiveMatrix，38-39
  - 架构步骤审查，38-39
  - 在其中放置验证，203-204
- 功能组织，TIBCO ActiveMatrix® BPM，96-97

### G
- Google Web Toolkit (GWT)，OpenSpace BPM客户端，97
- 治理应用
  - 访问外部系统，150-152
  - 实现访问LDAP的策略，153-155, 157
  - 总结回顾，159
- 粒度，服务，216

### H
- 高扇出消息传递，EMS，69
- HTTP（超文本传输协议），63
- HyperSQL数据库，服务总线，80-81

### I
- 识别，ATM取现进程，21-22
- 实现类型ActiveMatrix，75-76




- 内容转换, 165–166
- 仅入消息模式, 123
- 出入消息模式, 131
- 入出消息模式, 125, 127
- 仅出消息模式, 130
- SCA, 55–56, 59
- 服务网格, 81–82
- 直连映射, 162
- 实施 SOA (Brown), 38, 41
- 仅入消息交换模式
  - 定义, 120
  - 带确认的委托模式, 190
  - 示例和实现选项, 122–123
  - 摘要回顾, 131
- 入出消息交换模式
  - 检查其交互, 120
  - 示例和实现选项, 123–127
  - 使用的发射即忘协调模式, 186
  - 摘要回顾, 131–132
- 入站至外部系统, 173–175, 177
- 间接交互
  - 与数据库, 182–183
  - 通过 ActiveMatrix 适配器, 179–181
- 输入
  - ATM 取款流程, 21–22
  - 映射的中介流设计, 163–164
- 安装文件夹, ActiveMatrix, 86
- 集成测试步骤, 42
- 交互模式
  - 事件驱动。另请参阅 事件驱动交互模式
  - 中介。另请参阅 中介模式
  - 报纸案例研究示例, 121–122
  - 仅入实现, 122–123
  - 入出实现, 123–127
  - 出入实现, 130–131
  - 仅出实现, 127–130
  - 概述, 120–121
  - 概述, 119
  - 摘要回顾, 131–132
  - 系统访问模式
- TIBCO 架构基础, 63
- 接口
  - 稳定性所需投资, 215–216
  - 中介流设计, 163–164
  - 中介验证服务, 220–221
  - 服务标准化, 212
  - SOA 的稳定性, 213
  - 以系统为中心的设计重点中, 3–4
  - TIBCO ActiveMatrix® BPM 基于浏览器的, 97
- 投资, 接口稳定性, 215–216
- 隔离, 服务受益, 213

## J
- JAAS, EMS 支持, 72
- JACI, EMS 支持, 72
- Java, EMS 客户端库, 68–69
- Java 实现类型已定义, 75
- TIBCO ActiveMatrix® 服务网格, 81–82
- TIBCO 支持, 56
- JDBC 交互, 182, 187
- JMS (Java 消息服务)。另请参见 基于 JMS 的 XML
  - 绑定类型, 77
  - 作为通信机制, 63
  - 常规消息传递, 69–70
  - 高扇出消息传递, 69
  - 发布-订阅架构模式与, 135
  - 队列语义, 135–136
- JMX 命令, ActiveMatrix 解决方案生命周期, 88–89

## L
- LDAP 访问策略, 150–157
- 领导力, 主动架构, 40
- 库, EMS 客户端, 68–69
- 生命周期
  - 解决方案, 88–91
  - TIBCO ActiveMatrix® 生命周期治理, 73–74
  - TIBCO BusinessEvents™ 解决方案, 112–114
- 逻辑环境结构, ActiveMatrix, 83, 89–90

## M
- 计算机模型, AMX 执行环境, 89
- 管理器角色, 分布式事务, 191
- 映射, 进程模式优势, 27
  - 细化后, 226-228
  - 面向切面设计与, 141-142
  - ATM 取款示例, 24-26
  - 文档, 27
  - 成员验证, 222-223
  - 概述, 18-19
  - 参考架构, 32-34
  - 作为整体解决方案的参考架构, 230-231
  - 参考架构用作片段, 222-235
  - 解决方案架构, 219
  - 为何你应该关心, 19-20
- 中介流设计接口, 163-164
- 中介流实现类型
  - ActiveMatrix, 75
  - 内容转换, 165
  - 数据增强, 166-167
  - 特性, 164
  - 路由, 169
  - 作为服务总线元素, 80
  - 直连中介, 162
  - 摘要回顾, 172
- 中介模式
  - 内容转换, 165-166
  - 数据增强, 166-168
  - 流功能和限制, 170-171
  - 中介流设计, 163-164
  - 概述, 161
  - 路由, 168-170
  - 直连映射, 162
  - 摘要回顾, 171
  - 用例: 访问控制, 164
  - 用例: 传输映射, 164-165
- 成员验证服务示例
  - 用作整体解决方案的参考架构, 231-235
  - 需求, 220-221
  - 解决方案架构, 221-223
- 指导, 企业架构师角色, 49
- 消息传递传输, 69-72, 144
- 消息
  - 分布式事务与, 193
  - 事件驱动交互模式。另请参阅 事件驱动交互模式
  - 作为发布-订阅通信渠道, 135
- 迁移策略, 企业架构师定义, 47-48
- 多方协调模式
  - 故障检测, 205-208
  - 数据验证, 202-205
  - 带确认的委托, 201-202
  - 发射即忘, 200
  - 概述, 199-200
  - 请求-响应, 200-201, 222-223
  - 摘要回顾, 207-208
- 组播消息传递, EMS, 70-72
- 多条消息存储选项, EMS, 72

## N
- 报纸案例研究示例
  - 仅入实现, 122-123
  - 入出实现, 123-127
  - 出入实现, 130-131
  - 仅出实现, 127-130
  - 概述, 121-122
- 节点。另请参阅 ActiveMatrix 节点
- 发送至多方的通知, 133-134
  - 与请求相比, 133
  - 主题传递语义, 137

## O
- OpenSpace 客户端, 97
- 操作语义, 212-213
- 优化, TIBCO 产品套件, 64
- 组织孤岛, 业务流程与, 35-36
- OSGi 插件, AMX 执行环境, 89, 92
- 出入消息交换模式
  - 异步变体, 131-132
  - 定义, 121
  - 示例和实现选项, 130–131
  - 发射即忘协调模式, 186
- 仅出消息交换模式
  - 异步变体, 131–132
  - 定义, 120–121
  - 带确认的委托模式, 190
  - 示例和实现选项, 127–131
- 从外部系统出站, 173–175, 177
- 输出映射, 中介流设计, 163–164

## P
- 并行性, 使用实现进程, 23–24
- 模式
  - 架构。另请参阅 架构模式
  - 设计。另请参阅 设计模式, TIBCO ActiveMatrix®
  - 事件驱动交互。另请参阅 事件驱动交互模式
  - 中介。另请参阅 中介模式
  - 系统访问。另请参阅 系统访问模式
  - 双方协调。另请参阅 双方协调模式
- 人员, 总体架构范围内, 9–11
- PEPs (策略执行点)
  - ActiveMatrix 节点, 78–79
  - 通过 ActiveMatrix 支持的协议进行直接交互, 178
  - 概述, 148
  - 访问控制的直连映射, 164
- 物理环境结构
  - 管理组织, 86
  - 架构模式, 88
  - 概述, 83–84
- 平台中立性, 服务, 213
- 观点接口, 以系统为中心的设计, 3–4
- 警察式方法, 架构师避免, 40
- 策略
  - 服务总线解决的问题, 143–144
  - 框架。另请参阅 ActiveMatrix 策略框架
  - 管理节点行为, 78
  - 概述, 144
- 策略代理, 78, 80
- 策略执行点。另请参阅 PEPs (策略执行点)
- 策略意图
  - 概述, 157–158
  - 摘要回顾, 159
- 策略集模板。另请参阅 策略模板
- 策略集
  - 适用性, 148
  - 与设计元素关联, 148–150
  - 实现访问 LDAP 的策略, 153–154
  - 概述, 144–146
  - 摘要回顾, 158–159
- 策略模板
  - 从策略集访问外部系统, 151
  - 使用 ActiveMatrix 服务总线解决的问题, 143–144
  - 概述, 146–148
  - 摘要回顾, 158–159
- 端口类型, 在直连映射中, 162
- 实用演进策略, 企业架构定义, 47–48
- 问题解决, 使用参考架构, 33
- 以流程为中心的设计
  - 协调多个系统的变更, 37
  - IT 从以系统为中心转向, 5–6
- 流程协调器, 第三方, 194–195
- 流程管理器, 5–6, 96–97
- 流程模型
  - ATM 取款示例, 21–24
  - 检查订单状态, 15
  - 概述, 13–16
  - 进程模式映射, 18–19, 24–25
- 流程模型 (续)
  - 参考架构, 30-31, 228-229
  - 细化解决方案架构, 224-225
  - 为何你应该关心, 19-20
- 进程模式映射。另请参阅 映射, 进程模式
- 产品结构, TIBCO 企业消息服务, 67-69
- 产品套件
  - BusinessEvents, 107-110
  - TIBCO, 63-65
  - TIBCO ActiveMatrix®, 73-74
- 生产环境 BusinessEvents 部署示例, 111-112
- 项目架构师
  - 企业架构师在培训中的角色, 49
  - 概述, 7-8
  - 职责, 45-46
  - 角色, 44
- 项目章程, 40-42
- 项目团队, 48-49
- 提升的引用, SCA, 57-58
- 提升的服务, SCA, 56-57
- ActiveMatrix 支持的协议
  - 访问外部系统, 175, 177-178
  - 访问外部系统与非, 181-182
  - 优势, 182
  - 使用的发射即忘协调, 186
  - 使用的同步请求-响应协调, 187
  - 提供属性, 策略集, 158
- 发布-订阅架构模式, 134-135

## Q
- QA (质量保证), 开发流程, 36
- 业务期望量化, 项目章程, 40-41
- 队列传递语义, 事件驱动交互, 135-138

## R
- 参考架构
  - 应用, 32-33
  - 架构模式, 31-32
  - 必要方面, 29-30
  - 流程模型, 30-31
  - 进程模式映射, 32
  - 项目架构师与企业架构师之间的角色, 45-46, 48, 52
  - 摘要回顾, 33-34
  - 用作整体解决方案, 228-231
  - 用作解决方案片段, 231-235
- 引用, SCA
  - 与策略集关联, 149-150
  - 定义组件类型, 58-59
  - 在 ActiveMatrix 节点上部署 SCA 设计, 92-94
  - 概述, 57-58
  - 中介的直连映射, 162
  - 摘要回顾, 60
- 解决方案细化过程
  - 概述, 224-228
  - 参考架构作为整体解决方案, 228-231
  - 参考架构作为解决方案片段, 232-235
- 关联的可靠性策略意图, 158
- 请求-响应协调模式。另请参见 入出消息交换模式
  - 使用的委托模式, 189
  - 多方, 200-201
  - 双方, 187-188
- 请求
  - 桥接消息传递语义, 137-138
  - 与通知相比, 133
  - 队列传递语义, 135-136
- 资源管理器, 二阶段提交事务, 191-193
- 资源模板, ActiveMatrix 解决方案生命周期, 90-91
- 资源模板对话框, 访问 LDAP, 155
- 结果, ATM 取款流程, 21-22
- 投资回报率 (ROI), 服务, 215-216




- 服务的复用，213
- 业务流程风险量化，41-42
- ROI（投资回报率），服务，215-216
- 角色
  - 架构师。另请参阅 设计模式，TIBCO ActiveMatrix®
  - 流程协调器，194-195
  - TIBCO BusinessEvents™，106-107
  - 事务管理器，191
- 事务回滚，193
- 路由，中介，168-170，172
- ActiveMatrix 策略规则，144
- 运行时环境，82-84

### S

- SCA（服务组件架构）
  - 架构决策，38-39
  - 业务流程/组织孤岛，35-36
  - 组件和复合组件，55-56，58-60
  - 在 ActiveMatrix 节点上部署设计，91-96
  - 设计重点，3-5
  - 示例服务设计，54-55
  - 实现类型，59
  - 在...中未充分体现 Out-Only 模式，128-130
  - 概述，53-54
  - 策略意图，158
  - 策略集，144
  - 引用，57-58
  - 作为...基础的服务总线，73-74
  - 服务总线策略框架，143-144
  - 服务，56-57
  - 总结回顾，60
- 项目进度，41-44
- 范围，7-11
- 安全性，策略意图，158
- 选择/创建策略集对话框，149-150
- 数据验证，自一致性检查，203
- 流程模型，活动排序，22-23
- 服务器。另请参阅 EMS 服务器
- 服务总线。另请参阅 TIBCO ActiveMatrix®
- 服务总线
- 服务组件架构。另请参阅 SCA（服务组件架构）
- 服务网格。另请参阅 TIBCO ActiveMatrix®
- 服务网格
- 服务级别协议 (SLA)
  - 多方请求-答复协调，200
  - 双方请求-答复协调，187
- 面向服务架构。另请参阅 SOA（面向服务架构）
- 用于数据验证的服务提供者，204
- 服务
  - 通过两种不同传输方式访问，164-165
  - ATM 取款示例，25-26
  - 优势，213-214
  - 定义，211
  - 粒度，216
  - 概述，211
  - 管理访问...的策略，144
  - 关联的策略集，154-155
  - ...的实用演进策略，47-48
  - 项目架构师识别，46
  - SCA，56-59，91-94
  - 值得投资的...场景，215-216
  - SOA 对...的方法，212-214
  - 与直连映射，162
  - 总结回顾，217
  - 与传统方法相比，211-212
- SLA（服务级别协议）
  - 多方请求-答复协调，200
  - 双方请求-答复协调，187
- SOA（面向服务架构）
  - 对服务的方法，212-213
  - ...中的业务流程，35-36
  - ...的设计概念，3-4
  - 要求服务接口稳定性，214
  - 基于...的 SCA。另请参阅 SCA（服务组件架构）
  - 与以服务为中心的设计重点，4-5
  - ...的 TIBCO 产品套件，64
- SOAP
  - 使用...的发送即忘协调，186
  - 协议绑定类型，77
  - 使用...的同步请求-答复协调，187
- SOAP 故障，204，222-223
- 基于 ActiveMatrix 虚拟化的 SOAP，124
- 基于 HTTP 的 SOAP
  - 通过 ActiveMatrix 支持的协议进行直接交互，178
  - ...的交互，119
  - 仅入消息模式，122-123
  - 同步入出消息模式，124
- 基于 JMS 的 SOAP
  - 通过 ActiveMatrix 支持的协议进行直接交互，178
  - ...的交互，119
  - 仅入消息模式，122-123
  - 同步入出消息模式，124
- 《软件架构实践，第二版》（Bass 等人著），29
- 解决方案架构
  - 架构模式细化，224-226
  - 映射细化，226-227
  - 成员验证服务示例，221-222
  - ...概述，219-220
  - 流程模型细化，224-225
  - 细化，224
- TIBCO ActiveMatrix™ BPM 的解决方案复合体，98
- 解决方案生命周期，88-91
- 解决方案
  - 为...添加细化，224-228
  - BusinessEvents 生命周期，112-114
  - 部署 BusinessEvents，110-112
  - 成员验证服务示例，220-223
  - ...概述，219
  - 作为...片段的参考架构，231-235
  - 定义...的参考架构，228-231
  - 解决方案架构。另请参阅 解决方案架构
  - 架构总结回顾，235
  - TIBCO ActiveMatrix® BPM，98
- 已定义 Spring 实现类型，75
- TIBCO ActiveMatrix® 服务网格，81-92
- TIBCO 支持，56
- 标准化数据语义，213
- 直连映射
  - 中介流设计，163-164
  - ...概述，162
  - 服务审查，171
  - 用例：访问控制，164
  - 用例：传输映射，164-165
- 《通过 SOA 取得成功》（Brown 著），42
- 同步入出模式，124-125
- 多方同步请求-答复协调，200-201
- 双方同步请求-答复协调，187
- 语法验证，203
- 系统访问模式
  - 访问外部系统，173-177
  - 数据库交互，182-183
  - 通过非 ActiveMatrix 支持的协议进行直接交互，181-182
  - 直接交互与 ActiveMatrix 支持的协议，177-178
  - 文件交互，183
  - 一般注意事项，182
  - 通过 ActiveMatrix 适配器进行间接交互，179-181
  - ...概述，173
  - 总结回顾，183-184
- 以系统为中心的设计
  - 基于...的意外架构，7
  - 使用...进行业务流程变更，35-36
  - 开发过程，36-37
  - 对当今项目已不再足够，3-6
- 系统环境，86
- 系统主机，86
- 系统集成测试步骤，42
- 系统节点，86，88-89
- 总体架构范围中的系统，9-11

### T

- 目标架构，47-48
- TAS（总体架构综合）方法论，41
- TCT（TIBCO 配置工具），86-87
- 使用服务标准化访问技术，212-213
- 传统方法与服务方法，211-212
- 策略集模板，146-148
- 仅入消息模式，文本消息，120
- 第三方异步入出模式，126-127
- 第三方流程协调器，194-195
- 第三方流程监控，206-207
- EMS 服务器线程，68
- TIBCO ActiveMatrix 数据库适配器，176，182-183
- TIBCO ActiveMatrix 数据库适配器，176，182-183
  - 已定义，73-74
  - 在...中部署实现，76
  - 用于文件，183
  - 通过...进行间接交互，179-181
  - 其他充当...角色的组件，181
  - 使用...解决事件识别，176-177
- TIBCO ActiveMatrix™ BusinessWorks™，73-76
  - 架构模式示例，17
  - 已定义，64
  - 在...中部署实现，75-76
  - 与数据库的直接交互，182-183
  - 与文件的直接交互，183
  - ...中的消息传递和事务，193
  - ...的流程协调器角色，195
  - 充当适配器角色，181
- TIBCO ActiveMatrix® 产品套件，73-74
- TIBCO ActiveMatrix® 管理员
  - 从策略集访问外部系统，151
  - ActiveMatrix 节点的，78
  - 管理组织，84-86
  - 部署和运行时管理，80-81
  - 实现访问 LDAP 的策略，154-156
  - EMS 插件，69
  - 解决方案生命周期，88-91
- TIBCO ActiveMatrix™ BPM
  - 已定义，65，73-74
  - 功能组织，96-97
  - ...概述，96
  - ...的流程协调器角色，195
  - 解决方案部署，98
- TIBCO ActiveMatrix™ 生命周期治理框架，73-74
- TIBCO ActiveMatrix™ 服务总线
  - 架构组织，84-86
  - 架构模式，74-78
  - 将策略集与设计元素关联，148-150
  - 已定义，73
  - 在 ActiveMatrix 节点上部署 SCA 设计，91-96
  - 设计模式，设置设计模式，TIBCO ActiveMatrix™ 文件系统文件夹结构，86-87
  - 实现访问 LDAP 的策略，153-157
  - 逻辑环境，83
  - ...中的中介流实现类型，96，75
  - ...概述，75-78
  - 策略环境，83-84
  - 访问外部系统的策略，151-153
  - 策略适用性，148
  - 策略强制点，148
  - 策略框架，143-144
  - 策略意图，157-158
  - 策略集模板，146-148
  - 策略集，144-146
  - 引用，57-58
  - 运行时环境，82-83
  - 基于...构建的服务网格，81
  - 服务，56-57
  - 解决方案生命周期，88-91
  - 总结回顾，98-100
- TIBCO ActiveMatrix™ 服务网格，81-92
  - 已定义，64，73-74
  - 在...中部署实现，75
  - ...概述，81-82





- TIBCO Business Studio™, 56, 80
- TIBCO Business Works™ Service Engine (BWSE), 76
- TIBCO BusinessEvents™。另请参阅 复杂事件处理
  - BusinessEvents 管理员角色, 106-107
  - 概述, 101
  - 流程协调器角色, 195
  - 产品套件, 107-110
  - 解决方案部署, 110-112
  - 解决方案生命周期, 112-114
  - 复杂事件处理器的解决方案角色, 106
  - 总结回顾, 114-115
- TIBCO Configuration Tool (TCT), 86-87
- TIBCO Enterprise Message Service™ (EMS)
  - 常规消息传递, 69-70
  - 定义, 63
  - 功能亮点, 72
  - 高扇出消息传递, 69
  - 组播消息传递, 70-72
  - 概述, 67
  - 产品结构, 67-69
  - 作为发布-订阅通信通道, 135
  - 队列传递语义, 136
  - TIBCO ActiveMatrix™ 架构模式, 74
- TIBCO 产品套件
  - 概述, 63-65
- TIBCO Rendezvous™, 72
- TIBCO SmartSockets™, 72
- TIBCO® Adapter SDK, 180-181
- TIBCO® General Interface, 97
- 主题传递语义，事件驱动交互模式, 137-138
- 总体架构
  - 范围, 9-10
  - 总体架构综合 (TAS) 方法论, 41
- 传统方法，面向服务, 211-212
- 培训，企业架构师角色, 49
- 事务
  - 实现分布式, 190-194
  - 与...关联的策略意图, 158
- 传输映射，在直连线映射中, 164-165

## U
- UML (统一建模语言) 符号，使用, 54
- 理解 SCA (Marino 和 Rowley), 53
- 统一建模语言 (UML) 符号，使用, 54

## V
- 验证，数据, 202-204
- 虚拟化，策略意图和, 158
- 架构愿景
  - 沟通, 50-51
  - 为...创建参考架构, 45-46
  - 企业架构师在...中的角色, 44, 47-49
  - 项目架构师在...中的角色, 44

## W
- WebApp 实现类型, 56, 75, 81-82
- 工作管理器，TIBCO ActiveMatrix® BPM, 96-97
- 工作模式，项目架构师职责, 46
- WorkSpace 客户端，TIBCO ActiveMatrix® BPM, 97
- WSDL portType，SCA 服务和引用, 56-57, 60
- WSS Consumer，服务总线策略模板用于, 148
- WSS Provider，服务总线策略模板用于, 148

## X
- XML 文件，使用...定义策略集, 144
- 通过 ActiveMatrix 支持的协议，XML over JMS 直接交互, 178
- 发送即忘协调, 187-188
- 交互, 119, 123
- Out-In 消息模式, 130-131
- In-Out 消息模式，异步, 127
- In-Out 消息模式，同步, 124
- Out-Only 消息模式, 127-129
- 请求-答复协调，同步, 187
- XPath 路由，中介流, 169

![](img/a5bd06048ef97205a9f6cf516fba3841_285_0.png)

## TIBCO 教育

你已经读完了本书...现在采取行动！

TIBCO 教育正在为 TIBCO Press 架构系列中的每本书提供配套课程。每门课程将与其配套书籍的出版同步发布。计划中的系列包括：

- ARC 701: TIBCO 架构基础 (现已提供)
- ARC 702: 使用 TIBCO 构建复合应用程序和服务
- ARC 703: 使用 TIBCO 构建 BPM 解决方案
- ARC 704: 使用 TIBCO 构建复杂事件处理解决方案

使用这些及其他 TIBCO 课程，亲身体验 TIBCO 技术前所未有的创造性和创新能力。TIBCO 教育提供您加速成功所需的培训课程、学习材料、实用方法和技术。

## 剩下的就靠你了...

要查找您附近方便的 TIBCO 培训中心，或了解面向广泛专业人士提供的培训详情，请访问 TIBCO 教育网站 http://www.tibco.com/services/educational

![](img/a5bd06048ef97205a9f6cf516fba3841_286_0.png)

注册您拥有的 Addison-Wesley、Exam Cram、Prentice Hall、Que 和 Sams 产品，以解锁极佳权益。

要开始注册流程，只需访问 informit.com/register 登录或创建帐户。随后，系统将提示您输入产品封底上出现的 10 位或 13 位 ISBN。

注册您的产品可以解锁以下权益：

- 访问补充内容，包括附加章节、源代码或项目文件。
- 可用于下次购买的优惠券。

注册权益因产品而异。权益将列在您的“帐户”页面的“已注册产品”下。

## 关于 InformIT — 可信赖的技术学习来源

INFORMIT 是 Addison-Wesley Professional、Cisco Press、Exam Cram、IBM Press、Prentice Hall Professional、Que 和 Sams 等领先技术出版品牌的所在地。在这里，您将获得来自技术作者、创造者、创新者和领导者的高质量、可信赖的内容和资源。无论您是在寻找关于新技术的书籍、有用的文章、及时的时事通讯，还是 Safari Books Online 数字图书馆的访问权限，InformIT 都能为您提供解决方案。

## 在 InformIT 上学习 IT 技术

正在寻找关于新技术的书籍、电子书或培训视频？寻求及时且相关的信息和教程？寻找专家意见、建议和技巧？InformIT 都能为您提供解决方案。

- 通过订阅各种时事通讯，了解新版本和特别促销。访问 informit.com/newsletters。
- 在 informit.com/podcasts 访问专家提供的免费播客。
- 在 informit.com/articles 阅读最新的作者文章和样章。
- 在 safari.informit.com 访问 Safari Books Online 数字图书馆中的数千本书籍和视频。
- 在 informit.com/blogs 从专家博客获取技巧。

访问 informit.com/learn，探索访问最热门技术内容的所有方式。

## 你是 IT 人群的一员吗？

通过 RSS 源、Facebook、Twitter、YouTube 等方式与 Pearson 作者和编辑联系！访问 informit.com/socialconnect。

![](img/a5bd06048ef97205a9f6cf516fba3841_287_0.png)

## 快速查找可信赖的答案

只有 Safari 允许您搜索来自顶级技术出版商（包括 Addison-Wesley Professional、Cisco Press、O'Reilly、Prentice Hall、Que 和 Sams）的数千本畅销书。

## 掌握最新工具和技术

除了可以访问令人惊叹的技术书籍库存外，Safari 丰富的视频教程集合还能让您向领先的视频培训专家学习。

## 等等，还有更多！

## 保持竞争优势

通过 Rough Cuts，您可以访问正在开发的手稿，并成为最早了解最新技术的人之一。

## 紧跟新兴技术

Short Cuts 和 Quick Reference Sheets 是简短、简洁、专注的内容，旨在帮助您快速掌握新技术和前沿技术。

![](img/a5bd06048ef97205a9f6cf516fba3841_289_0.png)

## 免费在线版

您购买的 **TIBCO® 架构基础** 包括通过 Safari Books Online 订阅服务访问 45 天的免费在线版。几乎每本 Addison-Wesley Professional 图书都可通过 Safari Books Online 在线阅读，此外还有来自 Cisco Press、Exam Cram、IBM Press、O'Reilly、Prentice Hall、Que 和 Sams 等出版商的 5,000 多本其他技术书籍和视频。

**SAFARI 图书在线** 允许您搜索特定答案、剪切和粘贴代码、下载章节，并紧跟新兴技术。

## 在 www.informit.com/safarifree 激活您的免费在线版

- **步骤 1：** 输入优惠券代码：ULJUREH。
- **步骤 2：** 新 Safari 用户，填写简短的注册表单。Safari 订阅者，只需登录。

如果在 Safari 上注册或访问在线版时遇到困难，请发送电子邮件至 customer-service@safaribooksonline.com

![](img/a5bd06048ef97205a9f6cf516fba3841_289_1.png)





## 信息技术/IT 架构

> "TIBCO® Architecture Fundamentals 是任何参与分布式系统架构与设计、系统集成问题或基于服务的应用程序设计的人士必读之作。"
> —伯特·霍伊曼，欧洲地区 MphasiS（惠普公司）首席架构师

> "我希望我团队的所有人都阅读此书，以确保我们所有人都对全球项目中架构团队预期交付成果以及 TIBCO 工具在实现这些解决方案中所起的作用有共同认识。"
> —约瑟夫·G·迈耶，花旗银行架构服务与研发总监

TIBCO 产品套件包含多种多样的组件。每个组件都针对特定功能进行专门化，涵盖从基本消息传递、服务、服务编排、复杂业务流程管理、跨多个系统的主数据管理，到海量事件流的解读（复杂事件处理）。

TIBCO® Press 出版的架构系列丛书是一套面向软件架构师和开发人员的协调图书，展示了如何组合 TIBCO 组件来设计和构建现实世界的解决方案。

TIBCO® Architecture Fundamentals 是理解和使用 TIBCO 产品套件的核心图书。它侧重于 TIBCO ActiveMatrix® 产品套件以及少数其他最常用组件，包括 TIBCO Enterprise Message Service® 和 TIBCO BusinessEvents®。本书为架构师和开发人员应用 TIBCO 产品解决最常见的集成和 SOA 挑战提供了坚实基础。此外，它还为架构系列中即将加入的更高级图书奠定了基础。

为使材料尽可能易于理解，本书从架构师和开发人员每天面临的具体问题入手，展示了如何使用 TIBCO（及精选第三方）产品的组合来解决这些问题。在特定设计场景的背景下，它还讨论了关键概念和决策权衡。为了实现其实用目标，本书

- 提供讨论和记录架构的实用技术
- 提供用于解决常见 SOA 和系统集成问题的参考架构（设计模式）
- 从业务流程和技术两个角度描述每个问题和解决方案
- 提供不同 TIBCO 产品所扮演的典型解决方案角色的概述

本书在很大程度上避免了产品手册中已有的代码级细节，而是专注于解决整类问题的蓝图。

保罗·C·布朗博士是 TIBCO Software Inc. 的首席软件架构师，著有《使用 SOA 取得成功》（Addison-Wesley，2007）和《实施 SOA》（Addison-Wesley，2008），并是《SOA 宣言》（soa-manifesto.org）的合著者。布朗博士在企业级信息系统方面的大量设计工作促使他提出了全面架构的概念，该概念解释了业务流程和信息系统是如何紧密交织在一起的，以至于必须共同进行架构设计。

TIBCO Software Inc. 为企业提供基础设施软件，可用于本地部署或作为云计算环境的一部分。全球超过 4,000 家客户依赖 TIBCO 来实时管理信息、决策、流程和应用程序。

informit.com/aw
封面插图由 jurasund/Shutterstock.com 提供
*采用再生纸印刷

Addison-Wesley
Pearson Education

![](img/a5bd06048ef97205a9f6cf516fba3841_291_0.png)

![](img/a5bd06048ef97205a9f6cf516fba3841_291_1.png)

