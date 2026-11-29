

## 图 3. SDSSG 架构

![](img/cb34da926220bc9a2225f5ac7bf373c8_302_0.png)

注意：箭头应理解为“...使用...” - 例如，Kernel 正在使用 Model

控件板。此模块有助于使用较新组件定制 SDSSG 系统。应用程序定制模块在其他架构组件之上工作，以对其进行定制。此框架模板组件是用于系统定制的用户交互媒介。框架控件组件在框架模板上创建控件，供用户与系统的定制过程进行交互。组件容器包含所有架构组件的抽象组件和接口。

该架构将决策支持组件与集成组件分离。它支持组件的独立开发和使用、灵活的场景建模、场景操作和集成、不同 DSS 组件之间的灵活映射、DSS 组件的灵活集成，最后是场景分析。预定制和可定制的建模系统分别通过预定义关系和映射组件实现。此映射组件促进模型-数据、模型-求解器和模型-可视化之间的动态通信。此架构类图的更多细节已在 Ahmed 和 Sundaram (2008a) 中描述。

## 5 实现

SDSSG 框架和架构可以使用任何支持基于组件开发的平台来实现。由于面向对象和组件化概念是 SDSSG 框架和架构的核心焦点，C# 被用于实现利用 Microsoft .NET Framework 的 SDSSG 架构。关系数据库管理系统（例如 SQL 2000 Server、Microsoft Access）和可扩展标记语言（XML）也用于构建系统，以管理数据、模型、求解器和场景组件。Ringland (2002) 解释说，商业案例应处于场景规划的中心。因此，SDSSG 框架和架构已在抵押贷款领域的背景下实现。我们实现了基础场景，例如负担能力场景、贷款场景（等额分期、递减分期、仅付息贷款场景）、支付场景等。SDSSG 框架和架构的一个实现可以在 Ahmed 和 Sundaram (2008b) 中看到。场景规划、SDSSG 框架和架构的生命周期方法的普遍性已在其他领域和其他范式中得到证明。

## 6 结论

当前的场景规划和分析系统非常复杂，不够用户友好，并且不支持同时建模和评估多个场景。为了克服这些问题，我们提出了一种场景管理生命周期，以及一种支持该生命周期的场景驱动灵活决策支持系统生成器的框架和架构。生命周期以及框架和架构通过原型的具体实现得到验证。

本研究还引入了场景结构及其开发策略的概念。它将大型复杂场景分解为多个小型可执行场景，并使用分解和重组方法来定义场景结构。所提出的场景管理生命周期方法支持从概念化和理解场景到最终使用场景进行决策的一系列活动。生命周期的关键阶段包括构思生成、场景规划、组织、开发、执行、分析、评估，最后是决策支持。该过程隐藏了场景的外部因素和复杂性，并允许无缝组合决策参数以生成适当的场景。

本研究通过扩展模型驱动决策支持系统，进一步实现了场景驱动决策制定过程。本研究开发了一种通用的场景驱动灵活决策支持系统生成器框架和架构，支持上述场景管理过程。它还支持敏感性分析和目标寻求分析。场景已作为一种新的 DSS 组件引入。

所提出的框架和架构是领域独立、平台独立、基于组件和模块化的。该架构由多个层组成，例如组件池层、数据访问层、决策支持服务层、集成层和用户服务层。每个层执行特定功能，适合将架构实现为 n 层系统。已实现的系统支持定制，以开发半自动化预定制特定 DSS。

## 参考文献

Ahmed, M. D., & Sundaram, D. (2007). 可持续性建模与报告框架. The International Journal of Environmental, Cultural, Economic and Social Sustainability, 3(2), 29–40.

Ahmed, M. D., & Sundaram, D. (2008a). 场景管理系统的设计与实现. In M. Khosrow-Pour (Ed.), Encyclopaedia of Information Science and Technology (2nd ed., Vol. III, pp. D1–10). Hershey, PA: IGI Publishing.

Ahmed, M. D., & Sundaram, D. (2008b). 场景驱动决策支持系统生成器框架. International Journal of Information Technology and Web Engineering, 3(2), 45–62.

Albert, K. J. (1983). 战略管理手册. McGraw-Hill.

AMP. (2001年7月18日). AMP 银行调查 – 新西兰住房可负担性两年来最高. 2001年10月10日检索自 http://www.amp.co.nz

Chermack, T. J. (2002). 场景规划中理论的使命. Futures Research Quarterly, 18(2), 25–28.

Chermack, T. J. (2003). 基于绩效的场景规划评估方法论. Journal of Leadership & Organizational Studies, 10(2), 55. doi:10.1177/107919630301000206

Collier, K., Carey, B., Sautter, D., & Marijani, C. (1999). 评估和选择数据挖掘软件的方法论. In 第32届夏威夷国际系统科学会议论文集.

Drew, A. W. S. (2006). 构建技术远见：使用场景拥抱创新. European Journal of Innovation Management, 9(3), 241. doi:10.1108/14601060610678121

Epstein, J. H. (1998). 场景规划：简介. The Futurist, 32(6), 50–51.

Gachet, A. (2004). 使用 Dicodess 构建模型驱动决策支持系统. Zurich: VDF.

Geoffrion, A. (1987). 结构化建模简介. Management Science, 33(5), 547. doi:10.1287/mnsc.33.5.547

Hevner, A. R., March, S. T., Park, J., & Ram, S. (2004). 信息系统研究中的设计科学. MIS Quarterly, 28(1), 75–105.

Huss, W. R., & Honton, E. J. (1987). 场景规划：你应该使用什么风格？ Long Range Planning, April.

NIC (2004). 绘制全球未来. 国家情报委员会2020项目报告，2004年12月.

Nunamaker, J. F. Jr, Chen, M., & Purdin, T. D. M. (1991). 信息系统研究中的系统开发. Journal of Management Information Systems, 7(3), 89–106.

Power, D. J. (2001). 支持决策者：扩展框架. Informing Science Conference, Poland.

Power, D. J. (2002). 决策支持系统：管理人员的概念与资源. Westport, CT: Quorum Books.

Power, D. J., Sharda, R., & Kulkarni, U. (2007). 面向全球企业的决策支持系统理解. 第9届决策支持系统国际会议 (ICDSS 2007), Kolkata, India.

Ramirez, R. G., Ching, C., & St. Louis, R. D. (1990). 模型-数据和模型-求解器映射：扩展 DSS 框架的基础. IDSS Conference Proceedings, pp. 283–312.

Ringland, G. (1998). 场景规划：面向未来的管理. John Wiley & Sons.

Ringland, G. (2002). 商业中的场景. New York: John Wiley & Sons.

Ritson, N. (1997). 场景规划实践. Management Accounting, 75(11), 24–28.

Schoemaker, P. J. H. (1993). 多场景开发：其概念与行为基础. Strategic Management Journal, 14(3), 193–213. doi:10.1002/smj.4250140304

Schoemaker, P. J. H. (1995). 场景规划：战略思维的工具. Sloan Management Review, 36(2), 25–40.

Schwartz, P. (1991). 长期视角的艺术. Doubleday.

Tucker, K. (1999). 场景规划. Association Management, 51(4), 70–75.

van der Heijden, K. (1996). 场景：战略对话的艺术. Wiley.

Weinstein, B. (2007). 场景规划：当前技术状态. Manager Update. Henley-on-Thames, 18(3), 1.

Wright, A. D. (2000). 场景规划：一种面向策略的持续改进方法. Total Quality Management, 11(4–6), 433–438. doi:10.1080/09544120050007742

