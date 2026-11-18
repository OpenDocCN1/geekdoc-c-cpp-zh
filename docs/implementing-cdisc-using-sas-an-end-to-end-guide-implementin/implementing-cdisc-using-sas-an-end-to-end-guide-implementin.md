# SAS 实现 CDISC 端到端指南





## 献词

Jack 想将此书献给 Linda、Chloe 和 Alex，感谢他们对他写作爱好的持续耐心，也献给他在 CDISC 社区的好友，以及杜克临床研究所那些每天都包容他的好人们。谢谢大家。

Chris 想将此书献给他的妻子和孩子：Kelly、Liam、Charlotte 和 Luke，感谢他们仅仅是做自己就带来的欢乐和笑容。他还想感谢所有致力于 CDISC 的志愿者，他们继续努力开发和改进临床试验数据标准。

## 关于本书

## 背景

临床数据交换标准联盟（CDISC）成立于 1997 年，是一个全球性、开放的、多学科的非营利组织，致力于制定标准以支持临床研究数据和元数据的获取、交换、提交和归档。CDISC 的使命是“开发和支持全球性的、与平台无关的数据标准，以实现信息系统互操作性，改善医学研究及相关医疗保健领域。”

CDISC 标准被宣传为“与供应商无关、与平台无关，并可通过 CDISC 网站免费获取。”然而，当人们谈到临床研究数据时，往往会想到某个特定供应商。自 20 世纪 80 年代初以来，SAS 软件一直用于分析、汇总和报告临床试验数据。美国食品药品监督管理局（FDA）要求在上市申请提交中提供给其电子数据必须采用 SAS 5.0 版传输文件格式。尽管该格式现在已成为许多类型软件接受的开放标准，但它在将 SAS 确立为制药行业众多与临床试验数据相关任务的行业标准方面发挥了作用。

由 CDISC 工作组开发的旗舰标准是研究数据汇总模型（SDTM）。“汇总”一词源于联邦法规（CFR）中关于新药申请（NDA）要求的内容。具体而言，21 CFR 314.50 将病例报告汇总（CRT）描述为“每项研究中每位患者的数据”，这些数据与“审查药物的安全性或有效性”相关。最初，这些汇总是作为纸质清单生成的。然而，到 20 世纪 90 年代末，电子数据集在新药审查中发挥了越来越大的作用。因此，SDTM 被开发为这些必需汇总电子提交的标准数据格式。

自 CDISC 成立以来，其与制药行业中 SAS 及 SAS 用户的联系便是天作之合。在过去十年中，随着 CDISC 标准在稳定性和获得监管批准与偏好方面不断积累势头，SAS 程序员在临床试验数据的完整生命周期中发挥了越来越大的作用——从数据收集、分析、报告、文档记录、验证、提交和归档，以及中间的所有步骤。因此，为使用 CDISC 标准的制药行业 SAS 用户提供一本从头到尾的手册似乎正是时候。

## 本书适合你吗？

当今时代，任何临床试验数据的管理人员或用户，都可能从了解如何将数据放入 CDISC 标准，或在数据已处于 CDISC 标准中后如何分析和查找数据中受益。





格式。如果你是这样的人——数据管理员、临床和/或统计程序员、生物统计学家，甚至是临床医生，那么这本书就是为你而写的。

## 前提条件

假设本书读者对 SAS 编程有一些基本了解。如果读者对 CDISC SDTM 和 ADaM 模型有一定了解，也会更有帮助。如果你没有这些知识，那么本书的某些部分可能会更难以理解。

## 目的

本书有两个目的。一是向读者介绍在临床试验数据上实施 CDISC 标准的端到端流程。二是向读者介绍基于 SAS 的工具，这些工具不仅可以促进实施过程，还可以在数据符合 CDISC 标准后促进数据分析的最终目标。其中一些工具是实际的 SAS 产品。另一些是作者提供的 SAS 宏。

为了实现这些目标，作者创建了虚构的临床试验数据，将用于在整个过程中提供如何将 SAS 工具应用于各个步骤的示例。

## 本书的组织与范围

秉持端到端的理念，本书按照从头到尾的思路组织临床试验数据内容。第 1 章首先概述本书涵盖的主要标准，即 SDTM 和分析数据模型（ADaM），并讨论何时应实施每个标准的注意事项。第 2 章聚焦于任何大型项目的第一步，即规范。尽管许多人目前认为创建元数据和数据文档是在构建数据集之后才进行的过程，但作者希望这里提供的工具和技巧能够促进在执行任何实际转换工作之前，创建 define.xml 作为实施 SDTM 标准的工具。

第 3、4 和 5 章均涵盖 SDTM 实施，但使用不同的工具（分别为 Base SAS、SAS Clinical Standards Toolkit 和 SAS Clinical Data Integration）。第 6 和 7 章分别涉及 ADaM 元数据和实施。出于监管、质量和合规性考虑，第 8 和 9 章涵盖 SDTM 和 ADaM 验证。第 10 章关于分析已结构化以符合 CDISC 标准的数据，特别关注 JMP Clinical，该工具专门为处理 SDTM 和 ADaM 数据而开发。最后，作为“端到端”流程的结论，第 11 章提供了如何将来自不同研究的数据整合到一个集成数据库中，以及为监管提交提供数据所需的其他步骤的信息。

尽管许多 CDISC 标准已经稳定，但新标准即将出现。第 12 章探讨了其中的一些不确定性，例如 Janus 临床试验数据存储库和用于 CDISC 内容的 HL7 消息。这里还涵盖了其他与 CDISC 标准相关的主题，例如用于非临床数据的 SEND 模型以及用于将 HL7、CDISC 和其他标准、模型及语义关联在一起的 BRIDG 模型。

## 本书未涵盖的内容

本书未涵盖的内容是如何将某些类型的数据放入 CDISC 模型的详细信息、指南和示例。这些是 CDISC 治疗领域工作组最擅长处理的细节。SDTM 实施指南（IG）包含关于如何、何时以及在何处将临床试验数据放入 SDTM 领域的丰富知识。同样，ADaM IG 及其相关附录提供了更多信息，以帮助实施者决定如何构建 ADaM 数据集。

## 开发本书内容所使用的软件

如你所料，本书中使用的大部分软件是 SAS 软件。制作本书使用了以下软件：

- Base SAS 9.3
- SAS Clinical Standards Toolkit 1.3
- SAS Clinical Data Integration 2.1
- JMP 9
- JMP Clinical 3.1
- Open CDISC Validator version 1.2.1

使用了各种版本的 Internet Explorer 和 Chrome 来呈现 define.xml 文件

## 本书中使用的数据和程序

本书大部分源数据可以通过本书附录 A 中的 SAS 程序生成。有一些用于生成 SDTM 试验设计模型数据集的研究元数据，可在下面列出的作者页面上的 Microsoft Excel 文件中找到。用于 ADaM 和 SDTM 数据的元数据电子表格也可以在下面列出的作者页面上找到。最后，本书中使用的所有程序也可以在作者页面上找到。

## 作者页面

你可以在此处访问本书的作者页面：

- http://support.sas.com/hollandc
- http://support.sas.com/shostak

作者页面包含这些作者撰写的所有 SAS Press 图书。封面图片下方的链接将带你前往免费章节、示例代码和数据、评论、更新等内容。

## 示例代码和数据

你可以从上一节“作者页面”中列出的作者页面访问本书的示例代码和数据。进入作者页面后，选择“示例代码和数据”以显示本书中包含的 SAS 程序。

有关提供示例代码和数据的所有图书的字母列表，请参见 http://support.sas.com/bookcode。选择一个标题以显示图书的示例代码。

如果无法通过网站访问代码，请发送电子邮件至 saspress@sas.com。

## 其他资源

SAS 提供了丰富多样的资源，帮助你培养 SAS 技能并探索和发挥 SAS 软件的全部潜力。无论你身处专业还是学术环境，我们都有学习产品可帮助你最大限度地利用 SAS 投资。

| 书店 | http://support.sas.com/bookstore/ |
| --- | --- |
| 培训 | http://support.sas.com/training/ |
| 认证 | http://support.sas.com/certify/ |
| SAS 全球学术计划 | http://support.sas.com/learn/ap/ |
| SAS OnDemand | http://support.sas.com/learn/ondemand/ |
| 知识库 | http://support.sas.com/resources/ |
| 支持 | http://support.sas.com/techsup/ |
| 培训和书店 | http://support.sas.com/learn/ |
| 社区 | http://support.sas.com/community/ |

## 保持联系

我们期待收到你的来信。我们欢迎问题、评论和疑虑。如果你想就某本特定图书与我们联系，请在通信中包含图书标题。

## 通过 SAS Press 联系作者

邮寄：

SAS Institute Inc.
SAS Press
Attn: <Author's name>
SAS Campus Drive
Cary, NC 27513-2414

电子邮件：saspress@sas.com

通过网页：http://support.sas.com/author_feedback

## SAS 图书

有关通过 SAS 提供的图书完整列表，请访问 http://support.sas.com/bookstore。

电话：1-800-727-3228

传真：1-919-677-8166

电子邮件：sasbook@sas.com

## SAS 图书报告

通过订阅 SAS 图书报告月度电子通讯，接收关于所有新 SAS 出版物的最新信息。访问 http://support.sas.com/sbr。

## 关于作者

![](img/0b98b043edf642004ee0a0c6df35e2b6_17_0.png)

Chris Holland 自 1990 年起一直是 SAS 用户。他目前担任安进公司（Amgen）的生物统计学总监，此前曾领导 Sucampo Pharmaceuticals、MacroGenics 和 Micromet 的生物统计学部门。他还曾在美国食品药品监督管理局（U.S. Food and Drug Administration）的药物评价与研究中心（Center for Drug Evaluation and Research）担任统计评审员。在那里，他担任 SDTM/ADaM 试点项目评审团队的技术负责人，该团队包括参与医学和统计评审员评估的 FDA 工作人员。Holland 继续在 CDISC 社区活跃，尤其是在 ADaM 团队中。他获得弗吉尼亚大学（University of Virginia）统计学硕士学位，以及弗吉尼亚理工学院和州立大学（Virginia Polytechnic Institute and State University）统计学学士学位。他是美国统计协会（American Statistical Association）的认证专业统计学家（Accredited Professional Statistician™）。

![](img/0b98b043edf642004ee0a0c6df35e2b6_17_1.png)

Jack Shostak 是统计学副总监，在杜克临床研究所（Duke Clinical Research Institute）管理一组统计程序员。他自 1985 年起一直是 SAS 用户，是《SAS Programming in the Pharmaceutical Industry》的作者，也是《Common Statistical Methods for Clinical Research with SAS Examples, Third Edition》的合著者，两本书均由 SAS Press 出版。Shostak 为制药 SAS 用户组（PharmaSUG）和东北 SAS 用户组（NESUG）发表过论文，并为《Reporting from the Field》一书贡献了章节“Reporting and SAS Tool Selection”。Jack 在 CDISC 社区活跃，参与 ADaM 和统计领域分析模型（Statistical Domain Analysis Model）的开发，并担任 CDISC ADaM 培训师。他获得詹姆斯麦迪逊大学（James Madison University）工商管理硕士学位，以及弗吉尼亚理工学院和州立大学（Virginia Polytechnic Institute and State University）统计学学士学位。

要了解这些作者的更多信息，请访问他们的作者页面，在那里你可以下载免费章节、访问示例代码和数据、阅读最新评论、获取更新等：

- http://support.sas.com/hollandc
- http://support.sas.com/shostak





## 致谢

如果没有以下几位人员的彻底审查和深思熟虑的反馈，本书将无法完成，我们谨此感谢并表彰他们的贡献。

### 内部 SAS 技术审稿人：

- Claire Bonney
- Bill Gibson
- Carl Haske
- Lex Jansen
- Angela Lightfoot
- Gene Lightfoot
- Geoff Mann
- Diane Olson
- Chevell Parker

### 外部技术审稿人：

- Nate Freimark
- Susan Kenny
- John Troxell
- Cathy Barrows

## 第 1 章：实施策略

- 为什么要“CDISC 化”？ ....................................................1
- 应使用哪些模型以及在哪里使用....................................4
- 从临床数据采集标准协调（CDASH）标准入手 ....................................5
- 实施计划与治理的必要性 ................5
- SDTM 注意事项....................................................6
- ADaM 注意事项....................................................8
- 章节摘要 ........................................................11

### 为什么要“CDISC 化”？

在组织内部或针对特定临床开发项目采用 CDISC 标准的决策并非易事。许多大型制药公司拥有自己的内部标准以及围绕这些标准构建的工具。对于这些公司来说，是否以及何时切换到 CDISC 的决策，过去和现在在许多情况下仍然是激烈辩论的素材。当高层管理人员看到与实施 CDISC 标准相关的前期成本时，他们可能会对相关提案感到畏缩和反感。有些组织因为过早尝试实施研究数据汇总模型（SDTM）而受到挫折，那时 FDA 审评人员尚未做好准备，且该标准尚未稳定到可以向后兼容的程度。在没有 FDA 强制要求的情况下，采取观望态度的理由似乎有其道理。

尽管在 CDISC 过程中存在这些担忧、挫折和成长阵痛，但支持的浪潮仍在持续上升。制药行业的合并和收购一直持续存在，而在每次合并的幕后，是那些年复一年坐在同一张办公桌前，却看到雇主名称变更了三四次的数据经理和 SAS 程序员。在整个过程中，雇主的变更带来了病例报告表（CRF）设计、变量名称以及他们所处理的不同化合物的数据格式的变更。当需要为监管提交整合数据时，花费了大量时间来决定用于集成数据库的结构和变量名称。而这仅仅是开始。进行实际转换和整合所花费的时间通常要大得多。随着编程小时数的累积，参与其中的人开始认识到在整个行业拥有统一标准的好处。

制药和生物技术公司并非唯一经历合并的组织。在 20 世纪 90 年代末和 21 世纪初，许多 CRO 也进行了整合。除了需要跟踪各种客户之间的众多数据标准外，CRO 的 SAS 程序员还必须处理由于与其他 CRO 整合而内部使用的不同数据格式。其中一些 CRO 参与了整合项目，涉及的化合物在开发的每个新阶段都在一个组织和 CRO 之间传递。结果，即使是任何临床试验数据集中最基本的关键标识符——受试者 ID，有时在每个研究中也被唯一命名。因此，随着编程小时数的累积，CRO 的关键决策者开始认识到在整个行业拥有数据标准的好处。

然而，如果没有所有临床试验数据的最大消费者——美国食品药品监督管理局（FDA）的支持，这项发展行业范围内标准的草根倡议就无法起步。虽然一些 FDA 审评人员已经习惯于某些赞助商提供的数据格式，但大多数人仍然不得不处理一个赞助商到另一个赞助商之间完全不同的数据格式和结构。在处方药用户费法案（PDUFA，通常发音为 *puh-DOO-fa*）首次生效之前，这可能并不那么麻烦。在 PDUFA 之前，审查时钟不存在，新药申请（NDA）和生物制品许可申请（BLA）的两年审查是常态。然而，随着 PDUFA 的通过，审查周期最初被规定为 12 个月（现在已缩短至 10 个月）。随着这些审查时钟，以及对随 NDA 和 BLA 提交一起打包的电子数据进行仔细检查的期望不断提高，审评人员发现自己不得不以更少的资源做更多的事情。

2004 年一些关键事件的后果给 FDA 审评人员带来了更大的压力。一项是关于儿童使用抗抑郁药自杀风险的调查。另一项是 Vioxx 从市场撤出。由于这两起备受关注的安全问题，医生、患者和赞助商都突然有了切身利益，想要知道他们用于治疗抑郁症、关节炎或其他多种衍生症状的药物，无论是开方、服用还是销售，是否带来了超过了其益处的风险。这些类别效应判定的重担落在了 FDA 临床和统计审评人员身上，他们是唯一能够获取所有数据以便做出明智决策的人，而公众、医生、行业、国会议员和媒体都突然要求做出这些决策。然而，当所考虑的药物类别涉及来自众多不同赞助商的 10 种不同化合物，并且有同样多种不同的数据格式时，这绝非易事。“如果我们能将所有需要的数据放在一个巨大的数据库中，那该多好，”一些 FDA 审评人员问道。幸运的是，在 FDA 内部，某些审评人员、团队负责人和部门主管都开始认识到在整个行业拥有数据标准的好处。为了引用一位特别喜欢在行业会议上推广数据标准的 FDA 部门主管的一句常用语，20 世纪 90 年代末的口号变成了“直接 CDISC 化”。

FDA 对数据标准的支持不仅体现在会议讲台上。自 2003 年 10 月 SDTM 实施指南（IG）版本 3.1 草案发布以来，FDA 已发布多份文件，表明其对数据标准的支持。这些文件的摘要见表 1.1。

### 表 1.1：支持数据标准的 FDA 文件和事件

| 时间 | 事件 |
| :--- | :--- |
| 2004 年 7 月 | eCTD 研究数据规范引用 SDTM 用于汇总数据 |
| 2006 年 3 月 | “开发数据标准”被列为 FDA 关键路径机遇列表中的机遇 #44 |
| 2006 年 9 月 | SDTM/ADaM 试点项目审查完成，并在 CDISC 交流会上介绍了结果 |
| 2006 年 9 月 | 旧版 e-NDA 指导文件被撤销（使 eCTD 研究数据规范成为唯一与提交数据相关的指导文件） |
| 2006 年 12 月 | 要求提交电子数据的拟议规则在《联邦公报》上发布 |
| 2008 年 5 月 | PDUFA IV IT 计划的首个版本发布，对 SDTM 做出了众多承诺 |
| 2009 年 10 月 | 研究数据规范版本 1.5 发布，特别引用分析数据模型（ADaM）标准用于分析数据 |
| 2010 年 3 月 | CDER 数据标准计划版本 1.0 发布，承诺采用 CDISC 标准 |
| 2011 年 5 月 | “CDER 常见数据标准问题文件”版本 1.0 发布，指出 CDER“强烈鼓励赞助商以标准形式提交数据” |
| 2012 年 2 月 | 草案 FDA 指导文件“以电子格式提供监管提交——标准化研究数据”（又称“电子数据指导”）发布，以确立“FDA 建议赞助商和申请人以标准化电子格式提交研究数据”的建议 |

如今，任何参加 SAS 用户大会、却在与 CDISC 相关的会议中苦苦寻找空座的人，都能切实感受到 CDISC 实施者的庞大队伍。管理人员正在宣扬数据标准的福音，软件供应商正在演示利用 CDISC 数据的工具，FDA 演讲者正在推广他们对 CDISC 的偏好，而 FDA 文件正在建议将 SDTM 和 ADaM 模型作为赞助商 NDA 和 BLA 提交的使用格式。

尽管如此，电子数据提交（信不信由你）仍然是可选的。许多化合物难以超越开发的 I 期。实施者在不同对标准的理解以及似乎在 SDTM IG 中没有明确归属的研究特定数据方面苦苦挣扎。因此，虽然为监管提交决定“CDISC 化”变得更加明确，但 CDISC 转换发生的阶段以及转换的程度却不那么清晰。研究阶段、组织规模、标准知识以及资源数量都会影响决策过程。





### 哪些模型可用以及在哪里使用

拥有通用数据标准的优势主要面向数据的审阅或分析用户。在各项研究中，医学和统计数据审阅员与分析师，无论是位于申办方一侧还是监管审评一侧，都开始从对任何特定研究中数据组织方式的近乎即时熟悉中获益。无论数据是非临床SEND数据、SDTM汇总数据还是ADaM分析文件，此规律均适用。

然而，对于负责将数据放入这些标准格式的人来说，工作量要大得多。在数据标准出现之前，NDA和BLA申报中通常只提供一组数据。这些数据集中的许多往往是原始CRF数据与分析文件之间的混合体。结构和变量名通常与原始数据库表匹配，因此只需很少的处理。现在，不仅需要担心从原始数据表到SDTM领域可能劳动密集的转换过程，还需要从SDTM领域创建ADaM数据集。

对于拥有充足资源投入标准实施的组织来说，这一过程可能是可管理的。为客户进行大量转换的CRO有机会在每次新迭代中精简其实施流程。某些技术先进的组织，例如拥有专有电子数据采集（EDC）系统和数据标准专家知识的软件公司，能够开发自动化工具，以协助从原始CRF数据到完全符合SDTM领域及后续ADaM数据文件的转换过程。

对于高流量且资源充足的组织，问题不总是它们是否有能力实施SDTM和ADaM，更多的是考虑在开发阶段下，所付出的努力是否值得（阶段越早，药物最终进入申报的可能性就越小）。对于其他所有人来说，鉴于缺乏专业知识和资源，观望的方法可能更具吸引力。

然而，最终，某些医疗产品将在开发中推进，当它们推进时，做好准备更好。因此，本书的目标是提供以下内容：

- 决定何时开始实施CDISC标准的考量因素
- 如何开始CDISC实施以及如何推进的建议
- 基于SAS软件的工具，用于协助创建CDISC数据和元数据文档（以及如何使用它们的说明）
- 如何检查CDISC数据合规性的信息
- 关于使用CDISC数据进行分析和审阅的工具信息

### 从临床数据采集标准协调（CDASH）标准开始

成为CDISC组织的最佳方式是在数据采集的初始步骤——CRF（病例报告表）中开始实施标准。临床数据采集标准协调（CDASH）（http://www.cdisc.org/cdash）标准是为回应FDA关键路径机会列表中的机会#45而创建的，该机会标题为“病例报告表标准共识”。尽管该计划的一部分是为了标准化CRF的外观和感觉，但在CDISC实施者眼中，该计划的很大一部分是为了标准化临床数据库中捕获的数据元素的变量名。拥有与SDTM术语一致的此类标准将使转换为SDTM容易得多。在任何数据管理系统背后都有CDASH结构的情况下，某些SDTM领域，如不良事件（AE）、人口统计学（DM）和合并用药（CM），在初始数据提取到SAS数据集时几乎可以立即准备好SDTM。总共，CDASH标准涵盖16个领域，涵盖大多数治疗领域和临床研究类型中常见的领域。如需进一步阅读，CDASH发布的文档（版本1.1）于2011年1月发布，包含实施建议、最佳实践、监管参考以及大量其他与CDASH相关的信息。

对于从零开始的任何组织，实施CDASH应该是一个容易的决定，因为它消除了开发新的组织特定标准的必要性。但是，除非数据管理系统碰巧预装了CDASH默认模板，否则实施现有标准仍可能需要大量工作。没有这些模板，成功实施的一个重要元素是确保将适当的专业知识付诸实践。仅具备CDASH的基本知识可能不够。拥有涵盖CDASH、SDTM和ADaM的广泛知识可以帮助防止例如源数据中的变量名与SDTM或ADaM数据中的变量发生冲突。仔细部署并适当关注下游标准，可以避免日后不必要的变量重命名。

拥有在CDASH出现很久之前就建立的数据管理和EDC系统的较大、较老或高流量组织，可能不会从立即切换到CDASH中获益太多，因为这会对资源和时间表产生影响。对于这些组织，必须在如何以及何时开始CDISC实施过程的想法和构思中投入一定的创造力。

无论情况如何，无论真实源数据来自完全的CDASH环境还是与之毫无相似之处的东西，在SDTM实施者眼中，源数据都可以被视为各种灰色阴影。在深入程序化转换过程之前，需要讨论绘制转换计划这一非常重要的步骤。

### 实施计划与治理的必要性

在实际CDISC实施发生之前，无论是从CDASH到SDTM的转换还是从SDTM创建ADaM数据，记录从一个数据源到另一个数据源的精确映射通常是个好主意。这样做的好处有三点：

- 它允许工作从规划者移交给程序员，从而消除了需要由同一个人执行这些功能的必要性。
- 它为程序员提供了一个事先讨论、审阅和批准的计划。它还将防止一个程序员的临时决定与同一项目中另一个程序员的决定发生冲突。
- 它提供了一个规范，最终工作成果可以在过程中对照其进行检查和参考。

任何花费大量时间尝试实施CDISC标准的人可能都会很快意识到，尽管有相反的努力，其中大部分都存在解释空间。因此，一个人的解释与另一个人的解释不同的可能性很大，而这正是另一种与标准相关的冲突的基础——即两个或多个意志坚强的个人之间的摩擦，他们各自对如何实施有自己的解释。

为了处理这一不可避免的问题，许多组织已经发展出一种治理形式，其中有关争议问题的决定由一组专家达成一致。这些问题提交给管理委员会并由其做出决定的过程可能有所不同。委员会可以负责审阅和批准组织内开发的所有文档规范，也可以仅在某些问题上介入发表意见，尤其是那些可能影响所有项目的宏观问题。

对于较小的组织，使用管理委员会可能是不必要的或不切实际的。映射决定可以由高级人员或外部顾问做出。无论组织的规模或地位如何，为了避免日后发生冲突，在实际工作开始之前审阅和批准映射规范，至少可以防止仅仅因为反映了已有做法而做出错误决定。

### SDTM考量因素

如前所述，关于如何以及何时实施SDTM的决定并不总是容易的。等到III期研究解盲并发生上市前申报会议，通常可能意味着在短时间内转换大量数据。另一方面，转换所有研究，从首次人体I期研究开始，可能意味着在可能永远不会进入II期晚期或III期试验的研究转换上投入大量精力，而SDTM转换的好处正是在这些阶段才能真正体现。

为这些决定苦恼的组织应考虑以下问题：

- 您是否具备实施SDTM所需的专业知识和资源？

适当且合规的实施很重要，以确保依赖标准的工具正常工作，并且您的数据用户（例如监管审评员）在使用时有愉快的体验。尽管本书的目标是帮助使过程更容易，但它不会教授SDTM的微妙细节。为此，最佳参考是最新版本的


SDTM IG。它包含不容忽视的大量细节和说明。对于较棘手的问题，例如如何建模看似没有明确领域的数据，请向可用的各种留言板上的顾问或在线专家寻求建议。即使具备适当的专业知识，转换过程也可能是一项繁琐的工作。请确保您有足够的资源来进行正确实施。

- 如果要转换每一项研究，您的管道中是否有足够的研究，以便实现高效且陡峭的学习曲线？

像任何事情一样，熟能生巧，两次实施之间花费的时间越少，您就越不容易忘记上次是如何做的。因此，一次性的 SDTM 转换不会让您通过后续迭代来微调该过程。

- 您是否有稳定的环境来允许研究之间转换过程的某些部分实现自动化？

基础性变化，例如企业合并或您的 EDC 供应商倒闭，很难提前准备。然而，在某些情况下，您可能能够预测不同研究之间数据库设计不同的可能性。如果设计确实发生变化，那么您将难以构建跨研究的自动化转换流程。无论第一次转换如何，都将是一次学习经历。但随着每次后续转换，跨研究的原始 CRF 数据之间的相似性越多，您就会发现越多机会使转换更高效，例如使用 SAS 宏或标准程序来转换某些领域。

- 您是否计划使用任何工具，当用于 SDTM 数据时，这些工具可以使数据清理、安全性审查或分析等下游流程更高效？

某些现成的工具可以使数据审查（尤其是安全性数据审查）更加容易，前提是数据符合 SDTM 标准。如果您希望生成利用 SDTM 的审查工具可以创建的患者档案或其他报告和摘要，那么您肯定会从 SDTM 转换中受益。本书将讨论其中一些审查工具。

- 您目前处于哪个开发阶段？

许多监管指导文件提供了关于如何将安全性数据纳入申报的建议。它们倾向于区分来自健康志愿者的 I 期安全性数据与与正在考虑批准的人群、剂量和治疗方案更相关的 II 期和 III 期研究数据。您还必须考虑实验性疗法的脱落率。最终进入监管申报的产品是例外而非常态，并且在它们进入申报时，不整合或转换 I 期数据可能是一个值得考虑的选项，因为此类数据（除潜在的 PK 结果、PD 结果或两者之外）与对产品安全性和有效性的审查相关性较低。然而，处于后期开发阶段的产品可能会从实施 SDTM 的起点中获得更好的回报。

- 我是否应该考虑分阶段实施？

也许您或您的组织缺乏进行全面 SDTM 转换所需的资源或专业知识。您仍然可以从将某些关键领域（例如不良事件、人口学、合用药物和实验室数据）置于一种格式中受益，即使该格式不完全符合 SDTM 标准，也非常接近。这样做将有助于标准程序的开发，可能足以使用某些工具，并且如果以后需要进行全面转换，也会使其更加容易。但是，请记住，FDA 申报可能需要完全合规的实施。

### ADaM 注意事项

分析数据模型（ADaM）模型文档的第一个版本于 2004 年 12 月以最终形式发布。它包含了关于分析数据集的一般注意事项。从 2006 年 4 月开始，ADaM 团队开始朝着两个重要目标努力：

- 定义一个适用于许多常见分析需求的标准数据结构
- 创建 ADaM 实施指南

与此同时，FDA 审查员可以使用的模拟申报的想法开始获得一些关注，以查看 SDTM 和 ADaM 数据标准在多大程度上满足了他们对模拟审查的需求。这一想法发展成了第一个 SDTM/ADaM 试点项目。在一年的时间里，行业志愿者热切地将此示例申报整合在一起，FDA 志愿者则勤奋地仔细评估数据、汇总评论并讨论他们的发现。建设性的反馈帮助 ADaM 团队开展新版本模型文档和第一个实施指南的工作。

模型文档（ADaM 版本 2.1）和实施指南（ADaM IG 版本 1.0）的草案于 2008 年 5 月发布以征求公众意见。两份文件的最终版本于 2009 年 12 月出版，并作为本书中与 ADaM 相关主题的基础。它们可以在 CDISC 网站上找到：http://www.cdisc.org/adam。

本实施指南的重要性不容低估。终于，有一份文件可以让行业标准化统计和医学审查员需要验证赞助商结果、评估结果稳健性并探索数据趋势的重要分析数据集。了解数据的格式和结构在某种程度上之前已在 FDA 审查员之间得到审查，这使实施者有一定程度的信心，让他们可以放弃公司或药物特定的格式，转而采用一种最终将广为人知的新 CDISC 标准。

ADaM 2.1 模型文档强调了与 ADaM 数据相关的某些基本原则。如文档所述，分析数据集及其关联元数据必须具有以下特征：

- 促进清晰且无歧义的沟通
- 在分析数据及其源数据（最终为 SDTM）之间提供可追溯性
- 可由常用软件工具轻松使用

此外，分析数据集必须具有以下特征：

- 附带元数据
- 可直接用于分析

在组织内部是否实施 ADaM 标准的决定，与 SDTM 决定相比应该更容易、更直接。首先，ADaM 数据的一个假设是存在相应的 SDTM 数据，您的 ADaM 数据可以追溯到该数据。因此，您必须首先问的问题是 SDTM 源数据是否存在。如果存在，接下来的问题是，从分析角度来看，您正在处理的研究规模有多大。为小型、基于安全性和 PK 的 I 期研究从 SDTM 数据创建 ADaM 数据所付出的努力，应与潜在的有限收益相权衡。这是因为 a) 此类研究的分析通常相当基础，且 b) 此类试验的分析数据集很少被期望用于监管申报。然而，强烈建议至少创建 ADSL 数据集。这个只包含每个受试者一条记录的数据集，是 ADaM 申报的最低数据集要求。即使对于小型早期试验，它也可以作为捕获标志和与每个受试者在试验中的经验相关的某些关键信息的单一来源很有用。

另一方面，即使有受控临床试验的 SDTM 源数据和推断统计计划，实施 ADaM 也不一定是必然的结果。一种不推荐的方法是，实施许多人称为 SDTM+ 的内容。使用这种方法，会向 SDTM 领域添加变量以协助分析。这些变量可以包括治疗组标识符、额外标志、SDTM 日期转 SAS 日期变量的转换，以及可能的基线变化计算。虽然这种方法对某些人来说可能很方便，但出于两个主要原因不推荐：

- 添加到 SDTM+ 数据集的变量可能会因研究、申报和赞助商而异，因此无助于促进标准化。
- SDTM+ 数据集通常不适合为复杂计算和推导（例如缺失值插补）提供必要的可追溯性。

因此，本书作者建议在以下两个条件都满足时使用 ADaM：

- 存在相应的 SDTM 数据集。
- 根据给定研究的统计分析计划，计算了非平凡的推导、插补和/或推断。




并非所有分析数据都能适应预定义的分析数据结构之一，例如ADaM基础数据结构（BDS）。如果您未使用ADaM文档中提到的特定数据结构，至少也应考虑遵循先前提到的分析数据集基本原则。

首次实施CDISC标准的机构（尤其是早期临床试验机构）面临的难题在于：虽然几乎总是需要某种分析数据来制作临床研究报告的摘要，且资源和时间表都基于这一假设，但SDTM数据在很多方面主要用于提交。如本章开头所述，过去“旧时光”里，有些组织直接从原始CRF数据转到分析数据，或者两者混合，其明显优势在于：少了一个生成分析数据的耗时步骤。

基于此，作者承认存在一种情形，您可能会选择直接从原始CRF数据转到ADaM，中间不进行SDTM转换。这种情形是指：由于时间紧迫且资源有限，唯一的其他替代方案是完全不遵循ADaM标准，也不创建SDTM数据。图1展示了这两种情形。

### 图1.1：实施CDISC标准的情形

![](img/0b98b043edf642004ee0a0c6df35e2b6_30_0.png)

选项A（首选）：
从临床数据库到
SDTM再到
ADaM的线性转换。

选项B（不推荐）：
SDTM与ADaM同时创建，
或在ADaM之后创建。
回溯到SDTM的可追溯性是
事后完成的。

如果您选择选项B，面临的主要风险是：当（或如果）创建SDTM数据时，可能很难确保预先存在的ADaM数据集中的记录能够正确追溯到这些新的SDTM数据。在某些情况下，您可能更适合重新创建ADaM数据，尽管这会导致工作重复。还应注意，所谓的ADaM数据在拥有可追溯的元数据和SDTM数据之前，并不真正遵循该模型。

作者希望本书中涵盖的基于SAS软件的工具以及如何使用这些工具的信息，能够使转换到CDISC标准变得足够容易，从而与使用CDISC数据进行探索和分析所获得的效率相平衡。换句话说，我们希望为读者提供信息和工具，使选项B成为无需考虑的选项。

### 章节摘要

制定行业范围数据标准的动机是多方面的。然而，何时以及如何适应任何CDISC标准的决策则更为复杂一些。本章提出了一些考虑因素以协助这些决策。在本书中，我们将提供许多工具和示例，以简化转换过程。

## 第2章：用于Base SAS实现的SDTM元数据和Define.xml

- SDTM元数据 .................................................... 14
  - 目录元数据 ................................... 15
  - 变量级元数据 ...................................... 16
  - 代码表元数据 ............................................ 19
  - 值级元数据 ......................................... 22
  - 计算方法元数据 ................................ 24
- 构建define.xml ............................................ 25
  - 定义文件头元数据 .................................. 26
  - 定义文件创建SAS程序 ............................. 26
- 章节摘要 ................................................ 27

本章提供了实现我们用于创建SDTM数据库的Base SAS解决方案所需的SDTM元数据。Microsoft Excel文件用于存储SDTM元数据，第3章中介绍的SAS代码将利用这些元数据来创建SDTM数据集。本章最后介绍了一个SAS宏，它使用存储在Microsoft Excel中的SDTM元数据来创建define.xml文件。

### 更多信息

- 附录B - SDTM元数据
- 附录D - %make_define SAS宏

### 另请参阅

- 研究数据汇总模型实施指南版本3.1.2
- CDER通用数据标准问题文档（版本1.1/2011年12月）
- 病例报告汇总数据定义规范（define.xml）版本1.0
- SDTM IG V3.1.2元数据提交指南草案版本1.0

### SDTM元数据

我们断言，为了快速且准确地构建SDTM文件，拥有良好的元数据来驱动您的流程至关重要。然而，为了论证起见，让我们仅使用Base SAS来执行SDTM数据转换。您可能会编写类似这样的SAS程序：

```
data dm;
set sourcedata.demographics;
length usubjid $ 24 race $ 30;
label usubjid = "Unique Subject ID"
race = "Race";
usubjid = put(subject,10.);
if nrace = 1 then
race = "WHITE";
else if nrace = 2 then
race = "BLACK OR AFRICAN AMERICAN";
else if nrace = 3 then
race = "OTHER";
run;
```

1. 变量长度隐藏在SAS代码中，这使得它们难以全局更改，并且难以在各领域中保持一致。
2. 变量标签隐藏在SAS代码中，这使得它们难以全局更改，并且难以在各领域中保持一致。
3. SDTM受控术语隐藏在SAS代码中，这使得验证、维护以及将其放入define.xml文件变得困难。

如果您对SDTM转换工作采用这种Base SAS方法，则会遇到以下问题，因为您的SDTM元数据隐藏在SAS代码中：

- 您的SAS代码将难以维护。
- 在SDTM领域中实现变量属性一致性将会很困难。长度、标签和变量类型在不同领域中针对同一变量可能会有所不同。
- 为您的提交构建适当的define.xml文件将非常困难。最好的情况下，您的define.xml文件将基于观察到的数据，并省略未实际观察到的可能受控术语值。

在本章中，我们使用Microsoft Excel文件来存储SDTM元数据，以便日后在SAS中使用。您可以（并且可能应该）将元数据存储在比Microsoft Excel文件更好的工具中，例如关系数据库（如Oracle）或类似SAS临床数据集成（将在第5章讨论）的工具。但是，出于本章的目的，我们选择了Excel文件格式，因为它对大多数用户来说很容易获得，并且往往是在缺乏足够软件的情况下业务数据的常见交换机制。我们的目标是建立一个中央SDTM元数据存储库，以便您可以更轻松地生成有效的SDTM领域，并最终构建适当的define.xml文件。

我们遵循的CDISC元数据标准是来自http://www.cdisc.org/define-xml网站的病例报告汇总数据定义规范（CRT-DDS或define.xml）最终版本1.0，发布于2005年。我们使用的SDTM目标元数据是SDTM版本1.2和实施指南3.1.2。CDISC提供的元数据电子表格sdtmv1_2_sdtmig3_1_2_009_03_27_final.xls，位于http://www.cdisc.org/sdtm和http://www.cdisc.org/extraction/index.php?a=120的“生产标准”下，也为填充稍后提到的某些SDTM元数据提供了良好的来源。不幸的是，此元数据电子表格目前仅供下载给CDISC会员。

### 目录元数据

目录元数据之所以这样命名，是因为它代表了生成define.xml文件中目录部分所需的元数据。define.xml文件中的目录就是字面意思，即领域数据集列表、它们的用途以及它们所在的位置。此元数据用于填充define.xml文件的ItemGroupDef部分。它还包含DomainKeys元数据元素中找到的关键变量排序顺序信息，您需要在Base SAS程序中对最终SDTM数据集进行排序。

我们在目录元数据中使用的元数据在下表中描述。

### 表2.1：目录元数据

| Excel列 | 描述 |
| :--- | :--- |
| OID | SDTM领域的唯一标识符，也是与变量级元数据的合并键。它可以与NAME相同，但不必相同。OID是唯一的ODM标识符，不必与最终用户的NAME匹配。OID使define.xml元素能够相互引用。 |
| NAME | 将放置在define.xml中的SDTM领域名称。 |
| REPEATING | 对于每个受试者一条记录的领域（如DM），设置为No。对于每个受试者有多条记录的领域，设置为Yes。 |
| ISREFERENCEDATA | 对于受试者级数据，设置为No。对于参考数据（如试验设计模型数据集），设置为Yes。 |
| PURPOSE | SDTM数据集的用途应设置为Tabulation。 |
| LABEL | 领域的描述性标签。您可以在CDISC SDTM文档中找到标准领域的这些定义。 |
| STRUCTURE | 此处填写领域数据集结构。您可以在CDISC SDTM文档中找到标准领域的这些定义。 |
| DOMAINKEYS | 如果可能，这应该是定义SDTM领域中唯一记录的变量的逗号分隔列表。 |

（续）



| Excel Column | Description |
| :--- | :--- |
| CLASS | 设置为常规 SDTM 类。您可以在 CDISC SDTM 文档中找到为标准域定义的这些类。 |
| ARCHIVELOCATIONID | 这是对实际域数据集所在位置的文件引用。如果您假设 SDTM 域将与 define.xml 文件位于同一文件夹中，则可以将其设置为 /domainname，其中 domainname 是您的域名。例如，/.AE。 |

要查看本章使用的目录元数据，请参阅“附录 B.1 – 目录元数据”。当目录元数据放入 define.xml 并在 Internet Explorer 中呈现时，它看起来如下：

| Dataset | Description | Structure | Purpose | Keys | Location |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AE | 不良事件 | 事件 - 事件 - 每个事件每个受试者一条记录 | 表格 | STUDYID, USUBJID, AEDECOD, AEISTDTC | ... |
| DM | 人口学 | 特殊用途 - 特殊用途 - 每个事件每个受试者一条记录 | 表格 | STUDYID, USUBJID | ... |
| EX | 暴露 | 干预 - 每个受试者每个恒定给药间隔一条记录 | 表格 | STUDYID, USUBJID, EXTRT, EXSTDTC | ... |
| LB | 实验室检查 | 发现 - 发现 - 每个受试者每项实验室检查一条记录 | 表格 | STUDYID, USUBJID, LBCAT, LBTESTCD, VISITNUM | ... |
| SUPPQM | DM - 补充限定符 | 补充限定符 - 补充限定符 - 每个限定符一条记录 | 表格 | STUDYID, RDOMAIN, USUBJID, IDVAR, IDVARVAL, QNAM | ... |
| TA | 试验分组 | 试验设计 - 每个受试者每个计划要素一条记录 | 表格 | STUDYID, ARMCD, TAETORD | ... |
| TE | 试验要素 | 试验设计 - 每个计划要素一条记录 | 表格 | STUDYID, ETCD | ... |
| TI | 试验纳入/排除标准 | 试验设计 - 每个 IE 标准一条记录 | 表格 | STUDYID, IETESTCD | ... |
| TS | 试验摘要 | 试验设计 - 每个试验摘要参数值一条记录 | 表格 | STUDYID, TSSEQ | ... |
| TV | 试验访视 | 试验设计 - 每个分组每个计划访视一条记录 | 表格 | STUDYID, VISITNUM, ARMCD | ... |
| XP | 患者评分 | 发现 - 每个受试者每次访视一条记录 | 表格 | STUDYID, USUBJID, XPTESTCD, VISITNUM | ... |

### 变量级元数据

域级或数据集级元数据是关于 SDTM 域本身的描述性信息。此元数据用于域变量内容或 define.xml 文件的 ItemRef 组件。它也用于 define.xml 文件的 ItemDef 变量定义部分。此元数据是在 Base SAS 中构建 SDTM 域的主力，因为它保存了每个 SDTM 域和变量的定义框架。此元数据包含诸如 SAS 标签、SAS 变量类型、SAS 变量长度、任何代码列表名称及其他关联元数据的定义。此元数据中的每一行都代表 SDTM 域数据集中的一个变量。

变量级元数据在以下表格中描述。

### 表 2.2：变量级元数据

| Excel Column | Description |
|---|---|
| DOMAIN | 这是 SDTM 域的名称，应与目录元数据文件中的 NAME 匹配。 |
| VARNUM | 变量在 SDTM 域中出现的顺序，以及它在 define.xml 中出现的顺序。您可以从 SDTM 元数据电子表格 sdmv1_2sdmiv3_1_2_2009_03_27_final.xls 获取 SDTM 变量的一般顺序。但是，如果您按照 SDTM 允许的方式向域添加变量，则需要尽可能插入这些变量。 |
| VARIABLE | 由 CDISC 规定的 SDTM 变量名称。 |
| TYPE | 根据情况，这应为文本、整数、浮点数、日期时间、日期或时间。请注意，SAS 数据集的类型仅为数值或字符，因此您需要添加此较低级别的变量类型特异性。 |
| LENGTH | 仅适用于整数、浮点数或文本类型的 SDTM 变量长度。对于 SAS 数值变量，通常可以将其设置为 8。对于字符变量，您需要定义此长度。请注意，CDISC 不规定变量长度。您应该停下来斟酌您的标准长度应为多少。还请注意，FDA 在“CDER 常见数据标准问题文档”中解决了文本变量不必要冗长的问题。 |
| LABEL | 由 CDISC 规定的 SDTM 变量标签。 |
| SIGNIFICANTDIGITS | 如果 type=float，则应填充表示变量小数位数的整数。 |
| ORIGIN | 此文本应描述变量的来源。例如，“CRF page 5”、“Central laboratory data”，甚至对于像 AGE 这样的 SDTM 变量，“derived”。 |
| COMMENT | 这是一个自由文本字段，您可以在其中放置关于变量的任何注释。请注意，如果您定义了计算方法，则标准 CDISC 提供的样式表会将该文本放在 define.xml 文件的“Comment”列中。 |
| DISPLAYFORMAT | 这是数值的显示格式。 |
| COMPUTATIONMETHODOID | 如果变量具有计算方法，则此变量指向该计算方法的唯一标识符（例如 AGE CALCULATION）。 |
| CODELISTNAME | 如果变量具有受控术语（无论是否由 CDISC 提供），则此变量指向该代码列表的唯一标识符。此 CODELISTNAME 值还用于填充 CODELIST OID。 |
| MANDATORY | 这指定变量的观察值是否必须存在且不为空。可以填充为 Yes 或 No。作者建议将核心定义为 Required 的 SDTM 变量设置为 Yes。否则，设置为 No。 |
| ROLE | 一般来说，这是由 CDISC 规定的 SDTM 变量角色。 |
| ROLECODELIST | 此处我们将此设置为 ROLECODE，作为指向 ROLE 的 ROLECODE 代码列表的唯一标识符。 |
| VALUELISTOID | 如果变量具有值级元数据，则此变量指向值级元数据的唯一标识符。例如，在本章后面的 SDTM LB 实验室数据域中，LBTESTCD 具有与值级唯一 ID LBTESTCDVALUE 关联的值级元数据。 |

要查看本章使用的变量级元数据，请参阅“附录 B.2 – 变量级元数据”。当变量级元数据放入 define.xml 并在 Internet Explorer 中呈现时，AE 域的部分看起来如下：

| Variable | Label | Type | Controlled Terms or Format | Origin | Role | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| STUDYID | 研究标识符 | 文本 | | 派生 | 标识符 | |
| DOMAIN | 域缩写 | 文本 | | 派生 | 标识符 | |
| USUBJID | 唯一受试者标识符 | 文本 | | 派生 | 标识符 | |
| AESEQ | 序列号 | 整数 | | 派生 | 标识符 | |
| AETERM | 不良事件报告术语 | 文本 | | CRF 第 6 页 | 主题 | |
| AEDECOD | 字典派生术语 | 文本 | 代码列表 AEDECOD | 派生 | 同义词限定符 | |
| AEBODSYS | 器官系统或器官类 | 文本 | 代码列表 AEBODSYS | 派生 | 记录限定符 | |
| AESEV | 严重程度强度 | 文本 | 代码列表 AESEV | CRF 第 6 页 | 记录限定符 | |
| AESER | 严重事件 | 文本 | 代码列表 NY | CRF 第 6 页 | 记录限定符 | |
| AEACN | 对研究治疗采取的措施 | 文本 | 代码列表 ACN | CRF 第 6 页 | 记录限定符 | |
| AEREL | 因果性 | 文本 | 代码列表 AEREL | CRF 第 6 页 | 记录限定符 | |
| AESTARTTC | 不良事件开始日期/时间 | 日期 | | CRF 第 6 页 | 时间 | |
| AEENDTC | 不良事件结束日期/时间 | 日期 | | CRF 第 6 页 | 时间 | |
| AESTARTY | 不良事件开始研究日 | 整数 | | 派生 | 时间 | |
| AEENDY | 不良事件结束研究日 | 整数 | | 派生 | 时间 | |

### 代码列表元数据

代码列表是应用于 SDTM 变量的受控术语。此受控术语的一个示例附加到 DM 域中的 SEX 变量。SEX 变量具有名为 "SEX" 的 CDISC 定义受控术语集，其中包括 M=Male、F=Female 和其他代码。您可能需要从多个地方获取代码列表数据。您可以通过访问 CDISC 网站 http://www.cdisc.org/terminology 获取 CDISC 标准 SDTM 代码列表，该网站将指向 NCI 企业词汇服务 (EVS)。EVS 以 Microsoft Excel 格式为您提供代码列表。您的数据可能还会使用其他代码列表。这些代码列表可能是您公司或试验特有的。最后，您可能需要指向外部代码列表，例如用于各种医学词典的代码列表。




代码列表元数据在以下表格中描述。

### 表 2.3：代码列表元数据

| Excel 列 | 描述 |
|---|---|
| CODELISTNAME | 代码列表的唯一短名称。这也用于 define.xml 文件中的代码列表 OID。对于来自已发布 CDISC 受控术语的代码列表，您可以在蓝色高亮的“CDISC 提交值”列中找到此名称。否则，您可以根据需要自行定义此 CODELISTNAME。 |
| RANK | 这是代码列表项的可选排序顺序。如果按字母顺序足够，则 RANK 可以留空。但是，如果编码术语应按更合理的非字母顺序列出，则 RANK 应指示该顺序。 |
| CODEDVALUE | 这是您将在 SDTM 文件的结果字段中找到的值，例如。对于来自已发布 CDISC 受控术语的代码列表，您可以在“CDISC 提交值”列（未蓝色高亮）中找到这些值。否则，您可以根据项目需要自行定义这些值。 |
| TRANSLATED | CODEDVALUE 的文本“翻译”，通常与 CODEDVALUE 相同。对于来自已发布 CDISC 受控术语的代码列表，您可以在“CDISC 同义词”列中找到这些翻译值。如果“CDISC 同义词”列为空，您可以将“CDISC 提交值”的值复制过来作为此值。如果这不是针对 CDISC 受控术语，则您可以根据项目需要自行定义这些值。 |
| TYPE | 代码列表的数据类型。可以是文本、浮点数或整数。 |
| CODELISTDICTIONARY | 外部代码列表字典的名称。仅针对外部定义的代码列表填充（例如，MedDRA）。 |
| CODELISTVERSION | 仅针对外部定义的代码列表填充。它是 CODELISTDICTIONARY 的版本号。 |
| SOURCEDATASET | 此变量指向包含将映射到 SDTM 受控术语的变量的源数据集。对于没有直接源数据关联的代码列表，可以留空。 |
| SOURCEVARIABLE | 此变量指向将映射到 SDTM 受控术语的源变量。对于没有直接源数据关联的代码列表，可以留空。 |
| SOURCEVALUE | 此变量指向包含将映射到给定 SDTM 受控术语值的实际值的源变量值。对于没有直接源数据关联的代码列表，可以留空。 |
| SOURCETYPE | 应设置为数字或字符，具体取决于 SOURCEVARIABLE 在 SAS 中是数值还是字符。对于没有直接源数据关联的代码列表，可以留空。 |

> 请注意，以下四个变量在第 3 章的 Base SAS 代码中用于使从源到 SDTM 目标的值映射更加容易。这些变量在本章后面用于创建 define.xml 时不使用。

要查看本章使用的代码列表元数据，请参阅“附录 B.3 – 代码列表元数据”。当代码列表元数据放入 define.xml 并在 Internet Explorer 中呈现时，AESEV 代码列表的部分如下所示：

| 受控术语（代码列表）部分 | |
|---|---|
| 代码值 | 代码文本 |
| AESEV, 参考名称 (CodeList.AESEV) | |
| MILD | 等级 1: 1 |
| MODERATE | 等级 2: 2 |
| SEVERE | 等级 3: 3 |

### 值级元数据

由于 SDTM 的大量数据以名称/值对和某种规范化的数据结构组织，有时需要更具体地说明给定记录包含的内容。这种具体性可以存储在值级元数据中。您会注意到，变量级元数据中使用了许多相同的元数据字段。

值级元数据在以下表格中描述。

### 表 2.4：值级元数据

| Excel 列 | 描述 |
|---|---|
| VALUELISTOID | 值级元数据集的唯一标识符。 |
| VALUENAME | 值级元数据适用的特定值级项目。 |
| TYPE | 这应为文本、整数、浮点数、日期时间、日期或时间，具体视情况而定。请注意，SAS 数据集的类型仅为数值或字符，因此您需要添加这种较低级别的变量类型特异性。 |
| LENGTH | 仅适用于整数、浮点数或文本类型的项目长度。对于 SAS 数值变量，通常可以将其设置为 8。对于字符变量，您需要定义此长度。请注意，CDISC 不规定变量长度。您应该停下来斟酌您的标准长度应为多少。 |
| LABEL | 值级项目的标签。 |
| SIGNIFICANTDIGITS | 如果类型为 float，则应填充表示项目小数位数的整数。 |
| ORIGIN | 此文本应描述项目来源（例如，CRF 第 5 页、中央实验室数据，甚至是派生数据）。 |
| COMMENT | 这是一个自由文本字段，您可以在其中放置关于项目的任何注释。 |
| DISPLAYFORMAT | 这是数值项目的显示格式。 |
| COMPUTATIONMETHODOID | 如果该值具有计算方法，则此变量指向该计算方法的唯一标识符（例如，AGE CALCULATION）。 |
| CODELISTNAME | 如果该项目具有受控术语（无论是否由 CDISC 提供），则此变量指向该代码列表的唯一标识符。对于代码列表，我们使用 CODELISTNAME 来填充 CODELIST OID。 |
| MANDATORY | 这指定项目是否为必填项。可以填充为“是”或“否”。 |
| ROLE | 一般来说，这是由 CDISC 规定的 SDTM 项目的角色。 |
| ROLECODELIST | 我们将其设置为 ROLECODE，用于所有记录，作为指向定义 ROLE 受控术语的 ROLECODE 代码列表的唯一标识符。 |

要查看本章使用的值级元数据，请参阅“附录 B.4 – 值级元数据”。当值级元数据放入 define.xml 并在 Internet Explorer 中呈现时，您可以在两个位置看到它。如果您查看 LB 变量元数据中的变量 LBTESTCD，您会将其视为一个超链接：

| 变量 | 标签 | 类型 | 受控术语或格式 | 来源 | 角色 | 注释 |
|---|---|---|---|---|---|---|
| STUDYID | 研究标识符 | text | | 派生 | 标识符 | |
| DOMAIN | 域缩写 | text | | 派生 | 标识符 | |
| USUBJID | 受试者唯一标识符 | text | | 派生 | 标识符 | |
| LBSEQ | 序列号 | integer | | 派生 | 标识符 | |
| LBTESTCD | 实验室检查或检查简称 | text | 代码列表 LBTESTCD | 派生 | 主题 | |

如果您单击该超链接，它将带您进入值级元数据表，您可以在其中查看 LBTESTCD 的值级元数据：

| 源变量 | 值 | 标签 | 类型 | 受控术语或格式 | 来源 | 角色 | 注释 |
|---|---|---|---|---|---|---|---|
| LBTESTCD | ALB | 白蛋白，微白蛋白 | float | | 中央实验室 | | |
| LBTESTCD | ALP | 碱性磷酸酶 | float | | 中央实验室 | | |
| LBTESTCD | ALT | 丙氨酸氨基转移酶，SGPT | float | | 中央实验室 | | |
| LBTESTCD | AST | 天门冬氨酸氨基转移酶，SGOT | float | | 中央实验室 | | |
| LBTESTCD | BILIDIR | 直接胆红素 | float | | 中央实验室 | | |
| LBTESTCD | BILI | 胆红素，总胆红素 | float | | 中央实验室 | | |
| LBTESTCD | GGT | γ-谷氨酰转肽酶 | float | | 中央实验室 | | |
| LBTESTCD | HCT | 血细胞比容 | float | | 中央实验室 | | |
| LBTESTCD | HGB | 血红蛋白 | float | | 中央实验室 | | |
| LBTESTCD | PROT | 蛋白质 | float | | 中央实验室 | | |

### 计算方法元数据

尽管 CDISC SDTM 可以描述为主要包含临床试验的收集数据，但您可以在 SDTM 中存储一些派生信息。问卷的总分、派生的实验室值，甚至 DM 中的 AGE 变量都可以被视为适合存储在 SDTM 中的派生内容。define.xml 文件为您提供了一个存储此派生的位置，因此我们有元数据来保存该信息。

计算方法元数据在以下表格中描述。

| Excel 列 | 描述 |
|---|---|
| COMPUTATIONMETHODOID | 此变量指向该计算方法的唯一标识符（例如，"AGECALCULATION"）。 |
| COMPUTATIONMETHOD | 描述计算方法的文本字符串。这可以是自然语言文本、伪代码，甚至是可执行代码。 |




要查看本章使用的计算算法元数据，请参阅“附录 B.5 – 计算方法元数据”。当计算算法元数据放置在 define.xml 并在 Internet Explorer 中呈现时，关于计算方法的信息位于两个位置。第一个位置在变量级元数据部分，如本章节 DM 域 define 文件片段右下角所示的 AGE：

| 变量 | 标签 | 类型 | 受控术语或格式 | 来源 | 角色 | 注释 |
|---|---|---|---|---|---|---|
| STUDYID | 研究标识符 | text | | 派生 | 标识符 | |
| DOMAIN | 域缩写 | text | | 派生 | 标识符 | |
| USUBJID | 受试者唯一标识符 | text | | 派生 | 标识符 | |
| SUBJID | 研究受试者标识符 | text | | CRF 页 1 | 标识符 | |
| RFSTDTC | 受试者参考开始日期/时间 | date | | CRF 页 | 记录限定符 | |
| RFENDTC | 受试者参考结束日期/时间 | date | | 派生 | 记录限定符 | |
| SITEID | 研究站点标识符 | text | | CRF 页 | 记录限定符 | |
| BRTHDTC | 出生日期/时间 | date | | CRF 页 | 记录限定符 | |
| AGE | 年龄 | integer | | 派生 | 记录限定符 | 计算算法：AGE CALCULATION |

如果单击该链接，将进入 define 文件的计算算法部分：

| 引用名称 | 计算方法 |
|---|---|
| AGE CALCULATION | (BRTHDT - RFSTDTC)/365.25 的整数值 |

### 构建 define.xml

使用元数据文件驱动 SDTM 域创建的一大好处是，您拥有构建 define.xml 所需的基本要素。本章前面，我们定义了以下元数据文件：

- 目录元数据文件
- 变量级元数据文件
- 代码列表元数据文件
- 值级元数据文件
- 计算方法元数据文件

### Define 文件头元数据

现在您只需再定义一组元数据，即可创建 define.xml 文件。需要定义的元数据是 define.xml 的头部信息。该元数据文件在下表中描述。

| Excel 列 | 描述 |
|---|---|
| FILEOID | define.xml 文件的唯一标识符。 |
| STUDYOID | 研究的唯一标识符。 |
| STUDYNAME | 研究的短名称。 |
| STUDYDESCRIPTION | 研究的长文本描述。 |
| PROTOCOLNAME | 研究的短名称。可以等于 STUDYNAME。 |
| STANDARD | CDISC 标准（在此例中为 SDTM）。在第 6 章中，将为 ADaM。 |
| VERSION | 标准的版本号。 |
| SCHEMALOCATION | 定义 define.xml 结构的 XML 架构文件的位置。 |
| STYLESHEET | 用于在 Web 浏览器中呈现 define.xml 文件的 XSL 样式表名称。请注意，本书中用于 SDTM 的样式表是随 define.xml 版本 1.0 发布的样式表。 |

要查看本章使用的 define 头部元数据，请参阅“附录 B.6 – Define 头部元数据”。如所定义，这种元数据本质上是关于 define.xml 本身的元数据，因此在 Internet Explorer 中打开 define 文件时，它实际上不会在视觉上呈现。

### Define 文件创建 SAS 程序

有关用于为该 SDTM 数据生成 define.xml 的带注释 SAS 宏代码，请参阅“附录 D – %make_define SAS 宏”。创建 define.xml 文件的调用如下：

```
%make_define(path=C:\SDTM_metadata, metadata=SDTM_METADATA.xlsx)
```

在此调用中，path 宏参数指向元数据电子表格和 define 文件最终存储的文件夹，而 metadata 参数指向包含上述所有元数据选项卡的 SDTM 元数据电子表格的名称。%make_define SAS 宏假设您在 define 文件头元数据字段 STYLESHEET 中定义的 XSL 样式表已经存在于 path 宏参数定义的文件夹中。

### 本章小结

在 Base SAS 中实现 SDTM 的最佳方法是大量使用元数据来驱动转换过程。

构建元数据存储库来保存您的 SDTM 元数据，既可以简化转换，也可以使构建 define.xml 文件成为可能。

利用元数据文件通过类似 make_define.sas 的程序构建 define.xml 文件。您可以根据需要自定义此程序，以创建更多元数据驱动的参数。

## 第 3 章：使用 Base SAS 实现 CDISC SDTM

### 用于 SDTM 转换的 Base SAS 宏和工具
- 创建 SDTM 代码列表 SAS 格式目录....................................31
- 创建空 SDTM 域数据集....................................32
- 创建 SDTM --DTC 日期变量....................................35
- 创建 SDTM 研究日变量....................................36
- 排序最终 SDTM 域数据集....................................37

### 构建 SDTM 数据集
- 构建特殊用途 DM 和 SUPPPDM 域 ....................................38
- 构建 LB 发现域....................................42
- 构建自定义 XP 发现域 ....................................45
- 构建 AE 事件域....................................47
- 构建 EX 暴露干预域 ....................................49
- 构建试验设计模型 (TDM) 域....................................51

### 本章小结

本章提供了一个图示示例，说明如何使用 Base SAS 编程和上一章的 SDTM 元数据实现 CDISC SDTM。使用了各种 SAS 宏来帮助轻松创建 SDTM 数据集。展示了多个域转换程序示例。

### 更多信息
- 附录 A - 源数据程序
- 附录 B - SDTM 元数据

### 另请参阅
- 研究数据汇总模型实施指南版本 3.1.2
- 病例报告汇总数据定义规范 (define.xml) 版本 1.0

### 用于 SDTM 转换的 Base SAS 宏和工具

将临床源数据转换为 CDISC SDTM 涉及的许多任务本质上是重复性的。SAS 宏语言是自动化这些重复任务的绝佳工具。本章的这一部分提供了若干 SAS 宏和一个 SAS 格式库程序，将在下一部分的各个 SDTM 转换中使用。本节详细介绍的 SAS 代码大量依赖于上一章定义的元数据文件。如果您有其他重复性 SDTM 任务，则可以在此处提供的宏之外创建其他 SAS 宏。

SDTM 创建过程的基本流程将遵循数据仓库的提取-转换-加载 (ETL) 范式。您首先需要获取数据，然后对其进行操作以满足需求。最后，将数据存储在需要的位置。下表总结了有助于数据转换过程的 SAS 宏，大致按使用顺序排列。

### 表 3.1：用于 SDTM 转换的 Base SAS 程序

| SAS 程序或宏 | 用途 |
| :--- | :--- |
| make_codelist_formats.sas | 该程序从第 2 章的 SDTM 元数据中获取受控术语和代码列表信息，并从中创建永久 SAS 格式库。在数据转换过程中，当源数据值使用 DATA 步中的 PUT 语句映射到目标 SDTM 数据值时，将使用该格式库。 |
| make_empty_dataset.sas | 该宏基于第 2 章的 SDTM 元数据创建空数据集外壳。该宏使用第 2 章的元数据来定义哪些变量属于给定的 SDTM 域，这是转换步骤的开始。该宏还创建一个宏变量，可在加载步骤中用于仅保留元数据要求所需的变量。 |
| make_dtc_date.sas | 该宏从 SAS 日期或日期时间组件变量创建 ISO8601 日期字符串。它在 DATA 步转换过程中使用。 |
| make_sdtm_dy.sas | 该宏在给出两个 SDTM *DTC 日期时创建 SDTM 研究日 (*DY) 变量。它在 DATA 步转换过程中使用。 |
| make_sort_order.sas | 该宏创建一个可在最终数据加载的排序过程中使用的宏变量。该变量基于第 2 章元数据定义中指定的所需排序顺序。在数据转换完成后，它通常在数据加载阶段很有用。 |





### 创建SDTM代码列表SAS格式目录

受控术语是SDTM的关键组成部分。SDTM受控术语用于SDTM数据集中，并且也包含在define.xml文件中。在本章中，我们需要将该受控术语应用于源数据集，以便将数据记录正确映射到SDTM记录。上一章中列出的代码列表元数据文件在此处用于创建永久SAS格式库，可按如下方式在SDTM转换中使用。以下是为您创建SAS格式库的SAS宏程序。

```
* make_codelist_formats.sas creates a permanent SAS format library
* stored to the libref LIBRARY from the codelist metadata file
* CODELISTS.xls. The permanent format library that is created
* contains formats that are named like this:
* CODELISTNAME_SOURCEDATASET_SOURCEVARIABLE
* where CODELISTNAME is the name of the SDTM codelist,
* SOURCEDATASET is the name of the source SAS dataset and
* SOURCEVARIABLE is the name of the source SAS variable.
*******************************************************************;
proc import
    datafile="CODELISTS.xlsx"
    out=formatdata
    dbms=excel
    replace;
run;

** make a proc format control dataset out of the SDTM metadata;
data formatdata;
    set formatdata(drop=type);
    where sourcedataset ne "" and sourcevalue ne "";
    keep fmtname start end label type;
    length fmtname $ 32 start end $ 16 label $ 200 type $ 1;
    fmtname = compress(codelistname || "_" || sourcedataset);
    start = left(sourcevalue);
    end = left(sourcevalue);
    label = left(codedvalue);
    if upcase(sourcetype) = "NUMBER" then
        type = "N";
    else if upcase(sourcetype) = "CHARACTER" then
        type = "C";
run;

** create a SAS format library to be used in SDTM conversions;
proc format
    library=library
    cntlin=formatdata
    fmtlib;
run;
```

此程序假设您已定义名为`library`的SAS库引用来存储这些永久SAS格式。使用名称`library`是为了让SAS能够自动查看SAS格式，而无需在OPTIONS语句中显式指定FMTSEARCH。

运行程序后，如果您查看源数据集DEMOGRAPHIC中源TRT变量的生成的SAS格式条目，您将看到：

| 格式名称 | 长度 | 最小长度 | 最大长度 | 默认长度 | 模糊度 |
|---|---|---|---|---|---|
| ARM_DEMOGRAPHIC_TRT | 19 | 1 | 40 | 19 | STD |

| 开始 | 结束 | 标签 (VER. 9.2) 18SEP2011:07:11:36 |
|---|---|---|
| 0 | 0 | 安慰剂 |
| 1 | 1 | 盐酸镇痛药 30 mg |

这为我们提供了ARM_DEMOGRAPHIC_TRT格式，可用于将DEMOGRAPHIC TRT变量映射到SDTM DM数据集中的ARM变量。

### 创建空的SDTM域数据集

由于我们花了很大精力定义SDTM域级元数据，因此在程序代码中利用它是合理的。以下是一个SAS宏，它读取该域级元数据电子表格并创建一个您可以填充的空SAS数据集。以下是该SAS宏程序及其工作原理的详细信息。

```
* make empty_dataset.sas creates a zero record dataset based on a dataset*;
* metadata spreadsheet. The dataset is calledEMPTY * where **** is
* is the name of the dataset. This macro also creates a global macro
* variable called ****KEEPSTRING that holds the dataset variables desired
* and listed in the order they should appear. [The variable order is
* dictated by VARNUM in the metadata spreadsheet.]
*
* MACRO PARAMETERS:
* metadatafile = the MS Excel file containing VARIABLE_METADATA
* dataset = the dataset or domain name you want to extract
*---------------------------------------------------------------------;
%macro make_empty_dataset(metadatafile,dataset=);
proc import
    datafile="&metadatafile"
    out=temp
    dbms=excel
    replace;
    getnames="VARIABLE_METADATA";
run;

** sort the dataset by expected specified variable order; ②
proc sort data=temp;
    where domain = "&dataset";
    by varnum;
run;

**
** create keepstring macro variable and load metadata
** information into macro variables; ③
%global &dataset.KEEPSTRING;
data _null_;
  set temp end=eof nobs=nobs;
  if _n=1 then
    call symput("var", compress(put(nobs,3.)));
    call symputx("var" || compress(put(_n_, 3.)),variable);
    call symputx("label" || compress(put(_n_, 3.)), label);
    call symputx("length" || compress(put(_n_, 3.)),
      put(length, 3.));
** valid ODM types include TEXT, INTEGER, FLOAT, DATETIME,
** DATE, TIME and map to SAS numeric or character;
if upcase(type) in ("INTEGER", "FLOAT") then
  call symputx("type" || compress(put(_n_, 3.)), "N");
else if upcase(type) in ("TEXT", "DATE", "DATETIME", "TIME") then
  call symputx("type" || compress(put(_n_, 3.)), "$");
else
  put "ERROR: not using a valid ODM type. " type=;
** create **KEEPSTRING macro variable; ①
length keepstring $ 32767;
retain keepstring;
keepstring = compress(keepstring) || "|" ||left(variable);
if eof then
  call symputx(upcase(compress("&dataset"||"KEEPSTRING")),
    left(trim(translate(keepstring,"","|"))));
run;

**
** create a 0-observation template data set used for assigning
** variable attributes to the actual data sets; ⑤
data EMPTY_&dataset;
  %do i=1 %to &var;
    attrib &var&i label="&label&i" length=&type&i.&length&i;
    if &&type&i = $ then
      retain &var&i '';
%else
    ;
    retain &var&i .;
%end;
run;
%mend make_empty_dataset;
```

执行%make_empty_dataset宏时，将创建EMPTY_**数据集并定义**KEEPSTRING全局宏变量。

- 1. 此处使用的Microsoft Excel元数据文件是上一章中描述的域级元数据文件。
- 2. 域变量按VARNUM变量中指定的变量顺序排序。此排序顺序也用于对**KEEPSTRING全局宏变量中的变量进行排序。
- 3. 此DATA步骤将我们需要的域元数据加载到域中每个变量的VAR*、LABEL*、LENGTH*和TYPE*宏参数中，以供下一步使用。
- 4. 此部分负责定义**KEEPSTRING全局宏变量，该变量将在稍后的实际域创建代码中使用。
- 5. 此DATA步骤定义SAS工作EMPTY_**数据集，这是我们稍后将填充的域外壳。

假设您为DM域按如下方式提交宏：

```
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=DM)
```

在SASWORK中，您会得到一个随后的空SAS数据集，运行PROC CONTENTS时它看起来如下：

CONTENTS过程

数据集名称      WORK.EMPTY_DM                    观测数    0
文件名           empty.dm.sas7bdat
发布创建    9.0202M3
主机创建       X64_VSPRO

按创建顺序排列的变量

| # | 变量 | 类型 | 长度 | 标签 |
|---|---|---|---|---|
| 1 | STUDYID | 字符 | 15 | 研究标识符 |
| 2 | DOMAIN | 字符 | 2 | 域缩写 |
| 3 | USUBJID | 字符 | 25 | 唯一受试者标识符 |
| 4 | SUBJID | 字符 | 7 | 研究受试者标识符 |
| 5 | RFSTDTC | 字符 | 16 | 受试者参考开始日期/时间 |
| 6 | RFENDTC | 字符 | 16 | 受试者参考结束日期/时间 |
| 7 | SITEID | 字符 | 7 | 研究站点标识符 |
| 8 | BRTHDTC | 字符 | 16 | 出生日期/时间 |
| 9 | AGE | 数值 | 8 | 年龄 |
| 10 | AGEU | 字符 | 5 | 年龄单位 |
| 11 | SEX | 字符 | 2 | 性别 |
| 12 | RACE | 字符 | 40 | 种族 |
| 13 | ARMCD | 字符 | 8 | 计划手臂代码 |
| 14 | ARM | 字符 | 40 | 计划手臂描述 |
| 15 | COUNTRY | 字符 | 3 | 国家 |

### 创建SDTM --DTC日期变量

SDTM中的日期和日期时间均表示为ISO8601字符文本字符串。这些日期字符串可以从部分日期信息中创建。以下是一个SAS宏程序，在给定SAS日期或日期时间的各个部分时，它会在DATA步骤中为您创建一个SDTM --DTC日期变量。

```
* * make_dtc_date.sas is a SAS macro that creates a SDTM --DTC date
* within a SAS datastep when provided the pieces of the date in
* separate SAS variables.
*
* NOTE: This macro must have SAS OPTIONS MISSING = ' ' set before
* it is called to handle missing date parts properly.
*
* MACRO PARAMETERS:
* dtcdate = SDTM --DTC date variable desired
* year = year variable
* month = month variable
* day = day variable
* hour = hour variable
* minute = minute variable
* second = second variable
***********************************************************************;
%macro make_dtc_date(dtcdate=, year=., month=., day=.,
                     hour=., minute=., second=.);
** in a series of if-then-else statements, determine where the
** smallest unit of date and time is present and then construct a DTC
** date based on the non-missing date variables.;
if (&second ne .) then
   &dtcdate = put(&year,z4.) || "-" || put(&month,z2.) || "-" || put(&day,z2.) || "T"
   || put(&hour,z2.) || ":" || put(&minute,z2.) || ":" || put(&second,z2.);
else if (&minute ne .) then
   &dtcdate = put(&year,z4.) || "-" || put(&month,z2.) || "-" || put(&day,z2.) || "T"
   || put(&hour,z2.) || ":" || put(&minute,z2.);
```





```sas
else if (&hour ne .) then
    dtcdate = put(&year,Z4.) || "-" || put(&month,Z2.) || "-" || put(&day,Z2.) || "T" || put(&hour,Z2.) || ":";
else if (&day ne .) then
    dtcdate = put(&year,Z4.) || "-" || put(&month,Z2.) || "-" || put(&day,Z2.);
else if (&month ne .) then
    dtcdate = put(&year,Z4.) || "-" || put(&month,Z2.);
else if (&year ne .) then
    dtcdate = "";
* remove duplicate blanks and replace space with a dash;
%let dtcdate = translate(trim(compbl(&dtcdate)),"-"," ");
&dtcdate
```

此 SAS 宏针对 EX 域的示例调用可能如下所示：

```sas
data ex;
%make_dtc_date(dtcdate=exstdtc, year=startyy,
month=startmm, day=startdd)
%make_dtc_date(dtcdate=exendtc, year=endyy,
month=endmm, day=enddd,
hour=enddh, minute=endmi, second=endss)
run;
```

对 %make_dtc_date 的该宏调用将在生成的 EX 数据集中创建变量 EXSTDTC（格式为 YYYY-MM-DD）和 EXENDTC（格式为 YYYY-MM-DDTHH:MM:SS）。

### 创建 SDTM 研究日变量

在整个 SDTM 中，您会发现需要创建“研究日”或 SDTM --DY 变量。由于此操作的机制在各处均相同，该任务非常适合使用标准化的 SAS 宏代码。以下是为您创建 SDTM --DY 变量的 SAS 宏程序。

```sas
* make_sdm_dy.sas is a SAS macro that takes two SDTM --DTC dates ---;
* and calculates a SDTM study day (--DY) variable. It must be used;
* in a dataset that has both the RFSTDTC and DATE variables;
* specified in the macro parameters below.
* MACRO PARAMETERS;
* refdate = --DTC baseline date to calculate the --DY from.
* This should be DM.RFSTDTC for SDTM --DY variables.
* date = --DTC date to calculate the --DY to. The variable
* associated with the --DY variable.
*---------------------------------------------------------------*;
%macro make_sdtm_dy(refdate=RFSTDTC,date=);
if length(&date) >= 10 and length(&refdate) >= 10 then
do;
if input(substr(&date,1,10),yymmdd10.) >= input(substr(&refdate,1,10),yymmdd10.) then
   &date..DY = input(substr(&date,1,10),yymmdd10.) - input(substr(&refdate,1,10),yymmdd10.) + 1;
else
   &date..DY = input(substr(&date,1,10),yymmdd10.) - input(substr(&refdate,1,10),yymmdd10.);
end;
%mend make_sdtm_dy;
```

此 SAS 宏针对 LB 域的示例调用可能如下所示：

```sas
data lb;
merge lb(in=inlb) target.dm(keep=usubjid rfstdtc);
by usubjid;
if inlb;
run;
%make_sdtm_dy(date=lbdtc)
```

对 %make_sdtm_dy 的该宏调用将在生成的 LB 数据集中创建变量 LBDY。

### 对最终 SDTM 域数据集进行排序

在 define.xml 文件的目录部分中有一个字段，用于定义域的排序方式。以下 SAS 宏获取该排序顺序的元数据，并创建名为 **SORTSTRING 的全局 SAS 宏变量，其中 ** 是感兴趣的域。以下是该 SAS 宏程序及其工作原理的详细信息。

```sas
*-------------------------------------------------------------*;
* make_sort_order.sas creates a global macro variable called **;
* **SORTSTRING where ** is the name of the dataset that contains
* the metadata specified sort order for a given dataset.
*
* metadatafile = the Excel file containing the TOC_METADATA
* dataset = the dataset or domain name
*-------------------------------------------------------------*;
%macro make_sort_order(metadatafile,dataset=);

proc import ①
 datafile="&metadatafile"
 out=temp
 dbms=excelcs
 replace;
sheet="TOC_METADATA";
run;

* create **SORTSTRING macro variable; ②
* global dataset.SORTSTRING;
data _null_;
 set temp;
 where name = "&dataset";
 call symputx("&dataset" || "SORTSTRING", translate(domainkeys," ","."));
run;

%mend make_sort_order;
```

执行 %make_sort_order 宏后，将创建 **SORTSTRING 全局宏变量。

- 1. 此处使用的 Excel 元数据文件是前一章中描述的目录元数据文件。
- 2. **SORTSTRING 变量在此步骤中创建，在创建实际域时用于最终数据集排序。

### 构建 SDTM 数据集

在您手头有元数据存储和 SAS 宏库后，可以在 Base SAS 中构建 SDTM 域。在本节中，我们将探讨创建六种不同类型的 SDTM 数据。首先，我们创建特殊用途 DM 域，因为后续域中创建研究日（--DY）变量需要它。然后，我们创建补充限定符、发现、事件和干预，最后是一些试验设计模型数据集。

### 构建特殊用途 DM 和 SUPPPDM 域

以下 SAS 代码从附录 A“源数据程序”中找到的源临床试验数据构建 DM 和 SUPPPDM 数据集。DM 和 SUPPPDM 代表 SDTM 中的人口学域。以下程序假设源数据集位于 libref source 下，且永久 SAS 格式位于 libref library 下。

```sas
*---------------------------------------------------------------*;
* DM.sas creates the SDTM DM and SUPPPDM datasets and saves them *
* as permanent SAS datasets to the target libref.                *
*---------------------------------------------------------------*;

**** CREATE EMPTY DM DATASET CALLED EMPTY_DM; ①
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=DM)
**** GET FIRST AND LAST DOSE DATE FOR RFSTDTC AND REFENDTC; ②
proc sort
   data=source.dosing(keep=subject startdt enddt)
   out=dosing;
   by subject startdt;
run;

**** FIRSTDOSE=FIRST DOSING AND LASTDOSE=LAST DOSING;
data dosing;
   set dosing;
   by subject;
   retain firstdose lastdose;
   if first.subject then
      do;
         firstdose = .;
         lastdose = .;
      end;
   firstdose = min(firstdose,startdt,enddt);
   lastdose = max(lastdose,startdt,enddt);
   if last.subject;
run;

**** GET DEMOGRAPHICS DATA;
proc sort
   data=source.demographic
   out=demographic;
   by subject;
run;

**** MERGE DEMOGRAPHICS AND FIRST DOSE DATE;
data demog_dose;
   merge demographic
         dosing;
   by subject;
run;

**** DERIVE THE MAJORITY OF SDTM DM VARIABLES; ③
options missing = ' ';
data EMPTY_DM;
   set demog_dose(rename=(race=_race));
   studyid = 'XYZ123';
   domain = 'DM';
   subjid = left(uniqid);
   subjid = put(subjid,3.);
   rfstdtc = put(firstdose,yymmdd10.);
   rfendtc = put(lastdose,yymmdd10.);
   rfpendtc = put(dob,yymmdd10.) || "00";
   brthdtc = put(dob,yymmdd10.);
   age = floor((intck('month',dob,firstdose) -
   (day(firstdose) < day(dob))) / 12);
   if age ne . then
   ageu = 'YEARS';
   sex = put(gender,sex_demographic_gender.);
   race = put(race,race_demographic_race.);
   armcd = put(trt,armcd_demographic_trt.);
   arm = put(trt,arm_demographic_trt.);
   country = "USA";
run;

**** DEFINE SUPPPDM FOR OTHER RACE PAGE 59 IG;
**** CREATE EMPTY SUPPPDM DATASET CALLED EMPTY_DM;
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=SUPPPDM)

data suppdm;
set EMPTY.SUPPPDM;
keep dm;
**** KEEP SUPPPDMKEEPSTRING;
**** OUTPUT OTHER RACE AS A SUPPPDM VALUE;
if orace ne '' then
do;
rdomain = 'DM';
qnam = 'RACEOTH';
qlabel = 'Race, Other';
qval = left(orace);
orig = 'CRF';
output;
end;
**** OUTPUT RANDOMIZATION DATE AS SUPPPDM VALUE;
if oranddt ne . then
do;
rdomain = 'DM';
qnam = 'RANDDTC';
qlabel = 'Randomization Date';
qval = left(put(randdt,yymmdd10.));
orig = 'CRF';
output;
end;
run;

**** SORT DM ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx,dataset=DM)

proc sort
data=dm(keep = &DMKEEPSTRING)
out=target.dm;
by &DMSORTSTRING;
run;

**** SORT SUPPDM ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx,dataset=SUPPPDM)

proc sort
data=suppdm;
out=target.suppdm;
by &SUPPPDMSORTSTRING;
run;
```

运行 DM.sas 程序后，DM 和 SUPPPDM SDTM 域数据集将保存到目标 libref。

- 此程序的第一步基于域元数据电子表格创建名为 EMPTY_DM 的空 SDTM DM 数据集。
- 此处将 SDTM DM 变量 RFSTDTC 和 RFENDTC 分别定义为研究用药给药的第一天和最后一天。请记住，此处基于给药日期定义的 RFSTDTC 和 RFENDTC 只是一种实现方式。有关如何定义 RFSTDTC 和 RFENDTC 的更多详细信息，请参阅“SDTM 实施指南”。
- 此处将带有定义变量属性的空数据集 EMPTY_DM 设置为源数据，并定义了大部分 SDTM DM 变量。请注意 SET 语句中的 RENAME 子句，当源变量与目标变量同名但变量属性冲突时，该子句是必需的。还请注意，EMPTY_DM 设置在第一位，以便无论 demog_dose 的内容如何，DATA 步骤中都能保留变量属性。
- 在这些示例中，您会发现源数据集中有一个名为 UNIQUEID 的源变量，旨在在研究内及跨研究中唯一标识患者。在大多数临床数据库中，真正唯一的患者标识符 UNIQUEID 不存在，在实践中，许多提交的试验中 USUBJID 被设置为等于 SUBJID。
- 对于 SEX、RACE、ARM 和 ARMCD 变量，相关格式已在前一节的 make_codelist_formats.sas 程序中创建。
- 再次调用 %make_empty_dataset 宏。这次它定义了 SUPPPDM 数据集的数据集结构。
- 由 %make_empty_dataset 创建的 SUPPPDMKEEPSTRING 宏变量仅列出我们希望包含在 SUPPPDM 中的 SDTM 变量。
- 此处在 SUPPPDM 中创建的补充限定符用于其他种族和随机化日期。这段代码创建这些限定符记录。但是，您通常会遇到需要显式定义 IDVAR 和 IDVARVAL 的情况。在此示例中，它们默认为空。IDVAR 定义 SDTM 父域变量。IDVARVAL 定义该变量的值，可用于将这些补充限定符变量重新连接或合并到父域上。




域。通常，IDVAR=--SEQ 且 IDVARVAL 是序列号，因为 --SEQ 倾向于是你在 SDTM 中可以拥有的最精确的标识符，因为它标识单条记录。你应将 IDVAR 定义为你能定义的最高级别标识符，以便明确与父域的限定关系。

- 此时，在程序中，我们调用 %make_sort_order 宏两次，以定义 DMSORTSTRING 和 SUPP DMSORTSTRING 宏变量。然后我们使用它们来排序并保存最终的 DM 和 SUPP DM 域数据集。

### 构建 LB 发现域

以下 SAS 代码从“附录 A - 源数据程序”中找到的源临床试验数据构建 LB 实验室数据数据集。以下程序假设源数据集可以在 libref source 下找到，且永久 SAS 格式可以在 libref library 下找到。

```sas
*-----------------------------------------------------------------------------*;
* LB.sas creates the SDTM LB dataset and saves it
* as a permanent SAS datasets to the target libref.
*-----------------------------------------------------------------------------*;

**** CREATE EMPTY LB DATASET CALLED EMPTY_LB;
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=LB) [1]

**** DERIVE THE MAJORITY OF SDTM LB VARIABLES;
options missing = ' ';
data lb;
set empty_lb;
set source.labs;

studyid = 'XYZ123';
domain = 'LB';
usubjid = left(uniqueid);
lbcat = put(lbcat,$lbcat_labs_lbcat.); [2]
lbstest = put(labtest,$lbtest_labs_labtest.);
lbtestcd = put(labtest,$lbtestcd_labs_labtest.);
lborres = left(put(nresult,best.));
lborresu = left(units);
lbnrlo = left(put(lownorm,best.));
lbnrhi = left(put(highnorm,best.));

**** create standardized results; [3]
lbstresc = lborres;
lbstresn = nresult;
lbstresu = lborresu;
lbstnrlo = lownorm;
lbstnrhi = highnorm;

if lbstnrlo ne . and lbstresn ne . and
round(lbstresn, .0000001) < round(lbstnrlo, .0000001) then
lbnrind = 'LOW';
else if lbstnrhi ne . and lbstresn ne . and
round(lbstresn, .0000001) > round(lbstnrhi, .0000001) then
lbnrind = 'HIGH';
else if lbstnrhi ne . and lbstresn ne . then
lbnrind = 'NORMAL';

visitnum = month;
visit = put(month,visit_labs.month.);
if visit = 'Baseline' then [4]
lbblfl = 'Y';
else
lbblfl = ' ';

lbdtc = put(labdate,yymmdd10.);
run;

proc sort
data=lb;
by usubjid;
run;

**** CREATE SDTM STUDYDAY VARIABLES; [5]
data lb;
merge lb(in=inlb) target.dm(keep=usubjid rfstdtc);
by usubjid;
if inlb;
%make_sdtm_dy(date=lbdtc)
run;

**** CREATE SEQ VARIABLE;
proc sort
data=lb;
by studyid usubjid lbcat lbtestcd visitnum;
run;

data lb;
retain $LBKEEPSTRING; [6]
set lb(drop=lbseq);
by studyid usubjid lbcat lbtestcd visitnum;
if not (first.visitnum and last.visitnum) then
put "WARN" "ING:key variables do not define unique record. "
usubjid=;
retain lbseq;
if first.usubjid then
lbseq = 1;
else
   lbseq = lbseq + 1;
label lbseq = "Sequence Number";
run;

**** SORT LB ACCORDING TO METADATA AND SAVE PERMANENT DATASET; [7]
%make_sort_order(metadatafile=TOC_METADATA.xlsx, dataset=LB)

proc sort
   data=lb(keep = &LBKEEPSTRING)
   out=target_lb;
   by &LBSORTSTRING;
run;
```

当 LB.sas 程序运行后，LB SDTM 域数据集将保存到目标 libref。

- 1. 该程序的第一步基于域元数据电子表格创建名为 EMPTY_LB 的空 SDTM LB 数据集。然后将其与源 labs 数据集设置，并开始变量填充。

- 2. 请注意，这些是由 make_codelist.formats.sas 程序创建的字符 SAS 格式，用于存储 LBCAT、LBTEST 和 LBTESTCD 的受控术语。

- 3. 这是一个非常简单的示例，其中收集的结果直接映射到标准化结果。这种情况不太可能。希望你至少能获得源数据，也许是 CDISC LAB 格式，其中已经为你提供了标准化和收集的结果。如果没有，将实验室数据从收集数据映射到标准化结果可能是一项劳动密集型任务。

- 4. LB.BLFL 是你的基线实验室标志。再次说明，这里采用的方法相当简单，即将 VISIT='Baseline' 的记录标记为基线记录。在实际中，情况可能并非如此。例如，对于某个患者，可能没有 VISIT='Baseline' 记录，你需要去他们的筛查访视中提取适当的基线记录进行标记。出于这样的原因，行业内有些人会认为基线记录的标记是一项最好留给 ADaM 分析数据集的任务。

- 5. 此时，LB 文件大部分已构建，现在我们想要创建 LBDY 变量。要创建 LBDY，我们必须比较变量 RFSTDTC 和 LBDTC 中存储的日期。DM 和草稿 LB 数据集被合并，并调用 %make_sdm_dy 宏来定义 LBDY。

- 6. 此 DATA 步骤旨在创建 LBSEQ。此步骤中有一些有趣的特性。首先，由于 SAS DATA 步骤固有的数据保留特性，我们需要删除旧的 LBSEQ 变量并重新创建它。因为我们需要删除并重新创建 LBSEQ 变量，所以需要 RETAIN 语句以确保变量在 LB 中按预期顺序从左到右出现。我们还需要 LABEL 语句来重新定义 LBSEQ 的标签。该 DATA 步骤中的警告消息旨在确保 SDTM 记录的唯一性。请记住，尽管 ~SEQ 和 DOMAINKEYS（在目录元数据文件中找到）对于任何域可能都是类似的，但它们不必相同。DOMAINKEYS 变量列表可能不够细致或不够具体来定义 ~SEQ，这是非常可能的。因为 ~SEQ 的每个值都必须标识唯一记录，因此可能需要比 DOMAINKEYS 中找到的更全面的变量列表。

- 7. LB 程序以从 %make_sort_order 宏获取规定的排序顺序并保存最终 LB 数据集结束。最终数据集已排序，并且仅包含我们想要的 SDTM 变量。

### 构建自定义 XP 发现域

以下 SAS 代码从“附录 A - 源数据程序”中找到的源临床试验数据构建 XP 数据集。由于 SDTM 中没有已定义的“头痛疼痛”域，XP 是一个用户生成的域，旨在捕获本研究的疼痛疗效测量值。有关如何构建自定义用户编写域的更多信息，请参阅“CDISC SDTM 实施指南”第 2.6 节。以下程序假设源数据集可以在 libref source 下找到，且永久 SAS 格式可以在 libref library 下找到。

```sas
*---------------------------------------------------------------*;
* XP.sas creates the SDTM XP dataset and saves it               *;
* as a permanent SAS datasets to the target libref.             *;
*---------------------------------------------------------------*;

**** CREATE EMPTY XP DATASET CALLED EMPTY_XP;
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx, dataset=XP) [1]

proc format;
value pain
0='None'
1='Mild'
2='Moderate'
3='Severe';
run;

**** DERIVE THE MAJORITY OF SDTM XP VARIABLES;
options missing = ' ';
data xp;
set EMPTY_XP;
set source.pain;

studyid = 'XYZ123';
domain = 'XP';
usubjid = left(uniqueid);
xptest = 'Pain Score';
xptestcd = 'XPAIN';
**** transpose pain data;
array dates (3) randomizedt month3dt month6dt;
array scores (3) painbasep3mo pain6mo;
do i = 1 to 3;
visitnum = i - 1;
visit = put(visitnum,visit_labs.month.);

if scores(i) ne . then
do;
   xporres = left(put(scores(i),pain.));
   xpdtc = put(dates(i),yymmdd10.);
   output;
end;
end;
run;

proc sort
data=xp;
by usubjid;
run;

**** CREATE SDTM STUDYDAY VARIABLES;
data xp;
merge xp(in=inxp) target.dm(keep=usubjid rfstdtc);
by usubjid;

if inxp;

%make_sdtm_dy(date=xpdtc)

run;

**** CREATE SEQ VARIABLE;
proc sort
data=xp;
by studyid usubjid xptestcd visitnum;
run;

data xp;
retain &XPKEEPSTRING;
set xp(drop=xpseq);
by studyid usubjid xptestcd visitnum;

if not (first.visitnum and last.visitnum) then
   put "WARN" "ING: key variables do not define a unique"
      " record. ";
retain xpseq;
if first.usubjid then
   xpseq = 1;
else
   xpseq = xpseq + 1;

label xpseq = "Sequence Number";

run;

**** SORT XP ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx, dataset=XP)
```


```
proc sort
data=xp(keep = &XPKEEPSTRING)
out=target.xp;
by &XPSORTSTRING;
run;
```

当 XP.sas 程序运行后，XP SDTM 领域数据集被保存到目标 libref。

- 1. 该程序的第一步基于领域元数据电子表格创建名为 EMPTY_XP 的空 SDTM XP 数据集。然后将其与源疼痛数据集设置，变量填充开始。
- 2. 由于此数据中只有一个疼痛评分测量，XPTTEST 和 XPTTESTCD 可以在此处使用简单的赋值语句。
- 3. DATA 步的这一部分转置数据，使得每次访问输出一条记录。
- 4. 此时，XP 文件大部分已构建。现在我们想创建 XPDY 变量。要创建 XPDY，必须比较变量 RFSTDTC 和 XPDTC。DM 和草稿 XP 数据集被合并，并调用 %make_sdm_dy 宏来定义 XPDY。
- 5. 此时创建 XPSEQ。
- 6. XP 程序通过从 %make_sort_order 宏获取指定的排序顺序并保存最终 XP 数据集来结束。最终数据集已排序且仅包含我们想要的 SDTM 变量。

### 构建 AE 事件领域

以下 SAS 代码从我们在“附录 A - 源数据程序”中找到的源临床试验数据构建 AE 不良事件领域数据集。以下程序假设源数据集可以在 libref source 下找到，且永久 SAS 格式可以在 libref library 下找到。

```
*---------------------------------------------------------------*;
* AE.sas creates the SDTM AE dataset and saves it               *;
* as permanent SAS datasets to the target libref.               *;
*---------------------------------------------------------------*;

**** CREATE EMPTY DM DATASET CALLED EMPTY_AE;
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=AE)

**** DERIVE THE MAJORITY OF SDTM AE VARIABLES;
options missing = ' ';
data ae;
  set EMPTY_AE;
  source.adverse (rename=(aerel =_aerel aesev =_aesev));

  studyid = 'XYZ123';
  domain = 'AE';
  usubjid = left(uniqueid);
  asetrm = left(asetxt);
  aedcod = left(prefarm);
  aebodsys = left(bodsys);
  aesev = put(aesev,asev_adverse_asev.);
  aeser = put(aescn,aescn_adverse_aeser.);
  aerel = put(aerel,aerel_adverse_aerel.);
  aeser = put(serious,$ny_yesno_serious.);
  aestdtc = put(aestart,yymmdd10.);
  aeendtc = put(aend,yymmdd10.);
run;
```

```
proc sort
data=ae;
by usubjid;
run;
```

```
**** CREATE SDTM STUDYDAY VARIABLES;
data ae;
merge ae (in=inae) target.dm(keep=usubjid rfstdtc)
by usubjid;
if inae;
%make_sdtm_dy(date=aestdtc);
%make_sdtm_dy(date=aeendtc);
run;
```

```
**** CREATE SEQ VARIABLE;
proc sort
data=ae;
by studyid usubjid aedcod aestdtc aeendtc;
run;
```

```
data ae;
retain aseq &keepstring;
set ae(drop=aseq);
by studyid usubjid aedcod aestdtc aeendtc;
if not (first.aedcod and last.aeendtc) then
put "WARN" "ING: key variables do not define a unique"
" record." usubjid=;
retain aseq;
if first.usubjid then
aseq = 1;
else
aseq = aseq + 1;
label aseq = "Sequence Number";
run;
```

```
**** SORT AE ACCORDING TO METADATA AND SAVE PERMANENT DATASET; 
%make_sort_order (metadatafile=TOC_METADATA.xlsx, dataset=AE)
proc sort
   data=ae(keep = &AEKEEPSTRING)
   out=target.ae;
   by &AESORTSTRING;
run;
```

当 AE.sas 程序运行后，AE SDTM 领域数据集被保存到目标 libref。

- 该程序的第一步基于领域元数据电子表格创建名为 EMPTY_AE 的空 SDTM AE 数据集。
- 请注意，这些 SAS 格式由 make_codelist_formats.sas 程序创建，并保存 AESEV、AEACN、AEREL 和 AESER 的受控术语。由于 AESEV 和 AEREL 是源不良事件数据集中已存在的变量，因此必须在 SET 语句中重命名。
- 此处调用 %make_sdtm_dy 宏两次以创建 AESTDY 和 AEENDY。
- 序列变量 AAESEQ 的创建方式与之前领域的做法类似。
- 程序在此处调用 %make_sort_order 并像之前一样保存永久领域数据集。

### 构建 EX 暴露干预领域

以下 SAS 代码从我们在“附录 A – 源数据程序”中找到的源临床试验数据构建 EX 暴露领域数据集。以下程序假设源数据集可以在 libref source 下找到，且永久 SAS 格式可以在 libref library 下找到。

```
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *;
* EX.sas creates the SDTM EX dataset and saves it
* as a permanent SAS datasets to the target libref.
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *;

**** CREATE EMPTY EX DATASET CALLED EMPTY_EX;
%make_empty_dataset (metadatafile=VARIABLE_METADATA.xlsx, dataset=EX)

**** DERIVE THE MAJORITY OF SDTM EX VARIABLES;
options missing = ' ';
data ex;
   set EMPTY_EX
       source.dosing;
   studyid = 'XYZ123';
   domain = 'EX';
   usubjid = left(uniqueid);
   exdose = dailydose;
   exstdos = dailydose;
   exdosu = "mg";
   exdosef = "TABLET, COATED";
   *make_dtc_date(date=exstdtc, year=startyy, month=startmm,
   day=startdd)
   *make_dtc_date(date=exendtc, year=endyy, month=endmm,
   day=enddd)
run;
```

```
proc sort
data=ex;
by usubjid;
run;
```

```
**** CREATE SDTM STUDYDAY VARIABLES AND INSERT EXTRT;
data ex;
merge ex(in=inex) target.dm(keep=usubjid rfstdtc arm);
by usubjid;
if inex;
*make_sdtm_dy(date=exstdtc);
*make_sdtm_dy(date=exendtc);
**** in this simplistic case all subjects received the
**** treatment they were randomized to;
extrt = arm;
run;
```

```
**** CREATE SEQ VARIABLE;
proc sort
data=ex;
by studyid usubjid extrt exstdtc;
run;
data ex;
retain exseq &EXKEEPSTRING;
set ex(drop=exseq);
by studyid usubjid extrt exstdtc;
if not (first.exstdtc and last.exstdtc) then
put "WARN" "ING: key variables do not define an unique"
" record. " usubjid=;
retain exseq;
if first.usubjid then
exseq = 1;
else
exseq = exseq + 1;
label exseq = "Sequence Number";
run;
```

```
**** SORT EX ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx,dataset=EX)
proc sort
data=ex(keep = &EXKEEPSTRING)
out=target.ex;
by &EXSORTSTRING;
run;
```

当 EX.sas 程序运行后，EX SDTM 领域数据集被保存到目标 libref。此处使用了类似于之前领域中看到的方法来创建 EX 领域。

- 1. 为了保持简单整洁，迄今为止我们的数据源都是完整日期。此时，我们使用 %make_dtc_date SAS 宏从部分日期创建 EXSTDTC 和 EXENDTC。如果查看 USUBJID="UNI712" 患者的第一条记录，该患者只有开始年份，因此 EXSTDTC="2010" 且 EXSTDY 缺失。对于他们的第二条记录，患者剂量停止日期同时包含年份和月份，因此 EXENDTC="2010-12" 且 EXENDY 缺失。
- 2. 此处 EXTRT 的推导方式可能过于简单化。EXTRT 应包含受试者实际接受的治疗名称。此处假设受试者接受了其随机分配的治疗，该信息存在于 DM ARM 变量中。

### 构建试验设计模型（TDM）领域

以下 SAS 代码构建 TA、TE、TI、TS 和 TV 数据集。这些 TDM 领域完全由试验元数据组成，不包含任何实际患者数据。因此，您通常不会在底层临床数据管理系统中找到这些数据。在本章中，这些元数据被手动输入到名为 trialdesign.xlsx 的 Excel 文件中。在临床试验数据系统显著成熟之前，您可能发现也必须手动创建此研究元数据。有关相关方案表示模型的讨论，请参见第 12 章。还有两个基于受试者临床数据的 TDM 数据集，称为 SE 和 SV，但此处未介绍。

> * TDM.sas 创建 SDTM TA、TE、TI、TS 和 TV 数据集，并
> * 将它们保存为永久 SAS 数据集到目标 libref...

```
**** CREATE EMPTY TA DATASET CALLED EMPTY_TA;
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=TA)
```





```
proc import
datafile="trialdesign.xlsx"
out=ta
dbms=excelcs
replace;
sheet="TA";
run;

**** SET EMPTY DOMAIN WITH ACTUAL DATA;
data ta;
set EMPTY_TA ta;
run;

**** SORT DOMAIN ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx, dataset=TA);

proc sort
data=ta(keep = &TAKEEPSTRING)
out=target.ta;
by &ATSORTSTRING;
run;

**** CREATE EMPTY TE DATASET CALLED EMPTY_TE;
%make_empty_dataset(metadatafile= VARIABLE_METADATA.xlsx, dataset=TE);

proc import
datafile="trialdesign.xlsx"
out=te
dbms=excelcs
replace;
sheet="TE";
run;

**** SET EMPTY DOMAIN WITH ACTUAL DATA;
data te;
set EMPTY_TE te;
run;

**** SORT DOMAIN ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx, dataset=TE);

proc sort
data=te(keep = &TEKEEPSTRING)
out=target.te;
by &ATSORTSTRING;
run;
```

```
**** CREATE EMPTY TI DATASET CALLED EMPTY_TI;
%make_empty_dataset(metadatafile= VARIABLE_METADATA.xlsx, dataset=TI);
proc import
    datafile="trialdesign.xlsx"
    out=ti
    dbms=excelcs
    replace
    sheet='TI';
run;

**** SET EMPTY DOMAIN WITH ACTUAL DATA;
data ti;
    set EMPTY_TI ti;
run;

**** SORT DOMAIN ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx,dataset=TI);
proc sort
    data=ti(keep = &TIKEEPSTRING)
    out=target.ti
    by &TISORTSTRING;
run;

**** CREATE EMPTY TS DATASET CALLED EMPTY_TS;
%make_empty_dataset(metadatafile= VARIABLE_METADATA.xlsx, dataset=TS);
proc import
    datafile="trialdesign.xlsx"
    out=ts
    dbms=excelcs
    replace
    sheet='TS';
run;

**** SET EMPTY DOMAIN WITH ACTUAL DATA;
data ts;
    set EMPTY_TS ts;
run;

**** SORT DOMAIN ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx,dataset=TS);
```

```
**** CREATE EMPTY TV DATASET CALLED EMPTY_TV;
%make_empty_dataset(metadatafile= VARIABLE_METADATA.xlsx, dataset=TV);

proc import
datafile="trialdesign.xlsx"
out=tv
dbms=excelcs
replace;
sheet="TV";
run;

**** SET EMPTY DOMAIN WITH ACTUAL DATA;
data tv;
set EMPTY_TV tv;
run;

**** SORT DOMAIN ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx, dataset=TV);

proc sort
data=tv(keep = &TVKEEPSTRING)
out=target.tv;
by &TVSORTSTRING;
run;
```

When the TDM.sas program has been run, the TA, TE, TI, TS, and TV SDTM domain datasets are saved to the target libref.

- 1. For each of the TDM domains, the %make_empty_dataset macro is run to create the empty dataset for populating.
- 2. PROC IMPORT is used to import the trial design dataset metadata from Excel.
- 3. The empty domain data structure is set with the actual data here.
- 4. The proper sort order is obtained from the %make_sort_order macro, and then the permanent domain dataset is stored.

### Chapter Summary

The best approach to implementing the SDTM in Base SAS is through the heavy use of metadata and SAS macros for repetitive task automation.

Build a set of SAS macros and programs that handle SDTM domain construction repetitive tasks. Some examples in this chapter include an empty dataset creator, a dataset sorter, a –DTC date creator, a study day calculator, and an automated format library generator. You can add more SAS macro-based tools as you see fit.

Keep in mind that the examples in this chapter were made somewhat simple to keep the size of the book manageable. When converting data to the SDTM, it can get fairly complicated fairly fast, so the examples in this chapter might provide only superficial treatment to some complicated SDTM data conversion issue. This chapter assumes that standardized lab results are the same as original results, that there is one record per nominal visit, that defining baseline flags –BLFL is simple, and generally that the incoming data is somewhat well behaved, which is rarely the case in clinical study data.

## Chapter 4: Implementing CDISC SDTM with the SAS Clinical Standards Toolkit and Base SAS

- SAS Clinical Standards Toolkit Background ....................57
- Clinical Standards Setup for Study XYZ123 ....................58
- Building SDTM Datasets ....................................61
- Base SAS Macros and Tools for SDTM Conversions ............61
- Building the Special-Purpose DM and SUPPPDM Domains .......63
- Building define.xml .......................................66
- Chapter Summary ...........................................71

In Chapter 3, you saw how to create CDISC SDTM data just using Base SAS and metadata stored in Microsoft Excel files. In this chapter, you will explore another approach where you replace Microsoft Excel with the SAS Clinical Standards Toolkit as a metadata repository. You will first migrate the SDTM metadata from Excel into SAS Clinical Standards Toolkit 1.3. The metadata in the SAS Clinical Standards Toolkit and some SAS macros provided as part of that tool will be used to build the SDTM datasets. Finally, the SAS Clinical Standards Toolkit will be used to build define.xml.

- **More Information**
  - Appendix A - Source Data Programs
  - SAS Clinical Standards Toolkit 1.3: User's Guide

### SAS Clinical Standards Toolkit Background

SAS created the SAS Clinical Standards Toolkit in response to the pharmaceutical industry's need for a way to store and leverage clinical study metadata. The SAS Clinical Standards Toolkit is, at its core, a set of SAS datasets representing metadata, some text configuration files, and a set of SAS macros that work with those datasets and configuration files. A very nice plus to the SAS Clinical Standards Toolkit is the price. It is available to those with a Base SAS license (version 9.2 and 9.1.3 via a hot fix) by making a special request of your SAS sales representative. Another nice plus is that if you already understand Base SAS and the SAS macro language, then you have the basic technical understanding for how the SAS Clinical Standards Toolkit works.

The examples in this chapter are built in SAS Clinical Standards Toolkit 1.3. We expect that this toolset will evolve over time and as the CDISC models also evolve. You can find the documentation for the toolkit and for what was done in this chapter in the SAS Clinical Standards Toolkit 1.3: User's Guide. Version 1.4 of the SAS Clinical Standards Toolkit does include support for ADaM, ODM, and CDASH as well as the SDTM, and there are plans to support value-level metadata as well.

### Clinical Standards Setup for Study XYZ123

In this section, you will see how to define the SDTM data for clinical study XYZ123 in the SAS Clinical Standards Toolkit. It is assumed that you have the SAS Clinical Standards Toolkit installed, and that you know where your CST global standards library resides. In this case, the CST global standards library is found at C:\sas\toolkit_global_library, but your installation directory might differ. If you use a different location, you need to replace this specified path with your installation path.

### Copy SDTM 3.1.2 Standard to XYZ123

A common use case for many people is to define an SDTM standard based on the CDISC SDTM. That is what we want to do here, so copy the SDTM 3.1.2 CST-provided metadata over to a new study-specific XYZ123 area. For this example, copy the entire contents of C:\sas\toolkit_global_library\standards\cdisc-sdtm-3.1.2_1.3 over to C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2_1.3.

### Edit XYZ123 Metadata

To customize the SDTM XYZ123 metadata and make it differ from the generic CST-supplied CDISC SDTM 3.1.2 metadata, you need to edit some metadata datasets. For this example, all edits to SAS datasets were done by editing the datasets directly with SAS Enterprise Guide. The first metadata dataset edited is the standards dataset that holds the study-level metadata found at C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2_1.3\control\standards.sas7bdat. The standard, mnemonic, comment, and rootpath variables were edited to look like this:

| # | standard | mnemonic | comment | rootpath |
|---|---|---|---|---|
| 1 | XYZ std CDISC SDTM | XYZ | XYZ program standard based on CDISC SDTM V3.1.2 | &cstGRoot/standards/XYZ_program_cdisc-sdtm-3.1.2_1.3 |

Next, you need to update the domain-level metadata, which can be found in C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2_1.3\metadata\reference_tables.sas7bdat. Because SUPPQUAL and the XYZ123 custom domain called XP are added to the 3.1.2 standard, you have to add two rows to the reference_tables dataset to look like this:

| Table | Label | Table | Label | Class | XMLPath | XMLRef | NoKeys | Structure | Keys | Rows | StandardVersion |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DM | Demographics | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |





所有其他行/域的标准列已更改为 XYZ std CDISC-SDTM，以指向新修订的标准。

在定义研究和域级信息后，您需要编辑域变量级元数据。该数据集位于 C:\sas\toolkit_global_library\standards\XYZ\program_cdisc-sdtm-3.1.2-1.3\metadata\reference_columns.sas7bdat。同样，您需要为新的 XP 和 SUPPPD 域添加数据。order、length、displayformat、xmlcodelist、origin、term 和 algorithm 列已根据需要进行编辑。AE 域已编辑以删除可选的 SDTM 术语。其他域保持不变。studyid、domain 和 usubjid 的长度已更新，以跨域保持一致，尽管此练习中大多数域未被使用。

请注意，编辑 reference_columns 数据集可能非常耗时，因为这是您需要输入大部分标准元数据的步骤。CDISC 未为 SDTM 指定变量的标准长度，因此您需要在此处的 length 变量中付出该努力。需要设置 order，以便变量按正确顺序出现在数据集中。需要设置 codelist 以指向正确的受控术语。Origin 设置为告诉审核人员变量在 CRF 上的位置。algorithm 列定义您的计算方法（如果有）。以下是对 reference_columns 数据集中 DM 行所做编辑的快照：

| # | SASref | 表 | 列 | 标签 | 顺序 | 类型 | 长度 | 显示格式 | XML代码列表 | 源 | 角色 | 术语 | 算法 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 114 | REFDATA | DM | STUDYID | 研究标识符 | 1 | C | 20 | | Text | Derived | Identifier | |
| 115 | REFDATA | DM | DOMAIN | 域缩写 | 2 | C | 2 | | Text | Derived | Identifier | DM |
| 116 | REFDATA | DM | USUBJID | 唯一受试者标识符 | 2 | C | 20 | | Text | Derived | Identifier | |
| 117 | REFDATA | DM | SUBJID | 受试者标识符 | 6 | C | 10 | | Text | Derived | Identifier | |
| 118 | REFDATA | DM | RFSTDTC | 受试者参考开始 | 6 | C | 16 | | ISO8601 | RecordQualifier | ISO8601 |
| 119 | REFDATA | DM | RFENDTC | 受试者参考结束 | 7 | C | 16 | | ISO8601 | RecordQualifier | ISO8601 |
| 120 | REFDATA | DM | SITEID | 研究站点 ID | 8 | C | 10 | | CRF Page | RecordQualifier | |
| 121 | REFDATA | DM | BRTHDTC | 出生日期/时间 | 8 | C | 10 | | ISO8601 | RecordQualifier | ISO8601 |
| 122 | REFDATA | DM | DTHDTC | 死亡日期/时间 | 8 | C | 10 | | ISO8601 | RecordQualifier | ISO8601 | 年龄计算 |
| 123 | REFDATA | DM | AGE | 年龄 | 10 | C | 3 | | AGE | Derived | VariableQualifier | |
| 124 | REFDATA | DM | SEX | 性别 | 11 | C | 1 | | SEX | Derived | VariableQualifier | |
| 125 | REFDATA | DM | RACE | 种族 | 12 | C | 40 | | RACE | Protocol Qualifier | RACE |
| 126 | REFDATA | DM | ETHNIC | 民族 | 13 | C | 40 | | ETHNIC | Protocol Qualifier | ETHNIC |
| 127 | REFDATA | DM | ARM | 计划手臂描述 | 14 | C | 40 | | ARMFA | RecordQualifier | |
| 128 | REFDATA | DM | COUNTRY | 国家 | 15 | C | 7 | | COUNTRY | Derived | RecordQualifier | |

### 编辑 XYZ123 SAS 临床标准工具包控制文件

既然 XYZ123 元数据已在 SAS 临床标准工具包中标准化以满足您的需求，您需要对几个控制文件进行一些编辑，以便将 XYZ123 标准注册到工具包中。首先，您需要从基础 SDTM 标准 C:\sas\toolkit_global_library\standards\cdisc-sdtm-3.1.2-1.3\programs 复制初始化文件 initialize.properties 和 validation.properties 到 XYZ 自定义标准 C:\sas\toolkit_global_library\standards\XYZ\program_cdisc-sdtm-3.1.2-1.3\programs。接下来，您需要编辑 standardsreferences 数据集以便注册程序可以运行。standardsreferences 数据集是一个控制元数据数据集，它告诉 SAS 临床标准工具包可以在哪里找到其执行各种任务所需的对象。

标准 XYZ123 的 standardsreferences 数据集位于 C:\sas\toolkit_global_library\standards\XYZ\program_cdisc-sdtm-3.1.2-1.3\control\standardsreferences.sas7bdat。将 standard 变量更改为 XYZ std CDISC-SDTM 并删除 sasmacro 条目，因为不需要它。所有 sasref 条目均更改为以字母“xyz”开头，因为这些是用于此特定标准注册作业的 SAS 引用。此作业生成的 standardsasreferences 数据集如下：

| # | 库引用 | 标准版本 | 类型 | 子类型 | SASref | 关系类型 | 路径 | 顺序 | 注释 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | XYZ std CDISC SDTM | 3.1.2 | referencecontrol | standard | xyzref | libref | validation/control | | validation_control.sas7bdat |
| 2 | XYZ std CDISC SDTM | 3.1.2 | referencecontrol | validation | xyzcnl | libref | validation/control | | validation_master_set.sas7bdat |
| 3 | XYZ std CDISC SDTM | 3.1.2 | referencemetadata | table | xyzref | libref | metadata | | reference_tables.sas7bdat |
| 4 | XYZ std CDISC SDTM | 3.1.2 | referencemetadata | column | xyzref | libref | metadata | | reference_column.sas7bdat |
| 5 | XYZ std CDISC SDTM | 3.1.2 | referencemetadata | column | xyzref | libref | metadata | | reference_column_sasref.sas7bdat |
| 6 | XYZ std CDISC SDTM | 3.1.2 | classmetadata | table | xyzcls | libref | metadata | | class_tables.sas7bdat |
| 7 | XYZ std CDISC SDTM | 3.1.2 | classmetadata | column | xyzcls | libref | metadata | | class_column.sas7bdat |
| 8 | XYZ std CDISC SDTM | 3.1.2 | propertymetadata | table | xyzprop | libref | metadata | | property_tables.sas7bdat |
| 9 | XYZ std CDISC SDTM | 3.1.2 | properties | enable | xyzprop | libref | programs | 1 | 启用属性 |
| 10 | XYZ std CDISC SDTM | 3.1.2 | properties | validation | xyzprop2 | libref | programs | 1 | 验证属性 |

正确设置此引用数据集对于 SAS 临床标准工具包作业正常运行至关重要。SAS 临床标准工具包用户指南中有关这些数据集内容的更多详细信息，您应参考该指南以获取详尽信息。

### 注册 XYZ123 标准

您现在需要运行一个程序，将 XYZ123 SDTM 标准注册到 SAS 临床标准工具包中。将基础 SDTM 3.1.2 区域 C:\sas\toolkit_global_library\standards\cdisc-sdtm-3.1.2-1.3\programs 中的 registerstand.sas 程序复制到 XYZ123 标准区域 C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\programs。您可以将该程序用作注册程序的基础。在此示例中，最终注册程序 registerstandard.sas 如下：

```
* Register the XYZ program standard to the global library;
* initialize the toolkit framework;  1
%cst_setStandardProperties(
    _cstStandard=CST-FRAMEWORK,
    _cstSubType=initialize);
* define ctsRoot macro variable;  2
%cstutil_setcstgroot;
* Register the XYZ program standard to the global library;  3
%cst_registerStandard(
    _cstRootPath=
    _cstrtr(_cstGroot./standards/XYZ_program_cdisc-sdtm-3.1.2-1.3),
    _cstControlISubPath=control,
    _cstStdDSName=standards,
    _cstStdSASRefsDSName=standardsasreferences);
```

运行 registerstandard.sas 程序后，XYZ123 标准即可供 SAS 临床标准工具包使用。

- 1. 此步骤初始化工具包环境。
- 2. 此步骤设置步骤 3 中使用的 &_cstGroot 宏变量。
- 3. 此步骤调用 %cst_registerStandard 工具包 SAS 宏，将所有 XYZ123 标准元数据放入工具包中。

既然已定义 XYZ123 标准，此自定义 SDTM 标准即可在 Base SAS 中用于将源数据转换为 SDTM 数据集。在第 3 章中，您使用 Excel 存储研究元数据，但在此处您将使用 SAS 临床标准工具包中的元数据。此外，您在此处完成的工作将在第 5 章中得到利用，届时您将使用在 SAS 临床标准工具包中定义的自定义 XYZ123 SDTM 标准在 SAS 临床数据集成中创建 SDTM 域。

### 构建 SDTM 数据集

既然您已将元数据存储在 SAS 临床标准工具包中，您就可以在 Base SAS 中构建 SDTM 域。在本章部分中，我们将探讨如何修改第 3 章中编写的 SDTM 转换程序，以便它们可以利用 SAS 临床标准工具包中的元数据。除少数更改外，Base SAS 编程几乎完全相同，因此我们将仅分析第 3 章中创建 DM/SUPPPDM 域的编程。

### 用于 SDTM 转换的 Base SAS 宏和工具

在第 3 章中，我们介绍了 --DTC SDTM 日期创建宏 %make_dtc_date、--DY SDTM 研究日宏 %make_sdm_dy 以及代码列表格式目录文件。对于 SAS 临床标准工具包实现，您可以按第 3 章中出现的方式使用这些宏和该格式目录。但是，您将使用 SAS 临床标准工具包启用的替换项来替代 %make_empty_dataset 宏和域排序宏 %make_sort_order。

### 通过 SAS 临床标准工具包创建空数据集

SAS 临床标准工具包附带一个用于为您创建空数据集的 SAS 宏。此数据集称为 %cst_createTablesForDataStandard。要创建 XYZ123 标准中定义的 SDTM 数据集的零记录版本，您将运行类似于以下内容的 SAS 代码：

```
* initialize the toolkit framework; ①
%cst_setStandardProperties(
     _cstStandard=CST-FRAMEWORK,
     _cstSubType=initialize);
* define _cstGroot macro variable; ②
%cstutil_setcstgroot;
%cst_createTablesForDataStandard(



_cstStandard=XYZ std CDISC-SDTM,
_cstStandardVersion=3.1.2,
_cstOutputLibrary=work

- 1. 此步骤初始化工具包环境。
- 2. 此步骤设置步骤 3 中使用的 &cstgroot 宏变量。
- 3. 此步骤调用 %cst_createTablesForDataStandard 宏，为 XYZ123 标准中找到的每个领域数据集创建一个空的 SAS 数据集，并将这些数据集存储在 SAS WORK 库中。

### 通过 SAS 临床标准工具包进行领域排序

在第 3 章中，有一个基于 Excel 中元数据对数据进行排序的 SAS 宏。在此，我们修改该宏以基于 SAS 临床标准工具包 XYZ123 元数据对数据进行排序。

```
* make_sort_order.sas creates a global macro variable called *;
* **SORTSTRING where ** is the name of the dataset that contains *;
* the metadata specified sort order for a given dataset. *;
*
* MACRO PARAMETERS:
* dataset = the dataset or domain name
*;
*--------------------------------------------------------------------*;
%macro make_sort_order(dataset=);
** create **SORTSTRING macro variable;
%global &dataset._SORTSTRING;
data null;
set %cst_getToolkitGlobalLibrary()
metadata(reference_tables.sas7bdat);
where upcase(table) = "&dataset";
call symputx(compress("&dataset" || "SORTSTRING"),
left (keys));
run;
%mend make_sort_order;
```

执行 %make_sort_order 宏后，将创建 **SORTSTRING 全局宏变量。

- 1. 此处您使用 reference tables.sas7bdat SAS 临床标准工具包 XYZ123 SDTM 领域元数据数据集作为源元数据，而不是 Excel。
- 2. 此步骤中创建 **SORTSTRING 变量，在创建实际领域时用于最终数据集排序。KEYS 变量来自 reference_tables.sas7bdat 数据集。在此，我们假设您希望最终领域按研究元数据中定义的 KEYS 变量进行排序。

### 构建特殊用途 DM 和 SUPPPDM 领域

以下 SAS 代码从“附录 A - 源数据程序”中找到的源临床试验数据构建 DM 和 SUPPPDM 数据集。以下程序假设源数据集位于 libref source 下，永久 SAS 格式位于 libref library 下。

```
*---------------------------------------------------------------*;
* DM.sas creates the SDTM DM and SUPPPDM datasets and saves them   *;
* as permanent SAS datasets to the target libref.                  *;
*-----------------------------------------------------------------*;
*******************************************************************;
***** CREATE EMPTY DM AND SUPPPDM DATASETS;                      1;
***** initialize the toolkit framework;
%cst_setStandardProperties(
  _cstStandard=CST-FRAMEWORK,
  _cstSubType=initialize);
* define _ctsGroot macro variable;
%cstutil_setctsgroot;
%cst_createTablesForDataStandard(
  _cstStandard=XYZ std CDISC-SDTM,
  _cstStandardVersion=3.1.2,
  _cstOutputLibrary=work
  );
*******************************************************************;
***** GET FIRST AND LAST DOSE DATE FOR RFSTDTC AND RFENDTC;      2;
proc sort
  data=source.dosing(keep=subject startdt enddt)
  out=dosing;
  by subject startdt;
run;
*******************************************************************;
***** FIRSTDOSE=FIRST DOSING AND LASTDOSE=LAST DOSING;
data dosing;
  set dosing;
  by subject;
  retain firstdose lastdose;
  if first.subject then
    do;
      firstdose = .;
      lastdose = .;
    end;
  firstdose = min(firstdose,startdt,enddt);
  lastdose = max(lastdose,startdt,enddt);
  if last.subject;
run;
```

```
**** GET DEMOGRAPHICS DATA;
proc sort
data=source.demographic
out=demographic;
by subject;
run;
```

```
**** MERGE DEMOGRAPHICS AND FIRST DOSE DATE;
data demog_dose;
merge demographic
dosing;
by subject;
run;
```

```
**** DERIVE THE MAJORITY OF SDTM DM VARIABLES;
options missing = ' ';
data dm;
set dm;
demog_dose(rename=(race=_race));
studyid = 'XYZ123';
domain = 'DM';
usubjid = left(uniqueid);
rfsjdtc = put(subject,3.);
rfstdtc = put(firstdose,yymmdd10.);
rfendtc = put(lastdose,yymmdd10.);
siteid = substr(usubjid,1,1) || "000";
brthdtc = put(dob,yymmdd10.);
age = floor((intck('month',dob,firstdose) -
'01dec1959'd) < day(dob)) / 12);
ageu = 'YEARS';
sex = put(gender,sex_demographic_gender.);
race = put(_race,race_demographic_race.);
armcd = put(trt,armcd_demographic_trt.);
arm = put(trt,arm_demographic_trt.);
country = "USA";
run;
```

```
**** DEFINE SUPPDM FOR OTHER RACE page 59 IG;
data suppdm;
set dm;
keep studyid rdomain usubjid idvar idvarval qnam qlabel qval
qorig qeval;
```

```
**** OUTPUT OTHER RACE AS A SUPP DM VALUE;
if race ne ' ' then
do;
rdomain = 'DM';
qnam = 'RACEOTH';
qlabel = 'Race, Other';
qval = left(orace);
qorig = 'CR';
output;
end;

**** OUTPUT RANDOMIZATION DATE AS SUPPPDM VALUE;
if randdt ne . then
do;
rdomain = 'DM';
qnam = 'RANDDTC';
qlabel = 'Randomization Date';
qval = left(put(randdt,yymmdd10.));
qorig = 'CR';
output;
end;
run;
```

```
**** SORT DM ACCORDING TO METADATA AND SAVE PERMANENT DATASET; 7
%make_sort_order(dataset=DM)

proc sort
data=dm(keep = studyid domain usubjid subjid rfstdtc rfendtc
sitedt brthdtc age aeu sex race armcd arm country)
out=target.dm;
by &DM_SORTSTRING;
run;
```

```
**** SORT SUPPPDM ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(dataset=SUPPPDM)

proc sort
data=suppdm;
out=target.suppdm;
by &SUPPPDM_SORTSTRING;
run;
```

运行 DM.sas 程序后，DM 和 SUPPPDM SDTM 领域数据集将保存到目标 libref。

- 1. 该程序的第一步基于 SAS 临床标准工具包元数据创建名为 DM 和 SUPPPDM 的空 SDTM DM 和 SUPPPDM 数据集。
- 2. 此处将 SDTM DM 变量 RFSTDTC 和 RFENDTC 分别定义为研究用药首次给药日和最后给药日。
- 3. 此处为带有定义变量属性的空数据集 DM 设置源数据语句，并定义了大部分 SDTM DM 变量。请注意 SET 语句中的 RENAME 子句，当源变量与目标变量同名但变量属性冲突时，该子句是必需的。
- 4. 在这些示例中，您会看到源数据集中有一个名为 UNIQUEID 的源变量，它应该在研究内及跨研究中唯一标识患者。在大多数临床数据库中，真正唯一的患者标识符 UNIQUEID 不存在，实际中许多提交的试验中 USUBJID 被设置为等于 SUBJID。
- 5. 对于 SEX、RACE、ARM 和 ARMCD 变量，关联格式是在前一部分的 make_codelist_formats.sas 程序中创建的。
- 6. 此处在 SUPPPDM 中创建的补充限定符用于其他种族和随机化日期。这段代码创建这些限定符记录。但是，您通常会遇到必须定义 IDVAR 和 IDVARVAL 的情况。IDVAR 定义 SDTM 领域变量。IDVARVAL 定义该变量的值，可用于将这些补充限定符变量重新连接或合并回父领域。通常，IDVAR=--SEQ 且 IDVARVAL 是序列号，因为 --SEQ 倾向于您在 SDTM 中可以拥有的最精确的标识符，因为它标识单个记录。您应将 IDVAR 定义为您能定义的最高级别标识符，以便清楚地说明与父领域的限定关系。
- 7. 此时，我们在程序中两次调用 %make_sort_order 宏以定义 DMSORTSTRING 和 SUPPPDM_SORTSTRING 宏变量。然后使用该变量对最终 DM 和 SUPPPDM 领域数据集进行排序并保存。

第 3 章中使用 Base SAS 创建的其余领域可以像这样进行修改，以使用 SAS 临床标准工具包元数据而不是 Microsoft Excel。关键更改涉及空数据集创建和最终排序顺序定义，使其基于 SAS 临床标准工具包而不是 Excel。但是，第 3 章中的其余代码在第 4 章中基本保持不变。

### 构建 define.xml

既然您已在 SAS 临床标准工具包中基于 XYZ123 自定义 SDTM 标准构建了 SDTM 数据集，现在可以使用 SAS 临床标准工具包构建 define.xml 文件。

### 创建定义文件元数据

首先要做的是创建一个区域来存储元数据，以便构建定义文件。在此示例中，创建了 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define 文件夹。然后我们需要创建参考元数据数据集，以便将我们创建的 SDTM 文件与之比较。将 c:\sas\toolkit\global_library\standards\XYZ\program\cdisc-sdtm-3.1.2-1.3\metadata reference_columns 和 reference_tables SAS 数据集针对 XYZ123 标准复制到 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\source_metadata source_columns.sas7bdat 和 source_tables.sas7bdat。仅对 XYZ123 SDTM 数据集中存在的领域和变量对这些数据集进行子集化。下一步是手动创建 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\source_metadata source_study.sas7bdat 数据集。这是最终出现在定义文件头中的研究级元数据。在此示例中，该数据集如下所示：



| define:documentname | :define | :studyname | :protocolname | :studydescription |
|---|---|---|---|---|
| define | REFDATA | XYZ123 | Protocol\XYZ123 | IIIb期、双盲、多中心、安慰剂对照、平行组试验，用于Anagela HCL治疗慢性疼痛。 |

下一步是创建一个SAS格式目录，用于存放定义SDTM数据集受控术语所用的所有自定义SAS格式。在 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define\data\source_metadata\formats.sas7bcat 创建一个自定义格式目录。该格式目录的控制数据集如下：

| # | fname | start | end | label | type |
|---|---|---|---|---|---|
| 1 | ARM | Anageia HCL 30 | Anageia HCL 30 | Anageia HCL 30 | C |
| 2 | ARM | Placebo | Placebo | Placebo | C |
| 3 | ARMCD | ALG123 | ALG123 | ALG123 | C |
| 4 | ARMCD | PLACEBO | PLACEBO | PLACEBO | C |
| 5 | LBCAT | CHEMISTRY | CHEMISTRY | CHEMISTRY | C |
| 6 | LBCAT | HEMATOLOGY | HEMATOLOGY | HEMATOLOGY | C |
| 7 | LBNRIND | LOW | LOW | LOW | C |
| 8 | LBNRIND | NORMAL | NORMAL | NORMAL | C |
| 9 | LBNRIND | HIGH | HIGH | HIGH | C |
| 10 | LBNRIND | ND | ND | ND | C |
| 11 | NY | YES | YES | YES | C |
| 12 | VISIT | Baseline | Baseline | Baseline | C |
| 13 | VISIT | 3 Months | 3 Months | 3 Months | C |
| 14 | VISIT | 6 Months | 6 Months | 6 Months | C |
| 15 | XPTEST | Pain Score | Pain Score | Pain Score | C |
| 16 | XPTESTCD | Pain Score | Pain Score | XPPAIN | C |

### 创建定义文件生成程序

既然SAS临床标准工具包定义文件元数据已创建，您可以创建定义文件生成程序。生成定义文件有两个步骤。首先，必须运行一个创建馈送定义文件的源数据集的程序。然后，必须运行一个使用这些数据集来创建define.xml文件本身的程序。

要创建用于写入定义文件的数据集的程序，请将 create_crtdds10_from_sdm311.sas 从 C:\Program Files\SAS\SASClinicalStandardsToolkit\CRTDDDS101.3\sample\cdisc-crtdds-1.0\programs 复制到 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define。

对 create_crtdds10_from_sdm311.sas 程序的主要编辑是对 work.sasreferences 中 sourcedata 和 sourcemetadata 条目的编辑。已移除 sourcerootpath 和 studyoutputpath 宏。要插入自定义受控术语代码列表SAS格式目录，请通过 work.sasreferences 中使用数据 formats.sas7bdat 的 XYZ123F 条目，为研究受控术语添加自定义引用。最后，在开头添加对 %cstutil_setcstgroot 的调用以初始化 &cstgroot 宏变量。最终的 create_crtdds10_from_sdm311.sas 程序如下：

```
* define_cstgroot macro variable;
%cstutil_setcstgroot;
%let workPath=%sysfunc(pathname(work));

%let _cstSetupSrc=SASREFERENCES;
%let _cstStandard=CDISC-CRTDDS;
%let _cstStandardVersion=1.0.0;

%cstSetStandardProperties(_cstStandard=CST-FRAMEWORK,_
cstSubType=initialize);
%cst_createds(_cstStandard=CST-FRAMEWORK,
_cstControl=control,_cstSubType=reference,_cstOutputDS=work.sasreferences);
proc sql;
   insert into work.sasreferences
   values ("CST-FRAMEWORK"    "1.2"    "messages"    ""
   "messages"    "libref"    ""    "1"    ""    "")
   values ("CDISC-CRTDDS"    "1.0"    "messages"    ""
   "messages"    "libref"    ""    "2"    ""    "")
   values ("CDISC-CRTDDS"    "1.0"    "autocall"    ""
   "autocall"    "fileref"    ""    "1"    ""    "")
   values ("CDISC-CRTDDS"    "1.0"    "properties"    ""
   "inpro"    "fileref"    ""    "initialize"    ""
   "initialize_properties"    "")
   values ("CDISC-CRTDDS"    "1.0"    "sourcedata"    ""
   "srcdata"    "libref"    ""
   "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\target_metadata"
   values ("CDISC-SDTM"    "3.1.2"    "sourcemetadata"    "table"
   "sampdata"    "libref"    ""
   "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\source_metadata"
   .    "source_tables"    "")
   values ("CDISC-SDTM"    "3.1.2"    "sourcemetadata"    "column"
   "sampdata"    "libref"    ""
   "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\source_metadata"
   .    "source_columns"    "")
   values ("CDISC-TERMINOLOGY"    "201003"    "fmtsearch"    ""
   "ctfmt"    "libref"    ""    "1"    ""    "")
   values ("CUSTOM"    "XYZ123FMT"    "fmtsearch"    ""
   "ctfmt"    "libref"    ""
   "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\source_metadata"
   2    "formats.sas7bcat"    "");
quit;

%cstutil_processsetup();
%crtdds_sdtm311todefine10(
_cstOutlib=srctdata,
_cstSourceFiles=sampdata.source_tables,
_cstSourceColumns=sampdata.source_columns,
_cstSourceStudy=sampdata.source_study);
```

运行该程序后，它会创建SAS临床标准工具包用于创建define.xml文件所需的源数据集。这些数据集存储在 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\target_metadata。数据集如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_89_0.png)

现在，您需要运行获取这些SAS数据集并写入实际定义文件的SAS程序。将 create_crtdds_define.sas 从 C:\Program Files\SAS\SASClinicalStandardsToolkit\CRTDDDS\1.3\sample\crtdds_crtdds-1.0\programs 复制到 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define。您需要对 work.sasreferences 中的 sourcedata、results 和 external.xml 条目进行主要编辑。另外，移除 sourcerootpath 和 studyoutputpath 宏条目。最后，在开头添加对 %cstutil_setcstgroot 的调用。写入定义文件的最终程序如下：

```
* define_cstgroot macro variable;
%cstutil_setcstgroot;
%let workPath=%sysfunc(pathname(work));
%let _cstSetupSrc=SASREFERENCES;
%let _cstStandard=CDISC-CRTDDS;
%let _cstStandardVersion=1.0;
%cstSetStandardProperties(cstStandard=CST-FRAMEWORK,_
cstSubType=Initialize);
%cst_createds(_cstStandard=CST-FRAMEWORK,
    _cstControl=control,_cstSubType=reference,_cstOutputDS=work.sasreferences);
proc sql;
    insert into work.sasreferences
    values ("CST-FRAMEWORK","1.2","messages"      ""
    values ("messages"      "libref"      ""
    values ("CDISC-CRTDDS"  "1.0" "messages"      ""      "crtmsg"
    values ("libref"        ""
    values ("CDISC-CRTDDS"  "1.0" "autocall"      ""      "autocall"
    values ("fileref"      ""
    values ("CDISC-CRTDDS"  "1.0" "control"       "reference"   "control"
    values ("libref"        "workpath"    ""        ".sasreferences"   ""
    values ("CDISC-CRTDDS"  "1.0" "results"       "results"   "results"
    "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define"
    .    "write_results.sas7bdat"   "")
    values ("CDISC-CRTDDS"  "1.0" "sourcedata"    ""
    "srcdata"   "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\target_metadata"
    values ("CDISC-CRTDDS"  "1.0" "externalxml"   "xml"     "extxml"
    "fileref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define"
    .    "define.xml"   "")
    values ("CDISC-CRTDDS"  "1.0" "referencexml"  "stylesheet"   "xsl01"
    "fileref"      ""
    values ("CDISC-CRTDDS"  "1.0" "properties"    "Initialize"   "inprop"
    "fileref"      ""     1 "initialize.properties"   "");
quit;
%cstutil_processsetup();
%crtdds_write(_cstCreateDisplayStyleSheet=1);
%crtdds_xmlvalidate();
```

%crtdds_write 宏实际写入 define.xml 文件，其中 cstCreateDisplayStyleSheet=1 选项创建默认的CDISC提供样式表。%crtdds_xmlvalidate 宏确保 define.xml 文件是有效的XML文件。该验证的任何发现都将写入 write_results.sas7bdat SAS数据集。此定义文件生成的目录页如下：



| Dataset | Description | Structure | Purpose | Keys | Location |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AE | Adverse Events | Events - One record per adverse event per subject | Tabulation | STUDYID USUBJID AERBOD AESBDTC | Adverse Events SAS transport file |
| DM | Demographics | Special Purpose Domain - One record per subject | Tabulation | STUDYID USUBJID | Demographics SAS transport file |
| EX | Exposure | Interventions - One record per constant dosing interval per subject | Tabulation | STUDYID USUBJID EXTRT EXSTDTC | Exposure SAS transport file |
| LB | Laboratory Test Results | Findings - One record per analysis per planned time point per visit per subject per point difference per visit per subject | Tabulation | STUDYID USUBJID LBTESTCD LBSEQ LBENDTC | Laboratory Test Results SAS transport file |
| SUPPPDM | DM - Supplemental Qualifiers | Special Purpose Datasets - One record per EVVAR, DVALVAR, and QNAM value per subject | Tabulation | STUDYID RDOMAIN USUBJID IDVAR IDVARVAL QNAM | DM - Supplemental Qualifiers SAS transport file |
| TA | Trial Arms | Trial Design - One record per planned element per arm | Tabulation | STUDYID ARMCD TAETORD | Trial Arms SAS transport file |
| TE | Trial Elements | Trial Design - One record per planned element | Tabulation | STUDYID ETCD | Trial Elements SAS transport file |
| TI | Trial Inclusion/Exclusion Criteria | Trial Design - One record per IE exclusion | Tabulation | STUDYID IETESTCD | Trial Inclusion/Exclusion Criteria SAS transport file |
| TS | Trial Summary | Trial Design - One record per trial summary parameter value | Tabulation | STUDYID TSARMCD TSSSEQ | Trial Summary SAS transport file |
| TV | Trial Visits | Trial Design - One record per planned visit per arm | Tabulation | STUDYID VISITNUM ARMCD | Trial Visits SAS transport file |
| XP | Pain Scores | Findings - One record per subject per visit | Tabulation | STUDYID USUBJID XPTESTCD VISITNUM | Pain Scores SAS transport file |

### Chapter Summary

在本章中，你使用SAS临床标准工具包定义并注册了一个新的XYZ123化合物自定义SDTM标准。随后，你使用该XYZ123标准在Base SAS代码中构建SDTM域。本章展示了如何使用SAS临床标准工具包来存放你的CDISC SDTM元数据，而非使用Microsoft Excel（如第2章所示）。第3章中的Base SAS SDTM转换代码随后已更新，以使用SAS临床标准工具包元数据进行转换。最后，我们使用SAS临床标准工具包创建了define.xml文件。

## Chapter 5: Implementing the CDISC SDTM with SAS Clinical Data Integration

- SAS Clinical Data Integration Introduction ....................................................74
- SAS Clinical Data Integration Metadata ........................................................74
  - Classifications of SAS Clinical Data Integration Metadata ............................74
  - Setup of SAS Clinical Data Integration Metadata ........................................75
- SAS Clinical Data Integration Study Setup ....................................................78
  - Define the Clinical Study and Subfolders ......................................................79
  - Register Source Datasets and Define Target SDTM Datasets ........................82
  - Setting SAS Clinical Data Integration Defaults ............................................87
- Creating SDTM Domains ............................................................................89
  - Creating the Special-Purpose DM and SUPPPDM Domain ..............................89
  - Creating the AE (Adverse Events) Events Domain ........................................97
  - Creating the XP Pain Scale Customized Findings Domain ............................99
  - Creating the EX Exposure Interventions Domain ........................................100
  - Creating the LB Laboratory Findings Domain .............................................100
  - Creating the Trial Design Model Domains ..................................................101
  - Using Customized Code in SDTM Production ..............................................101
  - Templating Your SDTM Conversion Jobs for Reuse ......................................102
- Using SAS Clinical Data Integration to Create define.xml ............................103
- Chapter Summary ....................................................................................106

本章提供了一个图示示例，说明如何使用SAS临床数据整合2.1实现CDISC SDTM。本章以第4章中所述已定义并加载到SAS临床标准工具包中的元数据为先决条件。首先，你将看到如何将该研究元数据加载到SAS临床数据整合中。然后，你将看到如何基于这些标准设置你特定的SDTM转换研究以及如何实现SDTM转换。最后，将向你展示如何使用SAS临床数据整合创建define.xml。

### SAS Clinical Data Integration Introduction

对于临床试验行业而言，SAS临床数据整合的开发是一个正确方向上的重大进步。与在Base SAS中手动编写代码的传统技术不同，SAS临床数据整合提供了一个图形界面，帮助你基于CDISC数据标准实现标准转换。图形界面减少了手动生成代码的负担。SAS临床数据整合由CDISC数据标准驱动这一事实，有助于确保最终产品符合数据标准。

本书中的示例使用SAS临床数据整合2.1，该版本基于SAS数据整合工作室4.21构建。SAS数据整合工作室是一种基于图形界面的ETL（提取、转换、加载）工具，与其他ETL工具类似。SAS临床数据整合软件本质上是SAS数据整合工作室的附加产品，旨在支持从事临床试验研究的人员，尤其是那些希望使用CDISC模型的人员。SAS通过开发SAS临床数据整合以及第4章所示的互补SAS临床标准工具包软件，为临床试验研究行业提供了支持。

SAS临床数据整合本身的使用内容足以单独成书并开设课程，因此本书无法涵盖其使用的方方面面。我们会在此尽可能展示更多细节，但为了保持本书的适当篇幅，省略了一些信息。某些设置主题已被省略，包括但不限于用户管理和权限设置，这些设置在SAS管理控制台中定义。

### SAS Clinical Data Integration Metadata

本节展示了如何在SAS临床数据整合中定义CDISC SDTM元数据。在第4章中，我们了解了如何将SAS临床标准工具包作为独立产品使用。然而，SAS临床数据整合应用程序的设计旨在与SAS临床标准工具包紧密协作。因此，我们将把第4章中的元数据定义用于此处第5章，以向SAS临床数据整合工具提供数据。

#### Classifications of SAS Clinical Data Integration Metadata

#### CDISC-Published Metadata

SAS临床数据整合预加载了安装软件时存在的已发布CDISC标准。这些标准包括已发布CDISC SDTM的当前标准域、CDISC受控术语，以及CDISC ADaM和CDISC SEND的标准数据结构。存在大量元数据属性，例如CDISC SDTM中的变量长度，这些属性未由CDISC定义。因此，SAS会对你可能希望的这些属性做出最佳推测。如果你可以按照SAS定义的方式使用这些数据标准，那么你就已准备就绪，可以非常快速地开始使用SAS临床数据整合。





### 公司特定元数据

您很可能拥有基于通用CDISC元数据的公司特定元数据，需要在将数据转换为SDTM时使用。您可能有针对SDTM实施的公司全局标准。您还可能拥有想要使用的公司特定、受控术语。您可能有想要使用的药物化合物标准甚至研究特定标准。如果您为合同研究组织工作，您很可能拥有大量SDTM数据标准，以匹配每个赞助组织的要求。好消息是，SAS Clinical Data Integration使您能够拥有多个数据标准，并在需要的地方使用它们。在本书中，我们将第4章中定义的XYZ std CDISC-SDTM标准用作我们的药物化合物特定SDTM标准，并与SAS Clinical Data Integration中加载的默认受控术语包一起使用。您可以手动将研究元数据输入SAS Clinical Data Integration，但通过SAS Clinical Standards Toolkit将元数据加载到该工具中更为容易。

### SAS Clinical Data Integration元数据设置

首先，您需要导入第4章中定义的XYZ std CDISC-SDTM标准，作为我们的药物化合物特定SDTM标准。为此，请转到临床数据管理选项卡，右键单击数据标准文件夹以导入新标准。

![](img/0b98b043edf642004ee0a0c6df35e2b6_95_0.png)

在弹出的导入向导中，选择临床数据标准工具包作为元数据源。下一步是选择在SAS Clinical Standards Toolkit中注册的XYZ std CDISC-SDTM标准。在此处，您还会看到CDISC-TERMINOLOGY标准以及随SAS Clinical Data Integration提供的CDISC-SDTM标准。

![](img/0b98b043edf642004ee0a0c6df35e2b6_96_0.png)

在下一屏幕中，您定义新SDTM标准的常规属性。大部分内容已使用SAS Clinical Standards Toolkit数据中的数据填充。少数字段已修改，结果如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_96_1.png)

接下来的验证域属性、验证域列属性、验证库、验证列组、验证域元数据和验证列元数据屏幕均保留默认值，因为它们由第4章中XYZ std CDISC-SDTM标准的SAS Clinical Standards Toolkit元数据填充。如果未像第4章中那样完成该工作，则SAS Clinical Data Integration将使您能够在这些屏幕上定义该元数据。但是，我们建议您提前在SAS Clinical Standards Toolkit中定义标准，因为需要编辑的元数据很多，在这些少数屏幕上即时编辑这些数据可能会很具挑战性。一旦所有元数据均获批准使用，请像这样将XYZ std CDISC-SDTM标准注册到SAS Clinical Data Integration中：

![](img/0b98b043edf642004ee0a0c6df35e2b6_97_0.png)

单击完成后，XYZ std CDISC-SDTM标准已注册到SAS Clinical Data Integration中，并可用于SDTM数据转换。请注意，在上述屏幕截图中，自定义的XP和SUPPPD域也已加载。

要使用此标准，您必须将其激活。转到临床数据管理选项卡，右键单击XYZ程序SDTM药物程序特定标准，然后选择属性。在属性选项卡下，将活动状态设置为true，如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_98_0.png)

### SAS Clinical Data Integration研究设置

在开始使用SAS Clinical Data Integration进行SDTM域创建之前，需要执行一些研究特定的设置步骤。这些是您在开始将数据转换为SDTM之前想要执行的项目：

- 1. 设置带有标准子文件夹的临床研究对象以安排您的工作。
- 2. 定义SAS librefs以指向您的源数据集和目标数据集。
- 3. 在SAS Clinical Data Integration中注册您的源数据集。
- 4. 在SAS Clinical Data Integration中定义您的目标数据集。
- 5. 设置常规SAS Clinical Data Integration选项。

### 定义临床研究和子文件夹

要定义名为协议XYZ123的新研究，请在文件夹选项卡下的研究文件夹上右键单击，选择新建，然后选择临床组件，如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_99_0.png)

下一屏幕是常规信息屏幕，您可以在其中为研究输入短名称和长名称。该屏幕之后是临床组件类型屏幕，您可以在其中为单个研究选择研究，或为整个提交（即一组研究）选择提交。因为此处只有一个研究，所以我们选择研究。下一屏幕是数据标准选择屏幕，它使您能够选择要使用的、已在SAS Clinical Data Integration中注册的标准。选择XYZ标准，如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_100_0.png)

以下屏幕使您能够在临床组件属性中输入协议信息，在库选择中分配任何SAS librefs，并在受控术语屏幕中分配一组受控术语。对于此研究，只需选择由CDISC定义的默认SAS Clinical Data Integration Studio SDTM受控术语包，然后单击完成。

现在，我们的新研究XYZ123已设置完成，外观如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_100_1.png)

下一步是在研究XYZ123中定义一些对象。我们想要为SDTM转换定义一个名为**作业**的文件夹，为源数据定义一个名为**源数据**的文件夹，为目标数据定义一个名为**SDTM**的文件夹，以及两个指向这些数据位置的SAS librefs。完成后，

![](img/0b98b043edf642004ee0a0c6df35e2b6_101_0.png)

您通过右键单击带有烧瓶图标的研究**XYZ123**研究文件夹，选择**新建**，然后选择**文件夹**来创建研究子文件夹。SAS librefs通过右键单击**XYZ123**研究文件夹并选择**新建**和**库**来定义，然后按照提示输入SAS libref名称和物理位置。**XYZ123 SDTM** libref指向**SDTM**文件夹，**XYZ123 源数据** libref指向**源数据**文件夹。带有聚光灯图标的**XYZ123**表示存储在研究创建过程中创建的研究文件夹中的元数据。您不会直接使用此对象。

请注意，您可以在**临床数据管理**选项卡中定义定义新研究的标准设置。在**临床组件**选项卡下，您可以定义一种模板，用于创建研究或提交模板结构，以便从中复制并创建新研究或提交。对于本书，我们只是定义了一个研究对象。但是，您可以创建其他对象模板，例如用于疗效、安全性综合摘要或NDA对象的模板。这样，您可以在SAS Clinical Data Integration中为处理这些其他活动制定一致的定义。

在研究XYZ123的临床研究设置中，您需要做的最后一件事是将SDTM元数据标准与此研究关联。为此，请转到临床数据管理选项卡，向下钻取到您的研究（位于临床组件下，然后是研究，然后是XYZ123。右键单击XYZ123，然后选择属性。在标准选项卡下，选择XYZ std CDISC-SDTM标准，如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_102_0.png)

### 注册源数据集和定义目标SDTM数据集

下一步是在SAS Clinical Data Integration中定义您的源数据和目标数据。

### 注册源数据集

当您右键单击**源数据**文件夹并选择**注册数据**时，将注册源数据。将弹出一个注册表窗口，您可以在其中选择数据源，如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_103_0.png)

然后选择关联的SAS库：

![](img/0b98b043edf642004ee0a0c6df35e2b6_103_1.png)





然后，你选择将用于创建SDTM领域的源数据集。请注意，我们还选择了一个名为FORMATDATA的数据集。该数据集是第2章中CODELISTS.xls文件的SAS数据集副本。我们将在本章后面的查找转换中使用该代码列表数据。

![](img/0b98b043edf642004ee0a0c6df35e2b6_104_0.png)

单击“Finish”注册这些数据集。现在，你应该在研究的“Source Data”文件夹下看到这些内容：

![](img/0b98b043edf642004ee0a0c6df35e2b6_104_1.png)

### 定义目标SDTM数据集

现在你已在SAS Clinical Data Integration中查看源数据，需要定义目标SDTM数据集。右键单击SDTM文件夹，选择“新建”，然后选择“标准领域”，如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_105_0.png)

在下一屏幕中，系统会要求你选择领域位置，默认为所选文件夹。然后，你需要为领域分配数据标准，如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_105_1.png)

然后，你选择要定义的SDTM领域。由于XYZ std CDISC-SDTM标准包含的领域多于本示例所需，因此会像下面这样单独选择示例领域：

![](img/0b98b043edf642004ee0a0c6df35e2b6_106_0.png)

然后，在“库选择”屏幕上像下面这样分配目标libref：

![](img/0b98b043edf642004ee0a0c6df35e2b6_106_1.png)

最后，目标SDTM数据集由元数据定义，并在SAS Clinical Data Integration中显示如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_107_0.png)

### 设置SAS Clinical Data Integration默认值

SAS Clinical Data Integration有一些可指定的默认操作行为。其中大部分行为都可以根据用户偏好进行自定义，包括屏幕上内容的显示方式和工具的默认行为。但是，有一个默认设置你绝对应该更改。转到工具栏，选择“工具”，然后选择“选项”。你应该会看到类似下面的屏幕：

![](img/0b98b043edf642004ee0a0c6df35e2b6_108_0.png)

如果你在上述屏幕中单击“作业编辑器”选项卡，请务必在“自动设置”下关闭“自动传播列”。自动传播会指示SAS Clinical Data Integration自动包含你正在处理的步骤上游或下游的变量。这可能会对你的SDTM转换工作中的数据转换产生非常不利的、非预期和意外的后果。请务必关闭自动传播。

### 创建SDTM领域

至此，你已完成SAS Clinical Data Integration的设置任务。你已设置默认选项、创建研究并关联标准、注册源数据，并定义了目标SDTM领域数据表。现在是时候将数据填充到这些SDTM数据表中了。本节将向你展示如何构建CDISC SDTM领域DM、SUPPDM、AE、EX、XB、LB以及一些试验设计数据集。在这些转换过程中，将探讨使用最多的SAS Clinical Data Integration转换。最常用的转换包括Extract、Table Loader、Transpose、SQL Join、Lookup和Subject Sequence Generator。在本节末尾，我们将重点介绍使用自定义SAS代码，并讨论对作业进行模板化的概念。

### 创建特殊用途的DM和SUPPDM领域

构建DM和SUPPDM SDTM数据集的第一步是创建一个SAS Clinical Data Integration作业。右键单击“作业”文件夹，然后选择“新建” > “作业”。将出现一个空白作业图。作业图是一个图形用户界面，你可以在其中拖放源数据表和目标数据表，以及SAS称为转换的操作任务。下面是我们将要拆解的名为“Make DM”的已完成作业：

![](img/0b98b043edf642004ee0a0c6df35e2b6_109_0.png)

![](img/0b98b043edf642004ee0a0c6df35e2b6_109_1.png)

你可以从左上角到右下角跟踪作业流程。在步骤1中，使用Extract转换获取原始给药数据集，并查找DM中RFSTDTC变量的首次给药日期。步骤2将该数据与源人口学数据集连接。步骤3至5使用Lookup转换定义SEX、RACE、ARM和ARMCID。步骤6至8使用Sort、Transpose和Extract转换，为SUPPDM用途格式化“其他种族”和“随机化日期”数据。步骤9和10使用Table Loader转换，将数据内容分别放入目标SUPPDM和DM领域表中。我们现在将更深入地查看其中一些转换。

### Extract转换

Extract转换是一种常用转换，可用于对记录进行子集化，并在数据表中保留、删除和定义新列。任何转换都可以从SAS Clinical Data Integration的“转换”选项卡拖放到作业图窗格中。如果你拖放一个转换并右键单击它以选择属性，则“映射”选项卡是你完成大部分数据映射工作的地方。对于上述作业中的步骤1，该“映射”选项卡如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_110_0.png)

你会发现，我们保留SUBJECT和UNIQUEID变量不变，但请查看目标表中FIRSTDOSE和LASTDOSE的“表达式”列。这些变量分别定义为给药开始日期（FIRSTDOSE）的最小值和给药结束日期（LASTDOSE）的最大值，分别对应STARTDT和ENDDT。“表达式”文本允许任何有效的SAS SQL表达式。你需要精通SQL才能有效地使用“表达式”定义。例如，对于决策规则编程，你不会使用DATA步IF-THEN-ELSE语句，而是会在“表达式”文本中使用SQL的CASE语句。在上述示例中，表达式推导很简单。如果你需要复杂的推导，可以单击“表达式”单元格并展开“高级”定义，这会提供更大的空间来输入SQL表达式，或者SAS会通过SQL函数选择列表为你提供帮助。下面是步骤3中的Extract转换，其“表达式”字段中包含更多映射和定义：

![](img/0b98b043edf642004ee0a0c6df35e2b6_111_0.png)

请注意，此Extract步骤3的输出数据集是一个名为W61DZ20K的SAS工作数据集。SAS Clinical Data Integration有一个数据集命名机制，生成的数据集名称不太容易记住。幸运的是，由于你在这里不是手动编写SAS代码，因此通常不需要知道SAS工作数据集的名称。你可以使用鼠标拖放数据并建立连接。

### SQL Join转换

SQL Join转换用于在SAS Clinical Data Integration中连接或合并数据集。你在上面的作业图步骤2中看到了此转换的使用。将SQL Join转换拖放到作业图上后，你需要连接要合并在一起的数据集（在此例中，为DEMOGRAPHIC数据集和步骤1中的名为W61DYHEJ的SAS工作数据集）。然后，即可定义SQL连接。如果你双击SQL Join转换，将看到类似下面的窗口：

![](img/0b98b043edf642004ee0a0c6df35e2b6_111_1.png)

“连接”框允许你定义连接类型（内连接、外连接、左连接、右连接等）以及连接变量。如果你双击“选择”框，基本上会得到与Extract转换中的“映射”窗口相同的窗口，你可以在其中选择哪些列最终出现在输出数据集中。最后，你可以使用“Where”框进行WHERE子句子集化定义。由于SQL Join转换是在SAS Clinical Data Integration中将数据集合并在一起的主要方式，你需要确保精通SAS SQL，以便充分发挥此转换的优势。





### 查找转换

SAS 临床数据集成中的查找转换使您能够基于源变量创建一个变量，然后将其与代码列表表进行比较和映射。您几乎可以将其视为将 SAS 格式应用于源变量以创建新变量的等效操作。我们将在此处探讨作业图的这部分：

![](img/0b98b043edf642004ee0a0c6df35e2b6_112_0.png)

FORMATDATA 数据集是第 3 章中 CODELISTS.xls 的 SAS 数据集等效项，因为我们使用相同的查找数据。步骤 4 中的提取步骤是创建数值代码值以与步骤 3 中的数值源数据进行比较所必需的。作为回顾，以下是该数据集在步骤 4 结束时的样子：

| # | 字段名 | 起始 | 结束 | 标签 | 类型 | 数值代码 |
|---|---|---|---|---|---|---|
| 1 | ACN_adverse_aeaction ... | 3 | 3 | 剂量增加 ... | N | 3 |
| 2 | ACN_adverse_aeaction ... | 4 | 4 | 剂量未更改 ... | N | 4 |
| 3 | ACN_adverse_aeaction ... | 2 | 2 | 剂量减少 ... | N | 2 |
| 4 | ACN_adverse_aeaction ... | 1 | 1 | 药物中断 ... | N | 1 |
| 5 | ACN_adverse_aeaction ... | 5 | 5 | 未知 ... | N | 5 |
| 6 | AEREL_adverse_aearel ... | 1 | 1 | 无关 ... | N | 1 |
| 7 | AEREL_adverse_aearel ... | 2 | 2 | 可能相关 ... | N | 2 |
| 8 | AEREL_adverse_aearel ... | 3 | 3 | 很可能相关 ... | N | 3 |
| 9 | AESEV_adverse_aeasev ... | 1 | 1 | 轻度 ... | N | 1 |
| 10 | AESEV_adverse_aeasev ... | 2 | 2 | 中度 ... | N | 2 |
| 11 | AESEV_adverse_aeasev ... | 3 | 3 | 重度 ... | N | 3 |
| 12 | ARM_demographic_bt ... | 1 | 1 | Andegapida HCL 30 mg ... | N | 1 |
| 13 | ARM_demographic_bt ... | 0 | 0 | 安慰剂 ... | N | 0 |
| 14 | ARMCD_demographic_bt ... | 1 | 1 | ALG123 ... | N | 1 |
| 15 | ARMCD_demographic_bt ... | 0 | 0 | 安慰剂 ... | N | 0 |

查找转换的设计目的是让您能够在单个转换中执行多个代码列表查找。在上面的步骤 5 中，您可以右键单击查找转换以添加新的输入端口。此处已为三个额外查找执行此操作。我们将现在探讨 DM 域 RACE 推导，这涉及将数值 _RACE 源变量与 FORMATDATA 数据集进行映射。此处您需要定义三个项目：WHERE 子句、要查找的源，以及查找到目标映射。如果我们右键单击查找转换并选择属性，则会有一个查找选项卡，其中定义了查找映射。如果我们为 RACE 选择第一个查找，可以单击查找属性和 Where 选项卡，我们将看到此内容：

![](img/0b98b043edf642004ee0a0c6df35e2b6_113_0.png)

这将对 SAS 格式名称为 RACE_demographic_race 的表查找进行子集化，这是用于 DM RACE 变量映射的选择。然后，如果您单击源到查找映射，您将看到：

![](img/0b98b043edf642004ee0a0c6df35e2b6_113_1.png)

在查找表中，_RACE 映射到 NUMERIC_CODE。最后，如果您单击查找到目标映射，您将看到：

![](img/0b98b043edf642004ee0a0c6df35e2b6_114_0.png)

在此处，您可以看到存储解码 RACE 值的 LABEL 变量已映射到 DM 域中的最终 RACE 变量。此查找过程也重复用于 SEX、ARM 和 ARMCD，以及查找转换中的步骤 5。

### 转置转换

由于 SDTM 包含通常由名称/值对组成的数据集，您将花费大量时间来翻转或转置数据结构。在 SAS 临床数据集成中，用于翻转数据的工具是转置转换。我们将在此处查看在创建其他种族和随机化日期的 SUPPPDM 限定符过程中的该转换。在我们的源数据集中，这些数据是列，但在 SUPPPDM 中它们作为行存在。如果您在作业图的步骤 7 中右键单击转置转换，然后选择选项选项卡，您将看到类似这样的屏幕：

![](img/0b98b043edf642004ee0a0c6df35e2b6_115_0.png)

您在此处看到的是编写 PROC TRANSPOSE 编程代码时的典型选项。此处是一个简单案例，因此 ORACE 和 RANDDT 被选为要转置的列，STUDYID 和 USUBJID 被选为要按其转置的变量。然后，如果您单击映射选项卡，您将看到此内容：

![](img/0b98b043edf642004ee0a0c6df35e2b6_115_1.png)

您可以看到 STUDYID 和 USUBJID 直接映射到目标表。但是，请注意新的 COL1 和 _NAME_ 变量。如果您熟悉 PROC TRANSPOSE，可能会将这些识别为 TRANSPOSE 过程的常见输出变量。不幸的是，这些变量不会由此转换自动生成。您需要告诉 SAS 这些变量是什么，并且有两种方法可以做到这一点。一种选择是插入用户编写代码转换，并在生成的 W61158TW 数据集上执行 PROC CONTENTS 以查看 PROC TRANSPOSE 生成的内容。然后，您返回并使用 COL1 和 _NAME_ 的相应元数据更新目标映射。另一种选择是让转置转换自动为您更新输出数据集元数据。您可以在转置转换的选项选项卡上，通过选择 **其他选项** 并将以下屏幕中显示的 **否** 值更改为 是 来执行此操作：

![](img/0b98b043edf642004ee0a0c6df35e2b6_116_0.png)

希望，未来的转置转换迭代会使这项任务稍微容易一些，因为数据转置在 SDTM 数据创建中很常见。现在 ORACE 和 RANDDT 已经从列转置为行值，剩下的唯一任务是将这些值映射到 SUPP.DM 中的相应列。步骤 9 中找到的该提取转换如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_116_1.png)

请注意，变量 COL1 和 _NAME_ 如何用于在 **表达式** 字段中使用更复杂的 CASE 语句来填充 QNAM、QLABEL 和 QVAL。以下是 QVAL 定义的高级表达式窗口的样子：

![](img/0b98b043edf642004ee0a0c6df35e2b6_116_2.png)

此时，只需将表加载器转换拖放到作业图中，并分别将步骤 9 和 10 的数据加载到目标 SUPP.DM 和 DM 数据集中即可。

### 创建 AE（不良事件）事件域

接下来要探索的 SDTM 域是不良事件（AE）事件模型域。大多数基于事件的数据的好消息是，一般来说，它们在源数据中可能已经按每条记录一个事件的数据结构组织，这与 SDTM 事件结构所需的结构类似。SAS 临床数据集成中研究 XYZ123 的 AE 作业图如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_117_0.png)

在图示的步骤 1 中，源数据集 ADVERSE 在提取转换中定义了若干关键 SDTM AE 变量。查找转换在步骤 3 中使用方式与 DM 作业类似，以便基于查找表创建 AE SDTM 变量 AESEV、AEREL 和 AEACN。步骤 4 将不良事件数据与 DM 域连接以获取 RFSTDTC 变量，该变量在步骤 5 中定义 SDTM 研究日变量 AESTDY 和 AEENDY 所需。步骤 5 中 AESTDY 的高级表达式如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_117_1.png)

AEENDY 的定义方式相同，只是将 AESTDTC 替换为 AEENDTC。请记住，此表达式仅适用于日期。如果您有时间组件，则还需要将它们添加到表达式中。

### 主题序列生成器转换

SAS 通过 SAS 临床数据集成为您提供一些 SDTM 友好的自定义转换。主题序列生成器转换是 SAS 提供的一种现成转换，可为您定义 SDTM -SEQ 变量。您可以从转换选项卡下的此位置拖放此转换：



![](img/0b98b043edf642004ee0a0c6df35e2b6_118_0.png)

将该转换放入 AE 作业中作为步骤 6。如果双击该转换并选择“选项”选项卡，您将看到：

![](img/0b98b043edf642004ee0a0c6df35e2b6_118_1.png)

您需要选择要定义的 –SEQ 变量，该变量应作为传入数据集中的空白变量存在。在本示例中，该变量为 AESEQ。然后，需要定义业务键，即用于定义 AESEQ 的排序序列。最后，需要识别唯一定义受试者的变量；在此示例中，该变量为 USUBJID。主题序列生成器转换将在生成的数据集中填充 AESEQ。

该作业以步骤 7 结束，该步骤使用表加载器转换将工作数据集推送到最终的 SDTM AE 数据集。

### 创建 XP 疼痛量表自定义发现域

研究 XYZ123 的自定义 XP 疼痛量表数据发现域可能是本研究中最长的作业。此域将向我们介绍一个将要探讨的新数据转换问题。XP 域是在 SAS 临床标准工具包中定义并引入 SAS 临床数据集成以供研究 XYZ123 填充的自定义发现域。该作业图如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_119_0.png)

![](img/0b98b043edf642004ee0a0c6df35e2b6_119_1.png)

PAIN 数据集的问题在于其性质相对平面，即三个疼痛测量值和日期均位于同一行中。PAIN 源数据如下：

| # | 受试者 | 随机化日期 | 第 3 个月 | 第 6 个月 | 第 9 个月 | 基线疼痛 | 3 个月疼痛 | 6 个月疼痛 | 唯一 ID |
|---|---------|------------|---------|---------|---------|----------|---------|---------|----------|
| 1 | 101 | 04/02/2010 | 07/03/2010 | 10/10/2010 | 3 | 2 | 1 | UNE101 |
| 2 | 102 | 02/13/2010 | 05/10/2010 | 08/11/2010 | 3 | 3 | 1 | UNE102 |
| 3 | 103 | 08/15/2010 | 08/15/2010 | 11/15/2010 | 3 | 3 | 0 | UNE103 |
| 4 | 104 | 01/02/2010 | 04/03/2010 | 07/04/2010 | 2 | 0 | 0 | UNE104 |
| 5 | 105 | 04/20/2010 | 07/02/2010 | 10/19/2010 | 3 | 3 | 1 | UNE105 |
| 6 | 106 | 04/01/2010 | 07/05/2010 | 10/10/2010 | 3 | 0 | 0 | UNE106 |

为了将数据结构化以满足 XP 域的要求，我们需要拆分数据、对其转置，然后在另一侧将其重新连接。作业图中的步骤 2 到步骤 7 处理此数据。步骤 2 创建一个工作数据集，用于保存疼痛测量日期变量 RANDOMIZED、MONTH3DT 和 MONTH6DT，以及另一个包含疼痛测量变量 PAINBASE、PAIN3MO、PAIN6MO 的工作数据集。步骤 3 和步骤 5 翻转或转置该数据，使这些列变为行。步骤 4 和步骤 6 创建一个从 1 到 3 的 INDEX 变量，该变量基于 PROC TRANSPOSE 变量 _NAME_，以便步骤 7 可以将数据重新连接。

此作业的其余部分与我们在之前的作业中看到的类似。步骤 8 是一个简单的提取转换，用于将 INDEX 映射到 VISITNUM 并创建 XPSEQ、XPTSTDTC、XPTTEST、VISIT 和 XPDY 列（这些列将在下游定义）。步骤 10 用于通过查找转换创建 VISIT。步骤 11 和步骤 12 用于将疼痛数据与 SDTM DM 文件连接，以便创建研究日 XPDY。步骤 13 使用主题序列生成器转换创建 EXSEQ，步骤 14 将疼痛数据加载到 XP 自定义域中。

### 创建 EX 暴露干预域

接下来要探索的 SDTM 域是 EX 暴露模型域。该作业图如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_120_0.png)

在 SAS 临床数据集成中生成此域相当简单。步骤 1 派生 USUBJID、EXDOSE、EXDOSTTC、EXSTDTC 和 EXENDTC。在步骤 2 中，步骤 1 的临时数据集与 DM 域连接以获取 RFSTDTC，从而可以在步骤 3 中派生 EXSTDY 和 EXENDY。步骤 4 是主题序列生成器转换调用，用于创建 EXSEQ。最后，数据集在步骤 5 中加载到 EX 目标数据集。

### 创建 LB 实验室发现域

最后一个需要进行实际数据操作的 SDTM 域是 LB 域。在这里，您将看到类似于之前见过的转换。SAS 临床数据集成中的 LB 作业图如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_120_1.png)

如前所述，步骤 1 中包含 USUBJID 目标变量和其他 LB 目标变量。步骤 2 和步骤 3 使用查找转换根据我们的受控术语定义 VISIT、LBCAT、LBTEST 和 LBTESTCD。步骤 4 通过相当简单的 CASE 语句在 LBBLFL 中定义基线实验室数据，在 LBNRIND 中定义参考范围标志。步骤 5 和步骤 6 引入 DM RFSTDTC 变量，以便可以创建 LBDY。最后，LBSEQ 在步骤 7 中创建，步骤 8 将数据集加载到 LB 域。

### 创建试验设计模型域

SDTM 中的大多数试验设计模型域均为纯研究元数据，不包含任何实际患者数据。在本书中，我们未派生基于受试者数据的受试者要素 (SE) 和受试者访视 (SV) 域。在本书中，我们生成了试验臂 (TA)、试验要素 (TE)、试验纳入 (TI)、试验摘要 (TS) 和试验访视 (TV)，这些均为试验元数据域。在第 3 章中，我们将该信息输入 Microsoft Excel 电子表格，并使用 PROC IMPORT 将其导入 SAS。对于 SAS 临床数据集成，我们也可以执行相同操作，前提是安装了 SAS 临床数据集成的机器上已安装 SAS/ACCESS Interface to PC Files。在本书中，我们只需将这些电子表格转换为名为 **\*\* FROM\EXCEL** 的 SAS 数据集，然后将这些数据集注册为源数据。创建 TA、TE、TI、TS 和 TV 的作业图如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_121_0.png)

此作业只需将五个源数据集加载到五个目标 SDTM 域中。

### 在 SDTM 生产中使用自定义代码

SAS 临床数据集成具有用户编写代码转换，可在必要时允许您创建自己的手写代码。建议尽量少用（或不使用）此转换，因为在其中执行的操作通常不在其余 SAS 临床数据集成作业的元数据控制范围内。例如，如果您编写自定义 DATA 步骤代码并在其中定义变量的长度和属性，则 SAS 临床数据集成将不知晓这些硬编码的元数据元素。我们建议将用户编写代码转换用于数据和作业检查及监控代码，但除此之外，应继续使用提供的元数据控制转换。

SAS 临床数据集成中有一种用户编写代码，您应充分利用。SAS 临床数据集成使您能够编写自己的用户编写转换。这些转换可以编写为元数据驱动和参数驱动，就像其他 SAS 临床数据集成转换一样。用户编写转换的一个示例是由 SAS 提供的主题序列生成器转换。您可以探索这些转换的创建方式。如果我们在临床转换下钻下并检查该转换的属性和源代码，您将看到：

![](img/0b98b043edf642004ee0a0c6df35e2b6_122_0.png)

您可以看到定义 &sequencevar 宏变量中 **\*SEQ SDTM 变量的 DATA 步骤。SAS 临床数据集成生成的大部分代码是基于 SQL 的代码，但使用 DATA 步骤机制创建 **\*SEQ 变量很容易。您在此处看到的代码与第 3 章中仅使用 Base SAS 的解决方案非常相似。您可以将这些 SAS 临床数据集成用户编写转换视为元数据驱动和参数驱动的通用 SAS 宏。如果要创建新转换，可以在文件夹区域中右键单击并选择 **新建转换** 以开始定义新的用户编写 SAS 临床数据集成用户编写转换的过程。

如果您在 SAS 临床数据集成中发现自己正在执行重复性任务，那么这是考虑编写自己的用户编写转换的好时机。主题序列生成器是 SAS 为您编写的一个明显候选项。在本书生成的域中，添加一个可以轻松将源数据集与 SDTM DM 文件连接以生成研究日 (**\*DY) 变量的转换将是一个不错的选择。另一个不错的自动转换是能够自动生成 USUBJID、STUDYID 或甚至 **\*DTC 日期等常见变量的转换。好处是，如果您有重复性任务，SAS 临床数据集成会提供一种方法来创建数据驱动的通用 SAS 宏或用户定义转换来执行该任务。

### 将 SDTM 转换作业模板化以供重用

您可能希望在 SAS 临床数据集成中重用某些 SDTM 数据转换作业。也许您有两个相似的研究，并希望将一个研究中的 DM 作业复制到另一个研究中以节省时间。为了能够轻松地将作业从一个研究复制到另一个研究，您需要构建



以某种方式进行。我们称这种构造为将你的作业模板化。你可能已经注意到，之前提到的许多SDTM领域转换作业都有一种通用方法，如下图所示。

### 图 5.1: 创建SDTM文件的通用SAS临床数据集成作业流

![](img/0b98b043edf642004ee0a0c6df35e2b6_123_0.png)

请注意图中阴影处的Extract转换。这些Extract转换通常是从顶部对象到底部对象的直接数据映射。这些步骤保存传入和目标变量列表，以便在更改源和目标时不会丢失任何映射或其他处理。此外，在应用新源表或目标表时，它会使任何变量更改变得清晰。如果你以这种方式创建作业，则可以将它们从一个位置复制到另一个位置，并简单地更改源数据和目标数据。Extract转换将保护中间的工作。

### 使用SAS临床数据集成创建define.xml文件

当SAS临床数据集成中生成所有SDTM领域后，你可能需要一个define.xml文件。幸运的是，有一个名为CDISC-SDTM到CRT-DDS的自动化SAS临床数据集成转换来执行此任务。以下是创建define文件的作业图：

![](img/0b98b043edf642004ee0a0c6df35e2b6_124_0.png)

虽然看起来很简单，但在创建define文件之前，需要定义几个项目。如果你右键单击**CDISC-SDTM到CRT-DDS**，你会看到可以选择希望包含在define文件中的领域：

![](img/0b98b043edf642004ee0a0c6df35e2b6_124_1.png)

**Generation**选项卡提供了不使用样式表、使用通用CDISC提供的样式表或使用自定义样式表的选项。唯一需要定义的其他部分是实际的物理define.xml文件本身。可以通过在目标SDTM文件夹中右键单击并选择**新建文件**来定义该文件。然后，CDISC-SDTM到CRT-DDS转换上的输出端口可以连接到define.xml文件。你可以在作业图中以及左侧的文件夹视图中看到该连接：

![](img/0b98b043edf642004ee0a0c6df35e2b6_125_0.png)

此作业的结果是一个define文件和一个名为define1-0-0.xsl的样式表。SAS临床数据集成生成的define文件快照对于DM来说如预期所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_125_1.png)

### 章节摘要

本章描述了如何使用SAS临床数据集成创建CDISC SDTM文件以及如何生成define.xml文件。本章中的SAS临床数据集成示例是基于第4章中定义的SDTM元数据构建的。第4章中的元数据（位于SAS临床标准工具包中）用于填充目标SDTM数据集。然后我们使用SAS临床数据集成的图形用户界面，主要通过点击方式完成SDTM生产。最后的任务是使用SAS提供的转换来构建define.xml文件。

## 第6章：ADaM元数据和ADaM Define.xml

- 元数据电子表格 ....................................108
- ADaM中的变量元数据....................................108
- 分析参数值级元数据 ..............109
- 分析结果元数据 ................................110
- 构建define.xml ........................................113
- define.xml导航和渲染 ..................113
- 章节摘要 ............................................116

如第1章所述，ADaM分析数据集的基本原则之一是它们应附带元数据。ADaM 2.1模型文档包含关于ADaM元数据的完整章节，包括分析数据集元数据、分析变量元数据、分析参数值级元数据和分析结果元数据等概念的说明。如果你熟悉SDTM元数据，那么许多这些ADaM元数据概念都会很熟悉。它们的目的相同，即帮助描述数据，或者在分析结果元数据的情况下，描述分析数据与分析结果之间的关系。

在本章中，我们将在第2章中学到的关于SDTM元数据的知识应用于ADaM元数据以及使用Base SAS实现创建ADaM define.xml文件。相对于SDTM元数据，ADaM元数据和ADaM define.xml文件较不成熟。第3章和第4章中介绍的其他SAS工具主要专注于SDTM define.xml文件创建，对处理ADaM元数据的一些独特属性能力有限。这部分是因为define.xml规范文档版本1.0是以SDTM元数据为中心开发的。预计define.xml规范版本2.0将更适合处理ADaM的独特元数据要求。

为了提供关于如何为ADaM元数据目的使用define.xml版本1.0规范的指导，一个ADaM子团队一直在制定元数据提交指南（MSG）。该指南文档将附带一个可用于ADaM define文件的样式表。整个包将可从CDISC网站www.cdisc.org获取。第2章中针对SDTM元数据显示的惯例以及此ADaM MSG的草稿版本构成了本章实现的基础。

### 更多信息

本书使用的ADaM元数据电子表格可在作者页面http://support.sas.com/publishing/authors/index.html上找到。

### 另请参阅

病例报告表数据定义规范（define.xml）版本1.0（http://www.cdisc.org/define-xml/）
分析数据模型版本2.1（http://www.cdisc.org/adam/）

### 元数据电子表格

如第2章所述，良好的前期SDTM元数据对于推动整个SDTM实施过程至关重要。ADaM创建过程也是如此。幸运的是，许多为SDTM元数据创建的电子表格也可用于ADaM元数据。我们不在此重述，但如果你有兴趣查看我们实现的特定ADaM元数据，可以在附录C中找到。然而，其中两个电子表格，VARIABLE_METADATA和VALUELEVEL_METADATA，值得更多详细信息，并在以下部分中介绍。一组元数据，分析结果元数据，完全是ADaM特有的，并在“分析结果元数据”中首次介绍。

我们应该提到一个名为DOCUMENTATION的附加列的存在，它用于ADaM数据集元数据（在TOC_METADATA电子表格中捕获），但不用于SDTM数据集元数据。在这里，你可以提供有关数据集如何推导的更多详细信息，或对方案或分析计划的引用。

### ADaM中的变量元数据

SDTM和ADaM中的变量元数据非常相似。但是，存在于一方而不存在于另一方的字段。例如，ROLE和ROLECODELIST列对SDTM数据有特定用途，但对ADaM数据没有。因此，在为ADaM数据使用电子表格时，可以忽略它们。对于你自己的实现，你可以选择完全删除它们。在ADaM元数据中，如ADaM版本2.1模型文档所示，有一个Source/Derivation字段。此特定元数据在define.xml规范版本1.0中不被识别。如ADaM MSG所述，因此此信息使用ADaM define.xml中的COMMENT属性提供，尽管样式表将其呈现为Source/Derivation/Comment（如你将在本章后面看到）。

为了保持用于SDTM和ADaM元数据的元数据电子表格的一致性，%make_define宏实现了一些决策规则，以确定在呈现define.xml时最终显示的内容。在我们的实现中，我们使用ORIGIN、COMPUTATIONALMETHODOID和COMMENT字段来填充ADaM中的Source/Derivation。





以下决策规则适用：

- 如果为给定变量提供了计算方法，则定义文件将在 Source/Derivation/Comment 列中包含指向该计算方法的链接。
- 如果该变量的信息也在 ORIGIN 或 COMMENT 字段中提供，则该信息将被忽略。
- 否则，如果在 ORIGIN 或 COMMENT 中提供了信息，则这些字段将被连接并显示为一个 Source/Derivation。

### 分析参数值级元数据

遵循 ADaM 基础数据结构（BDS）的分析数据集可以包含许多分析参数。该结构中的分析变量（通常为 AVAL 或 AVALC）可根据参数具有不同的属性。例如，不同实验室检验的值可能需要不同的格式。有些检验可能仅显示为整数，而其他检验可能需要三位小数才能捕捉值之间的有意义差异。例如，在 SDTM 发现类 VS 域中，生命体征由 VSTEST 和 VSTESTCD 表示，数值（标准单位）由 VSSTRESN 表示。在 ADaM BDS 结构中，生命体征由 PARAM 和 PARAMCD 表示，数值由 AVAL 表示。

分析参数值级元数据可以超越仅描述分析变量属性的范畴。由于可以向 BDS 数据集添加众多派生列，其中许多列的派生或含义可能因给定参数而异，因此支持元数据可能变得相当复杂。为了演示这一点，请考虑一个名为 ADEF 的分析数据集，其中包含从 SDTM QS 域派生的疗效结果。在我们简化的示例数据中，只有一个问卷测试，即疼痛问题。这转化为我们 ADEF 数据集中的一个分析参数，该数据集具有 BDS 结构。分析变量 AVAL 捕捉对疼痛问题的响应，BASE 捕捉基线值，CHG 捕捉从基线的变化。研究的主要终点是应答者定义：如果受试者在 6 个月时疼痛量表改善两个或更多点，则被视为应答者。在 ADEF 数据集中，我们使用变量 CRIT1 和 CRIT1FL 来标记在任何访视后随访中符合此定义的患者。CRIT1 是一个文本字符串，用于描述 CRIT1FL 捕获的结果。

理论上，每个参数可能都有一个不同的主要标准集需要标记。例如，其他疼痛量表可能不够敏感，量表上 1 点的改善可能被认为具有临床意义。此时，CRIT1 的值将取决于参数，CRIT1FL 的派生也将与主要疼痛问题的派生不同。这些差异必须在参数级别记录。即使只有一个参数，在参数级别记录这些差异也是正确的做法。我们示例的文档如表 6.1 所示。

| VALUELISTOID | VALUENAME | TYPE | LENGTH | COMPUTATIONMETHODOID | CODELISTNAME |
| :--- | :--- | :--- | :--- | :--- | :--- |
| XPTESTCDVALUE | XPAIN | Integer | 8 | | PAINSCORE |
| CRIT1VALUE | XPAIN | Text | 51 | | CRIT1VALUES |
| CRIT1FLVALUE | XPAIN | Text | 1 | RESPONDER | _0N1Y |

使用第 2 章中为 SDTM 显示的相同元数据字段，我们可以描述否则无法显示的参数级别详细信息。在 VALUELISTOID = XPTESTCDVALUE 的行中，可以提供每个疼痛参数的详细信息。在 VALUELISTOID = CRIT1VALUE 的行中，可以显示每个 CRIT1 值的长度以及包含每个唯一值的代码列表。最后，VALUELISTOID = CRIT1FLVALUE 的行可以显示对给定参数可能有用的计算方法，以及可能取决于参数的代码列表。为多个变量提供分析参数值级元数据，比 SDTM 值级元数据的标准方法更为稳健，后者仅为给定 --TEST 或 --TESTCD 值的 --ORRES 变量提供详细信息。使用 ADaM 分析参数值级元数据，可以为给定 PARAM 或 PARAMCD 值的几乎任何变量提供详细信息。

在后续章节中，我们将介绍此信息在 define.xml 文件中的表示方式。

### 分析结果元数据

与 SDTM 元数据相比，ADaM 元数据的一个独特组成部分是分析结果元数据。分析结果元数据包含可能在临床研究报告（CSR）中找到的某些研究结果信息。虽然大多数 ADaM 元数据提供了解 SDTM 到 ADaM 数据血缘所需的可追溯性，但分析结果元数据提供了了解 ADaM 数据如何用于生成 CSR 中某些关键结果所需的可追溯性。虽然许多人可能认为这是分析完成后才提供的信息，但它可以与统计分析计划（SAP）结合使用，为 SAS 程序员提供执行分析所需的一些详细信息和规范。

ANALYSIS_RESULTS 工作表中捕获的元数据如表 6.2 所示。

### 表 6.2：ANALYSIS_RESULTS 工作表中捕获的元数据描述

| Excel 列 | 描述 |
| :--- | :--- |
| DISPLAYID | 这是包含分析结果的显示（即表格、图形或列表）的唯一标识符。它通常填充与 CSR 中输出表格编号对应的值。如果要从定义文件提供指向 CSR 表格的链接，则必要详细信息可能在 EXTERNAL_LINKS 工作表中提供，且此处的 DISPLAYID 必须与该工作表中的 LEAF_ID 匹配。 |
| DISPLAYNAME | 分析结果显示的标题。通常为表格或图形标题。 |
| RESULTID | 分析结果的文本描述。一个分析结果可以出现在多个显示中，一个显示可以包含多个分析结果。 |
| REASON | 分析的原因或目的。通常填充类似“在 SAP 中预先指定”的内容，或者在主要疗效分析的情况下，填充“SAP 中预先指定的主要疗效分析”。 |
| PARAMLIST | 分析中使用的参数的 PARAMCD 和 PARAM 对列表。PARAMCD 和 PARAM 应以斜杠（/）分隔。通常在单个分析中会出现多个 PARAM 和 PARAMCD 对。这些对应以竖线（|）分隔。 |
| ANALYSISVARIABLES | 分析变量。在 BDS 结构的数据集中，通常为 AVAL、CHG 或两者。多个分析变量应以逗号分隔。 |
| ANALYSISDATASET | 分析变量来源的数据集。 |
| SELECTIONCRITERIA | 用于选择分析所需适当记录的伪代码或实际（SAS）代码。SAS WHERE 语句通常合适。 |
| DOCUMENTATION | 这可以是对 SAP 或方案中特定章节的引用，描述应如何执行分析。针对实际 NDA 或 BLA 提交的完全功能实现，理想情况下应包含从定义文件到所引用文档中特定位置的链接。如果打算提供此类链接，则应在适当的 LEAFID（与 EXTERNAL_LINKS 中的 LEAFID 匹配）前面加上 [r]，后面加上 [/r]。或者，也可以提供简单的文本描述。 |
| PROGRAMMINGCODE | 根据 ADaM 原则，ADaM 数据应为分析就绪。这里将是展示遵循该原则的地方，通过提供可用于复制结果的统计过程代码。 |
| PROGRAM | 如果执行分析的代码涉及不止一个 PROC，或者监管机构要求完整程序，则可以提供外部程序，并理想情况下从此字段链接。 |

以下屏幕显示了为我们虚构示例研究数据生成的分析结果元数据示例。如表 6.2 所述，请注意使用标签 [x] 和 [/x] 以允许创建指向实际文档的链接。

![](img/0b98b043edf642004ee0a0c6df35e2b6_132_0.png)

以下屏幕显示了 ADaM 元数据所需的外部链接信息示例。请注意 LEAFID 如何与分析结果元数据中 DOCUMENTATION 列内的标签以及 DISPLAYID 列中的数据完全匹配。





### 构建 define.xml

![](img/0b98b043edf642004ee0a0c6df35e2b6_133_0.png)

当所有元数据组协同工作时，包括此处未显示但在第 2 章中针对 SDTM 数据有所介绍的那些组，我们的 define.xml 文件将在文件内提供有用链接，并提供指向其他文档和文件的外部链接，例如数据指南、SAS 数据集、CSR 中的输出结果，以及 SAP 或方案中的原始文档。

用于创建 SDTM define 文件的 Base SAS 代码也用于创建 ADaM define 文件。您可以再次参考附录 D，获取描述正在执行操作详细信息的代码和注释。以下是 %MAKE_DEFINE 宏的调用示例：

```
%make_define(path=C:\Projects\StudyXYZ123\data\ADAM-
metadata,metadata=ADAM_METADATA.xlsx);
```

与 SDTM 元数据一样，只需提供元数据电子表格所在的路径以及电子表格文件本身的名称。然后，该宏将在同一目录中构建 define.xml 文件。

### Define.xml 导航与渲染

ADaM MSG 提供的样式表控制 ADaM 元数据的显示。此特定样式表左侧带有导航或书签窗格，并使用 JavaScript 将主节折叠和展开为子节。与不提供书签窗格的样式表相比，此类样式表使定义文件的导航更加容易。请注意，某些浏览器或操作系统安全设置可能会最初阻止 JavaScript 运行。即使 JavaScript 内容被阻止，样式表仍会显示所有元数据内容，但不包括书签窗格菜单项折叠和展开等交互功能。

以下屏幕显示了使用我们的元数据和 ADaM define.xml 样式表草稿版本时，定义文件应呈现的样子。

![](img/0b98b043edf642004ee0a0c6df35e2b6_134_0.png)

在定义文件顶部，您会看到前一节讨论的分析结果元数据的目录。其下方是按显示 ID 组织的分析结果元数据详细信息，然后是每个显示内的分析结果 ID。更下方是数据定义表，显示每个分析数据集中每个变量的详细信息。以下屏幕显示了 ADEF 的这些详细信息。

![](img/0b98b043edf642004ee0a0c6df35e2b6_135_0.png)

您可以看到，变量 AVAL、CRIT1 和 CRIT1FL 显示为蓝色并带下划线，表明它们带有超链接。这些超链接将带您进入分析参数值级元数据。以下屏幕显示了这些详细信息。同时还显示了计算方法，包括用于 CRIT1FL 的方法。

![](img/0b98b043edf642004ee0a0c6df35e2b6_135_1.png)

### 分析数据集：

| 方法 | 定义 |
|---|---|
| CMADAMFISH/ADNM.E | ADSL, MASE ... |

转到 define.xml 顶部
文档生成日期 (2012-08-05T22:29:56)

在尝试呈现或查看 define.xml 时，请记住，样式表文件必须与定义文件和数据集位于同一目录中，才能使一切正常运行。

不幸的是，在浏览器中尝试查看定义文件时，有许多因素可能导致呈现问题。浏览器软件、浏览器版本、操作系统和安全设置的某些组合都可能导致空白或无法阅读的显示。如果您在计算环境中遇到此类问题，请考虑使用不使用 JavaScript 的样式表，尽管即使这样也不能保证解决所有问题。

### 章节摘要

得益于 SDTM 和 ADaM 元数据之间的诸多相似之处，许多用于捕获 SDTM 元数据的电子表格也可用于捕获 ADaM 元数据。同样，用于创建 SDTM define 文件的大部分代码也可用于创建 ADaM define 文件。但是，有一个独特于 ADaM 的显著元数据：分析结果元数据。在本章中，我们详细探讨了分析结果元数据，还讨论了更多特定于 ADaM 的值级元数据方面。

如在第 2 章中所述，在实施 CDISC 标准之前就将元数据就位，有助于推动您的流程并确保一致性。ADaM 元数据（包括分析结果元数据）也是如此。虽然某些功能（例如指向 CSR 表格的链接）在您最初开始实施时可能尚未就绪，但某些东西将（或可以）就绪。表格编号和标题、文档以及编程代码可以是有用的元数据组件，可充当您的 ADaM 数据最终可能要据其进行质控的规范。

## 第 7 章：实施 ADaM

- **ADaM 工具**....................................................................118
- ISO 8601 日期和日期时间转换............................118
- 合并补充限定符 ........................................120
- **ADSL – 受试者层级数据集** ....................................125
- **ADaM 基础数据结构 (BDS)** ...............................128
- **ADAE – 不良事件分析数据集** ............................131
- **ADTTE – 时间至事件分析数据集** ........................133
- **章节摘要** ............................................................136

当您的 SDTM 实施已映射完成、SDTM 数据集已构建且 ADaM 元数据就位后，您就可以开始生产 ADaM 数据集了。在本章中，我们将使用与第 3 章中演示 SDTM 转换时类似的方法来演示 ADaM 实施。我们将生产四个 ADaM 数据集：ADSL（受试者层级数据集）、ADEF（疼痛疗效数据的 BDS 结构数据集）、ADAE（不良事件数据的分析数据集）以及 ADTTE（时间至事件数据的分析数据集）。在创建这些数据集时，请牢记第 1 章中也讨论过的 ADaM 两项基本原则：

- 1. 保持数据“可由常用软件工具轻松使用”（也称为“距离一个统计过程之遥”，或在 SAS 术语中，“距离一个 PROC 之遥”）。
- 2. 确保数据提供“分析数据与其源数据之间的可追溯性”（最终为 SDTM）。

不过，在深入探讨之前，将介绍一些可用于常见 SDTM 到 ADaM 转换的工具。

### ADaM 工具

在创建 ADaM 数据集的过程中，您会发现需要开发一些工具或宏，以协助自动化重复性任务，例如将 SDTM DTC 日期转换为数值日期以及合并补充限定符信息。这些主题将在以下各节中讨论。

#### ISO 8601 日期和日期时间转换

ADaM 中的数值日期通常存储为 SAS 日期，即自 1960 年 1 月 1 日以来的天数。同样，日期/时间组合变量通常存储为 SAS 日期/时间，即自 1960 年 1 月 1 日以来的秒数。SAS 9.2 拥有一类专门用于读取和创建 ISO 8601 日期、时间、日期时间和持续时间的新格式和入格。入格 e8601DAw. 可用于将 SDTM DTC 日期值转换为 SAS 日期。入格 i8601DTw. 可方便地将 SDTM DTC 日期/时间值转换为 SAS 日期时间。以下代码的日志演示了如何使用这些入格。

##### 日志 7.1：使用 ISO 8601 格式

```
data a;
   adtc = '2008-09-15';
   adt = input(adtc, e8601da10.); ①
   bdtc = adtc || 'T15:53:00';
   bdtm = input(bdtc, e8601dt19.); ②
   put adt=date9. bdtm=datetime16.;
run;
adt=15SEP2008 bdtm=15SEP08:15:53:00
NOTE: The data set WORK.A has 1 observations and 4 variables.
```

- 1. 日期宽度指定为长度 10。为防止 SAS 代码执行期间出错，必须确保在尝试将其转换为 SAS 日期之前日期是完整的。请注意，对于这种长度的日期，该入格与 YYMMDD10 无异。

- 2. 如所示，请注意日期时间字段的宽度需要为 19。由于临床试验数据库通常不捕获秒，带有小时和分钟的 SDTM DTC 变量需要在字段末尾追加 :00，才能将值转换为 SAS 日期时间。

由于 SDTM DTC 值可能包含不完整的日期和时间，因此每次从 DTC 值转换为 SAS 日期或日期时间之前，都必须先检查字段的长度，以确定值的哪些部分可以转换。针对用于分析的多个数据值应用此类重复性测试，最好由宏来处理。DTC2DT 宏可用于将 DTC 变量转换为 ADaM 数据集中的 SAS 日期或日期/时间。如果提供参考日期作为参数，该宏还可以计算相对天数变量。该宏如下所示：



%macro dtc2dt(dtcvar , prefix=a, refdt= );

if length(&dtcvar)=10 and index(&dtcvar,'---')=0 then
    &prefix.dt = input(&dtcvar, yymmdd10.);
else if length(&dtcvar)=16 and index(&dtcvar,'---')=0 and
    index(&dtcvar, '--')=0 then
    do;
    &prefix.dtm = input(tranwrd(&dtcvar) ||'|"00"', e8601dt19.);
    &prefix.dt = datepart(&prefix.dtm);
    end;

%if &refdt ne %then
%do;
    if &prefix.dt < &refdt then
        &prefix.dy = &prefix.dt - &refdt;
    else if &prefix.dt>=&refdt then
        &prefix.dy = &prefix.dt - &refdt + 1;
%end;

%mend dtc2dt;

首先，该宏会检查 SDTM DTC 变量的长度，并在字段长度足够时将日期或日期时间转换为 SAS 日期或日期时间。默认情况下，它假设 SAS 日期或日期时间用于 ADaM BDS 数据集，并创建 ADT、ADTM 和 ADY 中的一个或组合（注意，只有在分配了 REFDT 参数时才会创建 –DY 变量）。由于 ADaM 约定规定所有数值型日期变量以 DT 结尾，所有分析研究日变量名以 DY 结尾，因此这些后缀不可更改。但是，可以通过 PREFIX 参数将前缀从“A”更改为其他内容。

假设你在 LB SDTM 数据集中有一个实验室日期，想要将其转换为分析数据集 ADLB 中的 ADT。此类转换在 DATA 步中调用宏的示例可能如下：

```
Data ADAM.ADLB;
   Merge SDTM.LB ADAM.ADSL (keep=usubjid trtsdt);
   By usubjid;
   .
   .
   .
   ** convert the lab date to a SAS date for variable ADT;
   ** and calculate the study day for variable ADY;
   %dtc2dt(LBDTC, refdt=TRTSDT );
Run;
```

由于分配了 REFDT 参数，ADY 变量将在 ADT 之外创建。

为不完整的日期插补值是常见做法。不常见的是这种实现方式在不同组织或不同研究之间如何差异。插补约定可以从简单（例如，始终将缺失天数插补为 1，即当月的第一天）到复杂（例如，为发生在首次给药当月的事件插补一个值，为已知发生在首次给药之前的事件插补另一个值，为已知发生在首次给药之后的事件插补又一个值，然后根据日期是与疗效结果还是安全结果相关，采用完全不同的一组规则）。无论你的插补方法是什么，都可以考虑将其纳入 DTC2DT 宏。

### 合并补充限定符

你通常需要将 SUPP-- SDTM 数据集中的补充限定符合并到 ADaM 数据集中。例如，SUPPPDM 中可能存储着创建 ADSL 所需的重要日期，或者 SUPPAE 中可能存储着创建 ADAE 所需的治疗 emergent 标志或 MedDRA 层次结构级别。

请参考第 3 章中 SUPPPDM 数据集的示例数据。前四个受试者的数据如表 7.1 所示。所有受试者的随机日期均保存为补充限定符，种族为 `Other` 的受试者的种族规格也保存为补充限定符。构建 ADSL 数据集时可能需要这两项信息。为此，你需要先转置 SUPPPDM，将 QNAM="RACEOTH" 和 QNAM="RANDDTC" 的记录转换为以 RACEOTH 和 RANDDTC 为变量的横向结构，然后将这些变量合并到 ADSL 数据集中。

### 表 7.1: 补充限定符（DM）

| STUDYID | RDOMAIN | USUBJID | QNAM | QLABEL | QVAL | QORIG |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| XYZ123 | DM | UNI101 | RACEOTH | 种族，其他 | 巴西人 | CRF |
| XYZ123 | DM | UNI101 | RANDDTC | 随机日期 | 2010-10-10 | CRF |
| XYZ123 | DM | UNI102 | RANDDTC | 随机日期 | 2010-08-10 | CRF |
| XYZ123 | DM | UNI103 | RANDDTC | 随机日期 | 2010-11-14 | CRF |
| XYZ123 | DM | UNI104 | RANDDTC | 随机日期 | 2010-07-04 | CRF |

%MERGSUPP 宏是为此任务设计的。它可以用于合并指定域列表中的补充限定符，或者，如果 DOMAINS 参数留空，则合并给定源库中所有父域的所有补充限定符。下面是该宏，随后是对过程中的某些要点的解释。

```
* --------------------------------------------------;
* Merge supplemental qualifiers into the parent SDTM domain;
* This can either be for an entire library or for specified
* domains;
* --------------------------------------------------;
%macro mergsupp(sourcelib=library, outlib=WORK, domains= , suppqual=0);
%local domain;
%** de-normalize suppqual and merge into the given domain;
%macro domainx(domain= , suppqual=0);
%local suppdata idvar varlist nvars;
%if &suppqual %then
%let suppdata=&suppqual;
%else
%let suppdata=supp&domain;
;
%* count the number of supplemental qualifiers for the given
domain;
proc sort
data = &sourcelib..&suppdata
out = nvars
nodupkey
where rdomain=upcase("&domain");
by qnam idvar;
run;
data _null_;
set nvars end=eof;
by qnam idvar;
length varlist $200;
retain varlist;
if not first.qnam then
put 'PROBLEM: More than one IDVAR for the domain-- ' rdomain= qnam= idvar= ;
else
do;
nvars + 1;
varlist = trim(varlist) || " " || trim(qnam);
end;

if eof then
   do;
      call symput("nvars", put(nvars, 2.));
      call symput("varlist", trim(left(varlist)));
      call symput("idvar", trim(left(idvar)));
   end;
run;
%put domain=&domain idvar=&idvar nvars=&nvars varlist=&varlist;
proc sort
   data = &sourcelib..&suppdata
   out = supp&domain;
   where rdomain=upcase("&domain");
   by usubjid idvar idvarval;
run;
/* determine whether IDVAR in the parent domain is character or
   numeric; */
%if &idtype= %then
%do;
   %let dsetnum=%sysfunc(open(&sourcelib..&domain));
   %let varnum=%sysfunc(varnum(&dsetnum,&idvar));
   %let idtype=%sysfunc(vartype(&dsetnum,&varnum));
   %let rc=%sysfunc(close(&dsetnum));
%end;
%else
%let idtype = ;
data supp&domain;
   set supp&domain;
   by usubjid idvar idvarval;
   drop qnam qval idvarval id rdomain;
   length &varlist $200.;
   retain &varlist;
   array vars(*) &varlist;
   if first.idvar then
      do i = 1 to dim(vars);
         vars(i) = '';
      end;
   do i = 1 to dim(vars);
      if upcase(qnam)=upcase(vname(vars(i))) then
         vars(i) = qval;
   end;
   ** convert to numeric if numeric in the parent domain;
%if &idvar ne %then %if &idtype=N %then
   &idvar = input(&idvar, best.);
%else %if &idvar ne %then
   idvar = idvarval;
   if last.idvarval;

run;

proc sort
   data = supp&domain;
   by usubjid &idvar;

proc sort
   data = &sourcelib..&domain
   out = _tmp;
   by usubjid &idvar;

data &outlib..&domain;
   merge _tmp supp&domain ;
   by usubjid &idvar;

run;

%mend domainx;
```

/*-----------------------------------*/
/**
 * if DOMAINS parameter specified, then loop through those
 * domains;
 * otherwise, dynamically identify the SUPPxx data sets and
 * go through them all;
*/
/*-----------------------------------*/

```
%let wrd=1;
%if &DOMAINS= %then %do
   %do %while(%scan(&domains,&wrd) ^= );
      %let domain = %scan(&domains,&wrd);
      %domainx(domain=&domain,suppqual=0);
      %let wrd = %eval(&wrd+1);
   %end;
%else
%do;
   ** find all of the SUPPxx datasets and loop through each one;
   ods output members=members;
   proc contents
      data = &sourcelib.._all_memtype=data nods ;
   run;

   data members;
      set members;

      if upcase(name)=: 'SUPP' and upcase(name) ^= 'SUPPQUAL' then
         do;
            rdomain = substr(name,5,2);
            put name= rdomain= ;
         end;

output;
end;
else if upcase(name)=: 'SUPPQUAL' then
call symput("suppqual","1");
run;

/* loop through each domain;
proc sql noprint;
select count(distinct rdomain)
into :domn
from %if &suppqual %then &sourcelib..suppqual %else members;
select distinct rdomain
into :domain1 - :domain&domn
from %if &suppqual %then &sourcelib..suppqual %else members;
;
%do i_1 = 1 to &domn;
%domainx(domain=&&domain&i_1,suppqual=&suppqual);
%end;
%end; /* if domains not specified explicitly... */
%mend mergsupp;
```

- 1. 在宏调用中，SOURCELIB 参数用于指定存在所有 SDTM 数据集的 LIBNAME。OUTLIB 参数默认为 WORK，以便将带有补充限定符的生成域或域创建为 WORK 数据集。DOMAINS 参数可用于显式定义要合并任何补充限定符的域。

- 2. 对于每个域，将确定将变成变量的唯一补充限定符的数量。

- 3. 将域、域的 ID 变量（用作数据集唯一键的一部分）、补充限定符数量和唯一 QNAM 值列表输出到 SAS 日志。

- 4. 在与父域合并时，由 IDVAR 定义的变量必须与父域的类型匹配。否则，将发生错误。因为 IDVAR 的值在 SUPP 数据集中只能作为字符存储，所以如果 IDVAR 在父域中是数值型，则在转置数据时必须将其转换为数值型。

- 5. 在此步骤中，补充限定符最终与父域合并。

- 6. 如果 DOMAINS 参数不为空，则对 DOMAINS 列表中的每个域执行此例程。如果 DOMAINS 参数为空，则检查以下条件：如果 SUPPQUAL=1，则对 SUPPQUAL 数据集中找到的每个域运行此例程。否则，将在源库中查找以 "SUPP" 开头的数据集。

以下各部分演示了如何使用这些工具来创建 ADaM 数据集。





### ADSL – 受试者层级数据集

ADaM IG 中描述的两种数据集结构之一是 ADSL，即受试者层级分析数据集。（ADSL 既是结构的名称，也是遵循该结构的数据集的预期名称。）ADSL 数据集的存在是 ADaM 提交的最低要求。它作为临床试验中每个随机受试或接受治疗受试者的关键信息来源，极其重要。它包含关键的人口统计学、治疗信息和人群标志。它通常还可以包含其他信息，例如最终研究结局、安全信息（例如，死亡标志），有时甚至包含关键结局数据（例如，受试者是否为应答者）。

如您所见，在创建 ADSL 时，会合并大量数据。如前一节所述，这些数据有时必须来自补充限定符。以下代码演示了 ADSL 创建程序中涉及的一些常见转换和变量声明。

```sas
*---------------------------------------------------------------*;
* ADSL.sas creates the ADaM ADSL data set                       *;
* as permanent SAS datasets to the ADaM libref.                 *;
*---------------------------------------------------------------*;

****   CREATE EMPTY ADSL DATASET CALLED EMPTY_ADSL;
%let metadatafile=&path/data/adam-metadata/adam_metadata.xlsx;
%make_empty_dataset(metadatafile=&metadatafile, dataset=ADSL)

**   make supplemental qualifiers into DM;
%mergsupp(sourcelib=sdtm, domains=DM);

**   find the change from baseline so that responders can be flagged;
**   (2-point improvement in pain at 6 months);
%cfb(indata=sdtm.xp, outdata=responders, dayvar=xpdy, avalvar=xpstrsn,
     keepvars=usubjid visitnum chg);

data ADSL;
   merge EMPTY_ADSL
         DM          (in = indm)
         responders  (in = inresp where=(visitnum=2))
   ;
   by usubjid;

   * convert RFSTDTC to a numeric SAS date named TRTSDT;
   %dtc2dt(RFSTDTC, prefix=TRTS );

   * create BRTHDT, RANDDT, TRTEDT;
   %dtc2dt(BRTHDTC, prefix=BRTH);
   %dtc2dt(RANDTC, prefix=RAND);
   %dtc2dt(RFENDTC, prefix=TRTE);
   * created flags for TTT and safety-evaluable;
   ittfl = put(randdt, popfl.);
   saffl = put(trtstdt, popfl.);

   trt01p = ARM;
   trt01a = trt01p;
   trt01pn = input(put(trt01p, $trt01pn.), best.);
   trt01an = trt01pn;

   agegrln = input(put(age, agegrl.), best.);
   agegrl = put(agegrln, agegrl_);

   RESPFL = put((.z <= chg <= -2), _Only_);
run;

**** SORT ADSL ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=&metadatafile, dataset=ADSL)
proc sort
data=adsl
(keep = &ADSLKEEPSTRING)
out=adam_adsl;
by &ADSL_SORTSTRING;
run;
```

- 与 SDTM 转换中所做的类似，%MAKE_EMPTY_DATASET 宏用于从元数据创建 0 观测值的数据集。

- 如前一节所示，%MERGSUPP 宏可用于从 SDTM 数据中合并补充限定符，这些限定符可能需要作为 ADaM 数据中的列，或用于推导 ADaM 数据中的列。在此示例中，随机化日期同时用于两者——作为 ADSL 中的列，以及用于计算 ADaM 中的相对日期，在此示例中，相对日期是使用随机化日期作为锚定日期，而不是首次给药日期来定义的。

- 有时有必要在 ADSL 中包含疗效结果，例如研究应答者标志。但是，如果推导疗效结果的代码首先依赖于 ADSL 的存在，这通常会产生循环引用。避免这种情况并避免重复代码的一种方法是创建一个执行推导的宏，并由多个程序调用——在此示例中，即 ADSL.SAS 和专门用于所有访视疗效结果的程序（ADEF.SAS，将在后面展示）。两个程序都调用 %CFB 宏（将在后面展示）来推导基线变化，以便轻松识别应答者。

- 如前一节所示，%DTC2DTC 宏用于将 SDTM –DTC 日期转换为数值（SAS）日期。在此特定部分中，该宏用于创建 TRTSDT，即首次治疗日期。

- 在此示例中，我们假设所有受试者都接受了其随机化分配的剂量，因此 TRT01A 设置为等于 TRT01P。但是，在许多实际情况中并非如此，因此此赋值并不总是有效。因为在开发数据集规范时试验开始时不知道实际治疗信息，因此此处采用的惯例是无论是否与计划分配不同，都包含 TRT01A 和 TRT01AN。

这还允许您在不需要知道实际治疗结果的情况下开始表格编程。

- 与 SDTM 转换程序所做的一样，%MAKE_SORT_ORDER 宏用于正确排序数据。由 %MAKE_EMPTY_DATASET 宏创建的 &ADSLKEEPSTRING 宏变量用于仅保留元数据中的那些变量。

以下代码显示了 %CFB 宏。如前所述，此宏也用于疗效分析数据集，并将在下一节中进一步讨论。其主要目的是计算基线变化（变量 CHG）。通过这样做，它还创建常见的分析变量 AVAL 和 PCHG（基线百分比变化）、基线值（BASE）以及基线记录标志（ABLFL）。对于 ADSL，需要 CHG 变量来推导应答者标志（RESPFL）。在下一节中，我们将看到它用于具有不同 ADaM 结构的分析数据集。

```sas
* Change From Baseline ;
* Macro for deriving ABLFL, BASE, CHG, and PCHG for a BDS
* formatted ADaM data set;
* Assumes baseline is the last non-missing value on or before
* study day 1 and that the INDDTM is an SDTM data set with
* variables USUBJID and VISITNUM
*
%macro cfb(indata= ,outdata= ,avalvar= ,dayvar= ,keepvars= );

proc sort
data = &indata
out = &outdata (rename = (&avalvar = aval));
by usubjid visitnum;
run;

* Baseline is defined as the last non-missing value prior to study
* day 1 first dose;
* (note: values on Day 1 are assumed to occur before the first dose);
data basel (keep = usubjid base);
set &outdata;
where &dayvar<=1 and aval > .z;
by usubjid visitnum;

rename aval = base;
if last.usubjid;

run;

* Do one merge to identify the baseline record;
data &outdata;
merge &outdata basel (in = inbase);
by usubjid visitnum;
if inbase then ablfl = 'Y';
* Do another merge to get the baseline value;
data &outdata;
merge &outdata basel;
by usubjid;
if &keepvars^= &then
keep &keepvars;
chg = aval - base;
pchg = chg/base*100;
run;
%mend cfb;
```

请注意，实际研究的典型需求可能比此处所示复杂得多。为简单起见，此处未处理缺失值和超出特定访视窗口的访视的处理方法。

### ADaM 基础数据结构（BDS）

ADaM 基础数据结构（BDS）是 ADaM IG 中详细介绍的另一种数据结构。与特定于单个预期数据集的 ADSL 不同，BDS 是一种通用结构，足够灵活，可用于多种不同的分析数据集。它可以大致描述为一种“高而瘦”的结构，例如，每行包含每个测试、每个分析访视、每个受试者的一个结果。

在本节中，我们将使用前几章中显示的 XP（疼痛）SDTM 数据，演示用于创建疗效数据集（ADEF）的 ADaM BDS 数据集。考虑表 7.2 中显示的此数据集结构。它每个受试者每个访视包含一条记录。在此简化情况下，每个访视只有一个测试或结果。在更复杂（且可能更典型）的安排中，每个访视将收集多个相关疗效结果。如果是这种情况，SDTM 数据将包含带有新测试和测试代码（即 XPTEST 和 XPTESTCD）的新行。

| USUBJID | XPSEQ | XPTESTCD | XPTEST | XPORRES | XPSTRESN | VISIT | XPDTC | XPDY |
|---|---|---|---|---|---|---|---|---|
| UNI101 | 1 | XPPAIN | 疼痛评分 | 重度 | 3 | 基线 | 4/2/2010 | 1 |
| UNI101 | 2 | XPPAIN | 疼痛评分 | 中度 | 2 | 3 个月 | 7/3/2010 | 93 |
| UNI101 | 3 | XPPAIN | 疼痛评分 | 轻度 | 1 | 6 个月 | 10/10/2010 | 192 |





幸运的是，对于 ADaM 实现者而言，BDS 结构与 SDTM Findings 类域相似（尽管 BDS 结构绝不局限于发现）。因此，在这个简化示例中，转换到 ADaM 无非是保留、删除、重命名和添加少数几个字段。无需复杂的转换。以下代码对此进行了演示。主要添加的字段是 BASE 和 CHG 变量，它们用于疗效分析。

```
*---------------------------------------------------------------*;
* ADEF.sas creates the ADaM BDS-structured data set             *;
* for efficacy data (ADEF), saved to the ADaM libref.           *;
*---------------------------------------------------------------*;

***** CREATE EMPTY ADSL DATASET CALLED EMPTY_ADSL;
%let metadatafile=%path(data/adammetadata.xls);
%make_empty_dataset(metadatafile=&metadatafile,dataset=ADEF)

** derive AVAL, BASE, CHG, and PCHG;
%cfb(indata=sdtm.xp, outdata=adef, dayvar=xpdy, avalvar=xpstrsn); ①

proc sort
   data = adam.adsl
   (keep = usubjid siteid country age agegr1 agegr1n sex race randdt trt01p
   trt01pn itttfl)
   out = asl;
   by usubjid;

data adef;
   merge adef (in = inadef) asl (in = inasl);
   by usubjid ;

   if not (inasl and inadef) then
      put 'PROBLEM: Missing subject?-- ' usubjid= inadef= inasl= ;

   rename trt01p   = trtp  ②
          trt01pn  = trtpn
          xptest   = param
          xptestcd = paramcd
          visit    = avisit
          visitnum = avisitn
          xporres  = avalc
   ;
   if inasl and inadef;
   %dtc2dt(xpdtc, refdt=randdt); ③

   retain crit1 "Pain improvement from baseline of at least 2 points";
   crit1fl = put((.z <= chg <= -2), _only.); ④

run;
```

- 此处在 ADSL 中使用的 %CFB 宏再次用于创建 ADEF。现在的区别在于，结果 WORK.ADEF 数据集中的所有访视均被保留，变量 AVAL、BASE、CHG 和 ABLFL 亦被保留（通过元数据、%make_empty_dataset 宏和 &ADEFKEEPSTRING 宏变量）。

- 如前所述，将 SDTM 发现域转换为 BDS 时，结构基本相同，但许多变量名称会更改，并且 %CFB 宏派生的关键分析变量（如 AVAL 和 CHG）已被添加。虽然使用 RENAME 语句可能会将不正确的标签和长度应用于新变量，但后果不大，因为下一个 DATA 步骤使用 EMPTY_ADEF 数据集来分配适当的标签和长度。

- 此处使用 %DTC2DT 宏来创建 ADT，并通过指定 REFDT 来创建相对天数。

- 此处用于定义响应者的代码与 ADSL 中使用的代码类似。主要区别在于，此处在访视级别定义响应者，而在 ADSL 中定义的是研究范围内的响应者（即在主要时间点或访视时满足标准的受试者）。变量名 CRIT1FL 也有所不同，以便符合 BDS 命名约定（我们也可以使用 AVALCAT）。

如前一节所示，%CFB 宏将 SDTM 数据中的疼痛评分配给 AVAL，并计算参数不变字段 BASE 和 CHG（PCHG 也被创建但未用于此数据集）。参数不变意味着派生过程在不同参数之间不会改变。在这个简化示例中，ADEF 中只有一个 PARAM。一般来说，最好在一个 DATA 步骤中一次性为所有参数派生添加到 BDS 数据集的所有参数不变列（如 BASE 或 CHG）。这样做的优点是确保对所有参数应用了相同的算法，并且该算法的代码不会重复。

### ADAE – 不良事件分析数据集

作为 ADaM IG 版本 1.0 的后续文件，ADaM 团队发布了一份关于 ADAE（不良事件数据的 ADaM 分析数据集）的文档。ADAE 的结构与 SDTM AE 数据集非常相似。ADAE 的优势在于它包含额外的编码变量，例如 MedDRA 层次结构的其他级别，以及用于分析的其他变量，例如人群标志、治疗变量以及严重程度缺失时的严重程度插补。其他对 AE 分析有用的变量包括标记特定事件池中事件的变量。假设不良事件已编码到 MedDRA 词典，汇总事件可以基于标准化 MedDRA 查询（SMQ）或申办商定义的自定义查询（CQ）进行分组。

```
* **************************************************************;
* ADAE.sas creates the ADaM ADAE-structured data set
* for AE data (ADAE), saved to the ADaM libref.
* **************************************************************;

**** CREATE EMPTY ADAE DATASET CALLED EMPTY_ADAE;
%let metadatafile=%path(data/adam-metadata/adam_metadata.xlsx);
%make_empty_dataset(metadatafile=&metadatafile,dataset=ADAE)

proc sort
    data = adam.adsl
    (keep = usubjid siteid country age agegr1 agegr1n sex race trtsdt trt01a
    trt01an safsfl)
    out = adsl;
    by usubjid;

data adae;
    merge sdtm.ae (in = inae) adsl (in = inadsl);
    by usubjid ;

    if inae and not inadsl then
        put 'PROBLEM: Subject missing from ADSL?-- ' usubjid= inae=
            inadsl= ;

    length CQ01NAM $40.;
    rename trt01a = trta
        trt01an = trtan
    ;
    if inadsl and inae;

    %dtc2dt(aestdtc, prefix=ast, refdt=trtsdt);
    %dtc2dt(aeendtc, prefix=aen, refdt=trtsdt);
```

```
if index(upcase(AEDECOD), 'PAIN')>0 or upcase(AEDECOD)='HEADACHE' then ③
    CQ01NAM = 'PAIN EVENT';
else
    CQ01NAM = ' ';
aereln = input(put(aerel, aereln.), best.);
aesevn = input(put(aesev, aesevn.), best.);
relgrln = (aereln); ** group related events (AERELN>0);
relgrl = put(relgrln, relgrn.);
trtemfl = put((astdt>=trtsdt or astdt<=.z), _only.);
run;
```

```
* assign variable order and labels;
data adae;
    retain &ADAEKEEPSTRING;
    set EMPTY_ADAE;
run;
*** SORT ADAE ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=&metadatafile, dataset=ADAE)
proc sort
    data=adae(keep = &ADAEKEEPSTRING)
    out=adam.adae;
    by &ADAESORTSTRING;
run;
```

- 1. 与疗效分析相反，安全性分析通常基于受试者实际接受的药物进行治疗组分组，而不是基于其随机分配的治疗，因此使用 ADSL 中的 TRT01A 和 TRT01AN。尽管受试者实际服用的药物与应服用的药物通常没有区别，但为了规划和预编程目的（即在研究解盲前能够进行编程），拥有可以区分两者的变量是有帮助的。

- 2. 与疗效分析的其他区别在于研究人群和相对天数的计算。安全性分析通常基于所有接受研究药物的受试者所代表的人群，而不是所有随机受试者。因此，相对天数计算为自首次给药以来的天数，而不是自受试者随机化以来的天数（同样，在大多数情况下，您会预期这两个值相同）。因此，%DTC2DT 宏中的 REFDT 是 TRTSDT，而不是用于 ADEF 的 RANDDT。

- 3. CQ01NAM 用于识别与疼痛发生相关的不良事件。与使用标志变量不同，这些事件仅通过 CQ01NAM 及其自定义 MedDRA 查询的名称来表示。CQ 通常比简单包含任何带有 "PAIN" 或 "HEADACHE" 一词的术语要更全面，并且通常在知道研究中出现的精确术语之前就已定义。但为了说明目的，此示例应足够。





### ADTTE – 时间至事件分析数据集

现在我们已创建 ADEF 和 ADAE 数据集，可以说明时间至事件分析的 ADaM 数据集的创建。假设 SAP 包含一个终点，即无疼痛加重的首次疼痛缓解时间。事件由 ADEF 中疼痛变化为负值的记录定义。疼痛在好转前加重的受试者，在疼痛加重时被删失。因此，删失记录将来自 ADEF 中疼痛变化为正值的记录。假设 SAP 说明不良事件数据也用于识别疼痛在好转前加重的受试者。这时我们的自定义查询就派上用场了。在首次疼痛缓解或首次疼痛加重之前出现非缺失 CQ01NAM 的受试者，将在疼痛相关不良事件发生时被删失。

《时间至事件分析的 ADaM 基础数据结构》文档（www.cdisc.org/adam）精确地演示了如何通过在数据中反映此类分析的推导是如何实现的，来遵守 ADaM 的可追溯性原则。EVNTDESC 变量用于描述发生了什么事件。在本示例中，我们将定义三个可能值，一个用于实际的疼痛缓解事件，三个用于删失事件。每个事件将分配一个唯一的 CNSR 值，如表 7.3 所示。

| EVNTDESC | CNSR | Comment |
| :--- | :--- | :--- |
| 疼痛缓解 | 0 | 疼痛加重前发生的实际疼痛缓解事件 |
| 缓解前疼痛加重 | 1 | 来自 ADEF 的疼痛加重 |
| 缓解前疼痛不良事件 | 2 | 疼痛缓解前的疼痛不良事件 |
| 缓解前研究完成 | 3 | 研究结束时的标准删失 |

牢记此计划，可以使用以下代码从 ADEF、ADAE 和 ADSL 创建 ADTTE。

```sas
*---------------;
* ADTTE.sas creates the ADaM BDS-structured data set
* for a time-to-event analysis (ADTTE), saved to the ADaM libref.
*---------------;

**** CREATE EMPTY ADTTE DATASET CALLED EMPTY_ADTTE;
options mprint ;
%let metadatafile=&path/data/adam-metadata/adam_metadata.xlsx;
%make_empty_dataset(metadatafile=&metadatafile,dataset=ADTTE)
```

```sas
proc sort
    data = adam.adsl
    (keep = studyid usubjid siteid country age agegr1 agegrln sex race
    randdt trt01p trt01pn iftfl trtedt)
    out = adtte
    by usubjid;
run;
```

```sas
proc sort
    data = adam.adef
    (keep = usubjid paramcd chg adt visitnum xpseq)
    out = adef;
    where paramcd='XPPAIN' and visitnum>0 and (chg<0 or chg>0);
    by usubjid adt;
run;
```

```sas
data adef;
    set adef;
    by usubjid adt;

    drop paramcd visitnum;
    if first.usubjid;
run;
```

```sas
proc sort
    data = adam.adae
    (keep = usubjid CQ01NAM astdt trtemfl aeseq)
    out = aadae;
    where CQ01NAM ne '' and trtemfl='Y';
    by usubjid astdt;
run;
```

```sas
** keep only the first occurence of a pain event;
data aadae;
    set aadae;
    by usubjid astdt;

    if first.usubjid;
run;
```

```sas
data adtte;
    merge adtte (in = indatte rename=(randdt=startdt))
        adef   (in = inadef)
        aadae  (in = inadae)
        ;
    by usubjid ;

    retain param "Time to First Pain Relief (Days)" paramcd "TTPNRFLF";
    rename trt01p  = trtp
        trt01pn  = trtpn
    ;
run;
```

```sas
length srcvar $10. srcdom $4.;

if (chg<0) and (adt<astdt or not inadae) then
do;
   * ACTUAL PAIN RELIEF BEFORE WORSENING;
   censr = 0;
   adt = adt;
   evntdesc = put(cnsr, evntdesc.) ;
   srcdom = 'ADEF';
   srcvar = 'ADY';
   srcseq = xpseq;
end;
else if chg>0 and (adt<astdt or not inadae) then
do;
   * CENSOR: PAIN WORSENING BEFORE RELIEF;
   censr = 1;
   adt = adt;
   evntdesc = put(cnsr, evntdesc.) ;
   srcdom = 'ADEF';
   srcvar = 'ADY';
   srcseq = xpseq;
end;
else if (astdt<adt) then
do;
   * CENSOR: PAIN AE BEFORE RELIEF;
   censr = 2;
   adt = astdt;
   evntdesc = put(cnsr, evntdesc.) ;
   srcdom = 'ADAE';
   srcvar = 'ASTDY';
   srcseq = aeseq;
end;
else do;
   * CENSOR: COMPLETED STUDY BEFORE PAIN RELIEF OR WORSENING;
   censr = 3;
   adt = trtedt;
   evntdesc = put(cnsr, evntdesc.) ;
   srcdom = 'ADSL';
   srcvar = 'TRTEDT';
   srcseq = .;
end;

aval = adt - startdt + 1;

format adt yymmdd10.;

run;
```

```sas
** assign variable order and labels;
data adtte;
   retain adtteKEEPSTRING;
   set EMPTY_adtte adtte;
run;

**** SORT adtte ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=&metadatafile, dataset=ADTTE)

proc sort
   data=adtte(keep = &adtteKEEPSTRING)
   out=adm.adtte;
   by &adtteSORTSTRING;
run;
```

- 从 ADEF 中，保存首次加重或疼痛改善事件，并与 ADSL 和 ADAE 合并。

- 从 ADAE 中，保留首次治疗相关的疼痛相关不良事件，并与 ADSL 和 ADAE 合并。

- 每种删失原因都存在基于条件的代码。请注意使用 SRC-- 变量以便回溯到其他 ADaM 数据集。ADaM IG 提到，“可追溯性是通过明确建立元素与其直接前驱之间的路径来构建的。” 因此，尽管 SRCDOM 是保留名称，暗示源为 SDTM 域，但引用的源实际上是另一个 ADaM 数据集。不过，还要注意，SRCSEQ 变量仍来自被带入 ADaM 数据集的原始 SDTM 源。在本示例中，这是可以接受的，因为 SRCSEQ 变量仍然唯一标识受试者的数据记录。情况并非总是如此，因为 SDTM 源文件中的一条记录有时可用于多个 ADaM 记录（例如，实现最后观察值携前算法时）。在 SDTM --SEQ 变量无法唯一标识 ADaM 记录的情况下，可以将变量 ASEQ 添加到 ADaM 数据中，以用于可追溯性目的。

### 章节摘要

分析数据集是 SDTM 的完美补充。虽然 SDTM 的目的是提供所有收集的数据（至少是那些最终可用于以某种方式评估产品安全性或有效性的数据），但 ADaM 提供可直接用于分析的数据，可快速用于生成（或再现）重要的研究结果。

在本章中，我们使用相当直接，尽管有些常见的示例，说明了 ADaM 的实现。对于一些常见的 ADaM 创建任务，例如将 SDTM --DTC 日期转换为 SAS 日期以及将补充限定符合并到父域中，已提供宏以标准化该过程。第 3 章 Base SAS SDTM 实现中引入的许多其他宏也在此应用，从而说明提前设置规范和元数据的优势同样适用于 ADaM 创建过程。

创建 ADaM 数据的真正复杂性往往在于研究特定的推导本身。跨研究有些常见的推导，例如用于缺失值插补的最后观察值携前（尽管饱受批评，但仍被广泛应用），或基于窗口算法分配分析访视值，可以添加到您的 ADaM 实现工具箱中，应用您组织中此类算法通常使用的规则。

## 第 8 章：SDTM 验证

- SAS 临床标准工具包....................................140
- SAS 临床标准工具包设置....................................140
- SAS 临床标准工具包验证程序 ...................142
- SAS 临床数据集成 ............................................146
- OpenCDISC 验证器 ........................................................150
- 安装 OpenCDISC 验证器 ...........................................151
- 运行 OpenCDISC 验证器（图形用户界面）...............151
- 评估报告文件和报告结果 .........................152
- 修改配置文件 .......................................156
- 在命令行模式下运行 OpenCDISC 验证器 ...................158
- 章节摘要 ............................................................162

由于本章标题为“SDTM 验证”，首先澄清 *验证* 一词的含义可能有意义。在此背景下，两种检查很重要：1) 确保数据值确实应当是什么，以及 2) 确保数据集结构应当是什么。后者是本章和本书其他部分的重点，尽管与此处也涵盖的受控术语适当使用相关的检查可以被视为前一种类型。

人工干预最主要用于确保收集的数据值已正确转换或映射到 SDTM，因为此转换过程在大部分情况下对每个试验都是独特的。另一方面，标准化数据结构在不同项目之间差异很小。我们也将此类检查称为合规性检查，它们非常适合使用自动化工具。在撰写本文时，可供 CDISC 实施者用于检查 CDISC 合规性的工具寥寥无几。SAS 临床标准工具包、SAS 临床数据集成和 OpenCDISC Validator™ 是本章中涵盖的三种此类 SDTM 合规性工具。在另一章中，我们将讨论 ADaM 合规性检查。

在首次尝试 SDTM 验证之前，有一个重要的事情需要考虑：实现 100% 合规性（根据所使用的工具）往往是一个无法实现的目标。太常见的是，收集的数据、研究设计、实施策略或合规性检查本身存在问题，阻止您消除所有错误和警告。因此，当


向FDA或任何参与数据检查的人员提交数据时，最好指出某些未通过的检查及其无法更正的原因。这些问题可以记录在审核员指南或数据指南中。

### SAS临床标准工具包

我们在第4章中用于生成SDTM数据集的SAS临床标准工具包也可用于验证SDTM数据集。我们将基于第4章中介绍的元数据，使用SAS临床标准工具包验证在Base SAS中使用SAS临床标准工具包创建的那些SDTM数据集。本示例基于SAS临床标准工具包1.3：用户指南中提供的信息。

### SAS临床标准工具包设置

SAS临床标准工具包作业由各种元数据集、控制数据集、属性文件以及最终将所有内容整合在一起的SAS程序控制。要验证在第4章中创建的SDTM数据集，我们需要一个验证检查控制数据集、一个特定于研究的受控术语格式目录、一组研究和目标标准元数据集、一个配置验证属性文件，以及一个sasreferences数据集，以告知最终验证SAS程序作业中所有内容的位置。您应采取的第一步是创建一个用于执行SDTM验证的区域。对于此练习，该区域为 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate_sdtm。您可以将其替换为任何希望用作默认值的目录，只要在以下示例中也相应更改即可。

### 验证控制数据集

SAS临床标准工具包预加载了三组检查，包括PhaseForward的WebSDM、OpenCDISC（在后续章节中讨论）以及多个SDTM版本的SDTM验证检查。这些检查可在SAS工具包全局库中找到，该库在validation_master.sas7bdat数据集中提供。但是，您可能不想实施每个提供的检查。您应基于validation_master.sas7bdat数据集创建一个validation_control.sas7bdat控制数据集，其中仅包含您希望运行的SDTM检查。对于此练习，我们将仅针对SDTM版本3.1.2运行OpenCDISC和WebSDM检查。以下程序将创建该数据集：

```
libname master
"C:\sas_toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\validation\control";
libname control
"C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate_sdtm\metadata\control";
data control.validation_control;
set master.validation_master;
where standardversion in ("****", "3.1.2") and checksource in ("OpenCDISC", "WebSDM");
run;
```

该程序对名为validation_master.sas7bdat的核心XYZ123标准主验证数据集进行了副本，并将其子集化为仅包含我们想要的检查，生成名为validation_control.sas7bdat的数据集。

### 基于研究的自定义代码列表格式目录

在第4章中，我们将自定义格式存储在一个format.sas7bcat文件中，该文件包含了XYZ123研究的自定义受控术语。在此处，您也希望做同样的事情，并将该数据存储在 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate\sdm\metadata\source_metadata 下。以下是该格式目录的控制文件外观：

| # | 文件名 | 开始 | 结束 | 标签 | 类型 |
|---|---|---|---|---|---|
| 1 | ARM | Analytes HCL 30 | Analytes HCL 30 | Analytes HCL 30 | C |
| 2 | ARM | Placebo | Placebo | Placebo | C |
| 3 | ARMMCD | ALG123 | ALG123 | ALG123 | C |
| 4 | ARMD | PLACEBO | PLACEBO | PLACEBO | C |
| 5 | LBCAT | CHEMISTRY | CHEMISTRY | CHEMISTRY | C |
| 6 | LBCAT | HEMATOLOGY | HEMATOLOGY | HEMATOLOGY | C |
| 7 | LBORRESU | UNIT | UNIT | UNIT | C |
| 8 | LBNRIND | NORMAL | NORMAL | NORMAL | C |
| 9 | LBNRIND | HIGH | HIGH | HIGH | C |
| 10 | NY | NO | NO | N | C |
| 11 | NY | YES | YES | Y | C |
| 12 | VISIT | Baseline | Baseline | Baseline | C |
| 13 | VISIT | 3 Months | 3 Months | 3 Months | C |
| 14 | VISIT | 6 Months | 6 Months | 6 Months | C |
| 15 | XPTEST | Pain Score | Pain Score | Pain Score | C |
| 16 | XPTESTLO | Pain Score | Pain Score | XPTPAIN | C |

### 参考和源数据集元数据

您需要定义XYZ123核心标准中参考标准的元数据集，以及定义研究源变量的元数据。参考标准数据集已用于我们在第4章中的工作，可在 C:\sas\toolkit_global_library\standards\XYZ\program_cdisc-sdtm-3.1.2-1.3\metadata 中找到，文件为reference_columns.sas7bdat和reference_tables.sas7bdat。但是，您需要为特定研究创建source_columns.sas7bdat和source_tables.sas7bdat。这些数据集的结构与参考数据集版本相同。我们将它们创建在 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate\sdm\metadata\source_metadata 下，并命名为source_columns.sas7bdat和source_tables.sas7bdat。source_columns和source_tables数据集仅包含研究XYZ123中的项目。例如，TV域中的变量VISITDY未包含在source_columns数据集中，因为它是我们未使用的允许变量。该VISITDY变量确实存在于TV reference_columns数据集中。当我们运行验证程序时，将收到一条消息，指示它不存在于正在验证的数据中。

### 验证属性文件

您需要validation.properties文件的副本。您可以直接从 C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\programs 将其复制到 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate_sdtm。

### SAS临床标准工具包验证程序

现在元数据和文件已就绪，可以运行SAS临床标准工具包SDTM验证作业，您可以设置该程序。您可以从 C:\Program Files\SAS\SASClinicalStandardsToolkitSDTM312\1.3\sample\cdisc-sdtm-3.1.2\sasdemo\programs 复制一个模板程序到您的验证区域 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate_sdtm。对该程序的主要修改涉及work.sasreferences数据集。以下是修订后的程序：

```
* define _ctsGroot macro variable;
%cstutil_setcstgroot;

%let workPath=%sysfunc(pathname(work));
%let _cstSetupSrc=SASREFERENCES;
%let _cstStandard=XYZ std CDISC-SDTM;
%let _cstStandardVersion=3.1.2;

%cst_setStandardProperties( _cstStandard=CST-
FRAMEWORK, _cstSubType=initialize );
%cst_create(_cstStandard=CST-FRAMEWORK,
_cstutil=control,_cstSubType=reference,
_cstOutputDS=work.sasreferences);

********************************************************************;
* column order: standard, standardversion, type, subtype, sasref, *;
* reftype, path, order, memname, comment *;
* note that _cstGRoot points to the Global Library root directory *;
* path and memname are not required for Global Library references - *;
* defaults will be used *;
********************************************************************;
proc sql;
Insert into work.sasreferences
values ("CST-FRAMEWORK" "1.2" "messages" ""
"messages" "libref"
"C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\messages"
1 "messages.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "autocall" ""
    "sdtmauto" "fileref"
    "C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\macros"
    ""
values ("XYZ std CDISC-SDTM" "3.1.2" "control" "reference"
    "cntl_std" "libref"
    "workpath"
    1 "sasreferences" ""
values ("XYZ std CDISC-SDTM" "3.1.2" "control" "validation"
    "cntl_std" "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate.sdtm\metadata\control"
values ("XYZ std CDISC-SDTM" "3.1.2" "fmtsearch" ""
    "ctfmt" "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate.sdtm\metadata\source_metadata"
1 "formats.sas7bcat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "messages" ""
    "stdtmmsg" "libref"
""
values ("XYZ std CDISC-SDTM" "3.1.2" "properties" "initialize"
    "inprop" "fileref"
    ""
    1 "initialize.properties" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "properties" "validation"
    "valprop" "fileref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate.sdtm"
    2 "validation.properties" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "referencecontrol" "validation"
    "refctrl_global_libref"
    "C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\validation\control"
    ".validation_master.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "referencecontrol" "standardref"
    "refcntl" "libref"
    "C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\validation\control"
    ".validation.sdf.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "referenceterm" ""
    "ctref" "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate.sdtm\metadata\source_metadata"
    ".std.validate.sdtm\metadata\source_metadata"
    ".meddra.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "referencemetadata" "column"
    "refmeta" "libref"
    "C:\sas\toolkit_global_library\standards\
```




```
XYZ_program_cdisc-sdtm-3.1.2-1-3\metadata"
        ."reference_columns.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "referencemetadata" "table"
        "refmeta" "libref")
"C:\sastoolkit_global_library\standards\
XYZ_program_cdisc-sdtm-3.1.2-1-3\metadata"
        ."reference_tables.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "results" "validationmetrics"
        "results" "libref")
"C:\Documents and Settings\XPMUser\Desktop\
CDISC_book\CST_validate.sdtm" "")
values ("validation_metrics.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "results" "validationresults"
        "results" "libref")
"C:\Documents and Settings\XPMUser\Desktop\
CDISC_book\CST_validate.sdtm" "")
values ("validation_results.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "sourcedata" ""
        "srcdata" "libref")
"C:\Documents and Settings\XPMUser\Desktop\
CDISC_book\CST_based_sdtm_code\sdtm_data\
"" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "sourcemetadata" "column"
        "srccolmeta" "libref")
"C:\Documents and Settings\XPMUser\Desktop\CDISC_book\
CST_validate.sdtm\metadata\source_metadata\
."source_columns.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "sourcemetadata" "table"
        "srctmeta" "libref")
"C:\Documents and Settings\XPMUser\Desktop\CDISC_book\
CST_validate.sdtm\metadata\source_metadata\
."source_tables.sas7bdat" "")
values ("CDISC-TERMINOLOGY" "201003" "fmtsearch"
        "cterms" "libref")
"C:\Program Files\SAS\Clinical Standards Toolkit\Terminology
201001.3\1.3\standards\cdisc-terminology-201003\formats\"
2 "cterms.sas7bcat" ") ;
quit;

%cstutil_processsetup();

%stdm_validate;
```

请注意，work.sasreferences 数据集引用了多个 XYZ123 SDTM 标准的核心标准元数据文件，以及我们在前一节中定义的某些元数据文件。同时请注意 work.sasreferences 中 validation_metrics.sas7bdat 和 validation_results.sas7bdat 的定义。运行此程序后，SAS 就会将 SDTM 验证结果发送到该位置。validation_metrics 数据集保存了验证检查的运行统计信息。本次运行中，前 15 条记录如下：

|   | 指标参数 | 记录 | 结果 ID | 源数据 | 结果序号 |
|---|---|---|---|---|---|
| 1 | 已测试的数据集数量 | 11 | SDTM0001 | _ALL_ | |
| 2 | 观测数量 | 40 | SDTM0001 | SRCDATA.AE | |
| 3 | 观测数量 | 60 | SDTM0001 | SRCDATA.DM | |
| 4 | 观测数量 | 84 | SDTM0001 | SRCDATA.EX | |
| 5 | 观测数量 | 300 | SDTM0001 | SRCDATA.LB | |
| 6 | 观测数量 | 66 | SDTM0001 | SRCDATA.SUPPQM | |
| 7 | 观测数量 | 4 | SDTM0001 | SRCDATA.TA | |
| 8 | 观测数量 | 10 | SDTM0001 | SRCDATA.TE | |
| 9 | 观测数量 | 9 | SDTM0001 | SRCDATA.TI | |
| 10 | 观测数量 | 23 | SDTM0001 | SRCDATA.TS | |
| 11 | 观测数量 | 8 | SDTM0001 | SRCDATA.TV | |
| 12 | 观测数量 | 177 | SDTM0001 | SRCDATA.XP | |
| 13 | 运行检查的耗时：0.00:03 | | SDTM0001 | CSTCHECK_ZERODDS | |
| 14 | 已测试的记录数 | 126 | SDTM0001 | WORK_CSTSRCCOLUMNMETADATA | |
| 15 | 运行检查的耗时：0.00:01 | | SDTM0001 | CSTCHECK_METASMATCH | |

以下是 validation_results 数据集中几条记录的快照：

|   | 结果 ID | 检查 ID | 结果序号 | 序号 | 源数据 | 消息 | 结果严重程度 | 结果标志 |
|---|---|---|---|---|---|---|---|---|
| 15 | CST0100 | SDTM0001 | 1 | 1 | SRCDATA.AE | | | 0 |
| 16 | CST0100 | SDTM0001 | 1 | 2 | SRCDATA.DM | | | 0 |
| 17 | CST0100 | SDTM0001 | 1 | 3 | SRCDATA.EX | | | 0 |
| 18 | CST0100 | SDTM0001 | 1 | 4 | SRCDATA.LB | | | 0 |
| 19 | CST0100 | SDTM0001 | 1 | 5 | SRCDATA.SUPPQM | | | 0 |
| 20 | CST0100 | SDTM0001 | 1 | 6 | SRCDATA.TA | | | 0 |
| 21 | CST0100 | SDTM0001 | 1 | 7 | SRCDATA.TE | | | 0 |
| 22 | CST0100 | SDTM0001 | 1 | 8 | SRCDATA.TI | | | 0 |
| 23 | CST0100 | SDTM0001 | 1 | 9 | SRCDATA.TS | | | 0 |
| 24 | CST0100 | SDTM0001 | 1 | 10 | SRCDATA.TV | | | 0 |
| 25 | CST0100 | SDTM0001 | 1 | 11 | SRCDATA.XP | | | 0 |
| 26 | SDTM0001 | SDTM0001 | 1 | 1 | [REFERENCE]TV | 描述文件中的变量 VISITIDY 不在数据集中 | 注意 | 1 |

结果标志为 0 表示检查未出现问题即运行正常。结果标志为 1 表示存在发现。
可以看到，对于记录 26，VISITIDY 变量在 XYZ123 程序标准中为 TV 数据集定义过，但该变量被允许从本地 XYZ123 研究的 SDTM 数据集中排除。

SAS 临床标准工具包将 SDTM 验证结果的格式设置留给您，这实际上是一个很好的功能。您可以获取 validation_results SAS 数据集，并通过 PROC REPORT 或任何您想使用的其他报告机制按需格式化。此外，还可以在 SAS 临床标准工具包中定义您自己的验证检查。有关如何执行此操作的信息，请参阅《SAS 临床标准工具包：用户指南》。

### SAS 临床数据集成

在第 5 章中，我们使用 SAS 临床数据集成实现了 SDTM。在同一章中，我们还导入了适用于 XYZ123 的 SAS 临床标准工具包 SDTM 标准，生成了 SDTM 数据集，并生成了 define 文件。在此，我们将使用 SAS 临床数据集成来验证在第 5 章中创建的 SDTM。幸运的是，SAS 临床数据集成提供了一个名为 CDISC-SDTM Compliance 的转换，您可以将其拖放到作业中，如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_166_0.png)

假设在第 5 章的 SAS 临床数据集成中已正确导入和设置元数据，则只需几个额外步骤即可完成此验证作业。如果右键单击 CDISC-SDTM Compliance，选择 Properties，然后单击 Data Standard 选项卡，即可选择用于验证 SDTM 数据的标准。在此，我们要选择自定义的 XYZ123 SDTM 标准：

| 名称 | 基础标准 | 基础标准版本 |
| :--- | :--- | :--- |
| CDISC SDTM V3.1.2 | CDISC-SDTM | 3.1.2 |
| XYZprogram SDTM 标准 | XYZ add CDISC-SDTM | 3.1.2 |

在 Domains 选项卡下，如需可对单个域进行子集化，如下所示：

- XYZ123
  - AE（不良事件）
  - DM（人口学信息）
  - EX（暴露）
  - LB（实验室检测结果）
  - SUPPQUAL（DM - 补充限定符）
  - SUPPAE（AE - 补充限定符）
  - TE（试验元素）
  - TI（试验入选/排除标准）
  - TS（试验摘要）
  - TV（试验访视）
  - VS（生命体征）

Checks 选项卡允许您子集化或添加来自 SAS、WebSDM 或 OpenCDISC 的任何所需 SDTM 检查。该屏幕如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_168_0.png)

在 Reports 选项卡下，您需要指定 SDTM 验证报告的保存位置。您可以指定按域或按验证检查接收验证报告。该屏幕如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_169_0.png)

现在您可以运行作业并查看 SDTM 验证结果。如果查看域合规性报告中的某一页，可能会看到如下内容：

### SAS 临床标准工具包 1.3
### XYZ 3.1.2 验证
### 过程结果表：DM

| 检查 ID | 检查 ID | 序号 | 源数据 | 结果 ID | 消息 | 严重程度 | 是否检测到问题 | 实际值 | 键 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SDTM0223 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0230 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0221 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0202 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0203 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0101 | 1 | 1 | stdm.DM | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0100 | 1 | 1 | stdm.DM | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0201 | 1 | 1 | stdm.DM | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0202 | 1 | 1 | stdm.DM | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0203 | 1 | 1 | stdm.DM | CSTMT00 | 源数据中未检测到错误 | 信息 | 否 | | |
| SDTM0203 | 1 | 1 | stdm.DM | CSTMT020 | 字符列值未更新 | 注意 | 是 | ARM=Placebo | STUDYID=XYZ123, USUBJID=001... |
| SDTM0203 | 1 | 2 | stdm.DM | CSTMT020 | 字符列值未更新 | 注意 | 是 | ARM=Armadillo HC 20 MG | USUBJID=001... |
| SDTM0203 | 1 | 3 | stdm.DM | CSTMT020 | 字符列值未更新 | 注意 | 是 | ARM=Armadillo HC 10 MG | USUBJID=001... |
| SDTM0203 | 1 | 4 | stdm.DM | CSTMT020 | 字符列值未更新 | 注意 | 是 | ARM=Placebo | STUDYID=XYZ123... |
| SDTM0203 | 1 | 5 | stdm.DM | CSTMT020 | 字符列值未更新 | 注意 | 是 | ARM=Armadillo HC 20 MG | STUDYID=XYZ123... |
| SDTM0203 | 1 | 6 | stdm.DM | CSTMT020 | 字符列值未更新 | 注意 | 是 | ARM=Placebo | STUDYID=XYZ123... |
| SDTM0203 | 1 | 7 | stdm.DM | CSTMT020 | 字符列值未更新 | 注意 | 是 | ARM=Armadillo HC 20 MG | USUBJID=001... |



### OpenCDISC Validator

在此示例中，SAS Clinical Data Integration 充当 SAS Clinical Standards Toolkit 的前端图形用户界面。另请注意，对于 SDTM 检查 SDTM0203，DM 中的 ARM 变量采用大小写混合。这没问题，这就是为什么它仅列为信息项。3.1.2 版的 SDTM 实施指南在第 4.1.2.4 节中建议文本以大写形式呈现，尽管这不是强制性的。

由于可用检查的数量很大，且其中许多属于信息项，因此明智的做法是根据您组织认为重要的内容对检查进行子集化。否则，SAS Clinical Data Integration 通过 SAS Clinical Standards Toolkit 生成的验证报告可能会过于庞大。

OpenCDISC Validator 是一款免费的基于 Java 的工具，最早于 2008 年通过网站 www.opencdisc.org 提供。与当时的其他工具相比，它具有许多优势，因此迅速成为制药行业广泛使用的资源。首先，它安装简便。对于计算机写入（Write）权限受限的用户，它甚至可以安装在拇指驱动器（U盘）上并运行。由于它是免费的，因此获取和安装也非常容易，因为无需事先采购许可证。最初，OpenCDISC Validator 的功能专注于执行、汇总和报告 FDA 于 2008 年首次公开提供的合规性检查草案：(http://www.fda.gov/downloads/ForIndustry/DataStandards/StudyDataStandards/UCM190628.pdf)。

该工具还支持基于正在进行合规性检查的数据集创建 define.xml 文件。然而，如前几章所讨论，这种方法存在一些局限性。该工具还可以从 define.xml 文件读取元数据，并对待检查数据与相应的 define.xml 元数据之间进行检查。这种方法最适于确保数据与规范相符。

2010 年，ADaM 实施指南最终版本 1.0 发布后，OpenCDISC Validator 经过修改，增加了 ADaM 合规性检查。有关此功能的更多信息，请参阅第 9 章。SEND 数据的合规性检查是该工具支持的第三个标准。随 OpenCDISC Validator 提供的配置文件会定期更新，以跟上这些不断发展的标准及其解释的步伐。

OpenCDISC Validator 这种有限但专注的功能主要促成了其受欢迎程度。它安装简便、易于使用，并提供组织良好、易于理解的摘要报告。

易用性促使 FDA 将 OpenCDISC Validator 采用为其验证工具，用于验证作为示例 eCTD 一部分提交的示例数据（http://www.fda.gov/Drugs/DevelopmentApprovalProcess/FormsSubmissionRequirements/ElectronicSubmissions/ucm174459.htm），以及在 CDISC 数据作为 NDA 或 BLA 提交一部分提供时进行的验证过程。此外，该工具的企业版现已可用，并在 FDA 内部使用。

以下小节演示了如何安装和使用 OpenCDISC Validator，使用的是在前几章中创建的 SDTM 数据。

### 安装 OpenCDISC Validator

与 OpenCDISC Validator 工具本身一样，OpenCDISC 网站也易于使用和导航。它主要致力于帮助您下载和安装该工具。由于该工具是一个相当简单的 Java 应用程序，安装它只需将下载的 .zip 文件中的文件解压缩到您选择的位置即可。请注意，如果您在 Windows 计算机上没有管理员权限且无法将文件解压缩到 Program Files 目录，则几乎任何您拥有写入（Write）权限的目录都可以作为解压缩文件的目标位置。

将文件解压缩到目标目录后，有一个 DOS 批处理文件需要运行，以检查计算机上是否已安装合适的 Java 版本。如果您已安装 SAS，那么一切就绪。许多 SAS 安装包包含 Java，尽管如果在 64 位计算机上运行所有内容或使用过时的 Java 运行时环境版本，可能会出现潜在问题。要检查是否运行了正确的 Java 版本，只需双击 check-java.bat 文件即可。如果看到类似于以下屏幕所示的消息，则即可开始使用 OpenCDISC Validator。

![](img/0b98b043edf642004ee0a0c6df35e2b6_171_0.png)

### 运行 OpenCDISC Validator（图形用户界面）

在计算机上运行正确的 Java 版本后，可以通过双击 client.bat 文件开始使用 OpenCDISC Validator，应用程序将启动。您将看到验证数据或生成 define.xml 文件的选项。如果验证数据，需要选择要验证的标准——可以是 SDTM、ADaM、SEND、Define.XML 或其他用户定义的标准。一些标准附带多个配置文件，因为支持多个标准版本。

源数据的格式必须是开放标准——选项是 SAS 传输文件或某种分隔格式，例如逗号分隔文件 (CSV)。（如果您习惯将 SDTM 数据保留为本机 SAS 数据集，请参阅第 11 章，了解如何轻松将数据转换为 SAS 传输文件。）只要所有源数据集都在同一目录中，就可以一次性选择它们。只需单击 Browse 并选择所有适用文件。如果 define.xml 文件已存在，也可以选择它，以便在 define.xml 元数据与实际研究数据之间进行额外的交叉检查。

运行 OpenCDISC Validator GUI 时，包含验证结果的输出文件格式选项是让工具生成 Microsoft Excel 97-2003 文件或 .csv 文件。除了 Excel 之外，许多常见的电子表格程序都可以用来读取 Excel 文件结果。选择输出格式时需要考虑的一点是，Excel 在 32 位计算机上每个工作表的行数有限制（允许 65,536 行）。因此，如果在非常大的数据上运行该工具且 CDISC 合规性可能较低，.csv 输出格式可能是更好的选择。

在以下示例屏幕截图中，第 3 章中首次创建的 SDTM 数据已选中用于评估，其他早期章节中创建的 define.xml 文件也已选中。设置好所有输入后，即可单击 Start 按钮启动验证过程。

![](img/0b98b043edf642004ee0a0c6df35e2b6_172_0.png)

### 评估报告文件和报告结果

以下屏幕截图显示了 Excel 报告的示例。Excel 报告中有四个选项卡（或工作表）：数据集摘要、问题摘要、详细信息和规则。数据集摘要以快速的快照视图提供每个数据集的信息。每个已处理的数据集都列在单独的行中，包含数据集标签、SDTM 类、文件名以及与该域相关的记录数、警告数和信息数（信息性消息）的列。

| 名称 | 标签 | 类别 | 源 | 记录数 | 错误数 | 警告数 | 信息数 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AE | 不良事件 | 事件 | ae.xpt | 40 | 0 | 0 | 1 |
| DM | 人口学 | 特殊用途 | dm.xpt | 60 | 0 | 56 | 4 |
| LB | 实验室结果 | 发现 | lb.xpt | 56 | 0 | 0 | 1 |
| LB | 实验室测试 | 发现 | lb.xpt | 300 | 0 | 120 | 2 |
| SUPPQM | SUPPQM | 特殊用途 | suppqm.xpt | 66 | 0 | 0 | 0 |
| TA | 试验分组 | 试验设计 | ta.xpt | 4 | 0 | 0 | 0 |
| TI | 试验入选/排除标准 | 试验设计 | ti.xpt | 3 | 0 | 0 | 0 |
| TI | 试验入选/排除标准 | 试验设计 | ti.xpt | 9 | 0 | 0 | 0 |
| TS | 试验摘要 | 试验设计 | ts.xpt | 23 | 0 | 2 | 0 |
| TV | 试验访视 | 试验设计 | tv.xpt | 2 | 0 | 0 | 0 |
| XP | XP | 发现 | xp.xpt | 177 | 0 | 1 | 1 |
| 总计 | | | | 774 | 0 | 179 | 9 |

| 名称 | 标签 | 类别 | 原因 | 错误数 | 警告数 | 信息数 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 总计 | | | | 0 | 3 | 0 |
| 总计（合计） | | | | 774 | 0 | 179 | 9 |

以下屏幕截图显示了问题摘要的示例。此工作表列出了发现的所有错误，并提供每个错误的计数（请注意，在此报告中未列出任何错误，因为它们已被更正）。错误是最严重的问题。提供了错误的简短描述，同时也提供了指向 RuleID 的链接。每个 RuleID 都列在 Rules 工作表中，因此单击链接将带您到该工作表，其中提供了规则的完整详细信息。这些规则是使用启动屏幕上指定的配置文件定义的，在此示例中，该文件是 config-sdtm-3-1-2.xml 文件。列出所有错误后，将计算错误总数。





![](img/0b98b043edf642004ee0a0c6df35e2b6_174_0.png)

在错误之后，会提供所有警告的列表。警告被认为严重性较低，但应予以评估，以便确定它们是否是需要某种修复的问题。与错误摘要的处理方式一样，在警告列表的末尾会显示警告总数。

列出警告后，还会提供其他信息。这通常会列出由于缺乏数据而无法进行的检查。

下一个工作表名为 Details，如下一个屏幕截图所示。在这里，您可以找到每个错误、警告和其他类型信息的详细信息。这些结果按域列出，并提供记录号、受影响的变量、相关值、规则 ID（带有指向规则的链接）、消息、规则类别（Format、Limit、Metadata、Presence、System 或 Terminology）以及结果类型（Error、Warning 或 Information）的信息。如果您选择以 CSV 格式生成报告，则生成的 CSV 报告文件中仅提供 Excel 报告中 Details 工作表所见的信息。

![](img/0b98b043edf642004ee0a0c6df35e2b6_175_0.png)

最后一个工作表名为 Rules，包含每个 RuleID 的列表。Issues Summary 和 Details 工作表中每个规则 ID 的链接都将带您到此工作表：

![](img/0b98b043edf642004ee0a0c6df35e2b6_175_1.png)

有时，某些结果（例如警告，但在某些情况下也包括错误）可能与您的特定数据集不相关，或者可能与您（或您所在组织）对标准的解释不相关。如果是这种情况，您可以选择：
- 忽略结果，并可能维护某种形式的文档，说明哪些结果需要关注，哪些不需要（例如，通过向电子表格添加一列此类信息）
- 修改或停用规则。

在许多情况下，前一种选项是首选，但在其他情况下，例如可能涉及尚未反映在配置文件中的标准更改或对规则本身的更改，后一种选项可能是首选路径。下一节将解释如何对配置文件和相关数据进行更改。在此之前，让我们先评估电子表格中的一些结果，以便更好地了解该工具的底层原理。

我们报告中生成的许多警告都与 DM 数据中某些受试者的某些发现域缺少基线数据有关。对于 LB 数据，这可以被视为一个有效问题。但请考虑延长试验等情况，其中可能并非如此。在延长试验中，研究的目的是收集最初在原始试验中接受治疗的受试者的长期随访信息。在这种情况下，像 LB 这样的发现域可能不包含任何 LBBLFL='Y' 的记录，因为基线结果被认为来自原始试验。因此，您可能希望完全停用此检查，因为它与延长试验无关。

用户可能遇到的一组常见警告是与术语相关的警告。保持与最新受控术语同步很重要，但并不总是切实可行。在验证 SDTM 数据时指定 define.xml 文件时，将使用 define 文件中指定的术语来检查数据中的值。但是，当未指定此类文件时，OpenCDISC 将使用 configdata 目录中名为 SDTM Terminology.txt 的文件进行检查。这是由国家癌症研究所 (NCI) 维护的数据的制表符分隔版本，地址为 http://evs.nci.nih.gov/ftp1/CDISC/SDTM/。NCI 的这些文件更新频率相当高。因此，在未使用 define 文件执行验证检查时，您需要确保 OpenCDISC Validator 使用的受控术语数据与用于您的数据的受控术语相匹配。

### 修改配置文件

OpenCDISC Validator 用于执行验证检查的配置文件是位于 config 目录中的 XML 文件。由于样式表已包含在安装中，这些文件应可在 Web 浏览器中查看，如下一个屏幕截图所示。您还可以在 OpenCDISC 主页上查看合规性检查存储库：(http://www.opencdisc.org/projects/validator/cdisc-validation-rules-repository)。

![](img/0b98b043edf642004ee0a0c6df35e2b6_177_0.png)

在审查合规性检查结果时，您可能会遇到出于某种原因不适用于您的数据或不希望实施的检查。作为在验证报告中执行并呈现这些检查的替代方案，您可以在 XML 配置文件中识别它们，并将其注释掉或将其活动状态设置为 **否**。（有关使用 ADaM 数据演示此操作，请参见第 9 章。）请注意，这无法通过 Web 浏览器完成，因为 Web 浏览器仅允许您查看文件。您首先需要在文本编辑器或 XML 编辑器中打开文件。然后按 ID 搜索检查并进行相应修改。您应考虑将验证文件保存为不同的名称，以免覆盖原始文件。如果新文件保存在同一 config 目录中，则它应出现在配置文件的下拉列表中。

添加新的合规性检查也是一种选择，尽管编写新检查所涉及的语法和逻辑并非易事。验证规则语法的概述可在线查找：http://www.opendisc.org/projects/validator/opencdisc-validation-framework。例如，假设我们要向 DM 域添加 SDTM Amendment 1 变量之一 RFXSTDTC，它表示首次研究治疗暴露的时间。我们首先需要将此变量添加到 DM 变量列表中。为了避免重新编号所有现有变量，该变量将添加到配置文件中最后一个 DM 变量 DM.DMDY 之后，如下面的代码所示：

```
<ItemRef ItemOID="DM.DMDY" OrderNumber="24" Mandatory="No" Role="Timing"
val:Core="Permissible"/>
<ItemRef ItemOID="DM.RFSTDTC" OrderNumber="25" Mandatory="No"
Role="Record Qualifier" val:Core="Expected"/>
```

接下来，我们要为该变量定义标签。由于它与 RFSTDTC 类似，我们将在其后插入：

```
<ItemDef OID="DM.RFSTDTC" Name="RFSTDTC" DataType="datetime"
def:Label="Subject Reference Start Date/Time"/>
<ItemDef OID="DM.RFXSTDTC" Name="RFXSTDTC" DataType="datetime"
def:Label="Date of Time of First Study Treatment Exposure"/>
```

最后，我们将添加一个与 RFSTDTC 检查类似的检查。此检查的 ID 将紧随列表中最后一个检查（SD0096）之后：

```
<val:Required ID="SD0087" Variable="RFSTDTC" When="@ARMCD @ne 'SCRNFAIL'"
and @ARMCD @ne 'NOTASSGN', Message="RFSTDTC cannot be null for
randomized subject" Description="Subject Reference Start Date/Time
(RFSTDTC) is required for all randomized subjects, those where Planned Arm
Code (ARMCD) is not equal to 'SCRNFAIL' or 'NOTASSGN',"
Category="Consistency" Type="Warning"/>
```

```
<val:Required ID="SD0096" Variable="RFXSTDTC" When="EXSTDTC != '.'"
Message="RFXSTDTC cannot be null for subjects who received study drug"
Description="Subject First Study Drug Exposure Date/Time (RFXSTDTC) is
required for all subjects who received protocol-specified treatment or
therapy." Category="Consistency" Type="Warning"/>
```

如果编写自己的合规性检查任务看起来太艰巨，请考虑通过 OpenCDISC.org Web 论坛与 OpenCDISC 开发人员沟通，以获取有关如何最好地创建自己的检查或让开发人员考虑将新检查用于一般分发的更多详细信息。

### 在命令行模式下运行 OpenCDISC Validator

OpenCDISC Validator 的一个鲜为人知的功能是能够在命令行模式下运行它。在命令行模式下，验证结果可用第三种输出选项——XML。有关此功能的简要说明可在以下网址找到：http://www.opencdisc.org/projects/validator/using-opencdisc-validator。

对于 SAS 程序员来说，通过命令行使用该工具的一个可能更好的理由是，它提供了将其作为批处理过程一部分运行的功能。在演示此功能之前，让我们先了解如何在 Windows 环境中从命令行运行该工具。





要开始，请打开命令提示符窗口。从该窗口中，导航到安装（或解压）OpenCDISC Validator 文件的文件夹。然后进入下一级的 lib 目录。一个好的起点是使用 -help 选项。要查看此内容，请输入以下命令：

```
>java -jar validator-cli-1.2.1.jar -help
```

生成的输出如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_179_0.png)

请注意，作为先导航到解压 OpenCDISC 文件的 lib 子目录的替代方案，您可以提供指向 validator-cli-1.2.1.jar 文件位置的部分或完整路径。还请注意，此文件名是特定于版本的。

如果不使用验证器来构建 define.xml 文件，则 -source、-config 和 -report 参数为必需参数。

现在让我们来看看验证一个目录中包含的一组 3.1.2 版 SDTM 传输文件所需的每个选项。表 8.1 对这些选项进行了汇总。

表 8.1：OpenCDISC 验证器命令行参数

| 选项名称 | 选项值 | 用途 |
|---|---|---|
| -source= | "[SDTM-files-path]*.xpt" | 提供要验证的数据集的位置。星号 (*) 用作通配符，以验证目录中的所有文件。 |
| -config= | "[config-file-path]\config-sdtm-3.1.2.xml" | 提供 XML 配置文件的路径。除非自定义文件存储在其他位置，否则这通常是安装或解压验证器的 config 子目录中的位置。 |
| -config:define= | "[SDTM-files-path]define.xml" | 始终最好根据元数据验证数据集。此选项指定 define.xml 文件的位置（通常与 SDTM 数据集位于同一目录中）。 |
| -report= | "[report-file-path]\sdtm-validation-report-[Date:Time].XLS" | 指定输出 Excel 文件的位置和名称。按惯例，可以将创建日期和时间附加到文件名。 |
| -report:overwrite= | "yes" | 将日期和时间附加到文件名末尾时，可能不需要此选项。否则，不会创建新文件。 |

将这些选项组合在一起，您可以像通过图形用户界面（GUI）一样运行 OpenCDISC 验证器。但是，输入所有这些命令和文件路径总是容易出错。使用命令行界面的优势在于，您不需要每次提交作业时都亲自输入命令，而是可以将它们输入到 SAS 程序中，并让 SAS 程序通过 X 命令提交作业。X 命令允许在 SAS 程序执行期间执行操作系统命令。在 Windows 环境中，这是通过命令提示符或 DOS 窗口完成的。这些操作系统命令可以在 SAS 继续运行时并发运行（当 NOXSYNC 选项处于活动状态），也可以按顺序运行，即 SAS 等待命令提示符窗口先退出（当 XSYNC 选项处于活动状态）。

以下代码是此实现模式的演示：

```
** Run the OpenCDISC Validator in batch mode;
** set the appropriate system options;
options symbolgen xsync noxwait ;
** specify the path and the file for running the validator in command-line mode;
%let opencdiscpath=c:\software\opencdisc-validator;
%let validatorjar=lib\validator-cli-1.2.1.jar;
** specify the location of the data sets to be validated. ;
%let sources=c:\users\chris\cdisc-sas-book\data\sdtm\;

** specify the file to be validated;
** for all files in a directory use the * wildcard;
%let files=*.xpt;

** specify the config file path;
%let config=&opencdiscpath\config\config-sdtm-3.1.2.xml;

** specify the output report path;
%let reportpath=&sources;

** specify the name of the validation report;
** append the file name with the date and time;
%let reportfile=sdtm-validation-report-
&sysdate..%sysfunc(tranwrd(&systime, :, .)).xls;

** run the report;
x java -jar "&opencdiscpath\validator.jar" -source="&sources\&files" -
config="&config" -define="&sources\define.xml" -report="&reportpath\&reportfile" -
report:overwrite="yes" ;
```

- 1. 当 XSYNC 选项处于活动状态时，SAS 会在命令执行完毕后才返回到 SAS 命令。当 NOXWAIT 处于活动状态时，不需要输入 EXIT 命令即可将控制权返回给 SAS。

- 2. OpenCDISC 命令行允许使用通配符来评估目录中的所有文件。或者，可以输入单个文件。您可以创建一个宏，以便循环处理由分隔符分隔的文件列表。

- 3. 命令行的另一个优势是能够指定报告文件的名称。但是，此处的代码保留了 GUI 的惯例，即将日期和时间附加到文件名。

- 4. 最后，所有选项都组合到一个 X 命令中。请注意 config:define 选项的使用，其中假设 define.xml 文件与数据集本身位于同一目录中。这可以通过为 define 文件的位置添加一个额外的宏变量来轻松更改。

对于任何有 SDTM 验证流程经验的人来说，这种方法的优势都相当明显。验证过程很少是简单的一步或两步的方法，即运行报告、解决问题，然后再次运行报告以显示问题已消失。通常这更多是一个迭代过程，需要逐步解决问题。考虑到这一点，本示例的优势就更加明显。与其在每次迭代时手动验证，不如将验证作为迭代过程的一部分自动完成。因此，编写和保存 SAS 程序的相同理由可以应用到通过 OpenCDISC 进行的验证过程中。

将本示例中使用的代码版本针对您的特定项目进行定制后，可以进一步将其推广到任何项目。无论您可能有什么内部流程来设置新研究并（推测）在集中位置指定数据库和文件路径，都可以轻松地应用到代码中。

### 章节摘要

现在，有多种选项可供致力于确保其数据符合发布标准的 CDISC 实施人员使用。本章介绍的选项包括随 SAS Clinical Data Standards Toolkit 和 SAS Clinical Data Integration 提供的工具，以及一个开源工具，即 OpenCDISC 验证器。由于标准在变化、验证规则在变化，并且越来越认识到并非所有规则都适用于所有情况，因此所选工具需要足够灵活，以允许用户进行自定义或获取更新。它还应该易于安装和实施，并且验证结果必须易于解释。在本章中，我们试图突出每一项功能，以便您可以决定哪种工具最适合用于您的特定研究、一组研究或其他情况。

## 第 9 章：验证 ADaM 数据

- ADaM 发布的验证检查 ....................................................163
- OpenCDISC 验证器 ............................................................................164
- 作为宏运行 OpenCDISC 验证器 ........................................165
- 可追溯性检查....................................................................................167
- 章节摘要 ........................................................................................170

本章重点介绍如何验证您的 ADaM 数据。同样，之所以说“验证”，主要是指合规性检查的概念。ADaM 验证子团队已发布一份包含 180 多项验证（或合规性）检查的列表，这些检查可被视为 ADaM 批准的“官方”检查。OpenCDISC 验证器还运行来自 OpenCDISC 的其他 ADaM 检查。这些检查不一定与 ADaM 团队发布的检查集完全相同，尽管存在一些重叠。

本章的最后一部分“可追溯性检查”介绍了一个可用于运行不同类型验证的宏。它检查 AVAL 值与可通过使用 –SEQ 变量或 SRC–– 变量（如果包含在您的 ADaM 数据中）追溯的源记录之间的一致性。

### ADaM 发布的验证检查

ADaM IG 1.0 版发布后不久，ADaM 验证子团队被指派创建一份 ADaM 合规性检查列表。为避免 SDTM 合规性检查的问题——即许多不同组织发布了许多不同的检查集——ADaM 团队认为，最好先由最了解标准的个人群体（即 ADaM 团队成员）发布检查。他们于 2010 年 6 月 9 日发布了检查的第一个草稿，并在同年 9 月最终确定了这些检查。这些检查可从 www.cdisc.org/adam 下载。

在 ADaM 团队开发他们自己的检查的同时，OpenCDISC 的开发人员也在开发一套可以在 OpenCDISC 验证器中运行的检查，就像 SDTM 检查一样。已经做出了一些努力，将这两套检查协调为一套。





### OpenCDISC 验证器

如第 8 章所述，OpenCDISC Validator 也可用于运行 ADaM 验证检查。执行此操作的过程与运行 SDTM 检查的过程相同。打开工具，选择您的标准、源数据、配置文件；然后单击 Start。该工具版本 1.2 是第一个预打包 ADaM 配置文件的版本。

![](img/0b98b043edf642004ee0a0c6df35e2b6_184_0.png)

虽然它可以用于为 ADaM 数据生成 define.xml 文件，但本章不介绍该功能。如本书中一贯建议的，define 文件最好从元数据而非数据中派生。此外，如第 6 章所示，存在一些 ADaM 特定的元数据元素，这些元素在实际 ADaM 数据中未体现。因此，它们无法添加到仅由 ADaM 数据集生成的 define 文件中。

正如运行 ADaM 检查的过程与运行 SDTM 检查的过程相同一样，ADaM 验证报告也与 SDTM 验证报告近乎相同。以下屏幕截图显示了在第 7 章创建的 ADaM 数据上运行的 ADaM 验证中的数据集摘要。这是使用 OpenCDISC 发布的原始 ADaM 配置文件完成的，该配置文件是在规则与 ADaM 验证子团队概述的验证规则保持一致之前发布的。因此，报告中存在一些并非真正问题的问题被报告出来。

以下屏幕截图所示的问题摘要提供了发现的问题概览。有关每个发现（错误、警告和信息）的更多信息，请参阅详细信息工作表（未显示）。问题摘要工作表显示了两个错误，涉及 TRTSDT 和 TRTEDT 不存在，尽管 TRTxxP 存在。如果研究中每个受试者有多个治疗组分配，这将是一个很好的观点，但通常只有一个，在这种情况下，TRTSDT 和 TRTEDT 变量足以识别治疗周期。ADaM IG 支持这种方法，该指南指出，TRTSDT 和 TRTEDT 仅在同一受试者接受多种治疗的研究设计中（例如交叉设计）才是必需的。

![](img/0b98b043edf642004ee0a0c6df35e2b6_185_0.png)

如第 8 章中 SDTM OpenCDISC 验证所示，您可以通过编辑 XML 配置文件来停用某些规则。对于 RuleID AD0078 和 AD0079（对于所使用的配置文件版本，这些规则涉及 TRTSDT 和 TRTEDT 变量的缺失），这是首选方法。要停用规则，您只需先在配置文件中找到这些规则，如下所示：

```
<val:ValidationRuleRef RuleID="AD0078" Target="Metadata" Active="Yes"/>
<val:ValidationRuleRef RuleID="AD0079" Target="Metadata" Active="Yes"/>
```

然后，您将其停用，如下所示：

```
<val:ValidationRuleRef RuleID="AD0078" Target="Metadata" Active="No"/>
<val:ValidationRuleRef RuleID="AD0079" Target="Metadata" Active="No"/>
```

### 以宏方式运行 OpenCDISC Validator

在第 8 章中，您学习了如何从命令行运行 OpenCDISC 验证器。在此，我们介绍了一个可以进一步简化此功能的宏。

```
** Run the OpenCDISC Validator in batch mode;
%macro run_opendisc(sources,
    opendiscpath=c:\software\opencdisc-validator\v1-3,
    validatorjar=lib\validator-cli-1.1.3.jar,
    files=*.xpt,
    config=config-adam-1.0.xml,
    define=Y
    );

** set the appropriate system options;
options symbolgen xsync noxwait ;
%let config=opendiscpath\config\config;

** specify the output report path;
%let reportpath=&sources;

** specify the name(s) of the validation report;
%if %index(%upcase(&config),SDTM)>0 %then
%let reportfile=sdtm-validation-report-&sysdate.T%sysfunc
(%sysfunc(%sysfunc(&systime,,))).xls;
%else %if %index(%upcase(&config),ADAM)>0 %then
%let reportfile=adam-validation-report-
&sysdate.T%sysfunc(tranwrd(&systime,:,-)).xls;
%else %let reportfile=opendisc-validation-report-
&sysdate.T%sysfunc(tranwrd(&systime,:,-)).xls;
;

%if %define=Y or %define=y or %define=1 %then
%let config_define=%str(-config:define="&sources\define.xml");
%else
%let config_define= ;
;

%put submitting command: ;
%put java -jar "opendiscpath\validatorjar" -
source="&sources\files" -config="&config"
config=define report="&reportpath\&reportfile"
report:overwrite="yes" ;

* run the report; 3
x java -jar "opendiscpath\validatorjar" -source="&sources\&files" -
config="&config" &config_define -report="&reportpath\&reportfile" -
report:overwrite="yes" ;

%mend run_opendisc;
```

- 1. SOURCES 参数是唯一必须指定的参数。它应表示包含待评估数据集的目录路径。OPENDISC PATH 和 VALIDATORJAR 参数只需指定一次，以反映您特定安装的位置。对于典型的宏调用，这些参数可以保持不变。FILES 参数默认选择目录中的所有 .xpt 文件（通过 * 通配符），CONFIG 参数可以设置为默认使用特定于 SDTM、ADaM、DEFINE 或 SEND 数据的配置文件。此处默认为 ADaM IG 版本 1.0 的配置文件。最后，DEFINE 参数应指定目录是否包含 define.xml 文件，如果包含，是否应将其用于与数据进行交叉验证。Y、y 或 1 的值均被视为肯定。其他任何值都会导致 define 文件（如果存在）不被考虑用于验证。

- 2. 验证报告的文件名在此指定。如果指定的配置文件包含 SDTM（转换为大写后），则生成的文件带有前缀 sdtm-validation-report。如果包含 ADaM（转换为大写后），则生成的文件带有前缀 adam-validation-report。否则，前缀为 opendisc-validation-report。在所有情况下，文件都包含由报告生成的日期和时间组成的后缀。

- 3. 在一些难以阅读的宏代码之后，X 命令已准备好运行并提交运行 OpenCDISC Validator 所需的命令行命令。

在设置正确后，我们现在可以直接从 SAS 程序轻松在 ADaM 数据上运行 OpenCDISC Validator 报告。以下代码是对 %run_opendisc 宏的示例调用：

```
%run_opendisc(sources=c:\projects\studyxyz123\data\adam-2012\xpt\, config = config-adam-1.0.xml, define=N);
```

### 可追溯性检查

上一节侧重于 ADaM 数据的合规性检查。借助 ADaM 内置的可追溯性功能，可以在 ADaM AVAL（对于 ADAE 则为 AEDECOD）与前驱数据集（即 SDTM 数据集）中的相应值之间进行自动检查。进行此类检查有助于确保您的推导及为使这些推导可追溯而提供的信息的准确性。

在前驱数据集中引用特定源记录主要有两种方式：1) 使用 SRCDOM、SRCVAR 和 SRCSEQ 变量，或 2) 使用 SDTM --SEQ 变量。以下的 %adamtrace 宏用于识别是否使用了这些方法，如果使用了，则检查给定 ADaM 数据集中的 AVAL 是否与前驱数据集中的值匹配。

如果已使用方法 1（使用 SRC-- 变量），则由 SRCVAR 标识的变量的值，在由 SRCDOM 标识的域或数据集中，以及由 SRCSEQ 标识的行或记录中，将与给定数据集的 AVAL 进行比较。

如果已使用方法 2，则源域由数据集中存在的 --SEQ 变量的前缀标识。用于比较的变量是 --STRESN 变量。因此，如果 ADLB 包含 LBSEQ，则 AVAL 的值将与 LB SDTM 域中给定受试者和指定 LBSEQ 值的 LBSTRESN 进行比较。（不过，请注意，假设存在一个带有匹配前缀的数据集。例如，如果实验室数据被拆分为单独的数据集，一个用于化学数据名为 LBC，一个用于血液学数据名为 LBH，则该宏将无法工作，因为不存在名为 LB 的数据集。）

如果 ADaM 数据集名称中包含 ADAE，则当前数据集中的源变量和分析变量均假设为 AEDECOD，并将 AEDECOD 的值相互比较。

执行此类检查的宏完整代码可在 SAS 网站作者页面（http://support.sas.com/publishing/authors/index.html）上找到。该宏只有三个参数：ADAMLIB、SRCLIB 和 DATASETS。ADAMLIB 参数应为一组 ADaM 数据集（或至少一个 ADaM 数据集）的库名引用。它仅适用于本机 SAS 数据集，而不适用于 SAS 传输文件（关于如何在两种格式之间轻松转换的建议可在第 11 章中找到）。同样，SRCLIB 参数应引用一组源数据集（通常是 SDTM 数据集）的库名引用。这两个参数是必需的。最后一个参数 DATASETS 是可选的。如果留空，则将检查 ADAMLIB 中的每个数据集，以确定其是否包含可追溯性变量，如果是，则执行可追溯性检查。或者，您可以指定一个或多个数据集（用管道符或 ' 字符分隔），则仅评估指定的数据集。

在库名引用为 ADAM 的给定 ADaM 库和名为 SDTM 的 SDTM 源库中，测试所有适用数据集和分析变量（AVAL 或 AEDECOD）的宏调用示例如下：

```
%adamtrace(adamlib=adam, srclib=sdtm);
```

应当指出，使用 ADaM IG 的术语，“直接前驱”数据集并不总是 SDTM 数据集。如我们示例数据所示，ADTTE 是从 ADAE 派生的，直接前驱可能是另一个 ADaM 数据集。如果是这种情况，则那些 SRCDOM 指向另一个 ADaM 数据集的特定数据集应明确包含在 DATASETS 参数中，并且 SRCLIB 参数应指向与 ADAMLIB 参数相同的库。以下示例宏调用说明了这一点：

```
%adamtrace(adamlib=adam, srclib=adam, datasets=ADTTE);
```

同样，您随后必须小心，不要在 DATASETS 参数留空且 SRCLIB 参数指向 SDTM 库的情况下再次运行宏。这将导致检查所有 ADaM 数据集，包括那些引用另一个 ADaM 数据集的 via



SRCDOM，反过来，如果引用的 ADaM 数据在 SDTM 库中不存在，则会导致错误。因此，在我们的示例中，第二个宏调用将如下所示：

```
%adamtrace(adamlib=adam, srclib=sdtm, datasets=ADAE|ADEF);
```

由于 ADSL 没有所需的可追溯性变量，因此未列出。

使用第 7 章中创建的 ADaM 数据的略有修改版本，%adamtrace 宏的结果（来自其创建的 SAS 数据集）将显示在以下屏幕截图中。故意添加了一个错误，以便有结果可查（不过，应当指出，在本书数据集最初开发时，该宏在识别非意外错误方面证明非常有帮助）。

![](img/0b98b043edf642004ee0a0c6df35e2b6_189_0.png)

如您所见，结果相当直观。包含以下信息的列有：

- 唯一受试者 ID (USUBJID)
- 适用的序列变量（注意每个唯一序列变量都会添加一列）
- 分析变量 (AEDECOD 和 AVAL)
- 源变量
- 源域 (SRCDOM)
- 指示记录是否存在于源数据或 ADaM 数据中的指标
- 发现的问题类型代码 (PROBTYPE)
- 问题描述 (PROBLEM)

请注意，对于 AE 数据，分析变量也是源变量。为了区分两者，源数据 (AE) 中的 AEDECOD 已重命名为 AAEDecod。

仅指出两种类型的问题。PROBTYPE 的代码列表和 PROBLEM 的相应值如下：

- 1 = 在源数据中未找到 ADaM 记录
- 2 = ADaM 分析变量与源数据不匹配

真正问题所在往往需要一些侦探工作。使用该宏的经验表明，为数据添加可追溯性不仅仅是增加负担。与 %adamtrace 宏等自动化工具配合使用，检查源值可以帮助发现代码中的问题。

### 章节摘要

与 SDTM 验证相比，目前用于 ADaM 验证的工具较少。不过，OpenCDISC Validator 用于 ADaM 验证与用于 SDTM 验证一样易于使用。与任何工具一样，标准更新发布与配置文件更新以反映这些更新标准之间通常存在滞后。学习如何适应和调整不断发展的标准，对验证过程的重要性不亚于实施过程中的其他部分。

ADaM 验证过程特有的一部分是检查 ADaM 数据中提供的可追溯性的准确性。为此任务，介绍了 %adamtrace 宏并演示了其用法。

## 第 10 章：CDISC 数据审查与分析

| 章节 | 页码 |
|---------|------|
| 使用 JMP Clinical 进行安全性评估 | 172 |
| JMP Clinical 入门 | 172 |
| 安全性分析 | 176 |
| 患者档案 | 180 |
| 自定义 JMP Clinical | 181 |
| 使用 ADaM 数据集，仅一 PROC 之遥 | 183 |
| 章节摘要 | 185 |

如本书第一章所述，从适应 CDISC 标准中获益最大的是临床试验数据的真正用户——即那些最深入参与评估医疗产品安全性和有效性，并负责评估试验结果的人。迄今为止，本书主要关注将临床试验数据转换为 CDISC 格式的过程。然而，在本章中，我们将重点介绍在评估已采用 CDISC 格式的数据时可以获得的益处。

CDISC 数据用户可以获得的三项主要益处如下：

- 1. 立即熟悉其正在使用的数据的结构和格式
- 2. 既“仅一 PROC 之遥”又可追溯至源的分析数据
- 3. 开发和使用围绕标准构建的软件工具的能力

就第一项益处而言，这对于监管审评员尤其适用，他们直到最近还不得不为每个分配给他们的新 NDA 或 BLA 提交学习全新的数据格式。第二项益处特定于 ADaM 数据。本章的部分内容介绍了如何使用 ADaM 数据快速生成分析结果的一些示例。

CDISC 数据用户的第三项益处最初是一个假设性的益处。从开发早期阶段开始，数据标准最大的承诺是能够开发软件，自动执行与临床试验数据分析和审查相关的许多常规任务。JMP Clinical 正是为实现这一承诺而开发的工具之一。本章的初始部分提供了 JMP Clinical 3.1（使用 JMP 9）的教程，并展示了 JMP Clinical 可以执行的许多任务示例。

### 使用 JMP Clinical 进行安全性评估

JMP 长期以来一直被用作数据探索工具，可以与 SAS 一起使用，也可以完全独立于 SAS 使用。它是菜单驱动的，这使得非统计程序员也能轻松学习和使用，并且它具有脚本语言，使高级用户能够编写可用于重复性任务的代码或脚本。它与 SAS 无缝集成，无需将 SAS 数据集转换为其他格式，并且允许您将 SAS 过程纳入 JMP 分析。最后，JMP 具有出色的交互式图形，既可以是菜单驱动的（因此易于生成），也可以自定义。

凭借这些特性，JMP 非常适合利用 CDISC 数据的优势进行数据探索。因此，JMP Clinical 已作为 JMP 的附加包开发。安装 JMP Clinical 后，一个名为“Clinical”的新菜单项会被添加到 JMP 菜单栏中。通过该菜单项，用户可以使用大量内置流程来评估患者人口统计学信息、生成患者档案和患者叙述、运行不良事件的常规摘要，以及使用尖端技术和图形工具对医疗产品的安全性进行探索。最重要的是，这些任务可以自动运行，因为它们依赖于 SDTM 数据（和 ADaM 的 ADSL）的存在，因此可以仅凭 JMP Clinical 仅适用于 CDISC 数据这一事实，就掌握数据的组织和结构知识。

### JMP Clinical 入门

默认情况下，打开 JMP Clinical 会进入 Clinical Starter 窗口。以下屏幕截图显示了该窗口以及 Clinical 菜单项中可用的选项。虽然其他菜单项是 JMP 的标准菜单项，但 Clinical 菜单项是 JMP Clinical 独有的。使用 JMP Clinical 时，常见的第一步是注册新研究。可以通过在 Clinical Starter 窗口中单击“从本地文件夹添加研究”按钮，然后输入研究名称以及 SDTM 和 ADaM 数据集位置的相关信息来完成。输入这些信息后，JMP 将知道在哪里查找与研究相关的所有必要数据集。下一步逻辑是选择“检查必需变量”，显示在 Clinical → 研究 下。这不是 CDISC 合规性检查。相反，它主要是检查 JMP Clinical 执行自动化任务所需的某些变量是否存在。

![](img/0b98b043edf642004ee0a0c6df35e2b6_193_0.png)

JMP Clinical 预安装了符合 CDISC 标准的研究数据。这些数据来自 20 世纪 80 年代为一种名为尼卡地平的心血管药物进行的大型临床试验，该药物随后获批用于治疗高血压。这项关键试验对超过 900 名蛛网膜下腔出血受试者进行了随机分组，其中约一半接受尼卡地平治疗，另一半接受安慰剂。在本章中，此研究用于演示 JMP Clinical 可以提供的工具，包括必需变量检查。

选择“检查必需变量”将创建以下屏幕截图中显示的窗口。从此处，您可以加载自己的必需变量 SAS 数据集，并更改进程的输出目录。对于此练习，我们使用默认值。





![](img/0b98b043edf642004ee0a0c6df35e2b6_194_0.png)

运行必需变量检查会创建三个窗口。前景中的窗口是一个日志，仅显示变量缺失或标签与预期不符的情况。在此特定情况下，VISITNUM 在 EX 中缺失，且这是窗口中唯一的结果。

三个窗口中的中间窗口（未显示）是一个 JMP 数据表，包含与第一个窗口日志结果中显示的相同信息。同样，此信息仅包含必需变量 VISITNUM 在 EX 域中缺失的结果。

![](img/0b98b043edf642004ee0a0c6df35e2b6_195_0.png)

背景中最远的窗口将每个变量检查显示为数据表中的一行，包含一系列列，其中包含每个检查的信息——检查条件、被检查变量的存在情况，以及被检查变量之间标签的比较。还提供一个数据过滤窗口，以帮助按检查的特定属性过滤结果。此结果表如下所示：

![](img/0b98b043edf642004ee0a0c6df35e2b6_195_1.png)

根据必需变量检查的结果，您可能需要对 SDTM 数据进行一些修改，以充分利用 JMP Clinical。然而，在某些情况下，您可能希望修改 JMP Clinical 的要求。在后续章节中，我们将向您展示如何操作，但在此之前，我们将先演示 JMP Clinical 的一些功能。

### 安全性分析

JMP Clinical 预装了用于运行标准和前沿安全性分析的工具，其中一些将在此演示。Amit、Heiberger 和 Lane (2007) 所推崇的许多安全性数据图形显示，均可由 JMP Clinical 轻松提供。

在评估新药和生物制剂安全性时，一个常见的担忧是肝毒性。药物性肝损伤（DILI）的严重后果最早由 Hy Zimmerman 博士于 1978 年发表。他对 DILI 迹象的观察此后被非正式地称为 Hy 定律（Hy's Law）（Temple, 2001; Reuben, 2004），并成为 FDA 标题为“药物性肝损伤：上市前临床评估”的指导文件的动因。观察到胆红素（BILI）值超过正常上限（ULN）2 倍，且伴有丙氨酸氨基转移酶（ALT）或天门冬氨酸氨基转移酶（AST）等转氨酶严重升高（例如，超过 ULN 3 倍），现在是识别 Hy 定律病例或提示严重 DILI 潜在风险的典型标准。将此类标准应用于标准实验室数据（包括标准肝功能检测）时，可以以标准方式应用 Hy 定律评估。

JMP Clinical 在“临床—发现”（Clinical—Findings）菜单下提供了一个 Hy 定律筛选工具。尽管在大多数研究人群中，任何 Hy 定律的发生都值得关注，但此对话框（如同 JMP Clinical 中的许多对话框一样）使您能够在所选的一组 BY 变量上，或在可使用可选 WHERE 语句进行过滤的特定受试者子集上执行分析。例如，如果 ADSL 数据集中包含既往肝病受试者的标志，则可使用该标志将这些受试者从分析中过滤掉。默认情况下，分析在安全性人群上运行，该人群由 ADSL 中的 SAFFL 标志标识，如果不存在，则由 SUPPPDM 中的 SAFETY 标志标识（使用 SDTM 3.1.2 保留名称）。如果您单击“人群”（Population）选项卡，可以找到用于选择其他研究人群以运行分析的单选按钮。

![](img/0b98b043edf642004ee0a0c6df35e2b6_197_0.png)

在此对话框中，在 **常规**（General）选项卡下，还有一个用于调整识别 Hy 定律病例时间滞后的选项。默认情况下，符合标准的升高必须发生在同一天，才能被归类为符合标准。如果就诊间隔较长，这是合理的。但是，如果就诊更频繁（例如每天或每周），您可以通过调整滑动刻度来允许升高的肝功能检测（LFTs）之间有更长的时间滞后，从而提高检测灵敏度。

在我们的示例中，我们对整个尼卡地平研究人群运行了 Hy 定律筛选例程，未使用任何 BY 组，并采用默认的零时间滞后。此测试的结果如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_198_0.png)

在散点图矩阵中，每个相关实验室参数（AST、ALT、BILI 和碱性磷酸酶，即 ALP）的峰值除以该参数的正常上限（ULN）。然后对这些值进行对数变换（以 2 为底的对数），并为每个实验室参数对绘制图表。每个治疗组使用不同的形状（在此示例中，安慰剂受试者用三角形，尼拉帕利受试者用圆形）。如果受试者的数据符合 Hy 定律标准，则符号为蓝色，否则为红色。具体标准在散点图矩阵顶部进行了标注。

y 轴为 BILI、x 轴为 ALT 的散点图在右上角象限标注了 **Hy 定律**。该象限的水平参考线在 BILI 处为 1（即 ULN 的 2 倍），垂直参考线在 ALT 处为 1.58（即 ULN 的 3 倍）。请注意，这些参考线可以在先前所示的 Hy 定律筛选对话框的 **选项**（Options）选项卡中更改。落在该象限内的点不一定被归类为符合标准的患者，因为绘制的是每个受试者的峰值。这样一来，每个受试者在每个散点图中仅显示一次。将鼠标指针放在每个点上会显示受试者 ID。两个蓝色点（表示符合标准的尼拉帕利受试者）是每个图中的离群点。这两个受试者是 141058 和 28031。右侧窗格中的列联表显示受试者符合标准的天数。

在中间窗格中，**Hy 定律筛选**（Hy's Law Screening）选项卡旁边是一个名为 **3D 散点图**（3D Scatterplot）的选项卡，它一次显示三个实验室参数（ALT、AST 和 BILI）的结果。受试者 141058 和 28031 再次显示为离群点，这次是相对于三个 LFT 中的每一个。选择其中一个点，即可利用左侧窗格中 **操作按钮**（Action Buttons）下的选项，即 **受试者档案**（Profile Subjects）、**绘制时间趋势**（Graph Time Trends）、**受试者聚类**（Cluster Subjects）和 **应用受试者过滤器**（Apply Subject Filter）。受试者档案将在下一节中介绍。绘制时间趋势使您可以查看 LFTs 随时间的变化过程，并帮助排除（如果有）升高发生在不同时间的病例。

![](img/0b98b043edf642004ee0a0c6df35e2b6_199_0.png)

尼卡地平数据对于识别 DILI 病例尤其丰富。但是，对于其他数据集，您可能希望探索更宽松的标准，方法是更改允许的时间滞后，或降低散点图中使用的 ULN 倍数。返回 Hy 定律筛选对话框，在 Options 选项卡下，您可以修改散点图中使用的默认值，例如对数变换的类型或使用的参考线。

Hy 定律筛选例程只是 JMP Clinical 中用于安全性评估的众多工具之一。还有许多其他工具可用于评估和总结不良事件、实验室数据和人口统计学信息。与 Hy 定律筛选一样，许多其他工具也充满了自定义选项，可使您的安全性评估更贴合您正在研究的药物或临床试验。在下一节中，我们将重点介绍使用受试者档案，以便跨域检查感兴趣受试者的数据。

### 受试者档案

JMP Clinical 的关键功能之一是能够为单个患者创建受试者档案，以进行安全性评审。在您的研究 CDISC 数据已注册且必需变量检查未显示重大问题的情况下，您应该能够继续为单个患者或（如果需要）整个研究人群运行档案。

要开始，您必须选择一个受试者或一组受试者。如前一节所示，可以从 JMP Clinical 图形显示（例如 Hy 定律筛选图）中选择受试者。另一种简单的方法是打开一个数据表，并在该表中至少高亮显示一个受试者。选择至少一个受试者后，从临床入门窗口中选择 Clinical→Subject Utilities→Profile Subjects，为每个受试者生成报告。以下屏幕截图显示了前一节中识别为离群点的两名尼卡地平受试者之一（受试者 141058）的示例患者档案。

![](img/0b98b043edf642004ee0a0c6df35e2b6_200_0.png)

从一个档案中，临床医生可以查看受试者在单项研究过程中经历的所有实验室值、生命体征、心电图结果、不良事件和合用药物。人口统计学和病史等基线信息显示在右侧。许多时候，自动生成的档案无需任何修改即可传达其预期要点。但是，对于某些研究或某些受试者，可能需要进行修改和自定义，以便以更易读的方式呈现重要信息。幸运的是，JMP 提供的图形界面使用户能够以相当简单的点击或拖放方式自定义默认视图，无论是在域级别还是术语级别。这些


修改可以保存为模板，以便日后调用或作为默认的患者概况视图。鼓励用户探索这些选项，以熟悉JMP提供的众多功能。

无论是在临床试验过程中由医学监查员审阅概况，还是在NDA审评过程中由医学审评员审阅概况，临床医生可能希望在每个概况中添加关于其发现的注释。每个概况右上角面板中的**审阅状态**区域提供了添加注释的区域以及将每个概况标记为已审阅的机制。临床医生还可以选择为正在审阅其概况的受试者创建叙述。

然而，尽管我们都喜欢无纸化的想法，但现实是，忙碌的临床医生通常没有时间坐在电脑前审阅患者数据。如果是这种情况，概况可以保存为PDF文件并打印以进行纸质审阅。为此，请单击患者概况仪表板左下角附近的**创建报告**按钮。为文件命名，选择类型（**PDF**或**RTF**），调整大小，并选择是否只想要左上角列表中选定的受试者或受试者，以及是否希望将病史、审阅注释和图例添加到患者概况文档中。让概况在页面上正确适配可能需要一些试错，但希望当找到一组对某个受试者有效的设置时，这些设置可以应用于所有需要纸质报告的受试者。

### 自定义JMP Clinical

JMP Clinical是一款功能复杂的软件，具有用于数据探索和分析的高级图形和其他工具。然而，在其底层，JMP Clinical所做的大部分工作本质上是开源的SAS和JMP脚本语言（JSL）代码。因此，高级用户能够审阅JMP Clinical中运行的例程背后的代码，以了解这些例程的工作原理。我们强调，这仅适用于高级用户。如果进行更改的人不完全了解所做操作的影响，对JMP Clinical代码进行更改可能导致整个例程无法正常工作。

作为通过修改源代码来自定义JMP Clinical例程的示例，请考虑一种未捕获病史术语严重程度的研究。这并非罕见情况。在许多研究中，尤其是较早的研究，病史是作为预定义体系下的自由文本捕获的，不涉及编码。因此，MHDECOD和MHBODSYS是MH域中的允许变量，而AEDECOD和AEBODSYS在AE域中分别是必需或预期的变量。

对没有MHDECOD和MHBODSYS的研究运行必需变量检查会显示这些是必需变量。然而，对于MHDECOD，必需变量结果表指出，如果MHDECOD不可用，则使用MHTERM。取决于您的JMP Clinical版本，这可能无法按计划工作。如果MHDECOD变量不存在于数据集中，则患者概况例程可能无法运行完成。

对于JMP 9，创建概况的代码位于[SASHome]\JMP9\Clinical\JSLFiles。

[SASHome]是安装SAS的父目录。查看JSLFiles目录会发现许多用于JMP Clinical例程的jsl文件。名为Patient Profiler Generator.JSL的文件主要用于创建患者概况。使用文本编辑器打开此文件会揭示患者概况例程背后的原理。搜索MHDECOD，您应该会找到以下代码片段：

```
data mh;
   set &in_mh.(keep=
      %if &stdv_mh %then MHSTDY;
      %if &endy_mh %then MHENDY;
      %if &dur_mh %then MHDUR;
      %if &cat_mh %then MHCAT;
      %if &scat_mh %then MHSCAT;
      MHDECOD MHTERM MHTDTC &SeverityVarMH USUBJID
   );
   where usubjid in (&list_of_subjects);
run;
```

研究代码表明，事先已进行检查以确定MHSTDY和MHDUR等变量是否存在，但假设MHDECOD和MHTERM都存在。宏变量&SeverityVarMH表明，已进行一些检查以确定是使用MHSEV还是MHTOXGR来捕获事件的严重程度。因此，也许可以修改代码，对病史术语采用相同的方法：如果存在MHDECOD则使用它，否则使用MHTERM。

搜索&SeverityVarMH的创建方式会揭示以下代码：

```
* determine severity variable;
%let tid = %sysfunc(open(&in_mh));
%let svn = %sysfunc(varnum(&tid,_MHSEV));
%if &svn=0 %then %do;
   %let svn = %sysfunc(varnum(&tid,_MHTOXGR));
   %if &svn=0 %then %do;
      %put WARNING: Either MHSEV or MHTOXGR must be in the mh data set.;
      %abort;
   %end;
   %else %do;
      %let SeverityVarMH = MHTOXGR;
   %end;
%end;
%else %do;
   %let SeverityVarMH = MHSEV;
%end;
```

然后我们可以添加类似的代码来评估允许的MHDECOD变量是否存在。如果存在，则使用它；如果不存在，则使用MHTERM代替：

```
** use MHDECOD if it exists. Otherwise use MHTERM;
%let trm = %sysfunc(varnum(&tid_MHDECOD));
%if &trm=0 %then %do;
%let trm = %sysfunc(varnum(&tid_MHTERM));
%if &trm=0 %then %do;
%put WARNING: Either MHDECOD or MHTERM must be in the mh data set.;
%goto end;
%else %do;
%let TermVarMH = MHDECOD;
%end;
%end;
%else %do;
%let TermVarMH = MHTERM;
%end;
```

在程序的其余部分（包括前面代码中显示的MH DATA步骤）中，我们可以用&TermVarMH替换MHDECOD。结果是一个患者概况例程，即使您的病史数据未编码也可以运行。

### 使用ADaM数据集，只需一个PROC

由于安全性分析和安全性数据在各研究中往往更加标准化，不论治疗领域或药物类别，它们非常适合开发能够执行这些标准任务的工具。然而，疗效数据则相当不同。尽管用于分析疗效数据的统计方法有些离散，但终点数量、分析访视数量、处理缺失值的不同方法以及不同的分析人群，为汇总和分析疗效数据创造了大量的方法和技术。这使得标准工具开发变得更加复杂。

如第1章所述，ADaM数据的基本原则之一是数据既可追溯又可直接用于分析。为了使数据可直接用于分析，通常会在WHERE语句中使用标志和其他变量，将数据筛选到感兴趣的记录。然后，只需一个带有上述WHERE语句（或WHERE子句）的SAS过程，就足以运行分析。

这引出了ADaM数据的另一基本原则——即应附带元数据。一种特定的元数据，即可随分析结果元数据提供的编程语句，可用于显示复制分析（或首次运行分析）所需的精确编程语句。如果未提供此类元数据，则分析计划应足够，前提是它充分描述了如何进行分析。

因此，尽管与疗效数据相关的多种不同类型的终点和分析使得工具构建不那么直接，但在创建ADaM数据和元数据后，运行分析的过程却相当简单：

- 1. 阅读文档（分析结果元数据或分析计划）。
- 2. 筛选数据。
- 3. 在其上运行统计过程。

为了演示这个相当直接的过程，请考虑前几章示例数据中疼痛数据的两种分析：按访视的应答者分析和缓解疼痛时间分析。ADEF中的CRIT1FL变量可用于按访视的应答者分析。假设要使用Fisher精确检验比较治疗组之间的应答率。以下代码执行此分析：

```
* Use Fisher's exact test to compare responder rates
* between treatment groups by visit
*---------------------------------------------------------------------*;
PROC SORT
  DATA = ADAM.ADEF
  OUT = ADEF;
  BY CRIT1 AVISITN;

RUN;
```

```
ODS SELECT CrossTabFreqs FishersExact;
PROC FREQ
  DATA = ADEF;
  BY CRIT1 AVISITN;
  WHERE ITTFL='Y';
  TABLES TRTPN * CRIT1FL / CHISQ;

TITLE "Fishers Exact Test on Responder Rates Between Treatment Groups by
Visit";
RUN;
```

从技术上讲，需要对数据进行排序使分析需要两个PROC，但大多数人同意排序不算在内。或者，您可以只选择一组记录进行分析，因此不需要BY语句。在此示例中，唯一必要的筛选涉及保留ITT人群中的受试者。其他常见场景将涉及额外的筛选，也许可以使用分析标志（例如，选择ANLzzFL="Y"的记录）。

接下来，我们将使用PROC LIFETEST研究时间到事件分析。本示例使用以下代码。

```
PROC LIFETEST
  DATA = ADTTE PLOTS=S;
  WHERE ITTFL = 'Y' and PARAMCD = 'TTPNRELF';
  ID USUBJID;
  STRATA TRTPN;
  TIME AVAL*CNSR (1, 2, 3);
  TEST TRTPN;

RUN;
```

通过这一个过程，我们可以生成Kaplan-Meier估计值，为每个治疗组绘制它们，并进行log-rank检验。





因此，与安全性数据分析（在不同研究和治疗领域中通常较为标准）不同，疗效分析在不同研究之间往往更具特异性。这可能会使工具构建更加困难。然而，借助适当的元数据（例如用于分析结果元数据的编程语句）和构建良好的ADaM疗效数据（即“距离一个PROC之遥”），运行关键分析可以相当简单。事实上，甚至可以设想开发一种工具来自动化此过程。我们将此作为读者的挑战。

### 章节摘要

数据标准的承诺长期以来一直建立在这样一个假设之上：它们将导致软件和其他工具的开发，使日常任务更加自动化。JMP Clinical是这种预期演进的示例。当应用于CDISC数据时，JMP Clinical可以非常轻松地执行众多常规安全性分析。它还可以执行许多高级安全性分析。并且，与所有JMP产品一样，它在图形数据显示方面尤其擅长。本章演示了其中一些功能。

ADaM数据的“距离一个PROC之遥”原则也简化了数据分析，并支持工具开发的可能性。示例旨在展示适应ADaM标准所带来的回报。

## 第11章：集成数据与监管提交

- **监管指导** .................................................................... 188
- **数据集成挑战** ........................................................ 188
- **数据集成策略** ........................................................ 189
  - 在受试者层数据集中表示出现在多项研究中的受试者 .................................... 190
  - 决定整合哪些数据 ............................................ 193
  - 编码字典问题 ........................................................ 194
  - 数据集成策略总结 ....................................... 195
- **数据集成与提交工具** ........................................ 195
  - 基于最长观察值设置变量长度 ................ 196
  - 从原生SAS转换为5.0版传输文件 .................... 199
  - 从5.0版传输文件转换为原生SAS .................... 200
- **准备提交** ........................................................ 200
- **章节摘要** .................................................................... 201

在临床试验术语中，*集成*一词源于《联邦法规汇编》，该法规概述了新药申请的内容和格式。这些法规规定，申请人应提交“证明所申请适应症有实质性疗效证据的数据综合摘要”以及“关于药品安全性的所有可用信息的综合摘要”。*安全性综合摘要*和*疗效综合摘要*这两个术语是在后续指导文件中提出的，用于描述NDA申请的这两个基石。为了满足负责将关键研究结果并排放在输出页面中的SAS程序员的需求，或者为了呈现将患者合并在一个分母中计算的不良事件发生率，患者层数据也必须合并或集成到一个数据库中。

从表面上看，集成CDISC数据的概念似乎很简单。事实上，推动数据标准的主要动机之一就是促进数据集成。在概念上，如果跨研究的格式相似（或相同），则可以使用研究标识符来区分研究，并使用唯一受试者ID来区分数据，将相似数据堆叠在一起。例如，研究301中的受试者101将与研究302中的受试者101区分开来。这不仅会让负责监管提交集成工作的程序员工作更轻松，也会让负责详细调查似乎属于药物类别效应的安全信号的FDA统计和医学审评员工作更轻松。理想情况下，来自各个赞助商（他们曾经都有自己的专有数据格式）的数据可以合并、存储，并从一个共同数据库中提取。

然而，当他们开始深入细节时，从事数据标准工作的人开始意识到，在实践中，数据集成可能会稍微复杂一些。在本章中，我们将讨论数据集成的一些挑战、数据集成策略，以及为FDA提交准备CDISC数据的工具。

### 监管指导

有大量关于综合摘要和数据合并的监管指导。以下是包含此指导的一些文档列表：

- ICH M4E(R1)—临床概览和模块2临床摘要
- FDA，行业指南：疗效综合摘要
- FDA，行业指南：上市前风险评估
- EMA，关于申请的考虑事项：1. Meta-Analyses；2. One Pivotal Study

前两份文档中的大部分语言源自1988年FDA关于申请临床和统计部分格式与内容的指南（又称“临床统计指南”）。这些文档提供了关于如何以及何时进行综合分析和Meta-Analyses的重要信息。但是，它们没有详细说明如何构建集成数据库。

应当指出，集成数据库的范围可以超越综合分析。集成数据库可能包含不一定适合在监管提交中与其他研究合并或汇总的研究，但可能对于其他目的（例如组织的药物警戒职责）是有价值的。

### 数据集成挑战

如前所述，数据集成过程并不总是非黑即白。例如，考虑一个关键疗效变量，它收集受试者基于李克特量表对基线改善的评估。一项研究可能有以下类别：1=None，2=A Little Better，3=Better，4=A Lot Better，5=Completely Better (No Symptoms at All)。另一项非常相似的研究可能有以下类别：-1 = Worse，0 = No Improvement，1=Somewhat Improved，2=Improved，3=Greatly Improved。不仅类别的措辞不同，数值评级也不同，这使得以统一方式呈现数据的任务更具挑战性。这是如何发生的？有时是出于对早期研究进行改进的良好意图。有时更改是应监管机构的要求而进行的。

有时更改是为了反映工作组采纳的新标准。无论原因是什么，关于如何处理更改的问题通常要等到需要进行集成工作时才会被提出。

在其他情况下，挑战与数据采集关系不大，而与研究设计关系更大。以公开标签延长试验为例。这些研究是指，为了收集长期安全性数据，正在接受慢性病治疗的受试者从一项主要目标是收集疗效数据的双盲随机试验中转入一项公开标签延长试验，在该试验中所有人都接受实验性治疗，并主要接受长期安全性评估的随访。在更罕见的情况下，受试者被纳入延长试验，仅接受长期安全性或疗效观察，而不再继续任何实验性干预。这些研究带来的一个挑战是，如何在综合摘要和受试者层数据集（例如用于SDTM数据的DM或用于ADaM数据的ADSL）中表示出现在多项试验中的研究受试者。

关于受试者的唯一标识符，SDTM IG和CDER常见问题文档非常明确，USUBJID在提交范围内应对任何个体都是唯一的。因此，赞助商和参与研究的SAS程序员有责任确保跟踪从一项研究转入下一项研究的受试者，并且在跨研究中仅为这些受试者使用一个ID。一种常见的约定是将USUBJID构建为研究ID、站点ID和受试者ID的串联（或者，如果受试者ID已包含站点ID，则仅为研究ID和受试者ID）。对于出现在多项研究中的受试者，可以在整个过程中使用该受试者入组的第一项试验的ID作为USUBJID。

在集成数据时，另一个挑战是决定是否应将数据“升级版本”到较新的标准。当不同研究基于同一标准的不同版本，或者单个研究处于同一标准的同一版本但存在可能更受青睐的较新版本时，可能会出现升级版本的需求。特别是，如果此问题涉及您的SDTM数据，那么您的决定对ADaM数据的影响也必须予以考虑。在这种情况下，对SDTM数据的更改可能还需要对ADaM数据和元数据进行相应更改。

### 数据集成策略

关于如何在受试者层集成数据集（例如DM和ADSL）中表示出现在多项研究中的受试者，解决方案很少显而易见，且尚未由CDISC标准规定。选项包括：在多行中表示受试者（每项研究一行）、仅表示受试者一次（无论之前有多少项研究），或使用这两种选项的某种组合来表示受试者。在整本章中，当讨论这种情况时，我们主要考虑的是受试者从早期试验转入延长试验的场景。同一受试者出现在多个不相关的试验中（针对一个开发计划）通常是不允许的。即使允许，程序员或参与试验运营的其他人通常也难以识别此类受试者。这是因为隐私法规限制了可以收集的个人数据量，且缺乏CRF字段或其他支持数据来指示哪些受试者以前出现在过往试验中。





另一个值得考虑的集成策略是，是先集成SDTM数据，然后再基于此集成ADaM数据，还是仅从个别研究的ADaM数据集中集成ADaM数据。

这些不同方法的优缺点将在以下章节中讨论。

### 在受试者层级数据集中表示出现在多个研究中的受试者

处理受试者层级数据集集成的一种常见方法是每个研究每个受试者保留一条记录，即使这意味着出现在多个研究中的受试者会在多行中表示。这种方法通常比将出现在多个研究中的受试者合并为一行数据的替代方法更容易。它也在一定程度上得到CDER常见问题文档的支持，该文档针对数据集指出：

> "当某个受试者参加了多个研究时，汇总摘要可能包含多于一条的每个唯一受试者记录。"

这种方法的一个缺点是，它可能会使唯一受试者的计数变得复杂，特别是如果预先存在的宏、函数或软件是在每个受试者仅在DM和ADSL等数据集中表示一次的假设下构建的。例如，在不良事件的汇总摘要中，计算不良事件发生率时，出现在多个研究中的受试者在分母中应仅计算一次。这是因为这些分母代表面临事件风险的受试者数量。如果数据集中同一受试者出现在多行中，而AE报告宏未对该假设进行任何检查或纠正，那么结果将是不正确的。

需要考虑的另一个问题是，受试者在从一个研究转到下一个研究时可能会改变治疗组。因此，需要考虑如何按治疗组汇总受试者。以先前提到的随机试验后跟随开放标签扩展试验为例。在开放标签扩展中，所有人都接受实验性治疗。最初被随机分配接受安慰剂的受试者因此会将治疗从安慰剂切换到实验性治疗。表11.1显示了此类场景的示例数据。

Table 11.1: DM Data for a Double-Blind Study and Open-Label Extension Study

| STUDYID | USUBJID | ARMCD |
|---|---|---|
| 研究 1: | | |
| XYZ123 | XYZ123-UNI101 | PLACEBO |
| XYZ123 | XYZ123-UNI102 | ALG123 |
| XYZ123 | XYZ123-UNI103 | PLACEBO |
| 研究 1 扩展: | | |
| XYZ124 | XYZ123-UNI101 | ALG123 |
| XYZ124 | XYZ123-UNI102 | ALG123 |

不同组织可以为这种场景实施不同的策略。他们可能按单独的治疗组汇总不良事件，以便接受不同治疗的受试者被多次表示——每种他们接受的独特治疗一次。或者，他们可能像在交叉试验中所做的那样，按治疗序列汇总不良事件。从安慰剂交叉到实验性治疗的受试者将被表示在一个汇总组中。表11.2展示了如何在ADSL中表示此示例，使用每个研究每个受试者一条记录。保留变量TRTSEQP专门存在于ADaM IG中，用于表示受试者的计划治疗序列，用于跨试验汇总治疗序列。

Table 11.2: Integration Option 1—ADSL Data for a Double-Blind Study and Open-Label Extension Study (One Record per Subject per Study)

| STUDYID | USUBJID | ARMCD | TRT01P | TRTSEQP |
|---|---|---|---|---|
| 研究 1: | | | | |
| XYZ123 | XYZ123-UNI101 | PLACEBO | Placebo | Placebo/Analgesia |
| XYZ123 | XYZ123-UNI102 | ALG123 | Analgesia HCL 30 mg | Analgesia/Analgesia |
| XYZ123 | XYZ123-UNI103 | PLACEBO | Placebo | Placebo/Analgesia |
| 研究 1 扩展: | | | | |
| XYZ124 | XYZ123-UNI101 | ALG123 | Analgesia HCL 30 mg | Placebo/Analgesia |
| XYZ124 | XYZ123-UNI102 | ALG123 | Analgesia HCL 30 mg | Analgesia/Analgesia |

请注意受试者XYZ123-UNI103，该受试者未转入扩展试验。该受试者的TRTSEQP值为Placebo/analgesia，尽管她从未参加扩展试验。对于此类受试者，您可以使用TRTSEQA来表示实际治疗序列，对于该受试者，该序列可能包含Placebo或Placebo Only的值。

将扩展试验视为类似于交叉试验的方法，为构建集成ADSL数据集提供了动机，其构建方式类似于为交叉试验构建ADSL数据集——每个受试者一条记录，但每种接受的治疗有多个列。因为ADSL的设计初衷就是考虑交叉研究（以及允许受试者接受多个治疗组的其他研究设计），所以这相当直接。表11.3显示了此类场景的示例。

Table 11.3: Integration Option 2–ADSL Data for a Double-Blind Study and Open-Label Extension Study Combined (One Record per Subject)

| STUDYID | STUDYID2 | USUBJID | ARMCD | TRT01P | TRT02P | TRTSEQP |
|---|---|---|---|---|---|---|
| XYZ123 | XYZ124 | XYZ123-UNI101 | PLACEBO | Placebo | Analgesia HCL 30 mg | Placebo/Analgesia |
| XYZ123 | XYZ124 | XYZ123-UNI102 | ALG123 | Analgesia HCL 30 mg | Analgesia HCL 30 mg | Analgesia/Analgesia |
| XYZ123 | | XYZ123-UNI103 | PLACEBO | Placebo | | Placebo/Analgesia |

在此示例中，进入扩展试验的受试者的数据行被替换为STUDYID2和TRT02P等新列。STUDYID2不在ADaM IG中。它被添加用于捕获此类情况的额外研究ID。TRT02P不存在于ADaM IG中。同样，变量TRTSEQA可用于显示未进入扩展试验的患者（如XYZ123-UNI103）的实际治疗序列。

可以添加许多其他列来捕获特定于扩展试验的信息。示例包括入组日期、指示哪些受试者进入了扩展试验的标志，以及治疗开始和停止日期（TR02SDT和TR02EDT）。

对于这一组研究，此集成解决方案可能有效。集成中可能涉及其他研究，这会使事情变得复杂。考虑另一个与研究1相似但没有扩展的研究（我们将其称为研究2）。那么诀窍就变成了如何合并治疗组。例如，研究2的安慰剂受试者是否应与研究1中在扩展阶段转为活性药物的安慰剂受试者分组和汇总？在集成方面，场景和处理方法可能相当复杂。正如俗话所说，魔鬼藏在细节中。

### 决定集成哪些数据

仅集成ADaM数据时，集成分析数据集是从为个别研究创建的ADaM数据中创建的。这种方法的主要优势是，无需集成SDTM数据，工作量较少。但是，采用此方法时需要考虑一些问题：

- **没有源SDTM数据：** 如本书一贯强调的那样，ADaM数据的一个基本假设（也是ADaM原则之一）是存在相应的SDTM数据，ADaM数据可以追溯到该数据。当采用仅集成ADaM数据的方法时，源数据（或直接前身）变为个别研究的ADaM数据，这可能会造成一些可追溯性问题。例如，您需要决定如何填充支持可追溯性的变量，如SRCDOMAIN。它应该指向研究层级的同一分析数据集，还是应该指向研究层级的SDTM域？如果指向研究层级的同一分析数据集，那么是否需要额外字段来标识源研究？或者这会从STUDYID中显而易见？使用集成的SDTM数据时，ADaM可追溯性变量的明显选择是引用集成的SDTM数据。

- **某些ADaM数据可能在研究层级不存在：** 并非为临床研究报告完成的所有汇总都必然有相应的ADaM数据集创建。对于许多标准但简单的汇总，例如病史汇总，派生较少，创建ADaM数据的需求也较少。程序员可能不想再进行一组转换，而是希望简单地合并治疗代码并使用SDTM数据生成汇总。这不仅对程序员更容易，而且也让数据审核人员少了一种需要熟悉的数据格式。

- **研究层级不存在的分析数据可能在集成层级需要：** 采用仅ADaM集成方法时，您可能会发现自己需要汇总在个别研究层级ADaM中不存在的跨研究数据。因此，您最终可能仍然需要集成SDTM数据，以创建所需的集成分析数据。

上述仅ADaM集成方法的问题可以通过优先集成SDTM数据来避免。在决定采用哪种方法时，必须将这些要点与集成SDTM数据所需的时间和精力进行权衡。从集成SDTM数据中获得的任何其他潜在好处也必须得到仔细考虑，尤其是在监管机构和赞助公司的医学审核人员如何评估安全性的背景下。

在研究层级，审核人员依赖SDTM数据出于两个主要原因：1）了解数据从收集到分析的血缘关系，2）访问所有收集的数据（这对于临床审核尤其重要）。就后一个原因而言，有时在分析完成后，需要某些未用于分析的数据。这可能是在制定分析计划时未预见的原因。在提交层级，情况通常也是如此。审核人员需要访问报告中未汇总但可能出于其他原因需要的数据。





设想一位医学审评人员希望查看提交中所有经历致命性不良事件（AEs）的受试者的背景信息。这可能涉及通常不在分析数据集中提供的病史、疾病史和其他数据元素。如果没有将此类数据集成到SDTM数据集中，审评人员必须从个别研究中手动提取数据，与所有数据已在一个位置可用相比，这会耗费更多时间。

### 编码字典问题

集成数据的另一个常见问题是处理个别试验中使用的各种编码字典版本。例如，MedDRA每6个月更新一次，有时仅在一项研究中保持版本一致就是一项挑战。关于集成数据，CDER常见问题文件也承认了这一问题，该文件指出：

> "有时试验在开发周期的不同时间进行，导致一项研究到下一项研究使用不同版本的MedDRA。预计安全性综合总结的不良事件数据集将包含来自单一版本MedDRA的MedDRA首选术语。"

对于MedDRA代码，可以通过编程方式将编码从旧版本更新到较新版本。在可以访问原始低级术语（LLT）的情况下，程序员可以将旧LLT与当前版本的MedDRA字典合并，以找到从LLT到首选术语（PT）的新映射。然后，使用新的PT，也可以更新MedDRA层次结构中更高级别的映射。另一种替代方案是从头重新编码所有事件。如果存在更能代表研究者对事件描述的新LLT，则可能有必要这样做。在实践中，根据事件数量，这两种方法的组合可能最为合适。

当事件被重新编码时，保持对早期报告中使用的原始编码的可追溯性很重要。例如，如果一项关键研究的研究报告包含在综合总结中未出现的事件，审评人员可能会质疑数据的完整性。在更新编码时，这并非罕见问题。

在集成的SDTM AE数据集中，编码变量应反映新编码。要查看与原始研究相比的变化，审评人员必须手动进行比较。

然而，在集成的ADAE数据集中，原始编码可以与新编码存在于同一行数据中。允许追溯到原始编码的变量如表11.4所示。

| 变量名 | 变量标签 |
|---|---|
| DECODRGy | 原始字典y中的PT |
| BDSYORGy | 原始字典y中的SOC |
| HLGTORGy | 原始字典y中的HLGT |
| HLTORYGy | 原始字典y中的HLT |
| LLTORGy | 原始字典y中的LLT |
| LLTNORGy | 原始字典y中的LLT代码 |

后缀y表示一个整数（1-9），对应于先前的版本。元数据应包括每个变量的字典名称和版本。例如，假设一项研究针对中期分析完成了一份报告，针对最终分析完成了另一份报告。假设该研究也出现在集成分析中。还假设中期分析使用了MedDRA版本10.0，最终分析使用了版本12.1，集成分析使用了版本15.0。在集成的ADAE数据集中，DECODRG1可能包含中期分析使用的首选术语编码，DECODRG2可能包含最终分析使用的首选术语。AEDECOD将包含集成分析使用的编码。

所有三个变量的元数据都应描述每个变量使用的MedDRA版本。但是，如果集成数据集中多个研究具有多个编码，这可能会出现问题。DECODRG1可能包含一项研究的版本10.0编码，但另一项研究的版本8.1。当许多研究被集成且它们在原始分析中都使用了不同版本的字典时，元数据将需要非常详尽才能描述所有研究的此历史。

### 数据集成策略总结

最终，关于如何集成临床试验数据的决策需要仔细规划，并对上述问题以及监管指导文件中指出的问题予以考虑。许多决策取决于特定开发计划的试验数量、这些试验的设计以及这些试验中评估的不同治疗组的数量。总之，可能性列表可能并非无穷无尽，但将它们全部列举远远超出了本书的范围。

最后，在为FDA提交实施任何重大决策之前，请务必事先与您的审评部门讨论。

### 数据集成和提交工具

与从原始或收集的数据到SDTM以及从SDTM到ADaM的转换过程本身类似，数据集成只能在一定程度上实现自动化。本章前面描述的问题大部分需要逐个案例地解决。对于实际的集成工作，当然可以像第5章所示那样使用SAS CDI工具。假设被集成的数据都具有相似（或相同）的CDISC结构，那么集成过程将比第5章所示的转换过程容易得多。

然而，这并不意味着不能开发工具来协助处理预期的常见任务。此类工具将在以下各节中讨论。一种工具可用于解决集成数据中文件大过大的问题。另一种工具用于处理原生SAS数据集与FDA提交所需的版本5传输格式之间的转换（以及从传输格式转换回原生SAS）。

### 基于最长观测值设置变量长度

CDER常见问题文件和FDA的研究数据规范都涉及集成数据（尤其是实验室数据）中经常出现的一个问题——数据集大到难以在标准PC或笔记本电脑上打开和处理。正如CDER常见问题文件中所述：

> "对于CDISC和非CDISC数据集，为了显著减小数据集文件大小，数据集中每列分配的字符变量长度/大小应为所使用的最大长度。列的长度/大小不应任意设置为200。例如，如果您的USUBJID列在整个数据集中使用的最大长度为18，则USUBJID的列大小应设置为18，而不是200。涉及对列宽进行少量填充的此问题的替代解决方案可能是可接受的，只要填充不会导致文件大小显著增加。"

将字符变量长度分配为200的习惯很诱人，因为它避免了事先调查字段实际需要多长才能避免截断的需要。在某些情况下，例如-TESTCD变量，长度是预定义的（-TESTCD变量的情况为八个字符）。然而，在许多其他情况下，没有此类限制（除了由于SAS传输文件限制而少于200个字符）。

为了避免不必要地膨胀数据集文件大小的问题，可以使用宏来确定字段的最大观测长度，然后根据数据动态分配长度。诚然，这违背了我们一直主张的事先定义元数据（包括变量长度）的美德。但在集成过程中，当待集成的研究往往已完成或大多完成时，可以事先进行评估。或者，可以有一个回环过程，在集成后更新元数据。

以下宏执行此任务。该宏称为MAXLENGTH。

```
/***
This macro determines the minimum required length of a variable,
based on the maximum length observed

DATALIST should be a list of similar data sets (for example, from
different studies) that each contain each variable in
VARLIST, separated by a space
```





VARLIST 应该是要检查其最大长度的字符变量列表，列表中的每个变量应以空格分隔

DATALIST 和 VARLIST 都只能包含一个项目

如果要通过 SET &DATALIST 将 DATALIST 中的所有数据集合并为一个数据集，请设置 INTEGRATE=1

如果 INTEGRATE=1，则 IDS 应包含生成的集成数据集的名称 ----------------*/

```
%macro maxlength(datalist, varlist, integrate=0, ids = );

** create global macro variables that will contain the
** maximum required length for each variable in &VARLIST;
%let wrd = 1;
%do %while(%scan(&varlist,&wrd)^= );
%global &scan(&varlist,&wrd)max ;
%let wrd = %eval(&wrd+1);
%end;

** initialize each maximum length to 1;
%do %while(%scan(&varlist,&wrd)^= );
%let %scan(&varlist,&wrd)max=1;
%let wrd = %eval(&wrd+1);
%end;

** find the maximum required length across each data
** set in &DATALIST;
%let d = 1;
%do %while(%scan(&datalist,&d, )^= );
%let data=%scan(&datalist,&d, );
%put data=&data;

%let wrd = 1;
data _null_
set &data end=eof;

%do %while(%scan(&varlist,&wrd)^= );
%let thisvar = %scan(&varlist,&wrd) ;
retain &thisvar.max &&&thisvar.max ;
&thisvar.max = max(&thisvar.max,length(&thisvar));
if eof then
call symput("&thisvar.max", put(&thisvar.max,4.));
%let wrd = %eval(&wrd+1);
%end;
run;

%let d = %eval(&d+1);
%end;
%let datasets=%eval(&d - 1);
%if (&integrate=1 and &ids^= ) or &datasets=1 %then
%do;
%let wrd = 1;
data %if %integrate=1 %then &ids; %else &datalist; ;
length %do %while(%scan(&varlist,&wrd)^= );
%let thisvar=%scan(&varlist,&wrd);
&thisvar = &&thisvar.max.
%let wrd = %eval(&wrd+1);
%end;
;
set &datalist;
run;
%end;
%else %if &integrate=1 and &ids= %then
%put PROBLEM: Integration requested but parameter IDS is blank;
%mend maxlength;
```

- 1. &VARLIST 中的每个变量都会变成一个全局宏变量，宏变量名称末尾追加 MAX。这些宏变量初始化为值 1。

- 2. 在这个 DO-WHILE 循环中，&DATALIST 中指定的每个数据集都会单独评估。-MAX 宏变量的值会与每个新数据集中观察到的最大长度进行比较，如果需要，会重新分配为新的最大观察值。

为了测试该宏，请考虑以下示例程序：

```
data a b c;
length x y z $200 ;
x = 'CDISC, SDTM, ADaM';
y = 'y';
z = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx';
output;
x = 'hi';
output;
run;
```

%maxlength(work.a work.b c, x y z, integrate=1, ids=d);
%put xmax=&xmax ymax=&ymax zmax=&zmax;
proc contents
    data = d;
run;

在数据集 A、B 和 C 中，分别评估变量 X、Y 和 Z 的最大长度。使用参数 INTEGRATE=1 和 IDS=D，这三个数据集通过 SET 合并以创建集成数据集 D。在 SET 语句之前和 DATA 语句之后，会出现一个 LENGTH 语句，使用全局宏参数 &XMAX、&YMAX 和 &ZMAX 为变量 X、Y 和 Z 分配长度。日志文件显示了 %put 命令的以下结果：

```
%put xmax=&xmax ymax=&ymax zmax=&zmax;
xmax= 17 ymax= 1 zmax= 40
```

输出文件显示，数据集 D 中变量 X、Y 和 Z 的长度分别为 17、1 和 40，符合预期。将此方法应用于包含大量填充字符变量的大型数据集，可显著减小数据集的大小。

但是，使用此方法时需要注意一个潜在问题。请记住，某些变量会出现在多个数据集中。如果这些数据集中这些变量的长度不同，合并数据集时可能会导致截断问题。为解决此问题，可以使用另一个宏，它会查找同一目录中所有数据集所需的最小长度以避免截断。这个名为 %MAXLENGTH2 的宏稍微复杂一些，且太长，无法包含在本书文本中，但可以在作者的 SAS 网页上在线找到（http://support.sas.com/publishing/authors/index.html）。本章后一节“准备提交”中展示了该宏在实际中的使用示例。

### 将原生 SAS 转换为 5.0 版传输文件

许多程序员可能希望在准备将数据提交给 FDA 进行监管提交之前，将其 SDTM 和 ADaM 数据集保留在原生 SAS 格式中。SAS 提供了一组宏，以便从原生 SAS 格式转换为 SAS 传输文件。这些宏可在 http://www.sas.com/industry/government/fda-macro.html 找到。正如 URL 所暗示的，这些宏旨在帮助程序员为 FDA 提交转换数据。

这些宏中的许多相互依赖。%TOEXP 宏将原生 SAS 数据集库转换为单独目录中的 XPT 文件。它会调用另一个宏 %DIRDELIM，该宏也包含在该组中。%TOEXP 宏使用非常简单：

```
%let outdir=&path\data\sdtm\xpt2;
%let indir=&path\data\sdtm;
%toexp(&indir, &outdir);
```

这些宏设计用于在 Microsoft Windows（或 PC）以及 UNIX 或 Linux 环境中工作。它们也可以处理格式目录（尽管在处理 SDTM 和 ADaM 数据集时不需要，因为这些数据集不应附带用户定义的格式）。

因为 OpenCDISC 要求数据集为传输文件，因此在运行 OpenCDISC 验证报告之前也可以使用此宏。（参见第 7 章和第 8 章。）

### 将 5.0 版传输文件转换为原生 SAS

监管审核员以及可能任何其他更喜欢处理原生 SAS 数据集而非传输文件的人，可能会更感兴趣于 %FROMREXP 宏。顾名思义，该宏将传输文件目录转换为原生 SAS 数据集。将此宏与 %MERGSUPP 宏结合使用，审核员可以快速将提交数据转换为原生 SAS 数据集，并将所有补充限定符合并到其父域中，这可以使审核工作更加轻松。

以下是示例演示：

```
%let indir=&path\data\sdtm\xpt2;
%let outdir=&path\data\sdtm\mergsupp;
%fromexp(indir, &outdir);

libname sdmt "&outdir";
%mergsupp(sourcelib=sdtm, outlib=sdtm) ;
```

在之前章节中创建的 SDTM 数据上运行这些宏，将创建 DM 域的一个版本（在 MERGSUPP 子目录中），其中包含 RANDDTC 和 RACEOTH 列，即 SUPP--DM 中的两个补充限定符。

### 准备提交

假设您已完成 SDTM 和 ADaM 数据的创建，已使用它们为临床研究报告运行分析，并准备为新药申请提交它们。现在，您可以使用在本章和其他章节中学到的工具来创建并运行一个简单的小程序，以完成三项重要任务：

- 1. 将数据集从原生 SAS 格式转换为 SAS 传输文件格式。

- 2. 将文本字符串缩短到所需的最小长度（目录范围内）以避免截断（根据 FDA 和 CDER 建议）。

- 3. 在最终数据上运行 OpenCDISC 报告。

以下程序可以用最少的代码完成这些任务：

```
%let sdmtpath=&path\data\sdmt;
%let truncpath=&sdmtpath\trunc;
%let xptpath=&path\data\sdmt\xpt;
libname sdmt "&sdmtpath";
libname trunc "&truncpath";

%maxlength2 (sourceLib=sdmt, outlib=trunc);  ①
%toexp (&truncpath, &xptpath);  ②
%run_opendisc (sources=&xptpath, config=config-sdtm-3.1.2.xml, define=N);  ③
```

- %MAXLENGTH2 宏在前一节（“根据最长观察值设置变量长度”）中提到过，但由于其长度未予显示（但可在作者的网页上找到：http://support.sas.com/publishing/authors/index.html）。该宏读取 SOURCELIB 参数指定目录中所有数据集的所有字符变量，并确定避免截断所需的最小长度（TESTCD 或 PARAMCD 变量除外，其长度设置为 $8；TEST 变量长度设置为 $40；DTC 变量长度设置为 $20）。数值变量分配长度为 8。它将缩短文本字段的新数据集写入 OUTLIB 参数指定的目录。请记住，更改变量长度会影响元数据。因此，需要某种循环回馈，以便可以纠正这些长度值。

- 宏 %TOEXP 刚在前一节“将原生 SAS 转换为 5.0 版传输文件”中介绍过。它将数据集转换为 .XPT 文件。

- 最后，使用在第 9 章中介绍的 %run_opendisc 宏，对新创建的传输文件进行 SDTM 合规性检查。如该宏所指定，结果将写入数据集所在目录中的 Excel 文件。

### 章节摘要

集成的便捷性是开发数据标准的主要动机之一。但是，即使是跨多项研究具有共同格式和结构的数据，在集成方面也面临一些挑战。本章讨论了处理其中一些问题的注意事项。实际集成过程可以是手动的，使用 Base SAS 编程，也可以使用 SAS CDI 执行，如第 5 章所示。

本章介绍了某些宏，以协助数据集成和监管提交（及审核）。%maxlength 宏可用于确定避免字段截断所需的最小长度，而无需不必要的填充（这会极大地膨胀数据集大小）。还展示了 SAS 网站上可用的其他宏，以演示如何轻松将整个目录的原生 SAS 数据集转换为传输文件，以及为审核员将整个目录的传输文件转换回原生 SAS 数据集，同时沿途使用 %mergsupp 宏（在第 7 章中介绍）将补充限定符合并到其父域中。





## 第 12 章：其他主题

- 非临床数据交换标准 .................................... 203
- HL7 消息传递............................................................................ 204
- BRIDG 模型.............................................................................. 205
- 协议表示模型...................................................... 205
- FDA Janus 临床试验存储库 ............................................ 206
- CDISC 模型版本控制 .............................................................. 206
- CDISC 未来方向 ............................................................. 207
- 本章小结 ......................................................................... 208

本书主要侧重于使用 SAS 产品来创建和使用符合 CDISC 标准的数据，具体为 SDTM 和 ADaM。在本章中，我们将向您介绍其他 CDISC 标准及相关倡议，这些标准和倡议对参与临床研究的数据管理员、SAS 程序员和生物统计学家等典型角色的直接影响较小。因此，这些标准和倡议目前可能与 SAS 软件关系不大。然而，在未来，它们可能成为理解外部数据源到临床试验以及反之的数据流的重要主题。

### 非临床数据交换标准

非临床数据交换标准（SEND）在 SEND 实施指南（SENDIG）第 3.0 版中有详细说明，该版本于 2011 年 5 月发布。（参见 http://www.cdisc.org/send。）SENDIG 旨在指导标准非临床汇总数据集的组织、结构和格式，以便在赞助商和 CRO 等组织之间交换，并提交给 FDA。当前版本的 IG 旨在支持单剂量一般毒理学、重复剂量一般毒理学和致癌性研究。对于非临床动物数据，SEND 标准与 SDTM 密切相关。它包含许多用于临床数据的相同领域，此外还包含特定于非临床研究的领域，例如死亡诊断（DD）、体重（BW）和体重增加（BG），以及食物和水消耗（FW）。

由于 SEND 数据与 SDTM 之间存在相似之处，从原始数据到 SEND 标准的转换过程大致应与第 3、4 和 5 章中概述的过程相似，并且同样需要像第 2 章中概述的那样，在前期关注元数据。FDA 的研究数据规范文档中包含了有关监管提交中 SEND 标准接受情况和期望的信息。

### HL7 消息传递

Health Level Seven International（HL7）是健康信息技术互操作性标准的全球权威机构。HL7 消息本质上是基于 XML 的标准。在 CDISC 标准开发的早期，人们曾假设基于 XML 的 CDISC 运营数据模型（ODM）将取代过时的第 5 版传输文件格式，成为 FDA 提交中临床和非临床研究数据的必需格式。然而，情况并非如此，FDA 反而考虑开发一个 HL7 标准。

2003 年 12 月 11 日，FDA 发布了最终法规（“电子标签规则”），要求以电子格式提交上市申请的标签内容（标签是与产品上市权一起批准的关于医疗产品安全性和有效性的摘要信息）。遵循该规则后，FDA 使用 HL7 消息传递流程开发了现在称为结构化产品标签（SPL）的标准。将标签信息以 XML 格式捕获，可以跨各种系统交换产品信息，并将信息存储在数据库中。

当 SPL 标准成熟后，FDA 认为 HL7 路径是开发其他标准以增强医疗数据（包括临床试验数据）交换的最佳途径。跳出临床试验的框架，更宏大的愿景是一套标准可用于所有类型的医疗数据。在整个医疗行业拥有一套开放的标准后，临床试验站点协调员将不再需要手动将患者病历中的病史或合并用药信息转录到受试者的病例报告表中。相反，这些信息可以以安全且保密的方式，从患者的电子健康记录（EHR）中自动纳入。因此，HL7 消息（已针对包括 EHR 在内的众多医疗主题开发）可用于开发临床试验 CRF 中收集数据的交换格式。临床试验的许多其他方面也可以建模为数据元素，例如研究设计、分析计划、稳定性测试结果以及关于研究站点的信息。

由于这一新方向，成立了一个项目组，将 CDISC 数据映射到第 3.0 版 HL7 消息。该组最初名为 CDISC Content to HL7 Message，但随着其发展，其范围已开始涉及远超 CDISC 标准边界的领域。在撰写本文时，该组正在考虑的新名称是 HL7 研究数据交换标准。

一切对参与 CDISC 实施的 SAS 程序员和其他人意味着什么？目前，意义不大。但是，经过批准的 HL7 消息最终可能会定义 CDISC 数据用于电子监管提交的传输和重新格式化方式。这本质上将仅作为交换标准。一旦被 FDA 接收，数据将被重新转换为医疗和统计审查员可以使用其审查工具的熟悉的 CDISC 标准。

目前尚不清楚 SAS 程序员是否会参与这一转换过程。理想情况下，从 CDISC 格式的 SAS 数据集到经过批准的 HL7 消息的转换将由简单的应用程序（例如 SAS 过程或类似工具）处理，使该过程与从原生 SAS 到第 5 版传输文件格式一样无缝。

### BRIDG 模型

BRIDG 是 Biomedical Research Integrated Domain Group 的缩写。您可以在 http://bridgmodel.org 上深入研究该模型。BRIDG 模型由 CDISC 于 2003 年构思，旨在不仅将 CDISC 模型与 HL7 集成或桥接，还旨在协调各种内部且不一致的 CDISC 模型。如今，BRIDG 旨在作为 CDISC、HL7、FDA 以及 NIH 下属的国家癌症研究所及其癌症生物医学信息学网格（caBIG）之间的信息桥梁。BRIDG 的主要目标是实现这些组织之间协议驱动研究的信息语义协调。

BRIDG 使用的协调机制称为领域分析模型（DAM）。BRIDG 中的 DAM 是在统一建模语言（UML）和 HL7 参考信息模型（RIM）中都指定的一般感兴趣领域。例如，CDISC SDTM 和 CDASH 已通过 DAM 过程建模到 BRIDG 中。您可以从其网站下载当前的 BRIDG 模型，并通过 UML 查看这些模型如何映射到 BRIDG，以及由此这些模型如何与 HL7 和 NCI caBIG 模型相关联。

在过去两年中，一群人一直致力于构建 BRIDG 统计 DAM。其理念是将我们在临床试验分析和报告中执行的流程进行映射，并用 UML 表达。作为该工作的一部分，CDISC ADaM 模型也已被翻译并映射到宏观的 BRIDG 模型中。希望 BRIDG 统计 DAM 能使 CDISC、HL7、NCI 和 FDA 能够以相同的语义理解讨论临床试验统计。

### 协议表示模型

在 BRIDG 倡议的基础上，CDISC 已发布支持 BRIDG 模型的标准。其中一个示例是协议表示模型（PRM）。（参见 http://www.cdisc.org/protocol。）PRM 的开发旨在捕获临床试验方案的要素，例如入组标准、研究目标、关于研究站点的信息、计划活动以及 ClinicalTrials.gov 和世界卫生组织（WHO）注册机构的要求。我们在第 2 章中介绍的大部分 SDTM 试验设计数据已映射到 PRM。在未来，这应该减轻



### FDA Janus 临床试验仓库

SAS 程序员作为此类数据的提供者。一些组织正在开发基于模板的软件，可以使用 PRM 数据元素创建 Microsoft Word 版本的方案。此类系统的成功应该加速该标准在临床研究行业的采用。

2003 年，FDA 开始构建名为 Janus 的临床数据仓库的任务（http://www.fda.gov/ForIndustry/DataStandards/StudyDataStandards/ucm155327.htm）。自那时以来，该仓库经历了多次，有时是递归的开发阶段，最近由 2009 年《美国复苏与再投资法案》资助，增加了支出以改善政府医疗保健信息技术。Janus（也称为临床试验仓库 CTR）背后的理念，是为负责医疗产品审批和监管的 FDA 人员提供一个相当集成的临床数据存储库，以增强其履行保护公众健康使命的能力。

Janus 将为 FDA 提供一个数据仓库，人员可以对其进行挖掘，以研究干预措施的比较有效性，以及研究同类化合物中干预措施的安全性。有些人认为集成的临床数据仓库对 FDA 的使命至关重要。

2012 年 7 月 9 日，《FDA 安全与创新法案》（FDASIA）签署成为法律。该法案的一个关键要素在第 1136 条，赋予 FDA 要求标准化数据和完全电子化营销申请的权力。这些标准的详细信息将在未来的电子数据指南迭代中提供。虽然在所有申请人都被要求使其数据符合这些标准之前仍需一些时间，但这可以被视为朝着允许 FDA 构建长期设想的这个数据仓库迈出的又一步。

目前还不清楚 Janus 的下一个版本究竟会是什么样子，但很可能它将能够接收采用 CDISC 模型格式格式化的数据。CDISC SDTM 或 ADaM 模型数据可能需要在加载到 Janus 之前先经过 HL7 消息格式甚至 CDISC 操作数据模型格式的处理。如果 Janus 或 CTR 对 FDA 来说成为运营现实，可能会产生一些上游影响。这些影响可能包括对 CDISC SDTM 或 ADaM 模型的内容更改，以便以这些格式提交的数据能够更容易地被 Janus 使用。

### CDISC 模型版本控制

值得贵组织考虑的一个关键主题是如何处理 CDISC 模型版本控制。版本控制是贵组织更新或实施新版本 CDISC 标准的过程。迄今为止，我们在本书中尚未涉及此问题，但在实施 CDISC 模型之前，这值得认真思考。你应该考虑的一些问题是：

- **FDA 和您的客户何时会接受或要求新标准？**
  如果您采用新的 CDISC 模型版本，您的客户或 FDA 是否已准备好？在最终用户能够使用之前，您可能不希望采用新标准。

- **新标准将如何影响您的内部系统？**
  采用新标准将如何影响您的内部系统和软件？您的环境是否允许同时在生产中使用多个标准？新标准的使用如何影响相关的旧依赖标准？您将如何处理提交中使用的多个 CDISC 模型版本？

作为这个问题的一个示例，在制作本书期间，我们遇到了“研究数据 tabulation 模型 (SDTM) v1.2 修正案 1 和 SDTM 实施指南：人体临床试验 V3.1.2”的发布，我们必须决定如何处理它。认识到 CDISC 模型将不断处于更新和修订状态，并且看到这个特定的 SDTM 修正案对本书中的示例没有增加太多价值，我们选择暂时忽略它。您在工作中将面临类似情况，您和您的组织应该有治理计划来处理不断发展的 CDISC 模型。

### CDISC 未来方向

CDISC 正朝哪个方向发展？似乎有两条路径。一条专注于 CDISC 的核心专长——临床试验数据标准（即在病例报告表 CRF 上捕获的那种数据）。另一条是与其他医疗保健标准保持持续的互操作性。

关于 CDISC 的核心专长，一个热门话题是为特定治疗领域开发 SDTM 模型。一个示例是为捕获肿瘤数据而建模的肿瘤学领域。还创建了用于捕获阿尔茨海默病、结核病和心血管终点特定数据的模型。ADaM 标准也在取得类似进展，主要是通过发布文档，演示如何为特定类型的分析（如时间到事件分析或分类数据分析）使用 ADaM 模型。

关于与其他医疗保健数据标准互操作性的路径，CDISC 成员正在积极支持和开发 BRIDG 模型（如前面讨论过的方案表示模型和统计 DAM 的发布所示）。这个方向的另一个示例是 CDISC 的医疗保健链接计划（参见 http://www.cdisc.org/healthcare-link），这涉及与名为“整合医疗保健企业”（IHE）的组织合作。通过此计划，已建立一种方法，用于将电子健康记录数据链接到关键的二次用途，例如安全报告（和生物监测）、临床研究和疾病登记。

### 章节摘要

CDISC 标准领域继续不断发展和扩展。CDISC 标准已扩展到包括肿瘤学、阿尔茨海默病和结核病等特定治疗领域的 SDTM 领域。它们已从专注于用于最终 FDA 提交的临床试验数据标准，发展为非临床数据和超出病例报告表通常捕获内容的临床试验信息标准，例如方案数据。

尽管有这些发展，SAS 程序员、生物统计学家和数据经理的角色不太可能受到很大影响（至少暂时不会）。这些角色将继续在帮助组织采用 CDISC 标准以及开发工具以使 CDISC 数据的使用更加自动化方面发挥关键作用。然而，我们确实预计，随着 CDISC 标准在整个行业的采用和实施，我们使用的工具将得到改进和发展。在未来，我们预计将看到方案编写工具、改进的基于标准的数据收集工具以及基于高效使用 CDISC 模型标准的统计计算环境的开发。

## 附录 A：源数据程序

| 数据集 | 页码 |
|---------|------|
| adverse 数据集 | 210 |
| demographics 数据集 | 211 |
| dosing 数据集 | 212 |
| laboratory 数据集 | 215 |
| pain scores 数据集 | 221 |

本附录提供了可运行的 Base SAS 程序，用于生成 SDTM 数据集的源数据。试验设计数据集的源数据可作为名为 trialdesign.xlsx 的 Microsoft Excel 文件获取，可从此书的作者页面下载。参见 support.sas.com/publishing/authors/index.html。

### adverse 数据集

```
*** INPUT SAMPLE ADVERSE EVENT DATA.;
data subject = "Subject Number";
label subject = "Subject Number"
      visitn = "Visit Number for Event"
      aesev = "Severity"
      aseast = "Relatedness: 1=not?possibly, 2=probably*"
      aeterm = "Action Taken: 1=dose not changed, 2=dose reduced,*"
      aeaction = "Action taken: 1=drug stopped, 2=dose reduced, 3=dose increased, 4=no"
      aeterm = "Action Taken: Unknown"
      aseast = "AE Start Date"
      aseend = "AE End date"
      aeterm = "Event Verbatim Text" ID';
serious = 'Y';
Input subject serae aesev aseast mdyy10. -1 aend mdyy10. bodydys 53-63 prefterm $ 65-82 aeterm $ 94-130;
datalines;
101 1 2 1 04/05/2010 04/05/2010 CARDIAC DISORDERS ATRIAL FLUTTER RACING HEART BEAT
101 1 2 2 06/05/2010 06/10/2010 CARDIAC DISORDERS CONSTIPATION CONSTIPATED
101 1 2 3 06/05/2010 06/10/2010 CARDIAC DISORDERS HEART FAILURE CONGESTIVE HEART FAILURE
102 1 1 4 02/15/2010 02/15/2010 PSYCHIATRIC DISORDERS DELIRIUM DISORIENTED AND DELUSIONAL
103 1 5 06/05/2010 06/05/2010 CARDIAC DISORDERS PALPITATIONS HEART POUNDING
103 1 5 2 06/05/2010 06/05/2010 CARDIAC DISORDERS TACHYCARDIA HEART RACING
103 2 2 07/05/2010 07/05/2010 CARDIAC DISORDERS TACHYCARDIA ACCELERATED HEARTBEAT
103 2 2 07/05/2010 07/05/2010 CARDIAC DISORDERS CHEST PAIN CHEST PAIN
201 1 1 10/12/2010 10/12/2010 GASTROINTESTINAL DISORDERS ANAL ULCER ANAL ULCER
205 3 1 06/17/2010 02/27/2010 GASTROINTESTINAL DISORDERS CONSTIPATION CONSTIPATED
301 1 3 02/21/2010 02/21/2010 GASTROINTESTINAL DISORDERS DIARRHEA DIARRHEA
301 3 3 02/21/2010 02/21/2010 GASTROINTESTINAL DISORDERS FLATULENCE PASSING GAS
302 1 1 10/16/2010 10/05/2010 GASTROINTESTINAL DISORDERS NAUSEA NAUSEA
302 1 1 10/16/2010 10/05/2010 NERVOUS SYSTEM DISORDERS CONVULSION CONVULSIONS
303 1 1 02/19/2010 02/20/2010 NERVOUS SYSTEM DISORDERS DIZZINESS DIZZINESS
304 1 3 02/19/2010 02/20/2010 NERVOUS SYSTEM DISORDERS HEADACHE HEADACHES
304 1 3 05/20/2010 05/25/2010 PSYCHIATRIC DISORDERS INSOMNIA FELL LOST
304 1 3 05/20/2010 05/25/2010 NERVOUS SYSTEM DISORDERS CONVULSIONAL STATE CONVULSIONS
304 1 3 05/20/2010 05/25/2010 NERVOUS SYSTEM DISORDERS MEMORY IMPAIRMENT COULD NOT SLEEP
304 2 1 05/16/2010 . . PSYCHIATRIC DISORDERS SLEEP DISORDER WOULD NOT SLEEP
401 2 2 09/09/2010 10/05/2010 GASTROINTESTINAL DISORDERS HEARTBURN UPSET STOMACH
402 1 1 10/05/2010 . . GASTROINTESTINAL DISORDERS TOOTHACHE MOUTH PAIN
402 1 1 10/05/2010 03/03/2010 GASTROINTESTINAL DISORDERS PERIODONTAL GINGIVITIS BLEEDING GUMS
402 2 3 06/17/2010 06/17/2010 PSYCHIATRIC DISORDERS ANXIETY ANXIETY
403 1 1 06/10/2010 06/10/2010 GASTROINTESTINAL DISORDERS NAUSEA NAUSEA
403 1 4 06/10/2010 06/10/2010 PSYCHIATRIC DISORDERS SUICIDAL IDEATION SUICIDAL SYMPTOMS
404 1 1 06/10/2010 06/10/2010 GASTROINTESTINAL DISORDERS BARR OPERATION GASTRIC SURGERY
404 2 2 06/10/2010 . . GASTROINTESTINAL DISORDERS FLATULENCE PASSING GAS
405 1 3 03/03/2010 . . RENAL AND URINARY DISORDERS URINARY TRACT OBSTRUCTION URINARY BLOCKAGE SURGERY
501 2 2 07/01/2010 07/01/2010 NERVOUS SYSTEM DISORDERS HEADACHE HEADACHE
501 2 2 03/01/2010 03/01/2010 NERVOUS SYSTEM DISORDERS CARPAL TUNNEL SYNDROME CARPAL TUNNEL IN LEFT HAND
502 2 2 08/10/2010 08/10/2010 GASTROINTESTINAL DISORDERS ABDOMINAL PAIN ABDOMINAL CRAMPS
502 3 2 10/10/2010 09/10/2010 EYE DISORDERS MYOPIA NEARSIGHTEDNESS
502 1 4 10/10/2010 . . EYE DISORDERS CATARACT BLURRY VISION
505 2 4 03/16/2010 03/16/2010 GASTROINTESTINAL DISORDERS DIARRHEA LOOSE STOOL
505 2 4 03/16/2010 03/16/2010 GASTROINTESTINAL DISORDERS NAUSEA NAUSEA
505 2 4 05/10/2010 05/10/2010 EAR AND LABYRINTH DISORDERS TINNITUS RINGING IN EAR
507 1 4 05/05/2010 05/05/2010 GASTROINTESTINAL DISORDERS IRRITABLE BOWEL SYNDROME IRRITABLE BOWEL SYNDROME
507 1 2 4 07/07/2010 07/07/2010 NERVOUS SYSTEM DISORDERS AMNESIA MILD MEMORY LOSS
;
run;
```




### 人口学数据集

```sas
proc format;
  value trt
    0 = "Active"
    1 = "Placebo";
  value gender
    1 = "Male"
    2 = "Female";
  value race
    1 = "White"
    2 = "Black"
    3 = "Other";

run;
```

```sas
**** INPUT SAMPLE DEMOGRAPHICS DATA;
data source.demographics;
  label subject = "Subject Number"
    trt = "Treatment"
    gender = "Gender"
    race = "Race"
    orace = "Other Race Specify"
    dob = "Date of Birth"
    uniqueid = "Company Wide Subject ID"
    randdt = "Randomization Date";
  input subject 1-3 trt 5 gender 7 race $ 11-20 +1 dob mmddyy10. +1 randdt mmddyy10.;
  uniqueid = 'UNI' || put(subject,3.);
  format dob randdt mmddyy10.;
  datalines;
101 0 1 3 BRAZILIAN 02/05/1974 04/02/2010
102 1 2 1 11/02/1946 02/13/2010
103 1 1 2 05/01/1979 05/16/2010
104 0 2 1 05/01/1972 01/02/2010
105 1 1 3 03/02/1979 04/20/2010
106 1 2 2 ABORIGINE 03/07/1943 06/11/2010
101 1 2 3 04/28/1949 06/11/2010
201 0 1 1 LIBYAN 01/13/1967 02/23/2010
202 0 2 1 01/01/1971 06/10/2010
203 1 1 2 04/17/1950 02/03/2010
204 0 2 1 05/13/1978 04/13/2010
205 1 1 3 HMONG 02/09/1948 07/01/2010
206 1 2 1 04/12/1941 02/20/2010
301 0 1 1 07/02/1978 05/12/2010
302 0 1 1 03/02/1967 02/19/2010
303 0 1 1 03/02/1966 05/19/2010
304 0 1 1 01/02/1960 05/23/2010
305 0 1 2 10/31/1970 06/13/2010
401 0 2 2 10/12/1980 01/02/2010
403 1 1 1 01/23/1974 03/03/2010
404 1 1 1 03/18/1954 04/24/2010
405 0 2 1 03/19/1939 03/01/2010
406 1 1 2 03/19/1970 06/12/2010
501 0 1 2 06/12/1978 02/23/2010
502 1 2 1 03/16/1967 05/28/2010
503 1 1 1 08/14/1962 01/21/2010
504 0 1 3 JAPANESE 02/01/1977 06/19/2010
505 1 1 2 04/16/1969 03/13/2010
506 0 1 1 07/22/1964 01/20/2010
507 1 1 2 10/22/1976 04/06/2010
508 0 2 1 12/22/1965 02/04/2010
509 0 1 1 12/13/1972 05/16/2010
510 0 1 3 HMONG 09/28/1962 04/01/2010
511 1 2 2 03/28/1960 01/12/2010
512 1 1 1 03/02/1967 04/03/2010
601 0 1 1 01/12/1961 06/04/2010
602 0 2 2 05/09/1971 02/28/2010
603 1 2 1 07/14/1980 01/12/2010
604 0 1 1 11/11/1977 03/13/2010
605 1 2 1 12/31/1955 04/23/2010
606 0 1 2 09/20/1971 02/22/2010
607 1 1 1 10/13/1966 06/10/2010
608 0 2 2 07/11/1964 01/22/2010
609 0 1 1 11/16/1945 05/22/2010
610 0 1 1 06/22/1954 01/09/2010
611 1 2 1 10/18/1949 06/19/2010
612 1 1 2 02/02/1960 03/12/2010
701 1 1 1 12/02/1951 05/12/2010
702 0 1 1 01/29/1955 02/10/2010
703 1 1 2 02/12/1956 05/20/2010
704 0 2 1 12/25/1972 06/01/2010
705 1 1 2 08/23/1981 05/24/2010
706 1 1 1 12/13/1945 06/12/2010
707 0 1 1 12/01/1968 08/03/2010
708 0 2 1 10/13/1978 03/13/2010
709 0 2 2 10/10/1940 04/23/2010
710 0 1 1 08/11/1949 03/16/2010
711 1 1 2 11/19/1950 04/24/2010
712 0 . 1 12/30/1948 06/10/2010
;
run;
```

### 给药数据集

```sas
**** INPUT SAMPLE DOSING DATA;
data source.dosing;
  label subject = "Subject Number"
     startt = "Dosing start date"
     endt = "Dosing end date"
     dailydose = "Daily dose taken (pills) "
     uniqueid = "Company Wide Subject ID"
     startmm = "Month of Start Dose"
     startdd = "Day of Start Dose"
     startyy = "Year of Start Dose"
     endmm = "Month of End Dose"
     enddd = "Day of End Dose"
     endyy = "Year of End Dose";
  input subject 1-3 startmm 5-6 startdd 8-9 startyy 11-14
    endmm 16-17 enddd 19-20 endyy 22-25 dailydose 27;
  uniqueid = "UNI" || put(subject,3.);
  startdt = mdy(startmm, startdd, startyy);
  enddt = mdy(endmm, enddd, endyy);
  format startdt enddt mmddyy10.;
  datalines;
101 04/02/2010 07/26/2010 2
101 07/31/2010 10/10/2010 3
102 02/13/2010 03/20/2010 2
102 03/25/2010 08/10/2010 1
103 05/16/2010 11/14/2010 1
104 01/02/2010 01/10/2010 2
104 01/15/2010 05/25/2010 1
104 05/26/2010 07/04/2010 2
104 04/20/2010 07/20/2010 2
105 05/21/2010 07/01/2010 1
106 04/01/2010 10/10/2010 2
201 06/11/2010 12/11/2010 1
202 02/23/2010 05/19/2010 2
203 06/10/2010 06/20/2010 1
204 02/03/2010 05/04/2010 2
204 05/05/2010 08/03/2010 2
205 04/13/2010 10/10/2010 1
206 07/01/2010 10/01/2010 2
206 10/02/2010 12/27/2010 2
301 01/10/2010 08/10/2010 2
301 05/19/2010 08/22/2010 3
302 05/12/2010 08/12/2010 2
302 08/13/2010 11/15/2010 3
303 02/19/2010 08/17/2010 2
304 05/19/2010 11/19/2010 1
305 06/10/2010 12/11/2010 2
306 05/23/2010 08/19/2010 1
306 08/20/2010 11/18/2010 2
402 06/13/2010 12/09/2010 3
402 01/06/2010 04/02/2010 3
402 01/06/2010 04/02/2010 2
402 04/03/2010 07/10/2010 1
403 03/03/2010 09/04/2010 2
404 04/24/2010 10/25/2010 3
405 03/01/2010 08/28/2010 2
406 06/12/2010 12/09/2010 3
501 02/23/2010 08/17/2010 2
502 05/28/2010 08/25/2010 2
502 08/28/2010 11/20/2010 1
503 01/21/2010 07/19/2010 2
504 06/19/2010 12/20/2010 2
505 03/13/2010 06/15/2010 2
505 06/16/2010 06/20/2010 1
506 01/20/2010 07/20/2010 2
507 04/06/2010 10/05/2010 2
508 02/04/2010 08/11/2010 2
509 05/16/2010 11/15/2010 2
510 01/12/2010 07/14/2010 2
511 04/10/2010 10/12/2010 3
512 06/04/2010 12/04/2010 3
513 06/04/2010 12/09/2010 2
602 02/28/2010 03/24/2010 3
602 03/25/2010 06/22/2010 2
603 01/12/2010 04/12/2010 2
603 04/13/2010 07/10/2010 1
604 03/13/2010 09/15/2010 2
605 04/23/2010 10/26/2010 3
606 02/22/2010 05/25/2010 3
606 05/26/2010 08/23/2010 2
606 06/10/2010 12/09/2010 3
608 03/04/2010 08/05/2010 2
608 05/21/2010 08/17/2010 1
609 05/22/2010 11/23/2010 2
610 01/09/2010 07/12/2010 2
611 06/19/2010 09/21/2010 3
611 09/22/2010 12/20/2010 2
612 03/12/2010 06/15/2010 3
612 06/17/2010 09/16/2010 1
701 05/12/2010 08/10/2010 3
701 08/11/2010 11/05/2010 1
702 05/26/2010 09/27/2010 3
703 05/20/2010 11/20/2010 2
704 06/01/2010 12/10/2010 3
705 05/24/2010 11/19/2010 2
706 06/12/2010 09/11/2010 3
706 09/12/2010 12/10/2010 1
707 01/12/2010 04/11/2010 3
707 04/12/2010 07/10/2010 1
708 03/13/2010 09/15/2010 3
709 04/23/2010 10/23/2010 2
710 04/23/2010 10/23/2010 2
711 04/24/2010 09/20/2010 3
712 / / 2010 09/09/2010 3
712 09/10/2010 12/ /2010 2
;
run;
```

### 实验室数据集

```sas
**** INPUT SAMPLE LABORATORY DATA;
data source.labs;
  label subject = "Subject Number"
        month   = "Month: 0=baseline, 1=3 months, 2 = 6 months"
        labcat  = "Category for Lab Test"
        labtest = "Laboratory Test"
        colunits = "Collected Units"
        nresult = "Numeric Result"
        lownorm = "Normal Range Lower Limit"
        highnorm = "Normal Range Upper Limit"
        labdate = "Date of Lab Test";
  uniqueid = "Company Wide Subject ID";
  format labdate mmddyy10.;
  input subject 1-3 month 6 labcat $ 9-18 labtest $ 20-30
        colunits $ 32-36 nresult 38-41 lownorm 45-48 highnorm 52-55 +1
        labdate mmddyy10.;
  uniqueid = 'UNI' || put(subject,3.);
  datalines;
101 0 HEMATOLOGY HEMATOCRIT % 31 35 49 04/02/2010
101 1 HEMATOLOGY HEMATOCRIT % 39 35 49 07/03/2010
101 2 HEMATOLOGY HEMATOCRIT % 44 35 49 10/10/2010
101 0 HEMATOLOGY HEMOGLOBIN g/dL 11.5 11.7 15.9 04/02/2010
101 1 HEMATOLOGY HEMOGLOBIN g/dL 13.2 11.7 15.9 07/03/2010
101 2 HEMATOLOGY HEMOGLOBIN g/dL 14.3 11.7 15.9 10/10/2010
101 0 CHEMISTRY AST (SGOT) IU/L 12 10 34 04/02/2010
101 1 CHEMISTRY AST (SGOT) IU/L 40 10 34 07/03/2010
101 2 CHEMISTRY AST (SGOT) IU/L 44 10 34 10/10/2010
101 0 CHEMISTRY ALT (SGPT) IU/L 10 5 35 04/02/2010
101 1 CHEMISTRY ALT (SGPT) IU/L 22 5 35 07/03/2010
101 2 CHEMISTRY ALT (SGPT) IU/L 33 5 35 10/10/2010
101 0 CHEMISTRY ALK. PHOS. IU/L 33 20 140 04/02/2010
101 1 CHEMISTRY ALK. PHOS. IU/L 49 20 140 07/03/2010
101 2 CHEMISTRY ALK. PHOS. IU/L 200 20 140 10/10/2010
101 0 CHEMISTRY GGT IU/L 15 0 51 04/02/2010
101 1 CHEMISTRY GGT IU/L 15 0 51 07/03/2010
101 2 CHEMISTRY GGT IU/L 15 0 51 10/10/2010
101 0 CHEMISTRY DIRECT BILI mg/dL 0.1 0 0.3 04/02/2010
101 1 CHEMISTRY DIRECT BILI mg/dL 0.2 0 0.3 07/03/2010
101 2 CHEMISTRY DIRECT BILI mg/dL 0.1 0 0.3 10/10/2010
101 0 CHEMISTRY TOTAL BILI mg/dL 1.0 0.3 1.9 04/02/2010
101 1 CHEMISTRY TOTAL BILI mg/dL 0.5 0.3 1.9 07/03/2010
101 2 CHEMISTRY TOTAL BILI mg/dL 0.5 0.3 1.9 10/10/2010
101 0 CHEMISTRY ALBUMIN g/dL 3.3 3.4 5.4 04/02/2010
101 1 CHEMISTRY ALBUMIN g/dL 4.1 3.4 5.4 07/03/2010
101 2 CHEMISTRY ALBUMIN g/dL 4.4 3.4 5.4 10/10/2010
101 0 CHEMISTRY TOTAL PROT g/dL 6.4 6.0 8.3 04/02/2010
101 1 CHEMISTRY TOTAL PROT g/dL 7.0 6.0 8.3 07/03/2010
101 2 CHEMISTRY TOTAL PROT g/dL 8.2 6.0 8.3 10/10/2010
102 0 HEMATOLOGY HEMATOCRIT % 39 35 49 02/13/2010
;
run;
```



| ID | Seq | 检验科室 | 检验项目 | 单位 | 测定值 | 参考下限 | 参考上限 | 日期 |
|---|---|---|---|---|---|---|---|---|
| 102 | 1 | 血液学 | 血细胞比容 | % | 39 | 35 | 49 | 05/10/2010 |
| 102 | 2 | 血液学 | 血细胞比容 | % | 44 | 35 | 49 | 08/11/2010 |
| 102 | 0 | 血液学 | 血红蛋白 | g/dL | 11.5 | 11.7 | 15.9 | 02/13/2010 |
| 102 | 1 | 血液学 | 血红蛋白 | g/dL | 13.2 | 11.7 | 15.9 | 05/10/2010 |
| 102 | 2 | 血液学 | 血红蛋白 | g/dL | 18.3 | 11.7 | 15.9 | 08/11/2010 |
| 102 | 0 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 14 | 10 | 34 | 02/13/2010 |
| 102 | 1 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 45 | 10 | 34 | 05/10/2010 |
| 102 | 2 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 34 | 10 | 34 | 08/11/2010 |
| 102 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 10 | 5 | 35 | 02/13/2010 |
| 102 | 1 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 22 | 5 | 35 | 05/10/2010 |
| 102 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 36 | 5 | 35 | 08/11/2010 |
| 102 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 33 | 20 | 140 | 02/13/2010 |
| 102 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 55 | 20 | 140 | 05/10/2010 |
| 102 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 150 | 20 | 140 | 08/11/2010 |
| 102 | 0 | 生物化学 | 谷氨酰转肽酶 | IU/L | 20 | 0 | 51 | 02/13/2010 |
| 102 | 1 | 生物化学 | 谷氨酰转肽酶 | IU/L | 25 | 0 | 51 | 05/10/2010 |
| 102 | 2 | 生物化学 | 谷氨酰转肽酶 | IU/L | 25 | 0 | 51 | 08/11/2010 |
| 102 | 0 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 02/13/2010 |
| 102 | 1 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 05/10/2010 |
| 102 | 2 | 生物化学 | 直接胆红素 | mg/dL | 0.4 | 0 | 0.3 | 08/11/2010 |
| 102 | 0 | 生物化学 | 总胆红素 | mg/dL | 1.1 | 0.3 | 1.9 | 02/13/2010 |
| 102 | 1 | 生物化学 | 总胆红素 | mg/dL | 1.5 | 0.3 | 1.9 | 05/10/2010 |
| 102 | 2 | 生物化学 | 总胆红素 | mg/dL | 3.5 | 0.3 | 1.9 | 08/11/2010 |
| 102 | 0 | 生物化学 | 葡萄糖 | g/dL | 4.3 | 3.4 | 5.4 | 02/13/2010 |
| 102 | 1 | 生物化学 | 白蛋白 | g/dL | 4.1 | 3.4 | 5.4 | 05/10/2010 |
| 102 | 2 | 生物化学 | 白蛋白 | g/dL | 5.2 | 3.4 | 5.4 | 08/11/2010 |
| 102 | 0 | 生物化学 | 总蛋白 | g/dL | 6.3 | 6.0 | 8.3 | 02/13/2010 |
| 102 | 1 | 生物化学 | 总蛋白 | g/dL | 7.1 | 6.0 | 8.3 | 05/10/2010 |
| 102 | 2 | 生物化学 | 总蛋白 | g/dL | 8.3 | 6.0 | 8.3 | 08/11/2010 |
| 103 | 0 | 血液学 | 血细胞比容 | % | 54 | 35 | 49 | 05/15/2010 |
| 103 | 1 | 血液学 | 血细胞比容 | % | 33 | 35 | 49 | 08/15/2010 |
| 103 | 2 | 血液学 | 血细胞比容 | % | 52 | 35 | 49 | 11/15/2010 |
| 103 | 0 | 血液学 | 血红蛋白 | g/dL | 12.5 | 11.7 | 15.9 | 05/15/2010 |
| 103 | 1 | 血液学 | 血红蛋白 | g/dL | 12.2 | 11.7 | 15.9 | 08/15/2010 |
| 103 | 2 | 血液学 | 血红蛋白 | g/dL | 14.3 | 11.7 | 15.9 | 11/15/2010 |
| 103 | 0 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 19 | 10 | 34 | 05/15/2010 |
| 103 | 1 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 41 | 10 | 34 | 08/15/2010 |
| 103 | 2 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 34 | 10 | 34 | 11/15/2010 |
| 103 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 13 | 5 | 35 | 05/15/2010 |
| 103 | 1 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 22 | 5 | 35 | 08/15/2010 |
| 103 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 34 | 5 | 35 | 11/15/2010 |
| 103 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 33 | 20 | 140 | 05/15/2010 |
| 103 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 120 | 20 | 140 | 08/15/2010 |
| 103 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 10 | 20 | 140 | 11/15/2010 |
| 103 | 0 | 生物化学 | 谷氨酰转肽酶 | IU/L | 5 | 0 | 51 | 05/15/2010 |
| 103 | 1 | 生物化学 | 谷氨酰转肽酶 | IU/L | 25 | 0 | 51 | 08/15/2010 |
| 103 | 2 | 生物化学 | 谷氨酰转肽酶 | IU/L | 33 | 0 | 51 | 11/15/2010 |
| 103 | 0 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 05/15/2010 |
| 103 | 1 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 08/15/2010 |
| 103 | 2 | 生物化学 | 直接胆红素 | mg/dL | 0.2 | 0 | 0.3 | 11/15/2010 |
| 103 | 0 | 生物化学 | 总胆红素 | mg/dL | 1.1 | 0.3 | 1.9 | 05/15/2010 |
| 103 | 1 | 生物化学 | 总胆红素 | mg/dL | 1.5 | 0.3 | 1.9 | 08/15/2010 |
| 103 | 2 | 生物化学 | 总胆红素 | mg/dL | 2.7 | 0.3 | 1.9 | 11/15/2010 |
| 103 | 0 | 生物化学 | 白蛋白 | g/dL | 3.3 | 3.4 | 5.4 | 05/15/2010 |
| 103 | 1 | 生物化学 | 白蛋白 | g/dL | 4.2 | 3.4 | 5.4 | 08/15/2010 |
| 103 | 2 | 生物化学 | 白蛋白 | g/dL | 5.3 | 3.4 | 5.4 | 11/15/2010 |
| 103 | 0 | 生物化学 | 总蛋白 | g/dL | 6.2 | 6.0 | 8.3 | 05/15/2010 |
| 103 | 1 | 生物化学 | 总蛋白 | g/dL | 7.1 | 6.0 | 8.3 | 08/15/2010 |
| 103 | 2 | 生物化学 | 总蛋白 | g/dL | 8.4 | 6.0 | 8.3 | 11/15/2010 |
| 104 | 0 | 血液学 | 血细胞比容 | % | 50 | 35 | 49 | 01/02/2010 |
| 104 | 1 | 血液学 | 血细胞比容 | % | 42 | 35 | 49 | 04/03/2010 |
| 104 | 2 | 血液学 | 血细胞比容 | % | 42 | 35 | 49 | 07/04/2010 |
| 104 | 0 | 血液学 | 血红蛋白 | g/dL | 13.0 | 11.7 | 15.9 | 01/02/2010 |
| 104 | 1 | 血液学 | 血红蛋白 | g/dL | 13.3 | 11.7 | 15.9 | 04/03/2010 |
| 104 | 2 | 血液学 | 血红蛋白 | g/dL | 13.8 | 11.7 | 15.9 | 07/04/2010 |
| 104 | 0 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 22 | 10 | 34 | 01/02/2010 |
| 104 | 1 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 23 | 10 | 34 | 04/03/2010 |
| 104 | 2 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 22 | 10 | 34 | 07/04/2010 |
| 104 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 12 | 5 | 35 | 01/02/2010 |
| 104 | 1 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 22 | 5 | 35 | 04/03/2010 |
| 104 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 23 | 5 | 35 | 07/04/2010 |
| 104 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 30 | 20 | 140 | 01/02/2010 |
| 104 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 37 | 20 | 140 | 04/03/2010 |
| 104 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 40 | 20 | 140 | 07/04/2010 |
| 104 | 0 | 生物化学 | 谷氨酰转肽酶 | IU/L | 34 | 0 | 51 | 01/02/2010 |
| 104 | 1 | 生物化学 | 谷氨酰转肽酶 | IU/L | 22 | 0 | 51 | 04/03/2010 |
| 104 | 2 | 生物化学 | 谷氨酰转肽酶 | IU/L | 34 | 0 | 51 | 07/04/2010 |
| 104 | 0 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 01/02/2010 |
| 104 | 1 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 04/03/2010 |
| 104 | 2 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 07/04/2010 |
| 104 | 0 | 生物化学 | 总胆红素 | mg/dL | 1.3 | 0.3 | 1.9 | 01/02/2010 |
| 104 | 1 | 生物化学 | 总胆红素 | mg/dL | 1.5 | 0.3 | 1.9 | 04/03/2010 |
| 104 | 2 | 生物化学 | 总胆红素 | mg/dL | 1.8 | 0.3 | 1.9 | 07/04/2010 |
| 104 | 0 | 生物化学 | 白蛋白 | g/dL | 3.6 | 3.4 | 5.4 | 01/02/2010 |
| 104 | 1 | 生物化学 | 白蛋白 | g/dL | 4.6 | 3.4 | 5.4 | 04/03/2010 |
| 104 | 2 | 生物化学 | 白蛋白 | g/dL | 5.3 | 3.4 | 5.4 | 07/04/2010 |
| 104 | 0 | 生物化学 | 总蛋白 | g/dL | 6.2 | 6.0 | 8.3 | 01/02/2010 |
| 104 | 1 | 生物化学 | 总蛋白 | g/dL | 7.2 | 6.0 | 8.3 | 04/03/2010 |
| 104 | 2 | 生物化学 | 总蛋白 | g/dL | 8.3 | 6.0 | 8.3 | 07/04/2010 |
| 105 | 0 | 血液学 | 血细胞比容 | % | 39 | 35 | 49 | 07/20/2010 |
| 105 | 1 | 血液学 | 血细胞比容 | % | 35 | 35 | 49 | 07/20/2010 |
| 105 | 2 | 血液学 | 血细胞比容 | % | 37 | 35 | 49 | 10/19/2010 |
| 105 | 0 | 血液学 | 血红蛋白 | g/dL | 13.0 | 11.7 | 15.9 | 07/20/2010 |
| 105 | 1 | 血液学 | 血红蛋白 | g/dL | 11.7 | 11.7 | 15.9 | 07/20/2010 |
| 105 | 2 | 血液学 | 血红蛋白 | g/dL | 14.2 | 11.7 | 15.9 | 10/19/2010 |
| 105 | 0 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 22 | 10 | 34 | 07/20/2010 |
| 105 | 1 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 22 | 10 | 34 | 04/20/2010 |
| 105 | 2 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 23 | 10 | 34 | 07/20/2010 |
| 105 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 22 | 5 | 35 | 07/20/2010 |
| 105 | 1 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 22 | 5 | 35 | 04/20/2010 |
| 105 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 23 | 5 | 35 | 07/20/2010 |
| 105 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 30 | 20 | 140 | 04/20/2010 |
| 105 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 37 | 20 | 140 | 07/20/2010 |
| 105 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 100 | 20 | 140 | 10/19/2010 |
| 105 | 0 | 生物化学 | 谷氨酰转肽酶 | IU/L | 34 | 0 | 51 | 04/20/2010 |
| 105 | 1 | 生物化学 | 谷氨酰转肽酶 | IU/L | 22 | 0 | 51 | 07/20/2010 |
| 105 | 2 | 生物化学 | 谷氨酰转肽酶 | IU/L | 34 | 0 | 51 | 10/19/2010 |
| 105 | 0 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 04/20/2010 |
| 105 | 1 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 07/20/2010 |
| 105 | 2 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 10/19/2010 |
| 105 | 0 | 生物化学 | 总胆红素 | mg/dL | 1.3 | 0.3 | 1.9 | 04/20/2010 |
| 105 | 1 | 生物化学 | 总胆红素 | mg/dL | 1.5 | 0.3 | 1.9 | 07/20/2010 |
| 105 | 2 | 生物化学 | 总胆红素 | mg/dL | 1.8 | 0.3 | 1.9 | 10/19/2010 |
| 105 | 0 | 生物化学 | 白蛋白 | g/dL | 3.6 | 3.4 | 5.4 | 04/20/2010 |
| 105 | 1 | 生物化学 | 白蛋白 | g/dL | 3.3 | 3.4 | 5.4 | 07/20/2010 |
| 105 | 2 | 生物化学 | 白蛋白 | g/dL | 3.5 | 3.4 | 5.4 | 10/19/2010 |
| 105 | 0 | 生物化学 | 总蛋白 | g/dL | 6.2 | 6.0 | 8.3 | 04/20/2010 |
| 105 | 1 | 生物化学 | 总蛋白 | g/dL | 7.2 | 6.0 | 8.3 | 07/20/2010 |
| 105 | 2 | 生物化学 | 总蛋白 | g/dL | 8.3 | 6.0 | 8.3 | 10/19/2010 |
| 106 | 0 | 血液学 | 血细胞比容 | % | 53 | 35 | 49 | 04/01/2010 |
| 106 | 1 | 血液学 | 血细胞比容 | % | 50 | 35 | 49 | 07/05/2010 |
| 106 | 2 | 血液学 | 血细胞比容 | % | 53 | 35 | 49 | 10/10/2010 |
| 106 | 0 | 血液学 | 血红蛋白 | g/dL | 17.0 | 11.7 | 15.9 | 04/01/2010 |
| 106 | 1 | 血液学 | 血红蛋白 | g/dL | 12.3 | 11.7 | 15.9 | 07/05/2010 |
| 106 | 2 | 血液学 | 血红蛋白 | g/dL | 12.9 | 11.7 | 15.9 | 10/10/2010 |
| 106 | 0 | 血液学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 32 | 10 | 34 | 07/05/2010 |
| 106 | 2 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 36 | 10 | 34 | 10/10/2010 |
| 106 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 13 | 5 | 35 | 04/01/2010 |
| 106 | 1 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 24 | 5 | 35 | 07/05/2010 |
| 106 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 29 | 5 | 35 | 10/10/2010 |
| 106 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 30 | 20 | 140 | 04/01/2010 |
| 106 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 50 | 20 | 140 | 07/05/2010 |
| 106 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 90 | 20 | 140 | 10/10/2010 |
| 106 | 0 | 生物化学 | 谷氨酰转肽酶 | IU/L | 33 | 0 | 51 | 04/01/2010 |
| 106 | 1 | 生物化学 | 谷氨酰转肽酶 | IU/L | 66 | 0 | 51 | 07/05/2010 |
| 106 | 2 | 生物化学 | 谷氨酰转肽酶 | IU/L | 60 | 0 | 51 | 10/10/2010 |
| 106 | 0 | 生物化学 | 直接胆红素 | mg/dL | 0.2 | 0 | 0.3 | 04/01/2010 |
| 106 | 1 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 07/05/2010 |
| 106 | 2 | 生物化学 | 直接胆红素 | mg/dL | 0.2 | 0 | 0.3 | 10/10/2010 |
| 106 | 0 | 生物化学 | 总胆红素 | mg/dL | 1.4 | 0.3 | 1.9 | 04/01/2010 |
| 106 | 1 | 生物化学 | 总胆红素 | mg/dL | 1.6 | 0.3 | 1.9 | 07/05/2010 |
| 106 | 2 | 生物化学 | 总胆红素 | mg/dL | 1.7 | 0.3 | 1.9 | 10/10/2010 |
| 106 | 0 | 生物化学 | 白蛋白 | g/dL | 3.9 | 3.4 | 5.4 | 04/01/2010 |
| 106 | 1 | 生物化学 | 白蛋白 | g/dL | 3.4 | 3.4 | 5.4 | 07/05/2010 |
| 106 | 2 | 生物化学 | 白蛋白 | g/dL | 3.5 | 3.4 | 5.4 | 10/10/2010 |
| 106 | 0 | 生物化学 | 总蛋白 | g/dL | 6.0 | 6.0 | 8.3 | 04/01/2010 |
| 106 | 1 | 生物化学 | 总蛋白 | g/dL | 7.1 | 6.0 | 8.3 | 07/05/2010 |
| 106 | 2 | 生物化学 | 总蛋白 | g/dL | 8.8 | 6.0 | 8.3 | 10/10/2010 |
| 201 | 0 | 血液学 | 血细胞比容 | % | 48 | 35 | 49 | 06/10/2010 |
| 201 | 1 | 血液学 | 血细胞比容 | % | 59 | 35 | 49 | 09/09/2010 |
| 201 | 2 | 血液学 | 血细胞比容 | % | 60 | 35 | 49 | 12/12/2010 |
| 201 | 0 | 血液学 | 血红蛋白 | g/dL | 15.0 | 11.7 | 15.9 | 06/10/2010 |



| ID | 序号 | 领域 | 检验项目 | 单位 | 数值1 | 数值2 | 数值3 | 日期 |
|---|---|---|---|---|---|---|---|---|
| 201 | 1 | 血液学 | 血红蛋白 | g/dL | 14.3 | 11.7 | 15.9 | 09/09/2010 |
| 201 | 2 | 血液学 | 血红蛋白 | g/dL | 19.1 | 11.7 | 15.9 | 12/12/2010 |
| 201 | 0 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 20 | 10 | 34 | 06/10/2010 |
| 201 | 1 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 21 | 10 | 34 | 09/09/2010 |
| 201 | 2 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 20 | 10 | 34 | 12/12/2010 |
| 201 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 13 | 5 | 35 | 06/10/2010 |
| 201 | 1 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 20 | 5 | 35 | 09/09/2010 |
| 201 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 39 | 5 | 35 | 12/12/2010 |
| 201 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 32 | 20 | 140 | 06/10/2010 |
| 201 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 33 | 20 | 140 | 09/09/2010 |
| 201 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 111 | 20 | 140 | 12/12/2010 |
| 201 | 0 | 生物化学 | 谷氨酰转肽酶 (GGTP) | IU/L | 32 | 0 | 51 | 06/10/2010 |
| 201 | 1 | 生物化学 | 谷氨酰转肽酶 (GGTP) | IU/L | 33 | 0 | 51 | 09/09/2010 |
| 201 | 2 | 生物化学 | 谷氨酰转肽酶 (GGTP) | IU/L | 33 | 0 | 51 | 12/12/2010 |
| 201 | 0 | 生物化学 | 直接胆红素 | mg/dL | 0.09 | 0 | 0.3 | 06/10/2010 |
| 201 | 1 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 09/09/2010 |
| 201 | 2 | 生物化学 | 直接胆红素 | mg/dL | 0.2 | 0 | 0.3 | 12/12/2010 |
| 201 | 0 | 生物化学 | 总胆红素 | mg/dL | 1.4 | 0.3 | 1.9 | 06/10/2010 |
| 201 | 1 | 生物化学 | 总胆红素 | mg/dL | 1.7 | 0.3 | 1.9 | 09/09/2010 |
| 201 | 2 | 生物化学 | 总胆红素 | mg/dL | 1.3 | 0.3 | 1.9 | 12/12/2010 |
| 201 | 0 | 生物化学 | 白蛋白 | g/dL | 3.3 | 3.4 | 5.4 | 06/10/2010 |
| 201 | 1 | 生物化学 | 白蛋白 | g/dL | 4.9 | 3.4 | 5.4 | 09/09/2010 |
| 201 | 2 | 生物化学 | 白蛋白 | g/dL | 4.2 | 3.4 | 5.4 | 12/12/2010 |
| 201 | 0 | 生物化学 | 总蛋白 | g/dL | 6.3 | 6.0 | 8.3 | 06/10/2010 |
| 201 | 1 | 生物化学 | 总蛋白 | g/dL | 7.4 | 6.0 | 8.3 | 09/09/2010 |
| 201 | 2 | 生物化学 | 总蛋白 | g/dL | 8.9 | 6.0 | 8.3 | 12/12/2010 |
| 202 | 0 | 血液学 | 血细胞比容 | % | 41 | 35 | 49 | 01/23/2010 |
| 202 | 1 | 血液学 | 血细胞比容 | % | 52 | 35 | 49 | 04/20/2010 |
| 202 | 2 | 血液学 | 血细胞比容 | % | 48 | 35 | 49 | 07/20/2010 |
| 202 | 0 | 血液学 | 血红蛋白 | g/dL | 15.1 | 11.7 | 15.9 | 01/23/2010 |
| 202 | 1 | 血液学 | 血红蛋白 | g/dL | 18.2 | 11.7 | 15.9 | 04/20/2010 |
| 202 | 2 | 血液学 | 血红蛋白 | g/dL | 17.7 | 11.7 | 15.9 | 07/20/2010 |
| 202 | 0 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 22 | 10 | 34 | 01/23/2010 |
| 202 | 1 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 23 | 10 | 34 | 04/20/2010 |
| 202 | 2 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 22 | 10 | 34 | 07/20/2010 |
| 202 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 12 | 5 | 35 | 01/23/2010 |
| 202 | 1 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 22 | 5 | 35 | 04/20/2010 |
| 202 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 23 | 5 | 35 | 07/20/2010 |
| 202 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 30 | 20 | 140 | 01/23/2010 |
| 202 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 37 | 20 | 140 | 04/20/2010 |
| 202 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 100 | 20 | 140 | 07/20/2010 |
| 202 | 0 | 生物化学 | 谷氨酰转肽酶 (GGTP) | IU/L | 34 | 0 | 51 | 01/23/2010 |
| 202 | 1 | 生物化学 | 谷氨酰转肽酶 (GGTP) | IU/L | 22 | 0 | 51 | 04/20/2010 |
| 202 | 2 | 生物化学 | 谷氨酰转肽酶 (GGTP) | IU/L | 34 | 0 | 51 | 07/20/2010 |
| 202 | 0 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 01/23/2010 |
| 202 | 1 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 04/20/2010 |
| 202 | 2 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 07/20/2010 |
| 202 | 0 | 生物化学 | 总胆红素 | mg/dL | 1.3 | 0.3 | 1.9 | 01/23/2010 |
| 202 | 1 | 生物化学 | 总胆红素 | mg/dL | 1.5 | 0.3 | 1.9 | 04/20/2010 |
| 202 | 2 | 生物化学 | 总胆红素 | mg/dL | 1.8 | 0.3 | 1.9 | 07/20/2010 |
| 202 | 0 | 生物化学 | 白蛋白 | g/dL | 3.6 | 3.4 | 5.4 | 01/23/2010 |
| 202 | 1 | 生物化学 | 白蛋白 | g/dL | 4.3 | 3.4 | 5.4 | 04/20/2010 |
| 202 | 2 | 生物化学 | 白蛋白 | g/dL | 5.3 | 3.4 | 5.4 | 07/20/2010 |
| 202 | 0 | 生物化学 | 总蛋白 | g/dL | 6.2 | 6.0 | 8.3 | 01/23/2010 |
| 202 | 1 | 生物化学 | 总蛋白 | g/dL | 7.2 | 6.0 | 8.3 | 04/20/2010 |
| 202 | 2 | 生物化学 | 总蛋白 | g/dL | 8.3 | 6.0 | 8.3 | 07/20/2010 |
| 203 | 0 | 血液学 | 血细胞比容 | % | 39 | 35 | 49 | 06/10/2010 |
| 203 | 1 | 血液学 | 血细胞比容 | % | 53 | 35 | 49 | 09/01/2010 |
| 203 | 2 | 血液学 | 血细胞比容 | % | 57 | 35 | 49 | 11/28/2010 |
| 203 | 0 | 血液学 | 血红蛋白 | g/dL | 13.0 | 11.7 | 15.9 | 06/10/2010 |
| 203 | 1 | 血液学 | 血红蛋白 | g/dL | 17.3 | 11.7 | 15.9 | 09/01/2010 |
| 203 | 2 | 血液学 | 血红蛋白 | g/dL | 17.3 | 11.7 | 15.9 | 11/28/2010 |
| 203 | 0 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 17 | 10 | 34 | 06/10/2010 |
| 203 | 1 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 10 | 10 | 34 | 09/01/2010 |
| 203 | 2 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 33 | 10 | 34 | 11/28/2010 |
| 203 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 8 | 5 | 35 | 06/10/2010 |
| 203 | 1 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 12 | 5 | 35 | 09/01/2010 |
| 203 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 22 | 5 | 35 | 11/28/2010 |
| 203 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 22 | 20 | 140 | 06/10/2010 |
| 203 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 33 | 20 | 140 | 09/01/2010 |
| 203 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 56 | 20 | 140 | 11/28/2010 |
| 203 | 0 | 生物化学 | 谷氨酰转肽酶 (GGT) | IU/L | 12 | 0 | 51 | 06/10/2010 |
| 203 | 1 | 生物化学 | 谷氨酰转肽酶 (GGT) | IU/L | 33 | 0 | 51 | 09/01/2010 |
| 203 | 2 | 生物化学 | 谷氨酰转肽酶 (GGT) | IU/L | 29 | 0 | 51 | 11/28/2010 |
| 203 | 0 | 生物化学 | 直接胆红素 | mg/dL | 0.1 | 0 | 0.3 | 06/10/2010 |
| 203 | 1 | 生物化学 | 直接胆红素 | mg/dL | 0.2 | 0 | 0.3 | 09/01/2010 |
| 203 | 2 | 生物化学 | 直接胆红素 | mg/dL | 0.3 | 0 | 0.3 | 11/28/2010 |
| 203 | 0 | 生物化学 | 总胆红素 | mg/dL | 1.0 | 0.3 | 1.9 | 06/10/2010 |
| 203 | 1 | 生物化学 | 总胆红素 | mg/dL | 0.4 | 0.3 | 1.9 | 09/01/2010 |
| 203 | 2 | 生物化学 | 总胆红素 | mg/dL | 1.2 | 0.3 | 1.9 | 11/28/2010 |
| 203 | 0 | 生物化学 | 白蛋白 | g/dL | 3.6 | 3.4 | 5.4 | 06/10/2010 |
| 203 | 1 | 生物化学 | 白蛋白 | g/dL | 4.8 | 3.4 | 5.4 | 09/01/2010 |
| 203 | 2 | 生物化学 | 白蛋白 | g/dL | 5.4 | 3.4 | 5.4 | 11/28/2010 |
| 203 | 0 | 生物化学 | 总蛋白 | g/dL | 6.3 | 6.0 | 8.3 | 06/10/2010 |
| 203 | 1 | 生物化学 | 总蛋白 | g/dL | 7.4 | 6.0 | 8.3 | 09/01/2010 |
| 203 | 2 | 生物化学 | 总蛋白 | g/dL | 8.4 | 6.0 | 8.3 | 11/28/2010 |
| 204 | 0 | 血液学 | 血细胞比容 | % | 38 | 35 | 49 | 02/03/2010 |
| 204 | 1 | 血液学 | 血细胞比容 | % | 40 | 35 | 49 | 05/04/2010 |
| 204 | 2 | 血液学 | 血细胞比容 | % | 44 | 35 | 49 | 08/05/2010 |
| 204 | 0 | 血液学 | 血红蛋白 | g/dL | 11.2 | 11.7 | 15.9 | 02/03/2010 |
| 204 | 1 | 血液学 | 血红蛋白 | g/dL | 12.2 | 11.7 | 15.9 | 05/04/2010 |
| 204 | 2 | 血液学 | 血红蛋白 | g/dL | 17.3 | 11.7 | 15.9 | 08/05/2010 |
| 204 | 0 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 20 | 10 | 34 | 02/03/2010 |
| 204 | 1 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 33 | 10 | 34 | 05/04/2010 |
| 204 | 2 | 生物化学 | 天门冬氨酸氨基转移酶 (AST/SGOT) | IU/L | 45 | 10 | 34 | 08/05/2010 |
| 204 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 10 | 5 | 35 | 02/03/2010 |
| 204 | 1 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 10 | 5 | 35 | 05/04/2010 |
| 204 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 20 | 5 | 35 | 08/05/2010 |
| 204 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 40 | 5 | 35 | 08/05/2010 |
| 204 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 30 | 20 | 140 | 02/03/2010 |
| 204 | 0 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 32 | 5 | 35 | 02/03/2010 |
| 204 | 2 | 生物化学 | 丙氨酸氨基转移酶 (ALT/SGPT) | IU/L | 32 | 20 | 140 | 02/03/2010 |
| 204 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 40 | 20 | 140 | 02/03/2010 |
| 204 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 32 | 20 | 140 | 05/04/2010 |
| 204 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 32 | 20 | 140 | 08/05/2010 |
| 204 | 0 | 生物化学 | 碱性磷酸酶 | IU/L | 32 | 20 | 140 | 02/03/2010 |
| 204 | 1 | 生物化学 | 碱性磷酸酶 | IU/L | 32 | 20 | 140 | 05/04/2010 |
| 204 | 2 | 生物化学 | 碱性磷酸酶 | IU/L | 32 | 20 | 140 | 08/05/2010 |
| 204 | 0 | 生物化学 | 谷氨酰转肽酶 (GGT) | IU/L | 32 | 0 | 51 | 02/03/2010 |




### pain scores 数据集

```
204 1 CHEMISTRY GCTP IU/L 21 0 51 05/04/2010
204 2 CHEMISTRY GCTP IU/L 33 0 51 08/05/2010
204 0 CHEMISTRY DIRECT BILI mg/dL 0.2 0 0.3 02/03/2010
204 1 CHEMISTRY DIRECT BILI mg/dL 0.1 0 0.3 05/04/2010
204 2 CHEMISTRY DIRECT BILI mg/dL 0.2 0 0.3 08/05/2010
204 0 CHEMISTRY TOTAL BILI mg/dL 1.6 0.3 1.9 02/03/2010
204 1 CHEMISTRY TOTAL BILI mg/dL 1.2 0.3 1.9 05/04/2010
204 2 CHEMISTRY TOTAL BILI mg/dL 1.8 0.3 1.9 08/05/2010
204 0 CHEMISTRY ALBUMIN g/dL 3.6 3.4 5.4 02/03/2010
204 1 CHEMISTRY ALBUMIN g/dL 4.2 3.4 5.4 05/04/2010
204 2 CHEMISTRY ALBUMIN g/dL 5.1 3.4 5.4 08/05/2010
204 0 CHEMISTRY TOTAL PROT g/dL 6.3 6.0 8.3 02/03/2010
204 1 CHEMISTRY TOTAL PROT g/dL 7.4 6.0 8.3 05/04/2010
204 2 CHEMISTRY TOTAL PROT g/dL 8.2 6.0 8.3 08/05/2010
;
run;
```

```
**** INPUT SAMPLE EFFICACY PAIN DATA;
data source.pain;
label subject = "Subject Number"
      randomizedt = "Baseline visit date"
      month3dt = "Month 3 visit date"
      month6dt = "Month 6 visit date"
      painbase = "Pain score at baseline: 0=none, 1=mild, 2=moderate, 3=severe"
      pain3mo = "Pain score at 3 months: 0=none, 1=mild, 2=moderate, 3=severe"
      pain6mo = "Pain score at 6 months: 0=none, 1=mild, 2=moderate, 3=severe"
      uniqueid = "Company Wide Subject ID";
input subject randomizedt mmddyy10. +1 month3dt mmddyy10. +1 month6dt
      mmddyy10. painbase pain3mo pain6mo;
uniqueid = 'UNI' || put(subject,3.);
format randomizedt month3dt month6dt mmddyy10.;
datalines;
101 02/04/2010 07/03/2010 10/10/2010 3 2 1
102 05/02/2010 05/10/2010 08/11/2010 3 3 1
103 05/15/2010 08/15/2010 11/15/2010 3 3 0
104 01/02/2010 04/03/2010 07/04/2010 2 0 0
105 04/20/2010 07/20/2010 10/19/2010 3 3 1
106 04/01/2010 07/05/2010 10/10/2010 3 0 0
201 06/10/2010 09/09/2010 12/12/2010 3 2 0
202 01/23/2010 04/20/2010 07/20/2010 3 1 1
203 06/10/2010 . .
204 02/03/2010 05/04/2010 08/05/2010 3 2 1
205 04/13/2010 07/12/2010 10/10/2010 3 2 3
206 07/01/2010 10/01/2010 12/28/2010 2 2 0
301 05/06/2010 08/06/2010 11/06/2010 3 3 1
302 05/12/2010 08/13/2010 11/15/2010 3 3 3
303 02/19/2010 05/17/2010 08/17/2010 3 2 1
304 05/19/2010 08/15/2010 11/20/2010 3 0 0
305 06/10/2010 09/09/2010 12/12/2010 3 3 0
306 05/23/2010 08/20/2010 11/19/2010 3 0 0
401 06/13/2010 09/11/2010 12/10/2010 3 3 3
402 01/02/2010 04/02/2010 07/10/2010 2 3 3
403 03/03/2010 06/04/2010 09/05/2010 2 3 1
404 04/23/2010 07/24/2010 10/26/2010 2 3 0
405 02/28/2010 05/25/2010 08/28/2010 3 0 0
406 06/12/2010 09/10/2010 12/09/2010 3 3 3
501 02/23/2010 05/20/2010 08/17/2010 3 0 0
502 05/27/2010 08/25/2010 11/20/2010 2 0 0
503 01/19/2010 04/20/2010 07/19/2010 1 0 0
504 06/19/2010 09/20/2010 12/20/2010 2 0 0
505 01/12/2010 04/13/2010 07/12/2010 2 0 .
506 01/06/2010 04/19/2010 07/20/2010 3 0 .
507 04/06/2010 07/03/2010 10/06/2010 3 0 0
508 02/03/2010 05/09/2010 08/11/2010 3 1 1
509 05/15/2010 08/15/2010 11/15/2010 3 2 0
510 01/12/2010 04/13/2010 07/14/2010 2 1 0
511 04/10/2010 07/10/2010 10/13/2010 3 1 1
512 04/01/2010 07/01/2010 10/01/2010 3 2 0
601 06/03/2010 09/09/2010 12/09/2010 3 1 0
602 02/28/2010 03/25/2010 06/23/2010 2 0 0
603 04/10/2010 04/12/2010 07/10/2010 2 0 0
604 03/13/2010 06/15/2010 09/15/2010 2 1 1
605 04/23/2010 07/24/2010 10/26/2010 3 3 0
606 02/22/2010 05/25/2010 08/23/2010 2 0 0
607 06/10/2010 09/10/2010 12/09/2010 3 1 0
608 02/20/2010 05/20/2010 08/17/2010 3 1 0
609 05/22/2010 08/25/2010 11/23/2010 3 3 2
610 01/09/2010 04/10/2010 07/12/2010 2 0 0
611 06/19/2010 09/21/2010 12/20/2010 3 1 1
612 03/12/2010 06/15/2010 09/16/2010 3 1 1
701 05/12/2010 08/10/2010 11/10/2010 2 0 0
702 05/19/2010 08/18/2010 11/17/2010 3 0 0
703 05/19/2010 08/20/2010 11/20/2010 3 1 0
704 06/01/2010 09/09/2010 12/10/2010 2 3 0
705 05/20/2010 08/20/2010 11/19/2010 3 1 1
706 06/12/2010 09/11/2010 12/10/2010 3 1 2
707 01/12/2010 04/12/2010 07/10/2010 2 1 1
708 03/13/2010 06/14/2010 09/15/2010 3 1 1
709 04/23/2010 07/24/2010 10/23/2010 3 1 0
710 03/16/2010 06/16/2010 09/16/2010 2 2 2
711 04/22/2010 07/22/2010 09/20/2010 2 0 0
712 06/10/2010 09/09/2010 12/09/2010 2 1 0
run;
```

## 附录 B: SDTM 元数据

- 附录 B.1 - 目录元数据 ........................223
- 附录 B.2 - 变量级元数据............................224
- 附录 B.3 - 代码表元数据 ................................226
- 附录 B.4 - 值级元数据..............................228
- 附录 B.5 - 计算方法元数据 ....................228
- 附录 B.6 - Define 头元数据 ...........................228

在本附录中，您可以看到我们在第 2 章和第 3 章中使用的 SDTM 元数据。SDTM 元数据电子表格中有六个选项卡。这些选项卡如下所示。如果您访问本书的作者页面，将发现此元数据存储在 SDTM_METADATA.xlsx 中。请参阅 support.sas.com/publishing/authors/index.html。

### 附录 B.1 - 目录元数据

| # | NAME | LABEL | RETAIN | REQUIRED | KEY | PERMALINK | LABEL | STRUCTURE | COMMENTS | CLASS | ITEM | ITEM | ITEM | ITEM |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | DM | DM | 是 | 否 | Tabulation | 人口学事件 | 每个受试者一条记录 | STUDYID, USUBJID | 事件 | ADM | | | | |
| 2 | AE | AE | 否 | 否 | Tabulation | 不良事件 | 每个受试者每个不良事件一条记录 | STUDYID, USUBJID | 特殊用途 | JID | | | | |
| 3 | SUPPAE | SUPPAE | 是 | 否 | Tabulation | AE 的补充限定符 | 每个受试者每个 AE 记录每个常量值一条记录 | STUDYID, USUBJID | 干预 | AEX | | | | |
| 4 | EX | EX | 是 | 否 | Tabulation | 暴露 | 每个受试者每次暴露每个常量值一条记录 | STUDYID, USUBJID | 干预 | AEX | | | | |
| 5 | LB | LB | 是 | 否 | Tabulation | 实验室检测结果 | 每个受试者每次实验室就诊每项检测一条记录 | STUDYID, USUBJID | 发现 | LB | | | | |
| 6 | SUPPDM | SUPPDM | 是 | 否 | Tabulation | DM 的补充限定符 | 每个受试者每个限定符一条记录 | STUDYID, USUBJID | 发现 | SUPPDM | | | | |
| 7 | TA | TA | 是 | 是 | Tabulation | 计划评分 | 每个受试者每次计划就诊一条记录 | STUDYID, USUBJID | 发现 | TA | | | | |
| 8 | TE | TE | 是 | 是 | Tabulation | 试验组别 | 每个组别每个计划组别元素一条记录 | STUDYID, USUBJID | 试验设计 | TA | | | | |
| 9 | TS | TS | 是 | 是 | Tabulation | 试验元素 | 每个计划元素一条记录 | STUDYID, USUBJID | 试验设计 | TS | | | | |
| 10 | TV | TV | 是 | 是 | Tabulation | 试验就诊 | 每个受试者每次就诊一条记录 | STUDYID, USUBJID | 试验设计 | TV | | | | |
| 11 | SUPPQUAL | SUPPQUAL | 是 | 否 | Tabulation | DM - 补充限定符 | 每个限定符 - 限定符一条记录 | STUDYID, USUBJID | 补充限定符 | SUPPQUAL | | | | |

### 附录 B.2 - 变量级元数据

| DOMAIN | VARIABLE NAME | VARIABLE LABEL | TYPE | LENGTH | LABEL | ORIGIN | DISPLAY FORMAT | COMPUTATIONAL METHOD | CODELIST NAME TERMINOLOGY | ROLE | ITEM OID | ROLE CDISC VALUES LIST STORE |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AE | AE | AE | 文本 | 20 | 研究标识符 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| AE | STUDYID | STUDYID | 文本 | 25 | 研究标识符 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| AE | DOMAIN | DOMAIN | 文本 | 2 | 域缩写 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| AE | AESEQ | AESEQ | 整数 | | 序列号 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| AE | AESPID | AESPID | 文本 | | 赞助商定义的标识符 | 派生 | | | | 是 | 主题 | ROLE.CODE |
| AE | AETERM | AETERM | 文本 | 200 | 不良事件报告术语 | 派生 | | | | 是 | 主题 | ROLE.CODE |
| AE | AEMODIFY | AEMODIFY | 文本 | 200 | 修改后的报告术语 | 派生 | | | | 是 | 同义词限定符 | ROLE.CODE |
| AE | AEDECOD | AEDECOD | 文本 | 200 | 字典派生术语 | 派生 | | AEDECOD | | 是 | 同义词限定符 | ROLE.CODE |
| AE | AEHLT | AEHLT | 文本 | 200 | HLT | CRF 第 6 页 | | HLT | | 是 | 记录限定符 | ROLE.CODE |
| AE | AEHLGT | AEHLGT | 文本 | 200 | HLGT | CRF 第 6 页 | | AEHLGT | | 是 | 记录限定符 | ROLE.CODE |
| AE | AESOC | AESOC | 文本 | 200 | 主要系统器官类别 | CRF 第 6 页 | | AESOC | | 是 | 记录限定符 | ROLE.CODE |
| AE | AESEV | AESEV | 文本 | 40 | 严重程度/强度 | CRF 第 6 页 | | AESEV | | 是 | 记录限定符 | ROLE.CODE |
| AE | AEREL | AEREL | 文本 | 40 | 因果性 | CRF 第 6 页 | | AEREL | | 是 | 记录限定符 | ROLE.CODE |
| AE | AEACN | AEACN | 文本 | 40 | 对研究治疗采取的措施 | CRF 第 6 页 | | AEACN | | 是 | 记录限定符 | ROLE.CODE |
| AE | AEACNOTH | AEACNOTH | 文本 | 200 | 采取的其他措施 | CRF 第 6 页 | | AEACNOTH | | 是 | 记录限定符 | ROLE.CODE |
| AE | AESER | AESER | 文本 | 7 | 严重不良事件 | CRF 第 6 页 | | AESER | | 是 | 时间 | ROLE.CODE |
| AE | AESEV | AESEV | 文本 | 40 | 严重程度/强度 | CRF 第 6 页 | | AESEV | | 是 | 时间 | ROLE.CODE |
| AE | AEENDTC | AEENDTC | 文本 | 20 | 不良事件结束日期/时间 | CRF 第 6 页 | | | | 是 | 时间 | ROLE.CODE |
| AE | AEENDY | AEENDY | 整数 | | 不良事件开始天数 | CRF 第 6 页 | | | | 是 | 时间 | ROLE.CODE |
| AE | AEENRF | AEENRF | 文本 | | 相对于参考期的结束 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| AE | AESTDTC | AESTDTC | 文本 | 20 | 不良事件开始日期/时间 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| AE | AESTDY | AESTDY | 整数 | | 不良事件开始天数 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| AE | AESTRF | AESTRF | 文本 | | 相对于参考期的开始 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| AE | AEUPDES | AEUPDES | 文本 | 200 | 更新描述 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| AE | AETERM | AETERM | 文本 | 25 | 非计划不良事件标识符 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| AE | AEUPDES | AEUPDES | 文本 | 25 | 更新描述 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| AE | AEUPDES | AEUPDES | 文本 | 78 | 受试者参考开始日期/时间 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| AE | RFSTDTC | RFSTDTC | 文本 | 78 | 受试者参考开始日期/时间 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| AE | RFENDTC | RFENDTC | 文本 | 78 | 受试者参考结束日期/时间 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| AE | DTHDTC | DTHDTC | 文本 | | 受试者死亡日期 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| AE | DTHFL | DTHFL | 文本 | | 受试者死亡标志 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | DM | 文本 | 20 | 出生时年龄 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | AGE | AGE | 文本 | 20 | 年龄单位 | CRF 第 1 页 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | AGEGR1 | AGEGR1 | 文本 | 5 | 年龄组 | CRF 第 1 页 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | ARM | ARM | 文本 | 20 | 计划组别 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | ARMCD | ARMCD | 文本 | 40 | 计划组别代码 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | COUNTRY | COUNTRY | 文本 | 40 | 国家 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | DTHDTC | DTHDTC | 文本 | | 受试者死亡日期 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | DTHFL | DTHFL | 文本 | | 受试者死亡标志 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | ETHNIC | ETHNIC | 文本 | 40 | 民族 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | RACE | RACE | 文本 | 40 | 种族 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | SITEID | SITEID | 文本 | 40 | 研究中心标识符 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | SUBJID | SUBJID | 文本 | 40 | 受试者标识符 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | VISITNUM | VISITNUM | 文本 | 40 | 就诊编号 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |
| DM | VISIT | VISIT | 文本 | 40 | 就诊名称 | CRF 第 1 页 | | | | 是 | 记录限定符 | ROLE.CODE |

| DOMAIN | VARIABLE NAME | VARIABLE LABEL | TYPE | LENGTH | LABEL | ORIGIN | DISPLAY FORMAT | COMPUTATIONAL METHOD | CODELIST NAME TERMINOLOGY | ROLE | ITEM OID | ROLE CDISC VALUES LIST STORE |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| DM | STUDYID | STUDYID | 文本 | 20 | 研究标识符 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| DM | DOMAIN | DOMAIN | 文本 | 2 | 域缩写 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| DM | USUBJID | USUBJID | 文本 | 25 | 唯一受试者标识符 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| DM | SUBJID | SUBJID | 文本 | 25 | 受试者标识符 | 派生 | | | | 是 | 标识符 | ROLE.CODE |
| DM | RFSTDTC | RFSTDTC | 文本 | 20 | 受试者参考开始日期/时间 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| DM | RFENDTC | RFENDTC | 文本 | 20 | 受试者参考结束日期/时间 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| DM | DTHDTC | DTHDTC | 文本 | 40 | 受试者死亡日期 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| DM | DTHFL | DTHFL | 文本 | 40 | 受试者死亡标志 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| DM | AGE | AGE | 文本 | 40 | 年龄单位 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | AGEGR1 | AGEGR1 | 文本 | 40 | 年龄组 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | ARM | ARM | 文本 | 40 | 计划组别 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | ARMCD | ARMCD | 文本 | 40 | 计划组别代码 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | COUNTRY | COUNTRY | 文本 | 40 | 国家 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | ETHNIC | ETHNIC | 文本 | 40 | 民族 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | RACE | RACE | 文本 | 40 | 种族 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | SITEID | SITEID | 文本 | 40 | 研究中心标识符 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | SUBJID | SUBJID | 文本 | 40 | 受试者标识符 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | VISITNUM | VISITNUM | 文本 | 40 | 就诊编号 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | VISIT | VISIT | 文本 | 40 | 就诊名称 | 派生 | | | | 是 | 变量限定符 | ROLE.CODE |
| DM | VISITDY | VISITDY | 整数 | | 就诊天数 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| DM | VISITNUM | VISITNUM | 文本 | 40 | 就诊编号 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| DM | VISIT | VISIT | 文本 | 40 | 就诊名称 | 派生 | | | | 是 | 时间 | ROLE.CODE |
| LB | LBTESTCD | LBTESTCD | 文本 | 20 | 实验室检查或检验代码 | 派生 | | LBTESTCD | 是 | 主题限定符 | ROLE.CODE |
| LB | LBORRES | LBORRES | 文本 | 20 | 采集的结果或发现 | 派生 | | | 是 | 结果限定符 | ROLE.CODE |
| LB | LBORRESU | LBORRESU | 文本 | 20 | 结果单位 | 派生 | | | 是 | 变量限定符 | ROLE.CODE |
| LB | LBORNRLO | LBORNRLO | 文本 | 20 | 参考范围下限 | 派生 | | | 是 | 变量限定符 | ROLE.CODE |
| LB | LBORNRHI | LBORNRHI | 文本 | 20 | 参考范围上限 | 派生 | | | 是 | 变量限定符 | ROLE.CODE |
| LB | LBSTRESC | LBSTRESC | 文本 | 20 | 标准格式中的字符结果/发现 | 派生 | | | 是 | 结果限定符 | ROLE.CODE |
| LB | LBSTRESN | LBSTRESN | 数值 | | 标准单位中的数值结果/发现 | 派生 | | | 是 | 结果限定符 | ROLE.CODE |
| LB | LBSTRESU | LBSTRESU | 文本 | 20 | 标准单位 | 派生 | | | 是 | 变量限定符 | ROLE.CODE |
| LB | LBNRLO | LBNRLO | 数值 | | 参考范围下限-标准单位 | 派生 | | | 是 | 变量限定符 | ROLE.CODE |
| LB | LBNRHI | LBNRHI | 数值 | | 参考范围上限-标准单位 | 派生 | | | 是 | 变量限定符 | ROLE.CODE |
| LB | LBSTAT | LBSTAT | 文本 | 20 | 完成状态 | 派生 | | | 是 | 记录限定符 | ROLE.CODE |
| LB | LBREASND | LBREASND | 文本 | 200 | 未执行原因 | 派生 | | | 是 | 记录限定符 | ROLE.CODE |
| LB | LBDRVFL | LBDRVFL | 文本 | 20 | 派生标志 | 派生 | | | 是 | 变量限定符 | ROLE.CODE |
| LB | LBDTC | LBDTC | 文本 | 20 | 标本采集日期/时间 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBDY | LBDY | 整数 | | 标本采集天数 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBTPT | LBTPT | 文本 | 20 | 时间点名称 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBTPTNUM | LBTPTNUM | 整数 | | 时间点编号 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBELTM | LBELTM | 文本 | 20 | 从时间点起计划经过时间 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBSEQ | LBSEQ | 整数 | | 序列号 | 派生 | | | 是 | 标识符 | ROLE.CODE |
| LB | LBSPID | LBSPID | 文本 | 200 | 赞助商定义的标识符 | 派生 | | | 是 | 主题 | ROLE.CODE |
| LB | LBDECOD | LBDECOD | 文本 | 200 | 字典派生术语 | 派生 | | LBDECOD | 是 | 同义词限定符 | ROLE.CODE |
| LB | LBHLT | LBHLT | 文本 | 200 | HLT | 派生 | | LBHLT | 是 | 记录限定符 | ROLE.CODE |
| LB | LBHLGT | LBHLGT | 文本 | 200 | HLGT | 派生 | | LBHLGT | 是 | 记录限定符 | ROLE.CODE |
| LB | LBSOC | LBSOC | 文本 | 200 | 主要系统器官类别 | 派生 | | LBSOC | 是 | 记录限定符 | ROLE.CODE |
| LB | LBSEV | LBSEV | 文本 | 40 | 严重程度/强度 | 派生 | | LBSEV | 是 | 记录限定符 | ROLE.CODE |
| LB | LBREL | LBREL | 文本 | 40 | 因果性 | 派生 | | LBREL | 是 | 记录限定符 | ROLE.CODE |
| LB | LBACN | LBACN | 文本 | 40 | 对研究治疗采取的措施 | 派生 | | LBACN | 是 | 记录限定符 | ROLE.CODE |
| LB | LBACNOTH | LBACNOTH | 文本 | 200 | 采取的其他措施 | 派生 | | LBACNOTH | 是 | 记录限定符 | ROLE.CODE |
| LB | LBSER | LBSER | 文本 | 7 | 严重不良事件 | 派生 | | LBSER | 是 | 时间 | ROLE.CODE |
| LB | LBENDTC | LBENDTC | 文本 | 20 | 不良事件结束日期/时间 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBENDY | LBENDY | 整数 | | 不良事件开始天数 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBENRF | LBENRF | 文本 | | 相对于参考期的结束 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBSTDTC | LBSTDTC | 文本 | 20 | 不良事件开始日期/时间 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBSTDY | LBSTDY | 整数 | | 不良事件开始天数 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBSTRF | LBSTRF | 文本 | | 相对于参考期的开始 | 派生 | | | 是 | 时间 | ROLE.CODE |
| LB | LBUPDES | LBUPDES | 文本 | 200 | 更新描述 | 派生 | | | 是 | 标识符 | ROLE.CODE |
| LB | LBTERM | LBTERM | 文本 | 25 | 非计划不良事件标识符 | 派生 | | | 是 | 标识符 | ROLE.CODE |
| LB | LBUPDES | LBUPDES | 文本 | 25 | 更新描述 | 派生 | | | 是 | 标识符 | ROLE.CODE |
| LB | LBUPDES | LBUPDES | 文本 | 78 | 受试者参考开始日期/时间 | CRF 第 1 页 | | | 是 | 记录限定符 | ROLE.CODE |
| LB | RFSTDTC | RFSTDTC | 文本 | 78 | 受试者参考开始日期/时间 | CRF 第 1 页 | | | 是 | 记录限定符 | ROLE.CODE |
| LB | RFENDTC | RFENDTC | 文本 | 78 | 受试者参考结束日期/时间 | CRF 第 1 页 | | | 是 | 记录限定符 | ROLE.CODE |
| LB | DTHDTC | DTHDTC | 文本 | | 受试者死亡日期 | CRF 第 1 页 | | | 是 | 记录限定符 | ROLE.CODE |
| LB | DTHFL | DTHFL | 文本 | | 受试者死亡标志 | CRF 第 1 页 | | | 是 | 记录限定符 | ROLE.CODE |




| 序号 | 域 | 变量名 | 类型 | 长度 | 标签 | 来源 | 显示格式 | 计算方法 | 编码术语 | 代码列表名称 | 是否必填 | 角色 | 角色代码/列表值/存储 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 13 | DM | STUDYID | text | 20 | 唯一研究标识符 | 创建 | 中央实验室 | | | | 否 | 主题 | ROLECODE |
| 14 | DM | DOMAIN | text | 2 | 域缩写 | 创建 | 中央实验室 | | | | 否 | 变量 | ROLECODE |
| 15 | DM | SUBJID | text | 20 | 受试者标识符 | 创建 | 中央实验室 | | | | 否 | 键 | ROLECODE |
| 16 | DM | RFSTDTC | text | 20 | 受试者参考开始日期/时间 | 采集 | 中央实验室 | | | | 否 | 记录限定词 | ROLECODE |
| 17 | DM | RFENDTC | text | 20 | 受试者参考结束日期/时间 | 采集 | 中央实验室 | | | | 否 | 记录限定词 | ROLECODE |
| 18 | DM | RFXSTDTC | text | 20 | 首次研究治疗日期/时间 | 采集 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 19 | DM | RFXENDTC | text | 20 | 最后一次研究治疗日期/时间 | 采集 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 20 | DM | RFPENDTC | text | 20 | 参与结束日期/时间 | 采集 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 21 | DM | RFICDTC | text | 20 | 知情同意日期/时间 | 采集 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 22 | DM | DMDTC | text | 20 | 收集日期/时间 | 采集 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 23 | DM | DMDY | num | 8 | 收集研究日 | 计算 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 24 | DM | SITEID | text | 20 | 研究站点标识符 | 采集 | 中央实验室 | | | | 否 | 记录限定词 | ROLECODE |
| 25 | DM | INVNAM | text | 40 | 研究者姓名 | 采集 | 中央实验室 | | | | 否 | 记录限定词 | ROLECODE |
| 26 | DM | INVNUM | text | 20 | 研究者编号 | 采集 | 中央实验室 | | | | 否 | 记录限定词 | ROLECODE |
| 27 | DM | IRC | text | 20 | 独立审查委员会 | 采集 | 中央实验室 | | | | 否 | 记录限定词 | ROLECODE |
| 28 | DM | IRCNUM | text | 20 | 独立审查委员会编号 | 采集 | 中央实验室 | | | | 否 | 记录限定词 | ROLECODE |
| 29 | DM | COUNTRY | text | 20 | 国家 | 采集 | 中央实验室 | | | | 否 | 记录限定词 | ROLECODE |
| 30 | DM | DMDTC | text | 20 | 收集日期/时间 | 采集 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 31 | DM | DMDY | num | 8 | 收集研究日 | 计算 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 32 | DM | DMDY | num | 8 | 收集研究日 | 计算 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 33 | DM | VISITNUM | num | 8 | 访视次数 | 采集 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 34 | DM | VISIT | text | 20 | 访视名称 | 采集 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 35 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | 中央实验室 | | | | 否 | 时间 | ROLECODE |
| 36 | DM | EPOCH | text | 20 | 时期标识符 | 派生 | | | | | 否 | 时间 | ROLECODE |

| 序号 | 域 | 变量名 | 类型 | 长度 | 标签 | 来源 | 显示格式 | 计算方法 | 编码术语 | 代码列表名称 | 是否必填 | 角色 | 角色代码/列表值/存储 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 37 | AE | STUDYID | text | 20 | 唯一研究标识符 | 创建 | | | | | 否 | 主题 | ROLECODE |
| 38 | AE | DOMAIN | text | 2 | 域缩写 | 创建 | | | | | 否 | 变量 | ROLECODE |
| 39 | AE | SUBJID | text | 20 | 受试者标识符 | 创建 | | | | | 否 | 键 | ROLECODE |
| 40 | AE | AESEQ | num | 8 | 序列号 | 创建 | | | | | 否 | 键 | ROLECODE |
| 41 | AE | AETERM | text | 200 | 不良事件报告术语 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 42 | AE | AEDECOD | text | 200 | 字典派生术语 | 派生 | | | | | 否 | 记录限定词 | ROLECODE |
| 43 | AE | AESEV | text | 20 | 严重程度/强度 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 44 | AE | AESER | text | 2 | 严重事件 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 45 | AE | AEACN | text | 20 | 对研究治疗采取的措施 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 46 | AE | AEACNOTH | text | 200 | 其他采取的措施 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 47 | AE | AEOUT | text | 20 | 不良事件结局 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 48 | AE | AESTDTC | text | 20 | 不良事件开始日期/时间 | 采集 | | | | | 否 | 时间 | ROLECODE |
| 49 | AE | AEENDTC | text | 20 | 不良事件结束日期/时间 | 采集 | | | | | 否 | 时间 | ROLECODE |
| 50 | AE | AESTDY | num | 8 | 不良事件开始研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 51 | AE | AEENDY | num | 8 | 不良事件结束研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |

| 序号 | 域 | 变量名 | 类型 | 长度 | 标签 | 来源 | 显示格式 | 计算方法 | 编码术语 | 代码列表名称 | 是否必填 | 角色 | 角色代码/列表值/存储 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 137 | DM | ETCD | text | 2 | | | | | | | 否 | 主题 | ROLECODE |
| 138 | DM | ETORD | text | 2 | | | | | | | 否 | 主题 | ROLECODE |
| 139 | DM | ETDTC | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 140 | DM | ETPT | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 141 | DM | ETSTDTC | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 142 | DM | ETENDTC | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 143 | DM | ETPT | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 144 | DM | ETSTDTC | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 145 | DM | ETENDTC | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 146 | DM | ETPT | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 147 | DM | ETSTDTC | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 148 | DM | ETENDTC | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 149 | DM | ETPT | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 150 | DM | ETSTDTC | text | 20 | | | | | | | 否 | 时间 | ROLECODE |
| 151 | AE | STUDYID | text | 20 | 唯一研究标识符 | 创建 | | | | | 否 | 主题 | ROLECODE |
| 152 | AE | DOMAIN | text | 2 | 域缩写 | 创建 | | | | | 否 | 变量 | ROLECODE |
| 153 | AE | SUBJID | text | 20 | 受试者标识符 | 创建 | | | | | 否 | 键 | ROLECODE |
| 154 | AE | AESEQ | num | 8 | 序列号 | 创建 | | | | | 否 | 键 | ROLECODE |
| 155 | AE | AETERM | text | 200 | 不良事件报告术语 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 156 | AE | AEDECOD | text | 200 | 字典派生术语 | 派生 | | | | | 否 | 记录限定词 | ROLECODE |
| 157 | AE | AESEV | text | 20 | 严重程度/强度 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 158 | AE | AESER | text | 2 | 严重事件 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 159 | AE | AEACN | text | 20 | 对研究治疗采取的措施 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 160 | AE | AEACNOTH | text | 200 | 其他采取的措施 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 161 | AE | AEOUT | text | 20 | 不良事件结局 | 采集 | | | | | 否 | 记录限定词 | ROLECODE |
| 162 | AE | AESTDTC | text | 20 | 不良事件开始日期/时间 | 采集 | | | | | 否 | 时间 | ROLECODE |
| 163 | AE | AEENDTC | text | 20 | 不良事件结束日期/时间 | 采集 | | | | | 否 | 时间 | ROLECODE |
| 164 | AE | AESTDY | num | 8 | 不良事件开始研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 165 | AE | AEENDY | num | 8 | 不良事件结束研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |

| 序号 | 域 | 变量名 | 类型 | 长度 | 标签 | 来源 | 显示格式 | 计算方法 | 编码术语 | 代码列表名称 | 是否必填 | 角色 | 角色代码/列表值/存储 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 265 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 266 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 267 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 268 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 269 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 270 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 271 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 272 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 273 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 274 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 275 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 276 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 277 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 278 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 279 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 280 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 281 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 282 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 283 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 284 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 285 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 286 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 287 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 288 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 289 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 290 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 291 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 292 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 293 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 294 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 295 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 296 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 297 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 298 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 299 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 300 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 301 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 302 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 303 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 304 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 305 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 306 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 307 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 308 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 309 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 310 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 311 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 312 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 313 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 314 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 315 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 316 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 317 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 318 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 319 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 320 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 321 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 322 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 323 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 324 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 325 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 326 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 327 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 328 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |
| 329 | DM | VISITDY | num | 8 | 访视研究日 | 计算 | | | | | 否 | 时间 | ROLECODE |




请注意，重要数字和注释元数据字段在变量级元数据屏幕截图中被隐藏，因为它们在电子表格中被故意留空。

### 附录 B.3 - 代码列表元数据

| 代码列表名称 | 代码 | 代码列表值 | 已翻译 | 类型 | 代码列表术语 | 代码列表版本 | 源数据集 | 源变量 | 源值 | 源注释 |
|---|---|---|---|---|---|---|---|---|---|---|
| ACN | 1 | 剂量未改变 | 剂量未改变 | 文本 | | | 不良事件 | aeactn | 1 | 数字 |
| ACN | 2 | 剂量未改变 | 剂量未改变 | 文本 | | | 不良事件 | aeactn | 2 | 数字 |
| ACN | 3 | 剂量中断 | 剂量中断 | 文本 | | | 不良事件 | aeactn | 3 | 数字 |
| ACN | 4 | 剂量减少 | 剂量减少 | 文本 | | | 不良事件 | aeactn | 4 | 数字 |
| ACN | 5 | 药物撤出 | 药物撤出 | 文本 | | | 不良事件 | aeactn | 5 | 数字 |
| ACN | 6 | 不适用 | 不适用 | 文本 | | | 不良事件 | aeactn | 6 | 数字 |
| ACN | 7 | 未知 | U | 文本 | | | 不良事件 | aeactn | 7 | 数字 |
| AEGEOSEV | | | U 未知 | 文本 | MedDRA | 7.0 | 不良事件 | aesoc | 5 | 数字 |
| AESEVCD | 1 | 轻度 | 轻度 | 文本 | MedDRA | 7.0 | | | | |
| AESEV | 1 | 无关 | 无关 | 文本 | | | 不良事件 | aerel | 1 | 数字 |
| AEREL | 2 | 可能相关 | 可能相关 | 文本 | | | 不良事件 | aerel | 2 | 数字 |
| AEREL | 3 | 很可能相关 | 很可能相关 | 文本 | | | 不良事件 | aerel | 3 | 数字 |
| AEREL | 4 | 轻度 | 1 级 | 文本 | | | 不良事件 | aerel | 4 | 数字 |
| AEREL | 5 | 中度 | 2 级 | 文本 | | | 不良事件 | aerel | 5 | 数字 |
| AEREL | 6 | 重度 | 3 级 | 文本 | | | 不良事件 | aerel | 6 | 数字 |
| AGEU | 1 | 年 | 年 | 文本 | | | 人口统计 | RACE | 1 | 数字 |
| AGEU | 2 | 月，30 毫克 | 月 | 文本 | | | 人口统计 | INV | 2 | 数字 |
| AGEU | 3 | 安慰剂 | 安慰剂 | 文本 | | | 人口统计 | trt | 3 | 数字 |
| ARMCD | 1 | 安慰剂 | 安慰剂 | 文本 | | | 人口统计 | trt | 4 | 数字 |
| ARMCD | 2 | 安慰剂 | 安慰剂 | 文本 | | | 人口统计 | trt | 5 | 数字 |
| ARM | 1 | 包衣片 | 包衣片 | 文本 | | | | | 无 | 数字 |
| DOSFRM | 2 | 片剂 | 包衣片 | 文本 | | | | | | 数字 |
| DOSFRM | 1 | 酊剂 | 酊剂 | 文本 | | | | | | 数字 |
| ECAT | 2 | 生物化学 | 生物化学 | 文本 | | | 实验室 | lbcat | 生物化学 | 字符 |
| ECAT | 1 | 血液学 | 血液学 | 文本 | | | 实验室 | lbcat | 血液学 | 字符 |
| LBNRIND | 1 | 高 | 高 | 文本 | | | | | | 数字 |
| LBNRIND | 2 | 正常 | 正常 | 文本 | | | | | | 数字 |
| LBNRIND | 3 | 正常 | 正常 | 文本 | | | | | | 数字 |
| LBTEST | 1 | 丙氨酸氨基转移酶，SGPT | 丙氨酸氨基转移酶，SGPT | 文本 | | | 实验室 | lbtest | ACT (SGPT) | 字符 |

| 代码列表名称 | 代码 | 代码列表值 | 已翻译 | 类型 | 代码列表术语 | 代码列表版本 | 源数据集 | 源变量 | 源值 | 源注释 |
|---|---|---|---|---|---|---|---|---|---|---|
| COGFL | 1 | 缺失 | 缺失 | 文本 | | | 实验室 | lbtestcd | ALB | 字符 |
| LBTEST | 2 | 碱性磷酸酶 | 碱性磷酸酶 | 文本 | | | 实验室 | lbtestcd | ALK PHOS | 字符 |
| LBTEST | 3 | 丙氨酸氨基转移酶 | 丙氨酸氨基转移酶，SGOT | 文本 | | | 实验室 | lbtestcd | ALT (SGPT) | 字符 |
| LBTEST | 4 | 总胆红素 | 总胆红素 | 文本 | | | 实验室 | lbtestcd | TOT BILI | 字符 |
| LBTEST | 5 | 直接胆红素 | 直接胆红素 | 文本 | | | 实验室 | lbtestcd | DIR BILI | 字符 |
| LBTEST | 6 | γ-谷氨酰转肽酶 | γ-谷氨酰转肽酶 | 文本 | | | 实验室 | lbtestcd | GGT | 字符 |
| LBTEST | 7 | 血红蛋白 | 血红蛋白 | 文本 | | | 实验室 | lbtestcd | HEMOGLOBIN | 字符 |
| LBTEST | 8 | 血小板 | 血小板 | 文本 | | | 实验室 | lbtestcd | PLATELETS | 字符 |
| LBTEST | 9 | 钾 | 钾 | 文本 | | | 实验室 | lbtestcd | POTASSIUM | 字符 |
| LBTEST | 10 | 蛋白 | 蛋白 | 文本 | | | 实验室 | lbtestcd | TOTAL PROT | 字符 |
| LBTEST | 11 | 钠 | 钠 | 文本 | | | 实验室 | lbtestcd | SODIUM | 字符 |
| LBTEST | 12 | 天门冬氨酸氨基转移酶 | 天门冬氨酸氨基转移酶，SGOT | 文本 | | | 实验室 | lbtestcd | AST (SGOT) | 字符 |
| LBTEST | 13 | 丙氨酸氨基转移酶 | 丙氨酸氨基转移酶，SGPT | 文本 | | | 实验室 | lbtestcd | ALT (SGPT) | 字符 |
| LBTEST | 14 | 碱性磷酸酶 | 碱性磷酸酶 | 文本 | | | 实验室 | lbtestcd | ALK PHOS | 字符 |
| LBTEST | 15 | 天门冬氨酸氨基转移酶 | 天门冬氨酸氨基转移酶，SGOT | 文本 | | | 实验室 | lbtestcd | AST (SGOT) | 字符 |
| LBTEST | 16 | 胆红素 | 胆红素 | 文本 | | | 实验室 | lbtestcd | TOTAL BILI | 字符 |
| LBTEST | 17 | γ-谷氨酰转肽酶 | γ-谷氨酰转肽酶 | 文本 | | | 实验室 | lbtestcd | GGT | 字符 |
| LBTEST | 18 | 血红蛋白 | 血红蛋白 | 文本 | | | 实验室 | lbtestcd | HEMOGLOBIN | 字符 |
| LBTEST | 19 | 血小板 | 血小板 | 文本 | | | 实验室 | lbtestcd | PLATELETS | 字符 |
| LBTEST | 20 | 钾 | 钾 | 文本 | | | 实验室 | lbtestcd | POTASSIUM | 字符 |
| LBTEST | 21 | 钠 | 钠 | 文本 | | | 实验室 | lbtestcd | SODIUM | 字符 |
| LBTEST | 22 | 蛋白 | 蛋白 | 文本 | | | 实验室 | lbtestcd | TOTAL PROT | 字符 |
| LBTEST | 23 | U | 未知 | 文本 | | | 实验室 | lbtestcd | UNKNOWN | 字符 |
| LBTEST | 24 | U | 未知 | 文本 | | | 实验室 | lbtestcd | UNKNOWN | 字符 |
| LBTEST | 25 | U | 未知 | 文本 | | | 实验室 | lbtestcd | UNKNOWN | 字符 |
| RACE | 1 | 黑人或非裔美国人 | 黑人或非裔美国人 | 文本 | | | 人口统计 | race | 5 | 字符 |
| RACE | 2 | 其他 | 其他 | 文本 | | | 人口统计 | race | 2 | 数字 |
| RACE | 3 | 未知 | 未知 | 文本 | | | 人口统计 | race | 1 | 数字 |
| ROLECD | 1 | 编码限定符 | 编码限定符 | 文本 | | | | | | 数字 |
| ROLECD | 2 | 重新认证限定符 | 重新认证限定符 | 文本 | | | | | | 数字 |
| ROLECD | 3 | 重新认证限定符 | 重新认证限定符 | 文本 | | | | | | 数字 |

| # | 核心代码列表名称 | 名称 | 核心代码列表 | 已翻译 | 类型 | 核心代码列表字典 | 核心代码列表版本 | 源数据集 | 源表 | 源表 | 源表 | 源类型 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 12 | ROLECODE | R | 角色限定符 | 角色限定符 | 文本 | | | | | | | |
| 13 | ROLECODE | P | 提示限定符 | 提示限定符 | 文本 | | | | | | | |
| 14 | ROLECODE | Q | 记录限定符 | 记录限定符 | 文本 | | | | | | | |
| 15 | ROLECODE | T | 主题 | 主题 | 文本 | | | | | | | |
| 16 | ROLECODE | V | 变量 | 变量 | 文本 | | | | | | | |
| 17 | SEX | F | 女性 | 女性 | 文本 | | | 人口统计 | 性别 | 2 | 数字 |
| 18 | SEX | M | 男性 | 男性 | 文本 | | | 人口统计 | 性别 | 1 | 数字 |
| 19 | SEX | U | 未分化 | 未分化 | 文本 | | | 人口统计 | 性别 | | |
| 20 | TISPARM | 1 | 添加至现有治疗 | 添加至现有治疗 | 文本 | | | | | | | |
| 21 | TISPARM | 2 | 添加到现有治疗 | 添加到现有治疗 | 文本 | | | | | | | |
| 22 | TISPARM | 3 | 受试者计划最大年龄 | 受试者计划最大年龄 | 文本 | | | | | | | |
| 23 | TISPARM | 4 | 受试者计划最小年龄 | 受试者计划最小年龄 | 文本 | | | | | | | |
| 24 | TISPARM | 5 | 年龄组 | 年龄组 | 文本 | | | | | | | |
| 25 | TISPARM | 6 | 剂量 | 剂量 | 文本 | | | | | | | |
| 26 | TISPARMNM | 4 | 每次给药剂量 | 每次给药剂量 | 文本 | | | | | | | |
| 27 | TISPARMNM | 5 | 每日剂量 | 每日剂量 | 文本 | | | | | | | |
| 28 | TISPARM | 7 | 计划受试者数量 | 计划受试者数量 | 文本 | | | | | | | |
| 29 | TISPARM | 8 | 计划受试者数量 | 计划受试者数量 | 文本 | | | | | | | |
| 30 | TISPARMNM | 9 | 计划受试者数量 | 计划受试者数量 | 文本 | | | | | | | |
| 31 | TISPARMNM | 10 | 给药途径 | 给药途径 | 文本 | | | | | | | |
| 32 | TISPARMNM | 11 | 研究日 | 研究日 | 文本 | | | | | | | |
| 33 | TISPARMNM | 12 | 研究日规则 | 研究日规则 | 文本 | | | | | | | |
| 34 | TISPARMNM | 13 | 研究开始方案 | 研究开始方案 | 文本 | | | | | | | |
| 35 | TISPARMNM | 14 | 受试者 | 受试者 | 文本 | | | | | | | |
| 36 | TISPARMNM | 15 | 诊断组 | 诊断组 | 文本 | | | | | | | |
| 37 | TISPARMNM | 16 | 诊断组类型 | 诊断组类型 | 文本 | | | | | | | |
| 38 | TISPARMNM | 17 | 试验标题 | 试验标题 | 文本 | | | | | | | |
| 39 | TISPARMNM | 18 | 试验标题分类 | 试验标题分类 | 文本 | | | | | | | |
| 40 | TISPARMNM | 19 | 试验类型 | 试验类型 | 文本 | | | | | | | |
| 41 | TISPARMNM | 20 | 试验类型 | 试验类型 | 文本 | | | | | | | |
| 42 | TISPARMNM | 21 | 试验主要目标 | 试验主要目标 | 文本 | | | | | | | |
| 43 | TISPARMNM | 22 | 试验次要目标 | 试验次要目标 | 文本 | | | | | | | |
| 44 | TISPARMNM | 23 | 试验次要目标 | 试验次要目标 | 文本 | | | | | | | |

| # | 核心代码列表名称 | 名称 | 核心代码列表 | 已翻译 | 类型 | 核心代码列表字典 | 核心代码列表版本 | 源数据集 | 源表 | 源表 | 源表 | 源类型 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 73 | TISPARMNM | 25 | 剂量单位 | 剂量单位 | 文本 | | | | | | | |
| 74 | TISPARMNM | 26 | 计划受试者数量 | 计划受试者数量 | 文本 | | | | | | | |
| 75 | TISPARMNM | 27 | 试验适应症 | 试验适应症 | 文本 | | | | | | | |
| 76 | TISPARMNM | 28 | 试验适应症 | 试验适应症 | 文本 | | | | | | | |
| 77 | TISPARMNM | 29 | 研究性疗法或治疗 | 研究性疗法或治疗 | 文本 | | | | | | | |
| 78 | TISPARMNM | 30 | 随机化分层 | 随机化分层 | 文本 | | | | | | | |
| 79 | TISPARMNM | 31 | 随机化分层 | 随机化分层 | 文本 | | | | | | | |
| 80 | TISPARMNM | 32 | 受试者计划最大年龄 | 受试者计划最大年龄 | 文本 | | | | | | | |
| 81 | TISPARMNM | 33 | 受试者计划最小年龄 | 受试者计划最小年龄 | 文本 | | | | | | | |
| 82 | TISPARMNM | 4 | 年龄跨度 | 年龄跨度 | 文本 | | | | | | | |
| 83 | TISPARMNM | 5 | 年龄跨度 | 年龄跨度 | 文本 | | | | | | | |
| 84 | TISPARMNM | 6 | 剂量 | 每次给药剂量 | 文本 | | | | | | | |
| 85 | TISPARMNM | 7 | PLANNUM | 计划受试者数量 | 文本 | | | | | | | |
| 86 | TISPARMNM | 8 | PLANNUM | 计划受试者数量 | 文本 | | | | | | | |
| 87 | TISPARMNM | 9 | RANDOM | 随机化试验 | 文本 | | | | | | | |
| 88 | TISPARMNM | 10 | SEX | 参与者性别 | 文本 | | | | | | | |
| 89 | TISPARMNM | 11 | STUDYPID | 研究方案 ID | 文本 | | | | | | | |
| 90 | TISPARMNM | 12 | TREATMENT | 治疗 | 文本 | | | | | | | |
| 91 | TISPARMNM | 13 | TRTGRP | 试验盲法方案 | 文本 | | | | | | | |
| 92 | TISPARMNM | 14 | TRTGRP | 试验盲法方案 | 文本 | | | | | | | |
| 93 | TISPARMNM | 15 | TDGRP | 诊断组 | 文本 | | | | | | | |
| 94 | TISPARMNM | 16 | TDGRP | 诊断组 | 文本 | | | | | | | |
| 95 | TISPARMNM | 17 | TITLE | 试验标题 | 文本 | | | | | | | |
| 96 | TISPARMNM | 18 | TTYPE | 试验类型 | 文本 | | | | | | | |
| 97 | TISPARMNM | 19 | TTYPE | 试验类型 | 文本 | | | | | | | |
| 98 | TISPARMNM | 20 | TTRT | 当前疗法或治疗 | 文本 | | | | | | | |
| 99 | TISPARMNM | 21 | TTRT | 当前疗法或治疗 | 文本 | | | | | | | |
| 100 | TISPARMNM | 22 | OBJSEC | 试验次要目标 | 文本 | | | | | | | |
| 101 | TISPARMNM | 23 | OBJSEC | 试验次要目标 | 文本 | | | | | | | |
| 102 | TISPARMNM | 23 | SPONSOR | 临床研究目标、研究赞助商、赞助商 | 文本 | | | | | | | |





| COLUMNNAME | NAME | CODELISTVALUE | TRANSLATED | TYPE | CODELISTDICTIONARY | CODELISTVERSION | ... |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TRTPARMD | 29 | COMPTRT | 比较治疗名称 | TEXT | | | |
| TRTPARMN | 25 | DOSE | 剂量单位 | TEXT | | | |
| TRTPARMN | 27 | DOSEFRQ | 剂量频率 | TEXT | | | |
| TRTPARMN | 27 | INDIC | 试验适应症 | TEXT | | | |
| TRTPARMN | 27 | PARCAT1 | 参数类别 1 | TEXT | | | |
| TRTPARMN | 27 | PARCAT2 | 参数类别或治疗 | TEXT | | | |
| TRTPARMN | 29 | RANDSDAT | 随机化日期 | TEXT | | | |
| TRTPARMN | 29 | RANDSTDY | 随机化相对天数 | TEXT | | | |
| RATE | 1 | % | 百分比 | TEXT | | labs | columns | % | character |
| RATE | 1 | /uL | 每微升细胞数 | TEXT | | labs | cells | /uL | character |
| UNIT | 1 | /L | 每升国际单位 | TEXT | | labs | cells | /uL | character |
| UNIT | 4 | mg/L | 每分升毫克 | TEXT | | labs | cells | mg/dL | character |
| UNIT | 1 | Baseline | 基线 | TEXT | | | |
| VISIT | 1 | Baseline | 基线 | TEXT | | labs | month | 5 | number |
| VISIT | 1 & 6 个月 | 第 6 个月 | 第 6 个月 | TEXT | | labs | month | 5 | number |

### 附录 B.4 - 值级元数据

| VALUELEVELSTD | VARIABLENAME | TYPE | LENGTH | LABELS | SIGNIFICANTDIGITS | ORIGIN | CORE | DISPLAYFORMAT | COMPUTATIONMETHOD | CODELISTNAME | MANDATORY | ROLE | ROLECODELIST |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| LETTERTOVALUE | AGE | Num | | | | | | | | | | 否 | |
| LETTERTOVALUE | AGE | Num | | | | | | | | | | 否 | |
| LETTERTOVALUE | ALT | Num | | | | | | | | | | 否 | |
| LETTERTOVALUE | AET | Num | | | | | | | | | | 否 | |
| LETTERTOVALUE | AET | Num | | | | | | | | | | 否 | |
| LETTERTOVALUE | BMI | Num | | | | | | | | | | 否 | |
| LETTERTOVALUE | BMI | Num | | | | | | | | | | 否 | |
| LETTERTOVALUE | HCT | Num | | | | | | | | | | 否 | |
| LETTERTOVALUE | HGB | Num | | | | | | | | | | 否 | |
| LETTERTOVALUE | WBC | Num | | | | | | | | | | 否 | |

### 附录 B.5 - 计算方法元数据

| COMPUTATIONMETHODOID | COMPUTATIONMETHOD |
| :--- | :--- |
| AGECALCULATION | integer value of (BRTHDTD - RFSTDTC)/365.25 |

### 附录 B.6 - 定义头元数据

| FILEOID | STUDYOID | STUDYNAME | STUDYDESCRIPTION | PROTOCOLNAME | STANDARD | VERSION | SCHEMA-LOCATION | STYLESHEET |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| XY123 | 123 | XY123 | 慢性疼痛镇痛治疗的 IIb 期双盲、多中心、安慰剂对照、平行组试验 | XY123 | SDTM | 3.1.2 | http://www.cdisc.org/.../sdm-v1.2 define-1-0.xsd | define1-0.0.xsl |

## 附录 C: ADaM 元数据

- 附录 C.1 - 定义头元数据
- 附录 C.2 - 目录元数据
- 附录 C.3 - 变量级元数据
- 附录 C.4 - 参数级元数据
- 附录 C.5 - 计算方法元数据
- 附录 C.6 - 代码列表元数据
- 附录 C.7 - 分析结果元数据
- 附录 C.8 - 外部链接元数据

在本附录中，您可以看到我们在第 6 章中使用的 ADaM 元数据。ADaM 元数据电子表格中有八个选项卡。这些选项卡如下所示。如果您访问本书的作者页面，将发现此元数据存储在 ADAM_METADATA.xlsx 中。请参阅 support.sas.com/publishing/authors/index.html。

### 附录 C.1 - 定义头元数据

| A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|
| FILEID | STUDYID | STUDYNAME | STUDYDESCRIPTION | PROTOCOLNAME | STANDARD | VERSION | GENERALLOCATION | STYLESHEET |
| XY71203 | 123 | XY71203 | 慢性疼痛镇痛治疗的 3B 期双盲、多中心、安慰剂对照、平行组试验 | XY71203 | ADaM | 1.2 | http://www.cdisc.org/sdtm/v1.2 util/adamres-draft2.xsd | stylesheet-f1 updated-html.xsl |

### 附录 C.2 - 目录元数据

| # | XML NAME | SAS VARIABLE NAME | REPEATING | REQUIRED | METADATA LABEL | STRUCTURE | DOMAINS | CLASS | ARCHIVE LOCATION | DOCUMENTATION |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ADAE | ADAE | 是 | 否 | 不良事件 | ADAE - 每个受试者每个不良事件一条记录 | STUDYID, USUBJID | AEDECOD | AE | ADAE | 从 AE 领域派生的主数据集 |
| 2 | ADSL | ADSL | 否 | 是 | 受试者层级分析数据集 | ADSL - 每个受试者一条记录 | STUDYID, USUBJID | ADSL | ADSL | 从 DM 领域派生的主数据集 |
| 3 | ADEF | ADEF | 是 | 否 | 疗效分析数据集 | 每个受试者每个分析参数一条记录 | STUDYID, USUBJID | EOS | ADEF | 从 CE 领域派生的主数据集 |
| 4 | ADTTE | ADTTE | 否 | 否 | 时间至事件分析数据集 | 每个受试者一条记录 | STUDYID, USUBJID | EOS | ADTTE | 从 ADAE 派生的主数据集 |

### 附录 C.3 - 变量级元数据

| # | DOMAIN | VARIABLE NAME | VARIABLE LABEL | TYPE | LENGTH | LABEL | KEY SEQUENCE | SORT | COMMENT | SUPPQUAL | FORMAT | COMPUTATION | CODELIST | NAME | MAPPING |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ADAE | STUDYID | 研究标识符 | text | 20 | 研究标识符 | | | | | | | | 是 |
| 2 | ADAE | USUBJID | 唯一受试者标识符 | text | 42 | 唯一受试者标识符 | | | | | | | | 是 |
| 3 | ADAE | SUBJID | 研究受试者标识符 | text | 11 | 研究受试者标识符 | | | | | | | | 是 |
| 4 | ADAE | AESTDY | 参考期开始相对天数 | numeric | 8 | 参考期开始相对天数 | | | | | | | | 是 |
| 5 | ADAE | COUNTRY | 国家 | text | 3 | 国家 | | | | | | COUNTRY | | 是 |
| 6 | ADAE | AGE | 年龄 | numeric | 8 | 年龄 | | | | | | | | 是 |
| 7 | ADAE | AGEGR1 | 合并年龄组 1 | text | 20 | 合并年龄组 1 | | | 2.0 | | | | | 是 |
| 8 | ADAE | AGEGR1N | 合并年龄组 1 (N) | numeric | 8 | 合并年龄组 1 (N) | | | | | | AGEGR1 | | 是 |
| 9 | ADAE | AGEGR1N | 合并年龄组 1 (N) | numeric | 8 | 合并年龄组 1 (N) | | | | | | AGEGR1 | | 是 |
| 10 | ADAE | AGEGR1N | 合并年龄组 1 (N) | numeric | 8 | 合并年龄组 1 (N) | | | | | | AGEGR1 | | 是 |
| 11 | ADAE | BASEC | 基线值 | numeric | 8 | 基线值 | | | | | | BASE | | 是 |
| 12 | ADAE | BASEC | 基线值 | text | 20 | 基线值 | | | | | | BASE | | 是 |
| 13 | ADAE | BASEC | 基线值 | text | 20 | 基线值 | | | | | | BASE | | 是 |
| 14 | ADAE | RACE | 种族 | text | 20 | 种族 | | | | | | RACE | | 是 |
| 15 | ADAE | RACEN | 种族 (N) | numeric | 8 | 种族 (N) | | | | | | RACE | | 是 |
| 16 | ADAE | RACEN | 种族 (N) | numeric | 8 | 种族 (N) | | | | | | RACE | | 是 |
| 17 | ADAE | TRT01P | 第 1 期计划治疗 | text | 20 | 第 1 期计划治疗 | | | | | | ARM | | 是 |
| 18 | ADAE | TRT01PN | 第 1 期计划治疗 (N) | numeric | 8 | 第 1 期计划治疗 (N) | | | | | | ARM | | 是 |
| 19 | ADAE | TRT01PN | 第 1 期计划治疗 (N) | numeric | 8 | 第 1 期计划治疗 (N) | | | | | | ARM | | 是 |
| 20 | ADAE | TRTSDTM | 治疗开始日期/时间 | numeric | 8 | 治疗开始日期/时间 | | | | | | ARM | | 是 |
| 21 | ADAE | TRTSDTM | 治疗开始日期/时间 | numeric | 8 | 治疗开始日期/时间 | | | | | | ARM | | 是 |
| 22 | ADAE | TRTSDTM | 治疗开始日期/时间 | numeric | 8 | 治疗开始日期/时间 | | | | | | ARM | | 是 |
| 23 | ADAE | TRTSDTM | 治疗开始日期/时间 | numeric | 8 | 治疗开始日期/时间 | | | | | | ARM | | 是 |
| 24 | ADAE | TRTSDTM | 治疗开始日期/时间 | numeric | 8 | 治疗开始日期/时间 | | | | | | ARM | | 是 |
| 25 | ADAE | TRTSDTM | 治疗开始日期/时间 | numeric | 8 | 治疗开始日期/时间 | | | | | | ARM | | 是 |
| 26 | ADAE | TRTSDTM | 治疗开始日期/时间 | numeric | 8 | 治疗开始日期/时间 | | | | | | ARM | | 是 |
| 27 | ADAE | TRTSDTM | 治疗开始日期/时间 | numeric | 8 | 治疗开始日期/时间 | | | | | | ARM | | 是 |
| 28 | ADAE | TRTSDTM | 治疗开始日期/时间 | numeric | 8 | 治疗开始日期/时间 | | | | | | ARM | | 是 |
| 29 | ADAE | COUNTRY | 国家 | text | 3 | 国家 | | | | | | COUNTRY | | 是 |
| 30 | ADAE | AGEGR1N | 合并年龄组 1 (N) | numeric | 8 | 合并年龄组 1 (N) | | | | | | AGEGR1 | | 是 |
| 31 | ADTTE | ADTTE | 时间至事件分析数据集 | text | 20 | 时间至事件分析数据集 | | | | | | ADTTE | | 是 |





| 域 | 变量 | 变量 | 类型 | 长度 | 标签 | 有效数字 | 来源 | 注释 | 显示格式 | 计算方法 | 代码表 | 受控术语 | 格式 | 是否必填 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ADAE | AESEQ | AESEQ | num | 8 | 序列号 | | 病例报告表 | | | | | | | 是 |
| ADAE | AESTDY | AESTDY | num | 8 | 不良事件相对开始天数 | | 派生 | | | | | | | 是 |
| ADAE | AEENDY | AEENDY | num | 8 | 不良事件相对结束天数 | | 派生 | | | | | | | 是 |
| ADAE | AEENDT | AEENDT | num | 8 | 不良事件相对结束日期 | | 派生 | | | | | | | 是 |
| ADAE | AESTDT | AESTDT | num | 8 | 不良事件相对开始日期 | | 派生 | | | | | | | 是 |
| ADAE | AEENDTC | AEENDTC | char | 20 | 不良事件结束日期 | | 病例报告表 | | | | | | | 是 |
| ADAE | AESTDTC | AESTDTC | char | 20 | 不良事件开始日期 | | 病例报告表 | | | | | | | 是 |
| ADAE | AESEQ | AESEQ | num | 8 | 序列号 | | 病例报告表 | | | | | | | 是 |
| ADAE | AEDECOD | AEDECOD | char | 100 | 字典派生术语 | | 派生 | | | | | | | 是 |
| ADAE | AESEV | AESEV | char | 20 | 严重程度/强度 | | 病例报告表 | | | | | | | 是 |
| ADAE | AEREL | AEREL | char | 20 | 因果性 | | 病例报告表 | | | | | | | 是 |
| ADAE | AEACN | AEACN | char | 20 | 研究治疗采取的措施 | | 派生 | | | | | | | 是 |
| ADAE | AEACNOTH | AEACNOTH | char | 200 | 采取的其他措施文本 | | 派生 | | | | | | | 是 |
| ADAE | AEOUT | AEOUT | char | 20 | 不良事件结局 | | 病例报告表 | | | | | | | 是 |
| ADAE | AESER | AESER | char | 20 | 严重不良事件 | | 病例报告表 | | | | | | | 是 |
| ADAE | AEHOSP | AEHOSP | char | 20 | 需要住院 | | 病例报告表 | | | | | | | 是 |
| ADAE | AEDTHFL | AEDTHFL | char | 1 | 不良事件导致死亡标志 | | 病例报告表 | | | | | | | 是 |
| ADAE | AEHOSPF | AEHOSPF | char | 1 | 住院延长标志 | | 病例报告表 | | | | | | | 是 |
| ADAE | AEHOSPFL | AEHOSPFL | char | 1 | 住院标志 | | 病例报告表 | | | | | | | 是 |
| ADAE | AELLT | AELLT | char | 200 | 下层级术语 | | 病例报告表 | | | | | | | 是 |
| ADAE | AELLTCD | AELLTCD | num | 8 | 下层级术语代码 | | 派生 | | | | | | | 是 |
| ADAE | AEDECOD | AEDECOD | char | 100 | 字典派生术语 | | 派生 | | | | | | | 是 |
| ADAE | AEPTCD | AEPTCD | num | 8 | 首选术语代码 | | 派生 | | | | | | | 是 |
| ADAE | AEHLT | AEHLT | char | 200 | 高层级术语 | | 派生 | | | | | | | 是 |
| ADAE | AEHLTCD | AEHLTCD | num | 8 | 高层级术语代码 | | 派生 | | | | | | | 是 |
| ADAE | AEHSG | AEHSG | char | 200 | 高层级组术语 | | 派生 | | | | | | | 是 |
| ADAE | AEHSGCD | AEHSGCD | num | 8 | 高层级组术语代码 | | 派生 | | | | | | | 是 |
| ADAE | AEHOSPFL | AEHOSPFL | char | 1 | 住院标志 | | 派生 | | | | | | | 是 |
| ADAE | AESTDY | AESTDY | num | 8 | 分析开始天数 | | 派生 | | | | | | | 是 |
| ADAE | AEENDY | AEENDY | num | 8 | 分析结束天数 | | 派生 | | | | | | | 是 |
| ADAE | ASTDT | ASTDT | num | 8 | 分析开始日期 | | 派生 | | | | | | | 是 |
| ADAE | AENDT | AENDT | num | 8 | 分析结束日期 | | 派生 | | | | | | | 是 |
| ADAE | ASTDY | ASTDY | num | 8 | 分析开始天数 | | 派生 | | | | | | | 是 |
| ADAE | AENDY | AENDY | num | 8 | 分析结束天数 | | 派生 | | | | | | | 是 |
| ADAE | ADY | ADY | num | 8 | 分析天数 | | 派生 | | | | | | | 是 |
| ADAE | ADT | ADT | num | 8 | 分析日期 | | 派生 | | | | | | | 是 |
| ADAE | ADY | ADY | num | 8 | 分析天数 | | 派生 | | | | | | | 是 |
| ADAE | ADT | ADT | num | 8 | 分析日期 | | 派生 | | | | | | | 是 |
| ADAE | BASELINE | BASELINE | num | 8 | 基线值 | | | 最后一次非缺失访视或分析年份 | | | | | | | 是 |
| ADAE | CHG | CHG | num | 8 | 基线变化 | | | 点击窗口链接参数值 | | | | | | | 是 |
| ADAE | CRIT1FL | CRIT1FL | num | 1 | 标准评估结果标志 | | | 参数值 | | | | | | | 是 |
| ADAE | ACTARM | ACTARM | char | 20 | 实际治疗描述 | | 派生 | | | | | | | 是 |
| ADAE | ACTARMCD | ACTARMCD | num | 8 | 实际治疗代码 | | 派生 | | | | | | | 是 |
| ADAE | APHASE | APHASE | char | 20 | 阶段编号 | | 派生 | | | | | | | 是 |
| ADAE | APHASEN | APHASEN | num | 8 | 阶段序列号 | | 派生 | | | | | | | 是 |





### 附录 C.4 - 参数级元数据

| 变量 | 数据类型 | 长度 | 标签 | ... | 显示格式 | ... | 代码列表 | ... |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| VTESTCD | VARNUM | ... | ... | ... | ... | ... | ... | ... |
| VTEST | VARNUM | ... | ... | ... | ... | ... | ... | ... |
| VORRES | VARNUM | ... | ... | ... | ... | ... | ... | ... |
| VORRESU | VARNUM | ... | ... | ... | ... | ... | ... | ... |

### 附录 C.5 - 计算方法元数据

| 计算方法OID | 计算方法 |
| :--- | :--- |
| 1 | 计算方法OID 计算方法 |
| 2 | 基线变化量 AVAL-BASE |
| 3 | 响应者 IF (Z<CHG<=2) THEN CRIT1FL='Y' ELSE CRIT1FL='N' |

### 附录 C.6 - 代码列表元数据

| 代码列表名称 | 排名 | 代码值 | 翻译值 | 类型 | ... |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ACH | 1 | 剂量增加 | 剂量增加 | 文本 | ... |
| ACH | 2 | 剂量未改变 | 剂量未改变 | 文本 | ... |
| ACH | 3 | 剂量减少 | 剂量减少 | 文本 | ... |
| ACH | 4 | 剂量撤销 | 剂量撤销 | 文本 | ... |
| ACH | 5 | 药物撤销 | 药物撤销 | 文本 | ... |
| ACH | 6 | 不适用 | 不适用 | 文本 | ... |
| ACH | 7 | 未知 | U 未知 | 文本 | ... |
| AESEVNYS | 1 | | | 文本 | MedDRA | 7.1 |
| AESEVNYS | 2 | | | 文本 | MedDRA | 7.0 |
| AEREL | 1 | 无关 | 无关 | 文本 | ... |
| AEREL | 2 | 可能相关 | 可能相关 | 文本 | ... |
| AEREL | 3 | 可能不相关 | 可能不相关 | 文本 | ... |
| AEREL | 4 | 相关 | 相关 | 文本 | ... |
| AESEV | 1 | 轻度 | 轻度 | 文本 | ... |
| AESEV | 2 | 中度 | 中度 | 文本 | ... |
| AESEV | 3 | 重度 | 重度 | 文本 | ... |
| AVALCAT1 | 1 | 高HDL胆固醇 39 mg | 高HDL胆固醇 39 mg | 文本 | ... |
| AVALCAT1 | 2 | 安慰剂 | 安慰剂 | 文本 | ... |
| ARM | 1 | 安慰剂 | 安慰剂 | 文本 | ... |
| ARMCD | 2 | 安慰剂 | 安慰剂 | 文本 | ... |
| ARMCD | 3 | 安慰剂 | 安慰剂 | 文本 | ... |
| ROLECD | 1 | 分组限定词 | 分组限定词 | 文本 | ... |
| ROLECD | 2 | 结果限定词 | 结果限定词 | 文本 | ... |
| ROLECD | 3 | 记录限定词 | 记录限定词 | 文本 | ... |
| ROLECD | 4 | 结果限定词 | 结果限定词 | 文本 | ... |
| ROLECD | 5 | 结果限定词 | 结果限定词 | 文本 | ... |
| ROLECD | 6 | 同义词限定词 | 同义词限定词 | 文本 | ... |
| ROLECD | 7 | 同义词限定词 | 同义词限定词 | 文本 | ... |
| ROLECD | 8 | 主题限定词 | 主题限定词 | 文本 | ... |
| ROLECD | 9 | 主题 | 主题 | 文本 | ... |
| ROLECD | 10 | 值 | 值 | 文本 | ... |
| SEX | 1 | F | 女性 | 文本 | ... |
| SEX | 2 | M | 男性 | 文本 | ... |
| VISIT | 1 | 基线 | 基线 | 文本 | ... |
| VISIT | 2 | 3个月 | 第3个月 | 文本 | ... |
| VISIT | 3 | 6个月 | 第6个月 | 文本 | ... |
| VISIT | 4 | 9个月 | 第9个月 | 文本 | ... |

| 列名 | 排名 | 核心值 | 翻译值 | 类型 | 代码列表/字典 | 代码列表/版本 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| STUDYID | 1 | 1 | ID | 文本 | | |
| USUBJID | 2 | 1 | 匿名受试者ID | 文本 | | |
| TRT01P | 2 | 1 | 计划治疗 | 文本 | | |
| TRT01PN | 2 | 1 | N: 计划治疗 | 数值 | | |
| TRTP01P | 1 | 1 | 实际治疗 | 文本 | | |
| TRTP01PN | 1 | 1 | N: 实际治疗 | 数值 | | |
| PARAMCD | 3 | 3 | 参数代码 | 文本 | | |
| PARAM | 3 | 3 | 参数 | 文本 | | |
| PARAMN | 3 | 3 | N: 参数 | 数值 | | |
| AVISIT | 2 | 1 | 访视 | 文本 | | |
| AVISITN | 2 | 1 | N: 访视 | 数值 | | |
| ADY | 3 | 2 | 相对天 | 数值 | | |
| ADT | 3 | 2 | 日期 | 数值 | | |
| AVAL | 3 | 2 | 分析值 | 数值 | | |
| AVALC | 3 | 2 | 分析值(字符) | 文本 | | |
| BASE | 3 | 2 | 基线值 | 数值 | | |
| BASEC | 3 | 2 | 基线值(字符) | 文本 | | |
| CHG | 3 | 2 | 基线变化量 | 数值 | | |
| PCHG | 3 | 2 | 基线百分比变化量 | 数值 | | |
| ANRIND | 1 | 1 | 正常范围指示器 | 文本 | | |
| ABLFL | 1 | 1 | 基线记录标志 | 文本 | | |
| ANL01FL | 1 | 1 | 分析标志 | 文本 | | |
| DTYPE | 1 | 1 | 记录类型 | 文本 | | |
| VISITNUM | 1 | 1 | 访视编号 | 文本 | | |
| VISIT | 1 | 1 | 访视 | 文本 | | |
| AVISIT | 2 | 1 | 分析访视 | 文本 | | |
| AVISITN | 2 | 1 | N: 分析访视 | 数值 | | |
| ADY | 3 | 2 | 相对天 | 数值 | | |
| ADT | 3 | 2 | 日期 | 数值 | | |
| AVAL | 3 | 2 | 分析值 | 数值 | | |
| AVALC | 3 | 2 | 分析值(字符) | 文本 | | |
| BASE | 3 | 2 | 基线值 | 数值 | | |
| BASEC | 3 | 2 | 基线值(字符) | 文本 | | |
| CHG | 3 | 2 | 基线变化量 | 数值 | | |
| PCHG | 3 | 2 | 基线百分比变化量 | 数值 | | |
| ANRIND | 1 | 1 | 正常范围指示器 | 文本 | | |
| ABLFL | 1 | 1 | 基线记录标志 | 文本 | | |
| ANL01FL | 1 | 1 | 分析标志 | 文本 | | |
| DTYPE | 1 | 1 | 记录类型 | 文本 | | |

### 附录 C.7 - 分析结果元数据

| 数据集名称 | 数据集标签 | 结果ID | 原因 | 发布列表 | 分析变量 | 分析数据集 | 选择条件 | 文档 | 编程代码 | 程序 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 表 14.1.1 | 人口学和基线特征摘要 | 按分析人群划分的人口学和基线特征摘要 | 按分析人群比较特征 | WRHPOPFL | 年龄, 年龄组1, 性别, 种族 | ADSL | Where EFL="Y" | (b)AP_Sectn_3.1.1 | PROC FREQ data=adsl; ... | |
| 表 14.2.1 | 响应分析人群 | 按分析人群划分的响应分析人群摘要 | 按分析人群划分的响应分析人群摘要 | WRHPOPFL | CRITFL | ADSL | Where EFL="Y" | (b)AP_Sectn_3.2.1 | ... | |
| 表 14.2.2 | 疼痛缓解基线变化 | 疼痛缓解基线变化摘要 | 疼痛缓解评分基线变化 | WRHPOPFL | AVAL, CHG | ADSL | Where PARAM="PAIN RELIEF" | (b)AP_Sectn_3.2.1 | ... | |
| 表 14.2.2 | 疼痛缓解时间 | 疼痛缓解时间 | 疼痛缓解时间 | WRHPOPFL | AVAL | ADSL | Where PARAM="TIME TO PAIN RELIEF" | (b)AP_Sectn_3.2.1 | ... | |
| 图 14.2.1 | 疼痛缓解基线变化分析 | 疼痛缓解基线变化分析 | 疼痛缓解基线变化分析 | WRHPOPFL | AVAL | ADSL | Where PARAM="PAIN RELIEF" | (b)AP_Sectn_3.2.1 | ... | |
| 图 14.2.2 | 治疗评分 | 治疗评分 | 治疗评分 | WRHPOPFL | AVAL | ADSL | Where PARAM="TREATMENT SCORE" | (b)AP_Sectn_3.2.1 | ... | |

### 附录 C.8 - 外部链接元数据

| 叶节点ID | 叶相对路径 | 标题 |
|---|---|---|
| 1 | .../L53-clin-stud-rep/635-rep-efc-safety-study6351-stud-rep-cont/studyrepyxx123/studyrepyxx123_csr.pdf#nameddest=SAP_SEC_9.1.1 | SAP 第9.1.1节 |
| SAP_Section_9.1.1 | .../L53-clin-stud-rep/635-rep-efc-safety-study6351-stud-rep-cont/studyrepyxx123/studyrepyxx123_csr.pdf#nameddest=SAP_SEC_9.2.1 | SAP 第9.1.1节 |
| SAP_Section_9.2.1 | .../L53-clin-stud-rep/635-rep-efc-safety-study6351-stud-rep-cont/studyrepyxx123/studyrepyxx123_csr.pdf#nameddest=SAP_SEC_9.2.2 | SAP 第9.2.1节 |
| SAP_Section_9.2.2 | .../L53-clin-stud-rep/635-rep-efc-safety-study6351-stud-rep-cont/studyrepyxx123/studyrepyxx123_csr.pdf#nameddest=SAP_SEC_9.2.2 | SAP 第9.2.2节 |
| Table_14.1.1 | .../L53-clin-stud-rep/635-rep-efc-safety-study6351-stud-rep-cont/studyrepyxx123/studyrepyxx123_csr.pdf#page=302 | 表 14.1.1 |
| Table_14.2.1 | .../L53-clin-stud-rep/635-rep-efc-safety-study6351-stud-rep-cont/studyrepyxx123/studyrepyxx123_csr.pdf#page=352 | 表 14.2.1 |
| Figure_14.2.1 | .../L53-clin-stud-rep/635-rep-efc-safety-study6351-stud-rep-cont/studyrepyxx123/studyrepyxx123_csr.pdf#page=353 | 图 14.2.1 |

## 附录 D: %make_define SAS 宏

- %make_define SAS 宏....................................................................235
- 其他 SAS 代码注释............................................................249

在本附录中，我们介绍了在第 2 章中用于创建 SDTM define.xml 并在第 6 章中再次用于创建 ADaM define.xml 的 %make_define SAS 宏。该程序带有编号项目符号的注释，用于本附录末尾的其他注释。参见 support.sas.com/publishing/authors/index.html

### %make_define SAS 宏

```
* ******************************************************************;
* %make_define creates the define.xml file for the SDTM and ADaM.;
* It creates define.xml based on the contents of a set of metadata
* tabs found in an Excel spreadsheet.
*
* PARAMETERS:
* path = System path to where the SDTM or ADaM metadata
* file exists as well as where the define.xml
* file will be stored.
* metadata = The name of the metadata spreadsheet.
*
* It requires that the following tabs exist in the metadata file:
* DEFINE_HEADER_METADATA = define file header metadata
* TOC_METADATA = "table of contents" dataset metadata
* VARIABLE_METADATA = variable/column level metadata
* VALUELEVEL_METADATA = value/parameter level metadata
* COMPUTATIONAL_METHOD = computational methods
* CODELISTS = controlled terminology metadata
* ANALYSIS_RESULTS = ADaM analysis metadata. [Only for ADaM define]
* EXTERNAL_LINKS = ADaM results file pointers. [Only for ADaM define]
* ******************************************************************;
%macro make_define(path=,metadata=);
**** GET DEFINE FILE HEADER INFORMATION METADATA;
```




```sas
proc import
    out = define_header
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet="DEFINE_HEADER_METADATA";
run;
```

### 确定这是SDTM定义文件还是ADAM定义文件
并为程序其余部分设置标准宏变量；

```sas
data _null_;
   set define_header;

   if upcase(standard) = 'ADAM' then
       call symput('standard','ADAM');
   else if upcase(standard) = 'SDTM' then
       call symput('standard','SDTM');
   else
       put "ERROR: CDISC standard undefined in define_header_metadata";
run;
```

### 获取“目录”级数据集元数据

```sas
proc import
    out = toc_metadata
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "TOC_METADATA" ;
run;
```

### 获取变量元数据

```sas
proc import
    out = VARIABLE_METADATA
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "VARIABLE_METADATA";
run;
```

### 获取代码列表元数据

```sas
proc import
    out = codelists
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "CODELISTS" ;
run;
```

### 获取计算方法元数据

```sas
proc import
    out = compmethod
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "COMPUTATION_METHOD" ;
run;
```

### 获取值级元数据

```sas
proc import
    out = valuelevel
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "VALUELEVEL_METADATA" ;
run;
```

%if "&standard" = "ADAM" %then
%do;

### 获取分析结果元数据

```sas
proc import
    out = analysisresults
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "ANALYSIS_RESULTS" ;
run;
```

### 获取外部链接元数据

```sas
proc import
    out = externallinks
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "EXTERNAL_LINKS" ;
run;
```

%end;

### 对需要编码以便浏览器正确显示的源文本使用HTML编码

%if "&standard" = "ADAM" %then
%do;

```sas
data toc_metadata;
    length documentation $ 800;
    set toc_metadata;

    documentation = htmlencode(documentation);
    ** convert single quotes to double quotes;
    documentation = tranwrd(documentation, '''', '"');
    ** convert double quotes to html quote;
    documentation = tranwrd(trim(documentation), '"', '&quot;');
format documentation $800.;
%end;
```

```sas
data variable_metadata;
  length comment $ 2000;
  set variable_metadata;
  format comment $2000.;
  informat comment $2000.;
  origin = htmlencode(origin);
  label = htmlencode(label);
  comment = htmlencode(comment);
```

### 对于ADAM，连接ORIGIN/"SOURCE"和COMMENT以形成"SOURCE/DERIVATION METADATA"

```sas
if "&standard" = "ADAM" and origin ne '' and comment ne '' then
  comment = "SOURCE/DERIVATION: " || left(trim(origin)) || ' ' ||
            "DERIVATION: " || left(trim(comment));
else if "&standard" = "ADAM" and origin ne '' and comment ne '' then
  comment = "SOURCE/DERIVATION: " || left(trim(origin));
comment = "SOURCE: " || left(trim(origin));
if "&standard" = "ADAM" and origin = '' and
   comment ne '' then
  comment = "DERIVATION: " || left(trim(comment));
run;
```

```sas
data codelists;
  set codelists;
  codedvalue = htmlencode(codedvalue);
  translated = htmlencode(translated);
run;
```

```sas
data compmethod;
  set compmethod;
  computationmethod = htmlencode(computationmethod);
run;
```

```sas
data valuelevel;
  length comment $ 2000;
  set valuelevel;
  format comment $2000.;
  informat comment $2000.;
  origin = htmlencode(origin);
  label = htmlencode(label);
  comment = htmlencode(comment);
```

### 对于ADAM，连接ORIGIN/"SOURCE"和COMMENT以形成"SOURCE/DERIVATION"元数据

%if %upcase("&standard") = "ADAM" %then
%do;

```sas
if upcase("&standard") = "ADAM" and origin ne '' and comment ne '' then
  comment = 'SOURCE: ' || left(trim(origin)) || 'DERIVATION: ' || left(trim(comment));
else if upcase("&standard") = "ADAM" and origin ne '' and comment = '' then
  comment = 'SOURCE: ' || left(trim(origin));
if upcase("&standard") = "ADAM" and origin = '' and comment ne '' then
  comment = 'DERIVATION: ' || left(trim(comment));
run;
```

%end;

%if %upcase("&standard") = "ADAM" %then
%do;

```sas
data analysisresults;
length programmingcode $800. docleafid $40.;
set analysisresults;
where displayid ne '';
arrow + 1;
selectioncriteria = htmlencode(selectioncriteria);
paramlist = htmlencode(paramlist);
reason = htmlencode(reason);
documentation = htmlencode(documentation);
if index(documentation, '[r]')>0 then
docleafid = substr(documentation, index(documentation,'[r]')+3,
index(documentation, '[r]')-index(documentation,'[r]')-3);
else
docleafid = '.';
programmingcode = htmlencode(programmingcode);
** convert single quotes to double quotes;
programmingcode = tranwrd(programmingcode, '''', '"');
** convert double quotes to html quote;
programmingcode = tranwrd(programmingcode, '"', '&quot;');
format programmingcode $800.;
run;
```

### 确保DISPLAYID和RESULTID的唯一性并创建组合ID

```sas
data analysisresults;
set analysisresults;
by displayid notsorted;
drop resultnum;
retain resultnum;
if first.displayid then
resultnum = 0;
resultnum + 1;
```

```sas
if not(first.displayid and last.displayid) then
   arid = trim(displayid) || ".R." || put(resultnum,z2.);
else
   arid = displayid;
run;
```

### 如果DOCLEAFID非缺失，则从EXTERNAL_LINKS合并标题

```sas
proc sort
   data = analysisresults;
   by docleafid;
run;

proc sort
   data = externallinks (keep = leafid title
   out = doc_links   rename=(leafid=docleafid title=doctitle));
   by docleafid;
run;

data analysisresults;
   merge analysisresults (in = inar) doc_links (in = indoc_links);
   by docleafid;

   if inar;
   ** if the leaf ID exists, then the title of the leaf ID will be printed
   ** and can be removed from DOCUMENTATION;
   if indoc_links then
   documentation = tranwrd(documentation, '[r]' || trim(docleafid) ||
                           '[\r]', " ");

run;

proc sort
   data = analysisresults;
   by arrow;
run;
```

%end;

### 创建定义文件头部部分

```sas
filename dheader "&path/define_header.txt";
data define_header;
   set define_header;

file dheader notitles;

creationdate = compress(put(datetime(), IS8601DT.));

put @1 '<?xml version="1.0" encoding="ISO-8859-1" ?>' /
   @1 '<xml-stylesheet type="text/xsl" href="" />' /
```

```sas
@1 *<-- ********************************************************************** --> /
@1 *<-- File: defines.xml ---------------------------------------------------> /
@1 *<-- Date: &sysdate9. ---------------------------------------------------> /
@1 *<-- Description: Define.xml file for ' &studyname ' --> /
@1 *<----------------------------------------------------------------------> /
@1 *<ODM' /
@3 *xmlns="http://www.cdisc.org/ns/odm/v1.2" /
@3 *xmlns:xsi="http://www.w3.org/2001/XMLSchema-Instance" /
@3 *xmlns:xlink="http://www.w3.org/1999/xlink" /
@3 *xmlns:def="http://www.cdisc.org/ns/def/v1.0" /
%if "&standard" = "ADAM" %then
@3 *xmlns:adamref="http://www.cdisc.org/ns/ADaMRes/DRAFT" /
;
%if "&studySchemalocation" = "" %then
@3 *xsi:schemaLocation="" /
@3 *FileOID="&fileoid" /
@3 *ODMVersion="1.2" /
@3 *FileType="Snapshot" /
@3 *CreationDateTime="&creationdate" "> /
@1 *<Study OID="&studyoid"> /
@3 *<GlobalVariables> /
@5 *<StudyName> &studyname </StudyName> /
@5 *<StudyDescription> &studydescription </StudyDescription> /
@5 *<ProtocolName> &protocolname </ProtocolName> /
@3 *</GlobalVariables> /
%if "&standard" = "CDISC" %then
@5 *Name="&studyname, Data Definitions" /
@5 *Description="&studyname, Data Definitions" /
@5 *def:DefineVersion="1.0.0" /
@5 *def:StandardName="&standard" /
%if "&standard" = "ADAM" %then
@5 *def:StandardVersion="&version" />
%else
%do;
@7 *<def:SupplementalDoc> /
@7 *<def:DocumentRef leafID="Suppdoc"> /
@5 *<def:SupplementalDoc> /
@5 *<def:leaf ID="Suppdoc" xlink:href="dataguide.pdf"> /
@7 *<def:title>Data Guide</def:title> /
%end;
%else %if "&standard" = "SDTM" %then
%do;
@5 *<def:AnnotatedCRF> /
@5 *<def:DocumentRef leafID="blankcrf"> /
@5 *<def:AnnotatedCRF> /
@5 *<def:leaf ID="blankcrf" xlink:href="blankcrf.pdf"> /
@7 *<def:title>Annotated Case Report Form</def:title> /
%end;
@5 *</def:leaf>;
run;
```






### 添加其他 ADAM 外部链接
%if &standard = "ADAM" %then
%do;
filename leaves="&path/leaves.txt";
data _null;
set externallinks;
file leaves notitles;
put @5 '<def:leaf ID="' leafid +(-1) '"' /
@7 'xlink:href="' leafrepath +(-1) '">' /
@7 '<def:title>' title '</def:title>' /
@5 '</def:leaf>';
run;
%end;

### 将 ITEMOID 添加到变量元数据
data VARIABLE_METADATA;
set VARIABLE_METADATA(rename=(domain = oid));
length itemoid $ 40;
if variable in ("STUDYID","DOMAIN","USUBJID","SUBJID") then
itemoid = variable;
else
itemoid = compress(oid || "." || variable);
run;

### 创建计算方法部分
filename comp "&path\compmethod.txt";
data compmethods;
set compmethod;
file comp notitles;
if _n_ = 1 then
put @5 '<!-- ********************************************************** -->' /
@5 '<!-- COMPUTATIONAL METHOD INFORMATION ***** -->' /
@5 '<!-- ********************************************************** -->';
put @5 '<def:ComputationMethod OID="' computationmethodoid +(-1) '">' computationmethod +(-1) '</def:ComputationMethod>';
run;

### 创建值级列表定义部分
proc sort
data=valuelevel;
where valuelistoid ne "";
by valuelistoid;
run;

filename vallist "&path\valuelist.txt";
data valuelevel;
set valuelevel;
by valuelistoid;

file vallist notitles;

if _n_ = 1 then
   put @5 '<!-- *********************************************************************** -->' /
   '<!-- VALUE LEVEL LIST DEFINITION INFORMATION ** -->' /
   '<!-- ----------------------------------------------------------------------->';;

if first.valuelistoid then
   put @5 '<def:ValueListDef OID="' valuelistoid +(-1) '">';
   put @7 '<ItemRef ItemOID="' valuename +(-1) '"/>' /
   @9 'Mandatory="'" mandatory +(-1) '"/>';

if last.valuelistoid then
   put @5 '</def:ValueListDef>';

run;

### 创建 "ITEMGROUPDEF" 部分
proc sort
   data=VARIABLE_METADATA;
   where oid ne '';
   by oid varnum;
run;

proc sort
   data=toc_metadata;
   where oid ne '';
   by oid;
run;

filename igdef "&path\itemgroupdef.txt";
data itemgroupdef;
   length label $ 40;
   merge toc_metadata VARIABLE_METADATA(drop=label);
   by oid;
file igdef notitles;

if first.oid then
   do;
      put @5 '<!-- *********************************************************************** -->' /
      @5 '<!-- oid @25 "ItemGroupDef INFORMATION ** -->' /
      @5 '<!-- ----------------------------------------------------------------------->'; /
      @5 '<ItemGroupDef OID="' oid +(-1) '"/>' /
      @7 'Name="' name +(-1) '"/>' /
      @7 'Repeating="' repeating +(-1) '"/>' /
      @7 'Purpose="' purpose +(-1) '"/>' /
      @7 'IsReferenceData="' isreferencedata +(-1) '"/>' /
      @7 'def:Label="' label +(-1) '"/>' /
      @7 'def:Structure="' structure +(-1) '"/>' /
      @7 'def:DomainKeys="' domainkeys +(-1) '"/>' /
      @7 'def:Class="' class +(-1) '"/';
%if &standard=ADAM %then
put @7 'def:ArchiveLocationID="Location.' archivelocationid +(-1) ""' /
@7 'Comment="' documentation +(-1) '">';
%else
put @7 'def:ArchiveLocationID="Location.' archivelocationid +(-1) "">';
end;

put @7 '<ItemRef ItemOID="' itemoid +(-1) '"/>' /
@9 'OrderNumber="' varnum +(-1) '"/' /
@9 'Mandatory="' mandatory +(-1) '";
if role ne '' and "&standard" = "SDTM" then
put /
@9 'Role="' role +(-1) '"/' /
@9 'RoleCodeListOID="CodeList.' rolecodelist +(-1) '"/>';
else
put '/>';
if last.oid then
put @7 '<!-- ****************************** -->' /
@7 '<!-- leaf details for hypertext linking the dataset -->' /
@7 '<!-- ****************************** -->' /
@7 '<def:leaf ID="Location.' oid +(-1) '" xlink:href="' archivelocationid +(-1) '.xpt" />' /
@9 '<def:title>' archivelocationid +(-1) '.xpt </def:title>' /
@7 '</def:leaf>' /
@5 '</ItemGroupDef>';
run;

### 创建 "ITEMDEF" 部分
filename idef "&path\itemdef.txt";

data itemdef;
set VARIABLE_METADATA end=eof;
by oid;

file idef notitles;

if _n_ = 1 then
put @5 '<!-- ******************************** -->' /
@5 '<!-- -->' /
@5 '<!-------------------------------------- -->';
put @5 '<ItemDef OID="' itemoid +(-1) '">' /
@7 'Name="' variable +(-1) '"/' /
@7 'DataType="' type +(-1) '"/' /
@7 'Length="' length +(-1) '"/';
if significantdigits ne ' ' then
    put @7 'SignificantDigits="' significantdigits +(-1) '"/';
if displayformat ne ' ' then
    put @7 'def:DisplayFormat="' displayformat +(-1) '"/';
if computationmethodoid ne ' ' then
    put @7 'def:ComputationMethodOID="' computationmethodoid +(-1) '"/';
%if "&standard" = "SDTM" %then
    @7 'Origin="' origin +(-1) '"/' /
    @7 'Comment="' comment +(-1) '"/' /
    @7 'def:Label="' label +(-1) '">';
if codelistname ne ' ' then
    put @7 'CodeListRef CodeListOID="CodeList.' codelistname +(-1) '"/>';
if valuelistoid ne ' ' then
    put @8 'def:ValueListRef ValueListOID="' valuelistoid +(-1) '"/>';
put @5 '</ItemDef>';

run;

### 将值级项目的 ITEMDEF 添加到 "ITEMDEF" 部分

filename idefvl "&path\itemdef.value.txt";

data itemdefvalue;
    set valuelevel end=eof;
    by valuelistoid;

file idefvl notitles;

if _n_ = 1 then
    put @5 '<!-- ******************************** -->' /
    @5 '<!-- The details of value level items are here -->' /
    @5 '<!-------------------------------------- -->';
put @5 '<ItemDef OID="' valuname +(-1) '">' /
    @7 'Name="' valuname +(-1) '"/' /
    @7 'DataType="' type +(-1) '"/' /
    @7 'Length="' length +(-1) '"/';
if significantdigits ne ' ' then
    put @7 'SignificantDigits="' significantdigits +(-1) '"/';
if displayformat ne ' ' then
    put @7 'def:DisplayFormat="' displayformat +(-1) '"/';
if computationmethodoid ne '' then
   put @7 'def:ComputationMethodOID="' computationmethodoid +(-1) '"/';
%if "&standard" = "SDTM" %then
   put @7 'Origin="' origin +(-1) '"/';
   put @7 'Comment="' comment +(-1) '"/';
   put @7 'def:Label="' label +(-1) '">';
if codelistname ne '' then
   put @7 'CodeListRef CodeListOID="CodeList.' codelistname +(-1) '"/>';
put @5 '</ItemDef>';
run;

### 为 ADAM 添加分析结果元数据部分
%if "&standard" = "ADAM" %then
%do;
   filename ar "&path\analysisresults.txt";
data _null_;
   set analysisresults;
   ** note that it is required that identical display IDs be adjacent to
   ** each other in the metadata spreadsheet;
   by displayid notsorted;

   file ar notitles;
   if _n_ = 1 then
   put @9 '<--------------------------------------------------------------->' /
   @9 '<--' /
   @5 '---- Analysis Results MetaData are Presented Below --->' /
   ;

   if displayid then
   put @5 '<adamref:AnalysisResultDisplays>' /
   @7 '<adamref:ResultDisplay DisplayIdentifier="' displayid +(-1)
   '" OID="' displayid +(-1) '" DisplayLabel="' displayname +(-1)
   '" leafDef="' displayid +(-1) '">';

   put @9 '<adamref:AnalysisResults' /
   @9 'OID="' arid +(-1) '" /' /
   @9 'ResultIdentifiers="' resultid +(-1) '" /' /
   @9 'Reason="' reason +(-1) '" />' /
   @9 '<!-- List the parameters and parameter codes -->' /
   @9 '<adamref:ParameterList>'
   ;

   ** loop through PARAMCD/PARAM sets;
   i = 1;
   do while(scan(paramlist,i,'|') ne '');
   paramset = scan(paramlist,i,'|');
   paramcd = scan(paramset,1,'|');
   param = trim(scan(paramset,2,'|'));
   put @11 '<cadamref:Parameter ParamCode="' paramcd +(-1)
   '" Param="' param +(-1) '"/>' ;
   end;
   i = i + 1;
   put @9 '</cadamref:ParameterList>';

   ** Loop through the analysis variables;
   i = 1;
   do while(scan(analysisvariables,i,'|') ne '');
   analysis = scan(analysisvariables,i,'|');
   put @11 '<cadamref:AnalysisVariable ItemOID="' analysis +(-1)
   i = i + 1;
   end;
   put @9 '<!-- AnalysisDatasets are pairs of dataset references
   and selection criteria. Dataset references are ItemGroupRefs. The
   label in the xsl is the def:label for the ItemGroup -->';
   put @9 '<cadamref:AnalysisDataset>' /
   @11 '<ItemGroupRef ItemGroupOID="' analysis +(-1)
   @11 ' Mandatory="No"/>' /
   @11 '<cadamref:SelectionCriteria>' /
   /* just use the row number of the data set as the unique
   number for the
   selection criteria */
   @13 '<def:ComputationMethod OID="SC__n__z3.'
   " Name="Selection Criteria" '
   selectioncriteria
   ' ]</def:ComputationMethod>' /
   @11 '</cadamref:SelectionCriteria>' /
   @9 '</cadamref:AnalysisDataset>' /
   @9 '<cadamref:Documentation leafID="' docleafid +(-1) '">' /
   @11 '<TranslatedText xml:lang="en">' /
   @11 '<TranslatedText>' /
   @9 '</cadamref:Documentation>' /
   @9 '<cadamref:ComputationCode>' /
   @9 '<def:ComputationMethod OID="' displayid +(-1) '">' /
   @9 'Programming Code' /
   @9 '</def:ComputationMethod>' /
   @9 '<cadamref:ProgrammingCode>' /
   @7 '</cadamref:AnalysisResults>' ;
   if last.displayid then
   put @5 '</cadamref:ResultDisplay>' /
   @5 '</cadamref:AnalysisResultDisplays>'
run;
%end;

### 创建代码列表部分





```sas
filename codes "&path\codelist.txt";

proc sort
data=codelists
nodupkey;
by codelistname codedvalue translated;
run;

**** MAKE SURE CODELIST IS UNIQUE;
data _null_;
set codelists;
by codelistname codedvalue;

if not (first.codedvalue and last.codedvalue) then
put "ERROR: multiple versions of the same coded value ";

run;
```

```sas
proc sort
data=codelists;
by codelistname rank;
run;

data codelists;
set codelists end=eof;
by codelistname rank;

file codes notitles;
```

```sas
if _n_ = 1 then
put @5 '<--********************************************************************** -->" /
@5 "<-- Codelists are presented below" /
@5 "<-- ********************************************************************** -->" ;

if first.codelistname then
put @5 '<CodeList OID="CodeList.' codelistname +(-1) '"' /
@7 "Name=" codelistname +(-1) '"' /
@7 "DataType=" type +(-1) '">";

**** output codelists that are not external dictionaries;
if codelistdictionary = '' then
do;
put @7 '<CodeListItem CodedValue="' codedvalue +(-1) '"' @;
if rank ne . then
put ' def:Rank="' rank +(-1) '">';
else
put '>';
put @9 '<Decode>' /
@11 '<TranslatedText>' translated +(-1) '</TranslatedText>' /
@9 '</Decode>' /
end;
put @5 '</CodeListItem>';
***
** output codelists that are pointers to external codelists;
if codelistdictionary ne '' then
put @7 '</ExternalCodeList dictionary="' codelistdictionary +(-1) '" Version="' codelistversion +(-1) '"/>';
if last.codelistname then
put @5 '</CodeList>';
if eof then
put @3 '</MetaDataVersion>' /
@1 '</Study>' /
@1 '</ODM>';
run;
** create the .BAT file that will put all of the files together to
create the define;
filename dotbat "make_define.bat";
data _null_;
file dotbat notes;
drive = substr("&path",1,2);
put @1 drive;
put @1 "cd &path";
if "&standard" = "ADAM" then
put @1 'type define_header.txt leaves.txt compmethod.txt
valuelist.txt itemgroupdef.txt itemdef.txt itemdef_value.txt
analyses.txt codelists.xml define.xml';
else if "&standard" = "SDTM" then
put @1 'type define_header.txt leaves.txt compmethod.txt
valuelist.txt itemgroupdef.txt itemdef.txt itemdef_value.txt
codelist.txt > define.xml';
put @1 'end';
run;
x "make_define";
%mend make_define;
```

### 其他 SAS 代码注释

本程序的第一步是一系列八个 PROC IMPORT 步骤，将元数据信息拉入 SASWORK 区。本程序假设您的元数据存储在由宏参数 &metadata 引用并存储在 &path 的 Microsoft Excel 电子表格中，但此 SAS 代码可以修改为从其他数据源导入数据。存在一组 HTML ENCODE 语句，以确保特殊字符在 Web 浏览器查看的 XML 标记中正确呈现。请注意，此 PROC IMPORT 代码因操作系统和软件版本而异。

- 2 此 DATA _NULL_ 步骤定义宏变量 &standard，该变量在其余宏中构建 define.xml 时驱动 SDTM 或 ADaM 标准特定行为。
- 3 分析结果行的计数器保存在 ARROW 变量中。稍后使用此计数器以确保电子表格中的顺序在 Define 文件中保持一致。
- 4 如果 DOCUMENTATION 以 '[r]' 开头，则它包含对外部文档的引用。[r] 和 [/r] 之间的值用于将行与 EXTERNAL_LINKS 表中的相应行链接。此值捕获在名为 DOCLEAFID 的新字段中。
- 5 分析结果在显示中不一定唯一。显示可能包含多个分析结果。RESULTNUM 是一个计数器，用于计算显示中的每个分析结果。此 DATA 步骤将显示 ID 与此计数器相结合，创建由 ARID 捕获的唯一标识符。请注意，要求显示中的多个结果在工作表的连续行中分组。如果不是，BY DISPLAYID NOTSORTED 语句将导致错误。
- 6 此处将 LEAFID 重命名为 DOCLEAFID，并使用 DOCLEAFID 与分析结果元数据创建合并。此合并中仅保留匹配的分析结果记录。LEAFRELPATH 和 TITLE（重命名为 DOCTITLE）将在 XML 和样式表中用于从 Define 文件创建到引用文档的链接。
- 7 此 DATA 步骤获取标题级元数据并在名为 define_header.txt 的文件中创建 define.xml 文件的标题部分。在以下各部分中，您可以修改此程序以满足您的需求。如果要添加其他指南，也可以在此 DATA 步骤的底部执行此操作。
- 8 此 DATA 步骤定义 ITEMOID 标识符变量，该变量对于跨域重复的 SDTM 变量有所不同。存在于多个域中的 SDTM 变量不带有其所属特定域的前缀。
- 9 对于具有计算方法的 SDTM 变量，此 DATA 步骤创建文件 "compmethod.txt" 以保存该信息。计算方法不是特定于域和变量的，这就是本节独立存在的原因。
- 10 此 DATA 步骤将值级元数据放入文件 valuelist.txt 中。
- 11 此 DATA 步骤创建 itemgroupdef.txt 文件，该文件在 "数据集" 级别定义 SDTM 或 ADaM 文件，并定义每个域包含哪些变量。
- 12 此 DATA 步骤创建 itemdef.txt 文件，该文件定义每个 SDTM 域变量的变量属性。
- 13 此 DATA 步骤创建 itemdef_value.txt 文件，该文件保存值级定义的元数据组件。
- 14 请记住，多个分析结果可以出现在单个显示中。因此，分析结果的 XML 嵌套在分析显示中。此处的代码用于输出该嵌套。
- 15 如前所述，必须遵守元数据电子表格中 PARAM LIST 列的约定。第一个约定是 PARAMCD 和 PARAM 对在 PARAM LIST 列中由正斜杠 ('/') 分隔，PARAMCD 出现在 '/' 之前，相应的 PARAM 出现在 '/' 之后。第二个约定是每个 PARAMCD/PARAM 对由管道符 ('|') 分隔。此 DO-WHILE 循环解析此文本字符串，并将每个 PARAMCD/PARAM 对输出到单独的 XML 标记中。
- 涉及多个分析变量的结果应将这些分析变量用逗号分隔。此 DO-WHILE 代码将分析变量列表解析为单独的 XML 标记。
- 本节首先验证代码列表元数据是否具有唯一的代码列表条目。然后使用所有代码列表级元数据创建 codelist.txt 文件。
- 最后一步是将所有单独的文本文件串联为 SDTM 或 ADaM 的集成 define.xml。此程序编写用于在 Microsoft Windows 上运行，因此这些 X 命令可能需要修改才能在不同操作系统上运行。

## 索引

- **A**
- ABLFL 变量 130
- ADAE（不良事件分析数据集）131–132
- ADaM（分析数据模型）关于 3, 4, 117
- ADAE（不良事件分析数据集）131–132
- ADSL（受试者层级分析数据集）125–128, 176, 190–192
- ADTTE（时间至事件分析数据集）133–136
- 分析结果元数据 110–113, 233
- 基础数据结构 (BDS) 10, 128–130
- 代码列表元数据 232
- 计算方法元数据 231 注意事项 8–11 数据集 183–185
- 定义标题元数据 229
- define.xml 107–108
- 外部链接元数据 233 元数据 107–108
- OpenCDISC 验证器 150–167
- 参数级元数据 231 发布的验证检查 163 电子表格 108–113
- 目录元数据 229 表格 118–124
- 可追溯性检查 167–170
- 可变长度元数据 108–109, 230–231
- ADAMLIB 参数 168
- ADEF（疗效数据集），创建 128–130
- &ADEFKEEPSTRING 宏 130
- ADSL（受试者层级数据集）125–128, 176, 190–192
- &ADSLKEEPSTRING 宏 127
- ADTTE（时间至事件分析数据集）133–136
- 不良事件数据集源数据程序 210
- 不良事件分析数据集 (ADAE) 131–132
- 不良事件事件域 (AE)，创建 47–49, 97–98
- ADY 变量 119
- AE（不良事件事件域），创建 47–49, 97–98
- AEBODS 变量 181
- AEDECOD 变量 181
- ALT（丙氨酸氨基转移酶）176
- 研究数据汇总模型 (SDTM) v 1.2 第 1 号修正案和 SDTM 实施指南：人体临床试验 V3.1.2 207
- 分析数据模型 参见 ADaM（分析数据模型）
- 分析参数值级元数据 109–110
- 分析结果元数据 110–113, 233
- ANALYSISDATASET 元数据 111
- ANALYSISVARIABLES 元数据 111
- ARCHIVELOCATIONID 元数据 16
- ARM 变量 66
- ARMCD 变量 66
- ARM DEMOGRAPHIC_TRT 格式 32
- ARROW 变量 250
- AST（天门冬氨酸氨基转移酶）176
- AVAL 变量 115, 130
- AVALCAT 变量 130
- **B**
- Base SAS 关于 14, 30 不良事件数据集 210 背景 57–58 构建 SDTM 数据集 61–66 研究 XYZ123 的临床标准设置 58–61 创建空 SDTM 域数据集 32–35





### Base SAS (继续)
- 创建 SDTM 代码表 SAS 格式目录 31-32
- 创建 SDTM 研究日变量 36-37
- 创建 SDTM-DTC 变量 35-36
- define.xml 66-71
- 人口学数据集 211-212
- 给药数据集 212-214
- 使用 Base SAS 实现 CDISC SDTM 29-55
- 实验室数据集 215-221
- SDTM 转换的宏和工具 30-38
- 疼痛评分数据集 221-222
- 排序最终 SDTM 领域数据集 37-38
- 源数据程序 210-222
- BASE 变量 130
- BDS (基本数据结构) 10, 128-130
- 胆红素 (BILI) 176
- BLAs (生物制品许可申请) 2
- BRIDG (生物医学研究整合领域组) 205
- 构建
  - 另请参见创建
  - SDTM 数据集 32-35, 38-54, 61-66
  - 特殊用途 DM 38-42, 63-66, 89-97
  - SUPPPDM 领域 38-42, 63-66, 89-97
- BY DISPLAYID NOTSORTED 语句 250
- BY 变量 176

### C
- 病例报告表 (CRF) 1
- 病例报告汇总数据定义规范 (CRT-DDS 或 define.xml) 最终版本 1.0 (网站) 15
- CDASH (临床数据采集标准协调标准) 5
- CDER 常见问题文档 3, 196
- CDISC
  - 使用数据的优势 171
  - 数据审查与分析 171, 172-183, 183-185
  - 未来方向 207
  - 使用 Base SAS 实现 SDTM 29-55, 146-150
  - 模型版本控制 206-207
  - 使用原因 1-3
  - 实施标准的场景 10-11
  - 网站 8, 19, 107
- CDISC 已发布元数据 74
- &CFB 宏 130
- 数据集成面临的挑战 188-189
- 字符变量 21
- CHG 变量 130
- CLASS 语句 16
- 临床数据采集标准协调 (CDASH) 标准 5
- 研究 XYZ123 的临床标准设置 58-61
- 定义临床研究 79-82
- 临床试验存储库 (CTR) 206
- CNSR 变量 133
- CODEDVALUE 元数据 20
- 代码表元数据
  - ADaM (分析数据模型) 元数据 232
  - SDTM (研究数据汇总模型) 19-21, 226-228
- CODELISTDICTIONARY 元数据 20
- CODELISTNAME 元数据 18, 20, 23
- CODELISTVERSION 元数据 21
- 编码字典 194-195
- 在命令行模式下运行 OpenCDISC 验证器 158-162
- COMMENT 元数据 17, 22, 108
- 注释特定元数据 75
- COMPLETED STUDY 变量 133
- 计算方法元数据
  - ADaM (分析数据模型) 元数据 232
  - SDTM (研究数据汇总模型) 24-25, 228
- COMPUTATIONALMETHODOID 元数据 108
- COMPUTATIONMETHOD 元数据 24
- COMPUTATIONMETHODOID 元数据 18, 22, 24
- -config 选项 160
- CONFIG 参数 167
- -config=define= 选项 160
- 修改配置文件 156-158
- CONTENTS 过程 95
- 在本机 SAS 和 5.0 版传输文件之间转换 199-200
- 将 SDTM 3.1.2 标准复制到 XYZ123 58
- CQ01NAM 变量 131, 132
- 创建
  - 另请参见构建
  - 不良事件领域 (AE) 47-49, 97-98
  - define 文件生成程序 67-71
  - define 文件元数据 66-67
  - define.xml 25-26, 66-71, 103-105, 113
  - 效力数据集 (ADEF) 128-130
  - 空 SDTM 领域数据集 32-35
  - EX (暴露干预) 领域 49-51, 100
  - LB (实验室发现) 领域 42-45, 100-101
  - SAS 格式目录 31-32
  - SDTM 领域 89-103
  - SDTM 研究日变量 36-37
  - SDTM-DTC 日期变量 35-36
  - 试验设计模型领域 51-54, 101
  - XP (疼痛量表自定义发现) 领域 45-47, 99-100
- CRF (病例报告表) 1
- CRIT1 文本字符串 109, 115
- CRIT1FL 变量 115, 130, 184
- CROs 2, 4
- CTR (临床试验存储库) 206
- 在 SDTM 生产中使用自定义代码 101-102
- 在 JMP Clinical 中自定义 181-183

### D
- 数据集成挑战 188-189
  - 策略 189-195
  - 提交工具和 195-200
- DATA 步 250, 251
- DATA 步代码 102, 119, 130
- &DATALIST 宏 198
- DATA_NULL_ 步 250
- 通过 SAS 临床标准工具包清空数据集创建者 61-62
- 数据集
  - ADaM (分析数据模型) 183-185
  - EMPTY ** 数据集 34
  - 空 SDTM 领域 32-35
  - EMPTY_ADEF 130
  - FORMATDATA 84, 92, 93
  - 受试者层级 (ADSL) 125-128, 190-192
  - SUPP 124
  - SUPPQUAL 124
  - 时间至事件分析 (ADTTE) 133-136
  - 验证控制 140-141
  - WORK 124
- DATASETS 参数 168
- 日期转换 118-120
- 日期变量 17
- 日期时间转换 118-120
- 日期时间变量 17
- Define 头元数据
  - ADaM (分析数据模型) 元数据 229
  - SDTM (研究数据汇总模型) 228
- DEFINE 参数 167
- define.xml
  - ADaM (分析数据模型) 107-108
  - Base SAS 66-71
  - 构建 25-26, 66-71, 103-105, 113
  - 创建生成程序 67-71
  - 定义文件创建 SAS 程序 26 定义文件头元数据 26
  - 元数据 66-67
  - 导航 113-116
  - 呈现 113-116
  - SAS 临床标准工具包 66-71
  - 使用 SAS 临床数据集成创建 103-105
- 定义
  - 临床研究和子文件夹 79-82
  - 文件创建 SAS 程序 26
  - 文件头元数据 26
  - 目标 SDTM 数据集 85-87
- DEMOGRAPHIC TRT 变量 32
- 人口学数据集源数据程序 211-212
- DILI (药物性肝损伤) 176
- %DIRDELIM 宏 199
- DISPLAYFORMAT 元数据 18, 22
- DISPLAYID 元数据 111, 112
- DISPLAYNAME 元数据 111
- DOCLEAFID 元数据 250
- DOCTITLE 元数据 250
- DOCUMENTATION 元数据 108, 111, 112, 250
- DOMAIN 元数据 17
- 通过 SAS 临床标准工具包进行领域排序 62
- DOMAINKEYS 元数据 15
- DOMAINS 参数 121-124
- 给药数据集源数据程序 212-214
- DO-WHILE 循环 198, 251
- 药物性肝损伤 (DILI) 176
- 药物性肝损伤：上市前临床评估 (FDA) 176
- %DTC2D2T 宏 126, 130, 132

### E
- eCTD (FDA) 3
- EDC (电子数据采集) 系统 4
- 编辑
  - XYZ123 元数据 58-59
  - XYZ123 SAS 临床标准工具包控制文件 59-60
- 创建效力数据集 (ADEF) 128-130
- 电子数据采集 (EDC) 系统 4
- EMPTY ** 数据集 34
- 创建空 SDTM 领域数据集 32-35
- EMPTY_ADEF 数据集 130
- 评估报告文件和报告结果 152-156
- EVNTDESC 变量 133
- EVS (NCI 企业词汇服务) 19
- 创建 EX (暴露干预) 领域 49-51, 100
- 交换非临床数据 203-204
- EXIT 命令 161
- 外部链接元数据 234
- externalxml 69
- 外部转换 90-91

### F
- FDA
  - 支持数据标准的文档和事件 3
  - Janus 206
  - 安全与创新法案 (FDASIA) 206
  - 由...使用 OpenCDISC 验证器 150-151
- FDASIA (FDA 安全与创新法案) 206
- 定义文件创建 SAS 程序 26
- 定义文件头元数据 26
- FILEOID 元数据 26
- FILES 参数 167
- 排序最终 SDTM 领域数据集 37-38
- 浮点变量 17, 20
- FORMATDATA 数据集 84, 92, 93
- %FROMEXP 宏 200

### G
- 治理，需求 5-6
- 行业指南：疗效综合摘要 (FDA) 188
- 行业指南：上市前风险评估 (FDA) 188

### H
- Healthcare Link (网站) 207
- HL7 (国际七级卫生标准) 204-205
- HTMLLENCODE 语句 250
- Hy's Law 筛选例程 176-180

### I
- ICH M4E(R1)-模块 2 临床概览和临床摘要 188
- IDVAR 变量 124
- IHE (医疗保健企业整合) 207
- 实施指南 (ADaM IG 版本 1.0) 8-11
- 实施策略
  - ADaM 注意事项 8-11
  - CDASH 5
  - CDISC 1-3
  - 模型 4
  - 治理需求 5-6
  - SDTM 注意事项 6-8
- 实施
  - ADaM 117-137
  - 使用 Base SAS 实现 CDISC SDTM 29-55
- IMPORT 过程 101, 250
- INDEX 变量 100
- 安装 OpenCDISC 验证器 151
- 整型变量 17, 20
- 疗效综合摘要 187
- 安全性综合摘要 187
- 医疗保健企业整合 (IHE) 207
- 集成 187
- ISO 8601 日期转换 118-120
- IRESERVEDCDATA 元数据 15
- ITEMOID 元数据 250

### J
- Janus 206
- JMP Clinical
  - 自定义 181-183
  - 入门 172-176
  - 患者档案 180-181
  - 安全性分析 176-180
  - 与...的安全性评估 172-183

### K
- Kaplan-Meier 估计 184
- KEEPSTRING 宏 34

### L
- LABEL 元数据 15, 17, 22
- 实验室源数据程序 215-221
- 创建 LB (实验室发现) 领域 42-45, 100-101
- LBCAT 变量 101
- LBTEST 变量 101
- LBTESTCD 变量 101
- LEAFID 变量 112, 250
- LEAFRELPATH 变量 250
- LENGTH 语句 17, 22
- 库 32, 38, 42, 45, 47, 49, 63
- LIFETEST 过程 184
- LLT (较低级术语) 194
- 查找转换 92-94

### M
- 宏
  - &ADFKEEPSTRING 130
  - &ADSLKEEPSTRING 127
  - &CFB 130
  - &DATALIST 198
  - %DIRDELIM 199
  - %DTC2D2T 126, 130, 132
  - %FROMEXP 200
  - KEEPSTRING 宏 34
  - make_codelist_format.sas 30
  - make_cd_date.sas 30
  - make_empty_dataset.sas 30
  - %make_define_SAS 235-251
  - %MAKE_EMPTY_DATASET 126-127
  - %MAKE_SORT_ORDER 127
  - make_sdm_dmy.sas 30
  - make_sort_order.sas 30
  - MAXLENGTH 196-198
  - %MAXLENGTH129 199, 201
  - %MERGSUPP 121-124, 126, 200
  - 作为...运行 OpenCDISC 验证器 165-167
  - %run_opendisc 201
  - 用于 SDTM 转换 30-38
  - &SeverityVarMH 182





#### 宏（续）
&TermVARMHI 183
%TOEXP 199, 201
&VARLIST 198
make_codelist_format.sas 宏 30
make_dtc_date.sas 宏 30
make_empty_dataset.sas 宏 30
%make_define_sas 宏 235–251
%MAKE_EMPTY_DATASET 宏 126, 127
%MAKE_SORT_ORDER 宏 127
make_sdtm_dy.sas 宏 30
make_sort_order.sas 宏 30
MANDATORY 元数据 18, 23
MAXLENGTH 宏 196–198
%MAXLENGTH 宏 199, 201
MedDRA 代码 194–195
合并补充限定符 120–124
%MERGSUPP 宏 121–124, 126, 200
元数据
- 另请参阅特定类型
- 在 ADaM (Analysis Data Model) 中 108–109
- 分析参数值级 109–110
- 分析结果 110–113, 233
- CDISC 发布 74
- 代码列表 19–21, 226–228, 232
- 公司特定 75
- 文件头 26
- 参考数据集 141–142
- SAS 临床数据集成 74–78
- SDTM (研究数据汇总模型) 14–15
- 源数据集 141–142
- 值级 22–24, 228
MHBODYSY 变量 181
MHDECOD 变量 181–183
MHSEV 变量 182
MHTERM 变量 182
MHTOXGR 变量 182
模型文档 (ADaM 版本 2.1) 8–11
模型版本控制 206–207
模型 4
修改配置文件 156–158
MONTH3DT 变量 99

MONTH6DT 变量 99

### N
NAME 元数据 15
导航，在 define.xml 中 113–116
NCI (国家癌症研究所) 156
NCI 企业词汇服务 (EVS) 19
NDAs (新药申请) 2
非临床数据交换 203–204
NOXWAIT 选项 161
number 变量 21

### O
OID 元数据 15
OpenCDISC 验证器
- 关于 140, 150–151, 164–165
- 评估报告文件和报告结果 152–156
- 安装 151
- 修改配置文件 156–158
- 运行 151–160
- 作为宏运行 165–167
- 在命令行模式下运行 158–162
OPENCDISC.PATH 参数 167
ORIGIN 元数据 17, 22, 108
OUTLIB 参数 124

### P
PAIN ADVERSE EVENT 变量 133
PAIN RELIEF 变量 133
疼痛量表自定义结果 (XP) 域，创建 45–47, 99–100
疼痛评分数据集源数据程序 221–222
PAIN WORSENING 变量 133
PAIN3MO 变量 99
PAINBASE 变量 99
PAN6MO 变量 99
PARAM 变量 109, 251
PARAMCD 变量 109, 251
参数不变性 130
参数级元数据 232
参数
- ADAMLIB 168
- CONFIG 167
- DATASETS 168
- DEFINE 167
- DOMAINS 121–124
- FILES 167
- OPENCDISC.PATH 167
- OUTLIB 124
- REFDT 119, 130, 132
- SOURCELIB 124
- SOURCES 167
- SRCLIB 168
- VALIDATORJAR 167
PARAM LIST 元数据 111, 251
患者档案，在 JMP Clinical 中 180–181
PDUFA (处方药用户费法案) 2
PhaseForward's WebSDM 140–142
关于申请的考虑事项 1. Meta-Analyses; 2. One Pivotal Study (EMA) 188
处方药用户费法案 (PDUFA) 2
PRM (协议表示模型) 205–206, 207
PROBLEM 元数据 169–170
PROBTYPE 元数据 169–170
过程
- 关于 183–185
- CONTENTS 95
- IMPORT 101, 250
- LIFETEST 184
- TRANSPOSE 95, 100
PROGRAM 元数据 112
PROGRAMMINGCODE 元数据 112
协议表示模型 (PRM) 205–206, 207
PROTOCOLNAME 元数据 26
以电子格式提供监管提交 - 标准化研究数据 (FDA) 3
PURPOSE 元数据 15

### Q
QLABEL 变量 96
QNAM 值 96, 124
QVAL 变量 96

### R
RACE 变量 66
RANDOMIZEDT 99
RANK 元数据 20
REASON 元数据 111
REFDT 参数 119, 130, 132
参考数据集元数据 141–142
参考信息模型 (RIM) 205
注册
- 源数据集 82–84
- XYZ123 标准 60–61
监管提交
- 关于 187–188
- 数据集成与 195–200
- 指导 188
- 准备 200–201
RENAME 子句 65
呈现，在 define.xml 中 113–116
REPEATING 元数据 15
评估报告文件/结果 152–156
-report= 选项 160
-report:overwrite= 选项 160
RESULTID 元数据 111
RESULTNUM 元数据 250
RFENDTC 变量 65
RFSTDTC 变量 65
RFXSTDTC 域 157–158
RIM (参考信息模型) 205
ROLE 元数据 18, 23, 108
ROLECODELIST 元数据 18, 23, 108
运行 OpenCDISC 验证器
- 在命令行模式下 158–162
- 图形用户界面 151–152
- 作为宏 165–167
%run_opendisc 宏 201

### S
安全与创新法案 (FDASIA) 206
安全性评估，使用 JMP Clinical 172–183
SAFETY 标志 176
SAS 临床数据集成工具
- 关于 14, 146–150
- 创建 define.xml 103–105
- 创建 SDTM 域 89–103
- 使用 73–105 实现 CDISC SDTM
- 元数据 74–78
- 设置默认值 87–88
- 研究设置 78–88
- 使用以创建 define.xml 103–105
SAS 临床标准工具包
- 关于 140
- 背景 57–58
- 构建 SDTM 数据集 61–66
- 研究 XYZ123 的临床标准设置
  - 58–61
- define.xml 66–71
- 通过 62 进行域排序
- 通过 61–62 进行数据集清空创建
- 设置 140–142
- 验证程序 142–146
SAS 临床标准工具包 1.3: 用户指南 58, 60, 140, 146
SAS 格式目录，创建 31–32
SCHEMALOCATION 元数据 26
SDTM (研究数据汇总模型)
- 关于 1, 4, 38
- AE (不良事件) 事件域 47–49, 97–98
- 用于转换的 Base SAS 宏和工具 61–62
- 构建数据集 32–35, 38–54, 61–66
- 代码列表元数据 19–21, 226–228
- 计算方法元数据 24–25, 228
- 注意事项 6–8
- 将 3.1.2 标准复制到 XYZ123 58
- 创建域 89–103
- 定义头元数据 228
- EX (暴露干预) 域 49–51, 100
- LB (实验室发现) 域 42–45, 100–101
- 元数据 14–15
- 特殊用途 DM 38–42
- SUPPPDM 域 38–42
- 目录元数据 15–16, 223
- TDM (试验设计模型) 域 51–54, 101
- 转换作业模板化以供重用 102–103
- Terminology.txt 文件 156
- 在生产中使用自定义代码 101–102
- 值级元数据 22–24, 228
- 变量级元数据 16–19, 224–226
- XP (疼痛量表自定义结果) 域 45–47, 99–100
SDTM 研究日变量，创建 36–37
SDTM 验证
- 关于 139–140
- OpenCDISC 验证器 150–162
- SAS 临床数据集成 146–150
- SAS 临床标准工具包 140–146
SDTM-DTC 日期变量，创建 35–36
SE (受试者元素) 域 101
SELECTIONCRITERIA 元数据 111
SENDIG (SEND 实施指南) 203
SET 语句 65
设置
- SAS 临床数据集成默认值 87–88
- 变量长度 196–198
设置
- SAS 临床数据集成元数据 75–78
- SAS 临床数据集成研究 78–88
- SAS 临床标准工具包 140–142
&SeverityVarMM 宏 182
SEX 变量 66
SIGNIFICANTDIGITS 元数据 17, 22
排序最终 SDTM 域数据集 37–38
SORTSTRING 变量 62
源 38, 42, 47, 49, 63
源数据程序
- 不良事件数据集 210
- 人口学数据集 211–212
- 给药数据集 212–214
- 实验室数据集 215–221
- 疼痛评分数据集 221–222
源数据集元数据 141–142
源数据集，注册 82–84
-source= 选项 160
sourcedata 67, 69
SOURCEDATASET 元数据 21
SOURCELIB 参数 124
sourcemetadata 67
sourceootpath 67, 69
SOURCES 参数 167
SOURCETYPE 元数据 21
SOURCEVALUE 元数据 21
SOURCEVARIABLE 元数据 21
特殊用途 DM
- 构建 38–42, 63–66
- 创建 89–97
电子表格 (ADaM 元数据) 108–113
SQL Join 转换 91
RCDOM 变量 136, 167–170
SRCLIB 参数 168
SRCEQ 变量 136, 167–170
SRCVAR 变量 167–170
非临床数据交换标准 203–204
STANDARD 元数据 26
语句
- CLASS 16
- BY DISPLAYID NOTSORTED 250
- HTMLLENCODE 250
- LENGTH 17, 22
- SET 65
- WHERE 91, 93, 176
数据集成策略
- 关于 189–190
- 选择数据 193–194
- 编码字典 194–195
- 受试者级数据集 190–192
实施策略
- ADaM 注意事项 8–11
- CDASH 5
- CDISC 1–3
- 模型 4
- 治理的必要性 5–6
- SDTM 注意事项 6–8
STRUCTURE 元数据 15
研究数据汇总模型
- 另请参见 SDTM (研究数据汇总模型)
研究 XYZ123
- 临床标准设置 58
- 将 3.1.2 标准复制到 58
- 编辑元数据 58–59
- 编辑 SAS 临床标准工具包控制文件 59–60
- 注册标准 60–61
基于研究的自定义代码列表格式目录 141
STUDYDESCRIPTION 元数据 26
STUDYID 变量 95
STUDYNAME 元数据 26
STUDYOID 元数据 26
studyoutputpath 67, 69
STYLESHEET 元数据 26
子文件夹，定义 79–82
受试者元素 (SE) 域 101
受试者序列生成器转换 97–98
SUBJECT 变量 90
受试者访视 (SV) 域 101
受试者级数据集 (ADSL) 125–128, 190–192
SUBJID 变量 66
监管提交
- 关于 187–188
- 数据集成与 195–200
- 指导 188
- 准备 200–201
SUPP 数据集 124
SUPPPD 域 38–42, 63–66, 89–97
补充限定符，合并 120–124
SUPPQUAL 数据集 124
SV (受试者访视) 域 101
TA (试验分组) 101





- 目录元数据
- ADaM（分析数据模型）元数据 230
- SDTM（研究数据汇总模型）15-16, 223
- 目标SDTM数据集，定义 85-87
- TDM（试验设计模型）域，创建 51-54, 101
- TE（试验要素）101
- SDTM转换作业模板化以供重用 102-103
- &TermVARMH宏 183
- TESTCD变量 196
- 文本变量 17, 20
- TI（试验纳入）101
- 时间变量 17
- 时间至事件分析数据集（ADTTE）133-136
- 标题元数据 250
- %TOEXP宏 199, 201
- 工具
  - ADaM（分析数据模型）118-124
  - 数据集成与提交 195-200
  - 用于SDTM转换 30-38
  - 可追溯性检查 167-170
- 已翻译元数据 20
- 传输文件，在原生SAS与5.0版本之间转换 199-200
- TRANSPOSE过程 95, 100
- 转置转换 94-97
- 试验分组（TA）101
- 试验设计模型（TDM）域，创建 51-54, 101
- 试验要素（TE）101
- 试验纳入（TI）101
- 试验摘要（TS）101
- 试验访视（TV）101
- trialdesign.xls 51
- TRTSEQA变量 192
- TRTSEQP变量 191
- TS（试验摘要）101
- TV（试验访视）101
- 类型元数据 17, 20, 22

### U
- UML（统一建模语言）205
- UNIQUEID变量 66, 90
- "升级版本" 189
- USUBJID变量 66, 95, 98, 101, 189

### V
- 验证，ADaM 163-170
- 验证，SDTM
  - 关于 139-140
  - OpenCDISC验证器 150-162
  - SAS临床数据集成 146-150
  - SAS临床标准工具包 140-146
  - 验证控制数据集 140-141
  - 验证属性文件 142
- VALIDATORAJAR参数 167
- 值级元数据 22-24, 228
- VALUELEVELSTD元数据 18, 22, 110
- VALUEUNIT元数据 22
- 变量长度，设置 196-198
- 变量元数据 17
- 变量级元数据
  - ADaM（分析数据模型）元数据 108-109, 224-226, 230-231
  - SDTM（研究数据汇总模型）16-19, 224-226
- 变量
  - BY 176
  - ABLFL 130
  - ADY 119
  - AEBODSYS 181
  - AEDECOD 181
  - ARM 66
  - ARMCD 66
  - ARROW 250
  - AVAL 115, 130
  - AVALCAT 130
  - BASE 130
  - 字符型 21
  - CHG 130
  - CNSR 133
  - COMPLETED STUDY 133
  - CQ01NAM 131, 132
  - CRIT1FL 115, 130, 184
  - 日期型 17
  - DEMOGRAPHIC TRT 32
  - EVNTDESC 133
  - 浮点型 17, 20
  - IDVAR 124
  - INDEX 100
  - 整型 17, 20
  - LBCAT 101
  - LBTEST 101
  - LBTESTCD 101
  - LEAFID 112, 250
  - LEAFRELPATH 250
  - MHBODSYS 182
  - MHDECOD 181–183
  - MHSEV 182
  - MHTERM 182
  - MHTOXGR 182
  - MONTH3DT 99
  - MONTH6DT 99
  - 数值型 21
  - PAIN ADVERSE EVENT 133
  - PAIN RELIEF 133
  - PAIN WORSENING 133
  - PAIN3MO 99
  - PAINBASE 99
  - PANGM0 99
  - PARAM 109, 251
  - PARAMCD 109, 251
  - QLABEL 96
  - QVAL 96
  - RACE 66
  - RANDOMIZEDT 99
  - RFENDTC 65
  - RFSTDTC 65
  - SEX 66
  - SQRTSTRING 62
  - SRCDOM 136, 167–170
  - SRCSEQ 136, 167–170
  - SRCVAR 167–170
  - STUDYID 95
  - SUBJECT 90
  - SUBJID 66
  - TESTCD 196
  - 文本型 17, 20
  - 时间型 17
  - TRTSEQA 192
  - TRTSEQP 191
  - UNIQUEID 66, 90
  - USUBJID 66, 95, 98, 101, 189
  - VISIT 101
  - VISITDY 145
  - VISITNUM 100, 174
  - VSTRESN 109
  - VSTEST 109
  - VSTESTCD 109
  - &VARLIST宏 198
  - VARNUM元数据 17
  - 版本元数据 26
  - VISIT变量 101
  - VISITDY变量 145
  - VISITNUM变量 100, 174
  - VSTRESN变量 109
  - VSTEST变量 109
  - VSTESTCD变量 109

### W
- Web论坛（OpenCDISC.org）158
- WebSDM 140–142
- 网站
  - ADaM时间至事件分析基础数据结构文档 133
  - ADaM已发布验证检查 163
  - 生物医学研究集成域组（BRIDG）205
  - 病例报告汇总数据定义规范（CRT-DDS或define.xml）最终版本1.0 15
  - CDASH（临床数据采集标准协调）标准 5
  - CDISC 8, 19, 107
  - Healthcare Link 207
  - %MAXLENGTH2宏 199, 201
  - OpenCDISC 156
  - OpenCDISC验证规则 157
  - OpenCDISC验证器 150, 158
  - PRM（方案表示模型）205
  - SAS传输文件 199
  - SENDIG（SEND实施指南）203
  - NCI数据的制表符分隔文件 156
  - 可追溯性检查 168
  - WHERE语句 91, 93, 176
  - WORK数据集 124

### X
- XP（疼痛量表自定义结果）域，创建 45-47, 99-100
- XPTESTCDVALUE元数据 110
- XSYNC选项 161

### Z
- Zimmerman, Hy, 博士 176

## 通过SAS图书加速您的SAS®知识

了解我们的作者及其图书，下载免费章节，获取示例代码和数据，更多内容请访问 support.sas.com/authors。

浏览我们的完整目录，找到适合您的更多图书，请访问 support.sas.com/bookstore。

订阅我们的月度电子通讯，获取新图书、文档和技巧的最新信息——直接发送到您的邮箱，请访问 support.sas.com/sbr。

浏览和搜索按版本和产品分类的免费SAS文档，请访问 support.sas.com/documentation。

电子邮件：sasbook@sas.com 电话：800-727-3228

![](img/0b98b043edf642004ee0a0c6df35e2b6_285_0.png)

![](img/0b98b043edf642004ee0a0c6df35e2b6_285_1.png)
