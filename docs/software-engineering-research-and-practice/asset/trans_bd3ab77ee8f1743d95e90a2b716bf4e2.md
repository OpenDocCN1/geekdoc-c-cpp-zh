

to self behavior in the sequence diagram are treated by a class called ClassVerbsValidation. Other verbs that signal a return to the control class, like searches and retrieves are identified by class ClassVerbsEntityReturn.

In an effort to achieve simplicity and more user interactivity, we created three special terms that reference sets of words previously registered in LUCSEDTool. Term TABTRANSVERB refers to a set of transitive verbs and term TABINTRANSVERB refers to a set of intransitive verbs. These terms are implemented in LUCSEDTool in the form of tables, with a list of pre-registered verbs that are used to semantically verify sentences used in use case detailing, according to rules presented in Table 2. This verification is done through validating some grammatical rules, for example, some verbs only make sense in the context of a phrase if they are related to an actor. Conversely, other verbs only make sense if they are related to the system.

Nouns included in the LUCSED dictionary are also extremely important. We therefore created the term TABNOUN, representing a list of nouns pre-registered in LUCSEDTool, in order to increase the possible number of sentences users can write in the proposed DSL. The list can easily be edited using the tool, just like pre-existing verbs in the transitive and intransitive tables.

Finally, we have the rules responsible for specification footers.

- KeyScenario := "关键场景 " NUM "; " MethodControlClassID POINT
- PreConditions := "前置条件 " [Text] POINT
- PostConditions := "后置条件 " [Text] POINT
- SpecialRequirements := "特殊需求 " [Text] POINT
- ExtensionPoints := "扩展点 " [Text] POINT

## 4. 结果

在本节中，我们介绍了在不同领域软件（如电子商务、蜂窝通信、采矿、学校管理和医疗软件）上进行的测试中使用 LUCSEDTool 所获得的一些结果。我们收集了几家公司专家开发的文档，其中包含详细的用例及其生成的 UML 图。原始规范需要进行一些更改，以充分满足 LUCSED 语法规则。

此处介绍的测试是在一家在多个城市设有分支机构的医疗公司的软件系统中进行的。作为结果呈现的用例是 CRUDPatient，其主要参与者是办事员。对于此需求，所述参与者拥有插入新客户、编辑现有信息、禁用客户订阅以及搜索现有客户的权限。要访问这些功能，用户必须登录系统，如用例详细说明的前置条件中所述。

以下是用例 CRUDPatient 在 LUCSED 语言中的头部。

![](img/c6b1bfa9df48bd78e0ae00d345623c12_268_0.png)

图 3: 头部 - 用例 CRUDPatient

图 4 显示了用例的 AddPatient 主流程。当基本流中没有任何绕道时，会发生此流程，因为如果有任何绕道，将执行备用流程或异常。主流程描述了

![](img/c6b1bfa9df48bd78e0ae00d345623c12_268_1.png)

图 4: 主流程 - 用例 CRUDPatient

在系统中注册新客户的过程，其中用户选择所需选项，系统显示客户注册屏幕。在将患者数据作为输入后，系统将验证必填字段，直到全部填写完毕。然后，它将检查数据库中的重复记录并通知用户。最后，它将保存记录并向用户发送积极反馈。

如前一节所述，备用流程结构与主流程相似。备用流程 ModifyPatient、DisablePatient 和 ReadPatient 的规范如下所示，如图 5 所示。办事员可以修改、禁用和搜索诊所中注册的患者。

```
Alternate Flow:
O paciente não é cadastrado.
O sistema exibe a mensagem de erro.
...
Disable Patient:
O paciente não é encontrado.
O sistema exibe a mensagem de erro.
...
Disable All:
Não existem pacientes cadastrados.
O sistema exibe a mensagem de erro.
...
```

图 5: 备用流程 - 用例 CRUDPatient

![](img/c6b1bfa9df48bd78e0ae00d345623c12_269_0.png)

图 6: 用例 CRUDPatient 的类图

每个类的名称，以及属性和方法的名称，直接取决于分析师规范片段。图 8 所示的图表指的是备用流程

![](img/c6b1bfa9df48bd78e0ae00d345623c12_269_1.png)

图 7: AddPatient 序列图

DisablePatient。这是一个更简单的图表，表示在公司系统中禁用患者的流程。该流程基本上包括用户向系统提供要禁用的患者身份，系统搜索该数据，检查是否存在任何依赖项，并为每种情况提供适当的反馈。

![](img/c6b1bfa9df48bd78e0ae00d345623c12_269_2.png)

图 8: DisablePatient 序列图

了。请注意，在比较所呈现的规范和图表时，规范和图表中定义的名称是相同的。所呈现的第一个序列图涉及主流程 AddPatient，如图 7 所示。我们可以观察到，此图表包含序列图中的主要特征，例如对自身的调用、返回消息和组合片段。

我们认为 LUCSEDTool 产生的结果是令人满意的，因为它们与专家制作的非常接近。在某些情况下，该工具自动生成的图表比原始文档更丰富，这表明专家创建的图表并不总是包含规范中的所有内容，或者反之亦然。

## 5. 结论

LUCSED DSL 连同 LUCSEDTool 具有有助于标准化软件开发重要阶段（如需求规范和用例建模阶段）的功能。标准化将为整个团队之间清晰、精确的沟通敞开大门，缓解固有的自然语言问题，如歧义、不确定性和复杂性。该工具还能够自动生成用例、类和序列图等软件工件。这些工件可用于自动生成源代码。我们的解决方案提供了额外的好处，例如：提高先前开发工件的可重用性；提高质量和生产力；对流程中每个阶段有更多控制；缓解因缺乏标准而可能产生的多种错误；以及为分析师和用户提供一种共同语言。

使用此类资源的挑战之一是整个团队学习该语言所需的精力，因为每个 DSL 都有可能需要一些培训才能掌握的语法和语义规则。然而，一旦整个团队很好地掌握了所选语言和工具，最初的努力就会得到回报 [5]，[21]。我们还得出结论，在设计 DSL 时，我们必须始终将用户及其需求放在心中，定义简单的语法规则至关重要，应遵循相关需求，并努力实现简洁性和客观性等前提，以提供清晰、自解释的语法，最终实现更平缓的学习曲线和较少被忽略的功能。

我们的测试使我们发现了工具中的一些缺点，这将相应地激发未来的工作，例如改进 DSL 和 LUCSED 功能并加入新功能：改进可用性（“折叠”、“自动补全”、“语法高亮”和“大纲”）；为生成的工件实现版本控制；扩展 DSL 以支持英语以外的其他语言；包含生成其他 UML 图的支持；生成屏幕原型；以及允许用户导入由其他工具生成的规范。

为了改善 UML 用例模型与其相应文本规范集之间的自动一致性，必须从有效识别中创建 UML 图中存在的用例关系的文本表示，这并非一项简单的任务。在 UML 模型和文本描述之间强制执行一致性要求规范具有一定程度的形式性。相反，我们发现，即使考虑到不可避免的学习曲线，正式化用例规范也有许多好处 [14]。

## 致谢

作者承认获得了来自巴西 FAPEMIG、PUCMinas 和 Centro Universitário UNA 的财政支持。

## 参考文献

- [1] C. Alistair, 编写有效的用例. Addison-Wesley, 2001.
- [2] P. Jayason, J. White, B. Wells, "UCase: 一种用于模拟和用例生成的工具", in 软件工程 - 伴随, 2007. ICSE 2007 伴随. 第 29 届国际会议, May 2007, pp. 43–44.
- [3] S. Tiwari 和 A. Gupta, "用例规范研究的系统文献综述," 信息与软件技术, vol. 52, pp. 128 – 138, 2010.
- [4] D. S. Kolovos, N. Matragkas, V. Stantchev 和 M. Milic, "软件工程研讨会 (SEW) 中用例规范的语言, 2011 年第 34 届 IEEE, June 2011, pp. 19–26.
- [5] M. Fowler 和 R. Parsons, DSL: 领域特定语言. Porto Alegre: Bookman, 2012.
- [6] M. G. Georgiadis 和 A. S. Andreou, "形式化和自动化用例驱动开发," 开放软件工程期刊, vol. 6, pp. 21–40, 2012.
- [7] T. Yue, L. C. Briand, 和 Y. Labiche, "促进从用例模型到分析模型的过渡：方法与实验," ACM 软件工程方法学期刊, vol. 22, pp. 1–51, 38:1–38:23, Mar. 2013.
- [8] P. J. Climent, J. M. Cernuda, J. J. Herretero, 和 L. Sánchez, "Haais-dsl: 用于开发家庭自动化和环境智能系统的 DSL", in 第二届嵌入式系统隔离与集成研讨会论文集, ser. IIES ’09. New York, NY, USA: ACM, 2009, pp. 13–18.
- [9] D. Ghosh, DSL 实战. Manning Publications Co., 2010.
- [10] M. Freudenhal, "使用 DSL 开发企业系统", in 第十届语言描述、工具和应用研讨会论文集, ser. LDTA '10. New York, NY, USA: ACM, 2010, pp. 11:1–11:7.
- [11] ASTAH, "Astah Professional," 2015 年 8 月, 访问日期: 2015 年 8 月 10 日. [在线]. 可用: http://astah.net/editions/professional
- [12] L. Li, "将用例转换为序列图," 2011 年第 26 届 IEEE/ACM 自动化软件工程国际会议, 2011, vol. 0, p. 493–500.
- [13] C. Williams, M. Kaplan, T. Kinger, 和 A. M. Paradkar, "迈向工程化、有用的用例," 面向对象技术期刊, vol. 4, no. 6, pp. 45–57, 2005.
- [14] V. Hoffmann, H. Techtel, A. Nylén, 和 A. Walter, "迈向文本用例建模的集成," 面向对象技术期刊, vol. 8, no. 3, pp. 85–100, 2009.
- [15] V. Šimko, P. Hnětynka, 和 T. Bürcsi, "从文本用例到基于组件的应用程序," in 软件工程、人工智能、网络和平行/分布式计算, 2010, ser. 计算智能研究, R. L. Li, M. Ma, W. Du, 和 M. Petridis, 编. Springer Berlin Heidelberg, 2010, vol. 295, pp. 23–37.
- [16] J. S. Thakar 和 A. Gupta, "从用例规范自动生成序列图," in 第 7 届印度软件工程会议论文集, ser. ICSE '14. New York, NY, USA: ACM, 2014, pp. 20:1–20:6.
- [17] S. N. Group, "标准解析器," 2015, 访问日期: 2015 年 8 月 3 日. [在线]. 可用: http://lpnp.sourceforge.net/
- [18] T. Yue, L. C. Briand, 和 Y. Labiche, "Useowm: 用例模型向用例模型的自动转换," ACM 软件工程方法学期刊, vol. 24, no. 3, pp. 13:1–13:52, May 2015.
- [19] W. Heijstek 和 M. Chaudron, "模型驱动开发对软件架构的影响," in 软件工程, 2010 年第 5 届欧洲会议, Sept 2010, pp. 333–341.
- [20] D. Ghosh, "面向初学者的 DSL," 通讯 ACM, vol. 54, no. 7, pp. 44–50, July 2011.
- [21] G. Gupta, "基于语言的软件工程," 计算机编程科学, vol. 37, Part 1, pp. 37 – 40, 2000, 专题刊: 理解软件中的新思想和新兴成果.
- [22] ECLIPSE, "OpenUML," 2015, 访问日期: 2015 年 8 月 2 日. [在线]. 可用: http://eclipse.org/wiki/openuml/index.htm

