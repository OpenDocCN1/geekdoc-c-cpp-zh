

将法线贴图与各向异性BRDF结合时，重要的是要确保法线贴图扰动切线和副切线向量以及法线。此过程通常通过对扰动法线 **n** 和插值顶点切线及副切线向量 **t**<sub>0</sub> 和 **b**<sub>0</sub> 应用*修正的格拉姆-施密特*过程来完成（以下假设 **n** 已经归一化）：

```
t' = t_0 - (t_0 \cdot n)n  \Rightarrow t = t' / ||t'||,
b' = b_0 - (b_0 \cdot n)n  \Rightarrow b = b' / ||b'||,
b'' = b' - (b' \cdot t)t  \Rightarrow b = b'' / ||b''||.
```

或者，在第一行之后，正交 **b** 向量可以通过 **n** 和 **t** 的叉积来创建。

对于拉丝金属或卷发等效果，需要对每个像素的切线方向进行修改，通常由*切线贴图*提供。该贴图是一种纹理，用于存储每个像素的切线，类似于法线贴图存储每个像素法线的方式。切线贴图最常存储切线向量在法线垂直平面上的二维投影。这种表示与纹理过滤配合良好，并且可以像法线贴图一样进行压缩。一些应用程序改为存储标量旋转量，用于绕 **n** 旋转切线向量。尽管这种表示更紧凑，但当旋转角度从360°回绕到0°时，它容易产生纹理过滤伪影。

创建各向异性NDF的常见方法是泛化现有的各向同性NDF。所使用的通用方法可以应用于任何形状不变的各向同性NDF [708]，这是形状不变NDF更可取的另一个原因。回顾一下，各向同性形状不变NDF可以写成以下形式：

```
D(m) = \frac{\chi^+(n \cdot m)}{\alpha^2 (n \cdot m)^4} g \left( \frac{\sqrt{1 - (n \cdot m)^2}}{\alpha (n \cdot m)} \right),
```

其中 *g* 表示一个一维函数，用于表达NDF的形状。各向异性版本为

```
D(m) = \frac{\chi^+(n \cdot m)}{\alpha_x \alpha_y (n \cdot m)^4} g \left( \frac{\sqrt{(\frac{t \cdot m}{\alpha_x})^2 + (\frac{b \cdot m}{\alpha_y})^2}}{(n \cdot m)} \right).
```

参数 \(\alpha_x\) 和 \(\alpha_y\) 分别表示沿 **t** 和 **b** 方向的粗糙度。如果 \(\alpha_x = \alpha_y\)，方程9.50将退化回各向同性形式。

各向异性NDF的 \(G_2\) 掩蔽-阴影函数与各向同性NDF相同，只是传递给 \(\Lambda\) 函数的变量 *a* 的计算方式不同：

```
a = \frac{n \cdot s}{\sqrt{\alpha_x^2 (t \cdot s)^2 + \alpha_y^2 (b \cdot s)^2}},
```

其中（如方程9.37所示）**s** 表示 **v** 或 **l**。

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_365_0.png)

图9.38. 使用各向异性NDF渲染的球体：顶行是Beckmann，底行是GGX。在两行中，\(\alpha_y\) 保持不变，\(\alpha_x\) 从左到右增加。

使用此方法，已为Beckmann NDF推导出各向异性版本，

```
D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})}{\pi \alpha_x \alpha_y (\mathbf{n} \cdot \mathbf{m})^4} \exp \left( - \frac{\frac{(\mathbf{t} \cdot \mathbf{m})^2}{\alpha_x^2} + \frac{(\mathbf{b} \cdot \mathbf{m})^2}{\alpha_y^2}}{(\mathbf{n} \cdot \mathbf{m})^2} \right),
```

和GGX NDF，

```
D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})}{\pi \alpha_x \alpha_y \left( \frac{(\mathbf{t} \cdot \mathbf{m})^2}{\alpha_x^2} + \frac{(\mathbf{b} \cdot \mathbf{m})^2}{\alpha_y^2} + (\mathbf{n} \cdot \mathbf{m})^2 \right)^2}.
```

两者均在图9.38中显示。

参数化各向异性NDF最直接的方法是使用两次各向同性粗糙度参数化，一次用于 \(\alpha_x\)，一次用于 \(\alpha_y\)，但有时也会使用其他参数化。在Disney原则着色模型 [214] 中，各向同性粗糙度参数 \(r\) 与第二个标量参数 \(k_{\text{aniso}}\)（范围为 \([0, 1]\)）相结合。\(\alpha_x\) 和 \(\alpha_y\) 值从这些参数计算得出如下：

```
k_{\text{aspect}} = \sqrt{1 - 0.9 k_{\text{aniso}}},\\
\alpha_x = \frac{r^2}{k_{\text{aspect}}},\\
\alpha_y = r^2 k_{\text{aspect}}.
```

0.9 因子将长宽比限制为 10 : 1。

Imageworks [947] 使用一种不同的参数化，允许任意程度的各向异性：

```
$$\alpha_x = r^2 (1 + k_{aniso}),\\ \alpha_y = r^2 (1 - k_{aniso}).$$
```

### 9.8.2 多次反射表面反射

如前面在第9.7节中所述，微表面BRDF框架不考虑从微表面多次反射（“弹跳”）的光线。这种简化会导致一定的能量损失和过度变暗，尤其是对于粗糙金属 [712]。

Imageworks [947] 使用的一种技术结合了之前工作 [811, 878] 的元素，创建了一个可以添加到BRDF以模拟多次反射表面反射的项：

```
$$f_{ms}(\mathbf{l}, \mathbf{v}) = \frac{\overline{F} R_{sF1}}{\pi(1 - R_{sF1})(1 - \overline{F}(1 - R_{sF1}))}(1 - R_{sF1}(\mathbf{l}))(1 - R_{sF1}(\mathbf{v})),$$
```

其中 $R_{sF1}$ 是 $f_{sF1}$ 的方向反照率（第9.3.3节），$f_{sF1}$ 是将 $F_0$ 设置为1的镜面BRDF项。函数 $R_{sF1}$ 取决于粗糙度 \(\alpha\) 和仰角 \(\theta\)。它相对平滑，因此可以预先数值计算（使用方程9.8或9.9）并存储在一个小的二维纹理中。Imageworks发现 $32 \times 32$ 分辨率就足够了。

函数 $R_{sF1}$ 是半球上 $R_{sF1}$ 的余弦加权平均值。它只取决于 \(\alpha\)，因此可以存储在一维纹理中，或者可以将廉价曲线拟合到数据上。由于 $R_{sF1}$ 关于 \(\mathbf{n}$ 具有旋转对称性，\(\overline{R_{sF1}}\) 可以通过一维积分计算。我们还使用变量替换 \(\mu = \cos \theta\)（参见第312页的方程9.6）：

```
$$\overline{R_{sF1}} = \frac{\int_{\Omega} R_{sF1}(\mathbf{s})(\mathbf{n} \cdot \mathbf{s}) d\mathbf{s}}{\int_{\Omega} (\mathbf{n} \cdot \mathbf{s}) d\mathbf{s}} = \frac{1}{\pi} \int_{\phi=0}^{2\pi} \int_{\mu=0}^{1} R_{sF1}(\mu) \mu d\mu d\phi\\ = 2 \int_{\mu=0}^{1} R_{sF1}(\mu) \mu d\mu.$$
```

最后，\(\overline{F}\) 是菲涅尔项的余弦加权平均值，以相同的方式计算：

```
$$\overline{F} = 2 \int_{\mu=0}^{1} F(\mu) \mu d\mu.$$
```

Imageworks 为方程9.58提供了闭式解，当对 $F$ 使用广义Schlick形式（方程9.18）时：

```
$$\overline{F} = \frac{2p^2 F_{00} + (3p + 1)F_0}{2p^2 + 3p + 1}.$$
```

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_367_0.png)

图9.39. 在所有行中，表面粗糙度从左到右增加。前两行显示金材质。第一行未使用Imageworks多次反射项进行渲染，第二行使用了多次反射项。差异在较粗糙的球体上最明显。接下来的两行显示黑色电介质材料。第三行未使用多次反射项进行渲染，第四行应用了多次反射项。在这里差异更微妙，因为镜面反射率要低得多。（图片由Christopher Kulla [947]提供。）

如果使用原始Schlick近似（方程9.16），则解简化为

\(\overline{F} = \frac{20}{21}F_0 + \frac{1}{21}.\)

在各向异性情况下，Imageworks 在 \(\alpha_x\) 和 \(\alpha_y\) 之间使用中间粗糙度来计算 \(f_{ms}\)。这种近似避免了增加 \(R_{sF1}\) 查找表维度的需求，并且引入的误差很小。

Imageworks多次反射镜面项的结果可以在图9.39中看到。

## 9.9. 次表面散射的BRDF模型

在上一节中，我们讨论了表面或镜面反射。在本节中，我们将讨论问题的另一面，即折射到表面下的光会发生什么。如我们在第9.1.4节中讨论的，这种光会经历散射和吸收的某种组合，并有一部分重新从原始表面发射出来。我们将在此专注于不透明电介质中局部次表面散射（或漫反射表面响应）的BRDF模型。金属无关紧要，因为它们没有任何显著的次表面光相互作用。透明或表现出全局次表面散射的电介质材料将在第14章中介绍。

