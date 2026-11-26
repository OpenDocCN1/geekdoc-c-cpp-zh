

以下规则集可从定义中简单推导得出：

### 共轭规则：

```
\((\hat{\mathbf{q}}^*)^* = \hat{\mathbf{q}},\)
\((\hat{\mathbf{q}} + \hat{\mathbf{r}})^* = \hat{\mathbf{q}}^* + \hat{\mathbf{r}}^*,\)
\((\hat{\mathbf{q}}\hat{\mathbf{r}})^* = \hat{\mathbf{r}}^*\hat{\mathbf{q}}^*.\)
```

### 范数规则：

```
\(n(\hat{\mathbf{q}}^*) = n(\hat{\mathbf{q}}),\)
\(n(\hat{\mathbf{q}}\hat{\mathbf{r}}) = n(\hat{\mathbf{q}})n(\hat{\mathbf{r}}).\)
```

### 乘法定律：

### 线性：

```
\(\hat{\mathbf{p}}(s\hat{\mathbf{q}} + t\hat{\mathbf{r}}) = s\hat{\mathbf{p}}\hat{\mathbf{q}} + t\hat{\mathbf{p}}\hat{\mathbf{r}},\)
\((s\hat{\mathbf{p}} + t\hat{\mathbf{q}})\hat{\mathbf{r}} = s\hat{\mathbf{p}}\hat{\mathbf{r}} + t\hat{\mathbf{q}}\hat{\mathbf{r}}.\)
```

### 结合律：

```
\(\hat{\mathbf{p}}(\hat{\mathbf{q}}\hat{\mathbf{r}}) = (\hat{\mathbf{p}}\hat{\mathbf{q}})\hat{\mathbf{r}}.\)
```

单位四元数 \(\hat{\mathbf{q}} = (\mathbf{q}_u, q_o)\) 满足 \(n(\hat{\mathbf{q}}) = 1\)。由此可知，\(\hat{\mathbf{q}}\) 可表示为

```
\(\hat{\mathbf{q}} = (\sin \phi \mathbf{u}_q, \cos \phi) = \sin \phi \mathbf{u}_q + \cos \phi,\)
```

其中 \(\mathbf{u}_q\) 为某个三维向量，且 \(||\mathbf{u}_q|| = 1\)，因为

```
\(n(\hat{\mathbf{q}}) = n(\sin \phi \mathbf{u}_q, \cos \phi) = \sqrt{\sin^2 \phi (\mathbf{u}_q \cdot \mathbf{u}_q) + \cos^2 \phi}\)
\(= \sqrt{\sin^2 \phi + \cos^2 \phi} = 1\)
```

当且仅当 \(\mathbf{u}_q \cdot \mathbf{u}_q = 1 = ||\mathbf{u}_q||^2\)。如下一节所示，单位四元数非常适合以最高效的方式创建旋转和方向。但在此之前，将为单位四元数介绍一些额外运算。

对于复数，二维单位向量可写为 \(\cos \phi + i \sin \phi = e^{i\phi}\)。四元数的等价形式为

```
\(\hat{\mathbf{q}} = \sin \phi \mathbf{u}_q + \cos \phi = e^{\phi \mathbf{u}_q}.\)
```

单位四元数的对数和幂函数源自公式 4.41：

### 对数：

```
\(\log(\hat{\mathbf{q}}) = \log(e^{\phi \mathbf{u}_q}) = \phi \mathbf{u}_q,\)
```

### 幂：

```
\(\hat{\mathbf{q}}^t = (\sin \phi \mathbf{u}_q + \cos \phi)^t = e^{t \phi \mathbf{u}_q} = \sin(t\phi)\mathbf{u}_q + \cos(t\phi).\)
```

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_102_0.png)

图 4.9. 由单位四元数 \(\hat{q} = (\sin \phi u_q, \cos \phi)\) 表示的旋转变换示意图。该变换绕轴 \(u_q\) 旋转 \(2\phi\) 弧度。

## 4.3.2. 四元数变换

我们将研究四元数集的一个子类，即单位长度的四元数，称为*单位四元数*。关于单位四元数最重要的事实是，它们可以表示任何三维旋转，且这种表示极其紧凑简单。

现在我们将描述单位四元数为何对旋转和方向如此有用。首先，将点或向量 \(\mathbf{p} = (p_x, p_y, p_z, p_w)^T\) 的四个坐标放入四元数 \(\hat{p}\) 的分量中，并假设我们有一个单位四元数 \(\hat{q} = (\sin \phi u_q, \cos \phi)\)。可以证明

\(\hat{q}\hat{p}\hat{q}^{-1}\) (4.43)

将 \(\hat{p}\)（因此也是点 p）绕轴 \(u_q\) 旋转角度 \(2\phi\)。注意，由于 \(\hat{q}\) 是单位四元数，\(\hat{q}^{-1} = \hat{q}^*\)。参见图 4.9。

\(\hat{q}\) 的任何非零实数倍数也表示相同的变换，这意味着 \(\hat{q}\) 和 \(-\hat{q}\) 表示相同的旋转。也就是说，对轴 \(u_q\) 和实部 \(q_w\) 取负会创建一个与原四元数旋转完全相同的四元数。这也意味着，从矩阵中提取四元数时可能返回 \(\hat{q}\) 或 \(-\hat{q}\)。

给定两个单位四元数 \(\hat{q}\) 和 \(\hat{r}\)，先对四元数 \(\hat{p}\)（可解释为点 p）应用 \(\hat{q}\)，再应用 \(\hat{r}\) 的连接由公式 4.44 给出：

\(\hat{r}(\hat{q}\hat{p}\hat{q}^*)\hat{r}^* = (\hat{r}\hat{q})\hat{p}(\hat{r}\hat{q})^* = \hat{e}\hat{p}\hat{e}^*\). (4.44)

这里，\(\hat{e} = \hat{r}\hat{q}\) 是表示单位四元数 \(\hat{q}\) 和 \(\hat{r}\) 连接的单位四元数。

### 矩阵转换

由于通常需要组合多个不同的变换，且其中大部分为矩阵形式，因此需要一种方法将公式 4.43 转换为矩阵。四元数 \(\hat{\mathbf{q}}\) 可转换为矩阵 M^q，如公式 4.45 [1633, 1634] 所示：

```
M^q = \left( \begin{array}{ c c c c } 1 - s(q_y^2 + q_z^2) & s(q_x q_y - q_w q_z) & s(q_x q_z + q_w q_y) & 0 \\ s(q_x q_y + q_w q_z) & 1 - s(q_x^2 + q_z^2) & s(q_y q_z - q_w q_x) & 0 \\ s(q_x q_z - q_w q_y) & s(q_y q_z + q_w q_x) & 1 - s(q_x^2 + q_y^2) & 0 \\ 0 & 0 & 0 & 1 \end{array} \right).
```

这里，标量 s = 2/(n(\hat{\mathbf{q}}))^2。对于单位四元数，这简化为

```
M^q = \left( \begin{array}{ c c c c } 1 - 2(q_y^2 + q_z^2) & 2(q_x q_y - q_w q_z) & 2(q_x q_z + q_w q_y) & 0 \\ 2(q_x q_y + q_w q_z) & 1 - 2(q_x^2 + q_z^2) & 2(q_y q_z - q_w q_x) & 0 \\ 2(q_x q_z - q_w q_y) & 2(q_y q_z + q_w q_x) & 1 - 2(q_x^2 + q_y^2) & 0 \\ 0 & 0 & 0 & 1 \end{array} \right).
```

构建四元数后，无需计算三角函数，因此转换过程在实践中很高效。

逆向转换，即从正交矩阵 M^q 到单位四元数 \(\hat{\mathbf{q}}\)，稍微复杂一些。此过程的关键在于公式 4.46 中矩阵的以下差值：

```
m^q_{11} - m^q_{00} = 4q_w q_x, \\ m^q_{02} - m^q_{20} = 4q_w q_y, \\ m^q_{10} - m^q_{01} = 4q_w q_z.
```

这些方程的含义是，如果已知 q_w，则可以计算向量 q_v 的值，从而推导出 \(\hat{\mathbf{q}}\)。M^q 的迹按以下方式计算：

```
tr(M^q) = 4 - 2s(q_x^2 + q_y^2 + q_z^2) = 4 \left( 1 - \frac{q_x^2 + q_y^2 + q_z^2}{q_x^2 + q_y^2 + q_z^2 + q_w^2} \right) \\ = \frac{q_w^2}{q_x^2 + q_y^2 + q_z^2 + q_w^2} = \frac{4q_w^2}{(n(\hat{\mathbf{q}}))^2}.
```

此结果得出单位四元数的以下转换：

```
q_w = \frac{1}{2}\sqrt{tr(M^q)}, \quad q_x = \frac{m^q_{21} - m^q_{12}}{4q_w}, \\ q_y = \frac{m^q_{02} - m^q_{20}}{4q_w}, \quad q_z = \frac{m^q_{10} - m^q_{01}}{4q_w}.
```

为了获得数值稳定的例程 [1634]，应避免除以小数。因此，首先设 t = q_w^2 - q_x^2 - q_y^2 - q_z^2，由此可得

```
m_{00} = t + 2q_w^2, \\ m_{11} = t + 2q_y^2, \\ m_{22} = t + 2q_z^2, \\ u = m_{00} + m_{11} + m_{22} = t + 2q_w^2.
```

这反过来意味着，\(m_{00}\)、\(m_{11}\)、\(m_{22}\) 和 \(u\) 中的最大值决定了 \(q_x\)、\(q_y\)、\(q_z\) 和 \(q_w\) 中哪个最大。如果 \(q_w\) 最大，则使用公式 4.49 来推导四元数。否则，请注意以下关系成立：

```
4q_x^2 = +m_{00} - m_{11} - m_{22} + m_{33},
4q_y^2 = -m_{00} + m_{11} - m_{22} + m_{33},
4q_z^2 = -m_{00} - m_{11} + m_{22} + m_{33},
4q_w^2 = \text{tr}(\mathbf{M}^q).
```

然后使用上述适当方程计算 \(q_x\)、\(q_y\) 和 \(q_z\) 中的最大值，随后使用公式 4.47 计算 \(\hat{\mathbf{q}}\) 的其余分量。Schlier [1588] 提供了一种无分支但使用四个平方根的变体。

### 球形线性插值

球形线性插值是一种操作，给定两个单位四元数 \(\hat{\mathbf{q}}\) 和 \(\hat{\mathbf{r}}\) 以及参数 \(t \in [0, 1]\)，计算一个插值四元数。例如，这对于动画对象很有用。对于插值相机方向则没那么有用，因为相机的“上”向量在插值过程中可能会倾斜，这通常是一种令人不安的效果。

该操作的代数形式由下面的复合四元数 \(\hat{\mathbf{s}}\) 表示：

```
\hat{\mathbf{s}}(\hat{\mathbf{q}}, \hat{\mathbf{r}}, t) = (\hat{\mathbf{r}}\hat{\mathbf{q}}^{-1})^t \hat{\mathbf{q}}.
```

然而，对于软件实现，以下形式更为合适，其中 *slerp* 代表球形线性插值：

```
\hat{\mathbf{s}}(\hat{\mathbf{q}}, \hat{\mathbf{r}}, t) = slerp(\hat{\mathbf{q}}, \hat{\mathbf{r}}, t) = \frac{\sin((1-t)\phi)}{\sin\phi}\hat{\mathbf{q}} + \frac{\sin(t\phi)}{\sin\phi}\hat{\mathbf{r}}.
```

要计算该方程所需的 \(\phi\)，可使用以下事实：\(\cos\phi = q_x r_x + q_y r_y + q_z r_z + q_w r_w\) [325]。对于 \(t \in [0, 1]\)，slerp 函数计算（唯一的）插值四元数，它们共同构成了四维单位球面上从 \(\hat{\mathbf{q}}\)（\(t=0\)）到 \(\hat{\mathbf{r}}\)（\(t=1\)）的最短弧。该弧位于由 \(\hat{\mathbf{q}}\)、\(\hat{\mathbf{r}}\) 和原点所确定的平面与四维单位球面的交点所形成的圆上。图 4.10 对此进行了说明。计算出的旋转四元数围绕固定轴以恒定速度旋转。像 slerp 这样具有恒定速度和零加速度的曲线称为*测地线*曲线 [299]。大圆是球面与该圆的交集，而这样的圆的一部分称为*大圆弧*。

slerp 函数非常适合在两个方向之间进行插值，且表现良好（固定轴，恒定速度）。但情况并非总是如此，当

[^2]: 当且仅当 \(\hat{\mathbf{q}}\) 和 \(\hat{\mathbf{r}}\) 不相对时。

