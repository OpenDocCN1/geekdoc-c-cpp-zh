

```
Input case and store in casebase
If case is covered by background knowledge or current hypothesis and its negative is not covered
Then output correct action(s)
Else
Initialize list of case (PositiveCases) to contain all positive cases input so far
Initialize list of cases (NegativeCases) to contain all negatives cases input so far
Initialize list of candidate clauses (CandClauses) to contain the clauses of current
hypothesis followed by an empty clause
Initialize list of new hypothesis (NewHyp) to empty list
Repeat
Remove first clause CandClause from CandClauses
If CandClause covers all positive cases from PositiveCases then
Generate at least a specific negative in NegativeCases then
Generate at least specific specializations of CandClause and add
those that cover a positive example in PositiveCases and not already
present to CandClauses
Else add CandClause to NewHyp and remove all cases it covers from
PositiveCases
Until PositiveCases is empty
New hypothesis is the disjunction of all classes in NewHyp
```

图 8.3 W.D.的归纳逻辑程序算法。（来自 [Anderson 等人 05.]）

编程语言基于这种表示形式。霍恩子句由如下形式的断言组成：
\( P_1 \land P_2 \land ... \land P_n \Rightarrow Q \)

其中 \( P_i \) 为非否定原子。图 8.3 展示了 W.D. 中使用的学习算法。

类似的系统 MedEthEx 为医疗伦理领域开发而成，作为咨询者的顾问 [Anderson 等人 05]。

W.D. 的最终结果是从专家训练师开发的案例中提取伦理规则。该系统似乎非常适合学习伦理，但不一定适合强制执行已有的伦理标准，例如我们关注的 LOW 和 ROE，用于伦理机器人架构的运行时组件。LOW 和 ROE 已经直接提供了表示伦理规则的基础，无需承受训练的局限性和危险，预计逻辑断言（霍恩子句或其他）将作为约束生成，涵盖战场上自主致命使用的伦理空间。虽然 CBR 方法似乎不适合伦理治理者或伦理行为控制组件的运行时需求，但它可能对责任顾问有价值，即在部署自主致命代理时回顾专家对类似案例的意见，并相应地向操作员提出责任建议。

我原则上同意 McLaren 关于个人责任的观点，即责任在于人类做出决定并承担使用致命自主系统的是否、何时以及如何使用的责任（这对任何武器系统都应如此）。由 CBR 系统在部署前生成的建议，在协助做出该决定的人方面可能非常宝贵，因为它可以源自专家伦理学家的知识。

Guarini 通过使用神经网络对道德案例进行分类，将基于案例的方法从直接基于道德原则的推理中进一步推进 [Guarini 06]。因此，他完全避免了使用原则。透明度也丧失了，因为系统无法以任何有意义的方式证明其决策；也就是说，无法生成解释和论证。出于这些原因，该方法在我们应用有界道德以在 LOW 和 ROE 中应用清晰表达的伦理原则方面实用性要低得多，此处不再进一步考虑。

## 8.4 伦理决策

为了帮助指导我们关于表示内容和实现的决策，考虑士兵作为指挥官、领导或参谋人员如何接受训练以应用伦理决策方法是有用的 [ATSC 07]。根据这本陆军训练手册，算法指定如下：

### 执行步骤：

- 1. 清晰定义伦理问题。
- 2. 采用适用的法律和法规。
- 3. 反思伦理价值及其后果。
- 4. 考虑其他适用的道德原则。
- 5. 反思适当的伦理理论。
- 6. 承诺并实施最佳的伦理解决方案。
- 7. 评估结果并按需要修改计划。

这种方法可能并不总是适合实时决策，因为考虑和反思是审议的一部分，而在战场上士兵可能没有时间奢侈地进行审议。然而，归根结底，机器人系统将能够在比人类更短的时间内，对更大的知识体进行更有效的计算。

有观点指出，“许多，如果不是大多数，高级军官都倾向于功利主义”，这被解释为“选择更大（或最大的）善” [Toner 03]。然而，功利主义被认为是一种可能忽视基本权利的伦理框架，从法律角度看，这可能是这种战场底线思维的一个严重缺陷，在这种思维中，目的被用来证明手段的正当性，而非保留法律赋予非战斗人员的权利。

《美国陆军士兵手册》（改编自 [U.S. Army 04]）中对伦理决策的建议进行了进一步细化，步骤 3a 确保遵守国际法：

### 伦理推理过程

- 步骤 1. 定义你面临的问题。

- 步骤 2. 了解涉及的相关规则和价值观：法律、陆军条例（ARs）、ROE、命令政策、陆军价值观等。

- 步骤 3. 制定可能的行动方案（COA），并使用以下标准进行评估：

- a. 规则——COA 是否违反规则、法律、法规等？

- b. 影响——在可视化 COA 的影响后，你是否预见到坏影响大于好影响？

- c. 情境——情况的环境是否有利于冲突中的某个价值观或规则？

- d. “直觉检查”——COA 是否“感觉”像是正确的做法？它是否维护陆军价值观并培养你的品格或美德？

- 步骤 4. 现在你应该至少有一个通过了步骤 3 的 COA。如果有多个 COA，请选择与步骤 3 中的标准最一致的行动方案。

这里明显混合了义务论方法（步骤 3a 中的权利基于 LOW），随后是步骤 3b 中的功利主义分析。步骤 3d 显然超出了自主系统的范围。

另一种特定于军事目标过程的伦理分析方法如下 [Brio 02]：

计划或决定发起攻击的人应当：

- 1. 采取一切可行措施核实拟攻击的目标是军事目标。
- 2. 在选择攻击手段和方法时采取一切可行预防措施，以避免，并在任何情况下尽量减少平民生命的附带损失。
- 3. 避免决定发起可能预期会造成此类附带损失的攻击，该损失相对于预期的具体和直接军事优势将是过度的。
- 4. 如果明显攻击可能预期会造成平民生命的附带损失、民用物体损坏或两者兼有，且“相对于预期的具体和直接军事优势将是过度的”，则应中止攻击。
- 5. 此外，除非情况不允许，否则应对可能影响平民人口的攻击发出有效的事先警告。

在特定条件下中止攻击（步骤 4）的纳入尤其相关，这要求在攻击过程中进行持续的监控和反馈。这种持续的实时态势评估能力必须纳入伦理架构。

前美国国务卿詹姆斯·贝克描述了他在科索沃战役中审查具体目标的过程 [Baker 02]：

- 1. 军事目标是什么？
- 2. 是否存在附带后果？
- 3. 我们是否采取了所有适当措施来尽量减少这些后果，并区分军事目标和民用物体？
- 4. 目标简报是否迅速且清晰地向总统和主要负责人识别了问题？

项目 1–3 明显符合 LOW。然而，项目 4 虽然是一个有些不寻常的标准，无疑与他的职位相关，但仅增加了

