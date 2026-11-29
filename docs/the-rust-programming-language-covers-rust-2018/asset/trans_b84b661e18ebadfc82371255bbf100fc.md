

= note: #[warn(unused_variables)] 默认开启
= note: 要避免此警告，请考虑使用 `_size` 代替

warning: 未使用的变量：`f`
--> src/lib.rs:8:30
  |
8 | pub fn execute<F>(&self, f: F)
  |                    ^
  |
= note: 要避免此警告，请考虑使用 `_f` 代替

我们现在只收到警告了，这意味着它可以编译！但是请注意，如果你尝试 `cargo run` 并在浏览器中发出请求，你会在浏览器中看到本章开头看到的那些错误。我们的库实际上还没有调用传递给 `execute` 的闭包！

> **注意**
>
> *你可能听过关于具有严格编译器的语言（如 Haskell 和 Rust）的一句谚语：“如果代码可以编译，它就能运行。”但这句谚语并不普遍适用。我们的项目可以编译，但它什么也不做！如果我们正在构建一个真正的、完整的项目，现在是开始编写单元测试以检查代码是否可以编译并具有我们想要的行为的好时机。*

## 在 `new` 中验证线程数量

我们将继续收到警告，因为我们没有对 `new` 和 `execute` 的参数做任何处理。让我们按照想要的行为实现这些函数的函数体。首先，让我们考虑 `new`。之前，我们为 size 参数选择了 `u32` 类型，因为线程数为负的线程池没有意义。然而，线程数为零的线程池也没有意义，但零是一个完全有效的 `u32`。我们将添加代码，在返回 `ThreadPool` 实例之前检查 `size` 是否大于零，如果收到零，则使用 `assert!` 宏使程序 panic，如清单 20-13 所示。

```rust:filename[src/lib.rs]
impl ThreadPool {
    /// Create a new `ThreadPool`.
    ///
    /// The size is the number of threads in the pool.
    ///
    /// # Panics
    ///
    /// The `new` function will panic if the size is zero.
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        ThreadPool
    }
    // --snip--
}
```

清单 20-13: 如果 `size` 为零，则实现 `ThreadPool::new` 以 panic

我们使用文档注释为 `ThreadPool` 添加了一些文档。请注意，我们遵循了良好的文档实践，添加了一个指出函数可能 panic 的情况的章节 ❶，如第 14 章所讨论。尝试运行 `cargo doc --open` 并单击 `ThreadPool` 结构体，查看为 `new` 生成的文档是否美观！

与在这里添加 `assert!` 宏不同 ❷，我们可以让 `new` 返回一个 `Result`，就像我们在清单 12-9 第 245 页的 *I/O* 项目中对 `Config::new` 所做的那样。但是，我们在此情况下决定，尝试创建没有任何线程的线程池应该是一个不可恢复的错误。如果你觉得有挑战精神，尝试编写一个带有以下签名的 `new` 版本以比较两个版本：

```rust
pub fn new(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

### 创建存储线程的空间

现在我们知道如何确保拥有存储在池中的有效线程数量，可以在返回 `ThreadPool` 结构体之前创建这些线程并将其存储其中。但是，我们如何“存储”一个线程呢？让我们再看一眼 `thread::spawn` 的签名：

```rust
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static
```

`spawn` 函数返回一个 `JoinHandle<T>`，其中 `T` 是闭包返回的类型。让我们也尝试使用 `JoinHandle` 并看看会发生什么。在我们的情况中，我们传递给线程池的闭包将处理连接且不返回任何内容，因此 `T` 将是单元类型 `()`。

清单 20-14 中的代码可以编译，但尚未创建任何线程。我们更改了 `ThreadPool` 的定义，使其持有 `thread::JoinHandle<()>` 实例的向量，将向量的容量初始化为 `size`，设置了一个将运行一些代码以创建线程的 `for` 循环，并返回了一个包含它们的 `ThreadPool` 实例。

```rust
src/lib.rs
❶ use std::thread;

pub struct ThreadPool {
    ❷ threads: Vec<thread::JoinHandle<()>>,
}

impl ThreadPool {
    // --snip--
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        ❸ let mut threads = Vec::with_capacity(size);

        for _ in 0..size {
            // create some threads and store them in the vector
        }

        ThreadPool {
            threads
        }
    }
    // --snip--
}
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_507_0.png)

我们已将 `std::thread` 引入库 crate 的作用域 ❶，因为我们正在将 `thread::JoinHandle` 用作 `ThreadPool` 中向量项的类型 ❷。

一旦收到有效的 size，我们的 `ThreadPool` 就会创建一个可以容纳 `size` 个项的新向量 ❸。我们在这本书中尚未使用过 `with_capacity` 函数，它执行与 `Vec::new` 相同的任务，但有一个重要区别：它在向量中预先分配空间。因为我们知道需要在向量中存储 `size` 个元素，所以提前进行此分配比使用 `Vec::new` 略高效，后者会在插入元素时自行调整大小。

当你再次运行 `cargo check` 时，你会收到更多警告，但它应该会成功。

## **负责将代码从 `ThreadPool` 发送到线程的 `Worker` 结构体**

我们在清单 20-14 的 `for` 循环中留下了一个关于创建线程的注释。在这里，我们将看看如何实际创建线程。标准库提供了 `thread::spawn` 作为创建线程的一种方式，并且 `thread::spawn` 期望获取线程创建后应立即运行的代码。然而，在我们的情况中，我们想要创建线程并让它们 *等待* 我们稍后发送的代码。标准库的线程实现不包含任何做到这一点的方法；我们必须手动实现它。

我们将通过在 `ThreadPool` 和线程之间引入一个新的数据结构来改变这种行为，该数据结构将管理这种新行为。我们将此数据结构称为 `Worker`，这是池实现中的常见术语。想象一下餐厅厨房里工作的人：工人们等待顾客的订单到来，然后负责接收这些订单并完成它们。

我们将不再在 `ThreadPool` 中存储 `JoinHandle<()>` 实例的向量，而是存储 `Worker` 结构体的实例。每个 `Worker` 将存储一个 `JoinHandle<()>` 实例。然后我们将在 `Worker` 上实现一个方法，该方法将获取要运行的代码闭包并将其发送给已经在运行的线程以执行。我们还将给每个 worker 一个 `id`，以便在记录日志或调试时能够区分池中的不同 worker。

让我们对创建 `ThreadPool` 时发生的情况做出以下更改。我们将在以这种方式设置好 `Worker` 后，实现将闭包发送到线程的代码：

- 1. 定义一个持有 `id` 和 `JoinHandle<()>` 的 `Worker` 结构体。
- 2. 更改 `ThreadPool` 以持有 `Worker` 实例的向量。

- 3. 定义一个 `Worker::new` 函数，它接收一个 id 编号并返回一个持有该 id 和使用空闭包生成的线程的 `Worker` 实例。

- 4. 在 `ThreadPool::new` 中，使用 `for` 循环计数器生成一个 id，使用该 id 创建一个新的 `Worker`，并将 worker 存储在向量中。

- 如果你想接受挑战，请在查看清单 20-15 中的代码之前尝试自行实现这些更改。

- 准备好了吗？这里是清单 20-15，展示了一种进行上述修改的方法。

src/lib.rs
```rust
use std::thread;

pub struct ThreadPool {
    workers: Vec<Worker>,
}

impl ThreadPool {
    // --snip--
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        let mut workers = Vec::with_capacity(size);

        for id in 0..size {
            workers.push(Worker::new(id));
        }

        ThreadPool {
            workers
        }
    }
    // --snip--
}

struct Worker {
    id: usize,
    thread: thread::JoinHandle<()>,
}

impl Worker {
    fn new(id: usize) -> Worker {
        let thread = thread::spawn(move || {
            Worker {
                id,
                thread,
            }
        });
    }
}
```

> 清单 20-15: 修改 ThreadPool 以持有 Worker 实例，而不是直接持有线程

