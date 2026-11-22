# 模式导向软件架构 第2卷 并发和网络对象的模式






![](img/684ff3675353cc8b1d0fe86cb788627a_0_0.png)


## 献给Sonja、妈妈和爸爸

道格拉斯·C·施密特

## 献给Gisela

迈克尔·斯塔尔

## 献给Regine、Anja、Sandro和Nicolas

汉斯·罗内特

## 献给Bebé†和Martina

弗兰克·布施曼

## 本页故意留空

## 前言

中间件是一组服务、协议和支持实用程序，提供了使现代分布式系统和应用程序成为可能的“管道”——支撑 Web 服务、分布式对象、协作应用程序、电子商务系统及其他重要平台的基础设施。不久前，中间件这个术语很少被提及，中间件开发者更是凤毛麟角。但在过去十年中，该术语、相关研究与实践及其影响已变得无处不在。然而，直到现在，还没有一本书描述如何构建网络化和并发的面向对象（OO）中间件，因此其设计一直有点像“黑箱艺术”。本书揭开了中间件构建的神秘面纱，用有理有据、经验指导的常见设计问题、力、成功解决方案及其后果的描述，取代了需要专家在你身边指导的必要。

与大多数概念一样，界定中间件的边界很难。按照惯例，它由构建系统和应用程序所需的软件组成，但它本身并非操作系统内核的固有部分。但并非总能在最初寻找的地方找到中间件：中间件可能出现在库和框架、操作系统及其附加组件、Java 虚拟机和其他运行时系统、大粒度软件组件中，以及最终产品（如 Web 服务本身）的部分中。

本书并非一本概述中间件或使用中间件可构建的应用程序和分布式系统架构类型的教科书。相反，它提出了一种模式语言，捕捉了导致构建大多数中间件所涉及的 OO 通信支持的设计步骤。本书中描述的许多模式在不直接基于中间件的更高级别和更低级别系统及应用程序中也同样有用。

本书强调实用解决方案，而非理论形式化。许多所介绍模式背后的基本思想对经验丰富的系统开发人员来说是众所周知的——例如，分发、解复用、回调和配置——有时也是更通用 OO 模式的变体——例如，代理、适配器和外观。本书的主要贡献在于基于这些思想的深入工程解决方案。中间件开发人员必须解决包括吞吐量、响应性、可靠性、互操作性、可移植性、可扩展性和兼容旧软件在内的广泛力。这些力的多样性和严重性解释了中间件模式的复杂性，这与较小规模的 OO 应用程序和并发编程中看到的模式不同。

诸如此类的众多力，加上多年的工程经验，常常导致大量的设计考量和工程权衡，使一个想法与其在中间件框架中的表达相隔甚远。本书使用的模式描述格式通过将解决方案呈现为一系列具体的设计步骤，帮助简化这一过程。其中许多步骤反过来又会调用其他模式。它们共同构成一种模式语言，使开发人员在设计服务和应用程序时能够从一个模式遍历到另一个模式。

如作者所述，本书讨论的一些思想和技术与例如 W. Richard Stevens 的开创性著作（如 [Ste98]）中关于网络编程的内容相辅相成。主要的区别在于始终专注于更高级别的设计问题。本书不是，例如，讨论 Unix select() 调用的方方面面，而是解释如何基于 select() 和其他操作系统调用构建一个可组合且灵活的框架——Reactor。

本书的一个隐含主题是如何将当代平台提供的用于处理 I/O、线程、同步和事件解复用的功能碎片，作为构建更高级别框架和组件的基础。主要强调在 Unix 和 Microsoft 操作系统上的 C/C++，并不影响这一主题。例如，Java 程序员会发现，在 Java 已经直接实现本书中讨论的一些模式（例如，Scoped Locking）的情况下，或者提供符合特定模式实现的框架（例如，JavaBeans 框架对可配置组件的支持）时，会存在一些小的不一致之处；此外，还有一些情况是 Java 无法访问底层系统机制，例如同步事件解复用。

然而，最熟悉 Java、Smalltalk 和其他 OO 编程语言的读者仍将从模式传达的核心思想中获益，能够更好地理解某些模式为何以及如何直接得到语言特性和库的支持，并能够基于其他模式构建有用的组件。例如，在 java.nio 出现之前，Java 不提供对有用于异步 I/O 的系统构造的访问。但是，在参考了本书中描述的 Proactor 模式的描述后，我曾拼凑出一个 Java 版本，通过一个简单的自旋循环线程来模拟解复用步骤，该线程检查多个通道上的 I/O 可用性。这效率较低，但在其预期的使用场景中完全足够。

多年来，本书中的一些描述，例如 Reactor，已从设计发明的描述演变为设计模式。构建可移植 OO 中间件的每个人都编写或使用过至少一个 Wrapper Facade。但是，本书中现在包含的几种其他模式的早期介绍也讨论了关于其设计的新颖贡献。起初，人们有点不确定这样的描述是否应被视为模式，因为模式必须是经过时间验证的、独立（重新发现）的解决方案。然而，随着时间的推移，作者和 OO 中间件社区越来越有信心，本书中的模式确实捕捉了关键力和设计问题的本质，并且目睹了所描述的解决方案在不同使用场景中一遍又一遍地被使用。

我邀请你分享这一现象。通过阅读——尤其是使用——本书中的材料，你将明白为什么 Reactor 和 Proactor 等模式名称在 OO 中间件开发人员中已像 Decorator 和 Observer 在 OO GUI 开发人员中一样常见。

道格·莱

纽约州立大学奥斯威戈分校

## 本页故意留空

## 关于本书

模式已席卷软件开发社区。自开创性著作 *设计模式 – 可复用面向对象软件的基础* [GoF95] 以来，软件开发人员对模式一直充满热情。其后续著作，例如 Pattern Languages of Programming Design (PLoPD) 系列 [PLoPD1] [PLoPD2] [PLoPD3] [PLoPD4] 和 *模式系统* [POSA1]，进一步点燃了早期关于软件习语 [Cope92]、构建架构的模式 [Ale79] [AIS77] 以及文化人类学模式 [Bat97] 所激起的浓厚兴趣。

本书 *面向并发和网络对象的模式* 是 *面向模式的软件架构* (POSA) 系列的第二卷。与其前作 *模式系统* [POSA1] 一样，它记录了代表构建工业级软件系统的具体、经过充分验证且有用的技术的模式和最佳实践。这些模式和最佳实践可以且已被应用于广泛领域的应用程序，包括电信和数据通信、金融服务、医疗工程、航空航天、制造过程控制和科学计算。它们还构成了流行的分布式对象计算中间件的基础，例如 CORBA [OMG98c]、COM+ [Box97]、Java RMI [WRW96] 和 Jini [Sun99a]。

此外，本书中的所有模式都基于与第一卷 POSA 相同的坚实概念基础。例如，我们使用相同的模式分类模式、相同的模式描述格式，并以多种编程语言（包括 C++、Java 和 C）呈示示例和已知用途。

1. 我们将 *模式系统* 引用为 [POSA1]，而非按作者引用。本书亦然，我们将其引用为 [POSA2]。我们采用此惯例，以避免特定 POSA 卷在读者心中与单一作者关联，特别是书籍封面上的第一个名字。





《并发与网络对象模式》遵循与《模式体系》相同的理念和路径，具有相同的“外观与感觉”。

与《模式体系》不同，后者涵盖了广泛的通用模式，本书的侧重点更具体：并发与网络。本书中的所有模式都围绕这两个领域展开，使我们能够比在包含许多不相关领域模式的书中更深入地讨论与并发和网络相关的许多主题。因此，本书中的模式在软件开发日益重要的这些领域中，补充了《模式体系》中的通用模式。

然而，我们关注的是用于并发和网络应用及中间件的通用、与领域无关的模式。我们的目标是增加本书中的模式能够帮助您日常工作中项目的可能性。因此，本书不涵盖特定于某个应用领域的模式，例如 [DeBr95] [Mes96] [ACGH+96] 中的那些模式，它们涉及电信领域相关的网络方面。

通过专注于并发和网络的通用、与领域无关的模式，本书也补充了现有的并发网络编程和面向对象设计文献：

- 关于并发网络编程的文献通常关注操作系统 API（如 Sockets [Ste98]、POSIX Pthreads [Lew95] 或 Win32 线程 [Ric97]）的语法和语义，这些 API 用于访问流行操作系统上可用的内核级通信框架（如 System V STREAMS [Ris98] [Rago93]）。相比之下，本书描述了如何在高质量并发和网络系统的设计与编程中有效地使用这些 API。

- 涉及更高级别软件设计和质量因素的文献 [Boo94] [Mey97] [DLF93] 通常未关注并发和网络应用的开发。弥补这一差距是本书的主题。

《并发与分布式对象模式》与《模式体系》的另一个不同之处在于，其模式不仅仅是一个模式目录或体系。相反，它们相互协同增强，为并发和网络软件提供了*模式语言*的基础。当与其他模式文献中的模式结合使用时，我们描述了这种模式语言如何以及已经被用于构建复杂的并发和网络软件系统与应用、Web 服务、分布式对象计算中间件，以及底层操作系统网络协议和机制。

然而，我们将单个模式的描述与它们如何形成模式语言的讨论分开。模式本身首先以自包含的方式描述，以便它们可以在最有用的上下文中应用。随后的章节则描述了模式之间如何交互，以及它们如何被其他模式补充。

然而，需要注意的是，本书中的许多模式可以应用于并发和网络上下文之外。为了说明其适用性的广度，我们展示了来自其他领域（如基于组件的或交互式软件系统）的已知用例。此外，我们还举例说明了这些模式如何应用于日常生活中遇到的情况。

一些模式可能很熟悉，因为它们的早期版本曾发表在 *PLoP* 丛书 [*PLoPD1*] [*PLoPD2*] [*PLoPD3*] [*PLoPD4*] 和 C++ Report 杂志上。然而，在本书中，我们对早期版本进行了相当大的改进：

- 这是它们首次被编织成单一文档，有助于强调它们所表达的模式语言。
- 我们根据在会议和研讨会上、通过电子邮件以及来自密集内部评审和我们的 shepherds（引荐人）提供的评审所收到的大量改进建议，对这些模式进行了大幅重写和修订。
- 这些模式已转换为 POSA 模式格式，并具有统一的写作风格。

## 目标读者

与我们早期的书籍《模式体系》一样，本书面向专业软件开发人员，特别是那些正在构建并发和网络系统的人。它帮助这些软件专业人员以新的方式思考软件架构，并支持他们进行大规模和复杂中间件及应用程序的设计与编程。

本书也适合对网络和操作系统有扎实掌握、并希望学习有效设计和实现此类系统所需的核心原则、模式和技术的高年级本科生或研究生。

## 结构与内容

《并发与分布式对象模式》可用作教科书，从头到尾阅读，也可用作参考指南，详细探索特定模式的细微差别。

第一章“并发与网络对象”概述了并发和网络面向对象应用及中间件开发人员面临的挑战。我们使用一个真实示例——并发 Web 服务器，来说明这些领域的关键方面，包括服务访问和配置、事件处理、同步和并发。

第 2 章至第 5 章构成了本书的主体部分。它们包含模式，即‘真正的东西’[U2]，这些模式将开发高质量并发和网络系统的既定原则和技术形式化。我们希望这些模式能成为开发您自己的并发和网络应用以及记录您发现的模式的有用范例。

第 6 章“将模式编织在一起”讨论了第 2 章至第 5 章中的模式如何相互关联。我们还展示了如何将它们与文献中的其他模式连接起来，以形成并发网络系统和中间件的模式语言。如前所述，某些模式也适用于并发和网络系统上下文之外。对于这些模式，我们总结了其适用范围。

第 7 章“模式的过去、现在与未来”重新审视了我们 1996 年关于‘模式将走向何方’的预测，该预测发表于面向模式的软件架构系列丛书的第一卷。我们讨论了模式在过去四年中实际采取的方向，并分析了模式和模式社区目前所处的位置。基于这一回顾，我们修订了关于模式和模式语言未来研究与应用的愿景。

本书以对所呈现模式的一般性反思结束，并附有常用术语表、符号附录、该领域广泛的参考文献列表、模式索引、一般主题索引，以及列出所有帮助我们塑造本书的人员的姓名索引。

与本书相关的补充材料可在线上 http://www.posa.uci.edu/ 获取。该 URL 还包含指向 ACE 和 TAO 源代码的链接，其中包含本书中所有模式的 C++ 和一些 Java 示例。

毫无疑问，并发和网络对象系统中存在我们遗漏的方面，或者在实践中应用和扩展我们的模式语言时会随时间出现的方面。如果您有意见、建设性批评或改进本书风格和内容的建议，请通过电子邮件发送至 patterns@mchp.siemens.de。我们也欢迎公开讨论我们关于模式的全部工作。请使用我们的邮件列表 siemens-patterns@cs.uiuc.edu 向我们发送反馈、意见和建议。订阅指南可在模式主页上找到。其 URL 为 http://hillside.net/patterns/。此链接还提供了关于模式许多方面的重要信息来源，例如可用和即将出版的书籍、模式会议、模式论文等等。





## Acknowledgments

很高兴能感谢许多在创作本书过程中支持我们的人，无论是与我们分享他们的知识，还是审阅本书各部分的早期草稿并提供有用的反馈。

首席评审荣誉归于Regine Meunier、Christa Schwanninger、Martin Botzler、Lutz Dominic、Prashant Jain、Michael Kircher、Karl Pröse和Dietmar Schütz，我们尊敬的同事。他们花费了大量宝贵时间，帮助我们在无数次举办的写作工作坊中审阅手稿，从而帮助我们打磨和塑造本书的最终内容。同样，我们感谢分布式对象计算（DOC）小组的成员——Tim Harrison、Prashant Jain、Carlos O'Ryan和Irfan Pyarali——他们合著了本书中六种模式的初始版本。与四位主要作者一起，这些研究人员构成了位于德国慕尼黑西门子公司、美国圣路易斯华盛顿大学以及美国加州大学欧文分校的POSA团队。

我们还要由衷感谢Peter Sommerlad、Chris Cleeland、Kevin Henney和Paul McKenney。Peter作为我们的指导老师，深入审阅了我们所有材料，关注其正确性、完整性、一致性和质量。Chris、Kevin和Paul作为我们的同行评审人，向我们提供了额外的详细反馈。这四人都对改进《并发与网络对象模式》一书做出了重大贡献。

我们还感谢伊利诺伊大学香槟分校软件架构小组，包括Federico Balaguer、John Brant、Brian Foote、Alejandra Garrido、Peter Hatch、Ralph Johnson、Dragos Manolescu、Brian Marick、Hiroaki Nakamura、Reza Razavi、Don Roberts、Les Tyrell、Joseph W. Yoder、Wanghong Yuan、Weerasak Wittawasakul和Bosko Zivaljevic，他们举办了许多POSA2模式的写作工作坊。他们发来的评论帮助我们提高了本书的正确性和可理解性。

世界各地的许多其他人也对本书早期版本提供了反馈，包括Giorgio Angelini、Brad Appleton、Paul Asman、David Brakken、John Brasie、Joe Bergin、Rainer Blome、Don Box、Martina Buschmann、Tom Cargill、Chuck和Lorrie Cranor、James O. Coplien、Ward Cunningham、Gisela Ebner、Ed Fernandez、Erich Gamma、Sonja Gary、Luciano Gerber、Bob Hammer、Neil Harrison、Michi Henning、David Holmes、Tom Jordan、Fabio Kon、Bob Laferriere、Greg Lavender、Doug Lea、John MacMllan、Mittal Monani、Duane Murphy、Jaco van der Merwe、Michael Ogg、Bill Pugh、Dirk Riehle、Linda Rising、Wolfgang Schroeder、Richard Toren、Siva Vaddepuri、John Vlissides、Roger Whitney和Uwe Zdun。我们模式中的致谢部分概述了他们宝贵的贡献如何帮助我们打磨本书。

我们还深深感谢圣路易斯华盛顿大学、美国加州大学欧文分校、Object Computing Inc.和Riverace的DOC小组所有过去和现在的成员，他们将本书中介绍的所有模式具体化、改进并优化为ACE和TAO中间件项目中的组件和框架。这个鼓舞人心的团队包括Everett Anderson、Alex Arulanthu、Shawn Atkins、Darrell Brunsch、Luther Baker、Matt Braun、Chris Cleeland、Angelo Corsaro、Sergio Flores-Gaitan、Chris Gill、Pradeep Gore、Andy Gokhale、Priyanka Gontla、Myrna Harbison、Tim Harrison、Shawn Hannan、John Heitmann、Joe Hoffert、James Hu、Steve Huston、Prashant Jain、Vishal Kachroo、Ray Klefstad、Yamuna Krishnamurthy、Michael Kircher、Fred Kuhns、David Levine、Ebrahim Moshiri、Michael Moran、Sumedha Munghee、Bala Natarajan、Ossama Othman、Jeff Parsons、Kirthika Parameswaran、Krish Pathayapura、Irfan Pyarali、Carlos O'Ryan、Malcolm Spence、Marina Spivak、Naga Surendran、Selcuk Uelker、Nanbor Wang、Seth Widoff和Torben Worm。我们还要感谢全球成千上万的ACE和TAO用户的重大贡献，他们在过去十年中应用并改进了本书中描述的模式和框架组件。没有他们的支持、持续反馈和鼓励，我们绝不会写出这本书。

特别感谢Johannes Nierwetberg、Lothar Borrmann和Monika Gonauser，感谢他们在德国慕尼黑西门子公司企业技术软件工程实验室提供的管理支持和鼎力相助。我们还感谢德国慕尼黑西门子公司通信设备业务部门的Calinel Pasteanu，感谢他理解撰写本书的琐事与在“互联网时间”下交付产品的压力之间的冲突。

我们还感谢同事和赞助商对我们模式以及ACE和TAO中间件框架研究的支持，特别是Ron Akers (Motorola)、Al Aho (Lucent)、Steve Bachinsky (SAIC)、Detlef Becker (Siemens)、Jim Blaine (Washington University)、John Buttitto (Motorola)、Becky Callison (Boeing)、Wei Chiang (Nokia)、Russ Claus (NASA)、Joe Cross (Lockheed Martin)、Bryan Doerr (Boeing)、Karlheinz Dorn (Siemens)、Sylvester Fernandez (Lockheed Martin)、Andreas Geisler (Siemens)、Helen Gill (DARPA)、Troy Grubbs (Raytheon)、Jody Hagins (ATD)、Andy Harvey (Cisco)、Thomas Heimke (Siemens)、Kalai Kalaichelvan (Nortel)、Arvind Kaushal (Motorola)、Steve Kay (Tellabs)、Chandra Kintala (Lucent)、Gary Koob (DARPA)、Sean Landis (Motorola)、Rick Lett (Sprint)、Joe Loyall (BBN)、Mike Masters (NSWC)、Ed Mays (US Marine Corps)、John Mellby (Raytheon)、Dave Meyer (Virtual Technology)、Eileen Miller (Lucent)、Stan Moyer (Telcordia)、Russ Noseworthy (Object Sciences)、Guru Parulkar (Cisco)、Dan Paulish (Siemens)、James Plamondon (Microsoft)、Dieter Guelh (Siemens)、Lucie Robillard (US Air Force)、Allyn Romanow (Cisco)、Rick Schantz (BBN)、Steve Shaffer (Kodak)、Dave Sharp (Boeing)、Naval Sodha (Ericsson)、Brian Stacey (Nortel)、Paul Stephenson (Ericsson)、Umar Syid (Hughes)、Dave Thomas (OTI)、Lothar Werzinger (Krones)、Shalini Yajnik (Lucent)和Tom Zlomek (Motorola)的贡献。

非常特别地感谢我们的文稿编辑Steve Rickaby，感谢他改进我们的书面材料。此外，我们感谢我们的编辑Gaynor Redvers-Mutton以及John Wiley & Sons的其他所有人，是他们使本书的出版成为可能。这是Gaynor和Steve孕育的第二本书。他们的支持非常出色，我们期待与他们合作出版即将推出的POSA卷册。

最后，我们要向已故的Richard Stevens表达最深切的感谢，多年前正是他的开创性著作激励我们去探索网络编程的奇妙之处。他的精神贯穿于本书。

## About The Authors

### Douglas C. Schmidt

Douglas C. Schmidt博士是美国加州大学欧文分校电气与计算机工程系的副教授。他还担任DARPA信息技术办公室（ITO）的项目经理，领导中间件方面的全国性研究工作。在此之前，他是美国密苏里州圣路易斯华盛顿大学计算机科学系的副教授和分布式对象计算中心主任。他的研究重点是设计模式、优化原则以及面向对象技术的实证分析，这些技术有助于开发高性能和实时分布式对象计算中间件，这些中间件运行在高速网络和嵌入式系统互连上。

Doug是分布式对象计算模式、中间件框架、实时系统和开源开发领域国际公认的专家。他在顶级技术期刊、会议和书籍上广泛发表文章。他曾担任C++ Report杂志的编辑多年，并合编了几本关于模式[PLoPD1]和框架[FJS99a] [FJS99b]的流行书籍。除了学术研究外，Doug还领导了ACE和TAO的开发，这两款广泛使用的开源中间件框架包含一套丰富的可重用组件，这些组件是使用本书中介绍的模式实现的。

在他的“空闲”时间，他喜欢与妻子Sonja跳交谊舞、举重、弹吉他、学习世界历史，以及欣赏雪佛兰Corvette跑车。





## Michael Stal

Michael Stal 于 1991 年加入德国慕尼黑西门子 AG 公司的企业技术部门。在之前的工作中，他积累了为编译器和计算机图形开发软件的丰富经验。他曾参与 C++ 运行时类型信息的工作，并担任 C++ 标准化组 X3J16 的成员。自 1992 年以来，Michael 的工作重点是使用 Sockets、CORBA、COM 和 Java 开发并发和分布式面向对象系统。Michael 是 OMG 中 CORBA 的西门子主要联系人，并担任西门子企业技术部门分布式对象计算小组的负责人。他合著了第一本 POSA 卷《模式体系》。

Michael 的主要研究兴趣集中在高效开发分布式系统的方法以及用于描述中间件平台架构的模式上。在此背景下，他在许多杂志上发表过文章，并在许多会议上发表过演讲。此外，他还是 Java 平台主要德国杂志《Java Spektrum》的主编，以及面向对象技术主要德国杂志《Objektspektrum》的专栏作家和咨询委员会成员。

在业余时间，Michael 观看足球比赛，支持他最喜欢的球队拜仁慕尼黑，游览慕尼黑啤酒花园，试图防止他的猫破坏公寓，观看电影，并阅读关于物理学、哲学和幽默的书籍。他是道格拉斯·亚当斯、斯科特·亚当斯和特里·普拉切特的粉丝。

## Hans Rohner

Dr. Hans Rohner 是德国慕尼黑西门子 AG 通信设备业务部门的高级软件工程师。他的主要目标是利用有前景的软件技术，并将其引入新产品，例如下一代手机。他的专业兴趣是软件架构、设计模式和实际编程。他就从动态图算法到嵌入式 Java 虚拟机等主题发表过众多演讲。

Hans 目前是定义小足迹 KVM Java 虚拟机及其用于小型设备的库的专家组成员。他的编程项目包括嵌入式服务器的服务器端模块、C++ 工作流、ATM 交换基础支持、CORBA 客户端的 Java GUI 前端以及 HTTP 客户端。他还是第一本 POSA 卷《模式体系》的合著者，以及 PLoPD 系列第四本书 [PLoPD4] 的合编辑。作为研究生，他对组合算法进行了原创研究，并在职业生涯早期就对其进行了发表和讲授。

Hans 是一位雄心勃勃的网球选手，输的比赛比赢的多。他还喜欢探索附近的山脉、攀岩和越野滑雪。然而，他最重要的“爱好”却是他的家人，尤其是在撰写本书紧张的最后阶段出生的一个新宝宝。

## Frank Buschmann

Frank Buschmann 是德国慕尼黑西门子企业技术部门的首席高级软件工程师。他的研究兴趣包括面向对象技术、软件架构、框架和模式。他在所有这些领域都广泛发表过文章，最显著的是合著了第一本 POSA 卷《模式体系》。Frank 从 1992 年到 1996 年是 ANSI C++ 标准化委员会 X3J16 的成员。Frank 发起并组织了欧洲举办的第一次模式会议 EuroPLoP 1996，也是 PLoPD 系列第三本书 [PLoPD3] 的合编辑。在他的开发工作中，Frank 领导了多个大型工业软件项目的设计和实施工作，包括商业信息系统、工业自动化系统和电信系统。

不工作时，Frank 大部分时间都在与妻子 Martina 享受生活，在慕尼黑啤酒花园里看着时光流逝，骑自行车、滑雪和骑马时感到开心，观看他最喜欢的足球队多特蒙德比赛时感到兴奋，在慕尼黑歌剧院欣赏表演时陷入梦境，睡前品味稀有的苏格兰单一麦芽威士忌来放松。

## This Page Intentionally Left Blank

## Guide To The Reader

> "柴郡猫，请告诉我，
> 我从这里该往哪里走？"
> 
> "这很大程度上取决于
> 你想去哪里，"猫说。
> "我不太在意去哪里——，"爱丽丝说。
> "那么你往哪里走都无所谓，"
> 那只猫说。
> "——只要我能到某个地方就行，"
> 爱丽丝补充解释道。
> "哦，你肯定能做到，"猫说，
> "只要你走得足够久。"
> 
> 路易斯·卡罗尔，《爱丽丝梦游仙境》

本书的结构使你可以从头到尾阅读。但是，如果你知道自己想去哪里，你可能希望选择自己的阅读路线。在这种情况下，以下提示可以帮助你决定关注哪些主题以及阅读顺序。

## Introduction to Patterns

如果本书是你初次接触模式，我们建议你先阅读 [POSA1] 和 [GoF95] 中的模式介绍，它们探讨了与软件架构和设计模式相关的概念和术语。特别是，本书中介绍的所有模式都建立在 [POSA1] 为模式指定的概念基础之上：

- 软件架构模式的定义
- 将这些模式分类为架构模式、设计模式和惯用法¹ 以及
- 模式描述格式

此外，本书中许多模式的实现通过使用 [POSA1] 和 [GoF95] 中的模式得到增强。为了指导在生产软件开发项目中应用模式，我们建议你随时备齐这三本书。

## Structure and Content

本书的第一章《并发和联网对象》描述了设计并发和联网系统的关键挑战。它还概述了我们所介绍模式的范围和背景。最后，它介绍了一个案例研究，该研究将本书中的八个模式应用于开发并发 Web 服务器。

十六个模式描述和一个惯用法构成了本书的主要部分。我们将它们分为四章，对应于并发和联网中间件及应用程序开发中的关键问题领域——服务访问和配置、事件处理、同步和并发。你阅读这些材料的顺序由你决定。一种方法是先阅读重要的核心模式：

- Wrapper Facade 设计模式（47）²
- Reactor 架构模式（179）

1. 有关这些模式类别的定义，请参见术语表。

2. 我们采用 [GoF95] 引入的页码表示法。（47）表示相应的模式描述从第 47 页开始。

- Acceptor-Connector 设计模式（285）
- Active Object 设计模式（369）

本书中的其他十二个模式和一个惯用法的排列旨在尽量减少前向引用。你当然可以按任何顺序阅读它们，我们还提供了书中对其他模式引用的页码。这些材料完成并补充了上述四个模式定义的概念，并涵盖了与有效设计和实现并发和联网对象相关的一系列问题。

你还可以使用本书来查找项目中遇到问题的解决方案。使用第 6 章《将模式编织在一起》中模式的概述来指导你的搜索，然后在第 2 章至第 5 章中找到你选择的作为潜在解决方案的模式的详细描述。

没有哪个模式是孤岛，完全与其他模式分离。因此，第 6 章《将模式编织在一起》还描述了如何将本书中的所有模式编织在一起，以形成构建联网应用程序和中间件的模式语言。如果你想在深入研究第 2 章至第 5 章中的单个模式之前，先对本书中的模式有一个总体视角，我们建议你先浏览第 6 章中的模式语言介绍。

第 7 章《模式的过去、现在和未来》和第 8 章《结束语》完成了本书的主要内容。本书的其余部分包括技术术语表、图表中使用的符号概述、相关工作参考文献，以及模式、主题和人名索引。

## Pattern Form

本书中介绍的所有模式都是自包含的，遵循 [POSA1] 模式格式。这种格式使我们能够展示模式的精髓和关键细节。我们的目标是为那些只想了解模式基本思想的读者，以及那些想了解模式深层工作原理的读者提供服务。

我们模式格式中的每个部分都为后续部分奠定基础。例如，示例部分介绍了上下文，



问题（Problem）和解决方案（Solution）章节，总结了模式的精髓。解决方案（Solution）章节预示了结构与动态（Structure and Dynamics）章节，后者详细介绍了模式的工作原理，为读者进入实现（Implementation）章节做好准备。

示例已解决（Example Resolved）、变体（Variants）、已知用途（Known Uses）、后果（Consequences）和另请参阅（See Also）章节完成了每个模式的描述。我们包含了大量的交叉引用，以帮助你理解本书中模式与其他已发布模式之间的关系。

为了将模式的实现活动与生产软件系统的呈现相关联，大部分示例代码都受到ACE框架[Sch97]中提供的组件的影响。如果你首先想要了解所有模式的概览，因此在初次阅读本书时可能希望跳过实现（Implementation）章节，并在需要了解特定模式的实现细节时再回头查看。

虽然本书中使用的模式形式在模式描述内造成了一些重复，但我们发现这种重复有助于读者更有效地浏览描述，通过最大限度地减少“回溯”（back-tracking）。

在解释我们模式的结构和行为的图表中，我们尽可能遵循标准UML。然而，在少数情况下，UML不允许我们足够精确地表达。因此，我们如“符号”章节中所规定的，稍微“扩展”（extended）了标准表示法。

## 背景阅读

许多模式，特别是Reactor（179）、Proactor（215）、Half-Sync/Half-Async（423）和Leader/Followers（447），假设你熟悉以下主题：

- 面向对象设计技术，例如模式[GoF95] [POSA]和惯用法[Cope92]、UML表示法[BRJ98]以及结构化编程的原则，特别是封装和模块化[Mey97]。
- 面向对象编程语言特性，例如类[Str97]、继承和多态[AG98]以及参数化类型[Aus98]。本书中的许多示例是用C++编写的，尽管我们为大多数模式提供了Java的已知用途。
- 系统编程概念和机制，例如进程和线程管理[Lew95] [Lea99a] [Ric97]、同步[Ste98]以及进程间通信[Ste99]。
- 网络服务和协议，例如客户端-服务器计算[CoSte92]和Internet协议[Ste93] [SW94]。

本书包含详尽的术语表和参考书目，以澄清不熟悉的术语，并建议你可能想要了解更多信息的主题的资料来源。然而，它并不是并发和网络编程的入门教程。因此，如果你不熟悉上述某些主题，我们鼓励你在阅读本书的同时，对我们推荐的材料进行一些背景阅读。

## 本页故意留空

# 1 并发和网络对象

> 除了音乐之外，我们一直被训练成将模式视为固定不变的事物。这样做更轻松、更省事，但当然全是胡说。开始思考连接各部分的模式的正确方式，是将其视为一个由各种限制固定的交互部分的舞蹈。
> 格雷戈里·贝特森 — 文化人类学家

本章介绍与并发和网络对象相关的主题。我们首先阐述该领域对先进软件开发技术的需求。接下来，我们概述了并发和网络面向对象应用程序及中间件开发人员面临的关键设计挑战。为了说明如何应用模式来解决这些问题，我们考察了一个面向对象框架和使用该框架实现的高性能Web服务器的案例研究。在案例研究中，我们关注本书中介绍的关键模式，这些模式有助于简化并发和网络应用程序的四个重要方面：

- 服务访问和配置
- 事件处理
- 同步和
- 并发

## 1.1 动机

在过去十年中，VLSI技术和光纤的进步使计算机处理能力提高了3-4个数量级，网络链路速度提高了6-7个数量级。假设这些趋势继续，到本世纪末：

- 桌面计算机时钟速度将运行在约100 Gigahertz
- 局域网链路速度将运行在约100 Gigabits/second
- 无线链路速度将运行在约100 Megabits/second，并且
- Internet骨干链路速度将运行在约10 Terabits/second

此外，全球将有数十亿台交互式和嵌入式计算及通信设备投入运行。这些强大的计算机和网络将在很大程度上以商品价格提供，主要由坚固的现成商品（COTS）组件构建，并将在日益融合和普及的Internet基础设施上互操作。

为了最大限度地利用硬件技术的这些进步，开发并发和网络中间件及应用程序软件的技术的质量和生产率也必须提高。历史上，硬件倾向于变得更小、更快、更可靠。它也变得更便宜，开发和创新也更加可预测，正如摩尔定律所证明的那样。相比之下，并发和网络软件往往变得更大、更慢、更容易出错。开发、验证、维护和增强它也变得非常昂贵且耗时。

尽管硬件改进减轻了对某些低级软件优化的需求，但开发软件（特别是关键任务的并发和网络应用程序）所需的生命周期成本[Boe81]和精力仍在上升。硬件进步的快速速度与软件进步的缓慢速度之间的差距源于多种因素，包括：

- 固有复杂性和偶然复杂性。并发和网络软件存在由固有复杂性和偶然复杂性引起的棘手问题。固有复杂性源于基本领域挑战，例如处理部分故障、分布式死锁和端到端服务质量（QoS）要求。随着网络系统规模和功能的增长，它们现在必须应对更广泛、更困难的这些复杂性集合。

偶然复杂性源于软件工具和开发技术的局限性，例如不可移植的编程API和较差的分布式调试器。具有讽刺意味的是，许多偶然复杂性源于开发人员的刻意选择，这些开发人员偏好低级语言和工具，当应用于复杂的并发和网络软件时，这些语言和工具扩展性较差。

- 方法和技术不足。流行的软件分析方法[SM88] [CY91] [RBPEL91]和设计技术[Boo94] [BRJ98]专注于构建具有“尽力而为”（best-effort）QoS要求的单进程、单线程应用程序。高质量并发和网络系统的开发——特别是具有严格QoS要求的系统，例如视频会议——一直依赖于熟练软件架构师和工程师的直觉和专业知识。此外，如果不花费大量时间通过试错来学习并与平台特定细节作斗争，就很难获得并发和网络软件技术的经验。

- 核心概念和技术的不断重新发明和重新发现。软件行业有着悠久的历史，即为已经解决的问题重新创建不兼容的解决方案。例如，有几十种非标准的通用和实时操作系统管理相同的硬件资源。同样，有几十种不兼容的操作系统封装库，它们提供略有不同的API，实现基本相同的功能和服务。

如果精力相反地集中在增强和优化少量解决方案上，那么并发和网络软件的开发人员将能够享受硬件开发人员可用的好处。这些开发人员通过使用和应用通用CAD工具以及标准指令集、总线和网络协议，快速创新。





没有单一的银弹能够杀死困扰并发和网络软件的所有恶魔 [Broo87]。然而，在过去十年中，模式和模式语言有助于缓解许多固有的和偶然的软件复杂性，这一点已变得清晰。

模式是针对特定上下文中标准问题的反复出现的解决方案图式 [POSA1]。模式有助于捕获和重用软件设计中关键参与者的静态和动态结构及协作。它们对于记录反复出现的微架构很有用，微架构是经验丰富的开发者应用于解决常见设计和实现问题的软件组件的抽象 [GoF95]。

当相关模式被编织在一起时，它们形成一种“语言”，有助于

- 定义讨论软件开发问题的词汇表 [SFJ96] 和
- 提供有序解决这些问题的过程 [Ale79] [AIS77]

通过学习和应用模式和模式语言，开发者通常可以避免那些传统上只有通过漫长而昂贵的学徒期才能避免的陷阱和坑 [PLoPD1]。

直到最近 [Lea99a] 用于开发并发和网络软件的模式只存在于编程民间传说、专家研究人员和开发者的脑海中，或者深埋在复杂的源代码中。这些位置并不理想，原因有三：

- 从源代码中机会性地重新发现模式既昂贵又耗时，因为很难将基本设计决策与实现细节分开。
- 如果经验丰富的设计者的见解和理由没有被记录下来，它们会随着时间的推移而丢失，因此无法帮助指导后续的软件维护和增强活动。
- 没有早期工作的指导，并发和网络软件的开发者面临着从零开始构建复杂系统的艰巨任务 [SeCh70]，而不是重用经过验证的解决方案。

因此，许多并发和网络软件系统是从零开始开发的。然而，在当今竞争激烈、以时间换市场为驱动的环境中，这往往会产生非最优的临时解决方案。这些解决方案难以定制和调整，因为大部分精力都花在了仅仅让软件运行起来。此外，随着需求随时间变化，演进临时软件解决方案变得极其昂贵。然而，最终用户期望——或者至少希望——软件是负担得起的、健壮的、高效的和敏捷的，没有坚实的架构基础，这很难实现。

为了帮助纠正这些问题，本书记录了并发和网络软件的关键架构和设计模式。这些模式可以并且已经被应用于解决开发面向对象中间件框架和应用程序时出现的许多常见问题。当用作文档辅助工具时，这些模式保存了重要的设计信息，帮助开发者更健壮地演进现有软件。当用作设计辅助工具时，这些模式帮助指导开发者更有效地创建新软件。

当然，模式、对象、组件和框架并非万能药。例如，它们不能免除开发者解决所有复杂并发和网络软件分析、设计、实现、验证和优化问题的责任。最终，人类的创造力、经验、纪律、勤奋和判断力无可替代。

然而，当正确使用时，本书中描述的模式有助于缓解前面列举的许多复杂性。特别是，这些模式

- 将开发者的注意力引导向更高级别的软件应用程序架构和设计问题，例如合适的服务访问和配置、事件处理以及线程模型的规范。这些是并发和网络软件的一些关键战略方面。如果妥善处理，许多令人困扰的复杂性的影响可以大大缓解。
- 将开发者的注意力从对低级操作系统和网络协议及机制的专注中转移开。虽然牢固掌握这些主题很重要，但它们的范围是战术性的，必须放在整体软件架构和开发工作的适当上下文中。

## 1.2 并发和网络软件的挑战

理论上，开发使用并发和网络服务的软件应用程序可以提高系统性能、可靠性、可扩展性和成本效益。然而，在实践中，开发高效、健壮、可扩展且负担得起的并发和网络应用程序很难，因为独立应用程序架构和网络应用程序架构之间存在关键差异。

在独立应用程序架构中，用户界面、应用程序服务处理和持久数据资源位于一台计算机内，外设直接连接到它。相比之下，在网络应用程序架构中，交互式呈现、应用程序服务处理和数据资源可能位于多个松散耦合的主机计算机和服务层中，这些计算机和服务层通过局域网或广域网连接在一起。

X 终端和“瘦客户端 NetPC”的网络是网络系统架构的一个示例。在此环境中，用户界面呈现由最终用户主机上的显示服务处理。处理能力由运行全部或部分应用程序服务的主机计算机提供。对持久资源的访问由一个或多个网络文件服务器中介。其他服务，例如命名和目录服务、时间服务、HTTP 服务器以及缓存和网络管理服务，可以在网络中运行并为应用程序提供额外功能。

![](img/684ff3675353cc8b1d0fe86cb788627a_38_0.png)

采用网络架构有三个常见原因：

- 协作与连接性。Web 和电子商务的爆炸式增长体现了联网最常见的原因之一：能够连接并访问大量地理分布的信息和服务。互联网上即时通信和“聊天室”的流行凸显了另一种常见的联网动机：与家人、朋友、合作者和客户保持联系。
- 增强性能、可扩展性和容错能力。网络架构的性能和可扩展性可以通过利用网络中可用的并行处理能力来增强。例如，多个计算和通信服务处理任务可以在不同主机上并行运行。同样，各种应用程序服务可以在多个主机上复制。复制可以最大限度地减少单点故障，从而提高系统在部分故障情况下的可靠性。
- 成本效益。网络架构产生去中心化和模块化的应用程序，可以共享昂贵的外设，例如高容量文件服务器和高分辨率打印机。同样，选定的应用程序组件和服务可以委托在具有专用处理属性的主机上运行，例如高性能磁盘控制器、大量内存或增强的浮点性能。

虽然网络应用程序提供了许多潜在好处，但它们比独立应用程序更难设计、实现、调试、优化和管理。例如，开发者必须处理那些对于独立应用程序来说要么不相关、要么问题较少的主题，以满足网络应用程序的要求。这些主题包括：

- 连接建立和服务初始化
- 事件分解和事件处理程序分发
- 进程间通信 (IPC) 和网络协议
- 主存储和次存储管理及缓存





- 静态和动态组件配置
- 并发和同步

这些主题通常与特定应用程序要求无关，因此学习掌握它们有助于解决各种软件开发问题。此外，在这些主题的背景下，许多设计和编程挑战是由于与并发和网络系统相关的几个*固有*和*偶然*复杂性而产生的：

- 与并发和网络系统相关的常见固有复杂性包括管理带宽 [ZBS97]、最小化延迟（latency）[SC99] 和延迟变化（jitter）[PRS+99]、检测并从部分故障中恢复 [CRSS+98]、确定适当的服务分区和负载均衡策略 [EEE95] 以及确保事件的因果顺序 [BR94]。同样，并发编程中常见的固有复杂性包括消除竞争条件和避免死锁 [Lea99a]、确定合适的线程调度策略 [SKT96] 以及优化端系统协议处理性能 [SchSu95]。

- 与并发和网络系统相关的常见偶然复杂性包括缺乏可移植的操作系统 API [Sch97]、调试支持不足以及缺乏用于分析并发和网络应用程序的工具 [LT93]、广泛使用算法式（而非面向对象）分解 [Boo94] 以及不断重新发现和重新发明核心概念和通用组件 [Kar95]。

因此，在本节中，我们讨论了与构建并发和网络系统相关的许多设计和编程挑战。然而，本书中的模式并未涵盖与并发和网络相关的所有方面。因此，第 6 章 *将模式编织在一起* 将本书中的模式与文献中处理许多这些方面的其他模式联系起来。剩余的挑战构成了未来模式研究的开放问题，如第 7 章 *模式的过去、现在和未来* 所述。

## 挑战 1：服务访问和配置

独立应用程序中的组件可以通过函数调用传递参数和访问全局变量，在单个地址空间内协作。相比之下，网络应用程序中的组件可以使用以下方式协作：

- 进程间通信（IPC）机制，例如共享内存、管道和套接字 [Ste98]，这些机制基于 TCP、UDP 和 IP [Ste93] 或 ATM [CFFT97] 等网络协议。

- 通信协议 [Ste93]，例如 TELNET、FTP、SMTP、HTTP 和 LDAP，许多类型的服务（例如远程登录、文件传输、电子邮件、Web 内容分发和分布式目录）使用这些协议向应用程序导出内聚的软件组件和功能。

- 使用高级通信中间件（例如 COM+ [Box97] 和 CORBA [OMG98c]）对应用程序级服务组件进行远程操作。

应用程序和软件组件可以通过网络系统中各抽象层定义的编程 API 访问这些通信机制：

![](img/684ff3675353cc8b1d0fe86cb788627a_41_0.png)

为访问这些通信机制设计有效的 API 很重要，因为这些是应用程序、组件和服务开发人员直接编程的接口。

对于基础设施网络或系统程序，例如 TELNET 或 FTP，服务访问传统上涉及调用

- 用于管理并发的并发服务访问 API，例如 UNIX 进程 [Ste99]、POSIX Pthreads [IEEE96] 或 Win32 线程 [Sol98]，以及

- 用于配置连接并在单个主机上以及不同主机上的进程之间进行通信的 IPC 服务访问 API，例如 UNIX 域和 Internet 域套接字 [Ste98]。

然而，通过低级操作系统 C API 访问网络和主机服务时，会出现几种偶然复杂性：

- 低级细节过多。使用操作系统 API 构建网络应用程序要求开发人员熟悉许多低级细节。例如，开发人员必须仔细跟踪每个系统调用返回的错误代码，并在应用程序代码本身中处理这些问题。例如，使用 wait() 系统调用的 UNIX 服务器开发人员必须区分由于没有子进程存在而导致的返回错误和来自信号中断的错误。在后一种情况下，必须重新发出 wait()。迫使应用程序开发人员处理这些细节会分散他们对更战略性问题的注意力，例如服务器的语义及其软件架构。

- 不断重新发现和重新发明不兼容的高级编程抽象。解决操作系统 API 细节过多问题的常见方法是定义高级编程抽象。例如，许多 Web 服务器创建文件缓存组件，以避免为每个客户端请求访问文件系统 [HP599]。然而，这类抽象通常由每个开发人员或团队独立重新发现和重新发明。这种临时性的软件编程过程如果分散了应用程序开发人员满足客户需求的精力，实际上可能会阻碍生产力。它还可能创建大量文档和调试不足、因此在项目内部和跨项目中不易重用的不兼容组件。

- 出错潜力高。由于缺乏类型安全性且具有微妙性，针对操作系统 API 进行编程既乏味又容易出错。例如，许多网络应用程序使用在 C 中定义的 Socket API [MBK96] 进行编程。然而，套接字端点表示为无类型句柄。这些句柄增加了微妙编程错误和运行时错误的潜力 [Sch92]。特别是，操作可能被错误地应用，例如在仅用于建立连接的被动模式句柄上调用数据传输操作。

- 缺乏可移植性。操作系统 API 臭名昭著地不可移植，即使在同一平台的不同版本之间也是如此。例如，Win32 平台（WinSock）上的 Socket API 实现与 UNIX 平台上的实现有微妙差异。因此，高级 Socket 操作（例如多播和广播）在这些平台之间不可移植。即使是不同 Windows 版本上的 WinSock 实现也存在不兼容的时序相关错误，导致执行非阻塞连接时出现间歇性故障。

- 学习曲线陡峭。由于细节过多，掌握操作系统 API 所需的精力可能非常高。例如，学习如何正确使用 POSIX 异步 I/O [POSIX95] 进行编程很困难。学习如何使用异步 I/O 机制编写可移植应用程序更加困难，因为它们在不同操作系统平台之间差异很大。

- 无法扩展以处理日益增加的复杂性。操作系统 API 定义了对机制（例如进程和线程管理、进程间通信、文件系统和内存管理）的基本接口。然而，随着应用程序规模和复杂性的增长，这些基本接口无法平滑扩展。例如，典型的 UNIX 进程只允许约 7 个待处理连接的积压 [Ste98]。这个数字对于必须处理数百或数千个同时客户端的高访问量电子商务服务器来说完全不足。

因此，基础设施网络或系统程序的关键设计挑战在于在不牺牲性能的情况下最大限度地减少上述偶然复杂性。

对于更高级别的分布式对象计算应用程序，服务访问通常涉及在定义常见服务（例如命名 [OMG97a]、交易 [OMG98b] 和事件通知 [OMG99c]）的可重用组件上调用远程操作。许多组件模型，例如 Enterprise JavaBeans [MaHa99]、COM+ [Box97] 和 CORBA 组件模型 [OMG99a]，允许组件根据客户端期望的版本或客户端的授权级别等因素，向不同客户端导出不同的服务角色。因此，此级别的关键设计挑战在于确保客户端不会访问无效或未经授权的组件服务角色。

解决这一挑战很重要：网络应用程序比独立应用程序更容易受到安全漏洞的影响，因为入侵者有更多的攻击入口点 [YB99]。例如，许多共享介质网络，例如 Ethernet、Token Ring 和 FDDI，对电缆窃听和“数据包嗅探”工具提供的内置保护有限 [Ste93]。同样，网络应用程序必须防范一台主机伪装成另一台主机以访问未经授权的信息。虽然某些网络软件库（例如 OpenSSL [OSSL00]）支持身份验证、授权和数据加密，但访问这些安全服务的单一 API 尚未被普遍采用。

支持服务和应用程序的静态和动态演进是网络软件系统中的另一个关键挑战。演进可以以两种方式发生：

- 组件服务角色之间的接口和连接可以发生变化，通常在运行时，并且可以将新的服务角色实现并安装到现有组件中。

- 可以通过重新配置服务负载来利用多个主机的处理能力，从而提高分布式系统性能。

理想情况下，这些组件配置和重新配置更改应对访问各种服务的客户端应用程序透明。因此，另一个设计挑战是确保整个系统不必关闭、重新编译、重新链接，并且



restarted simply because a particular service role in a component is reconfigured or its load is redistributed.

It is even more challenging to determine how to access services that are configured into a system 'on-demand' and whose implementations are unknown when the system was designed originally.

Many modern operating systems and run-time environments provide explicit dynamic linking APIs [WHOS1] that enable the configuration of applications on-demand:

- UNIX defines the `dlopen()`, `dlsym()`, and `dlclose()` API that can be used to load a designated dynamically linked library (DLL) into an application process explicitly, extract a designated factory function from the DLL, and unlink/unload the DLL, respectively [Ste98].
- Win32 provides the `LoadLibrary()`, `GetProcAddr()`, and `CloseHandle()` API that perform the same functionality as the UNIX DLL API [Sol98].
- Java's `java.applet.Applet` class defines `init()`, `start()`, `stop()`, and `destroy()` hook methods that support the initializing, starting, stopping, and terminating of applets loaded dynamically.

However, configuring services into applications on-demand requires more than dynamic linking mechanisms—it requires patterns for coordinating (re)configuration policies. Here the design challenges are two-fold. First, an application must export new services, even though it may not know their detailed interfaces. Second, an application must integrate these services into its own control flow and processing sequence transparently and robustly, even at run-time.

Chapter 2, *Service Access and Configuration Patterns*, presents four patterns for designing effective programming APIs to access and configure services and components in stand-alone and networked software systems and applications. These patterns are *Wrapper Facade* [47], *Component Configurator* [75], *Interceptor* [109], and *Extension Interface* [141].

## 挑战 2：事件处理

As systems become increasingly networked, software development techniques that support event-driven applications have become increasingly pervasive. Three characteristics differentiate event-driven applications from those with the traditional 'self-directed' flow of control [PloPD1]:

- Application behavior is triggered by external or internal events that occur asynchronously. Common sources of events include device drivers, I/O ports, sensors, keyboards or mice, signals, timers, or other asynchronous software components.
- Most events must be handled promptly to prevent CPU starvation, improve perceived response time, and keep hardware devices with real-time constraints from failing or corrupting data.
- Finite state machines [SGWS94] may be needed to control event processing and detect illegal transitions, because event-driven applications generally have little or no control over the order in which events arrive.

Therefore, event-driven applications are often structured as layered architectures [POSA1] with so-called 'inversion of control' [John97]:

![](img/684ff3675353cc8b1d0fe86cb788627a_46_0.png)

- At the bottom layer are event sources, which detect and retrieve events from various hardware devices or low-level software device drivers that reside within an operating system.
- At the next layer is an event demultiplexer, such as select() [Ste98], which waits for events to arrive on the various event sources and then dispatches events to their corresponding event handler callbacks.
- The event handlers, together with the application code, form yet another layer that performs application-specific processing in response to callbacks—hence the term 'inversion of control'.

The separation of concerns in this event-driven architecture allows developers to concentrate on application layer functionality, rather than rewriting the event source and demultiplexer layers repeatedly for each new system or application.

In many networked systems, applications communicate via peer-to-peer protocols, such as TCP/IP [Ste93], and are implemented using the layered event-driven architecture outlined above. The events that are exchanged between peers in this architecture play four different roles [BI91]:

![](img/684ff3675353cc8b1d0fe86cb788627a_47_0.png)

- PEER1, the client initiator application, invokes a send operation to pass a request event to PEER2, the service provider application. The event can contain data necessary for PEER1 and PEER2 to collaborate. For example, a PEER1 request may contain a CONNECT event to initiate a bidirectional connection, or a DATA event to pass an operation and its parameters to be executed remotely at PEER2.
- The PEER2 service provider application is notified of the request event arrival via an indication event. PEER2 can then invoke a receive operation to obtain and use the indication event data to perform its processing. The demultiplexing layer of PEER2 often waits for a set of indication events to arrive from multiple peers.
- After the PEER2 service provider application finishes processing the indication event, it invokes a send operation to pass a response event to PEER1, acknowledging the original event and returning any results. For example, PEER2 could acknowledge the CONNECT event as part of an initialization 'handshake', or it could acknowledge the DATA event in a reliable two-way remote method invocation.
- The PEER1 client initiator application is notified of a response event arrival via a completion event. At this point it can use a receive operation to obtain the results of the request event it sent to the PEER2 service provider earlier.

If after sending a request event the PEER1 application blocks to receive the completion event containing PEER2’s response, it is termed a synchronous client. In contrast, if PEER1 does not block after sending a request it is termed an asynchronous client. Asynchronous clients can receive completion events via asynchronous mechanisms, such as UNIX signal handlers [Ste99] or Win32 I/O completion ports [Sol98].

2. While reading the patterns in this book it is important to recognize that the terms 'client' and 'service' are not immutable properties of particular software or hardware components. Instead, they are roles [RG98] played during a particular request/ response interaction. For example, in a symmetric peer-to-peer system PEER1 and PEER2 could play both the roles of client initiator and service provider at various times during their interactions.

Traditional networked applications detect, demultiplex, and dispatch various types of control and data events using low-level operating system APIs, such as Sockets [Ste98], select() [Ste98], poll() [Rago93], WaitForMultipleObjects(), and I/O completion ports [Sol98]. However, using these low-level APIs increases the accidental complexity of event-driven programming. Programming with these low-level APIs also increases code duplication and maintenance effort by coupling the I/O and demultiplexing aspects of an application with its connection and concurrency mechanisms.

Chapter 3, Event Handling Patterns, presents four patterns that describe how to initiate, receive, demultiplex, dispatch, and process various types of events effectively in networked software frameworks. The patterns are Reactor (179), Proactor (215), Asynchronous Completion Token (261), and Acceptor-Connector (285).

## 挑战 3：并发

Concurrency is a term that refers to a family of policies and mechanisms that enable one or more threads or processes to execute their service processing tasks simultaneously [Ben90]. Many networked applications, particularly servers, must handle requests from multiple clients concurrently. Therefore, developers of concurrent networked software often need to become proficient with various process and thread management mechanisms.

A process is a collection of resources, such as virtual memory, I/O handles, and signal handlers, that provide the context for executing program instructions. In earlier-generation operating systems, for example BSD UNIX [MBK96], processes had a single thread of control.

A thread is a single sequence of instruction steps executed in the context of a process [Lew95]. In addition to an instruction pointer, a thread consists of resources, such as a run-time stack of function activation records, a set of registers, and thread-specific data.

The use of single-threaded processes simplified certain types of concurrent applications, such as remote logins, because separate processes could not interfere with each other without explicit programmer intervention. It is hard, however, to use single-threaded processes to develop networked applications. For example, single-threaded BSD UNIX servers cannot block for extended periods while handling one client request without degrading their responsiveness to other clients. Although it is possible to use techniques like signal-driven Socket I/O or forking multiple processes to work around these limitations, the resulting programs are complex and inefficient.

Modern operating systems overcome the limitations of single-threaded processes by providing multi-threaded concurrency mechanisms that support the creation of multiple processes, each of which may contain multiple concurrent threads. In these operating systems the processes serve as units of protection and resource allocation within hardware-protected address spaces. Similarly, the threads serve as units of execution that run within a process address space shared by other threads:

![](img/684ff3675353cc8b1d0fe86cb788627a_49_0.png)

![](img/684ff3675353cc8b1d0fe86cb788627a_49_1.png)





流行的线程编程模型，例如 POSIX Pthreads [IEEE96] 和 Win32 线程 [Sol98]，提供四个好处：

- 它们通过利用硬件和软件平台的并行处理能力，透明地提升性能。
- 它们通过允许程序员重叠计算和通信服务处理，显式地提升性能。
- 它们通过将应用程序中的不同服务处理任务与独立线程关联，提升交互式应用程序（如图形用户界面）的感知响应时间。
- 它们通过允许多个服务处理任务“使用同步编程抽象独立运行（例如双向方法调用）”来简化应用程序设计。

然而，开发高效、可预测、可扩展且健壮的并发应用程序 [Lea99a] 却异常困难。复杂性的一个来源是常见的多线程隐患，例如竞态条件和死锁 [Lea99a]。另一个复杂性来源是现有开发方法、工具和操作系统平台的局限性。特别是，当代硬件和软件平台的异质性使得必须在多个操作系统上运行的并发应用程序和工具的开发变得复杂。

例如，优雅且可移植地关闭多线程程序很困难。问题源于跨操作系统（如 POSIX/UNIX、Win32 以及 VxWorks 或 LynxOS 等实时嵌入式系统）中不一致的线程取消语义 [Lew95]。同样，对高级线程功能（例如线程特定存储 [475]、“分离”线程 [Lew95]、实时调度 [Kan92] 和调度器激活 [ABLL92]）的支持在不同操作系统之间差异很大。因此，直接针对操作系统 API 进行编程来编写可移植的并发应用程序是不可行的。

通用设计模式，例如 Adapter [GoF95] 和 Wrapper Facade (47)，可以用于屏蔽并发软件免受上述 API 的偶然复杂性的影响。此外，现成的“基础设施”中间件 [SFJ96]，例如 ACE [Sch97] 和 JVM，现已广泛可用，并已将这些模式具体化为高效且可重用的面向对象操作系统封装层。然而，即使采用了这种级别的中间件，由于并发应用程序开发固有的复杂性，许多挑战依然存在，包括：

- 确定高效的应用程序并发架构，以最大限度地减少并发应用程序中的上下文切换、同步和数据复制/移动开销 [SchuS95] [SKT96]。
- 设计包含同步和异步服务处理任务的复杂并发系统，以在不降低执行效率的情况下简化编程 [Sch96]。
- 选择适当的同步原语，以提高性能、防止竞态条件并降低多处理器上并发应用程序的维护成本 [McK95]。
- 在并发 [HPS99] 或实时 [HLS97] 应用程序中消除不必要的线程和锁，以在不牺牲正确性、导致死锁或不当阻塞应用程序进度的前提下，提高性能或简化资源管理。

解决这些固有复杂性不仅需要通用设计模式和可移植基础设施中间件线程 API，还要求开发人员学习并内化开发并发应用程序、组件、框架和系统架构的成功模式。

第 5 章“并发模式”包含五种模式，用于定义组件、子系统和整个应用程序的各种并发架构。这些模式是 Active Object (369)、Monitor Object (399)、Half-Sync/Half-Async (423)、Leader/Followers (447) 和 Thread-Specific Storage (475)。

## 挑战 4：同步

许多网络应用程序的效率、响应能力和设计都可以从上述并发机制和模式的使用中受益。例如，应用程序中的对象可以在不同线程中并发运行，以简化程序结构。如果有多个处理器可用，可以对线程进行编程以利用真正的硬件并行性，从而提高性能。

除了挑战 3：并发中概述的复杂性之外，并发编程也比顺序编程更难，因为需要同步对共享资源的访问。例如，并发运行的线程可以同时访问相同的对象或变量，并可能损坏其内部状态。为防止此问题，对象或函数中不应并发执行的代码可以在临界区内同步。临界区是一组指令，遵循以下不变量：当一个线程或进程正在临界区中执行时，没有其他线程或进程可以在同一临界区中执行 [Tan95]；

```
// Do something
lock.acquire();
// Begin critical section
operation1();
...
operation n();
lock.release();
// End critical section
// Do something else
```

在面向对象程序中实现临界区的常见方法是将某种锁对象硬编码到类或组件中。例如，互斥（mutex）对象是一种必须串行获取和释放的锁。如果多个线程同时尝试获取互斥锁，只有一个线程会成功。其他线程必须等待互斥锁被释放，之后所有等待线程将再次竞争该锁 [Tan92]。其他类型的锁，例如信号量和读写锁，使用类似的获取/释放协议 [McK95]。

不幸的是，使用低级操作系统 API 编程这些锁定技术会带来两个缺点：

- 容易出错。在进入临界区之前显式获取锁并在退出临界区时显式释放锁，出乎意料地困难。特别是，如果临界区有多个返回路径，则必须在所有路径中显式释放锁。这种用法是微妙编程错误的常见来源，因为很容易忘记在某个返回路径中释放锁，尤其是在块中抛出异常时。如果未释放锁，当后续线程进入临界区时将发生死锁，并且它们将无限期阻塞。
- 不灵活且低效。取决于应用程序运行的上下文，性能要求可能需要使用不同的锁类型来实现临界区。例如，如果最初使用互斥锁的应用程序在大规模多处理器平台上运行，将锁定机制更改为读写锁可能会提高性能。这种类型的锁允许多个读取器线程并行访问共享资源 [McK95]。但是，如果锁定原语在每个使用点都硬编码到软件中，那么更改原语将变得不必要地困难且耗时。

第 4 章“同步模式”描述了四种模式，用于缓解上述问题，以简化并发系统中的序列化和锁定。这些模式是 Scoped Locking (325)、Strategic Locking (333)、Thread-Safe Interface (345) 和 Double-Checked Locking Optimization (353)。

## 网络软件的其他挑战

上述四个主题领域——服务访问和配置、事件处理、并发和同步——代表了本书中模式所解决的核心网络软件开发挑战。然而，网络应用程序软件的开发人员必须解决其他主题领域中的问题，例如可靠性、服务命名和位置选择。尽管这些主题超出了本书的范围，但我们下面概述了重要挑战，以说明该领域的范围。

### 可靠性

采用网络架构的原因之一是提高可靠性并防止单点故障。具有讽刺意味的是，网络应用程序通常需要付出大量努力才能达到与独立应用程序提供的可靠性水平相当的可靠性级别。在独立应用程序中检测服务故障相对容易，因为操作系统对系统服务和外围设备的健康状况和状态具有全局了解。因此，如果资源不可用，操作系统可以快速通知应用程序。同样，如果服务或



设备发生故障时，操作系统可以终止应用程序，其退出状态毋庸置疑。

相比之下，检测网络应用程序中的错误更加困难，原因是对全局系统状态的了解不完整。例如，网络应用程序的设计旨在容忍一定程度的延迟抖动和非确定性。因此，客户端可能在宝贵信息丢失后才检测到服务器异常终止。同样，服务器响应可能在网络中丢失，导致客户端重传重复请求。

有几种技术可用于提高应用程序的可靠性：

- 重新激活。应用程序和服务可以在监控守护进程的控制下运行，该守护进程检测并自动重启意外终止的服务器 [HK93]。服务器通过“心跳”消息定期向其关联的监控守护进程报告当前状态。如果消息在指定间隔内未到达，监控守护进程假设服务器已异常终止并将其重新激活。

- 复制。应用程序和服务可以在网络中多个位置的副本管理器控制下运行 [GS97]。副本管理器可以使用“主动复制”持续更新服务副本，或仅在主服务失败时使用“被动复制”进行更新。复制框架 [FGS98] 提供各种监控、成员、共识和消息传递机制，以帮助增强应用程序的可靠性。

大量研究文献和工具专注于改进进程 [GS97] [BR94] [HK93] 或分布式对象 [CRSs+98] [FGS98] 的可靠性。一些工作已以模式形式记录 [IM96] [Ma96] [SPM98] [ACGH+96] [Sta00]，但仍需大量研究。随着容错 CORBA 规范 [OMG99g] 及其实现 ORB 的采用，更多应用程序开发人员将能够记录他们在容错分布式对象计算模式方面的经验。

## 服务命名与位置选择

独立应用程序通常通过对象和函数内存地址来标识其组成服务。相比之下，网络应用程序需要更复杂的机制来命名、定位和选择其远程服务。IP 主机地址和 TCP 端口号是 CORBA、DCOM、Java RMI、DCE 和 SunRPC 使用的常见远程服务寻址方案。然而，这些低级机制对于大规模网络系统往往不够，因为它们难以以可移植且无歧义的方式进行管理。例如，TCP 端口 5000 不一定指不同供应商或网络管理员配置的主机上的同一服务。

因此，分布式对象计算和 RPC 中间件提供分布式代理，允许客户端通过更高级别的名称而不是低级 IP 地址和 TCP 端口号来访问服务。位置代理通过自动化以下任务来简化网络系统管理，并促进服务在网络中更灵活、更动态的部署：

- 名称绑定。此任务将服务名称绑定到其当前主机/进程位置。例如，SunRPC `rpcbind` 设施在单个终端系统上执行端口映射任务 [Sun88]。更通用的名称绑定机制，如 DCE 单元目录服务 (CDS) [RKF92]、LDAP [HSGH99]、X.500 [SS99] 和 CORBA 命名服务 [OMG97a]，也可用。这些服务在管理域（如局域网或内联网）内实现全局名称空间。

- 服务定位。服务或资源通常可能在网络中的多个位置运行，以通过复制提高可靠性。在这种情况下，应用程序可以使用位置代理来确定哪个服务提供商最合适。例如，CORBA 交易服务允许客户端通过与服务关联的一组 *属性* 来选择远程对象 [OMG98b]。客户端可以使用这些属性选择合适的资源，例如通过确定建筑物中哪些打印机支持 Postscript、彩色打印、1200 dpi 分辨率和足够纸张来选择打印机。

与名称绑定和服务定位相关的模式已出现在 [POSA1] [Doble96] [JK00]。

## 1.3 案例研究：设计并发 Web 服务器

由于 Web 浏览器的普及，使用户能够轻松访问各种内容，Web 流量正在快速增长 [PQ00]。同样，Web 技术越来越多地应用于计算密集型任务，例如医学图像处理服务器 [PHS96] 和数据库搜索引擎。为了跟上不断增长的需求，开发能够为 Internet 和内联网用户提供高效缓存和内容分发服务的并发 Web 服务器至关重要。

下图展示了典型 Web 系统及其组件的概览：

![](img/684ff3675353cc8b1d0fe86cb788627a_56_0.png)

当 HTTP 客户端从 HTTP 服务器检索 HTML 文件时，这些 Web 系统组件的交互方式如下：

- 1 通过 Web 浏览器的 GUI 交互，最终用户指示 HTTP 客户端下载特定文件。

- 2 请求者是 HTTP 客户端的活动组件，通过 TCP/IP 网络进行通信。它使用适当的传输协议语法，例如 HTTP 1.0 [Ste96]，发送 TCP 连接事件和 HTTP GET 请求事件，这些事件是告知服务器下载特定文件的字符串。

- 3 到达 HTTP 服务器的事件由事件分发器接收。这是服务器的分多路复用引擎，它接受 TCP 连接事件，并协调用于接收和处理 HTTP GET 请求事件的套接字句柄和线程。

- 4 每个 HTTP GET 请求事件由请求处理程序处理，该程序解析并记录请求，获取文件状态信息，更新文件缓存，将文件传回 HTTP 客户端，并清理其分配的任何资源。

- 5 当请求的文件返回到客户端时，它由 HTML 解析器解析，该解析器解释并呈现文件。此时，请求者可以代表客户端发出其他请求，例如更新客户端缓存或下载嵌入式图像。

开发人员在创建和优化 Web 服务器时必须避免常见问题。这些问题包括与低级编程细节和可移植性约束作斗争、过早承诺特定服务器配置，以及被设计替代方案的广度所压倒，包括：

- 并发模型，例如每请求一个线程或线程池变体

- 事件分多路复用模型，例如同步或异步事件分多路复用

- 文件缓存模型，例如最近最少使用 (LRU) 或最不经常使用 (LFU)

- 内容分发协议，例如 HTTP/1.0 [BFF96]、HTTP/1.1 [FGMFB97] 或 HTTP-NG [W3C98]

之所以有这么多替代方案，是为了帮助确保 Web 服务器可以针对不同的最终用户需求和流量工作负载进行定制。然而，没有一组配置选择对所有硬件/软件平台和工作负载都是最优的 [HPS99] [JMS98]。此外，如果没有适当的指导，浏览所有这些设计替代方案既耗时又容易出错。

本节其余部分说明了本书中八种模式如何应用于生成名为 JAWS [HPS99] 的灵活高效 Web 服务器。JAWS 既是 Web 服务器，也是可用于构建其他类型服务器的框架 [HS98]。

我们选择 JAWS 作为示例应用程序，理由有四点：

- 它是一个生产级 Web 服务器 [ENTERA00]，代表了开发并发和网络软件时出现的挑战。

- JAWS 的吞吐量和可扩展性高，延迟和抖动低 [HPS99] [HMS98]，表明面向模式和框架的软件架构可以高效。

- JAWS 框架本身使用 ACE 框架 [Sch97] 开发，该框架提供了本书中大多数模式的面向对象实现。

- ACE 和 JAWS 是开源的，3 因此你可以亲眼看到模式是如何应用的，以避免重新发现和重新发明并发和网络软件设计问题的解决方案。

## JAWS 框架概述

JAWS 中有三个主要框架组件：

![](img/684ff3675353cc8b1d0fe86cb788627a_58_0.png)

- 事件分发器。它接受客户端连接请求事件，接收 HTTP GET 请求，并协调 JAWS 的事件分多路复用策略与其并发策略。事件处理后，会被分发到相应的协议处理程序。

- 协议处理程序。它实现 HTTP 请求事件的解析和协议处理。JAWS 协议处理程序设计允许将多个 Web 协议（例如 HTTP/1.0、HTTP/1.1 和 HTTP-NG）集成到 Web 服务器中。要添加新的


协议，开发者只需编写一个新的协议处理器组件并将其配置到 JAWS 框架中。

- 缓存虚拟文件系统。这通过减少处理 HTTP GET 请求时的文件系统访问开销来提高 Web 服务器性能。可以根据实际或预期的工作负载选择各种缓存策略，例如最近最少使用（LRU）或最不经常使用（LFU），并可以静态或动态地进行配置。

## 将模式应用于解决 JAWS 中的常见设计挑战

上面的 JAWS 框架架构概述描述了 JAWS 的结构，但并未解释为何以这种方式结构化。要理解 JAWS 框架为何包含这些特定组件——以及为何这些组件是这样设计的——需要对并发和网络软件领域（尤其是并发 Web 服务器）所基于的模式有更深入的了解。

JAWS 中使用八种模式来实现主要组件：

![](img/684ff3675353cc8b1d0fe86cb788627a_59_0.png)

这些模式有助于解决开发并发服务器时出现的以下七个常见挑战：

- 封装低级操作系统 API
- 将事件多路分解和连接管理与协议处理解耦
- 通过多线程提升服务器性能
- 实现同步请求队列
- 最大限度地降低服务器线程开销
- 有效使用异步 I/O
- 增强服务器可配置性

除了使用最小的“上下文/问题/解决方案”形式描述模式外，我们还指出了某些模式之间的权衡，并展示了如何将这些模式应用于开发并发 JAWS Web 服务器。第 2 章至第 5 章以更通用且更详细的方式描述了这些模式。

## 封装低级操作系统 API

### 上下文
Web 服务器必须管理各种操作系统服务，包括进程、线程、Socket 连接、虚拟内存和文件。大多数操作系统（如 Win32 或 POSIX）都提供用 C 语言编写的低级 API 来访问这些服务。

### 问题
硬件和操作系统的多样性使得直接针对低级操作系统 API 进行编程来构建可移植且健壮的 Web 服务器软件变得困难。这些 API 繁琐、容易出错且不可移植，因此它们不是开发 Web 服务器或其他网络应用程序的有效方式。

### 解决方案
应用 Wrapper Facade 模式（47）以避免直接访问低级操作系统 API。这种设计模式将现有非面向对象 API（例如低级操作系统 API）提供的函数和数据封装在更简洁、健壮、可移植、可维护且内聚的面向对象类接口中。

### 在 JAWS 中的使用
JAWS 使用 ACE 定义的包装门面，以确保其框架组件可以在许多操作系统上运行，包括 Windows、UNIX 和许多实时操作系统。

例如，JAWS 使用 ACE Thread_Mutex 包装门面来为操作系统互斥机制提供可移植接口。

![](img/684ff3675353cc8b1d0fe86cb788627a_61_0.png)

图中所示的 Thread_Mutex 包装器是使用 Solaris 线程 API [EKBF+92] 实现的。但是，ACE Thread_Mutex 包装门面也可用于其他线程 API，例如 Win32 线程或 POSIX Pthreads。JAWS 中使用的其他 ACE 包装门面封装了 Sockets、进程和线程管理、内存映射文件、显式动态链接以及时间操作 [Sch97]。

## 将事件多路分解和连接管理与协议处理解耦

### 上下文
Web 服务器可以同时被多个客户端访问，每个客户端都有自己与服务器的连接。因此，Web 服务器必须能够多路分解并处理来自不同客户端的多种指示事件，这些事件可以并发到达：

- 连接请求，服务器通过 CONNECT 指示事件接收该请求，该事件指示其接受客户端连接
- 用于下载文件的 HTTP GET 请求，服务器通过 READ 指示事件接收该请求，该事件指示其从其一个客户端连接接收请求

在 Web 服务器中多路分解事件的常见方法是使用 select() [Ste98]。该函数报告哪些 socket 处理程序有待处理的指示事件，以便可以调用 Socket 操作（例如用于接受客户端连接请求的 accept() 或用于接收客户端请求的 recv()），而不会阻塞服务器。

### 问题
开发人员通常将 Web 服务器的事件多路分解和连接管理代码与执行 HTTP 1.0 处理的协议处理代码紧密耦合。然而，在这种设计中，多路分解和连接管理代码无法作为黑盒组件被其他 HTTP 协议，或其他中间件和应用程序（例如 ORBs [SC99] 和成像服务器 [PHS96]）重用。此外，对事件多路分解和连接管理代码的更改（例如将其移植为使用 TLI [Rago93] 或 WaitForMultipleObjects() [Sol98]）将直接影响 Web 服务器协议代码，并可能引入微妙的错误。

### 解决方案
应用 Reactor 模式（179）和 Acceptor-Connector 模式（285），将通用的事件多路分解和连接管理代码与 HTTP 协议代码分开。Reactor 架构模式将服务器应用程序的同步事件多路分解和分发逻辑与响应事件而执行的服务（例如 HTTP 协议处理）解耦。Acceptor-Connector 设计模式可以在 Reactor 模式的基础上，将合作对等服务（例如 HTTP 客户端和服务器）的连接和初始化与这些对等服务在连接和初始化后执行的处理活动解耦。

### 在 JAWS 中的使用
JAWS 使用 Reactor 模式来处理来自多个事件源的多个同步事件，而无需轮询所有事件源或无限期地阻塞在任何单个事件源上。同样，它使用 Acceptor-Connector 模式使其协议处理代码能够独立于其连接管理代码进行变化。

![](img/684ff3675353cc8b1d0fe86cb788627a_62_0.png)

在这种设计中，select() 同步事件多路分解器等待一组句柄上发生事件。当事件到达时，select() 通知一个 reactor，然后该 reactor 对此事件进行多路分解并分发到指定的事件处理程序以进行进一步处理。

JAWS 中有两种类型的事件处理程序：

- HTTP_Acceptor 将自身注册到 Reactor 以处理 CONNECT 事件。当这些事件发生时，Reactor 会调用 HTTP_Acceptor 的 handle_event() 钩子方法，该方法随后创建、连接并激活一个 HTTP_Handler。
- 每个 HTTP_Handler 都是一个 Protocol Handler，其 handle_event() 钩子方法负责接收和处理其连接的客户端发送的 HTTP GET 请求。

通过使用 Reactor 和 Acceptor-Connector 模式，HTTP_Handler 中的协议特定处理代码与 Event Dispatcher 中的协议无关的事件多路分解和连接管理代码解耦。这种设计使 JAWS 中的各种组件更易于维护和重用。

## 通过多线程提升服务器性能

### 上下文
HTTP 运行在 TCP 之上，TCP 使用流量控制来确保发送方不会产生数据，其速度快于慢速接收方或拥塞网络能够缓冲和处理的速度 [Ste93]。实现高效的端到端服务质量（QoS）对于处理重负载 Web 流量非常重要 [PQ00]。因此，Web 服务器必须能够随着客户端数量的增加而高效扩展。

### 问题
在单线程进程中被动处理所有 HTTP GET 请求无法高效扩展，因为 Web 服务器的每个 CPU 时间片大部分时间都在阻塞等待 I/O 操作完成。同样，为了改善所有连接客户端的 QoS，整个 Web 服务器进程在等待连接流量控制缓解以便完成向客户端发送文件时，不得阻塞。

### 解决方案
应用 Half-Sync/Half-Async 模式（423），通过在多个线程中并发处理不同的 HTTP 请求来提升服务器性能。这种架构模式定义了两个服务处理层——一个异步、一个同步——以及一个队列层，该队列层允许服务在两层之间交换消息。该模式允许同步服务（例如 HTTP 协议处理）相互并发运行，并与异步服务（例如事件多路分解）并发运行。




该解决方案带来两个好处：

- 线程可以映射到独立的 CPU，以通过多处理提升服务器性能。
- 每个线程独立阻塞，从而防止一个受流量控制的连接降低其他客户端获得的 QoS。

### 在 JAWS 中使用

JAWS 可以使用半同步/半异步模式，从多个客户端同步处理 HTTP GET 请求，但在独立的控制线程中并发处理：

![](img/684ff3675353cc8b1d0fe86cb788627a_64_0.png)

Reactor 的 HTTP_Handlers 构成了 JAWS“异步”层中的服务。虽然 Reactor 并非真正的异步，但它与异步服务共享关键属性。例如，由 Reactor 调度的 HTTP_Handler 不能长时间阻塞，否则会导致其他客户端饥饿。因此，在此设计中，HTTP_Handler 只读取传入的 HTTP GET 请求，并将其插入由工作线程池服务的请求队列中。

移除请求的工作线程会同步执行 HTTP 协议处理。然后它将文件传回客户端。如果在其客户端连接上发生流量控制，该线程可以阻塞，而不会降低池中其他工作线程服务的客户端所体验到的 QoS。

## 实现同步请求队列

### 上下文

半同步/半异步模式的核心是一个排队层。在 JAWS 中，Reactor 线程是“生产者”，它将 HTTP GET 请求插入队列。池中的工作线程是“消费者”，它们从队列中移除并处理请求。

### 问题

请求队列的天真实现会在多个线程插入和移除请求时导致竞态条件或“忙等待”。例如，如果多个并发的生产者和消费者线程未正确同步，可能会破坏队列的内部状态。同样，当队列为空或满时，这些线程会“忙等待”，这会不必要地浪费 CPU 周期。

### 解决方案

应用监视器对象模式 (399) 来实现同步请求队列。这种设计模式同步方法执行，以确保同一时间只有一个方法在对象（例如 Web 服务器的请求队列）内运行。此外，它允许对象的方法协作地安排其执行序列。例如，可以使用监视器对象来防止线程在请求队列为空或满时“忙等待”。

### 在 JAWS 中使用

JAWS 的同步请求队列使用一对 POSIX 条件变量来实现队列的“非空”和“非满”监视器条件。此同步请求队列可以集成到 JAWS 事件分发器的半同步/半异步线程池实现中：

![](img/684ff3675353cc8b1d0fe86cb788627a_65_0.png)

当工作线程尝试从空队列中移出 HTTP GET 请求时，请求队列的 get() 方法会原子性地释放监视器锁，工作线程会在非空监视器条件上挂起自身。它将保持挂起状态，直到队列不再为空，这发生在运行在 Reactor 线程中的 HTTP Handler 将请求插入队列时。

## 最小化服务器线程开销

### 上下文

某些多线程操作系统（如 Windows NT 和 Solaris）的 Socket 实现提供了并发 `accept()` 优化 [Ste98] 来接受客户端连接请求。这种优化以三种方式改进了实现 HTTP 1.0 协议的 Web 服务器的性能：

- 操作系统允许 Web 服务器中的线程池在同一被动模式 Socket 句柄上调用 `accept()`。
- 当连接请求到达时，操作系统的传输层会创建一个新的已连接传输端点，使用数据模式 Socket 句柄封装此新端点，并将句柄作为 `accept()` 的返回值传递。
- 操作系统随后会调度池中的一个线程来接收此数据模式句柄，该线程使用它与其已连接的客户端进行通信。

### 问题

在“通过多线程扩展服务器性能”(31) 讨论中描述的半同步/半异步线程模型，比“将事件多路分发和连接管理与协议处理解耦”(29) 小节中描述的纯反应模型更具可扩展性。然而，它不一定是最高效的设计。例如，在 `Reactor` 线程和工作线程之间传递请求时，它会产生动态内存分配、多个同步操作、一次上下文切换和缓存更新。这种开销使得 JAWS 的延迟无法接受，尤其是在支持上下文讨论中概述的并发 `accept()` 优化的操作系统上。

### 解决方案

应用领导者/追随者模式 (447) 来最小化服务器线程开销。这种架构模式提供了一种高效的并发模型，其中多个线程轮流共享事件源（例如被动模式 Socket 句柄），以检测、多路分发、调度和处理发生在事件源上的服务请求。这种模式消除了对单独 `Reactor` 线程和同步请求队列的需求及其开销。

### 在 JAWS 中使用

JAWS 的事件分发器和协议处理器可以通过领导者/追随者线程池设计来实现，如下所示：

![](img/684ff3675353cc8b1d0fe86cb788627a_67_0.png)

在此设计中，池中的多个工作线程共享同一被动模式 Socket 句柄。有两种变体需要考虑：

- 如果操作系统支持上下文段中描述的并发 accept() 优化，所有工作线程都可以简单地调用 accept()。然后，操作系统线程调度器通过应用上述步骤来确定客户端 HTTP GET 请求被调度到 HTTP_Handlers 的顺序。每个 HTTP_Handler 现在在其自己的控制线程中运行，因此它可以同步执行 I/O 操作，而不会阻塞正在处理其客户端请求的其他线程。
- 如果操作系统不支持 accept() 优化，可以使用不同的领导者/追随者实现来共享被动模式 Socket 句柄。在此设计中，一次只有一个线程——领导者线程——调用 Reactor 的 handle_events() 方法来等待连接到达被动模式 Socket 句柄。其他线程——追随者——排队等待轮到它们成为领导者。

当当前领导者线程接收到新连接的 Socket 句柄后，它会提升一个追随者线程成为新领导者。然后它扮演处理线程的角色，使用 Reactor 将事件多路分发并调度到 HTTP_Handler，该处理器执行该客户端请求的所有 HTTP 协议处理。在新领导者线程通过 Reactor 等待新连接到达时，多个处理线程可以并发运行。

处理完其 HTTP GET 请求后，处理线程会恢复为追随者角色，并等待再次成为领导者线程。

领导者/追随者线程池设计非常高效 [SMFG00]。然而，如果除了原始性能之外还有其他要求，半同步/半异步 (423) 设计可能仍然是 Web 服务器更合适的并发模型：

- 半同步/半异步设计可以更灵活地重新排序和优先处理客户端请求，因为它有一个使用监视器对象模式 (399) 实现的同步请求队列。
- 它可能更具可扩展性，因为它在 Web 服务器虚拟内存中排队请求，而不是在操作系统内核中 [Sch97]。

我们在此介绍这两种线程池替代方案，以说明使用模式如何帮助使这些设计权衡变得明确。

## 有效利用异步 I/O

### 上下文

在支持异步 I/O 的效率高于同步多线程的操作系统平台上，同步多线程可能不是实现 Web 服务器最具可扩展性的方式。例如，可以通过调用执行以下活动的异步 Win32 操作，在 Windows NT [Sol98] 上实现高效率的 Web 服务器：

- 分别通过 AcceptEx() 和 ReadFile() 处理指示事件，例如 TCP CONNECT 和 HTTP GET 请求
- 通过 WriteFile() 或 TransmitFile() [HPS99] 异步向客户端传输请求的文件

当这些异步操作完成时，操作系统会将包含其结果的相关完成事件传递给 Web 服务器。然后它处理这些事件并执行适当的操作，之后返回其事件循环。

### 问题

开发能够实现异步 I/O 潜在效率和可扩展性的软件很困难。挑战主要在于异步操作调用及其随后的完成事件在时间和空间上的分离。





## Solution

应用 Proactor 模式 (215) 以高效利用异步 I/O。这种架构模式构建事件驱动的并发服务器应用程序，这些应用程序异步接收和处理来自多个客户端的请求。应用程序服务分为两部分：

- 异步执行的操作，例如接受连接和接收客户端 HTTP GET 请求
- 处理异步操作结果的相应完成处理程序，例如在异步连接操作完成后将文件传输回客户端

与 Reactor 模式一样，Proactor 模式将服务器应用程序的事件多路分解和事件处理程序分派逻辑与响应事件而执行的服务解耦。主要区别在于，Proactor 处理由异步操作产生的完成事件，而 Reactor 处理触发同步操作的指示事件。

## Use in JAWS

JAWS 可以使用 Proactor 模式来执行其协议处理程序处理，例如解析 HTTP GET 请求的标头，同时异步处理其他连接和 I/O 相关事件。JAWS 因此可以在 Windows NT 上高效实现其事件分发器和协议处理程序组件：

![](img/684ff3675353cc8b1d0fe86cb788627a_69_0.png)

在此设计中，JAWS 通过套接字句柄发起异步 Win32 操作，以“主动”方式处理服务请求。例如，AcceptEx() 可以接受来自客户端的传入连接请求，TransmitFile() 可以将文件发送回客户端。这些操作由 Windows NT 内核异步执行。

当异步操作完成时，内核将包含该操作结果的完成事件插入 I/O 完成端口，该端口对完成事件进行排队。通过 GetQueuedCompletionStatus() Win32 函数从此端口中移除完成事件，该函数由运行 JAWS 事件循环的 Proactor 调用。Proactor 对完成事件进行多路分解和分派，将其分发给与异步操作关联的适当 HTTP_Acceptor 或 HTTP_Handler。

完成处理程序处理异步操作的结果，可能会调用其他异步操作。例如，异步 AcceptEx() 操作的完成处理程序通常会发起异步 WriteFile() 或 TransmitFile() 操作，以将请求的文件下载到客户端。

在支持高效异步 I/O 的平台上，Web 服务器的 Proactor 模式实现通常比 Half-Sync/Half-Async (423) 和 Leader/Followers (447) 模式实现高效得多 [HPS99]。但是，Proactor 模式的实现可能比其他两种并发架构更复杂：

- 它比其他两种模式有更多的参与者，需要更多精力来理解和实现。
- Proactor 中“控制反转”与异步性的结合需要大量经验来编程和调试。

如在“Minimizing Server Threading Overhead” (34) 节中所讨论，使用模式使我们能够评估各种 Web 服务器架构的优缺点，而不会被非基本实现细节（例如平台线程、多路分解或连接管理 API 的语法）所分散。

## Enhancing Server Configurability

**上下文** 某些 Web 服务器策略的实现取决于多种因素。某些因素是 *静态*，例如可用 CPU 的数量和操作系统对异步 I/O 的支持。其他因素是 *动态*，例如 Web 工作负载特性。

**问题** 没有单一的 Web 服务器配置适用于所有用例。此外，某些设计决策直到运行时才能有效做出。因此，过早地承诺特定的 Web 服务器配置是不灵活且低效的。例如，在 Web 服务器中包含未使用的协议处理程序或缓存虚拟文件系统组件是不可取的，因为这会增加其内存占用并可能降低其性能。

**解决方案** 应用 *组件配置器模式 (75)* 以 *增强 Web 服务器的可配置性*。这种设计模式允许应用程序在运行时链接和取消链接其组件实现。因此，可以在不修改、重新编译、静态重新链接或关闭并重新启动运行中的应用程序的情况下，添加新的和增强的服务。

**在 JAWS 中的使用** JAWS 使用组件配置器模式在安装时或运行时动态优化、控制和重新配置其 Web 服务器策略的行为。例如，JAWS 应用组件配置器模式来配置其各种缓存虚拟文件系统策略，例如最近最少使用 (LRU) 或最不经常使用 (LFU)：

![](img/684ff3675353cc8b1d0fe86cb788627a_71_0.png)

Component 类为其提供的特定应用程序服务定义了统一的配置和控制接口。具体组件（包括 LRU_File_Caching_Strategy 类和 LRU_File_Caching_Strategy 类）然后实现此接口。Web 服务器管理员可以使用 Component 接口根据预期或实际工作负载动态启动、挂起、恢复和终止具体组件。

具体组件可以打包成合适的配置单元，例如动态链接库 (DLL)。只有当前正在使用的组件才需要配置到 Web 服务器中。这些组件可以在组件配置器的控制下动态地链接到或从应用程序中取消链接。反过来，该对象使用组件仓库，它是一个内存驻留数据库，用于管理配置到 Web 服务器的所有具体组件。

## Other Patterns Used to Implement JAWS

JAWS 的实现应用了其他设计模式来提高其灵活性和模块化。例如，本书中的另外两个设计模式和一个惯用法在 JAWS 中被使用：

- Thread-Safe Interface (345) 和 Strategized Locking (333) 模式有助于最大限度地减少 JAWS 缓存虚拟文件系统文件缓存策略中的锁定开销。它们还确保组件内方法调用不会因试图重新获取文件缓存已持有的锁而导致“自锁死”。
- Scoped Locking C++ 惯用法 (325) 在整个 JAWS 中使用，以确保在控制进入作用域时获取锁，并在控制离开作用域时自动释放锁，无论退出作用域的路径如何。

来自 [GoF95] 的三个模式也在 JAWS 中使用：

- Singleton 模式确保一个类只有一个实例，并提供访问它的全局访问点。JAWS 使用 Singleton 来确保 Web 服务器进程中只有一个其缓存虚拟文件系统的实例。
- State 模式定义了一个复合对象，其行为取决于其状态。JAWS 中的事件分发器使用 State 模式来无缝支持不同的并发策略以及同步和异步 I/O [HPS99]。
- Strategy 模式定义了一组算法，封装每个算法，并使它们可互换。JAWS 广泛使用此模式，例如选择不同的 HTTP 协议而不影响其协议处理程序软件架构。

来自 [GoF95] 的其他设计模式，例如 Adapter、Bridge、Factory Method、Iterator 和 Template Method，以及来自 [POSA1] 的 Proxy，在 JAWS 中用于实现我们上面介绍的八个模式。第 2 章到第 5 章中介绍的模式描述详细说明了所有这些模式之间的关系。

与在“Applying Patterns to Resolve Common Design Challenges in JAWS”节中描述的四种架构模式——Reactor、Proactor、Half-Sync/Half-Async 和 Leader/Followers——相比，这些设计模式对 JAWS 的影响相对局部。例如，尽管 Strategized Locking 模式与领域无关且广泛适用，但它所解决的问题并不像 Proactor 或 Leader/Followers 模式那样普遍影响 JAWS Web 服务器软件架构。然而，彻底理解设计模式对于实现高度灵活且能够抵御应用程序需求和平台特性变化的软件至关重要。

## 1.4 Wrapping Up

在本十年期间，计算能力和网络带宽将继续大幅增加。但是，构建在这些硬件进步之上的并发和网络应用程序软件的需求、规模和复杂性也将以类似的速度增加。如果没有软件技术的相应进步，将难以在合理的时间和精力水平内管理生命周期成本并开发高质量软件。

并发和网络软件的大部分成本和精力源于对基本的不断重新发现和重新发明



体现这些模式的模式和框架组件。模式和模式语言通过使用经过验证的架构和设计来生成应用程序和应用程序框架，从而帮助降低这一成本并提高软件质量。这些框架可以定制以满足现有应用程序需求，也可以扩展以满足未来需求。

本章介绍的JAWS示例展示了如何通过明智地应用模式和框架组件，显著减少开发并发和网络软件所需的工作量。开发人员无需重新发现复杂并发和网络软件问题的解决方案并从头重新发明相应软件，而是可以专注于实现其战略技术和业务目标。即使技术或工具的变化使得无法直接使用现有组件、算法、详细设计和实现，支撑这些工件的核心架构和设计模式通常仍可重复使用。

JAWS示例还说明了理解模式群如何协作以帮助解决复杂并发和网络应用程序设计问题的重要性。问题和力量往往相互关联，在处理关键设计问题和实施权衡时应考虑这些关系。因此，无论其个体效用如何，没有哪个模式是孤岛。相反，模式必须在其适用的更大软件架构上下文中予以理解。

# 2 服务访问与配置模式

从前有一个人去参加计算机交易展览会。每天进门时，这个人对门口的守卫说：“我是个伟大的小偷，以我的扒窃事迹而闻名。请有所警惕，这次交易展览会不会逃脱被洗劫一空的命运。”

这番话让守卫非常不安，因为里面有价值数百万美元的计算机设备，于是他仔细监视着这个人。但这个人只是从一个展位走到另一个展位，提问并轻声哼着小曲。

当这个人离开时，守卫把他带到一边搜查他的衣服，但什么也没找到。交易展览会的第二天，这个人回来并责备守卫说：“我昨天带着巨大的战利品逃走了，但今天会更好。”于是守卫更加密切地监视他，但毫无效果。

在交易展览会的最后一天，守卫再也无法抑制自己的好奇心。“小偷先生，”他说，“我非常困惑。我无法安宁地生活。请启发我。你到底在偷什么？”

这个人微笑着说：“我偷的是模式。”

改编自《编程之道》，Geoffrey James 和 Duke Hillard 著，JIH98J

本章介绍了四种模式，用于设计有效的应用程序编程接口（API），以访问和配置独立系统和网络系统中的服务和组件：Wrapper Facade、Component Configurator、Interceptor 和 Extension Interface。

网络系统本质上是异构的 [HV99]。因此，研究人员和开发人员面临的一个关键挑战是如何有效地设计和配置应用程序对不断发展的服务组件的接口和实现的访问。本章介绍了四种模式，涉及服务访问和配置的各个方面：

- Wrapper Facade 设计模式（47）将现有非面向对象 API 提供的功能和数据封装在更简洁、健壮、可移植、可维护且内聚的面向对象类接口中。Wrapper Facade 通常通过“包装”较低级别的操作系统 API 来提高应用程序的可移植性。它还可以缓解使用低级 API 编程所伴随的偶然复杂性。

为尽量减少书中其他模式的冗余，Wrapper Facade 模式的实现部分详细介绍了用于线程、互斥锁、条件变量和套接字的包装门面。后续模式，如 Reactor（179）、Proactor（215）、Acceptor-Connector（285）、分层锁定（333）、活动对象（369）和监视器对象（399），在其自身实现中使用这些包装门面。因此，我们建议您先阅读 Wrapper Facade。

- Component Configurator 设计模式（75）允许应用程序在运行时链接和取消链接其组件实现，而无需静态地修改、重新编译或重新链接应用程序。具有高可用性要求的应用程序，例如执行在线事务处理或实时工业过程自动化的任务关键型系统，通常需要这种灵活的配置能力。因此，Component Configurator 涉及服务配置和服务演进的方面。

本节中的其他模式，特别是 Extension Interface（141）和 Interceptor（109），可以使用 Component Configurator 模式将各种服务角色（重新）配置为应用程序进程中的组件，而无需关闭并重新启动正在运行的应用程序进程。

- Interceptor 架构模式（109）允许服务以透明方式添加到框架中，并在发生某些事件时自动触发。因此，Interceptor 为框架自身的演进做好了准备，以容纳在框架原始开发期间未配置甚至未知的服务。Interceptor 还允许其他应用程序将组件和服务与框架的实例集成。从框架实例的角度来看，此类服务通常是“带外”或特定于应用程序的，但对于使用框架的应用程序的高效和正确运行至关重要。

- Extension Interface 设计模式（141）在开发人员扩展或修改现有组件的服务功能时，防止接口“臃肿”和客户端代码断裂。多个扩展接口可以附加到同一组件。Extension Interface 既解决了组件和服务演进的挑战，也为客户端提供了对组件功能的授权和特定于角色的访问。

服务访问和配置的主题涉及本节模式所未涵盖的更多挑战。这些挑战包括：

- 通过本地代理中介对远程服务的访问

- 管理服务的生命周期，在分布式系统中定位服务以及

- 控制服务器可为其托管的服务实现提供的操作系统和计算资源

文献中的其他模式也解决了这些问题，例如 Activator [Sta00]、Evictor [HV99]、Half Object plus Protocol [Mes95]、Locator [JK00]、Object Lifetime Manager [LGS99] 和 Proxy [POSA1] [GoF95]。这些模式补充了本节介绍的模式，并共同描述了结构良好的分布式系统应用于配置和提供其服务访问的关键原则。

本页故意留空

## Wrapper Facade

Wrapper Facade 设计模式将现有非面向对象 API 提供的功能和数据封装在更简洁、健壮、可移植、可维护且内聚的面向对象类接口中。

### 示例

考虑一个分布式日志服务的服务器，它使用面向连接的 TCP 协议 [Ste98] 并发处理多个客户端。要记录数据，客户端必须向服务器传输地址发送连接请求，该地址由 TCP 端口号和 IP 地址组成。在日志服务器中，一个被动模式套接字句柄工厂监听此地址上的连接请求。套接字句柄工厂接受连接请求并创建一个数据模式套接字句柄，用于标识该客户端的传输地址。此句柄被传递给服务器，服务器随即生成一个日志处理程序线程来处理客户端日志请求。

客户端连接后，它向服务器发送日志请求。日志处理程序线程通过其已连接的套接字句柄接收这些请求。然后它在日志处理程序线程中处理这些请求，并将请求写入日志文件。

![](img/684ff3675353cc8b1d0fe86cb788627a_79_0.png)

开发此日志服务器的常见方法是使用低级 C 语言 API，例如 Solaris 线程 [EKBF+92] 和 Sockets [Ste98]，来编程服务器的线程、同步和网络通信功能。但是，如果日志服务器在多个平台上运行，低级 API 中的函数和数据会存在差异，操作系统和编译器的功能及缺陷也会不同。开发人员通常处理这些



通过在整个代码中插入条件编译指令（例如 C/C++ #ifdefs）来处理差异。例如，以下代码说明了一个使用 #ifdefs 在 Solaris 和 Windows NT 上运行的日志服务器：

```
#if defined (_WIN32)
#include <windows.h>
#define
typedef unsigned int WIN32;
#endif /* _WIN32 */
// Keep track of number of logging requests.
static int request_count_ = 0;
// Look up the service...
#if defined (_WIN32)
HANDLE REQUEST_REPLY_LOCK;
#else
sigset_t signal_set_;
#endif /* _WIN32 */
// Maximum size of a logging record
enum { MAX_LOGGING_RECORD = 1024 };
// Port number to listen on for requests.
static const int LOGGING_PORT = 10000;
// Entry point that writes logging records...
int main (int argc, char *argv[])
{
    // Entry point that processes logging records...
    static int svc (void)
    {
        // One client connection.
        HANDLE h = INVALID_HANDLE_VALUE;
        // ...
        if (n <= 0) return (-1);
    }
}
```

```
#if defined (_WIN32)
HANDLE REQUEST_REPLY_LOCK;
#else
sigset_t signal_set_;
#endif /* _WIN32 */
// Maximum size of a logging record
enum { MAX_LOGGING_RECORD = 1024 };
// Port number to listen on for requests.
static const int LOGGING_PORT = 10000;
// Main driver function for the server.
int main (int argc, char *argv[])
{
    // Make the server a "daemon" process...
    if (daemon (...) == -1)
    // ...
    // Create a local endpoint of communication.
    Logging_Acceptor logging_acceptor;
    // ...
    // Main server event loop.
    for (;;)
    logging_acceptor.handle_events ();
    // ...
    #if defined (_WIN32)
    Logging_Handler *logging_handler;
    #else
    Logging_Handler *logging_handler;
    #endif
    // ...
    // Spawn a new thread that runs the server
    Logging_Handler *logging_handler =
    new Logging_Handler (LOGGING_PORT);
    // ...
    return 0;
}
```

上述设计可能适用于短暂的、'一次性'的原型 [FoYo99]。然而，对于需要长期维护和增强的软件来说，它是不够的。使用条件编译指令和直接编程低级 API 会使代码变得不必要地难以理解、调试、移植、维护和演变。

通过将特定于平台的声明（例如 mutex 和 socket 类型）移至单独的配置头文件，可以缓解某些问题。然而，此解决方案不完整，因为分离特定于平台的 API（例如线程创建调用）的使用的 #ifdefs 仍然会污染应用程序代码。支持新平台也需要修改特定于平台的声明，无论它们是直接包含在应用程序代码中还是分离到配置文件中。

几种著名的设计模式解决了类似的问题，但不幸的是，它们无法帮助解决上述问题。例如，Facade [GoF95] 封装面向对象子系统，而不是较低级别的非面向对象 API。Decorator [GoF95] 通过透明地附加额外职责来动态扩展对象，这会带来不必要的性能开销。Bridge 和 Adapter [GoF95] 也引入了额外的间接层，可能会产生开销。因此，这些模式通常不适合封装现有的较低级别非面向对象 API，在这种情况下，解决方案的效率可能比动态可扩展性更重要。

## 上下文

访问现有非面向对象 API 提供的机制或服务的可维护和可演进的应用程序。

## 问题

应用程序通常使用非面向对象的操作系统 API 或系统库来编写。这些 API 访问网络和线程编程机制，以及用户界面或数据库编程库。尽管这种设计很常见，但它通过未解决以下因素给应用程序开发人员带来问题：

- 简洁的代码通常比冗长的代码更健壮，因为它更易于开发和维护。使用支持更高级别特性（例如构造函数、析构函数、异常和垃圾回收）的面向对象语言，可以降低常见编程错误的可能性。然而，直接使用较低级别函数式 API 进行编程的开发人员往往会反复重写大量冗长且容易出错的软件。

- 我们日志服务器示例中在 main() 函数里创建和初始化接受器套接字的代码容易出错。此外，这些错误很微妙，例如未能将 sock_addr 初始化为零，或未使用 htons() 宏将 LOGGING_PORT 编号转换为网络字节序 [Sch92]。C 语言缺乏构造函数和析构函数，也使得难以确保资源被正确分配和释放。例如，请注意，如果 write_record() 函数返回 -1，则序列化对 request_count 访问的锁将不会被正确释放。

- 可移植或可以轻松移植到不同操作系统、编译器和硬件平台的软件有助于提高产品市场份额。尽管重用现有的较低级别 API 可能需要部分软件开发工作，但直接使用较低级别 API 编程的应用程序通常不可移植。在同一操作系统或编译器的不同版本之间使用较低级别 API 进行编程也可能因软件版本间缺乏源级或二进制级兼容性而不可移植 [Box97]。

- 我们的日志服务器示例对多个不可移植的操作系统线程和网络编程 C API 有硬编码依赖。例如，Solaris 的 thr_create()、mutex_lock() 和 mutex_unlock() 函数不可移植到 Win32 平台。尽管该代码是准可移植的——它也可以在 Win32 平台上编译和运行——但存在各种微妙的可移植性问题。特别是，Win32 平台上会出现资源泄漏，因为没有等同于 Solaris thr_detached 功能的东西，该功能会生成一个“分离”线程，其退出状态不会被线程库保留 [Lew95]。

- 改善软件可维护性有助于降低生命周期成本。然而，直接针对低级非面向对象 API 编写的程序通常难以维护。例如，C 和 C++ 开发人员通常通过在应用程序源代码中嵌入条件编译指令来解决可移植性问题。不幸的是，在所有使用点通过条件编译来处理特定于平台的差异会增加软件的物理设计复杂性 [Lak95]。例如，特定于平台的细节会散布在整个应用程序源文件中。

- 我们的日志服务器维护工作受到处理 Win32 和 Solaris 可移植性的 #ifdefs 的阻碍，例如 Win32 和 Solaris 上套接字类型的差异。通常，针对此类低级 C API 进行编程的开发人员必须深入了解许多操作系统特性，才能维护和演进其代码。

- 内聚的组件更易于学习、维护和增强。然而，低级 API 很少被组织成内聚组件，因为像 C 这样的语言缺乏类、命名空间或包等特性。因此，难以识别低级 API 的范围。使用非内聚的独立函数 API 进行编程也会将通用代码散布在整个应用程序中，使得难以“插入”支持不同策略和机制的新组件。

- Socket API 特别难学，因为 Socket 库中的几十个 C 函数缺乏统一的命名约定。例如，socket()、bind()、listen()、connect() 和 accept() 相互关联这一点并不明显。其他低级网络编程 API（例如 TLI）通过在每个函数前加上通用函数前缀（例如 TLI API 中每个函数前的 t_ 前缀）来解决此问题。然而，使用通用前缀本身并不能使 TLI API 比 Sockets 更“可插拔”。它仍然是一个低级函数式 API，而不是一个更内聚的面向对象类接口。

通常，直接针对非面向对象 API 进行编程来开发应用程序，对于需要长期维护和演进的软件来说是一种糟糕的设计选择。

## 解决方案

避免直接访问非面向对象 API。对于非面向对象 API 中的每组相关函数和数据，创建一个或多个包装门面类，将这些函数和数据封装在面向对象包装门面提供的更简洁、健壮、可移植和可维护的方法中。





## Structure

Wrapper Facade 模式中有两个参与者：

Functions 是现有非面向对象 API 的构建块。它们提供独立的服务或机制，并操作作为参数传递或通过全局变量访问的数据。

Wrapper Facade 是一组或多个面向对象类的集合，用于封装现有函数及其关联数据。这些类导出一个内聚的抽象，提供特定类型的功能。每个类在该抽象中代表特定角色。

Wrapper Facade 类中的方法通常将应用程序调用转发到一个或多个函数，并将数据作为参数传递。数据通常隐藏在 Wrapper Facade 的私有部分中，客户端应用程序无法访问。编译器随后可以强制执行类型安全，因为原始数据类型（如指针或整数）被封装在强类型的 Wrapper Facade 中。

| 类 | 协作者 | 类 | 协作者 |
| :--- | :--- | :--- | :--- |
| Wrapper Facade | API 函数 | API 函数 | |
| **职责** | | **职责** | |
| 使用内聚的面向对象抽象封装非面向对象函数和数据结构 | | 通过定义良好的 API 提供单一服务 | |

下面的类图说明了 Wrapper Facade 的结构：

![](img/684ff3675353cc8b1d0fe86cb788627a_84_0.png)

## Dynamics

Wrapper Facade 模式中的协作通常很简单：

- 应用程序代码调用 Wrapper Facade 实例上的方法。
- Wrapper Facade 方法将请求及其参数转发给它封装的一个或多个较低级别的 API 函数，并传递底层函数所需的任何内部数据。

![](img/684ff3675353cc8b1d0fe86cb788627a_85_0.png)

## Implementation

本节描述实现 Wrapper Facade 模式所涉及的活动。某些活动可能需要多次迭代才能识别和实现合适的 Wrapper Facade 抽象。为了减少书中其他部分的重复，我们在本节中对互斥量、条件变量、Sockets 和线程的具体 Wrapper Facade 进行了深入讨论。尽管这在一定程度上延长了当前章节，但本书中其他模式的实现示例（包括 Acceptor-Connector (285)、Strategized Locking (333)、Thread-Specific Storage (475) 和 Monitor Object (399））都通过使用这些 Wrapper Facade 而得到简化。

- 1 识别现有低级 API 中的内聚抽象及其关系。成熟的低级 API 包含定义许多内聚抽象并清晰映射到面向对象类和方法的函数和数据结构。常见示例包括 Win32 同步和线程的 C API、POSIX 网络编程以及 X Windows GUI 事件分发。然而，由于 C 等语言缺乏数据抽象，这些现有 API 中的函数之间的关系可能不清楚。因此，实现 Wrapper Facade 模式的第一项活动是识别现有 API 中的内聚抽象及其关系。

我们日志服务器的原始实现仔细使用了许多提供多个内聚操作系统机制（如同步和网络通信）的低级函数。例如，Solaris 的 mutex_lock() 和 mutex_unlock() 函数与互斥同步抽象相关联。同样，socket()、bind()、listen() 和 accept() 函数在网络编程抽象中扮演各种角色。

如果现有函数和数据结构是作为一次性代码或通过渐进式增长 [FoY099] 开发的，它们可能几乎没有或没有内聚抽象。在这种情况下，如果可能，应在继续实现 Wrapper Facade 模式之前对代码进行重构 [Opd92] [FBBR099]。

- 2 将内聚的函数组聚类到 Wrapper Facade 类和方法中。此活动定义一个或多个类抽象，以保护应用程序免受低级数据表示、函数语法的任意变化以及其他实现细节的影响。它可以分解为五个子活动：

- 2.1 创建内聚类。我们首先为与特定抽象相关的每组现有非面向对象 API 定义一个或多个 Wrapper Facade 类。用于创建内聚类的常见标准包括以下内容：

  - 将高度内聚的函数和数据合并到单独的类中，同时尽量减少类之间不必要的耦合。内聚函数的示例是那些操作常见数据结构（如 Socket、文件或信号集 [Ste98]）的函数。

  - 识别底层函数和数据中的共同方面和可变方面 [Cope98]。共同方面包括同步、线程、内存管理、寻址和操作系统平台 API 等机制。可变方面通常包括这些机制的实现。只要有可能，应将函数和数据中的变化分解为类，以在统一接口后隔离变化，从而增强可扩展性。

一般来说，如果原始 API 包含广泛的相关函数，则可能需要创建多个 Wrapper Facade 类以正确分离关注点。

- 2.2 将多个单独函数合并为单个方法。除了将现有函数分组到类中，将多个单独函数合并为每个 Wrapper Facade 类中较少数量的方法也可能有用。合并可用于确保一组较低级别的函数按适当顺序调用，如同模板方法模式 [GoF95] 所示。

- 2.3 如果可能，自动化创建和销毁操作。较低级别的 API 通常要求程序员显式调用函数来创建和销毁实现 API 实例的数据结构。然而，此过程容易出错，因为开发人员可能会在代码的一个或多个路径中忘记调用这些函数。因此，更强健的方法是利用面向对象语言（如 C++ 和 Java）提供的隐式创建和销毁操作功能。事实上，能够自动创建和销毁对象往往足以证明使用 Wrapper Facade 模式的合理性，即使 Wrapper Facade 方法仅将控制权转发给较低级别的函数调用。

- 2.4 选择间接级别。大多数 Wrapper Facade 类只是将其方法调用转发给底层低级函数，如上所述。如果 Wrapper Facade 方法可以隐式或显式内联，那么与直接调用低级函数相比，运行时无需间接开销。也可以通过使用动态绑定方法或其他形式的多态性来分发 Wrapper Facade 实现，从而添加另一级间接性。在这种情况下，Wrapper Facade 类扮演桥接模式 [GoF95] 中抽象类的角色。

- 2.5 确定在哪里封装任何平台特定的变化。Wrapper Facade 模式的常见用途是尽量减少应用程序代码中的平台特定变化。尽管 Wrapper Facade 方法实现可能在不同操作系统平台上有所不同，但它们应提供统一的、与平台无关的接口。存在平台特定变化的地方，可以通过条件编译或单独的目录来封装：

  - 条件编译可用于在不同的 Wrapper Facade 类方法实现之间进行选择。当 #ifdefs 散布在整个应用程序代码中时，使用条件编译既不优雅又乏味。然而，如果条件编译局限于少数平台-



特定的包装器外观类或文件不会被应用程序开发人员直接访问。当条件编译与自动配置工具（例如 GNU `autoconf`）结合使用时，平台无关的包装器外观可以在单个源文件中创建。只要该文件中支持的变体数量不庞大，因此条件编译可以帮助本地化变体并简化维护。

- 可以使用单独的目录来提取不同的包装器外观实现，从而最大限度地减少条件编译或完全避免它。例如，每个操作系统平台都可以有自己的目录，其中包含特定于平台的包装器外观的实现。语言处理工具可用于在编译时从相关目录中包含适当的包装器外观类。要获得不同的实现，可以向编译器提供不同的包含路径。此策略避免了上述条件编译的问题，因为它将各种替代实现物理解耦到单独的目录中。

选择策略取决于包装器外观接口和实现变更的频率。如果变更频繁，为每个平台更新条件编译部分可能会很耗时。同样，即使更改仅对一个平台是必要的，所有依赖受影响文件的文件都将被重新编译。因此，随着支持的不同平台数量增加，使用条件编译变得越来越复杂。然而，无论选择哪种策略，维护包装器外观实现的负担都应由包装器外观开发人员承担，而不是应用程序开发人员。

- 为了简化我们的日志服务器实现，我们定义了封装现有低级 C API（用于互斥量、套接字和线程）的包装器外观。每个包装器外观说明了如何系统地解决上述各种设计问题。我们专注于为 C 函数定义包装器外观，因为 C 用于定义流行的操作系统 API，例如 POSIX 或 Win32。但是，相同的设计原则和技术可以应用于其他非面向对象语言，例如 FORTRAN、Ada 83、Scheme 或 Pascal，以及非操作系统 API，例如 X Windows 或 ODBC 数据库工具包 [San98]。

### 互斥量包装器外观。

我们首先定义一个 Thread_Mutex 抽象，它使用统一且可移植的类接口封装 Solaris 互斥函数。

```
class Thread_Mutex {
public:
    Thread_Mutex ()
        { mutex_init (&mutex__, USYNC_THREAD, 0); }
    ~Thread_Mutex () { mutex_destroy (&mutex__); }

    void acquire () { mutex_lock (&mutex__); }
    void release () { mutex_unlock (&mutex__); }

private:
    // Solaris-specific Mutex mechanism.
    mutex_t mutex__;

    // Disallow copying and assignment.
    Thread_Mutex (const Thread_Mutex &);
    void operator= (const Thread_Mutex &);

    // Define a <Thread_Condition> as a friend so it can
    // access mutex__.
    friend class Thread_Condition;
};
```

请注意，我们如何在 Thread_Mutex 类中将复制构造函数和赋值运算符定义为私有方法。这种 C++ 惯用法确保应用程序程序员不会意外地复制或分配一个 Thread_Mutex 给另一个 [Mey98] [Str97]。复制互斥量是语义上无效的操作，但较弱类型的 C 编程 API 错误地允许了该操作。因此，我们的 Thread_Mutex 包装器外观提供了比直接编程到较低级别的 Solaris 同步函数更不容易出错的互斥接口。

通过定义 Thread_Mutex 类接口，然后编写应用程序来使用它，而不是使用较低级别的本机操作系统 C API，我们可以更轻松地将包装器外观移植到其他平台。例如，相同的 Thread_Mutex 接口可以实现为在 Win32 上运行：

```
class Thread_Mutex {
public:
    Thread_Mutex ()
        { InitializeCriticalSection (&mutex_); }
    ~Thread_Mutex ()
        { DeleteCriticalSection (&mutex_); }

    void acquire () { EnterCriticalSection (&mutex_); }
    void release () { LeaveCriticalSection (&mutex_); }

private:
    // Win32-specific Mutex mechanism.
    CRITICAL_SECTION mutex_;

    // Disallow copying and assignment.
    Thread_Mutex (const Thread_Mutex &);
    void operator= (const Thread_Mutex &);
};
```

当然，Thread_Mutex 的完整实现将各种 mutex_t 和 CRITICAL_SECTION 函数的平台特定错误处理返回值映射到可移植的 C++ 异常。

如前所述，我们可以通过使用条件编译和 #ifdef 包装 Thread_Mutex 方法实现来同时支持多个操作系统。如果由于支持的平台数量而使条件编译变得笨拙，则可以将不同的 Thread_Mutex 实现提取到单独的目录中。在这种情况下，可以指示编译器和预处理器等语言处理工具在编译期间将适当的平台特定变体包含到应用程序中。

### 条件变量包装器外观。

条件变量是协作线程用于暂时挂起自身的同步机制，直到涉及线程间共享数据的条件表达式达到所需状态 [IEEE96]。我们在此描述条件变量的包装器外观，因为它们通常与上述描述的 Thread_Mutex 包装器外观结合使用。虽然我们的日志服务器示例不使用条件变量，但书中的其他模式使用它们，例如 Strategized Locking (333)、Leader/Followers (447) 和 Monitor Object (399)。

如上所述，条件变量始终与互斥量结合使用，客户端线程在评估条件表达式之前必须获取该互斥量。如果条件表达式为假，客户端会在条件变量上挂起自身并原子地释放互斥量，以便其他线程可以更改共享数据。当协作线程更改此数据时，它可以通知条件变量，该条件变量会原子地恢复先前在条件变量上挂起自身的线程。然后线程重新获取与条件变量关联的互斥量。

在重新获取其互斥量后，新恢复的线程接下来会重新评估其条件表达式。如果共享数据已达到所需状态，则线程继续。否则，它会再次在条件变量上挂起自身，直到被恢复。此过程可以重复，直到条件表达式变为真。

一般来说，当需要复杂的条件表达式或调度行为时，将互斥量与条件变量结合使用比仅使用互斥量更合适。例如，条件变量可用于实现同步消息队列，如 Monitor Object 模式示例 (399) 所示。在这种情况下，一对条件变量用于在消息队列已满时协作性地阻塞生产者线程，并在队列为空时阻塞消费者线程。

以下 Thread_Condition 类是一个包装器外观，它使用 Solaris 条件变量 API 实现：

```
class Thread_Condition {
  public:
    // Initialize the condition variable and
    // associate it with the <mutex_>.
    Thread_Condition (const Thread_Mutex &m) : mutex_ (m)
      { cond_init (&cond_, USYNC_THREAD, 0); }

    // Destroy the condition variable.
    ~Thread_Condition () { cond_destroy (&cond_); }

    // Wait for the <Thread_Condition> to be notified
    // or until <timeout> has elapsed. If <timeout> == 0
    // then wait indefinitely.
    void wait (Time_Value &timeout = 0) {
      cond_timedwait (&cond_, &mutex_.mutex_,
                      ? 0 : timeout->msec ());
    }
}
```





```
class Thread_Condition {
  // Notify one thread waiting on <Thread_Condition>.
  void notify () { cond_signal (&cond_); }

  // Notify all threads waiting on <Thread_Condition>.
  void notify_all () { cond_broadcast (&cond_); }

private:
  // Solaris condition variable.
  cond_t cond_;

  // Reference to mutex lock.
  const Thread_Mutex &mutex_;
};
```

构造函数初始化条件变量，并将其与作为参数传递的 Thread_Mutex 关联。析构函数销毁条件变量，从而释放已分配的资源。请注意，互斥锁不由 Thread_Condition 拥有，因此不会在析构函数中销毁。

当由客户端线程调用时，wait() 方法原子地执行以下两个步骤：

- 它释放关联的互斥锁，并且
- 它原子地挂起自身，最多等待一个超时时间，直到 Thread_Condition 对象被另一个线程通知。

notify() 方法恢复一个正在等待 Thread_Condition 的线程。同样，notify_all() 方法通知当前正在等待 Thread_Condition 的所有线程。mutex_lock 会在 wait() 方法返回到其客户端线程之前重新获取，无论是因为条件变量已被通知还是因为超时已过期。

### Socket 包装门面。

我们的下一个包装门面封装了 Socket API。此 API 比 Solaris 互斥锁 API [Sch92] 更大且更具表现力。因此，我们必须定义一组相关的包装门面类来封装 Sockets。我们首先定义一个 typedef 和一个宏，以隐藏一些 UNIX/POSIX 和 Win32 的可移植性差异：

```
typedef int SOCKET;
const int INVALID_HANDLE_VALUE = -1;
```

SOCKET 和 INVALID_HANDLE_VALUE 已在 Win32 API 中定义。因此，我们可以使用 #ifdefs 将它们集成，也可以使用单独的平台特定目录，如前面在实现活动 2.5（55）中讨论的那样。

接下来，我们定义一个 INET_Addr 类，用于封装互联网域地址结构体：

```
class INET_Addr {
  public:
    INET_Addr (u_short port, u_long addr) {
      // Set up the address to become a server.
      memset ((&addr_, 0, sizeof addr_);
      addr_.sin_family = AF_INET;
      addr_.sin_port = htons (port);
      addr_.sin_addr.s_addr = htonl (addr);
    }

    u_short get_port () const { return addr_.sin_port; }

    u_long get_ip_addr () const
      { return addr_.sin_addr.s_addr; }

    sockaddr *addr () const
      { return reinterpret_cast <sockaddr *> (&addr_); }

    size_t size () const { return sizeof (addr_); }

    // ...
  private:
    sockaddr_in addr_;
};
```

请注意，INET_Addr 构造函数消除了几种常见的 Socket 编程错误。例如，它将 sockaddr_in 字段初始化为零，并通过自动应用 htons() 和 htonl() 宏来确保 TCP 端口号和 IP 地址转换为网络字节序 [Ste98]。

下一个包装门面类 SOCK_Stream 封装了应用程序可以在已连接的 Socket 句柄上调用的 I/O 操作，例如 recv() 和 send()：

```
class SOCK_Stream {
  public:
    // Default and copy constructor.
    SOCK_Stream () : handle_ (INVALID_HANDLE_VALUE) { }
    SOCK_Stream (SOCKET h) : handle_ (h) { }

    // Automatically close the handle on destruction.
    ~SOCK_Stream () { close (handle_); }

    // Set/get the underlying SOCKET handle.
    void set_handle (SOCKET h) { handle_ = h; }
    SOCKET get_handle () const { return handle_; }

    // Regular I/O operations.
    ssize_t recv (void *buf, size_t len, int flags);
    ssize_t send (const char *buf, size_t len, int flags);

    // I/O operations for "short" receives and sends.
    ssize_t recv_n (char *buf, size_t len, int flags);
    ssize_t send_n (const char *buf, size_t len,
    int flags);

    // ... other methods omitted.

  private:
    // Socket handle for exchanging socket data.
    SOCKET handle_;
};
```

如前面在实现活动 2.3（55）中讨论的那样，该类利用 C++ 析构函数的语义，确保当 SOCK_Stream 对象超出作用域时，Socket 句柄会自动关闭。此外，send_n() 和 recv_n() 方法可以处理网络特性，例如“短”发送和接收操作。

SOCK_Stream 对象可以通过一个名为 SOCK_Acceptor 的连接工厂创建，该工厂封装了 Socket 连接的被动建立。SOCK_Acceptor 构造函数初始化被动模式的接受器 Socket，以在 sock_addr 地址上监听。SOCK_Acceptor::accept() 方法是一个工厂，它使用新连接的 Socket 句柄初始化 SOCK_Stream 参数：

```
class SOCK_Acceptor {
public:
// Initialize a passive-mode acceptor socket.
SOCK_Acceptor (const INET_Addr &addr) {
// Create a local endpoint of communication.
handle_ = socket (PF_INET, SOCK_STREAM, 0);
// Associate address with endpoint.
bind (handle_, addr.addr (), addr.size ());
// Make endpoint listen for connections.
listen (handle_, 5);
};

// A second method to initialize a passive-mode
// acceptor socket, analogously to the constructor.
void open (const INET_Addr &sock_addr) { /* ... */ };

// Accept a connection and initialize the <stream>.
void accept (SOCK_Stream &s) {
 s.set_handle (accept_handle_ (0, 0));
}
private:
 SOCKET handle_; // Socket handle factory.
};
```

请注意，SOCK_Acceptor 的构造函数应用了实现活动 2.2（55）中讨论的策略，以确保始终一起且按正确顺序调用底层 socket()、bind() 和 listen() 函数。

一套完整的 Socket [Sch97] 包装门面还将包括一个 SOCK_Connector，它封装了主动建立连接的逻辑。SOCK_Acceptor 和 SOCK_Connector 类是具体的 IPC 机制，可用于实例化 Acceptor-Connector 模式（285）中描述的通用接受器和连接器类，以执行连接建立。

### Thread 包装门面。

我们的最后一个包装门面封装了不同操作系统平台上可用的操作系统线程 API，包括 Solaris 线程、POSIX Pthreads 和 Win32 线程。这些 API 存在微妙的语法和语义差异。例如，Solaris 和 POSIX 线程可以以“分离”模式生成，而 Win32 线程则不能。但是，可以提供一个 Thread_Manager 包装门面，以统一的方式封装这些差异。下面的 Thread_Manager 包装门面（它是一个 Singleton [GoF95]）说明了为 Solaris 线程实现的 spawn 方法：

```
class Thread_Manager {
public:
 // Singleton access point.
 Thread_Manager *instance ();

 // Spawn a thread.
 void spawn (void *(*entry_point_function) (void *),
 void *arg = 0, long flags = 0,
 long stack_size = 0,
 void **stack_pointer = 0,
 thread_t *t_id = 0) {
 thread_t t;
 if (t_id == 0)
 t_id = &t;

 thr_create
     (stack_size, stack_pointer,
      entry_point_function, arg, flags, t_id);
 }
} // ... Other methods omitted.
```

Thread_Manager 类还提供用于连接和取消线程的方法，这些方法可以移植到其他操作系统。

- 3 考虑允许应用程序受控地访问实现细节。定义包装门面的一个好处是使编写错误或不可移植的应用程序变得困难。例如，包装门面可以保护应用程序免受容易出错或特定于平台的实现细节的影响，例如 Socket 是表示为指针还是整数。但是，可能会出现这种情况：额外的抽象和类型安全实际上会阻止程序员以设计者未预料的有用方式使用包装门面。这种体验可能会令人沮丧，并可能阻止程序员利用包装门面的其他好处。

解决“过度”抽象问题的常见方法是提供“逃生舱”机制或开放实现技术，例如 AOP [KLM+97]。这种设计允许应用程序以受控的方式访问实现细节。

- SOCK_Stream 类定义了一组用于设置和获取底层 SOCKET 句柄的方法：

```
class SOCK_Stream {
public:
    // Set/get the underlying SOCKET handle.
    void set_handle (SOCKET h) { handle_ = h; }
    SOCKET get_handle () const { return handle_; }
}
```

这些方法可用于设置和获取某些 Socket 选项，例如原始 Socket 包装门面未定义的对“带外”数据 [Ste98] 的支持。

当然，逃生舱机制应谨慎使用，因为它们会降低可移植性并增加出错的可能性，从而抵消包装门面模式的关键优势。如果应用程序在类似情况下反复使用某些逃生舱，这可能表明应将显式方法添加到包装门面的公共接口中。

### 扩展接口




pattern [141] 定义了添加这些新方法而不干扰现有客户端的技术。

- 4 开发错误处理机制。底层 C 操作系统函数 API 经常使用返回值和整数代码，例如 errno，将错误返回给调用代码。然而，如果调用者不检查函数调用的返回状态，这种技术可能会出错。

报告错误的一种更优雅的方式是使用异常处理。许多编程语言，例如 C++ 和 Java，将异常处理作为基本的错误报告机制。它也用于某些操作系统，例如 Win32 [Sol98]。将异常处理作为包装器门面类的错误处理机制有几个好处：

- 它是可扩展的，例如通过在 C++ 和 Java 中定义异常类层次结构。

- 它能够清晰地将错误处理与正常处理解耦。错误处理信息既不会显式传递给操作，应用程序也不能因未检查函数返回值而意外忽略异常。

- 它可以是类型安全的。在 C++ 和 Java 等语言中，异常可以以强类型方式抛出和捕获。

```
class System_Ex : public exception {
    public:
    // Map <os_status> into a platform-independent error
    // or condition status and store it into <error_>.
    System_Ex (int os_status) (/* ... */ )
    // Platform-independent error or condition status.
    int status () const { return status_; }
    // ...
    private:
    // Store platform-independent error/condition status.
    int status_;
};
```

平台无关的错误和条件可以通过宏或常量定义，这些宏或常量映射到所有操作系统上的唯一值。例如，第 57 页所示的 Solaris 上 Thread_Mutex::acquire() 方法的实现可以写成如下形式：

```
void Thread_Mutex::acquire () {
    int result = mutex_lock (&mutex_);
    if (result == 0) { throw System_Ex (result); }
}
```

不幸的是，为包装器门面类使用异常处理存在几个缺点：

- 并非所有语言或实现都提供异常处理。例如，C 不定义异常模型，某些 C++ 编译器不实现异常。

- 各种语言以不同方式实现异常。因此，当不同语言编写的组件抛出异常时，将它们集成可能会很困难。使用专有异常处理机制，例如 Windows NT 的结构化异常处理 [Sol98]，也会降低使用这些机制的应用程序的可移植性。

- 如果 C++ 或 Java 代码块有多个退出路径 [Mue96]，资源管理可能会变得复杂。如果语言或编程环境不支持垃圾回收，则必须注意确保在抛出异常时删除动态分配的对象。

- 异常处理实现不佳即使在未抛出异常时也会带来时间或空间开销 [Mue96]。这种开销对于必须高效且内存占用小的嵌入式系统来说是个问题 [GS98]。

异常处理的缺点对于封装内核级设备驱动程序或必须在多个平台上运行的低级操作系统 API 的包装器门面来说尤其成问题 [Sch92]，例如上面描述的互斥体、Socket 和线程包装器门面。系统级包装器门面的常见错误处理机制 [Sch97] 基于 Thread-Specific Storage 模式 [475] 并与 errno 配合使用。该解决方案高效、可移植且线程安全，尽管比使用 C++ 异常更具侵入性且可能更容易出错。

- 5 定义相关的辅助类（可选）。在将低级 API 封装到包装器门面类后，通常可以创建其他辅助类来进一步简化应用程序开发。这些辅助类的好处通常只有在应用 Wrapper Facade 模式将低级函数及其关联数据聚合到类中后才会显现。

在我们的日志示例中，可以利用分层锁定模式 (333) [Str97] 中定义的 Guard 模板类。该类确保无论方法的控制流如何离开作用域，Thread_Mutex 都能在作用域内正确获取和释放。Guard 类的构造函数获取互斥体，析构函数在作用域内自动释放它：

```
{
  // Constructor of <guard> automatically
  // acquires the <mutex> lock.
  Guard<Thread_Mutex> guard (mutex);
  // ... operations that must be serialized.
  // Destructor of <guard> automatically
  // releases the <mutex> lock.
}
```

由于我们使用类作为 Thread_Mutex 包装器门面，因此可以轻松替换不同类型的锁定机制，同时仍使用 Guard 的自动锁定和解锁协议。例如，可以用 Process_Mutex 类替换 Thread_Mutex 类：

```
// Acquire a process-wide mutex.
Guard<Process_Mutex> guard (mutex);
```

使用低级 C 函数和数据结构而非 C++ 类，要实现这种程度的'pluggability'要困难得多。主要问题是，函数和数据缺乏语言对内聚性的支持，而 C++ 类则天然提供这种支持。

## 示例已解决

下面的代码展示了我们的日志服务器的 logging_handler() 函数，该函数已重写为使用实现部分中描述的用于互斥体、Socket 和线程的包装器门面。为了方便与原始代码进行比较，我们以两列表格的形式呈现它，左列是示例部分中的原始代码，右列是新代码

```
#if defined (_WIN32)
#include <windows.h>
#pragma warning (disable : 4786)
#else
#include <unistd.h>
#define UINT32
#include <thread.h>
#include <time.h>
#include <sys/socket.h>
#include <sys/select.h>
#include <sys/time.h>
#include <memory.h>
#endif /* _WIN32 */
```

```
// Keep track of number of logging requests.
static int request_count;
```

```
// Maximum size of a logging record.
// First-come, first-served The length
// (stored as a 32-bit integer) of
static const int IOLOG_RECORD_MAX = 1024;
```

```
// Entry point that writes logging records.
int * ... logging_port (void *)
{
...
} // one client connection.
```

```
#if defined (_WIN32)
void *
logging_handler (void *arg)
{
SOCKET h = reinterpret_cast <SOCKET> (arg);
for (;;)
{
if ((n = recv (h, ...
}
return 0;
#endif /* _WIN32 */
```

```
#if defined (_WIN32)
void *
logging_handler (void *arg)
{
SOCKET h = reinterpret_cast <SOCKET> (arg);
for (;;)
{
if ((n = recv (h, ...
}
return 0;
#endif /* _WIN32 */
```

```
#include "Thread_Manager.h"
#include "Thread_Mutex.h"
#include "Time_Value.h"
#include "INET_Addr.h"
#include "Log_Record.h"
#include "SOCK_Acceptor.h"
#include "SOCK_Stream.h"
```

```
// Keep track of number of logging requests.
static int request_count;
```

```
// Maximum size of a logging record.
// First-come, first-served The length
// (stored as a 32-bit integer) of
static const int IOLOG_RECORD_MAX;
```

```
// Entry point that writes logging records.
void * logging_handler (void *arg) {
SOCKET h = reinterpret_cast <SOCKET> (arg);
for (;;)
{
if ((n = recv (h, ...
}
return 0;
} // Destructor of <stream> closes down <h>.
```

右列代码解决了左列代码所示的问题。例如，`SOCK_Stream` 和 `Guard` 的析构函数将分别关闭 socket 句柄并释放 `Thread_Mutex`，无论代码块以何种方式退出。该代码也更易于理解、维护和移植，因为它更简洁且未使用平台特定的 API。

类似于 `logging_handler()` 函数，下面我们呈现一个两列表格，比较 `main()` 函数的原始代码与使用包装器门面的新代码：

```cpp
// Main driver function for the server.
int main (int argc, char *argv[]) {
  // Handle UNIX/Win32 portability.
  WSADATA wsadata;
  SOCKET acceptor;
  WORD wVersionRequested = MAKEWORD (2, 0);
  // Initialize the Windows socket library.
  if (WSAStartup (wVersionRequested, &wsadata)
      != ERROR_SUCCESS)
    return -1;
#endif /* WIN32 */
// Create a passive-mode socket endpoint of communication.
ACE_SOCK_Acceptor acceptor;
// Create a socket address for the server to listen at.
sockaddr_in peer_addr;
memset (reinterpret_cast <void *> (&peer_addr), 0,
        sizeof (peer_addr));
peer_addr.sin_family = AF_INET;
peer_addr.sin_addr.s_addr = htonl (INADDR_ANY);
peer_addr.sin_port = htons (DEFAULT_PORT);
// Bind the acceptor to the local port.
if (acceptor.open (reinterpret_cast <sockaddr *>
                   (&peer_addr),
                   sizeof (peer_addr)) == -1)
  return -1;
// Make endpoint listen for connections.
if (acceptor.listen (DEFAULT_BACKLOG) == -1)
  return -1;
// Handle UNIX/Win32 portability.
#if defined (WIN32)
WSACleanup ();
#endif /* WIN32 */
return 0;
}
```

```cpp
// Main driver function for the server.
int main (int argc, char *argv[]) {
  // Passive-mode acceptor object.
  SOCK_Acceptor server (addr);
  // Main server event loop.
  for (;;) {
    // Accept a connection from a client.
    server.accept (new_stream);
    // Get the underlying handle.
    SOCK_Stream &new_stream_handle =
      server.accept (new_stream);
    // Spawn off a thread-per-connection.
    thread (logging_handler,
            reinterpret_cast <void *> (h),
            THR_DETACHED);
  }
  return 0;
}
```

请注意，使用包装器门面模式的右列版本中，几十行低级条件编译代码消失了。




## 已知用途

Microsoft Foundation Classes (MFC). MFC [Pro99] 提供了一组封装许多底层 C Win32 API 的包装门面。它主要专注于提供实现 Microsoft 文档-视图架构的 GUI 组件，该架构是 [POSA1] 中描述的文档-视图架构的一个变体。

ACE. 实现部分中描述的套接字、线程和互斥体包装门面是对 ACE 框架 [Sch97] 组件的抽象，例如 ACE_SOCK*、ACE_Thread_Manager 和 ACE_Thread_Mutex 类等。

Rogue Wave. Rogue Wave 的 Net.h++ 和 Threads.h++ 类库在多个操作系统平台上为套接字、线程和同步机制实现了包装门面。

ObjectSpace. ObjectSpace 系统工具包还为套接字、线程和同步机制实现了与平台无关的包装门面。

Java 虚拟机和 Java 类库. Java 虚拟机 (JVM) 和各种 Java 类库，例如 AWT 和 Swing [RBV99]，提供了一组封装许多底层本机操作系统调用和 GUI API 的包装门面。

西门子 REFORM. 用于热轧机工艺自动化的 REFORM 框架 [BGHS98] 使用包装门面模式来屏蔽系统的面向对象部分（例如材料跟踪和设定点传输），使其不受用于实际过程控制的神经网络的影响。由于其算法特性，该神经网络使用 C 语言编程，并包含描述自动化过程物理特性的数学模型。

REFORM 框架中定义的包装门面与操作系统机制的包装门面不同，因为它们封装的过程控制 API 处于更高的抽象级别。实际上，神经网络本身就是 REFORM 系统的一部分。然而，与热轧机框架复杂的面向对象高层结构和逻辑相比，其基于函数的 C API 层级较低。因此，REFORM 包装门面与底层操作系统包装门面具有相似的目标和特性：

- 它们提供框架面向对象部分所需的过程控制神经网络的视图和抽象。每个使用神经网络的组件都有一个单独的包装门面。
- 它们隐藏 API 变化。对于框架的不同客户特定实例，神经网络可能有（略有）不同的实现。因此，这些神经网络实现中语义相同的函数可能具有不同的签名。然而，这些差异不影响框架实现。
- 它们确保以正确的顺序调用底层 C 函数。

**由编辑论文集组成的书籍。** 包装门面模式的一个现实示例是由编辑论文集组成的书籍，这些论文被组织成一个或多个“主题”。例如，PLoPD 系列 [PLoPD1] [PLoPD2] [PLoPD3] [PLoPD4] 由单独的论文组成，这些论文被组织成连贯的章节，例如事件处理、容错、应用程序框架设计或并发。因此，对特定主题领域或域感兴趣的读者可以将注意力集中在这些章节上，而不是必须单独定位每篇论文。

## 后果

包装门面模式提供以下优点：

简洁、内聚且强健的高级面向对象编程接口。包装门面模式可用于将底层 API 封装在一组更简洁、内聚的高级面向对象类中。这些抽象减少了应用程序开发的繁琐程度，从而降低了某些类型编程错误的潜在可能性。此外，使用封装消除了因错误使用无类型数据结构（例如套接字或文件句柄）而导致的编程错误。因此，应用程序代码可以使用包装门面正确且统一地访问底层 API。

可移植性和可维护性。可以实现包装门面来屏蔽应用程序开发人员免受底层 API 非可移植方面的影响。包装门面模式还通过用基于逻辑设计实体（例如基类、子类及其关系）的策略取代基于物理设计实体（例如文件和 #ifdefs）的应用程序配置策略，来改善软件结构。与按物理设计相比，按逻辑设计理解、维护和增强应用程序通常要容易得多 [Lak95]。

**模块性、可重用性和可配置性。** 包装门面模式创建内聚且可重用的类组件，这些组件可以使用继承和参数化类型等面向对象语言特性，以整体方式“插入”到其他组件中。相比之下，如果不依赖链接器或文件系统等粗粒度操作系统工具，则更难替换函数组。

包装门面模式会带来多种**缺点**：

**功能丢失。** 只要在现有抽象之上分层一个抽象，就可能会丢失功能。特别是，可能会出现新抽象阻止开发人员访问底层抽象的某些功能的情况。很难定义一个合适的高级抽象来涵盖所有这些用例，而不会变得臃肿。一个有用的经验法则是设计包装门面，使其正确使用容易，错误使用困难，但并非不可能以原始设计者未预料的方式使用。'escape-hatch' 机制或开放式实现 [KLM+97] 技术通常可以帮助清晰地协调这些设计力量。

**性能下降。** 包装门面模式可能会降低性能。例如，如果包装门面类使用 Bridge 模式 [GoF95] 实现，或者每个方法进行多个转发函数调用，则额外的间接调用可能比直接编程到底层 API 更昂贵。但是，支持内联的语言（例如 C++ 或某些 C 编译器）可以以无显著开销的方式实现包装门面模式，因为编译器可以内联用于实现包装门面的方法调用。因此，开销与直接调用底层函数相同。

**编程语言和编译器限制。** 为设计良好的 C API 定义 C++ 包装门面相对简单，因为 C++ 语言和 C++ 编译器定义了有助于跨语言集成的特性。然而，由于缺乏语言支持或编译器限制，为其他语言定义包装门面可能比较困难。例如，没有普遍接受的标准来将 C 函数集成到 Ada、Smalltalk 和 Java 等语言中。因此，程序员可能需要使用不可移植的机制来开发包装门面。

## 另请参见

包装门面模式与 [GoF95] 中的几种结构模式相关，包括 Facade、Bridge、Adapter 和 Decorator。

Facade. Facade 的意图是提供一个统一接口，以简化客户端对子系统接口的访问。包装门面的意图更具体：它提供简洁、强健、可移植、可维护且内聚的类接口，用于封装操作系统互斥体、套接字、线程和 GUI C API 等底层 API。通常，门面在更简单的 API 背后隐藏复杂的类关系，而包装门面在更丰富的面向对象类背后隐藏复杂的函数和数据结构 API 关系。包装门面还提供可以“插入”到更高级别对象或组件中的构建块组件。

Bridge. Bridge 的意图是将抽象与其实现解耦，以便两者可以通过多态性独立且动态地变化。包装门面具有类似的意图：最小化间接调用和多态性的开销。然而，由于它们封装的系统编程机制的性质，包装门面实现很少动态变化。

Adapter. Adapter 的意图是将一个类的接口转换为客户端所期望的另一个接口。包装门面的一个常见应用是创建一组类，这些类“适配”低级操作系统 API，以创建一组对所有应用程序都显示相同的可移植包装门面。尽管此解决方案的结构与 [GoF95] 中 Adapter 的对象形式或类形式不完全相同，但包装门面通过导出跨平台通用的面向对象接口，发挥了类似适配器的作用。

Decorator. Decorator 的意图是通过透明地附加职责来动态扩展对象。相比之下，包装门面使用面向对象类接口静态地封装底层函数和数据。





通常，当存在需要封装的现有低级非面向对象 API，并且解决方案的效率比动态可扩展性更重要时，应采用 Wrapper Facade 而非这些其他模式。

Layers 模式 [POSA1] 有助于将多个包装门面组织成单独的组件层。该层直接位于操作系统之上，并保护应用程序免受其使用的所有低级 API 的影响。

## 致谢

感谢 Brad Appleton、Luciano Gerber、Ralph Johnson、Bob Hanmer、Roger Whitney 和 Joe Yoder 提供了大量改进 Wrapper Facade 模式描述形式和内容的意见。

在 Wrapper Facade 的公开评审期间，我们讨论了该模式的最佳名称。几位评审者建议将其称为 Wrapper，因为 Wrapper Facade 模式描述的是软件开发人员通常所说的“包装器”。不幸的是，“包装器”一词在模式社区中已被过度使用。例如，Wrapper 列在 Adapter 和 Decorator 模式的“别名”部分中 [GoF95]。然而，本书中的模式与这些模式不同。因此，我们决定为这里介绍的模式使用一个未被过度使用的名称。

## 组件配置器

组件配置器设计模式允许应用程序在运行时链接和取消链接其组件实现，而无需修改、重新编译或静态重新链接应用程序。组件配置器还支持将组件重新配置到不同的应用程序进程中，而无需关闭并重新启动正在运行的进程。

- 别名：服务配置器 [JS97b]

- 示例 分布式时间服务 [Mil88] [OMG97c] 为在局域网或广域网中协作的计算机提供准确的时钟同步。其架构包含三种类型的组件：
  - 时间服务器组件回答关于当前时间的查询。
  - 书记员组件查询一个或多个时间服务器以采样其对当前时间的概念，计算“近似”正确时间，并相应地更新其自身的本地系统时间。
  - 客户端应用程序组件使用其书记员维护的全局一致时间信息，以与其他主机上的客户端同步其行为。

实现此分布式时间服务的常规方法是在编译时将时间服务器、书记员和客户端组件的功能静态配置为在网络主机上运行的独立进程：

![](img/684ff3675353cc8b1d0fe86cb788627a_107_0.png)

在这种配置中，一个或多个主机运行包含时间服务组件的进程，这些组件处理时间更新请求。书记员组件在需要全局时间同步的每个主机上的进程中运行。应用程序进程中的客户端组件使用其本地书记员组件报告的同步时间进行计算。

虽然可以以这种方式实现分布式时间服务设计，但会出现两类一般性问题：

- 组件实现的选择可能取决于应用程序运行的环境。例如，如果可用 WWV 接收器，则 Cristian 时间服务算法 [Cris89] 最合适。否则，Berkeley 算法 [GZ89] 是最佳选择。

因此，更改应用程序运行的环境也可能需要更改时间服务组件的实现。然而，在编译时将特定组件的实现固定在进程中的设计使得交换此组件实现变得困难。此外，由于每个组件都与进程静态耦合，当发生更改时，现有应用程序必须被修改、重新编译和静态重新链接。

- 组件也可能需要重新配置以增强关键的服务质量（QoS）属性，例如延迟和吞吐量。例如，我们可以重新配置分布式时间服务中的书记员和时间服务器组件，使它们在同一主机上共置 [WSV99]。在这种情况下，可以通过允许书记员通过共享内存访问时间服务器的时间概念，而不是通过管道或“回环”Socket 连接交换数据，从而将通信开销最小化。

然而，如果组件被静态配置到进程中，则进行上述更改需要终止、重新配置并重新启动正在运行的时间服务进程。这些活动不仅效率低下，而且对于高可用性要求的系统来说可能不可行。

不幸的是，Bridge 和 Strategy [GoF95] 等模式本身不足以解决这类问题。例如，Bridge 和 Strategy 通常用于缓解组件之间不必要的耦合。然而，当这些模式孤立地应用于我们的示例应用程序时，所有可能的时间服务组件实现都必须在编译时配置，以便在运行时支持选择不同的策略。这种约束对于某些应用程序来说可能过于不灵活或代价高昂。

例如，如果时间服务在内存和电源限制严格的个人计算设备上运行，则当前未使用的组件应被取消链接以最大限度地减少资源消耗。这种“动态重新配置”方面并未直接由 Bridge 和 Strategy 等模式解决。

### 上下文

组件必须尽可能灵活和透明地启动、挂起、恢复和终止的应用程序或系统。

### 问题

由组件组成的应用程序必须提供一种机制，将这些组件配置到一个或多个进程中。该问题的解决方案受三种力量的影响：

- 对组件功能或实现细节的更改在许多系统和应用程序中很常见。例如，随着应用程序的成熟，可能会发现更好的算法或架构。因此，应该可以在应用程序开发和部署生命周期的任何时间点修改组件实现。

对一个组件的修改应对使用它的其他组件的实现产生最小影响。同样，应该可以在应用程序运行时动态地启动、挂起、恢复、终止或交换组件。这些活动应对配置到应用程序中的其他组件产生最小影响。

- 开发人员在开发应用程序时通常可能不知道将多个组件共置或分布到进程和主机中的最有效方法。如果开发人员过早地承诺特定的组件配置，可能会阻碍灵活性，降低整体系统性能和功能，并不必要地增加资源利用率。

此外，最初的组件配置决策随着时间的推移可能会被证明是次优的。例如，平台升级或工作负载增加可能需要将某些组件重新分布到其他进程和主机中。在这种情况下，在应用程序的开发或部署周期中尽可能晚地做出这些组件配置决策可能会有所帮助，而无需以显眼的方式修改或关闭应用程序。

- 执行配置、初始化和控制组件等常见管理任务应简单且与组件无关。这些任务通常可以由中央管理员最有效地管理，而不是分布在整个应用程序或系统中。应尽可能实现自动化，例如通过使用某种脚本机制 [MGG00]。

### 解决方案

将组件接口与其实现解耦，并使应用程序独立于将组件实现配置到应用程序进程中的时间点。

详细说明：组件为其提供的特定类型的应用程序服务或功能定义了一个统一接口，用于配置和控制。具体组件以应用程序特定的方式实现此接口。应用程序或管理员可以使用组件接口动态地启动、挂起、恢复和终止其具体组件，以及获取每个已配置具体组件的运行时信息。具体组件被打包到合适的配置单元中，例如动态链接库（DLL）。此 DLL 可以在组件配置器的控制下动态地链接到应用程序中或从中取消链接，组件配置器使用组件存储库来管理配置到应用程序中的所有具体组件。





## 结构

组件配置器模式包括四个参与者：

组件定义了一个统一接口，可用于配置和控制组件实现所提供的应用程序服务或功能类型。常见的控制操作包括初始化、挂起、恢复和终止组件。

具体组件实现组件控制接口以提供特定类型的组件。具体组件还实现方法以提供特定于应用程序的功能，例如处理与其他连接对等组件交换的数据。具体组件以可在运行时动态链接到或从应用程序中取消链接的形式打包，例如 DLL。

| 类 | 协作者 |
| :--- | :--- |
| 组件 | |
| 职责 | 定义用于配置和控制组件实现的接口 |

| 类 | 协作者 |
| :--- | :--- |
| 具体组件 | 具体组件 |
| 职责 | 实现可动态配置的应用程序组件 |

在我们的分布式时间服务中使用了两种具体组件：时间服务器和书记员。每种具体组件都为分布式时间服务提供特定功能。时间服务器组件接收并处理来自书记员的时间更新请求。书记员组件查询一个或多个时间服务器以确定“近似”正确时间，并使用该值更新其自身的本地系统时间。在我们的示例中，有两种时间服务器实现可用，一种用于 Cristian 算法，另一种用于 Berkeley 算法。

组件存储库管理当前配置到应用程序中的所有具体组件。此存储库允许系统管理应用程序或管理员通过集中式管理机制控制配置的具体组件的行为。

组件配置器使用组件存储库来协调具体组件的（重）配置。它实现了一种机制，用于解释和执行脚本，指定通过从 DLL 动态链接和取消链接来（重）配置应用程序的可用具体组件。

| 类 | 组件存储库 | 类 | 组件配置器 |
| :--- | :--- | :--- | :--- |
| 协作者 | 具体组件 | 协作者 | 具体组件服务存储库 |
| 职责 | 维护配置的组件并将其配置到应用程序中 | 职责 | 将组件配置到应用程序进程中 |

组件配置器模式的类图如下：

![](img/684ff3675353cc8b1d0fe86cb788627a_112_0.png)

## 动态

组件配置器模式的行为可以通过三个阶段来表征：

- 组件初始化。组件配置器动态将组件链接到应用程序并对其进行初始化。组件成功初始化后，组件配置器将其添加到其组件存储库中。此存储库在运行时管理所有配置的组件。

- 组件处理。组件配置到应用程序后，组件执行其处理任务，例如与对等组件交换消息和执行服务请求。组件配置器可以暂时挂起和恢复现有组件，例如在（重）配置其他组件时。

- 组件终止。组件配置器在组件不再需要时将其关闭，允许它们在终止前有机会清理其资源。在终止组件时，组件配置器将其从组件存储库中移除，并将其从应用程序的地址空间中取消链接。

![](img/684ff3675353cc8b1d0fe86cb788627a_113_0.png)

以下状态图说明了组件配置器如何控制单个具体组件的生命周期：

![](img/684ff3675353cc8b1d0fe86cb788627a_114_0.png)

此图说明了组件配置器的事件驱动“控制反转”[Vis98a] 行为。例如，响应 CONFIGURE 和 TERMINATE 等事件的发生，组件配置器调用组件的相应方法，在此示例中分别为 init() 和 fini()。

## 实现

组件配置器模式的参与者可以分解为两个层：

- 配置管理层组件。此层执行通用的、与应用程序无关的策略，用于安装、初始化、控制和终止组件。

- 应用层组件。此层实现执行特定于应用程序的处理的具体组件。

本节中的实现活动从“底部”的配置管理层开始，并向上到应用层中的组件。

- 1 定义组件配置和控制接口。组件应支持以下操作，以便可以由组件配置器配置和控制：
  - 组件初始化。初始化或重新初始化组件。
  - 组件终结。关闭组件并清理其资源。
  - 组件挂起。暂时挂起组件执行。
  - 组件恢复。恢复挂起组件的执行。
  - 组件信息。报告描述组件的静态或动态指令的信息。

用于配置和控制组件的接口可以基于继承或消息传递策略：

- 基于继承的接口。在此策略中，每个组件从包含每个组件配置和控制操作的纯虚钩子方法 [Pree95] 的公共基类继承。

以下基于 ACE 框架 [Schu94] 的抽象 Component 类：

```
class Component : public Event_Handler {
public:
// Initialization and termination hooks.
virtual void init (int argc, const char *argv[]) = 0;
virtual void fini () = 0;

// Scheduling hooks.
virtual void suspend ();
virtual void resume ();

// Status information hook.
virtual void info (string &status) const = 0;
};
```

我们的时间服务示例的组件执行机制基于单个控制线程中的反应式事件处理模型，如 Reactor 模式 (179) 所述。通过从 Reactor 模式的 Event_Handler 参与者继承，Component 实现可以将自身注册到 reactor，然后由 reactor 对事件进行解复用和分发到组件。

- 基于消息的接口。配置和控制组件的另一种策略是将它们编程为响应一组消息，例如从组件配置器发送到组件的 INIT、SUSPEND、RESUME 和 FINI。组件开发者必须编写代码来处理这些消息，在此示例中分别用于初始化、挂起、恢复和终止组件。使用消息而不是继承使得可以在非面向对象编程语言中实现组件配置器模式，这些语言缺乏继承，例如 C 或 Ada 83。

- 2 实现组件存储库。通过 DLL 链接到应用程序的所有具体组件实现都由组件存储库管理。组件配置器使用此存储库在组件配置到或从应用程序中移除时控制组件。每个组件的当前状态，例如它是活动还是挂起，可以在存储库中维护。

组件存储库可以是可重用容器，例如 Java java.util.Hashtable [Sun00a] 或 C++ 标准模板库 map [Aus98]。或者，它可以按照管理器模式 [Som97] 实现为容器。此容器可以存储在主内存、文件系统或共享内存中。根据其所在位置，组件存储库可以在应用程序内或由单独的进程管理。

我们的 Component_Repository 类的接口也基于 ACE 框架 [Schu94]：

```
class Component_Repository {
public:
// Initialize and close down the repository.
Component_Repository ();
~Component_Repository ();

// Insert a new <Component> with <component_name>.
void Insert (const string &component_name,
Component *);

// Find <Component> associated with <component_name>.
Component *find (const string &component_name);

// Remove <Component> associated with
// <component_name>.
void remove (const string &component_name);

// Suspend/resume <Component> associated with
// <component_name>.
void suspend (const string &component_name);
void resume (const string &component_name);

private:
// ...
};
```


# 3 实现组件（重）配置机制。

组件在执行前必须配置到应用程序的地址空间中。组件配置器定义了一种机制，用于控制组件到应用程序进程中的静态和/或动态（重）配置。组件配置器的实现涉及五个子活动。

## 3.1 定义组件配置器接口。

组件配置器通常作为单例门面[GoF95]实现。这可以中介对其他组件配置器模式组件的访问，例如实现活动2[84]中描述的组件仓库，以及实现活动3.3[88]中描述的用于解释组件配置指令的机制。

以下基于ACE的C++接口，是我们分布式时间服务器示例中使用的单例门面：

```
class Component_Configurator {
public:
  // Initialize the component configurator.
  Component_Configurator ();

  // Close down the component configurator and free up
  dynamically allocated resources.
  ~Component_Configurator ();

  // Process the directives specified in the
  // <script_name>.
  void process_directives (const string &script_name);

  // Process a single directive specified as a string.
  void process_directive
    (const string &directive_string);

  // Accessor to the <Component_Repository>.
  Component_Repository *component_repository ();

  // Singleton accessor.
  static Component_Configurator *instance ();

private:
  // ...
};
```

## 3.2 定义用于指定组件配置指令的语言。

这些指令为组件配置器提供所需信息，以便在运行时定位和初始化组件的实现，以及在组件初始化后挂起、恢复、重新初始化和/或终止组件。组件配置指令可以通过多种方式指定，例如通过命令行、环境变量、图形用户界面或配置脚本。

为了简化安装和管理，我们分布式时间服务器示例中的组件配置器使用类似于ACE[Schu94]提供的组件脚本机制。一个名为comp.conf的脚本文件将组件配置指令整合到一个位置，可由应用程序、开发人员或管理员集中管理。每个组件都可以通过comp.conf脚本中的指令（重）配置到应用程序中。

以下comp.conf脚本说明了如何将时间服务器动态配置到应用程序中：

```
# Configure a Time Server.
dynamic Time_Server_Component *
    cristian.dll:make_TIME_SERVER()
    -p $TIME_SERVER_PORT
```

此comp.conf脚本中的指令包含一个动态命令，指示解释器执行两个操作：

- 将cristian.dll DLL动态链接到应用程序的地址空间中，并
- 自动调用make_Time_Server()工厂函数。

```
// Keep C++ compiler from non-portably mangling name!
extern "make_Time_Server" ()
Component *make_Time_Server () {
    // Time_Server inherits from the <Component>
    // class.
    return new Time_Server;
}
```

指令末尾的字符串参数"-p $TIME_SERVER_PORT"包含一个环境变量，用于指定时间服务器组件监听以接收来自客户端连接的端口号。组件配置器将此字符串转换为“argc/argv”风格的数组，并将其传递给时间服务器组件的`init()`钩子方法。如果`init()`方法成功初始化组件，则组件指针将以“Time_Server”名称存储在组件仓库中。此名称标识新配置的组件，以便组件配置器可以代表应用程序或管理员动态控制它。

`comp.conf`脚本中的指令由组件配置器的指令解释器处理，如实现活动3.3（88）中所述。每个指令都以一个命令开头，该命令指示解释器如何配置、重新配置或控制组件：

| 命令 | 描述 |
|---|---|
| dynamic | 动态链接并初始化组件 |
| static | 初始化静态链接的组件 |
| remove | 从组件仓库中移除组件并取消链接 |
| suspend | 暂时挂起组件而不将其移除 |
| resume | 恢复先前挂起的组件 |

指令可以使用以下BNF语法定义的简单配置脚本语言编写：

```
<directive>::= <dynamic> | <static> | <suspend>
                 | <resume> | <remove>
<dynamic>::= dynamic <location> <parameters-opt>
<static>::= static <comp-name> <parameters-opt>
<suspend>::= suspend <comp-name>
<resume>::= resume <comp-name>
<remove>::= remove <comp-name>
<comp-location>::= <comp-name> <type> <function-name>
<type>::= Component '*' | NULL
<function-name>::= STRING '(' ')' STRING '(' ')' STRING '(' ')' | NULL
<parameters-opt>::= '(' STRING '(' ')' | NULL
<comp-name>::= STRING
```

## 3.3 实现解析和处理组件配置指令的机制。

此机制通常作为指令解释器实现，用于将组件的配置相关方面与其运行时方面解耦。指令解释器可以使用解释器模式[GoF95]实现，也可以使用标准解析器生成器工具，例如lex和yacc[SchSu94]。

Component_Configurator门面类定义了两个方法，允许应用程序调用组件配置器的指令解释器。process_directives()方法可以处理存储在指定脚本文件中的一系列（重）配置和控制指令。此方法允许多个指令持久存储并迭代处理。相反，process_directive()方法可以处理作为字符串参数传递的单个指令。此方法允许动态创建和/或交互式处理指令。

简单的指令解释器按指定顺序执行每个组件配置指令。在这种情况下，应用程序开发人员负责确保此执行序列满足正在配置的组件之间的任何顺序依赖关系。当然，也可以设计更复杂的解释器和脚本语言，以允许指令解释器自动处理顺序依赖关系，例如通过使用拓扑排序。

## 3.4 实现动态配置机制。

组件配置器使用此机制将组件动态链接到应用程序进程中或从中取消链接。现代操作系统，例如System V Release 4（SVR4）UNIX和Win32，通过显式动态链接机制[WHO91]支持此功能。

例如，SVR4 UNIX定义了dlopen()、dlsym()和dlclose() API，用于分别将指定DLL显式动态链接到应用程序进程、从DLL中提取指定工厂函数以及取消链接DLL。Microsoft的Win32操作系统支持LoadLibrary()、GetProcAddr()和CloseHandle() API以执行相同功能。当组件配置器的指令解释器解析和处理指令时，它使用这些API将DLL动态链接到应用程序的地址空间中或从中取消链接。

我们的Component_Configurator实现使用以下显式动态链接API，该API基于ACE[Sch97]中定义的包装器门面（47）：

```
class DLL {
    // This wrapper facade defines a portable interface to
    // program various DLL operations. The OS::*>
    // methods are lower-level wrapper facades that
    // encapsulate the variation among explicit dynamic
    // linking APIs defined on different operating
    // systems.
    public:
    // Opens and dynamically links the DLL <dll_name>.
    DLL (const string &dll_name)
    {
        handle_ = OS::dlopen (dll_name.c_str ());
    }

    // Unlinks the DLL opened in the constructor.
    ~DLL () { OS::dlclose (handle_); }

    // If <symbol_name> is in the symbol table of the DLL
    // return a pointer to it, else return 0.
    void *symbol (const string &symbol_name)
    {
        return OS::dlsym (handle_, symbol_name.c_str ());
    }

    private:
    // Handle to the dynamically linked DLL.
    HANDLE handle_;
};
```

为了说明组件配置器如何使用此API，请考虑实现活动3.2（86）中显示的用于配置Time_Server组件的指令。在此示例中，组件配置器执行七个步骤：

- 1. 它创建一个DLL对象，并将“cristian.dll”字符串传递给其构造函数。
- 2. 然后通过DLL类构造函数中调用的OS::dlopen()方法将cristian.dll DLL动态链接到应用程序的地址空间中。
- 3. 组件配置器接着将字符串“make_Time_Server()”传递给DLL对象的symbol()方法。
- 4. 此方法使用OS::dlsym()方法在cristian.dll DLL的符号表中定位make_Time_Server条目，并返回指向此工厂函数的指针。




- 5 假设前四个步骤均成功，组件配置器将调用工厂函数，该函数返回指向 Time_Server 组件的指针。

- 6 组件配置器随后调用该组件的 init() 方法，并将字符串 ‘-p TIME_SERVER_PORT’ 作为 argc/argv 风格的数组传递给它。init() 方法是 Time_Server 组件用于初始化自身的钩子。

- 7 最后，组件配置器将已初始化的 Time_Server 组件存储到其组件仓库中。

## 3.5 实现动态重配置机制。

该机制基于上述动态配置机制，用于触发组件实现的动态重配置。组件重配置应对应用程序进程中其他组件的执行产生最小影响。因此，在实现动态重配置机制时，应解决以下两个方面：

**定义重配置触发策略。** 触发组件重配置有两种策略，即带内（in-band）和带外（out-of-band）：

- 带内策略通过使用 IPC 机制（例如 Socket 连接或 CORBA 操作）同步发起重配置。应用程序和/或组件配置器负责在指定的“重配置点”检查此类重配置事件。

- 带外策略会生成异步事件，例如 UNIX SIGHUP 信号，该信号可以中断正在运行的应用程序进程或线程以发起重配置。无论哪种情况，在接收到重配置事件后，组件配置器将解释一组新的组件配置指令。

触发重配置的带内策略通常更容易实现，因为竞态条件的可能性较小。然而，带内触发的响应性可能较差，因为重配置只能在指定的重配置点发生。相比之下，带外重配置触发的响应性更强。然而，使用带外重配置来实现确定配置何时可以发生的健壮协议更为困难。

**定义确保健壮重配置的协议。** 在实现重配置机制时，另一个需要考虑的重要方面是健壮性。例如，如果应用程序中的其他组件正在使用一个正在被重配置的组件，组件配置器可能无法立即执行移除或挂起该组件的请求。相反，必须允许某些组件完成其计算，然后才能执行重配置。

如果将新组件配置到应用程序中，其他组件可能希望收到通知，以便它们可以与新组件进行交互。同样，当挂起的组件恢复时，其他组件可能希望收到通知，以便它们可以恢复其计算。

组件配置器模式关注（重）配置机制，例如如何解释包含组件配置指令的脚本以动态链接和取消链接组件。因此，单靠组件配置器来确保健壮的动态组件重配置超出了组件配置器的范围。支持健壮的重配置需要组件配置器与组件/配置特定协议之间的协作。这些协议确定何时触发重配置，以及链接和与哪些组件交互以配置特定的应用程序进程。

实现健壮重配置机制的一种方法是应用观察者模式 [GoF95]。希望访问特定组件的客户端组件是观察者。这些观察者向组件配置器注册，组件配置器包含一个扮演观察者模式中主体参与者角色的通知器。

当组件被安排终止时，组件配置器实现一个两阶段协议。第一阶段通知其注册的客户端组件“观察者”完成其计算。在第二阶段，组件配置器在所有客户端组件确认此通知后移除该组件。当新组件被初始化时，组件配置器会重新通知其注册的客户端组件，以指示它们可以连接到新组件。

同样，客户端组件可以向组件配置器注册，并在特定组件的执行被挂起和恢复时收到通知。

例如，可以对 Component 和 Component_Configurator 类进行以下更改，以支持基于观察者的重配置机制：

```
class Component : public Event_Handler {
public:
// Hook method called back when <observed_component>
// receives a configuration-related event.
virtual void handle_update (
Component *observed_component,
Configuration_Event_Type event);
// ...
};
```

```
class Component_Configurator {
public:
// Type of configuration-related events.
enum Event_Type { INIT, SUSPEND, RESUME, FINI };
// Register <notified_component> to receive
// notifications when <observed_component> is
// reconfigured or suspended/resumed.
void register_observer (
Component *notified_component,
Component *observed_component);
// ...
};
```

- 4 实现具体组件。具体组件类可以从公共基类派生，例如实现活动 1（82）中指定的 Component 类。它们也可以通过消息传递机制实现，该机制允许它们接收和处理组件控制消息。组件通常实现其他方法，例如与远程对等组件建立连接以及处理从客户端接收到的服务请求。组件实现通常位于 DLL 中，尽管它们也可以与应用程序静态链接。

- 4.1 实现具体组件的并发模型。实现具体组件的一个重要方面是选择组件的并发策略。例如，由组件配置器配置到应用程序中的组件可以使用事件分发模式（如 Reactor (179) 或 Proactor (215)）或并发模式（如 Active Object (369)、Monitor Object (399)、Half-Sync/Half-Async (423) 或 Leader/Followers (447)）来执行：

- 响应式/主动式执行。使用这些策略，一个控制线程可以用于响应式或主动式地处理所有组件。使用 Reactor 模式实现的组件相对容易（重）配置和控制，因为竞态条件被最小化或消除。然而，响应式组件的可扩展性可能不如其他策略，因为它们是单线程的。

相反，在支持高效异步 I/O 的平台上，使用 Proactor 模式的组件可能比响应式实现更高效。然而，由于取消异步操作的复杂性，重新配置和控制主动式组件可能更复杂。有关更多详细信息，请参见第 258 页中 Proactor 模式的责任讨论。

- 多线程或多进程并发执行。使用这些策略，配置的组件在被组件配置器初始化后，在其自身的线程或进程中执行。例如，组件可以使用 Active Object 模式 (369) 并发运行，或按照 Leader/Followers (447) 或 Half-Sync/Half-Async (423) 模式在预生成的线程或进程池中执行。

一般来说，在与组件配置器相同的进程中的一个或多个线程中执行组件，可能比在单独的进程中运行组件更高效。相反，将组件配置到单独的进程中可能更健壮和安全，因为每个组件都可以通过操作系统和硬件保护机制 [Sch94] 与意外损坏隔离。

## 4.2 实现组件间通信机制。

有些组件完全隔离运行，而其他组件必须相互通信。在后一种情况下，组件开发人员必须选择一种组件间通信机制。





机制的选择通常取决于通信组件是集中部署还是分布部署：

- 当组件集中部署时，选择通常在于在组件之间硬编码指针关系（这不够灵活，可能会抵消动态组件配置的优势），与使用组件仓库按名称访问组件之间进行选择。

在我们的时间服务示例中，应用程序使用模板以类型安全的方式从单例 Component_Configurator 的 Component_Repository 中检索具体组件：

```cpp
template <class COMPONENT>
class Concrete_Component {
public:
  // Return a pointer to the <COMPONENT> instance
  // in the singleton <Component_Configurator>'s
  // <Component_Repository> associated with <name>.
  static COMPONENT *instance (const string &name);
};
```

instance() 方法的实现如下：

```cpp
template <class COMPONENT>
COMPONENT *Concrete_Component<COMPONENT>::instance
(const string &name) {
  // Find the <Component> associated with <name>,
  // and downcast to ensure type-safety.
  Component *comp = Component_Configurator::
    instance ()->component_repository ()->find (name);
  return dynamic_cast<COMPONENT *> (comp);
}
```

此模板用于从组件仓库中检索组件：

```cpp
Time_Server *time_server =
  Concrete_Component<Time_Server>::instance
  ("Time_Server");

// Invoke methods on the <time_server> component...
```

- 当组件分布部署时，典型的选择在于低级 IPC 机制（例如使用 Sockets [Ste98] 或 TLI [Rag93] 编程的 TCP/IP 连接）与高级机制（例如 CORBA [OMG98a]）之间。使用 CORBA 的一个好处是，ORB 可以透明地针对最快的 IPC 机制进行优化，方法是自动确定组件是集中部署还是分布部署 [WSV99]。

## 4.3 实现重新建立组件关系的机制

如实现活动 4.2（93）中所述，组件可以使用其他组件，甚至应用程序中的其他对象来执行其提供的服务。因此，在运行时用另一个组件实现替换一个组件实现，要求组件配置器自动将新组件与已删除组件所使用的组件重新连接。

实现此机制的一种策略是检查点组件对其相关组件的引用，并将其存储在 Memento [GoF95] 中。在关闭组件之前，可以将此备忘录传递给组件配置器。同样，备忘录可能包含从旧组件传递给新组件的其他状态信息。安装新组件后，组件配置器可以将备忘录传递给新组件。然后，该组件会重新安装在备忘录中保存的连接和状态信息。

- 实现保存和重新建立组件关系的机制，需要对我们的 Component_Configurator 和 Component 类进行三项更改：

- 定义 Memento 层次结构。对于每种具体组件类型，定义一个备忘录，用于保存该组件类型可以维护到其他组件的引用。引用可以通过组件名称或指针来表示，如实现活动 4.2（93）中所述。所有备忘录都派生自抽象备忘录。这使得 Component_Configurator 可以使用多态性来处理任意备忘录。

- 在组件配置器中实现维护备忘录的机制。在组件重新配置期间，包含对其他组件引用的备忘录存储在 Component_Configurator 中。Component_Configurator 内用于处理此备忘录的相应基础设施可以包含对备忘录的引用，以及备忘录所存储引用的组件类型。

- 更改组件接口和实现。为了在组件与 Component_Configurator 之间双向传递备忘录，我们必须更改 Component 接口。例如，可以将备忘录作为参数传递给组件的 init() 方法，并通过组件 fini() 方法中的参数将其传回给 Component_Configurator。在具体组件的 init() 和 fini() 方法实现中，备忘录随后用于检索和保存组件与其他组件及对象的关系。

除了组件引用外，备忘录还可以维护传递给新组件的其他状态信息。例如，Clerk 组件可以传递它们轮询时间服务器的频率，以便新的 Clerk 组件可以以相同的频率更新其本地系统时间。

在本节的其余部分，我们将展示如何应用实现活动 4（92）及其子活动，以指导我们分布式时间服务示例中具体组件参与者的实现。

- 在分布式时间服务中，有两种具体组件：Time_Server 和 Clerk。Time_Server 组件接收并处理来自 Clerks 的时间更新请求。Time_Server 和 Clerk 组件都使用 Acceptor-Connector 模式 [285] 进行设计。如实现活动 1（82）中所述，Time_Server 和 Clerk 的组件执行机制基于单个控制线程中的响应式事件处理模型，符合 Reactor 模式 [179]。

Time_Server 继承自 Component 类：

```cpp
class Time_Server : public Component {
public:
  // Initialize and terminate a <Time_Server>.
  virtual void init (int argc, const char *argv[]);
  virtual void fini ();
  // Other methods (e.g., <info>, <suspend>, and
  // <resume>) omitted.
private:
  // The <Time_Server_Acceptor> that creates, accepts,
  // and initializes <Time_Server_Handler>s.
  Time_Server_Acceptor acceptor_;
  // A C++ standard library <list> of
  // <Time_Server_Handler>s.
  list<Time_Server_Handler *> handler_list_;
};
```

通过继承自 `Component`，`Time_Server` 对象可以由 `Component_Configurator` 动态链接和取消链接。这种设计将 `Time_Server` 的实现与其配置时的时间或上下文解耦，使开发人员可以轻松在不同的 `Time_Server` 算法之间切换。

在将 `Time_Server` 组件存储在其组件仓库之前，应用程序的组件配置器单例会调用组件的 `init()` 钩子方法。这允许 `Time_Server` 组件自行初始化。

在内部，`Time_Server` 包含一个 `Time_Server_Acceptor`，用于监听来自 `Clerks` 的连接请求。它还包含一个 C++ 标准模板库 [Aus98] 的 `Time_Server_Handlers` `list`，用于处理时间更新请求。当调用 `Time_Server` 的 `init()` 方法时，会创建 `Time_Server_Acceptor` 并将其注册到 reactor 中。

当来自 `Clerk` 的新连接请求到达时，acceptor 会创建一个新的 `Time_Server_Handler`，用于处理来自 `Clerk` 的后续时间更新请求。当其 `init()` 方法由 `Time_Server_Acceptor` 调用时，每个 handler 都会向单例 reactor 注册自身，随后 reactor 在时间更新请求到达时会分发 handler 的 `handle_event()` 方法。

当组件配置器终止 `Time_Server` 时，它会调用 `Time_Server` 的 `fini()` 方法。该方法会从 reactor 中注销 `Time_Server_Acceptor` 及其所有关联的 `Time_Server_Handlers`，并将其销毁。

我们提供两个 `Time_Server` 组件实现：

- 第一个组件实现 Cristian's 算法 [Cris89]。在此算法中，每个 `Time_Server` 都是一个被动实体，响应 `Clerks` 发出的查询。特别是，`Time_Server` 不会主动查询其他机器来确定其自身的时间概念。

- 第二个组件实现 Berkeley 算法 [GZ89]。在此算法中，`Time_Server` 是一个主动组件，会定期轮询网络中的每台机器以确定其本地时间。根据收到的响应，`Time_Server` 计算出正确时间的综合概念。




与上面的 Time_Server 类似，Clerk 继承自 Component 类：

```
class Clerk : public Component {
public:
    // Initialize and terminate a <Clerk>.
    virtual void init (int argc, const char *argv[]);
    virtual void fini ();
    // <info>, <suspend>, and <resume> methods omitted.
    // Hook method invoked by a <Reactor> when a timeout
    // occurs periodically. This method contacts several
    // <Time_Server>s to compute its local notion of time.
    virtual void handle_event (HANDLE, Event_Type);
private:
    // The <Clerk_Connector> that connects and
    // initializes <Clerk_Handler>s.
    Clerk_Connector connector_;
    // A C++ standard library <list> of <Clerk_Handler>s.
    list<Clerk_Handler *> handler_list_;
};
```

通过从 Component 继承，Clerk 可以由组件配置器动态链接和取消链接。同样，组件配置器可以通过调用其 init()、suspend()、resume() 和 fini() 钩子方法来配置、控制和重新配置它管理的 Clerk。

我们的 Clerk 组件与 Time_Server 建立并维护连接，并查询它们以计算当前时间。Clerk 的 init() 方法动态分配 Clerk_Handler，这些处理程序向通过 Clerk_Connector 连接的 Time_Server 发送时间更新请求。它还将 Clerk 注册到 reactor，以便定期接收超时事件，例如每五分钟一次。

当超时周期结束时，reactor 会通知 Clerk 的 handle_event() 钩子方法。该方法指示 Clerk 的 Clerk_Handler 向其连接的时间服务器请求当前时间。Clerk 接收并处理这些服务器响应，然后相应地更新其本地系统时间。当 Clients 向 Clerk 组件询问当前时间时，它们会收到一个已与全局时间概念同步的本地缓存时间值。Clerk 的 fini() 方法会关闭并清理其连接器和处理程序。

时间服务的两种替代实现包含在两个 DLL 中。cristian.dll 包含一个工厂，用于创建运行 Cristian 算法的组件。同样，berkeley.dll 包含一个工厂，用于创建运行 Berkeley 算法的组件。

## 示例已解决

在本节中，我们展示我们的示例分布式时间服务器实现如何使用基于显式动态链接 [SchSu94] 和 comp.conf 配置脚本的配置机制来应用组件配置器模式。示例按以下方式介绍：

- 首先，我们展示配置机制如何通过脚本支持将 Clerk 和 Time_Server 组件动态配置到应用程序进程中。
- 然后，我们展示这些功能如何允许 Clerk 组件更改用于计算本地系统时间的算法。特别是，在选择新算法后，单例 Component_Configurator 可以动态重新配置 Clerk 组件，而不影响组件配置器控制的其他类型组件的执行。

配置分布式时间组件应用程序有两种一般策略：同位置和分布式。我们概述每种策略，以说明启用组件配置器的应用程序如何动态（重新）配置和运行。

### 同位置配置

此配置使用 comp.conf 脚本将 Time_Server 和 Clerk 放在同一进程中。

一个通用的 main() 程序使用 Component_Configurator 对象的 process_directives() 方法动态配置组件，然后运行应用程序的事件循环。此事件循环基于 Reactor 模式 (179)：

```
int main (int argc, char *argv[]) {
    Component_Configurator server;

    // Interpret the comp.conf file specified in argv[1].
    server.process_directives (argv[1]);

    // Reactor singleton perform component processing and
    // any reconfiguration updates.
    for (;;)
        Reactor::instance ()->handle_events ();

    /* NOTREACHED */
}
```

process_directives() 方法在解释以下 comp.conf 配置脚本时，动态地将组件配置到服务器进程中：

```
# Configure a Time Server.
dynamic Time_Server_Component *
    cristian.dll:make_Time_Server()
    "-p $TIME_SERVER_PORT"

# Configure a Clerk.
dynamic Clerk_Component *
    cristian.dll:make_Clerk()
    "-h tango.cs.wustl:TIME_SERVER_PORT"
    "-p $TIME_SERVER_PORT"
    "-h atomic-clock.lanl.gov:TIME_SERVER_PORT"
    "-P 10" # polling frequency
```

comp.conf 中的指令指示 Component_Configurator 如何使用 Cristian 算法在同一应用程序进程中动态配置同位置的 Time_Server 和 Clerk。Component_Configurator 将 cristian.dll DLL 动态链接到应用程序的地址空间，并调用适当的工厂函数来创建新的组件实例。在我们的示例中，这些工厂函数称为 make_Time_Server() 和 make_Clerk()，定义如下：

```
Component *make_Time_Server () { return new Time_Server; }
Component *make_Clerk () { return new Clerk; }
```

每个工厂函数返回其新分配的组件后，comp.conf 脚本中指定的初始化参数会被传递到相应的 init() 钩子方法。这些方法执行相应的组件特定初始化，如实现活动 4 [92] 所示。

### 分布式配置

为了减少应用程序的内存占用，我们可能希望将 Time_Server 和 Clerk 放在不同的进程中。由于组件配置器模式的灵活性，分布这些组件所需的全部操作是将 comp.conf 脚本分成两部分，并在独立的进程或主机上运行。一个进程包含 Time_Server 组件，另一个进程包含 Clerk 组件。

下图显示了 Time_Server 和 Clerk 在同一进程中同位置时的配置情况，以及重新配置拆分后的新配置。请注意，组件本身无需更改，因为组件配置器模式将其处理行为与配置发生的时间点解耦。

![](img/684ff3675353cc8b1d0fe86cb788627a_133_0.png)

### 重新配置应用程序的组件

现在考虑一下，如果我们决定更改分布式时间服务中实现组件的算法，会发生什么。例如，我们可能需要从 Cristian 算法切换到 Berkeley 算法，以利用环境中的新功能。例如，如果运行 Time_Server 的机器具有 WWW 接收器，则 Time_Server 可以充当被动实体，Cristian 算法可能合适。相反，如果运行 Time_Server 的机器没有 WWW 接收器，则 Berkeley 算法的实现可能更合适。

理想情况下，我们应该能够更改 Time_Server 算法实现，而不影响分布式时间服务中其他组件的执行。使用组件配置器模式实现此目标只需对我们的分布式时间服务配置活动进行小幅修改：

- 1 修改现有的 comp.conf 脚本。我们首先对 comp.conf 脚本进行以下更改：

```
# Shut down <Time_Server>.
remove Time_Server
```

此指令指示 Component_Configurator 关闭 Time_Server 组件，将其从 Component_Repository 中移除，并在不再有对其引用时卸载 cristian.dll。

- 2 通知组件配置器重新解释 comp.conf 脚本。接下来，我们必须指示 Component_Configurator 处理更新后的 comp.conf 脚本。这可以通过带内方式触发，例如通过 Socket 连接或 CORBA 操作，也可以通过带外方式触发，例如通过 UNIX SIGHUP 信号。无论使用哪种触发策略，在 Component_Configurator 接收到重新配置事件后，它会再次查阅其 comp.conf 脚本，并通过调用其 fini() 方法关闭 Time_Server 组件。在此步骤中，其他组件的执行不应受到影响。

- 3 发起重新配置。现在我们可以重复步骤 1 和 2，将 Berkeley Time_Server 组件实现重新配置到应用程序中。必须使用新指令修改 comp.conf 脚本，以指定从 berkeley.dll DLL 动态链接 Berkeley Time_Server 组件：

```
# Configure a Time Server.
dynamic Time_Server_Component *
berkeley.dll:make_Time_Server()
"-p $TIME_SERVER_PORT"
```

最后，会生成一个事件来触发进程中的 Component_Configurator，使其重新读取 comp.conf 脚本并将更新后的 Time_Server 组件添加到 Component_Repository 中。




该组件在其 init() 方法成功调用后立即开始执行。

新组件实现能够动态替换的便捷程度体现了组件配置器模式所提供的灵活性和可扩展性。特别是，当组件配置器移除或重新配置时间服务器组件时，应用程序中其他已配置的组件不应受到影响。

## 已知用途

Windows NT 服务控制管理器 (SCM)。SCM 允许主 SCM 进程使用实现部分中描述的基于消息的策略，自动启动和控制管理员安装的服务组件。主 SCM 进程通过向系统服务组件传递各种控制消息（如 PAUSE、RESUME 和 TERMINATE）来启动和管理它们，每个服务组件都必须处理这些消息。基于 SCM 的服务组件可以作为单服务或多服务器进程中的独立线程运行。每个已安装的服务组件负责配置自身并监控任何通信端点，这些端点可以比套接字端口更通用。例如，SCM 可以控制命名管道和共享内存。

现代操作系统设备驱动程序。大多数现代操作系统，如 Solaris、Linux 和 Windows NT，都支持动态配置的内核级设备驱动程序。这些驱动程序可以通过钩子动态地链接到系统中或从系统中卸载，例如 SVR4 UNIX [Rago93] 中定义的 init()、fini() 和 info() 函数。这些操作系统应用组件配置器模式，允许管理员在不关闭、重新编译和静态重新链接新驱动程序并重启系统的情况下重新配置操作系统内核。

Java 小应用程序。Java 中的小应用程序机制支持动态下载、初始化、启动、停止和终止 Java 小应用程序。Web 浏览器实现了基础设施软件，以实际下载小应用程序并为其执行做好准备。类 java.applet.Applet 提供空方法 init()、start()、stop() 和 destroy()，供应用程序特定的子类重写。因此，Java 使用实现部分中描述的基于继承的策略。上述四个生命周期钩子方法会在正确的时间由浏览器调用。它们为小应用程序提供了在适当时间被调用的自定义行为的机会。

例如，`init()` 钩子会在小应用程序加载后由浏览器调用。`start()` 钩子会在设置完成且小应用程序应启动其应用程序逻辑时调用。`stop()` 钩子会在用户离开 Web 站点时调用。请注意，`start()` 和 `stop()` 可以被多次调用，例如当用户多次访问并离开 Web 站点时。`destroy()` 钩子会在小应用程序被回收时调用，并应释放所有资源。可以通过在小应用程序内创建多个线程并像普通 Java 应用程序一样对其进行调度，来实现小应用程序内更精细的生命周期行为。有关组件配置器模式在 Java 小应用程序中使用的更多示例，请参见 [JS97b]。

**dynamicTAO 反射式 ORB** [KRL+00] 实现了一组组件配置器，允许在分布式系统中传输组件、将模块加载到 ORB 运行时系统中并从中卸载模块，以及检查和修改 ORB 配置状态。每个组件配置器负责处理 dynamicTAO 特定方面的（重新）配置。例如，其 `TAOConfigurator` 组件配置器包含钩子，可以将并发和调度策略的实现以及安全和监控拦截器 (109) 附加到这些钩子上。此外，`DomainConfigurator` 提供用于将组件加载到 dynamicTAO 并从中卸载组件的通用服务。它是所有其他组件配置器（如 `TAOConfigurator`）派生的基类。

**ACE** [Sch97]。ADAPTIVE 通信环境 (ACE) 框架提供了一组 C++ 机制，用于使用实现部分中描述的基于继承的策略动态配置和控制组件。ACE 服务配置器框架 [SchSu94] 扩展了 `Inetd`、`Listen` 和 `SCM` 提供的机制，以支持通信服务组件的自动动态链接和卸载。

ACE 提供的服务配置器框架受到现代操作系统中用于配置和控制设备驱动程序的机制和模式的影响。然而，ACE 并非针对内核级设备驱动程序，而是专注于应用程序级组件的动态配置和控制。这些 ACE 组件通常与 Reactor (179)、Acceptor-Connector (285) 和 Active Object (369) 模式配合使用，以实现通信服务。

在**足球**（美国人称之为 soccer）中，每支球队的教练在比赛期间可以替换有限数量的球员。教练是决定替换哪些球员的组件配置器，而球员承担组件的角色。所有球员在替换方面遵循相同的协议，替换是动态发生的，即比赛期间替换不会停止。当球员看到举着他们号码的牌子时，他们离开场地，新球员立即加入比赛。教练当前 11 名球员的名单对应于组件仓库。正如重新配置脚本并不总是由教练编写一样：一些主场观众以要求并喊叫特定球员上场而闻名——并解雇教练。

## 后果

组件配置器模式提供以下 **优点**：

**一致性。** 组件配置器模式为管理组件强制实施统一的配置和控制接口。这种一致性允许将组件视为构建块，并将其集成到更大的应用程序中作为组件。在所有组件中强制执行共同接口，使它们在配置活动方面“外观和感觉”相同，这通过推广“最小惊讶原则”简化了应用程序开发。

**集中管理。** 组件配置器模式将一个或多个组件分组为单个管理单元。这种整合通过允许自动执行常见的组件初始化和终止活动（例如打开/关闭文件和获取/释放锁）来简化开发。此外，该模式通过确保每个组件都支持相同的配置管理操作（例如 `init()`、`suspend()`、`resume()` 和 `fini()`）来集中管理组件。

**模块化、可测试性和可重用性。** 组件配置器模式通过将组件实现与组件配置为进程的方式解耦，提高了应用程序的模块化和可重用性。由于所有组件都具有统一的配置和控制接口，单体应用程序可以更容易地分解为可独立开发和测试的可重用组件。这种关注点分离鼓励更大的重用，并简化了后续组件的开发。

配置动态性和控制。组件配置器模式允许在不修改、重新编译或静态重新链接现有代码的情况下动态重新配置组件。此外，组件的（重新）配置通常可以在不重新启动组件或与其同驻的其他活动组件的情况下执行。这些功能有助于为应用程序定义的组件配置框架创建基础设施。

调优和优化。组件配置器模式通过将组件功能与组件执行机制解耦，增加了开发人员可用的组件配置替代方案范围。例如，开发人员可以自适应地调整服务器并发策略，以匹配客户端需求和可用的操作系统处理资源。常见的执行替代方案包括在客户端请求到达时生成线程或进程，或在组件创建时预先生成线程或进程。

组件配置器模式有几个缺点：

**缺乏确定性和顺序依赖。** 组件配置器模式使得在组件在运行时配置之前，难以确定或分析应用程序的行为。这对于某些类型的系统（尤其是实时系统）来说可能是个问题，因为动态配置的组件在与某些其他组件一起运行时可能表现不可预测。例如，新配置的组件可能会消耗过多的 CPU 周期，从而剥夺其他组件的处理时间并导致它们错过截止日期。

**安全性或可靠性降低。** 使用组件配置器模式的应用程序可能不等效的静态配置应用程序那么安全或可靠。它可能不那么安全，因为冒充者可以伪装成 DLL 中的组件。它可能



可能变得不可靠，因为特定的组件配置可能会不利地影响组件执行。例如，一个有故障的组件可能会崩溃，从而损坏它与同一进程中配置的其他组件共享的状态信息。

### 运行时开销增加和基础设施复杂性增加。

组件配置器模式在执行组件时增加了抽象层和间接层。例如，组件配置器首先初始化组件，然后将它们链接到组件存储库中，这可能会在对时间敏感的应用程序中产生过多的开销。此外，当使用动态链接来实现组件时，许多编译器会添加额外的间接层来调用方法和访问全局变量（GLDW87）。

### 过于狭窄的公共接口。

组件的初始化或终止可能过于复杂，或与其上下文耦合过于紧密，无法通过常见的组件控制接口（例如 init() 和 fini()）以统一的方式执行。

### 另请参阅

组件配置器模式的意图与配置模式 [CMP95] 相似。配置模式将分布式应用程序中配置协议和服务相关的结构问题与协议和服务本身的执行解耦。配置模式已用于支持使用构建块组件构建分布式系统的框架。类似地，组件配置器模式将组件初始化与组件处理解耦。主要区别在于，配置模式专注于相关协议和服务链的主动组成。相比之下，组件配置器模式专注于处理在传输端点之间交换的请求的组件的动态初始化。

### 致谢

感谢 Giorgio Angiolini，他对此模式早期版本提供了反馈。此外，感谢 Prashant Jain，他是原始 Service Configurator 模式的合著者，该模式构成了此处描述的组件配置器模式的基础。Fabio Kon 提供了关于 dynamicTAO 已知用途的描述。

本页故意留空

## 拦截器

拦截器架构模式允许将服务透明地添加到框架中，并在发生某些事件时自动触发。

### 示例

MiddleSoft Inc. 正在开发一个名为 MiddleORB 的对象请求代理（ORB）中间件框架，它是 Broker 模式 [POSA1] 的一个实现。MiddleORB 提供简化分布式应用程序开发的通信服务。除了核心通信服务（例如连接管理和传输协议）之外，使用 MiddleORB 的应用程序可能还需要其他服务，例如事务和安全性、负载平衡和容错、审计和日志记录、非标准通信机制（如共享内存）以及监控和调试工具。

![](img/684ff3675353cc8b1d0fe86cb788627a_141_0.png)

为了满足广泛的应用程序需求，MiddleORB 架构必须支持集成这些扩展服务。应对此要求的一种策略 [Cope98] 是将尽可能多的服务集成到默认的 MiddleORB 配置中。然而，这种策略通常不可行，因为并非所有 ORB 服务都能在开发时预见。随着分布式应用程序的发展，ORB 框架不可避免地会扩展以包含新功能。这种零散的增长会使 ORB 设计和维护变得复杂，并增加其内存占用，尽管许多功能并非所有应用程序始终都在使用。

另一种策略是尽可能保持 MiddleORB 框架简单和简洁。在此模型中，如果应用程序开发人员需要框架中不可用的服务，他们将与自己的客户端和服务器代码一起实现这些服务。然而，这种策略要求开发人员实现大量与其应用程序逻辑无关的代码。

此外，某些服务不能仅在应用程序客户端和对象级别实现，因为它们必须与核心 ORB 功能密切交互。例如，安全服务应与 ORB 基础设施集成。否则，应用程序可以冒充特权用户并未经授权访问受保护的系统资源。

显然，上述两种策略都不完全令人满意。采用第一种策略，MiddleORB 将过大且不够灵活；而采用第二种策略，应用程序将变得过于复杂，并且可能不安全或容易出错。因此，我们必须设计一种更好的策略，将应用程序特定的服务集成到 MiddleORB 中。

### 上下文

开发可透明扩展的框架。

### 问题

诸如 ORB、应用程序服务器和特定领域软件架构 [SG96] 等框架无法预见必须向用户提供的所有服务。此外，用不最初设计支持的新服务扩展某些类型的框架（尤其是黑盒框架 [HJE95]）也可能不可行。同样，通常也不希望依赖应用程序来实现所有必要的服务，因为这会抵消许多重用的好处。因此，框架开发人员必须解决以下三种力量：

- 框架应允许集成其他服务，而无需修改其核心架构。
  - 例如，应该可以在不修改其内部设计结构 [OMG98b] 的情况下扩展 MiddleORB 以支持安全服务，例如 Kerberos 或 SSL [OSSL00]。
- 将应用程序特定的服务集成到框架中不应影响现有框架组件，也不应要求更改使用该框架的现有应用程序的设计或实现。
  - 例如，向 MiddleORB 添加负载平衡应对现有 MiddleORB 客户端和服务器应用程序是不显眼的。
- 使用框架的应用程序可能需要监控和控制其行为。
  - 例如，某些应用程序可能希望通过反射模式 [POSA1] 控制 MiddleORB 的容错策略 [OMG99g]，以指导其对故障条件的响应。

## 解决方案

允许应用程序通过预定义接口向框架注册“带外”服务，从而透明地扩展框架，然后让框架在发生某些事件时自动触发这些服务。4 此外，打开框架的实现 [Kie92]，以便带外服务可以访问和控制框架行为的某些方面。

详细说明：对于框架处理的指定事件集，指定并公开拦截器回调接口。应用程序可以从此接口派生具体拦截器，以实现以应用程序特定方式处理这些事件发生情况的带外服务。为每个拦截器提供一个分发器，允许应用程序将其具体拦截器注册到框架中。当指定事件发生时，框架通知相应的分发器以调用已注册具体拦截器的回调。

定义上下文对象，以允许具体拦截器在响应事件时自省和控制框架内部状态和行为的某些方面。上下文对象提供方法来访问和修改框架的内部状态，从而打开其实现。当框架分发具体拦截器时，可以将上下文对象传递给它们。

4. 在此上下文中，events 指应用程序级事件，例如 ORB 框架内请求和响应的传递。这些事件通常仅在框架实现内可见。





## 结构

具体框架实例化一个通用且可扩展的架构，以定义特定系统所提供的服务，例如 ORB、Web 服务器或应用服务器。

| 类 | 协作者 |
| --- | --- |
| 具体框架 | 调度器 |
| 职责 | |
| • 定义应用程序服务 | |
| • 集成允许应用程序拦截事件的调度器 | |
| • 将事件委托给关联的调度器 | |

MiddleORB 中提供两种具体框架，一种用于客户端，另一种用于服务器：

- 客户端应用程序使用客户端具体 ORB 框架的编程接口来访问远程对象。此具体框架提供常见服务，例如绑定到远程对象、向对象发送请求、等待回复，并将其返回给客户端。

- 服务器具体 ORB 框架提供互补服务，包括注册和管理对象实现、在传输端点上监听、接收请求、将这些请求调度到对象实现，并将回复返回给客户端。

拦截器与具体框架暴露的特定事件或一组事件相关联。拦截器定义了钩子方法 [Pree95] [GHJV95] 的签名，当相应事件发生时，具体框架将通过指定的调度机制自动调用这些方法。具体拦截器特化拦截器接口并实现其钩子方法，以以应用程序特定的方式处理这些事件。

在我们的 MiddleORB 示例中，我们指定了一个包含多个钩子方法的拦截器接口，当客户端应用程序调用远程操作以及相应服务器接收新请求时，客户端和服务器具体 ORB 框架会自动调度这些方法。

| 类 | 协作者 | 类 | 协作者 |
| :--- | :--- | :--- | :--- |
| 拦截器 | | 具体拦截器 | 上下文对象 |
| 职责 | 定义用于集成带外服务的接口 | 职责 | 实现特定的带外服务<br>使用上下文对象控制具体框架 |

为了允许拦截器处理特定事件的发生，具体框架定义调度器来配置和触发具体拦截器。通常每个拦截器都有一个调度器。调度器定义注册和移除方法，应用程序使用这些方法来订阅和取消订阅具体框架中的具体拦截器。

调度器还定义另一个接口，当具体拦截器已注册的特定事件发生时，具体框架会调用该接口。当具体框架通知调度器此类事件已发生时，调度器会调用所有已为其注册的具体拦截器回调。调度器在容器中维护所有已注册的拦截器。

在我们的 MiddleORB 示例中，客户端具体 ORB 框架实现了一个调度器，允许客户端应用程序拦截某些事件，例如向远程对象发出的请求和传入的对象回复。服务器使用服务器具体 ORB 框架中的相应调度器来拦截相关事件，例如传入的客户端请求和传出的对象回复。可以在 ORB 的不同层中定义其他调度器，以拦截其他类型的事件，例如连接和消息传输事件。

具体拦截器可以使用上下文对象来访问和控制具体框架的某些方面。上下文对象可以提供访问器方法以从具体框架获取信息，并提供变更器方法以控制具体框架的行为。上下文对象可以由具体框架实例化，并在每次回调调用时传递给具体拦截器。在这种情况下，上下文对象可以包含与触发其创建的事件相关的信息。

相反，当拦截器与调度器注册时，可以将上下文对象传递给拦截器。这种设计提供的信息较少，但也带来的开销较小。

| 类 | 协作者 | 类 | 协作者 |
| :--- | :--- | :--- | :--- |
| 调度器 | 拦截器应用程序 | 上下文对象 | 具体框架 |
| 职责 | | 职责 | |
| 允许应用程序注册和移除具体拦截器 | | 允许服务从具体框架获取服务 | |
| 事件发生时调度已注册的具体拦截器回调 | | 允许服务更改具体框架的行为 | |

在我们的 MiddleORB 示例中，拦截器接口定义了方法，当客户端具体 ORB 框架处理传出请求时会自动调度这些方法。这些方法接收一个包含当前请求信息的上下文对象参数。每个上下文对象都定义访问器和变更器方法，允许具体拦截器分别查询和更改 ORB 状态和行为。

例如，上下文对象中的访问器方法可以返回远程操作的参数。使用上下文对象的变更器方法，客户端应用程序的具体拦截器可以将操作重定向到不同的对象。此功能可用于实现自定义负载平衡和容错服务 [ZBS97]。

应用程序运行在具体框架之上并重用其提供的服务。应用程序还可以实现具体拦截器并将其注册到具体框架以处理某些事件。当这些事件发生时，它们会触发具体框架及其调度器来调用执行应用程序特定事件处理的具体拦截器回调。

| 类 | 协作者 |
| :--- | :--- |
| 应用程序 | • 调度器<br>• 具体拦截器 |
| **职责** | |
| • 运行在具体框架之上<br>• 实现具体拦截器并将其注册到调度器 | |

下面的类图说明了拦截器模式中参与者的结构。

![](img/684ff3675353cc8b1d0fe86cb788627a_147_0.png)

## 动态

拦截器模式的典型场景说明了应用程序如何实现具体拦截器并将其注册到相应的调度器。当具体框架通知调度器已发生感兴趣的事件时，调度器随后会调用拦截器回调：

- 应用程序实例化一个实现特定拦截器接口的具体拦截器。应用程序将此具体拦截器注册到合适的调度器。

具体框架随后接收到一个可被拦截的事件。在此场景中，每种事件都有可用的特殊上下文对象。因此，具体框架会实例化一个特定于事件的上下文对象，该对象包含与事件相关的信息，以及访问并可能控制具体框架的功能。

具体框架将事件发生情况通知给相应的调度器，并将上下文对象作为参数传递。

调度器遍历其已注册的具体拦截器容器，并调用它们的回调钩子方法，将上下文对象作为参数传递。

每个具体拦截器都可以使用其上下文对象来检索关于事件或具体框架的信息。处理此信息后，具体拦截器可以选择调用上下文对象上的方法，以控制具体框架及其后续事件处理的行为。

在所有具体拦截器回调方法返回后，具体框架将继续其正常操作。

![](img/684ff3675353cc8b1d0fe86cb788627a_148_0.png)

## 实现

七项实现活动描述了实现拦截器模式的常见方法。

- 1 使用状态机或等效符号对具体框架的内部行为进行建模（如果尚未有此类模型）。此建模不需要捕获具体框架的所有抽象，但应记录与拦截相关的方面。为了尽量减少任何给定状态机的复杂性，具体框架的建模部分可以由较小的状态机组成，这些较小的状态机共同形成一个复合状态机。⁶

每个较小的状态机代表具体框架的特定方面。一旦具体框架的动态方面被建模为状态机，就使用此模型来确定何时何地可以拦截某些事件。

在 ORB 中间件和许多其他基于组件的系统中，至少存在两种具体框架，一种用于客户端角色，另一种用于服务器角色。在这种情况下，具体框架应建模为独立的状态机。一般来说，状态机建模有助于确定在具体框架中放置拦截器的位置以及如何定义其行为。

- 考虑 MiddleORB 定义的客户端具体 ORB 框架。在 ORB 启动期间，此框架被初始化为继续处理客户端请求，直到其关闭。客户端具体 ORB 框架为客户端提供两种类型的服务：

- 当客户端绑定到新的远程对象时，具体框架会创建一个连接到该对象的代理。

- 如果绑定操作成功，客户端可以向远程对象发送请求。每个请求都会被封装并通过预先建立的连接传递到远程对象。成功传递后，具体框架等待对象的响应消息，在消息到达时对其进行解封装，将结果返回给客户端，并转换到空闲状态。

其他错误状态表示遇到问题的情况，例如通信错误或封装错误，



如下图所示。请注意，此图仅展示了客户端具体 ORB 框架内部复合状态机的一部分。

![](img/684ff3675353cc8b1d0fe86cb788627a_150_0.png)

## 2 Identify and model interception points.

This implementation activity can be divided into four sub-activities:

### 2.1 Identify concrete framework state transitions that may not be visible to external applications, but are subject to interception.

For example, a client may want to intercept outgoing requests so it can add functionality, such as logging or changing certain request parameters, dynamically. We call these state transitions 'interception points'.

### 2.2 Partition interception points into reader and writer sets.

The reader set includes all state transitions in which applications only access information from the concrete framework. Conversely the writer set includes all state transitions in which applications can modify the behavior of the concrete framework.

### 2.3 Integrate interception points into the state machine model.

Interception points can be modeled in the state machine by introducing intermediary states. If a state transition is subject to interception, place a new interception state between the source state and the sink state of the original transition. This interception state triggers the corresponding interceptors. For interception points that belong to the writer set, introduce additional state transitions in which the following properties apply:

- The interception state is the start node and
- The target nodes are states that represent the subsequent behavior of the concrete framework after the interception.

Many component-based distributed systems define peer concrete frameworks, such as client and server ORBs, that are organized in accordance with the Layers pattern [POSA1]. When identifying interception points in one of these concrete frameworks, introduce a related interception point in the other peer concrete framework at the same logical layer. For example, if a client ORB intercepts outgoing requests, it is likely that the server ORB should also intercept incoming requests. When integrating layered services, such as adding security tokens on the client-side and encrypting outgoing request data, a corresponding interceptor is therefore required on the server to extract the security token and decrypt the incoming data.

By applying the state machine model of the client concrete ORB framework shown above, we can identify the potential interception points shown in the following table:

| Interception Point | Description | Reader / Writer |
|---|---|---|
| Shut-down | The concrete framework is shutting down its operation. Clients may need to perform certain cleanup work, such as freeing resources they have allocated previously. | Reader |
| Binding | The client application is binding to a remote object. The concrete framework instantiates a new proxy and establishes a communication channel. A monitoring service might intercept this event to visualize new client/object relationships. | Reader |
| PreMarshalOutRequest | The client application sends a request to the remote object. Interceptors might be used to change the target object or the parameter values to support load balancing, validate certain preconditions, or encrypt parameters. | Reader + Writer |
| PostMarshalOutRequest | The client concrete ORB framework has marshaled the data but not yet delivered it. A client may be interested in monitoring activities, such as starting a timer to measure the round-trip latency. | Reader |
| PreMarshalInReply | The reply just arrived and the concrete framework has not yet demarshaled the data. A client may be interested in monitoring this event or stopping a round-trip latency timer. | Reader |
| PostMarshalInReply | The client concrete ORB framework has marshaled the reply. An interceptor might evaluate post-conditions or change the result. For example, it could decrypt the result if it was encrypted by a server-side interceptor. | Reader + Writer |

Additional interception points may be required if a client intercepts exceptions, such as failed connection events. The server concrete ORB framework can also define peer interception points.

### 2.4 Partition interception points into disjoint interception groups.

To process events, concrete frameworks often perform a series of related activities, each of which may be associated with an interception point. To emphasize the relationship between each activity, it may be useful to coalesce a series of semantically-related interception points into an interception group.

For example, all interception points associated with sending a request can form one interception group, whereas all interception points associated with receiving a request can form another group. These interception groups help to minimize the number of necessary interceptors and dispatchers as shown in implementation activity 4 (123).

To identify interception groups, analyze the state machine for interception points that are located in the same area of the state machine and participate in the same activity. For example, interception points that are triggered by transitions originating from a particular state, ending in a particular state, or ending in a particular set of neighbor states may be candidates for consideration as part of the same interception group.

- In MiddleORB, both the PreMarshalOutRequest and PostMarshalOutRequest interception points participate in sending a request. These interception points can therefore constitute the OutRequest interception group. This interception group coalesces all events related to the activities of sending a request in order to differentiate these events from other interception groups, such as InRequest, OutReply, or InReply.

## 3 Specify the context objects.

Context objects allow interceptors to access and control aspects of the framework's internal state and behavior in response to certain events. Three sub-activities can be applied to specify context objects:

### 3.1 Determine the context object semantics.

Context objects provide information about an interception point and may also define services to control the framework's subsequent behavior. Concrete interceptors use the information and services to handle interception points in an application-specific manner. The accessor and mutator methods defined for context objects can be based on information that a concrete framework provides to interceptors, as well as the degree to which a framework is 'open':

- If an interception point belongs to the reader set, determine what information the concrete framework should provide the interceptor for each event it handles. For example, if a context object provides information about a particular remote operation invocation, it may contain the reference of the target object being called as well as the operation's name and parameter values.

- If the interception point belongs to the writer set, determine how to 'open' the concrete framework's implementation so that concrete interceptors can control selected aspects of its behavior [Kie92]. For example, if a context object provides information about a particular remote operation invocation, it may contain methods that can modify the operation's parameter values. The design force to balance here, of course, is 'open extensibility' versus 'error-prone interception code'.

Although concrete frameworks with open implementations can have powerful interceptors, they are also more vulnerable to interceptors that maliciously or accidentally corrupt the concrete framework's robustness and security. Some interception designs therefore disallow mutator functionality within context objects.

### 3.2 Determine the number of context object types.

Here are two strategies for selecting the number and types of context objects:

- Multiple interfaces. If the interception points in a concrete framework cover a diverse set of requirements, different types of context objects can be defined for different interception points. This strategy is flexible, because it allows fine-grained control of particular interception points. However it increases the number of interfaces that developers of concrete interceptors must understand.

- Single interface. It is possible to specify a generic context object with a single interface. Using a single interface reduces the number of context object interfaces, but may yield a bloated and complex context object interface.

In general, multiple interfaces are useful when client applications intercept a wide variety of different framework events. In other cases, however, the single interface strategy may be preferable due to its simplicity.

When the MiddleORB client ORB framework intercepts outgoing client requests, applications may want to access and/or control the following aspects:

- Reading and changing the target object reference to implement fault tolerance or load balancing.

- Reading and modifying parameter values to encrypt data, validate selected arguments, or change behavior reflectively [POSA1].

- Adding new data to the request to send out-of-band information, such as security tokens or transaction contexts.

- Integrating custom parameter marshallers and demarshallers.

These activities correspond to those specified by the PreMarshalOutRequest and PostMarshalOutRequest interception points outlined in the table in Implementation activity 2.3 (118). We therefore introduce


两个相应的上下文对象类型，UnmarshalledRequest 和 MarshaledRequest。接口 UnmarshalledRequest 的结构如下：

```
public interface UnmarshalledRequest {
    public String getHost(); // get host
    public void setHost(String host); // set host
    public long getPort(); // get server port
    public void setPort(long newPort); // set new port
    public String getObjName(); // get object name
    public void setObjName(String newName); // set name
    public String getMethod(); // get method name
    public void setMethod(String name); // set method
    public void setMethod(String name, Object[] parameters); // set method parameters
    public Object getArg(int i); // get i'th arg
    public void setArg(long i, Object o); // set i'th arg
    public void addInfo(Object info); // add extra info
} // ...
```

### 3.3 定义如何将上下文对象传递给具体拦截器。

上下文对象由具体框架实例化。它们通过以下两种策略之一传递给具体拦截器：

- 每次注册。在此策略中，当拦截器与分发器注册时，上下文对象会传递给拦截器一次。
- 每次事件。在此策略中，每次回调调用时，上下文对象都会传递给具体拦截器。

每次事件策略允许具体框架提供关于特定事件发生的细粒度信息。相比之下，每次注册策略仅提供特定事件类型所有发生中共通的一般信息。然而，每次事件策略可能会带来更高的开销，因为需要反复创建和删除上下文对象。

## 4 指定拦截器。

拦截器定义了一个通用接口，具体框架通过分发器在触发拦截点时使用该接口调用具体拦截器。为实现活动 2.4 (120) 中识别的每个拦截组定义一个拦截器。因此，每个派生自特定拦截器的具体拦截器都负责处理特定拦截组的所有拦截点。

对于拦截组中的每个拦截点，拦截器定义一个指定的回调钩子方法。因此，拦截点与拦截器钩子方法之间存在一对一关系。通常，拦截器对应于观察者模式 [GoF95] 中的观察者角色，其回调钩子方法扮演特定于事件的更新方法的角色。如果应用了实现活动 3 (121) 中描述的“每次事件”上下文对象策略，则可以将上下文对象作为参数传递给具体拦截器的回调钩子方法。这些方法可以根据实现活动 6 (126) 中描述的策略返回结果或引发异常。

- 在实现活动 2.4 (120) 中，我们识别了拦截组 OutRequest。下面我们为该拦截组说明一个常见的拦截器接口：

```
public interface ClientRequestInterceptor {
    public void onPreMarshalRequest(
        UnmarshalledRequest context);
    public void onPostMarshalRequest(
        MarshalledRequest context);
}
```

对于与 OutRequest 拦截组关联的每个拦截点，ClientRequestInterceptor 定义一个单独的钩子方法，该方法由分发器在适当的拦截点回调。

## 5 指定分发器。

为每个拦截器定义一个分发器接口，应用程序可以使用该接口向具体框架注册和移除具体拦截器。此外，该接口由框架用于分发在拦截点注册的具体拦截器。涉及两个子活动：

### 5.1 指定拦截器注册接口。

分发器对应于观察者模式 [GoF95] 中的主体角色。它为拦截器（对应于观察者角色）实现一个注册接口。应用程序将具体拦截器的引用传递给注册方法，该方法根据管理器模式 [Som97] 将引用存储在容器中。

为了实现不同的回调策略，应用程序可以向分发器传递其他参数。例如，它可以传递一个优先级值，该值确定当多个拦截器为同一拦截点注册时的调用顺序，如实现活动 6 (126) 中所述。分发器向应用程序返回一个键，用于唯一标识注册的拦截器。当应用程序移除其先前注册的拦截器时，会将此键传递给分发器。

为了自动化拦截器注册并隐藏其实现，具体框架可以实现辅助类，这些类提供拦截器接口的“无操作”实现。这些类的构造函数会自动将实例注册到具体框架。应用程序从适当的辅助类派生其具体拦截器实现，重写其方法并调用基类构造函数以隐式注册其拦截器。

通常，特定分发器可以将具体框架中其对应事件类型的每次发生转发给为这些事件注册的具体拦截器。因此，分发器通常使用单例模式 [GoF95] 实现。

- 以下 ClientRequestDispatcher 类中定义的方法允许应用程序向 MiddleORB 具体框架注册和移除 ClientRequestDispatcher 实例：

```
public class ClientRequestDispatcher {
    // Interceptors are stored in a Java vector and called
    // in FIFO order.
    Vector interceptors_;

    synchronized public void
    registerClientRequestInterceptor
    (ClientRequestInterceptor i) {
        interceptors.addElement(i); // Add interceptor.
    }

    synchronized public void
    removeClientRequestInterceptor
    (ClientRequestInterceptor i) {
        // Remove interceptor.
        interceptors.removeElement(i);
    }
} // ...
```

### 5.2 指定分发器回调接口。

当发生拦截事件时，具体框架通知其分发器。收到通知后，分发器调用其注册的具体拦截器的相应钩子方法。分发器通常向具体框架提供与其关联的拦截器向分发器提供的相同接口。

这种相似性有两个原因：

- 它简化了性能，允许分发器高效地将事件通知委托给其注册的拦截器，而无需转换任何参数。
- 如果分发器的公共接口发生更改，它可以本地化并最小化所需的修改。此类修改的示例可能是向与分发器回调接口关联的拦截组添加新的拦截点。在这种情况下，将向回调接口添加一个额外的钩子方法。

在 MiddleORB 中，内部分发器 ClientRequestDispatcher 还实现了接口 ClientRequestInterceptor：

```
public class ClientRequestDispatcher implements ClientRequestInterceptor { /* ... */ }
```

因此，MiddleORB 客户端具体 ORB 框架可以使用此接口中的回调钩子方法，向分发器通知所有与客户端请求相关的事件。

## 6 在具体框架中实现回调机制。

当发生拦截事件时，具体框架通知相应的分发器。然后，分发器依次调用所有已注册的具体拦截器回调的钩子方法。因此，需要一种机制将事件从具体框架传播到其分发器，并从分发器传播到已注册的拦截器。该机制可以通过两次应用观察者模式 [GoF95] 来实现。

第一次应用观察者模式发生在具体框架到达拦截点时。此时，它创建适当的上下文对象并通知分发器事件的发生。在观察者模式的术语中，具体框架是被分发器观察的主体。

当具体框架通知分发器时，它可以将上下文对象作为参数传递，也可以使用预先分配的单例上下文对象，该对象充当具体框架的接口。在第一种策略中，所有与事件相关的信息都封装在上下文对象中，而第二种策略要求具体框架存储所有必要信息。The


策略的选择取决于具体框架的设计，如实现活动 3.3（123）中所述。

观察者模式的第二种应用发生在调度器被通知之后。此时，它会遍历在该拦截点注册的所有拦截器，并调用其接口中的相应回调方法，将上下文对象作为参数传递。因此，调度器也是由具体拦截器观察的主题。

调度器的内部回调机制可以使用迭代器模式 [GoF95] 来实现。同样，调度器可以应用策略模式 [GoF95]，以允许应用程序从多种拦截器回调顺序中进行选择：

- 简单的调用策略包括“先进先出”（FIFO）或“后进先出”（LIFO）顺序策略，其中拦截器按其注册顺序或相反顺序被调用。当使用拦截器模式实现特定的“拦截器栈”时，可以使用组合的 FIFO/LIFO 方法来处理遍历栈的消息。在客户端，可以使用 FIFO 策略将消息沿栈向下传递。在服务器端，可以使用 LIFO 策略将消息沿栈向上传递。

- 更复杂的顺序回调策略按优先级顺序调度具体拦截器。在此策略中，应用程序在向调度器注册具体拦截器时传递优先级参数。在传播事件时，调度器先调用优先级较高的拦截器。

- 另一种复杂的回调策略基于职责链模式 [GoF95]。如果具体拦截器可以处理其调度器传递的事件，则返回相应的结果。否则，它可以返回特殊值或引发异常，以表明它不感兴趣于拦截该事件。在这种情况下，回调调度机制会要求链中的下一个拦截器处理该事件。此过程在某个拦截器处理事件后停止。

如果拦截器遇到阻止其成功完成工作的错误条件，它可以引发异常或返回失败值，以将这些错误传播给处理程序。在这种情况下，具体框架必须做好处理这些错误的准备。

当客户端具体对象请求代理（ORB）框架处理请求时，它会实例化一个上下文对象，并通知相应的调度器遍历已注册的拦截器，以调用它们适当的事件处理钩子方法，例如 onPreMarshalRequest()：

```
public class ClientRequestDispatcher {
// ...
public void dispatchClientRequestInterceptorPreMarshal
(UnmarshaledRequest context) {
Vector interceptors;
synchronized (this) { // Clone vector.
interceptors = (Vector)
interceptors.clone ();
}
for (int i = 0; i < interceptors.size (); ++i) {
ClientRequestInterceptor ic =
(ClientRequestInterceptor)
interceptors.elementAt (i);
// Dispatch callback hook method.
ic.onPreMarshalRequest (context);
}
}
// ...
}
```

- 7 实现具体拦截器。具体拦截器可以以特定于应用程序的方式从相应的拦截器接口派生并实现它。具体拦截器可以使用作为参数接收到的上下文对象来：
  - 获取关于已发生事件的更多信息，或
  - 控制具体框架的后续行为，如实现活动 3（121）中所述

扩展接口模式（141）可以应用于将应用程序中不同拦截器类型的数量最小化。每个拦截接口都成为单个拦截器对象的扩展接口。因此，同一个“物理”对象可以用于实现不同的“逻辑”拦截器。

客户端应用程序可以提供其自己的 ClientRequest-Interceptor 类：

```
public class Client {
    static final void main (String args[]) {
        ClientRequestInterceptor myInterceptor =
        // Use an anonymous inner class.
        new ClientRequestInterceptor () {
            public void onPreMarshalRequest
            (UnmarshalledRequestContext) {
            System.out.println
            // (context.getObj() ) + " called");
        }
        ...
        public void ... onPostMarshalRequest
        (MarshalledRequest context) { /* ... */ }
    };
    ClientRequestDispatcher.theInstance ().
    registerClientRequestInterceptor
    (myInterceptor);
    // Do normal work.
}
```

在此实现中，客户端的 main() 方法创建一个匿名 ClientRequestInterceptor 内部类的实例，并将其注册到 ClientRequestDispatcher 类的单例实例中。每当客户端具体对象请求代理（ORB）框架遇到客户端请求事件时，它会通知调度器，随后调度器会回调已注册拦截器的适当钩子方法。在此示例中，拦截器仅在方法被调用后但在编组前于屏幕上打印一条消息。

## 示例已解决

应用程序可以使用拦截器模式将自定义负载均衡机制集成到 MiddleORB 中。通过使用拦截器，该机制对客户端应用程序、服务器应用程序以及对象请求代理（ORB）基础架构本身都是透明的。在此示例中，客户端应用程序插入了一对具体拦截器：

- 绑定拦截器。当客户端绑定到远程对象时，绑定拦截器确定后续对 CORBA 对象的调用是否应进行负载均衡。所有此类“负载均衡”对象都可以自动复制到预定义的服务器机器上（GS97）。关于负载均衡、服务器和可用复制对象的信息可以维护在对象请求代理（ORB）的实现仓库 [Hen98] 中，并缓存在内存驻留表中。关于当前系统负载的信息可以存储在单独的表中。

- 客户端请求拦截器。当客户端对远程对象调用操作时，客户端请求具体拦截器会被调度。此拦截器检查对象是否已复制。如果是，拦截器会找到负载较轻的服务器机器，并将请求转发到相应的目标对象。测量当前负载的算法可以使用策略模式 [GoF95] 进行配置。因此，客户端开发人员可以透明地替换自己的算法，而不会影响对象请求代理（ORB）基础架构或客户端/服务器应用程序逻辑。

以下图示说明了绑定拦截器在多个服务器上复制了负载均衡对象之后，客户端请求拦截器执行的场景：

![](img/684ff3675353cc8b1d0fe86cb788627a_162_0.png)

此场景包含三个步骤：

- 客户端对复制对象调用操作（1）。
- 客户端请求拦截器拦截此请求（2）。随后，它查询包含对象副本的表，以确定负载最轻的服务器（3）。绑定拦截器在对象复制时之前已创建此表。
- 客户端对象请求代理（ORB）将请求转发到负载较轻的服务器（4）。然后，服务器的对象请求代理（ORB）将其交付给驻留在该服务器上的对象实现（5），并调度其操作（6）。

## 变体

拦截器代理变体（也称为委托者）。此变体常用于分布式系统的服务器端，以拦截远程操作。服务器具体框架会自动实例化一个代理（POSA1），指向驻留在服务器上的本地对象实现。该代理实现与对象相同的接口。代理实例化时，会收到对实际服务器对象的引用。

当客户端发出请求时，服务器的代理会拦截传入请求并执行某些预处理功能，例如启动新事务或验证安全令牌。然后，代理将请求转发到本地服务器对象，该对象在代理建立的上下文中执行其处理操作：

![](img/684ff3675353cc8b1d0fe86cb788627a_163_0.png)

对象处理完成后，代理会执行所需的任何后处理，并将结果（如果有）返回给客户端。客户端和服务器对象都不知道拦截器代理的存在。

每个调度器单个拦截器。此变体仅允许一个拦截器向特定调度器注册。当不需要多个拦截器时，此限制可以简化模式的实现，在这种情况下，具体框架无需保留整个拦截器集合。





在 MiddleORB 中可能有一个拦截器接口，用于动态更改具体框架的传输协议 [Naka00]。最多应有一个拦截器来更改具体框架的默认行为。因此，没有理由注册一组不同的拦截器，每个拦截器都负责更改传输协议。

### 拦截器工厂

当具体框架多次实例化同一个类且该类的每个实例都需要拦截时，适用此变体。应用程序不再为每个对象显式地向分发器注册拦截器，而是向具体框架注册拦截器工厂。因此，具体框架实例化的每个对象，它也会使用提供的工厂实例化一个具体拦截器。

在 MiddleORB 中，服务器具体 ORB 框架创建的每个对象实现都可能有一个不同的拦截器。此外，客户端具体 ORB 框架可以使用工厂为每个代理实例化一个单独的客户端拦截器。

### 隐式拦截器注册

与其通过分发器显式注册拦截器，不如让具体框架动态加载拦截器。实现此策略有两种方式：

- 具体框架在预定义位置搜索拦截器库。然后将这些库加载到具体框架中，并在安装并向其分发事件之前，确保它们支持所需的拦截器接口。

- 具体框架可以使用运行时配置机制动态链接拦截器，例如由 Component Configurator 模式 [75] 定义的机制。在这种设计中，具体框架内的组件配置器组件会解释一个脚本，该脚本指定要链接哪些拦截器、在哪里找到包含这些拦截器的动态链接库（DLL）以及如何初始化它们。然后，组件配置器会链接指定的 DLL，并将其中包含的拦截器注册到具体框架中。

## 已知应用

面向服务器端组件的基于组件的应用服务器，例如 EJB [Maha99]、CORBA Components [OMG99a] 或 COM+ [Box97]，实现了拦截器代理变体。为了帮助开发人员专注于其应用程序特定的业务逻辑，引入了特殊的具体框架——在此语境中通常称为“容器”——以将组件与系统特定的运行时环境隔离开来。组件无需实现所有基础架构服务，例如事务、安全性或持久性，而是使用配置特定的属性来声明其要求。下图说明了这种容器架构：

![](img/684ff3675353cc8b1d0fe86cb788627a_165_0.png)

在实例化新组件后，具体框架还会实例化一个拦截器代理并将其与该特定组件关联，例如，在初始化期间为代理提供组件引用。任何客户端请求到达后，代理都会检查组件的配置特定属性并执行其期望的服务，例如启动新事务。

应用服务器通常提供标准拦截器模式的一个实例，以通知组件生命周期事件，例如连接启动和终止、组件激活和钝化，或事务特定事件。

CORBA 实现 [OMG98c] 例如 TAO [SLM98] 和 Orbix [Bak97] 应用拦截器模式，以便应用程序开发人员可以集成额外服务来处理特定类型的事件。拦截器通过将请求处理与发送和接收请求及回复所需的传统 ORB 通信机制分离开来，增强了 ORB 的灵活性。

例如，Orbix 定义了基于“灵活绑定” [Shap93] 概念的过滤器概念。通过从预定义基类派生，开发人员可以拦截事件。常见事件包括客户端发起的远程操作传输和到达，以及对象实现发起的回复传输和到达。开发人员可以选择在封装之前或之后拦截请求或结果。Orbix 程序员可以利用相同的过滤机制来构建多线程服务器 [SV96a] [SV96b] [SV96c]。其他 ORB，例如 Visibroker，实现了拦截器模式的拦截器工厂变体。

OMG 引入了 **CORBA 可移植拦截器** 规范 [OMG99f] 以标准化 CORBA 兼容实现中拦截器的使用。可移植拦截器与客户端和服务器之间的通信紧密相关。因此，它们可以影响交换过程中的 CORBA 请求和回复的内容，如以下两个示例所示：

- 客户端安全拦截器可以在请求离开客户端进程之前，透明地向请求添加授权信息。然后，接收服务器中的匹配服务器端安全拦截器可以在请求分发之前验证客户端是否有权对目标对象调用请求。如果授权失败，应拒绝该请求。

- 事务拦截器是可移植拦截器的另一个示例。此拦截器在请求离开客户端之前向请求添加事务 ID。相应的服务器端事务拦截器随后确保请求在该特定事务的上下文中分发到目标对象。

### 容错 ORB 框架

拦截器模式已应用于多个容错 ORB 框架，例如 Eternal 系统 [NMN99] [MMN99] 和 CORBA 容错规范 [OMG99g]。Eternal 拦截客户端通过较低级 I/O 子系统发出的系统调用，并将这些系统调用映射到可靠多播子系统。Eternal 不修改 ORB 或 CORBA 语言映射，从而确保应用程序对容错的透明性。

AQuA 框架（CORBA++98）也提供了拦截器模式的一个变体。AQuA 网关充当 CORBA 对象和 Ensemble 组通信子系统之间的中介，并将 GIOP 消息转换为组通信原语。AQuA 使用 Quality Objects (QuO) [ZBS97] 框架，允许应用程序指定其可靠性要求。

### COM

**COM** [Box97] [HS99a] 程序员可以使用拦截器模式在其组件中实现标准接口 *IMarshal*。*IMarshal* 提供自定义封送功能，而不是标准封送，这出于多种原因很有用。例如，自定义封送可用于高效地通过网络发送图结构等复杂数据。

当 COM 运行时系统将接口指针从组件传输到驻留在另一个执行环境中的客户端时，它会查询相应组件以获取拦截器接口 `IMarshal` 的实现。如果组件确实实现了 `IMarshal`，COM 运行时会使用此拦截器接口的方法向组件请求特定信息，以便将数据外部化到流对象中。

### Web 浏览器

Web 浏览器实现拦截器模式，以帮助第三方供应商和用户集成其自身的工具和插件。例如，Netscape Communicator 和 Internet Explorer 允许浏览器为处理特定媒体类型注册插件。当来自 Web 服务器的媒体流到达时，浏览器会提取内容类型。如果浏览器不原生支持该内容类型，它会检查是否有插件为其注册。然后浏览器会自动调用相应的插件来处理数据。

**动态 TAO 反射 ORB** [KRL+00] 支持用于监控和安全性的拦截器。特定的拦截器实现使用组件配置器 [75] 加载到 dynamicTAO 中。使用组件配置器在 dynamicTAO 中安装拦截器，允许应用程序在运行时交换监控和安全策略。





地址变更的地面邮件转发。拦截器模式的一个现实生活示例发生在人们从一所房子搬到另一所房子时。邮局可以被指示拦截寄往原房子的地面邮件，并将其透明地转发到新房子。在这种情况下，邮件内容不被修改，只有目的地址被更改。

## 后果

拦截器模式提供以下优点：

- 可扩展性和灵活性。通过自定义和配置拦截器和分发器接口，具体框架的用户可以在不更改具体框架架构或实现的情况下添加、更改和删除服务。

- 关注点分离。拦截器可以透明地添加，而不会影响现有应用程序代码，因为拦截器与应用程序行为解耦。拦截器可以被视为被编织到应用程序中的切面 [KLM+97]，以便程序员可以专注于应用程序逻辑，而不是基础设施服务。拦截器模式还有助于解耦编写拦截器代码的程序员与负责开发和部署应用程序逻辑的程序员。

- 对框架监控和控制的支持。拦截器和上下文对象有助于动态从具体框架获取信息，以及控制其行为。这些功能帮助开发人员构建管理工具、调试器和其他高级服务，例如负载平衡和容错。当客户端调用远程操作时，拦截器可以自动收到通知。通过使用上下文对象，拦截器可以将方法调用中指定的目标对象从原始目标更改为提供所请求服务的另一台服务器。服务器的选择可以取决于各种动态因素，例如当前服务器负载或可用性。如果框架无法成功完成请求，可以激活另一个拦截器，将请求重新发送到提供相同服务的复制服务器，从而通过复制增强容错 [OMG99a]。

- 层对称性。为了实现分层服务，开发人员可以为具体框架暴露的相关事件引入对称拦截器。例如，在CORBA环境中，开发人员可以编写客户端拦截器来创建安全令牌，并自动将这些令牌添加到传出请求中。同样，他们可以编写对称的服务器端拦截器，在将传入请求转发到实际对象实现之前提取这些令牌。

- 可重用性。通过将拦截器代码与其他应用程序代码分离，拦截器可以跨应用程序重用。例如，用于将信息写入日志文件的拦截器可以重用于需要相同类型日志功能的其他应用程序。

### 负面影响

拦截器模式还会带来以下负面影响：

- 复杂的设计问题。预测使用特定具体框架的应用程序的需求并非易事，这使得决定提供哪些拦截器分发器变得困难。一般来说，提供不足的分发器会降低具体框架的灵活性和可扩展性。相反，提供过多的分发器可能会产生庞大、低效的系统，这些系统难以实现、使用和优化。当具体框架定义许多不同的拦截器接口和分发器时，也会出现类似问题。在这种情况下，拦截器实现者必须处理所有这些异构的可扩展性机制。如果存在太多不同的机制，则难以学习和使用它们。相比之下，仅提供一个通用拦截器和一个通用分发器可能会导致臃肿的接口或复杂的方法签名。一般来说，如果不了解常见的应用程序用法，就很难找到正确的平衡点。

- 恶意或错误的拦截器。如果具体框架调用的拦截器未能返回，整个应用程序可能会阻塞。为了防止阻塞，具体框架可以使用可配置的超时值。如果拦截器在指定时间后未返回控制权，单独的线程可以中断拦截器的执行。然而，这种方法可能会使具体框架设计复杂化。例如，可能需要复杂的功能来帮助具体框架从超时中恢复，而不会泄漏资源或损坏重要的数据结构。拦截器还可能阻止未预料的活动或导致运行时错误。很难防止这些问题，因为具体框架和拦截器通常在同一地址空间中执行。

- 潜在的拦截级联。如果拦截器利用上下文对象更改具体框架的行为，它可能会触发新事件，从而在底层状态机中启动状态转换。这些状态转换可能导致具体框架调用一系列拦截器，这些拦截器触发新事件，以此类推。拦截级联可能导致严重的性能瓶颈或死锁。具体框架提供的拦截器分发器越多，拦截级联的风险就越大。

## 另请参阅

*模板方法模式* [GoF95] 为算法指定了一个骨架——称为“模板”方法——其中算法的不同步骤可以变化。这些变体的执行被委托给钩子方法，这些方法可以在客户端提供的子类中重写。因此，模板方法可以被视为轻量级具体框架，而钩子方法则是轻量级拦截器。*模板方法模式* 可用于在特定抽象级别上本地利用拦截，而*拦截器模式* 则将拦截作为横跨框架架构多个层的基本设计方面加以推广。

*职责链模式* [GoF95] 定义了可以插入到请求发送者和接收者之间的不同处理程序。与拦截器模式一样，这些处理程序可用于在发送者和接收者之间集成额外服务。然而，在职责链模式中，请求会被转发，直到其中一个中介处理程序处理该请求。相比之下，拦截器模式中的分发器通常会将事件转发给所有已为其注册的具体拦截器。

为了模拟拦截器模式，职责链中的每个中介处理程序因此必须同时*处理*并*转发*请求。然而，拦截器和职责链在另外两个方面有所不同。职责链中的事件处理程序被链接在一起，正如模式名称所暗示的那样。相比之下，框架中的具体拦截器不需要链接在一起，而是可以在分层架构 [POSA1] 的各种抽象级别中关联。职责链中的事件处理程序也无法控制其他事件处理程序或应用程序组件的后续行为。相反，拦截器模式的一个关键方面是其在特定事件发生时控制具体框架后续行为的能力。

*管道与过滤器模式* [POSA1] 定义了一种处理数据流的架构，其中每个处理步骤都封装在过滤器组件中。数据通过管道在相邻过滤器之间传递。如果具体框架结构为管道与过滤器架构，且客户端和对象作为端点，则管道与过滤器链中的每个管道都定义了拦截器可以插入到相邻过滤器之间的潜在位置。在这种情况下，拦截器的注册包括重新配置管道与过滤器链。

上下文对象是从源过滤器传递给拦截器的信息。拦截器负责以适当格式将信息发送到目标过滤器。然而，在管道与过滤器模式中，过滤器通过管道链接在一起，而在拦截器模式中，不同层级的具体拦截器通常是独立的。此外，管道与过滤器为完整应用程序“管道”定义了基本计算模型，而拦截器用于在任何类型的具体框架中实现“带外”服务。

*代理模式* [GoF95] [POSA1] 为对象提供代理或占位符，以控制对其自身的访问。尽管代理可用于向系统集成额外功能，但其使用仅限于系统中已经可见的对象。相比之下，拦截器允许外部组件访问和控制内部及其他“不可见”组件。如变体部分所述，要实例化拦截器代理变体，我们可以使用诸如上下文对象等增强功能来实例化代理模式。

*观察者* [GoF95] 和*发布-订阅* [POSA1] 模式有助于同步协作组件的状态。这些模式执行单向变化传播，其中发布者可以在主题状态发生变化时通知一个或多个观察者/订阅者。与拦截器模式不同，观察者和发布-订阅模式不指定观察者/订阅者应如何访问发布者的功能，因为它们仅定义了从发布者到订阅者的单向通信。这些模式还强调事件通知，而拦截器模式则侧重于将服务集成到框架中。





这些差异也体现在事件对象与上下文对象的区别上。事件对象通常包含与当前事件相关的值，而上下文对象提供了一个额外的编程接口，用于访问和控制具体框架。因此，观察者模式和发布-订阅模式可以被视为拦截器模式的变体，其中上下文对象对应于从扮演主体角色的具体框架传递到扮演观察者/订阅者角色的拦截器的事件类型。

反射模式 [POSA1] 提供了一种改变软件系统结构和行为的机制。基础层对象包含应用程序逻辑。额外的一层，即元层，提供关于系统属性的信息，并允许开发者控制基础层的语义。反射模式与拦截器模式的关系是双重的：

- 拦截提供了一种实现反射机制的手段。例如，为了实例化反射模式，我们可以引入调度器，帮助开发者通过向元层注册拦截器来引入新行为。因此，拦截可以被视为一种轻量级的反射方法，更容易实现且消耗更少的CPU和内存。此外，拦截仅暴露底层系统的某些内部细节，而反射通常覆盖更广泛的范围。

- 反射可以定义一种拦截机制。反射的主要意图是允许应用程序观察其自身状态，以便动态改变自身行为。相比之下，拦截器的主要意图是允许其他应用程序扩展和控制具体框架的行为。

反应器模式 (179) 对从一个或多个客户端并发传递到应用程序的服务请求进行解复用和分发。虽然反应器模式专注于处理特定于系统的事件，但拦截器模式有助于拦截特定于应用程序的事件。反应器模式通常用于处理通信框架较低层中发生的系统事件，而拦截器模式则用于框架与应用程序之间的多个层中。

## 扩展接口

扩展接口设计模式允许组件导出多个接口，以防止在开发者扩展或修改组件功能时出现接口臃肿和客户端代码中断的情况。

### 示例

考虑一个电信管理网络（TMN）[ITUT92] 框架，该框架可以定制以监控和控制远程网络元素，例如 IP 路由器和 ATM 交换机。每种类型的网络元素都根据模型-视图-控制器模式 [POSA1] 建模为多部分框架组件。视图和控制器位于管理应用程序控制台上。视图在控制台上呈现网络元素的当前状态，控制器允许网络管理员管理网络元素。

模型驻留在网络元素上，并与视图和控制器通信以接收和处理命令，例如将有关网络元素的状态信息发送到管理应用程序控制台的命令。TMN 框架中的所有组件都组织成层次结构。下图所示的 UniversalComponent 接口提供每个组件所需的通用功能，例如显示网络元素的关键属性和访问其邻居。

![](img/684ff3675353cc8b1d0fe86cb788627a_173_0.png)

```java
public interface UniversalComponent {
    public void render() { ... }
    public int getState() { ... }
    public long getPermissions() { ... }
    public Enumeration getNeighbors() { ... }
    public void lookUp() { ... }
    public void setData(String key, Object v) { ... }
    public Object getData(String key) { ... }
    public void setData(String key, Object v) { ... }
    // ... many other methods ...
}
```

从理论上讲，如果上面所示的 UniversalComponent 接口从未更改，这种设计可能是合适的，因为它将允许客户端应用程序通过统一接口访问广泛的网络元素。然而，在实践中，随着 TMN 框架越来越流行，管理应用程序开发者将请求向 UniversalComponent 接口添加新功能和新方法，例如 dump() 和 persist()。

随着时间的推移，这些请求的添加可能会用初始框架设计中未预料的功能使接口臃肿。如果直接向 UniversalComponent 接口添加新方法，则所有客户端代码都必须更新并重新编译。这既繁琐又容易出错。因此，一个关键的设计挑战是确保 TMN 框架的演进式扩展不会使其接口臃肿或中断其客户端代码。

### 上下文

组件接口可能随时间演变的应用程序环境。

### 问题

应对不断变化的应用程序需求通常需要修改和扩展组件功能。有时，在组件发布给应用程序开发者之前，可以预料到所有接口更改。在这种情况下，可能可以应用“里氏替换原则” [Mar95]。该原则定义了稳定的基础接口，其方法仅可通过子类化和多态性来扩展。

然而，在其他情况下，设计稳定的接口很困难，因为需求可能在组件交付并集成到应用程序后以未预料的方式发生变化。如果不小心处理，这些更改可能会中断使用组件的现有客户端代码。此外，如果新功能仅由少数应用程序使用，则所有其他应用程序都必须承担不必要的时间和空间开销，以支持它们不需要的组件服务。

为避免这些问题，可能需要设计支持演进（包括预期和非预期）的组件。这需要解决四种力量：

- 当组件接口不变时，对组件实现的修改不应中断现有客户端代码。

- 如果我们的 UniversalComponent 接口的实现将其状态持久地存储在外部存储中，只要组件的接口不变，即使此功能以不同方式重新实现，客户端也不应受到影响。

- 当开发者用对外可见的新服务扩展组件时，现有客户端代码不应中断。理想情况下，不应需要重新编译客户端代码。

- 可能需要向 UniversalComponent 接口添加日志服务，以便管理应用程序和网络元素可以将信息记录到中央存储库中。了解 UniversalComponent 原始版本的现有客户端不应受此更改影响，而新客户端应能够利用新的日志功能。

- 更改或扩展组件功能应相对简单，既不使现有组件接口臃肿，也不破坏现有组件的内部架构。

- 在添加上述日志服务时，应尽量减少对 UniversalComponent 接口现有实现的更改。

- 应该可以使用相同的接口远程或本地访问组件。如果组件及其客户端分布在网络节点上，组件的接口和实现应该解耦。

- 管理应用程序可以从我们 TMN 系统中对远程网络元素的位置透明访问中受益。因此，应该可以将网络元素管理组件的接口与其物理实现分开。这些可以分布在整个网络中。

### 解决方案

编程客户端通过单独的接口访问组件，每个角色一个接口，而不是编程客户端使用将所有角色合并到单个接口或实现中的单个组件。





详细地说：通过*扩展接口*导出*组件*功能，每个语义相关的操作集对应一个扩展接口。组件必须至少实现一个扩展接口。要为组件添加新功能，或修改现有组件功能，应导出新的扩展接口，而不是修改现有接口。此外，应让客户端通过组件的扩展接口而非其实现来访问组件。因此，客户端仅依赖于组件的不同角色，每个角色由单独的扩展接口表示。

为了使客户端能够创建组件实例并检索组件扩展接口，引入额外的间接层。例如，为每种组件类型引入关联的*组件工厂*来创建组件实例。确保它返回一个初始接口引用，客户端可使用该引用检索其他组件扩展接口。同样，确保每个接口都继承自*根接口*，根接口定义所有组件共有的功能，例如检索特定扩展接口的机制。所有其他扩展接口都从根接口派生。这确保它们至少提供根接口导出的功能。

## 结构

扩展接口模式的结构包括四个参与者：

组件聚合并实现各种服务特定的功能。这些功能通常可以划分为几个独立的角色，每个角色定义一组语义相关的操作。

| 类 | 协作者 |
|---|---|
| 组件 | |
| **职责** | |
| • 扮演不同角色<br>• 实现扩展接口<br>• 返回指向组件工厂的初始引用 | |

我们TMN框架中的组件扮演各种角色，例如存储和检索网络元素的状态，或管理组件内部状态的持久性。

扩展接口导出组件实现的选定方面。组件实现的每个角色都对应一个扩展接口 [RG98]。此外，扩展接口隐式指定一个契约，描述客户端应如何使用组件的功能。该契约定义了调用扩展接口方法的协议，例如可接受的参数类型以及方法必须调用的顺序。

TMN框架中的组件可以实现IStateMemory接口，该接口允许它们在内存中维护其状态。持久性管理器（例如CORBA持久状态服务[OMG99e]）可以使用IStateMemory接口来管理组件持久性，而无需组件暴露其表示细节。

如果添加也实现IStateMemory的新网络元素组件，持久性管理器可以在无需任何更改的情况下管理它们的持久性。IStateMemory接口包含用于准备组件读取和写入其状态的方法，以及其读取和写入操作。因此，接口与其用户之间的隐式契约规定，必须在调用readState()或writeState()之前先调用prepare()方法。

根接口是一种特殊的扩展接口，提供三种类型的功能：

- 所有扩展接口都必须支持的核心功能，例如允许客户端检索其请求的接口的功能。此功能定义了组件必须实现的基本机制，以允许客户端检索并在其接口之间导航。

- 与领域无关的功能，例如管理组件生命周期的方法。

- 特定领域内所有组件都应提供的领域特定功能。

虽然根接口必须实现核心功能，但它不需要支持与领域无关或领域特定的功能。然而，所有扩展接口都必须支持根接口定义的功能。因此，每个扩展接口都可以充当根接口的角色，这保证了每个扩展接口都可以代表客户端请求返回任何其他扩展接口。

| 类 | 协作者 | 类 | 协作者 |
|---|---|---|---|
| 根接口 | 组件 | 扩展接口 | 组件 |
| 职责 | | 职责 | |
| 定义每个扩展接口必须提供的功能。 | | 定义组件提供的特定角色接口。 | |

可以在我们的TMN框架中将UniversalComponent接口定义为根接口。然而，与示例部分中概述的多面且日益臃肿的UniversalComponent接口不同，此根接口仅定义TMN框架中所有组件共有的最小方法集。

客户端仅通过扩展接口访问组件提供的功能。客户端检索到初始扩展接口的引用后，可以使用该引用检索组件支持的任何其他扩展接口。

管理应用程序控制台客户端可以使用TMN框架中的组件在屏幕上以可视化方式呈现网络元素及其关系的状态，并使用持久存储来存储和检索其状态。

要检索初始引用，客户端与特定组件类型关联的组件工厂进行交互。此组件工厂将组件的创建和初始化方面与其处理方面分离。当客户端创建新组件实例时，它会将此任务委托给相应的组件工厂。

组件成功创建后，组件工厂将扩展接口的引用返回给客户端。组件工厂可以允许客户端请求特定类型的初始扩展接口。工厂还可以提供查找并返回现有组件实例引用的功能。

| 类 | 协作者 | 类 | 协作者 |
|---|---|---|---|
| 客户端 | 扩展接口(s)<br>根接口<br>工厂 | 组件工厂 | 组件 |
| 职责<br>• 实现应用程序特定功能<br>• 访问工厂以创建组件实例<br>• 使用扩展接口访问组件功能 | | 职责<br>• 定义创建组件的功能<br>• （可选）包含查找现有组件的逻辑 | |

下面的类图说明了扩展接口模式的参与者。此图强调组件之间的逻辑关系而非物理关系。例如，扩展接口可以使用多重继承或嵌套类实现，如实现活动6.1（第155页）中所述。此类实现细节对客户端是透明的。

![](img/684ff3675353cc8b1d0fe86cb788627a_179_0.png)

## 动态

我们使用两个场景来说明扩展接口模式中的关键协作。场景I描述了客户端如何创建新组件并检索初始扩展接口：

- 客户端请求组件工厂创建新组件并返回特定扩展接口的引用。
- 组件工厂创建新组件并检索其根接口的引用。
- 组件工厂向根接口请求所需的扩展接口，然后将扩展接口的引用返回给客户端。

![](img/684ff3675353cc8b1d0fe86cb788627a_180_0.png)

请注意，工厂可以向客户端返回任何接口，而不必检索特定的扩展接口。然而，此类设计在分布式系统中可能会导致额外的往返，从而增加访问所需接口的开销。

### 场景 II

描述了客户端与扩展接口之间的协作。请注意，组件实现本身对客户端不可见，因为它仅处理扩展接口：

- 客户端在扩展接口A上调用方法，该接口可以是根接口，也可以是扩展接口。
- 组件中扩展接口A的实现执行请求的方法，并将结果（如果有）返回给客户端。
- 客户端在扩展接口A上调用getExtension()方法，并向其传递一个参数，指定客户端感兴趣的扩展接口。getExtension()



该方法定义在根接口中，因此所有扩展接口都支持该方法。组件中扩展接口 A 的实现会定位请求的扩展接口 B，并向客户端返回对其的引用。

- 客户端在扩展接口 B 上调用方法，该方法随后在组件实现中执行。

![](img/684ff3675353cc8b1d0fe86cb788627a_181_0.png)

## 实现

本节描述与实现扩展接口模式相关的活动。任何使用过 Microsoft 组件对象模型 (COM) [Box97]、Enterprise JavaBeans (EJB) [MaHa99] 或 CORBA 组件模型 (CCM) [OMG99a] 的人都应该对该模式很熟悉，因为它捕获并概括了这些组件技术背后的核心概念。

- 1. 确定设计的稳定性和长期应用需求。在应用扩展接口模式之前，确定是否真的需要它非常重要。虽然该模式是解决特定一组力量的强大解决方案，但其实现并非易事。如果不必要地应用，它还会显著复杂化软件设计。

因此，我们建议仔细考虑问题部分中概述的力量。在应用此模式之前，应确保在软件系统中面对这些问题。例如，可能会发现接口所需的 *完整* 方法集可以在系统开发期间确定，并且随着应用需求的发展，接口不会随时间而改变。在这种情况下，使用 Liskov 替换原则 [Mar95] 可能比使用扩展接口模式更简单。

## 2 分析领域并指定领域特定的组件模型。

假设扩展接口模式是必要的，下一项活动涉及分析领域特定的应用需求。特别是，此活动专注于识别应用特定的实体，例如我们 TMN 示例中的网络元素、特定实体为系统提供的角色以及支持不同角色的功能。结果是一个领域模型，它标识要实现哪些组件以及它们必须提供的功能。

- 对于管理应用程序控制台，每种要控制的实体类型都作为单独的 *托管对象* [ITU92] 实现，这是一种用于表示硬件单元（如路由器、计算机、桥接器或交换机）的抽象。托管对象也可以表示软件元素，如应用程序、端口或连接。管理应用程序使用托管对象来控制和监控网络元素的状态、显示调试信息，或在管理控制台上可视化系统行为。

在制定领域模型后，有必要指定一个组件模型来实现已识别的组件：

- 如果组件仅限于单个应用领域或一小组相关领域，请考虑指定针对正在开发的应用程序或应用程序系列量身定制的领域特定组件模型。

- 相反，如果组件必须应用于广泛的应用程序，甚至跨越多个领域，请考虑使用现有的组件技术，例如 Microsoft COM [Box97]、EJB [MaHa99] 或 CORBA 组件模型 [OMG99a]。

在后一种情况下，可以跳过下一项实现活动，因为这些组件模型定义了其指定的基础架构。

## 3 指定根接口。确定在上述实现活动 2 中识别的每种功能类型是应作为根接口的一部分，还是分离为扩展接口。

牢记这一标准，遍历三个子活动：

### 3.1 指定核心功能。在定义根接口的核心功能时，必须解决几个问题：

- 扩展接口检索。至少，根接口必须包含一个向客户端返回扩展接口引用的方法。此方法返回的信息类型在很大程度上取决于编程语言。例如，Java 客户端期望检索对象引用，而指针是 C++ 的适当选择。

- 唯一命名。扩展接口必须使用整数值或字符串命名。字符串对程序员和简单管理工具来说更易读，但整数值可以更小且处理效率更高。为防止名称冲突，接口标识符可以通过算法生成。例如，Microsoft COM 使用基于网络接口地址、日期和时间的 128 位全局唯一标识符 (GUID)。

- 错误处理。组件开发人员必须确定当客户端请求不支持的扩展接口时，组件应该怎么做。例如，组件可以返回错误值或引发异常。Wrapper Façade 模式 (47) 的实现部分讨论了实现错误处理机制的几种策略并评估了它们的权衡。

### 3.2 指定领域独立的服务。除了定义检索扩展接口的方法外，根接口还可以提供各种领域独立服务的方法。以下是两种可能性：

- 引用计数。在不提供自动垃圾回收的编程语言（如 C 或 C++）中，客户端负责删除不再需要的扩展接口。但是，多个客户端可能共享同一扩展接口。因此，组件可以提供引用计数机制，以防止意外删除用于实现扩展接口的资源。

引用计数使组件能够跟踪访问特定扩展接口的客户端数量。在扩展接口不再被任何客户端引用后，组件实现该接口所使用的资源可以自动释放。Counted Pointer 惯用法 [POSA1] [Cope92] 提供了实现引用计数机制的几种选项。

- 运行时反射。领域独立服务的另一个示例是运行时反射机制。该机制允许组件发布其支持的特定角色、扩展接口和方法的信息。利用这些知识，客户端可以动态构建和发送方法调用 (GS96)。这使脚本语言能够在运行时将组件集成到现有客户端应用程序中。反射机制可以使用反射架构模式 [POSA1] 实例化。

### 3.3 指定领域特定的功能。如果所有实现根接口的组件都提供此功能，则根接口也可以导出领域特定的功能。

- 在我们的管理应用程序控制台中，绘制功能可以移至根接口。

关于在根接口中指定哪些领域特定服务的决定，通常应推迟到实现活动 4 (153) 之后。理想情况下，所有领域特定功能都应位于单独的扩展接口中。如果所有组件最终都实现某个特定扩展接口，则重构当前解决方案 [Opd92] [FBBOR99] 并将该特定扩展接口的方法移至根接口。

- 在我们的 TMN 框架示例中，扩展接口由唯一整数常量标识。我们使用 Java 作为实现语言，因为它提供自动垃圾回收，简化了内存管理。因此，根接口（我们称其为 IRoot）中唯一需要的通用功能是允许客户端检索所需任何接口的方法。

```
// Definition of IRoot:
public interface IRoot {
    IRoot getExtension (int ID) throws UnknownEx;
}
```





IRoot 作为所有扩展接口的通用基础接口。如果组件不支持某个特定接口，它会抛出 UnknownEx 异常。

```java
// Definition of UnknownEx:
public class UnknownEx extends Exception {
    protected int ID;
    public UnknownEx (int ID) { this.ID = ID; }
    public int getID () { return ID; }
}
```

请求的接口的唯一标识符作为参数传递给 UnknownEx 构造函数。这允许客户端确定是哪个接口导致了异常。

持久化机制是根接口中另一个潜在的候选项。然而，处理持久化有许多不同的策略和政策，例如在数据库或平面文件中管理组件状态，这使得难以预料所有可能的用例。因此，组件可以通过实现特定的扩展接口来选择支持它们认为合适的任何持久化机制。

- 4 引入通用扩展接口。通用扩展接口包含必须由多个组件提供且未包含在根接口中的功能角色。应为每个角色定义一个单独的扩展接口。例如，可以定义扩展接口来处理组件的持久化方面，如实现活动 3（150）末尾所讨论。

- 我们的管理应用程序控制台通过托管对象帮助控制和监控远程网络实体。托管对象作为组件实现，向管理应用程序控制台发送信息并从中接收命令。

因此，每个托管对象都实现以下接口，IManagedObject：

```java
// Definition of IManagedObject:
import java.util.*;

public interface IManagedObject extends IRoot {
    public void setValue (String key, Object value);
    public Object getValue (String key) throws
        WrongKeyEx;

    public void setMultipleValues
        (Vector keys, Vector values);
    public Vector getMultipleValues
        (Vector keys) throws WrongKeyEx;

    public long addNotificationListener
        (INotificationSink sink);
    public void removeNotificationListener (long handle);
    public void setFilter (String expr);
}
```

此示例说明在管理控制台上可视化的托管对象。因此，我们引入了两个额外的扩展接口，IDump 和 IRender，它们由在控制台上打印调试信息或自行绘制的所有组件实现。

```java
// Definition of IDump:
public interface IDump extends IRoot {
    public String dump ();
}
```

```java
// File IDraw.java.
public interface IRender extends IRoot {
    public void render ();
}
```

如果某个特定的通用扩展接口必须由所有组件支持，那么重构实现活动 3（150）中指定的根接口并将此功能集成到其中可能是可行的。但是，请注意，重构根接口可能会使其功能臃肿或破坏现有应用程序，从而抵消扩展接口模式的优势。

- 7. 请注意，组件可能提供客户端在本地访问的接口（例如 IManagedObject），而其实现位于远程网络节点上。通过使用代理模式 [POSA1] [GoF95]，分布对客户端是透明的。为清晰起见，我们假设此示例中所有接口都有本地实现。有关如何引入代理以支持分布式环境的信息，请参阅分布式扩展接口变体。

## 5 定义组件特定的扩展接口。导出通用组件功能所需的扩展接口已在实现活动 3（150）和 4（153）中指定。此实现活动定义了特定于特定组件或适用于有限组件范围的其他接口。

对于我们的 TMN 框架，我们指定扩展接口 IPort 和 IConnection。表示特定主机上端口的托管对象实现 IPort：

```java
// Definition of IPort:
public interface IPort extends IRoot {
    public void setHost (String host);
    public String getHost ();
    public void setPort (long port);
    public long getPort ();
}
```

同样，表示两个端口之间连接的对象实现 IConnection：

```java
// Definition of IConnection:
public interface IConnection extends IRoot {
    public void setPort1 (IPort p1);
    public IPort getPort1 ();
    public void setPort2 (IPort p2);
    public IPort getPort2 ();
    public void openConnection () throws CommErrorEx;
    public void closeConnection () throws CommErrorEx;
}
```

## 6 实现组件。组件的实现涉及五个子活动。

### 6.1 指定组件实现策略。此活动确定扩展接口实现应如何链接，遵循以下三种策略：

- 多重继承。在此策略中，组件类继承自其所有扩展接口。

- 嵌套类。在此策略中，扩展接口可以作为组件类中的嵌套类实现。组件类为每个嵌套类实例化一个单例实例（GoF[95]）。每当客户端请求特定扩展接口时，getExtension() 方法实现将返回相应的嵌套类对象。

- 独立接口类。扩展接口可以使用桥接或适配器模式 [GoF95] 来实现与组件本身独立的单独类。当将扩展接口模式应用于重构未实现该模式的现有组件时，此策略特别有用。

Java 和 C++ 的 CORBA IDL 映射中定义的“tie”适配器 [SV98a] 是此组件实现策略的示例。在 CORBA 中，tie 适配器继承自自动生成的 servant 类，重写其所有纯虚方法，并将这些方法委托给另一个 C++ 对象，即所谓的“tied object”。服务器应用程序开发人员定义 tied object。

无论选择哪种组件实现策略，客户端都不受影响，因为它仅通过对扩展接口的引用来访问组件。

### 6.2 实现检索扩展接口的机制。

在实现代表客户端检索扩展接口的通用方法时，确保方法实现符合三个约定：

- 自反性。当客户端查询扩展接口 A 以获取相同的扩展接口 A 时，必须始终收到相同的引用 A。

- 对称性。如果客户端可以从扩展接口 A 检索扩展接口 B，则也必须能够从扩展接口 B 检索扩展接口 A。

- 传递性。如果客户端可以从扩展接口 A 检索扩展接口 B，并从扩展接口 B 检索扩展接口 C，则必须能够直接从扩展接口 A 检索扩展接口 C。

遵循上述约定可确保客户端始终可以从组件的特定扩展接口导航到同一组件的任何其他扩展接口。换句话说，每个扩展接口都可以通过导航与其他每个扩展接口连接。

### 6.3 实现引用计数机制（可选）。

如果根接口要求实现活动 3.2 [151] 中讨论的引用计数机制，请指定组件实现中必须由该机制管理的资源。实现引用计数机制有两种常见选项：

- 如果每个接口实现需要或使用单独的资源，或者每个接口都有单独的实现，则为每个扩展接口引入一个单独的引用计数器。如果某个特定引用计数器降至零，则释放相应扩展接口使用的所有资源。在最后一个引用计数器降至零后，与组件关联的所有资源都可以释放。

- 如果所有接口实现共享相同的资源，则为整个组件引入一个全局引用计数器。在此全局引用计数器达到零后，释放组件的资源。

第一种选项比第二种选项更能有效地优化资源管理，因为在第二种选项中，所有资源必须始终可用。相比之下，在第一种选项中，扩展接口及其所需资源可以按需激活和停用。仅激活客户端实际使用的扩展接口和资源。但是，维护特定于扩展接口的引用计数器的缺点是其在组件中的实现复杂。

- 我们可以在 TMN 框架中应用引用计数来按需激活和停用扩展接口实现。这避免了不必要地占用内存或句柄等资源。例如，当管理应用程序客户端访问引用计数为零的扩展接口时，组件可以透明地激活接口实现及其资源。当没有客户端访问扩展接口时，相应的实现和资源可以选择性地停用和释放。COM [Box97] 组件模型实现了此策略。





## 6.4 选择并发策略

在并发或网络系统中，多个客户端可以同时访问特定的扩展接口。不同扩展接口的实现可能在组件内共享状态和资源。因此，组件实现中的临界区和状态必须串行化，以防止客户端并发访问导致的损坏。

Active Object（369）和 Monitor Object（399）并发模式，以及 Scoped Locking（325）、Strategized Locking（333）和 Thread-Safe Interface（345）同步模式，定义了保护组件内临界区和状态的各种策略和机制。

## 6.5 使用所选组件实现策略实现扩展接口功能

此实现活动在很大程度上是领域或应用特定的，因此没有需要解决的一般性问题。

- 在我们的 TMN 框架示例中，我们使用多重接口继承来实现组件。我们的组件不需要显式引用计数，因为 Java 提供自动垃圾回收。

为简单起见，我们不展示组件并发策略。为唯一标识不同扩展接口，我们定义了一个 InterfaceID 类来枚举所有接口标识符。这些标识符通过以下类型定义为整数：

```
// Definition of InterfaceID:
public class InterfaceID {
  public final static int ID_ROOT = 0;
  public final static int ID_MANOBJ = 1;
  public final static int ID_DUMP = 2;
  public final static int ID_RENDER = 3;
  public final static int ID_PORT = 4;
  public final static int ID_COMM = 5;
}
```

更复杂的实现可以使用接口标识符仓库。在这种情况下，唯一标识符可以由工具自动生成，以防止不同组件提供商定义不同接口时出现名称冲突。我们也可以使用 String 作为标识符类型，而不是 int。这可能会提高组件系统的可读性和可调试性，但代价是更大的内存占用和更慢的查找时间。

管理应用程序控制台中的一种组件类型表示两个端口之间的连接。该组件支持扩展接口 IManagedObject、IRenderer、IConnection 和 IDump。我们使用 Java 接口继承实现所有扩展接口：

```
// Definition of ConnectionComponent:
public class ConnectionComponent implements
IManagedObject, IRenderer, IDump, IConnection {
    // <table> contains all properties.
    private Hashtable table = new Hashtable();

    // <listener> contains event sinks.
    private Hashtable listeners = new Hashtable();
    private long nListeners = 0;

    private IPort port1, port2;
    private String filterExpression;

    // <<Root>> method.
    public IRoot getExtension( int ID)
        throws UnknownEx {
        switch(ID) {
            case InterfaceID.ID_ROOT:
            case InterfaceID.ID_MANAGEDOBJ:
            case InterfaceID.ID_DUMP:
            case InterfaceID.ID_RENDER:
            case InterfaceID.ID_CONNECTION:
                return this;
            default:
                throw new UnknownEx( ID);
        }
    }
}
```

请注意，getExtension() 接口如何使用 switch 语句来确定组件支持哪个接口。如果标识符类型定义为 String 而不是 int，我们将使用不同类型的查找策略，例如线性搜索、动态哈希或完美哈希 [Sch98a]。

```
// Definition of IManagedObject:
public void setValue( String key, Object value) {
    table.put( key, value);
}

public Object getValue (String key)
throws WrongKeyEx {
    WrongKeyEx wKEx = new WrongKeyEx ();
    if (!table.containsKey (key)) {
        wKEx.addKey (key); throw wKEx;
    }
    return table.get (key);
}
// Additional methods from <IManagedObject>.
public void setMultipleValues
(Vector keys, Vector values) { /* ... */ }
public Vector getMultipleValues
(Vector keys) throws WrongKeyEx { /* ... */ }
public long addNotificationListener
(INotificationSink sink) { /* ... */ }
public void removeNotificationListener
(long handle) { /* ... */ }
public void setFilter (String expr) { /* ... */ }
// <IDump> and <IRender> methods.
public String dump () { /* ... */ }
public void render () { /* ... */ }
// <IConnection> methods.
public void setPort1 (IPort p1) { port1 = p1; }
public void setPort2 (IPort p2) { port2 = p2; }
public IPort getPort1 () { return port1; }
public IPort getPort2 () { return port2; }
public void openConnection () throws CommErrorEx { }
public void closeConnection () throws CommErrorEx { }
```

## 7 实现组件工厂

每种组件类型都必须实现一个工厂，客户端可以使用该工厂获取该组件类型的实例。这涉及三个子活动：

### 7.1 定义组件工厂与组件之间的关联

对于每种组件类型，可以定义一个单例 [GoF95] 组件工厂来创建该组件类型的实例。可以应用两种策略来实现此关联：

- 每种组件类型一个组件工厂接口。在此策略中，为每种组件类型定义一个单独的工厂接口，并用于实例化该组件类型。一种组件类型可以提供只包含 create() 方法的组件工厂接口。另一种组件类型可以提供多种不同的创建组件方法。可以使用工厂方法模式 [GoF95] 来实现此策略。然而，这要求客户端处理许多不同的组件工厂接口。

- 所有组件类型共用一个组件工厂接口。在此策略中，只有一个组件工厂接口，所有具体组件工厂都必须实现它。这种设计使客户端能够以统一的方式创建不同组件。例如，当客户端创建新组件时，只需要知道如何调用通用组件工厂接口。可以使用抽象工厂设计模式 [GoF95] 来实现此策略。

### 7.2 决定工厂将导出哪些功能

无论在实现活动 7.1（160）中选择哪种策略，在指定特定组件工厂的接口时，必须解决以下问题：

- 可能有一个或多个不同的方法来创建新组件。这些创建方法类似于面向对象编程语言（如 C++ 或 Java）中的构造函数，因为它们实例化并初始化组件类型。构建新组件实例可能需要不同类型的初始化信息。对于每种替代方案，都会引入一个单独的 create 方法，带有其自己（可能为空）的一组初始化参数。

- 可能提供用于查找现有组件的方法，而不是为每次调用创建它们。如果组件实例已经可用且可以唯一标识，则可以使用管理器模式 [Som97] 实现工厂。在此情况下，其 find() 方法将一组条件作为参数传入，例如与每个组件关联的主键。然后它检索一个或多个符合条件参数的组件。

- 客户端可以指定组件使用策略。例如，一种策略可以为特定组件类型提供单例实现。另一种策略可以确定特定组件是否预期持久维护其状态。

- 组件生命周期管理支持是组件工厂接口的另一个候选项。例如，组件工厂中可以包含释放现有组件的方法。

- 在我们的 TMN 框架中，为每个托管对象提供一个单独的组件工厂，实现为单例。接口 IFactory 是通用的，并由所有具体组件工厂实现支持。它包含客户端用于实例化新组件并将 IRoot 接口返回给调用者的 create() 方法：

```
// Definition of Factory:
public interface Factory {
    IRoot create ();
}
```

每个具体组件工厂都必须实现此工厂接口：

```
// Definition of ConnectionFactory:
public class ConnectionFactory implements Factory {
    // Implement the Singleton pattern.
    private static ConnectionFactory theInstance;

    private ConnectionFactory () { }

    public static ConnectionFactory getInstance () {
        if (theInstance == null)
            theInstance = new ConnectionFactory ();
        return theInstance;
    }

    // Component creation method.
    public IRoot create () {
        return new ConnectionComponent ();
    }
}
```

### 7.3 引入组件工厂查找器

随着组件类型数量的增加，如何查找关联组件工厂的问题随之出现。解决此问题的一种方法是定义一个全局组件工厂查找器。该查找器可以维护组件类型与其组件工厂之间的关联，如实现活动 7.1（160）中所指定。

为获取特定组件类型的组件工厂，客户端必须向组件工厂查找器指明其所需的组件类型。因此，组件类型必须被唯一标识。实现此标识的常见方法是


该机制是为每个组件类型引入一个*主键*类型。该键类型有助于将组件实例与主键类型的实例唯一关联。

例如，每个组件实例可能与一个整数值唯一关联。该整数值可能作为参数传递给组件工厂的特定find()方法，该方法使用主键来获取关联的组件实例。为此，组件工厂可以应用Manager模式[Som97]并将主键值映射到组件实例。为简化客户端编程，同一主键类型可用于标识组件实例和扩展接口，如实现活动3.1[151]所示。例如，在Microsoft COM中，全局唯一标识符（GUIDs）同时标识扩展接口和组件类型。

当客户端从组件工厂查找器请求特定组件工厂时，工厂查找器返回组件工厂的接口。通过使用此接口，客户端可以实例化所需的组件。如果系统中只有一个全局组件工厂查找器，请使用Singleton模式[GoF95]来实现它。

组件工厂查找器可以选择性地提供交易机制[OMG98b]。在这种情况下，客户端不会将具体组件类型传递给组件工厂查找器。相反，它们指定组件工厂查找器可用于检索适当组件工厂的属性。例如，客户端可能会将其感兴趣的某些扩展接口属性指定给组件工厂查找器。然后，组件工厂查找器会定位实现所有请求接口的组件工厂类型。

- 我们TMN系统中的管理应用程序客户端无需了解所有组件工厂。因此，我们引入了一个负责管理带有组件到工厂关联的哈希表的组件工厂查找器。客户端只需知道单个组件工厂查找器的位置即可。为唯一标识组件，我们采用与实现活动6.5[158]中用于接口的相同策略。

```java
// Definition of ComponentID:
public class ComponentID {
    public final static int CID_PORT = 0;
    public final static int CID_CONN = 1;
}
```

组件工厂查找器作为单例实现。它包含两个公开可访问的方法。registerFactory()方法必须由客户端或组件调用，以将组件工厂注册到组件查找器。findFactory()方法用于查找现有的组件工厂。

```java
// Definition of FactoryFinder:
import java.util.*;

public class FactoryFinder {
    // ID/factory associations are stored in a hash table.
    Hashtable table = null;
    // Implement the Singleton pattern.
    private static FactoryFinder theInstance;

    public static FactoryFinder getInstance () {
        if (theInstance == null) {
            theInstance = new FactoryFinder ();
        }
        return theInstance;
    }

    private FactoryFinder () {
        table = new Hashtable ();
    }

    // Component factory is registered with the finder.
    public void registerFactory (int ID, Factory f) {
        table.put (new Integer (ID), f);
    }

    // Finder is asked for a specific component factory.
    public Factory findFactory (int ID)
        throws UnknownEx {
        Factory f = (Factory) table.get
            (new Integer (ID));
        if (f == null) throw new UnknownEx (ID);
        else return f;
    }
}
```

## 8 实现客户端。

客户端使用组件提供的功能。它们也可以充当这些组件的容器。要实现客户端，请应用以下步骤：

- 首先确定它们需要哪些组件功能。例如，确定是否有现有组件涵盖客户端预期提供的部分或全部功能。
- 确定哪些组件应组合在一起，并确定哪些组件可以使用其他组件。
- 确定客户端应用程序中是否有可能在其他应用程序中使用的子系统，并将这些子系统分离为新的组件类型。

在评估这些问题后，使用上述实现活动中概述的分析所识别的组件来集成客户端应用程序。

在我们的示例中，为本地化TMN系统的初始化，我们在客户端中提供一个名为ComponentInstaller的类，它创建所有必要的组件工厂并将其注册到组件工厂查找器：

```java
class ComponentInstaller {
    static public void install () {
        // First, get the global factory finder instance.
        FactoryFinder finder =
            FactoryFinder.getInstance ();
        // Ask the factory finder for the comp. factories
        PortFactory pFactory =
            PortFactory.getInstance ();
        ConnectionFactory cFactory =
            ConnectionFactory.getInstance ();

        // Register both component factories.
        finder.registerFactory
            (ComponentID.CID_PORT, pFactory);
        finder.registerFactory
            (ComponentID.CID_CONN, cFactory);
    }
}
```

- 通常，组件被加载到运行时环境的地址空间中，该环境为其组件提供CPU时间和内存等资源。此运行时环境通常称为容器，因为它使组件免受底层基础设施（如操作系统）细节的影响。在非分布式用例中，客户端可以包含组件，因此充当容器。

客户端应用程序的主类定义了dumpAll()和drawAll()方法。这两个方法都将组件数组作为参数传递。然后它们遍历数组，分别查询每个组件的扩展接口IDump、IDraw和IRenderer，如果查询成功，则调用dump()和render()方法。此示例表明，可以通过使用接口继承而不是实现继承来支持多态性。

```java
// This client instantiates three components: two ports
// and a connection between them.
public class Client {
    private static void dumpAll (IRoot components[])
    throws UnknownEx {
        for (int i = 0; i < components.length; ++i) {
            IDump d = (IDump) components[i].getExtension
            (InterfaceID.ID_DUMP);
            System.out.println (d.dump ());
        }
    }

    private static void drawAll (IRoot components[])
    throws UnknownEx {
        for (int i = 0; i < components.length; ++i) {
            IRenderer r = (IRenderer) components[i].getExtension
            (InterfaceID.ID_RENDER);
            r.render ();
        }
    }
}
```

main()方法是客户端应用程序的入口点。它首先使用上面介绍的初始化组件初始化TMN系统，然后检索表示端口及端口之间连接的所需组件工厂：

```java
public static void main (String args[]) {
    Factory pFactory = null;
    Factory cFactory = null;
    // Register components with the factory finder.
    ComponentInstaller.install ();
    // access factory finder.
    FactoryFinder finder =
    FactoryFinder.getInstance ();

    try {
        // Get factories.
        pFactory = finder.findFactory
                (ComponentID.CID_PORT);
        cFactory = finder.findFactory
                (ComponentID.CID_CONN);
    } catch (UnknownEx ex) {
        System.out.println (ex.getID () + " not found!");
        System.exit (1);
    }

    // Create two ports and a connection.
    IRoot port1Root = pFactory.create ();
    IRoot port2Root = pFactory.create ();
    IRoot connectionRoot = cFactory.create ();
```

请注意，客户端可以对下面的port1Root和port2Root进行类型转换，而不是调用getExtension()方法，因为组件使用接口继承来实现扩展接口。但是，这种设计会使客户端实现和组件实现紧密耦合。例如，如果我们后来重构组件以使用Java内部类而不是多重接口继承，那么所有客户端代码都将失效。

```java
try {
    // Initialize port 1.
    IPort pl = (IPort) port1Root.getExtension
            (InterfaceID.ID_PORT);
    pl.setHost ("Machine A");
    pl.setPort (PORT_NUMBER);
    // ...Initialize port 2 and connection...

    // Build array of components.
    IRoot components[] = { c, pl, p2 };
    // Dump all components.
    dumpAll (components);
    // Draw all components.
    drawAll (components);
} catch (UnknownEx error) {
    System.out.println ("Interface "
            + error.getID () + " not supported!");
} catch (ComponentEx commError) {
    System.out.println ("Connection problem");
}
}





## 示例已解决

在向客户交付基于组件的管理应用程序控制台后不久，TMN 框架开发人员收到了两个变更请求。第一个请求要求 TMN 框架中的每个组件都能从持久数据库加载和存储其状态。第二个请求要求一个具有星型连接拓扑的新组件。这种拓扑表示一组网络元素都连接到一个中心元素，从而形成类似星形的结构。

为了满足这些变更请求，TMN 框架开发人员可以应用扩展接口模式：

- 为了支持从持久数据库加载和存储组件状态，定义了一个名为 IPersistence 的新扩展接口：

```
public interface IPersistence extends IRoot {
    public PersistenceId store ();
    public load (PersistenceId persistenceId);
}
```

随后，对每个现有组件进行增强以实现此接口。具体来说，组件实现者必须将新接口中定义的所有方法添加到组件实现中。为组件添加新扩展接口所需的工作量直接取决于添加到组件中的特定扩展接口。持久化示例只需几个数据库调用即可实现新接口。

- 为了支持星型连接拓扑，我们定义了一个 IConnectionStar 接口：

```
public interface IConnectionStar extends IRoot {
    public void setAllPorts (IPort ports[]);
    public void setPort (long whichPort, IPort port);
    public IPort getPort (long whichPort);
}
```

随后，所有 TMN 框架组件都必须实现 IRenderer、IDump、IConnectionStar、IManagedObject 和 IPersistence 接口。

在实现活动 6.5 (158) 中定义的 InterfaceID 类已扩展，添加了新接口的标识符。

如果客户端需要访问新功能，它可以从组件中检索任何扩展接口，向组件查询新扩展接口并使用新服务：

```
IRoot iRoot = /* ... */; // use any component interface
try {
  PersistenceId storage = /* ... */;
  IPersistence iPersistence =
    iRoot.getExtension(InterfaceID.ID_PERSISTENCE);
  PersistenceId id = iPersistence.load(storage);
} catch (UnknownEx ue) {
  // Provide exception handling code here when
  // <getExtension> fails to return <IPersistence>.
}
```

## 变体

扩展对象 [PLoP3]。在此变体中，不需要组件工厂，因为每个组件负责向客户端返回接口引用。扩展对象非常适合使用单一面向对象编程语言（例如 C++ 或 Java）构建的组件，在这些语言中，组件派生自其所实现的所有接口。可以使用类型安全的向下转型来检索组件接口。在这些特定于语言的实现中，不需要组件工厂，因为组件类直接映射到语言类，而语言类本身负责实例创建。

分布式扩展接口。此变体引入了一种额外的参与者类型，即服务器，用于托管组件的实现。每个服务器都包含工厂以及所有受支持扩展接口的实现。单个服务器可以托管多个组件类型。在分布式系统中，客户端和服务器不共享同一地址空间。服务器的任务是向定位服务注册和注销其组件，以便客户端或工厂查找器可以检索远程组件。

在分布式系统中，接口和实现存在物理分离。可以引入客户端代理，以透明地将客户端连接到远程扩展接口 [POSA1][GoF95]。客户端代理实现与其所代表组件相同的扩展接口。它们还通过将方法调用通过网络转发到远程组件，来保护客户端免受繁琐且容易出错的通信机制的影响。可以定义代理，以便客户端可以利用上述扩展对象变体。为了提高性能，客户端代理可以提供通用扩展接口的共位 [WSV99] 本地实现，以减少网络流量，符合半对象加协议模式 [Mes95]。

在分布式对象计算中间件 [OMG98c] 中，可以通过接口定义语言（IDL）编译器自动实现代理。IDL 编译器解析包含接口定义的文件，并生成执行各种网络编程任务的源代码，例如封送、反封送和错误检查 [GS98]。使用接口定义语言简化了用不同编程语言编写的组件和客户端的连接。为了确保这种程度的分布和位置透明性，底层组件基础架构可以实例化代理人架构模式 [POSA1]。

带访问控制的扩展接口。在此变体中，客户端必须向扩展接口进行身份验证。可以通过此方法限制客户端对扩展接口的访问。例如，管理员可能被授予访问组件所有接口的权限，而另一个客户端则只能调用提供特定功能的接口子集上的方法。

非对称扩展接口。此变体指定一个特定的接口，负责提供对所有其他接口的访问。与对称情况相反，客户端无法从一个扩展接口导航到任何其他扩展接口。相反，他们必须使用特定的扩展接口来导航到任何其他扩展接口。此接口可以由组件本身提供，如扩展对象变体中所定义。

### 已知用途

微软的 COM/COM+ 技术基于扩展接口 [Box97]。每个 COM 类实现都必须提供一个名为 IClassFactory 的工厂接口，该接口定义了实例化类新实例的功能。当 COM 运行时激活组件实现时，它会收到关联工厂接口的指针。使用此接口，客户端可以创建新组件实例。

每个 COM 类实现一个或多个从名为 IUnknown 的公共根接口派生的接口。IUnknown 接口包含方法 QueryInterface(REFIID, void**) ，允许客户端检索组件导出的特定扩展接口。QueryInterface() 的第一个参数是唯一标识符，用于确定返回给客户端的扩展接口。如果组件实现了客户端请求的接口，它会在第二个参数中返回接口指针，否则返回错误。

此活动称为接口协商，因为客户端可以询问组件以确定它们是否支持特定扩展接口。COM/COM+ 实现了分布式扩展接口变体，并允许客户端和组件使用微软支持的任何编程语言进行开发，包括 Visual Basic、C、C++ 和 Java。

### CORBA 3

[Vin98] 引入了 CORBA 组件模型 (CCM) [OMG99a]，其中每个组件可以提供多个接口。客户端首先检索一个特定接口，即组件所谓的“等效”接口。然后，他们使用特定的“提供”方法导航到一个扩展接口，在 CCM 中称为“方面”。每个 CCM 接口都必须实现 get_component() 方法，这与上面描述的 COM QueryInterface() 方法类似。因此，始终可以从方面导航回组件的等效接口。

要获取现有组件的引用或创建新组件，客户端访问一个所谓的“家”接口，该接口与单个组件类型相关联。此接口代表组件工厂接口，由 CORBA 组件和 Enterprise JavaBeans 定义。CCM 中的工厂查找器由 ComponentHomeFinder 实现，而 EJB 则依赖 Java 命名和目录接口 (JNDI) 来实现相同目的。CORBA 组件和以 Java 为中心的子集 Enterprise JavaBeans (EJB) [MaHa99] 使用非对称扩展接口变体。

### OpenDoc

[OHE96] 引入了使用扩展向对象添加功能的概念。根接口提供了检索扩展的功能，以及引用计数功能。OpenDoc 实现了扩展接口的扩展对象变体。





### Consequences

扩展接口模式提供以下 **好处**：

**可扩展性。** 扩展组件的功能只需添加新的扩展接口。现有接口保持不变，因此现有客户端不应受到不利影响。开发人员可以通过使用多个扩展接口而不是将所有方法合并到单个基接口中来防止接口臃肿。

**关注点分离。** 语义相关的功能可以分组到单独的扩展接口中。组件可以通过为每个角色定义单独的扩展接口，为同一或不同的客户端扮演不同角色。

**多态性** 在不要求从公共接口继承的情况下得到支持。如果两个组件实现相同的扩展接口，该特定扩展接口的客户端无需知道哪个组件实际提供功能。同样，多个组件可以实现同一组接口，从而允许它们透明地交换组件实现。

**组件与其客户端的解耦。** 客户端访问扩展接口而不是组件实现。因此，组件实现与其客户端之间没有（紧密）耦合。因此，可以提供扩展接口的新实现而不会破坏现有客户端代码。甚至可以通过使用代理 [POSA1] [GoF95] 将组件的实现与其接口分离。

**支持接口聚合和委托。** 组件可以聚合其他组件并将聚合的接口作为其自身提供。聚合接口将所有客户端请求委托给实现该接口的聚合组件。这使得聚合接口可以承担每个聚合组件的身份并重用其代码。然而，这种设计的前提是聚合接口及其组成的聚合组件通过 `getExtension()` 方法进行协作。

然而，扩展接口模式也可能带来以下 **劣势**：

**增加组件设计和实现工作量。** 开发和部署组件所需的工作量可能并不微不足道。当扩展接口模式没有在特定编程语言中透明集成时，组件编程工作尤其繁琐。例如，使用 Java 或 C++ 实例化该模式相对简单。然而，在 C 中实现它极其复杂，因为缺乏继承或多态等关键语言特性。

增加客户端编程复杂性。扩展接口模式使客户端负责确定哪些接口适合其特定用例。因此，客户端在使用扩展接口之前必须执行多步协议以获取对扩展接口的引用。客户端还必须跟踪各种簿记细节，例如接口或实例标识符和引用计数，这些细节可能会模糊客户端的核心应用程序逻辑。

额外的间接性和运行时开销。客户端永远不会直接访问组件，这可能会略微降低运行时效率。同样，已初始化组件的运行时引用计数在多线程或分布式环境中复杂且可能效率低下。然而，在某些情况下，这种额外的间接性可以忽略不计，尤其是在跨高延迟网络访问组件时。

### See Also

组件和客户端可能不在同一地址空间中，可能使用不同的编程语言编写，或以二进制形式部署，但仍然可能需要将它们互连。代理模式 [POSA1] [GoF95] 可以在此上下文中应用，以解耦组件的接口与其实现。为了获得更复杂和灵活的解决方案，可以应用代理模式 [POSA1]。在此模式中，组件充当服务器，代理除了其他职责外，还提供全局可用的工厂查找器服务。

扩展接口模式的扩展对象变体在 [PLoPD3] 中介绍。当底层编程语言的对象模型可用于实现非分布式组件扩展机制时，此变体适用。在这种情况下，

- 组件和组件工厂直接映射到编程语言类
- 组件接口映射到编程语言接口
- 组件接口的检索是使用类型安全的向下转型实现的

### Credits

我们很高兴与 Erich Gamma 合作编写此模式描述。Erich 在 [PLoPD3] 中发表了扩展对象变体，并为记录此处描述的更通用的扩展接口模式提供了灵感。我们还要感谢 Don Box，即“COM 专家” [Box97]，感谢他提供了许多关于 Microsoft COM 范式的见解，并识别了网络和分布式对象计算的受托利益，当时他是 Doug Schmidt 在加州大学欧文分校研究生院时的办公室室友。

# 3 事件处理模式

> "从所见推断未见，追溯事物的含义，通过模式判断整体……这组天赋几乎可以说构成了经验。"
> Henry James, Jr. (1843-1916) — 英文作家

本章介绍了四种模式，描述如何在网络系统中发起、接收、解复用、分发和处理事件：Reactor、Proactor、异步完成令牌和 Acceptor-Connector。

事件驱动架构在网络软件应用中变得普遍。本章中的四种模式有助于简化灵活高效的事件驱动应用程序的开发。第一种模式可用于开发同步服务提供者：

- Reactor 架构模式（179）允许事件驱动应用程序解复用和分发从一个或多个客户端传送到应用程序的服务请求。Reactor 模式引入的结构“反转”了应用程序内的控制流，这被称为好莱坞原则——“不要打电话给我们，我们会打电话给你” [Vlis98a]。

指定的组件（称为 reactor，而非应用程序）负责同步等待指示事件，将它们解复用到负责处理这些事件的相关事件处理程序，然后在事件处理程序上分发适当的钩子方法。特别是，reactor 分发对特定事件发生做出反应的事件处理程序。因此，应用程序开发人员只需负责实现具体事件处理程序，并可以复用 reactor 的解复用和分发机制。

虽然 Reactor 模式编程和使用相对简单，但它有几个限制其适用性的约束。特别是，它不擅长支持大量同时客户端和/或长时间客户端请求，因为它在事件解复用层序列化所有事件处理程序处理。本章中的第二种模式可以帮助缓解这些限制，适用于在支持高效异步 I/O 的平台上运行的事件驱动应用程序：

- Proactor 架构模式（215）允许事件驱动应用程序高效地解复用和分发由异步操作完成触发的服务请求。它提供并发的性能优势，而无需承担其一些劣势。

在 Proactor 模式中，应用程序组件（由客户端和完成处理程序表示）是主动实体。与 Reactor 模式（179）不同，Reactor 模式被动等待指示事件到达然后做出反应，而 Proactor 模式中的客户端和完成处理程序在


Proactor 模式通过在异步操作处理器上主动发起一个或多个异步操作请求，来启动应用程序中的控制流和数据流。

当这些异步操作完成时，异步操作处理器和指定的 proactor 组件协作，将生成的完成事件多路分解到其关联的完成处理程序，并分发这些处理程序的钩子方法。在处理完一个完成事件后，完成处理程序可以主动发起新的异步操作请求。

本章中剩余的两个设计模式可以与前两个架构模式配合使用，以覆盖更广泛的事件驱动应用问题。

下一个模式特别适用于优化 Proactor (215) 实现的多路分解任务，因为它解决了异步应用设计的一个重要方面：

- 异步完成令牌（Asynchronous Completion Token）设计模式 (261) 允许应用程序高效地多路分解和处理其对服务调用的异步操作的响应。

本章的最后一个模式通常与 Reactor (179) 模式配合用于网络应用：

- Acceptor-Connector 设计模式 (285) 将网络系统中协作对等服务的连接和初始化与它们连接并初始化后执行的处理解耦。Acceptor-Connector 允许应用程序以与其提供的服务大体独立的方式配置其连接拓扑。该模式可以分层在 Reactor 之上，以处理与建立服务间连接相关的事件。

本章介绍的所有四个模式通常与第 5 章（并发模式）中介绍的模式配合使用。文献中其他处理事件的模式包括事件通知（Event Notification）[Rie96]、观察者（Observer）[GoF95]和发布-订阅（Publisher-Subscriber）[POSA1]。

## 本页故意留空

## Reactor

Reactor 架构模式允许事件驱动的应用程序多路分解和分发从一个或多个客户端传送到应用程序的服务请求。

**别名** Dispatcher, Notifier

**示例** 考虑一个用于分布式日志服务的事件驱动服务器。远程客户端应用程序使用此日志服务来记录其在分布式系统中的状态信息。此状态信息通常包括错误通知、调试跟踪和性能诊断。日志记录被发送到中央日志服务器，该服务器可以将记录写入各种输出设备，例如控制台、打印机、文件或网络管理数据库。

![](img/684ff3675353cc8b1d0fe86cb788627a_211_0.png)

客户端使用面向连接的协议（例如 TCP [Ste98]）与日志服务器通信。因此，客户端和日志服务绑定到由完全关联指定的传输端点，该关联由唯一标识客户端和日志服务的 IP 地址和 TCP 端口号组成。

日志服务可以同时被多个客户端访问，每个客户端都与日志服务器保持自己的连接。新客户端连接请求通过 CONNECT 事件指示给服务器。在日志服务中处理日志记录的请求通过 READ 事件指示，该事件指示日志服务从其一个客户端连接读取新输入。客户端发出的日志记录和连接请求可以同时到达日志服务器。

实现日志服务器的一种方法是使用某种多线程模型。例如，服务器可以使用“每连接一个线程”模型，为每个连接分配专用控制线程，并在日志记录从客户端到达时进行处理。然而，使用多线程可能会带来以下弊端：

- 由于 CPU 之间的上下文切换、同步和数据移动，多线程可能效率低下且不可扩展。
- 多线程可能要求在服务器代码中使用复杂的并发控制方案。
- 多线程并非在所有操作系统上都可用，而且并非所有操作系统都提供可移植的多线程语义。
- 并发服务器可以通过将其多线程策略与可用资源（例如 CPU 数量）而非其同时服务的客户端数量相匹配来进行更好的优化。

这些缺点可能使多线程成为开发日志服务器的一种低效且过于复杂的解决方案。然而，为了确保所有连接客户端获得足够的服务质量，日志服务器必须高效且公平地处理请求。特别是，它不应只服务一个客户端而导致其他客户端饥饿。

### 上下文

一个同时接收多个服务请求，但以同步和串行方式处理它们的事件驱动应用程序。

### 问题

分布式系统中的事件驱动应用程序（尤其是服务器）必须准备好同时处理多个服务请求，即使这些请求最终在应用程序内串行处理。每个请求的到达都由特定的指示事件标识，例如我们日志示例中的 CONNECT 和 READ 事件。因此，在串行执行特定服务之前，事件驱动应用程序必须将同时到达的指示事件多路分解并分发到相应的服务实现。

有效解决此问题需要解决四种力：

- 为了提高可扩展性和降低延迟，应用程序不应阻塞在任何单个指示事件源上并排除其他事件源，因为阻塞在一个事件源上会降低服务器对客户端的响应能力。
- 为了最大化吞吐量，应避免 CPU 之间任何不必要的上下文切换、同步和数据移动，如示例部分所述。
- 将新的或改进的服务与现有的指示事件多路分解和分发机制集成应需要最小的努力。
- 应用程序代码应在很大程度上免受多线程和同步机制复杂性的影响。

### 解决方案

同步等待一个或多个事件源（例如已连接的套接字句柄）上指示事件的到达。集成将事件多路分解并分发到处理它们的服务的机制。将这些事件多路分解和分发机制与服务内指示事件的应用程序特定处理解耦。

详细来说：对于应用程序提供的每个服务，引入一个单独的事件处理程序来处理来自特定事件源的某些类型的事件。事件处理程序向 reactor 注册，reactor 使用同步事件多路分解器等待一个或多个事件源上发生指示事件。当指示事件发生时，同步事件多路分解器通知 reactor，reactor 随后同步分发与事件关联的事件处理程序，以便它可以执行请求的服务。

### 结构

Reactor 模式中有五个关键参与者：

句柄由操作系统提供，用于标识可以生成并排队指示事件的事件源，例如网络连接或打开的文件。指示事件可以来自外部源（例如从客户端发送到服务的 CONNECT 事件或 READ 事件）或内部源（例如超时）。当事件源上发生指示事件时，该事件会排队在其关联的句柄上，并且句柄被标记为‘就绪’。此时，可以在句柄上执行诸如 `accept()` 或 `read()` 之类的操作，而不会阻塞调用线程。

- 套接字句柄在日志服务器中用于标识接收 CONNECT 和 READ 指示事件的传输端点。被动模式传输端点及其关联的套接字句柄监听 CONNECT 指示事件。然后，日志服务器为每个已连接的客户端维护一个单独的连接，因此也有一个单独的套接字句柄。

同步事件多路分解器是一个函数，用于等待一组句柄（即句柄集）上发生一个或多个指示事件。此调用会阻塞，直到其句柄集上的指示事件通知同步事件多路分解器，集中的一个或多个句柄已变为‘就绪’，这意味着可以在它们上启动操作而不会阻塞。

- select() 是许多操作系统（包括 UNIX 和 Win32 平台）支持的用于 I/O 事件的常见同步事件多路分解函数 [Ste98]。select() 调用指示其句柄集中哪些句柄有待处理的指示事件。可以在这些句柄上同步调用操作，而不会阻塞调用线程。

| 类 | 协作者 |
| :--- | :--- |
| 句柄和句柄集 | |
| 职责 | |
| • 句柄标识操作系统上的指示事件源 | |
| • 句柄可以排队指示事件 | |
| • 句柄集是句柄的集合 | |

| 类 | 协作者 |
| :--- | :--- |
| 同步事件多路分解器 | • 句柄 • 句柄集 |
| 职责 | |
| • 可以阻塞等待句柄集上的指示事件 | |
| • 指示可以在句柄上启动操作而不会阻塞 | |

事件处理程序指定一个由一个或多个钩子方法 [Pree95] [GoF95] 组成的接口。这些方法表示可用于处理发生在与事件处理程序关联的句柄(s)上的应用程序特定指示事件的操作集。

具体事件处理程序特化事件处理程序并实现应用程序提供的特定服务。每个具体事件


处理程序与句柄相关联，句柄在应用程序中标识此服务。特别是，具体事件处理程序实现负责处理通过其关联的处理程序接收到的指示事件的钩子方法。服务的任何结果都可以通过向句柄写入输出返回给其调用者。

日志服务器包含两种具体事件处理程序：日志接受器和日志处理程序。日志接受器使用 Acceptor-Connector 模式 (285) 创建并连接日志处理程序。每个日志处理程序负责接收和处理来自其连接客户端的日志记录。

| 类 | 协作者 |
| :--- | :--- |
| 事件处理程序 | 句柄 |
| 职责 | 定义处理发生在句柄上的指示事件的接口 |

| 类 | 协作者 |
| :--- | :--- |
| 具体事件处理程序 | 句柄 |
| 职责 | 以应用程序特定的方式处理发生在句柄上的指示事件。定义应用程序服务 |

反应器定义一个接口，允许应用程序注册或移除事件处理程序及其关联的句柄，并运行应用程序的事件循环。反应器使用其同步事件分离器等待其句柄集上发生指示事件。当这种情况发生时，反应器首先将每个指示事件从其发生所在的句柄分离到其关联的事件处理程序，然后在处理程序上分发适当的钩子方法来处理该事件。

| 类 | 协作者 |
| :--- | :--- |
| 反应器 | 句柄集<br>事件处理程序<br>同步事件分离器 |
| 职责 | 注册和移除事件处理程序及其关联的句柄。<br>管理句柄集。<br>运行应用程序的事件循环。 |

请注意，Reactor 模式引入的结构“反转”了应用程序内的控制流。等待指示事件、将这些事件分离到其具体事件处理程序，并在具体事件处理程序上分发适当的钩子方法，这是反应器的责任，而非应用程序的责任。特别是，反应器不会被具体事件处理程序调用，而是由反应器分发具体事件处理程序，这些处理程序 *响应* 特定事件的发生。这种控制反转称为 *好莱坞原则* [Vli98a]。

因此，应用程序开发人员只需负责实现具体事件处理程序并将其注册到反应器：应用程序可以简单地重用反应器的分离和分发机制。

Reactor 模式中参与者的结构在以下类图中说明：

![](img/684ff3675353cc8b1d0fe86cb788627a_216_0.png)

## Dynamics

Reactor 模式中的协作说明控制流如何在反应器和事件处理程序组件之间振荡：

- 应用程序向反应器注册一个具体事件处理程序。此时，应用程序还会指示事件处理程序希望反应器在相关句柄上发生此类事件时通知它的指示事件类型。
- 反应器指示每个事件处理程序提供其内部句柄，在我们的示例中通过调用其 `get_handle()` 方法。此句柄向同步事件分离器和操作系统标识指示事件的来源。

在所有事件处理程序注册完毕后，应用程序启动反应器的事件循环，我们称其为 handle_events()。此时，反应器将每个已注册事件处理程序的句柄组合成一个句柄集。然后它调用同步事件分离器，等待句柄集上发生指示事件。

当一个或多个对应于事件源的句柄变为“就绪”时，同步事件分离器函数会返回给反应器，例如当套接字变为“可读”时。

然后，反应器使用就绪句柄作为“键”来定位适当的事件处理程序，并分发相应的钩子方法。发生的指示事件类型可以作为参数传递给钩子方法。该方法可以使用此类型信息执行任何额外的应用程序特定的分离和分发操作。

在事件处理程序中分发适当的钩子方法后，它会处理被调用的服务。该服务可以将其处理结果（如果有）写入与事件处理程序关联的句柄，以便将其返回给最初请求该服务的客户端。

![](img/684ff3675353cc8b1d0fe86cb788627a_217_0.png)

## Implementation

Reactor 模式中的参与者分解为两层：

- 分离/分发基础设施层组件。此层执行通用的、与应用程序无关的策略，用于将事件分离到事件处理程序，然后分发关联的事件处理程序钩子方法。
- 应用层组件。此层定义具体事件处理程序，在其钩子方法中执行应用程序特定的处理。

本节中的实现活动从通用的分离/分发基础设施组件开始，然后涵盖应用程序组件。我们专注于一种反应器实现，该实现旨在单个控制线程中分离句柄集并分发事件处理程序上的钩子方法。Variants 部分描述了开发并发反应器实现相关的活动。

- 1. 定义事件处理程序接口。事件处理程序指定由一个或多个钩子方法 [Pree95] 组成的接口。这些钩子方法表示可用于处理由反应器接收和分发的指示事件的一组服务。如实现活动 5 [196] 中所述，具体事件处理程序由应用程序开发人员创建，以响应特定的指示事件执行特定服务。定义事件处理程序接口包含两个子活动：
- 1.1. 确定分发目标的类型。两种类型的事件处理程序可以与句柄关联，以充当反应器分发策略的目标：
  - 事件处理程序对象。在面向对象的应用程序中，将事件处理程序与句柄关联的常见方式是创建一个事件处理程序对象。例如，结构部分中所示的 Reactor 模式实现分发具体事件处理程序对象。使用对象作为分发目标，可以方便地对事件处理程序进行子类化以重用和扩展现有组件。同样，对象使将服务的状态和方法集成到单个组件中变得容易。
  - 事件处理程序函数。将事件处理程序与句柄关联的另一种策略是向反应器注册函数指针，而不是对象。使用函数指针作为分发目标，可以方便地注册回调，而无需定义从事件处理程序基类继承的新子类。

Adapter 模式 [GoF95] 可用于同时支持对象和函数指针。例如，可以定义一个适配器，使用持有事件处理程序函数指针的事件处理程序对象。当钩子方法在事件处理程序适配器对象上被调用时，它可以自动将调用转发给封装该功能的事件处理程序函数。

### 1.2 确定事件处理分发接口策略。

我们接下来必须定义事件处理程序用于处理事件所支持的接口类型。假设我们使用事件处理程序对象而不是函数指针，则有两种一般策略：

- 单方法分发接口策略。结构部分中的类图说明了 Event_Handler 基类接口的一个实现，该接口包含一个事件处理方法，反应器使用该方法分发事件。在这种情况下，已发生的事件类型作为参数传递给该方法。

我们指定一个 C++ 抽象基类，说明单方法接口。我们首先定义一个有用的类型定义和枚举字面量，这些可以被单方法和多方法分发接口策略使用：

```
typedef unsigned int Event_Type;
enum {
    // Types of indication events.
    READ_EVENT = 01, // ACCEPT_EVENT aliases READ_EVENT
    ACCEPT_EVENT = 01, // due to <select> semantics.
    WRITE_EVENT = 02, TIMEOUT_EVENT = 04,
    SIGNAL_EVENT = 010, CLOSE_EVENT = 020
    // These values are powers of two so
    // their bits can be "or'd" together efficiently.
};
```

接下来，我们实现 Event_Handler 类：

```
class Event_Handler { // Single-method interface.
public:
    // Hook method dispatched by <Reactor> to handle
    // events of a particular type.
    virtual void Handle_event (HANDLE handle,
                               Event_Type et) = 0;
```



```
// Hook method that returns the I/O <HANDLE>.
virtual HANDLE get_handle () const = 0;
protected:
// Virtual destructor is protected to ensure
// dynamic allocation.
virtual ~Event_Handler ();
};
```

单方法分发接口策略使得在不更改类接口的情况下支持新类型的指示事件成为可能。然而，该策略鼓励在具体事件处理程序的 handle_event () 方法实现中使用 C++ switch 和 if 语句来处理特定事件，这会降低其可扩展性。

- 多方法分发接口策略。定义 Event_Handler 分发接口的另一种策略是为每种类型的事件创建单独的钩子方法，例如输入事件、输出事件或超时事件。与单方法分发接口相比，该策略可能更具可扩展性，因为分多路复用是由 reactor 实现执行的，而不是由具体事件处理程序的 handle_event () 方法实现执行的。

- 以下 C++ 抽象基类说明了多方法接口：

```
class Event_Handler {
public:
// Hook methods dispatched by a <Reactor> to handle
// particular types of events.
virtual void handle_input (HANDLE handle) = 0;
virtual void handle_output (HANDLE handle) = 0;
virtual void handle_timeout (const Time_Value &) = 0;
virtual void handle_close (Event_Type et = ...);
// Hook method that returns the I/O <HANDLE>.
virtual HANDLE get_handle () const = 0;
};
```

多方法分发接口策略使得可以有选择地重写基类中的方法，从而避免在钩子方法实现中通过 switch 或 if 语句进行额外的分多路复用。然而，该策略要求模式实现者预先预料事件处理程序方法。上面 Event_Handler 分发接口中的各种 handle_* () 方法是专为 `select()` 函数支持的 I/O 和超时指示事件量身定制的。该函数不包含所有类型的指示事件，例如可以通过 Win32 `WaitForMultipleObjects()` 函数 [SchS95] 处理的同步事件。

单方法和多方法分发接口策略都是钩子方法 [Free95] 和模板方法 [GoF95] 模式的实现。其意图是提供定义明确的钩子，这些钩子可以由应用程序特化，并由较低级别的分发代码回调。这允许应用程序员使用继承和多态性定义具体事件处理程序。

- 2 定义 reactor 接口。reactor 接口由应用程序用于注册或移除事件处理程序及其关联的句柄，以及调用应用程序的事件循环。reactor 接口通常通过单例 [GoF95] 访问，因为每个应用程序进程通常一个 reactor 就足够了。

为了保护应用程序免受复杂且不可移植的操作系统平台分多路复用和分发机制的影响，Reactor 模式可以使用桥接模式 [GoF95]。reactor 接口对应于桥接模式中的抽象参与者，而特定于平台的 reactor 实例在内部通过指针访问，符合桥接模式中的实现层次结构。

我们日志服务器中的 reactor 接口定义了用于注册和移除事件处理程序以及响应式运行应用程序事件循环的抽象：

```
class Reactor {
public:
  // Methods that register and remove <Event_Handler>s
  // of particular <Event_Type>s on a <HANDLE>.
  virtual void register_handler
    (Event_Handler *eh, Event_Type et) = 0;

  virtual void register_handler
    (Event_Handler *eh, Event_Type et) = 0;

  virtual void remove_handler
    (Event_Handler *eh, Event_Type et) = 0;

  virtual void remove_handler
    (HANDLE h, Event_Type et) = 0;

  // Entry point into the reactive event loop. The
  // <timeout> can bound time waiting for events.
  void handle_events (Time_Value *timeout = 0);

  // Define a singleton access point.
  static Reactor *instance ();
private:
  // Use the Bridge pattern to hold a pointer to
  // the <the_Reactor_Implementation>.
  Reactor_Implementation *reactor_impl_;
};
```

典型的 reactor 接口还定义了一对重载方法，我们称之为 register_handler ()，允许应用程序在运行时将处理程序和事件处理程序注册到实现活动 3.3 (193) 中描述的 reactor 内部分多路复用表。通常，注册事件处理程序的方法可以使用以下一种或两种签名来定义：

- 两个参数。在此设计中，一个参数标识事件处理程序，另一个参数指示事件处理程序已注册以处理的指示事件类型。该方法的实现使用“双重分发” [GoF95]，通过回调到事件处理程序方法 get_handle () 来获取句柄。此设计的优点是“不正确”的句柄不会意外地与事件处理程序关联。

以下代码片段说明了如何在 reactor_handler () 实现中使用双重分发：

```
void Select_Reactor_Implementation::register_handler
    (Event_Handler *event_handler,
     Event_Type event_type)
{
    // Double-dispatch to obtain the <HANDLE>.
    HANDLE handle = event_handler->get_handle ();
    // ...
}
```

- 三个参数。在此设计中，第三个参数用于显式传递句柄。虽然此设计可能比两个参数的签名更容易出错，但它允许应用程序将同一事件处理程序注册到多个句柄，这可能有助于节省内存。

两种类型的注册方法都将其参数存储到句柄指示的相应分多路复用表中。

reactor 接口还定义了另外两个重载方法，我们称之为 remove_handler ()，可用于从 reactor 中移除事件处理程序。例如，应用程序可能不再希望处理特定句柄上的一个或多个类型的指示事件。这些方法从 reactor 的内部分多路复用表中移除事件处理程序，使其不再注册任何类型的指示事件。移除事件处理程序的方法的签名可以以与事件处理程序注册方法相同的方式传递句柄或事件处理程序。

reactor 接口还定义了其主入口方法，我们称之为 handle_events()，应用程序可以使用该方法运行其响应式事件循环。该方法调用同步事件分多路复用器，以等待其句柄集上发生指示事件。应用程序可以使用 timeout 参数来限制等待指示事件所花费的时间，以便如果事件永远不会到达，应用程序不会无限期阻塞。

当句柄集上发生一个或多个指示事件时，同步事件分多路复用器函数返回。此时，handle_events() 方法通过分多路复用到当前就绪的每个句柄关联的事件处理程序来“响应”。然后它分发处理程序的钩子方法来处理事件。

- 3 实现 reactor 接口。四个子活动有助于实现实现活动 2 (189) 中定义的 reactor 接口：

- 3.1 开发 reactor 实现层次结构。实现活动 2 (189) 中说明的 reactor 接口抽象将其所有分多路复用和分发处理委托给 reactor 实现，后者在桥接模式 [GoF95] 中扮演实现层次结构的角色。此设计使得可以透明地实现和配置多种类型的 reactor。例如，可以使用不同类型的同步事件分多路复用器（如 select() [Ste98]、poll() [Rago93] 或 WaitForMultipleObjects() [Sol98]）创建具体的 reactor 实现，每个都提供实现活动 3.2 (192) 中描述的功能和限制。

在我们的示例中，reactor 实现层次结构的基类由类 Reactor_Implementation 定义。我们在此处省略其声明，因为该类的接口基本上与实现活动 2 (189) 中的 Reactor 接口相同。主要区别在于其方法是纯虚函数，因为它构成了具体 reactor 实现层次结构的基础。





## 3.2 选择同步事件分离机制。

反应器实现会调用同步事件分离器，以等待反应器句柄集上出现一个或多个指示事件。当集合中的任何句柄处于“就绪”状态时，此调用将返回，这意味着可以在句柄上调用操作而不会阻塞应用程序进程。同步事件分离器以及句柄和句柄集通常是现有的操作系统机制，因此无需由反应器实现者开发。

- 对于我们的日志服务器，我们选择 select() 函数，它是一种同步事件分离器，允许事件驱动的反应式应用程序等待应用程序指定的时间量，以便在多个 I/O 句柄上发生各种类型的 I/O 事件：

```
int select (uint max_handle_plus_1,
    fd_set *read_fds, fd_set *write_fds,
    fd_set *except_fds, timeval *timeout);
```

select() 函数会检查分别在 read_fds、write_fds 和 except_fds 中传递地址的三个“文件描述符集”（fd_set）参数，以查看其中的句柄是否分别处于“可读”、“可写”或具有“异常条件”状态。总的来说，这三个文件描述符集参数中的句柄值共同构成了 Reactor 模式中参与的句柄集。

select() 函数可以在单次调用中向其调用者返回多个“就绪”句柄。但是，它不能由多个控制线程在同一句柄集上并发调用，因为当同一句柄子集上有 I/O 事件挂起时，操作系统会错误地通知多个调用 select() 的线程 [Ste98]。此外，当与大量句柄集合一起使用时，select() 的扩展性不佳 [BaMo98]。

某些操作系统上可用的另外两个同步事件分离器是 poll() 和 WaitForMultipleObjects() 函数。这两个函数与 select() 存在类似的扩展性问题。它们的可移植性也较差，因为它们分别仅可用于与 Win32 和 System V Release 4 UNIX 兼容的平台。Variants 部分描述了 WaitForMultipleObjects() 的一个独特功能，该功能允许由多个控制线程在同一句柄集上并发调用它。

### 3.3 实现分离表。

除了调用同步事件分离器以等待其句柄集上出现指示事件之外，反应器实现还维护一个分离表。此表是一个管理器 (Som97)，包含一组 <句柄, 事件处理器, 指示事件类型> 元组。每个句柄都作为一个“键”，反应器实现使用它将句柄与其分离表中的事件处理器关联起来。此表还存储每个事件处理器在其句柄上注册的指示事件类型，例如 CONNECT 和 READ。

分离表可以使用各种搜索策略实现，例如直接索引、线性搜索或动态哈希。如果句柄表示为连续整数范围（如 UNIX 平台上的情况），则直接索引最高效，因为分离表元组条目可以在常数 O(1) 时间内定位。

在 Win32 等句柄为非连续指针的平台上，直接索引不可行。因此，必须使用某种线性搜索或哈希来实现分离表。

- UNIX 中的 I/O 句柄是连续整数值，这使得我们的分离表可以实现为结构体的固定大小数组。在这种设计中，句柄值本身直接对分离表数组进行索引，以在常数时间内定位事件处理器或事件注册类型。以下类说明了这种将 HANDLES 映射到 Event_Handlers 和 Event_Types 的实现：

```cpp
class Demux_Table {
public:
  // Convert <Tuple> array to <fd_set>s.
  void convert_to_fd_sets (fd_set &read_fds,
                           fd_set &write_fds,
                           fd_set &except_fds);

struct Tuple {
  // Pointer to <Event_Handler> that processes
  // the indication events arriving on the handle.
  Event_Handler *event_handler_;

  // Bit-mask that tracks which types of indication
  // events <Event_Handler> is registered for.
  Event_Type event_type_;
};
```

```
// Table of <Tuple>s indexed by Handle values. The
// macro FD_SETSIZE is typically defined in the
// <sys/socket.h> system header file.
Tuple table_[FD_SETSIZE];
```

在此简单实现中，Demux_Table 的 table_ 由 UNIX I/O 句柄值索引，这些值是从 0 到 FD_SETSIZE-1 的无符号整数。当然，更可移植的解决方案应使用包装门面 (47) 封装 UNIX 特定的实现细节。

## 3.4 定义具体反应器实现。如实现活动 2 (189) 所示，反应器接口持有指向具体反应器实现的指针，并将所有方法调用转发给它。

我们的具体反应器实现使用 select() 作为其同步事件分离器，并使用 Demux_Table 类作为其分离表。它继承自 Reactor_Implementation 类并覆盖其纯虚方法：

```
class Select_Reactor_Implementation :
    public Reactor_Implementation {
public:
```

handle_events() 方法定义了进入我们 Select_Reactor_Implementation 的反应式事件循环的入口点：

```
void Select_Reactor_Implementation::handle_events
    (Time_Value *timeout = 0) {
```

此方法首先将 Demux_Table 元组转换为可传递给 select() 的 fd_set 句柄集：

```
fd_set read_fds, write_fds, except_fds;

demux_table.convert_to_fd_sets
    (read_fds, write_fds, except_fds);
```

接下来，调用 select() 以等待最多 timeout 时间量，直到句柄集上出现指示事件：

```
HANDLE max_handle = // Max value in <fd_set>s.
    int result = select
        (max_handle + 1,
        &read_fds, &write_fds, &except_fds,
        timeout);

    if (result == 0)
        throw /* handle error or timeout cases */;
```

最后，我们遍历句柄集，并向因指示事件发生而变为“就绪”的句柄对应的事件处理器分发钩子方法：

```
for (HANDLE h = 0; h <= max_handle; ++h) {
    // This check covers READ + ACCEPT_EVENTs
    // because they have the same enum value.
    if (FD_ISSET (read_fds, h))
        demux_table.table_[h].event_handler()->
            handle_event (h, READ_EVENT);
    // ... perform the same dispatching logic for
    // WRITE_EVENTs and EXCEPT_EVENTs ...
}
```

为求简洁，我们省略了反应器中其他方法的实现，例如用于注册和注销事件处理器的方法。

我们反应器类的私有部分维护事件处理器分离表：

```
private:
    // Demultiplexing table that maps <HANDLE>s to
    // <Event_Handler>s and <Event_Type>s.
    Demux_Table demux_table_;
};
```

请注意，此实现仅适用于将 I/O 句柄实现为连续无符号整数的操作系统平台，例如 UNIX。因此，在句柄为非连续指针的平台（例如 Win32）上实现此模式，需要一个额外的数据结构来跟踪哪些句柄正在使用中。

- 4 确定应用程序所需的反应器数量。许多模式可以使用 Reactor 模式的单个实例来构建。在这种情况下，反应器可以使用 Singleton 模式 [GoF95] 实现，如实现活动 2 (189) 所示。此模式对于在应用程序内的单个反应器实例中集中事件分离和分发很有用。

但是，某些操作系统限制了在单个控制线程中可以等待的句柄数量。例如，Win32 允许 WaitForMultipleObjects() 在单个线程中最多等待 64 个句柄。在这种情况下，为了开发可扩展的应用程序，可能需要创建多个线程，每个线程运行其自己的 Reactor 模式实例。




为多个线程中的每个线程分配一个单独的反应器，对于某些类型的实时应用也很有用 [SMFG00]。例如，不同的反应器可以与运行在不同优先级的线程相关联。这种设计为处理不同类型同步操作的指示事件提供了不同的服务质量级别。

请注意，事件处理程序仅在 Reactor 模式的一个实例内串行化。因此，多个线程中的多个事件处理程序可以并行运行。如果不同线程中的事件处理程序并发访问共享状态，此配置可能需要使用额外的同步机制。Variants 部分描述了向反应器和事件处理程序实现添加并发控制的技术。

- 5 实现具体事件处理程序。具体事件处理程序派生自实现活动 1 (186) 中描述的事件处理程序接口，以定义应用程序特定功能。实现具体事件处理程序时必须处理三个子活动。

  - 5.1 确定在具体事件处理程序中维护状态的策略。事件处理程序可能需要维护与特定请求关联的状态信息。在我们的示例中，当操作系统通知日志服务器仅从套接字读取了日志记录的一部分（由于发生了传输级流量控制）时，就可能出现这种情况。因此，具体事件处理程序可能需要缓冲日志记录片段，并返回到反应器的事件循环以等待通知，表明记录的其余部分已到达。因此，具体事件处理程序必须跟踪已读取的字节数，以便能够正确追加后续数据。

  - 5.2 实现策略，为每个具体事件处理程序配置句柄。具体事件处理程序对句柄执行操作。配置句柄与事件处理程序的两种常规策略是：

    - 硬编码：此策略将句柄或句柄的包装门面 (47) 硬编码到具体事件处理程序中。此策略实现简单，但如果必须为不同用例将不同类型的句柄或 IPC 机制配置到事件处理程序中，则其可重用性较低。

    - 泛型：更通用的策略是通过参数化类型在模板化事件处理程序类中实例化包装门面 (47)。此策略创建更灵活、可重用的事件处理程序，尽管如果始终只使用单一类型的句柄或 IPC 机制，则可能过于通用。

示例已解决部分说明了 SOCK_Acceptor 和 SOCK_Stream 类，这两个类被硬编码到日志服务器组件中。这两个类是在 Wrapper Facade 模式 (47) 的实现部分中定义的包装门面。它们在可移植且类型安全的面向对象接口中封装了套接字句柄的流式套接字语义。在 Internet 域中，流式套接字使用 TCP 实现。

Acceptor-Connector 模式 (285) 的实现部分中显示的 Acceptor、Connector 和 Service_Handler 类是用包装门面实例化的模板。

### 5.3 实现具体事件处理程序功能。

应用程序开发人员必须决定在反应器实现调用其相应的钩子方法时，为实现服务而执行的处理操作。为了将连接建立功能与后续服务处理分离，具体事件处理程序可以根据 Acceptor-Connector 模式 (285) 分为几个类别。具体而言，服务处理程序实现应用程序特定服务，而可重用的接受器和连接器则分别被动和主动地代表这些服务处理程序建立连接。

## 示例已解决

我们的日志服务器使用通过 select() 同步事件分离器实现的单例反应器，以及两个具体事件处理程序——日志接受器和日志处理程序，分别接受连接并处理来自客户端的日志请求。在讨论基于单方法分发接口策略的两个具体事件处理程序的实现之前，我们首先使用两个场景说明日志服务器的一般行为。

第一个场景描述了客户端连接到日志服务器时执行的步骤序列：

![](img/684ff3675353cc8b1d0fe86cb788627a_230_0.png)

- 日志服务器首先将日志接受器与反应器 (1) 注册，以处理对应于客户端连接请求的指示事件。日志服务器接着调用反应器单例的事件循环方法 (2)。

- 反应器单例调用同步事件分离 select() 操作，以等待连接指示事件或日志数据指示事件到达 (3)。此时，服务器上的所有后续处理均由事件处理程序的响应式分离和分发驱动。

- 客户端向日志服务器发送连接请求 (4)，这导致反应器单例分发日志接受器的 handle_event() 钩子方法 (5)，以通知它新的连接指示事件已到达。

- 日志接受器接受新连接 (6) 并创建日志处理程序来服务新客户端 (7)。

- 日志处理程序将其套接字句柄注册到反应器单例 (8)，并指示反应器在收到指示事件（表明套接字现已“可读”）时通知它。

客户端连接后，可以使用步骤 6 中连接的套接字句柄向服务器发送日志记录。

因此，第二个场景描述了响应式日志服务器处理日志记录时执行的步骤序列：

![](img/684ff3675353cc8b1d0fe86cb788627a_231_0.png)

- 客户端发送日志记录请求 (1)，这导致服务器的操作系统通知反应器单例，一个指示事件正在它正在 `select()` 的句柄上挂起。

- 反应器单例分发与此句柄关联的日志处理程序的 `handle_event()` 方法 (2)，以通知它新的指示事件是针对它的。

- 日志处理程序以非阻塞方式从套接字读取记录 (3)。步骤 2 和 3 重复执行，直到从套接字句柄完全接收日志记录。

- 日志处理程序处理日志记录并将其写入日志服务器的标准输出 (4)，之后可以将其重定向到相应的输出设备。

- 日志处理程序将控制权返回给反应器的事件循环 (5)，后者继续等待后续的指示事件。

以下代码实现了我们日志服务器示例的具体事件处理程序。`Logging_Acceptor` 类提供被动连接建立，`Logging_Handler` 类提供应用程序特定的数据接收和处理。

`Logging_Acceptor` 类是 Acceptor-Connector 模式 (285) 中接受器组件的一个示例。它将连接建立和服务初始化的任务与连接建立和服务初始化后执行的任务解耦。该模式使服务的应用程序特定部分（例如 Logging_Handler）能够独立于用于建立连接和初始化处理程序的机制而变化。

Logging_Acceptor 对象被动地接受来自客户端应用程序的连接请求，并创建特定于客户端的 Logging_Handler 对象，这些对象接收和处理来自客户端的日志记录。请注意，Logging_Handler 对象与其连接的客户端保持会话。因此，并非为每个日志记录建立新连接。

Logging_Acceptor 类继承自在实现活动 1.2 (187) 中定义的 Event_Handler 基类的“单方法”分发接口变体。Logging_Acceptor 构造函数为 ACCEPT 事件将自身注册到反应器：

```
class Logging_Acceptor : public Event_Handler {
    public:
    Logging_Acceptor (const INET_Addr &addr,
                      Reactor *reactor_)
    : acceptor_ (addr), reactor_ (reactor_) {
    reactor_->register_handler (this, ACCEPT_EVENT);
    }
}
```

请注意，register_handler() 方法“双重分发”到 Logging_Acceptor 的 get_handle() 方法以获取其被动模式套接字句柄。从这一点起，每当到达连接指示时，反应器就会分发 Logging_Acceptor 的 handle_event() 方法，这是一个工厂方法 [GoF95]：

```
virtual void handle_event ()
// (HANDLE_Event_Type event_type) {
// Can only be called for an ACCEPT event.
if (event_type == ACCEPT_EVENT) {
SOCK_Stream client_connection;

// Accept the connection.
acceptor_.accept (client_connection);

// Create a new <Logging_Handler>.
Logging_Handler *handler = new
Logging_Handler (client_connection,
                 reactor_);
}
}
```

handle_event() 钩子方法调用 SOCK_Acceptor 的 accept() 方法，该方法初始化一个 SOCK_Stream。之后

SOCK_Stream 会被动地与新客户端建立连接，日志服务器中会动态分配一个 Logging_Handler 对象来处理日志请求。

此类中的最后一个方法返回底层被动模式套接字的 I/O 句柄：

```
virtual HANDLE get_handle () const {
 return acceptor_->get_handle ();
}
```

当 Logging_Acceptor 注册时，反应器单例会调用此方法。Logging_Acceptor 类的私有部分被硬编码为包含一个 SOCK_Acceptor 包装门面 [47]：

```
private:
 // Socket factory that accepts client connections.
 SOCK_Acceptor acceptor_;
 // Cached <Reactor>.
 Reactor *reactor_;
};
```

SOCK_Acceptor 句柄工厂使 Logging_Acceptor 对象能够在监听传输端点的被动模式套接字句柄上接受连接指示。当客户端发来连接时，SOCK_Acceptor 会被动接受该连接并生成一个已初始化的 SOCK_Stream。随后，SOCK_Stream 用于在客户端和日志服务器之间可靠地传输数据。

Logging_Handler 类接收并处理由客户端应用程序发送的日志记录。与上面所示的 Logging_Acceptor 类一样，Logging_Handler 继承自 Event_Handler，以便其构造函数可以向反应器注册自身，以便在发生 READ 事件时进行分发：

```
class Logging_Handler : public Event_Handler {
public:
 Logging_Handler (const SOCK_Stream &stream,
 Reactor *reactor):
 peer_stream_ (stream)
 {
 reactor->register_handler (this, READ_EVENT);
 }
```

随后，当日志记录到达已连接的 Socket 且操作系统生成相应的 READ 指示事件时，反应器会自动分发关联 Logging_Handler 的 handle_event() 方法。

```
virtual void handle_event (HANDLE,
                           Event_Type event_type) {
  if (event_type == READ_EVENT) {
    Log_Record log_record;

    // Code to handle "short-reads" omitted.
    // peer_stream.recv (log_record,
    //                 sizeof log_record);

    // Write logging record to standard output.
    log_record.write (STDOUT);
  }
  else if (event_type == CLOSE_EVENT) {
    peer_stream.close ();
    // Deallocate ourselves.
    delete this;
  }
}
```

handle_event() 方法接收、处理并将日志记录写入标准输出 (STDOUT)。同样，当客户端关闭连接时，反应器会传递 CLOSE 事件标志，通知 Logging_Handler 关闭其 SOCK_Stream 并自行销毁。此类中的最后一个方法返回底层数据模式流套接字的句柄：

```
virtual HANDLE get_handle () const {
  return peer_stream.get_handle ();
}
```

当 Logging_Handler 注册时，反应器会调用此方法。Logging_Handler 类的私有部分被硬编码为包含一个 SOCK_Stream 包装门面 [47]：

```
private:
  // Receives logging records from a connected client.
  SOCK_Stream peer_stream_;
};
```

日志服务器包含一个 main() 函数，它实现了一个单线程日志服务器，该服务器在反应器单例的 handle_events() 事件循环中等待：

```
// Logging server port number.
const u_short PORT = 10000;

int main () {
    // Logging server address.
    INET_Addr addr (PORT);

    // Initialize logging server endpoint and register
    // with reactor singleton.
    Logging_Acceptor la (addr, Reactor::instance ());

    // Event loop that processes client connection
    // requests and log records reactively.
    for (;;)
        Reactor::instance ()->handle_events ();

    /* NOTREACHED */
}
```

当客户端请求到达并由操作系统转换为指示事件时，反应器单例会调用 Logging_Acceptor 和 Logging_Handler 具体事件处理程序上的钩子方法，分别用于接受连接以及接收和处理日志记录。

下面的序列图说明了日志服务器的行为：

![](img/684ff3675353cc8b1d0fe86cb788627a_236_0.png)

## 变体

实现部分描述了在单个控制线程内实现反应器的相关活动，该反应器用于从一组 I/O 句柄中分离指示事件。以下是 Reactor 模式的变体，用于支持并发、可重入性或基于定时器的事件。

### 线程安全的反应器

驱动单线程应用程序主事件循环的反应器不需要锁，因为它在其应用程序进程中隐式地序列化了事件处理程序 handle_event() 钩子方法的分发。

然而，反应器也可以在多线程应用程序中充当单线程分离器/分发器。在这种情况下，尽管只有一个线程运行反应器的 handle_events() 事件循环方法，但多个应用程序线程可以从反应器注册和移除事件处理程序。此外，由反应器调用的事件处理程序可能与其他线程共享状态，并与它们并发地处理该状态。设计线程安全的反应器时必须解决三个问题：

- 防止竞争条件。反应器内部的临界区必须序列化，以防止多个应用程序线程修改反应器的内部共享状态时发生竞争条件。防止竞争条件的常见技术是使用互斥机制（如信号量或互斥锁）来保护多个线程共享的内部状态。

例如，可以将互斥锁添加到反应器的分离表中，并在反应器用于注册和移除事件处理程序的方法中使用 Scoped Locking 惯用法 (325) 来自动获取和释放此锁。此增强有助于确保多个线程无法通过同时注册或移除句柄和事件处理程序来损坏反应器的分离表。

为了确保反应器实现在单线程应用程序中使用时不会受到惩罚，可以应用 Strategized Locking 模式 (333) 来参数化锁定机制。

- 防止自死锁。在多线程反应器中，实现活动 3.4 (194) 中描述的反应器实现必须序列化，以防止在注册、移除和分离事件处理程序时发生竞争条件。但是，如果此序列化未仔细添加，当反应器的 handle_events() 方法回调到应用程序特定的具体事件处理程序，而这些处理程序随后通过其事件处理程序注册和移除方法重新进入反应器时，可能会发生自死锁。

为了防止自死锁，互斥机制可以使用递归锁 [Sch95]，拥有锁的线程可以重新获取该锁而不会在该线程上导致自死锁。在 Reactor 模式中，递归锁有助于防止在同一线程跨越反应器分发的事件处理程序钩子方法持有锁时发生死锁。

- 显式通知等待的反应器事件循环线程。运行反应器事件循环的线程通常花费大量时间等待其同步事件分离器，以便其句柄集上出现指示事件。因此，当其他线程通过调用其注册和移除事件处理程序的方法来更改其分离表的内容时，反应器事件循环可能需要显式通知。否则，它可能要等到很久之后才发现这些更改，这可能会阻碍其对重要事件的响应能力。

应用程序线程通知反应器线程的一种高效方式是在初始化反应器时预先建立一对“写入器/读取器”IPC 处理程序，例如 UNIX 管道或“环回”TCP Socket 连接。读取器句柄会与一个特殊的“通知事件处理程序”一起注册到反应器中，其目的仅是在通过其连接的写入器句柄发送一个字节时唤醒反应器。

当任何应用程序线程调用反应器的注册和移除事件处理程序的方法时，它们会更新分离表，然后向写入器句柄发送一个字节。这会唤醒反应器的事件循环线程，并允许它在再次等待其同步事件分离器之前重建其更新后的句柄集。

### 并发事件处理程序

实现部分描述了一种单线程响应式分发设计，其中事件处理程序借用反应器的控制线程。事件处理程序也可以在其自身的控制线程中运行。这使得反应器可以在处理先前分发给其事件处理程序的钩子方法的同时，分离和分发新的指示事件。Active Object (369)、Leader/Followers (447) 和 Half-Sync/Half-Async (423) 模式可用于实现并发的具体事件处理程序。

### 并发同步事件分离器

实现部分描述的同步事件分离器由单个控制线程中的反应器串行调用。但是，其他类型的同步事件分离器，例如 WaitForMultiple-


Objects() 函数，可由多个线程对同一句柄集并发调用。

当可以在不阻塞操作的情况下对某个句柄发起操作时，并发同步事件分离器会将一个句柄返回给其调用线程之一。随后可以在相关的事件处理器上分发适当的钩子方法。

并发调用同步事件分离器可以提高应用程序吞吐量，因为它允许多个线程同时将事件分离并分发到各自的事件处理器。然而，Reactor 实现可能会变得复杂得多，且可移植性大大降低。

例如，可能需要对事件处理器钩子方法的分发进行引用计数。还可能需要使用命令模式 [GoF95] 对 Reactor 的注册和移除事件处理器方法的调用进行排队，以推迟更改，直到没有线程在事件处理器上分发钩子方法为止。如果具体事件处理器必须变为线程安全，应用程序也可能变得更加复杂。

### 可重入 Reactor
通常，具体事件处理器仅在被 Reactor 调用时做出反应，而不会自行调用 Reactor 的事件循环。然而，某些情况可能要求具体事件处理器通过调用 Reactor 的 handle_events() 方法来运行其事件循环，以检索特定事件。例如，CORBA 异步方法调用 (AMI) 特性 [ARSK00] 要求 ORB Core 支持嵌套的 work_pending() /perform_work() ORB 事件循环。因此，如果 ORB Core 使用 Reactor 模式 [SC99]，其 Reactor 实现必须是可重入的。

使 Reactor 可重入的常见策略是在调用同步事件分离器之前，将其分离表中驻留的句柄集状态信息复制到运行时栈。该策略确保对句柄集的任何更改都局限于 Reactor 的特定嵌套层级。

### 定时器和 I/O 事件的集成分离
实现部分中描述的 Reactor 主要侧重于支持日志服务器示例所需的分离和分发特性。因此，它仅对句柄集上的指示事件进行分离。更通用的 Reactor 实现可以集成定时器事件和 I/O 事件的分离。

Reactor 的定时器机制应允许应用程序注册基于时间的具体事件处理器。该机制随后会在应用程序指定的未来时间调用事件处理器的 handle_timeout() 方法。Reactor 中的定时器机制可以使用多种策略实现，包括堆 [BaLee98]、差分列表 [CoSte91] 或时序轮 [Vala97]：

- 堆是“部分有序、近乎完全的二叉树”，可确保插入或删除具体事件处理器的平均和最坏情况复杂度为 O(log n)。
- 差分列表以“相对”单位存储时间，表示为列表前端最早定时器值的偏移量或“增量”。
- 时序轮使用循环缓冲区，使得可以在轮的范围内以常数 O(1) 时间启动、停止和维护定时器。

为了使应用程序能够调度、取消和调用基于定时器的事件处理器，需要对实现活动 2 (189) 中定义的 Reactor 接口进行多项更改：

```
class Reactor {
public:
  // ... same as in implementation activity 2 ...

  // Schedule a <handler>: to be dispatched at
  // the <future_time>. Returns a timer id that
  // be used to cancel the timer.
  timer_id schedule (Event_Handler *handler,
                     const void *act,
                     const Time_Value &future_time);

  // Cancel the <Event_Handler> matching the <timer_id>
  // value returned from <schedule>.
  void cancel (timer_id id, const void **act = 0);

  // Expire all timers <= <expire_time>. This
  // method must be called manually since it
  // is not invoked asynchronously.
  void expire (const Time_Value &expire_time);

private:
  // ...
};
```

应用程序使用 schedule() 方法在 future_time 后调度具体事件处理器到期。可以将异步完成令牌 (ACT) [261] 传递给 schedule()。如果定时器到期，ACT 将作为值传递给事件处理器的 handle_timeout() 钩子方法。schedule() 方法返回一个定时器 ID 值，用于唯一标识事件处理器在 Reactor 定时器队列中的注册。此定时器 ID 可传递给 cancel() 方法，以便在定时器到期前移除事件处理器。如果向 cancel() 传递非 NULL act 参数，则将其分配为调度定时器时应用程序传递的 ACT，从而可以删除动态分配的 ACT 以避免内存泄漏。

为了完成定时器和 I/O 事件分离的集成，Reactor 实现必须得到增强，以同时考虑定时器队列中计划的事件处理器截止时间和传递给 handle_events() 方法的超时参数。该方法通常被概括为等待最近的截止时间，即超时参数或定时器队列中最早的截止时间。

### 已知用途
InterViews [LC87]。Reactor 模式由 InterViews 窗口系统实现，在该系统中称为调度器。InterViews 调度器用于定义应用程序的主事件循环，并管理与一个或多个物理 GUI 显示器的连接。因此，InterViews 说明了如何使用 Reactor 模式为既充当客户端又充当服务器的图形用户界面系统实现响应式事件处理。

X Windows 发行版中的 Xt 工具包使用 Reactor 模式来实现其主事件循环。与实现部分中描述的 Reactor 模式实现不同，Xt 工具包中的回调使用 C 函数指针，而非事件处理器对象。Xt 工具包是另一个示例，说明如何使用 Reactor 模式为既充当客户端又充当服务器的图形用户界面系统实现响应式事件处理。

### ACE Reactor 框架 [Sch97]
ACE 框架使用 Reactor 模式的面向对象框架实现作为其核心事件分离器和分发器。ACE 提供一个名为 ACE_Reactor 的类，用于定义各种 Reactor 实现的通用接口，例如 ACE_Select_Reactor 和 ACE_WFMO_Reactor。这两个 Reactor 实现可以使用不同的同步事件分离器创建，例如 WaitForMultipleObjects() 和 select()，分别对应。

许多 CORBA [OMG98a] 实现（例如 TAO [CS99] 和 ORBacus）中的 ORB Core 组件使用 Reactor 模式来分离和分发客户端请求，由处理请求的仆从进行处理。

### 呼叫中心管理系统
Reactor 模式已用于在呼叫中心管理系统中管理由事件服务器 [SchSu94] 在 PBX 和主管之间路由的事件。

### Project Spectrum
Project Spectrum [PHS96] 的高速 I/O 传输子系统使用 Reactor 模式来分离和分发电子医学成像系统中的事件。

### 接听电话
Reactor 模式在日常生活中经常出现，例如在电话领域。请将自己视为一个事件处理器，它向一个 Reactor（即电信网络）注册，以“处理”特定电话号码（即句柄）上接收到的呼叫。当有人拨打你的电话号码时，网络通过振铃通知你有一个“呼叫请求”事件正在等待。接听电话后，你会对该请求做出反应，并通过与连接方进行对话来“处理”它。

### 后果
Reactor 模式提供以下优势：**关注点分离。** Reactor 模式将应用无关的分离和分发机制与应用特定的钩子方法功能解耦。应用无关的机制可以设计为可复用组件，这些组件知道如何分离指示事件并分发事件处理器定义的适当钩子方法。相反，钩子方法中的应用特定功能知道如何执行特定类型的服务。

### 模块化、可复用性和可配置性
该模式将事件驱动的应用程序功能解耦为多个组件。例如，面向连接的服务可以分解为两个组件：一个用于建立连接，另一个用于接收和处理数据。





这种解耦使得可以开发和配置通用事件处理器组件，例如接受器（acceptor）、连接器（connector）和服务处理器（service handler），它们通过反应器（reactor）松散地集成在一起。这种模块化有助于促进更大程度的软件组件复用，因为修改或扩展服务处理器的功能不必影响接受器和连接器组件的实现。

在我们的日志服务器中，Logging_Acceptor 类可以轻松地泛化，以创建 Acceptor-Connector 模式 [285] 中描述的接受器组件。这种通用接受器可以重用于许多不同的面向连接的服务，例如文件传输、远程登录和点播。因此，可以轻松地向 Logging_Handler 类添加新功能，而不会影响可重用的接受器组件。

### 可移植性
UNIX 平台提供两个同步事件多路分离函数，select() [Ste98] 和 poll() [Rago93]，而在 Win32 平台上可以使用 WaitForMultipleObjects() [Sol98] 或 select() 函数来同步多路分离事件。尽管这些多路分离调用都检测并报告可能在多个事件源上同时发生的一个或多个指示事件的发生，但它们的 API 存在细微差别。通过将反应器的接口与其实现中使用的较低级别操作系统同步事件多路分离函数解耦，Reactor 模式因此使得应用程序可以更容易地跨平台移植。

### 粗粒度并发控制
Reactor 模式实现会在应用程序进程或线程内的事件多路分离和分发级别上串行化事件处理器的调用。这种粗粒度并发控制可以消除应用程序进程内对更复杂同步的需求。

Reactor 模式还可能带来以下弊端：

### 适用性受限
如果操作系统支持对句柄集进行同步事件多路分离，Reactor 模式可以最高效地应用。然而，如果操作系统不提供此支持，则可以在反应器实现中使用多个线程来模拟 Reactor 模式的语义。例如，可以通过将一个线程与每个句柄关联来处理每个句柄来实现这一点。

每当句柄上有事件可用时，其关联的线程会读取事件并将其放入由反应器实现处理的队列中。然而，这种设计可能效率低下，因为它串行化了所有事件处理器线程。因此，同步和上下文切换开销会增加，而不会增强应用程序级并行性。

### 非抢占式
在单线程应用程序中，借用反应器线程的具体事件处理器可以运行至完成，并阻止反应器分发其他事件处理器。因此，一般来说，事件处理器不应执行长时间操作，例如在单个句柄上执行阻塞 I/O，因为这可能会阻塞整个进程并阻碍反应器对连接到其他句柄的客户端的响应能力。

为了处理长时间操作，例如传输多兆字节图像 [PHS96]，在单独的线程中处理事件处理器可能更有效。这种设计可以通过 Active Object (369) 或 Half-Sync/Half-Async (423) 模式变体来实现，这些变体与反应器的主事件循环并发执行服务。

### 调试和测试的复杂性
由于控制流反转，使用 Reactor 模式构建的应用程序可能难以调试。在此模式中，控制在框架基础设施和应用程序特定事件处理器上的方法回调之间振荡。Reactor 的控制反转增加了在调试器中“单步执行”反应式框架运行时行为的难度，因为应用程序开发人员可能不了解或无法访问框架代码。

这些挑战类似于调试使用 lex 和 yacc 编写的编译器词法分析器和解析器时遇到的问题。在这样的应用程序中，当控制线程在用户定义的语义动作例程内时，调试是简单直接的。然而，当控制线程返回到生成的确定有限自动机（DFA）骨架后，就很难跟踪程序的逻辑了。

### 另请参见
Reactor 模式与 Observer [Gof95] 和 Publisher-Subscriber [POSA1] 模式相关，在这些模式中，当单个主题发生变化时，所有依赖项都会被通知。然而，在 Reactor 模式中，当事件源上发生处理器感兴趣的事件时，会通知单个处理器。一般来说，Reactor 模式用于将来自多个事件源的指示事件多路分离到其关联的事件处理器。相比之下，观察者或订阅者通常仅与单个事件源关联。

Reactor 模式与 Chain of Responsibility 模式 [Gof95] 相关，其中请求被委托给责任服务处理器。Reactor 模式与 Chain of Responsibility 的不同之处在于，Reactor 将特定事件处理器与特定事件源关联。相比之下，Chain of Responsibility 模式搜索链条以定位第一个匹配的事件处理器。

Reactor 模式可以被视为异步 Proactor 模式 (215) 的同步变体。Proactor 支持由异步操作完成触发的多个事件处理器的多路分离和分发。相比之下，Reactor 模式负责多路分离和分发多个事件处理器，这些处理器在指示事件发出信号表明可以在不阻塞的情况下同步启动操作时被触发。

Active Object 模式 (369) 将方法执行与方法调用解耦，以简化不同线程中调用的方法对共享状态的同步访问。当线程不可用或线程的开销和复杂性不可取时，通常使用 Reactor 模式来代替 Active Object 模式。

Reactor 模式可用作 Leader/Followers (447) 和 Half-Sync/Half-Async (423) 模式实现的底层同步事件多路分离器。此外，如果由反应器事件处理器处理的事件都是短暂的，则可能可以使用 Reactor 模式来代替这两种其他模式。这种简化可以显著减少应用程序编程工作量，并可能提高性能。

Java 不为网络事件提供同步多路分离器。特别是，由于以可移植方式支持同步多路分离面临挑战，它不封装 select()。因此，直接在 Java 中实现 Reactor 模式很困难。然而，Java 在 AWT 中的事件处理，特别是侦听器或基于委托的模式，以以下方式类似于 Reactor 模式：

- 通常，应用程序开发人员重用预制的图形组件，例如不同类型的按钮。开发人员通常编写事件处理器，这些处理器编码应用程序特定逻辑以处理某些事件，例如按钮上的鼠标单击。在按钮上接收按钮相关事件之前，事件处理器必须为该按钮注册自身以接收此类型的所有事件，这些事件称为 ActionEvents。
- 当 Java 虚拟机 (JVM) 调用底层本机代码时，它会通知按钮的 peer，即本机代码之上的第一个 Java 层。按钮 peer 是特定于平台的，并将新的 ActionEvent 发布到事件处理器线程中执行，该线程是由 JVM 创建的特定用途线程。
- 然后将事件放入队列，EventDispatchThread 对象运行一个循环，将事件“泵”到 AWT 小部件层次结构中更高层，最终将事件分发到存储在名为 AWT-EventMulticaster 的递归数据结构中的所有注册侦听器。

所有泵送、分发和后续事件处理都在同一线程中同步运行，这类似于反应器对事件的同步处理。

### 致谢
John Vlissides，[PLoPD1] 版本 Reactor 的 shepherd，Ralph Johnson、Doug Lea、Roger Whitney 和 Uwe Zdun 为以模式形式记录原始 Reactor 概念提供了许多有用的建议。





## Proactor

Proactor 架构模式允许事件驱动的应用程序高效地对由异步操作完成触发的服务请求进行解复用和分发，以实现并发的性能优势，而无需承担其某些弊端。

### Example

考虑一个必须同时执行多个操作的网络应用程序，例如处理来自多个远程 Web 浏览器的 HTTP 请求的高性能 Web 服务器 [HPS99]。当用户想要从 URL 下载内容时，会发生四个步骤：

- 浏览器建立与 URL 指定的 Web 服务器的连接，然后向其发送 HTTP GET 请求。
- Web 服务器接收浏览器的 CONNECT 指示事件，接受连接，读取并解析请求。
- 服务器打开并读取指定的文件。
- 最后，服务器将文件内容发送回 Web 浏览器并关闭连接。

![](img/684ff3675353cc8b1d0fe86cb788627a_247_0.png)

实现 Web 服务器的一种方法是使用符合 Reactor 模式 (179) 的响应式事件解复用模型。在此设计中，每当 Web 浏览器连接到 Web 服务器时，就会创建一个新的事件处理程序来读取、解析和处理请求，并将文件内容传回浏览器。该处理程序注册到一个 reactor 中，由 reactor 协调每个指示事件到其关联事件处理程序的同步解复用和分发。

虽然响应式 Web 服务器设计易于编程，但它无法扩展以支持许多同时用户和/或长时间用户请求，因为它在事件解复用层串行化了所有 HTTP 处理。因此，在任何给定时间，只能迭代地分发和处理一个 GET 请求。

实现 Web 服务器的一种潜在更具可扩展性的方法是使用某种形式的同步多线程。在此模型中，一个独立的服务器线程处理每个浏览器的 HTTP GET 请求 [HS98]。例如，可以为每个请求动态生成一个新线程，或者可以预先生成一个线程池并使用 Leader/Followers (447) 或 Half-Sync/Half-Async (423) 模式进行管理。在任一情况下，每个线程都同步执行连接建立、HTTP 请求读取、请求解析和文件传输操作——也就是说，服务器处理操作会阻塞直到完成。

同步多线程是一种常见的并发模型。然而，可能会出现效率、可扩展性、编程复杂性和可移植性方面的问题，如 Reactor 模式 (179) 的 Example 部分所讨论。

在高效支持异步 I/O 的操作系统上，我们的 Web 服务器因此可以异步调用操作以进一步提高其可扩展性。例如，在 Windows NT 上，可以实现 Web 服务器以调用异步 Win32 操作，这些操作处理外部生成的指示事件，例如 TCP CONNECT 和 HTTP GET 请求，并异步将请求的文件传输到 Web 浏览器。

当这些异步操作完成时，操作系统将包含其结果的关联完成事件返回到 Web 服务器，Web 服务器处理这些事件并执行适当操作，然后返回到其事件循环。由于异步调用及其后续完成事件在时间和空间上的分离，构建能够实现此异步事件处理模型潜在性能的软件很困难。因此，异步编程需要一种复杂而全面的事件解复用和分发机制。

### Context

一个接收并异步处理多个服务请求的事件驱动应用程序。

## Problem

在分布式系统中，通过异步处理多个服务请求，通常可以提高事件驱动应用程序（尤其是服务器）的性能。当异步服务处理完成时，应用程序必须处理操作系统传递的相应完成事件，以指示异步计算的结束。

例如，应用程序必须将每个完成事件解复用并分发到处理异步操作结果的内部组件。该组件可以回复外部客户端（例如 Web 浏览器客户端）或内部客户端（例如最初发起异步操作的 Web 服务器组件）。要有效支持这种异步计算模型，需要解决四个力量：

- 为了提高可扩展性和降低延迟，应用程序应同时处理多个完成事件，而不允许长时间操作不当地延迟其他操作处理。
- 为了最大化吞吐量，应避免 CPU 之间任何不必要的上下文切换、同步和数据移动，如 *示例* 部分所述。
- 将新的或改进的服务与现有的完成事件解复用和分发机制集成应需要最小的努力。
- 应用程序代码应在很大程度上免受多线程和同步机制复杂性的影响。

## Solution

将应用程序服务拆分为两部分：异步执行的长时间操作，以及在操作完成时处理其结果的完成处理程序。将在异步操作完成时传递的完成事件的解复用与将其分发到处理它们的完成处理程序相集成。将这些完成事件解复用和分发机制与完成处理程序中完成事件的应用程序特定处理解耦。

详细来说：对于应用程序提供的每个服务，引入异步操作，通过句柄 '主动' 发起服务请求的处理，并配合处理包含这些异步操作结果的完成事件的完成处理程序。异步操作由应用程序中的发起者调用，例如，用于接受来自远程应用程序的传入连接请求。它由异步操作处理器执行。当操作执行完毕时，异步操作处理器将包含该操作结果的完成事件插入完成事件队列。

此队列由 proactor 调用的异步事件解复用器等待。当异步事件解复用器从其队列中移除一个完成事件时，proactor 将此事件解复用并分发到与异步操作关联的应用程序特定完成处理程序。然后，此完成处理程序处理异步操作的结果，可能会调用遵循上述相同活动链的其他异步操作。

## Structure

Proactor 模式包括九个参与者：

句柄由操作系统提供，用于标识可以生成完成事件的实体，例如网络连接或打开的文件。完成事件是响应外部服务请求（例如来自远程应用程序的连接或数据请求）或响应应用程序内部生成的操作（例如超时或异步 I/O 系统调用）而生成的。

- 我们的 Web 服务器为每个 Web 浏览器连接创建一个单独的套接字句柄。在 Win32 中，每个套接字句柄都以 'overlapped I/O' 模式创建，这意味着在句柄上调用的操作以异步方式运行。当异步执行的操作完成时，Windows NT I/O 子系统也会生成完成事件。

异步操作表示用于服务实现的潜在长时间操作，例如通过套接字句柄异步读取和写入数据。调用异步操作后，它在不阻塞调用方控制线程的情况下执行。因此，调用方可以执行其他操作。如果操作必须等待事件的发生（例如远程应用程序生成的连接请求），其执行将被推迟，直到事件到达。





我们的主动式 Web 服务器调用 Win32 AcceptEx() 操作来异步接受 Web 浏览器的连接。接受连接后，Web 服务器调用 Win32 异步 ReadFile() 和 WriteFile() 操作与其连接的浏览器进行通信。

| 类 | 协作者 |
|---|---|
| 句柄 | |
| 职责 | 句柄标识可由可作为异步操作目标的资源执行的操作。句柄是操作系统中完成事件的源。 |

| 类 | 协作者 |
|---|---|
| 异步操作 | • 句柄<br>• 异步操作处理器 |
| 职责 | • 定义可异步执行的操作处理程序。<br>• 用于实现服务 |

完成处理程序指定一个由一个或多个钩子方法组成的接口 [Pree95] [GHJV95]。这些方法表示在异步操作执行完毕时生成的应用程序特定完成事件中返回的信息可用于处理的操作集合。

具体完成处理程序通过实现继承的钩子方法来特化完成处理程序，以定义特定的应用程序服务。这些钩子方法处理与完成处理程序关联的异步操作执行完毕时所接收的完成事件中包含的结果。具体完成处理程序与一个句柄相关联，它可以使用该句柄自身调用异步操作。

例如，具体完成处理程序可以自身接收其先前在句柄上调用的异步读取操作的数据。发生这种情况时，具体完成处理程序可以处理其接收到的数据，然后调用异步写入操作将结果返回给其连接的远程对等应用程序。

我们的 Web 服务器的两个具体完成处理程序——HTTP 接受器和 HTTP 处理程序——对异步 AcceptEx()、ReadFile() 和 WriteFile() 操作的结果执行完成处理。HTTP 接受器是异步 `AcceptEx()` 操作的完成处理程序——它响应来自远程 Web 浏览器的连接请求事件来创建和连接 HTTP 处理程序。然后，HTTP 处理程序使用异步 `ReadFile()` 和 `WriteFile()` 操作来处理来自远程 Web 浏览器的后续请求。

| 类 | 协作者 |
|---|---|
| 完成处理程序 | |
| 职责 | • 定义用于处理异步操作结果的接口 |

| 类 | 协作者 |
|---|---|
| 具体完成处理程序 | • 句柄 |
| 职责 | • 以应用程序特定的方式处理异步操作的结果 |

异步操作在特定句柄上调用，并由异步操作处理器运行至完成，该处理器通常由操作系统内核实现。当异步操作执行完毕时，异步操作处理器生成相应的完成事件。它将此事件插入到与调用该操作的句柄关联的 _完成事件队列_ 中。此队列缓冲完成事件，以便它们等待被多路分解到其关联的完成处理程序。

| 类 | 协作者 |
|---|---|
| 异步操作处理器 | • 异步操作 • 完成事件队列 |
| 职责 | • 执行异步操作 • 在异步操作完成时将完成事件排队到事件队列中 |

| 类 | 协作者 |
|---|---|
| 完成事件队列 | • 句柄 |
| 职责 | • 在完成事件等待被异步事件多路分解器移除时缓冲完成事件 |

在我们的 Web 服务器示例中，Windows NT 操作系统是异步操作处理器。同样，完成事件队列是一个 Win32 完成端口 [Sol98]，它是由 Windows NT 内核代表应用程序维护的完成事件队列。当异步操作完成时，Windows NT 内核将完成事件排队到与最初调用异步操作的句柄关联的完成端口上。

异步事件多路分解器是一个函数，在异步操作执行完毕时等待完成事件被插入到完成事件队列中。异步事件多路分解器函数随后从队列中移除一个或多个完成事件结果并返回给其调用者。

- Windows NT 中的一个异步事件多路分解器是 GetQueuedCompletionStatus()。此 Win32 函数允许事件驱动的主动式应用程序等待最多应用程序指定的时间量以检索下一个可用的完成事件。

主动器为应用程序进程或线程提供一个事件循环。在此事件循环中，主动器调用异步事件多路分解器以等待完成事件发生。当事件到达时，异步事件多路分解器返回。随后，主动器将事件多路分解到其关联的完成处理程序，并在处理程序上分发适当的钩子方法以处理完成事件的结果。

| 类 | 协作者 | 类 | 协作者 |
|---|---|---|---|
| 异步事件多路分解器 | 完成事件队列 | 主动器 | 完成处理程序 |
| 职责 | | 职责 | |
| • 可阻塞等待完成事件以完成完成队列。<br>• 移除一个完成事件并将其返回给其调用者 | | • 调用异步事件多路分解器以出队完成事件<br>• 将完成事件多路分解并分发到完成处理程序钩子方法 | 完成事件队列 |

我们的 Web 服务器应用程序调用主动器的事件循环方法。该方法调用 GetQueuedCompletionStatus() Win32 函数，这是一个异步事件多路分解器，它会等待直到能够从主动器的完成端口中出队下一个可用的完成事件。主动器的事件循环方法使用完成事件中的信息将下一个事件多路分解到适当的具体完成处理程序，并分发其钩子方法。

发起器是应用程序本地的实体，它在异步操作处理器上调用异步操作。发起器通常处理其调用的异步操作的结果，在这种情况下，它也扮演具体完成处理程序的角色。

- 在我们的示例中，HTTP 接受器和 HTTP 处理程序在 Web 服务器的内部控制线程中同时扮演发起器和具体完成处理程序的角色。例如，HTTP 接受器调用 `AcceptEx()` 操作来异步接受来自远程 Web 浏览器的连接指示事件。当发生连接指示事件时，HTTP 接受器创建一个 HTTP 处理程序，随后该处理程序调用异步 `ReadFile()` 操作来检索和处理来自连接 Web 浏览器的 HTTP `GET` 请求。

| 类 | 协作者 |
|---|---|
| 发起器 | 异步操作处理器<br>异步操作<br>具体完成处理程序<br>主动器 |
| 职责 | • 调用异步操作<br>• 可选择性地充当具体完成处理程序 |

请注意，在主动器模式中，由发起器和具体完成处理程序表示的应用程序组件是主动式实体。它们通过在异步操作处理器上主动调用异步操作来启动应用程序中的控制流和数据流。

当这些异步操作完成时，异步操作处理器和主动器通过完成事件队列进行协作。它们使用此队列将生成的完成事件多路分解回其关联的具体完成处理程序，并分发这些处理程序的钩子方法。处理完成事件后，完成处理程序可能会主动调用新的异步操作。

主动器模式中参与者的结构在以下类图中说明：

![](img/684ff3675353cc8b1d0fe86cb788627a_255_0.png)

## 动态

主动器模式中发生以下协作：

- 扮演发起器角色的应用程序组件通过特定句柄在异步操作处理器上调用异步操作。除了向异步操作传递数据参数外，发起器还传递某些完成处理参数，例如完成处理程序或指向完成事件队列的句柄。异步操作处理器在内部存储这些参数以供后续使用。

- 我们的 Web 服务器中的 HTTP 处理程序可以通过在特定套接字句柄上异步调用 ReadFile() 操作来指示操作系统读取新的 HTTP `GET` 请求。在句柄上启动此操作时，HTTP 处理程序将自身作为完成处理程序传递，以便它可以处理异步操作的结果。





- 启动器在异步操作处理器上调用操作后，启动器与异步操作处理器可以独立运行。特别是，启动器可以在其他操作继续并发执行的同时，调用新的异步操作。4 如果异步操作旨在接收来自远程应用程序的服务请求，异步操作处理器会推迟该操作，直至请求到达。当对应于预期请求的事件到达时，异步操作将完成执行。

- 当异步操作执行完毕时，异步操作处理器会生成一个完成事件。该事件包含异步操作的结果。随后，异步操作处理器将此事件插入到与最初调用该异步操作的句柄关联的完成事件队列中。

如果 HTTP 处理程序调用了异步 ReadFile() 操作来读取 HTTP GET 请求，Windows NT 操作系统将在完成事件中报告完成状态，例如操作是否成功以及读取的字节数。

- 当应用程序准备好处理其异步操作产生的完成事件时，它会调用 proactor 的事件循环入口方法，我们称其为 handle_events()。该方法会调用一个异步事件分离器5，以等待其完成事件队列，直到异步操作处理器向其中插入完成事件。在从队列中移除一个完成事件后，proactor 的 handle_events() 方法会将事件分离到其关联的完成处理程序。随后，它会在完成处理程序上分发相应的钩子方法，并将异步操作的结果传递给该方法。

我们 Web 服务器示例中的 proactor 使用 Win32 完成端口作为其完成事件队列。同样，它使用 Win32 `GetQueuedCompletionStatus()` 函数 [Sol98] 作为其异步事件分离器，以从完成端口中移除完成事件。

- 具体的完成处理程序随后处理其接收到的完成结果。如果完成处理程序向其调用者返回结果，则存在两种情况。首先，处理异步操作结果的完成处理程序也可以是最初调用该操作的启动器。在这种情况下，完成处理程序无需执行额外工作将结果返回给其调用者，因为它本身就是调用者。

其次，远程应用程序或应用程序内部组件可能请求了异步操作。在这种情况下，完成处理程序可以在其传输句柄上调用异步写操作，以将结果返回给远程应用程序。

作为对来自远程 Web 浏览器的 HTTP GET 请求的响应，HTTP 处理程序可能会指示 Windows NT 操作系统通过异步调用 `WriteFile()` 在网络上传输大文件。操作系统成功完成异步操作后，生成的完成事件将指示传输到 HTTP 处理程序的字节数。由于传输层流量控制，整个文件可能无法在一次 `WriteFile()` 操作中传输完毕。在这种情况下，HTTP 处理程序可以在适当的文件偏移量处调用另一个异步 `WriteFile()` 操作。

- 完成处理程序完成处理后，可以调用其他异步操作，在这种情况下，本节概述的整个循环将重新开始。

![](img/684ff3675353cc8b1d0fe86cb788627a_258_0.png)

## 实现

Proactor 模式的参与者可以分解为两个层：

- 分离/分发基础设施层组件。该层执行执行异步操作的通用、与应用程序无关的策略。它还将来自这些异步操作的完成事件分离并分发到其关联的完成处理程序。

- 应用程序层组件。该层定义异步操作和具体的完成处理程序，以执行特定于应用程序的服务处理。

本节的实现活动从通用的分离/分发基础设施组件开始，然后介绍应用程序组件。我们专注于一种 proactor 实现，该实现旨在使用单个控制线程调用异步操作，并在其关联的完成处理程序上分发钩子方法。变体部分描述了与开发多线程 proactor 实现相关的活动。

- 1 将应用程序服务分离为异步操作和完成处理程序。要实现 Proactor 模式，应用程序服务必须设计为通过句柄分离异步操作的启动与这些操作结果的处理。异步操作通常是长时间运行的和/或涉及 I/O 的操作，例如通过套接字句柄读取和写入数据或与数据库通信。异步操作的结果由完成处理程序处理。除了处理结果外，完成处理程序还可以扮演启动器的角色，即它们自己调用异步操作。

此活动的产物是一组异步操作、一组完成处理程序，以及每个异步操作与其完成处理程序之间的一组关联。

- 2 定义完成处理程序接口。完成处理程序指定由一个或多个钩子方法 [Pree95] 组成的接口。这些钩子方法表示在异步操作执行完毕时生成的特定于应用程序的完成事件的完成处理。完成处理程序的实现包含三个子活动：

- 2.1 定义一种类型以传递异步操作的结果。当异步操作完成或被取消时，其完成事件结果必须传递给其完成处理程序。这些结果指示其成功或失败以及成功传输的字节数。Adapter 模式 [GoF95] 通常用于将完成事件中存储的信息转换为用于分发到其关联的具体完成处理程序的形式。

以下 C++ 类将异步 Win32 操作的结果传回给具体的完成处理程序：

```cpp
class Async_Result : public OVERLAPPED {
// The Win32 OVERLAPPED struct stores the file offset
// returned when an asynchronous operation completes.
public:
// Dispatch to completion handler hook method.
virtual void complete() = 0;

// Set/get number of bytes transferred by an
// asynchronous operation.
void bytes_transferred(u_long);
u_long bytes_transferred() const;

// Set/get the status of the asynchronous operation,
// i.e., whether it succeeded or failed.
void status(u_long);
u_long status() const;

// Set/get error value if the asynchronous operation
// failed or was canceled by the initiator.
void error(u_long);
u_long error() const;

private:
// ... data members omitted for brevity ...
};
```

将 Async_Result 派生自 OVERLAPPED 结构体，允许应用程序向异步操作的结果添加自定义状态和方法。使用 C++ 继承是因为 Win32 API 没有提供更直接的方式，在调用异步操作时将每个操作的结果对象传递给操作系统。

### 2.2 确定分发目标的类型。

两种类型的完成处理程序可以与句柄关联，以充当 proactor 分发机制的目标：对象和函数指针。Proactor 模式的实现可以根据与 Reactor (179) 模式的实现活动 1.1 中描述的相同标准来选择分发目标的类型。

### 2.3 定义完成处理程序分发接口策略。

接下来，我们定义完成处理程序支持的处理完成事件的接口类型。与 Reactor 模式 (179) 类似，假设我们使用完成处理程序对象而不是函数指针，存在两种一般策略：

- 单方法分发接口策略。Structure 部分中的类图说明了 Completion_Handler 接口的一个实现，该接口包含一个事件处理方法，我们称其为 handle_event()。proactor 使用此方法将完成事件分发到其关联的完成处理程序。在这种情况下，已发生的完成事件类型作为参数传递给该方法。第二个参数是所有异步结果的基类，它，



取决于完成事件，可以进一步向下转换为正确的类型。

以下 C++ 抽象基类说明了单方法分派接口策略。我们首先定义可供单方法和多方法分派接口策略使用的有用类型定义和枚举常量：

```
typedef unsigned int Event_Type;
enum {
    // Types of indication events.
    READ_EVENT = 01,
    ACCEPT_EVENT = 01, // An "alias" for READ_EVENT.
    WRITE_EVENT = 02, TIMEOUT_EVENT = 04,
    SIGNAL_EVENT = 010, CLOSE_EVENT = 020
    // These values are powers of two so
    // their bits can be "or"d together efficiently.
};
```

接下来，我们实现 Completion_Handler 类：

```
class Completion_Handler {
public:
    // Cache the <proactor> so that hook methods can
    // invoke asynchronous operations on <proactor>.
    Completion_Handler (Proactor *proactor):
        proactor_ (proactor) {}
    // Virtual destruction.
    virtual ~Completion_Handler ();
    // Hook method dispatched by cached <proactor> to
    // handle completion events of a particular type that
    // occur on the <handle>.  <Async_Result> reports the
    // results of the completed asynchronous operation.
    virtual void handle_event
        (HANDLE handle, Event_Type et,
         const Async_Result &result) = 0;
    // Returns underlying I/O <HANDLE>.
    virtual HANDLE get_handle () const = 0;
private:
    // Cached <Proactor>.
    Proactor *proactor_;
};
```

单方法分派接口策略使得在不更改类接口的情况下添加新类型的事件成为可能。然而，为了处理特定事件，该策略鼓励在具体事件处理程序的 handle_event() 方法实现中使用 C++ switch 和 if 语句，这会降低其内部可扩展性。

- 多方法分派接口策略。实现 Completion_Handler 接口的另一种策略是为处理每种类型的事件定义单独的钩子方法，例如 handle_read()、handle_write() 或 handle_accept()。与单方法分派接口相比，该策略可能更具可扩展性，因为分解复用是由 proactor 处理程序的 handle_event() 方法实现执行的，而不是由具体事件处理程序执行的。

以下 C++ 抽象基类说明了我们基于 Windows NT 的 Web 服务器示例中 proactor 用于网络事件的多方法接口：

```
class Completion_Handler {
public:
  // The <proactor> is cached to allow hook methods to
  // invoke asynchronous operations on <proactor>.
  Completion_Handler (Proactor *proactor):
    proactor_ (proactor) {}

  // Virtual destruction.
  virtual ~Completion_Handler ();

  // The next 3 methods use <Async_Result> to report
  // results of completed asynchronous operation.
  // Dispatched by <proactor> when an asynchronous
  // read operation completes.
  virtual void handle_read
    (HANDLE handle, const Async_Result &result) = 0;
  // Dispatched by <proactor> when an asynchronous
  // write operation completes.
  virtual void handle_write
    (HANDLE handle, const Async_Result &result) = 0;
  // Dispatched by <proactor> when an asynchronous
  // <accept> operation completes.
  virtual void handle_accept
    (HANDLE handle, const Async_Result &result) = 0;
  // Dispatched by <proactor> when a timeout expires.
  virtual void handle_timeout
    (const Time_Value &tv, const void *act) = 0;

  // Returns underlying I/O <HANDLE>.
  virtual HANDLE get_handle () const = 0;
private:
  // Cached <Proactor>.
  Proactor *proactor_;
};
```

多方法分派接口策略使得可以有选择地重写基类中的方法，从而避免在钩子方法实现中通过 switch 或 if 语句进行进一步的分解复用。然而，该策略要求模式实现者预先预料到钩子方法。上面 `Completion_Handler` 接口中的各种 `handle_*()` 钩子方法是为网络事件量身定制的。然而，这些方法并不涵盖通过 Win32 `WaitForMultipleObjects()` 机制处理的所有类型的事件，例如同步对象事件 [Sch95]。

单方法和多方法分派接口策略都是钩子方法 [Pree95] 和模板方法 [GoP95] 模式的实现。这些模式的意图是提供可由应用程序特化并由较低级别分派代码回调的明确定义的钩子。

完成处理程序通常被设计为既充当 proactor 完成分派的目标 _和_ 又充当调用异步操作的发起人，如 _示例已解决_ 部分中的 `HTTP_Handler` 类所示。因此，类 `Completion_Handler` 的构造函数将 `Completion_Handler` 对象与指向 proactor 的指针关联。这种设计允许 `Completion_Handler` 的钩子方法调用新的异步操作，其完成处理最终将由同一 proactor 分派。

## 3 实现异步操作处理器。

异步操作处理器代表发起人异步执行操作。因此，其主要职责包括：

- 定义异步操作接口
- 实现异步执行操作的机制，并生成和
- 在操作完成时排队完成事件

### 3.1 定义异步操作接口。

异步操作可以传递各种参数，例如句柄、数据缓冲区、缓冲区长度以及在操作完成时用于执行完成处理的信息。在设计发起人用于在异步操作处理器上调用异步操作的编程接口时，必须解决两个问题：

- 最大化可移植性和灵活性。异步操作可用于在多种类型的 I/O 设备（如网络和文件）以及多种操作系统（如 Windows NT、VMS、Solaris 和 Linux）上读取和写入数据。可以应用 Wrapper Facade (47) 和 Bridge [GoF95] 模式，将异步操作接口与底层操作系统依赖解耦，并确保该接口适用于多种类型的 I/O 设备。

- 高效且简洁地处理多个完成处理程序、proactor 和完成事件队列。应用程序中可以同时使用多个完成处理程序、proactor 和完成事件队列。例如，不同的 proactor 可以与运行于不同优先级的线程关联，以便为处理不同的完成处理程序提供不同的服务质量级别。除了数据参数外，异步操作还必须指示在处理异步操作完成时使用哪个句柄、具体完成处理程序、proactor 和完成事件队列。

整合所有这些完成处理信息的常见策略是应用异步完成令牌模式 (Asynchronous Completion Token) (261)。当发起人在句柄上调用异步操作时，可以将异步完成令牌 (ACT) 传递给异步操作处理器，该处理器可以存储此 ACT 以供以后使用。每个 ACT 包含标识特定操作并指导其后续完成处理的信息。

当异步操作执行完毕时，异步操作处理器会定位其先前存储的该操作的 ACT，并将其与生成的完成事件关联。然后，它将此更新后的完成事件插入到相应的完成事件队列中。最终，运行应用程序事件循环的 proactor 将使用异步事件分解复用器从其完成事件队列中移除完成事件结果和 ACT。然后，proactor 将使用此 ACT 完成其分解复用，并将完成事件结果分派给 ACT 指定的完成处理程序。

- 虽然我们的 Web 服务器是使用 Win32 异步 Socket 操作实现的，但我们应用 Wrapper Facade 模式 (47) 来泛化此类并使其与平台无关。因此，它可以用于异步操作处理器支持的其他类型的 I/O 设备。

以下 Async_Stream 类接口由我们 Web 服务器示例中的 HTTP 处理程序用于调用异步操作：

```
class Async_Stream {
public:
    // Constructor 'zeros out' the data members.
    Async_Stream ();

    // Initialization method.
    void open (Completion_Handler *handler,
               HANDLE handle, Proactor *proactor);

    // Invoke an asynchronous read operation.
    void async_read (void *buf, u_long n_bytes);

    // Invoke an asynchronous write operation.
    void async_write (const void *buf, u_long n_bytes);

private:
    // Cache parameters passed in <open>.
    Completion_Handler *completion_handler_;
    HANDLE handle_;
    Proactor *proactor_;
};





具体的完成处理程序，例如 HTTP 处理程序，可以将自身连同 Async_Stream::async_read() 和 async_write() 方法调用所在的句柄一起传递给 open()：

```cpp
void Async_Stream::open (Completion_Handler *handler,
                         HANDLE handle,
                         Proactor *proactor) {
  completion_handler_ = handler;
  handle_ = handle;
  proactor_ = proactor;

  // Associate handle with <proactor>'s completion
  // port, as shown in implementation activity 4.
  proactor_->register_handle (handle);
}
```

为说明异步完成令牌（ACTs）的用法，请考虑 Async_Stream::async_read() 方法的以下实现。它使用 Win32 ReadFile() 函数异步读取最多 n_bytes 字节，并将其存储在 buf 参数中：

```cpp
void Async_Stream::read (void *buf, u_long n_bytes) {
  u_long bytes_read;

  OVERLAPPED *act = new // Create the ACT.
    Async_Stream_Read_Result (completion_handler_);

  ReadFile (handle_, buf, n_bytes, &bytes_read, act);
}
```

作为指针传递给 ReadFile() 的 ACT 是以下 Async_Stream_Read_Result 类的动态分配实例：

```cpp
class Async_Stream_Read_Result : public Async_Result {
public:
  // Constructor caches the completion handler.
  Async_Stream_Read_Result (
    Completion_Handler *completion_handler) :
    completion_handler_ (completion_handler) { }

  // Adapter that dispatches the <handle_event>
  // hook method on cached completion handler.
  virtual void complete ();

private:
  // Cache a pointer to a completion handler.
  Completion_Handler *completion_handler_;
};
```

该类充当 ACT 和适配器的角色 [GoF95]。它继承自 Async_Result，而 Async_Result 本身继承自 Win32 OVERLAPPED 结构体，如实现活动 2.1（227）所示。ACT 可以作为 lpOverlapped 参数传递给 ReadFile() 异步函数。ReadFile() 将 ACT 转发给 Windows NT 操作系统，操作系统会将其存储以供后续使用。

当异步 ReadFile() 操作完成时，它会生成一个包含调用该操作时接收到的 ACT 的完成事件。当 proactor 的 handle_events() 方法从其完成事件队列中移除此事件时，它会在 Async_Stream_Read_Result 上调用 complete() 方法。此适配器方法随后会分派完成处理程序的 handle_event() 钩子方法以传递该事件，如实现活动 5.4（240）所示。

## 3.2 选择异步操作处理机制

当发起器调用异步操作时，异步操作处理器会在不阻塞发起器控制线程的情况下执行该操作。异步操作处理器提供管理 ACTs 和异步执行操作的机制。它还会在操作完成时生成完成事件，并将事件排入相应的完成事件队列。

某些异步操作处理器允许发起器取消异步操作。但是，仍会生成完成事件。因此，完成处理程序可以正确回收 ACTs 和其他资源。

某些操作环境提供这些异步操作执行和完成事件生成机制，例如 Real-time POSIX [POSIX95] 和 Windows NT [Sohl98]。在这种情况下，实现异步完成处理器参与者只需将现有操作系统 API 映射到实现活动 3.1（232）中描述的异步操作包装器外观（47）接口即可。变体部分描述了在不原生支持此功能的操作系统平台上模拟异步操作处理器的技术。

## 4 定义 proactor 接口

应用程序使用 proactor 的接口来调用事件循环，该循环从完成事件队列中移除完成事件，将其分发到指定的完成处理程序，并调度其关联的钩子方法。proactor 接口通常通过单例 [GoF95] 访问，因为每个应用程序进程通常一个 proactor 就足够了。

Proactor 模式可以使用 Bridge 模式 [GoF95] 来保护应用程序免受复杂且不可移植的完成事件分发和调度机制的影响。proactor 接口对应于 Bridge 模式中的抽象参与者，而平台特定的 proactor 实例在内部通过指针访问，符合 Bridge 模式中的实现层次结构。

我们 Web 服务器中的 proactor 接口定义了一个抽象，用于将句柄与完成端口关联并主动运行应用程序的事件循环：

```cpp
class Proactor {
public:
  // Associate <handle> with the <Proactor>'s
  // completion event queue.
  void register_handle (HANDLE handle);

  // Entry point into the proactive event loop. The
  // <timeout> can bound time waiting for events.
  void handle_events (Time_Value *wait_time = 0);

  // Define a singleton access point.
  static Proactor *instance ();

private:
  // Use the Bridge pattern to hold a pointer to
  // the <Proactor_Implementation>.
  Proactor_Implementation *proactor_impl_;
};
```

proactor 接口还定义一个方法，我们称之为 register_handle()，用于将句柄与 proactor 的完成事件队列关联，如实现活动 5.5（240）中所述。此关联确保异步操作执行完成时生成的完成事件将被插入到特定 proactor 的完成事件队列中。

proactor 接口还定义主入口点方法，我们称之为 handle_events()，应用程序使用它来运行其主动事件循环。7 此方法调用异步事件分发器，该分发器等待完成事件到达其完成事件队列，如在实现活动 3.1（232）中讨论的那样。应用程序可以使用 timeout 参数来限制等待完成事件所花费的时间。因此，如果事件永远不会到达，应用程序无需无限期阻塞。

异步操作处理器将完成事件插入 proactor 的完成事件队列后，异步事件分发器函数返回。此时，proactor 的 handle_events() 方法从队列中移出完成事件，并使用其关联的 ACT 将其分发到异步操作完成处理程序，并调度处理程序的钩子方法。

## 5 实现 proactor 接口。可使用五个子活动来实现 proactor 接口：

### 5.1 开发 proactor 实现层次结构

实现活动 4（235）中所示的 proactor 接口抽象将其所有分发和调度处理委托给 proactor 实现。这在 Bridge 模式 [GoF95] 中充当实现层次结构的角色。这种设计允许透明地实现和配置多种类型的 proactor。例如，可以使用不同类型的异步事件分发器创建具体的 proactor 实现，例如 POSIX aio_suspend() [POSIX95]、或 Win32 GetQueuedCompletionStatus() 或 WaitForMultipleObjects() 函数 [Sol98]。

在我们的示例中，proactor 实现层次结构的基类由 Proactor_Implementation 类定义。我们在此处省略其声明，因为该类的接口基本与实现活动 4（235）中的 Proactor 接口相同。主要区别在于其方法是纯虚函数，因为它构成了具体 proactor 实现层次结构的基础。

### 5.2 选择完成事件队列和异步事件分发器机制

proactor 实现的 handle_events() 方法调用一个异步事件分发器函数，该函数在完成事件队列上等待异步操作处理器插入完成事件。只要队列中有完成事件，该函数就会返回。异步地



事件多路分解器可按其支持的语义类型进行区分，其中包括以下一种：

- **FIFO 多路分解。** 这种异步事件多路分解函数会等待与其完成事件队列关联的任何异步操作对应的完成事件。事件会按插入顺序从队列中移除。

The Win32 `GetQueuedCompletionStatus()` 函数允许事件驱动的主动式应用程序在完成端口上等待指定的应用程序时间量，以便发生任何完成事件。事件按 FIFO 顺序移除 [Soi98]。

- **选择性多路分解。** 这种异步事件多路分解函数会选择性地等待特定的完成事件子集，这些子集在调用函数时必须显式传递。

The POSIX `aio_suspend()` 函数 [POSIX95] 和 The Win32 `WaitForMultipleObjects()` 函数 [Soi98] 接收一个显式指定异步操作的数组参数。它们会挂起调用者，等待应用程序指定的时间量，直到至少一个异步操作完成。

完成事件队列和异步事件多路分解器通常是现有的操作系统机制，Proactor 模式实现者无需自行开发。

`GetQueuedCompletionStatus()`、`aio_suspend()` 和 `WaitForMultipleObjects()` 之间的主要区别在于，后两个函数可以通过数组参数选择性地等待指定的完成事件。反之，`GetQueuedCompletionStatus()` 仅等待其完成端口上排队的下一个完成事件。此外，POSIX `aio_*()` 函数只能多路分解异步 I/O 操作，例如 `aio_read()` 或 `aio_write()`，而 `GetQueuedCompletionStatus()` 和 `WaitForMultipleObjects()` 可以多路分解其他 Win32 异步操作，例如计时器和同步对象。

我们的 Web 服务器使用 Win32 完成端口作为完成事件队列，并使用 GetQueuedCompletionStatus() 函数作为其异步事件多路分解器：

```
BOOL GetQueuedCompletionStatus
(
    HANDLE CompletionPort,
    LPDWORD lpNumberOfBytesTransferred,
    LPDWORD lpCompletionKey,
    LPOVERLAPPED *lpOverlapped,
    DWORD dwMilliseconds
);
```

如实现活动 5.5（240）所示，我们的 proactor 实现的 handle_events() 方法使用此函数从指定的 CompletionPort 出队一个完成事件。传输的字节数作为“out”参数返回。lpOverlapped 参数指向原始异步操作传递的 ACT，例如实现活动 3.1（232）中所示的 Async_Stream::async_read() 方法中的 ReadFile() 调用。

如果端口上没有排队的完成事件结果，该函数会阻塞调用线程，等待与完成端口关联的异步操作完成。当 GetQueuedCompletionStatus() 函数能够出队一个完成事件结果，或 dwMilliseconds 超时过期时，该函数返回。

### 5.3 确定如何将完成事件多路分解到完成处理程序。

将完成事件多路分解到完成处理程序的一种高效且简洁的策略是使用异步完成令牌模式 [261]，如实现活动 3.1（232）中所述。在此策略中，当由发起者调用异步操作时，异步操作处理器会接收用于指导后续完成处理的信息。例如，可以传递一个句柄来标识特定的套接字端点和完成事件队列，并可以传递一个 ACT 来标识特定的完成处理程序。

当异步操作完成时，异步操作处理器会生成相应的完成事件，将其与 ACT 关联，并将更新后的完成事件插入到适当的完成事件队列中。在异步事件多路分解器从其完成事件队列中移除完成事件后，proactor 实现可以使用完成事件的 ACT 在常数 O(1) 时间内将其多路分解到指定的完成处理程序。

- 如实现活动 3.1（232）所示，当在 Async_Stream 上调用 async_read() 或 async_write() 方法时，它们分别创建一个新的 Async_Stream_Read_Result 或 Async_Stream_Write_Result ACT，并将其传递给相应的 Win32 异步操作。当此异步操作完成时，Windows NT 内核会将完成事件排队到原始异步操作调用期间传递的句柄所指定的完成端口上。proactor 使用 ACT 将完成事件多路分解到原始调用中指定的完成处理程序。

### 5.4 确定如何在指定的完成处理程序上分发钩子方法。

在 proactor 的 handle_events() 方法多路分解到完成处理程序后，它必须在完成处理程序上分发适当的钩子方法。执行此分发操作的一种高效策略是将适配器模式 [GoF95] 与异步完成令牌模式 [261] 相结合，如实现活动 3.1（232）末尾所示。

- Async_Stream_Read_Result 是一个适配器，其 complete() 方法可以在其 ACT 状态中缓存的完成处理程序上分发适当的钩子方法：

```
void Async_Stream_Read_Result::complete ()
{
    completion_handler ->handle_event
    (completion_handler ->get_handle (),
     READ_EVENT, *this);
}
```

请注意，handle_event() 分发钩子方法接收一个对调用它的 Async_Stream_Read_Result 对象的引用。这种双重分发交互 [GoF95] 允许完成处理程序访问异步操作结果，例如传输的字节数及其成功或失败状态。

### 5.5 定义具体的 proactor 实现。

proactor 接口持有指向具体 proactor 实现的指针，并将所有方法调用转发给它，如实现活动 4（235）所示。

我们的具体 proactor 实现重写了其从类 Proactor_Implementation 继承的纯虚方法：

```
class Win32_Proactor_Implementation :
    public Proactor_Implementation {
    public:
```

Win32_Proactor_Implementation 构造函数创建完成端口，并将其缓存在 completion_port_ 数据成员中：

```
Win32_Proactor_Implementation:: () {
    completion_port_ = CreateIoCompletionPort
        (INVALID_HANDLE, 0, 0, 0);
}
```

register_handle() 方法将 HANDLE 与完成端口关联：

```
void Win32_Proactor_Implementation::register_handle
    (HANDLE h) {
    CreateIoCompletionPort (h, completion_port_,0,0);
}
```

通过 HANDLE 调用的异步操作产生的所有后续完成事件都将由 Windows NT 操作系统插入到此 proactor 的完成端口中。

下一段代码片段展示了如何实现 handle_events() 方法：

```
void Win32_Proactor_Implementation::handle_events
    (Time_Value *wait_time = 0) {
    u_long num_bytes;
    OVERLAPPED *act;
}
```

此方法首先调用 GetQueuedCompletionStatus() 异步事件多路分解函数，从完成端口出队下一个完成事件：

```
BOOL status = GetQueuedCompletionStatus
    (completion_port_, &num_bytes,
    0, &act,
    wait_time == 0 ? 0 : wait_time->msec ());
```

当此函数返回时，从 Windows NT 操作系统接收到的 ACT 会被向下转换为 Async_Result *：

```
Async_Result *async_result =
    static_cast <Async_Result *> (act);
```

GetQueuedCompletionStatus() 返回的完成事件会更新 async_result 中的完成结果数据成员：

```
async_result->status (status);
if (!status)
    async_result->error (GetLastError ());
else
    async_result->bytes_transferred (num_bytes);
```

proactor 实现的 handle_events() 方法随后在 async_result 适配器上调用 complete() 方法：

```
async_result->complete ();
```

实现活动 5.4（240）说明了 Async_Stream_Read_Result 适配器中的 complete() 方法如何分发到具体完成处理程序的 handle_event() 钩子方法。

最后，proactor 删除 async_result 指针，该指针由异步操作接口方法动态分配，如实现活动 3.1（232）所示。

```
} delete async_result;
```

我们的 proactor 实现的私有部分缓存了其 Windows NT 完成端口的句柄：

```
private:
// Store a HANDLE to a Windows NT completion port.
HANDLE completion_port_;
```

- 6 确定应用程序中的 proactor 数量。许多应用程序可以仅使用一个 Proactor 模式实例来构建。在此情况下，proactor 可以使用单例模式 (GoF95) 实现，如实现活动 4（235）所示。这种设计有助于将事件多路分解和完成事件分发集中到应用程序的单个位置。

不过，在同一应用程序进程中同时运行多个 proactor 可能很有用。例如，不同的 proactor 可以与运行在不同优先级的线程相关联。这种设计为处理异步操作的完成处理程序提供了不同的服务质量级别。

请注意，在 proactor 实例中，完成处理程序仅按线程串行化。因此，多个线程中的多个完成处理程序可以并行运行。此配置可能



如果不同线程中的完成处理程序并发访问共享状态，则需要使用额外的同步机制。互斥量和诸如 Scoped Locking (325) 之类的同步惯用语是合适的。

### 7 实现具体完成处理程序。

具体完成处理程序特化实现活动 2.3 (228) 中描述的完成处理程序接口，以定义应用程序特定功能。实现具体完成处理程序时必须处理三个子活动：

### 7.1 确定具体完成处理程序中维护状态的策略。

具体完成处理程序可能需要维护与特定请求关联的状态信息。例如，操作系统可能会通知服务器，由于发生了传输级流量控制，只有部分文件被异步写入到 Socket。此时，具体完成处理程序必须发送剩余数据，直到文件完全传输或连接变为无效。因此，它必须知道最初指定的是哪个文件、还剩多少字节需要发送，以及上一个请求开始时文件的位置。

### 7.2 选择用句柄配置具体完成处理程序的机制。

具体完成处理程序对句柄执行操作。Reactor (179) 模式实现活动 6.2 中描述的相同两种策略——硬编码和泛型——可以应用于在 Proactor 模式中使用事件处理程序配置处理程序。在两种策略中，包装器外观 (47) 可以封装完成处理程序类使用的句柄。

### 7.3 实现完成处理程序功能。

应用程序开发人员必须决定，当 proactor 调用其相应的钩子方法时，应执行哪些处理动作来实现服务。为了将连接建立功能与后续服务处理分开，具体完成处理程序可以根据 Acceptor-Connector pattern (285) 分为几个类别。特别是，服务处理程序实现应用程序特定服务。相比之下，接受器和连接器分别被动和主动地代表这些服务处理程序建立连接。

### 8 实现发起器。

在许多主动式应用程序中，例如我们的 Web 服务器示例，具体完成处理程序就是发起器。在这种情况下，可以跳过此实现活动。然而，不是完成处理程序的发起器通常用于在应用程序启动阶段发起异步服务处理。

## 示例已解决

我们的 Web 服务器使用 Windows NT 功能，例如重叠 I/O、完成端口和 GetQueuedCompletionStatus()，来实现主动式事件分解。它采用单方法完成处理程序分派接口策略，可以异步处理多个 Web 浏览器服务请求。HTTP 接受器使用 Acceptor-Connector pattern [285] 的变体异步连接并创建 HTTP 处理程序。每个 HTTP 处理程序负责异步接收、处理并回复通过完成事件传送到 Web 服务器 proactor 的 Web 浏览器 GET 请求。此处所示示例使用单个线程来调用异步操作并处理完成事件处理。然而，如 Variants 部分所述，增强此示例以利用多个线程是简单直接的。

Web 服务器的 main() 函数首先执行其初始化活动，例如创建 proactor 单例、Windows NT 完成端口和 HTTP 接受器。此接受器将其被动模式接受器句柄与 proactor 单例的完成端口关联。Web 服务器接下来在其连接处理过程中执行以下场景：

![](img/684ff3675353cc8b1d0fe86cb788627a_276_0.png)

- Web 服务器调用 HTTP 接受器的 `accept()` 方法 (1)。此方法创建一个包含自身作为具体完成处理程序的 ACT。
- 作为发起器角色，HTTP 接受器的 `accept()` 方法随后异步调用 Win32 `AcceptEx()` 操作。它将 ACT 传递给 `AcceptEx()`，连同一个 `HANDLE`，该句柄标识用于接受连接的被动模式套接字端点，以及 Windows NT 在 `AcceptEx()` 完成接受连接时应使用的完成端口，以便将完成事件排队。
- Web 服务器的 `main()` 函数随后调用 proactor 的 (3) `handle_events()` 方法。此方法运行 proactor 的事件循环，该循环调用 `GetQueuedCompletionStatus()` 异步事件分解器。此函数在其完成端口上等待，以便在异步操作执行完毕时由操作系统将完成事件排队。
- 随后，远程 Web 浏览器连接到 Web 服务器 (4)，这导致异步 `AcceptEx()` 操作接受连接并生成一个 `accept` 完成事件。操作系统随后定位此操作的 ACT 并将其与完成事件关联。此时，它将更新的完成事件排队到相应的完成端口 (5)。
- 在应用程序事件循环线程中运行的 `GetQueuedCompletionStatus()` 函数随后从完成端口中取出完成事件。proactor 使用与此完成事件关联的 ACT 在 HTTP 接受器完成处理程序上分派 `handle_event()` 钩子方法 (6)，并将其 `ACCEPT_EVENT` 事件类型传递给它。
- 为处理完成事件，HTTP 接受器创建一个 HTTP 处理程序 (7)，该处理程序将其 I/O 句柄与 proactor 的完成端口关联。此 HTTP 处理程序随后立即调用异步 `ReadFile()` 操作 (8) 以获取 Web 浏览器发送的 GET 请求数据。HTTP 处理程序将自身作为 ACT 中的完成处理程序传递给 `ReadFile()`，连同 I/O 句柄。操作系统使用与此句柄关联的完成端口，在异步 ReadFile() 操作执行完毕时通知 proactor 的 handle_events() 方法。

8. 为简洁起见，在本节其余部分中，我们使用 'Windows NT' 或简称为 'the operating system'，而不是 'asynchronous operation processor'。

- Web 服务器的控制权随后返回到 proactor 的事件循环 (9)，该循环调用 GetQueuedCompletionStatus() 函数以继续等待完成事件。

连接建立并创建 HTTP 处理程序后，以下图示说明了主动式 Web 服务器用于处理 HTTP GET 请求的后续场景：

![](img/684ff3675353cc8b1d0fe86cb788627a_278_0.png)

- Web 浏览器发送 HTTP GET 请求 (1)。
- 前一场景中调用的异步 ReadFile() 操作随后执行完毕，操作系统将读取完成事件排队到完成端口 (2)。此事件随后由 GetQueuedCompletionStatus() 取出，该函数返回到 proactor 的 handle_events() 方法。此方法将完成事件的 ACT 分解到指定的 HTTP 处理程序，并分派处理程序的 handle_event() 钩子方法，传递 READ_EVENT 事件类型 (3)。
- HTTP 处理程序解析请求 (4)。步骤 (2) 到 (4) 根据需要重复，直到整个 GET 请求已异步接收完毕。
- GET 请求完全接收并验证后，HTTP 处理程序将请求的文件内存映射 (5) 并调用异步 WriteFile() 操作以通过连接传输文件数据 (6)。HTTP 处理程序将一个标识自身为完成处理程序的 ACT 传递给 WriteFile()，以便 proactor 在异步 WriteFile() 操作执行完毕后通知它。
- 异步 WriteFile() 操作执行完毕后，操作系统将写入完成事件插入到完成端口。proactor 再次使用 GetQueuedCompletionStatus() 取出完成事件 (7)。它使用关联的 ACT 分解到 HTTP 处理程序，然后分派其 handle_event() 钩子方法 (8) 以处理写入完成事件结果。步骤 (6) 到 (8) 继续异步执行，直到整个文件已传送到 Web 浏览器。

下面我们说明如何使用实现部分中定义的 Completion_Handler 类来编写我们 Web 服务器中的 HTTP 处理程序。

```
class HTTP_Handler : public Completion_Handler {
// Implements HTTP using asynchronous operations.
```

HTTP_Handler 继承自实现活动 2.3 (228) 中定义的 Completion_Handler 基类的 'single-method' 分派接口变体。此设计使 proactor 单例能够在异步 ReadFile() 和 WriteFile() 操作执行完毕时分派其 handle_events() 钩子方法。每个 HTTP_Handler 对象包含以下数据成员：

```
private:
    Cached <Proactor>.
    Proactor *proactor_;
    // Memory-mapped file,
    Mem_Map file_;
    // Socket endpoint, initialized into "async-mode."
    SOCK_Stream *sock_;
    // Hold the HTTP Request while it's being processed.
    HTTP_Request request_;
    // Read/write asynchronous socket I/O.
    Async_Stream;
```

构造函数缓存 HTTP_Handler 使用的 proactor 指针：

```
public:
    HTTP_Handler (Proactor *proactor);
    : proactor_ (proactor) { }
```





当 Web 浏览器连接到 Web 服务器时，HTTP 接收器会调用 HTTP 处理器的以下 open() 方法：

```
virtual void open (SOCK_Stream *sock)
// Initialize state for request.
request_state_ = INCOMPLETE;

// Store pointer to the socket.
sock_ = sock;

// Initialize <Async_Stream>.
stream_open
(this, // This completion handler.
 sock_->handle (), proactor_);

// Start asynchronous read operation on socket.
stream_async_read
(request_buffer (), request_buffer_size ());
}
```

在 open() 中，Async_Stream 使用完成处理程序、句柄和 proactor 进行初始化，以便在异步 Read_File() 和 WriteFile() 操作完成时使用。然后它调用 async_read() 操作并返回到分发它的 proactor。当调用栈展开时，Web 服务器将继续在其 proactor 单例上运行 handle_events() 事件循环方法。

异步 Read_File() 操作完成后，proactor 单例会解复用到 HTTP_Handler 完成处理程序，并分发其随后的 handle_event() 方法：

```
virtual void handle_event
(HANDLE,
 Event_Type event_type,
 const Async_Result &async_result)
{
if (event_type == READ_EVENT)
{
if (request_done
(async_result.bytes_transferred ()))
{
// Didn't get entire request, so start a
// new asynchronous read operation.
stream_async_read (request_buffer (),
request_buffer_size ());
}
else
parse_request ();
}
} // ...
}
```

如果整个请求尚未到达，则会调用另一个异步 ReadFile() 操作，Web 服务器再次返回其事件循环。但是，在从 Web 浏览器接收到完整的 GET 请求后，以下 parse_request() 方法会将请求的文件映射到内存中，并异步将文件数据写入 Web 浏览器：

```
void parse_request () {
    // Switch on the HTTP command type.
    switch (request_.command ()) {

    // Web browser is requesting a file.
    case HTTP_Request::GET:
        // Memory for the requested file.
        file_.map (request_.filename ());
        // Invoke asynchronous write operation.
        stream_.async_write (file_.buffer (),
                             0,
                             file_.buffer_size ());
    // Web browser is storing file at the Web server.
    case HTTP_Request::PUT:
        // ...
    }
}
```

此 parse_request() 的示例实现为了简单和清晰而使用 C++ switch 语句。更具可扩展性的实现可以改用 Command pattern [GoF95] 或 Command Processor pattern [POSA1]。

当异步 WriteFile() 操作完成时，proactor 单例会分发 HTTP_Handler 的 handle_event() 钩子方法：

```
virtual void handle_event
    (HANDLE, Event_Type event_type,
     const Async_Result &asynch_result)
    {
    // ... see READ_EVENT case above ...
    else if ((event_type == WRITE_EVENT)
        && (asynch_result.bytes_transferred ()
            != file_.buffer_size ()))
    {
    // Didn't send entire data, so start
    // another asynchronous write.
    stream_.async_write
        (file_.buffer (), file_.buffer_size ());
    }
    else
    {
    // Success, so free up resources...
    }
}
```

在接收完所有数据后，HTTP 处理器会释放动态分配的资源。

Web 服务器包含一个实现单线程服务器的 main() 函数。该服务器首先调用异步 accept 操作，并在 proactor 单例的 handle_events() 事件循环中等待：

```
// HTTP server port number.
const u_short PORT = 80;

int main () {
  // HTTP server address.
  INET_Addr addr (PORT);

  // Initialize HTTP server endpoint, which associates
  // the <HTTP_Acceptor>'s passive-mode socket handle
  // with the <Proactor> singleton's completion port.
  HTTP_Acceptor acceptor (addr, Proactor::instance ());

  // Invoke an asynchronous <accept> operation to
  // Invoke the Web server processing.
  acceptor.accept ();

  // Event loop processes client connection requests
  // and HTTP requests proactively.
  for (;;)
    Proactor::instance ()->handle_events ();

  /* NOTREACHED */
}
```

当来自 Web 浏览器的服务请求到达并由操作系统转换为指示事件时，proactor 单例会在 HTTP_Acceptor 和 HTTP_Handler 具体事件处理程序上调用事件处理钩子方法，以异步接受连接以及接收和处理日志记录。下面的序列图说明了主动式 Web 服务器的行为。

该图所示的主动式处理模型在多个 HTTP 处理器和 HTTP 接收器同时处理来自远程 Web 浏览器的请求时可以扩展。例如，每个处理器/接收器可以调用并发运行的异步 ReadFile()、WriteFile() 和 AcceptEx() 操作。如果底层异步操作处理器能高效支持异步 I/O 操作，则 Web 服务器的整体性能将相应扩展。

![](img/684ff3675353cc8b1d0fe86cb788627a_283_0.png)

## 变体

### 异步完成处理程序

实现部分描述了用于实现 proactor 的活动，该 proactor 在单个 proactor 事件循环线程中向完成处理程序分发完成事件。当分发具体完成处理程序时，它会借用 proactor 的线程来执行其完成处理。但是，此设计可能会限制具体完成处理程序执行短时同步处理，以避免显著降低应用程序的整体响应能力。

为解决此限制，可以要求所有完成处理程序充当发起者并立即调用长时异步操作，而不是同步执行完成处理。某些操作系统（例如 Windows NT）明确支持异步过程调用（APC）。APC 是在其调用线程上下文中异步执行的函数。调用 APC 时，操作系统会将其排队到线程上下文中。下次线程空闲时（例如在 I/O 操作上阻塞时），它可以运行排队的 APC。

### 并发异步事件解复用器

使用 APC 的一个缺点是它们可能无法有效利用多个 CPU。这是因为每个 APC 都在单个线程上下文中运行。因此，更具可扩展性的策略可能是创建一个共享异步事件解复用器的线程池，以便 proactor 可以并发地解复用和分发完成处理程序。该策略在实现高效异步 I/O 的操作系统平台上尤其具有可扩展性。

例如，Windows NT 完成端口 [Sol98] 针对从多个线程同时通过 GetQueuedCompletionStatus() 访问时的高效运行进行了优化 [HPS99]。具体来说，Windows NT 内核按“后进先出”（LIFO）顺序调度等待完成端口的线程。此 LIFO 协议通过确保等待时间最短的线程首先被调度，从而最大限度地提高 CPU 缓存亲和性 [Mog95]，这是 Fresh Work Before Stale 模式 [Mes96] 的一个示例。

### 共享完成处理程序

发起者可以同时调用多个异步操作，所有这些操作都共享同一个具体完成处理程序 [ARSK00]。但是，为了正确运行，每个共享处理程序可能需要明确确定哪个异步操作已完成。在这种情况下，发起者和 proactor 必须协作，在整个异步处理生命周期中引导操作特定的状态信息。

与实现活动 3.1（232）一样，可以重新应用异步完成令牌模式 [261] 来消除每个异步操作的歧义——发起者可以创建一个异步完成令牌（ACT）来唯一标识每个异步操作。然后它将此发起者 ACT“搭便车”到在异步操作处理器上调用异步操作时传递的 ACT 上。当操作执行完毕并由 proactor 处理时，



'initiator-ACT' 可以原样传递给共享完成处理程序的钩子方法。这个 initiator-ACT 允许具体完成处理程序在接收到异步操作的完成结果后控制其后续处理。

要共享具体完成处理程序，我们首先向 Async_Result 类添加一个 Initiator-ACT 数据成员和一对 set/get 方法：

```
class Async_Result : public OVERLAPPED {
private:
    const void *initiator_act_;
    // ...
public:
    // Set/get initiator's ACT.
    void initiator_act (const void *);
    const void *initiator_act ();
    // ...
};
```

接下来，我们修改 Async_Stream I/O 方法，将 initiator-ACT 与其现有的 ACT“搭便车”传递：

```
int Async_Stream::async_read (void *buf,
                                u_long n_bytes,
                                const void *initiator_act)
{
    u_long bytes_read;
    OVERLAPPED *act = new // Create the ACT.
        Async_Stream_Read_Result (completion_handler_);
    // Set <initiator_act> in existing ACT.
    act->initiator_act (initiator_act);
    ReadFile (handle_, buf, n_bytes, &bytes_read, act);
}
```

最后，我们可以通过 Async_Result 参数在具体事件处理程序的 handle_event() 方法中检索此 initiator-ACT：

```
virtual void handle_event
    (HANDLE, Event_Type event_type,
     const Async_Result &async_result) {
    const void *initiator_act =
        async_result.initiator_act ();
    // ...
}
```

handle_event() 方法可以使用此 initiator_act 来消除其后续处理的歧义。

## 异步操作处理器仿真

许多操作系统平台（包括传统的 UNIX 版本 [MBKQ96] 和 Java 虚拟机 (JVM)）都不向应用程序导出异步操作。然而，可以使用多种技术在这样的平台上仿真异步操作处理器。一种常见的解决方案是采用并发机制来执行操作而不阻塞发起者，例如 Active Object 模式 (369) 或某种线程模型。在实现多线程异步操作处理器时，必须处理三项活动：

- 操作调用。调用操作时，异步操作处理器必须首先将其关联的 ACT 存储在内部表中。这可以使用 Manager 模式 [Som97] 来实现。

- 异步操作执行。接下来，操作将在与调用发起者线程不同的控制线程中执行。一种策略是为每个操作生成一个线程。更具可扩展性的策略是让异步操作处理器使用 Active Object 模式 (369) 的线程池变体来维护一个线程池。该策略要求发起者线程在继续其他计算之前将操作请求入队。

随后，每个操作将被出队并在异步操作处理器内部的线程中执行。例如，要实现异步读取操作，内部线程可以在从套接字或文件句柄读取时阻塞。因此，操作对调用它们的发起者来说似乎是异步执行的，尽管这些操作在异步操作处理器内部的自己的控制线程中阻塞。

- 操作完成处理。当异步操作完成时，异步操作处理器生成一个完成事件，并将其与原始调用期间缓存的相应 ACT 关联。然后，它将更新后的完成事件入队到相应的完成事件队列中。

其他变体。Proactor 模式的几种变体与 Reactor 模式 (179) 的变体相似，例如集成定时器和 I/O 事件的多路分离，以及支持并发的具体完成处理程序。

## 已知用途

### Windows NT 中的完成端口

Windows NT 操作系统提供了高效实现 Proactor 模式的机制 [Sol98]。Windows NT 支持各种异步操作，例如超时、接受新的网络连接、读取和写入文件及套接字，以及通过套接字连接传输整个文件。因此，操作系统本身就是异步操作处理器。操作结果作为完成事件排队在 Windows NT 完成端口上，然后由应用程序提供的 proactor 出队并分发。

### POSIX AIO 异步 I/O 操作系列

在某些实时 POSIX 平台上，Proactor 模式由 aio_*() API 系列实现 [POSIX95]。这些操作系统功能与上面描述的 Windows NT 功能类似。一个区别是，UNIX 信号可用于实现抢先式异步 proactor，其中信号处理程序可以中断应用程序的控制线程。相比之下，Windows NT API 不是抢先式异步的，因为应用程序线程不会被中断。相反，异步完成例程会在明确定义的 Win32 函数点上被回调。

### ACE Proactor 框架

ADAPTIVE 通信环境 (ACE) [Sch97] 提供了一个可移植的面向对象 Proactor 框架，它封装了 Windows NT 上的重叠 I/O 和完成端口机制以及 POSIX 平台上的 aio_*() 异步 I/O API 系列。ACE 提供了一个抽象类 ACE_Proactor，它定义了各种 proactor 实现的通用接口，例如 ACE_Win32_Proactor 和 ACE_POSIX_Proactor。这些 proactor 实现可以使用不同的异步事件多路分离器创建，例如 GetQueuedCompletionStatus() 和 aio_suspend()，分别对应。

### 操作系统设备驱动程序中断处理机制

Proactor 模式常用于增强操作系统内核的结构，这些内核对由异步中断驱动的硬件设备调用 I/O 操作。例如，一个数据包可以从应用程序写入驻留在内核中的设备驱动程序，然后由驱动程序将其传递给异步传输数据的硬件设备。当设备完成传输时，它会生成一个硬件中断，通知设备驱动程序中的相应处理程序。然后设备驱动程序处理中断直到完成，如果应用程序中有更多数据可用，可能会启动另一个异步传输。

## 通过语音邮件发起电话呼叫

Proactor 模式的一个实际应用是：你有一位朋友目前不在电话旁，但她回家后会可靠地回电。因此，你在她的语音信箱上留言，请她回电给你。从 Proactor 模式的角度来看，你是一个发起者，在异步操作处理器——你朋友的语音信箱——上调用一个异步操作，以通知你朋友你打过电话。在等待朋友“回电”的同时，你可以做其他事情，例如重读 POSA2 中的章节。当你朋友听完语音信箱后（这对应于异步操作的完成），她扮演 proactor 角色并回电给你。在与她通话时，你是“处理”她“回调”的完成处理程序。

## 后果

Proactor 模式提供了多种好处：**关注点分离。** Proactor 模式将应用程序无关的异步机制与应用程序特定的功能解耦。应用程序无关的机制变成了可重用组件，它们知道如何多路分离与异步操作关联的完成事件，并分发由具体完成处理程序定义的适当回调方法。同样，具体完成处理程序中的应用程序特定功能知道如何执行特定类型的服务，例如 HTTP 处理。

**可移植性。** Proactor 模式通过允许其接口独立于执行事件多路分离的底层操作系统调用而被重用，从而提高了应用程序的可移植性。这些系统调用检测并报告可能在多个事件源上同时发生的事件。事件源可能包括 I/O 端口、定时器、同步对象、信号等。例如，在实时 POSIX 平台上，异步 I/O 函数由 aio_*() API 系列提供 [POSIX95]。





同样，在 Windows NT 上，完成端口和重叠 I/O 用于实现异步 I/O [MDS96]。

### 并发机制的封装

将 proactor 与异步操作处理器解耦的一个好处是，应用程序可以使用各种并发策略配置 proactor，而不会影响其他应用程序组件和服务。

### 线程与并发的解耦

异步操作处理器代表发起者执行可能耗时较长的操作。因此，应用程序无需生成许多线程来提高并发性。这使得应用程序可以独立于其线程策略来调整其并发策略。例如，Web 服务器可能只希望为每个 CPU 分配一个线程，但可能希望通过异步 I/O 同时为更多客户端提供服务。

### 性能

多线程操作系统使用上下文切换来循环处理多个控制线程。虽然执行上下文切换的时间保持相对恒定，但如果操作系统将上下文切换到空闲线程，则循环大量线程的总时间会显著降低应用程序性能。例如，线程可能会轮询操作系统以获取完成状态，这效率低下。Proactor 模式可以通过仅激活具有待处理事件的逻辑控制线程来避免上下文切换的开销。例如，如果没有待处理的 GET 请求，Web 服务器无需激活 HTTP 处理程序。

### 应用程序同步的简化

只要具体的完成处理程序不生成额外的控制线程，应用程序逻辑就可以几乎不考虑同步问题来编写。具体的完成处理程序可以像它们存在于传统单线程环境中一样来编写。例如，Web 服务器的 HTTP 处理程序可以通过异步操作（如 Windows NT TransmitFile() 函数 [HPS99]）访问磁盘，因此无需生成额外线程。

- 9. 有些较旧的操作系统表现出这种行为，尽管大多数现代操作系统并非如此。

Proactor 模式有以下缺点：

### 适用性受限

如果操作系统原生支持异步操作，Proactor 模式可以最高效地应用。但是，如果操作系统不提供此支持，则可以在 proactor 实现中使用多线程来模拟 Proactor 模式的语义。例如，可以通过分配一个线程池来处理异步操作来实现这一点。但是，这种设计不如原生操作系统支持高效，因为它增加了同步和上下文切换开销，而不一定能增强应用程序级并行性。

### 编程、调试和测试的复杂性

由于操作调用和完成之间在时间和空间上的分离，使用异步机制编程应用程序和更高级别的系统服务很困难。同样，操作不一定受限于在处理序列中明确定义的点运行——它们可能以许多开发者难以理解的非确定性顺序执行。

使用 Proactor 模式编写的应用程序也可能难以调试和测试，因为控制流的反转在 proactor 框架基础设施和应用程序特定处理程序上的方法回调之间来回切换。这增加了在调试器中单步执行框架运行时行为的难度，因为应用程序开发者可能不理解或无法访问 proactor 框架代码。

### 异步运行操作的调度、控制和取消

发起者可能无法控制异步操作处理器执行异步操作的调度顺序。因此，如果可能，异步操作处理器应采用 Strategy 模式 [GoF95]，以允许发起者对异步操作进行优先级排序和取消。但是，制定一种完全可靠且高效的取消所有异步操作的方法很困难，因为异步操作可能在被取消之前就已完成。

## 另请参阅

Proactor 模式与 Observer [GoF95] 和 Publisher-Subscriber [POSA1] 模式相关，在这些模式中，当单个主题发生变化时，所有依赖项都会被通知。但是，在 Proactor 模式中，当来自多个源的完成事件发生时，完成处理程序会自动收到通知。通常，Proactor 模式用于将多个异步传递的完成事件源解复用到其关联的完成处理程序，而观察者或订阅者通常与单个事件源相关联。

Proactor 模式可以被视为同步 Reactor 模式（179）的异步变体。Reactor 模式负责解复用和分发多个事件处理程序，这些处理程序在可以同步调用操作而不阻塞时触发。相比之下，Proactor 模式支持解复用和分发多个完成处理程序，这些处理程序由异步执行的操作的完成触发。

Leader/Followers (447) 和 Half-Sync/Half-Async (423) 是另外两种同步解复用和处理各种类型事件的模式。在支持高效异步 I/O 的平台上，Proactor 模式通常可以比这些模式更高效地实现。但是，Proactor 模式可能更难以实现，因为它有更多参与者，可能需要更多精力来理解。Proactor 的“控制反转”与异步性的结合也可能要求应用程序开发者具有更多经验才能有效地使用和调试它。

Active Object 模式（369）将方法执行与方法调用解耦。Proactor 模式类似，因为异步操作处理器代表发起者异步执行操作。因此，这两种模式都可以用于实现异步操作。在支持高效异步 I/O 的操作系统上，Proactor 模式通常用于替代 Active Object 模式。

Chain of Responsibility [GoF95] 模式将事件处理程序与事件源解耦。Proactor 模式在发起者和完成处理程序的隔离方面类似。但是，在 Chain of Responsibility 模式中，事件源事先不知道将执行哪个处理程序（如果有的话）。在 Proactor 中，发起者对目标完成处理程序拥有完全控制权。可以通过建立一个完成处理程序来结合这两种模式，该处理程序是由外部工厂动态配置的责任链的入口点。

当前的 Java 实现不支持类似 Proactor 的事件处理方案，因为 java.io 不支持异步 I/O。在基本的 Java 实现中，阻塞 I/O 操作甚至可能阻塞整个 Java 虚拟机（JVM）——I/O 操作阻塞当前线程，并且由于多线程可能在用户空间实现，操作系统将运行 JVM 的任务视为阻塞，并调度其他操作系统进程而不是其他 JVM 线程。

更复杂的 Java 实现通过在本机代码级别内部实现异步 I/O 来绕过这个问题——执行阻塞调用的线程被阻塞，但其他线程可以运行。被阻塞的线程随后会被回调，或者可以显式等待阻塞调用返回。但是，应用程序无法直接利用这一点，因为当前的 JDK 库不公开异步 I/O。这将随着下一代 Java I/O 系统的出现而改变，该系统正在开发中，并将作为名为 java.nio 或类似名称的包出现 [JSR51]。

某些编程语言（如 Scheme）支持延续。延续可以在单线程程序中使用，以使一系列函数调用在阻塞时放弃其运行时调用堆栈而不丢失调用堆栈的执行历史。在 Proactor 模式的上下文中，从异步操作调用到随后由其完成处理程序处理的控制间接转移可以建模为延续。

## 致谢

Tim Harrison、Thomas D. Jordan 和 Irfan Pyarali 是 Proactor 模式原始版本的合著者。Irfan 还对此版本提供了有用的评论。感谢 Ralph Johnson 提出了有助于改进该模式的建议，并指出该模式如何与编程语言特性延续相关联。





## 异步完成令牌

异步完成令牌设计模式允许应用程序高效地解复用和处理其对服务调用的异步操作的响应。

别名：主动解复用 [PRS+99]、'魔术Cookie'

### 示例

考虑一个由Web服务器集群组成的大型分布式电子商务系统。这些服务器响应Web浏览器的请求存储和检索各种类型的内容。此类电子商务系统的性能和可靠性对许多企业变得越来越关键。例如，在基于Web的股票交易系统中，当前股票报价以及随后的买入和卖出订单必须高效可靠地传输。因此，必须仔细监控电子商务系统中的Web服务器，以确保它们为用户提供必要的服务质量。自主管理代理可以通过将电子商务系统Web服务器的管理事件传播回管理应用程序来满足这一需求：

![](img/684ff3675353cc8b1d0fe86cb788627a_293_0.png)

系统管理员可以使用这些管理代理、应用程序和事件来监控、可视化和控制电子商务系统中Web服务器的状态和性能 [PSK+97]。

通常，管理应用程序使用发布-订阅模式 [POSA1] 与一个或多个管理代理订阅，以接收各种类型的事件，例如报告Web浏览器与Web服务器建立新连接的事件。当管理代理检测到管理应用程序感兴趣的活动时，它会向管理应用程序发送完成事件，然后由管理应用程序处理这些事件。

然而，在大型电子商务系统中，管理应用程序可能会在许多管理代理上调用订阅操作，请求通知许多不同类型的事件的发生。此外，每种类型的事件可能在管理应用程序中使用专用完成处理程序以不同方式处理。这些处理程序确定应用程序对事件的响应，例如更新显示、将事件记录到数据库，或自动检测性能瓶颈和系统故障。

管理应用程序将其订阅操作与随后的完成事件匹配的一种方法是，为其在管理代理上调用的每个事件订阅操作生成一个单独的线程。每个线程随后会同步阻塞，等待来自其代理的完成事件作为对其原始订阅操作的响应到达。在这种同步设计中，处理管理代理事件响应的完成处理程序可以隐式存储在每个线程的运行时堆栈中。

不幸的是，这种同步多线程设计会带来与Reactor模式（179页）示例部分中描述的相同上下文切换、同步和数据移动性能开销缺点。因此，管理应用程序可以选择异步启动订阅操作。在这种情况下，管理应用程序必须设计为高效且可扩展地将管理代理完成事件解复用到其关联的完成处理程序，从而使管理应用程序在收到代理通知时能够及时响应。

### 上下文

一种事件驱动系统，其中应用程序异步调用服务上的操作，随后处理关联的服务完成事件响应。

### 问题

当客户端应用程序异步调用一个或多个服务上的操作请求时，每个服务都会通过完成事件将其响应返回给应用程序。然后，应用程序必须将此事件解复用到适当的处理程序（例如函数或对象），用于处理完成事件中包含的异步操作响应。为了有效解决此问题，我们必须解决三个制约力：

- 服务可能不知道客户端应用程序异步调用其操作的原始上下文。例如，一个客户端可能为每个操作分配一个单独的线程，而另一个客户端可能在单个线程中处理所有操作。这种缺乏上下文的情况使得服务难以知道其客户端需要哪些信息来解复用和处理完成事件。因此，客户端应用程序而非服务，应负责确定如何将完成事件解复用到指定的处理程序以进行处理。

- 在我们的电子商务系统示例中，管理代理服务不了解，也不应该了解管理应用程序将如何解复用和处理其作为对异步订阅操作的响应从代理接收的各种完成事件。

- 客户端应用程序与服务之间应尽可能减少通信开销，以确定客户端在异步操作执行完成后将如何解复用和处理完成事件。尽量减少通信开销对于延迟受限的客户端应用程序以及通过带宽受限的通信链路与服务交互的应用程序非常重要。

- 在我们的电子商务系统中，管理应用程序和代理服务应具有最少数量的交互，例如一次用于调用异步订阅操作，以及每个完成事件响应一次。此外，用于帮助将完成事件解复用到其处理程序的传输数据，应在操作的输入参数和返回值之外增加最少的额外字节。

- 当服务响应到达客户端应用程序时，应用程序应尽可能花费最少的时间将完成事件解复用到将处理异步操作响应的处理程序。

- 大型电子商务应用程序可能拥有数百台Web服务器和管理代理、数百万个同时的Web浏览器连接以及相应大量的异步订阅操作和完成事件。因此，在大型表中搜索以将完成事件响应与其原始异步操作请求关联，可能会显著降低管理应用程序的性能。

### 解决方案

与客户端启动器在服务上调用的每个异步操作一起，传输标识启动器应如何处理服务响应的信息。当操作完成时，将此信息返回给启动器，以便可以高效地解复用响应，从而允许启动器相应地处理它。

详细来说：对于客户端启动器在服务上调用的每个异步操作，创建一个异步完成令牌（ACT）。ACT包含唯一标识完成处理程序的信息，该处理程序是负责处理操作响应的函数或对象。将此ACT连同操作一起传递给服务，服务持有但不修改ACT。当服务回复启动器时，其响应包含最初发送的ACT。然后，启动器可以使用ACT来识别将处理原始异步操作响应的完成处理程序。

### 结构

四个参与者构成了异步完成令牌模式的结构：

服务提供某种可以异步访问的功能。

管理代理为我们的电子商务系统提供分布式管理和监控服务。

客户端启动器异步调用服务上的操作。它还将这些操作返回的响应解复用到指定的完成处理程序，该处理程序是应用程序中负责处理服务响应的函数或对象。

在我们的电子商务系统中，管理应用程序在管理代理上调用异步操作以订阅各种类型的事件。当它们注册的事件发生时，管理代理随后会异步向管理应用程序发送完成事件响应。管理应用程序中的完成处理程序处理这些完成事件以更新其GUI显示并执行其他操作。

| 类 | 协作者 | 职责 |
|---|---|---|
| 启动器 | 服务, ACT | 异步调用服务上的操作；定义完成处理程序 |
| 服务 | | 提供应用程序功能 |
| 完成处理程序 | | 定义处理异步操作结果的接口 |
| ACT | 完成处理程序 | 标识启动器在对服务调用的异步操作的响应中使用的完成处理程序 |





在我们的电子商务系统中，管理应用程序发起者可以创建异步完成令牌（ACT），它们是指向完成处理程序表的索引，或者仅仅是指向完成处理程序的直接指针。然而，对于管理代理服务来说，ACT 只是一个不透明值，它会将其原样返回给管理应用程序发起者。

以下类图说明了异步完成令牌模式的参与者及其之间的关系：

![](img/684ff3675353cc8b1d0fe86cb788627a_298_0.png)

## 动态

在异步完成令牌模式中会发生以下交互：

- 在对服务调用异步操作之前，发起者创建标识其与该操作关联的完成处理程序的 ACT。
- 在对服务调用操作时，发起者将 ACT 传递给服务。
- 发起者可以在服务执行其异步操作的同时，继续调用其他操作或处理响应。
- 当异步操作完成时，服务会向发起者发送包含原始 ACT 的响应。发起者使用 ACT 进行解复用，以定位到一个完成处理程序，该处理程序在异步操作的响应上执行应用程序特定的处理。

![](img/684ff3675353cc8b1d0fe86cb788627a_299_0.png)

## 实现

实现异步完成令牌模式涉及六项活动。这些活动与发起者、服务和完成处理程序的实现在很大程度上是正交的，后者由其他模式（如 Proxy [GoF95] [POSA1]、Proactor 或 Reactor（179））涵盖。因此，本节主要关注 ACT 的实现、发起者与服务之间交换 ACT 的协议，以及将 ACT 高效解复用到其关联完成处理程序所使用的步骤。

- 1 定义 ACT 的表示形式。ACT 的表示形式对发起者及其完成处理程序应具有意义，但对服务而言应不透明。三种常见的 ACT 表示形式：

  - 指针 ACT。ACT 通常表示为指向编程语言构造的指针，例如 C++ 中指向完成处理程序对象的指针或 Java 中指向完成处理程序对象的引用。例如，在 C++ 中，当发起者对服务发起操作时，它可以创建一个完成处理程序 ACT 对象并将其地址强制转换为 void 指针。然后通过异步操作调用将此指针传递给服务。指针 ACT 主要用于在相对同构的平台（例如指针字节数相同的平台）上在发起者和服务之间传递 ACT。因此，可能需要使用可移植性特性（如 typedef 或宏）来确保在异构分布式系统中指针的统一表示。

  - 对象引用 ACT。为了简化在异构系统中使用 ACT，ACT 可以表示为分布式对象计算中间件中定义的对象引用，例如 CORBA [OMG98c]。CORBA 对象引用提供了一种标准、可移植且可互操作的方式，用于在分布式发起者和服务之间传递 ACT。在从服务接收到对象引用 ACT 后，发起者可以使用 CORBA_narrow() 操作将 ACT 下转换为对其有意义的完成处理程序类型。当然，如果未使用中间件，对象引用可能不是可行的 ACT 表示形式。

  - 索引 ACT。ACT 也可以表示为发起者可访问的完成处理程序表中的索引。当来自服务的响应到达时，发起者只需使用 ACT 索引表并访问相应的完成处理程序。这种表示形式对于不支持对象引用或指针的语言（例如 FORTRAN）特别有用。数据库标识符或内存映射文件中的偏移量可用于将 ACT 与生命周期超出特定进程生命周期的持久完成处理程序关联起来。索引 ACT 还可用于提高发起者的鲁棒性，如实现活动 2（269）中所述。

在定义 ACT 表示形式时，还需要考虑的另一个方面是它为发起者提供解复用到适当完成处理程序的支持。通过使用 Command 或 Adapter [GoF95] 等常见模式，ACT 可以为发起者提供统一接口。然后，具体的 ACT 实现将此接口映射到特定完成处理程序的特定接口，如实现活动 6（271）中所述。

以下抽象类定义了一个 C++ 接口，可用作各种指针 ACT 的基类。它定义了一个纯虚函数 handle_event() 方法，发起者可以使用该方法调度处理异步操作响应的特定完成处理程序：

```
class Completion_Handler_ACT {
public:
virtual void handle_event
(const Completion_Event &event) = 0;
};
```

应用程序开发人员可以通过子类化 Completion_Handler_ACT 并重写其 handle_event() 钩子方法来调用特定完成处理程序，从而定义新类型的完成处理程序。示例已解决部分中展示的电子商务系统说明了这种实现策略。

- 2 选择发起者持有 ACT 的策略。发起者可以异步调用多个服务。支持此行为要求发起者选择以下一种持有 ACT 的策略：

  - 隐式 ACT。在此策略中，ACT 通过简单地将其定义为发起者完成处理程序对象的地址来“隐式”持有。此策略通常与指针 ACT 或对象引用 ACT 一起使用。示例已解决部分说明了隐式 ACT 的使用。隐式 ACT 的优点是时间和空间利用率高效，因为它们只是直接指向关联完成处理程序的内存地址。然而，隐式 ACT 可能不如接下来描述的显式 ACT 策略那样强健或安全。

  - 显式 ACT。在此策略中，发起者在显式数据结构中持有其 ACT，例如使用 Manager 模式 [Som97] 组织的完成处理程序表或活动解复用表 [PRS+99]。此策略非常适合索引 ACT。在发起者中使用显式数据结构来维护 ACT 的两个好处是增强强健性和真实性。例如，如果服务因崩溃或挂起故障未返回响应，则可以在表中定位相应的 ACT 并批量释放。

此外，如果发起者无法信任服务会原样返回原始 ACT，则显式数据结构可以存储其他信息，以验证返回的 ACT 是否确实存在于发起者中。然而，此身份验证检查可能会增加在发起者中定位 ACT 并将其解复用到完成处理程序的开销。

无论使用哪种策略，发起者都有责任在不再需要 ACT 时释放与其关联的任何资源。对象生命周期管理器模式 [LGS99] 是一种强健地管理 ACT 资源删除的有用方法。

- 3 确定如何将 ACT 从发起者传递给服务。发起者可以使用两种策略将 ACT 与异步服务操作请求一起传递：

  - 隐式参数通常存储在以透明方式传递给服务的上下文或环境中。CORBA 上下文参数和 GIOP 服务上下文字段 [OMG98c] 是隐式参数的示例。

  - 显式参数定义在异步操作的签名中。示例已解决部分说明了如何将 ACT 作为显式参数传递给服务操作。

- 4 确定在服务中持有 ACT 的策略。服务在接收到 ACT 后，在执行发起者调用的操作期间必须持有该 ACT。在服务中持有 ACT 有两种一般策略：

  - 如果服务同步执行，则 ACT 可以简单地驻留在服务的运行时堆栈中，而服务正在处理该操作。如果服务在与其发起者不同的线程或进程中运行，则其操作可以同步执行，同时仍向发起者提供异步编程模型 [SV98b]。

  - 如果服务异步处理发起者操作，则可能需要同时处理多个请求。在这种情况下，服务必须在驻留于任何服务运行时堆栈范围之外的数据结构中维护 ACT。可以使用 Manager 模式 [Som97] 来组织此 ACT 集合。

- 5 确定 ACT 可以使用的次数。发起者和服务都可以多次使用同一 ACT：

  - 通常，发起者为每个异步调用传递一个单独的 ACT。但是，发起者可以多次调用服务上的特定同步操作。对于每次调用，它可以指定相同的完成处理程序来处理操作的响应，从而最大限度地降低 ACT 创建和销毁的成本。同样，发起者可以在多个服务实例上调用相同的操作，并指定相同的完成处理程序来处理来自所有实例的返回响应。





- 服务可能只在异步操作的响应中返回一次 ACT。但是，当特定事件发生时，服务也可以使用同一 ACT 发出一系列响应。在这种情况下，来自单个异步操作调用的 ACT 可以多次返回给发起者。

- 在我们的电子商务系统示例中，管理应用程序发起者可以订阅多个代理服务的同一 ACT，并使用它来对这些管理代理的响应进行解复用和分发，例如“连接已建立”完成事件。此外，每个代理可以多次返回此 ACT，例如每当它检测到新连接的建立时。

- 6 确定将 ACT 解复用到完成处理程序钩子方法的发起者策略。发起者负责将异步操作完成事件高效地解复用到其完成处理程序。当异步操作完成时，可以使用两种策略将 ACT 解复用到其关联的完成处理程序：

- 排队的完成事件。在此策略中，ACT 可以由服务放入完成事件队列，或者如果服务是远程的，则由本地服务代理放入。发起者可以随时从完成事件队列中删除 ACT，然后使用 ACT 中封装的信息来控制其后续处理。Windows NT 功能，例如重叠 I/O、完成端口和 GetQueuedCompletionStatus() 函数，使用此策略，如已知用途部分 [SoI98] 中所述。

在从完成事件队列中检索完成事件及其对应的 ACT 后，发起者可以使用 ACT 将其解复用到适当的完成处理程序。此时，它可以分发 ACT 的钩子方法，例如实现活动 1 (267) 中说明的 handle_event() 方法。此钩子方法处理包含异步操作响应的完成事件。Proactor 模式 (215) 中的实现活动 5.2 说明了此策略。

- 回调。在此策略中，发起者将回调函数或对象传递给服务。当异步操作完成时，回调可以由服务或本地服务代理调用。ACT 可以作为参数返回给回调函数或对象，并向下转换以高效地识别用于后续处理的完成处理程序。例如，可以调用 ACT 的 handle_event() 方法并将完成事件传递给它，如上所述。

通常，单个回调处理程序对象可以用于高效地解复用和处理不同类型的完成事件。因此，回调处理程序可以在发起者应用程序中使用单例模式 [GoF95] 来实现。

回调可以异步或同步地传递给发起者。在异步策略中，回调通过中断或信号处理程序 [POSIX95] 调用。因此，发起者无需通过在事件循环中阻塞来显式等待通知。在同步策略中，托管发起者的应用程序通常在反应式或主动式事件循环中等待。当来自服务的响应返回时，它会被分发到适当的回调。

- 我们的电子商务系统示例说明了如何使用指针 ACT 实现同步回调对象策略。我们定义了一个通用回调处理程序类，该类使用实现活动 1 [267] 中定义的 Callback_Handler_ACT。

```
class Callback_Handler {
public:
// Callback method.
virtual void completion_event
(const Completion_Event &event,
Completion_Handler_ACT *act) {
act->handle_event (event);
}
};
```

在对服务调用异步操作时，发起者除了 ACT 之外，还将回调处理程序实例的引用作为参数传递给服务。当异步操作完成时，服务或其本地服务代理会同步分发回调处理程序的 completion_event() 方法，以将完成事件和 ACT 从管理代理服务传递给管理应用程序。

completion_event() 方法随后将其解复用到其接收到的 ACT 上的 handle_event() 钩子方法。随后，该方法对异步操作的响应执行完成处理程序处理。

请注意，上述两种解复用策略都允许发起者高效地处理多种不同类型的完成事件。特别是，ACT 解复用步骤需要常数 O(1) 时间，无论由 Completion_Handler_ACT 的子类表示的完成处理程序数量如何。

在我们的示例场景中，系统管理员将管理应用程序与管理代理结合使用，以显示和记录 Web 浏览器和 Web 服务器之间建立的所有连接。此外，管理应用程序显示和记录每个文件传输，因为 HTTP 1.1 协议可以在单个连接上复用多个 GET 请求 [Mog95]。

我们首先定义一个管理代理，管理应用程序可以使用它来异步订阅完成事件。接下来，我们说明如何定义一个针对我们电子商务系统中发生的完成事件类型定制的具体 ACT。最后，我们实现 main() 函数，将所有这些组件组合起来以创建管理应用程序。

- 管理代理 [GoF95]。此类定义管理应用程序可以订阅的事件类型，以及允许管理应用程序异步订阅管理代理回调的方法：

```
class Management_Agent_Proxy {
public:
    enum Event_Type { NEW_CONNECTIONS, FILE_TRANSFERS };

    void subscribe (Callback_Handler *handler,
                    Event_Type type,
                    Completion_Handler_ACT *act);
    // ...
};
```

此代理类使用半对象加协议 [PLoPD1] 模式实现，该模式定义了一个对象接口，用于封装代理与管理代理之间的协议。当发生特定 Event_Type 的事件时，管理代理会将相应的完成事件返回给 Management_Agent_Proxy。然后，此代理会在 Callback_Handler 上调用 completion_event() 方法。该方法返回管理应用程序最初传递给 subscribe() 的 Completion_Handler_ACT 的指针，如实现活动 6 (271) 中所示。

- 具体 ACT。在我们的电子商务系统中，扮演发起者角色的管理应用程序和管理代理服务交换 Completion_Handler_ACT 子类对象的指针，例如以下 Management_Completion_Handler：

```
class Management_Completion_Handler :
public Completion_Handler_ACT {
private:
Window *window_; // Used to display and
Logger *logger_; // to log completion events.
public:
Management_Completion_Handler (Window *w, Logger *l):
window_ (w), logger_ (l) {}
virtual void handle_event
(const Completion_Event &event) {
window_->update (event);
logger_->update (event);
}
};
```

传递给 Management_Completion_Handler 构造函数的参数标识管理应用程序用于处理完成事件的具体完成处理程序状态。这两个参数缓存在类的内部数据成员中，它们指向数据库记录器和 GUI 窗口，当来自管理代理的完成事件通过 handle_event() 钩子方法到达时，将更新这些窗口和记录器。此钩子方法由 Callback_Handler::completion_event() 方法分发，如实现活动 6 (271) 中所示。

- main() 函数。以下 main() 函数显示管理应用程序如何对管理代理调用异步订阅操作，然后处理



后续连接和文件传输完成事件响应。为简化和优化完成处理程序的解复用与处理，管理应用程序在订阅管理代理时，会将一个指针ACT传递给 Management_Completion_Handler。将此示例推广到适用于多个管理代理和其他类型的完成事件是简单直接的。

```
int main () {
}
```

应用程序首先创建实现活动 6 (271) 中定义的 Callback_Handler 类的单个实例：

```
Callback_Handler callback_handler;
```

此 Callback_Handler 由所有异步订阅操作共享，并用于解复用所有类型的传入完成事件。

接下来，应用程序创建上述描述的 Management_Agent 代理的一个实例：

```
Management_Agent_Proxy agent_proxy = // ...
```

当发生连接和文件传输完成事件时，该代理将回调至 callback_handler。

然后，应用程序创建多个对象来处理日志记录和显示完成处理：

```
Logger database_logger (DATABASE);
Logger console_logger (CONSOLE);
Window main_window (200, 200);
Window topology_window (100, 20);
```

某些完成事件将被记录到数据库，而其他事件则会写入控制台窗口。根据事件类型，可能需要更新不同的图形显示。例如，拓扑窗口可能会显示系统的图标视图。

main() 函数创建两个 Management_Completion_Handler 对象，分别唯一标识处理连接建立和文件传输完成事件的具体完成处理程序：

```
Management_Completion_Handler connection_act
(topology_window, &database_logger);
Management_Completion_Handler file_transfer_act
(&main_window, &console_logger);
```

Management_Completion_Handler 对象使用指向相应 Window 和 Logger 对象的指针进行初始化。当管理应用程序为每种事件类型异步订阅 callback_handler 与 Management_Agent_Proxy 时，会显式传递指向这两个 Management_Completion_Handler 对象的指针ACT：

```
agent_proxy.subscribe (
    callback_handler,
    Management_Agent_Proxy::NEW_CONNECTIONS,
    &connection_act);
agent_proxy.subscribe (
    callback_handler,
    Management_Agent_Proxy::FILE_TRANSFERS,
    &file_transfer_act);
```

请注意，Management_Completion_Handler 对象在发起者的地址空间中以“隐式”方式持有，如实现活动 2 (269) 中所述。

这些订阅完成后，应用程序进入其事件循环，其中所有后续处理均由完成事件的回调驱动。

```
}
run_event_loop ();
```

每当管理代理检测到新连接或文件传输时，它会将关联的完成事件发送到 Management_Agent_Proxy。随后，该代理从完成事件中提取 Management_Completion_Handler ACT，并使用 Callback_Handler 的 completion_event () 方法调度 Management_Completion_Handler 的 handle_events () 钩子方法，以处理每个完成事件。例如，文件传输事件可以在 GUI 窗口上显示并记录到控制台，而新连接建立事件可以在系统拓扑窗口上显示并记录到数据库。

以下序列图说明了管理应用程序中组件之间的关键协作。为简单起见，我们省略了代理、回调处理程序、窗口和日志处理程序的创建，并专注于仅使用一个窗口和一个日志处理程序。

![](img/684ff3675353cc8b1d0fe86cb788627a_309_0.png)

## 变体

服务链ACT。当中间服务也扮演发起者角色，对其他服务发起异步操作以处理原始发起者的操作时，可能会出现服务链。

- 例如，考虑一个向代理发起操作请求的管理应用程序，该代理又向定时器机制发起其他请求。在此场景中，管理应用程序发起者使用了一条服务链。链中除两端外的所有中间服务既是发起者也是服务，因为它们既接收又发起异步操作。

服务链必须决定哪个服务最终响应发起者。此外，如果链中每个服务都使用异步完成令牌模式，则必须考虑与传递、存储和返回ACT相关的四个问题：

- 如果链中没有服务创建新的ACT，则链中的最后一个服务可以直接通知发起者。这种设计可以优化ACT处理，因为它无需“解绕”服务链。

![](img/684ff3675353cc8b1d0fe86cb788627a_310_0.png)

- 如果中间服务不对其发起的异步操作关联任何完成处理，则可以简单地转发其从前一个发起者处接收到的原始ACT。

![](img/684ff3675353cc8b1d0fe86cb788627a_310_1.png)

- 当必须将完成处理与异步操作关联，且中间服务可以确定其发起者的ACT值是唯一时，该服务可以使用发起者ACT值作为索引，进入一个将每个ACT映射到完成处理动作和状态的数据结构：

| | 发起者ACT1 | 发起者ACT2 | ... |
|---|---|---|---|
| 状态1 | 状态2 | ... | |
| 动作1 | ... | ... | |

- 如果中间服务无法假设发起者ACT的唯一性，则原始ACT不能被重复用于引用中间完成处理动作和状态。在这种情况下，中间服务必须创建一个新的ACT，并维护一个存储这些ACT的表，以便在服务链“解绕”时将它们映射回原始ACT。

![](img/684ff3675353cc8b1d0fe86cb788627a_311_0.png)

非不透明ACT。在某些异步完成令牌模式实现中，服务不会将ACT视为纯粹不透明的。例如，Win32 OVERLAPPED结构是非不透明ACT，因为某些字段可以被操作系统内核修改。解决此问题的一个方法是传递包含额外ACT状态的OVERLAPPED结构子类，如Proactor模式中的实现活动1.1 [215] 所示。

同步ACT。ACT也可用于产生同步回调的操作。在这种情况下，ACT并非真正的异步完成令牌，而是一个同步令牌。将ACT用于同步回调操作，提供了一种结构良好的手段，将与操作相关的状态传递给服务。此外，这种方法解耦了并发策略，因此接收ACT的代码可用于同步或异步操作。

## 已知用例

HTTP Cookie。如果Web服务器期望来自Web浏览器的响应，则可以使用异步完成令牌模式。例如，Web服务器可能期望用户传输他们之前通过HTTP GET请求从服务器下载到浏览器的表单中填写的数据。由于HTTP协议的“无会话”设计，且用户无需立即完成表单，因此充当“发起者”角色的Web服务器会将Cookie（即ACT）连同表单一起传输到Web浏览器。此Cookie使服务器能够将用户的响应与其最初的表单请求关联起来。Web浏览器无需解释Cookie，只需将其连同填写完整的表单一起原样返回给Web服务器。

操作系统异步I/O机制。支持异步I/O的操作系统使用异步完成令牌模式。例如，Windows NT 和 POSIX 使用以下技术：

- Windows NT。ACT与句柄、重叠I/O以及Windows NT上的Win32 I/O完成端口配合使用 [Sol98]。创建Win32句柄时，可以使用 CreateIoCompletionPort() 函数将其与完成端口关联。完成端口为内核级服务提供了一个排队完成事件的位置。这些事件随后可由最初发起异步操作的发起者出队并处理。

例如，当发起者通过 ReadFile() 或 WriteFile() 发起异步读写时，可以指定OVERLAPPED结构ACT，这些ACT将在操作完成时排队到完成端口。随后，发起者可以使用 GetQueuedCompletionStatus() 函数出队完成事件，这些事件将原始OVERLAPPED结构作为ACT返回。Proactor模式 (215) 中的实现活动5.5 更详细地说明了此设计。

- POSIX。POSIX异步I/O API [POSIX95] 可以编程为将ACT传递给其异步I/O操作。这可以通过将ACT从 aiocb 结构子类化来实现，然后将其传递给 aio_read() 或 aio_write()。随后，可以通过 aio_suspend() 异步事件解复用函数检索这些ACT，并将其向下转型为相应的完成处理程序。此外，发起者可以指定异步I/O操作的完成事件通过异步UNIX实时信号返回，或通过 sigtimedwait() 或 sigwaitinfo() 函数同步返回。

CORBA解复用。TAO CORBA对象请求代理 [SC99] 使用异步完成令牌模式，在客户端发起者和服务器中高效、可扩展且可预测地解复用各种类型的GIOP请求和响应。





例如，在多线程客户端发起者中，TAO 使用 ACT 将服务器的 GIOP 响应与通过单个复用 TCP/IP 连接到服务器进程发起请求的适当客户端线程关联起来。每个 TAO 客户端请求都携带一个唯一的不透明序列号，即 ACT，表示为 32 位整数。当调用操作时，客户端 TAO ORB 将其序列号分配为内部连接表的索引，该表使用 Leader/Followers 模式 [447] 进行管理。

表中的每个条目都会跟踪正在通过复用连接等待其服务器响应的客户端线程。当服务器回复时，它会返回客户端发送的序列号 ACT。TAO 的客户端 ORB 使用 ACT 索引其连接表，以确定要唤醒并传递回复的哪个客户端线程。

在服务器中，TAO 使用异步完成令牌模式在对象适配器 [SC99] 的各种功能层中提供低开销的解复用。例如，当服务器创建对象引用时，TAO 对象适配器会在其对象键中存储特殊的对象 ID 和 POA ID 值，这些值最终作为包含在对象引用中的 ACT 传递给客户端。

当客户端随请求返回对象键时，TAO 的对象适配器会从 ACT 中提取特殊值，并使用它们直接索引其管理的表。这种所谓的“主动解复用”模式 [PRS+99] 使用 ACT 来确保常数时间 O(1) 查找，无论 POA 中的对象数量或对象适配器中嵌套 POA 的数量如何。

### 电子医学影像系统管理

本模式中描述的管理示例源自华盛顿大学为 Spectrum 项目 [BBC94] 开发的分布式电子医学影像系统。在此系统中，管理应用程序监控医学影像系统中多个分布式组件的性能和状态，包括图像服务器、模态、分层存储管理系统和放射科诊断工作站。管理代理提供异步服务，用于向管理应用程序通知事件，例如连接建立事件和图像传输事件。该系统使用异步完成令牌模式，以便管理应用程序可以高效地将状态与来自管理代理的事件关联起来，这些事件是通过之前接收的异步订阅操作接收到的。

### Jini

Jini 分布式事件规范 [Sun99a] [Sun99b] 中的回传对象是异步完成令牌模式的 Java 示例。当消费者注册到事件源以接收通知时，它可以将回传对象传递给该事件源。该对象是 java.rmi.MarshalledObject，因此不会在事件源中取消封送，而是简单地作为事件通知的一部分“回传”给消费者。

然后，消费者可以使用事件通知的 getRegistrationObject() 方法来检索在消费者注册时传递给事件源的回传对象。因此，消费者可以快速恢复处理事件通知的上下文。当第三方注册消费者以接收事件通知时，这种设计特别有用。

### FedEx 库存跟踪

美国联邦快递邮政服务使用的库存跟踪机制实现了异步完成令牌模式的一个引人入胜的现实示例。FedEx 航空单据包含一个标记为“Your Internal Billing Reference Information (Optional: First 24 characters will appear on invoice)”的部分。

包裹的发件人将此字段用作 ACT。FedEx（服务）会随发票将此 ACT 返回给你（发起人），该发票通知发件人交易已完成。FedEx 故意非常宽松地定义此字段：最多 24 个字符，否则为“未类型化”。因此，发件人可以以多种方式使用此字段。例如，发件人可以使用内部数据库的记录索引填充此字段，或者使用包含“待办事项列表”的文件名，该列表将在收到 FedEx 包裹交付确认后执行。

## 后果

使用异步完成令牌模式有几个**好处**：

### 简化的发起者数据结构

发起者无需维护复杂的数据结构来将服务响应与完成处理程序关联起来。服务返回的 ACT 可以向下转换或重新解释，以传达发起者解复用到其适当完成操作所需的所有信息。

### 高效的状态获取

ACT 在时间上很高效，因为它们不需要对服务响应中返回的数据进行复杂解析。将响应与原始请求关联所需的所有相关信息都可以存储在 ACT 中，或存储在 ACT 引用的对象中。或者，ACT 可以用作操作状态的索引或指针，以实现高效访问，从而消除昂贵的表查找。

### 空间效率

ACT 可以占用极少的数据空间，但仍能为应用程序提供足够的信息，以关联大量状态来处理异步操作完成操作。例如，在 C 和 C++ 中，void 指针 ACT 可以引用发起者应用程序中保存的任意大小的对象。

### 灵活性

用户定义的 ACT 不必继承自接口即可使用服务的 ACT。这允许应用程序将类型更改不希望甚至不可能的对象作为 ACT 传递。ACT 的通用性可用于将任何类型的对象与异步操作关联。例如，当 ACT 实现为 CORBA 对象引用时，它们可以缩小到适当的具体接口。

### 非专制的并发策略

长时间运行的操作可以异步执行，因为可以从 ACT 中高效地恢复操作状态。因此，发起者可以根据应用程序要求是单线程或多线程。相比之下，不提供 ACT 的服务可能会迫使对延迟敏感的发起者在线程中同步执行操作，以正确处理操作完成。

使用异步完成令牌模式时，有几个需要避免的负面影响。

### 内存泄漏

如果发起者将 ACT 用作指向动态分配内存的指针，而服务未能返回 ACT（例如服务崩溃时），则可能导致内存泄漏。如实现活动 2 (269) 中所述，担心这种可能性的发起者应维护单独的 ACT 存储库或表。如果服务失败或损坏 ACT，这些存储库或表可用于显式垃圾回收。

### 身份验证

当异步事件完成时 ACT 返回给发起者，发起者在使用前可能需要对 ACT 进行身份验证。如果无法信任服务器以不透明方式处理 ACT 且可能更改了其值，则此操作是必要的。实现活动 2 (269) 描述了解决此负面影响的策略。

### 应用程序重新映射

如果 ACT 用作指向内存的直接指针，当应用程序的一部分在虚拟内存中重新映射时，可能会发生错误。这种情况可能发生在崩溃后重新启动的持久性应用程序中，也可能发生在从内存映射地址空间分配的对象中。为了防止这些错误，可以将存储库的索引用作 ACT，如实现活动 1 (267) 和 2 (269) 中所述。这些“索引 ACT”提供的额外间接级别可防止重新映射，因为索引在重新映射后仍可保持有效，而指向直接内存的指针可能无效。

## 另请参阅

异步完成令牌模式和备忘录模式 [GoF95] 在参与者方面相似。在备忘录模式中，原发者将备忘录给予管理者，管理者将备忘录视为“不透明”对象。在异步完成令牌模式中，发起者将 ACT 给予服务，服务将 ACT 视为“不透明”对象。

然而，这些模式在动机和适用性方面有所不同。备忘录模式对对象状态进行“快照”，而异步完成令牌模式将状态与异步操作的完成关联起来。另一个区别在于它们的动态。在异步完成令牌模式中，发起者（对应于备忘录模式中的原发者）主动创建 ACT 并将其传递给服务。在备忘录模式中，管理者（在异步完成令牌模式术语中是发起者）请求从原发者处创建备忘录，这是被动的。

## 致谢

Irfan Pyarali 和 Timothy Harrison 是异步完成令牌模式原始版本的合著者。感谢 Paul McKenney 和 Richard Toren 的深刻评论和贡献，以及 Michael Ogg 提供 Jini 已知用途。





## Acceptor-Connector

Acceptor-Connector 设计模式将网络系统中协作对等服务的连接和初始化，与对等服务连接并初始化后执行的处理解耦。

### 示例

考虑一个由大规模分布式系统管理应用程序组成，用于监控和控制卫星星座 [Sch96]。此类管理应用程序通常由多服务、应用级网关组成，用于在连接远程对等主机的传输端点之间路由数据。

![](img/684ff3675353cc8b1d0fe86cb788627a_317_0.png)

对等主机中的每个服务使用网关发送和接收多种类型的数据，包括状态信息、批量数据和控制卫星的命令。对等主机可以分布在局域网和广域网中。

网关使用面向连接的 TCP/IP 协议 [Ste93] 在其对等主机之间传输数据。系统中的每个服务都绑定到特定的传输地址，该地址由一个 IP 主机地址和一个 TCP 端口号组成的元组指定。不同的端口号唯一标识不同类型的服务。

与将服务绑定到特定 TCP/IP 主机/端口元组不同（后者可以在分布式系统生命周期早期选择），预先指定连接建立和服务初始化角色可能为时过早。相反，网关和对等主机中的服务应能灵活更改其连接角色，以支持以下运行时行为：

- 网关中的服务可以主动向远程对等主机中的服务发起连接请求，然后将数据路由到它们。
- 网关中的服务可以被动接受来自对等主机内服务的连接请求，然后通过网关将数据路由到另一个对等主机上的服务。
- 驻留在对等主机中的服务在一种情况下可以是主动连接发起者，在另一种情况下可以是被动连接接受者。
- 在同一网关或对等主机中结合被动和主动连接行为的混合配置也可能出现。

一般来说，支持此类运行时行为所需的固有灵活性要求通信软件允许对等服务的连接建立、初始化和处理优雅地演变并独立变化。

## 上下文

使用面向连接的协议在通过传输端点连接的对等服务之间进行通信的网络系统或应用程序。

## 问题

面向连接的网络系统中的应用程序通常包含大量建立连接和初始化服务的配置代码。此配置代码在很大程度上独立于服务在其连接的传输端点之间交换的数据上执行的处理。因此，将配置代码与服务处理代码紧密耦合是不可取的，因为它无法解决四个力：

- 应该容易更改连接角色以支持不同的应用程序行为，如示例部分所述。连接角色决定应用程序是主动发起还是被动接受连接。相比之下，通信角色决定应用程序在对等配置中扮演客户端、服务器或客户端和服务器的角色。
- 应该容易添加新的服务类型、服务实现和通信协议，而不影响现有的连接建立和服务初始化配置代码。

我们示例中的网关可能需要与运行在 TP4 或 SPX 传输协议而非 TCP 上的目录服务集成。理想情况下，此集成对网关服务本身的实现应几乎没有或没有影响。

- 一般来说，连接建立和服务初始化策略的变化频率低于应用程序实现的通信协议和服务。

FTP、TELNET、HTTP 和 CORBA IIOP 服务都使用不同的应用级通信协议。但是，它们都可以使用相同的连接和初始化机制进行配置。

- 对于大规模网络系统，应该可以通过使用高级操作系统功能（例如异步连接机制）来降低连接建立延迟。

拥有大量对等体的应用程序可能需要异步并发地建立许多连接。高效且可扩展的连接建立对于通过长延迟广域网通信的应用程序（例如我们的网关示例）尤为重要。

## 解决方案

将网络应用程序中对等服务的连接和初始化与这些对等服务在连接并初始化后执行的处理解耦。

详细地说，将应用程序服务封装在对等服务处理程序中。每个服务处理程序实现网络应用程序中端到端服务的一半。使用两个工厂（接受器和连接器）来连接和初始化对等服务处理程序。两个工厂协作，在两个对等服务处理程序及其两个连接的传输端点之间创建完整的关联 [Ste93]，每个端点都由传输句柄封装。

接受器工厂在远程对等服务处理程序发出的连接请求事件 12 到达时，代表关联的对等服务处理程序被动建立连接。同样，

12. 今后，我们将连接请求事件和数据请求事件简称为连接请求和数据请求。

连接器工厂代表对等服务处理程序主动与指定的远程对等服务处理程序建立连接。

建立连接后，接受器和连接器工厂初始化其关联的对等服务处理程序，并将各自的传输句柄传递给它们。然后，对等服务处理程序使用其传输句柄通过连接的传输端点交换数据，执行特定于应用程序的处理。一般来说，服务处理程序在连接并初始化后不再与接受器和连接器工厂交互。

## 结构

Acceptor-Connector 模式中有六个关键参与者：被动模式传输端点是一个工厂，用于监听连接请求的到达，接受这些连接请求，并创建封装新连接传输端点的传输句柄。可以通过读取和写入其关联的传输句柄，通过连接的传输端点交换数据。

| 类 | 协作者 |
| :--- | :--- |
| 传输端点 | |
| 职责 | • 处理服务启动<br>• 处理网络上的数据交换请求和数据接收 |

| 类 | 协作者 |
| :--- | :--- |
| 传输句柄 | 传输端点 |
| 职责 | • 封装传输端点 |

在网关示例中，我们使用套接字句柄来封装传输端点。在这种情况下，被动模式传输端点是绑定到 TCP 端口号和 IP 地址的被动模式套接字句柄 [Ste98]。它创建由数据模式套接字句柄封装的连接传输端点。标准 Socket API 操作，例如 recv() 和 send()，可以使用这些连接的数据模式套接字句柄来读取和写入数据。

服务处理程序定义网络系统中端到端服务的一半。具体的服务处理程序通常在此端到端服务中扮演客户端角色或服务器角色。在对等使用案例中，它甚至可以同时扮演两种角色。服务处理程序提供一个激活钩子方法，用于在其连接到对等服务处理程序后对其进行初始化。此外，服务处理程序包含一个传输句柄，例如数据模式套接字句柄，用于封装传输端点。连接后，服务处理程序可以使用此传输句柄通过其连接的传输端点与对等服务处理程序交换数据。

| 类 | 协作者 |
| :--- | :--- |
| 服务处理程序 | 调度器 <br> 传输端点 |
| 职责 | 实现网络应用程序中端到端服务的一半 |

在我们的示例中，服务处理程序既是网关内也是对等主机内的协作组件，它们通过连接的套接字句柄通过 TCP/IP 进行通信。服务处理程序负责处理监控和控制卫星星座的状态信息、批量数据和命令。

接受器是一个工厂，实现被动建立连接传输端点的策略，并创建和初始化其关联的传输句柄和服务处理程序。接受器提供两个方法（连接初始化和连接完成），在被动模式传输端点的帮助下执行这些步骤。

调用其初始化方法时，接受器将其被动模式传输端点绑定到特定的传输地址，例如 TCP 端口号和 IP 主机地址，该地址被动监听连接请求的到达。

当连接请求到达时，接受器的连接完成方法执行三个步骤：

- 首先，它使用其被动模式传输端点创建连接传输端点，并用传输句柄封装该端点。
- 其次，它创建一个服务处理程序，该处理程序将通过其连接的传输端点处理来自其对等服务处理程序的数据请求。





第三，它将传输句柄存储在其关联的服务处理程序中，并调用服务处理程序的激活钩子方法，这允许服务处理程序完成自身初始化。

连接器是一个工厂，实现主动建立已连接传输端点并初始化其关联传输句柄和服务处理程序的策略。它提供两种方法，连接发起和连接完成，用于执行这些步骤。

连接发起方法接收一个现有的服务处理程序，并与一个接受器为其建立已连接的传输端点。此连接器必须监听特定传输地址上的连接请求到达，如上所述。

将连接器的连接发起方法与其完成方法分离，使连接器能够透明地支持同步和异步连接建立：

- 在同步情况下，发起连接请求的连接器会阻塞其调用者，直到传输端点连接。此时，连接器直接调用服务处理程序的激活钩子方法。

- 在异步情况下，连接请求异步运行，连接器的发起方法立即返回。只有在连接器被通知传输端点已异步完成连接后，连接完成方法才会激活服务处理程序。

| 类 | 协作者 | 类 | 协作者 |
| :--- | :--- | :--- | :--- |
| 接受器 | 服务处理程序 <br> 调度器 <br> 传输端点 | 连接器 | 服务处理程序 <br> 调度器 <br> 传输端点 |
| 职责 | 被动连接并初始化关联的服务处理程序 | 职责 | 主动连接并初始化关联的服务处理程序 |

13. 请注意，Acceptor-Connector 模式中的连接器概念与 [SG96] 中的连接器概念不同。在那里，连接器是软件架构规范概念，表示系统中组件之间的协作。

无论传输端点是同步还是异步连接，接受器和连接器都会在传输端点连接后，通过调用其激活钩子方法来初始化服务处理程序。从这一点开始，服务处理程序通常不再与其接受器和连接器工厂交互。

调度器负责对表示各种类型服务请求（如连接请求和数据请求）的指示事件进行分解。

| 类 | 协作者 |
| :--- | :--- |
| 调度器 | • 接受器<br>• 连接器<br>• 服务处理程序<br>• 传输端点 |
| 职责 | • 注册接受器、连接器和服务处理程序<br>• 对接受器、连接器和服务处理程序进行分解 |

- 对于接受器，调度器对一个或多个封装传输端点的传输句柄上接收到的连接指示事件进行分解。多个接受器可以注册到调度器，调度器会代替它们监听来自对等连接器的连接请求。

- 对于连接器，调度器对响应异步发起的连接而到达的完成事件进行分解。为处理这种情况，连接器会向调度器注册自身以接收这些连接完成事件。随后，调度器运行其事件循环。当完成事件到达时，它会通知相应的连接器。然后，连接器可以调用指定服务处理程序的激活钩子方法，以允许服务处理程序初始化自身。因此，单个调度器和连接器可以代表多个服务处理程序异步发起和完成连接。

请注意，同步连接建立不需要调度器，因为发起连接的线程会阻塞并等待连接完成事件。因此，该线程可以直接激活服务处理程序。

- 服务处理程序可以将其传输句柄注册到调度器，当这些句柄上发生指示事件时，调度器会通知服务处理程序。

通过子类化并实例化上述 Acceptor-Connector 模式的通用参与者，可以构建网络应用程序和服务，以创建以下具体组件。

具体服务处理程序定义端到端服务的应用特定部分。它们由具体接受器或具体连接器激活。具体接受器使用具体服务处理程序、传输端点和这些服务处理程序使用的传输句柄来实例化通用接受器。同样，具体连接器实例化通用连接器。

具体服务处理程序、接受器和连接器也使用特定类型的进程间通信（IPC）机制（如 Sockets [Ste98] 或 TLI [Rag93]）进行实例化。这些 IPC 机制用于创建连接的对等服务处理程序用于交换数据的传输端点和传输句柄。

Acceptor-Connector 模式的类图如下图所示：

![](img/684ff3675353cc8b1d0fe86cb788627a_324_0.png)

## 动态

为了说明 Acceptor-Connector 模式中参与者执行的协作，我们考察三个典型场景：

- 场景 I 展示被动连接建立
- 场景 II 展示同步主动连接建立
- 场景 III 展示异步主动连接建立

### 场景 I：此场景说明接受器和服务处理程序参与者之间的协作，并分为三个阶段：

- **被动模式传输端点初始化阶段。** 扮演被动连接角色的应用程序首先调用接受器的连接初始化方法。该方法初始化一个被动模式传输端点，并将其绑定到传输地址，例如本地主机的 IP 地址和 TCP 端口号。然后，接受器监听此传输地址，以接收来自对等连接器的连接请求。14

接下来，接受器的初始化方法将自身注册到调度器，当来自对等连接器的连接指示事件到达时，调度器会通知接受器。在接受器的初始化方法返回后，应用程序启动调度器的事件循环。该循环等待来自对等连接器的连接请求和其他类型的指示事件到达。

- **服务处理程序初始化阶段。** 当特定传输地址的连接请求到达时，调度器会通知关联的接受器。此接受器使用其被动模式传输端点创建一个新的已连接传输端点，并用传输句柄将其封装。接着，它创建一个新的服务处理程序，将传输句柄存储到服务处理程序中，并调用服务处理程序的激活钩子方法。

此钩子方法执行服务处理程序特定的初始化，例如分配锁、生成线程或与日志服务建立会话。服务处理程序可以选择将自身注册到调度器，当包含数据请求的指示事件到达时，调度器会自动通知处理程序。

- **服务处理阶段。** 传输端点已连接且关联的服务处理程序已初始化后，服务处理阶段开始。在此阶段，可以使用应用级通信协议（如 TELNET、FTP、HTTP 或 CORBA IIOP）通过已连接的传输端点在对等服务处理程序之间交换数据。当所有交换完成后，可以关闭传输端点、传输句柄和服务处理程序，并释放其资源。

![](img/684ff3675353cc8b1d0fe86cb788627a_326_0.png)

连接器可以使用两种常规策略来初始化其服务处理程序：同步和异步。同步服务初始化很有用：

- 如果连接建立延迟非常低，例如通过“环回网络”设备与同一主机上的服务器建立连接

- 如果有多个控制线程可用，并且使用每连接一个线程模型 [Sch97] 同步连接每个服务处理程序很高效，或

- 如果服务必须按固定顺序初始化，并且在所有连接建立之前客户端无法执行有用工作。





异步服务初始化在不同场景下都很有用，例如通过高延迟链路建立连接、使用单线程应用程序，或者初始化大量可以按任意顺序连接的对等方。

## 场景 II：同步连接器场景中参与者之间的协作可分为三个阶段：

- 连接发起阶段。要在服务处理程序及其对等方之间同步建立连接，应用程序可以调用连接器的连接发起方法。使用与服务处理程序关联的传输句柄，该方法通过阻塞应用程序线程直到连接同步完成，主动建立连接。

- 服务处理程序初始化阶段。连接同步完成后，连接发起方法直接调用关联服务处理程序的激活钩子方法。该钩子方法执行服务处理程序特定的初始化。

- 服务处理阶段。服务处理程序初始化后，它使用与其连接的对等服务处理程序交换的数据执行应用程序特定的服务处理。此阶段与由接受器创建和初始化的服务处理程序执行的服务处理阶段类似。

![](img/684ff3675353cc8b1d0fe86cb788627a_327_0.png)

在同步场景中，连接器将连接发起和服务初始化阶段合并为单个阻塞操作。每次调用连接器的连接发起方法，每个线程只建立一个连接。

## 场景 III：异步连接器场景中参与者之间的协作也分为三个阶段：

- 连接发起阶段。要异步连接服务处理程序及其对等服务处理程序，应用程序调用连接器的连接发起方法。与同步场景 II 类似，连接器主动发起连接。

但是，与场景 II 不同的是，连接发起请求异步执行。因此，应用程序线程在等待连接完成时不会阻塞。为了在连接完成时接收通知，连接器将自身和服务处理程序的传输句柄注册到分发器，并将控制权返回给应用程序。

- 服务处理程序初始化阶段。连接异步完成后，分发器通知连接器的连接完成方法。该方法清理为管理挂起连接而分配的任何资源，然后调用服务处理程序的激活钩子方法以执行服务特定的初始化。

- 服务处理阶段。服务处理程序激活后，它使用与其连接的对等服务处理程序交换的数据执行应用程序特定的服务处理。此阶段与场景 I 和 II 中描述的服务处理阶段类似。

请注意下图中场景 III 的连接发起阶段在时间上如何与服务处理程序初始化阶段分离。这种解耦使多个连接发起和完成可以并发进行，从而最大限度地发挥网络和主机固有的并行性。

![](img/684ff3675353cc8b1d0fe86cb788627a_329_0.png)

## 实现

Acceptor-Connector 模式中的参与者可分解为三个层：

- 复用/分发基础设施层组件。该层执行用于分发事件的通用、与应用程序无关的策略。

- 连接管理层组件。该层执行通用、与应用程序无关的连接和初始化服务。

- 应用层组件。该层通过子类化、对象组成和/或参数化类型实例化，对其他两层执行的通用策略进行定制，以创建建立连接、交换数据和执行服务特定处理的具体组件。

我们对 Acceptor-Connector 实现的介绍从复用/分发组件层开始，逐步向上通过连接管理和应用组件层。

- 1 实现复用/分发基础设施组件层：该层处理传输端点上发生的事件，由传输机制和分发机制组成。此实现活动可分为两个子活动：

  - 1.1 选择传输机制。这些机制包括：

    - 被动模式传输端点组件
    - 已连接传输端点组件
    - 传输地址组件
    - 传输句柄组件

  被动模式传输端点是一个工厂，它在公布的传输地址上监听连接请求的到达。当此类请求到达时，被动模式传输端点会创建一个已连接传输端点，并使用传输句柄封装此新端点。应用程序可以使用此传输句柄与其对等已连接传输端点交换数据。传输机制组件通常由底层操作系统平台提供，并可通过包装门面 [47] 访问，如实现活动 3 (311) 所示。

  对于我们的网关示例，我们使用 Sockets API [Ste98] 实现传输机制组件。被动模式传输端点和已连接传输端点分别由被动模式套接字和数据模式套接字实现。传输句柄由套接字句柄实现。传输地址使用 IP 主机地址和 TCP 端口号实现。

  - 1.2 实现分发机制。这些机制由分发器和事件处理程序组件组成。分发器负责将请求与其对应的接受器、连接器和服务处理程序关联。事件处理程序定义事件驱动应用程序的服务提供的事件处理接口。

  要实现分发机制，请遵循 Reactor (179) 或 Proactor (215) 事件复用模式中描述的准则。这些模式分别处理同步和异步事件复用。分发器也可以使用 Active Object 模式 (369) 或 Leader/Followers (447) 线程池作为单独的线程或进程实现。

对于我们的网关示例，我们使用 Reactor 模式 (179) 的组件实现分发器和事件处理程序。这使得在单个控制线程内能够高效地同步复用来自多个源的多种事件类型。分发器（我们按照 Reactor 模式术语将其称为“reactor”）使用响应式模型来复用和分发具体事件处理程序。

我们使用 reactor 单例 [GoF95]，因为整个应用程序进程中只需要一个实例。事件处理程序类（在我们的示例中称为 Event_Handler）实现了 reactor 所需的方法，以便在它们注册的事件发生时通知其服务处理程序、连接器和接受器。因此，要与 reactor 协作，这些组件必须从类 Event_Handler 子类化，如实现活动 2 (299) 所示。

- 2 实现连接管理组件层。该层创建服务处理程序，被动或主动将服务处理程序连接到其远程对等服务处理程序，并在连接后激活服务处理程序。该层中的所有组件都是通用的，并委托给具体 IPC 机制、具体服务处理程序、具体接受器和具体连接器。这些由实现活动 3 (311) 中描述的应用层实例化。连接管理层中有三个主要组件：服务处理程序、接受器和连接器。

  - 2.1 定义通用服务处理程序接口。服务处理程序提供一个通用接口，用于处理由客户端、服务器或对等服务中客户端和服务器双重角色定义的服务。此接口包括用于初始化服务处理程序、执行其定义的服务以及维护其用于通信的 IPC 机制的方法。要创建具体服务处理程序，应用程序必须使用子类化、对象组成或参数化类型实例化来定制此组件。

  应用程序还必须使用封装传输句柄及其对应传输端点的具体 IPC 机制来配置服务处理程序组件。这些 IPC 机制通常作为包装门面 (47) 实现。具体服务处理程序可以使用这些 IPC 机制与其远程对等服务处理程序通信。





在我们的网关示例中，我们定义了一个 Service_Handler 抽象基类，它继承自 Reactor 模式实现活动 1 中定义的 Event_Handler 类 [179]：

```
template <class IPC_STREAM>
//  @param IPC_STREAM is the type of concrete IPC data
//  transfer mechanism.
class Service_Handler : public Event_Handler {
public:
    typedef typename IPC_STREAM::PEER_ADDR Addr;

    // Pure virtual method (defined by a subclass).
    virtual void open () = 0;

    // Access method used by <Acceptor> and <Connector>.
    IPC_STREAM &peer () { return ipc_stream_; }

    // Return the address we are connected to.
    Addr &remote_addr () {
        return ipc_stream_.remote_addr ();
    }

    // Set the <handle> used by this <Service_Handler>.
    void set_handle (HANDLE handle) {
        return ipc_stream_.set_handle (handle);
    }

private:
    // Template 'placeholder' for a concrete IPC
    // mechanism wrapper facade, which encapsulates a
    // data-mode transport endpoint and transport handle.
    IPC_STREAM ipc_stream_;
};
```

这种设计允许 Reactor 调度服务处理器从类 Event_Handler 继承的事件处理方法。此外，Service_Handler 类定义了访问其 IPC 机制的方法，该机制通过参数化类型配置到类中。最后，此类包含一个激活钩子，接受器和连接器可以在建立连接后使用它来初始化 Service_Handler 对象。这个我们称作 open() 的纯虚方法，必须由具体服务处理器重写，以执行服务特定的初始化。

## 2.2 定义通用接受器接口。

接受器组件实现了被动建立连接以及创建和初始化具体服务处理器的通用策略，这些具体服务处理器通过这些连接与对等服务处理器交换数据。接受器还定义了一个初始化方法，应用程序可以调用该方法将其被动模式传输端点地址通告给网络上的其他应用程序。

通用接受器由应用层中的组件进行定制，如实现活动 3（311）所述，以使用指定的 IPC 机制代表特定服务处理器被动建立连接。为了支持这种定制，接受器实现可以使用两种通用策略：多态或参数化类型：

- 多态。在此策略中（如 Structure 部分所示），具体接受器通过从通用接受器派生子类来指定。接受器方法（我们称其为 accept()），负责接受来自远程客户端的连接请求，是一个模板方法 [GoF95]。它执行构成接受器被动连接建立和服务初始化逻辑的通用处理。

此过程各个步骤的行为委托给接受器接口中也声明的钩子方法 [Pree95]。这些钩子方法可以被具体接受器重写，以执行应用程序特定的策略，例如使用特定的具体 IPC 机制被动建立连接。由具体接受器创建的具体服务处理器可以通过工厂方法 [GoF95] 制造，该方法作为接受器 accept() 模板方法的步骤之一被调用。

- 参数化类型。此策略将用于被动连接建立的 IPC 机制封装在包装器外观（47）中，并通过参数化类型将其配置到接受器组件中。与上面概述的多态策略一样，接受器的 accept() 方法是一个模板方法 [GoF95]，其钩子方法委托给配置到接受器中的特定 IPC 机制。用于实例化具体接受器的具体服务处理器类型也可以作为模板参数提供给通用接受器。

使用参数化类型的一个优点是，它们允许与接受器关联的 IPC 连接机制和服务处理器被轻松高效地更改。这种灵活性简化了对具有不同 IPC 机制的平台支持接受器的连接建立代码。它还允许将相同的连接建立和服务初始化代码重用于不同类型的具体服务处理器。

### 继承和参数化类型有以下权衡：

- 参数化类型可能会带来额外的编译和链接时间开销，但通常会编译成更快的代码 [CarEI95]

- 继承可能会由于动态绑定的间接性而带来额外的运行时开销 [HLS97]，但通常编译和链接速度更快

不同的应用程序和应用服务有不同的需求，最好由其中一种策略来满足。

在我们的网关示例中，我们使用参数化类型将接受器与其指定的服务处理器以及用于被动建立连接的具体 IPC 机制进行配置。接受器从 Event_Handler 继承，以接收来自 reactor 单例的事件，该单例在本示例中扮演分发器的角色：

```
template <class SERVICE_HANDLER, class IPC_ACCEPTOR>
// The <SERVICE_HANDLER> is the type of concrete
// service handler created/activated when a
// connection request arrives.
// The <IPC_ACCEPTOR> provides the concrete IPC
// passive connection mechanism.
class Acceptor : public Event_Handler {
public:
typedef typename IPC_ACCEPTOR::PEER_ADDR Addr;
// Constructor initializes <local_addr> transport
// endpoint and register with the <Reactor>.
Acceptor (const Addr &local_addr, Reactor *r);
// Template method that creates, connects,
// and activates <SERVICE_HANDLER>'s.
virtual void accept ();
protected:
// Factory method hook for creation strategy.
virtual SERVICE_HANDLER *make_service_handler ();
// Hook method for connection strategy.
virtual void accept_service_handler
(SERVICE_HANDLER *);
// Hook method for activation strategy.
virtual void activate_service_handler
(SERVICE_HANDLER *);
// Hook method that returns the I/O <HANDLE>.
virtual HANDLE get_handle () const;

// Hook method invoked by <Reactor> when a
// connection request arrives.
virtual void handle_event (HANDLE, Event_Type);

private:
  // Template 'placeholder' for a concrete IPC
  // mechanism that establishes connections passively.
  IPC_ACCEPTOR peer_acceptor;
};
```

Acceptor 模板由 IPC_ACCEPTOR 和 SERVICE_HANDLER 的具体类型参数化。IPC_ACCEPTOR 是接受器用于被动建立由对等连接器发起的连接的具体 IPC 机制的占位符。SERVICE_HANDLER 是处理与其对等连接的服务处理器交换的数据的具体服务处理器的占位符。这两个具体类型均由应用层中的组件提供。

## 2.3 实现通用接受器方法。

应用程序通过调用接受器的初始化方法并传入指定传输地址（例如本地主机的 IP 名称和 TCP 端口号）的参数来初始化接受器。接受器使用此地址监听由对等连接器发起的连接。它将此地址转发到配置到通用接受器中的具体 IPC 连接机制，可以通过接受器的具体接受器子类或参数化类型来实现。然后，此 IPC 连接机制初始化接受器的被动模式传输端点，该端点将其地址通告给有兴趣连接到接受器的远程应用程序。

接受器的被动模式传输端点的行为由用于定制通用外观的具体 IPC 机制类型决定。此 IPC 机制通常通过包装器外观 [47] 访问，例如用于 Sockets [Ste98]、TLI [Rago93]、STREAM 管道 [PR90] 或 Win32 命名管道 [Ric97] 的 ACE 包装器外观 [Sch92]。

接受器的初始化方法还将自身注册到分发器。然后，此分发器执行回调到接受器的“双重分发” [GoF95]，以获取被动模式传输的句柄。




其底层具体 IPC 机制的端点。此句柄允许分发器在对等连接器发送连接请求时通知接受器。

示例中的 Acceptor 类按以下方式实现其构造函数初始化方法：

```
template <class SERVICE_HANDLER, class IPC_ACCEPTOR>
void Acceptor<SERVICE_HANDLER, IPC_ACCEPTOR>::Acceptor
    (const Addr &local_addr, Reactor *reactor)
{
  // Initialize the IPC_ACCEPTOR.
  peer_acceptor_.open (local_addr);

  // Register with <reactor>, which uses <get_handle>
  // to get handle via <double-dispatching>.
  reactor->register_handler (this, ACCEPT_MASK);
}
```

当来自远程对等体的连接请求到达时，分发器会自动回调到接受器的 accept() 模板方法 [GoF95]。此模板方法实现了接受器创建新具体服务处理器、接受连接并激活处理器的策略。接受器实现的细节委托给钩子方法。这些钩子方法代表了可用于执行自定义服务处理器连接和初始化策略的一组操作。

如果使用多态性来指定具体接受器，则钩子方法会被分发到具体接受器子类中相应的实现。当使用参数化类型时，钩子方法会调用用于实例化泛型接受器的模板参数上的相应方法。在这两种情况下，具体接受器都可以透明地修改泛型接受器的策略，而无需更改其 accept() 方法的接口。这种灵活性使得可以设计具体服务处理器，其行为可以与其被动连接和初始化解耦。

网关示例中的 Acceptor 类实现了以下 accept() 方法：

```
template < class SERVICE_HANDLER, class IPC_ACCEPTOR >
void Acceptor<SERVICE_HANDLER, IPC_ACCEPTOR>::accept () {
    // The following methods comprise the core
    // strategies of the accept() template method.

    // Factory method creates a new <SERVICE_HANDLER>.
    SERVICE_HANDLER *service_handler =
    make_service_handler ();

    // Hook method that accepts a connection passively.
    accept_service_handler (service_handler);

    // Hook method that activates the <SERVICE_HANDLER>
    // by invoking its open() activation hook method.
    activate_service_handler (service_handler);
}
```

make_service_handler() 工厂方法 [GoF95] 是泛型接受器模板方法用于创建新具体服务处理器的具体钩子。其连接接受策略由 accept_service_handler() 钩子方法定义。默认情况下，此方法将连接建立委托给 IPC_ACCEPTOR 的 accept() 方法，后者定义了具体的被动 IPC 连接机制。接受器的服务处理器激活策略由 activate_service_handler() 方法定义。具体服务处理器可以使用此方法来初始化自身并选择其并发策略。

在网关示例中，分发器是一个反应器，它通过接受器从 Event_Handler 类继承的 handle_event() 方法间接通知接受器的 accept() 方法。handle_event() 方法是一个适配器 [GoF95]，它将反应器的通用事件处理接口转换为通知接受器 accept() 方法。

当接受器终止时（无论是由于错误还是由于其应用程序进程关闭），分发器会通知接受器释放其动态获取的任何资源。

在网关中，反应器调用接受器的 handle_close() 钩子方法，该方法关闭其被动模式套接字。

## 2.4 定义泛型连接器接口。

连接器组件实现了主动建立连接并初始化处理连接上请求和响应事件的关联服务处理器的通用策略。

连接器包含一个具体服务处理器映射，用于管理挂起异步连接的完成。异步启动连接的服务处理器会被插入到此映射中。这样，它们的分发器和连接器就可以在连接完成后激活这些处理器。

与实现活动 2.2 (300) 中描述的泛型接受器一样，实现活动 3 (311) 中描述的应用层组件会使用特定的具体服务处理器和 IPC 机制来定制泛型连接器。因此，我们必须为定制具体连接器选择策略——多态性或参数化类型。实现活动 2.2 (300) 讨论了这两种策略及其权衡。

与接受器的 accept() 方法一样，连接器的连接启动和完成方法是模板方法 (GoF95)，我们称之为 connect() 和 complete()。这些方法实现了主动建立连接并初始化服务处理器的通用策略。这些策略中的特定步骤委托给钩子方法 [Pree95]。

- 我们为用于实现网关示例的连接器定义了以下接口。它使用 C++ 模板将连接器配置为具体服务处理器和具体 IPC 连接机制。它继承自 Event_Handler 类，以接收来自反应器分发器的异步完成事件通知。

```
template <class SERVICE_HANDLER, class IPC_CONNECTOR>
// The <SERVICE_HANDLER> is the type of concrete
// service handler activated when a connection
// request completes. The <IPC_CONNECTOR> provides
// the concrete IPC active connection mechanism.
class Connector : public Event_Handler {
public:
enum Connection_Mode {
SYNC, // Initiate connection synchronously.
ASYNC // Initiate connection asynchronously.
};

typedef typename IPC_CONNECTOR::PEER_ADDR Addr;

// Initialization method that caches a <Reactor> to
// use for asynchronous notification.
Connector (Reactor *reactor): reactor_ (reactor) { }

// Template method that actively connects a service to
// a <remote_addr>.
void connect (SERVICE_HANDLER *sh,
              const Addr &remote_addr,
              Connection_Mode mode);

protected:
// Hook method for the active connection strategy.
virtual void connect_service_handler
(const Addr &addr, Connection_Mode mode);

// Register the <SERVICE_HANDLER> so that it can be
// activated when the connection completes.
int register_handler (SERVICE_HANDLER *sh,
                      Connection_Mode mode);

// Hook method for the activation strategy.
virtual void activate_service_handler
(SERVICE_HANDLER *sh);

// Template method that activates a <SERVICE_HANDLER>
// whose non-blocking connection completed. This
// method is called by <connect> in the synchronous
// case or by <handle_event> in the asynchronous case.
virtual void complete (HANDLE handle);

private:
// Template 'placeholder' for a concrete IPC
// mechanism that establishes connections actively.
IPC_CONNECTOR connector_;

typedef map<HANDLE, SERVICE_HANDLER*> Connection_Map;
// C++ standard library map that associates <HANDLE>s
// with <SERVICE_HANDLER>s for pending connections.
Connection_Map connection_map_;

// <Reactor> used for asynchronous connection
// completion event notifications.
Reactor *reactor_;

// Inherited from <Event_Handler> to allow the
// <Reactor> to notify the <Connector> when events
// complete asynchronously.
virtual void handle_event (HANDLE, Event_Type);
};
```

Connector 模板由具体的 IPC_CONNECTOR 和 SERVICE_HANDLER 参数化。IPC_CONNECTOR 是连接器用于同步或异步主动建立到远程接受器的连接的具体 IPC 机制。SERVICE_HANDLER 模板参数定义了处理与其连接的对等服务处理器交换数据的服务的一半。这两种具体类型均由应用层组件提供。

## 2.5 实现泛型连接器方法。

连接器的 connect() 方法由应用程序用于启动连接。此模板方法 [GoF95] 允许具体连接器透明地修改主动连接策略，而无需更改连接器的接口或实现。因此，connect() 将其连接策略的各个步骤委托给具体连接器可以重写以执行自定义操作的钩子方法。

当 connect() 代表服务处理器异步建立连接时，连接器会将该处理器插入到一个内部容器中——在我们的示例中是 C++ 标准模板库映射 [Aus98]——用于跟踪挂起的连接。当异步启动的连接完成时，其分发器会通知连接器。连接器使用挂起连接映射来完成与该连接关联的服务处理器的激活。

如果 connect() 同步建立连接，连接器可以直接调用具体服务处理器的激活钩子，而无需调用 complete()。这种快捷方式减少了同步连接建立和服务处理器初始化中不必要的动态资源管理和处理。

下面的代码片段显示了我们 Connector 的 connect() 方法。如果将 Connection_Mode 参数的 SYNC 值传递给此方法，则在连接同步完成后将激活具体服务处理器。相反，可以通过将 Connection_Mode 值 ASYNC 传递给 connect() 方法来异步启动连接：

```
template <class SERVICE_HANDLER, class IPC_CONNECTOR>
void Connector<SERVICE_HANDLER, IPC_CONNECTOR>::connect
    (SERVICE_HANDLER *service_handler,
     const Addr &addr, Connection_Mode mode) {
  // Hook method delegates connection initiation
  connect_service_handler (service_handler, addr, mode);
}
```

模板方法 connect() 将连接的发起委托给其 connect_service_handler() 钩子方法。该方法定义了连接器连接策略的默认实现。该策略使用 IPC_CONNECTOR 模板参数提供的具体 IPC 机制来建立连接，可以是同步的，也可以是异步的。

```cpp
template <class SERVICE_HANDLER, class IPC_CONNECTOR>
void Connector<SERVICE_HANDLER, IPC_CONNECTOR>::connect_service_handler
    (SERVICE_HANDLER *&svc_handler,
     const Addr &addr,
     Connection_Mode mode) {
  try {
    // Concrete IPC_CONNECTOR establishes connection.
    connector_->connect (*svc_handler, addr, mode);

    // Activate if we connect synchronously.
    activate_service_handler (svc_handler);
  } catch (System_Ex &ex) {
    if (ex.status () == EWOULDBLOCK && mode == ASYNC) {
      // Connection did not complete immediately,
      // so register with reactor, which
      // notifies <Connector> when the connection
      // completes.
      reactor_->register_handler (this,
                                  WRITE_MASK);

      // Store <SERVICE_HANDLER *> in map.
      connection_map_[connector_->get_handle ()]
        = svc_handler;
    }
  }
}
```

请注意，如果连接恰好同步完成，connect() 会直接激活具体的服务处理程序。例如，当对端接受器与处于同一主机或进程中时，可能会发生这种情况。

complete() 方法在其发起的连接完成后激活具体的服务处理程序。对于同步发起的连接，如果 connect() 方法直接激活了服务处理程序，则无需调用 complete()。然而，对于异步发起的连接，当连接完成时，complete() 由分发器调用。complete() 方法检查具体服务处理程序的映射，以找到刚刚完成连接的服务处理程序。它将该服务处理程序从映射中移除，并调用其激活钩子方法。此外，complete() 从分发器中注销连接器，以防止其意外尝试通知连接器。

请注意，无论连接是同步建立还是异步建立，或者是主动连接还是被动连接，都会调用服务处理程序的 open() 激活钩子方法。这种一致性使得可以定义具体的服务处理程序，其处理逻辑可以与连接和初始化发生的时间和方式完全解耦。

- 在我们的网关中，当同步发起连接时，与之关联的具体服务处理程序由 Connector 的 connect_service_handler() 方法激活，而不是由其 complete() 方法激活，如上文所述。相反，对于异步连接，反应器会通知 Connector 从 Event_Handler 类继承的 handle_event() 方法。

我们将此方法实现为一个适配器 [GoF95]，它将反应器的事件处理接口转换为将调用转发到连接器的 complete() 方法。然后，complete() 方法调用最近成功完成异步发起连接的具体服务处理程序的激活钩子。

下面所示的 complete() 方法从其内部挂起连接映射中查找并移除已连接的服务处理程序，并将套接字句柄转移到服务处理程序。

```cpp
template <class SERVICE_HANDLER, class IPC_CONNECTOR>
void Connector<SERVICE_HANDLER,
              IPC_CONNECTOR>::complete (HANDLE handle) {
  // Find <service_handler> associated with <handle> in
  // the map of pending connections.
  Connection_Map::iterator i =
    connection_map_.find (handle);

  if (i == connection_map_.end ())
    throw /* ...some type of error... */;

  // We just want the value part of the <key, value>
  // pair in the map.
  SERVICE_HANDLER *svc_handler = (*i).second;

  // Transfer I/O handler to <service_handler>.
  svc_handler->set_handle (handle);

  // Remove handle from <Reactor> and
  // from the pending connection map.
  reactor_->remove_handler (handle, WRITE_MASK);
  connection_map_.erase (i);

  // Connection is complete, so activate handler.
  activate_service_handler (svc_handler);
}
```

请注意，complete() 方法通过调用 activate_service_handler() 方法来初始化服务处理程序。该方法委托给具体服务处理程序 open() 激活钩子方法中指定的初始化策略。

- 3. 实现应用层中的组件。该层定义了 Acceptor-Connector 模式在结构部分中指定的具体服务处理程序、具体接受器和具体连接器。应用层中的组件实例化实现活动 2 (299) 中描述的通用服务处理程序、接受器和连接器组件，以创建自定义的具体组件。

具体服务处理程序定义应用程序的服务。在由多个对等服务处理程序组成的网络系统中实现端到端服务时，Half Object plus Protocol 模式 [Mes95] 可以帮助构建这些服务处理程序的实现。特别是，Half Object plus Protocol 帮助将端到端服务的职责分解为服务处理程序接口以及它们之间协作所使用的协议。

具体服务处理程序还可以定义服务的并发策略。例如，服务处理程序可以继承自事件处理程序，并使用 Reactor 模式 [179] 在单个控制线程中处理来自对端的数据。相反，服务处理程序可以使用 Active Object (369) 或 Monitor Object (399) 模式，在与连接它的接受器所使用的不同控制线程中处理传入数据。

在“示例解决”部分，我们说明如何将多种不同的并发策略灵活地配置到我们网关示例的具体服务处理程序中，而不会影响 Acceptor-Connector 模式的结构或行为。

具体连接器和具体接受器是创建具体服务处理程序的工厂。它们通常从相应的通用类派生，并以应用程序特定的方式实现这些类，可能会重写 accept() 和 connect() 模板方法调用的各种钩子方法 [GoF95]。

指定具体接受器的另一种方法是，使用具体服务处理程序和具体 IPC 被动连接机制对通用接受器进行参数化，如前面的实现活动中讨论过，并在“示例解决”部分中概述。同样，我们可以使用具体服务处理程序和具体 IPC 主动连接机制对通用连接器进行参数化，以指定具体连接器。

应用层中的组件还可以为配置具体服务处理程序、具体连接器和具体接受器提供自定义 IPC 机制。IPC 机制可以根据 Wrapper Facade 模式 [47] 封装在单独的类中。这些包装门面创建并使用传输端点和传输处理程序，以透明地与已连接的对等服务处理程序交换数据。

使用 Wrapper Facade 模式简化了编程，增强了重用性，并通过泛型编程技术实现具体 IPC 机制的整体替换。例如，“示例解决”部分中使用的 SOCK_Connector、SOCK_Acceptor 和 SOCK_Stream 类由 ACE C++ Socket 包装门面库 [Sch92] 提供。

## Example Resolved

在我们的星座管理示例中，对等主机和网关组件使用 Acceptor-Connector 模式来简化其连接建立和服务初始化任务：

- 首先，我们说明如何实现对等主机组件，它们在示例中扮演被动角色。
- 其次，我们说明如何实现网关，它在建立与被动对等主机的连接时扮演主动角色。

通过使用 Acceptor-Connector 模式，我们还可以反转或组合这些角色，而对实现对等主机和网关服务的服务处理程序影响最小。




## 实现对等主机应用程序。

每个对等主机包含 Status_Handler、Bulk_Data_Handler 和 Command_Handler 组件，它们是处理与网关交换的路由消息的具体服务处理程序。

![](img/684ff3675353cc8b1d0fe86cb788627a_345_0.png)

这些具体服务处理程序均继承自实现活动 2.4 (306) 中定义的 Service_Handler 类，从而使它们能够由接受器被动初始化。对于每种具体服务处理程序类型，都有一个对应的具体接受器，用于创建、连接和初始化具体服务处理程序的实例。

为了演示 Acceptor-Connector 模式的灵活性，在我们的示例中，每个具体服务处理程序的 open() 钩子方法都实现了不同的并发策略。例如，当 Status_Handler 被激活时，它在单独的线程中运行，Bulk_Data_Handler 作为单独的进程运行，而 Command_Handler 与解复用连接请求到具体接受器的 Reactor 在同一线程中运行。请注意，更改这些并发策略不会影响 Acceptor 类的实现。

我们首先定义一个名为 Peer_Handler 的类型定义：

```
typedef Service_Handler <SOCK_Stream> Peer_Handler;
```

此类型定义使用 SOCK_Stream 包装器外观 (47) 实例化 Service_Handler 泛型模板类。此包装器外观定义了使用 TCP 在连接的传输端点之间传输数据的具体 IPC 机制。Peer_Handler 类型定义是我们示例中所有后续具体服务处理程序的基础。例如，以下 Status_Handler 类继承自 Peer_Handler，并处理与网关交换的状态数据，例如遥测流：

```
class Status_Handler : public Peer_Handler {
public:
// Performs handler activation.
virtual void open ()
// Make this handler run in a separate thread (note
// that <Thread::spawn> requires a pointer to
// a static method as the thread entry point).
Thread_Manager::instance ()->spawn
(&Status_Handler::svc_run, this);
}
// Static entry point into thread. This method can
// block on the handle_event() call because it
// runs in its own thread.
static void *svc_run (Status_Handler *this_obj) {
for (;;)
this_obj->run ();
// Receive and process status data from Gateway.
virtual void recv (
char buf [BUFSIZ];
peer ().recv (buf, sizeof buf);
}
} // ...
};
```

在我们的示例中，其他具体服务处理程序 Bulk_Data_Handler 和 Command_Handler 也继承自 Peer_Handler。这些类之间的主要差异集中在它们 open() 和 handle_event() 方法的实现中，这些方法根据所选的并发机制而有所不同。

下面显示的 Status_Acceptor、Bulk_Data_Acceptor 和 Command_Acceptor 类型定义是具体接受器工厂的模板实例化，分别用于创建、连接和激活 Status_Handlers、Bulk_Data_Handlers 和 Command_Handlers 具体服务处理程序。

```
// Accept connection requests from the gateway and
// activate a <Status_Handler> to process status data.
typedef Acceptor<Status_Handler, SOCK_Acceptor>
Status_Acceptor;
```

```
// Accept connection requests from a gateway and activate
// a <Bulk_Data_Handler> to process bulk data requests.
typedef Acceptor<Bulk_Data_Handler, SOCK_Acceptor>
Bulk_Data_Acceptor;
```

```
// Accept connection requests from a gateway and
// activate a <Command_Handler> to process commands.
typedef Acceptor<Command_Handler, SOCK_Acceptor>
Command_Acceptor;
```

上述类型定义是通过使用 SOCK_Acceptor 包装器外观 (47) 实例化实现活动 2.2 (300) 中定义的泛型 Acceptor 模板类定义的，这是一种被动建立连接的具体 IPC 机制。16

请注意，C++ 模板和动态绑定的使用允许具体接受器和具体服务处理程序的特定细节灵活更改。特别是，如果 Status_Handlers、Bulk_Data_Handlers 和/或 Command_Handlers 的并发策略发生更改，则无需更改接受器组件。这种设计的灵活性源于 Acceptor-Connector 模式强制实施的关注点分离。特别是，并发策略已被拆分到具体服务处理程序中，而不是与接受器紧密耦合。

主对等主机应用程序函数通过将用于向对等连接器宣传每个服务的 TCP 端口传递给构造函数来初始化具体接受器。每个具体接受器会自动将其自身注册到作为构造函数参数传递的 Reactor 实例中，如实现活动 2.3 (303) 所示。

```
// Main program run on a peer host.
int main () {
// Initialize concrete acceptors to listen for
// connections on their well-known ports.
Status_Acceptor s_acceptor (STATUS_PORT,
Reactor::instance ());

Bulk_Data_Acceptor bd_acceptor (BULK_DATA_PORT,
    Reactor::instance ());

Command_Acceptor c_acceptor (COMMAND_PORT,
    Reactor::instance ());

// Event loop that accepts connection request
// events and processes data from a gateway.
for (;;)
{
    Reactor::instance ()->handle_events ();
} /* NOTREACHED */
```

初始化所有三个具体接受器后，主对等主机应用程序进入一个事件循环，该循环使用 Reactor 单例来检测来自网关的连接请求。当此类请求到达时，Reactor 会通知相应的具体接受器。接受器随后创建相应的具体服务处理程序，将连接接受到处理程序中，并激活处理程序，以便它可以与网关交换路由消息。

## 实现网关应用程序。

上面的 main() 函数说明了如何在我们的卫星星座管理示例中为对等主机应用程序定义具体接受器及其具体服务处理程序。我们现在说明如何实现网关应用程序中使用的具体连接器及其相应的具体服务处理程序。

![](img/684ff3675353cc8b1d0fe86cb788627a_348_0.png)

网关包含多个 Status_Router、Bulk_Data_Router 和 Command_Router 具体服务处理程序的实例，它们将从对等主机源接收的数据路由到一个或多个对等主机目标。这些具体服务处理程序继承自 Service_Handler 类，这使它们能够由连接器主动连接并自动初始化。

具体服务处理程序中的每个 open() 钩子方法都实现了不同的并发策略。这与为对等主机应用程序定义的处理程序类似。与以前一样，对这些并发策略的更改不必影响 Connector 的实现，该实现具有高度的灵活性和可重用性。

我们首先定义一个专用于 TCP/IP 数据传输的具体服务处理程序。我们使用 SOCK_Stream 包装器外观 (47) 封装的相应 IPC 机制来实例化它：

```
typedef Service_Handler <SOCK_Stream> Peer_Router;
```

此类型定义用作网关中所有其他路由服务的基类。例如，Bulk_Data_Router 与对等主机交换批量数据，如下所示：

```
class Bulk_Data_Router : public Peer_Router {
public:
  // Activates router in separate process.
  virtual void open (void = 0) {
    if (fork () == 0) { // In child process.
      // This method can block because it runs in
      // its own process.
      for (;;)
        run ();
    }
    // ...
  }

  // Receive and route bulk data from/to Peers.
  virtual void run () {
    char buf[BUFSIZ];
    peer ().recv (buf, sizeof buf);
    // Routing takes place here...
  }
};
```

与在对等主机应用程序中定义的在其自身线程中运行的 Status_Handler 不同，Bulk_Data_Router 在其自身进程中运行。我们可以定义类似的子类来形成 Status_Router 和 Command_Router。与以前一样，所有这些子类主要在它们的 open() 和 handle_event() 方法中有所不同



实现，它们根据所选择的并发机制而有所不同。

以下类型定义定义了一个专用于 Peer_Routers 的连接器：

```cpp
typedef Connector<Peer_Router, SOCK_Connector> Peer_Connector;
```

此类型定义使用 SOCK_Connector 包装器外观（47）实例化了在实现活动 2.4（306）中定义的 Connector 类。此包装器外观是一种具体的 IPC 机制，主动与远程对等传输端点建立连接。网关应用程序只需要一个具体连接器，因为传递给其 connect() 方法的具体服务处理程序是在具体连接器外部创建和初始化的。因此，网关的具体服务处理程序，例如其 Bulk_Data_Routers 或 Command_Routers，可以统一视为 Peer_Routers。

相比之下，对等主机应用程序为每种具体服务处理程序类型（例如 Bulk_Data_Handler 或 Command_Handler）需要一个具体的接受器，因为必须在具体 Acceptor 的模板实例化签名中预先指定服务处理程序的具体类型。

在网关应用程序的 main 函数中，具体服务处理程序 Status_Router、Bulk_Data_Router 和 Command_Router 由函数 get_peer_addrs() 创建。此函数（其实现我们省略）从配置文件或命名服务中读取对等地址列表。每个对等地址由 IP 主机地址和端口号组成。一旦这些具体服务处理程序初始化完毕，所有连接都通过将 ASYNC 标志传递给具体连接器的 connect() 方法来异步发起。

```cpp
// Obtain a C++ standby library vector of
// <Status_Router>, <Bulk_Data_Router>, and
// <Command_Router>s from a configuration file.
void get_peer_addrs (vector<Peer_Router> &peers);
// The gateway application's main entry point.
int main () {
// Concrete connector that serves as a factory
// for <Peer_Router>s.
Peer_Connector peer_connector (Reactor::instance ());
// A vector of <Peer_Router>s that perform
// the gateway's routing services.
vector<Peer_Router> peers;

// Get vector of peers to connect with.
get_peer_addrs (peers);

// Iterate through all the <Peer_Router>s and
// initiate connections asynchronously.
typedef vector<Peer_Router>::iterator Peer_Iterator;
for (Peer_Iterator peer = peers.begin ();
     peer != peers.end ();
     ++peer)
     {
       peer_connector.connect (*peer,
                               peer->remote_addr (),
                               Peer_Connector::ASYNC);
     }

// Event loop that handles connection indication
// events and returns data from peer hosts.
for (;;)
     Reactor::instance ()->handle_events ();
     /* NOTREACHED */
}
```

所有连接均异步调用，并通过 peer_connector 的 complete() 方法并发完成，反应器在其事件循环的上下文中通过回调进行通知。反应器的事件循环还对 Command_Router 对象的路由事件进行解复用和分发。这些对象与反应器在同一控制线程中运行。相反，Status_Router 和 Bulk_Data_Router 的实例分别在独立的线程和进程中执行。

## 已知用途

- **UNIX 网络超级服务器。** 监督器实现，例如 Inetd [Ste98]、Listen [Rago93] 以及 ACE 框架中的 Service Configurator [JS97b]，使用一个主接受器进程，在一组通信端口上监听连接。例如，在 Inetd 中，每个端口都与一个服务相关联，如标准 Internet 服务 FTP、TELNET、DAYTIME 和 ECHO。接受器进程将 Inetd 超级服务器的功能解耦为两个独立部分：一部分用于建立连接，另一部分用于接收和处理来自对等方的请求。当服务请求到达 Inetd 监控的端口时，它会接受该请求并分发适当的预注册处理程序来执行该服务。

- **CORBA 对象请求代理（ORB）** [OMG98a]。许多 CORBA 实现中的 ORB Core 层使用 Acceptor-Connector 模式，在客户端请求 ORB 服务时被动和主动地初始化连接处理程序。[SC99] 描述了如何使用 Acceptor-Connector 模式来实现 The ACE ORB (TAO) 中的 ORB Core 部分，TAO 是 CORBA 的一个实时实现。

- **Web 浏览器。** Web 浏览器（如 Netscape 和 Internet Explorer）中的 HTML 解析组件使用连接器组件的异步版本，与嵌入在 HTML 页面中的图像关联的服务器建立连接。此模式允许异步发起多个 HTTP 连接。这避免了浏览器主事件循环阻塞的可能性。

- **Ericsson EOS 呼叫中心管理系统。** 该系统使用 Acceptor-Connector 模式，允许应用程序级呼叫中心管理器事件服务器 [SchSu94] 在网络化中心管理系统中主动与被动监督器建立连接。

- **Spectrum 项目。** Spectrum 项目 [BBC94] 的高速医学图像传输子系统使用 Acceptor-Connector 模式来被动建立连接并初始化用于存储大型医学图像的应用程序服务。一旦连接建立，应用程序便会向图像存储发送和接收多兆字节的医学图像。

- **ACE** [Sch97]。Implementation 部分中描述的通用 Service_Handler、Connector 和 Acceptor 组件的实现，作为可重用的 C++ 类提供在 ADAPTIVE Communication Environment (ACE) 并发面向对象网络编程框架中。

- **Java ACE** [JACE99] 是用 Java 实现的 ACE 版本。它提供了 JACE.Connection.SvcHandler、JACE.Connection.Acceptor 和 JACE.Connection.Connector 组件。这些组件分别对应 Acceptor-Connector 模式中的服务处理程序、接受器和连接器参与者。

- **经理和秘书。** Acceptor-Connector 模式的实际实现常见于为经理配备秘书的组织中。一位希望给另一位经理打电话的经理会请她的秘书建立呼叫，而不是亲自拨打。然而，呼叫不是由被叫经理直接接听，而是由 *他的* 秘书接听。一旦连接建立，就会将其转交给经理们。从 Acceptor-Connector 模式的角度来看，发起电话的秘书是连接器，接听电话的秘书是接受器，而两位经理则是对等服务处理程序。

## 后果

Acceptor-Connector 模式提供三个 **好处：**

- **可重用性、可移植性和可扩展性。** Acceptor-Connector 模式将连接和初始化服务处理程序的机制与服务处理程序连接和初始化后执行的服务处理解耦。接受器和连接器中与应用程序无关的机制是可重用组件，它们知道如何建立连接并在连接建立时初始化关联的服务处理程序。同样，服务处理程序知道如何执行特定于应用程序的服务处理。

这种关注点的严格分离是通过将连接和初始化策略与服务处理策略解耦来实现的。因此，每种策略都可以独立演进。连接和初始化策略可以编写一次，放置在类库或框架中，并通过继承、对象组合或模板实例化来重用。因此，相同的连接和初始化代码不需要为每个应用程序重新编写。

相比之下，服务处理程序可能会根据不同的应用程序要求而有所不同。通过将特定类型的服务处理程序参数化到接受器和连接器组件中，这种变化的影响被局限在软件中的少数几个组件上。

- **健壮性。** Acceptor-Connector 模式强烈地将服务处理程序与接受器解耦。这种解码确保被动模式传输端点（即我们网关示例中的 PEER_ACCEPTOR）不会意外地用于读取或写入数据。这种额外的类型安全性消除了在使用弱类型网络编程接口（如 Sockets 或 TLI [SHS95]）进行编程时经常出现的一类错误。

- **效率。** Acceptor-Connector 模式可以在长时延广域网上异步且高效地主动与大量主机建立连接。异步性是 im-



在这种情况下很重要，因为大型网络系统可能有数百或数千台必须连接的主机。

将所有这些对等体连接到网关的一种方法是使用实现部分中描述的同步机制。但是，通过长延迟广域网（如地球同步卫星或跨大西洋光缆）进行3次握手TCP连接的往返延迟，每次握手可能需要几秒钟。在这种情况下，异步连接机制可能表现更好，因为它们可以利用广域网中网络和主机的固有并行性。

The Acceptor-Connector pattern has the following **liabilities**:

**Additional indirection.** The Acceptor-Connector pattern can incur additional indirection compared to using the underlying network programming interfaces directly. However, languages that support parameterized types, such as C++, Ada, or Eiffel, can implement these patterns with no significant overhead when compilers inline the method calls used to implement the patterns.

**Additional complexity.** The Acceptor-Connector pattern may add unnecessary complexity for simple client applications that connect with only one server and perform one service using a single network programming interface. However, the use of generic acceptor and connector wrapper facades may simplify even these applications by shielding developers from tedious, error-prone, and non-portable low-level network programming mechanisms.

### See also

The intent of the Acceptor-Connector pattern is similar to that of the Client-Dispatcher-Server pattern [POSA1] in that both are concerned with the separation of active connection establishment from subsequent service processing. The primary difference is that the Acceptor-Connector pattern addresses passive and active connection establishment and initialization of both synchronous and asynchronous connections. In contrast, the Client-Dispatcher-Server pattern focuses on synchronous connection establishment.

# 4 同步模式

> "我将成为所有耐心的典范。"
> 威廉·莎士比亚

本章介绍了三种模式和一种惯用法，用于简化并发系统中的锁定：Scoped Locking、Strategized Locking、Thread-Safe Interface和Double-Checked Locking Optimization。

开发多线程应用程序比开发顺序程序更困难，因为对象可能被多个线程并发操作，这可能会损坏其内部状态。同步机制（如互斥量或信号量[McK95]）可以帮助确保对象被正确序列化。本章介绍了三种模式和一种惯用法，用于解决与同步并发对象相关的问题。

第一种惯用法和模式涉及锁获取/释放和锁定策略：

- The Scoped Locking C++ idiom (325) ensures that a lock is acquired automatically when control enters a scope and release automatically when control leaves the scope, regardless of the return path from the scope.
- The Strategized Locking design pattern (333) is a specialization of the Strategy pattern [GoF95] that parameterizes the synchronization mechanisms used in a component that protect its critical sections from concurrent access.

When implemented in C++ the Strategized Locking pattern often applies the Scoped Locking idiom. The other two patterns help improve the robustness and efficiency of synchronization mechanisms:

- The Thread-Safe Interface design pattern (345) minimizes locking overhead and ensures that intra-component method calls do not incur 'self-deadlock' by trying to reacquire a lock that a component already holds.
- The Double-Checked Locking Optimization design pattern (353) reduces contention and synchronization overhead whenever critical sections of code must acquire locks in a thread-safe manner only once during program execution.

All four patterns and idioms can be used to enhance the implementations of the patterns presented in Chapter 5, Concurrency Patterns.

Other patterns related to synchronization include Code Locking and Data Locking [McK95], Reader/Writer Locking [McK95] [Lea99a], Object Synchronizer [SPM99], as well as Balking and Guarded Suspension [Lea99a].

### Scoped Locking

The Scoped Locking C++ idiom ensures that a lock is acquired when control enters a scope and released automatically when control leaves the scope, regardless of the return path from the scope.

**Also Known As** Synchronized Block, Resource-Acquisition-is-Initialization [Str97],¹ Guard, Execute Around Object [Hen00]

**Example** Commercial Web servers often maintain a 'hit count' that records how many times each URL is accessed by clients over a period of time. To reduce latency a Web server process maintains the hit counts in a memory-resident component rather than in a disk file. Web server processes are often multi-threaded [HS98] to increase throughput. Public methods in the hit-count component must therefore be serialized to prevent threads from corrupting its internal state when hit counts are updated concurrently. One way to serialize access to a hit-count component is to acquire and release a lock explicitly in each public method. The following C++ example uses the Thread_Mutex defined in the Wrapper Facade pattern [47] to serialize access to critical sections.

```
class Hit_Counter {
public:
// Increment the hit count for a URL <path> name.
bool increment (const string &path) {
// Acquire lock to enter critical section.
lock_.acquire ();
Table_Entry *entry = lookup_or_create (path);
if (entry == 0) {
// Something's gone wrong, so bail out.
lock_.release ();
return false; // Return a 'failure' value.
}
else { // Increment hit count for <path> name.
    entry->increment_hit_count ();
    // Release lock to leave critical section.
    lock_.release ();
    return true;
}
}
// Other public methods omitted...
private:
// lookup the table entry that maintains the hit count
// associated with <path> name, creating the entry if
// it doesn't exist.
Table_Entry *lookup_or_create (const string &path);
// Serialize access to the critical section.
Thread_Mutex lock_;
};
```

Although this code works, the Hit_Counter implementation is unnecessarily hard to develop and maintain. For instance, maintenance programmers may forget to release the lock on some return paths out of the increment() method, such as when modifying its else branch to check for a new failure condition:

```
else if (entry->increment_hit_count () == -1 == FAILURE)
    return false; // Return a 'failure' value.
```

In addition, the implementation is not exception-safe. Thus, lock_ will not be released if a later version of the increment() method throws an exception or calls a helper method that throws an exception [Mue96].

Both of these modifications will cause the increment() method to return without releasing the lock_. If the lock_ is not released, however, the Web server process will hang when other threads block indefinitely while trying to acquire the lock_. Moreover, if these error cases are rare, the problems with this code may not show up during system testing.

### Context
A concurrent application containing shared resources that are manipulated by multiple threads concurrently.

### Problem
Code that should not execute concurrently must be protected by some type of lock that is acquired and released when control enters and leaves a critical section, respectively. If programmers must acquire and release locks explicitly, however, it is hard to ensure that the locks are released in all paths through the code. For example, in C++ control can leave a scope due to a return, break, continue, or goto statement, as well as from an unhandled exception being propagated out of the scope.

### Solution
Define a guard class whose constructor automatically acquires a lock when control enters a scope and whose destructor automatically releases the lock when control leaves the scope. Instantiate instances of the guard class to acquire/release locks in method or block scopes that define critical sections.

### Implementation
The implementation of the Scoped Locking idiom is straightforward.

- 1. Define a guard class that acquires and releases a particular type of lock in its constructor and destructor, respectively. The constructor of the guard class stores a pointer or reference to the lock and then acquires the lock. The destructor of the guard class uses the pointer or reference stored by the constructor to release the lock.

The following class illustrates a guard designed for the Thread_Mutex wrapper facade (47):

```
class Thread_Mutex_Guard {
public:
  // Store a pointer to the lock and acquire the lock.
  Thread_Mutex_Guard (Thread_Mutex &lock)
    : lock_ (lock), owner_ (false)
  {
    lock_->acquire ();

    // Only set to true if <acquire> succeeds.
    owner_ = true;
  }

  // Release the lock when the guard goes out of scope.
  ~Thread_Mutex_Guard () {
    // Only release the lock if it was acquired
    // successfully, i.e., <false> indicates that
    // <acquire> failed..
    if (owner_) lock_->release ();
  }

private:
  Thread_Mutex *lock_; // Pointer to our lock.
  bool owner_; // Is <lock_> held by this object?

  // Disallow copying or assignment.
  Thread_Mutex_Guard (const Thread_Mutex_Guard &);
  void operator= (const Thread_Mutex_Guard &);
};
```





在守卫类实现中，应使用锁的指针，而非锁对象，以防止复制或赋值锁（这是错误的做法，如Wrapper Facade模式[47]中所述）。

此外，添加一个标志（例如上面Thread_Mutex_Guard示例中的owner_标志）很有用，用于指示守卫是否成功获取了锁。如果静态/全局锁被错误使用，该标志还可以指示由“初始化顺序错误”引起的故障[LGS99]。通过在守卫的析构函数中检查此标志，可以避免一种微妙的运行时错误，否则如果锁在未被守卫持有时被释放，就会发生该错误。

- 让临界区与守卫对象的作用域和生命周期对应。为了保护临界区免受并发访问，请对其进行作用域限定（如果尚未完成），并在作用域内作为第一条语句在栈上创建一个守卫对象。守卫类的构造函数会自动获取锁。离开临界区的作用域时，会自动调用守卫的析构函数，从而释放锁。由于C++析构函数的语义，即使从临界区内部抛出C++异常，受保护的锁也会被释放。

- Scoped Locking惯用法解决了我们多线程Web服务器中Hit_Counter类的原始问题：

```
class Hit_Counter {
public:
  // Increment the hit count for a URL <path> name.
  bool increment (const string &path) {
    // Use Scoped Locking to acquire and release
    // the <lock_> automatically.
    Thread_Mutex_Guard (lock_);
    Table_Entry *entry = lookup_or_create (path);
    if (entry == 0)
      return false; // Destructor releases <lock_>
    else {
      // Increment hit count for this <path> name.
      entry->increment_hit_count ();
      return true; // Destructor releases <lock_>
    }
  }
  // Other public methods omitted.
private:
  // Serialize access to the critical section.
  Thread_Mutex lock_;
};
```

在此解决方案中，守卫确保当控制进入和离开increment()方法时，lock_分别被自动获取和释放。

## 变体

### 显式访问器

Implementation部分中描述的Thread_Mutex_Guard接口的一个缺点是，无法在不离开方法或块作用域的情况下显式释放锁。

- 例如，以下代码片段说明了一种情况：锁可能会被释放两次，具体取决于if语句中的条件是否为真：

```
{
  Thread_Mutex_Guard guard (lock);
  // Do some work ...
  if (/* a certain condition holds */)
    lock->release ();
  // Do some more work ...
  // Leave the scope, which releases the lock again.
}
```

为防止这种错误用法，程序员不应直接访问锁。相反，可以在锁的守卫类中定义对底层锁的显式访问器方法：

- 我们按如下方式修订Thread_Mutex_Guard类：

```
class Thread_Mutex_Guard {
public:
  // Store a pointer to the lock and acquire the lock.
  Thread_Mutex_Guard (Thread_Mutex &lock)
    : lock_ (lock), owner_ (false) {
    acquire ();
  }

  void acquire () {
    lock_->acquire ();
    // Only set to <true> if <acquire> succeeds.
    owner_ = true;
  }

  void release () {
    // Only release <lock> if it was acquired
    // successfully and we haven't released it yet!
    if (owner_) {
      owner_ = false;
      lock_->release ();
    }
  }
// Release the lock when the guard goes out of scope.
//-Thread_Mutex_Guard () { release (); }
private:
  Thread_Mutex *lock_; // Pointer to our lock.
  bool owner_; // Is <lock_> held by this object?
}; // ... disallow copying and assignment ...
```

acquire()和release()访问器方法会跟踪锁是否已经被释放，如果是，则不会在守卫的析构函数中释放锁。

- 使用修订后的Thread_Mutex_Guard，我们的代码将正确工作：

```
{
  Thread_Mutex_Guard guard (lock);
  // Do some work ...
  if (/* a certain condition holds */)
    guard.release ();
  // Do some more work ...
} // Leave the scope, lock is not released again.
```

### 策略化作用域锁定

为每种锁定义不同的类型既繁琐又容易出错，而且过度，因为这可能会增加应用程序或组件的内存占用。因此，作用域锁定惯用法的一个常见变体是应用策略化锁定模式[333]的参数化类型或多态版本。

### 已知用途

Booch组件。Booch组件[BV93]是最早用于多线程C++程序的C++类库之一，采用了作用域锁定惯用法。

ACE [Sch97]。作用域锁定惯用法在ADAPTIVE Communication Environment框架中被广泛使用，该框架定义了一个与Implementation和Variants部分中描述的Thread_Mutex_Guard类类似的ACE_Guard实现。

### Threads.h++

Rogue Wave Threads.h++库定义了一组守卫类，这些类是根据ACE作用域锁定设计建模的。

### Java

Java定义了一种称为同步块的编程特性，该特性在该语言中实现了作用域锁定惯用法。Java编译器生成相应的字节码指令块，其中monitorenter和monitorexit括住该块。为了确保锁始终被释放，编译器还生成一个异常处理程序来捕获在同步块中抛出的所有异常[Eng99]。

### 后果

作用域锁定惯用法提供以下优点：

**增强的健壮性。** 应用此惯用法时，当控制进入和离开由C++方法和块作用域定义的临界区时，锁会自动获取和释放。此惯用法通过消除与同步和多线程相关的常见编程错误，提高了并发应用程序的健壮性。

将作用域锁定惯用法应用于并发应用程序和组件有两个**弊端**：

**递归使用时可能发生死锁。** 如果使用作用域锁定惯用法的方法递归调用自身，且锁不是“递归”互斥量，则会发生“自死锁”。线程安全接口模式(345)描述了一种避免此问题的技术。该模式确保仅接口方法应用作用域锁定惯用法，而实现方法不应用它。

**与特定于语言的语义相关的局限性。** 作用域锁定惯用法基于C++语言特性，因此不会与特定于操作系统的系统调用集成。因此，当线程或进程在受保护的临界区内中止或退出时，锁可能不会自动释放。同样，如果调用标准C `longjmp()`函数，锁也不会被正确释放，因为该函数在运行时堆栈展开时不会调用C++对象的析构函数。

对increment()的以下修改将阻止作用域锁定惯用法工作：

```
Thread_Mutex::Guard guard (lock_);
Table_Entry *entry = lookup_or_create (path);
if (entry == 0) {
  // Something's gone wrong, so exit the thread.
  thread_exit ();
  // Destructor will not be called so the
  // <lock_> will not be released!
}
```

因此，通常在组件内中止或退出线程或进程是不合适的。相反，应使用异常处理机制或错误传播模式[Mue96]。

### 过多的编译器警告

作用域锁定惯用法定义了一个在作用域内未显式使用的守卫对象，因为其析构函数会隐式释放锁。不幸的是，当守卫在作用域内定义但未显式使用时，某些C++编译器会打印“语句无效”警告。最好，这些警告会分散注意力；最坏的情况是，它们可能鼓励开发人员禁用某些编译器警告，从而掩盖其他指示代码实际问题的警告。处理此问题的有效方法是定义一个宏，在不生成额外代码的情况下消除警告。

ACE [Sch97]中定义了以下宏：

```
#define UNUSED_ARG(arg) { if (&arg) /* null */; }
```

可以将此宏放在守卫之后，以防止许多C++编译器生成虚假警告：

```
{ // New scope.
  Thread_Mutex_Guard guard (lock_);
  UNUSED_ARG (guard);
  ...
}
```

## 另请参阅

作用域锁定惯用法是更通用的C++惯用法[Str97]和Execute Around Object [Hen00]惯用法的特例，在其中，构造函数获取资源，析构函数在进入和退出作用域时分别释放资源。当这些惯用法应用于并发应用程序时，获取和释放的资源是某种类型的锁。

## 致谢

感谢Brad Appleton对作用域锁定惯用法的评论。





## 策略化锁定

策略化锁定设计模式将同步机制参数化，这些机制保护组件的临界区免受并发访问。

### 示例

实现高性能 Web 服务器的关键组件是文件缓存，它将 URL 路径名映射到内存映射文件或打开的文件句柄 [HS98]。当客户端请求缓存中存在的 URL 时，Web 服务器可以立即将文件内容传输给客户端，而无需通过多个 read() 和 write() 操作访问较慢的二级存储。

可移植高性能文件缓存实现应在多种多线程和单线程操作系统上高效运行。实现这种可移植性的一种方法是开发多个文件缓存类：

```
// A single-threaded file cache implementation.
class File_Cache_ST {
public:
  // Returns a pointer to the memory-mapped file
  // containing the requested URL path name.
  const void *lookup (const char str[]) const {
    // Acquire a read lock (concurrent string access) const
    // if multiple threads are running we're
    // single-threaded.
    const void *file_pointer = 0;

    // ... look up the file in the cache, mapping it
    // into memory if it's not currently in the cache.
    return file_pointer;
  }

private:
  // File cache implementation...
  // No lock required because we are
  // single-threaded.
};
```

```
// A multi-threaded file cache implementation.
class File_Cache_Thread_Mutex {
public:
  // Returns a pointer to the memory-mapped file
  // containing the requested URL path name.
  const void *lookup (const char str[]) const {
    // Acquire a read lock (concurrent string access) const
    // to serialize access to the cache.
    Thread_Mutex::Acquire (read_lock_);

    const void *file_pointer = 0;

    // ... look up the file in the cache, mapping it
    // into memory if it's not currently in the cache.
    return file_pointer;
  }

private:
  // File cache implementation...
  // Synchronization strategy...
  mutable Thread_Mutex read_lock_;
};
```

这两个实现构成了组件家族的一部分，其类仅在同步策略上有所不同。家族中的一个组件--类 File_Cache_ST--实现了无锁的单线程文件缓存。另一个组件--类 File_Cache_Thread_Mutex--实现了一个使用互斥锁来序列化并发访问缓存的多个线程的文件类。然而，维护这些文件缓存组件的单独实现可能很乏味。特别是，未来的增强和修复必须在每个组件的实现中一致地添加。

### 上下文

组件必须在各种不同的并发架构中高效运行的应用程序或系统。

### 问题

在多线程环境中运行的组件必须保护其临界区免受并发客户端访问。在将同步机制与组件功能集成时，必须解决两种制约因素：

- 不同的应用程序可能需要不同的同步策略，例如互斥锁、读写锁或信号量 [McK95]。因此，应能够根据特定应用程序的要求自定义组件的同步机制。

- 在我们的示例中，同步策略是硬编码的。为了在大规模多处理器平台上提高性能，因此必须编写一个新类来支持使用读写锁而不是线程互斥锁的文件缓存实现。然而，将现有文件缓存类定制为支持新的更高效的同步策略是耗时的。

- 添加新增强和错误修复应该很简单。特别是，为了避免'版本偏差'，更改应一致且自动地应用于组件家族中的所有成员。

- 如果存在多个相同基本文件缓存组件的副本，则很可能会发生版本偏差，因为对一个组件的更改可能不一致地应用于其他组件实现。手动应用每个更改也容易出错且不可扩展。

### 解决方案

通过将组件的同步方面参数化为“可插拔”类型。每种类型对象化特定的同步策略，例如互斥锁、读写锁、信号量或“空”锁。将这些可插拔类型的实例定义为组件内包含的对象，组件可以使用这些对象来高效地同步其方法实现。

### 实现

策略化锁定模式可以通过五项活动来实现。

- 1 定义组件接口和实现，无需考虑组件的同步方面。

以下类定义了 File_Cache 接口和实现：

```
class File_Cache {
public:
const void *lookup (const string &path) const;
// ...
private:
// data members and private methods go here...
};
```

- 2 策略化锁定机制。许多组件具有相对简单的同步方面，可以使用常见的锁定策略（例如互斥锁和信号量）来实现。这些同步方面可以使用多态或参数化类型统一地系统化。通常，当锁定策略在运行时才知晓时应使用多态。相反，当锁定策略在编译时已知时应使用参数化类型。与往常一样，权衡在于参数化类型的高效运行时性能与多态的运行时可扩展性潜力之间。

假设应用了作用域锁定惯用法 (325)，锁的策略化涉及两个子活动：

- 2.1 为锁定机制定义抽象接口。要使用替代锁定机制配置组件，这些机制的所有具体实现都必须采用基于多态或参数化类型的抽象接口，用于获取和释放锁的通用签名。

- 多态。在此策略中，定义一个包含动态绑定的 acquire() 和 release() 方法的多态锁对象。从该基类派生所有具体锁并重写其方法以定义具体的锁定策略，如实现活动 5 (339) 中所述。

- 要为我们的文件缓存示例实现多态锁对象，我们首先定义一个带有虚拟 acquire() 和 release() 方法的抽象锁定类：

```
class Lock {
public:
  // Acquire and release the lock.
  virtual void acquire() = 0;
  virtual void release() = 0;

  // ...
};
```

- **参数化锁。** 在此策略中，必须确保所有具体锁都采用相同的签名来获取和释放锁。确保这一点的通常方法是使用包装门面模式 (47) 实现具体锁。

### 2.2 使用作用域锁定惯用法 (325) 定义一个由其同步方面策略化的守卫类。此设计遵循策略模式 [GHJV95]，其中守卫类充当拥有特定锁的上下文，而具体锁提供策略。作用域锁定惯用法可以使用多态或参数化类型来实现。

- **多态。** 在此方法中，将多态锁对象传递给守卫的构造函数，并将此锁对象的实例定义为私有数据成员。要获取和释放其配置的锁，守卫类的实现可以使用实现子活动 2.1 (335) 中定义的多态 Lock 基类的接口。

- 可以如下定义控制多态锁的 Guard 类：

```
class Guard {
public:
  // Store a pointer to the lock and acquire the lock.
  Guard (Lock *slock)
    : lock_ (slock), owner_ (false)
    { lock_->acquire (); owner_ = true; }

  // Release the lock when the guard goes out of scope.
  ~Guard () {
    // Only release lock if it <acquire> succeeded.
    if (owner_) lock_->release ();
  }
}
```



```cpp
private:
    // pointer to the lock we're managing.
    Lock *lock_;
    // Records if the lock was acquired successfully.
    bool owner_;
};
```

- 参数化类型。在此方法中，定义一个由将被自动获取和释放的锁类型参数化的模板守卫类。

- 以下示例展示了一个由 LOCK 模板参数策略化的 Guard 类：

```cpp
template <class LOCK>
class Guard {
public:
    // Store a pointer to the lock and acquire the lock.
    Guard (LOCK &lock) : lock_ (&lock), owner_ (false)
    { lock_->acquire (); owner_ = true; }

    // Release the lock when the guard goes out of scope,
    // but only if <<acquire>> succeeded.
    ~Guard () { if (owner_) lock_->release (); }

private:
    // pointer to the lock we're managing.
    LOCK *lock_;

    // Records if the lock is held by this object.
    bool owner_;

    // ... disallow copying and assignment ...
};
```

- 3 更新组件接口和实现。同步机制被策略化后，组件可以使用这些机制来保护其临界区，要么显式地获取或释放锁，要么使用实现活动 2.2（336）中定义的守卫类。后一种方法遵循作用域锁定习惯法（325）。根据所使用的是多态类型策略还是参数化类型策略，锁可以作为构造函数中的参数传递给组件，也可以通过向组件声明添加锁模板参数来传递。无论哪种情况，传递给组件的锁都必须遵循守卫类所期望的签名，如实现活动 2.2（336）中所述。

我们的文件缓存组件的这个版本接收一个多态锁参数：

```cpp
class File_Cache {
public:
  // Constructor.
  File_Cache (Lock &l): lock_ (l) { }

  // A method.
  void *lookup (const string &path) const {
    // Use the Scoped Locking idiom to acquire
    // and release the <lock> automatically.
    Guard guard (*lock_);
    // Implement the <lookup> method.
  }

  // ...
private:
  // The polymorphic strategized locking object.
  mutable Lock *lock_;
  // Other data members and methods go here...
};
```

同样，我们可以定义文件缓存的模板化版本：

```cpp
template <class LOCK>
class File_Cache {
public:
  // A method.
  const void *lookup (const string &path) const {
    // Use the Scoped Locking idiom to acquire
    // and release the <lock> automatically.
    Guard<LOCK> guard (lock_);
    // Implement the <lookup> method.
  }

  // ...
private:
  // The parameterized type strategized locking object.
  mutable LOCK lock_;
  // Other data members and methods go here...
};
```

如果 C++ 编译器支持默认模板参数，添加默认 LOCK 以处理最常见的用例可能很有用。例如，我们可以将默认 LOCK 定义为读写锁：

```cpp
template <class LOCK = RW_Lock>
class File_Cache { /* ... */ }
```

- 4 修订组件实现以避免死锁并消除不必要的锁定开销。如果发生组件内方法调用，开发人员必须仔细设计其组件实现，以避免自死锁和不必要的同步开销。线程安全接口模式 [345] 提供了一种直接的技术来防止这些问题。

- 5 定义一组具有统一接口的锁定策略，以支持各种特定于应用程序的并发设计。常见的锁定策略包括递归和非递归互斥量、读写锁、信号量和文件锁。

在应用多态方法时，将锁定策略实现为抽象类 Lock 的子类，如实现活动 2（335）中所述。如果使用参数化类型，请确保所有具体锁实现都遵循实现活动 2（335）中定义的锁签名。

除了 Wrapper Facade（47）中定义的 Thread_Mutex 锁定策略外，Null_Mutex 也出奇地有用。此类为单线程应用程序和组件定义了一种高效的锁定策略：

```cpp
class Null_Mutex {
public:
    Null_Mutex () { }
    ~Null_Mutex () { }
    void acquire () { }
    void release () { }
};
```

Null_Mutex 中的所有方法都是空的 C++ 内联函数，优化编译器可以将其完全删除。此类是空对象模式 [PLOPD3] 的示例，它通过定义一个“无操作”占位符来简化应用程序，从而删除组件实现中的条件语句。Null_Mutex 和其他锁定策略的用法出现在示例解决部分。

如果现有锁定机制具有不兼容的接口，请使用 Wrapper Facade（47）或 Adapter [GoF95] 模式来确保接口符合组件同步方面所期望的签名。

以下类封装了 Wrapper Facade 模式（47）实现部分中的 Thread_Mutex，从而将其连接到我们的多态锁包装器层次结构：

```cpp
class Thread_Mutex_Lock : public Lock {
public:
  // Acquire and release the lock.
  virtual void acquire () { lock_.acquire (); }
  virtual void release () { lock_.release (); }
private:
  // Concrete lock type.
  Thread_Mutex lock_;
};
```

我们可以应用策略化锁定模式的参数化类型形式，为各种单线程和多线程并发模型实现一个针对 Web 服务器内容进行调优的文件缓存：

- 单线程文件缓存。
  `typedef File_Cache<Null_Mutex> Content_Cache;`
- 使用线程互斥量的多线程文件缓存。
  `typedef File_Cache<Thread_Mutex> Content_Cache;`
- 使用读写锁的多线程文件缓存。
  `typedef File_Cache<RW_Lock> Content_Cache;`
- 使用支持默认模板参数的 C++ 编译器的多线程文件缓存，锁默认为读写锁，如实现活动 3（337）中声明。
  `typedef File_Cache<> Content_Cache;`

请注意，在每种配置中，Content_Cache 接口和实现都无需更改。这种灵活性源于策略化锁定模式，该模式将同步方面抽象为“可插拔”的参数化类型。此外，锁定细节已通过 C++ typedef 进行策略化。因此，定义一个不向应用程序公开同步方面的 Content_Cache 对象非常简单：

```cpp
Content_Cache cache;
```

## 变体

### 桥接策略

不幸的是，实现活动 3（337）中配置多态文件缓存与配置模板化文件缓存不同，因为作为指针实现的多态锁不能作为参数传递给模板化 File_Cache 和 Guard 类。相反，我们需要一个“真实”对象，而不是对象的指针。幸运的是，Bridge 模式 [GoF95] 可以帮助我们实现一组适用于多态和参数化类型方法的锁定策略。要应用此桥接策略变体，我们只需定义一个额外的抽象类来封装多态锁，并可将其配置为多态锁。然后，此抽象类的实例可以统一传递给多态和模板化组件。

将实现活动 2（335）中定义的多态锁层次结构视为 Bridge 实现类层次结构。然后，可以使用以下抽象类来封装此层次结构：

```cpp
class Lock_Abstraction {
    public:
    // Constructor stores a reference to the base class.
    Lock_Abstraction (Lock &l): lock_ (l) { }

    // Acquire the lock by forwarding to the
    // polymorphic acquire() method.
    void acquire () { lock_.acquire (); }

    // Release the lock by forwarding to the
    // polymorphic release() method.
    void release () { lock_.release (); }

    private:
    // Maintain a reference to the polymorphic lock.
    Lock &lock_;
};
```

请注意，此设计允许我们使用单个 Lock_Abstraction 类来初始化我们的多态和参数化 File_Cache 和 Guard 类，该类可以配置为我们锁定机制层次结构中的具体锁。

由于使用了这种策略化锁定变体，锁定机制家族变得更加可重用且更易于跨应用程序应用。但是请注意，虽然此方案灵活，但实现起来也更复杂。因此应谨慎使用。





## Known Uses

**ACE** [Sch97]。策略化锁定模式在 ADAPTIVE Communication Environment 框架中被广泛使用。ACE 容器组件的大多数同步方面，例如 ACE_Hash_Map_Manager，可以通过参数化类型进行策略化。

**布奇组件**。布奇组件 [BV93] 是最早通过模板参数化锁定策略的 C++ 类库之一。

**Dynix/PTX** 操作系统在其内核中广泛应用策略化锁定模式。

**ATL 向导**。Visual Studio 中的 Microsoft ATL 向导使用带有默认模板参数的策略化锁定参数化类型实现。此外，它实现了一个类似于 `Null_Mutex` 的类。如果 COM 类作为单线程单元实现，则使用无操作锁类；而在多线程单元中，则使用“真正的”递归互斥量。

## Consequences

应用策略化锁定模式有三个**好处**：

**增强的灵活性和定制性。** 由于组件的同步方面已被策略化，因此为某些并发模型配置和定制组件非常简单。如果没有适合新并发模型的锁定策略，可以扩展锁定策略系列而不影响现有代码。

**降低组件的维护工作量。** 由于只有一种实现，而不是为每个并发模型提供单独的实现，因此向组件添加增强和错误修复非常简单。这种关注点的集中有助于最大限度地减少版本偏差。

**改进的重用性。** 使用此模式实现的组件对特定同步机制的依赖性降低。因此，它们变得更加可重用，因为它们的锁定策略可以与其行为正交配置。

应用策略化锁定模式有两个**劣势**：

**侵入式锁定。** 如果使用模板来参数化锁定方面，这将把锁定策略暴露给应用程序代码。虽然这种设计很灵活，但也可能具有侵入性，特别是对于不支持模板或不正确支持模板的编译器。避免此问题的一种方法是应用多态策略来改变组件锁定行为。

**过度设计。** 通过将锁定机制放在组件接口中来外部化它，在某些情况下可能实际上提供了过多的灵活性。例如，经验不足的开发人员可能尝试使用错误类型的锁来参数化组件，导致不正确的编译时或运行时行为。同样，对于特定类型的组件，可能只需要一种同步机制。在这种情况下，策略化锁定的灵活性是不必要的。一般来说，当实际经验表明组件的行为与其锁定策略正交，并且锁定策略确实以语义上有意义且高效的方式变化时，此模式最有效。

## See Also

Java 中的主要同步机制是监视器。Java 语言不向应用程序开发人员提供“常规”并发控制机制，例如互斥量和信号量。因此，无需将策略化锁定模式直接应用于 Java。

但是，可以在 Java 中实现不同的并发原语，例如互斥量、信号量和读写器/写入器锁。例如，[Lea99a] 中的 util.concurrent 包定义了各种类型的锁，例如读写器/写入器锁。然后可以使用这些原语的实现作为锁定策略，以支持各种特定于应用程序的并发用例。由于迄今为止 Java 规范中缺乏参数化类型，因此只能使用策略化锁定模式的多态方法来配置不同的同步策略。在这种情况下，此模式的 Java 实现将与本模式中描述的 C++ 版本相似。

## Credits

感谢 Brad Appleton 对本模式的评论，以及 Prashant Jain 对解释本模式如何应用于 Java 的贡献。

## This Page Intentionally Left Blank

本页故意留空

## Thread-Safe Interface

线程安全接口设计模式最大限度地减少锁定开销，并确保组件内方法调用不会因尝试重新获取组件已持有的锁而导致“自锁死”。

### Example

在设计具有组件内方法调用的线程安全组件时，开发人员必须小心避免自锁死和不必要的锁定开销。例如，考虑策略化锁定模式 [333] 中概述的 File_Cache 组件的更完整实现：

```
template <class LOCK>
class File_Cache {
public:
  // Return a pointer to the memory-mapped file
  // associated with <path> name, adding
  // it to the cache if it doesn't exist.
  const void *lookup (const string &path) const {
    // Use the Scoped Locking idiom to acquire
    // and release the <lock> automatically.
    Guard<LOCK> guard (lock_);

    const void *file_pointer = check_cache (path);
    if (file_pointer == 0) {
      // Insert the <path> name into the cache.
      // Note the intra-class <insert> call.
      insert (path);
      file_pointer = check_cache (path);
    }

    return file_pointer;
  }

  // Add <path> name to the cache.
  void insert (const string &path) {
    // Use the Scoped Locking idiom to acquire
    // and release the <lock> automatically.
    Guard<LOCK> guard (lock_);

    // ... insert <path> into the cache...
  }

private:
  mutable LOCK lock_;
  const void *check_cache (const string &) const;
  // ... other private methods and data omitted...
};
```

`File_Cache` 的此实现仅在由策略化锁定模式 [333] 中描述的 `Null_Mutex` 等“空”锁策略化时才能高效工作。但是，如果 `File_Cache` 实现使用递归互斥量进行策略化，则在 `insert()` 方法中重新获取互斥量时会产生不必要的开销。更糟糕的是，如果使用非递归互斥量进行策略化，当 `lookup()` 方法调用 `insert()` 方法时，代码会发生“自锁死”。这种自锁死是因为 `insert()` 尝试重新获取 `lookup()` 已经获取的 `LOCK`。

因此，将策略化锁定模式应用于上述 `File_Cache` 实现是适得其反的，因为可能出现许多限制和微妙的问题。然而，`File_Cache` 抽象仍然可以从策略化锁定提供的灵活性和定制性中受益。

### Context

多线程应用程序中包含组件内方法调用的组件。

### Problem

多线程组件通常包含多个公开可访问的接口方法和可以更改组件状态的私有实现方法。为了防止竞争条件，可以使用组件内部的锁来序列化访问其状态的接口方法调用。虽然如果每个方法都是自包含的，这种设计效果很好，但组件方法可能会相互调用以执行其计算。如果发生这种情况，使用不当的组件内方法调用设计的多线程组件中将无法解决以下问题：

- 线程安全组件应设计为避免“自锁死”。如果一个组件方法在组件中获取非递归锁，然后调用另一个尝试重新获取同一锁的组件方法，则可能发生自锁死。

- 线程安全组件应设计为仅产生最小锁定开销，例如防止组件状态上的竞争条件。但是，如果为避免上述自锁死问题而选择递归组件锁，则在组件内方法调用过程中多次获取和释放锁会产生不必要的开销。





## 解决方案

按照两种设计约定，构建所有处理组件内方法调用的组件：

- 接口方法检查。所有接口方法，例如 C++ 公有方法，应仅获取/释放组件锁，从而在组件的“边界”处执行同步检查。获取锁后，接口方法应立即转发到执行实际方法功能的实现方法。实现方法返回后，接口方法应在将控制权返回给调用者之前释放锁。

- 实现方法信任。实现方法，例如 C++ 私有和受保护方法，仅应在由接口方法调用时执行工作。因此，它们信任在持有必要锁的情况下被调用，并且绝不应获取或释放锁。实现方法也不应“向上”调用接口方法，因为这些方法会获取锁。

## 实现

线程安全接口模式可以通过两项活动来实现：

- 1 确定接口及其对应的实现方法。接口方法定义组件的公共 API。为每个接口方法定义一个对应的实现方法。

File_Cache 的接口和实现方法可以定义如下：

```cpp
template <class LOCK>
class File_Cache {
public:
    // The following two interface methods just
    // acquire/release the <LOCK> and forward to
    // their corresponding implementation methods.
    const void *lookup (const string &path) const;
    void insert (const string &path);
private:
    // The following two implementation methods do not
    // acquire/release the <LOCK> and perform the actual
    // work associated with managing the <File_Cache>.
    const void *_lookup_i (const string &path) const;
    void _insert_i (const string &path);
    // ... Other implementation methods omitted ...
};
```

- 2 编程接口和实现方法。接口和实现方法的主体根据 Solution 部分中描述的设计约定进行编程。

我们的 File_Cache 实现应用了线程安全接口，以最小化锁定开销并防止类方法中的自死锁：

```cpp
template <class LOCK>
class File_Cache {
public:
    // Return a pointer to the memory-mapped file
    // associated with <path> name, adding it to
    // the cache if it doesn't exist.
    const void *lookup (const string &path) const {
        // Use the Scoped Locking idiom to acquire
        // and release the <lock> automatically.
        Guard<LOCK> guard (lock_);
        return lookup_i (path);
    }

    // Add <path> name to the file cache.
    void insert (const string &path) {
        // Use the Scoped Locking idiom to acquire
        // and release the <lock> automatically.
        Guard<LOCK> guard (lock_);
        insert_i (path);
    }

private:
    mutable LOCK lock_; // The strategized locking object

    // The following implementation methods do not
    // acquire or release <lock> and perform their
    // work without calling any other interface methods.
    const void *lookup_i (const string &path) {
        const void *file_pointer = check_cache_i (path);
        if (file_pointer == 0) {
            // If <path> name isn't in the cache then
            // insert it and look it up again.
            insert_i (path);
            file_pointer = check_cache_i (path);
            // The calls to implementation methods
            // insert_i and <check_cache_i> assume
            // that the lock is held and perform work.
        }
        return file_pointer;
    }
};
```

```cpp
const void *check_cache_i (const string &) const
    { /* ... */ }

void insert_i (const string &) { /* ... */ }

// ... other private methods and data omitted ...
};
```

## 变体

### 线程安全外观

如果必须同步对整个子系统或粗粒度组件的访问，可以使用此变体。可以引入一个外观 [GoF95] 作为所有客户端请求的入口点。外观的方法对应接口方法。属于子系统或组件的类提供实现方法。如果这些类有自己的内部并发策略，可能需要重构以避免嵌套监视器锁定 [JS97a]。

嵌套监视器锁定发生在线程获取对象 X 的监视器锁而不释放已在监视器 Y 上持有的锁时，从而阻止第二个线程获取 Y 的监视器锁。这可能导致死锁，因为在获取监视器 X 后，第一个线程可能会等待一个条件变为真，而该条件只能在第二个线程获取监视器 Y 后采取行动时才会改变。如果无法修改子系统或组件（例如，它是第三方产品或旧系统），则可能无法正确重构代码以避免嵌套监视器锁定。在这种情况下，不应应用线程安全外观。

### 线程安全包装器外观

此变体有助于同步对无法修改的非同步类或函数 API 的访问。包装器外观 [47] 提供接口方法，这些方法封装了对类或函数 API 的相应实现调用，并伴随获取和释放锁的操作。因此，包装器外观提供了一个同步代理 [POSA1] [GoF95]，用于串行化对类或函数 API 方法的访问。

## 已知用途

ACE [Sch97]。线程安全接口模式在 ADAPTIVE Communication Environment 框架中广泛使用，例如在其 ACE_Message_Queue 类中。

Dynix/PTX 操作系统在其内核的部分中应用了线程安全接口模式。

### Java

java.util.Hashtable 中的哈希表实现使用了线程安全接口设计模式。Hashtable 的接口方法，例如 put(Object key, Object value)，在更改底层数据结构（由链表数组组成）之前获取锁。当超过负载阈值时，会调用实现方法 rehash()。会创建一个新的更大的哈希表，将所有元素从旧哈希表移动到新哈希表，并将旧表留给垃圾回收器。请注意，rehash() 方法不受锁保护，这与公开可访问的方法（例如 put(Object key, Object value)）形成对比。由于 Java 的可重入监视器，用锁保护 rehash() 不会导致程序死锁。但是，由于锁定开销，这会降低其性能。

JDK 1.2 中引入了一个更复杂的用例，即集合类，它应用了线程安全包装器外观变体来使集合数据结构线程安全。java.util.Collections 接受任何实现 Map 接口的类并返回一个 SynchronizedMap，这是一个实现 Map 的不同类。SynchronizedMap 的方法只不过是在内部监视器上同步，然后转发到原始对象的方法。因此，开发人员可以在快速或线程安全的数据结构变体之间进行选择，这些变体只需实现一次。

### 安全检查站

进入边境或入口处设有安检门的国家或商业办公楼时，您可能会遇到线程安全接口模式的现实变体。要获准进入，您必须登记。获准进入后，您交互的其他人通常信任您应该在那里。

## 后果

应用线程安全接口模式有三个好处：

- 增强的健壮性。该模式确保不会因组件内方法调用而发生自死锁。

- 提高的性能。该模式确保不会不必要地获取或释放锁。

- 软件简化。将锁定和功能问题分离可以帮助简化这两个方面。

但是，应用线程安全接口模式时也有四个弊端：

- 额外的间接层和额外方法。每个接口方法至少需要一个实现方法，这会增加组件的占用空间，并可能为每次调用增加额外的方法调用间接层。尽量减少此开销的一种方法是内联接口和/或实现方法。

- 潜在的死锁。线程安全接口模式本身并不能完全解决自死锁问题。例如，考虑一个客户端调用组件 A 上的接口方法，然后该方法委托给一个实现方法，该实现方法调用另一个组件 B 上的接口方法。如果组件 B 方法的实现回调到组件 A 上的接口方法，那么在尝试重新获取链中第一个调用所获取的锁时将发生死锁。

- 潜在的误用。面向对象编程语言，例如 C++ 和 Java，支持类级别而非对象级别的访问控制。因此，一个对象可以绕过公共接口来调用同一类中另一个对象的私有方法，从而绕过该对象的锁。因此，程序员应小心避免调用其类中除自身以外的任何对象的私有方法。

- 潜在的开销。线程安全接口模式阻止多个组件共享同一锁。因此，同步开销可能会增加，因为必须获取多个锁，这也使得检测和避免死锁变得更加困难。此外，该模式阻止在比组件更细的粒度上进行锁定，这可能会增加锁竞争，从而降低性能。

## 另请参阅

线程安全接口模式与装饰器模式 [GoF95] 相关，后者通过动态附加额外职责来透明地扩展对象。线程安全接口模式的意图类似，即附加强大且高效的锁定策略以使组件线程安全。主要区别在于，装饰器模式专注于附加



将职责动态地添加到对象上，而线程安全接口模式则侧重于组件类中方法职责的静态划分。

根据策略化锁定模式（333）设计的组件应采用线程安全接口模式，以确保组件无论选择何种锁定策略，都能健壮且高效地运行。

Java 通过监视器对象（39 由 synchronized 关键字指定）在方法级别实现锁定。在 Java 中，监视器是可重入的。因此，只要开发人员重用同一个监视器，即对同一个对象进行同步，自锁死问题就不会发生。但是，如果多个嵌套监视器被不谨慎地使用，Java 中可能会出现嵌套监视器锁定问题 [JS97a] [Lea99a]。

锁定开销问题取决于所使用的 Java 虚拟机 [JVM]。如果特定 JVM 对监视器实现效率低下且监视器被递归获取，线程安全接口模式可能有助于提高组件运行时性能。

### 致谢
感谢 Brad Appleton 对本模式的评论。Prashar Jain 提供了线程安全接口模式的变体以及关于 Java 嵌套监视器锁定的讨论。

## 双重检查锁定优化

双重检查锁定优化设计模式可在程序执行期间代码临界区仅需以线程安全方式获取一次锁时，减少竞争和同步开销。

### 别名
锁定提示 [Bir91]

### 示例
单例模式确保一个类只有一个实例，并提供访问该实例的全局访问点。以下 C++ 代码展示了来自 [GoF95] 的 Singleton 标准实现：

```
class Singleton {
public:
    static Singleton *instance () {
        if (instance_ == 0) {
            // Enter critical section.
            instance_ = new Singleton ();
            // Leave critical section.
        }
        return instance_;
    }

    void method_1 (); // Other methods omitted.
private:
    static Singleton *instance_;
    // Initialized to 0 by the compiler/linker.
};
```

应用程序使用静态 instance() 方法获取指向 Singleton 的指针，然后调用公共方法：

```
Singleton::instance ()->method_1 ();
```

不幸的是，上述显示的单例模式标准实现在具有抢占式多任务或真正硬件并行性的平台上存在问题。特别是，如果在以下情况下，Singleton 构造函数可能会被多次调用：

- 在初始化之前，多个抢占式线程同时调用 Singleton::instance() 且
- 多个线程在临界区内执行 Singleton 构造函数的动态初始化。

最好的情况下，多次调用 Singleton 构造函数会导致内存泄漏。最坏的情况下，如果单例初始化不是幂等的，可能会产生灾难性后果。

为了保护临界区免受并发访问，我们可以应用 Scoped Locking 惯用法（345）来自动获取和释放互斥锁：

```
class Singleton {
public:
    static Singleton *instance () {
        // Scoped Locking acquires <singleton_lock_>.
        Guard<Thread_Mutex> guard (singleton_lock_);
        if (instance_ == 0)
            instance_ = new Singleton;
        return instance_;
        // Destructor releases lock automatically.
    }

private:
    static Singleton *instance_;
    static Thread_Mutex singleton_lock_;
};
```

假设 singleton_lock_ 已正确初始化，Singleton 现在是线程安全的。然而，额外的锁定开销可能过大。特别是，每次调用 instance() 现在都会获取并释放锁，尽管临界区应该只执行一次。通过将 guard 放在条件检查内部，我们可以消除锁定开销：

```
static Singleton *instance () {
    if (instance_ == 0) {
        Guard<Thread_Mutex> guard (singleton_lock_);
        // Only come here if <instance_>
        // has not been initialized yet.
        instance_ = new Singleton;
    }
    return instance_;
}
```

不幸的是，此解决方案无法提供线程安全的初始化，因为多线程应用程序中的竞态条件可能导致 Singleton 多次初始化。例如，考虑两个线程同时检查 instance_ == 0。两者都会成功，一个通过 guard 获取锁，另一个则会阻塞。在第一个线程初始化 Singleton 并释放锁后，阻塞的线程将获取锁并错误地第二次初始化 Singleton。

### 上下文

包含由多个线程并发访问的共享资源的应用程序。

### 问题

并发应用程序必须确保其代码的某些部分串行执行，以避免在访问和修改共享资源时出现竞态条件。避免竞态条件的常见方法是通过锁（例如互斥锁）串行化对共享资源临界区的访问。每个想要进入临界区的线程都必须先获取锁。如果该锁已由另一个线程拥有，则该线程将阻塞，直到锁被释放并可以获取锁。

上述串行化方法对于需要“仅一次”初始化的对象或组件可能不合适。例如，我们单例示例中的临界区代码在其初始化期间必须只执行一次。但是，对单例的每个方法调用都会获取并释放互斥锁，这可能会产生过大的开销 [PLoPD3]。为了避免这种开销，并发应用程序的程序员可能会回退到使用全局变量，而不是应用单例模式。不幸的是，这种“解决方案”有两个缺点 [LGS99]：

- 它不可移植，因为不同文件中定义的全局对象的构造顺序通常未指定。
- 它过度消耗资源，因为即使未使用，也会创建全局变量。

### 解决方案

引入一个标志，提供关于在获取保护它的锁之前是否有必要执行临界区的“提示”。如果不需要执行此代码，则跳过临界区，从而避免不必要的锁定开销。此代码的一般伪代码设计如下所示：

```
// Perform first-check to evaluate 'hint'.
// (first_time_in_flag is FALSE) {
    acquire the mutex
    // Perform double-check to avoid race condition.
    if (first_time_in_flag is FALSE) {
        execute the critical section
        set first_time_in_flag to TRUE
    }
    release the mutex
}
```

### 实现

双重检查锁定优化模式可以通过三项活动来实现：

- 实现仅执行一次的临界区。此临界区执行仅在程序中执行一次的操作，例如初始化逻辑。
  - 例如，单例在程序中仅初始化一次。因此，对单例构造函数的调用仅在临界区中执行一次，无论访问器方法 `singleton::instance()` 被调用多少次。

- 实现锁定逻辑。锁定逻辑串行化对仅执行一次的代码临界区的访问。要实现此锁定逻辑，我们可以采用 Scoped Locking 惯用法（345），以确保在进入适当作用域时自动获取锁，并在退出作用域时自动释放锁。
  - 根据 Scoped Locking 惯用法（345），使用 `Thread_Mutex singleton_lock_` 来确保单例的构造函数不会并发执行。

此锁必须在首次调用仅执行一次的代码之前初始化。在 C++ 中，确保锁在首次使用之前初始化的一种方法是将其定义为静态对象，如示例部分所示。不幸的是，C++ 语言规范不保证在单独编译单元中定义的静态对象的初始化顺序。因此，不同的 C++ 编译器和链接器平台可能行为不一致，锁可能在首次访问时未初始化。

避免此问题的更好方法是使用 Object Lifetime Manager 模式 [LGS99]。该模式定义了一个可移植的对象管理器组件，按如下方式管理全局或静态对象的整个生命周期：

- 对象管理器在首次使用之前创建这些对象，并且
- 它确保它们在程序终止时被正确销毁

例如，可以将锁置于对象管理器的控制之下，该管理器将确保在任何单例尝试使用锁来串行化其初始化之前对其进行初始化。对象管理器还可以在程序终止时删除单例，从而


防止与单例模式 [Vli98a] 可能出现的内存和资源泄漏。

- 3 实现首次进入标志。该标志指示临界区是否已经执行。

Singleton::instance_ 指针用作首次进入标志。如果标志为真，则跳过临界区。如果标志还具有特定的应用专用目的，如我们使用的 Singleton::instance_ 指针，则必须是一种原子类型，可以在不发生部分读取或写入的情况下进行设置。以下 Singleton 示例代码是线程安全的，但通过将 new 的调用放在另一个条件测试中，避免了不必要的锁定开销：

```
class Singleton {
public:
    static Singleton *instance () {
        // First check
        if (instance_ == 0) {
            // Use Scoped locking to acquire and
            // release <singleton_lock> automatically.
            Guard<Thread_Mutex> guard (singleton_lock_);
            // Second check
            if (instance_ == 0)
                instance_ = new Singleton;
        }
        return instance_;
    }
private:
    static Singleton *instance_;
    static Thread_Mutex singleton_lock_;
};
```

第一个获取 singleton_lock_ 的线程将构造 Singleton 对象并将指针赋给 instance_，在本示例中，instance_ 充当首次进入标志。随后调用 instance() 的所有线程都会发现 instance_ 不等于零，因此会跳过初始化步骤。

第二次检查可防止当多个线程同时尝试初始化 Singleton 时出现竞态条件。这处理了多个线程并行执行的情况。在上述代码中，这些线程将在 singleton_lock_ 互斥量上排队。当排队的线程最终获得互斥量 singleton_lock_ 时，它们会发现 instance_ 不等于零，然后跳过 Singleton 初始化。

Singleton::instance() 方法的此实现仅在首次初始化 Singleton 时，对在 instance() 内部活动的线程产生锁定开销。在随后对 instance() 的调用中，instance_ 指针不为零，因此既不会获取也不会释放 singleton_lock_。

## 变体

### 易失性数据

易失性数据。如果编译器以某种方式缓存首次进入标志（例如将其存储在 CPU 寄存器中），则双重检查锁定优化模式的实现可能需要修改。在这种情况下，缓存一致性可能成为问题。例如，如果多个线程同时在寄存器中保存首次进入标志的副本，而一个线程设置的值未反映在其他线程的副本中，则这些副本可能变得不一致。

相关问题是，高度优化的编译器可能会认为对 flag == 0 的第二次检查是多余的并将其优化掉。解决这两个问题的方法是将标志声明为易失性数据，这可确保编译器不会执行更改程序语义的激进优化。

- 对于我们的 Singleton 示例，这会产生以下代码：

```
class Singleton {
   // ...
   private:
   static Singleton *volatile instance_;
   // instance_ is volatile.
};
```

使用 volatile 可确保编译器不会将 instance_ 指针放入寄存器，也不会优化掉 instance() 中的第二次检查。

使用 volatile 的缺点是所有访问都将通过内存而非寄存器进行，这可能会降低性能。

### 模板适配器

模板适配器。当在 C++ 中实现该模式时，双重检查锁定优化模式的另一种变体适用。在这种情况下，创建一个模板适配器，将类转换为具有单例类似行为，并自动执行双重检查锁定优化模式。

以下代码说明了如何在 C++ 中编写此模板：

```cpp
template <class TYPE>
class Singleton {
public:
    static TYPE *instance () {
        // First check
        if (instance_ == 0) {
            // Scoped Lock: acquires and release lock.
            Guard<Thread_Mutex> guard (singleton_lock_);
            // Double check instance_.
            if (instance_ == 0)
                instance_ = new TYPE;
        }
        return instance_;
    }
private:
    static TYPE *instance_;
    static Thread_Mutex singleton_lock_;
};
```

Singleton 模板由将作为单例访问的 TYPE 参数化。双重检查锁定优化模式会自动应用于 instance() 方法中的 singleton_lock_。

Singleton 模板适配器还可以与对象生命周期管理器模式 [LGS99] 集成，该模式确保在应用程序进程退出时自动释放动态分配的单例。该模式还可以确保在首次使用之前正确初始化静态 singleton_lock_ 数据成员。

### 单例预初始化

单例预初始化。此变体是一种替代方案，可能减少对双重检查锁定优化的需求。它通过在程序启动时显式初始化所有对象来实现这一点。例如，在程序的 main() 函数中。因此，不存在竞态条件，因为初始化被限制在单个线程中进行。

但是，当必须执行在某些情况下可能不必要的昂贵计算时，此解决方案不合适。例如，如果单例在程序执行期间从未实际创建，则在程序启动时初始化它只会浪费资源。预初始化还可能破坏封装性，因为它迫使在其实现中包含单例的应用程序组件公开此信息，以便可以显式初始化单例。同样，预初始化使得使用通过组件配置器模式 (75) 动态配置的组件来组合应用程序变得困难。

## 已知用途

ACE [Sch97]。双重检查锁定优化模式在 ACE 框架中广泛使用。为了减少代码重复，ACE 定义了一个名为 ACE_Singleton 的可重用适配器模板，它与变体部分中所示的模板类似，用于将“普通”类转换为单例。虽然单例不是 ACE 框架中双重检查锁定优化模式的唯一用途，但它们是一个常见示例，展示了该模式的实用性。

Sequent Dynix/PTX。双重检查锁定优化模式用于 Sequent Dynix/PTX 操作系统。

POSIX 和 Linux。双重检查锁定优化模式可用于实现 POSIX “一次”变量 [IEEE96]，这些变量确保函数在程序中仅被调用一次。该模式已在 LinuxThreads pthread_once() 实现中使用，以确保其函数指针参数 init_routine() 仅被调用一次——即在其首次调用时——而不会随后再次调用。

Andrew Birrell 在 [Bir91] 中描述了双重检查锁定优化模式的使用。Birrell 将标志的第一次检查称为“锁定提示”。

Solaris 2.x 中 pthread_key_create(3T) 的文档（如线程特定存储模式 (475) 的已知用途部分所示）说明了如何使用双重检查锁定优化来初始化线程特定数据。

## 后果

使用双重检查锁定优化模式有两个好处：

- 锁定开销最小化。通过执行两次首次进入标志检查，双重检查锁定优化模式将常见情况的开销最小化。标志设置后，第一次检查可确保后续访问不需要进一步的锁定。

- 防止竞态条件。对首次进入标志的第二次检查可确保临界区仅执行一次。

但是，如果在将软件移植到某些类型的操作系统、硬件或编译器/链接器平台时使用该模式，使用双重检查锁定优化模式会有三个**负面影响**。但是，由于该模式适用于大量平台，我们概述了克服这些限制的技术。

- 非原子指针或整数赋值语义。如果在单例实现中将 `instance` 指针用作标志，则单例 `instance` 指针的所有位必须在单个操作中原子地读取和写入。如果在 new 调用后对内存的写入不是原子的，其他线程可能会尝试读取无效指针。这可能导致偶发的非法内存访问。

在内存地址跨越字对齐边界的系统上，可能会出现这些情况，例如在具有 16 位字总线的计算机上使用 32 位指针，每次指针访问都需要从内存中进行两次读取。在这种情况下，可能需要使用单独的、字对齐的整数标志——假设硬件支持基于字的原子读取和写入——而不是使用 `instance` 指针。

- 多处理器缓存一致性。某些多处理器平台，例如 COMPAQ Alpha 和 Intel Itanium，会执行激进的内存缓存优化，其中读取和写入操作可以在多个 CPU 缓存中“乱序”执行。在这些平台上，如果不进行进一步修改，可能无法使用双重检查锁定优化模式，因为如果在不持有锁的情况下访问共享数据，CPU 缓存行可能无法正确刷新。

要在这些类型的硬件平台上正确使用双重检查锁定优化模式，必须将特定于 CPU 的指令（例如用于刷新缓存行的内存屏障）插入到双重检查锁定优化实现中。请注意，使用双重检查锁定优化模式的模板适配器变体的一个幸运副作用是，它将这些特定于 CPU 的缓存指令的放置集中化。




例如，内存屏障指令可以位于Singleton模板适配器类的instance()方法中：

```
template <class TYPE>
TYPE *Singleton<TYPE>::instance () {
    TYPE *tmp = instance_;

    #if defined (ALPHA_MP)
    // Insert the CPU-specific memory barrier instruction
    // to synchronize the cache lines on multi-processor.
    asm ("mb");
    #endif /* ALPHA_MP */

    // First check
    if (tmp == 0) {
        // Scoped Locking acquires and releases lock.
        Guard_Thread_Mutex guard (singleton_lock_);

        // Double check.
        if (tmp == 0) {
            tmp = new TYPE;
        }
    }

    #if defined (ALPHA_MP)
    // Insert a second CPU-specific memory
    // barrier instruction.
    asm ("mb");
    #endif /* ALPHA_MP */

    instance_ = tmp;
    return tmp;
}
```

只要统一使用Singleton模板适配器，就可以在不影响应用程序的情况下轻松地将CPU特定代码的位置本地化。相反，如果将双重检查锁定优化模式手工编写到每个使用点的单例中，则需要付出更多努力来添加此CPU特定代码。

不幸的是，双重检查锁定优化模式实现中对CPU特定代码的需求使得该模式不适用于Java优化。Java字节码旨在实现跨平台，因此其JVM缺乏可以解决本责任中概述问题的内存屏障指令。

额外的互斥体使用。无论单例是否按需分配，都会分配并保留某种类型的锁（例如我们示例中使用的Thread_Mutex）以供程序生命周期使用。尽量减少此开销的一种技术是在对象管理器[LG99]中预先分配单例锁，并使用该锁来序列化所有单例初始化。虽然这可能会增加锁竞争，但可能不会影响程序性能，因为每个单例在初始化时很可能只获取并释放一次锁。

### 另请参阅

双重检查锁定优化模式是惰性求值模式[Mey98][Beck97]的线程安全变体。该模式常用于缺乏构造函数的编程语言（如C），以确保在访问组件状态之前对其进行初始化。

例如，以下C代码初始化一个栈：

```c
static const int STACK_SIZE = 1000;
static Type *stack_;
static int top_;

void push (Type *item) {
  // First-time-in-check.
  if (stack_ == 0) {
    // Allocate the pointer, which implicitly
    // indicates that initialization was performed.
    stack_ = malloc (STACK_SIZE * sizeof (Type));
    top_ = 0;
  }
  stack_[top_++] = item;
  // ...
}
```

第一次调用push()时，stack_为0，这会通过malloc()触发其隐式初始化。

### 致谢

该模式原始版本[PLoPD3]的合著者是Tim Harrison。感谢John Brasai、James Coplien、Ralph Johnson、Jaco van der Merwe、Duane Murphy、Paul McKenney、Bill Pugh和Siva Vaddepurti对双重检查锁定优化模式提出的建议和意见。

### 本页故意留空

# 5 并发模式

> "你审视你要去的地方和你所在的地方，
> 这永远说不通，
> 但当你回头看看你走过的路，
> 似乎会浮现出一种模式。
> 如果你从该模式向前推演，
> 有时你可以想出些什么。"
> Robert M. Pirsig

本章介绍了五种模式，用于解决组件、子系统和应用程序的各种并发架构和设计问题：Active Object、Monitor Object、Half-Sync/Half-Async、Leader/Followers和Thread-Specific Storage。

并发架构的选择对多线程网络中间件和应用程序的设计和性能有重大影响。没有单一的并发架构适合所有工作负载条件以及硬件和软件平台。因此，本章中的模式共同为各种并发问题提供了解决方案。

本章中的前两种模式规定了在多个线程或进程之间共享资源的设计：

- 该 **主动对象** 设计模式 (369) 将方法执行与方法调用解耦。其目的是增强并发性，并简化对驻留在自身控制线程中的对象的同步访问。

- 该 **监视器对象** 设计模式 (399) 同步并发方法执行，以确保同一时间只有一个方法在对象内运行。它还允许对象的方法协作地安排其执行序列。

两种模式都可以同步和调度对象上并发调用的方法。主要区别在于，主动对象在与其客户端不同的线程中执行其方法，而监视器对象通过借用其客户端的线程来执行其方法。因此，主动对象可以执行更复杂（尽管昂贵）的调度来确定其方法执行的顺序。

本章中的接下来两种模式定义了更高级别的并发架构：

- 该 **半同步/半异步** 架构模式 (423) 解耦并发系统中的异步和同步处理，以在不过度降低性能的情况下简化编程。该模式引入了两个相互通信的层，一个用于异步服务处理，一个用于同步服务处理。进一步的队列层介导异步层和同步层中服务之间的通信。

- 该 **领导者/追随者** 架构模式 (447) 提供了一种高效的并发模型，其中多个线程轮流共享一组事件源，以检测、解复用、分发和处理发生在事件源上的服务请求。当池化线程对请求的处理没有同步或顺序约束时，可以使用领导者/追随者模式来代替半同步/半异步和主动对象模式，以提高性能。

半同步/半异步和领导者/追随者模式的实现者可以使用主动对象和监视器对象模式来高效地协调对共享对象的访问。

本章中的最后一种模式为解决并发的某些固有复杂性提供了一种不同的策略：

- 该 **线程特定存储** 设计模式 [475] 允许多个线程使用一个“逻辑全局”访问点来检索局部于线程的对象，而无需在每次访问对象时承担锁定开销。在某种程度上，可以将此模式视为本节中其他模式的“对立面”，因为它通过防止线程之间共享资源来解决并发的几种固有复杂性。

本章中所有模式的实现都可以使用第4章“同步模式”中的模式，以保护关键区域免受并发访问。

文献中其他解决并发相关问题的模式包括主-从 [POSA1]、生产者-消费者 [Grand98]、调度器 [Lea99a] 和两阶段终止 [Grand98]。

### 本页故意留空

## 主动对象

主动对象设计模式将方法执行与方法调用解耦，以增强并发性并简化对驻留在自身控制线程中的对象的同步访问。

### 别名

并发对象

### 示例

考虑通信网关的设计，1 它解耦协作组件并允许它们在没有直接相互依赖的情况下进行交互。如下所示，网关可以在分布式系统中将消息从一个或多个提供者进程路由到一个或多个消费者进程。

![](img/684ff3675353cc8b1d0fe86cb788627a_401_0.png)

提供者、消费者和网关使用TCP [Ste93]进行通信，这是一种面向连接的协议。因此，当网关尝试向远程消费者发送数据时，可能会遇到TCP传输层的流量控制。TCP使用流量控制来确保快速提供者或网关产生数据的速度不会超过慢速消费者或拥塞网络缓冲和处理数据的速度。为了提高所有提供者和消费者的端到端服务质量（QoS），整个网关进程在等待任何一条到消费者的连接上的流量控制缓解时不得阻塞。此外，随着提供者和消费者数量的增加，网关必须能够高效地扩展。

防止阻塞并提高性能的有效方法是将并发引入网关设计，例如为每个TCP连接关联不同的控制线程。这

1. 有关此示例的更多详细信息，请参见接受器-连接器模式 (285)。





设计允许TCP连接受到流量控制的线程阻塞，而不会阻碍连接未受流量控制的线程的进展。因此，我们需要确定如何编程网关线程，以及这些线程如何与供应商和消费者处理程序交互。

## 上下文

访问在独立控制线程中运行的对象的客户端。

## 问题

许多应用程序通过使用并发对象来提高其服务质量，例如允许应用程序同时处理多个客户端请求。与使用单线程被动对象不同，单线程被动对象在调用方法的客户端的控制线程中执行其方法，而并发对象驻留在其自身的控制线程中。但是，如果对象并发运行，并且这些对象由多个客户端线程共享和修改，则我们必须同步对其方法和数据的访问，在这种情况下会出现三种力量：

- 并发调用对象上的处理密集型方法不应无限期地阻塞整个进程，从而降低其他并发对象的服务质量。

例如，在我们的网关示例中，如果一个外出TCP连接由于流量控制而被阻塞，网关进程仍应能够运行其他线程，这些线程可以在等待流量控制缓解时排队新消息。同样，如果其他外出TCP连接未受流量控制，网关中的其他线程应能够独立于任何阻塞的连接向其消费者发送消息。

- 对共享对象的同步访问应易于编程。特别是，受同步约束的共享对象上的客户端方法调用应透明地串行化和调度。

如果开发人员使用低级同步机制（例如显式获取和释放互斥（mutex）锁），像我们的网关这样的应用程序可能难以编程。受同步约束的方法（例如从TCP连接入队和出队消息）在对象由多个线程访问时应透明地串行化。

- 应用程序应设计为透明地利用硬件/软件平台上可用的并行性。
- 在我们的网关示例中，发往不同消费者的消息应由网关通过不同的TCP连接并发发送。但是，如果整个网关被编程为仅在单个控制线程中运行，则无法通过在多处理器平台上运行网关来透明地缓解性能瓶颈。

## 解决方案

对于受上述力量影响的每个对象，将对象上的方法调用与方法执行解耦。方法调用应在客户端的控制线程中发生，而方法执行应在单独的线程中发生。此外，设计解耦，使客户端线程看起来像是在调用普通方法。

详细说明：代理 [POSA1] [GoF95] 表示活动对象的接口，仆人 [OMG98a] 提供活动对象的实现。代理和仆人都在单独的线程中运行，以便方法调用和方法执行可以并发运行。代理在客户端线程中运行，而仆人在不同的线程中运行。

在运行时，代理将客户端的方法调用转换为方法请求，这些请求由调度器存储在激活列表中。调度器的事件循环在与仆人相同的线程中连续运行，从激活列表中出队方法请求并将其分发到仆人。客户端可以通过代理返回的未来获取方法执行的结果。

## 结构

活动对象由六个组件组成：

代理 [POSA1] [GoF95] 提供一个接口，允许客户端在活动对象上调用公共可访问的方法。使用代理允许应用程序使用标准强类型语言特性进行编程，而不是在线程之间传递弱类型消息。代理驻留在客户端线程中。

当客户端调用代理定义的方法时，它会触发方法请求对象的构建。方法请求包含执行特定方法调用并将任何结果返回给客户端所需的上下文信息，例如方法的参数。方法请求类定义了执行活动对象方法的接口。该接口还包含守卫方法，可用于确定何时可以执行方法请求。对于代理提供的每个需要在活动对象中同步访问的公共方法，方法请求类都会被子类化以创建具体方法请求类。

| 类 | 协作者 |
| :--- | :--- |
| 代理 | • 方法请求<br>• 调度器<br>• 未来 |
| **职责** | |
| • 定义活动对象对客户端的接口<br>• 创建方法请求<br>• 在客户端线程中运行 |

| 类 | 协作者 |
| :--- | :--- |
| 方法请求 | • 仆人<br>• 未来 |
| **职责** | |
| • 表示对活动对象的方法调用<br>• 提供守卫以检查方法请求何时变得可运行 |

| 类 | 协作者 |
| :--- | :--- |
| 具体方法请求 | • 仆人<br>• 未来 |
| **职责** | |
| • 实现特定方法调用的表示<br>• 实现守卫 |

代理将其创建的具体方法请求插入到激活列表中。该列表维护一个由代理创建的待处理方法请求的有界缓冲区，并跟踪哪些方法请求可以执行。激活列表将代理所在的客户端线程与执行仆人方法的线程解耦，因此两个线程可以并发运行。因此，必须对激活列表的内部状态进行串行化，以防止并发访问。

调度器在与其客户端代理不同的线程中运行，即在活动对象的线程中。它决定在活动对象上接下来执行哪个方法请求。此调度决策基于各种标准，例如顺序——在活动对象上调用方法的顺序——或活动对象的某些属性，例如其状态。调度器可以使用方法请求的守卫来评估这些属性，这些守卫确定何时可以执行方法请求 [Lea99a]。调度器使用激活列表来管理待执行的方法请求。当客户端调用代理的方法时，代理会将方法请求插入到激活列表中。

| 类 | 协作者 |
| :--- | :--- |
| 激活列表 | |
| **职责** | |
| • 维护待执行的方法请求 | |
| • 方法请求由代理插入并由调度器移除 | |

| 类 | 协作者 |
| :--- | :--- |
| 调度器 | • 激活列表<br>• 方法请求 |
| **职责** | |
| • 将方法请求插入到激活列表中 | |
| • 在活动对象的线程中运行 |

仆人定义建模为活动对象的行为和状态。仆人实现的方法对应于代理的接口以及代理创建的方法请求。它还可能包含其他谓词方法，方法请求可以使用这些方法来实现其守卫。当调度器执行与其关联的方法请求时，会调用仆人方法。因此，它在其调度器的线程中执行。

当客户端在代理上调用方法时，它会收到一个未来 [Hal85] [LS88]。这个未来允许客户端在仆人完成方法执行后获取方法调用的结果。每个未来都为被调用的方法存储其结果预留空间。当客户端想要获取此结果时，它可以与未来会合，要么阻塞，要么轮询，直到结果被计算并存储到未来中。

| 类 | 协作者 |
| :--- | :--- |
| 仆人 | |
| **职责** | |
| • 实现活动对象 | |
| • 在活动对象线程中运行 |

| 类 | 协作者 |
| :--- | :--- |
| 未来 | |
| **职责** | |
| • 存储对活动对象的方法调用的结果 | |
| • 为客户端提供会合点 | |





## 动态

主动对象模式的类图如下：

![](img/684ff3675353cc8b1d0fe86cb788627a_406_0.png)

主动对象模式的行为可分为三个阶段：

- 方法请求构建与调度。客户端在代理上调用方法。这会触发方法请求的创建，该请求维护方法的参数绑定以及执行方法并返回结果所需的任何其他绑定。代理随后将方法请求传递给其调度器，调度器将其入队到激活列表中。如果方法定义为双向调用 [OMG98a]，则将一个 future 返回给客户端。如果方法是单向的，则不会返回 future，这意味着它没有返回值。

- 方法请求执行。主动对象的调度器在与客户端不同的线程中持续运行。调度器监控其激活列表，并通过调用方法请求的守卫方法来确定哪些方法请求已变为可运行。当方法请求变为可运行时，调度器将其移除，将请求绑定到其仆人，并在仆人上调度相应的方法。当此方法被调用时，它可以访问并更新仆人的状态，如果是双向方法调用，则创建其结果。

- 完成。在此阶段，如果有结果，则将其存储在 future 中，主动对象的调度器返回以监控激活列表中的可运行方法请求。双向方法完成后，客户端可以通过 future 检索其结果。通常，任何与 future 会合的客户端都可以获取其结果。当方法请求和 future 不再被引用时，可以显式删除或进行垃圾回收。

![](img/684ff3675353cc8b1d0fe86cb788627a_407_0.png)

## 实现

五项活动展示了如何实现主动对象模式。

- 1. 实现仆人。仆人定义作为主动对象建模的行为和状态。此外，仆人可能包含用于确定何时执行方法请求的谓词方法。

- 在我们的网关示例中，每个远程消费者都有一个消费者处理程序，其中包含与运行在远程机器上的消费者进程的 TCP 连接。每个消费者处理程序包含一个作为主动对象建模并使用 MQ_Servant 实现的消息队列。此主动对象存储从供应商传递到网关的消息，这些消息正在等待发送到远程消费者。以下 C++ 类说明了 MQ_Servant 类：

```cpp
class MQ_Servant {
public:
    // Constructor and destructor.
    MQ_Servant (size_t mq_size);
    ~MQ_Servant ();

    // Message queue implementation operations.
    void put (const Message &msg);
    Message get ();

    // Predicates.
    bool empty () const;
    bool full () const;

private:
    // Internal queue representation, e.g., a circular
    // array or a linked list, that does not use any
    // internal synchronization mechanism.
};
```

put() 和 get() 方法分别实现队列上的消息插入和删除操作。仆人定义两个谓词 empty() 和 full()，用于区分三个内部状态：空、满、以及既非空也非满。这些谓词用于确定何时可以在仆人上调用 put() 和 get() 方法。

通常，保护仆人临界区免受并发访问的同步机制不应与仆人紧密耦合，仆人应仅实现应用程序功能。相反，同步机制应与方法请求相关联。这种设计避免了继承异常问题 [MWY91]，如果子类需要与基类不同的同步策略，该问题会阻碍仆人实现的重用。因此，对主动对象同步约束的更改不必影响其仆人实现。

- MQ_Servant 类的设计旨在从仆人中省略同步机制。因此，MQ_Servant 类中为简洁而省略的方法实现不需要包含任何同步机制。

2. 本示例中的主动对象消息队列是一种实现机制，用于缓冲消息，以避免在 TCP 连接上发生流量控制时阻塞网关。它与激活列表无关，激活列表是主动对象模式的一个参与者，用于存储待执行的方法请求。有关示例的进一步讨论，请参见“示例已解决”部分和监视器对象模式 [899]。

- 2. 实现调用基础设施。在此活动中，我们描述客户端在主动对象上调用方法所需的基础设施。此基础设施由一个创建方法请求的代理组成，该代理可通过两个子活动来实现。

### 2.1 实现代理。代理为客户端提供访问仆人方法的接口。对于客户端的每个方法调用，代理都会创建一个具体的方法请求。每个方法请求都是方法上下文的抽象，也称为方法的闭包。通常，此上下文包括方法参数、绑定到将应用该方法的仆人、用于结果的 future 以及执行方法请求的代码。

在我们的网关中，MQ_Proxy 为实现活动 1（第 375 页）中定义的 MQ_Servant 提供了以下接口：

```cpp
class MQ_Proxy {
public:
  // Bound the message queue size.
  enum { MQ_MAX_SIZE = /* ... */ };
  MQ_Proxy (size_t size = MQ_MAX_SIZE);
  scheduler (size_t, servant_ (size) { }
  // Schedule :put() to execute on the active object.
  void put (const Message &msg) {
    Method_Request *mr = new Put (servant_, msg);
    scheduler_->insert (mr);
  }
  // Return a <Message_Future> as the "future" result of
  // an asynchronous <get()> method on the active object.
  Message_Future get () {
    Message_Future result;
    Method_Request *mr = new Get (servant_, result);
    scheduler_->insert (mr);
    return result;
  }
  // empty() and full() predicate implementations ...
private:
  // The servant that implements the active object
  // methods and a scheduler for the message queue.
  MQ_Servant servant_;
  MQ_Scheduler scheduler_;
};
```

MQ_Proxy 是一个工厂 [GoF95]，用于构建方法请求实例并将其传递给调度器，调度器将其排队以便在单独的线程中稍后执行。

进程中的多个客户端线程可以共享同一个代理。代理方法不需要序列化，因为它在创建后不会更改状态。其调度器和激活列表负责任何必要的内部序列化。

- 我们的网关示例包含许多供应商处理程序，它们通过许多消费者处理程序接收并路由消息到对等方。多个供应商处理程序可以使用属于单个消费者处理程序的代理调用方法，而无需任何显式同步。

### 2.2 实现方法请求。

方法请求可以被视为命令对象 [GoF95]。方法请求类声明了所有具体方法请求使用的接口。它为调度器提供了一个统一的接口，使其能够与评估同步约束或触发具体方法请求执行的特定知识解耦。通常，此接口声明一个 can_run() 方法，该方法定义一个守卫钩子方法，用于检查何时可以执行方法请求。它还声明一个 call() 方法，该方法定义在仆人上执行方法请求的钩子。

方法请求类中的方法必须由子类定义。代理中定义的每个方法都应有一个具体的方法请求类。can_run() 方法通常在仆人的谓词帮助下实现。

- 在我们的网关示例中，Method_Request 基类定义了两个虚拟钩子方法，我们称之为 can_run() 和 call()：

```cpp
class Method_Request {
public:
// Evaluate the synchronization constraint.
virtual bool can_run () const = 0
// Execute the method.
virtual void call () = 0
};
```

然后我们定义了 Method_Request 的两个子类：类 Put 对应于代理上的 put() 方法调用，类 Get


对应于 get() 方法调用。两个类都包含指向 MQ_Servant 的指针。Get 类可以按如下方式实现：

```cpp
class Get : public Method_Request {
public:
  Get (MQ_Servant *rep, const Message_Future &f)
    : servant_ (rep), result_ (f) {}

  virtual bool can_run () const {
    // Synchronization constraint: cannot call a
    // return get() method until queue is not empty.
    return servant_->empty ();
  }

  virtual void call () {
    // Bind dequeued message to the future result.
    result_ = servant_->get ();
  }

private:
  MQ_Servant *servant_;
  Message_Future result_;
};
```

请注意，can_run() 方法如何使用 MQ_Servant 的 empty() 谓词，以允许调度器确定 Get 方法请求何时可以执行。当方法请求执行时，活动对象的调度器会调用其 call() 钩子方法。这个 call() 钩子使用 Get 方法请求对 MQ_Servant 的运行时绑定来调用仆人的 get() 方法，该方法在该仆人的上下文中执行。然而，它不需要任何显式的序列化机制，因为活动对象的调度器通过方法请求的 can_run() 方法强制执行所有必要的同步约束。

代理为其每个公共双向方法（在代理中返回值的方法）的相应方法请求类构造函数传递一个 future，例如我们网关示例中的 get() 方法。这个 future 会返回给调用该方法的客户端线程，如实现活动 5（第 384 页）中所述。

- 3. 实现激活列表。每个方法请求都会被插入到激活列表中。这个列表可以实现为一个同步的有界缓冲区，它在客户端线程和运行活动对象调度器及仆人的线程之间共享。激活列表还可以提供一个健壮的迭代器 [Koh93] [CarEI95]，允许其调度器遍历并删除其元素。激活列表通常使用并发控制模式进行设计，例如监视器对象（399），这些模式使用常见的同步机制，如条件变量和互斥量 [Ste98]。当这些机制与定时器机制结合使用时，调度器线程可以确定等待某些操作完成的时间。例如，定时等待可以用于限制尝试从空激活列表中删除方法请求或向满激活列表中插入方法请求所花费的时间。3 如果超时过期，控制权将返回给调用线程，且方法请求不会被执行。

在我们的网关示例中，我们按如下方式指定 Activation_List 类：

```cpp
class Activation_List {
public:
// Block for an "infinite" amount of time waiting
// for <insert> and <remove> methods to complete.
enum { INFINITE = -1 };

// Define a "trait".
typedef Activation_List_Iterator iterator;

// Constructor creates the list with the specified
// high water mark that determines its capacity.
Activation_List (size_t high_water_mark);

// Insert <method_request> into the list, waiting up
// to <timeout> amount of time for space to become
// available in the queue. Throws the <System_Ex>
// exception if <timeout> expires.
void insert (Method_Request *method_request,
Time_Value *timeout = 0);

// Remove <method_request> from the list, waiting up
// to <timeout> amount of time for a <method_request>
// to be inserted into the list. Throws the
// <System_Ex> exception if <timeout> expires.
void remove (Method_Request *method_request,
Time_Value *timeout = 0);

private:
// Synchronization mechanisms, e.g., condition
// variables and mutexes, and the queue implemen-
// tation, e.g., an array or a linked list, go here.
};
```

3. 当列表的当前方法请求数等于其高水位线时，该列表被视为“满”。

insert() 和 remove() 方法提供了一个“有界缓冲区”生产者/消费者 [Grand98] 同步模型。这种设计允许调度器线程和多个客户端线程同时删除和插入 Method_Requests，而不会损坏 Activation_List 的内部状态。客户端线程扮演生产者的角色，并通过代理插入 Method_Requests。调度器线程扮演消费者的角色。当方法请求的守卫计算结果为“真”时，它会从 Activation_List 中删除 Method_Requests。然后它会调用它们的 call() 钩子来执行仆人方法。

- 4. 实现活动对象的调度器。调度器是一个命令处理器 [POSA1]，它管理激活列表并执行同步约束已满足的挂起方法请求。调度器的公共接口通常提供一个方法，供代理将方法请求插入到激活列表中，以及另一个方法，用于将方法请求分发给仆人。

我们为网关定义了以下 MQ_Scheduler 类：

```cpp
class MQ_Scheduler {
public:
  // Initialize the <Activation_List> to have
  // the specified capacity and make <MQ_Scheduler>
  // run in its own thread of control.
  MQ_Scheduler (size_t high_water_mark);
  // ... Other constructors/destructors, etc.
  // Put <Method_Request> into <Activation_List>. This
  // method runs in the thread of its client, i.e.
  // in the proxy's thread.
  void insert (Method_Request *mr) {
    act_list_.insert (mr);
  }
  // Dispatch the method requests on their servant
  // in its scheduler's thread of control.
  virtual void dispatch ();
private:
  // List of pending Method_Requests.
  Activation_List act_list_;
  // Entry point into the new thread.
  static void *svc_run (void *arg);
};
```

调度器在与客户端线程不同的控制线程中执行其 dispatch() 方法。每个客户端线程使用代理将方法请求插入到活动调度器线程的激活列表中。该调度器在其自身线程中监视激活列表，选择一个守卫计算结果为“真”的方法请求，即其同步约束已满足的方法请求。然后，该方法请求会从激活列表中删除，并通过调用其 call() 钩子方法来执行。

- 在我们的网关示例中，MQ_Scheduler 的构造函数初始化 Activation_List，并使用 Thread_Manager 包装门面（47）来生成一个新的控制线程：

```cpp
MQ_Scheduler::MQ_Scheduler (size_t high_water_mark) :
    act_list_ (high_water_mark)
{
    // Spawn separate thread to dispatch method requests.
    Thread_Manager::Instance ()->spawn (&svc_run, this);
}
```

Thread_Manager::spawn() 方法接收一个指向静态 MQ_Scheduler::svc_run() 方法的指针和一个指向 MQ_Scheduler 对象的指针。svc_run() 静态方法是新创建控制线程的入口点，它运行 svc_run() 方法。这个方法只是一个适配器 [GoF95]，它在 this 参数上调用 MQ_Scheduler::dispatch() 方法：

```cpp
void *MQ_Scheduler::svc_run (void *args) {
    MQ_Scheduler *this_obj =
        static_cast<MQ_Scheduler *> (args);
    this_obj->dispatch ();
}
```

dispatch() 方法根据底层 MQ_Servant 的 empty() 和 full() 谓词来确定处理 Put 和 Get 方法请求的顺序。这些谓词反映了仆人的状态，例如消息队列是否为空、已满或都不是。

通过通过方法请求的 can_run() 方法来评估这些谓词约束，调度器可以确保对 MQ_Servant 的公平访问。

```cpp
virtual void MQ_Scheduler::dispatch () {
    // Iterate continuously in a separate thread.
    for (;;) {
        // Activation_List::iterator request;
        Activation_List::iterator request;
        // The iterator's begin method blocks
        // when the <Activation_List> is empty.
        for (request = act_list_.begin ();
             request != act_list_.end ();
             ++request) {
            // Select a method request whose
            // guard evaluated to true.
            if ((*request)->can_run ()) {
                // Take request off the list.
                act_list_.remove (*request);
                (*request)->call ();
                delete *request;
            }
            // Other scheduling activities can go here,
            // e.g., to handle when no <Method_Request>s
            // in the <Activation_List> have <can_run>
            // methods that evaluate to true.
        }
    }
}
```

在我们的示例中，MQ_Scheduler::dispatch() 实现会连续迭代，执行下一个 can_run() 方法计算结果为 true 的方法请求。然而，调度器实现可以更加复杂，并可能包含表示仆人同步状态的变量。

例如，为了实现多读者/单写者同步策略，潜在的写者将在代理上调用 'write'，传递要写入的数据。同样，读者将调用 'read' 并获得一个 future 作为其返回值。活动对象的调度器维护多个计数器变量来跟踪同步状态，例如读取和写入请求的数量。调度器还维护关于潜在写者身份的信息。

活动对象的调度器可以使用这些同步状态计数器来确定单个写者何时可以继续，即当当前读者数量为零且没有来自某个写者的写入请求时。





不同的写入操作当前正在等待执行。当此类写入请求到达时，调度程序可能会选择调度写入操作以确保公平性。相比之下，当读取请求到达且仆人能够满足它们（因为它不为空）时，其调度程序可以阻止所有写入活动并优先调度读取请求。

上述描述的同步状态计数器变量值与仆人的状态无关，因为它们仅由其调度程序使用，以代表仆人强制执行正确的同步策略。仆人仅专注于其任务，即暂时存储客户端特定的应用程序数据。相比之下，其调度程序专注于协调多个读取器和写入器。这种设计增强了模块化和可重用性。

调度程序可以通过使用策略模式 [GoF95] 来支持多个同步策略。每个同步策略都封装在单独的策略类中。调度程序（在策略模式中扮演上下文角色）随后会配置一个特定的同步策略，用于执行所有后续的调度决策。

### 5 确定会合和返回值策略。

会合策略决定客户端如何获取在活动对象上调用的方法的返回值。当在一个线程中执行的活动对象仆人将返回值传递给在另一个线程中运行的调用该方法的客户端时，就会发生会合。Active Object 模式的实现通常从以下会合和返回值策略中选择：

- 同步等待。在代理中同步阻塞客户端线程，直到调度程序调度方法请求并且结果被计算并存储在未来对象中。
- 同步定时等待。阻塞一段有界的时间，如果活动对象的调度程序在该时间段内未调度方法请求，则失败。如果超时为零，客户端线程会“轮询”，也就是说，如果其调度程序无法立即调度它，它会在不将方法请求入队的情况下返回给调用者。
- 异步。将方法调用入队并立即将控制权返回给客户端。如果该方法是产生结果的双向调用，则必须使用某种形式的未来对象来提供对值的同步访问，或者在方法调用失败时提供对错误状态的访问。

Method 构造允许向客户端返回值的双向异步调用 [ARSK00]。当仆人完成方法执行时，它会获取对未来对象的写锁，并使用其结果更新未来对象。任何正在阻塞等待结果的客户端线程都会被唤醒，并可以并发地访问结果。在写入器和所有读取器线程不再引用未来对象后，该未来对象可以被垃圾回收。在不支持垃圾回收的语言（如 C++）中，当未来对象不再使用时，可以通过类似于计数指针 [POSA1] 的惯用法来回收它们。

- 在我们的网关示例中，对 MQ_Proxy 调用的 get() 方法最终会导致 MQ_Scheduler 调度 Get::call() 方法，如实现活动 2（378）所示。MQ_Proxy::get() 方法返回一个值，因此 Message_Future 会返回给调用它的客户端：

```
class Message_Future {
public:
// Binds <this> and <f> to the same <Msg_Future_Imp.>
// Message_Future (const Message_Future &f);
// Initializes <Message_Future_Implementation> to
// point to <message> m immediately.
Message_Future (const Message &message);
// Creates a <Msg_Future_Imp.>
// Message_Future ();
// Binds <this> and <f> to the same
// <Msg_Future_Imp.>, which is created if necessary.
void operator= (const Message_Future &f);
// Block up to <timeout> time waiting to obtain result
// of an asynchronous method invocation. Throws
// <System_Ex> exception if <timeout> expires.
// Message result (Time_Value *timeout = 0) const;
private:
// <Message_Future_Implementation> uses the Counted
// Pointer idiom.
Message_Future_Implementation *future_impl_;
};
```

Message_Future 使用计数指针惯用法 [POSA1] 实现。该惯用法通过使用仅通过 Message_Future 句柄访问的引用计数 Message_Future_Implementation 主体，简化了动态分配的 C++ 对象的内存管理。

通常，客户端可以选择立即评估来自未来对象的结果值，在这种情况下，客户端会阻塞直到调度程序执行方法请求。相反，对活动对象上方法调用的返回结果的评估可以推迟。在这种情况下，客户端线程和执行方法的线程都可以异步进行。

- 在我们的网关示例中，在单独线程中运行的消费者处理程序可以选择阻塞，直到来自供应商的新消息到达：

```
MQ_Proxy message_queue;

// Obtain future and block thread until message arrives.
Message_Future future = message_queue.get ();
Message msg = future.result ();

// Transmit message to the consumer.
send (msg);
```

相反，如果消息不能立即获得，消费者处理程序可以存储来自 message_queue 的 Message_Future 返回值，并执行其他“簿记”任务，例如交换保持活动消息以确保其消费者仍然活跃。当消费者处理程序完成这些任务后，它可以阻塞，直到来自供应商的消息到达：

```
// Obtain a future (does not block the client).
Message_Future future = message_queue.get ();

// Do something else here...

// Evaluate future and block if result is not available.
Message msg = future.result ();
send (msg);
```

## 示例已解决

在我们的网关示例中，网关的供应商和消费者处理程序分别是远程供应商和消费者的本地代理 [POSA1] [GoF95]。供应商处理程序接收来自远程供应商的消息并检查消息中的地址字段。地址用作路由表中的键，用于标识哪个远程消费者将接收该消息。

路由表维护一个消费者处理程序映射，每个处理程序负责通过单独的 TCP 连接将消息传递给其远程消费者。为了处理各种 TCP 连接上的流量控制，每个消费者处理程序都包含一个使用 Active Object 模式实现的消息队列。这种设计解耦了供应商和消费者处理程序，使它们可以并发运行并独立阻塞。

![](img/684ff3675353cc8b1d0fe86cb788627a_419_0.png)

Consumer_Handler 类定义如下：

```
class Consumer_Handler {
public:
// Constructor spawns the active object's thread.
Consumer_Handler ();
// Put the message into the queue.
void put (const Message &msg) { msg_q_.put (msg); }
private:
MQ_Proxy msg_q_; // Proxy to the Active Object.
SOCK_Stream connection_; // Connection to consumer.
// Entry point into the new thread.
static void *svc_run (void *arg);
};
```

在其自身线程中运行的 Supplier_Handler 可以将消息放入相应 Consumer_Handler 的消息队列活动对象中：

```
void Supplier_Handler::route_message (const Message *msg)
{
  // Locate the appropriate consumer based on the
  // address information in <Message>.
  Consumer_Handler *consumer_handler =
    routing_table_.find (msg.address ());
  // Put the Message into the Consumer Handler's queue.
  consumer_handler->put (msg);
}
```

为了处理插入到其队列中的消息，每个 Consumer_Handler 在其构造函数中使用 Thread_Manager 包装门面 (47) 来生成单独的控制线程：

```
Consumer_Handler::Consumer_Handler ()
{
  // Spawn a separate thread to get messages from the
  // message queue and send them to the consumer.
  Thread_Manager::instance ()->spawn (svc_run, this);
  // ...
}
```

这个新线程执行 svc_run() 方法入口点，该入口点获取供应商处理程序线程放入队列中的消息，并通过 TCP 连接将它们发送给消费者：

```
void *Consumer_Handler::svc_run (void *args) {
  Consumer_Handler *this_obj =
    static_cast<Consumer_Handler *> (args);
  for (;;) {
    // Block thread until a <Message> is available.
    Message *msg = this_obj->msg_queue_->get ()->result ();
    // Transmit <Message> to the consumer over the
    // TCP connection.
    this_obj->connection_->send (msg, msg.length ());
  }
}
```

每个 Consumer_Handler 对象都使用作为活动对象实现并在其自身线程中运行的消息队列。因此，其 send() 操作可以阻塞而不会影响其他 Consumer_Handler 对象的服务质量。





## Variants

### 多角色

If an active object implements multiple roles, each used by particular types of client, a separate proxy can be introduced for each role. By using the Extension Interface pattern [141], clients can obtain the proxies they need. This design helps separate concerns because a client only sees the particular methods of an active object it needs for its own operation, which further simplifies an active object’s evolution. For example, new services can be added to the active object by providing new extension interface proxies without changing existing ones. Clients that do not need access to the new services are unaffected by the extension and need not even be recompiled.

如果活动对象实现多个角色，每个角色由特定类型的客户端使用，可以为每个角色引入一个单独的代理。通过使用扩展接口模式 [141]，客户端可以获取所需的代理。这种设计有助于关注点分离，因为客户端只能看到活动对象中其自身操作所需的特定方法，这进一步简化了活动对象的演进。例如，可以通过提供新的扩展接口代理来向活动对象添加新服务，而无需更改现有代理。不需要访问新服务的客户端不受扩展的影响，甚至不需要重新编译。

### 集成调度器

To reduce the number of components needed to implement the Active Object pattern, the roles of the proxy and servant can be integrated into its scheduler component. Likewise, the transformation of a method call on a proxy into a method request can also be integrated into the scheduler. However, servants still execute in a different thread than proxies.

为了减少实现活动对象模式所需的组件数量，代理和仆从的角色可以集成到其调度器组件中。同样，将代理上的方法调用转换为方法请求也可以集成到调度器中。但是，仆从仍然在与代理不同的线程中执行。

- Here is an implementation of the message queue using an integrated scheduler:

- 以下是使用集成调度器的消息队列实现：

```
class MQ_Scheduler {
public:
    MQ_Scheduler (size_t size)
    : servant_ (size), act_list_ (size) { }
    // ... other constructors/destructors, etc.
    void put (const Message m) {
        Method_Request *mr = new Put (&servant_, m);
        act_list_.insert (mr);
    }
    Message_Future get () {
        Message_Future result;
        Method_Request *mr = new Get (&servant_, result);
        act_list_.insert (mr);
        return result;
    }
    // Other methods ...
private:
    MQ_Servant servant_;
    Activation_List act_list_;
}; // ...
```

By centralizing the point at which method requests are generated, the Active Object pattern implementation can be simplified because it has fewer components. The drawback, of course, is that a scheduler must know the type of the servant and proxy, which makes it hard to reuse the same scheduler for different types of active objects.

通过集中生成方法请求的点，活动对象模式的实现可以简化，因为它的组件更少。当然，缺点是调度器必须知道仆从和代理的类型，这使得很难为不同类型的活动对象重用同一个调度器。

### 消息传递

A further refinement of the integrated scheduler variant is to remove the proxy and servant altogether and use direct message passing between the client thread and the active object's scheduler thread.

集成调度器变体的进一步改进是完全删除代理和仆从，并使用客户端线程与活动对象调度器线程之间的直接消息传递。

For example, consider the following scheduler implementation:

例如，考虑以下调度器实现：

```
class Scheduler {
public:
  Scheduler (size_t size): act_list_ (size) { }
  // ... other constructors/destructors, etc.
  void insert (Message_Request *message_request) {
    act_list_.insert (message_request);
  }
  virtual void dispatch () {
    for (;;) {
      Message_Request *mr;
      // Block waiting for next request to arrive.
      act_list_.remove (mr);
      // Process the message request <mr>...
    }
  }
  // ...
private:
  Activation_List act_list_;
  // ...
};
```

In this variant, there is no proxy, so clients create an appropriate type of message request directly and call insert() themselves, which enqueues the request into the activation list. Likewise, there is no servant, so the dispatch() method running in a scheduler's thread simply dequeues the next message request and processes the request according to its type.

在此变体中，没有代理，因此客户端直接创建适当类型的消息请求并自行调用 insert()，这将请求入队到激活列表中。同样，没有仆从，因此在调度器线程中运行的 dispatch() 方法只是出队下一个消息请求并根据其类型处理请求。

In general, it is easier to develop a message-passing mechanism than it is to develop an active object because there are fewer components. Message passing can be more tedious and error-prone, however, because application developers, not active object developers, must program the proxy and servant logic. As a result, message passing implementations are less type-safe than active object implementations because their interfaces are implicit rather than explicit. In addition, it is harder for application developers to distribute clients and servers via message passing because there is no proxy to encapsulate the marshalling and demarshalling of data.

一般来说，开发消息传递机制比开发活动对象更容易，因为组件更少。然而，消息传递可能更加繁琐且容易出错，因为应用程序开发人员，而非活动对象开发人员，必须编程代理和仆从逻辑。因此，消息传递实现不如活动对象实现类型安全，因为它们的接口是隐式的而非显式的。此外，应用程序开发人员通过消息传递分发客户端和服务器也更加困难，因为没有代理来封装数据的封送和反封送。

### 多态未来 [LK95]

A polymorphic future allows parameterization of the eventual result type represented by the future and enforces the necessary synchronization. In particular, a polymorphic future describes a typed future that client threads can use to retrieve a method request's result. Whether a client blocks on a future depends on whether or not a result has been computed.

多态未来允许参数化未来所代表的最终结果类型，并强制执行必要的同步。特别是，多态未来描述了客户端线程可用于检索方法请求结果的类型化未来。客户端是否在未来上阻塞取决于是否已计算出结果。

- The following class is a polymorphic future template for C++:

- 以下类是 C++ 的多态未来模板：

```
template <class TYPE>
class Future {
  // This class can be used to return results from
  // two-way asynchronous method invocations.

public:
  // Constructor and copy constructor that binds <this>
  // and <r> to the same <Future> representation.
  Future ();
  Future (const Future<TYPE> &r);

  // Destructor.
  ~Future ();

  // Assignment operator that binds <this> and <r> to
  // the same <Future> representation.
  void operator = (const Future<TYPE> &r);

  // Cancel a <Future> and reinitialize it.
  void cancel ();

  // Block up to <timeout> time waiting to obtain result
  // of an asynchronous method invocation. Throws
  // <System_Ex> exception if <timeout> expires.
  TYPE result (Time_Value *timeout = 0) const;

private:
  // ...
};
```

A client can use a polymorphic future as follows:

客户端可以按以下方式使用多态未来：

```
try {
    // Obtain a future (does not block the client).
    Future<Message> future = message_queue.get ();
    // Do something else here...
    // Evaluate future and block for up to 1 second
    // waiting for the result to become available.
    Time_Value timeout (1);
    Message msg = future.result (&timeout);
    // Do something with the result ...
} catch (System_Ex &ex) {
    if (ex.status () == ETIMEDOUT) /* handle timeout */
}
```

### 定时方法调用

The activation list illustrated in implementation activity 3 (379) defines a mechanism that can bound the amount of time a scheduler waits to insert or remove a method request. Although the examples we showed earlier in the pattern do not use this feature, many applications can benefit from timed method invocations. To implement this feature we can simply export the timeout mechanism via schedulers and proxies.

实现活动 3 (379) 中所示的激活列表定义了一种机制，可以限制调度器等待插入或删除方法请求的时间量。尽管我们在模式中之前展示的示例未使用此功能，但许多应用程序可以从定时方法调用中受益。要实现此功能，我们可以简单地通过调度器和代理导出超时机制。

- In our gateway example, the MQ_Proxy can be modified so that its methods allow clients to bound the amount of time they are willing to wait to execute:

- 在我们的网关示例中，可以修改 MQ_Proxy，使其方法允许客户端限制其愿意等待执行的时间量：

```
class MQ_Proxy {
public:
    // Schedule <put> to execute, but do not block longer
    // than <timeout> time. Throws <System_Ex>
    // exception if <timeout> expires.
    void put (const Message &msg,
              Time_Value *timeout = 0);
    // Return a <Message>_Future as the "future" result of
    // an asynchronous <get>_method on the active object,
    // but do not block longer than <timeout> amount of
    // time. Throws the <System_Ex> exception if
    // <timeout> expires.
    Message_Future get (Time_Value *timeout = 0);
};
```

If timeout is 0 both get() and put() will block indefinitely until Message is either removed from or inserted into the scheduler's activation list, respectively. If timeout expires, the System_Ex exception defined in the Wrapper Facade pattern (47) is thrown with a status() value of TIMEDOUT and the client must catch it.

如果超时为 0，get() 和 put() 将无限期阻塞，直到消息分别从调度器的激活列表中移除或插入为止。如果超时过期，将抛出 Wrapper Facade 模式 (47) 中定义的 System_Ex 异常，其 status() 值为 TIMEDOUT，客户端必须捕获它。

To complete our support for timed method invocations, we also must add timeout support to the MQ_Scheduler:

为了完善对定时方法调用的支持，我们还必须为 MQ_Scheduler 添加超时支持：

```
class MQ_Scheduler {
public:
  // Insert a method request into the <Activation_List>
  // This method runs in the thread of its client, i.e.
  // in the proxy's thread, but does not block longer
  // than <timeout> amount of time. Throws the
  // <System_Time_Exception> if the <timeout> expires.
  void insert (Method_Request &request,
               Time_Value *timeout);
};
```

### 分布式活动对象

In this variant a distribution boundary exists between a proxy and a scheduler, rather than just a threading boundary. This pattern variant introduces two new partners:

在此变体中，代理和调度器之间存在分布边界，而不仅仅是线程边界。此模式变体引入了两个新伙伴：

- A client-side proxy plays the role of a stub, which marshals method parameters into a method request that is sent across a network and executed by a servant in a separate server address space.

- 客户端代理扮演存根的角色，它将方法参数封送为方法请求，该请求通过网络发送并在独立服务器地址空间中的仆从上执行。

- A server-side skeleton, which demarshals method request parameters before they are passed to a server's servant method.

- 服务器端骨架，在将方法请求参数传递给服务器的仆从方法之前对其进行反封送。

The Distributed Active Object pattern variant is therefore similar to the Broker pattern [POSA1]. The primary difference is that a Broker usually coordinates the processing of many objects, whereas a distributed active object just handles a single object.

因此，分布式活动对象模式变体类似于 Broker 模式 [POSA1]。主要区别在于，Broker 通常协调许多对象的处理，而分布式活动对象仅处理单个对象。

### 线程池活动对象

This generalization of the Active Object pattern supports multiple servant threads per active object to increase throughput and responsiveness. When not processing requests, each servant thread in a thread pool active object blocks on a single activation thread. The active object scheduler assigns a new method request to an available servant thread in the pool as soon as one is ready to be executed.

活动对象模式的这种泛化支持每个活动对象有多个仆从线程，以提高吞吐量和响应能力。在不处理请求时，线程池活动对象中的每个仆从线程都会在单个激活线程上阻塞。活动对象调度器会在方法请求准备好执行时，立即将其分配给池中可用的仆从线程。

A single servant implementation is shared by all the servant threads in the pool. This design cannot therefore be used if the servant methods do not protect their internal state via some type of synchronization mechanism, such as a mutex.

池中所有仆从线程共享单个仆从实现。因此，如果仆从方法不通过某种同步机制（例如互斥量）保护其内部状态，则无法使用此设计。





关于活动对象的其他变体，请参见 [Lea99a] 中的第 5 章：并发控制和第 6 章：线程中的服务。

## 已知用途

ACE 框架 [Sch97]。ACE 框架中提供了活动对象模式中方法请求、激活列表和未来组件的可重用实现。ACE 中的相应类称为 ACE_Method_Request、ACE_Activation_Queue 和 ACE_Future。这些组件已被用于实现许多生产级并发和网络系统 [Sch96]。

Siemens MedCom。西门子 MedCom 框架中使用了活动对象模式，该框架为电子医学影像系统提供了一个黑盒组件化框架。MedCom 将活动对象模式与命令处理器模式 [POSA1] 结合使用，以简化访问各种医疗服务器上患者信息的客户端窗口应用程序 [JWS98]。

Siemens FlexRouting - 自动呼叫分配 [Flex98]。此呼叫中心管理系统使用活动对象模式的线程池变体。呼叫中心提供的服务作为各自的应用程序实现。例如，可能有热线应用程序、订购应用程序和产品信息应用程序，具体取决于提供的服务类型。这些应用程序支持为各种客户请求服务的操作人员。这些应用程序的每个实例都是一个独立的仆人组件。一个名为“FlexRouter”的组件（对应于调度程序）会自动将传入的客户请求分派给可以处理这些请求的操作员应用程序。

Java JDK 1.3 在 java.util.Timer 和 java.util.TimerTask 类中引入了一种并发执行基于计时器任务的机制。当任务的计划执行时间到达时，即执行该任务。具体来说，Timer 为客户端提供不同的调度函数，允许它们指定任务何时以及以何频率执行。一次性任务很简单，而重复任务可以按固定间隔安排。调度调用在客户端线程中执行，而任务本身在由 Timer 对象拥有的线程中执行。Timer 的内部任务队列由锁保护，因为上述两个线程会并发地对其进行操作。任务队列实现为优先队列，以便可以高效地识别下一个即将到期的 TimerTask。计时器线程只需等待直到到期。没有显式的守卫方法和谓词，因为确定任务何时“准备好执行”仅取决于计划时间的到达。

任务作为 TimerTask 的子类实现，重写其 run() 钩子方法。TimerTask 子类通过仅提供一个类和一个接口方法（通过 TimerTask.run()）来统一方法请求和仆人背后的概念。

上述方案简化了活动对象机制，以用于定时执行。没有代理，客户端直接调用调度程序——即 Timer 对象。客户端不调用普通方法，因此并发性不透明。此外，run() 方法没有关联的返回值或未来对象。应用程序可以通过构建多个 Timer 对象（每个拥有自己的线程和任务队列）来使用多个活动对象。

**餐厅里的厨师。** 活动对象模式的一个现实生活示例存在于餐厅中。服务员将客户的食物请求交给厨师，并在食物准备期间异步继续为其他客户提供服务。厨师通过某种工作列表跟踪客户的食物请求。然而，厨师可能会以不同于请求到达的顺序烹饪食物请求，以最有效地利用可用资源，例如炉灶、锅或平底锅。当食物烹饪完成后，厨师将结果连同原始请求一起放在柜台上，以便服务员可以会合取餐并为客户提供服务。

## 后果

活动对象模式提供以下 **优点**：

- 增强应用程序并发性并简化同步复杂性。通过允许客户端线程和异步方法执行同时运行来增强并发性。通过使用调度程序来评估同步约束，以根据仆人的状态保证对仆人的串行化访问，从而简化同步复杂性。

- 透明地利用可用的并行性。如果硬件和软件平台能够高效支持多个 CPU，此模式可以允许多个活动对象并行执行，仅受其同步约束的限制。

- 方法执行顺序可以与方法调用顺序不同。异步调用的方法根据其守卫定义的同步约束和调度策略执行。因此，方法执行顺序可以与方法调用顺序不同。这种解耦可以帮助提高应用程序性能和灵活性。

但是，活动对象模式存在几个缺点：

- 性能开销。取决于活动对象调度程序的实现方式——例如，在用户空间与内核空间 [Schu95] 之间——在调度和执行活动对象方法调用时，可能会发生上下文切换、同步和数据移动开销。一般来说，活动对象模式最适用于相对粗粒度的对象。相比之下，如果对象是细粒度的，与相关并发模式（如监视器对象（399））相比，活动对象的性能开销可能过大。

- 调试复杂。由于各种活动对象调度程序和底层操作系统线程调度程序的并发性和非确定性，使用活动对象模式的程序很难调试。特别是，方法请求守卫决定执行顺序。然而，这些守卫的行为可能难以理解和调试。定义不当的守卫可能导致饥饿，即某些方法请求永远不会执行。此外，程序调试器可能不充分支持多线程应用程序。

## 另请参见

监视器对象模式（399）确保在线程安全的被动对象中一次只执行一个方法，无论有多少个线程并发调用该对象的方法。一般来说，监视器对象比活动对象更高效，因为它们产生的上下文切换和数据移动开销较少。但是，使用监视器对象模式在客户端和服务器线程之间添加分发边界更加困难。

将“示例已解决”部分中的活动对象模式解决方案与监视器对象模式中提出的解决方案进行比较很有启发性。两种解决方案都具有相似的整体应用程序架构。特别是，Supplier_Handler 和 Consumer_Handler 实现几乎相同。

主要区别在于，活动对象模式中的 Message_Queue 支持复杂的方法请求排队和调度策略。同样，由于活动对象在与客户端不同的线程中执行，存在某些情况，活动对象可以通过异步执行多个操作来提高整体应用程序并发性。当这些操作完成时，客户端可以通过未来对象 [Hal85] [LS88] 获取其结果。

另一方面，与活动对象模式相比，使用监视器对象模式实现时，Message_Queue 本身更容易编程，并且通常更高效。

Reactor 模式（179）负责对多个事件处理程序进行解复用和分发，这些处理程序在可以在不阻塞的情况下启动操作时触发。此模式通常用于替代活动对象模式，以向被动对象安排回调操作。活动对象也可以与 Reactor 模式结合使用，以形成半同步/半异步模式（423）。

半同步/半异步模式（423）将系统中的同步 I/O 与异步 I/O 解耦，以简化并发编程工作而不降低执行效率。此模式的变体使用活动对象模式实现其同步任务层，使用 Reactor 模式（179）实现异步任务层，并使用生产者-消费者模式 [Lea99a]（例如 Pipes and Filters 模式 [POSA1] 的变体或监视器对象模式（399））实现排队层。

命令处理器模式 [POSA1] 将请求的发出与其执行分开。命令处理器（对应于活动对象模式的调度程序）维护待处理的服务请求，这些请求作为命令 [GoF95] 实现。命令在供应者上执行，供应者对应于仆人。然而，命令处理器模式不关注并发性。事实上，客户端、命令处理器和供应者通常位于同一控制线程中。同样，没有代表仆人向客户端的代理。客户端创建命令并直接将其传递给命令处理器。




Broker 模式 [POSA1] 定义了与 Active Object 模式许多相同的组件。特别是，客户端通过代理访问代理，服务器通过仆人实现远程对象。Broker 与 Active Object 之间的一个区别是，在 Broker 模式中，代理和仆人之间存在分发边界，而 Active Object 模式中代理和仆人之间存在线程边界。另一个区别是，活动对象通常只有一个仆人，而代理可以有多个仆人。

### 致谢

将 Active Object 记录为模式的工作起源于 Greg Lavender [PLoPD2]。Ward Cunningham 帮助塑造了这个版本的 Active Object 模式。Bob Laferriere 和 Rainer Blome 提供了有用的建议，改进了模式 *实现* 部分的清晰度。感谢 Doug Lea 在 [Lea99a] 中提供了许多额外的见解。

## 监视器对象

监视器对象设计模式同步并发方法执行，以确保同一时间只有一个方法在对象内运行。它还允许对象的方法协作地调度其执行序列。

### 别名：线程安全的被动对象

### 示例

让我们重新考虑 Active Object 模式 [369] 中描述的通信网关的设计。4

![](img/684ff3675353cc8b1d0fe86cb788627a_431_0.png)

网关进程是一个中介者 [GoF95]，包含多个提供者和消费者处理程序对象。这些对象在独立线程中运行，并将消息从一个或多个远程提供者路由到一个或多个远程消费者。当提供者处理程序线程从远程提供者接收消息时，它使用消息中的地址字段来确定相应的消费者处理程序。然后，处理程序的线程将消息传递给其远程消费者。

4. 关于网关及其关联组件的深入讨论，我们建议在阅读本模式之前先阅读 Active Object 模式 [369]。

当提供者和消费者位于不同主机上时，网关使用面向连接的协议（例如 TCP [Ste93]）来提供可靠的消息传递和端到端流量控制。流量控制是一种协议机制，当发送方生成消息的速度快于接收方处理速度时，会阻塞发送方。然而，整个网关在等待出站 TCP 连接上的流量控制缓解时不应阻塞。特别是，应继续处理入站 TCP 连接，并应继续通过任何非流量控制的 TCP 连接发送消息。

为最大限度地减少阻塞，每个消费者处理程序可以包含一个线程安全的消息队列。每个队列缓冲其从提供者处理程序线程接收到的新路由消息。这种设计将网关进程中的提供者处理程序线程与消费者处理程序线程解耦，以便所有线程可以并发运行，并在各种 TCP 连接上发生流量控制时独立阻塞。

实现线程安全消息队列的一种方法是应用 Active Object 模式 (369)，以解耦用于调用方法的线程与用于执行方法的线程。然而，如果此模式引入的整个基础设施是不必要的，Active Object 可能不合适。例如，消息队列的 enqueue 和 dequeue 方法可能不需要复杂的调度策略。在这种情况下，实现 Active Object 模式的方法请求、调度器和激活列表参与者会带来不必要的性能开销和编程工作量。

相反，线程安全消息队列的实现必须高效，以避免不必要地降低性能。为避免提供者和消费者处理程序实现之间的紧密耦合，该机制对提供者处理程序的实现者也应是透明的。否则，独立地改变任一实现都将变得极其复杂。

### 上下文

多个控制线程并发访问同一对象。

### 问题

许多应用程序包含对象，其方法由多个客户端线程并发调用。这些方法通常会修改其对象的状态。因此，对于此类并发应用程序的正确执行，有必要同步和调度对对象的访问。

针对这一问题，必须解决四种力量：

- 为关注点分离并保护对象状态免受不受控制的更改，面向对象程序员习惯于仅通过接口方法访问对象。扩展此面向对象编程模型以保护对象数据免受不受控制的并发更改（即竞态条件）相对简单。因此，对象的接口方法应定义其同步边界，且同一时间同一对象内只能有一个方法处于活动状态。

- 如果客户端必须显式获取和释放低级同步机制（如信号量、互斥量或条件变量 [IEEE96]），则并发应用程序更难以编程。因此，对象应负责确保任何需要同步的方法都能透明地串行化，而无需客户端显式干预。

- 如果对象的方法在执行期间必须阻塞，则它们应能够自愿放弃其控制线程，以便其他客户端线程调用的方法可以访问该对象。此属性有助于防止死锁，并使利用硬件和软件平台上可用的并发机制成为可能。

- 当方法自愿放弃其控制线程时，必须使其对象处于稳定状态，即对象特定的不变量必须成立。同样，方法只有在对象处于稳定状态时才能在对象内恢复其执行。

### 解决方案

同步对对象方法的访问，以便同一时间只能有一个方法执行。

详细来说：对于由多个客户端线程并发访问的每个对象，将其定义为监视器对象。客户端只能通过监视器对象的同步方法来访问其定义的函数。为防止其内部状态出现竞态条件，同一时间监视器对象内只能运行一个同步方法。为串行化对对象状态的并发访问，每个监视器对象包含一个监视器锁。同步方法可以根据与监视器对象关联的一个或多个监视器条件，确定其挂起和恢复执行的情况。

### 结构

监视器对象模式中有四个参与者：
监视器对象导出一个或多个方法。为保护监视器对象的内部状态免受不受控制的更改和竞态条件，所有客户端都必须仅通过这些方法访问监视器对象。每个方法在调用它的客户端的线程中执行，因为监视器对象没有自己的控制线程。5

同步方法实现监视器对象导出的线程安全函数。为防止竞态条件，同一时间监视器对象内只能执行一个同步方法。此规则适用于无论并发调用对象同步方法的线程数量，还是对象类中同步方法的数量。

- 网关应用程序中消费者处理程序的消息队列可以通过将其 put() 和 get() 操作转换为同步方法来实现为监视器对象。这种设计确保路由消息可以由多个线程并发插入和删除，而不会损坏队列的内部状态。

| 类 | 协作者 | 类 | 协作者 |
|---|---|---|---|
| 监视器对象 | 同步方法 | 同步方法 | 监视器锁 监视器条件 |
| 职责 | | 职责 | |
| 定义并发访问的对象 | | 实现监视器对象的公开可访问方法 | |

每个监视器对象包含其自身的监视器锁。同步方法使用此锁来按对象为基础串行化方法调用。每个同步方法在进入或退出对象时必须获取并释放对象的监视器锁。此协议确保每当同步方法执行访问或修改其对象状态的操作时，都持有监视器锁。



监视器条件。在独立线程中运行的多个同步方法可以通过相互等待和通知与其监视器对象关联的监视器条件，来协作安排其执行顺序。同步方法使用其监视器锁结合其监视器条件来确定其应暂停或恢复处理的情形。

| 类 | 协作者 | 类 | 协作者 |
| :--- | :--- | :--- | :--- |
| 监视器锁 | | 监视器条件 | 监视器锁 |
| 职责 确保在任何给定时间点，监视器对象中只有一个同步方法可以执行 | | 职责 允许同步方法确定其应暂停或恢复处理的情形 | |

在网关应用中，POSIX 互斥量 [IEEE96] 可用于实现消息队列的监视器锁。一对 POSIX 条件变量可用于实现消息队列的非空和非满监视器条件：

- 当消费者处理程序线程尝试从空消息队列中出队一条路由消息时，队列的 get() 方法必须原子地释放监视器锁并在非空监视器条件上挂起自身。它将保持挂起状态，直到队列不再为空，这发生在供应商处理程序线程向队列中插入一条消息时。

- 当供应商处理程序线程尝试将消息入队到已满队列时，队列的 put() 方法必须原子地释放监视器锁并在非满监视器条件上挂起自身。它将保持挂起状态，直到队列不再已满，这发生在消费者处理程序从消息队列中移除一条消息时。

请注意，非空和非满监视器条件共享同一个监视器锁。

监视器对象模式的结构在以下类图中说明：

![](img/684ff3675353cc8b1d0fe86cb788627a_436_0.png)

## 动态

监视器对象模式中参与者之间的协作分为四个阶段：

- 同步方法调用与序列化。当客户端线程 T1 在监视器对象上调用同步方法时，该方法必须首先获取对象的监视器锁。只要线程 T2 中的另一个同步方法正在监视器对象内执行，就无法获取监视器锁。在这种情况下，客户端线程 T1 将阻塞，直到同步方法获取锁。一旦 T1 调用的同步方法执行完毕，监视器锁即被释放，以便其他线程调用的其他同步方法可以访问监视器对象。

- 同步方法线程挂起。如果同步方法必须阻塞或无法以其他方式立即取得进展，它可以在其监视器条件之一上等待。这会导致它暂时“离开”监视器对象 [Hoare74]。监视器对象实现负责确保在切换到另一个线程之前处于稳定状态。当同步方法离开监视器对象时，客户端线程在该监视器条件上被挂起，监视器锁由操作系统的线程调度器原子地释放。现在，另一个线程中的另一个同步方法可以在监视器对象内执行。

- 监视器条件通知。同步方法可以通知一个监视器条件。此操作会唤醒先前在该监视器条件上挂起自身的同步方法的线程。同步方法还可以通知先前在监视器条件上挂起其线程的所有其他同步方法。在这种情况下，所有线程都会被唤醒，并且一次只有一个线程可以获取监视器锁并在监视器对象内运行。

- 同步方法线程恢复。一旦挂起的同步方法线程被通知，其执行可以在等待监视器条件的点处恢复。操作系统线程调度器隐式执行此恢复。在通知的线程“重新进入”监视器对象并在同步方法中恢复执行之前，监视器锁会被原子地重新获取。

![](img/684ff3675353cc8b1d0fe86cb788627a_437_0.png)

## 实现

四项活动说明了如何实现监视器对象模式。

- 1 定义监视器对象的接口方法。监视器对象的接口向客户端导出一组方法。接口方法通常是同步的，即同一时间只有一个方法可以由特定监视器对象内的线程执行。

在我们的网关示例中，每个消费者处理程序包含一个消息队列和一个 TCP 连接。消息队列可以实现为监视器对象，用于缓冲其从供应商处理程序线程接收的消息。这种缓冲有助于防止整个网关进程在消费者处理程序线程遇到与其远程消费者的 TCP 连接上的流量控制时阻塞。以下 C++ 类定义了我们消息队列监视器对象的接口：

```
class Message_Queue {
public:
  enum { MAX_MESSAGES = /* ... */ };
  // The constructor defines the maximum number
  // of messages in the queue. This determines
  // when the queue is 'full.'
  Message_Queue (size_t max_messages = MAX_MESSAGES);
  // Put the <Message> at the tail of the queue.
  // If the queue is full, block until the queue
  // is not full.
  /* synchronized */ void put (const Message &msg);
  // Get the <Message> from the head of the queue
  // and remove it. If the queue is empty,
  // block until the queue is not empty.
  /* synchronized */ Message get ();
  // True if the queue is empty, else false.
  /* synchronized */ bool empty () const;
  // True if the queue is full, else false.
  /* synchronized */ bool full () const;
private:
  // ... described later ...
};
```

Message_Queue 监视器对象接口导出四个同步方法。empty() 和 full() 方法是谓词，客户端可以使用它们来区分三个内部队列状态：空、满、以及既非空也非满。put() 和 get() 方法分别将消息入队和出队，如果队列已满或为空，则会阻塞。

- 2 定义监视器对象的实现方法。监视器对象通常包含内部实现方法，同步接口方法使用这些方法来执行对象的功能。这种设计有助于将监视器对象的核心功能与其同步和调度逻辑解耦。它还有助于避免对象内死锁和不必要的锁定开销。

基于线程安全接口模式 (345) 的两个约定可用于构建监视器对象中接口方法与实现方法之间的关注点分离：

  - 接口方法仅获取和释放监视器锁，并等待或通知某些监视器条件。否则，它们将控制权转发给执行监视器对象功能的实现方法。

  - 实现方法仅在被接口方法调用时执行工作。它们不获取和释放监视器锁，也不显式等待或通知监视器条件。

同样，根据线程安全接口模式，实现方法不应调用类接口中定义的任何同步方法。此限制有助于避免对象内方法死锁或不必要的同步开销。

在我们的网关中，Message_Queue 类定义了四个实现方法：put_i()、get_i()、empty_i() 和 full_i()：

```
class Message_Queue {
public:
// ... See above ...
private:
// Put the <Message> at the tail of the queue, and
// get the <Message> at its head, respectively.
void put_i (const Message &msg);
Message get_i ();
// True if the queue is empty, else false.
bool empty_i () const;
// True if the queue is full, else false.
bool full_i () const;
};
```




实现方法通常是非同步的。在调用阻塞调用时必须小心，因为调用实现方法的接口方法可能已经获取了监视器锁。因此，拥有锁的阻塞线程可能会无限期地延迟整个程序的进度。

### 3 定义监视器对象的内部状态和同步机制。

监视器对象包含定义其内部状态的数据成员。此状态必须受到保护，防止因未同步的并发访问导致的竞态条件造成损坏。因此，监视器对象包含一个监视器锁，用于串行化其同步方法的执行，以及一个或多个监视器条件，用于调度监视器对象内同步方法的执行。通常，对于以下每种情况都有一个单独的监视器条件：

- 同步方法必须挂起其处理以等待某些状态变化事件发生的情况；或
- 同步方法必须恢复其他线程的情况，这些线程的同步方法已在监视器条件上挂起了自身。

监视器对象方法的实现负责确保在释放锁之前处于稳定状态。稳定状态可以用不变式来描述，例如消息队列中所有元素都需要通过有效指针链接在一起。每当监视器对象方法在相应的条件变量上等待时，不变式必须成立。

同样，当监视器对象收到通知且操作系统线程调度器决定恢复其线程时，监视器对象方法的实现负责确保在继续之前不变式确实已满足。此检查是必要的，因为其他线程可能在通知和恢复之间更改了对象的状态。因此，监视器对象必须确保在允许同步方法恢复执行之前满足不变式。

监视器锁可以使用互斥量来实现。互斥量会使协作线程等待，而持有互斥量的线程在临界区中执行代码。监视器条件可以使用条件变量来实现 [IEEE96]。线程可以使用条件变量使自身等待，直到发生特定事件或任意复杂的条件表达式达到特定稳定状态。条件表达式通常访问线程之间共享的对象或状态变量。它们可以用于实现受保护挂起模式 [Lea99a]。

在我们的网关示例中，Message_Queue 定义了其内部状态，如下所示：

```
class Message_Queue {
    // ... See above ....
    private:
    // ... See above ....

    // Internal Queue representation omitted, could be a
    // circular array or a linked list, etc. ...

    // Current number of <Message>s in the queue.
    size_t message_count_;

    // The maximum number <Message>s that can be
    // in a queue before it's considered "full."
    size_t max_messages_;

    // Mutex wrapper facade that protects the queue's
    // internal state from race conditions during
    // concurrent access.
    mutable Thread_Mutex monitor_lock_;

    // Condition variable wrapper facade used in
    // conjunction with <monitor_lock_> to make
    // synchronized method threads wait until the queue
    // is no longer empty.
    Thread_Condition not_empty_;

    // Condition variable wrapper facade used in
    // conjunction with <monitor_lock_> to make
    // synchronized method threads wait until the queue
    // is no longer full.
    Thread_Condition not_full_;
};
```

Message_Queue 监视器对象定义了三种类型的内部状态：

- 队列表示数据成员。这些数据成员定义内部队列表示。该表示在循环数组或链表中存储队列的内容，并附带确定队列是否为空、满或都不是所需的簿记信息。内部队列表示仅由 put_i()、get_i()、empty_i() 和 full_i() 实现方法操作。

- 监视器锁数据成员。Message_Queue 的同步方法使用 monitor_lock_ 来串行化其对队列内部表示状态的访问。监视器对象的锁在更改其状态时必须被持有，以确保其不变式得到满足。此监视器锁使用包装门面模式 (47) 中定义的平台无关的 Thread_Mutex 类实现。

- 监视器条件数据成员。监视器条件 is_full_ 和 is_empty_ 分别由 put() 和 get() 同步方法使用，当 Message_Queue 离开其满和空边界条件时，用于挂起和恢复自身。这些监视器条件使用包装门面模式 (47) 中定义的平台无关的 Thread_Condition 类实现。

### 4 实现监视器对象的所有方法和数据成员。以下两个子活动可用于实现上述定义的所有监视器对象方法和内部状态。

### 4.1 初始化数据成员。此子活动初始化特定于对象的数据成员，以及监视器锁和任何监视器条件。

- Message_Queue 的构造函数创建一个空队列并初始化监视器条件 not_empty_ 和 not_full_：

```
Message_Queue::Message_Queue (size_t max_messages)
    : not_full_ (monitor_lock_),
      not_empty_ (monitor_lock_),
      max_messages_ (max_messages),
      message_count_ (0) { /* ... */ }
```

在此示例中，两个监视器条件共享同一个 monitor_lock_。这种设计确保 Message_Queue 状态（例如 message_count_）得到正确串行化，以防止当多个线程同时尝试在队列上执行 put() 和 get() 时，竞态条件违反不变式。

### 4.2 应用线程安全接口模式。

在此子活动中，接口方法和实现方法根据线程安全接口模式 (345) 进行实现。

在我们的 Message_Queue 实现中，两对接口方法和实现方法用于检查队列是否为空（即不包含任何消息）或是否已满（即包含 max_messages_ 条消息）。我们先展示接口方法：

```cpp
bool Message_Queue::empty () const {
    Guard<Thread_Mutex> guard (monitor_lock_);
    return empty_i ();
}
```

```cpp
bool Message_Queue::full () const {
    Guard<Thread_Mutex> guard (monitor_lock_);
    return full_i ();
}
```

这些方法说明了线程安全接口模式 (345) 的一个简单示例。它们使用作用域锁定习惯用法 (325) 来获取和释放监视器锁，然后立即转发到其对应的实现方法：

```cpp
bool Message_Queue::empty_i () const {
    return message_count_ == 0;
}
```

```cpp
bool Message_Queue::full_i () const {
    return message_count_ == max_messages_;
}
```

根据线程安全接口模式，这些实现方法假设 monitor_lock_ 已被持有，因此它们只检查队列中的边界条件。

put() 方法将一个新的 Message（在主动对象模式 (369) 中定义的类）插入到队列的尾部。它是一个同步方法，说明了线程安全接口模式 (345) 的更复杂用法：

```cpp
void Message_Queue::put (const Message &msg) {
    // Use the Scoped Locking idiom to
    // acquire/release the monitor_lock_ upon
    // entry/exit to the synchronized method.
    Guard<Thread_Mutex> guard (monitor_lock_);

    // Wait while the queue is full.
    while (full_i ()) {
        // Release <monitor_lock> and suspend the
        // calling thread waiting for space in the queue.
        // The <monitor_lock> is reacquired
        // automatically when <wait> returns.
        not_full_.wait ();
    }

    // Enqueue the <Message> at the tail.
    put_i (msg);
    // Notify any thread waiting in <get> that
    // the queue has at least one <Message>.
    not_empty_.notify ();
} // Destructor of <guard> releases <monitor_lock>.
```

请注意，此公共同步 put() 方法仅执行序列化对监视器对象的访问并在队列已满时等待所需的同步和调度逻辑。一旦队列中有空间，put() 就会转发到 put_i() 实现方法。这会将消息插入队列并更新其簿记信息。此外，put_i() 不是同步的，因为 put() 方法在获取 monitor_lock_ 之前从不调用它。同样，put_i() 方法不需要检查队列是否已满，因为只要 full_i() 返回 true，它就不会被调用。

get() 方法从队列头部删除消息并将其返回给调用者：

```cpp
Message_Queue::get () {
    // Use the Scoped Locking idiom to
    // acquire/release the <monitor_lock> upon
    // entry/exit to the synchronized method.
    Guard<Thread_Mutex> guard (monitor_lock_);

    // Wait while the queue is empty.
    while (empty_i ()) {
        // Release <monitor_lock> and suspend the
        // calling thread waiting for a new <Message> to
        // be put into the queue. The <monitor_lock> is
        // reacquired automatically when <wait> returns.
        not_empty_.wait ();
    }

    // Dequeue the first <Message> in the queue
    // and update the <message_count>.
    Message m = get_i ();
}
```





```
// Notify any thread waiting in <put> that the
// queue has room for at least one <Message>.
not_full_.notify ();
return m;
// Destructor of <guard> releases <monitor_lock>.
}
```

如前所述，请注意同步的 `get()` 接口方法如何执行同步和调度逻辑，同时将出队功能转发给 `get_i()` 实现方法。

## 示例已解决

在内部，我们的网关包含两个类的实例，Supplier_Handler 和 Consumer_Handler。这些分别作为远程供应商和消费者的本地代理 [Gof95] [POSA1]。每个 Consumer_Handler 包含一个使用监视器对象模式实现的线程安全 Message_Queue 对象。这种设计解耦了供应商处理程序和消费者处理程序线程，使它们能够并发运行并独立阻塞。此外，通过在消息队列监视器对象内部嵌入和自动化同步，我们可以保护其内部状态免受损坏，保持不变量，并使客户免受低级同步问题的困扰。

Consumer_Handler 定义如下：

```
class Consumer_Handler {
public:
    // Constructor spawns a thread and calls <svc_run>.
    Consumer_Handler ();

    // Put <Message> into the queue monitor object,
    // blocking until there's room in the queue.
    void put (const Message &msg)
    {
        message_queue_.put (msg);
    }

private:
    // Message queue implemented as a monitor object.
    Message_Queue message_queue_;

    // Connection to the remote consumer.
    SOCK_Stream connection_;

    // Entry point to a distinct consumer handler thread.
    static void *svc_run (void *arg);
};
```

每个 Supplier_Handler 在其自身线程中运行，从其远程供应商接收消息并将消息路由到指定的远程消费者。路由通过检查每条消息中的地址字段来执行，该字段用作路由表中的键，该路由表将键映射到 Consumer_Handlers。

![](img/684ff3675353cc8b1d0fe86cb788627a_446_0.png)

每个 Consumer_Handler 负责通过其 put() 方法从供应商接收消息，并将每条消息存储在其 Message_Queue 监视器对象中：

```
void Supplier_Handler::route_message (const Message &msg)
{
    // Locate the appropriate <Consumer_Handler> based
    // on address information in the <Message>.
    Consumer_Handler *consumer_handler =
        routing_table_.find (msg.address ());

    // Put <Message> into the <Consumer_Handler>, which
    // stores it in its Message_Queue monitor object.
    consumer_handler->put (msg);
}
```

为处理 Supplier_Handlers 放入其消息队列中的消息，每个 Consumer_Handler 在其构造函数中使用 Wrapper Facade 模式（47）中定义的 Thread_Manager 类生成一个单独的控制线程，如下所示：

```
Consumer_Handler::Consumer_Handler ()
{
    // Spawn a separate thread to get messages from the
    // message queue and send them to the remote consumer.
    Thread_Manager::instance ()->spawn (svc_run, this);
}
```

这个新的 Consumer_Handler 线程执行 svc_run() 入口点。这是一个静态方法，它检索由 Supplier_Handler 线程放入其消息队列中的路由消息，并通过其 TCP 连接将它们发送到远程消费者：

```
void *Consumer_Handler::svc_run (void *args) {
    Consumer_Handler *this_obj =
        static_cast<Consumer_Handler *> (args);
    for (;;) {
        // Blocks on get() until next <Message> arrives.
        Message msg = this_obj->message_queue_.get ();
        // Transmit message to the consumer.
        this_obj->connection_->send (msg, msg.length ());
    }
}
```

SOCK_Stream 的 send() 方法可以在 Consumer_Handler 线程中阻塞。这不会影响其他 Consumer_Handler 或 Supplier_Handler 线程的服务质量，因为它不与其他线程共享任何数据。同样，Message_Queue::get() 可以阻塞而不影响其他线程的服务质量，因为 Message_Queue 是一个监视器对象。因此，Supplier_Handlers 可以通过其 put() 方法将新消息插入 Consumer_Handler 的 Message_Queue 中，而不会无限期阻塞。

## 变体

### 定时同步方法调用。

某些应用程序需要“定时”同步方法调用。此功能允许它们设置愿意等待同步方法进入其监视器对象临界区的时间上限。[Lea99a] 中描述的 Balking 模式可以使用定时同步方法调用来实现。

- 先前定义的 Message_Queue 监视器对象接口可以修改以支持定时同步方法调用：

```
class Message_Queue {
public:
    // Wait up to the <timeout> period to put <Message>
    // at the tail of the queue.
    void put
    (const Message &msg, Time_Value *timeout = 0);

    // Wait up to the <timeout> period to get <Message>
    // from the head of the queue.
    Message get (Time_Value *timeout = 0);
};
```

如果 timeout 为 0，则 get() 和 put() 都将无限期阻塞，直到消息被插入或从 Message_Queue 监视器对象中移除。如果超时周期非零且已过期，则会抛出 Timedout 异常。客户端必须准备好处理此异常。

以下说明了如何使用实现活动 3（408）中概述的 Thread_Condition 条件变量包装器的定时等待功能来实现 put() 方法：

```
void Message_Queue::put
    (const Message &msg, Time_Value *timeout)
// ... throw (Timedout) */
// ... before ...
while (full_)
    not_full_.wait (timeout);
// ... Same as before ...
}
```

当队列已满时，这个“定时” put() 方法会释放 monitor_lock_ 并挂起调用的 put 线程，以等待队列中出现空间或超时周期过去。当 wait() 返回时，monitor_lock_ 将自动重新获取，无论是否发生超时。

### 策略化锁定

策略化锁定模式（333）可以应用于使监视器对象实现更加灵活、高效、可重用和健壮。例如，可以使用策略化锁定来使用各种类型的监视器锁和监视器条件来配置监视器对象。

以下模板类使用泛型编程技术 [Aus98] 来参数化 Message_Queue 的同步方面：

```
template <class SYNCH_STRATEGY> class Message_Queue {
private:
    typename SYNCH_STRATEGY::Mutex monitor_lock_;
    typedef SYNCH_STRATEGY::Condition not_empty_;
    typedef SYNCH_STRATEGY::Condition not_full_;
};
// ...
```

然后，每个同步方法都按以下 empty() 方法所示进行修改：

```
template <class SYNCH_STRATEGY>
bool Message_Queue<SYNCH_STRATEGY>::empty () const {
    Guard<SYNCH_STRATEGY::Mutex> guard (monitor_lock_);
    return empty_i ();
}
```

为了参数化与 Message_Queue 关联的同步方面，我们可以定义一对类，MT_Synch 和 Null_Synch，它们定义了适当的 C++ 特性：

```
class MT_Synch {
public:
    // Synchronization traits.
    typedef Thread_Mutex Mutex;
    typedef Thread_Condition Condition;
};
```

```
class Null_Synch {
public:
    // Synchronization traits.
    typedef Null_Mutex Mutex;
    typedef Null_Thread_Condition Condition;
};
```

因此，要定义一个线程安全的 Message_Queue，我们只需使用 MT_Synch 策略对其进行参数化即可：

```
Message_Queue<MT_Synch> message_queue;
```

同样，要创建一个非线程安全的 Message_Queue，我们可以使用以下 Null_Synch 策略对其进行参数化：

```
Message_Queue<Null_Synch> message_queue;
```

请注意，在 C++ 中使用策略化锁定模式时，泛型组件类可能无法知道将为特定应用程序配置哪种同步策略。因此，重要的是要按照实现活动 4.2（411）中描述的 Thread-Safe Interface 模式（345）来应用，以确保对象内部方法调用（例如 put() 调用 full() 和 put_i()）避免自锁死并最小化锁定开销。

### 多角色

如果监视器对象实现多个角色，每个角色由不同类型的客户端使用，可以为每个角色引入一个接口。应用扩展接口模式（141）允许客户端获取所需的接口。这种设计



有助于关注点分离，因为客户端只能看到监视器对象为其自身操作所需的特定方法。这种设计进一步简化了监视器对象的演进。例如，可以通过提供新的扩展接口而无需更改现有接口，向活动对象添加新服务。不需要访问新服务的客户端因此不受扩展的影响。

## 已知用途

### Dijkstra 和 Hoare 风格的监视器

Dijkstra [Dij68] 和 Hoare [Hoare74] 定义了一种称为监视器的编程语言特性，它将函数及其内部变量封装为线程安全的模块。为了防止竞争条件，监视器包含一个锁，该锁一次只允许一个函数在监视器内处于活动状态。想要暂时离开监视器的函数可以在条件变量上阻塞。编程语言编译器有责任生成运行时代码，以实现和管理监视器及其条件变量。

### Java 对象

Java 中的主要同步机制基于 Dijkstra/Hoare 风格的监视器。每个 Java 对象都可以是一个包含监视器锁和单个监视器条件的监视器对象。Java 的监视器对于常见用例来说使用简单，因为它们允许线程通过方法调用接口隐式地串行化其执行，并通过对所有对象上定义的 `wait()`、`notify()` 和 `notifyAll()` 方法的调用来协调其活动。

然而，对于更复杂的用例，Java 语言结构的简单性可能会误导开发人员，使其认为并发编程比实际情况更容易。特别是，大量使用相互依赖的 Java 线程可能会产生复杂的相互关系、饥饿、死锁和过载。[Lea99a] 描述了许多用于在 Java 中处理简单和复杂并发用例的模式。

上述概述的 Java 语言同步结构可以在符合规范的 Java 虚拟机 (JVM) 内以多种方式实现。JVM 实现者必须在两种实现决策之间做出选择：

- 在 JVM 内部实现 Java 线程。如果线程在内部实现，JVM 对操作系统来说表现为一个单体任务。在这种情况下，JVM 可以自由决定何时挂起和恢复线程以及如何实现线程调度，只要它保持在 Java 语言规范的范围内即可。
- 将 Java 线程映射到本机操作系统线程。在这种情况下，Java 监视器可以利用底层平台的同步原语和调度行为。

内部线程实现的优势在于其平台独立性。然而，其劣势之一是无法利用硬件的并行性。因此，越来越多的 JVM 是通过将 Java 线程映射到本机操作系统线程来实现的。

### ACE 网关

示例解决部分中的示例基于 ACE 框架 [Sch96] 中包含的通信网关应用程序，该应用程序使用监视器对象来简化并发编程并提高多处理器上的性能。与 Dijkstra/Hoare 和 Java 监视器不同，后者是编程语言特性，网关中 Consumer_Handlers 使用的 Message_Queues 是可重用的 ACE C++ 组件，使用监视器对象模式实现。虽然 C++ 不直接将监视器对象作为语言特性支持，但 ACE 通过应用其他模式和惯用语（如 Guarded Suspension 模式 [Lea99a] 和 Scoped Locking (325) 惯用语）来实现监视器对象模式，如实现部分所述。

### 快餐店

监视器对象模式的一个现实生活示例发生在繁忙快餐店点餐时。客户是希望向收银员下单的客户端。一次只有一个客户与收银员交互。如果订单无法立即服务，客户会暂时靠边站立，以便其他客户可以下单。当订单准备好时，客户重新排在队列前面，并可以从收银员处取餐。

## 后果

监视器对象模式提供两个好处：

### 并发控制的简化

监视器对象模式为在协作线程之间共享对象提供了一个简洁的编程模型。例如，对象同步对应于方法调用。同样，客户端在对监视器对象调用方法时无需关心并发控制。将大多数所谓的被动对象（即借用其调用者的控制线程来执行其方法的对象）转换为监视器对象相对简单。

### 调度方法执行的简化

同步方法使用其监视器条件来确定在什么情况下应挂起或恢复其自身及协作监视器对象的执行。例如，方法可以挂起自身并等待在发生任意复杂条件时收到通知，而无需进行低效的轮询。此功能使监视器对象能够在单独的线程中协作地调度其方法。

监视器对象模式有以下四个缺陷：

使用单个监视器锁可能会限制可扩展性，因为当多个线程在监视器对象上串行化时会增加竞争。

监视器对象的功能与其同步机制之间的耦合导致了复杂的可扩展性语义。通过其独立的调度器参与者，将活动对象的 (369) 功能与其同步策略解耦相对简单。然而，监视器对象的同步和调度逻辑通常与其方法的功能紧密耦合。这种耦合通常使监视器对象比活动对象更高效。然而，它也使得在不修改监视器对象的方法实现的情况下更改其同步策略或机制变得困难。

由于继承异常问题 [MWY91]，也很难透明地从监视器对象继承。当子类需要不同的同步机制时，此问题会阻碍同步方法实现的重用。减少监视器对象中同步与功能耦合的一种方法是使用面向切面编程 [KLM+97] 或 Strategized Locking (333) 和 Thread-Safe Interface (345) 模式，如实现和变体部分所示。

嵌套监视器锁定。此问题与前述缺陷类似。当一个监视器对象嵌套在另一个监视器对象中时可能发生。

考虑以下两个 Java 类：

```java
class Inner {
  protected boolean cond_ = false;

  public synchronized void awaitCondition() {
    while (!cond_)
      try { wait(); }
      catch (InterruptedException e) { }
      // Any other code.
    }

  public synchronized void notifyCondition(boolean c) {
    cond = c;
    notifyAll();
  }
}

class Outer {
  protected Inner inner_ = new Inner();

  public synchronized void process() {
    inner_.awaitCondition();
  }

  public synchronized void set(boolean c) {
    inner_.notifyCondition(c);
  }
}
```

此代码说明了 Java 中嵌套监视器锁定问题的规范形式 [JS97a]。当 Java 线程在监视器的等待队列中阻塞时，它持有的所有锁都保留，除了放入队列的对象的锁。

考虑如果线程 T1 调用 Outer.process() 并因此在 Inner.awaitCondition() 的 wait() 调用中阻塞会发生什么。在 Java 中，Inner 和 Outer 类不共享其监视器锁。因此，waitCondition() 调用中的 wait() 语句将释放 Inner 监视器而保留 Outer 监视器。另一个线程 T2 无法获取 Outer 监视器，因为它被同步 process() 方法锁定。结果，Outer.set 无法将 Inner.cond_ 设置为 true，T1 将永远在 wait() 中阻塞。

可以通过在多个监视器条件之间共享监视器锁来避免嵌套监视器锁定。在基于 POSIX 条件变量 [IEEE96] 的监视器对象模式实现中，这很简单。在 Java 中，由于其简单



并发与同步模型，该模型将监视器锁与每个监视器对象紧密耦合。Java 中避免嵌套监视器锁定的惯用法在 [Lea99a] [US97a] 中有描述。

### 另请参阅

监视器对象模式是代码锁定模式 [McK95] 的面向对象类比，后者确保代码区域被串行化。在监视器对象模式中，代码区域是同步方法的实现。

监视器对象模式与活动对象模式（369）具有若干共同属性。例如，两种模式都可以同步和调度对象上并发调用的方法。然而，存在两个关键区别：

- 活动对象在与其客户端不同的线程中执行其方法，而监视器对象在其客户端线程中执行其方法。因此，活动对象可以执行更复杂（尽管代价更高）的调度，以重新排列其方法执行的顺序。

- 监视器对象通常将其同步逻辑与其方法的功能更紧密地耦合。相比之下，更容易将活动对象的功能与其同步策略解耦，因为它有一个独立的调度器。

将“示例已解决”部分中监视器对象模式的解决方案与活动对象模式中提出的解决方案进行比较很有启发性。两种解决方案具有相似的整体应用架构。特别是，Supplier_Handler 和 Consumer_Handler 的实现几乎相同。主要区别在于，使用监视器对象模式实现时，Message_queue 本身比使用活动对象模式更容易编程，并且通常更高效。

然而，如果需要更复杂的排队策略，活动对象模式可能更合适。同样，由于活动对象在与其客户端不同的线程中执行，存在某些情况：活动对象可以通过异步执行多个操作来提高整体应用程序并发性。当这些操作完成时，客户端可以通过 future [Hal85] [LS88] 获得其结果。

## 半同步/半异步

半同步/半异步架构模式解耦了并发系统中的异步和同步服务处理，以简化编程而不不当降低性能。该模式引入了两个相互通信的层，一个用于异步服务处理，一个用于同步服务处理。

### 示例

对性能敏感的并发应用程序，例如电信交换系统和航空电子任务计算机，执行同步和异步处理的混合，以协调不同类型的应用程序、系统服务和硬件。系统级软件（如操作系统）也具有类似特征。

BSD UNIX 操作系统 [MBKQ96] [Ste98] 是一个并发系统示例，用于协调标准 Internet 应用程序服务（如 FTP、INETD、DNS、TELNET、SMTP 和 HTTPD）与硬件 I/O 设备（如网络接口、磁盘控制器、终端用户终端和打印机）之间的通信。

![](img/684ff3675353cc8b1d0fe86cb788627a_455_0.png)

BSD UNIX 操作系统异步处理某些服务以最大化性能。例如，BSD UNIX 内核中的协议处理以异步方式运行，因为 I/O 设备由网络接口硬件触发的中断驱动。如果内核不立即处理这些异步中断，硬件设备可能会故障并丢弃数据包或损坏内存缓冲区。

尽管 BSD 操作系统内核由异步中断驱动，但使用异步机制（如中断或信号）开发应用程序和更高级别的系统服务很困难。特别是，编程、验证、调试和维护异步程序所需的工作量可能是禁止性的。例如，当中断意外抢占正在运行的计算时，异步性可能会导致微妙的时序问题和竞争条件。

为避免异步编程的复杂性，BSD UNIX 中的更高级别服务在多个进程中同步运行。例如，使用同步 read() 和 write() 系统调用的 FTP 或 TELNET Internet 服务可以阻塞，等待 I/O 操作完成。阻塞 I/O 反过来使开发人员能够在其线程的运行时堆栈中隐式维护状态信息和执行历史，而不是在必须由开发人员显式管理的单独数据结构中维护。

然而，在操作系统的上下文中，同步和异步处理并非完全独立。特别是，在 BSD UNIX 中同步执行的应用程序级 Internet 服务必须与异步运行的内核级协议处理协作。例如，HTTP 服务器调用的同步 read() 系统调用间接与到达以太网网络接口的数据的异步接收和协议处理协作。

BSD UNIX 开发中的一项关键挑战是构建异步和同步处理，以同时增强编程简单性和系统性能。特别是，异步应用程序的开发人员必须免受异步编程复杂细节的影响。然而，系统的整体性能不得因在 BSD UNIX 内核中使用低效的同步处理机制而下降。

### 上下文

一个既执行异步处理服务又执行同步处理服务且必须相互通信的并发系统。

### 问题

并发系统通常包含异步和同步处理服务的混合。系统程序员有强烈的动机使用异步性来提高性能。异步程序通常更高效，因为服务可以直接映射到异步机制，例如硬件中断处理程序或软件信号处理程序。

相反，应用程序开发人员有强烈的动机使用同步处理来简化其编程工作。同步程序通常较不复杂，因为某些服务可以被限制在处理序列的明确定义点运行。

因此，在指定既同步又异步执行服务的软件架构时，必须解决两种力量：

- 架构应设计为：希望获得同步处理简单性的应用程序开发人员无需处理异步性的复杂性。同样，必须最大化性能的系统开发人员无需处理同步处理的低效性。

- 架构应使同步和异步处理服务能够相互通信，而无需使其编程模型复杂化或不当降低其性能。

尽管对编程简单性和高性能的需求似乎是矛盾的，但在某些类型的并发系统中（特别是大规模或复杂的系统），解决这两种力量至关重要。

### 解决方案

将系统中的服务分解为两层 [POSA1]，即同步层和异步层，并在它们之间添加一个排队层，以调解异步层和同步层中服务之间的通信。

详细说明：在单独的线程或处理器中同步处理高层服务（例如长时间运行的数据库查询或文件传输），以简化并发编程。相反，异步处理低层服务（例如由网络接口硬件中断驱动的短期协议处理程序），以提高性能。如果驻留在单独的同步层和异步层中的服务必须通信或同步其处理，则允许它们通过排队层相互传递消息。

### 结构

半同步/半异步模式的结构遵循分层模式 [POSA1]，并包括四个参与者：

同步服务层执行高级别处理服务。同步层中的服务在单独的线程或进程中运行，在执行操作时可以阻塞。

- 我们操作系统示例中的 Internet 服务在单独的应用程序进程中运行。这些进程调用 read() 和 write() 操作来代表其 Internet 服务同步执行 I/O。

异步服务层执行较低级别的处理服务，这些服务通常源自一个或多个外部事件源。异步层中的服务在执行操作时不能阻塞，否则会不当降低其他服务的性能。

- BSD UNIX 操作系统内核中 I/O 设备和协议的处理在中断处理程序中以异步方式执行。这些处理程序运行至完成，即它们在完成之前不会阻塞或与其他线程同步其执行。

| 类 | 协作者 |
| :--- | :--- |
| 同步服务层 | 排队层 |
| 职责 | |
| 同步执行高级别处理服务 | |

| 类 | 协作者 |
| :--- | :--- |
| 异步服务层 | 排队层 外部事件源 |
| 职责 | |
| 异步执行低级别处理服务 | |

排队层提供了同步层和异步层中服务之间通信的机制。例如，包含数据和控制信息的消息由异步服务生成，然后在排队层中缓冲



用于后续由同步服务检索，反之亦然。队列层负责在消息从一个层传递到另一个层时通知该层中的服务。因此，队列层使异步层和同步层能够以“生产者/消费者”方式进行交互，类似于管道与过滤器模式 [POSA1] 所定义的结构。

- BSD UNIX操作系统提供了一个Socket层 [Ste98]。该层充当同步Internet服务应用程序进程与BSD UNIX内核中的异步、中断驱动I/O硬件服务之间的缓冲和通知点。

外部事件源生成事件，由异步服务层接收和处理。操作系统中常见的外部事件源包括网络接口、磁盘控制器和最终用户终端。

| 类 | 协作者 | 类 | 协作者 |
| :--- | :--- | :--- | :--- |
| 队列层 | • 异步服务层<br>• 同步服务层 | 外部事件源 | • 异步服务层 |
| 职责 | | 职责 | |
| • 在同步服务层和异步服务层之间提供缓冲 | | • 生成由异步服务层接收和处理的事件 | |

以下类图说明了这些参与者之间的结构和关系：

![](img/684ff3675353cc8b1d0fe86cb788627a_459_0.png)

## 动态

在半同步/半异步模式中，异步层和同步层通过队列层传递消息进行交互。我们描述了当输入从外部事件源“自底向上”到达时发生的三个交互阶段：

- 异步阶段。在此阶段，外部输入源通过异步事件通知（例如中断或信号）与异步服务层进行交互。当异步服务完成输入处理后，可以通过队列层将结果传达给同步层中的指定服务。

- 排队阶段。在此阶段，队列层缓冲从异步层传递到同步层的输入，并通知同步层输入已可用。

- 同步阶段。在此阶段，同步层中的相应服务检索并处理由异步层中的服务放入队列层的输入。

![](img/684ff3675353cc8b1d0fe86cb788627a_460_0.png)

当来自同步层中运行的服务的输出到达时，层与模式参与者之间的交互将被反转，以形成“自顶向下”序列。

## 实现

本节描述了用于实现半同步/半异步模式并将其应用于构建更高级别应用程序（如Web服务器 [Sch97] 和数据库服务器）以及较低级别系统（如BSD UNIX操作系统）的并发架构的活动。因此，我们从几个不同的领域中提供示例。

- 1 将整个系统分解为三个层：同步层、异步层和队列层。可使用三个子抽象来确定如何分解符合半同步/半异步模式设计的系统架构。

- 1.1 识别更高级别和/或长耗时的服务，并将其配置到同步层。在并发系统中，许多使用同步处理编程的服务更容易实现。这些服务通常执行相对高级别或长耗时的应用程序处理，例如在Web服务器中传输大型内容流或在数据库中执行复杂查询。因此，同步层中的服务应在单独的进程或线程中运行。如果数据不可用，服务可以在队列层阻塞等待响应，由对等应用程序通信协议控制。

- 在我们的BSD UNIX操作系统示例中，每个Internet服务都在单独的应用程序进程中运行。每个应用程序进程使用其所实现的Internet服务关联的协议与其客户端通信。这些进程中的I/O操作可以通过在TCP套接字上同步阻塞并等待BSD UNIX内核异步完成I/O操作来执行。

- 1.2 识别更低级别和/或短耗时的服务，并将其配置到异步层。系统中的某些服务不能长时间阻塞。此类服务通常执行与外部事件源（如最终用户终端或中断驱动的硬件网络接口）交互的较低级别或短耗时系统处理。为了最大限度地提高响应能力和效率，必须快速处理这些事件源，并且不得阻塞为其服务的线程。这些服务应由外部事件源的异步通知或中断触发，并运行至完成，此时它们可以将包含结果的消息插入队列层。

- 在我们的操作系统示例中，BSD UNIX内核中I/O设备驱动程序和通信协议的处理是响应异步硬件中断而发生的。内核中的每个异步操作都运行至完成，如果需要与在同步层中运行Internet服务的应用程序进程通信，则将包含数据和/或控制信息的消息插入Socket层。

### 1.3 识别层间通信策略并将其配置到队列层。

队列层是一个中介者 [GoF95]，它解耦了异步层和同步层中服务之间的通信。因此，这些服务不直接相互访问，而仅通过队列层进行访问。队列层执行的通信相关策略涉及（去）多路复用、缓冲、通知和流量控制。异步层和同步层中的服务使用这些队列策略来实现同步层和异步层之间传递消息的协议 [SC96]。

- 在我们的BSD UNIX操作系统示例中，Sockets机制 [Ste98] 在同步Internet服务应用程序进程与异步操作系统内核之间定义了队列层。每个Internet服务使用一个或多个Sockets，这些Sockets是由BSD UNIX维护的队列，用于缓冲应用程序进程之间以及内核中的TCP/IP协议栈和网络硬件设备之间交换的消息。

### 2 实现同步层中的服务。

同步层中的高级别和长耗时服务通常使用多线程或多进程实现。

与线程相比，进程维护更多状态信息，并且需要更多开销来生成、同步、调度和互相通信。因此，在单独的线程中而非单独的进程中实现同步服务，可以产生更简单、更高效的应用程序。

然而，多线程可能会降低应用程序的鲁棒性，因为进程中的单独线程之间不受相互保护。例如，一个有故障的线程可能会损坏与进程中其他线程共享的数据，这可能会产生错误结果、导致进程崩溃或使进程无限期挂起。因此，为了提高鲁棒性，应用程序服务可以在单独的进程中实现。

- 我们BSD UNIX示例中的Internet服务在单独的进程中实现。这种设计提高了它们的鲁棒性，并防止未经授权访问某些资源，例如其他用户拥有的文件。

- 3 实现异步层中的服务。异步层中较低级别和/或短耗时的服务通常没有自己的专用控制线程。相反，它们必须从其他地方借用线程，例如操作系统内核的“空闲线程”或单独的中断堆栈。为了确保其他系统服务（如高优先级硬件中断）的足够响应时间，这些服务必须异步运行，并且不能长时间阻塞。

以下是可用于触发异步服务执行的两种策略：

- 异步中断。开发由外部事件源（如网络接口或磁盘控制器）的硬件中断直接触发的异步服务时，通常使用此策略。在此策略中，当外部事件源上发生事件时，中断会通知与该事件关联的处理程序，然后该处理程序将事件处理至完成。

在复杂的并发系统中，可能需要定义中断层次结构，以允许较不关键的处理程序被较高优先级的处理程序抢占。为了防止中断处理程序在访问共享状态时损坏它，异步层使用的数据结构必须受到保护，例如通过提高中断优先级 [WS95]。

- BSD UNIX内核使用两级中断方案来处理网络数据包处理 [MBKQ96]。时间关键处理在高优先级下完成，而较不关键的软件处理在较低优先级下完成。这种两级中断方案防止软件协议处理的开销延迟高优先级硬件中断的服务。

- 主动I/O。开发基于更高级别操作系统的异步服务时，通常使用此策略。





API，例如 Windows NT 重叠 I/O 和 I/O 完成端口 [Sol98] 或 POSIX aio_* 异步 I/O 系统调用系列 [POSIX95]。在这个系列中，I/O 操作由异步操作处理器执行。当异步操作完成时，异步操作处理器生成一个完成事件。然后将此事件分派给与该事件关联的处理程序，该处理程序将事件处理完成。

- 例如，Proactor 模式 (215) 中的 Web 服务器说明了一个使用 Windows NT 系统调用 API 定义的主动 I/O 机制的应用程序。此示例强调，异步处理和 Half-Sync/Half-Async 模式可用于不直接访问硬件设备的高级应用程序。

这两种异步处理策略都共享一个约束：处理程序不能长时间阻塞，否则会干扰来自其他外部事件源的事件处理。

## 4 实现排队层

异步层中的服务在处理完来自外部事件源的输入后，通常会将生成的消息插入到排队层中。同步层中的相应服务随后将从排队层中移除这些消息并对其进行处理。输出处理时这些角色会互换。实现排队层时必须定义两种与通信相关的策略：

### 4.1 实现缓冲策略

异步层和同步层中的服务不会直接访问彼此的内存——相反，它们通过排队层交换消息。此排队层缓冲消息，以便同步和异步服务可以并发运行，而不是通过“停止-等待”流量控制协议同步运行。因此，缓冲策略必须实现顺序、序列化、通知和流量控制策略。请注意，可以应用 Strategy 模式 [GoF95] 来简化备选策略的配置。

- 实现顺序策略。简单的排队层按消息到达的顺序存储消息，即“先进先出”（FIFO）。因此，由某一层中的服务放入队列的第一条消息，也是由另一层中的服务移除的第一条消息。FIFO 顺序易于实现，但如果高优先级消息排在低优先级消息之后，可能会导致优先级反转 [SMFG00]。因此，可以使用更复杂的排队策略来按“优先级”顺序存储和检索消息。

- 实现序列化策略。异步层和同步层中的服务可以并发执行。因此，必须对队列进行序列化，以避免在并发插入和移除消息时出现竞争条件。这种序列化通常使用轻量级同步机制实现，例如互斥量 [Lew95]。此类机制确保消息可以插入到排队层的消息缓冲区中并从中移除，而不会损坏其内部数据结构。

- 实现通知策略。当来自另一层的消息到达时，可能需要通知某一层中的服务。排队层提供的通知策略通常使用更复杂且更重量级的同步机制实现，例如信号量或条件变量 [Lew95]。当数据在排队层中到达时，这些同步机制可以通知同步或异步层中的相应服务。Variations 部分概述了基于异步信号和中断的几种其他通知策略。

- 实现流量控制策略。系统不能将无限量的资源用于在排队层中缓冲消息。因此，可能需要调节在同步层和异步层之间传递的数据量。流量控制是一种技术，可防止同步服务以大于消息能够在网络接口上传输和排队的速度向异步层发送消息 [SchSu93]。

同步层中的服务可以阻塞。一种常见的流量控制策略是，如果同步服务生成并排队的消息超过一定数量，则将其挂起。当异步服务层将队列清空至低于某个级别后，排队层可以唤醒同步服务以继续其处理。

相比之下，异步层中的服务不能阻塞。如果它们可能生成过多消息，一种常见的流量控制策略允许排队层丢弃消息，直到同步服务层处理完其队列中的消息。如果消息与可靠的面向连接的传输协议（例如 TCP [Ste93]）相关联，发送方最终会超时并重新传输丢弃的消息。

### 4.2 实现（分）复用机制

在 Half-Sync/Half-Async 模式的简单实现中，例如 Leader/Followers 模式 (447) 的示例部分中描述的 OLTP 服务器，排队层中只有一个队列。此队列由异步层和同步层中的所有服务共享，任何服务都可以处理任何请求。这种配置消除了对复杂（分）复用机制的需求。在这种情况下，常见的实现是定义一个所有服务都用于插入和移除消息的单例 [GoF95] 队列。

在 Half-Sync/Half-Async 模式的更复杂实现中，某一层中的服务可能需要向另一层中的特定服务发送和接收某些消息。因此，排队层可能需要多个队列，例如每个服务一个队列。使用多个队列时，需要更复杂的分复用机制，以确保不同层服务之间交换的消息被放入适当的队列。常见的实现是使用某种（分）复用机制，例如哈希表 [HMPT89] [MD91]，将消息放入适当的队列中。

Monitor Object (399) 和 Active Object (369) 模式中定义的 Message_Queue 组件说明了实现排队层的各种策略：

- Monitor Object 模式通过使用互斥量和条件变量，确保队列中一次只执行一个方法，而不论有多少个线程并发调用队列的方法。队列在其客户端线程中执行其方法，即运行同步和异步服务的线程。

- Active Object 模式将队列上的方法调用与方法执行解耦。因此，多个同步和异步服务可以并发地在队列上调用方法。方法在与运行同步和异步服务的线程不同的线程中执行。

Active Object (369) 和 Monitor Object (399) 模式的“另请参阅”部分讨论了使用这些模式实现排队层的优缺点。

## 示例已解决

第 1 章“并发与网络对象”以及本书中的其他模式，例如 Proactor (215)、Scoped Locking (325)、Strategized Locking (333) 和 Thread-Safe Interface (345)，说明了 Web 服务器应用程序设计的各个方面。在本节中，我们通过概述 BSD UNIX 操作系统 [MBKQ96] [Ste93] 如何通过其以太网上的 TCP/IP 协议栈应用 Half-Sync/Half-Async 模式来接收 HTTP GET 请求，来探讨 Web 服务器执行的更广泛系统上下文。

BSD UNIX 是一个不支持高效异步 I/O 的操作系统示例。因此，使用 Proactor 模式 [215] 实现 Web 服务器是不可行的。我们相反地概述了 BSD UNIX 如何协调同步应用程序进程与异步操作系统内核之间的服务和通信。

具体而言，我们描述。⁶

- Web 服务器应用程序（HTTPD 进程）对 read() 系统调用的同步调用。

- 以太网网络接口上到达数据的异步接收和协议处理。

- read() 调用的同步完成，它将控制权和 GET 请求数据返回给 HTTPD 进程。

6. 有关在 BSD UNIX 网络和文件系统中应用 Half-Sync/Half-Async 模式的深入代码演练，请参见 [PLoPD2]。




这些步骤在下图中显示：

![](img/684ff3675353cc8b1d0fe86cb788627a_468_0.png)

如图所示，HTTPD 进程在已连接的 socket 句柄上调用 read() 系统调用，以接收封装在 TCP 数据包中的 HTTP GET 请求。从 HTTPD 进程的角度来看，read() 系统调用是同步的，因为该进程调用 read() 并阻塞，直到返回 GET 请求数据。但是，如果数据不能立即获取，BSD UNIX 内核会让 HTTPD 进程进入睡眠，直到数据从网络到达。

不过，实现同步 read() 系统调用会涉及许多异步步骤。虽然 HTTPD 进程在等待数据时可以休眠，但 BSD UNIX 内核不能休眠，因为内核中的其他应用程序（如 FTP 和 TELNET 服务）以及 I/O 设备需要它并发且高效地运行。

在发出 read() 系统调用后，应用程序进程会切换到 *'内核模式'* 并开始运行特权指令，这些指令会同步地将其导向 BSD UNIX 网络子系统。最终，来自应用程序进程的控制线程会在内核的 soreceive() 函数中结束。该函数通过将数据从 socket 队列传输到应用程序进程，来处理各种类型 socket（如数据报 socket 和流 socket）的输入。因此，soreceive() 函数定义了用于传出数据包的同步应用程序进程层与异步内核层之间的边界。

soreceive() 处理 HTTPD 进程的 read() 系统调用有两种方式，具体取决于 Socket 的特性和 socket 队列中的数据量：

- 完全同步。如果 HTTPD 进程请求的数据在 socket 队列中，soreceive() 函数可以立即复制它，read() 系统调用将同步完成。
- 半同步半异步。如果 HTTPD 进程请求的数据尚不可用，内核会调用 sbwait() 函数让进程进入睡眠，直到请求的数据到达。

sbwait() 让进程进入睡眠后，BSD UNIX 调度程序会切换到另一个准备运行的进程上下文。但是，从 HTTPD 进程的角度来看，read() 系统调用似乎是同步执行的。当包含请求数据的数据包到达时，内核会像下面所述那样异步处理它们。当 socket 队列中放入了足够的数据以满足 HTTPD 进程的请求时，内核会唤醒该进程并完成其 read() 系统调用。该调用随后同步返回，以便 HTTPD 进程可以解析并执行 GET 请求。

为了在 BSD UNIX 内核内最大化性能，所有协议处理都异步执行，因为 I/O 设备由硬件中断驱动。例如，到达以太网网络接口的数据包是通过以太网硬件异步启动的中断处理程序传递到内核的。这些处理程序从设备接收数据包，并触发更高层协议（如 IP 和 TCP）的后续异步处理。最终，包含应用程序数据的有效数据包会在 Socket 层排队，BSD UNIX 内核会在那里调度并分派等待的 HTTPD 进程来同步消耗这些数据。

例如，与 HTTPD 进程的 read() 系统调用相关的 *'半异步'* 处理始于一个数据包到达以太网网络接口，这会触发一个异步硬件中断。所有传入数据包处理都在中断处理程序的上下文中执行。在中断期间，BSD UNIX 内核不能休眠或阻塞，因为没有应用程序进程上下文，也没有专用的控制线程。因此，以太网中断处理程序会“借用”内核的控制线程。同样，当应用程序进程调用系统调用时，BSD UNIX 内核也会借用应用程序进程的控制线程。

如果数据包是发往应用程序进程的，它会被传递到传输层，传输层会执行额外的协议处理，例如 TCP 分段重组和确认。最终，传输层会将数据追加到接收 socket 队列并调用 sbwakeup()，这代表了传入数据包的异步层与同步层之间的边界。此调用会唤醒在 soreceive() 中休眠、正在等待该 socket 队列上数据的 HTTPD 进程。如果 HTTPD 进程请求的所有数据都已到达，soreceive() 会将其复制到 HTTPD 提供的缓冲区中，从而允许系统调用将控制权返回给 Web 服务器。因此，read() 调用从 HTTPD 进程的角度来看似乎是同步的，尽管在该进程休眠期间执行了异步处理和上下文切换。

## Variants

### Asynchronous Control with Synchronous Data I/O
Implementation 部分中描述的 HTTPD Web 服务器会根据需要从排队层*拉取*消息，从而将控制和数据活动结合起来。但是，在某些操作系统平台上，可以将控制和数据解耦，以便当消息插入排队层时，同步层中的服务可以异步接收通知。此变体的主要好处是，更高级别的*'同步'*服务可能更加灵敏，因为它们可以异步接收通知。

UNIX 信号驱动 I/O 机制 [Ste98] 实现了 Half-Sync/Half-Async 模式的此变体。当数据到达其某个 Socket 时，UNIX 内核使用 SIGIO 信号将控制*推送*到更高级别的应用程序进程。当进程异步接收此控制通知时，它可以通过 read() 从 socket 排队层*拉取*数据。

当然，使用异步控制的缺点是，更高级别服务的开发人员现在必须面对 Problem 部分中概述的许多异步复杂性。

### Half-Async/Half-Async
此变体通过将异步控制通知和数据操作一直传播到“同步”层中的更高级别服务，扩展了前一个变体。因此，这些更高级别的服务可能能够利用较低级别异步机制的效率。

- 例如，POSIX 实时编程规范 [POSIX95] 中定义的实时信号接口支持此变体。特别是，当发生实时信号时，操作系统分派的信号处理程序函数可以接收一个缓冲区指针。Windows NT 支持使用重叠 I/O 和 I/O 完成端口 [Sol98] 的类似机制。在这种情况下，当异步操作完成时，其关联的重叠 I/O 结构会指示哪个操作已完成，并传递任何数据。Proactor 模式 (215) 和 Asynchronous Completion Token 模式 (261) 描述了如何构建应用程序以利用异步操作和重叠 I/O。

此变体的缺点与前一个变体类似。如果大多数或所有服务都可以由异步操作驱动，那么应用 Proactor 模式 (215) 而不是 Half-Sync/Half-Async 模式，可能能更好地对设计进行建模。

### Half-Sync/Half-Sync
此变体为较低级别的服务提供同步处理。如果异步层是多线程的，其服务可以自主运行，并使用排队层将消息传递给同步服务层。此变体的好处是，异步层中的服务可能会简化，因为它们可以阻塞而不影响该层中的其他服务。

- 微内核操作系统（如 Mach [B190] 或 Amoeba [Tan95]）通常使用此变体。微内核作为一个独立的多线程*'进程'*运行，与应用程序进程交换消息。同样，多线程操作系统宏内核（如 Solaris [EKBF+92]）可以在内核中支持多个同步 I/O 操作。

内核多线程可用于实现轮询中断，这可减少高- 的上下文切换量。




通过专门的内核线程以固定间隔轮询共享内存中的字段，为连续媒体系统提供性能[CP95]。相比之下，单线程操作系统内核（如BSD UNIX）限制低级内核服务使用异步I/O，仅为高级应用进程支持同步多道程序设计。

当然，为低级服务提供同步处理的缺点是，这可能会增加开销，从而显著降低整体系统性能。

半同步/半反应式。在面向对象应用程序中，半同步/半异步模式可以作为一种组合架构模式实现，它将Reactor模式（179）与Active Object模式的线程池变体（369）相结合。在这种常见的变体中，反应器的事件处理程序构成了“异步”层7中的服务，排队层可以由活动对象的激活列表实现。由活动对象线程池中的调度程序分派的仆人构成了同步层中的服务。这种变体的主要好处是它带来的简化。这种简化是通过在单线程反应器中执行事件分离和分派来实现的，该反应器与活动对象线程池中事件的并发处理解耦。

Leader/Followers模式（447）示例部分中描述的OLTP服务器应用了这种变体。“异步”服务层使用Reactor模式（179）来分离来自多个客户端的事务请求并分派事件处理程序。处理程序将请求插入排队层，该层是使用Monitor Object模式（399）实现的激活列表。同样，同步服务层使用Active Object模式的线程池变体（369）将请求从激活列表分发到一组工作线程池中，这些工作线程为客户端服务事务请求。活动对象线程池中的每个线程都可以同步阻塞，因为它有自己的运行时堆栈。

7. 虽然这个反应层并非真正的异步，但它与异步服务共享关键属性。特别是，由反应器分派的事件处理程序不能长时间阻塞，否则会导致其他事件源饥饿。

这种变体的缺点是，排队层会带来额外的上下文切换、同步、数据分配和数据复制开销，对于某些应用程序来说可能是不必要的。在这种情况下，Leader/Followers模式（447）可能比半同步/半异步模式更高效、可预测且可扩展的方式来构建并发应用程序。

## 已知用途

### UNIX网络子系统

BSD UNIX网络子系统[MBKQ96]和UNIX STREAMS通信框架[Ris98]使用半同步/半异步模式来构建应用程序进程和操作系统内核的并发I/O架构。这些内核中的I/O是异步的，由中断触发。排队层由BSD UNIX中的Socket层[Ste98]和UNIX STREAMS中的Stream Heads[Rago93]实现。应用程序进程的I/O是同步的。

大多数UNIX网络守护进程，例如TELNETD和FTPS，都作为应用程序进程开发，同步调用read()和write()系统调用[Ste98]。这种设计使应用程序开发人员免受内核处理的异步I/O的复杂性影响。但是，存在混合机制，例如UNIX SIGIO信号，可以通过异步控制通知触发同步I/O处理。

### CORBA ORB

MT-Orbix [Bak97]使用半同步/半异步模式的变体来在并发服务器中分派CORBA远程操作。在MT-Orbix的ORB Core中，每个连接到客户端的套接字句柄都关联一个单独的线程。每个线程同步阻塞，从客户端读取CORBA请求。收到请求后，将其分离并插入排队层。然后，同步层中的活动对象线程会唤醒，出队请求，并通过向CORBA仆人执行上调来将其处理完成。

### ACE

ACE框架[Sch97]在应用级网关中应用了半同步/半异步模式的“半同步/半反应式”变体，该网关在分布式系统中的对等体之间路由消息[Sch96]。ACE_Reactor是Reactor模式（179）的ACE实现，它将指示事件分离到“异步”层中关联的事件处理程序。ACE Message_Queue类实现排队层，而ACE Task类在同步服务层中实现Active Object模式（369）的线程池变体。

### Conduit

Choices操作系统项目[CIRM93]中的Conduit通信框架[Zweig90]实现了半同步/半异步模式的面向对象版本。应用程序进程是同步活动对象，适配器Conduit充当排队层，Conduit微内核异步运行，通过中断与硬件设备通信。

### 餐厅

许多餐厅使用半同步/半异步模式的变体。例如，餐厅通常会雇佣一名男招待或女招待，负责迎接顾客，并在餐厅繁忙且需要将他们排队等待可用桌位时，跟踪他们将被就座的顺序。男招待或女招待被所有顾客“共享”，因此无法与任何特定团体花费太多时间。顾客在桌子就座后，会有服务员或女服务员专门负责服务该桌。

## 后果

半同步/半异步模式具有以下**优点**：

### 简化与性能

高级同步处理服务的编程得到了简化，而不会降低低级系统服务的性能。并发系统通常比低级服务拥有更多数量和更多种类的高级处理服务。将高级同步服务与低级异步处理服务解耦可以简化应用程序编程，因为复杂的并发控制、中断处理和定时服务可以局限在异步服务层中。异步层还可以处理应用程序开发人员可能难以健壮编程的低级细节，例如中断处理。此外，异步层可以管理与特定于硬件的组件（如DMA、内存管理和I/O设备寄存器）的交互。

使用同步I/O也可以简化编程，并可能在多处理器平台上提高性能。例如，长时间数据传输（例如，从分层存储管理系统[PHS96]下载大型医学图像）可以使用同步I/O进行简化并高效执行。特别是，可以将一个处理器专门用于传输数据的线程。这使得该CPU的指令和数据缓存可以与整个图像传输操作相关联。

### 关注点分离

每个层中的同步策略都已解耦。因此，每个层不必使用相同的并发控制策略。例如，在单线程BSD UNIX内核中，异步服务层通过低级机制（如提高和降低CPU中断级别）实现同步。相比之下，同步服务层中的应用程序进程通过高级机制（如监视器对象（399）和同步消息队列）实现同步。

- 旧版库（如X Windows和旧版RPC工具包）通常不是可重入的。因此，多个控制线程不能并发调用这些库函数，否则会导致竞争条件。但是，为了提高性能或利用多个CPU，可能需要在单独的线程中执行批量数据传输或数据库查询。在这种情况下，可以应用半同步/半异步模式的半同步/半反应式变体，以将应用程序的单线程部分与其多线程部分解耦。

例如，应用程序的X Windows GUI处理可以在反应器的控制下运行。同样，长时间数据传输可以在活动对象线程池的控制下运行。通过使用半同步/半异步模式解耦应用程序每个层中的同步策略，非可重入函数可以继续正确工作，而无需更改现有代码。

### 层间通信集中

层间通信集中在单个访问点，因为所有交互都由排队层中介。排队层缓冲在其他两个层之间传递的消息。这消除了如果同步和异步服务层直接访问彼此内存中的对象时，否则将需要的锁定和序列化复杂性。

半同步/半异步模式还具有以下缺点：

当数据在同步和异步服务层之间传输时，可能会因上下文切换、同步和数据复制开销而产生跨边界惩罚。





排队层。例如，大多数操作系统通过将排队层放置在用户级和内核级保护域之间的边界来实现半同步/半异步模式。跨越此边界时可能会产生显著的性能损耗 [HP91]。

降低此开销的一种方法是在同步服务层和异步服务层之间共享一块内存区域 [DP93]。这种“零拷贝”设计允许两层直接交换数据，而无需将数据复制到排队层内外。

- [CP95] 提供了一组对 BSD UNIX I/O 子系统的扩展，通过使用轮询中断来改进连续媒体 I/O 流的处理，从而最大限度地减少边界跨越开销。这种方法定义了一个缓冲区管理系统，允许在应用程序进程、内核及其设备之间使用高效的页面重映射和共享内存机制。

高级应用程序服务可能无法从异步 I/O 的效率中受益。取决于操作系统或应用程序框架接口的设计，高级服务可能无法有效地使用低级异步 I/O 设备。例如，BSD UNIX 操作系统阻止应用程序高效地使用某些类型的硬件，即使外部 I/O 来源支持计算和通信的异步重叠。

调试和测试的复杂性。使用半同步/半异步模式编写的应用程序可能会遇到与 Proactor (215) 和 Reactor (179) 模式的后果部分中描述的相同调试和测试挑战。

### 另请参见

Proactor 模式 (215) 可以被视为半同步/半异步模式的扩展，它将异步控制和数据操作一直传播到高级服务。一般来说，如果操作系统平台高效地支持异步 I/O 且应用程序开发人员熟悉异步 I/O 编程模型，则应应用 Proactor 模式。

Reactor 模式 (179) 可以与 Active Object 模式 (369) 结合使用，以实现半同步/半异步模式的半同步/半反应式变体。同样，如果异步层和同步层之间不需要排队层，则可以使用 Leader/Followers (447) 模式来代替半同步/半异步模式。

管道与过滤器模式 [POSA1] 描述了在软件系统组件之间实现生产者-消费者通信的几条一般原则。因此，半同步/半异步模式的某些配置可以被视为管道与过滤器模式的实例，其中过滤器包含许多更细粒度服务的整个层。此外，过滤器可以包含活动对象，这可能产生半同步/半反应式或半同步/半同步变体。

分层模式 [POSA1] 描述了将服务分离到不同层的一般原则。因此，半同步/半异步模式可以被视为分层模式的一种特化，其目的是通过为每种服务类型引入两个指定层，在并发系统中将同步处理与异步处理分开。

### 致谢

Chuck Cranor 是该模式原始版本的合著者 [PLoPD2]。我们还要感谢 Lorrie Cranor 和 Paul McKenney 对改进该模式提出的评论和建议。

## 本页故意留空

## Leader/Followers

Leader/Followers 架构模式提供了一种高效的并发模型，其中多个线程轮流共享一组事件源，以检测、分解、分发和处理发生在事件源上的服务请求。

### 示例

考虑多层、高容量、在线事务处理 (OLTP) 系统的设计 [GR93]。在此设计中，前端通信服务器将来自远程客户端（如旅行社、理赔处理中心或销售点终端）的事务请求路由到以事务方式处理请求的后端数据库服务器。事务提交后，数据库服务器将结果返回给关联的通信服务器，然后由该服务器将结果转发回源远程客户端。这种多层架构用于通过负载平衡和冗余分别提高整体系统吞吐量和可靠性。它还使后端服务器免于管理与远程客户端的不同通信协议的负担。

![](img/684ff3675353cc8b1d0fe86cb788627a_479_0.png)

实现 OLTP 服务器的一种方法是使用基于 Reactor 模式 (179) 的单线程事件处理模型。然而，该模型将事件处理串行化，在处理长时间运行或阻塞的客户端请求事件时会降低整体服务器性能。同样，单线程服务器无法透明地受益于多处理器平台。

提高 OLTP 服务器性能的常见策略是使用多线程并发模型，同时处理来自不同客户端的请求和相应的结果 [HPS99]。例如，我们可以通过基于半同步/半异步模式的 *半同步/半反应式* 变体 [423] 创建线程池来对 OLTP 后端服务器进行多线程化。在此设计中，OLTP 后端服务器包含一个专用的 *网络 I/O 线程*，该线程使用 `select()` [Ste86] 事件分解器来等待连接到前端通信服务器的一组套接字句柄上发生的事件。

![](img/684ff3675353cc8b1d0fe86cb788627a_480_0.png)

当集合中的句柄上出现活动时，`select()` 将控制权返回给网络 I/O 线程，并指示集合中哪些套接字句柄有待处理事件。然后，I/O 线程从套接字句柄读取事务请求，将其存储到动态分配的请求中，并将这些请求插入到使用监视器对象模式 [399] 实现的同步消息队列中。该消息队列由一组 *工作线程* 服务。当池中有一个工作线程可用时，它会从队列中移除一个请求，执行指定的事务，然后将响应返回给前端通信服务器。

尽管上述线程模型用于许多并发应用程序，但当用于高容量服务器（例如我们 OLTP 示例中的服务器）时，可能会产生过多开销。例如，即使在轻量级工作负载下，半同步/半反应式线程池设计也会产生动态内存分配、多个同步操作以及上下文切换，以在网络 I/O 线程和工作线程之间传递请求消息。这些开销使得即使是最佳情况延迟也变得不必要地高 [PRS+99]。此外，如果 OLTP 后端服务器在多处理器上运行，则由于在线程之间传输请求所需的处理器缓存一致性协议，可能会产生显著开销 [SKTY96]。

如果 OLTP 后端服务器运行在高效支持异步 I/O 的操作系统平台上，则可以将半同步/半反应式线程池替换为基于 Proactor 模式 [215] 的纯异步线程池。这种替代方案通过消除网络 I/O 线程，减少了上述的大部分同步、上下文切换和缓存一致性开销。不幸的是，许多操作系统不支持异步 I/O，而支持的操作系统通常支持效率低下。8 然而，高容量 OLTP 服务器必须能够高效地将请求分解到可以并发处理结果的线程上。

### 上下文

一种事件驱动的应用程序，其中到达一组事件源的多个服务请求必须由共享事件源的多个线程高效处理。

### 问题

多线程是实现并发处理多个事件的应用程序的常见技术。然而，实现高性能多线程服务器应用程序很困难。这些应用程序通常处理大量多种类型的事件，例如我们 OLTP 示例中的 CONNECT、READ 和 WRITE 事件，这些事件同时到达。为了有效解决这个问题，必须解决三种力：

- 服务请求可以来自多个事件源，例如为每个连接客户端分配的多个 TCP/IP 套接字句柄 [Ste98]。因此，一个关键的设计力是确定线程和事件源之间高效的分解关联。特别是，为每个事件源关联一个线程可能不可行，因为应用程序或底层操作系统和网络平台的可扩展性限制。




针对我们的OLTP服务器应用程序，为每个套接字句柄关联一个单独的线程可能不切实际。特别是，当连接数量显著增加时，这种设计在许多操作系统平台上可能无法高效扩展。

- 为最大化性能，必须最小化与并发相关的关键开销来源，例如上下文切换、同步和缓存一致性管理。特别是，为在多个线程之间传递的每个请求动态分配内存的并发模型，在常规多处理器操作系统上会产生显著开销 [SchSu95]。

使用示例部分概述的半同步/半反应式线程池变体（423）实现我们的OLTP服务器，需要在网络I/O线程中动态分配内存，以将传入的事务请求存储到消息队列中。这种设计会产生大量的同步和上下文切换，以将请求插入消息队列或从中移除请求，如监视器对象模式（399）所示。

- 多个线程对共享事件源集进行事件分离时必须协调，以防止竞态条件。如果多个线程同时尝试访问或修改某些类型的事件源，可能会发生竞态条件。

例如，一组线程不能并发地使用 select() 来分离一组套接字句柄，因为当同一组套接字句柄上有待处理的I/O事件时，操作系统会错误地通知多个调用 select() 的线程 [Ste98]。此外，对于面向字节流的协议（如TCP），多个线程在同一套接字句柄上调用 read() 或 write() 会导致数据损坏或丢失。

## 解决方案

构建一个线程池，通过轮流分离到达这些事件源上的事件，并将事件同步分发给处理它们的应用程序服务，从而高效共享一组事件源。

详细：设计一个线程池机制，允许多个线程在检测、分离、分发和处理事件时自行协调并保护临界区。在这种机制中，一次只允许一个线程（领导者）等待一组事件源上发生事件。与此同时，其他线程（追随者）可以排队等待轮到自己成为领导者。当前领导者线程从事件源集检测到事件后，首先将一个追随者线程提升为新领导者。然后它扮演处理线程的角色，将事件分离并分发给指定的事件处理器，该处理器在处理线程中执行应用程序特定的事件处理。多个处理线程可以并发处理事件，而当前领导者线程则在线程共享的事件源集上等待新事件。处理完事件后，处理线程恢复为追随者角色，等待再次成为领导者线程。

## 结构

领导者/追随者模式中有四个关键参与者：

操作系统提供句柄来标识可以生成事件并排队事件的事件源，例如网络连接或打开的文件。事件可以来自外部来源，例如客户端发送到服务的CONNECT事件或READ事件，也可以来自内部来源，例如超时。句柄集是一组句柄的集合，可用于等待集中句柄上发生一个或多个事件。当可以在集中句柄上启动操作而不会阻塞调用线程时，句柄集会返回到其调用者。

- OLTP服务器关注两种类型的事件——CONNECT事件和READ事件，分别表示传入连接和事务请求。前端和后端服务器都为每个客户端维护单独的连接，其中前端服务器的客户端是所谓的“远程”客户端，而前端服务器本身是后端服务器的客户端。每个连接都是事件源，在服务器中由单独的套接字句柄表示。我们的OLTP服务器使用 select() 事件分离器，它识别事件源上有待处理事件的句柄，以便应用程序可以在这些句柄上调用I/O操作而不阻塞调用线程。

| 类 | 协作者 |
| --- | --- |
| 句柄和句柄集 | |
| **职责** | |
| • 处理程序指定操作系统中的事件句柄<br>• 句柄可以排队事件<br>• 句柄集是句柄的集合 | |

事件处理器指定由一个或多个钩子方法 [Pree95] [Gof95] 组成的接口。这些方法表示可用于处理由事件处理器服务的句柄上发生的应用程序特定事件的操作集合。

| 类 | 协作者 |
| --- | --- |
| 事件处理器 | • 句柄 |
| **职责** | |
| • 定义用于处理句柄上发生事件的接口 | |

| 类 | 协作者 |
| --- | --- |
| 具体事件处理器 | • 句柄 |
| **职责** | |
| • 定义应用程序服务<br>• 以句柄特定方式处理在句柄上接收到的事件<br>• 在处理线程中运行 | |

例如，OLTP前端通信服务器中的具体事件处理器接收并验证远程客户端请求，然后将请求转发到后端数据库服务器。同样，后端数据库服务器中的具体事件处理器接收来自前端服务器的事务请求，读取/写入适当的数据库记录以执行事务，并将结果返回到前端服务器。所有网络I/O操作都通过套接字句柄执行，这些句柄标识各种事件源。

领导者/追随者模式的核心是线程池，它是一组共享同步器（如信号量或条件变量）并实现协议以协调其在各种角色之间转换的线程。一个或多个线程扮演追随者角色，并在线程池同步器上排队等待扮演领导者角色。这些线程中会选出一个作为领导者，它等待其句柄集中任何句柄上发生事件。当事件发生时，当前领导者线程将一个追随者线程提升为新领导者。原始领导者随后并发地扮演处理线程的角色，将该事件从句柄集分离到适当的事件处理器，并分发处理器的钩子方法来处理事件。处理线程处理完事件后，会返回扮演追随者线程的角色，并在线程池同步器上等待轮到自己再次成为领导者线程。

| 类 | 协作者 |
| --- | --- |
| 线程池 | • 句柄集<br>• 句柄<br>• 事件处理器 |
| **职责** | |
| • 轮流扮演领导者角色的线程；在领导者角色中它们等待事件，在处理角色中它们处理事件，在追随者角色中它们在线程池同步器上排队以成为领导者<br>• 成为领导者同步器 | |

- • 使用领导者/追随者模式设计的每个OLTP服务器都可以拥有一个线程池，等待处理到达由句柄集标识的事件源上的事务请求。在任何时间点，池中多个线程可以处理事务请求并将结果发送回其客户端。池中一个线程是当前领导者，它等待新的CONNECT或READ事件到达线程共享的句柄集。当这种情况发生时，领导者线程变为处理线程并处理事件，同时池中的一个追随者线程被提升为新领导者。

下面的类图说明了领导者/追随者模式中参与者的结构。在这种结构中，多个线程共享线程池、事件处理器和句柄集参与者的相同实例。线程池确保线程的正确和高效协调：

![](img/684ff3675353cc8b1d0fe86cb788627a_486_0.png)

## 动态

领导者/追随者模式中的协作分为四个阶段：

- 领导者线程分离。领导者线程等待句柄集中任何句柄上发生事件。如果没有当前领导者线程，例如，由于事件到达速度快于可用线程能够服务它们的速度，底层操作系统可以在内部排队事件，直到有领导者线程可用。
- 追随者线程提升。领导者线程检测到新事件后，它使用线程池选择一个追随者线程成为新领导者。
- 事件处理器分离和事件处理。在帮助将追随者线程提升为新领导者后，前任


领导线程随后扮演处理线程的角色。该线程会将其检测到的事件并发地解复用到事件关联的处理器，然后调度处理器的钩子方法来处理事件。处理线程可以与领导线程以及任何其他处于处理状态的线程并发执行。

- 重新加入线程池。处理线程完成事件处理后，可以重新加入线程池并等待处理另一个事件。如果当前没有领导线程，处理线程可以立即成为领导线程。否则，处理线程将恢复扮演追随者线程的角色，并在线程池同步器上等待，直到被领导线程提升。

![](img/684ff3675353cc8b1d0fe86cb788627a_487_0.png)

线程在各状态之间的转换可以通过以下图表可视化：

![](img/684ff3675353cc8b1d0fe86cb788627a_488_0.png)

## 实现

六项活动可用于实现领导者/追随者模式：

- 1 选择句柄和句柄集机制。句柄集是领导线程可用于等待一组事件源上发生事件的句柄集合。开发人员通常选择底层操作系统提供的句柄和句柄集机制，而不是从头开始实现。四项子活动有助于选择句柄和句柄集机制：

### 1.1 确定句柄类型。句柄有两种常见类型：

- 并发句柄。这种类型允许多个线程并发访问事件源的句柄，而不会导致可能损坏、丢失或混淆数据的竞态条件 [Ste98]。例如，用于面向记录的协议（如 UDP）的 Socket API 允许多个线程在同一个句柄上并发调用 read() 或 write() 操作。

- 迭代句柄。这种类型要求多个线程迭代访问事件源的句柄，因为并发访问会导致竞态条件。例如，用于面向字节流的协议（如 TCP）的 Socket API 不保证 read() 或 write() 操作遵守应用程序级消息边界。因此，如果 Socket 上的 I/O 操作没有正确串行化，可能会导致数据损坏或丢失。

### 1.2 确定句柄集类型。句柄集有两种常见类型：

- 并发句柄集。这种类型可以由线程池等并发操作。每当可以在不阻塞操作的情况下对集合中的句柄启动操作时，并发句柄集会将该句柄返回给其调用线程之一。例如，Win32 WaitForMultipleObjects() 函数 [Sor98] 通过允许线程池同时等待同一组句柄来支持并发句柄集。

- 迭代句柄集。当可以在不阻塞操作的情况下对集合中一个或多个句柄启动操作时，这种类型会返回给其调用者。尽管迭代句柄集可以在单次调用中返回多个句柄，但一次只能由一个线程调用。例如，select() [Ste98] 和 poll() [Rago93] 函数支持迭代句柄集。因此，线程池不能使用 select() 或 poll() 来并发解复用同一句柄集上的事件，因为多个线程可能会被通知相同的 I/O 事件正在挂起，这会引发错误行为。

下表总结了并发句柄与迭代句柄、并发句柄集与迭代句柄集各种组合的代表性示例：

| 句柄 | 并发句柄 | 迭代句柄 |
|---|---|---|
| 句柄集 并发句柄集 | UDP Sockets + WaitForMultipleObjects() | TCP Sockets + WaitForMultipleObjects() |
| 迭代句柄集 | UDP Sockets + select(), poll() | TCP Sockets + select(), poll() |

### 1.3 确定选择特定句柄和句柄集机制的后果。一般来说，领导者/追随者模式用于防止多个线程错误地损坏或丢失数据，例如并发调用共享 TCP 字节流套接字句柄上的读取操作，或并发对共享句柄集调用 select()。但是，某些应用程序无需防范这些问题。特别是，如果句柄和句柄集机制都是并发的，则可以跳过许多后续的实现活动。

如实现活动 1.1 (456) 和 1.2 (457) 中所讨论，某些协议和网络编程 API 组合的语义支持对共享句柄进行并发多个 I/O 操作。例如，Socket API 中的 UDP 支持确保完整消息始终由某个线程读取或写入，而不会出现部分 read() 风险或交错写入导致的数据损坏。同样，某些句柄集机制（例如 Win32 WaitForMultipleObjects() 函数 [Sol98]）每次调用返回一个句柄，这允许它们被线程池并发调用。9

9. 但是，WaitForMultipleObjects() 本身并不解决在事件可用时通知特定线程的问题，这对于支持变体部分讨论的绑定线程/句柄关联是必要的。

在这种情况下，可以通过简单地使用操作系统的线程调度器来健壮地（解）复用线程、句柄集和句柄来实现领导者/追随者模式，在这种情况下，可以跳过实现活动 2 到 6。

### 1.4 实现事件处理器解复用机制。

除了调用事件解复用器以等待句柄集上发生一个或多个事件（例如 select()）之外，领导者/追随者模式实现还必须将事件解复用到事件处理器，并调度其钩子方法来处理事件。一般来说，可以使用两种替代策略来实现此机制：

- 面向低级操作系统事件解复用机制进行编程。在此策略中，直接使用操作系统提供的句柄集解复用机制。因此，领导者/追随者实现必须维护一个解复用表，该表是包含一组 <句柄, 事件处理器, 事件类型> 元组的管理器 [Som97]。每个句柄充当“键”，在其解复用表中将句柄与事件处理器关联起来，该表还存储每个事件处理器将处理的事件类型，例如 CONNECT 和 READ。此表的内容将转换为传递给本机事件解复用机制（例如 `select()` [Ste98] 或 `WaitForMultipleObjects()` [Sol98]）的句柄集。

- Reactor 模式 (179) 的实现活动 3.3 说明了如何实现解复用表。

- 面向高级事件解复用模式进行编程。在此策略中，开发人员利用高级模式，例如 Reactor (179)、Proactor (215) 和 Wrapper Facade (47)。这些模式有助于简化领导者/追随者实现，并减少直接针对本机操作系统句柄集解复用机制进行编程所需解决的偶然复杂性的工作量。此外，应用高级模式使得更容易将系统的 I/O 和解复用方面与其并发模型解耦，从而减少代码重复和维护工作量。

在我们的 OLTP 服务器示例中，必须将事件解复用到与接收事件的套接字句柄关联的具体事件处理器。Reactor 模式 (179) 支持此活动，因此可以应用它来简化领导者/追随者模式的实现。然而，在领导者/追随者模式的上下文中，反应器一次只将一个句柄解复用到其关联的具体事件处理器，而不管有多少个句柄有待处理的事件。一次只解复用一个句柄可以最大化线程池中的并发性，并通过减轻其管理单独待处理事件队列的需求来简化领导者/追随者模式实现。

- 2 实现一种协议，用于临时（去）激活句柄集中的句柄。当事件到达时，领导线程执行三个步骤：

  - 它暂时将句柄从句柄集的考虑中去激活

  - 它将追随者线程提升为新领导线程，并且

  - 它继续处理事件。

从句柄集中去激活句柄可以避免在选择新领导线程和处理事件之间可能发生的竞态条件。如果新领导线程在同一句柄上等待



在此期间句柄集中的句柄，可能会导致事件被第二次多路分离，这是错误的，因为分发已经在进行中。事件处理完毕后，句柄会在句柄集中重新激活，这样领导线程就可以等待该句柄或集中任何其他已激活句柄上发生的事件。

- 在我们的OLTP示例中，可以通过扩展Reactor模式实现活动2（第179页）中定义的Reactor接口，来提供句柄去激活和重新激活协议：

```cpp
class Reactor {
public:
  // Temporarily deactivate the <HANDLE>
  // from the internal handle set.
  void deactivate_handle (HANDLE, Event_Type);
  // Reactivate a previously deactivated
  // <Event_Handler> to the internal handle set.
  void reactivate_handle (HANDLE, Event_Type);
  ...
};
```

- 3 实现线程池。要将追随者线程提升为领导者角色，并确定哪个线程是当前领导者，Leader/Followers模式的实现必须管理一个线程池。实现这一点的简单方法是让集合中的所有追随者线程简单地等待在单个同步器上，例如信号量或条件变量。在这种设计中，哪个线程处理事件并不重要，只要共享句柄集的池中所有线程都被序列化即可。

- 例如，下面显示的LF_Thread_Pool类可用于我们OLTP示例中的后端数据库服务器：

```cpp
class LF_Thread_Pool {
public:
  // Constructor.
  LF_Thread_Pool (Reactor *r) : reactor_ (r) { }
  // Threads call <-join> to wait on a handle set and
  // demultiplex events to their event handlers.
  void join (Time_Value *timeout = 0);
  // Promote a follower thread to become the
  // leader thread.
  void promote_new_leader ();
  // Support the <HANDLE> (de)activation protocol.
  void deactivate_handle (HANDLE, Event_Type et);
  void reactivate_handle (HANDLE, Event_Type et);
private:
  // Pointer to the event demultiplexer/dispatcher.
  Reactor *reactor_;
  // The thread id of the leader thread, which is
  // set to NO_CURRENT_LEADER if there is no leader.
  Thread_Id leader_thread_;
  // Follower threads wait on this condition
  // variable until they are promoted to leader.
  Thread_Condition followers_condition_;
  // Serialize access to our internal state.
  Thread_Mutex mutex_;
};
```

LF_Thread_Pool的构造函数会缓存传递给它的reactor。默认情况下，此reactor实现使用select()，它支持迭代句柄集。因此，LF_Thread_Pool负责序列化多个线程，这些线程轮流在reactor的句柄集上调用select()。

应用程序线程调用join()来等待句柄集，并将新事件多路分离到其关联的事件处理程序。如实现活动4（第462页）所示，此方法在应用程序终止或join()超时之前不会返回给其调用者。promote_new_leader()方法将集合中的一个追随者线程提升为新领导者，如实现活动5.2（第464页）所示。

deactivate_handle()方法和reactivate_handle()方法在reactor的句柄集中去激活和重新激活句柄。这些方法的实现只是将调用转发到实现活动2（第459页）中显示的Reactor接口所定义的相同方法。

请注意，单个条件变量同步器followers_condition_由此线程池中的所有线程共享。如实现活动4（第462页）和5（第463页）所示，LF_Thread_Pool的实现使用了监视器对象模式[399]。

## 4 实现协议以允许线程最初加入（以及后来重新加入）线程池。

此协议用于以下两种情况：

- 在最初创建检索和处理事件的线程池之后；以及
- 在处理线程完成并可用于处理另一个事件之后。

如果没有可用的领导线程，处理线程可以立即成为领导者。如果已经有可用的领导线程，线程可以通过等待线程池的同步器成为追随者。

我们的后端数据库服务器可以实现LF_Thread_Pool的以下join()方法，以等待句柄集并将新事件多路分离到其关联的事件处理程序：

```cpp
void LF_Thread_Pool::join (Time_Value *timeout) {
    // Use Scoped Locking idiom to acquire mutex
    // automatically in the constructor.
    Guard<Thread_Mutex> guard (mutex_);

    for (;;) {
        while (leader_thread_ == NO_CURRENT_LEADER)
            // Sleep and release <mutex> atomically.
            followers_condition_.wait (timeout);

        // Assume the leader role.
        leader_thread_ = Thread::self ();

        // Leave monitor temporarily to allow other
        // follower threads to join the pool.
        guard.release ();

        // After being the leader, the thread uses
        // the reactor to wait for an event.
        reactor_->handle_events ();

        // Reenter monitor to serialize the test
        // for <leader_thread_> in the while loop.
        guard.acquire ();
    }
}
```

在for循环中，调用线程在领导者、处理者和追随者线程的角色之间交替。在循环的第一部分中，线程等待直到它可以成为领导者，此时它使用reactor在共享句柄集上等待事件。当reactor在句柄上检测到事件时，它会将事件多路分离到其关联的事件处理程序，并调度其handle_event()方法来处理新领导者并处理事件。在reactor多路分离一个事件后，线程重新承担其追随者角色。这些步骤将继续循环，直到应用程序终止或发生超时。

- 5 实现追随者提升协议。在领导线程检测到事件后立即，但在将事件多路分离到其事件处理程序并处理事件之前，它必须将追随者线程提升为新领导者。可以使用两个子活动来实现此协议：

- 5.1 实现句柄集同步协议。如果句柄集是迭代的，并且我们盲目地提升新领导线程，则新领导线程可能会尝试处理由正在处理事件的先前领导线程检测到的同一事件。为了避免这种竞争条件，我们必须在将追随者提升为新领导者并将事件分发到其具体事件处理程序之前，从句柄集中移除该句柄的考虑。在事件分发和处理后，必须在句柄集中重新激活该句柄。

应用程序可以实现从Reactor模式实现活动1.2（第179页）中派生的具体事件处理程序类。同样，Follower/Followers实现可以使用装饰器模式[GoF95]来创建装饰Event_Handler的LF_Event_Handler类。这个装饰器会提升新领导线程，并对具体事件处理程序透明地在reactor的句柄集中激活/去激活处理程序。

```cpp
class LF_Event_Handler : public Event_Handler {
public:
    LF_Event_Handler (Event_Handler *eh,
                        LF_Thread_Pool *tp)
    : concrete_event_handler_ (eh),
          thread_pool_ (tp) {}
    virtual void handle_event (HANDLE h, Event_Type et) {
    // Temporarily deactivate the handler in the
    // reactor to prevent race conditions.
    thread_pool_->deactivate_handle (h, et);

    // Promote a follower thread to become leader.
    thread_pool_->promote_new_leader ();

    // Dispatch application-specific event
    // processing code.
    concrete_event_handler_->handle_event (h, et);

    // Reactivate the handle in the reactor.
    thread_pool_->reactivate_handle (h, et);
}

private:
  // This use of <Event_Handler> plays the
  // <ConcreteComponent> role in the Decorator
  // pattern, which is used to implement
  // the application-specific functionality.
  Event_Handler *concrete_event_handler_;

  // Instance of an <LF_Thread_Pool>.
  LF_Thread_Pool *thread_pool_;
};
```

### 5.2 确定提升协议顺序。

可以使用多种排序策略来确定提升哪个追随者线程：

- LIFO顺序。在许多应用程序中，下一个提升哪个追随者线程并不重要，因为所有线程都是等效的对等体。在这种情况下，领导线程可以按后进先出（LIFO）顺序提升追随者线程。LIFO协议通过确保等待时间最短的线程首先被提升[Soi98]来最大化CPU缓存亲和性[SKT96] [MB91]，这是Fresh Work Before Stale模式[Mes96]的一个示例。

如果最近阻塞的线程在再次被调度运行时执行基本相同的代码和数据，缓存亲和性可以提高系统性能。但是，实现LIFO提升协议需要额外的数据结构，例如等待线程的堆栈，而不仅仅是使用本地操作系统同步对象，例如信号量。

- 优先级顺序。在某些应用程序中，特别是实时应用程序中，线程可能以不同的优先级运行。因此，在这种情况下，可能需要根据优先级提升追随者线程。此协议可以使用某种类型的优先级队列实现，例如堆[BaLe98]。尽管此协议比LIFO协议更复杂，但它可能



为尽量减少优先级反转[SMFG00]，有必要根据 follower 线程的优先级对其进行提升。

- 实现定义顺序。在使用操作系统同步器（如信号量或条件变量）实现句柄集时，这种顺序最为常见，这些同步器通常会按实现定义的顺序调度等待线程。该协议的优势在于它能高效地映射到原生操作系统同步器上。

我们的 OLTP 后端数据库服务器可以使用以下简单协议来提升 follower 线程，无论它们是由原生操作系统条件变量以何种顺序排队的：

```cpp
void LF_Thread_Pool::promote_new_leader () {
 // Use Scoped Locking idiom to acquire mutex
 // automatically in the constructor.
 Guard<Thread_Mutex> guard (mutex_);

 if (leader_thread_ != Thread::self ())
 throw /* ... only leader thread can promote... */;

 // Indicate that we are no longer the leader
 // and notify a <join> method to promote
 // the next follower.
 leader_thread_ = NO_CURRENT_LEADER;
 followers_condition_.notify ();

 // Release mutex automatically in destructor.
}
```

如实现活动 5.1（第 463 页）所示，promote_new_leader() 方法由 LF_Event_Handler 装饰器在将事件转发给处理该事件的具体事件处理程序之前调用。

- 6 实现事件处理程序。应用程序开发人员必须决定，当 Leader/Followers 模式实现中的处理线程调用具体事件处理程序的钩子方法时，应执行什么操作。Reactor 模式中的实现活动 5（第 179 页）描述了实现具体事件处理程序相关的各种问题。

## 示例已解决

示例部分中描述的 OLTP 后端数据库服务器可以使用 Leader/Followers 模式来实现一个线程池，该线程池能高效地将来自套接字句柄的 I/O 事件分发到其事件处理程序。在此设计中，没有指定的网络 I/O 线程。相反，在数据库服务器初始化期间预先分配了一组线程：

```cpp
const int MAX_THREADS = /* ... */;

// Forward declaration.
void *worker_thread (void *);

int main () {
  LF_Thread_Pool thread_pool (Reactor::instance ());
  // Code to set up a passive-mode Acceptor omitted.
  for (int i = 0; i < MAX_THREADS - 1; ++i)
    Thread_Manager::instance ()->spawn
      (worker_thread, &thread_pool);

  // The main thread participates in the thread pool.
  thread_pool->join ();
};
```

这些线程不绑定到任何特定的套接字句柄。因此，该池中的所有线程通过调用 LF_Thread_Pool::join() 方法轮流扮演网络 I/O 线程的角色：

```cpp
void *worker_thread (void *arg)
{
  LF_Thread_Pool *thread_pool =
    static_cast <LF_Thread_Pool *> (arg);

  // Each worker thread participates in the thread pool.
  thread_pool->join ();
};
```

如实现活动 4（第 462 页）所示，join() 方法仅允许 leader 线程使用 Reactor 单例对连接到 OLTP 前端通信服务器的 Socket 共享句柄集执行 select()。如果在所有线程都忙时到达请求，它们将排队在套接字句柄中，直到池中的线程可用来执行请求。

当请求事件到达时，leader 线程会暂时从 select() 的句柄集中移除该套接字句柄，提升一个 follower 线程成为新的 leader，并继续作为处理线程处理该请求事件。随后，该处理线程将请求读入位于运行时堆栈中的缓冲区，或使用线程特定存储模式（第 475 页）分配的缓冲区。10 所有 OLTP 活动都在处理线程中进行。因此，在处理完成之前，不需要进一步的上下文切换、同步或数据移动。当处理完一个请求后，处理线程会回到扮演 follower 的角色，并在线程池的同步器上等待。此外，它正在处理的套接字句柄会在 Reactor 单例的句柄集中重新激活，以便 select() 可以等待该句柄以及句柄集中其他 Socket 上的 I/O 事件发生。

## 变体

### 绑定句柄/线程关联

本模式的前面部分描述了非绑定句柄/线程关联，其中线程和句柄之间没有固定关联。因此，任何线程都可以处理句柄集中任何句柄上发生的任何事件。当一组工作线程轮流对共享句柄集进行多路分发时，通常使用非绑定关联。

Leader/Followers 模式的一个变体使用绑定句柄/线程关联。在此变体中，每个线程绑定到其自身的句柄，并使用该句柄处理特定事件。绑定关联通常用于应用程序的客户端，当一个线程在套接字句柄上等待其发送给服务器的双向请求的响应时。在这种情况下，客户端应用程序线程期望在发送原始请求的同一线程中处理该句柄上的响应事件。

因此，在绑定句柄/线程关联变体中，如果 leader 线程没有处理事件所需的上下文，线程池中的 leader 线程可能需要将事件移交给 follower 线程。leader 检测到新事件后，会检查与事件关联的句柄，以确定哪个线程负责处理它。如果 leader 线程发现自己负责该事件，它会提升一个 follower 线程成为新的 leader。相反，如果事件是为另一个线程准备的，leader 必须将事件移交给指定的 follower 线程。随后，该 follower 线程可以暂时禁用该句柄并处理事件。与此同时，当前 leader 线程继续等待句柄集上发生另一个事件。

下图说明了以下状态与处理状态之间的额外转换：

![](img/684ff3675353cc8b1d0fe86cb788627a_500_0.png)

leader/follower 线程池可以隐式维护，例如，使用信号量或条件变量等同步器，或者显式维护，使用容器和 Manager 模式 [Som97]。选择主要取决于 leader 线程是否必须显式通知特定的 follower 线程来执行事件移交。

关于绑定句柄/线程关联变体及其实现的详细讨论见 [SRPKB00]。

### 放宽序列化约束

有些操作系统允许多个 leader 线程同时在句柄集上等待。例如，Win32 函数 `WaitForMultipleObjects()` [Sol98] 支持并发句柄集，允许一组线程并发地等待同一组句柄。因此，使用此函数设计的线程池可以利用多处理器硬件并发处理多个事件，而其他线程则等待事件。

可以应用 Leader/Followers 模式的两种变体，以允许多个 leader 线程同时处于活动状态：

- **每个多句柄集的 leader/followers。** 此变体将传统的 Leader/Followers 实现分别应用于多个句柄集。例如，每个线程被分配一个指定的句柄集。此变体在有多个句柄集可用的应用程序中特别有用。但是，此变体将线程限制为使用特定的句柄集。

- 多个 leader 和多个 follower。在此变体中，该模式被扩展以支持多个同时的 leader 线程，其中任何 leader 线程都可以在任何句柄集上等待。当一个线程重新加入线程池时，它会检查每个句柄集是否已经关联了一个 leader。如果存在没有 leader 的句柄集，重新加入的线程可以立即成为该句柄集的 leader。

### 混合线程关联

一些应用程序使用混合设计，同时实现绑定和非绑定句柄/线程关联。同样，应用程序中的某些句柄可能有专用线程来处理某些事件，而其他句柄可以由任何线程处理。因此，Leader/Followers 模式的一个变体使用其事件移交机制，根据事件活动发生的句柄来通知特定的线程子集。

- 例如，OLTP 前端通信服务器可能有多个线程使用 Leader/Followers 模式来等待来自客户端的新请求事件。同样，它也可能有线程等待对其在后端服务器上调用的请求的响应。事实上，线程在其生命周期中扮演两种角色，最初作为分发新传入请求的线程，然后向后端服务器发出请求以满足客户端应用程序要求，最后等待来自后端服务器的响应。

### 混合客户端/服务器

在复杂系统中，对等应用程序既扮演客户端角色又扮演服务器角色，通信基础设施在等待一个或多个响应的同时处理传入请求非常重要。否则，系统可能会死锁，因为一个客户端将其所有线程都用于阻塞等待响应。

在此变体中，线程和句柄的绑定会动态变化。例如，一个线程最初可能是非绑定的，但在处理传入请求时，应用程序发现它需要分布式系统中另一个对等体提供的服务。在这种情况下，非绑定线程在执行应用程序代码时分发一个新请求，实际上将其自身绑定到用于发送请求的句柄上。后来，当响应到达且线程完成原始请求时，它再次变为非绑定。





### 替代事件源和接收器

考虑一个系统，其中事件不仅通过句柄获取，还来自其他来源，例如共享内存或消息队列。例如，在 UNIX 中，没有事件多路分离函数可以同时等待 I/O 事件、信号量事件和/或消息队列事件。但是，一个线程一次只能阻塞等待一种类型的事件。因此，Leader/Followers 模式可以扩展以同时等待多种类型的事件：

- 每个事件源分配一个领导线程——与为整个系统分配单个领导线程相反。
- 在接收到事件但处理事件之前，领导线程可以选择任何追随者线程来等待此事件源。

然而，这种变体的一个缺点是，参与线程的数量必须始终大于事件源的数量。因此，随着事件源数量的增长，这种方法可能无法很好地扩展。

### 已知用途

ACE 线程池反应器框架 [Sch97]。ACE 框架提供了 Leader/Followers 模式的面向对象框架实现，称为“线程池反应器”（ACE_TP_Reactor），它在线程池中将事件多路分离到事件处理程序。使用线程池反应器时，应用程序预先生成固定数量的线程。当这些线程调用 ACE_TP_Reactor 的 handle_events() 方法时，一个线程将成为领导者并等待事件。ACE 线程池反应器框架认为线程是非绑定的。因此，领导线程检测到事件后，它会提升任意线程成为下一个领导者，然后将事件多路分离到其关联的事件处理程序。

### CORBA ORB 和 Web 服务器

许多 CORBA 实现，包括 Chorus COOL ORB [SMFG00] 和 TAO [SC99]，在其客户端连接模型和服务器端并发模型中都使用 Leader/Followers 模式。此外，JAWS Web 服务器 [HPS99] 在不允许多个线程同时在被动模式套接字句柄上调用 accept() 的操作系统平台上使用 Leader/Followers 线程池模型。

### 事务监视器

流行的事务监视器，例如 Tuxedo，传统上按进程为基础运行，例如，事务始终与进程关联。然而，当代 OLTP 系统要求高性能和可扩展性，按进程为基础执行事务可能无法满足这些要求。因此，下一代事务服务，例如 CORBA 事务服务 [OMG97b] 的实现，在线程和事务之间采用绑定的 Leader/Followers 关联。

### 出租车站

Leader/Followers 模式在日常生活中用于组织许多机场出租车站。在此用例中，出租车扮演“线程”的角色，排队的第一辆出租车是 *领导者*，其余出租车是 *追随者*。同样，到达出租车站的乘客构成了必须多路分离到出租车的事件，通常按 FIFO 顺序。一般来说，如果任何出租车都可以服务任何乘客，此场景等同于主实现部分中描述的 *非绑定* 句柄/线程关联。但是，如果只有特定出租车可以服务特定乘客，此场景等同于 *变体* 部分中描述的 *绑定* 句柄/线程关联。

## 后果

Leader/Followers 模式提供多种 **优点**：

### 性能增强

与 *示例* 部分中描述的半同步/半异步线程池方法相比，Leader/Followers 模式可以通过以下方式提高性能：

- 它增强了 CPU 缓存亲和性，并消除了线程之间动态内存分配和数据缓冲区共享的需求。例如，处理线程可以将请求读入其运行时堆栈中分配的缓冲区空间，或使用线程特定存储模式 [475] 来分配内存。
- 它通过不在线程之间交换数据来最小化锁定开销，从而减少线程同步。在绑定句柄/线程关联中，领导线程根据句柄的值将事件多路分离到其事件处理程序。然后，处理事件的追随者线程从句柄读取请求事件。在非绑定关联中，领导线程本身从句柄读取请求事件并对其进行处理。
- 它可以最小化优先级反转，因为服务器中没有引入额外的队列。当与实时 I/O 子系统 [KSL99] 结合使用时，Leader/Followers 线程池模型可以显著减少服务器请求处理中的非确定性来源。
- 它不需要为每个事件进行上下文切换，从而减少事件分发延迟。请注意，将追随者线程提升为领导者角色 *确实* 需要上下文切换。如果两个事件同时到达，这会增加第二个事件的分发延迟，但性能不比半同步/半反应式线程池实现更差。

### 编程简单性

Leader/Followers 模式简化了并发模型的编程，其中多个线程可以使用共享句柄集接收请求、处理响应并多路分离连接。

但是，Leader/Followers 模式有以下 **缺点**：

### 实现复杂性

Leader/Followers 模式的高级变体比半同步/半反应式线程池更难实现。特别是，当用作多线程连接多路复用器时，Leader/Followers 模式必须维护一个等待处理请求的追随者线程池。当追随者线程被提升为领导者以及当线程重新加入追随者线程池时，必须更新此集合。所有这些操作都可以并发发生，顺序不可预测。因此，Leader/Followers 模式的实现必须高效，同时确保操作的原子性。

### 缺乏灵活性

基于半同步/半异步模式 (423) 的半同步/半反应式变体的线程池模型允许丢弃或重新排队列层中的事件。同样，系统可以维护多个由不同优先级线程服务的独立队列，以减少不同优先级事件之间的竞争和优先级反转。然而，在 Leader/Followers 模型中，由于没有显式队列，丢弃或重新排序事件更加困难。提供此功能的一种方法是通过在应用程序中使用多个 Leader/Followers 组来提供不同级别的服务，每个组由不同优先级的线程服务。

### 网络 I/O 瓶颈

如实现部分中所述，Leader/Followers 模式通过一次只允许单个线程等待句柄集来序列化处理。在某些环境中，这种设计可能成为瓶颈，因为一次只能有一个线程多路分离 I/O 事件。然而，在实践中，这可能不是问题，因为大部分 I/O 密集型处理由操作系统内核执行。因此，应用程序级 I/O 操作可以快速执行。

## 另请参见

反应器模式 (179) 通常构成 Leader/Followers 模式实现的核心。但是，当每个事件只需要短时间处理时，可以使用反应器模式代替 Leader/Followers 模式。在这种情况下，Leader/Followers 模式的额外调度复杂性是不必要的。

主动器模式 (215) 定义了另一种并发多路分离异步事件完成的模型。它可以代替 Leader/Followers 模式：

- 当操作系统高效支持异步 I/O 时，以及
- 当程序员对主动器模式相关的异步控制反转感到自如时

半同步/半异步 (423) 和主动对象 (369) 模式是 Leader/Followers 模式的另外两种替代方案。这些模式可能比 Leader/Followers 模式更合适：

- 当存在必须通过在池中的线程处理请求之前对队列中的请求重新排序来解决的其他同步或顺序约束时，以及/或
- 当单个事件多路分离器无法高效等待事件源时

受控反应器模式 [DeFe99] 包含一个性能管理器，它根据用户规范控制事件处理程序的线程使用，当受控性能是重要目标时，它可能是一种替代方案。





## 致谢

Michael Kircher、Carlos O'Ryan 和 Irfan Pyarali 是 Leader/Followers 模式原始版本的合著者。感谢 Ed Fernandez 提出的有助于改进此版本模式的意见。

## 线程特定存储

线程特定存储（Thread-Specific Storage）设计模式允许多个线程使用一个“逻辑全局”访问点来检索局部于线程的对象，而无需在每次对象访问时承担锁定开销。

### 别名：线程本地存储

考虑多线程网络日志服务器的设计，远程客户端应用程序使用它在分布式系统中集中记录其状态信息。与 Reactor 模式示例（179）中所示的日志服务器不同，后者在单个线程内依次处理所有客户端连接，此日志服务器使用每连接一个线程 [Sch97] 并发模型来并发处理请求。

![](img/684ff3675353cc8b1d0fe86cb788627a_507_0.png)

在每连接一个线程模型中，为每个客户端连接创建一个单独的线程。每个线程从其关联的 TCP Socket 读取日志记录，处理这些记录，并将其写入适当的输出设备，例如日志文件或打印机。

每个日志服务器线程还负责检测和报告执行 I/O 时发生的任何低级网络状况或系统错误。许多操作系统，例如 UNIX 和 Windows NT，通过名为 errno 的全局访问点向应用程序报告此低级信息。在 read() 或 write() 等系统调用期间发生错误或异常情况时，操作系统会设置 errno 以指示发生了什么，并返回特定状态值，例如 -1。应用程序必须测试这些返回值，然后检查 errno 以确定发生了什么类型的错误或异常情况。

考虑以下 C 代码片段，它从设置为非阻塞模式的 TCP 套接字句柄接收客户端日志记录 [Ste98]。

```
```
// One global <<errno>> per-process.
extern int errno;

void *logger (HANDLE socket) {
  /* Read logging records until connection is closed.
  for (;;) {
    char log_record[MAXREC];
    if (recv (socket, log_record, MAXREC, 0) == -1) {
      // Check to see why <<recv>> failed.
      if (errno == EWOULDBLOCK) {
        sleep (1); // Try getting data later.
      } else // Display error result.
        cerr << "recv failed, errno=" << errno;
      } else // Normal case ...
    }
  }
}
```
```

如果 recv() 返回 -1，日志服务器 logger 代码会检查 errno 以确定发生了什么，并决定如何继续。

虽然在全局作用域中实现 errno 对于单线程应用程序来说运行得相当不错，但对于多线程应用程序可能会引入微妙的问题。特别是，在抢占式多线程系统中，竞态条件可能导致一个线程中设置的 errno 值在其他线程中被错误地解释。如果多个线程同时执行 logger() 函数，可能会发生错误的交互。

例如，假设线程 T1 调用一个非阻塞 recv() 调用，该调用返回 -1 并将 errno 设置为 EWOULDBLOCK，这表示当前套接字上没有排队的数据。然而，在 T1 检查此情况之前，它被抢占，线程 T2 开始运行。

假设 $T_2$ 随后被异步信号（例如 SIGALRM）中断，它将 errno 设置为 EINTR。如果 $T_2$ 因为时间片用完而立即被抢占，$T_1$ 会错误地认为其 recv() 调用被中断了，并执行错误的操作：

![](img/684ff3675353cc8b1d0fe86cb788627a_509_0.png)

解决此问题的一个明显方法是应用 Wrapper Facade 模式 [47]，使用包含锁的对象包装器来封装 errno。随后，可以使用 Scoped Locking 惯用法（325）在设置或检查 errno 之前获取锁，并在之后释放锁。不幸的是，这种设计无法解决竞态条件问题，因为设置和检查全局 errno 值不是原子的。相反，它涉及以下两项活动：

1. recv() 调用设置 errno。
2. 应用程序检查 errno 以确定要采取什么操作。

防止竞态条件的更稳健方法是改进 errno 锁定协议。例如，recv() 系统调用可以在设置 errno 之前获取全局 errno_lock。随后，当 recv() 返回时，应用程序在测试 errno 的值后释放 errno_lock。然而，这种解决方案容易出错，因为应用程序可能会忘记释放 errno_lock，导致饥饿和死锁。此外，由于应用程序可能需要频繁检查 errno 的状态，额外的锁定开销会显著降低性能，特别是当应用程序恰好在单线程配置下运行时。

因此，需要一种机制，能够透明地为每个线程提供“逻辑全局”对象（例如 errno）的本地副本。

### 上下文

频繁访问逻辑上全局但状态应在每个线程中物理上局部的数据或对象的多线程应用程序。

### 问题

由于避免竞态条件、饥饿和死锁所需的复杂并发控制协议，多线程应用程序可能难以编程。由于锁定开销，多线程应用程序的性能通常也不比单线程应用程序好。事实上，它们的性能可能更差，特别是在多处理器平台上 [Schu95]。在并发程序中可能出现两种力量：

- 多线程应用程序既应易于编程，又应高效。特别是，对逻辑上全局但物理上局部于线程的数据的访问应是原子的，且每次访问不应产生锁定开销。11
  > 如示例部分所述，操作系统通常将 errno 实现为“逻辑全局”变量，开发人员将其编程为实际全局变量。然而，为了避免竞态条件，用于存储 errno 的内存是按每个线程局部分配的，每个线程只分配一次。
- 许多旧版库和应用程序最初是假设单个控制线程编写的。因此，它们通常通过全局对象（例如 errno）在方法之间隐式传递数据，而不是显式传递参数。在对此类代码进行改造以在多个线程中运行时，通常无法更改旧版应用程序中的现有接口和代码。
  > 通过 errno 隐式返回错误状态代码的操作系统无法轻松更改为显式返回这些错误代码，否则会导致现有应用程序和库组件中断。

### 解决方案

为每个线程特定对象引入一个全局访问点，但将“真实”对象保存在每个线程局部的存储中。让

11. 请注意，此用例与多个线程使用全局或共享数据协作完成单个任务的情况形成对比。在这种情况下，数据不是线程特定的，每个线程对其的访问必须通过同步机制（例如互斥量或信号量）来控制。

### 结构

线程特定存储模式由六个参与者组成。

线程特定对象是仅可由特定线程访问的对象实例。

- 例如，在支持多线程进程的操作系统中，errno 是一个 int，在每个线程中都有不同的实例。

| 类 | 协作者 |
|---|---|
| 线程特定对象 | |
| 职责 | 仅通过特定线程可访问的服务或数据。 |

线程使用由键工厂分配的键来标识线程特定对象。键工厂生成的键从单个值范围中分配，以确保每个线程特定对象在“逻辑上”是全局的。

- 例如，多线程操作系统通过创建全局唯一键来实现 errno。每个线程使用此键隐式访问其自身的 errno 局部实例。

| 类 Key | 协作者 |
|---|---|
| 职责 | 标识线程特定对象。 |

| 类 Key Factory | 协作者 |
|---|---|
| 职责 | 创建键。 |

线程特定对象集包含与特定线程关联的线程特定对象集合。每个线程都有自己的线程特定对象集。在内部，此线程特定对象集定义了一对方法，我们称之为 set() 和 get()，用于将全局管理的键集映射到线程特定对象。





存储在集合中。线程特定对象集合的客户端可以通过将标识对象的键作为参数传递给 `get()` 来获取特定线程特定对象的指针。客户端可以通过 `get()` 方法返回的指针检查或修改对象。同样，客户端可以通过将对象指针及其关联键作为参数传递给 `set()` 来将线程特定对象的指针添加到对象集合中。

- 操作系统的线程库通常实现线程特定对象集合。该集合包含 `errno` 数据，以及其他线程特定对象。

| 类 | 协作者 |
| :--- | :--- |
| 线程特定对象集合 | 线程特定对象 |
| 职责 | 维护线程特定对象 |

可以定义线程特定对象代理 [GoF95] [POSA1]，以使客户端能够像访问普通对象一样访问特定类型的线程特定对象。如果不使用代理，客户端必须直接访问线程特定对象集合并显式使用键，这既繁琐又容易出错。每个代理实例存储一个唯一标识线程特定对象的键。因此，每个键、每个线程对应一个线程特定对象。

线程特定对象代理暴露与其关联的线程特定对象相同的接口。在内部，代理的接口方法首先使用其线程特定对象集合提供的 `set()` 和 `get()` 方法，获取代理中存储的键所指定的线程特定对象的指针。在获取适当线程特定对象的指针后，代理随后将原始方法调用委托给它。

- 例如，`errno` 实现为预处理器宏，充当代理的角色，并保护应用程序免受线程特定操作的影响。

应用程序线程是使用线程特定对象代理来访问驻留在线程特定存储中的特定线程特定对象的客户端。对于应用程序线程来说，该方法看起来是在普通对象上调用的，但实际上是在线程特定对象上调用的。多个应用程序线程可以使用同一个线程特定对象代理来访问其唯一的线程特定对象。代理使用调用其接口方法的应用程序线程的标识符来区分其封装的线程特定对象。

- 例如，运行示例部分中 `logger` 函数的线程是应用程序线程。

| 类 | 协作者 | 类 | 协作者 |
| :--- | :--- | :--- | :--- |
| 线程特定对象代理 | 线程特定对象集合 <br> 线程特定对象 | 应用程序线程 | 线程特定对象代理 |
| 职责 | 简化线程特定对象集合和键工厂的应用程序编程，以访问一种线程特定对象 | 职责 | 通过其线程特定代理访问线程特定对象 |

以下类图说明了线程特定存储模式的一般结构：

![](img/684ff3675353cc8b1d0fe86cb788627a_513_0.png)

线程特定存储模式的参与者可以概念上建模为一个二维矩阵，每个键对应一行，每个线程对应一列。矩阵中第 k 行第 t 列的条目会产生指向相应线程特定对象的指针。创建键类似于向矩阵添加一行；创建新线程类似于添加一列。

线程特定对象代理与线程特定对象集合协同工作，为应用程序线程提供一种类型安全的机制，以访问位于第 k 行第 t 列的特定对象。键工厂维护已使用键的计数。线程特定对象集合包含一列中的条目。

![](img/684ff3675353cc8b1d0fe86cb788627a_514_0.png)

请注意，上述模型仅是一个类比。在实践中，线程特定存储模式的实现不使用二维矩阵，因为键不一定是连续整数。线程特定对象集合中的条目也可能驻留在其相应的线程中，而不是在全局二维矩阵中。然而，将线程特定存储模式的结构可视化为二维矩阵是有帮助的。因此，我们在以下部分中引用此隐喻。

## 动态

线程特定存储模式中有两种一般场景：创建和访问线程特定对象。场景 I 描述了线程特定对象的创建：

- 应用程序线程调用线程特定对象代理接口中定义的方法。
- 如果代理尚未拥有关联键，它会请求键工厂创建一个新键。该键在每个线程的对象集合中唯一标识关联的线程特定对象。代理随后存储该键，以优化应用程序线程后续的方法调用。
- 线程特定对象代理动态创建一个新对象。然后它使用线程特定对象集合的 `set()` 方法将指向该对象的指针存储在键指定的位置。
- 然后执行应用程序线程调用的方法，如场景 II 所示。

![](img/684ff3675353cc8b1d0fe86cb788627a_515_0.png)

场景 II 描述了应用程序线程如何访问现有的线程特定对象：

- 应用程序线程在线程特定对象代理上调用方法。
- 线程特定对象代理将其存储的键传递给应用程序线程的线程特定对象集合的 `get()` 方法。然后它检索指向相应线程特定对象的指针。
- 代理使用此指针将原始方法调用委托给线程特定对象。请注意，不需要加锁，因为该对象是通过仅在客户端应用程序线程本身内访问的指针引用的。

![](img/684ff3675353cc8b1d0fe86cb788627a_515_1.png)

## 实现

实现线程特定存储模式的核心在于实现线程特定对象集合和线程特定对象代理。这两个组件创建了用于管理和访问驻留在线程特定存储中的对象的机制。因此，我们将其实现（包括潜在替代方案）描述为两项独立的活动，先从线程特定对象集合开始，然后介绍线程特定对象代理。

线程特定对象本身以及访问它们的应用程序代码由应用程序开发人员定义。因此，我们不为这些模式参与者提供通用的实现活动。然而，在示例解决部分，我们使用多线程日志服务器示例来说明应用程序如何有效地编程线程特定存储模式。

- 1. 实现线程特定对象集合。此活动分为六个子活动：
- 1.1 确定线程特定对象的类型。根据我们的二维矩阵类比，线程特定对象是矩阵中的一个条目，具有以下属性：
- 其行号对应唯一标识“逻辑全局”对象的键。
- 其列号对应特定的应用程序线程标识符。

为了使线程特定存储模式的实现更加通用，存储的是指向线程特定对象的指针，而不是对象本身。这些指针通常是“弱类型”的，例如 C/C++ void *，以便它们可以指向任何类型的对象。虽然弱类型 void * 非常灵活，但正确编程比较困难。因此，实现活动 2（491）描述了几种策略，使用不易出错的强类型代理类来封装 void *。

- 1.2 确定存储线程特定对象集合的位置。根据我们的二维矩阵类比，线程特定对象集合对应矩阵列，每个应用程序线程分配一列。因此，每个应用程序线程标识符在我们的概念二维矩阵中指定一列。





每个线程特定对象集可以存储为*对所有线程外部*或*对其自身线程内部*：

![](img/684ff3675353cc8b1d0fe86cb788627a_517_0.png)

![](img/684ff3675353cc8b1d0fe86cb788627a_517_1.png)

每种策略都有其优缺点：

- **对所有线程外部。** 该策略将每个应用程序线程的标识符映射到存储在所有线程外部的全局线程特定对象集表中。请注意，应用程序线程可以通过调用线程库中的 API 获取其自身线程标识符。因此，外部线程特定对象集的实现可以轻松确定哪个线程特定对象集与特定的应用程序线程相关联。

取决于外部表策略的实现，线程可以访问其他线程中的线程特定对象集。乍一看，这种设计似乎违背了线程特定存储模式的整体目的，因为对象和指针本身并不位于线程特定存储中。然而，如果线程特定存储实现可以在不再需要时回收键，这可能很有用，例如，如果应用程序出于某种原因不再需要访问全局对象，如 `errno`。

全局表有助于从一个“清理”线程访问所有线程特定对象集，以移除对应于回收键的条目。回收对于仅支持有限数量键的线程特定存储模式实现尤其有用。例如，Windows NT 每个进程限制 64 个键。实时操作系统通常支持的键数量更少。

将线程特定对象集存储在对所有线程外部的全局表中的一个缺点是访问每个线程特定对象的开销增加。这种开销源于每次修改包含所有线程特定对象集的全局表时，为避免竞态条件所需的同步机制。特别是，当键工厂创建新键时，需要序列化，因为其他应用程序线程可能正在并发创建键。然而，在识别出适当的线程特定对象集后，应用程序线程无需执行任何其他锁定操作即可访问集合中的线程特定对象。

- **对每个线程内部。** 该策略要求每个线程将线程特定对象集与其其他内部状态一起存储，例如其运行时线程栈、程序计数器、通用寄存器和线程标识符。当线程访问线程特定对象时，通过使用其关联键作为索引到线程的内部线程特定对象集来检索该对象。与上述外部策略不同，当线程特定对象集存储在每个线程内部时，不需要序列化。在这种情况下，对线程内部状态的所有访问都发生在线程本身内。

然而，在每个线程中本地存储线程特定对象集需要每个线程更多的状态，尽管不一定会增加总内存消耗。只要大小的增长不会显著增加线程创建、上下文切换或销毁的成本，内部线程特定对象策略可能比外部策略更高效。

如果操作系统提供了足够的线程特定存储机制，线程特定对象集可以通过本机操作系统机制在每个线程内部实现。如果没有，线程特定对象集可以使用两级映射策略在外部实现。在此策略中，本机线程特定存储机制中的一个键专门用于指向在每个线程外部实现的线程特定对象集。

### 1.3 定义数据结构以将应用程序线程标识符映射到线程特定对象集

从二维矩阵类比的角度来看，应用程序线程标识符映射到代表线程特定对象集的矩阵列中。

应用程序线程标识符的值可以从非常小到非常大。对于驻留在每个线程内部的对象集，值的大范围并无问题。在这种情况下，线程标识符与线程状态中包含的相应线程特定对象集隐式关联。因此，无需实现单独的数据结构来将应用程序线程标识符映射到线程特定对象集。

然而，对于驻留在所有线程外部的线程特定对象集，为每个可能的线程标识符值创建一个带有条目的固定大小数组可能不切实际。这就是二维矩阵类比只是概念模型而非现实实现策略的原因之一。在这种情况下，使用将线程标识符映射到线程特定对象集的动态数据结构可能更节省空间。

例如，常见的策略是使用线程标识符计算哈希函数以获取哈希表的偏移量。该偏移量处的条目包含一个元组链，将线程标识符映射到其相应的线程特定对象集。

### 1.4 定义将键映射到线程特定对象集中线程特定对象的数据结构

从二维矩阵类比的角度来看，此映射根据特定列（与特定应用程序线程标识符关联的线程特定对象集）中的行（键）来识别特定矩阵条目（线程特定对象）。对于外部和内部线程特定对象集实现，都必须为此映射选择固定大小或可变大小的数据结构。

如果线程特定键值的范围相对较小且连续，线程特定对象集可以存储在固定大小数组中。例如，POSIX Pthreads 标准 [IEEE96] 定义了一个标准宏 `_POSIX_THREAD_KEYS_MAX`，用于设置 Pthreads 实现支持的最大键数。如果此宏定义的大小较小且固定，例如 64 个键，则查找时间可以是 O(1)，方法是直接使用标识线程特定对象的键索引到线程特定对象集数组。

然而，一些线程特定存储实现提供的线程特定键范围很大且几乎无界。例如，Solaris 线程在应用程序进程中对线程特定存储键的数量没有预定义限制。因此，Solaris 使用可变大小的数据结构，例如哈希表，将键映射到线程特定对象。尽管此数据结构比固定大小数组更灵活，但在分配许多键时，它可能会增加管理线程特定对象集的开销。

以下代码展示了如何在每个线程内部使用存储为 void *s 的固定大小线程特定对象数组来实现线程特定对象集。使用这种内部设计意味着无需将应用程序线程标识符映射到线程特定集。相反，我们只需提供一个将键映射到线程特定对象集中线程特定对象的数据结构。

本实现部分中显示的所有 C 代码示例均改编自 POSIX Pthreads [IEEE96] 的公开可用用户级库实现 [Mue93]。例如，与实现活动 1.4 (487) 对应的 object_set_ 数据结构包含在以下 thread_state 结构体中。Pthreads 库实现使用此结构体来存储每个线程的状态：

```
struct thread_state {
    // Thread-specific 'object' set implemented via
    // void *s.
    void *object_set_[POSIX_THREAD_KEYS_MAX];
    // ... Other thread state.
};
```

除了跟踪指向线程特定存储对象的指针数组外，thread_state 实例还包括其他线程状态。这包括指向线程栈的指针以及用于在上下文切换期间保存和恢复的线程特定寄存器的空间。我们的 Pthreads 实现还定义了几个宏以简化其内部编程：

```
// Note that <<errno>>'s key number is 0, i.e.,
// it is in first slot of array object_set_.
#define ERRNO_KEY 0

// Define a macro that's used internally to the Pthreads
// implementation to set and get <<errno>> values.
#define INTERNAL_ERRNO \
    (pthread_self ()->object_set_[ERRNO_KEY])
```

INTERNAL_ERRNO 宏使用的 pthread_self () 函数是一个内部实现子例程，用于返回指向当前活动线程上下文的指针。





### 1.5 定义键工厂。

在我们的二维矩阵类比中，键对应矩阵中的行。键工厂创建一个新键，用于唯一标识一个“逻辑全局”对象（行）。该对象的状态将物理上驻留在每个线程本地的存储中。

对于一个逻辑全局但物理上对每个线程都本地的特定对象，所有线程都使用相同的键值 k 来访问其对应的线程特定对象。因此，当前正在使用的键的数量可以存储为对所有线程全局可见。

- 下面的代码说明了我们 Pthreads 库中 pthread_key_create() 键工厂的实现。键由整数值表示：

```
typedef int pthread_key_t;
```

一个静态变量用于跟踪线程特定存储实现中的当前键计数：

```
// All threads share the same key counter.
static pthread_key_t total_keys = 0;
```

每次需要新的线程特定键时，total_keys 变量会自动递增，这相当于在我们概念上的二维矩阵中添加一行。接下来，我们定义键工厂本身：

```
int pthread_key_create (pthread_key_t *key,
             void (*thread_exit_hook)(void *)) {
    if (total_keys >= _POSIX_THREAD_KEYS_MAX) {
        // Use our internal <error> macro.
        INTERNAL_ERRNO = ENOMEM;
        return -1;
    }
    thread_exit_hook[total_keys] = thread_exit_hook;
    *key = total_keys++;
    return 0;
}
```

pthread_key_create() 函数是一个键工厂。它分配一个新键，用于唯一标识线程特定数据对象。该函数不需要内部同步，因为它必须在持有外部锁时调用，如实现活动 2.1（第 492 页）中的 TS_Proxy 所示。

创建键时，pthread_key_create() 函数允许调用线程将 thread_exit_hook 与新键关联。这个 hook 是一个函数指针，用于删除与键关联的任何动态分配的线程特定对象。当线程退出时，Pthreads 库会自动为每个注册了退出 hook 的键调用此函数指针。

为了实现此功能，指向“线程退出 hook”的函数指针数组可以作为 Pthreads 库中的静态全局变量存储：

```
// Array of exit hook function pointers that can be used
// to deallocate thread-specific data objects.
static void
(*thread_exit_hook[_POSIX_THREAD_KEYS_MAX]) (void *);
```

pthread_exit() 函数展示了退出 hook 函数在线程退出前如何被回调：

```
// Terminate the thread and call thread exit hooks.
void
pthread_exit (void *status)
{
  // ...
  for (i = 0; i < total_keys_; ++i)
    if (pthread_self ()->object_set_[i]
        && thread_exit_hook_[i])
      // Indirect pointer to function call.
      (*thread_exit_hook_[i])
        (pthread_self ()->object_set_[i]);
      // Terminate the thread and clean up internal
      // resources...
}
```

对于每个键，应用程序可以注册相同的函数指针、不同的函数指针，或任意组合的函数指针。当每个线程退出时，Pthreads 实现会调用创建每个键时注册的同一个函数。应用程序通常按如下方式实现线程退出 hook，因为删除动态分配的线程特定对象很常见：

```
void cleanup_tas_object (void *ptr) {
  // This cast is necessary to invoke the
  // appropriate destructor (if one exists).
  delete (Object_Foo *) ptr;
}
```

### 1.6 定义从线程特定对象集中存储和检索线程特定对象的方法。

从矩阵类比的角度来看，这两个方法分别设置和获取矩阵条目的值。set() 方法在矩阵条目 [k,t] 处存储一个 void*，而 get() 方法在矩阵条目 [k,t] 处检索一个 void*。在线程特定存储实现中，k 作为键参数传递，t 是通过调用 pthread_self() 返回的隐式线程标识符。

pthread_setspecific() 函数是一个 set() 方法，它使用由调用它的客户端应用程序线程传递的键来存储一个 void*：

```
int pthread_setspecific (pthread_key_t key, void *value) {
    if (key < 0 || key >= total_keys) {
        // Use our internal <errno> macro.
        INTERNAL_ERRNO = EINVAL;
        return -1;
    }

    // Store value into appropriate slot in the thread-
    // specific object set.
    pthread_self ()->object_set_[key] = value;
    return 0;
}
```

同样，pthread_getspecific() 函数使用客户端应用程序线程传递的键来检索一个 void*：

```
int pthread_getspecific (pthread_key_t key, void **value) {
    if (key < 0 || key >= total_keys) {
        // Use our internal <errno> macro.
        INTERNAL_ERRNO = EINVAL;
        return -1;
    }

    *value = pthread_self ()->object_set_[key];
    return 0;
}
```

在此实现中，这两个函数都不需要任何锁来访问其线程特定对象集，因为该集内部驻留在每个线程的状态中。

### 2 实现线程特定对象代理。

理论上，上面用 C 编写的线程特定对象集足以实现线程特定存储模式。然而，在实践中，依赖如此底层的 C 函数 API 是不可取的，原因有二：

- 尽管流行线程库（如 POSIX Pthreads、Solaris 线程和 Win32 线程）的线程特定存储 API 相似，但其语义存在细微差别。例如，与 POSIX Pthreads 和 Solaris 线程不同，Win32 线程在线程退出时不提供可靠的方式来释放在线程特定存储中分配的对象。相反，在 Solaris 线程中，没有删除键的 API。这些不同的语义使得编写可在所有三个平台上可移植运行的代码变得困难。

- POSIX Pthreads、Solaris 和 Win32 的线程特定存储 API 将线程特定对象的指针存储为 void*。虽然这种方法提供了最大的灵活性，但容易出错，因为 void* 消除了类型安全性。

为了克服这些限制，线程特定存储模式定义了线程特定对象代理。每个代理都应用代理模式 [GoF95] [POSA1] 来定义一个作为线程特定对象“替身”的对象。调用代理上方法的应用程序线程看似在访问一个普通对象，但实际上代理会将方法转发给线程特定对象。这种设计使应用程序无需知道何时或如何使用线程特定存储。它还允许应用程序使用更高级别的、类型安全的和平台无关的包装器外观 [47] 来访问由较低级别 C 函数 API 管理的线程特定对象。

线程特定对象代理的实现可以分为三个子活动：

### 2.1 定义线程特定对象代理接口。

对于线程特定对象，设计代理接口有两种策略：多态或参数化类型：

- 多态。在此策略中，抽象代理类声明并实现每个代理都支持的数据结构和方法。示例包括线程特定对象集与特定“逻辑全局”对象关联的键，或创建此键时避免竞争条件所需的锁。

对线程特定对象提供的具体方法的访问，由通用 Proxy 的子类提供，每种线程特定对象类型对应一个类。在将客户端应用程序请求转发到线程特定对象中的相应方法之前，代理首先通过代理中存储的键从线程特定对象集中检索对象指针。

使用多态来实现代理是一种常见策略 [POSA1]。然而，由于动态绑定引起的额外间接层级，它可能会带来开销。

- 参数化类型。在此策略中，代理可以由将驻留在线程特定存储中的对象类型进行参数化。与上面描述的多态策略一样，代理机制仅声明并实现



每个代理支持的数据结构和方法。它还在对线程特定对象调用指定方法之前，对线程特定对象集执行所有必要操作。参数化可以消除与多态相关的间接引用，从而提高代理的性能。

使用参数化类型策略时出现的一个关键设计问题是，选择一种方便的机制来访问代理封装的线程特定对象的方法。特别是，不同类型的线程特定对象具有不同的接口。因此，访问这些对象的机制无法定义任何具体服务方法。这与上面描述的多态策略不同。

解决此问题的一种方法是使用智能指针 [Mey95]，例如 `operator->`，也称为 C++ 箭头运算符 [Str97]。该运算符允许客户端应用程序线程访问代理，就像直接访问线程特定对象一样。`operator->` 方法会得到 C++ 编译器的特殊处理。它首先获取适当类型线程特定对象的指针，然后委托在其上调用的原始方法。

访问线程特定对象方法的另一种通用方式是应用扩展接口模式 [141]。此解决方案为代理引入了一种通用方法，允许客户端检索配置的线程特定对象支持的具体接口。

在我们的示例中，我们使用 C++ 参数化类型来定义一个类型安全的模板，应用程序可以使用该模板与具体的线程特定对象实例化线程特定对象代理：

```
template <class TYPE>
class TS_Proxy {
public:
    // Constructor and destructor.
    TS_Proxy ();
    ~TS_Proxy ();

    // Define the C++ '->' and '*' operators to access
    // the thread-specific <TYPE> object.
    TYPE *operator-> () const;
    TYPE &operator* () const;

private:
    // Key that uniquely identifies the 'logically'
    // global object that 'physically' resides locally
    // in thread-specific storage.
    mutable pthread_key_t key_;

    // "First time in" flag.
    mutable bool once_;

    // Avoid race conditions during initialization.
    mutable Thread_Mutex keylock_;

    // A static cleanup hook method that deletes
    // dynamically allocated memory.
    static void cleanup_hook (void *ptr);
};
```

此线程特定代理模板由将通过线程特定存储访问的对象类型进行参数化。此外，它定义了 C++ 智能指针 operator-> 以访问类型 TYPE 的线程特定对象。

### 2.2 实现线程特定对象代理的创建和销毁。

无论我们应用多态策略还是参数化类型策略来定义线程特定对象代理，都必须管理线程特定对象代理的创建和销毁。

我们线程特定对象代理模板类的构造函数非常简单，它仅初始化对象的数据成员：

```
template <class TYPE>
TS_Proxy<TYPE>::TS_Proxy () : once_ (false), key_ (0) { }
```

通常，代理的构造函数不会在构造函数中分配键或新的线程特定对象实例，原因有二：

- 线程特定存储语义。线程特定对象代理通常由一个线程创建，例如应用程序的主线程，该线程与使用代理的线程不同。因此，在构造函数中预初始化新的线程特定对象没有好处，因为该实例只能由创建它的线程访问。

- 延迟创建。在某些操作系统中，键是有限资源，不应在绝对必要之前分配。因此，应将它们的创建推迟到首次调用代理方法时。在我们的示例实现中，此时间点发生在 operator-> 方法中。

线程特定对象代理的析构函数给我们带来了几个棘手的设计问题。'显而易见'的解决方案是释放由键工厂分配的键。然而，这种方法存在几个问题：

- 不可移植性。编写可移植地释放键的代理析构函数很困难。例如，Solaris 线程与 Win32 和 POSIX Pthreads 不同，缺乏释放不再需要的键的 API。

- 竞争条件。Solaris 线程不提供释放键的 API 的一个原因是，高效且正确实现这一点很困难。问题是，每个线程维护键引用的对象的独立副本。只有在所有线程都退出且内存被回收后，才能安全地释放键。

由于这些问题，代理的析构函数通常是一个 'no-op'。这意味着我们在此实现中不回收键。因此，我们不实现析构函数，而是实现一个线程退出钩子函数，如实现活动 1.5 (489) 中所讨论。当线程退出时，线程特定存储实现会自动调度此钩子。它删除线程特定对象，从而确保调用对象的析构函数。

我们 TS_Proxy 类的析构函数是一个 'no-op'：

```
template <class TYPE>
TS_Proxy<TYPE>::~TS_Proxy () { }
```

为了确保调用正确的析构函数，线程退出钩子在删除之前将其 ptr 参数强制转换为适当 TYPE 的指针：

```
template <class TYPE>
void TS_Proxy<TYPE>::cleanup_hook (void *ptr) {
  // This cast invokes the destructor (if exists).
  delete (TYPE *) ptr;
}
```

请注意，cleanup_hook() 在 TS_Proxy 类中定义为静态方法。通过将此方法定义为静态，它可以作为指向函数的线程退出钩子传递给 pthread_key_create()。

### 2.3 实现对线程特定对象的访问。

如前所述，访问由代理表示的线程特定对象的方法有两种一般策略——多态和参数化类型。

使用多态策略时，每个具体代理的接口必须包含该类所代表的线程特定对象提供的所有方法。具体代理中的方法实现通常执行四个步骤：

- 创建一个新键，如果尚未创建此类线程特定对象。我们必须通过防止多个线程同时为同一 TYPE 的线程特定对象创建新键来避免竞争条件。我们可以通过应用双重检查锁定优化模式 (365) 来解决此问题。

- 该方法接下来必须使用代理拥有的键，通过其线程特定对象集获取线程特定对象。

- 如果对象尚不存在，则按需创建它。

- 请求的操作转发到线程特定对象。任何操作结果都返回到客户端应用程序线程。

为了避免在每个代理方法中重复此代码，我们建议在线程特定对象代理基类中引入一个辅助方法，以实现这些一般步骤。

使用参数化类型实例化通用代理时，可以应用实现活动 2.1 (492) 中描述的智能指针和扩展接口模式 (365) 策略，以实现任何线程特定对象方法的通用访问机制。类似于多态策略，通用访问机制必须遵循上述实现步骤。

通过使用参数化类型策略并重载 C++ 箭头运算符 operator->，应用程序可以调用 TS_Proxy 实例上的方法，就像调用 TYPE 参数实例上的方法一样。C++ 箭头运算符控制对类 TYPE 的线程特定对象的所有访问。它执行大部分工作，如下所示：

```
template <class TYPE>
TYPE *TS_Proxy<TYPE>::operator->() const {
  TYPE *tss_data = 0;
  // Use the Double-Checked Locking Optimization
  // pattern to avoid excessive locking.
  if (!tss_data) {
    // Use Scoped Locking idiom to ensure <keylock_>
    // is acquired to serialize critical section.
    Guard <Thread_Mutex> guard (keylock_);
    if (!tss_data) {
      pthread_key_create (&key_,
                          cleanup_hook);
      // Must create last so that other threads
      // don't use the key until it's created.
      once_ = true;
    }
    // <Guard> destructor releases the lock.
  }
  // Get data from thread-specific storage. Note that no
  // locks are required, because this thread's own copy
  // of the thread-specific object will be accessed.
  pthread_getspecific (key_, (void **) &tss_data);
  // Check if it's the first time in for this thread.
  if (tss_data == 0) {
    // Allocate memory dynamically off the heap,
    tss_data = new TYPE;
    // Store pointer in thread-specific storage.
    pthread_setspecific (key_, (void *) tss_data);
  }
  return tss_data;
}
```





TS_Proxy 模板是一个代理，它将普通 C++ 类转换为类型安全的类，其实例驻留在线程特定存储中。它将 operator-> 方法与 C++ 特性（如模板、内联和重载）相结合。此外，它还使用常见的并发控制模式和惯用法，例如 Double-Checked Locking Optimization (353)、Scoped Locking (325) 和 Strategic Locking (333)。

Double-Checked Locking Optimization 模式在 operator-> 中用于两次测试 once_ 标志。虽然多个线程可能同时访问 TS_Proxy 的同一实例，但只有一个线程可以通过 pthread_key_create() 方法有效地创建一个键。然后，所有线程都使用此键来访问其关联的参数化类 TYPE 的线程特定对象。因此，operator-> 方法使用类型为 Thread_Mutex 的 key_lock 来确保同一时间只有一个线程执行 pthread_key_create()。

创建 key_ 后，访问线程特定对象不再需要其他锁定，因为 pthread_getspecific() 和 pthread_setspecific() 函数都从客户端应用程序线程的状态中检索类 TYPE 的线程特定对象，该状态与其他线程独立。除了减少锁定开销之外，上面所示的类 TS_Proxy 的实现还屏蔽了应用程序代码关于对象局限于调用线程这一事实。

扩展接口和多态代理的实现与上面所示的通用智能指针方法类似。多态代理方法只是转发线程特定对象的一个方法并返回结果。同样，扩展接口方法从线程特定对象返回一个扩展接口，并将其传回给客户端。

### 示例已解决

下面的应用程序与示例部分中的原始日志服务器类似。下面所示的 logger() 函数是每个线程的入口点，每个线程都有自己与远程客户端应用程序的唯一连接。主要区别在于，logger() 函数使用在实现活动 2.3 (496) 中定义的 TS_Proxy 模板类来访问 errno 值。

以下 Error_Logger 类实例化了此模板：

```
class Error_Logger { // Define a simple logging API.
public:
  // Return the most recent error residing in thread-
  // specific storage.
  int last_error();

  // Format and display a logging message.
  void log(const char *format, ...);

  // ...
};
```

Error_Logger 类定义了“逻辑”上全局但物理上线程特定的日志记录器对象的类型，该对象通过以下 TS_Proxy 线程特定对象代理模板创建：

```
static TS_Proxy<Error_Logger>::my_logger;
```

logger() 函数由日志服务器中的每个连接处理线程调用。我们使用 Wrapper Facade 模式 (47) 中描述的 SOCK_Stream 类从网络连接读取数据，而不是直接访问较低级别的 C Socket API：

```
static void *logger(void *arg) {
  // Network connection stream.
  SOCK_Stream *stream =
    static_cast<SOCK_Stream *>(arg);

  // Read a logging record from the network connection
  // until the connection is closed.
  for (;;) {
    char log_record[MAXREC];

    // Check to see if the recv() call failed, which
    // is signified by a return value of -1.
    if (stream->recv(log_record, MAXREC) == -1) {
      if (my_logger->last_error() == EWOULDBLOCK) {
        // Sleep a bit and try again.
        sleep(1);
      }
      else // Record error result.
        my_logger->log
          ("*recv failed, errno = %d\n",
           my_logger->last_error());
    }
  } // Other processing.
}
```

考虑上面对 my_logger->last_error() 方法的调用。C++ 编译器生成代码，将此调用替换为两个方法调用。第一个是对 TS_Proxy::operator-> 的调用，它返回驻留在线程特定存储中的相应 Error_Logger 实例。然后，编译器生成对先前调用返回的 Error_Logger 对象的 last_error() 方法的第二个方法调用。在这种情况下，TS_Proxy 作为一个代理，允许应用程序访问和操作线程特定的错误值，就像它是一个普通的 C++ 对象一样。

## 变体

从 JDK 1.2 开始，Java 通过类 java.lang.ThreadLocal 支持线程特定存储模式。类 java.lang.ThreadLocal 的一个对象是一个线程特定对象代理，它对应于我们二维矩阵类比中的一行。ThreadLocal 对象通常作为中心位置的静态变量创建，以便它们广泛可见。ThreadLocal 内部哈希表维护线程特定对象的条目，每个线程一个。这些条目的类型为 Object，这意味着哈希表不知道它所持有对象的具体类型。因此，应用程序必须保留该知识并执行必要的向下转型，这在实现活动 1.1 (484) 和 2 (491) 中讨论过，有其优缺点。

Java 应用程序线程可以通过调用 foo.set(newValue) 来设置 ThreadLocal 对象 foo 的值。类型为 ThreadLocal 的 foo 对象使用线程标识符从哈希表中返回线程的当前对象条目。哈希表是一个普通的数据结构，但通过调用 Collections.synchronizedMap(hashTable) 在哈希表周围包装一个线程安全层。此功能结合了 Decorator (GoF95) 和 Thread-Safe Interface 模式 (345)，以确保现有的 Java 集合将被正确序列化。

类 java.lang.InheritableThreadLocal 是 ThreadLocal 类的扩展。这个子类允许子线程从其父线程继承所有线程特定对象，值预设为其当前父线程的值。

## 已知用途

线程特定存储模式的广泛使用示例是支持 errno 机制的操作系统平台，例如 Win32 和 Solaris。Solaris 在 <errno.h> 中定义了以下 errno 定义：

```
#define errno (*(__errno()))
```

此宏调用的 __errno() 函数可以基于我们在实现活动 1 [484] 中描述的低级 C 线程特定存储函数，按如下方式实现：

```
int *errno() {
    // Solaris ensures that static synchronization
    // objects are always initialized properly.
    static pthread_mutex_t keylock;
    static pthread_key_t key;
    static int once;
    int *error_number = 0;

    if (!once) {
        // Apply Double-Checked Locking Optimization.
        pthread_mutex_lock(&keylock);
        if (!once) {
            // Note that we pass in the <free> function
            // so the <error_number> memory will be
            // deallocated when this thread exits!
            pthread_key_create(&key, free);
            once = 1;
        }
        pthread_mutex_unlock(&keylock);
    }

    // Use key-> to retrieve <error_number> from the
    // thread-specific object set.
    pthread_getspecific(key, &error_number);
    if (error_number == 0) {
        // If we get here, then <error_number> has not
        // been created in this thread yet. Thus, we'll
        // create it and store it into the appropriate
        // location in the thread-specific object set.
        error_number = (int *)malloc(sizeof(int));
        pthread_setspecific(key, error_number);
    }

    return error_number;
}
```

Win32 的 GetLastError() 和 SetLastError() 函数以类似的方式实现线程特定存储模式。

在 Win32 操作系统 API 中，窗口由线程拥有 [Pet95]。每个拥有窗口的线程都有一个私有消息队列，操作系统在其中排队用户界面事件。然后，事件处理 API 调用从调用线程驻留在线程特定存储中的消息队列出队下一条消息。




COM 中的活动模板库使用扩展接口方法来实现线程特定存储模式。

OpenGL [NDW93] 是用于渲染三维图形的 C API。程序通过多边形来渲染图形，这些多边形通过反复调用 glVertex() 函数将多边形的每个顶点传递给库来描述。在将顶点传递给库之前设置的状态变量决定了 OpenGL 在接收顶点时确切地绘制什么。此状态作为封装的全局变量存储在 OpenGL 库中或显卡本身上。在 Win32 平台上，OpenGL 库为使用该库的每个线程在线程特定存储中维护一组唯一的状态变量。

线程特定存储在 ACE 框架 [Sch97] 中用于实现其错误处理方案，该方案类似于“示例已解决”部分中描述的方法。此外，ACE 使用 C++ 模板实现了类型安全的线程特定对象代理，如实现活动 2 (491) 中所述。ACE 线程特定存储模板类称为 ACE_TSS。

本地电话簿服务。线程特定存储模式的一个现实示例存在于电话簿服务中。例如，在美国，'logically global' 号码 411 可用于连接特定区号或地区的本地目录协助操作员。

后果 使用线程特定存储模式有四个好处：

效率。线程特定存储模式可以这样实现：访问线程特定数据时无需加锁。例如，通过将 errno 放入线程特定存储中，每个线程可以可靠且高效地设置和测试在该线程中调用的方法的完成状态，而无需使用复杂的同步协议。此设计消除了线程内共享数据的锁定开销，这比获取和释放互斥量 [EBKF+92] 更快。

可重用性。应用包装器外观模式 (47) 并将可重用的线程特定存储模式代码与特定于应用程序的类解耦，可以保护开发人员免受微妙且不可移植的线程特定键创建和分配逻辑的影响。例如，双重检查锁定优化模式 (365) 可以集成到可重用的线程特定对象代理组件中，以自动防止竞态条件。

易用性。当用包装器外观封装时，线程特定存储对应用程序程序员来说相对易于使用。例如，线程特定存储可以在源代码级别由抽象（例如线程特定对象代理模板）或宏（例如 `errno`）完全隐藏。因此，将类更改为线程特定类或从线程特定类更改，只需更改定义该类对象的方式即可。

可移植性。线程特定存储在大多数多线程操作系统平台上均可用。它可以在缺乏该功能的平台上方便地实现，例如 VxWorks 或 pSOS。此外，线程特定对象代理可以在统一且可移植的接口后面封装平台相关的操作。因此，将应用程序移植到另一个线程库（例如 Win32 中的 TLS 接口）只需更改 `TS_Proxy` 类，而无需更改使用该类的应用程序代码。

但是，使用线程特定存储模式的以下是 *劣势*：

- 请考虑我们的日志服务器，它使用线程池来处理来自客户端的传入日志记录。除了将日志记录写入持久存储外，每个线程还可以记录其执行的服务数量和类型。此日志机制可以通过线程特定存储作为全局 `Error_Logger` 对象来访问。但是，一种更简单的方法（尽管可能效率较低且更具侵入性）是将每个日志线程表示为活动对象 (369)，并将 `Error_Logger` 的实例作为数据成员存储，而不是存储在线程特定存储中。在这种情况下，`Error_Logger` 可以作为数据成员由活动对象方法访问，或作为参数传递给活动对象调用的所有外部方法或函数。

它模糊了系统的结构。使用线程特定存储可能会使应用程序更难以理解，因为它模糊了其组件之间的关系。例如，从检查我们的日志服务器的源代码中并不明显每个线程都有自己的 Error_Logger 实例，因为 my_logger 看起来像一个普通的全局对象。在某些情况下，可以通过显式地使用包含或聚合关系来表示组件之间的关系，从而消除对线程特定存储的需求。

它限制了实现选项。并非所有语言都支持参数化类型或智能指针，并且并非所有应用程序类都提供扩展接口 [141]。因此，线程特定对象代理的“优雅”实现解决方案不能应用于所有系统。当发生这种情况时，必须使用不那么优雅且效率较低的解决方案（例如多态性或低级函数）来实现线程特定存储模式。

## 另请参见

例如 errno 之类的线程特定对象通常用作每线程单例 [GoF95]。然而，并非所有线程特定存储的用途都是单例，因为一个线程可以从线程特定存储中分配多个类型的实例。例如，通过 ACE_Task [Sch97] 实现的每个活动对象 (369) 实例都存储一个线程特定的清理挂钩。

线程特定存储模式与数据所有权模式 [Mck95] 相关，其中线程调解客户端对对象的访问。

## 致谢

Tim Harrison 和 Nat Pryce 是线程特定存储模式原始版本的合著者。感谢 Tom Cargill 对该模式原始版本的评论。

# 6 将模式编织在一起

> "我的语言的界限就是我的世界的界限。"
> 路德维希·维特根斯坦

> “没有哪个模式是孤岛，完整无缺；每个模式都是大陆的一部分，是主体的一部分。”
> 约翰·多恩《虔诚》的改写

本书中的模式可以单独应用，每个模式都有助于解决与并发和网络相关的一组特定力量。

但是，仅以独立方式使用这些模式会不必要地限制其威力，因为现实世界的软件系统无法通过孤立地解决问题来有效开发。

为了增强本书的威力，本章展示了第 2 章至第 5 章中介绍的模式如何相互连接、补充和完善，以构建高质量分布式对象计算中间件以及并发和网络应用程序的模式语言奠定基础。此外，我们概述了这些模式中的许多模式如何应用于并发和网络上下文之外。

## 6.1 从单个模式到模式语言

第 2 章中介绍的模式以自包含的方式描述，[POSA1] 中的模式也是如此。例如，模式的上下文尽可能一般地表达，以避免将其适用性限制在其他问题、模式或设计的特定配置中。因此，每当出现它们所解决的问题时，都可以应用这些模式。此外，模式的解决方案描述和实现指南都不关注其他模式描述的类似问题的解决方案。每个模式只引用那些有助于实现其自身解决方案结构和动态的模式。

## 没有模式是孤岛

不幸的是，专注于单个模式不能有效地支持现实世界软件系统的构建。例如，在开发并发和网络系统时，必须解决许多相互关联的设计问题和力量，如第 1 章“并发和网络对象”中描述的 Web 服务器示例所示。在处理关键设计和实现问题时，必须考虑这些关系。因此，无论其个别效用如何，独立模式只能孤立地解决小问题，因为它们不考虑其适用的更大上下文。

即使独立模式以某种方式相互连接，使其有可能解决更大的问题，也可能很难从它们的描述中提取这些关系。例如，如果两个模式描述相互引用，可能不明显应该先应用哪个模式。但是，使用模式开发软件应用程序和系统时，应用模式的顺序对于它们的成功集成可能至关重要 [Bus00a]。

正确排序的重要性对架构模式尤其相关，因为架构模式引入了定义整个软件系统基线架构的结构。这种结构中的每个组件本身都是“复杂”的，而且这些组件通常可以使用其他设计模式来实现。因此


表达此类模式之间的精确关系，以确定先应用哪个模式、后应用哪个模式，这一点至关重要。

例如，Reactor 架构模式（179）引入了一个参与者——事件处理器——其具体实现可以定义自己的并发模型。因此，Reactor 模式 Variants 部分中关于事件处理器实现的讨论引用了适用的并发模式，包括 Active Object（369）和 Monitor Object（399）。

同样，为了说明哪些特定类型的事件处理器对网络应用有用，Reactor 的实现指南引用了 Acceptor-Connector 模式（285）。反过来，该模式引入了一个参与者——服务处理器——其具体实现也可以定义自己的并发模型。因此，服务处理器的实现指南再次引用了 Active Object 和 Monitor Object 模式。各种模式参与者之间这种有些绕的相互关系在下图中有所说明：

![](img/684ff3675353cc8b1d0fe86cb788627a_539_0.png)

然而，在孤立地阅读 Reactor 模式描述时，不清楚如何在存在 Acceptor-Connector（其也可能使用这些模式）的情况下有效地应用 Active Object 或 Monitor Object。例如，Reactor 模式没有指定 Reactor 是否应该应用 Active Object 来实现特定类型的事件处理器。它也没有指定使用 Reactor 的 Acceptor-Connector 是否应该使用 Monitor Object 来实现其 acceptor、connector 和 service handler。

一般来说，这四种模式的所有可能组合并不都有用。但是，由于每个模式描述都是自包含且相互独立的，因此很难从单个模式描述中提取出有用的组合。

## 迈向模式语言

为了支持特定软件系统或应用程序框架系列的开发 [POSA1]，应对可用模式集应用更广阔的视角。特别是，模式不应仅被视为孤岛。相反，它们应被编织成相互关联的模式网络，这些网络定义了系统地解决软件开发问题的过程 [Cope96] [Gab96] [Cope97]。我们称这些为 *模式语言*。

模式语言不是形式语言，尽管它们确实提供了讨论特定问题的词汇 [SFJ96]。模式和模式语言共同帮助开发人员传达架构知识、学习新的设计范式或架构风格，并避免那些传统上只能通过昂贵经验才能避免的陷阱和坑 [PLoPD1]。

一个或多个模式定义了模式语言的“入口点”，并解决在开发特定类型的应用程序或应用程序部分时必须解决的最粗粒度问题。阅读本书时，您可以将架构模式识别为解决软件架构中粗粒度问题的模式。每个入口点模式指定应使用哪些其他模式来解决原始问题的子问题，以及应用这些其他模式的顺序。

因此，被引用的模式完成了这些“较大”的模式，而这些模式反过来指定了在特定问题存在下“较小”模式的有用组合。在软件架构中，这些较小的模式通常对应于 *设计* 模式。较小的模式随后可以定义如何在其自身解决方案中应用其他模式，以解决额外的子问题。将较大模式迭代分解为较小模式的过程持续进行，直到给定领域中的所有问题都由指定模式解决。

因此，随着模式编写者对其领域越来越熟悉，他们应努力连接可以相互补充和“完成”的模式 [AIS77]。通过一次应用一个模式 [Ale79] [Bus00b] 并遵循模式之间的关系，就有可能生成高质量的软件架构和设计。生成的模式语言是“协同”的，也就是说，它大于其组成模式之和。例如，连接的模式通过解决软件开发过程中出现的一组问题，有助于产生更好的系统架构。每个解决方案都建立在模式语言中模式所解决的相关问题的解决方案之上。

为了说明这种迭代分解过程，本章前面展示的 Reactor（179）示例中的模式可以集成形成一个微型模式语言。我们不再将 Acceptor-Connector 模式（285）作为实现 Reactor 事件处理器的一个选项，而是可以要求应用它。因此，在 Reactor 的架构结构中可能有三种类型的事件处理器——acceptor、connector 和 service handler——其中后者可以使用并发模型（如 Active Object（369）和 Monitor Object（399））来实现：

![](img/684ff3675353cc8b1d0fe86cb788627a_541_0.png)

以这种方式重构这四种模式之间的关系对 Reactor 实现有两个影响：

- 它确保 Reactor 模式的实现者指定与 Acceptor-Connector 模式关联的“正确”类型的事件处理器——acceptor、connector 和 service handler。将 Active Object 和 Monitor Object 模式与 Acceptor-Connector 相关联，也澄清了哪种类型的事件处理器——service handler——最适合引入并发。
- 可以从 Reactor 模式中删除对并发模式的引用，只需在 Acceptor-Connector 模式中出现。这简化了四种模式之间的关系，并强调了重要的关系。

我们使用 Reactor、Acceptor-Connector、Active Object 和 Monitor Object 模式创建的这个微型模式语言有助于生成良好的软件架构，因为如果单独应用 Reactor 或其他模式之一，可能会发生的常见实现错误可以被避免。重构模式之间的关系还有助于提高我们对这四种模式如何连接到更广泛的模式语言（该语言可以生成更大的架构结构）的集体理解。

## 6.2 中间件和应用程序的模式语言

在本节中，我们希望探讨本书中描述的模式之间存在的关系。我们的目标是定义模式语言的基础，该语言支持比单独应用模式更有效地开发并发和网络软件系统。

我们应用一个两步过程，将本书中的模式连接成模式语言：

- 识别模式关系。首先，我们检查每个模式的自包含描述，以确定模式中列出的哪些关系应保留，哪些应忽略。特别是，我们只考虑模式之间的“uses”关系，忽略所有其他关系，例如“is used by”和传递关系。我们还将对其他模式的所有可选使用纳入我们的关系集中。
- 定义模式顺序。其次，基于剩余的关系，我们定义语言中模式的顺序，即哪些模式是入口点，哪些模式是后续模式，哪些模式是叶节点。在我们的语言中，我们将范围最广的模式——架构模式——定义为入口点。“uses”关系随后定义了模式之间的顺序。

### 模式语言详解

通过遵循上述策略，我们将本书中描述的模式连接成模式语言。该语言在下图中总结。我们建议您在阅读模式语言条目时参考此图。

如果模式在其实现中使用另一个模式，它会用箭头指向该模式。对于被其他模式频繁引用的模式，“重复”条目可以避免过多交叉关系。架构模式被阴影标记，以指示语言“开始”的位置。





![](img/684ff3675353cc8b1d0fe86cb788627a_543_0.png)

## 半同步/半异步

半同步/半异步架构模式（423）用于构建并发系统，该系统可采用异步与同步服务处理相结合的方式实现。

该模式引入了两个用于异步和同步服务处理的指定层，以及一个排队层，该排队层允许服务在另外两层之间交换消息和数据。

如果操作系统支持复杂的异步I/O操作，可以使用主动器模式（215）来实现异步服务处理层。活动对象模式（369）和监视器对象模式（399）可帮助实现排队层。半同步/半异步模式的半同步/半反应式变体可以通过将反应器模式（179）与活动对象模式（369）相结合来实现。

## 领导者/追随者

领导者/追随者架构模式（447）提供了一种并发模型，允许多个线程轮流共享一组事件源，以检测、分解复用、分发和处理发生在事件源上的服务请求。

该模式的核心是线程池机制。它允许多个线程自行协调，并保护涉及检测、分解复用、分发和处理事件的临界区。每次只允许一个线程——即领导者——等待一组事件源上发生事件。与此同时，其他线程——即追随者——可以排队等待轮到自己成为领导者。

当当前领导者线程从事件源集中检测到事件时，它首先将一个追随者线程提升为新的领导者。然后它扮演处理线程的角色，将事件分解复用并分发到指定的事件处理程序。事件处理程序随后执行所需的应用程序特定事件处理。在领导者线程等待线程共享的事件源集上的新事件时，多个处理线程可以并发运行。处理完其事件后，处理线程恢复为追随者角色，并等待再次成为领导者线程。

监视器对象模式（399）可用于实现允许多个线程自行协调的线程池机制。反应器模式（179）或主动器模式（215）可用于将事件从事件源集分解复用并分发到其指定的事件处理程序。

## 反应器

反应器架构模式（179）构建事件驱动的应用程序，特别是服务器，这些服务器同时接收来自多个客户端的请求，但以迭代方式处理它们。

该模式引入了两个协作组件：反应器和同步事件分解复用器。它们将传入请求分解复用并分发到一组事件处理程序，这些处理程序定义了处理这些请求的应用程序服务。客户端的请求通过句柄接收，响应通过句柄发送，句柄封装了网络系统中的传输端点。

一般来说，有三种类型的事件处理程序——接受器、连接器和服务处理程序——如接受器-连接器模式（285）所规定。封装IPC机制的句柄通常根据外观封装器设计模式（47）实现。线程安全的反应器可以使用策略化锁定模式（333）实现。反应器模式的定时器队列机制可以使用异步完成令牌模式（261）来识别哪个事件处理程序已过期。

## 主动器

主动器架构模式（215）构建事件驱动的应用程序，特别是服务器，这些服务器同时接收和处理来自多个客户端的请求。

应用程序服务分为两部分：

- 异步执行的操作，例如接收客户端请求。
- 相应的完成处理程序，用于处理这些异步操作的结果，例如特定的客户端请求。

异步操作由异步操作处理器执行，该处理器将这些异步操作的结果——完成事件——插入到完成事件队列中。然后主动器使用异步事件分解复用器从完成事件队列中移除完成事件，并将其分发到适当的完成处理程序以完成服务处理。客户端的请求通过句柄接收，响应通过句柄发送，句柄封装了网络系统中的传输端点。

为了支持从异步操作到其指定完成处理程序的完成事件的有效分解复用和分发，异步操作处理器和主动器都可以使用异步完成令牌模式（261）来识别哪个异步操作已完成以及哪个完成处理程序应处理其结果。与反应器模式类似，有三种一般类型的完成处理程序——接受器、连接器和服务处理程序——如接受器-连接器模式（285）所规定。异步操作处理器以及封装IPC机制的句柄，都可以根据外观封装器模式（47）实现。线程安全的主动器可以使用策略化锁定模式（333）实现。

## 拦截器

拦截器架构模式（109）允许以透明的方式向应用程序框架添加功能。当发生框架内部事件时，该功能会自动调用。

拦截器模式为框架内部选定的事件类型指定并暴露拦截器接口回调。应用程序可以从此接口派生具体拦截器，以实现带外功能，以应用程序特定的方式处理相应事件类型的发生。为每个拦截器提供一个分发器，以便应用程序可以将其具体拦截器注册到框架中。每当指定事件发生时，框架都会通过其关联的分发器回调具体拦截器。在事件处理期间必须修改框架行为的具体拦截器可以利用上下文对象，这些对象提供对框架内部状态的受控访问。当框架分发具体拦截器时，会将上下文对象传递给它们。

扩展接口模式（141）可用于帮助避免实现多个具体拦截器。相反，单个拦截器实现多个接口，每个接口对应一个特定的具体拦截器。同样，组件配置器模式（75）可用于在运行时动态地将具体拦截器链接到具体框架中。

## 接受器-连接器

接受器-连接器设计模式（285）将网络系统中的连接建立和服务初始化与服务处理解耦。

该模式引入了三种类型的组件：

- 服务处理程序定义网络系统中端到端服务的一半，并处理来自其连接的远程对等方的请求。
- 接受器执行被动连接建立，接受来自远程对等方的连接请求，并初始化服务处理程序以处理来自这些对等方的后续服务请求。
- 连接器执行主动连接建立，并代表服务处理程序向远程组件发起连接。连接建立后，它即与远程组件通信。

接受器、连接器和服务处理程序通过句柄与对等方发送和接收请求，句柄封装了网络系统中的传输端点。

为了同时处理多个服务请求，服务处理程序可以使用活动对象（369）和监视器对象（399）模式定义的并发模型来实现。用于访问底层操作系统IPC机制的句柄可以通过外观封装器模式（47）实现。

## 组件配置器

组件配置器设计模式（75）允许系统在运行时链接和取消链接其组件实现，而无需修改、重新编译或静态重新链接应用程序。它还支持将组件重新配置到不同的进程中，而无需关闭并重新启动正在运行的进程。

在此模式中，组件定义了一个统一接口，用于配置和控制其提供的特定类型的应用程序服务或功能。具体组件以应用程序特定的方式实现该接口。应用程序或管理员可以使用组件接口动态地初始化、挂起、恢复和终止其具体组件，以及获取每个已配置具体组件的运行时信息。具体组件被打包到合适的配置单元中，例如动态链接库（DLL）或共享库，该单元可以在组件配置器的控制下动态地链接到应用程序中或从中取消链接。这使用组件仓库来跟踪配置到应用程序中的所有具体组件。

使用组件配置器配置到网络系统中的组件可以是接受器、连接器和服务处理程序（如接受器-连接器模式（285）所定义），也可以是拦截器（如拦截器模式（109）所定义）。





## Active Object

Active Object设计模式（369）将方法执行与方法调用解耦，以增强并发性并简化对驻留在自身控制线程中的对象的同步访问。代理代表活动对象的接口，仆人提供对象的实现。代理和仆人都在独立线程中运行，因此方法调用和方法执行可以并发运行。在运行时，代理将客户端的方法调用转换为方法请求，这些请求由调度器存储在激活列表中。调度器的事件循环在与仆人相同的线程中持续运行，从激活列表中取出方法请求并将其分发给仆人。客户端可以通过代理在调用方法时返回的future来获取方法执行的结果。

扩展接口模式（141）有助于提供特定于角色的代理，因此客户端只能访问活动对象中它们需要的服务。监视器对象模式（399）可用于实现线程安全的激活列表。

## Monitor Object

监视器对象设计模式（399）同步并发方法执行，以确保同一时间只有一个方法在对象内运行。它还允许对象的方法协作地安排其执行序列。

客户端只能通过监视器对象的同步方法访问其定义的函数。为防止涉及监视器对象状态的竞争条件，监视器对象内同一时间只能运行一个同步方法。每个受监视的对象都包含一个监视器锁，同步方法使用该锁来序列化其对对象行为和状态的访问。此外，同步方法可以根据与监视器对象关联的一个或多个监视器条件，确定其挂起和恢复执行的情况。

扩展接口模式（141）有助于导出监视器对象的特定于角色的视图，因此客户端只能访问它们需要的服务。线程安全接口模式（345）有助于防止当监视器对象的同步方法调用同一监视器对象上的另一个同步方法时发生自锁死。

## Wrapper Facade

包装器外观设计模式（47）将现有非面向对象API提供的函数和数据封装在更简洁、健壮、可移植、可维护和内聚的面向对象类接口中。

扩展接口模式（141）可用于允许客户端访问包装器外观的某些与实现相关的方面。在不支持高效或可移植异常处理的平台上实现包装器外观的错误处理机制时，线程特定存储模式（475）可能很有用。

## Extension Interface

扩展接口设计模式（141）在开发人员扩展或修改组件功能时，防止接口臃肿和客户端代码中断。多个扩展接口可以附加到同一组件，每个接口都定义了组件与其客户端之间的契约。

使用扩展接口模式，组件的功能仅通过扩展接口导出，每个实现的角色对应一个接口。因此，客户端访问接口，但从不直接访问组件实现。关联的工厂负责创建组件实例并将初始接口引用返回给客户端。客户端可以使用此接口检索其他扩展接口。

组件内扩展接口功能的实现可以使用活动对象（369）和监视器对象（399）模式在其自身控制线程中运行。

## Asynchronous Completion Token

异步完成令牌设计模式（261）允许客户端异步调用服务上的操作，并在操作完成并返回结果时高效分发其后续处理操作。

对于客户端在服务上调用的每个异步操作，客户端都会创建一个异步完成令牌（ACT），用于标识处理操作完成所需的操作和状态。客户端将ACT连同操作一起传递给服务。当服务回复客户端时，其响应必须包含最初发送的ACT。然后客户端使用ACT来标识处理异步操作结果的完成处理程序。

## Thread-Specific Storage

线程特定存储设计模式（475）允许多个线程使用一个“逻辑全局”访问点来检索局部于线程的对象（称为“线程特定对象”），而无需为每次对对象的访问承担锁定开销。

特定线程的线程特定对象使用线程特定对象集进行维护。特定线程特定对象的全局访问点可以由线程特定对象代理实现。这隐藏了线程特定对象的创建细节，并在访问其方法时从线程特定对象集中检索它。

通过代理访问线程特定对象方法的替代方案是使用扩展接口模式（141），其中代理返回线程特定对象实现的接口。双重检查锁定优化模式（353）通常用于在多线程应用程序中正确且透明地创建线程特定对象。

## Thread-Safe Interface

线程安全接口设计模式（345）最大限度地减少锁定开销，并确保组件内部方法调用不会因尝试重新获取组件已持有的锁而导致“自锁死”。使用此模式，组件的方法分为两类：实现方法和接口方法：

- 实现方法，是组件内部的方法，客户端无法调用，实现组件的功能（如有必要，通过调用其他实现方法）。实现方法“信任”它们被正确调用，因此不获取/释放锁。
- 相比之下，接口方法将组件的功能导出到客户端。这些方法首先通过获取锁来“检查”，将方法的执行委托给适当的实现方法，并在实现方法执行完毕后最终释放锁。接口方法绝不会调用同一组件上的其他接口方法。

策略化锁定模式（333）可用于实现锁的获取和释放，以及参数化所使用的锁类型。

## Double-Checked Locking Optimization

双重检查锁定优化设计模式（353）在程序执行期间仅需以线程安全方式一次获取锁的关键代码段中，减少竞争和同步开销。

该模式使用一个标志来指示在获取保护它的锁之前是否有必要执行关键代码段。如果关键代码段代码已初始化，则无需再次执行，从而避免不必要的锁定开销。

策略化锁定模式（333）用于实现锁的获取和释放，以及参数化所使用的锁类型。

## Strategized Locking

策略化锁定设计模式（333）参数化组件中保护其关键代码段免受并发访问的同步机制。这允许将组件的同步机制实现为“可插拔”类型。每个类型对象化特定的同步策略，例如互斥量、读写锁或信号量。这些可插拔类型的实例可以定义为包含在组件中的对象，组件可以使用这些对象高效地同步其方法实现。

作用域锁定习语（325）可用于获取和释放通过策略化锁定模式参数化到组件中的特定类型的锁。此外，策略化锁定可以将应用作用域锁定习语的保护类模板化，以便同步机制可以透明地参数化。

## Scoped Locking

作用域锁定C++习语（325）确保当控制进入作用域时获取锁，并在控制离开作用域时自动释放锁，无论作用域的返回路径如何。

该模式定义了一个保护类，其构造函数在控制进入作用域时自动获取锁，其析构函数在控制离开作用域时自动释放锁。保护类的实例被创建以在定义关键代码段的方法或块作用域中获取和释放锁。





## 模式语言的讨论

上面的模式简要描述和模式关系图揭示了大多数模式以多种方式相互补充和完善，从而形成模式语言：

- 虽然每个模式单独使用都很有用，但模式语言更加强大，因为它集成了重要问题领域中特定问题的解决方案，例如事件处理、连接管理和服务访问、并发模型以及同步策略。在开发并发和网络系统时，这些问题领域中的每个问题都必须以连贯且一致的方式得到解决。

- 模式语言还揭示了这些一般问题领域之间的相互依赖性。例如，为网络应用程序选择特定的事件处理模式时，并非所有潜在可用的并发模式都能有效应用。

只有将模式连接成模式语言时，这两点才变得清晰，因为每个模式单独使用时只关注自身。这使得更难以识别模式间关系并有效解决更复杂的系统架构问题。相比之下，基于模式的设计可以通过一致且协同地集成模式，更成功地满足软件系统的需求。

我们的模式语言已应用于许多现实世界的应用程序，特别是但不限于使用ACE框架[Sch97]构建的系统。因此，这种语言是指定和实现中间件及应用程序的重要工具。但是请注意，模式语言是不完整的，它为开发分布式对象计算中间件以及并发和网络应用程序的更大语言奠定了基础。

幸运的是，我们的模式语言可以通过应用模式文献中定义的其他模式来完善。例如，拦截器模式[109]与本书中介绍的大多数其他模式正交。然而，代理架构模式[POSA1]为分布式软件系统定义了基本结构，它通常使用拦截器模式来支持带外扩展[NMM99] [HS99a]，并使用半同步/半异步架构模式(423)或其半同步/半反应式变体[Sch98b]来构建其代理组件。因此，代理模式将拦截器模式与我们模式语言中的其他模式连接起来，并明确阐明了它们之间的关系。

文献中的其他模式有助于完善我们语言中的模式。例如，由Acceptor-Connector模式(285)定义的对等服务处理程序可以使用半对象加协议模式[Mes95]和/或抽象会话模式[Pry99]来实现。同样，代理模式的远程代理变体[GoF95] [POSA1]可用于实现特定的拦截器(109)变体。还有其他示例：转发器-接收器模式[POSA1]有助于实现半同步/半异步模式[423]的半同步/半反应式变体。同样，代理模式[POSA1]和对象同步器[SPM99]模式可用于实现活动对象模式(369)的变体。

我们的模式语言还可以整合最初由并发和网络以外领域的示例所激发的模式。例如，本书中描述的模式引用了许多众所周知的通用模式，包括来自[GoF95]的抽象工厂、适配器、桥接、命令、装饰器、外观、工厂方法、迭代器、中介者、备忘录、观察者、单例、策略和模板方法，来自[POSA1]的命令处理器、分层、管道和过滤器以及反射，来自[PLoPD3]的管理器和空对象，以及来自[Pree95]的钩子方法。

所有这些相互连接的模式的整合形成了一个更广泛的模式语言，用于开发分布式对象计算中间件以及并发和网络应用程序。这种语言无疑可以通过其他已发布模式或尚待发现和记录的模式进行扩展。每次扩展都会使模式语言变得更加强大、完整和富有表现力。通过这种方式，我们可以改进并发和网络软件系统中模式的整合。

## 6.3 超越并发和网络

在前面的章节中，我们展示了本书中描述的模式与其他来源的模式共同构成了开发分布式对象计算中间件以及并发和网络应用程序的模式语言基础。虽然这种模式语言强调了这些模式在特定领域中的应用，但许多模式也适用于该领域之外。

分析模式的问题部分和已知用途部分揭示，许多模式的范围比本书所暗示的焦点更广。例如，外观包装器模式(47)通常适用于任何需要使用面向对象类接口封装现有独立函数和数据的领域。其他模式适用于许多系统中出现的特定类型的问题。例如，扩展接口模式(141)解决了如何设计对多角色组件提供的功能进行可扩展访问的问题。

因此，在本节中，我们概述了本书中的模式可以应用于并发和网络之外的领域。

### 图形用户界面

我们描述的几种模式已被用于设计和实现各种图形用户界面：

- 外观包装器模式(47)通常用于封装特定GUI库的细节，以向应用程序开发人员隐藏其实现细节。该模式在GUI库环境中的两个著名已知用途是Microsoft Foundation Classes (MFC) [Pro99]和Java Swing库 [RBV99]。

- 反应器(179)模式的变体已被应用于在具有图形用户界面的系统中组织事件处理。例如，反应器模式由Interviews Dispatcher框架实现，用于定义应用程序的主事件循环并管理与一个或多个物理GUI显示器的连接[LC87]。反应器模式也用于X Windows发行版中的Xt工具包。

### 组件

多种模式适用于组件和基于组件的开发环境：

- 外观包装器模式(47)指定了如何实现内聚低级组件的集合，并在各种上下文中应用它们，例如用于线程和进程间通信的组件[Sch97]。

- 组件配置器模式(75)支持组件实现的动态配置和重新配置。除了作为动态安装操作系统设备驱动程序的基础[Rago93]之外，该模式也是动态下载和配置Java小程序的基础[JSS97b]。

- 拦截器模式(109)引入了一种构建可扩展组件和应用程序的机制。其已知用途部分列出了应用此模式的当代组件模型，例如Microsoft的组件对象模型(COM) [Box97]、Enterprise JavaBeans (EJB) [MaHa99]和CORBA组件模型(CCM) [OMG99a]。

- 扩展接口模式(141)定义了一种设计组件并允许客户端访问其服务的通用机制。所有当代组件标准，如COM、EJB和CCM，都实现了此模式的变体。

### 一般编程

本书中的一些模式或惯用法可以应用于一般编程：

- 作用域锁定(325)是一种用于安全资源获取和释放的通用C++编程技术的专门化。Bjarne Stroustrup在[Str97]中在更一般的上下文中描述了这种技术，它被称为“对象构造即资源获取”。

- 双重检查锁定优化(353)可用于保护只应执行一次的代码，特别是初始化代码。





总而言之，上文讨论的七种不同模式和惯用法——Wrapper Facade、Reactor、Component Configurator、Interceptor、Extension Interface、Scoped Locking 和 Double-Checked Locking Optimization——显然适用于并发和网络范围之外的领域。如果你分析设计良好的软件系统，可能会发现这些或其他 POSA2 模式适用的其他领域。虽然本书主要在开发并发和网络系统的背景下介绍了这些模式，但认识到这些模式可以帮助解决其他领域中反复出现的问题很重要。

## 6.4 模式语言与模式系统

前几节探讨了本书中所介绍模式的模式语言方面。然而，除了为构建分布式对象计算中间件以及并发和网络应用程序定义模式语言的基础之外，我们还可以将本书中的模式组织成一个模式系统 [POSA1]。例如，我们可以用本书中模式所涵盖的问题领域来扩展 [POSA1] 中定义的模式系统：服务访问与配置、事件处理、同步和并发。然后我们可以相应地重新分类这些模式。

这种分类方案为对模式空间进行分类提供了一个有趣的概念练习。每个模式都可以被分类并分配到多维矩阵的一个单元中，矩阵的每个维度表示特定的模式属性。如果必须解决孤立的问题，这种分类法可以实现对潜在有用的基于模式的解决方案的快速访问。下表展示了一种将本书中的模式，以及来自 [GoF95] [POSA1] [PLoPD1] [PLoPD2] [PLoPD3] [PLoPD4] 的选定模式，组织成并发和网络模式系统的方式。

| | 架构模式 | 设计模式 | 惯用法 |
|---|---|---|---|
| 基线架构 | Broker<br>Layers<br>Microkernel | | |
| 通信 | Pipes and Filters | Abstract Session [Pyy99]<br>Command Processor<br>Forwarder-Receiver<br>Observer [GHJ95]<br>Remote Operation [KT98]<br>Selector [Rie96+97] | |
| 初始化 | | Active Object<br>Client Dispatcher-Server<br>Eventor [JHV99]<br>Locator [JKO0]<br>Object Lifetime Manager [LOS99] | |
| 服务访问与配置 | Interceptor | Component Configurator<br>Extension Interfaces<br>Half Object plus Protocol [Mes95]<br>Manager-Agent [KT98]<br>Proxy<br>Wrapper Facade | |
| 事件处理 | Proactor<br>Reactor | Acceptor Facade<br>Asynchronous Completion Token<br>Event Notification [Rie96]<br>Observer [GHJ95]<br>Publisher-Subscriber | |
| 同步 | Object Synchronizer [SPM99] | Balking [Lee99a]<br>Code Locking [McK95]<br>Condition Locking [McK95]<br>Guarded Suspension [Lea99a]<br>Double-Checked Locking Optimization [Lemer]<br>Reader/Writer Lock [Lea99c]<br>Scoped Locking [Lea99a]<br>Strategic Locking [Lemer]<br>Thread-Safe Interface | Scoped Locking |
| 并发 | Half-Sync/Half-Async<br>Leader/Followers | Active Object<br>Master-Slave<br>Monitor Object<br>Producer-Consumer [Grand98]<br>Scheduler [Lea99a]<br>Two-phase Termination [Grand98]<br>Thread-Specific Storage | |

然而，根据特定领域或属性对模式进行分类，在一定程度上无法捕捉特定模式集之间存在的关系和相互依赖性。这些关系和相互依赖性会影响模式在其他模式存在下的适用性，因为并非每个模式都能以有意义的方式与其他每个模式组合。

## 模式的过去、现在与未来

> "预测很难，尤其是关于未来的预测。"
> 约吉·贝拉，棒球名人堂哲学家

科学哲学家詹姆斯·伯克喜欢指出，历史很少按正确顺序或在正确时间发生，但历史学家的工作是让它看起来仿佛如此。编写一系列面向模式的软件架构（POSA）书籍的一个好处是，我们有机会重新审视早期的预测，总结实际发生的情况，并探讨其发生的原因。

本章重新审视了1996年关于“模式将走向何方”的预测，该预测发表于POSA系列第一卷《模式体系》[POSA1]。我们讨论了模式在过去四年中实际采取的方向，分析了模式目前的状况，并在事后诸葛亮的视角下修订了我们对其未来的愿景。

### 7.1 过去四年发生了什么

在《模式体系》[POSA1] 中，我们预测了模式可能如何演变。四年后，我们再次浏览本书中对应章节的相同部分，总结实际发生的情况。我们引用了该期间的大量相关工作，尽管我们的列表并不详尽。更多参考资料可在 http://hillside.net/patterns/ 上找到。

### 模式

1996年，我们预测在未来几年中，许多软件开发领域的大量模式将被（重新）发现和记录。我们期望这些模式能填补模式文献中的许多空白。我们预测的这一部分确实已经实现，尽管文献中仍存在空白，特别是在分布式、容错、事务、实时和嵌入式系统、中间件及应用程序方面。

过去四年中，模式文献的数量显著增长。例如，美国和欧洲的 PLoP 和 EuroPLoP 模式会议已繁荣发展，并扩展到多个新场所，包括美国的 ChiliPLoP 和澳大利亚的 KoalaPLoP。这些会议基于“写作工作坊”格式 [POSA1] [CW99]。在写作工作坊中，作者们互相阅读对方的模式和模式语言，讨论其优缺点，以帮助改进内容和风格。

过去四年中，出现了涵盖广泛主题的模式图书，包括：

- 来自软件开发多个领域的模式编辑合集 [PLoPD3] [PLoPD4] [Ris98] [Ris00a] [Ris00b]。
- 马丁·福勒关于医疗保健和企业财务领域分析模式的开创性著作 [Fow97a]。
- 本书——面向并发和网络对象的模式——侧重于并发和网络中间件框架及应用软件的架构模式和设计模式。





- 软件开发过程模式 [Amb99a] [Amb99b] 和配置管理模式 [BMT99]。

- 针对特定编程语言的模式，例如 Smalltalk [Beck97] 和 Java [Grand98] [Grand99]，或针对特定中间件的模式，例如 CORBA [MM97]。

- 所谓的“反模式” [BMBMM98] [BMT99]，它们为软件开发问题提供常见的“解决方案”，看似合理，但因各种原因无法奏效。

值得注意的是，这些书籍在侧重点和质量上有所不同。然而，评论和评述所有这些出版物超出了本章的范围——我们将此留给您的判断和在线书评，例如 amazon.com 上的书评。尽管如此，过去四年出版物的数量表明，软件研究和开发社区对模式的兴趣日益浓厚。

最广泛应用的许多模式都源自或用于记录框架 [GoF95] [POSA1] [Sch96] [RKSOP00]。这些模式可以被视为框架的抽象描述，帮助开发者重用其软件架构 [JML92]。从另一个角度看，框架可以被视为模式的具体化，使直接的设计和代码重用成为可能 [HJE95] [HS98]。经验表明，成熟的框架表现出高模式密度 [RBGM00]。

## 模式系统与模式语言

随着软件社区对模式意识的增强，越来越多的工作集中在模式语言上 [Cope96] [Gab96] [Cope97]。早在1995年，模式社区的领先作者就开始记录特定软件开发领域的模式集合 [PLoPD1]，特别是电信领域 [DeBr95] [Mes96] [ACGH+96] [HS99b]。这些模式比早先发布的独立模式更加紧密相关。事实上，有些模式如此紧密相关，以至于它们并不孤立存在。这些模式被组织成模式语言，其中每个模式都建立在语言中的其他模式之上，并将它们交织在一起。

许多已发表的模式语言出现在 [Beck97] [PLoPD2] [PLoPD3] [PLoPD4]。正如我们在第6.2节“面向中间件和应用的模式语言”中所展示的，本书中的模式也构成了一种模式语言，或者更准确地说，是一种模式语言的核心，用于开发分布式对象计算中间件、应用程序和服务。因此，我们关于模式语言工作将扩展的预测也已成为现实。然而，同样，文献中仍然存在重大差距，这在很大程度上是由于编写全面模式语言所需的精力所致。

已有工作对模式进行分类并将其组织为类别 [Tichy98]、模式系统 [POSA1] 以及出现在 [Riso0a] 中的全面《模式年鉴》。然而，总体而言，在过去四年中，模式语言比模式系统和模式目录更受欢迎。模式社区发现，模式语言是记录一组紧密相关模式最有前途的方式。第6.4节“模式语言与模式系统”提供了从模式目录和系统逐渐过渡到模式语言的进一步理由和动力。

## 方法与工具

1996年，我们预测关于有效使用模式的方法和工具的工作将扩展，尽管一些经验丰富的开发者持怀疑态度 [POSA1]。软件研究社区一直在稳步研究这一课题，产生了在现有系统中识别模式的方法 [SMB96]，以及许多将模式应用于正向 [BFVY96] [FMW97] [SRZ99] 和逆向工程软件 [Ban98] [PK98] [Mic00] [PC00] [PSJ00] 的工具。

然而，关于自动化模式软件工具的研究尚未对软件工具社区产生显著影响，尽管最近取得了一些进展。例如，用于记录模式的表示法已集成到 UML [BRJ98]。同样，正在出现一些工具，可通过元模型描述的模式自动生成代码 [AONIX99] [MTOOL99]。

## 算法与数据结构

我们预测，将模式应用于算法、数据结构与模式之间关系的分析将引起日益增长的兴趣。我们预期，这一工作之后将是使用专门的模式形式，将算法和数据结构记录为模式。

至今已有几篇论文 [Nuy96] 和教材 [FF97] [Preiss98] 将 [GoF95] 中的模式整合到本科算法与数据结构课程中。然而，总体而言，这项工作的重点在于本科教育，而非直接为模式研究社区的文献体系做出贡献。

## 形式化模式

在过去四年中，已进行了大量研究以形式化模式 [LBG97] [MK97] [LS98] [Mik98] [BGJ99] [EGHY99]。然而，这项工作尚未直接影响模式社区或软件从业者。

缺乏影响的一个原因是，模式是解决一组相关问题的框架，因此可以反复实现，而不必每次都完全相同。相比之下，形式化方法力求尽可能精确地捕捉特定概念。因此，为了捕捉模式中的固有变化，用于指定模式的形式化方法通常庞大而复杂，这使得它们难以理解和使用。不幸的是，这抵消了模式的许多好处，而模式在增强——而非阻碍——软件开发团队成员之间的沟通时最为有效。

## 7.2 模式的现状

与四年前相比，当今的模式社区已取得显著进步。特别是，已记录的具体模式和模式语言的体系比四年前更大、更多样化——并且仍在增长。

然而，社区中的不同群体偏好不同的模式范式，包括：

- 受克里斯托弗·亚历山大关于模式 [Ale79] 和模式语言 [AIS77] [Cope96] [Cope97] 的观点启发的自上而下的理论导向方法。
- 由四人帮 [GoF95] 和 POSA 工作 [POSA1] 开创的更偏向自下而下的工程导向方法。
- “特殊用途”模式作者倡导的方法，例如反模式 [BMEBMM98]。

除了对模式在理论上的含义有更好的理解之外，模式社区现在也更好地理解了模式在实践中的工作方式 [Vlis98a] [Bus00b]。到1996年，模式已被孤立的研究人员和开发者群体机会主义地应用 [GR96] [HJE95] [John92] [Cope95] [McK95] [Sch95] [Maf96] [Sch96] [KCC+96]。在随后的年份中，模式已通过软件行业广泛的主题和领域更系统地应用于生产系统，包括：

- 应用程序框架 [FS97] [BGHS98] [FJS99a] [FJS99b] [FJ99]。
- 实时 CORBA 中间件 [SC99] [PRS00]、高性能 Web 服务器 [Sch97]、网络管理 [KTB98]、并发控制和同步 [SPM99]。
- 输入和输出处理 [Har97] [HS99b] [Tow99]。
- 性能测量 [NLN+99] [GP97] 和优化 [PRS+99]。
- 安全性 [YB99] 和可靠性 [Mat96] [SPM98] [ACGH+96]。
- 评估应用模式的利弊的实证研究 [PUPTP97]。
- Java 编程语言 [AG98] [GJS96]、其标准库 [Sun00a] [FHA99] 和第三方框架 [IBM98]、其虚拟机规范 [LY99] 和实现 [Sun00b] 以及其开发社区 [GG99]。

模式影响力日益增长的进一步证据在于，当今的开发者不仅在设计中隐式地使用模式——这在模式被记载于书籍之前很久就已经这样做了——而且现在还在日常工作中显式地应用模式。模式提供了一种共同词汇，研究人员和开发者现在使用它在设计评审、问题解决、系统特定功能培训以及软件架构文档中简洁地交换想法。

自然，防止过度热衷非常重要，即开发者盲目地在任何可能的地方应用模式。虽然模式可以提高设计的灵活性和（重）用性，但它们也可能带来额外成本。例如，实现某些模式可能需要更多的初始编程或设计工作，或者可能产生更多需要维护的代码。某些模式实现涉及额外的间接层，这在某些平台上可能会导致性能开销。因此，开发者和管理者在使用模式之前必须始终仔细评估模式的利弊，特别是当一个简单的类或函数足以满足需求时！

## 7.3 模式的未来方向

在未来，我们预计对模式的兴趣将大幅增长，因为研究人员和主流软件项目将继续采用面向模式的范式、方法和流程。本节描述了我们对上述各主要主题领域的愿景，并概述了我们在未来研究中预见的关键问题。我们还增加了几个新类别——软件开发流程和教育——以反映 [POSA1] 未涵盖的模式社区中有前景的方向。




## 模式

过去四年中影响最大的模式文献主要关注具体模式和模式语言，这些模式通常源于面向对象应用框架 [Joh97]。展望未来，我们预期模式社区的未来工作将拓展这一传统。例如，下一代面向对象应用和框架将显式地体现模式。模式也将继续用于记录框架的形式和内容 [SFJ96]。其他将从具体模式挖掘中受益的关键主题和领域包括以下内容：

- **分布式对象。** 过去十年中，许多与中间件以及并发和网络对象应用相关的模式已被记录 [SC99] [Lea99a]，包括本书中的那些。一个关键的下一步是记录分布式对象的模式，将早期工作扩展到关注分布式主题，例如远程服务定位 [JK00] 以及分区、命名和目录服务、负载均衡、可靠性和安全性。

例如，越来越多的分布式对象计算系统必须为客户端程序和最终用户提供高度的可靠性。随着 CORBA 容错规范 [OMG99g] 以及实现该规范的 ORB 的采用，开发人员将比过去有更多机会将其经验以容错分布式对象计算模式的形式记录下来 [IM96] [ACGH+96] [NMM00]。

- **实时和嵌入式系统。** 越来越多的计算系统是嵌入式的，包括汽车控制系统和基于汽车的应用、工厂自动化设备的控制软件 [BGHS98]、航空电子任务计算 [HLS97] 以及手持式计算设备。这些系统中的许多都受到严格的计算资源限制，特别是内存占用和时间约束。

开发高质量的实时和嵌入式系统很困难，并且在某种程度上仍然是一门“黑艺术”。因此，该领域发表的模式相对较少 [NW98] [Bus98] [Lan98] [Lea94]。我们预期实时和嵌入式系统的模式体系将在未来增长。推动力将是对象技术的成熟，以及使其成功的开发工具、方法和技术（包括模式），这些将越来越多地应用于这些领域。

- 移动系统。无线网络正在变得无处不在，嵌入式计算设备正在变得更小、更轻、更强大。因此，移动系统很快将支持许多消费者通信和计算需求。移动系统的应用领域包括普适计算、移动代理、个人助理、位置相关的信息提供、远程医疗诊断和远程放射学，以及家庭和办公自动化。此外，从 Web 浏览到网上银行的互联网服务将从移动系统访问。

移动系统面临许多挑战，例如管理低且可变的带宽和电源、适应连接性和服务质量的频繁中断、协议分歧，以及在断开连接的网络节点之间保持缓存一致性。我们预期，经验丰富的移动系统开发人员将以模式形式记录其专业知识，以帮助满足该领域对最佳软件开发实践日益增长的需求。

- 业务事务和电子商务系统。许多业务信息系统，例如会计、工资、库存和账单系统，都基于事务。处理事务的规则复杂，必须灵活以反映新的业务实践和合并。业务系统还必须在线处理越来越大的事务量，如 Leader/Followers 模式 [447] 的示例部分所讨论。

Web 上电子商务的兴起正在将许多企业对企业系统直接暴露给消费者。尽管这些系统很重要，但关于其分析、架构或设计模式的著作相对较少。我们预期，基于 [John96] [Fow97a] [KC97] 的初步工作，事务和电子商务方面的模式体系将增长。

- 基于商用现货（COTS）的分布式系统的服务质量。分布式系统，例如流媒体视频、互联网电话和大规模交互式仿真系统 [BHG00] [FJS99b]，对服务质量（QoS）的要求越来越严格。关键 QoS 要求包括网络带宽和延迟、CPU 速度、内存访问时间和电源电平。为了缩短开发周期和降低成本，此类分布式系统越来越多地采用多层 COTS 硬件、操作系统和中间件组件进行开发。

然而，从历史上看，配置能够同时满足多个 QoS 属性（例如安全性、实时性和容错性）的基于 COTS 的系统一直很困难。随着开发人员和集成商继续掌握提供端到端 QoS 保证的复杂性，他们记录成功模式以帮助其他人配置、监控和控制具有多种相互依赖的 QoS 属性的基于 COTS 的分布式系统至关重要 [ZBS97]。

- 反射中间件。该术语描述了一组旨在管理和控制自主或半自主分布式应用和系统中系统资源的技术。反射中间件技术通过调整核心软件和硬件协议、策略和机制（无论应用程序或最终用户是否知晓）来实现应用程序行为的动态变化 [KRL+00]。与分布式系统 QoS 类似，模式将在记录最佳实践方面发挥关键作用，这些最佳实践有助于确保基于反射中间件的应用程序得到有效应用。

- 优化原则模式。现有的大部分模式文献主要关注性能以外的软件质量因素。虽然在可用性或可扩展性等非功能需求至关重要的领域中这可能是可以接受的，但其他领域——特别是分布式和嵌入式实时系统——更看重效率、可扩展性、可预测性和可靠性，而不是许多其他软件质量。

因此，在这些领域中，我们预期将越来越关注记录优化复杂软件系统规则的优化原则模式 [NLN+99] [PRS+99]。然而，模式社区中关于优化原则模式是否真的是模式，而只是原则，存在一些争论 [Bus00b]。

除了上述模式挖掘活动之外，我们预期将看到更多与特定应用领域相关的具体模式的编辑合集出版。例如，Linda Rising 编辑了 IEEE Communication Magazine 的一个特刊 [IEEE99] 和一本编辑图书合集 [Ris00b]，它们侧重于电信领域的模式和模式语言。

## 模式语言

除了记录独立模式之外，我们预期将看到模式继续编纂为完整的模式语言。我们还预期将看到现有的独立模式 [GoF95] [POSA1] 和复合模式 [Vls98c] 集成到当前或新的模式语言中，如第 6.2 节“面向中间件和应用的模式语言”中所讨论。

相反，随着在实现更大的架构模式（例如 Reactor [179] 和 Proactor [215]）方面积累更多经验，我们预期会出现更小的模式，例如事件分复用器或延续传递事件驱动系统。这些模式可以通过将更大的架构模式“分解”为更小的模式，来帮助改进其具体实现。这种分解过程是定义模式语言的另一种方式，适用于遵循正在分解的架构模式所定义结构的系统类型。

模式语言趋势源于两种力量的汇合：

- 随着更多模式被记录，某些领域中模式的覆盖范围正在逐渐变得更加完整。

- 当一个领域中的模式变得完整时，该领域中的其他模式更有可能建立在现有模式之上或揭示与现有模式的关系 [Ris00a]。

这种协同效应之所以发生，是因为在一个领域中记录新模式时，它们通常涉及与现有模式问题相关的问题或子问题。随着这些关系变得明确，一个领域中的许多模式可以连接起来形成模式语言。

从模式到模式语言的转变是雄心勃勃且非平凡的 [Vls98b]。模式增长的一个关键阻碍是


语言所需的文档工作量。模式语言比编写更容易阅读和应用，因为其作者必须同时：

- 在特定领域的技术主题上是专家，并且
- 花费大量时间以可理解的形式记录他们的专业知识，以识别语言中的所有模式，并将每个单独的模式集成到整体语言中

幸运的是，模式社区正在越来越多地记录单个模式和复合模式 [Vlis98c]，这主要基于对常见框架的抽象 [Rie97]。因此，越来越多的材料可用于编织成模式语言，减少了从头开始编写一切的需要。

新一代作者也正在逐渐从诸如 PLoP 系列会议等场所举办的写作研讨会中涌现。随着时间的推移，我们希望这些作者能帮助填补现有模式语言文献中的关键空白。

## 经验报告、方法和工具

如第 7.2 节“模式的现状”中所述，许多关于在工业软件开发中使用模式的经验报告现已出版。我们预计此类报告的数量仍将增长，特别是在当前尚无此类报告的领域，包括电子医学成像、实时航空航天控制系统和全球互联网电子商务系统。

这种已记录经验的积累将使研究人员和开发人员能够识别有效使用模式的一般性、与领域无关的核心原则。这些原则中的许多在早期项目中仅被隐含地理解和应用。当有足够数量的经验报告可用时，我们预计模式社区将提炼并明确记录这些共同的核心原则，以帮助提高开发人员成功应用模式的潜力。

我们还预计这些核心原则将被编织在一起，形成基于模式的软件开发的“方法”或一套原则 [Bus00a]。这种方法或一套原则将补充和完善现有的软件开发方法，例如统一软件开发过程 [JBR99] 和文档“方法”，例如 UML [BRJ98]。当今的 UML 模型主要表示软件设计的 *什么* 和 *何时*。未来的面向模式的方法和原则也将有助于证明 *为什么* 某些模型适合解决特定领域的关键挑战。

我们相信，最成功的面向模式的方法和原则将“自下而上”地创建，通过从专家模式用户和软件架构师的集体经验中进行概括。这种归纳过程比试图“自上而下”定义面向模式的方法和原则的方法更有成功的机会。同样，当基于经验的基于模式的软件开发方法和原则可用时，我们预计它们将被编码到软件开发工具中。此类工具应该比现在得到更广泛的采用，因为它们将自动化源自经验的良好实践。

## 模式文档

我们预计书籍将继续是传播模式具体信息的主要媒体。然而，我们预计 Web 以及基于 Web 的协议和工具（例如 HTML 和 XML）的使用将增加，以便更轻松地记录模式并将它们连接成模式语言。先前的努力在孤立的上下文中取得了一些成功，例如 Ward Cunningham 的 WikiWikiWeb 中的 Portland Pattern Repository [PPR]。该领域的最佳实践可能会因三种趋势而得到推进：

- Web 访问的日益普及
- 低成本高质量电子书阅读器的出现
- 更有效的电子商务方法来向作者报酬

## 形式化模式和模式语言

对模式概念形式化的研究无疑将继续，并通过形式主义扩展以捕捉更全面的模式语言。然而，此类工作在未来是否会比目前产生更大影响尚不清楚。我们确实预计，将对特定系统或上下文中特定模式实例进行形式化的有用工作，以记录 *特定* 模式实现。

某些形式化技术，例如按契约设计 [Mey97]，可以帮助防止在特定应用程序中不当使用模式实现。因此，专注于形式化模式实例在生产软件开发中可能具有实际用途，以帮助改进系统设计和实现质量。

## 软件开发流程和组织

大量关于模式语言的工作都集中在改进软件开发流程和组织上 [Cope95] [Cock97] [Ris98] [Har96]。一些软件开发团队已应用这些模式来帮助改善其工作场所 [Gab96] 的质量和生产力。这项工作也开始影响学术软件流程研究社区。我们预计在未来几年内，模式与软件开发流程和组织之间将出现更多集成。

模式似乎特别适用于记录“轻量级”软件开发流程，例如开源 [OS99] 和极限编程（XP）[Beck99] [Kile00] 流程。此外，基于重构 [Opd92] [FBOR99] 的流程已成功应用模式来帮助重构现有软件并增强其模块化、可维护性和可重用性。

## 教育

1996 年，我们没有预见到记录所谓“教学模式” [PPP00] [Bir00] 所需的重大努力。教学模式旨在捕捉有效教育人们的原则。此外，模式现在被广泛用于在本科课程中教授软件设计和编程 [Lea99b] [Sch99] [LG00] [TM00] [Wa00]。它们也用于培训和再培训软件专业人员 [Ant96]。

短期内，我们预计许多本科课程将应用和教授模式，以传达良好实践的关键点以及软件架构和设计的可靠原则 [Ken98]。

模式现在在许多专业软件开发组织中已司空见惯。因此，关于如何成功应用模式的经验已经积累丰富。学术机构希望将这些经验编码化，以帮助教育下一代软件开发专业人员掌握模式及其有效的文档和应用。当这些学生毕业并开始其职业生涯时，模式将比今天更加普遍。

## 我们的长期愿景

展望更遥远的未来，我们相信，对模式、模式语言和框架组件的知识最终将进步到软件开发人员将拥有类似于生物学家的方法和工具的地步。经过几个世纪的实验和建模，生物学家已经完全或部分解密了一些生物体的遗传密码。在该知识的指导下，生物学家现在开始了解 DNA 序列中生物体之间共享的基本元素，以及使每个生物体独特的元素。

生物学家正在应用这些信息来开发操纵 DNA 的新技术，以治愈遗传性疾病，例如囊性纤维化疾病。在此背景下，科学家既：

- 发现 DNA 序列的核心属性，并且
- 发明安全且合乎伦理地操纵这些序列的新技术

生物系统和软件系统都是高度复杂的。然而，当分解为基本组件（例如 DNA 序列和基因，或模式和模式语言）时，它们可以更容易地被理解和控制。我们相信，随着核心软件模式和模式语言以可重用组件和框架的形式被理解和改进，更大规模的复杂软件系统可以更可预测地开发。

我们预计，当前对模式和模式语言的研究和开发最终将产生关于核心软件属性的突破性发现。反过来，这些“软件 DNA”发现将推动新流程、方法、工具、组件，


框架、架构和语言。这些产出物将使我们能够比当前最先进的技术更有效地驾驭大规模软件的复杂性。

## 7.4 关于预测未来的临别感言

正如棒球名人堂的驻堂哲学家约吉·贝拉所言：“预测很难，尤其是关于未来的预测。”

我们在1996年做出的并非所有预测都成真了，尤其是我们预测面向模式的软件工具将被广泛使用这一项。

本章中我们对未来的修订预测包含了一份健康的不确定性。

特别是，我们当前的预测基于以下几点：

- 我们对模式社区的了解
- 其正在进行和计划中的兴趣与研究活动——就我们所知的范围内以及
- 我们正在指导或认为富有成果的未来研究方向

我们预计许多预测将会成真。然而，模式和模式语言的未来可能会朝着我们今天尚未想象的方向发展，例如基于模式的模型检查。

请将本章中的预测视为关于模式及其未来的持续对话中众多可能愿景之一，而非绝无谬误的神谕者的预言。

几年后，当POSA系列的下一本书出版时，我们将重新审视这些预测，就像我们重新审视《模式系统》[POSA1]中的1996年预测一样。到那时，我们将知道实际发生了什么，并希望能有事后诸葛亮的优势来解释原因！

## Credits

感谢对本节提出意见的外部评审人员，包括乔·伯金、鲍勃·汉纳、尼尔·哈里森、道格·莱、奥萨马·奥斯曼、卡洛斯·奥瑞恩、迪尔克·里勒、琳达·赖辛、约翰·弗利西德斯和罗杰·惠特尼。

# 8 结语

> 写作是一场冒险。
> 起初，它是一件玩具和一种消遣。
> 然后它成为情妇，接着成为主人，
> 然后它成为暴君。最后阶段是，就在你
> 即将对自己的奴役习以为常时，
> 你杀死怪物并将其扔给公众。
> 温斯顿·丘吉尔

本章呼吁您，读者，从我们手中接过接力棒，在创建更全面的面向并发和网络的面向对象应用程序及中间件模式语言的接力赛中跑下一程。

在本书中，我们记录了在开发和部署这类软件系统数十年中获得的见解和模式。所得的书远不止是我们自身经验的目录——它阐述了过去二十年中我们合作过的数百名研究人员和开发者的集体经验。此外，我们提出的模式已在许多我们未直接参与的系统中成功应用，本书贯穿始终的大量已知用途列表便证明了这一点。

即便如此，正如我们在第6.2节《面向中间件和应用程序的模式语言》中所讨论的，本书中的模式仅捕捉了模式语言的基础，该语言最终将涵盖并发和网络的所有方面。

与所有模式文献一样，此处提出的模式始终是“在进行中的工作”。

我们在撰写本书时，只能记录我们共同拥有的知识，且始终受限于“线性”文学形式、最大页数、出版截止日期以及职业和家庭承诺等限制。

毫无疑问，某些模式中我们未涉及的主题，或我们未能包含的实施活动、后果或已知用途，必然存在。

我们认为本书的当前版本是我们在探索和绘制软件开发迷人领域并捕捉“软件 DNA”精髓的终身旅程中的一个渐进步骤。

在未来十年中，我们将继续改进、完善和补充POSA2中包含的模式和模式语言，以形成POSA系列中相关的图书集合。

临别之际，我们恳请您加入这项活动，以便我们共同塑造和打磨此处记录的模式。

唯有有您的贡献，我们才能确保这些模式描述将现实世界中的最佳实践和经验编纂成标准。

反过来，这将帮助我们所有人更广泛、更深入地理解并发和网络软件中固有复杂性和偶然复杂性的解决方案。

# 术语表

本术语表定义了本书中频繁使用的许多术语。所有术语都与并发和网络软件的各个方面相关。当定义由术语表中的其他术语组成时，我们将这些术语斜体化。

我们省略了仅在某一上下文中使用的术语，例如扩展接口和异步完成令牌模式中的网络管理术语。在需要定义此类术语时，我们会在上下文中呈现它们，而不是将其包含在此处。为了完整起见，我们还包含了一些常见术语，如‘模式’、‘软件架构’和‘惯用法’，这些术语在[POSA1]的各个部分中已被深入解释。

- **抽象类** 一个不实现其接口中定义的所有方法的类。抽象类为其子类定义了共同的抽象。

- **抽象组件** 一个为其他组件指定接口的组件。抽象组件可以是显式的，例如抽象类，也可以是隐式的，例如 C++ 模板函数的类参数。抽象组件构成了利用多态性和实现灵活系统的基础。此术语的用法与抽象类相同，以避免将模式限制为面向对象语言。

- **抽象方法** 类的一个操作的声明，必须由子类定义。

- **主动连接建立** 对等应用程序发起与远程对等体连接时所扮演的连接角色。（与被动连接建立相比）。

- **活动对象** 一个在与调用其方法的客户端不同的线程中执行其方法的对象。（与被动对象相比）。

- **API** 应用程序编程*接口*。软件*平台*（如操作系统）的外部接口，用于在其之上构建的*系统*或*应用程序*。

- **应用程序** 满足客户或用户需求的程序或程序集合。

- **应用程序框架** 一组协作的*组件*，用于为一组相关的*应用程序*提供可复用的软件架构。在面向对象环境中，应用程序框架由*抽象*和*具体*类组成。此类框架的实例化包括从现有类进行组合和子类化。

- **架构模式** 架构*模式*为软件*系统*表达了一种基本的结构组织模式。它提供一组预定义的*子系统*，指定其职责，并包括组织它们之间关系的规则和准则。

- **关联数组** 通过任意键值（如字符串）而非整数进行索引的数组。哈希表是实现关联数组的常见方式。

- **异步 I/O** 一种发送或接收数据的机制，其中启动 I/O 操作，但调用方不会阻塞等待操作完成。

- **巴科斯-瑙尔范式 (BNF)** 描述语言语法的标准技术。

- **带宽** 通信媒体（如*网络*或*总线*）的容量。

- **总线** 一种高速通信通道，用于连接计算*设备*，如*CPU*、磁盘和*网络接口*。

- **忙等** *线程*使用的一种技术，通过执行紧密循环并轮询每次迭代中锁是否可用来等待*锁*，这与通过休眠并允许其他线程运行来等待锁释放形成对比。

- **缓存亲和性** 一种*线程调度*优化，优先将*线程*调度到其最近运行过的*CPU*上，以最大化其状态存在于CPU的*指令和数据缓存*中的概率。



- **类** 面向对象语言中的基本构建块。类指定一个接口，并封装其内部数据结构以及其实例或对象的功能。类可以通过继承扩展一个或多个其他类。

- **客户端** 在我们的描述中，客户端表示调用或使用其他组件提供的功能的角色、组件或子系统。

- **闭包** 参见方法闭包。

- **协作者** 与另一个组件协作的组件。CRC 卡的一个元素。

- **同位置** 将对象与访问它的客户端放置在同一进程或主机中相关的活动。同位置常用于改善引用局部性。（与 分布 对比）

- **完成事件** 包含与客户端发起的请求事件相关的响应信息的事件。

- **组件** 软件系统中实现特定服务或一组服务的封装部分。组件具有一个或多个提供其服务访问权限的接口。组件作为系统结构的构建块。在编程语言级别，组件可以表示为模块、类、对象或一组相关函数。未实现其接口所有元素的组件称为抽象组件。

- **具体类** 可从中实例化对象的类。与抽象类相反，具体类中实现了所有方法。该术语用于区分具体子类及其抽象超类。

- **具体组件** 实现其接口中定义的所有元素的组件。用于将组件与定义其接口的抽象组件区分开来，这与将具体类与抽象类区分开来的方式相同。

- **并发** 对象、组件或系统执行 '逻辑上同时' 操作的能力。（与 并行 对比）

- **条件变量** 条件变量 [IEEE96] 是协作线程用于暂时挂起自身的同步机制，直到涉及线程间共享数据的条件表达式达到所需状态。条件变量总是与互斥量一起使用，线程在评估条件表达式之前必须获取互斥量。如果条件表达式为假，线程会在条件变量上原子地挂起自身并释放互斥量，以便其他线程可以更改共享数据。当协作线程更改此数据时，它可以通知条件变量，条件变量会原子地恢复先前在条件变量上挂起的线程，并再次获取其互斥量。

- **连接** 对等方用于在网络应用程序端点之间交换数据的完整关联。

- **容器** 存储元素集合的数据结构的通用名称。容器的示例包括列表、集合和关联数组。此外，EJB [MaHa99] 和 ActiveX 控件等组件模型定义了容器，这些容器提供运行时环境，使组件免受其底层基础架构（如操作系统）细节的影响。

- **延续** 延续是一种语言特性，允许程序的运行时系统将方法闭包的控制权从程序的一部分转移到另一部分 [DBRD91]。

- **CORBA** 公共对象请求代理体系结构（CORBA），由对象管理组（OMG）定义的分布式对象计算中间件标准。

- **CPU** 中央处理器。执行二进制程序指令的硬件组件。

- **CRC 卡** 类-职责-协作者卡。一种用于描述软件架构中类的职责和协作者的设计工具和表示法。在本书中，我们还使用 CRC 卡来描述不是类的组件。

- **临界区** 对象或子系统中不应并发执行的代码可以通过临界区进行同步。临界区是一组指令，遵循以下不变量：当一个线程或进程在临界区中执行时，没有其他线程或进程可以在临界区中执行 [Tan95]。（与 读侧和写侧临界区 对比）

- **死锁** 死锁是一种并发危害，当多个线程尝试获取多个锁并无限期地阻塞在循环等待状态中时发生。

- **守护进程** 在后台持续运行并为客户端执行各种服务的服务器进程。

- **数据模式套接字** 参见套接字。

- **反封送** 将封送消息从与主机无关的格式转换为与主机特定的格式。

- **分解复用** 将输入端口的传入事件路由到其预期接收者的机制。输入端口与接收者之间存在 1:N 关系。分解复用通常应用于传入事件和数据流。逆操作称为复用。

- **设计** 软件开发人员执行的产生系统软件架构的活动。术语 '设计' 也常用作这些活动结果的名称。

- **设计模式** 设计模式为改进软件系统的组件或它们之间的关系提供了一种方案。它描述了一种在特定上下文中解决一般设计问题的通信组件的常见重复结构 [GoF95]。

- **设备** 在计算和/或通信系统中提供服务的硬件组件。

- **设备驱动程序** 操作系统内核中的软件组件，负责控制连接到计算机的硬件设备或软件设备，例如 RAM 磁盘。

- **分布** 将对象放置在与访问它的客户端不同的进程或主机中相关的活动。分布通常用于提高容错能力或访问远程资源。（与 同位置 对比）

- **域** 表示与特定问题区域相关的概念、知识和其他项目。常用于“应用域”以表示应用程序所解决的问题区域。在 Internet 上，域是一个逻辑寻址实体，例如 uci.edu 或 siemens.de。

- **动态绑定** 一种将操作名称（消息）与相应代码（方法）的关联推迟到运行时的机制。用于在面向对象语言中实现多态性。

- **动态链接库 (DLL)** 可由多个进程共享并动态链接到进程地址空间中或从中链接出的库，以提高运行时的应用程序灵活性和可扩展性。

- **端点** 连接的终止点。

- **异常安全** 如果在组件中引发的异常或从组件调用的组件传播的异常不会导致资源泄漏或不稳定状态，则该组件是异常安全的。

- **事件** 传达重要活动发生情况及其相关数据的消息。

- **工厂** 创建并组装实例化和初始化对象或组件实例所需资源的方法或函数。

- **流量控制** 一种通信协议机制，防止快速发送方压垮慢速接收方的缓冲区和计算资源。

- **框架** 参见应用程序框架。

- **完整关联** Internet 协议域中用于标识 TCP 连接的五元组。它由协议类型、本地地址和端口号以及远程地址和端口号组成。

- **函数** 一个封闭子例程，传入零个或多个参数，并可能向其调用者返回值。函数通常是 '独立' 的，与关联于类的方法相对。

- **功能属性** 系统功能的特定方面，通常与指定的功能需求相关。功能属性可以通过特定函数直接向应用程序用户显示，也可以表示其实现的方面，例如用于计算该函数的算法。

- **未来** 未来 [Hal85] [LS88] 允许客户端在被调用方法执行完毕后获得其结果。未来为被调用方法存储其结果预留空间。当一个


客户端若要获取此结果，可以与 future 会合，无论是阻塞还是轮询，直到结果被计算并存储在 future 中。

## 网关
网关解耦了 *网络* 中的协作组件，并允许它们在没有直接依赖关系的情况下进行交互。

## 图形用户界面
图形用户界面。

## 句柄
句柄标识由 *操作系统内核* 管理的资源。这些资源通常包括（但不限于）网络连接、打开的文件、定时器和同步对象。

## 硬编码
编写不灵活的程序，例如使用字面量数字或字符串而不是变量。此类字面量也称为“魔法数字”，因为数字本身无法提供关于其来源或目的的任何线索。

## 主机
连接到 *网络* 的可寻址计算机。

## HTTP
超文本传输协议，这是一种简单的 *分层协议*，构建在 *TCP* 之上，客户端使用它通过 *GET* 请求从 Web 服务器下载内容。

## 幂等初始化
如果对象可以多次重新初始化而没有有害的副作用，则 *对象* 初始化是幂等的。

## 惯用法
惯用法是特定于编程语言的低级 *模式*。惯用法描述了如何使用给定语言的特性来实现 *组件* 的特定方面或它们之间的关系。

## 指示事件
包含从 *客户端* 发送到 *服务提供者* 的请求信息的 *事件*。

## 继承
面向对象语言的一种特性，允许从现有 *类* 派生新 *类*。继承定义了实现复用、子类型关系或两者兼有。取决于编程语言，单继承或多继承都是可能的。

## 内联
编译时的代码展开，它插入 *函数* 或 *方法* 体的代码，而不是用于调用函数/方法的代码。
内联长函数/方法体可能导致代码“膨胀”，对存储消耗和分页效果产生负面影响。

## 实例
源自特定类的对象。在面向对象环境中，常用作对象的同义词。此术语也可用于其他上下文（参见 实例化）。

## 实例化
从模板创建新实例的机制。该术语用于多个上下文。对象从类实例化。C++ 模板被实例化以创建新类或函数。应用程序框架被实例化以创建应用程序。短语“实例化模式”有时用于指采用所述模式并填充必要细节以在特定应用程序的上下文中实现它。

## 指令和数据缓存
与 CPU 相置的特殊高速内存，可提高整体系统性能。

## 接口
类、组件或子系统中公开可访问的部分。

## 互联网
基于互联网协议 (IP) 的全球“网络的网络”。广泛被认为是自火和 MTV 以来最重要的人类发明。

## 互联网协议 (IP)
一种网络层协议，用于执行数据包的分段、重组和路由。

## 内联网
公司或其他组织内部的计算机网络。此类网络可以防止外部访问，并提供一个平台，用于公司范围内的信息交换、协作工作和工作流，使用互联网技术进行通信。

## 自省
系统自身对其结构、行为或状态的选定方面进行的检查。

## 进程间通信 (IPC)
驻留在独立地址空间中的进程之间的通信。IPC 机制的示例包括共享内存、UNIX 管道、消息队列和套接字通信。

## 不变量
对象、组件或模块状态的属性，在特定时间或空间点始终成立。例如：'不变量 a < b 在控制传递至方法 foo() 的第 50 行时始终成立'。

## 抖动
一系列操作延迟的标准偏差。

## 晚期绑定
动态绑定的同义词。

## 延迟
操作经历的延迟。

## 层
定义层次结构中特定服务集的抽象级别。第 n 层是第 n-1 层服务的消费者，也是第 n+1 层服务的提供者。

## 负载均衡
一种用于在网络中的各种进程和主机之间分配客户端工作负载的技术。

## 锁
用于实现某种临界区的机制。可以将可串行获取和释放的锁（例如静态互斥量）添加到类中。如果多个线程同时尝试获取锁，则只有一个线程会成功，其他线程将阻塞，直到锁可用 [Tan92]。其他锁定机制（例如信号量或读写器/写入器锁）定义不同的同步语义。

## 环回设备
一种软件设备，对应用程序来说看起来像网络接口，但它只是将传递给它的消息重定向回同一主机上的另一个进程或线程。

## 封送
将未封送的消息从特定于主机的格式转换为与主机无关的格式。

## 消息
消息用于在对象、线程或进程之间进行通信。在面向对象系统中，术语“消息”用于描述对象的操作或方法的选择和激活。这种消息是同步的，这意味着发送方会等待，直到接收方完成激活的操作。线程和进程通常进行异步通信，即发送方继续执行而不等待接收方回复。远程过程调用 (RPC) 是一种通过网络进行同步 IPC 的手段。虽然 IPC 通信协议中的消息由协议定义的结构组成，并且通常对高层不可见，但消息队列系统（例如 IBM MQSeries 或 Microsoft MSMQ 消息）定义了用户定义的主体，高层可以在其中隐式传输用户数据。

## 消息传递
一种在线程或进程之间交换消息的 IPC 机制。（与共享内存相比。）

## 方法
对象执行的函数。方法在类中指定。该术语也用于“软件开发方法”，后者由一组规则、准则和符号组成，供工程师在软件开发过程中使用。

## 方法闭包
包含方法上下文的对象，其中可以包括方法的参数、对将处理该方法的仆人或完成处理程序的绑定，以及可能用于方法结果的 future。

## 混入
一个“小”类，它定义了通过多重继承添加到类中的额外接口或功能。混入也表示通过从类继承来添加此类功能的机制。

## 中间件
一组提供可复用的通用服务和网络编程机制的层和组件。中间件位于操作系统及其协议栈之上，但低于任何特定应用程序的结构和功能。

## 模块
软件系统的语法或概念实体，常与组件或子系统同义使用。有时“模块”也表示编译单元或文件。我们使用该术语的前一种含义。其他作者将该术语等同于“包”，用于指代具有自己命名空间的代码体。

## 监视器
监视器将函数及其内部变量封装为线程安全的模块。为了防止竞态条件，监视器包含一个锁，该锁一次只允许一个线程在监视器内处于活动状态。想要暂时离开监视器的线程可以在条件变量上阻塞。

## 摩尔定律
一个惊人准确的启发式法则，它指出微芯片技术变化的步伐是这样的：微芯片可容纳的数据存储量每年翻一番，或者至少每十八个月翻一番。在 1965 年准备讲座时，戈登·摩尔注意到，直到那时，微芯片容量似乎每年都在翻倍。随着过去几年变化步伐有所放缓，定义已变更——经戈登·摩尔批准——以反映翻倍仅每十八个月发生一次的事实。





### 多重继承
一个类可以拥有多个超类的继承方式。

### 多播
一种允许客户端向多个服务器传输消息的通信协议。广播是多播的一种特殊形式，其中消息被传输到特定域中的所有服务器。

### 互斥量
互斥量是一种'互斥'锁定机制，确保同一时间只有一个线程在临界区中并发活动，以防止竞态条件。

### 网络
一种使主机和其他设备能够交换消息的通信介质。

### 网络接口
连接网络与主机的硬件设备。

### 非功能属性
系统功能描述未涵盖的系统特性。非功能属性通常涉及与系统的可靠性、兼容性、效率、成本、易用性、维护性或增强性相关的方面。

### 对象
面向对象系统中的可识别实体。对象通过执行方法（操作）来响应消息。对象可能包含数据值和对其他对象的引用，它们共同定义对象的状态。因此，对象具有状态、行为和标识。

### 对象请求代理
一种中间件层，允许客户端在分布式对象上调用方法，而无需关心对象位置、编程语言、操作系统平台、通信协议或硬件。

### 线上协议
'线上协议'定义了更高级别的通信中间件，如 DCE、CORBA 或 Java RMI，或其他通信协议，如 HTTP，如何将消息或对象转换为可以'跨线'（通过网络）传输的缓冲区。'线'一词涵盖多种传输介质，例如微波、光纤和无线电波形。

### 单向方法调用
向服务器对象传递参数但不从服务器接收任何结果的方法调用。（与双向方法调用相比）。

### 操作系统
一组代表应用程序和最终用户管理硬件和软件资源的服务和 API。

### 操作系统内核
一组核心操作系统服务，例如进程和线程管理、虚拟内存以及进程间通信（IPC）。

### 带外
发生在正常'带内'处理序列之外的协议或机制。

### 数据包
用于在 TCP/IP 协议中传输头部和数据信息的消息。

### 并行性
对象、组件或系统执行'物理上同时'操作的能力。（与并发性相比）。

### 参数
传递给函数、方法或参数化类型的数据类型或对象的实例。

### 参数化类型
允许类由各种其他类型参数化的编程语言特性。（与模板相比）。

### 被动模式套接字
参见 Socket。

### 被动连接建立
对等应用程序接受来自远程对等体的连接时所扮演的连接角色。（与主动连接建立相比）。

### 被动对象
借用其调用者的线程来执行其方法的对象。（与主动对象相比）。

### 模式
模式描述了在特定设计上下文中出现的特定重复设计问题，并为该问题提供了一种经过充分验证的解决方案。解决方案通过描述其组成参与者、其职责和关系以及它们协作的方式来指定。

### 模式语言
一组相互关联的模式，定义了系统地解决软件开发问题的过程。

### 点对点
在分布式系统中，对等体是相互通信的进程。与客户端-服务器架构中的组件不同，对等体可以充当客户端、服务器或两者兼具，并可以动态更改这些角色。

### 平台
系统用于其实现的硬件和/或软件的组合。软件平台包括操作系统、库和框架。平台实现了一个虚拟机，应用程序在其之上运行。

### 多态性
一个名称可以表示不同事物的概念。例如，函数名称可能随时间绑定到多个不同的操作，或者变量可能绑定到不同类型的对象。这一概念使得基于抽象实现灵活系统成为可能。在面向对象语言中，多态性通过操作的动态绑定机制来实现。这意味着固定的代码部分可能会根据其协作对象表现出不同的行为。

### 端口
通信端点。

### 端口号
TCP 协议中用于标识通信端点的 16 位数字。

### 优先级反转
当低优先级线程或请求阻塞高优先级线程或请求的执行时发生的调度危害。

### 进程
进程提供某些资源，例如虚拟内存，以及保护功能，例如用户/组标识符和硬件保护的地址空间，这些资源可供进程中的一个或多个线程使用。然而，与线程相比，进程维护更多状态信息，需要更多开销来生成、同步和调度，并且通常通过消息传递或共享内存与其他进程通信。

### 协议
一组规则，描述通信对等体之间如何交换消息，以及这些消息的语法和语义。

### 协议栈
一组按层次分层的协议。

### 服务质量
一组旨在控制和增强通信属性（例如带宽、延迟和抖动）的策略和机制。

### 竞态条件
竞态条件是一种并发危害，当多个线程同时在未正确串行化的临界区中执行时可能发生。

### 读端临界区
一组遵循以下不变量的指令序列：当一个或多个线程或进程在读端临界区中执行时，没有线程或进程可以在相应的写端临界区中执行。（与写端临界区相比）。

### 读写锁
一种允许多个线程并发访问资源，但同一时间只允许一个线程修改资源，并进一步防止并发访问和修改的锁。

### 具体化
创建抽象的具体实例的行为。例如，具体的反应器实现是 Reactor 模式（179）的具体化，而对象具体化了一个类。

### 请求事件
客户端发送给服务提供者的事件，要求其代表客户端执行某些处理。

### 响应事件
服务提供者发送的事件，包含对客户端请求事件的回复。

### 递归互斥量
可由拥有互斥量的线程重新获取而不会导致该线程自锁死的锁。

### 重构
一种增量活动，从现有软件中抽象出通用行为，以增强组件和框架的结构和可重用性。

### 关系
组件之间的关联。关系可以是静态的或动态的。静态关系直接显示在源代码中。它们涉及架构中组件的位置。动态关系涉及组件之间的交互。它们可能不容易从源代码或图中看到。

### 职责
对象或组件在特定上下文中的功能。职责通常由一组语义相关的操作来指定。职责部分是 CRC 卡的一个元素。

### 角色
组件在相关组件上下文中的职责。例如，面向对象类定义了其所有实例都支持的单一角色。另一个示例是接口



定义所有实现都支持的角色。如果组件支持给定角色，则必须提供定义该角色的接口的实现。组件通过实现不同的接口来暴露不同的角色。不同的组件可以通过实现相同的接口来暴露相同的角色，这允许客户端针对该特定角色以多态方式对待它们。已实现的组件可以承担不同的角色，即使在单个模式中也是如此。

### **Scheduler**
确定*线程*或*请求事件*执行顺序的机制。

### **Semaphore**
一种*锁定机制*，用于维护一个计数。只要计数大于零，*线程*就可以在不阻塞的情况下获取信号量。但是，一旦计数变为零，线程就会在信号量上阻塞，直到另一个线程释放信号量导致其计数大于零为止，释放操作会递增计数。

### **SEP**
他人问题、软件工程过程或带模式的软件工程，随你喜好。

### **Serialization**
一种机制，用于确保同一时间只有一个*线程*在*临界区*内执行，以防止*竞态条件*。

### **Servant**
由*客户端*请求触发的*组件*。当客户端请求到达时，仆人对象会尝试完成该请求，要么由其自身完成，要么将子任务委派给其他*组件*。

### **Server**
服务器是指向*客户端*提供*服务*（如*中间件*功能、数据库访问或网页访问）的应用程序。在分布式对象计算*中间件*中，这些服务通常由代表分布式*对象*的*仆人对象*实现。

### **Service**
服务提供者或*服务器*向其*客户端*提供的一组功能。

### **Shared Memory**
操作系统机制，允许计算机上的多个*进程*共享一个公共内存段。（与*消息传递*相比。）

### **Single Inheritance**
一种*继承*，其中*类*最多只能有一个直接*超类*。

### **Socket**
与网络编程相关的一组术语。套接字是通信端点，用于标识特定的网络地址和端口号。Socket API 是大多数操作系统支持的一组函数调用，网络应用程序使用它来建立连接并通过套接字端点进行通信。数据模式套接字可用于在连接的对等方之间交换数据。被动模式套接字是一个工厂，返回指向已连接数据模式套接字的句柄。

### **Software Architecture**
软件架构是对软件系统的子系统和组件及其之间关系的描述。子系统和组件通常通过不同的视图来指定，以展示软件系统的相关功能和非功能属性。系统的软件架构是软件设计活动产生的产物。

### **Starvation**
一种调度危险，当一个或多个线程不断被高优先级线程抢占而从未执行时发生。

### **Subclass**
从超类继承的类。

### **Subsystem**
一组协作的组件，用于执行给定的服务或服务。子系统被视为软件架构中的一个独立实体。它通过与其他子系统和组件交互来执行其指定的服务。

### **Superclass**
另一个类继承自的类。

### **Synchronization**
一种协调线程执行顺序的*锁定机制*。

### **Synchronous I/O**
一种发送或接收数据的机制，其中启动 I/O 操作，调用方阻塞等待操作完成。

### **System**
执行一项或多项服务的软件和/或硬件的集合。系统可以是平台、应用程序或两者兼具。

### **System Family**
一组解决类似服务的相关系统。系统族中的系统共享大部分软件架构和实现，通常是因为每个系统都源自同一个框架。当单个系统随时间演进时，其交付的版本也构成一个系统族。

### **Template**
C++ 编程语言特性，使类和函数可以由各种类型、常量或函数指针参数化。模板通常称为泛型或参数化类型。

### **Thread**
在可与其他线程共享的地址空间内执行的独立指令序列。每个线程都有自己的运行时堆栈和寄存器，这使它能够执行同步 I/O 而不阻塞并发执行的其他线程。与进程相比，线程维护的状态信息最少，生成、同步和调度所需的开销相对较小，并且通常通过全局内存中的对象（而不是共享内存）与其他线程通信。

### **Thread-per-Connection**
一种并发模型，为每个网络连接关联一个单独的线程。该模型在连接期间为每个连接到服务器的客户端使用单独的线程进行处理。它适用于必须支持与多个客户端进行长时间会话的服务器。它不适用于客户端，例如 HTTP 1.0 Web 浏览器，这些客户端将单个请求与每个连接关联，这实际上是每请求一个线程模型。

### **Thread-per-Request**
一种并发模型，为每个请求生成一个新线程。该模型适用于必须处理来自多个客户端的长时间请求事件（例如数据库查询）的服务器。由于为每个请求创建新线程的开销，它对于短时间请求的用处较小。如果许多客户端同时发送请求，它还可能消耗大量操作系统资源。

### **Thread Pool**
一种并发模型，分配一组可以同时执行请求事件的线程。该模型是每请求一个线程的变体，通过预先生成一组线程来分摊线程创建成本。它适用于希望限制其消耗的操作系统资源数量的服务器。客户端请求可以并发执行，直到同时请求的数量超过池中的线程数量。此时，必须将其他请求排队，直到有线程可用为止。

### **Transmission Control Protocol (TCP)**
一种面向连接的传输协议，可在本地进程和远程进程之间可靠地按顺序且不重复地交换字节流数据。

### **Transport Endpoint**
在传输层连接对等应用程序的端点。

### **Transport Layer**
协议栈中负责端到端数据传输和连接管理的层。

### **Transport Layer Interface (TLI)**
TLI 是 System V UNIX 提供的一组函数调用，网络应用程序使用它来建立连接并通过已连接的传输端点进行通信。

### **Two-way Method Invocation**
向服务器对象传递参数并从服务器接收结果的方法调用。（与单向方法调用相比。）

### **Unicode**
一种使用 16 位编码进行字符表示的标准。Unicode 包含大多数书写语言的字符，以及标点符号、数学符号和其他符号的表示。

### **Upcall**
从软件架构的较低层调用到较高层的回调 [Cla85]。

### **User Datagram Protocol (UDP)**
一种不可靠、无连接的传输协议，在本地进程和远程进程之间交换数据报消息。

### **View**
视图展示软件架构的一个部分方面，强调软件系统的特定属性。

### **Virtual Machine**
一种抽象层，为更高级别的应用程序或其他虚拟机提供一组服务。

### **Virtual Memory**
操作系统机制，允许开发人员编程其地址空间大于计算机物理内存大小的应用程序。

### **Write-side Critical Section**
一组指令序列，遵循以下不变量：同一时间最多只有一个线程或进程可以在写端临界区中执行，并且当线程或进程在此写端临界区中执行时，没有线程或进程可以在相应的读端临界区中执行。（与读端临界区相比。）





## 符号

### 类-职责-协作者卡片

类-职责-协作者（CRC）卡片 [BeCu89] 以非正式方式帮助识别和指定应用程序的对象或组件，尤其在软件开发的早期阶段。

| 类名 | 协作者 |
| :--- | :--- |
| 职责 | • 合作伙伴<br>• 组件 |
| • 操作可能跨越多行。 | |

CRC卡片描述一个组件、对象或一类对象。卡片包含三个字段，分别描述组件名称、其职责以及其他协作组件的名称。'class'一词的使用源于历史 [Ree92]——我们也将CRC卡片用于其他类型的组件甚至单个对象。

### UML类图

统一建模语言（UML）[BRJ98] 是一种广泛使用的面向对象分析与设计方法。UML中一种重要的图表是类图。类图描述系统中的对象类型以及它们之间存在的各种静态关系。

作为对标准UML表示法的扩展，我们引入一个符号来指示类的实例在独立线程中运行。

![](img/684ff3675353cc8b1d0fe86cb788627a_596_0.png)

![](img/684ff3675353cc8b1d0fe86cb788627a_596_1.png)

- **类。** 矩形框，表示类的名称，以及可选的属性和操作。抽象类名称及其对应的抽象方法均以*斜体*标注。

![](img/684ff3675353cc8b1d0fe86cb788627a_596_2.png)

- **操作。** 操作名称写在类框中。它们表示类的方法。抽象操作，即仅提供多态性接口的操作，以*斜体*表示。

![](img/684ff3675353cc8b1d0fe86cb788627a_596_3.png)

- **属性。** 属性名称写在类框中。它们表示类的实例变量。

![](img/684ff3675353cc8b1d0fe86cb788627a_596_4.png)

- **关联。** 连接类的一条线。关联可以是可选的或多重的。关联末端的数字表示其基数。类关联用于显示任何类型的类关系，除了聚合、组合和继承。

![](img/684ff3675353cc8b1d0fe86cb788627a_596_5.png)

- **聚合。** 关联线末端的空心菱形表示关联另一端的类被该类使用。

![](img/684ff3675353cc8b1d0fe86cb788627a_596_6.png)

- **组合。** 关联线末端的实心菱形表示关联另一端的类是该类的一部分，并且具有相同的生命周期。

![](img/684ff3675353cc8b1d0fe86cb788627a_596_7.png)

- **可导航性。** 可导航性表示有向关联。

- **依赖。** 依赖表示一个类出于某种目的使用另一个类的接口。

- **实现。** 实现表示规范与其实现之间的关系。

- **继承。** 继承由关联线顶部的三角形表示。三角形的顶点指向超类。

- **模板。** 参数化类通过在类框上附加虚线矩形框来声明，该框包含类的模板参数。

- **线程。** 附加到类上的波浪线表示该类的实例在独立线程中运行。线程符号是UML类图表示法的扩展，后者缺乏表示多线程的有效方式。

### UML序列图

UML序列图描述对象组如何在某些行为中协作 [BRJ98]。该表示法基于[POSA1]中定义的对象消息排序图（OMSC）表示法。

然而，除了标准UML表示法外，我们还使用在原始OMSC定义中指定的用于说明参数传递的表示法。这使我们能够指示对象的责任何时从一个对象传递到另一个对象，或者对象何时获得对另一个对象的引用。作为对标准UML的第二个扩展，我们引入一个特殊符号，允许我们标记由控制线程而非特定UML活动对象发起的活动。

![](img/684ff3675353cc8b1d0fe86cb788627a_598_0.png)

![](img/684ff3675353cc8b1d0fe86cb788627a_598_1.png)

- **对象。** 序列图中的对象或组件绘制为矩形框。框上标注模式中组件的带下划线名称。在序列图中发送或接收消息的对象在框底附有一条垂直线。活动对象由较粗的矩形框线表示。

- **时间。** 时间从上到下流逝。时间轴不按比例绘制。

```
message sync ->
message async ->
< -- return --
```

- **消息。** 对象之间的消息由箭头表示。这些箭头在箭头处标注方法名称（如果适用）。同步消息由实心箭头表示，异步消息由实心半箭头表示。返回由虚线箭头和开放箭头表示。

- **对象活动。** 为了表示执行特定功能、过程或方法的对象的活动，在附加到对象的垂直线上放置矩形框。对象也可以向自身发送消息以激活其他方法。这种情况由稍微向右偏移的嵌套框表示。

![](img/684ff3675353cc8b1d0fe86cb788627a_599_0.png)

- **参数。** 只有在理解序列图所必需时，才会明确标注参数。消息的参数显示为箭头上方的框，返回参数显示在返回箭头下方。如果沿箭头传递参数对象的责任，则对象名称以**粗体**显示。如果仅将对象的引用作为参数传递，则其名称以*斜体*显示。此表示法是UML序列图的扩展。

![](img/684ff3675353cc8b1d0fe86cb788627a_599_1.png)

- **对象生命周期。** 在大多数情况下，我们假设所有相关对象都已存在，因此相应的框绘制在序列图顶部。如果序列图显示对象创建，则通过指向序列图中放置的框的箭头来表示。如果对象不再存在，则通过终止垂直线的叉号表示。此表示法对应于C++中的构造函数和析构函数调用。

![](img/684ff3675353cc8b1d0fe86cb788627a_599_2.png)

- **线程。** 附加到时间线上的波浪线表示发送或接收消息的控制线程。线程用线程的带下划线标识符标记。线程符号是UML序列图表示法的扩展，允许我们表示由在指定控制线程中运行的*任何*对象发起的活动，而不是由特定活动对象发起。

![](img/684ff3675353cc8b1d0fe86cb788627a_599_3.png)

### UML状态图

UML状态图指定对象或交互在其生命周期中响应事件所经历的状态序列，以及其响应动作 [BRJ98]。本书仅使用基本状态图表示法。

![](img/684ff3675353cc8b1d0fe86cb788627a_600_0.png)

- **状态。** 对象生命周期中满足某个条件、执行某些活动或等待某个事件的条件或情况。状态由圆角矩形框表示，并标注其名称。还有两个附加状态：初始状态，由黑色圆圈表示，指示状态机的入口点；最终状态，由带有内部黑色圆圈的空心圆圈表示，指示状态机的完成。

- **复合状态。** 由一系列不相交子状态组成的状态。

- **转换。** 状态机中两个状态之间的关系。转换表示当发生指定事件（如动作）或条件求值为真时，处于第一个状态的对象将进入第二个状态。如果源和目标相同，则该转换称为“自转换”。

- **动作。** 可执行的计算，例如方法，在概念上相对于改变当前状态是原子的。

- **条件。** 条件是一个守卫，如果求值为真则触发转换。





# 参考文献

- [ABLL92] T.E. Anderson, B.N. Bershad, E.D. Lazowska, H.M. Levy: 调度器激活：用户级并行性管理的有效内核支持，ACM 计算机系统期刊，第 53–79 页，1992 年 2月

- [ACGH+96] M. Adams, J. Coplien, R. Gamoke, R. Hammer, F. Keeve, K. Nicodemus: 容错电信系统模式，收录于 [PLoPD2]，1996

- [Ada79] D. Adams: 银河系搭车客指南，Pan Books Ltd., London, 1979

- [AG98] K. Arnold, J. Gosling: Java 编程语言（Java 系列），第 2 版，Addison-Wesley, 1998

- [Agha86] G. Agha: 分布式系统中的并发计算模型，MIT Press, 1986

- [AIS77] C. Alexander, S. Ishikawa, M. Silverstein 与 M. Jacobson, I. Fiksdahl-King, S. Angel: 模式语言——城镇-建筑-施工，Oxford University Press, 1977

- [Ale79] C. Alexander: 建筑的永恒之道，Oxford University Press, 1979

- [Amb99a] S.W. Ambler: 过程模式：使用对象技术构建大规模系统，Cambridge University Press, 1999

- [Amb99b] S.W. Ambler: 更多过程模式：使用对象技术交付大规模系统，Cambridge University Press, 1999

- [Ant96] D.L.G. Anthony: 课堂教育模式，收录于 [PLoPD2]，1996

- [AONIX99] Aonix: 通过图片进行软件开发，Aonix, http://www.aonix.com/, 1999

- [ARSK00] A.B. Arulanthu, C. O'Ryan, D.C. Schmidt, M. Kircher: 可扩展 ORB 架构用于 CORBA 异步消息传递的设计与性能，收录于 J. Sventek, G. Coulson (编): 中间件 2000，IFIP/ACM 分布式系统平台国际会议论文集，Springer, 2000. ACM/IFIP, 计算机科学讲座丛书，Springer, 2000

- [Aus98] M.H. Austern: 泛型编程与 STL：使用和扩展 C++ 标准，Addison-Wesley, 1998

- [Bak97] S. Baker: 使用 Orbix 的 CORBA 分布式对象，Addison-Wesley, 1997

- [BaLee98] R.E. Barkley, T.P. Lee: 基于堆的回调实现以满足实时需求，USENIX 夏季会议论文集，USENIX 协会，第 213-222 页，1998 年 6月

- [BaMo98] G. Banga, J.C. Mogul: 现实负载下互联网服务器的可扩展内核性能，USENIX 1998 年度技术会议论文集，USENIX, New Orleans, Louisiana, 1998 年 6月

- [Ban98] J. Bansiya: 设计模式识别自动化，Dr. Dobb's 期刊，1998 年 6月

- [Bat97] G. Bateson: 心智与自然：一种必然的统一，Bantam Books, 1997

- [BBC94] G. Blaine, M. Boyd, S. Crider: 谱系项目：BJC 健康系统的可扩展带宽，HIMSS, Health Care Communications, 第 71-81 页，1994

- [Beck97] K. Beck: Smalltalk 最佳实践模式，Prentice Hall, 1997

- [Beck99] K. Beck: 极限编程解释：拥抱变化，Addison-Wesley, 1999

- [BeCu89] K. Beck, W. Cunningham: 面向对象思维教学实验室，OOPSLA '89 论文集，N. Meyrowitz (编)，SIGPLAN Notices 特刊，第 24 卷，第 10 期，第 1-6 页，1989 年 10月

- [Ben90] M. Ben-Ari: 并发和分布式编程原理，Prentice Hall, 1990

- [Ber95] S. Berzok: 分离装配与处理的模式，收录于 [PLoPD1]，1995

- [BGHS98] F. Buschmann, A. Geisler, T. Heimke, C. Schuderer: 基于框架的进程自动化系统软件架构，第 9 届 IFAC 采矿、矿物和金属加工自动化研讨会 (MMM '98) 论文集，Cologne, Germany, 1998

- [BGJ99] A. Berner, M. Glinz, S. Joos: 面向对象建模语言中刻板符号的分类，<UML>'99 —— 统一建模语言论文集，(eds.) R. France, B. Rumpe, 计算机科学讲座丛书，1723, Springer, 1999

- [BFF96] T. Berners-Lee, R. T. Fielding, H. Frystyk: 超文本传输协议 —— HTTP/1.0，网络工作组，RFC 1945, 1996 年 5月

- [BFVY96] F.J. Budinsky, M.A. Finnie, J.M. Vlissides, P.S. Yu: 设计模式的自动代码生成，IBM 系统期刊，第 35 卷，第 2 期，1996

- [BHG00] H. Berndt, T. Hamada, P. Graubmann: TINA：其成就与未来方向，IEEE 通信调查，在线出版物，http://www.comsoc.org/pubs/surveys/, 2000

- [Bir91] A.D. Birrell: 线程编程导论，Modula-3 系统编程，Greg Nelson (编), Prentice Hall, 1991

- [Bir00] J. Birgin: 十四个教学模式，http://ccsis.pace.edu/~bergin/PedPat1.3.html, 2000

- [BI90] D.L. Black: Mach 操作系统中并发并行性的调度支持，IEEE 计算机，第 23 卷，第 23–33 页，1990 年 5月

- [BI91] U.D. Black: OSI：计算机通信标准模型，Prentice Hall, 1991

- [MBMMM98] W.J. Brown, R.C. Malveau, W.H. Brown, H.W. McCormick, T.J. Mowbray: 反模式：重构软件、架构和危机中的项目，John Wiley & Sons, 1998

- [BMT99] W.J. Brown, H.W. McCormick, S.W. Thomas: 配置管理中的反模式与模式，John Wiley & Sons, 1999

- [Boe81] B.W. Boehm: 软件工程经济学，Prentice Hall, 1991

- [Boo94] G. Booch: 面向对象分析与设计及其应用，第 2 版，Benjamin/Cummings, Redwood City, California, 1994

- [Box97] D. Box: COM 精要，Addison-Wesley, 1997

- [BR94] K. Birman, R. van Renesse: 使用 Isis 工具包的可靠分布式计算，IEEE 计算机学会出版社, 1994

- [BRJ98] G. Booch, J. Rumbaugh, I. Jacobsen: 统一建模语言用户指南，Addison-Wesley, 1998

- [Broo87] F.P. Brooks: 没有银弹：软件工程的精髓与意外，IEEE 计算机，第 20 卷，第 4 期，第 10-19 页，1987 年 4月

- [Bus98] F. Buschmann: 复用时间约束作为策略，http://www.posa.uci.edu/, 1998

- [Bus00a] F. Buschmann: 应用模式，http://www.posa.uci.edu/, 2000

- [Bus00b] F. Buschmann: 模式内部，http://www.posa.uci.edu/, 2000

- [BV93] G. Booch, M. Viot: 简化 Booch 组件，C++ 报告，第 5 卷，1993 年 6月

- [CarEI95] M.D. Carroll, M.A. Ellis (贡献者): 设计与编写可重用 C++，Addison Wesley, 1995

- [CFFT97] T. Chaney, A. Fingerhut, M. Flucke, J. S. Turner: 千兆 ATM 交换机的设计，IEEE INFOCOM '97，IEEE 计算机学会出版社, Kobe, Japan, 1997 年 4月

- [CIRM93] R. Campbell, N. Islam, D. Ralla, P. Madany: 设计与实现 Choices：一个 C++ 中的面向对象系统，ACM 通讯，第 36 卷，第 117-126 页，1993 年 9月

- [Cla85] D.D. Clark: 使用上调的系统结构化，第 10 届操作系统原理研讨会论文集，1985

- [CMP95] S. Crane, J. Magee, N. Pryce: 分布式系统中绑定的设计模式，OOPSLA '95 并发、并行和分布式面向对象系统设计模式研讨会，ACM, 1995 年 10月

- [Cock96] A. Cockburn: 软件设计中力量的优先级排序，收录于 [PLoPD2]，1996

- [Cock97] A. Cockburn: 幸存面向对象项目：经理指南，Addison Wesley 对象技术系列，Addison-Wesley, 1997

- [Cope92] J.O. Coplien: 高级 C++ —— 编程风格与惯用法，Addison-Wesley, 1992

- [Cope95] J.O. Coplien: 开发过程生成模式语言，收录于 [PLoPD1]，1995

- [Cope96] J.O. Coplien: 软件模式，SIGS Books, New York, New York, 1996

- [Cope97] J.O. Coplien: 没有名字的专栏：模式语言，C++ 报告，第 9 卷，第 1 期，第 15-21 页，1997 年 1月

- [Cope98] J.O. Coplien: 使用 C++ 进行多范式设计，Addison-Wesley, 1998

- [CoSte91] D.E. Comer, D.L. Stevens: TCP/IP 互联互通卷 II：设计、实现与内部原理，Prentice Hall, 1991

- [CoSte92] D.E. Comer, D.L. Stevens: TCP/IP 互联互通卷 III：客户机-服务器编程与应用，Prentice Hall, 1992

- [CP95] C. Cranor, G. Parulkar: 通用连续媒体 I/O 的设计，第 5 届数字音频和视频网络与操作系统支持国际研讨会 (NOSSDAV '95) 论文集，第 83–86 页，1995 年 4月

- [Cris89] F. Cristian: 概率时钟同步，分布式计算，第 3 卷，第 146–158 页，1989

- [CRSS+98] M. Cukier, J. Ren, C. Sabnis, W.H. Sanders, D.E. Bakken, M.E. Berman, D.A. Karr, R.E. Schantz: AquA：一种提供可靠分布式对象的自适应架构，IEEE 可靠与分布式系统研讨会 (SRDS), West Lafayette, IN, 1998 年 10月

- [CW99] J.O. Coplien 与 B. Woolf: 作家工作坊模式语言，收录于 [PLoPD4]，1999

- [CY91] P. Coad, E. Yourdon: 面向对象分析，Prentice Hall, 第 2 版, 1991

- [DBRD91] R.P. Draves, B.N. Bershad, R.F. Rashid, R.W. Dean: 在操作系统中使用延续实现线程管理与通信，第 13 届操作系统原理研讨会 (SOSP) 论文集，1991 年 10月

- [DeBr95] D. DeBrule: 分布式处理的生成模式语言，收录于 [PLoPD1]，1995

- [DeFe99] A. Delarue 和 E.B. Fernandez: Reactor-Acceptor-Connector 模式组合的扩展与 Java 实现，1999 年模式语言编程会议论文集，1999

- [Dij68] E.W. Dijkstra: 协作顺序进程，收录于《编程语言》(F. Genuys, 编)，Academic Press, 1968

- [DLF93] D. de Champeaux, D. Lea, P. Faure: 面向对象系统开发，Addison-Wesley, 1993

- [Doble96] J. Doble: Shopper，收录于 [PLoPD2]，1996




- [DP93] P. Druschel 和 L.L. Peterson: Fbufs: 高带宽跨域传输设施, 第14届操作系统原理研讨会(SOSP)论文集, 1993年12月

- [ECOOP95] W. Olthoff (编): ECOOP '95 - 面向对象编程, 第9届欧洲面向对象编程会议论文集, 丹麦奥胡斯, 1995年8月, 计算机科学讲座丛书 952, 施普林格-维尔格, 柏林、海德堡、纽约, 1995

- [ECOOP97] M. Aksit, S. Matsuoka (编): ECOOP '97 - 面向对象编程, 第11届欧洲面向对象编程会议论文集, 芬兰杰维斯屈莱, 1997年6月, 计算机科学讲座丛书 1241, 施普林格-维尔格, 柏林、海德堡、纽约, 1997

- [ECOOP98] E. Jul (编): ECOOP '98 - 面向对象编程, 第12届欧洲面向对象编程会议论文集, 比利时布鲁塞尔, 1998年7月, 计算机科学讲座丛书 1445, 施普林格-维尔格, 柏林、海德堡、纽约, 1998

- [EGHY99] A. H. Eden, J. Gil, Y. Hirshfeld, A. Yehudai: 面向对象架构中的模式, IEEE 软件工程汇刊, 1999

- [EKBF+92] J. Eykholt, S. Kleiman, S. Barton, R. Faulkner, A. Shivalingaiah, M. Smith, D. Stein, J. Voll, M. Weeks, D. Williams: 超越多处理……对 SunOS 内核进行多线程, 夏季 USENIX 会议论文集, 德克萨斯州圣安东尼奥, 1992年6月

- [Eng99] J. Engel: Java 虚拟机编程, 艾迪生-威斯利, 1999

- [ENTERA00] Entera: 互联网内容分发技术, Entera Inc., http://www.entera.com/, 2000

- [FoY99] B. Foote, J. Yoder: 大泥球, 在 [PLOPD4] 中, 1999

- [FBBOR99] M. Fowler, K. Beck, J. Brant, W. Opdyke, D. Roberts: 重构: 改善既有代码的设计, 艾迪生-威斯利, 1999

- [FF97] M. Felleisen, D.P. Friedman: 少量 Java, 少数模式, MIT 出版社, 1997

- [FGMFB97] R. Fielding, J. Gettys, J. Mogul, H. Frystyk, T. Berners-Lee: 超文本传输协议 – HTTP/1.1, 网络工作组, RFC 2068, 1997年1月

- [FGS98] P. Felber, R. Guerraoui, A. Schiper: CORBA 对象组服务的实现, 对象系统理论与实践 (TAPOS), 第4卷, 第2期, 第93-105页, 1998年2月

- [FHA99] E. Freeman, S. Hupfer, K. Arnold: JavaSpaces 原理, 模式与实践, 艾迪生-威斯利, 1999

- [FJ99] M. Fayad, R. Johnson (编): 领域特定应用框架: 框架的行业经验, 约翰·威利父子公司, 纽约, 纽约, 1999

- [FJSS9a] M. Fayad, R. Johnson, D.C. Schmidt (编): 面向对象应用框架: 问题与视角, 约翰·威利父子公司, 纽约, 纽约, 1999

- [FJSS9b] M. Fayad, R. Johnson, D.C. Schmidt (编): 面向对象应用框架: 应用与经验, 约翰·威利父子公司, 纽约, 纽约, 1999

- [Flex98] Siemens AG, 专用网络业务部: FlexRouting 和 BusinessView 产品, 销售支持幻灯片, Siemens AG, 1998

- [FMW97] G. Florijn, M. Meijers, P. van Winsen: 面向对象模式的工具支持, 在 [ECOOP97] 中, 1997

- [Fow97a] M. Fowler: 分析模式, 艾迪生-威斯利, 1997

- [Fow97b] M. Fowler: UML 精粹, 艾迪生-威斯利, 1997

- [FS97] M. Fayad, R. Johnson, D.C. Schmidt (编): 面向对象应用框架专题, ACM 通讯, 第40卷, 第10期, 1997年10月

- [Gab96] R.P. Gabriel: 软件模式, 牛津大学出版社, 1996

- [GG99] R.P. Gabriel, R. Goldman: Jini 社区模式语言, 1999年编程模式语言会议论文集, 1999, http://jerry.cs.uiuc.edu/~plop/plop99/proceedings/

- [GJS96] J. Gosling, B. Joy, G. Steele: Java 语言规范, 艾迪生-威斯利, 1996

- [GLDW87] R. Gingell, M. Lee, X. Dang, M. Weeks: SunOS 中的共享库, 1987年夏季 USENIX 技术会议论文集, 1987

- [GoF95] E. Gamma, R. Helm, R. Johnson, J. Vlissides: 设计模式 – 可复用面向对象软件的基础, 艾迪生-威斯利, 1995

- [GP97] G. Somadder, D.C. Petri: 用于改进多线程服务器分层客户端/服务器系统容量的模式语言, 第2届欧洲编程模式语言会议(EuroPLoP'97)论文集, 第179-189页, 德国伊尔塞, 1997

- [GR93] J. Gray, A. Reuter: 事务处理: 概念与技术, 摩根考夫曼, 1993

- [Grand98] M. Grand: Java 中的模式, 第1卷, 约翰·威利父子公司, 1998

- [Grand99] M. Grand: Java 中的模式, 第2卷, 约翰·威利父子公司, 1999

- [GR96] B. Goldfedder, L. Rising: 模式培训经验, ACM 通讯, 第39卷, 第10期, 1996

- [GS96] A. Gokhale, D.C. Schmidt: 高速网络上通信中间件性能测量, SIGCOMM '96 论文集, 斯坦福, 加利福尼亚州, ACM, 第306-317页, 1996年8月

- [GS97] R. Guerraoui, A. Schiper: 基于软件的容错复制, IEEE 计算机, 第30卷, 第4期, 第68-74页, 1997年4月

- [GS98] A. Gokhale, D.C. Schmidt: 面向最小足迹多媒体系统的 CORBA IIOP 协议引擎优化, 通信特选区域期刊, 面向网络多媒体系统服务支撑平台专题, 第17卷, 第9期, 1999年9月

- [GZ89] R. Gusella, S. Zatti: TEMPO 在 Berkeley UNIX 4.3 BSD 中实现的时钟同步精度, IEEE 软件工程汇刊, 第15卷, 第847-853页, 1989年7月

- [Hal85] R.H. Halstead, Jr.: Multilisp: 并发符号计算语言, ACM 程序设计语言与系统汇刊, 第7卷, 第501-538页, 1985年10月

- [Har96] N.B. Harrison: 团队组织模式, 在 [PLoPD2] 中, 1996

- [Har97] N.B. Harrison: 诊断消息日志记录模式, 在 [PLoPD3] 中, 1997

- [Hen98] M. Henning: CORBA 中的绑定、迁移与可扩展性, ACM 通讯, CORBA 专题, K. Seetharaman (编), 第41卷, 第10期, ACM, 1998年10月

- [Hen00] K. Henney: 序列周围执行, 第5届欧洲编程模式语言会议(EuroPLoP 2000)论文集, 德国伊尔塞, 2000年7月

- [HJE95] H. Hüni, R. Johnson, R. Engel: 网络协议软件框架, OOPSLA '95 论文集, ACM, 奥斯汀, 德克萨斯州, 1995年10月15-19日

- [HK93] Y. Huang, C. Kintala: 软件实现的容错: 技术与经验, 第23届国际容错计算研讨会(FTCS)论文集, 第2-10页, 法国图卢兹, 1993年6月

- [HLS97] T. Harrison, D. Levine, D.C. Schmidt: 实时 CORBA 事件服务的设计与性能, OOPSLA '97 论文集, ACM, 亚特兰大, 佐治亚州, 1997年10月6-7日

- [HMPT89] N.C. Hutchinson, S. Mishra, L.L. Peterson, V.T. Thomas: 网络协议实现工具, 软件实践与经验, 第19卷, 第9期, 1989

- [HMS98] J. Hu, S. Mungee, Douglas C. Schmidt: 基于 ATM 的高性能 Web 服务器开发与测量原则, INFOCOM '98 论文集, 1998

- [Hoare74] C.A.R. Hoare: 管程: 操作系统结构机制, ACM 通讯, 第17卷, 1974年10月

- [HP91] N.C. Hutchinson, L.L. Peterson: x-kernel: 实现网络协议的体系结构, IEEE 软件工程汇刊, 第17卷, 第64-76页, 1991年1月

- [HS99] J.C. Hu, I. Pyarali, D.C. Schmidt: JAWS 的面向对象设计与性能: 针对高速网络优化的高性能 Web 服务器, 并行与分布式计算实践期刊, 分布式面向对象系统专题, 1999

- [HS98] J.C. Hu, D.C. Schmidt: JAWS: 高性能 Web 服务器框架, 在 [FJ99] 中, 1999

- [HS99a] G.C. Hunt, M.L. Scott: COM 应用程序拦截与插桩, 第5届面向对象技术与系统会议论文集, USENIX, 圣地亚哥, 加利福尼亚州, 1999年5月

- [HS99b] R. Hanner, G. Stymfal: 输入与输出模式语言: 电信业的经验, 在 [PLoPD4] 中, 1999

- [HSGH99] T. Howes, M.C. Smith, G.S. Good, T.A. Howes: 理解与部署 LDAP 目录服务, Macmillan 网络架构与开发丛书, Macmillan 技术出版社, 1999




- [HV99] M. Henning, S. Vinoski: 使用 C++ 进行高级 CORBA 编程, Addison-Wesley, 1999

- [IBM98] IBM 公司: 旧金山模式, http://www-4.ibm.com/software/ad/sanfrancisco/concepts/ibmsf.sf.SFConceptsAndFacilitiesPatterns.html, 1998

- [IEEE95] IEEE: 并行和分布式系统中的调度与负载均衡, (eds.) B.A. Shirazi, A.R. Hurson, K.M. Kavi, IEEE 计算机学会, 1995

- [IEEE96] IEEE: 可移植操作系统的线程扩展, (草案 10), 1996 年 2 月

- [IEEE99] IEEE: 通信软件架构中的设计模式, L. Rising (编), IEEE 通信杂志特刊, 第 37 卷, 第 4 期, 1999 年 4 月

- [IM96] N. Islam, M.V. Devarakonda: 容错分布式状态共享的基本设计模式, ACM 通讯 (CACM), 第 39 卷, 第 10 期, 第 55-74 页, 1996

- [ITUT92] ITU-T: 电信管理网原则, (建议 M.3010), 1992

- [JACE99] 圣路易斯华盛顿大学 DOC 组: Java ACE, Java 中的面向对象网络编程工具包, 华盛顿大学, 圣路易斯, 美国, 1999, http://www.cs.wustl.edu/~schmidt/JACE.html

- [JBR99] I. Jacobson, G. Booch, J. Rumbaugh: 统一软件开发过程, Addison-Wesley, 1999

- [JH98] G. James, D. Hillard: 编程之道, 第 3 本 – 设计, http://www.gnomehome.demon.nl/uddf/pages/zzztao.htm, 1998

- [JK00] P. Jain, M. Kircher: 查找设计模式, 第 5 次欧洲模式语言程序设计会议论文集, EuroPLoP 2000, 2000 年 7 月

- [JML92] R. Johnson, C. McConnell, J.M. Lake: RTL 系统: 代码优化框架, 在 R. Giegerich, S. Graham (编): 代码生成 – 概念, 工具, 技术, 第 255-274 页, Springer-Verlag, 伦敦, 1991

- [John92] R. Johnson: 使用模式记录框架, 在 1992 年面向对象编程系统、语言和应用会议论文集 (OOPSLA '92), 第 63-76 页, ACM 出版社, 1992

- [John96] R. Johnson: 事务与账户, 在 [PLoFD2], 1996

- [John97] R. Johnson: 框架 = 模式 + 组件, ACM 通讯, M. Fayad 和 D. C. Schmidt (编), 第 40 卷, 第 10 期, 1997 年 10 月

- [JS97a] P. Jain, D.C. Schmidt: 将 C++ 通信软件框架转换为 Java 的经验, C++ 报告, 第 9 卷, 第 1 期, 1997 年 1 月

- [JS97b] P. Jain, D.C. Schmidt: 服务配置器: 动态服务配置的模式, 第 3 次面向对象技术和系统会议论文集, USENIX, 1997 年 6 月

- [JSR51] Java 平台的新 I/O API, http://java.sun.com/aboutJava/communityprocess/jsr/jsr_051_loapis.html

- [JWS98] P. Jain, S. Widoff, D.C. Schmidt: MedJava 的设计与性能 – 使用 Java 开发对性能敏感的分布式应用程序的经验, IEEE/BCS 分布式系统工程杂志, 1998

- [Kan92] S. Khanna: SunOS 5.0 中的实时调度, 在 1992 年 USENIX 冬季会议论文集, USENIX 协会, 第 375–390 页, 1992

- [Kar95] E-A. Karlsson (编): 软件复用 – 一种整体方法, John Wiley & Sons, 1995

- [KC97] W. Keller, J. Coldewey: 访问关系数据库, 在 [PLoFD3], 1997

- [KCC+96] K. Beck, R. Crocker, J.O. Coplien, L. Dominick, G. Meszaros, F. Paulisch, J. Vlissides: 设计模式的工业经验, 第 1996 年国际软件工程会议论文集 (ICSE '96), 柏林, 1996 年 3 月, 另见 [Ris98]

- [Ken98] E. Kendall: 在软件工程教育中利用模式和模式语言, 软件工程年鉴, 第 6 卷, 软件工程教育, 1998

- [Kic92] G. Kiczales: 迈向软件工程中新的抽象模型, 在 A. Yonezawa, B.C. Smith (编): 第 92 年软件架构新模型国际研讨会论文集 – 反射与元层架构, 东京, 日本, 1992

- [Kil00] M. Kircher 和 D.L. Levine: TAO 的 XP – 大型开源框架的极限编程, 在第 1 次极限编程和软件工程灵活流程国际会议论文集, 蔡利亚, 意大利, 2000 年 6 月

- [KLM+97] G. Kiczales, J. Lamping, A. Mendhekar, C. Maeda, C. Lopes, J-M. Loingtier, J. Irwin: 面向方面编程, 在 [ECOOP97], 1997

- [KML92] D. Kafura, M. Mukherji, G. Lavender: ACT++: 基于 Actor 的 C++ 并发编程类库, 面向对象编程杂志, 第 47-56 页, 1992 年 10 月

- [Kof93] T. Kofler: (ET++) 的健壮迭代器, 结构化编程, 第 14 卷, 第 2 期, 第 62-85 页, 1993

- [KRL+00] F. Kon, M. Román, P. Liu, J. Mao, T. Yamane, L.C. Magalhães, R.H. Campbell: 使用 dynamicTAO 反射式 ORB 进行监控、安全性和动态配置, 在 J. Sventek, G. Coulson (编): Middleware 2000, IFIP/ACM 分布式系统平台国际会议论文集, 2000, ACM/IFIP, 计算机科学讲座丛书, Springer, 2000

- [KSL99] F. Kuhns, D.C. Schmidt, D.L. Levine: 实时 I/O 子系统的设计与性能, IEEE 实时技术与应用研讨会论文集, IEEE, 加拿大不列颠哥伦比亚省温哥华, 第 154-163 页, 1999 年 6 月

- [KTB98] R.K. Keller, J. Tessier, G. von Bochmann: 网络管理接口的模式系统, ACM 通讯, 第 41 卷, 第 9 期, 第 86-93 页, 1998 年 9 月

- [Lak95] J. Lakos: 使用 C++ 进行大规模软件开发, Addison-Wesley, 1995

- [Lan98] M. Lange: 时间模式, 1998 年欧洲模式语言程序设计会议论文集, 1998 年 7 月

- [LBG97] K. Lano, J. Bicarregui, 和 S. Goldsack: 形式化设计模式, 在第 1 次 BCS-FACS 北方形式化方法研讨会, 计算机科学电子研讨会, Springer-Verlag, 1997

- [LC87] M.A. Linton, P.R. Calder: InterViews 的设计与实现, USENIX C++ 研讨会论文集, 1987 年 11 月

- [Lea94] Doug Lea: 航空电子控制系统的设计模式, DSSA ADAGE 技术报告 ADAGE-OSW-94-01, Loral 联邦系统, 1994

- [Lea99a] D. Lea: Java 中的并发编程, 设计原则与模式, 第 2 版, Addison-Wesley, 1999

- [Lea99b] D. Lea: 软件设计, 纽约州立大学奥斯威戈分校, 课程号 CSC 480, 纽约州立大学奥斯威戈分校, 奥斯威戈, 1999

- [Lew95] B. Lewis: 线程入门: 多线程编程指南, Prentice Hall, 1995

- [LGS99] D.L. Levine, C.D. Gill, D.C. Schmidt: 对象生命周期管理器 – 控制对象创建和销毁的互补模式, C++ 报告, 第 12 卷, 第 1 期, 2000 年 1 月, http://www.cs.wustl.edu/~levine/research/ObjMan.ps.gz

- [LG00] D.L. Levine, C.D. Gill: 面向对象软件开发实验室, 圣路易斯华盛顿大学, 课程号 CS E61 342S, 华盛顿大学, 圣路易斯, 2000, http://www.cs.wustl.edu/~levine/courses/cs342

- [LK95] R.G. Lavender, D.G. Kafura: 用于 C++ 中并发面向对象编程的多态未来和一等函数类型, http://www.cs.utexas.edu/users/lavender/papers/future.ps, 1995

- [LS88] B. Liskov, L. Shrira: Promise: 分布式系统中高效异步过程调用的语言支持, SIGPLAN ’88 编程语言设计与实现会议论文集, 第 260–267 页, 1988 年 6 月

- [LS98] A. Lauder, S. Kent: 设计模式的精确可视规范, 在 [ECOOP98], 1998

- [LT93] D.L. Levine, R.N. Taylor: 用于静态并发分析的度量驱动重构, ACM SIGSOFT 软件测试与分析国际研讨会论文集 (ISSTA ’93), ACM 出版社, 1993

- [LY99] T. Lindholm, F. Yellin: Java 虚拟机规范, 第 2 版, Addison-Wesley, 1999

- [Maf96] S. Maffei: 对象组设计模式, 1996 年 USENIX 面向对象技术会议论文集, USENIX, 加拿大多伦多, 1996 年 6 月

- [MaHa99] V. Matena, M. Hapner: 企业 JavaBeans, 版本 1.1, Sun Microsystems, 1999

- [Mar95] R.C. Martin: 使用 Booch 方法设计面向对象的 C++ 应用程序, Prentice Hall, 1995

- [MB91] J.C. Mogul, A. Borg: 上下文切换对缓存性能的影响, 第 4 次体系结构支持国际会议论文集



- 编程语言与操作系统 (ASPLOS)，ACM，圣克拉拉，CA，1991 年 4 月

- [MBKQ96] M.K. McKusick, K. Bostic, M.J. Karels, J.S. Quarterman: 4.4 BSD 操作系统的设计与实现，Addison-Wesley，1996

- [MD91] P.E. McKenney, K.F. Dove: 传入 TCP 数据包的高效解复用，Sequent Computer Systems, Inc., SGN TR92-01，1991 年 12 月

- [McK95] P.E. McKenney: 并行程序的锁定设计选择，收录于 [PLoPD2]，1996

- [MDS96] Microsoft 开发者工作室，版本 4.2 - 软件开发工具包，1996

- [Mey95] S. Meyers: 更高效的 C++ - 35 种改进程序和设计的新方法，Addison-Wesley，1995

- [Mey97] B. Meyer: 面向对象软件构造，第 2 版，Prentice Hall，新泽西州恩格尔伍德克利夫斯，1997

- [Mey98] S. Meyers: 高效 C++，第 2 版，Addison-Wesley，1998

- [Mes95] G. Meszaros: 半对象加协议，收录于 [PLoPD1]，1995

- [Mes96] G. Meszaros: 改进反应式系统容量的模式语言，收录于 [PLoPD2]，1996

- [MGG00] P. Merle, C. Gransart, J.M. Geb: 使用 CorbaScript 使用和实现 CORBA 对象，收录于 J.P. Baushoun, T. Baba, J.P. Briot, A. Yonezawa (编): 面向对象并行与分布式编程，Editions Hermes，法国巴黎，2000 年 1 月

- [Mic00] A. Michail: 使用广义关联规则的数据挖掘库复用模式，第 22 届国际软件工程会议论文集，2000

- [Milk98] T. Mikkonen: 形式化设计模式，1998 年国际软件工程会议论文集，第 115-124 页，IEEE 计算机学会出版社，1998

- [Mil88] D. Mills: 网络时间协议，特拉华大学，网络，1988

- [MK97] A. Mester, H. Krumm: 分布式应用工具辅助设计的形式化行为模式，IFIP WG 6.1 分布式应用与互操作系统国际工作会议 (DAIS 97)，德国科特布斯，1997 年 9 月/10 月，Chapman & Hall，1997

- [MM97] R.C. Malveau, T.J. Mowbray: CORBA 设计模式，John Wiley & Sons，1997。

- [MMN99] L.E. Moser, P.M. Melliar-Smith, P. Narasimhan: CORBA 的容错框架，国际容错计算研讨会，威斯康星州麦迪逊，1999 年 6 月

- [Mog95] J.C. Mogul: 持久连接 HTTP 的论证，ACM SIGCOMM'95 会议论文集（载于计算机通信评论），ACM 出版社，第 299-314 页，1995

- [MWY91] S. Matsuoka, K. Wakita, A. Yonezawa: 并发面向对象语言中继承异常分析，OOPS 信使，1991

- [Mue93] F. Mueller: UNIX 下 POSIX 线程的库实现，冬季 USENIX 会议论文集，美国加利福尼亚州圣地亚哥，1993

- [Mue96] H. Mueller: 成功处理异常处理的模式，C++ 报告第 8 卷，1996 年 1 月

- [Naka00] T. Nakajima: CORBA 系统中的动态传输协议选择，第 3 届 IEEE 面向对象实时分布式计算国际研讨会，美国加利福尼亚州纽波特比奇，2000 年 3 月 15-17 日

- [NDW93] J. Neider, T. Davis, M. Woo: OpenGL 编程指南：学习 OpenGL 的官方指南，Release 1，Addison-Wesley，1993

- [NLN+99] S. Nimmagadda, C. Liynanarchchi, D. Niehaus, A. Gopinath, A. Kaushal: 性能模式：基于场景的自动化 ORB 性能评估，第 5 届面向对象技术与系统会议论文集，USENIX，美国加利福尼亚州圣地亚哥，1999 年 5 月

- [NMM99] P. Narasimhan, L.E. Moser, P.M. Melliar-Smith: 使用拦截器增强 CORBA，IEEE 计算机，第 32 卷，第 7 期，第 64-68 页，1999 年 7 月

- [NMM00] P. Narasimhan, L.E. Moser, P.M. Melliar-Smith: 构建透明可靠中间件的模式，面向对象系统理论与实践，第 6 卷，2000

- [Nuy96] D. Nguyen: 数据结构设计模式，http://csis.pace.edu/~bergin/papers/nguyen/DesPat4DataStruct.html，1996

- [NW98] J. Noble, C. Weir: 记忆保存协会论文集，1998 年欧洲编程模式语言会议论文集，1998 年 7 月

- [MTOOL99] microTOOL: objectiF – 用于面向对象和基于组件软件系统的开发，microTOOL GmbH，http://www.microtool.de，1999

- [OHE96] R. Orfali, D. Harkey, J. Edwards: 分布式对象生存指南精要，Wiley & Sons，1996

- [OMG97a] 对象管理组：CORBA 服务 – 命名服务，TC 文档 formal/97-07-12，1997 年 7 月

- [OMG97b] 对象管理组：CORBA 服务 – 事务服务，TC 文档 formal/97-12-17，1997

- [OMG97c] 对象管理组：CORBA 时间服务规范，OMG TC 文档 orbs/97-12-21，1997 年 12 月

- [OMG98a] 对象管理组：CORBA 消息传递规范，OMG TC 文档 orbs/98-05-05，1998 年 5 月

- [OMG98b] 对象管理组：CORBA 服务：公共对象服务规范更新版：1998 年 12 月，第 16 章：交易对象服务规范，formal/98-07-05，1998

- [OMG98c] 对象管理组：公共对象请求代理：架构与规范，第 2.3 版，1998 年 12 月

- [OMG98d] 对象管理组：CORBA 安全服务 v1.2 规范，OMG TC 文档 formal/98-12-17，1998 年 12 月

- [OMG99a] 对象管理组：CORBA 组件最终提交，OMG TC 文档 orbs/99-02-05，1999 年 2 月

- [OMG99b] 对象管理组：实时 CORBA 联合修订提交，OMG TC 文档 orbs/99-02-12，1999 年 2 月

- [OMG99c] 对象管理组：通知服务规范，OMG TC 文档 telecom/99-07-01，1999 年 7 月

- [OMG99d] 对象管理组：minimumCORBA 联合修订提交，OMG TC 文档 orbs/98-08-04，1999 年 8 月

- [OMG99e] 对象管理组：持久状态服务 2.0 联合修订提交，orbs/99-07-07，1999 年 8 月

- [OMG99f] 对象管理组：可移植拦截器，OMG TC 文档 orbs/99-12-02，1999 年 12 月

- [OMG99g] 对象管理组：容错 CORBA 联合修订提交，OMG TC 文档 orbos/99-12-08，1999 年 12 月

- [Opd92] W.F. Opdyke: 面向对象框架重构，博士论文，伊利诺伊大学厄巴纳-香槟分校，1992

- [OSS99] O'Reilly 在线图书：开源代码：开源革命之声，http://www.oreilly.com/catalog/opensources/book/toc.html，O'Reilly，1999

- [OSSL00] OpenSSL：实现安全套接层 (SSL v2/v3) 和传输层安全 (TLS v1) 的开源工具包，http://www.openssl.org/，2000

- [PC00] M.P. Plezbert, R.K. Cytron: 设计模式的识别与验证，技术报告 WUCS-00-01，圣路易斯华盛顿大学，2000 年 1 月

- [Pet95] C. Petzold: Windows 95 编程，Microsoft Press，1995

- [PHS96] I. Pyarali, T.H. Harrison, D.C. Schmidt: 高性能电子医学成像面向对象框架的设计与性能，USENIX 计算机系统，第 9 卷，1996 年 11 月/12 月

- [PK98] L. Prechelt, C. Krämer: 功能性与实用性：使用现有工具恢复结构化设计模式，通用计算机科学杂志，第 4 卷，第 12 期，第 866–882 页，1998 年 12 月

- [PLoPD1] J.O. Coplien, D.C. Schmidt (编): 程序设计模式语言，Addison-Wesley，1995（一本出版第一届国际编程模式语言会议（伊利诺伊州蒙蒂塞洛，1994）评审论文集的图书）

- [PLoPD2] J.O. Coplien, N. Kerth, J. Vlissides (编): 程序设计模式语言 2，Addison-Wesley，1996（一本出版第二届国际编程模式语言会议（伊利诺伊州蒙蒂塞洛，1995）评审论文集的图书）

- [PLoPD3] R.C. Martin, D. Riehle, F. Buschmann (编): 程序设计模式语言 3，Addison-Wesley，1997（一本出版第三届国际编程模式语言会议（美国伊利诺伊州蒙蒂塞洛，1996）、第一届欧洲编程模式语言会议（德国巴伐利亚州伊尔塞，1996）以及 OOPSLA '96 电信模式研讨会（美国加利福尼亚州圣何塞，1996）精选论文的图书）





- [PLoPD4] N. Harrison, B. Foote, H. Rohnert. (eds.): 程序设计模式语言 4. Addison-Wesley, 1999 (一本收录第四和第五届程序设计模式语言国际会议（美国伊利诺伊州蒙蒂塞洛，1997年和1998年）以及第二和第三届欧洲程序设计模式语言会议（德国巴伐利亚州伊尔塞，1997年和1998年）精选论文的书)

- [POSA1] F. Buschmann, R. Meunier, H. Rohnert, P. Sommerlad, M. Stal: 面向模式的软件架构——模式体系. John Wiley & Sons, 1996

- [POSIX95] 信息技术——可移植操作系统接口 (POSIX)——第1部分：系统应用程序接口 (API) [C语言], 1995

- [PPP00] 教学模式项目, http://www.lifia.info.unlp.edu.ar/ppp/, 2000

- [PPR] 波特兰模式库, http://www.c2.com

- [PR90] D.L. Presotto, D.M. Ritchie: 第九版UNIX系统中的进程间通信. UNIX研究系统论文集，第十版，第2卷，第8期，第523–530页，1990

- [PQ00] V. N. Padmanabhan, L. Qiu: 忙碌网站的内容与访问动态：发现与解释. ACM SIGCOMM会议论文集，瑞典斯德哥尔摩，2000年8月/9月

- [Pree95] W. Pree: 面向对象软件开发的设计模式. Addison-Wesley, 1995

- [Preiss98] B.R. Preiss: C++中的面向对象设计模式数据结构与算法. John Wiley & Sons, 1998

- [Pro99] J. Prosise: 使用MFC编程Windows，第2版. Microsoft Press, 1999

- [PRS+99] I. Pyarali, C. O’Ryan, D.C. Schmidt, N. Wang, V. Kachroo, A. Gokhale: 将优化模式应用于实时ORB的设计. 第5届面向对象技术与系统会议论文集，美国加利福尼亚州圣地亚哥，USENIX, 1999

- [PRS00] I. Pyarali, C. O’Ryan, D.C. Schmidt: 分布式对象计算中间件高效、可预测、可扩展和灵活调度机制的模式语言. 面向对象实时分布式计算国际研讨会 (ISORC) 论文集，IEEE/IFIP 美国加利福尼亚州纽波特比奇，2000年3月

- [Pry99] N. Pryce: 抽象会议，收录于 [PLoP94], 1999

- [PSJ00] D.C. Petriu, C. Shousha, A. Jalinpukar: 基于架构的性能分析在电信系统中的应用，已被IEEE软件工程事务录用发表，软件与性能专刊，2000

- [PSK+97] G. Parulkar, D.C. Schmidt, E. Kraemer, J. Turner, A. Kantawala: 千兆网络监控、可视化与控制架构. IEEE网络杂志 第11卷，1997年9月

- [PUPT97] L. Prechelt, B. Unger, M. Philippsen, W.F. Tichy: 程序维护期间评估设计模式信息有用性的两项控制实验. 经验软件工程——国际期刊，1997年12月

- [Rago93] S. Rago: UNIX系统V网络编程. Addison-Wesley, 1993

- [RBGM00] D. Riehle, R. Bruderemann, T. Gross, K.U. Mätzl: 对象传输服务的模式密度与角色建模. ACM计算机调查，2000年3月

- [RBPEL91] J. Rumbaugh, M. Blaha, W. Premerlani, F. Eddy, W. Lorensen: 面向对象建模与设计. Prentice Hall, 1991

- [RBV99] M. Robinson, K. Brown, P.A. Vorobiev: Swing. Manning Publications Company, 1999

- [Ree92] T. Reenskaug: 中级Smalltalk：实用设计与实现，教程，TOOLS Europe 92，德国多特蒙德，1992

- [RG98] D. Riehle, T. Gross: 基于角色模型的框架设计与集成. 1998年面向对象程序设计系统、语言与应用会议 (OOPSLA '98) 论文集，第117-133页，ACM出版社，1998

- [Ric97] J. Richter: Windows高级编程，第3版. Microsoft Press, 1997

- [Rie96] D. Riehle: 事件通知模式——将隐式调用与面向对象相结合. 面向对象系统理论与实践 第2卷 第1期，第43-52页，John Wiley & Sons, 1996

- [Rie97] D. Riehle: 组合设计模式. 1997年面向对象程序设计系统、语言与应用会议 (OOPSLA '97) 论文集，ACM出版社，1997

- [Ris98] L. Rising (ed.): 模式手册. SIGS Publications, 剑桥大学出版社, 1998

- [Ris00a] L. Rising: 2000年模式年鉴. Addison-Wesley, 2000

- [Ris00b] L. Rising: 通信软件中的设计模式. 剑桥大学出版社, 2000

- [Rit84] D. Ritchie: 流式输入输出系统. AT&T贝尔实验室技术期刊 第63卷，第311-324页，1984年10月

- [RKF92] W. Rosenberry, D. Kenney, G. Fischer: 理解DCE. O'Reilly and Associates, Inc., 1992

- [RKSOP00] C. O'Ryan, F. Kuhns, Douglas C. Schmidt, O. Othman, J. Parsons: 实时分布式对象计算中间件可插拔协议框架的设计与性能. J. Svendek, G. Coulson (eds): Middleware 2000，IFIP/ACM分布式系统平台国际会议论文集，2000. ACM/IFIP，计算机科学讲座丛书，Springer, 2000

- [RSB+97] D. Riehle, W. Siberksi, B. Bäumer, D. Megert, B. Fletcher: 序列化器，收录于 [PLoPD3], 1997

- [San98] R.E. Sanders: ODBC 3.5开发者指南. McGraw-Hill数据仓库与数据丛书, 1998

- [SC96] A. Sane, R. Campbell: 资源交换器：低开销并发资源管理的行为模式，收录于 [PLoPD2], 1996

- [SC99] D.C. Schmidt, C. Cleland: 将模式应用于开发可扩展ORB中间件. IEEE通信杂志，设计模式专刊，1999年4月

- [Sch92] D.C. Schmidt: IPC_SAP：面向对象的进程间通信服务接口. C++报告 第4卷，1992年11月/12月

- [Sch94] D.C. Schmidt: 网络守护进程设计维度的领域分析. C++报告，SIGS，第6卷 第3期，第1-12页，1994年3月/4月

- [Sch95] D.C. Schmidt: ACE工具包中轻量级操作系统并发机制的面向对象封装. 技术报告 WUCS-95-31，华盛顿大学，圣路易斯，1995年9月. http://www.cs.wustl.edu/~schmidt/Concurrency.ps.gz

- [Sch96] D.C. Schmidt: 应用层网关设计模式系列. 面向对象系统理论与实践，模式与模式语言专刊，第2卷 第1期，1996

- [Sch97] D.C. Schmidt: 将设计模式与框架应用于开发面向对象通信软件. 编程语言手册，Peter Salus (ed.), MacMillan Computer Publishing, 1997

- [Sch98a] D.C. Schmidt: gPERF：完美哈希函数生成器. C++报告，第10卷 第10期，1998年11月/12月

- [Sch98b] D.C. Schmidt: 多线程CORBA对象请求代理架构评估. ACM通讯，CORBA专刊，Krishan Seetharaman (ed.), 第41卷 第10期，ACM, 1998年10月

- [Sch99] D.C. Schmidt: 使用模式与框架开发面向对象软件. 华盛顿大学圣路易斯分校，课程编号 CS 242，华盛顿大学，圣路易斯，1999, http://www.cs.wustl.edu/~schmidt/courses.html

- [SchSt95] D.C. Schmidt, P. Stephenson: 使用设计模式跨多样化操作系统平台演进系统软件的经验，收录于 [ECOOP95], 1995

- [SchSu93] D.C. Schmidt, T. Suda: 高性能通信系统的传输系统架构服务. IEEE选区通信杂志 第11卷 第4期，第489-506页，IEEE, 1993年5月

- [SchSu94] D.C. Schmidt, T. Suda: 动态配置可扩展分布式通信系统的面向对象框架. IEEE/BCS分布式系统工程杂志 第2卷，第280-293页，1994年12月

- [SchSu95] D.C. Schmidt, T. Suda: 并行基于消息的进程架构性能测量. 计算机通信会议 (INFOCOM) 论文集，第624-633页，IEEE, 1995年4月

- [SeSch70] A. Seidmann, A. Schwarzenegger: 纽约的大力神. RAF Industries, 1970

- [SFJ96] D.C. Schmidt, M. Fayad, R.E. Johnson: 软件模式. ACM通讯 (CACM) 第39卷 第10期，第36-39页，1996

- [SG96] M. Shaw, D. Garlan: 软件架构——新兴学科的视角. Prentice Hall, 1996





- [SGWSM94] B. Selic, G. Gullekson, P.T. Ward, B. Selic, J. McGee: *实时面向对象建模*, John Wiley & Sons, 1994

- [Shap93] M. Shapiro: *细粒度分布式对象的灵活绑定*, INRIA, Rapport de Recherche INRIA 2007, August 1993

- [SHS95] D.C. Schmidt, T.H. Harrison, E. Al-Shaer, *面向高速网络编程的面向对象组件*, Proceedings of the 1st Conference for Object Technologies and Systems, USENIX, Monterey, CA, June 1995

- [SKT96] J.D. Salehi, J.F. Kurose, D. Towsley: *多处理器网络中基于亲和性调度的有效性*, IEEE INFOCOM, IEEE Computer Society Press, March 1996

- [SM88] S. Shlaer, S.J. Mellor: *面向对象系统分析 – 用数据建模世界*, Yourdon Press, Prentice Hall, 1988

- [SMB96] F. Shull, W. Melo, V. Basili: *从面向对象软件系统中发现设计模式的归纳方法*, University of Maryland CS-TR-3597, 1996

- [SLM98] D.C. Schmidt, D.L. Levine, S. Mungee: *实时对象请求代理的设计与性能*, Computer Communications, vol. 21, no. 4, pp. 294–324, Elsevier, April 1998

- [SMFG00] D.C. Schmidt, S. Mungee, S. Flores-Gaitan, A. Gokhale: *用于减少实时对象请求代理中优先级反转和非确定性的软件架构*, Journal of Real-Time Systems, special issue on Real-Time Computing in the Age of the Web and the Internet, Ed.: A. Stoyen, Kluwer, 2000

- [Sol98] D.A. Solomon: *Windows NT内部*, 2nd Edition, Microsoft Press, 1998

- [Som97] P. Sommerlad: *管理器*, in [PLoD3], 1997

- [SPM98] A. R. Silva, J.D. Pereira, J.A. Marques: *对象恢复*, in [PLoD3], 1998

- [SPM99] A. R. Silva, J.D. Pereira, J.A. Marques: *对象同步器*, in [PLoD4], 1998

- [SRPKB00] D.C. Schmidt, C. O'Ryan, I. Pyarali, M. Kircher, and F. Buschmann, *领导者/追随者：高效多线程事件解复用与分发的设计模式*, Proceedings of the 7th Pattern Language of Programming Conference, PLoP, Allerton Park, Illinois, USA, August 2000

- [SRZ99] M. Schütze, J.P. Riegel, G. Zimmermann: PSiGene – 用于构建仿真的基于模式的组件生成器. Theory and Practice of Object Systems (TAPOS), vol. 5, no. 2, 1999

- [SS99] D. Sheresh, B. Sheresh: 理解目录服务, New Riders Publishing. 1999

- [Stal00] M. Stal: 激活器设计模式, http://www.posa.uci.edu/, 2000

- [Ste93] W.R. Stevens: TCP/IP 详解, 卷 1, Addison-Wesley, 1993

- [Ste96] W.R. Stevens: TCP/IP 详解, 卷 3, Addison-Wesley, 1996

- [Ste98] W.R. Stevens: UNIX 网络编程, 卷 1: 网络 API: 套接字和 XTI, 第 2 版, Prentice Hall, 1998

- [Ste99] W.R. Stevens: UNIX 网络编程, 卷 2: 进程间通信, 第 2 版, Prentice Hall, 1999

- [Str97] B. Stroustrup: C++ 程序设计语言, 第 3 版, Addison-Wesley, 1997

- [Sun88] Sun Microsystems: 远程过程调用协议规范, Sun Microsystems, Inc., RFC-1057, June 1988

- [Sun99a] Sun Microsystems: Jini 架构规范 (AR), Version 1.0.1, http://www.sun.com/jini/specs/jini101.html, November 1999

- [Sun99b] Sun Microsystems: Jini 分布式事件规范 (EV), Version 1.0.1, http://www.sun.com/jini/specs/event101.html, November 1999

- [Sun00a] Sun Microsystems: Java 2 平台, 标准版文档, http://java.sun.com/products/jdk/1.3/docs/index.html, May 2000

- [Sun00b] Sun Microsystems: Java 2 平台, Sun 社区源代码许可, http://www.sun.com/software/communitysource/java2/, May 2000

- [SV96a] D.C. Schmidt, S. Vinoski: 比较多线程 CORBA 服务器的替代编程技术: 每请求一个线程, C++ Report, vol. 8, no. 2, February 1996

- [SV96b] D.C. Schmidt, S. Vinoski: 比较多线程 CORBA 服务器的替代编程技术: 线程池, C++ Report, vol. 8, no. 4, February 1996

- [SV96c] D.C. Schmidt, S. Vinoski: 比较多线程 CORBA 服务器的替代编程技术: 每对象一个线程, C++ Report, vol. 8, no. 7, July 1996

- [SV98a] D.C. Schmidt, S. Vinoski: 使用可移植对象适配器处理瞬态和持久 CORBA 对象, C++ Report, vol. 10, no. 4, April 1998

- [SV98b] D.C. Schmidt, S. Vinoski: CORBA 消息传递简介, C++ Report, vol. 10, November/December 1998

- [SW94] W.R. Stevens, G. R. Wright: TCP/IP 详解, 卷 2, Addison-Wesley, 1994

- [Tan92] A.S. Tanenbaum: 现代操作系统, Prentice Hall, 1992

- [Tan95] A.S. Tanenbaum: 分布式操作系统, Prentice Hall, 1995

- [Tichy98] W.F. Tichy: 通用设计模式目录, Proceedings of the 23rd conference on the Technology of Object-Oriented Languages and Systems (TOOLS 23), IEEE Computer Society, 1998

- [TM00] W.F. Tichy, M. Müller: 软件工程选章, Universität Karlsruhe, LV no. 24646, Universität Karlsruhe, 2000

- [ToSi89] C. Tomlinson, V. Singh: 基于启用集的继承与同步, OOPSLA '89 Conference Proceedings, pp. 103-112, October 1989

- [Tow99] D. Towell: 显示维护: 一种模式语言, in [PLoPD4], 1999

- [U2] U2: 比真实之物更好, Island Records Ltd., 1991

- [VaLa97] G. Varghese, T. Lauck: 哈希和分层定时轮: 高效实现定时设施的数据结构, IEEE Transactions on Networking, December 1997

- [Vin98] S. Vinoski: CORBA 3.0 的新特性, Communications of the ACM, vol. 41, no. 10, pp. 44-52, October 1998

- [Vliss98a] J. Vlissides: 模式孵化 – 设计模式应用. Addison-Wesley, 1998

- [Vliss98b] J. Vlissides: 组合设计模式（它们不是你想的那样）, C++ Report, June 1998

- [Vliss98c] J. Vlissides: 可插拔工厂, 第 1 部分, C++ Report, November/December 1998

- [Wal00] E. Wallingford: 基础模式主页, http://www.cs.uni.edu/~wallingf/patterns/elementary/. 2000

- [WHO91] W. Wilson Ho, R.A. Olsson: 一种真正的动态链接方法. Software: Practice and Experience, vol. 21, no. 4, pp. 375-390, April 1991

- [WRW96] A. Wollrath, R. Riggs, and J. Waldo: Java 系统的分布式对象模型. In Proceedings of the 1996 USENIX Conference on Object-Oriented Technologies (COOTS), Toronto, Canada, 1996

- [WS95] G. R. Wright, W.R. Stevens: TCP/IP 详解, 卷 2, Addison-Wesley, 1995

- [W3C98] W3C HTTP-NG Working Group: W3C HTTP-NG 协议, www.w3.org/Protocols/HTTP-NG, 1998

- [YB99] J. Yoder, J. Barcalow: 启用应用程序安全性的架构模式, in [PLoPD4], 1999

- [ZBS97] J. A. Zinky, D.E. Bakken, R. Schantz: CORBA 对象服务质量的架构支持, Theory and Practice of Object Systems, vol. 3, no. 1, John Wiley & Sons, 1997

- [Zweig90] J.M. Zweig: 导管: C++ 中的通信抽象, Proceedings of the 2nd USENIX C++ Conference, pp. 191-203, USENIX Association, April 1990

## 本页故意留空

# 模式索引

| 模式 | 页码 |
|---------|-------|
| 抽象工厂 | 161, 521 |
| 抽象会话 | 521, 525 |
| 接受器-连接器 | xxvii, 16, 30, 44, 53, 63, 96, 105, 175, 177, 183, 197, 199, 211, 243, 244, **285-322**, 507, 509, 513, 514, 515, 521, 525 |
| 激活器 | 45, 525 |
| 主动解复用 | 261 |
| 主动对象 | xxvii, 19, 44, 93, 105, 158, 206, 212, 213, 254, 259, 298, 311, 365, 366, 367, **369-398**, 399, 400, 411, 420, 422, 434, 440, 442, 444, 473, 504, 507, 509, 512, 515, 516, 572, 521, 525 |
| 适配器 | 18, 41, 49, 73, 74, 156, 187, 227, 234, 240, 268, 310, 339, 521 |
| 异步完成令牌 | 16, 175, 177, 232, 239, 240, 252, **261-284**, 439, 513, 517, 525 |
| 烘焙 | 324, 415, 525 |
| 桥接 | 41, 49, 55, 72, 73, 77, 156, 189, 191, 232, 236, 237, 341, 521 |
| 代理 | 109, 170, 173, 393, 398, 520, 521, 525 |
| 责任链 | 127, 138, 213, 259 |
| 客户端-分发器-服务器 | 322, 525 |
| 代码锁定 | 324, 422, 525 |
| 命令 | 207, 249, 268, 378, 397, 521 |
| 命令处理器 | 249, 381, 394, 397, 521, 525 |
| 组件配置器 | 13, 39, 43, 44, **75-107**, 132, 360, 514, 515, 523, 524, 525 |
| 并发对象 | 369 |
| 配置 | 107 |
| 受控反应器 | 473 |
| 计数指针 | 152, 385 |
| 数据锁定 | 324, 525 |
| 数据所有权 | 504 |
| 装饰器 | 49, 73, 74, 351, 463, 500, 521 |
| 委托者 | 131 |





- 分发器 179
- 文档-视图 70
- 双重检查锁定优化 21, 323, 324, 353-363, 496, 498, 502, 518, 519, 523, 524, 525
- 事件通知 177, 525
- 驱逐器 45, 525
- 执行周围对象 325, 332
- 扩展接口 13, 43, 44, 45, 64, 128, 141-174, 389, 417, 493, 497, 504, 514, 516, 517, 518, 522, 523, 524, 525
- 扩展对象 169, 173, 174
- 外观模式 49, 73, 85, 349, 521
- 工厂方法模式 41, 160, 200, 301, 305, 521
- 转发器-接收器 521, 525
- 陈旧前新工作 252, 464
- 保护性暂停 324, 409, 419, 525
- 半对象加协议 45, 170, 274, 311, 521, 525
- 半异步/半同步 439
- 半同步/半异步 xxviii, 19, 31, 33, 34, 36, 38, 41, 93, 206, 212, 213, 216, 259, 365, 366, 367, 397, 423-445, 448, 472, 473, 511, 521, 525
- 半同步/半反应式 440, 444, 445, 448, 449, 450, 471, 472, 512, 521
- 半同步/半同步 439
- 钩子方法 189, 231, 521
- 拦截器 13, 43, 44, 45, 109-140, 514, 515, 520, 521, 523, 524, 525
- 解释器模式 88
- 迭代器模式 41, 127, 379, 521
- 分层 74, 119, 138, 425, 426, 445, 521, 525
- 惰性求值 363
- 领导者/追随者 xxviii, 19, 34, 38, 41, 58, 93, 206, 213, 216, 259, 298, 365, 366, 367, 434, 440, 441, 444, 447-474, 512, 525, 526, 535
- 定位器 45, 525
- 魔法 Cookie 261
- 管理器 84, 124, 161, 163, 193, 269, 270, 458, 468, 521
- 管理器-代理 525
- 主从 367, 525
- 中介者模式 399, 430, 521

- 备忘录模式 95, 284, 521
- 微内核 525
- 模型-视图-控制器 141
- 监视器对象 19, 33, 36, 44, 53, 58, 59, 93, 158, 311, 349, 352, 365, 366, 367, 376, 380, 396, 397, **399-422**, 434, 440, 443, 448, 461, 507, 509, 512, 515, 516, 517, 525
- 通知器 179
- 空对象模式 521
- 对象生命周期管理器 45, 269, 356, 525
- 对象同步器 324, 521, 525
- 对象构造即资源获取 523
- 观察者模式 91, 124, 126, 139, 177, 213, 259, 521, 525
- 管道和过滤器 139, 397, 445, 521, 525
- 前置器 xxvi, 16, 37, 41, 44, 93, 175, 176, 177, 213, **215-260**, 267, 271, 279, 280, 298, 432, 435, 439, 444, 449, 459, 473, 512, 513, 525, 537
- 生产者-消费者 367, 397, 525
- 代理模式 41, 45, 131, 139, 154, 169, 172, 173, 267, 349, 371, 386, 413, 480, 492, 521, 525
- 发布-订阅 139, 177, 213, 259, 262, 525
- 反应器模式 xxvi, xxviii, 16, 30, 37, 41, 44, 83, 93, 96, 105, 140, 175, 176, **179-214**, 215, 216, 243, 254, 259, 262, 267, 272, 298, 299, 311, 397, 440, 441, 444, 447, 459, 460, 463, 465, 473, 475, 507, 509, 512, 522, 524, 525, 537, 558
- 读写器锁定 324, 525
- 反射 111, 140, 152, 521
- 远程操作 525
- 调度器 367, 525
- 作用域锁定 21, 40, 158, 205, 323, 324, **325-332**, 335, 336, 337, 354, 356, 419, 435, 477, 498, 519, 523, 524, 525
- 序列化器 525
- 服务配置器 75, 107
- 单例模式 40, 63, 85, 125, 160, 163, 189, 195, 236, 242, 272, 299, 353, 355, 357, 434, 504, 521
- 特定通知 525
- 状态模式 21, 40, 41, 44, 53, 58, 67, 158, 205, 323, 40
- 策略化锁定 **333-343**, 345, 346, 352, 416, 420, 435, 498, 513, 514, 518, 519, 525
- 策略模式 41, 77, 127, 130, 258, 324, 336, 384, 521

- 模板方法模式 41, 55, 138, 189, 231, 301, 304, 306, 308, 312, 521
- 线程安全外观 349
- 线程安全接口 21, 40, 158, 231, 323, 324, 331, 339, **345-352**, 407, 411, 417, 420, 435, 500, 516, 518, 525
- 线程安全包装器外观 349
- 线程特定存储 19, 53, 66, 360, 365, 367, 467, 471, **475-504**, 517, 518, 525, 526
- 两阶段终止 367, 525
- 包装器外观 xxvi, 13, 18, 28, 43, 44, **47-74**, 151, 196, 197, 202, 232, 233, 235, 243, 298, 301, 303, 312, 313, 315, 317, 318, 325, 328, 339, 349, 382, 388, 393, 410, 414, 459, 477, 492, 499, 502, 513, 514, 515, 517, 522, 523, 524, 525, 526

# Index

### A

- 抽象组件 545
- 抽象 52, 57, 64, 70, 73, 107, 117, 503
    - 膨胀 72
    - 内聚性 53
    - 层级 138
    - 重写 72
- 接收器 63, 97, 197, 211, 243, 287, 290, 298, 321, 507, 509, 513-515
    - 行为 293-296
    - 定制 301, 303
        - 使用参数化类型 301, 304, 312
        - 使用多态 301, 304, 312
    - 删除 305
    - 工厂 289
    - 实现 303
    - 初始化 303
    - 实例化 292, 311
    - 接口 288, 300, 304
    - 连接完成方法 289
    - 连接初始化方法 289, 293, 300
    - 钩子方法 301, 304, 312
    - 模板方法 301, 304, 312
    - 分发器通知 291, 293
    - 与分发器注册 291, 293, 303
    - 结构 289
- ACE（参见 ADAPTIVE 通信环境）
- ACT（参见 异步完成令牌）

- 激活列表 371, 373, 378, 381, 392, 393, 400, 440, 516
    - 行为 374
    - 实现 379
    - 迭代器 379
    - 监控 375
    - 状态 372
    - 结构 372
- 主动多路分解 269
- 活动对象 371, 422, 545
    - 分布式 393
    - 线程池 254, 393, 394, 440, 443
- Ada 57, 73, 83, 322
    - 适配器 73
    - 适配器 187
- ADAPTIVE 通信环境 xvi, 18, 28, 70, 86, 89, 104, 209, 255, 303, 312, 320, 330, 342, 349, 360, 394, 419, 441, 470, 502, 520
- 可负担性 5, 6
- 敏捷性 5
- 算法 41
    - 家族 41
    - 骨架 138
    - 变体 138
- 算法模式 531
- 阿米巴 439
- 分析模式 528
- 反模式 529
- API（参见 应用程序编程接口）
- 应用程序（参见 软件系统）

- 应用领域 150, 538, 549
- 会计 535
- 航空航天控制 xiii, 538
- 航空电子任务计算 423, 534
- 计费 535
- 呼叫中心管理 210, 394
- 企业财务 528
- 数据通信 xiii
- 数据库搜索引擎 24
- 电子商务 261, 273, 538
- 金融服务 xiii
- 医疗保健 528
- 家庭自动化 535
- 工业过程自动化 xiii, 44, 70, 534
- 信息提供 535
- 库存 535
- 医疗诊断 xiii, 535
- 医学影像 24, 210, 281, 394, 538
- 移动代理 535
- 网络管理 532
- 办公自动化 535
- 在线银行 535
- 工资单 535
- 个人助理 535
- 科学计算 xiii
- 模拟 535
- 电信 xiii, xiv, 141, 168, 423, 529, 535
- 远程放射学 535
- 事务处理 44, 447, 466
- 普适计算 535
- 视频 535

- 应用程序框架 xiv, 19, 45, 70, 107, 109, 110, 112, 119, 123, 133, 136, 141, 209, 394, 444, 508, 514, 528, 532, 534, 546, 550
    - 架构 138
    - 行为 111, 115, 117, 121, 514
    - 黑盒 110, 394
    - 阻塞 137
    - 基于组件 394
    - 行为控制 118, 121, 128, 136, 138, 140
    - 演化 45, 110
    - 功能性 110
- 应用程序框架（续）
    - 接口 111
    - 内省 118, 121, 128, 140
    - 轻量级 138
    - 服务集成 110, 111, 139
    - 服务注册 111
    - 状态 111, 121, 514
    - 状态转换 118, 138

- 应用程序编程接口 xiv, 3, 8, 9, 16, 18, 47, 57, 72, 73, 232, 349, 432, 456, 491, 517, 546
    - 数据 28, 51, 517
    - 封装 27, 28
    - 用于网络编程 458
    - 函数 28, 51, 517
    - 基于函数 50
    - 低级 47, 53, 71, 74
    - 非面向对象 28, 44, 47, 49, 51, 74
    - 平台特定 49, 55, 69
    - 之间的关系 53

- 应用程序服务器 110, 112, 132
- 应用程序服务（参见 服务）
- AQua 135

- 架构模式 xxvi, 5, 440, 506, 508, 510, 525, 537, 546
- 架构风格 508
- 面向切面编程 136, 420
- 关联数组 546
- 异步完成令牌 232, 237, 252, 264, 282, 283, 517
    - 行为 266
    - 链 277
    - 集合 265
    - 完成处理器标识信息 265
    - 创建 245, 264, 266, 270
    - 多路分解 267, 268
    - 实现 267-273
    - 接口 268
    - 钩子方法 268, 271
    - 位置 269
    - 有意义的 267
    - 非不透明 279
    - 不透明 267





### 异步完成令牌（续）
- 传递 266, 267, 270
- 显式 270
- 隐式 270
- 搭便车 252
- 232, 265 内的信息处理
- 释放 269, 270, 283
- 表示 267
  - 基于索引 268, 269
  - 基于对象引用 268
  - 基于指针 267
- 结果 271
- 结构 265
- 用法 270

### 异步事件分复用器 218, 221, 224, 233, 236, 239, 245, 513
- 并发 252
- 分复用策略 238
  - FIFO 分复用 238
  - 选择性分复用 238
- 已选 237
- 共享 252
- 类型 233
- ao_suspend() 237
- GetQueuedCompletionStatus() 38, 221, 237
- WaitForMultipleObjects() 237

### 异步操作 36, 37, 177, 216, 217, 221, 226, 232, 251, 259, 261, 264, 513, 517
- 行为 223, 266
- 取消 227, 265, 258
- 完成 36, 176, 213, 215, 218, 219, 224, 227, 233, 235, 236, 239, 245, 252, 254, 259, 263, 264, 265, 266, 271, 284, 517
- 上下文 263
- 控制 258
- 标识 227, 252
- 接口 232-235
- 调用 36, 217, 218, 222, 223, 225, 227, 229, 231, 232, 235, 239, 245, 254, 263, 264, 270, 277
- 参数 232
- 优先级 258
- 232 内的信息处理

### 异步操作（续）
- 处理 222, 223, 235, 254, 266
- 结果 37, 217, 219, 224, 227, 228, 264, 265, 517
- 结果类型 277
- 调度 258
- 结构 218

### 异步操作处理器 177, 218, 220, 223, 232, 237, 239, 252, 257, 258, 259, 432, 513
- 235 内的 ACT 管理
- 模拟 254
- 实现 231-235
- 239 内的信息处理

### 异步过程调用 252

### 异步传输模式 9

### 异步性 38

### 审计 109

### 身份验证 12, 269, 283

### 授权 12

### 可用性 76

### B

### 巴科斯-纳尔范式 546

### 带宽 8, 263, 546

### 基线架构 506, 525

### BNF（参见 巴科斯-纳尔范式）

### Booch 组件 330, 342

### 广播 11

### 代理 398

### 总线 546

### 忙等 33, 546

### C

### C xii, 10, 11, 28, 47, 50, 53, 56, 57, 66, 70, 72, 83, 151, 171, 173, 209, 331, 363, 476, 484, 491

### C++ xiii, xvii, xxi, xl, 50, 55, 57, 65, 72, 84, 151, 156, 169, 171, 173, 323, 322, 324, 325, 327, 331, 351, 353, 385, 417, 484, 519, 523
- 赋值运算符 57
- break 语句 327
- 编译器 332, 356, 493
- 构造函数 62, 327, 519
- continue 语句 327
- 拷贝构造函数 57
- 析构函数 62, 69, 327, 328, 519
- 异常 58, 327, 328
- goto 语句 327
- 内联 72
- 链接器 356
- operator-> 493
- 指针 267
- 私有方法 347
- 保护方法 347
- 公有方法 347
- return 语句 327
- 标准模板库 84, 97, 308
- 静态对象 356
- 模板 358, 416, 503, 561
- 易失性数据 358

### 缓存 6, 546
- 亲和性 252, 464, 471, 546
- 一致性 358, 361, 449, 450
- 刷新 361
- 类型 552
  - 数据缓存 552
  - 指令缓存 552
- 更新 34

### 缓存 7, 25, 358
- 优化 361
- 策略 25
  - 最不经常使用 25, 27, 39
  - 最近最少使用 25, 27, 39

### 呼叫中心管理 320

### 回调 14, 111, 272, 397, 514
- 传递 272
  - 异步 272
  - 同步 272
  - 通过中断 272
  - 通过信号处理程序 272

### CCM（参见 CORBA 组件模型）

### 集中化 342, 443

### 变更传播 139

### 柴郡猫 xxv

### 选择 442

### Chorus COOL 470

### 类 xxix, 40, 51, 52, 53, 71, 173, 349, 517, 547
- 抽象类 539, 545
- 具体类 497
- 构造函数 49
- 析构函数 49
- 实例 28, 44, 47, 57, 73, 407, 517
- 嵌套类 147, 155
- 私有方法 57
- 类之间的关系 73
- 子类 71, 299, 339, 376, 378, 420, 560
- 父类 71, 187, 335, 376, 560

### 类-职责-协作者卡 548, 563

### 客户端 15, 75, 110, 139, 141, 146, 148, 165, 171, 173, 176, 179, 263, 264, 286, 288, 299, 366, 370, 374, 384, 897, 447, 469, 547
- 异步 16
- 角色 16
- 同步 16
- 瘦客户端 6

### 闭包 547

### 内聚性 28, 44, 47, 51, 54, 71, 72, 73, 517

### 协作者 547

### 共置 76, 94, 547

### COM（参见 Microsoft 组件对象模型）

### 命令行 86

### 命令处理器 397

### 现成商业产品 535

### 组件 2
- 中间件 18
- 软件系统请求 535
- 公共对象请求代理架构
  - (参见 CORBA)

### 共性 54

### 通信 525
- 开销 76, 263
- 对等 112
- 协议 9, 286, 287
- 角色 286
- 服务 109

### COMPAQ Alpha 361

### 兼容性 50

### 比较器 50, 52, 58, 72, 107
- 用于 48 的条件编译指令
- 缺陷 47
- 特性 47
- 212 内的词法分析器
- 局限性 72
- 优化 358
- 212 内的解析器

### 完成事件队列 218, 220, 221-224, 233, 235, 239, 271, 513
- 220 内的事件缓冲
- 插入到 224, 245, 271 的事件
- 从 224, 245, 271 移除事件
- 管理 232
- 选择 237
- 类型 239
- Win32 完成端口 239

### 完成处理程序 37, 176, 177, 217, 220, 226, 235, 239, 259, 262, 264, 265, 267, 271, 282, 432, 513, 517
- 行为 223, 266
- 分派目标 228
- 函数 228
- 对象 228
- 218, 219, 225, 227, 228, 231, 242, 245, 251, 253, 264, 265, 266, 272 内的事件处理
  - 异步 251
  - 同步 251
- 标识 227, 264, 265

### 完成处理程序（续）
- 接口 219, 227-231
- 钩子方法 177, 219, 221, 224, 227, 230, 236, 237, 240, 271
  - 多方法 230
  - 单方法 228, 244
- 生命周期 268
- 管理 232
- 结果 225
- 序列化 242
- 共享 252
- 结构 219
- 子类化 243
- 表 268, 269

### 复杂性 2, 11, 18, 38, 44, 107, 117, 137, 181, 207, 212, 217, 258, 322, 395, 425, 443, 444, 473
- 偶然性 2, 8, 10, 18, 459
- 实现 472
- 固有 2, 8, 19, 367
- 物理 50
- 结构 503

### 组件 4, 9, 19, 39, 44, 70, 75, 78, 132, 141, 150, 160, 172, 173, 210, 217, 222, 256, 334, 346, 514, 515, 517, 518, 523, 526, 547
- 访问 43, 83, 143, 144, 146, 172, 394
  - 通过 IPC 94
  - 通过名称 49, 95
  - 通过指针 94, 95
- 并发 179
- 本地 143
- 远程 143
- 管理 78, 79, 105
- 架构 143
- 作为联邦单元 40, 78
- 行为 79, 148
- 内聚性 51
- 组成 165, 172
- 并发策略 92, 106, 158
- 配置机制 91
- 动态 8, 12, 27, 39, 77, 85, 106
  - 健壮 91
- 静态 8, 27, 75, 85, 106

### 组件（标准）
- 配置 8, 12, 40, 44, 75, 77, 78, 79, 80, 81, 85, 91, 95, 106, 335, 515, 523
- 配置点 90
- 配置策略 13
- 收集 77, 94, 99
- 分布式 90, 77, 94, 101, 143
- 在带内 13
- 按需 13
- 在带外 90
- 配置协议 91
- 连通性 12
- 控制接口 82–83, 105, 106, 107
  - 基于继承 83, 92, 104
  - 基于消息传递 83, 92, 103
- 控制 40, 78, 79, 84
  - 激活 133
  - 终结 82
  - 标识 165
  - 初始化 82
  - 生命周期 82, 145, 161
  - 钝化 133
  - 恢复 77, 78, 79, 81, 82, 86, 91, 515
  - 挂起 77, 78, 79, 81, 82, 86, 91, 515
  - 终止 77, 78, 81, 86, 91, 515
- 控制状态 83, 84, 152
- 之间的协作 139, 369
- 损坏 93
- 耦合 77
- 定制 342
- 声明 337
- 151 内的错误处理
- 演化 44, 45, 51, 76, 77, 106, 142, 143, 144, 173, 342
- 交换 76, 101
- 工厂 517
- 家族 333, 334
- 功能 45, 141, 144, 150, 165, 334, 517
- 实现 44, 75, 76, 78, 79, 106, 142, 143, 144, 148, 155–160, 170, 173, 335, 337, 339, 515
  - 实现策略 155
    - 多重继承 155
    - 嵌套类 155
    - 分离接口类 156
- 不兼容性 10
- 初始化 77, 78, 79, 80, 86, 91, 107, 146, 355, 515
- 实例化 133, 144, 146, 148, 160, 517
- 接口 12, 44, 78, 79, 107, 141, 142, 143, 144, 173, 174, 335, 337, 515, 517, 518
  - 膨胀 45, 141, 143, 517
  - 构造函数 337
  - 实现方法 346, 347, 348, 518
  - 接口方法 346, 347, 348, 518
  - 检索 174
  - 位置 86
  - 81, 107, 146 内的处理
  - 之间的关系 147, 504
    - 聚合 504
    - 包含 504
    - 建立 95
    - 法律 147
    - 物理 147
  - 角色 4, 143, 144, 145, 153, 172, 517
  - 自锁死 339, 345
  - 状态 95, 346
  - 结构 79, 144
  - 线程安全性 139, 334, 335, 337, 345, 346, 351
  - 使用策略 161
  - 版本偏差 334

### 组件配置器 78, 97, 98, 132, 135, 515
- 行为 80

### 组件配置指令 86–88
- 处理 88
- 规范 86

### 组件配置机制 88–92

### 组件配置脚本 86





- 组件配置器（续）
  - 88页内的指令解释器
  - 85-92页的实现
  - 85页的接口
  - 80页的结构

- 组件工厂 144, 162, 163, 169, 173
  - 148页的行为
  - 查找器 162, 173
  - 161页的功能

- 组件查找 161
- 组件实例化 161
- 组件生命周期管理 161
- 组件使用策略 161
  - 160-164页的实现
  - 160, 170页的接口
  - 每种组件类型 160
  - 单例 161
  - 146页的结构

- 组件模型 149, 150, 523
  - 领域特定 150
  - 标准 150

- 组件仓库 78, 97, 515
  - 80页的行为
  - 79页内的组件管理
  - 84页的实现
  - 79页的结构

- 组合模式 440
- 复合模式 538
- 简洁性 28, 44, 47, 49, 51, 71, 73, 232, 517
- 具体接受者 292, 299, 301, 311
- 具体完成处理器 222, 245, 257
  - 225页的行为
  - 243页的功能
  - 243页的句柄配置
  - 泛型 243
  - 硬编码 243
  - 243页的实现
  - 243页的状态
  - 219页的结构
  - 243页的类型
  - 接受者 243
  - 连接器 243
  - 服务处理器 243

- 具体组件 78, 515, 547
  - 80页的行为
  - 92页的并发策略
    - 多进程 93
    - 多线程 93
    - 主动式 93
    - 响应式 93
  - 92页的连接建立
  - 92-99页的实现
  - 92页内的处理
  - 79页的结构

- 具体连接器 292, 299, 306, 308, 311
- 具体事件处理器 182, 184, 189, 205, 207, 229, 230, 452, 463, 465
  - 184, 454页的行为
  - 197页的功能
  - 196页的句柄配置
  - 泛型 197
  - 硬编码 196
  - 196页的实现
  - 182, 452页的状态
  - 182, 452页的结构
  - 197页的类型
  - 接受者 197, 211
  - 连接器 197, 211
  - 服务处理器 197, 211
  - 基于时间的 208

- 具体拦截器 111, 123, 124, 125, 127, 138, 514
  - 115页的行为
  - 回调至 113, 126
  - 124页的分发
  - 128页的实现
  - 115页的实例化
  - 115页的接口
  - 与应用框架的注册 113, 115, 127
  - 112页的结构
  - 框架触发 113

- 具体方法请求 372, 377, 378
- 具体服务处理器 292, 299, 300, 301, 306, 311

- 并发 xiv, xvi, xxvi, 5, 8, 10, 16–19, 25, 31, 176, 215, 254, 257, 283, 311, 326, 365, 369, 371, 395, 397, 459, 505, 516, 520, 524, 525, 532, 547
  - 控制 180, 211, 419, 442, 478
  - 机制 16, 401
  - 策略 16, 19, 26, 34, 41, 106, 158, 354, 342, 366, 447, 450, 472, 507, 509, 512, 515

- 并发模式 507, 509
- 并发系统 2, 6–23, 326, 355, 366, 394, 401, 423, 424, 425, 429, 441, 442, 448, 506, 510, 511, 520, 521, 524, 526, 528
- 条件变量 33, 44, 58, 380, 401, 409, 418, 433, 434, 453, 460, 465, 468, 547
  - 58, 409页内的条件表达式
  - 60页的销毁
  - 60页的初始化
  - 59页的通知

- 条件编译 48, 50, 55, 58, 69
- 行为 442
- 可配置性 28, 39, 72, 210
- 配置管理模式 529
- 连接 514, 548
  - 接受者 286
  - 建立 7, 92, 133, 177, 197, 199, 210, 243, 285, 286, 287, 294, 321, 322, 514
  - 主动 63, 286, 288, 290, 295, 296, 299, 306, 322, 515, 545
  - 异步 287, 290, 291, 294, 296, 306, 308, 309, 321, 322
  - 完成 290, 295, 296, 308
  - 发起 295, 296, 306, 515
  - 被动 62, 286, 287, 289, 293, 299, 300, 301, 304, 322, 515, 556
  - 挂起 11, 296, 306, 308
  - 同步 290, 291, 294, 295, 308, 309, 322
  - 握手 322
  - 发起者 286
  - 管理 27, 29, 30, 109, 520, 522

- 连接（续）
  - 286页的角色
  - 主动 294
  - 被动 293
  - 133页的终止
  - 177页的拓扑

- 连接器 63, 197, 211, 243, 287, 290, 298, 303, 321, 507, 509, 513, 514, 515
  - 293–296页的行为
  - 290页的阻塞
  - 306页的定制
    - 使用参数化类型 306, 312
    - 使用多态 306, 312
  - 工厂 290
  - 308页的实现
  - 292, 311页的实例化
  - 306, 308页的接口
  - 连接完成方法 290, 296, 306, 308, 309
  - 连接发起方法 290
  - 钩子方法 306, 308, 312
  - 模板方法 306, 308, 312
  - 调度器通知 291, 296
  - 与调度器注册 291, 296
  - 306, 308, 309页内的服务处理器管理
  - 290页的结构

- 消费者 32, 59, 369, 386, 399, 413, 445
- 容器 84, 116, 124, 133, 165, 468, 548
- 上下文对象 110, 112, 126, 136, 138, 139, 140, 514
  - 116页的行为
  - 123页的创建
  - 123页的删除
  - 事件特定 116
  - 121–123页的实现
  - 113, 122, 140页的接口
    - 接受者方法 113, 121
    - 修改器方法 114, 121
  - 传递 123, 126, 127
  - 每个事件 123, 124
  - 每个注册 123
  - 121页的语义
  - 113页的结构

- 上下文切换 19, 34, 180, 212, 217, 257, 262, 396, 441, 443, 449, 467, 472
- 续延 260, 548
- 契约 145, 517
- 控制器 141
- CORBA xiii, 9, 23, 90, 94, 133, 136, 171, 210, 268, 280, 320, 441, 470, 529, 532, 548
  - 异步方法调用 207
  - CORBA组件模型 12, 132, 149, 150, 171, 523
  - CORBA容错规范 134, 534
  - CORBA命名服务 23
  - CORBA对象引用 268
  - CORBA交易服务 23, 163
  - 事件通知服务 12
  - 容错CORBA规范 22
  - 通用ORB间协议 270
  - IDL映射 156
  - Internet ORB间协议 287, 294
  - 可移植拦截器规范 134
  - Tie适配器 156

- 正确性 19
- 成本效益 6, 7
- COTS（参见商业现成软件）
- 耦合 27, 54, 77
- CPU 548
  - 饥饿 14
- CRC卡（参见类-职责-协作者卡）
- 创造力 5
- 临界区 20, 158, 205, 324, 326, 331, 334, 337, 353-356, 367, 376, 408, 450, 512, 519, 548
  - 进入 326, 328, 331
  - 执行 355, 357, 360
  - 识别 356
  - 离开 326, 328, 331
  - 读端 558
  - 20页的返回路径
  - 范围 327, 328, 329, 331, 332, 356
  - 写端 562

- 定制 5, 342
- 守护进程 549
- 数据 31, 54, 73, 426
  - 访问 370, 478
  - 分配 441
  - 缓冲 31, 232, 426, 430, 432, 443, 471
    - 流控 432, 433
    - 通知 432, 433
    - 排序 432
    - 序列化 432, 433
  - 复制 19, 441, 443
  - 损坏 456, 457
  - 解密 119
  - 封装 52
  - 加密 12, 119
  - 交换 286, 288, 294, 295, 296, 298, 300
  - 操作 52
  - 移动 19, 180, 181, 217, 262, 396, 467, 471
  - 传递 478
  - 处理 31
  - 拉取 438
  - 接收 285
  - 路由 285
  - 发送 285
  - 共享 58, 302
  - 流 139
  - 传输 442
  - 类型 52

- 数据结构 54, 73
  - 创建 55
  - 销毁 55
  - 无类型 71

- 数据结构模式 531
- 数据库 6, 168, 268, 425, 429, 443, 447
  - 编程库 49

- DCE单元目录服务 23
- DCOM（参见Microsoft分布式组件对象模型）
- 死锁 3, 8, 18, 19, 21, 138, 205, 326, 331, 339, 351, 407, 469, 478, 549
- 调试器 3, 8, 136, 212, 396

- 解耦 73, 78, 106, 136, 172, 257
- 反封装 393, 549
- 可靠性 21, 532, 534, 536
- 设计 xiv, 4, 5, 18, 19, 149, 366, 506, 508, 509, 539, 549
  - 方面 138
  - 基于契约 540
  - 复杂性 172
  - 力 72
  - 逻辑 72
  - 方法 530
  - 面向对象 xxviii
  - 基于模式 520, 526
  - 主要 72
  - 原则 56
  - 问题 4
  - 稳定性 149
  - 战略 5
  - 战术 5
  - 技术 31, 56

- 设计模式 xxvi, 5, 18, 506, 508, 525, 549
- 基于契约设计 540
- 台式计算机 2
- 确定有限自动机 212
- 设备 549
- 驱动程序 66, 103, 549
- 勤勉 5
- 目录服务 6
- 纪律 5
- 调度器 111, 114, 120, 123, 131, 138, 140, 291, 298, 306, 514
  - 115, 293-296页的行为
  - 291页内的事件分流
  - 事件循环 291, 293
  - 处理器通知 291, 292, 293, 296, 304, 308
  - 与调度器的处理器注册 291, 293, 303
  - 拦截器回调策略 124, 127
    - 先进先出 127
    - 拦截器链 127
    - 后进先出 127
    - 基于优先级 124, 127

- 调度器（续）
  - 113, 124, 136页的接口
    - 事件通知方法 113, 125
    - 拦截器注册方法 113, 124
  - 应用框架通知 126, 127
  - 124-126页的规范
  - 113, 291页的结构

- 分布式对象计算 xiii, xv, 22, 23, 170, 505, 521, 524, 530, 534, 548
  - 目录服务 534
  - 命名服务 534
  - 远程服务定位 534
  - 服务分区 534

- 分布 549
- DLL（参见动态链接库）
- DNS 423
- 领域分析 150
- 双重分发 190, 200, 240, 303
- 动态绑定 550
- 动态链接 13, 29, 107
  - 机制 13, 88
  - 策略 13

- 动态链接库 13, 40, 78, 84, 88, 132, 515, 550
- 动态TAO 104, 107, 135, 140
- Dynix/PTX 342, 350, 360

### E

- 教育 531, 540
- 效率 5, 6, 18, 19, 21, 38, 49, 93, 137, 173, 232, 262, 269, 297, 283, 302, 321, 324, 334, 367, 397, 400, 416, 420, 425, 429, 441, 444, 472, 502, 536
- Eiffel 322
- EJB（参见Java企业JavaBeans）
- 电子邮件 9
- 封装 xxviii, 27, 51, 52, 55, 57, 63, 71, 73, 74, 257, 359
- 端点 34, 550
- 环境变量 86





### E

### 错误处理
- 58, 65, 127, 170, 476, 517

### errno
- 66, 476, 498, 500, 503

### 错误代码
- 65

### 错误值
- 65

### 低级
- 10

### 永久
- 134

### 以太网
- 12, 435, 438

### 事件
- 30, 109, 116, 121, 123, 138, 181, 213, 366, 447, 454, 470, 512, 526, 550
- 分解 7, 16, 25-38, 83, 140, 176, 177, 179-260, 261, 263, 282, 298, 366, 397, 430, 430, 434, 440, 447-474, 512, 513, 549
- 活跃 269
- 异步 213
- 并发 455, 457
- 同步 30, 176, 211
- 检测 16, 34, 366, 447, 450, 454, 463, 467, 512
- 调度 7, 16, 30-38, 83, 112, 140, 176, 177, 179-260, 298, 366, 397, 440, 447-474, 512, 513
- 处理 xvii, xvii, 5, 14-16, 140, 175, 522, 522, 524, 525
- 移交 467, 469
- 发生 111, 183, 191, 192, 206, 213, 218, 221, 224, 236, 271
- 优先级 472
- 处理信息 264, 467
- 处理 14, 16, 29, 34, 36, 120, 176, 177, 179-284, 298, 366, 447-474, 512, 513
  - 异步 37, 216
  - 并发 206, 217, 449, 451, 468, 513
  - 迭代 512
  - 主动 176, 222
  - 响应式 176, 184, 191
  - 同步 30
- 传播 126
- 排队 181, 454
- 接收 16, 186, 207, 291, 470, 512
  - 异步 37, 216
  - 并发 512, 513
  - 同步 181
- 类型 15, 123, 125, 181, 187, 190, 193, 230, 259, 262, 449, 458, 470, 514
  - 应用程序特定事件 14, 140, 182, 452, 514
  - 完成事件 16, 36-38, 177, 216-229, 245, 259, 262-264, 271, 273, 291, 432, 513, 547
  - 控制事件 16
  - 数据事件 16
  - 外部事件 14
  - I/O事件 182, 192, 207, 457
  - 指示事件 15, 29, 36, 37, 176, 179-214, 215, 216, 291, 292, 293, 551
  - 生命周期事件 133
  - 请求事件 15, 366, 447, 471, 512, 558
  - 响应事件 15, 558
  - 定时器事件 207

### 事件分解器
- 14, 458, 473

### GetQueuedCompletionStatus()
- 38, 221, 237

### poll()
- 16, 191, 192, 457

### select()
- 14, 16, 29, 30, 182, 191, 192, 448, 457, 458, 459

### WaitForMultipleObjects()
- 16, 30, 191, 192, 237, 457, 459

### 事件处理程序
- 14, 30, 138, 176, 181, 190, 193, 205, 207, 211, 213, 215, 259, 263, 264, 298, 311, 440, 451, 453, 454, 458, 463, 465, 466, 471, 473, 507, 509, 512, 513
- 激活 31
- 行为 184, 454
- 回调 187
- 连接 31
- 创建 31
- 内部调度逻辑 37
- 调度目标 186
- 函数 186
- 对象 186
- 内部事件处理 31, 182, 183, 185, 186, 197, 199, 206, 212, 452, 453
- 实现 187
- 接口 182, 186-189, 196, 452
  - 钩子方法 176, 182, 183, 184, 185, 186, 178, 189, 191, 197, 204, 207, 212, 452, 453, 455, 458, 465
    - 多方法 188
    - 单方法 187, 197
  - 序列化 196, 207
  - 结构 182, 432
  - 子类化 186
  - 模板化 197

### 事件接收器
- 470

### 事件源
- 14, 30, 34, 181, 184, 211, 213, 259, 366, 426-432, 447, 449, 456, 470, 473, 512
- 阻塞于 181, 90
- 外部 181, 451
- 内部 181, 451
- 集合 450, 451
- 共享 450, 450

### 演进
- 49, 51

### 异常处理
- 49, 65, 151, 517
- 优点 65
- 缺点 66
- 异常层次结构 65
- 平台特定变体 66
- 结构化 66
- 类型安全 65

### 异常安全
- 326, 550

### 经验
- 5

### 经验报告
- 538

### 可扩展标记语言
- 539

### 可扩展性
- 6, 49, 54, 65, 112, 136, 137, 172, 186, 188, 229, 230, 321, 335, 420, 523, 536

### 扩展接口
- 144, 146, 152, 157, 158, 163, 169, 170, 172, 173, 175, 517
- 访问控制 170
- 行为 148
- 内部错误处理 151
- 实现 148, 155
- 接口 147, 148, 149
  - 非对称 170
  - 膨胀 154
  - 领域特定接口 152
  - 通用接口 153, 170
  - 根接口 144, 145, 148, 149, 150-153, 170, 171
- 之间链接 155
- 命名 153
- 属性 163
- 内部引用计数 151, 157
  - 每个组件 157
  - 每个扩展接口 157
- 关于反射 152
- 检索 144, 145, 149, 151, 156
- 自反性 156
- 对称性 156
- 传递性 156
- 角色 146
- 共享 151
- 状态 158
- 结构 145

### 扩展对象
- 169

### 极限编程
- 540

### F

### 工厂
- 550

### 容错
- 7, 109, 111, 114, 136, 536

### 文件系统
- 72, 84

### 文件传输
- 9, 425

### 文件传输协议
- 287, 294, 423, 436

### 有限状态机
- 14

### 灵活性
- 21, 40, 110, 136, 137, 197, 232, 283, 301, 302, 342, 343, 396, 472

### 流控
- 31, 32, 196, 369, 387, 430, 432, 550

### 控制流
- 14, 176, 177, 222, 326
- 控制反转 14, 38, 82, 176, 184, 212, 259, 473
- 振荡 184, 212, 258
- 自导 14

### FORTRAN
- 57, 268

### FTP
- 9, 10

### 全关联
- 550

### 函数
- 44, 47, 52, 54, 73, 550
- 聚集 54
- 合并 54
- 内聚组 54, 72
- 封装 52
- 低级 73
- 参数 52
- 语法 54

### 函数属性
- 550

### 未来
- 371, 377, 379, 516, 550
- 行为 374
- 阻塞于 373
- 删除 375, 385
- 轮询 373
- 与...会合 373, 375, 384
  - 异步 384
  - 同步定时等待 384
  - 同步等待 384
- 结果 375, 391
  - 求值 386
  - 空间消耗 373
- 结构 373
  - 类型 391
    - 多态 391
    - 类型化 391

### G

### 四人帮
- 532

### 垃圾回收
- 49, 66, 151, 283, 375, 385

### 网关
- 285, 312, 369, 386, 399, 413, 419, 551

### 泛型编程
- 312, 416

### 遗传学
- 541

### 全局变量
- 52

### 图形用户界面
- 70, 73, 86, 522, 526, 551
- 显示 209, 522
- 内部事件处理 209
- 库 522

### 守卫
- 327, 332, 337, 354, 355, 519
- 创建 327
- 实现 327
- 接口 327
  - 构造函数 327, 336
  - 析构函数 327, 332
- 显式访问器方法 329
- 内部所有者标志 328
- 内部强标志 328
- 基于字符串 341
- 基于参数化类型 336, 337
- 基于多态 336, 337
- 模板化 337

### GUI (参见 图形用户界面)

### H

### 句柄
- 30, 179-260, 447-474, 513, 515, 551
- 访问 456
- 激活 459
- 停用 459, 463, 467
- 事件发生于，451, 454, 456, 458, 467

### 句柄/线程关联
- 绑定 467, 471
- 混合 469
- 非绑定 467, 471

### 句柄集
- 179-214, 447-474
- 多个 468
- 同步 463
- 类型 457
  - 并发 457, 458, 468
  - 迭代 457, 463
  - 共享 457, 467, 472

### 硬件
- 366, 371, 395, 401, 425
- 多样性 28
- I/O硬件 427
- 中断处理程序 425, 431
- 多处理器平台 19, 21, 353, 361, 443, 447, 468, 478
- 技术 2

### 硬件
- 551

### 哈希函数
- 487

### 哈希表
- 434, 487

### 堆
- 464

### 艰巨任务
- 4

### 好莱坞原则
- 176, 184

### 钩子方法
- 83, 112, 116, 123, 125, 126, 138, 182, 219, 231, 301, 306, 378, 452

### 主机
- 75, 77, 285, 312, 551

### HTML (参见 超文本标记语言)

### HTTP (参见 超文本传输协议)

### 超文本标记语言
- 539

### 超文本传输协议
- 9, 287, 294, 423, 551, 555
- 客户端 24, 30
- Cookie 279
- 守护进程 435
- 处理 216
- 请求 31, 215, 279, 435
- 服务器 6, 24, 30

### I

### I/O
- 16, 227, 438, 448, 459, 476, 512
- 架构 441
- 瓶颈 473
- 完成端口 14, 16, 38, 432
- 设备 232, 233, 423, 426, 436, 437, 444
- 事件 182, 192, 207, 457, 466, 473
- 句柄 17, 192, 201
- 硬件 427
- 操作 31, 35, 61, 232, 252, 424, 439, 458, 473
- 协议 426
- 套接字 430
- 流 444
- 控制线程 448
- 传输子系统 134, 210, 472
- 类型 11
  - 异步 11, 28, 36, 41, 93, 176, 216, 218, 252, 259, 397, 432, 435, 440, 441, 444, 449, 473, 512, 546
    - 阻塞 424
    - 重叠 218, 432, 439
    - 主动 431
    - 信号驱动 17, 438
  - 同步 41, 397, 426, 442, 560

### 惯用法
- xxvi, 57, 525, 529, 551

### IDL (参见 接口定义语言)

### 间接
- 49, 72, 107, 173, 351, 492
- 开销 49, 73, 322

### Inetd
- 104, 319, 423

### 继承
- xxi, 72, 83, 142, 172, 173, 189, 299, 302, 303, 551
- 多重 147, 155, 555
- 单一 559

### 继承异常
- 376, 420

### 初始化
- 525

### 发起者
- 218, 222, 227, 231, 232, 235, 239, 245, 251, 252, 259, 264, 267, 270, 277
- 内部ACT调度 271
- 内部ACT保持 269
- 显式 269
- 隐式 269
- 行为 223, 266
- 内部事件分解 265, 266, 271, 273, 282
- 回调 271
- 排队完成事件 271
- 实现 244
- 鲁棒性 268
- 结构 222, 265, 282
- 类型 283
  - 多线程 283
  - 单线程 283

### 内联
- 55, 72, 551

### 实例
- 552




- 指令指针 17
- 英特尔 Itanium 361
- 拦截 116, 117, 118, 131, 138
  - 级联 138
  - 拦截组 120, 123, 126
  - 拦截点 118-121, 122, 123, 124, 126, 127
  - 分区 118
  - 读者集 118, 121
  - 语义相关的 120
  - 写者集 118, 121
- 拦截器 111, 119, 120, 121, 136, 137, 138, 139, 140, 514, 515
  - 行为 115, 117
  - 回调策略 124-128
  - 回调至 114, 115, 123, 127, 514
  - 动态加载 132
  - 工厂 132, 134
  - 实现 514
  - 实例化 133
  - 接口 123, 125, 128, 136, 514
  - 库 132
  - 与框架注册 114, 131, 132, 136, 138, 514
    - 自动化 125
    - 显式 132
    - 隐式 132
  - 栈 127
  - 结构 112
  - 由框架触发 114
  - 类型 126
    - 客户端 136
    - 错误的 137
    - 逻辑的 128
    - 恶意的 137
    - 物理的 128
    - 服务器端 137
    - 单例 131
    - 对称的 136
- 接口 552
  - 膨胀 141, 142, 154, 172
  - 转换 73
  - 协商 171
  - 统一的 54
- 接口定义语言 170

- 因特网 7, 24, 424, 429, 430, 535, 552
  - 骨干 2
  - 聊天室 7
  - 域地址 61
  - 服务 519
- 互联网协议 xxxix, 9, 15, 47, 61, 94, 179, 285, 288, 289, 430, 435, 437, 449, 552
- 进程间通信 xxxix, 7, 9, 11, 90, 94, 196, 206, 513, 514, 515, 523, 552
  - 机制 633, 292, 299, 301, 303, 306, 312, 513, 514, 515
- 中断 423, 429, 431, 433, 441
  - 处理程序 431, 437
  - 处理 442
  - 层次结构 431
  - 优先级 431
- InterViews 209
  - 调度程序 209
- 访谈 522
- 内联网 23, 24, 552
- 自省 111, 552
- 不变式 401, 408, 552
- IP（参见互联网协议）
- IPC（参见进程间通信）
- 迭代器 379

### J

- Java xxii, xvii, xxix, 13, 55, 65, 73, 84, 151, 156, 169, 171, 173, 213, 260, 267, 320, 331, 343, 350, 351, 352, 362, 394, 418, 500, 522, 523, 529, 533
  - 小应用程序 103, 523
  - 字节码 362
  - 类库 70, 533
    - AWT 70
    - Swing 70, 522
  - 开发者社区 533
  - 企业 JavaBeans 12, 132, 149, 150, 171, 523
  - 事件处理 214
  - Java 命名与目录接口 171
- Java（续）
  - Java 虚拟机 18, 70, 214, 254, 260, 352, 418, 533
  - 监听器 214
  - 监视器 343, 352, 418
  - 远程方法调用 xiii, 23, 555
  - 同步块 331
  - 同步方法 352
  - 第三方框架 533
- Java RMI（参见 Java 远程方法调用）
- Jini xiii, 282
  - 回传对象 282
- 抖动 8, 22, 553
- 判断 5

### K

- Kerberos 110
- 键 479, 480, 482, 484, 486, 487, 492, 495
  - 创建 486, 489, 492, 495, 496, 502
  - 删除 491, 495
  - 全局唯一的 479
  - 范围 487
  - 回收 485, 485, 495
- 密钥工厂 479, 486, 495
  - 行为 482
  - 实现 489
  - 内部键创建 489

### L

- 晚期绑定 553
- 延迟 8, 22, 34, 181, 217, 263, 287, 294, 321, 325, 449, 553
- 层 136, 138, 139, 140, 366, 423, 443, 445, 511, 553
  - 应用层 14, 31, 82, 186, 226, 297, 299, 301, 306, 311
  - 异步处理层 31, 366, 423-445, 511
  - 基础层 140
  - 组件层 74
  - 配置管理层 82
  - 连接管理层 297, 299
- 层（续）
  - 事件分解层 14, 176, 186, 216, 226, 297, 298
  - 事件分发层 186, 226, 297, 298
  - 事件处理层 14
  - 事件源层 14
  - 元层 140
  - 排队层 31, 32, 366, 423-445, 472, 511
  - 套接字层 427
  - 同步处理层 31, 366, 423-445, 511
  - 传输层 34, 369, 562
- LDAP 9, 23
- 遗留系统 443, 478
- lex 88, 212
- 库 443, 478
- 链接器 72
- Linux 103, 232, 360
- LinuxThreads 360
- 里氏替换原则 142, 149
- 监听 104, 319
- 负载均衡 8, 109, 111, 114, 129, 136, 447, 534, 553
- 局域网（参见网络）
- 位置代理 23
- 定位服务 169
- 锁 19, 20, 33, 40, 44, 204, 323-363, 385, 418, 477, 492, 518, 519, 553
  - 抽象的 335, 339
  - 获取 20, 40, 60, 205, 293, 323-363, 385, 477, 502, 518, 519
    - 自动的 327, 328, 331, 356
    - 显式的 326
  - 分配 328
  - 竞争 351, 363
  - 复制 328
  - 提示 353, 355, 357, 358, 360, 361
  - 初始化 356
  - 接口 356, 359
    - 访问器方法 329
  - 释放 20, 40, 60, 69, 205, 323-363, 477, 502, 518, 519
    - 自动的 327, 328, 331, 332, 356
    - 显式的 326, 329
  - 共享 351
  - 类型 21, 327, 336, 518, 519
  - 文件锁 339
  - 互斥量 20, 49, 57, 59, 66, 67, 70, 73, 205, 323-363, 380, 393, 401, 408, 433, 434, 502, 519, 555
    - 非递归互斥量 339, 346
    - 递归互斥量 205, 339, 346, 558
  - 空锁 334, 346
  - 多态锁 335, 336, 341
  - 读写锁 20, 334, 339, 343, 519, 558
  - 信号量 20, 205, 323-363, 401, 433, 453, 460, 464, 465, 468, 519, 559
  - 策略化锁 346, 518, 519
- 锁定 40, 324, 333, 343, 483, 486, 502, 519
  - 效率 351
  - 逻辑 356
  - 机制 324, 333, 335, 342, 519
    - 家族 339, 341
    - 基于参数化类型的 335, 336
    - 基于多态性的 335
  - 开销 324, 339, 345, 346, 354, 355, 360, 367, 407, 471, 475, 477, 478, 502, 518, 519
  - 协议 477
  - 鲁棒性 351
- 日志记录 47, 67, 109, 179, 197, 475, 498
- 循环设备 553
- LynxOS 18

### M

- Mach 439
- 可维护性 16, 19, 28, 44, 47, 49, 50, 51, 69, 71, 73, 326, 342, 424, 517, 540
- 封送 170, 393, 553
- 备忘录 95, 284
  - 层次结构 95
  - 维护 95
- 内存
  - 分配 34, 448, 450, 471
  - 屏障 361
  - 消耗 486
  - 泄漏 283, 354, 357
  - 管理 11, 54
  - 重新映射 284
- 消息 31, 426, 553
  - 缓冲 426, 430, 432, 443
  - 流量控制 432, 433
  - 通知 432, 433
  - 排序 432
  - 序列化 432, 433
  - 传递 22, 534
  - 拉取 438
- 消息队列 470
  - 同步的 59
- 方法（开发） 18, 530, 538
  - 分析 3
  - 局限性 18
  - 基于模式的 530, 538
- 方法（参见服务）
- 方法闭包 554
- 方法请求 371, 376, 379, 384, 389, 392, 393, 400, 516
  - 行为 374
  - 创建 371, 373, 374, 377, 390
  - 删除 375
  - 出队 516
  - 分发 381, 516
  - 执行 372, 373, 374, 375, 377, 378
  - 实现 378
  - 接口 371, 378
    - 构造函数 379
    - 守卫 372, 373, 374, 378, 382, 396
    - 管理 373, 381
    - 挂起 372, 373, 381
    - 调度 374
  - 结构 371
- MFC（参见 Microsoft 基础类库）
- 微架构 4
- Microsoft 内核 439
- Microsoft 522
  - ActiveX 548
  - 组件对象模型 xiii, 9, 12, 132, 135, 149, 150, 170, 342, 523
    - 活动模板库 502
    - 自定义封送 135
    - 全局唯一标识符 151, 163
    - 运行时系统 135
  - 分布式组件对象模型 23
  - 基础类库 70, 522
  - Internet Explorer 135, 320
  - Visual Studio 342
  - ATL 向导 342
  - Win32 xiv, 13, 18, 28, 51, 56, 60, 88, 182, 192, 193, 195, 216, 218, 237, 457, 501, 503
    - 异步操作 36, 38
    - 异步过程调用 252
    - C API 70
    - CreateIoCompletionPort() 280
    - errno 500
    - 异常处理 65
    - GetQueuedCompletionStatus() 38, 221, 238, 244, 252, 271
    - I/O 完成端口 16, 221, 239, 244, 252, 271, 280, 432, 439
    - 互斥量: 58
    - 命名管道 303
    - 重叠 I/O 218, 244, 271, 279, 280, 432, 439
    - select() 211
    - 套接字 233
    - 同步 53
    - 线程 10, 18, 29, 50, 53, 63, 491, 495
    - WaitForMultipleObjects() 16, 30, 206, 211, 238, 458, 468
  - Windows NT 28, 34, 36, 48, 66, 103, 216, 220, 232, 235, 255, 257, 432, 439, 476, 485
    - I/O 子系统 218
    - 内核 38, 221, 252
    - 服务控制管理器 103
    - 线程调度器 252
  - WinSock 11
- 中间件 xiii, xv, xvii, 2, 9, 23, 109, 170, 366, 505, 510, 520, 521, 524, 528, 530, 532, 534, 554
  - 反射的 104, 135, 536
- 混入 554
- 模型 141
- 模块化 xxviii, 40, 72, 105, 210, 540
- 模块 554
- 监视器 418, 554
  - Dijkstra 风格 418
  - Hoare 风格 418
- 监视器条件 408, 410, 416, 420, 516
  - 行为 404
  - 由...通知 420
  - ...的通知 404, 407
  - 结构 403
  - 在...上等待 404, 407
- 监视器守护进程 22
- 监视器锁 401, 403, 408, 410, 416, 516
  - 获取 404, 407
  - 行为 404
  - 释放 404, 407
  - 结构 402
- 监视器对象 401, 402, 420, 516
  - 访问 401, 402
  - 行为 404, 516
  - 配置 416
  - 内部临界区 415
  - 数据成员 408, 410
  - 执行 402
  - 功能 420
  - 实现 410-413
  - 接口 401, 417
    - 实现方法 407, 411
    - 接口方法 406, 407, 411
  - 不变式 408
  - 多重角色 417, 516
  - 调度 407, 420
  - 状态 401, 402, 404, 408, 516
  - 结构 402
  - 同步 408, 420
- 监控 22, 111, 136
- 莫尔定律 2, 554




- MTV 552
- Multicast 11, 134, 555
- Mutual Exclusion 20, 28, 205

### N

- Name Binding 23
- Name Space 23
- Namespaces 51
- Naming 6, 12, 22
- Nested Monitor Lockout 349, 352, 420
- NetPC 6
- Netscape Communicator 135, 320
- Network 22, 24, 31, 75, 143, 232, 301, 369, 393, 433, 555
  - Byte Order 50, 61
  - Connection 181, 451
  - Interface 555
  - Local Area 2, 23, 75
  - Management 6
  - Neural 70
  - Platform 449
  - Programming xiv, 49
  - Protocol xv, xxix, 5, 7
  - Service xxix
  - Wide Area 75
  - Wireless 2
- Networked System xxvii, 2, 6-23, 44, 158, 176, 286, 287, 292, 311, 394, 506, 510, 513, 515, 520, 521, 524, 526, 528
- Networking xiv, 366, 505, 524
  - Idiosyncrasy 62
- Non-functional Property 555

### O

- Object 20, 110, 139, 353, 555
  - Access to 139, 370, 372, 401, 478, 479
  - Atomic 478
  - Concurrent 400, 401
  - Scheduled 400
  - Synchronized 400, 401
  - Access to 40
  - Composition of 299

- Object (ctd.)
  - Creation of 55, 356, 552
  - Destruction of 55, 356
  - Idempotent Initialization of 354, 551
  - Interface of 401
  - Intra-object Method Call within 346, 347, 350
  - Invariant of 401
  - Just Once Initialization of 356
  - Manipulation of 324
  - Responsibility of 73, 351
  - Self-deadlock of 331, 407
  - Serialization of 324, 419
  - State of 20, 400, 401, 478
  - Type of 478
  - Active 370, 371, 372, 375, 384
  - Composite 40
  - Concurrent 324, 370
  - Global 355, 356, 503, 504
  - Logically Global 477, 478, 479, 484, 489, 492
  - Opaque 284
  - Passive 370, 396, 420
  - Physically Global 478
  - Physically Local 478, 489
  - Remote 398
  - Shared 213, 367, 370, 419
  - Singleton 40
  - Thread-specific 478

- Object Management Group 548
- Object Model 173
- Object Request Broker 94, 104, 109, 110, 112, 129, 132, 133, 135, 207, 210, 280, 320, 441, 470, 534, 555
  - Client-side 112, 117, 119
  - Communication Mechanism within 134
  - Core of 207
  - Event Loop of 207
  - Fault Tolerant 134
  - Flexibility of 134
  - Request Processing within 134
  - Server-side 112, 117, 119
- ObjectSpace 70
- Observer 91, 124, 126, 127, 139, 213, 259
- ODBC Database Toolkit 57

- OMG (see Object Management Group)
- On-the-wire Protocol 555
- Open Implementation 64, 72, 111, 121, 514
- OpenDoc 171
- OpenGL 502
- Open-source Software 540
- OpenSSL 12
- Operating System xiv, 3, 10, 16, 35, 44, 88, 103, 180, 184, 192, 211, 216, 232, 235, 238, 243, 257, 298, 423, 438, 444, 449, 451, 458, 486, 500, 556
  - Application Programming Interface of 49, 66, 73
  - Defect of 47
  - Diversity of 28
  - Feature of 47
  - Interrupt Handling within 255
  - Kernel of 36, 103, 220, 426, 430, 431, 473, 556
  - Limitation of 18
  - Native Call to 70
  - Service of 28
  - Thread Scheduler within 396, 404, 408, 458
  - Threads Library of 480, 485
  - Type of 333
  - Microkernel 439
  - Multi-threaded 333, 479, 503
  - Real-time 18, 28, 34, 485
  - Single-threaded 333
- Optimization Principle Pattern 536
- ORB (see Object Request Broker)
- ORBacus 210
- Orbix 133
  - Filter 134
  - MT-Orbix 441
- Organizational Pattern 540
- Originator 284
- Out-of-Band 556

### P

- Package 51
- Packet 556
- Parallelism 212, 371, 395, 556
- Parameter 556
- Parameterized Type xxxix, 72, 299, 302, 303, 556
- Pascal 57
- Passive Object 370, 396, 420, 556
- Pattern xiii, xxvi, 4, 27, 505, 506-509, 520, 528, 534, 556
  - Application of 525
  - Categorization of xxvi
  - Combination of 525
  - Decomposition of 508, 509, 537
  - Documentation of 539
  - Experience Report on 532
  - Formalization of 531, 539
  - Inter-relationships between 507, 508, 509, 510, 520, 525
  - Is-Used-By 510
  - Transitive 510
  - Uses 510
  - Introduction to xxvi
  - Organization of 506, 508, 510, 524, 526
  - Property of 524
- Pattern Almanac 530
- Pattern Community 74, 532
- Pattern Conference 528
  - ChiliPLoP 528
  - EuroPLoP 528
  - KoalaPLoP 528
  - PLoP 528
- Pattern Form xxvi, xxvii
- Pattern Language xx, xxvi, 4, 505-526, 529, 537, 556
  - Entry Point Pattern 508, 510
  - Intermediate Pattern 508, 510
  - Leaf Pattern 508, 510
- Pattern Paradigm 532
  - Alexander-oriented 532
  - Anti-patterns 532
  - Engineering-oriented 532
- Pattern System 524-526, 529
  - Classification Scheme of 524
  - Domain-specific 526
  - Problem Category of 524
  - Universal 526
- Pattern Writer 508
- Pedagogical Pattern 540
- Peer 15
- Peer-to-peer 556
- Performance 6, 7, 14, 18, 19, 21, 27, 31, 32, 34, 72, 78, 169, 176, 213, 215, 216, 217, 257, 261, 262, 335, 351, 363, 366, 367, 396, 400, 423, 424, 425, 426, 437, 440, 442, 443, 444, 447, 450, 464, 472, 473, 478, 493, 532
  - Bottleneck 138
  - Degradation of 72, 477
  - Enhancement of 350, 471
  - Measurement of 532
  - Optimization of 532
  - Overhead of 107, 400
- Persistence 133, 153
- Piecemeal Growth 54, 110
- Pipe 9, 76, 139
- Platform 18, 55, 557
  - Hardware 18, 50
  - Heterogeneous 18, 268
  - Homogeneous 267
  - Software 18
- Polymorphism xxx, 55, 73, 142, 172, 173, 189, 557
- Port 557
  - Number 557
- Portability 11, 23, 28, 44, 47, 50, 51, 60, 64, 66, 69, 71, 73, 192, 207, 211, 232, 256, 321, 333, 355, 495, 509, 517
- Portland Pattern Repository 539
- POSIX xiv, 11, 18, 28, 56, 60, 237, 255, 256, 280, 360, 439
  - aio_suspend() 238
  - Asynchronous I/O 11, 432
  - Condition Variable 33, 403
  - Mutex 403
  - Network Programming 53

- Posix (std.)
  - once Variable 360
- Pthreads xiv, 10, 18, 29, 63, 487, 488, 489, 491, 495
  - _POSIX_THREAD_KEYS_MAX 487
  - object_set_ 488
  - pthread_exit() 490
  - pthread_getspecific 491
  - pthread_key_create() 360, 489
  - pthread_key_delete 489
  - pthread_self() 488
  - pthread_setspecific() 491
  - thread_exit_hook 489
  - thread_state 488
- Real-time 235
- Predictability 18, 106, 441, 536
- Preprocessor 58
- Priority Inversion 433, 465, 472, 557
- Proactor 177, 218, 222, 233, 252, 257, 513
  - Access of 236
  - Behavior of 224
  - Completion Handler Dispatching within 224, 228, 233, 235, 237, 240, 242, 245, 251, 252
  - Configuration of 237, 257
  - Event Demultiplexing within 224, 230, 233, 235, 237, 239, 242, 244, 252
  - Event Handler 221, 224, 235, 236, 245, 251
  - Handle Registration with 236
  - Hierarchy of 237
  - Implementation of 237-242, 256
  - Interface of 235-242, 256
  - Management of 232
  - Number of 242
  - Structure of 221
  - Type of 237
  - Multi-threaded 242
  - Single-threaded 226, 251
  - Singleton 236, 242, 444
- Process 16, 17, 20, 28, 44, 75, 77, 93, 106, 211, 270, 298, 378, 425, 426, 429, 430, 437, 485, 515, 557
  - Address Space of 17
  - as a Unit Of Protection 17
  - as a Unit Of Resource Allocation 17
  - Blocking of 31, 212, 369, 370, 400
  - Kernel Mode of 436
  - Management of xxx, 29
  - Multi-processing 32, 93, 430
  - Process Pool 93
  - Restart of 75, 76, 515
  - Scheduling of 430
  - Shut Down of 75, 515
  - Single-processing 3
  - Spawning of 430
  - Synchronization of 430
  - Termination of 76

- Process Pattern 529, 540
- Producer 32, 445
- Product Market-share 50
- Productivity 2, 10
- Programming 49
  - Asynchronous 424, 425
  - Concurrency 173
  - Concurrent 20, 425
  - Error 11, 50, 61, 71
  - Model 419
  - Object-oriented xxx, 523
  - Overhead 400
  - Paradigm 401
  - Sequential 20
  - Simplification 19
  - Synchronous 424, 425, 429

- Programming Language 151, 173
  - Limitation of 72
  - Non-object-oriented 56, 83
  - Object-oriented 49, 169
- Programming Pattern (see Idiom)
- Project Spectrum 210, 281, 320
- Protocol 25, 458, 557
  - Bytestream-oriented 456
  - Chain 107
  - Communication 429
  - Configuration 107

- Protocol (ctd.)
  - Connection-oriented 47, 179, 285, 286, 369, 400
  - Handler 425
  - Message Passing 430
  - Peer-to-peer 15
  - Processing 8, 107
  - Record-oriented 456
  - Stack 557
- Prototype 49

- Proxy 371, 372, 373, 379, 382, 384, 389, 390, 392, 397, 398, 516
  - Behavior of 374
  - Data of 492, 493
  - Implementation of 377
  - Interface of 371, 373, 377, 492, 493
  - Logic within 391
  - Structure of 371
  - Type of 386
  - Abstract 492
  - Client-side 169, 393
  - Local 386, 413
  - Multiple Roles 389
  - Remote Proxy 521
  - Role-specific 516
  - Server-side 393
- pSoS 503
- Publisher 139

### Q

- QoS (see Quality of Service)
- Quality Object 135
- Quality Of Service 3, 76, 196, 232, 242, 369, 370, 535, 557
  - Best-effort 3
  - CPU Speed 536
  - End-to-end 3, 31, 369, 536
  - Latency 76, 536
  - Memory Access Time 536
  - Network Bandwidth 536
  - Power Level 536
  - Stringent 3, 535
  - Throughput 76





### R

- 竞态条件 8, 18, 19, 33, 90, 93, 205, 346, 354, 355, 360, 401, 402, 408, 418, 433, 443, 450, 456, 459, 476, 477, 478, 486, 492, 495, 496, 516, 558

- 再激活 22

- 反应器 30, 176, 181, 184, 186, 187, 188, 190, 207, 211, 440, 443, 512
  - 行为 184
  - 复用分解表 190, 191, 193, 205, 206, 207
  - 事件分解 183, 191, 195
  - 事件处理程序分发 183, 191, 194, 195, 199, 200, 202, 212
  - 事件处理程序注册 183, 184, 189, 190-191, 198, 205, 206
  - 事件循环 185, 189, 191, 198, 204, 206, 207
  - 层次结构 191
  - 实现 191-195, 211
  - 初始化 206
  - 接口 183, 189-191, 211
  - 通知 206
  - 数量 195
  - 可重入性 207
  - 状态 205
  - 结构 183
  - 线程安全性 204
  - 定时器机制 208
  - 类型 186, 191
    - 多线程 205, 211
    - 平台特定 189
    - 单线程 186
    - 单例 195

- 冗余 447

- 可重入性 443

- 重构 54, 152, 154, 156, 509, 540, 558

- 引用计数 207

- 反射 140, 536
  - 轻量级 140

- 寄存器 17

- 修正 18, 558

- 关系 558

- 可靠性 6, 21, 23, 106, 261, 447

- 远程登录 9, 17

- 远程过程调用 23

- 复制 7, 22, 23, 129, 136
  - 主动 22
  - 框架 22
  - 被动 22

- 副本管理器 22

- 请求 16, 32, 47, 224, 263
  - 转发 138
  - 发出 397
  - 排序 473
  - 优先级 36
  - 处理 31, 32, 38, 217, 367, 397
    - 异步 217
    - 并发 32
    - 迭代器 216
    - 主动 38, 176, 217, 222
    - 响应式 30, 31, 176, 184, 207
    - 同时 370, 448
    - 同步 32
  - 接收方 138
  - 重传 22
  - 发送方 138

- 资源 45, 180, 433, 523
  - 获取 50, 60, 332, 523
  - 激活 157
  - 消耗 77, 355
  - 撤销分配 157
  - 泄漏 357
  - 有限 495
  - 管理 19, 66, 157
  - 操作 326
  - 释放 50, 60, 81, 151, 294, 332, 523
  - 共享 20, 158, 326, 355, 366, 367
  - 利用 78

- 资源获取即初始化 325

- 职责 49, 558

- 响应性 18, 181, 212, 251, 393, 429

- 可重用性 18, 72, 105, 110, 137, 186, 197, 210, 256, 312, 321, 342, 376, 390, 416, 420, 502, 540

### S

- 可扩展性 6, 7, 11, 18, 27, 31, 32, 93, 176, 180, 181, 192, 195, 216, 217, 252, 262, 420, 441, 449, 536

- 调度器 18, 371, 373, 378, 379, 380, 384, 392, 393, 395, 396, 397, 400, 420, 440, 516, 559
  - 激活 18
  - 行为 374
  - 事件循环 516
  - 实现 381-384
  - 接口 381
  - 方法分发 374
  - 结构 372
  - 类型 18
    - 集成 389
    - 基于消息传递 390
    - 实时 18

- 方案 57, 260

- 脚本 78, 80, 86

- 安全 12, 93, 106, 109, 110, 119, 131, 133, 532, 534, 536

- 自锁死 40, 205, 324, 345, 346, 350, 351, 407, 516, 518

- 信号量 20

- SEP 559

- 关注点分离 106, 136, 172, 210, 256, 321, 389, 396, 401, 443

- 序列化 21, 158, 176, 204, 205, 211, 324, 325, 349, 355, 356, 372, 378, 401, 402, 420, 422, 443, 447, 468, 473, 516, 559

- 仆从 371, 372, 373, 377, 378, 379, 381, 384, 385, 389, 390, 393, 397, 398, 516, 559
  - 行为 373, 374, 375
  - 临界区 376
  - 实现 373, 375
  - 逻辑 391
  - 谓词 373, 375, 378
  - 状态 373, 374, 375, 383
  - 结构 373

- 服务器 16, 37, 45, 110, 169, 173, 180, 217, 286, 288, 299, 398, 467, 469, 472, 512, 513, 559
  - 故障 22
  - 请求处理 472
  - 响应 22
  - 重启 22
  - 角色 16
  - 状态 22
  - 终止 22
  - 类型 134
    - 后端 447
    - 通信 447
    - 数据库 447, 466
    - 事件驱动 179
    - 前端 447
    - 多线程 134, 180
    - 复制 136

- 服务 45, 51, 52, 53, 109, 112, 181, 182, 210, 217, 219, 227, 256, 263-267, 270, 271, 286, 311, 366, 369, 423, 425, 514, 450, 452, 478, 511, 513, 514, 516, 517, 554, 559
  - 访问 524, xxi, 5, 9-13, 43, 370, 520, 524, 524
  - ACT保持 270
  - 阻塞 401, 426, 429, 433
  - 链 277
  - 关闭 377
  - 通信 430
  - 配置 xvi, xxvi, 5-9, 13, 43, 78, 515, 524, 525
  - 连接 30, 177, 285, 287
  - 上下文 371, 377
  - 控制 78, 515
  - 协作 177, 285
  - 分发 374
  - 演化 12, 44, 136
  - 故障 269, 283
  - 实现 45, 180, 286, 430-432
  - 初始化 7, 30, 177, 199, 285, 286, 287, 514
  - 集成 109, 136, 181, 217
  - 接口 347
    - 抽象方法 545
    - 实现方法 347, 348, 349, 351
    - 接口方法 347, 348, 349, 351
  - 调用 213, 259, 265, 324, 345, 351, 366, 369, 371, 373, 374, 400, 435, 482, 483, 516, 518
    - 异步 385, 517
    - 并发 400, 434, 435, 443
    - 定时 392
  - 调用协议 145
  - 生命周期 45
  - 位置 22, 23, 45
  - 命名 22
  - 通知 438, 439
  - 参数 371, 377, 393
  - 分区 8
  - 处理 6, 16, 30, 33, 148, 177, 197, 199, 210, 213, 243, 259, 285, 286, 287, 294, 295, 296, 347, 366, 369, 371, 373, 385, 400, 401, 422, 423, 434, 435, 483, 511, 512, 513, 514, 516
    - 异步 19, 31, 217, 270, 366, 395, 423, 424, 425, 429, 431, 434, 435, 445, 511
    - 并发 366, 399, 513, 515, 516
    - 迭代 511
    - 同步 19, 31, 180, 270, 366, 423, 424, 425, 429, 434, 435, 438, 439, 440, 441, 445, 511
  - 属性 23
  - 代理 271
  - 移除 136
  - 请求 176, 179, 180, 215, 366, 447, 449, 512, 513, 514, 515
  - 结果 148, 183, 264, 266, 268, 282, 371, 373, 377, 432, 513, 516
  - 角色 44
  - 调度 33, 366, 370, 396, 399, 400, 422, 516
  - 选择 22
  - 语义相关 144
  - 同步 401
  - 同步 366, 370, 422
  - 类型 286
    - 端到端 288, 311, 514
    - 分层 136
    - 长时 212, 216, 217, 218, 227, 251, 257, 370, 425, 429, 430, 447
    - 网络 292
    - 单向 374, 555
    - 带外 45, 111, 139, 514
    - 对等 286, 514
    - 远程 45
    - 语义相关 144
    - 短时 213, 251, 425, 429, 431
    - 双向 374, 379, 467, 562

- 服务处理程序 197, 211, 213, 243, 287, 298, 321, 507, 509, 513, 514, 515, 521
  - 行为 293-296
  - 通信 299
  - 并发策略 311
  - 配置 299
  - 连接 287, 289, 294, 295, 296, 304, 306, 321
  - 协作协议 311
  - 创建 289, 293, 299, 300, 304, 311, 312
  - 定制 299
  - 数据交换 289
  - 删除 294
  - 实现 311
  - 初始化 287, 288, 289, 290, 291, 293, 294, 295, 296, 299, 300, 301, 304, 306, 309, 321, 515
  - 接口 299, 311
  - 钩子方法 288, 290, 291, 293, 295, 296, 308
  - IPC机制 299
  - 分发器通知 292
  - 处理 288, 294, 295, 296, 299, 321, 515
  - 向分发器注册 292
  - 结构 288

- 服务提供者 15

- 共享库 515

- 共享内存 9, 76, 84, 109, 444, 470, 559

- 西门子 70
  - FlexRouting 394
  - MedCom 394
  - REFORM 70

- 信号 54, 433

- 信号处理程序 16, 17, 425, 439

- 简单性 122, 257, 282, 312, 351, 395, 418, 419, 424, 425, 440, 442, 472

- 单例 155, 355, 358
  - 标准实现 353
  - 构造函数 354
  - 初始化 353, 363
  - 方法调用 353
  - 线程前单例 504
  - 预初始化 359
  - 模板适配器 358
  - 线程安全性 354

- 骨架 393

- Smalltalk 73, 529

- SMTP 9, 423

- 套接字 xiv, 9, 10, 11, 16, 28, 29, 34, 44, 47, 54, 60, 61, 66, 67, 70, 73, 90, 94, 185, 196, 199, 201, 233, 243, 292, 298, 303, 312, 321, 430, 436, 438, 441, 475, 476, 560
  - 接受器 50
  - 应用程序编程接口 51, 60, 288, 456, 458
  - 并发接受函数 34, 35
  - 连接 62, 206
  - 数据报 436
  - 端点 11, 239
  - 句柄 11, 29, 34, 35, 38, 47, 61, 69, 71, 181, 182, 198, 199, 218, 227, 288, 289, 448, 449, 457, 466, 467, 476
  - 句柄工厂 47
  - 层 427
  - 环回连接 76
  - 操作 29
  - 序列化 456
  - 流 436
  - 类型 49
    - 数据模式 34, 47, 288, 289, 298, 549
    - I/O 17
    - 被动模式 11, 34, 35, 47, 200, 201, 245, 288, 298, 556

- 软件架构 4, 5, 19, 110, 112, 425, 508, 509, 560
  - 分层 14
  - 多层 447

- 软件开发 109, 149, 508
  - 成本 2, 50, 536
  - 周期时间 536
  - 工作量 2
  - 生命周期 2, 77
  - 方法 530, 538
  - 过程 508
  - 工具 530, 538

- 软件系统 9, 19, 111, 112, 114, 115, 176, 181, 183, 184, 195, 222, 235, 263, 334, 366, 371, 400, 425, 508, 528, 546, 560
  - 行为 106, 136, 140
  - 阻塞 181
  - 复杂性 44, 75, 76, 515
  - 复杂性 50
  - 配置 76, 536
  - 控制 536
  - 事件循环 183, 204, 209, 233, 522
  - 演化 44, 49, 75, 76, 111, 140, 515
  - 故障 3, 8
  - 家族 150, 508, 560
  - 初始化 328
  - 内省 140





- 软件系统 (续)
- 链接 44, 75, 76, 515
- 逻辑 136, 140
- 监控 536
- 属性 140
- 基于组件的 xv, 77, 117, 119, 165, 536
- 并发 (参见 并发系统)
- 分散的 7
- 分布式 45, 107, 109, 117, 119, 131, 148, 169, 180, 217, 285, 369, 469, 475, 520, 528, 535, 536
- 嵌入式 528, 534, 536
- 事件驱动 14, 37, 176, 177, 180, 192, 210, 215, 216, 217, 263, 449, 512, 513
- 容错 22, 528
- 交互式 xv
- 移动 535
- 模块化 7
- 多线程 205, 324, 346, 354, 476, 478
- 网络 (参见 网络系统)
- 性能敏感 423
- 响应式 192
- 实时 14, 19, 106, 196, 464, 528, 534, 536
- 远程 218, 225
- 顺序 324
- 短暂 49
- 单线程 204, 212, 476, 477, 478
- 独立 6
- 事务 535
- 要求 142, 149, 150, 334, 520
- 语义 140
- 结构 140
- 子系统 19, 49, 73, 349, 560
- Solaris 29, 34, 48, 51, 65, 103, 232, 360, 439
- 条件变量 API 59
- errno 500
- 互斥锁 API 57, 60
- 同步函数 57
- 线程 API 29, 47, 50, 63
- 线程 491, 495
- SPX 287
- SSL 110
- 饥饿 106, 396, 478, 560
- 状态机 117, 118, 120, 138
- 存储管理 7
- 结构化程序设计 xviii
- 桩 393
- 主体 91, 124, 126, 127, 139, 213, 259
- 订阅者 139
- 供应者 59, 369, 386, 397, 399, 413
- 对称 136
- 同步 xvi, xvii, xxix, 8, 19-21, 32, 47, 54, 180, 196, 212, 217, 257, 262, 323, 331, 347, 353, 366, 369, 370, 376, 393, 395, 396, 399, 400, 401, 406, 407, 413, 441, 443, 448, 450, 464, 467, 471, 485, 489, 502, 516, 519, 520, 524, 525, 532, 560
- 边界 401
- 约束 372, 378, 381, 395, 396, 473
- 机制 58, 70, 324, 333, 336, 342, 380, 401, 408, 433, 519
- 对象化 334
- 参数化 334
- 开销 351
- 原语 19
- 策略 376, 383, 519
- 多读者/单写者 383
- 同步方法 401, 402, 403, 407, 420, 516
- 行为 404
- 阻塞 404
- 执行 401, 402, 403, 404, 420
- 实现 420
- 调用 402, 415
- 恢复 401, 403, 405, 408, 420, 516
- 调度 403, 408
- 序列化 404, 408
- 结构 402
- 挂起 401, 403, 404, 408, 420, 516
- 同步完成令牌 279
- 同步事件分离器 181, 182, 183, 184, 191, 198, 206, 207, 211, 213, 512
- 阻塞 182
- 并发 206
- poll() 191, 192
- select() 182, 191, 192, 197
- 选择 192
- WaitForMultipleObjects() 191, 192
- 同步操作 37
- 系统库 3, 49

### T

- TAO (参见 The ACE ORB)
- TCP (参见 传输控制协议)
- TELNET 9, 10, 287, 294, 423, 436
- 可测试性 105
- The ACE ORB xvii, 133, 210, 280, 320, 470
- 瘦客户端 6
- 控制线程 xiv, 16, 17, 19, 20, 28, 32, 44, 47, 54, 58, 63, 66, 67, 70, 73, 93, 106, 195, 205, 206, 211, 212, 213, 257, 262, 270, 298, 324, 358, 365-504, 516, 517, 518, 523, 526, 561
- 作为执行单元 17
- 阻塞 29, 35, 182, 218, 291, 295, 355, 384, 404, 464, 469, 470
- 取消 18, 64
- 协作 419
- 协调 450
- 调度 465
- 退出钩子 489, 495
- 退出状态 50
- 句柄/线程关联 467
- 绑定 467, 471
- 混合 469
- 未绑定 467, 471
- 标识符 484, 485, 486
- 连接 64
- 管理 xxxi, 11, 29
- 控制线程 (续)
- 多线程 17, 27, 31, 35, 93, 180, 181, 216, 217, 242, 257, 262, 263, 294, 311, 331, 334, 346, 353, 355, 366, 396, 430, 439, 447, 448, 449, 450, 472, 475, 476, 478, 512, 518
- 危害 18
- 同步 36
- 通知 457, 468
- 开销 28, 34
- 优先级 196, 232, 242, 464
- 编程 49
- 恢复 59, 408
- 调度 8, 34, 430, 464
- 关闭 18
- 单线程 3, 17, 31, 93, 186, 195, 252, 263, 311, 447, 476, 478
- 产生 49, 63, 293, 430
- 栈 464
- 挂起 33, 58, 60, 408
- 同步 430
- 线程模型 34
- 线程池 33, 34, 35, 93, 216, 252, 450, 454, 457, 466, 467, 468, 472
- 每连接一个线程 180, 294, 475, 561
- 每请求一个线程 561
- 线程特定数据 17
- 线程特定存储 18, 480
- 类型 33
- 消费者线程 33
- 分离 18, 50, 63
- 跟随者线程 35, 451, 453, 512
- 领导者线程 35, 451, 453, 512
- 抢占式线程 353, 476
- 处理线程 35, 451, 453, 471, 512
- 生产者线程 33
- 行为 454
- 创建 462
- 跟随者线程 451, 453, 454, 462, 464, 467, 470, 471, 472
- 多个 469
- 提升 454, 459, 460, 463-465, 472
- 实现 460
- 领导者线程 451, 453, 454, 456, 462, 463, 464, 467, 470, 471, 472
- 多个 469
- 选择 459, 460, 463
- 处理线程 451, 453, 455, 462, 465
- 提升协议 464
- 实现定义 465
- 后进先出 464
- 基于优先级 464
- 结构 453
- 同步器 453, 455, 460, 462, 468
- 线程重连 455, 462, 469, 472
- 线程安全 66, 324, 345, 353, 396, 400, 402, 418, 513, 514, 516, 519
- 线程特定对象 478, 479, 518
- 访问 480, 483, 486, 489, 492, 493, 496, 502
- 扩展接口 493, 497
- 智能指针 493, 497
- 行为 482
- 创建 483, 495, 496
- 按需 496
- 销毁 491
- 全局访问点 367, 475
- 全局访问点 518
- 标识 482, 484, 487
- 实现 484
- 初始化 495
- 接口 493, 496, 518
- 构造函数 495
- 析构函数 495
- 矩阵类比 482
- 方法调用 493
- 线程特定对象 (续)
- 过度使用 503
- 每线程单例 504
- 检索 486, 490
- 状态 486
- 类型 484, 492, 493, 496
- 线程特定对象代理 480, 503, 504, 518
- 访问 493
- 行为 482
- 创建 494
- 销毁 494
- 实现 491-498
- 接口 480, 482, 492, 496
- 参数化类型 492, 496
- 多态 492, 496
- 矩阵类比 482
- 方法调用 492
- 结构 480
- 线程特定对象集 479, 492, 493, 496, 518
- 访问 480, 488
- 行为 480
- 标识 486
- 实现 484-491
- 接口 479
- 位置 484
- 线程外 485, 487
- 线程内 486, 487
- 矩阵类比 482
- 结构 479
- 吞吐量 181, 207, 217, 393, 447
- 时间服务 75, 96
- Berkeley 算法 76, 97
- 书记员 75, 98
- 时钟同步 75
- Cristian 算法 76, 97
- 时间服务器 75, 96
- 定时器 208, 513
- 基于 Delta 列表 208
- 基于堆 208
- 队列 513
- 基于定时轮 208
- 上市时间 5
- TLI (参见 传输层接口)
- 令牌环 12
- 工具 3, 8, 18, 530, 538
- 管理 136
- 自动配置 56
- 调试 109
- 正向工程 530
- 局限性 18
- 监控 109
- 解析器生成器 88
- 基于模式 530
- 逆向工程 530
- TP4 267
- 交易 12
- 事务 109, 131, 133, 447
- 提交 447
- 监视器 471
- 请求 447
- 传输控制协议 9, 15, 24, 47, 61, 94, 179, 201, 206, 216, 285, 287, 289, 369, 400, 430, 434, 435, 437, 449, 456, 457, 475, 561
- 连接 369, 387, 400
- 流量控制 369, 387, 400
- 完全关联 179, 287
- 数据包 436, 437
- 端口号 179, 285, 288
- 传输端点 179
- 传输层 369
- 传输地址 47, 285, 289, 290, 293, 298, 303
- 传输端点 34, 107, 182, 201, 285, 286, 287, 288, 289, 290, 291, 292, 294, 513, 515, 562
- 已连接 288
- 创建 293, 298
- 删除 294
- 封装 289, 298, 299
- 初始化 293
- 被动模式 288, 293, 298, 301, 321
- 选择 298
- 传输句柄 287, 289, 291, 292, 293, 295, 296, 298, 303
- 创建 288, 289
- 删除 294
- 封装 299
- 初始化 289, 290
- 传输层接口 30, 51, 94, 292, 303, 321, 562
- 传输层系统 503
- 传输机制 298
- 传输协议 109, 132
- Tuxedo 471
- 类型安全 52, 64, 321

### U

- UDP (参见 用户数据报协议)
- UML (参见 统一建模语言)
- Unicode 562
- 统一建模语言 xxviii, 530, 539
- 类图 563
- 序列图 565
- 状态图 567
- 统一软件开发过程 538
- 一致性 105
- UNIX 11, 13, 18, 28, 60, 90, 103, 182, 193, 211, 254, 470, 476
- BSD UNIX 17, 423, 426, 427, 435, 440
- I/O 子系统 444
- 内核 423, 436, 438
- 网络数据包处理 431
- 网络文件子系统 436
- 协议处理 423, 437
- read() 436, 438
- sbwait() 437
- sbwakeup() 438
- 调度器 437
- soreceive() 436, 438
- 网络守护进程 441
- 网络超级服务器 319
- 网络子系统 441
- pipe 206
- poll() 211
- 进程 10




- Unix (续)
- select() 211
- 信号处理程序 16
- 套接字 10
- STREAM 管道 303
- STREAMS 441
- System V Release 4 88, 192
- System V STREAMS xiv

- 上调用 562
- 可用性 536
- 用户数据报协议 9, 456, 458, 562
- 用户界面 6
- 用户界面库 49

### V
- 验证 424
- 变体 54, 55, 71, 73, 396
- 版本控制 12
- 视图 141, 562
- 虚拟机 562
- 虚拟内存 17, 28, 36, 562
- Visibroker 134
- Visual Basic 171
- VLSI 2
- VMS 232
- VxWorks 18, 503

### W
- Web 浏览器 24, 135, 215, 244, 279, 320
- 图形用户界面 24
- 插件 135
- Web 服务器 xvi, xxvi, 9, 10, 24-41, 112, 215, 244, 261, 273, 279, 325, 333, 429, 435, 470, 506, 532
- 行为 39
- 阻塞 29, 326
- 缓存虚拟文件系统 27, 39, 40
- 配置 39
- 连接管理 30
- 设计 27-41
- 事件分发器 26, 33, 35, 40

- Web 服务器 (续)
- 事件循环 36
- 事件处理 36
- 文件缓存 10, 333, 340, 345
- 文件传输 36
- 框架 26
- 命中计数 325
- 延迟 34
- 协议处理程序 26, 35, 37, 39, 41
- 协议处理 27, 29, 30, 31, 35, 37

- 请求排队 27, 32, 36
- 出队 33
- 入队 33
- 同步 33, 34
- 鲁棒性 28
- 类型 24
- 并发 24
- 多线程 325, 340
- 单线程 340
- 广域网（参见网络）
- WikiWikiWeb 539
- 无线网络（参见网络）
- 工作负载 25, 27, 366, 448

- 万维网 7, 535, 539
- 流量 24
- 传输协议 26
- HTTP/1.0 25, 26
- HTTP/1.1 25, 26
- HTTP-NG 25, 26
- 语法 24
- 包装门面 51, 52, 299
- 行为 53
- 退出机制 64
- 实现 53-67
- 间接层级 55
- 私有部分 52
- 结构 52
- 类型 52
- 强类型 52
- 系统级 66
- 作家工作坊 528
- WWW（参见万维网）

### X
- X Windows 57, 443, 522
  - GUI 事件分发 53
  - Xt 工具包 209, 522
- X.500 23
- XML（参见可扩展标记语言）
- XP（参见极限编程）
- X 终端 6

### Y
- yacc 88, 212

## 人名索引

### A
- Aho, Al xx
- Akers, Ron xx
- Alexander, Christopher 532
- Anderson, Everett xx
- Angiolino, Giorgio xvii, 107
- Appleton, Brad xvii, 74, 332, 343, 352
- Arulanthu, Alex xx
- Asman, Paul xvii
- Akins, Shawn xx

### B
- Bachinsky, Steve xx
- Baker, Luther xix
- Balaguer, Federico xviii
- Barkken, David xvii
- Basrai, John xviii, 363
- Bateson, Gregory 1
- Becker, Detlef xx
- Bergin, Joe xvii, 542
- Berra, Yogi 527, 542
- Bittrell, Andrew 360
- Blaine, Jim xx
- Blome, Rainer xviii, 398
- Bornmann, Lothar xx
- Bottzer, Martin xvii
- Box, Don xvii, 174
- Brant, John xviii
- Braun, Matt xix
- Brunch, Darrell xix
- Burke, James 527
- Buschmann, Martina xviii
- Buttitto, John xx

### C
- Callison, Becky xx
- Cargill, Tom xviii, 504
- Carroll, Louis xxv
- Chiang, Wei xx
- Churchill, Winston 543
- Claus, Russ xx
- Cleeland, Chris xviii, xix
- Coplien, James xviii, 363
- Corsaro, Angelo xx
- Cronar, Chuck xviii, 445
- Cranor, Lorrie xvii, 445
- Cross, Joe xx
- Cunningham, Ward xviii, 398, 539

### D
- Doerr, Bryan xx
- Dominick, Lutz xviii
- Donne, John 505
- Dorn, Karlheinz xx

### E
- Ebner, Gisela xviii

### F
- Fernandez, Ed xviii, 474
- Fernandez, Sylvester xx
- Flores-Gaitan, Sergio xix
- Foote, Brian xviii
- Fowler, Martin 528

### G
- Gamma, Erich xvii, 174, 532
- Garrido, Alejandra xviii
- Gary, Sonja xvii
- Geisler, Andreas xx
- Gerber, Luciano xviii, 74
- Gill, Chris xx
- Gill, Helen xx
- Gokhale, Andy xix
- Gonauser, Monika xix
- Gontla, Priyanka xx
- Gore, Pradeep xix
- Grubbs, Trey xx

### H
- Hagins, Jody xx
- Hanner, Bob xviii, 74, 542
- Hannon, Shawn xix
- Harrison, Myrna xix
- Harrison, Neil xviii, 542
- Harrison, Tim xviii, xiv, 260, 284, 363, 504
- Harvey, Andy xx
- Hatch, Peter xviii
- Helmke, Thomas xx
- Heltmann, John xix
- Helm, Richard 532
- Henney, Kevlyn xviii
- Henning, Michi xix
- Hillara, Duke 43
- Holfert, Joe xix
- Holmes, David xix
- Hu, James xix
- Huston, Steve xix

### J
- Jain, Prashant xviii, xix, 107, 352
- James, Geoffrey 43
- James, Henry 175
- Johnson, Ralph xviii, 74, 214, 260, 363, 532
- Jordan, Tom xix, 260

### K
- Kachroo, Vishal xix
- Kalaichevan, Kalal xx
- Kaushal, Arvind xx
- Kay, Steve xx
- Kintala, Chandra xx
- Kircher, Michael xviii, xix, 474
- Kleffstad, Ray xx
- Kon, Fabio xix, 107, 140
- Koob, Gary xx
- Krishnamurthy, Yamuna xix
- Krush, Fred xix

### L
- Laferriere, Bob xix, 398
- Landis, Sean xx
- Lavender, Greg xix, 398
- Lea, Doug xi, xix, 214, 398, 542
- Lett, Rick xx
- Levine, David xix
- Loyall, Joe xx

### M
- McMillan, John xix
- Manolescu, Dragos xviii
- Marick, Brian xviii
- Masters, Mike xx
- Mays, Ed xx
- McKenney, Paul xviii, 284, 363, 445
- Melby, John xx
- Meunier, Regine xviii
- Meyer, Dave xx
- Miller, Ellen xx
- Monani, Mital xix
- Moore, Gordon 554
- Moran, Michael xix
- Moshiri, Ebrahim xix
- Moyer, Stan xx
- Mungee, Sumedh xix
- Murphy, Duane xix, 363

### N
- Nakamura, Hiroaki xviii
- Natarajan, Bala xix
- Nierwetberg, Johannes xix
- Noseworthy, Russ xx

### O
- O'Ryan, Carlos xvii, xix, 474, 542
- Ogg, Michael xix, 284
- Othman, Ossama xix, 542

### P
- Parameswaran, Kirthika xix
- Parsons, Jeff xix
- Parulkar, Guru xx
- Pasteau, Calinel xix
- Pathayapura, Krish xix
- Paulish, Dan xx
- Pirsig, Robert 365
- Plamondon, James xx
- Pröse, Karl xviii
- Pryce, Nat 504
- Pugh, Bill xix, 363
- Pyarrali, Irfan xviii, xix, 260, 284, 474

### G
- Guehl, Dieter xx

### R
- Razavi, Reza xviii
- Redvers-Mutton, Gaynor xx
- Rickaby, Steve xx
- Riehle, Dirk xix, 542
- Rising, Linda xix, 537, 542
- Roberts, Don xviii
- Robillard, Lucie xx
- Romanow, Allyn xx

### S
- Schantz, Rick xx
- Schroeder, Wolfgang xix
- Schütz, Dietmar xviii
- Schwanninger, Christa xviii
- Shaffer, Steve xx
- Shakespeare, William 323
- Sharp, Dave xx
- Sodha, Naval xx
- Sommerlad, Peter xviii
- Spence, Malcolm xx
- Spivak, Marina xix
- Stacey, Brian xx
- Stephenson, Paul xx
- Stevens, Richard xx
- Stroustrup, Bjarne 325, 523
- Suyderan, Naga xix
- Syld, Umar xx

### T
- Thomas, Dave xx
- Toren, Richard xix, 284
- Tyrrell, Les xviii

### U
- Uelker, Selcuk xix

### V
- Vaddepuri, Siva xix, 363
- van der Merve, Jaco xix, 363
- Vlissides, John xix, 214, 532, 542

### W
- Wang, Nanbor xix
- Wertzinger, Lothar xx
- Whitney, Roger xix, 74, 214, 542
- Widoff, Seth xx
- Wittgenstein, Ludwig 505
- Witthawaskul, Weerasak xviii
- Worm, Torben xx

### Y
- Yajnik, Shalini xx
- Yoder, Joseph xviii, 74
- Yuan, Wanghong xviii

### Z
- Zdun, Uwe xix, 214
- Ziomek, Tom xx
- Zivaljevic, Bosko xviii

## 本页故意留空

- 半同步/半异步
- 异步层实现
- Reactor 与 Proactor
- 异步完成令牌
- 排队层实现
- 事件分解与分发
- 领导者/追随者
- 包装门面
- IPC 封装
- 处理程序类型
- 处理程序标识
- 主动对象
- 线程安全
- 服务处理程序并发
- 接受器-连接器
- 线程安全
- 包装门面
- 锁机制封装
- 作用域锁定
- 锁获取与释放
- 策略化锁定
- 线程安全
- 双重检查锁定优化
- 线程安全接口
- 自死锁预防
- 监视器对象
- 扩展接口
- 角色特定接口
- 线程特定存储
- 包装门面
- 错误处理
- 锁机制封装
- 旁路接口
- 服务处理程序并发
- 组件类型
- 组件配置器
- 拦截器配置
- 拦截器
- 单例拦截器
- 扩展接口
