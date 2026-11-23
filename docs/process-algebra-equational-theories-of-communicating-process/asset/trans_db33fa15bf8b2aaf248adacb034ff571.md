

![](img/619ff34883e27f18a1edbc94b2635249_200_0.png)

图 6.3. TSP_rec(A) 的守恒性结果。

在递归上下文中。回顾，原则 AIP 和 AIP- 仅在带有投影算子的上下文中才有意义。请注意，被守护性的定义（定义 5.5.8）适用于 (TSP + PR)rec(A)-项。

### 定理 6.6.1（递归原则）
递归原则 RDP、RDP-、RSP 和 AIP- 在项模型 P((TSP + PR)rec(A)) /<-> 中有效。原则 AIP 在此模型中无效。RDP、RDP- 和 RSP 在模型 P((TSP_rec(A)) /<-> 中也有效。

原则 RDP（进而 RDP-）在上述两个模型中的有效性直接从过程理论及其项模型的构造中得出。定理 5.5.23（P((BSP + PR)rec(A)) /<-> 中 AIP- 的有效性）的证明可推广到理论 (TSP + PR)rec(A) 的上下文中，表明原则 AIP- 在 P((TSP + PR)rec(A)) /<-> 中有效。P((TSP + PR)rec(A)) /<-> 中 AIP 的无效性源自用于说明模型 P((BSP + PR)rec(A)) /<-> 中 AIP 无效性的同一示例（参见定理 5.5.20）。假设 RSP 在模型 P((TSP + PR)rec(A)) /<-> 中有效，则其在 P((TSP_rec(A)) /<-> 中的有效性源于以下事实：(TSP + PR)rec(A) 是 TSP_rec(A) 的基守恒扩展，遵循定理 5.5.11（BSP_rec(A) 中 RSP 的有效性）证明中的推理。最后，P((TSP_rec(A)) /<-> 中 RSP 的有效性源自定理 5.5.29（递归原则之间的关系）及以下命题。

### 命题 6.6.2（HNF 属性）
过程理论 (TSP + PR)rec(A) 满足 HNF 属性，如定义 5.5.24（头范式）所定义。

### 证明
证明通过对完全被守护的 (TSP + PR)rec(A)-项 s 的结构进行归纳，类似于命题 5.5.26（(BSP + PR)rec(A) 的 HNF 属性）的证明。当前证明中的六个情况有五个是命题 5.5.26证明中对应情况的直接改编。第六个情况是 s == s' . s'' 的情况，其中 s' 和 s'' 是两个完全被守护的 (TSP + PR)_rec(A)-项。然后通过归纳可知，s' 和 s'' 均可改写为头范式，分别记为 t' 和 t''。命题 5.5.25（头范式）蕴含：存在一个自然数 n \in N，使得对于任意 i < n，存在 a_i \in A 和 (TSP + PR)_rec(A)-项 t_i，使得

(TSP + PR)_rec(A) \vdash t' = \sum_{i<n} a_i . t_i + (t')。然后，应用 (TSP + PR)_rec(A) 的公理，(TSP + PR)_rec(A) \vdash s = t' . t'' = (\sum_{i<n} a_i . t_i + (t')) . t'' = \sum_{i<n} a_i . (t_i . t'' + (t'')).

该推导中的最后一项是头范式，从而完成证明。

## 6.6.2 再探栈

在第 5.6 节中，栈已使用带递归的 BSP(A) 进行规范。为此，即使数据集 D 是有限的，也需要无限多个递归方程。使用本章介绍的附加语法，可以给出栈的替代规范，并证明其与原规范相等。只要从中取出栈中元素的集合 D 是有限的，这些规范就是有限的，这表明了顺序组合的有用性。

回顾定义 5.5.19（广义选择），\sum- 符号的使用仅允许用于有限索引集。使用 TSP_rec(A) 的语法，给定有限数据集 D，栈的递归规范 E 可给出如下：

Stack2 = 1 + \sum_{d \in D} push(d).Stack2 . pop(d).Stack2.

请注意，此规范是被守护的。在该方程中，当将元素 d 压入栈时，会返回到 Stack2，Stack2 可以继续向栈中压入更多元素或立即终止。最终，d 可以从栈中弹出，此时栈为空，之后可以终止或重新开始。请注意，使用第 6.5.2 节的迭代算子，此规范也可给出如下：

Stack2 = (\sum_{d \in D} push(d).Stack2 . pop(d).1)^* .

第 5.6 节和上文给出的两种栈描述在可推导意义上等价。

### 命题 6.6.3（栈）
(TSP_rec + RSP)(A) ⊢ Stack1 = Stack2.

为证明此命题，引入以下记法：对于任意 \( d \in D \) 和任意序列 \( \sigma \in D^* \),

\( X_\epsilon \equiv Stack2, \)
\( X_{d\sigma} \equiv Stack2 \cdot pop(d).X_\sigma. \)

受 Stack1 和 Stack2 的迁移系统启发，已证明 \( X_\epsilon \) 是 \( Stack1 \) 的一个解，且 \( X_\sigma \) 是所有 \( \sigma \) 的 \( S_\sigma \) 的一个解。为此，必须证明以下方程：

- \( (TSP + E)(A) \vdash X_\epsilon = X_\epsilon, \)
- \( (TSP + E)(A) \vdash X_\epsilon = 1 + \sum_{d \in D} push(d).X_d, \)
- \( (TSP + E)(A) \vdash X_{d\sigma} = pop(d).X_\sigma + \sum_{e \in D} push(e).X_{ed\sigma}. \)

第一个方程是平凡的。第二和第三个方程的推导如下。

\( (TSP + E)(A) \vdash \)
\( X_\epsilon = Stack2 \)
\( = 1 + \sum_{d \in D} push(d).Stack2 \cdot pop(d).Stack2 \)
\( = 1 + \sum_{d \in D} push(d).(Stack2 \cdot pop(d).X_\epsilon) \)
\( = 1 + \sum_{d \in D} push(d).X_d \)

并且

\( (TSP + E)(A) \vdash \)
\( X_{d\sigma} = Stack2 \cdot pop(d).X_\sigma \)
\( = \left(1 + \sum_{e \in D} push(e).Stack2 \cdot pop(e).Stack2\right) \cdot pop(d).X_\sigma \)
\( = 1 \cdot pop(d).X_\sigma + \left(\sum_{e \in D} push(e).Stack2 \cdot pop(e).Stack2\right) \cdot pop(d).X_\sigma + \)
\( \quad \left(\sum_{e \in D} push(e).Stack2 \cdot pop(e).Stack2\right) \cdot pop(d).X_\sigma \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).Stack2 \cdot pop(e).Stack2 \cdot pop(d).X_\sigma \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).Stack2 \cdot \left(pop(e).Stack2 \cdot pop(d).X_\sigma\right) \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).Stack2 \cdot pop(e).\left(Stack2 \cdot pop(d).X_\sigma\right) \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).Stack2 . pop(e).X_{d\sigma} \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).(Stack2 . pop(e).X_{d\sigma}) \)
\( = pop(d).X_\sigma + \sum_{e \in D} push(e).X_{ed\sigma}. \)

至此，已表明任何 Stack2 的解也是 Stack1 的解。由于涉及的两个递归规范均为被守护的，使用 RSP，它们在模型 P((TSP_rec(A)) /<-> 中各有且仅有一个解。因此，(TSP_rec + RSP)(A) |- Stack1 = Stack2，从而证明了上述命题。

请注意，上述推导使用了包含递归变量的项上顺序组合的结合律。这无法避免，表明在带有递归的上下文中，结合律公理 A5 是有意义的，而它可以从基本理论 TSP(A) 中省略而不会产生太多后果，如第 6.2 节所述。

## 6.6.3 某些表达性方面

在第 5.8 节中，介绍了理论 BSP_grrec(A)，并表明在 BSP(A) 上下文中，被守护的有限递归与正则过程一致。栈过程在 BSP(A) 上不可有限定义（参见定义 5.7.5（可定义性））。它不能指定为闭合的 BSP_grrec(A)-项，也不是正则的。因此，本节中 Stack2 的被守护有限递归规范表明，带有被守护有限递归的 TSP 比 BSP_grrec(A) 更具表达性。事实上，Stack2 的规范表明，TSP(A) 上的有限被守护递归规范允许指定非正则过程，换句话说，非正则过程在 TSP(A) 上是可有限定义的。仔细研究这些表达性方面很有趣，特别是与被守护性（可定义性定义所要求的）的关系。

请注意，允许任意递归的一般理论 BSP_rec(A) 和 TSP_rec(A) 具有同等的表达性，如定义 5.7.2（表达性）所定义。过程理论 BSP_rec(A) 已足够强大，可以指定所有可计数可计算过程，参见第 5.7 节。与顺序组合的扩展不会影响理论的表达性，原因在于根本限制：可计算递归规范只能指定可计数过程。此外，请回顾定理 5.7.7（BSP(A) 上可定义的过程），它指出一个过程在 BSP(A) 上可定义当且仅当它是有限分支的。这一结果也适用于带有顺序组合的上下文，即，一个过程在 TSP(A) 上可定义当且仅当它是有限分支的。然而，在允许非被守护递归
