

## 6.8 受拉正交各向异性板的弹性稳定性

梁（板）的屈曲源于 [sections 6.1–6.3 (6.7)] 在线性或非线性层面上的叠加：(i) 板的横向挠度 (section 6.7) [杆 (chapter III.4)]；以及 (ii) 平面内应力 (section 6.5) [轴向拉应力 (section 6.4)]。组合 (i)–ii 指定 (subsections 6.8.1–6.8.2) 在 (ii) 平面各向异性应力 (sections 6.5) 作用下，由各向同性材料制成的板的线性横向挠度 (section 6.7)。这可以扩展 (i) 到由各向异性材料制成的板，例如其刚度取决于方向的正交各向异性板。对各向异性材料的考虑始于平衡惯性、体力和表面力的动量方程 (subsection 6.8.3) 及其力矩 (subsection 6.8.4)，进而导致应力对应变的变形功 (subsection 6.8.5)。这指定了热力学内能 (subsection 5.5.8)，从而确定了应变与残余、弹性和非弹性应力之间的本构关系 (subsection 6.8.6)。应变通过刚度矩阵 (subsection 6.8.7) 与弹性应力相关，其中：(i) 对于没有对称性的各向异性材料，最多有 21 个不同的弹性模量；(ii) 对于所有方向等效的各向同性材料 (subsection 6.8.8)，最少有 2 个弹性模量，即杨氏模量和泊松比；以及 (iii) 具有 3 个正交对称平面的正交各向异性材料的中间情况，导致 9 个不同的弹性模量 (subsection 6.8.9)。应力与应变之间的本构关系由刚度矩阵和柔度矩阵 (subsection 6.8.10) 指定，例如对于正交各向异性材料 (subsection 6.8.11)；这导致正交各向异性板的变形弹性能 (subsection 6.8.12)，在准各向同性情况下 (subsection 6.8.13) 类似于具有不同弯曲刚度的各向同性板；这意味着无应力（受应力）板的弯曲（屈曲） (subsection 6.8.14) 及相关边界条件 (subsection 6.8.15) 具有类似的方程。各向同性板的弹性稳定性或屈曲在矩形形状下，受双轴（单轴）荷载 [subsection 6.8.17 (6.8.18–6.8.20)] 时予以考虑。与梁一样，最常见的边界条件是固定、铰支和自由 (subsection 6.8.18)，屈曲也可以考虑混合边界条件 (subsections 6.8.18–6.8.20)。

### 6.8.1 受拉板的线性屈曲

在 (i) 板的弯曲 (ii) 受平面内应力作用的情况下，单位面积横向力有两个贡献：(i) 薄板的线性弯曲 (6.454a–c) 对单位面积横向力的第一个贡献 (6.528a)：

```
$f_1 = \nabla^2 (D \nabla^2 \zeta); \qquad \frac{f_z}{h} = -\partial_\alpha (T_{\alpha\beta} \partial_\beta \zeta). \quad (6.528a, b)$
```

(ii) 由于通常非均匀的平面内应力产生的第二个贡献 (6.528b) 类似于弹性膜 (6.369a)。在 (6.528a) 中出现单位面积力 (6.528a)：

```
$f_1 = \frac{dF_1}{dS}, \qquad \frac{dF_2}{dV} = \frac{dF_2}{hdS} = \frac{f_2}{h}, \qquad (6.528c, d)$
```

而在 (6.528b) 中，单位体积力 (6.528d) 等于单位面积力除以厚度。总单位面积横向力 (6.529a) 导出 (6.528a, b) 得到 (6.529b)：

```
$f = f_1 + f_2: \qquad f = \nabla^2 \left( D \nabla^2 \zeta \right) - h \partial_\alpha (T_{\alpha\beta} \partial_\beta \zeta), \qquad (6.529a, b)$
```

即，(problem 273) **平衡方程**，由厚度方向受平面内应力 $T_{\alpha\beta}$ 作用的刚度为 D 的板的强**线性弯曲**的横向位移满足。例如，在笛卡尔坐标中：

```
$f(x, y) = (\partial_{xx} + \partial_{yy}) \left[ D (\partial_{xx} \zeta + \partial_y \partial_y \zeta) \right] - h [\partial_x (T_{xx} \partial_x \zeta) + \partial_y (T_{yy} \partial_y \zeta) + \partial_x (T_{xy} \partial_y \zeta) + \partial_y (T_{yx} \partial_x \zeta)], \qquad (6.530)$
```

其中：(i) 板的厚度 h 乘以平面内应力，因为 f 是单位面积横向力；(ii) 出现涉及杨氏模量 E 和泊松比 $\sigma$ 的弯曲刚度 (6.413d)。零泊松比 (6.511f) 的一维 (problem 274) 情况 (6.531a-c) 对应于梁的弯曲 (6.531h) $\equiv$ (6.15d)，其中 I 为截面 (6.9) $\equiv$ (6.412a) 的惯性矩，在弯曲刚度 (6.413c, d) = (6.9a) = (6.531g) 中：

```
$\partial_y \zeta = 0, \quad \zeta' \equiv \frac{d\zeta}{dx}, \quad T_{xx} = \frac{T}{h}, \quad T_{yy} = 0 = T_{xy}, \quad \sigma = 0, \quad D = \frac{h^3 E}{12} = EI = B: \quad f = (B \zeta'')'' - (T \zeta')'. \qquad (6.531a-h)$
```

线性方程 (6.529b) [(6.531a-h)] 适用于板（梁），限制条件是斜率很小 $\zeta'^2 << 1 [(\nabla \zeta)^2 << 1]$。轴向 T/h（平面内 $T_{\alpha\beta}$ 应力可能非均匀，如果 (a) 在边界施加且远大于内应力，可以取为常数；并且 (iii) 板（梁）不必是均匀的，即弯曲刚度可能随位置变化，例如，如果材料是非均匀的且截面可变。在均匀拉应力 (6.532b) [平面内应力 (6.533b)] 和均质材料 (6.532a) [(6.533a)] 的情况下 (problem 275)，均匀梁（板）线性弯曲中的横向位移为 (6.531f) = (6.532a) [(6.530)] $\equiv$ (6.533c)：

```
B, T = const: \quad EI\zeta''' - T\zeta'' = f = \frac{dF}{dS'}, \quad (6.532a-d)
D, T_{\alpha\beta} = const: \quad D\nabla^4\zeta - hT_{\alpha\beta}\partial_{\alpha\beta}\zeta = f = \frac{dF}{dS'}, \quad (6.533a-d)
```

而强迫项 (6.532d) [(6.533d)] 是按单位长度（面积）的横向单位给出的。线性弯曲中小斜率的限制在强弯曲 (section 6.9) 的关联中被解除。

### 6.8.2 膜与板的弱/强弯曲

(6.529b) 右边两项的数量级为：(i) 对于由于平面各向异性应力 (6.534b) 产生的单位面积横向力 (6.528d)，应变张量 (6.364a) $\equiv$ (6.534a) 导致 (6.534a)，其中 L 是板的线性尺寸，从而隐含平面内应力的 (6.534b) 进而得到 (6.534c)：

```
S_{\alpha\beta} = \frac{1}{2} (\partial_\alpha \zeta) (\partial_\beta \zeta) - (\frac{\zeta}{L})^2 : \quad T_{\alpha\beta} - E S_{\alpha\beta} - \frac{E h^2 \zeta^2}{L^2}, -f_2 = h T_{\alpha\beta} \partial_{\alpha\beta} \zeta - \frac{h E \zeta^3}{L^4}; \quad (6.534a-c)
```

(ii) 对于由于弯曲产生的单位面积横向力 (6.528c)，弯曲刚度 (6.413d) $\equiv$ (6.534d) 出现在 (6.534e) 中：

```
D \equiv \frac{E h^3}{12(1-\sigma^2)} \approx E h^3, \quad f_1 \equiv D \nabla^4 \zeta \approx \frac{E h^3 \zeta}{L^4}, \quad \frac{f_1}{f_2} \approx (\frac{h}{\zeta})^2, \quad (6.534d-f)
```

(iii) (6.529b) 右边两项之比按 (6.534f) 与板厚 h 与准线挠度 \zeta 之比的平方成比例。因此，(problem 276) 出现两种极端情况和一种中间情况：(i/ii) 膜的线性挠度 (6.535a) [板的弱线性弯曲 (6.535c)]，其中横向挠度相对于厚度较大（较小），单位面积横向力由各向异性拉普拉斯 (6.535b) [双谐波 (6.535d)] 算子指定：

```
\zeta^2 >> h^2: \quad f_2 = -h \partial_\alpha (T_{\alpha\beta} \partial_\beta \zeta); \quad h^2 >> \zeta^2: \quad f_1 = \nabla^2 (D \nabla^4 \zeta); \quad (6.535a-d)
```

(iii) 平面内应力（弯曲刚度）中的系数可能非均匀；并且 (iv) 单位面积横向力在 (6.535b) [(6.535d)] 中带负（正）号，因为根据虚功原理推导膜横向位移的平衡方程 [subsection 6.6.2 (6.7.9)]

