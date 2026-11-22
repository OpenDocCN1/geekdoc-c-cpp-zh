# 高度可变客户基础和随机需求 车辆路由问题的离线近似动态规划










# 摘要

我们研究了在国内捐赠者收集服务背景下出现的车辆路由问题（VRP）的一种随机变体。我们考虑的问题结合了以下属性。请求服务的客户是可变的，意味着它们是随机的，但不限于预定义的集合。此外，需求量也是随机的，并在访问客户时观察到。目标是在满足车辆容量和时间限制的同时，最大化预期服务需求。我们称此问题为具有高度可变客户基础和随机需求的车辆路由问题（VRP-VCSD）。我们首先为 VRP-VCSD 提出了一种经典马尔可夫决策过程（MDP）公式。然而，由于状态空间和动作空间大小的爆炸，所得模型无法使用。然后，我们提出了一种针对状态和动作空间的近似动态规划（ADP）公式，旨在减少状态和动作空间。我们首先将 MDP 重新表述为具有连续动作选择过程的 MDP。在此公式中，我们在每个决策时期强制处理单辆车辆（与多辆车辆相对）。然后，我们引入一个观察函数，从可用信息中选择一个子集，该子集被认为与每个时期考虑的车辆相关。我们开发了一种称为 QN-CO 的 Q-learning 算法。特别是，我们使用连续状态表示，并结合两层人工神经网络架构来近似 Q-函数。此外，我们结合经验回放以产生固定大小的输出。最后，我们使用重放记忆和双重 Q 网络来增强我们的算法。

我们进行了彻底的计算分析。结果表明，QN-CO 显著优于五种基准策略。此外，我们表明 QN-CO 可以与专门为 VRP-VCSD 的特定情况开发的方法竞争，在该情况下车辆位置和预期需求事先已知。

# 1. 引言

国内捐赠者收集服务（DDCSs）是收集家庭固体废物（如家具、厨房工具和废旧纺织品）的服务。DDCSs 通常运行基于数字的平台（例如，La Collecte Foundation, 2023 和 211 of Greater Montréal, 2023）以促进其运营。我们研究了在 DDCSs 背景下出现的分布规划问题，其特征如下。首先，类似于电子商务应用，DDCSs 处理非常大的服务请求盆地，可能包括城市的所有住宅地址。然而，每天需要服务的客户数量有限，并且通常一天比一天变化很大。其次，DDCSs 要求捐赠者从预设类别列表中分类其产品的尺寸。因此，虽然捐赠者估计其产品的尺寸，但实际产品尺寸仅在收集服务到达时才会揭示。第三，运输的大多数产品是干燥的，因此可以装载在同一辆车辆中。最后，DDCSs 经常部署由志愿者参与的收集服务（Curran and Williams, 2010）。因此，某一天可能无法收集所有产品。

本研究应用的另一基本特征是信息过程和问题参数的一定重复性。捐赠者的请求每天都在同一个捐赠者盆地中注册，在一个称为注册期的给定时间段内。在该期结束时，计划收集操作，车辆操作随后开始。因此，从本质上讲，DDCSs 规划问题一天比一天非常相似，只是请求服务的捐赠者集合发生了变化。我们用“可变客户”这一术语来指代这一特征。我们注意到，关于捐赠者位置和需求的统计信息通常以历史数据的形式提供。

我们的主要目标是开发一个可供 DDCSs 采用的规划工具，以安排其收集活动。鉴于应用的性质，该工具应捕捉规划问题的重复性，并且不应需要每天进行计算努力来求解。此外，我们需要一种与 DDCSs 特性相兼容的车辆路由问题（VRP）变体。我们称其为具有高度可变客户和随机需求的车辆路由问题（VRP-VCSD）。我们假设客户集合是可变的，并且客户可以从给定服务区域内的任何位置请求服务。我们将信息过程的演变建模如下。首先，由于服务请求在注册期（早于规划和调度期）期间接收，我们假设在规划阶段开始时已知客户位置和预期需求。其次，实际客户需求在访问客户时观察到。然后，VRP-VCSD 包括调度一支最初位于配送中心的同质车辆车队，以服务已实现客户集合的需求。车辆被允许执行多次访问，即连续的路由访问，例如 Louveaux and Salazar-González (2018)，直到其容量耗尽，以便在车辆容量填满前返回配送中心。此外，根据 Goodson et al. (2013) 和 Goodson et al. (2016)，我们假设车队在一天中的有限时间内运行。因此，一些需求可能未得到服务，目标是最大化总服务需求。

我们首先为 VRP-VCSD 提出一个 MDP 模型。这是一个经典的 MDP 模型，决策者完全了解车辆和客户的状态，并为所有车辆制定路线。然而，即使对于小规模问题实例，所得模型也是不可处理的。主要挑战来自 VRP-VCSD 的多车辆特性以及随之而来的状态空间和动作空间维度的爆炸。因此，为了求解 VRP-VCSD，我们以显著减少状态空间的方式提出一个经典 MDP。我们分两个主要步骤建立这一点。作为第一步，我们将 VRP-VCSD 重新表述为具有多客户动作选择过程的 MDP，我们称之为 MDP-CC。然后，在第二步中，在每个动作选择过程中，该公式考虑与单辆车辆（而非多辆车辆）相关的决策。特别是，对于在给定决策时期需要为多辆车辆做出决策的情况，我们实施连续动作选择策略。由于 MDP-CC 大幅减少了决策空间，我们最终能够使用它来处理小规模实例。作为第二步，我们在 MDP-CC 中引入一个观察函数，得出第三个公式，我们将其表示为 MDP-CO。观察函数从可用信息中选择一个子集，该子集被认为与每个时期考虑的车辆相关。

求解以 MDP 形式表达的路由问题主要有两类：离线算法和在线算法（Ritzinger et al., 2016）。一般来说，离线方法在操作开始前投入大部分可用计算时间，并利用可用信息生成易于实现的策略，该策略可以反复应用。相比之下，在线算法可以在操作期间使用大部分计算精力，从而利用操作期间揭示的信息。鉴于我们应用的重复性以及 DDCSs 典型的有限计算资源，我们将注意力转向离线方法。为了找到所得的操作策略，我们求助于强化学习，特别是，我们使用 Q-learning 算法（Watkins and Dayan, 1992），这是一种用于随机动态规划的近似且无模型的值迭代算法形式（Powell, 2011）。Q-learning 使通过仿真来估计每个状态-动作对的值成为可能。在其最简单的形式中，状态和动作是离散的，状态-动作值表示为查找表。

我们为 MDP-CO 提出一种基于 Q-Learning 的算法，我们将其表示为 QN-CO。在此算法中，我们使用连续状态表示，并结合两层人工神经网络来近似 Q 值。MDP-CO 的主要挑战之一源于可变大小的客户集合。为处理此问题，我们提出一种基于特定热图样式编码技术的聚合策略，以产生固定大小的输出向量。此外，为了提高算法的整体性能，我们包括重放记忆（Mnih et al., 2015）和双重 Q 网络（Van Hasselt et al., 2016）。

我们进行了彻底的计算分析。首先，由于文献中没有 VRP-VCSD 的可用实例，我们构建了一个新的实例集。然后，我们实现了五种基准策略以与 QN-CO 进行比较。这些包括随机策略、贪婪策略、混合策略和按需基准策略 Q-Network（或表示为 Q-NC 的 MDP-C 策略）。我们表明 QN-CO 显著优于所有考虑的基准策略。特别是，QN-CO 与 Q-NC 之间的比较表明了包含观察函数和所提聚合策略的附加值。为了与现有文献进行比较，我们在随机需求车辆路由问题（VRPSD）的实例上训练了我们的 QN-CO，这是 VRP-VCSD 的一种特殊情况，其中客户集合和预期需求事先已知。结果表明，尽管我们的算法未调整以利用客户位置的事先知识，但它与 Goodson et al. (2016) 的最先进的算法具有竞争力。随后的计算分析则侧重于测试 QN-CO 的训练阶段如何引导以泛化到不同的实例和问题维度，例如持续时间限制和随机变异性。最后，我们表明所得策略可以轻松部署在在线算法中，从而进一步提高 QN-CO 的性能。总结，本工作的贡献如下：

- 我们通过引入 VRP-VCSD 来建模 DDCSs，这是一种具有可变客户基础和随机需求的 VRP 变体。对于这个新问题，我们提供了基于集中式决策框架的 MDP 公式。
- 我们将 VRP-VCSD 重新表述为具有连续动作选择过程的 MDP。然后，我们包含一个定制的观察函数，该函数与状态空间聚合策略相耦合。
- 我们通过一种最先进的 Q-learning 算法求解 VRP-VCSD，该算法具有重放记忆和双重 Q 网络等最近的加速策略。此外，我们引入了一种易于实现的混合贪婪策略，该策略产生了有希望的结果。
- 我们进行了广泛的计算实验，表明 QN-CO 明显优于 VRP-VCSD 的五个基准。此外，在 VRPSD 实例上测试时，QN-CO 与专门为该问题设计的最先进的方法具有竞争力。而且，我们表明 QN-CO 的训练阶段可以泛化到处理在多个维度上有所不同的问题实例，例如持续时间限制和随机变异性。最后，我们表明所得的离线策略适合用作滚动算法中的基础策略。

本文的其余部分组织如下。我们在第 2 节中提供详细的文献综述。在第 3 节中，我们描述 VRP-VCSD 并提供其 MDP 公式。在第 4 节中，我们描述我们的解决方案方法，并在第 5 节中呈现我们的计算结果。最后，我们在第 6 节中提出我们的结论。

# 2. 文献综述

我们首先在第 2.1 节中回顾与 VRP-VCSD 相关的优化问题。然后，在第 2.2 节中回顾基于 MDP 的随机路由问题求解方法。





## 2.1. 相关问题

VRP-VCSD属于随机VRP（SVRP）家族，该家族在文献中已被广泛研究（参见Oyola et al., 2017, 2018以获取全面综述）。VRP-VCSD考虑了两种不确定性来源：第一种涉及请求每日服务的客户集合，第二种涉及他们的需求。处理客户不确定性的文献可分为两大流派。在第一种流派中，规划者在运营期开始前（例如上午8:00）接收请求。运营开始后，不再接受新请求，并服务观察到的客户集合（例如Lin et al., 2021）。我们将这种不确定性形式称为静态客户。在第二种流派中，规划者在运营期内可能继续接收请求，并决定是否接受或拒绝它们（参见，例如Ulmer et al., 2017; Chen et al., 2020; Oda and Joo-Wong, 2018; Ulmer and Thomas, 2021）。

在具有静态客户的SVRP中，我们根据对潜在客户集合所做的假设，进一步区分两类。第一类假设潜在客户集合是固定且事先已知的（例如Gendreau et al., 1995; Waters, 1989; Benton and Rossetti, 1992; Haughton, 2002）。在这种设置下，每天只有部分客户“存在”。鉴于客户集合事先已知且日复一日不变，我们将其表示为固定客户假设。值得指出的是，关于旅行售货员问题随机版本的几项研究共享这一建模框架，例如Vecchietti and Grossmann (2002)。因此，许多关于客户请求的研究可能请求给定服务区域内任何位置的服务（例如Lin et al., 2021; Li et al., 2021b）。如前所述，我们将这一特征称为可变客户。

关注需求不确定性的研究通常假设请求服务的客户集合事先已知，即固定。在这个流派中，我们识别出两种主要问题设置。在第一种设置中，车辆必须完全满足所有客户需求。由于后者的不确定性，车辆可能不得不返回配送中心重新装货并继续服务。在这种情况下，目标是在配送中心约束下最小化预期行驶距离（例如Laporte et al.和Salazar-González, 2018）。在第二种设置中，类似于VRP-VCSD，考虑了运营期限的截止日期。Mendoza et al. (2016)假设软截止日期并惩罚延迟服务。其他作者不允许延迟服务，特别是在Erera et al. (2010)中，如有需要可能会调度额外车辆，而在Goodson et al. (2013)和Goodson et al. (2016)中并非所有客户都可能被服务，目标是在截止日期内最大化服务的总需求。

VRP-VCSD属于具有静态和可变客户的SVRP类别，并额外考虑了客户需求上的第二层不确定性。据我们所知，此问题设置在文献中此前未被探讨。

## 2.2. 解决方法

MDP公式常用于建模SVRP。本节回顾了用于具有随机客户和/或需求的SVRP的基于MDP的解决方法。特别是，我们关注近似动态规划（ADP）、强化学习（RL）和多智能体强化学习（MARL）。有关这些方法的更一般讨论，读者可参阅Secomandi (2022)。表1总结了基于MDP的解决方法的相关文献。表1的第一部分报道了单车辆研究，而第二部分报道了多车辆研究。VRP-VCSD的多车辆特性需要复杂得多的方法。因此，我们的综述重点关注多车辆问题中如何处理大型动作空间和状态空间。

我们根据制定路由决策所采用的方法对基于MDP的方法进行分类。第一种方法在每个决策时期确定每辆车应访问的下一个位置（参见例如Maxwell et al., 2010; Oda and Joo-Wong, 2018; Chen et al., 2019），暂时，在每个位置中仅保留第一个位置。这些路线在接收新信息时动态更新。我们观察到，在所有动态更新中，下一个位置是在每个决策时期接收的，它不会被改道。第一种方法提供了一种简单有效的方式来处理路由问题，其中大部分客户集合事先未知，例如在某些动态设置中（Oda and Joo-Wong, 2018; Chen et al., 2019）或可变客户（Lin et al., 2021; Li et al., 2021b）。因此，我们在本文中采用这种方法。第二种方法更适合大部分客户位置事先已知的情况，例如Goodson et al. (2013)和Goodson et al. (2016)，或者在某些动态设置中，新到达的客户需要分配到现有路线中，例如Ulmer (2020)和Joe and Lau (2020)。我们指出，解决方法也可能结合这两种策略，例如Kullman et al. (2022)中解决了一辆叫车问题。

MDP通常由动态规划算法求解。然而，这些算法遭受所谓的维度灾难。在多车辆SVRP中，通常具有非常大的组合状态和决策空间，这种诅咒进一步加剧。已提出几种方法来应对这些困难。Fan et al. (2006)和Goodson et al. (2013)将问题分解为多个单车辆问题。Fan et al. (2006)使用近视启发式技术将客户划分为m个子集，每个可用车辆一个。一旦子集建立，它们在算法执行期间保持固定。Goodson et al. (2013)通过在每个决策时期动态重新划分客户来改进这种技术。尽管两种方法都大幅减少了动作空间，但它们限制了车辆之间的协作机会，且未明确强制执行协作。

减少维度灾难的另一种方法是去中心化决策空间。去中心化一词意味着价值函数是针对分离的车辆特定动作空间计算的，而不是针对联合动作空间（OroojlooyJadid and Hajinezhad, 2019）。处理去中心化的最简单方法是优化每辆车的个体奖励，而不考虑对其他车辆性能的影响。然而，这等同于忽略车辆之间的合作，可能导致车辆争夺奖励。例如，Oda and Joo-Wong (2018)研究了出租车调度和重新定位的动态车队管理问题，其中任务分配给客户以最大化车队收集的预期总奖励。

在去中心化框架中实现一定程度的协作任务非常具有挑战性，并在多智能体系统文献中被广泛研究（OroojlooyJadid and Hajinezhad, 2019）。一种可能的策略是在每个决策时期求解一个辅助主问题，访问每个单独车辆的价值函数中的信息。例如，在共享单车系统的背景下，Brinkmann et al. (2019)首先计算如果每个单独车辆被分配到每个自行车站点，预计未服务请求的数量，然后部署贪心算法为每个单独车辆求解分配问题，直到预计未服务请求的总数。对于具有许多动态请求的VRP，需要动态分配车辆给客户，Oda and Joo-Wong (2020)提出了一种MARL方法，该方法开发近似价值函数以估计每个单独车辆路线的成本，然后采用模拟退火算法搜索最小化预期总成本的分配。另一种策略是塑造个体奖励，以考虑车辆行为对整体系统性能的影响（Li et al., 2019; Chen et al., 2019; Kullman et al., 2022）。这种策略隐含地有利于车辆协调。例如，在订单调度问题中，Li et al. (2019)将奖励函数建模为车辆收集的奖金的加权和，同时考虑来自其他车辆的潜在未来奖励。





## 表1 针对路由问题提出的基于MDP的解决方法。

| 参考文献 | 问题 | 目标函数 | 不确定性 | | 车队 | 时限 | 路由决策 | 解决方法（计算方式） |
|---|---|---|---|---|---|---|---|---|
| | | | 客户 | 其他 | | | | |
| Secomandi (2001) | 随机VRP (SVRP) | 最小化总行程时间 (min TT) | 固定 (F) | 动态 (D) | 单车 (S) | – | 基于路由 (RB) | 滚算法 (在线) |
| Novoa and Storer (2009) | 随机VRP (SVRP) | 最小化总行程时间 (min TT) | 固定 (F) | 动态 (D) | 单车 (S) | – | 基于路由 (RB) | 滚算法 (在线) |
| Peng et al. (2020) | 随机VRP (SVRP) | 最小化成本 (min C) | 可变 (V) | – | 单车 (S) | – | 下一站 (N) | 策略梯度 + 注意力机制 (离线) |
| Birkmann et al. (2019a) | 随机VRP (SVRP) | 最小化服务失败次数 (min No. SF) | 固定 (F) | 动态 (D) | 单车 (S) | – | 下一站 (N) | 启发式 (在线) |
| Ulmer and Thomas (2018) | 动态VRP (DVRP) | 最大化服务请求数 (max No. SR) | 动态 (D) | – | 单车 (S) | 时长限制 (L) | 基于路由 (RB) | 滚算法 + 值函数近似 (在线-离线) |
| Nazari et al. (2018) | 动态VRP (DVRP) | 最大化服务需求度量 (max SD) | 动态 (D) | – | 单车 (S) | 时间窗 (TW) | 下一站 (N) | 策略梯度 + 注意力机制 (离线) |
| Fan et al. (2006) | 随机VRP (SVRP) | 最小化总行程时间 (min TT) | 固定 (F) | 动态 (D) | 多车 (M) | – | 未指定 (x) | 问题分解 + 滚算法 (在线) |
| Goodson et al. (2013) | 随机VRP (SVRP) | 最大化服务需求度量 (max SD) | 固定 (F) | 动态 (D) | 多车 (M) | 时长限制 (L) | 基于路由 (RB) | 问题分解 + 滚算法 (在线) |
| Goodson et al. (2016) | 随机VRP (SVRP) | 最大化服务需求度量 (max SD) | 可变 (V) | 动态 (D) | 多车 (M) | 时长限制 (L) | 基于路由 (RB) | 问题分解 + 滚算法 (在线) |
| Li et al. (2019) | 随机VRP (SVRP) | 最小化总行程时间 (min TT) | 固定 (F) | – | 多车 (M) | 时间窗 (TW) | 下一站 (N) | 问题分解 + 滚算法 (在线) |
| Li et al. (2021a) | 随机VRP (SVRP) | 最小化总行程时间 (min TT) | 可变 (V) | – | 多车* (M*) | 时间窗 (TW) | 下一站 (N) | 策略梯度 + 注意力机制 (离线) |
| Birkmann et al. (2019b) | 随机库存路由问题 (SIRP) | 最小化服务失败次数 (min No. SF) | 固定 (F) | 动态 (D) | 多车 (M) | – | 下一站 (N) | 启发式 (在线) |
| Joe and Lau (2020) | 动态VRP (DVRP) | 最小化成本 (min C) | 动态 (D) | – | 多车 (M) | 时间窗 (TW) | 基于路由 (RB) | 模拟退火 + 值函数近似 (在线-离线) |
| Chen et al. (2022) | 当日送达 (SDV) | 最大化服务请求数 (max No. SR) | 动态 (D) | – | 多车* (M*) | – | 基于路由 (RB) | Q学习 + 启发式 (在线-离线) |
| Ulmer et al. (2020) | 当日送达 (SDV) | 最大化 C (max C) | 动态 (D) | – | 多车 (M) | 时长限制, 时间窗 (L, TW) | 基于路由 (RB) | 启发式 + 值函数近似 (在线-离线) |
| Li et al. (2021a) | 接送VRP (PDVRP) | 最小化成本 (min C) | 动态 (D) | – | 多车 (M) | 时间窗 (TW) | 基于路由 (RB) | 问题分解 + 分配问题 + Q学习 (在线-离线) |
| Kulkarni et al. (2022) | 拨号乘车问题 (DARP) | 最大化利润 (max P) | 动态 (D) | – | 多车 (M) | 时长限制, 时间窗 (L, TW) | 基于路由 + 下一站 (RB + N) | 分散动作空间 + Q学习 (离线) |
| Maxwell et al. (2010) | 调度与重定位问题 (DRP) | 最小化延迟服务数 (min No. DS) | 动态 (D) | – | 多车 (M) | 时间窗 (TW) | 下一站 (N) | 近似策略迭代 + 在线/离线 |
| Gendreau et al. (2018) | 调度与重定位问题 (DRP) | 最小化 DR + 空闲时间 (min No. DR + IT) | 动态 (D) | – | 多车 (M) | 时间窗 (TW) | 下一站 (N) | 启发式 + 值函数近似 (在线-离线) |
| Chen et al. (2019) | 调度与重定位问题 (DRP) | 最大化收入 (max R) | 动态 (D) | – | 多车 (M) | 时间窗 (TW) | 下一站 (N) | 启发式 + 策略梯度 (在线-离线) |
| Li et al. (2019) | 调度与重定位问题 (DRP) | 最大化收入 (max R) | 动态 (D) | – | 多车 (M) | – | 下一站 (N) | 分散动作空间 + Q学习 (离线) |
| 我们的研究 | 随机VRP (SVRP) | 最大化服务需求度量 (max SD) | 可变 (V) | 动态 (D) | 多车 (M) | 时长限制 (L) | 下一站 (N) | Q学习 + 连续决策 + 观测函数 (离线) |

- 问题：随机VRP (SVRP), 带动态请求的VRP (VDRP), 调度与重定位问题 (DRP), 拨号乘车问题 (DARP), 随机库存路由问题 (SIRP), 当日送达 (SDD), 接送VRP (PDVRP)
- 目标函数：延迟服务数 (min No. DS), 成本 (min C), 拒绝服务数 (max No. Rej. Serv.), 利润 (max P), 收入 (max R), 服务请求数 (max No. SR), 服务失败数 (min No. SF), 和空闲时间 (min IT)，或服务需求度量 (max SD), 利润 (max P), 收入 (max R), 和服务请求数 (max No. SR)
- 不确定性：客户可以是静态固定 (T), 静态可变 (V), 或动态 (D)
- -: 客户：其他不确定性来源可以是需求 (D) 或旅行时间 (T)
- 车队：单车 (S), 多车 (M), 和无限车辆 (U)
- 时限：包括操作时长限制 (L) 或客户时间窗 (TW)
- 路由决策：下一站去哪 (N) 或基于路由 (RB)
- 解决方法：近似策略迭代 (API), 模拟退火 (SA), 值函数近似 (VFA), 启发式 (H), 策略梯度 (PG), 注意力机制 (AM), 将问题分解为多个单一问题 (DP), 分散动作空间 (DC), 连续动作选择 (Cas), 分配问题 (AP), 使用观测函数 (OF). comp.：指示大部分计算如何/何时进行，在线 (On) 或离线 (Off).
- 异质车辆。
- 在MDP formulation中，决策是拒绝或选择车辆/无人机来分配该请求到路由中。然后，启发式决定如何容纳该请求。

在我们的工作中，我们考虑一种替代策略。特别是，类似于研究救护车重定位问题的Maxwell et al. (2010)，我们强制决策过程为连续的，即，一次确定一辆车辆的动作。这与以下观察一致：多辆车辆不太可能在完全相同的时刻到达目的地（并需要做出决策）。虽然考虑连续动作选择显著减少了动作空间，但状态空间仍然具有挑战性。已经引入了各种技术来处理此问题。例如，Maxwell et al. (2010)、Ulmer et al. (2018)和Joe and Lau (2020)用一组基函数替代状态。或者，Chen et al. (2019)和Li et al. (2022)提出将问题分解为服务区域的网格化离散化。其他工作将网格化离散化与车辆无法完全观察当前状态的假设相结合。例如，在拼车应用中，Li et al. (2019)假设车辆只能访问其当前位置给定范围内的行程请求信息。本文提出的聚合技术是上述技术的组合。我们使用网格化离散化聚合客户信息，用基函数表示客户子集，并使用车辆特定的状态表示。据我们所知，这些想法是首次在SVRP中集成优化函数的概念。我们注意到，最近，已提出涉及采用深度神经网络的新技术来聚合状态，例如Li et al., 2021b; Lin et al., 2021，或者从系统状态中提取图像特征 (Kulkarni et al., 2019)。虽然这些技术似乎很有前景，但其实现计算成本非常高，并且通常需要复杂的调参过程。

已采用两种主要方法来求解由MDP formulation表达的SVRP。近似策略迭代 (API) 方法（如MDP梯度）旨在通过迭代改进初始策略来直接开发所需策略，例如Li et al., 2021b。我们观察到，在线滚算法（如Goodson et al. (2013)开发的算法）可以被视为策略迭代算法 (Bertsekas, 2013) 的单次迭代。另一方面，近似值迭代 (AVI) 方法（如Q-learning）计算一个值函数，从中可以直接推导出相应的策略（例如，Li et al., 2021a; Chen et al., 2022）。我们选择实现Q-learning算法。

为了求解SVRP的基于MDP的优化问题，据我们所知，文献中没有现有的基于MDP的方法可以平凡地适应VRP-VCSD。我们的工作通过提出一种基于MDP的方法来填补这一空白，该方法结合了两种方法来解决与我们问题的MDP formulation相关的维度灾难。首先，我们为VRP-VCSD提出了一种连续决策程序。这将动作空间从多车辆动作空间减少到单车辆动作空间。与将问题分解为多个单车辆问题的文献相反，我们的连续决策不需要将客户刚性预分配给车辆，并且我们的方法在车辆之间保持更高水平的协作。其次，我们通过为我们的问题提出定制的观测函数来减少状态空间。具体来说，这解决了由客户可变数量带来的挑战。最后，连续决策程序和观测函数的组合产生了一种MDP formulation，可以使用Q-learning算法有效处理。

# 3. VRP-VCSD

## 3.1. 问题定义

我们考虑一个服务区域，客户和一个标记为 \(l_0\) 的 depot 位于其中。一组 \(\mathcal{V} = \{1, ..., m\}\) 的 \(m\) 辆载重量为 \(Q\) 的同质车辆最初位于 depot。客户可以从服务区域的任何点请求服务。请求服务的客户集合 \(C_0\) 在运营期开始时（例如，每天早上）揭示，其中 \(n = |C_0|\)。每个客户 \(c \in C_0\) 由位置 \(l_c\) 和一种概率需求描述，其期望值 \(\bar{d}_c\) 被假设为已知。因此，每个客户由元组 \((l_c, \bar{d}_c)\) 定义。客户的实际需求 \(\hat{d}_c\) 仅在首次访问时实现。我们假设客户的需求在其位置服务开始时揭示，因此为了充分服务访问客户，它将尽可能多地为客户服务。剩余的需求可能稍后由同一辆车或另一辆车服务。在位置 \(i\) 和 \(j\) 之间旅行所需的时间被假设为确定性，并表示为 \(\tau_{i,j}\)，其中 \(i, j \in \{l_c\} \in C_0 \cup l_0\)。车辆从 depot 开始行程，服务某个客户子集，并在 depot 结束路由。一旦车辆被分配去访问某个位置，它将不会被转移到另一个位置。此外，车辆必须在给定的时长限制 \(L\) 之前完成其操作。车辆必须在行程中返回 depot 进行补货操作，在离开一个客户和访问下一个客户之间，即使车辆载重量尚未填满。虽然我们的问题与带随机需求的VRP (VRP-SD) 相似（参见，例如，Gendreau et al., 2016; Louveaux and Salazar-González, 2018），但是，在我们的情况中，补货涉及清空车辆载重量。我们注意到，由于车辆数量、载重量和时长限制的限制，在工作日内可能无法服务所有需求。目标是最大化服务需求的期望总量。

## 3.2. MDP formulation

我们现在提供VRP-VCSD的MDP formulation。MDP formulation通常由一个表示系统当前状态的状态、一个控制动作以及一个描述系统在采取动作并揭示外生信息后转移到新状态的函数组成。在我们的MDP formulation中，决策 epoch 是车辆访问其目的地或揭示新信息的任何时间点。这包括 (i) 地平线开始时，揭示客户集合时，以及 (ii) 运营期间，当至少一辆车到达客户或一辆车到达 depot 时。在每个决策 epoch \(k\)，系统的状态由状态 \(s_k\) 表示，如下所示：

\(s_k = ((l_k, h_k, d_k, d_{k,c}), (l_{c_k}, a_k, q_k))_{c \in C_0}, l_{c_k} \in \mathbb{R}_+.\)

其中，第一组和第二组组件分别指客户和车辆的状态，最后一个组件表示时间。请注意，尽管在每个 epoch \(k\) 开始时客户和车辆状态组件最初未知，但我们通过省略下标 \(k\) 简化了符号。每个客户 \(c \in C_0\) 的状态由元组 \((l_c, h_c, d_c, \hat{d}_c)\) 表示。客户的可用性 \(h_c\) 如果客户可服务则取值 1，一旦被分配给车辆或已完全服务则取值 0。如果客户 \(c\) 被分配给车辆但未能完全服务，则 \(h_c\) 设置为 1。对于每个车辆 \(v \in \mathcal{V}\)，元组 \((l_v, a_v, q_v)\) 构成其状态，其中 \(l_v, a_v\) 和 \(q_v\) 分别是当前目的地（即下一个要访问的位置）、到达目的地的时间和当前可用载重量，分别。决策 epoch \(k\) 时系统的时间表示为 \(t_k\)。

动作集由一个 \(m\) 维向量 \(x_k = (x_k^1, ..., x_k^m)\) 表示，其中 \(x_k^v\) 表示车辆 \(v\) 在决策 epoch \(k\) 将前往的下一个位置。令 \(\tilde{\mathcal{V}}_k = \{v \in \mathcal{V} | a_v \ge t_k\}\) 为在决策 epoch \(k\) 时到达目的地并可采取行动的车辆集合。我们称 \(\tilde{\mathcal{V}}_k\) 为活跃车辆集合。在决策 epoch \(k\)，动作 \(x_k\) 属于定义的动作空间 \(A(s_k)\)：

\(A(s_k) = (x_k \in C_0 \cup l_0)^m :\)

\(x_k^v = l_v, \forall v \in \mathcal{V} \backslash \tilde{\mathcal{V}}_k.\)

\(x_k^v = l_0, \forall v \in \{v \in \tilde{\mathcal{V}}_k | q_v = 0\}.\)

\(x_k^v \neq x_k^{v'}, (\forall v, v' \in \mathcal{V} \text{ with } v \neq v', x_k^v \neq l_0),\)

\(x_k^v \in J(s_k, v) \cup \{l_0\}, \forall v \in \tilde{\mathcal{V}}_k.\)

其中 \(J(s_k, v)\) 表示车辆 \(v\) 可到达且尚未完全服务的客户集合。因此，

\(J(s_k, v) = \{c \in C_0 | h_k = 1, \tau_{l_{c_k}, l_c} + \tau_{l_c, l_0} \le L - t_k\}.\)

在定义的动作空间中，方程 (3) 强制执行车辆被分配到目的地后不能重新定位的事实。条件 (4) 意味着没有可用载重量的车辆应返回 depot 以补充载重量。条件 (5) 确保没有两辆车辆选择相同的目的地，除非是 depot，而条件 (6) 确保车辆前往 \(J(s_k, v)\) 中的可到达客户或前往 depot。

关于客户存在和需求量的信息分两个阶段揭示。在第一个决策 epoch (\(k = 0\)) 时，尚未实现任何客户。因此，\(s_0 = ([l_0, ([l_0, 0, Q])_{v \in \mathcal{V}}], t_0)\)。此时，一个虚拟动作 \(x_0 = (l_0)_{v \in \mathcal{V}}\) 将系统转移到下一个决策 epoch (\(k = 1\))，其中系统时间和车辆状态保持不变；然而，已实现的客户位置和期望需求集合填充了客户集合 \(C_0\)。因此，我们有：\(s_1 = ((l_c, d_c, \bar{d}_c)_{c \in C_0}, ([l_0, 0, Q])_{v \in \mathcal{V}})\)。对于每个已实现的客户 \(c \in C_0\)，我们在开始时设置 \(d_c^c = -1\)，并在首次访问时更新它。此外，\(h_c\) 对所有客户最初设置为 1。值得注意的是，VRP-VCSD 是一个随机 MDP，这突出了为该 MDP formulation 拥有高效策略的重要性。

我们开发了一种考虑所有可能客户实现的策略，可以处理从未见过的实现。因此，系统从没有客户开始，在决策 epoch 1 将揭示一个随机客户集合。对于 \(k \ge 1\)，假设 \(C_0\) 是固定的。令 \(w\) 为客户需求的一个样本场景，\(w_k \subset w\) 为在决策 epoch \(k\) 时观察到实际需求的客户已实现需求量的集合。在决策 epoch \(k \ge 1\) 时，活跃集合 \(\tilde{\mathcal{V}}_k\) 中的车辆从状态 \(s_k\) 中的可能动作集合 \(A(s_k)\) 采取动作，系统转移到下一个状态 \(s_{k+1} = S^M(s_k, w_k, x_{k+1})\)，其中 \(S^M(\cdot)\) 是一个两步转移函数。在第一步中，决策后状态 \(s_k^p\) 是采取动作 \(x_k\) 后立即出现的状态，但在揭示外生信息 \(w_{k+1}\) 之前（如果存在）：

\(h_{k,c}^v = 0, \forall (v \in \tilde{\mathcal{V}}_k | x_k^v \neq l_0).\)

\(a_v = t_k + \tau_{l_{c_k}, l_{x_k^v}}, \forall v \in \tilde{\mathcal{V}}_k.\)

\(l_v = l_{x_k^v}, \forall v \in \tilde{\mathcal{V}}_k.\)

\(t_{k+1} = \min_{v \in \tilde{\mathcal{V}}_k} a_v.\)

方程 (8) 将所选客户标记为不可用。活跃车辆的到达时间和位置使用方程 (9) 和 (10) 更新。最后，方程 (11) 建立了下一个决策 epoch (\(k + 1\)) 的时间，通过



![](img/6b552148bee7dd4ab298cef20440a103_5_0.png)

从后决策状态 $s_k^v$ 转移到下一状态 $s_{k+1}$。令 $\tilde{C}_{k+1} = \{c \in C_0 | \exists v \in \tilde{\mathcal{Y}}_{k+1}, l_v = l_c\}$ 为在决策时刻 $k+1$ 被服务的客户集合。如果 $\tilde{C}_{k+1}$ 中某客户的实际需求尚未实现（$d_k^c = -1$），其值将被设置为观测到的需求 $u_{k+1}^c$。

```
\hat{d}_k = u_{k+1}^v, \forall v \in \tilde{\mathcal{C}}_{k+1} | \hat{d}_k = -1).
```

令 $n_k^{v+1}$ 为车辆 $v \in \tilde{\mathcal{Y}}_{k+1}$ 在决策时刻 $k+1$ 服务的需求量，定义为：

```
$n_k^{v+1} = \min\{d_{k+1}^c, q_k^v\}, \forall \{v \in \tilde{\mathcal{Y}}_{k+1} | l_v \neq l_0\}$.
```

其中 $e_v$ 指代由车辆 $v$ 服务的客户 $c \in \tilde{C}_{k+1}$（即，$l_v = l_c$）。随后，$\tilde{C}_{k+1}$ 中客户的未服务需求和 $\tilde{\mathcal{Y}}_{k+1}$ 中车辆的可用容量按如下方式更新：

```
\hat{d}_k^c = \hat{d}_k^c - n_k^{v+1}, \forall \{v \in \tilde{\mathcal{Y}}_{k+1} | l_v \neq l_0\}.
```

```
$q_k^v = \begin{cases} q_k^v - n_k^{v+1} & \text{if } l_v \neq l_0 \\ 0 & \text{otherwise.} \end{cases} \quad \forall v \in \tilde{\mathcal{Y}}_{k+1}$.
```

$\tilde{C}_{k+1}$ 中需求未被完全服务的客户将继续可供服务。因此，

```
$h_v = 1, \forall \{v \in \tilde{C}_{k+1} | d_k^c > 0\}$.
```

这两个步骤在图 1 中有所展示，该图展示了一个包含四个客户和两辆车辆的示例。

我们将终端决策时刻 $K$ 定义为所有车辆位于配送中心且由于时长限制 $L$ 而别无选择只能留在配送中心的时间点（即，$A(s_k) = \{l_0 | e_v \in \tilde{\mathcal{Y}}\}$）。奖励函数 $R(s_k, x_k, w)$ 定义为在状态 $s_k$ 下采取动作 $x_k$ 所服务的需求量，且外生信息 $w$ 被观测到。

```
$R(s_k, x_k, w) = \sum_{(e_v \in \tilde{\mathcal{Y}}_{k+1} | s_k^v = l_0)} \min\{d_k^c, q_k^v\}$.
```

```
$d_k^{c*} = \begin{cases} u_k^{c*} & \text{if } d_k^c = -1 \\ d_k^c & \text{otherwise.} \end{cases} \quad \forall c \in \mathcal{C}_0$.
```

其中 $u_k^{c*}$ 是车辆 $v$ 在决策时刻 $k$ 访问客户 $c$ 时观测到的客户 $c$ 的需求量。决策时刻 $k$ 对应于车辆 $v \in \tilde{\mathcal{Y}}_k$（该车辆在决策时刻 $k$ 选择了客户 $x_k^v$）到达其目的地的时间点：$\hat{k} \in \{k \in \{0, \dots, K\} | t_k = t_k + \tau_{l_v, l_{x_k^v}}\}$。因此，奖励的收集通常是延迟的。

处于状态 $s_k$ 的值定义为 $V^*(s_k)$。我们的目标是寻找一个策略 $\pi$，该策略指示可行动作空间 $A(s_k)$ 中活跃集合 $\tilde{\mathcal{Y}}_k$ 内每辆车辆的下一个访问位置。所得策略选择动作，使得所有车辆服务的总需求量最大化。最优策略 $\pi^*$ 通过求解以下方程得到：

```
$V^*(s_k) = \max_{x_k \in A(s_k)} \mathbb{E}_w[R(s_k, x_k, w) + \gamma V^*(s_{k+1})]$.
```

```
$\pi^*(s_k) = \arg \max_{x_k \in A(s_k)} \mathbb{E}_w[R(s_k, x_k, w) + \gamma V^*(s_{k+1})].
```

与 Kullman et al. (2022) 类似，我们考虑折扣因子 $\gamma$，以赋予即时奖励更大的重要性。考虑 $\gamma < 1$ 对于确保无限时域 MDP 的值函数收敛是必要的（Puterman, 2005）。对于有限时域 MDP（如 VRP-VCSD），不必设置 $\gamma < 1$，但这样做可以显著提升学习性能（Powell, 2011）。在终端状态 $s_K$ 中，没有可供服务的客户。因此，$V^*(s_K) = 0$。

# 4. 解决方法

存在一些挑战，使得前一节提出的公式对 VRP-VCSD 来说难以处理。首先，状态表示的维度取决于客户的基数，而客户基数是随机的。因此，向量 $s_k$ 的大小将是可变的，并取决于已实现客户的数量，这阻碍了许多假设固定大小状态的求解方法的使用。例如，由于状态/动作向量的大小是可变的，无法实现线性回归方法来近似公式 (13) 中的值函数。此外，当状态可能包含大量客户且客户状态由连续变量表示时，状态空间将非常庞大。再者，管理多辆车辆使得由公式 (2)-(6) 定义的动作空间大小过大，处理如此庞大的动作集在计算上是不可行的。在本节中，我们描述了两种重新公式以应对这些挑战，以及所提议的求解算法。第一种重新公式是一种具有连续动作选择程序的 MDP。它记为 MDP-C，并在第 4.1 节中介绍。第 4.2 节介绍了第二种重新公式，该公式利用 MDP-C 的结构并融入观测函数的概念。第二种重新公式记为 MDP-CO。

## 4.1. 具有连续动作选择程序的 MDP 公式

如前所述，当每个决策时刻考虑多辆活跃车辆时，动作空间 $A(s_k)$ 会变得过大。为应对这一困难，我们利用 VRP-VCSD 的一个特定特征。在决策时刻 $k=0$ 时，$\tilde{\mathcal{Y}}_k$ 的基数等于 $m$。然而，对于所有后续时刻，多辆车辆同时到达各自目的地的可能性不大。

在本节中，类似于 Maxwell et al. (2010)（他们研究了救护车重定位问题），我们展示了如何将
![](img/6b552148bee7dd4ab298cef20440a103_6_0.png)
VRP-VCSD 重新公式化为具有连续动作选择程序的 MDP。在此框架中，每个决策时刻只有一辆车辆决定其下一个位置。具体而言，当多辆车辆需要被分配到下一次访问时，由于车队是同质的，会在它们之间强加一个（随机）顺序，从而将每辆车辆分配到不同的决策时刻。例如，对于在决策时刻 k 准备决定的两辆车辆的情况，我们将一辆车辆分配到当前决策时刻 k，另一辆分配到决策时刻 k + 1，其中 $t_k^1 = t_k$。

正式地，令 $\{v_k, \dots, v_L\}$ 为在决策时刻 $k$ 必须被分配到下一个位置的车辆集合。我们利用从 $k$ 到 $k + Y - 1$ 的决策时刻计数来容纳 $y$ 辆车辆的动作。具体而言，我们随机选择索引 $i \in \{1, \dots, y\}$ 并将车辆 $v = v_{k+i-1}$ 分配到当前决策时刻 $k$。然后我们表示决策时刻 $\tilde{V}_k$ 时系统的状态，使得 $\tilde{v} \in \tilde{V}_k$（即，$|\tilde{V}_k| = 1$）。随后对所有剩余车辆重复该过程，直到生成最后一个动作集 $\tilde{V}_{k+Y-1}$。

借助这一形式化，动作空间 $A(x_k)$ 可以明确地用活跃车辆 $\tilde{v}$ 表示为：

```
A(s_k, \tilde{v}) = x_k \in \{J(s_k, \tilde{v}) \cup \{l_0\} :
x_k = l_0 \text{ if } g_k = 0,
x_k \neq l_0 \text{ if } g_k(s_k, \tilde{v}) \neq \emptyset \}.
```

其中，条件 (21) 要求 $x_k$ 必须是配送中心可行客户集合 $J(s_k, \tilde{v})$ 中的一个客户。条件 (22) 迫使活跃车辆在没有剩余容量时前往配送中心，条件 (23) 不允许车辆在有可服务的可达客户时停留在配送中心。我们注意到 $x_k$ 现在的维度为 1。通过从状态 $x_k$ 下为 $\tilde{v}$ 的可能动作集 $A(s_k, \tilde{v})$ 中采取动作 $x_k$，系统转移到下一状态 $s_{k+1} = S^M(s_k, x_k, w_{k+1})$，其中 $S^M()$ 是一个两步转移函数。

所提议的形式化使得公式 (8)-(18) 对 MDP-C 同样有效。图 2 说明了 MDP-C 在四个客户和两辆车辆示例中的动态。

与 MDP 公式类似，处于状态 $s_k$ 的值定义为 $V^*(s_k)$。在 MDP-C 中，我们的目标是寻找一个策略 $\pi$，该策略指示可行动作空间 $A(s_k, \tilde{v})$ 中活跃车辆 $\tilde{v}$ 的下一个访问位置。所得策略选择动作，使得所有车辆服务的总需求量最大化。最优策略 $\pi^*$ 通过求解以下方程得到：

```
V^*(s_k) = \max_{x_k \in A(s_k, \tilde{v}, l_0)} E_{w_k}[R(s_k, x_k, w) + \gamma V^*(s_{k+1})].
```

```
\pi^*(s_k) = \arg \max_{x_k \in A(s_k, \tilde{v}, l_0)} E_{w_k}[R(s_k, x_k, w) + \gamma V^*(s_{k+1})].
```

与 MDP 公式相比，MDP-C 有两个主要优势。首先，由于决策仅限于一辆车辆，动作空间的大小大幅减少到 $n$，其中 $n$ 是当前决策时刻可用客户的数量。其次，在保持系统全局状态的同时，MDP-C 使得可以筛选出对活跃车辆最相关的信息。在第 4.2 节中，我们利用这一特性并引入观测函数，该函数显著减小了状态空间的大小，并且，正如我们将展示的那样，使得可以固定状态向量的基数。

## 4.2. 具有连续动作选择程序和观测函数的 MDP 公式

在本节中，我们在 MDP-C 中引入观测函数。观测函数的主要目的是通过为活跃车辆适当选择最相关的信息并聚合剩余信息，来解决与大状态空间相关的挑战。正如我们将展示的那样，车辆观测能够实现比公式 (1) 中的表示更加紧凑的状态表示。此外，与取决于客户可变数量的公式 (1) 中的表示不同，车辆观测的基数可以固定。为此，我们识别了一个目标客户子集 $C_t \subset C_0$，我们认为该子集更



这对活跃车辆很有前景。因此，观察函数不是保留所有客户的详细信息，而是仅维护目标客户的综合信息并对其余部分进行聚合。更正式地说，观察函数 \(O(s_k, i)\) 以全局状态 \(s_k\) 和当前活跃车辆 \(i\) 作为输入，并返回 \(o_{k,E}\)，即车辆 \(i\) 观察到的状态。观察 \(o_{k,E}\) 由四部分组成：

\(o_{k,E} = [F_1; H_1; G_1; s_k]\). (26)

其中，\(F_1\) 是目标客户的状态，\(H_1\) 是服务区域内所有客户的聚合概览，\(G_1\) 是所有车辆的状态，\(t_k\) 是决策时刻 \(k\) 的时间。

考虑到我们的问题设置，我们确定了目标客户 \(c \in C_c\) 的两个期望特征：请求大需求量（\(d_c\)）和靠近活跃车辆（\(r_{i,c,E}\)）。因此，我们定义了一种新的度量来识别 \(\tilde{n}\) 个目标客户，其中 \(\tilde{n}\) 是一个输入。我们选择 \(\rho_{c,E} = \frac{d_c}{r_{i,c,E} d_c^{val}}\) 值最高的 \(\tilde{n}\) 个客户，其中当 \(d_c = -1\) 时 \(d_c^{val} = d_c\)，否则 \(d_c^{val} = d_c\)。该度量根据客户到活跃车辆的距离对其可服务需求进行归一化，并同时考虑可用容量。通过初步计算测试验证了根据其得分 \(\rho_{c,E}\) 选择目标客户的有效性。

为了维护与目标客户相关的信息，我们使用一组特征来表示每个目标客户 \(c\)：\((t_c, r_{i,c,E}, t_{c,d}, d_c, min(d_c, q_c))\)。在这个特征集中，\(t_c\) 指客户的位置，\(r_{i,c,E}\) 是客户与活跃车辆之间的行驶时间，\(t_{c,d}\) 是服务客户所需的时间，\(d_c\) 是客户的需求量（或预期需求，如果尚未实现），\(min(d_c, q_c)\) 显示活跃车辆可以服务的客户需求部分，\(\mu_k\) 指示实际需求是否实现。目标客户向量表示为 \(F_1 = [(t_c, r_{i,c,E}, t_{c,d}, d_c, min(d_c, q_c)), h_c \in c_c]\)。

我们提出了一种所有客户的聚合表示，以向活跃车辆提供环境概览。这里的挑战在于，随机客户集需要一种聚合技术，该技术能够处理可变数量的输入，同时提供固定大小的输出。为此，我们提出了一种热图式方法，将服务区域内的所有客户编码为固定大小的向量 \(H_1\)。具体来说，我们将服务区域划分为一组方形分区。我们令 \(C_c \in C\) 为位于分区 \(p \in P\) 中的分区集合。我们使用 \(C_p\) 表示由 \((x_p^{cg}, y_p^{cg})\) 分别表示该分区中的客户数量和总预期需求。因此，\(x_p^{cg} = |C_p|\)，\(y_p^{cg} = \sum_{c \in C_p} d_c\)，且 \(H_1 = ([x_p^{cg}]_{p \in P})\)。

除了 \(H_k\) 之外，\(G_k\) 由车辆的状态 \(G_k = [(l_{c,E}, q_{c,E})_{c \in V}]\) 组成，构成观察表示的第三部分（公式 (26)）。因此，\(s_k\) 和 \(o_{k,E}\) 之间的主要区别在于，可变大小的客户状态被固定大小的向量 \([F_1, H_1]\) 所取代。与状态表示 \(s_k\) 相比，观察表示 \(o_{k,E}\) 有两个优势：它克服了可变大小状态的问题，并减少了观察的维度。具体来说，\(s_k\) 中客户状态的维度为 \(4 + |C_c|\)，而 \([F_1, H_1]\) 的维度为 \((6 + \tilde{n} + 2 * |P|)\)。例如，假设平均客户数量为 50，则 \(s_k\) 的维度平均为 200。但是，假设 \(\tilde{n} = 10\) 且 \(|P| = 25\)，则 \(o_{k,E}\) 的维度将固定为 66。

为了减少 \(o_{k,E}\) 的维度，使用目标客户通过将活跃车辆的动作限制为目标客户来减少其动作空间的维度。因此，在 MDP-CO 的 \(J(s_k, i)\) 定义中（用于构建活跃车辆的动作空间），我们用 \(C_c\) 替换 \(C_c\)。结果，动作空间的大小减少到 \(|C_c| + 1\)，其中 \(|C_c| \le 5\)。

通过用活跃车辆的观察 \(o_{k,E}\) 替换状态 \(s_k\)，我们将公式 (24) 和 (25) 重新表述如下：

\(V^*(o_{k,E}) = \max_{s_k \in A(o_{k,E})} \mathbb{E}_{s_k}[R(o_{k,E}, x_k, t_k) + \gamma V^*(o_{k+1,E})]\). (27)

\(\pi^*(o_{k,E}) = \arg \max_{s_k \in A(o_{k,E})} \mathbb{E}_{s_k}[R(o_{k,E}, x_k, t_k) + \gamma V^*(o_{k+1,E})]\). (28)

其中，\(i^E\) 指决策时刻 \(k+1\) 中的活跃车辆，\(R(o_{k,E}, x_k, t_k)\) 和 \(A(o_{k,E})\) 分别在公式 (17)-(18) 和 (21)-(23) 中定义。通过用 \(C_c\) 替换 \(C_c\)。我们规定，从观察状态 \(o_{k,E}\) 到 \(o_{k+1,E}\) 的转换遵循全局状态从 \(s_k\) 到 \(s_{k+1}\) 的演变。

## 4.3. MDP-CO 的 Q-learning

尽管 MDP-CO 表述的状态空间和动作空间比 MDP 表述小得多，但它仍然受到所谓的维度灾难的影响，这使得通过传统随机动态规划难以求解。文献中已提出多种近似方法来克服这一挑战。有关全面综述，参见 Powell, 2011。在本文中，我们考虑 Q-learning 算法。

Q-learning 是一种基于近似值迭代的无模型算法，其中代理通过与环境的一系列交互来学习如何行为，以最大化收集的奖励，从而产生满足公式 (20) 的策略。具体来说，该模型称为该状态-动作对的 Q 因子（\(Q(s_k, x_k)\)）。事实上，可以用 Q 因子重写贝尔曼方程（在公式 (19) 中定义）如下：

\(V^*(s_k) = \max_{x_k \in A(s_k)} Q(s_k, x_k)\). (29)

其中：

\(Q(s_k, x_k) = R(s_k, x_k, t_k) + \gamma \max_{x_{k+1} \in A(s_{k+1})} Q(s_{k+1}, x_{k+1})\).

读者可参阅 Powell (2011) 以获取该算法的完整概述。算法 1 说明了 Q-learning 的一般结构。该算法在问题随机组件的不同样本场景下模拟问题多次试验（\(Trials, MAX\)）。模拟遵循所谓的 \(\epsilon\)-贪婪策略，该策略允许对动作空间进行随机探索。在算法的初始阶段，探索级别通常较大，此时动作大多随机选择。随着算法的进行，通常优先选择估计值较高的动作。Q-learning 利用代理与环境之间的交互来更新 \(Q\) 值（即所谓的经验）。经验定义为一个元组 \((s_k, x_k, r_k, s_{k+1})\)，描述了代理与环境的交互，包括代理对状态 \(s_k\) 的观察、其动作 \(x_k\)、接收到的奖励 \(r_k\)（在 VRP-VCSD 中，\(r_k = R(s_k, x_k, t_k)\)）以及下一状态 \(s_{k+1}\) 的观察。对于每个经历的状态-动作对，我们使用以下方程将其 Q 值估计为 \(Q(s_k, x_k)\)：

\(Q(s_k, x_k) = r_k + \gamma \max_{x_{k+1}} Q(s_{k+1}, x_{k+1})\). (30)

其中，\(\gamma\) 是折扣因子。然后，我们根据以下标准 Q-learning 更新方程（Powell, 2011）更新 \(Q(s_k, x_k)\)：

\(Q(s_k, x_k) \leftarrow Q(s_k, x_k) + \alpha(Q(s_k, x_k) - Q(s_k, x_k))\). (31)

算法 1 返回一组可用作决策策略的 Q 值。特别是，生成的决策策略将是：

\(\pi^*(s) = \arg \max_{x_k \in A(s_k)} Q(s_k, x_k)\). (32)

为了在 MDP-CO 表述中实现 Q-learning，我们在公式 (30) 中替换奖励 \(r_k\)、状态 \(s_k\) 和动作空间 \(A(s_k)\)。





```
Algorithm 1: Generic Q-learning Algorithm
Initialize: set Q values to 0
while trials < TRIALS_MAX do
    Choose a sample scenario w
    Observe state s_0
    k = 0, simulate = True
    while simulate do
        Take action: x_k = { random action in A(s_k) \epsilon ... }
        Transit to s_{k+1} = S^w(s_k, x_k, w) and observe the reward r_k
        Estimate and update new Q values:
            * Q(s_k, x_k) = { r_k ... }
            * Q(s_k, x_k) = Q(s_k, x_k) + \alpha(Q(s_{k+1}, x) - Q(s_k, x_k))
        k = k + 1
        if A(s_k) = \emptyset then simulate = False
        end
    end
    Set trials = trials + 1
    Decay the exploration rate \epsilon
end
return Q values
```

由主动车辆的奖励函数 R(O_{k,p}, x_i, w)、观测 o_{k,p} 和动作空间 A(O_{k,p}, \epsilon) 分别定义，如下：

```
Q(O_{k,p}, x_i) = R(O_{k,p}, x_i) + \gamma max_{x_{k+1} \in A(O_{k+1,p}, x_i)} Q(O_{k+1,p}, x_{k+1}). (33)
```

我们将 Q(O_{k,p}, x_i) 表示为 Q(O_{k,p}, x_i) 的估计值，并用它来更新给定状态-动作对的 Q 函数。我们通过使用以下公式来实现这一点，该公式改编自公式 (31)：

```
Q(O_{k,p}, x_i) <- Q(O_{k,p}, x_i) + \alpha * [Q(O_{k,p}, x_i) - Q(O_{k,p}, x_i)]. (34)
```

我们将 Q 值实现为人工神经网络的形式，而非传统的查找表。该方法在文献中称为 Q-network，用于返回给定观测-动作对 (o_{k,p}, x_i) 的近似 Q 值。为了计算效率，理想的做法是设计 Q-network，使得仅一次前向传播即可返回 A(O_{k,p}) 中所有 (|C_p|+1) 个动作的 Q 值。为此，我们考虑一个每次调用返回 \hat{n} + 1 个 Q 值的神经网络。请注意，在某些情况下，目标客户的数量可能少于 \hat{n}，这会使 A(O_{k,p}, \epsilon) 的基数可变，但限制在 \hat{n} + 1 以内。因此，在 Q-network 近似的 \hat{n} + 1 个 Q 值向量中，我们将前 |C_p| 个值关联到目标客户 C_p 的 Q 值，并将最后一个值分配给车场。与目标客户或车场均无关的 Q 值将设为 0。我们注意到，特征提取函数取决于场景特征 w。这些特征在文献中也被用作与动作相关的特征（Powell and Ma, 2011）。

所提观测函数的一个关键优势在于能够采用相对简单且通用的人工神经网络（ANN）。因此，我们采用具有两个隐藏层（全连接）和 ReLU 激活函数的简单神经网络结构，以展示我们观测函数的有效性，并强调车辆观测函数中工程化特征的重要性。该网络将观测表示 (o_{k,p}) 作为输入层，并在输出层返回近似 Q 值。我们用 h^{in} 和 h^{out} 表示输入层和输出层的大小，其中 h^{in} = 6l + 2|P| + 3m + 1，h^{out} = \hat{n} + 1。我们注意到，所采用神经网络的结构和隐藏层的大小是基于初步实验选择的。具体来说，我们将隐藏层的大小分别设置为 \lfloor \frac{h^{in} + h^{out}}{2} \rfloor + h^{mid} 和 \lfloor \frac{1}{2}(h^{in} + h^{mid} + h^{out}) \rfloor。\cite{...} 中的图 3 说明了所提人工神经网络的架构。用 \theta 表示所提神经网络的可训练权重，观测-动作对的 Q 值表示为 Q(O_{k,p}, x_i, \theta)。值得注意的是，任何涉及 Q(O_{k,p}, x_i) 的等式也适用于 Q(O_{k,p}, x_i, \theta)。

为训练所提 Q-Network，我们最小化所谓的损失函数。我们基于新估计的值 Q(O_{k,p}, x_i, \theta) 与当前估计 Q(O_{k,p}, x_i) 之间的差异来定义该函数，记为 \Delta（即，\Delta = Q(O_{k,p}, x_i, \theta) - Q(O_{k,p}, x_i, \theta)）。在文献中使用的多种损失函数中，我们发现 Huber 损失函数优于常用的均方误差（MSE）和平均绝对误差（MAE）等函数。Huber 损失在 \Delta 较小时表现为 MSE，在 \Delta 较大时表现为 MAE。Huber 损失定义为：

```
Huber(\Delta) = \begin{cases} \frac{1}{2}\Delta^2 & \text{for } |\Delta| \le \delta \\ \delta(|\Delta| - \frac{1}{2}\delta) & \text{otherwise,} \end{cases} (35)
```

其中 \delta 是一个控制参数。通过设置 \delta = 5 并使用 Adam 优化器（Kingma and Ba, 2014）来更新网络以最小化损失函数，我们获得了最佳结果。

算法 2 总结了我们的 QN-CO 算法。与 Mnih et al. (2015) 建议的类似，我们的初步结果表明，使用目标网络（Van Hasselt et al., 2016）和经验回放内存可以加速收敛。通过采用目标网络（在算法 2 中由 \bar{\theta} 参数化），模型从稳定的目标中学习。目标网络 \bar{\theta} 每隔 \bar{n}_d 次试验从主网络 \theta 定期复制。在经验回放内存中，经验存储在一个先进先出列表中，记为 B，其大小固定为 \bar{n}_r。在每次迭代中，从随机状态 s_0 开始，从该列表中采样若干经验（B）以更新神经网络中的权重（\theta）。文献（Mnih et al., 2015）中提到了使用经验回放内存的几个优势，例如打破连续经验之间的相关性，并为出现频率更高的经验提供更多机会。探索率（\epsilon）和学习率（\alpha）在训练阶段线性衰减。衰减率根据训练过程的长度确定。

# 5. 实验结果

在本节中，我们介绍计算实验。由于文献中没有可用的实例集，我们为 VRP-VCSD 构建了一组新的实例。我们设计了三个主要实验。第一个实验在 5.1 节中介绍，旨在评估 QN-CO 算法的整体性能。为此，我们实现了五个基准，分别称为确定性先验策略（APP）、MDP-C 表述的 Q-Network（QN-C）、随机策略（RP）、贪婪策略（GP）和混合贪婪策略（HP）。鉴于 APP 需求解决非常复杂的确定性优化问题，我们仅在相对较小的实例上对其进行测试，并对其他四个基准在较大的实例上进行实验。第二个实验在 5.2 节中介绍，旨在将 QN-CO 与现有文献进行比较。挑战在于，由于我们所知最接近的问题是 VRPSD，（Goodson et al., 2016）为其开发了当前最先进的方法，因此无法进行直接比较。如前所述，VRPSD 可以被视为 VRP-VCSD 的一个特例，其中客户位置和预期需求均预先已知。尽管我们的算法没有利用问题的特定特征，但结果表明，我们的算法具有竞争力，有时甚至优于 Goodson et al. (2016) 的结果。5.3 节中的第三个实验可以视为第二个实验的扩展，我们在其中探讨修改 QN-CO 的训练阶段以开发能够处理更广泛范围

![](img/6b552148bee7dd4ab298cef20440a103_9_0.png)

```
Algorithm 2: The QN-CO
Initialize the Q-network and the target Q-network with random weights \(\theta, \bar{\theta}\)
\(B = [\emptyset]\)
while trials < TRIALS_MAX do
    Choose a sample scenario \(\omega\) and observe a new set of customers \(\mathcal{C}_\omega\)
    \(t_k = 0, k = 0, \bar{o}_{prev} = \emptyset, \text{Buff} = [\emptyset]_{|\mathcal{V}|_{K+1}}, \text{simulate} \leftarrow True\)
    while simulate do
        \(\vartheta \leftarrow\) a random \(v \in \mathcal{V}_k\)
        if \(t_k > T\) then
            Transit from \(s^t_{k-1}\) to \(s_k\) and observe the reward \(r\)
            \(\text{Buff}[\vartheta_{last}] \leftarrow (o_{last-1}, o_{last}, \mathbf{x}_{k-1}, o_k, \theta)\)
            if Buff \(|\vartheta| = \theta\) then
                \((a, v, x, o', s') \leftarrow \text{Buff}[\vartheta]\)
                Append \((a, v, x, o', r, s')\) to \(B\)
            end
        end
        Observe \(o_k = O(s_k, \vartheta)\)
        Take action: \(x_k \leftarrow \begin{cases} \text{random action in } \mathcal{A}(o_k, \vartheta) & rand[0, 1] < \epsilon \\ \arg \max_a Q(o_k, x, \cdot, \theta) & \text{otherwise} \end{cases}\)
        Transit from \(s_k\) to \(s^t_k\)
        if \(rand[0, 1] < \zeta\) then
            Estimate and update new Q values:
                Sample a batch of experiences \(\bar{B}\) from \(B\)
                Compute the estimation
                \(Q(o_k, x, \theta) \leftarrow \begin{cases} r & \mathcal{A}(o_k) = \{t_k\} \wedge t_k = t_o \\ r + \gamma \max_{a'} Q(o', x', \cdot, \bar{\theta}) & \text{otherwise} \end{cases}, \forall (o, v, x, s, r, s') \in \bar{B}\)
                Compute the loss function: \(\Phi = \mathbb{E}_{\bar{B}} \left[ \text{Huber} \left( Q(o, x, \theta) - \bar{Q}(o, x, \bar{\theta}) \right) \right]\)
                Update the network weights \(\theta\): \(\theta \leftarrow \theta - \alpha \nabla_\theta \Phi\)
        end
        \(k \leftarrow k + 1\), and \(o_{prev} \leftarrow o\)
        if \(\mathcal{A}(o_k, \vartheta) = \emptyset \wedge t_k = t_o, \forall v \in \mathcal{V}\) then
            \(\text{simulate} \leftarrow \text{False}\)
        end
    end
    trials \(\leftarrow\) trials + 1
    Every \(\beta_j\) trials, \(\bar{\theta} \leftarrow \theta\)
    Decay the learning rate \(\alpha\) and the exploration rate \(\epsilon\)
end
return Q values
```

针对特定参数（如持续时间限制和随机变异性）汇总的 VRPS 实例。最后，附录 C 中介绍了一个额外实验，简单演示了我们的算法提供的策略可以轻松嵌入为回滚算法中的基础策略。我们注意到，根据问题的大小，按照算法 2 训练一个策略需要 24 到 36 小时。例如，车辆和客户较少或持续时间限制较短的问题，所需训练时间较少。该



| $\Psi_s$ | $\hat{n}$ | $\hat{m}$ | $L$ |
|---|---|---|---|
| 极低 (VL) | 10 | 2 | 143.71 |
| 低 (L) | 15 | 2 | 201.38 |
| 中等 (M) | 23 | 3 | 221.47 |
| 高 (H) | 53 | 7 | 195.54 |
| 极高 (VH) | 83 | 11 | 187.29 |

算法 2 的超参数值和计算环境在附录 A.2 中描述。在第 5.4 节中，我们基于计算实验提出了管理洞察。

## 5.1. VRP-VCSD 中 QN-CO 的性能

我们在第 5.1.1 节中描述了实例集的主要特征，而附录 A.1.1 提供了实例生成方法的详细信息。基准策略 APP、QN-CO、RP、GP 和 HP 在第 5.1.2 节中描述。我们在第 5.1.3 节中报告计算结果。

### 5.1.1. VRP-VCSD 实例

在构建基于学习方法的计算实验时，按照惯例，我们需要提供两种输入数据，一种用于算法的训练阶段，另一种用于测试阶段。这两个集合的元素是手头问题的样本。尽管训练集和测试集是不同的，但它们通常使用相同的程序生成。

我们将实例 $\epsilon$ 定义为元组 $\epsilon = (A, \Psi_s, \Psi_q, \Psi_t, \Psi_d, \Psi_p, m, Q, L)$，其中 $A$ 表示划分为区域集合 $Z$ 的服务区域，$\Psi_s, \Psi_q, \Psi_t, \Psi_d, \Psi_p$ 分别表示每个区域 $z \in Z$ 中客户数量 $n_s$（客户密度）、客户位置、预期需求、实际需求的概率分布函数。此外，$m, Q, L$ 分别表示车辆数量、车辆容量和时长限制。我们在附录 A.1.1 中详细说明了实例生成程序。具体地，我们考虑客户密度 $\Psi_s$ 的五种不同分布：极低、低、中等、高、极高，以及车辆容量 $Q$ 的三个不同值（25、50 和 75），从而得到包含 15 个实例的集合 $I$。此外，分布 $\Psi_q$ 决定附录 A.1.1 中 $m$ 和 $\hat{n}$ 的值。对于给定的 $\Psi_s$，表 2 报告了每个 $\Psi_s$ 对应的 $\hat{n}, \hat{m}, L$ 的结果值。

我们注意到，测试实例和用于生成训练实例的代码可在 https://github.com/moda707/vrpvcsd-instances 获得。给定实例 $i$，通过从分布 $\Psi_s, \Psi_q, \Psi_t, \Psi_p$ 中采样得到一个实现 $\tilde{i}$（也称为样本或场景）。$i$ 的所有实现的集合表示为 $\tilde{I}(i)$。

### 5.1.2. 基准

我们现在描述基准策略。APP 假设已知客户位置和预期需求。然后它构建一组路线，并在 VRP-VCSD 设置中对其进行评估。为了求解 VRP-VCSD 设置，我们遵循了 VRP-VCSD 的确定性对应问题（即，由附录 A.3 中描述的 MILP 求解的需求预期值和实际需求）。我们通过为给定客户集求解该公式来找到最优路线集，这些客户的需求对应其预期值。然后，我们通过模拟经典补救策略（即，一旦车辆容量被超过，就会执行返回配送中心的行程并恢复车辆容量）对 100 个需求实现进行评估，来评价这些路线的性能。MILP 由 CPLEX 20.1 求解，时间限制为两小时。与可以对任何客户集（从给定分布函数生成）即时执行的 QN-CO 不同，此基准需要花费大量时间来为每个客户实现找到固定路线。

QN-C 基准方法是指在 MDP-C 公式上实现的 Q-learning 算法。我们回顾，MDP-C 是指改进了连续动作 MDP 选择策略但未采用所提观测函数的 MDP 公式。在 MDP-C 中，状态的基数是可观测的，并且取决于所考虑的客户数量。由于车辆算法要求状态为固定大小的向量，我们假设 QN-C 中的客户数量不超过预定义的输入参数 $\hat{n}$，其中 $\hat{n} > n$。然后，我们不再根据可变大小的客户集 $C_t$（如公式 (1) 所述）来表示状态 $s_t$，而是定义如下：

$s_t = ((l_t, h_t, \vec{d}_t, d_t, \vec{e}_t)_t, \dots, (l_{t-\hat{n}}, h_{t-\hat{n}}, \vec{d}_{t-\hat{n}}, d_{t-\hat{n}}, \vec{e}_{t-\hat{n}}))_t, \forall t.$ (36)

在此表达式中，$C'_0 = C_0 \cup C_p$，其中 $C_p$ 是一组 $\hat{n} - |C_0|$ 个虚拟客户，对于所有 $t \in C_p$，我们设置 $l_t = 0, h_t = 0, \vec{d}_t = \vec{0}, d_t = 0$ 和 $\vec{e}_t = \vec{0}$。为了近似 QN-C 中的 Q 值，我们通过采用与 QN-CO（在第 4.3 节中描述）相同的程序来构建 Q 网络。然而，在此情况下，人工神经网络接收全局状态作为输入，这是一个大小为 $(4 + \hat{n} + 3 \times m + 1)$ 的向量，并返回一个大小为 $\hat{n} + 1$ 的向量，表示所有客户和配送中心的 Q 值。对于每个状态 $s_t$，每个客户 $C_q \in \{A(s_t, \epsilon)\}$（即可行客户）的决策概率和 Q 值被掩码为零。我们注意到，QN-C 和 QN-CO 保持相同的所有超参数和训练设置。

在 RP 中，动作从动作集中随机选择。我们将与此策略进行比较，因为当 $\epsilon$-贪婪方法中的探索率设置为 1 时，这是 QN-CO 起始时的策略。因此，我们的模型相对于 RP 的改进展示了学习的效果。

GP 在每个决策时期选择 $\vec{d}_t$ 最高的客户 $c \in A(s_t, \epsilon)$。我们回顾，$\vec{d}_t$ 提供客户 $c$ 的预期或剩余需求。如果多个客户具有相同的 $\vec{d}_t$，则选择较近的一个。由于 GP 根据服务需求方面的潜在回报选择客户，因此它与 VRP-VCSD 回报保持一致。

最后，受第 4.2 节中我们提出的选择目标客户程序的启发，HP 在每个决策时期选择 $\rho_{c,t}$ 最高的客户 $c \in A(s_t, \epsilon)$，此时活动车辆为 $\vec{v}$。该度量通过活动车辆的距离对每个客户的需求进行归一化。因此，需求高且可用最短旅行时间服务的客户将被优先处理。

RP、GP、HP 和 QN 与我们的 QN-CO 更具可比性。然而，RP、GP 和 HP 无法处理抢先补货。因此，动作集重新定义为：

$\Lambda(\epsilon, \vec{v}) = \begin{cases} \{l_0\} & q_s = 0 \quad \forall J(s_t, \epsilon) = \emptyset \\ J(s_t, \epsilon) & \text{otherwise.} \end{cases}$ (37)

### 5.1.3. 结果与讨论

如前所述，基准策略 APP 要求为每个客户实现求解复杂的确定性 MILP。鉴于我们施加的两小时时间限制，APP 只能处理密度为 VL 和 L 的实例。因此，我们将讨论组织为两部分。在第一部分中，我们展示密度为 VL 和 L 的实例，并将 QN-CO 与 QN-C、QN、RP、GP 和 HP 进行比较。在此情况下，我们还将车辆容量重置为 25 和 50，因为对于 $Q = 75$ 几乎所有需求都可以得到服务。在第二部分中，我们将 QN-CO 与 QN-C、RP、GP 和 HP 在密度为 M、H 和 VH 的实例上的性能进行比较。

获取训练集和测试集的方法对于每个实例 $i \in I$ 都是相同的。具体地，训练集是通过从 $\tilde{I}(i)$ 中采样 300 万个实现 $\tilde{i}$ 得到的。然后我们在这些实现上训练了 QN-CO 和 QN-C。在最初的一百万次试验中，探索率从 1.0 线性衰减至 0.1。学习率也在最初的两百万次试验中从 $10^{-3}$ 线性降低至 $10^{-5}$。如下文详细说明，由于计算限制，测试的基数



| \(\Psi_r\) | \(Q\) | \(\alpha\) | 最优 | \(\mathbb{E} \sum d_r\) | QN-CO | %\(\sum d_r\) | %APP | %QN-C | %RP | %GP | %HP |
|---|---|---|---|---|---|---|---|---|---|---|---|
| VL | 25 | | | | 68.9 | 66.3% | 2.6% | 22.7% | 33.8% | 26.0% | 26.3% |
| VL | 50 | 10.4 | 17/20 | 105.0 | 87.3 | 83.5% | 1.2% | 19.7% | 44.3% | 15.7% | 14.4% |
| | | | 平均 | | | | 1.8% | 20.9% | 40.0% | 19.9% | 19.3% |
| L | 25 | | | | 99.6 | 69.1% | 2.3% | 56.7% | 56.9% | 24.5% | 13.7% |
| L | 50 | 15.0 | 4/20 | 147.5 | 122.0 | 84.2% | 10.5% | 16.7% | 45.2% | 18.2% | 15.0% |
| | | | 平均 | | | | 8.5% | 26.7% | 48.1% | 19.8% | 14.7% |
| | | | 总平均 | | | | 3.0% | 22.0% | 41.5% | 19.9% | 18.4% |

for the first part is smaller than the test set of the second part. Note that although the training and the test sets are sampled from the same distributions, they are disjoint.

For each customer with densities VL and L, the test set is obtained by generating ten customer realizations. For each customer realization, we then generate 100 demand realizations, resulting in 1000 scenarios. Table 3 shows the comparison based on average performance of QN-CO, APP, QN-C, RP, GP, and HP. Extended results are presented in Table B.13 in Appendix B. The first two rows in Table 3 indicate the characteristics of the instance, while columns \(n\) and \(\mathbb{E} \sum d_r\) show the average number of customers and the average total expected demand. Column Opt. reports the number of customer realizations solved to optimality by the APP for each instance. The average total demand served by our proposed policy is reported in column QN-CO. Column %\(\sum d_r\) shows the portion of customer requests served by QN-CO. Column %APP, %QN-C, %RP, %GP, and %HP measure the improvement of QN-CO over the four benchmarks, where measure is %, is computed as %\(\times \frac{\text{QN-CO} - X}{\text{QN-CO}} \times 100\).

The APP obtains optimal solutions in 17 out of 20 customer realizations on instances with the density VL. This number decreases to 4 out of 20 for instances with the density L. Therefore, the values in Table 3 refer to realizations for which APP obtained optimal routes. QN-CO outperforms APP by an average of 3.0%. This suggests that, when considering the densities VL and L, even by giving the APP sufficient time to solve the resulting deterministic problem, our method is still a better choice. Furthermore, QN-CO outperforms QN-C, RP, GP, and HP by an average of 22.0%, 41.9%, 19.9%, and 18.4%. We note that such improvements increase for %QN-C and %RP, which relatively remain stable for %GP, and decrease for %HP with the density. This is expected since for the former, as for the latter, the size of the state and the action set in QN-C becomes larger, resulting in a more complex problem. Also, the increase in the number of customers augments the probability that RP deviates from the optimal solution. A denser instance, in contrast, is more favorable for GP and HP. Intuitively, as instances become denser, the knapsack component of the problem becomes dominant, and greedy policies are known to behave well on these kind of problems.

According to Table 3, as the vehicle capacity becomes (from 25 to 50 in the density VL), the improvement over APP decreases (from 2.6% to 1.2%). To explain this finding, we remark that the vehicle capacity directly impacts the probability of route failure. When the capacity is larger, the routes are less vulnerable to failure caused by the number of customers. Therefore, we argue that QN-CO outperforms method APP more frequently on instances with smaller capacity because our method can better handle route failures. Validating this finding for instances with customer density L is not easy because only a few could be solved optimally.

We now discuss the performance of QN-CO on instances with densities M, H and VH. The test set is obtained by sampling 500 customer realizations and 500 demand realizations for each instance \(i \in I\) with densities M, H and VH, resulting in 250,000 scenarios. The aggregated results are reported in Table 4, where the first four columns indicate the characteristics of the instance. The expected total demand for each instance is reported in column \(\mathbb{E} \sum d_r\). The results of QN-CO, along with the results of the four benchmarks, are reported in columns QN-CO, QN-C, RP, GP, and HP, respectively.

QN-CO outperforms QN-C by an average of 24.7%. This shows that the proposed observation function provides sufficient information for the active vehicle to decide. Although no specific pattern can be seen on changes of %QN-C with respect to the vehicle capacity, the improvement of our method over QN-C increases as the instances become denser. This can be explained by the fact that the increase in the number of customers makes the size of the state-action space in QN-C drastically larger. In contrast, the state-action space in our method is designed independent of the number of customers. In particular, this result shows that restricting the action set in QN-CO to a fixed number of target customers in order to reduce the action space, enhances the performance of our methodology.

QN-CO outperforms RP, GP, HP by 70.4%, 9.3%, and 4.9%, on average. The significant improvement over RP demonstrates the effect of the learning. According to Table 4, %GP and %HP fall from 11.1% and 6.0% to 7.0% and 3.5%, as the customer density increases. As previously stated, we argue that, as the customer density increases, the problem becomes more knapsack-like, and greedy policies perform well in this behavior in our results. To analyze the sensitivity of GP to variations in customer density. For this purpose, we normalize the demand served by GP by \(\mathbb{E} \sum d_r\). Notice that the value of \(\mathbb{E} \sum d_r\) solely depends on the level of \(\Psi_r\); hence, \(\frac{\text{GP}}{\mathbb{E} \sum d_r}\) gives us a normalized measure that can be used to assess the performance of GP with respect to variations in customer density. This value can also be viewed as the ratio of demands served by GP. The right side of Table 5 reports the average values of \(\frac{\text{GP}}{\mathbb{E} \sum d_r}\). We observe that, as the customer density rises, GP serves a larger ratio of demands. Specifically, the average ratio of demands served by GP increases from 73.4% to 76.5% when the customer density increases from M to VH. One intuitive explanation for this is that, as customers in the service area become denser, the problem for each vehicle will be more of a customer selection problem rather than a routing problem, where a long-term collective reward plays a decisive role. As a result, greedy policies, which ignore the routing component, perform better on more densely populated service areas. The left side of Table 5 reports average values of \(\frac{\text{QN-CO}}{\mathbb{E} \sum d_r}\). We observe that the performance of QN-CO increases as \(\frac{\text{QN-CO}}{\mathbb{E} \sum d_r}\) increases as the number of customers varies. In particular, the value of \(\frac{\text{QN-CO}}{\mathbb{E} \sum d_r}\) averaged across different values of Q, remains around \(\approx 82\%\) for each level of customer density. This finding is noteworthy because it implies that increases in the problem size due to higher customer density \(\Psi_r\), do not deteriorate the performance of QN-CO. Additionally, in line with the earlier discussion, we may attribute this result to the fact that, unlike GP and HP, QN-CO accounts for routing.

Finally, Table 4 shows that the %GP and %HP are usually higher when Q is smaller. For example, considering instances with VH customer density, the %GP declines from 9.9% to 5.5% when the vehicle capacity increases from 25 to 75. A possible reason for this result is that, according to Table 5, as Q increases, the percentage of demands served by QN-CO and GP increases to serve almost all demands. Thus there is a lower margin of improvement in higher vehicle capacities, which reduces the potential difference between their performances.





| $\Psi_n, m, L$ | Q | $\mathbb{E} \sum d_i$ | QN-CO | % $\mathbb{E} \sum d_i$ | QN-C | RP | GP | HP | %QN-C | %RP | %GP | %HP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | 25 | | 159.1 | 69.2% | 135.4 | 99.9 | 143.0 | 149.2 | 17.5% | 59.2% | 11.3% | 6.7% |
| M, 3, 221.5 | 50 | 230 | 193.1 | 83.9% | 162.7 | 120.6 | 171.4 | 180.6 | 18.7% | 60.2% | 12.7% | 6.9% |
| | 75 | | 210.1 | 91.4% | 170.5 | 128.9 | 192.4 | 201.0 | 23.2% | 63.0% | 9.2% | 4.5% |
| | 25 | | 360.9 | 68.1% | 296.3 | 217.9 | 321.5 | 345.2 | 19.8% | 60.8% | 11.1% | 6.0% |
| H, 7, 195.5 | 50 | 530 | 452.7 | 85.4% | 361.4 | 264.5 | 417.9 | 419.2 | 25.3% | 71.1% | 8.3% | 8.0% |
| | 75 | | 501.2 | 94.6% | 418.1 | 269.6 | 460.0 | 487.2 | 19.9% | 85.9% | 8.9% | 2.9% |
| | 25 | | 552.5 | 66.6% | 409.9 | 334.0 | 502.5 | 542.2 | 22.3% | 74.2% | 9.8% | 5.1% |
| VH, 11, 187.3 | 50 | 830 | 703.0 | 84.7% | 551.8 | 402.8 | 664.8 | 692.5 | 34.8% | 65.4% | 9.9% | 1.9% |
| | 75 | | 778.7 | 93.8% | 580.6 | 412.2 | 738.2 | 772.8 | 34.1% | 88.9% | 5.5% | 0.8% |
| | | | | | | | | | 平均 | 32.1% | 76.3% | 7.0% | 3.5% |
| | | | | | | | | | 总平均 | 24.7% | 70.4% | 9.3% | 4.9% |

| $\frac{Q}{\mathbb{E} \sum d_i}$ | Q | | | 平均 |
|---|---|---|---|---|
| | 25 | 50 | 75 | |
| M | 69.2% | 83.9% | 91.4% | 81.5% |
| H | 68.1% | 85.4% | 94.6% | 82.7% |
| VH | 66.6% | 84.7% | 93.8% | 81.7% |
| 平均 | 67.9% | 84.7% | 93.3% | 81.9% |

| $\frac{Q}{\mathbb{E} \sum d_i}$ | Q | | | 平均 |
|---|---|---|---|---|
| | 25 | 50 | 75 | |
| M | 62.2% | 74.5% | 83.6% | 73.4% |
| H | 60.7% | 78.9% | 86.8% | 75.4% |
| VH | 60.6% | 80.1% | 88.9% | 76.5% |
| 平均 | 61.1% | 77.8% | 86.5% | 75.1% |

## 5.2. QN-CO在VRPSD实例上的性能

VRPSD可以被视为VRP-VCSD的一个特殊版本，其中客户集（包括其位置和预期需求）是预先已知的。鉴于QN-CO的目的是处理可变客户集，它不假设知道客户位置，也不是为了利用此类信息而设计的。然而，我们现在表明，QN-CO可以与Goodson et al. (2016)提出的解决方案方法竞争，该方法是专门针对带有持续时间限制和多车辆的VRPSD的最佳启发式。

在5.2.1节中，我们定义实例集并描述场景生成过程。对于每个实例，我们在由5.2.1节所述分布函数采样的150万个客户需求实现场景组成的训练集上训练QN-CO。我们注意到，由于Goodson et al. (2016)研究的实例中客户位置没有特定的分布函数可用，因此所有训练场景都使用固定的客户位置集。与前一节类似，我们在前500k和一百万次试验中，将勘探率和学习率分别从1.0和10^-3线性衰减至0.1和10^-4。我们在5.2.2节中描述基准，并在5.2.3节中讨论结果。

### 5.2.1. VRPSD实例

作为VRP-VCSD的一个特殊版本，VRPSD假设客户数量、位置和预期需求均预先给出。因此，分布函数$\Psi_n, \Psi_q, \Psi_d$在本节中不起作用。其余的实例定义组件$(\mathcal{A}, \Psi_q, m, Q, L)$根据(Goodson et al. (2016))中使用的程序确定，该程序在附录A.1.2中描述。Goodson et al. (2016)对216个实例进行了实验。然而，尽管我们可以复现他们的实例，但我们专注于一个较小的集合，这超出了本文的范围。因此，我们选择一个相对挑战性的实例子集。具体来说，我们专注于从R101 Solomon实例构建的$n=75$的实例。在这些实例中，车辆数量$m$为11。我们将VRPSD实例$i \in \mathcal{I}$标识为$(L, Q, U)$，其中$L \in \mathcal{L}, Q \in \mathcal{Q}, \text{且 } U \in \mathcal{U}$。我们将$U$表示为需求$\Psi_q$的随机变异性。我们定义$\mathcal{L}, \mathcal{Q}, \text{和 } U$如下：$\mathcal{L} = \{\text{短, 中, 长}\}, Q = \{25, 50, 75\}, \text{且 } U = \{\text{低, 中等, 高}\}$。总共测试了27个实例。

### 5.2.2. 基准

Goodson et al. (2016)提出了一种基于补货固定路线策略的展开算法（RA）。RA是一种前向动态规划形式，可视为一步策略迭代（Bertsekas, 2013）。在每个决策时期，他们使用局部搜索启发式生成一组固定路线。然后，使用一组采样需求实现的奖励-未来值函数对每条固定路线进行评估。最后，选择奖励-未来值最高的固定路线，并选择该路线上的下一步移动。为了处理最多25个客户实例的抢先行动，他们求解一个辅助动态规划，以评估执行和不执行补货移动时遵循固定路线的奖励-未来值。对于超过25个客户的实例，他们提出了一种动态规划来处理最多100个客户的实例。Goodson et al. (2016)通过使用模拟退火算法求解VRPSD来获得初始固定路线。他们表明，高质量的初始固定路线起着至关重要的作用。根据他们的发现，与从低质量（随机生成）固定路线开始相比，从高质量初始解开始平均性能提高11.2%。当算法从高质量固定路线开始时，我们将此基准策略称为GHQ；当算法从低质量固定路线开始时，我们将其称为GLQ。

### 5.2.3. 结果与讨论

对于每个实例$i \in \mathcal{I}$，我们在由5.2.1节所述分布函数采样的150万个客户需求实现场景组成的训练集上训练QN-CO。我们回顾，由于Goodson et al. (2016)研究的实例中客户位置没有特定的分布函数可用，因此所有训练场景都使用固定的客户位置集。测试集$\hat{i}(\cdot)$通过对每个实例$i \in \mathcal{I}$采样500个需求实现获得。然后，我们将我们的方法与两个基准策略GLQ和GHQ进行性能比较。GLQ与我们的方法类似，因为像QN-CO一样，它不需要为每个实例计算初始路线。另一方面，GHQ需要为每个$i \in \mathcal{I}$实例计算高质量的初始路线。

比较结果总结在表6中。在此表中，前三列指示实例的特征。持续时间

![](img/6b552148bee7dd4ab298cef20440a103_13_0.png)

### 图4. QN-CO、GLQ和GHQ相对于随机变异性的性能

| L | Q | U | QN-CO | % E sum d_ij | GLQ | GHQ | %GLQ | %GHQ |
|---|---|---|---|---|---|---|---|---|
| S | 25 | L | 580.6 | 53.8% | 534.6 | 569.6 | 8.6% | -2.6% |
| | M | | 550.4 | 51.8% | 547.1 | 565.6 | 17.1% | 8.8% |
| | H | | 534.0 | 49.5% | 479.8 | 527.5 | 11.3% | 1.2% |
| S | 50 | L | 799.7 | 74.1% | 738.3 | 834.0 | 8.3% | -4.1% |
| | M | | 781.0 | 72.4% | 718.5 | 794.7 | 8.7% | -1.7% |
| | H | | 751.0 | 69.6% | 704.9 | 760.4 | 6.5% | -1.2% |
| S | 75 | L | 934.4 | 86.6% | 848.7 | 1011.4 | 10.1% | -7.7% |
| | M | | 904.4 | 84.0% | 831.2 | 951.1 | 5.8% | -4.9% |
| | H | | 885.4 | 82.1% | 839.3 | 913.5 | 5.5% | -3.1% |
| M | 25 | L | 825.8 | 76.5% | 785.6 | 842.9 | 5.1% | -2.0% |
| | M | | 800.3 | 74.2% | 778.2 | 808.6 | 2.9% | -1.0% |
| | H | | 770.7 | 71.4% | 747.3 | 776.2 | 3.1% | -0.7% |
| M | 50 | L | 1054.8 | 97.8% | 1019.2 | 1077.5 | 3.5% | -2.1% |
| | M | | 1035.8 | 96.0% | 1002.8 | 1067.0 | 3.3% | -2.9% |
| | H | | 1012.4 | 93.9% | 974.5 | 1032.0 | 3.0% | -1.7% |
| M | 75 | L | 1074.5 | 99.6% | 1058.3 | 1078.4 | 1.5% | -0.4% |
| | M | | 1072.8 | 99.4% | 1052.1 | 1077.2 | 2.0% | -0.4% |
| | H | | 1069.7 | 99.1% | 1044.4 | 1075.3 | 2.4% | -0.5% |
| L | 25 | L | 1004.1 | 93.1% | 974.4 | 1039.0 | 3.1% | -3.4% |
| | M | | 984.5 | 91.2% | 959.9 | 998.6 | 2.6% | -1.4% |
| | H | | 971.3 | 90.0% | 940.3 | 961.8 | 3.3% | 0.3% |
| L | 50 | L | 1078.3 | 100.0% | 1078.3 | 1078.5 | 0.0% | 0.0% |
| | M | | 1062.3 | 100.1% | 1076.3 | 1076.9 | 0.4% | 0.3% |
| | H | | 1081.4 | 100.2% | 1072.3 | 1075.3 | 0.9% | 0.6% |
| L | 75 | L | 1079.7 | 100.1% | 1078.4 | 1078.4 | 0.1% | 0.1% |
| | M | | 1081.8 | 100.3% | 1077.4 | 1077.5 | 0.4% | 0.4% |
| | H | | 1082.7 | 100.3% | 1075.5 | 1075.6 | 0.7% | 0.7% |
| | 平均 | | 平均 | 平均 | 平均 | 平均 | 平均 | 平均 | 4.6% | -1.6% |

极限S、M和L分别指短、中和长。随机变异性的值L、M和H分别是低、中等和高的缩写。QN-CO在500个实现上平均的总服务需求，对每个实例$i \in \mathcal{I}$报告为QN-CO。列(% E sum d_ij)显示未服务的需求比例。请注意，每个实例$i$的总预期需求报告为E sum d_ij。值%GLQ和%GHQ显示在列GLQ和GHQ中。列%GLQ显示QN-CO与GLQ之间的百分比差距，列%GHQ显示我们的方法相对于GLQ和GHQ的百分比改进。

总体而言，结果表明，QN-CO平均比GLQ优越4.6%，而GHQ比QN-CO优越1.6%。为了便于讨论，结果在表7中按L、Q和 U汇总。比较按每个持续时间限制水平平均的百分比改进，表明持续时间限制对我们的方法与两个基准之间的差距有相当大的影响。

我们观察到，随着持续时间限制变长，方法之间的性能差距变得不那么明显。具体来说，当持续时间限制从短变为长时，%GLQ和%GHQ的绝对平均值分别从9.2%和3.1%下降到1.4%和0.3%。这种差距的减少可以通过观察来解释：当持续时间限制增加时，它变得不那么具有约束力，所有方法都能够服务几乎所有需求。这种逻辑也得到了表6第五列（% E sum d_ij）中报告结果的支持。QN-CO方法服务了几乎所有需求，即90.0%，除了持续时间限制为短（L = 25）且预期需求限制为中或长的实例。我们现在评估车辆容量的影响。表7显示，当车辆容量减少时，平均%GHQ下降，而QN-CO与GLQ之间的差距扩大。由于较小的车辆容量意味着更多的补货操作，此结果可以解释为QN-CO成功处理预防性补货操作的迹象。

关于随机变异性的影响，表7显示，随着U从低增加到高，绝对平均差距（%GLQ和%GHQ）总体减少。这种行为可以通过观察GLQ和GHQ之间的差异来解释。图4说明了当容量为50时，QN-CO、GLQ和GHQ的服务需求趋势。在不同列中，限制U指随机变异性的水平。在此图中，不同持续时间限制的结果通过附加到策略名称的标识来区分。例如，QN-CO-S指持续时间限制为短的实例中QN-CO的结果。如图所示，当持续时间限制为低时，U的增加缩小了GLQ和GHQ之间的差距。这一发现表明，随着随机变异性的增加，拥有高质量的初始解变得不那么重要。此图还解释了为什么GLQ和GHQ之间的差距，以及因此 %GLQ和%GHQ，在U上升时不遵循下降趋势（如持续时间限制为短的实例）。持续时间限制为中和长的实例中服务的需求量非常接近总预期需求（即1079），使得策略性能受到限制。因此，GLQ和GHQ之间的差距不能遵循与持续时间限制为短的实例相同的趋势。相比之下，当持续时间限制为短的实例中U从低增加到高时，需求量下降10.0%（分别对应小、中、大Q的595.9、834.0和1011.4降至527.5、760.4和913.5），而我们的QN-CO性能仅下降6.4%（分别对应小、中、大Q的580.6、799.7和934.0降至540.1、751.0和885.4）。可以推断，我们的方法在处理随机变异性方面相对优于GHQ。

最后一点涉及计算时间。鉴于GLQ从一组随机路线开始，初始化时间可忽略不计。相反，GHQ需要计算高质量的初始



| 平均改进 | L | | | Q | | | U | | | 总计 |
|---|---|---|---|---|---|---|---|---|---|---|
| | S | M | L | 25 | 50 | 75 | L | M | H | |
| %NQLQ | 9.2% | 3.2% | 1.4% | 6.3% | 4.0% | 3.3% | 4.5% | 4.9% | 4.3% | 4.6% |
| %GHQ | -3.1% | -1.4% | -0.3% | -1.3% | -1.5% | -1.9% | -2.5% | -1.7% | -0.5% | -1.6% |

| 平均改进 | L | | | U | | | 总计 |
|---|---|---|---|---|---|---|---|
| | S | M | L | L | M | H | |
| %QN-CO | -4.6% | -2.2% | -0.1% | -2.3% | -2.5% | -2.0% | -2.3% |
| %GLQ | 2.9% | 1.6% | 0.3% | 1.5% | 1.4% | 1.9% | 1.6% |
| %GHQ | -6.8% | -4.4% | 0.2% | -4.3% | -3.9% | -2.8% | -3.7% |

| 平均改进 | L | | | U | | | 总计 |
|---|---|---|---|---|---|---|---|
| | S | M | L | L | M | H | |
| %QN-CO | -2.2% | 0.0% | 0.0% | -1.2% | -0.9% | -0.3% | -0.7% |
| %GLQ | 5.4% | 9.9% | 0.4% | 2.7% | 3.3% | 3.8% | 3.2% |
| %GHQ | -4.5% | -2.3% | 0.3% | -2.2% | -2.2% | -1.1% | -2.2% |

| 平均改进 | L | | | U | | | 总计 |
|---|---|---|---|---|---|---|---|
| | S | M | L | L | M | H | |
| %QN-CO | -4.3% | -1.9% | -0.2% | -2.7% | -2.2% | -1.4% | -2.1% |
| %GLQ | 3.2% | 1.9% | 0.2% | 1.0% | 1.8% | 2.5% | 1.8% |
| %GHQ | -6.6% | -4.2% | 0.1% | -4.7% | -3.6% | -2.3% | -3.5% |

| V_z | 数值 | 概率 | n_z | \bar{n} |
|---|---|---|---|---|
| 非常低 | {0, 1, 2} | {0.5, 0.3, 0.15} | 0.6 | 10 |
| 低 | {0, 1, 2} | {0.3, 0.3, 0.3} | 1.0 | 15 |
| 中等 | {0, 1, 2, 3} | {0.1, 0.4, 0.4, 0.1} | 1.5 | 23 |
| 高 | {2, 3, 4, 5} | {0.1, 0.4, 0.4, 0.1} | 3.5 | 53 |
| 非常高 | {4, 5, 6, 7} | {0.1, 0.4, 0.4, 0.1} | 5.5 | 83 |

为每个实例 \( i \in I \) 规划路线。Goodson et al. (2016) 未报告建立初始路线的计算时间。然而，根据作者与我们分享的结果，我们得出结论：对于包含 75 个客户的实例，获取高质量初始解所需的平均 CPU 时间为 25,466 秒（\(\approx\) 7 小时）。因此，GHQ 可能不适用于客户变化且时间范围较短（少于 7 小时）的情况。在客户实现和当天开始之间，没有足够的计算时间进行 24 至 36 小时的训练，只要实例（包括相关的分布函数和 L、Q、U 等参数）保持不变，即可无需进一步重新训练即可使用。因此，我们大致可以声称，使用我们的方法超过五个（\(\approx \frac{26}{7}\)）运营天在计算上优于 GHQ。总结，我们观察到 QN-CO 和 GLQ 在两者都从随机初始策略和解开始的意义上是类似的。结果表明，QN-CO 方法平均可比 GLQ 优 4.6%。另一方面，QN-CO 与 GHQ 之间的平均差距（需要高质量初始解）为 -1.6%。然而，结果表明，从高质量初始解开始的优势在随机变异性较高的值时变得不那么明显。此外，获取高质量初始解在计算上代价高昂，五天运营后，QN-CO 相对于 GHQ 在计算上具有优势。

## 5.3. 广义 QN-CO

上一节表明，当 QN-CO 在 VRPSD 实例上训练时，它可以与 Goodson et al. (2016) 竞争。然而，有必要为每个实例 \( i \in I \) 训练一个新策略。在此实验中，我们进一步探索 QN-CO 在泛化能力方面的灵活性。具体地，我们研究是否可以训练一个 QN-CO 模型来求解一组 VRPSD 实例 \( I' \)，其中 \( I' \subset I \)。这也有一些实际优势，因为管理者可以应用相同的策略，而不必考虑例如持续时间限制。我们使用第 5.2.1 节中描述的相同实例，但将分析限制在 Q = 50 的实例上（即，\( I = L \times \{50\} \times U \）。我们分三步进行实验。第一步，我们按持续时间限制 L 聚合实例。相应地，我们训练三个策略，每个针对 \( U \in U \)。更具体地说，在按 L 聚合的实例中，持续时间限制遵循均匀分布函数从 L 中选取一个值。同样，在下一步中，我们在随机变异性 U 上推广该方法。在最后一步，我们在持续时间限制 U 上推广。在此设置中，训练一个单一策略来求解所有九个实例。为了与 QN-CO 进行公平比较，我们将正在聚合的组件的值附加到观察表示中。例如，在按持续时间限制聚合时，我们将 L 作为额外组件传入 Eq. (26)，得到 \( o_{n,z} = [F_z(H_z|q_z)]_{z \in I} \)。

| 符号 | 描述 |
|---|---|
| N | 节点集合，N = C_u U {0}，节点 0 表示停车场。 |
| i, j | N 中的节点索引 |
| E | 车辆的行程集合，e \in E，E = {0, 1, ..., E - 1} |
| E | 车辆的行程集合 |
| M | 车辆行程数量的一个大上界 |
| x^v_e | 车辆 v 在行程 e 中服务的节点 i 的需求量 |
| y^v_e | 二进制变量，如果车辆 v 在行程 e 中紧随节点 j 之后访问节点 i，则取 1 |
| z^v_e | 二进制变量，如果车辆 v 在行程 e 中访问客户 i，则取 1 |
| q^v_e | 车辆 e 在行程 e 到达节点 i 时的可用容量 |
| t^v_e | 车辆 v 在行程 e 到达节点 i 的时间 |
| tau^v_e | 车辆 e 为行程 e 离开停车场的时间 |

见附录 B。表 8 报告了广义策略相对于基准的改进百分比，按每个实例特征平均。结果表明，按持续时间限制聚合平均比个别策略（QN-CO）和 GHQ 差 2.3% 和 3.7%，但仍比 GLQ 优 1.6%。还可以看出，当持续时间限制变长时（即从 -4.6% 到 -0.1%），QN-CO_L 与 QN-CO 之间的差距会减小。此外，在较高随机变异性下，聚合效果相对更好。

表 9 报告了第二步（QN-CO_2）的结果，其中实例按随机变异性聚合。详细结果载于附录 B 中的表 B.15。与之前的分析类似，我们将结果与个别（QN-CO）和基准（GLQ 和 GHQ）策略进行比较。结果表明，我们的方法可以处理更广泛的实例，代价是平均比个别策略差 0.7%。有趣的是，可以看到广义 QN-CO 在中等和长持续时间限制的实例中表现与个别策略一样好。尽管广义模型与 GHQ 之间存在 -2.2% 的差距，但它仍然显著优于 GLQ（3.2%）。

最后，表 10 报告了在所有九个实例上训练的单一策略（QN-CO_All）的性能。详细结果载于附录 B 中的表 B.16。与表 8 和 9 类似，我们将结果与个别（QN-CO）和基准（GLQ 和 GHQ）策略进行比较。结果表明，QN-CO_All 能够求解 L 和 U 值变化的一组实例，代价是性能质量下降 2.1%。将这些结果与表 8 和 9 中获得的结果相对比，我们可以推断，大部分性能下降来自于对时间限制维度 L 的推广。此实验还表明，如果经过适当训练，所提算法可以适应处理具有不同特征的问题，例如不同的持续时间限制。

![](img/6b552148bee7dd4ab298cef20440a103_15_0.png)

## 5.4. 管理洞察

我们为 VRP-VCSD 提出了两个模型，即 MDP-C 和 MDP-CO。对于 MDP-C，我们尝试了 RP、GP、HP 和 QN-C 等解决方法，而对于 MDP-CO，我们尝试了 QN-CO。从建模角度来看，MDP-CO 是两个模型中更复杂的一个，因为它需要定义和实现观察函数。然而，该模型允许使用 QN-CO，它能获得最高质量的结果。如果决策者愿意用方法简化来换取解决方案质量，那么我们建议将 MDP-C 与 HP 一起使用。值得注意的是，HP 方法能够达到与 QN-CO 相当的结果，高出 4.9%。更一般地，所提 QN-CO 方法在每个密度和车辆容量水平上都优于所有基准。然而，它需要训练 Q 网络，这几乎耗时 36 小时。相比之下，HP 不需要任何训练时间，因此可能对现实应用的初步测试具有吸引力。我们相信，QN-CO 实现的收益证明了这段训练时间的合理性，因为现实的 VRP-VCSD 应用将每天求解。

# 6. 结论

受国内捐赠收集服务中出现的配送规划问题的启发，我们引入了 VRP-VCSD。在此问题中，客户位置和需求是随机的，一支载重车辆车队必须在指定时间限制内完成服务。目标是最大化总服务需求。我们为该问题提出了一种新的 MDP 表述，首先遵循传统的 MDP 表述，而第二个表述（记为 MDP-C）强制执行连续动作选择策略，即仅在每个决策时期为单个车辆做出决策。MDP-C 表述使我们能够减少动作空间的维度，从而得到更易处理的表述。在第三个表述（记为 MDP-CO）中，我们提出了一种观察函数，用一个较小的固定大小向量替代可变大小的状态向量，表示必须为其做出决策的车辆的观察。特别是，所提观察函数定义为通过已访问客户的堆排序排列得到的随机客户向量。更具体地说，这种方法在地理上对随机客户集进行分区，并将其编码为固定大小向量。然后，我们通过 Q 学习算法求解了由此产生的问题。为此，我们开发了一个两层人工神经网络来近似状态-动作 Q 函数。计算结果表明，我们的方法显著优于五个基准策略（APP、QN-C、RP、GP 和 HP）。尽管 APP 提供了比其他基准更好的边界，但它只能处理最多 15 个客户的实例。与在 MDP-C 表述上实现 Q 学习算法的 QN-C 相比，当问题规模增大时，我们的方法优于它。

我们的结果表明，尽管该方法以相当大的优势优于 HP，但 HP 基准提供了一种性能相当好的简单方法。这可能对重视实现简单性而非解决方案质量的从业者具有吸引力。值得注意的是，HP 的强性能表明，在观察函数中将目标客户作为状态特征高效地捕获了相关状态信息。此外，我们在 VRPSD 上评估了 QN-CO，这是一个特定的


## 表 B.13 QN-CO 与 APP、QN-C、QN、RP、GP 和 HP 在小型实例上的扩展结果对比

| Ψr | Q | n | ΣT | ΣQN-CO | ΣQN-C | QN-RP | QN-GP | APP | QN-C | RP | GP | HP | %APP | %QN-CO | %RP | %GP | %HP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 极低 | 12 | 125.0 | 74.6 | 59.7% | 66.7% | - | 58.4 | 53.3 | 55.5 | 52.8 | - | 27.7% | 40.0% | 34.3% | 41.3% |
| | 8 | 85.0 | 81.1 | 95.4% | 0.0% | 75.4 | 67.0 | 58.3 | 56.6 | 59.0 | 7.6% | 21.1% | 39.0% | 43.2% | 37.4% |
| | 9 | 100.0 | 70.8 | 62.4% | 0.0% | 62.4 | 60.2 | 54.1 | 54.6 | 51.8 | 0.0% | 21.0% | 39.0% | 43.2% | 40.0% |
| | 11 | 115.0 | 75.0 | 65.2% | 0.0% | 76.6 | 90.1 | 51.2 | 52.2 | 51.0 | -2.1% | 24.7% | 46.6% | 43.5% | 47.0% |
| | 10 | 90.0 | 65.5 | 72.7% | 0.0% | 61.0 | 58.6 | 49.1 | 56.0 | 53.8 | 7.3% | 11.7% | 33.4% | 16.9% | 21.7% |
| | 11 | 95.0 | 52.8 | 55.5% | 0.0% | 53.0 | 47.0 | 39.5 | 44.8 | 45.4 | -0.4% | 12.2% | 33.7% | 17.8% | 16.2% |
| | 12 | 125.0 | 58.7 | 65.4% | 38.9% | - | 60.3 | 59.5 | 69.2 | 75.2 | - | 28.1% | 37.0% | 18.1% | 13.0% |
| | 9 | 115.0 | 51.7 | 62.2% | 40.0% | 55.8 | 54.4 | 54.5 | 61.4 | 72.5 | 4.1% | 6.8% | 30.6% | 10.0% | 10.0% |
| | 10 | 115.0 | 74.0 | 64.4% | 0.0% | 73.5 | 59.8 | 61.4 | 60.2 | 58.4 | 0.7% | 23.8% | 20.5% | 22.9% | 26.8% |
| | 12 | 105.0 | 64.9 | 61.8% | 24.0% | - | 42.9 | 48.3 | 52.7 | 53.4 | - | 51.2% | 34.3% | 23.1% | 21.5% |
| | | | | | 平均值 | | | | | | 2.6% | 22.7% | 33.8% | 26.0% | 26.3% |
| 低 | 12 | 125.0 | 102.4 | 81.9% | 0.0% | 101.3 | 89.0 | 66.1 | 96.1 | 97.1 | 1.1% | 17.7% | 55.0% | 6.5% | 5.5% |
| | 8 | 85.0 | 84.8 | 99.8% | 0.0% | 77.6 | 74.9 | 69.7 | 81.5 | 83.5 | 9.3% | 13.2% | 21.8% | 4.1% | 1.6% |
| | 9 | 100.0 | 84.0 | 85.5% | 0.0% | 85.0 | 73.4 | 61.1 | 62.3 | 65.7 | 0.0% | 13.6% | 37.8% | 9.0% | 9.0% |
| | 11 | 115.0 | 89.9 | 78.2% | 0.0% | 89.0 | 79.1 | 61.1 | 64.1 | 64.5 | 1.1% | 13.7% | 47.1% | 40.2% | 39.4% |
| | 10 | 90.0 | 85.8 | 95.3% | 0.0% | 83.8 | 79.4 | 55.6 | 83.8 | 82.2 | 2.3% | 8.1% | 54.4% | 2.3% | 4.3% |
| | 11 | 95.0 | 65.3 | 68.8% | 0.0% | 65.3 | 54.6 | 46.6 | 59.7 | 61.5 | 0.0% | 19.6% | 40.3% | 9.4% | 6.2% |
| | 10 | 115.0 | 70.9 | 78.8% | 0.0% | 70.4 | 87.9 | 50.5 | 64.6 | 71.4 | 0.0% | 20.0% | 40.0% | 0.0% | 0.0% |
| | 12 | 95.0 | 74.5 | 78.5% | 0.0% | 74.5 | 60.4 | 50.5 | 74.5 | 74.5 | 0.0% | 23.4% | 47.6% | 0.0% | 0% |
| | 9 | 115.0 | 90.3 | 78.5% | 0.0% | 89.7 | 75.6 | 71.9 | 80.4 | 79.4 | 0.7% | 19.45% | 25.6% | 12.4% | 13.8% |
| | 12 | 105.0 | 85.8 | 81.7% | 0.0% | 88.5 | 69.5 | 56.0 | 88.5 | 86.0 | -3.0% | 23.51% | 53.3% | -3.0% | -0.3% |
| | | | | | 平均值 | | | | | | 1.2% | 19.7% | 44.3% | 15.7% | 14.4% |
| | 14 | 145.0 | 105.7 | 72.9% | 26.1% | - | 65.6 | 67.5 | 87.7 | 91.4 | - | 61.1% | 56.5% | 20.5% | 15.7% |
| | 14 | 125.0 | 81.5 | 65.2% | 38.9% | - | 53.4 | 53.4 | 72.5 | 69.7 | - | 52.5% | 52.7% | 12.4% | 16.9% |
| | 15 | 150.0 | 106.0 | 69.2% | 0.0% | - | 90.1 | 61.0 | 101.1 | 101.0 | - | 32.9% | 59.3% | 12.4% | 10.0% |
| | 15 | 150.0 | 98.4 | 65.6% | 42.9% | - | 58.8 | 61.0 | 87.7 | 89.2 | - | 67.2% | 61.2% | 12.2% | 10.3% |
| | 10 | 100.0 | 82.7 | 82.7% | 0.0% | 80.8 | 55.5 | 52.7 | 66.4 | 72.7 | 2.3% | 49.1% | 56.9% | 24.5% | 13.7% |
| | 17 | 180.0 | 92.8 | 51.5% | 50.0% | - | 64.2 | 53.4 | 90.4 | 91.2 | - | 44.5% | 73.6% | 2.7% | 1.7% |
| | 18 | 180.0 | 101.2 | 52.2% | 0.0% | - | 90.6 | 71.4 | 91.7 | 92.1 | - | 39.4% | 64.3% | 2.8% | 0.0% |
| | 18 | 175.0 | 101.3 | 57.9% | 59.1% | - | 79.1 | 61.6 | 87.9 | 87.4 | - | 28.1% | 64.5% | 15.3% | 16.0% |
| | 14 | 115.0 | 95.7 | 83.2% | 9.5% | - | 70.0 | 60.0 | 86.0 | 87.9 | - | 36.7% | 59.6% | 11.3% | 8.9% |
| | 12 | 140.0 | 113.2 | 80.9% | 12.0% | - | 84.5 | 76.5 | 99.0 | 103.5 | - | 34.0% | 48.0% | 14.3% | 9.4% |
| | | | | | 平均值 | | | | | | 2.3% | 49.5% | 56.9% | 24.5% | 13.7% |
| 低 | 14 | 145.0 | 125.2 | 91.2% | 7.4% | - | 84.7 | 82.6 | 105.6 | 103.9 | - | 56.1% | 60.2% | 27.7% | 27.3% |
| | 14 | 125.0 | 103.6 | 81.2% | 11% | - | 93.8 | 65.9 | 99.5 | 111.2 | - | 31.0% | 50.0% | 25.0% | 25.0% |
| | 14 | 165.0 | 139.8 | 84.7% | 10.0% | - | 104.7 | 88.1 | 111.6 | 111.4 | - | 33.5% | 58.6% | 25.3% | 25.5% |
| | 15 | 150.0 | 122.9 | 81.9% | 20.0% | - | 98.5 | 74.8 | 101.2 | 102.3 | - | 24.8% | 64.3% | 21.4% | 20.1% |
| | 10 | 100.0 | 96.2 | 96.2% | 0.0% | 84.4 | 90.9 | 69.2 | 85.9 | 89.3 | 13.9% | 5.8% | 39.1% | 12.0% | 7.7% |
| | 17 | 180.0 | 126.6 | 70.3% | 40.0% | - | 91.1 | 89.2 | 120.1 | 119.2 | - | 26.4% | 64.4% | 12.0% | 9.0% |
| | 18 | 180.0 | 141.5 | 78.6% | 24.1% | - | 114.5 | 86.1 | 120.3 | 117.7 | - | 23.6% | 64.4% | 17.6% | 20.2% |
| | 18 | 175.0 | 119.4 | 68.3% | 25.0% | - | 93.5 | 77.7 | 112.6 | 116.9 | - | 27.8% | 53.8% | 6.1% | 2.2% |
| | 14 | 115.0 | 110.2 | 95.8% | 0.0% | 111.0 | 84.9 | 73.0 | 97.0 | 98.8 | -0.7% | 29.8% | 51.1% | 13.6% | 11.6% |
| | 12 | 140.0 | 136.2 | 97.3% | 0.0% | 115.1 | 118.9 | 93.7 | 105.4 | 108.3 | 18.3% | 14.5% | 45.4% | 29.2% | 25.8% |
| | | | | | 平均值 | | | | | | 10.5% | 16.7% | 45.2% | 18.2% | 15.0% |
| | | | | | 总平均值 | | | | | | 3.0% | 22.0% | 41.5% | 19.9% | 18.4% |

## 表 B.14 QN-CO 的扩展结果。

| L | U | QN-CO | QN-CO | QLO | GHQ | %QN-CO | %QLO | %GHQ |
|---|---|---|---|---|---|---|---|---|
| S | L | 765.6 | 799.7 | 758.3 | 834.0 | -4.23% | -2.71% | -8.19% |
| | M | 767.7 | 781.0 | 718.5 | 794.7 | -5.62% | 2.60% | -7.24% |
| | H | 722.4 | 751.0 | 704.9 | 760.4 | -3.81% | 2.48% | -5.00% |
| M | L | 1027.0 | 1054.8 | 1019.2 | 1077.5 | -2.63% | 0.77% | -4.69% |
| | M | 1017.7 | 1035.8 | 1002.8 | 1067.0 | -1.75% | 1.49% | -4.62% |
| | H | 1002.8 | 1023.8 | 977.1 | 1043.6 | -2.06% | 2.63% | -3.91% |
| L | L | 1079.0 | 1078.7 | 1078.3 | 1078.3 | 0.02% | 0.06% | 0.06% |
| | M | 1079.2 | 1080.3 | 1076.3 | 1076.9 | -0.10% | 0.03% | 0.03% |
| | H | 1079.8 | 1081.4 | 1072.3 | 1075.3 | -0.15% | 0.70% | 0.42% |
| | | | | | 平均值 | -2.3% | 1.6% | -3.7% |

VRP-VCSD 的情况，并表明我们的方法可以与针对该问题的最先进的专用解决方案竞争。作为对我们框架能力的进一步研究，我们测试了诸如需求随机变异性等组件。最后，如附录 C 所示，获得的策略和值函数可以轻松用作在线滚动方法中的基础策略和奖励-到-终估计器。

| L | U | QN-CO | QN-CO | GLQ | GHQ | %QN-CO | %GLQ | %GHQ |
|---|---|---|---|---|---|---|---|---|
| S | L | 773.5 | 799.7 | 738.3 | 834.0 | -3.3% | 4.8% | -7.2% |
| S | M | 760.2 | 781.0 | 718.5 | 794.7 | -2.7% | 5.8% | -4.3% |
| S | H | 745.3 | 751.0 | 704.9 | 760.4 | -0.8% | 5.7% | -2.0% |
| M | L | 1051.7 | 1054.8 | 1019.2 | 1077.5 | -0.3% | 3.2% | -2.4% |
| M | M | 1038.6 | 1035.8 | 1002.8 | 1067.0 | 0.3% | 3.6% | -2.7% |
| M | H | 1011.6 | 1014.8 | 977.4 | 1044.6 | -0.3% | 3.6% | -2.8% |
| L | L | 1075.7 | 1078.7 | 1078.3 | 1078.3 | 0.0% | 0.0% | 0.0% |
| L | M | 1080.3 | 1080.3 | 1076.3 | 1076.9 | 0.0% | 0.4% | 0.3% |
| L | H | 1080.3 | 1081.4 | 1072.3 | 1075.3 | -0.1% | 0.7% | 0.5% |
| | | 平均值 | | | | -0.7% | 3.2% | -2.2% |

| L | U | QN-CO_all | QN-CO | GLQ | GHQ | %QN-CO | %GLQ | %GHQ |
|---|---|---|---|---|---|---|---|---|
| S | L | 755.9 | 799.7 | 738.3 | 834.0 | -5.5% | 2.4% | -9.4% |
| S | M | 743.0 | 781.0 | 718.5 | 794.7 | -4.9% | 3.4% | -6.5% |
| S | H | 731.6 | 751.0 | 704.9 | 760.4 | -2.6% | 3.8% | -3.8% |
| M | L | 1026.5 | 1054.8 | 1019.2 | 1077.5 | -2.7% | 0.7% | -4.7% |
| M | M | 1012.2 | 1035.8 | 1002.8 | 1067.0 | -2.3% | 1.4% | -4.5% |
| M | H | 1009.3 | 1014.8 | 977.4 | 1043.6 | -1.4% | 3.3% | -3.3% |
| L | L | 1078.1 | 1078.7 | 1078.3 | 1078.3 | -0.1% | 0.0% | 0.0% |
| L | M | 1078.7 | 1080.3 | 1076.3 | 1076.9 | -0.1% | 0.5% | 0.2% |
| L | H | 1077.9 | 1081.4 | 1072.3 | 1075.3 | -0.3% | 0.5% | 0.2% |
| | | 平均值 | | | | -2.1% | 1.8% | -3.5% |

由于 QN-CO 能够高效处理具有随机客户集的问题，因此有必要探讨如何将其扩展以应对动态版本的 VRP，其中客户在执行期间动态出现。我们的方法目前一次只为每个客户分配一辆车辆。然而，未来的研究可以探讨同时为客户分配多辆车辆的附加价值。这可以基于车辆的剩余容量和客户需求来完成。此外，值得研究所提方法在现实世界实例上的有效性。

# CRediT 作者贡献声明

**Mohsen Daspak:** 概念化, 方法学, 正式分析, 调查, 写作 – 原始草稿. **Fausto Errico:** 正式分析, 方法学, 写作 – 审阅与编辑. **Ola Jabali:** 正式分析, 方法学, 验证, 写作 – 审阅与编辑.

# 数据可用性

数据将应要求提供。

# 致谢

作者感谢加拿大自然科学与工程研究委员会（NSERC）通过 CRSNG RGPIN 2015-06289 和 CRSNG RGPIN 2022-03916 资助提供的支持。

# 附录 A. 实验设置

## A.1. 实例生成

本节详细介绍了我们实验中用于生成 VRP-VCSD 和 VRPSD 实例的方法。

### A.1.1. VRP-VCSD 实例

我们考虑一个尺寸为 100 x 100 的方形服务区 A，其中心设有一个配送中心（l0 = (50, 50)）。客户理论上可以位于服务区内的任何位置。然而，在实际应用中，服务区的某些区域永远不会产生请求，例如非住宅区。因此，对于划分为一组 5 x 5 方形区域 Z 的给定服务区，我们随机选择一个活跃区域子集 Z，客户必须位于这些区域中。在我们的实验中，我们考虑 25 个区域中的 15 个活跃区域（即 60% 的区域），参见图 A.5。活跃区域以绿色着色。

为了生成客户位置和需求，我们假设活跃区域是同质的，即客户密度 Pn 和分布 Pn、Pn、Pn 不依赖于特定区域。客户密度 Pn 指定了每个活跃区域请求数量 n 的概率分布。我们考虑五个可能的客户密度 D 级别（极低、低、中等、高、极高）。表 A.1 列出了每个客户密度级别的 n 分布函数。此外，该表还提供了对应给定分布函数的每个区域的预期客户数量 n。对于给定的 Pn，总预期客户数量 n 计算为 n = E[sum n] = |Z| * n，如表 A.1 最后一列所示，对应于每个 n 级别。一旦根据分布 Pn 采样 n，对于 Z 中的每个区域 z，客户位置将按照分布 Pn 生成，在此情况下，我们假设 Pn 是区域 z 内 (x,y) 坐标上的均匀分布函数。上述过程允许我们采样初始客户集合 C0。

给定客户集合 C C C0，预期需求 d 和实际需求 d 分别根据分布 Pn 和 Pn 采样。这些数据集是根据 Gendreau et al. (1995) 提出的方法选择的。特别是，Pn 是值 [5, 10, 15] 上的离散均匀分布。一旦采样了值 d，实际需求将遵循分布 Pn，即值 [d-5, ..., d, ..., d+5] 上的离散均匀分布。为了避免 d = 5 时的无需求情况，我们使用值 [d-4, ..., d, ..., d+4] 上的离散均匀分布函数。

我们将车辆数量 m 和时间限制 L 唯一确定为分布 Pn 的函数，通过将它们链接起来


填充率的概念。填充率 \( f = \frac{\mathbb{E}[\sum_{c \in C} d_c]}{mQ} \) 表示所有车辆无需补货即可服务的所有需求所占的比例。在上述方程中，\(\mathbb{E}[\sum_{c \in C} d_c]\) 是预期总需求，可以近似为 \(\bar{n}_c \cdot |C| \cdot \bar{d}\)，其中 \(\bar{d}\) 是客户的平均预期需求。由于分布函数 \(\Psi_j^s\) 以 \(\frac{1}{3}\) 的概率均匀地将 5、10 或 15 的预期需求分配给客户，客户的平均需求（\(\bar{d}\)）在所有实例中都将等于 \(10(\frac{5+10+15}{3})\)。通过将填充率和车辆容量分别固定为 10 和 75，每个客户密度水平 \(\Psi_n^s\) 的车辆数量随后可以通过确定性填充率获得

\( m = \lceil \frac{\mathbb{E}[\sum_{c \in C} d_c]}{f \cdot Q} \rceil = \lceil \frac{\bar{n}_c \cdot |C| \cdot \bar{d}}{f \cdot Q} \rceil = \lceil \bar{n}_c \cdot 15 \cdot 10 \rceil = \lceil 2 \cdot \bar{n}_c \rceil \)。(A.1)

这样一来，每个客户密度类别所需的车辆数量分别为 2、3、7 和 11。请注意，根据表达式 \(\mathbb{E}[\sum_{c \in C} d_c]\)，每个实例的预期总需求将分别为 100、150、230、330 和 830，对应于极低、低、中等、高和极高客户需求。

为了确定具有客户密度 \(\Psi_n^s\) 及其关联 \(m\) 的给定实例中每个实例的持续时间，我们使用通过 GP（如第 5.1.2 节所述）求解该实例 250,000 个实现所获得的车辆平均行驶时间。在此过程中，我们假设 \(L = \infty\)。\(Q = 75\)，且实现是从分布 \(\Psi_n^s, \Psi_n^d, \Psi_n^j\) 中随机采样的。为了使持续时间限制具有约束性，我们将持续时间限制设为所有车辆平均行驶时间乘以 0.75。极低、低、中等、高和极高客户密度的结果持续时间限制分别为 143.71、201.38、221.47、195.54 和 187.29。为了完成实例生成的描述，我们需要确定 \(Q\) 的值。根据 Eq. (A.1)，车辆数量 \(n\) 的确定方式是当 \(Q = 75\) 时，车辆可以服务所有客户的总预期需求。因此，存在一个给定的持续时间限制，而使用较小的容量（< 75）可能会增加补货操作的频率，从而在有限时间内服务更少的客户；考虑到较大的车辆容量（> 75）未必会影响车辆性能。因此，在此实验中，我们考虑三个可能的 \(Q\) 值：\(Q = \{25, 50, 75\}\)。

总之，实例集 \(I\) 是通过变化客户密度分布函数 \(\Psi_n^s \in D = \{Very Low, Low, Moderate, High, Very High\}\) 和车辆容量 \(Q \in Q = \{25, 50, 75\}\) 得到的，共生成 15 个不同的实例。固定客户密度分布也唯一确定了车辆数量 \(n\) 和时间限制 \(L\)。其余实例参数通过从分布 \(\Psi_n^s, \Psi_n^d, \Psi_n^j\) 中采样确定，并在整个实验中保持固定。换句话说，本实验中的所有实例均由对 \((\Psi_n, Q)\) 完全标识。最后，实例 \(i\) 的实现 \(\gamma\) 是通过从分布 \(\Psi_n^s, \Psi_n^d, \Psi_n^j\) 中采样获得的。

### A.1.2. VRPSD 实例

Goodson et al. (2013) 使用了 Solomon (1987) 的 R101 和 C101 实例，并取前 \(n\) 个客户生成集合 \(C_0\)，其中 \(n = 25, 50, 75\) 和 100。关于预期需求，作者使用 Solomon 实例提供的确定性需求来确定车辆数量和持续时间限制 \(L\)。使用车辆容量 100 的经典 VRP 启发式解法得到的解。得到的路由数量确定了 \(m\)，而一组三个时间限制是通过将最长路由长度分别乘以 0.75、1.25 和 1.75 得到的，从而得到 \(C = \{Short, Medium, Long\}\)。考虑的持续时间限制短、中、长分别为 103.15、171.75 和 240.45。他们还改变了车辆容量 \(Q\)，使其取值于 \(Q = \{25, 50, 75\}\)。关于客户需求的分布函数，他们使用实例标识符 \(U\) 来表征 \(\Psi_j\)，表示需求的随机变异性。随机变异性 U 可能取值于 \(\mathcal{U}' = \{Low, Moderate, High\}\)。具体来说，\(\Psi_j\) 对于 Low 采用分布函数 \(\{1/2, d, 3d/2\}\) 及概率 \(\{0.05, 0.15, 0.9, 0.05\}\)，对于 Moderate 采用 \(\{0, d/2, d, 3d/2, 2d\}\) 及概率 \(\{0.05, 0.15, 0.6, 0.15, 0.05\}\)，对于 High 随机变异性则采用 \(\{0, d/2, d, 3d/2, 2d\}\) 及均匀概率。详情请参阅 Goodson et al. (2013)。因此，每个集合 \(C_0\) 中包含 \(n = 216\) 个实例的客户数量由八组不同的客户组成（即，客户数量 {25, 50, 75, 100} 的四个字段 × 两类实例 {R101, C101}）。具体来说，对于具有相同位置和预期需求的每组客户，他们对 27 个不同的实例进行了测试。

## A.2. 超参数和计算设施

算法 2 中的超参数已设置如下。我们考虑一个包含 32 个经验（\(|\mathcal{B}| = 32\)）的小批量，从大小为 50000 的重放记忆中均匀采样，其中 \(\beta_p = 0.05\)。我们还每 1000 次试验替换一次目标网络（\(\beta_q = 1000\)）。对于所有实验，我们将折扣因子 \(\gamma\) 设置为 0.999（Kallman et al., 2022）。与最大试验次数（\(Trials\_MAX\)）、学习率衰减因子（\(\alpha\)）和探索因子（\(\epsilon\)）相关的超参数将在后续每个实验中指定。在 Q-C (c) 实验中，我们设置 \(Trials\_MAX = 10000\) 和 \(\alpha = 0.001\)，并实现了 \(n = 1.2 \cdot \bar{n}\)，其中 \(\bar{n}\) 是该实例的预期客户总数。所有程序均已用 python 实现，并在 3.6 GHz Intel Xeon 处理器和 64 GB RAM 上执行（未使用 GPU）。

## A.3. 确定性公式

在本节中，我们为 VRP-VCSD 的确定性版本提出了一种数学公式。与客户和需求均为随机的 QN-CO 不同，该公式假设客户集是已知的，实际需求等于预期值。表 A.1 列出了确定性公式的符号。为了为车辆可能的行程次数（\(E\)）提供上界，我们提出了一种启发式算法，如算法 3 所示。该算法计算车辆在最坏情况下的总行程次数，即每次行程按客户到配送中心的距离从近到远访问一次客户。该策略会导致最高的行程次数。

```
Algorithm 3: Compute an upper bound for the number of trips of a vehicle E
C is the set of customers in C$_0$ ordered such that $x_{i_0} \le x_{i_1}, \forall i < j$;
\( E \leftarrow 0, i \leftarrow 0, l \leftarrow 0 \);
while \( l \le L \) do
    if \( i + t_{i_0} + t_{i_0} > L \) then
        return \( E \);
    else
        \( l \leftarrow l + t_{i_0} + t_{i_0} \);
        \( E \leftarrow E + 1 \);
        if \( d_i \ge Q \) then
            \( d_i \leftarrow d_i - Q \);
        else
            \( i \leftarrow i + 1 \);
```

\(\max \sum_{i \in N} \sum_{c \in C} \sum_{e \in E} x_i^{c,e}\) (A.2)

\(\text{s.t. } \sum_{j \in N} y_j^{c,e} \le 1 \quad \forall i \in N, c \in C, e \in E\) (A.3)

\(\sum_{i \in N} y_i^{c,e} \le 1; \quad \forall i \in N, c \in C, e \in E\) (A.4)





$y_{ij}^{tn} = 0; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.5)$
\(\sum_{i \in N} y_{ij}^{tn} \le \sum_{i \in N} y_{ji}^{vn}; \quad \forall v \in V, e \in \mathcal{E} \quad (A.6)\)
\(\sum_{j \in N} y_{ji}^{tn} = \sum_{j \in N} y_{ij}^{vn} = A_i^{vn}; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.7)\)
\(\sum_{i \in N} \sum_{j \in N} y_{ij}^{vn} \le M \left( \sum_{i \in N} \sum_{j \in N} y_{ij}^{vn-1} \right); \quad \forall v \in V, e \in \mathcal{E} \setminus 0 \quad (A.8)\)
\(\sum_{i \in N} x_i^{vn} \le M \left( \sum_{i \in N} x_i^{vn-1} \right); \quad \forall v \in V, e \in \mathcal{E} \setminus 0 \quad (A.9)\)
\(x_i^{vn} \le M A_i^{vn}; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.10)\)
\(x_0^{vn} = 0; \quad \forall v \in V, e \in \mathcal{E} \quad (A.11)\)
\(\sum_{i \in N: i \neq j} x_i^{vn} \le d_j; \quad \forall i \in N \quad (A.12)\)
\(x_i^{vn} \le x_j^{vn}; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.13)\)
\(\sum_{i \in N} x_i^{vn} \le Q; \quad \forall v \in V, e \in \mathcal{E} \quad (A.14)\)
\(q_j^{vn} \le Q + M(1 - y_{ij}^{vn}); \quad \forall j \in N, v \in V, e \in \mathcal{E} \quad (A.15)\)
\(q_j^{vn} \ge Q - M(1 - y_{ij}^{vn}); \quad \forall j \in N, v \in V, e \in \mathcal{E} \quad (A.16)\)
\(q_j^{vn} \le (q_i^{vn} - x_i^{vn}) + M(1 - y_{ij}^{vn}); \quad \forall i, j \in N, v \in V, e \in \mathcal{E} \quad (A.17)\)
\(q_j^{vn} \ge (q_i^{vn} - x_i^{vn}) - M(1 - y_{ij}^{vn}); \quad \forall i, j \in N, v \in V, e \in \mathcal{E} \quad (A.18)\)
\(q_i^{vn} \le M A_i^{vn}; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.19)\)
\(t_e^0 = 0; \quad \forall v \in V \quad (A.20)\)
\(t_e^{vn+1} = t_e^{vn} + \sum_{i \in N} \sum_{j \in N} \tau_{ij} y_{ij}^{vn}; \quad \forall v \in V, e \in \mathcal{E} \setminus 0 \quad (A.21)\)
\(t_j^{vn} \ge t_i^{vn} + t_{ij} - M(1 - y_{ij}^{vn}); \quad \forall j \in N, v \in V, e \in \mathcal{E} \quad (A.22)\)
\(t_j^{vn} \ge t_i^{vn} + \tau_{ij} - M(1 - y_{ij}^{vn}); \quad \forall i, j \in N \setminus 0, v \in V, e \in \mathcal{E} \quad (A.23)\)
\(t_j^{vn} \le M A_j^{vn}; \quad \forall j \in N, v \in V, e \in \mathcal{E} \quad (A.24)\)
\(t_e^{vn-1} + \sum_{i \in N} \sum_{j \in N} \tau_{ij} y_{ij}^{vn-1} \le L; \quad \forall v \in V \quad (A.25)\)
\(0 \le x_k^{tn}, x_k^{vn} \le Q, 0 \le t_k^{vn}, t_k^{vn} \le L, \quad y_{ij}^{tn}, y_{ij}^{vn} \in \{0, 1\}; \quad \forall i, j \in N, v \in V, e \in \mathcal{E}\)

在此数学公式中，目标函数 (A.2) 最大化服务需求的总量。约束 (A.3)–(A.5) 确保每个客户在每次行程中最多被访问一次。约束 (A.6) 意味着如果车辆在某次行程中不访问任何客户，则不应为该车辆在该次行程中规划跨节点遍历。另一方面，约束 (A.7) 表示如果决定服务某个客户，则应规划访问该客户的路线。约束 (A.8) 和 (A.9) 保证车辆的行程应连续规划。约束 (A.10)–(A.14) 限制

| \(\Psi_{v_n}\) | \(Q\) | RA-QN-CO | QN-CO | %QN-CO |
|---|---|---|---|---|
| 中等 | 25 | 164.3 | 161.3 | 1.9% |
| | 50 | 202.7 | 196.9 | 3.0% |
| | 75 | 217.1 | 211.9 | 2.5% |
| 高 | 25 | 358.3 | 358.2 | 0.0% |
| | 50 | 461.0 | 455.4 | 1.2% |
| | 75 | 515.5 | 501.5 | 2.8% |
| 很高 | 25 | 551.7 | 551.7 | 0.0% |
| | 50 | 708.7 | 701.4 | 1.0% |
| | 75 | 790.3 | 776.7 | 1.8% |
| | | 平均值 | | 1.5% |

| \(\Psi_{v_n}\) | 25 | 50 | 75 | 平均值 |
|---|---|---|---|---|
| 中等 | 1.9% | 3.0% | 2.5% | 2.4% |
| 高 | 0.0% | 1.2% | 1.8% | 1.0% |
| 很高 | 0.0% | 1.0% | 1.8% | 0.9% |
| 平均值 | 0.6% | 1.7% | 2.0% | 1.5% |

车辆在访问客户时可服务的需求量受客户需求和车辆容量限制。约束 (A.15)–(A.19) 为流量平衡约束。最后，约束 (A.20)–(A.25) 跟踪运行时间，并将其限制在给定的持续时间限制内。

# 附录 B. 扩展计算结果

本节提供了表 B.13–B.16 中报告的第一和第三实验的扩展结果。请注意，“平均值”行报告了由 APP 求解至最优的实例的平均值。

# 附录 C. 在线-离线 QN-CO

在之前的实验中，我们研究了将训练好的 Q 网络作为策略的性能。更具体地说，对于给定的为观察-动作对提供 Q 值的 Q 网络，该策略应用具有最大 Q 值的动作。本节研究了将训练好的 Q 网络用作在线 RA 中的剩余奖励近似函数。本节提出的方法与 Emberson et al. (2017) 提出的解决方案方法类似，其中将离线展开值函数嵌入到 RA 中以近似剩余奖励。在附录 C.1 中，详细解释了所提出的 RA。我们使用如第 5.1.1 节所示的实例和训练策略。最后，我们在附录 C.2 中将所提出的在线-离线 QN-CO 与纯离线方法进行了性能比较。

## C.1. 提出的展开算法

展开算法是一种以前向动态规划形式的在线方法，可视为一步策略迭代 (Bertsekas, 2013)。Powell (2011) 表明，如果我们展开已知启发式策略（即所谓的基策略）以近似 go 状态中的策略，则生成的策略将优于基策略。在在线展开算法中，在每个决策时期，系统通过在选择该动作后模拟基策略，转到当前决策时期可用动作的基准。有兴趣的读者可参阅 Bertsekas (2013) 的综述，以详细讨论 RA。

与 Eq. (19) 中定义的类似，我们令 \(V^*(s_k)\) 为从状态 \(s_k\) 开始并遵循基策略 \(\pi\) 所能获得的预期奖励。因此，我们定义展开策略 \(\Pi\) 为：

\(\Pi(s_k) = \arg \max_{x_k \in \mathcal{X}(s_k)} [R(s_k, x_k) + \mathbb{E}_{\omega \in \Omega} [V^\pi(s_{k+1})] .\) (C.1)

## 表 D.19 符号表。

| Category | Notation | Description |
| :--- | :--- | :--- |
| 问题标识符 | v | 车辆集合 |
| | c_t | 客户集合 |
| | t_ij | 地点 i 和 j 之间的旅行时间 |
| | m | 车辆数量 = |V| |
| | m, u_bar, b_bar | 最小、最大和平均客户数量 |
| | Q | 车辆容量 |
| | L | 车辆持续时间限制 |
| | U | 随机变异性 |
| MDP 公式 | l^c_t, d^c_t, h^c_t | 客户 c 的位置、预期需求和可用性 |
| | l^c_t, k | 客户 c 在车辆 v 剩余容量下的位置 |
| | k_t | 决策时期和决策时期 k 的时间 |
| | s_t, o_t | 决策时期 k 的状态和观察 |
| | F_t, H_t, G_t | 目标客户状态、等待聚合和车辆状态 |
| | X^c_{t,k} | 决策时期 k 的活动车辆和等待客户集合 |
| | u^c_{t,k} | 决策时期 k 的活动车辆和活动车辆集合 |
| | h^c_t | 决策时期 k 车辆 v 服务的需求 |
| | X^+_t | 除车辆 v 外的动作集合 |
| | X^c_t(v) | 车辆 v 的可行动作集合 |
| | C^c_t | 正在服务的客户集合 |
| | w_t, w^c_t | 实现的需求和客户 c 的实现需求 |
| | p \in P, C_t | 热图分区和该分区中的客户集合 |
| | C_t | 用于界定 \(\hat{v}\) 的目标客户集合 |
| | \(\hat{v}\) | 用于界定 \(\hat{v}\) 的目标客户集合 |
| | p_c | 对于客户 c 和车辆 c，等于 \(\frac{m \cdot d_c}{\sum_{c' \in C} d_{c'}}\) |
| Q-learning | \delta, \beta, \rho, c, \alpha | Huber 损失、目标替换、训练概率、epsilon 贪婪、学习率的超参数 |
| | \theta, \theta' | 用于预测 Q 值的主网络和目标神经网络 |
| | 4.0 \Phi | 用于训练神经网络的时序差分和损失函数 |
| | B, B | 经验列表和经验样本列表 |
| 实例生成 | Z, Z | 用于生成实例的区域和区域集合 |
| | I, I | 实例和实例集合 |
| | w_c, w^c, w^c | 每个区域中的客户数量、其坐标、其预期需求及其实际需求的分布 |
| | L | 持续时间限制集合 |
| | U | 随机变异性集合 |
| | Q | 车辆容量集合 |

在我们的情况中，基策略由先前实验中 QN-CO 方法训练的 Q 值提供。因此，我们根据 Eq. (C.1) 替换近似值函数 \(V^k(s_{t+k-1})\)。另外，遵循 MDP-CO 公式，我们将 \(s_{t+k-1}A(s_{t+k-1})\) 替换为 \(R(s_{t+k-1})\) 与 \(A(s_{t+k-1})\)。我们重写展开策略 \(\Pi\) 为：

```
\(\Pi(s_{t+k}) = \arg \max_{x_k \in A(s_{t+k})} [R(s_{t+k}, x_k) + E_{w \sim W} [\max_{x' \in A(s_{t+k+1}, p')} Q(s_{t+k+1}, x')]]\) .
```

其中 \(p'\) 表示决策时期 \(k+1\) 的活动车辆。请注意，由于客户集合在操作开始时即已实现，客户需求是上述方程中唯一的不确定性来源。因此，期望函数 \(E[.]\) 是在随机需求实现的有限样本场景集合（\(W\)）上计算的。需要注意的是，根据定义 QN-CO 奖励函数的 Eq. (17)，实际奖励会延迟实现。然而，通过 RA 等在线方法等待接收实际奖励是不可行的。因此，我们不使用如 Eq. (17) 所示的奖励函数，而是定义如下：

```
\(R(s_{t+k}, x_k) = \begin{cases} \bar{d}_c & x_k \text{ is a } c \in C_0 \\ 0 & \text{otherwise,} \end{cases}\)
```

其中 \(\bar{d}_c\) 是客户 \(c\) 的未服务需求，如果其实际需求已实现；否则，它是预期需求。需要注意的是，基于预期需求定义的 Eq. (C.3) 仅用于在 RA 中评估状态-动作对。所提方法在计算结果中的性能是使用实现的需求来衡量的。

RA 在决策时期 \(k\) 通过对每个可能动作 \(x_k \in A(s_{t+k})\) 模拟系统一步，并观察即时奖励 \(R(s_{t+k}, x_k)\) 以及下一个观察 \(o_{s_{t+k+1}}\) 来进行。在下一个观察中，可用动作的最大 Q 值被视为预期未来可获得的近似奖励，记为 \(\bar{J}\)。每个动作的预期剩余奖励是在一组需求实现（\(W\)）上计算的。具有最大 \(\bar{J}\) 的动作将被选为决策时期 \(k\) 中要采取的最佳动作（\(x^*\)）。

鉴于延迟奖励机制，我们在实现中决定对每个动作模拟两个步骤（而不是传统的一步）。因此，实现的 Eq. (C.2) 已修改为：

```
\(\Pi(s_{t+k}) = \arg \max_{x_k \in A(s_{t+k})} E_{w \sim W} [R(s_{t+k}, x_k) + \gamma R(s_{t+k+1}, x^*_{k+1}) + \gamma^2 \max_{x^*_{k+2} \in A(s_{t+k+2}, p'')} Q(s_{t+k+2}, x^*_{k+2})]\) .
```

其中 \(x^*_{k+1}\) 是根据基策略 \(\bar{\pi}\) 在决策时期 \(k+1\) 获得的动作（即，\(x^*_{k+1} = \arg \max_{x \in A(s_{t+k+1}, p')} Q(s_{t+k+1}, x')\)），而 \(p''\) 是决策时期 \(k+2\) 的活动车辆。算法 4 说明了我们针对每个决策时期 \(k\) 提出的 RA，此时活动车辆为 \(\bar{v}\)，全局状态为 \(s_t\)，且 \(W\) 是需求实现的有限集合。

## C.2. 在线-离线 QN-CO 的结果

在第 5.1 节中，我们对每个训练策略进行了 250,000 次实现的测试。然而，由于展开算法需要大量的在线计算，在同一实现集上进行测试在计算上成本高昂。因此，我们对每个实例 \(i \in I\)（其中 \(I = D \times Q\)）在 \(I(i)\) 上测试所提的在线-离线 QN-CO，包含 2,500 次实现（50 次客户实现 \(\times\) 50 次需求实现）。此外，我们只关注 \(D =\) 的较难实例。





## 算法 4：决策时代 k 的拟议滚动算法

```
Initialize: set f' to 0
theta_{k,0} <- O(theta_k)
Construct the action space A(theta_{k,t})
for x_i \in A(theta_{k,t}) do
  Take action x_i and receive the reward r_i = R(theta_{k,t}, x_i)
  for w \in W do
    State transition k to k + 1:
    x_{k+1} <- S^w(x_{k,t}, w)
    theta' <- (v | V theta_i = min_{a \in A} c_{a,i})
    theta_{k+1,t} <- O(theta_{k+1}, theta') and receive
    Transition to next state:
    theta' <- R(theta_{k+1,t}, x_{k+1})
    state transition k + 1 to k + 2:
    x_{k+2} <- S^w(x_{k+1,t}, w)
    theta' <- (v | V theta_i = min_{a \in A} c_{a,i})
    theta_{k+2,t} <- O(theta_{k+2}, theta')
    f <- f + r_i + max_{x_{k+2,t} \in A(theta_{k+2,t})} Q(theta_{k+2,t}, x_{k+2})
  end
  f <- f / |W|
  if f > f' then
    x* <- x_i
    f' <- f
  end
end
return x*
```

[中等、高、极高]。为本实验，我们将滚动算法的样本场景大小（|W|）设置为 50。表 C.17 报告了在线/离线 QC-NO（RA-QC-NO）的结果，并将其与离线策略（QN-CO）的性能进行比较。滚动算法相对于离线 QN-CO 的平均改进见列 %QN-CO。根据结果，所提滚动算法在所有情况下平均比离线版本高出 1.5%。表 C.18 显示了相对于离线 QN-CO 的平均改进，如表 C.18 所示。本表有助于分析客户密度和车辆容量的变化如何影响 %QN-CO。因此，随着客户密度从极高降至中等，差距显著扩大。具体而言，在客户密度为极高的实例中，相对于离线 QN-CO 的平均改进为 0.9%，而在中等密度的实例中，该值为 2.4%。必须注意，如第 5.1 节所讨论，在客户密度较低的实例中，良好路由策略的重要性被放大。这一发现表明，在线/离线方法在路由方面改进了离线策略。此外，关于车辆容量变化的敏感性分析也证实了这一发现。根据表 C.18，当车辆容量从 25 变为 75 时，改进百分比从 0.9% 增加到 1.6% 再到 3.0%。必须注意，随着车辆容量变大，车辆被允许执行更长的路线，这凸显了高效路由策略的必要性。在第 5.1 节中，我们证明了当车辆容量从 25 增加到 75 时，相对于 GP 的平均改进从 11.2% 下降到 7.9%。然而，本实验表明，在线/离线 QN-CO 在一定程度上弥补了这一下降。

在本实验中，中等、高和极高客户密度下每个决策时代的平均计算时间分别为 0.10、0.17 和 0.21 秒。虽然，如预期，随着客户数量增加，计算时间会增长，但在线/离线 QN-CO 即使在最复杂的问题中也能在 0.21 秒内做出决策。因此，所提滚动算法也可以被视为一种高效的在线方法。

# 附录 D. 符号表

参见表 D.19。

# 参考文献

- 211 of Greater Montréal, 2023. 在哪里可以捐赠？URL: https://www.211qc.ca/en/material-assistance-and-housing/used-articles-donation。（访问日期：2023 年 5 月 14 日）。
- Benton, W.C., Rossetti, M.D., 1992. 间歇客户车辆调度问题：制定与启发法。Computers & Operations Research 19 (6), 531-545.
- Bertsimas, D.P., 2013. 离散优化滚动算法：综述。载于：Pardalos, P.M., Du, D.Z., Graham, R.L. (编), 组合优化手册。Springer New York, New York, NY, pp. 2989-2013.
- Bertsimas, D.P., Natarajan, K., Teo, C.-P., 2004. 随机动态规划的概率前瞻策略。Manuf. Serv. Oper. Manag. 6 (3), 206-229.
- Brinkmann, J., Linner, M.W., Mattfeld, D.C., 2019b. 蓝色共享系统的多车辆随机库存路由问题。Bus. Res. 13 (1), 69-92.
- Chen, Y., Qian, Y., Yao, Y., 等, 2019. 动态快递调度系统案例研究。载于：第 18 届自主代理与多代理系统国际会议论文集。pp. 2311-2313.
- Chen, X., Ulmer, M.W., Thomas, B.W., 2022. 基于车辆和无人机的当日送货深度 Q 学习。European J. Oper. Res. 298 (3), 993-952.
- Cordeau, J.F., Laporte, G., 2003. 带时间窗实时车辆路由问题的禁忌搜索算法。OR Spectrum 25 (4), 527-542.
- Erera, A.L., Morales, J.C., Savelsbergh, M., 2010. 带随机需求和持续时间约束的车辆路由问题。Transp. Sci. 44 (4), 474-492.
- Fan, J., Wang, X., Ning, H., 2006. 基于第六届世界智能控制与自动化大会的带时间窗多车辆路由算法。IEEE, pp. 1688-1692.
- Gendreau, M., Laporte, G., Séguin, R., 1995. 带随机需求和客户的车辆路由问题精确算法。Transp. Sci. 29 (2), 143-155.
- Goodson, J.C., Ohlmann, J.W., Thomas, B.W., 2013. 带随机需求和持续时间限制的动态车辆路由滚动策略。Oper. Res. 61 (1), 138-154.
- Goodson, J.C., Thomas, B.W., Ohlmann, J.W., 2016. 基于补货的动态车辆路由问题滚动策略，带随机需求和持续时间限制。Transp. Sci. 50 (2), 501-519.
- Haugland, M.A., 2002. 路径优化对配送效率的影响。Transp. Res. E Logist. Transp. Rev. 38 (1), 53-63.
- Joe, W., Lau, H.C., 2020. 解决带时间窗动态车辆路由问题的深度强化学习方法。载于：国际自动化规划与调度会议论文集。pp. 394-402.
- Kingma, D.P., Ba, J., 2014. Adam：一种随机优化方法。载于：第 3 届学习表征国际会议，ICLR 2015。学习表征国际会议，ICLR, pp. 1-15.
- Kullman, N., Cousineau, M., Goodson, J.C., Mendoza, J.E., 2022. 电动汽车动态叫车服务。Transp. Sci. 56 (3), 775-794.
- Kullman, N., Mendoza, J.E., Cousineau, M., Goodson, J.C., 2019. 带随机需求的车辆路由问题的蚂蚁飞行法。arXiv:1911.05522.
- La Collecte Fondation, 2023. 上门取件。URL: https://fondationcollecte.ca/collecte-a-domicile/。（访问日期：2023 年 5 月 14 日）。
- Li, X., Luo, Y., Yuan, M., 等, 2021a. 学习优化行业级动态车辆路由。IEEE Transactions on Intelligent Transportation Systems 22 (11), 7251-7262.
- Li, J., Ma, Y., Gao, R., 等, 2021b. 求解异构容量车辆路由问题的深度强化学习。IEEE Trans. Cybern. 1-14.
- Li, M., Zhen, L., 2021. 带随机需求的动态容量车辆路由问题的高效滚动算法。载于：2021 年 IEEE 第 1 届人工智能在制造领域国际会议 (AI-Mfg)。New York, NY, USA, pp. 983-994.
- Lin, B., Chabert, B., Nahmias, J., 2021. 带随机需求的电动车辆路由问题的深度强化学习。IEEE Trans. Intell. Transp. Syst. 1-11.
- Louveaux, F.V., Salazar-Gonzalez, J.J., 2018. 带随机需求和预防性返回的车辆路由问题精确方法。Transp. Sci. 52 (6), 1463-1478.
- Mendoza, J.E., Castrog, M., Henderson, S.G., Topaloglu, H., 2010. 救护车重新部署的近似动态规划。INFORMS J. Comput. 22 (2), 266-281.
- Mendoza, J.E., Rousseau, L.M., Villegas, J.G., 2016. 带随机需求和持续时间约束的车辆路由问题混合元启发法。J. Oper. Res. Soc. 67 (5), 539-556.
- Mnih, V., Vakilzadeh, K., Silver, D., Russ, A.A., Vanee, J., 等, 2015. 通过深度强化学习实现人类水平控制。Nature 518 (7540), 529-533.
- Nazari, M., Oroojlooy, A., Takác, M., 等, 2018. 求解车辆路由问题的深度强化学习。载于：神经信息处理系统进展 31。pp. 9839-9849.
- Nazari, M., Storer, R., 2009. 带随机需求的车辆路由问题近似动态规划方法。European J. Oper. Res. 196 (2), 509-515.





Okal, T., Wee-Wong, C., 2018. Movit：一种无模型的动态车队管理方法。收录于：IEEE INFOCOM 2018—IEEE 计算机通信会议。IEEE，第 2708–2716 页。

Oroojlooyjadid, A., Hajinezhad, D., 2019. 合作多智能体深度强化学习综述。arXiv 预印本 arXiv:1908.03963。

Oyola, J., Arntzen, H., Wood, D.K., 2017. 随机车辆路由问题：文献综述，第二部分：解决方法。欧洲运输与物流期刊 6 (4), 349–388。

Oyola, J., Arntzen, H., Woodruff, D.L., 2018. 随机车辆路由问题：文献综述，第一部分：模型。欧洲运输与物流期刊 7 (3), 193–221。

Peng, B., Wang, J., et al., 2020. 基于动态规划的动态车辆路由问题深度强化学习算法。收录于：IJCAI。AAAI，算法与应用。Springer，新加坡，第 636–650 页。

Powell, W.B., 2011. 近似动态规划。收录于：Wiley 概率与统计系列。John Wiley & Sons, Inc.，霍博肯，新泽西州，美国。第 638 页。

Powell, W.B., Topaloglu, H., 2009. 基于连续值函数近似的运输随机规划及多维连续应用的新近似策略迭代算法。控制理论与应用期刊 9, 336–352。

Puterman, M.L., 2005. 马尔可夫决策过程：离散随机动态规划。John Wiley & Sons, Inc.，霍博肯，新泽西州，美国。ISBN 978-0-471-72782-8。第 649 页。

Ritzinger, U., Puchinger, J., Hartl, R.F., 2016. 动态和随机车辆路由问题综述。国际生产研究杂志 54 (1), 215–231。

Secomandi, N., 2001. 随机需求车辆路由问题的滚动策略。运筹学 49 (5), 796–802。

Sofler, N., Ulmer, M.W., Mattfeld, D.C., 2022. 处方分析视角下的随机动态车辆路由问题：综述。欧洲运筹学期刊 298 (3), 801–820。

Solomon, M.M., 1987. 带时间窗约束的车辆路由与调度问题算法。运筹学 35 (2), 254–265。

Ulmer, M.W., 2020. 当日达的动态定价与路由。运输科学 54 (4), 1016–1033。

Ulmer, M.W., Goodson, J.C., Mattfeld, D.C., et al., 2017. 用于带随机请求的动态车辆路由的在线独立近似动态规划。运输科学 51 (1), 3–35。

Ulmer, M.W., Mattfeld, D.C., Köster, F., 2018. 带时间窗的动态车辆路由时间预算。运输科学 52 (1), 20–37。

Vazifeh, M.M., Santi, G., Resta, G., et al., 2018. 基于双重 Q-learning 解决最小车队问题。收录于：AAAI 人工智能会议论文集。第 100–120 页。

Voss, S., Campbell, A.M., Thomas, B.W., 2013. 带时间窗的概率旅行商问题。欧洲运输与物流期刊 2 (1-2), 89–107。

Waters, C.J.D., 1989. 带不确定性和遗漏客户的车辆调度问题。运筹学学会期刊 40, 1099–1108。

Watkins, C.J.C.H., Dayan, P., 1992. Q-learning。机器学习 8 (3-4), 279–292。

