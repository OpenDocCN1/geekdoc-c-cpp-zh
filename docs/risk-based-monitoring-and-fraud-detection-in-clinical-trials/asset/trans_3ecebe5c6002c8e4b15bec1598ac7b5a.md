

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

