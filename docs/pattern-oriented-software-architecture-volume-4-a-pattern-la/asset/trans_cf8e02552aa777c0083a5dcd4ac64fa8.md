

## 前言

Distribution is a hard problem and often causes trouble. Indeed I'm often quoted for my tongue-in-cheek First Law of Distributed Object Design: 'Don't distribute your objects.' I wrote my first law for a good reason—distribution makes software harder, and as a result I always recommend avoiding it when you can. But however great my desire to question every distribution boundary, the reality is that distribution is an essential part of many software systems. And since distribution is hard, it's particularly important to take care over its design—which is why this book is also an important addition to a developer's library.

分布式是一个难题，常常会带来麻烦。确实，人们常引用我那句不太认真的分布式对象设计第一定律：“不要分布你的对象。”我之所以写出第一定律，是有充分理由的——分布式让软件变得更难，因此我总是建议在可能的情况下避免使用它。但无论我多么渴望质疑每一个分布式边界，现实是分布式是许多软件系统的重要组成部分。既然分布式很难，就特别要注意其设计——这也是为什么本书也是开发者图书馆中一本重要著作的原因。

Martin Fowler

马丁·福勒

### About This Book

### 关于本书

Distributed computing is connecting the world and leveling playing fields [Fri06]. The ubiquity of the Web and e-commerce today exemplify a common motivation for distributed computing: the ability to connect to and access vast quantities of geographically dispersed information and services. The popularity of instant messaging and chat rooms on the Internet underscores another common motivation: staying connected to family, friends, colleagues, and customers. Other motivators for distributed computing include enhancing performance, scalability, and fault tolerance, as well as reducing costs by sharing expensive hardware and peripherals.

分布式计算正在连接世界并实现公平竞争 [Fri06]。当今 Web 和电子商务的普及，体现了分布式计算的一种常见动机：能够连接并访问大量地理上分散的信息和服务。互联网上即时通讯和聊天室的流行，凸显了另一种常见动机：与家人、朋友、同事和客户保持联系。分布式计算的其他动机包括提升性能、可扩展性和容错能力，以及通过共享昂贵的硬件和外围设备来降低成本。

Given the importance of distributed computing in our professional and personal lives, many patterns in the software literature focus on this topic [POSA1] [POSA2] [POSA3] [Lea99] [VSW02] [VKZ04] [HoWo03] [PLoPD1] [PLoPD2] [PLoPD3] [PLoPD4] [PLoPD5]. Unfortunately, many of these patterns are described in relative isolation, referencing few other patterns, most of which are in the same publication. Despite the utility of each individual pattern, there is no holistic view of distributed computing that emphasizes how relevant patterns complete and complement each other. Building complex distributed systems therefore remains largely a dark art mastered only by a few wizards and gurus.

鉴于分布式计算在我们职业和个人生活中的重要性，软件文献中许多模式都关注这一主题 [POSA1] [POSA2] [POSA3] [Lea99] [VSW02] [VKZ04] [HoWo03] [PLoPD1] [PLoPD2] [PLoPD3] [PLoPD4] [PLoPD5]。不幸的是，其中许多模式相对孤立地描述，很少引用其他模式，而大多数模式都在同一出版物中。尽管每个单独的模式都很有用，但并没有一种强调相关模式如何相互完善和补充的分布式计算整体视角。因此，构建复杂的分布式系统在很大程度上仍然是一门只有少数巫师和大师掌握的黑暗艺术。

To provide a more holistic view, this book—the fourth volume of the *Pattern-Oriented Software Architecture (POSA)* series—describes a single pattern language that links many patterns relevant to distributed computing. Each pattern in this language either deals directly with distributed computing, or plays an important supporting role in that context. Our pattern language thus provides a guide to—and a communication vehicle for—the best practices in key areas of distributed computing.

为了提供更全面的视角，本书——*面向模式的软件架构（POSA）*系列的第四卷——描述了一种单一的模式语言，该语言链接了许多与分布式计算相关的模式。该语言中的每个模式要么直接处理分布式计算，要么在该上下文中扮演重要的支持角色。因此，我们的模式语言为分布式计算关键领域的最佳实践提供了指南，也是沟通载体。

### Intended Audience

### 目标读者

Our focus is on the design and implementation of software for distributed computing systems. The main audience for this book is therefore professional software architects or advanced students who are involved in developing software for distributed computing systems, both designing new applications and improving and refactoring existing ones. Our pattern language presents a rich set of patterns aimed at helping architects to create sustainable designs for distributed systems, and which address their requirements thoughtfully and professionally.

我们关注分布式计算系统软件的设计与实现。因此，本书的主要读者是参与开发分布式计算系统软件的专业软件架构师或高级学生，他们既要设计新应用，也要改进和重构现有应用。我们的模式语言提供了一组丰富的模式，旨在帮助架构师为分布式系统创建可持续的设计，并深思熟虑、专业地满足其需求。

A secondary audience for this book is application developers who use component and communication middleware in their professional work. Our pattern language provides developers with an overview of the current state-of-the-practice in designing distributed systems, so that they can better understand how to use middleware effectively. A third group who can benefit from our pattern language is project and product managers. The language can give managers a deeper understanding of the essential capabilities of systems whose development they are leading, and provide a useful vocabulary for communicating with software architects and developers.

本书的次要读者是专业工作中使用组件和通信中间件的应用程序开发人员。我们的模式语言为开发人员提供了设计分布式系统的当前最佳实践概览，以便他们能更好地理解如何有效地使用中间件。第三个可以从我们的模式语言中受益的群体是项目和产品经理。该语言可以让经理更深入地了解他们正在领导开发的系统的基本能力，并提供与软件架构师和开发人员沟通的有用词汇。

We do not however intend end-users or customers to use our pattern language directly. While judicious use of real-world metaphors might make the material accessible to this audience, it would require an alternative presentation of the language. Moreover, the book is not intended as a general tutorial on distributed computing. Although we discuss many aspects of this subject, and include an extensive glossary, readers need prior familiarity with core distributed computing concepts and mechanisms such as deadlock, transactions, synchronization, scheduling, and consensus. Additional information on topics related to distributed computing, such as the design of networking protocols and operating systems, can be found in the references.

但是，我们并不打算让最终用户或客户直接使用我们的模式语言。虽然谨慎使用现实世界的隐喻可能使材料对这一受众可访问，但这将需要对语言进行替代性呈现。此外，本书不打算作为分布式计算的一般教程。尽管我们讨论了该主题的许多方面，并包含了一个详尽的术语表，但读者需要事先熟悉核心分布式计算概念和机制，例如死锁、事务、同步、调度和共识。关于与分布式计算相关的主题的其他信息，例如网络协议和操作系统的设计，可以在参考文献中找到。

### Structure and Content

### 结构与内容

This book is arranged in three parts: some concepts, a story, and the pattern language itself.

本书分为三部分：一些概念、一个故事，以及模式语言本身。

Part I, Some Concepts, introduces the context of the book: the core pattern concepts necessary for an understanding of the book, an overview of the benefits and challenges of distributed computing, a summary of technologies for supporting distribution, and an introduction to our pattern language.

第一部分“一些概念”介绍了本书的背景：理解本书所需的核心模式概念、分布式计算的优势和挑战概述、支持分布式的技术摘要，以及我们模式语言的介绍。

Part II, A Story, describes how a real-world process control system for warehouse management was designed using our pattern language for distributed computing. The story focuses on three areas of this software system: its baseline architecture, its communication middleware, and its warehouse topology representation.

第二部分“一个故事”描述了如何使用我们的分布式计算模式语言设计一个现实世界中的仓库管理过程控制系统。故事聚焦于该软件系统的三个领域：其基线架构、其通信中间件及其仓库拓扑表示。

Part III, The Language, forms the main part of the book. It contains a pattern language for distributed computing that addresses the following technical topics relevant to the construction of distributed systems:

第三部分“语言”构成了本书的主体。它包含一种用于分布式计算的模式语言，涉及构建分布式系统相关的以下技术主题：

- Specifying an initial software baseline architecture
- Understanding communication middleware
- Event demultiplexing and dispatching
- Interface partitioning
- Component partitioning
- Application control
- Concurrency
- Synchronization
- Object interaction
- Adaptation and extension
- Modal behavior
- Resource management
- Database access.

- 指定初始软件基线架构
- 理解通信中间件
- 事件分解与分发
- 接口划分
- 组件划分
- 应用程序控制
- 并发
- 同步
- 对象交互
- 适应与扩展
- 模态行为
- 资源管理
- 数据库访问。

Each chapter introduces the topic area it addresses, summarizes key challenges, and then presents a set of patterns that help master these challenges. In total, our pattern language for distributed computing contains 114 patterns and connects to more than 150 patterns presented in other publications. It is thus one of the largest—if not the largest—software pattern language documented to date.

每章介绍其所涉及的主题领域，总结关键挑战，然后呈现一组帮助掌握这些挑战的模式。总计，我们的分布式计算模式语言包含 114 个模式，并连接到其他出版物中介绍的 150 多个模式。因此，它是迄今为止记录的最大——如果不是最大的话——软件模式语言之一。

Although distributed computing is the language's focus, many parts of it have broader applicability. For example, most applications must be adaptable and extensible in some way, and each software system needs well-designed interfaces and components. For selected technical areas, our pattern language can therefore serve as a general guide to the best practices in modern software development, and is therefore not limited to distributed computing.

尽管分布式计算是该语言的重点，但其中许多部分具有更广泛的适用性。例如，大多数应用程序必须在某种程度上具有适应性和可扩展性，每个软件系统都需要设计良好的接口和组件。对于选定的技术领域，我们的模式语言因此可以作为现代软件开发最佳实践的一般指南，因此不局限于分布式计算。

The book ends with a short reflection on our pattern language for distributed computing, a glossary of frequently used terms, an extensive list of references to work in the field, a pattern index, a general subject index, and an index that lists everyone who helped us shape the book.

本书以对我们分布式计算模式语言的简短反思、常用术语表、该领域工作的详尽参考文献列表、模式索引、通用主题索引以及列出所有帮助我们塑造本书的人的索引结束。

There are undoubtedly properties and patterns of distributed systems that we have omitted, or which will emerge over time through the application and extension of the pattern language in practice. If you have comments, constructive criticism, or suggestions for improving the style and content of this book, please send them to us via electronic mail to siemens-patterns@cs.uiuc.edu. Guidelines for subscription can be found on the patterns home page at http://hillside.net/patterns/. This link also provides an important source of information on many aspects of patterns, such as available and forthcoming books, conferences on patterns, papers on patterns, and so on.

毫无疑问，我们遗漏了分布式系统的一些属性和模式，或者这些属性和模式将随着模式语言在实践中的应用和扩展而随时间出现。如果您有意见、建设性批评或改进本书风格和内容的建议，请通过电子邮件发送至 siemens-patterns@cs.uiuc.edu。订阅指南可在模式主页 http://hillside.net/patterns/ 上找到。此链接还提供了关于模式许多方面的重要信息来源，例如可用和即将出版的书籍、模式会议、模式论文等等。

## Acknowledgments

## 致谢

It is a pleasure for us to thank the many people who supported us in creating this book, either by sharing their knowledge with us or by reviewing earlier drafts of its various parts.

我们很高兴感谢许多在创作本书过程中支持我们的人，无论是与我们分享他们的知识，还是审阅本书各部分的早期草稿。

Champion review honors go to Michael Kircher, our shepherd, who reviewed all our material in depth, focusing on its correctness, completeness, consistency, and quality. Michael's feedback significantly increased the quality of the material in this book.

卓越审阅荣誉归于 Michael Kircher，我们的牧羊人，他深入审阅了我们所有材料，关注其正确性、完整性、一致性和质量。Michael 的反馈显著提高了本书材料的质量。

In addition, we presented parts of the language at three EuroPLoP pattern conferences, and also to several distribution and pattern experts. Ademar Aguiar, Steve Berczuk, Alan O'Callaghan, Ekatarina Chtcherbina, Jens Coldewey, Richard Gabriel, Ian Graham, Prashant Jain, Nora Koch, Doug Lea, Klaus Marquardt, Andrey Nechypurenko, Kristian Sorensen, James Siddle, Michael Stal, Steve Vinoski, Markus Völter, Oliver Vogel, and Uwe Zdun provided us with extensive feedback, which led to many minor—and also some major—revisions of the language and its presentation.

此外，我们在三次 EuroPLoP 模式会议上，以及向若干分布式和模式专家展示了语言的部分内容。Ademar Aguiar、Steve Berczuk、Alan O'Callaghan、Ekatarina Chtcherbina、Jens Coldewey、Richard Gabriel、Ian Graham、Prashant Jain、Nora Koch、Doug Lea、Klaus Marquardt、Andrey Nechypurenko、Kristian Sorensen、James Siddle、Michael Stal、Steve Vinoski、Markus Völter、Oliver Vogel 和 Uwe Zdun 为我们提供了广泛的反馈，这导致了语言及其呈现的许多小修小补——以及一些重大修订。

Many thanks go to Mai Skou Nielsen, who took the photos of Kelvin and Frank when they met at the JAOO 2006 conference in Aarhus, Denmark. Anton Brogger helped locate details about the photo we present in the chapter on interface partitioning patterns. Publicis Kommunikationsagentur GmbH and Lutz Buschmann permitted us to use photos from their collections in this book.

特别感谢 Mai Skou Nielsen，她在丹麦奥胡斯 JAOO 2006 会议上拍摄了 Kelvin 和 Frank 会面时的照片。Anton Brogger 帮助定位了我们在接口划分模式章节中展示的照片的详细信息。Publicis Kommunikationsagentur GmbH 和 Lutz Buschmann 允许我们在本书中使用他们收藏中的照片。

Special thanks go to Lothar Bormann and Reinhold Achatz for their managerial support and backing at the software engineering labs of Corporate Technology of Siemens AG, Munich, Germany.

特别感谢 Lothar Bormann 和 Reinhold Achatz，他们在德国慕尼黑西门斯 AG 企业技术软件工程实验室提供了管理支持和鼎力相助。

Very special thanks go to our editor, Sally Tickner, our former editor Gaynor Redvers-Mutton, and everyone else at John Wiley & Sons who made it possible to publish this book. It was Gaynor who convinced us to write this POSA volume despite heavy loads in our daily work as software professionals. Sally, in turn, had an enormous amount of patience with us during the years we spent completing the manuscript. Very special thanks also go to Steve Rickaby, of

非常特别地感谢我们的编辑 Sally Tickner、我们的前编辑 Gaynor Redvers-Mutton 以及 John Wiley & Sons 的其他所有人，他们使本书的出版成为可能。正是 Gaynor 说服我们在软件专业人士日常工作繁重的情况下撰写了这本 POSA 卷。Sally 则在我们完成手稿的多年中对我们有着极大的耐心。非常特别地还要感谢 Steve Rickaby，来自

