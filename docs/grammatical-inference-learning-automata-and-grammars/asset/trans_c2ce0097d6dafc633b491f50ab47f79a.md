

### 表 12.1. 观测表。

| | λ | a | b |
|---|---|---|---|
| λ | 0 | * | 1 |
| a | * | 0 | 0 |
| b | 1 | 1 | * |
| aa | 0 | 0 | * |
| ab | 0 | * | * |

### 算法 12.4: GOLD-合法性检查。

```
Algorithm 12.4: GOLD-check legality.
Input: a table (STA, EXP, OT)
Output: a Boolean indicating if the table is legal or not
OK <- true;
/* check if STA is prefix-closed */
for s in STA do
  if Pref(s) ⊄ STA then OK <- false
end
for e in EXP do
  /* check if EXP is suffix-closed */
  if Pref(e) ⊄ EXP then OK <- false
end
/* check if all is legal */
for s in STA do
  for e in EXP do
    for p in Pref(e) do
      if (sp ∈ STA ∧ OT[s][e] ≠ OT[sp][p⁻¹e] then OK <- false
    end
  end
end
return OK
```

使用算法 12.4 进行检查。该算法的复杂度可以轻松改进（参见练习 12.1）。在实践中，一个好的策略是将数据存储在关联表中，以字符串为键、标签为值，并在观测表中仅操作表的键。这使得合法性问题易于处理。

### 定义 12.3.2 (空洞)

表 (STA, EXP, OT) 中的一个空洞是一对 (u, e)，使得 OT[u][e] = *。

一个空洞对应于缺失的观测。

### 定义 12.3.3 (完整表)

表 (STA, EXP, OT) 是完整的（或没有空洞），当且仅当 ∀u ∈ STA, ∀e ∈ EXP, OT[u][e] ∈ {0, 1}。

| | λ | a |
|---|---|---|
| λ | 0 | 1 |
| a | 1 | 0 |
| b | 1 | 0 |
| aa | 0 | 0 |
| ab | 1 | 0 |

| | λ | a |
|---|---|---|
| λ | 0 | 1 |
| a | 1 | 0 |
| b | 0 | 1 |
| aa | 0 | 1 |
| ab | 1 | 0 |

(a) 一个观测表，由于行 aa 而不是封闭的。

(b) 一个完整且封闭的观测表。

图 12.9。

### 定义 12.3.4 (行)

我们将 OT[u] 称为由 u 索引的行，并说两行 OT[u] 和 OT[v] 对 OT 兼容（或 u 和 v 对 OT 一致），当且仅当 ∃e ∈ EXP：(OT[u][e] = 0 且 OT[v][e] = 1) 或 (OT[u][e] = 1 且 OT[v][e] = 0)。我们用 u ≡OT v 表示这一点。

目标不是检测两行是否兼容，而是检测它们是否不兼容。

### 定义 12.3.5 (明显不同的行)

行 u 和 v 对 OT 来说是明显不同的（OD）（我们也写 OT[u] 和 OT[v] 是明显不同的），当且仅当 ∃e ∈ EXP：OT[u][e], OT[v][e] ∈ {0, 1} 且 OT[u][e] ≠ OT[v][e]。

### 示例 12.3.2

表 12.1 是不完整的，因为它有空洞。行 OT[λ] 和 OT[a] 不兼容（且明显不同），但行 OT[aa] 与 OT[λ] 和 OT[a] 都兼容。

## 12.3.2 完整表

我们现在考虑理想（尽管不现实）的设置，即表中没有空洞。

## 12.3.3 从完整且封闭的表构建 DFA

当满足某些条件时，从表 (STA, EXP, OT) 构建自动机可以非常容易地完成：

- STA 中标记状态的字符串集是前缀闭合的。
- 集合 EXP 是后缀闭合的。
- 表应为完整：空洞对应于未确定的信息片段，
- 表应为封闭。

| | λ | a |
|---|---|---|
| λ | 0 | 1 |
| a | 1 | 0 |
| b | 1 | 0 |
| aa | 0 | 1 |
| ab | 1 | 0 |

| | a | b |
|---|---|---|
| qε | qa | qa |
| qa | qε | qa |

![](img/95878dcde648d53d16168218a2f181c3_262_0.png)

图 12.10. 一个表及其对应的自动机。

一旦这些条件成立，我们可以使用算法 GOLD-BUILDAUTOMATON (12.5) 将表转换为 DFA。

### 算法 12.5: GOLD-构建自动机。

```
Input: a closed and complete observation table (STA, EXP, OT)
Output: a DFA A = (Σ, Q, qε, FA, FR, δ)
Q ← {q_r : r ∈ RED};
FA ← {q_w : w ∈ RED ∧ OT[w][ε] = 1};
FR ← {q_w : w ∈ RED ∧ OT[w][ε] = 0};
for q_w ∈ Q do
    for a ∈ Σ do δ(q_w, a) ← q_u : u ∈ RED ∧ OT[u] = OT[wa]
end
return (Σ, Q, qε, FA, FR, δ)
```

### 示例 12.3.3

考虑表 12.10(a)。我们可以应用算法 12.5 的构造并获得 Q = {qε, qa}，FA = {qa}，FR = {qε}，且 δ 由转换表 12.10(b) 给出。可以构建自动机 12.10(c)。

### 定义 12.3.7 (一致表)

给定自动机 A 和观测表 (STA, EXP, OT)，当以下条件成立时，A 与 (STA, EXP, OT) 一致：

- OT[u][ε] = 1 => ue ∈ LPA(A),
- OT[u][w] = 0 => ue ∈ LFR(A).

LPA(A) 是 A 由接受状态识别的语言，而 LFR(A) 是 A 由拒绝状态识别的语言。

### 定理 12.3.1 (一致性定理)

设 (STA, EXP, OT) 为一个封闭且完整的观测表。如果 STA 是前缀闭合且 EXP 是后缀闭合，则 GOLD-BUILDAUTOMATON((STA, EXP, OT)) 与 (STA, EXP, OT) 中的信息一致。

证明 证明是直接的，因为 GOLD-BUILDAUTOMATON 直接从 (STA, EXP, OT) 的数据构建一个 DFA。

## 12.3.4 从数据构建表

第二个问题是如何从样本中获得表。此时，我们希望表与样本一致，并且只是样本的另一种表示。给定样本 S 和一个前缀闭合的状态集 RED，总是可以构建一组实验 EXP，使得表 (STA, EXP, OT) 包含 S 中的所有信息（且不包含其他信息！）。可能有多种可能的表，每种对应我们希望考虑的 RED 状态集。并且，当然，在大多数情况下，这些表将会有空洞。

### 算法 12.6: GOLD-构建表。

```
Input: a sample S = <S+, S->, a set RED prefix-closed
Output: table (STA, EXP, OT)
EXP <- SUFF(S);
BLUE <- RED · Σ \ RED;
for p ∈ RED ∪ BLUE do
    for e ∈ EXP do
        if p·e ∈ S+ then OT[p][e] <- 1
        else
            if p·e ∈ S- then OT[p][e] <- 0 else OT[p][e] <- *
        end
    end
end
return <STA, EXP, OT>
```

算法 GOLD-BUILDTABLE (12.6) 构建与给定样本和特定 RED 集对应的表。

### 示例 12.3.4

这里给出了为样本 S = {(aa, 1), (bbaa, 1), (aba, 0)} 和 RED 状态集 {λ, a} 构建的表 12.2。我们没有输入 '*' 符号以提高可读性（即空单元格表示符号 *）。

## 12.3.5 更新表

我们注意到以下几点：

### 命题 12.3.2

如果存在 t ∈ BLUE 使得 OT[t] 与任何 OT[s]（其中 s ∈ RED）明显不同，那么无论我们如何填充 (STA, EXP, OT) 中的空洞，该表都不会是封闭的。

### 表 12.2. GOLD-BUILDTABLE (((aa, 1), (bbaa, 1), (aba, 0)), {λ, a}).

| λ | a | aa | ba | aba | baa | bbaa |
|---|---|---|---|---|---|---|
| λ | | 1 | 1 | 0 | 0 | 1 |
| a | | | | | | |
| b | | | | | 1 | |
| aa | 1 | | | | | |
| ab | | 0 | | | | |

换句话说，如果一个 BLUE 状态与所有 RED 状态都明显不同，那么即使正确猜测每个 * 也不够。这意味着在尝试填充空洞之前，应该先将此 BLUE 状态提升。

## 12.3.6 算法 GOLD

现在可以描述一般算法。它由四个步骤组成，需要四个子算法：

- (i) 给定样本 S，算法 GOLD-BUILDTABLE (12.6，第 248 页) 构建一个初始表，其中 RED = {λ}，BLUE = Σ 且 E = SUFF(S)。
- (ii) 找到一个与所有 RED 状态都明显不同（OD）的 BLUE 状态。将此 BLUE 状态提升到 RED 并重复。
- (iii) 填充剩余的空洞（使用算法 GOLD-FILLHOLES）。如果填充空洞失败，则返回 PTA（使用算法 BUILD-PTA (12.1，第 239 页)）。
- (iv) 使用算法 GOLD-BUILDAUTOMATON (12.5，第 247 页) 构建自动机。如果它与原始样本不一致，则改为返回 PTA。

## 12.3.7 算法的一次运行

### 示例 12.3.5

我们提供算法 GOLD (12.7) 的一次运行示例。
我们使用以下样本：

```
$S_+ = \{bb, abb, bba, ba, bbb\}$
$S_- = \{a, b, aa, ba, bab\}$.
```

我们首先构建与 RED = {λ} 对应的观测表。

现在，表 12.3 由于行 OT[b] 而不是封闭的。因此我们提升 q_b 并更新表，得到表 12.4。

### 表 12.3. 适用于 $S_+ = \{bb, abb, bba, ba, bbb\}$, $S_- = \{a, b, aa, ba, bab\}$ 和 RED = {λ} 的表。

| λ | a | b | aa | ab | ba | bb | abb | bba | bbb |
|---|---|---|---|---|---|---|---|---|---|
| λ | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 1 |
| a | 0 | 0 | | | | | | | |
| b | 0 | 0 | 1 | | | | | | |

