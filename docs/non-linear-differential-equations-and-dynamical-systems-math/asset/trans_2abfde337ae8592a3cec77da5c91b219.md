

![](img/2f28ef3b4818de10a3784331b7d186ff_94_0.png)

图 3.10 一阶微分为精确微分的充分条件的证明使用了斯托克斯定理，该定理指出：连续可微向量的旋度穿过由闭正则曲线或环 $\partial D$ 支持的正则曲面 $D$（面积元素为 $dS_m$）的通量，等于该向量沿边界（弧长为 $ds$，单位切向量为 $T_n$，位移为 $dx_n$）的环量。

## 注释 3.10：积分因子存在的充分条件

关于可积性条件 (3.282)，其必要性已由 (3.281a, b) 证明；对于充分性，将证明如果满足可积性条件，则可以将 $N$ 变量的一阶微分化约为 $N-1$ 变量的一阶微分。应用该过程 $N-2$ 次将得到总是具有积分因子的两变量一阶微分 (3.145a, b)。该过程将通过将三变量一阶微分 (3.271) 化约为两变量一阶微分 (3.145b) 来演示。证明需要以下结果：如果向量 (3.309a) 满足零螺旋性 (3.282) 的可积性条件 (3.309b)，则任何平行向量场 (3.309d) 也满足该条件，其中 $\mu$ 是任何连续可微函数 (3.309e)：

$$X_n \in C^1(R^N): \sum_{m,n,i}^{cyc} X_n (\partial_a X_m - \partial_m X_n) = 0 \Rightarrow$$ (3.309a, b)

$$\mu \in C^1(R^N), \quad Y_n = \mu X_n: \sum_{m,n,i}^{cyc} Y_n (\partial_a Y_m - \partial_m Y_n) = 0.$$ (3.309c-e)

该结果可通过将 (3.309d) 代入 (3.282) 直接证明。或者，注意如果一阶微分 (3.274b) 具有积分因子 $\lambda$，则使用 (3.310a) 的一阶微分：

$$X_n = \mu Y_n, \quad df = \lambda \sum_{n=1}^N X_n dx_n = \lambda \mu \sum_{n=1}^N Y_n dx_n,$$ (3.310a, b)

具有 (3.310b) 的积分因子 $\lambda \mu$。第三种证明来自注意到 (3.310a) 将 (3.274b) 中的 $\lambda$ 替换为 $\lambda \mu$，但由于此项不出现在可积性条件 (3.282) 中，后者保持不变。

由于将 $N$ 变量的一阶微分化约为 $(N-1)$ 变量的方法对所有 $N$ 都相似，该方法通过三变量一阶微分 (3.219) 来演示，其中 $z$ 暂时作为参数，从而将其化约为具有积分因子 $\lambda$ 的两变量一阶微分 (3.311)：

$\lambda(X dx + Y dy) = du(x, y, z).$ (3.311)

由 (3.311) 可知，$u$ 对 $x, y$ 的偏导数由 (3.312a, b) 给出：

$\frac{\partial u}{\partial x} = \lambda X, \quad \frac{\partial u}{\partial y} = \lambda Y; \quad \frac{\partial u}{\partial z} = \lambda Z - v, \quad (3.312a-c)$

如果再次将 $z$ 视为变量，则 $\partial u / \partial z$ 不必与 $\lambda Z$ 重合，即它由一个未确定函数 $v$ 与 (3.312c) 不同。由于系数向量满足可积性条件 (3.282)，乘以积分因子后的系数向量 (3.313a) 也满足该条件，由 (3.312a-c) 导出 (3.313b) $\equiv$ (3.313c)：

$\bar{Y} = \lambda \bar{X} = \left\{ \frac{\partial u}{\partial x'} \frac{\partial u}{\partial y'} \frac{\partial u}{\partial z'} - v \right\} = \nabla u - \bar{e}_z v. \quad (3.313a-c)$

即使不满足可积性条件 (3.314a)，也可由 (3.313c) 得出：

$\bar{X}(\nabla \wedge \bar{X}) = 0: \quad \bar{Y} d\bar{x} = du - v dz, \quad (3.314a, b)$

三变量一阶微分可以写成 (3.314b) 的形式，其中：(i) 导出 (3.268)，即热力学第一定律（子节 9.10-9.11）；以及 (ii) 证明 (3.275a, b)，即连续可微向量场用三个标量势表示（子节 3.9.8-3.9.9）。通过使用可积性条件 (3.234c)，三变量一阶微分可以化约为两变量，如下所示（注释 3.11）。

## 注释 3.11：微分变量数的化约

向量 (3.313c) 可分两步代入可积性条件 (3.234c) (3.315a-c)：

$$\nabla \wedge \tilde{Y} = -\nabla \wedge (\tilde{v}, 0) = \begin{pmatrix} -\frac{\partial v}{\partial y} \\ \frac{\partial v}{\partial x} \\ 0 \end{pmatrix},$$ (3.315a)

$$0 = \tilde{Y} \cdot (\nabla \wedge \tilde{Y}) = -\frac{\partial u}{\partial x} \frac{\partial v}{\partial y} + \frac{\partial u}{\partial y} \frac{\partial v}{\partial x} = - \begin{vmatrix} \partial u / \partial x & \partial u / \partial y \\ \partial v / \partial x & \partial v / \partial y \end{vmatrix}.$$ (3.315b, c)

行列式 (3.315c) 的第一行不为零，因此行列式仅在第二行与第一行成比例时才能为零：

$$\frac{\partial v}{\partial x} = \mu \frac{\partial u}{\partial x}, \frac{\partial v}{\partial y} = \mu \frac{\partial u}{\partial y},$$ (3.316a, b)

这意味着 (3.316c)：

$$dv = \frac{\partial v}{\partial x} dx + \frac{\partial v}{\partial y} dy = \mu du, \mu = \frac{dv}{du},$$ (3.316c, d)

即函数 \(v\) 在 (3.316c, d) 中仅依赖于 \(u\)，并可能依赖于参数 \(z\)。因此：

$$\lambda(X dx + Y dy + Z dz) = du - v dz,$$ (3.317)

其中使用了 (3.312a-c)，这是一个两变量 \(u, z\) 的一阶微分，因此它具有 (3.318a) 的积分因子 \(\eta\)：

$$dw = \eta(du - v dz) = \lambda \eta(X dx + Y dy + Z dz), w(x, y, z) = C,$$ (3.318a-c)

这意味着三变量一阶微分 (3.219) 在 (3.318b) 中具有积分因子 $\lambda \eta$，因此其解为 (3.318c)。证毕。

## 注释 3.12：四变量一阶微分的积分

前面关于可积性条件充分性的证明还提供了一种方法（标准 LXXXV），即通过在 \(N-2\) 步中将其化约为两变量来对 \(N\) 变量的一阶微分进行积分。接下来通过 \(N-2=2\) 步对 \(N=4\) 变量的可积一阶微分进行说明。考虑四变量的一阶微分：

$$(2x_1 + x_2^2 + 2x_1x_4 - x_3) dx_1 + 2x_1x_2 dx_2 - x_1 dx_3 + x_1^2 dx_4 = 0,$$ (3.319)

其系数向量为：

$$\{X_1, X_2, X_3, X_4\} = \{2x_1 + x_2^2 + 2x_1x_4 - x_3, 2x_1x_2, -x_1, x_1^2\};$$ (3.320)

系数向量 (3.320) 的旋度双向量 (3.278c) 为零，因此 (3.319) 是四变量的精确一阶微分。将 \(x_1, x_2\) 作为参数 (3.321a, b)，一阶微分 (3.319) 通过 (3.321c) 化约为两变量 \(x_3, x_4\)：

$$x_1, x_2 = const: \quad 0 = -x_1 dx_3 + x_1^2 dx_4 = du, \quad u \equiv -x_1 x_3 + x_1^2 x_4,$$ (3.321a-d)

并具有积分 (3.321d)。接下来考虑 \(x_1\) 为变量，保持 \(x_2\) 不变 (3.322a) 并导出 (3.322b)：

$$x_2 = const: \quad du = -x_1 dx_3 + x_1^2 dx_4 + (2x_1x_4 - x_3) dx_1,$$ (3.322a, b)

其中前两项与三变量 \(x_1, x_3, x_4\) 的一阶微分 (3.319) 的两项重合：

$$x_2 = const: \quad 0 = (2x_1 + x_2^2 + 2x_1x_4 - x_3) dx_1 - x_1 dx_3 + x_1^2 dx_4,$$ (3.323a, b)

将 (3.322b) 代入 (3.323b) 导出 (3.324a)，其原函数为 (3.324b)：

$$0 = (2x_1 + x_2^2) dx_1 + du = dv, \quad v \equiv u + x_1^2 + x_1 x_2^2.$$ (3.324a, b)

将 (3.324b) 中的所有 \(x_1, x_2, x_3, x_4\) 作为变量导出 (3.325a)：

$$dv = d(u + x_1^2 + x_1 x_2^2) = du + (2x_1 + x_2^2) dx_1 + 2x_1 x_2 dx_2 = 0,$$ (3.325a, b)

通过 (3.322b) 这与 (3.319) 重合，意味着 (3.325b)。由 (3.324b) 和 (3.321d) 得出 (3.326)：

$$C = v = u + x_1^2 + x_1 x_2^2 = x_1^2 + x_1 x_2^2 - x_1 x_3 + x_1^2 x_4,$$ (3.326)

即一阶微分 (3.319) 的解 (3.326)。可以检查 (3.326) 的微分会导回 (3.319)。接下来将对两变量/三变量/多变量的一阶微分的主要结果进行总结（注释 3.13/3.14/3.15）。

