# 移动云计算：架构、算法与应用





本书献给
我亲爱的双胞胎儿子
尼拉布罗和尼拉昂舒

## 前言

移动云计算因其通过将移动设备上的资源/计算密集型应用程序/操作外包到云端，从而最大限度地降低功耗并提升用户体验的潜力而广受欢迎。《移动云计算：架构、算法与应用》是移动云计算领域的第一本完整参考书。

移动设备面临电池续航能力差以及资源和存储容量有限的问题。为克服这些限制，移动云计算引入了卸载技术，即数据存储和计算在远程云端而非移动设备上执行。随着这一新兴技术的出现，移动云计算已成为一个需要节能移动网络和绿色云环境的重要问题。资源分配和安全也是本书详细讨论的重要问题。基于高速 4G/5G 移动网络，移动云计算的健康监测、游戏、学习和电子商务已成为可能。本书在 14 个章节中讨论了移动云计算的问题及未来的开放研究课题。

总体而言，这是一本优秀的书籍，它不仅以清晰详细的视角全面展示移动云计算的各个方面，可作为教学资源，也可作为完整的研究参考。祝本书成功。

拉杰库马尔·巴亚教授
IEEE 会员
墨尔本大学云计算与分布式系统（CLOUDS）实验室主任
澳大利亚维多利亚州帕克维尔墨尔本大学计算机与信息系统系
《软件：实践与经验》主编
澳大利亚维多利亚州墨尔本 Manjrasoft Pty Ltd 首席执行官

移动云计算（MCC）代表了 IT 领域最重大的转变，最近已成为信息和通信技术行业的热门词汇之一。MCC 是一种有前景的计算模型，它将云数据中心的算力与移动计算设备的便携性相结合。利用异构云资源增强各种移动设备的研究活动持续不断，可能催生了一个名为 MCC 的新研究领域。在这样一个非统一环境的核心中，MCC 是一种丰富的移动计算技术，它利用各种云和网络技术的统一弹性资源，实现不受限制的功能、存储和移动性。它可以通过以太网或互联网渠道，随时随地为众多移动设备提供服务，无论异构环境和平台如何，均基于按需付费原则。MCC 使移动用户能够超越硬件限制，利用云端提供的丰富应用。尽管移动云计算的经济论据很有说服力，但它在促进异构平台之间的互操作性、可移植性和集成方面所面临的挑战同样显著。尽管围绕 MCC 及其指数级增长存在诸多炒作，但要充分发挥其全部潜力仍然具有挑战性。除了资源稀缺、频繁断连和移动性等固有问题外，安全性作为关键关切，限制了 MCC 的增长。尽管移动设备的处理和数据存储能力呈指数级增长，但与高端计算机相比，其资源仍然有限。CPU 和内存（如 RAM）是主要的限制因素。

本书全面探讨了从云计算模型中移动云计算的发展。报告了移动和云计算领域的各种技术和架构进步。本书细致探讨了云和移动云计算领域中计算卸载解决方案的设计和架构，以丰富移动用户体验。此外，为优化移动功耗，简要讨论了面向绿色移动计算、绿色云计算、绿色移动网络和绿色移动云计算的现有解决方案和政策。本书还提出了众多云和移动资源分配与管理方案，以高效管理现有资源（硬件和软件）。最近，集成网络（如 WSN、VANET、MANET）显著帮助移动用户享受一系列服务。本书在讨论现有架构、机遇和挑战的同时，将移动云计算与传感器网络和车载网络等现有网络技术相结合。本书还简要阐述了移动云计算领域中各种安全和隐私问题，例如应用程序安全、身份验证安全、数据安全和入侵检测。本书还介绍了移动云计算模型的商业方面，包括资源定价模型、合作模型以及云服务提供商之间的收益分成。为凸显移动云计算的地位，讨论了各种由移动云计算模型支持的知名现实应用。例如，讨论了部署面部识别、路线跟踪、交通管理和移动学习等资源密集型应用时的需求和问题。本书以移动云计算领域的各种未来研究方向作为结尾，旨在增强移动云计算的实力并丰富移动用户体验。

本书为读者介绍了移动云计算这一新兴计算范式。它还使移动云应用工程师和云服务提供商能够利用适当的功能来减轻通信和计算延迟，从而提高移动云用户的服务质量。此外，关于移动云计算中各种技术和架构进步的讨论使读者能够理解移动云计算的机制。特别是，突出的开放研究挑战为该领域的研究人员提供了研究方向，以便进一步探究和改进移动云计算。

阿卜杜拉·加尼
教授兼院长
马来亚大学计算机科学与信息技术学院
马来西亚吉隆坡





## 前言

移动云计算对高速第五代移动网络至关重要。本书包含14章，介绍移动云计算的最新发展。第1章涉及移动计算，即在移动设备内进行的计算。本章讨论了移动网络的演进、架构及不同代际，以及移动设备中使用的操作系统。本章还讨论了移动计算的各种应用及该领域的若干挑战。

在第2章中，详细讨论了云计算的演进、架构和应用。讨论了云计算的各个方面，如安全性、数据管理和能效，并描述了云的不同部署方案。

第3章从移动计算与云计算的集成角度讨论了移动云计算。描述了移动云计算的革命，包括其架构、优势和应用。研究了移动云计算的各种问题及其解决方案。

移动设备存在电池续航差以及资源和存储容量有限的问题。为应对这些限制，会执行卸载操作。第4章说明了卸载策略。卸载是指一种机制，其中数据存储和计算在远程云中完成，而不是在移动设备上。因此，设备的电池续航得到提升，存储和资源限制的困难得以克服。本章讨论了卸载及其在能效方面的应用。

绿色移动云计算是一个新兴研究领域。绿色移动网络是指低功耗的节能移动网络。小基站网络可以被视为绿色移动网络。通过在云中卸载计算，可以减少移动设备的功耗。但这可能导致云内功耗（进而导致成本）增加。因此，节能移动网络与绿色云环境之间应存在权衡。第5章描述了绿色移动网络和绿色云计算的现有方法。基于比较研究，讨论了如何通过将绿色蜂窝网络与云环境相结合来实现绿色移动云计算。

第6章讨论了移动云计算的各种资源分配方案，包括能感知资源管理。还讨论了不同的任务调度方法。探讨了资源分配领域面临的挑战。

传感器移动云计算，即无线传感器网络与移动云计算的集成，是另一个新兴研究领域。第7章研究了传感器移动云计算的架构和应用。开发了该架构的生命周期模型，并讨论了传感器移动云计算的不同挑战。

随着社交网络和云计算普及性的不断扩大，用户正在探索利用这些新兴范式进行交互的新方法。社交网络允许用户共享信息并建立连接，以生成动态虚拟组织。笔记本电脑、智能手机等移动技术的大量使用也正在吸引人们关注云，以获取处理能力、存储空间和节能，进而催生了一种称为移动社交云的新概念，在第8章中进行了说明。

第9章介绍了移动云计算中的安全和隐私问题。信任管理（指对象的良好性、诚实性、可靠性和忠实性）在移动云计算中也很重要。我们倾向于信任符合我们预期运行的系统。在移动云计算中，信任是一个关键参数，因为在这种情况下，长距离个人数据存储和数据处理是在远程进行的。

在第10章中，描述了移动云计算中不同类型的信任。还讨论了如何通过消除恶意用户来提高整个系统的信任度。

移动云计算研究涉及多种移动代理，如车辆、机器人等。所有这些移动代理协作并交互，以感知环境、处理数据、传播输出，并大多共享资源。车辆移动云计算（VMCC）的愿景是关于与传统移动云计算不同维度的非平凡论证。第11章对VMCC进行了讨论，其中车辆的未充分利用资源（如存储、互联网连接、计算能力等）在驾驶员之间共享，并通过互联网出租给其他客户/用户。

移动云计算业务管理取决于云服务提供商对移动用户的服务质量。让客户满意并留住高端客户是服务提供商业务发展的主要目标。第12章讨论了各种经济高效的商业模式，这些模式在各种基于质量的参数上相互具有竞争优势。

移动云计算有多种应用，包括移动学习、车辆监控、数字取证分析、生物识别应用等。借助移动云计算，数据可以在移动设备之外和云中存储和处理。这克服了若干挑战，例如，传统移动学习、移动健康监测和移动游戏中的低带宽、有限速度、有限存储。第13章介绍了移动云计算的各种应用。

移动云计算已克服了前文提到的移动计算的若干缺点。然而，仍有各种需要研究的问题。第14章讨论了移动云计算的各种挑战性应用，包括能效、延迟最小化、高效资源管理、计费和安全性。本章还针对此类挑战推荐了解决方案。

## 致谢

我谨感谢西孟加拉技术大学过去和现在的MTech学生们的持续支持与热忱。我感谢我的博士生Anwesha Mukherjee（金牌获得者，MTech，IT），她在我的指导下以DST-INSPIRE研究员身份开展研究工作，以及西孟加拉技术大学移动云计算实验室的所有成员。我感谢我的兄弟Subhashis De为本书封面提供了出色的照片。我感谢我的妻子Swati De在整个项目完成过程中一直支持我。云计算专家Rajkumar Buyya教授和Abdullah Gani教授撰写的前言为本书增添了新的维度。我感谢所有专家、评审和编辑团队提供的宝贵反馈。我也感谢CRC Press的Aastha Sharma、Hayley Ruggieri、Sarah Gelson和Alex Edwards，感谢他们在撰写本书第一版过程中的耐心、热忱与支持，同时也感谢他们让我按时完成进度。

最后，我感谢科学与技术部（DST）在“快速通道青年科学家”计划（参考编号：SERB/F/5044/2012-2013）下批准了题为“绿色移动网络动态优化：算法、架构与应用”的研究项目，本工作即在该项目下完成。

Debashis De

## 作者

![](img/d3b5170e189cada47beca3ef7379bd74_25_0.png)

Debashis De博士于2002年获得印度加尔各答西孟加拉邦加尔各答大学的MTech学位，并于2005年获得印度加尔各答西孟加拉邦贾达夫普尔大学的工学博士学位。他是IEEE高级会员和国际无线电科学联盟会员。他曾担任Telekomics的研发工程师。目前，De博士是印度西孟加拉技术大学计算机科学与工程系系主任兼副教授，同时也是澳大利亚西澳大学的兼职研究员。他曾获得印度政府科学与技术部颁发的享有盛誉的Boyscast奖学金，前往英国苏格兰赫瑞瓦特大学工作。2008–2009年，De博士获得澳大利亚DEST颁发的Endeavour奖学金，前往西澳大学工作。他还分别于2005年在新德里和2011年在土耳其伊斯坦布尔，从比利时国际无线电科学联盟获得青年科学家奖。他的研究兴趣包括位置和切换管理、移动云计算、交通预测、绿色移动网络以及面向移动应用的低功耗纳米器件设计。他在60多本经过同行评审的国际期刊、50篇会议论文、2本研究专著和10本书籍上发表过文章。可通过dr.debashis.de@gmail.com联系他。





# 1 移动计算

![](img/d3b5170e189cada47beca3ef7379bd74_27_0.png)

摘要 移动计算是在移动设备内进行的计算。本章追溯了移动网络的演进、架构及不同代际。讨论了移动设备中使用的不同操作系统。描述了移动计算的各种应用，以及该领域的若干挑战。

关键词：移动计算，移动网络，2G，3G，4G，5G，移动性。

## 1.1 移动计算简介

移动通信是在移动设备上执行计算并与一个或多个设备之间传输数据的过程 [1]。它是一种通过部署小型便携式无线通信和计算设备，实现连接并使用集中位置的信息和应用软件的技术 [1–3]。移动通信促进了在单个设备上执行多种应用程序。在这个超现代世界中，一切都极度依赖技术。随着移动用户数量日益增加，以极低功耗和成本提供更好服务质量的需求也在增加。本章概述了移动计算及其挑战。

移动计算是通过移动通信协议互连的多样化移动设备和混合网络上的分布式计算过程。移动计算关注以下关键技术问题：

- 1. 移动架构：移动网络和主机、代理和代理服务器、有线和无线系统集成、新发展和标准化、移动性和位置管理、负载均衡、移动代理和代理服务器架构。
- 2. 移动支持服务：移动性和漫游、多媒体操作、操作系统支持、电源/能源管理、绿色移动计算。重点关注有线和无线接入网络的无缝集成，以为宽带服务提供更高的移动性和带宽。
- 3. 移动网络设计算法：移动网络的创新动态优化算法、生物启发式移动网络算法。
- 4. 协议设计与分析：移动环境、协议设计、高效带宽利用、间歇连接、用于移动互联网无缝接入的移动IP协议设计、与社交网络的全时连接。
- 5. 移动环境：数据和知识管理、性能建模与表征、安全性、可扩展性和可靠性、设计、管理和运行、系统和技术。
- 6. 移动通信系统：数据编码和压缩、扩频技术、多用户接入和多信道处理以及信道编码。
- 7. 应用：位置依赖和敏感、游牧计算、可穿戴计算机和体域网、多媒体应用和多媒体信号处理、普适计算和无线传感器网络。
- 8. 新兴移动技术：机会主义计算、城市感知、物联网。
- 9. 普适和移动计算：普适/无处不在计算为计算模型带来了开创性范式。移动通信和网络、嵌入式设计、可穿戴体域网络、传感器、射频识别（RFID）标签、智能空间、中间件和软件代理的显著发展推动了普适计算平台的演进。普适计算的目标是创造环境智能，其中嵌入环境中的网络设备随时提供连接和服务，从而改善人类体验质量。在此环境中，我们周围的世界、家电、人体、汽车、家庭、办公室和城市相互互连，构成一个普适的智能设备网络，这些设备协作且自主地收集、处理和传输信息，以适应相关的上下文和活动。普适计算的各种特征如下：

  - a. 普适计算架构和协议
  - b. 自主计算和通信
  - c. 环境智能、不可见和自适应计算
  - d. 移动点对点计算
  - e. 普适计算系统的算法范式、模型和分析
  - f. 智能空间和智能环境
  - g. 蓝牙、体域网和个人区域网
  - h. 嵌入式系统和可穿戴计算机
  - i. 无线传感器网络和RFID技术
  - j. 多种互连的混合网络技术
  - k. 定位和跟踪技术
  - l. 自动配置和身份验证
  - m. 感知上下文的计算和基于位置的服务及应用
  - n. 服务创建、发现、管理和交付机制
  - o. 中间件和代理技术
  - p. 应用层协议和服务
  - q. 普适和无处不在计算应用的编程范式
  - r. 用户界面和交互模型
  - s. 智能自适应代理的运行时支持
  - t. 创新应用的需求、性能和基准测试
  - u. 安全性、隐私性、容错性和恢复性问题

## 1.2 移动网络架构

移动网络可分为三类：

- 1. 蜂窝网络
- 2. 移动自组网
- 3. 移动无线传感器网络

在以下部分中，我们将讨论这三种移动网络的架构。

### 1.2.1 蜂窝网络架构

早期移动系统的架构旨在使用安装在高塔上的高功耗单一发射机来实现巨大的覆盖区域 [1,2]。尽管该架构提供了良好的覆盖，但不便于频率复用。为了支持频率复用并提供良好的覆盖，移动网络寻求采用蜂窝架构 [1]。在此架构中，先前使用的高功耗发射机被许多低功耗发射机所取代 [2]。蜂窝架构的特点是将每个地理区域划分为六边形小区，每个小区由一个基站服务 [2]。蜂窝架构如图1.1所示。

小区四周被相邻小区包围，相邻小区的边界相互接触。边界指定覆盖区域。每个小区由一个基站服务。基站被分配系统可用频率信道的一部分。相邻小区的基站被分配不同的

![](img/d3b5170e189cada47beca3ef7379bd74_30_0.png)

图 1.1 移动通信的蜂窝架构。

频率信道以防止干扰 [1]。假设小区D使用频率 \( f_\nu \)，则小区A、B、C、E、F和G均不能使用频率 \( f_\nu \)。如果小区A使用频率 \( f_\mu \)，则小区C、B和D不能使用此频率，因为它们与A相邻，但F、G或E可以使用此频率。这一概念称为频率复用。

假设小区D使用频率 \( f_\alpha \)，小区A使用频率 \( f_\nu \)，小区B使用频率 \( f_\gamma \)，则小区E可以复用频率 \( f_\nu \)，小区C可以使用 \( f_\alpha \)，小区F可以使用频率 \( f_\mu \)，小区G可以使用频率 \( f_\gamma \)。在此情况下，如果采用频率复用，只需要三个频率。因此，频率复用因子为1/3 [1/2]。频率复用距离按 [1] 计算如下

\( d = r \cdot \sqrt{(3 \times n)} \) (1.1)

其中
\( r \) 是小区中心与小区边界之间的距离
\( n \) 是围绕相关小区的相邻小区数量 [1,2]

如果小区被划分为x个扇区，则频率复用因子为x/n [1]。频率复用的概念能有效防止相邻小区之间的干扰。

### 1.2.2 移动自组网架构

移动自组网（MANET）[1]是一种无基础设施网络，由通过无线方式通信的移动设备组成。在此类网络中，交换机、路由器或集线器的位置不是固定的。在MANET中，组织取决于节点的位置、节点之间的连通性以及节点定位服务和向相邻或对等节点发送或接收消息的能力。图1.2描绘了MANET的架构。

图1.2显示了一个由五个节点组成的MANET，其中两个是移动节点，分别称为移动节点1和移动节点2，一个是手持PC节点，一个是



![](img/d3b5170e189cada47beca3ef7379bd74_31_0.png)

图 1.2 MANET 的架构。

传感器节点，另一个是基站。这些节点中的每一个都像路由器一样行为，并在连接的设备之间路由消息。该架构不是静态的，可能会随节点的移动而变化。因此，可以说 MANET 是一个自组织网络 [1]。

### 1.2.3 移动无线传感器网络的架构

移动无线传感器网络 (MWSN) 是由具有计算和通信能力的传感器节点组成的 MANET [1]。与静态传感器网络相比，MWSN 更加灵活，因为它们能高效处理拓扑变化。MWSN 的架构如图 1.3 所示。

MWSN 的架构由充当路由器的传感器节点组成，用于在节点之间路由信息。节点以自组织方式与其他 MANET 以及蜂窝网络进行通信。使用移动传感器的好处是应用数量的扩展，

![](img/d3b5170e189cada47beca3ef7379bd74_31_1.png)

图 1.3 移动无线传感器网络的架构。

应用数量的扩展，这是静态 WSN 无法实现的。传感器可用于健康监测，例如心率、血压等 [1]。传感器可用于追踪动物运动，以获取与其迁徙行为、食物习惯以及许多其他目的相关的信息。

## 1.3 移动通信的世代

诸如第四代 (4G) 和第五代 (5G) 等新兴技术吸引了大量的工程和商业资源。然而，第二代 (2G) 和第三代 (3G) 网络仍然至关重要，支持了近 80% 的移动电话行业 [1]。随着时间的推移和技术的改进，移动通信和计算已从第一代 (1G) 演进到第五代 (5G)。第一代移动通信仅能提供语音服务。除此之外，第二代移动通信还能提供数据服务。第三代在第二代提供的服务基础上提供了多媒体服务。第四代移动通信在第三代支持的功能基础上支持了 3D 音频和视频。第五代移动通信将使用基于云的卸载来支持完整的多媒体。在本节中，我们对移动通信和计算不断演进的各代进行了分析。

### 1.3.1 1G 移动通信

第一代移动通信开发于 1970–1980 年，包含模拟无线电系统 [1–5]。这些系统采用频分多址 (FDMA) 运行，这意味着每个信道都使用一个频段进行语音呼叫 [2–4]。1G 移动系统的流量容量较小 [3]，速率为 2.4 kbps [6]。1G 移动系统的示例包括先进移动电话服务 (AMPS)、全接入通信系统 (TACS)、北欧移动电话 (NMT)、日本 TACS (JTACS) 和 C-系统 [4]。这些系统的特性在表 1.1 中介绍 [3]。

表 1.1 1G 移动通信系统的特性

| 系统 | 频率范围 (MHz) | 信道间隔 (kHz) | 信道数量 |
|---|---|---|---|
| AMPS | 824–949 | 30 | 832 |
| NMT-450 | 453–457.5 | 25 | 180 |
| NMT-900 | 890–915 | 12.5 | 1999 |
| TACS | 935–960 | 25 | 1000 |
| JTACS | 915–925 | 25 | 400 |
| C-450 | 460–465.74 | 12.5 | 573 |

这些系统的主要缺点包括以下内容 [4]：

- 数据速率低
- 易受安全攻击
- 漫游设施不可用

这一代一直主导着移动通信领域，直到被 2G 数字手机取代。

### 1.3.2 2G 移动通信

第二代移动设备于 1990 年推出 [1]。2G 移动通信采用数字调制，提供语音和有限的数据服务。全球移动通信系统 (GSM) 构成了 2G 移动通信的基础。GSM 提供漫游和短消息服务 (SMS) 功能 [4]。GSM 的开发旨在提供移动电话标准，但它很快就得到了普遍的认可和接受 [3]。GSM 标准在三个频段运行：900、1800 和 1900 MHz [2]。900 和 1800 MHz 频段使用相同的基带信号，但使用不同的载频运行。900 MHz 的上行和下行载频之间的射频分离为 45 MHz，而 1800 MHz 为 90 MHz [5]。1900 MHz 频段主要用于北美。上行和下行频率之间的频率分离为 80 MHz。GSM 的特性如下 [3]：

- 相邻载频之间相隔 200 kHz。
- GSM 使用高斯最小移位键控调制。
- 传输速率为 270 kbps。

GSM 架构包含以下组件 [1–3]：

- 移动台 (MS)
- 基站子系统 (BSS)
  - 基站收发台 (BTS)
  - 基站控制器 (BSC)
- 网络交换子系统 (NSS)
  - 移动业务交换中心 (MSC)
  - 网关移动业务交换中心 (GMSC)
  - 归属位置寄存器 (HLR)
  - 访问位置寄存器 (VLR)
- 操作子系统
  - 运行与维护中心 (OMC)
  - 鉴权中心 (AuC)
  - 设备识别寄存器 (EIR)

![](img/d3b5170e189cada47beca3ef7379bd74_34_0.png)

图 1.4 GSM 架构。

该架构在图 1.4 中以图形方式描绘。接口 $U_m$ 将移动台与 BTS 连接。BTS 通过 $A_{bis}$ 接口与 BSC 连接。BSC 反过来通过 $A$ 接口与 MSC 连接。

表 1.2 GSM 架构组件的功能

| 组件 | 功能 |
|---|---|
| 移动台 | 这表示移动设备，包含用户身份模块 (SIM)。国际移动设备识别码 (IMEI) 唯一标识移动设备。SIM 持有一个密钥，有助于身份验证和安全措施。 |
| 基站子系统 | 该单元由 BTS 和 BSC 组成。BTS 表示小区中使用的收发机和天线。BSC 为 BTS 管理无线资源 [1]。当用户移动时，它处理信道建立、频率跳变和切换程序 [2]。 |
| 网络交换子系统 | 该单元由 MSC、GMSC、HLR 和 VLR 组成 [1–3]。这些部分的功能如下 [4]:<br>• MSC 管理信号处理、呼叫建立和终止、监控从和到移动设备的呼叫、呼叫计费、呼叫转移等。<br>• HLR 维护 GSM 网络中 MS 的数据库。它负责存储用户数据，例如移动用户 ISDN (集成服务数字网) 号码，以及订阅参数的详细信息，如已订阅的服务、漫游限制和用户当前的 VLR 状态。<br>• VLR 是一个数据库，存储临时和永久用户数据，这些数据是 HLR 关联的 MSC 覆盖区域内 MS 之间通信所必需的。<br>• GMSC 处理与固定网络（如 PSTN (公共交换电话网) 或 ISDN）的连接。 |
| 操作子系统 | 该单元由 OMC、AuC 和 EIR 组成 [1–4]。这些部分的功能如下：<br>• OMC 负责控制 GSM 架构组件单元的功能。<br>• AuC 由 HLR 用于对用户进行身份验证。<br>• EIR 负责维护所有移动号码的列表，根据 IMEI 号码区分被盗设备、当前使用中的设备和非功能设备。 |





![](img/d3b5170e189cada47beca3ef7379bd74_35_0.png)

图 1.5
GSM 服务。

图 1.6 显示了 GSM 频谱。GSM 频谱显示了随扫描和跨度的分辨率带宽 (RBW) 和视频带宽 (VBW)。RBW 是中频 (IF) 路径中的带通滤波器。它是可分离两个信号的最小带宽。视频带宽用于滤除噪声。如图所示，中心频率设置为 935.1991 MHz。

### 1.3.3 2.5G 移动通信

2.5G 移动通信技术于 1995 年开发，支持 64 kbps 的数据速率 [3–5]。这一代移动通信主要由分组无线业务 (GPRS) 主导。GPRS 是 GSM 系统在数据传输速度方面的升级版本。GPRS 对数据传输和 Internet 接入均采用分组交换模式运行。GPRS 架构如图 1.7 所示。

架构实体在表 1.3 [3–5] 中有所描述。GPRS 支持约 115 kbps 的数据速率 [4]。它允许用户同时进行语音呼叫和数据传输。GPRS 的发展是迈向 3G 技术的重要一步。

### 1.3.4 3G 移动通信

3G 移动通信系统支持超过 153.6 kbps 的数据速率 [1–3]。它们为用户提供更好的体验质量，并支持音频、视频、文本和图片等多媒体数据传输。1997 年，WCDMA 被选为 3G 无线接口 [4–7]。CDMA2000 于 2000 年推向市场 [5]。表 1.4 中介绍了 WCDMA 和 CDMA2000 特性的分析。

![](img/d3b5170e189cada47beca3ef7379bd74_36_0.png)

图 1.6
GSM 频谱。

![](img/d3b5170e189cada47beca3ef7379bd74_36_1.png)

图 1.7
GPRS 架构。

表 1.3 GPRS 架构组件的功能

- 无线子系统 (RSS) 由 MS、BTS 和 BSC 组成。
- 具有 GPRS 功能的 MS 持有密钥序列号 (KCSN)，用于用户身份验证和安全目的。
- 网络子系统由服务 GPRS 支持节点 (SGSN) 和 MSC 组成。SGSN 与 BSC 以及其他 SGSN 进行接口连接。
- 包含与 MS 状态、数据压缩和路由详细信息相关的 GPRS 上下文信息存储在 MS 和 SGSN 中。
- EIR 有助于保护安全问题和维护活动。
- 网关子系统由网关 GPRS 支持节点 (GGSN) 和服务 GPRS 支持节点 (SGSN) 组成，并提供 Internet 连接。

表 1.4 WCDMA 和 CDMA2000 的特性

| 特性 | WCDMA | CDMA2000 |
|---|---|---|
| 频谱 | 1.920–1.980 GHz 用于反向链路，2.110–2.170 GHz 用于前向链路 | 可在 400、800、900、1700、1800、1900 MHz 下运行 |
| 带宽 | 5 MHz | 3.75 MHz |
| 码片率 | 3.84 Mchips/s | 3.6864–3.84 Mchips/s |
| 数据传输速率 | 短距离下大于或近似等于 2 Mbps，长距离下 384 kbps | 短距离下大于或近似等于 2.05 Mbps，长距离下 614 kbps |
| 前向链路 | 从 BTS 到 MS | 从 BTS 到 MS |
| 反向链路 | 从 MS 到 BTS | 从 MS 到 BTS |
| 调制类型 | 前向和反向链路均采用正交相移键控 (QPSK) 调制 | 前向链路采用 QPSK 调制，反向链路采用二进制相移键控 (BPSK) 调制 |
| 多速率传输 | 传输少量数据时使用单个码，传输大量数据时使用多个码 | 对于 307–5 kbps 的数据传输速率，使用 4 到 256 之间的可变扩频因子 |

来源：Kamal, R. 《移动计算》，牛津大学出版社，英国牛津，2008年。

3G 提供了传输语音数据（如电话呼叫）和非语音数据（如上传和下载信息、电子邮件交换和即时消息）的能力。图 1.8 展示了带有扫描和跨度的 WCDMA 频谱，包括 RBW 和 VBW。如图所示，中心频率设置为 999.989 MHz。对于 WCDMA 频谱，RBW 和 VBW 均为 20 kHz，如图 1.8 所示。

### 1.3.5 4G 移动通信

4G 移动通信于 2010–2012 年部署 [3–8]。它支持高速多媒体数据传输、高清晰度电视 (HDTV) 内容和高速 Internet 接入 [8]。它随时随地提供无缝 Internet 接入。4G 提供一个

![](img/d3b5170e189cada47beca3ef7379bd74_38_0.png)

图 1.8
WCDMA 频谱。

可信网络、更好的服务质量、增强的移动性和高安全性 [8]。主导 4G 的技术如下 [8]：

- 微波接入互操作性 (WiMAX) 高级版
- 长期演进 (LTE) 高级版

WiMAX 高级版的特性在表 1.5 中介绍。LTE 高级版的特性在表 1.6 中介绍。

4G 是一个完全基于 IP 的集成系统，互联网工作通过有线和无线网络的结合来实现，包括计算机、消费电子、通信技术，并能够在室外和室内环境中分别提供 100 Mbps 和 1 Gbps，具有更好的服务质量 (QoS) 和改进的安全性，以可负担的成本和单一账单随时随地提供各种服务 [8]。

表 1.5 WiMAX 高级版的特性

| 特性 | 定义 |
| :--- | :--- |
| 频谱 | 可以是 450–470 MHz、698–960 MHz、1.710–2.025 GHz、2.110–2.200 GHz、2.300–2.400 GHz、2.500–2.690 GHz 或 3.400–3.600 GHz |
| 复用 | 频分双工 (FDD) 和时分双工 (TDD) |
| 调制 | 正交相移键控 (QPSK) |
| 信道带宽 | 5–20 MHz |
| 编码器类型 | 信道编码器 |
| 上行链路功率控制 | 同时使用闭环和开环功率控制 |
| 应用 | 移动无线 Internet 接入、流式多媒体、视频、HDTV、数据、宽带 Internet 接入 |

表 1.6 LTE 高级版的特性

| 特性 | 定义 |
| :--- | :--- |
| 频谱 | 100 MHz |
| 上行链路数据速率 | 500 Mbps |
| 下行链路数据速率 | 1 Gbps |
| 频谱效率 | 上行链路 15 bps/Hz，下行链路 20 bps/Hz |
| 上行链路功率控制 | 分数路径损耗补偿 |
| 时延 | 10 ms 用户平面和 50 ms 控制平面 |
| 应用 | 流式多媒体、视频、HDTV、Internet 接入 |

![](img/d3b5170e189cada47beca3ef7379bd74_39_0.png)

图 1.9
LTE 频谱。

图 1.9 展示了带有扫描和跨度的 LTE 频谱，包括 RBW 和 VBW。如图所示，中心频率设置为 2.001091 GHz。对于 LTE 频谱，RBW 和 VBW 均为 180 kHz。

### 1.3.6 5G 移动通信

为满足用户对高速移动通信的需求，第五代 (5G) 移动通信作为一个有前景的研究领域被引入。显然，它应适用于各种无线接入技术，同时考虑到向 5G 的平稳过渡，以便 5G 能为当前全球运营商带来更好的利润；此外，互操作性将变得更加可行。应该有一个适用于所有技术的通用平台，以便为各种无线接入技术 (RAT) 构建实用的 5G。第五代移动通信是一场无线竞赛，将由大面积同步码分多址 (LAS-CDMA)、正交频分复用 (OFDM)、多载波码分多址 (MC-CDMA)、超宽带 (UWB)、本地多点分发系统 (network-LMDS) 和互联网协议第 6 版 (IPv6) [9,10] 支持。IPv6 是在 4G 和 5G 上运行的基本协议 [10]。5G 移动通信系统是一个全 IP 基础的系统。在 5G 中，基于 IP 的移动应用和服务，如移动门户、移动商务、移动医疗、移动政务等，可通过云计算资源 (CCRs) [9] 获得。云计算是一种按需网络访问可配置计算资源（如网络、服务器、存储、应用程序和服务）的技术。云计算使用户能够将数据存储并使应用程序在远程云服务器上运行。一旦 4G 技术及其局限性变得清晰并得到实践，5G 的重要性就可以被理解。因此，典型的 5G 概念应在 2020 年左右引入。

### 1.3.7 移动通信各代的比较

移动通信各代的比较分析在表 1.7 [1–10] 中介绍。

## 1.4 移动操作系统

移动操作系统（或称移动 OS）为操作智能手机、平板电脑或其他移动设备提供平台 [11]。当今的移动 OS 兼具个人电脑的功能以及触摸屏、蓝牙、Wi-Fi、GPS、用于静态和动态图像的摄像头、视频和音频录制、视频和音频播放器以及许多其他属性。移动 OS 随代际发展推动了移动设备功能的增强，并促使智能手机从普通手机演变而来。此处介绍了移动 OS 各代的简要历史 [11]。

- 1979–1992 年期间，移动电话使用嵌入式系统来控制其功能。
- 1993 年，第一款配备触摸屏、电子邮件和个人数字助理 (PDA) 功能的智能手机推出。
- 1996 年，运行 Palm OS 的 Palm Pilot 1000 PDA 问世。同年还推出了 Windows CE 便携式 PC 设备。
- 1999 年，Nokia 540 OS 推向市场。
- 2000 年，推出了 Symbian OS。
- 2001 年，Kyocera 6035 作为第一款运行 Palm OS 的智能手机推出。
- 2002 年，第一款 Blackberry 智能手机推出。
- 2005 年，Nokia 为第一款互联网平板 N770 发布了 Maemo OS。
- 2007 年，搭载 iOS 的 Apple iPhone 推出。
- 2008 年，HTC 推出了 Android 1.0。
- 2009 年，Palm 推出了 webOS 3.0，三星推出了 Bada OS。
- 2011 年，第一款搭载 Linux 操作系统的移动设备推出。





### 表 1.7 移动通信历史与现状

| 代际 | 1G | 2G | 2.5G | 3G | 4G | 5G |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 开始时间 | 1985 | 1992 | 1995 | 2002 | 2010-2012 | 预计 2020 年上市 |
| 驱动技术 | 模拟信号处理 | 数字信号处理 | 分组交换 | 智能信号处理 | 智能软件自动配置 | 分组交换 |
| 代表性标准 | AMPS, TACS, NMT | GSM, TDMA | GPRS, I-Mode, HSCSD, EDGE | IMT-2000 (UMTS, WCDMA, CDMA2000) | OFDM, UWB | OFDM, MC-CDMA, LAS-CDMA, IP-v6 |
| 无线电频率 (Hz) | 400 M-800 M | 800 M-900 M | 1800 M-1900 M | 2G | 3G-5G | 大于 4.9G |
| 带宽 (bps) | 2.4 Kbps-30 Kbps | 9.6 Kbps-14.4 Kbps | 171 Kbps-384 Kbps | 2 Mbps-5 Mbps | 10 Mbps-20 Mbps | 高于 1 Gbps |
| 复用技术 | FDMA | TDMA, CDMA | TDMA, CDMA | CDMA | FDMA, TDMA, CDMA | LAS-CDMA, MC-CDMA |
| 蜂窝覆盖 | 大区域 | 中区域 | 中区域 | 小区域 | 微区域 | |
| 核心网络 | 电信网络 | 电信网络 | 电信网络 | 电信网络，部分 IP 网络 | 全 IP 网络 | 全 IP 网络 |
| 服务类型 | 语音 单一服务 点对点 | 语音 SMS 单一媒体 点对点 | 数据服务 语音 SMS 单一媒体 点对点 | 语音数据 部分多媒体 点对机 | 多媒体 机对机 | 动态信息访问 具有人工智能功能的可穿戴设备 |

- 2012 年以 Mozilla 推出 Firefox OS 为标志。
- 2013 年，推出了 Linux 的 Ubuntu Touch 版本，Blackberry 还为智能手机推出了其新操作系统 Blackberry 10。

移动操作系统执行资源分配和管理，并提供一个运行操作移动设备软件的平台 [11]。

### 1.4.1 Windows CE 操作系统

Windows CE 操作系统由 Microsoft [1] 推出。其正式名称为 Windows Embedded Compact。它是一种适用于手持设备和嵌入式系统的实时操作系统。Windows CE 适用于存储容量减少且运行内存低于 1 MB 的设备。许多平台已在 Windows CE 平台上开发，其中包括 Microsoft 的 AutoPC、Pocket PC 2000、Pocket PC 2001、Windows Mobile 2003、Windows Mobile 5.0、Windows Mobile 6、Smartphone 2002、Smartphone 2003、Windows Phone 以及许多其他嵌入式和手持设备。Windows CE 操作系统的一些功能如下 [1]：

- 它是 32 位操作系统。
- 它非常适合多种处理器架构。
- 它是针对特定硬件集编译的。
- 源代码包含在内核中，包括硬件抽象层。
- 内存空间被分区。
- 它支持大容量存储介质。
- 它包含支持较大文件大小的文件系统。
- 电池耗尽时，文件和数据保存在闪存文件系统中。
- 它支持蜂窝网络连接。

### 1.4.2 Mac OS X

Mac OS X 用于 Apple iPhone [1]。该操作系统包含四层。第一层提供基本服务，第二层负责核心服务，第三层支持媒体功能，第四层称为触摸层。操作系统大小为 500 MB，但可能因操作系统版本而异 [1]。它们支持高效且快速的用户界面。

### 1.4.3 Symbian 操作系统

Symbian 操作系统广泛应用于智能手机 [11]。它与桌面操作系统非常相似 [1]。它是一种专为智能手机设计的开源操作系统。它支持抢占式多任务处理、多线程和内存管理。它非常注重内存节约。Symbian 操作系统支持基于事件的处理，当应用程序与事件无关时，处理器会被关闭。这种技术有助于降低功耗并延长电池寿命。Symbian 操作系统的一些功能如下 [11]：

- Symbian 的应用程序开发语言包括 Personal Java、Java JVM、Java 微型版、JavaPhone、Symbian C/C++、Adobe Flash、Web Runtime 等。
- Symbian 操作系统支持 Linux、Mac OS、MeeGo 和 Maemo。
- 它支持维护联系人列表、对讲、幻灯片放映、电子邮件下载、通讯录、电子表格、日历、备忘录、互联网浏览、文字处理器、文本转语音转换器、Adobe Reader、音乐和视频播放器。

### 1.4.4 Android 操作系统

Android 操作系统作为开源操作系统推出，但运行在 Android 设备上的大量软件（如 Play Store、Google Search、Google Play Services、Google Music 等）均属受许可软件 [1]。Android 1、1.5 和 1.6 版本仅用于手机，Android 2.x 除手机外还用于平板电脑，但 Android 3.0 仅针对平板电脑开发，未在手机上运行 [11]。目前使用的最新 Android 版本是 Android 4.4。Android 在全球市场占有率为 52.5% [11]。Android 操作系统的一些功能如下 [1]：

- 支持 ARM、MIPS 和 x86 等平台
- 支持 HTML 5、开源 Web 浏览器、Google 地图
- 支持通过移动设备直接将图片上传至 Picasa
- 支持升级的搜索和导航
- 支持屏幕之间的动画以及 2D 和 3D 图形
- 支持多任务处理
- 支持 GPS、加速度计、磁力计、照相机、FM 调谐器、触摸屏功能、动态壁纸以及许多其他功能

### 1.4.5 Blackberry 10

Blackberry 10 是 Blackberry Limited 为 Blackberry 智能手机和平板电脑开发的专有操作系统 [1]。Blackberry 10 操作系统由 Q5、Q10、Z10/Z30 和 P'9982 智能手机等设备支持。该操作系统采用运动与触摸的革命性组合进行导航和控制 [11]。在此操作系统中，返回按钮无功能，任何命令或数据均可在无需按键的情况下输入。仅需按键即可开关设备。Blackberry 10 操作系统支持多任务处理，并提供 Twitter、Facebook、Blackberry Messenger、LinkedIn 等功能。Blackberry 10 支持捕获每张照片的多个帧。软件可轻松修正点击图片的特征。它们还支持视频聊天和 IP 语音呼叫 [11]。

## 1.5 移动通信的应用

移动通信领域的进步催生了最新的技术和设备 [1]。移动通信和计算的历代发展见证了智能手机从手机的演变。这些手机集成了与 PC 之间上传和下载数据、FM 收音机、电视观看、

![](img/d3b5170e189cada47beca3ef7379bd74_44_0.png)

![](img/d3b5170e189cada47beca3ef7379bd74_44_1.png)

图 1.10 移动通信的应用。

### 表 1.8 智能手机功能

| # | 功能 |
|---|---|
| 1 | 它提供与移动服务提供商提供的核心网络的 GSM 或 CDMA 接口 |
| 2 | 它配备键盘，可通过多次按数字键盘来输入文本数据 |
| 3 | 它配备高品质 LCD 屏幕 |
| 4 | 它提供发送和接收 SMS 和 MMS、联系人列表、通话记录、计算器、待办事项列表、闹钟、日历、备忘录、位置检测服务、语音和视频聊天服务等功能 |
| 5 | 这些设备支持 WAP、Wi-Fi 或 Internet，用于访问网页和下载数据 |
| 6 | 提供游戏、电子商务和电子票务等功能 |
| 7 | 提供 MP3 音频和 MP4 视频格式等功能。摄像头用于查看静态图片以及录制视频。这些设备还提供图片编辑功能 |

发送和接收电子邮件、相机以及 Internet 连接 [1]。这些设备通过提供随时随地任何信息，将世界带到用户手中。移动通信的一些应用在图 1.10 中以图示形式展示。

### 1.5.1 智能手机

智能手机是一种具有计算能力的手持设备 [1]。它提供普通手机的功能，并具有各种其他高级功能。智能手机的功能在表 1.8 中列出 [1]。

### 1.5.2 数字音乐播放器

移动通信提供的广泛应用改变了用户娱乐领域以及以数字音乐播放器形式收听音乐的方式 [1]。这些播放器由软件和可携带音乐播放器组成，可以



在移动设备上播放采用 MP3 和 Real-media 等格式编码的音乐文件 [1]。它们使用闪存。存储能力约为 128 MB 到 80 GB，可存储 15,000 多首歌曲。带闪存的播放器可用作存储设备。当今常用的媒体播放器支持视频和音频的播放。播放器市场上的领先设备是 iPod。iPod 是启用闪存的播放器。它们包括视频和音频播放器。当今的 iPod 集成了传输、存储、管理和播放视频及音频以及显示照片的功能。在 iPod 或 PC 上下载的任何媒体文件都可以单向或双向传输。

### 1.5.3 蓝牙和 Wi-Fi

蓝牙版本 1.2、2.1 和 3.0 用于移动设备 [1]。蓝牙 1.2 和 2.1 的数据吞吐量分别为 1 Mbps 和 3 Mbps，可用于传输联系人信息和文件 [1]。蓝牙 3.0 的数据吞吐量为 24 Mbps，能够传输视频文件 [1]。当今流行的 Wi-Fi 版本为 802.11b 和 802.11n [1]。它们支持约 54 Mbps 到 600 Mbps 的数据速率。它使用 2.4 GHz 或 5 GHz 频段 [1]。当两个或多个相互靠近的设备之间传输信息且数据传输速度不重要时（例如手机、打印设备、调制解调器和耳机），蓝牙技术非常有用。它非常适合低带宽应用，例如使用蓝牙耳机传输音频或使用手持计算机、键盘和鼠标传输文件。由于连接速度快、基站覆盖范围更广且相比蓝牙安全服务更强，Wi-Fi 适合构建全规模网络 [1]。

### 1.5.4 GPS

当前移动设备配备全球定位系统（GPS）接收器，可提供位置信息，或可从服务提供商处接收 GPS 位置 [12]。GPS 是一种基于卫星的系统，可提供与位置和时间相关的信息，不受天气条件影响。该系统在军事、民用和商业领域非常有益 [12]。

### 1.5.5 智能系统

具有嵌入式计算能力的智能系统是移动通信的主要应用之一。智能系统可提供对设备的高效远程访问 [1]。这些设备应用范围广泛，在日常生活中有众多应用。一些智能系统如下：

- 智能卡
- 智能标签
- 智能令牌
- 传感器
- 执行器

#### 1.5.5.1 智能卡

智能卡是嵌入计算功能的小卡片。这些卡片能够存储和更新数据。智能卡有两种类型：接触式智能卡和非接触式智能卡 [1]。接触式智能卡芯片上的镀金引脚在插入卡片时可与卡读取器的电路接触 [1]。非接触式智能卡通过无线射频技术与卡读取器通信，只需将其靠近读取器即可。这些卡片包含制造密钥、个性化密钥和使用锁。制造密钥用于唯一标识卡片。服务器使用个性化密钥为不同交易激活卡片。使用密钥用于锁定或解锁卡片。智能卡的应用包括以下内容 [1]：

- 像信用卡或 ATM 卡一样进行货币交易
- 任何交易后存储银行账户余额
- 存储个人身份证、照片或其他个人信息等信息
- 存储持卡人的医疗信息
- 医生用于更快地访问患者的医疗信息
- 组织内员工用于打开安全锁和记录日志
- 学生用于借阅图书馆图书

#### 1.5.5.2 智能标签

智能标签用于识别包裹的内容。例如，图书包装上的条形码标签可识别出版商、书名、作者、出版日期和再版版本。这些标签还可用于识别产品详情和价格。智能标签由处理器、内存、发射器、接收器和天线组成 [1]。这些标签通过接收到的信号充电并使用无线通信。

#### 1.5.5.3 智能令牌

智能令牌用于在进入任何受限区域之前进行身份验证。它由嵌入芯片中的处理器和内存组成。这些是小型系统，几乎和纽扣或笔尖一样大，可用于以下目的 [1]：

- 在进入办公室之前对员工进行身份验证
- 远程开启车门
- 对寄往国防部门的包裹进行身份验证

#### 1.5.5.4 传感器

传感器是能够感知温度、压力、光线、灰尘、烟雾以及与任何物体的距离等物理环境的电子设备 [1]。智能传感器由处理器和内存组成。在移动设备中，传感器可与其他设备及周围环境进行通信。传感器的一些应用如下 [1]：

- 通话时的背景噪声检测和语音增强
- 控制 LCD 屏幕的亮度
- 测量信号强度并增强信号
- 测量角速度
- 开启和关闭设备

#### 1.5.5.5 执行器

执行器通过接收来自中央控制器的信号并激活物理设备来运行。智能执行器接收来自移动设备、计算机或控制器的信号。传感器和执行器共同可用于管理其他系统，例如，用于控制烤箱温度或压力的传感器-执行器对 [1]。

## 1.6 移动通信的挑战

随着便携式计算机使用量的增加以及用户需要不受位置限制地访问互联网，移动通信变得至关重要 [1]。即将到来的技术的有效性在于其提供越来越多创新应用并促进其增长的能力。移动设备预计将实现有效性和便利性的目标。尽管移动设备已取得巨大成功，但它们仍有一些缺点。移动通信面临的缺点或挑战分为以下几个部分 [1, 13]：

- 1. 无线通信
  - a. 网络断开
  - b. 网络带宽
  - c. 高用户集中区域的网络优化
  - d. 可变网络条件
  - e. 安全问题
- 2. 移动性
  - a. 更改网络地址
  - b. 本地迁移
  - c. 位置管理
  - d. 移动网络流量预测
  - e. 移动呼叫准入控制和切换管理
- 3. 资源限制
  - a. 数据存储
  - b. 功耗
- 4. 移动信道模型
- 5. 灾害管理
- 6. 移动数据挖掘
- 7. 服务质量

### 1.6.1 无线通信

移动设备与互联网的通信可以是有线或无线。当移动设备静止时，有线通信提供更便宜、更好的互联网接入 [13]。但由于移动性，这些设备也需要无线通信。无线通信存在多种缺点，例如因网络错误导致的频繁断开、低带宽可访问性以及多变的网络条件。此外，无线通信的安全性比有线通信更脆弱。

#### 1.6.1.1 断开连接

网络故障可能导致移动设备断开连接，这会影响服务质量并阻碍移动用户的体验质量。防止网络断开连接所涉及的方法需要额外投入资源以有效处理断开连接场景 [13]。在断开连接的情况下，往返延迟成本高昂，因为浪费了时钟周期 [1]。与拆分操作相比，能够完全独立执行操作的独立机器更能妥善处理网络断开连接。对于存在断开连接的网络，独立机器是最佳解决方案。

#### 1.6.1.2 低带宽

与有线网络相比，无线网络提供的带宽较低。因此，移动通信极易受到低带宽的影响。可提供给每个用户的带宽取决于共享一个小区的用户数量 [13–15]。为提高网络容量，通常使用数据压缩、将大型应用拆分为较小的应用（称为日志记录）、预取和写回缓存等技术 [15]。

#### 1.6.1.3 高用户集中区域的网络优化

从宽带互联网接入到基本语音呼叫，无线通信正在全球范围内成为人们生活中越来越重要的一部分。遗憾的是，在用户密度高的受限区域（如会展中心、机场、火车车厢、飞机客舱、特殊活动场所和体育场馆）中，无线通信可能会出现技术故障。常见的问题包括容量不足和高干扰 [16]，这些构成了移动通信的主要挑战。

#### 1.6.1.4 可变网络条件

由于移动性，移动设备会遇到多变的网络条件。在离开一个网络收发器范围并进入另一个范围的过程中，它们可能会遇到可以访问多个以可变频率运行的网络收发器的环境 [13]。甚至在从一个区域移动到另一个区域时需要切换接口，这需要更改不同网络的访问协议 [14]。因此，与传统计算相比，这些因素导致了移动通信的复杂性。

#### 1.6.1.5 安全问题

无线通信由于无线链路容易被攻破，更容易受到安全危害的威胁。Kerberos 常被实现以保障安全性



a system. Kerberos allow users to be authenticated without their passwords being exposed over the network [13]. They allow mobile users to authenticate to foreign networks where they are unknown [15]. However, security provided by Kerberos is also limited and is susceptible to offline attacks [13–15].

### 1.6.2 Mobility

Mobile devices are able to change locations unlike static devices. The risk of information loss increases with mobility. The challenges associated with mobility are discussed in the following sections.

#### 1.6.2.1 Changing Network Address

As their location changes, mobile devices use different access points and different addresses. When in active mode, devices cannot be moved to a new address [13]. The address for a host name is cached in the system memory for a long time without the provision of validating the data stored. In the IP, for example, a host name is embedded with its network address. Thus, changing the location means acquiring a new IP name. Some methods for solving address migration are as follows [13]:

- Broadcasting: The broadcast method facilitates a message to be sent to all mobile hosts in the network asking for their current address. But this method is cost-inefficient owing to the increase in the number of messages being sent over the network [13]. To solve this problem, selective broadcast can be advantageous, where broadcast messages are sent only to the hosts that know the sending device previously. Thus with selective broadcasting, the number of messages being sent over the network is reduced.

- Central service: The central service method facilitates the current address of each mobile device in the network to be maintained in a centralized database [13]. The information in the database is periodically updated. Although centralized, this method is advantageous with the usage of database replication, which reduces the possibility of loss of information.

#### 1.6.2.2 Locality Migration

Mobile communication prompts the locations to migrate as the user moves; for example, if the mobile device finds the nearest server over time, there is no restriction that this server will continue to be nearest to the mobile device. Thus, additional cost, power, and time are required to select a new server each time the device moves. In order to eliminate this disadvantage, the service connections may be dynamically moved to servers that are closer to the device [13].

#### 1.6.2.3 Location Management

Location management is an important area of mobile communication [17–20]. In a personal communication services (PCS) network, the service area is divided into a number of location areas. The process of tracking the location of a mobile terminal (MT) is referred to as location management. Basic operations involved in location management are location update and paging. Whenever a mobile terminal enters a location area, a location update is performed. On arrival of an incoming call, the network searches the called MT; this process of searching the called MT is referred to as paging [21–23].

#### 1.6.2.4 Mobile Network Traffic Forecasting

Network traffic forecasting is a significant component of early network deployment and dynamic optimization of network capacity. Advanced network traffic forecasting can lessen the initial network investment costs by better approximation summation and intracell network demand. Short-term traffic prediction results in more optimal beam forms within a cell and better allocation of both intracell and intercell network capacity. Long-term network traffic forecasting is critical for the optimal deployment of network equipment throughout a mobile operator’s coverage area. Short-term network traffic forecasting helps the operators to dynamically optimize capacity within a cell and among cells [21,23–25].

#### 1.6.2.5 Mobile Call Admission Control and Handover Management

A base station blocks new calls and call handoffs during peak times when its reserve capacity, called the guard channel, for new calls and call handoffs is completely filled [24]. By utilizing spare capacity, a cell could accommodate new requests without negatively affecting the service levels of existing requests. With the growth in other types of call classes, or applications, such as e-mail and file downloads, which are less sensitive to latency, a mobile operator might be able to shift capacity from one call class to another without significantly affecting the users’ experience levels during peak times [25]. Future hardware and software advancements could enable channel borrowing between neighboring base stations, thereby increasing a mobile network’s overall utilization. Efficient handoff management prevents call dropping and avoids unwanted interruption of service. By dynamically adjusting the call admission thresholds for new calls and call handoffs, a base station can better utilize its available capacity and potentially increase revenues during peak periods [25,26].

### 1.6.3 Resource Limitation

Mobile devices are resource-constrained in terms of storage capacity and battery lifetime. These constraints are discussed in the following subsections.

#### 1.6.3.1 Data Storage

The memory of mobile devices is finite. Thus, these devices are not capable of storing an unlimited volume of information. This is a major constraint of the mobile devices because, with the increasing usage of mobile devices, the need to store various data in the device memory also increases. Solutions proposed for handling this shortcoming includes offloading the storage to some other device as facilitated by cloud computing, or, more specifically, mobile cloud computing [26].

#### 1.6.3.2 Power Consumption

In the absence of any power outlet or portable generator, mobile devices rely on battery power for functioning [13]. Battery is one of the main alarms for mobile devices. Quite a few solutions have been proposed to enhance the CPU performance and to manage the disk and screen in an efficient manner to reduce power consumption [15]. However, these solutions require changes in the structure of mobile devices, or they require new hardware, which results in an increase of cost and may not be feasible for all mobile devices [15]. The computation offloading technique is proposed to migrate large computations and complex processing from resource-limited mobile devices to resource-rich cloud servers. This avoids lengthy application executions on mobile devices that consume a large amount of power [26]. On the other hand, base stations in a network consume high power. To reduce the power consumption by base stations, various schemes are proposed by Mukherjee and De [27]. To achieve a low-power congestion control scheme, Hung et al. proposed a traffic-based cellular network deployment method [28].

### 1.6.4 Mobile Channel Model

Modeling of a mobile communications channel is one of the most fundamental areas of mobile technology and is essential for the design, evaluation, and testing of mobile systems. Understanding the channel state is also critical for smart antennas [16,21-24]. Among other benefits, more sophisticated channel models could help mobile operators optimize base station deployment and periodically tune base stations’ transmission patterns, which would allow them to increase the usable capacity those stations [26]. To achieve higher mobile network performance levels, channel models need to more accurately estimate the actual channel conditions for initial network planning and continuously update the channel state to adjust a base station’s beam forms [16,21-27].

### 1.6.5 Disaster Management

Because of the sudden occurrence of a natural disaster or an accident, the number of users in a cell within that devastated area increases rapidly. Therefore, the number of call arrivals and call generations increases suddenly in that confined area.

### 1.6.6 Mobile Data Mining

Highly developed data mining could provide a means for better understanding mobile users, enabling mobile operators and other mobile service providers to provide services tailored to specific customer segments and ultimately to individual users. Such efforts could stimulate greater user spending and increase customer satisfaction, thus decreasing customer defection [29].

### 1.6.7 Quality of Service

New QoS measurement tools will help service providers, such as mobile telephone vendors, to better measure and monitor users’ experience with various applications, including voice calls, SMS, email, web browsing, video clips, streaming video, and GPS. The growth of mobile data applications is expected to hurt the capacity of mobile networks and could degrade the quality of experience during periods of peak demand. Acceptance of new mobile services will depend on the quality perceived by end users; this will require providers to have effective tools and methods to monitor and measure services.





## 1.7 结论

移动通信是科学技术领域中主要关注个人和组织通过移动设备进行信息交换方式的主要领域之一。移动通信的发展用移动电话和电子邮件取代了电报和书信的使用。移动通信最近已成为文明的支柱。移动通信技术改善了生活艺术，使生活更加便利。但它也带来了一些挑战。在本章中，我们讨论了移动通信的细节，例如移动通信架构、从1G到5G的移动通信演进、支持移动通信的不同操作系统以及移动通信的应用，并重点介绍了移动通信的几个挑战。

## 问题

- 1. 移动通信与移动计算之间有什么区别？
- 2. 比较2G、3G和4G移动网络。
- 3. 比较TDMA、FDMA和CDMA网络。
- 4. 绘制并解释GSM框图。
- 5. 什么是GPRS网络？SGSN和GGSN有什么优势？
- 6. 绘制并解释移动自组织网络的架构。
- 7. 解释移动无线传感器网络的架构。
- 8. 移动WSN面临哪些挑战？
- 9. 解释HLR和VLR的功能。
- 10. 什么是LTE？解释LTE标准。
- 11. 什么是移动操作系统？解释移动设备中使用的不同类型的操作系统。
- 12. 5G网络相对于3G和4G网络有哪些优势？
- 13. 智能手机有哪些特征？
- 14. 移动通信面临哪些挑战？
- 15. 移动计算面临哪些挑战？
- 16. 解释GPS的工作原理。

## 参考文献

- 1. R. Kamal, 《移动计算》, Oxford University Press, Inc., Oxford, U.K., 2008.
- 2. T. S. Rappaport, 《无线通信：原理与实践》, 第2卷, Prentice Hall PTR, Upper Saddle River, NJ, 1996.
- 3. L. S. Asihho, 《移动技术：从1G到4G的演进》, Electronics for You, 94–98, 2003.
- 4. K. B. Moses, 《移动通信演进》, 现代教育与计算机科学国际期刊, 1, 25–33, 2014.
- 5. P. Kanani, K. Shah, 和 V. Kaul, 《移动网络演进综述：1G到4G》, 科学与研究国际期刊, 3(2), 802–810, 2014.
- 6. S. Ohmori, Y. Yamamoto, 和 N. Nakajima, 《基于宽带接入技术的移动通信未来世代》, IEEE通信杂志, 38(12), 134–142, 2000.
- 7. X. Li, G. Abdullah, S. Rosli, 和 Z. Omar, 《移动无线通信网络的未来》, 载于: IEEE通信软件与网络国际会议, 澳门, 第554–557页, 2009.
- 8. T. Miki, T. Ohyha, H. Yoshino, 和 N. Umeda, 《第四代移动通信系统概述》, 国际通信会议, 2(3), 1551–1553, 2005.
- 9. P. Sharma, 《移动无线通信网络演进：从1G到5G以及下一代通信网络的未来展望》, 计算机科学与移动计算国际期刊, 2(8), 47–53, 2013.
- 10. K. K. Sharma, C. Kumar, 和 D. Kumar, 《5G技术概述》, 信息技术与知识管理国际期刊, 6(2), 171–174, 2013.
- 11. D. Johansen, R. Van Renesse, 和 F. B. Schneider, 《移动代理的操作系统支持》, 载于: M. N. Huhns 和 M. P. Singh (编) 《代理人读物》, 第263–266页, Morgan Kaufmann Publishers, San Francisco, CA, 1997.
- 12. B. Hofmann-Wellenhof, H. Lichtenegger, 和 J. Collins, 《全球定位系统：理论与实践》, Springer Science & Business Media, 2013.
- 13. G. H. Forman 和 J. Zahorjan, 《移动计算的挑战》, 计算机, 27(4), 38–47, 1994.
- 14. M. Satyanarayanan, 《移动计算中的根本挑战》, 载于: 第15届ACM分布式计算原理年会, Santa Barbara, CA, 第1–7页, 1997.
- 15. G. Deepak 和 B. S. Pradeep, 《移动计算的挑战性问题与局限性》, 计算机技术与应用国际期刊, 3(1), 177–181, 2012.
- 16. A. Alexiou, C. Bouras, 和 A. Papazois, 《UMTS组播拥塞控制研究》, 通信系统国际期刊, 22(6), 739–754, 2009.
- 17. A. Mukherjee 和 D. De, 《DAS：异构移动网络中活跃用户智能三维成本效益移动预测》, 计算智能与电子系统期刊, 1(1), 31–47, 2012 (American Scientific Publishers).
- 18. D. De 和 A. Mukherjee, 《基于异构系统中活跃用户移动模式的成本效益位置管理策略》, 载于: IEEE URSI大会及科学研讨会, Istanbul, Turkey, 第1–4页, 2011.
- 19. A. Mukherjee 和 D. De, 《基于飞秒小区的移动网络成本效益位置跟踪策略》, 载于: IEEE控制、仪表、能源与通信国际会议, Calcutta, India, 2014.
- 20. D. De 和 A. Mukherjee, 《覆盖宏小区-飞秒小区网络的一种新型成本效益高速位置跟踪方案》, 载于: IEEE URSI大会及科学研讨会, Beijing, China, 2014.
- 21. S. Tabbane, 《位置跟踪的替代策略》, IEEE选区通信期刊, 15(5), 880–892, 1995.
- 22. R. Khalil, W. Elkilani, N. Ismail, 和 M. Hadhoud, 《经常访问位置的移动用户成本效益位置管理技术》, 载于: 第四届通信网络与服务研究年会, Moncton, NB, Canada, 第259–266页, 2006.
- 23. S. Wu, T. Chow, K. T. Ng, 和 K. F. Tsang, 《基于在线单元概率自组织映射的模式流量负载借用信道分配改进》, 神经计算与应用, 15(3–4), 298–309, 2006.
- 24. T. S. Kim, M. Y. Chung, 和 D. K. Sung, 《三维PCS环境中的移动性与流量分析》, IEEE载运工具技术交易, 47(2), 537–545, 1998.
- 25. H. T. Dinh, C. Lee, D. Niyato, 和 P. Wang, 《移动云计算综述：架构、应用与方法》, 无线通信与移动计算, 13(18), 1587–1611, 2013.
- 26. A. Mukherjee, S. Bhattacherjee, S. Pal, 和 D. De, 《基于飞秒小区的移动网络绿色功耗方法》, 计算机网络, Elsevier, 57(1), 162–178, 2013.
- 27. A. Mukherjee 和 D. De, 《智能、节能和频谱高效绿色移动网络的拥塞检测、预防与避免策略》, 计算智能与电子系统期刊, 2(1), 1–19, 2013 (American Scientific Publishers).
- 28. A. I. Zreikat, K. Al-Begain, 和 K. Smith, 《不同传播环境下CDMA小区的容量/覆盖比较分析》, 无线个人通信, 28(3), 205–231, 2004.
- 29. S. Y. Hung, D. C. Yen, 和 H. Y. Wang, 《将数据挖掘应用于电信流失管理》, 专家系统与应用, 31(3), 515–524, 2006.

# 2 云计算

![](img/d3b5170e189cada47beca3ef7379bd74_55_0.png)

> 云计算：
> 计算世界的一场革命

摘要 云计算是计算领域的一项近期趋势。本章讨论了云计算的演进、架构和应用。讨论了云计算的各个方面，例如安全性、数据管理、能源效率等。还描述了云的不同部署方案。

关键词：云，虚拟化，实用性，资源，服务。

## 2.1 引言

云计算是计算机科学与技术领域的一项演进。在二十一世纪，计算机用户通过轻便便携设备访问互联网服务，因为强大的台式机正经历一个供应短缺阶段。云计算应运而生，成为解决这一问题的方案。云是一种分布式计算范式。它是一组互连且虚拟化的计算机集合，这些计算机被动态配置并作为统一计算资源呈现，按使用付费提供 [1]。云计算被定义为以互联网服务形式交付的应用：数据中心中的硬件和系统软件用于提供这些服务 [2]。云计算是一种先进技术，专注于设计计算系统、开发应用以及利用现有服务构建软件的方式 [3]。它基于动态配置 [3]。在云计算中，资源由云计算供应商按需且按使用付费的基础提供 [3]。在本章中，我们将讨论与云计算相关的演进、架构、应用及其他问题。

## 2.2 云计算的演进

计算范式在六个不同阶段的转变，从简单的哑终端到强大高效的网格和云 [4]。云计算概念的诞生可追溯到1950年，当时人们使用终端连接到由许多用户同时共享的强大大型机。在下一个阶段，几乎每个人都开始拥有个人电脑（PC）用于日常使用，不再需要与任何人共享大型机。正是在第三阶段，计算机网络进入了计算领域。我们可以在PC上工作，并通过本地网络连接到其他计算机以共享资源。第四阶段是互联网时代，本地网络可以连接到其他本地网络以建立全球网络。用户开始通过互联网访问远程应用程序和资源。网格计算在第五阶段作为一种演进出现。网格计算是从多个地点收集计算机资源以实现共同目标。网格可以被视为一种分布式系统，涉及大量文件的非交互式工作负载。网格是一种分布式计算形式。PC被用以透明方式访问计算机网格。随着计算世界的逐步发展，第六阶段见证了以简单且可扩展的方式利用互联网上可用资源。这便被我们称为“云计算”。云计算通常是指通过实时通信网络（通常是互联网）连接的大量计算机。云提供标准接口，但隐藏了所有可用资源、硬件和软件以及服务，这些理想上类似于分布式系统的透明性属性。我们的PC简单地被用作轻量级终端，以访问强大的互联网云，从而让我们利用云。但与作为提供有限计算能力的物理机的大型机不同，云计算为我们提供了互联网的全部能力。图2.1描绘了这种新型计算（即云计算）的演进周期或诞生 [4]。





![](img/d3b5170e189cada47beca3ef7379bd74_57_0.png)

## 2.3 Cloud Computing: What Is It Actually?

用最简单的话来说，云计算被认为是互联网演进的下一个阶段。云提供了一种手段，通过这种手段，从计算能力到计算基础设施、应用程序、业务流程和个人协作等任何东西都可以在需要时作为服务交付给消费者 [5]。

互联网服务是拥有大量用户的最流行应用。Facebook、Yahoo 和 Google 等网站每天被数百万人访问，因此产生了大量有价值的数据（以太字节计），这些数据可用于改进在线广告和用户满意度策略。存储、实时捕获和分析这些数据是所有应用程序的通用需求。为追踪这些问题，最近实施了一些云计算策略。云计算是一种计算风格，其中虚拟化资源通过互联网作为动态可扩展的服务提供给客户。云是指客户从远程托管的应用程序请求的数据中心硬件和软件，通常以数据存储的形式出现。那些公司正在使用这些基础设施来削减成本，通过消除对物理硬件的需求，使它们能够外包数据和按需计算。大规模计算机数据中心的功能是云计算的主要关注点。这些数据中心受益于规模经济，从而降低了带宽、运营、电力和硬件的成本 [6]。

![](img/d3b5170e189cada47beca3ef7379bd74_58_0.png)

图 2.2
云计算解决方案的组件。

“云计算”一词被创造为互联网的隐喻。通常，互联网在网络图中表示为云，如图 2.2 所示。

云计算系统主要由客户端、数据中心和分布式服务器组成。每个组件都有特定的目的，并在提供功能性基于云的算法中发挥重要作用。云计算解决方案的组件在图 2.2 中描绘。

在云计算架构中，客户端是最终用户用来与云上的信息进行交互的设备。移动客户端、瘦客户端和厚客户端是现有客户端的不同类型。移动客户端包括个人数字助理（PDA）或智能手机，例如 Blackberry 或 iPhone。瘦客户端是没有内部硬盘驱动器的计算机。它们让服务器完成所有工作，然后显示结果。厚客户端是使用 Firefox 或 Internet Explorer 等 Web 浏览器连接到云的普通计算机。客户订阅的应用程序所在的服务器集合称为数据中心。但这些服务器并不位于同一站点。它们分布在地理上不同的位置，但最终用户察觉不到这一点。这种云计算架构解决了站点故障问题。例如，Amazon 的服务器遍布全世界。如果 Amazon 的任何一个站点发生故障，整个系统将继续高效运行，因为世界各地许多其他 Amazon 服务器运行完好。分布式服务器的概念是云计算系统成功的基础。

### 2.3.1 Virtualization as a Component of Cloud Computing

云计算实际上旨在向最终用户交付服务。清晰地说，虚拟化可以定义为创建某物的虚拟而非实际版本，例如硬件平台、操作系统、存储设备或网络资源。VMware 为我们提供了实现虚拟化概念的平台。根据专家的说法，当今服务器的架构一次只允许运行一个操作系统 [7]。服务器虚拟化通过将操作系统（OS）和应用软件从物理硬件中抽象出来，解锁了当前市场上服务器传统的一对一架构，从而实现更有益、敏捷和基础的服务器情况。使用服务器虚拟化，多个操作系统可以作为虚拟机在单个物理服务器上运行，每个虚拟机都可以访问原始服务器的计算资源。

#### 2.3.1.1 Characteristics of Virtualized Environments

虚拟化可以创造一种人为视图，即许多计算机是一个计算资源，或者一台机器实际上是许多独立计算机。它可以使单个大型存储资源看起来像许多较小的资源，或者使许多较小的存储设备看起来像一个设备。虚拟化环境的三个主要组件是来宾、主机和虚拟化层。原始环境由主机表示，来宾应在其中进行管理。来宾代表与虚拟化层而非主机交互的系统组件。虚拟化层负责重新创建来宾将在其中运行的相同或不同环境。所有这些不同实现的共同特征是，虚拟环境是通过软件程序创建的。我们当前的技术允许有利可图地使用虚拟化，这些优势一直是虚拟化解决方案的特征。

#### 2.3.1.2 Taxonomy of Virtualization Techniques

分类模型提供了不同虚拟化技术类型的概览。分类模型说明了主要虚拟化领域及其关系。每个领域进一步细分为子类型。

- 机器参考模型：虚拟化方法替换其中一个层并拦截指向该层的调用。因此，层之间的清晰分离简化了它们的实现，只需要模拟接口并与底层层进行适当交互。

- 执行虚拟化：执行虚拟化的实现由操作系统、应用程序或动态或静态链接到应用程序镜像的库在硬件之上进行。这种类型的虚拟化包括旨在模拟与托管虚拟化层的环境分离的执行环境的方法。

- 硬件级虚拟化：计算机或操作系统的虚拟化，计算机硬件虚拟化向用户隐藏计算平台的物理特征，而是显示另一个抽象计算平台。硬件级虚拟化通过计算机硬件提供一个抽象执行环境，来宾操作系统可以在其上运行。在此模型中，主机由物理计算机硬件表示，来宾由操作系统表示，虚拟机由其仿真表示，虚拟机管理程序（VMM）由虚拟机监视器表示。硬件辅助虚拟化是指硬件为构建 VMM 提供架构支持的情况，VMM 可以在完全隔离中运行来宾操作系统。硬件虚拟化技术描述如下：

  - 完全虚拟化：此方法完全虚拟化主物理服务器，以支持应用程序和软件在虚拟化分区上以类似模式运行。完全虚拟化支持未修改的来宾操作系统，其中未修改表示未经过修改以在虚拟机监视器上运行的操作系统内核，因此仍然执行特权操作。完全虚拟化具有以下优势：

    - 现有系统与较新系统结合，同时具备高效性和组织良好的硬件。

    - 该技术提高了公司的整体性能，并减少了对物理空间的需求。

  - 半虚拟化：在半虚拟化中，来宾操作系统的内核被修改以在虚拟机监视器上运行。因此，虚拟机监视器有责任为来宾内核执行任务。半虚拟化具有以下优势：

    - 半虚拟化减少了 VMM 的数量。因此，它显著提高了性能。

    - 许多操作系统可以通过半虚拟化在单个服务器上运行。

  - 操作系统级虚拟化：操作系统级虚拟化旨在获得最佳性能和可衡量性。此方法在操作系统层工作。操作系统实例和物理服务器被虚拟化。这种虚拟化发生在多个隔离分区中。

  - 虚拟机监视器：“虚拟机监视器”构成了虚拟化概念的基础。虚拟机监视器只不过是用于创建和运行虚拟机的计算机软件、固件或硬件。主机是虚拟机监视器在其上运行一个或多个虚拟机的计算机。安装在主机上的每个实例称为来宾机。虚拟机监视器为来宾操作系统提供虚拟操作平台并处理来宾操作系统的执行。虚拟化硬件资源可能由多个不同操作系统的实例共享。虚拟机监视器已被分为两类 [8]：类型 1（原生/裸金属）虚拟机监视器和类型 2（托管）虚拟机监视器。类型 1 虚拟机监视器直接安装在主机硬件上，可以在其上安装各种操作系统，例如 Windows、Linux 和 Unix。因此，来宾操作系统在虚拟机监视器之上的另一级别上运行，而类型 2 虚拟机监视器在常规操作系统环境中运行。操作系统安装在主机硬件上，类型 2 虚拟机监视器应安装在其上。然后将来宾操作系统的实例安装在虚拟机监视器上。因此，以虚拟机监视器层作为独立的第二软件级别，来宾操作系统在硬件之上的第三级别运行。这两类虚拟机监视器在图 2.3a 和 b 中显示。

  - 编程语言级虚拟化：语言是实现以覆盖不同底层机器架构。支持软件是编译器、操作系统和系统运行时软件。编程语言级虚拟化在计算机科学历史上有着悠久的历史，最初于 1966 年用于 BCPL。公共语言基础设施的重要元素之一是支持多种编程语言。它具有以下优势：

    - 它在不同平台上提供统一的执行环境。

    - 可以通过过滤 I/O 操作使其更安全。

![](img/d3b5170e189cada47beca3ef7379bd74_60_0.png)

图 2.3 (a) 类型 1 和 (b) 类型 2 虚拟机监视器。





![](img/d3b5170e189cada47beca3ef7379bd74_61_0.png)

**图 2.4** 网络虚拟化。

- 应用级虚拟化：应用虚拟化是一种将应用与操作系统隔离的虚拟化技术。通过应用虚拟化，一组文件可以独立于操作系统进行分发。应用虚拟化的两种常见类型是沙箱应用和应用流式传输。
- 存储虚拟化：存储虚拟化常用于拥有众多存储系统的场所。它由一组技术构成，在逻辑存储与物理存储系统之间创建抽象层。存储虚拟化允许利用广泛的存储设施，并在单个逻辑文件系统下对其进行表示。它常用于存储区域网络，是一种块虚拟化形式。
- 网络虚拟化：网络虚拟化是一组隐藏网络真实复杂性并将其分解为可管理部分的技术，如图 2.4 所示。通过网络虚拟化，多个网络可以合并为一个网络，或者单个网络可以在逻辑上分离为多个部分。常见的网络虚拟化包括虚拟局域网、虚拟 IP 和虚拟专用网。
- 桌面虚拟化：桌面虚拟化通常称为客户端虚拟化，是一种用于将计算机桌面环境与物理计算机分离的虚拟化技术，如图 2.5 所示。每个用户保留自己的桌面操作系统和应用程序实例，但该堆栈在服务器上的虚拟机中运行，用户可以通过类似旧式终端的低成本瘦客户端访问它。

#### 2.3.1.3 虚拟化与云计算

云计算可以在没有虚拟化的情况下实现 [9]。某些硬件、操作系统和应用集群能够提供云服务，尽管它们复杂且昂贵。它们仅提供有限的功能，但需要大量工作。虚拟化与云计算相互关联，因为 VMware、Microsoft 和 Citrix Systems 等主要虚拟机监控程序供应商强调云的概念。他们已将其产品与支持私有云计算接受的工具和互补技术紧密结合。云计算是一种新兴趋势，将重塑智能计算的世界。尽管出现了许多其他技术，但它与虚拟化紧密结合。

## 2.4 云计算的特征

云计算的特征对于清晰理解云计算概念至关重要。

- 广泛的网络访问：功能通过网络使用标准方法进行访问，这些方法促进异构瘦客户端或胖客户端平台（如笔记本电脑、PDA 和手机）的使用。
- 按需自助服务：用户可以在需要时自动配置服务器时间和网络存储等计算能力，无需与服务提供商进行人工干预。
- 资源池化：服务提供商的计算资源（如存储、内存、网络带宽、处理能力和虚拟机）被汇集，以基于多租户模型为多个用户服务。不同的物理和虚拟资源会根据用户需求快速分配和重新分配。在这种情况下，订阅者不知道或无法控制所提供资源的准确位置，尽管可以指定更高抽象级别的位置；这是位置独立性的一个示例。
- 快速可扩展性和弹性：功能可以快速、弹性且有时自动地配置，以快速扩展，并释放以快速收缩。消费者可以随时以任何数量购买功能，这些功能可用于配置，并且通常看起来是无限的。
- 计量服务：云系统利用适合服务类型的某个抽象级别的计量能力，自动管理和优化资源。通过向用户和服务提供商提供透明度，资源使用情况可以被观察、控制和报告。

## 2.5 相关技术

与云计算相关的不同技术将如下讨论 [10,11]：

网格计算：它是一种分布式计算系统。为了实现共同的计算目标，它协调网络化资源。网格计算是基于计算密集型科学应用开发的。云计算与网格计算非常相似，因为它也使用分布式资源来实现应用级别的目标。在云计算中，虚拟化技术在多个层级上被利用，目的是动态资源配置和资源共享。

公用事业计算：按需资源配置和基于资源使用量的计费由公用事业计算表示。出于经济原因，云计算采用基于公用事业的定价方案。通过基于公用事业的定价和按需配置资源，服务提供商可以通过最小化运营成本来最大化资源利用率。

自主计算：自主计算旨在构建自管理计算系统，以克服现有计算机系统的管理复杂性。尽管云计算具备多种自主特性（如自动资源配置），但其目标是降低资源成本，而不是降低系统复杂性。

虚拟化：虚拟化是一种通过抽象物理硬件的细节，为高级应用提供虚拟化资源的技术。虚拟化服务器通常被称为虚拟机。虚拟化构成了云计算的基础，因为它提供了从服务器集群汇集计算资源，并按需动态配置或释放虚拟资源给应用的能力。

为了实现将计算资源作为公用事业提供的目标，云计算利用虚拟化技术，并与自主计算和网格计算共享某些方面。

## 2.6 云计算架构

### 2.6.1 云计算服务模型

云的不同服务层如图 2.6 所示。服务的详细信息如图 2.7 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_64_0.png)

**图 2.6** 云的不同服务层。

![](img/d3b5170e189cada47beca3ef7379bd74_64_1.png)

**图 2.7** 不同的云服务。

#### 2.6.1.1 软件即服务

软件即服务（SaaS）是一种面向长期目的的服务导向模型。SaaS 旨在为用户提供面向应用和流程的服务，这些服务被实现到云中，并从云的基础架构视图进行托管。SaaS 为注册用户提供特定领域的服务，以便通过 Internet 将应用作为服务使用。但用户可以按使用量付费的方式获取这些服务 [12-15]。

#### 2.6.1.2 平台即服务

平台即服务（PaaS）是一种服务模型，提供各种所需的软件开发生命周期模型，例如设计工具、开发工具、调试工具、测试工具和部署工具。因此，PaaS 的主要消费者是测试人员、设计人员、调试人员以及软件开发人员。大多数 PaaS 云服务提供商将开发人员固定在特定的开发平台上，不允许调试和测试工具直接链接到所提供的较低计算基础架构，尽管可能会提供具有受限功能的编程应用程序接口（API），用于道路和铁路网络控制与组织 [1–3]。

#### 2.6.1.3 基础架构即服务

基础架构即服务（IaaS）将基础架构支持（即计算、存储、操作系统、网络）作为服务提供给用户。IaaS 模型允许客户通过租赁计算资产快速启动新项目。IaaS 云的关键特征是可扩展性和弹性，使计算资源能够上下调整。大多数 IaaS 云服务提供商在客户控制下提供可扩展性，并通过简单的自助服务接口，消费者可以通过该接口请求控制和管理计算以及调整资源。IaaS 也被称为 Rcloud。根据手头的不同资源类型，Rcloud 可进一步分为三个子类别 [12–15]：

- 1. 计算即服务（CaaS）：它为客户提供在虚拟云服务器或虚拟机实例上进行计算的原始能力。CaaS 为用户提供自助服务界面，用于按需动态配置和管理虚拟机实例（即启动、停止、销毁和重启）。CaaS 目录还可能提供面向自动扩展和自动管理服务的自管理导向接口。
- 2. 存储即服务：这是云服务提供商向最终用户提供的按需在线存储服务。该服务按 GB 付费提供。
- 3. 数据库即服务（DaaS）：它是 IaaS 的一个子服务模型，用于标准化控制、操作和访问（即读取、更新、写入和删除）的流程。数据库中的数据由云在云存储中访问，并作为 DaaS 提供给用户。

## 2.7 云计算部署模型

云环境（IaaS、PaaS 和 SaaS）可以使用以下三种主要模型 [1,12–15] 进行部署，如图 2.8 所示：公有云、私有云和混合云。

### 2.7.1 公有云

公有云由客户通过 Internet 共享和使用；例如，Amazon Web Services 是领先的公有云提供商。公有云的优势如下 [16]：

- 成本非常低，因为所有虚拟资源（无论是硬件、数据还是应用）都由云服务提供商提供。
- 存储效率和计算服务。
- 易于连接到云服务器并共享信息。





![](img/d3b5170e189cada47beca3ef7379bd74_66_0.png)

图 2.8 不同的云部署场景。

- 确保资源得到合适的使用，因为客户只需为其所需的服务付费。
- 无论地理区域如何，均可广泛获得。
- 公有云赋能员工，使其即使在办公室外也能高效工作。SaaS 模式确保在提供云端应用软件灵活性的同时，企业能够节省 IT 支出。

缺点包括以下内容：

- 应用程序种类繁多，例如 Microsoft–Amazon 不兼容
- 安全问题

### 2.7.2 私有云

私有云是为限定数量的人员存储托管服务的所有服务网络或数据中心 [16]。当服务提供商使用公有云资源来创建私有云时，它被称为虚拟私有云。无论是私有云还是公有云，云计算的目标都是提供可扩展且易于访问的计算资源和 IT 服务。

### 2.7.3 混合云

有时，私有云可能会出现容量不足的情况。为了解决这个问题，引入了混合云 [12–16]。它是两个或多个云的集成，这些云保持独特的实体，但被绑定在一起。不同类型云的优点和缺点在图 2.9 中展示。

![](img/d3b5170e189cada47beca3ef7379bd74_67_0.png)

图 2.9 不同类型云的优点和缺点。

### 2.7.4 公有云与私有云

私有云的理由：

- 为了可靠性和实时性能，需要服务级别协议。
- 有价值数据的安全性和隐私是重大问题。
- 共享模型的成本节约已实现。
- 存在供应商锁定的潜在风险。

## 2.8 云计算问题

### 2.8.1 调度

在云环境中，会对不同类型的作业调度算法进行适当修改并应用。作业调度算法的主要目标是提高性能和服务质量，同时保持作业之间的效率和公平性，并降低执行成本 [17]。传统的作业调度算法无法在云环境中提供调度。云计算中的作业调度算法可分为两大类 [17]：

- 1. 批处理模式启发式算法
- 2. 在线模式启发式算法

![](img/d3b5170e189cada47beca3ef7379bd74_68_0.png)

图 2.10 作业调度系统架构。

在批处理模式启发式调度中，作业在到达系统时被收集。调度算法在固定时间后开始工作，例如轮转算法。在在线模式启发式算法中，作业一到达系统就立即单独调度。由于云环境的异质性和处理器速度的变化，在线模式算法更适合云环境，例如最适合任务调度算法。

图 2.10 显示了作业调度系统的中间层架构，该架构在负载不足和过载情况下执行云分配。进程迁移处理过载情况。中间层存在于云和客户端之间。中间层接受来自用户的请求并分析云服务器。中间层执行三项主要任务 [17]：

- 1. 执行进程分配并监控云服务器的能力
- 2. 过载情况下的进程迁移
- 3. 用户请求调度

## 2.9 安全与信任

安全是云计算领域的一个主要问题。用户的个人数据是敏感的。在云中存储个人信息需要高度安全性，以防止黑客攻击。此外，在向云传输数据过程中也需要保护。卸载是云计算的一个重要方面。大多数 IT 人员都热衷于将数据卸载到云端，以节省数据存储成本并减少私有服务器的过载。但仍有许多人不愿使用卸载，担心丢失机密信息。然而，对于安全通信，使用 AAA（身份验证-授权-记账），对于数据安全，有多种加密技术可用，例如 AES、3DES 和 Twofish。

信任当然基于过去的经验；它是对他人可靠性的坚定信念。如果系统或人按照我们期望的方式行为或工作，我们就会信任该系统或人。在云计算领域，信任是一个重要参数，因为交互是通过网络进行的。云服务提供商和云消费者之间必须存在可信赖的关系。如果存在云管理器，将云消费者映射到云服务提供商，那么云管理器也必须是可信赖的。

### 2.9.1 信任类型

#### 2.9.1.1 直接信任

如果一个实体通过直接关联或通信信任另一个实体，则这种信任称为直接信任。

#### 2.9.1.2 间接信任

一个实体可以根据他人的建议间接信任另一个实体。如果两个实体没有直接关联，而是通过第三个实体相互了解，则这种信任称为间接信任 [18]。当两个实体之间没有先前的交互时，需要间接信任。因此，信任值将基于观察和建议来计算。

#### 2.9.1.3 混合信任

混合信任 [18] 基于直接信任和间接信任共同计算。在私有云中，所有服务仅提供给可信的消费者/用户。本质上，组织的数据中心向可能在场所内或不在场所内的客户提供云计算服务。相比之下，公有云服务由那些不愿为维护内部基础设施的间接成本付费、而是更愿意支付使用其他组织云基础设施租金的用户/消费者使用。公有云用户默认被视为不可信。在混合云的情况下，用户获得私有云和公有云的综合服务。

## 2.10 能源效率

图 2.11 显示了基于云的系统相对于传统系统的能源影响。

从传统解决方案迁移到基于云的解决方案，直接以以下三种方式影响能源消耗：服务器、制冷和网络。

### 2.10.1 直接能源减少

IT 公司必须制定冗余策略，以保护其数据免受丢失，或设立冗余存储位置，这需要更多的服务器安装。这反过来又创造了对更多服务器的需求。大多数公司并不全天候使用这些服务器是很常见的。因此，这些服务器利用率不足。但是，无论服务器处于工作模式还是空闲模式，其消耗的能量大约是相同的。基于云的解决方案可以通过汇总全球用户的需求来降低能源消耗。在这种情况下，只有那些服务器才能得到合理利用。

| | 选项 1：传统解决方案 | 选项 2：基于云的解决方案 | 云的能源影响 |
|---|---|---|---|
| 服务器 | 大量利用率低且（通常）效率不佳的服务器 | 数量较少的利用率高且效率高的云服务器 | ⬇ |
| 制冷 | 缺乏内部专业人员的低效小规模制冷 | 先进的、持续优化的且高效的制冷系统 | ⬇ |
| 网络 | 显著的网络流量 | 网络流量小幅增加 | ▲ |

图 2.11 使用云节省能源。

### 2.10.2 服务器制冷能源减少

服务器消耗的能量会在服务器所在位置/建筑物中产生热量。这增加了对更强大空调系统的需求。通过大量的研发和创新技术，Google 的数据中心每消耗 1 瓦的直接电力仅需要 0.13 瓦的制冷能量 [19]。

### 2.10.3 网络流量增加导致的能源消耗增加

由于只能通过 Internet 与云通信，网络流量增加，导致额外的能源消耗。但我们可以忽略这种额外的能源消耗，因为上述两点使基于云的结果略好于传统解决方案。

## 2.11 交互性、实时流媒体

交互性是人与计算机软件之间进行的通信过程。在计算机游戏中，玩家始终在与游戏交互。这是交互性的一个现实生活示例。数据库应用程序以及其他财务、工程和交易应用程序也是交互性的良好示例。所有后台应用程序都不是交互式应用程序，因为不需要用户与它们进行交互。最常见的交互式程序是 Web 浏览器。当一个人进行在线交易时，交互式应用程序是 Web 浏览器。云计算有


也成为普通人的日常需求。如果您想与最近的联系人进行视频聊天，有 Skype、Yahoo Messenger 等。在这些情况下，会进行图像的实时流传输以提供无缝连接。云计算提供了一种新方法，即将所需带宽补充到云节点以进行实时通信。这意味着特定用户可能接收来自不同来源的媒体。Multipath RTP（实时传输协议）[20] 可用于优化传输。

## 2.12 Data Management

云计算的主要问题是为将数据存储在云上的用户提供安全保障。云托管公司应维护隐私政策。云中的数据管理是云计算中的一个重要问题。在远程云服务器上存储个人数据会引发关于安全性、隐私性、可信性、数据可移植性和可解释性的各种问题 [21]。

### 2.12.1 Data Storage and Access on Cloud

云使得随时随地存储、检索和访问数据成为可能。例如，Gmail 提供 15 GB 的存储容量，用户可以通过互联网从任何位置访问所有数据。Dropbox、SkyDrive 和 iCloud 是云存储空间的示例。在私有云中，数据存储容量更大。与传统系统相比，人们只需投入更少的资金（按使用付费概念）即可存储大量数据，并可在需要时通过多个应用服务器访问数据 [22]。有时，它会面临带宽和连接问题，但在访问云上的数据时，可以通过将部分数据或全部数据本地存储在基于缓存的非易失性内存中来消除这些问题。

### 2.12.2 Data Portability and Interoperability

在不同应用程序、计算环境或云服务之间迁移数据称为数据的可移植性。云客户不希望被限制在单一云提供商内。他们喜欢在云之间自由移动，从私有云到公有云，再回到私有云。互操作性赋予云用户在不同云服务提供商之间切换的自由，因为其计算需求可能随时间增长或缩减，因此需要进行迁移以降低成本。

## 2.13 Quality of Service

服务质量（QoS）在面向服务的分布式系统中发挥着特殊作用，以有效预留资源。QoS 是分布式系统中最重要的主题，通常被视为实现一定服务性能和可用性的资源预留技术。简单来说，QoS 为不同应用程序提供优先级，以保证预期的性能水平。所需的 QoS 可以通过管理网络上的丢包、延迟、延迟抖动和带宽参数来实现。Dell 提供的软件 Scrutinizer NetFlow Traffic Analyzer [23] 可以快速定位抖动、丢包、延迟或配置错误网络的来源，可视化实时或存档的应用程序流量数据，并在高吞吐量环境中分析流量。

## 2.14 Resource Utilization

计算机自身的资源是特定于该计算机的。另一方面，由其他联网计算机拥有和控制的资源被称为全局资源或远程资源。在云计算环境中，资源可能包括存储空间、处理器等。资源管理涵盖空间管理、进程同步和时间管理。

_资源共享：_ 计算机可以通过在通信网络上发送请求消息向云请求适当的服务。硬件和软件资源都可以高效共享。

_模块化可扩展性：_ 在云计算系统中，无需替换整个系统即可对资源进行模块化扩展，这是内置功能。

_资源利用：_ 资源利用包括以高效有效的方式使本地和全局资源可供用户使用，该过程通过以下方式完成：

- **数据迁移：** 在此过程中，数据通过网络被传输到计算位置进行计算，计算完成后，生成的数据集会被传回数据原始所在位置。这是一种高效利用远程资源的技术。但是，在这种情况下，安全性和可信性是重要因素，因为这些数据可能是机密的，需要防止恶意用户访问。

- **计算迁移：** 在这种技术中，计算而非数据从一个位置迁移到另一个位置。在计算迁移中，当前线程的一部分会被移动到数据所在的处理器上。在远程处理器上，线程部分在数据上执行，这些数据也在云中或远程存储中。这样一来，线程部分的后续访问就变成了本地访问。

- **分布式调度：** 在这种技术中，进程从一个位置迁移到另一个位置。当进程源自的第一台机器或处理器过载，或没有执行该进程所需的必要资源时，进程会被转移到另一个位置执行。

## 2.15 Applications of Cloud Computing

简单来说，云计算被认为是互联网演进的下一个阶段。云计算可以实现从任何位置访问应用程序。在云计算中，虚拟化技术为资源利用提供了良好的支持。

### 2.15.1 Mobile Cloud Computing

简单来说，移动云计算是指一种基础架构，其中数据存储和数据处理在设备之外进行。移动云应用程序为将计算能力和数据存储从手机中移除提供了这种机会。

### 2.15.2 Healthcare

电子健康（E-health）利用无线和移动技术实现健康相关目标，有望成为全球医疗服务领域的下一件大事。多个方面促成了这一转变。这些方面包括移动应用领域的快速突破、将现有电子健康服务与移动健康相结合的机会增加，以及移动蜂窝网络扩展的持续进步。图 2.12 展示了电子医疗系统的场景。

### 2.15.3 Cloud Gaming

云游戏，也称为按需游戏，是一种在线游戏。目前，云游戏有两种类型：涉及视频流的云游戏和涉及文件流的云游戏。云游戏专注于为不同设备上的最终用户提供连续且不间断的游戏能力。很快，诸如基于云的 NVIDIA GRID 等游戏技术将使用户能够直接从网页玩视频游戏。GRID 的云服务器提供 3D 游戏，立即对帧进行编码，并将结果发送到有线/无线互联网连接。

如图 2.13 所示，NVIDIA GRID 提供的游戏即服务相较于传统游戏系统具有巨大的未开发优势。云游戏在质量和经济性方面都具有优势。云游戏采用一种系统，游戏在云服务器上执行，最终用户通过联网的瘦客户端连接。瘦客户端便于携带，并可轻松移植到蜂窝设备等资源受限平台。云游戏使游戏无处不在，开发者可以根据 PC 的不同配置改进游戏。

![](img/d3b5170e189cada47beca3ef7379bd74_73_0.png)

![](img/d3b5170e189cada47beca3ef7379bd74_74_0.png)

图 2.13 使用云计算进行游戏。

### 2.15.4 Storage

API 提供对云存储的便捷访问，但通过卓越的功能，可以获得强大的能力和灵活性。API 可以通过 XML、JSON 或其他编程语言访问。云存储既可用于访问静态对象，也可用于数据存储。Big Query 和 App Engine 是一些流行的云存储服务。身份验证、速度和灵活性是使用云存储服务访问数据的优势之一。

## 2.16 Conclusion

云计算在计算领域带来了一场革命。云是一组计算机集群，拥有几乎巨大的存储容量、无限的资源和处理能力。云计算与公用事业计算相关，其中服务作为公用事业提供给用户，用户按使用付费。在本章中，我们讨论了云计算的演进、架构和应用。本章还描述了创建云环境的案例研究。

## Questions

- 1. “云计算”是什么意思？云计算的组件有哪些？
- 2. 什么是虚拟化？云计算与虚拟化有何关系？
- 3. 解释云计算的服务模型。
- 4. 讨论云计算的特点。





- 5. 解释云的部署模型。
- 6. 讨论云计算中不同类型的信任。
- 7. 如何在云计算中实现能源效率？
- 8. 描述云计算的数据管理和资源利用方案。
- 9. 描述移动云计算的面向服务架构。
- 10. 你所说的移动云计算的代理-客户端架构是什么意思？请用示例说明。
- 11. 讨论云计算的各种应用。

## 参考文献

- 1. R. Buyya, J. Broberg, and A. M. Goscinski, 《云计算：原理与范式》, John Wiley & Sons, Hoboken, NJ, 2010.
- 2. B. Sosinsky, 《云计算圣经》, John Wiley & Sons, Indianapolis, IN, 2010.
- 3. R. Buyya, C. Vecchiola, and S. T. Selvi, 《精通云计算》, Tata McGraw-Hill Education, New Delhi, India, 2013.
- 4. J. Vaas and J. Zhang, 云计算：新酒还是仅仅是新瓶？ IT Professional, 11(2), 15–17, 2009.
- 5. J. Hurwitz, R. Bloor, M. Kaufman, and F. Halper, 《傻瓜云计算》, John Wiley & Sons, Hoboken, NJ, 2009.
- 6. M. Armbrust, O. Fox, R. Griffith, A. D. Joseph, Y. Katz, A. Konwinski, G. Lee 等, 云端之上：云计算的伯克利视角, 报告编号 UCB/EECS-2009-28, Berkeley, CA, 2009.
- 7. K. Barr 等, VMware移动虚拟化平台：你口袋里是个虚拟机监控程序吗？ ACM SIGOPS 操作系统评论, 44(4), 124–135, 2010. http://www.vmware.com/virtualization/.
- 8. G. J. Popek and R. P. Goldberg, 可虚拟化第三代架构的形式化要求, ACM通信, 17(7), 412–421, 1974.
- 9. R. Uhlig, G. Neiger, D. Rodgers, A. L. Santoni, F. C. Martins, A. V. Anderson, S. M. Bennett, A. Kagi, F. H. Leung, and L. Smith, Intel虚拟化技术, 计算机, 38(5), 48–56, 2005.
- 10. L. Badger, T. Grance, R. Patt-Cornell, and J. Voas, 云计算概要和建议草案, NIST特刊, 800-146, 美国国家标准与技术研究院, Gaithersburg, MD, 84页, 2011年5月, http://csrc.nist.it.psu.edu/viewdoc/download?doi=10.1.1.232.3787&rep=rep1&type=pdf.
- 11. Q. Zhang, L. Cheng, and R. Boutaba, 云计算：现状与研究挑战, 互联网服务与应用期刊, 1(1), 7–18, 2010.
- 12. M. Armbrust, A. Fox, R. Griffith, A. D. Joseph, R. Katz, A. Konwinski, G. Lee 等, 云计算视角, ACM通信, 53(4), 50–58, 2010.
- 13. M. D. Dikaiakos, D. Katsaros, P. Mehra, G. Pallis, and A. Vakali, 云计算：面向IT和科学研究的分布式互联网计算, IEEE互联网计算, 13(5), 10–13, 2009.
- 14. K. Chard, S. Cato, O. Rana, and K. Bubendorfer, 社交云：社交网络中的云计算, IEEE第三届国际云计算会议, Miami, FL, 第99–106页, 2010.
- 15. D. Durkee, 为什么云计算永远不会免费, Queue, 8(4), 20, 2010.
- 16. B. Sotomayor, R. S. Montero, I. M. Llorente, and I. Foster, 私有云和混合云中的虚拟基础架构管理, IEEE互联网计算, 13(5), 14–22, 2009. https://www.eucalyptus.com/news/security-software-giant-t-secure-selects-eucalyptus-systems-private-and-hybrid-cloud.

- 17. S. Ghanbari and M. Othman, 云计算中基于优先级的作业调度算法, 工程程序, 50, 778–785, 2012.

- 18. K. Govindan and P. Mohapatra, 移动自组网络中的信任计算与信任动态：一项综述, IEEE通信调查与教程, 14(2), 279–298, 2012.

- 19. Google: Google应用：云中的能源效率, 第1–6页, 2012. http://static.googleusercontent.com/media/www.google.com/en/us/green/pdf/google-apps.pdf.

- 20. S. Ahsan, J. Ott, T. Karkkainen, V. Singh, and L. Eggert, 多路径RTP. 互联网草案, IETF, Toronto, Canada, 2014年7月23日.

- 21. D. J. Abadi, 云中的数据管理：局限性与机遇, IEEE数据工程通报, 32(1), 3–12, 2009. http://www.ipms.fraunhofer.de/en/press-media/press/2014/2014-06-16.html.

- 22. D. Agrawal, S. Das, and A. El Abbadi, 大数据与云计算：现状与未来机遇, 在《第14届扩展数据库技术国际会议论文集》中, ACM, Gwangju, South Korea, 第530–533页, 2011.

- 23. G. Huang, 高度虚拟企业税收制度的概念分析, 2010. http://www.sonicwall.com/us/en/products/Scrutinizer-Netflow-Analyzer.html.

# 3 移动云计算

![](img/d3b5170e189cada47beca3ef7379bd74_77_0.png)

摘要 移动云计算近来因移动设备功耗较低和开销小而日益流行。基于移动云计算的健康监测、游戏、学习和商务日益重要。本章讨论了移动云计算的变革，包括其架构、优势和应用。移动云计算的各种问题已与解决方案一起进行研究。移动云计算的研究挑战也进行了讨论。

关键词：移动云计算，云，带宽，资源，能源，安全，延迟。

## 3.1 引言

近年来，由于移动网络和技术的巨大发展，移动计算（MC）已成为一个新兴的研究领域。在过去几十年中，人们使用计算机进行计算。根据最近的调查，人们愿意使用笔记本电脑、智能手机、个人数字助理（PDA）、平板电脑、iPad等移动设备，而不是固定的台式计算机。

![](img/d3b5170e189cada47beca3ef7379bd74_78_0.png)

图 3.1
MCC源自MC和CC。

当前智能手机用户基数已达到10亿。因此，通过移动设备进行计算已成为比传统方法更可行的概念。但移动设备存储不足、计算能力有限和电池寿命短等缺点仍然成为MC技术的挑战。

为克服这些挑战，云可以是一个有用的解决方案。云是大量资源虚拟化与分布式计算范式的结合，并融合了软件即服务（SaaS）、平台即服务（PaaS）和基础设施即服务（IaaS）。微软Azure和亚马逊EC2等各种云提供商以“按需”、“使用即付费”的方式提供无缝弹性存储和处理。因此，移动计算与云计算（CC）的集成催生了一种更新更好的技术方法，称为移动云计算（MCC），如图3.1所示。简单来说，MCC只不过是涉及移动设备作为瘦客户端的云计算。在此，数据将从移动设备卸载到云中进行计算或存储。

在本章中，我们讨论了移动社交云的框架及其相关应用和问题，以及该领域的未来前景。

## 3.2 移动云计算的动机

移动云计算被定义为一种丰富的移动计算技术，它控制不同云和网络技术的集成弹性资源，以实现无限的功能、移动性和存储，基于按使用付费原则，通过以太网通道或互联网随时随地为大量移动设备提供服务，不管异构环境和平台[1]。MCC是一种基础架构，其中数据存储和数据处理在移动设备之外但在云内进行。在MCC中，计算能力和数据存储从移动设备转移到云中执行，使移动云应用和移动计算不仅惠及智能手机用户，也惠及更广泛的移动用户[2]。因此，MCC是一种结合移动计算和云计算领域的基础架构，其中数据存储和数据处理都在移动设备之外进行


设备。卸载并不总是指卸载到远程云，也可以是卸载到本地云微数据中心或本地附近移动设备的集体资源。

MCC背后的动机仅仅是消除移动计算的现有缺陷。讨论了移动计算的几种局限性，如下所示 [1–3]：

- 1. 移动设备电池寿命有限：由于设备的移动性，不可能每次都能找到外部电源。移动设备必须依赖内部电池，在大多数情况下，其续航时间只有几个小时。如果计算是连续的或各种应用程序持续运行，电池很快就会耗尽。

- 2. 移动设备存储容量有限：每个移动设备都有有限的内部内存。配置良好的智能手机只有 8 GB 的内部内存，而笔记本电脑有 500 GB 的存储空间。虽然可以使用外部存储进行扩展，但在组织数据备份的情况下，它们是不够的。

- 3. 移动设备处理能力有限：智能手机使用 ARM 处理器，只能运行小型且数量有限的应用程序。虽然笔记本电脑拥有 i3、i5 和 i7 类型的 3G 高性能处理单元，但由于成本高昂，通常价格不菲。处理器是移动设备不可替换的部分，因此如果有人想要升级它，可能无法实现。

- 4. 带宽低：在移动计算中，EDGE、GPRS 和 GSM 技术的带宽非常低。虽然 HSPA、WCDMA、LTE 等 3G 和 4G 技术很流行，但它们仅在有限数量的城市/城镇可用，且成本过高。

所有这些问题只有通过带有 MC 的云平台才能解决。云是一个非常大的、虚拟化的共享资源或基础设施，具有计算、分析和存储大量数据的能力。云以“按需”、“用量付费”的方式为客户提供服务，这很像从服务提供商处使用电力一样。由于云的弹性特性，客户可以根据需求变化获得所需的服务量，并且通过高速互联网连接，用户可以从云服务提供商处获得无缝服务。因此，MCC 比 MC 可行得多。

## 3.3 移动云计算架构

### 3.3.1 面向服务的架构

MCC 的面向服务架构 (SOA) 包含三层 [3]，如图 3.2 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_80_0.png)

图 3.2 移动云计算的面向服务架构。

MCC 的 SOA 包含以下组件 [3]:

- 1. 移动网络：移动网络包含移动设备和网络运营商。移动设备可以是智能手机、PDA、卫星电话、笔记本电脑等。它们通过 BTSs（基站收发台）、接入点或卫星与网络运营商连接。它们建立并控制移动设备与网络运营商之间功能接口的连接。移动设备的请求和信息（例如 ID 和位置）会被传输到网络提供商的中央处理器和服务器。在此，运营商根据 HA（本地代理）和数据库中存储的订户数据，提供 AAA（认证、授权和计费）等各种服务。

- 2. 互联网服务：互联网服务在移动网络和云之间充当桥梁。订户请求通过高速互联网服务传输到云。使用有线连接或先进的 3G 或 4G 技术（如 HSPA、UMTS、WCDMA、LTE 等），用户可以从云获得无缝服务。

![](img/d3b5170e189cada47beca3ef7379bd74_81_0.png)

图 3.3 云计算服务模型。

- 3. 云服务：在收到用户的所有请求后，云控制器处理请求并根据其要求提供服务。云有几个服务提供层，如图 3.3 所示。这些服务层将如下讨论：

  - a. 数据中心层：数据中心为云提供硬件设施和基础设施。在数据中心中，有几台通过高速网络和高功率电源连接的服务器。通常，它们建在人口较少、灾害风险低的地方。

  - b. 基础设施即服务：IaaS 位于数据中心层之上。它以“用量付费”的方式为客户提供存储、服务器、网络组件和硬件。它具有弹性特性，因此基础设施可以根据用户需求动态扩展或缩减。Amazon EC2 和 S3 是 IaaS 的示例。

  - c. 平台即服务：PaaS 为用户提供一个集成环境或平台，用于构建、测试和部署多种应用程序。Java、.NET、PHP 等任何类型的平台均可用。Google App Engine 和 Microsoft Azure 是 PaaS 的示例。

  - d. 软件即服务：SaaS 是由应用服务提供商 (ASP) 提供的一种软件交付模型。软件及其相关数据集中托管在云上。SaaS 可以按需提供多种软件解决方案，例如 CRM、ERP、MIS、HRM 等，无需在客户端进行专用安装。

这样一来，在移动云计算中，数据存储和计算被移至云端，用户可以获得无缝、按需的服务，而无需担心移动设备的电池寿命或处理能力。

### 3.3.2 代理-客户端架构

在此架构中，移动设备不直接连接到云。它们通过 femtocell [4]、cloudlet [5] 或两者等代理连接到云，如图 3.4 所示。MCC 主要涉及广域网 (WAN) 和云。通常，云距离用户较远，因此可能存在延迟或成本效率低下的问题。这些代理可以以高带宽、低延迟和低成本满足用户需求。只有当代理无法满足需求时，请求才会发送到云。该架构如图 3.4 所示。此处，M1、M2、M3 和 M4 是不直接连接到云，而是通过 femtocell、cloudlet 或两者等代理连接的移动设备。

**云微数据中心：** 云微数据中心 [5] 是一种资源丰富的计算机或计算机集群，受信任且与高速互联网连接良好，可供移动设备使用。当用户因延迟或成本不希望将任何任务直接卸载到云时，可以将其卸载到最近的可用云微数据中心。如果设备找不到任何可用的云微数据中心，则它会将请求发送到云，或者在最坏的情况下，使用自身资源完成任务。因此，用户可以通过低延迟、单跳、高带宽、低成本访问云微数据中心来获得实时响应。

**微基站：** 微基站 [4]，广为人知的“家庭基站”，是传统宏基站的最小版本。微基站部署在室内以提供良好的覆盖 [6–8]。移动设备连接到微基站，而微基站

![](img/d3b5170e189cada47beca3ef7379bd74_82_0.png)

图 3.4 MCC 的代理-客户端架构。

与移动网络通过住宅 DSL、有线宽带、光纤或无线最后一英里技术 [9–11] 连接。微基站接入点可以实现 UMTS/HSPA/LTE 和移动 WiMax 等蜂窝技术。因此，它们可以为用户提供无缝的 3G 和 4G 服务，并可用于将移动设备与云微数据中心或云连接。由于它提供更高的带宽，用户将面临极低的延迟来将任务卸载到云或云微数据中心。

### 3.3.3 协作架构

如今，智能手机利用其本地计算、感知、网络和存储能力独立运行。当数据通过集中式服务器或云与其他设备共享时，需要昂贵的上传和下载。协作计算 [3] 可以避免这一问题。在此架构中，移动设备的资源被视为云的一部分来使用。云服务器可能是设备之间协作的控制器和调度器。通过结合智能手机数据和计算，可以生成智能手机云。移动应用程序可以利用这些智能手机云资源，因此在智能手机云中处理移动数据可以消除全球网络的瓶颈以及将数据卸载到远程服务器的限制。在图 3.5 中，展示了 MCC 的协作架构，其中 M1、M2、M3 和 M4 是移动设备，M2、M3 和 M4 已形成一个智能手机云，而 M1 正在使用它。

例如 Android 或 iPhone 等智能手机支持云计算。Hyrax [12] 是一个基于 Hadoop 的平台，支持在 Android 智能手机上进行云计算。Hyrax 允许客户端应用程序方便地利用数据，并在智能手机网络以及手机和服务器的异构网络上执行计算作业。通过随设备数量扩展并容忍节点离开，Hyrax 允许应用程序抽象地且完全像使用云一样使用分布式资源。使用 x86 虚拟机，不同的应用程序可以从 BOINC 服务器运行到 Apple iPhone，这集成了网格计算框架。通过这种技术，iPhone 可以支持 CC 方法。

![](img/d3b5170e189cada47beca3ef7379bd74_83_0.png)

图 3.5 MCC 的协作架构。




## 3.4 平台与技术

### 3.4.1 MCC平台

如今，平板电脑和智能手机是MCC最流行且最有用的平台[3]。BlackBerry、Nokia、Samsung和Google是智能手机的热门开发商。智能手机使用不同的操作系统，例如Research in Motion (RIM)、BlackBerry、Windows™ Mobile®、Nokia Symbian平台，以及UNIX®的变体，例如由Samsung、Motorola和Acer开发的Google Android和Apple iOS，以支持MCC。

### 3.4.2 MCC的赋能技术

改善MCC带宽和网络延迟最有用且最具赋能作用的技术是3G和4G[3]。HTML5和CSS3可以通过允许指定离线支持来改进移动Web应用程序，这使得本地存储成为可能并解决了连接中断的问题。对于Internet应用程序，也使用Web-4.0。跨平台应用程序的另一个赋能因素是嵌入式虚拟化程序，它允许Web应用程序在任何智能手机上运行。

## 3.5 移动增强方法

资源匮乏是移动设备的主要缺点。移动计算增强（或简称增强）是通过利用各种可行的方法、硬件和软件来增加、增强和优化移动设备计算能力的过程。利用MCC的容量和存储，处理能力可以显著提高，这被称为移动增强[13]。图3.6所示的增强方法分类如下：

### 3.5.1 硬件方法

硬件方法通过在移动设备中安装更好的处理器、RAM等来简单地生成高端资源。然而，在许多情况下，安装并不容易，并且变成了专用安装，因此硬件方法不可行。

### 3.5.2 软件方法

- 1. 远程执行和存储：这种方法通过将[14]应用程序资源密集型部分完全或部分迁移到附近的云let、远程云或连接到无缝电源和Internet的资源丰富计算机，来节省移动设备的本地资源。

- 2. 保真度适应：保真度适应[14]在应用程序质量和设备节能之间提供权衡。这里会改变应用程序的质量；例如，YouTube上的视频有不同质量的多个副本。

![](img/d3b5170e189cada47beca3ef7379bd74_85_0.png)

图3.6 移动增强方法。

同一视频的不同质量版本。低质量视频在移动设备上消耗更少的资源和更少的能量。

- 3. 资源感知技术：通过创建资源感知应用程序[14]，资源消耗可以显著降低。移动RAM和相变内存（PCM）属于此类技术。在移动RAM中，电源管理单元维护多种电源状态，如“自刷新”和“断电”，以最大限度地降低功耗，而PCM利用I/O的三种状态（开和关）来存储数据，并具有增强的能耗。智能手机中使用近距离传感器来自动调节屏幕亮度，这也是一种资源感知技术。

- 4. 移动云混合应用程序：移动云混合应用程序[14]在不牺牲应用程序质量的前提下，降低了应用程序的资源和能耗。云资源快速运行应用程序，而减轻的通信开销降低了能耗和总体执行时间。µCloud是一种应用程序框架，它利用云，以最少的组件级通信和依赖性，承诺提供高功能性和资源效率。

## 3.6 移动云计算的问题

由于MCC由两种不同的技术组成，即移动计算和云计算，因此它必须面对多种问题和挑战，例如资源管理、网络和安全管理，以及运营、最终用户和服务级别管理，如图3.7所示。

![](img/d3b5170e189cada47beca3ef7379bd74_86_0.png)

图3.7 移动云计算的问题。

### 3.6.1 运营问题

运营问题[13]包括卸载方法和卸载成本计算。它计算卸载是否具有成本效益。此外，还存在移动性管理和连接协议。

#### 3.6.1.1 卸载方法

##### 3.6.1.1.1 客户端-服务器通信方法

在此卸载过程中，卸载方与替代设备之间使用远程过程调用（RPC）、远程方法调用（RMI）和套接字进行通信。但是，当考虑到设备的临时或移动特性时，这成为一个缺点，因为这些服务需要预先安装在设备上。因此，它限制了设备的移动性。Spectra [13]和Chroma [13]是通过RPC调用本地和远程Spectra服务器中的功能来使用卸载计算的系统。当设备需要卸载时，Spectra客户端会查询一个数据库，该数据库存储Spectra服务器的当前可用性和CPU负载等信息，并根据资源池在运行时决定并执行卸载。

Hyrax [12]是一种基于Hadoop并在Android平台上移植的智能手机应用程序，在数据和计算方面均为分布式。它使用移动设备集群作为资源提供者和移动云。HyraxTube是一种用于分布式移动多媒体搜索和共享的应用程序。它允许用户根据时间、质量和位置搜索多媒体文件。Hyrax具有一个中央服务器，该服务器拥有NameNode和JobTracker实例，并可访问每个客户端移动设备。中央服务器不处理作业，而是协调数据和作业。Hadoop分布式文件系统（HDFS）存储多媒体数据，线程在移动设备上运行。

另一种基于Hadoop的方法[15]提出使用移动设备作为资源提供者。在这里，卸载管理器模块执行与移动设备之间的作业发送和接收，并在替代设备上创建虚拟机。在替代设备上，任务在充当受保护空间的虚拟机上执行，从而确保设备数据的安全性。

"Cuckoo" [16]框架基于Java存根/代理模型。它将任务卸载到运行Java虚拟机的任何资源，例如Amazon EC2、本地小型云、笔记本电脑集群或移动设备。Cuckoo的卸载目标是提高性能并减少电池使用量。在这里，应用程序必须以支持远程和本地执行的方式编写。存在并行性的优势，因为Cuckoo为应用程序的远程版本生成相同的代码，并可以在多核计算机上运行，例如。如果远程资源或网络连接不可用，则应用程序可以完全在本地设备上运行。基于Cuckoo的两个应用程序，“eyeIdentify”和“PhotoShoot”，已实现60%的加速比，并将电池消耗降低到40%。

##### 3.6.1.1.2 虚拟机迁移

实时迁移是指虚拟机（VM）的内存镜像从源服务器转移到另一台服务器，而不会中断执行。

MAUI [17]使用虚拟机迁移和代码分区，这两种方法都能节省能源。在这里，卸载是从设备到本地或远程服务器完成的。MAUI在运行时动态进行代码分区。MAUI决定如果远程服务器上有可用资源，是否卸载应用程序。

Clone cloud [18]是另一种VM迁移技术，其中应用程序的一部分通过3G或Wi-Fi卸载到资源丰富的服务器。在这里，移动应用程序未经修改，不需要任何注释方法，因为使用了克隆设备。“克隆”是在云上创建并在虚拟机上运行的智能手机镜像。与设备相比，克隆具有更好的资源和计算环境。使用成本分析模型来比较云中卸载任务与整体执行之间的成本。Clone cloud已在Android手机上使用运行Ubuntu平台的克隆笔记本电脑，对病毒扫描仪、图像搜索和隐私保护广告等应用程序进行了测试。Clone cloud架构如图3.8所示。

MobiCloud [19]是另一种面向服务的方法，它使用云计算和移动自组网（MANET）。在这里，每个节点都被视为服务节点，根据其计算能力和可用资源，用作服务提供者或服务代理。每个服务节点都作为虚拟化组件纳入云中，并在云中进行镜像。MobiCloud的主要目标是提供安全的服务架构和虚拟可信及预配域。

#### 3.6.1.2 成本效益分析

成本效益分析在MCC中非常重要，用于衡量卸载成本并确定卸载任务是否有益。在Kumar and Lu [20]中，提出了一种计算云成本的模型，分为以下两部分：

- 1. 总拥有成本（TCO）：TCO是一项财务估计，用于确定拥有和管理IT基础设施相关的成本。但是，从云的角度来看，它用于估计云投资的商业价值，并且



![](img/d3b5170e189cada47beca3ef7379bd74_88_0.png)

图 3.8 克隆云架构。

为处理服务成本、网络成本、软件成本、冷却成本、电力成本、设施成本、维护成本和房地产成本。

- 2. 利用成本：利用成本是用户使用资源的实际成本。它是动态弹性的。

Spectra [13] 和 Chroma [13] 是两种采用基于成本效益的云卸载的方法。在 Spectra 中，卸载应用程序与能耗、性能和质量之间存在权衡。Spectra 会持续监控 CPU、电池、网络、缓存等资源。为实现最佳资源放置，使用“自动调优”来根据可用资源维护用户需求、观察执行情况，并维护代理的历史配置文件以供未来研究。Chroma 也使用类似的“策略”，并进行资源监控和基于历史的预测以进行成本估算。Chroma 使用效用函数在功耗和速度等属性之间进行权衡。

Scavenger's [21] 框架使用一个名为调度器的组件，也决定是否应执行卸载。它会考虑各种成本分析因素，例如代理的相对速度和当前利用率、到代理的网络带宽和延迟、任务复杂度以及输入/输出大小。

MAUI [17] 通过序列化对应用程序进行成本效益分析。该分析基于设备的能耗、应用特性和网络特性。

克隆云 [18] 使用“动态分析器”收集数据，随后利用这些数据分析成本和收益。这些数据被输入到“优化求解器”中，以决定是否应执行卸载。成本按执行时间、能耗或资源足迹进行分析。

一种使用参数分析 [22] 的成本模型比较了云和移动设备之间的能耗。参数包括网络带宽 (B)、要传输的字节数 (D)、远程云 (S) 和移动设备 (M) 的速度、计算的指令数 (C)（假设移动版和云版具有相同的指令数），以及移动设备在计算 (Pc)、通信 (Pc) 和空闲 (Pi) 状态下消耗的能量。如果云比移动设备快 T 倍，则节能量将为 (C/M)[P_t - (P_t/T)] - P_a(D/B)。D/B 的比值应小于 C/M，且 T 应足够大。此时，方程给出的值大于零，这意味着节能是可能的。

Puterman [23] 描述了使用随机方法（半马尔可夫决策过程 SMDP）的成本模型。移动云中有三种状态：新服务请求或跨域请求、域内传输服务请求、以及服务离开域。SMDP 基于这三种状态。在此，如果存在整体系统收益，云将接受迁移请求，该收益基于最大化云利润并减少移动用户的开支。关于域内服务从一名服务用户转移到另一名用户通常是否比从移动设备发起的新服务迁移，或从另一个云服务供应域发生的跨域传输产生更多利润，一直存在持续争论。整体系统收益还考虑了云服务器因虚拟镜像占用而产生的 CPU 成本。为计算系统状态及其动作的成本，使用一个名为“奖励”的模型。

#### 3.6.1.3 移动性管理

移动性是 MCC 的主要问题之一，因为移动设备无处不在。某个特定位置可能适合某台设备，但由于位置变化，服务不应中断。移动性是断连的原因之一。在移动性管理中，定位非常重要，可通过两种技术实现：基于基础设施的技术和基于对等的技术。基于基础设施的技术使用 GSM、Wi-Fi、超声波射频、GPS 和 RFID，这些技术较不适合移动云设备的需求。另一方面，基于对等的技术更适合管理移动性，因为相对位置已足够，且可通过蓝牙等短距离协议实现。Escort [24] 代表一种基于对等的定位技术，无需使用耗电的 GPS 或 Wi-Fi。在此，通过音频信令监控用户之间的社交接触，并通过手机指南针和加速度计监控个人的步行特征。不同的相遇会创建各种路径。例如，如果 X 想要定位 Y，且 X 最近遇到了 Z，Z 也遇到了 Y，则路径首先计算到 X 遇到 Z 的点，然后计算到 Z 遇到 Y 的地方。会有许多可能的路径，但会选择最优路径。因此，当移动设备处于移动云中时，可以对其进行定位。

虚拟指南针 [25] 是另一种方法，使用蓝牙和 Wi-Fi 短距离协议构建附近设备的二维重定向。在此，使用对等消息传递通过信号强度测量距离，并传递有关设备邻居及其距离的信息。在移动云中，了解新加入的设备或已返回云中的先前节点将很有帮助。在此，移动云基于蓝牙或 Wi-Fi 构建，因此传递信息并非沉重负担。由于持续扫描，存在能量耗尽的可能性。为消除此缺点，可以使用基于邻居图变化调节扫描间隔的自适应扫描技术。这种调节由中央服务器执行，但在移动云环境下，去中心化方法更好。一种去中心化方法是“朋友雷达” [26]，一种使用 XMPP 的对等技术。只有“已知”联系人或朋友的位置可见，并且它使用 GPS。所有参与设备都是预先已知且受信任的。

MoCA（移动协作架构）[27] 使用组件和代理迁移来支持移动性管理。在此，通过监控用户位置并切换到更适合新位置的应用代理来支持用户移动性。移动客户端查询服务，该服务包含可用应用服务器代理的注册信息，并发现通过移动设备位置确定的最近代理访问协作服务的方式。

#### 3.6.1.4 连接协议

MCC 包含大量协议和技术。Wi-Fi（无线以太网 802.11b）和蓝牙（2.4 GHz ISM 频段）用于短距离连接。对于更长距离，有 2G、3G 和 4G 技术。使用了 GSM、CDMA、EDGE、GPRS、WCDMA、HSPA、HSDPA、UMTS 等不同协议。

### 3.6.2 最终用户问题

最终用户问题与直接移动用户相关。移动用户在使用云时需要解决几个问题：云服务将以何种方式计费？在协作移动云中信用如何表示？如何激励用户在云中共享这些资源？还有许多其他问题。

#### 3.6.2.1 激励方案

会向移动用户提供激励 [28]，以激励他们将资源作为云或贡献给云。在此，资源可能是存储、计算能力、信息、重要结果、许可证密钥等。激励可能是有形的或无形的。有形激励主要是货币性的，而无形激励则是名声、声誉等。有许多可用的资源共享协议，例如志愿者、行动、奖杯、发布价格、现货价格、互惠、声誉等。每种协议都有针对参与者的自身激励方案。

#### 3.6.2.2 展示与可用性

展示和可用性与移动设备的用户界面相关。移动屏幕的大小是一个重要因素。小屏幕耗电较少但难以使用，而大屏幕易于使用但耗电量大。触摸屏设备的可用性优于非触摸屏设备。在触摸屏设备中，轻触优于电容触控。另一方面，非触控设备本质上更难使用。

### 3.6.3 服务级和应用级问题

服务和应用问题与系统的性能和服务质量相关，包括系统的可用性和故障容错。

#### 3.6.3.1 故障容错

故障是由于设备在网络之间移动、与云的网络故障、电池耗尽、硬件故障等原因引起的。Hyrax [12] 基于 Hadoop，通过重新执行和冗余来恢复任务失败。如果一个节点失败，则它将代码复制到另一个节点并完成执行。





通过代理迁移，一个故障代理节点会被云中的另一个服务节点替换，从而解决故障。资源跟踪模型 [29] 使用 JEL API 实现容错。它代表 "join elect leave"。"Join" 操作在新移动节点连接到分布式系统时发出通知。"Elect" 操作选举一个移动节点与其他节点协调。当节点因主动离开或故障而离开时，会发出 "leave" 操作通知，并选举另一个节点来填补其位置。

#### 3.6.3.2 Supporting Performance at Service Level

基于 REST（表述性状态转移）[30] 架构的若干移动应用程序，可以通过接口连接并请求托管在远程云上的服务。计算资源有限、连接频繁中断和带宽低是 Web 服务的约束。可以通过缓存和预取来解决这些问题。这使用户能够在离线模式下完成一定时期的工作。

#### 3.6.3.3 Cloud APIs

云 API 是用于在云计算中构建应用程序或使用云实用程序 [31] 的应用程序编程接口。Funambol Cloud API 是一个跨平台 API，为开发使用图片、联系人、日历等（存储在 Funambol 服务器内）的移动云应用程序和服务提供客户端和服务器端 SDK。Dropbox、OpenNebula 和 Nimbus 是著名云 API 的良好示例。

### 3.6.4 Security and Privacy

将一切都保存在自己的移动设备上是安全可信的，但使用云进行计算和存储仍然是必不可少的。将个人信息、数据和应用程序卸载到远程云以及通信渠道，引发了关于安全、隐私和信任的各种问题。

#### 3.6.4.1 General Cloud Security

将数据卸载到云时需要解决的安全风险如下 [32]：

- 1. 法规合规性：云服务提供商应接受外部审计和安全认证。
- 2. 特权用户访问：当敏感数据卸载到云时，数据可能不再直接受到用户的物理、逻辑和个人控制。
- 3. 数据位置：用户数据的确切物理位置不透明，这可能导致特定机构在本地隐私需求方面的承诺产生混淆。
- 4. 恢复：当发生技术故障或灾难时，云提供商应为数据和服务提供适当的恢复管理方案。
- 5. 数据隔离：由于云数据通常存储在共享空间中，每个用户的数据应通过高效的加密方法与其他用户的数据分开。
- 6. 长期可行性。必须确保即使云公司本身倒闭，用户的数据也能安全且可访问。
- 7. 调查支持：对于多个客户，日志和数据可能存储在一起。因此，预测任何不当或非法活动可能至关重要，但也很困难。

![](img/d3b5170e189cada47beca3ef7379bd74_92_0.png)

### FIGURE 3.9 Cloaking architecture.

#### 3.6.4.2 Security for Mobile User

移动设备通常受到各种恶意代码（如病毒、蠕虫等）的影响。安装和运行 AVG、Kaspersky、McAfee 和 Avast 等安全软件可以帮助消除这些威胁。

#### 3.6.4.3 Privacy

如今，大多数移动设备都使用启用 GPS 的基于位置的服务（LBS）。它会每次都透露用户的当前位置。有时，这会泄露用户的隐私。位置可信服务器（LTS）[3] 用于解决此问题。它在移动设备和 LBS 之间工作，从移动用户获取信息并创建一个“遮蔽区域”。将此“遮蔽区域”发送到 LBS。因此，LBS 只能了解用户的一般信息，但无法识别他们。如图 3.9 所示。

### 3.6.5 Context Awareness

上下文感知是 MCC 的关键问题之一。MCC 涉及移动性、异构环境和技术，因此系统对其上下文或环境保持高度感知非常重要。系统应能够根据环境的变化重新配置或改变自身。

#### 3.6.5.1 Context-Aware Service Provisioning

移动云根据用户的上下文提供服务。它可以感知移动用户的各种属性，例如位置、加速度等。基于这些上下文信息，云为用户提供最合适的服务。上下文元素有四个层次 [33]：

- 1. 监控上下文：指设备的当前监控上下文，监控上下文包括环境和设备设置、用户特定的首选项设置、QoS 等服务上下文信息等。
- 2. 差距类型：当用户将服务从当前服务更改为新服务时，两个服务的上下文之间可能存在差距。该差距可能是功能性或非功能性的。
- 3. 原因类型：单个服务的不同接口和不同实现之间可能存在差距。这些差距是由于服务级别、服务接口级别、服务组件级别和组件实例级别的不匹配而产生的。
- 4. 适配器：需要适配器来消除上述所有原因。

基于这些因素，上下文感知服务提供已构建为三层架构。用户层由运行应用程序的移动设备组成，代理层根据上下文调整服务，服务层部署服务。

在智能接入 [34] 中，上下文信息由终端、部署在用户环境中的传感器节点、网络节点等提供。动态上下文信息（如用户配置文件、终端状态和传感器信息）会提供给移动云。上下文管理架构（CMA）负责获取、处理、管理和传递上下文信息。上下文质量使能器（CQE）控制向移动云提供上下文信息。CMA 包含以下三个组件，如图 3.10 所示。

- 1. 上下文提供者：上下文提供者生成上下文信息。然后将其提供给 CMA 的其他组件。根据上下文请求，建立上下文提供者与其他组件之间的通信。上下文提供者提供静态数据（如终端功能、用户偏好或用户信息）以及动态数据（如用户位置和移动（即速度和方向）以及网络状况等）。
- 2. 上下文代理：上下文代理充当上下文提供者和上下文消费者之间的中间人。存在一个包含上下文提供者可用性和功能信息的注册表。它为上下文提供者提供查找服务，并转发从其接收到的数据。有两种通信模式：异步和同步。在异步模式下，如果特定条件为真，则转发上下文信息。在同步模式下，上下文代理会立即响应上下文信息。它维护一个上下文缓存来存储尚未过期的上下文，以及一个上下文历史记录来存储已过期的上下文。

![](img/d3b5170e189cada47beca3ef7379bd74_93_0.png)

- 3. 上下文消费者：这些是将上下文数据作为其实际功能输入的实体，例如网络服务、面向最终用户的应用程序和服务使能器。

#### 3.6.5.2 Risk Assessment Using Context Awareness

MobiCloud [19] 使用上下文信息，通过虚拟可信和预配域（VTaPD）促进风险评估和路由决策。它可以通过可编程路由器技术创建独立流和不同域，从而在不同域中隔离不同的信息流。因此，用户可以根据上下文在不同的安全域中运行不同的应用程序。设备感知值、位置、邻近设备状态等各种上下文信息会在 VTaPD 中记录，并用于风险管理和入侵检测。

#### 3.6.5.3 Resource and Common Goal Identification Using Context Awareness

上下文管理器可以感知和存储上下文信息，这些信息可供其他组件使用。使用上下文信息，应用程序管理器可以启动、拦截和修改当前应用程序。附近设备的位置和数量被视为主要上下文信息。位置上下文用于追踪用户的移动性，而设备数量用于形成移动云，因此系统知道新节点何时进入或离开系统，并且还可以识别哪个节点是稳定的。这些对于决定新节点是否与其他设备遵循共同的移动模式，从而导致共同活动至关重要。

#### 3.6.5.4 Energy Awareness

由于移动设备的电池寿命有限，能源感知已成为 MCC 的关键问题之一。移动设备的电源有限，持续运行许多应用程序会导致大量电池耗尽。因此，设备的能源分析和能源使用量估算非常重要。在 MCC 中，功耗必须小于所获得的收益。应卸载不必要的软件组件，并将耗能组件重新部署到资源更丰富的主机上。

PowerScope [35] 是一款用于移动应用程序的能源分析工具，它将电源使用情况映射到应用程序和操作系统中的特定代码组件。它允许分析电源耗尽过程，帮助软件开发人员构建节能软件。一些笔记本电脑、微型计算机和数字万用表进行了一项实验，结果表明，使用 PowerScope 在自适应视频流中可以实现 46% 的节能。

PowerSpy [36] 是一种用于 Windows 平台移动设备能源分析的软件方法。它分为两个阶段：跟踪和分析。当应用程序运行时，它会跟踪 CPU 时间、能耗和 I/O 活动等多个因素。在分析阶段，它按 I/O 活动过滤结果。它会估算制造商指定的 I/O 操作的一定能耗，然后将其进行比较。



与记录的能耗相比。差异被标记为CPU线程占用的能量。接下来，能耗被细分到单个线程，假设CPU功耗与在线程上花费的CPU周期数成正比。

能耗估算与能耗剖析正好相反。它是在构建时而非运行时对应用程序进行的事前估算。该估算基于一些上下文参数，例如通过网络交换的数据大小、组件接口的输入、组件接口的调用频率等。能耗估算公式如下 [37]：

System energy cost = Computational energy cost + Communicational energy cost + Overall infrastructure energy cost

其中（计算能耗 + 通信能耗）指的是整体能耗。

### 3.6.6 移动数据管理

云中的数据管理已成为云用户和提供商都面临的关键问题。在远程云中存储个人数据引发了关于安全性、隐私、信任、数据可移植性、可解释性等方面的各种问题。

#### 3.6.6.1 移动云上的个人数据存储

移动设备存储了大量个人信息，例如照片、视频、聊天记录、联系人列表、密码、财务文档、财务记录等。与传统云相比，将所有这些信息保存在移动云中要安全得多。SkyDrive 和 iCloud 是 Apple 和 Windows 平台上的移动云示例。SkyDrive 为用户提供 7 GB 初始免费存储空间，iCloud 提供 5 GB。与传统云相比，这些移动云在数据管理方面更安全、更易于使用，因为在这种情况下涉及的用户数量有限。

#### 3.6.6.2 数据访问

在 MCC 中，由于移动设备的存储、电源和计算能力有限，数据被存储到云中，但仍然有时会面临带宽和连接问题。为了解决这个问题，Koukoumidis 等人 [38] 提出了一种名为“Pocket Cloudlet”的方法。在这里，一种基于非易失性内存的本地存储缓存用于在移动设备中存储部分或完整的云服务。在这里，设备必须事先决定需要本地缓存的云部分。

#### 3.6.6.3 数据可移植性和互操作性

移动云与各种移动设备兼容，例如 Android、BlackBerry、iPhone 等。这些设备具有各种感应能力，因此移动云必须存储各种传感器特定数据。移动云应具有平台独立性，因为它需要与包含大规模服务器的典型云结构以及移动设备进行通信。考虑到数据互操作性，当 Apple 的 iTunes 禁用 Palm Pre 与 iTunes 软件同步多媒体的功能时，Palm Pre 用户 [39] 会遇到问题。在 iPhone 的 Funambol 云服务中，仅允许通过 Apple SDK 和官方客户端同步联系人。虽然可以与 SQLite 数据库同步日历，但 iPhone 必须被解锁，这会导致保修失效。

#### 3.6.6.4 嵌入式移动数据库

嵌入式移动数据库 [40]，或简称移动数据库，无法为用户提供传统数据库的所有功能。移动设备必须轻量，应能够从远程存储库下载数据并在离线模式下运行，应能够在网络再次可用时与企业同步停机期间修改的数据，应具有快速启动时间，等等。移动数据库通常与操作系统和特定应用程序集成，类似于传统数据库，但它们由过程调用直接驱动，并专为持久性媒体的数据存储而设计。SQLite 是此类数据库的示例，用于 Android、iPhone 以及 Mozilla Firefox 等 Web 浏览器。

## 3.7 移动云计算的优势

MCC 有几个有前途的优势，这些优势源于此处讨论的云环境的使用：

- 1. 延长电池续航时间：在 MCC 中，数据存储和处理在设备之外和云中进行，因此它会自动增加设备的电池续航时间。任何大型计算都会迅速耗尽电池，因为它消耗大量电力。观察表明，将大规模矩阵计算等任务卸载到云中可以将电池电量减少 45%，在使用云的国际象棋游戏中，有可能节省 45% 的能源 [17]。因此，卸载和任务迁移是延长移动设备电池寿命的有效解决方案。

- 2. 扩展存储容量：如前所述，存储曾是移动设备的一大限制。但 MCC 提供了大量存储空间。Amazon 的简单存储服务和 Dropbox 是为用户提供存储的云示例。Flickr 是基于 MCC 的照片共享应用程序。即使是 Facebook 应用程序也是基于 MCC 的图像共享示例。

- 3. 扩展处理能力：许多应用程序，例如转码、玩游戏、广播多媒体服务等，需要高处理能力，可以通过将任务卸载到云中来实现。

- 4. 高可靠性：在 MCC 中，数据和应用程序存储在多台计算机上，因此不会发生数据丢失。由于多站点可用性，灾害管理变得更加快速。许多时候，云为音乐和视频等数字内容提供版权，从而防止未经授权的分发。除此之外，云还提供病毒扫描、身份验证、恶意代码检测等安全服务。通过这种方式，MCC 提高了可靠性。

- 5. 按需服务：在 MCC 中，用户可以按需从云中获得无缝服务。由于云的弹性特性，用户无需在其设备上安装专用硬件或软件。一切都可以从云中获得。例如，Android 用户可以随时以“按使用付费”的方式从 Google Play Store 获取他们想要的任意数量的移动应用程序。

## 3.8 移动云计算的应用

由于智能移动设备和云的大量使用，出现了许多 MCC 应用程序。这些应用程序在移动性和可用性方面非常有前景。它们将在以下各节中讨论。

### 3.8.1 移动商务

简单来说，移动商务是电子商务的移动版本。电子商务的每一项功能都可以通过移动设备利用云中的计算和存储来实现。根据 Wu 和 Wang [41]，移动商务是“通过无线技术将电子商务功能直接送到消费者手中，随时随地。”移动商务有很多示例，例如移动交易和支付、移动消息和票务、移动广告和购物等。Wu 和 Wang [41] 进一步报告称，2013 年，29% 的移动用户通过其移动设备购买了 40% 的 Walmart 产品，2015 年将在美国和欧洲通过移动设备进行 671 亿美元的购买。这一统计数据证明了 m-commerce 的大幅增长。在 m-commerce 中，用户隐私和数据完整性是至关重要的问题。黑客总是试图获取信用卡详细信息、银行账户详细信息等安全信息。为了保护用户免受这些威胁，可以使用公钥基础设施 (PKI)。在 PKI 中，使用基于加密的访问控制和过度加密来保护用户访问外包数据的隐私。为了在安全环境中提高客户满意度、客户亲和力和成本竞争力，Dinh 等人 [3] 提出了一个基于 MCC 的 4PL-AVE 交易平台。

### 3.8.2 移动学习

移动学习是具有移动性的电子学习，与电子学习和远程教育完全相关。移动学习是指通过个人移动设备的使用，通过社交和内容交互在多种情境中进行学习。这是一种学习过程，学习者不在固定的预定地点，学习机会由移动技术提供。它包括手持计算机、MP3 播放器、视频播放器、笔记本电脑和手机等便携式技术，这些技术增加了交互性和便携性。传统的移动学习应用程序存在各种限制，例如教育资源有限、传输速率不足、设备和网络成本高等。云的使用消除了这些缺点，并提供了大容量存储、处理能力和更长的电池寿命。GeoSmart 移动应用程序 [42] 是移动学习的完美示例。它是印度尼西亚社区中使用云的在线教育系统。Dinh 等人 [3] 引入了基于 IMERA 平台的情境化移动学习系统，以便学习者远程访问学习资源。Dinh 等人 [3] 介绍了基于 MCC 的移动学习，使用基于开源 JavaME UI 框架和 Jaber 的客户端智能手机软件，这增强了学生和教师之间的通信质量。这些应用程序以视频形式在线提供教育材料，并支持学生-教师交互。在 Rolim 等人 [43] 中，提出了一种实时移动学习方案，其中使用云来增强远程教育系统的性能。





### 3.8.3 移动游戏

游戏一直是移动设备一个非常有趣的功能。但很多时候，游戏需要高处理能力、存储和电池消耗，因此在移动游戏（m-gaming）中，游戏执行完全或部分在云端进行，玩家与移动设备的屏幕界面进行交互。将多媒体代码卸载到云端可降低设备的功耗。MAUI [17] 是一种能量感知机制，可将多媒体代码卸载到云端。但它并不会将所有多媒体代码都卸载到云端。为了减轻卸载成本，它在运行时对多媒体代码进行分区。实验表明，MAUI [17] 在视频游戏中节省了27%的能源，在国际象棋游戏中节省了45%的能源。Dinh 等人 [3] 提出利用渲染自适应技术，这是一种新的基于云的移动游戏，其中游戏渲染参数根据玩家的需求和通信约束动态调整。渲染自适应方法专注于最小化显示列表中的对象数量，并缩放渲染操作的复杂性，以最大化用户体验，同时兼顾通信质量和成本。

### 3.8.4 移动健康监测

如今，对患者进行适当且实时的健康监测是一项非常具有挑战性且重要的问题。在传统的医疗保健系统中，护士监测患者的健康状况，记录数据，并将其转发给医生和其他医务人员。所有这些活动都是手动完成的，这会引入延迟。在紧急情况下，患者的健康状况可能会迅速变化，因此需要无延迟的实时监测。为了实现这一点，传感器云计算 [44–46]（MCC的另一种应用）被引入传统医疗保健系统。由于传感器云计算是无线传感器网络和云计算的结合，传感器节点附着在患者身体上或各种医疗设备上，例如X光、ECG、MRI等。传感器节点将收集数据并立即发送到云端。然后，医生或医务人员可以使用互联网无延迟地访问这些数据。微软的HealthVault和IBM的SmartHealth为全球范围内的大规模健康监测提供了云解决方案。

## 3.9 移动云计算中的研究挑战

MCC提出了许多出色的想法，但仍有一些挑战需要解决。

### 3.9.1 移动设备与云之间的连接

MCC的核心在于移动性。在这里，移动设备连接到远程云。由于持续移动，断开连接成为一个关键问题。假设设备通过3G网络与云连接。现在，如果设备移动到3G网络不可用的地方，与云的连接将中断。Cloudlet [5] 或 Clone cloud [18] 在一定程度上减轻了连接问题，但这主要适用于固定设备，并不总是适用于移动设备。它在购物中心、机场等地方很有用。

### 3.9.2 MCC中的Cloudlet部署

Cloudlet [5] 的部署是MCC中至关重要的支持。在代理-客户端架构中，Cloudlet发挥着至关重要的作用。但是，部署Cloudlet引发了各种问题：Cloudlet应具备多少处理、存储和网络能力？这些资源需求如何取决于所支持的特定应用程序？在考虑用户自然聚集的情况下，它们在短期和长期内如何随时间变化？Cloudlet资源需求在单个用户和用户群体之间如何变化？Cloudlet基础设施可以多么稀疏，同时仍能提供令人满意的用户体验？Cloudlet提供商应采用什么管理政策来最大化用户体验并同时最小化成本？此外，应包含什么样的信任策略用于信任建立或基于声誉的信任？还有更多。这些是在MCC中部署Cloudlet时面临的各种研究挑战。

### 3.9.3 MCC协作模型中的集中化

在MCC协作架构中，Cyrax [12] 为Android设备提供了架构。在这里，移动设备被用作资源提供者，使用一个集中式服务器来控制所有共享和移动。另一方面，Hadoop是一种去中心化的方法。Hyrax基于Hadoop原则。因此，由于集中化，这两者之间存在冲突。

### 3.9.4 MCC中的安全性

安全、隐私和信任 [32] 始终是MCC的关键挑战。尽管已经为MCC开发了多种安全机制，但对许多用户来说，将个人数据卸载到云端仍然不够安全。恶意的虚拟机管理器可能会干扰重要的机密业务交易，因此对云提供商的信任非常重要。Ahmad 等人 [47] 提出了一种基于令牌的授权方案，以提供对移动云资源的安全访问。Rafiq 和 Ahsan [48] 提出了一种用于图书搜索的安全基于云的增强现实方案。

### 3.9.5 MCC中的激励机制

在MCC协作机制中，替代设备会共享其资源以换取某些有形或无形的利益 [28]。但在许多情况下，可能缺乏共同目标。因此，用户可能不会共享其资源。因此，应该有一个良好的激励机制来鼓励用户随时共享其资源。在货币激励的情况下，应该有良好的透明度和易于使用的用户界面。为了高效的资源分配，Ahmed 等人 [49] 提出了一种应用程序迁移方案。

### 3.9.6 MCC中的能源效率

“绿色MCC”如今已成为一个重要的术语。MCC的主要目标是减少移动设备的能源消耗 [37]，使设备更加环保。但在许多情况下，将简单任务卸载到云端所造成的能源消耗和成本，比在设备本身上运行该任务更高。因此，卸载与节能之间必须存在权衡。

### 3.9.7 MCC的商业模式

MCC由两个重要的服务提供商 [3] 组成：移动服务提供商（MSP）和云服务提供商（CSP）。当用户从云端获取服务时，这两个实体都参与其中。假设用户想玩在线游戏。游戏由云端提供，并在云端运行，因此这是CSP的工作。另一方面，用户与云端的连接是由MSP通过互联网完成的。因此，如何在这两个服务提供商之间分配利润是一个问题。因此，必须为MSP和CSP之间的利润分享开发一个良好的商业模式。

### 3.9.8 数据流量管理

数据流量管理是MCC中的另一个重要问题。Bharath 和 Priyadarsini [50] 提出了一种低功耗数据流量管理方法，该方法利用云计算来延长移动设备的电池寿命。在获取多媒体内容时，使用云辅助预取。

### 3.10 结论

在本章中，我们讨论了MCC的特性、架构、优势和应用。MCC是移动计算和云计算的结合。MCC将云计算集成到移动环境中，使用户能够按需利用资源。MCC通过在移动设备外部和云端执行数据存储和数据处理，为移动应用程序和服务提供了简单的基础架构。这反过来减少了移动设备的能源消耗。此外，使用互联网，存储容量和电池寿命有限的移动设备可以访问不同的应用程序，例如m-commerce、m-learning、m-healthcare和m-gaming。资源匮乏、延迟、带宽、移动性管理、安全性、QoS等是MCC中的关键问题。为了解决这些问题，已经开发了不同的方案。但这些困难仍然无法完全消除。我们在本章中讨论了现有的挑战。未来，现有方法将被修改，以更高效、更有效地解决这些问题。

## 问题

- 1. 定义移动云计算。移动计算的局限性是什么？移动云计算如何帮助克服这些局限性？
- 2. 描述移动云计算的面向服务架构。
- 3. 什么是移动云计算的代理-客户端架构？请用示例说明。
- 4. 简要解释移动云计算的协作架构。
- 5. 移动云计算使用哪些平台和技术？





- 6. 讨论移动增强方法。
- 7. 什么是卸载？移动云计算中使用的卸载方法有哪些。
- 8. 解释移动云计算中的移动性管理。
- 9. 讨论向云端卸载过程中需考虑的安全风险。
- 10. 描述移动云计算的上下文管理架构。
- 11. 解释移动云计算的优势。
- 12. 讨论移动云计算的应用。
- 13. 讨论移动云计算的研究挑战。

## 参考文献

- 1. Z. Sanaei, S. Abolfazli, A. Gani, and R. Buyya, 移动云计算中的异质性：分类学与开放挑战, IEEE Communication Surveys and Tutorials, 16(1), 369–392, 2014.

- 2. N. Fernando, S. Woke, and W. Rahayu, 移动云计算：一项调查, Future Generation Computer Systems, 29(1), 84–106, 2013.

- 3. H. T. Dinh, C. Lee, D. Niyato, and P. Wang, 移动云计算调查：架构、应用与方法, Wireless Communications and Mobile Computing, 13(18), 1587–1611, 2013.

- 4. J. Zhang and D. L. Roche, 飞秒小区：技术与部署, Wiley, Chichester, U.K., pp. 1–13, 2010.

- 5. M. Satyanarayanan, P. Bahl, R. Caceres, and N. Davies, 基于VM的移动计算中云小机的论证, IEEE Pervasive Computing, 8(4), 14–23, 2009.

- 6. A. Mukherjee, S. Bhattacharjee, S. Pal, and D. De, 基于飞秒小区的移动网络绿色功耗方法, Computer Networks, Elsevier, 57(1), 162–178, 2012.

- 7. A. Mukherjee and D. De, 面向智能、节能和频谱高效绿色移动网络的拥塞检测、预防与避免策略, Journal of Computational Intelligence and Electronic Systems, American Scientific Publishers, 2(1), 1–19, 2013.

- 8. A. Mukherjee and D. De, 基于飞秒小区移动网络的成本效益位置跟踪策略, in IEEE International Conference on Control, Instrumentation, Energy and Communication, Kolkata, India, pp. 533–537, 2014.

- 9. A. Mukherjee, P. Gupta, and D. De, 基于移动云计算的飞秒小区网络节能卸载策略, in Applications and Innovations in Mobile Computing, Kolkata, India, IEEE, pp. 28–35, 2014.

- 10. A. Mukherjee and D. De, 基于飞秒小区的绿色健康监测策略, in URSIGA, Beijing, China, IEEE, pp. 1–4, 2014.

- 11. A. Mukherjee and D. De, 面向宏小叠加网络的新型成本效益高速位置跟踪方案, in URSIGA, Beijing, China, IEEE, pp. 1–4, 2014.

- 12. E. E. Marinelli, Hyrax: 基于MapReduce的移动设备云计算, Defense Technical Information Center, Ft. Belvoir, VA, 2009.

- 13. N. Fernando, S. Woke, and W. Rahayu, 移动云计算：一项调查, Future Generation Computer Systems, 29(1), 84–106, 2013.

- 14. Z. Sanaei, S. Abolfazli, A. Gani, and R. H. Khokhar, 水平异构移动云计算中需求的三支柱, in Proceedings of the First International Conference on Computing, Information Systems, and Communications (CISC’12), Singapore, May 2012.

- 15. G. H. Canepa and D. Lee, 移动设备的虚拟云计算提供商, in Proceedings of the First Workshop on Mobile Cloud Computing and Services: Social Networks and Beyond, San Francisco, CA, ACM, p. 6, 2010.

- 16. R. Kemp, N. Palmer, T. Kielmann, and H. Bal, Cuckoo: 智能手机计算卸载框架, in Mobile Computing, Applications, and Services, Springer, Santa Clara, CA, pp. 59–79, 2012.

- 17. E. Cuervo, A. Balasubramanian, D. K. Cho, A. Wolman, S. Saroiu, R. Chandra, and P. Bahl, MAUI: 通过代码卸载延长智能手机续航, in Proceedings of the Eighth International Conference on Mobile Systems, Applications, and Services, San Francisco, CA, ACM, pp. 49–62, 2010.

- 18. H. Qi, and A. Gani, 移动云计算研究：综述、趋势与展望, in Second International Conference on Digital Information and Communication Technology and Its Applications, Bangkok, Thailand, pp. 195–202, 2012.

- 19. D. Huang, X. Zhang, M. Kang, and J. Luo, MobiCloud: 面向移动计算与通信构建安全云框架, in Fifth International Symposium on Service Oriented System Engineering, Nanjiang, China, pp. 27–34, 2010.

- 20. K. Kumar and Y. H. Lu, 面向移动用户的云计算：卸载计算能否节省能源?, Computer, 43(4), 51–56, 2010.

- 21. M. D. Kristensen, Scavenger: 高效网络觅食应用的透明开发, in International Conference on Pervasive Computing and Communications, Mannheim, Germany, pp. 217–226, 2010.

- 22. A. Berl, E. Gelenbe, M. Di Girolamo, G. Giuliani, H. De Meer, M. Q. Dang, and K. Pentikousis, 节能云计算, The Computer Journal, 53(7), 1045–1051, 2010.

- 23. M. L. Puterman, 马尔可夫决策过程：离散随机动态规划, John Wiley & Sons, New York, vol. 414, 2009.

- 24. I. Constamadeas, X. Mao, M. Azizyan, and R. R. Choudhury, 你看到鲍勃了吗？：使用手机进行人员定位, in Proceedings of the 16th Annual International Conference on Mobile Computing and Networking, Chicago, IL, ACM, pp. 149–160, 2010.

- 25. R. N. Banerjee, S. Agarwal, P. Bahl, R. Chandra, A. Wolman, and M. Corner, 虚拟指南针：用于感知移动社交互动的相对定位, in Proceedings of the Eighth International Conference on Pervasive Computing, Helsinki, Finland, pp. 1–21, 2010.

- 26. R. Mayrhofer, C. Holzmann, and R. Koprivec, 朋友雷达：迈向私有P2P位置共享平台, in Proceedings of the 13th International Conference on Computer Aided Systems Theory, Las Palmas de Gran Canaria, Spain, pp. 527–535, 2012.

- 27. V. Sacramento, M. Endler, H. K. Rubinsztejn, L. S. Lima, K. Goncalves, F. N. Nascimento, and G. A. Bueno, Moca: 面向移动用户开发协作应用的中间件, Distributed Systems Online, IEEE, 5(10), 2–2, 2004.

- 28. K. Chard, K. Bubendorfer, S. Caton, and O. Rana, 社交云计算：面向社会激励资源共享的愿景, IEEE Transactions on Services Computing, 5(4), 551–563, 2012.

- 29. N. Palmer, R. Kemp, T. Kielmann, and H. Bal, 面向移动性的Ibis：使用网格技术解决移动计算挑战, in Proceedings of the 10th Workshop on Mobile Computing Systems and Applications, Santa Cruz, NY, pp. 171–176, 2009.

- 30. R. Khare and R. N. Taylor, 面向分布式系统扩展表述性状态转移（REST）架构风格, in Proceedings of the 26th International Conference on Software Engineering, Edinburgh, United Kingdom, pp. 428–437, 2004.

- 31. D. Petcu, C. Craciun, and M. Rak, 迈向跨平台云API, in Proceedings of Components for Cloud Federation, Busan, Korea, pp. 166–169, 2011.

- 32. A. N. Khan, M. M. Khai, S. U. Khan, and S. A. Madani, 迈向安全移动云计算：一项调查, Future Generation Computer Systems, 29(5), 1278–1299, 2013.

- 33. H. J. La and S. D. Kim, 感知上下文移动云服务供应的概念框架, in Proceedings of the IEEE Third International Conference on Cloud Computing, Miami, FL, pp. 466–473, 2010.

- 34. A. Klein, C. Mannweiler, J. Schneider, and H. D. Schotten, 移动云计算接入方案, in Proceedings of the 11th International Conference on Mobile Data Management, Kansas City, MO, IEEE, pp. 387–392, 2010.

- 35. J. Flinn and M. Satyanarayanan, Powerscope: 移动应用程序能耗分析工具, in Second IEEE Workshop on Mobile Computing Systems and Applications, New Orleans, LA, pp. 2–10, 1999.

- 36. K. Banerjee and E. Agu, Powerspy: 移动设备细粒度软件能耗分析, in International Conference on Wireless Networks, Communications and Mobile Computing, Maui, HI, pp. 1136–1141, 2005.

- 37. C. Seo, S. Malek, and N. Medvidovic, 分布式Java系统的能耗框架, in Proceedings of the 22nd IEEE/ACM International Conference on Automated Software Engineering, Atlanta, GA, ACM, pp. 421–424, 2007.

- 38. E. Koukoumidis, D. Lymeropoulos, K. Strauss, J. Liu, and D. Burger, 口袋云小机, ACM SIGPLAN Notices, 47(4), 171–184, 2012.

- 39. P. Ganapati, 苹果再次阻止Palm Pre与iTunes同步, Wired.com, 2009.

- 40. W. Li, H. Yang, and P. He, 嵌入式移动数据库的研究与应用, in International Conference on Information Technology and Computer Science, Kiev, Ukraine, pp. 597–602, 2009.

- 41. J. H. Wu and S. C. Wang, 什么推动移动电商？：修订技术接受模型的实证评估, Information & Management, 42(5), 719–729, 2005.

- 42. A. Nugraha, S. H. Supangkat, and D. Nugroho, Goesmart: 云计算中的社交媒体教育, in International Conference on Cloud Computing and Social Networking, Bandung, Indonesia, pp. 1–6, 2012.

- 43. S. M. Butt, 面向计算机科学的云中心实时移动学习系统, GRIN Verlag GmbH, Munich, Germany, 2014.

- 44. C. O. Rolim, F. L. Koch, C. B. Westphall, J. Werner, A. Fracalossi, and G. S. Salvador, 医疗机构患者数据采集的云计算解决方案, in Second International Conference on eHealth, Telemedicine, and Social Medicine, St. Maarten, The Netherlands, IEEE, pp. 95–99, 2010.

- 45. D. De and A. Mukherjee, 基于移动云计算的飞秒小区经济健康监测方案, in Fourth International Advance Computing Conference, IEEE, pp. 385–390, 2014.

- 46. D. De and A. Mukherjee, 基于飞秒云的安全经济分布式诊断与家庭医疗系统, Journal of Medical Imaging and Health Informatics, 5(3), 435–447, 2015.

- 47. A. Ahmad, M. M. Hassan, and A. Aziz, 安全移动云计算的多令牌授权策略, in Second IEEE International Conference on Mobile Cloud Computing, Services, and Engineering, Oxford, United Kingdom, pp. 136–141, 2014.

- 48. A. Rafiq and B. Ahsan, 基于移动增强现实的云计算图书搜索安全动态模型, International Journal of Modern Education and Computer Science, 6(1), 72, 2014.

- 49. E. Ahmed, A. Ahkunzada, M. Whaiduzzaman, A. Gani, S. H. A. Hamid, and R. Buyya, 移动云计算中运行时应用迁移的网络中心性能分析, Simulation Modelling Practice and Theory, 50, 42–56, 2014.

- 50. V. Bharath and K. Priyadarsini, 移动云计算中节能数据流量管理, Energy, 24(1), 59–64, 2014.





# 4 移动云计算中的卸载

![](img/d3b5170e189cada47beca3ef7379bd74_105_0.png)

摘要 移动设备存在电池寿命差、资源有限和存储容量有限的问题。为应对这些限制，需要执行卸载。卸载是指一种机制，其中数据存储和计算在远程云中完成，而不是在移动设备上。因此，设备的电池寿命得以延长，存储和资源限制的困难也被消除。在本章中，我们讨论了卸载及其在能效方面的应用。

关键词：卸载，能源，云，移动云计算。

## 4.1 引言

在云计算时代，人们从不同方面利用云服务，并享受云计算带来的各种益处。云功能可以以多种方式利用：基础设施即服务（IaaS），例如 Amazon EC2；平台即服务（PaaS），例如 Google App Engine 用于构建和交付 Web 应用程序；软件即服务（SaaS），例如电子邮件服务（如 Hotmail）；以及 Web 应用程序（如 Google Docs）。云计算日益增加的商业采用归因于其相对于传统计算的优势，包括降低成本、易于维护和自动扩展。尽管云计算具有综合优势，但移动云计算的全部潜力远未被充分利用。在涉及移动手持设备时，移动设备的计算和存储资源以及由于电池寿命有限而导致的严重功率限制，是导致瓶颈的主要因素。作为分布式计算的卸载可以用于解决此问题。

卸载是指将数据从一台计算机或数字设备转移到另一台数字设备 [1]。卸载是通过将计算迁移到更资源丰富的计算机（如服务器）来增强移动系统这些能力的解决方案。这与传统的客户端-服务器架构不同，在传统架构中，瘦客户端始终将计算迁移到服务器。计算卸载也不同于多处理器系统和网格计算中使用的迁移模型，在该模型中，进程可能为了负载均衡而被迁移。关键区别在于，计算卸载将程序迁移到用户直接计算环境之外的服务器；网格计算的进程迁移通常发生在同一计算环境（即网格）内的一台计算机到另一台计算机之间 [2]。对于移动设备，Kumar 等人 [2] 提出了网络觅食。它被描述为一种通过任务分布来增强移动设备计算和存储能力的机制。

节能资源分配既经济又环保。为了功率优化，Ge 等人 [3] 提出了一种基于博弈论的资源分配方法。在过去二十年中，已有许多尝试使移动设备能够使用远程执行，以提高能效和应用性能 [3,4]。这些方法减少了移动设备上的应用程序执行时间，从而降低了 CPU 和内存的能耗。这些尝试可以分为两种方法。第一种方法涉及将移动代码精细、能量感知地卸载到基础设施 [5]。这种方法依赖于程序员修改程序以处理分区、状态迁移以及适应网络条件的各种变化。应用程序可以只卸载部分方法，这些方法受益于远程执行以节省能源。这种方法也称为部分卸载。例如，媒体流应用程序包含解码器组件和视频播放器组件，前者主要是 CPU 密集型，主要消耗 CPU 和内存的能源。因此，可以卸载这个 CPU 密集型组件，而无需卸载任何屏幕密集型部分。第二种方法是粗粒度任务卸载方案，其中将完整的进程/程序或完整的虚拟机迁移到基础设施，然后程序员不必修改应用程序源代码即可利用计算卸载。这种方法称为全卸载，减轻了程序员的负担。

## 4.2 卸载决策

由于卸载将计算迁移到更资源丰富的计算机，因此涉及关于是否迁移以及迁移哪些计算的决策。关于卸载决策的大量研究存在，旨在（1）提高性能和（2）节省能源。图 4.1 显示了使用或不使用卸载时执行的计算。

### 4.2.1 提高性能

随着应用程序变得越来越复杂，卸载成为满足移动系统响应时间要求的有吸引力的解决方案；例如，导航机器人可能需要在与物体碰撞之前识别该物体；如果机器人的处理器太慢，可能需要卸载计算。另一个应用是上下文感知计算，其中来自 GPS、地图、加速度计和温度传感器等不同来源的多个数据流需要一起分析，以获取用户上下文的实时信息。在许多这些场景中，移动系统的有限计算速度可以通过卸载来增强。

![](img/d3b5170e189cada47beca3ef7379bd74_107_0.png)

图 4.1 (a) 使用卸载到云执行的计算过程。(b) 不使用卸载执行的计算过程。

### 表 4.1 使用的参数

| 参数 | 定义 |
| :--- | :--- |
| $s_m$ | 移动系统的速度 |
| $s_s$ | 服务器的速度 |
| $W$ | 第二部分的计算量 |
| $d_i$ | 数据量 |
| $B$ | 带宽 |
| $P_m$ | 移动系统每单位时间消耗的功率 |
| $P_s$ | 从移动系统通过网络发送数据所需的功率 |
| $P_j$ | 在服务器内执行指令每单位时间消耗的功率 |

为了提高性能而进行卸载的条件可以如下制定 [3]：不失一般性，程序可以分为两部分：一部分必须在移动系统上运行，另一部分可以卸载。这是部分卸载的情况。第一部分可能包括用户界面和处理外围设备的代码。

性能测量和能量计算中使用的参数在表 4.1 中给出。

在移动系统上执行第二部分的时间计算如下：

\( T = \frac{w}{s_m} \) (4.1)

如果将第二部分卸载到带宽为 \( B \) 的服务器，则发送 \( d_i \) 量的数据需要 \( d_i/B \) 秒来发送输入数据 \( d_i \)，忽略网络的初始设置时间。当执行（包括计算和通信）在服务器上可以更快地完成时，卸载可以提高性能。卸载并执行第二部分的时间由总时间 = 通信时间 + 计算时间给出

\( T = \frac{d_i}{B} + \frac{w}{s_s} \) (4.2)

其中 \( (d_i/B) \) 是通信时间。\( (w/s_s) \) 是服务器端的计算时间

如果满足以下条件，卸载将提高性能：

\( T > T' \Rightarrow \frac{w}{s_m} > \left( \frac{d_i}{B} + \frac{w}{s_s} \right) \Rightarrow w \left( \frac{1}{s_m} - \left( \frac{1}{s_s} \right) \right) > \frac{d_i}{B} \) (4.3)

该不等式在以下情况下成立：

- 大 $w$：程序需要大量计算。
- 大 $s_s$：服务器速度快。
- 小 $d_i$：交换的数据量小。
- 大 $B$：带宽高。

该不等式表明服务器速度的影响有限。即使服务器速度无限快，如果计算和数据交换都很高，卸载也无法提高性能。因此，只有那些需要大量计算（大 $w$）且数据交换轻量（小 $d_i$）的任务才应被考虑。这需要分析程序以识别此类任务。此外，如果将 $w((1/s_m) - (1/s_s)) - (d_i/B)$ 定义为卸载的性能增益，则服务器速度具有递减回报：将 $s_s$ 加倍不会使增益加倍。

如果完整的数据或计算被卸载，则属于全卸载的情况。

### 4.2.2 节省能源

能源是移动系统的主要约束 [6]。最近，功能众多的智能手机系统消耗更多电力并缩短电池寿命。卸载可以通过将计算中能量密集的部分转移到服务器来延长电池寿命。

在移动系统内执行任务所消耗的功率由以下公式给出

\( E = p_m * \frac{w}{s_m} \) (4.4)

考虑传输和计算的总功耗由以下公式确定

\( E' = p_c \cdot \left(\frac{d_i}{B}\right) + p_i \cdot \left(\frac{w}{s_s}\right) \) (4.5)

其中

- $(d/B)$ 是通信时间
- $(w/s)$ 是服务器端的计算时间

如果满足以下条件，卸载将节省电力：

\( E > E' \Rightarrow p_m * \left(\frac{w}{s_m}\right) > p_c \cdot \left(\frac{d_i}{B}\right) + p_i \cdot \left(\frac{w}{s_s}\right) \Rightarrow w\left(\left(\frac{p_m}{s_m}\right) - \left(\frac{p_i}{s_s}\right)\right) > p_c \cdot \left(\frac{d_i}{B}\right) \) (4.6)

如果考虑大量计算（大 $w$）和轻量通信（小 $d_i$），卸载将节省电力。图 4.2 显示，当需要大量计算 C 且通信量 D 相对较小时，卸载是有益的。





![](img/d3b5170e189cada47beca3ef7379bd74_110_0.png)

**图 4.2**
基于数据量和计算量的卸载决策。

图 4.2 还显示了需要决定是否卸载数据的不同区域，并支持这样一个事实：只有在计算量大时才应卸载数据 [2]。因此，可以观察到，在计算量大的区域应使用完全卸载，而在需要中等计算的区域可以进行 *部分卸载*。

## 4.3 卸载类型

卸载可根据两种不同的标准分为两组不同的类别，如图 4.3 所示。

### 4.3.1 取决于被卸载的材料

- **数据卸载**：在此方案中，数据从一个拥塞网络迁移到另一个网络 [7]。
- **计算卸载**：在此方案中，昂贵的计算过程从移动设备迁移到带有云的服务器，以提高性能和电池寿命 [7]。

### 4.3.2 取决于时间缩减的方法

#### 4.3.2.1 细粒度卸载或部分卸载

一种节能感知的卸载方法将移动代码发送到基础设施 [1]。这种方法直观地旨在通过分区程序并

![](img/d3b5170e189cada47beca3ef7379bd74_111_0.png)

图 4.3 卸载类型。

![](img/d3b5170e189cada47beca3ef7379bd74_111_1.png)

图 4.4 (a) 完全卸载和 (b) 部分卸载。

仅卸载应用程序中耗电量大的部分，如图 4.4 所示。这可以进一步划分为以下内容：

- 静态分区卸载方案：通信成本取决于传输数据的大小和网络带宽。计算成本取决于指令的数量 [1]。所提出的卸载客户端-服务器架构分为几个部分：监视器、卸载引擎、模块、CPU 利用率和移动设备的无线带宽。分区程序是将应用程序转换为有向图，顶点集是 Java 类，边集表示类之间的交互。它分为 (k + 1) 个分区：一个不可卸载和 k 个不相交的分区卸载到云 [1]。通信成本和计算时间可以在执行前获得。

- 动态分区卸载方案：该方案模拟了在卸载系统控制下运行的普遍应用的故障恢复时间和总执行时间 [1]。假设应用程序在存在卸载和故障恢复的情况下执行，当发生任何故障时，代码应被卸载。状态机是一种仅重新卸载失败子任务的方法，从而减少执行时间。

#### 4.3.2.2 粗粒度卸载或完全卸载

在这种情况下，如图 4.4 所示，完整程序被迁移到基础设施，然后程序员无法修改源代码 [1]。这种方法不需要在执行前估计计算时间。相反，程序最初在带有超时的便携式客户端上执行。如果超时后计算未完成，则将其卸载到服务器。超时最初设置为可以从卸载中受益的最小计算时间。该方法有以下优点：计算时间短的实例在客户端执行，计算量大的实例卸载到服务器。它对应用程序程序员没有负担，并带来很少的计算开销。该方法也有以下局限性：超时会浪费最终被卸载的计算实例的能量，在这种情况下，整个应用程序卸载可能导致传输中的不必要能量消耗。

## 4.4 卸载拓扑

图 4.5 显示了移动设备与自治多云卸载云之间的连接。这被称为星型拓扑。如果移动设备与不同服务器通信，则会花费大量时间和能量与多个服务器通信 [8]。图 4.5 还展示了环型拓扑，其中移动设备与自治多云卸载云之间存在连接。在这里，两个节点相互通信并依赖于其他节点。当节点中间发生故障时，程序无法成功执行 [8]。

![](img/d3b5170e189cada47beca3ef7379bd74_112_0.png)

图 4.5 (a) MCC 卸载星型拓扑和 (b) MCC 卸载环型拓扑。

## 4.5 云计算和移动云计算中的卸载：相似性与差异

“移动计算”一词基本上意味着与移动设备相关的计算。更明确地说，移动计算处理与不固定且可根据需要随时更改网络的设备相关的数据和计算。相反，云计算（如图 4.6 所示）是一整套既移动又固定设备的计算。因此，可以说云计算是移动云计算的超集。

使用同样的类比，也可以推断出云计算中的卸载只不过是移动云计算中卸载的超集。两种情况的所有架构和算法保持不变；唯一出现在图景中的差异是所考虑的计算设备的移动性。

此外，由于设备可以在移动云计算环境中移动，它们访问的网络也可能随其移动而改变，如图 4.7 所示。因此，在移动云计算范式中的卸载情况下，网络的变化是一个关键因素，因为随着网络的变化，设备访问的服务器会改变，并且对能量优化技术的持续计算的需求也随之产生。

## 4.6 来自移动设备的自适应计算卸载

将计算密集型应用程序从移动平台卸载到远程云可以解决移动设备电池寿命有限和处理能力有限的问题。如今，大多数移动应用程序是使用标准 Android 开发模式开发的。Android 已经确立为最突出的移动电话平台。移动增强云服务 (MACS) 是

![](img/d3b5170e189cada47beca3ef7379bd74_113_0.png)

图 4.6 从连接的固定设备卸载到云。

![](img/d3b5170e189cada47beca3ef7379bd74_114_0.png)

图 4.7 MCC 中的卸载处理移动设备。

![](img/d3b5170e189cada47beca3ef7379bd74_114_1.png)

图 4.8 移动增强云服务中的优化问题。

一种中间件，它能实现如图 4.8 所示的 Android 应用程序执行从移动客户端到云的自适应扩展或优化。

### 4.6.1 移动增强云服务

MACS 中间件 [9] 能够使 Android 应用程序可卸载，并支持无缝自适应计算卸载，如图 4.9 所示。程序的模块分为两组：一组在本地运行，另一组在云端运行。分区决策被视为根据云端和移动设备条件的输入（例如可用内存、CPU 负载、设备剩余电池电量、云与移动设备之间的带宽）来解决的优化问题。最后，基于优化问题的解决方案，该中间件将部分内容卸载到远程云并返回相应的结果。目标

![](img/d3b5170e189cada47beca3ef7379bd74_115_0.png)

图 4.9 移动增强云服务架构。

MACS 的目标是为移动应用程序实现透明计算卸载。MACS 应用程序由应用程序核心组成，例如 Android 活动、GUI、对设备传感器的访问（这些无法卸载）。它还由多个服务 (S) 组成，这些服务封装了独立的应用程序功能，通常是资源密集型组件，可以卸载，SR。服务通过开发者在 Android 接口定义语言中定义的接口与应用程序通信。MACS 允许在运行时动态应用程序分区；它监控服务的执行和环境参数。每当情况发生变化时，该中间件可以调整卸载和分区。在云端，MACS 中间件处理来自客户端的卸载请求，安装然后初始化卸载的服务，并调用方法。MACS 中间件监控移动执行环境和可用云上的资源。然后它形成优化问题，其解决方案将决定包含所调用函数的服务是否应被卸载。当服务被确定卸载到远程云时，MACS 尝试远程执行该服务。

### 4.6.2 自适应计算卸载

自适应计算卸载如前所述是部分计算。整个任务被分成更小的单元，只有耗电量大的部分被发送到云



用于卸载，取决于某些条件。假设有 $n$ 个可卸载模块，$A_1, A_2 ... A_n$。对于特定模块 $i$，设其内存开销为 $mem_i$，代码大小为 $code_i$。让我们考虑 $k$ 个可卸载的相关模块。对于每个模块，我们表示传输大小 $tr_1, tr_2, ..., tr_p$，发送大小 $send_1, send_2, ..., send_p$，和接收大小 $rec_1, rec_2, ..., rec_p$，其中 $send_i + rec_i = tr_i$。我们为模块 $i$ 引入 $x_i$，它指示模块 $i$ 是在本地执行（$x_i = 0$）还是远程执行（$x_i = 1$）。解 $x_1, x_2 ..., x_n$ 表示应用程序所需的卸载分区。成本函数表示为 (4.8):

$$
\min_{x \in \{0,1\}} (c_{transfer} * w_{tr} + c_{memory} * w_{mem} + c_{CPU} * w_{CPU})
$$

其中

$$
c_{transfer} = \sum_{i=1}^n \sum_{j=1}^k tr_j * (x_i \text{ XOR } x_j)
$$

$$
c_{memory} = \sum_{i=1}^n mem_i * (1 - x_i)
$$

$$
c_{CPU} = \sum_{i=1}^n code_i * \alpha * (1 - x_i)
$$

在成本函数中，第一部分描述了服务远程执行的传输成本，包括其相关服务的传输成本。方程 4.8 的后半部分包含模块之间的依赖关系。$c_{memory}$ 表示移动设备的内存成本，$c_{CPU}$ 表示移动设备上的 CPU 成本，$\alpha$ 是映射代码大小与 CPU 指令之间关系的转换因子。这里，$w_{mem}, w_{CPU}$ 和 $w_{tr}$ 是各成本的权重，分别代表最低内存成本、最低 CPU 负载和最低交互延迟。本例中考虑的三个约束讨论如下：

约束 1——最小化内存使用：驻留服务的内存成本不应超过移动设备的可用内存，即，

$$
\sum_{i=1}^n mem_i * (1 - x_i) \le avail_{mem} * f_i
$$

其中 $f_i$ 是确定要使用的内存阈值的因子。

约束 2——最小化能耗：对于卸载的服务，卸载的能耗不应大于不使用卸载且本地执行的情况，即，

$$
E_{local} - E_{offload} > 0
$$

约束 3——最小化执行时间：当用户偏好非常快速的执行时启用，即，

$$
t_{local} - t_{offload} > 0 \quad (4.13)
$$

其中，本地执行时间 $t_{local}$ 是 CPU 指令数与本地 CPU 频率的比值。远程执行时间 $t_{offload}$ 由 CPU 耗时、文件传输时间和中间件开销组成。

根据这三个约束，分区问题可以转化为优化问题。$x_1, x_2, ..., x_n$ 的解是优化的分区策略。通过在移动设备上使用整数线性规划，MACS 获得全局优化结果。每当模型中的参数发生变化时，例如可用内存或网络带宽，分区会通过求解新的优化问题进行调整。MACS 还会对每个卸载模块或服务进行性能分析，以动态更改其执行计划并调整分区。

卸载可以显著降低移动设备的 CPU 负载。它还能节省大量能量，这意味着与本地执行相比，电池续航时间可以延长。随着所需计算量的增加，最好将那些占用大量资源的计算推送到远程云端。所需计算越多，卸载的优势越大。该框架的开销很小且可接受。该框架支持多个 Android 服务的卸载。如果一个应用程序中有多个服务且所有这些服务都可以卸载到远程云端，MACS 资源监视器原生支持这种情况并可以做出相应的分配决定，以便将一些服务卸载到云端，其余服务可以在本地运行。

## 4.7 用于卸载的云路径选择

过去几年中，移动网络上的数据流量呈指数级增长，主要归因于平板电脑、智能手机和笔记本电脑的极高普及率。随着移动网络上的数据流量大幅增加，显然有迫切需要卸载数据流量以实现语音和数据服务的最佳性能。因此，提出了包括 Wi-Fi、IP 流动性和飞秒小区在内的不同方法来管理数据流量。随着云计算的发展，卸载已成为延长电池寿命和减少移动设备执行时间的更具吸引力的方式。但是，天空中出现了大量具有不同计费和条件的云，将同一程序卸载到不同的云可能会由于不同的云速度而在相同持续时间内产生不同的计算量，并且可能会由于带宽和云可用性而产生不同的通信时间。因此，在选择最佳云时需要一种最优云路径选择方法。

选择过程如图 4.10 [10] 所示。这是一项艰巨的任务，因为需要分析各种数据并考虑许多因素。AHP 和模糊 TOPSIS 是进行多准则决策的理想方法 [10]。

![](img/d3b5170e189cada47beca3ef7379bd74_118_0.png)

图 4.10 云路径选择。

### 4.7.1 云路径选择方法

当存在多于一条此类路径时，有不同的方法来确定最优云路径对。可以总结如下：

- 随机：随机选择云路径对。
- 依赖带宽：选择带宽最高的云路径对。
- 依赖链路故障率：选择链路故障率最低的云路径对。
- 依赖加速因子：选择加速因子最高的云路径对。
- 依赖成本：选择成本最低的云路径对。

### 4.7.2 云路径选择问题

选择云路径选择方法时必须考虑以下问题：

- 带宽：它取决于移动设备与云之间的无线链路。当无线连接良好时，大量应用程序执行和数据可以卸载到云端，但当连接较差时，仅在有限时间内可以卸载少量应用程序执行和数据。
- 价格：它表示相同计算量的成本及其在不同云服务中的变化。对于移动云服务提供商，如何构建经济的服务供给方案至关重要，尤其是在移动云资源受限的情况下。
- 速度：它表示服务器在云端计算的速度。相对地，可以通过加速因子 F 来衡量，该因子比较云端与移动设备的执行速度。
- 安全性：首先，将所有数据和计算资源转移到云端是危险的；例如，通过卸载到云端的基于位置的导航数据来追踪个人。此外，安全性和隐私设置取决于云提供商，因为数据存储和管理在云端内部。
- 可用性：它与整个卸载过程中的链路故障和云不可用性有关。由于移动设备的移动性和无线链路连接不稳定，可能会发生故障，这使得在卸载系统控制下运行的程序性能不太可预测。

## 4.8 使用机会通信进行移动数据卸载

智能手机及其各种应用如今非常流行。由于智能手机不同应用的日益普及，3G 蜂窝网络已变得过载。使用机会通信进行移动数据卸载是解决此问题最有希望的方案之一。该技术的主要优势是不需要任何资金支出。使用机会通信，我们可以在移动社交网络（MoSoNets）[11] 中促进信息广播，以减少移动数据流量。MoSoNets 的应用已从在线社交网站扩展到各种强大的移动应用程序和移动社交软件。目前，大量移动数据流量是使用这些移动社交应用程序产生的。这些应用程序连同其他移动应用程序的主要副作用是 3G 蜂窝网络已过载。

### 4.8.1 系统模型

在 MoSoNets [11] 中，目标集选择问题是移动数据卸载以传递信息的第一步。服务提供商可以决定仅将信息传递给少数选定的客户或目标用户，以尽量减少移动数据流量并从而降低运营成本。然后，当目标用户的智能手机在通信范围内且机会通信可能时，信息可以通过目标用户在所有其他订阅者之间通过社交参与进一步生成。

首先，必须了解仅包含 k 个用户的初始目标集的选择过程，以便减少移动数据流量。这一目标可以转化为最大化使用机会通信可以接收传递信息的用户数量。当用户数量较大时，移动数据流量将减少。接下来，必须利用人类移动的规律性，并使用移动历史将目标集的已识别需求应用于未来的信息传递。最后，将评估移动智能手机机会通信的可行性。

MoSoNets（如图 4.11 所示）可以整合所有主要社交网站的所有朋友以及家庭成员和同事。使用 MoSoNets，可以



![](img/d3b5170e189cada47beca3ef7379bd74_120_0.png)

**图 4.11** 移动用户社交图。

提供熟人之间的面对面交互。在 MoSoNets 中，存在两种类型的连接：

- 1. 本地连接：这些通过 Wi-Fi 或 Bluetooth 网络的短距离通信实现。
- 2. 远程连接：这些连接通过蜂窝网络（如 EDGE、HSPA 等）的长距离通信实现。在现实生活中，这种通信仅发生在朋友之间。在此，用户需为数据传输付费。根据移动用户的社交关系，可以绘制社交图，如图 4.11 所示。在此，由边直接连接的用户称为朋友用户，三种社区分别用三种不同颜色表示：浅灰色、灰色和黑色。同一社区中的用户构成一个团。不同社区通过不同连接相连。

MoSoNets 是传统社交网络与机会网络的结合。在 MoSoNets 中，可以利用两种通信来促进信息传播。在此，所有朋友用户都可以主动转发信息。同样，所有处于接触状态的移动用户都可以直接从彼此处拉取信息。

### 4.8.2 目标集选择

首先，需要证明信息广播函数是次模的。然后，只有贪心算法可以应用于找出目标集。对于用户的任何子集 S，信息传播函数 g(S) 在初始目标集为 S 时提供最终被感染的用户数量。如果函数 g() 满足递减回报规则，则它是次模的，即将用户（例如 u）添加到目标集 S 的边际收益始终等于或大于将同一用户添加到 S 的超集 S' 的边际收益：

$g(S \cup \{u\}) - g(S) \ge g(S' \cup \{u\}) - g(S')$ (4.14)

通常，很难精确计算底层信息传播函数 g() 并获得其封闭式表达式。但是，可以使用蒙特卡洛采样来估计 g() 的值。

### 4.8.3 贪心、启发式和随机算法

对于目标集选择问题，存在三种算法：贪心算法、启发式算法和随机算法。

对于贪心算法，初始目标集为空。首先，对每个用户 u 评估信息广播函数 g(u)，然后将最活跃的用户选入目标集。随后，该过程重复进行，在每一轮中，从其余用户中选择下一个用户，使 g() 进入目标集的增量最大，直到选出 k 个用户。这种目标集选择是一种 NP-hard 问题。该贪心算法的局限性在于，它需要广播过程中的用户移动性信息，而这些信息有时在开始时可能不可用。

启发式算法利用用户移动性的历史记录来找出目标集，然后使用该目标集进行未来的信息传递。

最后，对于随机算法，服务提供商从所有订户中随机选择 k 个目标用户。该算法可能非常简单，但在卸载过程中仍然非常有效。

作为这三种算法的比较，在所有情况下，贪心算法表现最好，其次是启发式算法。贪心算法可能不实用，但它是启发式算法的基础，通过启发式算法利用了人类移动性的规律。与这两种算法相比，随机算法的一个独特优势是服务提供商无需从用户处收集联系信息。

## 4.9 移动云计算的三层架构

如图 4.12 所示的一般架构旨在支持移动节点的计算卸载，其中中间层（由近乎资源受限的云微数据中心组成）和远程层（由资源丰富的远程云服务器组成）均可用。对于这种架构，可以设想托管和非托管两种使用场景。托管使用场景通常对应于无线服务提供商在其自身接入点部署自身云微数据中心基础设施以供其移动订户使用的情况 [9]。因此，可以预期 WSP 将集中管制对云微数据中心的访问，目标是为其订户提供良好的服务体验并实现自身的效用目标。非托管使用场景对应于公共当局或私人企业家在机场、火车站、公共建筑和咖啡馆等设施中部署云微数据中心增强的 Wi-Fi 热点，以造福其公民或客户的情况 [12]。该场景是当前计划的延伸，即免费接入 Wi-Fi 热点仅作为附加服务部署，或作为以简单的尽力而为基础吸引更多客户的方式，而不尝试管制其使用。

![](img/d3b5170e189cada47beca3ef7379bd74_122_0.png)

图 4.12 移动云计算的三层架构。

## 4.10 数据卸载的要求

能源优化是卸载的重要原因之一 [13]。由于无线技术和分布式计算的近期改进，高速无线连接、强大的计算和存储能力成为可能。能源效率是这一近期发展中非常重要的问题。通过 Alex Shye 的功率估计模型，我们可以说功率消耗因工作负载、屏幕和 CPU 而剧烈变化，其中 CPU 是最大的消耗者。通过卸载的移动云计算节省了处理能源，这是最大限度降低功率消耗的最重要方式之一。远程执行是降低能源消耗的另一种技术；在此，客户端将任务发送到执行任务的服务器或服务器，然后将其发回客户端。如果发送参数和接收结果所需的能量少于在本地执行任务所需的能量，则只能节省一些能量。另一方面，如果卸载时间和服务器执行时间少于本地执行时间，则会注意到移动应用程序性能的提升。

针对各种移动计算环境变化提出的解决方案考虑了三种常见的环境变化：客户端电量、连接状态和带宽。客户端电量被赋予最高优先级，因为它们是不可逆的。在许多解决方案中，内存算术单元和接口（MAUI）是最好的之一 [13]。基于输入，求解器决定是在本地还是远程执行方法。分析信息有助于预测未来要卸载的调用方法。MAUI 求解器做出的决定由代理实现，处理数据传输和控制。

运行中的应用程序决定功率消耗的性质。更好地利用云上的资源需要在传输能源成本和本地执行能源成本之间进行权衡。一些模型通过将程序的一部分卸载到服务器来降低传输成本，同时带来分区开销。一些模型试图通过将整个操作系统或应用程序运行时移植到云端来减少程序员的工作量。

## 4.11 卸载技术的性能分析

### 4.11.1 不同数据量卸载中的能源消耗分析

使用平台特定模型卸载 10 KB 和 100 KB 数据时消耗的能量如图 4.13 所示。代码卸载的能源消耗几乎随往返时间（RTT）线性增长。事实上，对于卸载 10 KB

![](img/d3b5170e189cada47beca3ef7379bd74_123_0.png)

图 4.13 将 10 KB 和 100 KB 代码卸载到云端所消耗的能量；服务器的各种往返时间。





![](img/d3b5170e189cada47beca3ef7379bd74_124_0.png)

图 4.14 Wi-Fi 与 3G 连接及上传能耗对比。

仅将 RTT 从 10 ms 增加到 25 ms，代码的能耗几乎翻倍，当 RTT 达到 100 ms 时，能耗再次翻倍。

### 4.11.2 不同连接下卸载能耗分析

根据此结果，可以得出两个重要决策：首先，云服务提供商应努力尽量减少移动用户到云的延迟，因为较短的 RTT 可带来显著的节能效果。其次，当远程服务器位于附近时（例如与 Wi-Fi 接入点位于同一局域网内，而非在云端），远程执行的效益最为显著。图 4.14 展示了 Wi-Fi 连接与 3G 连接的对比。

## 4.12 移动云计算环境中的多云卸载

图 4.15 描述了一种自给自足的多云卸载系统。它实际上是将单个移动设备的任务逐一卸载到单个服务器上的多次卸载。可用的远程服务器数量为 k：A1(A1, A2, A3) 包含三个需要卸载的任务 A1、A2、A3；I = [I0, I1, I2, ..., Ik]，其中 I0 是移动设备，卸载服务器为 [I1, I2, I3, ..., Ik]。在此，任务 A1、A2 和 A3 分别分配给 I1、I2 和 I3。移动设备将计算分别卸载到每个服务器，服务器执行程序后，将处理结果发回移动设备 [14]。

程序可以逐一卸载到不同的服务器。此时时间复杂度非常高，卸载过程也非常复杂，这是自给自足移动云计算的缺点。该问题可通过将程序的不同应用部分并行卸载到不同服务器来解决。

![](img/d3b5170e189cada47beca3ef7379bd74_125_0.png)

图 4.15 自给自足的多云卸载系统。

### 4.12.1 多云卸载方案的性能分析

当数据量（d）较小时，非协作传输的能效仍可优于多输入单输出。然而，当 d 较大时，能耗较高，如图 4.16 所示。下方的图表表明，当发送到服务器的数据量较小时，能耗较低。这表明系统更加节能。但随着数据量增加，能耗也会同时增加。

![](img/d3b5170e189cada47beca3ef7379bd74_125_1.png)

图 4.16 数据量与总能耗对比。

## 4.13 结论

卸载涉及执行应用程序期间的功耗以及与远程云通信期间的功耗。为了更好地利用云资源，传输能耗与本地执行能耗之间存在权衡。尽管许多研究致力于寻找平衡点，但只有部分研究关注能效，而在许多情况下，它们仅关注响应时间和其他资源消耗。大部分研究采用建模和仿真。一些模型仅将程序的部分内容卸载到服务器，从而降低传输成本，但同时带来额外的分区开销。其他研究则专注于将整个操作系统或应用程序运行时环境移植到云端，因为这能减轻外部应用程序员的负担。

## 问题

- 1. 什么是卸载？为什么卸载是必要的？
- 2. 说明卸载对大量计算的好处。
- 3. 卸载有哪些类型？进行讨论。
- 4. 什么是 MACS？说明它如何补充卸载的必要性。
- 5. 列出不同的云路径选择方法。讨论与之相关的问题（如有）。
- 6. 什么是 MoSoNet？讨论 MoSoNet 中目标选择的算法。
- 7. 讨论卸载中的权衡。
- 8. 讨论卸载中的拓扑结构。
- 9. 什么是完全卸载和部分卸载？哪一种被认为更好，为什么？
- 10. 通过不同示例说明何时应进行完全卸载和部分卸载。还需提供一个卸载无益的案例。

## 参考文献

- 1. X. Ma, Y. Cui, L. Wang, and I. Stojmenovic, 通过卸载优化移动终端的能源，载于第二届 IEEE 平行分布式与网格计算国际会议，印度索兰，第 236–241 页，2012 年。
- 2. K. Kumar, J. Lu, Y. H. Lu, and B. Bhargava, 移动系统计算卸载调查，移动网络与应用，18(1)，129–140，2013 年。
- 3. Y. Ge, Y. Zhang, Q. Qiu, and H. Y. Lu, 移动云计算系统中整体能耗最小化的博弈论资源分配，载于 ACM/IEEE 低功耗电子与设计国际研讨会，加利福尼亚州红ondo 比奇，第 279–284 页，2012 年 7 月。
- 4. L. Jiao, R. Friedman, X. Fu, S. Secci, Z. Smoreda, and H. Tschofenig, 移动设备基于云的计算卸载：现状、挑战与机遇，载于 IEEE 未来网络与移动峰会，葡萄牙里斯本，第 1–11 页，2013 年。
- 5. K. Kumar and H. Y. Lu, 面向移动用户的云计算：卸载计算能否节省能源？计算机，43(4)：51–56，2010 年。
- 6. H. Wu, Q. Wang, and K. Wolter, 移动云卸载系统中性能提升与节能之间的权衡，载于 IEEE 国际通信会议研讨会，匈牙利布达佩斯，第 728–732 页，2013 年。
- 7. H. Pan, 蜂窝与无线卸载，载于充分利用移动，德国电信创新实验室，英国剑桥，2012 年 9 月 24 日。
- 8. B. Gao, L. He, L. Liu, K. Li, and S. A. Jarvis, 从移动设备到云：为工作负载开发节能感知卸载策略，载于第 13 届网格计算国际会议，中国北京，第 139–146 页，2012 年 9 月。
- 9. D. Kovachev, T. Yu, and R. Klamma, 从移动设备到云的自适应计算卸载，载于第十届并行与分布式处理应用国际研讨会，西班牙莱加内斯，第 784–791 页，2012 年。
- 10. H. Wu, Q. Wang, and K. Wolter, 移动云计算系统中卸载的云路径选择方法，载于 CloudCom，中国台湾台北，第 434–448 页，2012 年。
- 11. B. Han, P. Hui, A. V. Kumar, V. M. Marathe, J. Shao, and A. Srinivasan, 基于机会通信和社会参与的移动数据卸载，IEEE 移动计算事务汇刊，11(5)：821–834，2012 年。
- 12. S. X. Wang, H. Shen, and D. Wetherall, 通过选择性卸载加速移动 Web，载于第二届 ACM SIGCOMM 移动云计算研讨会论文集，中国香港，第 45–50 页，2013 年 8 月。
- 13. E. Lagerspetz and S. Tarkoma, 移动搜索与云：卸载的益处，载于 IEEE 普适计算与通信研讨会国际会议，华盛顿州西雅图，第 117–122 页，2011 年。
- 14. H. Qi and A. Gani, 移动云计算研究：综述、趋势与展望，载于第二届数字信息与通信技术及其应用国际会议，泰国曼谷，第 195–202 页，2012 年。

# 5 绿色移动云计算

![](img/d3b5170e189cada47beca3ef7379bd74_129_0.png)

**ABSTRACT** 绿色移动云计算是当今的一个新兴研究领域。绿色移动网络是指功耗低的节能移动网络。小基站网络提供绿色移动网络。通过在云端卸载计算，可降低移动设备的功耗。但这可能导致云端功耗和费用增加。因此，应在节能移动网络与绿色云环境之间进行权衡。在本章中，我们讨论了几种现有的绿色移动网络和绿色云计算方法。基于比较研究，我们讨论了如何通过将绿色蜂窝网络与云环境相结合来实现绿色移动云计算。

**KEY WORDS:** 宏基站, 飞时基站, 云, 功率, 能量。

## 5.1 引言

能效对未来移动网络的重要性与日俱增。移动设备使用量的增加，加上能源成本上升以及减少温室气体排放的需求，要求采用节能技术，以降低计算、存储和通信的整体能源利用率 [1]。移动网络中一部分能源节约可带来显著的财务节约，并通过减少有害温室气体的生产来保护环境 [1]。





云计算（CC）已被广泛接受为下一代计算框架 [1]。CC 允许其用户以低成本使用云服务提供商提供的平台、软件和基础设施。随着移动应用使用量的巨大增长和云计算日益普及，CC 被集成到移动环境中，从而促成了移动云计算（MCC）的发展 [2]。

MCC 受到了大量关注，因为它是一种有前景的技术，允许在移动设备之外（即在云中）处理和存储数据，从而为设备带来可观的节能效果。它提供几乎无限的资源，可根据需求获取并相应计费。这既为云服务提供商也为用户带来了经济优势。MCC 的特点是运营成本低、可扩展性高和可访问性更好 [3]。用户移动性和无线接入模式的概念为 MCC 带来了一些挑战，例如移动性管理、服务质量（QoS）、能源管理以及安全和隐私问题 [2]。其中最关键的是移动设备的能源效率，本章将对此进行讨论。我们还回顾了相关文献。

## 5.2 绿色移动计算

移动网络的能源效率是一个主要问题，它具有成本效益和环境效益。移动通信领域的研究目前集中于发展更环保的移动网络，即低能耗网络。移动设备已成为人类生活中不可或缺的一部分。未来技术的有效性在于其提供越来越多创新应用的能力。移动设备预计要实现有效性和便利性的目标。发展绿色移动网络是一个紧迫的问题。移动通信技术寻求最大化吞吐量、QoS 和可靠性等性能指标，并尽量减少能源消耗 [3]。除了高峰时段外，移动设备并未以全容量运行，因此其所需的能源水平远低于所提供的最大能源。移动设备能源消耗的快速增长对生物多样性构成严重威胁；例如，随着 CO2 排放量高，温室效应支出已变得更加令人担忧。移动网络近一半的运营支出用于能源消耗。

为移动网络开发绿色（即节能）技术对于降低整个移动网络的能源消耗至关重要。移动网络由以下五个组件组成，如图 5.1 所示：

- 数据中心
- 宏基站（MBS）
- 飞时基站（FBS）
- 移动设备
- 移动应用和服务

为了发展绿色移动网络，需要在五个组件中各实施节能技术。

![](img/d3b5170e189cada47beca3ef7379bd74_131_0.png)

图 5.1 由数据中心、MBS、FBS、移动设备和移动服务组成的移动网络。

### 5.2.1 绿色数据中心

在当前场景中，随着在线数据存储和计算的激增，回传网络中的数据中心数量不断增加。与此同时，数据中心的能源消耗急剧增加。为了降低能源消耗以获得生态和经济效益，必须实施节能（即绿色）技术。这些技术涉及开关设备以及根据流量负载和用户需求开发硬件和软件 [4]。观察发现，核心网络中的许多链路处于空闲状态，因此最好将其关闭以节省能源。节能的一种可能方法是关闭非活动网络设备、链路和交换机，旨在构建节能数据中心 [5]。

### 5.2.2 绿色宏基站

已有研究指出，移动网络近 60% 的能源消耗用于运行 MBS [3]。此外，由于 MBS 密集部署以保证有效覆盖，所需资源的成本也随之增加。因此，降低移动网络该部分能源消耗的绿色技术绝对必要。常见技术包括根据不断变化的流量负载开关基站 [6,7]。有提议称，部分宏基站可以保持关闭，而其他基站保持开启并在低流量时段负责覆盖 [6,7]。Niu 等人 [8] 实现了一种小区缩放策略，可根据流量负载、用户需求和信道条件有效调整小区大小。小区呼吸是另一种流行的拥塞控制方案，也根据流量负载调整小区大小 [9]。

### 5.2.3 绿色飞时基站

FBS 是低成本、低功耗、自部署的基站，可有效用于降低移动网络的能源消耗。由于飞时小区由用户部署，因此具有成本效益 [3,10]。图 5.2 显示了飞时小区在核心网络中的部署。

![](img/d3b5170e189cada47beca3ef7379bd74_132_0.png)

图 5.2 核心网络中飞时小区的部署。

移动用户和飞时小区通过 Uu 接口连接 [10]。飞时小区通过 HNB-GW（家庭节点基站网关）连接到核心网络 [10]。安全网关（SeGW）在飞时小区和 HNB-GW 之间通过 Internet 提供适当的安全机制 [10]。飞时小区通过 Iuh 接口与 HNB-GW 连接 [10]。HNB-GW 通过 Iu 接口连接到核心网络 [10]。虽然每个飞时小区都是低功耗设备，但当多个飞时小区一起运行时，能源消耗相当大。因此，该领域也有必要降低能源消耗。Yeh 等人 [11] 观察到，在绿色化飞时小区方面，覆盖与性能之间的能源控制至关重要。Claussen 等人 [12] 提出了基于室内外用户移动性的自适应覆盖，以尽量减少能源消耗。Ashraf 等人 [13] 提出了一种算法，根据用户活动检测来提高飞时基站的能源效率。根据所提算法，在没有活跃用户的情况下，飞时小区会关闭其传输和相关处理。飞时基站包含低功耗嗅探功能，可检测来自移动设备到下层宏基站的任何活跃呼叫 [13]。一旦嗅探器从注册移动设备检测到活跃呼叫，飞时小区即可重新激活空口接口及其导频能量传输，这意味着它进入活跃模式。切换到活跃模式后，移动设备向其连接的宏基站报告飞时小区导频，移动设备从宏基站切换到飞时小区。用户活动检测算法如表 5.1 所示 [13]。

在两层宏基站-飞时小区网络中，许多飞时基站部署在宏基站的覆盖区域内。Chen 和 Wu [14] 在两层 OFDMA（正交频分多址）宏基站-飞时小区网络中定义了一种节能切换协议，该协议基于在正确的时间和地点关闭基站硬件部分和处理能力的理念。

### 表 5.1 用户活动检测算法

| 步骤 | 描述 |
| :--- | :--- |
| 1 | 开始 |
| 2 | 飞时小区测量宏基站上行频段上的接收能量。 |
| 3 | 如果在飞时小区附近未检测到活跃移动设备。 |
| 4 | 重复步骤 2，直到在飞时小区附近检测到活跃移动设备。 |
| 5 | 否则，飞时小区激活处理并开始导频传输。 |
| 6 | 结束 If |
| 7 | 移动设备从宏基站切换到飞时小区。 |
| 8 | 飞时小区为移动设备服务，直到呼叫终止。 |
| 9 | 飞时小区返回空闲模式并禁用导频和处理。 |
| 10 | 结束 |





| 步骤 | 描述 |
|------|-------------|
| 1 | 开始 |
| 2 | 小基站测量宏基站上行频段上的接收能量。 |
| 3 | 小基站测量驻留时间、预期时间以及用于数据传输的空闲频谱频段。 |
| 4 | 如果小基站可用的频谱带宽小于或等于服务用户请求所需的带宽。 |
| 5 | 执行步骤2，直到小基站可用的频谱带宽大于服务用户请求所需的带宽。 |
| 6 | 否则执行步骤8。 |
| 7 | 结束如果 |
| 8 | 如果驻留时间大于预期时间。 |
| 9 | 执行步骤2，直到驻留时间小于预期时间。 |
| 10 | 否则小基站激活处理并开始导频传输。 |
| 11 | 结束如果 |
| 12 | 移动设备从宏基站切换至小基站。 |
| 13 | 小基站为移动设备服务，直到呼叫终止。 |
| 14 | 小基站返回空闲模式并禁用导频和处理，并重复步骤2 |
| 15 | 结束 |

如果小基站有多个连接的移动设备，则其处于活动模式。当小基站不处于活动模式时，可以关闭其功率放大器、RF发射机、RF接收机以及执行数据加密和硬件身份验证等功能的其他硬件。已证明，活动小基站的能耗为10.2 W，空闲小基站的能耗为6 W [13,14]。因此，当小基站关闭时，其处理能耗节省了4 W。表5.2 [14]中提出了一种节能切换方案。

采用在无用户流量时关闭传输的技术，可以有效降低小基站基站的能耗。基于不同参数的用户活动检测算法与绿色切换算法的比较分析如图5.3至5.8所示。

图5.3是数据大小（范围为10至14.5 MB）与能耗关系的图形表示 [14]。通常，随着数据大小增加，能耗降低，如图5.3所示。能耗包括小基站基站（即FBSs）、宏基站基站（即MBSs）以及网络中存在的用户设备（即UEs）消耗的总能量 [14]。结果表明，绿色切换协议实现了显著的能源节约 [13,14]，因为采用绿色协议时，频繁切换被最小化，且FBS保持在空闲模式 [14]。

观察发现，Ashraf协议 [13] 的切换事件比绿色切换协议 [14] 更多。Ashraf协议的能耗恒定为42 W [13,14]，而绿色切换协议的能耗小于42 W [13,14]。图5.4是用户速度（范围为30至80 km/h）与能耗关系的图形表示。如图5.4 [13]所示，绿色切换协议的能耗小于Ashraf协议。观察发现，随着速度增加，能耗下降。还可以看到，当速度为30 km/h时，能耗约为46 W；当速度为80 km/h时，能耗约为41.28 W。因此，在高速环境下，FBS保持空闲的概率较高 [14]。

![](img/d3b5170e189cada47beca3ef7379bd74_134_0.png)
图5.3 数据大小与能耗关系。

![](img/d3b5170e189cada47beca3ef7379bd74_134_1.png)
图5.4 速度与能耗关系。

图5.5是平均切换时延（HL）的图形表示 [14]，定义为用户设备（UE）将其关联从当前FBS/MBS更改到另一个所需的时间段 [13,14]。随着切换次数减少，HL也会降低。图5.5显示了HL随数据大小（范围为10至14.5 MB）的变化。从图中可以看出，随着数据大小增加，HL下降 [14]。在绿色切换的情况下，当数据大小为10 MB时，HL为325 ms；当数据大小为15 MB时，HL为74 ms；而Ashraf协议 [13] 的HL固定为360 ms [14]，如图5.5所示。这是因为发生的切换事件频率较低。

![](img/d3b5170e189cada47beca3ef7379bd74_135_0.png)
图5.5 数据大小与切换时延关系。

![](img/d3b5170e189cada47beca3ef7379bd74_135_1.png)
图5.6 速度与切换时延关系。

图5.6是UE速度（范围为30至80 km/h）作为函数的平均HL图形表示 [14]。观察发现，随着速度增加，HL下降。在绿色切换的情况下，当速度为30 km/h时，HL为275 ms；当速度为80 km/h时，HL为125 ms；而在Ashraf协议中，HL固定为360 ms。根据图5.6，绿色协议的HL优于Ashraf协议 [13,14]。图5.7显示了数据大小（范围为10至14.5 MB）作为函数的丢包率 [14]。丢包率（PLR）定义为UE丢失的数据包总数与UE传输的数据包总数之比。当发生

![](img/d3b5170e189cada47beca3ef7379bd74_136_0.png)
图5.7 数据大小与丢包率关系。

![](img/d3b5170e189cada47beca3ef7379bd74_136_1.png)
图5.8 速度与丢包率关系。

表5.3 用户活动检测算法与绿色切换算法比较

| 比较参数 | 用户活动检测算法 | 绿色切换算法 |
| :--- | :--- | :--- |
| 能耗 | 由于从宏基站到小基站的频繁切换，该算法的能耗相当高。 | 由于从宏基站到小基站的切换频率较低，与用户活动检测算法相比，该算法的能耗相当低。 |
| 切换时延 | 该算法涉及频繁切换，显著增加了切换时延。 | 该算法造成的切换次数少于用户活动检测算法，因此切换时延显著降低。 |
| 丢包率 | 由于频繁切换，丢包概率增加。因此，在这种情况下，丢包率相当高。 | 在这种情况下，与用户活动检测算法相比，丢包率降低。 |

handover occurs [14]。随着数据大小增加，PLR也会增加。观察发现，当数据大小为10 MB时，使用绿色协议和Ashraf协议的PLR约为7%。当数据大小为15 MB时，绿色协议和Ashraf协议的PLR分别为11.67%和11.5%。在各种数据大小下，绿色协议的PLR小于Ashraf协议 [14]。

图5.8是PLR随UE速度（范围为30至80 km/h）变化的图形表示。随着速度增加，PLR也会增加。

如图5.8所示，在各种速度下，绿色协议的PLR小于Ashraf协议。据认为，在绿色切换协议中，当速度为80 km/h时，PLR为29%；在Ashraf协议中，当速度为80 km/h时，PLR为33% [13,14]。因此，绿色切换协议的PLR小于Ashraf协议。图形比较结果如表5.3所示。

### 5.2.4 绿色移动设备

移动设备的快速发展以及对高计算能源需求的不断增加是绿色移动网络关注的问题。在移动设备中实施绿色技术时，会考虑能源需求、资源需求、流量模式和用户行为。基于用户需求的动态资源分配方案可防止为移动设备设计的不必要资源和能源浪费 [15,16]。实施这些技术将实现绿色移动设备，从而实现绿色移动网络。

### 5.2.5 绿色移动应用和服务

移动网络的关键目标是为移动用户提供满意的服务。Wang等人 [3] 讨论了不同的绿色应用技术。Lu等人 [17] 提出了一种降低移动应用和服务能耗的方法。该方法通过消除冗余数据并使用数据压缩来减少正在传输的数据大小。这导致处理的数据量减少，因此该过程消耗的能量更少。VoIP服务的节能方法在



Baset et al. [18]。所提出的技术包括使用持久TCP连接，这导致网络中设备之间的保持活动消息交换减少，从而降低能耗。该技术高效地实现了绿色移动应用和服务。通过使用此程序并在移动网络的五个组件中实施绿色技术，可以实现绿色移动网络。

## 5.3 绿色移动网络

在本节中，我们研究为发展绿色移动网络而提出的节能技术。有人提出，通过合理设计基站硬件，可以显著降低基站的能耗 [13,19,20]。合理的资源分配技术，例如高效使用RF放大器或关闭收发设备或基站，可以带来显著的节能效果。在移动网络中，近三分之二的呼叫和90%的数据业务源于室内。但研究表明，大多数家庭和企业都受到室内覆盖不足的困扰。良好的室内覆盖既能赢得客户忠诚度，又能为服务提供商带来更多收入 [10]。然而，使用宏小区来实现这种更好的室内覆盖存在某些缺点。因此，DAS（分布式天线系统）[10]和室内小区等室内解决方案在大型商业中心、办公室和购物中心等区域越来越受欢迎 [10]。这些内部系统由运营商安装。这些室内解决方案提供满意的室内覆盖，卸载负载过重的宏小区的流量，提高服务质量并促进高速数据服务。尽管上述解决方案在支出方面比室外宏小区更高效，但为了提供语音和高速数据服务的室内覆盖，此类解决方案在SOHO（小型办公和家庭办公）和家庭用户等某些场景中仍然太昂贵，无法使用。然而，飞时小区的发展为这种情况提供了低成本的室内解决方案。飞时小区的自部署特性消除了其他室内覆盖技术（如室内小区）所产生的部署成本。使用飞时小区可以使移动网络比今天更加绿色。

### 5.3.1 节能移动网络的拥塞控制

Mukherjee和De [9] 提出了一种绿色网络部署策略，除了拥塞控制外，还兼顾频谱和能源效率。所提议网络中每个位置区的小区大小是根据该位置区中每个簇的流量来确定的，每个位置区由若干个簇组成。考虑基于宏小区的网络，每个簇由MBS覆盖。访问宏小区的用户数量、宏小区提供的流量负载以及每个宏小区中的呼叫阻塞概率，是根据单个用户配置文件中动态位置区列表维护的用户移动性信息来预测的。根据用户数量和呼叫阻塞概率来控制拥塞。根据每个位置区中每个簇的流量负载部署微小区、室内小区、宏小区和飞时小区，可实现基站的低功耗 [9]。

### 5.3.2 飞时小区、微小区和室内小区网络相对于基于宏小区的移动网络的能源效率

在本节中，我们理论上证明与其他小区相比，FBS的能耗较低 [20]。计算所用参数见表54。Mukherjee等人 [20] 给出了距离基站d处移动终端接收到的功率：

\( P_t(d) = \frac{P_G G_t \lambda^2}{(4\pi)^2 d^2 L} \) (5.1)

半径为R的小区边界区域的基站发送给移动终端的接收功率由 [20] 给出：

\( P_r = \frac{P_G G_t \lambda^2}{(4\pi)^2 R^2 L} \) (5.2)

最大路径损耗按 [20] 给出：

\( PL_{dB} = -10 \log_{10} \left( \frac{G_t G_r \lambda^2}{(4\pi)^2 R^2 L} \right) \) (5.3)

| 参数 | 定义 |
| :--- | :--- |
| \( P_t \) | 基站（BS）的发射功率（W） |
| \( P_m \) | MBS的发射功率（W） |
| \( P_{mbs} \) | 微小区基站（MiBS）的发射功率（W） |
| \( P_{pic} \) | 室内小区基站（PBS）的发射功率（W） |
| \( P_{fbs} \) | FBS的发射功率（W） |
| \( G_t \) | BS天线增益 |
| \( G_r \) | 移动终端（MT）天线增益 |
| \( \lambda \) | 光波长 |
| \( L \) | 与路径损耗无关的系统损耗 |
| \( S \) | 最小接收能量密度（W/m\(^2\)） |
| \( G_{fy} \) | FBS天线增益 |
| \( D \) | 方向（\( \theta, \Phi \)）的归一化辐射模式；在最大辐射方向D等于1 |
| \( R_t \) | 飞时小区半径 |
| \( R_p \) | 室内小区半径 |
| \( R_m \) | 微小区半径 |
| \( R_{mac} \) | 宏小区半径 |
| \( A_f \) | 飞时小区面积 |
| \( A_p \) | 室内小区面积 |
| \( A_m \) | 微小区面积 |
| \( A_{mac} \) | 宏小区面积 |

因此，基站的发射功率由 [20] 给出：

$$P_{dB} = P_{adB} + PL_{dB} = 10 \log_{10} (\frac{P G_t G_t \lambda^2}{(4\pi)^2 R^2 L}) - 10 \log_{10} (\frac{G G_t \lambda^2}{(4\pi)^2 R^2 L}) = 10 \log_{10} (P_t)$$ (5.4)

因此，MBS的发射功率（dB）由 [20] 给出：

$$P_{dBm} = P_{adBm} + PL_{dBm} = 10 \log_{10} (P_m)$$ (5.5)

因此，MiBS的发射功率（dB）由 [20] 给出：

$$P_{idBm} = P_{idBm} + PL_{idBm} = 10 \log_{10} (P_{im})$$ (5.6)

因此，PBS的发射功率（dB）由 [20] 给出：

$$P_{idBp} = P_{idBp} + PL_{idBp} = 10 \log_{10} (P_p)$$ (5.7)

FBS的发射功率按 [20] 计算如下：

$$P_{rf} = \frac{S 4 \pi R_t^2}{D G_{rf}}$$ (5.8)

半径为 $R_t$ 的飞时小区面积按 [20] 确定如下：

$$A_{rf} = \frac{3 \sqrt{3}}{2} R_t^2$$ (5.9)

飞时小区中移动终端接收到的最小功率（瓦特）按 [20] 给出如下：

$$P_{rf} = S (\frac{3 \sqrt{3}}{2 R_t^2})$$ (5.10)

FBS的发射功率由 [20] 给出：

$$P_{idBf} = P_{idBf} + PL_{idBf} = 10 \log_{10} P_{rf}$$ (5.11)

其中
$P_{idBf} = 10 \log_{10} (P_{rf})$
$PL_{idBf}$ 是FBS的路径损耗

观察到，基站的发射功率与其覆盖面积成正比。由于 $R_f < R_p < R_m < R_{mac}$，则 $A_f < A_p < A_m < A_{mac}$。这意味着 $P_{rf} < P_{rp} < P_{rm} < P_{rmac}$ [20]。从公式5.2可以看出，接收功率与发射功率成正比。因此 $P_{rm} > P_{rp} > P_{rf}$，其中 $P_{rm}$、$P_{rp}$、$P_{rf}$ 和 $P_{rmac}$ 分别是移动终端在宏小区、微小区、室内小区和飞时小区覆盖范围内接收到的功率（W）。因此，可以得出结论：FBS的发射功率和飞时小区网络中移动终端的接收功率均低于其他小区类别。出于这个原因，通过部署飞时小区，可以获得更绿色的网络，如Mukherjee等人 [20] 所讨论。移动终端将从最近的基站接收信号，该基站可以是宏基站、微基站、室内基站或飞时基站。由于移动终端的路径损耗与其自身与基站之间的距离成正比，移动终端将从最近的基站接收信号，以尽量减少路径损耗。最后，Mukherjee等人 [20] 中列出了五类网络，其中已成功证明基于飞时小区的网络总功耗远低于基于宏小区的网络。五种情况如下：

- 1. A类网络：在A类网络中，飞时小区用于城市区域而非宏小区，如图5.9所示。Mukherjee等人 [20] 观察到，仅包含飞时小区的网络功耗远低于仅包含宏小区的网络。这是因为FBS的功耗远低于MBS。

- 2. B类网络：在B类网络中，飞时小区、宏小区和便携式飞时小区分别用于城市、郊区和农村地区，具体取决于用户流量，如图5.10所示。Mukherjee等人 [20] 观察到，B类网络的功耗低于整个区域由宏小区覆盖的情况。

![](img/d3b5170e189cada47beca3ef7379bd74_141_0.png)

图5.9 覆盖整个区域的飞时小区。

![](img/d3b5170e189cada47beca3ef7379bd74_141_1.png)

图5.10 基于用户流量的飞时小区、宏小区和便携式飞时小区分配。





![](img/d3b5170e189cada47beca3ef7379bd74_142_0.png)

图 5.11 基于用户流量在人口稠密、人口稀少、郊区和农村地区分配飞秒小区、皮秒小区、微小区和便携式飞秒小区。

- 3. C 类网络：在 C 类网络中，飞秒小区、皮秒小区、微小区和便携式飞秒小区分别部署在人口稠密、人口稀少、城市、郊区和农村地区，如图 5.11 所示。观察表明，与仅使用宏小区相比，使用 C 类网络可以降低功耗 [20]。

- 4. D 类网络：在此网络中，宏小区、微小区、皮秒小区和飞秒小区根据所需覆盖范围部署在区域边界，如图 5.12 所示。观察表明，在边界区域使用微小区、皮秒小区和飞秒小区，而不是用宏小区覆盖整个区域，可以最小化基站的总功率传输 [20]。

- 5. E 类网络：在此网络中，飞秒小区分配在宏小区边界，如图 5.13 所示。观察表明，在考虑区域中心为宏小区且每个宏小区边界区域部署飞秒小区的场景中，基站的总发射功率相比仅使用宏小区覆盖整个区域可降低 [20]。

图 5.14 以图形方式展示了讨论的五种情况。从图 5.14 可以清楚地看出，在所有五种情况下，网络的功耗均低于仅基于宏小区的网络。

![](img/d3b5170e189cada47beca3ef7379bd74_142_1.png)

图 5.12 由微小区、皮秒小区和飞秒小区覆盖的边界区域，以及由宏小区覆盖的其余区域。

![](img/d3b5170e189cada47beca3ef7379bd74_143_0.png)

图 5.13 位于宏小区边界的飞秒小区。

![](img/d3b5170e189cada47beca3ef7379bd74_143_1.png)

图 5.14 完全宏小区网络与五种基于飞秒小区的网络类别的功率传输比较。

从图 5.14 可以观察到，A、B、C、D 和 E 类网络中的近似功率传输均低于宏小区网络。

## 5.4 绿色云计算

在过去几年中，移动设备的使用大幅增加。智能手机已取代传统手机。智能手机的特点是除了语音通话和短信之外还具有多种功能。各种 Android 和 Windows 应用程序深受智能手机用户欢迎 [1]。在移动设备上执行这些应用程序面临许多挑战，例如高能耗、高 CPU 周期、存储容量、低带宽互联网连接等 [1]。这些问题可通过云计算解决。云计算的引入简化了通过互联网交付各种数据中心中存在的服务和资源 [2]。云计算为计算、存储和通信提供支持。云计算能够在云数据中心存储大量数据并执行各种计算和进程 [21,22]。表 5.5 展示了云数据中心与传统数据中心的比较。

| 比较参数 | 云数据中心 | 传统数据中心 |
|---|---|---|
| 可扩展性 | 高度可扩展 | 不可扩展 |
| 弹性 | 高弹性 | 低弹性 |
| 工作负载结构 | 简单工作负载结构 | 复杂工作负载结构 |
| 硬件性质 | 同构硬件结构 | 异构硬件结构 |
| 组织便捷性 | 易于在数据中心组织数据 | 难于在数据中心组织数据 |

![](img/d3b5170e189cada47beca3ef7379bd74_144_0.png)

图 5.15 云中的能耗。

尽管非常高效，但云计算（CC）的高性能最终会导致能耗增加 [21]。这无疑会导致温室气体排放，对环境有害。然而，存在一些可实现节能的技术，从而促成绿色云计算。为尽量减少该领域的能耗，节能针对云基础设施的以下区域 [21,22]，如图 5.15 所示：

- 1. 云数据中心和服务器
- 2. 云硬件
- 3. 云软件
- 4. 有线或无线网络

### 5.4.1 绿色云服务器

由于多种原因，云上的服务器会消耗能源，例如硬件上的巨大工作负载、为方便使用和高带宽而复制磁盘阵列和机器、用于存储大量数据的大容量内存、各种互连交换机以及负载的突然变化 [21]。通过服务器虚拟化/整合，大量用户可以共享一台服务器，这不仅提高了利用率，还减少了所需服务器的总数 [22]。用户无需知道其他用户正在执行的任务。此外，用户使用服务器时仿佛自己是服务器上的唯一用户 [22]。在需求低迷期间，部分服务器进入睡眠模式，从而降低能耗 [22]。

### 5.4.2 绿色云数据中心

计算能力需求的快速增长导致大量数据中心的建设。云数据中心存储大量数据，但消耗巨量能源，从而导致高运营成本并产生二氧化碳 [21–23]。因此，这些数据中心对生态和经济产生不利影响。数据中心节能框架的重要技术是虚拟化，如图 5.16 所示。

虚拟化简化了软件修改和可移植性 [22,23]。虚拟机（VM）或虚拟机监控程序能够在一个云与另一个云之间迁移 [23]。由于虚拟资源与物理资源之间的映射简便，虚拟化简化了资源管理过程。Beloglazon 和 Buyya [23] 为虚拟化云数据中心提出了一种资源管理方案，其目标是不断整合影响重新分配的 VM 并关闭空闲节点，以尽量减少能耗。在 Beloglazon 和 Buyya [23] 中，基于资源可用性提出了一种 VM 的动态重新分配方案。服务当前工作负载的物理节点数量被最小化，空闲节点被关闭以降低能耗。VM 重新分配算法如表 5.6 所示。

观察表明，虚拟化云数据中心的重新分配算法可实现显著节能，并有效构成绿色云计算的一部分。

![](img/d3b5170e189cada47beca3ef7379bd74_145_0.png)

表 5.6
面向节能云数据中心的虚拟机（VM）重新分配算法

- 1. 开始
- 2. 按当前利用率递减顺序排列 VM。
- 3. 将每个 VM 分配给由于该分配而导致能耗增加最小的主机。
- 4. 如果 VM 需要从一个主机重新分配到另一个主机，则遵循此处指定的两条规则之一：
  - a. 最小化迁移：迁移最少数量的 VM 以减少迁移开销；
  - b. 最高潜在增长：迁移 CPU 利用率最低的 VM，以提高相应的 CPU 利用率。
- 5. 结束 If
- 6. 结束

### 5.4.3 绿色云硬件

CPU 和各种硬件组件（如磁盘和网络设备）会消耗能源。在空闲状态下，这些单元消耗约 60% 的能源。这对环境来说是一个令人担忧的问题 [21,22]。通过用耗能更低的固态硬盘替换硬盘驱动器来推广节能硬件。不同的冗余硬件也可以设置为休眠状态，以实现节能。能源管理技术可分为静态能源管理和动态能源管理。静态能源管理在系统设计阶段处理电路、逻辑和架构，以提供节能设计 [21]。另一方面，动态能源管理旨在根据需求调整系统行为，以实现节能 [21]。

### 5.4.4 绿色云软件

执行系统软件、应用程序和在线服务所需的能源不断增加。云为执行大量软件应用程序提供了平台和基础设施 [21,22]，但结果是巨大的能耗。因此，为应对这一问题，采用了减少数据复制和任务传输的方法 [21]。

### 5.4.5 绿色有线或无线网络

有线和无线网络的能耗可以最小化。无线网络需要各种节能路由协议 [21]。优化数据包跳数至关重要，因为数据包流动也会消耗能源。负载均衡是另一种技术，它将服务请求分配给资源，从而实现低延迟并提高系统吞吐量 [21]。该技术可以在硬件和软件中实现 [21]。在负载均衡中，负载均衡器监听网络端口以接收服务请求 [21]。当服务请求到达时，轮询等调度算法会根据最快响应时间对其进行排序，以设置工作负载的执行顺序 [21,22]。每当服务从一个站点迁移到另一个站点时，应测量能耗。如果某个节点的能耗较高，则将服务转移到温度和负载较低的另一个节点 [22]。通过这种方式，实现了适当的负载均衡，从而有效降低有线和无线网络的能耗 [22]。





## 5.5 绿色移动云计算

通过降低常规能源的能耗，可以实现减少能源消耗的努力，从而带来经济和生态效益 [2,24]。直观地看，主要好处包括降低成本、节约能源和环境保护。

### 5.5.1 移动云基础设施中的节能

MCC中消耗的大部分能源因闲置云服务器而浪费。Rahman等人[24]和Li等人[25]讨论了一种移动云的节能架构，该架构考虑了在云服务器上高效部署应用程序。应用程序部署和迁移效率低下可能导致分配耗能相对较高的服务器机器。Rahman等人[24]提出的架构使用一种能量感知算法，根据工作负载的到达、离开和调整大小事件来创建应用程序部署和调度方案。Li等人[25]引入的策略识别了两种类型的服务器：

- Open Box：表示活动服务器
- Close Box：表示闲置服务器

该方法解决以下问题：

- 1. 工作负载到达率：新到达的工作负载替换现有工作负载。
- 2. 工作负载离开率：由离开的工作负载释放的资源被重新排列，以减少运行节点的数量。
- 3. 工作负载调整大小率：该速率涉及以下任一情况：
  - a. 工作负载膨胀：当应用程序或工作负载的数量增加时发生。它会影响其他工作负载的性能。
  - b. 工作负载收缩：当工作负载的数量减少时发生。结果，一些资源被释放，导致资源闲置和能源使用。

在此架构中，工作负载被紧密耦合，以最大限度地减少活动服务器（即开放框）的数量。在工作负载到达、离开或调整大小时，对资源进行适当映射对于防止资源和能源浪费是必要的。该方案有两个主要目标 [25]：

- 1. 减少活动服务器（即开放框）的数量
- 2. 减少迁移次数。

MCC的节能架构由几个功能组件组成 [25]，如图5.17所示：

- 全局控制器
- VM控制器

![](img/d3b5170e189cada47beca3ef7379bd74_148_0.png)

- 集中管理器
- 资源配置管理器
- 性能监视器

构成节能移动云基础设施架构的各个部分的功能 [25] 列于表5.7中。将内容从主云计算数据中心迁移到本地云数据中心（或更确切地说是迁移）的措施，可带来显著的节能效果 [2]。该技术适用于许多基于内容的应用，例如学术讲座、会议、博物馆等的远程学习。采用这种方法，能耗可降低至63%-70% [24]。基于MCC数据中心的方法虽然在绿色云技术中发挥着重要作用，但当为许多MCC数据中心购买和维护同一套设备的成本变得更高时，这种方法就失去了其重要性 [24]。

| No. | 描述 |
| :--- | :--- |
| 1 | 全局控制器由集中管理器和作业调度器组成，它们贯穿整个架构，而其他组件则部署在每个节点上。<br>a. 集中管理器根据应用程序的包含和迁移提供应用程序部署策略，并将方案发送给作业调度器。<br>b. 作业调度器将部署策略分解为一组用于应用程序包含和迁移的命令，并将命令发送给VM控制器。 |
| 2 | VM控制器根据从作业调度器接收到的命令执行或迁移应用程序。 |
| 3 | 资源配置管理器根据从性能监视器接收到的信息调整资源分配，并防止重复的应用程序迁移。 |
| 4 | 性能监视器监督构成系统的所有组件的性能。 |

### 5.5.2 绿色MCC的问题与需求

MCC节能的问题如下 [24]：

- 1. 开发和提供移动云服务，使移动设备的能耗最小化且不影响用户体验
- 2. 降低云数据中心的能耗
- 3. 设计计算卸载机制，以学习计算需求并就降低能耗做出决策

MCC节能的需求如下 [24]：

- 1. MCC所需的能量感知基础设施，有助于实现适当的资源管理
- 2. 开发适当的卸载管理算法
- 3. 开发节能通信的标准解决方案
- 4. 为云数据中心开发适当的应用程序迁移方案

## 5.6 使用移动云计算的绿色移动设备

移动云和移动计算服务的绿色计算已成为一个具有挑战性的问题，因为移动云供应商正在寻找节能解决方案以实现成本降低 [24-27]。在本节中，我们讨论并回顾了使用MCC的移动设备的现有节能策略。

为了有效降低使用MCC的移动设备的能耗，有两种策略可供选择：

- 1. 计算卸载
- 2. 资源管理

### 5.6.1 计算卸载

将计算从移动设备卸载到云端，可为移动设备带来显著的节能效果 [24,26]。然而，有必要确定将计算从移动设备卸载到云端的最佳条件；也就是说，卸载计算不应导致卸载成本超过卸载所节省的能量。许多研究表明，电池寿命是移动设备的基本资源之一，延长电池寿命被视为必要因素。电池寿命与设备消耗的能量成反比 [27]。许多计算密集型应用程序在移动设备内部执行时，会产生巨大的能耗。如果将这些应用程序卸载到云端，则可为移动客户端带来显著的节能效果 [26,27]。可采用三种方法来节省移动客户端的能源 [27]：

- 1. 使用更小的晶体管，由于其尺寸更小，能耗较低，但随着晶体管变小，需要更多的晶体管，能耗反而会增加。
- 2. 将时钟速度降低一半，导致执行时间翻倍；但能耗大幅降低。
- 3. 将计算整体从移动设备卸载到其他能够执行该应用程序的设备上。

Miettinen和Nurminen [26]讨论了利用MCC的移动客户端的能源效率。将计算卸载到云端的概念只能带来微小的节能效果。有人指出，在云计算背景下，移动客户端的关键方面在于计算能耗与通信能耗之间的权衡 [26]。用于计算将计算卸载到云端所节省能量的参数列于表5.8中。

如果移动设备在本地执行某些计算所消耗的能量为 \(E_{local}\)，而传输计算数据所消耗的能量为 \(E_{cloud}\)，则计算卸载的必要条件由 [26] 给出

\(E_{local} > E_{cloud}\) (5.12)

其中

\(E_{load} = \frac{D}{D_{off}}\) (5.13)

和

\(E_{local} = \frac{C}{C_{off}}\) (5.14)

| 参数 | 定义 |
| :--- | :--- |
| D | 要传输的数据（字节） |
| C | 计算需求（CPU周期） |
| \(D_{off}\) | 数据传输效率；即，给定能量下可传输的数据量 |
| \(C_{off}\) | 计算效率；即，每焦耳可执行的计算周期数 |
| I | 要执行的指令数量 |
| S | 云服务器速度 |
| M | 移动系统速度 |
| B | 网络带宽 |
| P | 移动设备执行计算所需的能量（瓦特） |
| \(P_i\) | 移动设备空闲时消耗的能量（瓦特） |
| \(P_r\) | 移动设备与云端收发数据时消耗的能量（瓦特） |





根据方程 5.12 至 5.14，可以观察到 [26]

$$ \frac{C}{D} = \frac{C_{off}}{D_{off}} $$ (5.15)

其中 D 是要传输的数据（以字节为单位）。C 是计算需求（以 CPU 周期为单位）。

Kumar 和 Lu [27] 开展了类似研究，以验证计算卸载是否能带来节能效果，以及在什么条件下可以实现。观察到

$$ T_{server} = \frac{I}{S} $$ (5.16) $$ T_{device} = \frac{I}{M} $$ (5.17)

其中 T_server 是服务器完成任务所需的时间。T_device 是设备完成任务所需的时间。

如果服务器和移动系统传输和接收 D 字节的数据，且 B 为网络带宽，则传输和接收数据需要 D/B 秒 [27]。现在，基于服务器和设备自身执行任务所消耗的能量以及数据传输所消耗的能量，决定是否卸载工作。拟议的卸载决策算法如表 5.9 所示。

如果由移动设备执行计算，则消耗的能量确定为 [27]

$$ E_c = P_c \cdot \frac{I}{M} $$ (5.18)

如果由服务器执行操作，则消耗的能量计算为 [27]

$$ E_c = P_s \cdot \frac{I}{S} + P_{tr} \cdot \frac{D}{B} $$ (5.19)

### 表 5.9 卸载决策算法

- 1. 开始
- 2. 如果移动设备有待卸载的应用程序，
- 3. 系统计算在移动设备内执行应用程序所需的能量。
- 4. 系统计算如果应用程序在云服务器上执行所节省的能量。
- 5. 如果节省的能量值为正，
- 6. 应用程序被卸载到云端。
- 7. 否则，应用程序在移动设备内执行，不卸载到云端。
- 8. 结束 If
- 9. 结束 If
- 10. 结束

然后，节省的能量由 [27] 给出

\( E_{save} = P_c \cdot \frac{I}{M} - P_c \cdot \frac{I}{S} - P_{tr} \cdot \frac{D}{B} \) (5.20)

如果服务器快 N 倍，则 \( S = N \cdot M \)。将 S 的值代入方程 5.20 得 [26]

\( E_{save} = \left( \frac{I}{M} \right) \left( P_c - \frac{P_c}{N} \right) - P_{tr} \cdot \frac{D}{B} \) (5.21)

当方程 5.21 给出正结果时，即可实现节能。Kumar 和 Lu [27] 证明，当需要大量计算 C 且通信量 D 相对较小时，卸载是有益的，如图 5.18 所示。

在该图中，移动设备和云端内应用程序执行的能量消耗分别使用方程 5.18 和 5.19 确定。在此模拟中，参数值假设为 \( M = 400 \)、\( P_c = 0.3 \) W、\( P_t = 0.9 \) W 和 \( P_{tr} = 1.3 \) W，考虑一款配备 400 MHz Intel XScale 处理器的 HP iPAQ PDA [27]。图形表示表明，对于大量指令，如果通信能耗较小，则将计算卸载到云端比在移动设备内执行效果更好 [27]。已观察到，卸载要求移动设备在需要数据传输时搜索可访问的无线接口 [27]。然而，过多的卸载也会增加移动设备发现网络的能耗。因此，管理卸载数量变得很重要。

![](img/d3b5170e189cada47beca3ef7379bd74_152_0.png)

图 5.18 应用程序执行的指令数与能耗关系图。

### 5.6.2 资源管理

高效的移动设备资源管理是 MCC 能效的关键问题。降低移动设备的能耗反过来可延长其电池寿命。Vallina-Rodriguez 和 Crowcroft [28] 讨论了使用资源管理架构来延长移动设备电池寿命的方法。所提架构是 Android OS 的扩展。该系统是一种以用户为中心的资源管理系统，通过定期监控用户、上下文、习惯以及静止、出行等行为来预测资源需求。它使移动设备能够通过无线网络访问附近移动设备的资源。由于其低能耗，提议使用蓝牙技术和进程间通信（IPC）来访问附近移动设备的资源 [28]。图 5.19 显示了资源管理架构。

该架构包含三个部分：

- 1. 活动管理器
- 2. 访问控制管理器
- 3. 操作系统管理器

架构三个部分的各项功能如表 5.10 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_153_0.png)

图 5.19 移动设备节能资源管理技术架构。

### 表 5.10 移动设备资源管理架构三个组成部分的功能

| 描述 |
|------|
| 1. 活动管理器监控 Android 及其应用框架的用户活动和运行时资源使用情况。 |
| 2. 访问控制管理器管理访问其他设备以使用资源。 |
| 3. 操作系统管理器执行管理本地资源、发现附近设备以及基于预测算法决定访问模式的活动 [28]。 |

该资源管理方案通过整合两个特性来工作 [28]：

- 1. 它在考虑用户活动的情况下，确定未来可能出现的资源需求。
- 2. 它使用无线接口和 IPC 促进对对等设备资源的访问。

该方案从手机中可用的信息收集用户活动知识，就像基站标识符在不消耗额外能量或成本的情况下提供用户位置一样 [24,28]。用户活动使用一组位置和时间来定义，其中资源在何时何地被执行、更改或可供使用。由于该方案根据用户需求分配资源，因此能带来显著的节能效果和灵活性，因为资源分配是动态的，且没有不必要的资源分配。

## 5.7 使用移动云计算的绿色微基站

在第 5.3 节中，我们讨论了微基站及其如何帮助降低移动网络的能耗。尽管微基站（FBS）以非常低的能量运行，但当成百上千个微基站被激活时，网络的总能耗会显著升高。Mukherjee 等人 [29] 阐述了将移动云计算与微基站技术相结合的概念，以降低 FBS 的能耗。图 5.20 以图形方式描绘了该系统模型，其中微基站需要执行的计算部分卸载到云端。当微基站（即 HNB）有数据需要处理时，它通过互联网将数据发送到云端进行处理。移动设备与微基站通过 Uu 接口连接。微基站通过 HNB-GW 与核心网络连接。SeGW 在互联网上为微基站和 HNB-GW 之间提供适当的安全机制 [29]。微基站通过 Iu-h 接口与 HNB-GW 连接。

![](img/d3b5170e189cada47beca3ef7379bd74_154_0.png)

图 5.20 基于移动云计算的微基站工作模型。

HNB-GW 通过 Iu 接口与核心网络连接。核心网络提供移动云服务。

微基站在开始运行时收集信息以评估环境。这些信息包括流量模式、用户移动性和干扰条件。收集信息后，执行以下方法：

- 微基站将与网络流量、干扰条件和用户移动性相关的收集信息处理卸载，并通过互联网将数据加密和硬件身份验证过程卸载到移动云。
- 云端通过互联网 SeGW 接收信息。
- 云端处理接收到的信息并执行数据加密和硬件身份验证。
- 云端通过互联网 SeGW 将处理结果发送到微基站。

因此，在微基站的活跃状态下，收集信息的处理、数据加密和硬件身份验证均在云端完成 [29]。针对卸载规范考虑了三种情况。在情况 1 中，收集信息的处理、数据加密和硬件身份验证均卸载到云端。在情况 2 中，仅将信息处理卸载到云端。在情况 3 中，仅将数据加密和硬件身份验证卸载到云端。Mukherjee 等人 [29] 表明，通过使用这三种卸载方案，可以降低微基站的能耗以及包括微基站和云端在内的总能耗，并延长微基站的电池寿命。

## 5.8 使用移动云计算的绿色无缝服务提供

移动云计算能高效降低移动设备的能耗，但该技术面临广域网延迟有限的主要问题。这影响了服务质量。移动用户希望在不长时间等待的情况下收到响应。因此，需要无缝服务。为此，Ravi 和 Peddoju [30] 提出了一种基于临时移动云的节能无缝服务提供方法。临时移动云 [24,30] 基于 MANET（移动临时网络）的原理。在此，云和临时移动云都用于卸载。当问题在临时移动云中易于解决时，不会将其卸载到云端 [30]。应用程序将在临时移动云本身中执行。因此，移动设备与云之间不必要的通信被最小化。结果，能耗降低，两种环境中的分布式计算提高了无缝服务。

### 5.8.1 临时移动云架构

临时移动云架构由 Rahman 等人和 Mukherjee 等人 [24,29] 分别提出。在该架构中，移动设备同时从临时移动云和默认云获取服务。在这种环境下，任务的一部分在移动设备上本地执行，其余部分由附近设备执行，



![](img/d3b5170e189cada47beca3ef7379bd74_156_0.png)

图 5.21 移动自组织云架构。

此时正在运行相同任务。移动自组织云的架构如图 5.21 所示，包含五个功能组件 [24]：

- 1. 应用程序管理器
- 2. 资源管理器
- 3. 上下文管理器
- 4. P2P 组件
- 5. 卸载管理器

移动自组织云架构各部分的功能 [24] 列于表 5.11 中。

当客户端需要无延迟地使用某项服务时，它会检查与云的连接可达性。如果连接已被占用，它将启动形成移动自组织云的过程，该云由多个域组成，每个域包含具有不同计算能力的各种移动设备 [30]。移动自组织云由位于客户端设备附近的若干移动设备组成。客户端启动形成移动自组织云的过程。一个域中的设备通过与邻域内的其他设备连接来形成更多域。域内设备相互互连，以协同执行任务。移动自组织云中的每个设备根据连接的可用性连接到云。移动自组织云的形成在图 5.22 中以图示方式描绘。表 5.12 描述了移动自组织云形成的过程。

构成一个域的移动设备数量取决于连接设备到该域的无线网络的容量。

### 表 5.11 移动自组织云组成部分的功能

- 1. 应用程序管理器执行启动应用程序并修改应用程序以纳入卸载特性（例如创建代理和 RPC 支持）的任务。应用程序管理器还会审查由资源管理器创建的配置文件，以检查是否需要创建虚拟云实例。

- 2. 资源管理器监控本地设备上的资源使用情况。对于每个应用程序，会生成一个配置文件以记录开发虚拟云所需的远程设备数量。这些配置文件由应用程序管理器（如步骤 1 所述）进行监控。

- 3. 上下文管理器执行从上下文小部件接收的上下文信息的同步。它使接收到的信息对其他进程可访问。它有三个子组件：
  - a. 上下文小部件：这些小部件处理与信息源的通信。
  - b. 上下文管理器：从接收到的信息中提取新上下文。
  - c. 社交管理器：跟踪用户之间的各种关系。

- 4. 如果有新设备集成到环境中或活动设备离开环境，P2P 组件会向上下文管理器发送警告。

- 5. 卸载管理器将任务从当前移动设备发送并管理到邻近移动设备，接受并处理来自远程设备的任务。

![](img/d3b5170e189cada47beca3ef7379bd74_157_0.png)

图 5.22 移动自组织云的形成。

### 表 5.12 移动自组织云的形成

| 序号 | 描述 |
| :--- | :--- |
| 1 | 移动设备 X 可能通过一个网络连接与其对等设备 Y 连接。Y 可能通过另一台设备 Z 连接，而 Z 不在 X 的附近。 |
| 2 | 设备 X 和 Y 形成一个域，而 Y 和 Z 形成另一个域。 |
| 3 | 因此，连接 X 和 Z 之间设备的是 Y。 |
| 4 | 如果设备 X 需要 Z 的服务，连接设备 Y 可用于提供服务的设备之间的通信。 |
| 5 | 以这种方式，许多设备可以连接在一起以获取服务。客户端设备可以借助发现模块了解其他域的设备。 |

### 5.8.2 移动自组织云的运行

所提框架 [30] 基本具有三个功能：服务发现、卸载决策和无缝服务。系统提供的服务以及客户端和对等设备之间模块为向用户提供服务而进行的交互在图 5.23 中有所描绘。服务发现模块帮助客户端设备查找移动自组织云中可访问的不同设备 [30]。该模块连接在客户端和对等设备之间，以发现对等设备提供的各种服务。客户端和对等设备的无缝服务模块根据连接的可达性交互，以决定是否继续服务。应用程序和数据可以卸载到移动自组织云或默认云中执行。卸载决策受带宽、设备和应用程序特性的影响 [30]。卸载模块与服务发现模块和无缝服务模块交互，以做出适当的卸载决策。

![](img/d3b5170e189cada47beca3ef7379bd74_158_0.png)

图 5.23 构成移动自组织云架构的模块之间的交互。

| 唯一 ID | 提供的服务 | 计算能力 | 网络特性 | 距离 | 可用能量 |
|---|---|---|---|---|---|

移动自组织云的三个基本功能被视为模块，如下文各节所述 [30]。

#### 5.8.2.1 模块 1：服务发现

域中的每个设备都有各种服务可提供。设备提供的服务通过发现消息进行宣告。通过服务发现，域中的设备可以了解另一个域中服务的可用性。当设备进入移动自组织云时，会宣告发现消息。该消息被所有其他设备接收，它们会更新各自的服务发现表。发现表的结构如表 5.13 所示。

- **唯一 ID**：它标识移动自组织云中的特定服务。
- **提供的服务**：它指定设备准备提供的服务。
- **计算能力**：它指定设备的处理能力，例如处理器类型、内存容量等。
- **网络特性**：它指定其连接到另一个网络的媒介以及带宽详细信息。
- **距离**：它指定在宣告时到达设备所需的跳数。初始值设置为 0。消息接收后，该值会由每个设备更新。如果接收到的跳数为零，设备将距离更新为 1。这有助于了解到达设备需要多少跳。
- **可用能量**：它指定为向其他设备提供服务所需的能量，以便在决定是否卸载内容时为设备分配权重。

每个设备将服务发现表传播到其连接的设备。接收到表后，接收设备将其与自己的表进行比较并相应更新信息。该表由设备用于在选择设备以获取服务时做出适当决策。

#### 5.8.2.2 模块 2：无缝服务

为了提供无缝服务，需要跟踪移动自组织云中设备的信号强度。接收信号强度指示（RSSI）是一种用于此目的的度量，并维护一个阈值 RSSI。

中间移动设备帮助客户端从其他设备获取服务。当中间设备发现信号强度低于阈值时，它会中断服务并将其传递给附近配置相似的设备。如果未找到此类设备，则将中间结果传递给客户端以进行进一步操作。图 5.24 显示何时从云或对等设备获取服务。此阈值策略在请求服务的客户端设备上执行 [30]。





![](img/d3b5170e189cada47beca3ef7379bd74_160_0.png)

图 5.24 显示从云、跨域设备或同域设备获取服务的阈值示意图。

#### 5.8.2.3 模块 3：卸载决策

卸载应用程序有助于以并行或分布式方式执行它们。应用程序的总计算成本是将数据卸载到云 ($C_{cloud}$)、将模块卸载到各个对等方 ($C_{peer}$) 以及在设备本身内计算应用程序一部分 ($C_{mobile}$) 的成本之和 [30]。为了实现移动设备的节能，使用对等方、云和移动设备的总计算成本必须小于在移动设备本身内计算所有模块的计算成本。总计算成本由 Ravi 和 Peddoju [30] 给出

```
$Total_i = (C_{cloud}) + \sum_{i=0}^{n} C_{peer} + C_{mobile}$ (5.22)
```

使用公式 5.22，确定计算的总成本。

### 5.8.3 移动自组织云的问题与挑战

移动自组织云存在某些相关问题和挑战，如下所示 [30]：

- 信任管理：为了防止入侵者，有必要在对等设备之间提供信任管理。

- 移动自组织云中的负载均衡：必须进行高效的负载均衡，以便在其他设备保持空闲时，任何时刻都没有设备过载。

- 移动自组织云中的弹性：必须提供动态决策，以便根据需要随时进行更改。

## 5.9 移动云计算环境中的绿色位置感知

基于位置的服务和应用程序在 MCC 环境中兼具用户移动性和云资源的优势。但这些应用的特点是能耗高。在本节中，我们将讨论 MCC 环境中一些节能的基于位置的应用程序 [31]。最近的位置感知技术使用 GPS、Wi-Fi 和 GSM。观察发现，GPS 可提供 9 小时的连续服务，而 Wi-Fi 和 GSM 分别提供 40 小时和 60 小时。然而，尽管 GPS 能耗高，但因其准确性而优于其他技术。在本节中，我们首先讨论 MCC 的商业模式和基于位置的应用程序 (LBA) 的相关商业产品，然后讨论 MCC 环境中使用的一些位置感知方法。LBA 是 MCC 架构软件即服务 (SaaS) 层中最具代表性的应用程序之一。它获取用户的当前位置，并提供一系列与用户位置相关的服务，如社交网络、医疗保健、移动商务等。Ma 等人 [31] 讨论了 MCC 环境中某些节能的基于位置的服务。

EnTracked (面向移动设备的节能鲁棒位置跟踪) [31,32] 使用加速度计检测位置。它以鲁棒且节能的方式定位移动设备。EnTracked 服务器向 EnTracked 客户端发送位置确定请求。EnTracked 客户端使用 GPS 确定位置并将响应发送到服务器，服务器再将响应转发给请求的应用程序。它进一步扩展为 EnTracked [33] (面向移动设备的节能轨迹跟踪)，该系统执行轨迹跟踪，而不是像 EnTracked 那样执行位置跟踪。作为所讨论方法的替代方案，使用了 CAPS (基于 cell-ID 的辅助定位系统) [34]，该系统基于遍历路线的稳定性和一致的 cell-ID 转移点。CAPS 采用 cell-ID 序列匹配，根据 cell-ID 和 GPS 位置的历史记录确定用户位置 [34]。它记录用户的路线，即访问过的 cell-ID，以备将来使用。EnLoc (面向移动电话的节能定位) [35] 旨在借助逻辑移动树 (LMT) 记录个人的实际移动情况，如图 5.25 和 5.26 所示。LMT 的顶点也称为不确定点 [31]。基本思想是在少数不确定点采样活动，并允许 EnLoc [35] 预测其余部分。前述方案高度依赖且受限于用户移动性的时空一致性 [31]。它无法处理用户偏离习惯的情况。因此，EnLoc [35] 使用大群体的移动性作为个人移动性的指标 [31]。

EnLoc [35] 根据大群体的统计行为为给定区域生成概率图 [30,34]。然后，可以预测个人在该区域的移动性 [31]。例如，设想一个人靠近 X 街的交通路口；由于此人以前从未去过 X 街，因此很难预见他或她在路口会如何行动。然而，如果几乎所有人都向右转进入 Y 街，此人的

![](img/d3b5170e189cada47beca3ef7379bd74_162_0.png)

图 5.25
空间逻辑移动树 (LMT)。

![](img/d3b5170e189cada47beca3ef7379bd74_162_1.png)

图 5.26
时空 LMT。

进展可以相应确定。所讨论方法的比较分析见表 5.14。

| 比较参数 | EnTracked [32] | EnTracked [33] | CAPS [34] | EnLoc [35] |
| :--- | :--- | :--- | :--- | :--- |
| 目标传感器 | 位置跟踪 GPS、加速度计 | 轨迹跟踪 GPS、罗盘、加速度计 | 轨迹跟踪 GSM（带 GPS） | 位置跟踪 GPS、罗盘、Wi-Fi 加速度计 |
| 方案 | 通过跟踪携带 GPS 设备的行人用户，动态确定用户的当前位置 | 使用低能耗传感器进行动态计算，并确定用户遍历的整个路线 | 将 cell ID 序列与先前序列匹配，以确定用户的整个路线 | 使用逻辑移动树确定用户位置 |

迄今讨论的所有程序都与感知相关，在现实世界场景中组织，并已被证明是节能的 [31–35]。

## 5.10 结论

MCC 是一种流行技术，能高效降低移动设备的能耗，从而发展绿色移动网络。在本章中，我们讨论了绿色移动计算、绿色云计算和绿色移动云计算。研究了移动设备节能资源管理架构以及移动云计算节能的问题和需求。讨论了使用 MCC 降低移动设备能耗的方法。图形表示表明，与所需通信量相比，当需要执行大量计算时，将计算卸载到移动云是有用的。讨论了用于提供无缝服务的自组织云架构及其功能。还描述了几种面向移动云环境的绿色位置管理应用程序。观察到，采用绿色 MCC 可以实现高效的绿色移动网络，并且该技术可应用于飞秒小区网络。在基于飞秒小区的网络中使用 MCC 可以降低其中每个飞秒小区的能耗，从而实现更环保的基于飞秒小区的移动网络。

## 问题

- 1. 什么是绿色移动计算？解释其组成部分。
- 2. 讨论仅基于宏小区的网络与基于飞秒小区的网络相比的能效。

- 3. 定义绿色移动云计算。
- 4. 什么是飞秒小区？飞秒小区如何帮助使移动网络“绿色”？
- 5. 解释基于 MCC 的飞秒小区工作模型。
- 6. 讨论绿色切换算法。此外，针对绿色协议比较切换延迟与数据大小和速度。
- 7. 绿色 MCC 的问题和需求是什么？
- 8. 当 MCC 环境成为“绿色”网络时，基于位置的服务和应用程序如何从中受益？

## 参考文献

- 1. A. Beri, E. Gelenbe, M. D. Girolamo, G. Giuliani, H. D. Meer, M. Q. Dang, 和 K. Pentikousis，节能云计算，The Computer Journal，53(7)，1045–1051，2010。
- 2. H. T. Dinh, C. Lee, D. Niyato, 和 P. Wang，移动云计算综述：架构、应用和方法，Wireless Communications and Mobile Computing，13(18)，1587–1611，2013。
- 3. X. Wang, A. V. Vasilakos, M. Chen, Y. Liu, 和 T. T. Kwon，绿色移动网络综述：机遇与挑战，Mobile Networks and Applications，17(1)，4–20，2012。
- 4. W. Fisher, M. Suchara, 和 J. Rexford，绿化骨干网络：通过关闭捆绑链路中的电缆来降低能耗，第一届 ACM SIGCOMM 绿色网络研讨会论文集，新德里，印度，ACM，第 29–34 页，2010。
- 5. B. Hellen, S. Seetharaman, P. Mahadevan, Y. Yiakoumis, P. Sharma, S. Banerjee, 和 N. McKeown，ElasticTree：数据中心网络节能，National Spatial Data Infrastructure，3，19–21，2010。
- 6. A. M. Marson, L. Chiaraviglio, D. Ciullo, 和 M. Meo，蜂窝接入网最优节能，通信研讨会，德累斯顿，德国，IEEE，第 1–5 页，2009。
- 7. S. Zhou, J. Gong, Z. Yang, Z. Niu, 和 P. Yang，具有动态基站节能的绿色移动接入网，ACM MobiCom，9(262)，10–12，2009。
- 8. Z. Niu, Y. Wu, J. Gong, 和 Z. Yang，面向成本高效绿色蜂窝网络的小区缩放，IEEE Communications Magazine，48(11)，74–79，2010。
- 9. A. Mukherjee 和 D. De，面向智能、节能和频谱高效绿色移动网络的拥塞检测、预防和避免策略，Journal of Computational Intelligence and Electronic Systems，2(1)，1–19，2013。
- 10. J. Zhang, G. Roche, 和 L. De，飞秒小区：技术与部署，John Wiley & Sons Ltd.，奇切斯特，英国，2010。
- 11. S. Yeh, S. Talwar, S. Lee, 和 H. Kim，WiMAX 飞秒小区：网络架构、容量和覆盖的视角，IEEE Communications Magazine，46(10)，58–63，2008。
- 12. H. Claussen, L. Ho, 和 L. G. Samuel，飞秒小区部署的覆盖自优化，无线电信研讨会，Pomona，CA，IEEE，第 278–285 页，2008。
- 13. I. Ashraf, L. T. W. Ho, 和 H. Claussen，通过用户活动检测提高飞秒小区基站的能效，IEEE 无线通信与网络会议论文集，悉尼，澳大利亚，第 1–5 页，2010。
- 14. Y. S. Chen 和 C. Y. Wu，两层 OFDMA 宏小区–飞秒小区网络中的绿色切换协议，Mathematical and Computer Modelling，57(11)，2184–2131，2013。
- 15. N. V. Rodriguez, P. Hui, J. Crowcroft, 和 A. Rice，耗尽电池统计：了解移动手持设备的能源需求，第二届 ACM SIGCOMM 移动手持设备网络、系统与应用研讨会论文集，新德里，印度，ACM，第 9–14 页，2010。





- 16. F. R. Dogar, P. Steenkiste, and K. Papagiannaki, Catnap: 利用高带宽无线接口为移动设备节省能源, 载于第八届移动系统、应用与服务国际会议论文集, San Francisco, CA, ACM, pp. 107–122, 2010.
- 17. X. Lu, E. Erkip, Y. Wang, and D. Goodman, 无线信道上的节能多媒体通信, IEEE 通信选区杂志, 21(10), 1738–1751, 2003.
- 18. S. A. Baset, J. Reich, J. Janak, P. Kasparek, V. Misra, D. Rubenstein, and H. Schulzrinne, IP 电话有多环保, 载于第一届 ACM SIGCOMM 绿色网络研讨会论文集, New Delhi, India, ACM, pp. 77–84, 2010.
- 19. J. He, P. Loskot, T. O’Farrell, V. Friderikos, S. Armour, and J. Thompson, 绿色无线接入网络的节能架构与技术, 载于第五届国际 ICST 通信与网络会议, Beijing, China, IEEE, pp. 1–6, 2010.
- 20. A. Mukherjee, S. Bhattacharjee, S. Pal, and D. De, 基于飞秒小区的移动网络绿色能源消耗方法, Computer Networks, Elsevier, 57(1), 162–178, 2012.
- 21. M. Kaur, G. Kaur, and P. Singh, 绿色云的激进节能框架, International Journal of Emerging Trends and Technology in Computer Science, 2(1), 171–175, 2013.
- 22. J. Baliga, R. W. Ayre, K. Hinton, and R. S. Tucker, 绿色云计算：平衡处理、存储和传输中的能源, IEEE 论文集, 99(1), 149–167, 2011.
- 23. A. Beloglazov and R. Buyya, 云数据中心中虚拟机的节能分配, 载于第十届 IEEE/ACM 集群、云和网格计算国际会议, Melbourne, Australia, pp. 577–578, 2010.
- 24. M. Rahman, J. Gao, and W. Tsai, 移动云计算中的节能, 载于 IEEE 云工程国际会议论文集, Redwood City, CA, pp. 285–291, 2013.
- 25. B. Li, J. Li, J. Huai, T. Wo, Q. Li, and L. Zhong, EnaCloud: 云计算环境中节能的应用实时部署方法, 载于 IEEE 云计算国际会议, Bangalore, India, pp. 17–24, 2009.
- 26. P. A. Miettinen and J. K. Nurminen, 云计算中移动客户端的能源效率, 载于第二届 USENIX 云计算热点会议论文集, USENIX Association, New York, p. 4, 2010.
- 27. K. Kumar and Y. Lu, 面向移动用户的云计算：卸载计算能否节省能源？Computer, 43(4), 51–56, 2010.
- 28. N. Vallina-Rodriguez and J. Crowcroft, ErdOS: 实现移动操作系统的节能, 载于第六届 MobiArch 国际研讨会论文集, Bethesda, MD, ACM, pp. 37–42, 2011.
- 29. A. Mukherjee, P. Gupta, and D. De, 基于移动云计算的飞秒小区网络节能卸载策略, Applications and Innovations in Mobile Computing, 2014, 28–35, 2014.
- 30. A. Ravi and S. K. Peddoju, 移动云计算中的节能无缝服务提供, 载于 IEEE 第七届面向服务系统工程国际研讨会, Redwood City, CA, pp. 463–471, 2013.
- 31. X. Ma, Y. Cui, and I. Stojmenovic, 移动云计算中基于位置的应用的能源效率：一项综述, Procedia Computer Science, 10, 577–584, 2012.
- 32. M. B. Kjaergaard, J. Langdal, T. Godsk, and T. Toftkjerr, EnTracked: 移动设备的节能鲁棒位置跟踪, 载于第七届移动系统、应用与服务国际会议论文集, Krakow, Poland, ACM, pp. 221–234, 2009.
- 33. M. B. Kjaergaard, S. Bhattacharya, H. Blunck, and P. Nurmi, 移动设备的节能轨迹跟踪, 载于第九届移动系统、应用与服务国际会议论文集, Washington, DC, ACM, pp. 307–320, 2011.
- 34. J. Paek, K. Kim, J. P. Singh, and R. Govindan, 基于小区 ID 序列匹配的智能手机节能定位, 载于第九届移动系统、应用与服务国际会议论文集, Washington, DC, ACM, pp. 293–306, 2011.
- 35. I. Constandache, S. Gaonkar, M. Sayler, R. Roy Choudhury, and L. Cox, EnLoc: 移动电话的节能定位, 载于 INFOCOM, Rio de Janeiro, Brazil, IEEE, pp. 2716–2720, 2009.

# 6 移动云计算中的资源分配

![](img/d3b5170e189cada47beca3ef7379bd74_167_0.png)

**摘要** 移动云计算中快速资源分配与释放是一个充满挑战的领域。本章讨论了移动云计算的各种资源分配方案，包括节能资源管理。还介绍了不同的任务调度方法。探讨了资源分配领域面临的挑战。

**关键词：** 移动云计算，资源，能源，调度。

## 6.1 引言

移动计算和云计算这两个不同但重要的领域的出现，催生了移动云计算（MCC）这一新概念。移动设备在存储和处理能力方面存在局限性。在 MCC 中，移动设备通过将其任务和数据卸载到资源丰富的云端来增强自身能力。云是内存、存储、处理能力、网络、服务器、数据库和应用程序等资源的丰富集合。云用户以“按使用付费”或“弹性”的方式使用这些资源。当用户向云端发送服务请求时，云服务提供商将所需资源分配给用户。因此，云服务提供商采用合理的资源分配策略以维持云的服务质量（QoS）至关重要。

已经开发出多种资源分配方法[1–3]、策略、算法和中间件。本章将讨论有关 MCC 资源分配的各种框架和问题。

## 6.2 移动云计算中资源分配的重要性

资源分配[4]在 MCC 中具有重大意义。只有适当的资源分配才能增强移动设备并满足用户需求。因此，云能够维持其 QoS。如果没有资源分配策略，可能会出现多种不同的情况。最优资源分配策略可以避免以下情况：

- 资源争用：当两个应用程序同时尝试访问同一资源时，会出现这种情况。
- 资源稀缺：当资源有限时，会出现这种情况。
- 资源碎片化：当资源孤立时，会出现这种情况。尽管资源丰富，但无法将其分配给需要的应用程序。
- 资源过度配置：当应用程序获得的资源多于其需求时，会出现这种情况。
- 资源配置不足：当分配给应用程序的资源少于其需求时，会出现这种情况。

因此，资源分配在 MCC 中发挥着重要作用。

## 6.3 移动云计算中的资源分配策略

许多资源分配策略（如图 6.1 所示）已经为 MCC 开发出来。

![](img/d3b5170e189cada47beca3ef7379bd74_169_0.png)

图 6.1 资源分配策略。

### 6.3.1 基于半马尔可夫决策过程（SMDP）的 MCC 资源分配

云根据资源或位置包含多个域。动态选择相邻云域的步骤如下：

- 步骤 1：接收来自客户端的服务请求。
- 步骤 2：决定本地域是否可以容纳该请求。
- 步骤 3：如果本地域可以容纳该请求，则接受服务请求并为其分配资源。
- 步骤 4：如果本地域无法容纳该请求，则向相邻域发送跨域传输请求。
- 步骤 5：收集相邻域的决定。如果至少有一个相邻域可以接受，则选择可以容纳该请求的域，并将服务转移到所选的相邻域。如果相邻域无法接受，则拒绝服务请求。

当服务请求到达云端时，云控制器根据用户位置将请求转移到本地云域。然后，根据用户请求为其分配单个或多个虚拟机（VM）。如果本地域不足以满足用户请求的需求，则将请求转移到其他资源丰富的云域。在不同域中管理云资源是一项关键任务。Liang 等人[5]提出了一种服务决策系统，使用 SMDP（半马尔可夫决策过程）进行跨域服务转移，以在多个云域之间平衡计算负载。与贪婪方法[5]相比，它通过最大限度地减少显著降低云系统和用户满意度的服务拒绝次数来最大化奖励。

根据决策过程算法，当新的移动云服务请求到达时，云控制器会检查几个事项，例如预期系统收益和预期系统开支，包括计算期间占用 VM 的成本、云与移动设备之间的通信成本，以及



移动设备的功耗。如果资源可用且所有条件均满足，则本地域接受服务请求。否则，它会将跨域传输请求发送到相邻的云域。如果该域接受请求，则它将分配资源；否则，服务请求将被简单拒绝，用户必须在设备本身上运行任务。

#### 6.3.1.1 云的系统模型

MCC 是一个由不同云域组成的系统。每个域由不同资源组成，例如存储、处理单元和内存。假设一个云域有 n 个 VM 资源，一个服务占用 n 个 VM。这里，\(n \in [1, 2, 3, ..., N]\)，其中 \(n \le N\)。新服务请求和发往云域的跨域服务请求均遵循均值分别为 \(\gamma_{nwc}\) 和 \(\gamma_{int}\) 的泊松分布。一个 VM 的计算速率为 \(\sigma\)。因此，n 个 VM 的计算时间为 1/\(\mu_{ns}\)。

#### 6.3.1.2 云的系统状态

分配给 n 个 VM 的已服务请求数为 serv_v。因此，单个云域中被占用的 VM 总数将为 \(\sum_{n}^{n} (serv_v * n)\)。新服务请求和跨域服务请求的到达率分别为 \(\lambda_{nwc}\) 和 \(\lambda_{int}\)。在服务完成并释放 VM 后，云域中的 VM 需要更新。服务的离开为 \(D_v\)。因此，任何事件 \(ev\) 都将描述为 \(ev \in E[\lambda_{nwc}, \lambda_{int}, D_v, D_v, ... D_v]\)。最后，系统状态 \(St\) 将由当前服务（带有占用的 VM 数量）和事件组成。事件可以是到达或离开，表示为

\(St = [\overline{serv_v}, ev]\) (6.1)

其中 \(\overline{serv_v} = \{serv_{v_1}, serv_{v_2}, ..., serv_{v_N}\}\)。

#### 6.3.1.3 云的操作

根据接收到的请求，可能有三种操作：接受、转移和拒绝，表示为

\(ac(serv) = n\) (6.2)

其中
\(n \in \{1, 2, ... N\}\)
\(ac(n) = 0\)
\(ac(n) = -1\)

当服务完成并离开云域时，仅更新可用 VM 列表。

#### 6.3.1.4 丢弃概率

丢弃概率是拒绝传入请求的概率，该请求可能是新请求或跨域请求。因此，有两种丢弃概率。

当本地云域和相邻云域都无法处理请求时，它们会拒绝该请求，任务被迫在客户端设备上运行。新服务请求的丢弃概率表示为

\( P_{new0} = \frac{\sum_{s \in \{S_{new} | A_{new}=0\}} \tau_{(S_{new}, A_{new})}}{\sum_{r=-2, r \neq -1} \left( \sum_{s \in \{S_{new} | A_{new}=r\}} \tau_{(S_{new}, A_{new})} \right)} \) (6.3)

跨域服务传输请求的丢弃概率表示为

\( P_{int0} = \frac{\sum_{s \in \{S_{int} | A_{int}=0\}} \tau_{(S_{int}, A_{int})}}{\sum_{r=-2, r \neq -1} \left( \sum_{s \in \{S_{int} | A_{int}=r\}} \tau_{(S_{int}, A_{int})} \right)} \) (6.4)

其中 \( r \in \{1, 2, ..., N\} \) 但 \( r \neq n \)，且 \( \tau_{(S_{new}, A_{new})} \)、\( \tau_{(S_{int}, A_{int})} \) 分别是根据新服务请求和跨域服务请求的状态概率。

#### 6.3.1.5 SMDP 与贪心方法的比较

SMDP 与贪心方案的比较见图 6.2 和 6.3。贪心算法始终寻找下一个最佳选择。它从不回溯到过去的选择，也从不预判选择是否会产生负面影响。在贪心方法中，云系统会向任何服务请求分配尽可能多的 VM。而在 SMDP 中，VM 是在检查预期系统收益和开支后分配的。因此，当新服务请求和跨域服务传输请求的数量

![](img/d3b5170e189cada47beca3ef7379bd74_171_0.png)

图 6.2 SMDP 与贪心方法在跨域传输请求丢弃概率上的比较。

![](img/d3b5170e189cada47beca3ef7379bd74_172_0.png)

图 6.3 SMDP 与贪心方法在新服务请求丢弃概率上的比较。

增加时，贪心方法中的丢弃概率会增加。在 SMDP 中，服务拒绝率比贪心方法降低了 20%。

### 6.3.2 使用基于活动成本法的任务调度

在 MCC 环境中，任务调度是一个非常重要的问题。这里，任务是指从移动设备卸载的作业。任务调度是根据任务的要求和特性，将卸载的任务映射到云中可用资源的过程。Sing 和 Ahmed [6] 使用了基于活动成本法（ABC）算法来使任务调度达到最优。

#### 6.3.2.1 基于活动成本法算法

ABC 算法具有父子关系结构，几乎像树结构。基于活动的算法的树结构如图 6.4 所示。每个任务都有特定的到达时间。根据任务的到达时间，它们被存储在一个父队列中。在检查任务所需的资源和数据后，它被存储在两个不同的队列中：可用队列和部分可用队列。任务可能有依赖关系，也可能是独立的。根据任务的依赖关系，它们被存储在不同的队列中。然后，如果任务需要来自其他数据中心的数据资源，任务将被存储在不同的基于类别的队列中。在类别队列之后，根据任务的优先级，又有三个队列：高、中、低。优先级根据完成时间、资源、所需空间和利润等几个因素来衡量。

![](img/d3b5170e189cada47beca3ef7379bd74_173_0.png)

图 6.4 用于任务调度的基于活动的算法。

任务的优先级按 [6] 计算如下

$$ K_i = \frac{\sum_{j=0}^n (T_{i,j} + S_{i,j} + C_{i,j})}{P_i} $$ (6.5)

- 其中
- $K_i$ 是第 $i$ 个任务的优先级
- $T_{i,j}$ 是完成第 $i$ 个任务的第 $j$ 个活动所需的时间
- $S_{i,j}$ 是运行第 $i$ 个任务的第 $j$ 个活动所需的空间
- $C_{i,j}$ 是第 $i$ 个任务的第 $j$ 个活动在资源方面的成本
- $P_i$ 是完成第 $i$ 个任务的利润
- $n$ 是第 $i$ 个任务的活动总数

在测量不同任务的优先级后，它们被分配到高、中、低优先级队列中。当高优先级任务获得资源并执行时，中队列中的任务将转移到高优先级队列。

#### 算法 6.1 基于活动成本法

- 1. Begin
- 2. for all task do
- 3. 存储在父队列中
- 4. end for
- 5. for every $i$th task do
- 6. 检查是否所有资源都可用
- 7. if yes
- 8. 移动到可用队列
- 9. else
- 10. 移动到部分可用队列
- 11. end for
- 12. for all tasks at queue available do
- 13. 检查是否独立
- 14. if yes
- 15. 移动到独立队列
- 16. else
- 17. 移动到依赖队列
- 18. end for
- 19. for all task at queue
- 20. 计算优先级 $K_i$
- 21. end for
- 22. for every K, do
- 23. 将任务放入适当的优先级队列：高、中、低
- 24. end for
- 25. 比较优先级，选择最高优先级的任务执行
- 26. while system is running task do
- 27. 检查是否有新任务可用
- 28. if yes
- 29. 计算优先级并放入适当的队列
- 30. else continue
- 31. end if
- 32. 扫描队列以修改优先级
- 33. if queues are not empty
- 34. 选择最高优先级的新任务
- 35. else
- 36. 等待新任务到达
- 37. end if
- 38. end while
- 39. End

#### 6.3.2.2 ABC 算法的性能

ABC 算法在执行成本和任务完成时间方面都很高效。Sing 和 Ahmed [6] 与资源分配的贪心方法进行了比较，并证明当云小节 [7] 的数量增加时，ABC 算法表现更好。

这两种方法在执行成本方面的比较如图 6.5 所示，实验数据见表 6.1。

ABC 算法与贪心方法在任务完成时间方面的比较如图 6.6 所示，实验数据见表 6.2。

### 6.3.3 使用中间件的资源分配

在 MCC 中，移动设备资源密集型部分被卸载到云端以获得更好的执行环境。这类应用称为云辅助移动应用或 CAM-app。Ferber 等人 [8] 提出了一种用于资源分配的中间件



![](img/d3b5170e189cada47beca3ef7379bd74_175_0.png)

图 6.5 ABC 与贪心算法在执行成本方面的对比。

#### 表 6.1 ABC 与贪心算法中的执行成本

| 云let数量 | ABC 算法中的执行成本 | 贪心算法中的执行成本 |
|---|---|---|
| 25 | 565.91 | 735.68 |
| 50 | 1131.82 | 1471.36 |
| 75 | 1697.73 | 2207.05 |
| 100 | 2263.6 | 2942.73 |

Source: Sing, L.S.V. and Ahmed, J., Int. J. Res. Dev. Technol. Manage. Sci., 21, 1, 2014.

![](img/d3b5170e189cada47beca3ef7379bd74_175_1.png)

图 6.6 ABC 与贪心算法在任务完成时间方面的对比。

#### 表 6.2 ABC 与贪心算法中的任务完成时间

| 云let数量 | ABC 算法中的完成时间 | 贪心算法中的完成时间 |
|---|---|---|
| 25 | 52.97 | 58.97 |
| 50 | 164.66 | 181.62 |
| 75 | 334.79 | 399.90 |
| 100 | 584.68 | 654.03 |
| 125 | 910.04 | 997.99 |
| 150 | 1298.50 | 1439.75 |

Source: Sing, L.S.V. and Ahmed, J., Int. J. Res. Dev. Technol. Manage. Sci., 21, 1, 2014.

resources for Java-based CAM-apps to ensure users' demand of resources from the cloud. It implements the entire server-side feature to enable CAM-apps. The main features are as follows:

- 托管远程服务
- 资源管理与分配
- 记账与计费

#### 6.3.3.1 中间件架构

要实现远程服务，使用远程对象。当请求到达时，创建远程对象的实例。中间件中使用会话密钥和包装类。会话密钥反映远程对象的生命周期：创建、使用和销毁。它还提供对网络故障的容错能力。因此，当当前链路中断时，用户可以切换到另一个网络接口或接入点。它还支持 REST、RMI 和 CORBA。中间件由三个模块组成（图 6.7）：

- 固定主服务器
- 用于记账/计费的固定服务器
- 弹性云资源集

![](img/d3b5170e189cada47beca3ef7379bd74_176_0.png)

图 6.7 中间件架构。

云资源是一个完整的虚拟机，包含作为远程对象 (robj) 的远程服务实例并运行它们。客户端从主服务器请求远程对象，并根据服务级别协议 (SLA) 指定所需的服务质量。在服务交付过程中，首先对客户端进行身份验证并生成会话 ID，通信以点对点方式使用会话 ID 从 VM 发送到客户端。所有通信均带有 SSL 证书存储在日志中，日志将用于后续计费。会话 ID 用于描述分配时间远程对象的生命周期：创建、使用和销毁。

#### 6.3.3.2 资源分配策略

使用中间件有两种不同的资源分配策略。

##### 6.3.3.2.1 独占分配 VM

根据第一种策略 [8]，中间件永远不会将多个远程服务分配给单个 VM。只会将一个服务分配给单个 VM。因此，远程服务可以充分利用 VM 的全部容量。在最坏的情况下，客户端需要等待一定时间，直到启动新 VM 来处理请求。等待 VM 空闲或启动的时间是这种方法的主要缺点。

##### 算法 6.2 独占分配 VM

```
Required: robj (place a remote object on a vm)
1. if |VM_free| < 1 then
2.   vm_r = createnewVM()
3.   VM_r = VM_r ∪ {vm_r}
4.   while ready_m, do
5.     wait(1s)
6.   end while
7.   F_assign(vm_r, robj)
8. else
9.   F_assign(vm_r, robj) with vm_r ∈ VM_free
10. VM_free = VM_free - vm_r
11. end if
```

其中 VM_free = vm ∈ VM_free。F_assign(vm_r, robj) 是将远程对象分配给特定 VM。

##### 6.3.3.2.2 立即分配 VM

根据第二种策略 [8]，中间件在客户端远程服务请求时立即分配 VM。在这里，客户端无需等待 VM 空闲或启动。如果所有 VM 都被占用，则将占用率最低的 VM 分配给请求。这种方法的主要缺点是可能会使 VM 过载，因为请求分配没有上限。

##### 算法 6.3 立即分配 VM

```
Required: robj (place a remote object on a vm)
1. if |VM_pre| < 1 then
2.   F_assign(vm_n, robj) with vm_n = argmin(load(vm_n))
3. else
4.   F_assign(vm_n, robj) with vm_n ∈ VM_pre
5.   VM_pre = VM_pre - vm_n
6. end if
```

其中 VM_pre = vm ∈ VM_pre。F_assign(vm_n, robj) 是将远程对象分配给特定 VM。

### 6.3.4 能源感知型资源分配

云计算将基础设施、平台和软件作为服务交付，这些服务按使用量付费模式提供给消费者。云计算为 IT 公司在基础硬件和软件基础设施方面提供了显著优势。数据中心存在能源使用问题，这是一个具有挑战性和复杂性的问题，因为需要大量服务器和磁盘来快速处理数据，以应对数据的快速增长。能源感知型资源分配 [9] 的目标是最大限度地降低能源消耗、高效处理和利用计算机基础设施。用于最大限度地降低功耗的主要技术是将工作负载分配给最少数量的物理节点并关闭空闲节点。

#### 6.3.4.1 绿色云架构

云旨在将架构设计为虚拟服务（应用逻辑、硬件、用户界面和数据库）的网络，并设计下一代数据中心，以便任何人可以按需在全球访问和部署多个应用程序，费用取决于 QoS 要求。要开发绿色云架构，需要四个实体 [9]：消费者/经纪人、绿色服务分配器、VM 和物理机。绿色云架构的高层视图如图 6.8 所示。

- 消费者或经纪人：云消费者或其经纪人向云提交服务请求。部署 Web 应用程序的云消费者，用户数量可以访问它。
- 绿色服务分配器：它充当云基础设施和消费者之间的接口。它包含一些组件，如绿色谈判者、服务分析器、消费者画像、定价、服务调度器、VM 管理器和记账。
- 绿色谈判者：它与消费者/经纪人沟通，以在云提供商和消费者之间达成带有指定价格和罚金（针对 SLA 违约）的 SLA。
- 服务分析器：对于提交的请求，服务分析器在接受前推断和分析服务要求。因此，它分别需要来自 VM 管理器和能源监视器的动态信息和最近负载。
- 消费者画像：它专门收集消费者的特征，以便重要消费者可以享受特殊特权并相对于其他消费者获得优先权。

![](img/d3b5170e189cada47beca3ef7379bd74_179_0.png)

- 定价：它决定收费和服务请求以管理资源的供需，并促进服务分配，有效地对其进行优先级排序。
- 能源监视器：它观察 VM 和物理机的能源消耗，并将此信息提供给 VM 管理器，以做出节能的资源分配决策。
- 服务调度器：它将请求分配给 VM 并控制已分配 VM 的资源特权。如果客户请求了自动缩放功能，它还决定何时添加或删除 VM 以满足需求。
- VM 管理器：它跟踪 VM 的可用性及其供应使用情况。它负责配置新 VM 以及在物理机之间重新分配 VM 以适应部署。
- 记账：它监控 VM 对资源的实际使用情况，并计算资源使用成本。资源使用的历史数据可用于改进资源分配决策。
- 虚拟机：多个 VM 根据传入请求在单个物理机上动态具有启动时间和停止时间，从而提供在同一物理机上配置各种资源组以满足不同服务请求要求的灵活性。多个 VM 可以在单个物理机上并发运行基于不同操作系统环境的应用程序。
- 物理机：物理计算服务器提供硬件基础设施，以形成虚拟化资源来满足服务需求。





#### 6.3.4.2 能源感知数据中心资源分配

Beloglazov 等人 [9] 基于若干问题进行了 VM 放置和 VM 选择，以提供节能的资源分配。这些问题包括服务器的过度电源循环，这会降低云可靠性；在动态环境中关闭资源，这会影响 QoS；以及每次确保 SLA，这可能会降低应用程序的准确性能。

VM 分配：VM 分配 [9] 分为两部分：(1) 接受新的 VM 请求并将 VM 放置在主机上，以及 (2) 优化当前的 VM 分配。当前的 VM 分配在两个步骤中进行优化。在第一步中，选择需要迁移的 VM；在第二步中，使用修改后的最佳递减算法将 VM 放置在主机上。在此过程中，VM 按当前 CPU 利用率的递减顺序排序，并分配给功耗增加最少的主机。

##### 算法 6.4 修改后的最佳递减算法

```
1. Input: hostList, vmList Output: allocations of VMs
2. vmList.sortDecreasingUtilization()
3. for each VM in vmList do
4.     minPower <- MAX
5.     allocatedHost <- NULL
6.     for each host in hostList do
7.         if host has enough resource for VM then
8.             Power <- estimatePower(host,VM)
9.             if Power < minPower then
10.                allocatedHost <- host
11.                minPower <- Power
12.         if allocatedHost != NULL then
13.             Allocate VM to allocatedHost
14. return allocation
```

VM 选择和迁移最小化：对于 VM 选择，Beloglazov 等人 [9] 使用了三种双阈值策略。在此过程中，上下阈值用于主机，并且 CPU 的总利用率保持在这些阈值之下。如果主机低于阈值，则所有 VM 将从主机中移除，主机将进入空闲功耗模式。如果某个主机的 CPU 利用率超过上阈值，则将一些 VM 从主机迁移以减少功耗。

如果主机超过任何一个阈值，则应从主机中迁移最少数量的 VM。为了实现最少数量的 VM 迁移，Beloglazov 等人 [9] 提出了一种算法。首先，VM 列表按 CPU 利用率递减顺序排序。然后，查找满足两个条件的 VM：VM 的利用率应高于主机总体利用率与上利用率阈值之间的差值。如果将 VM 从主机迁移，则上阈值与新利用率之间的差值应是所有 VM 提供的值中的最小值。如果任何 VM 满足这两个条件，则将该特定 VM 从主机中移除。

##### 算法 6.5 迁移最小化

```
1. Input: hostList Output: migrationList
2. for each host in hostList do
3.   vmList <- h.getVmList()
4.   vmList.sortDecreasingUtilization()
5.   hUtil <- h.getUtil()
6.   hUtil <- h.getUtil()
7.   bestFitUtil <- MAX
8.   While hUtil > thresh_up do
9.     for each VM in vmList do
10.     if vm.getUtil() > hUtil - thresh_up then
11.       t <- vm.getUtil() - hUtil + thresh_up
12.       if t < bestFitUtil then
13.         bestFitUtil <- t
14.         bestFitVm <- vm
15.     else
16.       if bestFitUtil = MAX then
17.         bestFitUtil <- vm
18.         break
19.     hUtil <- hUtil - bestFitVm()
20.     migrationList.add(h.getVmList())
21.     vmList.remove(bestFitVm)
22.   if hUtil < thresh_low then
23.     migrationList.add(h.getVmList())
24.     vmList.remove(h.getVmList())
25. return migrationList
```

### 6.3.5 基于熵的 FIFO 方法的 MCC 资源分配

目前，由于移动设备的处理能力（使用四核、八核芯片）得到增强，在 MCC 环境中将移动设备作为资源的研究正在增加。过去 2-3 年间，移动设备（智能手机、平板电脑、笔记本电脑）的用户数量大幅增长，并且随着时间的推移，这一数量将继续增加。这一日益增长的趋势促使研究人员调查在云计算环境中使用移动设备。

在此方法 [10] 中，资源根据移动设备的熵按 FIFO 顺序分配。熵按 [10] 如下计算：

![](img/d3b5170e189cada47beca3ef7379bd74_181_0.png)

其中

- t 是移动设备向云发送资源请求的时间
- M 是云中移动设备的总数

设置一个预定义的阈值。对于每个移动设备，首先使用公式 6.6 计算熵，然后将其与预定义的阈值进行比较。如果熵大于或等于阈值，则将资源分配给该设备；否则，拒绝该请求。如果多个移动设备满足条件，则按 FIFO 顺序将资源分配给这些设备。

例如，考虑 10 个移动设备 M1、M2、...、M10。它们尝试访问三个资源 R1、R2 和 R3。如果多个移动设备尝试访问相同的资源，则会发生资源竞争。为避免这种情况，我们计算每个设备的熵（表 6.3 和 6.4）。

假设 M1、M5 和 M9 正在请求资源 R1；M2、M4、M6 和 M10 正在请求资源 R2；M3、M7 和 M8 正在请求资源 R3。设预定义阈值为 0.5。

现在计算每个移动设备的熵值，结果如表 6.5 所示。

从表 6.5 可以看出，M1 满足条件；也就是说，M1 的熵等于预定义阈值，因此资源 R1 分配给 M1，其他设备的请求被拒绝。对于资源 R2，多个设备（M2、M4）满足条件。由于 M2 最先请求该资源，因此资源分配给 M2，其余设备将稍后服务。资源 R3 分配给设备 M3，因为 M3 满足阈值条件。

#### 表 6.3 请求资源的移动设备

| M | M1 | M2 | M3 | M4 | M5 | M6 | M7 | M8 | M9 | M10 |
|---|---|---|---|---|---|---|---|---|---|---|
| R | R1 | R2 | R3 | R2 | R1 | R2 | R3 | R3 | R1 | R2 |

注：M 表示移动设备，R 表示资源。M1、M5、M9 请求资源 R1；M2、M4、M6、M10 请求资源 R2；M3、M7、M8 请求资源 R3。

#### 表 6.4 带时间信息的移动设备

| M | M1 | M2 | M3 | M4 | M5 | M6 | M7 | M8 | M9 | M10 |
|---|---|---|---|---|---|---|---|---|---|---|
| t | 3 | 2 | 5 | 4 | 6 | 7 | 6 | 9 | 8 | 9 |

注：此处 M 表示移动设备，t 表示时间段。

#### 表 6.5 带熵值的移动设备

| 资源 | 移动设备 | 熵 | 时间 |
|---|---|---|---|
| R1 | M1 | 0.5 | 3 |
| | M5 | 0.4 | 6 |
| | M9 | 0.3 | 8 |
| R2 | M2 | 0.5 | 2 |
| | M4 | 0.5 | 4 |
| | M6 | 0.4 | 7 |
| | M10 | 0.1 | 9 |
| R3 | M3 | 0.5 | 5 |
| | M7 | 0.4 | 6 |
| | M8 | 0.1 | 9 |

#### 算法 6.6 基于熵的 FIFO 方法

- 1. 根据资源分配设置阈值。
- 2. 将阈值存储到 TRS。
- 3. 对于每个请求资源的移动设备 do
- 4.     计算熵
-            E (M) = – (l/M) log2 (l/M)
-            [l 表示移动设备请求资源的时间段，M 表示云中移动设备的总数。]
- 5.     将熵值存储到 ENT
- 6.     if ENT>=TRS
- 7.         将请求移动到队列
- 8.     else
- 9.         资源不分配给该设备
- 10.    end if
- 11. end for

### 6.3.6 MCC 资源分配的拍卖机制

在拍卖机制中，资源被视为商品，云服务提供商被视为卖家，资源用户被视为买家。拍卖机制 [11] 的工作方式如下，如图 6.9 所示。

首先，用户发送资源请求。收到请求后，云服务提供商向用户发送确认，其中包含定价详情和资源的有效期。现在，用户向云服务提供商提交资源投标。投标包含资源的估值。用户 i 对资源 j 的估值表示为 V_ij。收到所有投标后，云服务提供商比较所有用户的估值，并选择并存储最高投标值。现在，云服务提供商将最高值发送给除最高出价者以外的所有用户，并启动一个计时器，下一轮投标估值应在该计时器内提交。如果计时器过期，最高出价的用户将获得资源；否则，流程将继续。

![](img/d3b5170e189cada47beca3ef7379bd74_183_0.png)

图 6.9 拍卖方法。





#### 算法 6.7 基于拍卖的资源分配

- 1. 用户向云端发送资源请求 R。
- 2. 云端发送 ACK [ACK 包含资源的定价和有效性]
- 3. 用户向 CSP 提交他们的出价 (V_i)
- 4. CSP 检查所有 V 的值，选择最高值并将其存储到 Hbid。
- 5. 将 Hbid 发送给所有用户（发送者除外），并启动一个计时器，在计时器期间提交下一轮出价。
- 6. 如果计时器过期
- 7. 出价最高的用户获得资源。
- 8. 否则
- 9. 重复步骤 3 到 5。
- 10. 结束 if

## 6.4 移动云计算中资源分配的研究挑战

MCC 系统中存在多种资源分配策略和方法，可提供更高水平的 QoS 并确保 SLA。不过，仍有一些领域需要更多关注。

### 6.4.1 能源感知内存管理

处理单元和内存单元是云系统的核心。CPU 在云端中消耗的能量最高，内存是第二大耗电单元。随着云端使用量日益快速增长，内存和 CPU 也在增加。因此，这导致了巨大的功耗。多核处理器非常节能。另一方面，内存技术尚未表现出能源效率 [9]。数据中心在网络和磁盘存储方面也存在同样的问题。

### 6.4.2 维持严格的服务级别协议 (SLA)

SLA 在维持云系统 QoS 方面起着至关重要的作用。严格的 SLA 始终试图避免性能下降，这是一项非常困难的工作。这里产生了许多问题 [9]：如何预测性能峰值？如果考虑多个系统资源，如何确定哪些 VM、何时以及迁移到何处以防止性能下降？如何为大规模系统开发跨多个资源的 VM 放置优化的快速有效算法？这些问题必须得到解答。

### 6.4.3 不同资源分配策略的合并

已开发出许多资源分配策略。但它们每次都无法优化每个领域。例如，基于活动的资源分配策略 [6] 在任务调度方面表现很好，但不考虑能源效率因素。修改后的最佳递减适配方法不考虑任务的优先级因素 [9]。因此，通过合并不同方法，可以在系统性能和能源效率之间做出积极的权衡。

## 6.5 结论

资源分配是 MCC 环境中的主要运营问题之一。任务从移动设备卸载到云端后，云服务商会使用所需资源分配任务。本章讨论了资源分配的重要性、策略和未来挑战，并对比了不同方法。我们希望改进现有方法的不足，克服资源分配策略的所有挑战，以维持 MCC 系统的适当 QoS。

## 问题

- 1. 什么是 MCC 中的资源分配？
- 2. 资源分配在 MCC 中的意义是什么？
- 3. 描述 MCC 中的不同资源分配策略。
- 4. 讨论 MCC 中基于 SMDP 的资源分配。
- 5. SMDP 或贪心方法：哪个更好，为什么？
- 6. 基于活动的算法如何用于使任务调度最优？
- 7. 描述使用中间件的不同资源分配策略。
- 8. 使用合适的示例，解释基于熵的 FIFO 方法在 MCC 中的资源分配。
- 9. 解释使用拍卖方法的资源分配策略。
- 10. 什么是虚拟机？在能源感知数据中心资源分配中如何进行 VM 分配？

## 参考文献

- 1. J. S. Park 和 E. Y. Lee，移动云计算中资源管理的基于熵的分组技术，Ubiquitous Information Technologies and Applications，214，773–780，2013。
- 2. Y. Ge, Y. Zhang, Q. Qiu 和 Y. H. Lu，移动云计算系统中整体能量最小化的博弈论资源分配，载于：ACM/IEEE 低功耗电子与设计国际研讨会论文集，意大利罗马，第 279–284 页，2012。
- 3. D. Minarolli 和 B. Freisleben，云计算中虚拟机的基于效用的资源分配，载于：IEEE 计算机与通信研讨会，希腊科孚岛，第 410–417 页，2011。
- 4. R. Patel 和 S. Patel，云计算中资源分配策略综述，International Journal of Engineering Research & Technology，2(1)，2–5，2013。
- 5. H. Liang, L. X. Cai, D. Huang, X. Shen 和 D. Peng，移动云网络中跨域资源分配的基于 SMDP 的服务模型，IEEE 车辆技术汇刊，61(5)，2222–2232，2012。
- 6. L. S. V. Sing 和 J. Ahmed，云计算中任务调度与资源分配问题的贪心算法，International Journal of Research & Development in Technology and Management Science，21(1)，1–17，2014。
- 7. M. Satyanarayanan, P. Bahl, R. Caceres 和 N. Davies，移动计算中基于 VM 的云小机的论证，IEEE 普适计算，8(4)，14–23，2009。
- 8. M. Ferber, T. Rauber, M. H. C. Torres 和 T. Holvoet，云辅助移动应用的资源分配，载于：IEEE 第五届云计算国际会议，夏威夷檀香山，第 400–407 页，2012。
- 9. A. Beloglazov, J. Abawajy 和 R. Buyya，云计算数据中心高效管理的能源感知资源分配启发式方法，Future Generation Computer Systems，28(5)，755–768，2012。
- 10. P. Akki 和 Y. M. Roopa，移动云计算中基于熵的 FIFO 方法的资源分配，International Journal of Engineering Research，4(1)，1289–1292，2013。
- 11. Y. Zhang, D. Niyato 和 P. Wang，移动云计算系统中资源分配的拍卖机制，载于：K. Ren 等（编），Wireless Algorithms, Systems, and Applications，Springer，德国柏林，第 76–87 页，2013。

# 7 传感器移动云计算

![](img/d3b5170e189cada47beca3ef7379bd74_187_0.png)

**摘要** 传感器移动云计算（SMCC）是当今的一个新兴研究领域。它是无线传感器网络与移动云计算（MCC）的集成。本章研究了 SMCC 的架构和应用。开发了该架构的生命周期模型。还讨论了 SMCC 的不同挑战。

**关键词：** 无线传感器网络，移动云计算，传感器云，城市感知。

## 7.1 引言

无线传感器网络（WSN）从商业和技术两个角度都受到了广泛关注，因为它们有潜力在医疗保健、工业自动化、资产管理、环境监测、交通运输等领域提供有吸引力的解决方案。有限的处理能力、电池寿命和通信速度是 WSN 的主要问题 [1]。云计算在聚合传感器数据并利用聚合数据以实现更大覆盖范围和相关性方面提供了新机遇，并提供可扩展的处理能力。云计算在我们的日常生活中变得越来越普遍。它在分布式计算环境中日益增长的普及正在影响使用云环境进行存储和数据处理的趋势。传感器网络和云计算技术的快速增长导致了一个名为传感器云的新平台的出现。它将 WSN 与云计算的数据中心模型相结合 [2]。传感器云的主要目标是促进传感器和软件对象的连接，以构建以社区为中心的感知应用。为了探索这种传感器，各种类型的数据将推动在云端进行分析和挖掘的日益增长的能力 [3]。传感器云计算的一个应用是医生的虚拟社区，其中使用各种传感器和云计算技术来监测患者的健康状况。





云计算是一种真正的范式，它通过互联网协议访问虚拟化资源，在分布式网络上执行应用程序和服务。云以软件即服务（SaaS）的形式提供软件，软件部署在云中，用户可以通过互联网访问软件。这消除了安装软件的需求。云服务是云计算堆栈的一个层，包括在商业互联网上以分布式方式运行的软件组件 [4]。

为了扩展传感器云的服务，可以将移动设备与其集成，这种基础设施称为传感器移动云计算（SMCC）[5]。在此方案中，传感器数据通过移动设备发送到云中。由于引入了移动设备，通信比基本的传感器-云通信更加实时和普遍。这种SMCC应用之一是移动健康监测，用于远程监测患者健康。

## 7.2 无线传感器网络

传感器网络由大量在地理区域内密集部署的传感器节点组成。传感器网络协议和算法必须具有自组织能力。WSN节点由四个基本组件组成：低功耗感知设备、嵌入式处理器、无线通信子系统和电源模块。嵌入式处理器通常用于收集和处理来自传感器的信号。无线通信子系统用于数据传输。为此，使用了不同的通信技术，例如IEEE 802.15.4、Zigbee和射频识别（RFID）。电源由能量有限的电池组成。

传感器网络由多种不同类型的传感器组成，例如热传感器、雷达、地震传感器、声学传感器、磁传感器和视觉传感器，能够监测各种条件，包括温度、湿度、车辆移动、压力、土壤成分、噪声水平、特定物体的存在等。传感器节点可用于连续感知、事件检测、事件ID、位置感知和执行器的本地控制。

### 7.2.1 WSN的不同部署技术

在常规部署中，数据通过预定义路径路由。这种部署通常用于家庭网络、工业领域等。随机部署是指传感器节点散布在有限区域内。当节点部署不是预定义时，簇头的最优定位成为关键问题。随机部署通常用于救援行动。传感器节点的移动性弥补了部署的不足，并可以被风、水、车辆等外部力量被动移动。这种类型的传感器通常用于战场监视以及火灾、火山爆发和海啸等紧急情况 [6]。

![](img/d3b5170e189cada47beca3ef7379bd74_189_0.png)

图 7.1 传感器网络的基本架构。

### 7.2.2 WSN架构

在WSN中，一种重要的方法是聚类，以延长网络寿命。该方法将传感器节点分组为簇，并选举簇头（CHs），簇头充当簇的协调器。簇头从传感器节点收集数据，并将聚合数据发送到汇聚点或基站。簇头可以随机选择，也可以根据一个或多个标准选择。传感器节点散布在整个网络中。传感器将数据发送到簇头，最后簇头将聚合数据发送到汇聚点。然后，通过互联网，用户或控制器可以从远程位置访问这些数据（图 7.1）。

## 7.3 传感器云

传感器云基础设施是云计算的一种更广泛形式。云计算弹性地存储和处理传感器感知的数据，这些传感器散布在网络中。传感器云服务架构将云计算与WSN集成，以克服WSN面临的障碍，并提供新的更好的设施 [3]。传感器云累积并处理多个传感器网络感知的信息，促进信息共享，并使用户之间在云上协作应用程序。

云基础设施管理一组或一系列过滤器，用于对传感器数据进行在线分析。物理传感器节点用于感知不同的应用，例如交通监测、健康监测、军事用途、天气预报等。传感器节点被编程以运行所需的应用程序。在每个传感器节点上，应用程序由应用程序感知，并直接通过基站或通过其他节点的多跳发送回云中的网关。

云为客户端提供按需服务和存储资源。它通过互联网提供对这些资源的访问，在资源需求突然增加时非常有用 [2]。

### 7.3.1 传感器云架构

传感器云的主要组件包括客户端模块、门户模块、配置模块、资源管理、监控模块、虚拟传感器组模块和物理传感器模块。

- 客户端模块：客户端层是最终用户通过Web浏览器访问用户界面来使用传感器云基础设施的地方。
- 门户模块：该模块为客户端提供访问传感器云基础设施的接口。
- 配置模块：这提供根据用户的特定需求自动配置虚拟传感器组 [3]。
- 资源管理：服务器、存储等是用于虚拟传感器的IT资源，以及传感器云架构中配置模块使用的模板。
- 监控模块：该层监控虚拟传感器层和云基础设施。
- 虚拟传感器组模块：该层旨在帮助用户动态使用物理传感器层。
- 物理传感器模块：传感器用于根据应用要求感知环境或患者身体。

传感器云分层架构的主要组件将在下一节中描述。

- 1. 登录：最终用户通过Web浏览器登录门户。
- 2. 选择虚拟传感器组模板：门户从数据库获取虚拟传感器组和虚拟传感器的模板列表。最终用户从列表中选择所需的模板。
- 3. 请求虚拟传感器组：通过在门户上选择模板，最终用户请求虚拟传感器组。门户调用配置服务器并提供输入参数（例如，模板ID、用户ID和虚拟组名称）。
- 4. 预留IT资源：配置服务器首先为虚拟传感器组预留IT资源，然后，如果现有虚拟服务器上没有剩余资源，会自动提供带有监控代理的新虚拟服务器，并预留IT资源。
- 5. 获取模板并配置：配置服务器从数据库获取虚拟传感器和虚拟传感器组的模板。虚拟传感器组在所选虚拟服务器上配置。
- 6. 通知完成：配置服务器通过电子邮件通知最终用户已获得请求的虚拟传感器组。它还包含最新记录来描述虚拟传感器组（图 7.2）。

传感器云的分层架构描述如下：

- 第1层—门户服务器：门户服务器向客户端浏览器提供网页，用于配置、请求或销毁虚拟传感器组、控制创建的虚拟传感器模板、监控其虚拟传感器、检查使用相关费用，以及登录和登出 [6]。
- 第2层—配置服务器：配置服务器主动响应门户服务器的请求来安排虚拟传感器组。工作流是预定义的，并由工作流引擎控制。按适当顺序执行工作流。当配置服务器收到客户端请求时，首先检查并预留IT资源池以供进一步处理。客户端通过模板使用虚拟传感器组。服务器检索这些模板，然后配置虚拟传感器组。配置后，虚拟传感器组的作业或定义会被更新，并配置代理来监控虚拟传感器 [3]。
- 监控服务器：监控服务器通过服务器和虚拟服务器的代理监控虚拟传感器的状态。与状态报告相关的接收数据存储在数据库中。通过Web浏览器，客户端可以获取有关虚拟传感器的监控信息。传感器云管理员也会监控服务器的状态。

### 7.3.2 传感器云的优势

将WSN与云计算合并形成传感器云有几个优势。WSN的缺点通过将其添加到云计算中得以克服 [7]。传感器云的优势如图 7.3 所示。

### 7.3.3 传感器云的移动扩展

将传感器云扩展到SMCC的主要原因是其提供的功能 [8]：

- 1. 移动性：用于处理计算并建立与互联网的连接以发送数据。
- 2. 低功耗：移动设备的电池功耗低于其他设备，例如便携设备上的能量有限。
- 3. 通信能力（普遍性）：移动设备有助于建立无线连接，以便随时随地访问数据或从主机获取用户配置文件，并实现用户之间的通信。可以通过语音、视频通话和消息进行通信。





FIGURE 7.2 传感器云计算系统架构。

Web 浏览器
门户服务器
预配服务器
IT 资源
虚拟组传感器
虚拟组传感器
虚拟机上的虚拟传感器组
监控服务器
物理传感器

第 1 层
第 2 层
第 3 层

客户端
门户
预配
资源管理
虚拟传感器组
监控
物理传感器

![](img/d3b5170e189cada47beca3ef7379bd74_193_0.png)

FIGURE 7.3 云计算与 WSN 的融合。

## 7.4 传感器移动云计算

SMCC 是移动云计算（MCC）的一个新兴领域。它用于一些应用，例如救援服务、医疗保健等。移动设备正在配备各种传感器，以从环境或人体中感知数据，并通过互联网将汇总数据发送到云端。通过在传感器和云服务器之间引入移动电话，借助智能数据过滤和融合技术，可以减少数据通信开销。研究表明，传感器移动云中的数据传输所需能量少于传感器云中的数据传输。因此，MCC 在无线传感器网络中发挥着重要作用。

### 7.4.1 传感器移动云计算架构

传感器移动云架构旨在提高传感器移动网络的能力。这里，能力是指数据处理、内存管理、数据通信和能源效率。由于能力从传感器到移动设备，再从移动设备到云端不断增加，传感器、移动设备和云的集成（即 SMCC）极大地提高了能力 [9]。架构的主要组件将在下一节中描述，其图示见图 7.4。

- 1. 物理传感器：传感器被任意放置在各种位置（例如，人体上）用于监测。不同的应用使用不同的传感器。便携式心电图（ECG）系统使用连接到心脏的智能手机，并将心律数据传输给医疗服务提供商。一种哮喘传感器已被开发出来，用于跟踪可能对哮喘患者造成问题的环境条件。

- 2. 移动电话：从图 7.4 可以清楚地看出，传感器数据通过蓝牙或 Zigbee 网络发送到移动电话。移动电话收集传感器数据，处理数据，并将其传输到云端进行进一步处理 [9]。低计算设备（如移动电话）可用于过滤传感器数据。

#### 云层

客户端和应用程序 ID 的信息详情被存储

数据库

服务器

由特定应用程序每天获取数据

处理结果被推送回服务器

Web 门户

分析师可以通过 Web 门户访问结果数据

系统管理员

使用云中注册的若干 IT 资源，在此处处理数据

来自移动设备的传感器数据被发送到服务器，以便在云端内访问

#### 移动层

累积数据通过 GPRS/Wi-Fi 发送到服务器

传感器数据被发送到移动设备（即，移动电话、笔记本电脑、平板电脑等）

#### 传感器层

传感器数据通过蓝牙或 Zigbee 传输到手机

运动身体传感器

健康传感器

基础设施传感器

FIGURE 7.4 传感器移动云框图。

通常，Wi-Fi 用于在移动设备和云端之间建立通信。如果 Wi-Fi 不可用，3G 和 4G 技术允许将收集的传感器数据发送到云端。

- 3. 移动网络：移动电话将传感器数据发送到移动网络中部署的 WAP（无线应用协议）服务器。包含 WAP 服务器和后端数据库的移动网络如图 7.4 所示。

移动设备通过基站（即基站收发台 BTSs 或接入点）连接到移动网络，这些基站与现有移动网络建立连接，并在网络与移动设备之间提供功能接口 [10]。HLR 是移动网络中的一个重要数据库，存储移动设备的识别号码（IMEI 号码）以及与相应 SIM 卡关联的用户详细信息。这样，特定用户可以通过 WAP 服务器进行追踪。身份验证、授权和计费由移动网络运营商根据本地代理和数据库中存储的订户信息进行控制。订户的请求通过互联网传送到云端。云服务提供商处理请求，并将其发送到相应的云服务，这些云服务基于公用事业计算、虚拟化和面向服务架构的概念开发。

- 4. 系统管理员：系统管理员管理云端，云端通过互联网连接到 WAP 服务器。系统管理员从 WAP 服务器获取数据，在云服务器中进行处理，云服务器在开始数据处理前分配 IT 资源。云服务器运行用户应用程序，并计算从传感器节点收集的数据。存在 Web 门户，分析师可以通过这些门户访问结果，并为特定应用向客户端提供适当的决策。

在 SMCC 中，事件由客户端的移动电话生成，带有特定的事件 ID 和订户 ID，并发送到云端进行处理。该架构的主要组件之一是系统管理员，它可以从移动网络中部署的 HLR 数据库中检索特定客户端的数据。在识别客户端后，事件被发送到云服务器。专家通过 Web 门户登录，并将合适的决策发送到客户端。

### 7.4.2 传感器移动云计算服务生命周期模型

在本节中，描述了 SMCC 的服务生命周期。操作从客户端触发。传感器从客户端或环境中收集数据，该信号通过客户端的手持移动设备传递到云端。最后，专家监控信息并将响应发送到客户端。该服务模型的工作流程将在下文详细描述：

- 物理传感器：传感器根据应用程序感知数据。

- 客户端：由最终用户触发一个事件，应用程序传感器数据被收集，并通过移动设备发送到云服务器。

- 预留 IT 资源：云服务器用于动态存储传感器数据。数据管理和计算也由云端处理。

- 专家监控：医生或救援团队等专家监控从移动电话接收到的数据，如果发现任何异常，则采取行动。

- 响应：专家团队通过向其移动设备发送消息，将建议传输给订户，并采取快速行动提供帮助 [6]。

### 7.4.3 救援服务模型系统架构

在本节中，展示了救援服务的特定系统架构。该架构分为四层：

- 1. 多感知移动设备
- 2. 紧急云
- 3. 附近人员
- 4. 救援人员

该架构如图 7.5 所示。

1. 多感知移动设备：多感知移动设备可以从环境或人员行为中收集广泛的感知数据。当发生紧急情况时，用于为救援机构决策收集重要数据的传感器主要是视觉、音频、运动、位置、环境和生理传感器。为了检测任何紧急事件，感知信号应自动处理。为了提取有意义的信息，这些感知数据在移动设备中进行过滤。如果信息包含预定义模式，则被认为是有意义的。根据用户定义的标准，事件被分类并发送到紧急云 [6]。

![](img/d3b5170e189cada47beca3ef7379bd74_196_0.png)

FIGURE 7.5 救援服务传感器移动云计算系统架构。（来自 Chen, Y.J. et al., Sensors-assisted rescue service architecture in mobile cloud computing, Wireless Communications and Networking Conference, 2013, pp. 4557–4462。）





2. 紧急云：由于来自移动设备的事件信息是从本地视角生成的，且在紧急情况下进行感知，可能信息不完整，因此紧急云必须进一步从通用视角识别完整事件。随后，利用收集的数据分析紧急事件范围内的环境，以支持救援规划。例如，城市区域和山区的紧急事件可能需要不同的救援方法和政策。此外，诸如可为处于紧急状态的人员提供指引的避难所最短路径等救援信息，会发送到移动设备。最后，紧急云根据救援单位的工作负载和位置，将救援任务分发给相应的救援单位。

3. 附近人员：在紧急情况下，受害者附近的人可能比远方的救援单位能提供即时帮助。因此，紧急消息也可以广播给附近的人。有时，从灾难区域撤离过程的预测也可以作为紧急消息广播给当地人员。

4. 救援人员：移动设备将不断更新灾难区域人员的情况信息，并将此类信息发送到紧急服务云中。情况信息也会被分析和更新，以向救援单位提供紧急信息。

#### 7.4.3.1 救援服务模型性能分析

本节描述了早期救援模型的性能分析。传输连续信号的功耗是SMCC中的主要约束之一。图7.6显示了移动设备相对于时间的剩余电池寿命。图7.7显示了本地服务器操作与云服务器操作之间的延迟时间。

![](img/d3b5170e189cada47beca3ef7379bd74_197_0.png)

图7.6 时间与剩余电池寿命。

![](img/d3b5170e189cada47beca3ef7379bd74_198_0.png)

图7.7 救援请求数量与云和本地服务器延迟。

功耗：救援系统在后台运行，在发生意外紧急事件时由用户的智能手机触发。有必要计算移动设备的功耗。图7.6显示了救援模式和待机模式下的功耗。在救援模式下，经过特定时间段后，数据从移动设备发送到云端，GPS系统有助于识别人员的确切位置。在此期间，电池会随时间不断耗电[6]。当有人需要帮助时，他会触发一个事件。从传感器收集的数据会从他的移动设备发送出去。云端启动救援程序，开始救援模式。当用户不需要该应用程序时，它默认处于待机模式。

延迟分析：图7.7显示了关于本地服务器和云服务器容量的延迟比较。通常，部署在移动网络中的服务器被称为“本地服务器”，配备了运行频率为2.4 GHz的Intel Core i5处理器和8 GB内存。云服务器可配置多达16个CPU、128 GB内存和2.5 TB存储。在云服务器中，救援路径规划运行动态规划算法，根据实时道路状态信息计算到灾难地点的最快路线[6]。但在本地服务器中，规格不足以运行动态规划算法。因此，本地服务器的延迟远高于云服务器。此处，延迟时间是从救援路径规划的计算时间开始测量的。

## 7.5 物联网

物联网（IoT）是一项新兴技术，它允许通过互联网在传感器、执行器、个人电子设备等现实世界物理元素之间进行交互，以促进电子健康、智能交通等领域的各种应用。物联网是不同愿景的融合——面向事物、面向互联网和面向语义[11]。射频识别（RFID）和感知组件与日常生活中使用的一切事物相关联，信息被上传到计算机中，由计算机对一切进行监控。RFID是连接现实世界与数字世界的事物。物联网的基本思想是普遍利用事物或对象——例如RFID标签、传感器、执行器、手机等——通过唯一寻址方案，这些事物能够相互交互并与邻居协作以实现共同目标。无线传感器网络、RFID系统和RFID传感器网络被用于机会性地收集数据[11]。这项新兴技术面临许多挑战，其中技术和社会网络必须统一，以实现收集信息的唯一寻址、存储和交换。对感知环境和云而言，一个显著的接触点是物联网，其中底层物理项目可以根据类事物语义进一步抽象[12]。借助新兴技术物联网，引入了一种新框架来融合效用驱动的云计算[13]。物联网提供了多项优势。它们如下：

- 1. 它帮助人们控制家用设备以节省能源，进而节省开支。
- 2. 它还可用于监测需要立即关注的人员的健康状况。
- 3. 人们可以通过手机在家中控制安防系统，以保障人身安全。
- 4. 物联网还可用于资产跟踪和库存控制、运输和定位、安全、个人跟踪以及节能。
- 5. 它有助于跟踪设备提供的基于消费者的信息。

## 7.6 城市感知

普遍环境监测涉及广泛的技术，以及社会政治挑战，尤其适用于城市这一敏感环境。城市感知是现有传感器网络的扩展形式。城市区域包含建筑物、车辆、市民等许多不同元素。以人为中心的城市感知涉及收集与人相关的数据，例如其直接环境、特征以及与环境交互的方式[14]。在此过程中，人们不仅作为收集数据的消费者参与，还作为自然现象或生态过程的数据收集者参与。在城市感知环境中，数据生产者和消费者的集合相互重叠。人们同时扮演这两种角色，形成一个感知并分发收集数据的循环。城市感知场景中元素之间的交互，以及通过这些交互实现的应用，将在下一节中讨论。这些交互所产生的问题和由此启用的应用也将被讨论。传统的无线传感器网络专注于特定应用的部署。传感器是移动驱动的，传感器数据会定期更新到云端。城市感知使用移动电话网络数据，例如城市不同区域的活动类型、居住和工作区域、人口分布以及通勤模式。由于移动电话技术越来越被人群采用，每一种可能的微观和宏观行为都可自由获取。电子通信领域也关注个人数据隐私仅得到部分解决的问题。

### 7.6.1 机会性感知

在普适计算或无处不在计算中，WSN是重要元素之一。传感器网络由多模态传感器组成，提供机会性感知（OS），用于产生更鲁棒的事件识别[15]。OS实现自动目标识别（ATR）并支持大规模应用。其本质是自适应的；OS没有预定义的情境。在过去十年中，无线传感器网络研究的重点已从部署用于感知环境的专用设备静态网络，演变为利用机器人或其他受控移动性以适应感知条件的网络，以及依赖人员移动性的以人为中心的方法。灾害（任何类型的灾害）是不可预测的，可能随时随地发生，因此救援团队必须持续监测大面积区域，以识别潜在危险并采取行动。单一类型的传感器无法高效地寻找受害者或整合情况的不同相关信息。需要基于异构传感器网络[16]的多模态信息集成来收集不同类型的信息。这种网络并非针对特定工作而专门设计或规划。OS或网络通常与以人为中心的普适系统相关联，例如在众包和参与式感知应用中，专注于人类活动识别[17]。

OS的步骤如图7.8所示。在OS中，保管人可能不知道活跃的应用程序。相反，当保管人的设备（例如手机）状态与应用程序要求匹配时，该设备会被利用[18]。OS偏好一种信息和信号处理标准，其中感知系统网络可以根据操作场景自动发现和选择传感器平台。在OS中，数据收集是自动进行的，无需用户参与[5]。这种方法帮助用户摆脱……的负担

![](img/d3b5170e189cada47beca3ef7379bd74_200_0.png)

图7.8 机会性感知步骤。





支持系统并扩大应用范围和感知领域。用户无需过分关注数据感知，但系统设计者应仔细构建仅在满足预定义条件时才激活的系统。在机会式方法中，数据质量较低且因传感器暴露时间可能不足而遭受高数据丢失率。在机会式方法中，从时间和空间角度来看，缺失感知数据是不可避免的。WSN 节点是同质且固定的，而用户在移动电话感知的每个周期内通过动态移动来监测不同的目标区域。

### 7.6.2 参与式感知

参与式感知（PS）是对静态 WSN 的改进。在参与式感知中，部署成本非常低，因为它增强了现有的感知和通信基础设施。由于手机的移动性，它可以覆盖不同区域 [19]，并且由于传感器已嵌入手机，因此具有规模经济。由于应用商店的可用性，在手机上开发和部署应用程序变得容易。在 PS 中，人们直接参与感知循环，应用程序极大地改善了我们的日常生活。移动传感器的感知任务是手动触发的。在 PS 中，保管人有机会在不考虑个人利益的情况下服务应用程序请求。人们干预感知系统以做出数据共享决策，并且应允许隐私机制影响数据保真度。PS 基于预先规划的系统。对特定应用程序感兴趣的人可以将其安装到自己的手机中，感知操作由其根据条件触发。在 PS 中，为了满足应用程序提出的请求，人们与感知系统持续协调，并对感知目标、位置和数据做出关键决策 [3]。系统被简化，因为复杂操作由人的智能解决，并通过积极参与数据收集的用户来保证高数据质量。在 PS 中，负担在用户身上，需要一种支持机制来鼓励用户活动。

对于大规模感知，使用 PS 很难实现这些功能。PS 也是城市感知的一部分，用于组织可在都市区实施的不太复杂的可信临时应用程序。这些应用程序具有特定性质，例如基于 GIS 的噪声检测应用程序、交通系统等。PS 的步骤如图 7.9 所示。公共交通运营商创建时刻表，其中包含不反映实际交通状况的其他统计信息 [20]。移动参与式感知通过实时更新增强基本应用程序，使人群能够收集所需数据。

![](img/d3b5170e189cada47beca3ef7379bd74_202_0.png)

图 7.9 参与式感知步骤。

## 7.7 应用

适当且实时的患者健康监测当今是一个非常具有挑战性且重要的问题。在传统医疗系统中，护士监测患者健康状况，记录数据，并将数据转发给医生和其他医务人员。所有过程都是手动的。因此，延迟或滞后是这种方法的主要缺点。如果患者健康状况迅速恶化，可能会发生紧急情况，这可能需要不延迟的实时健康监测。为了实现这一点，可以在传统医疗系统中引入 SMCC。由于 SMCC 是 WSN 与 CC 及移动技术的结合，我们可以将传感器附着在患者身体上或与各种医疗设备（如 X 光、心电图或 MRI）一起使用。传感器节点将收集数据并通过移动设备立即将其发送到云端。然后，医生和其他医务人员可以通过终端从互联网立即访问这些数据，没有任何延迟。新方法相对于现有方法的优势在于系统架构和安全性问题。示例包括 Microsoft Health Vault 和 IBM Smart Health。它们为全球范围内大规模健康监测提供云解决方案。传统的医疗场景如下：

- 1. 护士或其他医务人员收集患者数据并将信息写在纸上。
- 2. 笔记提交到终端进行数据录入。
- 3. 收集的数据存储在数据库服务器中，在那里它们被组织、索引，并能够通过接口访问。
- 4. 医生和医务人员能够通过任何应用程序的接口访问此信息。

主要缺点是数据收集（1）和信息访问（4）之间的延迟。在这里无法进行患者的实时监测。此外，该方案不准确，因为存在输入错误的可能性。

### 7.7.1 健康服务模型的完整架构

在图 7.10 中，描述了一个健康服务模型。该模型的主要组件如下：

- 1. 传感器模块：物理健康传感器用于测量血压、心电图、体温和其他参数。这些数据从传感器提取、转换并加载到附加的医疗设备中。软件加载到设备中以在本地收集和处理数据。然后，数据通过无线网络传输到“云服务” [21]。

![](img/d3b5170e189cada47beca3ef7379bd74_203_0.png)

图 7.10 使用传感器移动云的医疗系统详细架构。

- 2. 交换服务应用程序：该模块组织与疾病相关的患者总体数据。它在本地医疗设备和远程云服务之间充当经纪人 [22]。该模块有两个主要功能：
  - a. 它被用作访问点。
  - b. 它允许医疗设备在本地预处理和存储感知数据（例如，在传输到云之前，数据被聚合、过滤和分析）。

- 3. 内容服务应用程序：这些是用于向医生和其他医务人员提供信息的常用接口。

- 4. 公用事业计算提供商：该模块负责提供存储数据、处理和内容分发服务的物理基础设施。

## 场景优势：

- 该模型便于持续实时数据收集。
- 消除了人工干预，不存在错误数据收集和向数据库传输数据的可能性。
- 无线传感器易于部署，因为传感器网络没有固定架构。附着在医疗设备上的传感器消除了医疗系统中手动数据收集和数据录入的必要性。
- 云中可用的计算机资源负责组织、索引、使数据可访问，并将数据分发给医生和医务人员。

## 7.8 传感器移动云计算的挑战

- 1. 无线通信：尽管在无线通信中，信号与个人数字助理交互，但信号路径会被阻塞，并引入噪声和回声，导致无线通信比有线通信面临更多障碍。因此，无线通信的特点是带宽较低、错误率较高以及更频繁的意外断开连接。因此，对于重传，通信延迟会增加 [1]。

- 2. 软件开发：在移动电话平台上为不同应用程序设计网络系统软件是一个具有挑战性的过程 [22]，如果不了解底层硬件知识则更是如此。

- 3. 移动设备资源匮乏：与静态元素相比，移动设备资源匮乏 [2]。由于固定功耗和重量限制，磁盘容量、处理器速度和内存大小等计算资源受到限制。

- 4. 有限的能源资源：每个移动设备的电池寿命根据硬件规格固定。在为移动设备开发硬件和软件时，应考虑功耗。

- 5. 云计算的成本和计费问题：云消费者必须意识到集成、计算和通信之间的权衡 [3]。将不同应用程序迁移到云端可能会显著增加数据通信成本。由于用于计算的资源可能很高，每单位计算成本急剧增加。对于同时用户访问，需要一个用于密集定制、性能和安全性增强的弹性资源池，处理复杂性会增加对客户的收费。

- 6. 安全问题：毫无疑问，将数据放置、在远程机器的硬盘上运行软件以及使用其 CPU 对许多人来说似乎令人生畏。数据丢失、网络钓鱼、僵尸网络 [3]（在一组机器上远程运行）等著名安全问题对组织的数据和软件构成严重威胁。

- 7. 数据可用性：互联网连接失败是云计算环境中运行应用程序的主要风险 [23]，尤其是在灾难等非自然情况下。由于应用程序由移动电话访问，它们依赖互联网接入进行通信。此外，如果在云服务提供商提供的特定服务中发现漏洞，应用程序可能必须停止对云服务提供商的所有访问，直到漏洞得到解决并得到保护。

- 8. 低带宽：移动计算的主要关注点是低带宽；无线网络的带宽远低于有线网络 [20]。

- 9. 带宽变化大：移动设备存在网络带宽变化较大的问题。应用程序可以假设带宽较高并在插电时运行，或者可以假设带宽较低或根据可用资源进行调整。





- 10. 各种网络：与固定设备相比，移动设备的问题是前者在移出当前使用网络范围时会更换网络。此外，一些移动设备同时使用多个网络。
- 11. 用户界面较小：在其小屏幕上很难同时打开多个窗口。
- 12. 低电量。电池是移动设备重量的主要原因。通过减小电池尺寸，需要更频繁充电的需求会增加。

## 7.9 结论

在本调查中，阐述了传感器移动云的架构。该架构使传感器数据能够以易于随时随地访问且成本效益高的方式进行处理、分类和存储。将传感器与MCC集成，为众多应用提供了一个开放、可扩展、可伸缩、互操作、可重配置且易于使用的传感器网络。SMCC通过为分析人员提供远程健康数据以处理紧急情况，在患者健康监测中发挥着重要作用。在SMCC中，如果移动设备远离BTS（例如在城市地区），连接将无法正常使用。从移动设备向BTS传输传感器数据会消耗大量能量。因此，电源管理也是SMCC中的一个重大问题。通常，宏小区用于移动设备与云之间的数据传输。移动电话与宏小区之间的大距离会导致路径损耗。飞微小区可用于减少从移动设备到BTS的路径损耗。使用SMCC，可以追踪城市中每个人的情况，并逐渐使城市成为智慧城市。

## 问题

- 1. SMCC的组成部分是什么？
- 2. 什么是参与式感知？
- 3. 什么是机会主义感知？
- 4. 参与式感知与城市感知之间的基本区别是什么？
- 5. 什么是城市感知？
- 6. 什么是传感器云？
- 7. 什么是物联网？物联网的组成部分是什么？
- 8. SMCC的应用领域有哪些？
- 9. SMCC中的开放研究问题有哪些？
- 10. 绘制救援服务模型的系统架构。
- 11. 什么是SMCC的服务生命周期模型？

## 参考文献

- 1. J. Yick, B. Mukherjee, and D. Ghosal, 无线传感器网络调查, Computer Networks, 52(12): 2299–2330, 2008.
- 2. W. S. Ansari, A. M. Almari, M. M. Hassan, and M. Shoaib, 传感器云调查：架构、应用和方法, International Journal of Distributed Sensor Networks, 2013, Article ID 197923, 1–18.
- 3. M. Yuriyama and T. Kushida, 传感器云基础设施——云计算上的虚拟化传感器的物理传感器管理, 在第13届基于网络的信息系统国际会议上, 高山, 日本, 第1–8页, 2010.
- 4. B. P. Rimal, E. Choi, and I. Lump, 云计算系统的分类学与调查, 在第五届国际联合会议上, 首尔, 韩国, 第44–51页, 2009.
- 5. Y. J. Chen, C. Y. Lin, and L. C. Wang, 移动云计算中传感器辅助救援服务架构, 在无线通信与网络会议上, 上海, 中国, 第4457–4462页, 2013.
- 6. S. K. Dash, S. Mohapatra, and P. K. Patnaik, 使用云计算的无线传感器网络应用调查, International Journal of Computer Science and Engineering Technologies, 1(4), 50–55, 2010.
- 7. K. Lee, 使用Amazon Web Services将传感器网络扩展到云中, 在IEEE面向企业应用的网络嵌入式系统国际会议上, 苏州, 中国, 2010.
- 8. R. A. Dhote and S. B. Belsare, 云计算在移动领域中的作用, International Journal of Computer Science and Applications, 6(2), 262–266, 2013.
- 9. C. Perera, P. P. Jayaraman, A. Zaslavsky, P. Christen, and D. Georgakopoulos, MOSDEN：面向资源受限移动设备的物联网中间件, 在第47届夏威夷系统科学国际会议(HICSS)论文集中, 科纳, 夏威夷, 2014年1月.
- 10. H. T. Dinh, C. Lee, D. Niyato, and P. Wang, 移动云计算调查：架构、应用和方法, Wireless Communications and Mobile Computing, 13(18), 1587–1611, 2011.
- 11. L. Atzori, A. Iera, and G. Morabito, 物联网：一项调查, Computer Networks, 54(15), 2787–2805, 2010.
- 12. N. Mitton, S. Papavassiliou, A. Puliafito, and K. S. Trivedi, 在智慧城市环境中结合云和传感器, EURASIP Journal on Wireless Communications and Networking, 2012(1), 1–10, 2012.
- 13. J. Soldatos, M. Serrano, and M. Hauswirth, 公用事业计算与物联网的融合, 在第六届创新移动与普适计算中的互联网服务国际会议上, 巴勒莫, 意大利, IEEE, 第874–879页, 2012.
- 14. A. T. Campbell, S. B. Eisenman, N. D. Lane, E. Miluzzo, and R. A. Peterson, 以人为中心的城市感知, 在第二届年度无线互联网国际研讨会论文集中, 吉隆坡, 马来西亚, ACM, 第18页, 2006.
- 15. Q. Liang, X. Cheng, and D. Chen, 无线传感器网络中的机会感知：理论与应用, 在全球电信会议上, IEEE Transactions on Computers, 63(8), 2002–2010, 2013.
- 16. H. Schollen and P. Bakker, 无线传感器网络中的机会感知, 多伦多, 加拿大, 224–229, 2011.
- 17. R. Tavenard, O. Ambeke, E. J. Pauwels, and M. Waajen, 传感器网络中的机会感知与学习, 在基于内容的多媒体索引国际研讨会上, 波尔多, 法国, IEEE, 第46–52页, 2007.
- 18. N. D. Lane, S. B. Eisenman, M. Musolesi, E. Miluzzo, and A. T. Campbell, 城市感知系统：机会式还是参与式？, 在第九届移动计算系统与应用研讨会论文集中, 纽约, ACM, 第11–16页, 2008.
- 19. S. S. Kanhere, 参与式感知：从城市空间中的移动智能手机进行众包数据, 在第12届IEEE移动数据管理国际会议上, 吕勒奥, 瑞典, IEEE, 第2卷, 第3–6页, 2011.
- 20. R. Zabo, K. Farkas, and B. Wiandt, 面向移动参与式感知的实时交通馈送服务架构测量, 在Wired Days会议上, IFIP, 瓦伦西亚, 西班牙, IEEE, 第1–4页, 2013.
- 21. C. O. Rolim, F. L. Koch, C. B. Westphall, J. Werner, A. Fracalossi, and G. S. Salvador, 医疗机构中患者数据收集的云计算解决方案, 在第二届电子健康、远程医疗和社会医学国际会议上, 荷属圣马丁, 荷兰, 第95–99页, 2010.
- 22. M. M. Hassan, B. Song, and E. Huh, 传感器云集成机遇与挑战框架, 在第三届普适信息管理与通信国际会议论文集中, 岘港, 越南, 第618–626页, 2009.
- 23. W. Kurschl and W. Beer, 结合云计算和无线传感器网络, 在第11届信息集成与基于Web的应用和服务国际会议论文集中, 纽约, ACM, 第512–518页, 2009.

![](img/d3b5170e189cada47beca3ef7379bd74_209_0.png)

## 摘要

移动、社交网络和云的融合已成为网络数字产业的平台。数字产业正通过大数据分析形成新的商业设计。这四种力量的结合探索了一些定义该平台的有趣且独特的模式。随着云计算概念的提出，移动计算固有的约束（如资源稀缺、电池寿命、频繁断开连接等）已得到解决，集成移动云计算在全球呈指数级增长。云计算还解决了处理大量数据的社交网站所面临的问题。随着社交网络和云计算的普及性不断增强，用户正在探索与这些不断发展的范式交互和利用的新方法。社交网络允许用户共享信息并建立连接，以生成动态虚拟组织。





笔记本电脑、智能手机等移动技术的大量使用也正在吸引人们将注意力转向云端，以获取处理能力、存储空间和节能，进而催生了被称为“移动社交云”的新概念。

关键词：移动云计算，社交云，tweet 数据，社交网络，资源共享，社交云交换结构。

## 8.1 Introduction

社交网络站点的广泛增长极大地改变了我们相互交往和联络的方式。它使我们能够通过一个有效的平台进行交互，建立有效的社区，并记录、表示和分析人际关系。当今，互联网服务的消费和获取迅速增加，安全、信任、可靠性以及有时匿名性等问题已成为云计算范式的主要问题。Web 在用户生成内容、众包和大量在线社交网络方面的进步，产生了大量描述人们与周围环境（无论是在线还是离线的现实世界中）之间动态交互的信息。就此而言，来自连接世界的信息量（无论属于虚拟还是物理来源），如果两者结合，可以详细描述现实的各个方面。数字世界与物理世界集成所产生的这种动态，将涉及人类社会环境维度以及网络组织的不同层面产生影响。就此而言，针对处理此类信息集成，已出现许多新的研究挑战。

社交网络是一种在线服务，通过该服务，同一社交网络应用程序的许多成员可以相互通信 [1-10]。Facebook、Twitter、Orkut 等是不同类型的社交网络站点。有时，人们可能无法在计算机或笔记本电脑上访问社交网络站点；这日益增加了移动电话的使用。超过 60% 的用户通过移动电话访问社交网络。对大量社交数据的感知、分析和存储已成为一个非常重要的问题。除了物理传感器，如今社交传感器是一个新兴术语 [1]。社交传感器是有效的人机组合，作为社交互动和事件的结果，会发送大量数据。笔记本电脑、智能手机、平板电脑、iPad 等日益普及。所有这些设备都配备了各种传感器元素，例如测速摄像头、物联网冰箱、换能器以及 GPS 和近接探测器。生成的数据以照片、视频和短文本消息等不同格式出现。为了收集大量数据，我们可以使用 Facebook、Twitter 和 YouTube 等社交网络站点。

社交网络站点用于表示现实类型的关系，允许用户在朋友和家人等预定用户之间共享或分发信息。一个人可以使用智能手机制作视频并上传到 YouTube，在 Twitter 上发推文，或拍照片发布到 Facebook。通过分析所有这些数据，可以进行各种活动，例如事件检测、营销、灾害检测与报告、移动社交电视和视频流。社交传感器也会产生大量数据。但海量数据的问题是如何分析、聚类、存储和计算数据。云可以是解决此问题的最佳方案。可以使用 Amazon EC2 和 Google App Engine 等无缝集成的云平台来完成所有这些工作。我们称之为“社交云”，它是社交网络与云的结合。笔记本电脑和智能手机等移动技术的大量使用也正在吸引人们将注意力转向云端，以获取处理能力、存储空间和节能，进而催生了被称为“移动社交云”的新概念。移动社交云简化了对不同设备的访问，并管理跨不同计算网络和存储传输的海量数据。

社交云提供了一个环境，在该环境中，可以基于绝对信任启动共享和供应场景。这种信任来自社交网络内部的相互关系 [11–20]。社交云是使用社交网络实现用户之间高效相互交互的渠道。社交网络站点作为多个用户的有效资源，具有非常难以预测的不同交互和访问模式。它们的网站基本上是多层 Web 应用程序，其中每个组件在不同的虚拟机中运行。此外，每个插件开发人员都有独立选择合适云服务提供商的权力。因此，不同社交网络站点的多个 Web 应用程序正在由不同的基于云的数据中心托管。社交云存储可用于在社交网络站点环境中开发云框架。

本章对移动社交云进行了全面综述，讨论了移动社交云的应用和问题以及其未来前景。

## 8.2 Mobile Social Cloud Architecture

人们对在移动计算和云计算环境中采用社交网络以满足其集成需求表现出了浓厚兴趣。移动社交云是一个新兴概念，通过云提供对社交网络站点的访问，从而能够按需弹性利用存储社交数据所需的资源。当今，人们使用移动电话访问社交网络站点，甚至处理大量数据。但传统计算系统不足以分析和存储高容量数据（即“大数据”），只有云才能解决这一问题。移动社交云的架构（如图 8.1 所示）由四个模块组成：

- 1. 用户：指通过移动设备访问社交网络站点的社交网络用户。

- 2. 移动设备：移动设备是具有高配置和移动性的笔记本电脑、智能手机、iPad、iPhone 等。

- 3. 社交网络：社交网络实际上是一般网络的一种实现，其中每个节点表示一个用户，边表示它们之间的连接。存在大量社交网络站点，例如 Facebook、Twitter、MySpace 等。

- 4. 云：云是大量资源的虚拟化与分布式计算范式的结合，并融合了软件即服务、
![](img/d3b5170e189cada47beca3ef7379bd74_212_0.png)
平台即服务和基础设施即服务。它可以是不同类型。该架构的云模块包含三个子模块：

- a. 存储：社交数据存储在云中。由于社交网络产生海量数据，如果没有云，存储这些数据是不可行的。这些数据将用于大数据分析。
- b. 计算：数据分析的计算在云中执行。这些数据来自社交网络。
- c. 应用：各种社交应用程序（如 Facebook 和 Twitter 应用）在云上运行。

资源交易是功能模块，用于平衡特定社交网络或社区成员与云提供商之间的资源共享、分配和交易。该模块包含三个功能部分：

- 1. 社交市场：社交市场是一个虚拟场所，来自不同社交网络群组或社区的用户在此参与资源交易。他们共享和利用资源以换取某种利益，例如 Olx、Quicker、Guntree 等。
- 2. 社交资本：社交资本源于交易者和消费者之间的社会关系和互动，例如 Amazon。
- 3. 市场隐喻：这些是交易的现实生活经济模型，例如发布价、拍卖、奖杯、现货价等（例如 Flipkart）。

Facebook 应用程序 [2] 可用作描述社交云的示例。其服务通过用户身份或用户之间的交互映射到特定用户。银行组件始终处理用户之间的积分转移，并存储与用户当前预订相关的信息。





![](img/d3b5170e189cada47beca3ef7379bd74_213_0.png)

FIGURE 8.2 Facebook 应用程序环境。

Facebook 通过类 REST 接口处理应用程序编程接口 (API)。可以使用 I-FRAME、FBJS 和 FQL 语言构建各种 Facebook 应用程序来收集数据。FBJS 是 Facebook 版本的 JavaScript，FQL 是 Facebook 版本的 SQL，I-FRAME 是 Facebook 版本的 HTML。以前，使用 FBML 而不是 I-FRAME。但现在 Facebook 已经引入 I-FRAME 来构建 Facebook 应用程序。为了使所有应用程序与 Facebook 的外观和感觉相集成，使用了新的 Facebook 版本。这些应用程序不是托管在 Facebook 上，而是独立地在云中托管。创建用户访问的 Facebook URL。这个用户访问的 URL 映射到远程托管的回调 URL。通过 Facebook URL，用户请求页面。Facebook 服务器将用户请求的 URL 发送到回调定义的 URL。应用程序页面根据用户请求创建，最后返回到 Facebook。此时，Facebook 页面被解析，其重要内容根据 FBML 中的指令添加。最终页面相应地返回给用户，如图 8.2 所示。

这是社交云的一个案例研究。我们可以使用不同的社交网络或社交社区来代替 Facebook，构建应用程序以获取大量数据并执行所有分析并存储在云中。可以根据生成的结果做出有用的决策。

## 8.3 移动社交云中的资源共享

云本身包含大量资源。社交云的主要目标之一是通过社交网络站点作为平台，在人们之间共享资源。社交云资源代表一种物理或虚拟实体或有限可用性的能力。资源 [3] 可以是信息、存储、计算能力、软件许可、个人能力或技能等。在社交云中，一个用户可以共享存储以换取访问特定工作流；例如，用户可以将数码相机的照片备份到社交网络中另一名成员的硬盘上。要参与社交云，每个用户必须分配一定数量的资源供他人使用。这种共享由面向社交的市场控制，该市场将常见的分配协议适应于社交环境。

### 8.3.1 资源贡献的动机

在社交云 [3] 中，社交网络用户通过加入云、共享资源和利用他人资源来投资于社区。社交云中存在的一些社会激励因素激励用户以不同方式参与并向社区贡献资源。因此，用户对以有形或无形利益为回报共享资源变得更加感兴趣。资源贡献的动机 [3] 已在大量在线领域进行了研究，例如，在社交网络上共享信息和照片，在在线社区中共享元数据和标签，以及通过在线内容项目或开源软件项目构建协作知识。动机通常分为内在动机或外在动机。外在动机是指通过外部奖励激励用户，以便当他们对社区兴趣不大时，当预期收益超过贡献成本时，他们会向该社区做出贡献。内在动机代表从任务本身而非奖励或利益中获得的内部满足感。这种满足感可能来自完成任务，也可能来自仅仅从事该任务的乐趣和回报。

### 8.3.2 社会资本

社会资本 [3] 代表对带有预期回报的社会关系的投资。从个人角度来看，社会资本类似于人力资本，因为社交网络用户可能因特定行为（例如销售商品或找到新工作）而获得个人回报。从群体角度来看，社会资本代表社会社区的内在价值，即这个社会社区整体通过其成员的行动产生回报。社交云中的资源共享是为了投资并从个人行动中产生价值。社交云中的共享模式可以被视为产生社会资本和物质资本，因为它反映了现实世界。资源所有者投资其资源并产生一些个人回报。因此，投资资源对投资者和社区都有益。

### 8.3.3 虚拟化资源

云计算依赖于虚拟化资源。社交云提供用户可能希望使用的任何资源，从低级计算或存储到高级混搭，例如照片存储。有两种要求：(1) 接口应提供有状态实例，(2) 用于发现需要广告以将其纳入市场的服务。

### 8.3.4 银行

社交云引入了基于信用的系统，以奖励贡献资源的用户并收取使用资源的费用。每个用户都在云中注册以存储信用并参与银行业务。

### 8.3.5 注册

在注册过程中，用户指定他们想要提供的云服务。然后，通过用户实例，可以使用用户 ID 透明地访问银行服务。注册后，用户将获得 MDS (monitoring

![](img/d3b5170e189cada47beca3ef7379bd74_215_0.png)

FIGURE 8.3 社交云中的注册。

and distributed system) 端点引用和云 ID。市场服务使用 MDS XPath 根据 ID 和实际容量查找优质服务。注册过程如图 8.3 所示。

### 8.3.6 社交市场

社交市场 [3] 是社交云的核心。它调节与市场独立实例相关的群体之间的资源共享。它根据预定义的经济或非经济协议在对等体之间分配资源。社交市场如图 8.4 所示，其中几种协议 [3] 为特定用户请求提供适当的资源分配。协议的选择取决于社交云及其成员的要求。协议如下讨论：

- 1. 志愿者：这是一种理想主义的共享模型，用户在不谋求个人利益的情况下贡献资源，但其行为不承担责任。

![](img/d3b5170e189cada47beca3ef7379bd74_215_1.png)

FIGURE 8.4 社交市场。

- 2. 奖杯：这是一种非货币模型，用户获得无形信用作为奖励。

- 3. 互惠：在此共享模型中，对云贡献最大的用户在请求资源时将按比例获得优待。

- 4. 声誉：该模型完全基于个人的声誉。声誉通过社区中的互动建立。声誉越高，获得的资源越多。

- 5. 发布价格市场：该模型中，提供商发布与特定服务级别相关的广告报价，资源以预定义价格提供。这将帮助用户创建带有指定参数的服务级别协议 (SLA)。这种服务市场需要社交云不同组件之间进行大量协调，例如发现云服务（首先需要检查用户是否已在银行注册并拥有足够信用）。之后，用户选择特定的云服务，社交云应用程序创建 SLA，最终将其发送到云。假设双方都已接受协议，该协议发送到银行以在用户之间转移信用。商业云提供商经常使用此模型。如图 8.5 所示。

- 6. 拍卖/投标：这是一种动态多参与机制，旨在为特定资源建立市场价格。在线销售网站经常使用此模型。在基于拍卖的营销中，交易主要通过服务或用户之间的竞争性投标过程建立。在这里，发现的朋友列表将进一步传递给专业拍卖师以创建或运行拍卖。在图 8.6 中，使用反向拍卖协议，云服务竞标（竞争）以托管用户任务。发现的朋友列表由拍卖师用于定位拥有优质云服务的整个群体。每个服务提供商都需要一个代理人，代表其履行资源请求。之后

![](img/d3b5170e189cada47beca3ef7379bd74_216_0.png)

FIGURE 8.5 社交云中的发布价格。





![](img/d3b5170e189cada47beca3ef7379bd74_217_0.png)

图 8.6 社交云中的拍卖市场。

拍卖人确定拍卖的赢家，并最终在中标投标人和拍卖发起人之间创建 SLA。然后，协议被发送进行实例化，最后发送到银行以转移积分。

- 7. 现货价格：这是一种动态定价协议，商品在特定时间和地点以给定价格提供。

## 8.4 使用云进行社交数据仓储与分析

由于数据量大，社交网络数据的仓储与分析始终是一个大问题。这些数据混乱且嘈杂。因此，分析它们非常耗时。云是解决此问题的最佳方案。社交网络有三种元素 [4]：行为者、连接和关系。行为者是人、事件、对象、组织等，由节点表示。节点通过显示行为者之间关系的线连接。连接用于构建行为者之间的关系。根据关系的强度，连接分为强连接和弱连接两类。因此，通过社交网络分析，我们可以分析社交网络中的连接、关系和行为者。

### 8.4.1 社交网络数据分析与仓储架构

使用云进行社交网络分析的架构 [4] 分为三大部分：

- 1. 前端数据采集组件
- 2. 中间系统分析组件
- 3. 分析结果生成组件

分析和仓储社交数据的过程如图 8.7 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_218_0.png)

前端数据采集组件从 Facebook 和 Twitter 等各种社交网络网站收集社交数据。该组件附带设计良好的爬虫程序以收集数据。然后，它使用高度可靠的 Hadoop 分布式文件系统 [4] 将这些数据存储在分布式环境中。Hadoop 分布式文件系统将传入的文件分成块，并将其存储在集群环境中的各台机器上。这防止了分布式环境中的硬件故障。在收集和存储数据后，系统根据用户要求执行不同级别的数据处理。批量同步并行（BSP）[4] 模型用于根据基于主/从结构的各种算法处理社交数据：主节点向工作节点分配工作；工作节点根据主节点的分配执行工作；最后，主节点获取处理结果。该组件从分析数据中生成最终结果。现在，用户可以根据所需的分析获取结果。他们可以通过 Web 接口或 API 进行交互。该组件应为用户提供与平台无关的 Web 接口或 API，这被视为其主要特征。因此，用户可以从各种操作系统和平台发送查询并获取分析结果。社交网络分析使用两种方法：MapReduce 和 Hama BSP [4]。

MapReduce 可用于需要处理并生成大量数据的计算机程序。它在局部性、容错性和并行处理方面具有优势。它用于生成 Google 的索引。但是，在处理图形算法时，此技术不可行。在社交网络分析中，图的计算和处理至关重要，因此 MapReduce [4] 方法效率不高。Hama BSP 模型 [4] 用于减少 MapReduce 模型的缺点。Pregel 技术基于 Google 开发的 BSP 概念，用于实现图形处理。由于 BSP 不是开源算法，Apache 目前正在运行一个名为 Hama 的基于 BSP 的项目。

### 8.4.2 推文数据分析案例研究

在一项关于推特数据分析的案例研究 [1] 中，我们根据特定地区天气的变化分析了推特上人们的情绪。这有点像社交数据和传感器数据的融合。从推特收集的数据是社交数据，天气数据是传感器数据。创建了一个情绪空间，其中社交数据和传感器数据都被映射。在情绪空间中，情绪词根据三个维度 [1]——效价、唤醒度和支配度——表示为一个分数，每个维度的值范围从 1 到 9，如图 8.8 所示。

效价定义为其两个极点——负面/糟糕和正面/好——而唤醒度维度跨越两个极点：困倦/平静表示非常低的唤醒度，兴奋/激动表示非常高的唤醒度。支配度被提出用于区分恐惧和愤怒等微妙情绪。由于效价和唤醒度是创建情绪空间的主要维度，因此使用效价和唤醒度矩阵（V x A）考虑一个 2D 平面来生成情绪空间。该平面分为 12 个区域，分别映射到每种情绪。例如，效价和唤醒度的高值表示某人很高兴。

#### 8.4.2.1 推文映射

每条推文包含一些单词。每个单词都有一些效价和唤醒度得分 [1]。我们计算了推文的总体得分以及哪个数据点将位于情绪空间中。让我们考虑一个由情绪空间中的 12 种情绪组成的情绪空间集 M_t。让 T_t 成为推文集 T 中的每条推文，即 t_i ∈ T。推文使用条件概率 P(M_t|T_t) 表达的情绪，其中 M_t ∈ M。考虑一组推文单词 {word}。

![](img/d3b5170e189cada47beca3ef7379bd74_219_0.png)

图 8.8 情绪空间的图形表示。

假设每个单词独立地对 Twitter 消息的整体情绪做出贡献。不表达情绪的单词对最终情绪不会做出贡献。推文使用条件概率表达的情绪由以下公式给出

```
P(M_k|T_i) = \frac{P(M_k) \cdot P(T_i|M_k)}{P(T_i)}
= C_i \prod_{j=1}^{n} P(wrd_i|M_k) (8.1)
```

其中 $P(wrd_i|M_k)$ 表示特定单词对形成情绪 $M_k$ 的贡献量。它将从“英文单词情感规范（anew）：说明书与情感评分”中得出。除了术语权重外，常数 $C_i$ 也基于训练集确定。根据术语 $P(M_i|T)$ 最大的情绪 $M_k$，推文 $T_i$ 被分类为表达该情绪。例如，考虑以下推文 $T_6$：“天气是季节性的，有些暖和，有些雨或太阳，绿意或美丽。” 该推文由 12 个单词组成，其中 4 个单词列在“英文单词情感规范（anew）：说明书与情感评分”单词集中。对于这四个单词，通过查询“anew”列表生成了效价得分（rain = 5.08；sun = 7.55；green = 6.18；beautiful = 7.60）和唤醒度得分（rain = 3.65；sun = 5.04；green = 4.28；beautiful = 6.17）。最后，应用上述程序，得到了推文的总体效价和唤醒度得分（6.60，4.78），它们在情绪空间中形成一个数据点并获得“放松”情绪标签。

#### 8.4.2.2 情绪概率

本节描述了框架的融合如何根据日期、位置和天气计算一组情绪概率 [1]。每条推文 $T_i$ 都携带关于位置 $L$、时间戳 $t$ 和天气标签 $W_i$ 的信息，它还携带情绪信息 $M_i$。对于每条推文 $T_i \in T$，维护一个表示为 $R: (T_i, L, t, W_i, M_i)$ 的记录。本质上，每条推文都被映射为二维情绪空间中的一个点。完整的推特数据集被映射到二维情绪空间中，作为点的分布。为了方便查询，分布点在社交度量空间中进行汇总。

一旦获得所有推文记录 R，情绪-天气信息可以使用 $P_{ik}$ 概率进行汇总，其中 $P_{ik}$ 表示在天气为 $W_j$ 且日期为 $D_k$（星期一,...,..., 星期日）时目睹情绪 $M_i$ 的概率，即条件概率为 $P(M_i|W_j, D_k)$。可以考虑不同的模型来计算 $P_{ik}$，从忽略时间和星期等时间维度的简单模型（汇总所有事件）开始。根据简单模型，所有推文记录都按特定位置 $L$ 分组。观察与这些推文中的每一条相关的不同天气标签 $W_j$、情绪标签 $M_k$ 和日期标签 $D_k$，并按以下方式计算 $P_{ik}$：

```
P_{ik} = \frac{(\#tweets \text{ with } M_i, W_j, D_k)}{\sum_{a=1}^{12} (\#tweets \text{ with } M_i, W_j, D_k)} (8.2)
```

它被确定为表达特定天气标签 $W_j$ 和日期 $D_k$ 的特定情绪 $M_i$ 的推文比例。





## 8.5 社交计算云：共享与分配资源

如今，通过社交网络共享我们自己的资源、服务和数据变得非常容易，因为我们都相信“应用程序”正在变得更加复杂。为了证明这一观点，提出了一种社交计算云，其中我们通过“朋友”关系来提供云基础设施。有时，一群人需要访问通过连接的对等体提供的资源。社交计算云是社交网络内共享基础设施资源的平台 [19]。通过这种方法，下载和安装中间件、利用 Facebook 应用程序等社交网络，以及通过社交清算所向朋友提供或消费资源变得非常容易。我们预测，社交云中存在的资源将因其闲置、利用不足以及利他性地提供而被共享。

社交云面临的若干挑战包括云平台的技术支持、其解释、其在社交网络结构中的包含，以及其实施和社会经济模型的设计，这些对于交换和基础设施的促进是必需的。技术支持使用户能够提供资源并利用他人的资源。社交云的理念基于彼此之间一定程度的信任。社交计算云架构需要适当的沙箱方法 [19] 以及安全措施，以保护资源免受无能和潜在恶意用户的侵害。利用社交网络使得在社交网络内共享和计算资源变得容易。为了利用社交云用户的资源共享，必须允许访问社交网络并信任包含其社交网络数据的平台。我们可以说，社交云是一种社区云，因为在这里资源由社交社区的成员消费、拥有和提供。如图 8.9 所示。

社交计算云的模型如下：

- 社会经济模型：该模型用于在社交计算云内分配资源 [17]。该概念主要关注资源的共享（而非出售）。
- 平台支持：该模型主要关注资源共享。在这里，用户不为通过云平台提供的服务付费。相反，平台需要计算资源才能运行。

![](img/d3b5170e189cada47beca3ef7379bd74_221_0.png)

图 8.9 社交计算云及其核心组件。

### 8.5.1 社交计算云架构

社交计算云平台需要适当的协调和执行，其主要功能包括资源分配、用户管理等。

社交清算所定义了如何用完美的供应来满足用户需求。它是系统的中间点，所有关于用户以及共享信息、需求和资源供应的信息都存储在此。社交清算所需要两个数据库：

- 1. 一个用于捕获用户共享偏好和社交图的数据库
- 2. 一个用作资源管理器的数据库，用于跟踪资源可用性和资源分配

中间件提供基本的资源虚拟化、资源结构以及多种用于消费和配置资源的机制。它还定义了用户主要需要的不同协议，以及资源离开或加入系统所需的资源。

社交技术适配器提供对社交网络必要功能的访问。它代表一种身份验证方法。偏好模块主要提供在需要时表示和捕获共享偏好的必要功能。这些适配器需要特别考虑以及可用于捕获偏好的方法。匹配机制是社交清算所的社会经济实现，它通过分析用户在社交网络上的共享偏好来确定资源应分配到哪里。

计算资源是用户的技术资金，是他们消费并提供给社交云的内容。在这里，资源主要需要个人计算机、集群或服务器。为了建立社交共享偏好，社交云需要访问用户的网络。我们有动力使用社交适配器，而不是将平台实现为社交网络应用程序。主要的误解是用户总是将社交网络及其应用程序混淆。用户中的另一个误解是，社交网络可以访问存储在社交云中的用户数据或资源。

社交图可以通过遵循授权的匹配方法来构建。许多平台提供 API 以访问用户的个人资料和社交图。以 Facebook、Twitter 和 Google+ 为例，一个基本假设是社交云遵循双向批准。换句话说，一旦用户发起数字连接的请求，另一位用户必须确认才能建立该请求。但在这里，用户可以自由决定关注谁，但用户无法决定谁会关注他们。因此，参与者之间出现了另一个信任问题。

至今，尚无完美的方法论来解释这些社交联系，它们通常取决于上下文。可以单独或组合应用三种方法 [17]：

- 1. 用户自己对朋友进行排序。
- 2. 利用方法识别社交联系的属性，这些属性可用于人为构建偏好。
- 3. 使用社交网络的交互理论来建立社交共享和社交计算云的交互模型。

但是这些方法论有一些优点和缺点。如果我们使用用户提供的列表，那么实现将很容易，不需要特殊权限。但事实是，今天大多数 Facebook 用户拥有超过 200 个朋友，因此该方法无法扩展到大量朋友加入社交云。相比之下，如果我们使用计算方法进行扩展，我们可以扩展大量用户，因为社交云始终在增长。但这种方法的主要问题是，它还需要来自社交网络平台的大量数据，并且更加凸显用户的隐私问题。

社会经济模型用于指定可以实现和使用的哪种偏好匹配。第一步是捕获用户的供应和需求。这是由社交清算所完成的。在这里，进行集中式实现，这意味着我们知道市场上所有的供应和需求。唯一的缺点是，我们需要管理额外的开销来存储和更新信息。尽管它有一些缺点，但在寻找匹配问题的解决方案方面仍然非常有用，这些解决方案要么是稳定的，要么是最大限度地减少用户的整体福利，并在双方之间提供完全的公平。

## 8.6 社交网络数据的 3D 可视化

在这个技术革命的时代，3D 数据可视化和分析 [5] 已在许多领域（如过程控制、决策支持系统和科学数据分析）中变得流行。随着数据量的不断变化，数据分析变得艰巨。云计算的卓越能力可以通过提供资源来帮助解决这一 3D 数据可视化和分析问题。一种称为联机分析处理（OLAP）的流行数据分析方法可用于分析社交数据。

### 8.6.1 社交网络数据的可视化

用于知识或信息导航的 3D 图形界面基于在 Windows Presentation Foundation 中实现的模型-视图-控制器（MVC）[5] 框架。一个例子是云计算与社交网络应用程序之间的连接。借助云计算，企业可以搜索与其公司相关的人员。发布的信息可以被捕获，并且关于其公司的未来对话可以被跟踪。从这些对话中获得的信息有助于创建客户服务案例。因此，云计算帮助企业访问现有的社交网络、优化搜索引擎工具并与其他企业建立联系。

### 8.6.2 OLAP 数据分析与立方体生成

OLAP 是一种用于回答涵盖数据挖掘和关系数据库的多维分析问题的工具。它通过从多个角度交互式分析多维数据来使用户能够做到这一点。OLAP 系统通常使用一个 2D 图，放置多个维度的列或行因素。用户必须具备一些



![](img/d3b5170e189cada47beca3ef7379bd74_224_0.png)

图 8.10 OLAP 数据分析过程。

为选择适当维度提供领域知识。但在出现新趋势时，用户很难选择新的维度和范围。此外，大多数现有 OLAP 系统仅支持 2D 或部分受限的 3D 图表，用户与之的交互有限或无法交互。eCube 表示的 3D 信息由给定数据库及其维度的选定属性组成，如图 8.10 所示 [5,8]。

用户可以通过上卷、下钻、切片和旋转等操作来可视化 3D 立方体 [17]。上卷是指将可在更多维度中收集和找到的数据进行组合。下钻允许用户浏览数据细节。通过切片，用户可以从 OLAP 立方体中提取特定的数据集。旋转允许用户旋转 3D 立方体以查看其各个面。用户与 eCube 的交互可以通过多种方式进行，包括选择、导航以及放大或缩小。

### 8.6.3 基于 MVC 的可视化模型

用于大型复杂社交网络数据 3D 可视化的系统基于 MVC 模型。该模型表示和管理用户从海量社交网络数据中选定的目标信息。目标信息是从社交网站获得的原始数据和统计数据的子集。该模型使用可扩展标记语言（XML）。视图包含 XML 解释器和 3D 图形渲染器。解释 XML 文件后，信息将在预定义的 3D 图形环境中显示。控制器监控用户与 3D 可视化空间的交互。MVC 的流程图如图 8.11 所示。

根据交互类型，控制器控制模型执行更改。如果控制器更改了模型的状态，则连接的视图也会随之更改。

![](img/d3b5170e189cada47beca3ef7379bd74_225_0.png)

图 8.11 模型-视图-控制器。

## 8.7 移动社交云安全

由于移动社交云是云计算和移动网络两个不同领域的集成，MCC 必须面对许多技术挑战。随着移动云技术的创新爆发，对社交数据安全的需求急剧增加。为在社交网站上共享并最终存储在云中的社交数据提供安全保障是一项重大责任。因此，移动社交云安全是移动设备安全、社交网络安全和云安全的集成。Zhibin 和 Huang [9] 提出了隐私保护密文策略属性加密 [20]（PP-CP-ABE）方法来保护感知数据。该方法如图 8.12 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_225_1.png)

图 8.12 轻量级设备安全系统架构。注：SSP，存储服务提供商；ESP，加密服务提供商；DSP，解密服务提供商；DO，数据所有者；DR，数据接收者。

使用 PP-CP-ABE，可以将繁重的加密和解密操作从轻量级设备安全地外包给云服务提供商。数据所有者（DO）可以从云中请求信息或将信息存储到云中。此信息首先由加密服务提供商加密，然后再发送到存储服务提供商。当数据接收者（DR）请求该数据时，数据在由解密服务提供商完成解密后发送到 DR。

### 8.7.1 社交网络安全

社交网络就像一个虚拟通信媒介，用户在其中与他人共享多媒体数据。在这些网站上，用户提供姓名、地址、出生日期、性别、出生地、学校、兴趣及其他个人信息。这些信息会与其他用户共享。因此，攻击者可以通过社交网站轻松获取个人信息，这有助于他们实施包括身份盗窃在内的各种网络犯罪。

#### 8.7.1.1 攻击者目的

攻击者发现社交网站是实施网络犯罪的更好方式。攻击目标可能包括以下内容 [6]：

- 访问控制：攻击者旨在出于恶意目的控制其他用户的计算机。不利影响是，受控计算机被组织起来执行某些类型的攻击，例如拒绝服务攻击。
- 个人信息：一些攻击者正在寻找银行账户详细信息、密码和社会安全号码等重要个人信息，以实施进一步的犯罪。
- 恶作剧：一些用户只是想与其他用户开玩笑以提升自己的声誉。这类攻击有时会导致网络拥塞并影响用户的体验质量。
- 公司信息：在大多数情况下，用户是业务客户。过去，攻击者不易突破内网，因为公司采取了严格的保护措施。相比之下，攻击者更容易利用社交网络的优势获得他人的信任，从而帮助他们获取用户和客户的专业信息。
- 金钱：针对社交网站的攻击越来越以金钱为驱动。大多数攻击者的目标是获取银行账户详细信息、财务秘密和私人信息。

截至 2008 年底，卡巴斯基实验室收集了若干攻击社交网站的程序 [8]，如图 8.13 所示。根据图 8.13，恶意程序的数量在日益增加。从 2001 年到 2005 年，恶意程序的数量几乎可以忽略不计。但自 2005 年以来，恶意程序数量急剧增加。MySpace 受到的恶意程序攻击数量高于其他社交网站。尽管与其他社交网站相比，Facebook 相对安全，但它仍未免受恶意攻击。

![](img/d3b5170e189cada47beca3ef7379bd74_227_0.png)

图 8.13 恶意程序对社交网络的攻击。（来源：Luo 等人，《社交网络安全性分析》，第八届 IEEE 可靠、自治和安全计算国际会议，第 648–651 页，2009）

#### 8.7.1.2 攻击方法

社交网络攻击以多种方式进行。传统的垃圾邮件通过电子邮件传播，但现在它们通过社交网络中的好友列表快速传播。在线社交网络中垃圾邮件发送者的主要目标是通过传播恶意代码来接触大量社交好友。蠕虫可以自我复制并自动传播，以窃取密码和银行账号等私人信息。攻击者还可以利用可注入网页代码的漏洞来窃取 COOKIE、运行 FLASH、劫持账户、强制用户下载恶意软件等 [6,12]。某些插件（如 Flash）被允许在浏览器中运行，这给社交网络带来了新的威胁。我们必须承认，用户和社交网站都会影响社交网络的安全；因此，社交网站应提供足够的安全支持。用户也应提高安全意识，以应对日益增加的攻击者。

### 8.7.2 安全服务资源分配

移动社交云中存在诸多挑战，包括数据复制、一致性、不可靠性、云资源可用性、信任、安全性和隐私。研究机构和学术界已开展了大量工作以保障云计算环境的安全。为了吸引潜在消费者，云服务提供商必须针对所有安全问题，以提供完全安全的环境。云安全服务分为两类：普通安全（NS）服务和关键安全（CS）服务。CS 服务涉及更复杂的安全实现，例如更强的身份验证和加密算法、更长的密钥长度、严格的安全访问策略等。NS 服务仅使用基本安全方法，例如用于验证用户和访问控制任务的身份验证。NS 服务还涉及低复杂性



![](img/d3b5170e189cada47beca3ef7379bd74_228_0.png)

图 8.14 云中安全服务的资源虚拟化。

为提供这些安全服务，计算和资源隔离被列为首要要求。它包含一个虚拟镜像（VI），用于管理云系统资源的一部分，例如 CPU 和存储。图 8.14 展示了如何实施资源虚拟化，以向移动云用户提供各种安全服务。当来自用户的安全服务请求到达时，系统准入控制会与系统资源管理模型协商资源（即 VI）的可用性。如果 VI 可用，则接受请求，并将一个或多个 VI 分配给该安全服务。如果资源不可用，则拒绝请求并增加阻塞概率 [7]。但云会根据当前可用的云资源和未来安全服务请求的到达率，决定是否接受或拒绝安全服务请求。

## 8.8 移动社交云中的信任

随着云计算的爆炸式增长，社交网络站点的需求急剧增加。用户通过社交计算相互连接，形成社交网络。信任是社会成员之间所有社交互动的基础。用户基于用户与其朋友之间的信任做出决策，并且更愿意接受来自可信朋友的信息。用户还与可信朋友共享个人数据，数据存储在云中。由人们的信任分数连接的社交网络以及传播这些信任分数的模型是当今许多推荐系统的基本构建块。因此，估计一个用户会信任另一个用户的程度是社交云环境中最具挑战性的问题。在社交网络中，用户信任他们的朋友以及朋友的朋友；信任就是这样传播的 [11]。借助信任传播，用户可以获得其间接朋友的信任值。图 8.15 展示了信任传播。

![](img/d3b5170e189cada47beca3ef7379bd74_229_0.png)

图 8.15 朋友路径中的信任传播。

云用户更关心数据中心所有者是否会通过将数据发布给第三方来滥用其数据。Kai 和 Li [11] 提出了一种增强了数据着色的信任管理方案，可帮助解决此问题。在此方法中，将云滴（即数据颜色）添加到图像、视频和文档等输入数据中。

在社交云中，信任作为协作推动者发挥着至关重要的作用。然而，信任的定义和观察并非易事；它代表了一种分析，用于准确理解信任在实现协作中所扮演的角色。这是通过将社交云的结构定义为一系列社交和认知过程来完成的。

### 8.8.1 社交网络中的信任推断

在社交网络的背景下，信任只不过是基于相信某人的未来行为会带来良好结果而对某项行动的承诺。它为参与者在社交网站上的各种活动中的决策提供指示。信任推断实际上旨在准确推断信任值，该值可能存在于没有直接连接的两个人之间，基于信任传递性 [10,12]。参与者可以向与其有亲密社交关系的参与者提供更好的推荐。在面向信任的社交网络中，定义了参与者之间社交关系的亲密度值 r（0 ≤ r ≤ 1）和角色影响值 ρ（0 ≤ ρ ≤ 1）来计算信任值 [12]。该值表示参与者的推荐角色的影响，如果参与者是特定领域的专家或初学者。

从图 8.16 可以观察到，如果 X 信任 Y 且 Y 信任 Z，那么 X 可以在某种程度上信任 Z。X 可以信任 Z 的概率计算如下：

```
P(T_{XZ} | r_{YZ}, \rho_Y) = \frac{\Pi(\theta) \cdot P(r_{YZ} | T_{XZ}) \cdot P(\rho_Y | T_{XZ})}{P(r_{YZ}) \cdot P(\rho_Y)} (8.3)
```

其中
\Pi(\theta) = (T_{xy}) \cdot (T_{yz}) 是信任推断的先验概率
P(r_{YZ}|T_{XZ}) 表示在 X 和 Z 之间存在信任关系的给定条件下，亲密度值 r = r_{YZ} 的概率
P(\rho_Y|T_{XZ}) 表示在 X 和 Z 之间存在信任关系的给定条件下，角色影响值 \rho = \rho_Y 的概率

![](img/d3b5170e189cada47beca3ef7379bd74_230_0.png)

图 8.16 单条信任路径中的信任推断。

但在移动云计算中，信任可能不是对称的。参与者在社交网络中有不同的目的，例如交朋友、做广告和开展业务。在某些情况下，这些机制可能无法在信任者和被信任者之间提供现实的信任值。因此，在推断信任之前，需要指定一些推荐角色和社交关系偏好的约束。

### 8.8.2 社交云中的信任情境化

信任的概念实际上需要将其作为情境和社会行动的一种观念进行分析性感知。因此，为了应对理解和定义信任的挑战，社交云可以被视为一种交换推动者，进行实验性调查和指定 [1]。为了理解信任和社交云情境的概念，对社交云结构进行了简要描述。

### 8.8.3 社交云交换结构

社交云是一系列认知和社交过程。它分为三个阶段 [18]：

- 1. 先前期望
- 2. 社交互换
- 3. 完成

图 8.17 展示了社交云交换结构 [18]。

#### 8.8.3.1 先前期望

先前期望涉及用户为何加入或使用社交云，以及它如何满足用户对其贡献的期望。用户期望动机、需求和供给。动机可以通过预期结果来表达，其中包括效用收益、目标实现、任务完成以及有用感或包容感。这些还包括通过参与云而产生的团结感或归属感。社交情境指定了社交云及其用户的特殊特征，例如亲密朋友、家人、同事和熟人等关系，连接性和中心性等社交图的特殊特征，以及社交云用户与其朋友之间的隐式信任。交互历史描述了所有三个阶段的完成。供给是云中某些有用资源的推断可用性。需求是监控激励用户提供的个人要求，以迎合其偏好，例如，在社会资本中被说服的需求。在此情况下，社交云用户的需求由一个或多个

![](img/d3b5170e189cada47beca3ef7379bd74_231_0.png)

图 8.17 社交云交换结构。

其他用户驱动，以便其能力和资源可以被超越。这些资源以社会资本的形式存在。

#### 8.8.3.2 社交互换

社交互换涉及促进社会连接的同伴之间的交换和协作。它包括正式过程、非正式社交沟通和协调。在正式方面，我们将协作定义为类似于经济系统。在非正式方面，我们定义特定情境和社交结构，这些结构有助于我们促进类似于社会驱动程序的交换。此阶段的主要方面是围绕供给和需求的分配和识别。这些可以通过社会经济过程、用于协调和通信的消息传递过程以及交换事实的交付和配置来实现。

#### 8.8.3.3 完成

完成是一个处理解决交换的行动的过程，包括反馈、归档和推荐等主要组件。反馈是交换的一个社交模块，类似于通过两种模式进行沟通和反思的练习：（1）公共反馈，即通知、Facebook 时间线和新闻源等社交渠道的手段；（2）本地反馈，适用于潜在的私有用户。反馈可能包括授予提供者的奖励或感谢消息。推荐是在交换结果为负面或正面后提出的一项活动建议，即用户是获得奖励还是需要支付罚款。此推荐过程主要取决于协作中的社交情境。归档充当治理社会凝聚力的存储库，即通常是基于良好期望的交互历史结果和协作绩效。





## 8.9 移动社交云的应用

已开发出大量基于集成移动社交云环境的应用程序。

### 8.9.1 云辅助自适应视频流

如今，中断和缓冲延迟是视频流的主要问题。为解决这些问题，出现了一种云辅助服务框架 [13]。传统的自适应流媒体框架，如 Microsoft 的平滑流技术以及 Adobe 和 Apple 的 HTTP 自适应直播流，都必须维护多个不同码率的视频副本，从而给服务器带来巨大的存储负担。因此，最近的 H.264 可扩展视频编码（SVC）技术备受关注。SVC 定义了一种包含一个基础层（BL）和多个增强层（EL）的多样化视频流配置文件。如果只传输 BL，视频可以以最低质量解码和显示。当传输更多 EL 时，可以获得更高质量的视频流。这些子流可以通过利用三种可扩展性进行编码：

- 1. 通过分层图像分辨率（即屏幕像素）实现的空间可扩展性
- 2. 通过分层帧率实现的时间可扩展性
- 3. 通过分层图像压缩实现的质量可扩展性，可以用相对较少的存储开销提供各种质量的视频

图 8.18 展示了云辅助自适应视频流。

云中的整个视频存储和流媒体系统称为视频云（VC）。VC 中有一个大规模的视频库（VB）。VB 存储来自视频服务提供商（VSP）的大部分热门视频片段。临时视频库（tempVB）存储热门视频的新候选项，作为缓存。VC 还持续运行一个收集器，从 VSP 查找热门视频，将收集到的视频重新编码为 SVC 格式，然后存储在 tempVB 中 [13]。当移动用户请求视频流时，会为每个活跃的移动用户动态创建一个子视频云（subVC）。每个 subVC 都有一个子视频库（subVB），用于存储最近获取的视频片段。如果移动用户请求的新视频既不在 subVB 中也不在 VB 中，subVC 将获取、编码并传输该视频。在视频流期间，移动用户将定期向其对应的 subVC 报告链路状况。然后，subVC 预测下一个时间窗口的可用带宽，并自适应地调整 BL 和 EL 的组合。

### 8.9.2 个人应急准备计划

随着移动计算、云计算和社交服务的不断增长，在紧急情况或灾难发生期间，它们已成为社会不可或缺的一部分。美国卫生与公众服务部（HHS）为软件应用开发者赞助了一项挑战，要求设计一个 Facebook 应用程序，帮助人们为紧急情况做准备，并在灾难后从朋友和家人那里获得支持。

已开发出一个动态应用程序，用于识别并连接 Facebook 上愿意充当“生命线”的朋友。HHS 将生命线定义为在紧急情况或灾难后充当联系点的人。该部门声称，大量人使用 Facebook 分享关于可能受灾影响人员的信息。社交网络站点帮助人们相互连接。在紧急情况下，人们可以通过这些网站与朋友和家人联系。有一些 Web 应用程序为受自然灾害影响的幸存者、家人和亲人提供登记表和留言板。该应用程序允许用户发布和搜索关于他人健康状况和位置的信息。该应用程序通过允许机构与地方官员合作来共享地图、报告、图片和视频等信息来运行。这些信息可以从指挥控制中心实时流式传输到携带移动设备的第一响应者手中。

个人应急准备计划（PEPP）[10] 应用程序的动机是通过融入 Facebook 等社交网络平台，改进 Google 的 Person Finder 和 Lockheed Martin 的 Open911 Web 应用程序。PEPP 应用程序集成了可为紧急响应人员提供关键信息的功能，例如地理信息系统。灾难发生后，手机和固定电话网络等传统通信渠道经常不堪重负。虽然短信一直是宝贵的通信来源，但它并不可靠。因此，与 Facebook 和 Twitter 等社交网络站点集成将缓解这些通信渠道的压力。

#### 8.9.2.1 系统架构

PEPP 应用程序 [10] 的高级架构概览如图 8.19 所示。它展示了两个互连的混合云，左侧是社交网络平台，右侧是云。云的组成保持其独特实体，并通过配置设置连接，这些设置使云实体之间能够共享数据。

Facebook 等社交网络平台提供可用于集成的核心功能，例如新闻源、通知、平台对话框和社交图谱。Facebook 不为应用程序提供托管服务。因此，开发者必须
![](img/d3b5170e189cada47beca3ef7379bd74_234_0.png)

图 8.19 个人应急准备计划架构。

创建 Facebook 应用程序必须自行寻找托管服务。订阅托管服务并注册应用程序 URL 后，下一步是注册 Facebook 开发者账户。具体来说，该应用程序将在 HTML <iframe> 元素中加载。PEPP 应用程序的 Web 界面表现为原生 Facebook 应用程序。该应用程序集成到 Facebook 画布中，同时利用平台的核心功能，例如通知、授权对话框和社交图谱。

### 8.9.3 大型多人在线游戏

大型多人在线游戏（MMOG）[11] 是社交云计算的一个精美应用示例。每天有数百万用户通过互联网玩各种游戏。例如，Farmville 和其他类似游戏拥有超过 10,000,000 名常驻玩家。这些玩家形成了一个协作社区，用于交换游戏评论、新闻、建议和专业知识等信息。志愿者和小企业等第三方已经建立了在线社区，为各自游戏或同类游戏群组的用户提供所有这些信息。现在，这些社区需要分析新闻和建议等各种数据，以满足用户对玩家报告和氏族统计等需求。图 8.20 描绘了一个分析架构，使用名为 Continuous Analytics for Massive Multiplayer Online (CAMEO) 游戏的云服务。

CAMEO 是云中 MMOG 分析的架构。它从网络中挖掘信息，并通过各种 MMOG 运营商及其关联者提供的 Web 2.0 接口收集信息。然后，它将信息集成到全面且跨时间的 MMOG 数据集中。最后，它分析数据集并呈现特定于应用程序的结果。为了分析这些海量数据，使用了云服务，例如 Amazon EC2 服务。

#### 8.9.3.1 CAMEO 架构中的挑战

以下各节将描述 CAMEO 架构中的挑战。

![](img/d3b5170e189cada47beca3ef7379bd74_235_0.png)

图 8.20 用于分析 MMOG 的 CAMEO 架构。

##### 8.9.3.1.1 了解用户社区需求

在线游戏期间会生成各种数据，CAMEO 需要分析多种类型的数据。它可以进行各种分析，例如：

- 分析玩家的技能、经验值和排名，并处理来自单个或多个数据快照的信息，从而允许单时间点分析和演变分析。
- 根据一项或多项技能对玩家进行排名，提取整个社区一项或多项技能的统计属性，提取在一周等期间内进步最大的关键玩家的特征，并计算一段时间内顶级玩家的演变。

##### 8.9.3.1.2 数据管理和存储

数据管理和存储一直是 CAMEO 中的重要问题。为简化起见，CAMEO 使用单个管理员集中存储数据。对于数据管理，它会自动与存储管理员交互。CAMEO 可用的三种主要数据存储方案如下：

- 1. 将数据存储在获取或生成数据的同一台机器上
- 2. 将数据存储在云外部
- 3. 使用专用云存储服务（如 Amazon S3）存储数据

默认情况下，CAMEO 使用第三种方案，该方案集中、可靠且可扩展。它为持续分析工作负载提供了存储节点和处理节点之间最高的传输速度。

##### 8.9.3.1.3 性能、可扩展性和鲁棒性

所有这些特性对于维持 CAMEO 的服务质量非常重要。由于我们使用云服务，它为 CAMEO 提供了可扩展性和鲁棒性。





### 8.9.4 Geosmart：社交媒体教育

Geosmart [12] 是社交云计算的另一种应用。它是一种用于教育目的的交互式、信息丰富且富有沟通性的社交媒体。Geosmart 是社交媒体和云计算的结合。它旨在提高印度尼西亚社会的智力，是一种使用云的在线教育系统，已变得更加交互和有趣，深受用户喜爱。

#### 8.9.4.1 Geosmart 的实体

Geosmart 有四个主要实体：用户实体、技术实体、功能实体和材料实体。

- 1. 用户实体：任何直接或间接参与教育系统的人都是 Geosmart 的用户。系统中可能涉及六类用户：学生、教师、讲师、校园学生、家长和公众。学生可以在校内或与其他学校的学生协作并共享知识。教师可以与其他教师以及学生协作并共享良好的教学方法知识。Geosmart 中以视频和 PowerPoint 演示文稿格式呈现的讲座非常交互且对学生很有用。通过 Geosmart，学生可以与校园内其他学生协作和共享。Geosmart 可以成为学生之间讨论、沟通和信息共享的有益平台。家长可以与教师和各种机构互动以监控他们的学生。校友或教育从业者的媒体有助于通过 Geosmart 沟通并提供有关其学校或校园的信息。Geosmart 的实体如图 8.21 所示。

- 2. 技术实体：技术是任何社会系统提高可靠性和可用性的重要因素。技术实体包括 Web 平台和移动平台。Geosmart 应用程序代表 Web 2.0 代，其中 Internet 被用于运行 Web 应用程序。为了提高应用

![](img/d3b5170e189cada47beca3ef7379bd74_236_0.png)

图 8.21 Geosmart 概念图。

程序的实用性和可移植性，需要移动平台。移动设备的大量使用促成了 Geosmart 信使的开发，这是一款 Android 应用，可用于从移动设备控制和使用该应用程序。

- 3. 功能实体：Geosmart 为用户提供各种功能，例如讨论论坛、聊天、教育材料、竞赛、相册、排名、试用、学校页面、徽章和 Geosmart 移动版。

- 4. 材料实体。Geosmart 中按需提供众多教育服务，例如电子书、视频、游戏、材料、试用和教程。

#### 8.9.4.2 Geosmart 架构

Geosmart 使用社交云，涉及许多第三方贡献资源。每项服务都应对 Geosmart 注册用户开放。其目标是提供用户与服务之间的交互。架构如图 8.22 所示。Geosmart 服务的用户或贡献者应先执行注册流程以获取 Geosmart ID。Geosmart API 用作第三方向 Geosmart 站点交付内容和应用程序服务的接口。向 Geosmart 站点上传服务的用户将获得一个带有 URL 接口 (http://apps.geosmart.com/socialcloud/) 访问权限的页面，该页面将被转发到服务器，并生成作为界面/预览内容的响应页面。监控与发现系统 (MDS) 是一个组件，用于提供包含在资源服务器中的信息服务。服务通过 MDS 定期更新并存储在服务器端。电信运营商向系统服务提供内容。系统仅针对 Geosmart 注册用户与 Geosmart 的 Web 事务处理中的现有服务进行通信。例如，一位教师希望通过电信运营商的计费机制，向用户社区贡献付费材料/内容/应用程序教育。

![](img/d3b5170e189cada47beca3ef7379bd74_237_0.png)

图 8.22 Geosmart 架构。

## 8.10 结论

移动设备和社交网络的巨大普及以及云的显著效用是移动社交云计算诞生的背景。本章重点探讨了移动社交云计算的各个方面。社交网络平台可用于收集大量用户数据，以进行资源共享和数据分析。Facebook、Twitter、在线游戏、在线视频流、在线电视流和在线教育系统都在使用移动社交云计算的概念，并且如今已变得非常流行。尽管处理大数据具有挑战性，但由于社交网络用户的增长，移动社交云已成为可行的方案。安全性在该领域起着重要作用，因为大量社交数据存储在云中。因此，为用户提供安全服务需要高效的资源分配。信任是移动社交云的另一个重要方面。移动社交云利用人们在社交网络中的现有关系进行服务和资源共享。社交网络基于从现实世界关系映射而来的数字关系。这些关系本质上是人与人之间的信任。在社交网络中，信任谁、不信任谁的问题现在至关重要。尽管存在许多信任模型，但现实世界中的人不一定就是社交网络上的同一个人。另一方面，我们将社交和个人数据发送到云端。因此，数据完整性和隐私是非常重要的问题。因此，移动云提供商的信任也是一个重要问题，已在本章中讨论。

## 问题

- 1. 用实例描述移动社交云计算。解释其架构。
- 2. 解释移动社交云计算中的资源共享。
- 3. 什么是社交市场？解释其所有协议。
- 4. 什么是社交数据仓储与分析？解释其架构。
- 5. 什么是移动社交云计算中的推文映射和情绪概率？
- 6. 什么是社交计算云？解释其架构。
- 7. 讨论社交网络数据的 3D 可视化。
- 8. 讨论移动社交云计算中的安全问题。
- 9. 解释移动社交云中的信任。
- 10. 什么是社交云中的信任上下文化？
- 11. 移动社交云有哪些应用？

## 参考文献

- 1. S. R. Yeruva, H. Jeung, 和 K. Aberer，基于云的社交和传感器数据融合，载于《第 15 届信息融合国际会议》，新加坡，第 2494–2501 页，2012年。
- 2. K. Chard, S. Caton, O. Rana, 和 K. Bubendorfer，社交云：社交网络中的云计算，载于《IEEE 第三届云计算国际会议》，美国佛罗里达州迈阿密，第 99–106 页，2010年。
- 3. K. Chard, K. Bubendorfer, S. Caton, 和 O. Rana，社交云计算：一种面向社会激励资源共享的愿景，IEEE 服务计算交易，5(4)，551–563 页，2012年。
- 4. L.-H. Ting, C.-H. Lin, 和 C.-S. Wang，构建基于云计算的社交网络数据仓库与分析系统，载于《社交网络分析与挖掘进展国际会议》，中国台湾，第 735–740 页，2011年。
- 5. N. E.az, I. Mehmood, J. J. Lee, S. M. Ji, M. H. Lee, S. M. Anh, 和 S. W. Baik，使用云计算的社交网络数据交互式 3D 可视化，载于《云计算与社交网络国际会议》，印度尼西亚万隆，第 1–4 页，2012年。
- 6. W. Luo, J. Liu, J. Liu, 和 C. Fan，社交网络安全分析，载于《第八届 IEEE 可靠、自主和安全计算国际会议》，中国成都，第 648–651 页，2009年。
- 7. H. Liang, D. Huang, L. X. Cai, X. Shen, 和 D. Peng，移动云计算中安全服务的资源分配，载于《IEEE 计算机通信研讨会》，中国上海，第 191–195 页，2011年。
- 8. S. Ji, B. Seok Lee, K. Kang, S. G. Kim, C. Lee, O.-y. Song, J. Y. Choe, R. Baik, 和 S. W. Baik，基于 3D 可视化交互的 OLAP 数据立方体生成研究，载于《计算科学及其应用国际会议》，英国伦敦桑坦德，第 231–234 页，2011年。
- 9. Z. Zhibin 和 D. Huang，移动云计算的高效安全数据存储操作，载于《第八届网络与服务管理国际会议》，美国内华达州拉斯维加斯，第 37–45 页，2012年。
- 10. S. Ghosh, G. Korlam, 和 N. Ganguly，在线社交网络中的垃圾邮件发送者网络：Twitter 案例研究，载于《第 20 届万维网国际会议伴随论文集》，印度海得拉巴，第 41–42 页，2011年。
- 11. H. Kai 和 D. Li，具有安全资源和数据着色的可信云计算，IEEE 互联网计算，14(5)，14–22 页，2010年。
- 12. L. Guanfeng, Y. Wang, 和 M. Orgun，复杂面向信任社交网络中的信任推断，载于《计算科学与工程国际会议》，第 996–1001 页，2009年。
- 13. X. Wang, T. T. Kwon, Y. Choi, H. Wang, 和 J. Liu，面向移动用户的云辅助自适应视频流和社交感知视频预取，IEEE 无线通信，20(3)，72–79 页，2013年。
- 14. J. Greer, B. Melvin, 和 J. W. Ngo，个人应急准备计划 (PEPP) Facebook 应用：在紧急情况和灾难期间使用云计算、移动技术和社交网络服务来缓解传统通信渠道的压力，载于《IEEE 第九届服务计算国际会议》，第 494–498 页，2012年。
- 15. I. Alexandre, A. László, 和 N. Tápsu，CAMEO：通过持续分析和云计算为大型多人在线游戏启用社交网络，载于《第九届游戏网络与系统支持年度研讨会》，第 1–6 页，2010年。
- 16. A. Nugraha, S. H. Supangkat, 和 D. Nugroho，Geosmart：云计算中的社交媒体教育，载于《云计算与社交网络国际会议》，第 1–6 页，2012年。
- 17. http://en.wikipedia.org/wiki/Online_analytical_processing.
- 18. S. Caton, C. Dukat, T. Grenz, C. Haas, M. Pfadenhauer, 和 C. Weihardt，信任基础：社交云中的信任上下文化，载于《第二届云与绿色计算国际会议》，第 424–429 页，2012年。
- 19. S. Caton, C. Haas, K. Chard, K. Bubendorfer, 和 O. F. Rana，社交计算云：通过社交网络分配和共享基础设施资源，IEEE 服务计算交易，3，359–372 页，2014年。
- 20. J. Bethencourt, A. Sahai, 和 B. Waters，密文策略属性加密，载于《IEEE 安全与隐私研讨会》，美国加利福尼亚州伯克利，第 321–334 页，2007年。





# 9 移动云计算中的隐私与安全

![](img/d3b5170e189cada47beca3ef7379bd74_241_0.png)

摘要 在移动云计算中，数据存储在云端。由于数据访问和存储都在移动设备之外，在远程云服务器上完成，用户对其没有个人控制权。因此，安全和隐私是网络安全管理人员面临的主要挑战。随着社交媒体和移动 Web 用户（例如，智能手机或平板电脑用户）的快速增长，恶意威胁也有所增加。在本章中，分析了移动云计算领域中各种安全问题和解决方案。

关键词：安全，隐私，身份验证，入侵。

## 9.1 引言

在二十一世纪，移动设备和无线通信技术正变得越来越流行。现在，智能手机、个人数字助理（PDA）和平板电脑等手持设备被用于执行以前由 PC 完成的许多任务。此类设备资源有限，无法提供与 PC 相同的效率和结果。另一方面，云拥有无限资源，并采用“按使用付费”模式运行。“云”是一种弹性执行环境，涉及多个利益相关方，并在多种粒度上提供计量服务，以满足指定的服务质量级别。云计算是一种计算方法，其中动态可扩展和虚拟化的资源通过 Internet 作为服务提供。云计算由在物理层运行的许多服务器和交换机组成，以提供各种云服务，更常被称为基础设施即服务（IaaS）、软件即服务（SaaS）、平台即服务（PaaS）、数据存储即服务（DaaS）、通信即服务（CaaS）、硬件即服务（HaaS）、业务即服务（BaaS）和安全即服务（SecaaS）[2]。云服务提供商（CSP）负责运行、维护、管理和升级云硬件，以满足用户不断增长的需求。移动云计算（MCC）将云计算融入移动环境。MCC 是移动网络领域的一项最新发展。移动计算是一个术语，用于描述使人们能够随时随地访问网络服务的技术。MCC 指的是“一种基础设施，其中数据存储和处理都在移动设备之外进行。移动云应用程序将计算能力和数据存储从移动手机转移到云端，将应用程序和移动计算带给不仅是智能手机用户，而且是更广泛的移动用户群体”[1]。MCC 为移动应用程序和服务提供简单易用的基础设施。它使用户能够按需灵活利用资源，充分利用云计算，并通过提供无处不在的服务访问，为用户带来新的服务和设施。云计算和移动网络这两种不同技术的集成面临许多技术挑战，例如低带宽、可用性、异质性、计算卸载、数据访问、安全、隐私和信任 [1]。本章主要关注 MCC 中的隐私和安全问题。

近年来，智能手机的使用量急剧增加。根据 ABI Research 的预测，移动云用户数量将从 2008 年的 4280 万（占移动用户总数的 1.1%）增长到 2014 年的 9.98 亿（占移动用户总数的 19%）[2]。智能手机的安全性变得越来越重要，因为它们提供高级服务，例如 Web 浏览、即时通信、电子商务，以及个人和经济信息存储。与 2009 年相比，2010 年移动恶意软件的激增了 46% [3]。74% 的首席信息官和 IT 高管不愿意采用云服务，因为存在与安全和隐私相关的风险 [2]。

## 9.2 保障移动云计算所需的不同级别安全

在移动云环境中，用户使用其移动设备，例如智能手机、平板电脑、PDA 等，通过通信信道将数据存储在云端。Gharechhopogh 等人 [4] 讨论了使用云端的移动设备数据安全性，主要关注保障云环境安全。在 Ko 等人 [5] 中，安全问题分为两类，即移动网络用户安全和云安全。在 [6-8] 中，与移动云计算相关的风险和问题被分为三个级别：移动设备/终端、移动网络或无线信道、以及云。因此，我们可以说，安全和隐私风险应从三个方面进行深入分析：

- 1. 移动设备/终端安全
- 2. 无线通信信道安全
- 3. 云基础设施安全

如图 9.1 所示，需要三种不同级别的安全。

### 9.2.1 第 1 级：移动设备中的安全问题

在第 1 级中，重点是与移动设备相关的安全和风险问题。在 [4-8] 中，主要关注手持设备的安全性。这些设备具有开放式操作系统、第三方应用程序，以及随时随地的无线 Internet 访问。如今，随着硬件性能、技术和通信带宽（3G、4G、WiMax 等）的进步，手机变得越来越智能，不仅提供语音呼叫或 Internet 访问，还提供 PC 和笔记本电脑可能具备的应用程序和服务。因此，智能手机现在被用作企业工具，通过允许员工与客户、合作伙伴和同事互动，帮助提高员工的生产力。由于智能手机能够支持与 PC 和台式机相当的服务和应用程序，它也容易受到与 PC 和台式机相同的威胁和风险。表 9.1 列出了移动设备中的安全问题及示例。它们主要包括恶意软件、蠕虫、特洛伊木马、易受攻击的应用程序和操作系统。即使设备被盗、丢失或被篡改，数据也可能被泄露。

表 9.1 移动设备中的安全问题及示例

| 安全级别 | 安全问题 | 示例 |
|---|---|---|
| 第 1 级：移动设备/终端 | 窃取信息的恶意软件、间谍活动、网络钓鱼、丢失或被盗设备导致的数据丢失、编写不良的应用程序导致的数据泄露、硬件或操作系统中的漏洞、不安全的蓝牙或 Wi-Fi | Zitmo 和 Nickispy.Trojans 是窃取信息的恶意软件，假冒网站、数字钱包被黑、来自未知供应商的不需要的消息。 |

#### 9.2.1.1 减轻与移动设备相关的安全问题的方法

有不同的方法可以减轻与移动设备相关的安全问题。反恶意软件程序在设备上运行，以识别和删除特洛伊木马、病毒和蠕虫。定期更新操作系统，并从 Google、Apple 和 Microsoft 等知名供应商下载应用程序也有帮助。此外，不应尝试未加密的链接，应避免接收来自陌生手机的数据传输，不应安装新的未经授权的软件，并且应关闭蓝牙、Wi-Fi 等接口。如果设备被盗或丢失，必须采用某种远程数据擦除技术，以防止数据被滥用。移动设备还可以使用基于硬件的加密技术来支持内部和外部内存。

### 9.2.2 第 2 级：通信信道中的安全问题

第 2 级涉及保障移动设备与云服务器之间无线通信信道 [6–8] 的安全问题。移动设备通过来自云服务器的通信信道访问其资源和服务。这增加了 IP 网络中 WAP（无线应用协议）网关和 IMS（IP 多媒体子系统）设备的数量，在移动 Internet 中引发了许多新的安全威胁。这些移动终端使用 3G、Wi-Fi、WiMax 和 Bluetooth 访问电话服务、短消息服务（SMS）和其他 Internet 服务。如此广泛的访问方式导致与网络相关的安全风险增加，造成信息泄露和恶意攻击。在无线移动设备与云环境之间的通信中，已识别出多种攻击。当移动设备与云通信时，它们更容易受到通信威胁。随着云使用量的快速增加，与通信信道相关的安全问题数量也在增加。即使在公共场所（例如，机场、咖啡馆）的免费 Wi-Fi 连接，由于 Wi-Fi 使用的加密技术较弱，也容易受到攻击。攻击者可以突破无线接口并窃取敏感数据。非法终端可以使用伪造 ID 访问网络并进行恶意活动。表 9.2 列出了通信信道中的安全问题及示例。在通信信道中已识别出多种攻击，例如访问控制攻击、机密性攻击、完整性攻击、身份验证攻击和可用性攻击。

#### 9.2.2.1 减轻与通信信道相关的安全问题的方法

为了保护数据在传输到服务器过程中不泄露，有多种方法可用。移动用户主要在传输到云端时加密数据，以便对手无法理解甚至无法获取数据。可以使用 https 和 SSL 等安全传输协议来传输数据；甚至可以使用 VPN（虚拟私有网络）来

| 安全级别 | 安全问题 | 示例 |
|---|---|---|
| 第 2 级：通信信道/移动网络 | 访问控制攻击、机密性攻击、完整性攻击、身份验证攻击、可用性攻击。 | 战争驾驶、流氓 AP、MAC 欺骗、WEP 破解、中间人攻击、孪生恶意 AP、AP 网络钓鱼、帧注入、重放攻击、猜测、VPN 登录破解、LEAP 破解、DoS、信标泛滥等。 |





被使用。Socket 编程也用于在云环境中安全传输敏感数据。此外，公钥加密用于防范中间人（MITM）攻击。应使用强密码和生物识别身份验证来增强传输过程中的数据安全性。出于安全考虑，还应避免公共场所的非法接入点。在使用移动设备后关闭无线接口（如 Wi-Fi 和 Bluetooth）也有帮助。

### 9.2.3 第 3 级：云计算中的安全问题

第 3 级包含移动云计算中最重要的问题，并阻止大量移动用户使用云服务 [4-8]。用户将其数据卸载到云端，并失去对这些数据的控制。智能手机与云基础设施日益结合，增加了云端受到威胁攻击的可能性。云计算基于虚拟化技术，如果虚拟化软件中存在某些漏洞，同一物理服务器上一个用户的数据可能会泄露给其他用户。还需要根据消费者的需求进行适当的访问控制和数据管理。表 9.3 给出了带有示例的云基础设施安全问题。在 [4-8] 中，讨论了存储用户数据的数据与其他用户的隔离以及云服务器的灵活性。在 Ko 等人 [5] 中，卸载数据的完整性、身份验证和数字版权管理（DRM）被视为与云环境相关的主要问题。在 Hui 等人 [6] 中，讨论的主要问题是用户数据和隐私保护、来自内部和外部攻击的平台可靠性以及访问控制。Morshed 等人 [7] 评估了许多云安全问题，例如对虚拟机的攻击、可用性和单点故障、网络钓鱼、授权和身份验证以及混合云中的安全管理。

#### 9.2.3.1 减轻云基础设施安全问题的方法

在 [4-8] 中，作者提供了不同的技术和机制来保护云中的数据。为了增加客户对在云服务器上存储数据的信任，它应提供隐私、身份验证、机密性和服务可用性。这些安全机制必须足够强大，以应对对手和黑客的攻击。如果用户订阅云服务，则 CSPs 应提供存储数据的位置。该位置应不受地缘政治问题的影响。因此，应维护数据的隐私和安全性。在云中，安全性通过当前的安全技术（如 VPN、访问控制、加密等）来保障。如果数据丢失或被攻击者擦除，必须有一种机制来恢复用户的数据。云环境中还应有一个安全且高效的密钥管理机制。云应使用隐式身份验证技术来降低移动云中欺诈的风险。

| 安全级别 | 安全问题 | 示例 |
|---|---|---|
| 第 3 级：云环境 | 完整性、数字版权管理、虚拟机攻击、网络钓鱼、身份验证和授权攻击、平台级攻击 | 数据和应用程序完整性、数字内容的盗版和非法分发、侧信道攻击、SQL 注入等。 |

## 9.3 移动云环境中的安全问题

移动设备与云基础设施的集成引发了许多安全问题。这些问题包括身份验证、授权、数据安全、应用程序安全性和完整性、隐私、数字版权管理等等。我们将讨论所有这些问题及其现有方案。

### 9.3.1 应用程序安全性

许多应用程序在移动设备上运行。这些应用程序主要用于管理个人信息和满足业务需求。这些应用程序包括因特网聊天、电子邮件、游戏、日程安排程序等等。移动应用程序现在使用托管在云服务器上的云服务。提供此类移动云应用程序的安全性备受关注。这些应用程序大多从 Google 商店、Apple 商店、Nokia 商店或第三方应用商店下载。此类商店没有任何方案来删除应用程序中的恶意软件。根据 Dinh 等人 [1]，2010 年从 Android 市场下载了 100 亿个应用程序，其中 250,000 个应用程序包含恶意软件。良好的应用程序会使用恶意代码进行修改，并通过非官方存储库传播。此类应用程序会泄露私人数据、拨打高价电话，并例如通过 SMS 触发后门。因此，必须有一些方案来关注此类应用程序的安全性以及与移动云应用程序相关的威胁。在下一节中，我们将讨论一些用于应用程序安全性的方案及相关威胁。

#### 9.3.1.1 应用程序安全性的现有方案

Kilinc 等人 [9] 提出了一种名为 WallDroid 的应用程序特定防火墙。WallDroid 主要是一种面向 Android 应用程序的防火墙，并具有额外功能。该架构中用于提供安全性的关键组件是 VPN 技术和适用于 Android 的云到设备消息传递（C2DM）框架。在此框架中，云用于跟踪数百万个应用程序及其声誉，并将流量与已知恶意 IP 服务器列表进行比较。每个应用程序都有其唯一 ID，该 ID 是证书和哈希值的组合。Android 应用程序根据其声誉分为三类：The Good、The Bad 和 The Unknown。知名应用程序属于 The Good 应用程序，而已知为恶意的应用程序是那些既不是 The Good 也不是 The Bad 的应用程序。
如果应用程序良好，则直接连接；如果是已知的恶意应用程序，则阻止 Internet 连接。对于未知应用程序，则通过 VPN 服务器使用 VPN 服务进行 Internet 连接，如图 9.2 所示。然后 VPN 监控数据流量，以查看其是否为恶意流量，以及是否以明文发送个人数据。如果 VPN 服务器将其判定为恶意，则会阻止其流量。之前的框架旨在确定恶意和未知的 Android 应用程序 [9]。Xu 等人 [10] 提出了一种安全的 Web 引荐服务，该服务为移动设备使用安全搜索引擎（SSE）来保护移动网站免受网络钓鱼和基于 SSL 剥离的 MITM 攻击。在此过程中，使用基于云的虚拟计算为每个用户提供一个虚拟机（VM）作为个人安全代理（sec-proxy）来分析 Web 流量。在 VM 中，SSE 使用网络爬虫来检查有效的 IP 地址和证书链。还使用网络钓鱼过滤器来检查 URL，并优化执行时间。

![](img/d3b5170e189cada47beca3ef7379bd74_247_0.png)

图 9.2 WallDroid 架构。

SSE 服务模型的组件包括 URL 服务、SSL 验证器、网络钓鱼过滤器、SSE 爬虫、SSE 服务、DNS 服务和存储服务。主要使用 SSL 验证器和网络钓鱼过滤器来提供安全的 Web 浏览。

图 9.3 显示了 SSE 的处理过程。SSL 验证用于应对 MITM 攻击，而网络钓鱼攻击则由网络钓鱼过滤器应对。SSE 的性能

![](img/d3b5170e189cada47beca3ef7379bd74_247_1.png)

图 9.3 安全搜索引擎的工作原理。

![](img/d3b5170e189cada47beca3ef7379bd74_248_0.png)

图 9.4 SSE 服务所需的处理时间。

用于响应有效请求。在此实验中，x 轴表示并发用户数，y 轴表示处理时间（秒）。实验在空缓存和 100 名用户的情况下进行。缓存将填充已检查的网站。图 9.4 显示，起初处理时间较高，但随着时间增加，由于缓存，处理时间会下降。

提出了一种框架，用于确保基于组件的应用程序的安全性。该模型在移动设备上安装应用程序时以及更新时，保护同一应用程序组件之间的数据传输 [11]。根据移动设备的能耗，为应用程序使用的不同类型的数据采用不同的安全方案。它还确保应用程序组件的机密性和完整性。该框架也称为安全移动云（SMC），包含五个管理器来保障移动云应用程序的安全。这些管理器是移动管理器、移动和云安全管理器、优化管理器、应用程序管理器和策略管理器。移动管理器收集移动设备上的数据和事件，并将其发送到相应的管理器。安全管理器负责移动设备和云的综合安全性。优化管理器收集并发送传感器数据。应用程序管理器在设置时检查应用程序的完整性，而策略管理器确定不同安全级别所需的安全组件。在此框架中，应用程序完整性在安装和更新时进行验证。通过检查 Amazon、Apple、Google 商店等商店中应用程序的存在来确保完整性。低能耗且基于组件的移动安全架构（LECCSAM）[8] 是一种灵活的安全方案，允许终端用户指定希望使用 HTTPS 与数据集成的安全属性扩展。





### 9.3.2 认证问题

将私有数据和企业数据迁移到云端引发了安全和隐私问题。为确保仅由合法用户访问这些敏感数据，采用了身份验证协议。传统上，用户将密码提供给请求的服务器进行身份验证，但这可能会遭受攻击。在移动云环境中，合法用户身份验证成为一项重要问题。图 9.5 展示了身份验证过程的一个简单示例。在下一节中，提出了不同的身份验证方案，以便使用移动设备在云端对用户进行身份验证。

#### 9.3.2.1 现有身份验证方案

Chow 等人 [12] 提出了一种无需输入密码、用户名、生物特征数据等即可进行身份验证的方案。该框架仅利用 TrustCube 进行身份验证，并根据用户行为生成一个分数。然后将生成的概率性身份验证分数与阈值进行比较，以判断客户端是否真实。身份验证分数并非固定不变，可针对不同应用进行调整。该方案包含四个模块：客户端设备、身份验证消费者、身份验证引擎和数据聚合器，如图 9.6 所示。客户端设备会生成可感知的上下文和操作，例如 Internet 浏览历史记录、通话记录、位置历史记录、MMS、SMS、手机信息等。

![](img/d3b5170e189cada47beca3ef7379bd74_249_0.png)

图 9.5 身份验证过程的简单示例。

![](img/d3b5170e189cada47beca3ef7379bd74_249_1.png)

图 9.6 身份验证架构。

客户端设备生成的数据存储在本地缓存中，直至由数据聚合器收集。身份验证引擎从数据聚合器提取可感知的上下文信息，并从身份验证消费者获取身份验证策略，以对移动设备进行身份验证。身份验证策略取决于客户端的请求。最后，身份验证引擎根据通过身份验证消费者提供的数据响应客户端。

Grzonkowski 等人 [13] 提出了一种面向移动设备和消费电子（CE）设备的下一代身份验证方案，该方案采用零知识证明（ZKP）技术对身份验证 ID 进行身份验证。该方案具有防钓鱼功能，不会向访问的网站泄露用户密码。用户登录后不会被重定向到其他网页。该方案称为 SeDiCi 2.0，包含三个实体：客户端（C）、服务（S）和身份验证服务（AS）。图 9.7 显示了三个实体之间的数据流。客户端使用客户端应用程序中的密码在 AS 中创建帐户以生成公钥。客户端向服务注册。随后，服务验证客户端并记录其登录详细信息。客户端登录名和公钥被发送到 AS。要向服务进行身份验证，客户端再次访问服务，并从服务获取 Auth_ID 作为响应。随后将 Auth_ID 和 URI 发送到 AS，AS 验证与 Auth_ID 对应的 URI。现在，给定 Auth_ID 的 URI 已暴露，客户端将登录名发送到服务，服务使用 Auth_ID 验证客户端。如果验证成功，则客户端已通过身份验证。

Zhao 等人 [14] 提出了一种基于生物特征加密的先进身份验证协议。当移动设备配备生物特征传感器时，这可用于未来的身份验证，如图 9.8 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_250_0.png)

图 9.7 SeDiCi 2.0 的身份验证数据流。

![](img/d3b5170e189cada47beca3ef7379bd74_251_0.png)

图 9.8 基于生物特征加密的身份验证方案。

该方案比传统的基于密码的方案更可靠，因为生物特征数据难以遗忘、伪造、共享或丢失。用户的生物特征记录存储在云数据库中。

### 9.3.3 数据安全

在本节中，我们将主要关注卸载到云存储的移动设备数据的安全性。移动设备包含私有、商业、金融和企业数据。此类敏感数据泄露给他人可能导致个人和经济损失。当此类重要数据卸载到云端时，涉及更多威胁。用户失去了对异地数据的控制。因此，此类卸载的数据必须保持安全和机密。必须有一种机制来确保数据完整性，并在需要时保证数据可用。用户还应了解其数据所在的位置。下一节将讨论一些方案，重点关注移动云计算中的数据安全。

#### 9.3.3.1 数据安全的现有方案

[19–27] 中讨论了移动设备数据安全，重点关注完整性和机密性。使用不同的加密算法来保护数据免受对手攻击。这些算法包括增量密码学、基于属性的加密、数字签名、基于身份的加密、消息认证码和哈希函数。一些作者在实现其方案时也考虑了移动设备的资源限制。

基于增量密码学的可信计算用于为移动设备文件（F）提供完整性。该系统由三个要素组成：移动客户端、云服务提供商（CSP）和可信第三方（TTP）[15]。CSP 提供云资源和服务的管理、操作和分配。TTP 管理远程云上安全协处理器的配置和安装。它将密钥 Ks 分发给关联的移动客户端，并代表移动客户端生成消息认证码（MAC）。该过程包含三个阶段：初始化阶段、数据更新阶段和完整性验证阶段。在初始化阶段，移动设备数据使用增量身份验证进行准备。对于每个文件块，使用 Ks 创建一个增量 $MAC_{FX}$，如公式 9.1 所示。随后将文件块传输到云端。

```
$MAC_{FX} = \sum_{i=1}^{k} HMAC(F_i, K_s)$ (9.1)
```

数据更新阶段包含三个主要操作：创建文件块、插入文件块和删除文件块。如果文件在云端可用，则系统会将副本发送到移动设备以及可信加密协处理器（TCC）。TCC 使用 Ks 生成 $MAC_{FX}$ 并将其发送到移动客户端。通过将 $MAC_{FX}$ 与 $MAC'_{FX}$ 进行比较来检查完整性。如果两者相等，则文件插入到文件第 i 位置的 B 块中，并再次使用旧 MAC 和 Ks 生成增量 MAC。块删除操作与文件第 i 位置的块插入相同。删除的区别在于 MAC 更新取决于已删除块和旧 MAC。主要完整性机制卸载到 TCC，从而节省了移动设备的处理能力。协处理器根据请求生成 MAC 并将其发送回移动设备。比较协处理器的 MAC 和移动设备的 MAC，如果两者相等，则完整性验证成功，如公式 9.2 所示：

```
$MAC(Mob) = MAC(TCC)$ (9.2)
```

Hsueh 等人 [16] 讨论了一种用于移动用户身份验证和移动设备数据完整性的方案。在该方案中，使用标准加密算法、哈希函数、数字签名、随机数加载器和秘密值，在数据卸载到云端时提供整体移动设备数据安全性。SSL 用于安全访问，访问控制列表（ACL）也可供个人和群组使用。该框架主要由四个模块组成：移动设备（MD）、云服务提供商（CSP）、证书颁发机构（CA）和电信模块（TM），如图 9.9 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_252_0.png)

图 9.9 云端安全数据存储架构。





在此模型中，认证机构负责移动设备的身份验证。电信模块生成并保存移动设备的密码及其他用于访问云服务的信息的记录。

在此框架中，假设安全密钥（SK）、公钥（PK）和会话密钥（SEK）在移动设备、电信模型和CA之间安全分发。要访问云服务，移动用户必须通过CA注册到云上。注册成功后，TM为移动设备生成密码（PWD）以使用云资源。如公式9.3所示。

```
MD → CA: E_PKTM(MUI, Num, TK), U_N, S_SKMU(MUI, Num), H(MUI, Num) (9.3)
```

其中
- MUI 表示移动用户的姓名
- Num 表示移动用户的编号
- TK 是 Num 和云 PWD 随机值的组合
- U_N 是为身份验证生成的随机数
- H 是标准哈希函数，EPKTM 表示使用 TM 的 PK 的加密函数
- S_SKMU 使用加密函数对传递的值和移动设备的 SK 为移动用户生成签名

当消息在 CA 接收时，它使用接收到的签名对用户进行身份验证。如果用户是有效的，则将以下消息发送到 TM，如公式9.4所示。

```
CA → TM: E_PKTM(MUI, Num, TK), U_N, S_SKCA(H(MUI, Num)) (9.4)
```

TM 使用 S_SKCA 密钥对 CA 进行身份验证。如果 CA 通过身份验证，TM 注册移动用户并将移动用户的信息保存在本地数据库中。该数据用于未来验证。TM 为移动设备生成 PWD，并使用移动设备的 PK 对其加密以实现安全传输。PWD 再次使用 TK 加密，以确保只有授权用户在接收时才能解密。TM 通过 CA 将安全信息转发到移动设备，如公式9.5和9.6所示。

```
TM → CA: E_PKMU(MUI, Num, U_N, E_TK(PWD)) (9.5)
```

```
CA → MD: E_PKMU(MUI, Num, U_N, E_TK(PWD)) (9.6)
```

现在，移动设备使用 SEK 加密文件，并将文件连同 PWD、MU 和 S_SKMU 一起上传到云上，如公式9.7所示。

```
MD → C: PWD, MU, E_SEK(Data), S_SKMU(H(MUI || SV || E_SEK(Data))) (9.7)
```

其中 SV 表示由移动设备生成的秘密值，MD、CA 和 TM 都知道。要将文件上传到云，MD 必须发送 PWD、MU 和 H(MUI||SV)。云使用 MU 和 SV 重新生成哈希值，然后将结果与接收到的签名进行比较以进行身份验证。然后，云连同签名将加密文件发送到 MD，如公式9.8所示。

```
C → MD: E_SEK(Data), H(E_SEK(Data)) || SV (9.8)
```

移动设备接收签名并使用 SEK 解密文件。

安全数据处理通过信任管理和私有数据隔离实现。在此模型中，基于身份的密码学和基于属性的数据访问控制用于信任管理[17]。它借助多租户安全数据管理和信任管理以及扩展半影像（ESSI）基础的数据处理模型，确保移动设备的安全性和隐私性。该架构由三个域组成：云公共服务和存储域、云可信域、云移动和感知域。云服务和存储域提供 SaaS，而云可信域管理证书分发、密钥分发和身份管理。在基于属性的身份管理中，使用公开的属性来生成私钥以进行安全通信。此身份可用作签名以验证用户。ESSI 也称为在云可信域中运行的移动设备的克隆。ESSI 增加了移动设备的存储和处理能力。它还为设备的数据和信息提供安全性和隐私性。在云可信域中，借助分布式防火墙使用安全策略和规则，用于检查进出数据包中的恶意软件。

数据管理系统分为两组：关键数据和普通数据。关键数据使用用户生成的密钥加密，而普通数据使用云生成的密钥加密。ESSI 接收的传入数据被分类为普通或关键。如果数据被识别为关键数据，则它们将通过加密、解密和验证（EDV）模块，并存储在 ESSI 的安全存储中。掩码程序根据用户偏好保护数据的隐私性。这提供了可扩展性、关键数据保护、计算分布和对单点故障的抵抗力。

#### 表 9.4 不同数据安全方案的比较

| 加密方案/方法/原理 | 安全特性 | | | 其他特性 | 缺点 |
| :--- | :---: | :---: | :---: | :--- | :--- |
| | 完整性 | 机密性 | 身份验证 | | |
| 增量密码学 (MAC) [15] | 是 | 否 | 否 | 能源高效 | 单点故障，可扩展性较差 |
| 标准哈希函数，数字签名 [16] | 是 | 是 | 是 | 简单易实现 | 能源效率较低且可扩展性较差 |
| 基于属性的加密和基于身份的密码学 [17] | 否 | 是 | 是 | 抵抗单点故障，可扩展，能源高效 | 如果 ESSI 以某种方式被攻击和操纵，移动设备将被注册 |

在[18-24]中，讨论了在考虑移动设备资源限制的情况下，将移动设备数据安全存储到云端。移动设备创建文件并对其进行处理，最后将其上传到单个云或多个云。提出了三种方案来实现移动设备数据的安全性：基于加密的方案（EnS）、基于代码的方案（CoS）和基于共享的方案（SHS）[18]。移动设备与云之间的链路使用 SSL、IPsec 等媒体访问协议进行保护。该框架提供数据机密性和数据完整性。这三种方案各自处理向云端安全上传数据以及从云端安全下载数据到移动设备。

用户必须拥有密码、加密密钥（EK）和集成密钥（IK）才能上传和下载文件，如公式9.9和9.10所示：

```
EK = H(PWD || FN || FS) (9.9)
```

```
IK = H(FN || PWD || FS) (9.10)
```

在 EnS 中，使用 EK 加密文件 F 并生成 F'，并使用哈希函数对 IK 和文件生成消息认证码（MAC）以进行完整性检查，如公式9.11和9.12所示。

```
F' = E(F, EK) (9.11)
```

```
MAC = H(F, IK) (9.12)
```

移动设备（MD）发送加密文件 F' 与文件名（FN）哈希值的串联，并将其发送到云存储（CS），如公式9.13所示：

```
F' || H(FN) || MAC (9.13)
```

MD 仅存储 FN 并删除 EK 和 IK。

要下载文件，MD 发送 FN 的哈希值，CS 使用 FN 搜索文件并将相应文件发送到 MD。需要 PWD 来获取 EK、IK 并解密 F' 以得到 F，如公式9.14所示：

```
F = D(F', EK) (9.14)
```

MD 使用 IK 生成解密文件 F 的 MAC 以检查完整性。

一种增量密码学方案是对现有方案[18]的改进，即基于加密的方案、基于编码的方案和基于共享的方案。该方案在移动设备资源利用方面改进了块插入、删除和修改操作[19]。该方案在初始阶段也需要相当多的能量，但从周转时间角度改进了文件修改。

在此方案中，文件被分为 d 个 n 位的块；因此，FS 满足公式9.15：

```
FS % d = 0 (9.15)
```

每个文件分别编码，最后通过执行串联操作生成加密文件（EF），如公式9.16和9.17所示：

```
C_j = E_{EK}(F_j) (9.16)
```



其中 $1 \le j \le d$

$EF = C_1 || C_2 || C_3 || ..... || C_d$ (9.17)

每个块都生成一个MAC，最终MAC通过所有MAC的串联生成，如方程9.18和9.19所示：

$MAC_{Fj} = HMAC_{ik}(F_j)$ (9.18)

$MAC = HMAC_{ik}(MAC_{F1} || MAC_{F2} || ..... || MAC_{Fd})$ (9.19)

MD仅保留FN和d，同时将H(FN)、块MAC和最终MAC上传到云端。MD删除原始文件、IK和EK。

要下载文件F，MD将H(FN)发送到云端，云端搜索FN并将文件F发送给MD。MD将F分成d个块，每个块使用EK解密。最后，每个解密后的块被串联生成F，如方程9.20和9.21所示：

$F_j = DEK_j(C_j), 1 \le j \le d$ (9.20)

$F = F_1 || F_2 || ..... || F_d$ (9.21)

完整性验证通过比较使用解密后的F计算的新MAC和云端发送的旧MAC来完成。

其他两种（即基于编码和基于共享）方案的增量版本以相同的方式工作，以生成块MAC和最终MAC。ENs、CoS和ShS的增量版本由于额外的MAC和最终MAC生成而消耗更多资源。但在执行块插入、删除和修改时，总周转时间会平衡这种额外的计算。

在Ren等人[18]中，建议在MD和云存储之间传输数据时进行一些修改。攻击者还可能监控链接并恢复文件。MD也无法保证数据在云端的安全存储。因此，方案易受中间人攻击。

所有三种方案，即ENs、CoS和ShS，在安全性方面都有所改进，并被称为安全加密协议（SENp）、安全编码协议（SCoP）和安全共享协议（SSHp）[20]。在SSHp中，MD生成一个与文件F大小相等的文件A，以参与异或运算以保护数据隐私。数字签名和公钥加密用于数据完整性。云端将确认信息发送回MD以确认安全存储。使用随机数N进行确认。

MD将文件F、MAC、数字签名和N上传到云端，如方程9.22所示：

$F'[j] || \{H(H(FN+j) || MAC || HF[j])\}_{PR_{MD}}^{PU_{CS}}$ (9.22)

其中PR是私钥，PU是MD和CS的公钥。CS从数字签名中计算N，并使用其私钥和MD的公钥将其发送回MD，如方程9.23所示：

$\{N\}_{PR_{CS}}^{PU_{MD}}$ (9.23)

MD使用其私钥解密，并将接收到的N值与存储的N值进行比较。如果N值相等，则验证数据的安全存储。

其他两种方案遵循使用SCoP方案上传数据的相同过程；从MD到云端由方程9.24给出：

$F'[j] || \{(H(FN + j)) || MAC || H(F'[j]) || N\}_{PR_{MD}}^{PU_{CS}}$ (9.24)

通过SENp方案从MD到云端上传数据由方程9.25给出：

$F' || \{(H(FN)) || MAC || H(F') || N\}_{PR_{MD}}^{PU_{CS}}$ (9.25)

下载以与Zhou等人和Shin等人[21,22]分别讨论的相同方式进行。

一个以云中基于信任的安全管理中外包数据为核心思想的方案，同时提供数据机密性和细粒度访问控制。该框架使用基于身份的代理再加密（PRE）技术为移动云提供安全性[23]。该机制保护数据免受不受信任云的威胁，因为数据已加密，同时也提供云存储的优势。完整性基于MAC和公开签名方案实现。它包含三个实体：数据所有者、数据服务器和数据共享者，如图9.10所示。

![](img/d3b5170e189cada47beca3ef7379bd74_257_0.png)

数据所有者和数据共享者使用移动设备通过互联网访问云服务。数据所有者在云服务器上转发加密数据，并允许授权的数据共享者访问数据和解密文件。在这个协议中，每个用户都有其唯一的身份和密钥。云存储数据，这些数据被委托到使用数据所有者ID加密的密文到请求者ID。

Shin等人[22]提出了一种用于所有加密密钥和合法用户之间密钥共享的可信平台模块（TPM），用于数据保护。TPM功能在ARM TrustZone的安全域中开发，因为大多数基于ARM的移动设备不配备TPM芯片。该DFCloud框架定义了基于TPM的安全通道建立、基于TPM的密钥管理、远程客户端证明以及跨多个用户/设备的安全密钥共享协议。在这个方案中，使用客户端和服务器端加密。SSL用于保护客户端和服务器之间的数据传输。DFCloud架构由三个组件组成：客户端、DFCloud服务器和商品云存储服务，如图9.11所示。使用TPM模拟器代替硬件TPM，并提供与硬件组件相同的安全性。客户端安全侧的云存储服务由三个子组件组成以维护安全性。它们是证明组件、密钥管理组件和文件处理程序。TrustZone监视器在安全世界和正常世界之间提供上下文切换。服务器在客户端和云存储之间充当代理。它包含一个文件元数据存储，其中包含所有者信息和数据块位置，并使用元数据存储提供文件上传和下载服务。

![](img/d3b5170e189cada47beca3ef7379bd74_258_0.png)

设备A和设备B。在密钥共享中，服务器将随机数值分发给A和B。在这里，使用非对称加密在设备A的TPM与设备B的TPM之间共享密钥。A使用B的公钥加密密钥EKA并将其发送给B。然后，B使用其私钥解密它。密封密钥随后存储在持久存储中。

数据上传和下载通过客户端的文件资源管理器和服务器端的云服务管理器进行。文件处理程序使用密钥执行加密或解密。然后文件处理程序将文件复制到本地存储，并在文件资源管理器和云服务管理器之间建立下载会话。文件资源管理器向服务器发送下载请求，云服务管理器搜索存储的文件元数据。在存储中搜索后，服务器将云存储位置发送给文件资源管理器。加密数据随后使用密钥解密并本地存储。上传是下载的逆过程。

文件性能评估基于三个类别进行：无加密、正常世界中的加密和安全世界中的加密。图9.12a显示文件上传时间，而图9.12b显示不同大小的文件下载时间。安全世界一次只能对512字节进行加密操作。

![](img/d3b5170e189cada47beca3ef7379bd74_259_0.png)

![](img/d3b5170e189cada47beca3ef7379bd74_259_1.png)

图9.12 文件上传/下载性能。(a) 文件上传。(b) 文件下载。

由于安全世界和正常世界之间的上下文切换，时间随文件大小的增加而增加。随文件大小的增加，加密操作也会导致时间增加。

### 9.3.4 数字版权管理

电子书、图片、音频、视频等数字内容现在存储在云端。移动用户可以使用互联网从云服务器访问这些内容。这些数字内容可能被盗版和非法分发。数字版权管理通过规范内容使用来检查这种滥用。DRM系统只允许持有许可证的授权用户访问此类内容。

#### 9.3.4.1 现有DRM方案

面向移动云环境的基于云的SIM DRM（CS-DRM）方案有四个主要实体：SIM卡、DRM代理、自定义播放器和CS-DRM兼容浏览器[24]，如图9.13所示。

SIM卡用于提供订户身份、在云客户端之间进行身份验证，以及验证许可证的完整性。DRM代理用于在云客户端之间通信并实现逻辑规则。自定义播放器用于

![](img/d3b5170e189cada47beca3ef7379bd74_260_0.png)

图9.13 数字版权管理架构。




播放无法非法分发的数字内容。CS-DRM 浏览器用于浏览后端网站，并根据响应或事件通知 DRM 代理下一步操作。该方案包含五个阶段：准备、权限管理、许可获取、播放和下载/上传。准备阶段初始化后端，生成对称加密密钥，将内容 ID 传输到许可服务器，等等。权限管理阶段定制数字内容，而许可获取阶段从许可服务器获取该数字内容的许可。获取数字内容许可后，用户解密内容进行播放。在下载阶段，用户可以更换设备并将许可下载到新设备上以享受数字内容。上传阶段用于保证数字内容的完整性。还讨论了名为 phosphorus 的 CS-DRM 方案的实现，表明该方案高效、安全且实用。

### 9.3.5 入侵检测

移动设备现在被称为智能手机，因为它们不仅用于电话通话，还用于浏览、阅读新闻、观看视频以及执行 PC 可完成的许多其他任务。随着智能手机软件复杂性的增加，漏洞和漏洞利用的数量也有所增加。智能手机使用与 PC 相同的软件架构，并受到同一类病毒、蠕虫、恶意软件和特洛伊木马的攻击。这些恶意程序通过非官方存储库进入智能手机并执行恶意活动。被攻破的设备可以发送用户的私人数据和通话记录、高级短信、金融交易、位置等信息。为了防止这些攻击，最好的方法是在智能手机上安装 AVG-Mobilation、Kaspersky 或 Avast 等防病毒软件以进行入侵检测。

#### 9.3.5.1 入侵检测的缺点

入侵检测存在许多缺点，例如存储需求、对更大 CPU 的需求以及电池消耗。由于防病毒软件基于加载需要存储空间的签名，并且在移动设备上运行，它们会消耗大量 CPU 和电池电量。智能手机资源有限，因此此类解决方案对这些设备来说效率不高。因此，研究人员提出了一些轻量级入侵检测方案，这些方案基于移动设备与云计算的集成。

#### 9.3.5.2 现有的入侵检测方案

用于在移动设备中检测恶意软件的方法有两种。第一种是静态方法，它使用安装在智能手机上的防病毒软件，利用恶意软件数据库的签名查找可疑模式。第二种是动态方法，它涉及基于行为的检测，并在受控且隔离的环境中运行以检测任何恶意代码。在本章中，我们主要讨论使用云服务器对移动设备进行入侵检测的动态方法。

##### 9.3.5.2.1 Crowdroid

Crowdroid 是一种用于 Android 手机的基于行为的恶意软件检测方案，它是一个轻量级客户端应用程序，从 Google 商店下载并安装在设备上 [25]。Crowdroid 用于将所有预处理的系统调用发送到中央服务器。数据获取、数据操作以及恶意软件分析和检测是该架构的三个组成部分。数据操作器解析接收到的数据，并为每个交互创建一个系统调用向量；因此，根据其行为准备一个数据集。然后对这些数据集进行聚类，借助基于行为的恶意软件检测服务器来确定良性应用程序或恶意软件应用程序。实验表明，对结果进行聚类可以成功检测自编和真实的恶意软件。完整架构如图 9.14 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_262_0.png)

图 9.14 Crowdroid 架构。

[26] 提出了一种恶意软件检测方案，该方案使用在移动设备上运行的轻量级主机代理和在云上运行、从代理接收文件进行检测的非设备网络服务。主机代理拦截文件，将其重定向到处理程序例程，并通过对文件进行哈希生成唯一 ID。然后将此 ID 与缓存的 ID 进行比较，如果 ID 不存在，则将其发送到云端进行分析。网络服务接收主机代理发送的文件，并确定该文件是否为恶意文件。网络服务由在云服务器虚拟机上并行运行的多个防病毒引擎组成。该方案提供 SMS 垃圾邮件过滤、网络钓鱼检测和集中式黑名单，以保障移动设备的安全。

##### 9.3.5.2.2 Paranoid Android

Paranoid Android (PA) 是一种多功能安全方案，为智能手机提供广泛的安全措施 [27]。还实现了一个原型。称为 PA 的入侵检测方案具有可扩展性和灵活性。在此方案中，手机的同步副本在云安全服务器上运行。手机上的跟踪器主要利用系统调用记录内核和用户空间之间的数据，并在副本上重放。完整架构如图 9.15 所示。

##### 9.3.5.2.2.1 架构

- 跟踪器记录准确重放其执行所需的所有信息。
- 重放器接收跟踪并在模拟器中忠实重放执行。
- 代理拦截并暂时存储入站流量，重放器可以访问代理以检索重放所需的数据。

记录的信息通过代理服务器传输到副本。云端在并发副本上重放跟踪器信息，如果检测到攻击，PA 需要警告用户威胁。当用户收到攻击通知时，它将启动使用副本中存储的数据的恢复过程，并将设备恢复到安全或干净的状态。

![](img/d3b5170e189cada47beca3ef7379bd74_263_0.png)

[28] 提出了一种基于云的智能手机入侵检测系统，其中响应引擎持续对智能手机进行深入和取证分析，以检测任何不当行为。如果检测到任何不当行为，响应引擎将采取适当措施。在此方案中，智能手机必须向入侵检测系统注册。注册后，智能手机必须提供设备信息，例如公司名称、型号、操作系统、软件应用程序等。模拟器在接收到设备的所有信息后，在云端创建同一部智能手机的副本。云端提供一个轻量级客户端代理，安装在设备上用于代理设置。代理服务器复制入站和出站流量。然后将数据提供给模拟平台进行检测。客户端代理收集设备的所有输入和感知数据，将其发送到模拟副本，并等待回复。当检测到任何不当行为时，客户端会收到通知，并采取适当措施将系统恢复到正常状态。在此方案中，为 Linux 内核的入侵分析引擎准备了一个协议，该协议使用两种信息源，即一组入侵检测系统和系统调用表。

##### 9.3.5.2.3 Secloud

Zonouz 等人 [29] 扩展了 Houmansadr 等人 [28] 的工作，并提出并实现了一个名为 Secloud 的原型，作为 Android 智能手机的综合安全解决方案。Secloud 是一种强大的入侵检测方案，利用云保护智能手机。Secloud 占用移动设备更少的资源，并为智能手机提供实时安全即服务，如图 9.16 所示。Secloud 与实际设备保持同步，如果检测到任何入侵，模拟副本会发送通知以采取适当措施应对威胁。Secloud 的实际部署通过对文件夹进行哈希处理来关注文件一致性，并且只发送设备上不存在的哈希值以节省资源。用户隐私、加密和替代通知方式被用于使系统健壮。Secloud 使用加密方法对凭证数据进行加密并发送到副本，在那里对这些数据进行解密和分析。实验表明，Secloud 能够准确检测已知和未知威胁。它在 CPU 和内存利用方面也很高效。

表 9.5 按入侵检测类型、平台、原型和功能比较了不同的现有入侵检测方案。

![](img/d3b5170e189cada47beca3ef7379bd74_264_0.png)

图 9.16 用于入侵检测的 Secloud 架构。




#### TABLE 9.5
不同入侵检测系统的比较

| 作者 | 入侵检测方法 | 平台 | 原型 | 其他特性 |
| :--- | :--- | :--- | :--- | :--- |
| Burguera et al. [25] | 动态 | Android OS | Crowdroid | 轻量级，可扩展 |
| Oberheide et al. [26] | 动态 | Android OS | CloudAV（移动版） | 复杂度低，节能，可扩展 |
| Portokalidis et al. [27] | 动态 | Android OS | Paranoid Android | 高度可扩展且灵活，节能 |
| Houmansadr et al. [28] | 动态 | Android OS | 具有最小功能的 Secloud | 节能，可扩展 |
| Zonouz et al. [29] | 动态 | Android OS | 具有全功能的 Secloud | 功能强大，节能，安全 |

## 9.4 结论

云计算是无线网络的一个新兴领域，将其与手持设备相结合解决了存储、电池电量和计算过程等众多问题，但也在云端和设备中引发了许多安全威胁。这些威胁大多是移动设备威胁、通信威胁和云环境威胁的组合。本章解释了与移动云计算安全问题相关的不同类型的框架。这些问题涉及确保从移动设备卸载到云端的数据和应用程序的隐私、身份验证、安全性、信任等。还讨论了移动用户如何向云端进行身份验证、如何实现基于位置的服务隐私，以及如何实现实时入侵检测。使用了不同的比较表来分析所提方案的特点和缺点。观察到，由于移动设备的资源限制，大多数框架将处理器密集型计算作业卸载到云端。需要处理的新安全威胁是由于运行在同一物理服务器上的各种虚拟机实例之间缺乏隔离而引起的。为了在 MCC 环境中提供安全性，云提供商应确保数据安全、网络安全、数据本地性、数据完整性、应用程序安全、数据隔离、数据访问、数据泄露问题以及各种其他因素。

## 问题

- 1. 评论移动云计算的安全性和隐私性。
- 2. 绘制并解释移动云计算的安全模型。
- 3. 比较 MCC 中使用的不同入侵检测系统。
- 4. 移动云计算环境中有哪些安全问题？
- 5. 什么是 MCC 中的数字版权管理？
- 6. 缓解与移动设备相关的安全问题的方法有哪些？

## 参考文献

- 1. H. T. Dinh, C. Lee, D. Niyato, and P. Wang, 移动云计算调查：架构、应用和方法, Wireless Communications and Mobile Computing, 13(18), 1587–1611, 2013.
- 2. A. N. Khan, M. L. M. Kiah, S. U. Khan, and S. A. Madani, 迈向安全移动云计算：一项调查, Future Generation Computer Systems, 29(5), 1278–1299, 2013.
- 3. X. Lin, 基于云的移动安全调查及改进新框架, in IEEE International Conference on Information and Automation, Shenzhen, China, pp. 710–715, 2011.
- 4. F. S. Gharehchopogh, R. Rezaei, and I. Maleki, 移动云计算：威胁减少的安全挑战, International Journal of Scientific and Engineering Research, 4(3), 8–14, 2013.
- 5. S. K. V. Ko, J. H. Lee, and S. W. Kim, 移动云计算安全注意事项, Journal of Security Engineering, 9(2), 143–150, 2012.
- 6. S. Hui, Z. Liu, J. Wan, and K. Zhou, 移动云计算中的安全与隐私, in Ninth International Wireless Communications and Mobile Computing Conference, Sardinia, Italy, pp. 655–659, 2013.
- 7. M. S. Morshed, M. M. Islam, M. K. Huq, M. S. Hossain, and M. A. Basher, 将无线手持设备与云架构集成：安全与隐私问题, in International Conference on Parallel, Grid, Cloud and Internet Computing, Barcelona, Spain, pp. 83–88, 2011.
- 8. S. Resnody, K. Boudiaud, M. Kamel, Y. Bertrand, and M. Riveill, 提供不可否认性安全属性的 HTTPS 替代版本：用于移动环境中安全交易的灵活组件化方法, in Wireless Communications and Mobile Computing Conference (IWCMC), 2014 International, August, Nicosia, Cyprus, pp. 536–541, 2014.
- 9. C. Kilinc, T. Both, and K. Andersson, WallDroid：面向 Android OS 的云辅助虚拟化应用特定防火墙, in IEEE 11th International Conference on Trust, Security and Privacy in Computing and Communications, Liverpool, England, pp. 877–883, 2012.
- 10. L. Xu, L. Lu, V. Nagarajan, D. Huang, and W. T. Tsai, 移动云计算的安全 Web 转发服务, in IEEE Seventh International Symposium on Service Oriented System Engineering, Redwood City, CA, pp. 584–593, 2013.
- 11. D. Popa, M. Creme, M. Borda, and K. Boudiaud, 移动云应用的安全框架, in 11th RoEduNet International Conference, Sinaia, Romania, pp. 1–4, 2013.
- 12. R. Chow, M. Jakobsson, R. Masuoka, J. Molina, Y. Niu, E. Shi, and Z. Song, 云中的身份验证：框架及其在移动用户中的应用, in Proceedings of the ACM Workshop on Cloud Computing Security Workshop, New York, pp. 1–6, 2010.
- 13. S. Grzonkowski, P. M. Corcoran, and T. Coughlin, 下一代移动和 CE 云服务身份验证协议安全分析, in IEEE International Conference on Consumer Electronics-Berlin, Germany, pp. 83–87, 2011.
- 14. K. Zhao, H. Jin, D. Zou, G. Chen, and W. Dai, 在移动云计算中部署生物特征加密的可行性, in Eighth China Grid Annual Conference, Changchun, China, pp. 28–33, 2013.
- 15. W. Hani, A. Kayssi, and A. Chehab, 移动云计算中用于保护存储的节能增量完整性, in International Conference on Energy Aware Computing, Cairo, Egypt, pp. 1–2, 2010.
- 16. S. C. Hsueh, J. Y. Lin, and M. Y. Lin, 智能手机便捷数据归档的安全云存储, in IEEE 15th International Symposium on Consumer Electronics, Singapore, pp. 156–161, 2011.
- 17. D. Huang, Z. Zhou, L. Xu, T. Xing, and Y. Zhong, 移动云计算的安全数据处理框架, in IEEE Conference on Computer Communications Workshops, Shanghai, China, pp. 614–618, 2011.
- 18. W. Ren, L. Yu, R. Gao, and F. Xiong, 移动云计算中具有分布式安全可访问性的轻量级且抗妥协存储外包, Tsinghua Science and Technology, 16(5), 520–528, 2011.
- 19. A. N. Khan, M. M. Kiah, S. U. Khan, S. A. Madani, and A. R. Khan, 移动云计算环境中安全方案的增量密码学研究, in IEEE Symposium on Wireless Technology and Applications, Kuching, Malaysia, pp. 62–67, 2013.
- 20. X. Liu, R. Jiang, and H. Kong, SSOP：移动云计算中的安全存储外包协议, in IEEE 14th International Conference on Communication Technology, Chengdu, China, pp. 678–683, 2012.
- 21. Z. Zhou and D. Huang, 移动云计算的高效安全数据存储操作, in Proceedings of the Eighth International Conference on Network and Service Management, Lexington, Austria, pp. 37–45, 2012.
- 22. J. Shin, Y. Kim, W. Park, and C. Park, DFCloud：基于 TPM 的移动设备云存储安全数据访问控制方法, in IEEE Fourth International Conference on Cloud Computing Technology and Science, Taipei, China, pp. 551–556, 2012.
- 23. W. Jia, H. Zhu, Z. Cao, L. Wei, and X. Lin, SDSM：移动云计算中的安全数据服务机制, in IEEE Conference on Computer Communications Workshops, Shanghai, China, pp. 1060–1065, 2011.
- 24. C. Wang, Q. Poung, Z. Liu, and J. Wang, CS-DRM：面向移动互联网的基于云的 SIM DRM 方案, EURASIP Journal on Wireless Communications and Networking, 14, 1–19, 2011.
- 25. I. Burguera, U. Zurutuza, and S. Nadjm-Tehrani, Crowdroid：面向 Android 的基于行为的恶意软件检测系统, in Proceedings of the First ACM Workshop on Security and Privacy in Smartphones and Mobile Devices, New York, pp. 15–26, 2011.
- 26. J. Oberheide, K. Veeraraghavan, E. Cooke, J. Flinn, and F. Jahanian, 移动设备的虚拟化云内安全服务, in Proceedings of the First Workshop on Virtualization in Mobile Computing, New York, pp. 31–35, 2008.
- 27. G. Portokalidis, P. Homburg, K. Anagnostakis, and H. Bos, Paranoid Android：智能手机的多功能保护, in Proceedings of the 26th Annual Computer Security Applications Conference, New York, pp. 347–356, 2010.
- 28. A. Houmansadr, S. A. Zonouz, and R. Berthier, 面向移动电话的基于云的入侵检测与响应系统, in IEEE/IFIP 41st International Conference on Dependable Systems and Networks Workshops, Hong Kong, China, pp. 31–32, 2011.
- 29. S. Zonouz, A. Houmansadr, R. Berthier, N. Borisov, and W. Sanders, Secloud：面向智能手机的基于云的综合轻量级安全解决方案, Computers and Security, 37, 215–227, 2013.





# 10 移动云计算中的信任

![](img/d3b5170e189cada47beca3ef7379bd74_269_0.png)

摘要 对象的信任是指其良好性、诚实性、可靠性和忠实性。信任是指系统按照我们的预期运行。在移动云计算中，信任是一个至关重要的参数，因为在这种情况下，个人数据存储和数据处理在远程云中进行。在本章中，我们讨论了移动云计算中不同类型的信任。我们还讨论了如何通过移除恶意用户来提高整个系统的信任度。

关键词：云，移动云计算，信任，QoS。

## 10.1 引言

云计算是一种新兴的计算范式。它在IT预算中提供了显著的成本节约。根据美国国家标准与技术研究院[1]，云计算是一种模型，用于实现对可配置计算资源共享池（例如，网络、服务器、存储、应用程序和服务）的便捷、按需网络访问，这些资源可以快速配置和释放，只需最小的管理努力或与服务提供商的交互。

云计算具有低投资、易维护、灵活性、快速部署、可靠服务、可用性、可扩展性、按使用付费模型、弹性、广泛网络平台和多租户等优良特性。云服务模型有三种：软件即服务（SaaS）、平台即服务（PaaS）和基础设施即服务（IaaS）。

移动云计算（MCC）是云计算与移动设备和移动网络的集成。因此，MCC在云计算之上提供了移动性。它通过移动设备使用云计算技术。基本上，MCC是指一种基础架构，其中数据存储和数据处理操作都在移动设备之外、在云服务器中进行。尽管云计算和MCC看起来非常有吸引力，但在大多数地方仍然不受欢迎。其主要原因之一是信任问题。信任是云计算、MCC、传感器网络、MANET和电子商务相关领域中的一项挑战。

根据词典，信任是指对某人或某事的可靠性、良好性、诚实性、有效性、忠实性或能力的坚定信念。信任提供了对预期会按承诺行为或交付的事物的信心和依赖。我们信任我们非常了解且行为符合我们预期的系统。如果系统提供的服务信息不足且与之合作不安全，我们就会较少信任它。

信任问题是云计算发展的最大障碍之一。2010年，富士通研究所在一项调查中发现，88%的潜在云消费者担心其数据的安全性[2]。云消费者始终担心谁可以访问云服务器中的他们的数据。他们要求更多地了解后端物理服务器上发生的情况。此类调查表明，从业者和研究人员迅速消除信任障碍的紧迫性。云服务提供商（CSP）与云消费者之间的可信度对于MCC的广泛接受至关重要。CSP必须评估和鼓励可信客户，并从系统中移除恶意客户。这将使他们能够提供可靠和有效的服务。云消费者也应遵循可信的CSP并避免不道德的CSP。为了赢得消费者信任，CSP必须提供更好的透明度、更多的消费者对数据和流程的控制，以及明确说明的安全条款。CSP与云消费者之间必须建立可信的关系，才能有效地在全球部署MCC。如果移动用户不信任CSP并远离云计算服务，整个MCC技术将变得毫无用处。

## 10.2 信任属性

信任的一些重要属性如下[3, 4]：

- 信任是领域特定的。它在不同的应用领域具有不同的属性。因此，信任的含义应局限于少数特定领域。
- 在数学意义上，信任不是对称的。如果实体X信任实体Y，并不意味着实体Y也会信任实体X。
- 信任不是传递的。这意味着，如果实体X信任实体Y，且实体Y信任实体Z，并不能保证实体X信任实体Z。
- 信任可能会动态变化。例如，云消费者对特定CSP的信任程度会随着CSP的性能和服务质量的变化而动态调整。
- 信任是关于实体的概率值，通常在0到1之间的实数范围内。在初始条件下，信任值为0.5。
- 信任是多维的。例如，当我们计算电子商务中交易实体的信任值时，信任值可能使用产品质量、产品价格、产品交付速度等信任属性来评估。
- 信任是对某个实体的个人信念。不同的人可能来自不同的背景，他们可能有不同的标准来判断单个实体。因此，对同一系统或实体的信任程度可能因人而异。

## 10.3 信任组件

我们可以将信任的组件分为以下几类，如图10.1所示[2]。

### 10.3.1 安全性

安全性使得未经授权的人员或黑客难以或不经济地访问机密信息或资源。一个示例是加密技术。

### 10.3.2 隐私性

隐私是每个人的基本权利。隐私技术保护个人数据免受泄露或暴露。

![](img/d3b5170e189cada47beca3ef7379bd74_272_0.png)

图10.1 信任组件。

### 10.3.3 可审计性

可审计性是评估组织、系统、流程、项目或产品的能力。审计是指为特定目的对系统或企业的操作、声明、数据、记录和绩效进行系统性检查[5]。在审计过程中，审计员收集证据、评估证据并做出判断，通过审计报告传达。审计由独立机构进行。

### 10.3.4 可追责性

可追责性保证个人、系统或流程执行的所有操作都可以唯一标识，并且保留到作者和操作的痕迹[6]。它也称为可追溯性。

## 10.4 信任类型

广义上，信任有三种类型[7]：直接信任、间接信任和混合信任。

### 10.4.1 直接信任

如果一个实体通过直接关联或直接通信信任另一个实体，这种信任称为直接信任。在图10.2中，实体X和Y处于直接交互状态。

![](img/d3b5170e189cada47beca3ef7379bd74_273_0.png)

图10.2 直接信任。

### 10.4.2 间接信任

一个实体可以根据他人的推荐间接信任另一个实体。如果两个实体没有直接关联，并且通过第三个实体相互了解，则可能发生这种信任。当两个实体没有先前交互时，需要间接信任。因此，信任值将基于观察和推荐来计算。在图10.3中，节点Z基于可信实体X的推荐对Y具有间接信任。

### 10.4.3 混合信任

混合信任基于直接经验和推荐信息计算，如图10.4所示。在这里，实体Z直接信任Y和X。此外，X可能已向Z推荐信任Y。因此，Z也可能间接信任Y。最终，我们可以说Z对Y具有混合信任。

![](img/d3b5170e189cada47beca3ef7379bd74_273_1.png)

图10.3 基于推荐的间接信任。

![](img/d3b5170e189cada47beca3ef7379bd74_273_2.png)

图10.4 从Z到Y的混合信任。





## 10.5 信任问题

信任难以建立。一个错误就可能毁掉多年的可信度。声誉和品牌形象都是信任的重要参数。一般来说，安全性和密码学的级别会提高通信系统的可信度。以下是与信任相关的问题 [8]。

### 10.5.1 薄弱的信任链

在 CSP 和客户之间可能存在分包商。这些分包商对于快速向客户交付服务是必需的。他们甚至可能再分包给其他公司，而这些公司的身份、声誉和可信度并不总是可以核查的。原因可能是截止日期或时间边界。然而，通过这一分包商链条，可能不会遵循适当和合法的协议。客户可能不知道所有的分包商，甚至可能完全不了解服务链条。这会产生一个薄弱的信任链。

### 10.5.2 缺乏控制和可见性

客户不知道谁会处理他们的个人信息，以及他们的数据在云端是否会得到充分保护。这种缺乏控制和可见性会产生不信任，最终客户会让自己远离云领域，尤其是在涉及敏感信息时。

## 10.6 信任建立方式

一些方法有助于消费者识别可信或可靠的 CSP。我们可以将这些方法分类如下 [9]。

### 10.6.1 服务级别协议

服务级别协议（SLAs）是建立对 CSP 信任的一种方式。SLAs 说明了 CSP 究竟可以提供什么、功能是什么、应用了什么安全机制、哪些保证实际上得到了满足等。在 MCC 环境中，用户监控 SLA 的违规情况，并可以向 CSP 申请赔偿。不幸的是，SLAs 最近才被标准化，且距离实施还很遥远。CSP 利用这一情况。他们制定 SLA 的方式使得他们可以剥夺客户获得赔偿的机会。

### 10.6.2 审计

有许多审计标准可用，不同的 CSP 使用不同的审计标准，例如 FISMA、SAS70 II、ISO 27001 等。这使云消费者对其提供的服务有所保证。例如，审计 SAS 70 II 涵盖了系统的运行性能，并依赖于一组特定的目标。仅审计报告不足以消除用户的顾虑。此外，大多数 CSP 不希望分享他们的审计报告。这导致缺乏透明度。

### 10.6.3 测量与评级

最近，一个名为 Spot Cloud 的新云市场已经推出。它提供了一个平台，云消费者可以根据位置、质量和成本在潜在提供商之间进行选择。这支持云消费者识别可靠的 CSP。CSP 根据当前云消费者填写的问卷进行评级。有一项规定，将技术测量与消费者反馈相结合，以便在未来比较和评估 CSP 的可信度。

### 10.6.4 自我评估问卷

云安全联盟提供了一份问卷，用于确保 CSP 的安全功能，称为共识评估倡议问卷（CAIQ）[10,11]。CAIQ 提供了评估 CSP 在不同功能方面的能力和胜任力的方法，例如信息安全、治理和合规性。CAIQ 由 CSP 填写。它基本上是一组云消费者可能希望向 CSP 提出的问题。这些问题涉及 CSP 在其 IaaS、PaaS 和 SaaS 交付模型中的安全实现。然而，CAIQ 的评估策略尚未标准化。评估对于比较潜在的 CSP 是必要的，通过它我们可以确信 CSP 提供的服务符合行业公认的安全标准、法规和审计。

### 10.6.5 信任与声誉模型

第 10.6.1 节至 10.6.4 节中提到的方法耗时且繁琐。此外，这些趋势缺乏一种统一的方法，可以将所有这些标准结合并评估，以支持客户选择最有效和可靠的 CSP。为了帮助客户了解差异并选择最可信的 CSP，信任与声誉模型代表了一种有前途且必不可少的基础。这些模型有一些称为 QoS+ 参数的参数，以支持客户在实际与云提供商交互之前选择最合适的云提供商。这些参数应根据其重要性进行适当的测量和分析。

#### 10.6.5.1 信任与声誉模型的 QoS+ 参数

以下是信任与声誉模型中使用的标准参数 [9,12]：

- 服务级别协议：SLAs 是在 CSP 和云消费者之间签订的。
- 合规性或认证或证书：CSP 使用不同的审计标准来证明自己。
- 可移植性：可移植性是指在不同平台和操作系统上运行的能力。CSP 应该为所有平台提供服务。
- 地理位置：CSP 提供其数据中心地理位置的信息。
- 客户支持：通常，CSP 在 SLA 中提供有关客户支持的信息。
- 性能：关于云提供商的性能相关数据可以通过服务监控技术找到。性能包括可用性、弹性、延迟、带宽和可靠性。
- 联合身份管理：此类信息通过 SLAs 获得。
- 安全措施：云消费者始终担心其数据的安全性，CSP 应该提供相关信息。安全措施包括加密算法、密钥管理、物理安全支持、数据安全支持和网络安全。
- 用户反馈：用户反馈、推荐、公开可用的评论等在云市场中非常重要。关于 CSP 的反馈可以整体给出，也可以作为单个标准的基础。
- 服务部署和交付模型：CSP 使用的部署模型（例如私有云、公有云和混合云）和服务交付模型（例如 IaaS、PaaS、SaaS）也非常重要。

#### 10.6.5.2 有前途的信任与声誉模型

存在许多现有的信任与声誉模型。一些有前途的模型包括 eBay、RFNS、Beta Reputation、Tidal Trust、Buchegger's model、Epinions、Certain Trust、Hang's model、BNTM、Unitec、Abawajy's model、TESM、FIRE、Grid Eigen Trust、Eigen Trust、social REGRET 和 Billhardt's model [9]。

## 10.7 信任评估

信任模型主要关注信任表示、信任测量和信任评估。信任评估是信任模型的核心。信任可以通过以下各节描述的方式进行评估 [9]。

### 10.7.1 黑盒方法

在黑盒方法中，实体的可信度仅通过考虑观察到的输出来评估；不需要了解系统或服务的内部架构。例如，评估可以仅通过考虑用户反馈来进行。遵循此方法评估可信度的信任与声誉模型将 CSP 视为一个黑盒。

### 10.7.2 由内向外方法

在由内向外方法中，实体的可信度通过考虑系统的内部架构及其子系统的可信度来评估。

### 10.7.3 由外向内方法

由外向内方法结合了黑盒方法和由内向外方法。在此方法中，实体的可信度基于其组件内部架构的知识以及整体服务的观察行为来评估。

## 10.8 MCC 中信任各方面的详细研究

MCC 中信任的各个方面对 CSP、云消费者和其他相关实体至关重要。MCC 中的可信框架非常重要，因为它们构成了 MCC 安全和可信运行的基本基础。CSP 和云消费者都通过这些框架受益。已对这些进行了简要研究，并将在本节中讨论。

### 10.8.1 用户行为信任

云提供商向云用户提供服务。用户可能是合法的，也可能是恶意的。合法用户有兴趣使用 CSP 提供的服务完成工作。恶意用户（可能是竞争对手）总是试图损害 CSP。他们可能会运行占用最大资源的应用程序。恶意代码可能会干扰其他合法用户。因此，CSP 必须通过分析用户行为来评估用户的可信度。传统的用户识别和身份验证不够。用户行为信任评估使 CSP 能够更可靠地向合法用户提供服务。CSP 应该通过评估用户行为信任来消除其域中的恶意用户，以保障自身性能。用户行为信任的细节已由 Li-qin 等人 [13] 提供。

#### 10.8.1.1 用户行为信任的评估原则

用户行为信任的一些评估原则如下：

- 信任值随时间衰减。旧的或过时的用户行为记录或信任值在评估中具有自然递减的特性。
- 最近的行为在信任评估中起着重要作用。虽然异常行为对信任评估有很大影响，但常规行为的重要性较低。
- 用户行为信任评估基于用户大量的历史行为。
- 信任值应缓慢增加。如果我们向只访问过云几次的用户分配高信任值，风险很大。
- 在发现作弊行为时，降低信任值的重要性大于逐渐增加的信任值。这可以促使用户减少欺诈。

#### 10.8.1.2 用户行为信任的分解

用户行为信任可以细分为四类：

- 1. 合同行为子信任：合同行为子信任告诉我们用户行为是否符合 CSP 与云消费者之间的法律协议。设置代理服务器或过度下载可能不符合 SLA。
- 2. 安全行为子信任：安全行为子信任意味着用户是否有攻击 CSP 基础设施的倾向。攻击云资源或黑客攻击其他用户的信息属于此类。





- 3. 身份再认证子信任：身份再认证子信任是指对用户进行再次认证。用户可能使用移动设备来使用云资源，而这些资源容易丢失。如果设备丢失且CSP识别出某些异常活动（例如过度下载），那么对用户进行再次认证就是身份再认证子信任的核心主题。

- 4. 费用行为子信任：费用行为子信任是指用户是否以最优方式使用云资源。假设用户已完成工作但仍占用资源，这将导致其他用户拒绝服务。因此，CSP必须监控费用行为子信任并奖励优秀用户。

所有用户行为子信任均进一步划分为行为证据。图10.5展示了用户行为信任评估的层次结构。

![](img/d3b5170e189cada47beca3ef7379bd74_278_0.png)

图10.5 用户行为信任评估层次结构。

#### 10.8.1.3 行为信任证据的获取

可通过以下方法获取真实可靠的信任证据：

- 网络流量检测工具是一个不错的选择。
- 入侵检测系统可以获取诸如传输延迟、访问时间、缓冲区溢出率和操作失败时间等信任证据。
- 系统日志、应用程序日志、审计记录和网络管理日志等日志和审计痕迹是另一种选择。
- 数据收集工具提供实时流量监控。例如Cisco的Net Flow Monitor。
- Cisco Works Software是网络管理软件提供商之一。
- 使用专用硬件（如NetScout）可以直接提供证据。
- 防火墙、访问控制系统等安全产品会产生有价值的信息。

#### 10.8.1.4 用户行为信任评估方法

当用户访问云时，我们可以在分析访问模式后获得行为证据。信任评估是一个层次化过程，其中信任被细分为行为证据。评估过程中的主要难点是为评估层次结构的每个子部分分配权重。

##### 10.8.1.4.1 基于AHP的评估

基于层次分析法（AHP）的评估策略适用于每次访问。AHP简化了问题，并取决于评估者的知识和经验。

##### 10.8.1.4.2 基于FAHP的评估

AHP的结果是一个精确的实数，但在实际情况下，评估可能并非如此。因此，开发了一种基于模糊数的另一种评估方法，即模糊层次分析法（FAHP），它使评估结果更加真实。基于FAHP的评估策略同样适用于每次访问。

##### 10.8.1.4.3 基于FANP的评估

在AHP中，用户行为评估层次结构中的底层会影响上层，但反之则不然。在实际场景中，上层也可能影响底层。因此，我们使用另一种名为分析网络过程（ANP）的方法，该方法在很大程度上依赖于专家知识。因此，开发了一种名为模糊分析网络过程（FANP）的另一种评估方法，它结合了ANP和FAHP的优点。基于FANP的策略适用于每次访问。

##### 10.8.1.4.4 基于双滑动窗口的评估

基于双滑动窗口的评估策略适用于长时间访问。这里使用滑动窗口来评估行为信任。信任值主要与时间和窗口大小相关。在此过程中，原始证据被保留。当某个节点长时间不与其他节点交换信息时，其整体信任值会降低。在此方法中，最近和异常行为在评估中具有更大的重要性。

### 10.8.2 可信移动感知框架

可信移动感知框架非常重要。如今，智能手机内置了移动传感器。借助移动感知技术，可以随时随地获取智能手机用户的信息。传感器信息包括通话记录、运行中的应用、浏览历史记录、短信记录、电池状态、GPS、屏幕开/关状态、摄像头、基站、ID位置、WLAN、联系人、麦克风、蓝牙等。数据消费者需要所有这些信息来进行人类行为的统计分析。分析数据对于不同组织（例如卫生组织、保险公司等）开发新产品或创建人类行为模型是必要的。一些行为模式可能包括手机使用模式、呼叫模式、用户移动模式等。这些类型的统计分析在应用开发中是必需的，例如健康行为监测、未来活动预测、趋势预测、心理状态估计、异常检测以及通过行为建模进行身份验证。但是，获取用户数据会引发隐私问题。移动用户可能不愿意与可信或不可信的第三方（即数据消费者，负责实际数据分析）共享其全天个人数据。该框架已由Zhangy等人[14]详细讨论。

为了解决该框架中的隐私问题，移动传感器收集的数据直接发送到私有云。私有云部署在用户所在地，用户对云服务器拥有完全的物理控制权。因此，不存在隐私或数据被盗的问题。小部件可以在小部件市场中找到。小部件市场是存放所有数据小部件以供用户查看和安装的地方。在小部件市场发布小部件时，开发者必须说明，例如，“小部件将处理哪种数据”以及“小部件将向数据消费者传输哪部分数据”。智能手机用户在其私有云中安装小部件。这些小部件是数据提取应用程序。它们收集相关用户数据，执行数据分析，并将统计数据发送给数据消费者。数据消费者收集所有统计数据并创建报告或执行数据建模任务。

在此框架中，使用可信第三方对小部件进行认证，以便用户可以确信其活动。可信第三方负责维护市场并保持其可信性。图10.6展示了可信移动感知框架的架构。

### 10.8.3 基于移动代理的MCC可信基础设施

在云计算环境中，CSP和云消费者都应当可信。为了实现这一目标，需要一种基于移动代理的可信基础设施。Ramaswamy等人[15]详细描述了此类框架。

在此模型中，云经纪人（CB）维护云环境的可信性。CB是一个可信第三方。每个CSP都必须先向CB注册。CB会给CSP分配一个虚拟任务并调用一个移动代理。它根据代理的报告评估CSP的可信性。如果CSP表现良好，其信任指数将增加，否则将减少。存在一个阈值，超过该阈值后，CSP将被CB从云环境中移除。

![](img/d3b5170e189cada47beca3ef7379bd74_281_0.png)

图10.6 可信移动感知框架架构。

密钥提供者作为CB的一个子部分，为每个客户提供公钥-私钥组合。云消费者的请求首先发送到CB，然后由CB转发该请求。每次服务后，云消费者向CB返回一条闲聊消息。该消息包含用户体验，并被转发给所有云消费者。如果用户提供真实体验，CB会奖励云消费者，并相应提高其信任指数。如果恶意用户提供错误体验，他们将因信任指数降低而受到惩罚。如果信任指数低于某个值，云消费者将被移出环境。CB根据之前的经验区分错误和正确的消息。闲聊消息监控由CB的另一个移动代理执行。用户体验可以根据良好或不良体验为+1或-1。根据Ramaswamy等人[15]，CSP的信任值（TV）可按以下方式评估：

```
TV_{CSP} = e^{\frac{+1}{}} + \left( \frac{VM_l}{VM_r} + \sum_{i=1}^n U_i + \sum_{r=1}^m PN + PS \right) \quad (10.1)
```



第i个云消费者的TV可评估为

TVcc = e^t * (U_i * (PNS) + PC) (10.2)

其中
n 是已获服务的云消费者数量
m 是容忍阈值
U_i 是第i个客户的用户体验
VMI 是为某个任务启动的虚拟机数量
VMr 是某个任务所需的虚拟机数量

惩罚（PN）是由于恶意行为而给予的处罚，奖励（PS）是CB因可信行为而授予云服务提供商（CSP）的奖励总数。奖励点数（PPi）是CB授予第i个客户的可信度奖励，PNS是CB授予CSP的PN或PS。PC是CB授予第i个客户的奖励。如果出现正信任值，则乘以e^t以随时间降低信任值。如果出现负信任值，则乘以e^t以进一步随时间降低信任值。

图10.7显示了云消费者的消息数据包。

这里，消息ID是唯一的消息标识符。源云消费者ID是消息发送者的身份。目标云消费者ID是接收消息的客户的身份。B代表广播。S/G字段指定消息是服务请求还是流言消息。用户体验字段根据用户满意度可以取值+1或-1。时间戳字段用于避免消息重放攻击。图10.8显示了基于移动代理的可信基础架构的架构。

![](img/d3b5170e189cada47beca3ef7379bd74_282_0.png)

图10.7 云消费者的消息数据包。

![](img/d3b5170e189cada47beca3ef7379bd74_283_0.png)

图10.8 基于移动代理的可信基础架构架构。

### 10.8.4 基于呼叫行为构建可信社交网络

由于对智能手机的兴趣大幅增加，人们意识到为其新开发的应用程序。社交网络应用程序是这些应用程序中的先锋。我们可以以一种新的方式定义社交网络环境中的“朋友”概念。通过分析智能手机用户的呼叫模式，我们可以计算不同人员的信任值。信任值取决于频率、亲密度和近期性。基于该信任值，可以构建一个仅涉及通过呼叫直接连接的人员的本地社交网络。接下来，基于不同用户的不同本地社交网络，可以构建一个全球社交网络。在全球社交网络中，所有本地社交网络都相互连接。MCC的这一方面由Kim和Park [16]以及Chen等人 [17]详细介绍。

为实现此功能，我们可以提取智能手机用户的呼叫详情。然后，我们可以通过基于呼叫行为模式计算信任值来为每个用户创建本地社交网络。此外，每个关联用户的排名也是基于信任值制定的。接下来，我们需要将每个用户的数据发送到云服务器以创建全球社交网络。那里会制定一个全球排名以促进全球社交网络的创建。这种特定类型的应用程序对社交网络提供商和移动用户来说可能既有趣又有效。图10.9显示了呼叫行为信任的依赖关系。

表10.1描述了现有模型中用于确定不同用户信任值的不同参数。

呼叫频率与两个智能手机用户之间的总呼叫次数相关。

![](img/d3b5170e189cada47beca3ef7379bd74_284_0.png)

图10.9 呼叫行为信任依赖关系。

表10.1 信任计算中使用的参数

| 参数 | 描述 |
| :--- | :--- |
| Talk<sub>X,Y</sub> | 它计算X和Y之间的总呼叫次数。 |
| D<sub>X,Y</sub> | 它表示X拨打给Y的每次呼叫的总时间。 |
| Recency<sub>X,Y</sub> | 它表示X和Y之间的呼叫有多近。信任会随时间降低。因此，最近的呼叫比过去的呼叫更重要。 |

正式地，呼叫频率可定义如下：

```
Frequency_{X,Y} = \frac{Talk_{X,Y}}{\sum_{P=1}^{n} Talk_{X,P}} (10.3)
```

亲密度与用户之间的呼叫时长相关。呼叫时长又分为两部分：呼叫发送时长和呼叫接收时长。

呼叫发送时长定义如下 [16]：

```
Duration S_{X,Y} = \frac{\sum D_{X,Y}}{\sum_{P=1}^{n} D_{X,P} + \sum_{P=1}^{n} D_{P,X}} (10.4)
```

呼叫接收时长定义如下 [16]：

```
Duration R_{X,Y} = \frac{\sum D_{Y,X}}{\sum_{P=1}^{n} D_{X,P} + \sum_{P=1}^{n} D_{P,X}} (10.5)
```

最后，基于时长的亲密度定义如下：

```
Intimacy_{X,Y} = \theta * Duration S_{X,Y} + (1-\theta) * Duration R_{X,Y} (10.6)
```

其中 \theta 是权重因子，且 0 \le \theta \le 1。

用户X到Y的信任值（$T_{X,Y}$）计算如下：

$T_{X,Y} = \alpha * Frequency_{X,Y} + \beta * Intimacy_{X,Y} + \delta * Recency_{X,Y}$
($\alpha + \beta + \delta = 1, 0 \le \alpha, \beta, \delta \le 1$)

其中 $\alpha, \beta$ 和 $\delta$ 是评估信任值的三个权重因子。

在构建社交网络的背景下，另一个可能相关的术语是“倾向性”。倾向性可正式定义如下：

$Tendency_A = \frac{\sum_{P=1}^{n} D_{A,P}}{\sum_{P=1}^{n} D_{A,P} + \sum_{P=1}^{n} D_{P,A}}$

其中
$0 \le Tendency \le 1$

$\sum_{P=1}^{n} D_{A,P}$ 是用户A拨打给所有其他n个用户的总时间

通过分析所有这些电话呼叫数据，我们可以获得有趣的结果，这可能有助于开发有趣的社交网络应用程序。

### 10.8.5 基于信任的移动商务

移动商务（m-commerce）可以被视为电子商务的一个子集。随着无线技术的快速发展，我们现在可以在家中进行商业活动或购物。移动技术为电子商务增加了移动性。现在借助智能手机或笔记本电脑，随时随地进行在线业务已成为可能。Liu [18]详细讨论了可信移动商务的这一方面。

但是移动商务存在一个大问题：信任问题。两个陌生人如何互相信任并进行在线交易以开展业务是一个需要解决的重大问题。

### 10.8.5.1 自动信任协商

自动信任协商（ATN）是解决两个陌生人之间信任问题的一种方法。在此过程中，数字证书和凭证在两个陌生人之间交换以相互识别。证书包含用于协商的属性。一系列数字签名的策略和证书会被迭代披露，以在双方之间建立信任 [19]。

如果将ATN集成到移动商务中，信任问题得以解决，但会出现一个新问题。移动设备有功率限制，且计算效率也不高。ATN过程会导致移动设备上高计算和通信开销。

一个解决方案是使用云计算。数字证书和凭证可以保存在云服务器中。每当移动用户指示时，云服务器将代表移动用户执行ATN过程。

这里，信任问题再次出现。所有数字证书和非对称密钥都保存在云服务器中。有什么保证能确保坐在服务器前的人不会滥用它们？

### 10.8.5.2 代理证书

代理证书是解决上述问题的一个好方法。用户不再保存长期凭证，而是可以生成短期代理证书并将其存储在云服务器中。临时证书的有效期非常短，通常为6小时。它们遵循RFC3820，并可以在ATN过程中高效使用。此外，如果用户希望，还可以对这些证书的使用方式施加任何限制。X.509扩展确保只有在用户向云服务器提供任何请求时，数字凭证才能被使用。

### 10.8.5.3 基于信任的移动商务CBTN协议

移动商务的基于云的信任协商（CBTN）协议采用上述方法。通过基于云的短期代理证书和使用ATN，CBTN协议在两个愿意使用移动设备进行在线业务的陌生人之间建立可信关系。在服务结束时，一系列操作会发送给用户，通过这些操作他们可以检查卸载的信任协商是否正确执行。

## 10.9 结论

评估云服务提供商的可信度对于云用户非常重要。它帮助客户在多个CSP之间进行选择，并且可以在心中没有任何数据安全隐患的问题下访问云服务。对于CSP来说，评估用户行为的可信度也是必不可少的。它帮助CSP鼓励真实用户并从系统中移除恶意用户。这对于系统的完整性和可靠服务交付非常重要。

## 问题

- 1. 你所说的“信任”是什么？信任有哪些属性？
- 2. 请解释与MCC相关的信任组成部分。
- 3. 两个实体之间如何建立信任？有哪些类型的信任？
- 4. 请解释QoS与信任和声誉之间的关系。
- 5. 请描述MCC中信任的评估方法。
- 6. 什么是代理证书？





- 7. 解释移动商务环境中的信任协议。
- 8. 你所说的“可信移动感知”是什么意思？
- 9. 解释基于AHP、FAHP和FANP的信任评估模型。

## References

- 1. P. Mell 和 T. Grance，云计算的NIST定义，2011 [在线]。http://csrc.nist.gov/publications/nistpubs/800-145/SP800-145.pdf.
- 2. R. K. L. Ko, P. Jagadpramana, M. Mowbray, S. Pearson, M. Kirchberg, Q. Liang, 和 B. S. Lee，TrustCloud：云计算中问责与信任的框架，载于IEEE服务世界大会，华盛顿特区，第584–588页，2011年。
- 3. J. Golbeck，基于信任的计算：定义、属性和算法，载于IEEE Securecomm及研讨会，巴尔的摩，马里兰州，第1–7页，2006年。
- 4. A. K. Singh，电子商务与传感器网络的信任及信任管理模型，工程研究与应用国际期刊，2(6)，585–619页，2012年。
- 5. http://en.wikipedia.org/wiki/Audit.
- 6. http://www.privacycommission.be/en/glossary/accountability，2015年。
- 7. K. Govindan 和 P. Mohapatra，移动自组织网络中的信任计算与信任动态：一项综述，IEEE通信调查与教程，14(2)，279–298页，2012年。
- 8. S. Pearson 和 A. Benameur，云计算引发的隐私、安全与信任问题，载于第二届IEEE云计算技术与科学国际会议，印第安纳波利斯，印第安纳州，第693–702页，2010年。
- 9. S. M. Habib, S. Hauke, S. Ries, 和 M. Muhlhauser，云计算中的信任作为推动者：一项综述，Springer云计算期刊，1(1)，1–18页，2012年。
- 10. https://cloudsecurityalliance.org/research/cai/，2015年。
- 11. Y. Delmar，云评估：尝试云安全联盟共识问卷，2011年。http://yogictypepad.com/yo_delmars_grc_and_beyond/2011/01/.
- 12. S. M. Habib, S. Ries, 和 M. Muhlhauser，关于信任与声誉的云计算格局与研究挑战，载于IEEE普适智能与计算及自主与可信计算国际会议(UIC/ATC)，中国西安，第410–415页，2010年。
- 13. T. Li-qin, L. Chuang, 和 N. Yang，云计算中用户行为模型的评估，载于IEEE计算机应用与系统建模国际会议，中国太原，第7卷，第V576–V587页，2010年。
- 14. J. Y. Zhang, P. Wuy, J. Zhu, H. Hu, 和 F. Bonomi，通过混合云信任框架实现隐私保护的移动感知，载于IEEE第六届云计算国际会议(CLOUD)，圣克拉拉，加利福尼亚州，第952–955页，2013年。
- 15. A. Ramaswamy, A. Balasubramanian, P. Vijaykumar, 和 P. Varalakshmi，基于移动代理的云中确保可信性方法，载于IEEE信息技术最新趋势国际会议(ICRTIT)，印度钦奈，第678–682页，2011年。
- 16. M. Kim 和 S. O. Park，移动云计算中基于用户行为模式的信任管理，Springer集群计算，16(4)，725–731页，2013年。
- 17. S. Chen, G. Wang, 和 W. Jia，移动云计算中使用隐式调用行为图的信任模型，载于网络空间安全与安全，第5届国际研讨会CSS，11月，Springer国际出版，中国张家界，第8300卷，第387–402页，2013年。
- 18. B. Liu，面向移动商务的基于云的信任建立协议，载于计算机、网络与通信工程国际会议，Atlantis Press，中国北京，第700–702页，2013年。
- 19. W. H. Winsborough, K. E. Seamons, 和 V. E. Jones，自动化信任协商，载于IEEE DARPA信息生存能力会议与展览，希尔顿黑德，南卡罗来纳州，第1卷，第88–102页，2000年。

# 11 车载移动云计算

![](img/d3b5170e189cada47beca3ef7379bd74_289_0.png)

Md Whaiduzzaman 等人。

### 摘要

移动云计算涉及对车辆和机器人等多种移动代理的研究。所有这些移动代理协作并交互以感知环境、处理数据、传播输出，并主要共享资源。车载移动云计算（VMCC）的愿景是在传统移动云计算基础上的一个具有不同维度的非平凡扩展。在VMCC中，车辆的未充分利用资源（如存储、互联网连接和计算能力）在驾驶员之间共享，并通过互联网出租给其他客户/用户。VMCC是一种新的混合技术，它对道路安全和交通管理产生了显著影响，因为它使用即时车辆资源（如存储、计算能力和互联网）进行决策。本章讨论了VMCC，并使用网络模拟器Qualnet 7.1进行了仿真。根据分析的指标，显示车辆对车辆（V2V）通信优于车辆对基础设施（V2I）通信，因为V2V通信中的数据速率更高。

### 关键词：

VANET，云计算，移动计算，车载计算。

## 11.1 引言

最近，车载自组织网络（VANET）已进入视野。VANET用于提供合适的无线网络服务[1]。无线通信系统的评估与部署通过提供互联网服务和应用，完全改变了普通人的生活，使人类生活更加轻松和灵活。今天，车辆不再仅仅是一种交通工具。现在车辆配备了具有更强感知、处理和通信能力的智能手机[2]。在手机中，安装了车辆追踪（Vtrack）系统，这提高了传感器的可靠性和能源效率。Vtrack系统的映射方案用于估计旅行时间[3]。

在VANET中，环境不断变化，这使得网络容易受到各种威胁。蠕虫洞攻击是最常见的攻击类型，会导致拒绝服务、伪装、数据篡改等。为了提高网络性能，各种路由协议的性能已在仿真环境中进行测试，以确定在蠕虫洞攻击情况下哪种协议更适合作为防御[4]。

云计算基于互联网，通过该技术，IT资源、信息和软件应用程序被提供给智能设备，并且这些服务按需计算。近年来，访问和存储计算机数据及其他应用程序不再通过在个人计算机上运行安装的软件在互联网浏览器中完成。移动云计算（MCC）被定义为一种架构，其中数据处理和存储在移动设备之外执行。移动云应用程序将数据存储和计算能力从移动设备转移到云端。简单来说，MCC允许用户通过租赁基础设施或必要软件来运行业务，而无需投资于业务或基础设施。它还提供多种其他功能，例如以极低成本通过高速互联网提供软件和硬件。MCC按需为计算资源提供按使用付费的服务。

MCC的分层架构如图11.1所示。基础设施即服务（IaaS）层包含多种虚拟化类型，其中包括资源、计算、网络、硬件和存储。在底层，安装了基础设施设备、虚拟化硬件和操作系统（OS）。IaaS的一个示例是Amazon Web Services，它提供两种服务：（1）简单存储服务（S3）或弹性块存储（EBS），提供存储服务；（2）弹性计算云（EC2）服务，用于计算资源。平台即服务（PaaS）层包括多种移动操作系统，如Symbian、iPhone、Android等。该层为并行处理、分布式存储和管理提供环境。Microsoft Azure和Google AppEngine是PaaS的示例。在软件即服务（SaaS）层，包括分析、交互、事务和浏览设施。在SaaS中，带有某些应用程序以及客户界面的简单软件程序被交付给用户。IBM是SaaS的一个示例。

![](img/d3b5170e189cada47beca3ef7379bd74_290_0.png)

图11.1 MCC的分层架构。

## 11.2 车载自组织网络

VANET是配备数字地图、定位系统和无线通信系统的特殊类型车辆，如图11.2所示，它们充当安全和舒适的智能机器。

今天，一辆简单的卡车或汽车预计将配备一些设备，例如GPS系统、车载计算机、短程雷达设备、无线收发器、摄像头以及一些特殊功能，还有各种类型的传感设备。在VANET中，主要发生两种通信：车辆对车辆（V2V）和车辆对基础设施（V2I）。V2I是车辆与路边单元（RSU）之间的连接，RSU在多个位置部署了强大的计算设备。RSU与基站相连。

在VANET中，车辆交换和共享交通信息。VANET主要通过消息通信用于提高交通效率和交通安全。因此，事故和交通拥堵的数量减少了。在VANET中，车辆之间的通信通过专用短程通信（DSRC）无线设备进行。VANET通过V2I通信或车间通信（即V2V）进行通信。V2V通信具有一些独特功能，例如多跳移动自组织网络（MANET）。在VANET中，每个代表车辆的节点都参与转发数据包。实际上，并非所有车辆都愿意转发数据包。一些车辆司机会根据自己的意愿关闭无线设备。

![](img/d3b5170e189cada47beca3ef7379bd74_291_0.png)

图11.2 智能车辆组件。





在城市VANETs中，车辆如同受交通信号灯制约的簇群般移动。RSU在VANETs中充当路由器。RSUs是该网络的骨干，用于提供多种服务。在设计RSUs时，已考虑多种方法，例如独立型RSUs或混合RSUs。RSUs的最小间距为2–5 km。

### 11.2.1 车辆自组织网络的工作原理

在当今世界，车辆数量已超过7.5亿辆。每辆车都需要一个管理机构。V2V通信通过DSRC进行，其频段为5.9 GHz。车辆网络是一种自组织通信，其中每个节点可以自由移动且无需有线连接。RSU用作连接车辆和网络设备的路由器[5]。车辆与RSU之间的连接通过每辆车中存在的车载单元（OBU）利用DSRC完成。OBU提供不同类型的服务，例如娱乐、GPS导航等。VANETs可以借助短距离/有线传感器和无线技术提供人机交互。防篡改设备存储车辆的秘密，包括行程详情、密钥、路线、速度和驾驶员身份等信息。

多种路由算法适用于VANET仿真，例如按需距离向量（AODV）和专用短程（DSR）[6]。可用协议分两个阶段工作。在阶段I中，它识别邻近车辆以创建和广播基础设施，在阶段II中，进行数据传输。在AODV协议中，两个阶段并行运行。在DSR的情况下，两个阶段逐一执行，即先阶段I，然后阶段II。因此，AODV优于DSR。

## 11.3 车辆移动云计算的架构与工作模型

在当前十年中，无论是通过手机还是固定设备，大量面向移动资源和服务的Web访问已可用。大多数查询与用户所处的环境或周边环境相关，而这些环境的最佳探测器是车辆和人员等移动代理。然而，收集的数据存储在各种移动代理中，并利用专门的本地上下文进行聚合。移动代理形成移动云，将任务卸载到互联网云。在车辆移动计算（VMC）中，驾驶员可以将查询发送到移动车辆云[7]，以查找道路事故、突发交通拥堵等原因。此类查询或信息在移动云内维护、创建或传播。上传或发送这些查询至关重要，因为所有交通拥堵或道路安全问题的数据无法上传到互联网。如果以某种方式上传所有与道路相关的信息，将变得昂贵且耗时。处理能力和存储的高效增加以及城市频谱不足，导致将本地相关内容存储在移动云而非互联网云上。移动云相对于互联网云的优势在于减少了通信延迟。它还降低了频谱成本并扩大了应用范围。目前，只有那些耗能且过于复杂无法在移动云中运行的任务才会上传到互联网云。

行驶在道路上或停放在停车场的车辆被视为未充分利用但丰富的计算资源，可用于提供公共服务。每天，大量车辆在停车场或交通拥堵中花费大量时间，其未开发的资源被简单地浪费。为了利用这些浪费的资源，车辆被视为云计算环境中的节点。一些用户或车辆持有者出租其巨大的存储和计算设施，以在经济上获得更多容量和优势。如今，车辆基于自主自组织资源，按需提供服务。它还有助于解决意外发生的严重问题。区分车辆移动云和传统云的关键特征是自主性、敏捷性和移动性。

车辆云计算（VCC）将云计算的优势与VANET相结合，为驾驶员提供计算资源。VCC的主要目标是提供节能和实时服务，以减少交通拥堵和道路事故，确保道路安全等。它合并MCC的服务，以实现智能交通系统（ITS）的目标[8]。VCC涵盖大量车辆，其资源包括通信、感知、计算等，这些资源可以被利用并按需分配给其他用户[9]，如图11.3所示。

![](img/d3b5170e189cada47beca3ef7379bd74_293_0.png)

图11.3 车辆移动云计算的愿景，整合车辆自组织网络、移动计算和云计算，以及社交网络站点。

### 11.3.1 VMCC架构

VMCC由以下三层组成，如图11.4所示：

- 1. 车辆计算层
- 2. 移动计算层
- 3. 云计算层

![](img/d3b5170e189cada47beca3ef7379bd74_294_0.png)

图11.4 三层VMCC架构：车辆计算、移动计算和云计算。

车辆计算层由车辆、RSU和基站组成。当车辆处于彼此的通信范围内时，会发生V2V通信。当它们超出范围时，可以通过RSU和基站进行通信。在第一层中，车辆充当节点，它没有随机移动性，而是沿着特定路径以随机方向移动。在道路上行驶或在停车场或交通中停放时，车辆与其范围内的其他车辆通信，以进行娱乐或传递重要消息。当它们不在其他车辆的范围内时，它们与RSU通信，然后通过RSU与基站通信，最后从基站到云。

架构的第二层涉及移动计算。该层由驾驶员和乘客组成，他们可以使用移动设备（如手机和笔记本电脑）进行通信。驾驶员和乘客可以参与社交网络并分享照片和观点。这一层是最重要的层，因为它在两者之间充当夹心层，即VANET和云。云与车辆之间的连接仅通过这一层进行；它要么是V2V通信，要么是V2I通信。

第三层是云计算层。车辆的资源被汇集形成一个云，其中关于交通拥堵、道路事故等的信息被处理、存储，并在需要时转发或发送给驾驶员或乘客。云计算层按需随时提供所有服务。

在VMCC中，沿共同路线旅行的乘客可以形成网络，分享他们的兴趣以及关于道路交通的重要信息。通过利用车载车辆资源（如处理能力和存储）形成云，以辅助VMCC[10]。

随着车辆数量增加，停车不足问题日益严重。因此，为采用多层停车库，需要云计算或无线传感器网络（WSN）。它还提供动态停车设施。基本上，云协助两种停车服务：传统停车库和动态停车服务[11]。通过使用智能终端（如智能手机），可以支持停车预订系统。在这里，VMCC可以作为VANETs的停车服务系统，并具备MCC能力。重点在于停车预订服务、交通管理部门的决策技术以及云辅助架构。以下是两种停车空间：

- 1. 传统停车库：任何与停车相关的信息都由WSN检测，然后通过互联网转发到云中。该云称为交通云，它收集数据并将其传输给用户，用户在其智能终端上获取信息。有时，它会发布在附近的广告牌上，特别是针对没有智能终端的用户。
- 2. 动态停车服务：车辆在早高峰和晚高峰时面临拥堵。因此在此期间，车辆会暂时停放在路边。在这里，借助MCC和WSN，考虑路边停车服务的动态安排。该技术用于分析预订服务流程、交通管理部门的规划服务以及上下文感知优化。

交通管理部门的决策取决于许多因素，例如天气状况、道路状况、交通拥堵和交通流量预测。决策根据决策树做出。在某些情况下，致命因素会导致决策，例如台风逼近。台风根据其眼部移动性以特定方式移动，其中资源请求者“移动”取决于资源请求者的移动性[12]。但更准确地说，这种台风方法在VANETs中用作资源共享协议，一旦资源请求者从资源持有者处获得资源，它就成为新的资源持有者[12]。该方法随时间增强了空间局部性。

停车位状态通过特定的相应系统进行监控和确定，并立即卸载到云中，驾驶员或乘客可在其智能终端（如智能手机）上获取更新信息。任何人也可以登录交通云并获取停车位信息。

上下文感知优化不仅包括停车库状态和道路状况，还统计车辆在停车场停留的时长。借助这些信息，可以为驾驶员或乘客优化最佳停车位置。对于每辆停放的车辆，其停车时长会上传到云中，并在分析后与驾驶员共享。这样，驾驶员可以获取停车库信息并获得最佳服务。





![](img/d3b5170e189cada47beca3ef7379bd74_296_0.png)

图 11.5 QualNet架构模块，展示了包含四个车辆节点、两个CBR、一个基站、两个RSU和一个云服务器的仿真场景。

### 11.3.2 VMCC性能分析

为研究VMCC的性能，基于吞吐量、端到端延迟和抖动等参数，使用Qualnet 7.1进行网络仿真，如图11.5所示。仿真完成后，基于车辆移动对这些参数进行统计分析。当车辆相互通信时，确定吞吐量等服务质量参数，即车辆在其通信范围内，或车辆在通信范围外通过RSU进行通信时。可以分析通信过程中的延迟和抖动。这是使用网络仿真工具的一个开放研究领域。可以使用不同的实际场景分析和优化各种网络参数。

## 11.4 车辆移动云计算中的隐私与安全

当两个用户之间共享某些资源时，隐私和安全是两个重要的关注点。共享资源时应保持的两个约束如下：

- 1. 生产者（即车辆所有者）的隐私和安全问题应得到保护。
- 2. 租用资源者（即消费者）[13]的隐私和安全也应得到保护。

VANETs中可能的攻击类型包括女巫攻击、重放攻击、伪造攻击等。还有不同类型的攻击者，例如恶意攻击者、自私攻击者等。针对这些攻击类型和攻击者，应考虑一些隐私和安全要求，例如可用性、认证、保密性、完整性和实时约束 [14]。VMCC的主要问题是保护信息或数据。在VMCC中，借助移动设备，消息在车辆之间传输。用户应更关注哪些信息应发送，哪些应保持私密。此外，如果移动用户或移动设备暂时不可用，移动电话应用程序的数据、功能和信任确认可以委托给MCC。MCC为受对手和破坏性行为影响的设备提供完全保护。

### 11.4.1 VMCC中的安全与隐私攻击

目前，安全系统的设计旨在防止攻击者进入系统。在车辆云的情况下，安全处理相当困难，因为多个高移动性用户共享同一台物理机/基础设施作为其目标。在VMCC中，攻击者可以自由移动，因为他们位于车辆等移动节点中。因此，追踪攻击者变得非常困难 [15]。

攻击者针对以下目标：

- 1. 保密性：查找他人的身份、重要文档、数据以及正在执行的服务的位置。
- 2. 完整性：攻击者始终在寻找云中存储的重要文档、可执行代码和结果。
- 3. 可用性：攻击者试图破坏资源和机器、服务、应用程序及特权。

#### 11.4.1.1 可能的攻击形式

可能的攻击形式如下：

- 1. 找到目标车辆的位置，然后物理上靠近该目标机器。
- 2. 通过映射VC技术，找到用户服务的可能区域。
- 3. 在云上发起多次实验性访问。
- 4. 定位系统泄露以收集高特权资产。

#### 11.4.1.2 VMCC中的威胁

VMCC中的不同威胁如下：

- 1. 欺骗：在此，攻击者冒充另一个人或持有其他用户的身份以获取重要数据和私人信息。
- 2. 篡改：在此，恶意用户更改或修改数据并伪造数据或信息。
- 3. 否认：恶意用户操纵数据、操作和动作的标识。
- 4. 信息泄露：未经授权的人披露所有个人信息，如身份、合法性、医疗、财务、居住、政治和生物特征、地理记录及种族。
- 5. 特权提升：攻击者利用操作系统中的漏洞、设计缺陷或系统泄露 [16]。

#### 11.4.1.3 移动节点认证

在VMCC中，认证包括识别用户身份和消息的完整性。进行认证时，可采用一些指标 [15,17] 如下：

- 1. 所有权：每个用户都有其个人身份，如安全令牌、身份证和软件令牌。
- 2. 知识：用户始终掌握某些独特的知识，如密码或安全问题。
- 3. 生物特征：包括面部、语音识别、指纹和签名。

然而，由于高移动性，车辆认证并不容易，这使得定位变得非常困难。在发生事故警报、信号或消息的情况下，很难找到事故发生的确切位置，因为车辆位置在不断变化。在车辆移动的情况下，高移动性和较短的传输范围可能导致的另一个问题是，有时车辆会超出通信范围。在这种情况下，更新安全令牌更加困难。即使是身份认证也会产生女巫攻击的可能性。

### 11.4.2 保障VMCC安全的解决方案

VMCC的主要目的是传输安全消息。基本上，有三种重要的安全消息类型：

- 1. 与公共交通状况相关的信息，如严重交通拥堵，这可以间接防止重大事故。
- 2. 事故避免应用，车辆在此过程中交换信息或消息以实现协作安全。
- 3. 事故发生后发送的责任消息 [18,19]。

一些主要的安全消息包括速度、时间戳、方向、加速度、加速度百分比以及自上一条消息以来的速度变化。

## 11.5 车辆移动云计算的局限性

### 11.5.1 VMCC中的移动性

VMCC与自组织网络在移动性方面有所不同，因为在VMCC中每个车辆都被视为移动节点。移动节点的速度非常高。即使车辆之间的连接也是短暂的，并且很快终止。

### 11.5.2 VMCC中的易失性

VMCC缺乏更长的生命周期上下文。仅出于这一原因，就需要终身密码来进行个人联系。但这种终身密码非常不切实际。

### 11.5.3 隐私

为避免女巫攻击，每个车辆都应具有唯一身份，但有时无法实施此解决方案，因为有些司机不想暴露其信息。他们更关注隐私。

### 11.5.4 责任

责任为合法调查提供了更好的机会，但如果这些数据或信息与事故相关，则不能忽视。但问题仍然是隐私。

### 11.5.5 可扩展性

车辆数量每天都在增加。没有全球机构来管理不断增长的车辆节点。即使DSRC标准在不同地方也不同。

目前，少数汽车配备了DSRC通信所需的设备。未来，必须考虑如何应对大量车辆，以获得经济效益并鼓励公司投资于所提议的技术。

## 11.6 车辆移动云计算中的挑战

VMCC中的挑战如下：

- 1. 移动灵活架构：车辆的移动性直接影响存储资源和计算能力 [1]。例如，沿某条路径移动的车辆并非恒定不变。即使是停车场中的车辆也在不断变化。因此，车辆移动性的变化会影响VMCC架构。
- 2. 鲁棒架构：VMCC架构的基本结构和构建块的设计和工程旨在应对不稳定工作环境造成的结构压力 [1]。
- 3. 面向服务的架构：当前的TCP/IP分层架构不足以支持当今即将出现的应用程序和技术。使用具有充足学习设施和监控机会的服务-和组件-基础架构，最能应对作为公共服务部署的可扩展可重用资源和应用程序。





## 11.7 应用

VMCC 的两大应用类别如下各节所述。

### 11.7.1 安全应用

根据 Olariu 等人 [20] 的说法，如果向驾驶员提供警告消息，约 80% 的事故可以避免。存在一些可以实施安全应用的场景：

- 事故：车辆在主干道上通常以非常高的速度行驶。如果发生任何事故，驾驶员踩刹车以防止与前方车辆碰撞的时间大大减少。结果，接近的车辆发生碰撞。安全应用可以将关于限速的警告信息发送给鲁莽驾驶员或接近的车辆。

- 路口：由于交通流量，驾驶员面临各种挑战。穿过或靠近路口行驶会导致高碰撞可能性。根据 Aijaz 等人 [19]，45% 的道路事故发生在路口。如果在即将发生碰撞之前向驾驶员发出警告，事故数量可以减少。

- 路况拥堵：可以向车辆提供安全应用，以找到到达各自目的地的最佳路径。这可以减少交通拥堵，实现交通顺畅流动，并减少事故数量。

### 11.7.2 用户应用

用户应用在旅途中为乘客提供广告、娱乐和重要信息，例如：

- 1. 互联网连接：今天，互联网已成为每个人生活的重要组成部分。即使在旅行中或停在停车场，用户也在搜索互联网连接。在 VMCC 中，移动设备始终配备互联网，它不仅用于商务，也用于娱乐，尤其是当车辆陷入交通堵塞或停放在停车场时。

- 2. 点对点应用：车辆之间的通信或彼此之间共享信息和想法，只有在车辆处于彼此的通信范围内时才可能。

## 11.8 结论

将 VANETs 转移到云端是一种新颖的范式。这里描述了 VMCC 的三层架构：云计算、MCC 和 VANETs。本章中考虑的车辆是移动节点。当车辆处于彼此通信范围内时，发生 V2V 通信。否则，发生 V2I 通信，其中 RSU 与基站通信，最终连接到云端以获取互联网连接。这使得车辆可以随时随地访问互联网。道路上的车辆经常陷入交通堵塞，驾驶员感到无聊。VMCC 有助于乘客的娱乐。此外，交通拥堵、事故、道路封锁、自然灾害等紧急信息，以及与医院、学校、餐厅等设施相关的信息，可以通过此网络共享。因此，VMCC 可以通过向不知情的通勤者提供事先信息来帮助缓解多种紧急情况。在自然灾害的情况下，网络基础设施可能会崩溃。在这种情况下，VMCC 可以在信息传播方面做出重大贡献。未来，预计 VANETs 将支持更多服务和应用，以提高道路安全和道路运输效率。未来还可以在 VMCC 中实施一些协议，用于多级隐私保护通信。

## 问题

- 1. VMCC 的组成部分是什么？
- 2. 解释 VMCC 的重要性。
- 3. 绘制车载自组织网络的框图并解释其重要性。
- 4. 解释车载自组织网络的工作原理。
- 5. 分析 VMCC 的性能。
- 6. 评论 VMCC 的平均端到端延迟、平均抖动和吞吐量。
- 7. 比较基于车辆移动的 VMCC 性能。
- 8. VMCC 中有哪些安全和隐私攻击？
- 9. VMCC 中有哪些威胁？
- 10. 移动节点的身份验证如何执行？
- 11. 解释保护 VMCC 的可能解决方案。
- 12. VMCC 的局限性是什么？
- 13. 解释 VMCC 中的移动性管理。
- 14. 解释 VMCC 中的易变性。
- 15. 解释 VMCC 中的身份验证和隐私系统。
- 16. 评论 VMCC 的责任。
- 17. 评论 VMCC 的可扩展性。
- 18. VMCC 中的主要挑战是什么？
- 19. VMCC 的应用有哪些？
- 20. 解释 VMCC 的安全应用。

## 参考文献

- 1. A. Abbale, S. Khandelwal, 和 U. Nagaraj, 将 VANET 转移到云端——调查, International Journal of Advanced Research in Computer Science and Software Engineering, 3, 1056–1066, 2013.

- 2. S. Smaldone, L. Han, P. Shankar, 和 L. Iftode, RoadSpeak: 在道路上使用车载社交网络启用语音聊天, in Proceedings of the First Workshop on Social Network Systems, Glasgow, Scotland, ACM, pp. 43–48, 2008.

- 3. R. Fei, K. Yang, 和 X. Cheng, 合作社交和车载网络及其动态带宽分配算法, in IEEE Computer Communications Workshops (INFOCOM WKSHPS) Conference, Shanghai, China, pp. 63–67, 2011.

- 4. T. Singh 和 S. K. Dharma, VANETs 中路由协议的性能评估, International Journal of Advanced Research in Computer and Communication Engineering, Performance Evaluation, 2(9), 3590–3594, 2013.

- 5. J. Wang, J. Cho, S. Lee, 和 T. Ma, 未来云计算赋能车载网络的实时服务, in IEEE International Conference on Wireless Communications and Signal Processing (WCSP), Nanjing, China, pp. 1–5, 2011.

- 6. N. Abbasi, M. Jooma, T. Tarhini, H. Artail, 和 W. El-Hajj, 使用信任规则管理车载网络中的社交网络, in IEEE Wireless Technology and Applications (ISWTA) Symposium, Langkawi, Malaysia, pp. 168–173, 2011.

- 7. M. Gerla, 车载云计算, in IEEE Ad Hoc Networking Workshop (Med-Hoc-Net), Ayia Napa, Cyprus, pp. 152–155, 2012.

- 8. S. Al-Sultan, M. M. Al-Doori, A. H. Al-Bayatti, 和 H. Zedan, 车载自组织网络综合调查, Elsevier Journal of Network and Computer Applications, 37, 380–392, 2014.

- 9. M. Eltoweissy, S. Olariu, 和 M. Younis, 迈向自主车载云, in Ad hoc Networks, Springer, Berlin, Germany, pp. 1–16, 2010.

- 10. M. Whaiduzzaman, M. Sookhak, A. Gani, 和 R. Buyya, 车载云计算调查, Elsevier Journal of Network and Computer Applications, 40, 325–344, 2014.

- 11. J. Wan, D. Zhang, S. Zhao, L. T. Yang, 和 J. Lloret, 带有云支持的上下文感知车载 cyber-physical 系统：架构、挑战和解决方案, IEEE Magazine, 52(8), 106–113, 2014.

- 12. G. Y. Chang, J. P. Sheu, 和 J. H. Wu, Typhoon: 大都市车载自组织网络的资源共享协议, in IEEE Conference on Wireless Communications and Networking (WCNC), Sydney, Australia, pp. 1–5, 2010.

- 13. S. Olariu, I. Khalil, 和 M. Abuelela, 将 VANET 带到云端, International Journal of Pervasive Computing and Communications, 1, 7–21, 2011.

- 14. H. Mousannif, I. Khalil, 和 H. Al Moatassime, VANET 中的合作即服务, Journal of Universal Computer Science, 8, 2102–2118, 2011.

- 15. G. Yan, D. Wen, S. Olariu, 和 M. C. Weigle, 车载云计算中的安全挑战, IEEE Transactions on Intelligent Transportation Systems, 14, 284–294, 2013.

- 16. Microsoft. STRIDE 威胁模型, Microsoft 2005 [Online]. http://msdn.microsoft.com.

- 17. D. Wen, G. Yan, N. N. Zheng, L. C. Shen, 和 L. Li, 迈向认知车辆, IEEE Intelligent System, 3, 76–80 2011.

- 18. A. B. Abbae, S. A. Khandelwal, 和 U. Nagaraj, 面向车载云环境的成本效益路边通信技术的动机, IEEE International Conference on Convergence of Technology, Pune, India, 2014.

- 19. A. Ajaz, B. Bochow, F. Dotzer, A. Festag, M. Gerlach, R. Kroh, 和 T. Leinmüller, 车辆间通信系统的攻击——分析, in Proceedings of WiT, Hamburg, Germany, pp. 189–194, 2006.

- 20. S. Olariu, T. Hristov, 和 G. Yan, 下一代范式转变：从车载网络到车载云, in Mobile Ad Hoc Networking: Cutting Edge Directions, Wiley, pp. 123–167, 2009.





# 12 移动云计算的商业方面

![](img/d3b5170e189cada47beca3ef7379bd74_303_0.png)

理解围绕云计算的商业相关问题同样迫在眉睫。

Subhajyoti Bandyopadhyay
佛罗里达大学信息系统教授
《云计算——商业视角》，决策支持系统，Elsevier，2011

### 摘要

移动云计算（MCC）业务管理取决于云服务提供商（CSPs）向移动用户提供的服务质量（QoS）。让客户满意并留住高端客户是服务提供商业务发展的主要目标。本章讨论了各种经济高效的商业模式，这些模式在基于质量的各种参数方面相互具有竞争优势。MCC中的业务基于移动网络服务提供商、CSP和互联网服务提供商之间的收入分成。移动云定价也取决于安全级别，这被称为安全移动云定价。基于移动云的保险政策根据各种服务级别协议（SLA）类别（例如高级服务级别或普通服务级别）确保达到令人满意的质量水平。如今，用于社交移动云的新商业模式被用于通过移动互联网和MCC利用社交媒体转变业务。社交网络服务、移动互联网服务和云计算服务的协同影响正在创造令人难以置信的在线商业机会。随着自带设备（BYOD）计划的兴起，公司正在构建各种应用程序，不论操作系统和设备，以使员工能够随时随地响应业务需求。由于BYOD全面铺开，大多数组织正在构建支持多种移动操作系统的应用程序。该模式提供了在我们自己首选的设备上访问数据和业务应用程序的高效、灵活且经济有效的方式。它还保护业务数据，并在个人数字设备上分发和管理企业内容。

### 关键词

动态定价，定价策略，云商业模式，定价，收入分成，客户关系，收入流，成本结构，关键活动，经纪，价格分配，计费，计划停机，非计划停机，可用性。

## 12.1 引言

移动通信技术日益普及。由于移动业务呈指数级增长，最近的研究重点放在移动设备的云计算上，从而开发出了MCC环境[1]。MCC使得在资源受限设备与云之间运行有益的应用程序成为可能[2]。但是，当资源有限时，为移动云服务构建商业模式至关重要。如果了解资源在CSP之间如何共享，就容易理解MCC的商业模式，这些模式包括经济模型和资源共享模型。MCC主要涉及改进移动应用程序的性能，并提高服务提供商的资源利用率[2]。多个服务提供商在移动环境中提供在线游戏等移动服务。他们可以形成联盟，创建资源池，以提高数据中心中长期预留的无线接入带宽和服务器的效率和利用率。在移动云商业模式中，提出了一种经济模型。在新模型中，MCC提供商之间共享资源以克服资源限制问题[2]。公司正在寻找一个各个方面都实现移动化的商业世界。云计算为下一代商业应用程序的创建和消费提供了新的视野。高级别的云服务提供软件即服务（SaaS）应用程序，这些应用程序位于云中，可以从任何设备在任何地方使用。Salesforce.com和Concur等SaaS公司提供其服务的移动版本。以前，由于基础设施成本非常高，没有资金很难创业。今天，任何有才华的人都可以构建移动应用程序并使用云服务进行测试。云计算提供可扩展性，帮助公司构建应用程序，并支持数百万用户。

与其分别构建移动和云策略，不如考虑构建一体化策略。在移动云世界中，公司必须构建以下内容：

- 网络感知服务：公司必须了解其应用程序和服务在与不稳定环境连接时会如何反应。
- 传感器感知服务：公司应了解可用哪些类型的数据。物联网设备提供广泛的数据源，例如方向、运动和环境条件。
- 设备感知服务：公司应了解设备提供哪些功能。
- 身份感知服务：相同的身份和访问管理服务应无缝适用于云服务和移动应用程序。

在移动云世界中，公司必须设计大数据和分析策略，以便在正确的时间将正确信息传递到个人选择的设备上，例如平板电脑、智能手机和个人电脑。这一概念被称为“下一代IT”。

## 12.2 云商业模式

商业模式是由组织结构、流程和系统实施的战略蓝图。它描述了组织如何创建、交付和获取价值。它由以下九个基本构建块描述[1]：

- 1. 客户：组织应服务于一个或多个客户。
- 2. 价值主张：帮助解决客户问题并努力满足客户需求。
- 3. 渠道：交付问题的解决方案和满意因素。
- 4. 客户关系：与每个客户细分群体建立并维护关系。
- 5. 收入流：成功向客户提供价值主张所产生的结果。
- 6. 资源：提供和交付上述要素所需的资产。
- 7. 活动：组织为使其商业模式运作必须执行的最重要举措。
- 8. 合作伙伴：服务提供商网络。
- 9. 成本结构：描述运行商业模式所产生的所有成本。

MCC商业模式在现实世界业务实施的运行中满足所有这些构建块。

### 12.2.1 云计算架构

许多云公司日益有动力为云的各个方面创建优化的商业模式。这里，提出了一种商业模式的分层分类[3]。商业模式由以下三个技术层组成：

- 1. 基础设施即服务：这一层有助于实现技术。基础设施商业模式有两种类型：第一种模型提供存储容量，第二种模型提供计算能力。Amazon提供存储容量（S3）和计算能力（EC2）。云计算的大多数定价模型是按使用付费或基于服务订阅，以便促进或映射虚拟化技术。CSP以类似集群的结构组织基础设施。提供纯资源服务的云提供商可以通过增值服务丰富其产品，这些服务可以管理该层下的硬件。

- 2. 平台即服务：这一层位于云中的基础设施层之上，从技术和商业角度提供增值服务。在开发平台中，应用程序代码由开发人员编写，应用程序以基于Web的方式运行，无需担心应用程序使用量增长时的可扩展性问题。Morph lab和Google App Engine为管理Grails提供平台。Microsoft和Salesforce等不同的商业平台因管理定制业务应用程序而受到关注。

- 3. 软件即服务：这是顶层，充当用户与云之间的接口。它通过基础设施层交付应用程序。SaaS或B2B领域的一个示例是SAP，用于通过Web交付面向服务的业务解决方案。Xignite按使用付费的基础提供服务。

### 12.2.2 云计算的当前产品

为满足用户需求，IBM、Google和Oracle等云提供商必须扩展其资源，以提供计算、存储、数据库和应用程序服务。所提供的云服务可分为存储、计费、会计、业务流程管理、存储数据库、市场、数据共享、数据处理和Web服务。按使用付费是最简单的定价模型，客户为固定单位的使用量支付固定价格。如果大规模生产和广泛交付使得价格谈判不切实际，则采用按使用付费模型[3]。另一种定价模型是订阅模型，用户以固定价格订阅一组服务较长时间（每月或每年）。简单的定价模型始终受到用户和提供商的青睐。Durkee [3]表明，动态定价政策比静态定价政策更高效。在云提供商资源稀缺且需求高的市场中，容量分配取决于客户选择、分类和适当定价。云提供商可以通过在同一商品基础上提供带有额外服务的定制产品来获得更高收入。

### 12.2.3 云定价策略

每个CSP都以尽可能低的价格向客户提供服务，因为许多云用户将价格作为其主要决策标准。这样一来，许多进入的CSP



云市场提供的服务价格低于其他CSP。这样一来，CSP之间产生了价格竞争，如[3]所示。

- 产品通过与其他产品区分来人为宣传。
- 向云用户隐瞒隐藏价格。
- 通过规格混淆向客户展示产品。
- 降低产品质量和定价以促进销售增长。
- 客户在没有任何收益的情况下长时间等待。

因此，价格竞争威胁着云用户进行长期订阅。现在我们将重点关注CSP之间的竞争如何影响云市场。

许多云提供商使用虚拟基础设施，导致结果可变且不可预测。此外，由于许多云提供商对底层硬件和软件一无所知，超售容易发生。超售技术包括以下内容[3]：

- 资源分配、重新分配，并允许客户访问内存。
- 始终允许共享资源而非私有资源。
- 服务性能应在范围内。
- 由于物理服务器上资源过度分配，性能降低。

另一方面，供应商选择低价、低性能的基础设施以较低价格提供云计算。阻止云提供商保证企业级性能的一些问题包括以下内容[3]：

- 流量整形：有时，由于虚拟专用数据中心的传输，数据速率会下降，这称为流量整形。
- 使用快速以太网：由于云计算组件和服务器通过快速以太网交换机连接，客户需要为更快的以太网支付更高价格。
- 服务器中的最大磁盘驱动器大约有3年历史。

### 12.2.4 动态定价资源方法

云计算通过互联网将资源作为服务提供，用户对底层基础设施一无所知。云提供商根据资源类型提供基础设施即服务、通信即服务和软件即服务。这里，云既指使能服务的硬件，也指软件。云主要有两种类型：公有云，对所有用户开放；私有云，仅向组织内用户提供服务，因此只对有限用户开放。现在，大多数公司[3–13]采用按使用付费的固定定价模型。然而，云计算的使用在所提供的服务和资源提供商两方面都在增加。由于云用户数量增加，许多云提供商提供类似的服务。为了提高可扩展性和可靠性，用户利用具有互操作性功能的跨云相同服务。联邦云的主要目标是整合许多云提供商的资源，并向用户透明地提供服务。

云提供商和用户是理性的、追求自身利益的各方，倾向于最大化其收益。因此，在分配资源时，双方都不会透露其真实的资源估值。图12.1描绘了一种适用于联邦云中资源分配的策略证明动态资源定价方案，其中定价用于管理理性用户[4]。理性用户可能是个人或组织，具体取决于应用程序。在联邦云中，用户可能向各种提供商请求多种类型的资源。另一方面，在固定定价中，用户手动从不同提供商聚合资源，而动态定价方案分配多种资源类型的请求。在联邦云中，资源的供需随用户加入和退出系统而变化。Mihailescu和Teo[4]表明，与固定定价相比，使用动态定价方案时，用户福利、成功请求百分比和分配资源百分比都会增加。独立CSP和联邦CSP分别在图12.1和图12.2中显示。

#### 12.2.4.1 动态定价方案

由于供需不断变化，固定定价策略无法反映当前市场价格，导致用户福利降低和市场失衡。图12.3显示了由于使用固定定价而导致卖方福利的损失。需求有两种类型：

- 1. 需求不足：在这种情况下，固定价格高于市场价格，用户可能会寻找替代资源。
- 2. 需求过剩：卖方福利受固定定价方案限制，当资源价格较高时可以增加，如图12.3所示。

![](img/d3b5170e189cada47beca3ef7379bd74_308_0.png)

图12.1 独立云服务提供商使用固定定价。（来源：Mihailescu, M. 和 Teo, Y.M，联邦云上的动态资源定价，第十届IEEE/ACM集群、云和网格计算国际会议，2010年，第513–517页）

![](img/d3b5170e189cada47beca3ef7379bd74_309_0.png)

图12.2 联邦云服务提供商使用动态定价。（来源：Mihailescu, M. 和 Teo, Y.M，联邦云上的动态资源定价，第十届IEEE/ACM集群、云和网格计算国际会议，2010年，第513–517页）

![](img/d3b5170e189cada47beca3ef7379bd74_309_1.png)

图12.3 固定定价方案限制卖方福利。（来源：Mihailescu, M. 和 Teo, Y.M，联邦云上的动态资源定价，第十届IEEE/ACM集群、云和网格计算国际会议，2010年，第513–517页）

在联邦云市场中，定价策略根据供需设定资源支付。这种动态定价策略促使卖家提供多种资源类型。与早期的云服务不同，最近的云服务引入了更多资源类型，例如带宽和存储。目前，亚马逊已将其服务扩展到10种不同的虚拟机配置，采用不同的定价策略[4]。

为简化起见，使用了集中式市场做市商来比较动态定价和固定定价的效率。集中式实现的优势在于，可以使用针对大型模拟网络的简单设置来衡量经济和计算效率。

#### 12.2.4.2 云计算中的用户福利

用户效用与支付之间的差额称为用户福利[4]。这里用户效用和广告价格相同。因此，买方和卖方都是诚实的。在固定定价的情况下，考虑诚实买方，即广告请求价格以表示买方的效用。在卖方的情况下，它具有相同的资源价格，但可能与卖方的效用不同。因此，仅比较固定定价和动态定价下的平均买方福利。考虑供需相等的平衡市场[4]。买方价格按图12.4所示的相同百分比变化，该图显示动态定价方案下的平均买方福利增加。

在固定定价的情况下，对于所有市场条件（需求过剩、平衡市场、需求不足），成功买方请求百分比几乎为50%，因为买方的成本均匀分布，均值等于卖方的成本。随着资源类型数量的增加，成功买方请求百分比会下降，因为分配给满足买方请求的卖方数量也会增加。

另一方面，在动态定价中，此成功买方请求百分比在不同市场条件下有所变化。例如，当供应大于需求，即在需求不足条件下，买方请求百分比高于供需相等的平衡市场条件下的百分比。然而，在

![](img/d3b5170e189cada47beca3ef7379bd74_310_0.png)

图12.4 固定定价和动态定价的价格变化比较。（来源：Mihailescu, M. 和 Teo, Y.M，联邦云上的动态资源定价，第10届IEEE/ACM集群、云和网格计算国际会议，2010年，第513–517页）





当需求大于供应时，会出现过度需求状态，成功买家请求百分比随之下降。动态定价方案显示出更高比例的成功买家请求 [4]。

### 12.2.5 云服务提供商之间的合作

在联邦云概念中，一个云服务提供商共享另一个云服务提供商的资源，并动态共享收入。云计算可以降低总拥有成本。因此，该服务可以高效且灵活地使用 [5]。利用可用资源，云服务提供商可以产生更多收入来共享资源。他们可以创建一个虚拟组织，在其中建立联盟并向公共云用户提供服务。但是，联盟中如何共享资源和收入，以及哪种联盟结构对所有云服务提供商都可取，是关键问题。资源池如图 12.5 所示。

分层合作博弈模型由两个相互关联的合作博弈组成，用于分析数据中心所有者（即云服务提供商）支持内部用户并向公共云用户提供服务的决策。首先，在较低层级，开发了一个随机线性规划博弈模型，以研究给定云服务提供商群体（即联盟）的资源和收入共享。该博弈模型考虑了云服务提供商的随机内部需求，以确定最优服务，即可向公共云用户提供的可用虚拟机。这种随机线性规划博弈等价于线性规划博弈，其解可以作为合作的核心获得。其次，在较高层级，展示了联盟博弈的制定，云服务提供商可以形成群体以共享资源和收入。分析模型基于马尔可夫链，用于获得稳定的联盟结构 [5]。

#### 12.2.5.1 移动云业务模型中的经纪机制

分层云架构（SaaS、PaaS、IaaS）自然导致一种设计，即在每一层中，由“经纪人”介导相关各方之间的跨云联邦 [6]。CSP 之间的联邦导致消费者价值的增加。云业务模型与金融和制造业中经纪人介导的供应和服务交付相一致。

![](img/d3b5170e189cada47beca3ef7379bd74_311_0.png)

图 12.5 云计算服务中的资源池。（来源：Niyato, D. et al., Resource and revenue sharing with coalition formation of cloud providers: Game theoretic approach, Eleventh IEEE/ACM International Symposium on Cluster, Cloud and Grid Computing, 2011, pp. 215–224。）

![](img/d3b5170e189cada47beca3ef7379bd74_312_0.png)

图 12.6 云应用支持中的联邦与委托。（来源：Villegas, D., J. Comput. Sci. Syst., 78, 1330, 2012）

图 12.6 显示了由经纪人介导的实际联邦云结构 [6]。这里，展示了两个独立的云，它们支持从应用程序或 SaaS（位于平台或 PaaS 之上）到操作系统或 IaaS 的服务层产品。服务请求通过委托使用本地资源来完成，或通过联邦使用合作伙伴云提供的资源来完成。用户向应用层提交请求，应用层评估是否有足够的本地资源在指定时间内处理请求。如果应用层无法实现其服务目标，它可以选择通过提供相同服务的独立 SaaS 层提供商来完成请求，如水平箭头所示（即连接云 1 到云 2 的联邦）。结果返回给用户，仿佛由在云 2 中执行的应用程序本地生成。处于压力下的应用层还有一个通过委托增加容量的第二个选项。在这种服务抽象中，应用层与其底层协同工作以提供所需的计算需求。在委托中，应用层向本地云的 PaaS 层请求额外资源。更多资源的请求可以以多种方式完成，具体取决于当前云的可用性。PaaS 层可以将更多原始虚拟机的请求委托给本地 IaaS 层，并可以配置必要的平台软件。如果本地没有足够资源，PaaS 层可以尝试通过 PaaS 层的经纪从联邦中的另一个云获取资源。尽管从商业角度来看很有吸引力，但这种联邦云模型需要新技术才能高效运行。由于它是分层模型，设计的重要部分是保持各层之间的关注点隔离。例如，SaaS 应用程序在一定响应时间内向客户交付结果。它知道满足交付时间所需的总处理和网络传输。但是，应用程序不需要知道底层基础设施的细节。

联邦模型如图 12.7 所示。为此，使用了天气研究与预报（WRF）SaaS。WRF 是一种批处理模式服务，客户请求以指定详细程度/分辨率对某个区域进行天气预报。它为云托管提供了一个良好的案例研究，因为它是一种高性能计算应用程序，私营和政府机构希望通过云服务利用其联合资源。在这里，一个站点在 SaaS 层向客户托管 WRF 接口，当需要满足性能要求时，额外的 PaaS 或 IaaS 资源将置于该站点的控制之下。

![](img/d3b5170e189cada47beca3ef7379bd74_313_0.png)

图 12.7 经纪机制的概念模型。（来源：Villegas, D., J. Comput. Syst. Sci., 78, 1330, 2012）

用户请求 CSP（即 CSP-1）运行名为 Weather Report Forecast 的应用程序，并提供所需规格，如分辨率、持续时间和可负担成本。请求由 CSP-1 的 SaaS 层接收。SaaS 层中的“应用请求转换器”将用户请求转换为资源需求。如果所需资源在 SaaS 层不可用，它将请求传递给本地 PaaS 层以查找额外资源，PaaS 层再次将更多资源的请求委托给本地云的 IaaS 层以提供所需的计算需求。经过所有这些步骤后，如果仍然没有足够资源来满足要求，IaaS 层将通过“经纪人”在云联邦中查找其他云（例如 CSP-2、CSP-3）。

#### 12.2.5.2 经纪即服务

通过云经纪人联邦多个云，以扩大资源池并扩展资源组合。云经纪人执行仲裁或互操作性相关任务以联邦资源。云经纪人的主要目的是帮助客户根据客户需求选择最合适的 CSP 和服务 [7, 12]。经纪人拥有一个成本管理系统来处理商业服务 [7]，如图 12.8 所示。云经纪人拥有应用程序编程接口 (API) 和标准抽象 API，用于管理来自不同云的资源。另一个抽象 API 用于与客户就云服务设施进行谈判。

![](img/d3b5170e189cada47beca3ef7379bd74_314_0.png)

图 12.8 经纪人的架构和通信场景。（来源：Aazam, M. and Huh, E.N., Advanced resource reservation and QoS based refunding in cloud federation, Proceedings of 33rd IEEE GLOBECOM, 2014, pp. 8–12）

每个模块都有其特定的实用性。云经纪人帮助 CSP 以服务形式部署其资源，用户在面向服务的架构中查找资源。云服务客户可以通过转码相关任务和匹配来访问 CSP。跨云网关提供互操作性和转码相关任务。云经纪人将合适的 CSP 分配给客户，并在资源消耗期间，观察用户对资源的利用情况以及服务提供商提供的 QoS。

#### 12.2.5.3 资源估计和定价模型

经纪人与 CSP 进行谈判。合同敲定后，客户即可获得服务。在这方面，经纪人必须预测资源消耗以提前分配资源。这使得消费时的效率得以实现。这种预分配是基于过去用户行为和未来使用概率的预测进行的 [10]。

##### 12.2.5.3.1 资源估计模型

所需资源按 [7] 计算如下：

```
R = \sum_{i=0}^{n} \{ C_{p_i} \{ (1 - P_i(\frac{L}{H_i})) - \sigma^2 \} (1 - A_i) \} \quad (12.1)
```

其中

\( R \in \{CPU, 内存, 存储\} \)

\( C_{p_i} \) 是所请求服务的基本价格

\( P_i(L/H_i) \) 是当前请求的相同资源的给定概率的平均值

\( \sigma^2 \) 是面向服务的放弃概率的方差





客户分为两种类型：

- 低放弃概率 P(L)，其中 0 < P(L) <= 0.5。
- 高放弃概率 P(H)，其中 0.5 < P(H) <= 1。

当客户首次请求服务时，P(L/H) 的值设置为 0.3，即 0.1 和 0.5 的平均值，也就是说，设置了低放弃概率。客户在利用资源时可能会有波动行为，这在进行资源分配决策时可能具有误导性。A_i 是根据用户平均总体放弃概率的历史记录分配给用户的常量变量，定义为

$$
A_i = \begin{cases} \left( \sum_{k=0}^{n} P_i \left( \frac{L}{H} \right)_k \right) P_i \left( \frac{L}{H} \right)_{last} & \text{where } k > 0 \\ = 0.3 & \text{where } k = 0 \end{cases} \quad (12.2) (12.3)
$$

借助方程 12.2 和 12.3，云经纪人可以估计资源需求。这有助于电源消耗管理。不同类型用户的资源分配如图 12.9 所示。

#### 12.2.5.4 定价与计费

放弃概率较低的客户请求的服务“Sr”的价格由 Jad 等人 [8] 给出

$D_{SP(L)} = \int_{0}^{t} (C_{p_t} + \mu_t + A * \beta)$ (12.4)

其中 \beta 是由经纪人设置的比率（例如，总资源的 15%）。

![](img/d3b5170e189cada47beca3ef7379bd74_315_0.png)

图 12.9 不同类型用户的资源预测。（来源：Aazam, M. 和 Huh, E.N., Advanced resource reservation and QoS based refunding in cloud federation, Proceedings of 33rd IEEE GLOBECOM, 2014, pp. 8–12。）

放弃概率较高的客户请求的服务“Sr”的价格由以下公式给出

$$
D_{SP(H)} = \int_{0}^{t} (C_{p_t} + \mu_t + A * \beta)
$$

其中低放弃概率 $\mu_L$ 和高放弃概率 $\mu_H$ 由以下公式给出

$$
\mu_L = \frac{(C_p * P_L)}{\delta}
$$

$$
\mu_H = \frac{(C_p * P_H)}{\delta}
$$

其中 $\delta$ 是 CSPs 从当前客户迄今获得的总利润。

从客户那里获得的利润越多，添加到该客户基本价格中的 $\mu$ 值就越小；也就是说，所请求服务的最终价格将越低。不同类型用户的服务价格如图 12.10 所示。

如果客户终止正在进行的服务，经纪人必须停止服务并将剩余金额退还给该客户。为了计算可退金额，经纪人必须考虑多种因素，例如客户消耗的总服务量、客户利用的资源、服务的价值以及服务器停机时间。因此，可退金额可表述如下：

$$
Y_i = Y_{im} + Y_{deg} + Y_{dt}
$$

其中

- $Y_i$ 是要退还的总金额
- $Y_{im}$ 是未利用资源的退款金额
- $Y_{deg}$ 是因服务质量下降而支付的退款
- $Y_{dt}$ 是因停机时间而支付的退款

![](img/d3b5170e189cada47beca3ef7379bd74_316_0.png)

图 12.10 不同类型用户的服务价格。（来源：Jrad, F. et al., SLA based service brokering in intercloud environments, CLOSER, 2012, pp. 76–81。）

已利用资源（$R_u$）与未利用资源（$R_{uu}$）之间的关系由以下公式给出

$R_{uu} = 1 - \left( \frac{R_u}{100} \right)$ (12.9)

因此，未利用资源的退款金额由以下公式给出

$Y_{un} = (R_{uu} * C_{pt}) - \left( \frac{\beta}{R_u} \right)$ (12.10)

由于并非总是能够按照 SLA 提供服务，CSP 必须向客户退款。金额计算如下：

$Y_{dq} = \left[ \left( \frac{Q_{SLA}}{Q_A} \right) * (C_{pt} - (Q_A * C_{pt})) \right] * \left( \frac{R_u}{100} \right)^2$ (12.11)

其中

- $Q_{SLA}$ 是 SLA 中承诺的质量
- $Q_A$ 是实际获得的质量

$Q_A$ 的值在 0.1 到 0.9 之间变化，其中 0.1 表示提供的最差服务，0.9 表示提供的最佳服务。SLA 始终承诺最佳 QoS，因此 $Q_{SLA}$ 的值始终为 0.9。在介绍 $Y_{dt}$ 之前，先讨论 SLA 中使用的一些大写术语，如下：

- 受影响客户比率（$C_A$）：这是按 IP 地址计算的受非计划服务中断影响的独立访客数与按 IP 地址计算的独立访客总数之比。
- 客户计划停机时间：这是由客户指定的停机时间，应从任何中断期计算中排除。
- 非计划停机时间：这是由于超出公司合理控制范围的任何条件或事件导致的总停机分钟数。
- 可用性（$M_A$）：这是通过将客户计划停机时间和非计划停机时间相加，然后从当月总分钟数中减去该总值得出的。
- 中断期（$M_{up}$）：这等于由非计划服务中断导致的停机分钟数。

由于停机带来的不便，CSP 必须向受影响的客户退款。金额计算如下：

$Y_{dt} = C_{pt} * \left[ \frac{(M_{up} * C_A)}{M_A} \right]$ (12.12)

因此，通过添加参数 $Y_{un}$、$Y_{dq}$ 和 $Y_{dt}$，确定总可退金额 $Y_t$，如图 12.11 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_318_0.png)

图 12.11 不同资源消耗的退款金额。

#### 12.2.5.5 系统模型与假设

云提供商提供 CPU、内存、存储和网络带宽等计算机资源 [6]。这些资源用于满足内部用户需求。

当内部需求小于容量时，在满足内部需求后，将额外资源提供给公共云用户。为了向内部用户提供服务，云提供商可以创建一个计算资源的逻辑池。

在此，云提供商的集合可用 I 表示。设 R_i 为云提供商 i \in I 的资源集，其中 R_i = {CPU, Memory, Storage, Network-bandwidth}。

提供给公共云用户的可用资源，即提供商 i \in I 的额外资源 r \in R_i，用 R'_i 表示。

在虚拟化技术中，所有应用程序都运行在虚拟机上。应用程序集用 A 表示，其中 a \in A，a 表示一个应用程序实例。支持一个虚拟机实例所需的类型 r 资源用 Q_r 表示。云提供商的资源不仅由内部用户使用，也由公共云用户使用。云提供商必须以所提供虚拟机的数量来提供服务。对于应用程序 a，在实际了解内部需求之前，所需虚拟机数量用 x_a 表示。这种服务称为承诺服务。

了解实际内部需求后，未利用资源可以以供应虚拟机的形式提供给公共云用户，应用程序 a 的虚拟机数量用 y_a 表示。这种服务称为附加服务。

云提供商必须决定承诺服务和附加服务中所供应虚拟机的数量。因此，收益（以收入计）得到最大化。

在没有完整信息且必须做出承诺服务决策时，提供商 i 对于应用程序 a 的内部需求（即所需虚拟机数量）被视为随机，并用随机变量 D_{i,a} 表示。

应用程序 a 的内部需求从集合 D_{i,a} = {D_{i,a}^1, ..., D_{i,a}^s, ..., D_{i,a}^{|D_{i,a}|}} 中取值，其中 D_{i,a}^s \in D_{i,a}，s 表示场景。需求 D_{i,a}^s 的概率用 P_r (D_{i,a}^s) 表示。

![](img/d3b5170e189cada47beca3ef7379bd74_319_0.png)

图 12.12 云提供商的活动图。（来源：Villegas, D., J. Comput. Syst. Sci, 78, 1330, 2012）

设 \( P_a^{comm} \) 为承诺服务中供应给公共云用户的每个虚拟机的价格，\( P_a^{add} \) 为附加服务中供应给公共用户的每个虚拟机的价格。

假设 \( P_a^{comm} \ge P_a^{add} \)，因为承诺服务中的服务时长长于附加服务，如图 12.12 所示。

此外，假设一旦虚拟机提供给公共用户，则不能由内部用户使用。因此，如果未能满足内部需求（即超额需求），提供商将按每个超额需求的虚拟机承担超额需求成本。

#### 12.2.5.6 云提供商之间的资源与收益共享

在此，讨论了一种随机线性规划博弈模型，以研究云提供商之间的资源与收益共享，其中内部需求是随机的。该博弈针对给定联盟 \( N \) 中的合作云提供商 \( i \)，即 \( i \) 属于 \( N\)，而 \( N \) 是 \( I \) 的子集。

价格最大化由 [5] 给出

$$
\max_{x_a, y_a, z_a} \sum_{a \in A} (p_a^{comm} x_a) + e_{id} \left( \sum_{a \in A} (p_a^{add} y_a - c_a^{end} z_a) \right) \\
\sum_{a \in A} (x_a + y_a + z_a) Q_a^i \le R^i - \sum_{a \in A} D_{i,a} Q_a^i, \\
\text{Subject to } r \in R_i, \underline{D}_{i,a} \in D_{i,a}, \\
x_a \ge 0, y_a \ge 0, z_a \ge 0
$$

其中

- \( x_a \) 是分配给内部需求（即承诺服务）的虚拟机数量
- \( y_a \) 是分配给公共用户需求（即附加服务）的虚拟机数量
- \( z_a \) 是分配给超额需求的虚拟机数量
- \( P_a^{comm} \) 是承诺服务中供应给公共云用户的每个虚拟机的价格
- \( P_a^{add} \) 是附加服务中供应给公共用户的每个虚拟机的价格
- \( c_a^{end} \) 是超额需求中供应的每个虚拟机的价格
- \( D_{i,a} \) 是随机变量 \( D_{i,a} \) 的期望，表示提供商 \( i \) 所有应用程序的综合内部需求





## 12.3 移动计算环境的商业模式

移动商业是由无线数据网络的出现创建的一个年轻且有前途的行业。移动商业模型由技术、应用、网络、服务、监管和最终用户组成，如图 12.13 所示 [3]。

移动商业世界的核心是具有移动性相关需求的用户。为了满足他们的需求，所需的必要且互补的支持模块如下：

- 技术：这为最终用户提供访问移动服务的硬件和软件基础设施。该领域的主要参与者是设备制造商和网络设备供应商。次要参与者是设备零售商、元件制造商以及操作系统和微浏览器提供商。
- 服务：用户可以通过其移动设备访问内容和应用程序。该领域的主要参与者是内容和应用程序提供商。
- 通信：这为最终用户提供通信服务，从而实现对移动服务的访问。主要参与者是移动网络服务提供商和互联网服务提供商。
- 用户需求：最终用户或消费者的需求最为重要，因为最终他们决定移动商业的成败。
- 监管背景：他们不直接参与服务，但对其他参与者有巨大影响。该领域的参与者包括政府、监管机构和标准化组织 [11]。

![](img/d3b5170e189cada47beca3ef7379bd74_320_0.png)

图 12.13 移动计算的业务框架。（来源：Durkee, D., Queue, 8(4), 20, 2010。）

## 12.4 服务提供商之间的合作

为了提高资源利用率并改善移动应用程序的性能，采用了 MCC。在 MCC 环境中（如图 12.14 所示），服务提供商合作创建资源池以支持移动应用程序 [2]。要使用资源池，采用准入控制机制用于优化公式以做出最优决策，并相应引入最优收益分成模型以在服务提供商之间分享收益。这里还开发了一个联盟博弈模型。

### 12.4.1 移动云计算模型

在 MCC 环境中，存在一组区域（即无线接入点的覆盖区域），用 [A] = {1, ..., A} 表示，其中 A 是 MCC 环境中的区域总数。一组接入点用 [B] = {1, ..., B} 表示，其中 B 是接入点的总数。区域 a ∈ [A] 中用户对接入点 b ∈ [B] 的可用性用 α_{a,b} 表示，如果区域 a 中的用户可以连接并使用来自接入点 b 的带宽，则 α_{a,b} = 1，否则 α_{a,b} = 0。在此 MCC 环境中提供了 P 个移动应用程序，移动应用程序集用 [P] = {1, ..., P} 表示。一组数据中心用 [D] = {1, ..., D} 表示，其中 D 是数据中心的总数。使用移动应用程序的用户对数据中心的可访问性用 β_{d,a,p} 表示，如果区域 a ∈ [A] 中使用应用程序 p ∈ [P] 的用户可以在数据中心 d ∈ [D] 的服务器上运行远程计算模块，则 β_{d,a,p} = 1，否则 β_{d,a,p} = 0。在 MCC 环境中，如图 12.14 所示，N 表示移动 CSP 的集合，K_{s}^{N} 表示提供商 s ∈ N 在接入点 b 处的预留带宽；K_{s}^{N} 表示提供商 s 在数据中心 d 预留的服务器数量；R_{p,s}^{d} 是应用程序 p 每个实例所需的资源。

![](img/d3b5170e189cada47beca3ef7379bd74_321_0.png)

图 12.14 移动云计算模型。（来源：Niyato, D. et al., Game theoretic modeling of cooperation among service providers in mobile cloud computing environments, Wireless Communications and Networking Conference, 2012, pp. 3128–3133。）

### 12.4.2 资源池模型

多个提供商合作并创建资源池以增加可用资源的数量。它在逻辑上由接入点的预留带宽和数据中心的服务器组成，以支持移动应用程序。令 \( S \subseteq N \) 表示一组提供商，即合作创建资源池的联盟。\( K_b^{low}(S) \) 和 \( K_d^{up}(S) \) 分别是给定联盟 S 中接入点 b 和数据中心 d 的总预留带宽和预留服务器总数。方程由 [3] 给出

\( K_b^{low}(S) = \sum_{s \in S} K_{b,s}^{low} \text{ and } K_d^{up}(S) = \sum_{s \in S} K_{d,s}^{up} \)

从资源池获得的收入在联盟中所有合作提供商之间汇总。提供商之间为创建资源池而形成的联盟会出现几个问题。首先，从资源池获得的收入必须在合作提供商之间共享。其次，提供商必须决定对资源池的贡献策略，即是扩展其容量以获得更高利润，还是不扩展。

## 12.5 基于 Weblet 的移动云计算模型

云是移动设备最有前途的服务模型。在 MCC 中，移动设备可以在云上执行其操作。基于 Weblet 的模型已解决了移动云服务的经济服务提供问题 [9]。

在基于 Weblet 的 MCC 中，服务节点管理虚拟镜像的加载和卸载。单个服务节点一次处理一个 Weblet：要么是来自现有移动云服务域的转移 Weblet 请求，要么是来自移动设备池的新迁移请求。每个虚拟镜像一次只能容纳一个 Weblet。服务节点处理三种类型的服务请求，如图 12.15 所示：

1. 新 Weblet 传输。接收或从移动设备或其他移动云服务提供域转移新的 Weblet 迁移请求。
2. 域内传输。现有 Weblet 在同一域内从一个服务节点传输到另一个服务节点。
3. 域间传输。Weblet 从当前移动云服务提供域传输到另一个域。

在基于 Weblet 的移动云服务模型 [9] 中，云提供大量虚拟镜像，尽管在现实中数量受限于云硬件配置容量。一个虚拟镜像分配给一个 CPU，且 CPU 一次只处理一个 Weblet。这种经济型 MCC 模型包含三种 Weblet 迁移类型。这些迁移根据其经济收益进行区分，其中域内 Weblet 传输通常比新 Weblet 迁移产生更高的经济收益。域间传输迁移意味着收入损失。除了经济收益，经济型 MCC 模型还需要考虑由于 CPU 占用产生的成本。该模型还必须考虑移动设备电池消耗与云服务使用费用之间的权衡。因此，在考虑所有条件的情况下确定总经济收益。

![](img/d3b5170e189cada47beca3ef7379bd74_323_0.png)

图 12.15 基于 Weblet 的移动云计算架构。（来源：Huang, D. et al., Mobilecloud: A secure mobile cloud framework for pervasive mobile computing and communication, Proceedings of Fifth IEEE International Symposium on Service-Oriented System Engineering, 2010）

## 12.6 移动云服务保险经纪

移动云保险是风险管理的积极举措，它为 MCC 服务提供商（如移动网络服务提供商、CSP 或应用程序服务提供商）的特定潜在故障或停机提供财务补偿保证。移动云服务保险是目前用于移动云经纪的一种新方法 [14]。在移动云服务领域，必须为订阅服务维持可接受的 QoS 和服务质量（QoE）标准，以达到所需水平。这些移动云服务的性能测量参数取决于客户预批准 QoS 的满足情况 [15–24]。QoS 与 SLA 中提到的内容出现偏差会导致移动云用户不满。在保证运行时 QoS 和 QoE 的移动云业务环境中，QoS 和 QoE 对客户关系管理和保留潜在客户群至关重要。有时，为了维持所需的质量水平，可能需要超出预算的额外成本。由于资源限制和其他运行时故障管理，还需要消费者级分类。通过这种客户级分类过程，服务



management for the premium consumers' QoS is ensured [25–38]. Adrija and Choudhury [14] have proposed inclusion of a novel service insurance tactic in the service broker as a component. The service insurances are expected to guarantee customer's satisfaction in the context of business aspects of the mobile cloud environment.

## 12.7 社交移动云计算的业务方面

In Chapter 8, we explored the architecture of social MCC. The convergence of the three major driving forces of mobile, social, and cloud has become the platform for new digital online business, which is the creation of new designs by blurring the offline world of business. Through big data analysis, business giants analyze the lifestyle patterns of users for selective advertisement. SMAC (social, mobile, analytics, and cloud) is the convergence of four technologies, which is currently driving innovations in the digital business world. Online business models for the social mobile cloud are used to transform conventional business using social media over mobile Internet and MCC. MCC exploits opportunities created by current technological advances to a major business advantage. The cooperative impacts of social technologies such as mobile Internet and cloud computing are creating new and incredible opportunities in business. They are also destroying unprepared or transforming industries and workers who are unwilling to or incapable of adapting. Business models for the social mobile cloud reveal a compelling view of how the social mobile cloud and new technology changes are playing key roles in the digital transformation of business and society, which are moving more quickly and cutting more deeply than any technology transformation ever seen [99].

### 12.7.1 对全球业务的影响

Social, mobile, analytics, and cloud create an ecosystem that allows a business to improve its operation and get closer to customers, which means maximum reach in minimum overhead. The structured or unstructured data generated by customers from mobile devices, sensors, social media, and web browsing have created new business models. The synergy created by social, mobile, analytics, and cloud together results in competitive advantage. The four components are shown in Figure 12.16.

### 12.7.2 SMAC组件的各自作用

Each of the four technologies has its individual impact on businesses:

- 1. Social: Social media provides businesses with new ways to interact with customers.
- 2. Mobile: Mobile technologies have changed the way in which people communicate, shop, and work.
- 3. Analytics: Analytics provide the knowledge of how, when, and where people consume a certain service.
- 4. Cloud: Cloud computing provides new ways to access the technology and data a business needs to respond and solve business problems.

The convergence of these four technologies has built a disruptive force, which has created an entirely new business model for service providers.

![](img/d3b5170e189cada47beca3ef7379bd74_325_0.png)

图12.16
用于商业优势的SMAC组件。

A media company named Netflix is a successful SMAC utilizer. Suppose a Netflix user streams a video clip for the Netflix cloud, say cricket match highlights, on his or her phone or tablet. That individual will have the option of signing into a Netflix account with Facebook's social login. After viewing a show, members are given multiple choices to provide remarks or feedbacks by rating the video with stars and writing reviews on social media. That data will be stored in the cloud. Netflix breaks down the analysis to a level such that its recommendation engine can provide suggestions for individual family members. This concept is known as “1:1 marketing.” This marketing should be the ultimate goal of each and every SMAC initiative. There are some issues about which to be worried in the SMAC technology, and the most important among them is security. The 1:1 marketing initiative collects data from different sources. These data may be purchased from data brokers, which may violate customer privacy and data sovereignty [40].

## 12.8 结论

In this chapter, various service models of MCC have been discussed in detail. In the MCC environment, it is assumed that some computing modules of mobile applications can run remotely on a powerful server in a cloud. Based on this assumption, the business model of cloud computing, cooperation among cloud providers, and the business model of cloud with federated version have been discussed. Finally, the economic models of MCC have been described along with the game theory based cooperation among mobile cloud providers. The insurance of mobile cloud-based environments is one of the key components of the success of BMCC. Broker-based fuzzy decision models are used nowadays based on the QoS and QoE of the mobile cloud user. Mobile cloud pricing depends on the QoE of the user and the security pricing of cloud-based mobile users. Dynamic pricing is desired over fixed pricing in the runtime environment. Price negotiation and auction in MCC are important for dynamic pricing to mitigate loss in real-time scenario. Mobile cloud insurance is a positive move toward risk management, which guarantees financial compensation for potential failures or downtime on the part of MCC service providers.

## 参考文献

- 1. A. Osterwalder 和 Y. Pigneur, 商业模式新生代：远见者、变革者和挑战者手册, John Wiley & Sons, Hoboken, NJ, 2010.
- 2. D. Niyato, P. Wang, E. Hossain, W. Saad, 和 Z. Han, 移动云计算环境中服务提供商合作的博弈论建模, 在《无线通信与网络会议论文集》, Paris, France, pp. 3128–3133, 2012.
- 3. D. Durkee, 云计算永远不会免费的原因, Queue, 8(4), 20, 2010.
- 4. M. Mihailescu 和 Y. M. Teo, 联合云上的动态资源定价, 在《第10届IEEE/ACM国际集群、云和网格计算会议论文集》, Melbourne, Australia, pp. 513–517, 2010.
- 5. D. Niyato, A. V. Vasilakos, 和 Z. Kun, 带有云提供商联盟形成的资源和收入共享：博弈论方法, 在《第11届IEEE/ACM国际集群、云和网格计算研讨会论文集》, Washington, DC, pp. 215–224, 2011.
- 6. D. Villegas, N. Bobroff, I. Rodero, J. Delgado, Y. Liuc, A. Devarakonda, L. Fong, S. M. Sadjadi, 和 M. Parashar, 分层服务模型中的云联合, 《云计算与系统科学期刊》, 78, 1330–1344, 2012.
- 7. M. Aazam 和 E. N. Huh, 云联合中的高级资源预留和基于QoS的退款, 在《第33届IEEE GLOBECOM论文集》, Austin, TX, pp. 8–12, 2014.
- 8. F. Jrad, J. Tao, 和 A. Streit, 基于SLA的云间环境服务代理, 在《CLOSER》, Porto, Portugal, pp. 76–81, 2012.
- 9. D. Huang, X. Zhang, M. Kang, 和 J. Luo, MobiCloud：为移动计算和通信构建安全云框架, 在《第57届IEEE国际SOSE研讨会论文集》, Nanjing, China, June 4–5, pp. 27–34, 2010.
- 10. H. Liang, D. Huang, 和 D. Peng, 论经济移动云计算模型, 在 J. Y. Zhang, J. Wilikiewicz, 和 A. Napateng (编), 《移动计算、应用与服务》, Springer, Berlin, Germany, pp. 329–341, 2012.
- 11. G. Campanovo 和 Y. Pigneur, 应用于移动业务的商业模式分析, 在《ICEIS》, Angers, France, vol. 4, pp. 173–183, 2003.
- 12. M. Aazam 和 E.-N. Huh, 用于云间通信的云间媒体存储和媒体云架构, 在《第七届IEEE CLOUD论文集》, Anchorage, AK, June 27–July 2, pp. 982–985, 2014.
- 13. Amazon Web Services, 2015. http://aws.amazon.com.
- 14. B. Adrja 和 S. Choudhury, 服务保险：云代理中的一种新方法, 在 R. Chaki 等人 (编), 《应用计算与安全系统》, Springer, New Delhi, India, pp. 39–52, 2015.
- 15. C. M. Lawler, 云服务代理模型——高效云利用的可持续治理, 《绿色IT云峰会》, Washington, DC, Sheraton Premier, Tysons Corner, 18, 2012.
- 16. M. M. Hassan, B. Song, 和 E. N. Huh, 面向市场的动态协作云服务平台, 《电信年鉴》, 65, 669–688, 2010.
- 17. 云漏洞工作组, 云计算安全漏洞事件：统计概览, 《云安全联盟》, USA, UK, Singapore, 2013. https://cloudsecurityalliance.org/group/cloud-vulnerabilities/.





- 18. S. Pearson 和 A. Benameur，云计算引发的隐私、安全和信任问题，载于 IEEE 第二届云计算技术与科学国际会议（CloudCom），印第安纳波利斯，IN，第 693–702 页，2010 年。
- 19. D. Catteddu，云计算——信息安全的收益、风险与建议，欧洲网络与信息安全机构，德国柏林，2012 年 12 月。
- 20. D. Gmach, J. Rolia, L. Cherkasova, G. Belrose, T. Turicchi, 和 A. Kemper，资源池管理的综合方法：政策、效率与质量度量，载于 IEEE 可靠系统与网络国际会议，安克雷奇，AK，第 24–27 页，2008 年。
- 21. A. N. Toosi, R. N. Calheiros, R. K. Thulasiram, 和 R. Buyya，在联邦云环境中提高 IaaS 提供商利润的资源配置策略，载于 IEEE 高性能计算与通信国际会议，班夫，阿尔伯塔省，加拿大，第 279–287 页，2011 年。
- 22. B. T. Ward 和 J. C. Sipior，云计算的互联网管辖权风险，信息系统管理，27(4)，334–339，2010 年。
- 23. R. Farrell，保护云端——治理、风险与合规问题至高无上，信息安全期刊：全球视角，19(6)，310–319，2010 年。
- 24. A. Cidon 等，Copysets：降低云存储中数据丢失频率，在 2013 年 USENIX 年度技术会议上发表，USENIX，圣何塞，CA，第 37–48 页，2013 年。
- 25. C. Wang 等，云计算中数据存储安全的隐私保护公共审计，载于 IEEE INFOCOM 论文集，圣地亚哥，CA，第 1–9 页，2010 年。
- 26. M. Jensen 等，论云计算中的技术安全问题，载于 IEEE 云计算国际会议，CLOUD ’09，班加罗尔，印度，第 109–116 页，2009 年。
- 27. D. Jamil 和 H. Zaki，云计算安全问题及对策，工程科学与技术国际期刊（IJEST），3(4)，2672–2676，2011 年。
- 28. T. F. Fortis, V. I. Munteanu, 和 V. Negru，迈向云治理的步骤：一项调查，载于 IEEE ITI 第 34 届信息技术接口国际会议论文集（ITI），卡夫塔特，杜布罗夫尼克，第 29–34 页，2012 年。
- 29. M. Bezuidenhout, F. Mouon, 和 H. S. Venter，社会工程攻击检测模型：SEADM，载于 IEEE 南非信息安全会议（ISSA），桑顿，约翰内斯堡，第 1–8 页，2010 年。
- 30. H. Raj 等，隔离增强型云服务的资源管理，载于 ACM 云计算安全研讨会论文集，纽约，第 77–84 页，2009 年。
- 31. A. Bakshi 和 B. Yogesh，使用虚拟机中的入侵检测系统保护云免受 DDoS 攻击，载于 ICCSN’10，IEEE 第二届通信软件与网络国际会议，新加坡，第 260–264 页，2010 年。
- 32. 云计算许可：买家需谨慎，2015 年。http://searchcloudcomputing.techtarget.com/feature/Cloud-computing-licensing-Buyer-beware.
- 33. N. Cordell，云中的知识产权，Allen & Overy LLP，英国伦敦，2013 年 5 月。
- 34. M. Vrable, S. Savage, 和 G. M. Voelker，Cumulus：文件系统云备份，ACM 存储事务（TOS），5(4)，14，2009 年。
- 35. A. Marinos 和 G. Briscoe，社区云计算，载于 M. G. Jaatun, G. Zhao, 和 C. Rong (编)，云计算，Springer，德国柏林，第 472–484 页，2009 年。
- 36. C. Evangelinos 和 C. Hill，面向并行科学 HPC 应用的云计算：在 Amazon EC2 上运行耦合大气-海洋气候模型的可行性，Ratio 2，载于云计算及其应用第一届研讨会，芝加哥，IL，第 2–34 页，2008 年。
- 37. D. Niu 等，面向点播应用的质量保证云带宽自动缩放，载于 IEEE INFOCOM，2012 年。
- 38. H. Crowe, W. Chan, H. Leung, 和 H. Pili，云计算企业风险管理，特雷德威委员会赞助组织委员会，2012 年 6 月。
- 39. T. Shelton，社交移动云商业模式：利用社交媒体、移动互联网和云计算转型您的业务，John Wiley & Sons，霍博肯，NJ，2013 年。
- 40. 移动云对您的业务意味着什么，2015 年。http://www.content-loop.com/mobile-cloud-means-business/.

# 13 移动云计算的应用

![](img/d3b5170e189cada47beca3ef7379bd74_329_0.png)

### 摘要

移动云计算（MCC）是一项新兴技术，在移动学习、车辆监控、数字取证分析、生物识别等方面有许多应用。借助 MCC，存储和数据处理在移动设备之外、云端内进行。MCC 克服了传统移动学习、移动健康监测和移动游戏的多种缺点，例如带宽低、速度有限以及存储容量有限。本章将讨论 MCC 的各种应用。

### 关键词：

取证云，移动学习，生物识别应用，车辆监控，上下文感知。

## 13.1 引言

MCC 是将移动计算集成到云环境中。随着移动应用的快速增长和云计算概念的出现，MCC 已被开创为移动服务的潜在技术。MCC 是一项有前景的技术，允许在移动设备之外以及云端中集中且强大的计算平台上进行数据处理和存储。MCC 使移动设备能够将其应用卸载到云端，极大地丰富了移动设备上的应用类型，并增强了应用的服务质量（QoS）[1]。云提供了几乎无限的资源，用户可以按需使用。云中的服务可以通过客户端移动设备的 Web 浏览器，通过无线网络连接访问。这为移动设备带来了可观的节能效果和存储需求的减少，为云提供商和用户提供了经济优势。用户移动性和无线访问模式的概念为 MCC 带来了移动性管理、QoS、能源管理以及安全和隐私问题等某些挑战。本章已描述了 MCC 的不同应用。

MCC 的应用可根据以下标准进行分类：

- 维护用户数据的安全性和隐私性：通过使用移动云，用户可以决定哪些信息可以公开，哪些信息应保持私密。
- 感知能力：移动设备可以用作传感器。传感器可以感知多种环境属性的状态，例如温度、湿度和血压。传感器信息可以稍后发送到云端。通过访问云端，不同地点的不同用户可以访问这些数据。
- 健康监测：通过使用传感器，个人健康信息可以通过移动设备捕获并发送到云端。访问云端中这些数据的健康中心可以向用户提供建议，以改善其健康状况。移动设备也可以充当传感器，并可用于个人健康监测。
- 可靠性和数据存储：移动云保护用户数据，并在存储设备发生故障时进行恢复。
- 感知即服务：移动云提供平台、基础设施和软件即服务。因此，用户可以轻松使用不同的应用，兼容性问题很少。
- 个人信息安全：云中存在的虚拟机借助安全搜索引擎确保更高的安全性。

## 13.2 云移动媒体应用

MCC 借助云服务器和存储的功能，以及移动设备和移动连接的便利，支持移动应用。云移动媒体（CMM）使移动设备上的无处不在的多媒体应用成为可能。CMM 应用程序使移动用户能够从其移动设备访问媒体。云移动游戏（CMG）是一种密集型 CMM 应用，需要高计算和移动带宽。多媒体库拥有海量信息，用于文本、音频、图形、视频和动画方面的通信。随着技术的惊人进步，人们期望更多，并且希望随时随地获得服务。





#### 13.2.1 Architecture

CMM 的异构应用可以通过利用云计算及其存储资源来提供。它们面向不同类型的消费者。本节描述了移动设备与云服务器之间端到端控制和数据流的总体架构（图 13.1）。CMM 应用依赖于位于公有云、私有云或混合云中的基础设施即服务（IaaS）和平台即服务（PaaS）功能。要访问这些应用，CMM 的一个实例存储在用户的移动设备中，该设备提供手势、触摸屏、语音和文本等合适的用户界面设施，允许用户与在云中运行的应用进行交互 [2]。从移动设备，上行链路通过 Wi-Fi 接入点或蜂窝无线接入网（RANs）将控制命令传输到适当的网关，例如分组数据网关（PGW）和服务数据网关（SGW），这些网关位于移动核心网（CNs），之后数据最终发送到互联网云。通过 CNs 和 RANs 传输下行链路，云端产生的多媒体数据被发送到移动设备。数据可以是任何应用的处理结果，或从云存储资源中检索。此后，CMM 客户端对结果进行解码并在移动设备的显示屏上显示。

基于音频和视频流的服务用于 CMM 应用程序。这些服务受益于云计算资源，用于执行编码、转码和翻译等高要求的计算任务，以便将应用程序调整到不同的设备和网络 [2]。热门视频以不同分辨率和比特率缓存，以降低计算成本。基于云的音频/视频服务不仅降低了初始资本支出，还提供了云计算资源的弹性，以便以经济有效的方式应对可变的高峰需求。

CMM 应用的一个特殊类别是“基于云的渲染”。它可以显著增强移动用户的媒体实践。在移动能力的基础上，最新 3D 可视化和多视图渲染技术日益增长的需求之间产生了差距。在云计算的支持下，这可以得到改善，应用程序可以在平板电脑等移动设备上运行。在云端而不是移动设备上执行所有渲染技术，使用户能够运行早期仅面向高端 PC 用户的特色互联网游戏。这还允许用户参与丰富的增强现实和多视图沉浸式体验，这些体验正在为 PC 用户开发。云架构中需要多核图形处理单元和合适的软件，以支持高并发基于云的渲染应用程序的开发。在 CMM 中，命令从移动设备发送。作为响应，云端通过无线网络渲染并传输视频到移动设备。

由于游戏会话期间视频传输，显著的额外带宽和快速响应时间导致服务提供商的高运营成本。网络因大量流量而过载。因此，视频质量变差，且由于分层数据计划，移动订户支付的费用增加。

Wang 和 Dey [2] 描述了一种自适应渲染方法。图形渲染的过程是从图形场景文件生成图像，该文件通常由几何、纹理、着色、照明和视点信息组成，用于描述虚拟场景。渲染参数在渲染设置阶段配置。在 CMM 中，每个渲染设置都会引入通信复杂性和计算复杂性。第一原则是减少图形场景文件中的对象数量，因为并非所有对象都是玩游戏所必需的。在大型多人在线角色扮演游戏中，参与者只需操作一个对象：他在游戏虚拟世界中的化身或代表。移除花朵、岩石和小动物等对象不会妨碍游戏，图形计算和复杂性的负载也随之降低。第二原则是渲染操作直接影响复杂性。为可用的云服务器计算资源和网络带宽找到最佳渲染设置是耗时的。此外，自适应渲染设置应根据频繁变化的网络和服务器条件进行执行。为克服这一冲突，渲染自适应技术分为两部分：在线步骤和离线步骤。离线步骤将说明并预先确定不同复杂度级别的最佳渲染设置。因此，针对网络和服务器资源的变化，在线步骤可以实时选择和更改渲染设置。

## 13.3 Biometric Application

移动设备可以扫描指纹、面部或虹膜等生物特征证据，并将扫描文件发送到实验室进行处理。借助云计算，信息可以得到处理，云计算支持更快计算的资源。

### 13.3.1 Face Recognition

各种技术根据其提取的特征的方式和种类以及所采用的学习算法进行分类。MCC 可扩展系统架构用于上下文感知导航，利用资源的计算能力，由云计算提供商以及互联网上可用的丰富位置特定资源提供 [3]。它包括云中的面部识别器，输入来自集成到太阳镜中的摄像头模块。面部识别器基于 Viola-Jones AdaBoost 特征（VJ）。该算法实时检测面部的存在以帮助社交互动，但无法识别特定面部。

面部识别分为三个阶段：面部检测、从文件中提取合适的特征，以及将特征与数据库匹配以进行验证和识别。如果某人在手机联系人列表中且关联了其照片，手机应用程序可以识别从手机摄像头拍摄的照片中的人。云技术和社交网络可用于识别摄像头拍摄的照片中带有 Facebook 账户联系人的人。图 13.2 显示了生物特征应用程序的架构。

### 13.3.2 Fingerprint Recognition

在法医学中，指纹识别是刑事司法的重要阶段。每个国家的犯罪分支都已建立指纹数据集 [3]。在移动生物特征系统中，指纹识别用于数字交易登录。指纹验证技术比指纹识别更容易。借助移动设备扫描指纹并将其发送到云端。在云计算中，指纹数据库存储在云服务器中。扫描的指纹与该数据库进行比对以进行识别。对于指纹检测，提出了一种基于相位平面中 2D 傅里叶展开（FOMFE）的指纹方向模型 [3]。

![](img/d3b5170e189cada47beca3ef7379bd74_333_0.png)

**图 13.2** 生物特征应用程序架构。（来源：Stojmenovic, M., Mobile cloud computing for biometric applications, Fifteenth International Conference on Network Based Information Systems, Melbourne, Australia, 2012, pp. 654–659）

## 13.4 Vehicle Monitoring

### 13.4.1 Mobile Vehicular Cloud

移动车载云用于车辆监控系统，该系统由作为车辆的移动节点和作为后端处理服务的云计算组成。在车载云中，主要应用包括安全驾驶、城市感知、内容分发、移动广告和智能交通。例如，车辆通过传感器（例如，拥堵、路面状况、周围汽车、环境视频片段、广告等）获取信息。它们交换并本地保留数据，因为数据的本地相关性和海量使得互联网上传不具吸引力。其他车辆或互联网用户可以通过适当的索引和范围在车载云中搜索数据。该云上还将进行大量计算。例如，可以计算整个城市拥堵图、计算城市污染图、协作重建事故或犯罪现场的图片/视频、协调识别可能的恐怖威胁等。以下各节将讨论两个应用。

#### 13.4.1.1 Route Tracking

一种名为 MobEyes 的新型移动传感器中间件支持主动式城市监控应用。无线车辆配备了各种传感器和视频摄像头。传感器检测事件并触发相应的应用程序。MobEyes 处理和分类感知数据。车辆间路由也是其组成部分之一。感知数据本地存储，车载处理器提取所需数据，例如车牌、坐标位置等 [4]。这些摘要会定期在云中分发。可以使用 MobEyes 实现车辆跟踪应用程序。在此应用中，警察代理可以利用收集的摘要重建车辆轨迹。警察节点通过车辆间路由从车辆获取信息。该应用可用于监控涉嫌用于恐怖目的的车辆。该应用面临的挑战包括目标数量增加、定期上传新摘要以及按需将信息交付给代理。

#### 13.4.1.2 Traffic Management

最佳路线信息会传达给驾驶员，以便他们避开拥堵。如果所有车辆都收到关于某条路线的相同信息，它们会同时前往同一条路线。这个问题称为路由振荡问题。为克服此问题，车辆中配备了导航器。导航器的选择取决于驾驶员档案和车辆类型。使用移动车载云，导航器应用程序可以学习即时交通流量，并向驾驶员传递差异化的路线信息。它避免了路由振荡问题。最优路线由导航器确定并发送到车辆。在云端，实现了导航服务器。它从每个车载导航器消息携带的目的地 ID 计算交通模式 [4]。服务器估算路段负载和延迟，构建交通负载图和模式矩阵。它计算最优增量路线，并将此类路线分发到车载导航器。车载导航器与导航服务器之间的交互有助于在众多路线之间实现负载平衡。该应用是车载云与互联网云协同作用的良好示例。特别是，路段交通拥堵的感知是在车载云中完成的。





通过报告时间和GPS位置的连续快照，根据车载导航仪从导航服务器接收的指令来实现路由执行。导航服务器在互联网云中实现，负责其余工作。它根据每个车载导航仪消息中携带的目标ID计算交通模式，确定最佳增量路由，并将此类路由分发给车载导航仪。

## 13.5 无处不在的取证分析

数字取证是从计算机和数字存储介质中查找法律证据的过程。有许多商业和开源工具用于数字取证调查。当前的取证调查需要对多个设备和先前案例进行相关性分析。考虑到MCC的优势，基于MCC的取证服务可能是解决当今取证工具所面临问题的一个良好方案。典型的取证工具包括用于检查介质上数据的许多功能，例如Windows注册表审查、密码破解和关键字搜索。当今运行在单个系统上的工具在取证调查方面存在局限性，因为它们需要极长的时间和计算能力来分析不断增长的数字设备大小。此外，操作系统和文件格式的激增通过大幅增加数据利用的复杂性和工具开发成本，造成了另一个问题。当前的取证调查需要对多个设备和先前案例进行相关性分析。取证云已被开发，以显示在取证分析中具有更多可行性。

### 13.5.1 无处不在的协作分析

许多调查人员使用大量设备，例如手机、个人电脑或笔记本电脑，每个设备最容易运行不同的操作系统并包含特定数据和内容。这使得调查人员难以轻松跨设备访问或共享证据数据，或维护统一数据。通过与其他检查员合作并共享证据[5]，可以提高取证调查的生产力。基于云计算的移动取证分析使协作调查可以随时随地进行。通过开发基于云计算的取证服务框架，可以提供基于行为分析和相关性分析的数据可视化，并支持基于移动的取证环境。

### 13.5.2 取证云

数字取证调查技术正在快速变化，当今的数字取证工具在系统性地应对挑战方面存在一些问题。一种称为取证云的新概念已被开发为数字取证的新平台，如图13.3所示[5]。取证云的目的是通过将技术与调查分离，使取证检查员能够专注于调查过程。为了实现这一概念，应满足以下要求：

- 对成像、分析和搜索、密码破解等基本取证功能进行高速处理等。
- 支持用户移动性
- 安全数据访问

![](img/d3b5170e189cada47beca3ef7379bd74_336_0.png)

图13.3 取证云架构。（来源：Lee, J., 基于移动云计算的无处不在的取证分析，第三届多媒体信息网络与安全国际会议，上海，中国，IEEE，2011年，第572–576页。）

#### 13.5.2.1 框架设计

本节介绍了用于实现基于云计算的移动取证分析的框架。重要应用之一是基于取证索引的搜索。虽然构建数据库需要很长时间，但查询处理和响应查询所需时间较短。该框架有四层：平台层、数据处理层、前端层和客户端层。

##### 13.5.2.1.1 平台层

平台层位于框架底部，由分布式系统组成。特别是，安装了Apache Hadoop来管理分布式系统。Hadoop为可靠且可扩展的分布式计算提供了各种功能。在Hadoop上开发的应用程序可以轻松迁移到云上的其他Hadoop系统。例如，可以在Amazon EC2和S3上运行Hadoop。由于Amazon Elastic MapReduce服务的可用性，基于Hadoop的应用程序可以在该服务上执行，无需任何更改。

##### 13.5.2.1.2 数据处理层

该层包含许多用于建立取证分析应用程序的模块。有N-gram分词器和模式分析器用于创建索引标记。文件过滤组件用于从各种文件格式（如.pdf、.doc、.zip等）中提取纯文本。此外，虚拟文件系统库对于挂载和处理取证镜像至关重要，取证镜像是通过将完整驱动器内容镜像到文件并考虑校验和值以确认镜像文件完整性的过程获得的。倒排索引是一种索引数据结构，数据通过映射存储在数据库文件或一组文档中。生成和导航倒排索引结构是索引搜索过程的重要部分。

支持分布式计算的倒排索引组件对于对海量数据进行快速全文搜索是必需的。提供了用户身份验证和访问控制等安全解决方案，因为安全可能是移动设备上数字取证调查的一个严重问题。此外，还需要其他用于异常处理和系统保护的组件，以提供一致的分布式计算。

##### 13.5.2.1.3 前端层

为了支持各种应用程序，前端层中存在许多服务器。客户端向服务器发送应用程序请求，服务器向客户端返回合适的结果。

##### 13.5.2.1.4 客户端层

客户端层中有三种类型的最终用户：用于实验室分析的Windows应用程序、用于远程分析的Web应用程序以及用于无处不在分析的移动应用程序。

## 13.6 移动学习

移动学习（M-learning）系统由移动设备和云计算组成，用于支持教育系统。M-learning的主要目的是用户可以随时随地从集中但共享的资源中获取信息，无需任何费用即可阅读。M-learning是一种安排，用户可以通过任何资源学习任何主题，而无需将所有内容都存储在其设备上。基于付费，可以利用云数据中心的服务，从任何远程地区通过手机学习首选主题[6]。

### 13.6.1 移动学习流程

人们必须先注册才能从云端访问M-learning系统，并通过Web学习使用规定。M-learning也可以作为应用程序下载并安装在移动设备上。人们可以通过GPRS/Wi-Fi从云端访问信息。用户可以在各种主题中选择特定主题。数据可能是文本文档、音频和视频文件，这些数据将从云端缓冲到移动用户，并根据移动设备的内存容量可用性下载到移动设备上。M-learning的两个重要部分是云模型和客户端模型[6]。

#### 13.6.1.1 云模型

与大型数据库关联的M-learning服务器位于云端。注册用户通过其PDA访问云端。这样一来，在身份验证检查之后，所需信息会根据客户端请求从服务器共享。移动学习的流程如图13.4所示。存储用于缓存数据并在客户端之间分发信息。内存管理是指组织和管理从云端到移动订阅者的数据。进程层与安全防火墙和内存管理进行交互。

#### 13.6.1.2 客户端模型

客户端模型描绘了用户端。注册用户被允许下载应用程序并安装在其手机上。用户借助设备中的GPRS/Bluetooth/Wi-Fi连接到云端。他们搜索不同的科目，并根据自己的兴趣领域选择主题。与该主题相关的所有信息都下载到他们的



![](img/d3b5170e189cada47beca3ef7379bd74_338_0.png)

图 13.4 移动学习云计算的处理流程。（转载自 Rao, N.M. 等人，Int. J. Adv. Comp. Sci. Appl., Vol. 1, 2010年12月）

用于阅读的手机。图 13.4 显示了从云数据中心到手机的数据传输。订阅者从云数据存储中选择一个主题进行检索，并将下载或检索到的信息保存在他们的手机中。

## 13.7 远程显示

远程显示是一种技术，其中应用程序的所有高级处理部分在云端执行，用户可以使用移动设备上的网页浏览器访问最终结果。该技术的主要关键字是源和汇。源是处理执行的位置，汇是显示结果的设备。如图 13.5 所示，视频和音频首先在源端播放和编码，然后发送到用户设备，其中编码部分被解码并在浏览器上显示。

远程显示在云端提供按需访问，而不是使用移动设备来处理数据和复杂的计算模块。它有助于扩展移动操作系统的边界。由于所有应用程序都在云服务器上运行，用户的移动设备与应用程序没有直接联系。它帮助开发人员以较低成本创建程序。任何应用程序只创建一个版本，并由所有用户使用。该技术的服务质量（QoS）取决于用户移动设备视频屏幕的质量。程序和硬件成本降低。开发人员有机会以低成本组装程序。移动云提供商构建远程屏幕图像（RSI）以运行不同应用程序的各种服务。这些被称为虚拟机。稍后接收相关服务的结果后，RSI在屏幕上收集并排序这些结果。屏幕被捕获并发送到用户的移动设备 [7]。

![](img/d3b5170e189cada47beca3ef7379bd74_339_0.png)

图 13.5 远程显示技术。

## 13.8 上下文感知导航系统

为了安全导航，盲人必须能够检测道路上的附近障碍物和路缘，还必须学会检测建筑物内的楼梯、解读交通模式、找到公交车站并知道位置。因此，他或她必须完全了解其生活环境的上下文。他或她必须能够追踪个人物品。现有的盲人和视障人士导航系统未能解决上下文感知和安全的重要方面 [8]。这些系统中的大部分严重依赖底层基础设施。当基础设施不可用时，它们就无用了。现有导航系统的另一个缺点是提供给用户的上下文信息有限或缺失。MCC环境可以提供这样的上下文感知导航系统，其架构如图 13.6 所示。在这个系统中，与太阳镜集成的摄像头模块捕获视觉上下文数据。该集成设备通过蓝牙与手机连接。手机中集成了语音设备，该设备接收用户的命令。

![](img/d3b5170e189cada47beca3ef7379bd74_339_1.png)

图 13.6 上下文感知导航系统架构。

上下文感知指导通过云端和用户移动设备上的计算实现。移动设备集成了指南针和GPS定位器。云端保留用于执行不同任务，例如精细位置信息、室内路线规划、室外路线规划和对象识别。

## 13.9 增强型健康应用的云计算支持

对于移动健康信息的传递、访问和通信，移动设备被视为主要平台 [9]。然而，移动设备面临计算和电源供应限制等多种挑战。移动设备无法运行重型多媒体和安全算法，因为它们的计算能力有限且运行在小电池上。云计算提供以分布式、无处不在和普遍的方式管理信息数据的功能。因此，如果移动设备与云集成，可以管理存储、远程访问和计算等多个问题。该架构也可以实现在医疗保健应用中，如图 13.7 所示。使用所提议的系统，可以构建一个用于医疗数据存储、更新和检索的环境。在云计算的前端界面中，用户直接与云通信，从而允许管理存储内容。该架构由三个模块组成：

- 1. 患者模块：患者是此应用程序的最终用户。有效患者必须先订阅才能使用此应用程序的所有功能。患者需要发送必要的注册文件以进行订阅。
- 2. 管理员模块：管理员是具有医学背景的人。管理员的功能如下：
  - a. 生成唯一患者ID：在验证新用户的所有文件后，管理员将用户注册为授权客户，并发送唯一患者ID以供未来登录。
  - b. 使用患者ID进行身份验证：将来患者想要再次登录时，管理员首先验证输入的患者ID。

![](img/d3b5170e189cada47beca3ef7379bd74_340_0.png)

图 13.7 基于云的移动医疗系统架构。（来自 Sutar, P.B. 和 Kulkarni, B.P., Int. J. Eng. Innov. Technol., 2(1), 139, 2012）

- c. 更新云中的数据：患者不能更新或对存储在云中的数据进行任何修改。只有管理员有权更新云的数据以实现数据安全。
- d. 账户管理：所有注册客户的账户由管理员管理，管理员拥有与患者账户相关的所有信息的备份。
- e. 计费问题：为了访问云，客户或患者需要支付费用。所有计费问题均由管理员处理。
- 3. 云模块：云存储患者记录并执行计算。

基于云的移动医疗系统的优势如下：

- • 从患者角度：使用此系统，患者在不同地点看另一位医生时不需要每次都携带所有记录和病历。通过使用此应用程序，患者可以随时随地访问数据。

- • 从医院角度：与将重要数据存储在任何本地数据库相比，将其存储在云端更安全，因为云是一个分布式系统。因此，医疗中心可以将所有与患者相关的信息存储在云端。

### 13.9.1 使用MCC的基于小蜂窝的健康监测

在这个架构中，患者的健康信息由体感传感器捕获并发送到移动设备。从移动设备，这些信息被转发到移动设备注册的小蜂窝下。患者的健康信息与小蜂窝进行验证，并检查相应患者的健康状态是否正常。如果发现任何异常，则将该信息发送到云端。存储在云端的健康数据可以稍后由健康中心的医疗团队访问。团队可以立即采取适当行动。信息安全地传输到云端，并且通过使用小蜂窝维护数据隐私 [10]。系统的工作模型如图 13.8 所示。

![](img/d3b5170e189cada47beca3ef7379bd74_341_0.png)

图 13.8 使用MCC的基于小蜂窝的健康监测。（来自 De, D. 和 Mukherjee, A., Femtocell based economic health monitoring scheme using mobile cloud computing, International Advance Computing Conference, Gurgaon, India, IEEE, 2014, pp. 385–390。）




该系统的主要组件包括身体传感器网络（BSN）、微小蜂窝，即家庭节点基站（HNB）、移动台（MS）和互联网连接。如图 13.8 所示，移动用户和 HNB 通过 Uu 接口连接。HNB 通过 Iuh 接口连接到互联网和 HNB 网关（HNB-GW）。HNB 借助 HNB-GW 与核心网络连接。Iu-cs/Iu-ps 接口连接 HNB-GW 和核心网络。在 HNB 和 HNB-GW 之间维护了一个安全网关（SeGW）以实现安全数据传输。首先，安装在患者身体上的 BSN 捕获患者的健康数据，例如体温、加速度、心跳、血糖水平和血压。然后，这些数据被发送到 MS。MS 将这些数据发送到 HNB，HNB 将接收到的当前数据与存储在 HNB 内部数据库中的先前存储的阈值数据进行比较。如果在比较中发现任何异常，则 HNB 将这些数据发送到云端。所有这些数据都安全地存储在云端中。之后，健康中心访问这些数据并向患者提供适当的建议。

## 13.10 作为服务的感知

如今，传感器可以安装在任何移动设备内部。安装在移动设备上的传感器可以感知来自不同领域的不同类型的信息，例如医疗保健、环境监测和社交网络。从这个角度，可以引入一种新的“作为服务的感知”概念，如图 13.9 所示。这里，作为服务的感知云必须能够支持不同移动设备平台上的各种移动电话感知应用程序 [11]。

如图 13.9 所示，可以部署多个感知服务器来处理来自不同地点不同用户的感知请求。首先，云用户通过任何类型的移动设备上的 Web 服务器中的在线表单发起感知请求。然后，请求被转发到云中的感知服务器。请求被发送到一部分移动设备。相应的感知任务由这些移动设备完成。感知数据随后由感知服务器收集并存储在云数据库中。之后，感知数据被返回给请求者。该系统最有趣的部分是，移动设备用户不仅是可以从云端请求感知服务的云服务用户，也是可以根据其他云用户的感知请求完成感知任务的服务提供商。

![](img/d3b5170e189cada47beca3ef7379bd74_342_0.png)

图 13.9 作为服务的感知系统架构。

## 13.11 面向移动云计算的安全 Web 转介服务

万维网和超链接网页使 Web 浏览器成为最终用户的通用信息门户。最终用户使用多种服务，例如在线聊天、电子邮件和基于云计算的互联网服务。移动设备用户是攻击者或黑客的易攻击目标。为了欺骗互联网用户，攻击者很容易部署恶意钓鱼网站来泄露私人信息 [12]。增强加密的互联网协议，例如基于安全套接层（SSL）的 HTTP，即 HTTPS，已被广泛用于保护互联网用户免受攻击。然而，这些协议不足以保护互联网用户。由于人为错误，例如基于 SSL Strip 的中间人（MITM）攻击和基于 Web 的钓鱼攻击，可能会出现两个主要安全问题。在 SSL Strip 攻击中，每当用户在网页上输入用户名和密码时，用户名和密码都会以未加密格式传输给攻击者。在钓鱼中，可以使用假网站发现人类的弱点。为了针对钓鱼网站和基于 SSL Strip 的 MITM 攻击取得良好效果，存在多种技术。所有现有的安全技术都依赖于人为因素。通过使用移动云，可以为每个用户提供一个虚拟机。这种技术称为安全搜索引擎（SSE）。SSE 在客户端设备上不消耗电力或计算资源。SSE 充当个人安全代理。所有 Web 流量都通过 SSE 重定向。在 VM 中，SSE 可以使用 Web 爬虫技术验证 IP 地址。要检查给定的 URL，还使用钓鱼过滤器。SSE 可以通过返回安全检查的确定性答案来接受或拒绝 Web 请求，从而消除潜在的人为错误。该系统还可以通过使用私有和匿名共享缓存来保护用户隐私并提高性能。

## 13.12 移动多媒体存储

随着技术进步的步伐，移动电话的使用与日俱增，移动数据库的重要性也迅速增加。这种类型的数据库通常称为移动数据库系统，它在云端存储大量数据和信息，并可以通过互联网访问。多媒体数据库由图像、视频、音频和文本组成，因此需要大量存储空间和高速数据传输 [13]。这种数据库称为移动多媒体存储。移动多媒体存储有各种应用。移动多媒体存储中的所需数据可以通过移动网络随时随地访问。MCC 或多或少依赖于设备和网络的移动性以及互联网的及时性。如今，由于应用程序的稳健性和 MCC 的使用，人们可以将移动电话用作小型个人电脑。我们可以随时随地听音乐、备份任何照片、观看视频、访问信息，因为所有这些都存储在移动多媒体存储的云端。可以通过在浏览器中键入所需的 URL 轻松访问这些数据。这些数据还受到用户密码和各种加密算法的良好保护。这对于移动应用程序的开发和利用非常有帮助。MCC 面临的一个更大挑战是移动客户端和服务器之间相互通信的空间限制。图 13.10 说明了移动多媒体数据库（MMDB）以及移动云与其他组件（如移动设备、广播站和网络提供商）的交互。

![](img/d3b5170e189cada47beca3ef7379bd74_344_0.png)

## 13.13 移动云计算在国防领域的应用

国防部希望在战场上使用手持移动设备。通过使用这些设备，可以执行许多任务，例如图像识别、自然语言处理、决策制定和任务规划。例如，为了以高精度轻松识别关键目标，士兵可以佩戴具有物体识别功能的夜视仪。在物体识别应用中，识别目标的准确性和时间延迟是重要因素。准确性由物体识别算法控制。该算法需要高计算能力 [14]，但移动设备无法进行大规模计算，因此以高精度识别目标对象是一项重大挑战，因为在战争中时间至关重要。该领域存在的各种挑战如下：

- 1. 当我们想要访问海量信息（即大数据）时，计算时间会显著增加。
- 2. 战场上的移动设备通过卫星链路连接到远程服务器。这些链路的延迟远非可忽略。
- 3. 由于移动设备存储容量有限，它们只能利用本地可用资源。

所有这些挑战都可以借助 MCC 来解决，如图 13.11 所示。

在此架构中，移动设备可以拍摄观察对象的照片，并将图像随请求一起发送到云服务器。然后，服务器可以将此图像与其数据库中存储的图像进行比较。之后，它将匹配结果返回到移动设备。结果通过卫星传输。为了减少延迟，可以在移动设备和云之间使用云微数据中心进行数据预处理和缓存。移动设备将在高速链接的帮助下将图片发送到云微数据中心，云微数据中心执行部分或全部所需处理。如果云微数据中心不


![](img/d3b5170e189cada47beca3ef7379bd74_345_0.png)

图 13.11 国防领域中的 MCC 应用。

由于缺乏数据而无法执行所有处理，它通过卫星将剩余的计算请求发送到云端。云端处理请求并将响应发送回云小机。云小机随后将该请求发送到移动设备。

## 13.14 社交云中的应用

当今，互联网是连接数以百万计身处房间中的人们的主要媒介。这些互联网用户中的许多人通过 Facebook、LinkedIn、Twitter 等社交网站在线维护他们的关系。为了在人们之间共享信息和通信，社交网络已成为一个优秀的平台。它们也可以反映现实世界的关系。社交网络在日常生活中扮演着重要角色。Facebook 是社交网站的常见示例之一。社交网站作为构思和电子商务的重要平台。例如，一些组织和集成应用程序使用 Facebook 凭据进行身份验证，而不是使用自己的凭据 [15]。由于大量用户相互连接并通过这些网站共享信息，因此需要一个大型可信的存储空间。云可以提供这种存储空间，这被称为社交云。云环境提供计算的抽象。存储云扩展了存储受限设备的功能，并提供随时随地对数据的透明访问 [15]。图 13.12 说明了社交云架构。

如图 13.12 所示，互联网用户从他们的移动设备访问各种类型的社交网站。他们通过这些网站相互通信，并共享各种类型的重要信息。由于同一网站同时被大量用户访问，数据量非常大。这被称为大数据，必须保持安全。之后，这些信息被发送到 Web 和应用程序服务器，服务器将其转发到云服务器。Amazon EC2/S3、Microsoft Azure、Google App Engine 等商业云提供商，以及 Eucalyptus 和 Nimbus 等较小的开放云，提供对可扩展虚拟化资源的访问。

![](img/d3b5170e189cada47beca3ef7379bd74_346_0.png)

图 13.12 社交云架构。（来源：Dhale, V.D. 和 Mahajan, A.R., 面向社交计算的云计算架构综述，载于工程与技术创新范式全国会议论文集，印度那格浦尔，2012 年，第 15–19 页）

## 13.15 结论

MCC 是增强实时应用程序功能的重要方法，因为它结合了移动设备和云计算技术。移动设备用于从环境中收集真实数据，数据处理和分发在云端执行。本章讨论了 MCC 的各种应用，例如移动学习、移动游戏、取证分析、移动健康监测等。还研究了 MCC 应用中面临的挑战。

## 问题

- 1. 描述云移动媒体应用的架构？
- 2. 描述 MCC 的生物识别应用？
- 3. 描述移动车载云的架构？
- 4. 什么是取证云？
- 5. MCC 如何应用于移动学习？
- 6. 什么是上下文感知导航系统？
- 7. 简要描述 MCC 在医疗保健中的应用？
- 8. 什么是社交云应用？
- 9. MCC 如何应用于国防领域？
- 10. 什么是感知即服务？

## 参考文献

- 1. H. T. Dinh, C. Lee, D. Niyato, 与 P. Wang, 移动云计算调查：架构、应用与方法, 无线通信与移动计算, 13(18), 1587-1611, 2011.
- 2. S. Wang 与 S. Dey, 自适应移动云计算以实现丰富的移动多媒体应用, IEEE 多媒体事务刊, 15(4), 870-883, 2013.
- 3. M. Stoimenovic, 面向生物识别应用的移动云计算, 载于第 15 届基于网络的信息系统国际会议, 墨尔本, 澳大利亚, 第 654-659 页, 2012.
- 4. M. Gerla, 车载云计算, 载于第 11 届地中海自组网研讨会, 塞浦路斯阿吉亚纳帕, IEEE, 第 152-155 页, 2012.
- 5. J. Lee, 基于移动云计算的普适取证分析, 载于第三届多媒体信息网络与安全国际会议, 上海, 中国, IEEE, 第 572-576 页, 2011.
- 6. N. M. Rao, C. Sasidhar, 与 V. S. Kumar, 通过移动学习的云计算, 先进计算机科学与应用国际期刊, 第 1 卷, 2010 年 12 月.
- 7. T. D. Nguyen, M. V. Nguyen, 与 E. N. Huh, 移动云计算中瘦客户端的服务镜像放置, 载于 IEEE 第五届云计算国际会议, 夏威夷檀香山, 第 416–422 页, 2012.
- 8. P. Angin, B. Bhargava, 与 S. Helal, 面向盲人导航的移动云协作交通灯探测器, 载于第 11 届移动数据管理国际会议, IEEE, 第 396–401 页, 2010.
- 9. P. B. Sutar 与 B. P. Kulkarni, 增强型健康应用的云计算支持, 工程与创新技术国际期刊, 2(1), 139–141, 2012.
- 10. D. De 与 A. Mukherjee, 基于微基站的移动云计算经济健康监测方案, 载于国际先进计算会议, IEEE, 第 385–390 页, 2014.
- 11. X. Sheng, X. Xiao, J. Tang, 与 G. Xue, 感知即服务：移动电话感知的云计算系统, IEEE 传感器会议论文集, 台北, 中国台湾, 第 1–4 页, 2012.
- 12. L. Xu, L. Li, V. Nagarajan, D. Huang, 与 W. T. Tsai, 移动云计算的安全 Web 转介服务, 载于 IEEE 第七届面向服务的系统工程国际研讨会, 加利福尼亚州红木城, 第 584–593 页, 2013.
- 13. M. S. Khan, N. Qamar, M. A. Khan, F. Masood, M. Sohaib, 与 N. Khan, 移动多媒体存储：一种移动云计算应用与分析, 计算机科学与电信国际期刊, 3(3), 68–71, 2012.
- 14. P. Hu, J. Shen, 与 S. Fang, 移动云计算在作战指挥训练仿真系统中的应用, 载于 IEEE 第 12 届计算机与信息技术国际会议, 成都, 中国, 第 532–535 页, 2012.
- 15. S. P. Ahuja 与 B. Moore, 云计算与社交网络调查, 网络与通信技术, 2(2), 11, 2013.
- 16. V. D. Dhale 与 A. R. Mahajan, 面向社交计算的云计算架构综述, 载于工程与技术创新范式全国会议论文集, 印度那格浦尔, 第 15–19 页, 2012.

# 14 移动云计算的未来研究范围

![](img/d3b5170e189cada47beca3ef7379bd74_349_0.png)

密集化会成为 5G 的死亡吗？蜂窝网络最终会变得干扰过载吗？

Jeffrey Andrews（教授，德克萨斯大学奥斯汀分校 ComSoc 技术新闻，2015 年 5 月，IEEE 解决方案是 MCC）

摘要 移动云计算已克服移动计算的若干缺点，例如带宽低、速度有限、移动设备存储有限等。仍然存在各种需要研究的问题。本章讨论了移动云计算的各种应用。能源效率、延迟最小化、高效资源管理、计费和安全是移动云计算的挑战性领域。本章重点研究了这些领域并提出了推荐解决方案。

关键词：能源，延迟，定价，资源，安全。

## 14.1 引言

移动云计算（MCC）已成为当今人类生活中不可或缺的一部分。随着移动应用的爆炸式增长以及云计算对移动用户各种服务的支持，MCC 被引入为云计算在移动环境中的集成。MCC 为移动用户带来了新的服务和设施，以充分利用云计算 [1]。MCC 高效降低了应用程序执行的能源和时间消耗，增强了移动设备的数据存储能力，并延长了这些设备的电池寿命。然而，MCC 中仍有几个领域需要进一步改进，例如带宽、网络接入管理、服务质量（QoS）、定价、服务融合、标准接口、能源效率、延迟、资源管理和应用迁移。考虑到这些因素，本章讨论了 MCC 的未来研究范围。

## 14.2 高效带宽分配

由于移动用户数量爆炸式增长，高效资源分配技术已成为一个新兴的关注领域。这里考虑了两种技术来提高低带宽：（1）第五代（5G）网络 [2,3] 和（2）微基站。

### 14.2.1 使用 5G 网络

第五代网络增加了订阅者的带宽容量 [2]。最近的 MCC 环境由第三代（3G）和第四代（4G）移动网络组成。为了提高执行速度，需要更高的带宽。在各个方面，5G 网络对 MCC 都有用，因为它处理带有云环境的小区网络 [3]。由于使用小区，信号强度和带宽都更好。

### 14.2.2 带有 5G 网络的移动云计算架构

图 14.1 显示了带有 5G 网络的 MCC 架构。它显示了四种不同的网络——3G、4G/LTE、WLAN 和 GPRS/Edge——连接到云。

该架构可能改善语音通话和互联网服务的质量，并扩展网络和链路的覆盖区域。但是，5G 网络涉及异质性。密集化是由于使用小区引起的 [3]，进而导致干扰管理问题。需要在该领域进行研究，以解决密集化和干扰管理问题。

### 14.2.3 带有微基站基站的移动云计算架构

微基站是一种小型低功耗蜂窝基站 [4–6]。其覆盖范围约为 10 米 [7–9]。Hay Systems Ltd 将微基站 [11] 与云计算相结合，为移动运营商提供可扩展、安全且经济的网络服务 [1]。微基站可以消除各种障碍，例如信号强度低和带宽低。图 14.2 显示了微基站在 MCC 环境中的包含情况。





![](img/d3b5170e189cada47beca3ef7379bd74_351_0.png)

图 14.1 具有 5G 网络的移动云计算架构。

![](img/d3b5170e189cada47beca3ef7379bd74_351_1.png)

图 14.2 具有飞秒小区基站的移动云计算架构。

图 14.2 以图示方式描绘了所提架构，其中移动终端所需的所有计算均通过飞秒小区卸载到云端 [10]。当移动用户希望在移动设备上执行某些计算时，必要数据通过飞秒小区基站发送到云端。移动用户与飞秒小区通过 Uu 接口连接。飞秒小区通过飞秒小区网关或家庭节点基站网关（HNB-GW）与核心网络连接，该网关连接多个飞秒小区或 HNB [11]。安全网关通过互联网在飞秒小区与 HNB-GW 之间提供适当的安全机制 [11]。飞秒小区与安全网关之间建立 IPsec 隧道，因此，所有 Iu 接口流量均通过此连接隧道传输。飞秒小区和 HNB-GW 通过宽带连接与 Iu 接口相连。计算所需的所有数据通过安全网关到达云端 [11]。此后，计算结果通过安全网关和飞秒小区到达移动终端。如果在 MCC 中使用飞秒小区，呼叫掉话和阻塞概率可能会降低。将计算卸载到云端可减少移动设备的功耗。此外，使用飞秒小区基站而非宏小区或微小区基站，可降低移动网络的功耗。这些技术用于 MCC 中的高效带宽分配和降低功耗。

### 14.2.4 使用认知无线电实现高效频谱利用

改进链路性能和优化带宽使用需要高效的网络接入管理 [1]。无线接入管理由移动通信中的认知无线电执行 [12]。认知无线电是一种无线通信技术，其中节点之间的通信基于异构无线通信环境中无线资源的可用性，通过最优无线系统进行 [12]。该系统高效利用频谱，并允许无许可用户使用分配给有许可用户的频谱。认知无线电集成到 MCC 中以实现高效频谱利用。在此情况下，移动用户应能够通过频谱感知检测无线资源的可用性。

#### 14.2.4.1 基于认知无线电技术的移动云计算

认知网络承诺为访问云端提供可靠且及时的数据通信 [12]。认知无线电和云端都具有计算和存储能力，且认知无线电能高效利用带宽。因此，如果合并这两种技术，两者都能克服彼此的性能瓶颈。基于认知无线电的 MCC 环境 [12] 包含异构环境。这些技术用于高效利用带宽。但有时由于用户移动性，信号失真和通信失败等许多障碍变得更加关键，以维持无缝连接。因此，有必要提高 MCC 环境的 QoS。一种称为云小区的新技术可以集成到 MCC 环境中以获得高 QoS。

## 14.3 移动云计算中云小区的使用

云小区是一台或一组连接到互联网且附近移动设备可访问的计算机。如果移动设备因成本和延迟不希望将计算卸载到云端，可以使用附近的云小区 [13]。因此，移动用户可以通过低延迟、单跳、高带宽的无线方式访问云小区，以满足交互式响应的需求 [13]。如果附近未找到云小区，移动设备可以访问远程云端，或者在最坏的情况下，使用其自身资源。尽管云小区成功解决了高 WAN 延迟的局限性，但它们仍有两个缺点 [13]。首先，移动用户仍然依赖服务提供商在局域网中提供此类云小区基础设施。为缓解这一限制，Satyanarayanan 等人 [13] 提出了一种更动态的云小区概念，其中局域网中的所有设备都可以在云小区中协作。

基于虚拟机（VM）的云小区 [13] 的第二个缺点是 VM 作为分配元素的粒度较粗。与其在 VM 中远程执行整个应用程序，不如通过动态将应用程序划分为组件来实现性能改进。此外，由于云小区资源有限，当许多用户完全在云小区基础设施中运行其应用程序时，云小区资源耗尽的可能性很大。如果应用程序以组件而非整体形式卸载，可以解决这一限制。Satyanarayanan 等人 [13] 提出了一种新的云小区架构，其中应用程序在组件级别进行管理。这些应用程序组件在云小区之间分布。此云小区不是固定的；移动设备可以在运行时加入或离开云小区。这些功能消除了传统云小区的缺点，并为与云相关的高 WAN 延迟问题提供了解决方案。

## 14.3 移动云计算中云小区的使用

云小区是一台或一组连接到互联网且附近移动设备可访问的计算机。如果移动设备因成本和延迟不希望将计算卸载到云端，可以使用附近的云小区 [13]。因此，移动用户可以通过低延迟、单跳、高带宽的无线方式访问云小区，以满足交互式响应的需求 [13]。如果附近未找到云小区，移动设备可以访问远程云端，或者在最坏的情况下，使用其自身资源。尽管云小区成功解决了高 WAN 延迟的局限性，但它们仍有两个缺点 [13]。首先，移动用户仍然依赖服务提供商

## 14.4 跨云通信

云服务提供商（CSP）之间的竞争可能导致云服务根据类型、成本和可用性进行差异化。当单一云无法满足用户需求时，可以开发云组合以统一的方式满足用户需求。移动天空计算可以满足用户满意度。

### 14.4.1 移动天空计算

移动天空计算 [14] 是移动计算和天空计算的集成。它使提供商能够支持跨云通信。用户还可以实现移动服务和应用程序。图 14.4 显示了移动天空计算环境的架构。

移动天空计算可能克服当前 MCC 系统的一些缺点，例如，难以比较不同提供商的服务。移动天空环境将通过能够在云中各种资源之间协商特定延迟和带宽而得到极大增强。这是跨云通信的方向。

## 14.5 移动云计算中的标准接口

当移动用户与云端通信时，互操作性成为关键因素 [1]。Web 接口是移动设备与云端之间的当前接口。但在使用 Web 接口时会出现几个问题：

- Web 接口并非专门为移动设备设计；因此，开销更高。

![](img/d3b5170e189cada47beca3ef7379bd74_354_0.png)

图 14.3
移动天空计算架构。

- 移动设备之间的兼容性是另一个问题，需要标准协议、信令和接口来实现移动用户与云端之间的交互，以提供无缝服务。因此，有必要为 MCC 环境开发合适的接口。开发者在为 MCC 环境创建操作系统时应侧重于 Android 和 Windows。

## 14.6 云资源访问机制

异构网络由许多技术组成，例如 3G、LTE、Wi-Fi 和 WiMax [14]。MCC 需要始终激活、按需可用且带宽可扩展的无线链路 [12]。由于 MCC 中的用户始终在移动，他们需要无缝连接。但当用户从一个网络移动到另一个网络时，与旧网络的连接会断开，并与新网络建立新连接。此操作需要一些时间，在此期间刷新应用程序进程会断开连接。因此，为保持无缝连接，开发者应创建一种随时随地提供全球连接的协议。IPv6 可能是提供此类连接的协议。

## 14.7 弹性应用模型

Amin 等人 [15] 提出了一种弹性应用模型，该模型能够无缝使用云资源以增强资源受限移动设备的能力。该模型将单个应用程序划分为称为 weblet 的多个组件，并给出



weblet实现的一种变体。weblet可以是平台无关的（如Java）或平台相关的，其执行位置是透明的；也就是说，它可以在移动设备本身上执行，也可以转移到云端。因此，弹性应用可以结合计算能力、存储和网络带宽来增强移动设备的潜力 [15]。弹性应用具有两个一般属性：

- 1. 弹性应用被分区以在移动设备和云中部分执行。分区的方式是使每个组件或weblet对其他组件具有最小依赖。这提高了鲁棒性并减少了weblet的通信开销。

- 2. 执行配置（即将weblet分配给这些应用的执行单元）不是静态的。相反，它是在启动和修改这些应用时在运行时确定的。

图14.4显示了使用两个weblet的应用程序的可能执行配置。

图14.5显示了一个弹性应用。它包含weblets、一个清单和一个UI组件。weblet是独立的软件单元，可以在云端或设备上运行，并通过HTTP说明Web服务接口。清单是一个静态XML文件，包含应用程序的元数据。

清单用于为应用程序和weblet指定约束。在设备端，主要组件是设备弹性管理器（DEM）。DEM在启动时配置应用程序，并在运行时修改配置。应用程序的构建包括weblet的位置、关于组件是否复制或影子的信息，以及用于与weblet通信的路径选择。路由器将来自UI组件的请求转发到weblet。云弹性服务由应用程序管理器、云管理器和感知信息收集组成。云管理器向底层云节点分配和释放资源。应用程序管理器代表弹性设备安装和维护应用程序。运营数据的收集称为感知信息。每个云节点上的节点管理器监督与服务器相关的资源。它直接与应用程序管理器和云管理器通信。weblet容器在每个节点上运行。

![](img/d3b5170e189cada47beca3ef7379bd74_355_0.png)

图14.4 弹性应用程序的执行配置。

![](img/d3b5170e189cada47beca3ef7379bd74_356_0.png)

图14.5 弹性应用程序的参考架构。

弹性应用程序具有以下优势：

- 1. 弹性应用程序独立于最近移动平台的计算能力，并可以组织起来使用可用的多个处理核心。当需要大量存储来执行更多计算时，可以使用云端。移动设备的资源被保留并消耗较少电力。复杂的应用程序可以获得云资源。分配云资源和迁移的能力使设备更加灵活。此外，分区的应用程序组件可以被复制。如果复制组件的一个实例失败，应用程序不受影响。

- 2. 该模型为未来移动设备提供了一个测试平台。在云端执行的应用程序被移动到未来设备。这延长了应用程序的生命周期。

## 14.8 移动云计算中的安全与隐私

由于功耗低和CPU执行缓慢，MCC可能在移动设备上遭受不同的攻击。因此，很难限制黑客攻击移动设备。因此，MCC环境中应提供多级安全性。另一个问题是身份验证。每次用户都应由不同提供商重新验证身份。

### 14.8.1 安全移动云计算

在MCC环境中，执行期间不会在移动设备上存储数据。数据直接进入云端，执行发生在那里。CSP主要与第三方供应商合作，因为数据没有保障。隐私侵犯的另一种情况是基于卸载到云端的基于位置的导航数据对个人进行“跟踪”。此外，由于访问规则不同，存储在特定位置的数据在另一个位置可能不安全。由于用户不知道存储位置，很难确定应适用哪些法律来保护数据。因此，将商业秘密存储在云端的公司或将独特概念上传到云端的用户可能会出现严重的安全问题。在存储前加密数据可以是解决该问题的一个方案 [16,7]。图14.6a和b显示了两种加密场景。

在图14.6中，加密数据存储在云端内部，以防止未经授权的用户访问数据。在图14.6a中，云供应商对加密数据进行操作，而在图14.6b中，云供应商解密数据以对其进行操作。另一种可能的解决方案是隐写术 [18]，用于转换数据，以便可以在不暴露数据的情况下执行操作。

## 14.9 企业移动云

### 14.9.1 身份安全

许多应用程序都与用户的身份相关联 [16]。当另一个用户想要从同一资源访问应用程序时，他或她必须向设备提供身份样本。身份匹配后，用户可以访问应用程序。

![](img/d3b5170e189cada47beca3ef7379bd74_357_0.png)

图14.6 移动云计算中的两种加密场景。（a）对加密数据进行操作和（b）对解密数据进行操作。

如果安全性基于密码，密码很容易被黑客攻击，然后任何人都可以访问应用程序，因此需要一些强身份验证技术。生物识别身份验证可能是这种场景最合适的解决方案。MCC的另一个挑战是在设备或云端携带个人或官方数据。越来越多的用户使用移动设备共享信息。他们要么使用移动设备本身共享信息，要么从云存储下载后将信息发送给另一个用户。当设备丢失或被盗时，个人和官方数据都可能被泄露。在这里，生物识别身份验证可以确保更安全的移动云环境。

### 14.9.2 灾难恢复

移动云服务必须开发以包含任何类型的灾难恢复计划。灾难恢复可以通过采用冗余数据来开发，但这种方法不太合适。在靠近用户的不同位置实施云服务更合适。然而，这种策略并未表明适当的灾难恢复实施，需要更多研究。

### 14.9.3 移动云计算中的定价

移动服务提供商（MSP）和CSP在服务管理、客户管理、支付和定价方面有不同的方法。因此，出现了各种问题：不同实体之间如何进行价格划分？价格如何设定，消费者如何支付？例如，当用户在云端玩移动游戏时，游戏的服务费在MSP、CSP和游戏服务提供商之间分配，使每一方都满意。CSP [19]通过像互联网这样的数据网络向移动用户提供云服务。CSP根据移动运营商从用户那里收集的收入从MSP那里收到付款。MSP和互联网服务提供商（ISP）[19]之间存在一个中间代理，用于维护CSP向移动用户传输的数据量信息，以及管理MSP和CSP之间的收入共享协议。代理被定义为充当两个远程网络元素之间通信链路的中间代理，以执行预配置功能。监控CSP和MSP之间的收入共享协议是代理的主要功能，可以通过监控CSP的IP地址或域名来执行。在分组交换网络中，可以通过根据对等方的IP地址计算传输的数据包数量来检查数据量。在电路交换网络中，可以通过计算活跃呼叫的时间持续时间来执行相同的活动。

如图14.7所示，通信网络拥有多个向用户池提供服务的移动运营商。移动运营商连接到数据网络以向最终用户提供数据服务。图14.7显示了CSP如何通过多个服务提供商连接到数据网络。它还显示了中间代理与移动网络之间的连接，以检查从CSP到最终用户的传输数据量。除此之外，中间代理包含每个CSP的域名或IP地址，以跟踪与CSP关于收入共享的协议。要使用CSP提供的数据服务，每个移动设备都包含一个Web浏览器以查看提供的内容。移动网络与一个财务和计费系统相关联，该系统包含每个内容提供商的地址和每个



![](img/d3b5170e189cada47beca3ef7379bd74_359_0.png)

图 14.7 MSP 和 CSP 的收益分享系统模型。

同意支付服务费的消费者。财务和账单系统可以跟踪移动运营商为云数据服务向消费者收取的收入以及向每个 CSP 支付的金额。当最终用户使用内容提供商提供的服务时，向内容提供商支付的金额与 MSP 产生的收入成正比。基于固定百分比，可以分享收入。此外，每次客户使用云数据服务时，移动运营商可能需要向内容提供商支付最高或最低金额。而且，如果在短时间内发生大量数据包传输，中间代理应考虑一个“限制”因素，这样如果数据包紧随其后，中间代理可能无法统计所有数据包。为了更新账单，中间代理在预配置的间隔内向移动运营商的财务和账单系统提供数据包计数的详细信息。

![](img/d3b5170e189cada47beca3ef7379bd74_360_0.png)

收集的信息可用于根据移动运营商从数据服务中获得的收入向 CSP 付款。为确保来自 CSP 的发票正确，可以使用财务和账单系统。或者，移动运营商按固定或自动基准向 CSP 付款。付款也可以根据约定条款进行，无需等待来自云的账单。

由于 CSP 可能由一个或多个数据库组成以服务最终用户，每个内容提供商都有一个中间代理来跟踪 MSP 和 CSP 之间建立的协议，但这不具成本效益。如果我们创建一个 CSP 联盟，一个中间代理就足以跟踪通过数据网络从 CSP 传输到最终用户的数据量。在从 MSP 收取收入后，CSP 有责任在彼此之间分享收入。但在这种情况下，会出现另一个问题：如何在 CSP 之间形成联盟以及如何分享从移动运营商收取的收入。对于 CSP，计算资源不仅面向内部用户，也面向公共用户。因此，CSP 可以从可用资源中产生更多收入。所以，CSP 可以形成联盟来服务公共云用户。联盟形成是提高效率和资源利用率的重要方法之一。在图 14.8 中，三个 CSP 合作向公共云用户提供服务。如图 14.8 所示，provider1 对数据存储有巨大的内部需求，留给公共云用户的存储容量很小；provider2 面临 CPU 核心和数据存储的巨大内部需求；provider3 对网络带宽有巨大的内部需求。如果这些 CSP 分别向公共云用户提供服务，收益将很小，因为每个提供商提供的 VM 数量将受到最小可用资源的限制；例如，provider1 的 VM 数量受到由于内部需求导致的小存储容量的限制。但是，如果这些提供商合作创建资源池，每个提供商的可用资源可以集成；例如，provider1 的可用 CPU 核心可以与 provider3 的可用存储结合，以向公共云用户提供更多 VM 并获得更好的收益。

### 14.9.4 服务执行与交付

移动云用户需要一个高效的监控系统，用于测量他们接收到的 QoS。服务位置代理是一种用于根据费用衡量质量的系统或合同。服务条款在谈判阶段定义，实时性能在监控阶段完成。该服务位置代理可以在动态移动云环境中开发，具有更强大的灵活性。

## 14.10 降低卸载的能耗

最近，移动设备（尤其是智能手机）的使用急剧增加。随着这些设备使用量的增加，对更好的 QoS 和体验质量（QoE）的需求也随之增加。移动设备虽然在满足用户需求方面很高效，但需要方法来增强其电池续航能力 [1,10]。在这些设备中存储大量数据和执行复杂应用程序需要设备定期充电 [1]。这阻碍了 QoE。MCC 允许将数据存储和应用程序执行从移动设备卸载到云服务器 [1]。卸载有效解决了电池续航问题，但并非没有代价，并会产生某些开销，例如移动设备与云之间通信所需的成本和能量。为了与云建立通信，云与移动设备之间需要进行一些消息传输 [20]。这些消息传输会产生额外的成本和能量消耗。因此，有必要研究数据存储和应用程序执行两方面产生的开销。

### 14.10.1 基于 Femtocell 的移动云计算卸载策略

观察发现，当将计算从移动设备卸载到云服务器时，如果与云通信所需的数据传输时间少于移动设备内同一应用程序的执行时间，且云服务器的速度远大于移动设备，则可以节省能量 [2]。MCC 可以降低移动设备的能耗，卸载计算带来的节省超过了额外通信的能耗成本 [21]。在 MCC 架构中引入 femtocell 将在更大程度上降低能耗。由于将数据卸载到云需要互联网，而 femtocell 通过宽带连接到服务提供商的网络，通过引入 femtocell 基站，可以在信号强度和互联网接入方面获得改进的 QoS，并且由于存在安全网关，还可以实现安全的数据传输。

### 14.10.2 用于卸载数据存储和应用程序执行的云路径选择

MCC 近年来获得了巨大的流行。它便于将数据存储和应用程序执行从移动设备卸载到云 [20]。卸载有助于降低移动设备的能耗并延长电池寿命 [20]。最近，各种提供类似服务的云应运而生。例如，Dropbox、MS Skydrive、Google Drive 和 Box 提供类似的服务 [22]。因此，为卸载选择最佳云至关重要。选择云路径会消耗大量时间和能量，因为在做出最终决策时需要考虑许多标准，例如速度、带宽、价格、安全性和可用性 [22]。一旦为移动设备的某类应用程序找到最佳云，当来自同一移动设备的类似应用程序生成时，就无需再次运行路径选择算法 [20]。基于蚁群优化的路径选择方法可以用于防止在卸载类似应用程序时为同一移动设备选择路径而浪费能量 [22-24]。起初，蚂蚁以随机方式移动，在找到食物后，它们通过铺设信息素路径返回蚁群。其他蚂蚁遵循这些信息素路径寻找食物，而不是随机移动。随着时间推移，信息素路径会蒸发 [22-24]，这有利于消除每只蚂蚁最终都遵循同一路径而不是探索新路径的可能性 [22-24]。可以考虑这样一种情况：将类似类型的应用程序从移动设备卸载到云。由于应用程序相似，为执行第一个应用程序选择的同一云可以用于执行其他应用程序。在这种情况下，与其执行路径选择算法来选择最佳云，不如建议缓存路径，并在生成类似应用程序时使用它。

### 14.10.3 移动设备卸载策略

通过基于 Web 的云服务在智能手机上提供基于桌面的丰富应用程序，导致智能手机的计算和资源需求增加。这增加了智能手机的能耗 [25]。为了克服智能手机的局限性，一种智能卸载管理算法非常可取。该算法需要足够智能，以学习智能手机中的所有计算需求，并基于获得的知识做出能量最优决策 [25]，并且只有在必要时才会从移动设备向云服务器发起计算卸载。它还应该足够智能，以考虑所有可能的用户上下文和情况。

### 14.10.4 移动云计算中的卸载开销

可以为移动设备设计一种应用程序，将卸载事件区分为数据存储卸载和应用程序执行卸载 [21]。该应用程序将记录从移动设备卸载到云的数据存储和应用程序执行事件的数量。根据应用程序记录的信息，可以对卸载数据存储和应用程序执行所产生的开销进行平均估算 [21]。记录的信息说明了在两种卸载事件中，就消息传输以及通信和访问云所需的能量而言所产生的成本。记录的信息有助于防止卸载中涉及的不必要消息传输。因此，通过设计此类应用程序，可以避免不必要的资源和成本利用。

## 14.11 使用 Cloudlet 提高服务质量

MCC 的基本思想是在资源丰富的云服务器上运行计算密集型应用程序，而不是在资源有限的移动设备上运行。通过互联网将应用程序从移动设备卸载到云的这一特性，使移动设备能够实现显著的节能。然而，长距离广域网（WAN）延迟是采用 MCC 的一个主要缺点 [26]。用户交互关键过程中的 WAN 延迟会损害可用性并影响 QoS。随着延迟增加，交互响应会变差。为了在不受 WAN 限制的情况下获得 MCC 的优势，可以使用 cloudlet [13,26]。当移动设备因延迟和成本而不希望卸载到云时，可以使用附近的 cloudlet [26]。





### 14.11.1 Load Balancing among Cloudlets

云let在某一时刻可能会过载，并可能与其他云let共享其负载。过载的云let在提供服务时可能会出现延迟，甚至可能提供错误的结果。这种情况可能会影响QoS，进而影响QoE。因此，云let之间的负载均衡对于避免此类情况至关重要。对于负载均衡，保持负载阈值非常重要，该阈值将指示云let基于其CPU处理能力可能具有的最大负载值。如果云let的当前负载达到或超过负载阈值，则不能接受任何负载。负载低于阈值的云let可以接受更多负载。通过这种方式，每个云let的负载可以得到平衡。

### 14.11.2 Load Sharing among Cloudlets

云let也可以与其他云let共享负载。因此，将应用卸载到的云let可以将应用拆分为多个组件，使得拆分后的组件之间具有可忽略的相互依赖性。相互依赖性是指一个组件的输出是另一个组件的输入的条件。将其最小化，以便云let之间的通信被最小化，进而云let之间传输的消息数量方面的通信成本会降低。此外，云let之间传输和接收消息所需的能量也会减少。这样获得的每个组件将被卸载到负载低于阈值的附近云let。每个云let将把计算结果发送到应用被卸载到的云let。该云let最终将把所有中间结果合并以生成最终结果，然后将其发送到请求设备。

### 14.11.3 Provisioning of Seamless Mobile Cloud Services

与当前一代移动用户类似，未来的移动用户将对移动云中的极其强大的应用服务提出需求[25]。尽管对高端移动设备的需求在上升，但由于低端移动设备的低成本和节能特性，MCC仍将高度依赖低端移动设备[25]。这是使用低端设备为具有丰富移动体验的用户提供移动云服务时的一个主要问题。当云服务器繁忙或由于网络错误或链路故障而不可用时，移动设备可以与其他移动设备组成群组来提供服务。这不会导致任何设备负担过重，并且服务将无缝地交付给用户。由于节能和用户体验改善相互冲突，在不影响用户体验的情况下降低能耗是一项挑战。

## 14.12 Reduction in Cloud Data Center Energy Consumption

云服务器始终处于开启状态，无论是否正在提供服务。这会导致空闲状态下不必要的能耗[25]。为了节能，在需求低峰期间通常会关闭一些服务器，但如果在高峰时段没有足够的服务器来处理增加的需求，则可能会威胁到客户需求的满足。因此，可以指定一台特殊服务器来监控网络流量。在需求高峰期间，它会向服务器管理员生成某种消息，指示需求高且需要激活更多服务器[25]。服务器管理员随后将开启空闲服务器。通过这种方式，服务器将消耗最少的能量。因此，与始终开启所有服务器相比，只有监控网络流量的一台服务器会始终开启，高峰期间服务器不足的威胁将得到降低。

## 14.13 Resource Management

资源管理中缺乏意识是过度能耗的另一个原因。为了克服这一问题，应改进云服务器和移动设备的资源管理系统[25]。资源管理系统必须能够随着进程执行的进展按需分配资源。执行前不应预先分配资源，因为在执行前难以正确预测资源需求，并且在执行开始前分配可能会导致不必要的资源利用。

## 14.14 Application Migration Schemes for Data Center Servers

云数据中心服务器的工作负载涌入是变化的。因此，为了节省运行服务器的能耗，一种动态应用迁移方案（该方案将学习工作负载到达的特性，并动态将应用迁移到节能节点）是必要的[25]。

## 14.15 Conclusion

移动云计算（MCC）是云计算领域一个新兴且快速增长的领域。它是一项结合移动计算和云计算优势的技术，为移动行业提供高效服务。这项技术的主要动机是让移动用户能够在云上使用服务，无论是存储、软件还是应用。移动设备的数量每天都在增加，现在大多数人都使用智能手机。因此，移动云环境被最多数量的用户使用。因此，它不应局限于特定领域，而应更加广泛。关于带宽分配、计费系统、安全性、能效、负载均衡和资源管理等一些特定研究方向已被讨论。如果这些方向得到发展，移动云环境可能会变得更加强大，最终用户将从MCC环境中获得很大帮助。

## Questions

- 1. 解释MCC中高效带宽分配的方法。
- 2. 什么是云let？为什么使用它？
- 3. 绘制并描述基于云let的MCC架构。
- 4. 描述弹性应用的参考架构。
- 5. 关于移动天空计算写一篇简短的笔记。
- 6. 解释MCC中基于微基站的卸载策略。
- 7. 微基站将如何帮助5G移动网络的密集化？
- 8. 描述MCC的负载均衡和负载共享策略。
- 9. 如何实现安全的MCC环境？
- 10. 解释5G移动网络密集化的问题。

## References

- 1. H. T. Dinh, C. Lee, D. Niyato, and P. Wang, 移动云计算调查：架构、应用和方法, 无线通信与移动计算, 13(18), 1587–1611, 2013.
- 2. A. Tudzarov and T. Janevski, 5G移动网络的功能架构, 先进科学与技术国际期刊, 32, 65–78, 2011.
- 3. J. Andrews and A. Gatherer, 密集化会是5G的死因吗?, IEEE ComSoc技术新闻, CTN期刊, 2015年5月. http://www.comsoc.org/ctn/will-densification-be-death-5g.
- 4. A. Mukherjee, P. Gupta, and D. De, 基于移动云计算的微基站网络节能卸载策略, in IEEE移动计算应用与创新, 印度加尔各答, 第28–35页, 2014.
- 5. A. Mukherjee and D. De, 基于微基站移动网络的成本效益位置跟踪策略, in IEEE控制、仪表、能源与通信国际会议, 印度加尔各答, 第533–537页, 2014.
- 6. D. De, B. Mahata, and S. Jana, 考虑功率和干扰缓解的密集微基站网络有效负载分布算法, in 第二届计算机、控制与信息技术国际会议, 印度阿迪·萨塔格拉姆, 第692–697页, 2012.
- 7. D. De and A. Mukherjee, 基于移动云计算的微基站经济健康监测方案, in IEEE第四届国际先进计算会议, 印度古尔冈, 第385–390页, 2014.
- 8. A. Mukherjee, S. Bhattacherjee, S. Pal, and D. De, 移动网络基于微基站的绿色能耗方法, 计算机网络, Elsevier, 57(1), 162–178, 2013.
- 9. A. Mukherjee and D. De, 智能、节能和频谱高效绿色移动网络的拥塞检测、预防和避免策略, 计算智能与电子系统期刊, 美国科学出版社, 2(1), 1–19, 2013.
- 10. K. Kumar and Y. H. Lu, 面向移动用户的云计算：卸载计算能否节省能源?, 计算机, 43(4), 51–56, 2010.
- 11. J. Boccuzzi and M. Ruggiero, 微基站：设计与应用, McGraw-Hill, 纽约, 2011.
- 12. F. Ge, H. Lin, and A. Khajepour, 认知无线电依托云端, in IEEE军事通信会议, 圣何塞, 加利福尼亚, 第1448–1453页, 2011.





13. M. Satyanarayanan, P. Bahl, R. Caceres, and N. Davies, 面向移动计算的基于 VM 的云小机, IEEE Pervasive Computing, 8(4), 14–23, 2009.

14. K. Keahey, M. Tsugawa, A. Matsunaga, and J. Fortes, 天空计算, IEEE Internet Computing Magazine, 13(5), 43–51, 2009.

15. M. A. Amin, K. Bin Abub Bakar, and H. Al-Hashimi, 移动云计算架构及企业用户面临的挑战综述, 载于 IEEE 第七届 GCC 会议与展览, 多哈, 卡塔尔, pp. 240–244, 2013.

16. Y. Li, H. Dai, and B. Yang, 面向云安全的基于身份的密码学, IACR Cryptology ePrint Archive, p. 169, 2011.

17. L. Yan, C. Rong, and G. Zhao, 利用分层基于身份的密码学和联合身份管理加强云计算安全, 载于 Cloud Computing, Lecture Notes in Computer Science, Springer, Berlin, Germany, pp. 167–177, 2009.

18. A. Mukherjee and D. De, 面向移动网络的基于对称密钥的音频隐写术, IJEIR, 1(3), 271–277, 2012.

19. D. Niyato, A. V. Vasilakos, and Z. Kun, 云提供商联盟形成下的资源与收益分享：博弈论方法, 载于第 11 届 IEEE/ACM 集群、云和网格计算国际研讨会论文集, 新港滩, 加利福尼亚州, pp. 215–224, 2011.

20. M. V. Barbera, S. Kosta, A. Mei, and J. Stefa, 卸载还是不卸载？移动云计算的带宽和能源成本, 载于 IEEE INFOCOM 论文集, 都灵, 意大利, pp. 1285–1293, 2013.

21. P. A. Mietinnen and J. K. Nurminen, 云计算中移动客户端的能源效率, 载于第二届 USENIX 云计算热点会议论文集, 纽约, USENIX 协会, p. 4, 2010.

22. H. Wu, Q. Wang, and K. Wolter, 移动云计算系统中卸载的云路径选择方法, 载于 IEEE 第四届云计算技术与科学国际会议, 台北, 中国台湾, pp. 443–448, 2012.

23. S. Roy and S. R. Sahoo, 利用 AI 技术进行移动代理路径规划, 博士论文, 国家技术学院, 罗尔凯拉, 印度, 2007.

24. T. Stützle and M. Dorigo, 旅行商问题的蚁群算法, 载于 K. Miettinen 等人 (编), 工程与计算机科学中的进化算法, Wiley, Chichester, United Kingdom, pp. 163–183, 1999.

25. M. Rahman, J. Gao, and W. Tsai, 移动云计算中的节能, 载于 IEEE 国际云工程会议论文集, 红木城, 加利福尼亚州, pp. 285–291, 2013.

26. T. Verbelan, S. Pieter, D. T. Filip, and D. Bart, 云小机：将云带给移动用户, 载于第三届 ACM 移动云计算与服务研讨会论文集, 纽约, pp. 29–36, 2012.

![](img/d3b5170e189cada47beca3ef7379bd74_367_0.png)

## 移动云计算

### 架构、算法与应用

> ... 移动云计算领域第一本完整的参考书 ... 一本优秀的书籍，不仅作为教学资源，清晰详细地展示了移动云计算的各个方面，而且还提供了完整的研究视角。
> ——摘自 **拉杰库马尔·巴亚教授** 撰写的序言，
> 云计算与分布式系统 (CLOUDS) 实验室主任，
> 墨尔本大学；《软件：实践与经验》主编；
> Manjrasoft Pty Ltd 首席执行官

> "本书介绍了移动云计算这一新兴计算范式。它还使移动云应用工程师和云服务提供商能够利用适当的功能来减轻通信和计算延迟，从而提高移动云用户的服务质量。"
> ——摘自 **阿卜杜拉·加尼教授** 撰写的序言，
> 马拉亚大学计算机科学与信息技术学院院长

对于高速第五代移动网络至关重要，移动云计算 (MCC) 将云数据中心的算力与移动计算设备的便携性相结合。**移动云计算：架构、算法与应用** 涵盖了 MCC 的最新技术和架构进展。它还展示了 MCC 如何应用于健康监测、游戏、学习和商务。

## 特色

- 提供了 MCC 领域的第一本书。
- 介绍了传感器 MCC、车载 MCC 和基于微蜂窝的 MCC
- 涉及安全和隐私问题、MCC 模型的业务方面以及资源分配和管理方案
- 探讨开放研究问题和未来研究方向，以增强 MCC 的实力并丰富移动用户体验
- 在书的 CRC Press 网页上提供各种算法的代码

