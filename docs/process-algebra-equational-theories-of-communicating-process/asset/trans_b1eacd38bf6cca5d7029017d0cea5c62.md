
并行过程理论的基本公理，它们无法从其他公理推导出来。但是，除了 SC1 之外，它们可以对所有封闭项推导。（如果将 CM1、CM2 和 CM4 的对应项添加到理论中，如定理 7.4.3 的证明所示，那么也可以对封闭项推导 SC1。）

## 定理 7.4.4（标准并发）

对于封闭的 BCP(A, $\gamma$)-项，标准并发公理 SC2–7 可从 BCP(A, $\gamma$) 的其他公理推导出来。

证明 对于公理 SC2 的性质，通过结构归纳法证明。

根据定理 7.4.3（消去），假设 p 是封闭的 BSP(A)-项。

- (i) 假设 p == 0。因此，BCP(A, $\gamma$) $\vdash p || 1 = 0 || 1 = 1 || 0 + 0 || 1 = 0 + 0 = 0 = p$。

- (ii) 假设 p == 1。BCP(A, $\gamma$) $\vdash p || 1 = 1 || 1 + 1 || 1 + 1 || 1 = 0 + 0 + 1 = 1 = p$。

- (iii) 假设 p == a.q，其中动作 a $\in$ A 且 q 为封闭的 BSP(A)-项。则 BCP(A, $\gamma$) $\vdash p || 1 = a.q || 1 + 1 || a.q + a.q || 1 = a.(q || 1) + 0 + 0 = a.q = p$。

- (iv) 假设 p == p1 + p2，其中 p1 和 p2 为封闭的 BSP(A)-项。则 BCP(A, $\gamma$) $\vdash p || 1 = p1 || 1 + p2 || 1 = p1 || 1 + p2 || 1 + 0 + p1 || 1 + p2 || 1 = p1 || 1 + p2 || 1 + 1 || p1 || 1 + 1 || p2 || 1 + p2 || 1 = p1 || 1 + p2 || 1 = p1 + p2 = p$。

公理 SC3 的证明同样直接。再次假设 p 是封闭的 BSP(A)-项。

- (i) 假设 p == 0。因此，BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = 1 || 0 + 1 || 1 + 0 = 1 = 1$。

- (ii) 假设 p == 1。BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = 1 || 1 + 1 || 1 = 1 + 1 = 1$。

- (iii) 假设 p == a.q，其中动作 a $\in$ A 且 q 为封闭的 BSP(A)-项。BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = a.q || 1 + a.q || 1 + 1 || 1 = 0 + 1 = 1$。

- (iv) 假设 p == p1 + p2，其中 p1 和 p2 为封闭的 BSP(A)-项。则 BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = (p1 + p2) + 1 || p1 + 1 || p2 + 1 = 1 || p1 + 1 || 1 + p2 + 1 = 1 + 1 = 1$。

对于其他四个公理，该定理通过对封闭 BCP(A, $\gamma$)-项 p、q 和 r 中符号总数的自然归纳法同时证明。假设符号总数为 k。根据定理 7.4.3（消去），再次假设 p、q 和 r 是 BSP(A)-项。证明的基例，即符号数为三且因此所有三个项均为 1 或 0 的情况，留给读者。在归纳步骤中，可以假设所有四个等式对包含总共少于 k 个符号的所有封闭项三元组成立，其中 k 为某个自然数。由于 p 是封闭的 BSP(A)-项，根据命题 5.5.25（HNF 属性），可以假设 p 可以写成如下形式：

\(p \equiv \sum_{i<n} a_i.p_i (+1)\),

对于某个自然数 n >= 0、原子动作 a_i 和比 p 符号更少的封闭项 p_i，以及一个可能存在也可能不存在的 1 加数项。对于公理 SC6，考虑以下推导，在第五步使用归纳法（关于公理 SC4）：

BCP(A, $\gamma$) $\vdash (p || q) || r = (((\sum_{i<n} a_i.p_i (+1)) || q) || r
= ((\sum_{i<n} a_i.p_i || q (+1) || q) || r
= (\sum_{i<n} a_i.(p_i || q) || r
= \sum_{i<n} a_i.((p_i || q) || r)
= \sum_{i<n} a_i.(p_i || (q || r))
= \sum_{i<n} a_i.p_i || (q || r)
= (\sum_{i<n} a_i.p_i || (q || r))(+1 || (q || r))
= (\sum_{i<n} a_i.p_i (+1)) || (q || r)
= p || (q || r).

对于公理 SC7，除了 p 之外，q 也以求和符号表示：

\(q \equiv \sum_{j<m} b_j.q_j (+1)。

对于自然数 m >= 0、动作 b_j $\in$ A 和更简单的封闭项 q_j。以下推导在第六步使用归纳假设。请注意，通信合并只有在其两个参数都有终止选项时才具有终止选项（一个 1 加数项）。因此，在推导的倒数第二步中，可以添加可选的 1 加数项，因为通信合并运算符的结果右参数由于左合并运算符的出现而没有终止选项。

BCP(A, $\gamma$) $\vdash (p || q) || r =
= ((\sum_{i<n} a_i.p_i (+1)) | (\sum_{j<m} b_j.q_j (+1))) || r

```
= \left( \sum_{i<n} \sum_{j<m} a_i.p_i \mid b_j.q_j \right) || r (+1 || r)
= \left( \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).(p_i || q_j) \right) || r
= \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).(p_i || q_j) || r
= \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).((p_i || q_j) || r)
= \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).(p_i || (q_j || r))
= \left( \sum_{i<n} a_i.p_i \right) || \left( \sum_{j<m} b_j.q_j || r \right)
= \left( \sum_{i<n} a_i.p_i (+1) \right) || \left( \sum_{j<m} (b_j.q_j (+1)) || r \right)
= \sum_{i} a_i.p_i (+1) || r
```

对于公理 SC5，所有三个项都以求和符号表示，因此除了之前的假设之外，

```
r \equiv \sum_{k<l} c_k.r_k (+1)
```

对于自然数 l >= 0、c_k in A 和更简单的封闭项 r_k。请注意，形式为 (p | q) | r 和 p | (q | r) 的项只有在 p、q 和 r 三者都包含 1 加数项时才包含 1 加数项。以下推导在第四步使用归纳假设和通信函数的结合律。

```
BCP(A, \gamma) \vdash (p | q) | r
= \left( \sum_{i<n} a_i.p_i (+1) | \sum_{j<m} b_j.q_j (+1) \right) | r
= \left( \sum_{i,j \text{ with } \gamma(a_i,b_j) \text{ defined}} \gamma(a_i,b_j).(p_i || q_j) (+1) \right) | r
= \sum_{i,j,k \text{ with } \gamma(a_i,b_j,c_k) \text{ defined}} \gamma(\gamma(a_i,b_j),c_k).((p_i || q_j) || r_k) (+1)
= \sum_{i,j,k \text{ with } \gamma(a_i,b_j,c_k) \text{ defined}} \gamma(a_i, \gamma(b_j,c_k)).(p_i || (q_j || r_k)) (+1)
= \left( \sum_{i} a_i.p_i (+1) \right) | \left( \sum_{j,k \text{ with } \gamma(b_j,c_k) \text{ defined}} \gamma(b_j,c_k).(q_j || r_k) (+1) \right)
= p | q | r
```

因此，SC5-7 对于所有封闭项三元组（符号总数为 k）均已证明。这一事实现在用于以下推导，证明 SC4 对于所有封闭项三元组（符号总数为 k）成立：

```
BCP(A, \gamma) \vdash (p || q) || r
= (p || q) || r + r || (p || q) + (p || q) || r
= (p || q || q || p || q) || r + r || (p || q) + r || (p || q)
= (p || q) || r + q || (p || p) || r + r || (p || q) + r || (p || q)
+ r || (p || q) + r || (q || p) + r || (p || q)
= p || (q || r) + q || ((p || r) + p || (q || r)) + r || (q || p)
+ (r || p) || q + r || (q || p) + p || (q || r)
= p || (q || r) + q || ((r || p) + p || (q || r)) + r || (q || p)
+ (r || p) || q + r || (q || p) + p || (q || r)
= p || (q || r) + (q || r) || p + p || (q || r) + (q || r) || p
+ r || (p || q) || q + r || (p || p) || p + r || (q || r)
= p || (q || r) + (q || r) || p + p || (q || r) + (q || r) || p
+ r || (p || q) || q + r || (q || p) || p + p || (q || r)
= p || (q || r) + (q || r) || p + p || (q || r)
= p || (q || r).
```

归纳法随后证明了该定理对所有封闭 BCP(A, $\gamma$)-项的 SC4-7 成立。□

由于公理 SC4，在 x || y || z 等表达式中无需编写括号。因此，引入了广义并行组成的记号，类似于记号 5.5.19（广义选择）。考虑公理 SC2，空进程项集合的并行组成结果为空过程。

## 记号 7.4.5（广义合并）

令 I \subset N 为自然数的某个有限索引集，j \in N \setminus I 为不在 I 中的新索引，且对于所有 i \in I \cup {j}，t_i 为包含合并运算符 || 的某个进程理论中的任意项。

```
||_{i \in \emptyset} t_i \equiv 1 and ||_{i \in I \cup \{j\}} t_i \equiv t_j ||_{i \in I} t_i.
```

同样，基于公理 SC5，可以引入通信合并的广义记号，重要的是要注意通信合并没有单位元（这意味着该记号不能定义在空索引集上）。

## 记号 7.4.6（广义通信合并）

令 I \subset N 为自然数的某个有限非空索引集，j \in N \setminus I 为不在 I 中的新索引，且对于所有 i \in I \cup {j}，t_i 为包含通信合并运算符 | 的某个进程理论中的任意项。

```
|_{i \in \{j\}} t_i \equiv t_j and |_{i \in I \cup \{j\}} t_i \equiv t_j |_{i \in I} t_i.
```

使用这些记号，可以制定以下展开定理。
