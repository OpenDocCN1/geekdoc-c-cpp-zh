

![](img/c6d57da9075e1512a2e36abf96b9b0f2_234_0.png)

图 4.11 运行 ObjArg.js 产生的两个输出警告窗口。

JavaScript 中的方法只是被赋值为对象属性值的函数。例如，考虑图 4.12 中的 JavaScript 代码，它创建了一个可用于二叉搜索树数据结构的节点对象（有关二叉搜索树的更多内容见第 4.10.7 节）。代码首先声明一个名为 leaf() 的函数，仅当节点表示叶节点时（即其 left 和 right 属性的值均为 null 时）才返回 true。如前所述，此函数声明还创建了一个名为 leaf 的变量，该变量包含对表示函数的对象的引用。随后程序包含以下语句

```
node.isLeaf = leaf;
```

这会创建一个名为 isLeaf 的属性，并将其赋值为对 leaf 对象的引用。换句话说，这在 node 对象上创建了一个方法。虽然方法名可以与函数名相同，但这并非必要。程序稍后会使用类似以下的表达式调用 isLeaf() 方法：

```
node1.isLeaf()
```

如果你运行该程序，会看到第一个节点不是叶节点，而第二个节点是叶节点。

如 leaf() 函数体所示，JavaScript 关键字 this 用于允许方法访问其所属对象的其他属性。也就是说，如果在作为某个对象方法的函数体中的表达式里使用了 this，那么在调用该方法时，this 将求值为对该对象的引用。因此，当在 node1 上调用 leaf() 方法从而导致 leaf() 被调用时，leaf() 内部的表达式 this 将求值为对 node1 的引用。

```
// NodeWithMethod.js

// leaf() returns true iff this node is a leaf node.
// It is designed to be called as a method, not directly
// as a function.
function leaf() {
  return this.left == null && this.right == null;
}

// makeBTree(value) creates a binary tree node and
// initializes its value to the given argument.
// It also adds an isLeaf() method to the node.
function makeBTree(value) {
  var node = new Object();
  node.left = node.right = null;
  node.value = value;
  node.isLeaf = leaf;
  return node;
}

// Create and initialize two node objects, making the second
// a child of the first.
var node1 = makeBTree(3);
var node2 = makeBTree(7);
node1.right = node2;

// Output the value of isLeaf() on each node
window.alert("node1 is a leaf: " + node1.isLeaf());
window.alert("node2 is a leaf: " + node2.isLeaf());
```

图 4.12 包含 leaf() 方法的节点对象的程序。

请注意，函数 leaf() 被声明为函数，但仅旨在作为方法使用，而不是作为函数。为了明确这一意图（例如，这对维护该程序的其他人可能有帮助），最好是完全避免声明该函数，而是直接创建方法。事实上，我们可以通过删除 leaf() 的声明，并将对 node.isLeaf 的赋值替换为以下内容来实现：

```
// NodeWithMethod2.js
// Remove leaf() declaration found in NodeWithMethod.js
...
node.isLeaf = function leaf() {
  return this.left == null && this.right == null;
};
```

当 function 关键字出现在预期表达式的位置时（例如赋值语句的右侧），它标志着函数表达式的开始。此类表达式求值为表示函数的对象值，就像函数声明一样。然而，关键区别在于，脚本引擎不会为函数表达式创建的对象创建变量。因此，如果我们使用函数表达式创建 isLeaf() 方法，则将无法直接调用 leaf()。

我应该解释一下这段代码的一个语法方面：请注意，leaf() 函数表达式的最终右花括号后有一个分号。这个分号标志着给 isLeaf 属性赋值的语句的结束。虽然 JavaScript 并不总是要求这样（因为语法规则通常允许省略分号），但包含它是良好的做法。

最后一点说明：如果一个函数声明了一个局部变量，并且还求值了一个函数表达式，且该函数表达式包含对该局部变量的引用，那么在声明该变量的函数返回后，该局部变量将继续存在。

## 4.10.6 构造函数

前一示例中的函数 makeBTree() 充当表示二叉搜索树节点的对象的一种构造函数。虽然这段代码相当简单，但可以使用 JavaScript 的构造函数机制使其更加简单。

图 4.13 说明了 JavaScript 构造函数的使用。理解每个函数不仅可以作为函数和作为

```javascript
// BTNode.js

// BTNode(value) is a constructor for a binary tree node.
// It initializes its value to the given argument.
// It also adds an isLeaf() method to the node.
function BTNode(value) {
    // Note that we no longer need to create an Object
    // explicitly and use "this" to reference the object
    // initialized.
    this.left = this.right = null;
    this.value = value;
    this.isLeaf =
        function leaf() {
            return this.left == null && this.right == null;
        };
    // Notice that we no longer return a value.
}

// Create and initialize two node objects, making the second
// a child of the first.
// Notice the use of "new" to call a function as a constructor.
var node1 = new BTNode(3);
var node2 = new BTNode(7);
node1.right = node2;

// Output the value of isLeaf() on each node
window.alert("node1 is a leaf: " + node1.isLeaf());
window.alert("node2 is a leaf: " + node2.isLeaf());
```

图 4.13 定义和使用对象构造函数的程序。

方法，还可以作为构造函数。也就是说，你声明的每个 JavaScript 函数也会自动成为构造函数。因此，图 4.13 开头声明的 BTNode() 函数可以用作构造函数，尽管其声明与任何其他函数声明没有区别。

你通过在调用前加上 new 关键字来告诉脚本引擎你想以构造函数的方式调用函数。因此，在初始化 node1 和 node2 的语句中，我们是以构造函数而非标准函数的方式调用 BTNode()。当函数作为构造函数被调用时，脚本引擎会自动创建一个空对象，并在函数体内将 this 关键字与该对象关联。这就是为什么我们不需要在 BTNode() 函数中像之前在 makeBTree() 函数中那样显式创建对象的原因。这也是为什么我们在 BTNode() 函数体的赋值语句中使用 this 关键字的原因。

最后，虽然 BTNode() 函数不返回值，但每个用于以构造函数方式调用此函数的 new 表达式都会将脚本引擎自动创建并由 BTNode() 函数体中的代码初始化的对象作为其值返回。因此，与之前一样，该程序的输出将显示第一个节点不是叶节点，而第二个节点是叶节点。

因此，尽管 JavaScript 没有与 Java 和 C++ 中完全相同的类概念，但我们看到构造函数机制可以用于提供有些相似的功能。事实上，当我们在 JavaScript 中使用 new 构造对象时，构造的对象被称为用作构造函数的函数（对象）的实例。在前一示例中，我们可以将 node1 和 node2 称为 BTNode 的实例。JavaScript 的 instanceof 运算符可用于测试一个对象是否是另一个对象的实例。例如，将以下代码

```
// Test that node1 is an instance of BTNode
window.alert("node1 is instance of BTNode: " +
(node1 instanceof BTNode));
```

添加到 BTNode.js 文件末尾会产生输出 node1 is instance of BTNode: true。

## 4.10.7 示例：二叉树

我们将通过编写创建和使用简单二叉搜索树的代码来结束本节关于 JavaScript 对象的内容。回顾一下，在二叉树中，每个节点都有左子节点和右子节点，尽管其中一个或两个子节点可能为空（null）。在二叉搜索树中，每个节点 N 都具有这样的属性：存储在 N 左子树中的节点的所有值（如果有）都小于 N 的值，而存储在其右子树中的所有值都大于 N 的值。因此，我们可以先将搜索值与根节点的值进行比较，来搜索某个值是否存储在这样的树中。如果值匹配，则搜索结束。否则，如果搜索值小于根值，我们继续在左子树中搜索，因为我们知道如果该值在树中，则它一定在那里。同样，只有当搜索值大于根值时，我们才需要搜索右子树。

图 4.14 和 4.15 显示了用于创建具有 insert() 和 search() 方法的二叉搜索树对象的构造函数 SearchTree() 的 JavaScript 代码。该

