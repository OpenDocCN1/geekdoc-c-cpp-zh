# 碳管理网络规划的过程集成方法






![](img/8adab9bc7be9df1b08268a6fdda6ef51_0_0.png)


## 面向碳管理网络规划的过程集成方法





Dominic C. Y. Foo谨将此书献给他的妻子Cecilia，以及他们的女儿Irene、Jessica和Helena。

Raymond R. Tan谨将此书献给他的女儿Denise和Dana。

孩子们不断提醒我们，当前一代必须为我们共同家园的未来居民留下一个更美好的世界。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_6_0.png)

# 前言

尽管世界某些地区存在出于政治动机的气候变化否认论，但现在已形成压倒性的科学共识，即人为温室气体排放正在导致全球变暖。变暖似乎已加速，近年来，我们目睹了不祥纪录的不断刷新，作为气候变化证据的积累。大气中二氧化碳（CO2）浓度目前已超过400 ppm，这是人类历史上未见过的水平，在过去几年中，记录的全球平均气温显著上升。幸运的是，问题的严重性已在公众和决策者中得到认可，例如将气候行动列为联合国可持续发展目标（UN SDG）之一。许多国家也承诺自愿削减排放，最近是通过《巴黎协定》（缔约方大会第21届会议——COP21）。挑战仍然在于如何在碳排放实际发生的地方减少碳排放，例如在发电厂、工业场所、机动车和飞机的废气中，等等。

我们最初于2005年底开发了碳排放点分析（CEPA），作为20世纪70年代开发用于工厂热回收和节能的点分析技术的一种新颖扩展。后者是化学工程的一个子学科，称为过程集成。我们的论文《面向碳约束能源部门规划的点分析方法》最终于2007年初发表在《Energy》期刊上。在这篇开创性著作中，我们展示了如何将点分析概念和方法论应用于在考虑碳排放约束的同时，将能源来源分配给不同需求的问题。我们最初的图形方法在发表后一年左右就引起了爱尔兰和新西兰研究团队的关注。CEPA此后已发展成为点分析和过程集成文献中一个虽小但不断增长的分支。至今，原始论文已被引用200多次（Scopus数据库）；包括我们自己在内的不同研究团队已开发出变体，并将其应用于六大洲不同的问题情境中。除了研究论文，当前的CEPA文献还包括综述论文以及手册和百科全书中的章节。我们最近创造了“碳管理网络”或CMN这一短语，作为通过CEPA或其变体设计的用于管理碳排放的系统的通用术语。本书标志着CEPA作为过程集成子领域成熟的一个自然步骤。

本书是一本混合型书籍，旨在服务于双重目的。我们将前五章编写为教科书式教程，供寻求学习CEPA方法论的初学者使用。讨论的写作水平适合高年级本科生和研究生，以及工程、经济学或物理学等强定量学科的专业人士。只要读者对能源系统和气候变化的物理本质有初步了解，讨论的深度应该是可理解的。我们还提供了CEPA替代方法的描述，以满足读者偏好。原则上，图形技术可以用笔、尺和纸粗略实现，但也包括使用Excel电子表格和专用商业优化软件（如LINGO）。第1章首先介绍碳约束能源规划的一般问题。然后，第2章讨论我们在2007年论文中开发的图形方法，该方法用于确定在给定系统中满足排放削减所需的最少零碳或低碳能源资源量。该章还展示了如何将相同的方法论修改为适用于对除碳足迹以外的可持续性指标感兴趣的情况。第3章接着介绍基于代数的目标定位和自动化目标模型（ATM），它们是基本CEPA方法的变体。尽管在数学上等价，这些扩展可以使用各种软件轻松实现，也可以更容易地修改以处理特定问题。第4章讨论CEPA扩展在CO2捕获和封存（CCS）系统规划中的应用。特别是，规划CCS必须考虑如何补偿发电厂CO2捕获改造导致的产能减少的能量平衡问题，以及在CMN中分配CO2给源和汇的质量平衡问题。第2至4章中CEPA方法的主要概念旨在为系统设定性能目标，遵循传统点分析技术的概念。最后，第5章讨论基于超结构模型的替代方法，该方法允许用户绕过等效的逐步点分析方法。这种替代方法的程序效率是以牺牲透明度为代价的。使用超结构模型重新审视前几章解决的问题，以说明这两种互补方法论的等价性。除了每章的核心内容外，我们还为高级读者提供进一步探索的建议。

本书下半部分是来自不同研究团队的投稿章节的编辑汇编。这些章节为向更高级读者（或许本人有意进行进一步的CEPA研究）介绍当前发展和应用提供了途径。这些章节展示了CEPA如何应用于不同国家的不同问题，每个国家都有其独特特征，并处于特定的经济发展阶段。第6章由Jia、Li和Wang撰写，讨论了CEPA在中国的应用，中国是人口和温室气体排放方面世界上最大的国家。本章还回顾了中国一些有趣的本地CEPA文献，这表明中国学者对规划低碳增长感兴趣。在第7章中，Jain和Bandyopadhyay将CEPA应用于印度的能源规划，印度在许多方面与中国相似，并预计将在



在不久的将来拥有世界上最大的人口。另一方面，Lim 和 Tarun 撰写的第 8 章讨论了阿拉伯联合酋长国（UAE）中 ATM 的使用，这是一个相对较小的国家，但人均碳排放量非常高。此外，由于其干旱气候，UAE 的水和能源问题尤为突出。然后，在第 9 章中，Andiappan、Ng 和 Foo 说明了在马来西亚供应链层面联合使用 CEPA 和超结构模型。这项工作表明，利用农工业系统中丰富的生物质资源作为低碳能源具有潜力。最后，Lee 撰写的第 10 章描述了台湾的碳约束能源规划，台湾是一个工业化但面积小且资源有限的岛屿。与前四章不同，Lee 采用了数学规划方法。虽然这些章节是作为独立贡献撰写的，但读者可以轻松地将书中任何不明确的概念与书前半部分的 CEPA 教程进行交叉参考。电子表格和数学模型等补充文件也可在本书的支持网站（www.crcpress.com/9780815390923）上找到，以方便读者使用（请在书中查找标志）。

本书的十章为任何读者探索 CEPA 和 CMN 提供了一个切入点，这代表了我们对日益严峻的气候变化问题所做的微小科学贡献。

Dominic C. Y. Foo 和 Raymond R. Tan
2020 年 1 月

![](img/8adab9bc7be9df1b08268a6fdda6ef51_14_0.png)

## Taylor & Francis

## 作者

![](img/8adab9bc7be9df1b08268a6fdda6ef51_15_0.png)

Dominic C. Y. Foo 是马来西亚诺丁汉大学的过程设计与集成教授。他是化学工程师学会院士、马来西亚科学院院士、英国工程委员会特许工程师以及马来西亚工程师委员会专业工程师。他的工作涉及资源节约和 CO2 减排的过程集成，已发表 400 多篇作品。Foo 教授是《过程集成与可持续性优化》的联合主编、《过程安全与环境保护》的学科编辑，以及其他多个著名期刊的编委会成员。

环境保护，

![](img/8adab9bc7be9df1b08268a6fdda6ef51_15_1.png)

Raymond R. Tan 是菲律宾德拉萨大学的化学工程教授和大学院士。他也是菲律宾国家科学与技术院院士。他的主要研究领域是过程系统工程和过程集成，已发表 300 多篇作品。Tan 教授获得德拉萨大学的化学工程学士和硕士学位以及机械工程博士学位。他还是《过程集成与可持续性优化》的联合主编、《可持续生产与消费》的学科编辑，以及《清洁技术与环境政策》的编委会成员。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_16_0.png)

# 部分 A

# 碳管理网络的基本方法论

![](img/8adab9bc7be9df1b08268a6fdda6ef51_18_0.png)

# 1

# 全球能源与气候格局

## 1.1 引言

存在强烈的全球科学共识，即来自人类活动的温室气体（GHG）排放，如二氧化碳（CO2）、甲烷（CH4）和一氧化二氮（N2O），正在驱动气候变化（IPCC，2018）。大气中 CO2 的浓度目前已超过 400 ppm，远高于工业化前时期的水平。由于经济和人口趋势，排放水平也在稳步上升。人口增长与生活水平提高相结合，导致因使用化石能源提供电力、工业产品和运输服务而产生的排放增加，而饮食偏好的转变也导致农业部门的温室气体排放增加。照常营业（BAU）的温室气体排放趋势预计将导致地球气候系统出现颠覆性变化，到本世纪末平均大气温度将上升超过 2°C。另一方面，全球温室气体排放足够大幅度削减可以将温度上升限制在相对安全且可控的 1.5°C 水平。然而，由于大气碳和能量平衡的复杂动态，减排的效果也高度依赖于时间。需要在短期和中期实施大幅削减，以便在本世纪中叶左右将净 CO2 排放降至零（IPCC，2018）。然而，即使实现如此大幅度的削减，大气中已有碳库的辐射强迫也将在随后几十年继续导致平均温度上升。

即使平均气温在 1.5°C-2°C 范围内出现看似适度的上升，也可能导致众多潜在的不利风险（IPCC，2018）。例如，由于海水膨胀以及北极和南极极地冰层融化，海平面预计将上升。此类海平面变化可能导致许多人口稠密的低洼沿海城市和社区的人口流离失所。此外，特定地理区域的实际温度变化可能偏离全球平均水平。气候和天气系统的复杂性可能导致显著风险，造成温度偏离居民习惯的历史水平。因此，温度异常可能是正的（例如，热浪）或出人意料地是负的（例如，异常寒冷的条件）。其他风险涉及降水模式的变化，这对依赖降雨来维持农业、家庭用水、发电和其他经济活动的水供应的主要人口中心可能产生重大影响。更暖海域中的热能增加也可能导致极端天气事件频率增加，从而导致更强大的飓风和台风。最后，正反馈回路可能导致全球变暖进一步加速。例如，高度反射的极地冰层融化可能导致暴露的海洋表面反照率（辐射吸收）增加，进一步加速北极附近的升温。

气候变化的潜在风险源于与其他关键可持续性问题的相互作用，例如 Rockström 等人（2009）列出的问题。如前所述，如果季节性降水水平的变化导致干旱，气候紊乱可能导致水资源压力。环境温度的变化也可能导致土地利用模式的转变。例如，完全可以想象，许多国家的整个农业区在未来几十年将因湿度和温度水平的变化而不再适合种植传统的、文化上可接受的作物。在这种情况下，将需要转向替代作物等适应措施。由于此类局部天气变化或沿海淹没，人类社区的大规模迁移可能变得必要。温度变化也可能影响陆地和海洋生态系统的生物多样性。对海洋生物和动物群的影响还会因 CO2 水平升高导致的海洋酸化而加剧。此类损害可能对被认为是安全的行星边界（Rockström et al., 2009）施加更大的压力。表 1.1 列出了拟议的行星边界及其当时的现行值；请注意，在大气 CO2 浓度方面，在他们工作发表后的几年中已经出现了显著增加。

自 20 世纪末以来，国际社会对气候变化一直高度关注。2015 年，联合国气候变化框架公约（UNFCCC）第 21 次缔约方大会（COP 21）促成了《巴黎协定》，该协定旨在通过各方自愿承诺的国家自主贡献（NDC），将平均气温上升限制在远低于 2°C 的高风险水平。该协定代表了相较于 2009 年 COP 15 的哥本哈根协议和 1997 年《京都议定书》的重大进展（Held and Roger, 2018）。然而，重大的地缘政治障碍依然存在，正如美国于 2017 年退出《巴黎协定》所显示的那样。此类决策说明，狭隘的政治利益可能会阻碍全球遏制气候变化的努力，尽管大多数国家对采取行动的必要性存在广泛共识。





### TABLE 1.1
Planetary Boundaries as Proposed by Rockström et al. (2009)

| Earth System Process | Parameters | Proposed Boundary | 2009 Level | Pre-Industrial Level |
| :--- | :--- | :--- | :--- | :--- |
| Climate change | CO2 concentration (ppm) | 350 | 387 | 280 |
| | Change in radiative forcing (W/m²) | 1 | 1.5 | 0 |
| Biodiversity loss | Extinction rate (10⁻⁶/year) | 10 | >100 | 0.1–1 |
| Nitrogen cycle | Net reactive N use by humans (Mt/yr) | 35 | 121 | 0 |
| Phosphorus cycle | Net P flow into sea (Mt/yr) | 11 | 8.5–9.5 | ~1 |
| Stratospheric ozone depletion | Concentration of ozone (Dobson unit) | 276 | 283 | 290 |
| Ocean acidification | Mean saturation state of aragonite in surface seawater | 2.75 | 2.90 | 3.44 |
| Freshwater use | Water consumption (km³/yr) | 4,000 | 2,600 | 415 |
| Land use change | Land cover converted to crop land (%) | 15 | 11.7 | Low |
| Atmospheric aerosol loading | Particulate concentration in the atmosphere | | Not specified | |
| Chemical pollution | Quantity of various pollutants discharged into different compartments | | Not specified | |

In addition to the intent by nations, organizations, and individual persons to shift to climate-friendly behavior, technological enablers are essential. Some key technologies are discussed in the next section.

## 1.2 Technological Decarbonization Solutions

CO2 accounts for a disproportionate share of radiative forcing when compared with other GHGs. Thus, many climate change mitigation measures focus specifically on reduction of CO2 emissions, much of which is the result of the combustion of fossil fuels (coal, petroleum, and natural gas – NG). Measures to reduce carbon intensity of energy systems include the following:

- Shifting to lower-carbon fossil fuels (e.g., from coal to NG)
- Shifting to nuclear energy
- Shifting to renewable energy (e.g., solar, wind, hydroelectric, or biomass)
- Supply-side energy efficiency enhancement
- Demand-side energy conservation and efficiency enhancement
- CO2 capture, utilization, and storage (CCUS)
- CO2 removal (CDR) or negative emissions technologies (NETs)

![](img/8adab9bc7be9df1b08268a6fdda6ef51_22_0.png)

FIGURE 1.1 Technology wedges to reduce global GHG emissions.

The list above is by no means exhaustive, but it represents some of the most important technologies being considered. These techniques, and others not listed, may be deployed at scale as “technology wedges” (Figure 1.1; adapted from Pacala and Socolow, 2004) to contribute incrementally towards a global target for GHG emissions cuts; such an approach is more plausible than the assumption of a single technological solution. Since it has been estimated that deep cuts resulting in net zero emissions will be needed to achieve a climate trajectory of acceptable risk level (IPCC, 2018), it follows that CDR/NETs will be needed on a large scale to remove CO2 from the atmosphere, and thus offset emissions generated elsewhere (Haszeldine et al., 2018). Given the availability of many of these decarbonization technologies at present, or in the near future, decision makers will inevitably need to determine which measures to implement for specific locations and time frames. Such decisions will need to take into account various constraints such as economics, space, pollution levels, and social acceptability, among others. Decision support techniques will thus be essential to ensure that the best technologies are selected for implementation for any given context. The next section introduces one specific family of decision support tools.

## 1.3 Process Integration and Climate Change

Process integration emerged as a branch of chemical engineering in the 1970s to address efficiency concerns in energy-intensive process plants through optimal design of heat recovery system. Interest was driven largely by the global escalation of oil price and energy costs as a result of instability in the Middle East. At the time, alternative approaches based on pinch analysis and mathematical programming were developed as competing schools of thought. Pinch analysis is a two-stage, insight-based approach based on thermodynamic principles. Graphical displays are extensively used to determine system-level energy budgets (known in the process integration literature as targets) and to determine surplus and deficit zones in a given set of process units. Such information can then be used for subsequent design of heat exchanger networks (HENs) that achieve the predetermined targets. On the other hand, mathematical programming relies on representation of system components (e.g. heat exchangers, hot and cold streams, etc) via algebraic equations and inequalities. Once a suitable performance measure, or objective function, is defined, a mathematical programming model can then be solved to optimality through the application of an appropriate algorithm.

Pinch analysis and mathematical programming approaches have their respective advantages and drawbacks. Pinch analysis methods require significant simplifying assumptions prior to use, and they may thus not be well-suited to dealing with detailed nuances of specific cases. On the other hand, they are inherently insight-based and are able to provide effective decision support by clearly indicating to the decision maker not only what the solution is but also why the solution is as it is. By comparison, mathematical programming models can be more readily customized to reflect various unique problem details. They are, however, also less transparent to the user. While a properly coded mathematical programming can, in principle, be relied upon to give a reliable solution, any errors in the model-building process are much harder to detect in the output solution. An important trend that has been observed in the evolution of process integration as an area of research is the increased appreciation of the complementary – rather than competing – roles that pinch analysis and mathematical programming can play as problem-solving strategies (Klemeš and Kravanja, 2013).

While process integration originally focused on heat integration problems for enhancing energy efficiency in process plants (Linnhoff et al., 1982), various extensions of this framework have been proposed. For example, the analogy between heat transfer and mass transfer led to the emergence of mass integration for the efficient use of industrial mass separating agents such as solvents (El-Halwagi and Manousiouthakis, 1989). The diversity of process integration applications is documented in a comprehensive handbook with contributions from many of the field’s most authoritative figures (Klemeš, 2013). A recent review focuses on pinch analysis developments (Klemeš et al., 2018).

Dhole and Linnhoff (1993) first proposed the potential of process integration as a means of reducing emissions of industrial sites. The emissions cuts they describe are the direct result of reduced fuel consumption due to increased heat recovery and improved efficiency. Significantly, their work predated the broader public understanding of climate change that occurred in the late 1990s and early 2000s. In the 21st century, Tan and Foo (2007) proposed process integration as a tool to facilitate decarbonization via the carbon emissions pinch analysis (CEPA) technique. In their seminal work (Tan and Foo, 2007), a graphical pinch CEPA approach was proposed for the optimal matching of energy sources and demands, taking into account carbon intensity constraints. An equivalent linear programming (LP) model was also described. The method was applied to a simplified problem involving allocation of primary energy sources at the level of an entire country. Since its inception, the general CEPA methodology has been extended and adapted to different problem variants and geographical contexts, many of which are described in a review paper (Foo and Tan, 2016). The extension of CEPA to different measures of energy quality, such as land and water footprint, is described in a unified manner in a handbook chapter (Tan and Foo, 2013), while a reader-friendly introductory tutorial is given in an encyclopedia chapter (Tan and Foo, 2007). More recently, Tan and Foo (2018) proposed the term carbon management networks (CMNs) to collectively describe the application of process integration to the problem of climate change mitigation. They discussed briefly about the steady growth of specialist CEPA literature as a branch of process integration.1 International interest in CEPA has been demonstrated by applications in different countries across six continents, including Ireland (Crilly and Zhelev, 2010), the United States of America (Walmsley et al., 2015), Brazil (de Lira Quaresma et al., 2018), Nigeria (Salman et al., 2018), the Baltic States of Estonia, Latvia, and Lithuania (Balezentis et al., 2019), as well as the countries represented in the chapters comprising the second half of this book. An international expert workshop was hosted by International Energy Agency (IEA) in year 2017 to examine the role of process integration and CEPA on GHG mitigation. An international expert workshop was hosted by International Energy Agency (IEA) in year 2017 to examine the role of process integration and CEPA on GHG mitigation. A recent article also examines the potential role of CEPA from a policy development standpoint (Andiappan et al., 2019). The rest of this book is intended to give a more detailed and accessible tutorial treatment of this area of study for the non-specialist reader. There are also five contributed chapters of case studies for China, New Zealand, India, the United Arab Emirates (UAE), Malaysia, and Taiwan, using CEPA and its extensions.

## References

Andiappan, V., Foo, D. C. Y., Tan, R. R. 2019. Process-to-Policy (P2Pol): Using carbon emission pinch analysis (CEPA) tools for policy-making in the energy sector. Clean Technologies and Environmental Policy, 21, 1383–1388.

1 As of end of 2019, the original CEPA paper (Tan and Foo, 2017) has been cited more than 200 times in the Scopus database.





- Baležentis, T., Štreimikienė, D., Melnikienė, R., Zeng, S. 2019. 波罗的海国家电力部门绿色增长前景：基于生态足迹的Pinch分析。资源、保护与回收，142，37–48。

- Crilly, D., Zhelev, T. 2010. 进一步的排放与能源目标：将CO2排放Pinch分析应用于爱尔兰电力生产部门。清洁技术与环境政策，12，177–189。

- Dhole, V.R., Linnhoff, B. 1993. 燃料、热电联产、排放和冷却的总场地目标。计算机与化学工程，17，s101–s109。

- El-Halwagi, M. M., Manousiouthakis, V. (1989). 质量交换网络综合。AIChE期刊，35(8)：1233–1244。

- Foo, D. C. Y., Tan, R. R. 2016. 碳排放和环境足迹问题的过程集成技术综述。过程安全与环境保护，103，291–307。

- Haszeldine, R. S., Flude, S., Johnson, G., Scott, V. 2018. 为实现巴黎协定承诺而采用的负排放技术和碳捕获与封存。皇家学会A辑哲学汇刊：数学、物理与工程科学，376(2119)：20170049。doi:10.1098/rsta.2017.0047。

- Held, D., Roger, C. 2018. 全球气候治理的三次危机：从京都到巴黎。全球政策，9，527–537。

- IEA. 2017. https://iea-industry.org/activities/event/iea-expert-workshop-the-role-of-process-integration-for-greenhouse-gas-mitigation-in-industry/

- IPCC. 2018. 政策制定者摘要。载于 Masson-Delmotte, V., Zhai, P., Pörtner, H.O., Roberts, D., Skea, J., Shukla, P.R., Pirani, A., Moufouma-Okia, W., Péan, C., Pidcock, R., Connors, S., Matthews, J. B. R., Chen, Y., Zhou, X., Gomis, M. I., Lonnoy, E., Maycock, T., Tignor, M., Waterfield, T. (编.), 全球变暖1.5°C。一个关于工业化前水平以上全球变暖1.5°C的影响及相关全球温室气体排放路径的IPCC特别报告，在加强全球应对气候变化威胁、可持续发展和消除贫困努力的背景下。世界气象组织，日内瓦，瑞士。

- Klemes, J.J. (编.) 2013. 过程集成手册。Woodhead Publishing/Elsevier，英国剑桥。

- Klemes, J.J., Kravanja, Z. 2013. 四十年的热集成：Pinch分析（PA）与数学规划（MP）。化学工程当前观点，2，461–474。

- Klemes, J., Varbanov, P. S., Walmsley, T. G., Jia, X. 2018. Pinch方法论（PM）实施的新方向。可再生能源与可持续能源评论，98，439–468。

- Linnhoff, B., Townsend, D. W., Boland, D., Hewitt, G. F., Thomas, B. E. A., Guy, A. R., Marshall, R. H. 1982. 高效能源利用过程集成用户指南。化学工程师学会，英国拉格比。

- de Lima Quaresma, A. C., Francisco, F. S., Pessôa, F. L. P., Queiroz, E. M. 2018. 使用碳源图在巴西电力部门进行碳捕获与削减。能源，159，134–150。

- Pacala, S., Socolow, R. 2004. 稳定楔：利用当前技术解决未来50年的气候问题。科学，305，968–972。

- Rockström, J., Steffen, W., Noone, K., Persson, A., Chapin, F. S., Lambin, E. F., Lenton, T. M., Scheffer, M., Folke, C., Schellnhuber, H. J., Nykvist, B., De Wit, C. A., Hughes, T., Van der Leeuw, S., Rodhe, H., Sörlin, S., Snyder, P. K., Costanza, R., Svein, U., Falkenmark, M., Karlberg, L., Corell, R. W., Fabry, V. J., Hansen, J., Walker, B., Liverman, D., Richardson, K., Crutzen, P., Foley, J. A. 2009. 人类的安全操作空间。自然，461，472–475。

- Tan, R. R., Foo, D. C. Y. 2007. 碳约束能源部门规划的Pinch分析方法。能源，32，1422–1429。

- Tan, R. R., Foo, D. C. Y. 2013. 使用多样质量度量的可持续能源规划Pinch分析。载于：Klemeš, J. J. (编.), 过程集成（PI）手册：最大限度减少能源和水的使用、废物和排放。Elsevier/Woodhead Publishing，英国剑桥，第505–523页。

- Tan, R. R., Foo, D. C. Y. 2017. 可持续能源规划的碳排放Pinch分析。载于：Abraham, M. (编.), 可持续技术百科全书。Elsevier，阿姆斯特丹，第231–237页。

- Tan, R.R., Foo, D. C. Y. (2018). 过程集成与气候变化：从碳排放Pinch分析到碳管理网络。化学工程事务，70：1–6。

- Salman, B., Nomambay, S., Foo, D. C. Y. 2018. 尼日利亚能源部门规划的碳排放Pinch分析（CEPA）。清洁技术与环境政策，21，95–106。

- Walawalkar, M. R. W., Walmsley, T. G., Atkins, M. J. 2015. 到2020年实现加利福尼亚州33%的可再生能源发电。能源，92，260–269。

# 碳排放Pinch分析（CEPA）的图形目标技术

本章概述了一种基于碳排放Pinch分析（CEPA）的重要图形目标工具。该方法与传统Pinch分析应用中的其他图形技术类似，例如能源（Smith, 2016）和质量集成（El-Halwagi, 2017），其中源和需求被绘制为复合曲线，其相对几何方向反映了系统的数量和质量约束。CEPA工具的主要理念是为系统设定性能目标。在此情况下，性能目标对应可再生能源的最小用量和常规化石燃料的过量用量。请注意，可再生能源通常稀缺且相对比化石燃料更昂贵，因此其使用量被最小化。图形方法还提供直观吸引人的可视化表示，这对于为决策支持和结果沟通提供关键见解很有用。

## 2.1 图形工具 – 能源规划Pinch图（EPPD）

此处概述了一种称为能源规划Pinch图（EPPD）的重要图形技术。EPPD依赖于碳足迹遵循线性混合规则的事实——即，多个独立能源混合物的碳足迹仅仅是这些单独来源足迹的总和。从这一原则出发，还可得出能源混合物的碳强度是能源混合物各组分强度的加权平均。此外，很明显，碳足迹的较低数值表明质量更好。这些特性使得Pinch分析可以应用于能源规划问题。

绘制EPPD的程序概述如下：

- i. 所有能源需求和源分别按碳强度升序排列。
- ii. 能源需求按碳强度升序在CO2负荷与能源图中绘制，形成需求复合曲线。
- iii. 能源源按碳强度升序在CO2负荷与能源图中绘制，形成源复合曲线。
- iv. 需求和源复合曲线在同一CO2负荷与能源图中叠加，形成EPPD。
- v. 在源复合曲线完全位于需求复合曲线下方和右侧，且前者的水平跨度足以覆盖总能源需求的情况下，初始解立即可行。
- vi. 对于源复合曲线穿越到需求复合曲线左侧或上方的情况，EPPD不可行。为获得可行的EPPD，需要使用额外的碳中和或低碳能源资源。所需量在程序应用过程中确定。对于可用碳中和资源（即碳强度，C_GT = 0）的情况，源复合曲线应水平向右移动。另一方面，当使用低碳能源资源时，源复合曲线应沿其斜率对应其碳强度的轨迹移动。对于两种情况，源复合曲线被移动，直到它完全位于需求复合曲线的右侧和下方，并在Pinch处与后者接触。

将使用两个示例来阐明图形目标工具。

### 示例2.1 示例性示例的图形目标技术（Tan and Foo, 2017）

使用Tan and Foo (2017)中的示例性示例来说明EPPD的绘制。本示例的数据如表2.1所示。表格显示两个能源需求，每个需求都有其能源需求量和CO2排放限值。后者可除以能源需求量以确定需求的相应碳强度。另一方面，可用的两个能源源，其

表2.1 示例2.1的数据：(a) 能源需求和 (b) 能源源（Tan and Foo, 2017）

| (a) 需求 j | 能源, F_D,j (TWh/y) | 碳强度, C_D,j (Mt/TWh) | CO2排放, E_D,j (Mt/y) |
| :--- | :--- | :--- | :--- |
| D1 | 200 | 0.25 | 50 |
| D2 | 100 | 1.00 | 100 |

| (b) 源 i | 能源, F_S,i (TWh/y) | 碳强度, C_S,i (Mt/TWh) | CO2排放, E_S,i (Mt/y) |
| :--- | :--- | :--- | :--- |
| S1 | 200 | 0.5 | 100 |
| S2 | 150 | 1.5 | 225 |





可用性和碳强度。能量与碳强度的乘积决定了各能源的 CO2 排放量。当能源不足以使用时，应使用碳中和能源（即 C_RE = 0）。请注意，表 2.1 中给出的能源需求和来源已按碳强度升序排列。因此，我们直接进行前一节概述的 EPDD 程序中的步骤 ii 和 iii，分别生成需求和来源复合曲线（见图 2.1）。需求复合曲线（图 2.1a）显示，两个地区的总能源需求为 300 TWh/y，总排放限值为 150 Mt/y CO2。另一方面，来源复合曲线表明，两个可用来源的

![](img/8adab9bc7be9df1b08268a6fdda6ef51_29_0.png)

![](img/8adab9bc7be9df1b08268a6fdda6ef51_29_1.png)

图 2.1 (a) 需求复合曲线和 (b) 来源复合曲线的绘制（Tan 和 Foo，2017）。

总能量为 350 TWh/y，总排放量为 325 Mt/y。通过目测，能量（50 = 350-300 TWh/y）和 CO2 排放量（175 = 325-150 Mt/y）均存在盈余。

接下来，通过在同一图表上叠加需求和来源复合曲线（步骤 iv）构建 EPDD，如图 2.2 所示。然而，图示表明来源复合曲线位于需求复合曲线的左上方，这意味着 EPDD 不可行。特别是，两个能源需求的总 CO2 排放限值为 150 Mt/y；然而，如果仅从这两个来源获取能源，排放量将达到 250 Mt/y 的 CO2。因此，需要补充零碳或碳中和能源，以确保不超过排放限值。

然后遵循 EPDD 构建的步骤 3。将来源复合曲线水平向右移动，直到它完全位于需求复合曲线的下方和右侧，并在 pinch 点处刚好与后者接触。这得出了可行的 EPDD（图 2.3）。对于后者，左侧的水平间隙表示需要添加到系统中的碳中和能源资源（$F_{RE}$）的最小量，即 100 TWh/y。这种碳中和能源资源可以由与化石能源相比碳足迹可忽略的技术组成，例如可再生能源或核能。另一方面，EPDD 右侧的开口表示无法利用的多余能量（$F_{EX}$），即 150 TWh/y（= 450-300 TWh/y）。如果要满足 CO2 排放限值。请注意，来源复合曲线中对应 S2 的整个段落超出了需求复合曲线的水平跨度，表明其中没有任何部分可以在系统中使用。还可以看出，D1 位于 pinch 点下方，而 D2 位于其上方。这些位置相对于 pinch 点的意义将在本章后面的一个节中讨论。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_30_0.png)

图 2.2 示例 2.1 的不可行 EPDD（Tan 和 Foo，2017）。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_31_0.png)

图 2.3 示例 2.1 的可行 EPDD（Tan 和 Foo，2017）。

### 示例 2.2 经典示例的图形目标技术（Tan 和 Foo，2007）

在 Tan 和 Foo (2007) 的这个经典示例中，三个需求需要能源资源。可利用三种化石燃料来满足需求，并辅以碳中和（即 C_RE = 0）和低碳能源资源（即 C_RE = 16.5 t/TJ）。本示例的数据汇总于表 2.2。

按照 EPDD 程序的步骤 i–iv，在图 2.4 中生成了不可行的 EPDD，其中来源复合曲线位于需求复合曲线的左上方。

### 表 2.2 示例 2.2 的数据：(a) 能源需求和 (b) 能源来源（Tan 和 Foo，2007）

| (a) 需求 j | 能量，F_Dj (TJ) | 碳强度，C_Dj (t/TJ) | CO2 排放量，E_Dj (t) |
|---|---|---|---|
| D1 | 1,000,000 | 20 | 20,000,000 |
| D2 | 400,000 | 50 | 20,000,000 |
| D3 | 600,000 | 100 | 60,000,000 |

| (b) 来源 i | 能量，F_Si (TJ) | 碳强度，C_Si (t/TJ) | CO2 排放量，E_Si (t) |
|---|---|---|---|
| S1 | 200,000 | 55 | 11,000,000 |
| S2 | 800,000 | 75 | 60,000,000 |
| S3 | 600,000 | 105 | 63,000,000 |

![](img/8adab9bc7be9df1b08268a6fdda6ef51_32_0.png)

图 2.4 示例 2.2 的不可行 EPDD（Tan 和 Foo，2007）。

与前一个示例一样，当使用碳中和资源时，来源复合曲线水平向右移动，直到它完全位于需求复合曲线的右下方（步骤 v）。这得出了可行的 EPDD，如图 2.5 所示。EPDD 左侧的开口表明，为了使所有区域的排放量低于 CO2 排放限值，总共需要 813,000 TJ 的碳中和能源（$F_{RE}$）。另一方面，EPDD 右侧的开口显示，如果要满足 CO2 排放限值，则不应利用 413,000 TJ 的多余能量（$F_{EX}$）。未使用的能源来源是可用选项中碳强度最高的一种，即煤。另一方面，当使用低碳资源时，EPDD 中会添加一个轨迹，其斜率对应其碳强度（$C_{RE}$ = 16.5 t/TJ）。在典型的 CEPA 问题中，这种碳强度将低于其他能源的碳强度，因此轨迹呈浅坡形式，来源复合曲线可以沿其对角线移动。因此，来源复合曲线沿此轨迹向右移动，直到它完全位于需求复合曲线的右下方（步骤 v）。得出的可行 EPDD 如图 2.6 所示。对于此情况，低碳能源（$F_{RE}$）确定为 1,040,000 TJ，而 640,000 TJ（= 2,640,000–2,000,000 TJ）的多余能源未被利用（$F_{EX}$）。与先前所示的使用碳中和能源所需的量相比，这两个数量都显著更大。可以看出，D1 和 D2 分别是碳中和和低碳能源资源的 pinch 点，位于 pinch 点下方，而 D3 位于 pinch 点上方。它们相对于 pinch 的位置的意义将在下一节中讨论。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_33_0.png)

图 2.5 带有碳中和资源的示例 2.2 的可行 EPDD（Tan 和 Foo，2007）。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_33_1.png)

图 2.6 带有低碳资源的示例 2.2 的可行 EPDD（Lee 等人，2009）。

## 2.2 Pinch 点的意义

CEPA 中 pinch 点的意义类似于 pinch 在其他过程集成应用（例如，能源（Smith，2016）和质量集成（El-Halwagi，2017））中的作用。pinch 点将系统划分为 pinch 下方和 pinch 上方区域（不要与可能由需求复合曲线段表示的地理区域混淆）。pinch 点将整体问题分解为两个可单独分析的子问题。事实上，在最优解中，能源分配必须遵循所谓的“pinch 分析金律”，该金律禁止在 pinch 点之间从一个区域向另一个区域转移能源。

在 pinch 点下方，需求的 CO2 限值被精确满足，没有任何自由度。只有唯一一种方法可以分配 pinch 下方的能源来源（包括碳中和和低碳资源），以确保满足每个需求的排放限值。多余自由度的缺乏可以通过两条从同一点（即 EPDD 的原点）发出、分离，然后在 pinch 点处再次汇聚的复合曲线来可视化。这种几何形状意味着来源的总能量和总 CO2 排放量与需求的总能量和总排放量完全匹配。

在 pinch 点上方，可以看出两条复合曲线通常分离而不再相遇。必须确保来源复合曲线向右延伸足够远，以覆盖需求复合曲线所代表的能源需求。超出需求复合曲线的任何部分都表示未被利用的盈余部分。然而，pinch 上方区域的一个重要特征是多余自由度的可用性，由复合曲线之间的垂直间隙表示，这可以允许仍满足不同（Tan 和 Foo，2007）排放限值的替代分配方案。

取决于复合曲线的形状，也可能出现特殊条件。例如，系统中可能存在两个或多个 pinch 点。在这种情况下，上述讨论的条件可以推广。跨 pinch 转移仍然被禁止，所有由 pinch 点分隔的区域可以相互独立地分析和求解。此外，所有位于 pinch 点之间的区域都有零自由度，就像一般情况下的 pinch 下方区域一样。在两个 pinch 点之间的任何区域中，分配能源来源给需求只有唯一方法。

如果来源复合曲线的水平跨度特别短，则可能需要将其进一步向右移动，超过形成 pinch 的点，以确保满足能量平衡条件。这种



这种情况被称为阈值问题，整个系统表现为单个低于 pinch 区域。

## 2.3 其他环境足迹的扩展

CEPA 的原则可以扩展到符合本章前面定义的线性混合假设的其他可持续性措施。不同的应用和案例研究在一本图书章节中讨论（Tan 和 Foo，2013）。

水足迹是产品在其整个生命周期内相关的累积水需求。能源系统具有水足迹，可能与可持续能源规划相关，因为供水中断（例如，干旱）可能会影响能源供应。这种联系导致了水-能源关联概念的产生。例如，热电厂（包括燃烧化石燃料、核燃料和生物质的电厂）需要大量水用于蒸汽产生和冷却。即使是可再生能源系统也可能具有显著的水足迹。例如，水电中的蒸发损失，以及生物能源系统中能源作物种植的水需求。水足迹还表明能源系统对水资源短缺或干旱的潜在脆弱性。

土地足迹是能源系统占用的土地面积的度量。这在人口稠密的地区或国家可能至关重要，因为在这些地方土地对农业、工业和住宅用途也必不可少。能源系统产生的土地足迹示例包括太阳能农场和生物质种植园的土地需求，以及大型水电站上游淹没的土地面积。

这里考虑了一个与能源规划相关的示例。

### 示例 2.3 水足迹示例的图形目标定位技术

本示例考虑了一个包含两个区域 D1 和 D2 的岛屿的假设情况。每个区域都有已知的能源需求和水足迹限制，后者基于该地区的平均降雨量。该岛预计拥有 30 TWh/y 的水电潜力（S2）。因此，需要来自燃煤电厂（S1）的额外发电能力。后者容量需要最小化，以保持温室气体（GHG）排放最低。需求和来源的数据如表 2.3 所示。

表 2.3 示例 2.3 的数据：(a) 能源需求和 (b) 能源来源

| (a) 需求 | 能源，$F_{D,i}$ (TWh/y) | 水足迹强度，$W_{D,i}$ (Mt/TWh) | 水足迹限制，$E_{D,i}$ (Mty) |
| :--- | :--- | :--- | :--- |
| D1 | 20 | 100 | 2,000 |
| D2 | 15 | 367 | 5,505 |

| (b) 来源 $i$ | 能源，$F_{S,i}$ (TWh/y) | 水足迹强度，$W_{S,i}$ (Mt/TWh) | 水足迹限制，$E_{S,i}$ (Mty) |
| :--- | :--- | :--- | :--- |
| S1 | 待定 | 4 | 待定 |
| S2 | 30 | 245 | 7,350 |

水足迹也符合本章前面提到的线性混合规则。因此，可以使用水足迹强度作为质量指标来应用 EPDD 程序。应用与示例 2.2 相同的程序，可以生成如图 2.7 所示的复合曲线。最初假设不规划任何煤炭基础产能。生成的 EPDD 显示，需求复合曲线和来源复合曲线位于需求复合曲线的左侧，如图 2.7 所示。这意味着必须建设燃煤电厂来满足能源缺口，同时不超过各地区的水资源。因此，沿着轨迹（斜率对应水强度为 4 Mt/TWh）将来源复合曲线向右移动，直到找到可行且最佳的方向，如图 2.8 所示。可以看出，所需的最低燃煤发电量为 12 TWh/y。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_36_0.png)

图 2.7
示例 2.3 的不可行 EPDD。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_37_0.png)

图 2.8 具有低水足迹资源的示例 2.3 的可行 EPDD。

还可以看出，来自燃煤电厂的这种容量低于 pinch 点。遵循 pinch 分析的黄金法则，这意味着所有这些容量都将安装在第一个区域（D1），以及 8 TWh/y（= 20–12 TWh/y）的水电（S2）。因此，使用燃煤电厂对该地区相对有限的水资源造成的压力较小。相比之下，第二个区域（D2）的全部 15 TWh/y 需求可以仅通过水电（S2）来满足。还可以看出，这种最优分配并未使用岛屿的全部水电潜力，而是留下了可用于未来扩展的盈余。后者确定为 7 TWh/y（$F_{ex}$），如图 2.8 所示。

## 延伸阅读

Bandyopadhyay (2006) 开发的来源复合曲线等替代图形 pinch 分析方法也可以轻松适应 CEPA 及相关问题。Bandyopadhyay (2015) 讨论了 EPDD 与替代方法之间的等效性。要全面讨论不同基于足迹的可持续性指标，读者可参考 Čuček et al. (2012) 的综述论文。读者还可参考 Jia et al. (2016) 和 Patole et al. (2017) 的著作，了解多维 CEPA。

## 参考文献

- Bandyopadhyay, S. 2006. 用于废物减少的来源复合曲线。化学工程期刊，25(2)，99–110.
- Bandyopadhyay, S. 2015. Pinch 分析的数学基础。化学工程事务，45，1753–1758.
- Čuček, L., Klemeš, J. J., Kravanja, Z. 2012. 用于监测可持续性影响的足迹分析工具综述。清洁生产期刊，34(1)，9–20.
- El-Halwagi, M. M. 2017 通过过程集成进行可持续设计，第 2 版。Elsevier，阿姆斯特丹.
- Jia, X., Li, Z., Wang, F., Foo, D. C. Y., Tan, R. R. 2016. 中国电力部门多维 pinch 分析。清洁生产期刊，112，2756–2771.
- Lee, S. C., Ng, D. K. S., Foo, D. C. Y., Tan, R. R. 2009. 碳约束能源部门规划的扩展 pinch 目标定位技术。应用能源，86(1)，60–67.
- Patole, M., Bandyopadhyay, S., Foo, D. C. Y., Tan, R. R. 2017. 使用多指标 pinch 分析进行能源部门规划。清洁技术与环境政策，19，967–975.
- Smith, R. 2016 化学工艺：设计与集成，第 2 版。John Wiley，西苏塞克斯.
- Tan, R. R., Foo, D. C. Y. 2007. 碳约束能源部门规划的 pinch 分析方法。能源，32(8)，1422–1429.
- Tan, R. R., Foo, D. C. Y. 2013. 使用多样化质量措施进行可持续能源规划的 pinch 分析。载于 Klemeš, J. (Ed.), 过程集成（PI）手册：最大限度地减少能源和水的使用、废物和排放。Elsevier/Woodhead Publishing，英国剑桥，第 505–523 页.
- Tan, R. R., Foo, D. C. Y. 2017. 带有足迹约束的能源部门规划。载于 Abraham, M. A. (Ed.), 可持续技术百科全书。Elsevier，阿姆斯特丹，第 231–237 页.

# 3 碳排放 pinch 分析（CEPA）的代数和自动化目标定位技术

第 2 章的图形目标定位技术为用户提供了一个良好的可视化工具，因为它提供了直观吸引人的可视化表示，这对于提供洞察力以及沟通结果很有用。然而，所有图形技术都存在不准确和繁琐等局限性。本章概述了几种其他基于 pinch 的目标定位技术，可用于补充第 2 章的图形技术。首先介绍了代数目标定位工具；与图形工具相比，它显示出更高的准确性。代数目标定位工具可以扩展为 _自动化目标模型_（ATM），这是一种可以通过电子表格和商业优化软件实现的优化框架。ATM 允许确定最小能量和成本解决方案。

## 3.1 代数目标定位技术

表 3.1 显示了代数目标定位技术的基本结构。执行分析的单独步骤如下（Foo et al., 2008）：

- i. 在第 1 列中，所有能源需求和来源的碳强度（$C_i$）按升序排列。在最后一级 $n$ 处添加一个任意大值以便于计算。然后在第 2 列中计算相邻强度级别之间的差值（$\Delta C_i$）。
- ii. 在第 3 列和第 4 列中，能源需求和来源被求和并定位于各自的级别。
- iii. 在第 5 列中，每个级别 $k$ 的 _净能量_（$F_{Net,k}$）由该能源需求的总能源来源之间的差值确定，如方程 3.1 所示。

```
$$F_{Net,k} = \sum_i F_{S,i} - \sum_j F_{D,j} \quad \forall k$$ (3.1)
```





| $C_k$ | $\Delta C_k$ | $\Sigma_k F_{D,j}$ | $\Sigma_k F_{S,i}$ | $F_{Net,k}$ | $\text{Cum. } F_{Net,k}$ | $\Delta E_k$ | $\text{Cum. } \Delta E_k$ | $F_{\text{RE},k}$ |
|---|---|---|---|---|---|---|---|---|
| $C_1$ | $\Delta C_1$ | $\Sigma_1 F_{D,j}$ | $\Sigma_1 F_{S,i}$ | $F_{Net,1}$ | | $\downarrow$ | $\text{Cum. } \Delta E_1 = 0$ | $F_{\text{RE},1} = 0$ |
| $C_2$ | $\Delta C_2$ | $\Sigma_2 F_{D,j}$ | $\Sigma_2 F_{S,i}$ | $F_{Net,2}$ | $\text{Cum. } F_{Net,1}$ | $\Delta E_2$ | $\text{Cum. } \Delta E_2$ | $F_{\text{RE},2}$ |
| $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ |
| $C_{k-1}$ | $\Delta C_{k-1}$ | $\Sigma_{k-1} F_{D,j}$ | $\Sigma_{k-1} F_{S,i}$ | $F_{Net,k-1}$ | $\text{Cum. } F_{Net,k-1}$ | $\Delta E_{k-1}$ | $\text{Cum. } \Delta E_{k-1}$ | $F_{\text{RE},k-1}$ |
| $C_k$ | | | | $F_{Net,k} (= F_{EX})$ | | $\text{Cum. } \Delta E_k$ | | $F_{\text{RE},k}$ |

- 在第 6 列中，净能量与下一级的能量相加，以获得间隔 $k$ 处的*累积能量*（$\text{Cum. } F_{Net,k}$），从而形成能量级联。该列的最后一项表示系统的*剩余能量*（$F_{\text{EX}}$）。

- 在第 7 列中，计算每个间隔 $k$ 的排放负荷（$\Delta E_k$）；后者由累积能量与两个相邻强度水平的乘积给出，遵循公式 3.2。

\(\Delta E_k = \text{Cum. } F_{Net,k} (C_{k-1} - C_k) \quad \forall k\) (3.2)

- 在第 8 列中，计算水平 $k$ 的累积排放负荷（$\text{Cum. } \Delta E_k$），遵循公式 3.3。这形成了*排放负荷级联*。对于可行的负荷级联，该列中不应出现负的 $\text{Cum. } \Delta E_k$ 值。换句话说，$\text{Cum. } \Delta E_k$ 值只能取正值或零；后者表示瓶颈点。$^1$

\(\text{Cum. } \Delta E_k = \begin{cases} 0 & k=1 \\ \Delta E_{k-1} + \text{Cum. } \Delta E_{k-1} & k \ge 2 \end{cases}\) (3.3)

当观察到 $\text{Cum. } \Delta E_k$ 为负值时，转至步骤 vii 和 viii，否则转至步骤 ix。

- 当在第 8 列中观察到负的 $\text{Cum. } \Delta E_k$ 值时，排放负荷级联被视为不可行。因此，应在第 6 列的第一项添加碳中和或低碳（可再生）能源。为确定每个水平 $k$ 所需的可再生能源量（$F_{\text{RE},k}$），应使用公式 3.4。原则上，每个水平 $k$ 所需的可再生能源量通过将第 8 列中的 Cum. $\Delta E_k$ 值除以强度水平 $k$ 与可再生能源强度之间的差值来确定；计算结果汇总在第 9 列。

$F_{RE, k} = \begin{cases} 0 & k=1 \\ \frac{\text{Cum. } \Delta E_k}{C_k - C_{RE}} & k \ge 2 \end{cases}$ (3.4)

- 第 9 列中最小值（即最大赤字值）的绝对值被视为系统的可再生能源目标（$F_{RE}$），遵循公式 3.5。该量的可再生能源将用于第 6 列中能量级联的第一项。重复步骤 iv–vi 以构建*可行负荷级联*。

$F_{RE} = | \min_k F_{RE, k} |$ (3.5)

- 对于观察到 $F_{EX}$ 为负值的情况，能量级联是*不可行*的。需要向系统中添加额外能量（以可再生能源形式）以恢复可行性。应添加的可再生能源量（$F_{RE}$）为 $F_{EX}$ 的绝对值，遵循公式 3.6。能量级联使用该可再生能源目标（$F_{RE}$）重新构建，该目标位于第一项。

$F_{RE} = | F_{EX} |$ (3.6)

整体流程在图 3.1 的流程图中进行了总结。

### 示例 3.1 代数目标技术用于示例性案例（Tan 和 Foo，2017）

重新审视示例 2.1 以演示代数目标技术。示例数据见表 2.1。遵循步骤 i–ii，根据各自的碳强度水平定位能源需求和来源；后者已按升序排列，并在最后一级添加了一个任意大值（$C_k = 10$）。随后遵循步骤 iii，计算每个水平 $k$ 的净能量（$F_{net, k}$）。在步骤 iv 中，根据各区间的累积能量值构建能量级联。能量级联的最后一项表明系统具有 50 TWh/y 的剩余能量。

接下来，我们计算每个间隔 $k$ 的排放负荷（步骤 v），然后构建排放负荷级联（步骤 vi）。如表 3.2(a) 所示，排放负荷级联的前三项观察到具有负值，即不可行的负荷级联。然后我们转至步骤 vii 和 viii 以确定可再生能源目标（$F_{RE}$），该目标后来对应于强度水平 0.5 Mt/TWh 处识别的最大赤字值，即 100 TWh/y。然后重复步骤 iv–vi

![](img/8adab9bc7be9df1b08268a6fdda6ef51_42_0.png)

FIGURE 3.1 代数目标程序流程图。

以构建可行负荷级联，如表 3.2(b) 所示。后者还显示，剩余能量（$F_{EX}$）从第 5 列的最后一项识别出来，即 150 TWh/y。可再生能源和剩余能源目标均与第 2 章中使用图形技术（即能源规划 pinch 图 – EPDD）（见图 2.3）所得结果一致。表 3.2(b) 还显示，瓶颈（$P_{PIN}$）位于强度水平 0.5 Mt/TWh 处，在那里发现零累积排放负荷。

### 示例 3.2 经典案例的电子表格代数目标技术（Tan 和 Foo，2007）

代数目标技术可方便地在电子表格工具中实现。图 3.2 显示了在 Microsoft Excel 中此类实现的快照，用于 Tan 和 Foo (2007) 的经典示例。示例数据见表 2.2。在此情况下，假设使用碳中和能源资源，即无碳强度（$C_{RE} = 0$）。如图 3.2 所示，目标技术的步骤 i–iii 在电子表格的第 1–5 列中执行。电子表格的第 6–9 列显示不可行的级联（步骤 iv–vi），因为排放负荷级联中观察到负值。因此，遵循步骤 vii–viii 以确定系统的最小可再生能源目标，如图 3.2 中电子表格的第 10–12 列所实现。最小可再生能源和最小剩余能源目标分别确定为 813,333 和 413,333 TJ，分别位于第 10 列的第一项和最后一项（图 3.2）。

| $C_k$ (Mt/TWh) | $\Delta C_k$ (Mt/TWh) | $\Sigma F_{D,j}$ (TWh/y) | $\Sigma F_{S,i}$ (TWh/y) | $F_{Net,k}$ (TWh/y) | Cum. $F_{S,0,k}$ (TWh/y) | $\Delta E_k$ (Mt/y) | Cum. $\Delta E_k$ (Mt/y) | $F_{RE,k}$ (TWh/y) |
|---|---|---|---|---|---|---|---|---|
| (a) | | | | | | | | |
| 0 | | | | | 0 | | | |
| 0.25 | 0.25 | | | | 0 | | | |
| 0.25 | 0.25 | 200 | | -200 | -200 | -50 | | |
| 0.50 | 0.50 | | 200 | 200 | | | -50 | -100 |
| 1.00 | 0.50 | 100 | | -100 | 0 | 0 | -50 | -50 |
| 1.50 | 0.50 | | 150 | 150 | -100 | -50 | -100 | -66.7 |
| 10.00 | 8.50 | | | | 50 ($F_{EX}$) | 425 | 325 | 32.5 |

| $C_k$ (Mt/TWh) | $\Delta C_k$ (Mt/TWh) | $\Sigma F_{D,j}$ (TWh/y) | $\Sigma F_{S,i}$ (TWh/y) | $F_{Net,k}$ (TWh/y) | Cum. $F_{S,0,k}$ (TWh/y) | $\Delta E_k$ (Mt/y) | Cum. $\Delta E_k$ (Mt/y) | $F_{RE,k}$ (TWh/y) |
|---|---|---|---|---|---|---|---|---|
| (b) | | | | | | | | |
| 0 | | | | | 100 ($F_{RB}$) | | | |
| 0.25 | 0.25 | 200 | | -200 | 100 | | 25 | |
| 0.50 ($C_{P,0}$) | 0.50 | | 200 | 200 | -100 | -25 | | 0 |
| 1.00 | 0.50 | 100 | | -100 | 100 | 50 | | 50 |
| 1.50 | 0.50 | | 150 | 150 | 0 | 0 | | 50 |
| 10.00 | 8.50 | | | | 150 ($F_{EX}$) | 1,275 | | 1,325 |

| $C_T$ (T/2) | $\Delta C$ (T/2) | $\Sigma F_P$ (T/2) | $\Sigma F_P$ (T/2) | $\Sigma F_P$ (T/2) | $F_{min}$ (T/2) | 不可调级联 $C_{in} - F_{min}$ (T) | $\Delta C$ (t) | $C_{in} - \Delta C$ (t) | $F_{min}$ (T/2) | 可调级联 $C_{in} - F_{min}$ (T) | $\Delta C$ (t) | $C_{in} - \Delta C$ (t) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 20 | | | 0 | 0 | 0 | 0 | 0 | 813,333 | | 最小可再生能源目标 | |
| 20 | 30 | 1,000,000 | -1,000,000 | 0 | 0 | 30,900,000 | 0 | 0 | 813,333 | 1626,668 | 15,364,667 | |
| 30 | 30 | 400,000 | -400,000 | -1,400,000 | -1,400,000 | -30,000,000 | -400,000 | -400,000 | -146,667 | -2,913,333 | 10,644,667 | |
| 35 | 5 | | 200,000 | 200,000 | -1,200,000 | -1,200,000 | -17,000,000 | -475,777 | -346,667 | -1,933,333 | 7,731,333 | |
| 75 | 20 | | 800,000 | 800,000 | -1,200,000 | -1,400,000 | -41,000,000 | -813,333 | -346,667 | -1,733,333 | 6,000 | |
| 100 | 25 | | | -400,000 | -400,000 | -1,500,000 | -1,500,000 | -71,000,000 | -710,000 | -184,667 | -193,333 | 10,333,333 |
| 100 | 5 | 600,000 | | 600,000 | -1,000,000 | -1,500,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |
| 105 | | | 600,000 | 600,000 | -400,000 | -1,900,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |
| 500 | 4895 | | | | -400,000 | -1,900,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |

FIGURE 3.2 带有碳中和可再生能源的 MS Excel 代数目标技术。

还可以将第 2 章中使用图形技术所得的目标进行比较。图 2.5 中的 EPDD 由于其图形性质而显示出较不准确的目标。电子表格工具现在克服了这一限制。

接下来，我们演示低碳可再生能源的情况（$C_{RE} = 16.5$），此类实现的快照如图 3.3 所示，所有步骤与碳中和资源情况相同。如图所示，最小可再生能源和最小剩余能源目标分别确定为 1,042,735 和 642,735 TJ，分别位于第 10 列的第一项和最后一项（图 3.3）。

我们再次注意到，通过代数技术确定的目标比使用图形技术（即 EPDD（图 2.6））确定的目标更准确。

| $C_T$ (T/2) | $\Delta C$ (T/2) | $\Sigma F_P$ (T/2) | $\Sigma F_P$ (T/2) | $\Sigma F_P$ (T/2) | $F_{min}$ (T/2) | 不可调级联 $C_{in} - F_{min}$ (T) | $\Delta C$ (t) | $C_{in} - \Delta C$ (t) | $F_{min}$ (T/2) | 可调级联 $C_{in} - F_{min}$ (T) | $\Delta C$ (t) | $C_{in} - \Delta C$ (t) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 16.5 | 3.5 | | | 0 | 0 | 1,042,735 | | | 最小可再生能源目标 | | | |
| 20 | 30 | 1,000,000 | -1,000,000 | 0 | 0 | 30,900,000 | 0 | 0 | 1,042,735 | 1,042,735 | 1,499,773 | |
| 30 | 30 | 400,000 | -400,000 | -1,400,000 | -1,400,000 | -30,000,000 | -400,000 | -400,000 | 1,042,735 | 1,042,735 | 1,499,773 | |
| 35 | 5 | | 200,000 | 200,000 | -1,200,000 | -1,200,000 | -17,000,000 | -475,777 | -346,667 | -1,933,333 | 7,731,333 | |
| 75 | 20 | | 800,000 | 800,000 | -1,200,000 | -1,400,000 | -41,000,000 | -813,333 | -346,667 | -1,733,333 | 6,000 | |
| 100 | 25 | | | -400,000 | -400,000 | -1,500,000 | -1,500,000 | -71,000,000 | -710,000 | -184,667 | -193,333 | 10,333,333 |
| 100 | 5 | 600,000 | | 600,000 | -1,000,000 | -1,500,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |
| 105 | | | 600,000 | 600,000 | -400,000 | -1,900,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |
| 500 | 4895 | | | | -400,000 | -1,900,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |

FIGURE 3.3 带有低碳资源的 MS Excel 代数目标技术。





## 3.2 自动定向模型

代数定向技术可方便地扩展为优化框架，称为 ATM（Lee et al., 2007）。ATM 的基本结构如表 3.3 所示。使用 ATM 进行定向时，遵循代数定向技术的步骤 i-iii（参见第 3.1 节）。这样做可以将能源需求和源定位于各自的碳强度水平（$C_k$），位于基本结构（表 3.3）的前三列中。然后使用公式 3.1（步骤 iii）计算每个水平 $k$ 的净能量（$F_{Net,k}$）。接下来，我们制定 ATM 中的约束条件，以构建能量和排放负载级联。

公式 3.7 中的约束描述了所有碳强度水平的能量级联。如所示，水平 $k$ 的剩余能量（$\delta_k$）由前一水平的剩余能量（$\delta_{k-1}$）与水平 $k$ 的净能量之和给出。请注意，这在概念上与代数定向技术的步骤 iv 相似。

\(\delta_k = \delta_{k-1} + F_{Net,k} \quad \forall k\) (3.7)

公式 3.8 中的约束指示了排放负载级联中剩余排放负载（$\epsilon_k$）的计算方式。对于第一个强度水平，剩余排放负载设为零，即 $\epsilon_1 = 0$。另一方面，其他水平的剩余负载由前一水平的剩余负载（$\epsilon_{k-1}$）以及每个区间内的剩余能量贡献；后者由水平 $k$ 的剩余能量（$\delta_k$）与两个相邻质量水平之差（$\Delta C_k = C_{k-1} - C_k$）的乘积给出。请注意，此约束在概念上与公式 3.3 相似。

| $C_k$ | $\Delta C_k$ | $\Sigma_j F_{D,j}$ | $\Sigma_i F_{S,i}$ | $F_{Net,k}$ | $\delta_k$ | $\epsilon_k$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $C_1$ | $\Delta C_1$ | $\Sigma_j F_{D,j}$ | $\Sigma_i F_{S,i}$ | $F_{Net,1}$ | $\delta_1 = F_{RE}$ | $\epsilon_1 = 0$ |
| $C_2$ | $\Delta C_2$ | $\vdots$ | $\vdots$ | $F_{Net,2}$ | $\delta_2$ | $\epsilon_2$ |
| $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ |
| $C_{n-1}$ | $\Delta C_{n-1}$ | $\Sigma_j F_{D,j}$ | $\Sigma_i F_{S,i}$ | $F_{Net,2}$ | $\delta_{n-1} = F_{EX}$ | $\epsilon_{n-1}$ |
| $C_n$ | | | | | | $\epsilon_n$ |

\(\epsilon_k = \begin{cases} 0 & k = 1 \\ \epsilon_{k-1} + \delta_{k-1} \Delta C_{k-1} & k \ge 2 \end{cases}\)

在公式 3.9 中，约束表明进入第一个水平（$\delta_0$）和离开最后水平（$\delta_{n-1}$）的剩余能量应取非负值。

\(\delta_{k-1} \ge 0 \quad k=1,n\)

为确保可行的负载级联，公式 3.10 中的约束表明所有剩余负载必须取非负值，第 1 水平的剩余负载除外（已根据公式 3.8 设为零）。

\(\epsilon_k \ge 0 \quad k \ge 2\)

优化目标可设为最小化系统的可再生能源（\(F_{RE}\)），如公式 3.11 所示。

minimize \(F_{RE}\)

或者，优化目标也可设为最小化涉及可再生能源 \(r\) 的整个系统的总成本，如公式 3.12 所示。

minimize \(\Sigma_h F_{RE_h} C_{RE_h}\)

其中 \(F_{RE_h}\) 和 \(C_{RE_h}\) 分别为可再生能源的量及其单位成本。

利用公式 3.7-3.12，ATM 将确定系统所需的可再生能源量，以及其他变量，即剩余能量（$\delta_k$）和所有水平的剩余负载（$\epsilon_l$）。请注意，强度水平（$C_k$）以及能源需求（$F_{D_j}$）和源（$F_{S_j}$）均为参数。因此，ATM 制定是一个线性规划（LP），可使用商业优化软件求解以获得全局解（如果存在）。以下示例展示了 ATM 在 MS Excel Solver 和 LINGO 中的实现。

### 示例 3.3 经典示例中带电子表格的 ATM

此处重新探讨示例 3.2（Tan and Foo, 2007），以演示如何使用 MS Excel Solver 实现 ATM。首先为该示例设置 ATM 的基本结构，如表 3.4 所示。请注意，前四列基本上与代数定向技术中的相同（例如，参见表 3.2）。最后两列中的剩余能量（用于能量级联）和剩余负载（用于排放负载级联）将通过 Excel Solver 使用 ATM 确定。后者的设置如图 3.4 所示，其中包含了非负约束（公式 3.9 和 3.10）。由于 ATM 是 LP，已选择单纯形 LP（求解器）。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_47_0.png)

![](img/8adab9bc7be9df1b08268a6fdda6ef51_47_1.png)

### 图 3.4 示例 3.3 的 ATM：(a) 电子表格中的设置和 (b) 求解器中的设置。

图 3.4 中 ATM 的结果表明，最小可再生能源（$F_{RE}$）和最小过剩能量目标（$F_{EX}$）分别确定为 813,333 和 413,333 TJ，与使用示例 3.2（图 3.2）中的代数技术确定的结果相同。

### 示例 3.4 经典示例中带 LINGO 的 ATM (Tan and Foo, 2007)

此处重新探讨示例 3.3，其中使用商业优化软件（即 LINGO v16.6）求解 ATM。在此情况下，有两种可再生能源资源可用，各自具有 CO2 强度和单位成本（Chandrayan and Bandyopadhyay, 2014）：

- i. 水电，CO2 强度为零（$C_{RE1} = 0$），单位成本（$CT_{RE1}$）为 28,000 美元/TJ
- ii. 生物柴油，CO2 强度（$C_{RE2}$）为 16.5 吨/TJ，单位成本（$CT_{RE2}$）为 31,000 美元/TJ

目标是确定应使用哪种可再生能源以获得最小成本解。因此，应使用公式 3.12 中的目标。ATM 的基本结构与示例 3.3 类似。但是，请注意，已添加一个新强度水平（16.5 吨/TJ），生物柴油放置在源列中（参见表 3.5）。

ATM 按照表 3.5 的基本结构在 LINGO 中编码如下：

```
Model:
!Objective;
min = FRE1*CTRE1 + FRE2*CTRE2;
CTRE1 = 28000;
CTRE2 = 31000;
!Constraints for residual energy (energy cascade);
D1 = FRE1;
D2 = D1 + FRE2;
D3 = D2 - 1000000;
D4 = D3 - 400000;
D5 = D4 + 200000;
D6 = D5 + 800000;
D7 = D6 + 600000;
D8 = D7 + 600000;
D9 = FREX;
!Constraints for residual loads (emission load cascade);
E1 = 0;
E2 = E1 + D1*16.5/1000;
E3 = E2 + D2*3.5/1000;
E4 = E3 + D3*30/1000;
E5 = E4 + D4*5/1000;
E6 = E5 + D5*20/1000;
E7 = E6 + D6*25/1000;
E8 = E7 + D7*5/1000;
E9 = E8 + D8*4895/1000;
!Non-negative constraints for residual energy;
D0 >= 0;
D8 >= 0;
!Non-negative constraints for residual emission loads;
E2 >= 0; E3 >= 0; E4 >= 0; E5 >= 0;
E6 >= 0; E7 >= 0; E8 >= 0; E9 >= 0;
!Residual energy may take negative values;
@Free(D1) ; @Free(D2) ; @Free(D3) ; @Free(D4) ;
@Free(D5) ; @Free(D6) ; @Free(D7) ;
END
```

请注意，最后一组约束（所有水平的剩余能量可能取负值）特定于 LINGO，当在 LINGO 中求解模型时，因为 LINGO 默认假设所有变量均为非负值。换句话说，使用其他优化软件时，可以省略这一组约束。

| $C_k (t/TJ)$ | $\Delta C_k (t/TJ)$ | $\Sigma_j F_{D,j} (TJ)$ | $\Sigma_j F_{S,j} (TJ)$ | $F_{Net,k} (TJ)$ | $\delta_k (TJ)$ | $\epsilon_k (\times 1,000)$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 16.5 | | | 0 | $\delta_0 = F_{RE1}$ | $\epsilon_1 = 0$ |
| | | | | | $\delta_1$ | $\downarrow$ |
| 16.5 | | | $F_{RE2}$ | $F_{RE2}$ | $\downarrow$ | $\epsilon_2$ |
| | 3.5 | | | | $\delta_2$ | $\downarrow$ |
| 20 | | 1,000,000 | | -1,000,000 | $\downarrow$ | $\epsilon_3$ |
| | 30 | | | | $\delta_3$ | $\downarrow$ |
| 50 | | 400,000 | | -400,000 | $\downarrow$ | $\epsilon_4$ |
| | 5 | | | | $\delta_4$ | $\downarrow$ |
| 55 | | | 200,000 | 200,000 | $\downarrow$ | $\epsilon_5$ |
| | 20 | | | | $\delta_5$ | $\downarrow$ |
| 75 | | | 800,000 | 800,000 | $\downarrow$ | $\epsilon_6$ |
| | 25 | | | | $\delta_6$ | $\downarrow$ |
| 100 | | 600,000 | | -600,000 | $\downarrow$ | $\epsilon_7$ |
| | 5 | | | | $\delta_7$ | $\downarrow$ |
| 105 | | | 600,000 | 600,000 | $\downarrow$ | $\epsilon_8$ |
| | 4,895 | | | | $\delta_8 = F_{EX}$ | $\downarrow$ |
| 5,000 | | | | | | $\epsilon_9$ |





LINGO的结果如下：

```
Global optimal solution found.
Objective value: 0.2277333E+41
Infeasibilities: 0.000000
Total solver iterations: 7
Elapsed runtime seconds: 0.18
```

```
Model Class: LP
Model Variables:
Total variables: 20
Nonlinear variables: 0
Integer variables: 0
```

```
Total constraints: 29
Nonlinear constraints: 0
```

```
Total nonzeros: 56
Nonlinear nonzeros: 0
```

| 变量 | 值 |
|---|---|
| FRE1 | 81333.3 |
| CRE1 | 28000.00 |
| FRE2 | 0.000000 |
| CRE2 | 31000.00 |
| D0 | 81333.3 |
| D1 | 81333.3 |
| D2 | 81333.3 |
| D3 | -186666.7 |
| D4 | -586666.7 |
| D5 | -386666.7 |
| D6 | 41333.3 |
| D7 | -186666.7 |
| D8 | 41333.3 |
| FREX | 41333.3 |
| E1 | 0.000000 |
| E2 | 13420.00 |
| E3 | 16266.67 |
| E4 | 10666.67 |
| E5 | 77333.33 |
| E6 | 0.000000 |
| E7 | 10333.33 |
| E8 | 9400.000 |
| E9 | 2032667. |

LINGO的解表明，该问题的最小成本确定为22,773百万美元，ATM结果如表3.6所示。在此情况下，仅使用一种可再生能源，即水电，最小用量为813333 TJ（FRE1），而过剩能源目标确定为413333 TJ（FRE8）；这些与示例3.2和3.3（最小用量解）中确定的结果一致。此外，瓶颈点出现在第6级剩余负荷（εL）处，观察到零负荷。

| $C_k ($/TJ) | $\Delta C_k ($/TJ) | $\Sigma F_{D_k} (TJ)$ | $\Sigma F_{S_k} (TJ)$ | $F_{Net_k} (TJ)$ | $\delta_k (TJ)$ | $e_k (\times 1,0000)$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | | | | 0 | $\delta_1 = F_{RE1} = 813,333 \downarrow$ | $e_1 = 0$ |
| 16.5 | | | $F_{RE2} = 0$ | $F_{RE2} = 0$ | $\delta_1 = 813,333 \downarrow$ | $\downarrow$ |
| 20 | | 1,000,000 | | -1,000,000 | $\delta_2 = 813,333 \downarrow$ | $e_2 = 13,420$ |
| 50 | 30 | 400,000 | | -400,000 | $\delta_3 = -186,666 \downarrow$ | $e_3 = 16,266$ |
| 55 | 5 | | 200,000 | 200,000 | $\delta_4 = -586,666 \downarrow$ | $e_4 = 10,666$ |
| 75 | 20 | | 800,000 | 800,000 | $\delta_5 = -386,666 \downarrow$ | $e_5 = 7,733$ |
| 100 | 25 | 600,000 | | -600,000 | $\delta_6 = 413,333 \downarrow$ | $e_6 = 0 (瓶颈)$ |
| 105 | 5 | | 600,000 | 600,000 | $\delta_7 = -186,666 \downarrow$ | $e_7 = 10,333$ |
| 5,000 | 4,895 | | | | $\delta_8 = 413,333 (F_{EX})$ | $e_8 = 9,400$ |
| | | | | | | $e_9 = 2,032,667$ |

我们可以通过改变生物柴油单价来重复ATM，以确定生物柴油价格对总成本的影响。摘要如图3.5所示，该图表明只有当生物柴油价格低于21,000 $/TJ时，才会考虑使用生物柴油。换句话说，当生物柴油价格高于21,000 $/TJ时，将利用水电，总成本为22,773百万美元。此外，请注意，即使总成本较低，也需要使用的生物柴油量（1,042,735 TJ）将高于水电（813,333 TJ）。这些见解对于实际能源规划场景非常有用。

## 3.3 结论

本章介绍的代数目标技术和ATM作为第3章图形技术的补充工具。特别是，代数目标技术可用于确定碳约束能源规划问题的准确目标，并且可以

![](img/8adab9bc7be9df1b08268a6fdda6ef51_52_0.png)

图 3.5
能源与总成本随生物柴油价格的变化。⁴

可使用电子表格方便地实现。另一方面，ATM是一种基于优化的算法，允许在商业优化软件中执行目标设定步骤。

## 延伸阅读

本章介绍的代数目标技术和ATM也可扩展到其他环境足迹，例如水足迹（Tan et al., 2009）和土地足迹（Foo et al., 2008）。第2章已对图形技术进行了此类扩展的演示。代数目标技术也可修订以适应多种可再生能源资源，其中优先成本可用于确定可再生能源的使用顺序（印度案例研究见第7章）。此外，ATM可扩展至分离目标设定，其中资源专用于特定应用（Lee et al., 2009）。

## 参考文献

- Chandrayan, A., Bandyopadhyay, S. 2014. 资源分配网络的成本最优分离目标设定. Clean Technologies and Environmental Policy, 16, 455–465.
- Foo, D. C. Y., Tan, R. R., Ng, D. K. S. 2008. 使用级联分析技术进行碳和足迹约束的能源部门规划. Energy, 33(10), 1480–1488.
- Lee, S. C., Ng, D. K. S., Foo, D. C. Y., Tan, R. R. 2009. 碳约束能源部门规划的扩展瓶颈目标技术. Applied Energy, 86(1), 60–67.
- Tan, R. R., Foo, D. C. Y. 2007. 碳约束能源部门规划的瓶颈分析方法. Energy, 32(8), 1422–1429.
- Tan, R. R., Foo, D. C. Y., Aviso, K. B., Ng, D. K. S. 2009. 在生物燃料生产中使用图形瓶颈分析可视化水足迹约束. Applied Energy, 86, 605–609.
- Tan, R. R., Foo, D. C. Y. 2017. 带有足迹约束的能源部门规划. In Abraham, M. A. (Ed.), Encyclopedia of Sustainable Technologies. Elsevier, Amsterdam, pp. 231–237.

![](img/8adab9bc7be9df1b08268a6fdda6ef51_54_0.png)

泰勒与弗朗西斯集团

http://taylorandfrancis.com

# 碳捕获与封存（CCS）的瓶颈分析技术

本章将概述几种为CO2捕获与封存（CCS）规划开发的瓶颈分析技术。在不久的将来，此类系统将被需要，以将气候稳定在安全水平（Hazeldine et al., 2018）。在常见的技术用法中，CCS中的“碳”和“CO2”经常互换使用，这里将采用类似的术语惯例。正如名称所示，CCS由两个子系统组成。CO2捕获是指从各种工业过程中分离出相对纯净的CO2流，而CO2封存是指将先前捕获的CO2最终处置在安全的、天然存在的地质储层中。地质储存场所还包括盐水含水层和枯竭的碳氢化合物储层等地层。

本章还假设CCS肯定适用于火电厂燃烧产品中的CO2排放。应用于两个CCS子问题（即CO2捕获和CO2封存）的瓶颈分析技术将被讨论。与前几章一样，瓶颈分析的主要哲学是为这些子系统设定性能目标。

## 4.1 碳捕获与封存——概述

碳捕获使用两大类技术（Davison et al., 2001）。首先，燃烧前捕获依赖于燃料（例如煤）的气化以及利用水煤气变换反应生产富含氢气（H2）和CO2的气体混合物。后者通过压缩和冷却分离，剩余的H2用作燃料。或者，在燃烧后捕获中，CO2可以直接从燃烧产物中捕获，使用诸如胺吸收等技术。在这种情况下，主要问题是将CO2与其余烟气分离，后者含有来自环境空气的高浓度N2。其他不属于燃烧前或燃烧后捕获类别的替代方案涉及在没有氮气（N2）的情况下燃烧燃料，例如富氧燃烧（在O2和循环CO2的混合物中燃烧）

和化学链燃烧。一般来说，CO2捕获过程会带来能源惩罚。如果发电厂改造以允许CO2捕获，由于这种寄生负载，其先前的电力输出将有一部分损失。因此，此类改造的能量平衡影响需要通过电网其他地方的额外发电能力来补偿（Tan et al., 2009）。

一旦CO2点源已改造用于捕获，就会出现如何将CO2运输到储存场地的问题。当涉及多个CO2源和汇时，结果是一个源-汇匹配问题，其结构类似于资源保护网络优化问题（Foo, 2012）。在这种情况下，根本问题是确保CO2平衡约束在年度基础上和整个系统运行寿命期间都得到满足。因此，对于给定的CO2源和汇集合，可在早期规划阶段确定封存的最大潜力。网络拓扑约束，例如管道分支或汇合，可在规划的后期阶段引入。

最近，利用捕获的CO2进行各种商业应用（例如，在所谓的CO2捕获与利用（CCU）系统中作为富碳工艺原料）的兴趣日益浓厚。在宏观层面，CCS和CCU可以集成到CO2捕获、利用与封存（CCUS）系统中。在这种情况下，CCS和CCU发挥互补作用，CCS的主要效益是贡献永久碳封存（Bruhn et al., 2016）。集成CCUS网络的简化示意图如图4.1所示。可以看出，对于捕获的CO2的再利用和最终处置或储存存在替代选项。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_56_0.png)

图 4.1 CCUS系统的宏观层面视角。





## 4.2 碳捕获图形目标技术

已建立的碳捕获技术，如燃烧前和燃烧后系统，可通过改造应用于排放CO2的现有化石燃料发电厂。请注意，安装这些系统会带来高昂的资本成本和发电厂输出的部分寄生损耗。后一种效应意味着电力销售收入损失，从而导致更高的发电成本。它还会导致发电厂热效率降低。

本节概述了碳捕获规划图（CCPD）。后者是基于第4章介绍的能源规划节点图（EPPD）扩展而来。特别是，仅绘制EPPD的源复合曲线。对于给定的发电部门总体排放限值，CCPD可用于确定所需的最小改造规模，以及满足系统能源需求所需的最小补偿电量。

使用CCPD进行目标确定的程序如下。

- i. 按碳强度升序排列能源。绘制源复合曲线。后者的垂直距离对应于来自能源的总CO2排放负荷（$\Delta M_T$，图4.2a）。

- ii. 根据碳捕获系统的去除比率（RR），使用公式4.1确定CO2负荷去除量（$\Delta M_R$）。

$\Delta M_R = \frac{\Delta M_T - \Delta M_L}{RR}$ (4.1)

其中$\Delta M_L$为最大允许CO2排放负荷。在源复合曲线上添加两条水平线，分别指示$\Delta M_R$和$\Delta M_L$的精确位置，如图4.2a所示。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_57_0.png)

图4.2（a和b）用于碳捕获系统目标确定的CCPD。

- iii. 然后根据以下公式4.2计算碳捕获系统的最小改造规模（$F_{RET}$）。

$F_{RET} = \sum_i F_{RET,i} = \sum_i \frac{\Delta M_{R,i}}{C_{s,i}}$

其中$F_{RET,i}$、$\Delta M_{R,i}$和$C_{s,i}$分别为源i的最小改造规模、CO2负荷去除量和碳强度。

- iv. 接下来使用公式4.3确定碳捕获系统的补偿电量（$F_{COMP}$）。

$F_{COMP} = F_{RET} X$

其中X为碳捕获系统的寄生能量损耗比。为进行初步规划，假设该比率在系统中所有发电厂均为常数。

- v. 可以绘制修订后的CCPD，以显示实现最终CO2排放限值的源复合曲线（见图4.2b）。

### 示例4.1 碳捕获图形目标技术示例（Tan et al., 2009）

本示例基于2007年菲律宾的发电部门。如表4.1所示，煤炭、天然气和可再生能源是菲律宾发电部门的三大主要电源。然而，由于化石燃料来源（即煤炭、石油和天然气），该国的总CO2排放量（$\Delta M_T$）估计为31.2 Mt/y（见最后一单元格）。CO2排放限值（$\Delta M_L$）取为15 Mt/y。假设碳捕获装置的去除比率（RR）为0.85，而本案例的寄生能量损耗比（X）为0.15。

按照目标确定程序的步骤i和ii，得到的CCPD如图4.3所示。CO2负荷去除量（$\Delta M_R$）使用公式4.1确定为19.1 Mt/y（=（31.2-15）/0.85 Mt/y）。这意味着来自燃煤电厂的CO2负荷（16.8 Mt/y，见表4.1）将被完全捕获，而剩余的CO2负荷2.3 Mt/y

| 源i | 能源，$F_{s,i}$（TWh/y） | 碳强度，$C_{s,i}$（Mt/TWh） | CO2排放，$E_{s,i}$（Mt/y） |
| :--- | :--- | :--- | :--- |
| 可再生能源 | 18.0 | 0 | 0 |
| 天然气 | 19.2 | 0.5 | 9.6 |
| 石油 | 6.0 | 0.8 | 4.8 |
| 煤炭 | 16.8 | 1.0 | 16.8 |
| 总计 | 60.0 | | 31.2 |

![](img/8adab9bc7be9df1b08268a6fdda6ef51_59_0.png)

图4.3 示例4.1的CCPD。

（= 19.1–16.8 Mt/y）将从燃油电厂捕获。因此，接下来遵循公式4.2（步骤iii）来确定这些来源的最小改造规模，即燃煤电厂为16.8 TWh/y（= 16.8 Mt/y / 1 Mt/TWh），燃油电厂为2.9 TWh/y（= 2.3 Mt/y / 0.8 Mt/TWh）。换句话说，总体最小改造规模（$F_{RET}$）可确定为19.7 TWh/y（= 16.8 + 2.9 TWh/y）。接下来，可使用步骤iv中的公式4.3计算补偿电量（$F_{COMP}$），为2.95 TWh/y（= 19.7 x 0.15 TWh/y）。还绘制了修订后的CCPD，以显示碳捕获系统的最终目标（图4.4）。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_59_1.png)

图4.4 示例4.1的修订后CCPD。

## 4.3 碳捕获自动化目标模型（ATM）

第3章的ATM可扩展用于碳捕获系统的目标确定。ATM的基本结构如表4.2所示。使用ATM进行目标确定的步骤如下（Ooi et al., 2013）。

- i. 使用公式4.4确定改造能源源\(i\)（\(C_{R,i}\)）的碳强度。请注意，由于功率损耗，改造源的碳强度不再与碳捕获前相同。

\(C_{R,i} = \frac{C_i(1-RR_i)}{1-X_i} \quad \forall i\) (4.4)

- ii. 将所有能源源（包括补偿电力，以及改造和未改造源）和需求的碳强度（\(C_i\)）按升序排列在第1列（见表4.2）。在此情况下，能源需求对应发电部门的总需求。在最后一级\(n\)处添加一个任意大值以便于计算。然后在第2列中计算相邻强度级别之间的差值。

- iii. 在第3列中，将总功率需求（\(F_P\)）定位于其强度级别。

- iv. 源的原始能源输出（\(F_{S,i}\)）和待改造源（\(F_{Ret,i}\)）分别定位于其各自的强度级别，在第4列和第5列中。请注意，由于功率损耗（X），改造源的功率输出将减少（由\(F_{Ret,i} (1-X_i)\)表示）。添加了新约束，以确保待改造源的量取非负值（公式4.5）并受其最大输出值限制（公式4.6）。

$F_{Ret,i} \ge 0 \quad \forall i$

$F_{Ret,i} \le F_{S,i} \quad \forall i$

| \(C_k\) | \(\Delta C_k\) | \(F_P\) | \(\Sigma_i F_{S,i}\) | \(\Sigma_i F_{Ret,i}\) | \(F_{NS,k}\) | \(F_{Net,k}\) | \(\delta_k\) | \(\varepsilon_k\) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| \(C_1\) | | | \(\Sigma_i F_{S,i}\) | | \(F_{NS,1}\) | \(F_{Net,1}\) | \(\delta_1 = 0 \Downarrow\) | \(\varepsilon_1 = 0 \Downarrow\) |
| \(C_2\) | \(\Delta C_1\) | \(F_P\) | \(\Sigma_i F_{S,i}\) | \(\Sigma_i F_{Ret,i} (1-X)\) | \(F_{NS,2}\) | \(F_{Net,2}\) | \(\delta_1 \Downarrow\) | \(\varepsilon_1 \Downarrow\) |
| \(\vdots\) | \(\Delta C_2\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\delta_2\) | \(\vdots\) |
| \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) |
| \(C_{n-1}\) | ... | ... | \(\Sigma_i F_{S,i}\) | \(\Sigma_i F_{Ret,i}\) | \(F_{NS,k}\) | \(F_{Net,k}\) | \(\delta_{n-1} \Downarrow\) | \(\varepsilon_{n-1} \Downarrow\) |
| \(C_n\) | \(\Delta C_{n-1}\) | ... | ... | ... | ... | ... | ... | \(\varepsilon_n \Downarrow\) |

- v. 第6列中的净源（$F_{NS,i}$）考虑了各强度级别的净能量量（$F_{NS,i}$），并使用公式4.7确定。

$F_{NS, k} = \begin{cases} F_{S,i} + F_{Ret,i} (1-X_i) & \forall \text{ retrofitted source} \\ F_{S,i} - F_{Ret,i} & \forall i \end{cases}$

- vi. 在第7列中，每个级别k的净能量（$F_{Net,k}$）由总能源与总功率需求之间的差值确定，如公式4.8所示。

$F_{Net,k} = F_{NS,k} - F_P \quad \forall k$

- vii. 在第8列中，间隔k的累积能量（$\delta_k$）使用公式4.9确定，从而形成能量级联。

$\delta_k = \begin{cases} 0 & k=0 \\ \delta_{k-1} + F_{Net,k} & k \ge 1 \end{cases}$

- viii. 在第9列中，级别k的累积排放负荷（$\varepsilon_k$）根据公式4.10计算。这形成排放负荷级联。

$\varepsilon_k = \begin{cases} 0 & k=1 \\ \varepsilon_{k-1} + \delta_{k-1} \Delta C_{k-1} & k \ge 2 \end{cases}$

为确保可行的负荷级联，添加了公式4.11中的约束，以确保所有剩余负荷均取非负值，但第1级的剩余负荷除外（已根据公式4.10设置为零）。

$\varepsilon_k \ge 0 \quad k \ge 2$

- ix. 问题的目标设定为最小化补偿电量（$F_{COMP}$）：

Minimize $F_{COMP}$

接下来将通过两个示例展示使用ATM进行碳捕获系统目标确定的方法。





![](img/8adab9bc7be9df1b08268a6fdda6ef51_62_0.png)

图 4.5 示例 4.2 的 ATM：(a) Excel 电子表格中的 ATM 结构和 (b) Excel Solver 中的设置。

### 示例 4.2 使用 MS Excel 的 ATM (Tan et al., 2009)

重新审视示例 4.1，以演示如何使用 MS Excel Solver 求解 ATM。ATM 的结构按照表 4.2 设置，如图 4.5a 所示。最后两列中的能量和排放负载级联使用 Excel Solver 求解。后者的设置如图 4.5b 所示，其中包含了约束（方程 4.5、4.6 和 4.11）。由于 ATM 是一个线性规划（LP）问题，选择单纯形法（Simplex LP）作为求解算法。对于该 LP 问题找到的任何解都是全局最优解。

ATM 的结果如图 4.5a 所示。如图所示，来自煤电厂和油电厂的 16.8 和 2.82 TWh/y 的电力将安装碳捕获系统（参见列 F 中的最后两个条目）。由于电力损失，其最终输出分别降低至 14.28 和 2.4 TWh/y（这些是列 F 中的最终值）。最小妥协电力需求确定为 29.4 TWh/y，如图 4.5a 所示。这些目标与示例 4.1 中报告的相同。

### 示例 4.3 使用 LINGO 的 ATM (Tan et al., 2010)

引用 Tan et al. (2010) 的一个示例来说明碳捕获系统的 ATM。表 4.3 显示了十座发电厂的数据，这些发电厂使用不同的燃料类型发电，例如煤炭（电厂 1–5）、天然气（电厂 6–8）和石油（电厂 9–10）。平均 CO2 强度可通过将总 CO2 排放量（2,490 t/h）除以其能量输出（3,100 MW）来计算，即 0.803 t/MWh。本例将考虑碳捕获，旨在降低 CO2 排放量（3200 t/h）。换句话说，平均 CO2 强度将降低至 0.355 t/MWh（= 1,100 t/h / 3,100 MW）。对于本例，假设碳捕获设施的 RR 为 0.9，而本例的寄生能量损失比率（α）取为 0.25（Tan et al., 2010）。确定哪些电厂应安装碳捕获系统非常重要。补偿电力将来自可再生能源，其假设碳强度为 0.1 t CO2/MWh（C_REN）。

由于需要识别单个电厂，将在 ATM 中使用二进制变量。这由方程 4.13 给出。

\( F_{Ret} = \sum_i B_{Ret,i} \cdot F_{S,i} \) (4.13)

其中 B_{Ret,i} 是二进制变量（0 或 1），用于确定电厂是否将安装碳捕获设施。由于二进制变量，该模型成为混合整数线性规划（MILP）变量。

首先，按照表 4.4 设置并给出了 ATM 的基本结构。

ATM 按照表 4.4 的基本结构在 LINGO 中编码：

```
:Objective;
min = FCOMP;
'Constraints for residual energy (energy cascade);
D0 = 0;
D1 = D0 + PRNG* (1 - X) ;
D2 = D1 + FROIL* (1 - X) ;
D3 = D2 + FCOMP;
D4 = D3 + FRCL* (1 - X) ;
D5 = D4 + 3100;
D6 = D5 + PRNG;
D7 = D6 + FOIL - FROIL;
D8 = D7 + FCL - FRCL;
D8 = FEX;
X = 0.25;
'Constraints for energy sources;
FCL = 200 + 250 + 150 + 600 + 500;
```

### 表 4.4
| $C_k$ | $\Delta C_k$ | $F_p$ | $\Sigma_p F_{S,i}$ | $\Sigma_p F_{Rel,i}$ | $F_{NS,k}$ | $F_{NoL,k}$ | $\delta_k$ | $\epsilon_k$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0.067 | | | | $F_{R,NG}(1-X)$ | $F_{NS,1}$ | $F_{NoL,1}$ | $\delta_0 = 0$ | $\epsilon_1 = 0$ |
| | 0.026 | | | | | | $\delta_1$ | $\downarrow$ |
| 0.093 | | | | $F_{R,OIL}(1-X)$ | $F_{NS,2}$ | $F_{NoL,2}$ | $\downarrow$ | $\epsilon_2$ |
| | 0.007 | | | | | | $\delta_2$ | $\downarrow$ |
| 0.100 | | | $F_{COMP}$ | | $F_{NS,3}$ | $F_{NoL,3}$ | $\downarrow$ | $\epsilon_3$ |
| | 0.033 | | | | | | $\delta_3$ | $\downarrow$ |
| 0.133 | | | | $F_{R,CL}(1-X)$ | $F_{NS,4}$ | $F_{NoL,4}$ | $\downarrow$ | $\epsilon_4$ |
| | 0.222 | | | | | | $\delta_4$ | $\downarrow$ |
| 0.355 | | 3,100 | | | $F_{NS,5}$ | $F_{NoL,5}$ | $\downarrow$ | $\epsilon_5$ |
| | 0.145 | | | | | | $\delta_5$ | $\downarrow$ |
| 0.500 | | | $F_{NG}$ | $F_{R,NG}$ | $F_{NS,6}$ | $F_{NoL,6}$ | $\downarrow$ | $\epsilon_6$ |
| | 0.200 | | | | | | $\delta_6$ | $\downarrow$ |
| 0.700 | | | $F_{OIL}$ | $F_{R,OIL}$ | $F_{NS,7}$ | $F_{NoL,7}$ | $\downarrow$ | $\epsilon_7$ |
| | 0.300 | | | | | | $\delta_7$ | $\downarrow$ |
| 1.000 | | | $F_{CL}$ | $F_{R,CL}$ | $F_{NS,8}$ | $F_{NoL,8}$ | $\downarrow$ | $\epsilon_8$ |
| | 9.000 | | | | | | $\delta_8$ | $\downarrow$ |
| 10.000 | | | | | | | | $\epsilon_9$ |

```
FNG = 250 + 300 + 400;
FOIL = 200 + 250;
```

```
FRCL = 200*BRET1 + 250*BRET2 + 150*BRET3 + 600*BRET4 +
500*BRET5;
FRNG = 250*BRET6 + 300*BRET7 + 400*BRET8;
FOIL = 200*BRET9 + 250*BRET10;
```

```
!Binary variables;
@BIN(BRET1); @BIN(BRET2); @BIN(BRET3); @BIN(BRET4); @BIN(BRET5);
@BIN(BRET6); @BIN(BRET7); @BIN(BRET8); @BIN(BRET9); @BIN(BRET10);
```

```
!Constraints for cumulative emission load (load cascade);
E1 = 0;
E2 = E1 + D1*0.026;
E3 = E2 + D2*0.007;
E4 = E3 + D3*0.033;
E5 = E4 + D4*0.222;
E6 = E5 + D5*0.145;
E7 = E6 + D6*0.200;
E8 = E7 + D7*0.300;
E9 = E8 + D8*9.000;
```

```
!Non-negative constraints for residual energy;
D0 >= 0;
D8 >= 0;
```

```
!Non-negative constraints for cumulative emission load;
E2 >= 0; E3 >= 0; E4 >= 0; E5 >= 0;
E6 >= 0; E7 >= 0; E8 >= 0; E9 >= 0;

!Residual energy may take negative values;
@Free(d1) ; @Free(d2) ; @Free(d3) ; @Free(d4) ;
@Free(d5) ; @Free(d6) ; @Free(d7) ;
```

END

再次注意，最后一组约束（所有层级的残余能量可能取负值）特定于 LINGO，因为在 LINGO 中求解模型时，默认假设所有变量均为非负值。@Free 命令取消此默认假设。因此，在使用其他优化软件时应省略此组约束。

LINGO 求解报告如下所示：

```
Global optimal solution found.
Objective value:                412.5000
Objective bound:                412.5000
Infeasibility:       0.0000000
Extended solver steps:           1
Total solver iterations:         65
Elapsed runtime seconds:     0.07

Model Class:                     MILP

Total variables:                 31
Nonlinear variables:              0
Integer variables:                10

Total constraints:               31
Nonlinear constraints:            0

Total nonzeros:                  70
Nonlinear nonzeros:               0
```

| 变量 | 值 |
| :--- | :--- |
| FCOMP | 412.5000 |
| D0 | 0.000000 |
| D1 | 0.000000 |
| FRNG | 0.000000 |
| X | 0.1250000 |
| D2 | 150.0000 |
| FROIL | 200.0000 |
| D3 | 562.5000 |
| D4 | 1650.000 |
| FRCL | 1450.000 |
| D5 | -1450.000 |
| D6 | -300.0000 |
| FRNG | 950.0000 |
| D7 | -250.0000 |
| FOIL | 450.0000 |
| D8 | 0.00000 |
| FCL | 1700.000 |
| FEX | 0.00000 |
| BRET1 | 1.000000 |
| BRET2 | 0.000000 |
| BRET3 | 1.000000 |
| BRET4 | 1.000000 |
| BRET5 | 1.000000 |
| BRET6 | 0.000000 |
| BRET7 | 0.000000 |
| BRET8 | 0.000000 |
| BRET9 | 1.000000 |
| BRET10 | 0.000000 |
| E1 | 0.000000 |
| E2 | 0.000000 |
| E3 | 1.050000 |
| E4 | 19.61250 |
| E5 | 385.9125 |
| E6 | 175.6625 |
| E7 | 75.66230 |
| E8 | 0.6625000 |
| E9 | 0.6625000 |

LINGO 得到的全局最优解表明，最小补偿电力（FCOMP）确定为 412.5 MW。结果还表明，拟安装碳捕获系统的电厂主要是煤电厂（电厂 1、3–5）和一座油电厂（电厂 9）。没有天然气电厂拟安装碳捕获系统，因为该燃料相对清洁（即 CO2 强度较低）。结果摘要见表 4.5。

### 表 4.5
示例 4.3 摘要 (Tan et al., 2010)

| 源 i | 燃料类型 | 是否改造 | 最终输出 (MW) | 碳强度 C_si (t CO2/MWh) | CO2 排放 E_si (t CO2/h) |
|---|---|---|---|---|---|
| 1 | 煤炭 | 是 | 150 | 0.133 | 20.0 |
| 2 | 煤炭 | 否 | 250 | 1.000 | 250.0 |
| 3 | 煤炭 | 是 | 112.5 | 0.133 | 15.0 |
| 4 | 煤炭 | 是 | 450 | 0.133 | 59.9 |
| 5 | 煤炭 | 是 | 375 | 0.133 | 49.9 |
| 6 | 天然气 | 否 | 250 | 0.500 | 125.0 |
| 7 | 天然气 | 否 | 300 | 0.500 | 150.0 |
| 8 | 天然气 | 否 | 400 | 0.500 | 200.0 |
| 9 | 石油 | 是 | 150 | 0.093 | 14.0 |
| 10 | 石油 | 否 | 250 | 0.700 | 175.0 |
| | 补偿性 | | 412.5 | 0.1000 | 41.3 |
| 总计 | | | 3,100 | | 1,099.8 |





## 4.4 用于 CO₂ 储存的图形目标确定技术

一旦 CO₂ 从其点源（例如，工业烟气）中被捕获，就需要将其送往某个安全的天然储层（即汇）进行储存。后者可能包括枯竭的油气井、不可达的煤层和盐水含水层。任务是确定 CO₂ 源和汇之间的最佳匹配。但是，请注意，CO₂ 汇存在几种固有限制：

- 所有汇都有有限容量，这限制了其整个运行寿命期间可储存的 CO₂ 量。此类限制基于储层的物理尺寸。
- 所有汇都有注入性约束，限制了 CO₂ 注入的年流量。这些限制基于用于储存的地质地层的孔隙度和渗透率。
- 假设所有汇在时间规划起点（t = 0）立即可用，用于 CO₂ 源的注入。

在本节中，介绍了碳储存紧点图（CSPD）。后者在概念上与第 2 章介绍的 EPPD 相似，其中使用复合曲线来确定 CO₂ 源和汇匹配的系统目标。对于此情况，系统目标对应于碳捕获系统的未利用容量和储存赤字。此方法不考虑网络拓扑约束，但假设这些约束将在规划过程的后期阶段发挥作用。一旦考虑了这些约束，得到的解可能无法实现无限制网络的最佳目标。使用 CSPD 进行目标确定的程序如下（Diamante et al., 2013）。

- i. 所有 CO₂ 源和汇分别按其寿命降序排列。
- ii. 按降序寿命，在 CO₂ 流量 vs. CO₂ 流速图上绘制能源需求，形成汇复合曲线。
- iii. 按降序寿命，在 CO₂ 流量 vs. CO₂ 流速图上绘制能源源，形成源复合曲线。
- iv. 需求和源复合曲线在同一 CO₂ 流量 vs. CO₂ 流速图上叠加，形成 CSPD。
- v. 在源复合曲线完全位于汇复合曲线下方和右侧的情况下，并且前者的 CO₂ 容量（x 轴）大于后者的 CO₂ 容量时，CSPD 被认为是可行的。
- vi. 对于源复合曲线全部或部分位于汇复合曲线左侧或上方的情况，CSPD 被认为是不可行的。要获得可行的 CSPD，需要将源复合曲线水平向右移动，直到它完全位于汇复合曲线的右侧和下方。两条复合曲线在紧点处相接。

对于步骤 v 和 vi 中的可行 CSPD，汇复合曲线延伸到源复合曲线左侧的部分定义了碳捕获系统的最小未利用容量。另一方面，源复合曲线延伸到汇复合曲线右侧的部分指示了系统的储存赤字。换句话说，CO₂ 捕获任务需要更大的储存容量。

接下来用一个示例来说明图形目标确定工具。

### 示例 4.4 带图形技术的文献示例 ATM (Diamante et al., 2013)

在此示例中，总共四个 CO₂ 源将被送往两个 CO₂ 汇，数据见表 4.6。请注意，源和汇已按寿命降序排列，见第 3 列（步骤 i）。还请注意，最后一列的流速数据是通过将流量（第 2 列）除以寿命值（第 3 列）得到的。

表 4.6 示例 4.4 的数据：(a) CO₂ 汇和 (b) CO₂ 源 (Diamante et al., 2013)

| 汇 j | CO₂ 流量, m_s,k,i (Mt) | 寿命, y_s,k,i (y) | CO₂ 流速, F_s,k,i (Mt/y) |
| :--- | :--- | :--- | :--- |
| SK1 | 750 | 50 | 15 |
| SK2 | 250 | 10 | 25 |

| 源 i | CO₂ 流量, m_s,r,i (Mt) | 寿命, y_s,r,i (y) | CO₂ 流速, F_s,r,i (Mt/y) |
| :--- | :--- | :--- | :--- |
| SR1 | 200 | 40 | 5 |
| SR2 | 300 | 30 | 10 |
| SR3 | 200 | 25 | 8 |
| SR4 | 100 | 20 | 5 |

按照步骤 i-iv 的流程，绘制源和汇复合曲线以形成 CSPD，如图 4.6 所示。图示源复合曲线位于汇复合曲线的左侧和上方；因此，CSPD 被认为是不可行的（步骤 v）。

接下来执行步骤 vi，将源复合曲线水平向右移动，直到它完全位于汇复合曲线的右侧和下方，并在紧点处与后者相接。这形成了图 4.7 中的可行 CSPD。后者显示最小未利用

![](img/8adab9bc7be9df1b08268a6fdda6ef51_69_0.png)

图 4.6 示例 4.4 的不可行 CSPD。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_69_1.png)

图 4.7 示例 4.4 的可行 CSPD (Diamante et al., 2013)。

容量 ($F_{UC}$) 被识别为 250 Mt，由源复合曲线左侧的开口指示。另一方面，图 4.7 还显示系统的储存赤字 ($F_{SD}$) 确定为 50 Mt，由源复合曲线延伸到汇复合曲线右侧的部分给出。因此，需要更大的储存容量来满足 CO₂ 储存要求。在实践中，可能需要将此多余 CO₂ 输出到与此汇相关的系统之外（即，到另一个地区）。另一种解释是放弃捕获超出可用储存场地的源中的 CO₂。

## 4.5 结论

本章为 CCS 的两个重要元素（即碳捕获和碳储存）介绍了不同的过程集成工具。已讨论了图形、代数和数学规划变体。这些工具基于过程集成的主要哲学，即目标设定，这使得 CCS 系统的透明高层规划成为可能，以便有效决策支持。这些目标为规划者提供了关于给定系统中物理可行和最优 CO₂ 封存水平的信息。

## 延伸阅读

本章介绍的碳捕获 ATM 可扩展以考虑多周期情况（Ooi et al., 2014）。第 8 章展示了此场景的一个国家案例研究，其中考察了阿拉伯联合酋长国（UAE）的电力生产和海水淡化同时规划。对于碳储存系统，还可以考虑可用性，即 CO₂ 储层的开始和结束时间。这需要使用另一种目标确定工具，并结合检查（Thengane et al., 2019）。该方法也可扩展到替代碳封存技术，例如基于生物炭的碳管理网络（Tan et al., 2018）。

## 参考文献

Bruhn, T., Naims, H., Olfe-Kräutlein, B. 2016. 将 CO₂ 利用争论与碳捕获和储存分离。环境科学与政策，60，38–43。
Davison, J., Freund, P., Smith, A. 2001. 将碳重新放回地下。国际能源署温室气体研发计划，切尔滕纳姆。
Foo, D. C. Y. 2012. 资源保护的过程集成。CRC Press，博卡拉顿，佛罗里达州。
Haszeldine, R. S., Flude, S., Johnson, G., Scott, V. 2018. 为实现巴黎协定承诺的负排放技术和碳捕获与储存。皇家学会 A 刊：数学、物理和工程科学。doi: 10.1098/rsta.2016.0447。
Ooi, R. E. H., Foo, D. C. Y., Tan, R. R., Ng, D. K. S., Smith, R. 2013. 具有自动化目标模型的可持续电力生产部门碳约束能源规划 (CCEP)。工业与工程化学研究，52，9889–9896。





Ooi, R. E. H., Foo, D. C. Y., Tan, R. R. 2014. 面向多周期问题的电力生产部门碳封存改造规划目标定位. Applied Energy, 113, 477–487

Tan, R. R., Ng, D. K. S., Foo, D. C. Y. 2009. 面向可持续电力生产的碳约束规划捏合分析方法. Journal of Cleaner Production, 17(10), 940–944.

Tan, R. R., Ng, D. K. S., Foo, D. C. Y., Aviso, K. B. 2010. 电力部门最优碳封存改造的清晰与模糊整数规划模型. Chemical Engineering Research and Design, 88(12), 1580–1588.

Tan, R. R., Bandyopadhyay, S., Foo, D. C. Y. 2018. 基于生物炭的碳管理网络规划图解捏合分析. Process Integration and Optimization for Sustainability, 2, 159–168.

Thengane, S. K., Tan, R. R., Foo, D. C. Y., Bandyopadhyay, S. 2019. 碳捕集、利用与封存（CCUS）系统目标定位的基于捏合的方法. Industrial & Engineering Chemistry Research, 58, 3188–3198.

![](img/8adab9bc7be9df1b08268a6fdda6ef51_72_0.png)

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

# 基于超结构的数学规划

本章介绍了一种常用的数学规划技术，即用于能源规划问题的 _超结构_ 方法。在过程集成文献的一般语境中，特别是在热集成方面，捏合分析和基于超结构的优化最初被视为竞争的学派；近年来，人们逐渐转向将它们作为互补技术来使用，各有其优缺点（Klemeš 和 Kravanja，2013）。

超结构方法作为第 2–4 章中概述的捏合分析技术的互补工具。超结构是一个包含系统中可能出现的所有结构配置的网络。优化在一步中完成，无需事先知道最优目标；相反，会立即生成一个最优网络。求解模型时，同时确定网络拓扑和流量。这一特点对于处理大型复杂问题很有用。它还允许包含特定问题独有的特定约束。另一方面，此类模型的自动化特性也使其对用户来说不够透明；因此，与捏合分析相比，使用超结构模型进行问题分析并不那么直接。后一种方法更容易产生支持决策的工程洞察。

在碳约束能源规划问题中，它提供了关于能源来源如何与汇匹配的详细分析。对于碳捕集与封存（CCS）的规划，它提供了关于哪些 CO<sub>2</sub> 点源应改造以进行捕集的详细输出。

## 5.1 碳约束能源规划问题的通用线性规划（LP）模型

碳约束能源规划的数学表述采用源-需求匹配问题的形式，如图 5.1 的超结构表示所示（Tan 和 Foo，2007，Pekala 等人，2010）。有趣的是，它与 _材料资源保护网络_ 中的汇-源匹配问题相似（Foo，2012）。如图所示

![](img/8adab9bc7be9df1b08268a6fdda6ef51_74_0.png)

图 5.1 源-需求匹配问题的超结构表示（改编自 Foo，2012）。

如图 5.1 所示，所有能源来源都与需求通过潜在连接相连。连接的实际存在将由数学模型确定。

优化目标可设定为最小化系统的总可再生能源（$F_{RE}$）；后者由分配给单个需求 $j$（$F_{RE,j}$）的可再生能源总和给出，如方程 5.1 所示。

最小化 \( F_{RE} = \sum_j F_{RE,j} \) (5.1)

受约束条件：

\( F_{RE,j} + F_{i,j} = F_{D,j} \quad \forall j \) (5.2)

\( F_{RE,C_{RE}} + \sum_i F_{i,C_S} \le C_{S_j} ... \quad \forall j \) (5.3)

\( \sum_j F_{i,j} + F_{EX,i} = F_{S,i} \quad \forall i \) (5.4)

\( F_{EX,i} \ge 0 \quad \forall i \) (5.5)

\( F_{RE,j} \ge 0 \quad \forall j \) (5.6)

\( F_{i,j} \ge 0 \quad \forall i \forall j \) (5.7)

其中，变量 \( F_{i,j} \) 是从来源 \( i \) 分配到需求 \( j \) 的能量，变量 \( F_{EX,i} \) 是来源 \( i \) 的过剩能量，参数 \( F_{R_i} \) 是来源 \( i \) 可用的能量量，参数 \( F_{D_j} \) 是需求 \( j \) 的能量需求，参数 \( C_{RE} \) 是可再生能源资源的碳强度，参数 \( C_{S_i} \) 是来源 \( i \) 的碳强度，参数 \( C_{D_j} \) 是需求 \( j \) 的碳强度上限。

在此表述中，需求的能量和碳负荷平衡分别由方程 5.2 和 5.3 给出。注意，对于碳中和资源，\( C_{RE} \) 取值为零。还要注意，如果系统中使用了负排放技术（NET，例如带有 CCS 的生物能源），它甚至可以取负值（McLaren，2012）。来源的能量平衡由方程 5.4 给出。假设系统中的所有变量均为非负（方程 5.5–5.7）。此表述是一个线性规划（LP），如果存在解，则保证全局最优解。

与捏合分析方法不同，来源和需求可以以任意顺序纳入模型，而无需根据碳强度考虑特定顺序。同一 LP 模型也适用于能源来源的任何可持续性指标，例如土地和水足迹。1

### 示例 5.1 经典示例的超结构模型（Tan 和 Foo，2007）

重新审视经典示例（Tan 和 Foo，2007），数据见表 2.2。在此例中，三种能源来源可用于三种能源需求，并辅以碳中和（即 \( C_{RE} = 0 \)）和低碳燃料可再生能源（即 \( C_{RE} = 16.5 \) t/TJ）。目标是最小化可再生能源。

该问题使用 MS Excel 求解。超结构在主 Excel 工作表中设置（图 5.2a），而约束在 Solver 中设置（图 5.2b）。注意，超结构的最后两行分别包含从所有来源分配给燃料的总能量和 CO2 负荷。

对于碳中和情况，最小可再生能源和最小过剩能量分别确定为 813,333 和 413,333 TJ（见图 5.3），这与示例 3.2 中使用代数技术确定的结果相同。

同样，对于低碳可再生能源情况（\( C_{RE} = 16.5 \)），最小可再生能源和最小过剩能量分别确定为 1,042,735 和 642,735 TJ（图 5.4）。这些结果也与示例 3.2 中报告的结果相同。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_76_0.png)

图 5.2 示例 5.1 的配置：（a）Excel 电子表格中的超结构和（b）Excel Solver 中的设置。

| | 最小可再生能源 | E_D,j (TJ) | | C_D,j (TJ) | | | 总利用能量 | 过剩能源 |
|---|---|---|---|---|---|---|---|---|---|
| | | 20,000,000 | 20,000,000 | 60,000,000 | | | | | |
| | | 20 | 50 | 100 | | | | | |
| E_S,i (T) | C_S,i (TJ) | F_S,i (TJ) | | | | ΣF_j,i (TJ) | F_ex,i (TJ) | |
| | | | D1 | D2 | D3 | | | |
| 11,000,000 | 55 | 200,000 | 可再生 | D1 | D2 | D3 | | | |
| | | | S1 | 200,000 | 0 | 0 | 200,000 | 0 | |
| 60,000,000 | 75 | 800,000 | S2 | 120,000 | 266,667 | 100,000 | 486,667 | 313,333 | |
| 63,000,000 | 105 | 600,000 | S3 | 0 | 0 | 500,000 | 500,000 | 100,000 | |
| | | ΣF_i,j (TJ) | 1,000,000 | 400,000 | 600,000 | ΣF_ex,i (TJ) | 413,335 | | |
| | | Σ_i F_j,i C_S,i (TJ) | 20,000,000 | 20,000,000 | 60,000,000 | | | | |

图 5.3 示例 5.1 采用碳中和资源的解。

| | 最小可再生能源 | E_D,j (TJ) | | C_D,j (TJ) | | | 总利用能量 | 过剩能源 |
|---|---|---|---|---|---|---|---|---|---|
| | | 20,000,000 | 20,000,000 | 60,000,000 | | | | | |
| | | 20 | 50 | 100 | | | | | |
| E_S,i (T) | C_S,i (TJ) | F_S,i (TJ) | | | | ΣF_j,i (TJ) | F_ex,i (TJ) | |
| | | | D1 | D2 | D3 | | | |
| 11,000,000 | 16.5 | 1,042,175 | 可再生 | D1 | D2 | D3 | | | |
| | | | S1 | 909,091 | 133,644 | 0 | 1,042,735 | 0 | |
| 60,000,000 | 75 | 200,000 | S2 | 90,909 | 109,091 | 100,000 | 252,265 | 542,735 | |
| 63,000,000 | 105 | 600,000 | S3 | 0 | 157,265 | 500,000 | 500,000 | 100,000 | |
| | | ΣF_i,j (TJ) | 1,000,000 | 400,000 | 600,000 | ΣF_ex,i (TJ) | 642,735 | | |
| | | Σ_i F_j,i C_S,i (TJ) | 20,000,000 | 20,000,000 | 60,000,000 | | | | |

图 5.4 示例 5.1 采用低碳资源的解。





## 5.2 部门层面碳捕获系统的通用LP模型

碳捕获的LP模型是碳约束能源规划问题模型的扩展。其形式如下，超结构如图5.5所示。后者在结构上与图5.1中的相似，其中所有能源直接与需求相连，并通过碳捕获设施（R = 1, 2, r）相连。在此通用模型中，每种能源可安装一种给定性能规格（如去除比率、功率损失）的单一类型碳捕获设施。² 优化目标可设定为最小化系统的补偿电力（F_COMP），如方程5.8所示。

```
minimize F_{COMP} = \sum_j F_{COMP, j} (5.8)
```

![](img/8adab9bc7be9df1b08268a6fdda6ef51_77_0.png)

图 5.5 碳捕获系统的超结构。

### 约束条件：

\( F_{COMP,j} + F_{i,j} + \sum_r F_{Ret,i,r,j} = F_{D,j} \quad \forall j \tag{5.9} \\
F_{COMP,CRE} + \sum_i F_{i,C_{S,i}} + \sum_r F_{Ret,r,j} C_{Ret,r} \le F_{D_j} C_{D_j} \quad \forall j \tag{5.10} \\
\sum_j F_{i,j} + \sum_r F_{S,i,r} + F_{EX,i} = F_{S,i} \quad \forall i \tag{5.11} \\
F_{S,i,r} (1-X_r) = F_{Ret,r,j} \quad \forall r; r=i \tag{5.12} \\
C_{Ret,r} (1-X_r) = C_{S,i} (1-RR_r) \quad \forall r \tag{5.13} \\
F_{S,r} \ge 0; F_{Ret,r} \ge 0 \quad \forall r \tag{5.14} \\
F_{EX,i} \ge 0 \quad \forall i \tag{5.15} \\
F_{RE,j} \ge 0 \quad \forall j \tag{5.16} \\
F_{i,j} \ge 0 \quad \forall i \forall j \tag{5.17} \)

其中，变量 \( F_{S,i,r} \) 是源 \( i \) 中待采用捕获技术 \( r \) 进行改造的能源，变量 \( F_{Ret,i,r,j} \) 是来自改造技术 \( r \) 并发送至需求 \( j \) 的能源，参数 \( X_r \) 和 \( RR_r \) 分别是碳捕获技术 \( r \) 的功率损失比率和 \( CO_2 \) 去除比率，而 \( C_{RE} \) 是补偿电力的 \( CO_2 \) 强度，假设其源自可再生能源。

请注意，前三个约束（方程5.9–5.11）是碳约束能源规划问题约束（方程5.2–5.4）的修订形式。方程5.12和5.13中的约束给出了碳捕获技术 \( r \) 的输入与输出关系。系统的所有变量均假设为非负（方程5.15–5.17）。

### 示例 5.2 碳捕获示例的超结构技术（Tan et al., 2009）

菲律宾电力生产部门示例（示例4.1）进行了修订，数据见表4.1。在此案例中，煤炭、石油、天然气和可再生能源用于菲律宾的电力生产部门（总计60 TWh/yr）。该国的总 \( CO_2 \) 排放量估计为31.2 Mt/yr（见表4.1最后一行）。假设 \( CO_2 \) 排放限制（\( m_t \)）设定为15 Mt/yr，则电力生产强度需从0.52 Mt/TWh（=31.2/60 Mt/TWh）降低至0.25 Mt/TWh。为实现此目标，将采用碳捕获系统^3。假设仅使用一种碳捕获技术，其去除比率（RR）为0.85，而其寄生能量损失比率（X）取为0.15。

超结构在Excel电子表格中配置，各约束在其Solver中相应设置，如图5.6a和b所示。请注意，此案例中只有一种能源需求，因此所有改造和未改造的能源均需发送至该需求，且各能源因改造产生的功率损失需在电子表格中予以考虑（图5.5a）。

求解超结构模型，解如图5.7所示。在此案例中，来自石油（S2）和煤炭（S3）电厂的2.82和16.8 TWh/y电力将采用碳捕获系统进行改造。由于功率损失，其最终产出分别从2.4 TWh/y（R2）和14.28 TWh/y（R3）降低（见从上往下第3行）。最小补偿电力（F_comp）确定为0.94 TWh/y。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_79_0.png)

图 5.6 示例5.2的配置：（a）Excel电子表格中的超结构和（b）Excel Solver中的设置。

| 最小补偿电力 | m_TJ (MT/y) | 15 | | | | 总利用能源 | 过剩能源 | |
|---|---|---|---|---|---|---|---|---|
| | C_S (MT/Wth y) | 0.25 | | | | | | |
| C_S (MT/Wth y) F_comp (TWh/y) | F_TJ (TWh/y) | 60.00 | 0.00 | 2.40 | 14.28 | | Sigma_F_PG (TJ) | F_PG,n (TJ) |
| 0 | 2.94 | F_comp | 2.94 | R1 | R2 | R3 | 18.00 | 0.00 |
| 0 | 18 | 储备 | 18.00 | | | | Sigma_F_PG (TJ) | 0.00 |
| 0.5 | 19.2 | S1 | 19.20 | 0.00 | | | 19.20 | 0.00 |
| 0.8 | 6.0 | S2 | 3.18 | | | | 6.00 | 0.00 |
| 1.0 | 16.8 | S3 | 0.00 | | | 16.80 | 16.80 | 0.00 |
| 0.09 | 0.00 | R1 | 0.00 | | | | Sigma_F_PG (TJ) | 0 |
| 0.14 | 2.40 | R2 | 2.40 | | | | | |
| 0.18 | 14.28 | R3 | 14.28 | | 已分配能源总量 | | | |
| | Sigma_F_PG,n (MT/y) | 60 | | 已分配能源的总CO2负荷 | | | |
| | F_S, C_S (MT/y) | 15 | | | | | | |

对应总功率损失。这些值与示例4.3中报告的值相同，后者是使用基于 pinch 的自动靶向模型（ATM）确定的。

## 5.3 电厂层面碳捕获系统的扩展模型

前一节的LP模型适用于部门层面的规划，因为它确定了哪些燃料部门需要采用碳捕获系统进行改造，以满足CO2排放限制。然而，请注意，它不确定哪些特定电厂应被选中进行碳捕获改造。为识别此类电厂，方程5.12中的约束需进行修改，并采用方程5.18的修订形式。

```
\( F_{S,i}(1-X_i)B_i = F_{ret, r,i} \quad \forall r \forall j; r = i \) (5.18)
```

其中，\( B_i \) 是一个二进制变量 {0,1}，当电厂被识别用于碳捕获改造时取值为1，或未被选中时取值为0。此外，添加了方程5.19，以确保一旦电厂被识别用于改造，其电力输出将不再直接发送至能源需求。

```
\( F_{i,j}(1-B_i) + F_{RET, r,i} B_i = F_{S,i} \quad \forall r \forall j; r = i \) (5.19)
```

然而，请注意，在方程5.18和5.19中，二进制变量与连续变量相乘，导致出现双线性项。这一复杂性使得数学模型成为混合整数非线性规划（MINLP）。一般来说，求解此类模型的全局最优解面临计算挑战，并需要专门的全局优化算法。例如，商业优化软件——LINGO 使用基于分支定界的全局优化工具箱来处理此类模型（Gau and Schrage, 2004）。或者，该问题可重新表述为纯整数线性规划（ILP），从而可以轻松求得全局最优解。替代表述超出了本章的范围，但读者可参阅 Tan et al. (2010) 了解详情。

### 示例 5.3 十座电厂案例研究的超结构技术（Tan et al., 2010）

示例4.3中的十座电厂案例研究被重新审视，数据见表4.3。这些电厂的总电力输出为3,100 MW，总CO2排放量为2,490 t/h（见表4.3）。因此，CO2强度计算为0.803 t/MWh（= 2,490 t/h / 3,100 MW）。希望通过碳捕获技术将CO2强度降低至0.355 t/MWh。电厂将采用碳捕获进行改造，以实现此目标。所选碳捕获技术的CO2去除比率（RR）为0.9，寄生能量损失（X）为0.25。假设捕获改造造成的损失将由可再生能源抵消，其平均排放系数为0.1 t CO2/MWh。改造电厂的相对发电成本假设为1.6，而补偿发电的相对成本为1.4。在此案例中，希望最小化补偿电力（使用方程5.8），同时将电力输出的成本上升幅度控制在30%。为考虑成本上升的限制（即，成本上升不应超过30%），需向模型添加一个新约束，即：

```
1.4F_COMP + \sum_i F_{S,i} + 1.6 \sum_r F_{ret,r} \le 1.3 F_D \quad (5.20)
```

其中，$F_D$ 是总电力输出，即3100 MW。

ATM 在 LINGO 中编码如下：

```
min = COMP;
PRICE <= 1.3*3100 ;
PRICE = 1.4*FRE + 1.0*FS + 1.6*FRET ;

!Energy balances for demands;
COMP + FS + FRET = 3100;

FS =
FS1 + FS2 + FS3 + FS4 + FS5 +
FS6 + FS7 + FS8 +
FS9 + FS10 ;

FRET =
FRET1 + FRET2 + FRET3 + FRET4 + FRET5 +
FRET6 + FRET7 + FRET8 +
FRET9 + FRET10;

!CO2 balances for demands;
COMP*0.1 + FSCO2 + RCO2 <= 3100*0.355;

FSCO2 =
(FS1 + FS2 + FS3 + FS4 + FS5)*1 +
(FS6 + FS7 + FS8)*0.5 +
(FS9 + FS10)*0.7 ;

RCO2 =
(FRET1 + FRET2 + FRET3 + FRET4 + FRET5)* CRETCOAL +
(FRET6 + FRET7 + FRET8)* CRETING +
(FRET9 + FRET10)* CRETOIL ;
```





```
CRETCOAL = 1*(1-RR) / (1-X) ;
CRETNG = 0.5*(1-RR) / (1-X) ;
CRETOIL = 0.7*(1-RR) / (1-X) ;

X = 0.25 ;
RR = 0.9 ;
```

```
!Energy balances for sources (assuming no excess energy from all sources) ;
FS1+ FS1RET = 200;
FS2+ FS2RET = 250;
FS3+ FS3RET = 150;
FS4+ FS4RET = 600;
FS5+ FS5RET = 500;
FS6+ FS6RET = 250;
FS7+ FS7RET = 300;
FS8+ FS8RET = 400;
FS9+ FS9RET = 250;
FS10+ FS10RET = 250;
```

```
!Plant(s) to be selected for retrofit;
200*(1 - X) * B1 = FRET1 ;
250*(1 - X) * B2 = FRET2 ;
150*(1 - X) * B3 = FRET3 ;
600*(1 - X) * B4 = FRET4 ;
500*(1 - X) * B5 = FRET5 ;
250*(1 - X) * B6 = FRET6 ;
300*(1 - X) * B7 = FRET7 ;
400*(1 - X) * B8 = FRET8 ;
200*(1 - X) * B9 = FRET9 ;
250*(1 - X) * B10 = FRET10 ;
```

```
FS1*(1-B1) + FS1RET*B1 = 200;
FS2*(1-B2) + FS2RET*B2 = 250;
FS3*(1-B3) + FS3RET*B3 = 150;
FS4*(1-B4) + FS4RET*B4 = 600;
FS5*(1-B5) + FS5RET*B5 = 500;
FS6*(1-B6) + FS6RET*B6 = 250;
FS7*(1-B7) + FS7RET*B7 = 300;
FS8*(1-B8) + FS8RET*B8 = 400;
FS9*(1-B9) + FS9RET*B9 = 250;
FS10*(1-B10) + FS10RET*B10 = 250;
```

```
!To define binary variables;
@bin(B1) ; @bin(B2) ; @bin(B3) ; @bin(B4) ; @bin(B5) ;
@bin(B6) ; @bin(B7) ; @bin(B8) ; @bin(B9) ; @bin(B10) ;

End
```

需要在LINGO中使用全局优化器工具箱，以保证能够为该问题确定全局最优解。该工具箱是一项附加功能，需要单独购买和授权。使用默认的LINGO求解器无法保证找到的解是全局最优解。LINGO求解报告如下所示：

| 变量 | 值 |
|---|---|
| COMP | 412.5000 |
| PRICE | 300.0000 |
| FEE | 0.000000 |
| FS | 1450.000 |
| FRT | 1237.500 |
| FS1 | 0.000000 |
| FS2 | 250.0000 |
| FS3 | 0.000000 |
| FS4 | 0.000000 |
| FS5 | 0.000000 |
| FS6 | 250.0000 |
| FS7 | 300.0000 |
| FS8 | 400.0000 |
| FS9 | 0.000000 |
| FS10 | 250.0000 |
| FRET1 | 150.0000 |
| FRET2 | 0.000000 |
| FRET3 | 112.5000 |
| FRET4 | 450.0000 |
| FRET5 | 375.0000 |
| FRET6 | 0.000000 |
| FRET7 | 0.000000 |
| FRET8 | 0.000000 |
| FRET9 | 150.0000 |
| FRET10 | 0.000000 |
| FSCO2 | 900.0000 |
| RCALL | 1.113333 |
| CRETCOAL | 0.1333333 |
| CRETNG | 0.6666667E-01 |
| CRETOIL | 0.9333333E-01 |
| RR | 0.9000000 |
| X | 0.2500000 |
| FS1RET | 200.0000 |
| FS2RET | 0.000000 |
| FS3RET | 150.0000 |
| FS4RET | 600.0000 |
| FS5RET | 500.0000 |
| FS6RET | 0.000000 |
| FS7RET | 0.000000 |
| FS8RET | 0.000000 |
| FS9RET | 250.0000 |
| FS10RET | 0.000000 |
| B1 | 1.000000 |
| B2 | 0.000000 |
| B3 | 1.000000 |
| B4 | 1.000000 |
| B5 | 1.000000 |
| B6 | 0.000000 |
| B7 | 0.000000 |
| B8 | 0.000000 |
| B9 | 1.000000 |
| B10 | 0.000000 |

LINGO给出的全局最优解表明，最小补偿电力（FCOMP）确定为412.5 MW，其中煤电厂1、3–5，以及油电厂9（由二进制变量值为1指示）将采用碳捕获技术进行改造。这些结果与示例4.3的结果相似（结果摘要见表4.5）。对CO2强度的交叉检查显示，其值已降至0.355 t/MWh（= 1,099.8 t/h/3,100 MW）。

## 延伸阅读

本章中描述的简化源-汇匹配问题可能并不总能反映实际系统中出现的复杂情况。例如，可能会出现时间约束，使得源和汇的运行寿命不完全重合。已开发出考虑时间约束的更先进的混合整数线性规划（MILP）模型（例如，Tapia et al., 2014; Shaik and Kumar, 2018）。在本章中，源-汇匹配过程中的CO2平衡问题以及为考虑改造影响而进行的电力平衡问题是分别处理的。有兴趣的读者可以探索将这些方面统一到单一模型中的方法，如Lee et al. (2014)所述。后者工作中的MILP模型同时考虑了CO2和电力平衡。还为台湾能源部门提出了另一个MILP模型，用于CC技术和低碳能源部署中的复杂决策和成本权衡，这可以在本书第10章中找到。

最近，开发具有CO2储存和利用汇的集成碳捕获、利用与储存（CCUS）模型的优化模型引起了广泛关注。有关规划CCS和CCUS系统的不同数学模型的调查可以在Tapia et al. (2018)最近的一篇论文中找到。

## 参考文献

- Gau, C.-Y., Schrage, L. E. 2004. 基于分支定界的确定性全局优化方法的实现与测试：运筹学应用。收录于 Floudas, C. A., Pardalos, P. (编). 全球优化前沿. Springer, 波士顿, MA, 第145–164页。
- Klemens, J. J., Kravanja, Z. 2013. 热集成四十年：节点分析（PA）与数学规划（MP）。化学工程当前观点 2, 461–474。
- Lee, J.-Y., Tan, R. R., Chen, C.-L. 2014. 碳捕获、利用与储存部署的统一模型。应用能源, 121, 140–148。
- Pekala, L. M., Tan, R. R., Foo, D. C. Y., Jezowski, J. M. 2010. 具有碳足迹约束的最优能源规划模型。应用能源 87(6), 1903–1910。
- Shaik, M.A., Kumar, A. 2018. 碳捕获与储存系统中源-汇匹配的简化模型。工业与工程化学 57, 3441–3442。
- Tan, R. R., Foo, D. C. Y. 2007. 碳约束能源部门规划的节点分析方法。能源 32(8), 1422–1429。
- Tan, R. R., Ng, D. K. S., Foo, D. C. Y. 2009. 可持续电力生产碳约束规划的节点分析方法。清洁生产杂志 17(10), 940–944。
- Tan, R. R., Ng, D. K. S., Foo, D. C. Y., Aviso, K. B. 2010. 电力部门最优碳封存改造的精确与模糊整数规划模型。化学工程研究与设计, 88(12), 1580–1588。
- Tapia, J. F. D., Lee, J.-Y., Ooi, R. E. H., Foo, D. C. Y., Tan, R. R. 2014. 将CO2捕获、利用与储存（CCUS）操作的规划与调度作为条带装箱问题。工艺安全与环境保护, 104, 358–372。
- Tapia, J. F. D., Lee, J.-Y., Ooi, R. E. H., Foo, D. C. Y., Tan, R. R. 2018. CO2捕获、利用与储存（CCUS）系统规划的优化与决策模型综述。可持续生产与消费, 13, 1–15。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_86_0.png)

## 泰勒与弗朗西斯

泰勒与弗朗西斯集团

http://taylorandfrancis.com

# B部分

# 碳管理网络的应用

![](img/8adab9bc7be9df1b08268a6fdda6ef51_88_0.png)

## 泰勒与弗朗西斯

### 泰勒与弗朗西斯集团

http://taylorandfrancis.com

# 中国碳排放节点分析（CEPA）的应用

贾小平  
青岛科技大学  

李志伟  
威特沃特斯兰德大学  

王芳  
青岛科技大学  

本章概述了CEPA及其扩展如何作为中国实际能源规划问题和城市固体废物（MSW）管理的适当工具。将介绍现有CEPA知识的应用和新开发的思想。

## 6.1 概述

近三十年来，中国社会和环境一直在经历快速而剧烈的变化。“生态文明”这一术语在全球话语中变得越来越重要，尤其是在中国（Greene, 2017）。这些变化将对经济发展及其与资源和环境问题（如能源、水以及向空气和水排放）的相互作用产生重大影响。基于50个中国城市的数据，Wang et al. (2019)预测，中国来自化石燃料和工业过程的总排放量将在2030年之前达到13–16 Gt/y CO2的峰值。作为世界上最大的碳排放国，中国的碳管理对可持续增长和全球气候努力具有重大意义。

节点分析最初被开发为一种系统方法，用于在考虑热力学原理的基础上优化工业中的能源使用（Linnhoff et al., 1982）。Tan and Foo (2007) 首先将节点分析的应用扩展到带有碳排放约束的能源部门规划。该方法现在称为CEPA，并已应用于许多国家，


包括爱尔兰、新西兰、美国和中国。这些应用在一篇综述论文（Foo 和 Tan，2016）中进行了调查。CEPA的第一篇中文论文由Jia等人（2009）发表，他们在化工园区进行了碳约束能源规划，遵循Tan和Foo（2007）提出的框架。从那时起，中国研究人员在将CEPA应用扩展到不同工业部门和不同规模方面发挥了关键作用。CEPA的报告可分为以下几类。

- 中文期刊论文

根据详细的文献调查，2009年至2019年间发表了十篇中文期刊论文和两篇中文硕士学位论文。这些论文大多集中在CEPA在不同规模（即建筑面积、区域、省级和国家层面）的能源部门规划中的应用。CEPA方法在不同规模下应用的选定案例列表如表6.1所示。所有这些工作都基于Tan和Foo（2007）开发的方法，并由Jia等人（2009）后来扩展。Zhang和Long（2011）以及Zhu和Gong（2012）的工作在低碳社区能源规划中考虑了可再生能源，基于碳排放减少和有限资源。报告了许多省级碳约束能源规划案例。这些省份包括湖北（Hu，2012）、天津（Yu等人，2014）、江苏（Tang和Liao，2014）、云南（Jiang，2014）和四川（Xiang等人，2016）。在国家层面，Liang和Lu（2015）利用CEPA识别了能源瓶颈，并通过能源替代确定了满足碳排放约束条件所需的碳中和能源最小数量。请注意，中文文献中的大多数作者更喜欢使用“碳点分析”一词，而不是CEPA。

节能减排是应对不断增长的经济所面临的气候变化和能源供应挑战的有效策略。这些论文试图在不同规模上支持节能和碳减排策略。CEPA被用于基于已建立的图形工具（如EPPD）或等效代数工具，确定碳中和或低碳能源资源的目标。

- 国际期刊论文

2009年至2019年间，中国研究人员在国际期刊上发表了四篇论文，如表6.2所示。CEPA的应用进一步从碳约束能源规划扩展到化工行业（Qin等人，2017）、生物质供应链（Li等人，2016）和城市固体废物管理（Jia等人，2018）。

#### 表6.1 中国中文期刊发表的CEPA相关工作（2009–2019）

| 年份 | 部门 | 规模 | 贡献 | 参考文献 |
| :--- | :--- | :--- | :--- | :--- |
| 2009 | 能源 | 工业园区 | 中国第一篇CEPA论文；化工园区碳约束能源规划 | Jia et al. (2009) |
| 2011 | 能源 | 社区建筑面积 | 建筑区域可再生能源规划 | Zhang and Long (2011) |
| 2012 | 能源 | 区域 | 区域能源结构；与数学规划比较 | Yao and Wang (2012) |
| 2012 | 可再生能源 | 社区建筑面积 | 建筑区域可再生能源规划；考虑能源利用边际成本 | Zhu and Gong (2012) |
| 2012 | 能源 | 省级 | 湖北区域能源结构 | Hu (2012) |
| 2013 | 能源 | 区域 | 区域能源结构 | Zhao et al. (2013) |
| 2014 | 能源 | 省级 | 天津区域能源分配；能源供应和碳排放指标确定 | Yu et al. (2014) |
| 2014 | 能源 | 省级 | 江苏能源消费结构优化 | Tang and Liao (2014) |
| 2014 | 能源 | 省级 | 云南能源消费结构优化；集成CCS技术以减少排放 | Jiang (2014) |
| 2015 | 能源 | 国家 | 瓶颈能源用途的识别与解决；中国能源结构优化 | Liang and Lu (2015) |
| 2016 | 可再生能源 | 省级 | 四川可再生能源利用 | Xiang et al. (2016) |
| 2017 | 能源 | 区域 | 区域能源分配优化 | Qi et al. (2017) |

请注意，区域层面可再生能源电力部门的推广仍然受到可用性和可靠性约束的阻碍。Li等人（2016）开发了一种基于图形点分析的方法，用于区域层面的碳约束电力规划和生物质能源供应链综合。工业结构调整和低碳技术改造是政策制定者和工厂同时满足能源需求和碳排放限制的替代方案。Qin等人（2017）提出了

| 年份 | 部门 | 规模 | 贡献 | 参考文献 |
|---|---|---|---|---|
| 2016 | 可再生能源 | 区域 | • 基于生物质供应链点分析的碳约束区域可再生能源电力规划 • 合成最优生物质供应链网络的两步法 | Li et al. (2016) |
| 2016 | 电力 | 国家 | • 电力部门多维点分析 • 对中国电力部门真实环境影响的更完整图景 | Jia et al. (2016) |
| 2017 | 化工行业 | 部门 | • 结合改进的GM(1,1)模型的产品基碳约束能源规划 • 甲醇生产行业的低碳发展 | Qin et al. (2017) |
| 2018 | 固体废物 | 区域 | • 用于城市固体废物管理的混合LCCA和CEPA • 为青岛市2020年和2035年生成优化废物管理结果的不同场景 | Jia et al. (2018) |

针对中国2020年甲醇行业的产品基碳约束能源规划。城市固体废物系统是主要温室气体（GHG）排放源之一。对城市固体废物系统的最优规划将有助于减轻碳排放。Jia等人（2018）为青岛市开发了一种规划碳约束城市固体废物管理系统的综合方法。

在以下章节中，展示了CEPA在中国的两个应用。第一个案例考虑如何利用CEPA在区域规模上最小化生物质供应链的排放。第二个是构建一个低碳排放的城市固体废物系统。

## 6.2 生物质供应链网络综合

可再生能源在中国电力部门发挥着重要作用，尤其是在区域层面。中国潜在可产生约174.4–248.6 Mt/y的干基农作物秸秆（Chen，2016）。据估计，稻草约占总秸秆产量的47%，而麦秸约占25%（Chen，2016）。人们认为，一旦生产农作物秸秆在经济上可行，随着生物质价格上涨，农作物秸秆的供应变化不大。玉米秸秆和麦秸分别可为中国总生物质产量贡献28%和25%（Chen，2016）。一个有前景的选择是在区域规模上将可再生能源整合到能源结构中。对中国莱西县的一个详细案例研究用于展示基于CEPA的方法在区域层面推广可再生能源利用的适用性（Li等人，2016）。

### 6.2.1 方法论

一种基于扩展图形点分析的方法考虑了碳约束区域电力规划和生物质能源供应链综合。首先由CEPA确定最低可再生能源目标。接下来，应用需求驱动方法来合成生物质供应链网络，以满足给定区域的既定目标。区域生物质供应链网络综合框架如图6.1所示，步骤如下（Li等人，2016）。

- 步骤1：通过CEPA识别可再生能源的电力目标。使用EPD来确定一组能源需求的电源最优分配。绘制EPD的详细步骤已在本书第2章中概述。

- 步骤2：通过生物质供应链点分析（BSPA）最小化碳足迹。该区域被划分为许多不同的地理区域。因此，可以估计每个区域的作物种植面积。请注意，只有一种生物质

![](img/8adab9bc7be9df1b08268a6fdda6ef51_93_0.png)

图6.1 区域生物质供应链网络综合程序（Li等人，2016）。



各区域的收集点。然后我们估算各区域的生物质来源数量，并确定不同区域之间的距离。由此，确定了生物质运输的碳足迹。假设生物质分配的碳足迹仅因运输到不同区域而存在；如果生物质在产生的同一区域内利用，则其碳足迹假设为零。各区域的潜在发电量（$P_{elec}$ GWh/y）和碳足迹（$CF$）分别可使用公式 6.1 和 6.2 确定。

```
P_{elec} = M_{bio} \times \lambda \times HLV \times \eta / 3,600 \quad (6.1)
```

```
CF = M_{bio} \times Dist \times CEF_{fuel} \quad (6.2)
```

其中，HLV 是生物质的低热值，单位为 GJ/t；$\eta$ 是电厂的热效率；CF 是碳足迹，单位为 t CO$_2$-e/y；$M_{bio}$ 是生物质数量，单位为 t/y；Dist 是生物质收集点到热电厂的距离，单位为 km；$CEF_{fuel}$ 是碳足迹排放因子，单位为 t CO$_2$-e/(t·km)；$\lambda$ 是收集效率。后者定义为所有区域实际收集的生物质与其全部潜在量的比率。需要注意的是，在本工作中，仅考虑运输过程的碳排放。生物质供应冲击图（BSPD）以累计碳排放对累计发电量绘制，如图 6.2 所示。生物质供应累积曲线（BSCC）构建在 BSPD 之上。一方面，如果生物质的总发电量不足以满足需求（图 6.2 中的虚线），BSCC 可以水平移动以满足需求。左侧的开口是最小外购电量，将由煤炭发电供应。因此，有必要使用更新后的生物质结果重新进行 CEPA。另一方面，生物质发电总量足以供应需求。右侧的开口对应多余能量，由于排放限制无法利用。因此，应从 BSCC 中扣除多余部分。

### 案例研究 1

选定山东省莱西县作为案例研究区域。该县划分为 15 个区域。生物质能源规划数据见表 6.3（Li et al., 2016）。莱西县 2012 年的电力消耗约为 1,700 GWh。预计到 2020 年电力需求将增长至 2,500 GWh。所有 15 个区域的地理数据和潜在生物质数据如表 6.4 所示。在本案例研究中，收集效率（λ）设定为 50%，而热效率（η）固定为 0.3。

在第 1 步中，生物质发电目标确定为 750 GWh/y，如图 6.3 中的 EPDD 所示。接下来，我们将检查收集的生物质数量是否足以达到目标。

所有区域的潜在发电量显示在表 6.4 的第 2 列。需要注意的是，由于生物质类型不同，每个区域的热值也不同。例如，在区域 1 中，区域 1 的生物质总量为 39,136 t/y。生物质的平均热能为 15.23 GJ/t（Li et al., 2016），即特定生物质的热能与其在总生物质中所占百分比的乘积。在将生物质收集效率设定为 50% 的情况下，使用公式 6.1 计算得出的生物质发电量为 24.84 GWh/y（= 39,136 t/y × 0.5 × 15.23 GJ/t × 0.3/3,600）。因此，所有区域的生物质总发电量确定为 470 GWh/y（见最后

| 能源来源 | 排放系数 (ktCO2-e/GWh) | 2012 年电力 (GWh/y) | 2020 年电力 (GWh/y) |
|---|---|---|---|
| 煤炭 | 1 | 1,430 | 1,070 |
| 煤炭（带 CCS） | 0.2 | 0 | 500 |
| 石油 | 0.8 | 180 | 0 |
| 天然气 | 0.5 | 0 | 180 |
| 生物质 | 0 | 90 | 750 |
| 总计 | -- | 1,700 | 2,500 |

表 6-4 莱西县各区域坐标

| 区域 1 | 名称 | 位置 (km, km) | 生物质 (t/y) | 低热值 (GJ/t)² | 区域 2 | 名称 | 位置 (km, km) | 生物质 (t/y) | 低热值 (GJ/t)² |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 王城 | (16, 16) | 39,136 | 15.23 | 9 | 日庄 | (1, 30) | 65,349 | 15.17 |
| 2 | 水集 | (16, 22) | 29,007 | 15.28 | 10 | 南树 | (1, 40) | 48,717 | 15.22 |
| 3 | 姜家路 | (18, 28) | 31,968 | 15.22 | 11 | 鹤头店 | (15, 38) | 57,614 | 15.26 |
| 4 | 古河 | (3, 21) | 43,425 | 15.17 | 12 | 店铺 | (0, 0) | 33,357 | 15.28 |
| 5 | 三垦 | (8, 10) | 28,540 | 15.29 | 13 | 里泉庄 | (20, 0) | 63,669 | 15.17 |
| 6 | 江山 | (16, 2) | 76,520 | 15.19 | 14 | 韦堤 | (0, 20) | 58,026 | 15.22 |
| 7 | 下峪庄 | (10, 1) | 65,147 | 15.14 | 15 | 马连庄 | (5, 42) | 73,036 | 15.28 |
| 8 | 园上南 | (0, 10) | 33,885 | 15.16 | 总计 | -- | -- | 747,396 | -- |

* 数据整理自 Wei（2014）。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_97_0.png)

图 6.3 莱西县 EPPD

表 6.5
情景数据（收集效率 50%）

| 区域 (i) | 潜在数量 (GWh/y) | 区域 2 的碳排放 (t CO2e/y) | 区域 13 的碳排放 (t CO2e/y) |
|---|---|---|---|
| 1 | 24.84 | 5.69 | 15.63 |
| 2 | 18.47 | 0.00 | 15.71 |
| 3 | 20.27 | 4.89 | 21.72 |
| 4 | 27.57 | 13.77 | 28.53 |
| 5 | 18.18 | 9.96 | 10.79 |
| 6 | 48.30 | 36.96 | 8.26 |
| 7 | 41.09 | 34.45 | 15.85 |
| 8 | 21.41 | 16.41 | 18.35 |
| 9 | 41.30 | 26.89 | 56.18 |
| 10 | 30.90 | 27.63 | 52.23 |
| 11 | 36.63 | 22.03 | 53.46 |
| 12 | 21.23 | 21.97 | 16.15 |
| 13 | 40.24 | 34.47 | 0.00 |
| 14 | 36.79 | 22.65 | 39.74 |
| 15 | 46.49 | 40.36 | 78.86 |
| 总计 | 473.72 | 318.13 | 431.46 |

表 6.5 中的条目；需要注意的是，为简化起见，该值已四舍五入）。由于生物质来源主要为农田残留物，因此假设碳排放由其运输网络产生。在本工作中，假设生物质从收集点运输到生物质能源转换厂进行发电。碳排放系数（CEfuel）设定为 0.04 kg CO2/t/km。我们还假设，100 MW 容量的电厂将建在区域 2 或 13，这是因为地方政府有意在这两个区域建设热电厂。因此，在两种情况下，所有其他区域的生物质都需要送往这些区域进行发电。不同区域之间的距离根据表 6.4 中的位置数据获得。使用公式 6.2 确定将生物质运输至区域 2 和 13 的相应碳排放。

由于生物质发电总量为 470 GWh/y，不足以满足 EPPD（图 6.3）所针对的 750 GWh/y 需求。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_98_0.png)

![](img/8adab9bc7be9df1b08268a6fdda6ef51_99_0.png)

图 6.5 莱西县最终最优能源组合图

为满足能源需求，BSCC 需要水平移动，如图 6.4a 和 c 所示。BSCC 到原点的水平距离是净零排放外购能源的目标。图 6.4a 和 c 显示了两种情况下的 BSPD，即生物质从所有区域运送到区域 2 或 13 的电厂。为实现最低碳排放，应选择源曲线的所有部分以满足需求。如图 6.4a 和 c 所示，区域 2 和 13 的运输碳排放分别确定为 318 t CO2-e/y 和 431 t CO2-e/y（由 BSCC 的垂直距离给出）。需要注意的是，这些情况之间的碳排放存在显著差距。因此，从碳排放角度来看，热电厂更适合位于区域 2，因为其碳排放较低。修订后的 EPDD 如图 6.5 所示，表明生物质发电量确定为 470 GWh/y，外购电量为 280 GWh/y（=750–470 GWh/y）。

## 6.3 市政固体废物管理

市政固体废物定义为源自家庭/住宅和商业/商业部门的最复杂的固体废物流。随着持续的工业化和城市化，此类废物的数量


在过去几十年中大幅增加。中国的人均每日城市固体废物（MSW）产生量从1980年的448.3克增加到2014年的653.2克（Gu et al., 2016）。因此，MSW系统是温室气体（GHG）排放的重要来源，以CO2、甲烷（CH4）和一氧化二氮（N2O）的形式贡献了全球约5%的GHG排放。MSW的处置包括收集、运输、分类和回收、填埋处置、堆肥和焚烧。由此可见，合理规划固体废物系统有助于减少城市温室气体排放并实现减排目标。

### 6.3.1 方法论

开发了一种用于MSW管理的混合生命周期碳排放核算（LCCA）/CEPA框架，如图6.6所示。研究的系统边界已被界定以说明工作范围。接下来，介绍了碳排放核算，以获得MSW处理技术的排放量。基于技术发展和主管部门偏好，设计了MSW处理场景，以满足地方政府设定的碳排放目标。

- **MSW系统边界**
MSW管理系统边界考虑了MSW的生命周期。它包括废物的收集和运输、可回收废物的分类、废物焚烧、填埋以及系统的其他阶段。MSW管理中消耗的各种形式能源的生产和运输也会产生GHGs，这些也被考虑在内。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_100_0.png)

图6.6 LCCA/CEPA框架。

- **LCCA** MSW系统被简化为以下阶段：废物的收集和运输、废物分类和回收、填埋、废物焚烧以及能源使用。考虑了该系统中消耗的各种形式能源的生产和运输产生的碳排放。确定了生命周期所有阶段的物料和能源消耗数据以及每个过程的CEFs。Jia et al. (2018) 提出了每个过程的详细碳核算模型。在本研究中，我们将所有GHG排放转换为CO2当量。

- **场景设计** 考虑了七种不同的MSW技术，如表6.6所示。不同类型的固体废物（食物垃圾、金属、玻璃、纸张等）的数量被分配给相应的废物处理技术。处理技术的不同组合会导致不同的碳排放。设置了不同的此类组合场景，以调查2020年和2035年的最佳废物管理方案。在这些场景中，目标是到2020年减少20%的碳排放，到2035年减少45%。随着新选项的出现，增加这些低碳技术的使用将变得重要。

| 技术 | 缩写 | 描述 |
|---|---|---|
| 3R | A1 | 回收和再利用废物以产生新的经济和社会效益。 |
| 填埋（直接排放） | A2 | 使用常规设备进行填埋场运行。填埋气（LFG）未经任何控制释放到环境中。 |
| 填埋（焚烧） | A3 | LFG被捕获并送入炬燃系统。 |
| 填埋（发电，无CCS） | A4 | LFG被捕获并用作燃料发电。 |
| 填埋（发电，有CCS） | A5 | LFG被捕获并用于发电；燃烧产生的CO2排放随后被捕获以进行地质封存。 |
| WtE（无CCS） | A6 | 焚烧过程中产生的废热供应给地区。 |
| WtE（有CCS） | A7 | 焚烧过程中产生的废热供应给地区；燃烧产生的CO2排放随后被捕获以进行地质封存。 |

这些低碳技术。此类技术转变将使实现更低的碳排放目标成为可能。

- CEPA目标定位
在获得每种技术的碳排放后，使用CEPA来优化MSW系统的碳排放。各种处理技术产生一条供应复合曲线，以累计废物量为横轴、累计CO2为纵轴绘制。然后将供应复合曲线的起点和终点之间的连接视为需求复合曲线。 pinch point 是指平均需求复合曲线与供应复合曲线的交点。在pinch point以上，由于排放系数较高，供应复合曲线的悬垂段被移除。

- 碳减排潜力
基于CEPA的结果，在不同场景下分析了不同处理方法产生的碳排放量。此类技术转变将使实现更低的碳排放目标成为可能。推荐了不同废物处理技术的可行组合，以构建决策制定的最佳MSW管理策略。

### 案例研究2

选定青岛市的MSW系统作为案例研究。截至2015年，青岛市城市人口为5,504,000人。2015年共产生2.21 Mt的MSW（Kan, 2017）。青岛市的人均MSW产量约为1.1 kg/d。该量将增长到2020年的3.10 Mt，以及2035年的6.50 Mt（Qu, 2011）。

由于空间限制，未显示LCCA的详细步骤（请参阅Jia et al., 2018）。表6.7汇总了每种技术的碳排放和废物量。第一步是根据升序CEFs构建一组供应复合曲线。需求复合曲线基于总量和减排目标绘制，即基于基准年（2015年）减少20%的碳排放，如图6.7所示。如果要实现碳排放减排目标，则pinch point以上的废物无法得到妥善处理。供应复合曲线的超出段需要被第一条最缓坡度（即A1）替换。如果提议产能超过A1的上限，则将被第二条最缓坡度替换，依此类推，直到满足所有约束。最后，获得满足2020年和2035年减排目标的供应复合曲线。

在减排目标下，2020年的碳排放量为1.53 Mt/y。2020年所有三个场景中碳排放的主要贡献者是A2，占0.85 Mt/y。另一个主要的CO2贡献者是

### 表6.7

| 技术 | 废物x1 (t/y) | 碳排放y1 (t/y) | 废物x2 (t/y) | 碳排放y2 (t/y) |
|---|---|---|---|---|
| A1 | 147,000 | 0 | 886,000 | 0 |
| A5 | 39,000 | 2,000 | 284,000 | 13,000 |
| A7 | 93,000 | 12,000 | 1,235,000 | 272,000 |
| A4 | 837,000 | 109,000 | 2,080,000 | 441,000 |
| A3 | 403,000 | 64,000 | 1,495,000 | 236,000 |
| A6 | 682,000 | 494,000 | 520,000 | 377,000 |
| A2 | 899,000 | 832,000 | - | - |

![](img/8adab9bc7be9df1b08268a6fdda6ef51_103_0.png)

图6.7
满足2015年、2020年和2035年减排目标的复合曲线。

是A6，年产生0.49 Mt。自2015年以来碳排放减少45%，2035年的碳排放量确定为1.05 Mt/y。碳排放贡献从高到低的场景排序如下：A6、A4、A3、A7、A5和A1。其中，A5和A1在图6.7的小块图中显示。由于A6的高强度碳排放，必须降低A6的处理能力，以实现未来更低的碳排放。

## 6.4 结论

CEPA方法在中国特定省份、城市和行业的能源规划及相关问题中做出了良好贡献。这种图形方法的一个重要特征是其能够展示所研究系统的有用洞察。关于中国碳减排，未来可在考虑《巴黎协定》碳排放控制约束的国家能源规划方面投入更多研究努力。此外，可进一步探索的该方法应用是详细考察能源发展与产业转移之间的相互关系。

## 致谢

作者谨感谢中国国家自然科学基金（编号：41771575）提供的资金支持。

## 参考文献

- Chen, X., 2016. Economic potential of biomass supply from crop residues in China. Applied Energy, 166, 141–149.
- Foo, D. C. Y., Tan, R. R. 2016. A review on process integration techniques for carbon emissions and environmental footprint problems. Process Safety and Environmental Protection, 103, 291–307.
- Greene, H., 2017. Ecological civilization and the 19th National Congress of the Communist Party of China. Available at: www.ecozcisties.org/wp-content/uploads/2017/10/Ecological-Civilization-and-19th-Congress-China. Greene-ER-2017-0910.pdf
- Gu, B., Jiang, S., Wang, H., Wang, Z., Jia, R., Yang, J., He, S., Cheng, R. 2016. Characterization, quantification and management of China's municipal solid waste in spatiotemporal distributions: A review. Waste Manage, 61, 67–77.
- Hu, X. 2012. Energy consumption structure optimization of Hubei province based on carbon emission pinch analysis. Master Degree Thesis. Huazhong University of Science and Technology, Wuhan, China.
- Jia, X., Liu, C., Qian, Y. 2009. Carbon emission pinch analysis for energy planning in chemical industrial park. Xian Dai Huagong/Modern Chemical Industry, 29(9), 81–85 (in Chinese).
- Jia, X., Li, Z., Wang, F., Foo, D. C. Y., Tan, R. R., 2016. Multi-dimensional pinch analysis for sustainable power generation sector planning in China. Journal of Cleaner Production, 112, 2756–2771.





- Jia, X., Wang, S., Li, Z., Wang, F., Tan, R.R., Qian, Y. 2018. 城市固体废弃物管理温室气体减缓策略的 pinch 分析：青岛市案例研究。Journal of Cleaner Production, 174, 993–944.

- Jiang, J. 2014. 基于碳排放 pinch 分析的云南省能源结构优化。硕士学位论文。云南财经大学，昆明，中国（中文）。

- Kan, B. 2017. 青岛市城市固体废弃物现状、理化特性及处置方法研究——2004 至 2016 年数据分析。硕士学位论文，青岛大学，青岛，中国（中文）。

- Li, Z., Jia, X., Foo, D. C. Y., Tan, R. R. 2016. 利用 pinch 分析最小化碳足迹：中国区域可再生能源电力规划案例。Applied Energy, 184, 1051–1062.

- Liang, L., Lu, Q. 2015. 基于碳 pinch 分析的中国能源结构优化。Resources Science, 37(2), 291–298（中文）。

- Linnhoff, B., Townsend, D. W., Boland, D., Hewitt, F., Thomas, A., Guy, A. R., Marsland, R. H. 1982. 能源高效利用的过程集成用户指南。化学工程师学会，拉格比。

- Qi, C., Li, T., Liu, J., Zhang, L. 2017. 社区能源规划的区域 pinch 技术优化。Building Energy Efficiency, 45(12), 59–63（中文）。

- Qin, Z., Tang, K., Wu, X., Yu, Z., Zhang, Z. 2017. 基于产品的碳约束能源规划与 pinch 分析：中国可持续甲醇工业。Chemical Engineering Transactions, 61, 103–108.

- Qu, X. Z. 2011. 青岛市城市固体废弃物处理系统生命周期评估。硕士学位论文。青岛理工大学，青岛，中国（中文）。

- Tan, R. R., Foo, D. C. Y. 2007. 碳约束能源部门规划的 pinch 分析方法。Energy, 32(8), 1422–1429.

- Tang, J., Liao, X. 2014. 基于碳 pinch 技术的江苏省能源消费结构优化。Resources Science, 36(12), 2560–2568（中文）。

- Wang, H., Lu, X., Deng, Y., Sun, Y., Nielsen, C. P., Liu, Y., Zhu, G., Bu, M., Bi, J., McElroy, M. B. 2019. 城市特征与增长暗示中国 2030 年前将达 CO2 峰值。Nature Sustainability, 2, 748–754.

- Wei, Q. Y. 2014. 生物质发电秸秆供应链物流成本研究。博士学位论文。中国农业大学，北京，中国，2014（中文）。

- Xiang, B., Yuan, Y., Yang, X., Cao, X., Yu, N. 2016. 基于碳 pinch 分析的四川省可再生能源利用。Refrigeration & Air Conditioning, 30(5), 615–621（中文）。

- Yao, M., Wang, C. 2012. 带碳排放约束的区域能源分配 pinch 分析。Journal of Shanghai Maritime University, 33(3), 58–63（中文）。

- Yu, H., Wang, J., Hu, L. 2014. 碳排放约束下天津市区域能源分配研究：基于碳 pinch 分析。Environmental Pollution & Control, 36(6), 90–95（中文）。

- Zhang, G., Long, W. 2011. 社区能源规划中的碳 pinch 技术研究。载于第 7 届绿色建筑与节能国际会议论文集，北京，第 450–456 页（中文）。

- Zhao, L., Zhang, L., Cang, D., Li, Y., Liu, X. 2013. 节能中碳 pinch 技术的应用。Energy for Metallurgical Industry, 32(2), 3–6（中文）。

- Zhu, Y., Gong, Y. 2012. 考虑可再生能源利用经济性的碳 pinch 分析。Building Energy & Environment, 31(3), 31–34（中文）。

# 印度电力部门碳排放 pinch 分析（CEPA）的应用

Sheetal Jain 和 Santanu Bandyopadhyay

印度理工学院孟买分校

## 7.1 引言

印度作为世界第二人口大国（联合国普查局，2019）和全球增长最快的经济体（Chazen Global Insights，2016），为维持其发展需要大量能源（年均电力消耗约 1,137 亿千瓦时（WorldData.info））。

由于能源需求不断增长，2007–2008 至 2016–2017 年期间复合年增长率（CAGR）为 7.82%（中央统计局，2018），因此对电力部门进行合理规划对于整体可持续发展至关重要。

印度的电力部门长期以来由化石燃料主导，尤其是从 19 世纪至今的煤炭，近年来正转向可再生能源（RES）。

2001 年，印度可再生能源在总装机容量中的占比仅约 2.1%，而到 2018 年已上升至 21.2%（电力部，2019a），增长显著。

化石燃料驱动的经济对国家尤其是对地球带来诸多后果。

2004 年，印度人均 CO2 排放量报告为 1.022 吨/年，到 2014 年因经济增长和生活水平提高，增加至 1.728 吨/年（世界银行，2019）。

除了 CO2 排放（这是全球变暖和气候变化的主要担忧）之外，基于化石燃料的发电还会排放其他有害温室气体（GHG），如甲烷（CH4）和一氧化二氮（N2O）。

这些气体以多种方式影响环境，例如恶化空气质量、破坏历史古迹和遗址、造成酸雨等。

除了与排放相关的问题外，发电、输电和配电的成本效益也是国家关注的重要问题。

基础设施不足和电力分配效率低下导致能源损失，进而使国家面临电力短缺。

印度政府（GoI）制定了不同的政策和框架，为国家提供可持续可靠的电力。

如本章后文所示，为了以成本效益的方式实现可持续性，有必要确定不同燃料来源的最优能源组合，以在考虑各种可持续性指标（例如土地足迹、水足迹、对人类的风险等）的同时尽量减少排放。

这些可持续性指标的问责制在气候变化适应和减缓相关政策的规划中至关重要。

在像印度这样的发展中国家，这一点尤为重要，因为突发洪水、海水入侵、干旱等是气候变化加剧效应下的主要关切。

如前本书所述，碳排放 pinch 分析（CEPA）是一种高效技术，用于优化能源组合，以成本效益的方式提升该部门的整体可持续性。

本章概述了印度电力部门，并重点阐述了该部门因基础设施不足、缺乏发电清洁燃料以及配电系统损耗而面临的本地问题和挑战。

同时也讨论了 CEPA 在印度电力部门背景下的贡献和重要性。

## 7.2 印度电力部门历史

电力最早于 1879 年在加尔各答（英属印度前首都，现称为 Kolkata）引入印度（Das，2009）。

随后在 1880 年代，电力传到了孟买（现称为 Mumbai）的街道上，孟买是当今印度的金融之都（Kale，2014）。

最初，电力仅供应给少数几个城市中心、办公室和港口，而农村地区和村庄仍未通电。

当时发电的主要来源是火电和水电厂。

20 世纪 60 年代后期，核电厂也被引入；然而，核能在发电中的占比始终很小。

政府认识到电力部门对国家经济的影响，因此在独立后（1947 年），改善电力部门成为印度政府（GoI）的主要关注点。

装机容量从 1950 年的 1.7 GW 增加到 1998 年的 89 GW，同期发电量从 5.1 亿千瓦时/年增加到 420 亿千瓦时/年，人均电力消耗从 15 千瓦时/年增加到 338 千瓦时/年（Indian Power Sector.Com，2014）。

尽管电力部门取得了巨大进步，但弥补供需缺口仍然是印度政府面临的重大挑战，如表 7.1 所示。




表 7.1 1992年至2018年印度年度电力供应短缺（电力部，1998，2019b）

| 年份 | 需求量 | 可用量 | 短缺 | (%) | 峰值需求 | 满足的峰值需求 | 短缺 | (%) |
|---|---|---|---|---|---|---|---|---|
| 1992-1993 | 305.3 | 279.8 | 25.5 | 8.4 | 52.8 | 42.0 | 10.8 | 20.5 |
| 1995-1996 | 389.7 | 354.1 | 35.6 | 9.1 | 61.0 | 49.8 | 11.2 | 18.4 |
| 2010-2011 | 861.6 | 788.4 | 73.2 | 8.5 | 122.3 | 110.3 | 12.0 | 9.8 |
| 2015-2016 | 1,114.4 | 1,090.9 | 23.5 | 2.1 | 153.4 | 148.5 | 4.9 | 3.2 |
| 2018-2019 | 1,274.6 | 1,267.5 | 7.1 | 0.6 | 177.0 | 175.5 | 1.5 | 0.8 |

（电力部，1998）。当时印度电力部门面临的其他主要挑战与输配（T&D）损耗、农村地区及超过590,000个村庄的电气化有关（电力部，1998）。

在那个时期，大多数委员会将不同电厂发电所造成的问题（对化石燃料的依赖、污染产生、有害气体排放、环境影响等）视为“待以后解决”的问题（Dubash and Rajan, 2001）。这些问题并非主要关注点，只有在采纳联合国气候变化框架公约（UNFCCC）、京都议定书和巴黎协定（COP21）等国际环境条约后才被重视。这些条约和协定旨在“将大气中温室气体浓度稳定在能够防止人为对气候系统造成危险干扰的水平”（联合国，1992）。随后，印度政府（GoI）认识到在不同领域高效利用能源的重要性，以减少能源生产、传输和利用过程中温室气体排放造成的环境影响。2001年9月，印度政府颁布了《2001年节能法案》（环境与森林部，2004），旨在促进所有领域的能源效率和节能。该法案的一项特色是翻新和现代化旧热电站，以提高其能源效率，从而减少温室气体排放。为了抵消对新电厂的需求，还将重点放在减少T&D损耗上。“印度的煤炭与电力”和“热力发电——最佳实践与未来技术”等会议（环境与森林部，2004）成为讨论印度电力部门可持续性现状与未来的平台。印度于2004年向UNFCCC提交了其初始国家通报（环境与森林部，2004），旨在减少社会不同领域的温室气体浓度。在COP21上，印度政府承诺（国际能源署，2015）：

- 到2030年，将其GDP的排放强度较2005年降低33%–35%。
- 到2030年，在技术转让和低成本国际融资（包括绿色气候基金GCF）的帮助下，实现约40%的非化石燃料能源累计电力装机容量。
- 到2030年，通过增加森林和树木覆盖，创造额外的2.5–3 Gt二氧化碳当量碳汇。
- 通过增强对气候变化易感领域（特别是农业、水资源、喜马拉雅地区、沿海地区、健康和灾害管理）发展计划的投资，更好地适应气候变化。

## 7.3 印度的可再生能源

与能源效率一道，从传统化石燃料向可再生能源（RES）的转型被视为电力部门可持续发展的途径之一。据估计，印度从商业可开发来源的可再生能源潜力约为900 GW，即：102 GW风电（80米桅杆高度）、20 GW小型水电、25 GW生物能源和750 GW太阳能（新能源与可再生能源部，2017）。在《2003年电力法》中，重点是促进电力部门的新能源和可再生能源（第61条），以及为农村地区开发基于可再生能源和其他非常规能源的独立系统的政策框架（第4条）（法律与司法部，2003）。这些政策和法规使印度可再生能源占比从1999年的10.6%（电力部，2000）提升至2009年的9.84%（电力部，2010），并进一步提升至2017年的18.8%（电力部，2018）。不同能源的年度装机容量分布见图7.1（电力部，2019a）。直到2004年，风能一直是发电中唯一的非传统能源。然而，2004年之后，其他RES（不包括大型水电站）通过纳入小型水电项目、生物质气化、生物质发电、城市和

![](img/8adab9bc7be9df1b08268a6fdda6ef51_111_0.png)

图 7.1 印度电力站装机容量（单位：GW）（电力部，2019a,b）。

工业废弃物发电以及风能，在发电方面变得更加多样化。2006年后，太阳能也成为印度发电的一部分。尽管从2001年到2018年装机容量大幅增长（233.75%）（根据图7.1计算），但如表7.1所示，印度仍然是一个电力短缺国家。

## 7.4 政策与方案

印度政府已宣布许多政策，以应对输配损耗、农村电气化的挑战，并确保为国家提供可靠且高质量的电力。印度政府推出的一些相关方案列于表7.2中。尊敬的总理纳伦德拉·莫迪先生（Shri Narendra Modi）在推出“普惠LED与家电为民计划（UJALA）”时表示：“我敦促大家都使用LED灯泡，省钱、省能源，并参与帮助我们的国家。”（能源效率服务有限公司，2019）。除了表7.2中提到的方案外，印度政府还推出了一款名为“TARANG”（输电实时监测与增长应用）的应用程序，用于输电系统的实时监测。

| 序号 | 名称 | 年份 | 目标 |
|---|---|---|---|
| 1 | 德恩达亚尔·乌帕迪亚亚村庄电力计划（DDUGJY）（电力部，2014） | 2014年12月 | • 为1,21,225个未通电村庄供电<br>• 对5,92,979个部分通电村庄进行密集电气化<br>• 为3975万户贫困线以下（BPL）农村家庭提供免费电力连接 |
| 2 | 总理普惠电力每户计划（Saubhagya）（电力部，2017） | 2017年10月 | • 通过提供末端连接，为农村和城市地区所有家庭供电，实现全民家庭电气化 |
| 3 | 乌贾伊电力公司担保计划（UDAY）（电力部，2015） | 2015年11月 | • 跟踪并减少T&D损耗<br>• 通过安装智能电表并允许远程读数来减少电力损耗<br>• 鼓励公众参与减少损耗 |
| 4 | 普惠LED与家电为民计划（UJALA）（能源效率服务有限公司，2019） | 2015年 | • 促进高效照明<br>• 提高对使用高效设备的认识，这些设备可降低电费并有助于保护环境 |

## 7.5 碳排放紧迫性分析

前一节讨论的政策和框架有助于国家为更可持续、更经济、更环保的能源生产和分配制定未来愿景。印度的电力部门在规模和燃料组合方面已经非常多样且变化巨大。此外，诸如“印度制造”等各种政府倡议，在技术、燃料组合和规模方面，对使电力部门更加高效、可靠和多样化施加了额外压力（Buckley and Shah, 2017）。

### 7.5.1 单目标CEPA

除了政府努力，学术界也对能源生产导致的排放水平上升感到担忧。此外，对于像印度这样的发展中国家，对投产配备先进技术以用于排放


减排面临重大挑战。因此，有必要优化现有电厂的能源结构，以满足国家的电力需求，并将排放量控制在规定限值以下。

对于印度，2030年的电力需求预计为2940 TWh（Khosla and Dubash, 2015），排放目标假设为1,420 Mt CO2，相当于0.48 Mt/TWh CO2（=1,420 Mt/2,940 TWh）（Krishna Priya, 2016）。利用代数定向技术（Foo et al., 2008），优化了各种现有电厂的能源结构（表7.3），以满足印度未来的能源需求，如表7.4所示。太阳能光伏（PV）的CO2排放量为0.15 Mt/TWh，资本成本为0.84百万美元/MW，被视为未来电厂的可用资源（Krishna Priya, 2016）。从表7.4可以看出，未来太阳能光伏电厂的能源需求为1,298.51 TWh，所需资本成本为622.57亿美元。

在实际中，除了太阳能光伏外，可能还有许多其他电源来满足未来的能源需求（表7.5）。可以使用现有和未来的电厂，结合Shenoy and Bandyopadhyay (2007)为涉及多种资源的问题开发的优先成本（PC_k，公式7.1）概念，来优化能源结构。

Prioritized cost(PC_k) = (cc_k - C_k) / (C_PV - C_k) (7.1)

其中cc_k和C_k分别代表与第k个电厂相关的资本成本和质量（CO2排放），C_PV代表Pinch质量。优先成本捕捉了资本成本与资源质量之间的权衡。Shenoy and Bandyopadhyay (2007)证明，将第k个资源引入能源结构有助于资本成本最小化。

### 表7.3 现有电厂数据

| 来源 | 限制 (MW) (电力部, 2019c) | CO2排放 (Mt/TWh) (Krishna Priya, 2016) |
| :--- | :--- | :--- |
| 煤炭 | 195,810 | 1.08 |
| 天然气 | 24,940 | 0.45 |
| 柴油 | 640 | 0.65 |
| 核能 | 6,780 | 0 |
| 水电 | 45,399 | 0 |
| 风能 | 36,690 | 0 |
| 太阳能 | 30,070 | 0 |
| 小型水电 (SHP) | 4,610 | 0 |
| 生物质能 | 9,270 | 0.11 |

### 表7.4 印度未来电厂（太阳能光伏）所需容量的确定

| $C_k$ (Mt/TWh) | $\Delta C_k$ (Mt/TWh) | $\Sigma_j F_{D,j}$ (TWh) | $\Sigma_j F_{S,i}$ (TWh) | $F_{Net,k}$ (TWh) | Cum. $F_{Net,k}$ (TWh) | $\Delta E_k$ (Mt) | Cum. $\Delta E_k$ (Mt) |
|---|---|---|---|---|---|---|---|
| 0 | | | 360.15 | 360.15 | 360.15 | | |
| | 0.11 | | | | | 39.62 | |
| 0.11 | | | 56.84 | 56.84 | | | 39.62 |
| | 0.04 | | | | 416.99 | 16.68 | |
| 0.15 | | | 1,298.51 | 1,298.51 | | | 56.3 |
| | 0.3 | | (Fg) | | 1,715.5 | 514.65 | |
| 0.45 | | | 174.78 | 174.78 | | | 570.95 |
| | 0.03 | | | | 1,890 | 56.71 | |
| 0.48 | | 2,940 | | -2,940 | | | 627.66 |
| | 0.17 | | | | -1,049.71 | -178.45 | |
| 0.65 | | | 5.05 | 5.05 | | | 449.21 |
| | 0.43 | | | | -1,044.67 | -449.21 | |
| 1.08 | | | 1,372.24 | 1,372.24 | | | |
| | 8.92 | | | | 327.57 | 2,921.92 | 0 (Cr) |
| 10 | | | | | (Fpv) | | 2,921.92 |

### 表7.5 印度电力部门的未来电源（Krishna Priya, 2016）

| | 限制 (MW) | CO2排放 (Mt/TWh) | 水足迹 (m3/MWh) | 成本 (10^6 $/MW) |
|---|---|---|---|---|
| 煤炭 | NA | 1.08 | 2.56 | 0.56 |
| 核能 | 9,550 | 0.02 | 2.80 | 0.73 |
| 风能 | 47,000 | 0.07 | 0.015 | 1.35 |
| 太阳能光伏 | NA | 0.15 | 0.004 | 0.84 |
| 太阳能热能 | NA | 0.185 | 1.08 | 1.68 |
| 水电 | 148,700 | 0.12 | 5.30 | 0.91 |
| 小型水电 | 15,000 | 0.12 | 5.30 | 1.73 |
| 生物质能 | 19,500 | 0.11 | 1.80 | 0.42 |
| 带碳捕获与封存的煤炭 | NA | 0.10 | 5.03 | 0.73 |

只有当其优先成本低于所有更高质量资源时才可行。所有未来能源的优先成本均使用公式7.1计算，并列于表7.6中，计算所用的Pinch质量（$C_{pn}$）为1.08 Mt/TWh（通过表7.4中最佳质量资源获得）。从表7.6可以看出，生物质能的优先成本最低，其次是核能、带碳捕获与封存的煤炭、水电、小型水电、太阳能光伏、太阳能热能和风能。从表7.5可以看出，生物质能和核能的可增加容量均有限。另一方面，带碳捕获与封存的煤炭没有任何容量

| 来源 | 优先成本，PC，(10^9 $/Mt) |
|---|---|
| 煤炭 | - |
| 核能 | 87.35 |
| 风能 | 1089.88 |
| 太阳能光伏 | 515.54 |
| 太阳能热能 | 1,071.4 |
| 水电 | 216.42 |
| 小型水电 | 411.43 |
| 生物质能 | 70.61 |
| 带碳捕获与封存的煤炭 | 94.48 |

限制。遵循前述程序，119.57 TWh的生物质能（$F_{bio}$）、75.29 TWh的核能（$F_{nuc}$）和1,023.49 TWh的带碳捕获与封存的煤炭（$F_{cl-CCS}$）被加入以完全满足能源需求。每种资源的定向可以单独进行，一次一种，按优先成本的先后顺序。为简洁起见，仅在表7.7中列出了最终定向结果。这些新电厂投产所需的总资本成本确定为109.93亿美元（生物质能8.19亿美元，核能6.97亿美元

| $C_k$ (Mt/TWh) | $\Delta C_k$ (Mt/TWh) | $\Sigma_k F_{D,k}$ | $\Sigma_k F_{S,k}$ (TWh) | $F_{Net,k}$ (TWh) | Cum. $F_{Net,k}$ (TWh) | $\Delta E_k$ (Mt) | Cum. $\Delta E_k$ (Mt) |
|---|---|---|---|---|---|---|---|
| 0 | | | 360.15 | 360.15 | | | |
| | 0.02 | | 75.29 | 75.29 | 360.15 | 7.2 | 7.2 |
| 0.02 | 0.08 | | ($F_{S,k}$) | | 435.44 | 34.84 | 42.04 |
| 0.1 | 0.01 | | 1,023.49 | 1,023.49 | | | |
| 0.11 | | | 56.84 + [119.57 ($F_{bio}$)] | 176.42 | 1,458.93 | 14.59 | 56.63 |
| 0.45 | 0.34 | | 174.78 | 174.78 | 1,635.35 | 556.02 | 612.65 |
| 0.48 | 0.03 | | | -2940 | 1,810.13 | 59.72 | 672.37 |
| | 0.17 | 2,940 | | | -1,129.87 | -188.7 | 483.67 |
| 0.65 | | | 5.05 | 5.05 | -1,124.82 | -483.67 | 0 |
| 1.08 | 0.43 | | 1,372.24 | 1,372.24 | 247.42 | 2206.93 | ($C_{p_k}$) |
| 10 | 8.92 | | | | ($F_{E,k}$) | | 2203.93 |

，以及带碳捕获与封存的煤炭94.77亿美元）。通过引入不同类型的新电厂，与仅使用太阳能光伏的情况相比，资本成本投资可降低82.34%（=（622.57–109.93）/109.93）。

### 7.5.2 多目标CEPA

除了成本效益外，土地足迹、水足迹、能源投资回报率（EROI）和对人类的风险等许多其他可持续性指标（详情见表7.8）在确定能源生产的可持续性方面发挥着重要作用。因此，确定满足国家能源需求、同时兼具经济性和可持续性的不同电厂的最优能源结构至关重要。许多研究人员在这一领域工作，以确定最优能源结构。例如，Chandrayan and Bandyopadhyay (2014)在考虑分离定向问题中的CO2排放限制的情况下，优化了印度交通和工业部门的能源结构成本。Patole et al. (2017)采用多指标Pinch Analysis方法优化能源结构，考虑多种可持续性指标，并使用层次分析法（AHP）将它们合并为单一的可持续性指标；后者利用专家意见来确定一个可持续性标准相对于另一个标准的相对重要性。作者观察到，对于印度电力部门，CO2排放和EROI

### 表7.8 不同可持续性指标及其政策相关性

| 可持续性指数 | 描述（Patole et al. 2017） | 政策相关性 |
| :--- | :--- | :--- |
| 碳足迹 | 衡量能源系统对气候变化的贡献 | • 为气候变化适应和减缓，减少并维持CO2排放 |
| EROI | 衡量系统的能源生产力 | • 提高该部门的生产率<br>• 维持该部门的经济性 |
| 土地足迹 | 衡量能源系统占据的地理面积 | • 管理关于土地征用、复垦和安置的社会问题 |
| 水足迹 | 衡量能源系统造成的水资源压力 | • 避免电厂所在地区的水资源压力<br>• 降低淡水使用强度 |
| 对人类的风险 | 通过污染物、事故等对居民造成潜在危害的定性衡量 | • 避免因排放导致的过早死亡<br>• 避免电厂现场事故 |





对能源结构的影响大于土地足迹、水足迹或对人类的风险。Krishna Priya 和 Bandyopadhyay (2017) 采用 Pinch Analysis 方法优化能源结构，同时考虑水足迹和资本投资等多目标，并将 CO2 排放保持在预定义限值以下。

Krishna Priya 和 Bandyopadhyay (2017) 考虑了现有电厂以及未来发电可用资源，以满足能源需求。由于这是一个多目标优化问题，采用加权和法将多个目标合并为单一目标函数，然后应用 Pinch Analysis 方法为该问题生成 Pareto 最优前沿。此外，由于考虑了多种资源来满足需求，采用了 Shenoy 和 Bandyopadhyay (2007) 开发的优先成本概念，并推导出一种称为多目标优先成本（MOPC）（公式 7.2）的量，用于管理新电厂投产的优先级。

$$\text{MOPC} = \frac{wC_k + (1-w)C_{\Psi_k}}{(C_{PN} - C_k)} \tag{7.2}$$

其中 w 是加权因子，\(\phi_k\) 和 \(\Psi_k\) 是第 k 个资源的两个目标函数，\(C_k\) 和 \(C_{\Psi_k}\) 是与这些目标函数相关的成本系数，\(C_{PN}\) 是 Pinch 质量（使用最佳质量资源获得），\(C_k\) 是与第 k 个资源相关的质量。请注意，本研究的数据采用自 Krishna Priya 和 Bandyopadhyay (2017)。在此案例中，考虑的目标函数是资本成本和水足迹最小化。Krishna Priya 和 Bandyopadhyay (2017) 计算了每个资源的 MOPC，并绘制了 MOPC 与加权因子的图表，以确定资源的优先顺序（图 7.2）。这些直线的交点确定了优先顺序可能发生变化的加权因子。虽然图 7.2 未显示，但在加权因子 w = 0.001 之前，太阳能的 MOPC 最低，因此解决方案仅包含太阳能电厂。之后，直到点 A（w = 0.116），优先顺序为 [风能-太阳能]。然后序列从 A 到 B（0.116 <= w <= 0.154）变为 [风能-太阳能-生物质能]，从 B 到 C（0.154 <= w <= 0.263）变为 [风能-太阳能-核能-生物质能]。同样，得到了所有优先顺序，并生成了 Pareto 最优前沿（图 7.3）。

图 7.3 中的 Pareto 最优前沿由六个唯一点组成。从图 7.3 可以看出，如果目标仅是最小化资本成本，带碳捕获和封存（CCS）的煤炭和生物质能发挥着重要作用，然而，随着目标转向水足迹最小化，风能和太阳能开始发挥作用。当目标更侧重于水足迹最小化时，带 CCS 的煤炭从能源结构中被淘汰，太阳能接管。可以从图 7.3 得出结论，带 CCS 的煤炭和太阳能是能源结构中的主要贡献者。改进这两项主要技术的成本效益和水足迹削减，对印度电力部门可能具有重要意义。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_118_0.png)
图 7.2 资源优先级与加权因子图表（Krishna Priya 和 Bandyopadhyay，2017）。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_118_1.png)
图 7.3 印度电力部门的 Pareto 最优前沿（Krishna Priya 和 Bandyopadhyay，2017）。

这些研究工作可以作为印度政府（GoI）决策信息和实施新政策及框架的基础，以促进印度电力部门的可持续发展。考虑到印度电力部门复杂多样的性质，需要更加现实、复杂和具体的研究来关注印度电力部门的可持续性，该研究应结合学者的专业知识和政府官员的实施知识。

## 7.6 结论

像印度这样的发展中国家以化石燃料为主导的电力部门，通过增加 CO2 排放并进而加剧全球变暖，对全球可持续性构成严重威胁。印度政府（GoI）意识到基于化石燃料的电力部门的后果，并实施了各种政策和框架，通过强调能源效率并在该部门引入可再生能源来减少化石燃料造成的排放。可再生能源的快速增长以及对当前化石燃料电厂的改造，有助于为国家提供负担得起、可靠且可持续的电力。结论认为，除了可负担性和减排外，还有许多因素影响电力部门的可持续性，例如土地足迹、水足迹、EROI、对人类的风险等。还观察到，不断发展的经济需要可再生能源占有更大的份额，并关闭现有的燃煤电厂，以实现其可持续存在。此类基于科学研究的观察，加上政府官员的实践经验和知识，有助于政策制定者决策，从而促进可持续性。

## References

- Buckley, T., Shah, K. 2017. 印度电力部门转型。能源经济与金融分析研究所。http://ieefa.org/wp-content/uploads/2017/11/India-Electricity-Sector-Transformation_Nov-2017-3.pdf。访问日期：03-10-2019。
- 印度统计与方案实施部中央统计局，2018年。能源统计。http://mospi.nic.in/sites/default/files/publication_reports/Energy_Statistics_2018.pdf。访问日期：12-07-2019。
- Chandrayan, A., Bandyopadhyay, S. 2014. 资源分配网络成本最优分离目标。清洁技术与环境政策，16(3)，455–465。
- Chazen 全球洞察，2016年。为什么印度是地球上增长最快的经济体。经济与政策，思想与洞察。哥伦比亚商学院。www8.gsb.columbia.edu/articles/chazen-global-insights/why-india-fastest-growing-economy-planet。访问日期：12-07-2019。
- Das, S. 2009. 让光明降临。电讯报。www.telegraphindia.com/states/west-bengal/let-there-be-light/cid/256015。访问日期：12-07-2019。
- Dubash, N. K., Rajan, S. C. 2001. 印度电力部门改革的政治。http://pdf.wri.org/power_politics/india.pdf。访问日期：12-07-2019。
- 能源效率服务有限公司，2019年。关于 UJALA。https://eeslindia.org/content/rai/eesl/en/Programmes/UJALA/About-UJALA.html。访问日期：12-07-2019。
- Foo, D. C. Y., Tan, R. R., Ng, D. K. S. 2008. 使用级联分析技术进行碳和足迹约束的电力部门规划。能源，33(10)，1480–1488。
- 印度电力部门网站，2014年。印度电力部门历史。http://indianpowersector.com/home/about/overview/。访问日期：12-07-2019。
- 国际能源署，2015年。印度向巴黎协定提交的国家自主贡献（NDC）。https://www4.unfccc.int/sites/ndcstaging/PublishedDocuments/India%20First/INDIA%20INDC%20TO%20UNFCCC.pdf。访问日期：12-07-2019。0015yJlRWjRwnYyi-PGEgaHJjZl0jy-LSG92ZTWy7TvgJnJxCwOy-A8YS8ocmVm1P5vc9SaWNpZXZhbGlmb3JtWZFzdXl9ciBpbWFnZSJdLAJWZyFvcGRuZBNWZFzdXlzcwYT4gJhjcXv。访问日期：05-08-2019。
- Kale, S. 2014. 电气化印度：发展的区域政治经济学。斯坦福大学出版社。
- Khosla, R., Dubash, N. K. 2015. 印度的 INDC 对印度电力未来意味着什么？政策研究中心：气候倡议博客。https://cprclimateinitiative.wordpress.com/2015/10/15/what-does-indias-indc-imply-for-the-future-of-indian-electricity/。访问日期：17-09-2019。
- Krishna Priya, G. S. 2016. 碳约束电力部门规划。博士论文。印度孟买理工学院，印度。
- Krishna Priya, G. S., Bandyopadhyay, S. 2017. 多目标 Pinch 分析。资源、保护与回收，119，128–141。
- 印度环境与森林部，2004年。印度向联合国气候变化框架公约提交的首次国家通信。https://unfccc.int/resource/docs/natc/indnc1.pdf。访问日期：12-07-2019。
- 印度法律与司法部，2003年。2003年电力法。www.cercind.gov.in/Act-with-amendment.pdf。访问日期：12-07-2019。
- 印度新能源与可再生能源部，2017年。年度报告，2016-2017。https://mnre.gov.in/file-manager/annual-report/2016-2017/EN/pdf/1.pdf。访问日期：05-08-2019。
- 印度电力部，1998年。年度报告，1997-98。https://powermic.nic.in/sites/default/files/uploads/Annual_Report_1997-98.pdf。访问日期：12-07-2019。
- 印度电力部，2000年。年度报告，1999-2000。https://powermic.nic.in/sites/default/files/uploads/Annual_Report_1999-00_English.pdf。访问日期：12-07-2019。
- 印度电力部，2010年。年度报告，2009-2010。https://powermic.nic.in/sites/default/files/uploads/Annual_Report_2009-10_English.pdf。访问日期：12-07-2019。





印度政府电力部，2014年。办公室备忘录，德因达亚尔·乌帕迪亚亚格拉姆吉约蒂计划。https://powermin.nic.in/sites/default/files/uploads/Deendayal_Upadhyaya_Gram_Jyoti_Yojana.pdf。2019年7月12日访问。

印度政府电力部，2015年。办公室备忘录，UDAY（乌杰瓦尔配电公司担保计划）方案，用于电力分配公司的运营和财务扭转。https://powermin.nic.in/files/uploaded/Ujwal_Ujjwal_Scheme_for_Operational_and_Financial_Turnaround_of_power_distribution_companies.pdf。2019年7月12日访问。

印度政府电力部，2017年。办公室备忘录，总理萨哈杰·比利·哈尔·加尔计划（SAUBHAGYA）。https://powermin.nic.in/sites/default/files/webforms/notices/OM_SAUBHAGYA_SIGNED_COPY.pdf。2019年7月12日访问。

印度政府电力部，2018年。年度报告，2017-2018。https://powermin.nic.in/sites/default/files/uploads/MOP_Annual_Report_Eng_2017-18.pdf。2019年7月12日访问。

印度政府电力部，2019a。年度报告（按年份）。https://powermin.nic.in/en/content/annual-reports-year-wise-ministry。2019年7月12日访问。

印度政府电力部，2019b。电力部门一览（全印度）。https://powermin.nic.in/en/content/power-sector-glance-all-india。2019年7月12日访问。

印度政府电力部，2019c。电力部门执行摘要，2019年3月。中央电力管理局。http://cea.nic.in/reports/monthly/executivesummary/2019/exe_summary-03.pdf。2019年9月17日访问。

Patole, M., Bandyopadhyay, S., Foo, D. C., Tan, R. R. 2017。基于多指标 pinch 分析的能源部门规划。《清洁技术与环境政策》，19(7)，1967–1975。

Shenoy, U. V., Bandyopadhyay, S. 2007。多资源目标设定。《工业与工程化学研究》，46(11)，3698–3708。

世界银行，2019年。CO2排放量（每人公吨）。https://data.worldbank.org/indicator/EN.ATM.CO2E.PC?locations=IN&most_recent_year_desc=false。2019年7月12日访问。

联合国，1992年。联合国气候变化框架公约。http://unfccc.int/files/essential_background/background_publications_htmlpdf/application/pdf/conveng.pdf。2019年7月12日访问。

联合国人口普查局当前人口，2019年。www.census.gov/popclock/print.php?component=counter。2019年7月12日访问。

WorldData.info，印度能源消耗。www.worlddata.info/asia/india/energy-consumption.php。2019年7月12日访问。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_122_0.png)

泰勒与弗朗西斯

泰勒与弗朗西斯集团

http://taylorandfrancis.com

# 阿拉伯联合酋长国（UAE）多时期电力规划

Xiao Yien Lim and Shivakumar Tarun

Heriot-Watt University Dubai Campus

阿拉伯联合酋长国（UAE）是一个由七个酋长国组成的国家，即阿布扎比、迪拜、沙迦、乌姆盖万、阿治曼、拉斯海马和富查伊拉。位于中东地区，该地区以其巨大的化石燃料储量而闻名，UAE目前是世界石油和天然气探明储量第八大国（BP，2018）。由于近年来经济和人口快速增长，UAE的能源需求迅速攀升。UAE的电力生产主要来自天然气，这占该国CO2排放量的很大一部分。由于该地区淡水稀缺，部分能源也用于生产饮用水。考虑到电力与水之间的关联，UAE面临的挑战将更加复杂。平衡国家发展的可持续增长与气候变化风险是本章的重点。UAE电力生产采用了到2050年的多时期规划策略。

## 8.1 UAE能源系统及未来能源计划概览

UAE供电中超过98%由天然气提供，其余由石油提供（UAE能源与工业部，2016年）。UAE的人均能源和电力消耗量在全球排名第14位，年人均用电量达11 MWh，而世界平均水平为3 MWh（世界银行，2019年）。过去10年来，该国电力生产能力显著扩大，截至2016年已安装28.7 GW以满足电力峰值需求；后者通常发生在夏季（UAE能源与工业部，2016年）。根据国际能源署，UAE的碳排放量在2000年至2010年间增长了惊人的63%。如果这一趋势不立即遏制，将危及该国乃至整个地区的整个生态系统（UAE能源与工业部，2015年）。图8.1显示了UAE温室气体（GHG）排放的构成，其中最大排放来自能源部门，而农业贡献最少。在能源部门内，电力和热力生产占碳排放量的约41%，其余由交通、石油和天然气精炼、制造业及其他部门贡献（UAE能源与工业部，2018年）。另一方面，化石燃料通过石油和天然气出口为该国经济提供重要收入。自2010年以来，UAE已成为天然气净进口国，因为该国需求开始超过其国内天然气产量。这一趋势与其他附近的海湾合作委员会（GCC）国家（包括科威特和巴林）类似，原因是国内天然气短缺（IRENA，2015；Eveloy and Gebreegziabher，2019）。这导致了上述国家对天然气价格波动及相关能源安全问题的担忧。

化石燃料的有限性以及削减国家CO2排放的雄心驱使UAE多样化其能源资源。这促成了到2021年实现27%清洁能源的国家目标，以及到2050年提高至50%的目标（UAE能源与工业部，2017年，2018年）。在这方面，清洁能源目标将主要由太阳能和核能支持。该地区首座核电站预计将于2020年建成，四座反应堆总输出功率为5.6 GW，以满足该国25%的电力需求（Treyer and Bauer，2016；UAE能源与工业部，2016年）。随着太阳能电池板价格下降和太阳辐射丰富，太阳能生产将在2050年前主导该国的清洁能源组合。最近的报告表明，目前有三倍的装机容量正在建设和审查中，其中包括拉斯海马的1.2 GW Barjeel项目、总装机容量5,000 MW的Mohammad Bin Rashid Al Maktoum太阳能公园以及1,177 MW的Noor Abu Dhabi（The National，2019；迪拜电力和水务局，2019；Khaleej Times，2019）。UAE的清洁能源目标被认为在应对气候变化方面是现实的，并且在经济上可行，因为间歇性太阳能资源可以通过现有的（联合循环）燃气电厂加以克服和支持，以确保电网的电力稳定性和可靠供应（Treyer and Bauer，2016）。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_124_0.png)

图8.1 按子部门划分的UAE CO2排放量（UAE能源与工业部，2018年）。

## 8.2 多时期碳约束能源规划

考虑到UAE当前及预计的能源、经济和环境背景，本文使用多时期ATM（Ooi et al.，2014）展示了2021年至2050年的概念性未来UAE电力生产情景。本工作是对Lim et al.（2018年）UAE电力生产部门CEPA的扩展。指定年份的能源来源列于表8.1中，包括天然气、可再生能源、核能以及与CCS集成的煤炭。此类潜在未来电力组合情景的选择是基于UAE各种最近出版物和统计数据的信息（Eveloy and Gebreegziabher，2019；Treyer and Bauer，2016；Lim et al.，2018；UAE能源与工业部，2016年）。

值得注意的是，本案例研究选取了三个时间间隔，每个间隔为10年，即T₁（2021–2030年）、T₂（2031–2040年）和T₃（2041–2050年）。各时间间隔结束时的中间排放限值Cₜ假设为115、125和125 Mt/y，与先前出版物保持一致，以将排放量降低至2012年的62 Mt CO₂-e水平（Lim et al.，2018年）。考虑到CCS技术和效率的学习曲线，在后期年份实现更高的减排也是合理的。2.4 GW的新清洁煤电厂将在2030年开始运行时配备CCS；因此，其CO₂强度设定为0.22 kg CO₂/kWh（Allen，2011；UAE能源与工业部，2016年）。核能的排放因子固定为0.01 kg CO₂/kWh，以考虑此类系统的少量GHG排放。由于替代可再生能源潜力有限，并假设基于现有UAE计划不再扩大计划中的核能和煤炭装机容量，燃气电厂将不得不改造CCS以满足排放限值。选择了0.80的去除率（RR）和0.15的能量损耗率（X）（Tan et al.，2009年）。





表 8.1 阿联酋案例研究的能源生成和 CO2 排放数据

| 能源来源 | 燃料，F_s,i (TWh/y) | CO2 强度，C_s,i (Mt/TWh) | CO2 排放，E_s,i (Mt/y) |
|---|---|---|---|
| T1 (2021-2030) | | | |
| 可再生能源 | 16.0 | 0 | 0.0 |
| 核能 | 45.2 | 0.01 | 0.5 |
| 煤炭-CCS | 18.6 | 0.22 | 4.1 |
| 天然气 | 186.3 | 0.61 | 113.6 |
| 总计 | 266.1 | | 118.2 |
| T2 (2031-2040) | | | |
| 可再生能源 | 95.5 | 0 | 0.0 |
| 核能 | 45.5 | 0.01 | 0.5 |
| 煤炭-CCS | 18.2 | 0.22 | 4.0 |
| 天然气 | 295.4 | 0.61 | 180.0 |
| 总计 | 454.5 | | 184.7 |
| T3 (2041-2050) | | | |
| 可再生能源 | 341.6 | 0 | 0.0 |
| 核能 | 46.6 | 0.01 | 0.5 |
| 煤炭-CCS | 18.6 | 0.22 | 4.1 |
| 天然气 | 369.5 | 0.61 | 225.4 |
| 总计 | 776.4 | | 230.0 |

本书第 4 章介绍了用于碳捕获目标的 ATM 基础。在本章中，ATM 被设定为在整个规划期（即 T1 至 T3）内，由于碳捕获改造过程中的损耗，最小化整体补偿功率 F_COMP（参见公式 8.1）。

```
Minimum F_{COMP} = \sum_i \sum_t F_{Ret,i,t} X_i (8.1)
```

求解 ATM 模型的约束条件如下。

能源来源的原始能源输出（F_s,i）和待改造的能源输出（F_Ret,i）位于各自的强度水平。添加约束条件，以确保待改造能源的量取非负值（公式 8.2），并受其最大输出值限制（公式 8.3）：

```
F_{Ret,i,t} \ge 0 \forall i,t (8.2)
```

```
F_{Ret,i,t} \le F_{s,i,t} \forall i,t (8.3)
```

为确保改造按逻辑时间顺序进行，如公式 8.4 所示：

```
F_{Ret,i,t+1} \ge F_{Ret,i,t} \quad \forall i \forall t (8.4)
```

考虑 CCS 改造后，每个水平 k 的净能量（$F_{Net,k,t}$）可使用公式 8.5 和 8.6 计算，如下所示：

```
F_{NS,k,t} = \begin{cases} F_{S,i,t} + F_{Ret,i,t}(1 - X_i) \\ F_{S,i,t} - F_{Ret,i,t} \end{cases} (8.5)
F_{Net,k,t} = F_{NS,k,t} - F_{P,t} \quad \forall k \forall t (8.6)
```

功率级联使用公式 8.7 形成：

```
\delta_{k,t} = \begin{cases} 0 & k = 0 \\ \delta_{k-1,t} + F_{Net,k,t} & k \ge 1 \end{cases} \quad \forall t (8.7)
```

CO$_2$ 级联使用公式 8.8 和 8.9 形成：

```
\varepsilon_{k,t} = \begin{cases} 0 & k = 1 \\ \varepsilon_{k-1,t} + \delta_{k-1,t} \Delta C_{k-1,t} & k \ge 2 \end{cases} \quad \forall t (8.8)
\varepsilon_{k,t} \ge 0 \quad \forall k \forall t (8.9)
```

为实现到 2050 年达到 2012 年水平（62 Mt CO$_2$-e）的 CO$_2$ 排放限额，必须实现 1678 Mt/y 的 CO$_2$-e 减排量（= 230–62 Mt CO$_2$-e）。该模型以公式 8.1 为目标求解，受公式 8.2–8.9 的约束条件限制。图 8.2 中的 ATM 显示了基于预设排放限额、代表 2021–2050 年期间的燃气电厂 CCS 改造规划场景结果。用于补充 CCS 改造过程中的能量损失的整体补偿功率（$F_{Comp}$）确定为 15.6 TWh/y，分别由间隔 T$_1$（0.9 TWh/y）、T$_2$（18.3 TWh/y）和 T$_3$（32.3 TWh/y）贡献。在间隔 T$_4$ 中，燃气电厂产生的 6.5 TWh/y 电力计划进行 CCS 改造，该数值在间隔 T$_5$ 和 T$_6$ 中分别增加至 122.3 和 215.1 TWh/y。相应的改造需求已从 T$_4$ 的 3% 上升至 T$_6$ 的 41% 和 T$_9$ 的 58%，因为后期年份更大的电力生产导致更多 CO$_2$ 排放。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_128_0.png)

## 8.3 能源-水耦合考量

由于气候干旱且淡化过程需要大量能源投入，阿联酋的水和电力紧密相互关联。淡化水用于家庭和工业需求，而地下水主要用于农业部门（Treyer and Bauer, 2016）。淡化水所需的能量与源水的盐度和所采用的技术成正比。阿联酋常用的淡化技术包括多级闪蒸（MSF）、多效蒸馏（MED）和反渗透（RO）。前两种方法是基于热能的过程，其中能量用于水的蒸发和冷凝，因此既需要热能也需要电能。另一方面，RO 仅消耗电能，其中使用薄膜在高压下允许水从盐水侧渗透。阿联酋超过 80% 的饮用水通过热能过程产生，因为它们利用电力生产过程中的废热，因此与电厂相连（IRENA, 2015）。

图 8.3 展示了阿联酋广泛采用的联合循环电力和水联合生产厂的示意图。联合循环将两个动力循环（布雷顿循环和朗肯循环）连接在一起，使第一个循环的废热作为第二个循环的输入，以提高整体热效率。涡轮机输出的低压蒸汽随后可用于海水淡化循环中的低压工艺。Siddiqi 和 Anadon 估计，阿联酋约有 22% 的总电能用于淡化目的（Siddiqi and Anadon, 2011）。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_129_0.png)

图 8.3 联合循环电力和淡化水联合生产厂（Shahzad et al., 2019）。

电力生产会消耗水。据报道，过去几年电力和热能生产的全球水足迹显著增加，主要是由于总能源需求增加以及将生物质作为能源的利用（Griffiths, 2017; Mekonnen et al., 2015）。预计这一趋势将持续上升，对有限的淡水资源造成额外压力，尤其是在淡水供应稀缺的海湾合作委员会（GCC）地区。电力生产中的水需求因燃料类型、发电技术以及冷却系统而异，如表 8.2 所示。风能、太阳能等可再生能源的用水量相对低于燃煤和核电厂。像联合循环这样的先进化石燃料技术由于热效率更高，水强度较低，而 CCS 改造会增加水足迹惩罚，因为 CO2 吸收需要大量冷却水（Fricko et al., 2016; Lim et al., 2018）。使用图 8.2 中的 ATM 结果，阿联酋电力生产各间隔的水需求 Wi 使用公式 8.10 计算。

```
Wi = Σi WFuel,i · (1 − Xi) + WFs,i   ∀t   (8.10)
```

其中 Wi 表示每种燃料来源的水强度。

因此，随着更多 CCS 技术集成到燃气电厂以满足 CO2 限值，电力生产所需的水量分别为间隔 T1 的 232 km³、T2 的 374 km³ 和 T3 的 506 km³。

表 8.2
电力生产水强度数据（Lim et al., 2018）

| | 水强度，Wi，(km³/TWh) |
|---|---|
| 可再生能源 | 0.1 |
| 核能 | 2.5 |
| 煤炭-CCS | 2.0 |
| 天然气 | 0.4 |
| 天然气-CCS | 1.4 |

目前，阿联酋仍在很大程度上依赖天然气联合生产来发电和生产淡化水。随着人口增长、水电需求增加以及淡水供应减少，阿联酋正变得越来越容易受到未来能源-水耦合所带来挑战的影响。转向阿联酋低碳排放电力部门将深刻影响水务部门，因为热电厂发电减少会导致废热减少，从而减少淡化水生产。这一水资源缺口需要通过新建反渗透（RO）厂，或通过利用太阳能或地热能低品位热能的新多效蒸馏（MED）厂来弥补（IRENA, 2015; UAE Ministry of Energy & Industry, 2016）。随着可再生能源、核能以及 CCS 改造厂共同承担未来能源角色，将水资源约束规划纳入阿联酋可持续电力生产至关重要。

## 8.4 碳和水约束能源规划的多周期考量

鉴于阿联酋强大的能源-水关联，图 8.4 展示了在纳入水资源约束的电力部门规划扩展，其前提是允许 CO2 负荷在时间间隔之间转移，同时在规划期结束时（即 2050 年）实现相同的目标 CO2 排放限值。因此，公式 8.8 修订为如下公式 8.11：

```
\(\varepsilon_{k,i} = \left\{ \begin{array}{ll} 0 & k=1 \\ \varepsilon_{k-1,i} + \delta_{k-1,i}\Delta C_{k-1,i} \pm CB_{k-1,i} & k \ge 2 \end{array} \right. \quad \forall t\) (8.11)
```

其中 \(CB_{k-1,i}\) 表示时间间隔之间转移的碳负荷。在此情况下，正值（+）表示碳负荷从较早时间转移到较晚时间间隔，而负值（-）则表示反向转移。

在此场景中，电力生产的总水耗被限制为前一时间间隔的最大 30%，以节约这个石油丰富但水资源稀缺国家的水资源（参见公式 8.12）。可假设水需求的这一变化对电力需求的影响可忽略不计。

```
\(W_t \le 1.3 \times W_{t-1} \quad \forall t\) (8.12)
```

ATM 以公式 8.1 为目标求解，受公式 8.2–8.7 和 8.9–8.12 的约束条件限制，结果如图 8.4 所示。在此情况下，整体补偿功率（$C_{comp}$）为 51.6 TWh/y，分别由间隔 $T_1$（9.9 TWh/y）、$T_6$（16.0 TWh/y）和 $T_5$（25.7 TWh/y）贡献。图 8.4 还显示，在间隔 $T_1$ 中进行了更大规模的改造，即 66 TWh/y，而与未考虑水资源约束的早期场景（图 8.2）中的 6.5 TWh/y 相比。在 $T_5$ 中，CO2 排放量记录为 86 Mt/y，低于允许的 115 Mt/y 水平。





| 索引 | 数值 |
|---|---|
| 1 | 0.008 |
| 2 | 0.009 |
| 3 | 0.014 |
| 4 | 0.414 |
| 5 | 0.414 |
| 6 | 0.228 |
| 7 | 0.375 |
| 8 | 0.032 |
| 9 | 0.008 |
| 10 | 10 |

图 8.4 阿联酋电力生产部门考虑水能纽带的 ATM 结果。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_132_0.png)

（参见图 8.5），相应的水用量为 278.6 km³。在 T2 和 T3 两个区间均发现了相反趋势，即电力部门所需水量减少，但由于水资源限制比碳限制更严格，碳排放增加至 132.5 Mt/y（T2）和 146.5 Mt/y（T3）（参见图 8.5）。因此，T1 中燃气电厂产生的 106.9 TWh/y 电力拟进行 CCS 改造，T3 中边际增加至 171 TWh/y。T1 的水用量计算为 362.1 km³，T3 为 470.8 km³，分别比图 8.2 中的数值边际增加 2% 和下降 13%，图 8.2 中仅将 CO2 排放作为主要关注点。换句话说，在此最优策略中，T1 和 T3 的碳负荷借项分别为 75 Mt/y 和 21.5 Mt/y，由来自 T1 的 29 Mt/y 碳信贷弥补。因此，整个规划期内 CCS 改造电厂的最终分布份额已变为 T1 35%、T2 36% 和 T3 46%，与碳约束情景相比，改造计划的增量更为渐进。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_133_0.png)

图 8.5 T1 至 T3 区间 (a) CO2 排放和 (b) 水足迹对比图。

## 8.5 结论

阿联酋已制定 2050 年国家能源计划，旨在从传统的燃料基础能源转向包括太阳能和核能在内的固有低碳足迹能源，以实现环境目标。为有效减少温室气体排放，除采用核能和可再生能源技术外，天然气电厂还需同步实施碳捕获与封存（CCS）。第 8.2 节讨论的碳约束电力规划显示，2031 年至 2050 年（即 T1 和 T2 区间）将实施大规模 CCS 改造（超过 90%）。然而，将 CCS 整合到电力生产系统中对区域水资源利用和管理具有重要影响。因此，在将第 8.4 节所述相同背景下纳入水资源约束的考量后，观察到 CCS 改造分布更为均匀，其中 30% 将在 2030 年前的第一个区间实施，后两个区间各增加至 35%。本案例研究在规划时间表上优化了 CCS 改造的部署，同时考虑了水资源约束和可用的相关能源。

## 符号说明

- \(\delta\) 累计能量
- \(\varepsilon\) 累计 CO2 排放
- CB 碳负荷转移
- Cs CO2 强度
- F_COMP 补偿电力
- FP 电力需求
- F_Ret 需要改造的燃料来源
- FS 燃料来源
- RR 去除比率
- X 能量损失比率
- Wi 水强度
- Wi 时间区间水需求

## 参考文献

- Allen, S. 2011. 电力生产的碳足迹. POSTnote Update. 编号 383, 第 1–4 页.
- BP. 2018. BP 世界能源统计评论，第 67 版. www.bp.com/content/dam/bp/business-sites/en/global/corporate/pdfs/energy-economics/statistical-review/bp-stats-review-2018-full-report.pdf. 2019 年 7 月访问.
- 迪拜电力和水务局，2019. 穆罕默德·本·拉希德·阿勒马克图姆太阳能公园——促进阿联酋可持续发展的领先项目. www.dewa.gov.ae/en/about-dewa/news-and-media/press-and-news/latest-news/2019/03/mohammed-bin-rashid-al-maktoum-solar-park. 2019 年 7 月访问.
- Eveloy, V., Gebreegziabher, T. 2019. 阿联酋未来可再生能源发电部门的多余电力和电力转气储存潜力. Energy, 166, 426–450.
- Fricko, O., Parkinson, S. C., Johnson, N., Strubegger, M., Van Vliet, M. T. H., Riahi, K. 2016. 2°C 气候政策对能源部门用水的影响. Environmental Research Letters, 11(3), 034011.
- Griffiths, S. 2017. 中东和北非地区能源政策的回顾与评估. Energy Policy, 102(2016 年 12 月), 249–269.
- IRENA, 2015. 可再生能源前景：阿联酋，REMap 2030 分析. IRENA, 阿布扎比.
- 海湾时报，2019. 世界最大太阳能项目在阿联酋开始运营 - 海湾时报. 阿布扎比. www.khaleejtimes.com/business/energy/worlds-largest-solar-project-begins-operation-in-uae. 2019 年 7 月访问.
- Lim, X. J., Foo, D. C. Y., Tan, R. R. 2018. 阿联酋电力生产规划的 pinch 分析：一项气候-能源-水纽带研究. Journal of Cleaner Production, 180, 11–19.
- Mekonnen, M. M., Gerbens-Leenes, P. W., Hoekstra, A. Y. 2015. 电力和热的消耗性水足迹：全球评估. Environmental Science: Water Research & Technology, 1(3), 285–297.
- Ooi, R. E., Foo, D. C., Tan, R. R. 2014. 多周期问题中电力生产部门碳封存改造规划的目标定位. Applied Energy, 113, 477–487.
- Shahzad, M. W., Burhan, M., Mbyraimykul, D., Ng, K. C. 2019. 淡化过程的效率与未来路线图. Entropy, 21(1), 84.
- Siddiqi, A., Anadon, L. D. 2011. 中东和北非的水-能源纽带. Energy Policy, 39, 4529–4540.
- Tan, R. R., Ng, D. K. S., Foo, D. C. Y. 2009. 基于 pinch 分析的碳约束可持续电力生产规划方法. Journal of Cleaner Production, 17(10), 940–944.
- 《国家报》，2019. 拉斯海马计划到 2040 年向电网增加 1.2GW 可再生能源. www.khaleejtimes.com/business/energy/worlds-largest-solar-project-begins-operation-in-uae. 2019 年 7 月访问.
- Trevor, K., Bauer, C. 2016. 阿联酋电力部门的环境足迹：结合生命周期评估与情景建模. Renewable and Sustainable Energy Reviews, 55, 1234–1247.
- 阿联酋能源与工业部，2015. 2015 年阿联酋能源状况报告.
- 阿联酋能源与工业部，2016. 2016 年阿联酋能源状况报告.
- 阿联酋能源与工业部，2017. 2017 年阿联酋能源状况报告.
- 阿联酋能源与工业部，2018. 阿拉伯联合酋长国第四次国家通信及
- 世界银行，2019. 电力消耗（千瓦时/人）| 数据. 世界银行 - 数据. https://data.worldbank.org/indicator/EG.USE.ELEC.KH.PC. 2019 年 7 月访问.

![](img/8adab9bc7be9df1b08268a6fdda6ef51_136_0.png)

## Taylor & Francis

泰和 Francis 集团

http://taylorandfrancis.com

# 马来西亚生物能源供应链碳排放削减目标定位

Viknesh Andiappan 和 Lik Yin Ng  
马来西亚赫瑞瓦特大学  

Dominic C. Y. Foo  
马来西亚诺丁汉大学  

## 9.1 引言

2015 年 COP21 期间，马来西亚承诺到 2030 年将单位国内生产总值的温室气体排放强度降低 45%，以 2005 年为基准（联合国气候变化框架公约，2015 年）。为着手实现这一承诺，马来西亚启动了国家可再生能源政策与行动计划（SEDA，2018 年）。该政策的目标是提高可再生能源在电力生产中的占比。然而，2018 年大选结果导致马来西亚政府机构和政策制定者发生变化。此后，被任命的能源、技术、科学、环境和气候变化部长制定了新举措以鼓励可再生能源的实施（MESTECC，2019 年）。基于此，可以清楚地看出，碳强度降低以及马来西亚可再生能源部门的未来仍然是关键关注点（Brown，2018 年）。

马来西亚需要对其可再生能源部门进行系统规划，以降低全国碳强度。CEPA（Tan 和 Foo，2007 年）是一种可用于评估和规划马来西亚碳减排目标的系统工具。除此之外，CEPA 的结果可以为生物能源供应链（BSC）的规划提供洞察。因此，本章在一种方法论下结合了 CEPA 和 BSC 规划的优势。为进行供应链规划，本章采用基于超结构方法的数学规划方法。后者是一




## 9.2 问题陈述

该方法广泛应用于公用事业系统设计（Yeomans and Grossmann, 1999）、生态工业园区（Andiappan et al., 2016）和生物炼油厂（Ng et al., 2015）等领域。1 超结构优化用于提供 BSC 内生物质可能被运输进行能量转换的所有潜在路线。基于这些路线，开发了一个数学模型。然后根据给定目标对数学模型进行最大化或最小化，以确定最优路线（Andiappan, 2017）。这些目标可以包括（但不限于）BSC 的经济绩效和环境影响。在本章中，目标是确定总年成本（TAC）最低的最优 BSC。

雪兰莪是马来西亚最发达的州之一。作为一个高度发达的州，雪兰莪为其人口需要大量电力。然而，这种高电力需求目前由化石燃料驱动的发电厂满足，进而产生高碳排放。表 9.1 显示了雪兰莪按燃料类型划分的电力生成份额。本章的目的是评估基于棕榈油的 BSC 通过替代雪兰莪部分化石燃料发电所能实现的碳排放减少潜力。该 BSC 预计将收集来自七个磨坊（及其各自种植园）产生的生物质，以便在当地变电站附近发电。这些磨坊的位置及其与变电站的距离分别显示在图 9.1 和表 9.2 中。磨坊和种植园都从其运营中产生生物质废弃物。这些生物质废弃物包括油棕树干（OPT）、油棕树叶（OPF）、空果串（EFB）、棕榈核壳（PKS）、棕榈中果肉纤维（PMF）以及称为棕榈油厂污水（POME）的废水（Sadhukhan et al., 2018）。每个种植园产生的生物质废弃物量在表 9.3 中汇总（Leong et al., 2019）。

为确定发电的最优路线，开发了一个 BSC 超结构（见图 9.2）。如图所示，图 9.2 考虑了投资于多种发电技术的决策，即气化器和热电联产（CHP）系统。除此之外，EFB 路径有多种预处理选项，即热空气干燥、过热蒸汽干燥和尺寸减小系统。

### 表 9.1
雪兰莪电力生成份额（马来西亚能源委员会，2017）

| 发电厂类型 | 输出（TJ） | 碳排放系数（百万 TJ） |
| :--- | :--- | :--- |
| 天然气 | 60,176 | 51.5 |
| 煤炭 | 22,314 | 105.0 |

![](img/8adab9bc7be9df1b08268a6fdda6ef51_139_0.png)

### 图 9.1
棕榈油磨坊和种植园位置（Leong et al., 2019）。

本章使用的数据（技术效率、能源需求、成本数据等）已在 Leong et al. (2019) 中报告（见表 9.4–9.7）。用于确定最优 BSC（基于 CEPA 目标）的方法将在下一节中进一步讨论。

| 磨坊和种植园 | 到变电站的距离（km） |
| :--- | :--- |
| Jugra | 28 |
| Eng Hong | 30 |
| Sime Darby East | 24 |
| Banting | 50 |
| Kampung Kuantan | 77 |
| Tuan Mee | 42 |
| Seri Ulu Langat | 32 |

| 位置 | 面积（ha） | EFB（t/h） | PMF（t/h） | PKS（t/h） | POME（m³/h） | OPT（t/h） | OPF（t/h） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Jugra | 6.29 | 13.49 | 8.84 | 3.23 | 4.1 | 236 | 78 |
| Eng Hong | 5.03 | 10.79 | 7.07 | 2.58 | 3.3 | 189 | 63 |
| Sime Darby East | 5.66 | 12.14 | 7.96 | 2.91 | 3.7 | 212 | 70 |
| Banting | 2.52 | 12.14 | 7.96 | 2.91 | 3.7 | 212 | 70 |
| Kampung Kuantan | 5.66 | 5.40 | 3.54 | 1.29 | 1.6 | 94 | 31 |
| Tuan Mee | 2.52 | 7.28 | 4.77 | 1.74 | 2.2 | 127 | 42 |
| Seri Ulu Langat | 3.40 | 12.14 | 7.96 | 2.91 | 3.7 | 212 | 70 |

![](img/8adab9bc7be9df1b08268a6fdda6ef51_140_0.png)

### 表 9.4 技术考量因素（Leong et al., 2019）

| 技术 | 数据 | 参考文献 |
| :--- | :--- | :--- |
| 热空气干燥 | • 干燥前后 EFB 的含水率分别为 60% 和 10%<br>• 效率为 85.93%<br>• 需要来自 PP 或 CHP 的 2.31 MJ/kg 生物质 | Aziz et al. (2011) |
| 过热蒸汽干燥 | • 干燥前后 EFB 的含水率分别为 60% 和 10%<br>• 效率为 86.72%<br>• 需要来自 PP 或 CHP 的 2.18 MJ/kg 生物质 | Aziz et al. (2011) |
| PP | • 效率为 40%<br>• PP 产生的最大功率为 419.4 TJ | Loh (2017) |
| CHP | • 效率为 48.9%（其中热力占 26.5%，电力占 22.4%）<br>• CHP 产生的最大功率为 1,175.94 TJ | Loh (2017) |
| 气化器 | • 可处理的生物质废弃物最大重量为 1,612 t | Forbes International Co. LTD (2018) |

### 表 9.5 供应链技术考量因素（Leong et al., 2019）

| 生物质运输成本 | 0.23 美元 t km^-1 行进（Zafar, 2018） |

### 表 9.6 纳入设备效率前后的生物质热值（Leong et al., 2019）

| 路径 | 实际热值（MJ/kg） | 干燥热损失（MJ/kg） | PP 最终热值（MJ/kg） | 电力 | 蒸汽 | 参考文献 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| EFB（热空气干燥） | 17.81 | 2.31 | 4.814 | 3.99 | 2.41 | Aziz et al. (2011) |
| EFB（过热蒸汽干燥） | 17.81 | 2.18 | 4.944 | 3.99 | 2.54 | Aziz et al. (2011) |
| EFB（尺寸减小） | 16.5 | - | 6.6 | 3.70 | 4.37 | EPA (2018) |
| PKS | 20.09 | - | 8.036 | 4.50 | 5.32 | Paul et al. (2015) |
| PMF | 14.51 | - | 5.804 | 3.25 | 3.85 | Sarawak Energy (2018) |
| POME | 22 | - | 8.8 | 4.93 | 5.83 | Onoja et al. (2018) |
| OPT | 17.47 | - | 6.988 | 3.91 | 4.63 | Rashid et al. (2017) |
| OPF | 5.15 | - | 2.06 | 1.15 | 1.36 | EPA (2018) |

| 路径 | 固定成本（美元） | 可变成本（美元/吨或美元/kW） | 参考文献 |
| :--- | :--- | :--- | :--- |
| EFB（热空气干燥） | 446,455.75 | 0.0245 | IRENA (2013) |
| EFB（过热蒸汽干燥） | 446,455.75 | 0.0245 | IRENA (2013) |
| EFB（尺寸减小） | 674,000 | 20 | IRENA (2013) |
| PKS | 14,250,000 | 3,700 | Forbes International Co. LTD (2018) |
| PMF | 14,250,000 | 3,700 | Forbes International Co. LTD (2018) |
| POME | 451,655 | 4,350 | MP Energy (2018) |
| OPT | 14,250,000 | 3,700 | MP Energy (2018) |
| OPF | 14,250,000 | 3,700 | MP Energy (2018) |
| PP | 18,000,000 | 211.6 | Loh (2017) |
| CHP | 11,780,000 | 7,670 | Loh (2017) |

## 9.3 方法论

图 9.3 显示了解决上一节所述问题所使用的一般框架。如图所示，框架始于 CEPA。CEPA 用于确定合适的碳排放减少目标。基于此目标，确定所需的最低可再生能源。CEPA 的详细步骤可在本书第 2 章以及 Tan and Foo (2017) 中找到。此值将随后用作 BSC 超结构优化的输入。

在超结构优化之前，执行蒙特卡洛模拟。蒙特卡洛模拟是一种为给定不确定参数构建可能结果模型的方法。本质上，它替换一系列值，每次使用概率函数中的不同随机值集。通过使用概率分布，变量可以有不同结果发生的概率。概率分布是描述变量不确定性的一种更现实的方式。

在本章中，通过 LINGO 优化软件 v14.0（Lindo Systems Inc, 2018）执行蒙特卡洛模拟，以生成油棕种植园的增长因子（$G_{oil}$）值，基于具有唯一均值和标准差值的假设正态概率分布。或者，可以通过 Microsoft Excel 中的 Visual Basic Application (VBA) 对这些增长因子执行蒙特卡洛模拟。增长因子代表资源 $h$ 年度产量的潜在增加或减少，并代表


![](img/8adab9bc7be9df1b08268a6fdda6ef51_143_0.png)

图 9.3 确定最优 BSC 的方法论（基于 CEPA）。

各种植园 g 的表现。如果存在中断的可能性（例如，水危机、干旱），增长因子可以设置为低于 1。另一方面，如果种植园产量高于前一时期，也可以设置更高的增长因子（大于 1）。

本章使用的均值和标准差分别设置为 0.89 和 0.15。然后，通过蒙特卡洛模拟生成的增长因子作为 BSC 超结构优化的输入。在此过程中，会筛选可能的路径，并根据 CEPA 确定的最低可再生能源目标选择成本最低的最优 BSC。本章超结构优化的通用框架在图 9.4 中进一步描述。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_144_0.png)

图 9.4 用于 BSC 优化的通用超结构。（修改自 Leong et al., 2019）

如图所示，图 9.4 中的通用超结构从种植园 \( g \in G \) 开始。在种植园 \( g \in G \) 中，资源 \( h \) 以种植面积 \( A_{gh} \) 进行种植。此处的资源是指从种植园收获并在设施中加工的作物。此类资源的加工随后会产生生物量。资源（即作物）\( h \) 的可用量 \( F_{gh}^{\text{Res.Av}} \) 以产量 \( Y_{gh} \) 和增长因子 \( G_{gh} \) 生成，如公式 9.1 所示。同时，值得注意的是，\( G_{gh} \) 的设定值将由前述的蒙特卡洛模拟生成。

```
\( F_{gh}^{\text{Res.Av}} = A_{gh} Y_{gh} G_{gh} \quad \forall g \forall h \) (9.1)
```

可用资源 \( h \) 可以运输到另一设施进行转化，或出口以供进一步使用，如公式 9.2 所示。运输到设施 \( f \) 的资源 \( h \) 的总流量由 \( F_{ghf}^{\text{Trans}} \) 给出。

```
\( F_{ghf}^{\text{Res.Av}} \ge \sum_{f=1}^{F} F_{ghf}^{\text{Trans}} \quad \forall g \forall h \) (9.2)
```

运输到设施 \( f \) 以生成生物量 \( i \) 的资源 \( h \) 流量如公式 9.3 所示。资源 \( h \) 转化为生物量 \( i \) 的转化率由 \( V_{hgi} \) 给出。在设施 \( f \) 生产的生物量 \( i \) 的流量由 \( F_i^{\text{Bio}} \) 表示。

```
\( \sum_{g=1}^{G} \sum_{f=1}^{F} F_{ghf}^{\text{Trans}} V_{hgi} = F_i^{\text{Bio}} \quad \forall i \forall h \) (9.3)
```

接下来，公式 9.4 显示了 \(F_i^{\text{Bio}}\) 在下游的进一步分配。如图所示，流量 \(F_i^{\text{Bio}}\) 可以拆分用于运输到能源系统 \(j\)（\(F_{ij}\)）。

```
\(\displaystyle F_i^{\text{Bio}} \ge \sum_{j=1}^{I} F_{ij} \quad \forall i\) (9.4)
```

运输到能源系统 \(j\) 的生物量 \(i\) 流量随后按公式 9.5 转化为能源 \(e\)。生物量 \(i\) 转化为能源 \(e\) 的转化率由 \(V_{ie}\) 给出。在能源系统 \(j\) 生产的能源 \(e\) 的量由 \(F_j^{\text{Energy}}\) 给出。

```
\(\displaystyle \sum_{i=1}^{I} F_{ij} V_{ij} = F_j^{\text{Energy}} \quad \forall e \forall j\) (9.5)
```

需要注意的是，\(F_e^{\text{Energy}}\) 的总和是 BSC 产生的总可再生能源。在此方面，\(F_e^{\text{Energy}}\) 的总和等于 \(E^{\text{RE}}\)，即由 CEPA 确定的最低可再生能源目标。换句话说，公式 9.6 代表了 CEPA 与超结构模型之间的关联。

```
\(\displaystyle E^{\text{RE}} = \sum_{j=1}^{J} \sum_{e=1}^{E} F_e^{\text{Energy}}\) (9.6)
```

供应链的年化资本成本（\(CAP\)）使用公式 9.7 计算。\(CAP\) 根据能源系统 \(j\) 的产能确定，该产能使用生产的能源 \(F_e^{\text{Energy}}\) 和每单位生产能源的可变成本 \(VC_j\) 计算。\(CRF_j\) 是能源系统 \(j\) 的资本回收系数。同时，固定成本（\(FC\)）使用二进制整数 \(b\) 激活，该整数表示能源系统 \(j\) 在供应链中的存在性。\(b\) 由以下公式 9.8 约束，该公式显示了给定能源系统 \(j\) 的上下产能限制。

```
\(\displaystyle CAP = \sum_{j=1}^{J} \sum_{e=1}^{E} \left( F_e^{\text{Energy}} VC_j + b_j \times FC_j \right) \times CRF_j\) (9.7)
```

```
\(\displaystyle F_j^{\min} \times b_j \le F_j \le F_j^{\max} \times b_j\) (9.8)
```

除此之外，供应链的运营成本（\(OPEX\)）使用公式 9.9 计算。\(OPEX\) 基于运输成本确定，该成本使用运输的流量 \(F_{ij}^{\max}\) 和 \(F_{ij}\) 计算。每单位运输流量的成本由 \(OFC_{obj}\) 和 \(OFC_{ij}\) 给出。

```
OPEX = \sum_{g=1}^{G} \sum_{h=1}^{H} \sum_{f=1}^{F} (F_{ghf}^{Time} \text{OPC}_{ghf} d_{ghf}) + \sum_{i=1}^{I} \sum_{j=1}^{J} (F_{ij} \text{OPC}_{ij} d_{ij}) (9.9)
```

TAC 由资本支出（CAPEX）和 OPEX 的总和给出，如公式 9.10 所示。

```
TAC = CAP + OPEX (9.10)
```

需要注意的是，公式 9.1–9.10 中的超结构模型是一个混合整数线性规划（MILP）。同样重要的是，公式 9.6 是连接 CEPA 和超结构优化的关键约束。超结构优化使用优化软件 LINGO v14.0（Lindo Systems Inc., 2018）进行。

## 9.4 结果与讨论

图 9.5 显示了来自 CEPA 的 EPPD，使用表 9.1 中的数据绘制。如图所示，虚线代表现状或基准情况。虚线直线代表马来西亚雪兰莪州的电力需求。同时，虚线曲线显示了由天然气和煤炭燃烧的发电厂的源曲线。图 9.5 中的实线是使用图 9.4 所示方法论得到的结果。本质上，实线代表了由于引入生物质燃料能源系统而被置换的源曲线。这种置换将 CO2 排放量从 5.45 降至 4.96 百万 t/y。这种减少的 CO2 排放量对应于 60.1 百万 t/J（= 4.960 kt/82,490 TJ）的强度，基本上相当于 CO2 减少 8.95%。为了实现这一 CO2 排放减少，图 9.5 表明，生物质燃料能源系统所需的最低电力输出为 4.644 TJ。

接下来，表 9.8 显示了由蒙特卡洛模拟随机生成的增长因子。同时，图 9.6 显示了由蒙特卡洛模拟生成的增长因子的概率分布。与 4.644 TJ 目标一起，这些增长因子随后用作 BSC 超结构模型的输入。然后，通过在公式 9.1–9.10 约束下最大化公式 9.10 求解该模型。目标函数的最优值确定为 6.61 万亿美元/年，最优 BSC 如图 9.7 所示。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_147_0.png)

图 9.5 案例研究的 EPDD（实线是移位的复合曲线，用于确定实现虚线所示基准情况所需排放削减所需的最低可再生能源（即生物量））（Leong et al., 2019）。

表 9.8 通过蒙特卡洛抽样为棕榈油种植园生成的增长因子

| | Jugra | Eng Hong | Sime Darby East | Banting | Kampung Kuantan | Tuan Mee | Seri Ulu Langat |
|---|---|---|---|---|---|---|---|
| 增长因子 | 1 | 0.92 | 0.92 | 0.91 | 0.64 | 0.62 | 0.61 |

![](img/8adab9bc7be9df1b08268a6fdda6ef51_147_1.png)

图 9.6 蒙特卡洛模拟生成的增长因子概率分布。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_148_0.png)

图 9.7 最优 BSC 设计。

如图 9.7 所示，最优 BSC 包含来自气化系统的总能源输出份额为 2,308.17 TJ（= 419.4 + 419.4 + 419.4 + 639.57），来自 CHP 系统的 2,174.32 TJ（= 142.35 + 44.44 + 993.12 + 994.4）以及来自 POME 的 161.37 TJ。观察到，进入气化系统的 PMF 和 PKS 部分远大于进入 CHP 系统的部分。然而，对于 OPT 和 OPF 路径则正好相反，大部分 OPT 和 OPF 分配给了 CHP 系统。其原因是气化系统发电效率更高。然而，这些气化系统受其各自最大产能的限制。因此，当气化系统达到最大产能时，会选择 CHP 系统来供应剩余的电力输出目标。对于 EFB 路径，过热蒸汽干燥和尺寸缩减技术被选为气化之前的预处理阶段。这主要是因为 EFB 的初始水分含量较高，不适合气化。

## 9.5 结论

本章展示了一种混合方法论，用于系统地规划和优化马来西亚的棕榈基 BSC。该方法论首先使用 CEPA 根据给定的 8.95% 碳排放减少目标确定最低可再生能源需求。基于这一最低要求，对 BSC 超结构进行优化以建立



为实现设定的减排目标提供最优路径。结果表明，优化后的BSC结合了气化器、CHP模块、热空气干燥机和尺寸减小系统等技术，产生了4,644 TJ的电力输出。

## 致谢

本章作者谨向Kathleen Aviso教授表示感谢，感谢她提供的技术支持与建议。

## 术语说明

### 指标

| k | 层级索引 |
|---|---|
| h | 资源索引 |
| g | 种植园索引 |
| i | 生物质索引 |
| f | 设施/出口索引 |
| j | 能源系统/出口索引 |
| e | 能源索引 |

### 参数

| $A_{gh}$ | 种植资源h的种植园g的面积 |
|---|---|
| $Y_{gh}$ | 种植园g产出的资源h的产量 |
| $C_{gh}$ | 种植园g中资源h的生长因子 |
| $P_{Res,Av}^{gh}$ | 种植园g可用的资源h的数量 |
| $V_{gh}^i$ | 资源h转化为生物质i的转化率 |
| $V_{ei}^i$ | 生物质i转化为能源e的转化率 |
| $VC_j$ | 能源系统j每单位产生的能源的可变成本 |
| $RCF_j$ | 能源系统j的资本回收系数 |
| $FC_j$ | 能源系统j每单位产生的能源的固定成本 |
| $OFC_{ghf}^i$ | 资源h从种植园g运输到设施f的单位流量成本 |
| $OFC_{ij}^i$ | 生物质i运输到能源系统j的单位流量成本 |
| $d_{ghf}^i$ | 资源h从种植园g运输到设施f的运输距离 |
| $d_{ij}^i$ | 资源i运输到能源系统j的运输距离 |
| $F_{min}^{jm}$ | 给定能源系统$j$的最小运行产能 |
| $F_{max}^{jm}$ | 给定能源系统$j$的最大运行产能 |

### 变量

- $F_{ghf}^{Trans}$ 从种植园$g$运输到设施$f$的资源$h$流量
- $F_{i}^{Bo}$ 生产的生物质$i$流量
- $F_{ij}$ 运输到能源系统$j$的生物质$i$流量
- $F_{je}^{Energy}$ 能源系统$j$产生的能源$e$的数量
- $b_{j}^{i}$ 指示能源系统$j$在供应链中是否存在的整数
- $CAP$ 供应链的年化资本成本
- $OPEX$ 供应链的运营成本

## 参考文献

- Andiappan, V., Tan, R. R., Ng, D. K. S. 2016. 基于优化的生态工业园区能源系统谈判框架. Journal of Cleaner Production, 129(August), 496–507.
- Andiappan, V. 2017. 能源系统综合数学优化方法的最新综述. Process Integration and Optimization for Sustainability, 13(3), 165–188.
- Aziz, M. K. A., Mardal, N. A., Wambeck, N., Shah, M. H. 2011. 通过尺寸减小优化棕榈生物质能源. 在2011年第4届建模、仿真与应用优化国际会议论文集, ICMSAO 2011. doi:10.1109/ICMSAO.2011.5775516.
- Browny, V. 2018. Yoc：你不需要了解我，你需要了解如何做——国家. The Star Online, 7月.
- 马来西亚能源委员会. 2017. 马来西亚半岛电力供应展望2017. Suruhanjaya Tenaga (Energy Commission).
- EPA. 2018. 生物质CHP目录.
- Forbes International Co. LTD. 2018. 棕榈仁壳(PKS). 可再生能源, 可再生燃料, 生物燃料, 生物质颗粒, 棕榈仁壳燃烧器, 能源管理, 环保燃料, 绿色能源. www.fbs-world.com/en/product.2.html.
- IRENA. 2013. 生物质发电运营与维护成本 | 全球CCS研究所. https://hub.globalccsinstitute.com/publications/renewable-power-generation-costs-2012/overview/83-biomass-fired-power-generation-operations-and-maintenance-costs.
- Leong, H., Leong, H., Foo, D. C. Y., Ng, L. Y., Andiappan, V. 2019. 生物能源供应链网络碳约束规划的混合方法. Sustainable Production and Consumption, 18, 250–267.
- Lindo Systems Inc. 2018. LINGO：建模语言与优化器.
- Loh, S. K. 2017. 马来西亚油棕生物质作为可再生能源的潜力. Energy Conversion and Management, 141, 285–298.
- MESTECC, 2019. MESTECC 2019倡议.
- MP Energy, 2018. 市场信息 - 棕榈仁壳. http://mpenergy.com.my/docs/market-info/palm-kernel-shell.pdf.
- Ng, L. Y., Andiappan, V., Chemmangattuvalappil, N. G., Ng, D. K. S. 2015. 基于逆向设计技术的集成生物炼厂最优生物陶瓷综合新方法. Industrial and Engineering Chemistry Research, 54(21). doi:10.1021/acs.iecr.5b00217.
- Onoja, E., Chandren, S., Razak, F. I. A., Mahat, N. A., Wahab, R. A. 2018. 马来西亚油棕(Elaeis Guineensis)生物质：现状与未来前景. Waste and Biomass Valorization, 10, 2099–2117.
- Paul, O. U., John, I. H., Ndubuisi, L., Peter, A., Godspower, O. 2015. 棕榈油残余物的热值及其能源利用. IJEIR, doi:10.1093/carcin/bgt085.
- Rashid, S. R. M., Saleh, S., Samad, N. A. F. A. 2017. 利用线性相关模型对焦化棕榈油废弃物进行近似分析和热值预测. 在: MATEC Web of Conferences, UTP-UMP国际能源系统研讨会, 霹雳, 马来西亚. doi:10.1051/matecconf/201713104004.
- Sadhukhan, J., Martinez-Hernandez, E., Murphy, R. J., Ng, D. K. S., Hashim, M. H., Ng, K. S., Kin, W. Y., Jaye, I. E., Hang, M. Y., Andiappan, V. 2018. 生物炼厂、生物炼厂和生物经济在可持续发展中的作用：马来西亚的战略路径. Renewable and Sustainable Energy Reviews, 81, 1966–1987.
- Sarawak Energy. 2018. 棕榈油厂废水. www.sarawakenergy.com.my/index.php/r-d/biomass-energy/palm-oil-mill-mill-effluent.
- SEDA, 2018. 马来西亚可再生能源政策. www.seda.gov.my/policies/national-renewable-energy-policy-and-action-plan-2009/.
- Tan, R. R., Foo, D. C. Y. 2007. 碳约束能源部门规划的节点分析方法. Energy, 32(8), 1422–1429.
- Tan, R. R., Foo, D. C. Y. 2017. 可持续能源规划的碳排放节点分析. Encyclopedia of Sustainable Technologies, 4, 231–237.
- 联合国气候变化框架公约. 2015. 气候变化历史性巴黎协定：195个国家制定将升温控制在2摄氏度以下的路径. https://unfccc.int/news/finale-cop21.
- Yeomans, H., Grossmann, I. E., 1999. 过程综合中超结构优化的系统化建模框架. Computers & Chemical Engineering, 23(6), 709–731.
- Zafar, S. 2018. 棕榈油厂的生物质废弃物. BioEnergy Consult. www.bioenergyconsult.com/palm-biomass/.

![](img/8adab9bc7be9df1b08268a6fdda6ef51_152_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 10

# 台湾碳与资源约束能源部门规划

Jui-Yuan Lee
National Taipei University of Technology

李睿元
台北科技大学

自第二次工业革命开始以来，化石燃料已被大量开采。由此产生的碳排放被广泛认为是全球变暖和气候变化的主要原因。减少碳排放的关键减缓技术包括碳捕获与封存（CCS）和可再生能源。根据国际能源署最近的一项分析，到2050年，可再生能源和CCS将贡献累计减排量的50%以上。本章开发了一种数学规划模型，用于CCS和可再生能源部署的最优能源部门规划。该模型考虑了单个热电厂机组改造的多种碳捕获（CC）选项。为了全面规划，采用综合环境控制模型（IECM）来评估CC改造前后不同类型发电机组的性能和成本。本文提出了台湾能源部门的一个案例研究，以展示该模型在CC技术部署和额外低碳能源来源中的复杂决策与成本权衡方面的应用。通过分析不同情景，以确定满足电力需求和各种规划约束的最优能源结构策略。

## 10.1 引言

气候变化在很大程度上是由于第二次工业革命以来大气中CO2水平的不断上升造成的，源于世界对化石燃料的严重依赖。2016年，全球发电量达到24,973 TWh（其中煤炭占38.4%，石油占3.7%，天然气占23.2%），而燃料燃烧产生的全球CO2排放总量达到32,316 Mt（国际能源署（IEA），2018）。CO2排放可以



通过 CCS，供需两侧均可实现减排，同时增加可再生能源（RE）的使用并提升能源效率。RE 在向低碳可持续能源系统转型中起着核心作用；然而，尽管太阳能光伏（PV）和风电成本大幅下降，在世界许多地区，大多数可再生能源仍比常规化石能源和核能更昂贵、可靠性更低。另一方面，CCS 已被证明是任何长期全球平均气温升幅显著低于 4°C 的最低成本减缓情景中不可或缺的一部分（IEA, 2013）。CCS 使电力生产和工业过程中的排放能够大幅削减，并为负排放奠定了基础。如果没有 CCS，巴黎协定的承诺不太可能实现（Haszeldine et al., 2018）。

碳约束能源规划（CCEP）是一个旨在减轻气候变化影响的成熟研究领域。多种早期 CCEP 技术是在 CEPA 框架下开发的，CEPA 是常规 pinch 分析（用于过程工业中的热量和质量集成）向区域和国家电力生产部门等宏观应用的扩展（Tan and Foo, 2007）。CEPA 已应用于爱尔兰（Cirilly and Zhelev, 2008）和新西兰（Atkins et al., 2010）等多个国家的电力部门。除了 CCEP 方法外，数学规划模型也已用于能源规划（Hashim et al., 2005; Muis et al., 2010）。为了进一步减排，CCS 选项已被纳入 CCEP（Tan et al., 2009; Pekla et al., 2010）。

文献表明，CCEP 是满足能源需求和资源限制的重要方法。此外，CCS 已被公认为实现能源和环境目标的关键技术。本章开发了一种数学规划模型，用于部署 CCS 和可再生能源的最优能源系统规划。该模型为化石燃料电厂的每个发电机组考虑了不同 CCS 选项的组合，并采用 IEEM 评估 CCS 改造前后不同类型发电机组的性能和成本。随后，IECM 的仿真结果被用作规划模型的输入数据，以进行详细全面的分析。在“台湾电力部门”、“厂模拟”和“其他规划约束”章节中，首先描述了台湾的案例研究，随后是“模型制定”和“结果与讨论”章节。最后，给出了结论。

## 10.2 台湾电力部门

本案例研究考虑了台湾电力部门 2025 年的中期规划，这是台湾能源转型的一个初始检查点。截至 2017 年底，台湾的总装机容量为 49.8 GW；2017 年的总发电量为 270.3 TWh（能源局，2019a）。使用煤炭、石油和天然气的火电厂占总装机容量的 73.8% 和总发电量的 85.9%。图 10.1 显示了台电公司提供的 2017–2031 年负荷预测（台电公司，2017）。随着电力需求的增长，所需电力供应预计将以年均 1.4% 的速度增长。这意味着在照常营业（BAU）情景下，碳排放将同步增加。为应对气候变化，台湾设定了长期国家目标：到 2050 年，温室气体（GHG）排放量降至不超过 2005 年水平的 50%（环境保护署，2019）。政府还旨在实现全经济范围的目标：到 2030 年，温室气体排放量比 BAU 水平减少 50%，或比 2005 年水平减少 20%（行政院，2019）。本案例研究假设这些目标直接适用于电力部门。使用历史数据（能源局，2019；台电公司，2019），2005 年该部门的碳排放量计算为 97.3 Mt。因此，2030 年和 2050 年的排放限值分别确定为 77.8 和 48.6 Mt CO2e。假设从 2017 年水平开始呈二次减排轨迹，如图 10.2 所示，2025 年的排放限值估计为 92 Mt CO2e。

表 10.1 显示了基于台电长期电力发展计划（台电公司，2016）的 2025 年基准能源结构。容量系数根据台电 2013–2017 年统计数据（台电公司，2019）确定，或采用国家可再生能源实验室估算值（NREL, 2019）（适用于小水电、海上风电和地热能）。鉴于核电存在争议，本案例研究考虑了两种情景（使用和不使用第四核电站）。图 10.3 显示，在两种情景下，使用煤炭、石油和天然气的火电厂占总装机容量的 75% 以上。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_155_0.png)

图 10.1 2017–2031 年电力需求和电力供应预测（不含抽蓄能源）。

![](img/8adab9bc7be9df1b08268a6fdda6ef51_156_0.png)

图 10.2 碳排放及减排轨迹。

表 10.1 预计 2025 年基准发电装机容量

| 能源 | 装机容量 (GW) | 容量系数 (%) |
| :--- | :--- | :--- |
| 煤炭（台电） | 11.2 | 90.5 |
| 煤炭（独立电厂） | 3.0971 | 78.6 |
| 石油 | 0.3111 | 29.4 |
| 天然气（台电） | 18.3546 | 50–70 |
| 天然气（独立电厂） | 4.61 | 44.6 |
| 核能 | 2.7 | 90.1 |
| 抽水蓄能 | 2.602 | 14 |
| 常规水电 | 2.0893 | 27.9 |
| 小水电 | 0.013 | 40.2 |
| 陆上风电 | 0.8458 | 27.2 |
| 海上风电 | 2.074 | 39 |
| 光伏 | 2.0436 | 13.3 |
| 生物质、废弃物和沼气 | 0.6235 | 46 |
| 地热能 | 0.05 | 85 |

独立电厂，独立电力生产商。

这表明，电力部门需要部署 CCS 并扩大可再生能源，以便在 2025 年满足排放限值（92 Mt CO2e）和所需电力供应 252.1 TWh（见图 10.1）。请注意，表 10.1 中的负荷预测不包括抽蓄能源，抽蓄能源约占电力供应的 2%（台电公司，2019）。因此，2025 年需要满足的总能源需求为 257.1 TWh。

## 10.3 厂模拟

表 10.2 列出了 2025 年能源结构中的火电厂和发电机组。请注意，SPPs 是离岸岛屿上的小型电厂，其中所有发电机均为油燃烧机（装机容量范围为 0.3 至 11 MW），并合并为一个单元 SPPO。同样，独立电厂由九家私人电厂组成，其中燃煤和燃气发电机组分别合并为 IPPC 和 IPPG。在本案例研究中，仅考虑台电的大型发电机组（不包括 SPPs 和 IPPs）用于 CCS，但 HTC3、HTC4 和 HTG3-HTG5 除外，这些机组计划于 2026–2027 年退役。CC 选项是相对成熟且适用于台湾现有电厂的燃后技术，包括胺系统、氨（NH3）系统和膜系统。富氧燃烧和化学（钙）循环系统被排除，因为这些技术更适合新建电厂而非现有电厂。对于胺和氨系统，可以选择增加辅助燃气锅炉以产生低压蒸汽用于吸附剂再生。然后可以将辅助蒸汽轮机与燃气锅炉配合使用，以产生额外电力和/或低压蒸汽。表 10.3 显示了 CC 技术与火电厂的兼容性。膜系统要求烟气中 CO2 浓度较高，因此不适用于燃气电厂。所有 CCS 改造候选电厂均使用 IECM（Berkenpas et al., 2018）进行了模拟，以评估改造前后的性能。首先，电厂类型和燃烧/燃后技术



### 表 10.2 2025年能源结构中的火电厂及发电机组

| 电厂 | 机组 | 装机容量 (GW) | 燃料类型 | 是否用于CCS? |
| :--- | :--- | :--- | :--- | :--- |
| HH | HH1 | 0.9 | 天然气 | 是 |
| LK | LK1-LK3 | 0.8 x 3 | 煤炭 | 是 |
| SA | SA1 | 0.6 | 煤炭 | 是 |
| TT | TT1, TT2 | 0.7427 x 2 | 天然气 | 是 |
| | TT3-TT6 | 0.7247 x 4 | 天然气 | 是 |
| | TT7-TT10 | 0.792 x 4 | 天然气 | 是 |
| GY | GY1 | 1.2 | 天然气 | 是 |
| TS | TS1-TS3 | 0.8926 x 3 | 天然气 | 是 |
| | TS4, TS5 | 0.9 x 2 | 天然气 | 是 |
| | TS6 | 0.3212 | 天然气 | 是 |
| TC | TC1-TC10 | 0.55 x 10 | 煤炭 | 是 |
| HTC | HTC3, HTC4 | 0.55 x 2 | 煤炭 | 否 |
| HTG | HTC1 | 0.9 | 天然气 | 是 |
| | HTC3-HTG5 | 0.4452 x 3 | 天然气 | 否 |
| NP | NP1-NP3 | 0.2888 x 3 | 天然气 | 是 |
| | NP4 | 0.2514 | 天然气 | 是 |
| TLC | TLC1, TLC2 | 0.8 x 2 | 煤炭 | 是 |
| TLG | TLG6 | 0.55 | 天然气 | 是 |
| SPPs | SPPO | 0.3111 | 石油 | 否 |
| IPPs | IPPC | 3.0971 | 煤炭 | 否 |
| | IPPG | 4.61 | 天然气 | 否 |

控制系统以及水和固体管理是根据电厂的实际设备选择的。接下来，为整个电厂设置了容量系数和环境条件（温度、压力和湿度）。还输入了装机容量和涡轮/锅炉类型，而性能的其他参数则按默认值计算。然后根据台电的采购信息指定了燃料性质（高热值和成分）及成本。此外，还需要指定煤的灰性质（氧化物含量）。灰含量决定灰的电阻率，从而决定冷侧静电除尘器的特定集尘面积。

CCS前发电机组的模拟结果通过将IECM输出与实际结果进行比较进行了验证。对于改造电厂的模拟，CC系统在电厂设计屏幕上选择，并在相应的“config”屏幕上配置（Berkens et al., 2018）。应注意的是，尽管不完全准确，IECM的成本估算能给出电力的正确相对成本，因此对于规划台湾2025年的能源部门很有用。案例研究中从IECM模拟获得的参数列于表A1–A8中。

### 表 10.3 火电厂与CC技术的兼容性

| | FG+ | FG+-B | FG+-B-T | MEA | MEA-B | MEA-B-T | NH3 | NH3-B | NH3-B-T | PM |
|---|---|---|---|---|---|---|---|---|---|---|
| HH | O | O | O | O | O | O | O | O | O | X |
| LK | O | O | O | O | O | O | O | O | O | O |
| SA | O | O | O | O | O | O | O | O | O | O |
| TT | O | O | O | O | O | O | O | O | O | X |
| GY | O | O | O | O | O | O | O | O | O | X |
| TS | O | O | O | O | O | O | O | O | O | X |
| TC | O | O | O | O | O | O | O | O | O | O |
| HTC | . | - | . | - | . | - | . | - | . | - |
| HTG | O | O | O | O | O | O | O | O | O | X |
| NP | O | O | O | O | O | O | O | O | O | X |
| NLP | O | O | O | O | O | O | O | O | O | O |
| TLC | O | O | O | O | O | O | O | O | O | X |
| TLG | O | O | O | O | O | O | O | O | O | X |
| SPGs* | - | - | - | - | - | - | - | - | - | - |
| IPPs* | - | - | - | - | - | - | - | - | - | - |

FG+，使用含缓蚀剂的30 wt%单乙醇胺（MEA）溶剂的CO2吸收剂；MEA，使用不含缓蚀剂的15–20 wt% MEA溶剂的CO2吸收剂；NH3，氨基CO2洗涤器；B，配备辅助燃气锅炉；T，配备辅助蒸汽轮机；PM，聚合物基膜。* 未考虑用于CCS。

附录1 请注意，火电发电机组的平准化度电成本基于2016年的成本计算。低碳能源的参数列于表A9.1

## 10.4 其他规划约束

除了第10.2节讨论的能源需求和排放限制外，天然气消耗和可再生能源扩展也有限制。根据《能源转型白皮书》（经济部，2018年），台湾的天然气供应预计到2025年将达到32.7 Mt/y，其中约80%可用于发电。因此，2025年的天然气消耗限值设定为26.16 Mt。表10.4显示了政府目前的可再生能源发展目标（能源局，2019e）。可再生能源额外容量的限值是通过从目标值中减去表10.1中的基准容量计算得出的。

1 注：可在图书支持网站上查阅。

### 表 10.4 政府可再生能源目标

| 能源 | 2025年装机容量 (GW) | 容量扩张限值 (GW) |
| :--- | :--- | :--- |
| 常规水电 | 2.089 | 0 |
| 小型水电 | 0.061 | 0.048 |
| 陆上风电 | 1.2 | 0.354 |
| 海上风电 | 3 | 2.26 |
| 光伏 | 20 | 17.956 |
| 生物质、废弃物和沼气 | 0.813 | 0.189 |
| 地热 | 0.2 | 0.15 |

## 10.5 模型制定

在本节中，为台湾案例研究开发了一个数学模型，用于在碳和资源约束下优化部署CC技术和可再生能源。该模型需要发电、CC性能和电力成本数据。利用这些输入数据，该模型能够确定在满足指定排放和资源限制的同时，最大限度地减少因CC改造和新建低碳电厂而导致的成本增加的策略。制定如下。所用符号列于符号说明中。

方程10.1–10.4涉及火电厂和发电机组CC技术的选择。方程10.1规定，待改造电厂只能选择一种CC技术。方程10.2定义了禁止（$M_{pk} = 0$）和允许（$M_{pk} = 1$）的匹配，考虑特定发电与CC技术之间的兼容性。方程10.3确保对电厂p所作的选择适用于其所有机组 $j \in \mathbf{J}_p$。如果电厂p中没有任何机组采用技术k进行改造 $\left( \sum_{j \in \mathbf{J}_p} y_{jk} = 0 \right)$，则不应在电厂层面做出此类选择（$y_{pk} = 0$），如方程10.4所示。

```
\sum_{k \in \mathbf{K}} y_{pk} \le 1 \quad \forall p \in \mathbf{P} \quad (10.1)

y_{pk} \le M_{pk} \quad \forall k \in \mathbf{K}, p \in \mathbf{P} \quad (10.2)

y_{jk} \le y_{pk} \quad \forall j \in \mathbf{J}_p, k \in \mathbf{K}, p \in \mathbf{P} \quad (10.3)
```

```
$$y_{pk} \le \sum_{j \in \mathbf{J}_p} y_{jk} \quad \forall k \in \mathbf{K}, p \in \mathbf{P}$$ (10.4)
```

电厂改造后机组j的发电量及相应的电力成本增加分别由方程10.5和10.6给出。

应注意的是，如果机组j未进行改造 $\left( \sum_{k \in \mathbf{K}} y_{jk} = 0 \right)$，则能源产出将保持在基准水平 $(q_j = G_j CF_j T R_j)$，且无额外成本 $(x_j = 0)$。机组j的碳排放使用方程10.7计算。同样，该方程给出改造或基准碳排放水平的结果——如果机组j未修改。还应注意的是，方程10.6和10.7中的碳足迹和平准化度电成本基于总发电量。

```
$$q_j = CF_j T \left[ G_j R_j \left( 1 - \sum_{k \in \mathbf{K}} y_{jk} \right) + \sum_{k \in \mathbf{K}} G_j R_j y_{jk} \right] \quad \forall j \in \mathbf{J}$$ (10.5)
```

```
$$x_j = CF_j T \sum_{k \in \mathbf{K}} \left( G_j LCOE_{jk} - G_j LCOE_j \right) y_{jk} \quad \forall j \in \mathbf{J}^R$$ (10.6)
```

```
$$e_j = CF_j T \left[ G_j C_j \left( 1 - \sum_{k \in \mathbf{K}} y_{jk} \right) + \sum_{k \in \mathbf{K}} G_j C_j y_{jk} \right] \quad \forall j \in \mathbf{J}$$ (10.7)
```

方程10.8规定应满足能源需求。如果现有能源结构无法满足需求，则需要新建电厂。应注意的是，左边最后两项代表现有和额外低碳能源的发电量。方程10.9对发电施加碳足迹约束。在此约束中，左边第一项给出火电厂（改造后）的贡献，而接下来两项给出现有和新建低碳电厂的贡献。

```
$$\sum_{j \in \mathbf{J}} q_j + T \left( \sum_{i \in \mathbf{I}^{nv}} G_i^{nv} CF_i R_i + \sum_{i \in \mathbf{I}^{nw}} G_i^{nw} CF_i R_i \right) \ge D$$ (10.8)
```

```
$$\sum_{j \in \mathbf{J}} e_j + T \left( \sum_{i \in \mathbf{I}^{nv}} G_i^{nv} CF_i C_i + \sum_{i \in \mathbf{I}^{nw}} G_i^{nw} CF_i C_i \right) \le E^{lim}$$ (10.9)
```

方程10.10对火电厂施加天然气消耗约束。





\sum_{j \in \mathbf{J}} u_j^{\text{bot}} \le U^{\text{lim}} \quad (10.10)

其中，单位 $j$ 的天然气消耗由公式 10.11 给出。

u_j^{\text{bot}} = CF_j T \left[ G U_j \left( 1 - \sum_{k \in \mathbf{K}} y_{jk} \right) + \sum_{k \in \mathbf{K}} G_{jk} U_{jk} y_{jk} \right] \quad \forall j \in \mathbf{J} \quad (10.11)

可再生能源扩张的容量约束在公式 10.12 中给出。

g_i^{\text{new}} \le G_i^{\text{lim}} \quad \forall i \in \mathbf{I}^{\text{new}} \quad (10.12)

目标函数是最小化总成本增加，其中包括碳捕获改造产生的额外成本以及使用新型低成本能源进行发电的成本，如公式 10.13 所示。

\min z = \sum_{j \in \mathbf{K}} x_j + T \sum_{i \in \mathbf{I}^{\text{new}}} g_i^{\text{new}} CF_i LCOE_i \quad (10.13)

公式 10.1–10.13 构成了一个混合整数线性规划（MILP）模型，该模型可以在不遇到重大计算困难的情况下保证全局最优性。该模型在 GAMS (Rosenthal, 2018) 中实现并求解，使用 CPLEX 作为 MILP 求解器。两种情景的求解所需处理时间可忽略不计。

## 10.6 结果与讨论

本案例研究考虑了两种情景，以考察核电在能源结构中的作用。在两种情景中，进一步分析了提高台电燃气电厂容量因子（从 50% 提高到 60% 和 70%）的影响。这代表了燃气电厂从调峰电厂向更接近基荷电厂转变的近期变化。表 10.5 显示了各个案例的基准装机容量、发电量和碳排放量。可以看出，在两种情景下，当燃气电厂容量较低（即 50%）时，基准能源结构无法满足 2571 TWh 的能源需求。同时，在两种情景下，基准排放量均超过 92 Mt 的排放限值。因此，不仅需要碳捕获与封存（CCS），还可能需要来自可再生能源或辅助蒸汽轮机的额外发电。规划的目标是确定最优策略，以最小化对电力部门的额外成本。

### 表 10.5 基准能源结构条件

| Parameter | Scenario 1: Without Nuclear Energy | Scenario 2: With Nuclear Energy |
| :--- | :--- | :--- |
| | 50% | 60% | 70% | 50% | 60% | 70% |
| Capacity factor of Taipower gas plants | 50% | 60% | 70% | 50% | 60% | 70% |
| Baseline installed capacity (GW) | 46.58 | 46.58 | 46.58 | 49.28 | 49.28 | 49.28 |
| Baseline power generation (TWh) | 221.326 | 237.097 | 252.868 | 242.637 | 258.408 | 274.178 |
| Baseline carbon emissions (Mt) | 129.748 | 135.779 | 141.809 | 129.748 | 135.779 | 141.809 |
| Baseline gas consumption (Mt) | 13.738 | 15.931 | 18.124 | 13.738 | 15.931 | 18.124 |

求解本案例研究的 MILP 模型（受公式 10.1–10.12 约束的公式 10.13），使用表 10.1–10.4 和 A1–A9 中的输入数据，得到表 10.6 中的结果。该模型涉及 822 个约束和 811 个变量（包括 553 个二进制变量），在 0.5 CPU 秒内求解。总体而言，如图 10.4 所示，随着燃气电厂容量因子的增加，电力成本增加（相对于基准）会减小，且使用核能可降低额外成本。在情景 1 中，增加燃气电厂的电力输出可减少对 CCS 和额外发电能力的需求。换句话说，改造的热电厂容量更少，使用的辅助蒸汽轮机更少，所需的可再生能源（RE）也更少。在情景 2 中，当燃气电厂以 50% 和 60% 的容量因子运行时，也观察到同样的情况。然而，

### 表 10.6 案例研究结果摘要

| Parameter | Scenario 1: Without Nuclear Energy | Scenario 2: With Nuclear Energy |
| :--- | :--- | :--- |
| | 50% | 60% | 70% | 50% | 60% | 70% |
| Capacity factor of Taipower gas plants | 50% | 60% | 70% | 50% | 60% | 70% |
| Electricity cost increase (billion USD) | 6.805 | 4.956 | 3.245 | 3.870 | 2.154 | 1.279 |
| Final installed capacity (GW) | 54.222 | 51.556 | 49.113 | 53.253 | 50.973 | 49.28 |
| Coal | 4.197 | 4.797 | 4.797 | 6.447 | 6.447 | 9.747 |
| Coal+CCS | 10.1 | 9.5 | 9.5 | 7.85 | 7.85 | 4.55 |
| Gas | 22.965 | 22.713 | 22.965 | 22.24 | 22.965 | 10.311 |
| Gas+CCS | 0 | 0.251 | 0 | 0.725 | 0 | 12.654 |
| Auxiliary steam turbine | 3.993 | 2.32 | 0.873 | 1.624 | 0 | 0 |
| Oil | 0.311 | 0.311 | 0.311 | 0.311 | 0.311 | 0.311 |
| Oil | 0 | 0 | 0 | 2.7 | 2.7 | 2.7 |
| Pumped hydro | 2.602 | 2.602 | 2.602 | 2.602 | 2.602 | 2.602 |
| Renewables | 10.055 | 9.061 | 8.065 | 8.754 | 8.099 | 6.405 |
| Final power generation (TWh) | 257.1 | 257.1 | 257.1 | 257.1 | 257.1 | 257.155 |
| Final carbon emissions (Mt) | 90.964 | 91.86 | 91.847 | 91.951 | 91.684 | 91.85 |
| Final gas consumption (Mt) | 20.987 | 20.147 | 19.707 | 16.669 | 15.931 | 18.124 |

![](img/8adab9bc7be9df1b08268a6fdda6ef51_164_0.png)

### 图 10.4 总成本增加与燃气电厂容量因子的关系

当燃气电厂容量因子增加到 70% 时，用于 CCS 的热电厂容量显著增加（见表 10.6 的最后一列），尽管不需要辅助蒸汽轮机或额外的可再生能源。表 10.7 显示了各个案例中改造的发电机组和选定的碳捕获技术。可以看出，燃煤发电机组是 CCS 的主要目标，最后一个案例除外，其中大部分改造机组为燃气机组。此外，FG+- 胺系统是最常选的碳捕获选项，因为它具有更高的能量输出比，且对燃气机组来说成本更低。图 10.5a 和 b 分别显示了情景 1 和情景 2 的额外可再生能源装机容量。看来，成本较低或容量较高的能源（即小水电、地热能、生物质能和陆上

### 表 10.7 案例研究的 CCS 改造

| Scenario | Taipower Gas-Plant Capacity Factor | Unit | CC Technology |
| :--- | :--- | :--- | :--- |
| 1: Without nuclear energy | 50% | LK1-LK3, SA1, TC1-TC10, TLC1, TLC2 | FG+-B-T |
| | 60% | LK1-LK3, NP4, TLC1, TLC2 | FG+-B-T |
| | 70% | TC1-TC10 | FG+-B-T |
| | | TC1-TC10, TLC1, TLC2 | FG+-B-T |
| | | LK1-LK3 | FG+-B-T |
| 2: With nuclear energy | 50% | LK1-LK3, TT6, TLC1, TLC2 | FG+-B-T |
| | | TC4-TC10 | FG+-B-T |
| | 60% | LK1-LK3, TC4-TC10, TLC1, TLC2 | FG+- |
| | 70% | HH1, TT1-TT7, GY1, TS1-TS5, HTG | FG+- |
| | | LK1-LK3, TLC1, TLC2 | NH3 |
| | | TC10 | PM |

![](img/8adab9bc7be9df1b08268a6fdda6ef51_165_0.png)

![](img/8adab9bc7be9df1b08268a6fdda6ef51_165_1.png)

### 图 10.5 可再生能源扩展 (a) 情景 1 和 (b) 情景 2

风能）更受青睐，只有在其他所有能源均达到其容量上限时才需要额外的光伏（PV）。然而，海上风电在可再生能源扩展中占有最大份额（超过 55%）。

此外，结果表明核电作为能源转型中一种经济的低碳选择的作用。使用核能减少了 2025 年对可再生能源额外发电能力的需求，从而减轻了在中期实现雄心勃勃的可再生能源目标的压力。这看似可能推迟可再生能源的部署，但实际上是为可再生能源技术在长期内逐步部署争取时间，而不会对电网稳定性和电力成本产生重大影响。产生类似效果的是，提高调峰（即燃气）电厂的容量因子会降低运行备用，从而降低电网灵活性，同时给检修排程带来困难。因此，首选策略是使用核能，并让燃气电厂在优化的容量因子下运行。应注意，由于基准条件不同，情景 1 和情景 2 的结果没有直接可比性。





然而，核能发电的总平准化年成本估计为 6.8 亿美元，低于情景 1 和情景 2 之间产生的电力成本增加的差异（见图 10.4）。这表明在本特定情况下核能具有经济效益。

## 10.7 结论

本章开发了一种用于 CCS 和可再生能源部署的最优能源部门规划数学模型。MILP 模型在碳足迹、资源和产能约束下考虑需要满足的能源需求，其目标是确定最优策略，以最小化来自 CC 改造和额外低碳能源的总电力成本增加。此外，该模型允许基于通过 IECM 仿真获得的性能和成本参数，在兼容性考虑下为单个发电机组选择 CC 技术。采用台湾电力部门规划的案例研究来说明所提方法。分析了 2025 年能源结构的两种情景以及提高燃气发电厂产能系数的影响。结果表明，使用核电（情景 2）可降低该部门的额外成本。因此，此类模型可用于深入了解区域、部门或国家能源规划，并为政策制定者提供决策支持。

## 术语表

## 索引和集合

| Symbol | Definition |
|---|---|
| \( i \in \mathbf{I} \) | 低碳能源 |
| \( i \in \mathbf{I}^{\text{ex}} \) | 现有低碳能源 |
| \( i \in \mathbf{I}^{\text{new}} \) | 额外低碳能源 |
| \( j \in \mathbf{J} \) | 热电厂发电机组 |
| \( j \in \mathbf{J}_p \) | 电厂 \( p \) 中的热电厂发电机组 |
| \( j \in \mathbf{J}^s \) | 待改造的热电厂发电机组 |
| \( k \in \mathbf{K} \) | CC 技术 |
| \( p \in \mathbf{P} \) | 热电厂 |

### 参数

| Symbol | Definition |
|---|---|
| \( C_i \) | 能源 \( i \) 的碳足迹（kg CO\(_2\)e/kWh） |
| \( C_j \) | 发电机组 \( j \) 的碳足迹（kg CO\(_2\)e/kWh） |
| \( C_{jk} \) | 发电机组 \( j \) 采用 CC 技术 \( k \) 改造后的碳足迹（kg CO\(_{2e}\)/kWh） |
| \( CF_i \) | 能源 \( i \) 的产能系数 |
| \( CF_j \) | 发电机组 \( j \) 的产能系数 |
| \( D \) | 能源需求（GWh） |
| \( E^{lim} \) | 碳排放限值（kt CO\(_{2e}\)） |
| \( G_i^{ex} \) | 现有能源 \( i \) 的装机容量（GW） |
| \( G_i^{lim} \) | 能源 \( i \) 的产能上限（GW） |
| \( G_j \) | 发电机组 \( j \) 的装机容量（GW） |
| \( G_{jk} \) | 发电机组 \( j \) 采用 CC 技术 \( k \) 改造后的装机容量（GW） |
| \( LCOE_i \) | 能源 \( i \) 的平准化度电成本（USD/kWh） |
| \( LCOE_j \) | 发电机组 \( j \) 的平准化度电成本（USD/kWh） |
| \( LCOE_{jk} \) | 发电机组 \( j \) 采用 CC 技术 \( k \) 改造后的平准化度电成本（USD/kWh） |
| \( M_{pk} \) | 指示 CC 技术 \( k \) 与电厂 \( p \) 兼容性的二进制变量 |
| \( R_i \) | 能源 \( i \) 的能源输出比率 |
| \( R_j \) | 发电机组 \( j \) 的能源输出比率 |
| \( R_{jk} \) | 发电机组 \( j \) 采用 CC 技术 \( k \) 改造后的能源输出比率 |
| \( T \) | 年运行时间（h） |
| \( U^{lim} \) | 天然气消耗上限（kt） |
| \( U_j \) | 发电机组 \( j \) 的天然气消耗量（kg/kWh） |
| \( U_{jk} \) | 发电机组 \( j \) 采用 CC 技术 \( k \) 改造后的天然气消耗量（kg/kWh） |

### 变量

| Symbol | Definition |
|---|---|
| \( e_j \) | 发电机组 \( j \) 的最终碳排放量（kt CO\(_{2e}\)） |
| \( g_i^{ex} \) | 额外能源 \( i \) 的装机容量（GW） |
| \( q_j^{lim} \) | 发电机组 \( j \) 的满载输出（GW） |
| \( u_j \) | 发电机组 \( j \) 的总天然气消耗量（kt） |
| \( x_j \) | 改造发电机组 \( j \) 的额外成本（百万美元） |
| \( y_{jk} \) | 指示为改造发电机组 \( j \) 使用 CC 技术 \( k \) 的二进制变量 |
| \( y_{pk} \) | 指示为电厂 \( p \) 选择 CC 技术 \( k \) 的二进制变量 |

## 参考文献

- Atkins, M. J., Morrison, A. S., Walmsley, M. R. W. 2010. 碳排放点析法（CEPA）在新西兰电力部门减排中的应用。Applied Energy, 87, 982–987.
- Berkenpas, M. B., Fry, J. J., Kietzke, K., Rubin, E. S. 2018. IECM 用户文档：用户手册。卡内基梅隆大学综合环境控制模型团队，匹兹堡，宾夕法尼亚州。
- Bureau of Energy. 2019a. 能源统计年报。www.moeaboe.gov.tw/ECW/english/content/ContentLink.aspx?menu_id=1540.
- Bureau of Energy. 2019b. 温室气体。www.moeaboe.gov.tw/ecw/populace/content/Submenu.aspx?menu_id=14.
- Bureau of Energy. 2019c. 政策与方案。www.moeaboe.gov.tw/ECW/populace/content/Submenu.aspx?menu_id=48.
- Crilly, D., Zhelev, T., 2008. 排放目标与规划：CO2 排放点析法（CEPA）在爱尔兰电力生产部门的应用。Energy, 33, 1498–1507.
- Environmental Protection Administration, 2019 温室气体减量及管理法。https://ghg.epa.gov.tw/greenhouse/greenhouse/greenhouse_page/23/Executive_Yuan. 2019. 政府机构新闻 www.ey.gov.tw/Page/A5E955EAA0487E81/3981b163-a464-4d63-8d03-5ecb2dbd943c.
- Hashim, H., Douglas, P. L., Mazzotti, A., Croiset, E., 2005. 能源规划和 CO2 排放考虑的优化模型。Industrial & Engineering Chemistry Research, 44, 878–990.
- Haszeldine, R. S., Flude, S., Johnson, G., Scott, V., 2018. 为实现巴黎协定承诺的负排放技术和碳捕获与封存。Philosophical Transactions of the Royal Society A: Mathematical, Physical and Engineering Sciences, 376.
- International Energy Agency (IEA). 2018. 世界能源统计要览。IEA, Paris.
- IEA. 2013. 技术路线图：碳捕获与封存。OECD/IEA, Paris.
- Muis, Z. A., Hashim, H., Manan, Z. A., Taha, F. M., Douglas, P. L. 2010. 具有 CO2 减排目标的可再生能源集成发电方案最优规划。Renewable Energy, 35, 2562–2570.
- Ministry of Economic Affairs, 2018. 能源转型白皮书。Ministry of Economic Affairs, Taipei, Taiwan.
- NREL. 2019. 公用事业规模能源技术产能系数。www.nrel.gov/analysis/tech-cap-factor.html.
- Pekala, L. M., Tan, R. R., Foo, D. C. Y., Jeżowski, J. M. 2010. 具有碳足迹约束的最优能源规划模型。Applied Energy, 87, 1903–1910.
- Rosenthal, R. E. 2018. GAMS – 用户指南。GAMS Development Corporation, Washington, DC.
- Taiwan Power Company. 2016. 长期电力发展计划。Taiwan Power Company, Taipei, Taiwan.
- Taiwan Power Company. 2017. 长期负荷预测。Taiwan Power Company, Taipei, Taiwan.
- Taiwan Power Company. 2019. 统计数据。www.taipower.com.tw/tc/page.aspx?mid=43ec1d-29ceck-34db42-ba2e1-4684-9fc8-59881779ac23.
- Tan, R. R., Foo, D. C. Y. 2007. 碳约束部门规划的点析法方法。Energy, 32, 1422–1429.
- Tan, R. R., Ng, D. K. S., Foo, D. C. Y. 2009. 可持续电力生产碳约束规划的点析法方法。Journal of Cleaner Production, 17, 940–944.

# 索引

- **A**
- AHP, 参见 分析层次法（AHP）
- 代数目标技术，97
  - 累积排放负荷，24
  - 累积能量，24
  - 排放负荷，24
  - 排放负荷级联，24
  - 能量级联，24
  - 可行级联，25, 27
  - 不可行级联，25, 27
  - 使用 MS Excel Solver，28
  - 程序，25–26
  - 结构，23–24
- 分析层次法（AHP），100
- 自动目标模型（ATM）
- 碳捕获与封存
  - 使用 LINGO，46–50
  - 使用 MS Excel Solver，46
  - 使用 LINGO，32–34
  - 使用 MS Excel Solver，31
  - 剩余排放负荷，29
  - 剩余能量，29, 30, 33
  - 结构，29, 30, 33
- 阿联酋
  - 碳约束电力生产，111–112
  - 水-能源关联，115–116

- **B**
- 生物能源供应链（BSC）
  - EPPD，130–131
  - 磨坊和种植园，122–124, 131
  - 蒙特卡洛模拟，126–128, 130–131
  - 超结构优化，126–130
- 生物质供应链网络
  - BSCC，78–79
  - BSPD，78–79
  - 程序，77
  - 可再生能源，76–77
- 生物质供应累积曲线（BSCC），78–79, 82–83
- 生物质供应点析法（BSPA），77
- 生物质供应点图（BSPD），78–79, 83
- BSC, 见 生物质供应链（BSC）
- BSCC, 见 生物质供应累积曲线（BSCC）
- BSPA, 见 生物质供应点析法（BSPA）
- BSPD, 见 生物质供应点图（BSPD）

- **C**
- 碳和水约束能源规划，115–117
- 碳捕获与封存（CCS），39–40
  - ATM，44–50
  - CCPD，41–43
  - CSPD，51–53
- 碳捕获系统，41–46, 50, 52, 53, 61–68
  - 碳捕获规划图（CCPD），42
  - 补偿电力，41
  - 寄生能量损耗比，42
  - 改造，程度，41–42
  - 超结构方法
    - 厂址级，64–68
    - 部门级，61–64
- 碳约束能源规划（CCEP），57–60, 109–112
  - 碳强度，5
  - 超结构方法
    - Excel Solver，59–60
    - 超结构表示，57–58
  - 水足迹，19





## C
碳排放点分析 (CEPA), 8, 18-19, 126-127

### China
- 生物质供应链网络, 76-83
- 能源部门规划, 73-76
- 城市固体废物 (MSW), 83-87

### India
- 电力部门, 92-94
- 政策与方案, 95-96
- 可再生能源, 94-95

碳中和能源, 74

### Carbon storage pinch diagram (CSPD)
- 瓶颈点, 52
- 编制程序, 51-52

CC, 参见 碳捕获 (CC)
CCEP, 参见 碳约束能源规划 (CCEP)
CCEPD, 参见 碳捕获规划图 (CCPD)
CCS, 参见 碳捕获与封存 (CCS)
CCUS 系统, 参见 CO2 捕获、利用与封存 (CCUS) 系统
CCU 系统, 参见 CO2 捕获与利用 (CCU) 系统
CEPA, 参见 碳排放点分析 (CEPA)

化学链燃烧, 40

### China
- 碳排放点分析, 生物质供应链网络, 76-83
- 能源部门规划, 73-76
- 国际期刊, 74, 76 期刊, 74-75
- 城市固体废物 (MSW), 83-87

CHP 系统, 参见 联合供热与供电 (CHP) 系统
气候变化, 工艺集成, 6-8
CO2 捕获、利用与封存 (CCUS) 系统, 40
CO2 捕获与利用 (CCU) 系统, 40
联合循环发电, 113

### 联合供热与供电 (CHP) 系统
122, 132

CSPD, 参见 碳储存点图 (CSPD)

## D
脱碳技术, 5-6
淡化技术, 113

## E
EFB, 参见 空果串 (EFB)

### Electricity
- 中国, 77-79
- 印度, 92-94
- 马来西亚, 122-123
- 台湾, 138-141
- 阿联酋, 107-109

空果串 (EFB), 122

### 能源规划点图 (EPPD), 11-21, 41, 51, 74, 77-83, 130-131
- 需求复合曲线, 15
- 来源复合曲线, 15

能源规划问题, 参见 碳约束能源规划
能源部门规划, 参见 碳约束能源规划
能源-水关联, 113-115
EPPD, 参见 能源规划点图 (EPPD)

## G
GHG 排放, 参见 温室气体 (GHG) 排放

### 图形定目标技术
- CPD, 41-43
- CSPD, 51-53
- 环境足迹, 19-21
- EPPD, 11-17
- 瓶颈点, 18-19

### 温室气体 (GHG) 排放, 3
- 马来西亚, 121
- 台湾, 139
- 技术楔, 6
- 阿联酋, 108

## H
热交换器网络 (HENs), 7
热集成, 7
HENs, 参见 热交换器网络 (HENs)

## I
IECM, 参见 集成环境控制模型 (IECM)
ILP, 参见 整数线性规划 (ILP)

### India
- CEPA, 96-103
- 电力部门, 92-94 (另参见 发电厂)
- 多目标 CEPA, 100-103
- 政策与方案, 95-96
- 可再生能源, 94-95
- 单目标 CEPA, 96-100

整数线性规划 (ILP), 64
集成环境控制模型 (IECM), 137

## L
土地足迹, 19
全生命周期碳排放核算 (LCCA), 84-85
线性混合规则, 11

### 线性规划 (LP), 8, 30
- 碳捕获与封存厂级, 64-68
- 部门级, 61-64
- 碳约束能源规划问题, 57-60

## M
### Malaysia
- BSC, 参见 生物质能源供应链 (BSC)
- 热值, 生物质, 125
- 发电份额, 122-123
- EPPD, 130-131
- 磨坊和种植园, 122-124

质量集成, 7, 138
数学规划, 参见 超结构方法
MED, 参见 多效蒸馏 (MED)
MILP, 参见 混合整数线性规划 (MILP)
MINLP, 参见 混合整数非线性规划 (MINLP)
混合整数线性规划 (MILP), 47
混合整数非线性规划 (MINLP), 64, 68
蒙特卡洛模拟, 126-128, 130-131
MOPC, 参见 多目标优先成本 (MOPC)
MSF, 参见 多级闪蒸 (MSF)
MSW, 参见 城市固体废物 (MSW)
多效蒸馏 (MED), 113

### 多目标
- 碳排放点分析, 100-103
- 优先成本 (MOPC), 101-102

### 多周期
- 自动定目标模型 (ATM), 109
- 碳约束能源规划 (CCEP), 109-112

多级闪蒸 (MSF), 113

### 城市固体废物 (MSW)
- 碳排放与废物, 87
- 碳减排潜力, 86
- CEPA 定目标, 86
- LCCA, 85
- 场景设计, 85-86
- 系统边界, 84-85

## N
负排放技术 (NETs), 59

## O
### 油棕
- 叶 (OFP), 122
- 干 (OPT), 122

OPE, 参见 油棕叶 (OFP)
OPT, 参见 油棕干 (OPT)
氧燃料燃烧, 39-40

## P
### 棕榈
- 核壳 (PKS), 122
- 中果皮纤维 (PMF), 122
- 油厂污水 (POME), 122

### 棕榈油磨坊和种植园；另参见 生物质
- 生物质能源供应链 (BSC)
  - 位置, 123-131

PKS, 参见 棕榈核壳 (PKS)
行星边界, 4-5
PMF, 参见 棕榈中果皮纤维 (PMF)
POME, 参见 棕榈油厂污水 (POME)
后燃烧捕获, 39

### 发电厂
- 印度
  - 产能, 98, 99
  - 数据, 97
  - MOPC 与权重因子对比, 101-102
  - 帕累托最优前沿, 101-102
  - 可持续性指标, 100
- 台湾
  - CC 技术, 141, 143
  - 发电机组, 141-142

前燃烧捕获, 39

## T
### 台湾
- 基准能源, 139-141, 146-147
- CCEP, 138
- CCS 改造, 148
- 电力需求与供应, 139
- 电力部门, 138-140 (另参见 发电厂)
- 排放限值, 139-140
- GHG 排放, 139
- 可再生能源, 143-144
- 火电厂, 139
- 总电力成本与燃气电厂产能对比, 147-148

TARANG, 参见 实时监测与增长传输应用 (TARANG)
技术楔, 6
火电厂, 参见 发电厂
阈值问题, 19
实时监测与增长传输应用 (TARANG), 95

## R
### 可再生能源 (RE)
- 中国, 76-77
- 印度, 94-95
- 台湾, 143-144
- 阿联酋, 109-110

资源保护网络, 40
反渗透 (RO), 113

## S
太阳能光伏 (PV), 97, 138, 149

### 超结构方法
- 碳捕获系统厂级, 64-68
- 部门级, 61-64
- 碳约束能源规划问题
  - 配置, 59-60
  - Excel Solver, 59-60

## U
UNFCCC, 参见 联合国气候变化框架公约 (UNFCCC)

### 阿拉伯联合酋长国 (UAE)
- 自动定目标模型, 111-112
- 碳约束能源规划, 115-117
- 碳约束能源规划, 109-112
- CO2 排放数据, 109-110
- 能源生产, 109-110
- 能源-水关联, 113-115
- 未来能源计划, 107-109
- GHG 排放, 108

联合国气候变化框架公约 (UNFCCC), 4

## W
水足迹, 19-21
水强度, 114

