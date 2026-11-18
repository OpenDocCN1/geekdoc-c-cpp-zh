

![](img/207b1156b3e1975e9436d1783250becc_1222_0.png)

图 4 Foreman (CIF) 首帧在 STD-DE 水平零填充下的 RDTI

图 4 显示，当我们使用 STD-DE 搜索 RDTI 时，其左右两侧各有一个最小值。然而，精确找到这两个最小值非常耗时。因此，我们提出了两种搜索可接受 RDTI 的方法，称为朴素搜索和最佳划分搜索。朴素搜索调用两次单向朴素搜索以找到两个最小值，然后选择最小的 RDTI。朴素搜索算法和单向朴素搜索算法分别如图 5 和图 6 所示。此外，最佳划分搜索算法类似于传统的二分查找，如图 7 所示。

## 朴素搜索

```
Let L be the lower bound of padding width or height, U be the upper bound of padding width or height, \(\Gamma\) be the original padding width or height, and \(\Delta\) be the step among each padding width or height.
1. Let \(R_p\) be the rate – distortion trade – off indicator with returning width or height p of one way naive search with estimating padding width or height \(\Gamma\), upper bound of padding width or height U, and step among each padding width or height \(\Delta\).
2. Let \(R_b\) be the rate – distortion trade – off indicator with returning width or height \(\Gamma\) of one way naive search with estimating padding width or height \(\Gamma\), upper bound of padding width or height L, and step among each padding width or height \(\Delta\).
3. If \(R_p \le R_b\) then returns \(\rho\).
4. Else returns \(\sigma\).
```

图 5 朴素搜索算法

## 单向朴素搜索

令 ρ 为估计的填充宽度或高度，P 为填充宽度或高度的上界，Δ 为每个填充宽度或高度之间的步长。

- 1. 如果尚未估计，则估计填充宽度或高度 ρ 的速率-失真权衡指标为 Rρ。
- 2. 估计填充宽度或高度 ρ + Δ 的速率-失真权衡指标为 σ。
- 3. 如果 Rρ + Δ ≥ 1，则返回 ρ。
- 4. 否则，如果 ρ + 2Δ 等于 P，则
- 4.1 如果 Rρ ≤ Rρ + Δ，则返回 ρ。
- 4.2 否则返回 ρ + Δ。
- 5. 否则
- 5.1 令 Rσ 为单向朴素搜索在填充宽度或高度 P 及步长 Δ 下，以估计填充宽度或高度 ρ + Δ 返回宽度或高度 σ 的速率-失真权衡指标。
- 5.2 如果 Rρ ≤ Rσ，则返回 ρ。
- 5.3 否则返回 σ。

图 6 单向朴素搜索算法

## 最佳划分搜索

令 L 为填充宽度或高度的下界，U 为填充宽度或高度的上界。

- 1. 如果 L 等于 U，则返回宽度或高度 L。
- 2. 令 m = 1/2 × (L + U)，ρ = 1/2 × (L + m)，σ = 1/2 × (m + U)
- 3. 如果尚未估计，则估计填充宽度或高度 ρ 的速率-失真权衡指标为 Rρ。
- 4. 如果尚未估计，则估计填充宽度或高度 σ 的速率-失真权衡指标为 Rσ。
- 5. 如果 m 等于 ρ 或 m 等于 σ，则
- 5.1 如果 Rρ ≤ Rσ，则返回 ρ。
- 5.2. 否则返回 σ
- 6. 否则返回 σ
- 6.2 如果 Rρ ≤ Rσ，则返回下界为填充宽度或高度 L、上界为填充宽度或高度 m 的最佳划分搜索的返回宽度或高度。
- 7. 否则返回下界为填充宽度或高度 m、上界为填充宽度或高度 U 的最佳划分搜索的返回宽度或高度。

图 7 最佳划分搜索算法

## 6 实验结果

本节分析基于 STD-DE 的 STD-DE 精度以及基于 STD-DE 的朴素搜索和最佳划分搜索的效率。

### 6.1 失真估计误差

我们使用失真估计误差，其定义为观测点的 |a-b|/b *100%，用于观察 STD-DE 的精度，其中 a 是我们估计的失真，b 是实际失真。根据定义，失真估计误差小意味着 STD-DE 的失真估计接近实际失真。本实验选取了 11 种序列的 150 帧（宽度 352，高度 288），包括 Bridge-far (CIF) · Bus (CIF) · Container (CIF) · Flower (CIF) · Hall (CIF) · Mobile (CIF) · Mother-daughter (CIF) · News (CIF) · Silent (CIF) · Tempete (CIF) 和 Waterfall (CIF)。图 8 显示，这些序列的平均失真估计误差均小于 2%，表明 STD-DE 能够准确估计零填充的失真。

![](img/207b1156b3e1975e9436d1783250becc_1224_0.png)

图 8 水平零填充的 11 种序列的平均失真估计误差

![](img/207b1156b3e1975e9436d1783250becc_1225_0.png)

图 9 搜索可接受 RDTI 的平均执行时间

### 6.2 搜索可接受 RDTI 的效率

为比较朴素搜索和最佳划分搜索的效率，我们使用观测点搜索可接受 RDTI 的平均执行时间。在本实验中，我们再次选取了上述 11 种序列的 150 帧。图 9 显示，最佳划分搜索的平均执行时间大约比朴素搜索快两倍。因为最佳划分搜索基于二分查找，可以大幅减少搜索时间。另一方面，朴素搜索必须搜索每个可能填充零数量的 RDTI，可能会产生许多不必要的计算，导致搜索效率低下。

## 7 结论

基于 QZP-MDC，我们推导出 EST+ 和 EST- 来估计其失真。此外，我们基于 RDTI 设计了两种搜索方法——朴素搜索和最佳划分搜索，用于搜索可接受的填充零数量。我们的实验结果表明，STD-DE 的失真估计误差均小于 2%，且对于 11 个测试序列，最佳划分搜索的执行时间大约比朴素搜索快两倍。总结我们的工作，我们确认基于 STD-DE 的最佳划分搜索可以在低计算复杂度下找到速率与失真之间的可接受权衡。

在本文中，我们使用 RDTI 为一帧决定可接受的填充零数量。由于每帧都有其自身的可接受 RDTI，对每帧搜索 RDTI 可能会花费太多时间并导致编码器效率低下。未来，我们可以设计一个模型，基于当前 RDTI 估计下一帧的 RDTI，以快速决定下一帧的填充零数量。

## 参考文献

- 1 V. K. Goyal, “多描述编码：压缩与网络的交汇,” IEEE Signal Processing Magazine, 2001 年 9 月.

- 2 Y. Wang, A. R. Reibman, S. Lin, “面向视频传输的多描述编码,” IEEE 学报, vol. 93, no. 1, pp. 57–70, 2005 年 1 月.

- 3 C.-W. Hsiao 和 W.-J. Tsai, “基于 H.264 的混合多描述编码,” IEEE 电路与系统视频技术期刊, vol. 20, no. 1, pp. 76–87, 2010 年 1 月.

- 4 T. Tillo, M. Grangetto, 和 G. Olmo, “H.264 多描述编码的冗余切片最优分配,” IEEE 电路与系统视频技术期刊, vol. 18, no. 1, pp. 59–70, 2008 年 1 月.

- 5 I. Radulovic, P. Frossard, Y. K. Wang, M. M. Hannuksela, 和 A. Hallapuro, “带有 H.264/AVC 冗余图像的多描述视频编码,” IEEE 电路与系统视频技术期刊, vol. 10, no. 1, pp. 144–148, 2010.

- 6 L. Rudnick, X.-K. Wang, S. Worrall, A. H. Sadka, M. M. Hannuksela, 和 P. Frossard, “使用冗余图像的多描述 H.264 视频编码,” 移动视频研讨会 (MVV) 论文集, ACM 多媒体国际会议 2007, pp. 37–42, 2007 年 9 月.

- 7 C.-W. Hsiao 和 W.-J. Tsai, “基于 H.264 的混合多描述编码,” IEEE 电路与系统视频技术期刊, vol. 20, no. 1, pp. 76–87, 2010 年 1 月.

- 8 D. Wang, N. Canagarajah, D. Redmill, 和 D. Bull, “基于零填充的多描述视频编码,” 电路与系统国际研讨会 (ISCAS) 论文集, 2004, pp. II–205–208, 2004 年 5 月.

- 9 D. Wang, N. Canagarajah, D. Agrafiotis, 和 D. Bull, “基于切片组的多描述视频编码的错误隐藏,” IEEE 图像处理国际会议 (ICIP), 2005, pp. I–769–772, 2005 年 9 月.

