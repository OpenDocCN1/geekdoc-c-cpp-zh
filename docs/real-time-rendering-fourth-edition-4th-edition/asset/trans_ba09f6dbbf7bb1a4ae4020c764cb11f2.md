
例如，与某个变换对象关联的可能只不过是一个连接矩阵。从连接矩阵中提取各种变换的任务称为矩阵分解。

提取一组变换有很多原因。用途包括：

- 仅提取对象的缩放因子。
- 查找特定系统所需的变换。（例如，某些系统可能不允许使用任意 4 x 4 矩阵。）
- 确定模型是否仅经历了刚体变换。
- 在仅可用对象矩阵的动画中，在关键帧之间进行插值。
- 从旋转矩阵中去除剪切。

我们已经介绍了两种分解，即刚体变换的平移矩阵和旋转矩阵的推导（第 4.1.6 节）以及从正交矩阵推导欧拉角（第 4.2.2 节）。

如我们所见，提取平移矩阵非常简单，只需获取 4 x 4 矩阵最后一列的元素即可。我们还可以通过检查矩阵行列式是否为负数来判断是否发生了反射。要分离出旋转、缩放和剪切，则需要更多努力。

幸运的是，关于此主题有几篇文章，网上也有可用的代码。Thomas [1769] 和 Goldman [552, 553] 各自针对不同类别的变换提出了略有不同的方法。Shoemake [1635] 针对仿射矩阵改进了他们的技术，因为他的算法与参考系无关，并试图分解矩阵以获得刚体变换。

## 4.2.4 绕任意轴旋转

有时，拥有一个绕任意轴旋转实体一定角度的过程很方便。假设旋转轴 r 已归一化，并且需要创建一个绕 r 旋转 α 弧度的变换。

为此，我们首先转换到一个我们希望绕其旋转的轴为 x 轴的空间。这是通过一个称为 M 的旋转矩阵完成的。然后执行实际旋转，并使用 M⁻¹ [314] 转换回来。此过程如图 4.8 所示。

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_95_0.png)

**图 4.8.** 绕任意轴 **r** 旋转，是通过找到由 **r**、**s** 和 **t** 构成的正交标准基来实现的。然后我们将此基与标准基对齐，使 **r** 与 *x* 轴对齐。在该处绕 *x* 轴进行旋转，最后再转换回来。

要计算 M，我们需要找到两个轴，它们既与 r 正交标准，也彼此正交标准。我们专注于寻找第二个轴 s，因为已知第三个轴 t 将是第一个轴和第二个轴的叉积，t = r × s。一种数值稳定的方法是找到 r 的最小分量（按绝对值），并将其设为 0。交换剩下的两个分量，然后对其中第一个取负（实际上，非零分量中的任意一个都可以取负）。在数学上，这表示为 [784]:

$$\bar{\mathbf{s}}=\begin{cases}(0,-r_z,r_y),&\text{if }|r_x|\leq|r_y|\text{ and }|r_x|\leq|r_z|,\\(-r_z,0,r_x),&\text{if }|r_y|\leq|r_x|\text{ and }|r_y|\leq|r_z|,\\(-r_y,r_x,0),&\text{if }|r_z|\leq|r_x|\text{ and }|r_z|\leq|r_y|,
\end{cases}\tag{4.27}$$

$$\mathbf{s}=\frac{\bar{\mathbf{s}}}{\|\bar{\mathbf{s}}\|}.$$

$$\mathbf{t}=\mathbf{r}\times\mathbf{s}.$$

这保证了 $\bar{\mathbf{s}}$ 与 **r** 正交（垂直），且 (**r**, **s**, **t**) 是一个正交标准基。Frisvad [496] 提出了一种代码中没有任何分支的方法，速度更快但精度较低。Max [1147] 和 Duff 等人 [838] 提高了 Frisvad 方法的精度。无论采用哪种技术，这三个向量都用于创建旋转矩阵:

$$\mathbf{M}=\begin{pmatrix}\mathbf{r}^{T}\\\mathbf{s}^{T}\\\mathbf{t}^{T}\end{pmatrix}.\tag{4.28}$$

该矩阵将向量 **r** 变换为 *x* 轴，**s** 变换为 *y* 轴，**t** 变换为 *z* 轴。因此，绕归一化向量 **r** 旋转 $\alpha$ 弧度的最终变换为

$$\mathbf{X}=\mathbf{M}^{T}\mathbf{R}_{x}(\alpha)\mathbf{M}.\tag{4.29}$$

换句话说，这意味着首先我们进行变换使 **r** 成为 *x* 轴（使用 **M**），然后绕此 *x* 轴旋转 $\alpha$ 弧度（使用 $\mathbf{R}_{x}(\alpha)$），最后使用 **M** 的逆矩阵变换回来，在此例中即 **M**$^{T}$，因为 **M** 是正交矩阵。

Goldman [550] 提出了另一种绕任意归一化轴 **r** 旋转 $\phi$ 弧度的方法。在此，我们直接给出他的变换:

$$\mathbf{R}=\begin{pmatrix}\cos\phi+(1-\cos\phi)r_x^2 &(1-\cos\phi)r_xr_y-r_z\sin\phi &(1-\cos\phi)r_xr_z+r_y\sin\phi\\(1-\cos\phi)r_xr_y+r_z\sin\phi &\cos\phi+(1-\cos\phi)r_y^2 &(1-\cos\phi)r_yr_z-r_x\sin\phi\\(1-\cos\phi)r_xr_z-r_y\sin\phi &(1-\cos\phi)r_yr_z+r_x\sin\phi &\cos\phi+(1-\cos\phi)r_z^2\end{pmatrix}.\tag{4.30}$$

在第 4.3.2 节中，我们将介绍另一种使用四元数解决此问题的方法。该节还包含针对相关问题的更高效算法，例如从一个向量旋转到另一个向量。

## 4.3 四元数

虽然四元数早在 1843 年由威廉·罗恩·汉密尔顿爵士作为复数的扩展而发明，但直到 1985 年 Shoemake [1633] 才将其引入计算机图形学领域。四元数用于表示旋转和方向。在多方面，它们优于欧拉角和矩阵。任何三维方向都可以表示为绕特定轴的单次旋转。给定此轴和角度表示，与四元数之间的转换很简单，而欧拉角的双向转换则具有挑战性。四元数可用于方向的稳定且恒定插值，这是欧拉角无法很好实现的。

复数具有实部和虚部。每个部分由两个实数表示，第二个实数乘以 \(\sqrt{-1}\)。同样，四元数有四个部分。前三个值与旋转轴密切相关，旋转角度影响所有四个部分（更多内容见第 4.3.2 节）。每个四元数由四个实数表示，每个实数与不同部分相关联。由于四元数有四个分量，我们选择将其表示为向量，但为了区分它们，我们在它们上加一个帽子：\(\hat{\mathbf{q}}\)。我们从四元数的一些数学背景开始，然后用它来构建各种有用的变换。

### 4.3.1 数学背景

我们从四元数的定义开始。

定义。四元数 \(\hat{\mathbf{q}}\) 可以以下列等价方式定义。

```
\hat{\mathbf{q}} = (\mathbf{q}_v, q_w) = i q_x + j q_y + k q_z + q_w = \mathbf{q}_v + q_w,
\mathbf{q}_v = i q_x + j q_y + k q_z = (q_x, q_y, q_z),
i^2 = j^2 = k^2 = -1, \quad jk = -kj = i, \quad ki = -ik = j, \quad ij = -ji = k.
```

变量 \(q_w\) 称为四元数 \(\hat{\mathbf{q}}\) 的实部。虚部是 \(\mathbf{q}_v\)，而 \(i\)、\(j\) 和 \(k\) 称为虚单位。

对于虚部 \(\mathbf{q}_v\)，我们可以使用所有常规向量运算，例如加法、缩放、点积、叉积等。使用四元数的定义，推导出两个四元数 \(\hat{\mathbf{q}}\) 和 \(\hat{\mathbf{r}}\) 之间的乘法运算

1 公平地说，Robinson [1502] 在 1958 年使用四元数进行刚体模拟。

如下所示。请注意，虚单位的乘法不满足交换律。

### 乘法：

```
\(\hat{\mathbf{q}}' = (i q_x + j q_y + k q_z + q_w)(i r_x + j r_y + k r_z + r_w)\)
\(= i(q_y r_z - q_z r_y + r_w q_z + q_w r_z)\)
\(+ j(q_z r_x - q_x r_z + r_w q_x + q_w r_y)\)
\(+ k(q_x r_y - q_y r_x + r_w q_y + q_w r_z)\)
\(+ q_w r_w - q_x r_x - q_y r_y - q_z r_z\)
\(= (\mathbf{q}_v \times \mathbf{r}_v + r_w \mathbf{q}_v + q_w \mathbf{r}_v, q_w r_w - \mathbf{q}_v \cdot \mathbf{r}_v).\)
```

如该方程所示，我们同时使用叉积和点积来计算两个四元数的乘法。

除了四元数的定义外，还需要加法、共轭、范数和单位元的定义：

### 加法：

```
\(\hat{\mathbf{q}} + \hat{\mathbf{r}} = (\mathbf{q}_v, q_w) + (\mathbf{r}_v, r_w) = (\mathbf{q}_v + \mathbf{r}_v, q_w + r_w).\)
```

### 共轭：

```
\(\hat{\mathbf{q}}^* = (\mathbf{q}_v, q_w)^* = (-\mathbf{q}_v, q_w).\)
```

### 范数：

```
\(n(\hat{\mathbf{q}}) = \sqrt{\mathbf{q} \hat{\mathbf{q}}^*} = \sqrt{\hat{\mathbf{q}}^* \hat{\mathbf{q}}} = \sqrt{\mathbf{q}_v \cdot \mathbf{q}_v + q_w^2}\)
\(= \sqrt{q_x^2 + q_y^2 + q_z^2 + q_w^2}.\)
```

### 单位元：

```
\(\hat{1} = (0, 1).\)
```

当 \(n(\hat{\mathbf{q}}) = \sqrt{\mathbf{q} \hat{\mathbf{q}}^*}\) 被简化时（结果如上所示），虚部相互抵消，只剩下实部。范数有时表示为 \(||\hat{\mathbf{q}}|| = n(\hat{\mathbf{q}})\) [1105]。上述内容的一个结果是，可以推导出乘法逆元，记为 \(\hat{\mathbf{q}}^{-1}\)。逆元必须满足方程 \(\hat{\mathbf{q}}^{-1} * \hat{\mathbf{q}} = \hat{\mathbf{q}} \hat{\mathbf{q}}^{-1} = 1\)（与乘法逆元的常见情况一致）。我们从范数的定义推导出一个公式:

```
\(n(\hat{\mathbf{q}})^2 = \hat{\mathbf{q}} \hat{\mathbf{q}}^* \Longleftrightarrow \frac{\hat{\mathbf{q}} \hat{\mathbf{q}}^*}{n(\hat{\mathbf{q}})^2} = 1.\)
```

这给出了如下所示的乘法逆元:

### 逆元:

```
\(\hat{\mathbf{q}}^{-1} = \frac{1}{n(\hat{\mathbf{q}})^2} \hat{\mathbf{q}}^*.\)
```

逆元的公式使用标量乘法，这是从方程 4.3.1 中看到的乘法推导出的运算：\(s \hat{\mathbf{q}} = (0, s)(\mathbf{q}_v, q_w) = (s \mathbf{q}_v, s q_w)\)，以及 \(\hat{\mathbf{q}} s = (\mathbf{q}_v, q_w)(0, s) = (s \mathbf{q}_v, s q_w)\)，这意味着标量乘法满足交换律：\(s \hat{\mathbf{q}} = \hat{\mathbf{q}} s = (s \mathbf{q}_v, s q_w)\)。
