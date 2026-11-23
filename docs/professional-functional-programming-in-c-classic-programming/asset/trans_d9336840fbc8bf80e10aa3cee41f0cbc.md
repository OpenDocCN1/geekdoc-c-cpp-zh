

```
get {
    return value;
}

public static readonly UnbalancedBinaryTree<T> Empty =
    new UnbalancedBinaryTree<T>() ;
public UnbalancedBinaryTree() {
    isEmpty = true;
}

public UnbalancedBinaryTree(UnbalancedBinaryTree<T> left,
    T value, UnbalancedBinaryTree<T> right) {
    this.left = left;
    this.right = right;
    this.value = value;
}

public static UnbalancedBinaryTree<T> Insert(T value,
    UnbalancedBinaryTree<T> tree) {
    if (tree.IsEmpty) {
        return new UnbalancedBinaryTree<T>(Empty, value, Empty);
    } else {
        int compareResult = Comparer<T>.Default.Compare(value, tree.Value);
        if (compareResult < 0) {
            return new UnbalancedBinaryTree<T>(
                Insert(value, tree.Left),
                tree.Value,
                tree.Right);
        } else if (compareResult > 0) {
            return new UnbalancedBinaryTree<T>(
                tree.Left,
                tree.Value,
                Insert(value, tree.Right));
        } else {
            return tree;
        }
    }
}

public UnbalancedBinaryTree<T> Insert(T value) {
    return UnbalancedBinaryTree<T>.Insert(value, this);
}
...
```

代码片段 UnbalancedBinaryTree.cs

在这个简单的示例中，一个值得观察的有趣之处是，.NET 类型系统不允许你对与树一起使用的类型施加有用的约束。存在一个逻辑约束：只有那些可以使用 `Comparer<T>` 标准机制进行比较的类型才能工作。但是 `Comparer<T>` 尝试至少两个不同的接口来完成其工作：`IComparable<T>` 和 `IComparable`。不可能在类上施加这样的约束：“类型 T 必须实现 `IComparable<T>` 或 `IComparable` 之一。”

即使某个类型支持使用 `Comparer<T>` 进行比较，这也无法提供很大的灵活性。在使用数据结构存储有序数据时，按照某个算法对数据进行排序是常见需求。因此，基于类和接口实现比较逻辑通常是不够的。能够传入一个委托来执行比较会更有意义，.NET Framework 默认声明了几个这样的委托。但是 `Comparer<T>.Default` 提供的泛型比较机制并没有提供任何帮助——要创建一个具有灵活比较选项的泛型类，你需要自己编写大量代码来覆盖所有可能性。

由于需要考虑 `IComparable` 接口的泛型和非泛型变体，因此实际上不可能对 `UnbalancedBinaryTree<T>` 类使用泛型约束。类型系统和框架本身的这些不足之处，与具有非常强大类型系统的类型函数式语言（例如 Haskell）相比，有很大差别。

最后，使用 `UnbalancedBinaryTree<T>` 非常简单；它与之前的队列和列表具有相同的函数式 API。以下是几行代码以供说明：

```
var tree = FCSList.UnbalancedBinaryTree<int>.Empty;
tree = tree.Insert(10);
tree = tree.Insert(5);
tree = tree.Insert(15);
tree = tree.Insert(1);
tree = tree.Insert(10);
Console.WriteLine(tree);
```

如你所见，值 10 被插入了两次。该树实现为 Set 集合类型，因此它实际上不会存储集合中已存在的第二个相等值。因此，最后一行的输出如下：

[1, 5, 10, 15]

## 红黑树

持久化容器数据结构的最后一个示例是红黑树实现。这可能是你尚未尝试过的东西。它基于一个更复杂的算法，在函数式实现中看到它很有趣。

红黑树是如何工作的？想象一下，在通常的二叉搜索树中，每个节点除了值以及树节点通常具有的左节点和右节点成员外，还有一个颜色。颜色可以是红色或黑色。有一些规则定义了节点如何着色，以及在查看父节点及其子节点时允许哪些颜色组合。在插入过程中，有一个平衡操作，如果发现插入操作违反了一条或多条规则，它会对某些节点组合执行旋转。

这个相当复杂机制的目的是平衡树，使其深度对于所包含的项目数量尽可能小。深度较小的树比深度较大的树搜索速度更快，因此红黑树使用其颜色算法优化访问时间。该算法本身在计算机科学文献以及维基百科等资源中有详细记录。

树的插入函数如下所示：

```
public static RedBlackTree<T> Insert(T value, RedBlackTree<T> tree) {
    Func<RedBlackTree<T>, RedBlackTree<T>> ins = null;
    ins = t => {
        if (t.IsEmpty)
            return new RedBlackTree<T>(Color.Red, Empty, value, Empty);
        var compareResult = Comparer<T>.Default.Compare(value, t.Value);
        if (compareResult < 0)
            return new RedBlackTree<T>(t.NodeColor, ins(t.Left), t.Value, t.Right);
        else if (compareResult > 0)
            return new RedBlackTree<T>(t.NodeColor, t.Left, t.Value, ins(t.Right));
        else
            return t;
    };
    var insResult = ins(tree);
    return new RedBlackTree<T>(Color.Black, insResult.Left,
        insResult.Value, insResult.Right);
}
```

这个 Insert 函数与 UnbalancedBinaryTree 的函数非常相似。一个区别是，平衡辅助函数在正确的位置被调用。第二个区别是使用了内部递归，这使得函数的最后一步可以是将返回的树“重新着色”为黑色节点。通过为插入步骤使用嵌套委托，算法利用闭包来处理值；如果没有闭包，值就必须作为另一个参数传入，这对于递归的简单性来说并不可取。

以下是平衡函数：

```
private static RedBlackTree<T> Balance(Color nodeColor,
    RedBlackTree<T> left, T value, RedBlackTree<T> right) {
    if (nodeColor == RedBlackTree<T>.Color.Black) {
        if ((!left.IsEmpty) &&
            (left.NodeColor == RedBlackTree<T>.Color.Red &&
            (!left.Left.IsEmpty) &&
            left.Left.Left.NodeColor == RedBlackTree<T>.Color.Red))
            return new RedBlackTree<T>(Color.Red,
                new RedBlackTree<T>(Color.Black,
                    left.Left.Left, left.Left.Value, left.Left.Right),
                left.Value,
                new RedBlackTree<T>(Color.Black,
                    left.Right, value, right));
        if ((!left.IsEmpty) &&
            (left.NodeColor == RedBlackTree<T>.Color.Red &&
            (!left.Right.IsEmpty) &&
            left.Right.Left.NodeColor == RedBlackTree<T>.Color.Red))
            return new RedBlackTree<T>(Color.Red,
                new RedBlackTree<T>(Color.Black,
                    left.Left, left.Value, left.Right.Left),
                    left.Right.Left.Value,
                    new RedBlackTree<T>(Color.Black,
                        left.Right.Right, value, right));
    }
```

![](img/19ce05d83a9118fa54c72204e3284ad6_207_0.png)

```
if (((!right.IsEmpty) &&
    right.NodeColor == RedBlackTree<T>.Color.Red &&
    !(right.Left.IsEmpty) &&
    right.Left.NodeColor == RedBlackTree<T>.Color.Red)
    return new RedBlackTree<T>(Color.Red,
        new RedBlackTree<T>(Color.Black,
            left, value, right.Left.Left,
            right.Left.Right.Value, right.Left.Right,
            right.Right));
if (((!right.IsEmpty) &&
    right.NodeColor == RedBlackTree<T>.Color.Red &&
    !(right.Right.IsEmpty) &&
    right.Right.NodeColor == RedBlackTree<T>.Color.Red)
    return new RedBlackTree<T>(Color.Red,
        new RedBlackTree<T>(Color.Black,
            left, value, right.Left,
            right.Value,
            new RedBlackTree<T>(Color.Black,
                right.Right.Left, right.Right.Value, right.Right.Right));
}
return new RedBlackTree<T>(nodeColor, left, value, right);
}
```

这是一段相当令人印象深刻的代码，它执行了所有正确的操作，以确保不再违反红黑树规则。然而，将其包含在这里的主要原因是将其与 Haskell 中相同平衡算法的实现进行比较：

```
balance B (T R (T R a x b) y c) z d = T R (T B a x b) y (T B c z d)
balance B (T R a x (T R b y c)) z d = T R (T B a x b) y (T B c z d)
balance B a x (T R (T R b y c) z) d = T R (T B a x b) y (T B c z d)
balance B a x (T R b y (T R c z d)) = T R (T B a x b) y (T B c z d)
balance color a x b = T color a x b
```

这是一个非常有趣的例子，展示了函数式语言中的语法元素是多么简洁且富有表现力。这五行 Haskell 代码与前面的 C# 代码做完全相同的事情。详细解释这一点将超出本书的范围。Haskell 代码摘自 Okasaki 的书 _纯函数式数据结构_ —— 如果你对更多函数式数据结构及其在函数式语言中的实现感兴趣，这本书强烈推荐阅读！

在 C# 中使用 RedBlackTree<T> 与使用 UnbalancedBinaryTree<T> 相同：

```
var tree = FCSColl.RedBlackTree<int>.Empty;
tree = tree.Insert(10);
tree = tree.Insert(5);
tree = tree.Insert(15);
tree = tree.Insert(1);
```

