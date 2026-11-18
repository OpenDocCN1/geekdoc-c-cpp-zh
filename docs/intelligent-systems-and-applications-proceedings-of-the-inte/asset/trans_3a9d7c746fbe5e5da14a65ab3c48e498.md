

其中 diff(FSPattern_first, FSPattern_second) = |NumoCf_first - NumoCf_second| + |NumoDir_first - NumoDir_second| + |NumoSH_first - NumoSH_second| + |NumoPL_first - NumoPL_second| + |NumoBin_first - NumoBin_second| 。并且 diff(FSPattern_second, FSPattern_first) = |NumoDir_second - NumoDir_first| + |NumoSH_second - NumoSH_first| + |NumoPL_second - NumoPL_first| + |NumoBin_second - NumoBin_first| +

NumoDir_first 和 NumoDir_second 表示根目录和二级目录中簇头的目录数量；NumoSH_first 和 NumoSH_second 是根目录和二级目录中簇头的 shell 脚本文件数量；NumoCf_first 和 NumoCf_second 代表根目录和二级目录中簇头的 C 语言文件数量；NumoPL_first 和 NumoPL_second 表示根目录和二级目录中簇头的 Perl 语言文件数量，NumoBin_first 和 NumoBin_second 表示根目录和二级目录中簇头的二进制文件数量，等等。文件结构相似性的概念是：在观察了大量恶意软件后，我们发现如果两个恶意软件来自同一家族，则其文件类型和文件数量将相似。

根据公式 4 到公式 7，完整的相似度量如公式 8 所示。Similarity(fc) = w1 . CodeSim(f,c) + w2 . BinarySim(f,c) + w3 . FnameSim(f,c) + w4 . StrucSim(f,c) ...(8)

其中 w1、w2、w3、w4 表示这些特征的权重。为了获得最优权重，使用反向传播神经网络来确定每个权重的值。

## 5 结论

随着蜜罐部署的普及，网络安全人员有可能捕获更多恶意软件。所提系统旨在对蜜罐捕获的恶意软件进行分类。该系统从捕获的恶意软件中提取源代码内容、二进制文件特征、文件结构特征和文件名，用于对恶意软件进行分类。设计了一种新的增量聚类算法以提高效率。所提方法并非旨在替换任何现有安全工具。它是一种互补方法，用于了解攻击者的整体行为。分类报告的结果可以帮助网络安全人员决定应采取哪些行动。实时采取适当行动可以降低攻击者造成的损失和损害。未来，组织可以构建本体论来描述恶意软件的行为。它还可以与现有安全运营系统集成，为网络安全人员提供更全面的信息。

## 参考文献

- 1. Cesare, S. 和 Xiang, Y. (2010). 使用结构化控制流对恶意软件进行分类 第 8 届澳大利亚并行与分布式计算研讨会论文集 (AusPDC 2010), 107, 61-70.
- 2. Cesare, S., Xiang, Y., Zhou, W. (2013). Malwise—一种用于打包和多态恶意软件的有效高效分类系统。IEEE 计算机学报, 62(6), 1193-1206.
- 3. Gheorgheșcu, M. (2005). 一种自动化病毒分类系统。病毒公报会议, 294-300.
- 4. Girhell, D. 和 Tran, N. (1999). Sim：一种用于检测计算机程序相似性的实用程序。第 30 届 SIGCSE 技术研讨会论文集, 266-270.
- 5. Jain, S. 和 Meena, Y. K. (2011). 用于恶意软件检测的字节级 n-gram 分析。载于《计算机网络与智能计算》（第 51-59 页）。Springer Berlin Heidelberg.
- 6. Kolter, J. Z. 和 Maloof, M. A. (2006). 学习在野外检测和分类恶意可执行文件。机器学习研究杂志, 6, 2721-2744.
- 7. Nataraj, L., Yegneswaran, V., Porras, P., & Zhang, J. (2011). 使用二进制纹理分析和动态分析对恶意软件分类进行比较评估。第 4 届 ACM 安全与人工智能研讨会论文集, 21-30.
- 8. Rieck, K., Trinius, P., Willems, C., Holz, T. (2011) 使用机器学习对恶意软件行为进行自动分析。计算机安全杂志, 19(4), 639-668.
- 9. Rokach, L., Romano, R., Maimon, O. (2008). 医学叙事报告中的否定识别。信息检索, 11(6), 499-538
- 10. Tahar, G., Rokach, L., Shahar, Y. (2012). Mal-ID：使用公共段分析和元特征的自动化恶意软件检测。机器学习研究杂志, 13, 949-979.
- 11. Willems, C., Holz, T., Freiling, F. (2007). 使用 CWSandbox 进行自动化动态恶意软件分析 [J]。IEEE 安全与隐私, 2(5), 32-39
- 12. Ye, Y., Wang, D., Li, T., Ye, D., & Jiang, Q. (2008). 一种基于关联挖掘的智能 PE 恶意软件检测系统。计算机病毒学杂志, 4(4), 323–334.
- 13. Ye, Y., Chen, L., Wang, D., Li, T., Jiang, Q., & Zhao, M. (2009). Smbd：一种使用带袋装的 SVM 集成的可解释字符串基础恶意软件检测系统。计算机病毒学杂志, 5(4), 283-293.
- 14. Ye, Y., Li, T., Huang, K., Jiang, Q., & Chen, Y. (2010). 用于从大型不平衡灰名单中检测恶意软件的层次关联分类器 (HAC)。智能信息系统杂志, 35(1), 1-20.
- 15. Zhang, B., Yin, J., Hao J, Zhang, D., Wang, S. (2007). 基于集成学习的恶意代码检测。计算机科学讲义, 4610, 468-477.
- 16. Zhang, J., Porras, P., Yegneswaran, V. (2009) Host-Rx：基于概率行为模型的自动化恶意软件诊断。技术报告，SRI 国际研究所。
- 17. Zhao, H., Xu, M., Zheng, N., Yao, J., Ho, Q. (2010). 基于行为因子分析的恶意可执行文件分类。国际电子教育、电子商务、电子管理和电子学习会议论文集, 502-506

## WSD-AIS：一种针对 Web 垃圾邮件的人工免疫系统方法

Yan Zhu, Fan Yang, 和 Shouhong Tang
西南交通大学信息科学与技术学院，成都，中国
yzhu@swjtu.edu.cn, {yangfan57319, magicdreams}@163.com

摘要。Web 垃圾邮件是一个严重的普遍问题，它会导致 Web 信息安全问题，降低 Web 质量，并通过误导搜索引擎提升某些网页排名（高于其应得排名）来损害用户的合法权益。Web 垃圾邮件检测是一个分类问题。本文讨论了一种基于人工免疫系统的方法（WSD-AIS）来对抗 Web 垃圾邮件。在此方法中，Web 垃圾邮件是一种入侵抗原，由一组成熟抗体表示的检测模型可以通过人工免疫机制发现 Web 垃圾邮件。此外，为提高性能，仔细选择了特征。我们的实验结果表明，与 Naïve Bayes 相比，所提方案在处理不平衡数据集方面更加稳健，并且可以使用相对较少的特征实现满意性能。WSD-AIS 方法能够检测出比 Naïve Bayes 多得多的被垃圾邮件感染的 Web 主机。

关键词：Web 垃圾邮件检测，人工免疫系统，特征选择

## 1 引言

搜索结果页面顶部的网站可能会为其所有者带来比其他网站更多的优势。Web 垃圾邮件发送者使用伎俩误导搜索引擎，将某些页面排名提高到高于其实际质量应得的位置。Web 垃圾邮件是一种巨大的威胁，并造成了许多麻烦，因为：1) Web 垃圾邮件降低了搜索结果的质量，使用户失去对搜索引擎的信任；2) Web 垃圾邮件发送者通过欺骗 Web 用户获利；3) Web 垃圾邮件发送者鼓励恶意软件和恶意内容的传播以及网络钓鱼攻击；4) Web 垃圾邮件损害了包括电子政务和电子商务在内的大量合法 Web 应用程序的可靠性和权威性。

近年来，人们从生物系统中汲取灵感，为机器学习系统提出了一些新方法，包括人工神经网络 (ANN)、遗传算法 (GA)、人工免疫系统 (AIS) 等。AIS [1] 是由生物体或细胞组成的复杂系统，负责机体防御某些抗原和病毒。自身生物体来自系统内部或被免疫系统接受。非自身来自外部环境和

