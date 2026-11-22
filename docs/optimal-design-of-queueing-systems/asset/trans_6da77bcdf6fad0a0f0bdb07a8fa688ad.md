
然后选择 \(\delta_i, i \in M\)，以满足

```
\(\delta_i \ge U'_i(\lambda_i) - G_i(\sum_{k \in M} \lambda_k), \quad i \in M,\)

\(\delta_i = U'_i(\lambda_i) - G_i(\sum_{k \in M} \lambda_k), \quad \text{if } \lambda_i > 0, \quad i \in M.\)
```

令 \(\lambda^f = (\lambda_1^f, \dots, \lambda_m^f)\) 表示到达率的设施最优分配。向量 \(\lambda\) 满足以下最优性的必要 KKT 条件：

```
\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) \le G_i(\lambda) + \sum_{j \in M} \lambda_j G'_j(\lambda) ; \quad (4.52)\)

\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) = G_i(\lambda) + \sum_{j \in M} \lambda_j G'_j(\lambda) \quad \text{if } \lambda_i > 0 ; \quad (4.53)\)

\(\sum_{k \in M} \lambda_k = \lambda , \quad (4.54)\)
```

对所有 \(i \in M\) 成立。因此，类 \(i\) 的设施最优通行费由以下公式给出：

```
\(\delta_i^f = \sum_{k \in M} \lambda_k^f G'_k(\sum_{k \in M} \lambda_k^f) - \lambda_i^f U''_i(\lambda_i^f) ,\)
```

对所有 \(i \in M\) 成立。

与本章的一般模型一样，该问题的目标函数在 \(\lambda\) 中可能不是凹的，即使在 \(U_i(\lambda_i)\) 是凹的（运行）假设下也是如此，因为 \(\lambda_i U_i'(\lambda_i)\) 可能不是凹的。因此，在这种情况下，与社会最优问题形成对比，即使类-\(i\) 的单位时间等待成本 \(H_i(\lambda) = \lambda_i G_i(\lambda)\) 在 \(\lambda\) 中是共同凹的，目标函数的凹性也可能失效。

由于设施优化的目标函数可能不是凹的，必要条件 (4.52)、(4.53) 和 (4.54) 可能不足以保证到达率向量 \(\lambda = (\lambda_i, i \in M)\) 在全局最优。这些条件可能有多个解，包括局部极大值、局部极小值或鞍点。

## 4.5 线性效用函数：类主导

在本节中，我们将花些时间讨论线性效用函数的“极端”情况，主要是在前一节讨论的等待成本取决于总到达率的模型背景下。我们这样做不仅是因为线性效用函数在文献中已被广泛考虑，还因为目标函数缺乏共同凹性的后果在这种情况下最为显著。具体来说，结果表明，在个人和社会最优性下，最优分配表现出类主导性——即，一个类具有正到达率，而所有其他类的到达率均为零。（类最优分配通常不具有类主导性。）

那么假设每个类的效用函数为线性：

```
\(U_i(\lambda_i) = r_i \lambda_i, \quad i \in M . \quad (4.55)\)
```

我们假设 \(r_1 > r_2 > \cdots > r_m\)。进入的类 \(i\) 客户需缴纳通行费 \(\delta_i\)，该费用可能高于 \(\delta_m\)。

关于等待成本函数，我们主要将注意力限制在前一节的模型中。也就是说，我们假设每个类 \(i \in M\) 都有一个一般（可微、非递减且凸）的等待成本函数 \(G_i(\lambda)\)，它取决于总到达率 \(\lambda = \sum_{i \in M} \lambda_i\)。回顾一下，这些假设的一个实例是稳态 \(M/GI/1\) 排队系统，具有线性等待成本和类独立服务时间，并在 FIFO 排队规则下运行。

我们还考虑该模型的一个变体，具有类相关服务时间，在该变体中，等待成本不仅取决于总到达率，但个人最优、社会最优和设施最优分配仍然表现出类主导性。（参见第 4.5.5 节。）

### 4.5.1 个人最优到达率

当效用函数采用 (4.55) 的形式时，分配 \(\lambda = (\lambda_i, i \in M)\) 将是个人优化客户的纳什均衡，当且仅当

```
\(r_i \le G_i(\lambda) + \delta_i\)
\(r_i = G_i(\lambda) + \delta_i, \text{ if } \lambda_i > 0 ,\)
```

对所有 \(i \in M\) 成立，其中 \(\lambda = \sum_{i \in M} \lambda_i\)。因此，为了使两个类（例如 \(i = 1\) 和 \(i = 2\)）具有正到达率，必须有

```
\(r_1 = G_1(\lambda) + \delta_1 , \quad (4.56)\)
```

```
\(r_2 = G_2(\lambda) + \delta_2 . \quad (4.57)\)
```

请注意，如果对于特定的 \(\lambda\) 值，(4.56) 和 (4.57) 都成立，那么任何满足 \(\lambda_1 + \lambda_2 = \lambda\)、\(\lambda_1 \ge 0\)、\(\lambda_2 \ge 0\) 的分配 \((\lambda_1, \lambda_2)\) 都将是个人最优的。

在什么情况下，我们可以期望存在一个正的 \(\lambda\) 值同时满足 (4.56) 和 (4.57)？首先请注意，对于任意的 \(\lambda\) 值，如果我们可以自由选择通行费 \(\delta_1\) 和 \(\delta_2\)，并且允许它们是类相关的，那么我们可以选择它们，使得对于该 \(\lambda\) 值，(4.56) 和 (4.57) 都成立。（设置 \(\delta_1 = r_1 - G_1(\lambda)\) 和 \(\delta_2 = r_2 - G_2(\lambda)\)。）另一方面，如果 \(\delta_1\) 和 \(\delta_2\) 是给定的，那么为了使 (4.56) 和 (4.57) 都成立，我们必须能够找到一个 \(\lambda\) 值，使得

```
\(G_1(\lambda) = r_1 - \delta_1 ,\)
\(G_2(\lambda) = r_2 - \delta_2 ,\)
```

这通常是不可能的。例如，在线性等待成本函数的情况下 - \( G_i(\lambda) = h_i \cdot W(\lambda) \) - 为了使这成为可能，我们必须有

\( (r_1 - \delta_1)/h_1 = (r_2 - \delta_2)/h_2 = W(\lambda) . \)

因此我们可以看出，当效用函数为线性且通行费是给定的（特别是当两个通行费均为零）时，在个人最优分配中，多个类具有正到达率是一种“罕见事件”。普遍的情况是存在类主导性，即，一个类具有正到达率，而所有其他类的到达率均为零。事实上，即使 (4.56) 和 (4.57) 都成立，仍然存在一个类主导解，例如，\( \lambda_1 = \lambda_2 = 0\)。（请回顾，在这种情况下，直线 \( \lambda_1 + \lambda_2 = \lambda \) 上的任何非负分配，包括两个端点，都是个人最优的。）

总结一下：在线性效用函数的情况下，个人优化问题总是存在一个类主导解。主导类 \( i \) 和相关的到达率 \(\lambda\) 由以下条件表征：

\( r_i = G_i(\lambda) + \delta_i , \quad r_k \le G_k(\lambda) + \delta_k , \text{ for all } k \ne i . \)

### 4.5.1.1 线性等待成本

在线性等待成本的情况下 - \( G_i(\lambda) = h_i \cdot W(\lambda), i \in M \) - 我们有

\( (r_i - \delta_i)/h_i = \max_{\{k \in M\}} \{(r_k - \delta_k)/h_k\} , \)

并且 \(\lambda\) 是以下方程的解

\( W(\lambda) = (r_i - \delta_i)/h_i . \)

当所有通行费均为零时，我们有

\( r_i/h_i = \max_{\{k \in M\}} \{r_k/h_k\} , \)

并且

\( W(\lambda) = r_i/h_i . \)

也就是说，主导类是每单位等待成本率获得的回报最大的类。

### 4.5.2 类最优到达率

请回顾，在类优化的情况下，类 \( i \) 的经理关注的是最大化类 \( i \) 作业每单位时间获得的净收益 \( B_i(\lambda) \)，其形式现在为

\( B_i(\lambda) = \lambda_i(r_i - G_i(\lambda) - \delta_i) , \quad (4.58) \)

其中 \(\lambda = \sum_{k \in M} \lambda_k\)。不失一般性，我们在此假设对于所有 \(i \in M\)，\(\delta_i = 0\)。（为了容纳非零通行费，在整个分析中只需将 \(r_i\) 替换为 \(r_i - \delta_i\)。）

给定到达率 \(\lambda_k, k \neq i\) 的固定值，因此类 \(i\) 经理的最优策略是选择一个 \(\lambda_i\) 值，使得

\(\lambda_i = \arg \max_{(\lambda_i \ge 0)} \{ \lambda_i (r_i - G_i(\lambda_i + \bar{\lambda}_i)) \} , \quad (4.59)\)

其中

\(\bar{\lambda}_i := \sum_{k \neq i} \lambda_k = \lambda - \lambda_i .\)

对于每个 \(i \in M\)，以下 KKT 条件是 \(\lambda_i\) 最大化 \(B_i(\lambda)\) 所必需的，其中 \(k \neq i\) 时 \(\lambda_k\) 固定：

\(r_i \le G_i(\lambda_i + \bar{\lambda}_i) + \lambda_i G'_i(\lambda_i + \bar{\lambda}_i) , \quad (4.60)\)
\(r_i = G_i(\lambda_i + \bar{\lambda}_i) + \lambda_i G'_i(\lambda_i + \bar{\lambda}_i), \text{ if } \lambda_i > 0 . \quad (4.61)\)

因此，为了使分配 \(\lambda = (\lambda_i, i \in M)\) 成为类最优，(4.60) 和 (4.61) 必须对所有 \(i \in M\) 同时成立。

在本节中，我们将把注意力集中在具有线性等待成本和 FIFO 规则的 \(M/GI/1\) 排队系统的特殊情况上。我们还将假设服务时间是类独立的。因此，我们做出以下假设：

### 假设 7

- 1. 每个类的效用函数为线性：\(U_i(\lambda_i) = r_i \cdot \lambda_i, i \in M\)，其中 \(r_1 > r_2 > \cdots > r_m\)；
- 2. 排队规则为 FIFO，
- 3. 设施作为稳态 \(M/GI/1\) 排队系统运行，服务时间分布为类独立，均值 \(\mathbf{E}[S] = 1/\mu\) 和二阶矩 \(\mathbf{E}[S^2] = 2\beta/\mu^2\)；
- 4. 每个类 \(i\) 的等待成本函数是系统中预期（稳态）等待时间的线性函数，其中 \(h_i =\) 每单位时间等待成本，\(i \in M\)。

我们已经知道（参见第 4.4.2 节），在这种情况下假设 6 得到满足，因此存在一个唯一的类最优分配 \(\lambda^* = (\lambda_1^*, \dots, \lambda_m^*)\)。在假设 7 下，我们将能够推导出类最优到达率的闭式表达式。

令 \(W(\lambda)\) 表示当 \(\lambda = \sum_{k \in M} \lambda_k\)（即总到达率）时系统中的预期稳态等待时间。（假设 7 的 (2) 和 (3) 意味着系统中的预期稳态等待时间与类无关，仅取决于总到达率 \(\lambda\)。）根据 Pollaczek-Khintchine 公式，我们有

\(W(\lambda) = \frac{1}{\mu} + \frac{\lambda \beta}{\mu(\mu - \lambda)} ,\)
