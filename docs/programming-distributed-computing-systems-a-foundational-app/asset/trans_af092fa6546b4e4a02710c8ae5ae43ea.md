

使用替换 \(\sigma_d = \{x'/x\}\)，其中假设 \(x' \notin fv(Q)\)。在归约步骤中，我们加下划线反应规则和分子 *聚焦* 以提高可读性。

### 示例 5.3

```
def x1 (u) | x2 (v) > x (u, v) in P .
```

在这个连接演算表达式中，变量 x1 和 x2 被定义，因此在 P 中被绑定，而变量 x 是自由的。该表达式的行为是在外部名称 x 上多路复用消息，其部分由内部名称 x1 和 x2 提供。这由以下一系列转换步骤说明，假设 P = x1 (y) | x2 (z):

```
\emptyset \vdash \text{def } x_1 (u) | x_2 (v) > x (u, v) \text{ in } x_1 (y) | x_2 (z)
\Rightarrow x_1 (u) | x_2 (v) > x (u, v) \vdash x_1 (y) | x_2 (z)
\longrightarrow x_1 (u) | x_2 (v) > x (u, v) \vdash x [y, z]
\equiv \emptyset \vdash (\text{def } x_1 (u) | x_2 (v) > x (u, v) \text{ in } 0) \uplus x [y, z]
\Rightarrow \emptyset \vdash x [y, z] \vdash \text{def } x_1 (u) | x_2 (v) > x (u, v) \text{ in } 0 .
```

### 示例 5.4

```
def x (v) | y (k) > k (v) in P .
```

在这个连接演算表达式中，变量 x 和 y 被定义，因此在 P 中被绑定。变量 v 和 k 被接收，因此在定义中被绑定，然而，P 中 v 和 k 的任何出现都会在整个表达式中显得是自由的。该表达式的行为类似于 \(\pi\) 演算通道，值通过 x 发送，值的请求通过 y 发送。带有打印机和作业的入门示例遵循此通信模式:

```
\emptyset \vdash \text{def } \text{ready}(\text{printer}) | \text{job}(\text{file}) > \text{printer}(\text{file}) \text{ in } \text{ready}(\text{laser}) | \text{job}(f1)
\Rightarrow \equiv \emptyset \vdash \text{def } \text{ready}(\text{printer}) | \text{job}(\text{file}) > \text{printer}(\text{file}) \text{ in } \text{laser}(f1) .
```

### 示例 5.5

```
def s () > P | s () > Q in s () .
```

这个连接演算表达式的行为是在 P 和 Q 之间进行非确定性选择，类似于 \(\pi\) 演算表达式 P + Q。

### 示例 5.6

```
def once () | y (v) > x (v) in y (1) | y (2) | y (3) | once () .
```

这个连接演算表达式的行为也是在 x⟨1⟩、x⟨2⟩ 和 x⟨3⟩ 之间进行非确定性选择，类似于 π 演算表达式 x̄1 + x̄2 + x̄3。

### 示例 5.7

```
def loop () > P | loop () in loop () .
```

这个连接演算表达式的行为是创建 P 的无限数量副本，类似于 π 演算表达式 !P。

## 5.3 连接演算表达式的等价性

为了处理连接演算表达式的等价性，在 5.3.1 节中，我们考虑了与 5.1 节中展示的语法相比的简化语法。在 5.3.2 节中，我们将结构等价定义为语法等价，并使用标记转换系统定义操作语义。5.3.3 节将观察等价定义为行为 may-等价性。我们将读者引向 Fournet 和 Gonthier (1996)，以了解将完整演算编码到此处展示的核心演算中，以及这两个演算等价表达能力的形式证明。

### 5.3.1 核心演算

核心连接演算是完整连接演算的受限但完全等价的变体，具有更简单的定义、连接模式和分子。

| P ::= | | |
| --- | --- | --- |
| x(u) | | 进程 |
| P1 | P2 | 原子 |
| def x(u) | y(v) > P1 in P2 | 分子 |
| | | 定义。 |

请注意，原子只能包含一元消息，且没有定义合取。还请注意，我们假设所有反应规则都通过将完整表达式冷却为带有定义头的单个进程而内联到进程表达式中。与之前一样，u 和 v 的作用域限制在 P1，而定义的端口名称 x 和 y 的作用域包括 P1 和 P2。

### 5.3.2 结构等价与语义

结构等价，记作 ≡，是满足以下条件的最小关系：对于所有进程 P、Q、R、S，以及所有定义 D、D'，其中 dv(D)、dv(D') 仅包含新名称:

P | Q ≡ Q | P
(P | Q) | R ≡ P | (Q | R)
P | def D in Q ≡ def D in P | Q
def D in def D' in P ≡ def D' in def D in P
P ≡_α Q ⟹ P ≡ Q
P ≡ Q ⟹ P | R ≡ Q | R
R ≡ S, P ≡ Q ⟹ def f ▹ R in P ≡ def f ▹ S in Q,

其中 ≡_α 表示通过对绑定变量进行 α-重命名的语法等价。

核心演算的操作语义由归约关系的 τ-转换给出，转换标记为 →^δ，其中 δ 取值于 (D) ∪ {τ}。转换关系是满足以下条件的最小关系：对于每个定义 D = x⟨u⟩ | y⟨v⟩ ▹ R,

x⟨s⟩ | y⟨t⟩ →^D R⟨(s, t)/(u, v)⟩,
and for every transition P →^δ P',
P | Q →^δ P' | Q

def D in P →^δ def D in P' if fr(D) ∩ dv(δ) = ∅
def δ in P →^τ def δ in P' if δ ≠ τ
Q →^δ Q' if P ≡ Q ∧ P' ≡ Q'.

此处展示的核心演算与 5.1 节和 5.2 节中展示的完整连接演算之间的关系由以下引理形式化:

引理 5.1 结构等价 ≡ 是包含所有进程对 P、Q（使得 ⊢ P ≡* ⊢ Q）的最小等价关系。归约关系 → 包含恰好是模 ≡ 的进程对 P、Q，使得 ⊢ P → ⊢ Q。

### 5.3.3 观察等价

如 4.3 节所讨论，如果两个程序在任何观察上下文中表现相同，则它们被视为 *等价*。在连接演算中，等价关系用于确定“观察上下文”，而能够在自由名称上发出值被视为“相似行为”。这是合理的，因为连接演算进程与任何外部上下文通信的唯一方式是在其自由名称上导出消息。

为了测试进程 P 在变量 x 上发出名称的能力，我们定义一个异步、仅输出的 barb，$P \downarrow_x$，作为如下定义的谓词:

$P \downarrow_x \triangleq x \in fp(P) \land \exists \bar{y}, \mathcal{R}, M \mid \emptyset \vdash P \longrightarrow^* \mathcal{R} \vdash M, x(\bar{v}),$

其中 $\longrightarrow^*$ 表示 $\longrightarrow$ 和 $\equiv$ 的任何序列。这是一种 *may*-等价性，因为 $P \downarrow_x$ 测试 P 是否可能在 x 上发出输出，但不一定意味着在所有可能的归约下，P *必须* 在 x 上发出输出。

让我们考虑带有非确定性的完整连接演算中的一个简单示例:

$P = \text{def } s() \triangleright x() \land s() \triangleright y() \text{ in } s().$

在这种情况下，$P \downarrow_x$ 因为给定以下归约:

$$\emptyset \vdash P\\
\stackrel{*}{\Longrightarrow} \frac{s() \triangleright x() \land s() \triangleright y() \triangleright s()}{s() \triangleright x() \land s() \triangleright y() \triangleright x()},$$

存在 $\bar{v} = \emptyset, \mathcal{R} = \{s() \triangleright x(), s() \triangleright y()\}$，以及 $M = \emptyset$，使得 $\emptyset \vdash P \longrightarrow^* \mathcal{R} \vdash M, x(\bar{v})$。

当然，我们可以有类似的论证，即 $P \downarrow_y$，因为 P 也可能在 y 上发出输出。

一个 *may* 观察将进程 P 与进程 Q 和 R 相关联:

$Q = \text{def } s() \triangleright x() \text{ in } s()\\
R = \text{def } s() \triangleright y() \text{ in } s()$

如下: $P \downarrow_x, P \downarrow_y, Q \downarrow_x$，以及 $R \downarrow_y$。

进程之间的观察等价是最大等价关系 ≈，它是输出 barb $\downarrow_x$ 的一个细化，是弱归约闭合的，并且是定义和并行组合的等价关系: $\forall P, Q, \text{如果 } P \approx Q, \text{则:}$

- 1. $\forall x \in \mathcal{N}, P \downarrow_x \Longrightarrow Q \downarrow_x$
- 2. $P \longrightarrow^* P' \Longrightarrow \exists Q', Q \longrightarrow^* Q' \land P' \approx Q'$
- 3. $\forall D, \text{def } D \text{ in } P \approx \text{def } D \text{ in } Q$
- 4. $\forall R, R \mid P \approx R \mid Q.$

### 示例 5.8

$fv(P) = \emptyset \Longrightarrow P \approx 0.$

