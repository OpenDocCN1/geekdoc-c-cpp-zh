

## 第一版前言

in one line, thus circumventing the need for verbose descriptions and aiding the classification of designs by allowing generic descriptions by a formula.

本书大部分材料是为雷丁大学计算机科学系开设的《高级计算机体系结构》课程收集而成的。这门课程在过去五年中发展成为一个40学时的单元，缺乏合适的教材是撰写本书的动力。该课程作为三年级本科生的选修课，也适合作为硕士层次的专业课程，或作为准备在并行计算一般领域撰写论文的博士生的教学材料。

许多人通过讨论和批评对手稿的准备提供了帮助。其中，我们想提及雷丁大学的同事：特别是Jim Craigie、John Graham、Roger Loader、John Ogden、John Roberts和Shirley Williams；以及南安普顿大学的Henry Kemnadjian。雷丁大学校长Ewan Page博士和布里斯托尔大学系列编辑Mike Rogers教授也对手稿提出了改进意见。我们还从计算机制造商的代表那里获得了非常慷慨的信息和照片协助，其中我们要感谢Stevenage的ICL研究与先进开发中心的Pete Flanders、David Hunt和Stewart Reddaway，以及Euston的ICL的John Smallbone；伦敦大学伊丽莎白女王学院的ICL的Dennis Parkinson教授；Bracknell的CRAY研究公司的Stuart Drayton、Mick Dungworth和Jeff Taylor；Control Data Corporation (UK)的David Barkai和Nigel Payne，以及CDC Minneapolis的Patricia Conway、Neil Lincoln和Chuck Purcell；Paoli的Burroughs的J H Austin，以及伦敦的Burroughs的G Tillot；Akron的Goodyear Aerospace的C T Mickelson；以及Bracknell的Floating Point Systems的John Harte、David Head和Steve Markham。Jill Dickinson女士（现为Conta女士）也纠正了许多错误，她以一贯的娴熟技术打字了我们的手稿。

我们将此书献给计算机设计师，因为如果没有他们的灵感和奉献，我们就不会有如此有趣的各种设计可供研究、分类和使用。任何计算机的设计不可避免地是一项团队工作，但我们想特别感谢Seymour Cray、Neil Lincoln、George O'Leary和Stewart Reddaway，他们是我们选定进行详细研究的计算机的主要设计师。

![](img/e827a1dffa5276576313dc41ef4c7c70_12_0.png)

泰勒和弗朗西斯

泰勒和弗朗西斯集团

http://taylorandfrancis.com

## 第二版前言

自《并行计算机》出版以来的七年里，发生了足够的变化，值得准备第二版。除了第一版中描述的架构演变（例如CYBER 205到ETA10，以及CRAY-1到CRAY X-MP和CRAY-2）之外，许多新型多指令流（MIMD）计算机已实验性出现，其中一些现在商业上可用（例如Intel iPSC、Sequent Balance、Alliant FX/8）。此外，现在有专门设计用于连接到大型网络的微处理器芯片（例如INMOS transputer），许多新系统计划以它们为基础。

在保持第一版总体框架的同时，我们通过扩展引言（包括对代数架构记法和设计分类的必要扩展），并在后续章节中选取一些架构进行更详细的描述，以包含这些发展。在向量流水线计算机一章（第2章）中，我们包括了对非常成功的日本向量计算机（Fujitsu VP、Hitachi S810和NEC SX2）的描述，以及来自美国的新一代多向量计算机（CRAY-2和ETA10）。在多处理器和处理器阵列一章中，我们包括了Denelcor HEP（第一款商业上可用的MIMD计算机）和连接机。

虽然HEP已不再可用，但我们认为其基于多指令流共享单个指令流水线的架构足够新颖和有趣，值得收录；而连接机则代表了在网络中连接非常大量（约65000个）小型处理器的相反方法。INMOS transputer是第一款被构思为并行计算机构建块的商业芯片；因此其架构和应用在第3章中有详细介绍。目前市场上大约有十几台商用计算机使用多个transputer，而且全世界可能有成千上万家公司正在研究这种芯片的可能性，无论是作为潜在产品，还是作为并行嵌入式系统的组件。这种兴趣并不奇怪，因为考虑到仅几十个T800 transputer芯片就能提供本书第一版中描述的CRAY-1的性能。这种芯片产品是过去五到十年中半导体技术发展的缩影；门密度大约每两年翻一番，同一时期时钟周期提高了50%。目前没有迹象表明这种进展会显著放缓。这些趋势及其影响在第6章中予以考虑。

自第一版以来的并行语言发展，通过包含拟议的FORTRAN 8X标准（用于表达向量计算，将在所有向量计算机上可用）、CMLISP（连接机的编程语言）和OCCAM（INMOS transputer的编程语言）来介绍。

MIMD计算机的出现使得定义性能参数成为必要，以考虑多指令流同步的成本以及处理器之间通信数据的成本。在定义参数（s1/2用于同步，f1/2用于通信）时，我们遵循了在第一版中引入的用于表征向量流水线行为的(re, r1/2)参数的哲学，这些参数现在相当广为人知并被采用。也就是说，我们选择了可以与用户程序的某些属性相关联的参数（例如并行化代码块中的算术量）。这导致了基于这些参数的算法分析方法的发展，这些方法在第5章中给出。

篇幅有限，无法一一感谢所有为新版提供信息或插图的人，但我们特别要感谢：David Dent (ECMWF)；Paul Elstone、John Larson和William White (Cray Research)；Shaun Powell、P J Elms、Alain Hochedez和Jean-Claude Lignac (CDC)；Meg Saline和Cliff Arnold (ETA Systems)；David Snelling (前Denelcor)和Ian Curlting (前FPS)；David May (INMOS)；Geoff Manning (AMT Ltd)；Leon Bentley、Andrew Rushton、Jimmy Stewart、Adriano Cruz、Russel O'Gorman、Gadge Penasar、Ernest Ng和Charles Askew (南安普顿大学)。

关于计算机的书很容易变成对无数不同架构的相当乏味的描述，事实上，我们的一些读者可能会觉得我们也陷入了那个陷阱。然而，与第一版一样，我们试图将表述置于历史视角，并在记法、分类和性能理论的理论框架内，我们希望即使所描述的特定计算机成为过去，该框架仍然适用。通过这种方式，我们希望新版本能像第一版一样继续作为教材受欢迎，既介绍原则和方法论，也介绍迅速过时的事实。尽管如此，我们描述了许多未来五年内计算机从业者（包括专业计算机科学家和各学科（例如物理、化学、生物和工程）的计算科学家）将使用的计算机、语言和算法。因此，我们期望这本新版本对这些不同群体同样有用，因为他们正在努力从现在可用的众多多样的并行计算机架构中获得最佳性能。

R W Hockney
C R Jesshope
（雷丁大学和南安普顿大学，1987年8月）

