

### 推论 4.3.6 (健全性)
令 s 和 t 为 MPT(A)-项。若 MPT(A) \vdash s = t，则 P(MPT(A)) / \leftrightarrow \vdash s = t。

### 推论 4.3.7 (健全性)
令 p 和 q 为两个闭合 MPT(A)-项。若 MPT(A) \vdash p = q，则 p \Leftrightarrow q。

最后这个推论指出，通过使用进程理论对闭合项进行推理，只有双模相等的项才能被证明等价。在假设模型捕捉了关于进程的适当直觉（例如，关于动作执行的操作直觉）的前提下，该属性保证用于推导等式的等式理论不会导致错误。该属性的逆命题，即地面完备性，假设进程理论足够强，能够推导出闭合项之间的所有双模相等。也就是说，假设两个闭合 MPT(A)-项 p 和 q 是双模相等的，可以证明 p 和 q 也是可推导相等的，即 MPT(A) \vdash p = q。下面给出的地面完备性证明的思路是，通过中间结果 MPT(A) \vdash p = p + q 和 MPT(A) \vdash p + q = q 来证明 MPT(A) \vdash p = q。显然，这些中间结果蕴含 MPT(A) \vdash p = p + q = q。要理解这一思路背后的直觉，请回顾练习 4.2.3 中引入的和项概念。地面完备性证明的关键思想是，如果 p 和 q 是双模相等的，那么 p 的每个和项必须是 q 的和项，反之亦然。这意味着 p 作为一个整体可以被视为 q 的一个和项，q 作为一个整体可以被视为 p 的一个和项，这对应于上述提到的中间结果。

地面完备性证明需要以下两个引理。

### 引理 4.3.8 (迈向完备性)
令 p 为闭合 MPT(A)-项。若存在闭合项 p' 和 a \in A 使得 p \rightarrow p'，则 MPT(A) \vdash p = a.p' + p。

证明 该属性通过对 p 的结构进行归纳来证明。

- (i) p == 0。此情况不可能发生，因为 0 \not\rightarrow。
- (ii) 对于某些 b \in A 和闭合项 p'，p == b.p'。假设 p \rightarrow p' 蕴含 b == a 且 p' == p'。因此，MPT(A) \vdash p = p + p = b.p' + p = a.p' + p。
- (iii) 对于某些闭合项 p_1 和 p_2，p == p_1 + p_2。由 p \rightarrow p' 可知，p_1 \rightarrow p' 或 p_2 \rightarrow p'。由归纳假设，(1) p_1 \rightarrow p' 蕴含 MPT(A) \vdash p_1 = a.p' + p_1，(2) p_2 \rightarrow p' 蕴含 MPT(A) \vdash p_2 = a.p' + p_1。若 p_1 \rightarrow p'，则 MPT(A) \vdash p = p_1 + p_2 = (a.p' + p_1) + p_2 = a.p' + (p_1 + p_2) = a.p' + p。若 p_2 \rightarrow p'，则 MPT(A) \vdash p = p_1 + p_2 = p_1 + (a.p' + p_2) = a.p' + (p_1 + p_2) = a.p' + p。

## 4.3 项模型

### 引理 4.3.9
令 p、q 和 r 为闭合 MPT(A)-项。若 (p + q) + r \leftrightarrow r，则 p + r \leftrightarrow r 且 q + r \leftrightarrow r。

证明 参见练习 4.3.5。

### 定理 4.3.10 (地面完备性)
理论 MPT(A) 是项模型 P(MPT(A))/\leftrightarrow 的地面完备公理化，即，对于任何闭合 MPT(A)-项 p 和 q，P(MPT(A))/\leftrightarrow \models p = q 蕴含 MPT(A) \vdash p = q。

证明 假设 P(MPT(A))/\leftrightarrow \models p = q，即 p \leftrightarrow q。必须证明 MPT(A) \vdash p = q。只需证明，对于所有闭合 MPT(A)-项 p 和 q，

p + q \leftrightarrow q 蕴含 MPT(A) \vdash p + q = q

以及，对于所有闭合 MPT(A)-项 p 和 q，

p \leftrightarrow p + q 蕴含 MPT(A) \vdash p = p + q。

这些性质足以证明定理，理由如下。假设性质 (4.3.1) 和 (4.3.2) 成立。若 p \leftrightarrow q，则由双模相等的自反性（即 p \leftrightarrow p 且 q \leftrightarrow q）以及双模相等是 P(MPT(A)) 上的合同这一事实，可得 p + p \leftrightarrow p + q 和 p + q \leftrightarrow q + q。MPT(A) 对 P(MPT(A))/\leftrightarrow 的健全性，更具体地说是公理 A3 的有效性，蕴含 p + p \leftrightarrow p 和 q + q \leftrightarrow q。利用双模相等的对称性和传递性，可得 p \leftrightarrow p + q 和 p + q \leftrightarrow q。因此，性质 (4.3.2) 和 (4.3.1) 分别得出 MPT(A) \vdash p = p + q 和 MPT(A) \vdash p + q = q。这些最后的结果可以组合起来证明 MPT(A) \vdash p = p + q = q。

性质 (4.3.1)，即对于所有闭合 MPT(A)-项 p 和 q，p + q \leftrightarrow q 蕴含 MPT(A) \vdash p + q = q，通过对闭合项 p 和 q 中符号总数（计算常量和动作前缀算符）进行归纳来证明。性质 (4.3.2) 的证明类似，因此省略。

归纳证明如下。假设对于某些闭合 MPT(A)-项 p 和 q，p + q \leftrightarrow q。归纳的基例对应于 p 和 q 中符号总数等于二的情况，即 p 和 q 都等于 0。利用公理 A3，显然可得 MPT(A) \vdash 0 + 0 = 0，从而证明了基例。归纳步骤的证明基于项 p 的结构进行情况分析。

- (i) 假设 p == 0。由表 4.1 中的公理可直接得出 MPT(A) \vdash p + p + q = 0 + q = q + 0 = q。
- (ii) 假设对于某些 a \in A 和闭合项 p'，p == a.p'。则 p \xrightarrow{a} p'，因此 p + q \xrightarrow{a} p'。由于 p + q == q，也存在某个闭合项 q' 使得 q \xrightarrow{a} q' 且 p' == q'。根据引理 4.3.8（迈向完备性），MPT(A) \vdash q = a.q' + q。由 p' == q'，如同本定理证明的第一部分，可得 p' + q == q' 且 q' + p' == p'，进而由归纳假设，MPT(A) \vdash p' + q' = q' 且 MPT(A) \vdash p' + p' = p'。结合这两个结果，得 MPT(A) \vdash p' + q' = p' + p' = p' + q' = q'。最后，MPT(A) \vdash p + q = a.p' + q = a.q' + q = q。
- (iii) 假设对于某些闭合项 p_1 和 p_2，p == p_1 + p_2。由于 (p_1 + p_2) + q == q，根据引理 4.3.9，p_1 + q == q 且 p_2 + q == q。因此，由归纳假设，MPT(A) \vdash p_1 + q = q 且 MPT(A) \vdash p_2 + q = q。结合这些结果，得 MPT(A) \vdash p + q = (p_1 + p_2) + q = p_1 + (p_2 + q) = p_1 + q = q，从而完成证明。

### 推论 4.3.11 (地面完备性)
令 p 和 q 为任意闭合 MPT(A)-项。若 p \leftrightarrow q，则 MPT(A) \vdash p = q。

此时一个有趣的观察是，本节构造的项模型与等式理论 MPT(A) 的初始代数（定义见定义 2.3.26 和定义 2.3.19）是同构的。练习 4.3.6 要求证明这一事实。

## 练习

- 4.3.1 考虑项 $a.(b.(c.0 + d.0))$、$a.(b.c.0 + b.d.0)$ 和 $a.b.c.0 + a.b.d.0$。按照图 4.1 的示例，给出这些项的迁移系统。
- 4.3.2 考虑项 $a.c.0 + b.d.0$ 和 $a.c.0 + b.c.0$。给出这些项的迁移系统。
- 4.3.3 证明双模相等是定义 4.3.1 中定义的项代数 $\mathbb{P}(\text{MPT}(A))$ 上动作前缀算符 $a. (a \in A)$ 的合同，即完成定理 4.3.3（合同性）的第二个证明。
- 4.3.4 通过证明公理 A1 至 A3 的有效性，完成定理 4.3.5（健全性）的证明。
- 4.3.5 证明引理 4.3.9。
- 4.3.6 给出进程理论 MPT(A) 的初始代数（参见定义 2.3.19）。证明该代数与定义 4.3.4 中给出的项模型同构。
- 4.3.7 考虑表 4.1 中的进程理论 MPT(A)。证明 *不* MPT(A) \vdash a.x + a.y = a.(x + y)（其中 a \in A 且 x、y 为项）。（提示：构造一个不验证该等式的理论 MPT(A) 的模型）。
- 4.3.8 证明项 a.(0 + 0) + a.0 和 a.0 + a.0 的迁移系统不是同构的（如练习 3.1.10 所定义），而 a.(0 + 0) 和 a.0 是同构的。这意味着同构性不是代数 P(MPT(A)) 上的合同关系。可以通过允许迁移系统中的状态被迁移系统空间中的同构状态替换，将同构性转化为合同关系。证明以这种方式将同构性转化为合同关系，正好得到双模相等，即，两个迁移系统是双模相等的，当且仅当它们通过将一些可达状态替换为同构状态而变得同构。

## 4.4 空进程

进程理论 MPT(A) 是一个*最小*理论；在其中无法表达太多内容。无法处理的一个方面是成功终止。第 3 章的语义框架区分了终止状态和死锁状态；在 MPT(A) 中无法做出这种区分。此问题已在示例 3.1.9 和 4.2.2（公主还是老虎？）中讨论，说明从规范角度来看，这种区分是有意义的。成功终止与不成功终止之间的区别在引入第 6 章的顺序组成时也被证明是必不可少的。

为了便于描述进程，通常的做法是采用现有的进程理论，并添加一个常量或一个算符以及公理。扩展有两种类型。第一种扩展仅允许比以前更方便地描述某些进程。第二种扩展可能允许描述在原始理论中无法描述的进程。第 4.5 节讨论了第一种类型的扩展；本节讨论了第二种类型的扩展，即允许区分成功终止和不成功终止的扩展。

为了表达成功终止，引入了新常量 1，称为空进程或终止常量。将空进程 1 扩展到进程理论 MPT(A) 中，得到进程

