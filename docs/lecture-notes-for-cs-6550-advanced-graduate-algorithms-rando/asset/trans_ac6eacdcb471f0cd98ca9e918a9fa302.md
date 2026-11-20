

## 玩具示例：超立方体上的随机游走。n维

$\Omega = \{0, 1\}^n = n\text{-bit vectors.}$

从 $X_t \in \{0, 1\}^n$：

- 从 $\{1, 2, ..., n\}$ 中选择 i，从 $\{0, 1\}$ 中选择 b。
- 对于所有 $j \neq i$，设置 $X_{t+1}(j) = X_t(j)$。
- 设置 $X_{t+1}(i) = b$。

### 引理：$T_{mix} = O(n \log n)$

证明：对于一对 $X_t, Y_t \in \{0, 1\}^n$

通过定义耦合 $(X_t, Y_t) \to (X_{t+1}, Y_{t+1})$：

使用相同的随机 i 和 b。

Let $H_t = |\{i : X_t(i) \neq Y_t(i)\}|$

$E[H_{t+1} | X_t, Y_t] \le H_t - \frac{H_t}{n} = H_t(1 - \frac{1}{n})$

$Pr(X_t \neq Y_t) \le E[H_t] \le H_0 (1 - \frac{1}{n})^t \le n e^{-t/n}$

## 回到图着色：

对于 k-着色 X+, Y+ $\in \Omega$，

为尝试 Q 更新选择相同的 v 和 c

令 $H_+ = |\{w \in V : X_+(w) \neq Y_+(w)\}|$ = X+ 和 Y+ 不同的顶点数量。

令 $D_+ = \{w \in V : X_+(w) \neq Y_+(w)\}$，因此 $H_+ = |D_+|$ 且 $A_+ = V \setminus D_+ = \{w \in V : X_+(w) = Y_+(w)\}$

对于 $w \in V$，令 $a_+(w) = |A_+ \cap N(w)|$ 和 $Q_+(w) = |D_+ \cap N(w)|$

$\Pr(w \in A_{t+1} \mid w \in D_t) \geqslant \frac{k - 2\Delta + a_+(w)}{nk}$

$\Pr(w \in D_{t+1} \mid w \in A_t) \leqslant \frac{2Q_+(w)}{nk}$

$E[H_{t+1} \mid X_t, Y_t] \leqslant H_t + \sum_{v \in A_t} \frac{2Q_+(v)}{nk} - \sum_{v \in D_t} \frac{k - 2\Delta + a_+(v)}{nk}$
$(for \ k \geqslant 3\Delta) \leqslant H_t + \sum_{v \in A_t} \frac{2Q_+(v)}{nk} + \sum_{v \in D_t} \frac{-1 - 2\Delta + a_+(v)}{nk}$
$\leqslant H_t + \sum_{v \in A_t} \frac{2Q_+(v)}{nk} + \sum_{v \in D_t} \frac{-1 - 2a_+(v)}{nk}$

## 如何改进？

## 耦合的组合：

考虑 $\Omega$ 上的分布 \(\mu, \nu, w\)，以及 \(\mu\) 和 \(\nu\) 的耦合 \(\alpha\)，\(\nu\) 和 \(w\) 的耦合 \(\beta\)

那么 \(\gamma = \alpha \circ \beta\) 是 \(\mu\) 和 \(w\) 的一个耦合。

从 \(\mu\) 中选择 \(\sigma\)，然后应用 \(\alpha\) 从 \(\nu\) 中选择 \(\tau\)，然后应用 \(\beta\) 从 \(w\) 中选择 \(\eta\)。

Note, \(\gamma(\sigma, \eta) = \sum_{\tau} \frac{\alpha(\sigma, \tau)\beta(\tau, \eta)}{\nu(\tau)}\)

为所有着色对 \( X_t, Y_t \) 定义一个耦合，
其中 \( H(X_t, Y_t) = H_+ = 1\)，
因此它们仅在 1 个顶点上不同。

对于任意 \( W_+, Z_+ \)
定义一系列着色 \( X_t^0, X_t^1, \dots, X_t^l \)
其中 \( X_t^0 = W_+, X_t^l = Z_+ \)
且 \( H(X_t^i, X_t^{i+1}) = 1 \quad \forall i \)

注意，\( l = H(W_+, Z_+) \)

为所有对 \( X_t, Y_t \) 定义一个耦合，
其中 \( H(X_t, Y_t) = 1\)，
且该耦合满足：
\( E[H(X_{t+1}, Y_{t+1})] \le 1 - \frac{1}{nk} \)。

那么，对于任意 \( W_t, Z_t \)
考虑路径 \( X_t^0, \dots, X_t^k \)
通过组合耦合，我们有一个
耦合 \( (W_t, Z_t) \to (W_{t+1}, Z_{t+1}) \)

\( E[H(W_{t+1}, Z_{t+1})] \le E[\sum_{i=0}^{k-1} H(X_{t+1}^i, X_{t+1}^{i+1})] \)
\( \le \sum_i E[H(X_{t+1}^i, X_{t+1}^{i+1})] \)
\( \le \sum_i (1 - \frac{1}{nk}) \)
\( = H_+(1 - \frac{1}{nk}) \)

因此，只需分析仅在 1 个顶点上不同的对。

![](img/d08f1a80fbb331dd1e331a465c5a9238_1015_0.png)

将 $X_t(v)$ 中的 B 与 $Y_t(v)$ 中的 R 耦合，反之亦然

对于 $w \in N(v^*)$，

将 $X_t$ 中的 B 与 $Y_t$ 中的 R 耦合，$X_t$ 中的 R 与 $Y_t$ 中的 B 耦合

其余部分，$(y_C)$ 对 $X_t, Y_t$ 相同。

注意，
$$E[H(X_{t+1}, Y_{t+1})] = 1 - \frac{(k-\Delta)}{nk} + \frac{\Delta}{nk} = 1 - \frac{(k-2\Delta)}{nk} \le 1 - \frac{1}{nk}$$ 
当 $k > 2\Delta$ 时。

## 4.1 引言

在本讲中，我们将使用耦合方法对各种马尔可夫链的混合时间获得先验界。我们的第一个示例生成一棵随机生成树。然后我们介绍路径耦合框架，这简化了我们的工作。最后，我们应用路径耦合来分析用于生成图的随机 k-着色的马尔可夫链。

## 4.2 随机生成树

### 4.2.1 引言

给定一个无向图 G = (V, E)，我们有兴趣以均匀随机方式生成 G 的一棵生成树。生成树是边的一个子集 S \subset E，使得 |S| = |V| - 1 且 S 不包含环，因此 S 在每对顶点之间都有唯一路径。令 \Omega(G) 表示 G 的生成树集合。

将 G 转换为有向图 \vec{G} 并研究 G 的树形图是很方便的。从 G，我们通过将每条边 (u, v) 替换为一对反平行边 \vec{uv} 和 \vec{vu} 来形成 \vec{G}。有向图 G 中根于顶点 r 的树形图是边的一个子集 S，使得 |S| = |V| - 1 且除了 r 之外的每个顶点都有且仅有一条边指向远离它，因此 S 形成一棵根于 r 的树且所有边都指向 r。令 \Omega_r(\vec{G}) 表示根于 r 的树形图集合。

只需考虑根于任意顶点的树形图。

**引理 4.1** 对于 G = (V, E)，r \in V，\Omega(G) 和 \Omega_r(\vec{G}) 之间存在双射。

**证明：** 对于一棵生成树 S，通过简单地将所有边指向 r 来形成其关联的树形图（请注意，这样做的方式是唯一的）。对于反向，给定一个树形图，只需删除方向，得到的无向边形成一棵生成树。

### 4.2.2 马尔可夫链

为简单起见，假设 G 是一个 d-正则图。

以下是在所有树形图集合 $\Omega(\vec{G}) = \bigcup_{v \in V} \Omega_v(\vec{G})$ 上的一个简单马尔可夫链 $\mathcal{MC}$。从根为 u 的 $X_t \in \Omega(\vec{G})$，

- 选择 u 的一个随机邻居 v。
- 令 $\vec{vw}$ 表示 X_t 中从 v 指向远离它的唯一边。设置

$X' = X_t \setminus \vec{vw} \cup \vec{uv}$。

因此，X' 是根于 v 的树形图。

- 令

$X_{t+1} = \begin{cases} X' & \text{以概率 } 1/2 \\ X_t & \text{否则。} \end{cases}$

由于图是正则的，链是对称的。“自环”概率为 1/2（即保持在同一状态）确保链是非周期性的。因此，链是 ergodic 的，唯一的平稳分布在 $\Omega(\vec{G})$ 上均匀分布。

上述链最初由 Broder 和 Aldous 分析。Propp 和 Wilson [5] 引入了上述链的一个小变体，我们将使用它。

给定一个根 $r \in V$，以下链 $\mathcal{MC}_r$ 的状态空间为 $\Omega_r(\vec{G})$。从 $Y_t \in \Omega_r(\vec{G})$，

- 以初始状态 $X_0 = Y_t$ 运行链 $\mathcal{MC}$。在第一个时间 $t' > 0$ 处停止，其中 $X_{t'} \in \Omega_r(\vec{G})$。换句话说，一旦根返回 r 就停止。
- 设置 $Y_{t+1} = X_{t'}$。

**练习 4.2** 对于正则图 G，证明 $\mathcal{MC}_r$ 的平稳分布在 $\Omega_r(\vec{G})$ 上均匀分布。

### 4.2.3 分析

为了分析混合时间，我们将界定链的耦合时间。对于每一对 $(Y_t, Y'_t) \in \Omega_r(\overrightarrow{G})^2$，我们将定义一个耦合 $(Y_t, Y'_t) \rightarrow (Y_{t+1}, Y'_{t+1})$。以下引理展示了链耦合所需时间如何给出混合时间的界。

**引理 4.3** 给定所有 $(Y_t, Y'_t) \in \Omega_r(\overrightarrow{G})^2$ 的一个耦合 $(Y_t, Y'_t) \rightarrow (Y_{t+1}, Y'_{t+1})$，使得对于所有 $X_0, Y_0 \in \Omega$，存在一个时间 $T$，使得

$$\text{Pr}(X_T \neq Y_T \mid X_0, Y_0) \le 1/4,$$

那么

$$T_{\text{mix}}(1/4) \le T.$$

该引理，用略有不同的语言，在讲座 2 中已被证明。

我们将通过覆盖时间来界定链首次耦合的时间 $T$。图 $G$ 的覆盖时间是 $G$ 上的随机游走访问每个顶点至少一次所需的步数。将其表示为 $T_{\text{cover}}$。

**引理 4.4** (Propp and Wilson [5])

$$\text{E}(T) \le 4\text{E}(T_{\text{cover}}).$$

**证明：** 令一对链之间的汉明距离（或差异）为

$$H(Y_t, Y'_t) = |Y_t \setminus Y'_t|.$$

一旦 $H(Y_t, Y'_t) = 0$，链就耦合了。界定距离达到零所需的时间将是直接的。

耦合是显而易见的选择。$\mathcal{MC}$ 的一步 $Y_t \rightarrow Y_{t+1}$ 涉及链 $\mathcal{MC}$ 的一系列转换 $X_0 \rightarrow X_1 \dots X_{t-1} \rightarrow X_{t'}$。称此序列为一次游历。两条链 $Y_t, Y'_t$ 使用相同的游历。

考虑一次游历对结果树形图 $Y_{t+1}$ 的影响。假设在游历期间访问了顶点 $v \neq r$，如果存在某个时间 $s < t'$ 使得 $X_s \in \Omega_v(\overrightarrow{G})$（即，根移动到了某个中间树形图的 $v$）。对于最后一次这样的时间 $s$，令 $w$ 表示下一个根。因此，我们知道 $\overrightarrow{vw} \in X_{s+1}$ 且 $\overrightarrow{vw} \in X_{t'}$（因为这是对 $v$ 的最后一次访问）。这意味着 $\overrightarrow{vw} \in Y_{t+1}$。同样，$\overrightarrow{vw} \in Y'_{t+1}$。因此，如果在游历期间访问了顶点 $v \neq r$，那么两条链在从 $v$ 出发的边上一致，即 $\overrightarrow{vw} \in Y_{t+1}$ 且 $\overrightarrow{vw} \in Y'_{t+1}$。

因此，一旦每个顶点在某次游历中被访问，两条链在每条边上都相同。每个顶点被访问的预期时间是覆盖时间。运行至多

