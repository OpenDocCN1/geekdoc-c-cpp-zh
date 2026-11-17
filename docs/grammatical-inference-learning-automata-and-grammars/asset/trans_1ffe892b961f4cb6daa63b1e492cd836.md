

## 表示语言

> 结构是数学家的武器。
> Bourbaki

> 在任何已知语言中出现“机场一样漂亮”这一短语并非巧合。
> Douglas Adams

学习语言要求，为了使该过程具有任何实际价值，需要就这些语言的表示达成一致。我们转向形式语言理论，以提供此类有意义的表示，并且仅在需要时才将这些经典定义调整为语法推理的特定任务。

### 4.1 自动机与有限状态机

自动机是用于识别字符串的有限状态机。它们对应于图灵机的简化和受限版本：一个字符串写在输入磁带上，然后从左到右读取该字符串，在每一步中，系统的下一个状态仅取决于前一个状态和正在读取的字母或符号。由于这是解析字符串所能使用的唯一信息，这使得系统足够强大，可以接受称为正则语言的有限语言类。识别过程可以通过仅允许每一步只有一种动作来实现确定性（因此对于每个状态和每个符号）。操作这些确定性机器（称为确定性有限自动机）通常更好且更容易，因为解析则以更方便、更经济的方式进行，而且许多理论结果仅适用于这些机器。另一方面，非确定性可能更适合模拟某些现象，并且在学习面对噪声数据时遇到困难时，也可能是部分解决方案。文献中有几种自动机的定义，因此我们将使用一种对我们来说相当有用的变体。在此变体中，我们承认三种状态：接受状态、拒绝状态和中性状态，即我们无法决定接受或拒绝的状态。前两种状态也称为最终状态。

#### 4.1.1 非确定性有限自动机

**Definition 4.1.1 (NFA)** A **非确定性有限自动机** (NFA) 是一个六元组 $\mathcal{A} = \langle \Sigma, Q, \mathbb{I}, \mathbb{F}_\mathbb{A}, \mathbb{F}_\mathbb{R}, \delta_N \rangle$，其中 $\Sigma$ 是一个字母表，$Q$ 是一个有限的 **状态** 集合，$\mathbb{I} \subseteq Q$ 是 **初始状态** 的集合，$\mathbb{F}_\mathbb{A}$ 和 $\mathbb{F}_\mathbb{R}$ 分别是 **最终状态** 的集合，分别为 **接受** 和 **拒绝**，而 $\delta_N : Q \times (\Sigma \cup \{\lambda\}) \rightarrow 2^Q$ 是一个转换函数。

我们将自动机描绘为一个图，其中状态是标记为 $q_i$ 的节点，$i$ 是下标，通常是整数或字符串，如果 $q_2 \in \delta_N(q_1, a)$，则存在标记为 $a$ 的边 $(q_1, q_2)$。请注意，$a$ 可以是字母表 $\Sigma$ 中的符号，也可以是空字符串 $\lambda$。初始状态标记有进入箭头，最终状态用双圆标记（当来自 $\mathbb{F}_\mathbb{A}$ 时），或用较粗的灰线标记（当来自 $\mathbb{F}_\mathbb{R}$ 时）。

**Example 4.1.1** 在图 4.1 中，描绘了一个 4 状态 NFA，有两个初始状态（$q_1$ 和 $q_2$）、两个最终接受状态 $q_2$ 和 $q_3$，以及一个最终拒绝状态 $q_4$。

**Definition 4.1.2** ($\mathbb{L}_{\mathbb{F}_\mathbb{A}}$) 由自动机 $\mathcal{A}$ **识别** 的语言 $\mathbb{L}_{\mathbb{F}_\mathbb{A}}(\mathcal{A})$ 是所有字符串 $x = a_1 \cdots a_n$（其中 $a_i \in \Sigma \cup \{\lambda\}$）的集合，对于这些字符串，存在一系列状态 $q_{i_0}, q_{i_1}, \dots, q_{i_n}$ 和一系列 $\Sigma \cup \{\lambda\}$ 中的符号 $b_{i_1}, \dots, b_{i_n}$，使得 $\forall j \in [m], q_{i_j} \in \delta_N(q_{i_{j-1}}, b_{i_j})$ 且 $b_{i_1} \cdots b_{i_m} = a_1 \cdots a_n$，$q_{i_0} \in \mathbb{I}$ 且 $q_{i_n} \in \mathbb{F}_\mathbb{A}$。

**Definition 4.1.3** ($\mathbb{L}_{\mathbb{F}_\mathbb{R}}$) 在自动机 $\mathcal{A}$ 中 **通过拒绝识别** 的语言 $\mathbb{L}_{\mathbb{F}_\mathbb{R}}(\mathcal{A})$ 是被 $\mathcal{A}$ 拒绝的字符串集合，$\mathbb{L}_{\mathbb{F}_\mathbb{R}}(\mathcal{A})$ 是所有字符串 $x = a_1 \cdots a_n$（其中 $a_i \in \Sigma \cup \{\lambda\}$）的集合，对于这些字符串，存在一系列状态 $q_{i_0}, q_{i_1}, \dots, q_{i_n}$ 和一系列 $\Sigma \cup \{\lambda\}$ 中的符号 $b_{i_1}, \dots, b_{i_m}$，使得 $\forall j \in [m], q_{i_j} \in \delta_N(q_{i_{j-1}}, b_{i_j})$ 且 $b_{i_1} \cdots b_{i_m} = a_1 \cdots a_n$，$q_{i_0} \in \mathbb{I}$ 且 $q_{i_n} \in \mathbb{F}_\mathbb{R}$。

我们将函数 $\delta_N$ 扩展到 $(Q \times \Sigma^*) \rightarrow 2^Q$，定义 $\delta_N(q, a_1 \cdots a_n)$ 为所有 $q' \in Q$ 的集合，使得存在一系列 $q_{i_0}, q_{i_1}, \dots, q_{i_m}$ 和一系列 $\Sigma \cup \{\lambda\}$ 中的符号 $b_{i_1}, \dots, b_{i_m}$，且 $\forall j \in [m], q_{i_j} \in \delta_N(q_{i_{j-1}}, b_{i_j})$ 与 $b_{i_1} \cdots b_{i_m} = a_1 \cdots a_n$，以及 $q_{i_0} = q$ 和 $q_{i_m} = q'$。

我们将用 $\mathbb{L}(\mathcal{A})$ 表示语言 $\mathbb{L}_{\mathbb{F}_\mathbb{A}}(\mathcal{A})$。这强调了这样一个事实：即使在数学上是对称的，该定义也常以非对称的方式使用：任何被接受的都属于该语言；其他所有都不属于该语言。

![](img/95878dcde648d53d16168218a2f181c3_86_0.png)

图 4.1. NFA 的图形表示。

#### 备注

- 在上述定义中，允许 $\lambda$-转换。这些用于在状态之间自由移动。在使用这些自动机时，明确是否允许此类空字符串转换非常重要。这些（$\lambda$-转换）通常很麻烦，并且应尽可能避免。这可以从上述定义中看出，为了定义读取字符串 x 的路径，需要几个层级的下标。这也有算法上的后果。

- NFA 的常规理论只有一种接受状态类型，只要存在一条从初始状态到最终状态且读取该字符串的路径，字符串就属于该语言。我们引入了具有两种最终状态类型的定义，这是由于语法推理的特殊性。当给出一些正例（导致 $\mathbb{F}_\mathbb{A}$ 中状态的字符串）和一些负例（导致 $\mathbb{F}_\mathbb{R}$ 中某些状态的字符串）时，会出现非常典型的情况，但在这种情况下，许多状态仍然不确定，因为就可用数据而言，这些未到达状态的两个标签都是一致的。甚至有论点支持考虑超过两种状态类型；这将在章末讨论。

应当注意，即使 $\mathbb{F}_\mathbb{A}$ 和 $\mathbb{F}_\mathbb{R}$ 是不相交的，也可能存在同时属于 $\mathbb{L}_{\mathbb{F}_\mathbb{A}}(\mathcal{A})$ 和 $\mathbb{L}_{\mathbb{F}_\mathbb{R}}(\mathcal{A})$ 的字符串，这将创造不一致的情况。

**Definition 4.1.4** (一致的 NFA) 一个 NFA $\mathcal{A} = \langle \Sigma, Q, \mathbb{I}, \mathbb{F}_\mathbb{A}, \mathbb{F}_\mathbb{R}, \delta_N \rangle$ 是一致的 $\stackrel{\text{def}}{\iff} \mathbb{L}_{\mathbb{F}_\mathbb{A}}(\mathcal{A}) \cap \mathbb{L}_{\mathbb{F}_\mathbb{R}}(\mathcal{A}) = \emptyset$。

**Example 4.1.2** 图 4.1 中的自动机不是一致的，因为字符串 a 既属于 $\mathbb{L}_{\mathbb{F}_\mathbb{A}}(\mathcal{A})$ 也属于 $\mathbb{L}_{\mathbb{F}_\mathbb{R}}(\mathcal{A})$。一个一致的 NFA 示例在图 4.2 中描绘。

以下结果是众所周知的：

- 计算字符串 x 是否属于 $\mathbb{L}_{\mathbb{F}_\mathbb{A}}(\mathcal{A})$ 在 $\mathcal{O}(|x| \cdot |Q|)$ 中。这可以通过算法 4.2 完成，该算法首先需要计算 NFA 的 $\lambda$-闭包（由算法 4.1 完成）。此闭包可以离线计算，而不是在解析期间计算。算法（4.1）对应于查找图的传递闭包。解析通过动态规划进行：当前前缀可到达的状态集 S 在每个新符号时更新。添加的数据结构允许我们在线性时间内计算集合 S 的更新。

- 检查两个 NFA 是否等价是 $\mathcal{P}$-space 完全的。$\mathcal{A}$ 和 $\mathcal{B}$ 是等价的 $\stackrel{\text{def}}{\iff}$ 它们识别相同的语言，即如果 $\mathbb{L}_{\mathbb{F}_\mathbb{A}}(\mathcal{A}) = \mathbb{L}_{\mathbb{F}_\mathbb{A}}(\mathcal{B})$ 且 $\mathbb{L}_{\mathbb{F}_\mathbb{R}}(\mathcal{A}) = \mathbb{L}_{\mathbb{F}_\mathbb{R}}(\mathcal{B})$。

![](img/95878dcde648d53d16168218a2f181c3_87_0.png)

图 4.2. 一个一致的 NFA。

