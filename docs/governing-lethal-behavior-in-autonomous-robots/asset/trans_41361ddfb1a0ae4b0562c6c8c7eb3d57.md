

Haidt provides a taxonomy of moral emotions [Haidt 03]:

- Other-condemning (Contempt, Anger, Disgust)
- 指责他人（蔑视、愤怒、厌恶）
- Self-conscious (Shame, Embarrassment, Guilt)
- 自我意识（羞耻、尴尬、内疚）
- Other-Suffering (Compassion)
- 他人受苦（同情）
- Other-Praising (Gratitude, Elevation)
- 赞扬他人（感激、崇高感）

Of this set, we are most concerned with those directed toward the self (i.e., the autonomous agent), and in particular guilt, which should be produced whenever suspected violations of the ethical constraint set C occur or from direct criticism received from human operators or authorities regarding its own ethical performance. Although both philosophers and psychologists consider guilt a critical motivator of moral behavior, little is known from a process perspective about how guilt produces ethical behavior [Amodio et al. 07]. Traditionally, guilt is "caused by the violation of moral rules and imperatives, particularly if those violations caused harm or suffering to others" [Haidt 03]. This is the view we adopt for use in the ethical governor. In our design, guilt should only result from unintentional effects of the robotic agent, but nonetheless its presence should alter the future behavior of the system so as to eliminate or at least minimize the likelihood of recurrence of the actions which induced this affective state.

在这组情感中，我们最关注的是指向自身（即自主代理）的情感，尤其是内疚，每当怀疑发生对伦理约束集 C 的违规，或收到来自人类操作员或当局关于其自身伦理表现的直接批评时，都应产生内疚。尽管哲学家和心理学家都认为内疚是道德行为的关键动机，但从过程角度来看，关于内疚如何产生伦理行为知之甚少 [Amodio et al. 07]。传统上，内疚是“由违反道德规则和命令引起的，特别是当这些违规行为对他人造成伤害或痛苦时” [Haidt 03]。这是我们在伦理调节器中采用的观点。在我们的设计中，内疚应仅源于机器人代理的非故意影响，但尽管如此，其存在应改变系统的未来行为，以消除或至少最大限度地降低引发这种情感状态的行为再次发生的可能性。

Our laboratory has considerable experience in the maintenance and integration of emotion into autonomous system architectures [Arkin 05, Moshkina and Arkin 03, Moshkina and Arkin 05, Arkin et al. 03]. The design and implementation of the ethical architecture draws upon this experience. It is intended initially to solely manage the single affective variable of guilt (V_guilt), which will increase if criticism is received from operators or other friendly personnel regarding the performance of the system's actions, as well as through the violation of specific self-monitoring processes that the system may be able to maintain on its own (again, assuming autonomous perceptual capabilities can achieve that level of performance), e.g., battle damage assessment of noncombatant casualties and damage to civilian property, among others.

我们的实验室在将情感维护和集成到自主系统架构方面拥有相当丰富的经验 [Arkin 05, Moshkina and Arkin 03, Moshkina and Arkin 05, Arkin et al. 03]。伦理架构的设计和实现借鉴了这一经验。它最初旨在仅管理单一情感变量内疚（V_guilt），当操作员或其他友好人员对系统行为的表现提出批评时，以及当系统可能自行维护的特定自我监控过程被违反时（再次假设自主感知能力可以达到该性能水平），该变量将增加，例如，对非战斗人员伤亡和民用财产损害的战斗损伤评估等。

Should any of these perceived ethical violations occur, the affective value of V_guilt will increase monotonically until the after action review is undertaken. If these cumulative affective values (e.g., guilt) exceed a specified threshold, no further lethal action is considered to be ethical for the mission from that time forward, and the robot is forbidden from being granted permission-to-fire under any circumstances until an after-action review is completed. Formally this can be stated as:

```
IF V_guilt > Max_guilt THEN P_ethical = 0
```

where V_guilt represents the current scalar value of the affective state of guilt, and Max_guilt is a threshold constant. This denial-of-lethality step is irreversible for as long as the system is in the field, and once triggered, it is independent of any future value for V_guilt until an after-action review. It may be possible for the operators to override this restriction, if they are willing to undertake that responsibility explicitly and submit to an ultimate external review of such an act (Chapter 12). In any case, the system can continue operating in the field, but only in a nonlethal support capacity if appropriate (e.g., for reconnaissance or surveillance). It is not necessarily required to withdraw from the field, but it can only serve henceforward without any further potential for lethality. More sophisticated variants of this form of affective control are possible, (e.g., eliminate only certain lethal capabilities, but not all), but that is not advocated nor considered at this time.

如果发生任何此类被感知的伦理违规，V_guilt 的情感值将单调增加，直到进行事后审查。如果这些累积的情感值（例如，内疚）超过指定阈值，那么从那时起，任务中不再认为任何进一步的致命行为是合乎伦理的，并且在完成事后审查之前，机器人在任何情况下都被禁止获得开火许可。正式地，这可以表述为：

```
IF V_guilt > Max_guilt THEN P_ethical = 0
```

其中 V_guilt 代表内疚情感状态的当前标量值，Max_guilt 是一个阈值常数。这一拒绝致命性的步骤在系统处于现场期间是不可逆的，一旦触发，在完成事后审查之前，它就与 V_guilt 的任何未来值无关。如果操作员愿意明确承担该责任并接受对此类行为的最终外部审查（第 12 章），则可能可以覆盖此限制。无论如何，系统可以继续在现场运行，但仅限于在适当情况下以非致命支持能力运行（例如，用于侦察或监视）。不一定需要撤离现场，但此后它只能在没有任何进一步致命潜力的情况下服务。这种情感控制形式的更复杂变体是可能的（例如，仅消除某些致命能力，而非全部），但目前不主张也不考虑。

Guilt is characterized by its specificity to a particular agent. It involves the recognition that one's actions are bad, but not that the agent itself is bad (which instead involves the emotion of shame). The value of guilt is that it offers opportunities to improve one's actions in the future [Haidt 03]. Guilt involves the condemnation of a specific behavior, and provides the opportunity to reconsider the action and its consequences. Guilt is said to result in proactive, constructive change [Tangney et al. 07]. In this manner, guilt can produce underlying change in the control system for the autonomous agent.

内疚的特点在于其对特定代理的特异性。它涉及认识到自己的行为是不好的，但并非代理本身是不好的（这涉及羞耻情绪）。内疚的价值在于它为未来改善自己的行为提供了机会 [Haidt 03]。内疚涉及对特定行为的谴责，并提供重新考虑该行为及其后果的机会。据说内疚会导致主动的、建设性的改变 [Tangney et al. 07]。以这种方式，内疚可以在自主代理的控制系统中产生根本性的变化。

Some psychological computational models of guilt are available, although most are not well suited for the research described in this book. One study provides a social contract ethical framework involving moral values that includes guilt, which addresses the problem of work distribution among parties [Cervellati et al. 07]. Another effort developed a dynamic model of guilt for understanding motivation in prejudicial contexts [Amodio et al. 07]. Here, awareness of a moral transgression produces guilt within the agent, which corresponds to a lessened desire to interact with the offended party until an opportunity arises to repair the action that produced the guilt in the first place, upon which interaction desire then increases.

有一些关于内疚的心理计算模型可用，尽管大多数不太适合本书描述的研究。一项研究提供了一种涉及包含内疚的道德价值的社会契约伦理框架，用于解决各方之间的工作分配问题 [Cervellati et al. 07]。另一项努力开发了一种内疚的动态模型，用于理解偏见情境中的动机 [Amodio et al. 07]。在这里，对道德越界的意识会在代理中产生内疚，这对应于与受冒犯方互动的愿望减少，直到出现修复最初产生内疚的行为的机会，届时互动愿望随之增加。

Perhaps the most useful model encountered [Smits and De Boeck 03] recognizes guilt in terms of several significant characteristics including responsibility appraisal, norm violation appraisal, negative self-evaluation, worry about the act that produced it, and motivation and action tendencies geared toward restitution. Their model assigns the probability for feeling guilty as:

```
logit (P_j) = a_j (β_j - θ)
```

where P_j is the probability of person i feeling guilty in situation j, logit (P_j) = ln(P_j/(1 - P_j)), β_j is the guilt-inducing power of situation j, θ is the guilt threshold of person i, and a_j is a weight for situation j.

也许遇到的最有用的模型 [Smits and De Boeck 03] 从几个重要特征来识别内疚，包括责任评估、规范违规评估、负面自我评价、对产生该行为的担忧，以及指向赔偿的动机和行动倾向。他们的模型将感到内疚的概率分配为：

```
logit (P_j) = a_j (β_j - θ)
```

其中 P_j 是人 i 在情境 j 中感到内疚的概率，logit (P_j) = ln(P_j/(1 - P_j))，β_j 是情境 j 的诱发内疚能力，θ 是人 i 的内疚阈值，a_j 是情境 j 的权重。

Adding to this σ_k, the weight contribution of component k, we obtain the total situational guilt-inducing power:

```
β_j = Σ_{k=1}^K σ_k β_k + τ
```

where τ is an additive scaling factor. This model is developed considerably further than can be presented here, and it serves as a candidate model of guilt that may be suitable for use within the ethical adaptor, particularly due to its use of a guilt threshold similar to what has been described earlier.

在此基础上加上 σ_k，即组件 k 的权重贡献，我们得到总的情境诱发内疚能力：

```
β_j = Σ_{k=1}^K σ_k β_k + τ
```

其中 τ 是一个加性缩放因子。该模型的发展远超于此处所能呈现的内容，它作为一种内疚的候选模型，可能适用于伦理适配器中，特别是因为它使用了与先前描述类似的内疚阈值。

Lacking from this overall affective architectural approach is the ability to introduce compassion as an emotion at this time, which may be considered by some as a serious deficit in a battlefield robot. While it is less clear how to introduce such a capability, by requiring the autonomous system to abide strictly to the LOW and ROE, we contend that it does exhibit compassion: for civilians, the wounded, civilian property, other noncombatants, and the environment. Compassion is already, to a significant degree, legislated into the LOW, and the ethical autonomous agent architecture is required to act in such a manner.

这种整体情感架构方法目前缺乏引入同情作为一种情感的能力，这可能被一些人视为战场机器人的严重缺陷。虽然如何引入这种能力尚不清楚，但通过要求自主系统严格遵守 LOW 和 ROE，我们认为它确实表现出同情：对平民、伤员、民用财产、其他非战斗人员和环境。同情已经在很大程度上被写入 LOW，伦理自主代理架构被要求以这种方式行事。

## 10.4 RESPONSIBILITY ADVISOR

## 10.4 责任顾问

"If there are recognizable war crimes, there must be recognizable criminals" [Walzer 77]. The theory of justice argues that there must be a trail back to the responsible parties for such events. While this trail may not be easy to follow under the best of circumstances even for human war criminals, we need to ensure that accountability is built into the ethical architecture of an autonomous system to support such needs.

“如果存在可识别的战争罪行，就必须存在可识别的罪犯” [Walzer 77]。正义理论认为，对于此类事件，必须有一条通往责任方的线索。即使在最好的情况下，对于人类战争罪犯来说，这条线索也不容易追踪，但我们需要确保问责制被构建到自主系统的伦理架构中，以支持此类需求。

On a related note, does a lethal autonomous agent have a right, even a responsibility, to refuse an unethical order? The answer is an unequivocal yes. "Members of the armed forces are bound to obey only lawful orders" [AFPAM 76]. What if the agent is incapable of understanding the ethical consequences of an order, which indeed may be the case for an autonomous robot? That is also spoken to in military doctrine:

相关地，致命自主代理是否有权，甚至有责任，拒绝不道德的命令？答案是明确的肯定。“武装部队成员只受命服从合法命令” [AFPAM 76]。如果代理无法理解命令的伦理后果，而这对于自主机器人来说确实可能是事实，那又如何呢？军事教条中也对此有所论述：

It is a defense to any offense that the accused was acting pursuant to orders unless the accused knew the orders to be unlawful or a person of ordinary sense and understanding would have known the orders to be unlawful. (Manual for Courts-Martial, Rule 916 [Toner 03])

被告因服从命令而行事，可以作为任何罪行的抗辩理由，除非被告知道命令是非法的，或者一个具有普通感官和理解力的人会知道命令是非法的。（军事法庭手册，规则 916 [Toner 03]）

That does not absolve the guilt from the party that issued the order in the first place. During the Nuremberg trials it was not sufficient for a soldier to merely show that he was following orders to absolve him from personal responsibility for his actions. Two other conditions had to be met [May 04]:

这并不免除最初下达命令的一方的罪责。在纽伦堡审判中，士兵仅仅表明自己在服从命令是不够的，不能免除其个人行为的责任。必须满足另外两个条件 [May 04]:

- 1. The soldier had to believe the action to be morally and legally permissible.
- 1. 士兵必须相信该行为在道德和法律上是允许的。
- 2. The soldier had to believe the action was the only morally reasonable action available in the circumstances.
- 2. 士兵必须相信在当时情况下，该行为是唯一可用的道德上合理的行动。

For an ethical robot it should be fairly easy to satisfy and demonstrate that these conditions hold due to the closed world assumption, where the robot's beliefs can be easily known and characterized and perhaps even inspected (assuming the existence of explicit representations and not including subsymbolic learning robots in this discussion). Thus responsibility must return to those who designed, deployed, and commanded the autonomous agent to act, as they are those who controlled its beliefs.

对于伦理机器人，由于封闭世界假设，机器人的信念可以轻易地被了解、描述，甚至可能被检查（假设存在显式表示，并且本次讨论不包括亚符号学习机器人），因此满足并证明这些条件成立应该相对容易。因此，责任必须回归到那些设计、部署并指挥自主代理行动的人身上，因为他们控制了其信念。

Mathias speaks to the difficulty in ascribing responsibility to an operator of a machine that employs learning algorithms, such as neural networks, genetic algorithms, and other agent architectures, since the operator is no longer in principle capable of predicting the future behavior of that agent any longer [Mathias 04]. The use of subsymbolic machine learning is not currently advocated at this time for any ethical architectural components. We accept the use of inspectable changes by the lone adaptive component within the ethical components of the architecture, (i.e., the ethical adaptor). This involves change in the explicit set of constraints

Mathias 指出，对于使用学习算法（如神经网络、遗传算法和其他代理架构）的机器的操作员来说，归责责任存在困难，因为操作员原则上已不再能够预测该代理的未来行为 [Mathias 04]。目前，对于任何伦理架构组件，都不主张使用亚符号机器学习。我们接受架构中伦理组件内唯一自适应组件（即伦理适配器）使用可检查的更改。这涉及对显式约束集的更改

