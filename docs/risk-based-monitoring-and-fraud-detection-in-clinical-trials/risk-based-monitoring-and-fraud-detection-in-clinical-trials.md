# 临床试验基于风险的监测和欺诈检测：JMP 和 SAS 使用指南






![](img/18ac11667c06ef28be00500e68b70893_0_0.png)




## 目的

制药行业越来越多地讨论并撰写文献，探讨如何通过集中监测技术提高效率并降低成本。所谓基于风险的监测（RBM）利用对临床试验数据和站点指标的集中计算机化审查，来确定临床站点是否以及何时应通过现场监测访问接受更广泛的质量审查。RBM 的好处不仅限于成本：统计和图形检查可以确定数据中是否存在异常值或异常模式，可以在站点之间进行比较以评估绩效并识别潜在的欺诈数据或未校准或故障设备，并且可以在试验进行期间识别和解决问题。正如最近关于该主题的 FDA 指南中所述，RBM 通过明确定义的方案以及充分的培训和沟通，迫使赞助商采取更主动的质量方法，并通过突出对患者安全和最终研究结果完整性最重要的数据来实现这一点。还进一步强调了灵活性和适应性：在问题出现时做出响应以防止进一步问题，并愿意在试验进行期间实施额外的保障措施或改进程序以解决不足之处。

本书的主要目标是描述使用 JMP 和 SAS 对临床试验进行集中监测的实际实现。这包括通过定义风险指标及其相应阈值进行 RBM 分析、识别患者和研究者实施欺诈的方法，以及其他可视化和分析技术以增强安全性和质量审查。第二个同样重要的目标是推广这些方法论，并与从业者建立对话，以持续改进分析技术和软件。通过集中监测控制临床试验成本非常重要，因为这些费用最终会转嫁给消费者；控制成本是保持药物对需要的人负担得起的一种方式。此外，我们将在本书中反复看到，集中监测满足良好临床实践的需求——保护试验参与者的福祉，并保持高水平的数据质量以确保最终分析结果的有效性和完整性。虽然本书是从药物开发的角度编写的，但所描述的方法同样适用于生物制品（即疫苗）或医疗器械的临床试验。





## 这本书适合你吗？

任何临床试验都是多元化团队努力的结果。该团队包括临床医生、统计学家、数据经理、程序员、监管专员和监查员，仅举几例。每位团队成员在试验数据审查中都有自己的角色，每个人都带来了独特的技能组合，这对于理解患者安全、方案依从性或可能影响最终分析、临床研究报告以及后续监管审查和批准的数据不足至关重要。鉴于JMP Clinical具有交互性、动态性和图形化特点，我衷心希望临床试验团队中的任何个人都能利用本书及其中包含的示例，来简化、加速和丰富他们对临床试验数据的审查。虽然JMP Clinical使用了SAS，但不期望也不要求用户具备任何SAS编程经验。

## 先决条件

熟悉JMP的用户可以期望与JMP Clinical获得类似的体验；分析和报告可通过菜单驱动的点击式界面获得。基础的JMP知识很有用（虽然不是必需的），可以通过**帮助**菜单中的**教程**、**帮助 > 书籍**下的PDF图书**发现JMP**和**使用JMP**获得，也可以参考Curt Hinrichs和Chuck Boiler编写的**JMP精要**第二版。本书高度关注临床试验的运营和数据方面。熟悉这些领域将带来更愉快的阅读体验。临床数据交换标准联合会(CDISC)的数据标准是使用JMP Clinical的要求，并在本书中广泛讨论。熟悉这些标准很有用，尽管本书以基础层面进行了阐述。

## 关于示例

## 用于开发本书内容的软件

JMP Clinical 5.0是本书关注的软件基础，是一个组合产品，包含用于Base SAS、SAS/GRAPH和SAS/ACCESS to PC文件的JMP 11.1和SAS 9.4 M1，以及用于SAS/IML、SAS/STAT和SAS/Genetics的SAS分析版本12.3。还包括用SAS和JMP脚本语言(JSL)编写的宏，用于生成特定于JMP Clinical的各种分析和报告。

然而，最直接的答案就是JMP Clinical 5.0。

## 示例代码和数据

尼卡地平临床试验的数据已包含并随JMP Clinical一起提供。用户应能立即访问这些数据。

您可以通过链接到其作者页面http://support.sas.com/publishing/authors来访问本书的其他支持文件。选择作者姓名。然后，查找本书的封面缩略图，并选择示例代码和数据以显示本书中包含的SAS程序。

有关提供示例代码和数据的所有书籍的字母列表，请参见http://support.sas.com/bookcode。选择标题以显示书籍的示例代码。

如果您无法通过网站访问代码，请发送电子邮件至saspress@sas.com。

## 本书中使用的输出和图形

所有输出均使用JMP Clinical 5.0生成，并使用FullShot 9.5 Professional捕获。

## 其他资源

SAS为您提供丰富多样的资源，帮助您培养SAS技能并探索和应用SAS软件的全部功能。无论您身处专业还是学术环境，我们都有学习产品可以帮助您最大限度地利用SAS投资。

## 保持联系

我们期待收到您的来信。我们欢迎问题、评论和疑虑。如果您想就特定书籍与我们联系，请在通信中包含书籍标题。

## 通过SAS Press联系作者

- 通过电子邮件：saspress@sas.com
- 通过网页：http://support.sas.com/author_feedback

### SAS图书

有关通过SAS提供的所有书籍的完整列表，请访问http://support.sas.com/bookstore。
电话：1-800-727-3228
传真：1-919-677-8166
电子邮件：sasbook@sas.com

### SAS图书报告

通过订阅SAS图书报告月度电子通讯，接收关于所有新SAS出版物的最新信息。访问http://support.sas.com/sbr。

### 与SAS一起出版

SAS正在招募作者！您有兴趣写书吗？访问http://support.sas.com/saspress了解更多信息。

## 关于作者

![](img/18ac11667c06ef28be00500e68b70893_8_0.png)

Richard C. Zink是SAS公司JMP生命科学部门的首席研究统计学家开发人员。他目前是JMP Clinical的开发人员，这是一款旨在简化临床试验数据审查的创新软件包。他在2011年加入SAS，此前在制药行业工作了八年，在那里他为被诊断患有慢性乙型肝炎感染、慢性髓系白血病、青光眼、干眼病、睑缘炎或囊性纤维化的患者设计和分析了临床试验；他还参与了美国和欧洲的药品申报以及两次FDA咨询委员会听证会。在不积极承担临床开发职责时，他支持非临床开发、制药科学以及销售和营销活动。

Richard是美国统计协会生物制药分会、药物信息协会和制药行业统计学家的活跃成员。他目前是《治疗创新与监管科学》（原《药物信息杂志》）统计学部分的编辑。他经常在研讨会和科学会议上发表演讲，并为统计学和临床试验课程讲课。他的研究兴趣包括上市前和上市后不良事件分析、治疗反应增强患者的亚组识别，以及临床试验中的基于风险的监测和欺诈检测。

Richard拥有北卡罗来纳大学教堂山分校的生物统计学博士学位，拥有20多年的SAS编程经验。这是他的第一本书。

## 致谢

这本书最初是在修剪前院草坪时一时灵感（读作：疯狂）构思而成，没有许多个人的贡献和支持，这本书就不会存在。

感谢SAS Press的Stacey Hamilton、Cindy Puryear和Shelley Sessoms的热情和鼓励。感谢审稿人提供了改进本书内容和清晰度的深刻评论，并感谢Brenna Leath使全文保持一致。

感谢JMP生命科学团队在JMP Clinical的开发、文档编写、测试和推广中发挥的关键作用：Wenjun Bao、Tzu-Ming Chu、John Cromer、Drew Foglia、Lili Li、Geoffrey Mann、Kelci Miclaus、Thomas Pedersen、Anisa Scott、Susan Shao、Luciano Silva和Russ Wolfinger。

感谢JMP对生命科学的支持，尤其是John Sall、Laura Archer、Jim Borek、Anne Bullard、Jian Cao、Shannon Conners、Ian Cox、Wu Deng、Xan Gregg、Bob Hickey、Jordan Hiller、Kiyomi Kato、Chris Kirchberg、Laura Lancaster、Sheila Loring、Bernard McKeown、Arati Mejdal、Adam Morris、Valérie Nedbal、Chung-Wei Ng、John Ponte、Doug Robinson、Julie Stone、Nala Sun、Kyoko Takenaka、Walter Teague、Nan Wu和Da Zhang。感谢SAS，尤其是Wendy Cizka、Anders Larsen、Gene Lightfoot、Jamie Powers、Laurie Rose、Wayne Saraphis和Diana Witt。

特别感谢Andy Lawton的慷慨反馈和建议。感谢Shrikant Bangdiwala、Jon Blatchford、Nancy Geller和Gary Kennedy分享他们的见解，并感谢那些人数太多无法一一提及的人（反复）问：“你不能只是让我看看有什么新内容吗？”

感谢我的妻子Sarah，她在我所做的一切中给予我爱和支持。还要感谢她的编辑和建议，这些建议让世界一直以为我对语法规则有合理的掌握。感谢我的儿子Eli和Abram，他们让我每天都微笑，并不断提醒我看到万物中的奇迹和喜悦。

最后，感谢我的父母多年来的爱与鼓励。没有他们持续的支持，我就不会享有如此多的成功，这本书也不可能出版。

此书献给Anne和Frank Viscardi。感谢你们让饼干罐始终装满。





![](img/18ac11667c06ef28be00500e68b70893_12_0.png)

# 1. Introduction

- 1.1 Overview ........................ 1
- 1.2 Topics Addressed in This Book ........................ 3
  - 1.2.1 Risk-Based Monitoring ........................ 3
  - 1.2.2 Fraud Detection ........................ 5
  - 1.2.3 Snapshot Comparisons ........................ 7
- 1.3 The Importance of Data Standards ........................ 8
- 1.4 JMP Clinical ........................ 9
- 1.5 Clinical Trial Example: Nicardipine ........................ 13
- 1.6 Organization of This Book ........................ 15
- References ........................ 15

## 1.1 Overview

Pharmaceutical development is an extremely complex affair. Once a promising compound is identified, steps are taken to optimize the chemical properties and formulation, understand the pharmacokinetics, pharmacodynamics, and safety through animal testing, then introduce the drug into humans to identify an efficacious and safe dose that can address some unmet medical need. The process involves countless tests and experiments, identifying clinicians to recruit patients into clinical trials, communicating with vendors for supplies or analysis, and routinely contacting regulatory agencies to ensure standards are met or to disclose any safety signals. There are study data to retrieve, monitor, and prepare for analysis and submission; frequent reviews to identify safety and quality concerns; scores of statistical analyses to perform; and study reports to author. This effort is made even more difficult for multinational trials: Documents require translation; differing time zones and holidays affect schedules; supplies, samples, and personnel travel long distances; and new rules and requirements are applied based on local regulatory bodies. And all of this has to happen in a timely fashion; patents are of limited duration and allow a brief opportunity for the sponsor to recoup its investment.

Given the multitude of tasks and issues just described, the numerous parties involved, and the many pitfalls that can sideline a drug (or vaccine or medical device), it is a bit surprising that the whole affair doesn't collapse on a routine basis. The success of the pharmaceutical industry is due in large part to its adherence to the processes and procedures needed for achieving various goals, as well as its commitment to detailing the resolution of problems that may occur along the way. Standard Operating Procedures (SOPs) are documents that outline the steps necessary to ensure that everything is carried out completely and accordingly, including communicating with the relevant parties both internal and external to the company. SOPs are a regular part of training for all departments and, depending on the topic, may require annual review. There are often SOPs on how to prepare and validate analyses for the final study report, how to address safety concerns that may occur at clinical sites, how to effectively incorporate and manage data monitoring committees for interim study review, and what to do should a regulatory agency perform an audit or inspection. Once in a while, you may find an SOP on SOPs!

So why include a discussion on process and procedure in a book about clinical trial software? For one, the pharmaceutical industry is at a crossroads. Productivity has dropped, clinical trials have become increasingly complex, and the costs of conducting them have skyrocketed [1–4]. Controlling these costs is essential, especially when faced with a low probability of success along the development pathway toward the marketplace. Said costs are ultimately passed on to the consumer; reining in these costs is one way to keep drugs affordable for the people who need them. According to Venet and coauthors, if costs continue to rise at the current pace, clinical trials to establish efficacy and tolerability will become impossible to conduct. This will make drugs unavailable for areas of unmet need, stifling innovation in established treatment areas, or placing an extreme price burden on consumers and health care systems [4].

Many innovations have been suggested and developed to streamline the pharmaceutical development process and improve the likelihood of clinical and regulatory success. For example, adaptive design methodologies allow for early stopping of a clinical trial in the presence of overwhelming efficacy or excess toxicity, or when the novel compound has little chance to distinguish itself from control. Extensive modeling and simulation exercises are used to suggest the most successful path forward in a clinical program based on the available data and reasonable assumptions based on past development. Patient enrichment based on genomic markers is used to select a study population more likely to receive benefit from the drug, resulting in smaller clinical trials. Some innovations have more to do with the operational aspects of clinical trials. These include electronic case report forms (eCRFs), new technologies for collecting diary data or obtaining laboratory samples, or new software that enables the efficient review of data for quality and safety purposes. And still other innovations involve the regulatory submission and review process through electronic submissions and data standards.

While pharmaceutical development is driven by process and performance, it can be slow to implement new ideas, even if they are shown to have substantial benefit. First and foremost, people are naturally resistant to change, particularly if they are comfortable in how they perform a given task. Second, the pace at a pharmaceutical company rarely slows. Individuals involved with evaluating new software, products, or techniques still have to keep the trials for which they are responsible operating smoothly while meeting or exceeding timelines. And clinical trials can last many years; finding an opportunity to implement changes may be difficult. Third, changes brought about through innovation are rarely innocuous; they can affect the processes and performance for multiple groups of individuals. This last point is particularly important to consider, since in order to implement a new method successfully, one must anticipate the growing pains and hiccups that may occur along the way.

This book is concerned with innovating the data review process for clinical trials by introducing software and techniques to steer clear of the manual “review every data point” methods of days past. The new approach moves the reviewer from the static paper environment into an interactive and visual one. First, I promote the centralized and programmatic review of clinical trial data for signals that would indicate safety or quality problems at the clinical sites. Second, I describe methods to help uncover patient and investigator misconduct within the clinical trial. Finally, I discuss some ways to accelerate clinical trial reviews so that reviewers do not spend precious time on previously examined data. Throughout this book, I illustrate the various concepts and techniques using JMP Clinical, which I describe in “1.4 JMP Clinical” on page 9.

Any clinical trial is the result of the efforts of a diverse team. This team includes clinicians, statisticians, data managers, programmers, regulatory associates, and monitors, to name a few. Every team member has a role to play in the review of trial data. Each individual brings a unique skill set important for understanding patient safety, protocol adherence, or data insufficiencies that can affect the final analysis, clinical study report, and subsequent regulatory review and approval. For all of the aforementioned roles, aspects of JMP Clinical can streamline day-to-day work and provide new insights. It is my sincere hope that any individual from the clinical trial team can make use of this book and the examples contained within to streamline, accelerate, and enrich their reviews of clinical trial data. The few places where I get a bit technical or present SAS code or JMP scripts can be skipped by the average reader with no loss to their understanding. Major topics of this book are described in the next section. Each chapter is relatively self-contained so that the reviewer can read sections important to the task at hand.

## 1.2 Topics Addressed in This Book

### 1.2.1 Risk-Based Monitoring

Since 1990, the International Conference on Harmonisation (ICH) has brought together the regulatory bodies of the European Union, Japan, and the United States. The mission of the ICH is to define a set of technical and reporting guidelines for clinical trials to minimize the testing required in humans and animals to what is absolutely necessary to establish efficacy and safety, reduce development times, and streamline the regulatory review process. In particular, ICH Guideline E6 outlines standards for Good Clinical Practice (GCP) in the design, conduct, and reporting of clinical trials involving human participants [5]. GCP has two primary goals: to protect the well-being of subjects involved in a clinical trial and to maintain a high level of data quality to ensure the validity and integrity of the final analysis results.

Guideline E6 suggests that clinical trial data should be actively monitored to ensure data quality. Despite passages that state “the sponsor should determine the appropriate extent and nature of monitoring” and “statistically controlled sampling may be an acceptable method for selecting the



待验证的数据。最近制药临床试验的实践常常显示，通过现场监查对相应病例报告表（CRF）进行源数据核查（SDV）的蛮力方法 [5–7]。美国食品药品监督管理局（FDA）最近关于基于风险的监查（稍后定义）的指导文件指出了可能出现这种情况的几个原因 [3]。首先，现场监查模式可能被（错误地）视为FDA偏好的方法。其次，FDA文件表明，该机构对集中式监查的重视程度高于ICH E6最终制定时可能可行的程度（自ICH E6撰写以来的17年里，技术和分析方面取得了相当大的进步）。虽然E6中的语言提及集中式监查，但它确实指出需要在试验“前、中、后”进行现场监查。

无论制药行业如何走到当前的临床试验监查实践，行业和多个监管机构现在普遍认为该流程需要改变 [1,3,8–10]。如此广泛的现场审查既耗时又昂贵（高达临床试验成本的三分之一），并且——与任何手动工作一样——范围有限且容易出错 [1,4,11–15]。与现场监查相比，基于风险的监查（RBM）利用对临床试验数据和站点指标的集中式计算机化审查，以确定临床站点是否应通过现场监查访问接受更广泛的质量审查。集中式审查除了成本之外还有许多好处。统计和图形检查可以确定数据中是否存在异常值或异常模式，可以在站点之间进行比较以评估绩效并识别潜在的欺诈数据或未校准或故障设备，并且可以在试验进行过程中识别和解决问题。

将当前的监查实践转变为基于风险的方法可能需要时间；行业必须适应在临床站点减少驻点，并实施远程审查临床数据、用于SDV的统计抽样以及针对性监查实践的程序。然而，很明显，对SDV（当前现场监查实践的主要关注点）的依赖越来越被认为对研究结论几乎没有或没有积极影响 [4,12]。在其关于RBM的立场文件中，TransCelerate BioPharma Inc.指出，九个示例研究中生成的查询中只有77.8%是SDV的结果。为了数据质量微乎其微的回报而进行的巨额投资 [1]。一项大型国际多中心试验的示例发现，在已识别的问题中，28.4%本可以从研究数据库中识别，另外66.8%可以通过一些额外的集中式编辑检查来识别 [16]。此外，Nielsen及其合著者说明，减少的SDV监查方法可以从30项已完成的临床试验池中定位所有关键查询 [17]。

然而，集中式审查只能识别研究数据库或其他常规收集信息中包含的问题 [4]。评估整体试验执行质量（包括是否有适当的监管文件可用、工作人员是否熟悉并致力于方案、工作人员是否接受过适当培训、试验资源是否充足、维护良好且功能正常）可能仍然需要现场监查 [3,5,6]。最近的文献表明，多样化的监查方法（包括集中式统计和程序化检查）可以识别仅通过现场审查否则不会被注意到的缺陷 [4,6,18]。当识别出的问题程度可能暗示站点存在更系统性问题时，可以根据问题的程度和数据对研究结论的重要性，应用针对性的现场监查活动 [1]。文献还强调了这一重要观点：数据不需要无误才能从临床试验中提供可靠的结果 [1,3,6]。最后，除了之前描述的基于风险的方法外，文献还建议通过适当的试验和CRF设计、明确定义的研究程序以及对站点人员的充分培训，采取主动的质量和安全方法。

本书第2章和第3章讨论了在JMP Clinical中实施RBM，遵循TransCelerate BioPharma的建议 [1]。当前应用程序使用临床试验数据库，并允许团队用站点层面捕获的任何其他数据来补充这些信息，以评估站点的绩效。利用研究数据进行RBM消除了对数据库外跟踪的类似数据的任何不必要冗余，以及在出现此类差异时进行潜在核对的需要。第2章介绍了RBM的基本概念以及如何在JMP Clinical中进行审查。第3章描述了用户如何自定义其分析和审查体验。

### 1.2.2 欺诈检测

欺诈是涉及数据质量话题的一个重要子集，也许会让人联想到福尔摩斯（或史酷比和他的朋友们）在寻找线索以抓捕坏人的场景。临床试验中的质量问题可能由多种因素引起，其中包括粗心（例如转录错误）、样本污染、机械故障或设备未校准、规划不善（例如，缺乏适当的备份或应对问题出现时的应急计划）、试验程序培训不足以及欺诈。欺诈在其他质量问题中脱颖而出，因为存在“故意欺骗”或“作弊意图” [18]。在本书中，我们考虑患者和研究者在临床试验中实施的欺诈。对于研究者，欺诈通常被视为伪造、操纵或删除数据。此类行为的示例包括删除突出安全问题的数据、传播（前向携带）数据以避免进行额外检测，或在站点大规模制造一名或多名患者。对于患者，在两个或多个临床试验站点注册（通常是为了获得额外的经济补偿，或获取额外的药物或医疗服务）尤其成问题。这当然违反了许多统计检验所需的统计独立性假设。在实践中，多次注册的受试者会成为试验团队的会计和报告噩梦。

尽管有大量统计和图形工具可用于识别异常数据，但欺诈极难诊断。首先，用于识别中心不当行为的许多方法涉及与其他临床试验站点的比较。此类分析可能会识别站点之间患者人群的自然差异或技术差异，这些差异并不构成欺诈行为。此外，正如我们稍后将看到的，出于识别特定类型不当行为的需求而进行的分析可以检测出实际上有完全合理解释的数据异常。一般来说，声称任何异常发现明确是由于欺诈，可能需要超出临床试验数据库中可用内容的证据 [19]。

普遍认为临床试验中的欺诈很少见。Buyse及其合著者估计，从事不当行为的研究者比例低于1%，尽管他们提示病例可能未被诊断或未被报告；其中引用的其他作品显示欺诈实例很少或没有 [18]。两篇最近的出版物描述了生命科学和生物医学文献中高于预期的学术撤稿率，通常是由于欺诈或涉嫌欺诈 [20,21]。此外，在一项对统计学家的调查中，80名受访者中有一半报告称在过去10年中至少在一个项目中知晓欺诈或故意欺骗，尽管对调查的回复率和缺乏明确的欺诈定义存在一些担忧 [22,23]。尽管远非



在一次科学开展的民意调查中，我在2013年制药行业统计学家年会（PSI Annual Meeting）关于临床试验欺诈的专题演讲环节，从大约35名统计学家的听众那里获得了类似的回应。在其他调查中，不当行为被认为发生或不太可能发生 [24,25]。

尽管前一段描绘了一幅不一致的图景，但由于上述多种原因，临床试验欺诈可能被低估。首先，由于缺乏可用的欺诈发现工具和培训，相关案例很可能未被诊断。部分原因可能是过去过度依赖手动现场监查技术，这使得跨CRF页面、受试者、时间和临床站点的比较变得困难。此外，即使识别出异常数据，采取额外步骤确认任何不当行为也可能徒劳无功。其次，即使检测到涉嫌欺诈，也可能因担心负面宣传会严重损害组织在监管机构、患者和公众中的形象而不予报告。即使赞助商行为完全得当，这种关注也会给临床试验和更大的开发项目带来更多审查和压力 [26]。

防止临床试验不当行为的建议包括简化研究入组标准、尽量减少收集的数据量，并确保足够且多样化的试验监查 [4,6,18,26]。即使存在因操纵或其他质量问题导致的错误数据，在大多数情况下，试验的完整性仍可得到保存，这通常归功于研究药物的随机化和盲法，或者因为异常仅限于少数站点 [1,3,6,18,26]。一般来说，临床试验数据结构高度规范，而人类在编造逼真数据方面很糟糕，尤其是在使其看起来合理所需的众多维度上 [4,18,19,26–30]。那么这就引出了一个问题：如果临床试验欺诈如此罕见，且看似对严重影响试验结果的潜力有限，那么为什么还要费心去寻找它呢？

最简单的答案是：预防胜于治疗 [18]。在试验进行过程中，在问题发生时识别问题要容易得多，并有机会根据需要解决问题或修改试验。将此与试验解盲并准备好最终研究结果后才发现系统性问题的情景进行比较。此时，研究团队寻找合适解决方案的选择较少（特别是当他们的每一项行动都会因随机化代码的可用性而受到审查时）。定义一系列定期实施的统计和图形检查，是团队为防止潜在灾难所需做出的最小投资。

然而，最重要的是，我们出于GCP（良好临床实践）的要求来查找质量问题和不当行为——以保护参与我们临床试验的患者的权利和福祉。监查确保试验参与者获得尽可能好的护理，并免受任何潜在不当行为的侵害。对于希望使用新疗法改善生活质量的未来患者，情况也是如此。患者的权利和安全正是数据质量和欺诈检测方法应成为我们统计培训常规部分的原因。Evans表示：“对错误数据进行完美分析，可能比对正确数据进行不完美分析更加危险”；他建议，这足以成为讨论这些方法的理由，即使其他人可能利用这些知识来逃避检测 [19]。试验参与者的安全和福祉要求我们分享、协作并改进检测临床试验中不当行为的方法。随着对集中监查的更多重视以及临床试验现场可见度的降低，建立一套强大的方法来识别欺诈至关重要。第4章描述了JMP Clinical中可用于识别临床站点潜在欺诈数据的各种分析。第5章介绍了检测研究参与者实施欺诈的方法。

### 1.2.3 快照比较

虽然第2–5章侧重于以高效方式评估数据质量，但第6章侧重于由于临床试验数据的收集和审查方式而带来的审查实际考量。为了在试验结束后尽早进行最终分析，数据会在可用时进行收集和清理。根据试验规模、中心数量以及入组是否仍在进行，新数据可能每天都会产生。这会创建一个不断更新和变化的数据库。一般来说，每天更新所需数据集并重新生成审查报告是不切实际的——审查人员很难应对这个不断变化的目标！相反，会对研究数据库进行间歇性的“快照”，以反映当前收集的数据以及自上次快照以来的任何变更。会对快照进行审查，并生成必要的查询，以解决数据中的任何不一致或所提供信息中的缺口。

经过足够长的时间后，会生成一个新的快照，该快照包含自上次快照以来收集的新数据，以及由于赞助商查询和/或试验现场的更正而对先前可用数据所做的任何更改。研究快照的频率可能取决于可用新数据的数量以及试验的当前阶段。起初，快照可能不频繁，直到所有研究中心都在运行并入组受试者，一旦有足够数量的患者参与，快照就会定期进行。一旦试验接近最后一例患者最后一次访视（LPLV）状态，快照可能会非常频繁，甚至每天进行一次，以审查最终受试者的数据，并在“锁定”试验数据库之前确保所有必要的更正都已处理。一旦试验被锁定，治疗代码就会解盲，并进行最终分析。此时，预计数据库不会再发生任何更改；这样做会引起怀疑，认为更改是基于可用的治疗分配而进行的。

作为审查过程的一部分，可能会生成任意数量的分析或列表，以评估数据质量和涉及患者安全的问题。这些可能包括用于识别基于可用数据的任何受试者是否不符合研究入组标准的分析，或用于审查严重不良事件或临床显著实验室异常、给药依从性、与访视日期或研究阶段相关的CRF页面之间的不一致、特别值得注意的合用药物等的列表。在我在制药行业工作期间，生物统计和编程小组会定期向我们的临床和监管团队成员提供这些列表。不可避免地，随着这些审查的继续，同事们的问题变成了：“是否只能提供新数据，这样我就不必审查我已经看过的数据了？”这似乎是一个非常合理的请求。然而，审查报告通常只是试验结束时最终临床研究报告所需分析的轻微修改。这些程序很少是为突出一个快照到下一个快照的变化而编写的，也很少有足够的资源来编写额外的程序。

从一个快照到下一个快照创建信息丰富的审查，总是比仅仅识别并子集化到新数据要复杂。例如，在试验过程中某些数据会发生变化，因此自然有兴趣审查先前的值。而且，为了进一步复杂化问题，我发现人们通常既想要新数据也想要先前的数据，以便提醒自己是什么导致了患者目前的状况，或者看看在增加记录后之前的趋势是否还在继续。换句话说，审查人员想要



能够随意对新数据进行子集化或筛选。在纸质或静态环境中（例如，PDF表格或清单），此请求有可能产生两倍多的分析。数据库软件可以跟踪随时间的变化，但这些工具仅限少数几个人使用，并且很少可用于审查最终将用于分析和提交给监管机构的数据集。

本书第6章描述了JMP Clinical如何在当前数据快照和先前数据快照之间进行比较，以识别新增或修改的值，从而使审查人员不浪费时间在先前已检查的数据上。此外，我将说明JMP数据过滤器和生成的审查标志如何使分析师能够轻松在审查摘要之间切换，包括所有记录或仅新可用的记录。最后，我将考察广泛的注释功能如何允许用户在分析、患者或记录级别创建和保存注释。这些功能提供了更高效、更准确的审查，以识别和管理潜在的安全问题，并满足或超越紧张的时间表。

## 1.3 数据标准的重要性

自1997年成立以来，临床数据交换标准联合会（CDISC）已为数据模型、研究设计和支持性临床试验文件制定了标准。数据模型标准包括用于从CRF、问卷和/或日记中获得的临床试验数据的研究数据汇编模型（SDTM）；以及用于支持药物申请中常见的分析表格、清单和图表的派生数据的分析数据模型（ADaM）[31,32]。从本质上讲，CDISC标准是一种简化药物开发中各方之间沟通的手段，从而加快药物提交的审查速度 [33]。

SDTM模型将临床试验数据域（即具有共同主题的逻辑相关观察集合）划分为多个类别：事件、发现、干预、特殊用途和试验设计。事件域包括不良事件、病史、受试者状态和方案偏离。发现域的示例包括体格检查、生命体征、心电图检查结果、实验室检查和问卷。干预域描述伴随用药、研究治疗暴露以及酒精、烟草和咖啡因等物质的使用。特殊用途域包括人口学特征、一般评论和研究访视出席情况。试验设计域包括描述治疗组别、访视和纳入/排除标准的数据。在每个域中，都提供了变量名称、标签、格式和术语，并且SDTM模型说明每个变量在域中的包含是必需的、预期的还是允许的。

ADaM的目标是清晰且明确地传达统计分析背后的数据，以便生成研究结果所需的额外处理最少（即，“只需一个PROC”）。此外，虽然SDTM通常包含分离到特定域中的观察数据，但ADaM可以包括跨多个域的数据上的复杂推导，例如测量值的插值和窗口化。ADaM模型的另一个目标是可追溯性：提供足够的细节，以允许用户从汇总表到ADaM数据集再到相应的SDTM数据集。最重要的ADaM数据集是ADSL，即受试者级别数据集。该数据集提供研究人群标志的定义，并包括子组分层和分层变量、首次和最后给药等重要日期，以及研究中每个时期使用的计划和实际治疗。

对于临床试验数据的分析，JMP Clinical利用了CDISC标准。更准确地说，CDISC标准是一项要求！这起初可能显得具有限制性，特别是对于尚未将这些标准纳入日常运营的公司。然而，FDA不仅提供了对这些标准的首选解释，还宣布了将这些标准作为监管提交要求的意图 [34–36]。要求我们的软件使用CDISC标准有哪些实际好处？最重要的是，JMP Clinical随附开箱即用的功能，JMP Clinical不是一组需要映射到您特定数据标准的工具，也不需要一个团队来开发和支持一组报告。一旦您在JMP Clinical中注册CDISC格式的研究，您就能够生成患者档案、自动化不良事件叙述，并创建大量其他报告和分析。直接从CDISC数据集工作的另一个好处是，您将花费时间审查和分析最终将提交给FDA或其他监管机构的那些数据集。在整本书中，CDISC变量将写为 domain.domain-variable 以明确说明。例如，人口学（DM）域中的USUBJID将写为 DM.USUBJID。当一个术语可以应用于多个域时，将使用“xx”来暗示多个两个字母的域代码。有兴趣的读者可以查看SAS为支持CDISC数据标准提供的其他内容 [37]。

## 1.4 JMP Clinical

虽然我已经提到了该软件，但我尚未回答这个问题：JMP Clinical究竟是什么？与其配套产品JMP Genomics一样，JMP Clinical是一个将SAS的分析能力与JMP的优雅用户界面和动态图形相结合的软件包。该软件的主要目的是简化临床试验的数据发现、分析和报告。JMP Clinical将改变您的团队目前进行临床试验审查的方式。凭借其直观的用户界面和对结果图形摘要的主要依赖，临床试验团队中的每个人——包括临床医生、统计学家、数据经理、程序员、监管专员和监查员——都可以探索数据以识别异常值或安全或质量问题。这样一来，团队中的每个人都可以使用单一审查工具说同一种语言，而无需将数据或报告导入其他程序，或维护多个重叠的系统。

本书关注的软件版本JMP Clinical 5.0包括JMP 11.1以及用于BASE SAS、SAS/GRAPH和SAS/ACCESS to PC文件的SAS 9.4 M1，以及用于SAS/IML、SAS/STAT和SAS/Genetics的SAS分析版本12.3。还包括用SAS和JMP脚本语言（JSL）编写的宏，用于生成特定于JMP Clinical的各种分析和报告。熟悉JMP的用户可以期待类似的体验；分析和报告可通过菜单驱动的点击式界面获得（第10页的图1.1）。生成报告通常涉及在后台编译SAS程序，该程序使用从JMP对话框中选择的选项来执行各种数据操作和分析。这些分析的结果使用JSL呈现给用户，以使其具有交互性和动态性，从而进一步探索有趣的信号。尽管该产品使用SAS，但不期望也不要求用户具有任何SAS编程经验。

## 图1.1 JMP Clinical启动菜单

![](img/18ac11667c06ef28be00500e68b70893_21_0.png)

虽然JMP Clinical是一款桌面产品，但它能够使用SAS元数据服务器访问数据并运行分析，或使用SAS临床数据集成（CDI）产品为使用该产品定义的研究访问数据并运行分析。尽管审查体验通常相同，但在服务器模式下运行时存在一些重要差异，我将在本书中加以说明。不过，一般而言，服务器配置文件将由贵组织内经验丰富的IT专业人员创建（请参阅文档中的“添加SAS服务器配置文件”）。此外，此人可能负责在新研究或快照可用时添加和管理用户。连接到服务器时（文件 > SAS服务器配置文件 > 选择配置文件），您已获授权访问的研究将出现在您的“当前研究”下拉菜单中。所有元数据（包括注释和RBM文件）将在有权访问该研究的个人之间共享。在本地运行时，每个用户必须将本地网络上可用的研究注册到其特定的JMP Clinical实例中。

由于本书的读者群体特别多样化，许多读者可能比JMP更熟悉SAS。当我还在制药行业工作时，我本会认为自己



在这群人中；我用 SAS 写了一切，对 JMP 毫无经验。回想起来，这很不幸。JMP 的强大之处在于它能够在图形化和交互式环境中快速、轻松地探索数据。想要回归图？将两个变量拖放到 Graph Builder 平台。看到离群值？点击并高亮数据表中的有问题的观察值。从图片中识别和进一步探索异常，比从充满精心构建的汇总统计量的列表或表格中要容易得多（虽然 JMP 也提供统计量）。到本书结束时，我希望能说服其他 SAS 用户认识到 JMP 的优势。

仅使用 SAS 的一些用户可能担心在交互式环境中重现特定的可视化显示。但是，JMP 中的每个分析或图表都会生成生成结果的工作脚本，并且可以随时使用此脚本重新生成结果。例如，转到 Help > Sample Data，从数据文件的字母列表中打开 Big Class 数据表。现在转到 Analyze > Distribution，将 age、sex、height 和 weight 选择为 Y, Columns，然后单击 OK（第 11 页的图 1.2）。随意通过关闭汇总统计面板或添加其他图表来修改输出，就像我所做的那样（第 12 页的图 1.3）。从输出中，单击 Distributions 文本旁的红色三角形，然后转到 Script > Save Script to Script Window。新窗口显示汇总结果的底层脚本（第 13 页的图 1.4）。如果我单击工具栏中的 Run Script 按钮（红色跑步人），第 12 页图 1.3 中的结果将被重新生成。

### 图 1.2 JMP 分布对话框

![](img/18ac11667c06ef28be00500e68b70893_22_0.png)

### 图 1.3 Big Class 分布输出

![](img/18ac11667c06ef28be00500e68b70893_23_0.png)

如前所述，JMP Clinical 使用每个域中所需的 CDISC 变量。但是，为了使 JMP Clinical 中的某些报告正常运行或提供最大细节，通常还有额外的变量要求。要评估研究中可能缺少哪些重要的 CDISC 变量，请从临床入门版（Clinical Starter）的 Studies 菜单下运行 Check Required Variables。此报告将总结因某些缺失变量而可能无法运行的任何分析。

初次使用 JMP 的用户可以参阅《JMP 基础，第二版》（JMP Essentials, Second Edition）以了解如何导航软件并执行基本分析和绘图 [38]。希望更好地了解用于统计分析的 JMP 的个人可以阅读《JMP 统计学入门：使用 JMP 进行统计和数据分析指南，第五版》（JMP Start Statistics: A Guide to Statistics and Data Analysis Using JMP, Fifth Edition）[39]。《深入 JMP 脚本》（Jump into JMP Scripting）为希望掌握 JSL 的用户提供了大量示例和详细信息 [40]。如果这些书籍不易获得，帮助菜单提供了访问其他书籍、教程和示例数据的途径。JMP Clinical 的帮助可从 Help > Books > JMP Life Sciences User Guide 获得。

### 图 1.4 Big Class 分布脚本

![](img/18ac11667c06ef28be00500e68b70893_24_0.png)

## 1.5 临床试验示例：尼卡地平

JMP Clinical 附带了来自尼卡地平盐酸盐随机安慰剂对照临床试验的示例数据，尼卡地平盐酸盐是一种用于治疗高血压、心绞痛和充血性心力衰竭的钙通道阻滞剂 [41]。该药物有口服和静脉注射两种剂型。由于尼卡地平对脑血管也有作用，此临床试验旨在确定在治疗经历蛛网膜下腔出血（SAH，即大脑与覆盖大脑的组织之间出血）的患者时，使用尼卡地平是否有任何益处。患者接受静脉注射尼卡地平（最高 15 mg/kg/hr）或安慰剂治疗长达两周，目标是降低延迟性脑血管痉挛的发生率，这是 SAH 患者死亡的主要原因之一。该试验在美国和加拿大的 41 个中心随机纳入了 906 名受试者；40 个站点的 902 名参与者接受了治疗并构成安全人群。其余四名受试者在示例数据中被标记为筛选失败。在整本书中，nicardipine 将指代该药物，而 **尼卡地平** 将指代在 JMP Clinical 中注册的临床试验。

首次启动 JMP Clinical 时，**尼卡地平** 研究将使用 **从文件夹添加研究** 自动在桌面上注册使用。提供了两个数据集文件夹，一个用于 ADaM，在此示例中仅包含受试者级数据集 ADSL；另一个是 SDTM 文件夹，包含以下域：AE（不良事件）、CM（合用药物）、DM（人口学）、DS（处置）、EG（心电图测试结果）、EX（暴露）、LB（实验室测试结果）、MH（病史）、SV（受试者访视）和 VS（生命体征）。如果 Nicardipine 在桌面的 **当前研究** 列表中不可用，可以通过转到 **Studies > Settings > Load > Nicardipine > OK > Run** 来添加（第 14 页的图 1.5）。要使 **尼卡地平** 对服务器上的所有人都可用，首先需要在文件菜单下定义 **SAS 服务器配置文件**（请参阅文档中的 **添加 SAS 服务器配置文件**）。接下来，可以选择服务器，并使用类似之前描述的设置添加 **尼卡地平**，尽管数据首先需要复制到服务器上的某个位置（SDTM 和 ADaM 文件使用单独的文件夹）。但是，一般来说，在服务器上操作时，通常由一个人负责在软件中添加和管理研究。您有权访问的研究在启动 JMP Clinical 时应出现在您的 **当前研究** 下拉列表中。为了学习本书中的示例，我建议您使用 **尼卡地平** 的本地副本，以尽量减少混淆。

### 图 1.5 从文件夹添加研究 Nicardipine 示例设置

![](img/18ac11667c06ef28be00500e68b70893_25_0.png)

## 1.6 本书组织

本章充当了介绍和简要文献综述，而本书其余章节则使用 Nicardipine 研究来说明各种方法，更具体地描述了分析。第 2 章和第 3 章讨论了基于 TransCelerate BioPharma 建议的基于风险的监测（RBM）实现 [1]。在此，为 Nicardipine 创建了一个人工示例，使用临床试验数据库中通常不存在的几个站点指标的模拟数据。试验站点的位置已修改为包括欧洲和亚洲的国家，并随机选择了城市来代表站点位置。第 4 章和第 5 章介绍了识别临床试验中潜在欺诈数据的分析。第 6 章描述了快照比较工具，用于突出新增和修改的数据，并简要总结了 JMP Clinical 的注释功能。最后，第 7 章充当简短的结语。在每章结束时，我都会提出可能的未来发展方向。您的反馈对于为未来版本的软件确定这些潜在改进的优先级非常重要。

## 参考文献

- 1. TransCelerate BioPharma Inc. (2013). 立场文件：基于风险的监测方法。可于：http://transceleratebiopharmainc.com/ 查阅。
- 2. Scannell JW, Blanckley A, Boldon H & Warrington B. (2012). 诊断制药研发效率下降。Nature Reviews Drug Discovery 11: 191–200。
- 3. US Food & Drug Administration. (2013). 行业指南：临床试验监督——基于风险的监测方法。可于：http://www.fda.gov/downloads/Drugs/.../Guidances/UCM269919.pdf 查阅。
- 4. Venet D, Doffagne E, Burzykowski T, Beckers F, Tellier Y, Genevois-Martin E, Becker U, Bee V, Wilson V, Legrand C & Buyse M. (2012). 临床试验中数据质量集中监测的统计方法。Clinical Trials 9: 705–713。
- 5. International Conference of Harmonisation. (1996). E6：良好临床实践准则。可于：http://www.ich.org/fileadmin/Public_Web_Site/ICH_Products/Guidelines/Efficacy/E6_R1/Step4/E6_R1__Guideline.pdf 查阅。
- 6. Baigent C, Harrell FE, Buyse M, Emberson JR & Altman DG. (2008). 通过数据质量保证和监测方法多样化确保试验有效性。Clinical Trials 5: 49–55。
- 7. Morrison BW, Cochran CJ, White JG, Harley J, Kleppinger CF, Liu A, Mitchel JT, Nickerson DF, Zacharias CR, Kramer JM, Neaton JD. (2011). 监测临床试验实施质量：当前实践调查。Clinical Trials 8: 342–349。




8. 临床试验转型倡议。作为临床试验实施中质量保证组成部分的有效高效监查。可于: http://www.ctti-clinicaltrials.org/what-we-do/study-conduct/monitoring 查看。访问日期 23May2014.

9. 欧洲药品管理局。 (2011). 关于临床试验中基于风险的质量管理的反思文件。可于: http://www.ema.europa.eu/docs/en_GB/document_library/Scientific_guideline/2013/11/WC500155491.pdf.

10. 药品和医疗保健产品管理局。 (2011). 研究用药品临床试验管理的风险适应性方法。可于: http://www.mhra.gov.uk/home/groups/1-ctu/documents/websiteresources/con111784.pdf.

11. Eisenstein EL, Lemons PW, Tardif BE, Schulman KA, Jolly MK & Califf RM. (2005). 降低III期心血管临床试验成本。美国心脏杂志 149: 482–488.

12. Tantsyura V, Grimes I, Mitchel J, Fendt K, Sirichenko S, Waters J, Crowe J & Tardiff B. (2010). 基于风险的源数据核查方法：利弊。药物信息杂志 44: 745–756.

13. Funning S, Grahnén A, Eriksson K & Kettis-Lindblad A. (2009). 良好临床实践(GCP)范围内的质量保证：与GCP相关活动的成本是多少？与瑞典制药工业协会(LIF)成员的调查。质量保证杂志 12: 3–7.

14. Grieve AP. (2012). 基于统计抽样的源数据核查：实施中的问题。药物信息杂志 46: 368–377.

15. Usher RW. (2010). PhRMA生物监测委员会关于临床试验监查可接受方法的观点。药物信息杂志 44: 477–483.

16. Bakobaki JM, Rauchberger M, Joffe N, McCormack S, Stenning S & Meredith S. (2012). 中央监查技术取代现场监查的潜力：来自国际多中心临床试验的发现。临床试验 9: 257–264.

17. Nielsen E, Hyder D & Deng C. (2014). 基于数据的基于风险的源数据核查方法。治疗创新与监管科学 48: 173–180.

18. Buyse M, George SL, Evans S, Geller NL, Ranstam J, Scherrer B, LeSaffre E, Murray G, Elder L, Hutton J, Colton T, Lachenbruch P & Verma BL. (1999). 生物统计学在临床试验中预防、检测和处理欺诈中的作用。医学统计学 18: 3435–3451.

19. Evans S. (2001). 欺诈检测的统计学方面。载于: Lock S & Wells F, 编. 生物医学研究中的欺诈与不当行为，第三版。伦敦：BMJ图书.

20. Fang FC, Steen RG & Casadevall A. (2012). 不当行为占撤回科学出版物的大多数。美国国家科学院院刊 109: 17028–17033.

21. Grineisen ML & Zhang M. (2012). 学术文献中撤回文章的全面调查。公共科学图书馆(PLoS) ONE 7(10): 1–15.

22. Ranstam J, Buyse M, George SL, Evans S, Geller NL, Scherrer B, Lesaffre E, Murray G, Edler L, Hutton JL, Colton T & Lachenbruch P. (2000). 医学研究中的欺诈：生物统计学家的国际调查。对照临床试验 21: 415–427.

23. Ellenberg S. (2000). 欺诈是不好的，研究欺诈很难。对照临床试验 21: 498–500.

24. Al-Marzouki SA, Roberts I, Marshall T & Evans S. (2005). 科学不端行为对临床试验结果的影响：一项德尔菲调查。当代临床试验 26: 331–337.

25. Baethlacher MO, O'Brien J, Newton M, Gautam T & Noble J. (2010). 医学研究中的数据完整性、可靠性和欺诈。欧洲内科学杂志 21: 40–45.

26. Weir C. & Murray G. (2011). 临床试验中的欺诈：检测与预防。显著性 8: 164–168.

27. Akhtar-Danesh A & Dehghan-Kooshkghazi M. (2003). 真实数据集与伪造数据集之间的相关结构有何不同？BMC医学研究方法学 3: 1–9.

28. Al-Marzouki SA, Evans S, Marshall T & Roberts I. (2005). 这些数据是真实的吗？临床试验中数据伪造检测的统计方法。英国医学杂志 331: 267–270.

29. Taylor RN, McEntedge DJ & Stillman EC. (2002). 检测临床问卷数据中欺诈及其他数据异常的统计技术。药物信息杂志 36: 115–125.

30. Wu X & Carlsson M. (2011). 从聚类分析角度检测临床试验中的数据伪造。药物统计学 10: 257–264.

31. CDISC提交数据标准团队。 (2013). 研究数据汇编模型实施指南：人体临床试验，第3.2版。圆石城，德克萨斯州：临床数据交换标准联盟.

32. CDISC分析数据模型团队。 (2009). 分析数据模型(ADaM)，第2.1版。圆石城，德克萨斯州：临床数据交换标准联盟。(更新)

33. Zink RC & Mann G. (2012). 关于单一数据标准的重要性。药物信息杂志 46: 362–367.

34. 美国食品药品监督管理局药物评价与研究中心。 (2011). CDER通用数据标准问题文件，第1.1版。http://www.fda.gov/downloads/Drugs/DevelopmentApprovalProcess/FormsSubmissionRequirements/ElectronicSubmissions/UCM254113.pdf.

35. 美国食品药品监督管理局。 (2012). PDUFA重新授权绩效目标和程序，2013至2017财政年度。http://www.fda.gov/downloads/ForIndustry/UserFees/PrescriptionDrugUserFee/UCM270412.pdf.

36. 美国食品药品监督管理局。 (2013). 监管提交研究数据标准立场声明。http://www.fda.gov/ForIndustry/DataStandards/StudyDataStandards/ucm368613.htm.

37. Holland C & Shostak J. (2012). 使用SAS实施CDISC：一本端到端指南。卡里，北卡罗来纳州：SAS研究所公司.

38. Hinrichs C & Boiler C. (2014). JMP基础，第二版。卡里，北卡罗来纳州：SAS研究所公司.

39. Sall J, Lehman A, Stephens M & Creighton L. (2012). JMP统计入门：使用JMP进行统计和数据分析指南，第五版。卡里，北卡罗来纳州：SAS研究所公司.

40. Murphrey W & Lucas R. (2009). 跳入JMP脚本编写。卡里，北卡罗来纳州：SAS研究所公司.

41. Haley EC, Kassell NF & Torner JC. (1993). 囊性蛛网膜下腔出血中高剂量静脉注射尼卡地平的随机对照试验。神经外科杂志 78: 537–547.

# 2. 基于风险的监查：基本概念

- 2.1 引言 .................................... 19
- 2.2 风险指标 ............................... 22
  - 2.2.1 个体风险指标 ................ 22
  - 2.2.2 总体风险指标 ................... 42
  - 2.2.3 默认风险阈值 ................... 44
  - 2.2.4 默认操作 ........................... 48
- 2.3 站点地理编码 ............................... 49
- 2.4 审阅风险指标 ................... 53
  - 2.4.1 站点层面风险 ........................... 53
  - 2.4.2 国家层面风险 ........................ 66
  - 2.4.3 受试者层面风险 ........................ 70
- 2.5 结语 ................................ 73
- 参考文献 ........................................ 73
- 附录 .......................................... 75
  - RBM报告演练 ............... 75
  - 风险指标和伪代码中重要术语的定义 ... 76

## 2.1 引言

对基于风险的监查（RBM）的近期兴趣主要由日益难以持续的临床试验成本所驱动[1,2]。但是什么在推动这些开支？

Eisenstein等人报告称，两个假设的心血管临床试验中25%–30%的成本涉及站点管理活动[3]。Tantsyura及其合著者报告称，高达30%的试验预算可能被站点监查所消耗[4]。一项瑞典调查估计，50%的试验成本归因于与国际协调会议（ICH）良好临床实践（GCP）活动相关的工作，其中一半被源数据核查（SDV）所消耗[5,6,7]。鉴于SDV越来越被认为对研究结论几乎没有或没有积极影响，大多数问题可以远程识别和解决，并且越来越多地接受研究数据库不必无错误即可提供有效结论，解决与现场监查活动相关的成本可以为试验赞助商提供非常实际的节省[1–3,8–11]。

RBM利用对临床试验数据和站点指标的中央计算机化审阅，以确定临床站点是否应通过现场监查访问接受更广泛的质量审阅。尽管RBM在降低试验成本方面无疑有好处，但最近的监管指南表明，基于风险的方法实际上可能通过将赞助商的工作集中在对患者安全和最终结果完整性最重要的数据和流程上，来改善整体研究质量。此外，RBM强调赞助商需要主动出击，详细说明数据将如何审阅，定义风险阈值，并概述为防止意外事件而制定的流程以及在问题发生时解决问题的必要步骤。简而言之，质量被构建到试验中，确保其成为较少反应性的蛮力过程。

首先，赞助商需要前瞻性地识别对临床试验成功和参与者安全至关重要的领域。这些领域通常包括主要和次要疗效终点；研究药物的适当储存、给药和依从性；重要安全问题（如严重不良事件（SAEs）和死亡）的频率；受试者入选标准；方案偏离和研究中止；知情同意；以及随机化、盲法和事件裁决[1,8,12,13]。与试验运营方面相关的其他问题包括及时完成病例报告表（CRF）、对查询的回应以及入组[1]。赞助商应指定这些数据将被审阅的程度，详细说明在出现问题时应对和降低风险所需的步骤。许多这些细节可以在计划级监查计划中决定，例如TransCelerate BioPharma Inc.建议的综合质量风险管理计划（IQRMP）。但是，个别试验与IQRMP之间可能会出现一些显著差异，具体取决于研究的特征。例如，首次人体研究，特别是具有一项或多项调整的复杂试验设计，或涉及特殊患者人群（例如，儿科）的试验，或涉及新的或不熟悉的设备或研究者的试验，可能需要对收集的数据进行额外的审查或审阅其他信息。

一旦识别出重要数据，就会开发和跟踪风险指标，以监测临床站点的进展和绩效，并评估是否需要更正式的审阅或干预。例如，会收集描述研究参与者持续安全和福祉的不良事件数据。一个可能的风险指标可能是将临床站点患者经历的不良事件总数与随机受试者数量进行平均。与所有站点的总体平均值相比，“过大”的每受试者事件值可能表明站点存在安全问题。另一方面，“过小”的值可能指向未报告不良事件的站点。这两个问题都是潜在的关注点，是通过常规电话联系站点还是亲自访问，取决于与其他站点相比发现的程度有多极端、显示出过度风险的其他相关风险指标的数量、站点入组的受试者数量（也许当前估计是由于


样本量过小)，或者这是否为当前试验中该站点的重复行为，或可能来自其他研究。对于任何风险指标，预先定义关注的方向、超过重要风险阈值的幅度，以及一项或多项阈值被跨越时赞助商应采取的行动都很重要。TransCelerate立场文件第8.1.3节包含了一份非常详尽的可能风险指标列表 [1]。

JMP Clinical的RBM功能是根据TransCelerate BioPharma的建议开发的，可从启动菜单的“风险监测”中使用（第22页的图2.1）；目前有五个报告按钮可用。首先，风险监测使用研究数据汇编模型（SDTM）和/或分析数据模型（ADaM）研究文件夹中的数据以及任何用户提供的试验数据库外部数据生成主要的RBM分析。在此，RBM审查基于交通灯系统来指示升高的风险，并使用直方图和箱线图突出任何异常值，并使用地图帮助发现基于临床站点位置的任何可能的地理风险趋势。为了补充此演示，我将在下一章中描述一些更正式的统计技术来审查风险指标。更新研究风险数据集允许用户使用其他来源的数据补充研究数据库。可以在站点级别输入并使用风险监测分析从数据库管理系统（DBMS）获取的关于查询和CRF页面的信息、用于确定方案偏离的统计程序编写的汇总值，或从JMP Clinical获取的其他数据。用户可以在更新研究风险数据集中为站点提供额外的地理信息，以便在风险监测的全球和国家地图上对站点位置进行地理编码。地图地理编码帮助可以协助使用适当的拼写或地理信息组合来正确地理编码站点。

定义风险阈值数据集允许用户定义将一组风险阈值应用于风险监测中创建的单个风险指标的数据集。此外，用户可以指定如何组合单个风险指标以创建一个或多个总体风险指标。可以定义多个风险阈值数据集来解决不同级别的风险；通过应用不同的风险阈值数据集可以评估RBM分析的灵敏度。最初，我们将使用随JMP Clinical提供的默认风险阈值数据集。我将在本章末尾描述如何创建新的风险阈值数据集。管理风险阈值数据集允许用户删除不需要的风险阈值数据集。

图2.1 风险监测菜单

![](img/18ac11667c06ef28be00500e68b70893_33_0.png)

在第22页的“2.2 风险指标”中，我描述了用于定义由JMP Clinical从研究SDTM和/或ADaM文件夹自动生成的风险指标的假设和变量。我还讨论了用户如何使用额外数据补充研究数据库以创建自己的风险指标，并定义如何生成总体风险指标。在第49页的“2.3 站点地理编码”中，我描述了用户如何轻松地对其临床站点进行地理编码以进行更具信息量的分析。第53页的“2.4 审查风险指标”侧重于站点和国家层面的RBM分析和审查。此外，我演示了如何识别和审查来自有问题站点或国家的研究参与者。第75页的“附录”包含第75页的“RBM报告演练”，用于执行使用最新数据的RBM分析，并呈现了第76页的“风险指标和重要术语的伪代码定义”，即JMP Clinical中使用的RBM术语。在第3章中，我描述了如何修改默认风险阈值，并为分析师提供工具，以便将他们的RBM分析和审查进一步深入。

## 2.2 风险指标

### 2.2.1 单个风险指标

#### 2.2.1.1 来自CDISC格式数据集的风险指标

在不久的将来，CDISC格式的数据集将成为向美国食品药品监督管理局提交监管申请的必备要求 [14,15]。尽管公司完全有可能维持其CDISC之前的标准并在提交前将其数据映射到SDTM，但这是一种短视的策略。最重要的是，由于两者之间映射存在困难，基于赞助商标准与CDISC标准数据集的分析之间可能存在差异，这是非常真实的担忧。取决于问题的严重程度，这可能导致监管提交或审查的延迟。在整个开发过程中，将系统和软件与CDISC标准对齐要简单和高效得多。这反过来又培养了开发团队对标准的经验，并使赞助商组织、监管机构、合同研究组织（CRO）和其他供应商之间的沟通更加顺畅 [16]。

在此，JMP Clinical使用CDISC格式的研究数据库来生成用于RBM分析和审查的风险指标。尽可能充分利用数据库以尽量减少冗余，并避免与以不那么严格的方式在数据库外部捕获的类似数据进行不必要的对账非常重要。当数据库中无法获得定义重要风险指标所需的数据时，我们将根据需要从其他来源补充，包括使用DBMS中的数据、统计程序的输出或JMP Clinical中可用的其他分析的输出（“2.2.1.2 来自其他数据源的风险指标”第31页）。

图2.2 风险监测对话框

![](img/18ac11667c06ef28be00500e68b70893_35_0.png)

JMP Clinical执行与RBM相关的分析所需的条件很少，这些分析可从风险监测报告中获得。该对话框（第24页的图2.2）非常简单，要求用户选择要分析的研究、通过选择风险阈值数据集来应用的一组风险阈值，以及结果输出中是否需要基于计划目标入组率的指标。还提供了一些WHERE语句，允许分析师将子集限制为当前分析中可能更感兴趣的发现或事件。这些WHERE语句将在适当的CDISC域下稍后讨论。在本节的其余部分，我们将以大多数用户可以理解的方式讨论RBM分析的要求；有兴趣查看要求的个人可以转到第76页的“风险指标和重要术语的伪代码定义”。

JMP Clinical进行分析需要以下信息：

- 1 人口学（DM）：研究站点标识符和国家；
- 2 处置（DS）：标准化处置术语，用于确定受试者是筛选失败、随机化、完成还是停止了试验。在此，WHERE语句用于更具体地选择记录（理想情况下，每个受试者一条），这些记录指示研究的受试者完成或停止状态。关于这些记录默认如何选择的详细信息留待附录；
- 3 受试者访视（SV）或一个或多个CDISC发现域，用于计算患者在研究中的周数。

虽然不是必需的，但暴露（EX）域中的信息可用于确定受试者是否接受了研究治疗。

如果可用，以下域中的数据用于生成额外的指标和风险指标：

- 1 不良事件（AE）：用于涉及AE和SAE的风险指标，并确定是否有任何事件是致命的。
- 2 方案偏离（DV）：用于说明对研究方案依从性差的风险指标，
- 3 入选/排除标准未满足（IE）：用于不符合资格标准的风险指标。

注意：尼卡地平试验没有可用的DV或IE域。

上述三个域使用WHERE语句将子集限制为感兴趣的数据，并可用于评估RBM分析的灵敏度。例如，如果我目前正在从事眼科试验，我可以选择通过指定AECAT = "OCULAR"将分析限制为眼部AE。或者，我们可能担心研究者低报了事件的严重程度；用户可以查看如果将分析子集限制为中度或重度AE（例如，AESEV in (MODERATE,"SEVERE")），安全风险指标的结果会如何变化。WHERE语句非常强大，因为它们可以根据任意数量的标准用于选择发现或事件。但是，用户需要知道其域的具体内容（变量和值）。可以使用研究 > 域查看器来识别变量和值，或者有兴趣的个人可以从更熟悉研究数据集详细信息的同事那里获得帮助。定义WHERE语句后，可以使用风险监测对话框中的设置 > 保存来保存设置。请注意，虽然WHERE语句遵循SAS语法，但任何经过少量练习的人都可以轻松生成它们。

源自CDISC格式数据集的风险指标在风险指标数据表中按以下组标题组织：入组指标、处置和不良事件。这些变量分组允许用户轻松使用数据表左侧面板旁边的列菜单突出显示要审查的术语，或选择术语组以进行进一步分析（第26页的图2.3）。请注意，可以通过单击数据表左上角的灰色三角形来隐藏此左侧面板。此外，可以通过单击来取消选择行或列



数据表左上角的下三角或上三角中的任何位置。虽然我们通常将受试者级和国家级风险表中的所有变量均称为“风险指标”，但只有定义了阈值的变量才会以绿色、黄色或红色着色，分别对应轻度、中度或重度风险。

### 图 2.3 在站点级数据表中选择指标

![](img/18ac11667c06ef28be00500e68b70893_37_0.png)

由于 RBM 分析直接使用研究数据库，所需数据在受试者级别获取。定义风险指标所需的各项指标和信息最初在受试者级别推导，随后汇总至站点和国家级别，以便在基于风险的监查中的风险指标数据表中进行审查。虽然站点和国家级汇总信息被突出显示，但有助于这些汇总指标的受试者级信息可通过显示受试者下钻进行审查。此外，可通过打开编辑检查下钻使用多个用于检查受试者级数据一致性的编辑检查。作为 RBM 练习的一部分，将执行比较以帮助清理研究数据库，并确保用于分析的数据质量较高。此外，将 RBM 分析和审查追溯至个别患者，可轻松审查问题站点的参与者。例如，如果我发现某个站点似乎存在过度安全风险，我可以通过生成患者档案或不良事件叙述来进一步详细探讨这些受试者。我将在第 53 页的“2.4 审查风险指标”中说明上述下钻的使用。

除了显示许多重要安全和质量指标（例如研究中不良事件总数）的频率外，JMP Clinical 还以两种方式计算许多更重要变量的平均值（图 2.4 位于第 27 页，使用 列 > 重新排列列）：

- 按随机受试者数平均。例如，每名随机受试者的平均不良事件数将研究中不良事件总数除以随机受试者数，即研究站点的随机受试者总数。
- 按受试者周数平均。例如，每受试者周不良事件数将研究中不良事件总数除以研究中的受试者周数，即受试者在临床试验中入组的总时间。

### 图 2.4 不良事件风险指标

| 研究站点标识符 | 国家 | 随机受试者数 | 研究中的受试者周数 | 研究中不良事件总数 | 每名随机受试者的平均不良事件数 | 每受试者周不良事件数 | 研究中严重不良事件总数 | 每名随机受试者的平均严重不良事件数 | 每受试者周严重不良事件数 |
|---|---|---|---|---|---|---|---|---|---|
| 1 01 | USA | 51 | 81.84 | 334 | 10.47 | 6.06 | 51 | 1.00 | 0.58 |
| 2 02 | USA | 32 | 36.29 | 118 | 3.69 | 2.02 | 13 | 0.41 | 0.22 |
| 3 03 | USA | 22 | 27.41 | 111 | 6.63 | 2.66 | 10 | 0.45 | 0.27 |
| 4 04 | FRA | 36 | 74.43 | 175 | 7.33 | 3.60 | 25 | 0.96 | 0.53 |
| 5 05 | ITA | 5 | 6.57 | 38 | 7.60 | 5.78 | 3 | 0.60 | 0.46 |
| 6 06 | USA | 7 | 10.86 | 91 | 13.00 | 8.38 | 15 | 2.14 | 1.38 |
| 7 07 | USA | 5 | 12.41 | 18 | 3.60 | 1.45 | 4 | 0.80 | 0.32 |
| 8 08 | GBR | 23 | 41.00 | 208 | 12.09 | 7.27 | 36 | 1.57 | 0.88 |
| 9 09 | CAN | 60 | 93.43 | 204 | 5.50 | 2.43 | 22 | 0.55 | 0.37 |
| 10 10 | USA | 17 | 21.01 | 101 | 5.94 | 3.09 | 20 | 1.18 | 0.95 |
| 11 12 | DEU | 16 | 20.71 | 156 | 9.75 | 5.84 | 17 | 1.06 | 0.64 |
| 12 14 | CAN | 75 | 129.96 | 278 | 3.71 | 2.14 | 29 | 0.39 | 0.22 |
| 13 15 | USA | 30 | 63.03 | 171 | 5.70 | 2.71 | 7 | 0.23 | 0.11 |
| 14 17 | USA | 18 | 11.29 | 148 | 13.78 | 7.83 | 25 | 1.39 | 0.80 |
| 15 18 | JPN | 22 | 38.20 | 86 | 3.91 | 2.25 | 8 | 0.36 | 0.21 |
| 16 19 | CAN | 9 | 10.40 | 36 | 4.00 | 3.46 | 3 | 0.33 | 0.29 |
| 17 20 | USA | 18 | 30.14 | 142 | 7.89 | 4.71 | 12 | 0.67 | 0.40 |
| 18 21 | ESP | 10 | 12.49 | 104 | 10.40 | 5.38 | 13 | 1.30 | 0.67 |
| 19 22 | CAN | 22 | 40.86 | 160 | 7.09 | 3.99 | 53 | 2.41 | 1.35 |
| 20 23 | USA | 29 | 40.43 | 160 | 5.52 | 3.96 | 17 | 0.59 | 0.42 |
| 21 24 | CHN | 21 | 33.00 | 112 | 5.78 | 3.67 | 10 | 0.48 | 0.30 |
| 22 25 | USA | 13 | 25.57 | 176 | 11.77 | 6.88 | 19 | 1.27 | 0.74 |
| 23 26 | USA | 5 | 10.41 | 29 | 5.80 | 1.83 | 7 | 1.40 | 0.44 |
| 24 27 | CHE | 24 | 43.71 | 132 | 5.50 | 3.02 | 20 | 0.83 | 0.46 |
| 25 28 | CAN | 74 | 138.86 | 598 | 7.99 | 4.26 | 68 | 0.92 | 0.49 |
| 26 29 | USA | 12 | 28.21 | 104 | 10.00 | 4.08 | 17 | 1.42 | 0.60 |
| 27 30 | USA | 5 | 6.43 | 14 | 2.80 | 1.66 | 1 | 0.20 | 0.12 |
| 28 31 | ITA | 5 | 4.29 | 28 | 5.60 | 6.53 | 5 | 1.00 | 1.17 |
| 29 32 | USA | 45 | 77.57 | 26 | 0.58 | 0.40 | 42 | 0.93 | 0.54 |
| 30 33 | USA | 9 | 11.44 | 55 | 6.11 | 4.80 | 6 | 0.67 | 0.45 |
| 31 34 | CHN | 7 | 11.57 | 66 | 9.43 | 5.70 | 16 | 2.29 | 1.38 |
| 32 35 | USA | 6 | 14.29 | 69 | 9.83 | 4.83 | 5 | 0.83 | 0.35 |
| 33 36 | USA | 8 | 11.57 | 57 | 7.13 | 4.93 | 1 | 0.13 | 0.09 |
| 34 37 | ESP | 13 | 23.00 | 91 | 7.00 | 3.96 | 3 | 0.23 | 0.13 |
| 35 38 | USA | 17 | 21.14 | 101 | 5.94 | 4.78 | 16 | 0.94 | 0.69 |
| 36 39 | USA | 13 | 24.43 | 104 | 8.00 | 4.26 | 16 | 1.23 | 0.64 |
| 37 42 | GBR | 20 | 32.29 | 136 | 6.80 | 4.09 | 13 | 0.65 | 0.39 |
| 38 44 | USA | 38 | 64.43 | 266 | 7.79 | 4.59 | 20 | 0.53 | 0.31 |
| 39 45 | JPN | 21 | 32.29 | 78 | 3.71 | 2.54 | 1 | 0.05 | 0.03 |
| 40 46 | USA | 31 | 54.00 | 293 | 9.45 | 5.52 | 17 | 0.55 | 0.30 |

与按随机受试者数平均不同，基于受试者周数的平均值会考虑受试者参与试验的时间及其对研究药物的潜在暴露。受试者周数也可被视为“站点经验”的一种衡量。例如，假设有两个站点，随机受试者数和查询数相同，但站点 B 的受试者在试验中的时间是站点 A 受试者的两倍。基于随机受试者数的平均值不会显示两个站点之间的任何绩效差异。然而，在考虑受试者在试验中的时间时，站点 A 显示的问题数量是站点 B 的两倍。这两种数据标准化方式对于了解站点绩效都很重要，当然也可能存在其他定义（例如，按站点活跃周数标准化，即 Weeks Active）。鉴于临床站点进入研究和入组受试者的时间不同，因此有必要将这些信息综合考虑，特别是当两种指标在风险阈值或异常状态方面的解释存在差异时。

最后，第 28 页的表 2.1 汇总了从 CDISC 格式数据集中得出的站点标识符和风险指标。如果有新的数据快照可用，请转到 研究 > 管理研究 > 更新研究数据和元数据，并提供新的 SDTM 和/或 ADaM 文件夹。随后，可以在最新的研究数据库上重复 RBM 分析。从研究数据库外部数据得出的风险指标通过 更新研究风险数据集 录入，将在下一节中描述。这些数据与数据库分开更新，对这些数据的更改可随时进行。

### 表 2.1 来自研究数据库的站点标识符和风险指标

| 分组 | 变量 | 详细信息 |
| :--- | :--- | :--- |
| 站点标识符 | 研究站点标识符 | DM.SITEID |
| | 国家 | DM.COUNTRY |
| 入组指标 | 受试者总数 | 已识别的唯一受试者数量，应等于随机受试者数加筛选失败数 |
| | 随机受试者数 | 随机受试者数量 |
| | 筛选失败数 | 筛选失败数量 |
| | 筛选失败占受试者总数百分比 | 筛选失败数 / 受试者总数 |
| | 受治疗受试者数 | 受治疗受试者数量 |
| | 研究中的受试者周数 | 受试者在研究中的周数总和 |
| | 活跃周数 | 站点活跃的时间长度。从 **更新研究风险数据集** 中提供的站点活跃日期以及 SV 或 Findings 域中的最大可用数据计算得出。其余入组指标取决于提供站点活跃日期 |
| | 每活跃周随机受试者数 | 每周平均随机受试者数量 |
| | 预期随机受试者数 | 基于所有站点的随机受试者总数和活跃周数总和得出的预期随机受试者数量 |
| | 观察值减去预期随机受试者数 | 每活跃周随机受试者数减去预期随机受试者数。负数或正数分别表示表现不足或超出预期 |
| | 目标随机受试者数 | 基于对话框中提供的目标比率 |
| | 观察值减去目标随机受试者数 | 每活跃周随机受试者数减去目标随机受试者数。负数或正数分别表示相对于目标的表现不足或超出 |
| 受试者处置 | 完成受试者数 | 完成试验的受试者数量 |
| | 完成占随机受试者百分比 | 完成受试者数 / 随机受试者数 |
| | 进行中占随机受试者百分比 | 进行中受试者数 / 随机受试者数 |
| | 提前退出受试者数 | 提前退出试验的受试者数量 |





| 分组 | 变量 | 详细信息 |
| --- | --- | --- |
| | 进行中 | 随机化 - 完成 - 退出 |
| | 随机化受试者的退出百分比 | 退出 / 随机化 |
| | 因死亡退出 | 因死亡退出的受试者数量 |
| | 因不良事件（AE）退出 | 因AE退出的受试者数量 |
| | 失访 | 失访的受试者数量 |
| | 患者退出研究 | 撤回同意的受试者数量 |
| | 其他原因退出 | 未被其他原因捕获的退出受试者数量 |
| | 方案偏离总数 | 该中心随机化受试者经历的方案偏离总数 |
| | 每例随机化受试者的平均偏离数 | 方案偏离总数 / 随机化数 |
| | 未满足的入选或排除标准总数 | 该中心随机化受试者未满足的入选或排除标准总数 |
| | 每例随机化受试者未满足的入选或排除标准平均数 | 未满足的入选或排除标准总数 / 随机化数 |
| 不良事件 | 死亡 | 死亡的受试者数量 |
| | 随机化受试者的死亡百分比 | 死亡 / 随机化 |
| | 每受试者周死亡数 | 死亡 / 研究中的受试者周数 |
| | 研究中的不良事件总数 | 该中心受试者经历的不良事件数量 |
| | 每例随机化受试者的平均不良事件数 | 研究中的不良事件总数 / 随机化数 |
| | 每受试者周不良事件数 | 研究中的不良事件总数 / 研究中的受试者周数 |
| | 研究中的严重不良事件（SAE）总数 | 该中心受试者经历的严重不良事件数量 |
| | 每例随机化受试者的平均严重不良事件数 | 研究中的严重不良事件总数 / 随机化数 |
| | 每受试者周严重不良事件数 | 研究中的严重不良事件总数 / 研究中的受试者周数 |

#### 2.2.1.2 其他数据来源的风险指标

尽管研究数据库捕获了大量信息以评估正在进行的试验的安全性和质量，但这绝不完整。例如，许多数据管理活动会跟踪中心在及时完成病例报告表（CRF）和回复查询方面的表现，以及生成的查询数量或CRF中缺失的页面数量。从CRF中收集并在IE领域中报告的研究入选或排除标准，基于临床中心研究者的评估。通常，生物统计和编程团队会使用研究数据验证这些标准，可能会与中心评估出现一些差异。同样，由生物统计团队推导的方案偏离未在DV领域中呈现，尽管它们可能揭示出先前未报告的中心或受试者对方案依从性的严重缺陷。最后，监查活动可能会提供额外数据，例如研究药物的储存温度、与交互式语音应答系统（IVRS）日志相比的药品发放差异，以及中心需保存的缺失监管文件数量。**更新研究风险数据集**定义了一个数据集，用于捕获这些“手动输入”的值，以及额外的地理和其他中心标识符信息，以补充**基于风险的监查**中执行的分析。一般来说，在进行任何RBM分析之前创建此补充数据集是良好做法，哪怕只是为了提供地理和中心标识符数据。地理数据将在第49页的“2.3 地理编码中心”中讨论。

尼卡地平有一个专门为RBM构建的示例，用于突出显示许多可用的分析和审查功能（第33页的图2.5）。但是，首次用户为自己的研究生成此数据表时，除研究数据库中当前识别的中心及其各自的国家外，表格应为空白（第34页的图2.6）。**更新研究风险数据集**的对话框很简单，允许用户仅选择研究。

### 图2.5 尼卡地平的研究风险数据集

| obs | id | 国家 | 研究参考 | 年份类型代码 | Jadad等级 | 分配 | 研究设计 | 盲法 | 总事件数 | 总数 | 结局 | 事件数 | 对数风险比 | 对数风险比标准误 | 风险比 | 下限 | 上限 | Z | P | 权重 | 标准误 | 方差 | ... |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | USA | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 2 | 2 | USA | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

### 图2.6 研究风险数据集的典型初始视图

![](img/18ac11667c06ef28be00500e68b70893_45_0.png)

为了使数据更具趣味性，在北美、欧洲和亚洲生成了随机中心位置（第33页的图2.5）。此外，开发了模拟数据以生成中心激活日期、负责临床研究的主要监查员（Monitor），以及六种通常不用于在研究数据库中捕获的评估中心绩效的常用指标：查询总数、逾期查询数、查询响应时间、CRF录入响应时间、缺失页数和计算得到的偏离数。前5个变量代表可能从DBMS中获得的汇总数据；最后一个变量可能汇总由统计程序推导或由研究监查员观察到的偏离。请注意，这些数据在中心层面捕获，因此如果以不同的方式（例如在受试者层面）捕获信息，应使用总数来代表中心。不要求提供任何数据；表格可以保持如第34页图2.6所示。

数据录入可以有多种方式，但用户最终决定如何完成数据表取决于团队希望更新和审查RBM分析的频率、可用于数据录入的资源，以及团队编写脚本以自动从各种数据系统中检索数据的能力（然而，高级脚本超出了本书的范围）。首先，一个人可能负责输入由研究团队提供的来源中的数据；这可能包括列表、Excel电子表格或SAS数据集（后两者可以直接在JMP中打开）。数据可以手动输入，也可以复制粘贴到数据表中。单击“保存研究风险数据集”即可保存研究风险数据集。

或者，一个人可以管理此数据更新过程，并允许其他人通过使用“导入表格”、“导出表格”和“导出空白表格”下钻菜单来共享数据录入责任。为了最有效地使用这些工具，最好已完成**研究风险数据集**中的**监查员**列。完成后，选择**导出空白表格**。系统将提示用户指定一个目录，用于存放一组JMP数据表，每个**监查员**对应一个表。要打开JMP表格进行查看，例如**监查员A.jmp**，请将表格拖放到JMP Clinical启动菜单上（第35页的图2.7）。此文件的内容包括**中心激活日期**、六个预定义的风险指标，以及使用**添加变量**为监查员A主要负责的一组中心添加的任何其他风险指标。例如，每周，负责更新**研究风险数据集**的人员可以将这些空白JMP数据表发送给监查团队。监查团队可以使用其JMP副本完成其数据表，并将其返回给请求者。请注意，**导出表格**将生成一组JMP数据表，其中包含**研究风险数据集**中当前可用的数据。这可以是与他人共享当前数据的有用方式。

收到后，此人可以将数据表存储在单个文件夹或目录中。选择**导入表格**并指定已完成表格的目录将导致JMP Clinical系统地遍历每个监查员数据表，以导入和更新**研究风险数据集**的内容。例如，从此书的配套网站下载**更新的JMP表格.zip**，并将这些JMP表格放入单个文件夹中。要见证更新过程，请确保**研究风险数据集**已向右滚动，以便6个预定义的风险指标显示在屏幕上。使用**导入表格**更新**研究风险数据集**（第36页的图2.8）。更新后的**研究风险数据集**现已准备好使用**基于风险的监查**进行分析。为了将**研究风险数据集**恢复到原始形式，请下载**原始JMP表格.zip**并导入这些数据表（第33页的图2.5）。本章后面的RBM分析和审查使用原始**研究风险数据集**。如果不将数据表恢复到原始形式，您的输出与本书相比会出现细微差别。

### 图2.7 监查员A的导出空白表格

![](img/18ac11667c06ef28be00500e68b70893_46_0.png)





### 图 2.8 导入后研究风险数据表

| # | 研究站点标识符 | 国家 | 查询总数 | 逾期查询数 | 查询响应时间 | CRF 录入响应时间 | 缺失页数 | 计算的偏差数 |
|---|---|---|---|---|---|---|---|---|
| 1 | 01 | USA | 1020 | 111 | 20.990370438 | 3.220552009 | 55 | 11 |
| 2 | 02 | USA | 322 | 68 | 8.46534239 | 6.602138461 | 27 | 8 |
| 3 | 03 | ITA | 390 | 55 | 4.279920443 | 3.011253984 | 24 | 7 |
| 4 | 04 | FRA | 285 | 55 | 39.485126643 | 5.363466802 | 25 | 1 |
| 5 | 05 | ITA | 40 | 17 | 0.687924522 | 5.7768557692 | 5 | 4 |
| 6 | 06 | USA | 93 | 22 | 79.190547114 | 20.020370461 | 13 | 6 |
| 7 | 07 | DEU | 31 | 22 | 18.196222202 | 3.120210062 | 4 | 3 |
| 8 | 08 | GBR | 402 | 47 | 12.256180714 | 9.344497701 | 21 | 7 |
| 9 | 09 | CAN | 272 | 87 | 16.762846096 | 10.195021519 | 45 | 3 |
| 10 | 10 | USA | 207 | 37 | 8.531837065 | 2.897389126 | 14 | 5 |
| 11 | 11 | DEU | 240 | 19 | 6.182491174 | 10.897492829 | 14 | 3 |
| 12 | 12 | CAN | 861 | 153 | 10.736117733 | 0.3972567581 | 68 | 8 |
| 13 | 13 | USA | 619 | 81 | 14.396042465 | 17.540476098 | 33 | 6 |
| 14 | 14 | USA | 245 | 43 | 4.209569788 | 1.115852638 | 20 | 4 |
| 15 | 15 | DEU | 381 | 70 | 20.906579882 | 10.515935266 | 19 | 10 |
| 16 | 16 | CAN | 85 | 32 | 2.045392183 | 12.866208478 | 14 | 4 |
| 17 | 17 | FRA | 236 | 42 | 5.1312291727 | 5.9843420227 | 21 | 3 |
| 18 | 18 | DEU | 170 | 43 | 10.462122294 | 10.864262248 | 4 | 6 |
| 19 | 19 | CAN | 339 | 40 | 16.55520645 | 5.0952164177 | 30 | 4 |
| 20 | 20 | USA | 431 | 64 | 8.6243275932 | 11.217032026 | 17 | 2 |
| 21 | 21 | CHN | 300 | 69 | 8.464220695 | 8.136796579 | 17 | 5 |
| 22 | 22 | USA | 118 | 41 | 11.26892269 | 2.012700311 | 23 | 5 |
| 23 | 23 | DEU | 89 | 18 | 20.864620302 | 10.797210002 | 6 | 1 |
| 24 | 24 | CHE | 352 | 63 | 70.121406977 | 78.52820277 | 28 | 4 |
| 25 | 25 | CAN | 1027 | 151 | 15.071066987 | 19.74989846 | 82 | 6 |
| 26 | 26 | USA | 121 | 17 | 3.604204466 | 10.63820038 | 20 | 6 |
| 27 | 27 | USA | 36 | 24 | 12.027259801 | 3.300689334 | 3 | 4 |
| 28 | 28 | ITA | 62 | 20 | 21.384122385 | 10.792520743 | 8 | 1 |
| 29 | 29 | USA | 478 | 101 | 16.495320855 | 0.8756501591 | 48 | 7 |
| 30 | 30 | DEU | 111 | 37 | 26.10242164 | 3.714161956 | 8 | 4 |
| 31 | 31 | CHN | 72 | 32 | 38.201548230 | 5.3176955557 | 9 | 3 |
| 32 | 32 | USA | 104 | 36 | 2.9484694737 | 6.8126982604 | 10 | 1 |
| 33 | 33 | USA | 72 | 18 | 7.531826447 | 4.4653535849 | 8 | 6 |
| 34 | 34 | ESP | 246 | 50 | 7.310140044 | 0.6462409588 | 11 | 5 |
| 35 | 35 | USA | 193 | 52 | 4.7989798077 | 9.2855098057 | 24 | 4 |
| 36 | 36 | GBR | 639 | 91 | 11.542093177 | 16.437074022 | 53 | 6 |
| 37 | 37 | GBR | 344 | 46 | 14.070341356 | 10.651234135 | 14 | 5 |
| 38 | 38 | USA | 318 | 79 | 17.394492211 | 4.5228405436 | 33 | 4 |
| 39 | 39 | JPN | 333 | 54 | 10.507130727 | 5.392409967 | 21 | 2 |
| 40 | 40 | USA | 290 | 61 | 24.443796039 | 4.562624214 | 40 | 8 |

关于导入和导出过程的最后几点说明：首先，任何未分配监查员（即，监查员为空白）的站点都将导出到名为 Unassigned.jmp 的 JMP 数据表。无论只有少数甚至所有临床站点均未分配，情况均属如此。其次，导入过程仅更新监查员表中非缺失（即，非点号）的值。换句话说，如果值表中的值缺失（例如，某监查员在特定周没有足够时间计算缺失页数），则导入后研究风险数据集中的先前值将保持不变，以便为分析保留最新可用数据。我的最后评论涉及贵公司是将 JMP Clinical 用作桌面产品（本地模式），还是在服务器模式下使用，通过连接 SAS 元数据服务器来访问研究数据。在本地运行时，每位分析师都会拥有自己的研究风险数据集版本用于开发和维护（类似于每个人都需要单独注册研究）。监查员表可以放在所有人都可访问的网络文件夹中；每个人都需要执行导入过程。任何使用 JMP Clinical 连接到服务器并拥有相应研究权限的人都可以立即访问更新后的研究风险数据集。基于风险的监查分析可以放心进行，因为研究风险数据集是最新的。

第 37 页的表 2.2 总结了监查员、站点激活日期以及六个预定义风险指标及其对应的平均值，可用于补充研究数据库以供 RBM 分析和审查。添加到研究风险数据集的其他变量的详细信息如下所述。

### 表 2.2 来自补充数据的风险指标

| 分组 | 变量 | 详情 |
|---|---|---|
| 站点标识符 | 监查员 | 对临床站点拥有主要监督责任的个人姓名 |
| 入组指标 | 站点激活日期 | 站点能够开始入组患者的日期。生成许多入组指标需要此日期 |
| 手动输入的站点指标 | 查询总数 | 临床站点的查询数量 |
| | 每名随机化受试者的平均查询数 | 查询总数 / 随机化 |
| | 每患者周查询数 | 查询总数 / 患者周 |
| | 逾期查询数 | 基于预定义解决周转时间的临床站点逾期查询数量 |
| | 每名随机化受试者的逾期查询数 | 逾期查询数 / 随机化 |
| | 每患者周逾期查询数 | 逾期查询数 / 患者周 |
| | 查询响应时间 | 平均查询响应时间。单位无关紧要，但所有站点应保持一致 |
| | CRF 录入响应时间 | 平均 CRF 录入响应时间。单位无关紧要，但所有站点应保持一致 |
| | 缺失页数 | 预期页数中缺失的页数 |
| | 每名随机化受试者的平均缺失页数 | 缺失页数 / 随机化 |
| | 每患者周缺失页数 | 缺失页数 / 患者周 |
| | 计算的偏差数 | 计算的方案偏差数量 |
| | 每名随机化受试者的平均计算偏差数 | 计算的偏差数 / 随机化 |
| | 每患者周计算偏差数 | 计算的偏差数 / 患者周 |

虽然 JMP Clinical 提供六个预定义风险指标，但可能还有其他数据对于 RBM 分析是感兴趣且必需的。用户可以使用 **添加变量** 下钻添加新变量。单击此按钮，例如添加一个名为 **计算的资格违规数** 的新变量（第 38 页的图 2.9）。此新变量将添加到数据表的末尾。

### 图 2.9 添加变量下钻

![](img/18ac11667c06ef28be00500e68b70893_49_0.png)

让我们模拟一些资格违规的示例数据。在数据表中右键单击“计算的资格违规数”，然后选择 公式 > 随机 > 泊松随机。为 lambda 填入值 15 并单击确定（第 40 页的图 2.10）。数据表现在填充了一些随机值，我们将假设这些值为站点的资格违规频率，尽管更合适的模拟值应考虑临床站点随机化受试者的数量（第 41 页的图 2.11，使用 列 > 重新排列列）。请注意，您获得的随机值可能与图 2.11 中的不同，这将导致对该变量的后续分析出现一些差异。如果您希望分析完全一致，可以从图 2.11 手动输入数据，或从配套网站下载 Computed Eligibility Violations.jmp。将数据表拖放到 JMP Clinical 启动菜单上以打开，然后将计算的资格违规数列复制并粘贴到研究风险数据集中。单击保存研究风险数据集。对于高级用户，仅在使用 Random Reset() 进行脚本编写时才能设置种子以获得同一组随机生成的值。

您只需将特定变量添加一次，即可使其可用于未来的研究。换句话说，如果我向 JMP Clinical 注册新研究以执行 RBM 分析和审查，则在首次运行更新研究风险数据集后，计算的资格违规数将在研究风险数据集中可用。与其他六个预定义风险指标类似，如果此（或任何其他）添加的变量与当前研究无关，您可以简单地忽略它。





## 图 2.10 JMP 功能菜单

- 研究站点标识符
- 国家
- 城市
- 州或省
- 五位数邮政编码
- 纬度
- 经度
- 站点激活日期
- 站点激活数据监视器

- 三角函数
- 字符
- 比较
- 条件
- 概率
- 离散概率
- 统计
- 随机
- 日期时间

Random Poisson 15

Random Poisson

## 图 2.11 用于计算资格违规的随机数据

| | 研究站点标识符 | 国家 | 计算的资格违规数 |
|---|---|---|---|
| | 1 01 | USA | 13 |
| | 2 02 | USA | 15 |
| | 3 03 | USA | 15 |
| | 4 04 | FRA | 11 |
| | 5 05 | ITA | 14 |
| | 6 06 | USA | 12 |
| | 7 07 | CHN | 11 |
| | 8 08 | GBR | 16 |
| | 9 09 | CAN | 17 |
| | 10 10 | USA | 12 |
| | 11 12 | DEU | 14 |
| | 12 14 | CAN | 11 |
| | 13 16 | USA | 12 |
| | 14 17 | USA | 12 |
| | 15 18 | JPN | 16 |
| | 16 19 | CAN | 16 |
| | 17 20 | FRA | 16 |
| | 18 21 | ESP | 13 |
| | 19 22 | CAN | 14 |
| | 20 23 | USA | 13 |
| | 21 24 | CHN | 12 |
| | 22 25 | USA | 17 |
| | 23 26 | DEU | 13 |
| | 24 27 | CHE | 13 |
| | 25 28 | CAN | 14 |
| | 26 29 | USA | 24 |
| | 27 30 | USA | 19 |
| | 28 31 | ITA | 13 |
| | 29 32 | USA | 15 |
| | 30 33 | USA | 14 |
| | 31 34 | CHN | 14 |
| | 32 35 | USA | 14 |
| | 33 36 | USA | 19 |
| | 34 37 | ESP | 24 |
| | 35 39 | USA | 16 |
| | 36 40 | GBR | 10 |
| | 37 42 | GBR | 19 |
| | 38 44 | USA | 14 |
| | 39 45 | JPN | 23 |
| | 40 46 | USA | 9 |

表 2.3（第 42 页）汇总了在基于风险的监测中，针对添加到研究风险数据集的每个新变量，在 RBM 分析和审查中可用的变量，并以计算的资格违规为例。使用定义风险阈值数据集时，这些新变量将添加到任何新生成的风险阈值数据集中，但请注意，最初未定义任何风险阈值或整体指标（“第 42 页的 2.2.2 整体风险指标”）的权重。我将展示如何为这些用户添加的变量定义风险阈值，内容见“第 80 页的 3.2 定义备用风险阈值和操作”。

下一部分讨论整体风险指标及其加权组合。

## 表 2.3 用户添加变量的风险指标

| 分组 | 变量 | 详细信息 |
|---|---|---|
| 手动输入的站点指标 | 计算的资格违规数 | 计算的资格违规数量 |
| | 每例受试者的计算资格违规数 | 计算的资格违规数 / 受试者入组数 |
| | 每患者周的计算资格违规数 | 计算的资格违规数 / 患者周数 |

## 2.2.2 整体风险指标

截至目前，我们已讨论了临床试验中的各个风险指标。虽然了解站点在每个特定指标上的表现很重要，但拥有某种衡量安全性和质量的指标来评估临床站点的整体表现将非常有用。此类整体指标可以通过对各个风险指标取加权平均值来轻松获得，并进行居中和缩放，使得没有单个变量会淹没统计结果。JMP Clinical 提供五个整体风险指标，用于评估站点的整体表现（通过对定义了风险阈值的所有变量取平均，即那些带有绿色、黄色和红色颜色的列），或根据变量分组（入组指标、受试者处置、不良事件和手动输入）评估这些风险指标子组的表现。只有当适当组中至少有一个变量定义了风险阈值，并分配了非零权重以确定其与其他风险指标的组合方式时，才会提供整体指标。

表 2.4（第 43 页）根据默认风险阈值数据集汇总了基于风险的监测中的整体变量。对于各个风险指标对整体指标做出贡献，变量必须出现在站点或国家层面的风险指标数据表中（图 2.3，第 26 页），在应用于 RBM 分析的风险阈值数据集中定义了风险阈值和整体指标权重，并且具有非零标准差（即，变量不能是常量；否则它不提供任何信息）。我将在第 80 页的“3.2 定义备用风险阈值和操作”中提供更正式的风险阈值定义及其组合方式。

## 表 2.4 整体风险指标

| 分组 | 变量 | 详细信息 |
| :--- | :--- | :--- |
| 整体风险指标 | 整体风险指标 | 包含下列所有变量 |
| | 整体风险指标：不良事件 | 包含每患者周死亡数、每患者周不良事件数、每患者周严重不良事件数 |
| | 整体风险指标：受试者处置 | 包含受试者入组退出百分比、每例受试者入组平均未满足纳入或排除标准数、每例受试者入组平均偏离数 |
| | 整体风险指标：入组 | 包含筛选失败占受试者总数百分比、缺失知情同意书、每周活跃入组数 |
| | 整体风险指标：手动输入 | 包含每患者周查询数、每患者周逾期查询数、每患者周缺失页面数、每患者周计算偏离数、查询响应时间、CRF 录入响应时间 |

用户可以通过提供非零的 **整体指标权重** 向 **整体风险指标：手动输入** 添加其他用户定义变量。如第 3.2.3 节所述，可以修改任何整体指标的变量及其相对贡献。

## 2.2.3 默认风险阈值

JMP Clinical 随附默认风险阈值数据集，以便您可以尽快开始执行 RBM 分析，并协助开发您自己的风险阈值数据集。表 2.5（第 44 页）列出了定义了阈值的变量，描述了决定变量对哪个整体指标子组做出贡献的风险指标类别，并指出哪些指标不为整体风险指标做出贡献。默认情况下，所有变量对每个整体风险指标的贡献相等。关于如何修改风险阈值和整体指标权重值的详细信息，请参见第 3.2 节。

## 表 2.5 默认风险阈值

| 变量 | 类别 | 绿色 | 黄色 | 红色 |
| :--- | :--- | :--- | :--- | :--- |
| 筛选失败占受试者总数百分比 | 入组 | ≤5% 或低于所有站点中位数值 | >5% 且 ≤15% 高于或低于所有站点中位数值 | >15% 高于或低于所有站点中位数值 |
| 缺失知情同意书 | 入组 | 没有缺失知情同意书的实例 | - | 至少有一个缺失知情同意书的实例 |
| 每周活跃入组数 | 入组 | ≤5% 高于所有站点中位数值 | >5% 且 ≤15% 高于所有站点中位数值 | >15% 高于所有站点中位数值 |
| 观察值减去预期入组数* | 入组 | 低于预期入组中位数 5 个以下 | 低于预期入组中位数 5 个及以上且小于 10 个 | 低于预期入组中位数 10 个及以上 |
| 观察值减去目标入组数* | 入组 | 低于预期入组中位数 5 个以下 | 低于预期入组中位数 5 个及以上且小于 10 个 | 低于预期入组中位数 10 个及以上 |
| 受试者入组退出百分比 | 受试者处置 | 偏离所有站点中位数值 ≤15% | 偏离所有站点中位数值 >15% 且 ≤30%，且观察百分比至少为 3 | 偏离所有站点中位数值 >30%，且观察百分比至少为 3 |
| 每例受试者入组平均未满足纳入或排除标准数 | 受试者处置 | 偏离所有站点中位数值 ≤5% | 偏离所有站点中位数值 >5% 且 ≤15% | 偏离所有站点中位数值 >15% |
| 每例受试者入组平均偏离数 | 受试者处置 | 偏离所有站点中位数值 ≤5% | 偏离所有站点中位数值 >5% 且 ≤15% | 偏离所有站点中位数值 >15% |
| 受试者入组死亡百分比* | 不良事件 | 偏离所有站点中位数值 ≤5% | 偏离所有站点中位数值 >5% 且 ≤10% | 偏离所有站点中位数值 >10% |
| 每患者周死亡数 | 不良事件 | 偏离所有站点中位数值 ≤5% | 偏离所有站点中位数值 >5% 且 ≤10% | 偏离所有站点中位数值 >10% |
| 每例受试者入组平均不良事件数* | 不良事件 | 偏离所有站点中位数值 ≤5% | 偏离所有站点中位数值 >5% 且 ≤15% | 偏离所有站点中位数值 >15% |
| 每患者周不良事件数 | 不良事件 | 偏离所有站点中位数值 ≤5% | 偏离所有站点中位数值 >5% 且 ≤15% | 偏离所有站点中位数值 >15% |
| 每例受试者入组平均严重不良事件数* | 不良事件 | 偏离所有站点中位数值 ≤5% | 偏离所有站点中位数值 >5% 且 ≤15% | 偏离所有站点中位数值 >15% |





| Variable | Category | Green | Yellow | Red |
| :--- | :--- | :--- | :--- | :--- |
| SAEs per PatientWeek | 不良事件 | ≤5% 或低于所有站点的中位数 | 与所有站点中位数相差在5%至15%之间（多或少） | 与所有站点中位数相差超过15%（多或少） |
| Average Queries per Randomized Subject* | 手动录入 | 高于所有站点中位数不超过5% | 高于所有站点中位数5%至15% | 高于所有站点中位数超过15% |
| Queries per PatientWeek | 手动录入 | 与所有站点中位数相差不超过5%（多或少） | 与所有站点中位数相差在5%至15%之间（多或少），且每个PatientWeek至少有2个查询 | 与所有站点中位数相差超过15%（多或少），且每个PatientWeek至少有2个查询 |
| Average Overdue Queries per Randomized Subject* | 手动录入 | 高于所有站点中位数不超过5% | 高于所有站点中位数5%至15% | 高于所有站点中位数超过15% |
| Overdue Queries per PatientWeek | 手动录入 | 与所有站点中位数相差不超过5%（多或少） | 与所有站点中位数相差在5%至15%之间（多或少），且每个PatientWeek至少有2个过期查询 | 与所有站点中位数相差超过15%（多或少），且每个PatientWeek至少有2个过期查询 |
| Average Missing Pages per Randomized Subject* | 手动录入 | 高于所有站点中位数不超过5% | 高于所有站点中位数5%至15% | 高于所有站点中位数超过15% |
| Missing Pages per PatientWeek | 手动录入 | 高于所有站点中位数不超过5% | 高于所有站点中位数5%至15% | 高于所有站点中位数超过15% |
| Average Computed Deviations per Randomized Subject* | 手动录入 | 高于所有站点中位数不超过5% | 高于所有站点中位数5%至15% | 高于所有站点中位数超过15% |
| Computed Deviations per PatientWeek | 手动录入 | 高于所有站点中位数不超过5% | 高于所有站点中位数5%至15% | 高于所有站点中位数超过15% |
| Query Response Time | 手动录入 | 高于所有站点中位数不超过5% | 高于所有站点中位数5%至15% | 高于所有站点中位数超过15% |
| CRF Entry Response Time | 手动录入 | 高于所有站点中位数不超过5% | 高于所有站点中位数5%至15% | 高于所有站点中位数超过15% |
| Overall Risk Indicator | 总体 | 高于所有站点中位数不超过15% | 高于所有站点中位数15%至30% | 高于所有站点中位数超过30% |
| Overall Risk Indicator Adverse Events | 总体 | 与所有站点中位数相差不超过15%（多或少） | 与所有站点中位数相差在15%至30%之间（多或少） | 与所有站点中位数相差超过30%（多或少） |
| Overall Risk Indicator Disposition | 总体 | 高于所有站点中位数不超过15% | 高于所有站点中位数15%至30% | 高于所有站点中位数超过30% |
| Overall Risk Indicator Enrollment | 总体 | 高于所有站点中位数不超过15% | 高于所有站点中位数15%至30% | 高于所有站点中位数超过30% |
| Overall Risk Indicator Manually Entered | 总体 | 高于所有站点中位数不超过15% | 高于所有站点中位数15%至30% | 高于所有站点中位数超过30% |

注：* 表示不参与总体风险指标的变量。

## 2.2.4 默认操作

确定中度或严重风险的风险阈值标准固然重要，但研究团队为降低或解决风险所采取的行动同样重要。这些行动包括，但绝不限于，致电站点、实地访问站点以审查程序或源文件、远程或更详细地审查额外数据、提供额外培训，以及评估研究资源和/或政策。此类行动的详细内容应在集成质量风险管理计划（IQRMP）中针对中度和严重风险等级予以明确，同时还应明确任何干预措施的预期结果。TransCelerate立场文件《风险指标伴随指南》第8.1.4节更详细地描述了这些行动。

JMP Clinical 为可用风险指标的一个子集指定了中度（黄色）或严重（红色）风险阈值的默认操作（第48页的表2.6）。用户可以自由修改或添加定义，以满足 iQRMP 中规定的标准，以及研究方案或特定于研究的质量计划中对这些标准的任何修改。第3.2.4节描述了如何使用 Define Risk Threshold Data Set 修改这些标准。

表2.6 默认操作

| Variable | Yellow | Red |
|---|---|---|
| Missing Informed Consent | | 联系站点首席研究员处理缺失的知情同意书。 |
| Average Overdue Queries per Randomized Subject | 联系站点协调员处理过期查询。 | 联系站点首席研究员处理过期查询。 |
| Overall Risk Indicator | 远程评估数据。联系站点协调员。 | 远程评估数据。安排现场监查访问。 |
| Overall Risk Indicator Adverse Events | 远程评估数据。联系站点首席研究员。 | 远程评估数据。安排现场监查访问。 |
| Overall Risk Indicator Disposition | 远程评估数据。联系站点首席研究员。 | 远程评估数据。安排现场监查访问。 |
| Overall Risk Indicator Enrollment | 评估站点资源。 | 评估站点资源。联系站点协调员。 |
| Overall Risk Indicator Manually Entered | 评估是否需要额外的员工培训。联系站点协调员。 | 安排现场监查访问。 |

## 2.3 站点地理编码

虽然站点层面风险指标的数据表有助于了解单个站点的表现，但这种呈现方式未能考虑地理和位置在所收集数据及其解释中可能发挥的作用。例如，某些地点的环境差异可能导致特定安全问题的发生率增加。特定区域内的站点可能接受过特定供应商的培训，且试验监查员可能根据其位置负责不同的站点。此外，不同国家可能有不同的标准和监管义务，这些可能影响基于风险的监测（RBM）分析和审查的结果。这些细节对于理解为何某些站点的风险可能升高非常重要，尤其是当此类模式在多个临床试验中出现时。由于 DM.COUNTRY 是 SDTM 的必需变量，因此提供国家层面的风险指标以及以颜色突出显示站点内所有站点风险的地理地图，相当简单。

然而，精确定位站点位置需要用户付出一些努力。可将有关临床站点所在城市以及州或省的数据录入到 Update Study Risk Data Set 中，并结合国家信息，对站点位置进行地理编码。地理编码使用提供的地理信息来推导纬度和经度，这些信息可用于在地图上绘制站点位置。标记临床站点位置的标记点可以着色，以显示任何可用风险指标的严重程度。上述方法可用于对全球任何位置的站点进行地理编码。例如，在 Update Study Risk Data Set 中，单击 Geocode Sites。在 PROC GEOCODE 执行计算的短暂停顿后，数据表中的 Latitude 和 Longitude 列将填充数据（第50页的图2.12）。现在可以通过选择 Show Map 在地理地图上查看站点位置（第51页的图2.13）。当然，提供地理位置的正确拼写至关重要。Map Geocoding Help 将打开美国和国际城市的数据表，以协助用户进行地理编码工作。尽管 CDISC 建议使用国际标准化组织（ISO）3166-1 alpha-3 国家代码，但 ISO 国家名称和 alpha-2 代码也应可用于对站点进行地理编码。





## 图 2.12 研究风险数据集中的地理数据

| 研究站点标识符 | 国家 | 城市 | 州或省 | 五位数邮政编码 | 纬度 | 经度 |
|---|---|---|---|---|---|---|
| 1.01 | 美国 | 纽约 | NY | | 40.71417 | -74.00639 |
| 2.02 | 美国 | 奥兰多 | FL | | 28.53806 | -81.37944 |
| 3.03 | 美国 | 印第安纳波利斯 | IN | | 39.76829 | -86.158052 |
| 4.04 | 法国 | 巴黎 | Ile-de-France | | 48.856429 | 2.347557 |
| 5.05 | 意大利 | 米兰 | Lombardia | | 45.4695 | 9.18172 |
| 6.06 | 美国 | 费城 | PA | | 39.95222 | -75.16417 |
| 7.07 | 中国 | 广州 | 广东省 | | 23.1189 | 113.261 |
| 8.08 | 英国 | 伯明翰 | Birmingham | | 52.497418 | -1.907561 |
| 9.09 | 加拿大 | 蒙特利尔 | Quebec | | 45.501616 | -73.564501 |
| 10.10 | 美国 | 巴尔的摩 | MD | | 39.29028 | -76.6125 |
| 11.12 | 德国 | 柏林 | Berlin | | 52.506394 | 13.412956 |
| 12.14 | 加拿大 | 多伦多 | Ontario | | 43.686621 | -79.362983 |
| 13.16 | 美国 | 西雅图 | WA | | 47.60639 | -122.33083 |
| 14.17 | 美国 | 洛杉矶 | CA | | 34.052222 | -118.24278 |
| 14.18 | 日本 | 大阪 | Osaka | | 34.69374 | 135.50235 |
| 16.19 | 加拿大 | 渥太华 | Ontario | | 45.395119 | -75.713108 |
| 17.20 | 法国 | 马赛 | Provence-Alpes-Cote d'Azur | | 43.288971 | 5.383338 |
| 18.21 | 西班牙 | 巴塞罗那 | Cataluna | | 41.404913 | 2.178463 |
| 19.22 | 加拿大 | 卡尔加里 | Alberta | | 51.016496 | -114.06552 |
| 20.23 | 美国 | 芝加哥 | IL | | 41.85 | -87.65 |
| 21.24 | 中国 | 上海 | Shanghai Shi | | 31.2382 | 121.469 |
| 22.25 | 美国 | 迈阿密 | FL | | 25.77389 | -80.19389 |
| 23.26 | 德国 | 慕尼黑 | Bayern | | 48.14208 | 11.578872 |
| 24.27 | 瑞士 | 日内瓦 | Geneve | | 46.202551 | 6.141139 |
| 25.28 | 加拿大 | 温哥华 | British Columbia | | 49.25266 | -123.012386 |
| 26.29 | 美国 | 华盛顿 | DC | | 38.895 | -77.03667 |
| 27.30 | 美国 | 圣路易斯 | MO | | 38.62722 | -90.19778 |
| 28.31 | 意大利 | 罗马 | Lazio | | 41.9 | 12.483333 |
| 29.32 | 美国 | 圣地亚哥 | CA | | 32.71528 | -117.15639 |
| 30.33 | 美国 | 休斯顿 | TX | | 29.76306 | -95.36306 |
| 31.34 | 中国 | 北京 | Beijing Shi | | 39.916691 | 116.396793 |
| 32.35 | 美国 | 达拉斯 | TX | | 32.78333 | -96.8 |
| 33.36 | 美国 | 旧金山 | CA | | 37.775 | -122.41833 |
| 34.37 | 西班牙 | 毕尔巴鄂 | Pais Vasco | | 43.259729 | -2.933205 |
| 35.39 | 美国 | 丹佛 | CO | | 39.73917 | -104.98417 |
| 36.40 | 英国 | 伦敦 | Islington | | 51.525644 | -0.094393 |
| 37.42 | 英国 | 格拉斯哥 | Glasgow City | | 55.85311 | -4.210052 |
| 38.44 | 美国 | 波士顿 | MA | | 42.35833 | -71.06028 |
| 39.45 | 日本 | 东京 | Tokyo | | 35.689408 | 139.803956 |
| 40.46 | 美国 | 夏洛特 | NC | | 35.22694 | -80.84333 |

## 图 2.13 临床站点全球地图

![](img/18ac11667c06ef28be00500e68b70893_62_0.png)

提供城市和州或省是地理编码临床站点的一种方法。对于美国站点，除了提供略微更详细的地理编码外，还可以使用五位数邮政编码来节省一些数据录入工作。提供邮政编码可以帮助区分同一城市内原本会重叠的站点的地图标记。但是，如果使用邮政编码对至少一个站点进行地理编码，则必须对所有美国站点使用邮政编码。一旦为所有美国站点输入了五位数邮政编码，就可以使用“地理编码站点”下钻功能生成纬度和经度。地理编码站点的最后一种方法是将站点的纬度和经度手动输入到数据表中。虽然输入可能有点繁琐，但大多数手持智能手机和各种网站都提供全球定位系统（GPS）技术；坐标可以精确到对每个中心内的候诊室进行地理编码。虽然此方法提供了临床站点最准确的位置，但在大多数应用中可能没有必要。但是，对于同一城市内有许多临床中心的试验，它可能非常有用。在这些情况下，地图可以缩放到城市级别并添加地图背景（由 OpenStreetMap 提供）。例如，右键单击第 51 页图 2.13 所示的地图，然后转到“图形 > 背景地图 > 街道地图服务”。第 52 页图 2.14 提供了佛罗里达州站点的示例。

图 2.14 使用 OpenStreetMap 的佛罗里达州站点

![](img/18ac11667c06ef28be00500e68b70893_63_0.png)

第 53 页的表 2.7 总结了用于地理编码临床站点的站点标识符。当然，类似于研究风险数据集中的其他变量，这些数据可以留空。如果是这样，基于风险的监测中的“站点级风险指标地图”选项卡将不提供。

## 表 2.7 地理信息

| 分组 | 变量 | 详细信息 |
|---|---|---|
| 站点标识符 | Country | DM.COUNTRY |
| | City | 站点所在城市，由用户提供。 |
| | State or Province | 站点所在州、省或区，由用户提供。美国州使用两位数字邮政缩写提供。 |
| | Five Digit Zip Code | 对于美国境内或美国领土内的站点，由用户提供的五位数邮政编码。 |
| | Latitude and Longitude | 纬度（南/北）或经度（东/西）。通过“地理编码站点”下钻功能从地理信息派生，或由用户提供。 |

## 2.4 审查风险指标

### 2.4.1 站点级风险

#### 2.4.1.1 风险指标数据表

一旦通过“更新研究风险数据集”为临床站点提供了补充数据和地理信息（参见第 31 页的“2.2.1.2 来自其他数据源的风险指标”和第 49 页的“2.3 地理编码站点”），并通过“定义风险阈值数据集”（即将在 3.2 节中介绍）定义了一组风险阈值，用户现在就可以使用基于风险的监测报告对站点绩效进行分析了。但实际上，分析人员可以立即开始分析，无需添加任何补充数据，只需利用默认风险阈值数据集即可。在此场景下，RBM 分析和审查将仅限于研究数据库中可用的数据，不会显示基于站点位置的地理风险地图。但是，在本节中，我们将审查 Nicardipine 研究的 RBM 分析，该分析使用了特别定义的示例中可用的补充数据（包括用户添加的变量“计算的资格违规”），并利用根据提供的地理信息获得的站点纬度和经度生成信息丰富的风险地图。目前，我们将使用默认风险阈值数据集中可用的风险阈值。我将在 3.2 节中描述如何根据特定临床试验的需求定制风险阈值。

打开基于风险的监测对话框；务必选择默认风险阈值，并选中“指定目标入组”复选框，以便我们可以比较站点每两周入组一名患者（0.5 名患者/周）的绩效。单击“运行”。选项卡式报告将总结 RBM 分析的各个方面。根据站点是否进行了地理编码，前两个或三个选项卡总结了站点级别的 RBM 分析（见图 2.15，第 55 页）。国家级分析在其余选项卡中呈现；我将在“2.4.2 国家级风险”（第 66 页）中描述此输出。

“站点级风险指标”选项卡显示一个数据表，其中包含用户通过“更新研究风险数据集”提供的风险指标或直接从研究数据库计算的风险指标。在此数据表上方，用户会被提醒应用于分析的一组风险阈值。每一行表示一个唯一的临床站点（此处为 40 个），每一列代表一个不同的风险指标。行号左侧的行标记（填充的彩色圆点）指示仪表板左侧“风险指标”下钻中选定的变量的风险级别，此处为总体风险指标。选择此列表中的其他变量将更新行标记的颜色，使其与所选指标相对应。如果为特定变量定义了风险阈值，则该列将分别以绿色、黄色或红色着色，以表示轻度、中度或严重风险。数据表左侧的面板指示共有 61 个变量，分类为站点标识符、总体指标、入组指标、处置、不良事件和手动输入。变量“信号”（在数据表中隐藏，如眼睛图标所示）用于对行标记着色，该变量的值会根据“风险指标”下钻中选定的变量而变化。数据表中的其他值对应频率、每受试者平均值或每 PatientWeek 平均值；有关每个变量的描述，请参见第 28 页的表 2.1 和第 43 页的表 2.4。从此处，分析人员可以访问站点级别的所有安全和质量指标，并可以比较站点绩效并评估风险严重程度，以确定是否需要干预。请注意，对于任何“计算的资格违规”变量，均未识别风险严重程度。默认情况下，不会自动为新的用户添加变量提供阈值。我将在 3.2.2 节中为“计算的资格违规”变量定义风险阈值。





### 图2.15 受试者级风险指标数据表

| 受试者ID | 访视 | 参数 | 结果 | 单位 | 参考范围 | 标记 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | | | | | | |

在第55页的图2.15中，根据第44页表2.5末尾定义的风险阈值，分别有3个和9个临床中心被确定为总体风险指标具有中度和重度风险。从“中心级分布”选项卡（下文讨论）中，我们可以轻松地从相应直方图的汇总表确定该变量的中位数为0.47148。用户如有兴趣，可以在数据表中添加一个附加变量，以计算高于或低于该中位数的确切百分比。例如，右键单击空白列，选择“新建列”，并将其命名为“高于总体中位数的百分比”。再次右键单击并选择“公式”，使用公式编辑器将该值定义为 ((Overall Risk Indicator - Col Quantile(Overall Risk Indicator, 0.5)) / Col Quantile(Overall Risk Indicator, 0.5)) * 100。此外，您可以使用“使用风险指标选择行”根据风险严重程度选择中心，以便进一步分析。此钻取允许您根据在“风险指标”钻取中选择的变量，选择绿色、黄色或红色严重程度的任意组合。使用此钻取、光标或“行 > 行选择”选择行，将在其他中心级选项卡的直方图和地图中突出显示或强调这些特定中心。我将在第66页的“2.4.2 国家/地区级风险”和第70页的“2.4.3 受试者级风险”章节中展示选择功能的一些其他用法。

“报告措施”钻取将打开一个汇总表，其中包含针对任何显示中度或重度风险的风险指标，按临床中心列出的建议措施。例如，使用“使用风险指标选择行”选择总体风险指标中具有重度风险的中心，然后在单击“报告措施”时，会提供第57页图2.16中的表格。该表显示了这些中心所有风险指标的所有中度和重度风险的建议措施。使用“分析 > 分布”，并为“Y，列”选择“研究中心标识符”、“标签”和“建议措施”，可以将该表折叠为一组不同的措施（第58页图2.17）。选择特定中心（例如中心36）将突出显示“建议措施”直方图，以显示某个措施被建议了多少次。或者，用户可以通过红色三角形菜单和“脚本 > 局部数据过滤器”添加局部数据过滤器，以将直方图限定为特定中心或措施的子集。第60页“2.4.1.2 分布”中描述了一个示例。

### 图2.16 中度或重度风险的中心措施

| 研究中心标识符 | 变量 | 值 | 标签 | 建议措施 |
|---|---|---|---|---|
| 1 | AVEREQ | 1.16 | 每名随机受试者的平均逾期质疑数 | 联系中心主要研究者处理逾期质疑。 |
| 2 | AVEREQ | 2.10 | 每名随机受试者的平均逾期质疑数 | 联系中心主要研究者处理逾期质疑。 |
| 3 | OVERALL | 1.288 | 总体风险指标：不良事件 | 远程评估数据。安排现场监查访视。 |
| 4 | OVERALL | 3.66 | 总体风险指标：处置 | 远程访问数据。安排现场监查访视。 |
| 5 | OVERALL | 1.122 | 总体风险指标：入组 | 访问数据资源。联系中心协调员。 |
| 6 | OVERALL | 0.622 | 总体风险指标：入组 | 访问数据资源。联系中心协调员。 |
| 7 | AVEREQ | 1.429 | 每名随机受试者的平均逾期质疑数 | 联系中心主要研究者处理逾期质疑。 |
| 8 | OVERALL | 1.443 | 总体风险指标 | 远程访问数据。安排现场监查访视。 |
| 9 | OVERALL | 1.288 | 总体风险指标：不良事件 | 远程评估数据。安排现场监查访视。 |
| 10 | OVERALL | 2.288 | 总体风险指标：处置 | 远程访问数据。安排现场监查访视。 |
| 11 | OVERALLM | 1.431 | 总体风险指标：手动录入 | 安排现场监查访视。 |
| 12 | AVEREQ | 1.4 | 每名随机受试者的平均逾期质疑数 | 联系中心主要研究者处理逾期质疑。 |
| 13 | OVERALL | 3.4 | 总体风险指标 | 远程访问数据。安排现场监查访视。 |
| 14 | OVERALL | 1.682 | 总体风险指标：不良事件 | 远程评估数据。安排现场监查访视。 |
| 15 | OVERALL | 1.107 | 总体风险指标：处置 | 远程访问数据。安排现场监查访视。 |
| 16 | OVERALL | 0.622 | 总体风险指标：手动录入 | 安排现场监查访视。 |
| 17 | OVERALL | 0.662 | 总体风险指标 | 远程访问数据。安排现场监查访视。 |
| 18 | OVERALL | 1.282 | 总体风险指标：处置 | 远程访问数据。安排现场监查访视。 |
| 19 | OVERALL | 0.669 | 总体风险指标：入组 | 访问数据资源。联系中心协调员。 |
| 20 | OVERALL | 0.669 | 总体风险指标：入组 | 访问数据资源。联系中心协调员。 |
| 21 | AVEREQ | 1.111 | 每名随机受试者的平均逾期质疑数 | 联系中心主要研究者处理逾期质疑。 |
| 22 | OVERALL | 0.721 | 总体风险指标 | 远程访问数据。安排现场监查访视。 |
| 23 | OVERALL | 1.288 | 总体风险指标：不良事件 | 远程评估数据。安排现场监查访视。 |
| 24 | OVERALL | 1.178 | 总体风险指标：入组 | 访问数据资源。联系中心协调员。 |
| 25 | OVERALLM | 0.752 | 总体风险指标：手动录入 | 安排现场监查访视。 |
| 26 | AVEREQ | 1.375 | 每名随机受试者的平均逾期质疑数 | 联系中心主要研究者处理逾期质疑。 |
| 27 | OVERALL | 1.288 | 总体风险指标：不良事件 | 远程评估数据。安排现场监查访视。 |
| 28 | OVERALL | 0.633 | 总体风险指标：不良事件 | 远程评估数据。联系中心主要研究者 |
| 29 | OVERALL | 0.648 | 总体风险指标：处置 | 远程访问数据。联系中心主要研究者 |
| 30 | OVERALL | 0.622 | 总体风险指标：手动录入 | 安排现场监查访视。 |
| 31 | AVEREQ | 2.4 | 每名随机受试者的平均逾期质疑数 | 联系中心主要研究者处理逾期质疑。 |
| 32 | OVERALL | 0.778 | 总体风险指标 | 远程访问数据。安排现场监查访视。 |
| 33 | OVERALL | 0.752 | 总体风险指标：不良事件 | 远程评估数据。安排现场监查访视。 |
| 34 | OVERALL | 0.622 | 总体风险指标：处置 | 远程访问数据。安排现场监查访视。 |
| 35 | OVERALL | 0.948 | 总体风险指标：手动录入 | 安排现场监查访视。 |
| 36 | AVEREQ | 2 | 每名随机受试者的平均逾期质疑数 | 联系中心主要研究者处理逾期质疑。 |
| 37 | OVERALL | 2.288 | 总体风险指标 | 远程访问数据。安排现场监查访视。 |
| 38 | OVERALL | 2.288 | 总体风险指标：不良事件 | 远程评估数据。安排现场监查访视。 |
| 39 | OVERALL | 2.383 | 总体风险指标：处置 | 远程访问数据。安排现场监查访视。 |
| 40 | OVERALL | 1.12 | 总体风险指标：入组 | 访问数据资源。联系中心协调员。 |
| 41 | OVERALL | 1.12 | 总体风险指标：入组 | 访问数据资源。联系中心协调员。 |
| 42 | AVEREQ | 0.833 | 每名随机受试者的平均逾期质疑数 | 联系中心主要研究者处理逾期质疑。 |
| 43 | OVERALL | 0.62 | 总体风险指标 | 远程访问数据。安排现场监查访视。 |
| 44 | OVERALL | 0.62 | 总体风险指标：不良事件 | 远程评估数据。安排现场监查访视。 |
| 45 | OVERALL | 1.445 | 总体风险指标：处置 | 远程访问数据。安排现场监查访视。 |
| 46 | OVERALLM | 0.571 | 总体风险指标：手动录入 | 安排现场监查访视。 |

当使用“更新研究风险数据集”提供中心活跃日期（Site Active Date）时，研究团队能够以两种方式计算和比较临床中心的入组情况（第59页图2.18）。预期随机入组数（Expected Randomized）是在活跃周数（Weeks Active）时，基于将所有中心的入组表现合并后的比率计算的。目标随机入组数（Target Randomized）基于研究对话框中提供的目标入组率（默认每周半个受试者）计算。使用“默认风险阈值”（Default Risk Threshold）中提供的阈值，通过比较受试者差异低于中心总体中位数的程度，确定“观察值减预期随机入组数”（Observed Minus Expected Randomized）或“观察值减目标随机入组数”（Observed Minus Target Randomized）的严重程度。检查这些变量的超额表现是值得的，以识别可能入组不符合资格标准患者的中心。




### 图 2.17 中心操作分布

![](img/18ac11667c06ef28be00500e68b70893_69_0.png)

在“2.2.1.1 来自 CDISC 格式数据集的风险指标”（第 22 页）中，我指出可以使用“基于风险监查”对话框中的 WHERE 语句，对来自 AE、DV 或 IE 数据域的数据进行敏感性分析。为说明这些语句的用法，我们执行一项分析，将 AE 限制为中度或重度严重程度。在对话框中的“为 RBM 选择不良事件的筛选器”中，输入文本 AESEV in ("MODERATE", "SEVERE")。这将把分析限制为中度与重度 AE，并让我们有机会检查更严重事件的报告是否存在不足或过度。将第 60 页图 2.19 的结果与第 27 页图 2.4 的结果进行比较。大量指示严重风险的单元格可解释为各中心在 AE 风险指标中位数附近存在较大变异。当然，对于不良事件、方案偏离，或未满足入选或排除标准，也可以执行任意数量的敏感性分析。这需要一定程度上了解 CDISC 数据表的内容；研究团队的统计师、程序员和/或数据管理员可以协助确定变量名和值。

### 图 2.18 入组风险指标

| | | 研究中心标识符 | 国家 | 中心活跃日期 | 活跃周数 | 每活跃周随机化数 | 预期随机化数 | 观察值减预期随机化数 | 目标随机化数 | 观察值减目标随机化数 |
|---|---|---|---|---|---|---|---|---|---|---|
| * | 1 01 | USA | USA | 24c5e1987 | 102.14 | 0.499 | 31 | 20 | 51 | 0 |
| * | 2 02 | USA | USA | 060c1e887 | 91.71 | 0.349 | 28 | 4 | 46 | -14 |
| * | 3 03 | USA | USA | 20d4a1987 | 87.71 | 0.348 | 28 | -5 | 46 | -17 |
| * | 4 04 | FRA | FRA | 20c4c1987 | 86.43 | 0.254 | 20 | -4 | 40 | -23 |
| * | 5 05 | ITA | ITA | 28b1e1988 | 84.14 | 0.059 | 26 | -21 | 42 | -27 |
| * | 6 06 | USA | USA | 64a1e1988 | 61.57 | 0.114 | 19 | -12 | 31 | -24 |
| * | 7 07 | CHN | CHN | 13d4a1988 | 68.71 | 0.270 | 21 | -18 | 34 | -29 |
| * | 8 08 | DEU | DEU | 05c2a1989 | 69.00 | 0.256 | 23 | -5 | 45 | -22 |
| * | 9 09 | CAN | CAN | 13c10c1987 | 99.43 | 0.402 | 30 | 10 | 50 | -10 |
| * | 10 10 | USA | USA | 11a1e1988 | 86.57 | 0.196 | 27 | -10 | 43 | -25 |
| * | 11 11 | DEU | DEU | 17a4e1988 | 59.71 | 0.268 | 18 | -2 | 39 | -14 |
| * | 12 12 | CAN | CAN | 16d4a1988 | 84.57 | 0.333 | 29 | 46 | 47 | 26 |
| * | 13 16 | USA | USA | 04a4e1988 | 74.57 | 0.523 | 23 | 16 | 37 | 2 |
| * | 14 17 | USA | USA | 27b4c1987 | 97.43 | 0.185 | 30 | -12 | 49 | -21 |
| * | 15 18 | JPN | JPN | 24a4e1988 | 71.71 | 0.307 | 22 | -4 | 36 | -14 |
| * | 16 19 | CAN | CAN | 04c4e1988 | 84.86 | 0.230 | 21 | -12 | 35 | -18 |
| * | 17 20 | FRA | FRA | 07a1e1988 | 65.43 | 0.275 | 20 | -4 | 33 | -15 |
| * | 18 21 | ESP | ESP | 10a4e1988 | 73.71 | 0.136 | 23 | -12 | 37 | -27 |
| * | 19 22 | CAN | CAN | 03a4e1988 | 79.14 | 0.291 | 24 | -1 | 40 | -17 |
| * | 20 23 | USA | USA | 02d4e1988 | 101.14 | 0.383 | 25 | 1 | 41 | -11 |
| * | 21 24 | CHN | CHN | 03a4e1988 | 79.14 | 0.265 | 24 | -3 | 40 | -19 |
| * | 22 25 | USA | USA | 05a4e1988 | 87.43 | 0.172 | 27 | -12 | 44 | -29 |
| * | 23 26 | DEU | DEU | 04a4e1989 | 35.29 | 0.227 | 11 | -3 | 18 | -10 |
| * | 24 27 | CAN | CAN | 22a4e1988 | 74.14 | 0.191 | 22 | -1 | 36 | -12 |
| * | 25 28 | CAN | CAN | 14a4e1987 | 74.86 | 0.786 | 29 | 45 | 47 | 27 |
| * | 26 29 | USA | USA | 13b4e1988 | 59.43 | 0.202 | 18 | -6 | 30 | -18 |
| * | 27 30 | USA | USA | 16a4e1988 | 42.29 | 0.118 | 13 | -8 | 21 | -16 |
| * | 28 31 | ITA | ITA | 25a4e1988 | 76.00 | 0.406 | 22 | 18 | 26 | -36 |
| * | 29 32 | USA | USA | 16d4e1988 | 66.86 | 0.543 | 25 | 28 | 41 | 4 |
| * | 30 33 | USA | USA | 03a4e1988 | 66.00 | 0.136 | 20 | -11 | 33 | -24 |
| * | 31 34 | CHN | CHN | 22a4e1988 | 41.43 | 0.169 | 13 | -6 | 21 | -14 |
| * | 32 35 | USA | USA | 07a4e1988 | 69.86 | 0.115 | 21 | -13 | 35 | -27 |
| * | 33 36 | USA | USA | 11a4e1988 | 66.00 | 0.404 | 28 | 14 | 32 | -36 |
| * | 34 37 | ESP | ESP | 13c4e1987 | 90.71 | 0.143 | 28 | -15 | 45 | -32 |
| * | 35 39 | USA | USA | 29a4e1988 | 53.57 | 0.317 | 16 | 1 | 27 | -10 |
| * | 36 40 | GBR | GBR | 20a4e1988 | 39.29 | 0.481 | 18 | 20 | 39 | 8 |
| * | 37 41 | GBR | GBR | 29a4e1988 | 31.00 | 0.432 | 12 | 3 | 16 | -16 |
| * | 38 44 | USA | USA | 30a4e1988 | 62.14 | 0.611 | 19 | 19 | 31 | 7 |
| * | 39 45 | JPN | JPN | 18c5e1988 | 50.71 | 0.414 | 16 | 5 | 25 | -4 |
| * | 40 46 | USA | USA | 31a4e1988 | 53.29 | 0.601 | 16 | 18 | 27 | 5 |

中心级风险指标选项卡还有一个重要功能需要强调，即用户可以使用“添加备注”和“查看备注”下钻项在中心级创建并保存备注。这些下钻项将在第 6.4 节中详细介绍，可用于在分析、患者或记录级别创建备注。在基于风险监查中，可以为临床中心创建带日期时间戳的备注，以提醒自己注意可能与未来分析相关或在临床研究报告中需要提及的重要细节。要为一家或多家中心添加备注，请选择感兴趣的行并单击“添加备注”。单击“确定”后，备注会保存到数据库，以便以后检索。选择相关中心并单击“查看备注”，即可访问任何可用备注。例如，使用“使用风险指标选择行”选择总体风险指标为严重（红色）的中心。单击“添加备注”并输入一些文本（第 61 页图 2.20）。单击“确定”保存备注。在选中同一组中心的情况下，单击“查看备注”将打开一个数据表，其中包含这些中心的所有可用备注。尽管只输入了一条备注，但每个选中的临床中心都会录入一条单独的备注记录。

### 图 2.19 中度和重度不良事件的风险指标

| | 研究中心标识符 | 国家 | 研究中的 AE 总数 | 每随机受试者平均 AE 数 | 每患者/周 AE 数 | 研究中的 SAE 总数 | 每随机受试者平均 SAE 数 | 每患者/周 SAE 数 |
|---|---|---|---|---|---|---|---|---|
| | 1 01 | USA | 277 | 5.43 | 3.14 | 51 | 1.00 | 0.58 |
| | 2 02 | USA | 44 | 1.38 | 0.75 | 13 | 0.41 | 0.22 |
| | 3 03 | USA | 72 | 3.13 | 1.94 | 10 | 0.43 | 0.27 |
| | 4 04 | FRA | 106 | 4.08 | 2.23 | 25 | 0.96 | 0.53 |
| | 5 05 | ITA | 29 | 5.80 | 4.41 | 3 | 0.60 | 0.46 |
| | 6 06 | USA | 59 | 8.43 | 5.43 | 15 | 2.14 | 1.38 |
| | 7 07 | CAN | 36 | 2.39 | 0.84 | 4 | 0.69 | 0.46 |
| | 8 08 | GBR | 157 | 5.83 | 3.83 | 36 | 1.57 | 0.88 |
| | 9 09 | CAN | 104 | 2.60 | 1.75 | 22 | 0.55 | 0.37 |
| | 10 10 | USA | 58 | 3.41 | 2.03 | 20 | 1.18 | 0.70 |
| | 11 12 | DEU | 71 | 4.44 | 2.66 | 17 | 1.06 | 0.64 |
| | 12 14 | CAN | 160 | 2.13 | 1.23 | 29 | 0.39 | 0.22 |
| | 13 16 | USA | 61 | 5.56 | 3.08 | 5 | 1.33 | 0.86 |
| | 14 17 | USA | 103 | 5.72 | 3.29 | 25 | 1.39 | 0.80 |
| | 15 18 | JPN | 41 | 1.86 | 1.07 | 8 | 0.36 | 0.21 |
| | 16 19 | CAN | 16 | 1.78 | 1.14 | 5 | 0.56 | 0.36 |
| | 17 20 | FRA | 32 | 1.78 | 1.06 | 12 | 0.67 | 0.40 |
| | 18 21 | ESP | 58 | 5.80 | 3.01 | 13 | 1.30 | 0.67 |
| | 19 22 | CAN | 124 | 5.14 | 2.39 | 35 | 2.39 | 1.15 |
| | 20 23 | USA | 114 | 3.93 | 2.51 | 17 | 0.59 | 0.37 |
| | 21 24 | CHN | 63 | 3.00 | 1.91 | 10 | 0.48 | 0.30 |
| | 22 25 | USA | 94 | 6.27 | 3.68 | 19 | 1.27 | 0.74 |
| | 23 26 | DEU | 15 | 1.88 | 1.06 | 2 | 0.25 | 0.14 |
| | 24 27 | CHE | 80 | 3.33 | 1.83 | 20 | 0.83 | 0.46 |
| | 25 28 | CAN | 329 | 4.45 | 2.37 | 68 | 0.92 | 0.49 |
| | 26 29 | USA | 40 | 3.33 | 1.88 | 17 | 1.42 | 0.87 |
| | 27 30 | USA | 3 | 0.60 | 0.36 | 1 | 0.20 | 0.12 |
| | 28 31 | ITA | 15 | 3.00 | 3.50 | 5 | 1.00 | 1.17 |
| | 29 32 | USA | 215 | 4.78 | 2.77 | 42 | 0.93 | 0.54 |
| | 30 33 | USA | 27 | 3.00 | 2.01 | 6 | 0.67 | 0.45 |
| | 31 34 | CHN | 41 | 5.86 | 3.34 | 16 | 2.29 | 1.38 |
| | 32 35 | USA | 41 | 3.73 | 2.88 | 5 | 0.95 | 0.85 |
| | 33 36 | USA | 25 | 4.17 | 2.16 | 1 | 0.17 | 0.09 |
| | 34 37 | ESP | 37 | 2.85 | 1.61 | 3 | 0.23 | 0.13 |
| | 35 39 | USA | 60 | 3.53 | 2.59 | 16 | 0.94 | 0.69 |
| | 36 40 | GBR | 55 | 1.45 | 0.83 | 16 | 0.42 | 0.24 |
| | 37 42 | GBR | 54 | 2.70 | 1.62 | 13 | 0.65 | 0.39 |
| | 38 44 | USA | 150 | 3.95 | 2.33 | 20 | 0.53 | 0.31 |
| | 39 45 | JPN | 34 | 1.14 | 0.78 | 1 | 0.03 | 0.03 |
| | 40 46 | USA | 138 | 1.51 | 2.46 | 17 | 0.32 | 0.26 |

### 2.4.1.2 分布

中心级分布选项卡显示大多数可用风险指标的直方图和箱线图（第 62 页图 2.21）。分析人员可在此确定风险指标的分布、识别任何离群值（按“风险指标”下钻项着色），并查看分位数和汇总统计量。例如，尽管有九个中心被认为存在


**总体风险指标**的风险等级为严重（红色），但根据相应的箱线图，只有四个站点似乎是异常值。这些站点可以通过将光标悬停在标记上来识别，也可以通过拖动光标并选择一组站点来突出显示数据表中的相应行。每个变量名称旁边的红色三角形允许分析师自定义显示选项、生成其他图表、执行统计测试、生成置信区间，或将参数或非参数曲线拟合到数据上。此外，直方图本身可以以有用的方式进行修改。例如，右键单击**总体风险指标**的y轴，然后转到**坐标轴设置 > 刻度 > 对数**以使用对数变换呈现数值（第62页的图2.22）。（可以通过转到**列 > 转换**将转换后的变量添加到数据表中进行分析。）右键单击每个图表边框内部时，还有其他直方图选项可用。

### Figure 2.20 Site-Level Notes

### 图 2.20 站点级注释

![](img/18ac11667c06ef28be00500e68b70893_72_0.png)

与上面的数据表示例类似，所有直方图都是关联的；选择特定的柱状图或异常值将突出显示其他直方图中的相应观测值。例如，选择监视器A和B的单元格（按住Shift键）会显示这些站点在所有直方图中相对于其他站点的位置（第63页的图2.23）。直方图选择还会突出显示数据表中的相关行，以及任何地图上的站点标记。

### Figure 2.21 Distributions of Overall Risk Indicators

### 图 2.21 总体风险指标的分布

![](img/18ac11667c06ef28be00500e68b70893_73_0.png)

### Figure 2.22 Log-Transform of Overall Risk Indicator

### 图 2.22 总体风险指标的对数变换

![](img/18ac11667c06ef28be00500e68b70893_73_1.png)

### Figure 2.23 Highlight Sites for Monitor A and B

### 图 2.23 突出显示监视器A和B的站点

![](img/18ac11667c06ef28be00500e68b70893_74_0.png)

或者，可以使用本地数据筛选器将这些显示内容缩小到满足筛选器中包含的变量特定条件的站点。让我们通过选择Site-Identifier组左侧的三角形来展开列表以添加监视器筛选器；然后，选择Monitor，并单击Add。图表和汇总表将缩小到受任何选定监视器监督的站点，例如下面第64页图2.24中的监视器A和监视器B。需要注意的是，使用本地数据筛选器所做的选择仅影响当前选项卡上的结果。

### Figure 2.24 Subset Histograms to Sites of Monitor A and B Using Local Data Filter

### 图 2.24 使用本地数据筛选器将直方图缩小到监视器A和B的站点

![](img/18ac11667c06ef28be00500e68b70893_75_0.png)

感兴趣（且细致）的用户可能好奇为什么某些变量被排除在直方图之外。这样做是有意为之，以防止通过汇总数据表中的每个风险指标而使选项卡显得过于拥挤。但是，可以通过转到Analyze > Distribution并为Y、Columns选择所需的任意数量变量来汇总数据表中的任何变量。这种方法也可用于并排汇总某些变量，以便于审查。可以通过单击Distributions旁边的红色三角形菜单，然后单击Script > Local Data Filter，将本地数据筛选器添加到这些新结果中。

### 2.4.1.3 Maps

### 2.4.1.3 地图

当至少一个站点具有可用的纬度和经度时，站点级风险指标地图选项卡即可使用。全球地图呈现了风险指标下钻中突出显示的变量的地理编码站点的风险（第65页的图2.25）。用户可以循环浏览风险指标列表，以轻松在地理上查看所有变量的风险严重程度。下面，显示了总体风险指标的严重程度。对于美国，无法辨别明显模式，尽管欧洲东部站点往往总体风险较高。中国的站点绩效似乎不一致，而日本似乎总体表现良好。选项卡上的本地数据筛选器使得可以缩小到满足重要条件的观测值，例如属于特定监视器集合的站点。此外，如果该国境内至少有一个临床站点，则可用以下国家的地图：加拿大、中国、法国、德国、英国、意大利、日本、西班牙和美国（第66页的图2.26）。国家地图可用于区分彼此靠近的站点。

### Figure 2.25 Site Locations Colored by Severity of Overall Risk Indicator

### 图 2.25 按总体风险指标严重程度着色的站点位置

![](img/18ac11667c06ef28be00500e68b70893_76_0.png)

### Figure 2.26 Site Locations in the United States Colored by Severity of Overall Risk Indicator

### 图 2.26 按总体风险指标严重程度着色的美国站点位置

![](img/18ac11667c06ef28be00500e68b70893_77_0.png)

### 2.4.2 Country-Level Risk

### 2.4.2 国家级风险

先前关于站点级风险指标的大部分讨论也适用于在此处汇总到国家级别的风险。为什么要费心在国家级别汇总风险呢？原因之一是，每个国家都有自己的一套规则、法规和标准需要遵循，这些可能会影响受试者的安全或从临床站点收集的数据质量。即使是欧盟成员国并受欧洲药品管理局监管的国家，在其监管实践中也存在细微差别。因此，评估每个国家站点的绩效是个好主意。此外，这种国家级评估可能表明，特定国家内的所有站点都将从干预中受益，而不仅仅是一两个接近严重风险的站点。在国家级别汇总数据还有助于解释随机受试者数量较少的站点。这些站点的结果可能变化极大，由于研究中的患者数量较少，汇总值可能显得极端。在国家级别汇总可能有助于赞助商最终决定对随机患者数量较少的站点进行干预。

### Figure 2.27 Country-Level Risk Indicator Data Table

### 图 2.27 国家级风险指标数据表

| # | SAC Code | Country | Overall Risk Indicator | Overall Risk Adverse Events | Overall Risk Enrollment | Overall Risk Query Response Time | Overall Risk Indicator Manually Entered | Total Sites | Total Subjects | Randomized | Screen Failure | Percent Screen Fail of Total Subjects |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| * | 1 | CAN | 0.283 | 0.488 | 0.967 | 0.897 | 0.020 | 5 | 221 | 221 | 1 | 0.5 |
| * | 2 | DEU | 0.307 | 0.415 | 0.183 | 0.000 | 0.376 | 3 | 33 | 33 | 0 | 0.0 |
| * | 4 | DEU | 0.360 | 0.213 | 0.724 | 0.000 | 0.491 | 2 | 24 | 24 | 0 | 0.0 |
| * | 5 | FRA | 0.407 | 0.323 | 0.948 | 0.000 | 0.491 | 2 | 44 | 44 | 0 | 0.0 |
| * | 6 | FRA | 0.317 | 0.439 | 0.045 | 0.000 | 0.412 | 2 | 44 | 44 | 0 | 0.0 |
| * | 7 | GBR | 0.315 | 0.112 | 0.960 | 0.332 | 0.457 | 3 | 81 | 81 | 0 | 0.0 |
| * | 8 | ITA | 0.348 | 0.240 | 0.701 | 0.000 | 0.345 | 1 | 33 | 33 | 0 | 0.0 |
| * | 9 | JPN | 0.628 | 1.421 | 0.715 | 0.463 | 0.290 | 2 | 43 | 43 | 1 | 2.3 |
| * | 10 | USA | 0.073 | 0.100 | 0.022 | 0.068 | 0.460 | 18 | 403 | 403 | 0 | 0.0 |

国家级风险指标数据表（第67页的图2.27）提供了与站点级表类似的汇总，但此处每一行代表一个有一个或多个站点活跃的唯一国家（此处为10个）。通常，变量的数值会在国家内的所有站点之间求和以获得适当的总计。然后计算每个随机受试者或患者周的适当平均值。此规则的两个例外是查询响应时间和CRF录入响应时间；国家内所有站点的平均值用作国家级估计。风险严重程度是通过应用与站点级表中从对话框中选择的风险阈值数据集所使用的相同规则来确定的。当然，规则的应用略有不同，因为站点级别数值的均值、中位数和标准差用于确定单个指标的严重程度，以及任何总体指标的严重程度。国家级分布选项卡提供了一组类似的直方图，以便审查风险指标的分布、分位数和汇总统计信息。当将添加注释和查看注释下钻应用于来自此数据表的观测值或从分布或地图中选择的值时，国家级注释将保存到注释数据库中。

站点级和国家级汇总之间最显著的差异涉及地理地图（第68页的图2.28）。此处仅提供一张全球地图，整个国家根据风险指标下钻中选定的变量的风险严重程度进行着色。根据下面显示的总体风险指标地图，我们可能得出结论：意大利和日本具有严重的总体风险，而德国显示中等风险。但是，在不考虑站点级分析的情况下审查国家级分析可能会极具误导性。如果我们将第55页的图2.15和第65页的图2.25的结果与第67页的图2.27和第68页的图2.28进行比较，似乎会出现非常不寻常的结果。日本站点单独考虑时总体风险较轻，但合并后却是严重风险！这是怎么回事？与单个日本站点的数值相比，日本的总体风险指标大致在同一水平。如果你检查其他具有严重总体风险的站点，你会注意到其中大量中心位于美国。但是，当美国站点合并为一个单元时，这些站点的极端性被风险较轻的站点所掩盖。单独分析站点时未显得极端的日本风险现在显得极端了。考虑到这些站点各有20名随机受试者且站点级风险较轻，我会将这种国家级风险解释为异常值。通常，除非站点本身入组人数特别少，否则我会倾向于站点结果。无论如何，站点级和国家级之间的任何不一致



应当理解这些结果。考虑到各个站点的表现，意大利的严重程度是合理的。一旦你熟悉了第 3.2 节作为练习，请重新分析 **尼卡地平** 数据，将当前使用中位数的所有风险指标改为围绕均值进行居中，然后看看日本的这个异常结果是否会重复。

### 图 2.28 按总体风险指标严重程度着色的国家

![](img/18ac11667c06ef28be00500e68b70893_79_0.png)

由于国家级地图和分布与 **国家级风险指标** 数据表相关联，从数据表中选择行将突出显示图表中的观测值，反之亦然。使用 **使用风险指标选择行** 下钻所做的风险严重程度选择也会选择符合所选标准的国家级数据表中的行。另一个下钻 **使用国家选择站点** 是用户轻松识别从国家级结果选项卡中所做的任何国家选择的站点的一种方式。例如，假设我在 **国家级分布** 选项卡的 **总体风险指标** 直方图中突出显示异常值（意大利）。如果我单击 **使用国家选择站点**，则站点级表中将选择意大利站点。从此，我可以单击 **显示受试者** 来审查这些站点的患者。另一个示例，单击 **使用风险指标选择行** 以选择 **总体风险指标** 严重风险的站点和国家。这会用红色标记突出显示两个表中的所有行。现在，如果我单击 **使用国家选择站点**，站点选择将更新为选择 **总体风险指标** 严重风险国家的所有站点。对于 **尼卡地平**，这将选择意大利和日本的所有站点。

### 图 2.29 总体风险严重站点的受试者数据表

### 2.4.3 受试者级风险

在 JMP Clinical 中执行 RBM 分析和审查的好处是可以通过研究数据库轻松访问受试者级数据。RBM 下钻允许分析人员轻松选择“有趣”的站点，或来自“有趣”国家的站点；这些选择可以通过单击显示受试者下钻来识别和显示这些研究中心的受试者。例如，使用“使用风险指标选择行”来选择总体风险指标严重风险的行。现在单击显示受试者以打开这九个临床站点中 89 名研究参与者的数据表（第 69 页的图 2.29）。该数据表包含在受试者级别从研究数据库派生的风险指标。可以审查此表以识别站点级别报告中符合标准的特定受试者（例如，哪些受试者死亡或退出了研究）。可以使用数据筛选器（行 > 数据筛选器）来帮助突出显示感兴趣的观测值。对于选定的行，分析人员可以通过使用患者档案（第 70 页的图 2.30）生成图形和表格式患者概况来进一步探索受试者，以在单个选项卡中汇总受试者的全部数据，或者通过使用不良事件叙述生成其不良事件的书面摘要。

### 图 2.30 患者档案

![](img/18ac11667c06ef28be00500e68b70893_81_0.png)

此外，可以使用创建受试者筛选器生成受试者筛选器，以通过在报告对话框的筛选器选项卡上选择受试者筛选器，将其他 JMP Clinical 报告中执行的分析子集化为当前选定的受试者集。例如，使用 Ctrl+A 选择所有 89 名患者。单击创建受试者筛选器并将筛选器命名为“来自严重站点的受试者”（第 71 页的图 2.31）。转到临床入门，然后进入事件 > 不良事件 > 不良事件分布，并在筛选器选项卡上选择此新创建的受试者（第 71 页的图 2.32）。还在常规选项卡上选择“按受试者计算事件多次发生”选项，以显示这些患者的所有不良事件。运行分析以获得（第 72 页的图 2.33）中显示的输出。此图形摘要允许您审查来自已识别总体风险严重站点的个人的个别不良事件。

### 图 2.31 来自高风险站点的患者受试者筛选器

![](img/18ac11667c06ef28be00500e68b70893_82_0.png)

### 图 2.32 AE 分布筛选器选项卡上的受试者筛选器

![](img/18ac11667c06ef28be00500e68b70893_82_1.png)

### 图 2.33 来自高风险站点的患者不良事件摘要

显示的计数表示事件发生的总次数。

### 不良事件计数图

![](img/18ac11667c06ef28be00500e68b70893_83_0.png)

最后，打开编辑检查下钻将打开一份 PDF 文档，汇总从研究数据库定义的受试者级风险指标中的任何不一致之处。对于尼卡地平试验，报告了以下问题：

- 1. 存在多种情况，受试者发生了致命不良事件，但未标记为因死亡而退出试验。为任何指示受试者是否死亡的变量提供汇总列表。鉴于 CDISC 模型中有多个位置可以报告死亡，应检查这些数据的一致性以及死亡受试者的正确计数。对于 RBM 分析，如果受试者在任何 CRF 来源中报告死亡，则视为已死亡。
- 2. 存在四种情况，受试者同时被识别为已随机化和筛选失败。对于本试验，这是由于第 1.5 节中描述的数据质量问题造成的。
- 3. 这四名同一受试者被列为已随机化，但从未接受过研究药物治疗。虽然这种情况偶尔会发生，但在临床研究报告中识别这些受试者非常重要。

其他编辑检查将查找以下情况：

- 1. 在 EX 域中接受研究治疗但未列为已随机化的受试者。
- 2. 被认为同时完成和退出试验的受试者。
- 3. 缺少知情同意书签署日期的受试者。

第 4 章和第 5 章将介绍受试者级数据的其他分析。要打开所有可用受试者的数据表，请使用 Ctrl-A 轻松选择所有站点，然后单击显示受试者。

## 2.5 最后的想法

本章全面概述了 JMP Clinical 中可用的基本 RBM 功能。就我而言，RBM 是整个临床开发团队都应该熟悉的主题。每个人都（并且应该）对数据质量负责，特别是对研究参与者福祉以及研究结论的完整性和有效性至关重要的数据。通过主动识别重要数据、定期审查这些数据并定义适当的风险管理，可以在试验进行期间识别和纠正重要的安全和质量问题。这种持续审查应最大限度地减少研究团队的任何最后时刻的意外，包括在锁定研究数据库后发现任何不幸的发现。此外，通过制定详细的方案和彻底的标准操作程序，并针对这些数据提供充分的培训，可以从一开始就预防或最大限度地减少安全和质量问题。RBM 不仅可以带来更高效的试验监督，还可以为临床试验赞助商带来可观的节省。理想情况下，这些节省将惠及消费者，并用于开发未满足医疗需求领域的创新疗法。在下一章中，我希望激发分析人员和审查人员的想象力，了解可用的各种其他功能。

## 参考文献

- 1. TransCelerate BioPharma Inc. (2013). 立场文件：基于风险的监测方法。可于以下网址查阅：http://transceleratebiopharmainc.com/.





- 2 Venant D, Doffagne E, Burzykowski T, Beckers F, Tellier Y, Genevois-Marlin E, Becker U, Bee V, Wilson V, Legrand C & Buyse M. (2012). 临床试验中数据质量集中监测的统计方法. Clinical Trials 9: 705–713.

- 3 Eisenstein EL, Lemons PW, Tardif BE, Schulman KA, Jolly MK & Califf RM. (2005). 降低III期心血管临床试验成本. American Heart Journal 149: 482–488.

- 4 Tantsyura V, Grimes I, Mitchel J, Fendt K, Sirichenko S, Waters J, Crowe J & Tardiff B. (2010). 基于风险的源数据核查方法的优缺点. Drug Information Journal 44: 745–756.

- 5 International Conference of Harmonisation. (1996). E6: 优良临床实践指南. 可在以下网址查阅: http://www.ich.org/fileadmin/Public_Web_Site/ICH_Products/Guidelines/Efficacy/E6_R1/Step4/E6_R1__Guideline.pdf

- 6 Funning S, Grahnén A, Eriksson K & Kettis-Lindblad A. (2009). 优良临床实践（GCP）范围内的质量保证：与GCP相关活动的成本是多少？瑞典制药工业协会（LIF）成员调查. The Quality Assurance Journal 12: 3–7.

- 7 Grieve AP. (2012). 基于统计抽样的源数据核查：实施中的问题. Drug Information Journal 46: 368–377.

- 8 US Food & Drug Administration. (2013). 行业指南：临床试验监督——基于风险的监测方法. 可在以下网址查阅: http://www.fda.gov/downloads/Drugs/.../Guidances/UCM269919.pdf.

- 9 Baigent C, Harrell FE, Buyse M, Emberson JR & Altman DG. (2008). 通过数据质量保证和监测方法多样化确保试验有效性. Clinical Trials 5: 49–55.

- 10 Bakobaki JM, Ruchenberger M, Joffe N, McCormack S, Stenning S & Meredith S. (2012). 集中监测技术取代现场监测的潜力：来自国际多中心临床试验的发现. Clinical Trials 9: 257–264.

- 11 Nielsen E, Hyder D & Deng C. (2014). 基于数据的风险源数据核查方法. Therapeutic Innovation and Regulatory Science 48: 173–180.

- 12 European Medicines Agency. (2011). 临床试验中基于风险的质量管理反思文件. 可在以下网址查阅: http://www.ema.europa.eu/docs/en_GB/document_library/Scientific_guideline/2013/11/WC500155491.pdf.

- 13 Medicines and Healthcare Products Regulatory Agency. (2011). 研究药品临床试验管理的风险适应性方法. 可在以下网址查阅: http://www.mhra.gov.uk/home/groups/lt-ctu/documents/websiteresources/con111784.pdf.

- 14 US Food and Drug Administration. (2012). PDUFA再授权绩效目标和程序（2013至2017财政年度）. http://www.fda.gov/downloads/ForIndustry/UserFees/PrescriptionDrugUserFee/UCM270412.pdf.

- 15 US Food and Drug Administration. (2013). 监管提交研究数据标准立场声明. http://www.fda.gov/ForIndustry/DataStandards/StudyDataStandards/ucm368613.htm.

- 16 Zink RC & Mann G. (2012). 关于单一数据标准的重要性. Drug Information Journal 46: 362–367.

# 附录

## RBM 报告演练

由于 RBM 提供了大量报告和分析，并且它们之间相互关联，初次使用 JMP Clinical Starter 可能会让人感到不知所措。此外，软件的运行方式也会因您是在本地工作还是连接到 SAS 元数据服务器以访问研究数据而略有不同。可以使用 **常用实用程序 > 自定义 Clinical Starter** 将 Clinical Starter 菜单简化为仅包含所需的分析。以下是一份简要的演练，可帮助您入门，尤其是如果您是 JMP Clinical 的新用户。

- 1 首先，使用 **从文件夹添加研究** 注册研究。这将使您的研究在 JMP Clinical 启动菜单的“当前研究”下拉列表中，以及报告对话框中的 **研究** 下拉列表中可用。如果以服务器模式使用 JMP Clinical，则其他人可能负责使用 JMP Clinical 注册和更新研究。如果您拥有相应的研究权限，启动 JMP Clinical 时，该研究将在下拉列表中可用。管理研究数据的个人可以使用 **从 CDI 添加研究** 或 **从元数据库添加研究**。研究通常使用最新的数据快照进行注册。

- 2 使用 **更新研究风险数据集** 将外部数据库的数据添加到 **研究风险数据集**。这些数据将被纳入 RBM 分析。此外，还可以在此处添加临床站点的其他地理信息，以便对站点位置进行地理编码。这样，您就可以在地理上查看 **基于风险的监测** 中的风险指标。如果以服务器模式工作，**研究风险数据集** 将在所有有权访问该特定研究的个人之间共享，因此只有一名个人或一组个人应负责维护它。如果没有其他补充数据或对站点位置不感兴趣，可以跳过此步骤。

- 3 如果有兴趣为 RBM 分析定义一组新的风险阈值或推荐操作，可以在 **定义风险阈值数据集** 中执行此操作。如果以服务器模式使用 JMP Clinical，则创建的任何风险阈值数据集都将对所有有权访问服务器的人员开放。此步骤可以最初或全部跳过；RBM 分析可以使用 **默认风险阈值** 数据集。请注意，在更新研究风险数据集中使用添加变量添加的任何变量，在用户定义之前，既不会定义风险阈值，也不会被纳入任何总体风险指标中。

- 4 使用基于风险的监测执行分析和审查，并选择适当的风险阈值数据集。如果以服务器模式工作，使用添加注释所做的任何注释都将对有权访问该研究的任何人开放。RBM 分析可以执行多次，应用不同的风险阈值数据集。

- 5 如果研究数据库有新的数据快照可用，请转到 研究 > 管理研究 > 更新研究数据和元数据，并提供新的 SDTM 和/或 ADaM 文件夹。如果以服务器模式工作，此步骤可能会为您处理。

- 6 如果有新的补充数据可用，请使用更新研究风险数据集添加或更新此数据。如果以服务器模式工作，此步骤可能由另一名个人或一组个人管理。

- 7 每次刷新数据时，请使用基于风险的监测执行分析和审查，并选择适当的风险阈值数据集。

## 伪代码中风险指标和重要术语的定义

JMP Clinical 执行与 RBM 相关的分析所需条件非常少。下面将变量写为 domain.variable.variable 形式，以明确说明。例如，DM 域中的 USUBJID 将写为 DM.USUBJID。当某个术语可适用于多个域时，将使用 “xx” 来表示任何两个字母的域代码。为了向 CDISC 标准的新用户展示灵活性，JMP Clinical 接受不严格遵循 CDISC 或其接受的受控术语的值。此类偏差未必可被要求使用 CDISC 标准提交数据集的监管机构接受。

JMP Clinical 要求以下数据和域：

- 1 人口学 (DM): 研究站点标识符 (DM.SITEID) 和国家 (DM.COUNTRY);

- 2 结局 (DS): 标准化结局术语 (DS.DSDECOD);

- 3 以下任一项，用于计算患者入组周数 (PatientWeeks):
  - a 受试者访视 (SV): 访视开始日期/时间 (SV.SVSTDTC) 和（如果可用）访视结束日期/时间 (SV.SVENDTC)，或
  - b 一个或多个发现域，例如生命体征 (VS)、EG（心电图测试结果）或 LB（实验室测试结果）：测量日期/时间 (xx.xxDTC).

虽然不是必需的，但暴露 (EX) 域可用于确定受试者是否接受了研究治疗。

如果可用，将使用以下域的数据生成其他风险指标：



- 不良事件 (AE)
- 方案偏离 (DV)
- 未符合入选/排除标准 (IE).

以下是 JMP Clinical 定义进行分析所需各种术语的重要详细信息。

- 如果来自 DS 的至少有一条记录且 index(upcase(DS.DSDECOD),"RANDOMIZED") 为真，则将受试者视为已随机化（RANDOMIZED）。

- 根据可用信息，受试者被视为筛选失败（SCREEN FAILURES）如果
  - a upcase(DM.ARM) 或 upcase(DM.ACTARM) = "SCREEN FAILURE"，或
  - b upcase(DS.EPOCH) = "SCREENING" 且 upcase(DS.DSCAT) = "DISPOSITION EVENT" 且 upcase(DS.DSDECOD) = "^ COMPLETED"，或
  - c upcase(DS.EPOCH) = "SCREENING" 且 upcase(DS.DSDECOD) ^= "COMPLETED"，或
  - d 根据 (1) 受试者未随机化。

- 要确定受试者是否完成了试验，可以在对话框中提供一个 SAS WHERE 语句以选取适当的 DS 记录（该语句还应选取指示受试者是否被标记为 DISCONTINUED 或 WITHDRAWN 的记录）。如果提供了此 where 语句且 upcase(DS.DSDECOD) = "COMPLETED"，则将受试者视为已完成试验。否则，基于可用变量，如果满足以下条件，则将受试者视为已完成试验：
  - a upcase(DS.EPOCH) = "TREATMENT" 且 upcase(DS.DSCAT) = "DISPOSITION EVENT" 且 upcase(DS.DSDECOD) = "COMPLETED"，或
  - b upcase(DS.EPOCH) = "TREATMENT" 且 upcase(DS.DSDECOD) = "COMPLETED"，或
  - c upcase(DS.DSCAT) = "DISPOSITION EVENT" 且 upcase(DS.DSDECOD) = "COMPLETED"。

- 同样，如果提供了此 where 语句且 upcase(DS.DSDECOD) ^= "COMPLETED"，则将受试者视为已中止（DISCONTINUED）或退出（WITHDRAWN）。否则，基于可用变量，如果满足以下条件，则将受试者视为已中止试验：
  - a upcase(DS.EPOCH) = "TREATMENT" 且 upcase(DS.DSCAT) = "DISPOSITION EVENT" 且 upcase(DS.DSDECOD) ^= "COMPLETED"，或
  - b upcase(DS.EPOCH) = "TREATMENT" 且 upcase(DS.DSDECOD) ^= "COMPLETED"，或
  - c upcase(DS.DSCAT) = "DISPOSITION EVENT" 且 upcase(DS.DSDECOD) ^= "COMPLETED"

- 已随机化但既未完成也未中止试验的受试者被视为进行中（ONGOING）。

- 根据可用信息，受试者被视为已接受治疗（TREATED）如果
  - a 首次研究治疗日期/时间（DM.RFXSTDTC）非空，或
  - b EX 域中有该受试者的记录，或
  - c upcase(DM.ACTARM) 不在 ("SCREEN FAILURE","NOT TREATED","NOT ASSIGNED") 中，或
  - d upcase(DM.ARM) 不在 ("SCREEN FAILURE","NOT TREATED","NOT ASSIGNED") 中，或
  - e 根据 (1) 受试者已随机化。

- 如果 upcase(AE.AESER) 在 ("Y","YES") 中，则不良事件将被视为严重不良事件（SAE）。

- 如果 upcase(AE.AEOUT) 在 ("FATAL","DEATH") 中或 upcase(AESDTH) 在 ("Y","YES") 中，则 AE 将被视为致死性不良事件。

- 如果知情同意日期/时间（DM.RFICDTC）非空，则将受试者视为已签署知情同意书。

- 如果满足以下条件，则将受试者视为已死亡：
  - a 死亡日期/时间（DM.DTHDTC）非空，或
  - b upcase(DM.DTHFL) 在 ("Y", "YES") 中，或
  - c 受试者经历了致死性 AE（如第 8 条定义），或
  - d 受试者中止试验且 upcase(DS.DSDECOD) 在 ("DEATH","DIED","DEAD") 中。

- 受试者中止或退出将按各种中止原因分类：
  - a 如果 upcase(DS.DSDECOD) 在 ("DEATH","DIED","DEAD") 中，则将受试者视为因死亡而中止，或
  - b 如果 upcase(DS.DSDECOD) 在 ("LOST TO FOLLOW-UP","LOST TO FOLLOWUP","LOST TO FOLLOW UP","LT FU") 中，则将受试者视为失访，或
  - c 如果 upcase(DS.DSDECOD) 在 ("ADVERSE EVENT","AE") 中，则将受试者视为因不良事件而中止，或
  - d 如果 upcase(DS.DSDECOD) 在 ("WITHDRAWAL BY SUBJECT","SUBJECT WITHDRAWAL","WITHDRAW CONSENT","SUBJECT WITHDREW CONSENT") 中，则将受试者视为退出研究，或
  - e 将受试者视为其他原因中止。

# 3. 基于风险的监测：自定义审查体验

- 3.1 简介 .................................................... 79
- 3.2 定义备选风险阈值和操作 ............ 80
- 3.2.1 个体和总体风险指标的阈值 .... 80
- 3.2.2 用户添加的风险指标的阈值 ................ 87
- 3.2.3 总体风险指标的权重 ........................ 89
- 3.2.4 定义升高风险的操作 ......................... 93
- 3.3 执行其他统计和图形分析 ... 95
- 3.3.1 统计分析 ........................................... 95
- 3.3.2 图形 ........................................................ 103
- 3.4 创建 JMP 脚本和加载项 ............................. 108
- 3.4.1 新的中止变量和风险阈值 ...... 108
- 3.4.2 新的不良事件变量和图形 ................ 114
- 3.4.3 监查员层面的分析 ............................. 120
- 3.5 结语 .................................................... 124
- 参考文献 ............................................................ 124

## 3.1 简介

在第 2 章中，我介绍了 JMP Clinical 的基础 RBM 分析和审查功能，使用了默认风险阈值数据集。此外，我描述了 JMP Clinical 如何利用研究数据库中的可用数据来定义 RBM 的风险指标，并总结了用户如何使用来自 DBMS、程序或电子表格的其他信息来补充这些数据。在本章中，我将描述一些更高级的主题。在“3.2 定义备选风险阈值和操作”（第 80 页）中，我们将花些时间了解表 2.5 中描述的默认风险阈值是如何在 **默认风险阈值** 数据集内供分析程序使用的。接下来，我们将研究总体风险指标是如何从个体风险指标中组合而成。在这两种情况下，提供的示例应使您能够修改和定义新的风险阈值，以以最适合您的临床试验的方式定制分析。在“3.3 执行其他统计和图形分析”（第 95 页）和“3.4 创建 JMP 脚本和加载项”（第 108 页）中，我将说明分析师如何轻松自定义其审查体验以生成其他统计和图形分析，并通过使用 JMP 脚本和加载项分别从 RBM 站点或国家级别数据表中定义新的风险指标。

## 3.2 定义备选风险阈值和操作

### 3.2.1 个体和总体风险指标的阈值

JMP Clinical 随附一个预定义的风险阈值集，包含在 **默认风险阈值** 数据集中。可以通过在 **基于风险的监测** 或 **定义风险阈值数据集** 报告中选择 **默认风险阈值** 来应用或选择此阈值集。默认阈值部分基于 TransCelerate BioPharma 立场文件第 8.1.4 节的建议，旨在说明用户可用的阈值定义的灵活性 [1]。**默认风险阈值** 数据集有两个用途。首先，它让用户有机会快速开始分析数据。其次，它通过作为初始模板，并通过将数据集与第 2.2.3 节中描述的示例进行比较来指导如何开发风险阈值，从而帮助用户开发自己的风险阈值数据集。虽然 **默认风险阈值** 数据集对于入门非常有用，但不一定适用于所有情况。例如，基于试验人群，某些研究（例如，儿科研究）可能需要更严格的风险阈值，以提醒赞助商注意研究站点之间安全性的任何重要差异。此外，具有一项或多项调整的试验可能对某些质量指标有更严格的标准，以确保用于研究修改的数据尽可能无误。即使在同一试验过程中，某些变量的风险也可能因临床站点对重要程序的熟悉程度，或发现方案的某些部分可能被误解而发生变化，从而需要额外培训。

“定义风险阈值数据集”功能允许用户选择一个风险阈值数据集，作为为 RBM 分析和审查创建新阈值集的起始模板。该报告打开所选的风险阈值数据集，允许用户更改中度或严重风险（分别为黄色或红色）的阈值，以及用于将个体变量合并为总体风险指标的权重（第 81 页的图 3.1）。同一组风险阈值应用于站点和国家级别风险指标数据表的值。风险



可按需为任意多个或少量指标指定阈值，并且可以为当前研究中不可用的变量指定阈值。在这些情况下，阈值将被简单地忽略。预计“中心黄色百分比”、“中心红色百分比”、“黄色幅度”、“红色幅度”以及“整体风险指标权重”要么缺失，要么 ≥ 0。中心黄色百分比和中心红色百分比变量通过考虑与中心值的距离来确定风险，而幅度则表示生成信号所需的最小有意义值。中心标志定义了测量风险所围绕的值，可以是所有站点或国家（取决于分析）的均值或中位数，也可以是用户在中心值中设置的固定值。风险信号方向指定是否仅考虑超过中心标志的情况为风险（U 表示上方）、仅低于中心标志的情况为风险（L 表示下方），或者风险在两个（B）方向上都进行测量。

## 图 3.1 定义风险阈值数据集

| # | 变量 | 标签 | 类别 | 中心黄色百分比 | 黄色幅度 | 中心红色百分比 | 红色幅度 | 整体风险指标权重 | 中心标志 | 中心值 | 风险信号方向 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | TOTAL | 受试者总数 | 入组 | . | . | . | . | . | . | . | . |
| 2 | RAND | 随机化 | 入组 | . | . | . | . | . | . | . | . |
| 3 | 3.FINAL | 研究结束时的患者状态 | 入组 | . | . | . | . | . | . | . | . |
| 4 | 7.CRFTPRAL | 筛选失败占受试者总数的百分比 | 入组 | 5 | 0 | 35 | . | 1 | 中位数 | -1 | 0 |
| 5 | 8.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 6 | 9.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 7 | 10.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 8 | 11.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 9 | 12.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 10 | 13.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 11 | 14.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 12 | 15.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 13 | 16.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 14 | 17.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 15 | 18.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 16 | 19.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 17 | 20.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 18 | 21.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 19 | 22.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 20 | 23.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 21 | 24.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 22 | 25.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 23 | 26.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 24 | 27.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 25 | 28.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 26 | 29.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 27 | 30.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 28 | 31.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 29 | 32.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 30 | 33.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 31 | 34.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 32 | 35.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 33 | 36.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 34 | 37.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 35 | 38.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 36 | 39.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 37 | 40.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 38 | 41.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 39 | 42.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 40 | 43.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 41 | 44.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 42 | 45.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 43 | 46.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 44 | 47.TREATED | 研究中接受治疗的患者 | 入组 | . | . | . | . | . | . | . | . |
| 45 | PVALWEEK | 每周平均 p 值 | 不良事件 | 5 | 0 | 35 | . | 1 | 中位数 | -1 | 0 |
| 46 | PVALWEEK | 每周平均 p 值 | 不良事件 | 5 | 0 | 35 | . | 1 | 中位数 | -1 | 0 |
| 47 | PVALWEEK | 每周平均 p 值 | 不良事件 | 5 | 0 | 35 | . | 1 | 中位数 | -1 | 0 |

风险阈值对单个指标的作用与对整体指标相同。一般而言，对于第 j 个站点或国家以及第 j 个风险指标：

- 1 中度风险（黄色）发生在中心黄色百分比 < 100 × c_ij / μ_j ≤ 中心红色百分比，且 x_ij ≥ 黄色幅度时；以及
- 2 严重风险（红色）发生在 100 × c_ij / μ_j > 中心红色百分比，且 x_ij ≥ 红色幅度时，

其中 \(\mu_j\) 是均值、中位数或用户提供的中心值，\(x_{ij}\) 是第 \(i\) 个站点或国家和第 \(j\) 个风险指标的值。\(c_{ij}\) 的值分别为 \(|x_{ij} - \mu_j|\)、\((x_{ij} - \mu_j)\) 和 \(-(x_{ij} - \mu_j)\)，对应风险信号方向为 B、U 和 L。可以同时指定黄色和红色风险阈值，也可以只指定一个或不指定任何风险阈值。当仅指定中度阈值时，风险阈值数据集中的中心红色百分比留空，因此中度风险被视为 \(100 \times c_{ij} / \mu_j >\) 中心黄色百分比。在值不符合中度或严重风险标准的情况下，风险被视为轻微（绿色）。请注意，对于使用上述标准定义的风险阈值，在均值、中位数或中心值计算为零或设置为零的情况下，不会确定阈值颜色。

例如，根据第 44 页表 2.5，随机化受试者停药百分比的中度风险定义为比所有站点中位数多或少超过 15% 且不超过 30%，且观察到的停药百分比至少为 3；严重风险定义为比所有站点中位数多或少超过 30%，且观察到的停药百分比至少为 3。请将此与第 82 页图 3.2 中数据表的条目进行比较。在此，所有站点或国家的中位停药百分比用作基准，以比较单个值。此外，由于我有兴趣将中位数上方和下方的极端值视为风险，因此风险信号方向指定为 B。还有一个额外的注意事项：值必须至少为 3，我才能将风险升级为中度或严重。换句话说，站点（或国家）中必须至少有 3% 的受试者停药，并且相对于中位数被视为“极端”，才能升级风险。如果我只关心停药过多的站点，我会将风险信号方向更改为 U。或者，如果我预计停药情况极为罕见，我可以选择从固定中心值 0 开始测量风险。或者，对于不太可能频繁发生的结局，仅根据幅度定义风险阈值可能更合适；请参见关于缺失知情同意的后续示例。

## 图 3.2 随机化受试者停药百分比的风险阈值

| 标签 | 类别 | 中心黄色百分比 | 黄色幅度 | 中心红色百分比 | 红色幅度 | 整体风险指标权重 | 中心标志 | 中心值 | 风险信号方向 |
|---|---|---|---|---|---|---|---|---|---|
| 随机化受试者停药百分比 | 处置 | 15 | 3 | 30 | 3 | 1 | 中位数 | | B |

风险阈值还可以仅根据观察到的值来定义。在这种情况下，

- 1 中度风险（黄色）发生在黄色幅度 ≤ c_ij < 红色幅度时；或
- 2 严重风险（红色）发生在 c_ij ≥ 红色幅度时，

其中 \(c_{ij}\) 的定义与上述相同。在此，可以同时指定、只指定一个或不指定任何风险阈值。当仅指定中度阈值时，风险阈值数据集中的红色幅度留空，因此中度风险为 \(c_{ij} \ge\) 黄色幅度。在不适用中度或严重风险的情况下，风险被视为轻微（绿色）。





再次考虑第 44 页的表 2.5。Observed Minus Expected Randomized 的中度风险定义为：使用 Expected Randomized（基于所有站点或国家的平均表现）时，预期入组中位数以下的受试者数为 ≥5 且 <10 名；严重风险定义为预期入组中位数以下 ≥10 名受试者。将此与第 83 页图 3.3 中数据表的条目进行比较。这里，我们只关注表现不佳的站点，因此风险信号方向等于 L。不过，将此值更改为 B 以检查表现极度过好的站点（或国家）可能会引起兴趣；这可能表明在评估临床试验的入选标准时存在宽松。请注意，整体风险指标的权重缺失。虽然零是首选值，但其解释如下：虽然我选择为这个单独变量计算风险，但我不希望将其包含在任何整体风险指标中。

### 图 3.3 Observed Minus Expected Randomized 的风险阈值

| 标签 | 类别 | 黄色中心百分比 | 黄色幅度 | 红色中心百分比 | 红色幅度 | 整体风险指标的权重 | 中心标志 | 中心值 | 风险信号方向 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Observed Minus Expected Randomized | 入组 | 5 | | 10 | | 10 | 固定 | | |

作为最后一个示例，Missing Informed Consent 仅定义了严重风险类别。如果存在单个缺失的知情同意书，则该站点或国家会被标记为严重风险（图 3.4，第 83 页）。一般来说，获得患者同意是执行任何研究程序之前的第一步；未能获得书面同意是对 GCP 的严重违反。在这里，中心标志设置为固定，中心值为 0，以指示我希望从 0 而非均值或中位数（这会在一定程度上降低风险）计算风险贡献，因为我的预期是该事件在研究中绝不应发生。固定中心值（例如 0）也可应用于其他变量，如查询或方案偏离。在这种情况下，我会将这些事件的任何发生视为增加特定站点或国家的风险。然而，一般来说，查询和偏离是预期会发生的，因此从某个总体平均值（均值或中位数）衡量风险可能就足够了。但是，如果存在某个目标值，例如每名随机受试者 5 个查询（Average Queries per Randomized Subject），最好将其设置为衡量风险的基准，此时中心标志设置为固定，中心值为 5。

### 图 3.4 Missing Informed Consent 的风险阈值

| 标签 | 类别 | 黄色中心百分比 | 黄色幅度 | 红色中心百分比 | 红色幅度 | 整体风险指标的权重 | 中心标志 | 中心值 | 风险信号方向 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Missing Informed Consent | 入组 | | | | | | 固定 | 5 | |

定义风险阈值数据集报告有两个可用的下钻项。第一个，保存风险阈值数据集，允许用户将任何修改保存到新的风险阈值数据集，或更新先前定义的数据集中的更改（图 3.5，第 84 页）。

### 图 3.5 保存风险阈值数据集下钻

![](img/18ac11667c06ef28be00500e68b70893_95_0.png)

请注意，无法覆盖默认风险阈值数据集。第二个下钻项，检查风险阈值数据集，通过简短的 SAS 程序生成 PDF 报告，以确保输入到数据表中的值定义得当。执行的编辑检查包括：

- 1 黄色和红色幅度（如已定义）应 ≥ 0。如果出现负值，则在分析中使用其绝对值。
- 2 黄色和红色中心百分比（如已定义）应 ≥ 0。如果出现负值，则在分析中使用其绝对值。
- 3 黄色中心百分比必须小于红色中心百分比。
- 4 检查整体风险指标的缺失权重。如果定义了风险阈值，则这些值在留空时假设为 0。
- 5 检查中心标志和风险信号方向是否包含适当值。如果指定了中心标志而中心值缺失，则后者在分析中假设为 0。

打开默认风险阈值数据集的 PDF 报告显示，针对具有定义标准的风险指标（Observed Minus Expected Randomized 和 Observed Minus Target Randomized），有两个权重留空。分析程序将假设这些值为 0。此外，相同变量未指定中心标志；分析程序将假设缺失值为中位数。任何风险阈值数据集中的值都可以修改，直到 PDF 报告中不再显示警告。否则，如果用户对分析所做的假设感到满意，可以保持数据集原样。

第 85 页的表 3.1 描述了风险阈值数据集的内容。

### 表 3.1 风险阈值数据集的内容

| 变量 | 详细信息 |
|---|---|
| 变量 | SAS 程序中使用的变量名。用于合并风险阈值。仅对希望修改底层 SAS 程序的个人有意义。这包括来自 **更新研究风险数据集** 的任何用户添加变量。每个添加的变量都会添加一个 USERARX、一个按随机受试者数量平均的 AVUSERARx，以及一个按 PatientWeeks 数量平均的 PWUSERARx。 |
| 标签 | SAS 变量的标签，以及 JMP 输出中显示的值。您可以在 JMP 数据表中使用 **查看 > SAS 名称** 或 **查看 > SAS 标签** 在名称和标签之间切换。来自 **更新研究风险数据集** 的用户添加变量提供的标签将包括 USERARX 的用户添加文本、AVUSERARx 的用户添加文本“每名随机受试者”以及 PWUSERARx 的用户添加文本“每个 PatientWeek”。 |
| 类别 | **基于风险的监测** 中变量的分组类别，此列确定哪些变量被分组用于整体风险指标 OVERALLA、OVERALLD、OVERALLL 和 OVERALLM。请注意，来自 **更新研究风险数据集** 的所有数据均分类为“手动输入”。 |
| 黄色中心百分比 | 分别确定绿色和黄色的上下阈值。这是中心值以上或以下的百分比。仅接受 ≥ 0 的值。 |
| 黄色幅度 | 观察值的幅度必须至少达到黄色阈值。仅接受 ≥ 0 的值。 |
| 红色中心百分比 | 分别确定黄色和红色的上下阈值。这是中心值以上或以下的百分比。仅接受 ≥ 0 的值。 |
| 红色幅度 | 观察值的幅度必须至少达到红色阈值。仅接受 ≥ 0 的值。 |
| 整体风险指标的权重 | 权重 > 0 表示风险指标将对整体风险指标及其相应子组做出贡献。仅接受 ≥ 0 的值。默认情况下，所有权重均为 1，表示每个变量对每个整体风险指标的贡献相等。权重对整体指标无意义，可以留空。 |
| 中心标志 | 使用黄色中心百分比和红色中心百分比衡量风险的基准值。适当值为均值或中位数，即所有临床站点或国家的汇总值。“固定”表示固定值，该值在中心值中提供。 |
| 中心值 | 当中心标志 = 固定时，衡量风险的基准值。 |
| 风险信号方向 | 适当值为 L（较低）、U（较高）和 B（两者）。U 仅衡量超出部分的风险，L 仅衡量短缺或未报告的风险。B 双向计算风险。 |
| 黄色推荐操作 | 这是应对中度风险的建议操作。可从基于风险的监测中的报告操作下钻项获取。 |
| 红色推荐操作 | 这是应对严重风险的建议操作。可从基于风险的监测中的报告操作下钻项获取。 |





| 变量 | 详细信息 |
|---|---|
| 注释 | 用于提供有关特定阈值的注释的空间。对分析无影响。 |

### 3.2.2 用户添加的风险指标的阈值

在 2.2.1.2 节中，我们使用“更新研究风险数据集”将新变量 Computed Eligibility Violations 添加到了研究风险数据集中。事实上，Computed Eligibility Violations 已被添加到用户定义变量的数据库中，这些变量将添加到添加到 JMP Clinical 中的每个新研究的研究风险数据集中，以用于基于风险的监测（RBM）分析和审查。如您可能在“2.4 审查风险指标”（第 53 页）中注意到的那样，未对 Computed Eligibility Violations、Computed Eligibility Violations per Randomized Subject 或 Computed Eligibility Violations per PatientWeek 应用任何风险阈值，因为这些变量的单元格均未着绿色、黄色或红色，以指示单个站点或国家的风险级别。这是因为默认风险阈值数据集最初不包含这些新定义风险指标的行，意味着未定义任何风险阈值。为确保这些新添加的风险指标在基于风险的监测中具有用于识别安全或质量信号的定义阈值，用户必须首先运行 Define Study Risk Data Set 以将新的风险指标行添加到数据表中。

例如，如果您运行 Define Study Risk Data Set 并选择 Default Risk Threshold 作为风险阈值数据集（最初，这将是您唯一的选择），将显示一个数据表，其中包含对应于 Computed Eligibility Violations 的新行，位于总体风险指标行下方（图 3.6，第 87 页）。这些行的所有变量均为缺失（空白）。此时单击 Save Risk Threshold Data Set 并提供一个名称（例如，New Default）将把变量添加到新的风险阈值数据集中，该数据集可在对话框的下拉菜单中选择，但因为 Computed Eligibility Violations 变量缺少阈值，它们仍不会被评估风险，也不会添加到任何总体风险指标中。

![](img/18ac11667c06ef28be00500e68b70893_98_0.png)

| 标签 | 类别 | 中心黄色百分比 | 黄色幅度 | 中心红色百分比 | 红色幅度 | 总体风险指标权重 | 中心标志 | 中心值 | 风险信号方向 |
|---|---|---|---|---|---|---|---|---|---|
| Computed Eligibility Violations | 手动输入 | . | . | . | . | . | . | . | . |
| Computed Eligibility Violations per Randomized Subject | 手动输入 | . | . | . | . | . | . | . | . |
| Computed Eligibility Violations per PatientWeek | 手动输入 | . | . | . | . | . | . | . | . |

我们可以添加任何选择的风险限制，但为了简化操作，可以将 Computed Deviations、Computed Deviations per Randomized Subject 和 Computed Deviations per PatientWeek 的值复制并粘贴到 Computed Eligibility Violations 行中（图 3.7，第 88 页）。单击 Save Risk Threshold Data Set。基于这些定义，未对 Computed Eligibility Violations 应用任何阈值，而 Computed Eligibility Violations per PatientWeek 将被纳入总体风险指标和总体风险指标（手动输入）中，而 Computed Eligibility Violations per Randomized Subject 则不会。

### 图 3.7 计算资格违规指标的风险阈值

| 标签 | 类别 | 中心黄色百分比 | 黄色幅度 | 中心红色百分比 | 红色幅度 | 总体风险指标权重 | 中心标志 | 中心值 | 风险信号方向 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Computed Eligibility Violations per Randomized Subject | 手动输入 | 5 | 0 | 15 | 0 | 0 | 中位数 | • | U |
| Computed Eligibility Violations per PatientWeek | 手动输入 | 5 | 0 | 15 | 0 | 1 | 中位数 | • | U |

选择“新默认”作为风险阈值数据集运行基于风险的监测将在分析中生成以下更新列（图 3.8，第 89 页，使用“列” > “重新排序列”）。与图 2.15 相比，在考虑 Computed Eligibility Violations per PatientWeek 时，您会看到两个总体风险指标中略有差异。

### 图 3.8 新风险阈值和修改后的总体风险指标

| | 研究站点标识符 | 国家 | 总体风险指标 | 总体风险指标（手动输入） | 计算的资格违规 | 每受试者随机化的计算资格违规 | 每患者周的计算资格违规 |
|---|---|---|---|---|---|---|---|
| 1 01 | USA | 0.478 | 0.517 | 13 | 0.25 | 0.15 |
| 2 02 | USA | 0.237 | 0.041 | 15 | 0.47 | 0.26 |
| 3 03 | USA | 0.117 | 0.059 | 15 | 0.65 | 0.40 |
| 4 04 | FRA | 0.482 | 0.662 | 11 | 0.42 | 0.23 |
| 5 05 | ITA | 1.789 | 1.643 | 14 | 2.80 | 2.13 |
| 6 06 | USA | 1.406 | 1.363 | 12 | 1.71 | 1.11 |
| 7 07 | CHN | 1.407 | 1.733 | 11 | 2.20 | 1.71 |
| 8 08 | GBR | 0.547 | 0.373 | 16 | 0.70 | 0.39 |
| 9 09 | CAN | 0.278 | 0.153 | 17 | 0.43 | 0.29 |
| 10 10 | USA | 0.265 | 0.136 | 12 | 0.41 | 0.42 |
| 11 12 | DEU | 0.452 | 0.267 | 14 | 0.88 | 0.52 |
| 12 14 | CAN | 0.403 | 0.000 | 11 | 0.15 | 0.08 |
| 13 16 | USA | 0.611 | 0.505 | 12 | 0.31 | 0.19 |
| 14 17 | USA | 0.342 | 0.129 | 12 | 0.67 | 0.38 |
| 15 18 | JPN | 0.489 | 0.476 | 16 | 0.73 | 0.42 |
| 16 19 | CAN | 0.784 | 0.790 | 16 | 1.78 | 1.14 |
| 17 20 | FRA | 0.147 | 0.088 | 16 | 0.89 | 0.53 |
| 18 21 | ESP | 0.374 | 0.489 | 13 | 1.30 | 0.67 |
| 19 22 | CAN | 0.469 | 0.326 | 14 | 0.61 | 0.34 |
| 20 23 | USA | 0.160 | 0.161 | 13 | 0.45 | 0.25 |
| 21 24 | CHN | 0.224 | 0.202 | 12 | 0.57 | 0.36 |
| 22 25 | USA | 0.239 | 0.456 | 17 | 1.23 | 0.66 |
| 23 26 | DEU | 0.627 | 0.801 | 13 | 1.63 | 0.92 |
| 24 27 | CHE | 0.186 | 0.171 | 13 | 0.54 | 0.30 |
| 25 28 | CAN | 0.424 | 0.280 | 14 | 0.19 | 0.10 |
| 26 29 | USA | 0.608 | 0.588 | 24 | 2.00 | 1.08 |
| 27 30 | USA | 0.925 | 1.199 | 19 | 3.80 | 2.25 |
| 28 31 | ITA | 2.178 | 2.120 | 13 | 2.60 | 3.03 |
| 29 32 | USA | 0.175 | 0.006 | 15 | 0.33 | 0.19 |
| 30 33 | USA | 0.481 | 0.788 | 14 | 1.56 | 1.04 |
| 31 34 | CHN | 0.649 | 0.632 | 14 | 2.00 | 1.21 |
| 32 35 | USA | 0.371 | 0.529 | 14 | 1.75 | 0.98 |
| 33 36 | USA | 0.709 | 0.743 | 19 | 3.17 | 1.64 |
| 34 37 | ESP | 0.268 | 0.197 | 24 | 1.95 | 1.04 |
| 35 39 | USA | 0.316 | 0.317 | 16 | 0.94 | 0.69 |
| 36 40 | GBR | 0.494 | 0.466 | 10 | 0.26 | 0.15 |
| 37 42 | GBR | 0.266 | 0.382 | 19 | 0.95 | 0.57 |
| 38 44 | USA | 0.302 | 0.223 | 14 | 0.37 | 0.22 |
| 39 45 | JPN | 0.502 | 0.301 | 23 | 1.10 | 0.69 |
| 40 46 | USA | 0.401 | 0.317 | 9 | 0.28 | 0.16 |

### 3.2.3 总体风险指标的权重

在 2.2.2 节中，我介绍了五个总体指标，它们是加权平均值或组合，针对的是至少定义了一个风险阈值的各个风险指标，其中总体风险指标权重 > 0，且指标的标准差 > 0。总体风险指标将所有满足这些条件的变量合并为单一指标，以表示临床站点的总体风险和绩效。但是，如果没有任何指标的总体风险指标权重 > 0，则不会生成相应的总体风险指标。其他四个总体指标——入组指标、处置、不良事件和手动输入——根据风险权重数据集中的类别组合风险指标的子集。默认情况下，类别与基于风险的监测中变量的分组方式相匹配，手动输入应用于“更新研究风险数据集”中的所有用户提供的风险指标。对于给定类别，如果没有任何指标的总体风险指标权重 > 0，则不会提供相应的总体风险指标。

如前所述，总体风险指标权重（$W_j$）可以是缺失值（假设为 0）或 $\ge$ 0。权重是自归一化的，即每个权重除以对特定总体指标有贡献的所有变量的权重之和。每个指标对总体指标的贡献基于其权重、中心值（均值、中位数或用户提供的中心值）、标准差以及风险信号方向。一般而言，第 $i$ 个站点或国家和第 $j$ 个风险指标的总体指标值定义为 $\frac{\sum_j w_j c_{ij}}{\sum_j w_j}$，其中当风险信号方向分别等于 B、U 或 L 时，$c_{ij} = \frac{|x_j - \mu_j|}{\sigma_j}$、$c_{ij} = \frac{\max(0, x_j - \mu_j)}{\sigma_j}$、$c_{ij} = \frac{\max(0, \mu_j - x_j)}{\sigma_j}$。这可以解释为“数值越大，风险越大”。默认情况下，默认风险阈值数据集中所有权重均假设等于 1，这意味着每个变量对每个总体指标的贡献相等。

那么，为什么要更改各个风险指标对总体风险指标的贡献呢？简单来说，并非所有数据都同等重要；或者更确切地说，有些数据比其他数据“更平等”。某些指标相对于其他指标的重要性可能取决于特定的研究设计或临床试验的其他特征。例如，首次人体研究或针对特殊人群（如儿科）的研究可能会更侧重安全性而非质量指标。尽管在大多数临床试验中，对更严重的安全结局赋予更大权重可能是合适的。例如，权重 1、2 和 3 可以分别应用于每患者周的不良事件、每患者周的严重不良事件和每患者周的死亡人数（图 3.9，第 91 页，使用“行” > “移动行”）。另一个示例是，我可以修改手动输入风险指标的权重，使得仅对每患者周的计算偏差和每患者周的计算资格违规在总体风险指标（手动输入）中进行平均。单击“保存风险阈值数据集”并另存为“调整后的总体权重”。

使用“调整后的总体权重”作为风险阈值数据集运行基于风险的监测。将图 3.10（第 92 页）中更新的总体风险指标（不良事件）和总体风险指标（手动输入）与图 2.15 中的内容进行比较。





## 图 3.9 不良事件和手动输入的总体风险指标修正权重

| Variable | Label | Category | Yellow Percent of Center | Yellow Magnitude | Red Percent of Center | Red Magnitude | Risk for Outlier | Weight for Overall Risk Indicator | Center | Center Value | Direction for Risk Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PINDLTH | 每患者/周死亡数 | 不良事件 | 5 | 0 | 10 | 0 | 0 | 2 | 中位数 | + | 0 |
| PMED | 每患者/周不良事件数 | 不良事件 | 5 | 0 | 15 | 0 | 0 | 2 | 中位数 | + | 0 |
| PMEDALL | 每患者/周所有不良事件数 | 不良事件 | 5 | 0 | 15 | 0 | 0 | 2 | 中位数 | + | 0 |
| PMEDNRAB | 每患者/周计算机化资格触发数 | 手动输入 | 5 | 0 | 15 | 0 | 0 | 1 | 中位数 | + | 0 |
| PMEDNRMD | 每患者/周计算机化资格触发数 | 手动输入 | 5 | 0 | 15 | 0 | 0 | 1 | 中位数 | + | 0 |
| PNTOT7D | 每患者/周查询数 | 手动输入 | 5 | 2 | 15 | 2 | 0 | 0 | 中位数 | + | 0 |
| PNTOT7D | 每患者/周查询数 | 手动输入 | 5 | 2 | 15 | 2 | 0 | 0 | 中位数 | + | 0 |
| PNTOT7D | 每患者/周混合错误数 | 手动输入 | 5 | 0 | 15 | 0 | 0 | 0 | 中位数 | + | 0 |
| PNTOT7D | 复制响应时间 | 手动输入 | 5 | 0 | 15 | 0 | 0 | 0 | 中位数 | + | 0 |
| PNTOT7D | 复制响应时间 | 手动输入 | 5 | 0 | 15 | 0 | 0 | 0 | 中位数 | + | 0 |

## 图 3.10 不良事件和手动输入的总体风险指标修正值

| | Study Site Identifier | Country | Overall Risk Indicator Adverse Events | Overall Risk Indicator Manually Entered |
|---|---|---|---|---|
| | 1 01 | USA | 0.295 | 0.000 |
| | 2 02 | USA | 0.478 | 0.000 |
| | 3 03 | USA | 0.175 | 0.129 |
| | 4 04 | FRA | 0.649 | 0.000 |
| | 5 05 | ITA | 1.658 | 2.837 |
| | 6 06 | USA | 2.585 | 1.870 |
| | 7 07 | CHN | 1.302 | 2.051 |
| | 8 08 | GBR | 1.013 | 0.001 |
| | 9 09 | CAN | 0.428 | 0.000 |
| | 10 10 | USA | 0.775 | 0.172 |
| | 11 11 | DEU | 0.965 | 0.039 |
| | 12 12 | CAN | 0.371 | 0.000 |
| | 13 16 | USA | 0.462 | 0.000 |
| | 14 17 | USA | 0.824 | 0.020 |
| | 15 18 | JPN | 0.376 | 0.366 |
| | 16 19 | CAN | 0.218 | 1.037 |
| | 17 20 | FRA | 0.381 | 0.445 |
| | 18 21 | ESP | 0.330 | 0.764 |
| | 19 22 | CAN | 1.320 | 0.000 |
| | 20 23 | USA | 0.166 | 0.000 |
| | 21 24 | CHN | 0.167 | 0.000 |
| | 22 25 | USA | 0.822 | 0.384 |
| | 23 26 | DEU | 0.450 | 0.339 |
| | 24 27 | CHE | 0.141 | 0.000 |
| | 25 28 | CAN | 0.069 | 0.000 |
| | 26 29 | USA | 1.156 | 0.945 |
| | 27 30 | USA | 3.530 | 2.468 |
| | 28 31 | ITA | 2.703 | 2.538 |
| | 29 32 | USA | 0.145 | 0.000 |
| | 30 33 | USA | 0.307 | 0.761 |
| | 31 34 | CHN | 1.132 | 1.003 |
| | 32 35 | USA | 0.112 | 0.385 |
| | 33 36 | USA | 0.588 | 2.166 |
| | 34 37 | ESP | 0.307 | 0.461 |
| | 35 39 | USA | 0.642 | 0.331 |
| | 36 40 | GBR | 0.212 | 0.000 |
| | 37 42 | GBR | 0.049 | 0.075 |
| | 38 44 | USA | 0.130 | 0.000 |
| | 39 45 | JPN | 0.338 | 0.166 |
| | 40 46 | USA | 0.190 | 0.011 |

Finally, while it currently isn't possible to switch the categories (Enrollment Metrics, Disposition, Adverse Events, and Manually Entered) for variables within the Site- or Country-Level Risk Indicators data tables, it is possible to choose which subgroup overall risk indicator a variable belongs to by switching the Category in a risk threshold data set. For example, because patients often discontinue clinical trials due to some safety or tolerability issue, it may make sense to incorporate Percent Discontinued of Randomized Subjects into the Overall Risk Indicator Adverse Event. Run Define Risk Threshold Data Set using Default Risk Threshold as the Risk Threshold Data Set. Change Category for Percent Discontinued of Randomized Subjects to Adverse Events, and Click Save Risk Threshold Data Set to save as Overall AE (Figure 3.11 on page 93, using Rows > Move Rows).

最后，虽然目前无法在站点级或国家级风险指标数据表中切换变量的类别（入组指标、处置、不良事件和手动输入），但可以通过在风险阈值数据集中切换类别，来选择变量所属的子组总体风险指标。例如，由于患者常因某些安全性或耐受性问题而退出临床试验，因此将随机受试者停药百分比纳入不良事件总体风险指标可能是有意义的。使用默认风险阈值作为风险阈值数据集运行定义风险阈值数据集。将随机受试者停药百分比的类别更改为不良事件，并单击保存风险阈值数据集以保存为总体不良事件（图 3.11，第 93 页，使用 行 > 移动行）。

## 图 3.11 将随机受试者停药百分比添加到不良事件总体指标

| Variable | Label | Category | Yellow Percent of Center | Yellow Magnitude | Red Percent of Center | Red Magnitude | Weight for Overall Risk Indicator | Center Flag | Center Value | Direction for Risk Signal |
|---|---|---|---|---|---|---|---|---|---|---|
| PCTDISCON | 随机受试者停药百分比 | 不良事件 | 51 | - | 30 | - | 1 | - | - | - |
| DEATH | 死亡数 | 不良事件 | - | - | - | - | - | - | - | - |
| FATALOUT | 随机受试者死亡或病亡 | 不良事件 | - | 0 | 10 | - | - | 1 | 中位数 | - |
| PUBLISH | 每方案书结果数 | 不良事件 | - | 0 | 10 | - | - | 1 | 中位数 | - |
| ANGINA | 心绞痛 | 不良事件 | - | - | - | - | - | - | - | - |
| ANGINA | 每随机受试者心绞痛 | 不良事件 | - | 0 | 15 | - | - | 0 | 中位数 | - |
| FATAL | 总病亡数 | 不良事件 | - | - | - | - | - | - | - | - |
| TOTGAE | 每研究总治疗相关不良事件 | 不良事件 | - | - | - | - | - | - | - | - |
| TOTGAE | 每随机受试者总治疗相关不良事件 | 不良事件 | - | - | - | - | - | - | - | - |
| PUBLISH | 每方案书结果数 | 不良事件 | - | - | - | - | - | - | - | - |

Run Risk-Based Monitoring with Overall AE as the Risk Threshold Data Set. Compare the updated Overall Risk Indicator Adverse Event in Figure 3.12 on page 94 (uses Cols > Reorder Columns) to the one contained in Figure 2.15.

使用总体不良事件作为风险阈值数据集运行基于风险的监测。将第 94 页图 3.12 中更新的不良事件总体风险指标（使用 列 > 重新排序列）与图 2.15 中包含的指标进行比较。

As a final exercise, think about how you could modify Category in the Risk Threshold Data Set to reproduce the Overall Risk Indicator using one of the other overall variables.

作为最后一个练习，思考如何修改风险阈值数据集中的类别，以使用其他总体变量之一复现总体风险指标。

### 3.2.4 定义升级风险的操作

Most actions in the Default Risk Threshold data set are limited to the overall risk indicators (Table 2.6 on page 48 26). In order to modify current or define additional actions, the analyst must run Define Risk Threshold Data Set, add or modify criteria for Yellow Recommended Action and/or Red Recommended Action, and save the risk threshold data set with a new name. Just as no default risk thresholds are provided for user-defined indicators added using Add Variable in Update Study Risk Data Set, no recommended actions are provided either.

默认风险阈值数据集中的大多数操作仅限于总体风险指标（表 2.6，第 48 页 26）。要修改当前操作或定义其他操作，分析师必须运行定义风险阈值数据集，添加或修改黄色推荐操作和/或红色推荐操作的标准，并以新名称保存风险阈值数据集。正如使用更新研究风险数据集中的添加变量添加的用户定义指标没有提供默认风险阈值一样，也没有提供推荐操作。

## 图 3.12 包含随机受试者停药百分比的不良事件总体风险指标

| Study Site Identifier | Country | Overall Risk Indicator Adverse Events |
| :--- | :--- | :--- |
| 1 01 | USA | 0.345 |
| 2 02 | USA | 0.590 |
| 3 03 | USA | 0.278 |
| 4 04 | FRA | 0.408 |
| 5 05 | ITA | 1.881 |
| 6 06 | USA | 2.183 |
| 7 07 | CHN | 1.538 |
| 8 08 | GBR | 1.125 |
| 9 09 | CAN | 0.457 |
| 10 10 | USA | 0.623 |
| 11 12 | DEU | 0.998 |
| 12 14 | CAN | 0.626 |
| 13 16 | USA | 0.768 |
| 14 17 | USA | 0.885 |
| 15 18 | JPN | 0.700 |
| 16 19 | CAN | 0.446 |
| 17 20 | FRA | 0.310 |
| 18 21 | ESP | 0.358 |
| 19 22 | CAN | 0.921 |
| 20 23 | USA | 0.126 |
| 21 24 | CHN | 0.375 |
| 22 25 | USA | 0.979 |
| 23 26 | DEU | 0.637 |
| 24 27 | CHE | 0.216 |
| 25 28 | CAN | 0.222 |
| 26 29 | USA | 0.946 |
| 27 30 | USA | 0.910 |
| 28 31 | ITA | 2.310 |
| 29 32 | USA | 0.197 |
| 30 33 | USA | 0.184 |
| 31 34 | CHN | 1.005 |
| 32 35 | USA | 0.279 |
| 33 36 | USA | 1.003 |
| 34 37 | ESP | 0.260 |
| 35 39 | USA | 0.404 |
| 36 40 | GBR | 0.298 |
| 37 42 | GBR | 0.173 |
| 38 44 | USA | 0.141 |
| 39 45 | JPN | 0.660 |
| 40 46 | USA | 0.312 |

## 3.3 执行其他统计和图形分析

### 3.3.1 统计分析

#### 3.3.1.1 站点层次聚类

Since I've described the five report buttons under the **Risk-Based Monitoring** menu, and addressed all of the drill-down buttons within each report, some readers may incorrectly conclude that there are no additional features or functionality available to them. Nothing could be further from the truth. The country-, site-, and even the subject-level risk indicator data tables are of a format (each row is an independent observation) that make them employable by many if not most JMP platforms under the **Analyze** and **Graph** menus, as well as the JMP Clinical reports under **Clinical > Pattern Discovery** and **Clinical > Predictive Modeling**. In fact, I illustrated this flexibility in Section 2.4.1.2, when I used **Analyze > Distribution** to generate histograms for risk indicators that are not be represented in the distribution summary tabs. Here, I'll describe a few more examples to inspire analysts to take their RBM analyses and reviews further.

由于我已描述了**基于风险的监测**菜单下的五个报告按钮，并说明了每个报告中的所有下钻按钮，一些读者可能错误地得出结论，认为没有其他可用的功能或特性。事实恰恰相反。国家级、站点级甚至受试者级别的风险指标数据表格式（每行是一个独立观察）使其可被许多（如果不是大多数）JMP 平台下的**分析**和**图形**菜单，以及**临床 > 模式发现**和**临床 > 预测建模**下的 JMP Clinical 报告所使用。事实上，我在第 2.4.1.2 节中说明了这种灵活性，当时我使用**分析 > 分布**为未在分布汇总选项卡中表示的风险指标生成直方图。在此，我将描述更多示例，以激励分析师将他们的基于风险的监测分析和审查推进得更远。

Upon reviewing the **Site-Level Risk Indicator** data table (Figure 2.15), a natural question arises: Which sites are similar to one another in terms of their performance? This information can be useful to identify the set of sites to utilize in future trials. More specifically, it can help distinguish which sites to approach first based upon how they are grouped according to their risk indicators and the characteristics of the upcoming study. For example, is safety of primary concern in the upcoming trial because of a particularly at-risk study population? This could suggest to the sponsor to select from those sites that neither over- or under-report adverse events or other safety issues. Further, grouping sites according to their performance can be useful in order to develop and apply training or other intervention strategies in an efficient and cost-effective manner. Given the multitude of criteria available, manually determining appropriate clusters of sites can be a challenging task. Here, we'll group sites using the hierarchical clustering methods available under **Analyze > Multivariate Methods > Cluster**.

在审查**站点级风险指标**数据表（图 2.15）时，一个自然的问题出现了：在绩效方面，哪些站点彼此相似？此信息可用于识别未来试验中要使用的站点集合。更具体地说，它可以根据站点的风险指标分组和即将进行的研究的特征，帮助确定首先要接触哪些站点。例如，由于研究人群特别高风险，安全性是否是即将进行的试验中的主要关注点？这可能会建议赞助商从既不过度报告也不少报告不良事件或其他安全问题的站点中进行选择。此外，根据站点绩效对站点进行分组，可以高效且经济地开发和应用培训或其他干预策略。鉴于可用的标准众多，手动确定适当的站点聚类可能是一项具有挑战性的任务。在此，我们将使用**分析 > 多元方法 > 聚类**下提供的层次聚类方法对站点进行分组。

Run the **Risk-Based Monitoring** report for Nicardipine using the **Default Risk Threshold** data set, and click anywhere within the **Site-Level Risk Indicator** data table to make it the current data table. Click on **Overall Risk Indicator Adverse Events** in the **Risk Indicator** drill down. Go to **Analyze > Multivariate Methods > Cluster** (Figure 3.13 on page 96). For this analysis we'll cluster clinical sites based on **Deaths per Patient/Week**, **AEs per Patient/Week**, **SAEs per Patient/Week**, and **Percent Discontinued of Randomized Subjects** to get a better understanding of how sites are related based upon several important safety indicators. I've included **Percent Discontinued of Randomized Subjects** since patients often discontinue clinical trials for safety or tolerability reasons. If I wanted to get more specific and limit discontinuation reasons to those specifically due to death or AE, prior to opening the **Clustering** dialog I could calculate new columns in the risk indicator data table to get specific discontinuation

使用**默认风险阈值**数据集为尼卡地平运行**基于风险的监测**报告，并在**站点级风险指标**数据表中的任意位置单击，使其成为当前数据表。在**风险指标**下钻中单击**不良事件总体风险指标**。转到**分析 > 多元方法 > 聚类**（图 3.13，第 96 页）。为此分析，我们将根据**每患者/周死亡数**、**每患者/周不良事件数**、**每患者/周严重不良事件数**和**随机受试者停药百分比**对临床站点进行聚类，以便更好地理解站点基于几个重要安全指标的相关性。我已包含**随机受试者停药百分比**，因为患者常因安全性或耐受性原因而退出临床试验。如果我想更具体地将停药原因限制为特定于死亡或不良事件的原因，则在打开**聚类**对话框之前，我可以在风险指标数据表中计算新列以获取特定的停药



按随机受试者数量计算的百分比。我将在第 108 页的“3.4.1 新的停用变量和风险阈值”中展示如何执行此操作。请务必选择 Study Site Identifier 作为标签。我将使用默认的 Ward 方法进行分析；有关其他方法的说明，请参阅 JMP 文档中关于层次聚类的部分。单击确定。

### 图 3.13 聚类对话框

![](img/18ac11667c06ef28be00500e68b70893_107_0.png)

层次聚类的结果在图 3.14（第 97 页）中呈现。树状图上方和下方的菱形构成了 NCluster 句柄（红色三角形菜单中的一个选项），可以向左或向右拖动以选择站点的聚类数量（当前为 5 个聚类）。在红色三角形菜单下选择着色聚类将根据所选聚类对站点标记进行着色。单击树状图中的线条将突出显示所选聚类中的站点。标记目前根据风险指标下钻中的总体风险指标不良事件进行着色。一般来说，站点根据此总体指标的颜色进行了相当好的聚类；可以从风险指标下钻中选择其他变量以更改聚类标记的颜色。红色三角形菜单中提供了众多选项，用于确定适当的聚类数量、备用图表以及关注树状图各个部分的方法。用户应查看“帮助 > 书籍 > 多元方法”，以了解有关层次聚类中各种可用选项的更多详细信息。

### 图 3.14 使用安全指标对站点进行层次聚类

### 层次聚类

方法 = Ward

### 图 4. 树状图

![](img/18ac11667c06ef28be00500e68b70893_108_0.png)

### 图 3.15 站点和安全风险指标的双向聚类

### 图 4. 层次聚类

方法 = Ward

树状图

| 随机受试者停用百分比 |
| --- |
| 0 |
| 4.830 |
| 9.6709 |
| 14.506 |
| 19.342 |
| 24.177 |
| 35.342 |
| 46.506 |
| 57.671 |
| 68.843 |
| 80 |

| 每患者周死亡人数 |
| --- |
| 0 |
| 0.028 |
| 0.077 |
| 0.1155 |
| 0.154 |
| 0.1925 |
| 0.2345 |
| 0.3955 |
| 0.4955 |
| 0.5285 |
| 0.7 |

| 每患者周不良事件数 |
| --- |
| 1.661 |
| 2.2596 |
| 2.836 |
| 3.4566 |
| 4.0552 |
| 4.6537 |
| 5.9319 |
| 7.21 |
| 8.4861 |
| 9.7663 |
| 11.044 |

| 每患者周严重不良事件数 |
| --- |
| 0.03 |
| 0.125 |
| 0.22 |
| 0.3149 |
| 0.4099 |
| 0.5049 |
| 0.6804 |
| 0.856 |
| 1.0316 |
| 1.2071 |
| 1.3827 |

红色三角形菜单中提供了一项特别有用的选项，用于识别分析中使用的协变量之间的差异，即 **双向聚类**（图 3.15，第 98 页）。此选项不仅提供对分析中使用的四个协变量进行聚类的树状图，还提供说明每个站点协变量大小的热图。通过在红色三角形菜单下选择相应选项可提供 **图例**。默认情况下不提供图例，因为许多协变量会生成非常大的图例；通常，协变量之间的颜色模式足以区分站点之间的差异。或者，选择不标准化数据将生成带有统一配色方案的单个图例。这对于规模相似的风险指标可能是可接受的。在此，我们了解了站点 36 可能不与其他严重中心分组在一起的原因。该站点只有一个 SAE，导致 **每患者周严重不良事件数** 值非常小，且没有停用。虽然我们对 **总体风险指标不良事件** 的标准可能认为该站点严重，但基于聚类分析，如果根据我们的分析结果对临床站点进行任何干预，我们可能会选择以略有不同的方式处理该站点。当然，也可以在国家层面进行类似的聚类分析，以评估国家之间的任何相似性。由于结果可能会根据所选方法而变化，用户可能希望评估其他聚类方法对结果的敏感性。偏好使用 k-means 聚类的用户应从 **聚类** 对话框中选择 **KMeans** 选项。

### 图 3.16 JMP Clinical 模式发现菜单

![](img/18ac11667c06ef28be00500e68b70893_110_0.png)

有兴趣的用户可能希望利用 JMP Clinical 的 **模式发现** 菜单（图 3.16，第 99 页）。虽然 **层次聚类**、**K-Means** 聚类和主成分分析等一些分析可在“分析”菜单中使用，但可能会向用户显示其他选项和下钻。详细信息可在“帮助 > 书籍 > JMP Life Sciences 用户指南”中找到，或者用户可以通过在对话框中单击“设置”来运行示例设置以显示任何可用示例。其他分析（如多维标度和部分相关图）仅可从模式发现菜单中使用。但是，要使用这些对话框，必须提供相应的 SAS 数据集。要确定当前使用基于风险的监控打开的 RBM 数据集的 SAS 数据集名称，请选择“视图 > 窗口列表”。此窗口会告知用户当前打开分析中可用的所有数据表。RBM 数据表的形式为 rbm_site_sum_XXX、rbm_country_sum_XXX 和 rbm_subjectsummary_XXX，其中 XXX 是一个三位数字数值，用于维护 JMP Clinical 中执行的每个分析（即，直到用户使用“研究 > 管理研究 > 清除研究输出文件夹”手动删除或清空研究输出文件夹）。数据集可在输出文件夹中使用，该文件夹可从任何 JMP Clinical 对话框的“输出”选项卡访问。

#### 3.3.1.2 使用马氏距离识别极端站点

风险阈值是评估站点安全性和质量问题表现的一种方法。虽然我们可以检查每个单独指标相关的风险，但我在第 2.5.3 节中详细讨论了如何将所有变量或相关变量的子集组合成总体措施，以评估临床站点（或这些站点所在的国家）的风险。基于绿色、黄色和红色的风险严重程度在跨越有意义边界时很重要，但很难根据数据表中呈现的观察值了解站点之间可能有多大差异。因此，在第 2.4.1.2 节中，我介绍了一种替代且互补的方法，通过检查直方图和箱线图来比较站点之间的风险，以识别任何异常值。在此，我们可以评估可能被归类为同一风险严重程度的站点之间给定风险指标的任何大小差异。例如，图 2.15 显示了九个站点中有四个站点具有严重的总体风险指标，与其他站点相比，这些站点可以被视为数值上的极端值。

虽然我们可以评估任何总体风险指标是否存在异常值，但这种方法并不真正考虑站点（或国家）是否基于单个协变量的贡献在多元空间中是极端的。马氏距离可用于计算每个 k 个观测值到 p 个协变量的多元均值之间的距离，同时考虑单个变量之间的相关性 [2]。虽然我将在第 4.4.1 节中更详细地描述此统计量，但我们将在此使用它来根据站点的全部数据识别异常站点。再次，让我们使用在第 95 页的“3.3.1.1 站点层次聚类”中使用的站点级风险指标数据表，并选择“分析 > 多元方法 > 多元”。对于此分析，我们将指标限制为在“更新研究风险数据集”中提供的那些指标，包括在第 2.2.1.2 节中创建的“计算的资格违规”指标（图 3.17，第 101 页）。单击确定。

多元和相关性平台的输出最初总结了用于分析的七个指标的成对相关性。输出呈现一个散点图矩阵，用于检查每对变量，默认情况下提供 95% 双变量正态密度椭圆。作为密度椭圆的替代方案，我们可以通过在散点图矩阵红色三角形菜单下选择“拟合直线”并取消选择“密度椭圆”来拟合回归线，以评估变量对之间的相关性（图 3.18，第 102 页）。请注意，图 3.18 中的点是着色的



根据**手动输入的总体风险指标**，该指标在**风险指标**下钻中选择。为计算马氏距离，请转到**多变量和相关性**红色三角形菜单，并选择**异常值分析 > 马氏距离**（第103页的图3.19）。

## 图 3.17 多变量和相关性对话框

![](img/18ac11667c06ef28be00500e68b70893_112_0.png)

## 图 3.18 手动输入风险指标的散点图矩阵

![](img/18ac11667c06ef28be00500e68b70893_113_0.png)

y轴是每个站点相对于多变量均值或中心点的马氏距离。较小的距离表示站点更接近中心点。基于参考线，根据这七个协变量，有六个站点被视为极端值；这与**手动输入的总体风险指标**为红色严重程度的14个站点形成对比。执行层次聚类并生成热图，如第2.6.1.1节所述，可以深入了解单个协变量如何导致异常值状态。从红色三角形菜单还可以进行其他多变量异常值分析：**刀刮距离**或**T平方**，它们提供与第103页图3.19类似的显示。

## 图 3.19 手动输入风险指标的马氏距离

![](img/18ac11667c06ef28be00500e68b70893_114_0.png)

### 3.3.2 图形

#### 3.3.2.1 柱状图

当然，JMP的一大好处是其能够轻松生成交互式和动态图形，帮助用户发现模式、识别有趣的信号，并轻松向更广泛的受众描述他们的数据。事实上，图形是JMP的重要组成部分，以至于有一个整个菜单专门用于此平台：图形。特别是，图形生成器是一个简单的拖放环境，可以根据当前活动数据表中的数据快速轻松地创建任意数量的图表或地图。在这里，我将描述一些可能对使用JMP Clinical的RBM功能的用户有兴趣的图表示例。本节还说明了为什么基于风险监测中通过下钻未提供更多图形摘要。

与本节迄今描述的其他分析类似，我们将使用站点级风险指标数据。使用默认风险阈值数据集运行尼卡地平的基于风险监测报告，并在站点级风险指标数据表中的任意位置单击，使其成为当前数据表。然后转到图形 > 图形生成器以打开图形生成器显示（第104页的图3.20）。有关图形生成器的更多详细信息可在帮助 > 书籍 > 基本图形中找到。

## 图 3.20 图形生成器

![](img/18ac11667c06ef28be00500e68b70893_115_0.png)

您会注意到，站点级风险指标数据表中可用的变量或列显示在左侧，按其分组类别组织；可以通过单击分组名称左侧的三角形来展开这些类别。右侧是图形生成器图表和放置区。要生成图表，请从列表中将变量拖动到相应的放置区。通过从组X放置区上方的元素类型图标工具栏中选择17个可用图表图标之一来选择图表类型。请注意，某些图表可能基于所选变量建模类型（连续、有序、名义）或所使用的特定放置区而不可用。根据数据，您可以通过单击每个变量左侧的红色、绿色或蓝色符号并选择新类型来更改建模类型。要确定如何最好地使用图形生成器创建图形需要经验；但是，在上述图形图书和JMP文档中有大量示例可供您入门。此外，您始终可以单击重新开始以删除当前尝试并重新开始。

将研究站点标识符（名义变量）拖动到X放置区，并将总体风险指标（连续）拖动到Y放置区。然后单击元素类型图标工具栏中的柱状图图标（第105页的图3.21）。基于所选汇总统计量，y轴表示均值。但是，由于数据表每个站点只有一行，因此许多可能的汇总统计量都会生成类似的图表。现在，您的柱状图已完成。单击完成将关闭控制面板并整理工作区；可以通过单击红色三角形菜单并选择显示控制面板来打开控制面板。控制面板和红色三角形菜单中提供了修改图表中各种功能的选项，也可以通过右键单击任一轴或图形主体来访问。标题可以通过双击文本并提供新信息来修改。

## 图 3.21 按研究站点标识符划分的总体风险指标柱状图

![](img/18ac11667c06ef28be00500e68b70893_116_0.png)

## 图 3.22 按监查员分组的研究站点标识符总体风险指标柱状图

![](img/18ac11667c06ef28be00500e68b70893_116_1.png)

当然，可以生成更多信息丰富的柱状图。例如，将变量监查员拖动到X放置区中研究站点标识符的正下方。这将按临床试验监查员对站点进行分组，以评估每个个体的表现（第105页的图3.22）。如果将监查员拖动到组X而不是X放置区，图表将如何变化？

当然，使用图形生成器，图形可能性几乎是无限的。其他可用图表类型包括箱线图、散点图（带或不带回归线）、直方图、热图、树图和饼图。在下一小节中，我将说明图形生成器如何提供RBM风险指标的一些额外映射功能。

#### 3.3.2.2 地图

地图在RBM分析和审查中起着核心作用，有助于识别任何潜在的地理或特定国家对安全或质量的影响。基于风险监测中的嵌入式地图是使用图形生成器构建的；可以通过单击红色三角形菜单来显示控制面板。虽然可以在报告输出中更改地图详细信息或修改轴，但我将说明如何从新的图形生成器实例生成其他地图。

## 图 3.23 按研究站点标识符划分的每周活跃受试者随机数

![](img/18ac11667c06ef28be00500e68b70893_117_0.png)

使用默认风险阈值数据集运行尼卡地平的基于风险监测报告，并在站点级风险指标数据表中的任意位置单击，使其成为当前数据表。然后转到图形 > 图形生成器以打开图形生成器显示。将纬度拖动到Y，将经度拖动到X以绘制临床站点的位置。单击元素类型图标工具栏中的第二个图标以删除非参数平滑器。在图表主体中右键单击并转到图形 > 背景地图 > 世界，以向地图添加国家边界。标记目前根据基于风险监测报告的风险指标下钻中选择的总体风险指标进行着色。从此下钻中选择其他变量将更改标记颜色。将**每周活跃受试者随机数**拖动到**颜色**放置区，并通过在图表中右键单击并转到**图形 > 标记大小 > 特大**来增加标记大小。这将生成一张地图来总结站点入组率，图例跨越可能值的范围（第106页的图3.23）。当然，任何风险指标都可以拖动到**颜色**放置区。与通过上述菜单更改标记大小不同，标记可以由**大小**放置区中的第二个变量（例如**受试者随机完成百分比**）来调整大小，以在地图中提供更多详细信息。

## 图 3.24 按国家划分的每周活跃受试者随机数

![](img/18ac11667c06ef28be00500e68b70893_118_0.png)

返回尼卡地平的**基于风险监测**报告，并在**国家级风险指标**数据表中的任意位置单击，使其成为当前数据表。然后转到**图形 > 图形生成器**以打开**图形生成器**显示。变量下拉列表中的第一个变量应为**国家**。将**国家**拖动到**地图形状**放置区。这将根据**风险指标**下钻中选择的指标绘制当前可用的国家，并为其着色。在图形中右键单击并转到**地图形状 > 显示缺失形状**，以绘制全球地图中剩余的国家。将**每周活跃受试者随机数**拖动到**颜色**放置区以创建第107页的图3.24。当然，用户可以右键单击图例以修改任何颜色选项，包括渐变、透明度和配色方案。





## 3.4 创建 JMP 脚本和加载项

### 3.4.1 新的停药变量和风险阈值

我尝试创建合理大小的风险指标数据表，针对 Nicardipine 研究，站点级和国家级数据表分别生成了 61 个和 55 个变量。尽管拥有如此丰富的变量集，用户仍不断要求以新颖多样的方式汇总其数据，以供 RBM 分析和审查。这是可以预料的：没有两个临床试验是相同的，没有两个研究团队是相同的，也没有两家制药公司是相同的。**Update Study Risk Data Set** 中的功能是一种生成新风险指标的方法，用于通常未作为研究数据库一部分捕获的数据，通过按随机受试者或患者周进行平均来计算。然而，试验数据库中的其他数据可能对 RBM 分析和审查有用。例如，研究团队可能有兴趣跟踪临床试验中患者经历的住院次数，这些数据收录在 SDTM 领域 Healthcare Encounters (HO) 中。目前，除了修改底层 SAS 代码（超出本文范围）之外，除了通过 **Update Study Risk Data Set** 提供站点级汇总统计数据外，没有其他方法可以包含基于其他 CDISC 领域的指标。

### 示例代码 3.1 用于向风险指标数据表添加变量的 JSL 脚本

```jsl
Names Default to Here(1);
dt = Current Data Table();
/*
*   Red: RGB Color({219,146,132})
Yellow: RGB Color({238,238,160})
Green: RGB Color({187,216,189})
*/
name1 = "Percent Discontinued due to Death",
name2 = "Percent Discontinued due to AE",
name3 = "Percent Lost to Followup";
dt << New Column( name1, Format( "Fixed Dec", 8, 1 ),
    Formula( :discontinued due to Death/:Randomized*100 ) );
dt << New Column( name2, Format( "Fixed Dec", 8, 1 ),
    Formula( :discontinued due to AE/:Randomized*100 ) );
dt << New Column( name3, Format( "Fixed Dec", 8, 1 ),
    Formula( :Lost to Followup/:Randomized*100 ) );
var1 = Column(dt,name1);
var2 = Column(dt,name2);
var3 = Column(dt,name3);

For Each Row(
    // Looking for percent increases or decreases from the overall mean
    // of sites or countries
    If( (abs(var1) - Col Mean(var1))/Col Mean(var1) > 20,
        var1 << Color Cells (RGB Color({219,146,132}), row()),
        10 < (abs(var1) - Col Mean(var1))/Col Mean(var1) <= 20,
        var1 << Color Cells (RGB Color({238,238,160}), row()),
        0 < (abs(var1) - Col Mean(var1))/Col Mean(var1) <= 10,
        var1 << Color Cells (RGB Color({187,216,189}), row()),
    );
    // looking for percent increases or decreases from the overall median
    // of sites or countries
    If( (abs(var2) - Col Quantile(var2, 0.5))/Col Quantile(var2, 0.5) > 20,
        var2 << Color Cells (RGB Color({219,146,132}), row()),
        10 < (abs(var2) - Col Quantile(var2, 0.5))/Col Quantile(var2, 0.5) <= 20,
        var2 << Color Cells (RGB Color({238,238,160}), row()),
        0 < (abs(var2) - Col Quantile(var2, 0.5))/Col Quantile(var2, 0.5) <= 10,
        var2 << Color Cells (RGB Color({187,216,189}), row()),
    );
    // Looking for magnitudes of observed percentages that pass certain thresholds
    If(var3[] > 5, var3 << Color Cells (RGB Color({219,146,132}), row()),
        0 < var3[] <= 5, var3 << Color Cells (RGB Color({238,238,160}), row()),
        var3[] == 0, var3 << Color Cells (RGB Color({187,216,189}), row()),
    );
);

var1 << Set Selected(1);
dt << Move Selected Columns( After(:Discontinued due to Death));
var1 << Set Selected(0);

var2 << Set Selected(1);
dt << Move Selected Columns( After(:Discontinued due to AE));
var2 << Set Selected(0);

var3 << Set Selected(1);
dt << Move Selected Columns( After(:Lost to Followup));
var3 << Set Selected(0);
```

然而，可以根据站点级风险指标或国家级风险指标数据表中自然收集和汇总的信息来定义其他变量。任何人都可以将新变量作为其他风险指标的函数添加到这些 JMP 数据表中。在本节中，我们将利用 JMP 加载项功能，在 JMP 加载项菜单中开发一个命令，每次使用新数据更新 RBM 分析和审查时，该命令都将简化新变量的计算。在我们的示例中，我将计算几种停药子类型的停药百分比。此外，我将计算并应用风险阈值，以着色并识别这些新指标中风险升高的任何站点或国家。由于我们需要利用 JMP 脚本，本节被视为高级主题。用户可以在脚本窗口中手动输入脚本（Ctrl-T 或单击工具栏上的“新建脚本”图标将打开脚本窗口），或从配套网站下载“添加变量脚本.jsl”（第 108 页的示例代码 3.1）。将此 JSL 脚本拖放到 JMP Clinical 启动菜单上即可打开。

风险指标数据表提供了停药受试者占随机受试者总数的百分比。我有兴趣计算三个新变量：因死亡停药百分比、因不良事件 (AE) 停药百分比和失访百分比。Names Default to Here(1) 防止该脚本中的变量与用户或 JMP Clinical 系统使用的任何其他脚本中定义的变量交互。Current Data Table() 函数将脚本应用于被视为当前的数据表（通常是最后操作的那个）。这是一种将脚本应用于一组数据的简单方法，无需使用其名称特别引用数据表。在使站点级风险指标成为当前表（通常是通过与其交互）后，运行此脚本以在站点级数据中生成新变量。接下来，使国家级数据表成为当前表，并重新运行脚本以向国家级表添加变量。对于每个变量，都会向数据表添加一个新列，并计算并格式化百分比为一位小数。作为给新 JSL 脚本编写者的提示，变量通过在变量名前加上列来引用，以将其标识为 JMP 表的列。For Each Row() 函数将确定每一行是否满足信号阈值标准，并相应地对单元格着色。Col Mean() 和 Col Quantile(), 0.5) 分别计算变量的均值或中位数，作为衡量风险的基准值。风险阈值描述在第 110 页的表 3.2 中提供。代码的最后九行将数据表中的新变量移动到与其对应频率相邻的位置。选择 RBM 数据表之一并单击工具栏中的运行图标（红色小人）将生成新变量。

第 111 页的图 3.25 展示了站点级数据表中的新变量。请注意，因不良事件 (AE) 停药百分比未根据风险阈值着色。这是因为中位数等于 0，导致以中位数为分母计算比率未定义。然而，当前定义应能评估您自身临床试验数据的风险严重程度。目前，无法将这些新变量纳入任何总体风险指标中。然而，有进取心的个人可以使用 JSL 脚本创建两个或多个风险指标的加权平均值作为新变量。

## 表 3.2 新变量的风险阈值

| 变量 | 绿色 | 黄色 | 红色 |
|---|---|---|---|
| 因死亡停药百分比 | 与所有站点均值相差 ≤10% | 与所有站点均值相差 >10% 且 ≤20% | 与所有站点均值相差 >20% |
| 因不良事件 (AE) 停药百分比 | 与所有站点中位数相差 ≤10% | 与所有站点中位数相差 >10% 且 ≤20% | 与所有站点中位数相差 >20% |





| 变量 | 绿色 | 黄色 | 红色 |
|---|---|---|---|
| 失访百分比 | 未出现失访受试者 | 失访受试者比例大于 0% 且小于等于 5% | 失访受试者比例大于 5% |

### 图 3.25 从 JSL 脚本定义的新风险指标

| | 研究国家标识符 | 国家 | 退出 | 退出百分比 | 因死亡退出 | 因死亡退出百分比 | 因不良事件退出 | 因不良事件退出百分比 | 失访 | 失访百分比 |
|---|---|---|---|---|---|---|---|---|---|---|
| 40 101 | 101 | USA | 12 | 22.5 | 2 | 17.6 | 0 | 0.0 | 0.0 | 5.9 |
| 40 2 | 2 | USA | 3 | 100.0 | 3 | 50.0 | 0 | 0.0 | 0.0 | 0.0 |
| 40 70 | 70 | USA | 5 | 29.4 | 2 | 8.7 | 0 | 0.0 | 5 | 21.7 |
| 4 84 | 84 | FRA | 6 | 23.1 | 6 | 23.1 | 0 | 0.0 | 0 | 0.0 |
| 4 90 | 90 | FRA | 5 | 23.8 | 5 | 23.8 | 0 | 0.0 | 0 | 0.0 |
| 6 70 | 70 | USA | 8 | 13.8 | 3 | 42.9 | 0 | 0.0 | 0 | 0.0 |
| 7 70 | 70 | CHN | 2 | 40.0 | 2 | 40.0 | 0 | 0.0 | 0 | 0.0 |
| 8 100 | 100 | USA | 2 | 100.0 | 0 | 0.0 | 0 | 0.0 | 0 | 0.0 |
| 9 99 | 99 | CAN | 13 | 92.9 | 13 | 32.5 | 0 | 0.0 | 0 | 0.0 |
| 10 10 | 10 | USA | 5 | 29.4 | 5 | 29.4 | 0 | 0.0 | 0 | 0.0 |
| 11 112 | 112 | DEU | 7 | 24.1 | 7 | 24.1 | 0 | 0.0 | 0 | 0.0 |
| 12 14 | 14 | CAN | 7 | 25.9 | 7 | 25.9 | 0 | 0.0 | 0 | 0.0 |
| 13 15 | 15 | GBR | 5 | 7.8 | 1 | 4.8 | 0 | 0.0 | 0 | 0.0 |
| 14 17 | 17 | USA | 5 | 4.5 | 3 | 4.5 | 0 | 0.0 | 0 | 0.0 |
| 15 18 | 18 | JPN | 1 | 14.3 | 1 | 14.3 | 0 | 0.0 | 0 | 0.0 |
| 16 19 | 19 | FRA | 3 | 18.7 | 3 | 18.7 | 0 | 0.0 | 0 | 8.0 |
| 17 20 | 20 | ESP | 2 | 20.0 | 2 | 20.0 | 0 | 0.0 | 0 | 0.0 |
| 18 21 | 21 | USA | 2 | 20.0 | 2 | 20.0 | 0 | 0.0 | 0 | 0.0 |
| 19 23 | 23 | USA | 7 | 24.1 | 7 | 24.1 | 0 | 0.0 | 0 | 0.0 |
| 20 24 | 24 | CHN | 2 | 9.5 | 2 | 9.5 | 0 | 0.0 | 0 | 0.0 |
| 21 25 | 25 | DEU | 1 | 12.5 | 6 | 40.0 | 0 | 0.0 | 0 | 0.0 |
| 22 26 | 26 | DEU | 1 | 12.5 | 1 | 12.5 | 0 | 0.0 | 0 | 0.0 |
| 23 27 | 27 | CHE | 9 | 25.0 | 3 | 12.5 | 0 | 0.0 | 0 | 8.0 |
| 24 28 | 28 | USA | 5 | 23.8 | 0 | 0.0 | 0 | 0.0 | 2 | 8.0 |
| 25 29 | 29 | USA | 4 | 33.3 | 2 | 25.0 | 0 | 0.0 | 1 | 8.0 |
| 26 30 | 30 | USA | 3 | 60.0 | 3 | 60.0 | 0 | 0.0 | 0 | 0.0 |
| 27 31 | 31 | ITA | 9 | 26.7 | 9 | 26.7 | 0 | 0.0 | 3 | 6.7 |
| 28 32 | 32 | USA | 12 | 26.7 | 9 | 20.0 | 0 | 0.0 | 0 | 0.0 |
| 29 34 | 34 | CHN | 2 | 28.6 | 2 | 28.6 | 0 | 0.0 | 0 | 0.0 |
| 30 35 | 35 | USA | 1 | 22.2 | 1 | 12.5 | 0 | 0.0 | 0 | 0.0 |
| 31 36 | 36 | USA | 2 | 25.0 | 0 | 0.0 | 0 | 0.0 | 0 | 0.0 |
| 32 37 | 37 | ESP | 3 | 23.1 | 2 | 15.4 | 0 | 0.0 | 1 | 7.3 |
| 33 38 | 38 | USA | 4 | 23.5 | 3 | 17.6 | 0 | 0.0 | 1 | 5.9 |
| 34 39 | 39 | USA | 6 | 28.6 | 3 | 14.3 | 0 | 0.0 | 1 | 4.8 |
| 35 42 | 42 | GBR | 3 | 25.0 | 3 | 15.0 | 0 | 0.0 | 0 | 0.0 |
| 36 44 | 44 | JPN | 3 | 21.4 | 2 | 14.3 | 0 | 0.0 | 1 | 2.9 |
| 37 45 | 45 | JPN | 3 | 24.3 | 2 | 8.5 | 0 | 0.0 | 1 | 2.8 |
| 38 46 | 46 | USA | 5 | 15.6 | 5 | 15.6 | 0 | 0.0 | 0 | 0.0 |

此脚本可在每次使用 RBM 分析时添加新变量。但是，上述方法使用起来有些笨拙，且难以与不太擅长操作代码的用户共享。要创建 JMP 加载项，以便任何用户都能轻松创建这些变量，请转到 文件 > 新建 > 加载项。在第一个选项卡上，为加载项命名并提供一些背景信息（第 112 页的图 3.26）。在第二个选项卡上，单击 添加子菜单 以添加基于风险的监测子菜单，并单击 添加命令 以在此菜单中添加命令（第 113 页的图 3.27）。

### 图 3.26 用于创建风险指标的 JMP 加载项

![](img/18ac11667c06ef28be00500e68b70893_123_0.png)

我将该命令命名为 添加 RBM 变量。为方便起见，我将脚本复制并粘贴到 操作 区域。单击 保存 并选择保存新加载项的位置（根据加载项 ID，我的文件将命名为 com.zink.rbmaddvars.jmpaddin）。根据第一个选项卡中选定的选项，保存文件后，此菜单项将添加到 加载项 菜单中。您可以通过 转到 加载项 > 基于风险的监测 > 添加 RBM 变量，将此命令应用于未来的 RBM 分析。此外，此文件可以通过电子邮件与任何同事共享；双击文件会将此新命令安装到其 JMP Clinical 的个人实例中。如果需要新变量，只需更新脚本并使用相同名称创建加载项的新版本；安装新脚本将覆盖加载项的先前版本。有关 JSL 脚本的更多详细信息或帮助，用户可以转到 帮助 > 脚本索引，或 帮助 > 图书 > 脚本指南，或 帮助 > 图书 > JSL 语法参考。有关加载项的帮助可在 脚本指南 的第 15 章中找到。

当然，可以为第 3.3 节中建议的任何分析或图形，或根据分析师的构思定义 JMP 加载项。目标是根据用户偏好并启用任何其他选项，安排任何 JMP 平台的输出。然后，单击红色三角形菜单，再单击 脚本 > 将脚本保存到脚本窗口。从此处，您可以添加行 dt = Current Data Table()，然后按上述描述继续创建加载项。例如，第 114 页的图 3.28 包含创建第 105 页图 3.22 中条形图的脚本。在下一节中，我们将定义一个加载项，以计算不良事件的其他风险指标并生成这些新变量的汇总图形。

### 图 3.27 基于风险的监测子菜单和添加 RBM 变量命令

![](img/18ac11667c06ef28be00500e68b70893_124_0.png)

### 图 3.28 按监视器分组的研究站点标识符总体风险指标条形图的 JSL 脚本

```
dt = Current Data Table();
Graph Builder(
    Size( 1740, 918 ),
    Show Control Panel( 0 ),
    Variables(
        X( :Monitor ),
        X( :Study Site Identifier, Position( 1 ) ),
        Y( :Overall Risk Indicator )
    ),
    Elements(
        Bar(
            X( 1 ),
            X( 2 ),
            Y,
            Legend( 2 ),
            Legend Style( "Side by side" ),
            Summary Statistic( "Mean" )
        )
    )
);
```

### 3.4.2 新的不良事件变量和图形

TransCelerate 生物制药最近发布了其关于 RBM 的立场文件更新 [3]。在第 2.3.2 节中，一个表格总结了将用于实施和测试建议的 RBM 方法的试点指标。列出的风险指标中包括未报告但已确认的严重不良事件比例。无论严重不良事件是否已报告，或可能需要存在于研究数据库之外的信息。但是，可以利用研究数据库中捕获的数据来评估站点是否存在符合严重性标准（例如，死亡、住院、残疾）的事件过多或过少的情况 [4]。例如，与不良事件的总体频率相比，严重不良事件稀少可能暗示某些站点可能未恰当报告事件的严重性。作为本练习的一部分，我们还将通过从经历的事件总数中减去严重事件来推导非严重不良事件的频率。下面是一个脚本（第 115 页的示例代码 3.2），可用于计算 **研究中的非严重不良事件总数**、**每受试者随机非严重不良事件平均数** 和 **严重不良事件百分比**（即符合严重性标准的不良事件比例）（第 116 页的图 3.29，使用 **列 > 重新排序列**）。虽然我在此特定示例中不应用风险阈值来识别轻度、中度或严重风险，但用户可以自由使用从第 108 页的“3.4.1 新的退出变量和风险阈值”中学到的知识来执行此操作。使用 **列 > 重新排序列** > **移动选定列** 将这些新列移动到不良事件变量中，会自动将它们包含在 **不良事件** 组中。或者，添加行 dt << Group Columns("Adverse Events")。（**研究中的非严重不良事件总数**、**每受试者随机非严重不良事件平均数**、**严重不良事件百分比**）将把新变量添加到 **不良事件** 组中。

### 示例代码 3.2 添加不良事件变量的脚本

```
Names Default to Here(1);
dt = Current Data Table();

// New Variables
name1 = "Total Nonserious AEs on Study";
name2 = "Average Nonserious AEs per Randomized Subject";
name3 = "Percent SAEs";
dt << New Column( name1, Formula( :Total AEs on Study - :Total SAEs on Study) );
dt << New Column( name2, Format( "Fixed Dec", 8, 2 ),
    Formula( :Total Nonserious AEs on Study/:Randomized) );
dt << New Column( name3, Format( "Fixed Dec", 8, 1 ),
    Formula( :Total SAEs on Study/:Total AEs on Study * 100) );
var1 = Column(dt,name1);
var2 = Column(dt,name2);
var3 = Column(dt,name2);
```





## 图 3.29 新的不良事件变量

| | 研究站点标识符 | 国家 | 研究中的非严重不良事件总数 | 每受试者随机平均非严重不良事件数 | 严重不良事件百分比 |
|---|---|---|---|---|---|
| • | 1 01 | USA | 483 | 9.47 | 9.6 |
| • | 2 02 | USA | 105 | 3.28 | 11.0 |
| • | 3 03 | USA | 137 | 5.96 | 6.8 |
| • | 4 04 | FRA | 150 | 5.77 | 14.3 |
| • | 5 05 | ITA | 35 | 7.00 | 7.9 |
| • | 6 06 | USA | 76 | 10.86 | 16.5 |
| • | 7 07 | CHN | 67 | 13.40 | 5.6 |
| • | 8 08 | GBR | 262 | 11.39 | 12.1 |
| • | 9 09 | CAN | 182 | 4.55 | 10.8 |
| • | 10 10 | USA | 82 | 4.82 | 19.6 |
| • | 11 12 | DEU | 139 | 8.69 | 10.9 |
| • | 12 14 | CAN | 249 | 3.32 | 10.4 |
| • | 13 16 | USA | 166 | 4.26 | 2.9 |
| • | 14 17 | USA | 223 | 12.39 | 10.1 |
| • | 15 18 | JPN | 78 | 3.55 | 9.3 |
| • | 16 19 | CAN | 30 | 3.33 | 14.3 |
| • | 17 20 | FRA | 130 | 7.22 | 8.5 |
| • | 18 21 | ESP | 91 | 9.10 | 12.5 |
| • | 19 22 | CAN | 108 | 4.70 | 33.7 |
| • | 20 23 | USA | 183 | 6.31 | 8.5 |
| • | 21 24 | CHN | 111 | 5.29 | 8.3 |
| • | 22 25 | USA | 157 | 10.47 | 10.8 |
| • | 23 26 | DEU | 28 | 3.50 | 6.7 |
| • | 24 27 | CHE | 112 | 4.67 | 15.2 |
| • | 25 28 | CAN | 523 | 7.07 | 11.5 |
| • | 26 29 | USA | 109 | 9.08 | 13.5 |
| • | 27 30 | USA | 13 | 2.60 | 7.1 |
| • | 28 31 | ITA | 23 | 4.60 | 17.9 |
| • | 29 32 | USA | 322 | 7.16 | 11.5 |
| • | 30 33 | USA | 49 | 5.44 | 10.9 |
| • | 31 34 | CHN | 50 | 7.14 | 24.2 |
| • | 32 35 | USA | 64 | 8.00 | 7.2 |
| • | 33 36 | USA | 86 | 14.33 | 1.1 |
| • | 34 37 | ESP | 88 | 6.77 | 3.3 |
| • | 35 39 | USA | 85 | 5.00 | 15.8 |
| • | 36 40 | GBR | 240 | 6.32 | 6.3 |
| • | 37 42 | GBR | 123 | 6.15 | 9.6 |
| • | 38 44 | USA | 276 | 7.26 | 6.8 |
| • | 39 45 | JPN | 77 | 3.67 | 1.3 |
| • | 40 46 | USA | 276 | 8.63 | 5.8 |

使用默认风险阈值数据集运行尼卡地平的基于风险的监测报告，并在站点级风险指标数据表中的任意位置单击，使其成为当前数据表。运行 AEs.jsl 脚本（图 3.30，第 118 页，可从配套网站获取；拖放到 JMP Clinical 启动器以打开）。让我们使用这些新风险指标生成一些汇总图表。转到 图 > 图形构建器。将 研究站点标识符 拖到 X，将 严重不良事件百分比 拖到 Y；单击条形图图标创建条形图。单击 完成 关闭控制面板。通过 转到 图 > 图形构建器 打开第二个图形构建器实例。将 研究站点标识符 拖到 X，将 每受试者随机平均不良事件数 拖到 Y。在图中右键单击并单击 添加 > 线 以连接图中的点。接下来，将 每受试者随机平均严重不良事件数 拖到 Y 向下角落，以获取 SAEs 的单独折线图；对 每受试者随机平均非严重不良事件数 也执行相同操作（图 ）。单击标题并输入文本 不良事件每受试者随机平均值 vs. 研究站点标识符 以更改标题。对于两个图表，单击红色三角形菜单，然后单击 脚本 > 将脚本保存到脚本窗口。复制 JSL 代码并将其粘贴到创建新 AE 变量的脚本中。您应该得到类似于示例代码 3.3（第 118 页）的内容，尽管我在 Graph Builder 调用之前添加了 dt << 以更明确地说明我正在为平台使用哪些数据（带有图表的 AEs 脚本可从配套网站获取）。此脚本可应用于站点级和国家级数据表。有兴趣的用户可以使用此脚本创建 JMP 插件，如前一部分所述。

## 图 3.30 构建不良事件图表

![](img/18ac11667c06ef28be00500e68b70893_129_0.png)

## 示例代码 3.3 生成 AE 变量和图表的脚本

```
Names Default to Here(1);
dt = Current Data Table();
// New Variables
name1 = "Total Nonserious AEs on Study";
name2 = "Average Nonserious AEs per Randomized Subject";
name3 = "Percent SAEs";
dt << New Column( name1, Formula( :Total AEs on Study - :Total SAEs on Study) );
dt << New Column( name2, Format( "Fixed Dec", 8, 2 ),
Formula( :Total Nonserious AEs on Study/:Randomized) );
dt << New Column( name3, Format( "Fixed Dec", 8, 1 ),
Formula( :Total SAEs on Study/:Total AEs on Study * 100) );
var1 = Column(dt,name1);
var2 = Column(dt,name2);
var3 = Column(dt,name2);
```

```
// Graph Builder Line Plot
dt << Graph Builder(
    Show Control Panel( 0 ),
    Variables(
        X( :Study Site Identifier ),
        Y( :Average AEs per Randomized Subject ),
        Y( :Average SAEs per Randomized Subject ),
        Y( :Average Nonserious AEs per Randomized Subject )
    ),
    Elements( Position( 1, 1 ), Points( X, Y, Legend( 3 ), Jitter( 1 ) ),
    Line( X, Y, Legend( 4 ), Row order( 0 ), Summary Statistic( "Mean" ) ),
    Elements( Position( 1, 2 ), Points( X, Y, Legend( 1 ), Jitter( 1 ) ),
    Line( X, Y, Legend( 5 ), Row order( 0 ), Summary Statistic( "Mean" ) ),
    Elements( Position( 1, 3 ), Points( X, Y, Legend( 7 ), Jitter( 1 ) ),
    Line( X, Y, Legend( 8 ), Row order( 0 ), Summary Statistic( "Mean" ) ),
    SendToReport( Dispatch( {}, "graph title", TextEditBox,
        {Set Text( "Adverse Event Averages per Randomized Subject
vs. Study Site Identifier")})
    )
);
```

```
// Graph Builder Bar Chart
dt << Graph Builder(
    Show Control Panel( 0 ),
    Variables( X( :Study Site Identifier ), Y( :Percent SAEs ) ),
    Elements( Bar( X, Y, Legend( 3 ), Bar Style( "Side by side" ),
    Summary Statistic( "Mean" ) )
);
```

从单个插件生成多个图表虽然有用，但管理多个图表窗口可能有点繁琐。带有单个图表窗口的 AEs 脚本（可从配套网站下载）说明了如何使用 New Window 和 H List Box() 将多个平台调用的输出水平组合（图 3.31，第 120 页）。或者，可以使用 V List Box() 将图表垂直堆叠。以这种方式可以组合任意数量的图表。只需确保用逗号分隔每个平台调用！从图中可以看出，站点 22 的近 35% 严重不良事件被视为严重，而站点 36 和 45 几乎没有什么严重不良事件。这些站点可能从进一步审查中受益。

## 图 3.31 不良事件图表窗口

![](img/18ac11667c06ef28be00500e68b70893_131_0.png)

### 3.4.3 监查员层面的分析

在此最后示例中，我们将探讨在监查员层面进行的汇总分析。默认情况下，**基于风险的监测**中进行的分析按站点和国家层面进行汇总。在国家层面进行汇总可让分析师了解各国之间的医疗实践或监管环境的某些差异是否会影响正在调查的安全性和质量措施。使用类似逻辑，可以得出结论：试验监查员的经验、彻底程度以及愿意与临床站点跟进的意愿，可能在观察到的安全性或质量发现的数量和严重程度方面发挥作用。虽然 **图形构建器** 等平台有能力对监查员范围内各站点的发现进行求和或平均，但我将演示一个新工具，在监查员层面构建数据集，以评估监查员之间是否存在任何重要差异。与前一部分类似，我不会花时间将风险阈值应用于变量；有兴趣这样做的用户可以参考示例代码 3.1（第 108 页）中的 **逐行** 函数。

## 图 3.32 汇总平台

![](img/18ac11667c06ef28be00500e68b70893_132_0.png)

## 图 3.33 手动输入的风险指标总和

| 随机受试者 | 总查询数 | 逾期查询数 | 缺失页数 | 计算出的偏差 | 计算出的资格违规数 |
|---|---|---|---|---|---|
| 求和 | 求和 | 求和 | 求和 | 求和 | 求和 |
| 906 | 7565 | 485 | 29 | 163 | 589 |

使用默认风险阈值数据集运行尼卡地平的基于风险的监测报告，并在站点级风险指标数据表中的任意位置单击，使其成为当前数据表。转到 分析 > 汇总。与图形构建器类似，汇总平台提供拖放环境来汇总数据（图 3.32，第 121 页）。拖动 随机受试者，



将总查询和逾期查询、缺失页面以及计算偏差和资格违规拖放到列放置区（第 121 页的图 3.33）。这将在所有 40 个临床站点上对这些变量求和。要获取 CRF 录入响应时间和查询响应时间的平均值，首先将汇总统计量 Mean 拖到最后一列之后以创建 Mean 列（第 122 页的图 3.34）。

### 图 3.34 添加均值列

| | 随机化总和 | 总查询和 | 逾期查询和 | 缺失页面和 | 计算偏差和 | 计算资格违规和 |
|---|---|---|---|---|---|---|
| 总和 | 906 | 7565 | 485 | 29 | 163 | 589 |

现在将 CRF 录入响应时间和查询响应时间拖到此均值列，以计算 40 个站点的平均值。最后，将 Monitor 拖到第一个空白列，以生成每个监视器内的总和和平均值（第 122 页的图 3.35）。单击 Done 完成表格。转到红色三角形，然后选择 Script > 将脚本保存到脚本窗口。此脚本可用于创建监视器级数据表加载项（第 122 页的示例代码 3.4）。Script for Monitors.jsl 可从配套网站获取。在此脚本中，我使用刚刚创建的 Tabulate 调用，并添加了 `<<Make Into Data Table( Output Table( "Monitor Summary" ))` 以将数据输出到名为 Monitor Summary 的数据表。表格 `<< Close Window` 在创建数据表后关闭 Tabulate 输出窗口。行 `dtm = Data Table( "Monitor Summary" )` 创建一个引用，以便更轻松地引用我们的新数据表。后续行应与之前的示例类似：我们为查询创建两个风险指标，并使用 Distribution 对其进行汇总。请注意，在引用某些变量时，我们使用 Name 函数。这是必要的，用于屏蔽括号，使其不被解释为公式的一部分。可以进行任意数量的分析；鼓励用户修改 Script for Monitors.jsl 以在创建自己的加载项之前添加汇总图表（第 123 页的图 3.36）。

### 图 3.35 监视器级手动输入的风险指标

| 监视器 | 随机化总和 | 总查询和 | 逾期查询和 | 缺失页面和 | 计算偏差和 | 计算资格违规和 | 查询响应时间均值 | CRF 录入响应时间均值 |
|---|---|---|---|---|---|---|---|---|
| 监视器 A | 131 | 1119 | 48 | 1 | 13 | 58 | 5.840 | 3.951 |
| 监视器 B | 136 | 1325 | 76 | 1 | 13 | 40 | 5.674 | 3.780 |
| 监视器 C | 69 | 417 | 26 | 3 | 16 | 46 | 4.419 | 1.529 |
| 监视器 D | 94 | 221 | 39 | 1 | 8 | 44 | 3.951 | 0.701 |
| 监视器 E | 57 | 504 | 33 | 1 | 12 | 47 | 4.645 | 2.416 |
| 监视器 F | 79 | 412 | 32 | 3 | 17 | 41 | 10.289 | 2.894 |
| 监视器 G | 91 | 1207 | 39 | 0 | 10 | 61 | 5.894 | 0.897 |
| 监视器 H | 34 | 247 | 37 | 3 | 8 | 54 | 5.933 | 0.837 |
| 监视器 I | 91 | 702 | 56 | 2 | 16 | 77 | 8.306 | 4.922 |
| 监视器 J | 81 | 722 | 39 | 1 | 14 | 65 | 5.064 | 0.644 |
| 监视器 K | 33 | 756 | 45 | 2 | 10 | 37 | 6.382 | 6.294 |
| 监视器 L | 43 | 451 | 32 | 1 | 10 | 39 | 4.297 | 4.954 |

### 示例代码 3.4 在监视器级创建数据表和分析的脚本

```
Names Default To Here( 1 );
dt = Current Data Table();
```

```
// Tabulate to calculate summaries at Monitor Level
table = dt << Tabulate( // setting reference for tabulate platform
Add Table(
Column Table(
Analysis Columns( :Randomized, :Total Queries, :Overdue Queries, :Missing Pages,
:Computed Deviations, :Computed Eligibility Violations)
),
Column Table(
Analysis Columns( :Query Response Time, :CRF Entry Response Time ),
Statistics( Mean )
),
Row Table( Grouping Columns( :Monitor ) )
), // Note the comma. If missing will cause an error
<<Make Into Data Table( output Table( "Monitor Summary" ) )
); // Added to save tabular output to data table
```

```
table << Close Window; // Close tabulate summary
dtm = Data Table( "Monitor Summary" ); // Define reference for monitor data table
```

```
// New Variables
name1 = "Average Queries per Randomized Subject";
name2 = "Average Overdue Queries per Randomized Subject";
// Note use of Name() function to mask parentheses in variable name
dtm << New Column( name1, Format( "Fixed Dec", 8, 2 ),
Formula( Name( "Sum( Total Queries )" ) / Name( "Sum( Randomized)" ) ) );
dtm << New Column( name2, Format( "Fixed Dec", 8, 2 ),
Formula( Name( "Sum( Overdue Queries )" ) / Name( "Sum( Randomized)" ) ) );
```

```
// Distribution
dtm << Distribution(
Continuous Distribution( Column( :Average Queries per Randomized Subject ) ),
Continuous Distribution( Column( :Average Overdue Queries per Randomized Subject ) )
);
```

### 图 3.36 用于基于风险的监测的新加载项

![](img/18ac11667c06ef28be00500e68b70893_134_0.png)

### 3.5 最后的想法

在本章中，我希望能够激发分析师和审核人员的想象力，了解 Analyze、Graph 以及 Clinical > 模式发现菜单中提供的各种附加功能。我没有详细阐述的一个主题是使用 Fit Model 平台生成模型的能力，或使用 Modeling and Clinical > 预测模型菜单中包含的工具。例如，我可以使用 Fit Model 拟合泊松模型，包括 log(PatientWeek) 偏移量，以在考虑基于受试者级别捕获的风险指标的不同暴露的同时，模拟不良事件的频率。或者，我可以使用 Modeling > 分区生成二叉树，以根据可用协变量唯一分类站点或国家的风险严重程度类别。最后，Clinical > 预测模型 > 预测建模审查报告可用于定义预测建模“实验”，以在多个预测模型之间进行比较和调整参数，通过从协变量簇中选择代表性变量来减少协变量空间，或应用交叉验证技术来评估模型性能。Clinical > 预测模型 > 预测建模审查中的报告专门针对生命科学中通常见到的宽数据（变量多于观测值）场景设计。

谈到模型，我预计这将是 JMP Clinical 中基于风险的监测（RBM）功能未来发展的一个领域。虽然在风险发生时识别风险当然很有用，但预测风险阈值何时会被超过，以便在安全或质量成为问题之前进行干预，将更加有效（类似于 [5] 中所建议的）。JMP Clinical 的进一步开发将包括随时间汇总风险的功能，以更好地了解风险在临床试验过程中如何变化。此外，还将进行一些工作，将第 4 章和第 5 章中描述的欺诈检测分析结果纳入 RBM 分析和审查中。最后，我们预计用户希望安排定期的 RBM 分析和审查，以与其临床数据库的更新同步。我们设想可以在用户定义的间隔安排审查的功能。当然，用户反馈将决定要实施的功能及其优先级。

### 参考文献

- 1 TransCelerate BioPharma Inc. (2013). 立场文件：基于风险的监测方法。可于：http://transceleratebiopharmainc.com/。
- 2 Mahalanobis PC (1936). 统计学中的广义距离。印度国家科学院院刊 2: 49–55。
- 3 TransCelerate BioPharma Inc. (2014). 基于风险的监测更新 – 第 I 卷。可于：http://www.transceleratebiopharmainc.com/wp-content/uploads/2014/01/TransCelerate-RBM-Update-Volume-I-FINAL-27JAN2014.pdf
- 4 International Conference of Harmonisation. (1995). E3：临床研究报告的结构和内容。可于：http://www.ich.org/fileadmin/Public_Web_Site/ICH_Products/Guidelines/Efficacy/E3/Guideline.pdf
- 5 Pogue JM, Devereaux PJ, Thorlund K & Yusuf S. (2013). 集中统计监测：检测临床试验中的欺诈行为。临床试验 10: 225-235。





# 4. 在临床试验中心检测欺诈

- 4.1 引言 .................................................................... 127
- 4.2 研究访视 ........................................................................ 129
- 4.2.1 工作日和节假日 ................................................ 129
- 4.2.2 研究排期 ............................................................ 136
- 4.3 在临床试验中心收集的测量值 .................... 144
- 4.3.1 无变异性的测试 ................................................ 144
- 4.3.2 重复的测量组 .................................... 148
- 4.3.3 数字偏好 .............................................................. 154
- 4.3.4 欺诈检测菜单的简短插曲 ......... 157
- 4.4 多变量分析 ........................................................... 164
- 4.4.1 多变量内点和外点 ...................................... 164
- 4.4.2 临床试验中心内受试者的层次聚类 ... 168
- 4.5 结语 ...................................................................... 175
- 参考文献 ................................................................................... 176

## 4.1 引言

临床试验中的欺诈被认为很少见，但由于以前缺乏或仅有有限的诊断工具和培训，以及对负面宣传的担忧，其患病率可能被低估 [1]。然而，文献中存在多起欺诈活动的实例。在一项考察饮食干预对降低心血管死亡风险效果的试验中，发现了被认为的不当行为 [2]。在未能获得手稿作者配合以解决被认为的不一致之处后，对数据进行了详细分析，发现试验各组间基线特征和数字偏好存在重大差异 [3]。在国家外科辅助乳腺和肠道项目中，发现蒙特利尔一家临床试验中心的约 100 名患者不符合资格；患者数据已被操纵，使其看起来符合入组标准 [1,4]。由调查人员在南非对一项肿瘤试验的结果进行了审查，这些调查人员仅获得了高剂量化疗患者四分之三的数据。根据现有信息，审查人员发现资格标准记录不当，且无知情同意证据 [4]。在一项大型心血管试验中，196 个中心中有 9 个（涉及近 1,000 名患者）被发现伪造了试验数据的各个方面；作者引用了其他几项心血管研究中的更多欺诈实例 [5]。

科学研究中的其他欺诈实例包括缺乏合适对照的病例研究中的数据操纵；该研究将麻疹、腮腺炎和风疹疫苗与自闭症联系起来 [6]。在国家心脏、肺和血液研究所赞助的多中心动物研究中，一个实验室被发现存在数据造假 [7]。使用白鼠和黑鼠进行的移植免疫学研究是由一名研究人员进行的，其最佳的黑鼠到白鼠皮肤移植示例是使用永久性墨水标记笔的结果 [8]。肿瘤研究的基因组数据被认为无法重复，或许仅是因为数据和方法在公共领域中可用才被发现 [9–11]。两篇近期出版物描述了生命科学和生物医学文献中学术撤稿率高于预期，通常是由于欺诈或涉嫌欺诈 [12,13]。

除了文献，我们可能对试验不当行为有第一手了解，或听说过同事的经历。例如，一位同行统计学家曾向我讲述过一起临床试验，其中某个中心某特定数据采集员检索的数据是伪造的。每次访视都需要进行多次测量，而该采集员使用每次访视中收集的单次实际测量值随机生成数值来完成每组数据。

幸运的是，即使存在错误或被操纵的数据，试验的完整性通常也能得到保全，这多归功于研究药物的随机化和盲法，或者因为异常仅限于少数中心 [1,4,14–16]。此外，识别和记录欺诈可能是一个漫长且昂贵的过程，一旦启动，就可能损害研究机构的形象和声誉 [2,4,6,11]。因此，如同第 1 章一样，我问，为什么要费心寻找欺诈呢？朱莉·雅各布斯不幸去世提醒我们，要保护研究参与者的福祉 [10]。如果包括检测潜在欺诈数据的方法在内的数据质量分析能够及时且频繁地应用，问题就能及早发现和解决，从而可能限制任何严重后果。虽然这是推测，但也许这种主动努力加上有限的不当行为，如果被发现的不当行为被公开，将限制赞助商的负面形象。

第 4 章和第 5 章分别总结了用于识别中心或受试者实施欺诈的各种图形和统计方法。在逐一分析示例时，您会发现，在许多情况下，关于某项特定发现是源于恶意意图、粗心大意还是其他质量问题——或者异常结果是否有完全合理的解释——并没有非黑即白、是或否的答案！特定治疗领域的背景知识或对特定研究测试或程序的了解有助于解释任何数据异常，但正如 Evans 指出的，某项发现是否真正属于欺诈的答案很可能超出研究数据库，通常需要与研究中心进行进一步的沟通和调查 [17]。然而，检测数据中的异常模式是指导研究监查员开展日常工作的有用手段，以便更好地利用他们的时间 [14]。下面，我描述了

检查研究排期各个方面的分析（“4.2 研究访视”，第 129 页）、在研究中心收集的发现分析（“4.3 在临床试验中心收集的测量值”，第 144 页），以及可能利用受试者所有可用数据（包括其不良事件、病史和合用药物）的分析（“4.4 多变量分析”，第 164 页）。一般来说，临床试验数据结构高度规范，使用 CDISC 时该结构是已知的。此外，人类不擅长编造真实的数据；我们将在接下来的页面中利用这些事实 [1, 17, 18]。我下面描述的大部分分析位于 Clinical Starter 的 **欺诈检测** 菜单中。请注意：与第 2 章和第 3 章中用于基于风险的监测、显示 **尼卡地平** 试验中心全球覆盖范围的示例不同，本书其余部分显示属于美国的中心（原始且正确的国家规范）。

## 4.2 研究访视

### 4.2.1 工作日和节假日

有时我们过于沉浸于临床试验的日常运营活动，以至于忘记进行一些更明显的数据检查。那些看似不太可能有成果的数据清理活动——因为“我不敢相信他们会这样做”或“他们不可能搞砸这个”——始终值得执行，尤其是当它们实现起来很简单时。当有人伪造或操纵数据时，有许多方面需要考虑，以便不当行为不被发现；一个细节可能被忽略，或者其他方面可能根本没有被考虑。例如，考虑访视日期本身。当然，我们可能有验证检查以确保对于所有 k 值，访视 (k-1) 发生在访视 k 之前，但我们有多少次会费心去检查实际日期的意义呢？

临床试验在现实世界中进行，并受制约于支配它们的力量，即使是那些看似不如所研究疾病重要的力量。考虑周末和节假日，并问自己以下问题。试验参与者在重大节假日出现参加研究访视的可能性有多大？医生办公室在周六或周日会开门吗？现在考虑自然灾害。飓风造成重大洪水、扰乱供应链和旅行后，临床试验中心立即进行访视的可能性有多大？在一个不具备应对这种罕见情况的地区，下了一英尺大雪的暴风雪又如何？过去关于猪流感或禽流感等公共卫生事件，或其他可能将医疗资源耗尽的疫情又如何？位于这些地区的研究中心的排期不受影响的可能性有多大？

**工作日和节假日** 报告检查收集人口学特征和病史的日期（CDISC 变量 DM.DMDTC 和 MH.MHDTC，分别），以及研究访视发生的日期（SV.SVSTDTC 和 SV.SVENDTC 之间及包括的日期）。如果研究访视（SV）领域不可用，则会收集所有 CDISC 发现领域以识别记录测量值或采集标本的日期集合（xx.xxDTC，其中 xx 指特定 CDISC 领域）。一般来说，该分析将识别访视发生的星期几，以及访视是否与重大



美国或加拿大的节假日，尽管圣诞节或元旦等某些节假日更具普遍性，并应用于每个站点。节假日的标记取决于临床站点所在的国家。例如，美国的感恩节（11月的第四个星期四）仅会为美国境内的站点标记。虽然起初这可能看起来有限制，但用户可以使用**添加节假日或事件**为特定国家或一组国家定义自定义节假日和事件（例如，恶劣天气）。我稍后将详细介绍此特定功能。目前，我们将回顾**尼卡地平**的示例；单击**工作日和节假日 > 运行**。此报告没有选项，除了应用筛选器以将分析子集化到特定研究人群或一组受试者。

结果在第131页的图4.1中以**分布**平台的直方图形式呈现。汇总了以下变量：节假日、工作日、国家、研究站点标识符和日期标签（收集人口统计学或病史的日期，或就诊日期）。如果根据SV域确定就诊跨越多天，则就诊天数使用日期标签区分为开始天、结束天和中间天；否则，单日就诊列为就诊开始日期。此分析可用的下钻功能允许用户对异常就诊**显示受试者**或**受试者概况**。使用**创建受试者筛选器**将后续分析子集化到具有异常就诊的受试者，或根据其他变量的可用数据**聚类受试者**。**数据筛选器**允许分析人员按众多标准子集化直方图；可以通过单击**与**或**或**将其他变量添加到筛选器中。请注意，工作日的直方图显示一周各天的分布相当均匀。考虑到这些日程经历了蛛网膜下腔出血（SAH），周末出现就诊并不罕见。然而，对于某些治疗领域的临床试验，周末出现就诊的可能性可能极低。在这些情况下，如果周末确实有就诊，则可能不常见或非常罕见。但是，我们如何快速查看每个站点的结果呢？一种可能性是使用**分析 > Y对X拟合**生成列联表。或者，我们是否可以利用**数据筛选器**红色三角形菜单下的**动画**功能。首先，单击工作日的红色三角形，然后**排序方式 > 默认**，以便在逐个站点子集化直方图时，一周的天数不按频率排序。然后，打开**动画**功能以在**数据筛选器**中打开**动画控件**（第132页的图4.2）。单击筛选器中研究站点标识符周围的轮廓框，以便将动画应用于临床站点（选中时应变为蓝色，如图所示）。将日期标签也使用**与**添加到**数据筛选器**中可能很有价值，以便您可以将日期专门子集化到发生就诊的日期。

## 图4.1 工作日和节假日的分布

![](img/18ac11667c06ef28be00500e68b70893_142_0.png)

## 图4.2 高亮显示研究站点标识符的数据筛选器

![](img/18ac11667c06ef28be00500e68b70893_143_0.png)

单击“播放”按钮将依次遍历站点列表，将直方图结果子集化到选定的中心。现在，您只需留意任何异常模式。一般来说，似乎没有任何研究中心周六或周日过多。然而，让我们执行一个测试，以查看就诊天数的分布是否因研究中心而异。在**数据筛选器**中单击**清除**以删除任何子集化，然后在**数据筛选器**中将记录子集化到就诊开始日期。现在转到**表格 > 子集 > 确定**。此操作将为工作日和**节假日**报告提供结果的不可见数据表子集化到对应于研究就诊（就诊开始日期）的记录。现在转到**分析 > Y对X拟合**，并将**工作日**设置为**Y，响应**，将**研究站点标识符**设置为**X，因子**；单击**确定**。将提供马赛克图、列联表和卡方检验（第133页的图4.3）。

基于p值为1，临床站点与工作日之间显然没有关系，尽管从马赛克图的图形描述中这相当明显。执行类似的练习以评估节假日标志的分布是否在研究就诊的临床站点之间有所不同。您会注意到一个显著的p值。但是，如果您评估预期单元格计数（通过红色三角形），您会注意到许多值小于5，这对渐近统计检验的有效性提出了质疑。一般来说，如果对本测试或任何测试的适当性有疑问，请咨询统计学家。顺便说一句，马赛克图可从**图形 > 图形构建器**获得。

## 图4.3 按研究站点标识符划分的工作日马赛克图

![](img/18ac11667c06ef28be00500e68b70893_144_0.png)

现在我已经演示了工作日和节假日报告的一些默认功能，让我们使用**添加节假日或事件**来识别在恶劣天气事件期间发生的临床就诊。尼卡地平试验的就诊发生在1987年10月至1989年9月之间。我将根据袭击美国的两场重大飓风定义两个恶劣天气事件。第一个是吉尔伯特飓风；它横穿墨西哥湾，于1988年9月16日至19日袭击了中西部各州。第二场飓风雨果于1989年9月21日袭击南卡罗来纳州海岸，并向北移动到伊利湖，于22日消散。单击**添加节假日或事件**将打开第134页图4.4中显示的对话框。用户有能力为事件命名，选择开始和停止日期，并选择受事件影响或庆祝节假日的国家。虽然可以直接将日期键入单元格中（两位数日期，缩写的月份拼写完整，四位数年份），但将光标悬停在单元格左侧会显示一个蓝色三角形，按下它将打开一个日历小部件以更轻松地输入日期（第135页的图4.5）。定义的任何节假日或事件都将应用于所有研究，其中来自所选国家的就诊发生在适当的日期。

## 图4.4 创建节假日或事件对话框

![](img/18ac11667c06ef28be00500e68b70893_145_0.png)

## 图4.5 JMP日历小部件

![](img/18ac11667c06ef28be00500e68b70893_146_0.png)

第134页的图4.4显示了吉尔伯特飓风的条目，我已选择美国作为受飓风影响的国家，因为我的临床站点位于那里。可供选择的国家将基于JMP Clinical中注册的研究。随着研究的添加或数据的更新，一个累积的国家列表将保存到数据库中以方便选择。下面，我将描述如何为尚未添加到此数据库的国家添加事件。

提供所有数据后，单击**创建节假日或事件**将事件保存到数据库。执行相同的练习以添加雨果飓风的事件。运行工作日和节假日，并使用数据筛选器子集化到节假日和就诊开始日期，将提供第136页图4.6中显示的节假日列表。请注意，在吉尔伯特飓风位于美国中西部期间发生了60次临床就诊。进一步调查这些就诊发生的站点（来自研究站点标识符直方图）结合对这些站点位置的了解，将表明是否发生了任何异常情况。列表中没有雨果飓风意味着飓风期间没有发生就诊。




内陆。如果特定事件的数据需要更新，例如更正开始或结束日期，从事件中删除国家，或添加下拉对话框中不可用的国家，用户可以转到 **编辑假日** 或 **事件数据集** 来编辑或向数据表添加相应的记录。

以本地模式运行的用户将维护各自的假日数据库；以服务器模式运行将在所有分析师之间共享假日和事件集。在下一节中，我们将比较每个站点每次访问开始日期的分布与所有其他站点的分布，以识别访问安排中的任何异常模式。

**图 4.6 包括飓风吉尔伯特的假日分布**

![](img/18ac11667c06ef28be00500e68b70893_147_0.png)

### 4.2.2 研究安排

访问日期中可能引起担忧的其他模式包括在计划或预期研究日出现完美或近乎完美的访问出勤率。第 137 页的图 4.7 展示了使用 Buyse 及其合著者 [1] 提供的数据对参考文献 [4] 中图 2 的变体。对于所总结的访问，可疑中心的分布似乎与所有其他中心合并的分布有很大不同。虽然对于受试者较少的站点来说，这可能不算太异常，但研究第 22 天和第 23 天出现小百分比表明，可疑站点有多名受试者入组。虽然遵循研究计划对于了解任何给定时间点的安全性和有效性很重要，但在患者可能因忘记就诊或因其他竞争性优先事项而重新安排就诊的世界中，这种近乎完美的情况似乎不太可能。这种情况将需要与相关站点进行进一步调查。然而，这种近乎完美只是图 4.7（第 137 页）等图表可以突出显示的差异之一。重要差异也可能是由于站点严重偏离计划造成的。在这些情况下，可能需要干预以识别和纠正导致站点表现不佳的因素，从而使收集的数据能够代表预期的时间点。

**图 4.7 门诊就诊发生的研究日分布**

![](img/18ac11667c06ef28be00500e68b70893_148_0.png)

虽然条形图对于比较某个站点特定访问的研究日分布与所有其他站点的分布很有用，但一般来说，临床试验将有许多临床站点和访问需要检查是否存在任何异常发现。在这些情况下，有必要筛选数据库以识别异常的站点-访问组合，尤其是在没有先前迹象表明临床站点研究人员的行为或表现存在问题时。我们可以通过将每个中心视为“可疑站点”并将每个访问的分布与所有其他站点合并的分布进行比较，轻松筛选访问计划。如果有 i 个站点和 j 个访问，这将导致最多 i x j 次比较（允许并非所有访问都会在每个站点发生的可能性）。该分析检查每个访问（SV.VISITNUM）的访问开始研究日（SV.SVSTDY），并将每个站点（DM.SITEID）视为可疑站点。如果 SV.SVSTDY 不可用，研究日将从访问开始日期/时间和受试者参考开始日期/时间（分别为 SV.SVSTDTC 和 DM.RFSTDTC）计算得出。

访问-站点测试集可以使用火山图来总结，以突出重要差异（第 139 页的图 4.8；参考文献 [19] 将这些图应用于不良事件分析）。每个点代表针对特定访问将某个站点与所有其他站点进行比较的统计检验。y 轴表示 –log10(原始 p 值)。要解释第 139 页图 4.8 的 y 轴，请注意 p 值为

| p-value | –log10 刻度 |
|---------|--------------|
| 1 | 0 |
| 0.1 | 1 |
| 0.01 | 2 |
| 0.001 | 3 |
| 0.0001 | 4 |

p 值越小，y 轴上的数字越大；y 可以被视为从特定访问将站点与所有其他站点进行比较得出的 p 值中的小数位数或零的个数。在这里，我们使用 Cochran-Mantel-Haenszel (CMH) 行均值得分统计量，以利用 [20] 第 4 章中描述的研究日的有序性。此外，我们应用标准化中位秩得分，以考虑观察到的研究日可能彼此不等距的可能性。x 轴通常表示正在检验的值，例如均值或比例的差异，或者在二进制数据的情况下，风险比或比值比。由于我们正在比较研究日的分布，我们将使用可疑站点与参考（所有其他站点）在所有研究日之间的最大差异来表示差异。

对于本分析，或任何筛选分析而言，考虑多重比较非常重要。鉴于正在执行的测试数量庞大，某些统计显著结果仅仅是由于偶然性的可能性很高。多重性调整可以以两种方式应用：要么使 p 值变大，要么使应用于每个测试的 alpha 水平变小，以减少假阳性结果的可能性。可以使用火山图轻松应用多重性调整；在考虑 Benjamini 和 Hochberg [21] 的假发现率 (FDR) 方法时，参考线上方或等于参考线的任何原始 p 值均被视为显著。在一组或一组多重检验中被拒绝的原假设中，错误拒绝的预期比例定义为 FDR（通常设置为 0.05）。虽然这种特定的调整方法通常不控制整体家族wise 错误率（可能导致假阳性），但它允许单个比较具有更大的效力。如果应用了更严格的多重性调整，例如 Bonferroni，则将极难识别任何欺诈或质量问题。然而，在存在关于特定站点表现的先验知识的情况下，可以将统计检验的数量限制在该站点，并应用更严格的多重性调整；有兴趣的读者可以查阅 [22] 以了解适当的方法。

**图 4.8 火山图**

![](img/18ac11667c06ef28be00500e68b70893_150_0.png)

**完美计划出勤** 对话框提供的选项有限。首先，分析师可以根据 **筛选** 选项卡中选定的 **分析人群** 中可用的受试者数量，将被视为可疑站点的站点数量限制起来（默认值 = 5）。最后，取决于每个站点可用于分析的最小受试者数量，用于比较访问分布的渐近检验可能不合适。可用基于重采样的 MH 精确检验，用户可以自由指定用于计算 p 值的 Monte Carlo 样本数量（默认值 = 5000）。对于有兴趣从 SAS 文档中获取更多详细信息的用户，精确检验的对话框选项在 PROC FREQ 中应用 EXACT MHCHI / MC n = 5000。

假设有足够的样本量使渐近检验合适，请单击 **完美计划出勤** 的 **运行** 来分析 **尼卡地平** 数据（第 141 页的图 4.9）。结果并不十分显著。大多数点集中在 (0,0) 附近，尽管由于非常小的差异以及应用的一些抖动以便于选择点，这些点存在一些变异性。这意味着研究日分布之间几乎没有差异（相应的 p 值接近 1）。只有一个站点-访问组合似乎具有统计显著性，p 值为 10^-129。选择该点并单击 **访问条形图** 下钻将生成第 142 页的图 4.10，以比较以站点 39 作为可疑站点的访问 1 的分布。将鼠标悬停在研究日 -1 的红色条形上会告诉您，5.88% 的这些访问发生在这一天。尽管具有统计显著性，但此结果似乎几乎无关紧要。条形图背后的数据可通过转到红色三角形菜单 **脚本 > 数据表窗口** 进行审查。您会注意到，在总共 17 次访问中，只有一次访问发生在研究日 -1。在这种情况下，与研究日 -1（通常是给药前一天）相关的数据可能是数据录入错误（鉴于访问 1 的所有其他值都发生在研究日 1），这至少应导致对该站点提出查询。

然而，单元格的预期样本量可能非常小，使得选择渐近检验变得可疑。无论是否具有统计显著性，现有证据都无法证实站点存在任何不当行为或粗心大意。然而，一般来说，如果此分析（或任何分析）旨在作为不当行为的证据，则应应用适当的分析。可以从对话框中选择精确选项来对所有站点-访问组合执行分析，尽管这可能需要相当长的时间才能完成。另一种可能性是，直接使用提供条形图的数据表窗口。转到 **分析 > 拟合 Y 与 X**，将访问开始研究日设置为 **Y, 响应**，标签设置为 **X, 因子**，频数计数设置为 **频数**。生成的分析（第 143 页的图 4.11）显示一个 p 值，在对 530 个测试应用 FDR 调整时，该 p 值可能不显著。数字 530 是通过使用 **Ctrl-A** 从第 141 页图 4.9 的火山图中选择所有点并单击 **显示站点** 来获得的，以打开一个包含 530 行的数据表。从这个表中，我们可以了解到，受试者在医院的每一天都对应 **尼卡地平** 研究中的一次新访问。



### 图 4.9 完美计划出席火山图

![](img/18ac11667c06ef28be00500e68b70893_152_0.png)

### 图 4.10 可疑站点39第1次访视的研究天数分布

![](img/18ac11667c06ef28be00500e68b70893_153_0.png)

### 图 4.11 可疑站点39第1次访视研究天数的列联表分析

### 按标签研究站点标识符=39、访视编号=1、访视名称=访视1的访视开始研究天数列联表分析

Freq: 频数计数

### 马赛克图

### 列联表

| | -1 | 1 | |
|---|---|---|---|
| 计数 | | | |
| 总百分比 | | | |
| 列百分比 | | | |
| 行百分比 | | | |
| 非站点39 | 0 | 885 | 885 |
| | 0.00 | 98.12 | 98.12 |
| | 0.00 | 98.22 | |
| | 0.00 | 100.00 | |
| 站点39 | 1 | 16 | 17 |
| | 0.11 | 1.77 | 1.88 |
| | 100.00 | 1.78 | |
| | 5.88 | 94.12 | |
| | 1 | 901 | 902 |
| | 0.11 | 99.89 | |

### 检验

| N | DF | -LogLike | RSquare (U) |
|---|---|---|---|
| 902 | 1 | 4.0008527 | 0.5127 |

| 检验 | ChiSquare | Prob>ChiSq |
|---|---|---|
| 似然比 | 8.002 | 0.0047* |
| Pearson | 52.117 | <.0001* |

| Fisher精确检验 | 备择假设概率 |
|---|---|
| 左侧 | 0.0188* Prob(访视开始研究天数=1) 对标签=非站点39 大于站点39 |
| 右侧 | 1.0000 Prob(访视开始研究天数=1) 对标签=站点39 大于非站点39 |
| 双侧 | 0.0188* Prob(访视开始研究天数=1) 在标签之间存在差异 |

## 4.3 临床站点收集的测量

### 4.3.1 无变异性的测试

我们之前的讨论集中在研究排程过程中可能出现的异常结果上。在此，我们将关注通过患者执行的各种测试、程序和检查，或填写的问卷在研究站点收集的数据。换句话说，这些数据来自评估参与者健康状况的计划评估，以及表明患者是否从所接受的治疗中获益的结果。在CDISC中，这些数据来自发现域。发现域的示例包括心电图测试结果（EG）、生命体征（VS）、实验室测量（LB）和体格检查（PE）；当然，还有许多其他域。

欺诈行为和其他严重质量问题可能仅限于单个或少数几个临床站点。我们检测异常数据的能力可能取决于某个站点的数据与其余站点的差异程度，如我们在4.2.2节中对访视排程的分析所示。此类信号可能包括不同时间段的响应率或趋势差异，或变量之间的异常或非典型关联。虽然在任何给定时间点编造血压读数可能很容易，但时间效应以及其他变量与这种伪造测量之间的关系很难解释。我将在4.3.3节和4.3.4节中描述站点间发现域的一些比较。然而，4.3.1节和4.3.2节的方法不依赖于跨站点比较数据，除非是命中频率方面。

在本节中，我们讨论随时间反复测量且无变异性的测试或程序。鉴于生物系统对各种刺激的敏感性，此类情况极不可能发生。例如，众所周知，即使在非常短的时间跨度内测量，心电图测量也具有极高的变异性；推荐的分析方法是对至少3次测量取平均值以减少误差[23]。其他测量，如眼内压，具有自然的昼夜节律，应在利用此类测量的试验设计和分析中予以考虑（如青光眼试验）[24]。常量发现报告查找特定受试者在研究过程中特定测试结果未发生变化的所有实例。但是，根据收集的数据，常量值集可以在位置（xx.xxLOC）、方法（xx.xxMETHOD）、体位（xx.xxPOS）、标本（xx.xxSPEC）或计划时间点（xx.xxTPT）范围内进行检查。例如，在眼科学研究中，许多发现域的结果可能针对右眼或左眼报告，其中xx.xxLOC = OD或OS。在此，常量测试将分别针对每只眼睛、在受试者范围内确定。

对于数值数据，查找常量测试只需查找方差（或标准差）为零的所有变量即可。对于字符数据，例如问卷的结果，某个特定值将有100%的时间出现。在对话框中，用户可以选择在所有可用发现域中分析标准单位的数值结果（xx.xxSTRESN）、标准单位的字符结果（xx.xxSTRESC）或原始单位的结果（xx.xxORRES）。请注意，虽然xx.xxORRES和xx.xxSTRESC都是字符变量，但分析可能提供不同的结果。例如，xx.xxORRES可能详细描述特定异常，而xx.xxSTRESC可能仅列为正常/异常。第145页的图4.12显示了尼卡地平标准单位数值结果的分析。

在胆红素的实验室测试结果选项卡中，似乎有45名受试者从进入试验到退出试验期间其数值未发生变化。选择直方图的这部分并单击显示受试者以打开结果数据表；右键单击标准数值发现频数并转到排序 > 升序。根据最后一行，受试者81010有四次胆红素报告为0.00099990003333 mmol/L。虽然不寻常，但这些结果不一定表明正在发生欺诈行为，特别是因为这些发现分布在众多站点。但是，需要解释。也许某些实验室测试随时间变化很小，或者受试者81010的特定值表明已达到检定的下限（合理，因为许多其他受试者也有这些特定值）。这当然是一个利用对研究程序的了解和熟悉来解释这些发现的地方。此外，尽管如第147页图4.13所示存在45名胆红素恒定的受试者，但大多数受试者的重复值仅出现两次后即退出。重复值的实例较少可能更合理和可接受，尽管对观察到的重复值频率的容忍度可能因正在调查的每个程序而异。作为另一个示例，使用显示受试者打开受试者31001的12个恒定实验室测试数据表（第148页图4.14）。虽然所有实验室测试值仅重复两次，但对于单个受试者来说，这是一组相当大的重复测量，这可能表明存在重复记录（4.3.2节）。

### 图 4.12 无变异性的实验室测试结果

![](img/18ac11667c06ef28be00500e68b70893_156_0.png)

上述结果可能突出显示调查人员在CRF中向前携带数据的情况，识别出未校准的设备或持续达到检定限值的个人，或指出那些仅为了快速完成而非准确填写问卷或日记的研究受试者。此类结果也可能突出显示赞助商在CRF设计方面的某些缺陷。例如，考虑在每次研究访视时进行的体格检查。对于每个身体系统，临床医生可能会报告检查是正常还是异常，如果异常，则列出特定异常。以这种方式收集数据使赞助商能够随时间汇总异常率。然而，异常可能非常罕见，以至于通常没有结果可报告；汇总表或清单可能描述所有受试者在试验的每次访视中均正常。这导致需要筛选大量数据才能找到任何有趣的（即：有问题的）内容。此外，如果这些自发发生的异常被认为具有临床意义，则可能需要将其报告为不良事件。现在，研究团队处于跨CRF域执行一致性检查的位置。对于此类检查，也许更直接的方法是记录已执行检查，但将具有临床意义的异常报告为不良事件。这减少了收集的数据量，并消除了跨域一致性检查的需要。




### 4.3.2 重复测量集

### 图 4.13 胆红素的恒定发现

| | 唯一受试者标识符 | 研究中心标识符 | 计划组描述 | 国家 | 实验室检查或检验名称 | 标准单位中的数值结果/发现 | 发现的标准单位频率 |
|---|---|---|---|---|---|---|---|
| 1 | 11032 | 01 | 安慰剂 | 美国 | 胆红素 | 0.0053328 | 2 |
| 2 | 121003 | 12 | NIC 15 | 美国 | 胆红素 | 0.001998800 | 2 |
| 3 | 121004 | 12 | 安慰剂 | 美国 | 胆红素 | 0.0043329 | 2 |
| 4 | 121012 | 12 | NIC 15 | 美国 | 胆红素 | 0.0022303101 | 2 |
| 5 | 1610021 | 14 | NIC 15 | 美国 | 胆红素 | 0.000999999 | 2 |
| 6 | 1610122 | 16 | NIC 15 | 美国 | 胆红素 | 0.0009999 | 2 |
| 7 | 181002 | 18 | NIC 15 | 美国 | 胆红素 | 0.0016665 | 2 |
| 8 | 191001 | 19 | 安慰剂 | 美国 | 胆红素 | 0.0016665 | 2 |
| 9 | 201001 | 20 | NIC 15 | 美国 | 胆红素 | 0.0016665 | 2 |
| 10 | 2101001 | 20 | 安慰剂 | 美国 | 胆红素 | 0.00066666 | 2 |
| 11 | 21005 | 02 | 安慰剂 | 美国 | 胆红素 | 0.0006666 | 2 |
| 12 | 21016 | 02 | 安慰剂 | 美国 | 胆红素 | 0.0013332 | 2 |
| 13 | 21028 | 02 | NIC 15 | 美国 | 胆红素 | 0.0013332 | 2 |
| 14 | 28016 | 28 | 安慰剂 | 美国 | 胆红素 | 0.0009999 | 2 |
| 15 | 2820304 | 28 | 安慰剂 | 美国 | 胆红素 | 0.0013332 | 2 |
| 16 | 2820304 | 28 | NIC 15 | 美国 | 胆红素 | 0.00066665 | 2 |
| 17 | 282063 | 28 | 安慰剂 | 美国 | 胆红素 | 0.0016665 | 2 |
| 18 | 31008 | 03 | NIC 15 | 美国 | 胆红素 | 0.0013332 | 2 |
| 19 | 31011 | 03 | 安慰剂 | 美国 | 胆红素 | 0.0006666 | 2 |
| 20 | 31018 | 03 | 安慰剂 | 美国 | 胆红素 | 0.0019998000 | 2 |
| 21 | 31022 | 03 | 安慰剂 | 美国 | 胆红素 | 0.000999999 | 2 |
| 22 | 3102808 | 39 | NIC 15 | 美国 | 胆红素 | 0.00166685 | 2 |
| 23 | 401001 | 40 | 安慰剂 | 美国 | 胆红素 | 0.0016665 | 2 |
| 24 | 41013 | 04 | NIC 15 | 美国 | 胆红素 | 0.0016665 | 2 |
| 25 | 41025 | 04 | NIC 15 | 美国 | 胆红素 | 0.0016665 | 2 |
| 26 | 452011 | 45 | NIC 15 | 美国 | 胆红素 | 0.002729727 | 2 |
| 27 | 710004 | 06 | NIC 15 | 美国 | 胆红素 | 0.000999999 | 2 |
| 28 | 81022 | 08 | NIC 15 | 美国 | 胆红素 | 0.0013332 | 2 |
| 29 | 91015 | 09 | 安慰剂 | 美国 | 胆红素 | 0.0009999 | 2 |
| 30 | 91021 | 09 | 安慰剂 | 美国 | 胆红素 | 0.003996 | 2 |
| 31 | 101012 | 10 | 安慰剂 | 美国 | 胆红素 | 0.0016665 | 3 |
| 32 | 11042 | 01 | 安慰剂 | 美国 | 胆红素 | 0.0018665 | 3 |
| 33 | 131021 | 14 | 安慰剂 | 美国 | 胆红素 | 0.000999999 | 3 |
| 34 | 141028 | 14 | NIC 15 | 美国 | 胆红素 | 0.0009999 | 3 |
| 35 | 141031 | 14 | 安慰剂 | 美国 | 胆红素 | 0.0016665 | 3 |
| 36 | 141055 | 14 | 安慰剂 | 美国 | 胆红素 | 0.0016665 | 3 |
| 37 | 221012 | 22 | 安慰剂 | 美国 | 胆红素 | 0.00099999 | 3 |
| 38 | 231020 | 23 | 安慰剂 | 美国 | 胆红素 | 0.00099999 | 3 |
| 39 | 2820202 | 28 | 安慰剂 | 美国 | 胆红素 | 0.000999999 | 3 |
| 40 | 282042 | 28 | 安慰剂 | 美国 | 胆红素 | 0.0009999 | 3 |
| 41 | 291004 | 29 | NIC 15 | 美国 | 胆红素 | 0.0013332 | 3 |
| 42 | 322001 | 32 | NIC 15 | 美国 | 胆红素 | 0.0009999 | 3 |
| 43 | 441008 | 44 | 安慰剂 | 美国 | 胆红素 | 0.0013468535 | 3 |
| 44 | 461013 | 46 | 安慰剂 | 美国 | 胆红素 | 0.0013332 | 3 |
| 45 | 810100 | 68 | NIC 15 | 美国 | 胆红素 | 0.00099999 | 4 |

### 图 4.14 受试者 31001 的恒定实验室检验

| 唯一受试者标识符 | 研究中心标识符 | 计划组描述 | 国家 | 实验室检查或检验名称 | 标准单位中的数值结果/发现 | 标准数值发现的频率 |
|---|---|---|---|---|---|---|
| 10101 | 03 | 安慰剂 | 美国 | 碱性磷酸酶 | 55 | 2 |
| 10101 | 03 | 安慰剂 | 美国 | 天门冬氨酸氨基转移酶 | 11 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | 胆红素 | 0.0006666 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | 钙 | 2.125 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | 肌酸激酶 | 69 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | 葡萄糖 | 0.7071000000 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | 二氧化碳分压 | 4021 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | 氧分压 | 14064 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | 磷酸盐 | 1.2970003230 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | 蛋白质 | 6.998999939 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | 尿素 | 0.12537 | 2 |
| 31011 | 03 | 安慰剂 | 美国 | pH | 7.46 | 2 |

在上一节中，我们识别了在临床试验过程中患者体内无变异性的检查或操作。在本节中，我们使用**重复记录**报告查找一组检查，其中所有值在临床站点中至少重复出现两次。术语"记录"是什么意思？就我们的目的而言，记录是指在同一 CDISC 发现领域中，在同一就诊和时间（如适用）编号下报告的一组检查，这通常涵盖 CRF 页面上的单个面板。例如，一组生命体征测量值（存储在 SDTM VS 领域中）可能会为受试者收集（第 148 页的表 4.1）。

### 表 4.1 生命体征重复记录示例

| 就诊 | 收缩压 | 舒张压 | 心率 |
|---|---|---|---|
| 就诊 1 | 140 mmHg | 80 mmHg | 84 bpm |

鉴于我们预期任何给定变量的重复测量之间存在一些变异性，在受试者内部或同一临床站点的不同受试者之间发现完全相同的测量值集合将是极不寻常且不太可能的。两个受试者之间的多次命中可能表明这些受试者之间复制了 CRF 页面。更糟糕的是，大量多次命中可能会识别出虚构的受试者。受试者内部的命中会识别出"前向携带"或数据传播问题，类似于上一节中描述的问题（例如，如果研究者忘记执行与特定 CRF 面板相关的检查），或者它们可能表明受试者实际上未发生的一项或多项就诊，特别是如果针对特定一组就诊在多个领域中存在重复项 [18]。

**重复记录**报告允许用户在所有可用的发现领域中分析标准单位中的数值结果（xx.xxSTRESN）、标准单位中的字符结果（xx.xxSTRESC）或原始单位中的结果（xx.xxORRES）。如果选定，两个选项会减少报告的集合或集合内值的数量。**忽略受试者内的重复记录**将删除每组重复记录中同一受试者的多次出现。如果一组重复记录完全基于一个受试者，则会删除这些组。**当协变量不匹配时忽略重复记录**将限制重复记录组，其中就诊编号（xx.VISITNUM）、位置（xx.XLOC）、方法（xx.XMETHOD）、体位（xx.XPOS）、标本（xx.XSPEC）和计划时间点（xx.XTPT）匹配。后一选项默认被选中。单击**运行**以生成尼卡地平临床试验的分析，**生命体征**选项卡将在图 4.15（第 149 页）中显示。

### 图 4.15 生命体征重复记录的分布

![](img/18ac11667c06ef28be00500e68b70893_160_0.png)

图 4.15（第 149 页）。此图显示了许多站点中大量收缩压、舒张压和心率集合。例如，站点 40 有 399 条记录有助于构成重复记录集合。使用**数据筛选器**将直方图子集化到此站点，并打开重复 ID 直方图上的**频率**大纲框，显示这 399 条记录包含在 185 个不同的重复集合中。重复 ID 是系统生成的标识值，用于引用唯一测量值集合。**清除数据筛选器**，转到重复 ID 的红色三角形，并单击**排序方式 > 按计数升序**。单击重复 ID 243，然后单击**显示重复项**（图 4.16，第 150 页）。请注意，第二行至第六行是同一受试者在就诊 1 中的记录，第一组测量在 12:20 进行，最后一组测量在 17:00 进行。我们已识别出五组在 4.5 小时期间记录相同值的测量值。





## 图 4.16 重复 ID 243 的生命体征

![](img/18ac11667c06ef28be00500e68b70893_161_0.png)

另一个示例是，选择患者 401029 并单击“显示重复项”（图 4.17，第 151 页）；数据表包含 43 条记录，因为单击“显示重复项”将打开该特定受试者所贡献的重复 ID 的所有记录。如果有兴趣仅查看受试者 401029 的记录，请改为单击“显示受试者”。在这种情况下，当子集化到该特定个体时，某些记录可能没有任何重复项。要查看该受试者有多条记录的重复 ID，请将“唯一受试者标识符”添加到“数据筛选器”中，并子集化到该受试者。包含多条记录的重复 ID 将显示 401029 的体内重复实例。

## 图 4.17 涉及患者 401029 的重复生命体征

![](img/18ac11667c06ef28be00500e68b70893_162_0.png)

任何两个（或少量）受试者之间出现大量重复项，可能表明页面在患者之间被复制。虽然可以查看第 151 页图 4.17 的数据表来了解是否发生了这种情况，但以图形方式检查要容易得多。从数据表中，单击“图形 > 图形构建器”。将“收缩压”拖动到 Y，将“访视编号”拖动到 X（请务必右键单击访视编号旁的蓝色符号并将其更改为“序数”），并将“唯一受试者标识符”拖动到“分组 X”。单击图标栏中的“平滑曲线”。将“舒张压”拖动到 Y 轴的下半部分（图 4.18，第 152 页）。然后对“心率”执行相同操作。在控制面板中单击“完成”以获取第 153 页的图 4.19。比较各受试者之间各参数的点和非参数曲线，是识别任何存在多个共享重复项的受试者组的简单方法。根据第 153 页的图 4.19，似乎没有任何受试者与受试者 401029 在生命体征测量方面共享众多相似之处。

## 图 4.18 涉及患者 401029 的重复生命体征的血压散点图

![](img/18ac11667c06ef28be00500e68b70893_163_0.png)

## 图 4.19 涉及患者 401029 的重复生命体征散点图

![](img/18ac11667c06ef28be00500e68b70893_164_0.png)

虽然重复记录不常见，但同一记录可能出现在受试者之间或受试者内部。随时间变化很小的数据可能受益于不同的采集方式（参见上一节中关于体检异常的讨论）或采集频率，例如每次访视一次或每次研究一次（例如，在成人临床试验过程中，身高改变的可能性有多大？）。但是，如果记录在临床站点的多个受试者之间重复，或在患者内部的多次访视或时间点之间重复，那么这当然值得进一步调查，特别是当组成重复记录的测试数量较多时（例如包含十几项或更多测试的实验室检查面板），或者当重复记录中的数据预计会高度可变时（例如心电图）。请注意，测试集是根据发现领域内执行的所有测试确定的。这意味着，如果在特定时间或访视未测量某项或某些测试，则这些测试的值将在重复集中显示为缺失（也应存在）。这一事实可能有助于解释为什么“实验室测试结果”选项卡上存在多个重复项。检查受试者 321040 的记录，该受试者向 4 个重复 ID 贡献了 8 条记录，结果显示除了血细胞比积外，所有实验室测试结果均缺失。换句话说，该个体的重复项仅基于非缺失的血细胞比积值。这些发现可能引发这样一个问题：在这些时间点采集的血液样本中，是否只报告了血细胞比积值。此类情况可能表明站点或供应商在报告不完整的测试结果时存在质量问题，或者数据集的行将测试集无意中拆分为非预期的较小集。最后，不要让自己认为重复次数较少的重复 ID 就不是什么重要的发现。例如，运行重复记录报告，且“当协变量不匹配时忽略重复记录”选项未勾选。单击重复 ID 12 的“显示重复项”，即可查看一组恰好相隔一天重复的 26 项实验室测试（图 4.20，第 154 页）。

## 图 4.20 重复的实验室测试结果

![](img/18ac11667c06ef28be00500e68b70893_165_0.png)

### 4.3.3 数字偏好

我们重新回到跨临床站点进行比较，以识别质量问题；我们在此感兴趣的是通过对所有提供数值结果的程序进行末位数字检验来识别异常。这种数字偏好分析的执行方式与第 4.2.2 节的访视计划分析非常相似。在没有证据将搜索范围缩小到站点子集的情况下，我们可以通过依次将每个中心视为“嫌疑站点”，并将其末位数字（即最后一位数字）的分布与所有其他站点合并后的分布进行比较，来筛选异常的站点-测试组合。一般来说，i 个站点执行 j 个程序将导致最多 i x j 次比较（允许并非所有程序都在每个站点执行的可能性）。使用这种分析我们期望发现什么？事实上，数字偏好可以识别研究站点的众多问题。示例包括：研究者可能倾向于对手动解释或获得的值进行四舍五入的情况；诊断设备可能未校准的情况；使用与方案规定不同的技术（例如，手动而非使用机器进行血压测量）；或主观测量中的重要差异，例如研究者使用李克特量表评估临床体征（这可能表明需要培训）。

与第 136 页“4.2.2 研究排程”中的完美排程出勤分析类似，结果最初使用火山图进行汇总，使用户可以选择有趣的点以供进一步检查。数字偏好对话框中只有一个可用选项：分析人员可以根据“筛选器”选项卡中所选分析人群可用的受试者数量，将被视为嫌疑站点的站点数量限制（默认值 = 5）。在当前实现中，来自所有访视和时间点的测试用于定义数字分布。但是，如果存在位置（xx.xLOC）、方法（xx.xMETHOD）、体位（xx.xPOS）、标本（xx.xSPEC）或计划时间点（xx.xTPT）中的至少一个变量，则将在可用变量的交叉分类中执行末位数字比较。使用 Cochran-Mantel-Haenszel（CMH）行均分统计量来利用最后一位数字的序数性，如参考文献 [20] 第 4 章所述。此外，我们应用标准化中位秩分数，以考虑观察到的最后一位数字可能彼此不等距的可能性。在此，x 轴表示在所有观察到的数字中，嫌疑站点与参考站点（所有其他站点）之间的最大差异，以表示最大百分比差异。为尼卡地平运行数字偏好分析，最小受试者数量设为五（图 4.21，第 155 页）。

## 图 4.21 数字偏好火山图

![](img/18ac11667c06ef28be00500e68b70893_166_0.png)

趋向于上角的标记是那些出现大统计学显著差异的标记。例如，选择顶部的两个浅蓝色标记并单击**数字条形图**，将创建第 156 页图 4.22 中的图。请注意，站点 16 报告的血压（收缩压和舒张压）末位数字为零的频率比其他站点高出约 38%。事实上，经过更仔细的检查，该站点根本没有报告任何奇数末位数字。站点 40（顶部附近的两个棕色标记）也有类似发现，不过在此站点，大多数末位数字报告为零，其余大多数数字报告为五。如第 4.2.1 节所做，我们可以动画化**数据筛选器**以循环并将图表子集化到临床站点或领域，以便更轻松地审查结果，或找出普遍需要培训的领域。x 轴极端但 y 轴接近零的标记表示数字分布之间存在较大差异。然而，在这些情况下，样本量可能不足以获得统计学显著性（每个条形图的数据表可以通过红色三角形 **脚本 > 数据表窗口** 显示）。对于某些测试，例如使用需要定期校准的诊断设备获得的测试，统计学显著性可能是次要关注点。应检查分布中的任何较大差异，以确定观察到的结果是否可能令人担忧。





# 图 4.22 血压结果末位数字分布

![](img/18ac11667c06ef28be00500e68b70893_167_0.png)

### 4.3.4 欺诈检测菜单的简短插曲

#### 4.3.4.1 时间趋势

在本节中，我们使用“发现 > 发现时间趋势”来展示临床试验过程中按站点汇总的各项检测、操作和检查结果。此类图表可帮助分析人员识别随时间收集的数据中的异常值和不寻常趋势或模式（xx.xxSTRESN 按 xx.VISITNUM 的函数）。结合对这些数据在治疗期间或疾病恶化时应有表现的了解，这些折线图可帮助识别需要进一步调查以了解异常结果的特定点、患者或站点。尽管“发现时间趋势”报告提供了众多选项，但我们在此仅介绍其中一小部分。有兴趣的用户可前往“临床 > 文档 > 帮助 > 用户指南”或“帮助 > 书籍 > JMP 生命科学用户指南”了解各选项的更多信息。

对于尼卡地平研究，选择 VS 作为要分析的发现域，将“用于治疗或比较变量”更改为“指定如下”，然后选择 SITEID 并单击箭头（-->)按钮将其选为比较变量。单击运行。当结果窗口打开时，单击“查看数据”，在左侧面板的“列”菜单中或在数据表中右键单击“研究站点标识符”，然后选择“标记/取消标记”。单击数据表窗口右上角的 X，出现提示时，单击“隐藏数据表”。此练习使用研究站点标识符为图表中的点加标签，以便分析人员将光标悬停在点上时易于识别。第 158 页的图 4.23 展示了来自“VS 治疗时间趋势”选项卡的按站点汇总的各次就诊收缩压和舒张压平均值。第二个选项卡展示了按受试者划分的血压时间趋势。

### 图 4.23 按研究站点标识符划分的收缩压和舒张压时间趋势

![](img/18ac11667c06ef28be00500e68b70893_169_0.png)

在第 158 页的图 4.23 中，我们可以轻松地将第 13 次就诊时血压的大幅下降归因于站点 05。尽管标签将受试者 51002 列为该结果的责任人，但这可能有些误导。因为两个选项卡使用相同的数据表，JMP 根据 Graph Builder（用于创建每个图表的平台）中的选定选项直接计算汇总统计量（此处为均值），并将研究站点标识符作为“VS 治疗时间趋势”选项卡上的叠加层。为识别哪些受试者可能导致这一异常发现，请切换到“VS 主观时间趋势”选项卡，并使用数据筛选器筛选出站点 05 的数据。在图表中右键单击并选择“添加 > 点”；将光标悬停在点上可提供识别受试者所需的信息标签，在此例中，该受试者为受试者 51002（第 159 页的图 4.24）。为该受试者选择折线（而非单个点），然后转到“表 > 子集 > 确定”，即可将完整数据表子集化为该特定受试者的记录（第 160 页的图 4.25，使用“列 > 重新排列列”来处理死亡信息）。鉴于同一次就诊时两项血压均出现急剧下降，且患者当天死亡（基于死亡日期和首次给药日期），第 13 次就诊的血压读数很可能是准确报告的。在缺乏此类信息的情况下，至少应向站点查询结果的正确性。

### 图 4.24 临床站点 05 受试者的血压时间趋势

![](img/18ac11667c06ef28be00500e68b70893_170_0.png)

### 图 4.25 受试者 51002 的生命体征

![](img/18ac11667c06ef28be00500e68b70893_171_0.png)

之前的分析汇总了所有治疗组的数据，因为目标是识别站点层面的异常结果。对于预期治疗影响较小的终点，这种方法可能是可接受的。然而，对于预期会受药物应用影响的终点，按治疗组绘制结果是个好主意。为此，用户可以在对话框的“筛选器”选项卡上按变量选择 ARM。例如，第 161 页的图 4.26 展示了按计划治疗组描述划分的站点舒张压结果；站点 34 在尼卡地平组的舒张压似乎高于其他站点，尤其是早期就诊时。另一种选择是使用数据筛选器动画按站点比较治疗组，通过动画化筛选器按研究站点标识符进行子集化。任一方法都可能非常有启发性，特别是对于研究人员知道治疗分配的研究（例如，单盲或开放标签研究）。

### 图 4.26 按研究站点标识符和治疗组划分的血压时间趋势

![](img/18ac11667c06ef28be00500e68b70893_172_0.png)

#### 4.3.4.2 按站点划分的汇总统计量图

使用上一节中从“发现 > 发现时间趋势”生成的数据表，我们可以创建一些非常直观的汇总图表来比较站点间的结果。回顾本章介绍中，我描述过一个例子：一位同行统计学家发现某站点存在不当行为，因为某特定读数者的测量变异性与其他站点人员相比过低。虽然我们可能能够轻易地在均值周围编造数值，但如果没有计算机辅助，模拟变量的高阶汇总统计量可能非常困难 [1,17]。对于尼卡地平研究，选择 VS 作为要分析的发现域，将“用于治疗或比较变量”更改为“指定如下”，然后选择 SITEID 并单击箭头（-->)按钮将其选为比较变量。单击运行。单击“查看数据”打开底层数据表，然后转到“图 > 图表生成器”。将 SYSBP 拖到 Y，将研究站点标识符拖到 X。单击完成。第 162 页的图 4.27 展示了按站点汇总的所有就诊收缩压测量值的箱线图。此图可用于比较站点间的血压分布，并可轻松突出显示均值、中位数或变异性的任何严重偏离，以及突出显示可能存在的任何异常值。为按研究就诊展示结果，请将就诊编号拖到分组 X（如下所示）。此外，如有需要，我们可以转到红色三角形并单击“脚本 > 局部数据筛选器”，以将结果子集化为符合特定人口统计学或发现标准的受试者，或子集化为特定就诊以供审阅。箱线图也可从“发现 > 箱线图”获得。为按研究就诊展示结果，请将就诊编号拖到分组 X（如下所示）。

### 图 4.27 按研究站点标识符划分的收缩压箱线图

![](img/18ac11667c06ef28be00500e68b70893_173_0.png)

转到红色三角形并显示控制面板。单击点图标（图表生成器区域上方的第一个图标），将汇总统计量选择为方差，右键单击图表，然后选择“图 > 标记大小 > XXXL”以使符号标记更大。将就诊编号拖到分组 X，以便在每次就诊内展示站点。单击完成（第 163 页的图 4.28）。此图可用于识别特定的站点-就诊组合，其中与其他站点相比，变异性看起来过小或过大，不符合我们的要求。或者，我们可以将计划治疗描述拖到叠加层，以便按治疗组分离方差计算（第 164 页的图 4.29）。这对于可能受研究疗法影响的终点可能尤为重要。在这里，我们看到与较高变异性相关的站点-就诊-治疗组合往往来自尼卡地平治疗组。选择均值作为汇总统计量可以帮助识别响应水平异常的站点-就诊组合。





### 图 4.28 按研究站点标识符和访问次数划分的收缩压方差

![](img/18ac11667c06ef28be00500e68b70893_174_0.png)

### 图 4.29 按研究站点、访问次数和治疗划分的收缩压方差

![](img/18ac11667c06ef28be00500e68b70893_175_0.png)

### 4.4 多元分析

#### 4.4.1 多元内点和外点

在统计学中，我们大多数人都熟悉“外点”这一术语。Merriam-Webster 将外点定义为“与样本中其他观测值在数值上显著不同的统计观测值”。在箱线图中，外点可被识别为超出第一或第三四分位数 1.5 倍四分位距（第一和第三四分位数之间的距离）的点。另一方面，“内点”是指接近均值的值。在单变量环境下，接近均值的值不会引起任何怀疑；事实上，这完全是可以预期的。然而，正如 Evans 指出的，一个观测值在大量变量上都接近均值的可能性不大 [17]。因此，虽然外点可能存在问题，应予以审查以确保正确性或评估试验参与者的安全性，但内点更可能代表那些“好得令人难以置信”或“好得不真实”的观测值。还有什么比创建不会立即引人注目的个别数值更好的逃避检测方法呢？

可以通过查看直方图或箱线图，识别正在研究的每个协变量中可能出现的任何外点。然而，这种方法不考虑协变量之间的关系；两个单独考虑时看起来相当无害的点，在同时考虑时可能极为不寻常。将这种思维扩展到三维及更高维度，就可以在多元空间中识别出看起来不寻常的点，无论是作为外点还是内点。二维和三维散点图可以帮助以图形方式识别不寻常的点，但这种方法不适用于更高维度的问题。然而，对于具有 k 个协变量的一般问题，我们可以使用马氏距离，我最初在 3.3.1.2 节中介绍过它 [25]。（马氏距离可用于计算两个数据向量之间的距离（以评估相似性），或从一个向量到多元空间中的特定点（通常是多元均值或中心点）的距离。马氏距离与欧氏距离的不同之处在于，它考虑了变量之间的相关性，从而考虑到点可能并非围绕中心点呈球形分布。在 SAS 中计算非常简单，或可在 JMP 中通过 分析 > 多元方法 > 多元 获得。就我们的目的而言，我们将把受试者数据向量与中心点进行比较。）[26]。

多元内点和外点报告从一组 CDISC 格式的数据集中创建一个数据集，每个受试者一行；对话框如图 4.30 所示，在第 166 页。用户可以自由将这些数据纳入分析：

- 年龄和性别可从 DM 分布中获取（分别为 DM.AGE 和 DM.SEX）
- 实验室检查、生命体征、症状及其他发现数据的变量将按访问次数和时间点生成（xx.VISITNUM 和 xx.xTPTNUM），如果选中了发现域，则将其纳入分析（使用 xx.xxSTRESN，即标准单位中的数值结果/发现）；
- 代表药物、烟草使用及其他干预域频率的变量将通过选择干预域纳入（xx.xxDECOD 用于标准化名称）；
- 代表不良事件、病史术语及其他事件域频率的变量将通过选择事件域纳入（xx.xxDECOD 用于标准化名称）。

基于对话框选项，Filters 选项卡确定的受试者人群中缺失数据比例超过一定百分比（默认 5%）的变量将被排除在分析之外，因为对于感兴趣的变量存在任何缺失数据的受试者无法计算马氏距离。

### 图 4.30 多元内点和外点对话框

![](img/18ac11667c06ef28be00500e68b70893_177_0.png)

需要注意的是，在尽可能多地使用数据与审查中可能排除过多患者的风险之间，必须采取平衡的方法。预计早期退出研究的参与者会有大量缺失值，因此在考虑大部分数据时，从分析中丢失一些受试者是合理的。然而，选择“移除所有带有缺失值的变量”将排除所选人群中存在任何缺失数据的所有变量。然后将使用生成的数据集来计算马氏距离。

使用图 4.30（第 166 页）中选定的选项运行分析，结果将显示在图 4.31（第 167 页）的马氏距离选项卡中（未展示在对数尺度上生成的分析）。虚线红线绘制在马氏距离的预期值处，即其计算中所用协变量数量的平方根。该图显示了每个受试者相对于多元分布中心点的距离度量的箱线图。距离度量是根据试验多次访问中从生命体征、实验室测量和心电图得出的 468 个可能变量中的 17 个变量的标准单位数值结果（xx.xxSTRESN）计算得出的。其余变量的缺失数据率超过 5%，已从分析中移除，这些变量及其缺失数据频率在缺失数据选项卡中有描述。由于 15 个变量包含一些缺失数据，52 名受试者未计算距离度量。该图可以识别外点（大距离）或内点（小距离）。当然，马氏距离为零将代表一个在每个变量上都处于均值的受试者。

### 图 4.31 马氏距离箱线图

![](img/18ac11667c06ef28be00500e68b70893_178_0.png)

图 4.31（第 167 页）还按研究站点呈现了马氏距离的箱线图，以识别任何特定站点是否极端。此图可能有助于发现每个研究站点中分析变量中的可能外点或数据错误，但也可能描述各站点间研究人群的关键差异。箱线图的长度指示受试者在给定站点内围绕多元均值的变化情况。大变异性可能反映多样化的研究人群或可能从额外培训中受益的站点。低变异性可能反映特别同质的人群。无论如何，任何与其他站点区分开来的站点都可能需要更严格的审查。例如，我们可以突出显示距离约为 10 的两名患者，并使用“显示受试者”或“剖析受试者”来审查其个别数据点。或者，我们可以使用“聚类受试者”来根据基础发现结果数据表评估选定受试者的相似性，或使用“创建受试者筛选器”将后续分析子集化为感兴趣的选定受试者。最后，虽然多元内点和外点报告会尽最大努力分析尽可能多的数据，但用户可以从基础数据表中分析任何变量子集。单击“查看数据”，然后选择“分析 > 多元方法 > 多元和相关性”；将变量作为 Y、列选择用于分析。在平台输出中，转到红色三角形并单击“外点分析 > 马氏距离”以生成图表。例如，图 4.32（第 168 页）仅基于收缩压。其他多元外点分析可从热点 Jackknife 距离或 T 平方获得。从此图中选择点将突出显示数据表中的点，这些受试者可以使用“剖析受试者”进行剖析。

### 图 4.32 从收缩压计算的马氏距离

![](img/18ac11667c06ef28be00500e68b70893_179_0.png)

#### 4.4.2 临床站点内受试者的层次聚类

在 4.3.2 节中，我们研究了一种数据传播形式，其中同一组测量值在数据库的多个位置出现。换句话说，记录或 CRF 面板在两个或多个位置被复制。在受试者内部发现重复记录可能暗示数据在 CRF 的其他地方被向前携带，以避免执行一组研究程序。或者，测试或程序可能被忽略，可能是由于患者当时正在经历的某些不良经历。在此，研究人员可以从早期访问中插补数据以纠正疏忽。在受试者之间发现重复记录可以识别页面从一个 CRF 复制到另一个 CRF 的情况。虽然这些重复项可以识别数据中的许多质量问题，但这种特定的分析策略存在局限性。如果研究者或其他站点人员打算从事此类活动，似乎不太可能他们会如此粗心，以至于在不修改某些值的情况下逐字复制页面或记录。例如，仅将复制的心率更改每分钟一次搏动，就会阻止重复记录检查检测到任何不当行为



(尽管方差图或比较可能会发现这种情况)。此外，虽然可以在多个领域之间生成两个主题之间的精确命中频率，但这种方法并不能真正评估主题之间的相似性，因为不同的记录无法直接比较。

在第 4.4.1 节中，我描述了如何使用马氏距离来识别与质心相比的多变量内点和外点。马氏距离也可以用作每对主题之间相似性的度量。要计算马氏距离，需要对一组协变量进行主成分分析；然后将得到的成分传递给 PROC DISTANCE 以计算主题对之间的欧氏距离 [26]。在这种情况下，欧氏距离和马氏距离是相同的，因为主成分彼此不相关。但是，当某个主题存在缺失数据时，该主题的所有主成分均缺失，这阻止了与其他主题计算任何成对距离。相反，在本节中，我们计算主题之间的欧氏距离（居中和缩放），因为 PROC DISTANCE 能够在协变量存在缺失值的情况下计算距离（距离基于所有非缺失对计算）。

最初为什么要计算主题之间的相似性度量？本节的目标是识别伪造的主题。特别小的成对距离可能表明主题是彼此略有修改的副本。在没有缺失数据的情况下，成对距离为零将表明完全匹配；存在一些缺失数据时成对距离为零将表明所有非缺失值完全匹配。在此，分析仅限于同一临床站点内的主题对，因此报告名为：**Cluster Subjects Within Study Sites**。对话框在第 170 页的图 4.33 中显示。

### 图 4.33 Cluster Subjects Within Study Sites 对话框

![](img/18ac11667c06ef28be00500e68b70893_181_0.png)

与多变量内点和外点类似，用户可以选择将这些数据包含在分析中：

- 年龄和性别可以从 DM 分布中提取（分别为 DM.AGE 和 DM.SEX）；
- 实验室检查、生命体征、症状和其他发现数据的变量将按访视编号和时间点生成（xx.VISITNUM 和 xx.xxTPTNUM），如果选中了发现领域，则将其包含在分析中（使用 xx.xxSTRESN，即标准单位中的数值结果/发现）；
- 表示药物、烟草使用和其他干预领域频率的变量将通过选择干预领域包含在内（xx.xxDECOD 用于标准化名称）；
- 表示不良事件、病史术语和其他事件领域频率的变量将通过选择事件领域包含在内（xx.xxDECOD 用于标准化名称）。

由于我们直接在协变量上计算欧氏距离，因此分析可以容纳缺失值。但是，默认情况下，对话框会排除缺失值百分比超过 Filters 选项卡确定的主题人群中五百分比的变量。或者，可以从分析中删除任何带有缺失数据的变量。最后，用户可以选择层次聚类方法（默认 Ward）。有关各种聚类方法的详细信息，用户鼓励查看 Help > Help Contents 中层次聚类描述内的技术详细信息。按照第 170 页图 4.33 中所示选项运行报告将生成第 171 页图 4.34 中的输出。

### 图 4.34 主题间距离箱线图

![](img/18ac11667c06ef28be00500e68b70893_182_0.png)

主题间距离摘要选项卡提供两个图表，以帮助回答问题“多么相似才算太相似？”当然，任何两个主题之间的距离为零都将表明是精确副本，但分析师需要对不同站点之间主题预期的合理范围有所了解。最左侧的图表呈现箱线图以总结每个研究站点内成对距离的分布，而右侧的图表总结了每个站点中最相似主题对的分布。此分析源于识别伪造主题的需求，但也有助于描述临床站点可用的研究人群。最左侧图表中小或大的框分别表示具有更同质或更异质人群的中心。从图表中，我们可以识别出站点 39 的主题对 (392001, 392013) 和 (392013, 392015) 具有最小的成对距离。默认情况下，会自动为成对距离最小的站点（此处为站点 39 距离矩阵选项卡）提供其他分析；每个站点都有类似分析可用，可以通过单击 Tabs 大纲框下任何距离矩阵的 Open Tab 来打开。

站点 39 距离矩阵选项卡展示两个图表（第 173 页的图 4.35）。左侧的是站点 39 主题所有成对距离的箱线图。右侧包含我们使用 Ward 方法合并簇的层次聚类，以及一个热图，用于图形化描述成对距离的大小，其中白色到红色图例分别表示较低到较高的相似性。从箱线图中，我们可以选择最相似的主题对（最接近零的那些），并通过单击 Show Rows in Heat Map 下钻来在热图中突出显示它们的行（第 174 页的图 4.36）。这对于在层次聚类分析中识别任何选定主题对的簇成员身份可能很有用。

### 图 4.35 站点 39 距离矩阵

此框具有最大的主题间距离。

### 主题间距离

![](img/18ac11667c06ef28be00500e68b70893_184_0.png)

### 层次聚类

方法 = Ward

### 树状图

![](img/18ac11667c06ef28be00500e68b70893_184_1.png)

### 图 4.36 在热图中显示行下钻

![](img/18ac11667c06ef28be00500e68b70893_185_0.png)

那么为什么要费心进行聚类呢？为什么不只依赖小的成对距离？聚类分析可以帮助识别大小为三个或更多且可能过于相似的主题集。分析师可以从三个单独的成对差异中推断出相关的三重体，但树状图可能提供关于临床站点主题之间相似性的额外洞察。尽管 392001 和 392013 的成对距离似乎非常小，但聚类分析表明该站点存在两个主题簇（基于第 174 页图 4.36 的树状图中主题 ID 的红色和蓝色）。当然，聚类可能会根据所选方法而变化；可以使用替代方法来检查结果的稳健性。**Subset Clustering** 下钻将把聚类分析子集化为箱线图中选定的点。**Revert Clustering** 将把所有主题包含在聚类分析中。

有两种方法可用于审查彼此看起来过于相似的主题的数据。**Show Subjects** 下钻将打开一个数据表，将每个主题显示为一行，列为变量。或者，可以使用 **Profile Subjects** 生成主题所有数据的图形显示。我在第 5.2 节中演示了这两个下钻。

### 4.5 最后的想法

虽然我解决了用于识别临床站点潜在欺诈和其他质量问题导致的数据异常的各种技术，但我所介绍的方法列表绝不完整；事实上，我只是刚刚触及表面！文献中包含许多其他有助于识别临床试验中出现的异常数据的分析 [1,3-5,17,18,27-29]。虽然这些分析通常在临床站点不当行为导致的问题检测背景下提出，但希望上述介绍已经说明了这些分析技术如何用于识别临床试验中可能出现的任何数量的质量问题。我相信这些技术应该早期且频繁地应用，以便在试验进行期间应用必要的干预措施。一旦数据库为主要分析锁定，研究团队可用于解决质量问题的选项数量将大幅减少。

无论站点不当行为有多罕见，拥有一套易于使用的分析和报告来识别潜在欺诈或质量问题，就消除了对精力投入的担忧。简而言之，进行此类数据检查是保护患者、确保研究完整性和尽量减少潜在干扰所需付出的微小代价。此外，随着向集中监测和减少在临床站点存在的当前趋势，此类努力可以让研究团队和监管机构更加放心，确保数据质量最高。虽然所描述的统计和图形技术对于识别异常很有用，但请注意，这些技术绝不代表一种魔法，它能识别问题站点、患者或测试并将其置于解决的首要位置。这些分析将突出显示外围值、异常趋势和模式。需要临床研究经验、对特定疾病领域和当地法规的了解以及进一步调查，才能充分且正确地解释任何发现并朝着适当的解决方案努力。此外，正如 O'Kelley 所示，即使是配备了适当统计方法和不当行为知识的分析师也可能无法识别问题站点 [30]。

那么我们接下来该去哪里？当然，有许多单独的方法可以用于识别不当行为和质量问题，这些方法可能会在未来版本的 JMP Clinical 中开发和实现。现有方法可能会从各种选项中受益，以进一步细化输出。任何新方法或选项的目标都应该是帮助筛选数据库中的潜在问题。例如，虽然分析真实数据与伪造数据之间的相关结构可能很重要，但提供临床站点的信息丰富的初始摘要（例如第 4.2.2 节和第 4.3.3 节的火山图）对于简化审查将是必要的 [27]。毕竟，有许多站点和数据领域需要应对。此外，如第 3 章末简要描述的那样，将欺诈检测菜单中各种工具到基于风险监测报告的信息丰富的结果呈现出来，将允许将风险阈值应用于额外的欺诈和质量指标。

最后，试验赞助商需要认识到自己在潜在欺诈和数据质量中的作用。回顾第 144 页“4.3.1 没有变异性的测试”中提到，糟糕的 CRF 设计可能导致大量



### 参考文献

- 1 Buyse M, George SL, Evans S, Geller NL, Ranstam J, Scherrer B, LeSaffre E, Murray G, Elder L, Hutton J, Colton T, Lachenbruch P & Verma BL. (1999). 生物统计学在临床试验欺诈预防、检测和处理中的作用. Statistics in Medicine 18: 3435-3451.
- 2 White C. (2005). 疑似研究欺诈：查明真相的困难. British Medical Journal 331: 281–288.
- 3 Al-Marzouki SA, Evans S, Marshall T & Roberts I. (2005). 这些数据是真实的吗？临床试验中数据造假检测的统计方法. British Medical Journal 331: 267–270.
- 4 Weir C. & Murray G. (2011). 临床试验中的欺诈：检测与预防. Significance 8: 164-168.
- 5 Pogue JM, Devereaux PJ, Thorlund K & Yusuf S. (2013). 集中统计监测：检测临床试验中的欺诈. Clinical Trials 10: 225-235.
- 6 Godlee F, Smith J & Marcovitch H. (2011). Wakefield将MMR疫苗与自闭症联系起来的文章是欺诈性的. British Medical Journal 342: 64-66.
- 7 Bailey KR. (1991). 多中心协作动物研究中数据造假的检测. Controlled Clinical Trials 12: 741-752.
- 8 Hixson JR. (1976). 拼布老鼠. New York: Anchor Press.
- 9 Baggerly KA & Coombes KR. (2009). 从细胞系推导化学敏感性：高通量生物学中的法医生物信息学与可重复研究. The Annals of Applied Statistics 3: 1309-1334.
- 10 Kolata, G. (2011, July 7). 癌症检测中光明前景如何破灭. The New York Times, p. A1. http://www.nytimes.com/2011/07/08/health/research/08genes.html.
- 11 Kolata, G. (2011, July 18). 发现癌症特征需要在信仰飞跃中加入耐心. The New York Times, p. D1. http://www.nytimes.com/2011/07/19/health/19gene.html.
- 12 Fang FC, Steen RG & Casadevall A. (2012). 不当行为占撤销科学出版物的大多数. 美国国家科学院院刊 109: 17028–17033.
- 13 Grieniesen ML & Zhang M. (2012). 学术文献中撤销文章的全面调查. 公共科学图书馆（PLoS）ONE 7(10): 1–15.
- 14 TransCelerate BioPharma Inc. (2013). 立场文件：基于风险的监测方法. 可在以下网址查阅：http://transceleratebiopharmainc.com/.
- 15 US Food & Drug Administration. (2013). 行业指南：临床试验监督——基于风险的监测方法. 可在以下网址查阅：http://www.fda.gov/downloads/Drugs/.../Guidances/UCM269919.pdf.
- 16 Baigent C, Harrell FE, Buyse M, Emberson JR & Altman DG. (2008). 通过数据质量保证和监测方法多样化确保试验有效性. Clinical Trials 5: 49–55.
- 17 Evans S. (2001). 欺诈检测的统计方面. In: Lock S & Wells F, eds. 生物医学研究中的欺诈与不当行为，第三版. London: BMJ Books.
- 18 Venet D, Doffagne E, Burzykowski T, Beckers F, Tellier Y, Genevois-Marlin E, Becker U, Bee V, Wilson V, Legrand C & Buyse M. (2012). 临床试验中数据质量集中监测的统计方法. Clinical Trials 9: 705–713.
- 19 Zink RC, Wolfinger RD & Mann G. (2013). 使用火山图和时间窗口汇总不良事件发生率. Clinical Trials 10: 398–406.
- 20 Stokes ME, Davis CS, Koch GG. (2012). 使用SAS进行分类数据分析，第三版. Cary, NC: SAS Institute, Inc.
- 21 Benjamini Y & Hochberg Y. (1995). 控制假发现率：多重检验的一种实用而强大的方法. 皇家统计学会杂志B系列：统计方法论 57: 289–300.
- 22 Westfall PH, Tobias RD & Wolfinger RD. (2011). 使用SAS进行多重比较和多重检验，第二版. Cary, NC: SAS Institute, Inc.
- 23 Turner JR & Durham TA. (2009). 整合心脏安全性：发现、开发和上市后监测中非心脏药物的评估方法. Hoboken, NJ: John Wiley & Sons.
- 24 Shah S, Spedding C, Bhojwani R, Kwatz J, Henson D & McLeod D. (2000). 疑似青光眼患者中央角膜厚度和眼内压昼夜变化的评估. Ophthalmology 107: 1991-1193.
- 25 Mahalanobis PC. (1936). 统计学中的广义距离. 印度国家科学院院刊 2: 49–55.
- 26 Samples and SAS Notes. Sample 30662: 马氏距离：从每个观测值到均值，从每个观测值到特定观测值，在所有可能的对之间. http://support.sas.com/kb/30/662.html
- 27 Akhtar-Danesh A & Dehghan-Kooshkghazi M. (2003). 真实数据集与伪造数据集之间的相关结构有何不同？BMC Medical Research Methodology 3(18): 1-9.
- 28 Taylor RN, McEntegart DJ & Stillman EC. (2002). 临床问卷数据中检测欺诈和其他数据不规则性的统计技术. Drug Information Journal 36: 115-125.
- 29 Wu X & Carlsson M. (2011). 从聚类分析角度检测临床试验中的数据造假. Pharmaceutical Statistics 10: 257-264.
- 30 O'Kelly M. (2004). 使用统计技术检测欺诈：一个测试案例. Pharmaceutical Statistics 3: 237-246.

# 5. 检测患者欺诈

- 5.1 引言 .................................................... 179
- 5.2 首字母和出生日期匹配 ........................ 180
- 5.3 临床试验中心前给药协变量的层次聚类 .................................... 185
- 5.4 审查构建器：质量与欺诈 .................... 192
- 5.5 最后的想法 ................................................ 197
- 参考文献 ............................................................ 198

## 5.1 引言

在第4章中，我介绍了识别特定于临床试验中心的各种数据异常的方法：试验中心如何遵循试验方案，试验中心人员如何收集和报告数据，甚至设备的运行情况如何。在本章中，我们关注研究参与者。患者行为可以极大地影响临床试验的结果。如果患者在服用研究药物时不依从，或者未能正确完成或维护研究日记以记录其疾病的各种症状或发作（一个常见的例子是患者在就诊前就在诊所停车场完成其研究日记），情况也是如此。在本章中，我们仅专注于识别在两个或多个临床试验中心注册的患者。在多个试验中心注册是一种特别棘手的不当行为；这些患者可能寻求额外获取研究药物、因参与试验而获得额外经济补偿，或继续获得高质量的医疗保健。

多重注册会给研究团队带来许多担忧。这种行为可能会导致患者发生严重的安全事件，特别是如果受试者在两个或多个中心并行注册，或被随机分配到多种活性治疗（假设他们最初遵循其治疗）。对于统计学家而言，这违反了临床试验数据分析中通常假设的试验参与者之间的统计独立性。然而，在实践中，此类事件可能足够罕见，以至于对分析假设的任何影响都应该是微乎其微的。实际



这些多重入组的影响是，它会给研究团队带来会计和报告方面的噩梦，尤其是当受试者被随机分配到不同治疗组时。监管机构可能会要求在最终临床报告中剔除这些受试者进行敏感性分析；样本量的损失可能会影响治疗比较的效力（尽管与或不与这些患者一起解释结果的任何差异都可能存在问题）。理想情况下，应尽早识别这些情况，以最大限度地减少受影响的数据量，避免潜在毒性，并允许入组更多受试者以满足样本量要求。

虽然上述讨论侧重于单个试验内的多重入组，但同样的顾虑通常也适用于临床开发方案。后期阶段的试验通常有标准，通过直接方式（例如，之前参与过药物X试验的受试者）或间接方式（例如，受试者必须是治疗前未治疗者才能参与）排除个人参与第二项研究。跨两个或多个试验的多重入组会给研究团队带来额外工作，以便为这些个体适当总结药物暴露和安全性，用于综合摘要报告或荟萃分析。

那么，为什么要费力识别这些受试者呢？有些人可能持有“无知是福”的态度——即识别这些受试者，或者说任何质量问题，只会增加工作量，并找出监管机构在后续审查中可以指出的问题。这是一种不幸的观点。保护试验参与者的福祉至关重要，保持试验的完整性同样重要。如果研究团队主动出击并定期评估试验数据的质量，问题可以在试验进行期间尽早识别并解决。这远比在数据库锁定后才被质量问题惊讶要好得多，尤其是当该问题由监管机构提请赞助商注意时。简而言之，简单地忽略问题并不能使其消失。

鉴于纳入尼卡地平试验的患者是因蛛网膜下腔出血（SAH）而入组，他们在多个临床中心入组的机会极小。尽管该试验在识别多重入组受试者方面存在被认为的局限性，我们仍可利用数据来推动讨论、描述方法论，并说明JMP Clinical用于识别多个临床中心同一患者的功能。在第180页的“5.2 首字母和出生日期匹配”中，我介绍了使用出生日期或首字母匹配受试者的方法。在没有此类数据的情况下，第185页的“5.3 跨临床中心给药前协变量的层次聚类”描述了一种分析，用于计算由重要人口学特征定义的子组内受试者对之间的相似性。第192页的“5.4 审查构建器：质量和欺诈”说明了如何使用审查构建器创建数据质量和欺诈审查，该审查可在每次更新研究数据库时生成。

## 5.2 首字母和出生日期匹配

识别在临床试验中多次入组的受试者最直接的方法可能是匹配具有相似出生日期或首字母的患者。至少，这是一个非常有用的第一步。生日悖论，任何修读过概率课程的学生都知道，指出在50人中，至少有两个人共享相同生日的概率为97% [1]。事实上，在临床试验中仅有23名受试者时，匹配的概率也是50-50。这一结果基于每个生日出现概率相等的假设，这在实践中并不成立。然而，生日悖论确实说明，生日匹配并不像人们想象的那么罕见。

尽管仅根据出生日期（或首字母）就有可能匹配不同个体，但这些患者的人口学和生理特征可用于排除不太可能是同一人的配对。生日和首字母报告基于出生日期（DM.BRTHDTC）或首字母（来自受试者特征或SC域，其中SC.SCSTESTCD = “SUBJINIT”的记录）来识别匹配。选择将生日作为匹配标准的用户可以选择允许生日周围有一个窗口（以防日期输入数据库时有误）。按首字母匹配允许缺少中间名首字母的可能性（换句话说，RCZ和R-Z将被视为匹配）。

*图 5.1 生日重复受试者列表*

![](img/18ac11667c06ef28be00500e68b70893_192_0.png)

基于生日和首字母的默认选项，第181页的图5.1列出了尼卡地平研究中至少由两名患者共享的16个出生日期，包括性别（DM.SEX）和种族（DM.RACE）的人口学信息。如果可用，还将报告种族（DM.ETHNIC）或身高、体重或体重指数等生理特征的数据（记录中VS.VSTESTCD = “HEIGHT”、“WEIGHT”或“BMI”）。在此，匹配对中不同的性别和种族可以快速识别不需要进一步关注的配对。例如，代表15Apr1915的前两行可能不是同一受试者，因为性别不同。然而，日期28Jul1928的配对（第7行和第8行）在种族和性别上均匹配，可能需要进一步审查。请注意最后两行中18Oct1956的受试者配对。他们在种族和性别上匹配，并且正在同一临床中心参与！**显示受试者**下钻功能允许用户从DM或ADSL数据集中审查这些患者的其他数据，包括这些受试者入组试验的日期。

我们如何解释这最后一对受试者（91038和91040）？也许该受试者最初以ID 91038筛选失败，随后以91040成功入组。例如，也许该受试者需要洗脱最初使其无法参与试验的药物。这不太可能；分析人群默认为安全人群，意味着两个受试者ID都接受了研究药物。另一种可能是该中心有双胞胎入组；这种情况甚至可能伴随首字母匹配（如果收集的话）！鉴于本试验受试者的SAH入组标准，**尼卡地平**这种情况不太可能，但在不同情况下，同一中心入组双胞胎当然是合理的。

一个可能令人担忧的情况是，某个中心为了治疗额外受试者的经济利益而两次入组同一受试者。另一种可能性，虽然有问题但出于好意，可能是由于某些人所认为的同情使用。在缺乏所研究疾病的有效疗法，或对于已对可用疗法无效的受试者，研究者可能会第二次入组一名患者，以给他继续治疗的机会。当然，这假设试验赞助商在患者完成临床试验后（无论其随机分配的治疗如何）不会提供某种形式的治疗获取途径。无论出于何种原因，这样的配对都值得进一步调查。要生成比使用**显示受试者**下钻功能更具信息量的审查，请使用**数据筛选器**中的匹配变量值滑块选择两名受试者。此操作将表格子集化为符合所选标准的个体（第182页的图5.2）。现在单击**受试者概况**。

*图 5.2 临床中心内的生日匹配*

![](img/18ac11667c06ef28be00500e68b70893_193_0.png)

最初，仅为受试者91038打开患者概况。但是，按住Ctrl键的同时从**受试者**列表框中选择91040，将在隐藏多个域的结果后（如下所述）在概况中同时汇总两名患者（第183页的图5.3）。这为分析人员提供了一种并排比较受试者数据的图形方式。特别有信息量的数据可能包括合并用药和病史；这些个体在这些域上有一些重叠，尽管报告的术语对SAH患者来说可能很常见。作为概况图形展示的替代方案，请转到**表格**选项卡（第184页的图5.4）。这两名患者的数据按域汇总。与静态表不同，用户可以右键单击每个表中的变量并转到**按列排序**，以排序行，使受试者之间的相似记录并排显示，以便更轻松地审查。用户还可以通过右键单击并选择**列**，或通过取消左侧**数据表**下适当变量的勾选，从表中删除数据。删除列



在使用“共享报告”按钮打印或共享这些表格的 PDF 或 RTF 版本时可能很有用，以防止超宽表格换行。

在患者档案中，可以同时选择和查看任意数量的受试者，但可一次性审阅的受试者数量受屏幕空间限制。要显示多个受试者，用户可以转到“域”大纲框并选择感兴趣的特定域或记录，以限制图形档案中汇总的数据；对于“表格”选项卡，也可以通过转到“数据表格”大纲框来实现类似结果。用户可以通过转到“模板” > “创建或更新模板”来保存患者档案配置，以便在此研究或其他研究中稍后使用。

图 5.3 同时显示两个个体的患者档案

![](img/18ac11667c06ef28be00500e68b70893_194_0.png)

此分析也可用于识别多个临床试验中的受试者。但是，这目前需要您的编程团队将多个研究合并为一个可在 JMP Clinical 中注册的“研究”。此合并研究应包含所有试验的 DM 和 VS 域，以提供必要的人口统计学和身体特征。如果有首字母缩写，则应包括 SC 域的相关行。如果任何匹配看起来特别有趣，可以包括病史和合并用药的其他数据，以提供更有信息量的患者档案。与其要求研究程序员合并数据，不如任何用户都可以使用“研究” > “合并研究”（图 5.5，第 185 页）来合并试验数据。此功能对于方案非常相似的研究最有用，因为各个域被“堆叠”以创建新的合并域。建议用户谨慎操作，因为数据将基于合并研究之间单位和编码一致性的假设进行汇总。此分析的局限性在于各个研究必须已在 JMP Clinical 中注册，并且任何时候只能合并两个研究。用户指定合并研究名称以及存储合并数据集的目录。

图 5.4 显示两个个体的表格式患者档案

![](img/18ac11667c06ef28be00500e68b70893_195_0.png)

图 5.5 合并研究对话框

![](img/18ac11667c06ef28be00500e68b70893_196_0.png)

## 5.3 跨临床站点的给药前协变量层次聚类

上一节的分析相对简单，但依赖于关于试验参与者的非常具体的数据。通常，出于担心提供此类信息会侵犯患者隐私，出生日期和首字母缩写可能不存在于研究数据库中。在没有此类数据的情况下，我们需要替代方法来识别多次注册。但请放心！有大量数据可用于识别相似受试者，尽管最佳数据可能取决于研究对象。例如，身高是成年人的非常有用的测量值，随时间推移应保持相对恒定（尤其是在临床站点在患者脱鞋后认真收集此数据的情况下）。体重是一种可能性，但会因饮食和运动模式而每天自然变化 2 到 4 磅，并可能因生活方式改变、基础疾病或当前疗法的影响而更显著地波动 [3]。但是，如果此类简单数据与疾病或其治疗关系不大，可能不会收集。用于治疗慢性疾病的药物是潜在候选者，只要它们未被方案排除。最有用的药物可能需要针对与研究疾病相对不同的疾病；否则，许多试验参与者将使用它们来解决各种症状。基于过去手术或其他手术的匹配是可能的，前提是病史最初已准确报告。最后，还有那些从临床试验中执行的各种测试和程序中收集的数据，用于测量实验性治疗的安全性和有效性。

在第 4.4.2 节中，我描述了一种识别虚构患者的分析。当虚构患者是临床站点中另一名参与者的修改副本时，此分析最有用，例如，这对受试者之间协变量的距离计算会将其识别为与其他受试者对相比过于相似。在本节中，我们采用类似的方法来计算试验中受试者对之间的相似性，以识别多次注册。这可能会产生大量比较！在第 4.4.2 节中，比较数量受到限制，因为它们仅在同一临床站点的患者之间进行。以 Nicardipine 为例，检查所有受试者对会产生 (906 x 905) / 2 = 409,965 个成对距离。这是大量需要筛选和解释的信息。我们可以通过将对限制在基于性别、种族和国家（分别为 DM.SEX、DM.RACE 和 DM.COUNTRY）的人口统计学子组内来限制比较的数量。与前一分析的另一个不同之处在于用于计算距离度量的数据。受对话框选择限制，所有数据均用于检测虚构患者。在此，数据局限于在首次给药（活性药物或安慰剂）之前收集的那些测量值，以避免任何试验疗法对各种程序结果的潜在影响。

图 5.6 跨站点聚类受试者对话框

```
Cluster Subjects Across Study Sites - JMP
File Edit Tables Rows Cols DOE Analyze Graph Clinical Tools Add-Ins View
Window Help
Process Description
General Filters Output
Study
Nicardipine Open Data Folders ?
Include these data in analysis
[ ] Age and Sex ?
[x] Findings domains ?
[x] Intervention domains ?
[ ] Event domains ?
[ ] Remove all variables with missing values ?
Remove variables from analysis with missing data percentage of at least:
[ 5 ] ------------------------------------------------- ?
Cluster subjects matching these criteria
[x] Sex ?
[x] Race ?
[ ] Country ?
Hierarchical Clustering Method ?
( ) Average
( ) Centroid
( ) Complete
( ) Fast Ward
( ) Single
( ) Ward
* Required Parameter
Run Settings Cancel
```

第 187 页的图 5.6 显示了 **跨站点聚类受试者** 报告的对话框。可用选项与 **站点内聚类受试者** 的选项类似。用户可以选择 **在分析中包含这些数据：**

- 年龄和性别可从 DM 分布（分别为 DM.AGE 和 DM.SEX）中提取；
- 实验室检查、生命体征、症状和其他发现数据的变量将按就诊次数和计划时间点编号（xx.VISITNUM 和 xx.xxTPTNUM）生成，如果选中“发现域”，则将其包含在分析中（使用 xx.xxSTRESN，即标准单位中的数值结果/发现）；
- 表示药物、烟草使用和其他干预域频率的变量将通过选择“干预域”来包含（xx.xxDECOD 用于标准化名称）；
- 表示不良事件、病史术语和其他事件域的标准单位数值结果/发现频率的变量将通过选择“事件域”来包含（xx.xxDECOD 用于标准化名称）。

由于我们直接在协变量上计算欧氏距离，该分析可以容纳缺失值（仅在一对受试者中协变量均非缺失时计算距离）。但是，默认情况下，对话框会排除缺失值百分比超过 **筛选** 选项卡确定的受试者人群中五百分比的变量。或者，可以从分析中删除任何带有缺失数据的变量。用户可以选择 **层次聚类方法**（默认 Ward）。有关各种聚类方法的详细信息，建议用户查看 **帮助 > 帮助内容** 中 **层次聚类** 描述内的技术细节。最后，选项 **根据这些标准聚类受试者** 将受试者比较限制在人口统计学子组内；默认情况下选择性别和种族。根据图 5.6（第 187 页）中的选择 **运行** 分析（选择干预以将合并用药添加到分析中），以生成图 5.7（第 189 页）中的输出。





### 图 5.7 受试者间距离摘要

![](img/18ac11667c06ef28be00500e68b70893_200_0.png)

第 189 页图 5.7 中的呈现与“按研究站点聚类受试者”非常相似，仅有两个重要区别。首先，不是按临床站点呈现成对距离的箱线图，而是按协变量子组呈现箱线图，这里基于性别和种族。第二个区别是添加了局部数据过滤器，用于筛选人口统计特征非常相似的受试者对。对于尼卡地平，仅提供年龄（DM.AGE），但如果这些数据在临床试验中收集过，身高和体重也会在过滤器中可用（VS 记录中 VS.VTESTCD = 'HEIGHT' 或 'WEIGHT'）。如果聚类分析不感兴趣或有点难以理解，任一摘要选项卡上的局部数据过滤器都可以用于识别按性别、种族和国家（如果选定）匹配的、年龄、体重或身高相差几年、几千克或几厘米的患者 ID。请注意，尼卡地平的入组时间为 1978 年至 1989 年，因此受试者的年龄在试验过程中可能会变化三年。过滤器中的 Between 和 Within 值分别描述来自不同站点或同一站点的患者对。单击“查看数据”将打开一个数据表，列出所有可能的受试者对及其成对距离、协变量子组成员身份以及年龄、身高和体重差异（如果可用）。

### 图 5.8 白人女性的聚类分析

![](img/18ac11667c06ef28be00500e68b70893_201_0.png)

我们不会期望在协变量子组内的患者对分布中看到重大差异；样本量小可能是导致明显差异的最大原因。然而，提供此呈现的原因与第 4.4.2 节类似：为分析师提供一个参考框架，以了解任何一对受试者之间多么相似才算“太相似”。Between-Subject Distance Summary 选项卡右侧的箱线图汇总了每个协变量子组中距离最小的单个配对。将光标拖动到此箱线图中的最小点会选择两个重叠点；单击“显示受试者”将打开白人女性和男性的数据表。共享此最小值的第一组（此处为白人女性）的聚类分析选项卡将打开显示。其他组可以通过转到“选项卡”大纲框、选择一个协变量子组并单击“查看选项卡”来打开。

“Sex = F, Race = WHITE”选项卡展示了两个图表（第 190 页的图 5.8）。左侧的是白人女性所有成对距离的箱线图。右侧包含使用 Ward 方法合并簇的层次聚类以及热图，用于图形化描述成对距离的大小，其中从白色到红色的图例分别表示较低到较高的相似性。“显示受试者”下钻将打开从箱线图中选定的受试者数据表。使用局部数据过滤器将受试者对限制为年龄差三年，并单击“Between”以筛选出受试者来自不同临床站点的配对。拖动并选择最相似的受试者对，然后单击“显示受试者”。您会从数据表中注意到，许多受试者缺少收缩压和舒张压（第 191 页的图 5.9）。这意味着他们的距离仅基于年龄和用药频率计算，这可能有助于解释受试者对之间的完美匹配（即，距离为零）。

### 图 5.9 成对距离较小的白人女性

![](img/18ac11667c06ef28be00500e68b70893_202_0.png)

或者，我们可以从箱线图中选择最相似的一对或几对受试者（最接近零的那些），并通过单击“热图中显示行”下钻在热图中突出显示它们的行。这对于在层次聚类分析中识别任何选定受试者对的簇成员身份，或者识别 3 人或以上的组（可能表明受试者入组超过两次）非常有用。与第 4.4.2 节中站点内的分析不同，基于子组内患者数量，查看热图和树状图的行和列标签可能极其困难。不过，有可用的查看工具可以帮助关注感兴趣的区域。例如，在树状图中选择线条将突出显示相应的簇（第 191 页的图 5.10）；转到红色三角形菜单并单击“缩放到选定行”以放大区域（第 192 页的图 5.11）。在红色三角形下释放缩放将使图形恢复正常。或者，在 JMP 工具图标栏中选择“放大镜”（第 192 页的图 5.12），将鼠标悬停在您希望放大的树状图部分上，然后单击鼠标按钮。可能需要重复单击才能缩放到合适的级别。要释放缩放，请按住 Alt 键并单击一次树状图。放大镜的放大镜头也有助于缩放到箱线图中受试者可能更相似的区域。缩放完成后，不要忘记从工具图标栏重新选择“箭头”工具。最后，“子集聚类”可以重新计算手动或通过“热图中显示行”下钻选定的热图行（受试者）子集的聚类分析；“恢复聚类”将分析恢复到其原始状态。

### 图 5.10 选择用于缩放的簇

![](img/18ac11667c06ef28be00500e68b70893_202_1.png)

### 图 5.11 使用“缩放到选定行”

![](img/18ac11667c06ef28be00500e68b70893_203_0.png)

如前一节所述，此分析也可用于识别在多个临床试验中入组的受试者。同样，这目前需要您的编程团队将多个研究合并为一个可在 JMP Clinical 中注册的“研究”。基于试验数量和受试者总数，将数据限制为人口统计和身体特征（分别为 DM 和 VS 域的行），以及在给药前于诊室就诊期间在站点收集的任何“硬”测量值可能是有价值的。

### 图 5.12 放大镜图标

![](img/18ac11667c06ef28be00500e68b70893_203_1.png)

## 5.4 评审构建器：质量与欺诈

在本节中，我总结了一项可用于本章和前一章报告的功能。事实上，“研究 > 评审构建器”可以纳入 JMP Clinical 中可用的大多数报告。在整本书中，您可能已经注意到，每次执行的分析通常涉及打开 JMP Clinical 报告对话框，选择一组选项，然后运行报告以审查和探索输出。虽然这是进行分析的简单方法，但对于同一临床试验，反复重复相同的操作会变得非常乏味。在制药行业，这种现象往往是因为数据收集方式造成的。数据会收集一段时间，并为团队拍摄数据快照以进行审查。查询会发送到临床站点，以解决数据中的任何问题或不一致。当收集到足够的新数据时，该过程会重复：拍摄快照，审查新数据，并检查对先前数据的修改是否正确。自然，我们可能希望每次审查数据时都重新生成一组预先指定的分析。这就是评审构建器发挥作用的地方。我将在第 6 章中更详细地讨论数据快照。

在第 3.4 节中，我展示了如何构建一些简单的 JMP 加载项，以自动执行用于基于风险的监测（RBM）的一组重复操作。与 JMP 加载项不同，评审构建器允许分析师将一组 JMP Clinical 报告及其适当选项捆绑在一起，以便在临床试验数据更新后，可以批量运行这一组报告（即评审）。此类评审对于那些不太熟悉选择进行适当分析所需的所有选项的个人很有帮助。评审可以由熟悉并擅长构建分析的人员构建，并与更大的团队共享。单击“研究 > 评审构建器”。临床评审构建器窗口与 JMP Clinical 启动器非常相似，但增加了一个用于选择要分析的报告的窗口（第 194 页的图 5.13）。JMP Clinical 随附三个报告：医学监测、质量与欺诈以及信号检测，后者是一组用于比较治疗组之间不良事件的分析。在“当前评审”下，选择“质量与欺诈评审”并单击“运行”。此评审包含 JMP Clinical 当前可用的 9 个欺诈检测报告，这些报告将按顺序针对“当前研究”运行。





### 图 5.13 临床评审构建器

![](img/18ac11667c06ef28be00500e68b70893_205_0.png)

评审的摘要输出包含在 JMP 日志中，名为 **Nicardipine 研究的质量与欺诈评审**（图 5.14，第 195 页）。日志中的每个按钮都对应单个 JMP Clinical 报告的输出。例如，单击 **生日与姓名首字母** 将打开图 5.1（第 181 页）中所示的选项卡式报告。此评审或任何评审都可以应用于 JMP Clinical 中注册的任何研究。但是，如果基于所选报告或这些报告中请求的选项，某些数据不可用，将出现错误消息。在这种情况下，请创建一个新报告，修改现有报告的内容以使其适合感兴趣的研究。例如，单击 **新建** 创建报告并提供 **新评审名称**（例如，患者欺诈）；在 **现有评审** 下高亮显示 **质量与欺诈** 并选中 **从上述选定的评审添加报告** 的情况下单击 **确定**，将把 Quality and Fraud 评审中的所有报告添加到 Patient Fraud 评审中。

### 图 5.14 Nicardipine 的质量与欺诈评审

- 1. 生日与姓名首字母
- 2. 工作日和节假日
- 3. 完美计划出勤
- 4. 持续发现
- 5. 重复记录
- 6. 数字偏好
- 7. 跨研究站点聚类受试者
- 8. 研究站点内聚类受试者
- 9. 多变量内点与外点

在 Patient Fraud 评审下，除 **生日与姓名首字母** 和 **跨研究站点聚类受试者** 外删除所有报告。通过在临床启动器中进入 欺诈检测 菜单并单击 生日与姓名首字母，添加 **生日与姓名首字母** 的第二个实例。对于此报告实例，单击 编辑 以修改选项，以根据受试者的姓名首字母匹配患者。

单击 更新评审 保存。单击 上移，使此分析在 **跨研究站点聚类受试者** 之前发生。重命名这两个分析，使其标题更具信息性（图 5.15，第 196 页）。此外，为 **跨研究站点聚类受试者** 单击 编辑 以向分析添加干预领域。单击 更新评审 保存。单击 保存 保存评审，然后单击 运行。基于本章前面的讨论，基于姓名首字母匹配受试者的分析抛出错误不足为奇，因为 Nicardipine 没有这些数据。尝试从日志打开此报告的输出将重新打开分析尝试生成输出时发生的 **ERROR** 窗口（图 5.16，第 197 页）。虽然本示例从现有评审构建了新评审，但在创建 Patient Fraud 评审时，我本可以轻松地从头开始，取消选中 **从上述选定的评审添加报告**。

### 图 5.15 新患者欺诈评审

![](img/18ac11667c06ef28be00500e68b70893_207_0.png)

### 图 5.16 显示首字母匹配错误的患者欺诈评审

![](img/18ac11667c06ef28be00500e68b70893_208_0.png)

本节我要强调的最后一个功能涉及 **创建评审包** 选项。选择此选项并生成评审后，将创建一个 JMP 加载项并将其放置在当前研究的输出文件夹中。此加载项可以通过电子邮件与其他用户共享，或通过将其放置在其他人可访问的目录中来共享。双击该文件会将评审日志添加到 加载项 菜单中，并且可以随时查看此分析中的报告。在本地模式下运行时，您可能希望在包中添加研究数据，以便接收加载项的用户能够使用需要研究数据库的下钻功能，例如 Patient Profile。在这种情况下，加载项将首先使用 从文件夹添加研究 注册研究。在服务器模式下运行时，用户将能够访问评审中的所有下钻功能，因为注册的研究对所有有权访问的人都可用。可以通过 转到 视图 > 加载项 并取消选中 启用 来暂时关闭此加载项，或单击 注销 以永久将其从菜单中删除。在第 6 章中，我将更多地讨论在 JMP Clinical 中更新研究数据，当新快照可用时。

## 5.5 最后的想法

在本章中，我们专注于识别在同一研究中注册于两个或更多临床站点的患者，并描述了如何将分析扩展到识别在同一临床开发计划中的多个研究中注册的个人。这些分析表明，为所有试验收集身高和体重是有用的，而不仅仅是那些此类身体特征影响研究药物剂量或在疾病中起重要作用的研究。可以执行许多其他检查来评估研究参与者提供的数据质量。目前，**持续发现** 报告总结了 Findings 领域中没有变异的任何测试，而 **重复记录** 分析总结了受试者内部和跨受试者的重复测量变量集。此类分析可能有助于识别患者在完成问卷或日记时的任何异常趋势。使用 **分析 > 多变量方法 > 多变量与相关性** 对从 **多变量内点与外点** 或 **发现时间趋势** 生成的数据集中患者提供的数据（使用 **查看数据** 打开）进行分析，可能会识别出报告模式异常的任何受试者。

当然，在评估患者依从性及其报告的数据质量方面，还有更多工作要做。例如，未来检查相关测量相关性结构的开发可用于识别在协变量中表现出异常关系的受试者（甚至站点）[4,5]。此外，尽早识别给药中断的患者可以为研究者提供机会，咨询患者以防止更长或重复的给药中断。使用 CDISC 标准的好处是，评审工具可以在研究生命周期早期提供，让团队有机会进行干预并纠正方向，而不是在试验结束时总结问题的程度。

## 参考文献

- 1 Ross S. (2014). *概率模型导论，第 11 版*. Oxford, UK: Academic Press.
- 2 Buyse M, George SL, Evans S, Geller NL, Ranstam J, Scherrer B, LeSaffre E, Murray G, Elder L, Hutton J, Colton T, Lachenbruch P & Verma BL. (1999). 生物统计学在临床试验欺诈预防、检测和治疗中的作用. *医学统计学* 18: 3435-3451.
- 3 Bauer, H. (2012 年 8 月 29). 警惕体重秤：学习正确的称重方式. *Eat+Run 博客*. http://health.usnews.com/health-news/blogs/eat+run/2012/08/29/beware-the-scale-learn-the-right-way-to-weigh
- 4 Akhtar-Danesh A & Dehghan-Kooshkghazi M. (2003). 真实数据集与伪造数据集之间的相关结构有何不同？*BMC 医学研究方法学* 3(18): 1-9.
- 5 Taylor RN, McEntegart DJ & Stillman EC. (2002). 临床问卷数据中检测欺诈和其他数据异常的统计技术. *药物信息杂志* 36: 115-125.

# 6. 快照比较

- 6.1 简介 .................................................... 199
- 6.2 域键 ..................................................... 200
- 6.3 评审标志 .................................................... 212
- 6.3.1 记录级 .................................................. 212
- 6.3.2 患者级 ................................................. 214
- 6.4 添加和查看注释 ........................................ 217
- 6.5 使用评审标志 .............................................. 220
- 6.5.1 域查看器 ............................................. 220
- 6.5.2 人口统计分布 ...................................... 225
- 6.5.3 患者档案 .............................................. 228
- 6.5.4 AE 分布 ............................................... 232
- 6.6 最后的想法 .................................................. 237
- 参考文献 .......................................................... 238

## 6.1 简介

临床试验的数据应由尽可能多的人审查。每个人都带来一套独特的技能，这对于理解患者安全、方案依从性或可能影响最终分析的数据不足非常重要。临床数据审查极其耗时；导致这种长时间工作的主要原因涉及数据收集过程。为了在临床试验结束后尽早进行最终分析，数据在可用时即被收集和清理。此审查可能需要向临床站点发出查询，以纠正错误值或在当前可用信息不明确或不足时请求额外数据。因此，不仅要审查新数据，还要审查对先前可用数据的查询的响应，也



为评估其是否充分解决了感知到的不一致性而进行评估。此外，可能需要对全部数据进行审查，以确保结果随时间保持一致。跟踪任何给定数据点的状态有助于最大限度地减少研究团队的审查工作量。虽然数据库管理系统（DBMS）可以轻松管理和识别随时间变化的数据，但这些工具仅限于少数人使用，且此类审查功能很少用于分析所需的提交就绪数据集。此外，为支持临床数据审查而提供的表格和列表通常是用于最终临床研究报告的那些分析的略有修改版本。很少有资源可用于执行额外的编程，以在输出中突出新增或修改的值，从而简化审查。

如第1章所述，每天更新所需数据集并重新生成审查报告并不实际——审查人员难以应对不断变化的数据库！相反，会对研究数据库进行间歇性的“快照”，以反映当前收集的数据以及自上次快照以来的任何变更。将对快照进行审查，并生成必要的查询以解决数据中的任何不一致性或所提供信息中的任何缺口。这些快照的频率由入组情况、研究设计、患者人群以及临床试验剩余时间决定。了解自上次快照以来哪些数据已更改或已接收，不仅能加快审查过程，还能让研究团队有能力处理任何需要干预的近期问题。

本章详细介绍了JMP Clinical的快照比较功能，旨在简化临床试验的集中审查。当前数据快照与先前数据快照之间的比较可识别新增或修改的值，以便审查人员不会在先前已检查的数据上花费过多时间。在第200页的“6.2 域键”中，我描述了如何使用域键实现此类功能。第212页的“6.3 审查标志”记录了在受试者和记录级别创建的审查标志。这些审查标志可用于轻松识别并筛选出具有新数据的患者，或定位在临床试验过程中经历一次或多次修改的记录和变量。系统生成和用户生成的注释将在第217页的“6.4 添加和查看注释”中进行总结。我在第220页的“6.5 使用审查标志”中说明了上述审查功能在实践中的应用。此时，感兴趣的用户还可能希望查看第192页的“5.4 审查构建器：质量和欺诈”中描述的审查构建器，以便轻松且重复地从一个快照到下一个快照执行分析。在下面的讨论中，当我使用术语“记录”时，我指的是任何数据集的行。请注意，快照比较功能的当前实现不考虑来自试验设计域或关系数据集（即SUPPxx域或RELREC）的数据。

## 6.2 域键

为了说明快照比较功能，有必要在JMP Clinical中添加和更新研究。在本地模式下操作时，此任务很简单，因为对话框设置可随时用于访问相应数据。在服务器模式下，需要Nicardipine和Nicardipine Early Snapshot（要添加的研究）数据目录的位置（并且两组数据都需要复制到服务器）。提醒一下，虽然可以在服务器模式下执行本章或任何章节中的示例，但我建议您在本地计算机上执行示例，以最大限度地减少与可能在服务器上使用JMP Clinical的其他人员之间的混淆。有关在服务器环境中工作的简要说明，请参见第1.5节。

对于快照比较，我们通过从所有数据集中删除发生在01AUG1998[1]或之后的数据，模拟了Nicardipine试验的数据快照。此快照排除了完整试验中的几名参与者，并截断了其他几名患者的数据。此外，本研究不提供ADSL数据集，以模拟可能的场景：由于数据集中可能包含的派生人群标志和疗效终点，该数据集可能滞后于SDTM数据。要注册Nicardipine Early Snapshot，请转到“研究” > “从文件夹添加研究” > “设置” > “加载” > “Nicardipine Early Snapshot” > “确定”以加载示例设置（第201页的图6.1）。单击“运行”。这将把名为Nicardipine Early Snapshot的研究添加到Clinical Starter的“当前研究”下拉菜单中，以及所有临床对话框的“研究”下拉菜单中。

### 图6.1 添加研究Nicardipine Early Snapshot

![](img/18ac11667c06ef28be00500e68b70893_212_0.png)

然而，这仅是快照比较的第一步，因为我们只是刚刚注册了初始快照。添加研究后，将打开一个带有“打开重复项和键报告”按钮的窗口；单击此按钮将打开一个PDF文件，描述作为研究一部分注册的所有域的键（第202页的图6.2）。这就引出了一个问题：键究竟是什么？键通常让我们能够访问某物，无论是上锁的盒子还是一个房间。在讨论数据集时，键让我们了解数据集中记录或行的唯一性。CDISC SDTM实施指南[2]第3.2.1.1节定义了以下术语：

- 1 自然键是一个或多个值，其内容可唯一区分数据集中的每条记录（行）。例如，DM域中的每一行应代表不同的受试者。在此情况下，自然键可以是研究标识符（DM.STUDYID）和唯一受试者标识符（DM.USUBJID）。
- 2 代理键是人为建立的单变量标识符，用于唯一标识行。这可以包括任何xx.xxSEQ变量。例如，如果生命体征（VS）数据集包含200条记录，则VS.VSSEQ变量可以编号为1到200，以唯一标识这些行。

### 图6.2 添加Nicardipine Early Snapshot的结果

![](img/18ac11667c06ef28be00500e68b70893_213_0.png)

那么，为什么键很重要？为了检查数据集记录在任何两个相邻快照之间的差异，需要一种方法将这两个版本的记录链接在一起。键就是这种链接。否则，JMP Clinical无法知道从一个快照到下一个快照应匹配哪些记录。此外，如我在第6.4节中所述，为了保存或访问特定记录的注释，需要一种方法来归档注释，以便日后访问。来自重复项和键报告的Nicardipine Early Snapshot（及其延伸的Nicardipine）的键列于第203页的表6.1中。

### 表6.1 Nicardipine和Nicardipine Early Snapshot的键

| 域 | 键 |
| :--- | :--- |
| AE | STUDYID USUBJID AETERM AESTDTC |
| CM | STUDYID USUBJID CMTRT CMSTDTC |
| DM | STUDYID USUBJID |
| DS | STUDYID USUBJID DSTERM DSSTDTC |
| EG | STUDYID USUBJID EGCAT EGTESTCD VISITNUM EGDTC |
| EX | STUDYID USUBJID EXSTDTC |
| LB | STUDYID USUBJID LBTESTCD VISITNUM LBDTC |
| MH | STUDYID USUBJID MHTERM MHSTDTC |
| SV | STUDYID USUBJID VISITNUM |
| VS | STUDYID USUBJID VSTESTCD VISITNUM VSDTC VSSEQ |
| ADSL* | STUDYID USUBJID |

注：* 仅适用于Nicardipine

用户可以轻松定义键并将其提供给JMP Clinical。请注意，下面针对DM域的PROC CONTENTS输出显示数据集已排序（第204页的输出6.1）。由于数据已排序（即，Sorted YES），输出中在数据集变量描述之后提供了排序信息（即，Sorted DM.STUDYID DM.USUBJID）。此元数据存储在SAS格式的数据集中，用于对数据集进行排序的变量正是JMP Clinical用于定义研究键的变量。





## 输出 6.1 PROC CONTENTS 对 DM 域的输出

| CONTENTS 过程 | | | |
|---|---|---|---|
| 数据集名称 | PERM.DM | 观测数 | 906 |
| 成员类型 | DATA | 变量数 | 19 |
| 引擎 | V9 | 索引数 | 0 |
| 创建时间 | 11/30/2012 15:00:05 | 观测长度 | 288 |
| 上次修改时间 | 11/30/2012 15:00:05 | 已删除观测数 | 0 |
| 保护 | | 压缩 | NO |
| 数据集类型 | | 已排序 | YES |

### 变量及属性字母列表

| # | 变量 | 类型 | 长度 | 标签 |
|---|---|---|---|---|
| 11 | AGE | Num | 8 | 年龄 |
| 12 | AGEGU | Char | 10 | 年龄单位 |
| 16 | ARM | Char | 20 | 计划组别描述 |
| 15 | ARMCD | Char | 20 | 计划组别代码 |
| 16 | BRTHDTC | Char | 20 | 出生日期/时间 |
| 17 | COUNTRY | Char | 3 | 国家 |
| 18 | DMDTC | Char | 20 | 采集日期/时间 |
| 19 | DMIDY | Num | 8 | 采集研究日 |
| 2 | DOMAIN | Char | 2 | 域缩写 |
| 8 | INVIND | Char | 10 | 研究者标识符 |
| 9 | INVNAM | Char | 10 | 研究者姓名 |
| 14 | RACE | Char | 50 | 种族 |
| 6 | RFENDTC | Char | 20 | 受试者参考结束日期/时间 |
| 5 | RFSTDTC | Char | 20 | 受试者参考开始日期/时间 |
| 13 | SEX | Char | 1 | 性别 |
| 7 | SITEID | Char | 10 | 研究中心标识符 |
| 1 | STUDYID | Char | 7 | 研究标识符 |
| 4 | SUBJID | Char | 40 | 研究受试者标识符 |
| 3 | USUBJID | Char | 6 | 唯一受试者标识符 |

| 排序信息 | |
|---|---|
| 排序依据 | STUDYID USUBJID |
| 已验证 | YES |
| 字符集 | ANSI |

要将排序元数据保存到 SAS 格式的数据集中，编程团队可以采用以下任一方法：

```
PROC SORT data = DM out = library.DM;
   by STUDYID USUBJID;
run;
```

或

```
data library.DM(sortedby = STUDYID USUBJID);
   set DM;
run;
```

如果研究域未定义 SORTEDBY 元数据，JMP Clinical 将尝试根据 SDTM 实施指南中建议的变量存在情况来推导键。请注意，以这种方式推导的键可能不代表给定域的最佳变量集。这引出了一个重要问题：如果提供的键无法在每个域内唯一地定义记录，会发生什么？当研究首次添加到 JMP Clinical 时，**重复项和键报告**将详细列出基于提供或推导的键无法唯一确定的记录。这些记录（与首次注册研究时的所有记录一样）最初将在 JMP Clinical 中标记为“新”（“6.3.1 记录级”在第 212 页）。但是，对于存在重复项的特定键值集，系统或用户生成的任何记录级注释自然会关联到两条或更多记录。如果需要处理的重复项很少，这可能是可以接受的，但任何重复项都应作为潜在数据错误（错误输入两次的数据）或提供的键的缺陷进行审查。当研究数据更新且冗余仍然存在时，JMP Clinical 将无法在快照之间匹配这些记录。这些记录被称为非唯一，因为 JMP Clinical 无法评估快照之间是否发生了任何变化。同样，如果重复项很少，可以在每个快照中审查这些非唯一记录的正确性。对于**尼卡地平早期快照**，您会注意到合并用药（CM）域中存在多个重复项（图 6.3，第 206 页）。这是为了说明而故意设置的。

## 图 6.3 CM 域的重复项

### CM：带有重复项的键（如果 CMRF|g = 非唯一，则未与先前数据进行比较）

| 研究标识符 | 唯一受试者标识符 | 报告的药物、药品或疗法名称 | 用药开始日期/时间 | CM 审查标志 | 新快照频率 |
|---|---|---|---|---|---|
| NICSAH1 | 11008 | INSULINS | 1988-01-13 1719.00:00 | New | 2 |
| NICSAH1 | 121003 | PHENOBARBITAL | 1986-12-22 7121.00:00 | New | 2 |
| NICSAH1 | 122002 | PHENOBARBITAL | 1986-08-17 722.00:00 | New | 2 |
| NICSAH1 | 141063 | INSULINS | 1989-01-01 1003.30:00 | New | 2 |
| NICSAH1 | 141071 | MAGNESIUM HYDROXIDE | 1989-03-17 7118.30:00 | New | 2 |
| NICSAH1 | 142003 | GENTAMICIN | 1989-04-26 174.00:00 | New | 2 |
| NICSAH1 | 161001 | DEXAMETHASONE | 1986-04-21 7105.00:00 | New | 2 |
| NICSAH1 | 171006 | BENZODIAZEPINE | 1988-04-05 7113.30:00 | New | 2 |
| NICSAH1 | 171006 | HYDRALAZINE | 1986-04-09 7116.00:00 | New | 2 |
| NICSAH1 | 172001 | AMINODIPROPIC ACID | 1988-01-28 718.30:00 | New | 2 |
| NICSAH1 | 172001 | DEXAMETHASONE | 1986-02-08 7112.45:00 | New | 2 |
| NICSAH1 | 172003 | PHENOBARBITAL | 1988-07-20 703.00:00 | New | 2 |
| NICSAH1 | 191002 | MORPHINE | 1986-05-06 709.00:00 | New | 2 |
| NICSAH1 | 181004 | MEPERIDINE | 1988-06-09 7116.55:00 | New | 2 |
| NICSAH1 | 181004 | MEPERIDINE | 1986-06-09 723.40:00 | New | 2 |
| NICSAH1 | 181004 | MEPERIDINE | 1986-06-10 706.00:00 | New | 2 |
| NICSAH1 | 181004 | PHENOBARBITAL | 1988-06-09 7112.00:00 | New | 2 |
| NICSAH1 | 181004 | PHENOBARBITAL | 1986-06-09 7113.00:00 | New | 2 |
| NICSAH1 | 181004 | PHENOBARBITAL | 1988-06-09 7114.00:00 | New | 2 |
| NICSAH1 | 181005 | FUROSEMIDE | 1986-06-14 7115.00:00 | New | 2 |
| NICSAH1 | 181007 | CODEINE COMPOUND 1/2 | 1988-07-29 708.30:00 | New | 2 |
| NICSAH1 | 181009 | RANITIDINE | 1986-08-13 706.00:00 | New | 2 |
| NICSAH1 | 181009 | RANITIDINE | 1986-08-19 706.00:00 | New | 2 |
| NICSAH1 | 181012 | DEXAMETHASONE | 1986-08-29 706.00:00 | New | 2 |
| NICSAH1 | 181012 | DOPAMINE | 1988-08-26 7114.00:00 | New | 2 |
| NICSAH1 | 181012 | PHENOBARBITAL | 1988-08-29 708.00:00 | New | 2 |
| NICSAH1 | 181014 | DEXAMETHASONE | 1986-09-03 706.00:00 | New | 2 |
| NICSAH1 | 181014 | MULTIVITAMINS | 1988-09-09 7110.00:00 | New | 2 |
| NICSAH1 | 191015 | DEXAMETHASONE | 1986-10-23 706.00:00 | New | 2 |
| NICSAH1 | 181015 | MULTIVITAMINS | 1988-10-23 7109.00:00 | New | 2 |
| NICSAH1 | 181015 | MULTIVITAMINS | 1986-10-26 7109.00:00 | New | 2 |
| NICSAH1 | 181015 | PHENOBARBITAL | 1986-10-23 7112.00:00 | New | 2 |
| NICSAH1 | 181015 | PHENOBARBITAL | 1988-10-26 7110.00:00 | New | 2 |
| NICSAH1 | 191001 | PHENOBARBITAL | 1986-05-23 708.00:00 | New | 2 |
| NICSAH1 | 191001 | PHENOBARBITAL | 1986-05-23 708.00:00 | New | 2 |
| NICSAH1 | 191006 | LABETALOL HCL | 1989-05-17 7110.00:00 | New | 2 |

以下是有效使用 JMP Clinical 快照比较功能时需考虑的一些重要事项。

- 1 当使用添加研究报告之一首次在 JMP Clinical 中注册研究时，请务必查看重复项和键报告。识别每个域的键，并确保重复项保持在最低限度。理想情况下，不应存在重复项。否则，快照比较功能的实用性将不如其最终可能达到的程度。例如，如果使用上述 PROC SORT 代码仅按 xx.STUDYID 和 xx.USUBJID 对生命体征（VS）域进行排序，则每个受试者的所有记录都将被视为重复项。这些重复项将包括存在的多项检查（如心率、收缩压和舒张压）以及属于不同就诊的记录。这对于我们的目的几乎没有用处。

- 2 在规划键时考虑整个研究。例如，如果 VS 域中只有两条记录，分别属于两个不同的受试者，那么仅 xx.USUBJID 就足以区分这两条记录。但是，一旦收集更多数据，xx.USUBJID 很可能单独作为键不再足够。应让研究设计决定键的适当选择，并使用 SDTM 实施指南获取建议。

- 3 如果按照上述描述注册研究后存在大量重复项，请使用 研究 > 管理研究 > 移除研究 将研究从 JMP Clinical 中注销。一旦编程团队为数据集定义了更合适的键，即可重新注册研究。如果在 JMP Clinical 中注册研究花费很长时间，这可能表明记录之间存在大量重复项。

- 4 选择尽可能少的变量来定义键，并选择不太可能更改值的变量。如果构成键的一个或多个变量发生更改，目前无法将这些记录与记录的先前版本进行匹配，以观察随时间的变化或为这些记录定义的任何注释。但是，由于所有数据集记录都将唯一受试者标识符 (xx.USUBJID) 作为键的一部分，因此可以在受试者级别查看所有注释。有关注释的更多详细信息可在第 6.4 节中找到。请使用 SDTM 实施指南获取键的建议。

- 5 鉴于第 4 项，我建议不要使用依赖医学编码的术语作为键（例如，基于 MedDRA 的 AE.AEDECOD 或基于 WHODRUG 的 CM.CMDECOD）。这样做有两个原因。首先，医学编码可能无法立即获得。这为 AE.AEDECOD 的缺失值后来更改为非缺失编码术语提供了机会。其次，在研究过程中，有时编码术语可能会根据临床团队的新见解而更改。我建议使用原始术语，例如 AE.AETERM 或 CM.CMTRT。但是，如果团队在添加术语时认真进行编码，那么在实践中使用编码变量 xx.xxDECOD 可能也是可以的。

- 6 变量 xx.xxSEQ 或 xx.STUDYID、xx.USUBJID 和 xx.xxSEQ 集可能是很好的键，因为这些值不太可能更改。但是，必须仔细维护 xx.xxSEQ 变量，以确保特定记录的编号永远不会更改。例如，假设 CM 数据集包含两条记录（表 6.2，第 208 页），并通过查询更新了一个新药物，该药物实际上按日期介于前两条记录之间（表 6.3，第 208 页）。重要的是，任何新记录都应附加在末尾（并继续 CM.CMSEQ 的序列）。或者，如果像表 6.4（第 208 页）中那样删除了一条记录，



序列号必须保持一致（即，1 永远不能再次使用）。如果您的公司倾向于将 xx.xxSEQ 定义为所有记录的 1 到 N 或每个受试者的 1 到 n，而不考虑行值是什么，那么使用 xx.xxSEQ 作为键不是一个好选择。

- 7 或者，可以在每个域中包含一个非 CDISC 变量并将其添加到 SORTEDBY 元数据中。一个好的选择可能包括来自任何 DBMS 的记录标识符变量，但这可能需要将 DBMS 格式化以处理 CDISC 数据结构。这些非 CDISC 键可以在以后删除，以便将试验数据提交给监管机构。使用单个非 CDISC 变量作为键可以帮助避免快照之间非唯一匹配的问题。

### 表 6.2 伴随用药示例

| CM.CMSEQ | CM.CMTRT | CM.CMSTDTC |
|---|---|---|
| 1 | ASPIRIN | 03-20-1974 |
| 2 | IBUPROFEN | 03-27-1974 |

### 表 6.3 带有新记录的伴随用药示例

| CM.CMSEQ | CM.CMTRT | CM.CMSTDTC |
|---|---|---|
| 1 | ASPIRIN | 03-20-1974 |
| 2 | IBUPROFEN | 03-27-1974 |
| 3 | VITAMIN C | 03-24-1974 |

### 表 6.4 删除记录后的伴随用药示例

| CM.CMSEQ | CM.CMTRT | CM.CMSTDTC |
|---|---|---|
| 2 | IBUPROFEN | 03-27-1974 |
| 3 | VITAMIN C | 03-24-1974 |

> 提示 在 JMP Clinical 中注册研究时，查看**重复项和键报告**以评估域键是否定义得当。定义不正确的键可能会限制快照比较功能的有效性。

如果使用所选键时没有重复项，或者在“重复项和键”报告中存在可接受数量的重复项（例如 Nicardipine Early Snapshot），请相应地继续分析和审查数据。当有新快照可用时，转到 研究 > 管理研究 > 更新研究数据和元数据，为研究数据集提供新的 SDTM 和/或 ADaM 文件夹，然后单击 运行。对于 Nicardipine Early Snapshot，转到 研究 > 管理研究 > 设置 > 加载 > Nicardipine Early Snapshot > 确定 以更新到下一个快照（图 6.4，第 210 页）。单击 运行。这个“新”快照恰好是 Nicardipine 研究的完整 SDTM 数据集。如果选中，选项“排除治疗变量比较”将不会在 DM、ADSL 或 EX 中对治疗变量执行任何比较。此选项的存在是为了最大限度地减少可能因使用虚拟或盲法治疗代码并更新为实际治疗代码而发生的治疗变量之间的不必要输出。

### 图 6.4 针对 Nicardipine Early Snapshot 的管理研究

![](img/18ac11667c06ef28be00500e68b70893_221_0.png)

JMP Clinical 更新元数据后，将打开一个窗口，指出当前审查编号为 1（图 6.5，第 211 页；首次添加研究时，审查编号为 0）。打开差异报告按钮将打开一个 PDF 文档，该文档总结了未执行比较的非唯一记录、从前一个快照到当前快照发生更改的记录，以及已删除的记录。对于 Nicardipine Early Snapshot，DM、AE、CM 和 EX 域的记录存在更改，主要是由于可用结束日期。此外，CM 域具有未执行比较的非唯一记录。如果 Nicardipine Early Snapshot 有其他快照可用，我们将重复上一段中执行的更新研究数据和元数据的过程。

### 图 6.5 Nicardipine Early Snapshot 的管理研究结果

![](img/18ac11667c06ef28be00500e68b70893_222_0.png)

需要注意的是，JMP Clinical 期望所提供的目录在不同快照之间有所不同，并且如果数据中出现任何问题，通常最好维护这些目录以识别问题出现的时间点。用更新的数据集替换旧数据集并为新快照使用相同的目录，将导致 JMP Clinical 将新快照与其自身进行比较。

最后，快照比较是在相邻快照对之间执行的，如图 6.6（第 212 页）所示。通常，JMP Clinical 不会执行任意两个快照之间的比较，尽管有进取心的用户可以注册新研究并按适当顺序应用快照以获得所需的直接比较。作为这种方法的替代方案，审查系统生成的注释（如下所述）将说明记录在多个快照中的变化，以描述其完整历史记录。

### 图 6.6 如何执行快照比较

![](img/18ac11667c06ef28be00500e68b70893_223_0.png)

## 6.3 审查标志

### 6.3.1 记录级别

快照之间的比较以两种方式总结。第一种比较是在记录级别，提供每个域中每个不同键值集的详细信息。第二组标志在患者级别总结记录级别标志；这些标志将在下一节中描述。这些审查标志仅描述前一个和当前数据快照之间的关系；它们不旨在描述记录在整个临床试验过程中的历史记录。系统生成的注释可以帮助描述记录随时间的变化。请注意，记录级别审查标志与研究数据库独立保存。换句话说，不会对原始域数据集进行任何修改。可用的记录级别审查标志在表 6.5（第 213 页）中总结，并基于当前快照和前一个快照之间的特定键值集。请注意，虽然 ADSL 未包含在 **Nicardipine Early Snapshot** 的第二个数据快照中，但它很容易被包含。在这种情况下，由于它在前一个快照中不可用，所有记录级别标志都将是“新”。

### 表 6.5 记录级别审查标志

| 记录级别审查标志 | 详细信息 |
|---|---|
| 新 | 指示前一个快照中不可用的记录。当研究首次在 JMP Clinical 中注册时，所有记录都被视为新，即使是基于当前键被视为重复项的记录也是如此。 |
| 稳定 | 指示前一个快照和当前快照之间没有更改的记录。 |
| 已修改 | 指示前一个快照和当前快照之间至少有一个变量发生更改的记录。 |
| 非唯一 | 指示由于键值重复而未在前一个快照和当前快照之间进行比较的记录。这种重复可能仅存在于前一个快照、仅存在于当前快照或两者中。在当前快照中标记为非唯一但作为单条记录存在的记录意味着键在前一个快照中重复。在当前快照中标记为非唯一且作为多条记录存在的记录可能意味着键在前一个快照中重复，或者该区别是新的。记录级别注释可以帮助区分这些情况。 |
| 已删除 | 指示前一个快照中可用但当前快照中不可用的记录。这可能是由于特定记录的键值发生更改。通常，此审查标志仅通过在 研究 > 域查看器 中钻取才可见，因为这些记录在当前快照中不可用。 |

记录级别审查标志是形式为 xxRFlg 的 SAS 变量，标签为“XX 审查标志”。对于 ADSL，ADSLRFlg 变量的标签为“ADSL 审查标志”。

### 6.3.2 患者级别

患者级别审查标志在患者级别总结记录级别标志，尽管这些标志不考虑非唯一记录之间或自前一个数据库以来已删除的记录中可能存在或不存在的任何更改。在这种情况下，用户应在使用 **管理研究** 更新数据后**打开差异报告**，以确定是否存在审查标志可能不完全准确的受试者。可以使用 **研究 > 域查看器** 审查具有大量重复项的域。请注意，这些患者级别审查标志仅描述前一个和当前数据快照之间的关系，并不描述记录在整个临床试验过程中的历史记录。系统生成的注释无法帮助描述研究参与者的记录随时间的变化。请注意，患者级别审查标志与研究数据库独立保存。换句话说，不会对原始数据集进行任何修改。可用的患者级别审查标志在表 6.6（第 214 页）中总结，并基于每个唯一受试者标识符 (xx.USUBJID) 的当前记录级别标志集。患者级别审查标志是名为 ReviewFlag 的 SAS 变量，标签为“审查标志”。

### 表 6.6 患者级别审查标志

| 患者级别审查标志 | 详细信息 |
| :--- | :--- |
| 稳定 | 指示没有新记录或已修改记录的参与者。 |
| 新记录 | 指示至少有一条可用新数据记录的参与者。该个体也可能有已修改的记录。 |
| 已修改记录 | 指示没有新记录，但在前一个快照和当前快照之间至少有一条记录发生了更改的参与者。 |
| 新增 | 指示前一个快照中不存在的参与者。其所有数据均被视为新。 |

患者审查标志可用于创建数据过滤器，以筛选出具有新数据或已修改数据的个体。既然 **Nicardipine Early Snapshot** 已更新为最完整的 SDTM 数据集，让我们使用 **受试者实用程序 > 审查状态分布** 来检查数据。在早期版本的 JMP Clinical 中，**审查状态分布** 报告是审查人员轻松识别尚未审查的患者档案的一种方式。此报告还可用于根据审查标志识别和定义患者子集。单击 **运行** 以为 **Nicardipine Early Snapshot** 生成 **排除筛选失败的所有受试者**（请参阅 **筛选器** 选项卡）的输出。在图 6.7（第 215 页）中，患者档案审查状态、患者级别



审核标志以及系统定义或用户定义注释的存在情况在直方图中进行了汇总。对我们最感兴趣的是审核状态（Review Status）的直方图。我们可以立即观察到，861名研究参与者（未被视为筛选失败者的95.5%）在当前快照和先前快照之间没有数据变更。这对于希望排除没有新数据可供检查的患者的审核人员来说是一个巨大优势。在 **数据过滤器（Data Filter）** 中单击 **与（AND）** 以添加审核标志，因为这将使选择具有新数据或修改数据的受试者变得容易得多（第216页的图6.8）。将直方图子集化为未被视为稳定（Stable）的受试者。

### 图6.7 审核状态分布

![](img/18ac11667c06ef28be00500e68b70893_226_0.png)

### 图6.8 带有患者级审核标志的数据过滤器

![](img/18ac11667c06ef28be00500e68b70893_227_0.png)

在这41名个体中，有11名在此快照中是新可用的，29名有其他记录需要审核，还有1名个体对先前快照中已存在的记录至少有一项修改（例如，也许一个正在进行的不良事件终于解决）。单击“创建受试者过滤器（Create Subject Filter）”下钻，将此过滤器命名为“新数据（New Data）”，然后单击确定（第217页的图6.9）。此过滤器将允许分析人员使用报告对话框的“过滤器（Filters）”选项卡上的受试者过滤器（Subject Filter）下拉框，将大多数分析子集化为这41名个体的数据。请注意，应用这些过滤器并不会将这些个体的记录子集化为可能为新数据或修改数据的记录，但通过移除没有新数据或修改数据的受试者，我们节省了巨大的精力。我将展示如何将记录级审核标志纳入分析和报告，内容见“6.5 使用审核标志（6.5 Using Review Flags）”第220页。

### 图6.9 命名受试者过滤器

![](img/18ac11667c06ef28be00500e68b70893_228_0.png)

## 6.4 添加和查看注释

“添加注释（Add Notes）”和“查看注释（View Notes）”下钻功能在大多数JMP Clinical分析和报告中均可用（第218页的图6.10）。这些功能允许用户创建和查看关于任何可能日后需要回顾的异常发现或趋势的注释，例如将这些详细信息包含在临床研究报告中。在JMP Clinical 5.0之前，注释可以在分析级、受试者级或记录级创建。从JMP Clinical 5.0开始，用户还可以在基于风险的监测（Risk-Based Monitoring）菜单中的某些报告中，在站点和国家级别创建注释。创建的注释类型取决于特定报告，以及当前活动数据表中是否选择了数据。数据通常是由于在报告中选择各种功能或使用数据过滤器（Data Filter）对结果进行子集化而被选择的。如果在本地模式下使用JMP Clinical，所有注释均限于其计算机上的单个个人。如果在服务器模式下工作，使用“添加注释（Add Notes）”创建的任何注释都将可供任何有权访问特定研究的人使用。系统注释也会生成并可用，以告知用户与特定域和键值关联的记录是否已被删除或重复，或者一个或多个变量中是否存在修改。注释在生成时会加上日期时间戳。可用的注释类型在第218页的表6.7中有所描述。

### 图6.10 添加注释和查看注释下钻

![](img/18ac11667c06ef28be00500e68b70893_229_0.png)

### 表6.7 JMP Clinical中可用的注释

| 注释类型 | 详细信息 |
|---|---|
| 分析 | 可以在分析或报告级别创建注释。为此，不能从任何数据表中选择数据。单击 **添加注释（Add Notes）** 时，注释窗口将显示 **为当前流程输出输入注释（Enter a Note for the Current Process Output）**。注释使用报告名称进行归档。要查看分析级注释，请在当前活动数据表中未选择任何数据的情况下单击 **查看注释（View Notes）**。这也将显示在报告中创建的患者级或记录级注释。分析级注释的唯一受试者标识符（Unique Subject Identifier (xx.USUBJID)）、键（Keys）和键值（Keys Values）为缺失值。 |
| 患者 | 可以在患者或受试者级别创建注释。当从包含唯一受试者标识符（Unique Subject Identifier (xx.USUBJID)）的数据表中选择行并单击 **添加注释（Add Notes）** 时，注释窗口将显示 **为选定受试者输入注释（Enter a Note for Selected Subjects）**。注释使用 xx.USUBJID 和报告名称进行归档。要查看特定受试者的注释，请在选中这些个体时单击 **查看注释（View Notes）**。这也将显示这些受试者可用的所有记录级注释。在患者剖析器中创建的注释是在患者级别创建的。患者级注释的键（Keys）和键值（Keys Values）为缺失值。 |
| 记录 | 可以使用 **研究 > 域查看器（Studies > Domain Viewer）**（第6.5.1节）在记录级别创建注释。当从数据表中选择行并单击 **添加记录级注释（Add Record-Level Notes）** 时，注释窗口将显示 **为选定记录输入注释（Enter a Note for Selected Records）**。注释使用 xx.USUBJID、键及其值、CDISC域和报告名称进行归档。系统也会生成记录级注释，以描述已被删除或重复的记录，或者特定记录的一个或多个变量中是否存在修改。系统生成的记录级注释将用户列为 JMP Clinical。要查看特定记录的注释，请在选中这些记录时单击 **查看记录级注释（View Record-Level Notes）**。单击 **查看域注释（View Domain Notes）** 显示所选域的所有记录级注释。记录级注释的键（Keys）和键值（Keys Values）具有非缺失值。 |
| 国家 | 可以在 **基于风险的监测（Risk-Based Monitoring）** 菜单（第2-3章）中的某些报告内，在国家级别创建注释。当从包含国家（Country (DM.COUNTRY)）但不包含唯一受试者标识符（Unique Subject Identifier (xx.USUBJID)）或研究站点标识符（Study Site Identifier (DM.SITEID)）的数据表中选择行并单击 **添加注释（Add Notes）** 时，注释窗口将显示 **为选定国家输入注释（Enter a Note for Selected Countries）**。注释使用 DM.COUNTRY 和报告名称进行归档。要查看特定国家的注释，请在选中这些国家时单击 **查看国家注释（View Country Notes）**。国家级注释的国家（Country）具有非缺失值。 |
| 站点 | 可以在基于风险的监测（Risk-Based Monitoring）菜单（第2-3章）中的某些报告内，在站点级别创建注释。当从包含研究站点标识符（Study Site Identifier (DM.SITEID)）但不包含唯一受试者标识符（Unique Subject Identifier (xx.USUBJID)）的数据表中选择行并单击 **添加注释（Add Notes）** 时，注释窗口将显示 **为选定站点输入注释（Enter a Note for Selected Sites）**。注释使用 DM.SITEID 和报告名称进行归档。要查看特定站点的注释，请在选中这些站点时单击 **查看注释（View Notes）**。站点级注释的研究站点标识符（Study Site Identifier (DM.SITEID)）具有非缺失值。 |

## 6.5 使用审核标志

### 6.5.1 域查看器

在本节中，我将描述用户可以利用快照比较功能为分析提供的审核标志的几种方式。例如，可从“研究（Studies）”菜单中使用的域查看器，提供了一种更传统的方式来审核临床试验，即各个域以 JMP 数据表的形式呈现。类似于电子表格，可以对数据进行排序并创建其他变量，以审核任何单个受试者的数据。然而，与典型的电子表格不同，JMP 的强大功能和灵活性触手可得，可用于进一步分析和绘制此数据。还有许多其他好处。

从域查看器对话框中，可以使用“选择分析人群（Select Analysis Population）”或“受试者过滤器（Subject Filter）”下拉菜单对数据进行子集化。这些选项使得最初将所有域子集化为属于安全人群的受试者、满足特定人口统计学标准的患者子集，或通过应用在第6.3.2节中创建的“新数据（New Data）”过滤器的那些具有新数据或修改数据的个体变得简单。目前，请为“尼卡地平早期快照，排除筛选失败的所有受试者（Nicardipine Early Snapshot for All Subjects Excluding Screen Failures）”运行对话框。





## 图 6.11 域查看器的初始视图

![](img/18ac11667c06ef28be00500e68b70893_232_0.png)

最初，域查看器的仪表板不显示任何数据（图 6.11，第 221 页）。可以从“域”下拉菜单中选择域，并通过单击“查看域”下钻来打开。打开 DM 数据表；902 行表示有 902 名患者目前不被认为是尼卡地平早期快照研究的筛选失败者（图 6.12，第 222 页）。彩色行标记表明域查看器相对于标准电子表格的额外优势，即它们是第 212 页“6.3.1 记录级”中描述的记录级审核标志的视觉提示。第 222 页的表 6.8 描述了每个记录级审核标志的颜色。

## 图 6.12 带有 DM 数据的域查看器

![](img/18ac11667c06ef28be00500e68b70893_233_0.png)

## 表 6.8 记录级审核标志状态的行标记颜色

| 记录级审核标志 | 颜色 |
| :--- | :--- |
| 新建 | 黄色 |
| 稳定 | 绿色 |
| 已修改 | 红色 |
| 非唯一 | 黑色 |
| 已删除 | N/A，因为已删除的记录在域中不可用 |

## 图 6.13 不同审核标志和行标记颜色的示例

| 研究标识符 | 域缩写 | 唯一受试者标识符 | ...的受试者标识符 | 受试者参考开始日期/时间 | 受试者参考结束日期/时间 | 研究站点标识符 |
|---|---|---|---|---|---|---|
| 580 | NCCIHA4H | DM | 321077 | 321077 | 1899-06-17T15:00:00 | 1899-06-17T16:00:00 | 32 |
| 581 | NCCIHA4H | DM | 321038 | 321038 | 1899-07-07T12:50:00 | 1899-07-07T13:50:00 | 32 |
| 582 | NCCIHA4H | DM | 321039 | 321039 | 1899-07-07T07:45:00 | 1899-07-07T13:00:00 | 32 |
| 583 | NCCIHA4H | DM | 321040 | 321040 | 1899-07-27T12:25:00 | 1899-08-01T21:00:00 | 32 |
| 584 | NCCIHA4H | DM | 321041 | 321041 | 1899-07-27T11:55:00 | 1899-08-17T12:00:00 | 32 |
| 585 | NCCIHA4H | DM | 321042 | 321042 | 1899-08-02T11:50:00 | 1899-08-02T12:00:00 | 32 |
| 586 | NCCIHA4H | DM | 321043 | 321043 | 1899-08-07T13:30:00 | 1899-08-17T16:00:00 | 32 |
| 587 | NCCIHA4H | DM | 321044 | 321044 | 1899-08-07T12:55:00 | 1899-08-17T15:00:00 | 32 |
| 588 | NCCIHA4H | DM | 321045 | 321045 | 1899-08-17T12:55:00 | 1899-08-17T15:00:00 | 32 |

这些实心圆标记使识别带有新建或已修改数据的行，或那些非唯一的记录变得容易，以简化审核。向下滚动到第 580 行以查看其他审核标志的示例（图 6.13，第 223 页）。注意带有红色标记的记录，它们指示自上次快照以来具有一个或多个变量修改的行。带有修改的变量，这里仅为受试者参考结束日期/时间 (DM.REFENDTC)，其单元格以红色突出显示。虽然红色表示有关联更改的变量，但它不描述实际修改。实心圆标记已被星号替换，以指示带有关联记录级注释的行。记录级注释通常由系统生成以描述重复项，或者，在此示例中，描述记录内变量的修改。选择三个带有红色标记的行并单击查看记录级注释。注释数据表（每个受试者每个修改变量一条）告诉我们，参考结束日期在上次快照中缺失，很可能是因为患者在试验中仍在进行中（图 6.14，第 223 页）。通过这种方式，分析师可以查看跨多个快照的记录更改。请注意，红色标记始终是星号，因为始终会有至少一条注释存在以描述修改。要查看此域的所有记录级注释，请单击查看域注释。

## 图 6.14 数据修改患者的记录级注释

| 唯一受试者标识符 | 研究编号 | 年龄 | 患者名/姓 | 注释 | 注释日期 |
|---|---|---|---|---|---|
| 321044 | Nondisplay Early Snapshot | STUDY01 US/820 | NCCI4H-321044 | 受试者参考结束日期/时间 (FEFTDTC) 的值更改，从缺失更改为 1899-08-17T16:00:00 | 12Jan2014:15:50:27 |
| 321045 | Nondisplay Early Snapshot | STUDY01 US/820 | NCCI4H-321045 | 受试者参考结束日期/时间 (FEFTDTC) 的值更改，从缺失更改为 1899-08-17T15:00:00 | 12Jan2014:15:50:27 |
| 321046 | Nondisplay Early Snapshot | STUDY01 US/820 | NCCI4H-321046 | 受试者参考结束日期/时间 (FEFTDTC) 的值更改，从缺失更改为 1899-08-17T16:00:00 | 12Jan2014:15:50:27 |

虽然大多数记录级注释是系统生成的，但用户可以自由创建自己的记录级注释来描述数据中的异常特征。例如，转到第 289 行以识别年龄为 108 岁的患者。选择该行并单击添加记录级注释以添加注释，指示该受试者在年龄方面是异常值（图 6.15，第 224 页）。这将绿色实心圆标记更改为星号，以指示此记录现在有可用注释（图 6.16，第 224 页）。请注意，如果在创建注释时选择了多个行，则为每个记录创建相同的单独注释。在域查看器中，当数据表的行被选中时，添加注释和查看注释下钻将分别创建和查看受试者级注释。当未选择任何行时，注释在分析级别创建或查看。查看分析级注释包括用户创建的任何记录级或受试者级注释。更改域将关闭当前打开的数据表。

## 图 6.15 第 289 行的记录级注释

![](img/18ac11667c06ef28be00500e68b70893_235_0.png)

## 图 6.16 行标记指示有新注释可用

| | 研究标识符 | 域缩写 | 唯一受试者标识符 | 年龄 |
|---|---|---|---|---|
| * | 289 | NICS AH1 | DM | 21025 | 108 |

域查看器的其他下钻包括：

- 1 显示重复项打开一个汇总重复行的数据表。将域更改为 CM 并使用此下钻来查看此域中存在的重复记录。这包括以下记录：
  - a 非唯一，即当前快照和先前快照中键上都存在的重复项，以及
  - b 新建，即当前快照中仅存在的键有多个实例。
- 2 显示域键打开一个窗口，描述当前如何确定数据表中记录的唯一性。
- 3 显示已删除记录打开一个数据表，其中包含先前快照中但当前快照中不可用的记录。虽然这可能表示真正删除的记录，但也可能指示具有一个或多个键变量更改的行（如果是这种情况，这些记录将是新建）。如果需要，查看与已删除记录关联的注释并将其添加到相应的新建记录。或者，为新建记录创建记录级注释，以确保查看与此患者关联的所有注释（唯一受试者标识符更改的可能性极低）。尼卡地平早期快照没有可查看的已删除记录。

最后，首次打开数据表时，它们被锁定以防止对表内数据进行任何意外更改。要解锁数据表，请打开数据表旁边的左侧选项卡以显示菜单，单击红色三角形，然后选择锁定数据表。现在可以向表中添加变量、应用公式或执行排序（图 6.17，第 225 页）。

## 图 6.17 为进行更改而解锁数据表

![](img/18ac11667c06ef28be00500e68b70893_236_0.png)

### 6.5.2 人口统计分布

打开“人口统计和访视 > 人口统计分布”。在“筛选器”选项卡上，选择“新建数据受试者筛选器”（图 6.18，第 226 页）。为尼卡地平早期快照单击“运行”。输出（图 6.19，第 227 页）汇总了 41 名个体的人口统计信息，这些个体要么在此快照中引入，要么在至少一条记录中有修改但没有新数据（已修改记录），要么有新记录或修改（新建记录）。请注意，虽然这些受试者有新记录或修改，但这未必与人口统计分布中汇总的记录有任何关系（引入的受试者除外，其所有内容均为新建）。既然尼卡地平早期快照的数据至少已更新一次，数据筛选器现在包括 DM 的记录级审核标志（图 6.20，第 228 页）。这使得可以选择 DM 域中为新建、已修改或稳定的记录。由于人口统计信息在首次进入任何临床试验时收集，在数据筛选器中选择新建会筛选出自上次快照以来新加入研究的 11 名患者。在此，17 名患者的人口统计信息无变化（稳定），而 13 名参与者的人口统计数据有一个或多个修改。单击“查看注释”并按域对数据表进行排序显示，DM 的所有更改都涉及受试者参考结束日期/时间 (DM.RFENDTC)，目前未在“分布详细信息”选项卡中汇总（但可通过“查看数据”获得）。因此，实际上，只有 11 条新建记录代表自上次快照以来人口统计呈现的变更。筛选出被视为已修改的记录并单击“患者档案”。





### 图 6.18 使用主题筛选器选择具有新增或修改数据的患者

![](img/18ac11667c06ef28be00500e68b70893_237_0.png)

### 图 6.19 具有新增或修改数据的主题的人口学结果

- 人口分布详情 | 治疗比较 | 人口学表格

### 分布

### 年龄

![](img/18ac11667c06ef28be00500e68b70893_238_0.png)

### 性别

| 类别 | 计数 |
|---|---|
| M | 15 |
| F | 26 |

### 种族

| 类别 | 计数 |
|---|---|
| WHITE | 31 |
| OTHER | 3 |
| BLACK OR AFRICAN AMERICAN | 7 |

### 分位数

### 汇总统计

### 计划组别描述

| 组别 | 计数 |
|---|---|
| 安慰剂 | 22 |
| NBC 15 | 18 |

### 研究站点标识符

| 站点 ID | 计数 |
|---|---|
| 46 | 2 |
| 45 | 1 |
| 44 | 2 |
| 42 | 2 |
| 40 | 3 |
| 39 | 1 |
| 33 | 1 |
| 32 | 8 |
| 30 | 2 |
| 19 | 2 |
| 12 | 2 |
| 09 | 2 |
| 02 | 3 |
| 02 | 1 |

### 国家

| 国家 | 计数 |
|---|---|
| USA | 41 |

### 图 6.20 数据筛选器中的 DM 记录级审核标志

![](img/18ac11667c06ef28be00500e68b70893_239_0.png)

### 6.5.3 患者档案

在执行上一节的分析后，为患者 321041 选择档案。或者，如果当前未打开任何 JMP Clinical 输出，请转到 **主题实用程序 > 选择主题的档案** 并从列表中选择 321041，这是一名其参与情况跨越研究快照两侧的个体（第 229 页的图 6.21）。我们之前已查看过示例患者档案，但对于数据至少更新过一次的研究，左侧面板中会出现一个新按钮：**显示新增或修改的记录**（第 230 页的图 6.22）。选择此按钮会重新绘制档案子集数据，仅包括状态为新增（New）、至少有一个变量被修改（Modified）、或由于前一个或当前数据快照中记录重复而无法比较（Non-Unique）的记录。这也会对 **表格** 选项卡中显示的表格档案进行子集筛选；稳定记录（Stable records）被排除。新的图形档案在第 231 页的图 6.23 中展示。

### 图 6.21 选择主题的档案对话框

![](img/18ac11667c06ef28be00500e68b70893_240_0.png)

来自保持不变的记录的第 1、2 和 3 次访视的数据已从分析器中移除（基于符号的缺失）。这包括病史术语、访视出席情况、实验室和生命体征结果，以及诸如对乙酰氨基酚之类的合用药物。来自新增或修改记录的数据仍然保留。要识别具体修改，**查看注释**按钮会显示 JMP Clinical 生成的所有注释（第 232 页的图 6.24）。大多数变更是由于首次快照时正在进行的不良事件或研究用药使用引起的，这两者在新快照中均有可用的结束日期。这解释了为什么在选择**显示新增或修改的记录**后，较早访视开始的不良事件仍会列在档案中。再次强调，这是上一节首次描述的一个重要点；审核标志位于记录级别。修改记录的单个变量值的更改可通过注释查看。由于重复导致的非唯一记录（本主题不存在此问题）也会在此数据表中识别出来。档案中显示的所有其他值对于此主题均可视为新增。要将档案返回到包含所有数据的先前状态，请单击**显示所有记录**。

### 图 6.22 包含所有记录的患者档案

![](img/18ac11667c06ef28be00500e68b70893_241_0.png)

### 图 6.23 具有新增或修改记录的患者档案

![](img/18ac11667c06ef28be00500e68b70893_242_0.png)

### 图 6.24 详细说明修改记录的注释

![](img/18ac11667c06ef28be00500e68b70893_243_0.png)

### 6.5.4 不良事件分布

转到 事件 > 不良事件 > 不良事件分布。单击选项 按主题统计事件多次出现次数 以汇总不良事件域的所有行，否则分析会通过选择最早、最严重的事件来折叠每个术语的多次出现（在对话框中单击 ? 以了解详细信息）。确保已移除 筛选器 选项卡上的 主题筛选器。为 Nicardipine Early Snapshot 运行报告。报告最初按 要使用的治疗或比较变量 显示不良事件的直方图。虽然在对话框中选择了 Actual，但 Nicardipine 研究没有可用的 DM.ACTARM；因此治疗默认为 计划组别描述 (DM.ACTARM)。类似于第 225 页的“6.5.2 人口学分布”中的人口学部分，此处的数据筛选器包含不良事件的记录级审核标志，以便用户可以将显示内容子集化为新增、修改或稳定的事件（第 233 页的图 6.25）。此外，单击 AND 将 DM 审核标志添加到数据筛选器。这为用户提供了额外的灵活性来选择事件，例如新入组主题的不良事件（DM 审核标志 = “新增”）。清除数据筛选器，并将事件子集化为身体系统或器官类别为 CARDIAC DISORDERS 的事件。在 AE 堆叠下钻取中单击 AE 审核标志，以按记录级审核标志为图中的柱子着色（第 234 页的图 6.26）。这有助于描述从先前快照到当前快照的事件分布差异，以突出安全性中的任何异常模式。对于此有限示例，它使我们可以看到 CARDIAC DISORDERS 没有出现新的事件类型。将人口学分组更改为 无 将无论治疗如何对所有事件进行分组。

### 图 6.25 带有审核标志的不良事件分布

![](img/18ac11667c06ef28be00500e68b70893_244_0.png)

### 图 6.26 按 AE 记录级审核标志着色的心脏疾病

![](img/18ac11667c06ef28be00500e68b70893_245_0.png)

为说明 JMP Clinical 5.0 的新增功能，请转到 列 > 转换字符数据（第 235 页的图 6.27）。CDISC 中的大多数日期时间字段均显示为字符变量，因为这样可以提供任何部分信息。虽然这种方法有好处，但将这些日期添加到 JMP 数据筛选器意味着我们必须选择特定日期。换句话说，选择日期范围不够直观。转换不良事件的开始日期/时间，以创建 AE 开始日期的数值版本。此操作会将变量的数值版本添加到基础数据表中。单击 AND 将不良事件的数值开始日期/时间添加到数据筛选器中，它应位于变量列表的末尾（第 236 页的图 6.28）。现在可以将事件子集化为感兴趣的特定日期范围。

### 图 6.27 转换字符日期

将 ISO 8601 字符日期转换为数值日期。这会向数据表添加数值日期。

### 选择 ISO 8601 字符日期

- 高级别组合术语
- 身体系统或器官类别
- 严重程度/强度
- 严重不良事件
- 研究用药处理措施
- 因果性
- 不良事件结局
- 不良事件开始日期/时间
- 不良事件结束日期/时间
- AE 审核标志

### 将选定列转换为角色

- 日期变量
- 不良事件开始日期/时间

过程描述

运行   取消

### 图 6.28 数值日期已添加到数据筛选器

![](img/18ac11667c06ef28be00500e68b70893_247_0.png)

关于记录级审核标志的最后一点起初可能有点令人困惑。在汇总域中的单个记录（例如 DM 分布 或 选择了按主题统计事件多次出现次数的 AE 分布）时，审核标志在数据筛选器中当然很有用。当分析折叠域中的记录时，例如未选择按主题统计事件多次出现次数选项的 AE 分布，则需要更谨慎地使用审核标志。为什么呢？在这种情况下，JMP Clinical 为分析中的每个主题选择一个代表性不良事件（在此例中为最早且最严重的事件）来表示每种不良事件类型，并且此选择不考虑 AE 审核标志（新增、修改、稳定）。在此情况下，当我将分析筛选为新增事件时，我只是子集化为分析碰巧选择的新增事件。可能还有其他新增事件未被分析选择，因为可能选择了更早、更严重的稳定事件。

如何在选择更早、最严重的不良事件时，既能运行默认的 AE 分析，又仅在此分析中考虑新增事件？首先，取消选择 按主题统计事件多次出现次数。在 筛选器 选项卡中，对于 包含以下不良事件，选择 新增（第 237 页的图 6.29）。这将把 AE 子集化为新增事件，同时应用 常规 选项卡上的 包含不良事件 筛选器和 事件 类型。分析随后将选择 the


报告中最早、最严重（New）的事件。若要考虑所有事件，请将“包含以下不良事件”改回为 All。要获得类似于筛选为新事件的效果，可在“包含以下不良事件”的筛选器中编写 aerflg = "New"。另一个示例见第 237 页的图 6.30，键入 aerflg ne "New"（其中 ne 表示“不等于”）或 aerflg in ("Stable","Modified")，以将分析限制为先前可用的不良事件。

### 图 6.29 使用记录级标志筛选为新事件

![](img/18ac11667c06ef28be00500e68b70893_248_0.png)

### 图 6.30 使用 Where 语句筛选为先前事件

![](img/18ac11667c06ef28be00500e68b70893_248_1.png)

### 6.6 结语

在本节中，我总结了快照比较功能，该功能可加快从一个快照到下一个快照的临床审查。此功能对生物统计学家在准备锁定研究数据库时也很有用。在每次数据库锁定中，经常会出现必须在 DBMS 中跟踪并在研究数据库中确认的未解决查询。快照比较功能使研究统计人员能够轻松证明必要的更改已正确实施，同时也能确保数据库中未发生其他意外更改。

目前，记录级快照比较功能在大多数发现、不良事件、事件和干预报告以及 DM 分布中显示，方法是在报告数据筛选器中提供记录级审查标志，或在报告对话框的筛选选项卡上提供“包含以下...”选项，以便轻松将分析子集化为新记录。这些记录级功能不适用于基于风险的监测或欺诈检测菜单。但是，如第 214 页“6.3.2 患者级”中所做的那样，用户可以创建受试者级筛选器“6.3.2 患者级”第 214 页，以将欺诈检测分析子集化为具有新数据或修改数据的患者。

如我在引言中所述，快照比较功能的当前实现不考虑试验设计域或关系数据集（即 SUPP 域或 RELREC）中的数据。对于试验设计域，这可能不太令人担忧，因为这些数据完全由试验赞助商提供；SUPP 域和 RELREC 中数据的比较当然更为重要。根据我的经验，SUPPxx 域通常仅包括引导性问题或特定于域的研究者评论，因此从一个快照到另一个快照仔细跟踪这些数据可能不太令人担忧。但是，如果用户希望利用其 SUPPxx 数据集的快照比较，则可以将适当的 SUPPxx 变量包含在其 SDTM 域中，以便在 JMP Clinical 中进行分析。SUPPxx 域的快照比较将在未来版本中实现。

### 参考文献

- 1 Haley EC, Kassell NF 和 Torner JC. (1993). 关于脑动脉瘤性蛛网膜下腔出血的高剂量静脉注射尼卡地平随机对照试验. 神经外科杂志 78: 537-547.
- 2 CDISC 提交数据标准团队. (2013). 研究数据汇总模型实施指南：人体临床试验，第 3.2 版. Round Rock, TX: 临床数据交换标准联盟.

# 7. 结语

- 进行中的工作 ........................ 239
- 保持联系 ........................ 240

## 进行中的工作

在本书中，我总结了几种方法论，以实现临床试验的集中监测，并以一个示例心血管研究来说明概念。方法包括 TransCelerate BioPharma Inc. 概述的基于风险的监测（RBM）方法、众多用于识别质量问题或欺诈的统计和图形技术，以及数据快照之间的比较，以便在试验进展过程中轻松识别新数据或修改的数据。此外，我还描述了这些工具的实现，涉及执行各种分析所需的 CDISC 域和变量。这一点尤为重要。尽管“CDISC”或“数据标准”这两个术语未出现在本书标题的任何位置，但它们对于有效审查临床试验所呈现的统计或可视化同样重要。我期待这些标准成为监管提交的要求之日。这些数据标准不仅将简化监管审查流程以及参与药物开发的各个实体之间的交互，还将使跨临床试验赞助商和时间的治疗安全性和有效性的元分析更加直接。

我在每章结束时都做了笔记，描述了 JMP Clinical 中潜在新功能的未来发展。为完善展示，未来的发展是直接的，例如包括引用的欺诈检测技术的其他报告，尽管尚未实现。其他增强功能将需要用户反馈，以了解如何最好地构建丰富且信息丰富的审查，以预测适当的后续问题以完善。有些功能只需等待所有必要的组件到位，以便向用户提供。也许最后这一点的最佳示例涉及预测质量或安全问题，以便赞助商在问题恶化到不可接受的水平之前进行干预。JMP Clinical 和 JMP Genomics 已经拥有专门针对生命科学应用需求量身定制的复杂预测建模功能；仍需工作将这些模型集成到 RBM 报告中以实现直接实现。

与此同时，已有足够的功能可大大改进当前的临床审查方式。更进一步，JMP Clinical 是临床试验团队每位成员都可以使用并从中受益的软件，代表了高效药物开发的新范式。拥抱现代药物开发需要时间；员工需要培训，需要编写和采用新的标准操作程序，方法需要开发和完善，新系统需要到位。正如中国哲学家老子曾经所说，“千里之行，始于足下”。

## 保持联系

虽然我严重依赖我在制药行业的过去经验来指导 JMP Clinical 中新方法的实现，但我需要您的反馈，以便您从数据中获得所需答案触手可及。特别是，请随时分享您的专业经验。虽然有一些关于识别临床试验中不当行为和质量问题的方法论文献，但我怀疑文献不完整，原因可能是承认此类问题存在的潜在恐惧，或记录经验可能对您的公司构成的感知风险。如果您无法发表某个特定病例研究，请考虑与我们联系。即使是以最一般的术语进行的交谈也可能带来有用的东西。毕竟，JMP Clinical 中提供的每种检测问题数据的新方法都将极大地造福患者和临床试验社区。

请随时在 LinkedIn 上与我联系，在 Twitter 上关注我 (@rczink)，或直接发送电子邮件至 SAS Publishing 的 saspress@sas.com。

## 推荐阅读

- JMP 基础，第二版
- 使用 SAS 实现 CDISC：端到端指南
- 跳入 JMP 脚本
- 使用 JMP 进行统计和数据分析指南，第五版

如需查看 SAS 图书的完整列表，请访问 support.sas.com/bookstore。如果您对所需书名有疑问，请联系 SAS 图书销售代表：

SAS Books
SAS Campus Drive
Cary, NC 27513-2414
电话：1-800-727-3228
传真：1-919-677-8166
电子邮件：sasbook@sas.com
网址：support.sas.com/bookstore




# Index

### Special Characters

- JMP 必备指南，第二版 12
- JMP 统计学入门：使用 JMP 进行统计和数据分析指南，第五版 12
- 深入 JMP 脚本 12
- 下钻 34, 38
- 添加变量下钻 75, 93
- 加载项菜单 109, 112
- 不良事件 (AE) 25, 78, 114
- AE 分布 232
- AE 叙述 26, 70
- 分析注释 218
- 分析菜单 95, 99
- 箭头工具 191

### A

- 操作
  - 默认 48
  - 定义备用 80
  - 为高风险定义 93
- ADaM 8
- 添加命令 111
- 添加注释下钻 59, 67, 217
- 添加 RBM 变量命令 112
- 从 CDI 添加研究 75
- 从文件夹添加研究 14, 75
- 从元数据库添加研究 75
- 添加研究报告 207
- 添加变量

### B

- 条形图 103
- Benjamini, Y. 138
- 组间距离汇总选项卡 190
- Big Class 数据表 11
- Big Class 分布输出 11, 12
- 生日和首字母报告 181, 194, 195

### C

- 病例报告表 (CRFs) 20
- 类别变量 85
- CDI (临床数据集成) 产品 10
- CDISC (临床数据交换标准联合会) 8, 9
- CDISC 格式的数据集 22
- 中心标志变量 83, 84, 86
- 中心值变量 82, 83, 84, 86, 90
- 检查必需变量 12
- 检查风险阈值数据集 84
- 临床数据集成 (CDI) 产品 10
- 临床数据交换标准联合会 (CDISC) 8, 9
- 临床站点内受试者层次聚类 168
- 临床入门菜单 9
- 临床试验 关于 3, 示例 13
- 研究站点内受试者聚类报告 169
- 聚类对话框 95, 99
- Cochran-Mantel-Haenszel (CMH) 行均秩统计量 138
- 颜色聚类 96
- 注释变量 87
- 计算偏差指标 34
- 计算的资格违规
  - 变量 38, 39, 42
- 计算的资格违规变量 53, 54, 87, 100
- 常量发现报告 144, 197
- 联系信息 240
- CONTENTS 过程 203
- 国家注释 219
- 国家级分布选项卡 67, 68
- 国家级风险 66
- 国家级风险指标数据表 42
- 国家级风险指标数据表 67, 68, 92, 109
- 创建受试者筛选器下钻 216
- CRF 录入响应时间指标 34, 67
- CRFs (病例报告表) 20

### D

- 数据筛选器 130, 132, 135, 149, 150, 155, 158, 160, 182, 214, 217, 225, 232, 234
- 数据筛选器报告 237
- 数据集
  - CDISC 格式 22
  - 检查风险阈值 84
  - 默认风险阈值 42, 53, 57, 75, 79, 80, 84, 87, 90, 93, 95, 103, 121
  - 定义风险阈值 21, 48, 53, 75, 80, 83
  - 定义研究风险 87
  - 管理风险阈值 21
  - 风险阈值 24, 67, 76, 87, 88, 90, 93
  - 保存风险阈值 83
  - 研究风险 34, 35, 36, 37, 39, 42, 52, 75, 87
  - 更新研究风险 21, 28, 29, 31, 39, 49, 53, 54, 57, 75, 76, 85, 87, 89, 93, 100, 108
- 数据源
  - 来自其他来源的风险指标 31
- 数据标准
  - 重要性 8
- 数据表
  - Big Class 11
  - 国家级风险指标 42, 67, 68, 92, 109
  - 锁定 225
  - 监视器摘要 122
  - 风险指标 53
  - 站点级风险指标 42, 92, 95, 100, 103, 104, 106, 109, 110, 117, 121
- 默认操作 48
- 默认风险阈值
  - 数据集 42
- 默认风险阈值数据集 53, 57, 75, 79, 80, 84, 87, 90, 93, 95, 103, 121
- 默认风险阈值 44
- 定义风险阈值数据集 21, 48, 53, 75, 80, 83
- 定义研究风险数据集 87
- 人口学分布 225
- 数字偏好 154
- 风险信号方向变量 82, 83, 84, 86, 90
- 退出变量 108
- DISTANCE 过程 169
- 分布详细信息选项卡 225
- 分布对话框 11
- 分布 60
- 域键 200
- 域查看器 220, 221
- 下钻
  - 添加注释 59, 67, 217
  - 添加变量 34, 38, 75, 93
  - 创建受试者筛选器 216
  - 导出空表 34
  - 导出表 34
  - 导入表 34, 35
  - 打开编辑检查 26, 72
  - 报告操作 56, 86
  - 风险指标 54, 56, 60, 64, 67, 95, 96, 100, 106, 107
  - 使用风险指标选择行 56, 59, 68
  - 使用国家选择选择站点 68
  - 在热图中显示行 172, 191
  - 显示受试者 26, 70, 174, 181, 182, 190
  - 子集聚类 174, 191
  - 查看域 221
  - 查看注释 59, 67, 217, 224, 229
  - 访视条形图 139
- 重复记录报告 148, 153
- 重复集
  - 测量 148
- 重复项和键报告 205, 207, 208, 209
- DV (方案偏离) 25
  - 关于 5, 127
  - 数字偏好 154
  - 临床站点收集的测量 144
  - 多变量分析 164
  - 按站点汇总统计量图 161
  - 研究访视 129
  - 时间趋势 157
- 功能菜单 39

### E

- 电子病例报告表 (eCRFs) 2
- 示例
  - 临床试验 13
- 预期随机化 83
- 导出空表下钻 34
- 导出表下钻 34
- 暴露 (EX) 域 25, 76

### F

- 假发现率 (FDR) 138
- 筛选器选项卡 71, 139, 160, 165, 171, 216, 232, 236
- 发现时间趋势报告 157
- 拟合模型平台 124
- 对每行函数 120
- 欺诈检测

### G

- 常规选项卡 71, 236
- GEOCODE 过程 49
- 地理编码站点 49, 51
- 图表生成器 103
- 图表菜单 95
- 绘图
  - 条形图 103
  - 地图 106

### H

- 帮助菜单 12
- 层次聚类
  - 跨临床站点的给药前协变量 185
  - 站点 95
  - 临床站点内受试者 168
- Hochberg, Y. 138

### I

- 导入表
  - 下钻 34, 35
- 未满足纳入/排除标准 (IE) 25
- 个体风险指标 22, 80
- 集成质量风险管理计划 (IQRMP) 20, 48
- 交互式语音应答系统 (IVRS)
  - 日志 31
- 交互式语音应答系统 (IVRS) 日志 31
- 药品技术要求协调国际会议 (ICH) 3, 19

### J

- 刀切法距离 102
- JMP 加载项
  - 创建 108
- JMP Clinical 9
- JMP 脚本
  - 创建 108

### K

- KMeans 选项 99

### L

- 标签变量 85
- 实验室测试结果选项卡 145
- 最后患者最后访视 (LPLV) 状态 7
- 本地数据筛选器 56, 63, 64, 190
- 锁定数据表 225
  - 锁定试验数据库 7
- 放大镜工具 191
- 马哈拉诺比斯距离 100, 166
- 管理风险阈值数据集 21
- 地图地理编码帮助 21, 49
  - 地图 64, 106
  - 测量
    - 在临床站点收集 144
    - 重复集 148
- 缺失数据选项卡 166
- 缺少知情同意 83
- 缺失页面指标 34
- 监视器 37
  - 监视器级别，分析于 120
- 监视器摘要数据表 122
- 马赛克图 132
- 多维标度 99
- 多重性调整 138
- 多变量分析 164
- 多变量和相关性平台 100
- 多变量内点和外点报告 165
- 多变量内点/外点 164

### N

- 名称函数 122
- 国家心脏、肺和血液研究所 128
- 国家外科辅助乳腺和肠道项目 127
- 自然键 202
- NCluster 句柄 96
- 新建脚本图标 109
- 尼卡地平临床试验 13
- 注释，添加/查看 217

### O

- 观察值减去预期随机化 83
- 打开差异报告按钮 210, 214
- 打开重复项和键报告按钮 201
- 打开编辑检查下钻 26, 72
- 输出文件夹 99
- 总体风险指标 56, 59, 60, 64, 67, 68, 89, 100, 104, 106
- 总体风险指标不良事件 90, 96, 99
- 总体风险指标手动输入 43, 90, 102
- 总体风险指标 42, 80, 89
- 逾期查询指标 34

### P

- 偏相关图 99
- 患者欺诈检测
  - 关于 179
  - 跨临床站点的给药前协变量层次聚类 185
  - 首字母和出生日期匹配 180
  - 质量和欺诈 192
- 患者注释 218
- 患者档案 26, 70, 228
- 患者级审查标志 214
- 因不良事件退出百分比变量 110
- 因死亡退出百分比变量 110
- 随机受试者退出百分比 82
- 失访百分比变量 110
- 药物研发 1





- 点图标 162
- 方案偏离 (DV) 25
- 伪代码
- 重要术语（第 76 页）

- 重复项和键 205, 207, 208, 209
- 发现时间趋势 157
- 多元内群点和外群点 165

### Q

- 质量
- 欺诈和 192
- 查询响应时间指标 34, 67

- 周末和假日 129, 132, 133, 135
- 还原聚类 191

### R

- 记录注释 219
- 记录级审查标志 212
- 红色幅度变量 81, 82, 84, 86
- 红色中心百分比变量 80, 81, 82, 84, 86
- 红色建议操作变量 86
- 报告操作下钻 56, 86
- 报告
- 添加研究 207
- 生日和首字母 181, 194, 195
- 研究站点内受试者聚类 169
- 常量发现 144, 197
- 数据过滤器 237
- 重复记录 148, 153

- 审查标志
- 人口学分布 225
- 域查看器 220
- 患者概况 228
- 患者级 214
- 记录级 212
- 使用 220
- 风险
- 国家级 66
- 定义升高的操作 93
- 站点级 53
- 受试者级 70
- 阈值 108
- 风险指标数据表 53
- 风险指标下钻 54, 56, 60, 64, 67, 95, 96, 100, 106, 107
- 风险指标
- 定义 76
- 个体 22
- 总体 42
- 站点级风险 53
- 风险指标国家级风险 66
- 风险指标受试者级风险 70

- 风险阈值 44
- 风险阈值数据集 24, 67, 76, 87, 88, 90, 93
- 风险阈值 80, 108
- 基于风险的监测 (RBM) 3, 19, 79
- 不良事件变量和图表 114
- 监视器级分析 120；创建 JMP 脚本和插件 108
- 定义升高风险的操作 93
- 定义备用风险阈值和操作 80
- 对话框 23
- 站点地理编码 49
- 图形绘制 103
- 菜单 21
- 报告 24
- 报告 75
- 风险指标 22, 53, 76
- 统计分析 95
- 总体风险指标权重 89
- 基于风险的监测 (RBM) 报告 106
- 运行图标 110
- 运行脚本按钮 11

### S

- 严重不良事件 (SAEs) 20

- 保存风险阈值数据集 83
- 散点图矩阵 100
- SDTM (研究数据汇总模型) 8
- SDV (源数据核查) 3, 19
- 使用风险指标选择行下钻 56, 59, 68
- 使用国家选择选择站点下钻 68
- 严重不良事件 (SAEs) 20
- 共享报告按钮 182
- 显示控制面板 104
- 显示域键 224
- 显示丢弃记录 224
- 显示重复项 224
- 在热图中显示重复项下钻 172, 191
- 显示受试者下钻 26, 70, 174, 181, 182, 190
- 信号变量 54
- 站点 39 距离矩阵选项卡 172
- 站点激活日期 34, 37
- 站点注释 220
- 站点级分布选项卡 56, 60
- 站点级风险分布 60
- 地图 64
- 风险指标数据表 53
- 站点级风险指标地图选项卡 52, 64

- 站点级风险指标选项卡 54, 59
- 站点级风险指标数据表 42
- 站点级风险指标数据表 92, 95, 100, 103, 104, 106, 109, 110, 117, 121
- 站点层次聚类 95
- 使用马氏距离识别极端站点 100
- 按站点汇总统计量图 161
- 平滑器 106
- 快照比较 7, 199
- 添加注释 217
- 不良事件分布 232
- 域键 200
- 记录级审查标志 212
- 审查标志 212, 220
- 查看注释 217
- 标准操作程序 (SOPs) 2
- SORTEDBY 元数据 205
- 源数据核查 (SDV) 3, 19
- 指定目标入组 54
- 标准操作程序 (SOPs) 2
- 统计分析站点层次聚类 95

- 研究数据汇总模型 (SDTM) 8
- 研究风险数据集 34, 35, 36, 37, 39, 42
- 研究风险数据集 52, 75, 87
- 研究站点标识符变量 104
- 研究访视
- 研究排期 136
- 周末和假日 129
- 受试者级风险 66
- 子集聚类下钻 174, 191
- 汇总统计量 104, 161
- 代理键 202

### T

- T 平方 102
- 表格选项卡 182, 183, 228
- 受试者间距离摘要 190
- 国家级分布 67, 68
- 分布详情 225
- 过滤器 71, 139, 160, 165, 171, 216, 232, 236
- 常规 71, 236
- 实验室测试结果 145
- 缺失数据 166
- 站点 39 距离矩阵 172
- 站点级分布 56, 60

- 站点级风险指标 54, 59
- 站点级风险指标地图 52, 64
- 表格 182, 183, 228
- 总体征 148
- 与治疗时间趋势 158
- Tabulate 平台 121
- 无变异性测试 144
- 阈值
- 个体风险指标的阈值 80
- 总体风险指标的阈值 80
- 用户添加风险的阈值 87
- 风险 108
- 时间趋势 157
- 研究中的不良事件总数 27
- 总查询数指标 34
- 总体征选项卡 148
- 双向聚类 99

### U

- 更新研究风险数据集 31, 39, 49
- 更新研究风险数据集 21, 28, 29, 53, 54, 57, 75, 76, 85, 87, 89, 93, 100, 108
- 用户添加的风险阈值 87

### V

- V List Box() 119
- 变异性
- 无变异性测试 144
- Variable 变量 85
- 变量
- 类别 85
- 中心标志 83, 84, 86
- 中心值 82, 83, 84, 86, 90
- 注释 87
- 计算的资格违规 38, 39, 42, 53, 54, 87, 100
- 风险信号方向 82, 83, 84, 86, 90
- 退出 108
- 标签 85
- 因不良事件退出百分比 110
- 因死亡退出百分比 110
- 失访百分比 110
- 红色幅度 81, 82, 84, 86
- 红色中心百分比 80, 81, 82, 84, 86
- 红色建议操作 86
- 信号 54
- 研究站点标识符 104
- 变量 85
- 总体风险指标权重 80, 83, 84, 86, 89
- 黄色幅度 81, 82, 84, 85

- 黄色中心百分比 80, 81, 84, 85, 86
- 黄色建议操作变量 86
- 查看域下钻 221
- 查看注释下钻 59, 67, 217, 224, 229
- 访视条形图下钻 139
- 与治疗时间趋势选项卡 158

### W

- Ward 方法 95
- 周末和假日报告 129, 132, 133, 135
- 总体指标权重 42, 43, 44, 89, 90
- 总体风险指标权重变量 80, 83, 84, 86, 89

- WHERE 语句 24, 25, 58, 77

### Y

- 黄色幅度变量 81, 82, 84, 85
- 黄色中心百分比变量 80, 81, 84, 85, 86
- 黄色建议操作变量 86

### Z

- Zink, Richard C. 240

![](img/18ac11667c06ef28be00500e68b70893_266_0.png)

通过 SAS 图书深入了解您的 SAS® 软件。

在通往知识与赋能的旅程中，发现您所需的一切。
