

\lfloor n/2 \rfloor，分别。你不能调用任何可以查找最大值的库函数。你只能在程序中使用 <, >, <=, >=, 或 = 运算符执行比较操作。

提示：你可以使用 let-form 将前半部分的最大数赋给 m1，将后半部分的最大数赋给 m2，然后在 m1 和 m2 之间选择较大的一个。

### 35.4 使用以下测试用例测试程序：

```scheme
(define lst '(5))
(firsthalf lst)
(secondhalf lst)
(maxdac lst)
(define lst '(5 2 2))
(firsthalf lst)
(secondhalf lst)
(maxdac lst)
(define lst '(2 8 6 5 28 2 9))
(firsthalf lst)
(secondhalf lst)
(maxdac lst)
```

## 36. 计算机系统由硬件和软件组成。通常，在实际制造一块硬件之前，我们会用程序来模拟该硬件，以便验证其正确性并评估其性能。众所周知，所有复杂的硬件组件都可以由图 4.9 中所示的基本门 AND、OR、NOT 和 XOR 实现。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_309_0.png)

图 4.9. 基本门。

### 36.1 编写四个 Scheme 过程来模拟这四个门。

### 36.2 定义一个 Scheme 过程 (fulladder x a b) 来模拟图 4.10 中的逻辑。该过程必须返回一个包含两个元素的列表 '(s c)，其中 s 是 a、b 和 x 的和，c 是进位输出。提示：你可以使用两个过程分别产生两个结果，然后编写一个主过程来调用这两个子过程。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_309_1.png)

图 4.10. 全加器的逻辑。

### 36.3 通过穷举测试验证你的过程。使用所有有效输入来测试该过程。共有八个有效输入：

```
(Fulladder 0 0 0)
(Fulladder 0 0 1)
(Fulladder 0 1 0)
(Fulladder 0 1 1)
(Fulladder 1 0 0)
(Fulladder 1 0 1)
(Fulladder 1 1 0)
(Fulladder 1 1 1)
```

### 36.4 图 4.11 展示了使用 n 个一位加法器设计的 n 位加法器（图中 n=32）的设计。位 i 的进位输出是位 i+1 的进位输入，其中位 0 的进位输入为 0。编写一个递归过程来实现 n 位加法器，并设计一个测试计划来测试程序。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_310_0.png)

图 4.11. n 位加法器的设计，其中 n=32。

## 第 5 章

## 逻辑编程语言，Prolog

在转向逻辑编程范式之前，我们可以通过在类比中引入逻辑编程来完成第 4 章中讨论的披萨示例。命令式编程可以比作从头开始制作披萨，使用面粉、水、盐、番茄、奶酪和其他配料。你编写步骤（食谱）并按照步骤制作披萨。步骤结束时，你就得到了披萨。面向对象编程使用更大的组件来简化食谱。用披萨类比来说，它使用预制组件，例如预制披萨底和番茄酱。函数式编程可比作点披萨。你不是按照食谱制作披萨，而是描述你希望披萨包含什么。例如，你喜欢薄底披萨，配上蓝奶酪、意大利辣香肠和培根。逻辑编程对披萨的了解要求更少。它允许你描述一系列要求，然后系统搜索满足你要求的解决方案。在披萨类比中，你甚至不需要知道披萨是什么。你可以描述你喜欢吃什么。例如，你可以说你喜欢意面、番茄和蘑菇。然后，服务员可以搜索菜单并找到所有满足你要求的解决方案。取决于你的要求有多准确和严格，你可能会得到许多解决方案、一个解决方案或没有解决方案。

在本章中，我们将使用 Prolog 作为示例来学习逻辑编程语言的主要特性和编程技巧。本章结束时，你应该

- 对逻辑编程范式及其与命令式和函数式编程范式的主要区别有良好的理解；
- 对 Prolog 中的变量及其与命令式和函数式编程语言中变量的区别有良好的理解；
- 能够定义由多个事实和规则组成的数据库；
- 能够编写复杂的递归规则；
- 能够编写查询数据库的目标（问题）；
- 理解 Prolog 事实、规则和目标的执行模型；
- 能够使用 Prolog 编程环境（例如 GNU 环境）来编辑、调试和执行 Prolog 程序。

### 5.1 Prolog 中逻辑编程的基本概念

逻辑编程通过一组条件和约束来描述问题是什么，并让计算机将问题与现有的事实和规则知识进行匹配，从而找到问题的解决方案。

#### 5.1.1 Prolog 基础

Prolog 使用谓词逻辑的简化版本，该版本是为了以书面形式传达基于逻辑的思想而开发的。它类似于自然语言，因此易于理解。要将自然语言句子转换为谓词逻辑语句，你首先要从句子中删除所有不必要的单词，然后通过将关系放在前面并在一对括号中列出对象，将句子转换为前缀表示法。例如，

- 计算机很强大。→ powerful(computer).
- Charlie 拥有一台计算机。→ own(charlie, computer).
- 如果手机可以执行计算，则它必须有一个处理器。→ if computing(cellphone), contains(cellphone, processor).

Prolog 程序由事实、规则和目标的列表组成。事实定义对象之间的已知关系，也称为公理。规则定义基于现有关系生成新关系的函数。所有事实的集合称为事实库。所有规则的集合称为规则库。所有事实和规则的集合称为数据库。目标是通过搜索和匹配数据库来解决的问题的表述。以下示例显示了由三种语句组成的 Prolog 程序：

```
% Facts about objects and their relationships
man(conrad).
man(obed).
woman(elaine).
mother_of(jane, elaine).
mother_of(jane, mike).
father_of(mike, andrew).
father_of(andrew, conrad).
```

```
% Rules that extend facts about objects and their relationships
parent_of(X, Y) :- mother(X, Y); father(X, Y).    % where ";" = "or"
grandmother_of(X, Z) :- mother_of(X, Y), parent_of(Y, Z). % "," = "and"
grandfather_of(X, Z) :- father_of(X, Y), parent_of(Y, Z).
```

编写完事实和规则后，我们可以编写关于对象及其关系的目标（问题）。以下是查询数据库的目标列表：

```
?- grandfather_of(mike, conrad).    % Is mike grandfather of conrad
?- mother_of(X, mike).    % who is mother of mike?
?- father_of(andrew, Y).    % andrew is the father of whom?
```

事实和规则的一部分语法可以用 BNF 表示法定义如下。BNF 表示法在第 1 章中讨论过。

```
<digit> ::= 0|1|2|3|4|5|6|7|8|9
<integer> ::= <digit>|<number><digit>
<float> ::= <integer>.<integer>
<number> ::= <integer>|<float>
<lowercase> ::= a|b|c|d|e|f|g|h|i|j|k|l|m|n|o|p|q|r|s|t|u|v|w|x|y|z
<uppercase> ::= A|B|C|D|E|F|G|H|I|J|K|L|M|N|O|P|Q|R|S|T|U|V|W|X|Y|Z
<underscore> ::= _
<control> ::= !|repeat|fail
<char> ::= <lowercase>|<uppercase>|<digit>
<identifier> := <lowercase><identifier><char>
<literal> ::= <number>|<identifier>
<literals> ::= <literal>|<literal>, <literal>
<object> ::= <literal>|<identifier>|<variable>
<objects> ::= <object>|<object>, <object>
<variable> ::= <uppercase>|<underscore>|<variable><char>
<predicate> ::= <identifier>
<assignment> ::= <variable>is<expression>
<clause> ::= <control>|<assignment>|<predicate>|<objects>
<clauses> ::= <clause>|<clause>, <clause>|<clause>|<clause>; <clause>
<fact> ::= <predicate>(<literals>).
<rule> ::= <clause>, |<clause>:-. | <clause> :- <clauses>.
<statement> ::= <fact>|<rule>
<statements> ::= <statement>|<statement><statement>
<goal> ::= <clauses>.
```

通过上面的示例和简化定义，涉及许多术语和概念。Prolog 数据库由语句列表组成。语句是事实或规则，由子句组成。子句采用前缀表示法，以谓词（也称为关系）开头，后跟一对括号中的对象或文字列表，这些称为子句的参数。具有相同谓词和相同元数（参数数量）的事实或规则集可以用 predicate/arity 表示法表示。例如，man/1、woman/1、mother_of/2、parent_of/2 和 grandfather_of/2。

以大写字母或下划线开头的名称是变量。数字和标识符是文字。请注意，标识符以小写字符开头。它不能以数字或其他字符开头。它不能包含特殊字符。例如，31st_december 和 mac&cheese 不是有效的标识符或文字。事实的参数全是文字，而规则的参数通常是变量，但可以包含一些文字。

与命令式和函数式编程语言中的变量和名称不同，Prolog 变量是一个占位符，而不是内存位置或命名值。以大写字母开头的变量是命名变量，而以下划线字符开头的变量是匿名变量或无名变量。在调用函数（子句）时，输入值和返回值都可以传递给命名变量。匿名变量是纯粹的占位符。既不能传递输入值，也不能传递返回值给匿名变量。如果在规则或目标中不需要或不关心变量的值，我们会使用匿名变量。

规则陈述一般关系，通常使用变量作为参数。规则用于根据给定条件推导特定事实或另一条规则。规则由三部分组成。第一部分称为结论。第二部分是两字符符号 " :- "，意思是 "if"。第三部分称为条件。规则指出，如果条件为真，则结论为真。

目标是查询数据库的问题。目标的语法与在查询模式下执行的子句或子句相同。为了简化查询，带有多个子句的复杂目标可以定义为数据库中的规则。执行查询时，可以将规则的结论部分作为目标输入。

接下来，我们将详细研究 Prolog 事实、规则和目标的结构和编程模型。

