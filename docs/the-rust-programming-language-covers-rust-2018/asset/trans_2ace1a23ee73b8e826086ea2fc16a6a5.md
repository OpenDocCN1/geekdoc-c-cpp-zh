

```rust
9    tx.send(val).unwrap();
10   println!("val is {}", val);
        ^^^ value used here after move
```
= note: 移动发生是因为 `val` 具有类型 `std::string::String`，它不实现 `Copy` trait

我们的并发错误导致了一个编译时错误。send 函数获取其参数的所有权，当值被移动时，接收者获取其所有权。这防止我们在发送后意外再次使用该值；所有权系统会检查一切是否正常。

## 发送多个值并查看接收器等待

清单 16-8 中的代码编译并运行了，但它并没有清楚地向我们展示两个独立的线程正在通过通道互相通信。在清单 16-10 中，我们做了一些修改，这些修改将证明清单 16-8 中的代码是并发运行的：生成的线程现在将发送多条消息，并在每条消息之间暂停一秒。

`src/main.rs`

```rust
use std::thread;
use std::sync::mpsc;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let vals = vec![
            String::from("hi"),
            String::from("from"),
            String::from("the"),
            String::from("thread"),
        ];

        for val in vals {
            tx.send(val).unwrap();
            thread::sleep(Duration::from_secs(1));
        }
    });

    for received in rx {
        println!("Got: {}", received);
    }
}
```

*清单 16-10：发送多条消息并在每条之间暂停*

这次，生成的线程有一个字符串向量，我们想将其发送到主线程。我们遍历它们，逐个发送，并在每个之间通过调用 `thread::sleep` 函数并传入 1 秒的 `Duration` 值来暂停。

在主线程中，我们不再显式调用 `recv` 函数：相反，我们将 `rx` 视为一个迭代器。对于接收到的每个值，我们将其打印出来。当通道关闭时，迭代将结束。

运行清单 16-10 中的代码时，您应该看到以下输出，每行之间暂停 1 秒：

Got: hi
Got: from
Got: the
Got: thread

因为主线程的 `for` 循环中没有任何暂停或延迟代码，我们可以判断主线程正在等待接收来自生成线程的值。

## 通过克隆发送端创建多个生产者

此前我们提到 `mpsc` 是 *多生产者，单消费者* 的缩写。让我们使用 `mpsc` 并扩展清单 16-10 中的代码，创建多个线程，它们都将值发送到同一个接收器。我们可以通过克隆通道的发送端来实现这一点，如清单 16-11 所示。

src/main.rs

// --snip--

let (tx, rx) = mpsc::channel();

let tx1 = mpsc::Sender::clone(&tx);
thread::spawn(move || {
    let vals = vec![
        String::from("hi"),
        String::from("from"),
        String::from("the"),
        String::from("thread"),
    ];

    for val in vals {
        tx1.send(val).unwrap();
        thread::sleep(Duration::from_secs(1));
    }
});

thread::spawn(move || {
    let vals = vec![
        String::from("more"),
        String::from("messages"),
        String::from("for"),
        String::from("you"),
    ];

for val in vals {
    tx.send(val).unwrap();
    thread::sleep(Duration::from_secs(1));
}
});

// --snip--

> *清单 16-11：从多个生产者发送多条消息*

这次，在创建第一个生成的线程之前，我们在通道的发送端上调用 `clone`。这将为我们提供一个新的发送句柄，可以将其传递给第一个生成的线程。我们将通道的原始发送端传递给第二个生成的线程。这给了我们两个线程，每个线程都向通道的接收端发送不同的消息。

运行代码时，您的输出应该类似于这样：

Got: hi
Got: more
Got: from
Got: messages
Got: for
Got: the
Got: thread
Got: you

您可能会看到值的顺序不同；这取决于您的系统。这正是并发既有趣又困难的原因。如果您尝试 `thread::sleep`，在不同线程中给它不同的值，每次运行都会更具非确定性，并且每次都会产生不同的输出。

现在我们已经了解了通道的工作原理，让我们来看看另一种并发方法。

## 共享状态并发

消息传递是处理并发的一种好方法，但不是唯一方法。请再次考虑 Go 语言文档口号中的这一部分：“通过共享内存进行通信。”

通过共享内存进行通信是什么样子？此外，为什么消息传递的爱好者不使用它，反而做相反的事？

从某种意义上说，任何编程语言中的通道都类似于单一所有权，因为一旦你将值通过通道传输，就不应该再使用该值。共享状态并发类似于多重所有权：多个线程可以同时访问同一个内存位置。如您在第 15 章中所见，智能指针使多重所有权成为可能，多重所有权可能会增加复杂性，因为这些不同的所有者需要管理。Rust 的类型系统和所有权规则大大有助于正确完成此管理。举个例子，让我们来看看互斥锁，它是共享内存中更常见的并发原语之一。

## 使用互斥锁一次允许一个线程访问数据

互斥锁是 *互斥* 的缩写，也就是说，互斥锁在任何给定时间只允许一个线程访问某些数据。要访问互斥锁中的数据，线程必须先请求获取互斥锁的 *锁*，以表明它想要访问。锁是互斥锁的一部分，是一个数据结构，用于跟踪谁当前对数据拥有独占访问权。因此，互斥锁被描述为通过锁定系统 *守护* 其持有的数据。

互斥锁以难以使用而闻名，因为您需要记住两条规则：

- 在使用数据之前，必须尝试获取锁。
- 使用完互斥锁所守护的数据后，必须解锁数据，以便其他线程可以获取锁。

作为互斥锁的现实世界比喻，想象一次只有单个麦克风的会议小组讨论。在小组成员发言之前，他们必须请求或表示他们想要使用麦克风。当他们拿到麦克风时，可以随意说话，然后将麦克风交给下一个请求发言的小组成员。如果小组成员用完后忘记传递麦克风，其他人就无法发言。如果共享麦克风的管理出错，小组讨论将无法按计划进行！

正确管理互斥锁可能非常棘手，这就是为什么许多人对通道情有独钟的原因。然而，得益于 Rust 的类型系统和所有权规则，您不可能在锁定和解锁上出错。

## Mutex<T> 的 API

作为使用互斥锁的示例，让我们先在单线程上下文中使用互斥锁，如清单 16-12 所示。

```rust
use std::sync::Mutex;

fn main() {
    let m = Mutex::new(5);

    {
        let mut num = m.lock().unwrap();
        *num = 6;
    }

    println!("m = {:?}", m);
}
```

清单 16-12：*出于简单性，在单线程上下文中探索 Mutex<T> 的 API*

与许多类型一样，我们使用关联函数 new 创建一个 Mutex<T> ①。要访问互斥锁内部的数据，我们使用 lock 方法来获取锁 ②。此调用将阻塞当前线程，直到轮到我们拥有锁之前，它都无法执行任何工作。

如果持有锁的另一个线程发生了 panic，对 lock 的调用将失败。在这种情况下，没有人能够获取锁，因此我们选择使用 unwrap，如果发生这种情况，该线程将发生 panic。

获取锁后，我们可以将返回值（在此例中名为 num）视为指向内部数据的可变引用 ③。类型系统确保我们在使用 m 中的值之前获取锁：Mutex<i32> 不是 i32，因此我们必须获取锁才能使用 i32 值。我们不能忘记；否则类型系统不会允许我们访问内部的 i32。

如您所料，Mutex<T> 是一个智能指针。更准确地说，对 lock 的调用返回一个名为 MutexGuard 的智能指针。这个智能指针实现了 Deref 来指向我们的内部数据；该智能指针还具有 Drop 实现，当 MutexGuard 超出作用域时会自动释放锁，这发生在内部作用域的末尾 ④。因此，我们不会冒忘记释放锁并阻止其他线程使用互斥锁的风险，因为锁释放是自动发生的。

释放锁后，我们可以打印互斥锁的值，并看到我们已经能够将内部的 i32 更改为 6 ⑤。

## 在多个线程之间共享 Mutex<T>

现在，让我们尝试使用 Mutex<T> 在多个线程之间共享一个值。我们将启动 10 个线程，每个线程将计数器值加 1，使计数器从 0 变为 10。请注意，接下来的几个示例会有编译器错误，我们将利用这些错误来了解更多关于 Mutex<T> 的知识，以及 Rust 如何帮助我们正确实现它。清单 16-13 是我们的起始示例。

```rust
src/main.rs
use std::sync::Mutex;
use std::thread;

fn main() {
    ① let mut counter = Mutex::new(0);
    let mut handles = vec![];

    for _ in 0..10 {
        ② let handle = thread::spawn(move || {
            ③ let mut num = counter.lock().unwrap();

            ④ *num += 1;
            ⑤ handles.push(handle);
        });
    }

    for handle in handles {
        ⑥ handle.join().unwrap();
    }
}
```

