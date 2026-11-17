

需要注意的是，在某个字符串在 \(\mathcal{D}'\) 中概率为零，但在 \(\mathcal{D}\) 中不为零的情况下，分母 \(Pr_{\mathcal{D}'}(x)\) 为零。由于它应该用于除以该表达式，Kullback-Leibler 散度为无穷大。这显然是一个关键问题：

- 给可能字符串赋予零概率的模型是不好的。KL 度量告诉我们，这比糟糕更糟，因为无论分布的其余部分是什么样子，惩罚都是无限的，无法补偿。

- 处理这一严重问题的第一种方法是通过平滑：对模型进行泛化，以便为学习阶段未被视为可能的事件赋予（小）概率。关键问题是如何做到这一点，这本身就是一个研究领域。

- 第二种方法是使用不具有 KL 散度缺点的度量。这在理论上是站得住脚的，但同时也没有解决给可能事件赋予零概率的实际问题。

```
\(d_{KL}(\mathcal{D}, \mathcal{D}') = \sum_{x \in \Sigma^*} Pr_{\mathcal{D}}(x) \cdot \log Pr_{\mathcal{D}}(x) - \sum_{x \in \Sigma^*} Pr_{\mathcal{D}}(x) \cdot \log Pr_{\mathcal{D}'}(x), \quad (5.1)\)
```

将 Kullback-Leibler 散度改写为

```
\(d_{KL}(\mathcal{D}, \mathcal{D}') = \sum_{x \in \Sigma^*} Pr_{\mathcal{D}}(x) \cdot \log Pr_{\mathcal{D}}(x) - \sum_{x \in \Sigma^*} Pr_{\mathcal{D}}(x) \cdot \log Pr_{\mathcal{D}'}(x), \quad (5.1)\)
```

可以注意到，第一项是 \(\mathcal{D}\) 的熵，不依赖于 \(\mathcal{D}'\)，第二项是给定 \(\mathcal{D}'\) 时 \(\mathcal{D}\) 的交叉熵。一种解释（来自信息论）是，我们正在测量编码随机消息所需的最优比特数（左侧）与使用分布 \(\mathcal{D}'\) 编码数据时的平均比特数之间的差异。

### 5.4.4 一些性质

- \(L_n (\forall n), L_\infty\) 是度量，即它们符合通常的性质：\(\forall \mathcal{D}, \mathcal{D}', \forall d \in \{L_n, L_\infty\}\),

- 1. \(d(\mathcal{D}, \mathcal{D}') = 0 \Longleftrightarrow \mathcal{D} = \mathcal{D}'\).
- 2. \(d(\mathcal{D}, \mathcal{D}') = d(\mathcal{D}', \mathcal{D})\).
- 3. \(d(\mathcal{D}, \mathcal{D}') + d(\mathcal{D}', \mathcal{D}'') \ge d(\mathcal{D}, \mathcal{D}'')\).

- \(d_{KL}\) 不是一个度量（定义 3.1.1，第 47 页），但可以进行调整以符合这些条件。通常不这样做，因为 \(d_{KL}\) 的非对称性在实际和理论环境中具有重要意义。

它仍然验证了以下性质：\(\forall \mathcal{D}, \mathcal{D}'\),

- 1. \(d_{KL}(\mathcal{D}, \mathcal{D}') \ge 0\).
- 2. \(d_{KL}(\mathcal{D}, \mathcal{D}') = 0 \Longleftrightarrow \mathcal{D} = \mathcal{D}'\).

- 显然 \(\forall \mathcal{D}, \mathcal{D}', L_\infty(\mathcal{D}, \mathcal{D}') \le L_1(\mathcal{D}, \mathcal{D}')\).

- Pinsker 不等式指出：

```
\(d_{KL}(\mathcal{D}, \mathcal{D}') \ge \frac{1}{2 \ln 2} L_1(\mathcal{D}, \mathcal{D}')^2.\)
```

这些不等式帮助我们以以下（非正式）方式对分布之间的距离进行分类：

```
\(d_{log} \lesssim D_{KL} \lesssim L_1 \lesssim \dots \lesssim L_n \lesssim L_{n+1} \lesssim L_\infty.\)
```

这可以读作：

- 从左到右，我们发现的是对概率之间相对差异由最重要到最不重要的距离。越靠右，绝对差异就越重要。
- 如果你想通过“在重要事项上保持接近”的想法来衡量两个分布的接近程度，那么你应该转向上述表达式的右侧。
- 如果你希望所有概率都计入，并且以相对的方式计入，那么你应该使用上述表达式左侧的度量。

或者，我们可以将样本视为随机变量，在这种情况下，我们可以考虑给定大小的样本具有某种属性的概率。并且将使用符号 $Pr_D(f(S_n))$ 来表示属性 \(f\) 在遵循 \(\mathcal{D}\) 采样的大小为 \(n\) 的样本上成立的概率。

**引理 5.4.2** 设 \(\mathcal{D}\) 为 \(\Sigma^*\) 上的任意分布。那么 \(\forall a > 1\)，大小为 \(n\) 的样本 \(S\) 具有

```
$$\mathbf{L}_\infty(\mathcal{D}, \widehat{S}) \le \sqrt{6a(\log n)/n}$$
```

至少为 $4n^{-a}$。

基本上，该引理指出经验分布（在 \(\mathbf{L}_\infty$ 距离下）收敛到真实距离。

## 5.5 计算距离

当我们可以访问分布的模型（自动机）时，在某些情况下可以精确计算距离。这还可以解决另外两个问题：

- 如果我们计算的距离满足条件 $d(x, y) = 0 \iff x = y$ 和 $d(x, y) \ge 0$，那么计算距离可以让我们解决等价问题。
- 由于样本可以轻松由 PFA 表示，我们也可以通过这些技术计算两个样本之间或样本与生成器之间的距离。还可以计算对应于不同统计风险的误差界。

### 5.5.1 计算状态之间的前缀距离

设 \(\mathcal{A}\) 和 \(\mathcal{B}\) 为两个 PFA（无 \(\lambda\)-转换），其中 \(\mathcal{A} = (\Sigma, Q_\mathcal{A}, \mathbb{I}_{\mathcal{P}\mathcal{A}}, \mathbb{F}_{\mathcal{P}\mathcal{A}}, \delta_{\mathcal{P}\mathcal{A}})\) 和 \(\mathcal{B} = (\Sigma, Q_\mathcal{B}, \mathbb{I}_{\mathcal{P}\mathcal{B}}, \mathbb{F}_{\mathcal{P}\mathcal{B}}, \delta_{\mathcal{P}\mathcal{B}})\)，关联概率函数为 \(P_{\mathcal{T}\mathcal{A}}\) 和 \(P_{\mathcal{T}\mathcal{B}}\)。

我们将以标准方式用 \(\mathcal{A}_q$ 表示从 \(\mathcal{A}$ 得到的 PFA，即将状态 \(q$ 作为唯一初始状态。或者，这对应于使用函数 \(\mathbb{I}_{\mathcal{P}\mathcal{A}}(q') = 1$ 和 \(\forall q' \neq q, \mathbb{I}_{\mathcal{P}\mathcal{A}}(q') = 0$。

我们现在定义 \(\eta_q$ 为在 \(\mathcal{A}$ 中到达状态 \(q$ 的概率。计算 \(\eta_q$ 看起来可能很复杂，但并非如此：

\(\eta_q = \mathbb{I}_{\mathcal{P},\mathcal{A}}(q) + \sum_{s \in Q_A} \sum_{a \in \Sigma} \eta_s \cdot \delta_{\mathcal{P},\mathcal{A}}(s, a, q).\)

类似地，我们定义 \(\eta_{qq'}$ 为（用相同字符串）共同到达 \(\mathcal{A}$ 中状态 \(q$ 和 \(\mathcal{B}$ 中状态 \(q'$ 的概率。这意味着对所有可能的字符串和路径求和。幸运的是，递归定义简单得多，并允许通过动态规划进行多项式实现。

通过考虑一方面唯一的零长度前缀 \(\lambda$ 和另一方面通过读取除最后一个字符之外的所有字符，然后读取最后一个字符得到的其他字符串，\(\forall q, q' \in Q_A \times Q_B\),

\(\eta_{qq'} = \mathbb{I}_{\mathcal{P},\mathcal{A}}(q)\mathbb{I}_{\mathcal{P},\mathcal{B}}(q') + \sum_{s \in Q_A} \sum_{s' \in Q_B} \sum_{a \in \Sigma} \eta_{s,s'} \cdot \delta_{\mathcal{P},\mathcal{A}}(s, a, q) \cdot \delta_{\mathcal{P},\mathcal{B}}(s', a, q'). \quad (5.2)\)

上述方程是线性方程组中的一个方程。一个立方算法（在方程和变量的数量上）可以求解这个，即使在处理分数时需要特别小心。在某些情况下，当 PFA 具有相当短的可能字符串时，可以注意到收敛非常快，固定次数的迭代足以紧密逼近不同的值。

我们将在 5.5.3 节中使用此结果来计算 \(\mathbf{L}_2$。

### 5.5.2 计算 KL 散度

我们回顾 KL 散度的第二个定义，并将其调整为两个 DFPAs（公式 5.1）：

\(d_{KL}(\mathcal{A}, \mathcal{B}) = \sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{A}}(x) - \sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(x).\)

由此可知，我们需要知道如何计算 \(\sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(x)$。然后，公式的第一部分可以通过简单地取 \(\mathcal{B} = \mathcal{A}$ 来计算。我们用 \(Pr_{\mathcal{A}}(a|x)$ 表示读取 \(x$ 后读取 \(a$ 的概率，并用 \(Pr_A(\lambda|x)$ 表示读取 \(x$ 后停止的概率。

让我们，在 DFPAs 的情况下，展示我们可以计算 \(\sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(x)$。如果我们取任何字符串 \(x = a_1 \cdots a_n$，我们有 \(\log Pr_{\mathcal{B}}(x) = \sum_{i \in [n]} \log Pr_{\mathcal{B}}(a_i | a_1 \cdots a_{i-1}) + \log Pr_{\mathcal{B}}(\lambda | x)$。因此，每个术语 \(\log Pr_{\mathcal{B}}(a_i)$ 因此出现在每个包含字母 \(a_i$ 的字符串中（每次出现）。因此我们可以因式分解：

\(\sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(x) = \sum_{x \in \Sigma^*} \sum_{a \in \Sigma} Pr_{\mathcal{A}}(xa\Sigma^*) \cdot \log Pr_{\mathcal{B}}(a|x) + \sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(\lambda|x).

