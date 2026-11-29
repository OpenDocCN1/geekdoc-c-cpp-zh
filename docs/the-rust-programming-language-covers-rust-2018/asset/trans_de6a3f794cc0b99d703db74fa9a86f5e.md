
我们将 `ThreadPool` 中的字段名称从 `threads` 改为 `workers`，因为它现在保存的是 `Worker` 实例，而不是 `JoinHandle<()>` 实例。我们使用 for 循环中的计数器作为 `Worker::new` 的参数，并将每个新的 `worker` 存储在名为 `workers` 的向量中。

外部代码（如我们在 `src/bin/main.rs` 中的服务器）不需要知道在 `ThreadPool` 中使用 `worker` 结构体的实现细节，因此我们将 `Worker` 结构体及其 new 函数设为私有。`Worker::new` 函数使用我们给它的 `id`，并存储一个通过使用空闭包生成新线程而创建的 `JoinHandle<()>` 实例。

这段代码将编译通过，并存储我们作为 `ThreadPool::new` 参数指定的 `Worker` 实例数量。但我们在 `execute` 中得到的闭包*仍然*没有被处理。让我们看看接下来如何做到这一点。

## 通过通道向线程发送请求

现在我们要解决传给 `thread::spawn` 的闭包完全不执行任何操作的问题。目前，我们在 `execute` 方法中获取要执行的闭包。但我们需要在创建 `ThreadPool` 时为每个 `Worker` 提供一个给 `thread::spawn` 运行的闭包。

我们希望刚刚创建的 `Worker` 结构体从 `ThreadPool` 中保存的队列获取要运行的代码，并将该代码发送到其线程中运行。

在第 16 章中，你学习了 `channels`——一种在两个线程之间通信的简单方式——这非常适合这个用例。我们将使用通道作为作业队列，`execute` 会将作业从 `ThreadPool` 发送到 `Worker` 实例，然后由 `Worker` 将作业发送到其线程。计划如下：

- 1. `ThreadPool` 将创建一个通道并保留通道的发送端。
- 2. 每个 `worker` 将保留通道的接收端。
- 3. 我们将创建一个新的 `Job` 结构体，用于保存我们想要通过通道发送的闭包。
- 4. `execute` 方法将要执行的作业通过通道的发送端发送出去。
- 5. 在其线程中，`worker` 将遍历其接收端的通道，并执行接收到的任何作业的闭包。

让我们先在 `ThreadPool::new` 中创建一个通道，并在 `ThreadPool` 实例中保留发送端，如清单 20-16 所示。目前 `Job` 结构体不保存任何内容，但将是我们通过通道发送的项目类型。

```rust
// --snip--
use std::sync::mpsc;

pub struct ThreadPool {
    workers: Vec<Worker>,
    sender: mpsc::Sender<Job>,
}
```

清单 20-16：修改 `ThreadPool` 以存储发送 `Job` 实例的通道的发送端

在 `ThreadPool::new` 中，我们创建新通道并让线程池保留发送端。这将成功编译，但仍有警告。
让我们尝试在线程池创建通道时将通道的接收端传递给每个 worker。我们知道我们想在 worker 生成的线程中使用接收端，因此我们将在闭包中引用 `receiver` 参数。清单 20-17 中的代码目前还不能完全编译通过。

```rust
// --snip--
impl ThreadPool {
    // --snip--
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        let (sender, receiver) = mpsc::channel();

        let mut workers = Vec::with_capacity(size);

        for id in 0..size {
            workers.push(Worker::new(id, receiver));
        }

        ThreadPool {
            workers,
            sender,
        }
    }
    // --snip--
}
```

```rust
// --snip--
impl Worker {
    fn new(id: usize, receiver: mpsc::Receiver<Job>) -> Worker {
        let thread = thread::spawn(|| {
            // receiver;
        });
        Worker {
            id,
            thread,
        }
    }
}
```

清单 20-17：*将通道的接收端传递给 workers*

我们做了一些小而直接的更改：我们将通道的接收端传递给 `Worker::new`，然后在闭包中使用它。当我们尝试检查这段代码时，会得到这个错误：

```
$ cargo check
   Compiling hello v0.1.0 (file:///projects/hello)
error[E0382]: use of moved value: `receiver`
  --> src/lib.rs:27:42
27 |                 workers.push(Worker::new(id, receiver));
   |                                            ^^^^^^ value moved here in
   |                                            previous iteration of loop
   = note: move occurs because `receiver` has type `std::sync::mpsc::Receiver<Job>`, which does not implement the `Copy` trait
```

这段代码试图将 `receiver` 传递给多个 `Worker` 实例。这行不通，正如你从第 16 章中回忆的那样：Rust 提供的通道实现是多个 *生产者*，单个 *消费者*。这意味着我们不能只是克隆通道的消费端来修复这段代码。即使可以，那也不是我们想要使用的技术；相反，我们希望通过在所有 worker 之间共享单个接收端来在线程间分发作业。此外，从通道接收端获取作业涉及对 `receiver` 进行可变操作，因此线程需要一种安全的方式来共享和修改 `receiver`；否则，我们可能会遇到竞态条件（如第 16 章所述）。

回顾第 16 章中讨论的线程安全智能指针：为了在多个线程之间共享所有权并允许线程修改值，我们需要使用 `Arc<Mutex<T>>`。`Arc` 类型将允许多个 worker 拥有接收端，而 `Mutex` 将确保同一时间只有一个 worker 从接收端获取作业。清单 20-18 显示了我们需要做的更改。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_511_0.png)

```rust
// --snip--

impl ThreadPool {
    // --snip--
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        let (sender, receiver) = mpsc::channel();

        let receiver = Arc::new(Mutex::new(receiver));

        let mut workers = Vec::with_capacity(size);

        for id in 0..size {
            workers.push(Worker::new(id, Arc::clone(&receiver)));
        }

        ThreadPool {
            workers,
            sender,
        }
    } // --snip--

} // --snip--

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        // --snip--
    }
}
```

清单 20-18：使用 Arc 和 Mutex 在 workers 之间共享通道的接收端

在 `ThreadPool::new` 中，我们将通道的接收端放入 Arc 和 Mutex 中。对于每个新 worker，我们克隆 Arc 以增加引用计数，以便 workers 可以共享接收端的所有权。有了这些更改，代码可以编译了！我们快成功了！

## 实现 execute 方法

让我们终于在 ThreadPool 上实现 execute 方法。我们还将把 Job 从结构体更改为类型别名，用于保存 execute 接收的闭包类型的 trait 对象。如第 438 页“使用类型别名创建类型同义词”中所述，类型别名允许我们将长类型缩短。查看清单 20-19。

```rust
// --snip--

type Job = Box<FnOnce() + Send + 'static>;

impl ThreadPool {
    // --snip--
```

```rust
pub fn execute<F>(&self, f: F)
where
    F: FnOnce() + Send + 'static
{
    let job = Box::new(f);

    self.sender.send(job).unwrap();
}
```

清单 20-19：为保存每个闭包的 box 创建 Job 类型别名，然后将作业发送到通道中

在使用 execute 中获取的闭包创建新 Job 实例后，我们将该作业通过通道的发送端发送出去。我们在 send 上调用 unwrap 是为了处理发送失败的情况。例如，如果我们停止所有线程执行，这可能会发生，这意味着接收端已停止接收新消息。目前，我们无法停止线程执行：只要线程池存在，线程就会继续执行。我们使用 unwrap 的原因是我们知道失败情况不会发生，但编译器不知道。

但我们还没完全完成！在 worker 中，传递给 `thread::spawn` 的闭包仍然引用通道的接收端。相反，我们需要闭包无限循环，向通道的接收端请求作业，并在获取作业时运行它。让我们对 `Worker::new` 做清单 20-20 中所示的更改。

```rust
impl Worker {
    fn new(
        id: usize,
        receiver: Arc<Mutex<mpsc::Receiver<Job>>>,
    ) -> Worker {
        let thread = thread::spawn(move || {
            loop {
                let job = receiver.lock().unwrap().recv().unwrap();
                println!("Worker {} got a job; executing.", id);
                (*job)();
            }
        });
        Worker {
            id,
            thread,
        }
    }
}
```

清单 20-20：在 worker 的线程中接收并执行作业
