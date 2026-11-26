

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_353_0.png)

图 9.32. 将可见微面元（亮红色）的投影面积积分，可得到宏表面在垂直于 v 的平面上的投影面积。

公式 9.21 和 9.22 中的点积未被限制为 0。图 9.31 右侧说明了原因。公式 9.21 和 9.22 施加了函数 D(m) 必须遵守的约束，以使其成为有效的 NDF。

直观地说，NDF 就像微面元法线的直方图。在微面元法线更可能指向的方向上，它具有较高的值。大多数表面的 NDF 在宏观表面法线 n 处显示出一个强峰。第 9.8.1 节将介绍渲染中使用的几种 NDF 模型。

再看一眼图 9.31 右侧。虽然有许多投影重叠的微面元，但归根结底，在渲染中我们只关心可见微面元，即每个重叠集中最靠近相机的微面元。这一事实暗示了将投影微面元面积与投影宏观几何面积关联的另一种方法：可见微面元的投影面积之和等于宏表面的投影面积。我们可以通过定义掩蔽函数 G1(m, v) 在数学上表达这一点，该函数给出了沿视向量 v 可见的法线为 m 的微面元所占比例。然后，球面上 G1(m, v)D(m)(v · m)+ 的积分给出了宏表面在垂直于 v 的平面上的投影面积：

```
\(\int_{\Theta^+} G_1(\mathbf{m}, \mathbf{v}) D(\mathbf{m}) (\mathbf{v} \cdot \mathbf{m})^+ d\mathbf{m} = \mathbf{v} \cdot \mathbf{n},\quad (9.23)\)
```

如图 9.32 所示。与公式 9.22 不同，公式 9.23 中的点积被限制为零。此操作使用在第 1.2 节中引入的 x+ 表示法显示。背面微面元不可见，因此在此情况下不计入。乘积 G1(m, v)D(m) 是可见法线的分布 [078]。

虽然公式 9.23 对 G1(m, v) 施加了约束，但它并不能唯一确定它。对于给定的微面元法线分布 D(m)，有无数个函数满足该约束 [708]。这是因为 D(m) 未完全指定微表面。它告诉我们有多少微面元的法线指向某些方向，但不告诉我们它们是如何排列的。

多年来，虽然提出了各种 $G_1$ 函数，但使用哪一个的难题已由 Heitz [708] 的一篇优秀论文解决（至少目前如此）。Heitz 讨论了 Smith 掩蔽函数，该函数最初针对高斯法线分布推导 [1665]，后来推广到任意 NDF [202]。Heitz 表明，在文献中提出的掩蔽函数中，只有两个——Smith 函数和 Torrance-Sparrow “V-cavity” 函数 [1779]——遵守公式 9.23，因此在数学上是有效的。他还表明，与 Torrance-Sparrow 函数相比，Smith 函数与随机微面元的行为更吻合。Heitz 还证明，Smith 掩蔽函数是唯一既遵守公式 9.23 又具有法线-掩蔽独立性这一便捷属性的概率函数。这意味着，只要 $\mathbf{m}$ 不是背面的（即 $\mathbf{m} \cdot \mathbf{v} \ge 0$），$G_1(\mathbf{m}, \mathbf{v})$ 的值就不依赖于 $\mathbf{m}$ 的方向。

$G_1(\mathbf{m}, \mathbf{v}) = \frac{\chi^+(\mathbf{m} \cdot \mathbf{v})}{1 + \Lambda(\mathbf{v})}, \quad (9.24)$

$\chi^+(x) = \begin{cases} 1, & \text{where } x > 0, \\ 0, & \text{where } x \le 0. \end{cases} \quad (9.25)$

$\Lambda$（lambda）函数对每个 NDF 都不同。给定 NDF 的 $\Lambda$ 推导过程在 Walter 等人 [1833] 和 Heitz [708] 的出版物中有所描述。

Smith 掩蔽函数确实存在一些缺点。从理论角度看，其要求与实际表面的结构不一致 [708]，甚至可能在物理上无法实现 [657]。从实际角度看，虽然它对随机表面相当准确，但对于法线方向与掩蔽之间存在更强依赖关系的表面（如图 9.28 所示的表面），其准确性预计会下降，尤其是当表面具有某种重复结构时（大多数织物都有此特征）。尽管如此，在找到更好的替代方案之前，它仍然是大多数渲染应用的最佳选择。

给定包括微-BRDF $f_{\mu}(\mathbf{l}, \mathbf{v}, \mathbf{m})$、法线分布函数 $D(\mathbf{m})$ 和掩蔽函数 $G_1(\mathbf{m}, \mathbf{v})$ 在内的微几何描述，可推导出整体宏表面 BRDF [708, 1833]：

$f(\mathbf{l}, \mathbf{v}) = \int_{\mathbf{m} \in \Omega} f_{\mu}(\mathbf{l}, \mathbf{v}, \mathbf{m}) G_2(\mathbf{l}, \mathbf{v}, \mathbf{m}) D(\mathbf{m}) \frac{(\mathbf{m} \cdot \mathbf{l})^+ (\mathbf{m} \cdot \mathbf{v})^+}{|\mathbf{n} \cdot \mathbf{l}| |\mathbf{n} \cdot \mathbf{v}|} d\mathbf{m}. \quad (9.26)$

该积分在以 $\mathbf{n}$ 为中心的半球 $\Omega$ 上进行，以避免收集来自表面下方的光照贡献。公式 9.26 不使用掩蔽函数 $G_1(\mathbf{m}, \mathbf{v})$，而是使用 *联合掩蔽-阴影函数* $G_2(\mathbf{l}, \mathbf{v}, \mathbf{m})$。该函数由 $G_1$ 推导而来，给出了法线为 \(\mathbf{m}\) 的微面元从两个方向可见的比例：视向量 \(\mathbf{v}\) 和光向量 \(\mathbf{l}\)。通过包含 \(G_2\) 函数，公式 9.26 使 BRDF 能够同时考虑掩蔽和阴影，但不考虑微面元之间的互反射（参见第 329 页的图 9.27）。缺乏微面元互反射是所有由公式 9.26 推导出的 BRDF 共享的局限性。因此，此类 BRDF 略显过暗。在第 9.8.2 节和第 9.9 节中，我们将讨论一些已提出的解决这一局限性的方法。

Heitz [708] 讨论了 \(G_2\) 函数的几个版本。最简单的是可分离形式，其中掩蔽和阴影分别使用 \(G_1\) 计算并相乘：

\(G_2(\mathbf{l}, \mathbf{v}, \mathbf{m}) = G_1(\mathbf{v}, \mathbf{m})G_1(\mathbf{l}, \mathbf{m}). \quad (9.27)\)

这种形式等同于假设掩蔽和阴影是不相关事件。实际上它们不是，这种假设会导致使用此形式 \(G_2\) 的 BRDF 出现过暗现象。

作为极端示例，考虑视向量和光向量方向相同的情况。在这种情况下，\(G_2\) 应等于 \(G_1\)，因为没有可见面元被遮挡，但根据公式 9.27，\(G_2\) 将等于 \(G_1^2\)。

如果微面元是高度场（通常是渲染中使用的微表面模型的情况），那么每当 \(\mathbf{v}\) 和 \(\mathbf{l}\) 之间的相对方位角 \(\phi\) 等于 0° 时，\(G_2(\mathbf{l}, \mathbf{v}, \mathbf{m})\) 应等于 \(\min(G_1(\mathbf{v}, \mathbf{m}), G_1(\mathbf{l}, \mathbf{m}))\)。有关 \(\phi\) 的说明，请参见第 311 页的图 9.17。这种关系暗示了考虑掩蔽和阴影之间相关性的一般方法，可用于任何 \(G_1\) 函数：

\(G_2(\mathbf{l}, \mathbf{v}, \mathbf{m}) = \lambda(\phi)G_1(\mathbf{v}, \mathbf{m})G_1(\mathbf{l}, \mathbf{m}) + (1 - \lambda(\phi)) \min(G_1(\mathbf{v}, \mathbf{m}), G_1(\mathbf{l}, \mathbf{m})), \quad (9.28)\)

其中 \(\lambda(\phi)\) 是某个函数，随着角度 \(\phi\) 的增加从 0 增加到 1。Ashikhmin 等人 [78] 建议使用标准差为 15°（~ 0.26 弧度）的高斯函数：

\(\lambda(\phi) = 1 - e^{-7.3\phi^2}. \quad (9.29)\)

van Ginneken 等人 [534] 提出了另一个 \(\lambda\) 函数：

\(\lambda(\phi) = \frac{4.41\phi}{4.41\phi + 1}. \quad (9.30)\)

无论光向量和视向量的相对排列如何，在给定表面点上，掩蔽和阴影相关还有另一个原因。两者都与该点相对于表面其余部分的高度有关。较低点的掩蔽概率增加，阴影概率也是如此。如果使用 Smith 掩蔽函数，则可以通过 *Smith 高度相关掩蔽-阴影函数：* 精确考虑这种相关性：

\(G_2(\mathbf{l}, \mathbf{v}, \mathbf{m}) = \frac{\chi^+(\mathbf{m} \cdot \mathbf{v})\chi^+(\mathbf{m} \cdot \mathbf{l})}{1 + \Lambda(\mathbf{v}) + \Lambda(\mathbf{l})}. \quad (9.31)\)

