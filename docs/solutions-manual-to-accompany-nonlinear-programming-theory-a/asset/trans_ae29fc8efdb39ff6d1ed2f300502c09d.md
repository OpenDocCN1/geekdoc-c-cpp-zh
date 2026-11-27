

8.52 为简化记法，令 \( D = D_j \)，且 \( d = D\nabla f(y_j) \)。则 \( y_{j+1} = y_j - \lambda_j d \)，其中 \( \lambda_j \) 沿方向 \( -d \) 最小化 \( f(y_j - \lambda d) \)。请注意

\( f(y_j - \lambda d) = c'(y_j - \lambda d) + \frac{1}{2}(y_j - \lambda d)'H(y_j - \lambda d) \)
\( = \frac{1}{2}\lambda^2 d'Hd - \lambda(c + Hy_j)'d + c'y_j + \frac{1}{2}y_j'Hy_j \)
\( = \frac{1}{2}\lambda^2 d'Hd - \lambda d'D^{-1}d + c'y_j + \frac{1}{2}y_j'Hy_j ,\)

因为 \( (c + Hy_j) = \nabla f(y_j) = D^{-1}d \)，其中 \( D \) 被假设为对称正定。因此，\( \lambda \) 的最小化值由

\( \lambda_j = \frac{d'D^{-1}d}{d'Hd} . \) (1)

接下来，我们考察 \( e(y_{j+1}) \)，其中 \( y^* \) 是 \( f \) 的一个最小化解。

\( 2e(y_{j+1}) = (y_{j+1} - y^*)'H(y_{j+1} - y^*) = (y_{j+1} - y_j)'H(y_{j+1} - y_j) \)
\( + 2(y_{j+1} - y_j)'H(y_j - y^*) + (y_j - y^*)'H(y_j - y^*) \)
\( = \lambda_j^2 d'Hd - 2\lambda_j d'D^{-1}d + 2e(y_j) ,\)

因为 \( (y_{j+1} - y_j) = -\lambda_j d \) 且 \( H(y_j - y^*) = Hy_j + c = D^{-1}d\) 如上所述。因此，

\( \frac{e(y_{j+1})}{e(y_j)} = 1 - \frac{\left[\lambda_j d'D^{-1}d - \lambda_j^2 \left(\frac{1}{2}d'Hd\right)\right]}{e(y_j)} . \) (2)

请注意

\( 2e(y_j) = (y_j - y^*)'H(y_j - y^*) = d'D^{-1}H^{-1}D^{-1}d \) (3) 因为 \(\nabla f(y^*) = Hy^* + c = 0\)，因此 \(H(y_{j+1} - y^*) = c + Hy_j = \nabla f(y_j) = D^{-1}d\)，这得出 \((y_j - y^*) = H^{-1}D^{-1}d\) 或 \((y_j - y^*) = d^T D^{-1} H^{-1}\)。将方程 (1) 和 (3) 代入 (2) 得到

\(e(y_{j+1}) = e(y_j) \left[ 1 - \frac{(d^T D^{-1} d)^2}{(d^T H d)(d^T D^{-1} H^{-1} D^{-1} d)} \right].\) (4)

根据假设，矩阵 \(D\) 是对称正定的。因此，存在一个正交矩阵 \(Q\) 和一个对角正定矩阵 \(P\)（其对角线上为 \(D\) 的特征值的平方根），使得 \(D = QPPQ^T\)。为了以更方便的形式表示方程 (4)，令 \(r \equiv P^{-1}Q^T d\) 且 \(G \equiv PQ^T HQP\)。然后，由于 \(QQ^T = I\)，我们得到

\(d^T D^{-1} d = d^T Q P^{-1} P^{-1} Q^T d = r^T r,\)

\(d^T H d = d^T Q P^{-1} P Q^T H Q P P^{-1} Q^T d = r^T P Q^T H Q P r = r^T G r,\)

且 \(d^T D^{-1} H^{-1} D^{-1} d = r^T P^{-1} Q^T H^{-1} Q P^{-1} r = r^T G^{-1} r,\)

这使我们能够将方程 (4) 改写为

\(e(y_{j+1}) = e(y_j) \left[ 1 - \frac{(r^T r)^2}{(r^T G r)(r^T G^{-1} r)} \right].\)

矩阵 \(G\) 很容易验证为正定，因此可以应用 Kantorovich 不等式（参见练习 8.21 和方程 (8.18)）来得到收敛速率的上界为

\(e(y_{j+1}) \le \frac{(\beta - 1)^2}{(\beta + 1)^2} e(y_j),\)

其中 \(\beta\) 是矩阵 \(G\) 最大特征值与最小特征值之比。

仍需证明矩阵 \(G\) 和 \(DH\) 具有相同的特征值。为此，请注意如果 \(\lambda\) 是 \(DH\) 的一个特征值且 \(x\) 是对应的特征向量，则 \(DHx = \lambda x\)，即 \(QPPQ^T Hx = \lambda x\)，这得出 \(PQ^T HQP z = \lambda z\)，其中 \(z \equiv P^{-1} Q^T x\)。这表明 $Gz = \lambda z$，即 \(\lambda\) 是 \(G\) 的一个特征值。逆命题同样成立。因此，\(\beta = \alpha_j\)，证明完成。

## 9.2 使用二次罚函数，罚问题如下：

PP: Minimize \(\{F_\mu(x) \equiv 2e^{x_1} + 3x_1^2 + 2x_1x_2 + 4x_2^2 + \mu[3x_1 + 2x_2 - 6]^2\}\)。

请注意

\(\nabla F_\mu(x) = \begin{bmatrix} 2e^{x_1} + 6x_1 + 2x_2 + 6\mu[3x_1 + 2x_2 - 6] \\ 2x_1 + 8x_2 + 4\mu[3x_1 + 2x_2 - 6] \end{bmatrix}\)。

因此，当 \(\mu = 10\) 时，我们得到

\(F_\mu(x) \equiv 2e^{x_1} + 3x_1^2 + 2x_1x_2 + 4x_2^2 + 10[3x_1 + 2x_2 - 6]^2\)

和

\(\nabla F_\mu(x) = \begin{bmatrix} 2e^{x_1} + 6x_1(1+3\mu) + 2x_2(1+6\mu) - 36\mu \\ 2x_1(1+6\mu) + 8x_2(1+\mu) - 24\mu \end{bmatrix} = \begin{bmatrix} 2e^{x_1} + 186x_1 + 122x_2 - 360 \\ 122x_1 + 88x_2 - 240 \end{bmatrix}\)。

使用 Fletcher 和 Reeves 的共轭梯度法，以 \(x = (1, 1)^t\) 作为起始解，我们进行以下两次迭代：

### 迭代 1:

\(x^1 = (1, 1)^t, \nabla F_\mu(x^1) = \begin{bmatrix} 2e - 52 \\ -30 \end{bmatrix}, d^1 = -\nabla F_\mu(x^1) = \begin{bmatrix} 52 - 2e \\ 30 \end{bmatrix} = \begin{bmatrix} 46.563436 \\ 30 \end{bmatrix}\)，

步长 \(\lambda\) 作为 \(\min_{\lambda \ge 0} \{F_\mu(x^1 + \lambda d^1)\}\) 的解得到。最优步长由 \(\lambda^* = 0.004\) 给出，这产生新的迭代 $x^2 = x^1 + \lambda^* d^1 = [1.86253744, 1.12]^T$。

### 迭代 2:

$\nabla F_\mu(x^2) = \begin{bmatrix} 3.832776378145 \\ 3.282956768 \end{bmatrix}$。

因此，我们计算

$d^2 = -\nabla F_\mu(x^2) + \alpha_1 d^1, \text{ where } \alpha_1 = \frac{\|\nabla F_\mu(x^2)\|^2}{\|\nabla F_\mu(x^1)\|^2} = 0.0083$。

这给出

$d^2 = \begin{bmatrix} -3.4463 \\ -3.033957 \end{bmatrix}$。

在 \(\lambda \ge 0\) 上最小化 \(F_\mu(x^2 + \lambda d^2)\) 的线搜索问题产生最优步长 \(\lambda^* = 0.0041\)。因此，下一次迭代由

$x^3 = x^2 + \lambda^* d^2 = [1.172123914, 1.107560776]^T$。

我们现在可以重置，并继续（沿 \(d^3 = -\nabla F_\mu(x^3)\) 搜索），直到 \(\left\|\nabla F_\mu\right\|\) 足够小)。

## 9.7

### a. 此处最优性所需的 KKT 条件产生

\(\begin{bmatrix} 3x_1^2 \\ 3x_2^2 \end{bmatrix} - v \begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}\)，即 \(x_1 = \pm \sqrt{v/3}\) 和 \(x_2 = \pm \sqrt{v/3}\)。但是

\(x_1 + x_2 = 1 \Rightarrow x_1 = x_2 = 0.5\) 和 \(v = 3/4\) 产生唯一的 KKT 解，从而提供最优解（因为存在最优解）。因此，\(x^* = (0.5, 0.5)\)。

### b. 考虑 \((x_1, x_2) = (-\gamma \mu, 1)\)，其中 \(\gamma > 0\)。那么罚问题的目标函数值等于 \(-\gamma^3 \mu^3 + 1 + \mu^2 \gamma^2 = \gamma^2 \mu^2 (1 - \gamma) + 1\)，当 \(\gamma \to \infty\) 时，对于任何 \(\mu > 0\)，该值无界下降。因此，对于每个 \(\mu > 0\)，罚问题是无界的。

### c. 定理 9.2.2 要求罚问题对于每个 \(\mu > 0\) 都有最优解，因此此结果不适用于当前问题。

### d. 添加边界后的罚问题如下：

```
Minimize \(x_1^3 + x_2^3 + \mu(x_1 + x_2 - 1)^2\)
subject to \(-1 \le x_1 \le 1, -1 \le x_2 \le 1\)。
```

为方便起见，我们假设 \(\mu > 1\) 足够大。很容易验证，目标函数梯度消失的 KKT 解优于任何 \(x_1\) 或 \(x_2\) 处于其边界上的其他解。由于在此情况下 KKT 条件是最优性所必需的，因此该 KKT 点必须是最优解。为了推导该解，我们考察系统

```
\(\begin{bmatrix} 3x_1^2 + 2\mu(x_1 + x_2 - 1) \\ 3x_2^2 + 2\mu(x_1 + x_2 - 1) \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}.\)
```

用第一个方程减去第二个方程得到 \(x_1^2 = x_2^2\)，即 \(x_1 = \pm x_2\)。但是 \(x_1 = -x_2\) 给出目标值 \(\mu\)，这劣于例如目标值为 1/4 的解 (1/2, 1/2)。因此，在最优性下 \(x_1 = x_2\)，这产生 \(3x_1^2 + 4\mu x_1 - 2\mu = 0\)，或 \(x_1 = x_2 = \frac{-4\mu \pm \sqrt{16\mu^2 + 24\mu}}{6}\)。当 \(\mu\) 足够大时，可行性要求选择 \(+\sqrt{}\)，这产生最优解 \(x = x_\mu\)，由

```
\(x_{\mu 1} = x_{\mu 2} = \frac{-2\mu + \sqrt{4\mu^2 + 6\mu}}{3} = \frac{2\mu}{(2\mu + \sqrt{4\mu^2 + 6\mu})} = \frac{1}{1 + \sqrt{1 + \frac{3}{2\mu}}}.\)
```

给出。因此，当 \(\mu \to \infty\) 时，\((x_{\mu 1}^*, x_{\mu 2}^*) \to (1/2, 1/2)\)，这与部分 (a) 和定理 9.2.2 所期望的一致。

## 9.8

### a. 设 $(a_i, b_i), i=1,...,n$ 表示 $m=4$ 个现有设施的坐标。则问题如下：

- 最小化 $f(x) = \frac{1}{2} \sum_{i=1}^m [(x_1 - a_i)^2 + (x_2 - b_i)^2]$
- 受约束于 $3x_1 + 2x_2 = 6$
- $(x_1, x_2) \ge 0$。

### b. 目标函数的 Hessian 矩阵由 $\begin{bmatrix} m & 0 \\ 0 & m \end{bmatrix}$ 给出，它是正定的。因此，$f$ 是严格凸的。

### c. 设 $(u_1, u_2, v)$ 分别为与约束 $x_1 \ge 0, x_2 \ge 0$ 和 $3x_1 + 2x_2 = 6$（均乘以 \(-1\) 以便以标准形式书写）相关的拉格朗日乘数，我们得到以下 KKT 条件系统，其中 \(m=4\)：
- $mx_1 - \sum_{i=1}^m a_i - u_1 - 3v = 0$
- $mx_2 - \sum_{i=1}^m b_i - u_2 - 2v = 0$
- $3x_1 + 2x_2 = 6$
- $(x_1, x_2) \ge 0, (u_1, u_2) \ge 0$
- $u_1 x_1 = u_2 x_2 = 0$。

该系统产生唯一解 \(u_1 = u_2 = 0, (x_1, x_2) = (\frac{9}{26}, \frac{129}{52})\)，且 \(v = \frac{19}{13}\)。由于在此情况下 KKT 条件是充分（且必要）的，因此这是一个最优解。

### d. 二次罚函数方法产生以下罚问题：
PP($\mu$) : Minimize \(\{ \frac{1}{2} \sum_{i=1}^m [(x_1 - a_i)^2 + (x_2 - b_i)^2] + \frac{1}{2} \mu \left[ (3x_1 + 2x_2 - 6)^2 + \sum_{j=1}^2 \max^2(0, -x_j) \right] \},

