

![](img/50a51346ec471db6f667fc996890a01c_75_0.png)

## 图 2.3: 白内障表型算法流程图，摘自 [98].

持续时间、心率和总体分类，以及心脏病学家对结果解读的叙述文本 [105].

最近，研究人员一直在将电子健康记录（EHR）数据与生物数据库（生物库）相关联。最流行的生物库是 DNA 样本的集合。医院和诊所可以采集 DNA

| | ICD | CPT | Lab | Medication | Clinical notes |
|---|---|---|---|---|---|
| Availability | High | High | High | Medium | Medium |
| Recall | Medium | Poor | Medium | Inpatient: High Outpatient: Variable | Medium |
| Precision | Medium | High | High | Inpatient: High Outpatient: Variable | Medium |
| Format | Structured | Structured | Mostly Structured | Structured | Structured |
| Pros | Easy to work with, good approximation of disease status | Easy to work with, high precision | High data validity | High data validity | More details about the doctors' thoughts |
| Cons | Disease code often used for screening, therefore disease might not be there | Missing data | Data normalization and ranges | Prescribed not necessarily taken | Difficult to process |

来自患者用于常规检测的血液样本的 DNA 样本。Marshfield Clinic 的个性化医学研究人群（PMRP）项目拥有 20,000 名个体的生物库 [107]。类似的 DNA 生物库存在于 EMERGE 网络站点、Northwestern University、Geisinger Health System、Mount Sinai School of Medicine 及其他地方。eMERGE 网络由国家人类基因组研究所（NHGRI）资助和组织，截至目前已创建并验证了二十一个基于 EHR 的表型算法（参见表 2.3）。其使命是开发、传播和应用方法，将 DNA 生物库和 EHR 系统结合起来，用于大规模、高通量的遗传研究 [108]。但从 EHR 中提取的表型信息可能具有挑战性。在将 EHR 整合到遗传研究之前，表型验证非常重要。通过验证 eMERGE 网络的 EHR 衍生表型，Newton 等人报告了以下要点 [109]:

- 多站点验证可提高表型算法的准确性
- 验证目标应仔细考虑并明确定义
- 指定变量审查的时间范围可缩短验证时间并提高准确性
- 使用重复测量需要定义相关时间段并指定要研究的最有意义的值
- 患者在健康计划中的流入和流出（暂时性）可能导致数据不完整或碎片化
- 审查范围应仔细定义
- 合并 EMR 和研究数据时需要特别小心
- 药物数据可以使用索赔、已发药或已处方药物进行评估
- 算法开发和验证作为迭代过程效果最佳
- 由内容专家或结构化病历审查进行验证可以提供准确结果

## 表 2.3: eMERGE 网络开发的表型算法

| Phenotype | EHR data used to characterize phenotype | Institution |
| :--- | :--- | :--- |
| Atrial Fibrillation — Demonstration Project | CPT Codes, ICD 9 Codes, Natural Language Processing | Vanderbilt University |
| Cardiac Conduction (QRS) | CPT Codes, ICD 9 Codes, Laboratories, Medications, Natural Language Processing | Vanderbilt University |
| Cataracts | CPT Codes, ICD 9 Codes, Medications, Natural Language Processing | Marshfield Clinic Research Foundation |
| Clopidogrel Poor Metabolizers | CPT Codes, ICD 9 Codes, Laboratories, Medications, Natural Language Processing | Denny's Group at Vanderbilt, VESPA — Vanderbilt Electronic Systems for Pharmacogenomic Assessment |
| Crohn's Disease — Demonstration Project | ICD 9 Codes, Medications, Natural Language Processing | Vanderbilt University |
| Dementia | ICD 9 Codes, Medications | Group Health Cooperative |
| Diabetic Retinopathy | CPT Codes, ICD 9 Codes, Laboratories, Medications, Natural Language Processing | Marshfield Clinic Research Foundation |
| Drug Induced Liver Injury | ICD 9 Codes, Laboratories, Medications, Natural Language Processing | Columbia University |
| Height | ICD 9 Codes, Laboratories, Medications | Northwestern University |
| High-Density Lipoproteins (HDL) | ICD 9 Codes, Laboratories, Medications, Natural Language Processing | Marshfield Clinic Research Foundation |
| Hypothyroidism | CPT Codes, ICD 9 Codes, Laboratories, Medications, Natural Language Processing | Vanderbilt University, Group Health Cooperative, Northwestern University |
| Lipids | ICD 9 Codes, Laboratories, Medications | Northwestern University |
| Multiple Sclerosis — Demonstration Project | ICD 9 Codes, Medications, Natural Language Processing | Vanderbilt University |
| Peripheral Arterial Disease | CPT Codes, ICD 9 Codes, Laboratories, Medications, Natural Language Processing | Mayo Clinic |
| Red Blood Cell Indices | CPT Codes, ICD 9 Codes, Laboratories, Medications, Natural Language Processing | Mayo Clinic |
| Rheumatoid Arthritis — Demonstration Project | ICD 9 Codes, Medications, Natural Language Processing | Vanderbilt University |
| Severe Early Childhood Obesity | ICD 9 Codes, Medications, Natural Language Processing, Vital Signs | Cincinnati Children's Hospital Medical Center |
| Type 2 Diabetes — Demonstration Project | ICD 9 Codes, Laboratories, Medications, Natural Language Processing | Vanderbilt University |
| Type 2 Diabetes Mellitus | ICD 9 Codes, Laboratories, Medications | Northwestern University |
| Warfarin dose/response | Laboratories, Natural Language Processing | Vanderbilt University |
| White Blood Cell Indices | CPT Codes, ICD 9 Codes, Laboratories, Medications | Group Health Cooperative |

来源：摘自 [110].

在使用表型算法之前，数据必须归一化为标准表示。基于自然语言处理（NLP）的工具已广受欢迎，用于从自由文本中提取结构化信息。多项研究表明，编码数据不足或不准确，无法识别疾病队列 [111, 112]。叙述文本中的信息补充了结构化数据。有研究报告称，NLP 处理的笔记提供了更有价值的数据来源。例如，Penz 等人报告称，ICD-9 和 CPT 代码在检测与中心静脉导管相关的不良事件时识别出的病例少于 11%，而 NLP 方法达到 0.80 的特异性和 0.72 的灵敏度 [113]。广泛使用的通用 NLP 工具包括 MedLEE（医学语言提取与编码系统）[114]、cTAKES（临床文本分析与知识提取系统）[115]、MetaMap [116] 和 KnowledgeMap [117]。它们都已成功应用于使用 EHR 数据进行表型分析。有针对特定任务的 NLP 方法可用，旨在从临床文本中提取特定概念。

个人的 DNA 序列在原始格式下大小可能非常大（从数百 GB 到 TB），超出了当前 EHR 系统的处理能力。存储、管理和转换如此大容量的数据存储库是困难的。可以应用高效的数据压缩技术来解决这个问题。全基因组关联研究（GWAS）在过去十年中成为遗传分析的主流。通常，GWAS 会调查约 500,000 个或更多的遗传变异（单核苷酸多态性），以查看变异与可观察性状之间的关联。它比较病例与对照的 SNPs 以发现有意义的知识。除了性状，我们还可以识别决定特定药物反应的 SNPs。一个个体可能对某种药物产生不良反应，而其他人则不会。个体的基因图谱可用于个性化医疗。遗传数据的一大优势是，该个体的 SNPs 相同，不会基于给定/疑似疾病而改变。同一组数据也可用于不同的表型研究。研究人员正在努力整合遗传信息，以增强临床决策支持。例如，Vanderbilt University 的研究人员正在实施用于护理和治疗决策增强的药基因组学研究（PREDICT）[118]。St. Jude Children’s Research Hospital 也拥有多重基因分型平台，用于提供决策支持 [119].

## 2.9 结论

电子健康记录是医院和医疗实践中患者护理显而易见且不可避免的未来。本章讨论了 EHR 的几个方面。最近，由于“意义使用立法和报销 [120]”，EHR 系统在美国正在获得全国范围的流行。它正在全国范围内的医院、学术医学中心和门诊诊所广泛安装。除了改善患者护理、安全性和降低成本等医疗保健益处外，它还为临床和转化研究创造了巨大机遇。EHR 的广泛采用可以促进医疗服务质量、安全性和效率的提高，最重要的是，促进公共健康。尽管具有巨大的潜在益处，EHR 的成功部署仍有几个挑战需要克服。将 EHR 数据用于研究目的存在显著局限性。在技术时代，必要的法律远远滞后。虽然其他发达国家已显示出广泛采用，但在美国，总体采用率仍然相当低。当前更大的政府举措和增强的标准化可以带来更光明的医疗明天。

## 致谢

该工作部分得到国家科学基金会资助 IIS-1231742 的支持。

