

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

## 附录 D. 符号表

参见表 D.19。

## 参考文献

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

