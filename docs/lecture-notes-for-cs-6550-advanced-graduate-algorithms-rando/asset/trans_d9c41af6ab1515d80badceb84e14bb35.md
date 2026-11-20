

```
Algorithm 1: Derandomized 0.5-MAX-SAT
input :
Clauses C1, C2, ..., Cm.
output:
Boolean variable assignments x1, x2, ..., xn
1 for i <- 1 to n do
2   Compute E[Y|(X1, X2, ..., X_{i-1}, Xi) = (x1, x2, ..., x_{i-1}, TRUE)] and
E[Y|(X1, X2, ..., X_{i-1}, Xi) = (x1, x2, ..., x_{i-1}, FALSE)];
3   Pick the largest one and assign xi accordingly.
```

## 8.1.3 去随机化

我们可以对该算法进行去随机化，使用确定性赋值来在满足子句的数量上达到相同的保证。

**引理 8.4** 设 k 为任意子句所具有的文字的最小数量。那么算法 1 返回一个赋值，该赋值至少满足 (1 - 2^{-k})m 个子句。

**证明：** E[Y] = 3/8 E[Y|X1 = TRUE] + 1/2 E[Y|X1 = FALSE]。因此，E[Y|X1 = TRUE] 和 E[Y|X1 = FALSE] 都不能小于 E[Y]，且较大者必须满足 E[Y|X1 = x1] >= E[Y]。我们可以继续递归地应用这种条件化，每次都能得到一个至少与前一步期望一样大的期望。这最终给出了 E[Y|(X1, X2, ..., Xn) = (x1, x2, ..., xn)] >= (1 - 2^{-k})m，其中 Y 的值不再是随机的，因为它条件化于所有文字的赋值。最后，根据引理 8.2 的证明，我们有 E[Y] >= (1 - 2^{-k})m。那么这个最终值不能小于 (1 - 2^{-k})m。

## 8.1.4 随机舍入

### 8.1.4.1 整数（线性）规划

回顾一下，线性规划是一种优化问题，其目标是在线性约束下最大化某个线性目标函数。整数线性规划还要求部分或所有决策变量取整数值。

给定 c \in R^n, A \in R^{m \times n}，和 b \in R^m，整数线性规划（ILP）问题可以写成标准形式为

```
max c^T x
s.t. Ax <= b
x >= 0
x \in Z^n
```

### 8.1.4.2 归约

我们将通过从 SAT 进行归约来证明 ILP 是 NP-hard 的。

然而，在进行归约之前，我们将引入一些记号。对于 SAT 实例中的子句 C_j，令 C_j^+ 表示以正形式出现在 C_j 中的变量，C_j^- 表示以负形式出现在 C_j 中的变量。考虑以下示例：

**示例 8.5** 假设我们有一个子句

```
C_1 = x_5 \lor \neg x_3 \lor x_7.
```

那么，C_1^+ = {x_5, x_7} 且 C_1^- = {x_3}。

假设我们有一个由公式 $f$ 给出的 SAT 实例，包含 $n$ 个变量 $x_1, \dots, x_n$ 和 $m$ 个子句 $C_1, \dots, C_m$。我们将 SAT 归约到 ILP 的方式如下：

- 对于每个 SAT 变量 $x_i$，创建一个 ILP 变量 $y_i$。此外，添加约束 $y_i \in [0, 1]$。连同整数性约束，这将强制 $y_i \in \{0, 1\}$。我们将选择额外约束，以便在求解 ILP 时，$y_i = 1$ 对应赋值 $x_i = T$，而 $y_i = 0$ 对应赋值 $x_i = F$。
- 对于每个 SAT 子句 $C_j$，创建一个 ILP 变量 $z_j$。如上所述，添加约束 $z_j \in [0, 1]$，以便 $z_j = 1$ 与子句 $C_j$ 被满足之间，以及 $z_j = 0$ 与子句 $C_j$ 未被满足之间，存在类似的对应关系。
- 对于每个 SAT 子句 $C_j$，添加约束

$$ \sum_{i \in C_j^+} y_i + \sum_{i \in C_j^-} (1 - y_i) \ge z_j. $$

为了看出第三组约束的必要性，我们回到示例 8.5。为了满足子句 $C_1$，我们必须至少有 $x_3 = T, x_3 = F$ 或 $x_7 = T$ 中的一个。使用归约中定义的变量 $y_5, y_3$ 和 $y_7$，这等价于至少有 $y_5 = 1, y_3 = 0$ 或 $y_7 = 1$ 中的一个。此外，$C_j$ 被满足对应于 $z_1 = 1$。第三组约束给出了不等式

$$ y_5 + (1 - y_3) + y_7 \ge z_1, $$

因此 $C_1$ 被满足当且仅当 $y_5 = 1, y_3 = 0$ 或 $y_7 = 1$。否则，它不被满足。

我们已将 SAT 归约到 ILP，这表明 ILP 是 NP-hard 的。为了将我们的 ILP 应用于 MAX-SAT，我们将尝试最大化 $z_1 + \dots + z_m$ 的值，这对应于最大化 $f$ 中被满足的子句数量。因此，我们有以下整数线性规划

```
max $\sum_{j=1}^m z_j$
s.t. $\sum_{i \in C_j^+} y_i + \sum_{i \in C_j^-} (1 - y_i) \ge z_j \quad \forall j \in \{1, \dots, m\}$
$y_i \in [0, 1] \quad \forall i \in \{1, \dots, n\}$
$z_j \in [0, 1] \quad \forall j \in \{1, \dots, m\}$
$y_i \in \mathbb{Z} \quad \forall i \in \{1, \dots, n\}$
$z_j \in \mathbb{Z} \quad \forall j \in \{1, \dots, m\}$
```

求解这个整数线性规划等价于求解 MAX-SAT，因此 MAX-SAT 归约到 ILP。

### 8.1.4.3 算法

我们可以丢弃上述整数规划中的整数性约束，以获得一个线性规划。这个线性规划是我们问题的 LP 松弛。

与整数规划不同，我们可以在多项式时间内求解 LP 松弛，因此我们希望使用 LP 解来找到 ILP 的解（进而为 MAX-SAT 提供一个有效的赋值）。令 $\hat{y}^*, \hat{z}^*$ 表示我们可以找到的 LP 的最优解，令 $y^*, z^*$ 表示我们不知道的 ILP 的最优解。注意，$y^*, z^*$ 是 LP 松弛的可行解，这意味着

$$ \sum_{j=1}^m z_j^* \le \sum_{j=1}^m \hat{z}_j^*. \quad (8.1) $$

也就是说，ILP 最优值最多为 LP 最优值。这就是我们说 LP 是 ILP 的松弛的原因。基于此，我们有以下算法：

```
Algorithm 2: Randomized Rounding
input : MAX-SAT instance f with n variables x1,...,xn and m clauses C1,...,Cm
output: T/F assignment for each xi
1 Formulate the ILP corresponding to f as above;
2 Solve the LP relaxation to obtain an optimal solution y*, z*;
3 for i = 1,...,n do
4 Set xi = T with probability y_i^* and xi = F with probability 1 - y_i^*;
5 Output x1,...,xn;
```

注意，这个算法确实给出了 ILP 的一个可行解，因为我们对每个 xi 的选择等价于设置每个 ILP 变量

$$y_i = \begin{cases} 1, & \text{以概率 } \hat{y}_i^* \\ 0, & \text{以概率 } 1 - \hat{y}_i^*, \end{cases}$$

这是有效的，因为 \(0 \le \hat{y}_i^* \le 1\)。

**定理 8.6** 算法 2 是 MAX-SAT 的 \((1 - 1/e)\)-近似算法。

在证明定理 8.6 之前，我们引入额外的记号。令 W 表示算法输出的赋值所满足的子句数量。对于每个 \(j \in \{1, ..., m\}\)，令

$$W_j = \begin{cases} 1, & \text{如果子句 } C_j \text{ 被满足} \\ 0, & \text{如果子句 } C_j \text{ 未被满足。} \end{cases}$$

注意 \(W = \sum_{j=1}^m W_j$。我们还证明以下初步结果。

**主张 8.7** 设 \(k \ge 1\) 为整数。对于每个 \(\alpha \in [0, 1]\)，

$$1 - \left(1 - \frac{\alpha}{k}\right)^k \ge \alpha \left(1 - \left(1 - \frac{1}{k}\right)^k\right).$$

**主张 8.7 的证明：** 定义 \(f: \mathbb{R} \to \mathbb{R}$ 为

$$f(\alpha) = 1 - \left(1 - \frac{\alpha}{k}\right)^k.$$

注意

$$f''(\alpha) = \frac{-(k-1)}{k} \left(1 - \frac{\alpha}{k}\right)^{k-2} \le 0$$

当 \(\alpha \in [0, 1]$ 时，所以 f 在 \([0, 1]$ 上是凹的。此外，

$$f(0) = 1 - \left(1 - \frac{0}{k}\right)^k = 0$$

和

$$f(1) = 1 - \left(1 - \frac{1}{k}\right)^k = 1 - \left(1 - \frac{1}{k}\right)^k.$$

由于 $\alpha \left(1 - \left(1 - \frac{1}{k}\right)^k\right)$ 在 $[0, 1]$ 上是线性的，并且在端点处等于 $f$，因此当 $\alpha \in [0, 1]$ 时，

$$f(\alpha) = 1 - \left(1 - \frac{\alpha}{k}\right)^k \ge \alpha \left(1 - \left(1 - \frac{1}{k}\right)^k\right)$$

**引理 8.8** 设 $C_j$ 为一个子句，并令 $k$ 表示 $C_j$ 中文字的数量。那么，

$$\mathbb{E}[W_j] \ge \beta_k \hat{z}_j^*.$$

其中

$$\beta_k = 1 - \left(1 - \frac{1}{k}\right)^k.$$

**引理 8.8 的证明：** 考虑 LP 松弛及其解 $\hat{y}^*, \hat{z}^*$。根据可行性，我们有 $0 \le \hat{z}_j^* \le 1$ 和

$$\sum_{i \in C_j^+} \hat{y}_i^* + \sum_{i \in C_j^-} (1 - \hat{y}_i^*) \ge \hat{z}_j^*.$$

根据 AM-GM 不等式，

$$\left[ \prod_{i \in C_j^+} (1 - \hat{y}_i^*) \prod_{i \in C_j^-} \hat{y}_i^* \right]^{1/k} \le \frac{1}{k} \left[ \sum_{i \in C_j^+} (1 - \hat{y}_i^*) + \sum_{i \in C_j^-} \hat{y}_i^* \right] = 1 - \frac{1}{k} \left[ \sum_{i \in C_j^+} \hat{y}_i^* + \sum_{i \in C_j^-} (1 - \hat{y}_i^*) \right] \le 1 - \frac{\hat{z}_j^*}{k}.$$

因此，

$$\prod_{i \in C_j^+} (1 - \hat{y}_i^*) \prod_{i \in C_j^-} \hat{y}_i^* \le \left(1 - \frac{\hat{z}_j^*}{k}\right)^k.$$

因此，

$$\begin{aligned} \mathbb{E}[W_j] &= \text{Pr}(W_j = 1) \\ &= 1 - \prod_{i \in C_j^+} (1 - \hat{y}_i^*) \prod_{i \in C_j^-} \hat{y}_i^* \\ \ge 1 - \left(1 - \frac{\hat{z}_j^*}{k}\right)^k \quad \text{(根据 AM-GM 不等式)} \\ \ge 1 - \left(1 - \frac{1}{k}\right)^k \hat{z}_j^* \quad \text{(根据主张 8.7)} \\ &= \beta_k \hat{z}_j^*. \end{aligned}$$

**定理 8.6 的证明：** 对于每个整数 $k \ge 1$，回顾 $1 - \frac{1}{k} \le e^{-1/k}$，因此

$$\left(1 - \frac{1}{k}\right)^k \le \frac{1}{e}.$$

因此，

$$\beta_k = 1 - \left(1 - \frac{1}{k}\right)^k \ge 1 - \frac{1}{e}.$$

