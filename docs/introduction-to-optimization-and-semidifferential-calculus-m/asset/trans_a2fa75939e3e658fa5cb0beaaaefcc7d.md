

## 6 半可微性与可微性总结

本节总结了本章中介绍的各种半微分和微分。基本概念是半微分 \(df(x; v)\) 和更强的阿达马半微分 \(d_H f(x; v)\)，后者起着核心作用，因为经典微积分的法则对该类函数仍然有效。对 \(v\) 具有线性性时，分别得到加托微分和阿达马微分，以及梯度的概念。

![](img/5414775b3c1dab235750c9da1042cf00_161_0.png)

阿达马半可微性具有等价的路径几何刻画。

![](img/5414775b3c1dab235750c9da1042cf00_161_1.png)

阿达马可微性与弗雷谢可微性一致，并且也具有等价的路径几何刻画。

![](img/5414775b3c1dab235750c9da1042cf00_161_2.png)

上述概念足以解决大多数实际感兴趣的问题。

对于任意函数 \(f : \mathbb{R}^n \to \overline{\mathbb{R}}, \text{dom } f \neq \emptyset\)，将极限替换为下极限和上极限（两者均可取 \(+\infty\) 或 \(-\infty\)），每个半微分都分裂为两个。

$$\underline{d} f(x; v) \stackrel{\text{def}}{=} \liminf_{\substack{\lambda \searrow 0 \\ t \searrow 0}} \frac{f(x+tv) - f(x)}{t}$$
迪尼下半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\underline{d}_H f(x; v) \stackrel{\text{def}}{=} \liminf_{\substack{\lambda \searrow 0 \\ w \to v}} \frac{f(x+tw) - f(x)}{t}$$
阿达马下半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\overline{d} f(x; v) \stackrel{\text{def}}{=} \limsup_{\substack{\lambda \searrow 0 \\ t \searrow 0}} \frac{f(x+tv) - f(x)}{t}$$
迪尼上半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\overline{d}_H f(x; v) \stackrel{\text{def}}{=} \limsup_{\substack{\lambda \searrow 0 \\ w \to v}} \frac{f(x+tw) - f(x)}{t}$$
阿达马上半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\underline{d}_H f(x; v) \leqslant \underline{d} f(x; v) \leqslant \overline{d} f(x; v) \leqslant \overline{d}_H f(x; v).$$

接下来的两个概念要求函数 \(f : \mathbb{R}^n \to \overline{\mathbb{R}}\) 不仅在点 \(x \in \text{dom } f\) 处有限，而且在 \(f\) 的某个邻域 \(V(x)\) 内也有限，以便使 \(f(y+tv) - f(y)\) 形式的项有意义，即 \(y \in \text{int}(\text{dom } f)\)。

$$\underline{d}_C f(x; v) \stackrel{\text{def}}{=} \liminf_{\substack{\lambda \searrow 0 \\ y \to x \\ y \in V(x)}} \frac{f(y+tv) - f(y)}{t}$$
克拉克下半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

$$\overline{d}_C f(x; v) \stackrel{\text{def}}{=} \limsup_{\substack{\lambda \searrow 0 \\ y \to x \\ y \in V(x)}} \frac{f(y+tv) - f(y)}{t}$$
克拉克上半微分
在 \(x \in \text{dom } f\) 处沿方向 \(v\)

当 \(f\) 在 \(x \in \text{dom } f\) 处是 Lipschitz 连续时，六个下/上半微分是有限的，并且

$$\underline{d}_C f(x; v) \leqslant \underline{d}_H f(x; v) \leqslant \underline{d} f(x; v) \leqslant \overline{d} f(x; v) \leqslant \overline{d}_H f(x; v) \leqslant \overline{d}_C f(x; v).$$

最后，我们还包含了方向导数的中间概念：

$$\lim_{t \to 0} \frac{f(x+tv) - f(x)}{t}$$
\(f\) 在 \(x\) 处沿方向 \(v\) 有导数

这意义有限，因为它掩盖了更基本的半微分概念，而且还不是加托微分。

## 7 练习

### 练习 7.1。
证明函数（见图 3.10）

$$f(x, y) \stackrel{\text{def}}{=} \begin{cases} \frac{xy^2}{x^2 + y^4}, & \text{if } x \neq 0 \\ 0, & \text{if } x = 0 \end{cases}$$

![](img/5414775b3c1dab235750c9da1042cf00_163_0.png)

图 3.10. 练习 7.1 的函数。

在 $(x, y) = (0, 0)$ 处是方向可微的，但在 $(x, y) = (0, 0)$ 处既不是加托可微也不是连续的。注意以下性质：

$x < 0 \Rightarrow f(x, y) \le 0 \quad \text{and} \quad x > 0 \Rightarrow f(x, y) \ge 0$  
$f(-x, -y) = -f(x, y) \quad \text{and} \quad f(x, -y) = f(x, y).$

### 练习 7.2。

设 $A : \mathbb{R}^n \to \mathbb{R}^n$ 为线性算子（或一个 $n \times n$ 矩阵），$b \in \mathbb{R}^n$（或一个 $n$ 维向量）。定义  
$f(x) \stackrel{\text{def}}{=} \frac{1}{2}(Ax) \cdot x + b \cdot x, \quad x \in \mathbb{R}^n.$

- (i) 计算 $df(x; v)$（或梯度 $\nabla f(x)$）以及 $d^2 f(x; v; w)$（或黑森矩阵 $Hf(x)$）。  
- (ii) 给出关于 $A, b$ 使 $f$ 为凸函数的必要充分条件。  
- (iii) 给出关于 $A, b$ 使 $f$ 为严格凸函数的必要充分条件。  
- (iv) 与以下矩阵和向量关联的函数 $f$ 是否为凸函数？  
- (a) $A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, b = \begin{bmatrix} -2 \\ 1 \end{bmatrix}$，以及 (b) $A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, b = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$。

### 练习 7.3。

设 $f(x) = |x|^n, x \in \mathbb{R}, n \ge 1$ 为整数。

- (i) 确定使 $f$ 在 $\mathbb{R}$ 上可微的 $n$ 值。
- (ii) 给出 $f$ 在 $x=0$ 处的方向导数作为 $n \ge 1$ 的函数（如果存在）。否则，给出半微分。
- (iii) 确定使 $f$ 在 $\mathbb{R}$ 上为凸函数的 $n \ge 1$ 值。

### 练习 7.4。

给定整数 $n \ge 1$，定义函数 $f : \mathbb{R}^n \to \mathbb{R}$：

$f(x) \stackrel{\text{def}}{=} \sum_{i=1}^n |x_i|.$

- (i) 证明函数 $f$ 在 $\mathbb{R}^n$ 上是凸的且是 Lipschitz 连续的，并给出其半微分 $df(x; u)$ 的表达式。
- (ii) 对于 $n=2$，在点 $x = (1, 1), (0, 1), (1, 0), (0, 0)$ 处计算 $df(x; u)$ 作为 $v = (v_1, v_2)$ 的函数。在哪些情况下 $f$ 是加托可微的？

### 练习 7.5。

证明函数 $f(x) = \sin x + (1 + x)^2$ 在区间 $[0, 1]$ 上是凸的。

![](img/5414775b3c1dab235750c9da1042cf00_165_0.png)

## 第 4 章
最优性条件

### 1 引言

本章介绍了若干一般最优性条件，以刻画关于 $\mathbb{R}^n$ 的子集 $U$ 上半可微或可微目标函数 $f$ 的局部极小值和全局极小值。首先考虑无约束可微情况，包括对称矩阵的最小特征值和最大特征值等几个示例。最后一个示例用于说明关于参数的下确界半可微性的一般定理。然后分别考虑凸 $U$ 和任意 $U$ 的情况。当 $U$ 和 $f$ 都是凸的时，给出必要充分的最优性条件。当 $U$ 为任意集时，需要引入可行方向的切触锥来局部近似 $U$，并得到一个必要的最优性条件。需要一些关于锥和对偶锥的技术结果。将给出由有限个仿射函数约束所指定的集合 $U$ 的对偶锥的刻画。它们将在第 5 章中用于处理等式约束（拉格朗日乘数定理）、不等式约束（卡鲁什-库恩-塔克定理）以及混合锥。

本章结构如下。第 2 节专门讨论 $C^2$ 类目标函数的无约束情况，包含几个示例。特别关注对称矩阵最小特征值和最大特征值的通用示例。当特征值不是单重时，利用第 3 章第 5 节的定理 5.2，给出了其关于参数的半微分的显式表达式。

对于抽象约束集 $U$，我们分两步进行，同时将目标函数的可微性放宽为第 3 章中引入的半可微性形式之一。首先在第 3 节中考虑凸 $U$ 的情况。第 3.2 节给出了凸加托可微目标函数的必要充分条件，第 3.3 节给出了半可微目标函数的条件。最后，第 3.4 节利用下半可微性给出了任意凸函数的必要充分条件。

为处理任意 $U$ 的情况做准备，第 4 节引入了可行方向的概念，即 $U$ 的半切线，它们生成 $U$ 的切触锥。这些锥的性质在第 4.2 节和第 4.3 节中进行研究。第 5 节引入了正交性、转置和对偶锥的概念。

