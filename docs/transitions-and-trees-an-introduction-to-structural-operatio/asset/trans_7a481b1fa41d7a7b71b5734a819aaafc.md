

我们需要处理这个现象，它被称为 *作用域侵入*。我们的解决方案是 *重命名* $b$ 的绑定出现为另一个不同的名称，这将消除混淆。注意与第 7.5 节中按名调用处理中名称冲突的处理的相似之处。如果我们将绑定的 $b$ 重命名为 $d$，它在 (8.2) 中任何地方都不出现，因此是一个 *新鲜名称*，我们得到

$$ \underbrace{x(y).(\bar{y}z.\mathbf{0} \mid b(w).\mathbf{0})}_{P_1} \mid \underbrace{(\nu d)\bar{d}d.\mathbf{0}}_{P_2}. \quad (8.4) $$

在沿名为 $x$ 的信道进行通信后，得到的进程是

$$ (\nu d)(\bar{d}z.\mathbf{0} \mid b(w).\mathbf{0}), \quad (8.5) $$

它不能进行通信。这种对绑定名称的系统性重命名称为 *α 转换*。我们将在第 12 章再次讨论此问题，届时我们将在 $\lambda$-演算的处理中引入相同的概念（该概念最初正是在此产生）。如果进程 $P_1$ 可以通过对某些绑定名称（可能一个也没有）的系统性重命名从进程 $P_2$ 得到，我们写作 $P_1 \equiv_\alpha P_2$。

## 8.6.5 结构一致性

我们在表 8.6 中引入结构一致性的概念。这不是行为等价；相反，正如名称所暗示的，其目的是定义哪些进程具有“相同的结构”。

第一条规则 [ALPHA_STR] 描述，α-可转换的进程必须被视为具有相同的结构。

公理 [PAR-COMMUTE_STR] 和 [PAR-ASSOC_STR] 合起来告诉我们，并行组合的顺序无关紧要，而 [PAR-ABSORB_STR] 告诉我们空的并行组件无关紧要。

从代数的角度来看，这三个公理告诉我们，进程集在并行组合下形成一个 *带吸收律的交换半群*，其中 $\equiv$ 用于识别项。从并行编程的角度来看，这三个公理告诉我们，一个进程可以被视为“分子”的“溶液”，类似于化学抽象机（Berry and Boudol, 1992）中并行系统的看法。

公理 [RES-ABSORB_STR] 和 [RES-COMMUTE_STR] 告诉我们，对空进程的限制可以省略，且连续限制的顺序无关紧要。

两个核心公理是 [REPLICATE_STR] 和 [EXTEND_STR]。复制规则 [REPLICATE_STR] 告诉我们，复制进程 $!P$ 应该被视为

| 规则 | 表达式 |
| :--- | :--- |
| [ALPHA_STR] | $\frac{P_1 =_a P_2}{P_1 \equiv P_2}$ |
| [PAR-COMMUTE_STR] | $P_1 \mid P_2 \equiv P_2 \mid P_1$ |
| [PAR-ASSOC_STR] | $P_1 \mid (P_2 \mid P_3) \equiv (P_1 \mid P_2) \mid P_3$ |
| [PAR-ABSORB_STR] | $P_1 \mid \mathbf{0} \equiv P_1$ |
| [RES-ABSORB_STR] | $(\nu x)\mathbf{0} \equiv \mathbf{0}$ |
| [RES-COMMUTE_STR] | $(\nu x)(\nu y)P \equiv (\nu y)(\nu x)P$ |
| [RES-IF_STR] | $(\nu x)(\text{if } x = y \text{ then } P_1) \equiv \text{if } x = y \text{ then } (\nu x)P_1$, if $x \neq y$ |
| [RES-IFNOT_STR] | $(\nu x)(\text{if } x \neq y \text{ then } P_1) \equiv \text{if } x \neq y \text{ then } (\nu x)P_1$, if $x \neq y$ |
| [REPLICATE_STR] | $!P_1 \equiv P_1 \mid !P_1$ |
| [EXTEND_STR] | $((\nu x)P_1) \mid P_2 \equiv (\nu x)(P_1 \mid P_2)$ if $x \notin \text{fn}(P_2)$ |
| [REFLEX_STR] | $P_1 \equiv P_1$ |
| [SYMM_STR] | $\frac{P_1 \equiv P_2}{P_2 \equiv P_1}$ |
| [TRANS_STR] | $\frac{P_1 \equiv P_2 \quad P_2 \equiv P_3}{P_1 \equiv P_3}$ |
| [MATCH-CONG_STR] | $\frac{P_1 \equiv P_1'}{\text{if } x = y \text{ then } P_1 \equiv \text{if } x = y \text{ then } P_1'}$ |
| [MISMATCH-CONG_STR] | $\frac{P_1 \equiv P_1'}{\text{if } x \neq y \text{ then } P_1 \equiv \text{if } x \neq y \text{ then } P_1'}$ |
| [PAR-CONG_STR] | $\frac{P_1 \equiv P_2}{P \mid P_1 \equiv P \mid P_2}$ |
| [NEW-CONG_STR] | $\frac{P_1 \equiv P_2}{(\nu x)P_1 \equiv (\nu x)P_2}$ |
| [REPLICATE-CONG_STR] | $\frac{P_1 \equiv P_2}{!P_1 \equiv !P_2}$ |

与进程 $P \mid !P$ 相同，其中 $P$ 的一个出现作为独立的并行组件存在。[EXTEND_STR] 告诉我们，绑定名称的作用域可以扩展而不会造成任何危害。其余规则定义了 $\equiv$ 的封闭属性。规则 [REFLEX_STR]、[SYMM_STR] 和 [TRANS_STR] 表明结构一致性是一个等价关系（定义 2.16），而其余规则（从 [PAR-CONG_STR] 开始）合起来表明结构一致性是并行组合、限制和复制的兼容关系，即被 $\pi$-演算的这些构造所保留。

## 8.6.6 语义

我们现在拥有介绍 $\pi$-演算语义所需的一切。事实上，我们介绍两种语义：归约语义，它简单但无法描述通信能力；以及本章其他地方见过的标记语义。

在我们的两种语义中，我们写 $P\{y/x\}$ 表示 $P$，其中所有自由出现的名称 $x$ 都被名称 $y$ 替换，且不会发生自由出现和绑定出现的 $y$ 之间的名称冲突。

**问题 8.14** 给出替换操作 $P\{y/x\}$ 的归纳定义。

### 归约语义

在归约语义中，配置只是来自 **进程集** 的进程项。转换形式为 $P \rightarrow P'$，我们称这样的转换为 *归约*。

表 8.7 的规则定义了归约关系。[COMMRED] 告诉我们，在信道 $z$ 上的通信中，输出名称 $y$ 被接收，输入名称 $x$ 被实例化为它。[PARRED] 告诉我们，如果一个并行组件可以归约，那么整个系统也可以。[RESRED] 告诉我们，允许在名称的作用域内进行归约。规则 [MATCHRED] 和 [MISMATCHRED] 描述条件进程何时可以继续。最后，[STRRED] 告诉我们，具有相同结构的进程也具有相同的归约。正是 [STRRED] 与公理 [EXTEND_STR] 的共同使用，将使我们能够描述作用域挤出。

现在很容易解释进程 (8.1) 的行为。首先，由于 $a \notin \text{fn}((\nu d)x(z).\overline{z}d.0)$，我们可以使用 [EXTEND_STR]，然后是 [SYMM_STR] 和 [PAR-CONG_STR]，得到

$(\nu a)(\overline{a}a.0 \mid a(w).\overline{w}e.0) \mid (\nu d)x(z).\overline{z}d.0 \equiv (\nu a)(\overline{a}a.0 \mid (\nu d)x(z).\overline{z}d.0 \mid a(w).\overline{w}e.0).$

| 规则 | 表达式 |
| :--- | :--- |
| [COMMRED] | \(\overline{z}y.P_1 \mid z(x).P_2 \rightarrow P_1 \mid P_2\{y/x\}\) |
| [PARRED] | \(\frac{P_1 \rightarrow P'_1}{P_1 \mid P \rightarrow P'_1 \mid P}\) |
| [RESRED] | \(\frac{P_1 \rightarrow P'_1}{(\nu x)P_1 \rightarrow (\nu x)P'_1}\) |
| [STRRED] | \(\frac{P_1 \equiv Q_1 \quad Q_1 \rightarrow Q'_1 \quad Q'_1 \equiv P'_1}{P_1 \rightarrow P'_1}\) |
| [MATCHRED] | \(\text{if } x=x \text{ then } P_1 \rightarrow P_1\) |
| [MISMATCHRED] | \(\text{if } x \neq y \text{ then } P_1 \rightarrow P_1\) |

### 表 8.7 \(\pi\)-演算归约语义的规则

我们再次使用 [EXTEND_STR] 得到

\((\nu a)(\overline{a}a.\mathbf{0} \mid (\nu x)(\nu z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0}) \equiv (\nu a)(\nu d)(\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0})\)。

请注意，我们现在已将限制尽可能向外推。通过 [COMMRED] 我们可以得到 $\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \rightarrow \mathbf{0} \mid (\overline{z}d.\mathbf{0})\{a/z\} \equiv \overline{a}d.\mathbf{0}$。然后，通过 [PARRED]，我们有

$\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0} \rightarrow \overline{a}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0}$

我们现在应用 [RESRED] 两次得到

$(\nu a)(\nu d)(\overline{a}a.\mathbf{0} \mid x(z).\overline{z}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0}) \rightarrow (\nu a)(\nu d)(\overline{a}d.\mathbf{0} \mid a(w).\overline{w}e.\mathbf{0})$。

**问题 8.15** 使用表 8.6 和 8.7 中的定义，找出下一步归约。

### 标记语义

我们的标记语义也有来自 **进程集** 的进程项作为配置。标签现在必须描述通信能力，因此标签集由以下构造规则给出

\(\alpha ::= \tau \mid \overline{a}x \mid a(x) \mid \overline{a}\nu x\)。

