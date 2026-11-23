

该定理是分解若干进程并行组成的主要工具，并在余下部分中经常被使用。

### 定理 7.4.7（扩展定理）
令 \( I \subset \mathbf{N} \) 为自然数的某个有限非空索引集合，且对所有 \( i \in I \)，\( t_i \) 为任意 BCP\((A, \gamma)\)-项。

```
\(\text{BCP}(A, \gamma) \vdash \|_{i \in I} t_i = \sum_{\emptyset \neq J \subset I} (\|_{i \in J} t_i) \| (\|_{i \in I \setminus J} t_i) + |_{i \in I} t_i.\)
```

证明 证明通过对索引集 \( I \) 的基数进行归纳。在基数为 1 的基本情形中，假设索引集为单元素集 \(\{0\}\)，该定理归结为平凡的等式：\(\text{BCP}(A, \gamma) \vdash t_0 = t_0 \| 1 = t_0 = 0 + t_0\)。对于归纳步骤，假设该定理对所有基数为 \( k \)（其中 \( k \ge 1 \)）的索引集已被证明，并假设基数为 \( k+1 \) 的索引集 \( I \) 等于 \( K \cup \{k\} \)，其中 \( K = \{0, 1, \dots, k-1\} \)。下列推导在第三步中归纳地应用了扩展。第四步之后表达式中的前四个加数分别对应于索引集合（1）是 \( K \) 的非空真子集，（2）等于 \( K \)，（3）等于单元素集 \(\{k\}\)，以及（4）包含索引 \( k \) 和 \( K \) 的某个非空真子集的情况。合起来，这四种情况覆盖了 \( I (= K \cup \{k\}) \) 的所有非空真子集。这些观察澄清了推导的最后两步。

```
\(\text{BCP}(A, \gamma) \vdash\)
\(\|_{i \in I} t_i = (\|_{i \in K} t_i) \| t_k\)
\(= (\|_{i \in K} t_i) \| t_k + t_k \| (\|_{i \in K} t_i) + (\|_{i \in K} t_i) | t_k\)
\(= \left( \sum_{\emptyset \neq J \subset K} (\|_{i \in J} t_i) \| (\|_{i \in K \setminus J} t_i) + |_{i \in K} t_i \right) \| t_k\)
\(+ t_k \| (\|_{i \in K} t_i)\)
\(+ \left( \sum_{\emptyset \neq J \subset K} (\|_{i \in J} t_i) \| (\|_{i \in K \setminus J} t_i) + |_{i \in K} t_i \right) | t_k\)
\(= \sum_{\emptyset \neq J \subset K} (\|_{i \in J} t_i) \| ((\|_{i \in K \setminus J} t_i) \| t_k)\)
\(+ (\|_{i \in K} t_i) \| t_k\)
\(+ t_k \| (\|_{i \in K} t_i)\)
\(+ \sum_{\emptyset \neq J \subset K} ((\|_{i \in J} t_i) \| t_k) \| (\|_{i \in K \setminus J} t_i)\)
\(+ (|_{i \in K} t_i) | t_k\)
= \sum_{\emptyset \neq J \subsetneq I} (\parallel_{j \in J} t_j) \parallel (\parallel_{i \in I \setminus J} t_i)
+ \sum_{j \in J} (\parallel_{i \in I \setminus J} t_i) \parallel (\parallel_{i \in I \setminus J} t_i)
+ \sum_{J \subsetneq K \subsetneq I} (\parallel_{j \in J} t_j) \parallel (\parallel_{i \in I \setminus K} t_i)
+ \sum_{i \in I} (\parallel_{j \in J} t_j) \parallel (\parallel_{i \in I \setminus J} t_i)
+ | t_i.
= \sum_{i \in I} (\parallel_{j \in J} t_j) \parallel (\parallel_{i \in I} t_i) + | t_i.
```

期望的结果现在通过归纳得出。

扩展定理是将并行组成重写为顺序行为的重要手段。因此，理解其含义很重要。在定理的证明中，已经指出对于大小为一的索引集，它是一个平凡的陈述。对于基数为二的索引集，扩展定理恰好归约为理论 BCP(A, \(\gamma\)) 的公理 M。对于大小为三的索引集，它可以写成如下形式：

```
BCP(A, \(\gamma\)) \(\vdash\)
x \(\parallel\) y \(\parallel\) z = x \(\parallel\) (y \(\parallel\) z) + y \(\parallel\) (x \(\parallel\) z) + z \(\parallel\) (y \(\parallel\) z)
+ (x | y) \(\parallel\) z + (x | z) \(\parallel\) y + (y | z) \(\parallel\) x
+ x | y | z.
```

换句话说，在三个进程的并行组成中，第一步是来自三个进程之一的步骤（右侧项的前三个加数），或者是三个进程中两个进程之间的通信步骤（接下来的三个加数），或者是所有进程之间的同步（最后一个加数）。

本节余下部分简要考虑了并行进程的两种特殊情况：通信缺失的情况，以及仅允许握手通信（参见定义 7.2.2（握手通信））的情况。这些特殊情况在等式理论中导致了额外的公理，以捕捉对通信的适当限制，并导出了扩展定理的专门版本。

首先，考虑进程之间没有交互的情况。这可以通过假设通信函数在任何地方都未定义来捕捉，即 \(\gamma = \emptyset\)。进程之间没有交互的并行组成通常称为自由合并。在这种情况下，理论 BCP(A, \(\gamma\)) 的公理 SC3 可以增强为自由合并公理，如表 7.2 所示。该公理指出，两个进程的同步要么导致无作为（0），要么导致成功终止（1）。因此，通信动作确实不再可能。在由此产生的等式理论中，通信合并的作用归结为捕捉并行进程的终止选项。

| (BCP + 自由合并公理)(A, θ) |
|---------------------------|
| BCP(A, θ);                |
| -                         |
| x, y:                     |
| x \| y + 1 = 1 自由合并公理 |

表 7.2. 带有自由合并的基本通信进程。

对于封闭项，自由合并公理可从等式理论 BCP(A, θ) 的公理中推导。

### 命题 7.4.8（自由合并公理）
对于封闭的 BCP(A, θ)-项 p 和 q，BCP(A, θ) ⊢ p | q + 1 = 1。

证明 练习 7.4.7。

在存在自由合并公理的情况下，定理 7.4.7 的扩展定理可以简化。所有同时包含通信合并和左合并的项都可以省略，因为它们导致无作为。扩展中对应于并行组成中所有项的通信合并的加数仅表示一个可能的终止选项，即，该加数要么是 1，要么是 0。

### 定理 7.4.9（自由合并的扩展定理）
令 I ⊂ N 为自然数的某个有限非空索引集合，且对所有 i ∈ I，ti 为任意 (BCP + FMA)(A, θ)-项。

```
(BCP + FMA)(A, θ) ⊢ ||_{i∈I} ti = Σ_{i∈I} ti || (Σ_{j∈I\{i}} tj) + ||_{i∈I} ti.
```

证明 期望的结果直接从一般扩展定理（定理 7.4.7）得出，通过观察公理 FMA 意味着对于任意项 x、y 和 z，(BCP + FMA)(A, θ) ⊢ x | (y | z) = 0（练习 7.4.8）。

所考虑的第二种特殊情况是仅存在二进制通信的情况，此前称为握手，即通信函数 γ 满足对于任何原子动作 a、b、c，γ(a, b, c) 未定义（参见定义 7.2.2（握手通信））。这种情况也可以用一个额外的公理来表述，称为握手公理，如表 7.3 所示。该公理指出，任何涉及三个（或更多）进程的通信要么导致无作为，要么导致成功终止。

| (BCP + 握手公理)(A, γ) |
|-----------------------|
| BCP(A, γ):            |
| -                     |
| x, y, z:              |
| x \| y \| z + 1 = 1 握手公理 |

表 7.3. 带有握手通信的基本通信进程（其中 \(\gamma\) 为握手通信函数）。

在假设握手通信函数的情况下，握手公理对所有封闭项均可推导。此外，得到了以下扩展定理。

### 定理 7.4.10.（扩展定理，握手通信）
令 \(I \subset \mathbf{N}\) 为自然数的某个有限非空索引集合，且对所有 \(i \in I\)，\(t_i\) 为任意 (BCP + HA)(\(A, \gamma\))-项。

```
(BCP + HA)(A, \(\gamma\)) \(\parallel_{i \in I} t_i = \sum_{i \in I} t_i \parallel (\|_{j \in I \backslash \{i\}} t_j) + \sum_{i,j \in I, i \neq j} (t_i \parallel t_j) \parallel (\|_{k \in I \backslash \{i,j\}} t_k) + |_{i \in I} t_i.\)
```

证明 该结果源自定理 7.4.7 的扩展定理，以及观察到公理 HA 意味着对于项 x、y、z 和 w，(BCP + HA)(\(A, \gamma\)) \(\vdash (x | y | z) \parallel w = 0\)。

## 练习

### 7.4.1

使用 BCP(\(A, \gamma\)) 的公理，将以下项写成不含并行和封装算子的形式（即，消除 \(\parallel\)、\(\|\) 和 \(\partial_H\)）。唯一定义的通信是 \(\gamma(a, b) = c\) 且 \(H = \{a, b\}\)。

- (a) \(a.a.1 \| b.b.1\);
- (b) \(\partial_{\{b\}}(a.a.1 \| b.b.1)\);
- (c) \((a.1 + b.1) \| (a.1 + b.1)\);
- (d) \(\partial_{\{b\}}((a.1 + b.1) \| (a.1 + b.1))\);
- (e) \(a.a.a.1 \| a.a.a.1\).

### 7.4.2

令 \(\gamma(a, b) = c\) 为唯一定义的通信，并令 \(H = \{a, b\}\)。证明 \(\partial_H(c.(a.1 + b.1) \| b.1)\) 是无死锁的，其中

