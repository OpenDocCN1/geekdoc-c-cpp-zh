

### 练习 5.3

定义一个列表推导式，使其具有与内置函数 filter 相同的行为。

```
filter :: (* -> bool) -> [*] -> [*]
filter pred anylist = [x <- anylist | pred x]
```

这可以读作：所有元素 x 的列表，其中 x 依次来自列表 anylist，且 pred x 求值为 True。

### 练习 5.4

使用列表推导式重写快速排序。

```
qsort :: (* -> * -> bool) -> [*] -> [*]
qsort order = qsort'
  where
  xqsort [] = []
  xqsort (front : rest)
    = xqsort [x | x <- rest; order x front]
    ++ [front] ++
    xqsort [x | x <- rest; ~ (order x front)]
```

该算法与本章前面所示相同，但 split 函数已被两个列表推导式取代。第一个生成列表其余部分中所有满足以下条件的值：对于每个值 x，对 x 和 front 的 order 谓词求值为 True；第二个则生成不满足该条件的值。还要注意，辅助函数不必携带 order，因为它在作用域内。

### 练习 5.5

使用列表推导式编写一个函数，生成从给定下限到上限之间所有偶数的平方列表。修改此函数以生成偶数及其平方的无限列表。

一种方法是生成 low 和 high 之间的所有可能整数，并创建仅包含满足 mod 2 = 0 约束的那些整数的平方列表：

```
gensquares low high
  = [x * x | x <- [low .. high] ; x mod 2 = 0]
```

这可以轻松调整以适应无限列表：

```
infinite_squares
  = [(x, x * x) | x <- [2..] ; x mod 2 = 0]
```

或者，可以利用列表推导式识别整数区间的能力：

```
infinite_squares = [(x, x * x) | x <- [2,4..]]
```

## 第 6 章 解答

### 练习 6.1

编写一个函数来计算一对坐标之间的距离。

此解决方案最难的部分是记住几何知识！

```
coords ::= Coords (num,num,num)

distance ::= coords -> coords -> num
distance (Coords (x1,y1,z1)) (Coords (x2,y2,z2))
= sqrt (square (x2 - x1) + square (y2 - y1) + square (z2 - z1))
where
square n = n * n
```

### 练习 6.2

给定代数类型：

```
action ::= Stop | No_change | Start
| Slow_down | Prepare_to_start
```

编写一个函数，在交通信号灯的每个可能状态变化时采取适当操作。

```
drive ::= traffic_light -> traffic_light -> action
drive Green Amber = Slow_down
drive Amber Red = Stop
drive Red Red_amber = Prepare_to_start
drive Red_amber Green = Start
drive x x = No_change
drive x y = error "broken lights"
```

### 练习 6.3

Bochvar 三值逻辑有常量来指示表达式是真、假还是无意义。为该逻辑提供代数类型定义，以及执行 &、\/ 和逻辑蕴含的等效三值版本的函数。注意，如果表达式的任何部分无意义，则整个表达式应被视为无意义。

```
bochvar ::= TRUE | FALSE | MEANINGLESS

andB :: bochvar -> bochvar -> bochvar
andB TRUE TRUE = TRUE
andB MEANINGLESS any = MEANINGLESS
andB any MEANINGLESS = MEANINGLESS
andB avalue bvalue = FALSE
```

```
orB :: bochvar -> bochvar -> bochvar
orB FALSE FALSE = FALSE
orB MEANINGLESS any = MEANINGLESS
orB any MEANINGLESS = MEANINGLESS
orB avalue bvalue = TRUE

impB :: bochvar -> bochvar -> bochvar
impB TRUE FALSE = FALSE
impB MEANINGLESS any = MEANINGLESS
impB any MEANINGLESS = MEANINGLESS
impB avalue bvalue = TRUE
```

### 练习 6.4

解释为什么试图使用嵌套列表来镜像树数据结构是不明智的。

在确定正确的列表嵌套层级之前，有必要知道树的深度。这是因为 Miranda 不允许列表包含混合类型的元素，例如，双层嵌套列表与三层嵌套列表属于不同类型。如果已知树的深度，则每个嵌套列表可以具有相同的深度；但这违背了树数据结构的目的，该结构设计为任意深度。

### 练习 6.5

许多有用的树操作函数自然地源自二叉树的规范。编写函数以与列表操作函数 map 和 # 相对应（以树中节点数为准）。

map 的等效函数只需遍历树，将参数函数应用于每个非空节点：

```
maptree :: (** -> **) -> tree * -> tree **

maptree ff Tnil = Tnil
maptree ff (Tree (ltree, node, rtree))
  = Tree (maptree ff ltree, ff node, maptree ff rtree)
```

# 的等效函数可以通过遍历树并为每个非空节点加 1 来编写，尽管更简单的方法是复用一些现有代码：

```
nodecount = (#) . tree_to_list
```

### 练习 6.6

如果将函数 list_to_tree 写成如下形式，会有什么后果：

```
list_to_tree order = reduce (insertleaf order) Tnil
```

这会失败，因为 reduce 期望其第一个参数为以下形式的函数：

```
* -> ** -> **
```

而 (insertleaf order) 具有以下类型：

```
tree * -> * -> tree *
```

其一般形式为：

```
* -> ** -> *
```

在程序设计和调试目的下，查看函数的类型总是有价值的。

### 练习 6.7

编写一个函数，从排序树中删除一个元素并返回仍然排序的树。

基本情况是：删除终端节点（例如，节点 0 和节点 7），这会使树的其余部分保持不变；以及尝试从空树中删除节点，这是一个错误。

![](img/d831436b9f95930c835de712844f45fb_299_0.png)

图 A.1 示例树。

一般情况是删除非终端节点。在这里，只需对删除节点下方的子树重新排序。一种方法是用删除节点下方左子树中的最大值替换被删除的值。因此，给定图 A.1 中的示例树，删除节点 8 将需要将值 8 替换为值 7。包含替换值的节点现在必须被删除；这可能导致树的进一步重新排序。

例如，要删除节点 12，将需要值 11 取代 12 的位置；这意味着接下来必须从其原始位置删除节点 11，从而导致值 10 取代其位置；这意味着接下来必须从其原始位置删除节点 10，这可以通过简单删除来实现，无需考虑进一步的子树。

按照上述非正式规范：

```
delnode :: (* -> * -> bool) -> * -> tree * -> tree *
delnode ff item Tnil
= error "delnode: item not in tree"
delnode order item (Tree(Tnil, item, rtree))
= rtree || 'promote' right subtree
delnode order item (Tree(ltree, item, rtree))
= || replace deleted node with new root and
|| delete new root from left subtree
Tree (delnode order newroot ltree, newroot, rtree)
where
newroot
= findhighest ltree
findhighest (Tree (ltree, node, Tnil))
= node
findhighest (Tree (ltree, node, rtree))
= findhighest rtree
delnode order item (Tree(ltree, node, rtree))
= || look for item in rest of tree
Tree (delnode order item ltree, node, rtree),
if order item node
= Tree (ltree, node, delnode order item rtree),
otherwise
```

注意，当条件 item = node 为真时，该方法通过从左子树中选择新根来进行；因此无需检查右子树是否为空。

有一种更简单的方法，即先将树展平，然后从结果列表中删除该项，然后使用 list_to_tree 将列表转回树。然而，这种方法会立即导致病态不平衡的树，因为传递给 list_to_tree 的列表参数是完全排序的，因此所有树节点都只有一个分支。

## 第 7 章 解答

### 练习 7.1

如果使用如下递归底层数据表示：algnat := Zero | Succ algnat，请为 nat 原语提供函数定义。

此练习的解决方案表明，自然数可以仅使用构造函数 Succ 和 Zero 来建模；不需要任何底层内置类型。abstype 体提供了算术和关系运算符以及 makeNat 和 show 接口的示例。

```
abstype nat
with
makeNat :: num -> nat
plusNat :: nat -> nat -> nat
timesNat :: nat -> nat -> nat
equalNat :: nat -> nat -> bool
shownat :: nat -> [char]
|| etc
nat_type := Zero | Succ nat_type
nat == nat_type

makeNat x = error "makeNat: non-negative integer expected\n",
    if (x < 0) \/ (~ (integer x))
    = xmakeNat x, otherwise
where
xmakeNat 0 = Zero
xmakeNat x = Succ (xmakeNat (x - 1))

plusNat x Zero = x
plusNat x (Succ y) = plusNat (Succ x) y

timesNat x Zero = Zero
timesNat x (Succ Zero) = x
timesNat x (Succ y) = plusNat x (timesNat x y)

equalNat (Zero) (Zero) = True
equalNat (Succ x) (Succ y) = equalNat x y
equalNat (Succ x) (Zero) = False
equalNat (Zero) (Succ x) = False

shownat Zero = "Zero"
shownat (Succ x) = "(Succ " ++ (shownat x) ++ ")"
```

请注意，plusNat 的定义与第 2 章中所示的 plus 的累积递归定义非常相似。

