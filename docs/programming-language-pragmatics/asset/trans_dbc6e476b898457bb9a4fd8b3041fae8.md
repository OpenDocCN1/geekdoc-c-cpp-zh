

## 12.1 Logic Programming Concepts

## 12.1 逻辑编程概念

Logic programming systems allow the programmer to state a collection of *axioms* from which theorems can be proven. The user of a logic program states a theorem, or *goal*, and the language implementation attempts to find a collection of axioms and inference steps (including choices of values for variables) that together imply the goal. Of the several existing logic languages, Prolog is by far the most widely used.

逻辑编程系统允许程序员陈述一组*公理*，从中可以证明定理。逻辑程序的用户陈述一个定理，或*目标*，语言实现尝试找到一组公理和推理步骤（包括变量值的选择），它们共同蕴含目标。在现有的几种逻辑语言中，Prolog是使用最广泛的。

### EXAMPLE 12.1 Horn clauses

### 示例 12.1 Horn子句

In almost all logic languages, axioms are written in a standard form known as a Horn clause. A Horn clause consists of a head or consequent $H$, and a body consisting of terms $B_i$:

$$H \leftarrow B_1, B_2, ..., B_n$$

The semantics of this statement are that when the $B_i$ are all true, we can deduce that $H$ is true as well. When reading aloud, we say “$H$, if $B_1, B_2, ..., \text{and } B_n$.” Horn clauses can be used to capture most, but not all, logical statements. (We return to the issue of completeness in Section C-12.3.)

在几乎所有逻辑语言中，公理都以一种称为Horn子句的标准形式编写。Horn子句由一个头（或后件）$H$和一个由项$B_i$组成的体组成：

$$H \leftarrow B_1, B_2, ..., B_n$$

该语句的语义是：当所有$B_i$都为真时，我们可以推断$H$也为真。大声朗读时，我们说“$H$，如果$B_1, B_2, ...$和$B_n$。”Horn子句可以用来捕获大多数，但并非所有逻辑语句。（我们将在C-12.3节中回到完备性问题。）

### EXAMPLE 12.2 Resolution

### 示例 12.2 归结

In order to derive new statements, a logic programming system combines existing statements, canceling like terms, through a process known as resolution. If we know that $A$ and $B$ imply $C$, for example, and that $C$ implies $D$, we can deduce that $A$ and $B$ imply $D$:

$$C \leftarrow A, B$$ $$D \leftarrow C$$ $$D \leftarrow A, B$$

In general, terms like $A$, $B$, $C$, and $D$ may consist not only of constants (“Rochester is rainy”) but also of *predicates* applied to *atoms* or to *variables*: $rainy(Rochester)$, $rainy(Seattle)$, $rainy(X)$.

一般来说，像$A$、$B$、$C$和$D$这样的项不仅可以由常量（“Rochester is rainy”）组成，还可以由应用于*原子*或*变量*的*谓词*组成：$rainy(Rochester)$、$rainy(Seattle)$、$rainy(X)$。

### EXAMPLE 12.3 Unification

### 示例 12.3 统一

During resolution, free variables may acquire values through *unification* expressions in matching terms, much as variables acquire types in ML (Section 7.2.4):

$$flowery(X) \leftarrow rainy(X)$$ $$rainy(Rochester)$$ $$flowery(Rochester)$$

在归结过程中，自由变量可以通过匹配项中的*统一*表达式获得值，这很像ML中变量获得类型（第7.2.4节）：

$$flowery(X) \leftarrow rainy(X)$$ $$rainy(Rochester)$$ $$flowery(Rochester)$$

In the following section we consider Prolog in more detail. We return to formal logic, and to its relationship to Prolog, in Section C-12.3.

在下一节中，我们将更详细地考虑Prolog。我们将在C-12.3节中回到形式逻辑及其与Prolog的关系。

## 12.2 Prolog

## 12.2 Prolog

Much as an imperative or functional language interpreter evaluates expressions in the context of a referencing environment in which various functions and constants have been defined, a Prolog interpreter runs in the context of a *database of clauses* (Horn clauses) that are assumed to be true. Each clause is composed of *terms*, which may be constants, variables, or *structures*. A constant is either an atom or a number. A structure can be thought of as either a logical predicate or a data structure.

就像命令式或函数式语言解释器在定义了各种函数和常量的引用环境上下文中求解表达式一样，Prolog解释器在被假设为真的*子句数据库*（Horn子句）的上下文中运行。每个子句由*项*组成，项可以是常量、变量或*结构*。常量要么是原子，要么是数字。结构可以被视为逻辑谓词或数据结构。

### EXAMPLE 12.4 Atoms, variables, scope, and type

### 示例 12.4 原子、变量、作用域和类型

Atoms in Prolog are similar to symbols in Lisp. Lexically, an atom looks like an identifier beginning with a lowercase letter, a sequence of “punctuation” characters, or a quoted character string:

```
foo my_Const + 'Hi, Mom'
```

Prolog中的原子类似于Lisp中的符号。从词法上看，原子看起来像是以小写字母开头的标识符、一系列“标点”字符，或带引号的字符串：

```
foo my_Const + 'Hi, Mom'
```

Numbers resemble the integers and floating-point constants of other programming languages. A variable looks like an identifier beginning with an uppercase letter:

```
Foo My_var X
```

数字类似于其他编程语言中的整数和浮点常量。变量看起来像是以大写字母开头的标识符：

```
Foo My_var X
```

Variables can be *instantiated* to (i.e., can take on) arbitrary values at run time as a result of unification. The scope of every variable is limited to the clause in which it appears. There are no declarations. Type checking is dynamic: it occurs only when a program attempts to use a value as an operand at run time.

变量可以作为统一的结果在运行时被*实例化*（即，可以取任意值）。每个变量的作用域仅限于其出现的子句。没有声明。类型检查是动态的：它仅在程序尝试在运行时将值用作操作数时发生。

### EXAMPLE 12.5 Structures and predicates

### 示例 12.5 结构和谓词

Structures consist of an atom called the *functor* and a list of arguments:

```
rainy(rochester)
teaches(scott, cs254)
bin_tree(foo, bin_tree(bar, glarch))
```

结构由一个称为*函子*的原子和一个参数列表组成：

```
rainy(rochester)
teaches(scott, cs254)
bin_tree(foo, bin_tree(bar, glarch))
```

Prolog requires the opening parenthesis to come immediately after the functor, with no intervening space. Arguments can be arbitrary terms: constants, variables, or (nested) structures. Internally, a typical Prolog implementation will represent each structure as a tree of Lisp-like cons cells. Conceptually, the programmer may prefer to think of certain structures (e.g., rainy) as logical predicates. We use the term “predicate” to refer to the combination of a functor and an “arity” (number of arguments). The predicate rainy has arity 1. The predicate teaches has arity 2.

Prolog要求左括号紧跟在函子之后，中间不能有空格。参数可以是任意项：常量、变量或（嵌套）结构。在内部，典型的Prolog实现会将每个结构表示为类似Lisp的cons单元树。从概念上讲，程序员可能更倾向于将某些结构（例如rainy）视为逻辑谓词。我们使用“谓词”一词来指代函子和“元数”（参数数量）的组合。谓词rainy的元数为1。谓词teaches的元数为2。

### EXAMPLE 12.6 Facts and rules

### 示例 12.6 事实和规则

The clauses in a Prolog database can be classified as *facts* or *rules*, each of which ends with a period. A fact is a Horn clause without a right-hand side. It looks like a single term (the implication symbol is implicit):

```
rainy(rochester).
```

Prolog数据库中的子句可以分类为*事实*或*规则*，每个子句都以句号结尾。事实是没有右侧的Horn子句。它看起来像一个单一的项（蕴含符号是隐式的）：

```
rainy(rochester).
```

A rule has a right-hand side:

```
snowy(X) :- rainy(X), cold(X).
```

规则有右侧：

```
snowy(X) :- rainy(X), cold(X).
```

The token :- is the implication symbol; the comma indicates “and.” Variables that appear in the head of a Horn clause are universally quantified: for all X, X is snowy if X is rainy and X is cold.

标记:-是蕴含符号；逗号表示“和”。出现在Horn子句头部的变量是全称量化的：对于所有X，如果X是rainy且X是cold，则X是snowy。

It is also possible to write a clause with an empty left-hand side. Such a clause is called a query, or a goal. Queries do not appear in Prolog programs. Rather, one builds a database of facts and rules and then initiates execution by giving the Prolog interpreter (or the compiled Prolog program) a query to be answered (i.e., a goal to be proven).

也可以编写左侧为空的子句。这样的子句称为查询或目标。查询不会出现在Prolog程序中。相反，人们构建一个事实和规则的数据库，然后通过向Prolog解释器（或编译后的Prolog程序）提供一个要回答的查询（即要证明的目标）来启动执行。

In most implementations of Prolog, queries are entered with a special ?- version of the implication symbol. If we were to type the following:

在大多数Prolog实现中，查询是使用蕴含符号的特殊?-版本输入的。如果我们输入以下内容：

### EXAMPLE 12.7 Queries

### 示例 12.7 查询

```
rainy(seattle).
rainy(rochester).
?- rainy(C).
```

```
rainy(seattle).
rainy(rochester).
?- rainy(C).
```

the Prolog interpreter would respond with

Prolog解释器将响应：

```
C = seattle
```

```
C = seattle
```

Of course, C = rochester would also be a valid answer, but Prolog will find seattle first, because it comes first in the database. (Dependence on ordering is one of the ways in which Prolog departs from pure logic; we discuss this issue further in Section 12.4.) If we want to find all possible solutions, we can ask the interpreter to continue by typing a semicolon:

当然，C = rochester也是一个有效答案，但Prolog会先找到seattle，因为它在数据库中排在前面。（对顺序的依赖是Prolog偏离纯逻辑的方式之一；我们将在12.4节进一步讨论此问题。）如果我们想找到所有可能的解，可以通过输入分号要求解释器继续：

```
C = seattle ;
C = rochester .
```

```
C = seattle ;
C = rochester .
```

If there had been another possibility, the interpreter would have left off the final period and given us the opportunity to type another semicolon. Given

如果还有另一种可能性，解释器会省略最后的句号，并给我们机会再输入一个分号。给定

```
rainy(seattle).
rainy(rochester).
cold(rochester).
snowy(X) :- rainy(X), cold(X).
```

```
rainy(seattle).
rainy(rochester).
cold(rochester).
snowy(X) :- rainy(X), cold(X).
```

the query

查询

```
?- snowy(C).
```

```
?- snowy(C).
```

will yield only one solution.

将只产生一个解。

### 12.2.1 Resolution and Unification

### 12.2.1 归结和统一

The resolution principle, due to Robinson [Rob65], says that if C1 and C2 are Horn clauses and the head of C1 matches one of the terms in the body of C2, then we can replace the term in C2 with the body of C1. Consider the following example.

Robinson [Rob65]提出的归结原理指出，如果C1和C2是Horn子句，且C1的头与C2体中的某个项匹配，那么我们可以用C1的体替换C2中的该项。考虑以下示例。

### EXAMPLE 12.8 Resolution in Prolog

### 示例 12.8 Prolog中的归结

```
takes(jane_doe, his201).
takes(jane_doe, cs254).
takes(ajit_chandra, art302).
takes(ajit_chandra, cs254).
classmates(X, Y) :- takes(X, Z), takes(Y, Z).
```

```
takes(jane_doe, his201).
takes(jane_doe, cs254).
takes(ajit_chandra, art302).
takes(ajit_chandra, cs254).
classmates(X, Y) :- takes(X, Z), takes(Y, Z).
```

If we let X be jane_doe and Z be cs254, we can replace the first term on the right-hand side of the last clause with the (empty) body of the second clause, yielding the new rule

如果我们令X为jane_doe，Z为cs254，则可以用第二个子句的（空）体替换最后一个子句右侧的第一个项，从而得到新规则

```
classmates(jane_doe, Y) :- takes(Y, cs254).
```

```
classmates(jane_doe, Y) :- takes(Y, cs254).
```

In other words, Y is a classmate of jane_doe if Y takes cs254.

换句话说，如果Y选修cs254，那么Y就是jane_doe的同学。

Note that the last rule has a variable (Z) on the right-hand side that does not appear in the head. Such variables are existentially quantified: for all X and Y, X and Y are classmates if there exists a class Z that they both take.

请注意，最后一条规则的右侧有一个变量（Z），它没有出现在头部。这样的变量是存在量化的：对于所有X和Y，如果存在一个他们都选修的课程Z，那么X和Y就是同学。

The pattern-matching process used to associate X with jane_doe and Z with cs254 is known as unification. Variables that are given values as a result of unification are said to be instantiated.

用于将X与jane_doe、Z与cs254关联的模式匹配过程称为统一。作为统一结果被赋予值的变量被称为已实例化。

The unification rules for Prolog state that

Prolog的统一规则规定：

- A constant unifies only with itself.
- 常量仅与自身统一。
- Two structures unify if and only if they have the same functor and the same arity, and the corresponding arguments unify recursively.
- 两个结构当且仅当具有相同的函子和相同的元数，且对应参数递归统一时才统一。
- A variable unifies with anything. If the other thing has a value, then the variable is instantiated. If the other thing is an uninstantiated variable, then the two variables are associated in such a way that if either is given a value later, that value will be shared by both.
- 变量与任何事物统一。如果另一事物有值，则变量被实例化。如果另一事物是未实例化的变量，则将两个变量以这样的方式关联：如果其中任何一个后来被赋予值，该值将由两者共享。

### EXAMPLE 12.9 Unification in Prolog and ML

### 示例 12.9 Prolog和ML中的统一

Unification of structures in Prolog is very much akin to ML's unification of the types of formal and actual parameters. A formal parameter of type int * b list, for example, will unify with an actual parameter of type 'a * real list in ML by instantiating 'a to int and 'b to real.

Prolog中结构的统一与ML中形式参数和实际参数类型的统一非常相似。例如，类型为int * b list的形式参数将通过将'a实例化为int、将'b实例化为real，与ML中类型为'a * real list的实际参数统一。

Equality in Prolog is defined in terms of "unifiability." The goal =(A, B) succeeds if and only if A and B can be unified. For the sake of convenience, the goal may be written as A = B; the infix notation is simply syntactic sugar. In keeping with the rules above, we have

Prolog中的等价性是根据“可统一性”定义的。目标=(A, B)当且仅当A和B可以统一时成功。为方便起见，目标可以写为A = B；中缀表示法仅仅是语法糖。根据上述规则，我们有

### EXAMPLE 12.10 Equality and unification

### 示例 12.10 等价性和统一

