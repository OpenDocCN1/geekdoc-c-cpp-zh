

两种算法 PPS+ 和 TEM-SES 的性能。PPS+ 是 PPS ([8]) 的扩展算法，旨在解决相同的问题。每个实验值均为 10 次重复实验的平均值。我们改变两个用户指定的阈值（即最小支持和最大时间持续时间），以观察我们所提算法的性能。

图 5 显示了在最大时间持续时间设置为 7 时，不同最小实用性阈值下的执行时间和内存消耗。如图 5 所示，当最小支持阈值小于 20% 时，TEM-SES 的运行速度比 PPS+ 快 2.5 倍以上。此外，PPS+ 会生成许多非目标事件，并且当最小实用性阈值小于 20% 时，PPS+ 的内存消耗会迅速增加。此外，图 6 显示了不同最大时间持续时间下的执行时间和内存消耗。根据观察，TEM-SES 的运行速度比 PPS+ 快，且内存开销较好。

| 参数 | 描述 | 默认值 |
|---|---|---|
| D | 复杂事件序列中的时间点数量 | 1000 |
| N | 事件类型的数量 | 80 |
| T | 同时发生事件的平均数量 | 8 |
| E | 频繁事件的数量 | 50 |
| L | 事件的平均长度 | 3 |
| S | 平均支持度 | 4% |

![](img/207b1156b3e1975e9436d1783250becc_541_0.png)

图 5. 不同最小支持阈值下的算法比较

![](img/207b1156b3e1975e9436d1783250becc_541_1.png)

图 6. 不同最大时间持续时间下的算法比较

## 5 结论与未来工作

本文提出了一种从复杂事件序列中发现频繁目标事件的新框架，该领域迄今尚未被探索。在所提框架中，我们将用户感兴趣的特殊类型事件纳入考虑，以挖掘目标事件。实验结果表明，所提 TEM-SES 算法在执行时间和内存消耗方面显著优于 PPS+（该算法扩展自最先进的算法）。

尽管这是解决频繁目标事件挖掘问题的首个工作，但未来工作中仍有大量探索空间。例如，本工作仅考虑了包含同时事件的串行事件，未考虑注入事件、并行事件或闭合事件等不同类型的事件。此外，我们还计划将所设计的框架应用于现实世界应用中构建有效的预测模型。

## 参考文献

- 1. Agrawal, R. and Srikant, R.: 挖掘关联规则的快速算法. In: 第20届超大型数据库国际会议 (VLDB), pp. 487-499, San Francisco (1994)
- 2. Casas-Garriga, G.: 发现序列数据中的无界事件. In: 第7届欧洲知识发现与数据挖掘原理与实践会议 (PKDD), pp. 83-94, Croatia (2003)
- 3. Garofalakis, M., Rasti, N. R., and Shim, K.: Spirit: 带约束正则表达式的序列模式挖掘. IEEE Transactions on Knowledge and Data Engineering, 14(3), 530-552 (2002)
- 4. Huang, K.-Y., and Chang, C.-H.: 从复杂序列中高效挖掘频繁事件. Information Systems, 33, 96-114 (2008)
- 5. Hwang, K., Cai, M., Chen, Y., and Qin, M.: 基于异常 Internet 事件加权签名生成的混合入侵检测. IEEE Transactions on Dependable and Secure Computing, 41-55 (2007)
- 6. Laxman, S., Sastry, P. S., and Unnikrishnan, K. P.: 在事件流中查找频繁事件的快速算法. In: 第13届知识发现与数据挖掘国际会议 (KDD), pp. 410-419, New York (2007)
- 7. Luo, J. and Bridges, S. M.: 用于入侵检测的模糊关联规则和模糊频繁事件挖掘. International Journal of Intelligent Systems, 15(8), 205-214 (2000)
- 8. Ma, X., Pang, H., and Tan, K. L.: 使用最小出现次数查找受约束的频繁事件. In: 第4届IEEE数据挖掘国际会议 (ICDM), pp. 471-474, Brighton (2004)
- 9. Mannila, H., Toivonen, H., and Verkamo, A. I.: 发现事件序列中的频繁事件. Data Mining and Knowledge Discovery (DMKD), 1(3), 259-289 (1997)
- 10. Lin, Y.-F., Shie, H.-H., Yang, Y.-C., and Tseng, Vincent S.: 基于实时和连续的护理推荐框架设计. International Journal of Environmental Research and Public Health (IJERPH), 11(4), 4262-4279 (2014)
- 11. Pei, J., Han, J., Mortazavi-Asl, B., Pinto, H., Chen, Q., Dayal, U., and Hsu, M.-C.: Prefixspan: 基于前缀投影模式增长的高效序列模式挖掘. In 第17届数据工程国际会议 (ICDE), pp. 215-226, Heidelberg (2001)
- 12. Wu, C.-W., Lin, Y.-F., Ya, P. S., and Tseng, Vincent S.: 在复杂事件序列中挖掘高实用性事件. In 第19届知识发现与数据挖掘国际会议 (KDD), pp. 536-544, Chicago (2013)
- 13. Zhu, H., Wang, P., He, X., Li, Yi., Wang, W., and Shi, B.: 具有最小且非重叠出现次数的高效事件挖掘. In: 第10届IEEE数据挖掘国际会议 (ICDM), pp. 1211-1216, Sydney (2010)

## 基于图结构的资产检索系统

Jia-Ling Koh¹, Chia-Jung Chiang², Seng-Chih Chiu¹, Yi-Chi Huang², Shao-Chun Peng¹,
Sz-Han Wang¹, Te-Yu Liu¹, Hui-Hsi Hsieh¹, Chien Lin³, and Arbee L.P. Chen²
¹Department of Information Science and Computer Engineering,
National Taiwan Normal University
²Department of Computer Science, National Chengchi University
³Institute for Information Industry
¹alpchen@cs.nccu.edu.tw

摘要. 为重用而检索资产通常是一项费时费力、耗时且困难的任务，因为资产信息无法得到有效维护。在本研究中，通过使用图结构和属性开发了一种资产搜索技术。(1) 基于图结构的搜索策略主要考虑资产之间的结构关系，以评估资产图与查询之间的相似性。(2) 基于属性的搜索策略使用图结构进行快速检索，并对图匹配结果的资产文档执行字符串匹配，以根据其内容描述和属性确定资产解决方案与查询之间的相似程度。为了结合结构和属性的匹配结果，本研究开发了一种总体相似性评估和排名机制，以研究和识别与查询要求最相似的资产解决方案。本研究提供了一种全面的资产相似性评估方法，可提高资产搜索的有效性和资产资源的可用性。

关键词: 资产数据库应用, 信息检索, 图搜索.

## 1 引言

近年来，企业基于在业务规划、销售规划、信息系统研发和信息服务过程中获得的经验，开发了各种信息系统 (IS)。基于在信息系统开发和项目执行过程中获得的知识和经验，IS 开发人员不断建立相关资产，以便随后重用这些开发成果，例如信息服务的标准操作程序、商业提案模板和 IS 库。对于新建立的资产，查找相关现有资产通常是一项费时费力、耗时且具有挑战性的任务。因此，许多可重用资产难以被识别，这危及资产孤立 [6][7]。为了快速响应各种客户需求，企业必须建立一套有效的资产管理机制，以不断积累、管理和利用现有资产，提供有效、可重用和可扩展的解决方案。此外，为了防止资产孤立并增强资产信息的可重用性，一个全面的资产检索系统必须能够基于结构和属性提供完整的相似性评估，而不仅仅是基于关键词检索资产文档 [11]。

