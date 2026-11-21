

查询可以是由逗号分隔的术语列表。系统将此类查询视为列表中术语的逻辑合取。例如：

```
?- parent(margaret,X), parent(X,holly).
X = kim.
```

该查询询问是否存在某个 X，使得 parent(margaret,X) 和 parent(X,holly) 都可以被证明，并且系统会找到一个。

下一个查询询问 Kim 是否有祖父母。这同样要求所有解：

```
?- parent(Parent,kim), parent(Grandparent,Parent).
Parent = margaret,
Grandparent = esther ;
Parent = margaret,
Grandparent = herbert ;
false.
```

注意最后的 false。系统被要求为该查询找出第三种证明方式。它报告说找不到更多了，尽管它最初有两个成功：Kim 在这个数据库中只有那两个祖父母。最后这个示例询问 Esther 是否有曾孙：

```
?- parent(esther,Child),
    parent(Child,Grandchild),
    parent(Grandchild,GreatGrandchild).
Child = margaret,
Grandchild = kim,
GreatGrandchild = holly.
```

## 19.4 规则

上一个示例做了一个冗长的查询来询问 Esther 的曾孙。如果能直接查询 greatgrandparent(esther,GreatGrandChild) 会更好。做到这一点的一种方法是向程序中添加一堆曾祖父母事实。那将既费力又容易出错。曾祖父母事实应从父母事实中逻辑推导出来。需要的是一条说明如何证明曾祖父母关系的规则。在 Prolog 中它是这样的：

```
greatgrandparent(GGP,GGC) :-
parent(GGP,GP), parent(P,GGC).
```

Prolog 规则的语法很简单：一个称为*规则头*（`greatgrandparent(GGP,GGC)`）的术语，后跟标记 `:-`，后跟一个逗号分隔的术语列表，称为规则的*条件*，句尾有一个句号。

一条规则说明如何证明某事——要证明头，就要证明条件。请注意，在上面的规则中，条件包含头中未出现的变量（`GP` 和 `P`）。翻译成英语，该规则可以这样表达：

要证明 greatgrandparent (GGP, GGC)，找到一些 GP 和 P，使得你可以证明 parent (GGP, GP)，然后是 parent (GP, P)，然后是 parent (P, GGC)。

此规则可以添加到关系程序中：

```
parent(kim,holly).
parent(margaret,kim).
parent(margaret,kent).
parent(esther,margaret).
parent(herbert,margaret).
parent(herbert,jean).
greatgrandparent(GGP,GGC) :-
parent(GGP,GP), parent(GP,P), parent(P,GGC).
```

此程序现在包含两种*子句*：事实和规则。它允许直接进行 greatgrandparent 查询：

```
?- greatgrandparent(esther,GreatGrandchild).
GreatGrandchild = holly.
```

让我们看看 Prolog 系统响应该初始查询可能遵循的步骤序列。让我们从一个目标（一个要证明的术语）开始，即查询术语：

```
greatgrandparent(esther,GreatGrandchild)
```

要证明这个目标，尝试将其与数据库中的某个事实或某个规则的头进行统一。该目标与 greatgrandparent 规则的头统一。“要证明头，就要证明条件。”规则的条件现在被采纳为新的目标列表：

```
parent(esther,GP), parent(GP,P), parent(P,GreatGrandchild).
```

使规则头与原始查询统一的相同变量绑定已应用于规则的条件，以形成新的目标列表。现在有三件事要证明。要证明第一个剩余目标 parent (esther, GP)，再次尝试在数据库中找到匹配的事实或规则。该目标与事实 parent (esther, margaret) 统一。这证明了列表中的第一个目标，留下这个新的目标列表：

```
parent (margaret, P), parent (P, GreatGrandchild).
```

同样，之前统一步骤中使用的变量绑定已应用于列表中的剩余目标。要证明下一个剩余目标 parent (margaret, P)，再次尝试在数据库中找到匹配的事实或规则。该目标与事实 parent (margaret, kim) 统一。这证明了该目标，只剩下一个目标：

```
parent (kim, GreatGrandchild).
```

这个剩余目标可以通过与数据库中的事实 parent (kim, holly) 统一来证明。这完成了证明。Prolog 系统将报告成功，绑定为 GreatGrandchild = holly。请注意，系统只报告查询中实际出现的变量的绑定。为了求解查询，它还需要找到 GGP、GP、P 和 GGC 的绑定，但它会将它们保密。

greatgrandparent 不必直接定义，也可以通过单独的 grandparent 谓词间接定义：

```
grandparent (GP, GC) :-
    parent (GP, P), parent (P, GC).
```

```
greatgrandparent (GGP, GGC) :-
    grandparent (GGP, P), parent (P, GGC).
```

请注意，两条规则都包含一个名为 P 的变量。这引出了作用域的问题，在 Prolog 中这很简单：

变量定义的作用域是包含它的子句。

子句中以大写字母开头的名称的第一次出现，作为该名称变量的定义。该子句中同一名称的所有其他出现都在该定义的作用域内，并绑定到同一个变量。例如，名称 P 在 grandparent 规则中出现两次。这两次出现绑定到同一个变量。每当该变量绑定到某个术语时，两次出现都会受到影响。名称 P 在 greatgrandparent 规则中也出现两次。这些出现绑定到一个完全不同的名为 P 的变量，与 grandparent 规则中同名的变量无关。

greatgrandparent 规则将 grandparent 术语作为其条件之一。规则可以是递归的，其条件与自身的头统一。就像在 ML 中一样，这就是 Prolog 中所有真正有趣的工作的完成方式。这里有一个例子——一个基于 parent 事实定义的 ancestor 谓词：

```
ancestor(X, Y) :- parent(X, Y).
ancestor(X, Y) :-
    parent(Z, Y),
    ancestor(X, Z).
```

该谓词使用两条规则定义。第一条说，如果 X 是 Y 的父母，那么 X 是 Y 的祖先。第二条说，如果 X 是 Y 的某个父母的祖先，那么 X 是 Y 的祖先。可以为同一谓词给出尽可能多的不同规则。在这个例子中，第一条规则是递归定义的基础情况，第二条规则是归纳情况。Prolog 语言系统按给定顺序尝试规则来搜索证明，因此基础情况规则和事实几乎总是应放在第一位。下面是新 ancestor 谓词的一些示例查询：

```
?- ancestor(jean, jean).
false.

?- ancestor(kim, holly).
true.

?- ancestor(A, holly).
A = kim ;
A = margaret ;
A = esther ;
A = herbert ;
false.
```

你现在已经看到了 Prolog 的完整核心语法。Prolog 程序是一系列子句，每个子句要么是事实，要么是规则。

```
<clause> ::= <fact> | <rule>
<fact> ::= <term> .
<rule> ::= <term> :- <termlist> .
<termlist> ::= <term> | <term> , <termlist>
```

完整的 Prolog 比这多了一点语法，但不多。它在语法上是一种非常简单的语言。

## 19.5 Prolog 的两面

你已经看到 Prolog 规则说明如何证明某事；要证明头，就要证明条件。第 20 章将进一步讨论 Prolog 的执行模型。当你理解 Prolog 的执行模型，并知道程序中有哪些规则和事实（以及顺序）时，你就可以准确预测任何查询会发生什么。

这是一种思考 Prolog 的方式——一种过程式的思考方式。但 Prolog 的魅力之一在于，故事还有另一面，纯粹逻辑的一面。与其把规则看作证明某事的指令，不如只关注其逻辑内容。例如，再考虑一下 greatgrandparent 规则：

```
greatgrandparent(GGP, GGC) :-
    parent(GGP, GP), parent(GP, P), parent(P, GGC).
```

从过程角度看，这被描述为证明 greatgrandparent 查询的配方：

- 要证明 greatgrandparent(GGP, GGC)，找到一些 GP 和 P，使得你可以证明 parent(GGP, GP)，然后是 parent(GP, P)，然后是 parent(P, GGC)。

关注其逻辑内容，它可以被描述为一种通过蕴含关系将 parent 事实与 greatgrandparent 事实联系起来的断言：

- 对于 GGP、GP、P 和 GGC 的所有绑定，如果 parent(GGP, GP) 和 parent(GP, P) 和 parent(P, GGC) 为真，那么 greatgrandparent(GGP, GGC) 为真。

在一阶逻辑的数学语言中，这可以写成

```
∀GGP,GP,GGC . parent(GGP,GP) ^ parent(GP,P) ^ parent(P,GGC)
=> greatgrandparent(GGP,GGC)
```

