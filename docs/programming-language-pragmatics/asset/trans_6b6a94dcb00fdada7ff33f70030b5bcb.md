

```
-- EPS values and FIRST sets for all symbols:
for all terminals c, EPS(c) := false; FIRST(c) := { c }
for all nonterminals X, EPS(X) := if X -> ε then true else false; FIRST(X) :=
repeat
    (outer) for all productions X -> Y1 Y2 ... Yk,
        (inner) for i in 1..k
            add FIRST(Yi) to FIRST(X)
            if not EPS(Yi) (yet) then continue outer loop
        EPS(X) := true
until no further progress
```

```
-- Subroutines for strings, similar to inner loop above:
function string:EPS(X1 X2 ... Xn)
    for i in 1..n
        if not EPS(Xi) then return false
    return true
function string:FIRST(X1 X2 ... Xn)
    return.value :=
    for i in 1..n
        add FIRST(Xi) to return.value
        if not EPS(Xi) then return
```

```
-- FOLLOW sets for all symbols:
for all symbols X, FOLLOW(X) :=
    repeat
        for all productions A -> α B β,
            add string:FIRST(β) to FOLLOW(B)
        for all productions A -> α B
            or A -> α B β, where string:EPS(β) = true,
            add FOLLOW(A) to FOLLOW(B)
    until no further progress
```

```
-- PREDICT sets for all productions:
for all productions A -> α
PREDICT(A -> α) := string:FIRST(A) U ( if string:EPS(α) then FOLLOW(A) else )
PREDICT(A -> α) := α := string:FIRST(A)
```

图 2.24 计算 FIRST、FOLLOW 和 PREDICT 集的算法。当且仅当具有相同左部的所有产生式的 PREDICT 集两两不相交时，该文法才是 LL(1) 文法。

```
EPS(α) ≡ if α ==>* ε then true else false
FIRST(α) ≡ {c : α ==>* c β}
FOLLOW(A) ≡ {c : S ==>* α A c β}
PREDICT(A -> α) ≡ FIRST(α) U ( if EPS(α) then FOLLOW(A) else )
```

PREDICT 的定义假设语言已加入结束标记——即 FOLLOW(S) = { $ }。请注意，长度大于一的字符串的 FIRST 集和 EPS 值是按需计算的；它们不会被显式存储。该算法保证终止（即收敛于一个解），因为 FIRST 集和 FOLLOW 集的大小受文法中终结符数量的限制。

在计算 PREDICT 集的过程中，如果发现某个记号属于多个具有相同左部的产生式的 PREDICT 集，那么该文法不是 LL(1) 文法，因为当左部位于分析栈顶（或我们正处于递归下降分析器中左部的子程序）且输入中出现该记号时，我们将无法选择使用哪个产生式。这种歧义称为 *预测-预测冲突*；它可能是因为同一个记号可以开启多个右部，或者因为它可以开启一个右部，并且在某些有效程序中也可以出现在左部之后，而某个可能的右部可以生成 \(\epsilon\)。

## 检查你的理解

- 29. 描述上下文无关文法中两种无法自顶向下分析的常见惯用法。
- 30. 什么是“悬挂 else”问题？现代语言中如何避免？
- 31. 讨论递归下降分析与表驱动自顶向下分析的异同。
- 32. 什么是 FIRST 集和 FOLLOW 集？它们用于什么？
- 33. 在什么情况下，自顶向下分析器会预测产生式 \(A \rightarrow \alpha\)？
- 34. 哪些“显而易见”的事实构成了 FIRST 集和 FOLLOW 集构建的基础？
- 35. 概述用于完成 FIRST 集和 FOLLOW 集构建的算法。我们如何知道何时完成？
- 36. 我们如何知道一个文法不是 LL(1) 文法？

## 2.3.4 自底向上分析

概念上，如我们在 2.3 节开头所见，自底向上分析器通过维护分析树中部分完成的子树森林来工作，每当它识别出输入字符串最右推导中某个产生式右部的符号时，就会将这些子树连接起来。它创建一个新的内部节点，并将连接在一起的树的根设为该节点的子节点。

在实践中，自底向上分析器几乎总是表驱动的。它将部分完成的子树的根保留在栈中。当它从扫描器接受新记号时，将记号移入栈中。当它识别出栈顶的几个符号构成一个右部时，通过将这些符号弹出栈并将左部压入栈中，将这些符号归约为其左部。栈的作用是自顶向下分析与自底向上分析之间的第一个重要区别：自顶向下分析器的栈包含分析器期望将来看到的内容列表；自底向上分析器的栈包含分析器过去已经看到的内容记录。

### 规范推导

我们之前还注意到，自底向上分析器的动作逆向追踪了最右（规范）推导。部分子树的根，从左到右，连同剩余输入，构成最右推导的句型。例如，在图 2.14 的右侧，我们有以下一系列步骤：

### 示例 2.36 id 列表的推导

| 栈内容（部分树的根） | 剩余输入 |
| :--- | :--- |
| ε | A, B, C; |
| id (A) | , B, C; |
| id (A) , | B, C; |
| id (A) , id (B) | , C; |
| id (A) , id (B) , | C; |
| id (A) , id (B) , id (C) | ; |
| id (A) , id (B) , id (C) | ; |
| id (A) , id (B) , id (C) id_list_tail | ; |
| id (A) , id (B) , id_list_tail | ; |
| id (A) id_list_tail | ; |
| id_list | ; |

最后四行（那些不只是将记号移入森林的行）对应于最右推导：

```
id_list ==> id_list_tail
==> id , id_list_tail
==> id , id , id_list_tail
==> id , id , id ;
```

在分析的每一步中，需要连接在一起以表示逆向推导下一步的符号称为句型的 *句柄*。在上面的分析跟踪中，句柄已加下划线。

### 示例 2.37 计算器语言的自底向上文法

在我们的 id_list 示例中，直到整个输入都移入栈中后才找到句柄。通常情况并非如此。我们可以通过考察计算器语言的 LR 版本来获得一个更现实的示例，如图 2.25 所示。虽然图 2.16 的 LL 文法可以自底向上分析，但图 2.25 中的版本更可取，原因有二。首先，它为 stmt_list 使用了左递归产生式。左递归允许分析器在进行过程中折叠长语句列表，而不是等到整个列表都

```
1. program → stmt.list $$
2. stmt.list → stmt.list stmt
3. stmt.list → stmt
4. stmt → id := expr
5. stmt → read id
6. stmt → write expr
7. expr → term
8. expr → expr add.op term
9. term → factor
10. term → term mult.op factor
11. factor → ( expr )
12. factor → id
13. factor → number
14. add.op → +
15. add.op → -
16. mult.op → *
17. mult.op → /
```

移入栈中后再从末尾折叠。其次，它为 expr 和 term 使用了左递归产生式。这些产生式捕获了左结合性，同时仍将运算符及其操作数保留在同一个右部中，这是我们在自顶向下文法中无法做到的。

图 2.25 计算器语言的 LR(1) 文法。产生式已编号，以便在后续图中引用。

### 使用 LR 项目建模分析

假设我们要分析示例 2.24 中的求和与平均程序：

### 示例 2.38 “求和与平均”程序的自底向上分析

```
read A
read B
sum := A + B
write sum
write sum / 2
```

成功的关键在于弄清楚何时到达了右部的末尾——即，何时在分析栈顶有一个句柄。诀窍是跟踪我们在任何特定时间可能“正在进行中”的产生式集合，连同我们在这些产生式中可能所处的位置。

开始执行时，分析栈为空，我们位于 program 产生式的开头。（通常，我们可以假设只有一个左部为起始符号的产生式；很容易修改

