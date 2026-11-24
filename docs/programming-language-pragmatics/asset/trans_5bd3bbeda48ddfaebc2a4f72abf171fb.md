

```
procedure match(expected)
if input.token = expected then consume.input.token()
else parse.error
```

```
-- this is the start routine:
```

```
procedure program
case input.token of
id, read, write, $$ :
stmt_list
match($$)
otherwise parse.error
```

```
procedure stmt_list()
case input.token of
id, read, write : stmt(); stmt_list()
$$ ; skip -- epsilon production
otherwise parse.error
```

```
procedure stmt()
case input.token of
id : match(id); match(:=); expr()
read : match(read); match(id)
write : match(write); expr()
otherwise parse.error
```

```
procedure expr()
case input.token of
id, number, (: term(); term_tail()
otherwise parse.error
```

```
procedure term_tail()
case input.token of
+, - : add_op(); term(); term_tail()
), id, read, write, $$ :
skip -- epsilon production
otherwise parse.error
```

```
procedure term()
case input.token of
id, number, (: factor(); factor.tail()
otherwise parse.error
```

图 2.17 计算器语言的递归下降分析器。执行从过程 program 开始。递归调用跟踪出对分析树的遍历。未显示用于保存此树（或某些类似结构）以供编译器后续阶段使用的代码。（续）

```
procedure factor(tail)
case input.token of
  *, / : mult.op(); factor(tail)
  +, -, ), id, read, write, $$ :
    skip        -- epsilon production
  otherwise parse.error
```

图 2.17（续）

```
procedure factor()
case input.token of
  id : match(id)
  number : match(number)
  ( : match(; expr(); match())
  otherwise parse.error
```

```
procedure add.op()
case input.token of
  + : match(+)
  - : match(-)
  otherwise parse.error
```

```
procedure mult.op()
case input.token of
  * : match(*)
  / : match(/)
  otherwise parse.error
```

图 2.17（续）

将分析树或程序片段的其他某些表示作为显式数据结构保存。要保存分析树本身，我们可以在执行表示这些子节点的递归子程序和 match 调用之前，立即分配并链接表示节点子节点的记录。我们需要向每个递归例程传递一个指向要扩展（即，其子节点将被发现）的记录的参数。过程 match 还需要将某些标记（例如，标识符和字面量的字符串表示）的信息保存在树的叶节点中。

如第 1 章所见，分析树包含大量无需为编译器其余部分保存的无关细节。因此，分析器显式构建完整分析树的情况很少。更常见的是，它生成抽象语法树或其他更简洁的表示。在递归下降编译器中，语法树可以通过仅在递归调用的一个子集中分配和链接记录来创建。

编写递归下降分析器时最棘手的部分是弄清楚哪些标记应该标记 case 语句的各个分支。每个分支代表一个产生式：即子程序所命名的符号的一种可能展开。标记给定分支的标记是那些预测该产生式的标记。标记 X 可能出于以下两种原因之一预测一个产生式：(1) 产生式的右部在递归展开时，可能生成以 X 开头的字符串，或 (2) 右部可能生成空串（即，它是 ε，或一串可能递归生成 ε 的非终结符），而 X 可能开始接下来内容的生成。

![](img/9006e3c672726689767509b65c889202_110_0.png)

图 2.18 使用图 2.16 的文法，示例 2.24 中求和与平均程序的分析树。

我们将在第 2.3.3 节中使用称为 FIRST 和 FOLLOW 的集合来形式化这一预测概念，并展示如何从 LL(1) 上下文无关文法自动推导它们。

## 检查你的理解

- 20. 分析的固有“大 O”复杂度是什么？实际编译器中使用的分析器的复杂度是多少？
- 21. 总结 LL 分析和 LR 分析的区别。其中哪一个也称为“自底向上”？“自顶向下”？哪一个也称为“预测”？“移进-归约”？“LL”和“LR”分别代表什么？

- 1. 生产编译器中最常见的是哪种分析器（自顶向下或自底向上）？
- 2. 为什么最右推导有时被称为规范推导？
- 3. LR(1) 中的 "1" 有什么意义？
- 4. 为什么我们可能想要（或需要）为不同的分析算法使用不同的文法？
- 5. 什么是 ε 产生式？
- 6. 什么是递归下降分析器？为什么它们主要用于小型语言？
- 7. 分析器如何构建显式分析树或语法树？

## 2.3.2 编写 LL(1) 文法

在设计递归下降分析器时，必须掌握编写和修改 LL(1) 文法的一定技巧。阻碍“LL(1)性”的两个最常见障碍是左递归和公共前缀。

### 示例 2.25 左递归

如果存在非终结符 A，使得对于某个 α 有 A =>+ A α，则称该文法为左递归。13 最简单的情况是产生式右部的第一个符号与左部符号相同。以下是示例 2.21 中的文法，它无法自顶向下分析：

```
id.list --> id.list.prefix ;
id.list.prefix --> id.list.prefix , id
                --> id
```

问题出在第二和第三个产生式中；在 id.list.prefix 分析例程中，当输入为 id 时，预测分析器无法确定应该使用哪个产生式。（回顾，左递归在自底向上文法中是可取的，因为它允许递归结构被逐步发现，如图 2.15 所示。）

### 示例 2.26 公共前缀

当两个具有相同左部的不同产生式以相同的符号或符号串开头时，就会出现公共前缀。以下是 Algol 派生语言中常见的示例：

13 按照常规记法，我们使用字母表开头附近的大写罗马字母表示非终结符，使用字母表末尾附近的大写罗马字母表示任意文法符号（终结符或非终结符），使用字母表开头附近的小写罗马字母表示终结符（标记），使用字母表末尾附近的小写罗马字母表示标记串，并使用小写希腊字母表示任意符号串。

```
stmt -> id := expr
-> id ( argument.list ) -- procedure call
```

由于两个右部都以 id 开头，我们无法根据即将到来的标记在它们之间做出选择。

左递归和公共前缀都可以从文法中机械地消除。一般情况有点棘手（练习 2.25），因为预测问题可能是间接的（例如，S --> alpha A 且 A --> S beta，或 S --> alpha A、S --> beta B、A --> gamma，且 B --> delta c）。然而，我们可以从上面的示例中看到一般思路。

### 示例 2.27 消除左递归

我们对 id.list 的左递归定义可以替换为在示例 2.20 中看到的右递归变体：

```
id.list -> id id.list.tail
id.list.tail -> , id id.list.tail
id.list.tail -> ;
```

### 示例 2.28 左提取

我们对 stmt 的公共前缀定义可以通过一种称为左提取的技术变为 LL(1)：

```
stmt -> id stmt.list.tail
stmt.list.tail -> := expr | ( argument.list )
```

当然，仅消除左递归和公共前缀并不能保证使文法成为 LL(1)。存在无数种非 LL 语言——即不存在 LL 文法的语言——而消除左递归和公共前缀的机械变换对它们的文法也同样适用。幸运的是，实践中出现的少数非 LL 语言通常可以通过为分析算法添加一两个简单的启发式规则来处理。

### 示例 2.29 分析“悬空 else”

“不完全是 LL”结构最著名的示例出现在类似 Pascal 的语言中，其中 if 语句的 else 部分是可选的。自然的文法片段

```
stmt -> if condition then.clause else.clause | other.stmt
then.clause -> then stmt
else.clause -> else stmt | ;
```

是歧义的（因此既不是 LL 也不是 LR）；它允许 if C1 then if C2 then S1 else S2 中的 else 与任一 then 配对。不那么自然的文法片段

```
stmt -> balanced_stmt | unbalanced_stmt
balanced_stmt -> if condition then balanced_stmt else balanced_stmt | other.stmt
unbalanced_stmt -> if condition then stmt
| if condition then balanced_stmt else unbalanced_stmt
```

