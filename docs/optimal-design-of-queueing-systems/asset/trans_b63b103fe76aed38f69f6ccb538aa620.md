

### 引理 6.13 在假设 1 和 2 下，对于任何 \(\alpha \ge 0\)，设施 \(j\) 的拉格朗日极大化问题的最优对 \((\lambda_j(\alpha), \mu_j(\alpha))$，

$$
\max_{\{\lambda_j, \mu_j\}} B_j(\lambda_j, \mu_j; \alpha) := \alpha \lambda_j - \lambda_j G_j(\lambda_j, \mu_j) - c_j(\mu_j)
\quad \text{s.t.} \quad 0 \le \lambda_j \le \lambda, \quad \mu_j > \lambda_j,
$$

要么是 \((0,0)\)，要么是 \((\lambda, \mu_j(\lambda))$。

其余部分是找到一个 \(\alpha$ 的值，使得这些拉格朗日问题的解共同满足约束 \(\sum_{j \in J} \lambda_j = \lambda$。根据引理 6.13，当且仅当存在某个 \(j \in J$ 使得 \(\lambda_j = \lambda$，且对于 \(k \neq j$ 有 \(\lambda_k = 0$ 时，才会发生这种情况。

因此我们有以下定理。

### 定理 6.14 在假设 1 和 2 下，对于固定总到达率的问题，社会最优的到达率和服务率分配将所有流量分配给一个设施（设施主导）。

哪个设施 \(j$ 占主导地位当然取决于 \(\lambda$ 的值。由于所涉函数的连续性，对于每个设施 \(j$，存在一个（可能为空的）\(\lambda$ 值区间，在该区间内设施 \(j$ 占主导地位。所有此类区间的集合构成了 \(\lambda$ 可能取值区间 \([0, \infty)$ 的一个划分。

以下示例说明了这一现象。

### 示例：具有线性等待和服务成本的 M/M/1 设施。

考虑一个由 \(n$ 个并行设施组成的系统，其中设施 \(j \in J = \{1, \dots, n\}$ 在稳态下作为 \(M/M/1$ 排队系统运行，具有可变到达率 \(\lambda_j$ 和可变服务率 \(\mu_j$。设施 \(j$ 每位客户每单位时间的等待成本为 \(h_j$，因此

$$
G_j(\lambda_j, \mu_j) = \frac{h_j}{\mu_j - \lambda_j}, \quad 0 \le \lambda_j < \mu_j.
$$

每个设施 \(j \in J$ 的服务成本函数是线性的：

$$
c_j(\mu_j) = c_j \cdot \mu_j, \quad \mu_j \ge 0.
$$

我们在第 1 章第 1.3 节中分析了该模型的单设施版本。

对于该模型，设施 \(j$ 的拉格朗日极大化问题形式如下

$$
\max_{\{\lambda_j, \mu_j\}} B_j(\lambda_j, \mu_j; \alpha) := \alpha \cdot \lambda_j - \frac{\lambda_j h_j}{\mu_j - \lambda_j} - c_j \cdot \mu_j
\quad \text{s.t.} \quad 0 \le \lambda_j \le \lambda, \quad \mu_j > \lambda_j.
$$

对于给定的 \(\alpha$，我们有

$$
B_j(\lambda, \mu_j(\lambda); \alpha) = (\alpha - c_j)\lambda - 2\sqrt{\lambda h_j c_j},
$$

由此可得

$$
\lambda_j(\alpha) = \begin{cases} 0 & , \text{if } \alpha \le c_j + 2\sqrt{h_j c_j / \lambda} \\ \lambda & , \text{if } \alpha > c_j + 2\sqrt{h_j c_j / \lambda} \end{cases} .
$$

将 \(\alpha$ 作为 \(\lambda$ 的函数，定义

$$
\alpha_k(\lambda) := c_k + 2\sqrt{h_k c_k / \lambda} , \quad k \in J ,
$$

以及

$$
j(\lambda) := \arg \min_{\{k \in J\}} \alpha_k(\lambda) .
$$

那么，在所有设施 \(k \in J$ 中，设施 \(j = j(\lambda)$ 在被分配总到达率 \(\lambda$ 时达到最小总成本。即，\(C_j(\lambda) = \min_{k \in J} C_k(\lambda)$，其中

$$
C_k(\lambda) := c_k \lambda + 2\sqrt{\lambda h_k c_k} = \lambda \alpha_k(\lambda) , \quad k \in J .
$$

对于给定的 \(\lambda$，令 \(j = j(\lambda)$。社会最优到达率 \(\lambda_k^*, k \in J$ 由以下给出

$$
\lambda_j^* = \lambda ; \quad \lambda_k^* = 0 , k \neq j .
$$

社会最优服务率为

$$
\mu_j^* = \mu_j(\lambda) = \lambda + \sqrt{\lambda h_j / c_j} ; \quad \mu_k^* = 0 , k \neq j .
$$

\(\lambda$ 的值如何影响哪个设施占主导地位？对于特定的 \(\lambda$ 值，设施 \(j$ 占主导地位于设施 \(k$ 当且仅当 \(\alpha_j < \alpha_k$。（注意，此处我们以严格意义限定主导地位。）由此可得

- 1. 如果 \(c_j < c_k$ 且 \(h_j c_j < h_k c_k$，则对于所有 \(\lambda > 0$，设施 \(j$ 占主导地位于设施 \(k$。

- 2. 如果 \(c_j > c_k$ 且 \(h_j c_j < h_k c_k$，则

  当 \(0 < \lambda < 4 \left( \frac{\sqrt{h_k c_k} - \sqrt{h_j c_j}}{c_j - c_k} \right)^2$ 时，设施 \(j$ 占主导地位于设施 \(k$；

  当 \(\lambda > 4 \left( \frac{\sqrt{h_k c_k} - \sqrt{h_j c_j}}{c_j - c_k} \right)^2$ 时，设施 \(k$ 占主导地位于设施 \(j$。

图 6.5 说明了三个并行设施的主导关系，参数如下

| 设施 | c | h |
|----------|---|---|
| 1 | 10 | 90 |
| 2 | 20 | 20 |
| 3 | 30 | 30 |

## 6.3.2.3 可变总到达率：设施主导

现在让我们回到总到达率 \(\lambda$ 为可变的社会优化问题。在本节中，我们再次做出假设 1 和 2。

![](img/704c4163085b3594b6cf3b05535f948a_278_0.png)

图 6.5 作为 \(\lambda$ 函数的设施主导

回顾该问题的一般形式为：

$$
\max_{(\lambda_j, \mu_j)} \quad U(\lambda) - \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j))
$$
$$
\text{s.t.} \quad \sum_{j \in J} \lambda_j = \lambda,
$$
$$
0 \le \lambda_j < \mu_j, \quad j \in J.
$$
(6.85)

现在，对于任何特定的 \(\lambda$ 值（当然包括社会最优值），设施到达率 \(\{\lambda_j, j \in J\}$ 必须在 \(\lambda$ 固定为该值时最大化上述目标函数。也就是说，它们必须是前一节讨论的问题的最优解，该问题形式如下：

$$
\min_{\{\lambda_j, \mu_j\}} \quad \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j))
$$
$$
\text{s.t.} \quad \sum_{j \in J} \lambda_j = \lambda,
$$
$$
0 \le \lambda_j \le \lambda, \quad j \in J.
$$
(6.86)

但我们已经表明（参见定理 6.14），该问题的一个最优解表现出设施主导；即，存在某个 \(j \in J$ 使得对于 \(k \neq j$ 有 \(\lambda_j = \lambda_k = 0$。根据上述推理，对于可变总到达率的问题也将如此，因此我们有以下定理。

### 定理 6.15 在假设 1 和 2 下，对于可变总到达率的问题，社会最优的到达率和服务率分配将所有流量分配给一个设施（设施主导）。

考虑一个特定的设施 \(j$。如前一节所观察到的，设施 \(j$ 将在一段（可能为空的）\(\lambda$ 值区间 \([\underline{\lambda}_j, \overline{\lambda}_j]$ 上占主导地位，其中 \(\underline{\lambda}_j \le \overline{\lambda}_j$。在这段区间内，社会优化问题的目标是最大化 \(U(\lambda) - C_j(\lambda)$，其中 \(j \in J$。

$$
C_j(\lambda) := \min_{\mu_j > \lambda} \{ \lambda G_j(\lambda, \mu_j) + c_j(\mu_j) \}, \lambda \ge 0.
$$ (6.87)

由于 \(C_j(\lambda)$ 是凹函数（参见第 6.3.2.1 节），函数 \(U(\lambda) - C_j(\lambda)$ 可能不是凹函数。事实上，当效用函数为线性时，即 \(U(\lambda) = r \cdot \lambda$，它可能是凸函数。因此，\(U(\lambda) - C_j(\lambda)$ 在区间 \([\underline{\lambda}_j, \overline{\lambda}_j]$ 上的最大值可能出现在端点之一，或出现在区间内部满足最优条件

$$
U(\lambda) = C_j'(\lambda) ,
$$

的某点。（可能存在多个这样的点。）

遵循上述观察所暗示的方法，在没有对所涉函数施加额外条件的情况下，没有简单的方法来求解社会优化问题。必须确定每个设施 \(j$ 占主导地位的区间 \([\underline{\lambda}_j, \overline{\lambda}_j]$，然后在每个这样的区间上找到 \(\lambda$ 的最优值，正如我们所指出的，这可能需要比较多个候选解。

另一种方法是首先为每个设施 \(j$ 求解一个单独的优化问题，其中寻求使以下单设施问题中的目标函数达到最大的对 \((\lambda_j, \mu_j)$：

$$
\max_{\lambda_j, \mu_j} \mathcal{U}_j(\lambda_j, \mu_j) := U(\lambda_j) - \lambda_j G_j(\lambda_j, \mu_j) - c_j(\mu_j)
\quad \text{s.t. } 0 \le \lambda_j \le \mu_j .
$$

我们在第 5 章第 5.5.2 节中讨论了此形式的问题。在那里我们看到，必要的 KKT 条件可能存在多个解，因此我们必须比较目标函数 \(\mathcal{U}_j(\lambda_j, \mu_j)$ 在各解处的值，以确定哪一个是全局最优的。

令 \((\lambda_j^*, \mu_j^*)$ 表示上述问题的全局最优对。那么，为了找到多设施问题的社会最优分配 \((\lambda^*, \lambda_k^*, \mu_k^*, k \in J)$，我们必须确定使

$$
\max_{\{j \in J\}} \mathcal{U}_j(\lambda_j^*, \mu_j^*) .
$$

达到最大值的设施 \(j$。这就是主导设施，社会最优解由以下给出

$$
\lambda_j^* = \lambda_j^*, \mu_j^* = \mu_j^* ;
$$
$$
\lambda_k^* = 0, \mu_k^* = 0, k \neq j .
$$

我们再次使用一个简单示例来说明这些观点。

### 示例：具有线性等待和服务成本的 M/M/1 设施。

考虑（再次）一个由 \(n$ 个并行设施组成的系统，其中设施 \(j \in J = \{1, \dots, n\}$ 在稳态下作为 \(M/M/1$ 排队系统运行，具有可变到达

