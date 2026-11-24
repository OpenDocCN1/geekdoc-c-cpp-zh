

| Parse stack | Input stream | Comment |
| :--- | :--- | :--- |
| 0 | read A read B ... | 移入 read |
| 0 read 1 | A read B ... | 移入 id(A) 并通过 stmt -> read id 归约 |
| 0 | stmt read B ... | 移入 stmt 并通过 stmt.list -> stmt 归约 |
| 0 stmt.list 2 | read B sum ... | 移入 stmt.list |
| 0 stmt.list 2 read 1 | B sum := ... | 移入 read |
| 0 stmt.list 2 | stmt sum := ... | 移入 id(B) 并通过 stmt -> read id 归约 |
| 0 stmt.list 2 | stmt.list sum := ... | 移入 stmt 并通过 stmt.list -> stmt.list stmt 归约 |
| 0 stmt.list 2 | sum := ... | 移入 id(sum) |
| 0 stmt.list 2 id 3 | : = A + ... | 移入 id(sum) |
| 0 stmt.list 2 id 3 = 5 | A + B ... | 移入 id(A) 并通过 factor -> id 归约 |
| 0 stmt.list 2 id 3 = 5 | factor + B ... | 移入 factor 并通过 term -> factor 归约 |
| 0 stmt.list 2 id 3 = 5 | term + B ... | 移入 term |
| 0 stmt.list 2 id 3 = 5 term 7 | + B write ... | 移入，通过 expr -> term |
| 0 stmt.list 2 id 3 = 5 | expr write ... | 移入 + 并通过 add.op -> + 归约 |
| 0 stmt.list 2 id 3 = 5 expr 9 | add.op B write ... | 移入 add.op |
| 0 stmt.list 2 id 3 = 5 expr 9 add.op 10 | B write sum ... | 移入 id(B) 并通过 factor -> id 归约 |
| 0 stmt.list 2 id 3 = 5 expr 9 add.op 10 | factor write sum ... | 移入 factor 并通过 term -> factor 归约 |
| 0 stmt.list 2 id 3 = 5 expr 9 add.op 10 | term write sum ... | 移入 term |
| 0 stmt.list 2 id 3 = 5 expr 9 add.op 10 term 13 | write sum ... | 通过 expr -> expr add.op term 归约 |
| 0 stmt.list 2 id 3 = 5 | expr write sum ... | 移入 expr |
| 0 stmt.list 2 id 3 = 5 | write sum ... | 移入，通过 stmt -> id := expr |
| 0 stmt.list 2 | stmt.list write sum ... | 移入 stmt 并通过 stmt.list -> stmt 归约 |
| 0 stmt.list 2 | write sum ... | 移入 stmt.list |
| 0 stmt.list 2 write 4 | sum ... | 移入 write |
| 0 stmt.list 2 write 4 | factor write sum ... | 移入 id(sum) 并通过 factor -> id 归约 |
| 0 stmt.list 2 write 4 | term write sum ... | 移入 factor 并通过 term -> factor 归约 |
| 0 stmt.list 2 write 4 term 7 | write sum ... | 移入 term |
| 0 stmt.list 2 write 4 | expr write sum ... | 移入，通过 expr -> term |
| 0 stmt.list 2 write 4 expr 6 | write sum ... | 移入 write |
| 0 stmt.list 2 | stmt.list write sum ... | 通过 stmt -> write expr 归约 |
| 0 stmt.list 2 | stmt.list write sum ... | 移入 stmt 并通过 stmt.list -> stmt.list stmt 归约 |
| 0 stmt.list 2 | write sum / ... | 移入 stmt.list |
| 0 stmt.list 2 write 4 | sum / 2 ... | 移入 write |
| 0 stmt.list 2 write 4 | factor / 2 ... | 移入 id(sum) 并通过 factor -> id 归约 |
| 0 stmt.list 2 write 4 | term / 2 ... | 移入 factor 并通过 term -> factor 归约 |
| 0 stmt.list 2 write 4 term 7 | / mult.op 2 ... | 移入 term |
| 0 stmt.list 2 write 4 term 7 mult.op 11 | 2 $$ ... | 移入 / 并通过 mult.op -> / 归约 |
| 0 stmt.list 2 write 4 term 7 mult.op 11 | factor $$ ... | 移入 mult.op |
| 0 stmt.list 2 write 4 | term $$ ... | 移入 number (2) 并通过 factor -> number 归约 |
| 0 stmt.list 2 write 4 term 7 | $$ ... | 移入 factor 并通过 term -> term mult.op factor 归约 |
| 0 stmt.list 2 write 4 | expr $$ ... | 移入 term |
| 0 stmt.list 2 write 4 expr 6 | $$ ... | 通过 expr -> term 归约 |
| 0 stmt.list 2 | stmt.list $$ ... | 移入 expr |
| 0 stmt.list 2 | stmt.list $$ ... | 通过 stmt -> write expr 归约 |
| 0 stmt.list 2 | $$ ... | 移入 stmt 并通过 stmt.list -> stmt.list stmt 归约 |
| 0 | $$ ... | 移入 stmt.list |
| [done] | program ... | 移入 $$ 并通过 program -> stmt.list $$ 归约 |

图 2.30 表驱动 SLR(1) 分析器对求和与平均程序的追踪。分析栈中的状态以粗体显示。分析栈中的符号仅为了清晰起见；分析算法不需要它们。分析从栈中的 CFSM 初始状态（状态 0）开始。当我们通过 program -> stmt.list $$ 归约时结束，再次暴露状态 0 并将 program 压入输入流。

### 示例 2.41
### 带有 ε 产生式的 CFSM

一个并行程序（或操作系统）等待来自另一个进程或 I/O 设备的信号。

如果我们查看计算器语言的 CFSM，会发现只有状态 0 需要更改，以允许空语句列表。

### 项目

```
stmt.list -> • stmt
becomes
stmt.list -> • ε
which is equivalent to
stmt.list -> • ε •
or simply
stmt.list -> • •
```

### 完整的状态如下

| 项目 | 动作 |
|---|---|
| program -> • stmt.list $$ | 遇到 stmt.list 时移入并转至 2 |
| stmt.list -> • stmt.list stmt | 遇到 $$ 时归约（弹出 0 个状态，将 stmt.list 压入输入） |
| stmt.list -> • stmt stmt | 在 stmt list 上移入并转至 3 |
| stmt -> • id := expr | 遇到 read 时移入并转至 1 |
| stmt -> • read id | 遇到 write 时移入并转至 4 |
| stmt -> • write expr | |

### 项目的前瞻符号

```
stmt.list -> • •
```

是 FOLLOW(stmt.list)，即结束标记 $$。由于 $$ 不出现在该状态中任何其他项目的前瞻符号中，我们的文法仍然是 SLR(1)。值得注意的是，ε 产生式通常会阻止文法成为 LR(0)：如果这样的产生式与一个点在终结符之前的项目共享一个状态，我们将无法在不向前看的情况下决定是否“识别” ε。

### 检查你的理解

- 37. 右句型的句柄是什么？
- 38. 解释特征有限状态机在 LR 分析中的意义。
- 39. LR 项目中点（•）的意义是什么？
- 40. 什么区分了 LR 状态的基集与闭包？
- 41. 什么是移入-归约冲突？在各种 LR 家族分析器中如何解决？
- 42. 概述自底向上分析器驱动程序执行的步骤。
- 43. yacc/bison 生成什么类型的分析器？ANTLR 呢？
- 44. 为什么 LR(0) 文法中从不存在 ε 产生式？

## 2.3.5 语法错误

### 示例 2.42 C 中的语法错误

假设我们正在分析一个 C 程序，在预期语句的上下文中看到了以下代码片段：

```
A = B : C + D;
```

我们将在扫描器出现冒号后立即在 B 之后检测到语法错误。此时最简单的做法是打印错误消息并停止。然而，这种天真的方法通常是不可接受的：这意味着编译器的每次运行最多只能发现一个语法错误。由于大多数程序（至少最初）包含许多此类错误，我们现在真的需要尽可能多地发现它们（我们也希望继续查找语义错误）。为此，我们必须修改分析器和/或输入流的状态，以便即将到来的标记是可接受的。我们可能希望关闭代码生成，禁用编译器的后端；由于输入不是有效程序，代码将无用，花时间创建它也没有意义。

一般来说，语法错误恢复一词适用于任何允许编译器在遇到语法错误时继续查找程序中后面其他错误的技术。高质量的语法错误恢复对于任何生产质量的编译器都是必不可少的。恢复技术越好，编译器就越有可能正确识别其他错误（尤其是附近的错误），并且越不容易混淆并在程序后面宣布虚假的级联错误。

### 深入探讨

在配套网站上，我们探讨了几种可能的语法错误恢复方法。在恐慌模式下，编译器编写者定义了一小组“安全符号”，用于界定输入中的干净点。分号通常结束一条语句，在许多语言中是一个不错的选择。当发生错误时，编译器删除输入标记，直到找到一个安全符号，然后“回退分析器”（例如，从递归下降子程序返回），直到找到该符号可能出现的上下文。短语级恢复通过在文法的不同产生式中使用不同的“安全”符号集（在表达式中使用右括号；在声明中使用分号）来改进此技术。上下文相关的前瞻符号通过区分给定产生式可能出现的各种上下文来获得进一步的改进，在一个

