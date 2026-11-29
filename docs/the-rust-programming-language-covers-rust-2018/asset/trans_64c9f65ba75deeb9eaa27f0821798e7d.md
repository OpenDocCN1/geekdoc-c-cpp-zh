
为 1，永远。为了可视化这个引用循环，我们在图 15-4 中创建了该图。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_372_0.png)

如果取消最后一行 `println!` 的注释并运行程序，Rust 将尝试打印这个循环，a 指向 b，b 指向 a，如此循环直到栈溢出。

在这种情况下，创建引用循环后程序立即结束。这个循环的后果并不严重。但是，如果一个更复杂的程序在循环中分配了大量内存并长期持有它，该程序将使用比所需更多的内存，并可能使系统不堪重负，导致可用内存耗尽。

创建引用循环并不容易，但也并非不可能。如果你拥有包含 `Rc<T>` 值的 `RefCell<T>` 值，或类似的具有内部可变性和引用计数的类型嵌套组合，你必须确保不创建循环：你不能依赖 Rust 来捕获它们。创建引用循环将是你程序中的一个逻辑错误，你应该使用自动化测试、代码审查和其他软件开发实践来尽量减少这种情况。

避免引用循环的另一种方法是重新组织数据结构，使一些引用表示所有权，而另一些引用不表示所有权。结果是，你可以拥有由一些所有权关系和一些非所有权关系组成的循环，并且只有所有权关系会影响值是否可以被丢弃。在清单 15-25 中，我们始终希望 `Cons` 变体拥有其列表，因此无法重新组织数据结构。让我们看一个使用由父节点和子节点组成的图的示例，以了解何时使用非所有权关系是防止引用循环的适当方式。

## 防止引用循环：将 `Rc<T>` 转换为 `Weak<T>`

到目前为止，我们已经演示了调用 `Rc::clone` 会增加 `Rc<T>` 实例的 `strong_count`，并且只有当 `Rc<T>` 实例的 `strong_count` 为 0 时才会清理它。你也可以通过调用 `Rc::downgrade` 并传递 `Rc<T>` 的引用来在 `Rc<T>` 实例内创建对值的弱引用。当你调用 `Rc::downgrade` 时，你会得到类型为 `Weak<T>` 的智能指针。调用 `Rc::downgrade` 不是将 `Rc<T>` 实例中的 `strong_count` 增加 1，而是将 `weak_count` 增加 1。`Rc<T>` 类型使用 `weak_count` 来跟踪存在多少个 `Weak<T>` 引用，类似于 `strong_count`。区别在于 `weak_count` 不需要为 0，`Rc<T>` 实例才会被清理。

强引用是共享 `Rc<T>` 实例所有权的方式。弱引用不表示所有权关系。它们不会导致引用循环，因为任何涉及弱引用的循环都会在涉及值的强引用计数为 0 时被打破。

因为 `Weak<T>` 引用的值可能已被丢弃，所以要对 `Weak<T>` 指向的值做任何操作，你必须确保该值仍然存在。方法是对 `Weak<T>` 实例调用 `upgrade` 方法，它将返回一个 `Option<Rc<T>>`。如果 `Rc<T>` 值尚未被丢弃，你会得到 `Some` 结果；如果 `Rc<T>` 值已被丢弃，你会得到 `None` 结果。因为 `upgrade` 返回 `Option<T>`，Rust 将确保处理 `Some` 情况和 `None` 情况，且不会出现无效指针。

举例来说，我们将不再使用只知道下一项的列表，而是创建一棵树，其项既知道子项 *也* 知道父项。

### 创建树数据结构：带有子节点的节点

首先，我们将构建一棵知道其子节点的树。我们将创建一个名为 `Node` 的结构体，它持有自己的 `i32` 值以及对其子节点 `Node` 值的引用：

```rust filename=src/main.rs
use std::rc::Rc;
use std::cell::RefCell;

#[derive(Debug)]
struct Node {
    value: i32,
    children: RefCell<Vec<Rc<RefCell<Node>>>>,
}
```

我们希望 `Node` 拥有其子节点，并希望与变量共享该所有权，以便可以直接访问树中的每个 `Node`。为此，我们将 `Vec<T>` 的项定义为 `Rc<Node>` 类型的值。我们还希望修改哪些节点是另一个节点的子节点，因此在子节点中的 `Vec<Rc<Node>>` 外部有一个 `RefCell<T>`。

接下来，我们将使用结构体定义创建一个名为 `leaf`、值为 `3` 且没有子节点的 `Node` 实例，以及另一个名为 `branch`、值为 `5` 且以 `leaf` 作为其子节点之一的实例，如清单 15-27 所示。

```rust filename=src/main.rs
fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        children: RefCell::new(vec![]),
    });

    let branch = Rc::new(Node {
        value: 5,
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });
}
```

> 清单 15-27. 创建没有子节点的叶节点和带有 leaf 作为其子节点之一的分支节点

我们克隆 `leaf` 中的 `Rc<Node>` 并将其存储在 `branch` 中，这意味着 `leaf` 中的 `Node` 现在有两个所有者：`leaf` 和 `branch`。我们可以通过 `branch.children` 从 `branch` 到达 `leaf`，但无法从 `leaf` 到达 `branch`。原因是 `leaf` 没有指向 `branch` 的引用，不知道它们有关联。我们希望 `leaf` 知道 `branch` 是其父节点。我们将在下一部分这样做。

### 添加从子节点到父节点的引用

为了让子节点知道其父节点，我们需要在 `Node` 结构体定义中添加一个 parent 字段。难点在于决定 parent 的类型应该是什么。我们知道它不能包含 `Rc<T>`，因为这会创建一个引用循环：`leaf.parent` 指向 branch，而 `branch.children` 指向 leaf，这会导致它们的 `strong_count` 值永远不会为 0。

换一种方式思考关系，父节点应该拥有其子节点：如果父节点被丢弃，其子节点也应该被丢弃。但是，子节点不应该拥有其父节点：如果我们丢弃子节点，父节点仍应存在。这是弱引用的用武之地！

因此，我们不使用 `Rc<T>`，而是让 `parent` 的类型使用 `Weak<T>`，具体来说是 `RefCell<Weak<Node>>`。现在我们的 `Node` 结构体定义如下：

```rust filename=src/main.rs
use std::rc::{Rc, Weak};
use std::cell::RefCell;

#[derive(Debug)]
struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,
    children: RefCell<Vec<Rc<Node>>>,
}
```

节点将能够引用其父节点，但不拥有其父节点。在清单 15-28 中，我们更新 `main` 以使用这个新定义，这样叶节点就有办法引用其父节点 `branch`。

```rust filename=src/main.rs
fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        ① parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });

    ② println!("leaf parent = {:?}", leaf.parent.borrow().upgrade());

    let branch = Rc::new(Node {
        value: 5,
        ③ parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });

    ④ *leaf.parent.borrow_mut() = Rc::downgrade(&branch);

    ⑤ println!("leaf parent = {:?}", leaf.parent.borrow().upgrade());
}
```

> *清单 15-28：带有指向其父节点 `branch` 的弱引用的叶节点*

创建叶节点与清单 15-27 中创建叶节点的方式类似，除了 parent 字段：leaf 开始时没有父节点，因此我们创建一个新的空 `Weak<Node>` 引用实例 ①。

此时，当我们尝试使用 upgrade 方法获取 `leaf` 的父节点引用时，会得到一个 None 值。我们在第一个 `println!` 语句 **3** 的输出中看到了这一点：

```
leaf parent = None
```

当我们创建 `branch` 节点时，它的 `parent` 字段中也会有一个新的 `Weak<Node>` 引用 **3**，因为 `branch` 没有父节点。我们仍然将 `leaf` 作为 `branch` 的子节点之一。一旦在 `branch` 中有了 `Node` 实例，我们就可以修改 `leaf` 以给它一个指向其父节点的 `Weak<Node>` 引用 **3**。我们在 `leaf` 的 `parent` 字段中的 `RefCell<Weak<Node>>` 上使用 `borrow_mut` 方法，然后使用 `Rc::downgrade` 函数从 `branch` 中的 `Rc<Node>` 创建一个指向 `branch` 的 `Weak<Node>` 引用。

当我们再次打印 `leaf` 的父节点 **5** 时，这次我们会得到一个包含 `branch` 的 Some 变体：现在 `leaf` 可以访问其父节点了！当我们打印 `leaf` 时，我们也避免了最终导致栈溢出的循环，就像在清单 15-26 中那样；`Weak<Node>` 引用被打印为 `(Weak)`：

```
leaf parent = Some(Node { value: 5, parent: RefCell { value: (Weak) }, children: RefCell { value: [Node { value: 3, parent: RefCell { value: (Weak) }, children: RefCell { value: [] } } ] } })
```

没有无限输出表明这段代码没有创建引用循环。我们还可以通过查看调用 `Rc::strong_count` 和 `Rc::weak_count` 得到的值来判断这一点。

### 可视化 strong_count 和 weak_count 的变化

让我们通过创建一个新的内部作用域并将 `branch` 的创建移入该作用域，来查看 `Rc<Node>` 实例的 `strong_count` 和 `weak_count` 值如何变化。这样做，我们可以看到 `branch` 被创建并在超出作用域时被丢弃时会发生什么。修改内容如清单 15-29 所示。

```rust filename=src/main.rs
fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });

    **3** println!(
        "leaf strong = {}, weak = {}",
        Rc::strong_count(&leaf),
        Rc::weak_count(&leaf),
    );

    **4** {
        let branch = Rc::new(Node {
            value: 5,
            parent: RefCell::new(Weak::new()),
```
