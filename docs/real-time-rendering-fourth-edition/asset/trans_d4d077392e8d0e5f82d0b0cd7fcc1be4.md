

将法线贴图与各向异性 BRDF 结合时，需要确保法线贴图不仅扰动法线，还扰动切线和副切线向量。此过程通常通过对扰动后的法线 n 和插值的顶点切线及副切线向量 t0 和 b0 应用修正后的 Gram-Schmidt 过程来完成（以下假设 n 已经归一化）：

```
\begin{cases}
\mathbf{t}' = \mathbf{t}_0 - (\mathbf{t}_0 \cdot \mathbf{n})\mathbf{n} \implies \mathbf{t} = \frac{\mathbf{t}'}{\|\mathbf{t}'\|}, \\
\mathbf{b}' = \mathbf{b}_0 - (\mathbf{b}_0 \cdot \mathbf{n})\mathbf{n}, \\
\mathbf{b}'' = \mathbf{b}' - (\mathbf{b}' \cdot \mathbf{t})\mathbf{t}
\end{cases}
\implies \mathbf{b} = \frac{\mathbf{b}''}{\|\mathbf{b}''\|}. \tag{9.48}
```

或者，在第一行之后，也可以通过对 n 和 t 取叉积来创建正交的 b 向量。

对于拉丝金属或卷发等效果，需要对每个像素的切线方向进行修改，这通常由切线贴图提供。该贴图是一种纹理，用于存储每个像素的切线，类似于法线贴图存储每个像素法线的方式。切线贴图最常存储切线向量在法线垂直平面上的二维投影。这种表示与纹理过滤配合良好，并且可以像法线贴图一样进行压缩。有些应用程序改为存储旋转量，用于绕法线旋转切线向量。旋转量通常存储在纹理中，以避免在旋转角度从 360° 回绕到 0° 时出现纹理过滤伪影。

创建各向异性 NDF 的常见方法是泛化现有的各向同性 NDF。所使用的通用方法可以应用于任何形状不变的各向同性 NDF [708]，这是形状不变 NDF 更可取的另一个原因。回顾一下，各向同性形状不变 NDF 可以写成以下形式：

```
D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})}{\alpha^2(\mathbf{n} \cdot \mathbf{m})^4} g\left(\frac{\sqrt{1 - (\mathbf{n} \cdot \mathbf{m})^2}}{\alpha(\mathbf{n} \cdot \mathbf{m})}\right), \tag{9.49}
```

其中 g 表示一个一维函数，用于表达 NDF 的形状。各向异性版本为

```
D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})}{\alpha_s \alpha_v (\mathbf{n} \cdot \mathbf{m})^4} g\left(\frac{\sqrt{(\mathbf{t} \cdot \mathbf{m})^2 + (\mathbf{b} \cdot \mathbf{m})^2}}{\alpha(\mathbf{n} \cdot \mathbf{m})}\right). \tag{9.50}
```

参数 \(\alpha_s\) 和 \(\alpha_v\) 分别表示沿 \(\mathbf{t}\) 和 \(\mathbf{b}\) 方向的粗糙度。如果 \(\alpha_s = \alpha_v\)，则方程 9.50 退回到各向同性形式。各向异性 NDF 的 \(G_2\) 掩蔽-阴影函数与各向同性情况相同，只是传递给 \(\Lambda\) 函数的变量 \(a\) 的计算方式不同：

```
a = \frac{\mathbf{n} \cdot \mathbf{s}}{\sqrt{\alpha_s^2(\mathbf{t} \cdot \mathbf{s})^2 + \alpha_v^2(\mathbf{b} \cdot \mathbf{s})^2}}, \tag{9.51}
```

其中（如方程 9.37 所示）s 表示 v 或 l。

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_368_0.png)

图 9.38. 使用各向异性 NDF 渲染的球体：顶行是 Beckmann，底行是 GGX。在两行中，\(\alpha_y\) 保持不变，\(\alpha_x\) 从左到右增加。

使用此方法，已为 Beckmann NDF 推导出各向异性版本，

```
D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})}{\pi \alpha_x \alpha_y (\mathbf{n} \cdot \mathbf{m})^4} \exp \left( - \frac{\frac{(\mathbf{t} \cdot \mathbf{m})^2}{\alpha_x^2} + \frac{(\mathbf{b} \cdot \mathbf{m})^2}{\alpha_y^2}}{(\mathbf{n} \cdot \mathbf{m})^2} \right), \quad (9.52)
```

以及 GGX NDF，

```
D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})}{\pi \alpha_x \alpha_y \left( \frac{(\mathbf{t} \cdot \mathbf{m})^2}{\alpha_x^2} + \frac{(\mathbf{b} \cdot \mathbf{m})^2}{\alpha_y^2} + (\mathbf{n} \cdot \mathbf{m})^2 \right)^2}. \quad (9.53)
```

两者均在图 9.38 中显示。

虽然参数化各向异性 NDF 最直接的方法是使用两次各向同性粗糙度参数化，一次用于 \(\alpha_x\)，一次用于 \(\alpha_y\)，但有时也会使用其他参数化。在 Disney 原则着色模型 [214] 中，各向同性粗糙度参数 \(r\) 与第二个标量参数 \(k_{\text{aniso}}\) 结合，范围为 \([0, 1]\)。\(\alpha_x\) 和 \(\alpha_y\) 值从这些参数计算得出，如下：

```
k_{\text{aspect}} = \sqrt{1 - 0.9 k_{\text{aniso}}}, \\
\alpha_x = \frac{r^2}{k_{\text{aspect}}}, \\
\alpha_y = r^2 k_{\text{aspect}}. \quad (9.54)
```

0.9 因子将长宽比限制为 10 : 1。

Imageworks [947] 使用一种不同的参数化，允许任意程度的各向异性：

\(\alpha_x = r^2 (1 + k_{\text{aniso}}), \quad \alpha_y = r^2 (1 - k_{\text{aniso}}).\)

## 9.8.2 多次反射表面反射

如前面在第 9.7 节中所述，微平面 BRDF 框架未考虑从微表面多次反射（“弹跳”）的光线。这种简化会导致一定的能量损失和过度变暗，尤其是对于粗糙金属 [712]。

Imageworks [947] 使用的一种技术结合了之前工作 [811, 878] 的要素，创建了一个可以添加到 BRDF 以模拟多次反射表面反射的项：

\(f_{ms}(\mathbf{l}, \mathbf{v}) = \frac{\overline{F} R_{RF1}}{\pi(1 - R_{RF1})(1 - F(1 - R_{RF1}))} (1 - R_{RF1}(\mathbf{l})) (1 - R_{RF1}(\mathbf{v})),\)

其中 \(R_{RF1}\) 是 \(f_{RF1}\) 的方向反照率（第 9.3 节），\(f_{RF1}\) 是将 \(F_0\) 设置为 1 的镜面 BRDF 项。函数 \(R_{RF1}\) 取决于粗糙度 \(\alpha\) 和仰角 \(\theta\)。它相对平滑，因此可以预先数值计算（使用方程 9.8 或 9.9）并存储在一个小的二维纹理中。Imageworks 发现 32 × 32 分辨率足够。

函数 \(R_{RF1}\) 是 \(R_{RF1}\) 在半球上的余弦加权平均值。它仅取决于 \(\alpha\)，因此可以存储在一维纹理中，或者可以将廉价曲线拟合到数据上。由于 \(R_{RF1}\) 关于 **n** 旋转对称，\(R_{RF1}\) 可以通过一维积分计算。我们还使用变量替换 \(\mu = \cos \theta\)（参见第 312 页的方程 9.6）：

\(\overline{R_{RF1}} = \frac{\int_{\Theta} R_{RF1}(\mathbf{s}) \cdot \mathbf{n} \cdot \mathbf{s} d\mathbf{s}}{\int_{\Theta} \mathbf{n} \cdot \mathbf{s} d\mathbf{s}} = \frac{1}{\pi} \int_{\phi=0}^{2\pi} \int_{\mu=0}^{1} R_{RF1}(\mu) \mu d\mu d\phi = 2 \int_{\mu=0}^{1} R_{RF1}(\mu) \mu d\mu.\)

最后，\(\overline{F}\) 是菲涅尔项的余弦加权平均值，以相同方式计算：

\(\overline{F} = 2 \int_{\mu=0}^{1} F(\mu) \mu d\mu.\)

当对 _F_ 使用广义 Schlick 形式（方程 9.18）时，Imageworks 为方程 9.58 提供了一个闭式解：

\(\overline{F} = \frac{2p^2 F_{90} + (3p + 1) F_0}{2p^2 + 3p + 1}.\)

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_370_0.png)

图 9.39. 在所有行中，表面粗糙度从左到右增加。前两行显示金材质。第一行未使用 Imageworks 多次反射项进行渲染，第二行使用了多次反射项。差异在图像左侧最暗的球体上最为明显。底两行显示未使用多次反射项的铅材质，第四行应用了多次反射项。在这里差异更微妙，因为镜面反射率要低得多。（图片由 Christopher Kulla [947] 提供。）

如果使用原始 Schlick 近似（方程 9.16），则解简化为

```
\(\overline{F} = \frac{20}{21} F_0 + \frac{1}{21}\)
```

在各向异性情况下，Imageworks 在 \(\alpha_x\) 和 \(\alpha_y\) 之间使用一个中间粗糙度来计算 \(f_{ms}\)。这种近似避免了增加 \(R_{k,fi}\) 查找表维度的需求，并且引入的误差很小。

Imageworks 多次反射镜面项的结果可以在图 9.39 中看到。

## 9.9 次表面散射的 BRDF 模型

在上一节中，我们讨论了表面或镜面反射。在本节中，我们将讨论问题的另一面，即折射到表面下的光会发生什么。如我们在第 9.1.4 节中讨论过，这种光会经历散射和吸收的某种组合，其中一部分会重新发射回原始表面。我们将在此专注于不透明电介质中局部次表面散射（或漫反射表面响应）的 BRDF 模型。金属无关紧要，因为它们没有任何显著的次表面光相互作用。透明或表现出全局次表面散射的电介质材料将在第 14 章中介绍。

