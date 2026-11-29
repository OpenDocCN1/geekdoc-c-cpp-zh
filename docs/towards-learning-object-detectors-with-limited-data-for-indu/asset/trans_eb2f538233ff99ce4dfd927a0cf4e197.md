

## 8 Conclusions and Outlook

### 8.1 Conclusions

本论文在少样本目标检测（FSOD）领域做出了重要贡献，重点解决与数据有限、鲁棒性和效率相关的挑战。开发了多种新型FSOD框架，每种框架均专门针对不同的挑战和约束而设计。

第一个贡献是CFA，旨在在不增加模型容量或推理时间的情况下缓解遗忘，确保与现有少样本检测框架的高效集成。它推导了一种新的梯度更新规则，自适应地重新加权基类和新类梯度，有效减少遗忘并促进基类与新类之间更好的知识迁移。CFA作为一种即插即用模块，可以集成到各种G-FSOD模型中。在发表时，CFA在MS-COCO和PASCAL-VOC数据集的基类和新类检测任务上均展现出卓越性能，树立了新的标准。

第二个贡献是设计了一种新的G-FSOD框架，即DeCRCN-UPPR。它利用预测不确定性以阶段性方式细化对象建议。估计不确定性提供了有价值的分布信息，以减少遗忘并提升新类检测性能。此外，在新类训练期间，注意力块被附加到每个R-CNN阶段，以选择性地关注判别性特征。集成多个R-CNN阶段和注意力块显著提升了基类和新类的检测性能。

为满足隐私和内存约束，引入了NIFF框架，作为G-FSOD的首个无数据知识蒸馏（DFKD）范式，旨在在新类训练期间不重放基类数据的情况下缓解遗忘。NIFF利用一个定制的独立特征生成器，在生成器训练期间对齐RoI-head中的类别统计信息，以构建基类实例级特征。通过知识蒸馏方法和所提基类特征生成器的使用，NIFF在不依赖基类数据的情况下超越了基于重放的方法（如CFA）。

最后，为解决FSOD方法中高昂的计算和时间开销，引入了FSDR框架。FSNR是一种单阶段元学习FSOD方法，扩展了RetinaNet检测模型。该框架包含多个组件，包括MSF模块，用于实现宽感受野以全面覆盖锚区域，以及MWST策略，旨在增加前景样本数量以增强学习信号。此外，在元测试期间，MSDA策略应用于查询图像和支持图像，提高了数据分布的多样性。在元测试期间使用GP有助于更准确地确定类原型，而使用AdaPool对支持特征图进行自适应校准则计算了更具代表性的支持类原型，有助于提升检测性能。FSNR在MS-COCO和PASCAL-VOC数据集上的单阶段FSOD中实现了最先进的结果。

本研究的成果对推动FSOD和G-FSOD的发展作出了重要贡献，为工业自动化、机器人技术及其他领域更高效、更具适应性和更鲁棒的目标检测系统铺平了道路。本论文所呈现的发现是朝着提升广泛实际工业场景中的生产力、质量保证和整体性能迈出的一步。

### 8.2 Outlook

尽管FSOD和G-FSOD方法已展现出有前景的结果，但为了满足实际工业应用的需求，进一步的改进和扩展至关重要。解决复杂动态环境、遮挡和杂乱场景所带来的挑战至关重要。可能的研究方向可能探索新技术，以提高模型的检测精度、鲁棒性和泛化能力。以下将强调各种潜在的研究方向。

在实际场景中部署FSOD和G-FSOD模型的一项重大限制是计算成本。为了实现实时应用，设计能够在资源受限的嵌入式硬件上运行的更高效FSOD和G-FSOD框架至关重要。这需要利用神经架构搜索（NAS）探索更高效的架构，以寻找符合硬件限制的解决方案。

不确定性估计在提升检测系统可靠性方面展现出巨大潜力。未来研究应更深入地调查和探索更近期的预测不确定性估计技术。通过引入不确定性度量，FSOD和G-FSOD模型在面对新类或模糊场景时可以做出更明智的决策，并增强其鲁棒性。

利用高效Transformer架构的最新进展，研究人员可以探索新方法，在不遭受灾难性遗忘或对有限样本过拟合的情况下学习新类的鲁棒表示。通过发挥Transformer的强大能力，FSOD和G-FSOD模型可以更好地适应新的、先前未见过的对象类别。

生成式AI方法和基础模型的兴起为解决FSOD和G-FSOD中的数据稀缺问题提供了机遇。通过从可用的新类数据生成更多样化、更真实的样本，研究人员可以显著提升模型的鲁棒性和泛化能力。通过生成式技术进行数据增强也有助于缓解过拟合，并提高模型处理新类场景的能力。值得探索的另一条途径可能涉及将大语言模型（LLM）引入FSOD领域。例如，这种方法可能包括利用文本提示作为在FSOD框架中查找特定对象或选择支持集的手段。

总之，FSOD和G-FSOD研究的前景广阔，有几个潜在的研究方向可以在实际应用中带来显著改进。解决与效率、不确定性估计、表示学习和数据增强相关的问题，将有助于推进这些方法及其在工业环境中的实用性。

## Bibliography

- [Alj17] ALJUNDI, Rahaf, CHAKRAVARTY, Punnarjay and TUYTELAARS, Tinne: "专家门控：基于专家网络的终身学习". In: IEEE计算机视觉与模式识别会议. 2017, pp. 7120–7129 (引用于第69页).

- [Alj18] ALJUNDI, Rahaf, BABILONI, Francesca, ELSHOSEINY, Mohamed; ROHRBACH, Marcus and TUYTELAARS, Tinne: "感知内存的突触：学习该忘记什么（以及不该忘记什么）". In: 欧洲计算机视觉会议. 2018, pp. 144–161 (引用于第69, 106, 107, 120页).

- [Alj19] ALJUNDI, Rahaf, BELILOVSKY, Eugene; TUYTELAARS, Tinne; CHARLIN, Laurent; CACCIA, Massimo; LIN, Min and PAGE-CACCIA, Lucas: "基于最大干扰检索的在线持续学习". In: 神经信息处理系统进展. 2019 (引用于第68, 71页).

- [Atk18] ATKINSON, Craig; McCANE, Brendan; SZYMANSKI, Lech and ROBINS, Anthony V.: "伪递归：解决深度神经网络中的灾难性遗忘问题". In: CoRR abs/1802.03875 (2018) (引用于第68, 69页).

- [Ba16] BA, Jimmy; KIROS, Jamie and HINTON, Geoffrey: "层归一化". In: (2016年7月) (引用于第17页).

- [Bot10] BOTTOU, Léon: "基于随机梯度下降的大规模机器学习". In: 国际计算统计会议论文集 57 (2010), pp. 177–186 (引用于第29页).

- [Bro20] BROWN, Tom et al. “语言模型是少样本学习者”. In: 神经信息处理系统进展 (NeurIPS). 第33卷. 2020, pp. 1877–1901 (引用于第1页).

- [Cai18] CAI, Zhaowei and VASCONCELOS, Nuno: “级联R-CNN：探究高质量目标检测”. In: IEEE计算机视觉与模式识别会议论文集. 2018, pp. 6154–6162 (引用于第33, 91页).

- [Cha18] CHAUDHRY, Arslan; DOKANIA, Puneet Kumar; AJANTHAN, Thalaiyasingam and TORR, Philip H. S.: “用于增量学习的黎曼行走：理解遗忘与固执”. In: 欧洲计算机视觉会议. 2018, pp. 556–572 (引用于第69, 106页).

- [Cha19a] CHAUDHRY, Arslan; RANZATO, Marc’Aurelio; ROHRBACH, Marcus and ELHOSEINY, Mohamed. “基于A-GEM的高效终身学习”. In: 国际学习表征会议. 2019 (引用于第68, 69, 71–74, 76, 83, 85, 103页).

- [Cha19b] CHAUDHRY, Arslan; ROHRBACH, Marcus; ELHOSEINY, Mohamed; AJANTHAN, Thalaiyasingam; DOKANIA, Puneet Kumar; TORR, Philip H. S. and RANZATO, Marc’Aurelio. “基于微小情节记忆的持续学习”. In: CoRR abs/1902.10486 (2019) (引用于第68, 69页).

- [Cha21] CHAWLA, Akshay; YIN, Hongxu; MOLCHANOV, Pavlo and ALVAREZ, Jose: “面向目标检测的无数据知识蒸馏”. In: 2021年IEEE计算机视觉应用冬季会议 (WACV). 2021, pp. 3288–3297 (引用于第108, 110, 113页).

- [Che18a] CHEN, Hao; WANG, Yali; WANG, Guoyou and QIAO, Yu: “LSTD：一种用于目标检测的少样本迁移检测器”. In: 人工智能会议. 2018, pp. 2836–2843 (引用于第49, 151, 153页).

