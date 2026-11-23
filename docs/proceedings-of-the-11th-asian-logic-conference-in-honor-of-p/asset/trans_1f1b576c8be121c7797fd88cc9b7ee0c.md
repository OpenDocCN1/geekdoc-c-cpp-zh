

因此，例如，
A^3(000) = A(\lambda), A^3(010) = A(0), A^3(011) = A(00),
A^3(100) = A(01), A^3(101) = A(10), A^3(110) = A(11), A^3(111) = A(000).

那么，以下关系成立。

A^{n+1}(0, x_1, \cdots, x_n) = A^n(x_1, \cdots, x_n)

对于给定的神谕 A，我们将 \(\xi^n\) 解释为 A^n。

如果 S 是一个强制条件，且 F 是相对于每个 S 的扩展 X 的神谕的重言式，则我们说 S 强制 F。假设 r 是正整数。相对化命题演算的一个公式被称为 r-查询公式，如果它具有以下形式。

[[q_0^{(1)} \leftrightarrow \xi^n(q_1^{(1)}, \cdots, q_n^{(1)})] \wedge \cdots \wedge [q_0^{(r)} \leftrightarrow \xi^n(q_1^{(r)}, \cdots, q_n^{(r)})]] \Rightarrow H,

其中每个 q_j^{(i)} 都是命题变量，H 是无查询公式。H 可能包含每个 q_j^{(i)} 的出现，也可能包含其他命题变量的出现。

对于相对化公式 F，我们令 \(\ell(F)\) 表示 F 的长度，即命题变量、常数（0 和 1）、逻辑连接词、查询符号（\(\xi^n\)）、标点符号和括号的总出现次数。

如果存在一个多项式 p 具有以下性质，则神谕 D 被称为 r-Dowd 神谕：对于每个相对于 D 是重言式的 r-查询公式 F，存在一个强制条件 S，使得 S 是 D 的子函数，S 的定义域的基数最多为 p(\(\ell(F)\))，并且 S 强制 F。

有关 Dow 类型泛化性的更正式处理，请参见 [1-3,6]。

## 3. 先前结果回顾

在 3.1 小节中，我们引用了 [1, 第 3 节] 中的一些定义和结果。在 3.2 小节中，我们对先前结果进行了说明。

### 3.1. 我们先前论文的回顾

我们从定义“良好 r-查询公式”开始。

### 定义 3.1. [4,5]

- (1) 假设 n 是正整数，且每个 \(\alpha_1, \cdots, \alpha_n\) 要么是命题变量，要么是常数（0 或 1）。那么，公式

$\xi^n(\alpha_1, \cdots, \alpha_n)$

被称为查询。

- (2) 两个查询 $\xi^n(\alpha_1, \cdots, \alpha_n)$ 和 $\xi^n(\beta_1, \cdots, \beta_n)$ 如果存在 $i \in \{1, \cdots, n\}$ 使得 $\alpha_i$ 和 $\beta_i$ 均为常数且 $\alpha_i \neq \beta_i$，则称为 *不相交*。注意，如果它们不相交，则以下字符串集合不相交。$\{x_1 \cdots x_n \in \{0, 1\}^n : \forall i (\alpha_i \text{ is a constant} \to x_i = \alpha_i)\}$，和 $\{x_1 \cdots x_n \in \{0, 1\}^n : \forall i (\beta_i \text{ is a constant} \to x_i = \beta_i)\}$。

- (3) 假设 $r \ge 2$。相对化公式 $F$ 如果形式为 $[ (q_0^{(1)} \Leftrightarrow \xi^n(\cdots)) \wedge \cdots \wedge (q_0^{(r)} \Leftrightarrow \xi^n(\cdots)) ] \Rightarrow H$，其中每个 $q_0^{(1)}, \cdots, q_0^{(r)}$ 是命题变量，$H$ 是无查询公式，每个 $\xi^n(\cdots)$ 是查询，且查询两两不相交，则称为 *良好 r-查询公式*。

**示例 3.1.** 令 $F_1$ 为以下公式。$[ (q_0^{(1)} \Leftrightarrow \xi^3(0, 0, q_3^{(1)})) \wedge (q_0^{(2)} \Leftrightarrow \xi^3(0, 1, q_3^{(2)})) \wedge (q_0^{(3)} \Leftrightarrow \xi^3(1, 0, q_3^{(3)})) ] \Rightarrow [(q_0^{(1)} \vee q_0^{(2)}) \wedge q_0^{(3)}]$。此外，令 $F_2$ 为以下公式。$[ (q_0^{(1)} \Leftrightarrow \xi^3(0, 0, q_3^{(1)})) \wedge (q_0^{(2)} \Leftrightarrow \xi^3(0, 1, q_3^{(2)})) \wedge (q_0^{(3)} \Leftrightarrow \xi^3(q_3^{(1)}, 1, q_3^{(3)})) ] \Rightarrow [(q_0^{(1)} \vee q_0^{(2)}) \wedge q_0^{(3)}]$。那么，$F_1$ 是良好 3-查询公式。另一方面，$F_2$ 不是良好 3-查询公式，因为第二个查询和第三个查询不相交。

接下来，我们定义“部分强制”的概念。

### 定义 3.2.

假设 $n$ 是正整数且 $X$ 是强制条件。

- (1) 在 2.3 小节中，对于每个神谕 $A$，我们定义 $n$ 元函数 $A^n$。同样地，我们定义一个 $n$ 元布尔（部分）函数 $X^n$。即，对于每个 $j < 2^n$ 使得 $z(j) \in \text{dom}X$，$X^n(\text{the } (j+1)\text{st } n\text{-bit string}) = X(\text{the } (j+1)\text{st string})$。

- (2) 对于每个长度为 \( n \) 的字符串 \( u \)，令 \( u = u_1 \cdots u_n$，我们定义元符号 \( *_{u,1}, \cdots, *_{u,n} \) 如下。对于每个 \( j = 1, \cdots, n \),

\( *_{u,j} \) 表示 \(\begin{cases} \text{(empty expression)}, & \text{if } u_j = 1, \\ \text{- (negation symbol)}, & \text{otherwise.} \end{cases}\)

此外，如果 \( u \in \text{dom } X^n \)，我们定义一个元符号 \( *_u \) 如下。

\( *_u \) 表示 \(\begin{cases} \text{(empty expression)}, & \text{if } X^n(u) = 1, \\ \text{- (negation symbol)}, & \text{otherwise.} \end{cases}\)

- (3) 假设 \( q \) 是命题变量，\( \xi^n(\alpha_1, \cdots, \alpha_n) \) 是按定义 3.1 (1) 意义下的查询。令 \( A \) 为所有字符串 \( u \) 的集合，使得 \( |u| = n$ 且公式 \( *_{u,1} \alpha_1 \wedge \cdots \wedge *_{u,n} \alpha_n \) 可满足。假设 \( A \subseteq \text{dom } X^n \)。那么，我们令元符号

\( [q \Leftrightarrow \xi^n(\alpha_1, \cdots, \alpha_n)]^X \)

表示所有形式为

\( (*_{u,1} \alpha_1 \wedge \cdots \wedge *_{u,n} \alpha_n) \Rightarrow *_u \ q, \)

的合取，其中 \( u \in A \)。

- (4) 假设 \( r \ge 2$ 是自然数且 \( F \) 是形式为

\( [(q_0^{(1)} \Leftrightarrow \xi^n(\alpha_1^{(1)}, \cdots, \alpha_n^{(1)})) \wedge (q_0^{(2)} \Leftrightarrow \xi^n(\alpha_1^{(2)}, \cdots, \alpha_n^{(2)})) \wedge \cdots \wedge (q_0^{(r)} \Leftrightarrow \xi^n(\alpha_1^{(r)}, \cdots, \alpha_n^{(r)}))] \Rightarrow H. \)

的良好 \( r \)-查询公式。

此外，假设 \( S \) 是强制条件且 \( X^n$ 的定义域包含从第二个查询开始的 \( F$ 的所有查询相关字符串。那么，句子“\( S \) 相对于 \( X^n \) 部分强制 \( F \)”表示 \( S \) 强制以下 1-查询公式：

\( [(q_0^{(1)} \Leftrightarrow \xi^n(\alpha_1^{(1)}, \cdots, \alpha_n^{(1)})) \wedge [q_0^{(2)} \Leftrightarrow \xi^n(\alpha_1^{(2)}, \cdots, \alpha_n^{(2)})]^X \wedge \cdots \wedge [q_0^{(r)} \Leftrightarrow \xi^n(\alpha_1^{(r)}, \cdots, \alpha_n^{(r)})]^X] \Rightarrow H. \)

注意，以下每个谓词 \( \Psi_1(F) \) 和 \( \Psi_2(S, F, X) \) 都是原始递归的。

\( \Psi_1(F) \equiv \) “\( F \) 是良好 \( r \)-查询公式”，

\( \Psi_2(S, F, X) \equiv \) “\( S \) 相对于 \( X \) 部分强制 \( F \)”。

备注：有关定义 3.1 和定义 3.2 的更正式处理，请参见 [4, §4.2]，其中“良好 \( r \)-查询公式”被称为“解纠缠 \( r \)-查询公式”，且技术术语“部分强制”未明确使用。在 [2] 中，符号 rDO1 代替 rGEN1 使用。这些名称的动机分别是“r-Dowd 神谕”和“Dowd 意义下的 r-泛型神谕”。

### 定义 3.3.

[4, 第 38-39 页] 假设 r >= 2。

- (1) 假设 F 是至少包含一个查询符号出现的相对化公式。那么，F 的维数表示使得查询符号 ξ^n 在 F 中至少出现一次的最大自然数 n。维数记为 dimF。

- (2) 对于每个正整数 n，我们令 Func(n) 表示从 {z(0), z(1), ..., z(2^n - 1)} 到 {0, 1} 的所有函数的集合。

- (3) 对于每个正整数 r, k, c, n，我们令 rGEN1(k, c, n) 表示所有函数 S ∈ Func(n) 的集合，具有以下性质：对于每个 r-查询公式 F，使得
  - ℓ(F) >= c, dimF = n, F 是良好的，且
  - F 是相对于 S 的重言式，
  存在一个函数 S'，使得
  - S' 是 S 的子函数，|domS'| <= ℓ(F)^k，且
  - S' 相对于 S 部分强制 F，
  其中 ℓ(F) 是 F 的长度（参见 2.3 小节）。

- (4) 对于每个正整数 r, k, c，我们令 rGEN1(k, c) 表示所有神谕 X 的集合，使得
  - ∀n >= 1, X | z(2^n) ∈ rGEN1(k, c, n)，
  其中符号 | 表示函数对其定义域给定子集的限制（参见 2.1 小节）。

- (5) 我们定义 rGEN1 如下，其中并集遍及所有正整数 k 和 c。
  - rGEN1 = ⋃_{k,c>=1} rGEN1(k, c)。

### 引理 3.1.

[4, 第 41 页] 假设 r, k, c 和 n 是正整数。假设 r >= 2，且 k, c 足够大。令 N 表示 2^n。那么，以下成立。

```
|Func(n) - rGEN1(k, c, n)| <= 2^{N-(n+2)} (1)
```

### 引理 3.2.

[4, 定理 4.5] 对于每个 r >= 2，所有 r-Dowd 神谕的集合等于 rGEN1。

