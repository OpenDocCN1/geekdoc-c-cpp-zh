

![](img/5414775b3c1dab235750c9da1042cf00_184_0.png)

图 4.7. 仿射子空间 A 或线性子空间 S 与 f 的水平集相切。

证明。(i) 若 U = S 为线性子空间，则对所有 y ∈ S，有 x + y ∈ S。将其代入 (3.4)，得

∀y ∈ S, ±∇f(x) · y ≥ 0 ⇒ ∇f(x) · y = 0.

反之，有

∇f(x) · x = 0 and ∀y ∈ S, ∇f(x) · y = 0 ⇒ ∀y ∈ S, ∇f(x) · (y - x) = 0 ≥ 0.

(ii) 由于 U = A 为仿射子空间，对所有 y ∈ A 和 α ∈ ℝ，有 αy + (1 - α)x ∈ A 且

α∇f(x) · (y - x) = ∇f(x) · (αy + (1 - α)x - x) ≥ 0

这蕴含 ∇f(x) · (y - x) = 0 对所有 y ∈ A 成立。由于 A 是仿射的，根据第 2 章定理 8.1，S = A - x 是线性子空间，且对所有 s ∈ S，∇f(x) · s = 0。因此，∇f(x) ∈ S⊥。反之，S = A - x 且对所有 y ∈ A，∇f(x) · (y - x) = 0 ≥ 0.

(iii) 若 U = C 为原点处的凸锥，则对所有 y ∈ C，有 x + y ∈ C 且

∀y ∈ C, ∇f(x) · y ≥ 0.

取 y = 2x 和 y = x/2，得

∇f(x) · (2x - x) ≥ 0 and ∇f(x) · (x/2 - x) ≥ 0 ⇒ ∇f(x) · x = 0.

反之，

∀y ∈ C, ∇f(x) · y ≥ 0 and ∇f(x) · x = 0 ⇒ ∀y ∈ C, ∇f(x) · (y - x) ≥ 0.

证明完毕。

### 注释 3.2.

当 U 由以下给出时

{x ∈ ℝ^n : g_j(x) ≤ 0, 1 ≤ j ≤ m}

对于凸（且连续）函数 $g_j : \mathbb{R}^n \to \mathbb{R}, 1 \le j \le m$，则 $U$ 是凸（且闭）集。此外，若目标函数 $f$ 满足定理 3.2 的假设，则条件 (3.4) 是必要且充分的。

从推论的第 (i) 部分，我们得到关于二次目标函数的一个有用的必要充分条件，从而补全了定理 2.2(i)。

### 定理 3.3. 考虑二次函数

$$f(x) \stackrel{\text{def}}{=} \frac{1}{2} Ax \cdot x + b \cdot x + c$$ (3.11)

其中 $A$ 为 $n \times n$ 对称矩阵，$b \in \mathbb{R}^n$，$c \in \mathbb{R}$。以下条件等价：

- (a) $\exists \tilde{x} \in \mathbb{R}^n, f(\tilde{x}) = \inf_{x \in \mathbb{R}^n} f(x)$, (3.12)
- (b) $\inf_{x \in \mathbb{R}^n} f(x) > -\infty$, (3.13)
- (c) $\exists \tilde{x} \in \mathbb{R}^n$ 使得 $A\tilde{x} + b = 0$ 且 $\forall v \in \mathbb{R}^n, Av \cdot v \ge 0$. (3.14) (3.15)

条件 (3.14) 等价于

$$\forall y \in \text{Ker } A, b \cdot y = 0.$$ (3.16)

条件 (3.15) 等价于 $f$ 在 $\mathbb{R}^n$ 上的凸性。

证明。由推论 2.2(i)，(a) $\Longleftrightarrow$ (c)。显然 (c) $\Rightarrow$ (a) $\Rightarrow$ (b)。要证明 (b) $\Rightarrow$ (c)，我们采用反证法。

若 (3.14) 不成立，则 $b \notin \text{Im } A$。由于 $A$ 的像是 $\mathbb{R}^n$ 的线性子空间，故它是闭集。由推论 1 的第 (i) 部分，存在 $\tilde{x} \in \mathbb{R}^n$ 使得

$$0 < \|A\tilde{x} + b\|^2 = \inf_{x \in \mathbb{R}^n} \|Ax + b\|^2$$

$$\forall x \in \mathbb{R}^n, (A\tilde{x} + b) \cdot Ax = 0 \Rightarrow A\tilde{x} + b \in [\text{Im } A]^\perp.$$

取 $n \in \mathbb{N}$，令 $x_n = -n(A\tilde{x} + b)$：

$$f(x_n) = c - n b \cdot (A\tilde{x} + b) + \frac{n^2}{2} A(A\tilde{x} + b) \cdot (A\tilde{x} + b) \underbrace{}_{\in [\text{Im } A]^\perp} = 0$$

$$\Rightarrow f(x_n) = c - n b \cdot (A\tilde{x} + b) = c - n \|A\tilde{x} + b\|^2 \to -\infty$$

当 $n \to +\infty$ 时，因为 $A\tilde{x} + b \neq 0$，这与条件 (3.13) 矛盾。

若条件 (3.15) 不成立，则存在 $w \neq 0$ 使得 $Aw \cdot w < 0$。对每个 $n \in \mathbb{N}$，令 $x_n \doteq \tilde{x} + nw$。那么，当 $n$ 趋于无穷时，

$$f(x_n) = \frac{1}{2} A x_n \cdot x_n + b \cdot x_n + c = f(\tilde{x}) + n(A\tilde{x} + b) \cdot w + \frac{n^2}{2} Aw \cdot w \to -\infty$$

因为 $Aw \cdot w$ 严格为负。这个矛盾得出 (3.15)。

由于 Im A 是闭集，条件 (3.14) 等价于

$$b \in \text{Im } A = (\text{Ker } A)^\perp \Rightarrow \forall w \in \text{Ker } A, \ b \cdot w = 0.$$

最后，根据第 3 章定理 4.3(i)，条件 (3.15) 等价于 $f$ 在 $\mathbb{R}^n$ 上的凸性。

### 例 3.1 (U = S，线性子空间)。

考虑目标函数

$$f(x_1, x_2, x_3) = \frac{1}{2} \left[ (x_1 - 1)^2 + (x_2 - 2)^2 + (x_3 - 3)^2 \right]$$

关于集合进行最小化

$$U = \{(x_1, x_2, x_3) : x_1 + x_2 + x_3 = 0\}.$$

$U$ 是 $\mathbb{R}^3$ 的线性子空间。由于 $f$ 是多项式，它是无穷可微的，其梯度和黑塞矩阵由以下给出

$$\nabla f(x) = \begin{bmatrix} x_1 - 1 \\ x_2 - 2 \\ x_3 - 3 \end{bmatrix} \text{ and } Hf(x) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}.$$

函数 $f$ 在 $\mathbb{R}^3$ 上是严格凸的（参见第 3 章习题 7.2）。由推论 1(i)，$f$ 关于 $U$ 的极小值点 $x = (x_1, x_2, x_3)$（若存在）由以下特征刻画

$$x_1 + x_2 + x_3 = 0$$

以及

$$\begin{cases} \forall y = (y_1, y_2, y_3) \text{ such that } y_1 + y_2 + y_3 = 0 \\ \nabla f(x) \cdot y = (x_1 - 1)y_1 + (x_2 - 2)y_2 + (x_3 - 3)y_3 = 0. \end{cases}$$

通过消去 $x_3$ 和 $y_3$，该条件变为

$$\forall y_1, y_2 \in \mathbb{R}, \quad (x_1 - 1)y_1 + (x_2 - 2)y_2 + (x_1 + x_2 + 3)(y_1 + y_2) = 0.$$

通过因式分解，得

$$\forall y_1, y_2 \in \mathbb{R}, \quad (2x_1 + x_2 + 2)y_1 + (2x_2 + x_1 + 1)y_2 = 0$$

$$\Rightarrow \quad 2x_1 + x_2 + 2 = 0 \text{ and } 2x_2 + x_1 + 1 = 0$$

$$\Rightarrow \quad x_1 = -1, x_2 = 0 \text{ and } x_3 = -x_1 - x_2 = 1.$$

### 例 3.2 (U = A，仿射子空间)。

考虑目标函数

$$f(x_1, x_2, x_3) = \frac{1}{2} \left[ x_1^2 + x_2^2 + x_3^2 \right]$$

$$A = \{(x_1, x_2, x_3) : x_1 + 2x_2 + 3x_3 = 4\}.$$

容易验证 $A$ 是 $\mathbb{R}^3$ 的仿射子空间，且相关的线性子空间是 $S = \{(y_1, y_2, y_3) : y_1 + 2y_2 + 3y_3 = 0\}$。由于 $f$ 是多项式，它是无穷可微的，其梯度和黑塞矩阵由以下给出

$$\nabla f(x) = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} \text{ and } Hf(x) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}.$$

函数 $f$ 在 $\mathbb{R}^3$ 中是严格凸的（参见第 3 章习题 7.2）。由推论 1(ii)，$f$ 关于 $A$ 的所有极小值点 $x = (x_1, x_2, x_3)$（若存在）由以下特征刻画

$$x_1 + 2x_2 + 3x_3 = 4$$

以及

$$\begin{cases} \forall y = (y_1, y_2, y_3) \text{ such that } y_1 + 2y_2 + 3y_3 = 0 \\ \nabla f(x) \cdot y = x_1 y_1 + x_2 y_2 + x_3 y_3 = 0. \end{cases}$$

通过消去 $x_3$ 和 $y_3$，这些条件变为

$$\forall y_1, y_2 \in \mathbb{R}, \quad x_1 y_1 + x_2 y_2 + \frac{1}{9}(4 - x_1 - 2x_2)(-y_1 - 2y_2) = 0.$$

通过因式分解，得

$$\forall y_1, y_2 \in \mathbb{R}, \quad [x_1 - \frac{1}{9}(4 - x_1 - 2x_2)] y_1 + [x_2 - \frac{2}{9}(4 - x_1 - 2x_2)] y_2 = 0$$

$$\Rightarrow x_1 - \frac{1}{9}(4 - x_1 - 2x_2) = 0 \text{ and } x_2 - \frac{2}{9}(4 - x_1 - 2x_2) = 0$$

$$\Rightarrow x_1 - \frac{4}{9} + \frac{1}{9}x_1 + \frac{2}{9}x_2 = 0 \text{ and } x_2 - \frac{8}{9} + \frac{2}{9}x_1 + \frac{4}{9}x_2 = 0$$

$$\Rightarrow -2 + 5x_1 + x_2 = 0 \text{ and } -8 + 2x_1 + 13x_2 = 0$$

$$\Rightarrow x_1 = \frac{2}{7}, \quad x_2 = \frac{4}{7}, \quad x_3 = \frac{6}{7}.$$

### 例 3.3 ($U = C$，原点处的闭凸锥)。

考虑目标函数 $f$ 和锥 $C$：

$$f(x) \stackrel{\text{def}}{=} 2x_1^2 + 4x_2^2 - x_1 - x_2$$ (3.17)

$$C \stackrel{\text{def}}{=} \{(x_1, x_2) \in \mathbb{R}^2 : x_1 \ge 0 \text{ and } x_2 \ge 0\}.$$ (3.18)

由于 $f$ 是多项式，它是无穷可微的，其梯度和黑塞矩阵由以下给出

$$\nabla f(x) = \begin{bmatrix} 4x_1 - 1 \\ 8x_2 - 1 \end{bmatrix} \text{ and } Hf(x) = \begin{bmatrix} 4 & 0 \\ 0 & 8 \end{bmatrix}.$$ (3.19)

函数 $f$ 在 $\mathbb{R}^2$ 上是严格凸的。容易看出集合 $C$ 是原点处的闭凸锥。然后由推论 1(iii)，

$$x_1 \ge 0, \quad x_2 \ge 0$$ (3.20)

$$(4x_1 - 1)x_1 + (8x_2 - 1)x_2 = 0$$ (3.21)

$$\forall y_1 \ge 0, \forall y_2 \ge 0, \quad (4x_1 - 1)y_1 + (8x_2 - 1)y_2 \ge 0.$$ (3.22)

