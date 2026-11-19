

我们可以将这些结果总结如下：

要么 $[T]_{ST} = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$，要么 $[T]_{ST} = \begin{bmatrix} a & b \\ b & -a \end{bmatrix}$。

请注意，上述任一形式的矩阵都是正交矩阵（验证 $A^T A = I$），因此（根据推论 5.1）我们得到了 $\mathbb{R}^2$ 上所有正交线性算子的完整列表。另请注意，

$\left| \begin{matrix} a & -b \\ b & a \end{matrix} \right| = 1$ 而 $\left| \begin{matrix} a & b \\ b & -a \end{matrix} \right| = -1$，

因为 $a^2 + b^2 = 1$。此外，$a^2 + b^2 = 1$ 意味着 $[a, b]$ 位于单位圆上，因此我们可以找到 $0 \le \theta < 2\pi$ 使得 $a = \cos \theta$ 且 $b = \sin \theta$。故，

要么 $[T]_{ST} = \begin{bmatrix} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{bmatrix}$，要么 $[T]_{ST} = \begin{bmatrix} \cos \theta & \sin \theta \\ \sin \theta & -\cos \theta \end{bmatrix}$。

我们将这些矩阵分别称为类型 I 和类型 II。我们现在将对这两个算子中的每一个获得几何解释。我们现在表明，类型 I 矩阵对应于 $\mathbb{R}^2$ 绕角度 $\theta$ 的逆时针旋转。确实，对于任意 $v = [a, b] \in \mathbb{R}^2$，$v$ 与 $T(v)$ 之间的较小角度为

\cos^{-1} \left( \frac{v \cdot T(v)}{|v| |T(v)|} \right) = \cos^{-1} \left( \frac{v \cdot T(v)}{|v|^2} \right)
= \cos^{-1} \left( \frac{[a, b] \cdot \begin{bmatrix} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{bmatrix} \begin{bmatrix} a \\ b \end{bmatrix}}{|v|^2} \right)
= \cos^{-1} \left( \frac{[a, b] \cdot [a \cos \theta - b \sin \theta, a \sin \theta + b \cos \theta]}{a^2 + b^2} \right)
= \cos^{-1} \left( \frac{(a^2 + b^2) \cos \theta}{a^2 + b^2} \right) = \cos^{-1} (\cos \theta) = \begin{cases} \theta, & \text{if } 0 \le \theta \le \pi \\ 2\pi - \theta, & \text{if } \pi < \theta < 2\pi \end{cases}

我们指出，在附录 B 中，我们表明任何将 $\mathbb{R}^2$ 绕角度 $\theta$ 逆时针旋转的线性算子的矩阵表示都具有这种形式

$\begin{bmatrix} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{bmatrix}$。

我们现在表明，类型 II 的矩阵对应于 $\mathbb{R}^2$ 关于过原点且与正 $x$ 轴成 $\theta/2$ 角的直线的反射。确实，这样的过原点的直线斜率为 $\sin(\theta/2)/\cos(\theta/2)$。我们引用附录 B 中证明的结果，该结果指出任何将 $\mathbb{R}^2$ 关于直线 $y=mx$ 反射的线性算子都有如下形式

\[ \begin{bmatrix} \frac{1-m^2}{1+m^2} & \frac{2m}{1+m^2} \\ \frac{2m}{1+m^2} & -\frac{1-m^2}{1+m^2} \end{bmatrix} \]

请注意，

\(\frac{1-m^2}{m^2+1} = \frac{1 - (\sin(\theta/2)/\cos(\theta/2))^2}{(\sin(\theta/2)/\cos(\theta/2))^2 + 1} = \frac{1 - (\sin(\theta/2)/\cos(\theta/2))^2}{(\sin(\theta/2)/\cos(\theta/2))^2 + 1} \cdot \frac{\cos^2(\theta/2)}{\cos^2(\theta/2)} = \frac{\cos^2(\theta/2) - \sin^2(\theta/2)}{\sin^2(\theta/2) + \cos^2(\theta/2)} = \frac{\cos \theta}{1} = \cos \theta.\)

同样，可以证明 \(\frac{2m}{1+m^2} = \sin \theta\)。因此，我们已经表明类型 II 的矩阵与关于直线 \(y=mx\) 的反射具有相同的形式。

### 示例 5.14

让我们将这些旋转和反射应用于特定图形，即字母 \(T\)（参见图 5.1）。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_301_0.png)

图 5.1 xy平面中的字母 T。

- 1. 我们首先将字母 T 旋转 30°。我们将做的是旋转图形上的四个指示点，然后连接这些点。首先，我们计算合适的算子

\[ [T]_{ST} = \begin{bmatrix} \cos 30^\circ & -\sin 30^\circ \\ \sin 30^\circ & \cos 30^\circ \end{bmatrix} = \begin{bmatrix} \sqrt{3}/2 & -1/2 \\ 1/2 & \sqrt{3}/2 \end{bmatrix} \]

因此，

T[2, 2] = \begin{bmatrix} \sqrt{3}/2 & -1/2 \\ 1/2 & \sqrt{3}/2 \end{bmatrix} \begin{bmatrix} 2 \\ 2 \end{bmatrix} = \begin{bmatrix} \sqrt{3} - 1 \\ 1 + \sqrt{3} \end{bmatrix} \approx [0.7, 2.7].

T[-2, 2] = \begin{bmatrix} \sqrt{3}/2 & -1/2 \\ 1/2 & \sqrt{3}/2 \end{bmatrix} \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} -\sqrt{3} - 1 \\ -1 + \sqrt{3} \end{bmatrix} \approx [-2.7, -0.3].

T[0, 2] = \begin{bmatrix} \sqrt{3}/2 & -1/2 \\ 1/2 & \sqrt{3}/2 \end{bmatrix} \begin{bmatrix} 0 \\ 2 \end{bmatrix} = \begin{bmatrix} -1 \\ \sqrt{3} \end{bmatrix} \approx [-1.1, 1.7].

T[0, -2] = \begin{bmatrix} \sqrt{3}/2 & -1/2 \\ 1/2 & \sqrt{3}/2 \end{bmatrix} \begin{bmatrix} 0 \\ -2 \end{bmatrix} = \begin{bmatrix} 1 \\ -\sqrt{3} \end{bmatrix} \approx [1, -1.7].

旋转后的图像见图 5.2。

- 2. 现在让我们将字母 T 关于与正 x 轴成 30° 角的直线进行反射。同样，我们计算

\[ [T]_{ST} = \begin{bmatrix} \cos 60^\circ & \sin 60^\circ \\ \sin 60^\circ & -\cos 60^\circ \end{bmatrix} = \begin{bmatrix} 1/2 & \sqrt{3}/2 \\ \sqrt{3}/2 & -1/2 \end{bmatrix} \]

因此，

T[2, 2] = \begin{bmatrix} 1/2 & \sqrt{3}/2 \\ \sqrt{3}/2 & -1/2 \end{bmatrix} \begin{bmatrix} 2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 + \sqrt{3} \\ \sqrt{3} - 1 \end{bmatrix} \approx [2.7, 0.7].

T[-2, 2] = \begin{bmatrix} 1/2 & \sqrt{3}/2 \\ \sqrt{3}/2 & -1/2 \end{bmatrix} \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} -1 + \sqrt{3} \\ -1 - \sqrt{3} \end{bmatrix} \approx [0.7, -2.7].

T[0, 2] = \begin{bmatrix} 1/2 & \sqrt{3}/2 \\ \sqrt{3}/2 & -1/2 \end{bmatrix} \begin{bmatrix} 0 \\ 2 \end{bmatrix} = \begin{bmatrix} \sqrt{3} \\ -1 \end{bmatrix} \approx [1.7, -1].

T[0, -2] = \begin{bmatrix} 1/2 & \sqrt{3}/2 \\ \sqrt{3}/2 & -1/2 \end{bmatrix} \begin{bmatrix} 0 \\ -2 \end{bmatrix} = \begin{bmatrix} -\sqrt{3} \\ 1 \end{bmatrix} \approx [-1.7, 1].

反射后的图像见图 5.3。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_303_0.png)

图 5.2 字母 T 在 xy 平面上逆时针旋转 30°。

我们指出，可以证明 3 x 3 正交矩阵 A 有三种类型：要么 |A| = 1 且 A 对应于关于过原点的直线的 R^n 旋转，要么 |A| = -1 且 A 对应于关于过原点的超平面的反射，或者关于过原点的直线的旋转后跟随关于与该直线垂直的过原点的超平面的反射（称为旋转反射）。随着维度的提高，分类变得更加复杂。

## 练习

- 1. 按照本节示例 5.14 的所有步骤，计算字母 T 的以下变换：
  - a. 旋转 120°。
  - b. 关于 60° 的反射。

- 2. 设 V 为任意内积空间。证明如果 T ∈ L(V) 是正交的，则 v ⊥ w 意味着对于所有 v, w ∈ V，T(v) ⊥ T(w)。

- 3. 设 V 为任意内积空间。证明如果 T ∈ L(V) 是正交的，则对于所有 v, w ∈ V，T(v) 和 T(w) 之间的较小角度等于 v 和 w 之间的较小角度。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_304_0.png)

图 5.3 字母 T 关于与正 x 轴成 30° 角的直线的反射。

- 4. 设 V 为任意内积空间。证明如果 T ∈ L(V) 是正交的，则对于所有 v, w ∈ V，T(v) 和 T(w) 之间的距离等于 v 和 w 之间的距离。

- 5. 证明定理 5.3 的部分 a。

- 6. 证明定理 5.2。

## 5.4 应用：QR 分解

我们已经在 2.11 节中看到矩阵分解/分解在线性代数中起着重要作用。在本节中，我们介绍另一种在数值线性代数中有用的分解，称为 QR 分解。与 LU 分解一样，QR 分解也可以用于加速求解线性系统、求逆矩阵或计算其行列式。此外，它还可以通过一种称为 QR 算法的迭代算法用于求解矩阵的特征值。

### 示例 5.15

下面我们表示 A = QR，其中 Q 是正交矩阵，R 是上三角矩阵。很快，我们将看到执行此分解的算法。

