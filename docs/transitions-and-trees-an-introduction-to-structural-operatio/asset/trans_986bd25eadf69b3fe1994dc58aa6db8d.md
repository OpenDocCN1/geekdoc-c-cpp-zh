

| 规则 | 推理 |
|---|---|
| [PLUS_BSS] | \(\frac{s \vdash a_1 \rightarrow_a v_1 \quad s \vdash a_2 \rightarrow_a v_2}{s \vdash a_1 + a_2 \rightarrow_a v}\) where \(v = v_1 + v_2\) |
| [MINUS_BSS] | \(\frac{s \vdash a_1 \rightarrow_a v_1 \quad s \vdash a_2 \rightarrow_a v_2}{s \vdash a_1 - a_2 \rightarrow_a v}\) where \(v = v_1 - v_2\) |
| [MULT_BSS] | \(\frac{s \vdash a_1 \rightarrow_a v_1 \quad s \vdash a_2 \rightarrow_a v_2}{s \vdash a_1 * a_2 \rightarrow_a v}\) where \(v = v_1 \cdot v_2\) |
| [PARENT_BSS] | \(\frac{s \vdash a_1 \rightarrow_a v_1}{s \vdash (a_1) \rightarrow_a v_1}\) |
| [NUM_BSS] | \(s \vdash n \rightarrow_a v\) if \(\mathcal{N}[n] = v\) |
| [VAR_BSS] | \(s \vdash x \rightarrow_a v\) if \(sx = v\) |

表 4.1 Aexp 的大步骤过渡规则

### 4.1.2 Bexp 的新大步骤运行语义

同样，我们现在可以给出所有 Bexp 的大步骤语义，即包含变量的布尔表达式。

这里我们定义过渡系统 \((\text{Bexp} \cup \{\text{tt}, \text{ff}\}, \rightarrow_b, \{\text{tt}, \text{ff}\})\)，其中过渡形式为 \(s \vdash b \rightarrow_b v\)，其中 \(v\) 是 \(\text{tt}\) 或 \(\text{ff}\)。过渡关系 \(\rightarrow_b\) 由表 4.2 中的规则定义。

## 4.2 语句的大步骤语义

我们现在可以展示 Bims 中语句的大步骤语义。

### 4.2.1 Stm 的过渡系统

由于语句现在可以改变变量的值，过渡必须表示潜在的状态变化。因此，大步骤语义的过渡形式为

\(\langle S, s \rangle \rightarrow s'\)

并应按如下解释：如果在状态 \(s\) 中执行语句 \(S\)，我们得到最终状态 \(s'\)。因此，配置要么是初始配置 \((S, s)\)，其中 \(S \in \text{Stm}\)，\(s \in \text{States}\)，要么是终端配置 \(s\)，其中 \(s \in \text{States}\)。

| 规则 | 推理 | 条件 |
| :--- | :--- | :--- |
| [EQUAL-1-BSS] | \(\frac{s \vdash a_1 \to_a v_1 \quad s \vdash a_2 \to_a v_2}{s \vdash a_1 = a_2 \to_b \text{tt}}\) | if \(v_1 = v_2\) |
| [EQUAL-2-BSS] | \(\frac{s \vdash a_1 \to_a v_1 \quad s \vdash a_2 \to_a v_2}{s \vdash a_1 = a_2 \to_b \text{ff}}\) | if \(v_1 \neq v_2\) |
| [GREATERTHAN-1-BSS] | \(\frac{s \vdash a_1 \to_a v_1 \quad s \vdash a_2 \to_a v_2}{s \vdash a_1 < a_2 \to_b \text{tt}}\) | if \(v_1 < v_2\) |
| [GREATERTHAN-2-BSS] | \(\frac{s \vdash a_1 \to_a v_1 \quad s \vdash a_2 \to_a v_2}{s \vdash a_1 < a_2 \to_b \text{ff}}\) | if \(v_1 \nless v_2\) |
| [NOT-1-BSS] | \(\frac{s \vdash b \to_b \text{tt}}{s \vdash \neg b \to_b \text{ff}}\) | |
| [NOT-2-BSS] | \(\frac{s \vdash b \to_b \text{ff}}{s \vdash \neg b \to_b \text{tt}}\) | |
| [PARENT-BSS] | \(\frac{s \vdash b_1 \to_b v}{s \vdash (b_1) \to_b v}\) | |
| [AND-1-BSS] | \(\frac{s \vdash b_1 \to_b \text{tt} \quad s \vdash b_2 \to_b v_2}{s \vdash b_1 \wedge b_2 \to_b v_2}\) | |
| [AND-2-BSS] | \(\frac{s \vdash b_1 \to_b \text{ff}}{s \vdash b_1 \wedge b_2 \to_b \text{ff}}\) | \(i \in \{1, 2\}\) |

表 4.2 Bexp 的大步骤过渡规则

总结，我们的过渡系统是 \((\Gamma, \rightarrow, T)\)，其中

\(\Gamma = \text{(Stm} \times \text{States)} \cup \text{States},\)
\(T = \text{States}\)

且 \(\rightarrow\) 由表 4.3 中的规则定义。

现在是时候对每个过渡规则进行非正式解释了。

公理 [ASSBss] 告诉我们，在起始状态 \(s\) 中，赋值语句 \(x := a\) 将产生一个新的、修改后的状态 \(s[x \to v]\)，其中 \(v\) 是在状态 \(s\) 中对 \(a\) 求值的结果。

[SKIPBss] 也是一个公理。这个公理告诉我们，skip 语句不能修改状态。

严格来说，规则 [ASSBss] 是逻辑学家所说的公理模式，即同一形式的公理实例集合。对于 [ASSBss] 它

| 规则 | 过渡规则 |
| :--- | :--- |
| [ASSBSS] | \(\langle x := a, s \rangle \to s[x \mapsto v]\) where \(s \vdash a \to_a v\) |
| [SKIPBSS] | \(\langle \text{skip}, s \rangle \to s\) |
| [COMPBSS] | \(\frac{\langle S_1, s \rangle \to s'' \quad \langle S_2, s'' \rangle \to s'}{\langle S_1; S_2, s \rangle \to s'}\) |
| [IF-TRUEBSS] | \(\frac{\langle S_1, s \rangle \to s'}{\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \to s'}\) if \(s \vdash b \to_b \text{tt}\) |
| [IF-FALSEBSS] | \(\frac{\langle S_2, s \rangle \to s'}{\langle \text{if } b \text{ then } S_1 \text{ else } S_2, s \rangle \to s'}\) if \(s \vdash b \to_b \text{ff}\) |
| [WHILE-TRUEBSS] | \(\frac{\langle S, s \rangle \to s'' \quad \langle \text{while } b \text{ do } S, s'' \rangle \to s'}{\langle \text{while } b \text{ do } S, s \rangle \to s'}\) if \(s \vdash b \to_b \text{tt}\) |
| [WHILE-FALSEBSS] | \(\langle \text{while } b \text{ do } S, s \rangle \to s\) if \(s \vdash b \to_b \text{ff}\) |

表 4.3 Stm 的大步骤过渡规则

描述对于每个赋值语句都会发生某个状态变化。例如，我们从 [ASSBSS] 得到 \(\langle x := 7, s \rangle \to s[x \to 7]\)。事实上，我们将考虑的所有公理和过渡规则在此意义上都是模式。

规则 [COMPBSS] 描述了在起始状态 \(s\) 中执行 \(S_1\) 和 \(S_2\) 的顺序组合的效果。首先，我们在起始状态 \(s\) 中执行 \(S_1\)。这产生一个新状态 \(s''\)，它是控制权传递给语句 \(S_2\) 时的起始状态。在状态 \(s''\) 中执行 \(S_2\) 的结果给出了状态 \(s'\)，它是整个复合语句的结果。

规则 [IF-FALSEBSS] 表达如下：在状态 \(s\) 中，我们必须对布尔条件 \(b\) 求值。如果 \(b\) 求值为 \(\text{ff}\)，则执行 \(\text{if } b \text{ then } S_1 \text{ else } S_2\) 的效果就是在状态 \(s\) 中执行 \(S_2\) 的效果。同样，规则 [IF-TRUEBSS] 表示我们必须在状态 \(s\) 中对布尔条件 \(b\) 求值，并且执行该语句的效果就是在起始状态 \(s\) 中执行 \(S_1\) 的效果。

同样，有两条规则描述 \(\text{while}\) 语句的效果。规则 [WHILE-FALSEBSS] 表示，如果条件 \(b\) 在状态 \(s\) 中求值为 \(\text{ff}\)，则 \(\text{while } b \text{ do } S\) 给出最终状态 \(s\)——我们永远不会进入循环。

表 4.3 中的所有规则都是结构性的，因为它们是语法导向的。此外，我们迄今描述的每条规则在第 35 页的意义上都是组合性的，即前提中的过渡仅使用结论中提到的语法片段的直接组成部分。换句话说，使用此类规则，我们可以通过找到语句直接组成部分所做的状态变化来找到复合语句的状态变化。

然而，规则 (WHILE-TRUEBss) 无法做到组合性。这是因为前提中出现了 **while b do S**。原因在于，我们对 **while** 循环执行的语义描述本质上是 *递归* 的——我们先对条件求值来执行循环。如果 \(b\) 求值为 true，我们执行循环体，然后重新进入循环。

### 4.2.2 关于构建推导树

大步骤过渡规则描述了任意 **Bims** 语句的预期行为，事实上，过渡 \(\langle S, s \rangle \rightarrow s'\) 的推导树包含了在起始状态 \(s\) 中执行语句 \(S\) 的所有信息。

### 一个大示例

我们现在将逐步讲解一个大示例，旨在说明为过渡构建推导树的方法。一如既往，阅读文本时最好准备好铅笔和纸。

我们考虑语句

```
S = i:=6; while i ≠ 0 do (x:= x + i;i:= i-2)
```

并让 \(s\) 为由 \(sx = 5\) 给出的状态。是否存在过渡 \(\langle S, s \rangle \rightarrow s'\)？如果有，\(s'\) 是什么？通过构建推导树，我们可以找到 \(s'\)。在此过程中，我们将发现计算的所有中间状态，正如我们现在将看到的那样。

我们定义过渡关系 \(\rightarrow\) 为从公理出发，由过渡规则可以得出的那些过渡。因此，如果存在过渡 \(\langle S, s \rangle \rightarrow s'\)，这 *按定义* 告诉我们必须存在一棵推导树，其根标记为过渡

```
$\langle \text{i:=6; while i} \neq 0 \text{ do (x:= x + i;i:= i-2)}, s \rangle \rightarrow s'$.
```

我们现在将使用先前概述的自顶向下递归策略来构建这个推导。

由于我们的过渡规则是语法导向的，根过渡必须

