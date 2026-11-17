

### 算法 5.8：消除 $\lambda$-转换。

```
Input: a $\lambda$-PFA : $(\Sigma, Q, \{q_1\}, \mathbb{F}_P, \delta_P)$ with only one initial state
Output: a $\lambda$-free PFA : $(\Sigma, Q, \{q_1\}, \mathbb{F}_P, \delta_P)$
while there still are $\lambda$-transitions do
  if there exists a $\lambda$-loop $(q, \lambda, q, P)$ then
    for all transitions $(q, a, q') ((a, q') \neq (\lambda, q))$ do
      $\delta_P(q, a, q') \leftarrow \delta_P(q, a, q') \cdot \frac{1}{1 - \delta_P(q, \lambda, q)}$
    end
    $\mathbb{F}_P(q) \leftarrow \mathbb{F}_P(q) \cdot \frac{1}{1 - \delta_P(q, \lambda, q)}$;
    $\delta_P(q, \lambda, q) \leftarrow 0$
  else /* there are no $\lambda$-loops */
    let $(q, \lambda, q_m)$ be a $\lambda$-transition with $m$ maximal;
    foreach $(q_m, \lambda, q_n, P_n$) do /* n < m */
      $\delta_P(q, \lambda, q_n) \leftarrow \delta_P(q, \lambda, q_n) + \delta_P(q, \lambda, q_m) \cdot \delta_P(q_m, \lambda, q_n)$
    end
    foreach $(q_m, a, q_n, P_a)$ do /* $a \in \Sigma$ */
      $\delta_P(q, a, q_n) \leftarrow \delta_P(q, a, q_n) + \delta_P(q, \lambda, q_m) \cdot \delta_P(q_m, a, q_n)$
    end
    $\mathbb{F}_P(q) \leftarrow \mathbb{F}_P(q) + \delta_P(q, \lambda, q_m) \cdot \mathbb{F}_P(q_m)$;
    $\delta_P(q, \lambda, q_m) \leftarrow 0$
  end
end
return $(\Sigma, Q, \{q_1\}, \mathbb{F}_P, \delta_P)$
```

![](img/95878dcde648d53d16168218a2f181c3_112_0.png)

### 图 5.6. 一个 PFA.

因此，算法每一轮中量 \(v(\mathcal{A})\) 都会减小（关于 \(\mathbb{N}^2\) 上的字典序），因为新的 \(\lambda\)-转换仅作为 \((q, \lambda, q_m)\) 和 \((q_m, \lambda, q_n)\) 的组合出现，且 \(n < m\) 与 \(m = \mu(\mathcal{A})\)。

显然，这种情况只能发生有限次，因此算法收敛。

然后我们证明，每一步中 \(v(\mathcal{A})\) 不会增加（关于字典序），且 \(v(\mathcal{A})\) 保持不变的连续步骤只能有有限个。

总之，每一步中以下情况之一成立：

- 一个 \(\lambda\)-环被擦除。此时 \(v(\mathcal{A})\) 保持不变，因为没有引入新的 \(\lambda\)-转换，但 \(\lambda\)-环的数量受 PFA 状态数的限制。因此，在不再有 \(\lambda\)-环之前，只能执行有限次 \(\lambda\)-环消除步骤。
- 一个 \(\lambda\)-转换（非环）被替换。该转换为 \((q, \lambda, q_m, P)\)，且 \(\mu(\mathcal{A}) = m\)。因此，只能引入终止顶点索引小于 \(m\) 的 \(\lambda\)-转换。所以 \(v(\mathcal{A})\) 减小。

同样，显然，如果概率是有理数，它们仍然是有理数。

算法的一次运行。我们假设 \(\lambda\)-PFA 只包含一个初始状态，并如图 5.7(a) 所示。首先，消除状态 \(q_2\) 和 \(q_3\) 处的 \(\lambda\)-环，并更新若干转换（图 5.7(b)）。

\(v(\mathcal{A})\) 的值为 (3, 1)。此时，算法消除转换 \((q_4, \lambda, q_3)\)，因为 \(\mu(\mathcal{A}) = 3\)。得到的 PFA 如图 5.8(a) 所示。\(v(\mathcal{A})\) 的新值为 (2, 3)，在字典序下小于之前的值。

PFA 如图 5.8(b) 所示。\(v(\mathcal{A})\) 的新值为 (2, 2)。然后消除转换 \((q_3, \lambda, q_2)\)，得到如图 5.9(a) 所示的 PFA，其值为

![](img/95878dcde648d53d16168218a2f181c3_113_0.png)

![](img/95878dcde648d53d16168218a2f181c3_114_0.png)

### 图 5.8.

![](img/95878dcde648d53d16168218a2f181c3_114_1.png)

### 图 5.9.

![](img/95878dcde648d53d16168218a2f181c3_114_2.png)

### 图 5.10. 简化后的 PFA.

\(v(\mathcal{A})\) 为 (2, 1)。最后，移除最后一个 \(\lambda\)-转换，结果如图 5.9(b) 所示。此时，由于状态 \(q_2\) 不再可达，自动机可以像图 5.10 所示那样进行剪枝。

### 复杂度问题.

得到的自动机中的状态数与初始自动机相同。转换数受 \(|Q|^2 \cdot |\Sigma|\) 限制。但每次概率相乘都可能导致编码每个概率所需的位数相加。由于一条路径上需要移除的 \(\lambda\)-环数量受 \(n\) 限制，这也对得到的自动机大小给出了多项式上界。

### 结论.

PFA 的自动构建（例如通过并集运算）会导致引入 $\lambda$-转换或多个初始状态。

算法 5.7 和 5.8 移除 $\lambda$-转换，且可以以相对较小的代价构建一个只有一个初始状态的等价 PFA。

应当记住，并非所有非确定性都可以消除，因为已知 PFA 严格强于其确定性对应物（参见命题 5.2.1，第 95 页）。

## 5.3 概率上下文无关文法

也可以为文法添加概率，但复杂度会增加。因此，我们在此仅概述一些较为基础的定义。

### 定义 5.3.1

概率上下文无关文法（PCFG）$G$ 是一个五元组 $< \Sigma, V, R, P, N_1 >$，其中 $\Sigma$ 是一个有限字母表（终结符号），$V$ 是一个有限字母表（变量或非终结符），$R \subset V \times (\Sigma \cup V)^*$ 是一个有限的产生式规则集合，$P : R \rightarrow \mathbb{R}^+$ 是概率函数，而 $N_1 (\in V)$ 是起始符号。

与自动机的情况一样，我们将限制在概率为有理数（在 $\mathbb{Q} \cap [0, 1]$ 中）的情况。

给定一个 PCFG $G`、一个字符串 $w` 和一个最左推导 $d = \alpha_0 \Rightarrow \dots \Rightarrow \alpha_k$，其中

```
$\alpha_0 = N_{i_0} = N_1,$
$\alpha_k = w,$
$\alpha_j = l_j N_{i_j} \gamma$ with $l_j \in \Sigma^*, \gamma \in (\Sigma \cup V)^*$, and $j < k,$
$\alpha_{j+1} = l_j \beta_j \gamma$ with $(N_{i_j}, \beta_j) \in R$
```

我们定义推导 $d` 的权重为：$Pr_{G,d}(w) = \prod_{0 \le j < k} P(N_{i_j}, \beta_j)$，其中 $(N_{i_j}, \beta_j)$ 是用于将 $\alpha_j$ 改写为 $\alpha_{j+1}$ 的规则。请注意，只计算最左推导是至关重要的，以免多次计算同一推导。量 $Pr_{G,d}(w)` 是生成字符串 $w` **并** 使用推导 $d` 进行此操作的概率。

现在对所有（最左）推导求和：$Pr_G(w) = \sum_d Pr_{G,d}(w)$。

### 示例 5.3.1

考虑文法 $G = < \{a, b\}, \{N_1\}, R, P, N_1 >$，其中 $R = \{(N_1, aNb), (N_1, aN_1), (N_1, \lambda)\}$，规则的概率分别为 $P(N_1, \lambda) = \frac{1}{6}$，$P(N_1, aN_1b) = \frac{1}{2}$ 和 $P(N_1, aN_1) = \frac{1}{3}$。

那么字符串 aab 可以通过 $d_1 = N_1 \Rightarrow aNb \Rightarrow aaNb \Rightarrow aab` 和 $d_2 = N_1 \Rightarrow aaN_1 \Rightarrow aaNb \Rightarrow aab` 生成。两个推导的概率均为 $Pr_{G,d}(aab) = \frac{1}{36}$，因此 $Pr_G(aab) = \frac{1}{18}$。

与 PFA 类似，我们可以给出通过动态规划有效对所有路径求和的算法。我们不使用 BACKWARD 和 FORWARD，而是定义 INSIDE 和 OUTSIDE 两个算法，分别计算 $Pr_G(w|N)`，即

### 算法 5.9：INSIDE.

```
Data: A PCFG G = < \Sigma, V, R, P, N_1 > in quadratic normal form, with
V = {N_1, ..., N_{|V|}}, a string x = a_1 a_2 ... a_n,
Result: The probabilities I[i][j][k] = Pr_G(a_j ... a_k | N_i)
for j : 1 <= j <= n do /* Initialise */
    for k : j <= k <= n do
        for i : 1 <= i <= |V| do I[i][j][k] <- 0
    end
end
for (N_i, b) \in R do
    for j : 1 <= j <= n do
        if a_j = b then I[i][j][j] <- P(N_i, b)
    end
end
for m : 1 <= m <= n - 1 do
    for j : 1 <= j <= n - m do
        for k : j <= k <= j + m - 1 do
            for (N_i, N_{i_1} N_{i_2}) \in R do I[i][j][j+m] <-
                I[i_1][j][k] + I[i_2][j][k] * P(N_i, N_{i_1} N_{i_2})
        end
    end
end
return I
```

从非终结符 N 生成字符串 w 的概率，以及从起始符号生成 aNv 的概率 $Pr_G(aNv)`。

请注意，OUTSIDE 算法需要 INSIDE 算法的计算结果。

使用 PCFGs 生成字符串时应当小心：该过程可能会发散。

以文法 G = < a, b, {N_1}, R, P, N_1 > 为例，其规则为 N_1 -> N_1 N_1（概率 1/2）和 N_1 -> a（概率 1/3），如果使用此文法进行生成，虽然一切看起来都很好（很容易验证 Pr(a) = 1/2，Pr(aa) = 1/8 和 Pr(aaa) = 1/16），但生成过程会发散。设 x 为由 G 生成的字符串的估计长度。必须满足以下递归关系：

x = \frac{1}{2} \cdot 2x + \frac{1}{2} \cdot 1

且该方程无解。

换句话说，一旦符号 'N_1' 出现超过两次，那么在此示例中，概率倾向于一个爆炸且非终止的过程。

