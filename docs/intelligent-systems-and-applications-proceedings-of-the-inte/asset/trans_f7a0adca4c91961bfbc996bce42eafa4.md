

在锥体选择阶段，APB-GCS 逐次迭代，贪婪地选择覆盖最多未标记传感器的候选锥体。所选锥体对应待部署的实际充电器。对于所选锥体 w，APB-GCS 更新 w 覆盖的每个传感器 s 的充电需求，并在其充电需求 d_s 满足时标记该传感器。需要注意的是，充电需求更新通过 d_i = d_i - ECR(w, s_i, P_tx, G_tx, G_rx, \lambda) 完成，充电需求满足情况通过检查 d_i \le 0 与否来验证。

```
Algorithm: Adaptive Pair Based Greedy Cone Selection (APB-GCS)
Input: SN, ECD, GP, n, p, R, \theta, P_{tx}, G_{tx}, G_{rx}, \lambda
Output: |C^*|
//Below is the candidate cone generation phase to generate candidate cones
Unmark s_i, s_i \in SN; Let cone set C = \emptyset and C' = \emptyset
for each grid point g do
  S = a sphere centered at g with radius R
  if S covers 1 node s_{a_1} then
    Generate \overline{u_1} = g \overline{s_{a_1}} and add Cone(\overline{u_1}) into C
  else if S covers k > 1, sensors s_{a_1}, s_{a_2}, ..., s_{a_k} then
    Generates \overline{u_1} = \frac{g \overline{s_{a_1}}}{\|g \overline{s_{a_1}}\|}, \overline{u_2} = \frac{g \overline{s_{a_2}}}{\|g \overline{s_{a_2}}\|}, ..., \overline{u_k} = \frac{g \overline{s_{a_k}}}{\|g \overline{s_{a_k}}\|}
    //\overline{u_x} is a vector going from g to s_{a_x}, 1 \le k \le n
    for x = 1, 2, ..., k do
      for y = 1, 2, ..., k do
        if ((\theta(\overline{u_x}, \overline{u_y}) < 2\theta) \wedge (x \neq y)) then
          if (|s_{a_x} Cone(\overline{u_x} + \overline{u_y})| \wedge (\gamma \le k))
            \wedge (|Cone(\overline{u_x} + \overline{u_y})| > |Cone(\overline{u_x})|)) then
            \overline{u_x} = \overline{u_x} + \overline{u_y}; \overline{u_y} = \frac{\overline{u_x}}{\|\overline{u_x}\|}; as shown in Fig. 6 (i)
          else Add Cone(\frac{\overline{u_x} + \overline{u_y}}{2}) into C, as shown in Fig. 6 (ii)
        else if ((\theta(\overline{u_x}, \overline{u_y}) = 2\theta) \wedge (x \neq y)) then
          Add Cone(\frac{\overline{u_x} + \overline{u_y}}{2}) into C, as shown in Fig. 6 (ii)
        else if ((\theta(\overline{u_x}, \overline{u_y}) > 2\theta) \wedge (x \neq y)) then
          Add Cone(\overline{u_x}) and Cone(\overline{u_y}) into C, as shown in Fig. 6 (iii)
//Below is the cone selection phase to select some candidate cones
repeat
  Select cone w covering most unmarked sensors in SN
  Move w from C to C'
  for every sensor s, covered by w do
    d_i = d_i - ECR(w, s_i, P_{tx}, G_{tx}, G_{rx}, \lambda)
    if d_i \le 0 then Mark s_i
until all nodes in SN are marked
```

![](img/207b1156b3e1975e9436d1783250becc_2118_0.png)

图 5. 以网格点 g 为中心的单位球面上锥体和向量的投影

(i) $d_{xy} < 2r$   (ii) $d_{xy} = 2r$   (iii) $d_{xy} > 2r$

![](img/207b1156b3e1975e9436d1783250becc_2118_1.png)

图 6. APB-GCS 算法生成候选锥体的三种情况

![](img/207b1156b3e1975e9436d1783250becc_2118_2.png)

```
$$ \overline{u_x} = \frac{g_x - x}{\|g_x - x\|}, \overline{u_y} = \frac{g_y - y}{\|g_y - y\|} $$
$$ \text{Cone}(u_x) = \overline{u_x} $$
$$ \overline{u_x} = \overline{u_x} + \overline{u_y} $$
$$ \overline{u_x} = \frac{\overline{u_x}}{\|\overline{u_x}\|} $$
```

图 7. 通过添加单位向量进行候选锥体调整示意图（浅色为原始锥体，深色为调整后的锥体；短向量为单位向量）

## 4 仿真结果

本节展示了所提 APB-GCS 算法与文献 [3] 中提出的 NB-GCS 算法和 PB-GCS 算法的仿真结果对比。仿真器采用 C++ 语言实现，仿真参数如表 I 所示。传感器随机部署在 20 m × 15 m 的平面上；充电器部署在高度为 2.3 m 的网格点集合上，网格边长为 1.8 m。需要注意的是，每个仿真案例执行了 30 次实验。

### 表 1. 仿真设置

| 项目 | 参数 |
|---|---|
| 传感器节点平面 | 20 × 15 (m<sup>2</sup>) |
| 传感器数量 | 50, 100, 150, 200, 250 |
| 有效充电距离 | 3 (m) |
| 角度阈值 | 30 |
| 网格点高度 | 2.3 (m) |
| 网格点间距 | 1.8 (m) |
| 传感器平均功耗 | 0.18, 0.54, 0.9, 1.26 (mW) |
| 仿真次数 | 30 (次/案例) |
| 无线充电器功率 | 3 (mW) |
| 无线充电器天线增益 | 8 (dBi) |
| 能量收集器天线增益 | 1 (dBi) |
| 无线电频率 | 915 (MHz) |

图 8 展示了在传感器平均功耗为 0.54 mW 的情况下，NB-GCS、PB-GCS 和 APB-GCS 在生成候选锥体数量方面的对比。APB-GCS 生成的候选锥体数量介于 NB-GCS 和 PB-GCS 之间。计算复杂度与在锥体生成阶段或锥体选择阶段生成的锥体数量成正比。因此，APB-GCS 的计算复杂度低于 PB-GCS，高于 NB-GCS。

图 9 展示了 NB-GCS、PB-GCS 和 APB-GCS 在所选充电器数量方面的对比。由于一个所选锥体对应一个待部署的充电器，因此所选锥体数量越少越好。可以观察到，所提 APB-GCS 选择的锥体数量最少，而 NB-GCS 选择的锥体数量最多。当传感器数量小于或等于 150 时，PB-GCS 与 APB-GCS 之间的差异不明显。然而，当传感器数量大于或等于 200 时，它们之间的差异显著。可以说，APB-GCS 优于 NB-GCS 和 PB-GCS。

图 10 展示了 APB-GCS 在不同平均传感器充电需求（即 0.18 mW、0.54 mW、0.9 mW 和 1.26 mW）下所选锥体（充电器）数量的对比。0.18 mW 的曲线与 0.54 mW 的曲线非常接近。0.9 mW 的曲线略高于上述两条曲线。1.26 mW 的曲线远高于所有其他曲线。

![](img/207b1156b3e1975e9436d1783250becc_2120_0.png)

图 8. NB-GCS、PB-GCS 和 APB-GCS 在生成候选锥体数量方面的对比

![](img/207b1156b3e1975e9436d1783250becc_2120_1.png)

图 9. NB-GCS、PB-GCS 和 APB-GCS 在所选锥体（充电器）数量方面的对比

![](img/207b1156b3e1975e9436d1783250becc_2120_2.png)

图 10. APB-GCS 针对不同平均传感器充电需求所选锥体（充电器）的数量

## 5 结论

本文研究了无线充电器部署优化（WCDO）问题，即如何部署尽可能少的充电器以使无线可充电传感器网络（WRSN）可持续运行。我们提出了一种贪婪算法，称为自适应对基贪婪锥体选择（APB-GCS），该算法使用 Friis 传输方程来估计传感器与充电器之间的能量充电速率，从而减少所选锥体的数量。我们对 APB-GCS 进行了仿真，并将仿真结果与两种相关算法（即 NB-GCS 和 PB-GCS）在生成候选锥体数量和所选候选锥体数量方面进行了比较。生成的候选锥体数量与计算复杂度相关。可以看出，所提 APB-GCS 在此方面优于 PB-GCS，但劣于 NB-GCS。所选候选锥体数量与充电器部署成本相关。可以看出，APB-GCS 在此方面优于另外两种算法。

本文中，充电器被限制部署在网格的网格点上，这可能限制了所提算法的应用。未来，我们计划设计更高效、更灵活的算法，例如遗传算法，不受部署限制。

## 参考文献

- 1. L. Fu, P. Cheng, Y. Gu, J. Chen, 和 T. He，“无线可充电传感器网络中充电延迟最小化”，Proc. IEEE INFOCOM, 2013.
- 2. H. Dai, L. Xu, X. Wu, C. Dong, 和 G. Chen，“移动性对无线可充电传感器网络能量供应的影响”，Proc. IEEE 无线通信与网络会议 (WCNC), 2013.
- 3. J.-H. Liao 和 J.-R. Jiang，“无线可充电传感器网络无线充电器部署优化”，Proc. 国际 UbI-Media 计算会议, 2012.
- 4. Huang, R. Zhang, 和 S. Cui，“带能量收集约束的衰落信道中断概率最小化最优功率分配”，IEEE 无线通信期刊, Vol. 13, No. 2, pp. 1074 – 1087, 2014.
- 5. Z. Bo, R. Simon, 和 H. Avidn，“包含在您的数字订阅中：面向时延关键型无线传感器网络的收集感知能量管理，联合电压和调制缩放”，IEEE 工业信息学期刊, Vol. 9, Issue 1, pp. 514-526, 2013.
- 6. M. Al-Lawati, M. Al-Busaidi, 和 Z. Nadir，“包含在您的数字订阅中：无线传感器 RF 能量收集系统设计”，Proc. 国际系统多会议 (MCS), pp. 1-4, 2012.
- 7. Nokia 网站: http://www.nokia.com/
- 8. Fu Da Tong 网站: http://www.rfidpower.com.tw/chinese/index.htm
- 9. PowerCast 网站: http://www.powercastco.com/
- 10. J. A. Shaw，“辐射测量与 Friis 传输方程”，美国物理学杂志 (AJP), Vol. 81, pp. 33-38, 2012.

