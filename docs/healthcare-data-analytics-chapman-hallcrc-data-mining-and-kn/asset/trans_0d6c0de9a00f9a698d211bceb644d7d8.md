

## 第一部分

### 医疗数据源与基础分析

## 第2章

### 电子健康记录：综述

Rajivur Rahman
计算机科学系
韦恩州立大学
密歇根州底特律
rajirurahman@wayne.edu

Chandan K. Reddy
计算机科学系
韦恩州立大学
密歇根州底特律
reddy@cs.wayne.edu

- 2.1 引言 .................................................... 22
- 2.2 EHR发展史 ................................................ 22
- 2.3 EHR组成部分 ............................................. 24
  - 2.3.1 行政系统组件 ........................ 24
  - 2.3.2 实验室系统组件与生命体征 .............. 24
  - 2.3.3 放射科系统组件 ............................. 25
  - 2.3.4 药房系统组件 .............................. 26
  - 2.3.5 计算机化医嘱录入（CPOE） ............... 26
  - 2.3.6 临床文档 .................................. 27
- 2.4 编码系统 .................................................. 28
  - 2.4.1 疾病国际分类（ICD） .......... 28
    - 2.4.1.1 ICD-9 ............................................... 29
    - 2.4.1.2 ICD-10 .............................................. 30
    - 2.4.1.3 ICD-11 .............................................. 31
  - 2.4.2 现行操作术语（CPT） .................... 32
  - 2.4.3 医学临床术语系统化命名法（SNOMED-CT） . 32
  - 2.4.4 逻辑观测识别符名称和编码（LOINC） . 33
  - 2.4.5 RxNorm .................................................... 34
  - 2.4.6 功能、残疾与健康国际分类（ICF） ... 35
  - 2.4.7 诊断相关分组（DRG） .......................... 37
  - 2.4.8 统一医学语言系统（UMLS） .................. 37
  - 2.4.9 医学数字成像与通信（DICOM） .. 38
- 2.5 EHR的优势 ................................................. 38
  - 2.5.1 增强收入 ........................................ 38
  - 2.5.2 避免的成本 ........................................... 39
  - 2.5.3 其他益处 ..................................... 40
- 2.6 采用EHR的障碍 ...................................... 40
- 2.7 使用EHR数据的挑战 .................................. 45
- 2.8 表型算法 ........................................ 47
- 2.9 结论 ................................................... 51
- 参考文献 ........................................................ 52

- [5] Charu C. Aggarwal 和 Philip S. Yu. *保护隐私的数据挖掘：模型与算法*. Springer. 2008.
- [6] Eta S. Berner. *临床决策支持系统*. Springer, 2007.
- [7] Richard J. Bolton 和 David J. Hand. 统计欺诈检测：综述. *统计科学*, 17(3):235–249, 2002.
- [8] Charles P. Friedman. *生物医学信息学评估方法*. Springer, 2006.
- [9] Robert A. Greenes. *临床决策支持：前方之路*. Academic Press, 2011.
- [10] William Hersh. *信息检索：健康与生物医学视角*. Springer, 2008.
- [11] Daniel A. Keim. 信息可视化与可视数据挖掘. *IEEE可视化与计算机图形学汇刊*, 8(1):1–8, 2002.
- [12] J. Manyika, M. Chui, B. Brown, J. Bughin, R. Dobbs, C. Roxburgh, 和 A. H. Byers. 大数据：创新、竞争和生产力的下一个前沿. 麦肯锡全球研究院报告, 2011年5月.
- [13] Kunio Doi. 医学影像中的计算机辅助诊断：历史回顾、现状与未来潜力. *计算机化医学影像与图形*, 31:2007.
- [14] W. Hersh. *信息检索：健康与生物医学视角*. Springer, 2009.
- [15] R. B. Haynes, K. A. McKibbon, C. J. Walker, N. Ryan, D. Fitzgerald, 和 M. F. Ramsden. 临床环境中MEDLINE的在线访问：使用与有用性研究. *内科学年鉴*, 112(1):78–84, 1990.
- [16] B. Vogelstein, N. Papadopoulos, V. E. Velculescu, S. Zhou, J. Diaz, L. A., 和 K. W. Kinzler. 癌症基因组景观. *科学*, 339(6272):1546–1558, 2013.
- [17] P. Edn, C. Ritz, C. Rose, M. Fern, 和 C. Peterson. 传统临床标志物在乳腺癌预后中的效力与微阵列基因表达谱相似. *欧洲癌症杂志*, 40(12):1837–1841, 2004.
- [18] Rashid Hussain Khokhar, Rui Chen, Benjamin C.M. Fung, 和 Siu Man Lau. 量化隐私保护健康数据发布的成本与收益. *生物医学信息学杂志*, 50:107–121, 2014.
- [19] Adam Sadilek, Henry Kautz, 和 Vincent Silenzio. 从社交互动中建模疾病传播. 在 *第六届国际AAAI博客与社交媒体会议论文集（ICWSM 12）* 中，第322–329页, 2012.
- [20] L. Jensen, J. Saric, 和 P. Bork. 生物学家的文献挖掘：从信息检索到生物学发现. *自然评论遗传学*, 7(2):119–129, 2006.
- [21] P. Zweigenbaum, D. Demner-Fushman, H. Yu, 和 K. Cohen. 生物医学文本挖掘的前沿：当前进展. *生物信息学简报*, 8(5):358–375, 2007.
- [22] S. M. Meystre, G. K. Savova, K. C. Kipper-Schuler, 和 J. F. Hurdle. 从电子健康记录文本文档中提取信息：近期研究综述. *医学信息学年鉴*, 第128–144页, 2008.
- [23] Daniel Keim 等. *可视分析：定义、过程与挑战*. Springer Berlin Heidelberg, 2008.
- [24] K. Wongsusphasawat, J. A. Guerra Gomez, C. Plaisant, T. D. Wang, M. Taieb-Maimon, 和 B. Shneiderman. LifeFlow：事件序列概览可视化. 在 *SIGCHI人机交互会议论文集* 中，1747-1756. ACM, 2011.
- [25] Thomas C. Rindflesch. 隐私、信息技术与医疗保健. *ACM通讯*, 40(8):92-100, 1997.
- [26] E. W. Steyerberg. *临床预测模型*. Springer, 2009.
- [27] E. E. Schadt. 分子网络作为常见人类疾病的传感器和驱动因素. *自然*, 461(7261):218-223, 2009.
- [28] Min Chen, Sergio Gonzalez, Athanasios Vasilakos, Huasong Cao, 和 Victor C. Leung. 体域网：综述. *移动网络与应用*, 16(2):171-193, 2011年4月.
- [29] Catherine M. DesRoches 等. 门诊中的电子健康记录：医师全国调查. *新英格兰医学杂志* 359(1):50-60, 2008.
- [30] Richard Hillestad 等. 电子病历系统能否改变医疗保健？潜在的健康效益、节约和成本. *健康事务* 24(5):1103–1117, 2005.
- [31] Stanley R. Sternberg. 生物医学图像处理. *计算机* 16(1):22-34, 1983.
- [32] G. Acampora, D. J. Cook, P. Rashidi, A. V. Vasilakos. 医疗保健中的环境智能综述. *IEEE论文集*, 101(12):2470-2494, 2013年12月.
- [33] U. Varshney. 普适医疗与无线健康监测. *移动网络与应用* 12(2–3):113-127, 2007.
- [34] Steven M. Paul, Daniel S. Mytelka, Christopher T. Dunwiddie, Charles C. Persinger, Bernard H. Munos, Stacy R. Lindborg, 和 Aaron L. Schacht. 如何提高研发生产力：制药行业的重大挑战. *自然评论药物发现* 9 (3):203-214, 2010.
- [35] R. Amarasingham, L. Plantinga, M. Diener-West, D. Gaskin, 和 N. Powe. 临床信息技术与住院患者结局：多中心医院研究. *内科学档案* 169(2):108–114, 2009.
- [36] Athanasios Papoulis. *信号分析*. McGraw-Hill: New York, 1978.
- [37] Robert H. Shumway 和 David S. Stoffer. *时间序列分析及其应用：附R示例*. Springer: New York, 2011.
- [38] Robert F. Woolson 和 William R. Clarke. *生物医学数据分析统计方法*, 第371卷. John Wiley & Sons, 2011.
- [39] Edward H. Shortliffe 和 James J. Cimino. *生物医学信息学*. Springer, 2006.
- [40] Mitsa Thephano. *时序数据挖掘*. Chapman and Hall/CRC Press, 2010.
- [41] http://jania.bmj.com/
- [42] http://www.journals.elsevier.com/journal-of-biomedical-informatics/
- [43] http://www.jmir.org/
- [44] http://jbhi.embs.org/
- [45] http://mdm.sagepub.com/
- [46] http://www.ijmijournal.com/
- [47] http://www.journals.elsevier.com/artificial-intelligence-in-medicine/
- [48] http://clinfowiki.org/wiki/index.php/Leading_Health_Informatics_and_Medical_Informatics_Journals
- [49] http://www.amia.org/
- [50] http://www.imia-medinfo.org/
- [51] http://www.efmi.org/

