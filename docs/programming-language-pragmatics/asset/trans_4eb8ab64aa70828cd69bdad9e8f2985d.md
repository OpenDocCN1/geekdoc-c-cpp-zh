
可以自底向上解析，但不能自顶向下解析（Pascal 的 else 语句不存在纯粹的自顶向下语法）。balanced_stmt 是指 then 和 else 数量相同的语句。unbalanced_stmt 是指 then 比 else 多的语句。

无论是自顶向下还是自底向上解析，常用的方法都是使用含歧义的语法，配合一条“消歧规则”，该规则指出：在两个可能的产生式发生冲突时，应使用在语法中文本顺序上先出现的那个。在上面的含歧义片段中，else_clause → else stmt 出现在 else_clause → ε 之前，因此最终会将 else 与最近的 then 配对。

更好的做是，语言设计师可以通过选择不同的语法来避免此类问题。Pascal 中悬挂 else 问题的歧义不仅会导致解析问题，还会导致编写和维护正确程序时出现问题。大多数 Pascal 程序员总会在某个时候编写如下这样的程序：

### 示例 2.30 “悬挂 else”程序错误

```
if P <> nil then
    if P^.val = goal then
        foundIt := true
else
    endOfList := true
```

无论缩进如何，Pascal 手册规定 else 子句匹配最近的未匹配 then——在这里是内层的那个——这显然不是程序员的本意。要达到预期效果，Pascal 程序员需要编写

```
if P <> nil then begin
    if P^.val = goal then
        foundIt := true
end
else
    endOfList := true
```

许多其他 Algol 家族语言（包括 Modula、Modula-2 和 Oberon，这些都是 Pascal 设计师 Niklaus Wirth 后来的发明）都要求对所有结构化语句使用显式结束标记。Modula-2 中 if 语句的语法片段如下：

### 示例 2.31 结构化语句的结束标记

## 设计与实现

## 2.6 悬挂 else

对语言语法做一处简单的改动——消除悬挂 else——不仅能降低编程错误的概率，还能显著简化解析。有关悬挂 else 问题的更多信息，请参见练习 2.24 和第 6.4 节。

```
stmt -> IF condition then_clause else_clause END | other_stmt
then_clause -> THEN stmt_list
else_clause -> ELSE stmt_list | ε
```

添加 END 消除了歧义。Modula-2 使用 END 来终止其所有结构化语句。Ada 和 Fortran 77 使用 end if 来结束 if（以及 end while 来结束 while，等等）。Algol 68 通过将初始关键字拼写反向来创建其终止符（例如 if...fi、case...esac、do...od 等）。

结束标记的一个问题是它们往往会堆积在一起。在 Pascal 中可以编写

### 示例 2.32 对 elseif 的需求

```
if A = B then ...
elseif A = C then ...
elseif A = D then ...
elseif A = E then ...
else ...
```

使用结束标记后，这变成了

```
if A = B then ...
else if A = C then ...
else if A = D then ...
else if A = E then ...
...
end end end end
```

为避免这种尴尬，带有结束标记的语言通常提供 elseif 关键字（有时拼写为 elif）：

```
if A = B then ...
elseif A = C then ...
elseif A = D then ...
elseif A = E then ...
else ...
end ...
```

## 2.3.3 表驱动的自顶向下解析

### 示例 2.33 自顶向下解析的驱动程序和表

在递归下降解析器中，case 语句的每个分支对应一个产生式，并包含与该产生式右侧符号相对应的解析例程和 match 调用。在解析过程中的任何给定点，如果我们考虑当前调用栈中解析例程调用旁边的程序计数器（即尚未发生的调用），我们就能得到解析器期望在此处到程序结束之间看到的符号列表。表驱动的自顶向下解析器维护一个包含相同符号列表的显式栈。

```
terminal = 1 .. number_of_terminals
non_terminal = number_of_terminals + 1 .. number_of_symbols
symbol = 1 .. number_of_symbols
production = 1 .. number_of_productions

parse_tab : array [non_terminal, terminal] of record
    action : (predict, error)
    prod : production
prod_tab : array [production] of list of symbol
-- these two tables are created by a parser generator tool

parse_stack : stack of symbol

parse_stack.push(start_symbol)

loop
    expected_sym : symbol := parse_stack.pop()
    if expected_sym = terminal
        match(expected_sym)    -- as in Figure 2.17
        if expected_sym = $S then return    -- success!
    else
        if parse_tab[expected_sym, input_token].action = error
            parse_error
        else
            prediction : production := parse_tab[expected_sym, input_token].prod
            foreach sym : symbol in reverse prod_tab[prediction]
                parse_stack.push(sym)
```

图 2.19 表驱动 LL(1) 解析器的驱动程序。

此类解析器的伪代码如图 2.19 所示。该代码与语言无关。它需要一个与语言相关的解析表，通常由自动工具生成。对于图 2.16 的计算器语法，该表如图 2.20 所示。

### 示例 2.34 “求和与平均”程序的表驱动解析

为说明该算法，图 2.21 显示了示例 2.24 的求和与平均程序随时间变化的栈和输入跟踪。解析器在一个循环中迭代，每次弹出栈顶符号并执行以下操作：如果弹出的符号是终结符，解析器尝试将其与扫描器传入的下一个标记进行匹配。如果匹配失败，解析器会宣布语法错误并启动某种错误恢复（参见第 2.3.5 节）。如果弹出的符号是非终结符，解析器使用该非终结符与下一个可用的输入标记共同对二维表进行索引，以确定要预测哪个产生式（或是否宣布语法错误并启动恢复）。

最初，解析栈包含语法的开始符号（在本例中为 program）。当预测一个产生式时，解析器将右侧符号按逆序压入解析栈，因此这些符号中的第一个最终位于栈顶。当匹配结束标记

token, $$ 时，解析成功完成。假设 $$ 在语法中仅出现一次，位于第一个产生式的末尾，并且扫描器仅在文件末尾返回此标记，那么任何语法错误都必然表现为匹配失败或表中的错误条目。

| 栈顶非终结符 | id | number | read | write | := | ( | ) | + | - | * | / | $$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| program | 1 | - | 1 | 1 | - | - | - | - | - | - | - | 1 |
| stmt_list | 2 | - | 2 | 2 | - | - | - | - | - | - | - | 3 |
| stmt | 4 | - | 5 | 6 | - | - | - | - | - | - | - | - |
| expr | 7 | 7 | - | - | - | 7 | - | - | - | - | - | - |
| term_tail | 9 | - | 9 | 9 | - | - | 9 | 8 | 8 | - | - | 9 |
| term | 10 | 10 | - | - | - | 10 | - | - | - | - | - | - |
| factor_tail | 12 | - | 12 | 12 | - | - | 12 | 12 | 12 | 11 | 11 | 12 |
| factor | 14 | 15 | - | - | - | 13 | - | - | - | - | - | - |
| add_op | - | - | - | - | - | - | - | 16 | 17 | - | - | - |
| mult_op | - | - | - | - | - | - | - | - | - | 18 | 19 | - |

图 2.20 计算器语言的 LL(1) 解析表。表项指示产生式（编号如图 2.23 所示）。短划线表示错误。当栈顶符号是终结符时，适当的操作始终是将其与扫描器传入的标记进行匹配。此处未显示的辅助表给出了每个产生式的右侧符号。

如我们在第 2.3.1 节末尾所暗示的，预测集是用称为 FIRST 和 FOLLOW 的更简单集合定义的，其中 FIRST(A) 是可能以 A 开头的所有标记的集合，而 FOLLOW(A) 是在某个有效程序中可能出现在 A 之后的所有标记的集合。如果以显而易见的方式扩展 FIRST 的定义域以包含符号串，那么我们说产生式 A → β 的预测集是 FIRST(β)，如果 β ==* ε，则再加上 FOLLOW(A)。为方便记法，我们定义谓词 EPS，使得 EPS(β) == β ==* ε。

### 示例 2.35 计算器语言的预测集

我们可以使用计算器语法（图 2.16）来说明构建这些集合的算法。我们从语法中“显而易见”的事实入手，并通过归纳法在此基础上构建。如果将语法改写为普通 BNF（不含 EBNF 的 ’|’ 构造），则它共有 19 个产生式。“显而易见”的事实源于右侧相邻符号对。在第一个产生式中，可以看出 $$ ∈ FOLLOW(stmt_list)。在第三个产生式（stmt_list → ε）中，EPS(stmt_list) = true。在第四个产生式（stmt → id := expr）中，id ∈ FIRST(stmt)，同时 := ∈ FOLLOW(id)，但结果表明我们不需要非终结符的 FOLLOW 集。在第五和第六个产生式（stmt → read id | write expr）中，{read, write} ⊂ FIRST(stmt)。完整的“显而易见”事实集合如图 2.22 所示。

从“显而易见”的事实出发，我们可以在对语法进行第二遍扫描时推导出更大的事实集合。例如，在第二个产生式（stmt_list → stmt stmt_list）中，我们可以推导出 {id, read, write} ⊂ FIRST(stmt_list)，因为我们已经知道 {id, read, write} ⊂ FIRST(stmt)，并且 stmt_list 可以
