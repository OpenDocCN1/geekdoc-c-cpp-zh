

```
reg.names: array [0..k-1] of register.name := ["r1", "r2", ..., "rk"]
-- ordered set of temporaries
program -> stmt
stmt.next.free.reg := 0
program.code := ["main:"] + stmt.code + ["goto exit"]
while : stmt1 -> expr stmt, stmts
expr.next.free.reg := stmt.next.free.reg
L1 := new.label(); L2 := new.label()
stmt1.code := ["goto " L1] + [L2 ":"] + stmt.code + [L1 ":"] + expr.code
+ ["if " expr.reg "goto " L2] + stmts.code
if : stmt1 -> expr stmt, stmt2, stmts
expr.next.free.reg := stmt.next.free.reg
stmt1.next.free.reg := stmt.next.free.reg
L1 := new.label(); L2 := new.label()
stmt1.code := expr.code + ["if " expr.reg "goto " L1] + stmt.code + ["goto " L2]
+ [L1 ":"] + stmt2.code + [L2 ":"] + stmts.code
assign : stmt1 -> id expr stmt2
expr.next.free.reg := stmt.next.free.reg
stmt1.code := expr.code + [id.stp->name := expr.reg] + stmt2.code
read : stmt1 -> id, stmts
stmt1.code := ["a1" := "& id.stp->name"] --- file
+ ["call" if id.stp->type = int then "readint" else ... ]
+ [id.stp->name := a1] + stmts.code
write : stmt1 -> id expr stmts
expr.next.free.reg := stmt.next.free.reg
stmt1.code := ["a1" := "& id.stp->name"] --- file
+ ["a2" := expr.reg] --- value
+ ["call" if id.stp->type = int then "writeln" else ... ] + stmts.code
writeln : stmt1 -> stmt
stmt1.code := ["a1" := "& id.stp->name"] + ["call writeln"] + stmt.code
null : stmt -> epsilon
stmt.code := null
< : expr1 -> expr2, exprs
handle.op(expr1, expr2, exprs, "<")
> : expr1 -> expr2, exprs
handle.op(expr1, expr2, exprs, ">")
<= : expr1 -> expr2, exprs
handle.op(expr1, expr2, exprs, "<=")
id : expr -> epsilon
expr.reg := reg.names[expr.next.free.reg mod k]
expr.code := [expr.reg := expr.stp->name]
```

图 15.6 用于从语法树生成代码的属性文法。方括号界定单个目标指令。紧挨着表示指令内的连接：+ 运算符表示指令列表的连接。handle.op 宏在三个属性规则中使用。（续）

```
macro handle.op(result, L_operand, R_operand, op : syntax_tree.node)
result.reg := L_operand.reg
L_operand.next.free.reg := result.next.free.reg
R_operand.next.free.reg := result.next.free.reg + 1
if R_operand.next.free.reg < k
spill.code := restore.code := null
else
spill.code := ["*sp := reg.names[R_operand.next.free.reg mod k]"]
+ ["sp := sp - 4"]
restore.code := ["sp := sp + 4"]
+ ["reg.names[R_operand.next.free.reg mod k] := *sp"]
result.code := L_operand.code + spill.code + R_operand.code
+ [result.reg := L_operand.reg op R_operand.reg] + restore.code
```

### 图 15.6（续）

第 4 章中，产生式左侧的 while : stmt 等表示法表明，语法树中的 while 节点是几种 stmt 节点之一；它可以作为其父产生式右侧的 stmt。在我们的属性文法片段中，program、expr 和 stmt 都具有包含指令序列的综合属性 code。Program 具有从编译器命令行获得的类型为 string 的继承属性 name。Id 具有指向标识符符号表项的综合属性 sp。Expr 具有指示运行时将保存计算表达式值的寄存器的综合属性 reg。Expr 和 stmt 具有继承属性 next.free.reg，它指示在给定表达式或语句求值之前立即可用的下一个寄存器（即在有序临时寄存器集中，运行时不会保存任何有用值的寄存器）。（为简单起见，我们将把寄存器当作栈来管理；有关详情见第 15.3.2 节。）

由于我们在示例中使用符号表，且符号表不在形式属性文法框架之内，因此必须为属性文法添加一些用于存储管理的额外代码。具体来说，在评估图 15.6 的属性规则之前，必须遍历符号表，以计算局部变量和参数（其中两个——i 和 j——出现在 GCD 程序中）的栈帧偏移量，并生成汇编指令以分配全局变量空间（我们的程序中没有全局变量）。存储分配和其他汇编指令将在第 15.5 节中更详细地讨论。

## 15.3.2 寄存器分配

属性文法规则的评估本身包含两项主要任务。在每个子树中，我们首先确定运行时将用于保存各种量的寄存器；然后生成代码。例如，我们的天真寄存器分配策略使用 next.free.reg 继承属性将寄存器 r1 .. rk 管理为表达式求值栈。要计算 (a + b) x (c - (d / e)) 的值，我们将生成以下代码：

```
r1 := a --- push a
r2 := b --- push b
r1 := r1 + r2 --- add
r2 := c --- push c
r3 := d --- push d
r4 := e --- push e
r3 := r3 / r4 --- divide
r2 := r2 - r3 --- subtract
r1 := r1 x r2 --- multiply
```

下一个寄存器的分配发生在产生式 id : expr -> epsilon 中，我们在其中使用 expr.next.free.reg 索引临时寄存器名称数组 reg.names，并在宏 handle.op 中递增 next.free.reg，以使该寄存器在右操作数求值期间不可用。无需显式“弹出”“寄存器栈”；当属性求值器返回到父节点并使用父节点的（未修改的）next.free.reg 属性时，这会自动发生。在我们的示例文法中，左操作数是在求值其他任何内容期间占用寄存器的唯一结构。在更完整的文法中，寄存器的其他长期用途可能出现在 for 循环等结构中（用于步长、索引和边界）。

在特别复杂的代码片段中，可能会用完体系结构寄存器。在这种情况下，我们必须将一个或多个寄存器溢出到内存。我们的天真寄存器分配器将寄存器压入程序的子程序调用栈，将寄存器用于其他目的，然后在需要之前将保存的值弹回寄存器。实际上，体系结构寄存器保存了大小实际上无限的表达式求值栈的顶部 k 个元素。

应强调，我们的寄存器分配算法虽然正确，但对机器资源的利用率非常低。我们没有尝试重新组织表达式以最小化使用的寄存器数量，或长时间将常用变量保留在寄存器中（避免加载和存储）。如果我们生成的是中级中间代码而不是目标代码，我们将使用虚拟寄存器而不是体系结构寄存器，并且每次需要时都会分配一个新的，从不重复使用一个寄存器来保存不同的值。虚拟寄存器到体系结构寄存器的映射将在编译过程的更晚阶段进行。

## 示例 15.8 GCD 程序目标代码

GCD 程序的目标代码出现在图 15.7 中。前几行是在属性求值之前，在符号表遍历期间生成的。属性 program.name 可能会传递给汇编器，以告知它可执行程序应放置的文件名。真正的编译器可能还会生成汇编指令，将符号表信息嵌入目标程序。与图 1.7 一样，我们的代码质量非常差。我们将调查

```
-- first few lines generated during symbol table traversal
.data --- begin static data
i: word 0 --- reserve one word to hold i
j: word 0 --- reserve one word to hold j
.text --- begin text (code)
-- remaining lines accumulated into program.code
main:
a1 := &input --- "input" and "output" are file control blocks
-- located in a library, to be found by the linker
call readint --- "readint", "writint", and "writeln" are library subroutines
i := rv
a1 := &input
call readint
j := rv
goto L1
L2: r1 := i --- body of while loop
r2 := i
r1 := r1 > 2
if r1 goto L3
r1 := j --- "else" part
r2 := i
r1 := r1 - r2
j := r1
goto L4
L3: r1 := i --- "then" part
r2 := j
r1 := r1 - r2
i := r1
L4:
r1 := i --- test terminating condition
r2 := j
r1 := r1 <> 2
if r1 goto L2
a1 := &output
r1 := i
a2 := r1
call writint
a1 := &output
call writeln
goto exit --- return to operating system
```

### 图 15.7 GCD 程序的目标代码，使用图 15.6 的属性文法，从图 15.2 的语法树生成。

