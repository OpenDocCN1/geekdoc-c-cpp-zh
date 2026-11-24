

```
class BinTree:
    def __init__(self): # constructor
        self.data = self.lchild = self.rchild = None
        ...
        # other methods: insert, delete, lookup, ...
        def preorder(self):
            if self.data != None:
                yield self.data
            if self.lchild != None:
                for d in self.lchild.preorder():
                    yield d
            if self.rchild != None:
                for d in self.rchild.preorder():
                    yield d
```

图 6.5 用于二叉树节点前序枚举的 Python 迭代器。由于 Python 是动态类型语言，这段代码适用于任何支持 insert、lookup 等操作所需运算（可能仅限 <）的数据。在静态类型语言中，BinTree 类需要是泛型的。

```
for i in range(first, last, step):
    ...
```

这里有一个内置迭代器，它以 step 为增量生成从 first 到 first + [(last - first)/step] × step 的整数。

调用时，迭代器计算循环的第一个索引值，并通过执行 yield 语句将其返回给主程序。yield 的行为类似于 return，不同之处在于：当控制权在循环第一次迭代完成后转回迭代器时，迭代器会从上次停止的地方继续执行，而不是从其代码开头开始。当迭代器没有更多元素可生成时，它只是返回（不带值），从而终止循环。

实际上，迭代器是一个独立的控制线程，拥有自己的程序计数器，其执行与为其提供索引值的 for 循环交错进行。8 迭代机制起到了“解耦”枚举元素所需算法与使用这些元素的代码之间作用。

### 示例 6.67 用于树枚举的 Python 迭代器

range 迭代器在 Python 中是预定义的。作为更具说明性的示例，请考虑存储在二叉树中的值的前序枚举。用于此任务的 Python 迭代器出现在图 6.5 中。当从 for 循环的头部调用时，它在第一次迭代中生成根节点的值（如果有），然后递归调用自身两次，以枚举左子树和右子树中的值。

## 迭代器对象

如同大多数命令式语言所实现的那样，迭代既涉及一种特殊形式的 for 循环，也涉及用于枚举循环值的机制。这些概念可以分离。Euclid、C++、Java 和 Ada 2012 均提供类似于 Python 的枚举控制循环。然而，它们没有 yield 语句，也没有用于枚举值的独立线程式上下文；相反，迭代器是一个普通对象（在面向对象意义上），它提供用于初始化、生成下一个索引值以及测试完成情况的方法。在调用之间，迭代器的状态必须保存在对象的数据成员中。

### 示例 6.68 用于树枚举的 Java 迭代器

图 6.6 包含图 6.5 中 BinTree 类的 Java 等效实现。给定此代码，我们可以编写

```
BinTree<Integer> myTree = ...
...
for (Integer i : myTree) {
    System.out.println(i);
}
```

这里的循环是以下内容的语法糖

```
for (Iterator<Integer> it = myTree.iterator(); it.hasNext();) {
    Integer i = it.next();
    System.out.println(i);
}
```

更简洁版本的循环中冒号后面的表达式必须是一个支持标准 Iterable 接口的对象。该接口包括一个 iterator() 方法，用于返回 Iterator 对象。

### 示例 6.69 C++11 中的迭代

C++ 采用一种相关但略有不同的方法。通过适当的定义，前一示例中的 Java for 循环可以在 C++11 中写成如下形式：

```
tree_node* my_tree = ...
...
for (int n : *my_tree) {
    cout << n << "\n";
}
```

## 设计与实现

## 6.9 “真正的”迭代器与迭代器对象

虽然 C++ 和 Java 的迭代器库机制非常有用，但值得强调的是，它们并非 CLU、Python、Ruby 和 C# 中所见的“真正的”迭代器的功能等价物。它们的关键局限在于：需要以显式数据结构的形式维护所有中间状态，而不是可恢复执行上下文的程序计数器和局部变量。

```
class BinTree<T> implements Iterable<T> {
  BinTree<T> left;
  BinTree<T> right;
  T val;
  ...
  // other methods: insert, delete, lookup, ...

  public Iterator<T> iterator() {
    return new TreeIterator(this);
  }

  private class TreeIterator implements Iterator<T> {
    private Stack<BinTree<T>> s = new Stack<BinTree<T>>();
    TreeIterator(BinTree<T> n) {
      if (n.val != null) s.push(n);
    }

    public boolean hasNext() {
      return !s.empty();
    }

    public T next() {
      if (!hasNext()) throw new NoSuchElementException();
      BinTree<T> n = s.pop();
      if (n.right != null) s.push(n.right);
      if (n.left != null) s.push(n.left);
      return n.val;
    }

    public void remove() {
      throw new UnsupportedOperationException();
    }
  }
}
```

图 6.6 用于二叉树节点前序枚举的 Java 代码。嵌套的 TreeIterator 类使用一个显式的 Stack 对象（来自标准库）来跟踪尚未枚举其节点的子树。Java 泛型（作为 BinTree、Stack、Iterator 和 Iterable 的 <> 类型参数指定）允许 next 返回适当类型的对象，而不是无差别的 Object。remove 方法是 Iterator 接口的一部分，因此必须提供，即使只是作为占位符。

这个循环是以下内容的语法糖

```
for (tree_node::iterator it = my_tree->begin();
     it != my_tree->end(); ++it) {
  int n = *it;
  cout << n << "\n";
}
```

与 Java 迭代器拥有按需生成集合中连续元素的方法（并指示何时没有更多元素）不同，C++ 迭代器的设计旨在充当一种特殊的指针。

标准库中的支持例程利用该语言异常灵活的运算符重载和引用机制，重新定义了比较（==）、递增（++）、解引用（*）等操作，使得遍历集合元素看起来非常像使用指针算术来遍历常规数组（“C 中的指针与数组”，第 8.5.1 节）。

如同 Java 示例中一样，迭代器 `it` 封装了查找集合中连续元素并确定何时没有更多元素所需的所有状态。要获取当前元素，我们使用 `*` 或 `->` 运算符对迭代器进行“解引用”。迭代器的初始值由集合的 `begin` 方法生成。要推进到下一个元素，我们使用递增（`++`）运算符。end 方法返回一个特殊的迭代器，它“指向集合末尾之后”。递增（`++`）运算符必须返回一个引用，当集合用尽时，该引用与这个特殊迭代器相等。

实现我们的 C++ 树迭代器的代码比图 6.6 的 Java 版本要杂乱一些，原因是运算符重载、变量的值模型（需要显式引用和指针）以及缺乏垃圾回收。我们将细节留给练习 6.19。

## 使用一等函数进行迭代

在函数式语言中，能够“内联”指定函数有助于一种编程惯用法：将循环体编写为一个函数，以循环索引作为参数。然后将此函数作为最终参数传递给一个迭代器，而迭代器本身也是一个函数。在 Scheme 中，我们可以这样写

### 示例 6.70 在 Scheme 中将“循环体”传递给迭代器

```
(define uptoby
  (lambda (low high step f)
    (if (<= low high)
        (begin
          (f low)
          (uptoby (+ low step) high step f))
        '())))
```

然后我们可以按如下方式求前 50 个奇数的和：

```
(let ((sum 0))
  (uptoby 1 100 2
    (lambda (i)
      (set! sum (+ sum i))))
sum) ==> 2500
```

这里，循环体（`set! sum (+ sum i)`）是一个赋值。`==>` 符号（并非 Scheme 的一部分）在此用于表示“求值为”。

### 示例 6.71 在 Smalltalk 中使用块进行迭代

Smalltalk（我们将在第 10.7.1 节中讨论）支持类似的惯用法：

```
sum <- 0.
1 to: 100 by: 2 do:
  [:i | sum <- sum + i]
```

