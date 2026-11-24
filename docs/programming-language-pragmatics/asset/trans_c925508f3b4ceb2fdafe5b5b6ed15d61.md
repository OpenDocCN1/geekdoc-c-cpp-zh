

| Parse stack | Input stream | Comment |
| :--- | :--- | :--- |
| program | read A read B ... | 初始栈内容 |
| stmt_list $$ | read A read B ... | 预测 program -> stmt_list $$ |
| stmt stmt_list $$ | read A read B ... | 预测 stmt_list -> stmt stmt_list |
| read id stmt_list $$ | read A read B ... | 预测 stmt -> read id |
| id stmt_list $$ | A read B ... | 匹配 read |
| stmt_list $$ | read B sum := ... | 匹配 id |
| stmt stmt_list $$ | read B sum := ... | 预测 stmt_list -> stmt stmt_list |
| read id stmt_list $$ | read B sum := ... | 预测 stmt -> read id |
| id stmt_list $$ | B sum := ... | 匹配 read |
| stmt_list $$ | sum := ... | 匹配 id |
| stmt stmt_list $$ | sum := A + B ... | 预测 stmt_list -> stmt stmt_list |
| stmt stmt_list $$ | sum := A + B ... | 预测 stmt -> id := expr |
| id := expr stmt_list $$ | sum := A + B ... | 匹配 id |
| := expr stmt_list $$ | := A + B ... | 匹配 := |
| expr stmt_list $$ | A + B ... | 预测 expr -> term term_tail |
| term term_tail stmt_list $$ | A + B ... | 预测 term -> factor factor_tail |
| factor factor_tail term_tail stmt_list $$ | A + B ... | 预测 factor -> id |
| id factor_tail term_tail stmt_list $$ | A + B ... | 匹配 id |
| factor_tail term_tail stmt_list $$ | + B write sum ... | 预测 factor_tail -> + term term_tail |
| term term_tail stmt_list $$ | + B write sum ... | 预测 term -> factor factor_tail |
| add_op term term_tail stmt_list $$ | + B write sum ... | 预测 factor_tail -> add_op term term_tail |
| + term term_tail stmt_list $$ | + B write sum ... | 预测 add_op -> + |
| term term_tail stmt_list $$ | B write sum ... | 匹配 + |
| factor factor_tail term_tail stmt_list $$ | B write sum ... | 预测 term -> factor factor_tail |
| factor factor_tail term_tail stmt_list $$ | B write sum ... | 预测 factor -> id |
| id factor_tail term_tail stmt_list $$ | B write sum ... | 匹配 id |
| factor_tail term_tail stmt_list $$ | write sum ... | 预测 factor_tail -> \epsilon |
| term_tail stmt_list $$ | write sum ... | 预测 term_tail -> \epsilon |
| stmt stmt_list $$ | write sum ... | 预测 stmt_list -> stmt stmt_list |
| write expr stmt_list $$ | write sum ... | 预测 stmt -> write expr |
| expr stmt_list $$ | sum write ... | 预测 expr -> term term_tail |
| term term_tail stmt_list $$ | sum write ... | 预测 expr -> term term_tail |
| factor factor_tail term_tail stmt_list $$ | sum write ... | 预测 term -> factor factor_tail |
| id factor_tail term_tail stmt_list $$ | sum write ... | 预测 factor -> id |
| factor_tail term_tail stmt_list $$ | write ... | 匹配 id |
| term_tail stmt_list $$ | write ... | 预测 factor_tail -> \epsilon |
| stmt_list $$ | write ... | 预测 term_tail -> \epsilon |
| stmt stmt_list $$ | write ... | 预测 stmt_list -> stmt stmt_list |
| write expr stmt_list $$ | write ... | 预测 stmt -> write expr |
| expr stmt_list $$ | ... | 预测 write -> write expr |
| term term_tail stmt_list $$ | sum / 2 | 预测 expr -> term term_tail |
| factor factor_tail term_tail stmt_list $$ | sum / 2 | 预测 term -> factor factor_tail |
| id factor_tail term_tail stmt_list $$ | sum / 2 | 预测 factor -> id |
| factor_tail term_tail stmt_list $$ | / 2 | 匹配 id |
| term_tail stmt_list $$ | / 2 | 预测 factor_tail -> mult_op factor term_tail |
| mult_op factor term_tail stmt_list $$ | / 2 | 预测 mult_op -> / |
| / factor term_tail stmt_list $$ | / 2 | 匹配 / |
| factor term_tail stmt_list $$ | 2 | 预测 factor -> number |
| number term_tail stmt_list $$ | 2 | 匹配 number |
| term_tail stmt_list $$ | | 预测 factor_tail -> \epsilon |
| stmt_list $$ | | 预测 term_tail -> \epsilon |
| stmt stmt_list $$ | | 预测 stmt_list -> stmt stmt_list |
| $$ | | 预测 stmt_list -> \epsilon |

```
program → stmt_list $$
stmt_list → stmt stmt_list
stmt_list → ε
stmt → id := expr
stmt → read id
stmt → write expr
expr → term term_tail
term_tail → add_op term term_tail
term_tail → ε
term → factor factor_tail
factor_tail → mult_op factor factor_tail
factor_tail → ε
factor → ( expr )
factor → id
factor → number
add_op → +
add_op → -
mult_op → *
mult_op → /
```

图 2.22 关于 LL(1) 计算器语法（左）的“显而易见”事实（右）。

## 设计与实现

## 2.7 递归下降与表驱动 LL 分析

When trying to understand the connection between recursive descent and table-driven LL parsing, it is tempting to imagine that the explicit stack of the table-driven parser mirrors the implicit call stack of the recursive descent parser, but this is not the case.

A better way to visualize the two implementations of top-down parsing is to remember that both are discovering a parse tree via depth-first left-to-right traversal. When we are at a given point in the parse—say the circled node in the tree shown here—the implicit call stack of a recursive descent parser holds a frame for each of the nodes on the path back to the root, created when the routine corresponding to that node was called. (This path is shown in grey.)

![](img/9006e3c672726689767509b65c889202_118_0.png)

But these nodes are immaterial. What matters for the rest of the parse—as shown on the white path here—are the upcoming calls on the case statement arms of the recursive descent routines. Those calls—those parse tree nodes—are precisely the contents of the explicit stack of a table-driven LL parser.

### FIRST
```
program {id, read, write, $$}
stmt_list {id, read, write}
stmt {id, read, write}
expr { (, id, number}
term_tail {+, -}
term { (, id, number}
factor_tail {*, /}
factor { (, id, number}
add_op {+, -}
mult_op {*, /}
```

### PREDICT
```
1. program -> stmt_list $$ {id, read, write, $$}
2. stmt_list -> stmt stmt_list {id, read, write}
3. stmt_list -> ε {$$}
4. stmt -> id := expr {id}
5. stmt -> read id {read}
6. stmt -> write expr {write}
7. expr -> term term_tail { (, id, number}
8. term_tail -> add_op term term_tail {+, -}
9. term_tail -> ε { ) , id, read, write, $$}
10. term -> factor factor_tail { (, id, number}
11. factor_tail -> mult_op factor factor_tail {*, /}
12. factor_tail -> ε {+, - , ) , id, read, write, $$}
13. factor -> ( expr ) { ( }
14. factor -> id {id}
15. factor -> number {number}
16. add_op -> + {+}
17. add_op -> - {-}
18. mult_op -> * {*}
19. mult_op -> / {/}
```

### FOLLOW
```
program $$
stmt_list {read, write, $$}
stmt {id, read, write, $$}
expr { ) , id, read, write, $$}
term_tail { ) , id, read, write, $$}
term { + , - , ) , id, read, write, $$}
factor_tail { + , - , ) , id, read, write, $$}
factor { + , - , * , / , ) , id, read, write, $$}
add_op { (, id, number }
mult_op { (, id, number }
```

![](img/9006e3c672726689767509b65c889202_119_0.png)

begin with a stmt. Similarly, in the first production, we can deduce that $$ in FIRST(program), because we already know that EPS(stmt_list) = true.

In the eleventh production (factor_tail -> mult_op factor factor_tail), we can deduce that { (, id, number} subset FOLLOW(mult_op), because we already know that { (, id, number} subset FIRST(factor), and factor follows mult_op in the right-hand side. In the production expr -> term term_tail, we can deduce that ) in FOLLOW(term_tail), because we already know that ) in FOLLOW(expr), and a term_tail can be the last part of an expr. In this same production, we can also deduce that ) in FOLLOW(term), because the term_tail can generate epsilon (EPS(term_tail) = true), allowing a term to be the last part of an expr.

There is more that we can learn from our second pass through the grammar, but the examples above cover all the different kinds of cases. To complete our calculation, we continue with additional passes over the grammar until we don't learn any more (i.e., we don't add anything to any of the FIRST and FOLLOW sets). We then construct the PREDICT sets. Final versions of all three sets appear in Figure 2.23. The parse table of Figure 2.20 follows directly from PREDICT.

The algorithm to compute EPS, FIRST, FOLLOW, and PREDICT sets appears, a bit more formally, in Figure 2.24. It relies on the following definitions:

