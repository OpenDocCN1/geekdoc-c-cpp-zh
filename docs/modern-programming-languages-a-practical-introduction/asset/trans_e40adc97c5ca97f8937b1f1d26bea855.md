

![](img/59c71329d91531d37012d04b9ebf1704_193_0.png)

这个 ML 会话构建了上面所示的值：

```
- INTNIL;
val it = INTNIL : intlist
- INTCONS (1, INTNIL);
val it = INTCONS (1,INTNIL) : intlist
- INTCONS (1, INTCONS (2, INTNIL));
val it = INTCONS (1,INTCONS (2,INTNIL)) : intlist
```

当然，ML 不会以标准列表表示法显示这些值；你必须自己编写一个函数来做到这一点。下面的函数 intListLength 计算 intlist 的长度。将其与随后的函数 listLength 进行比较，后者使用相同的方法计算普通 int 列表的长度。看看这两种类型有多相似？

```
fun intListLength INTNIL = 0
| intListLength (INTCONS (_,tail)) =
    1 + (intListLength tail);

fun listLength nil = 0
| listLength (_::tail) =
    1 + (listLength tail);
```

当然，预定义列表类型构造函数和 intlist 之间有一个主要区别：预定义列表是参数化的，而 intlist 仅适用于整数列表。这很容易补救。下面的 datatype mylist 与 intlist 类似，但是参数化的。比较两个定义，你会发现唯一的变化是将 int 类型替换为类型变量，作为类型构造函数的参数添加。

```
datatype 'element mylist =
    NIL
  | CONS of 'element * 'element mylist;
```

现在这是一个参数化列表类型构造函数，就像预定义列表一样。我们可以创建一个真正的 mylist 或一个 int mylist，ML 的类型推断以通常的方式处理它。

```
- CONS (1.0, NIL);
val it = CONS (1.0,NIL) : real mylist
- CONS (1, CONS (2, NIL));
val it = CONS (1,CONS (2,NIL)) : int mylist
```

几乎不需要对计算长度的函数进行任何更改，就可以让它处理这种新的多态列表。我们只需要使用新的数据构造函数 CONS 和 NIL。

```
fun myListLength NIL = 0
  | myListLength (CONS (_,tail)) =
    1 + myListLength(tail);
```

几乎你可以用预定义列表类型做的任何事情，现在都可以用 mylist 类型来做。下面是一个函数，用于求和 int mylist 的元素。这不是多态的，因为使用 + 运算符迫使 ML 确定元素类型。

```
fun addup NIL = 0
  | addup (CONS(head,tail)) =
    head + addup tail;
```

使用预定义列表类型时，我们不会费心编写像 addup 这样的函数。如第 9 章所示，使用 foldr 来求和 int 列表 x 更容易，只需编写 foldr op + 0 x。下面是针对 mylist 类型的 foldr 实现：

```
fun myfoldr f c NIL = c
  | myfoldr f c (CONS (a,b)) =
    f(a, myfoldr f c b);
```

现在我们可以通过编写 myfoldr op + 0 x 来求和 int mylist x。

简而言之，类型构造函数 mylist 的工作方式与预定义类型构造函数 list 完全相同。取任何在列表类型上工作的函数，将 nil 替换为 NIL，将 :: 替换为 CONS，你就得到了一个在 mylist 类型上工作的函数。当然，你并不真的想用自己的列表类型替换预定义列表类型。这些示例的目的是演示使用 datatype 来创建多态类型构造函数，并强调预定义列表类型没有任何原始魔法。它们可以使用普通的 ML 构造来定义。

实际上，`mylist` 类型构造函数和预定义 `list` 类型构造函数之间仍然有一个微小的区别：预定义的 `:` 函数是一个运算符，而 `CONS` 不是。这很容易修复。新 ML 运算符的定义方式不会详细展示，但这里有一个例子来引起你的兴趣：

```
- infixr 5 CONS;
infixr 5 CONS
- 1 CONS 2 CONS NIL;
val it = 1 CONS 2 CONS NIL : int mylist
```

现在你可以编写 `1 CONS 2 CONS NIL`，就像你可以使用预定义列表类型编写 `1::2::nil` 一样。（`infixr` 语句声明相关函数现在应被视为右结合的二元运算符。示例中的 `5` 是优先级别——在 ML 中，这与 `::` 运算符的优先级别相同。）

`mylist` 类型构造函数展示了如何使用递归定义的 datatype 来实现多态列表。同样的技巧可以用于多态二叉树。以下是 datatype 定义：

```
datatype 'a data tree =
    Empty
  | Node of 'a data tree * 'a * 'a data tree;
```

在这个定义中，树可以是空的，也可以由一个左子节点、一个数据元素和一个右子节点组成。类型变量 `'data` 是存储在节点中的元素的类型。此图示显示了 `int tree` 类型的一些可能值：

![](img/59c71329d91531d37012d04b9ebf1704_195_0.png)

![](img/59c71329d91531d37012d04b9ebf1704_195_1.png)

这个 ML 会话构建了上面所示的值：

```
- val treeEmpty = Empty;
val treeEmpty = Empty : 'a tree
- val tree2 = Node (Empty, 2, Empty);
val tree2 = Node (Empty, 2, Empty) : int tree
- val tree123 = Node (Node (Empty, 1, Empty),
2,
Node (Empty, 3, Empty)) ;
```

以下是一些对这些树进行操作的函数示例。这个函数接受一个 int tree 参数，并返回一个类似的树，但每个整数加 1。

```
fun incall Empty = Empty
| incall (Node (x,y,z)) =
Node(incall x, y+1, incall z);
```

例如，将其应用于之前的值 tree123 会产生以下结果：

```
- incall tree123;
val it = Node (Node (Empty, 2, Empty),
3,
Node (Empty, 4, Empty)) : int tree
```

下一个函数将 int tree 中的所有数字相加：

```
fun sumall Empty = 0
| sumall (Node (x,y,z)) =
sumall x + y + sumall z;
```

将其应用于值 tree123 会产生以下结果：

```
- sumall tree123;
val it = 6 : int
```

之前的函数 incall 和 sumall 不是多态的，因为它们仅适用于 int tree 值。这个多态函数接受任何类型的树并生成其值的列表：

```
fun listall Empty = nil
| listall (Node (x,y,z)) =
listall x @ y :: listall z;
```

例如，将其应用于值 tree123 会产生以下结果：

```
- listall tree123;
val it = [1,2,3] : int list
```

再举一个多态示例：这是对任何类型的树进行给定值的穷尽搜索：

```
fun isintree x Empty = false
  | isintree x (Node(left,y,right)) =
    x = y
    orelse isintree x left
    orelse isintree x right;
```

使用它来搜索值 tree123 会产生以下结果：

```
- isintree 4 tree123;
val it = false : bool
- isintree 3 tree123;
val it = true : bool
```

请注意，isintree 函数不对树中元素出现的顺序做任何假设；它会搜索整个树，直到找到元素为止。对于有序树（例如二叉搜索树），你可以做得更好——如果你做了练习 12，就能并且会做到。

## 11.6 结论——告别 ML

本章讨论了 ML 中的 datatype 定义。它探讨了一些示例，展示了简单的枚举、带参数的数据构造函数、带参数的类型构造函数，以及用于列表和树的递归定义类型。这是 ML 入门的结束。

此时，以下哪项最能描述你？

- A. 我就是无法对 ML 感到自在。我希望以后再也不必用函数式语言写任何代码了。
- B. 我非常喜欢 ML，并想做更多。

你选了 A 吗？别担心；你并不孤单。学习一点像 ML 这样的语言是一项有趣且开阔思维的练习，但并非每个人都对 ML 编程感到自在。下一种语言是 Java。也许那会更适合你。

你选了 B 吗？那么你可能对 ML 中被跳过的某些部分感兴趣。以下是其中一些列表：

- 记录——ML 支持记录，它们的处理方式有点像元组，只是元素是有名而非有编号。
- 数组——ML 支持数组，其元素可以被修改。这不属于纯函数式 ML 的一部分，但对于某些应用来说，数组太有用了，不能省略。

