

我们创建一个变量 `one_borrow` 用于从 `borrow_mut` 返回的 `RefMut<...>` 智能指针。然后我们以同样的方式在变量 `two_borrow` 中创建另一个可变借用。这会在同一作用域中创建两个可变引用，这是不允许的。当我们为库运行测试时，清单 15-23 中的代码将在没有任何错误的情况下编译，但测试会失败：

```
--- tests::it_sends_an_over_75_percent_warning_message stdout ---
thread 'tests::it_sends_an_over_75_percent_warning_message' panicked at 'already borrowed: BorrowMutError', src/libcore/result.rs:906:4
note: run with 'RUST_BACKTRACE=1' for a backtrace.
```

注意，代码因消息 "已借用: `BorrowMutError`" 而 panic。这就是 `RefCell<...>` 在运行时处理借用规则违规的方式。

在运行时而非编译时捕获借用错误意味着你会在开发过程的更晚阶段才发现代码中的错误，甚至可能要等到代码部署到生产环境后才发现。此外，由于在运行时而非编译时跟踪借用，你的代码会产生少量的运行时性能开销。但是，使用 `RefCell<...>` 使得可以编写一个模拟对象，该对象可以在仅允许不可变值的上下文中使用时修改自身以跟踪其所见的消息。尽管存在权衡，你仍可以使用 `RefCell<...>` 来获得比常规引用提供的更多功能。

## 通过组合 `Rc<T>` 和 `RefCell<T>` 拥有可变数据的多个所有者

使用 `RefCell<T>` 的常见方式是将其与 `Rc<T>` 结合使用。请回顾，`Rc<T>` 允许你对某些数据拥有多个所有者，但它只对该数据提供不可变访问。如果你有一个持有 `RefCell<T>` 的 `Rc<T>`，你可以获得一个既可以有多个所有者 *且* 可以被修改的值！

例如，请回顾清单 15-18 中的 cons 列表示例，我们在其中使用 `Rc<T>` 来允许多个列表共享对另一个列表的所有权。由于 `Rc<T>` 仅持有不可变值，一旦创建了列表，我们就无法更改列表中的任何值。让我们添加 `RefCell<T>` 以获得更改列表中值的能力。清单 15-24 显示，通过在 `Cons` 定义中使用 `RefCell<T>`，我们可以修改所有列表中存储的值。

```
#[derive(Debug)]
enum List {
    Cons(Rc<RefCell<i32>>, Rc<List>),
    Nil,
}

use crate::List::{Cons, Nil};
use std::rc::Rc;
use std::cell::RefCell;

fn main() {
    let value = Rc::new(RefCell::new(5));

    let a = Rc::new(Cons(Rc::clone(&value), Rc::new(Nil)));
    let b = Cons(Rc::new(RefCell::new(6)), Rc::clone(&a));
    let c = Cons(Rc::new(RefCell::new(10)), Rc::clone(&a));

    *value.borrow_mut() += 10;

    println!("a after = {:?}", a);
    println!("b after = {:?}", b);
    println!("c after = {:?}", c);
}
```

清单 15-24：使用 `Rc<RefCell<i32>>` 创建一个我们可以修改的列表

我们创建一个 `Rc<RefCell<i32>>` 的实例并将其存储在名为 `value` 的变量 **1** 中，以便稍后可以直接访问它。然后我们在 `a` 中创建一个带有 `Cons` 变体的列表，该变体持有 `value` **2**。我们需要克隆 `value`，以便 `a` 和 `value` 都拥有内部 **5** 值的所有权，而不是将所有权从 `value` 转移到 `a` 或从 `value` 进行借用。

我们将列表 `a` 包装在 `Rc<T>` 中，这样当我们创建列表 `b` 和 `c` 时，它们都可以引用 `a`，这正是我们在清单 15-18 中所做的。

在 `a`、`b` 和 `c` 中创建列表后，我们向 `value` **3** 中的值添加 10。我们通过在 `value` 上调用 `borrow_mut` 来实现这一点，它使用我们在第 5 章中讨论的自动解引用功能（参见第 94 页的“-> 运算符在哪里？”）将 `Rc<T>` 解引用为内部 `RefCell<T>` 值。`borrow_mut` 方法返回一个 `RefMut<T>` 智能指针，我们对其使用解引用运算符并更改内部值。

当我们打印 `a`、`b` 和 `c` 时，可以看到它们都具有修改后的值 15 而不是 5：

```
a after = Cons(RefCell { value: 15 }, Nil)
b after = Cons(RefCell { value: 6 }, Cons(RefCell { value: 15 }, Nil))
c after = Cons(RefCell { value: 10 }, Cons(RefCell { value: 15 }, Nil))
```

这个技术非常巧妙！通过使用 `RefCell<T>`，我们有一个外部不可变的 `List` 值。但是，我们可以使用 `RefCell<T>` 上提供对其内部可变性访问的方法，以便在需要时修改我们的数据。运行时的借用规则检查保护我们免受数据竞争，有时为了这种数据结构的灵活性，牺牲一点速度是值得的。

标准库中还有其他提供内部可变性的类型，例如 `Cell<T>`，它类似，只不过不是向内部值提供引用，而是将值复制进出 `Cell<T>`。还有 `Mutex<T>`，它提供了跨线程使用安全的内部可变性；我们将在第 16 章讨论其用法。有关这些类型之间差异的更多详细信息，请查看标准库文档。

## 引用循环可能导致内存泄漏

Rust 的内存安全保证使得意外创建永远不会被清理的内存（即内存泄漏）变得困难，但并非不可能。完全防止内存泄漏并不像在编译时禁止数据竞争那样是 Rust 的保证之一，这意味着在 Rust 中内存泄漏是内存安全的。我们可以看到，Rust 通过使用 `Rc<T>` 和 `RefCell<T>` 允许内存泄漏：可以创建项目之间循环引用的引用。这会导致内存泄漏，因为循环中每个项目的引用计数永远不会达到 0，值也永远不会被丢弃。

### 创建引用循环

让我们看看引用循环是如何发生的以及如何防止它，从清单 15-25 中的 `List` 枚举定义和 `tail` 方法开始。

```
src/main.rs

use std::rc::Rc;
use std::cell::RefCell;
use crate::List::{Cons, Nil};

#[derive(Debug)]
enum List {
    Cons(i32, RefCell<Rc<List>>),
    Nil,
}

impl List {
    fn tail(&self) -> Option<&RefCell<Rc<List>>> {
        match self {
            Cons(_, item) => Some(item),
            Nil => None,
        }
    }
}
```

清单 15-25. 一个持有 `RefCell<T>` 的 cons 列表定义，以便我们可以修改 `Cons` 变体所引用的内容

我们使用的是清单 15-5 中 `List` 定义的另一种变体。`Cons` 变体中的第二个元素现在是 `RefCell<Rc<List>>`，这意味着我们不是像在清单 15-24 中那样修改 `i32` 值，而是想要修改 `Cons` 变体所指向的 `List` 值。我们还添加了一个 `tail` 方法，以便在拥有 `Cons` 变体时方便地访问第二个项目。

在清单 15-26 中，我们添加了一个使用清单 15-25 中定义的 `main` 函数。这段代码在 `a` 中创建一个列表，在 `b` 中创建一个指向 `a` 中列表的列表。然后它修改 `a` 中的列表以指向 `b`，从而创建一个引用循环。沿途有一些 `println!` 语句来显示在此过程的各个点上的引用计数。

```
src/main.rs
fn main() {
    let a = Rc::new(Cons(5, RefCell::new(Rc::new(Nil))));
    
    println!("a initial rc count = {}", Rc::strong_count(&a));
    println!("a next item = {:?}", a.tail());

    let b = Rc::new(Cons(10, RefCell::new(Rc::clone(&a))));
    
    println!("a rc count after b creation = {}", Rc::strong_count(&a));
    println!("b initial rc count = {}", Rc::strong_count(&b));
    println!("b next item = {:?}", b.tail());

    if let Some(link) = a.tail() {
        *link.borrow_mut() = Rc::clone(&b);
    }
    
    println!("b rc count after changing a = {}", Rc::strong_count(&b));
    println!("a rc count after changing a = {}", Rc::strong_count(&a));

    // Uncomment the next line to see that we have a cycle;
    // it will overflow the stack.
    // println!("a next item = {:?}", a.tail());
}
```

> *清单 15-26：创建两个相互指向的 List 值的引用循环*

我们在变量 `a` 中创建一个持有初始列表为 `5, Nil` 的 `List` 值的 `Rc<Cons>` 实例。然后我们在变量 `b` 中创建另一个持有 `List` 值的 `Rc<Cons>` 实例，它包含值 `10` 并指向 `a` 中的列表。

我们修改 `a` 使其指向 `b` 而不是 `Nil`，从而创建一个循环。我们通过使用 `tail` 方法获取对 `a` 中 `RefCell<Rc<Cons>>` 的引用，并将其放入变量 `link` 中。然后我们在 `RefCell<Rc<Cons>>` 上使用 `borrow_mut` 方法，将内部值从持有 `Nil` 值的 `Rc<Cons>` 更改为 `b` 中的 `Rc<Cons>`。

当我们运行这段代码，暂时保留最后一行 `println!` 被注释掉时，我们将得到以下输出：

```
a initial rc count = 1
a next item = Some(RefCell { value: Nil })
a rc count after b creation = 2
b initial rc count = 1
b next item = Some(RefCell { value: Cons(5, RefCell { value: Nil }) })
b rc count after changing a = 2
a rc count after changing a = 2
```

在我们将 `a` 中的列表更改为指向 `b` 之后，`a` 和 `b` 中 `Rc<Cons>` 实例的引用计数都是 2。在 `main` 结束时，Rust 会先尝试丢弃 `b`，这会将 `b` 中 `Rc<Cons>` 实例的计数减少 1。但是，因为 `a` 仍然引用了原来在 `b` 中的那个 `Rc<Cons>`，该 `Rc<Cons>` 的计数为 1 而不是 0，因此 `Rc<Cons>` 在堆上的内存不会被丢弃。内存将就那样留在那里，计数为

