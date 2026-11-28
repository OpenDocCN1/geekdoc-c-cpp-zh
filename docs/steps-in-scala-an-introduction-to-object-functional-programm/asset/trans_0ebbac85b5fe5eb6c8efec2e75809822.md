

### 练习 3.1 编写两个函数，分别实现先序和后序树遍历策略。

虽然看到如何操作二叉树或更一般地说递归数据类型很有趣，但展示如何构建此类结构同样重要。与其展示如何构建任何二叉树，我们将展示如何构建二叉搜索树。粗略地说，二叉搜索树是这样一棵树：给定一个节点 $n$，其左子树仅包含小于该节点值的值，其右子树仅包含大于该节点值的值。此外，我们要求没有两个不同的节点可以持有相同的值。显然，我们不需要为这些树提供特殊定义——上面给出的定义即可。有趣的是，如果我们使用中序树遍历策略遍历并打印存储在二叉搜索树中的每个元素，这些元素将按升序打印。换句话说，构建二叉搜索树然后遍历该树可以被视为一种排序算法。

我们假设将从存储在列表中的数据构建一棵二叉搜索树。以下代码展示了如何从用户交互提供的数据构建列表。在第 37 页，我们展示了如何编写一个循环，从键盘输入一系列数字。以下骨架代码片段展示了如何从键盘输入构建列表：

```
var x:Int = __ // variable used to input numbers
var In:List[Int] = List()
do {
  .........
  if (! EOF) {
    In = x::In
  }
} while (! EOF)
```

现在我们有了列表，接下来实际构建树。为此，我们需要一个函数，一次将一个元素插入树中。该函数将由另一个函数反复使用，该函数将列表的所有元素插入树中。图 3.1 中的代码展示了如何做到这一点。请注意，我们有一个嵌套函数定义。我们选择以这种方式定义函数 mkTree，以便保持事物简单，至少对用户而言是如此。递归函数 insert 有两个参数：要插入树中的元素和树本身。如果树为空，它只返回一个新节点。否则，如果元素小于当前节点中存储的元素，它返回当前节点，并将元素插入树的左子树；如果元素大于当前节点中存储的元素，它返回当前节点，并将元素存储

```
def mkTree (l:List[Int]): BinTree = {
  def insert(x: Int, t:BinTree) : BinTree = {
    t match {
      case EmptyTree => Node(x,EmptyTree,EmptyTree)
      case Node(y,l,r) => if (x < y)
        Node(y,insert(x,l),r)
      else if (x > y)
        Node(y,l,insert(x,r))
      else
        EmptyTree
    }
  } // end of insert
  l match {
    case Nil => EmptyTree
    case x::xs => insert(x,mkTree(xs))
  }
}
```

图 3.1 从列表构建二叉搜索树的函数。

在树的右子树中。最后，如果元素等于列表中的元素，则将其忽略，这就是函数返回空树的原因。函数 mkTree 首先创建一棵空树，然后将列表的元素按逆序插入树中。为了帮助读者完全理解函数 mkTree 的操作方式，我们在图 3.2 中提供了对该函数调用的完整跟踪。

### 练习 3.2 编写一个函数 reflect，它接受一棵二叉树并返回第二棵二叉树，其左子树是原始树的右子树，其右子树是原始树的左子树。

### 练习 3.3 链表是一种可以在 Scala 中按如下方式定义的数据类型：

```
abstract class LinkedList
case object EmptyList extends LinkedList
case class Node(elem: Int, next: LinkedList)
```

编写函数来创建链表，从列表中删除特定元素，并在特定位置添加元素。

一个与中序树遍历解决方案相似的问题是汉诺塔问题。该问题可以如下表述（有关更多信息，请参见 Apostolos 的网页）。

```
mkTree((1,3,2)) =
    insert(1,mkTree((3,2)))
    = insert(1,insert(3,mkTree((2))))
    = insert(1,insert(3,insert(2,insert(Nil))))
    = insert(1,insert(3,insert(2,EmptyTree))))
    = insert(1,insert(3,Node(2,EmptyTree,EmptyTree))))
    = insert(1,Node(2,EmptyTree,insert(3,EmptyTree))))
    = insert(1,Node(2,EmptyTree,Node(3,EmptyTree,EmptyTree))))
    = Node(2,insert(1,EmptyTree),Node(3,EmptyTree,EmptyTree)))
    = Node(2,Node(1,EmptyTree,EmptyTree),Node(3,EmptyTree,EmptyTree)))
```

图 3.2. mkTree (1,3, 2) 的完整求值。

有三根柱子和一叠放在第一根柱子上的圆盘，最小的在顶部，最大的在底部。谜题的目的是将整个塔从第一根柱子移到第二根柱子，每次只移动一个圆盘，并遵守较大的圆盘不能放在较小的圆盘之上的规则。

该问题可以通过简单的问题归约方法求解。将原始问题（即使用柱子 C 将 n 个圆盘的塔从柱子 A 移到柱子 B）归约为一组更简单问题的一种方法涉及以下推理链。

- (i) 为了将所有圆盘移到柱子 B，我们肯定必须将最大的圆盘移到那里，并且在将最大的圆盘移到柱子 B 之前，柱子 B 必须是空的。

- (ii) 现在看初始配置，在所有其他圆盘首先被移走之前，我们无法再移动最大的圆盘。此外，其他圆盘不应移到柱子 B，因为那样我们就无法将最大的圆盘移到那里。因此，我们应该先将所有其他圆盘移到柱子 C。

- (iii) 然后我们可以完成从柱子 A 将最大的圆盘移到柱子 B 的关键步骤，并继续解决问题

以这种方式，我们将移动塔的问题归约为移动高度小一的塔的问题以及移动最大圆盘的问题。这个解决方案可以最有效地表现为递归函数。函数 hanoi 实现了上述解决方案建议的递归解决方案：

```scala
def hanoi(n:Int):List[String] = {
  def move(A: String, B: String) = List(A+B)
  def _hanoi(n: Int, A: String,
             B: String,
             C: String):List[String] =
    if (n>1)
      _hanoi(n-1,A,C,B):::move(A,B):::_hanoi(n-1,C,B,A)
    else
      List()
  _hanoi("n", "A", "B", "C")
}
```

现在让我们看看如何处理 s-表达式。s-表达式是一种数据结构，构成纯 Lisp 的基础。

### 定义 2 假设 T 是一种简单类型，其元素称为原子。那么 s-表达式的集合定义为满足以下条件的最小集合：

- (i) 原子是 s-表达式，

- (ii) 如果 s1 和 s2 是 s-表达式，那么对 (s1,s2) 也是。

定义字符 s-表达式并不困难，如下所示：

```
abstract class SExp
case object NilSExp extends SExp
case class Atom(elem: Char) extends SExp
case class Pair(left : SExp,
right: SExp) extends SExp
```

显然，构建 s-表达式有许多方法。尽管如此，以下函数可以用于交互式构建 s-表达式：

```
def createSExp() : SExp = {
  println("Enter choice...")
  println("0 for NIL");
  println("1 for ATOM");
  print("2 for PAIR\n?");
  val choice : Int = readInt()
  if (choice == NIL)
    return NilSExp
  else if (choice == ATOM) {
    print("Enter atom...\n? ");
    val s : Char = readChar()
    return Atom(s)
  }
  else
    return Pair(createSExp(),createSExp())
}
```

### 练习 3.4 编写一个函数 printSExp，它将其唯一参数完全带括号地打印出来。例如，如果它的参数是 s-表达式

```
Pair(Atom("a"),Pair(Atom("b"),Atom("c")))
```

它必须打印 (a, (b, c))。

### 练习 3.5 传统上，Lisp 编程语言包括三个运算符：car，它返回 s-表达式的第一个元素；cdr，它返回 s-表达式的其余部分；cons，它接受两个 s-表达式并创建一个新的。编写三个函数来实现这些运算符的功能。

