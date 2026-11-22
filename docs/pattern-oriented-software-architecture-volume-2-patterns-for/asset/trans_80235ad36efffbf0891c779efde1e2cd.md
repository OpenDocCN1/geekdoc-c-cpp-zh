

为尽量减少优先级反转[SMFG00]，有必要根据 follower 线程的优先级对其进行提升。

- 实现定义顺序。在使用操作系统同步器（如信号量或条件变量）实现句柄集时，这种顺序最为常见，这些同步器通常会按实现定义的顺序调度等待线程。该协议的优势在于它能高效地映射到原生操作系统同步器上。

我们的 OLTP 后端数据库服务器可以使用以下简单协议来提升 follower 线程，无论它们是由原生操作系统条件变量以何种顺序排队的：

```cpp
void LF_Thread_Pool::promote_new_leader () {
 // Use Scoped Locking idiom to acquire mutex
 // automatically in the constructor.
 Guard<Thread_Mutex> guard (mutex_);

 if (leader_thread_ != Thread::self ())
 throw /* ... only leader thread can promote... */;

 // Indicate that we are no longer the leader
 // and notify a <join> method to promote
 // the next follower.
 leader_thread_ = NO_CURRENT_LEADER;
 followers_condition_.notify ();

 // Release mutex automatically in destructor.
}
```

如实现活动 5.1（第 463 页）所示，promote_new_leader() 方法由 LF_Event_Handler 装饰器在将事件转发给处理该事件的具体事件处理程序之前调用。

- 6 实现事件处理程序。应用程序开发人员必须决定，当 Leader/Followers 模式实现中的处理线程调用具体事件处理程序的钩子方法时，应执行什么操作。Reactor 模式中的实现活动 5（第 179 页）描述了实现具体事件处理程序相关的各种问题。

## 示例解决

示例部分中描述的 OLTP 后端数据库服务器可以使用 Leader/Followers 模式来实现一个线程池，该线程池能高效地将来自套接字句柄的 I/O 事件分发到其事件处理程序。在此设计中，没有指定的网络 I/O 线程。相反，在数据库服务器初始化期间预先分配了一组线程：

```cpp
const int MAX_THREADS = /* ... */;

// Forward declaration.
void *worker_thread (void *);

int main () {
  LF_Thread_Pool thread_pool (Reactor::instance ());
  // Code to set up a passive-mode Acceptor omitted.
  for (int i = 0; i < MAX_THREADS - 1; ++i)
    Thread_Manager::instance ()->spawn
      (worker_thread, &thread_pool);

  // The main thread participates in the thread pool.
  thread_pool->join ();
};
```

这些线程不绑定到任何特定的套接字句柄。因此，该池中的所有线程通过调用 LF_Thread_Pool::join() 方法轮流扮演网络 I/O 线程的角色：

```cpp
void *worker_thread (void *arg)
{
  LF_Thread_Pool *thread_pool =
    static_cast <LF_Thread_Pool *> (arg);

  // Each worker thread participates in the thread pool.
  thread_pool->join ();
};
```

如实现活动 4（第 462 页）所示，join() 方法仅允许 leader 线程使用 Reactor 单例对连接到 OLTP 前端通信服务器的 Socket 共享句柄集执行 select()。如果在所有线程都忙时到达请求，它们将排队在套接字句柄中，直到池中的线程可用来执行请求。

当请求事件到达时，leader 线程会暂时从 select() 的句柄集中移除该套接字句柄，提升一个 follower 线程成为新的 leader，并继续作为处理线程处理该请求事件。随后，该处理线程将请求读入位于运行时堆栈中的缓冲区，或使用线程特定存储模式（第 475 页）分配的缓冲区。10 所有 OLTP 活动都在处理线程中进行。因此，在处理完成之前，不需要进一步的上下文切换、同步或数据移动。当处理完一个请求后，处理线程会回到扮演 follower 的角色，并在线程池的同步器上等待。此外，它正在处理的套接字句柄会在 Reactor 单例的句柄集中重新激活，以便 select() 可以等待该句柄以及句柄集中其他 Socket 上的 I/O 事件发生。

## 变体

### 绑定句柄/线程关联

本模式的前面部分描述了非绑定句柄/线程关联，其中线程和句柄之间没有固定关联。因此，任何线程都可以处理句柄集中任何句柄上发生的任何事件。当一组工作线程轮流对共享句柄集进行多路分发时，通常使用非绑定关联。

Leader/Followers 模式的一个变体使用绑定句柄/线程关联。在此变体中，每个线程绑定到其自身的句柄，并使用该句柄处理特定事件。绑定关联通常用于应用程序的客户端，当一个线程在套接字句柄上等待其发送给服务器的双向请求的响应时。在这种情况下，客户端应用程序线程期望在发送原始请求的同一线程中处理该句柄上的响应事件。

因此，在绑定句柄/线程关联变体中，如果 leader 线程没有处理事件所需的上下文，线程池中的 leader 线程可能需要将事件移交给 follower 线程。leader 检测到新事件后，会检查与事件关联的句柄，以确定哪个线程负责处理它。如果 leader 线程发现自己负责该事件，它会提升一个 follower 线程成为新的 leader。相反，如果事件是为另一个线程准备的，leader 必须将事件移交给指定的 follower 线程。随后，该 follower 线程可以暂时禁用该句柄并处理事件。与此同时，当前 leader 线程继续等待句柄集上发生另一个事件。

下图说明了以下状态与处理状态之间的额外转换：

![](img/684ff3675353cc8b1d0fe86cb788627a_500_0.png)

leader/follower 线程池可以隐式维护，例如，使用信号量或条件变量等同步器，或者显式维护，使用容器和 Manager 模式 [Som97]。选择主要取决于 leader 线程是否必须显式通知特定的 follower 线程来执行事件移交。

关于绑定句柄/线程关联变体及其实现的详细讨论见 [SRPKB00]。

### *放宽序列化约束*

有些操作系统允许多个 leader 线程同时在句柄集上等待。例如，Win32 函数 `WaitForMultipleObjects()` [Sol98] 支持并发句柄集，允许一组线程并发地等待同一组句柄。因此，使用此函数设计的线程池可以利用多处理器硬件并发处理多个事件，而其他线程则等待事件。

可以应用 Leader/Followers 模式的两种变体，以允许多个 leader 线程同时处于活动状态：

- **每个多句柄集的 leader/followers。** 此变体将传统的 Leader/Followers 实现分别应用于多个句柄集。例如，每个线程被分配一个指定的句柄集。此变体在有多个句柄集可用的应用程序中特别有用。但是，此变体将线程限制为使用特定的句柄集。

- 多个 leader 和多个 follower。在此变体中，该模式被扩展以支持多个同时的 leader 线程，其中任何 leader 线程都可以在任何句柄集上等待。当一个线程重新加入线程池时，它会检查每个句柄集是否已经关联了一个 leader。如果存在没有 leader 的句柄集，重新加入的线程可以立即成为该句柄集的 leader。

### 混合线程关联

一些应用程序使用混合设计，同时实现绑定和非绑定句柄/线程关联。同样，应用程序中的某些句柄可能有专用线程来处理某些事件，而其他句柄可以由任何线程处理。因此，Leader/Followers 模式的一个变体使用其事件移交机制，根据事件活动发生的句柄来通知特定的线程子集。

- 例如，OLTP 前端通信服务器可能有多个线程使用 Leader/Followers 模式来等待来自客户端的新请求事件。同样，它也可能有线程等待对其在后端服务器上调用的请求的响应。事实上，线程在其生命周期中扮演两种角色，最初作为分发新传入请求的线程，然后向后端服务器发出请求以满足客户端应用程序要求，最后等待来自后端服务器的响应。

### 混合客户端/服务器

在复杂系统中，对等应用程序既扮演客户端角色又扮演服务器角色，通信基础设施在等待一个或多个响应的同时处理传入请求非常重要。否则，系统可能会死锁，因为一个客户端将其所有线程都用于阻塞等待响应。

在此变体中，线程和句柄的绑定会动态变化。例如，一个线程最初可能是非绑定的，但在处理传入请求时，应用程序发现它需要分布式系统中另一个对等体提供的服务。在这种情况下，非绑定线程在执行应用程序代码时分发一个新请求，实际上将其自身绑定到用于发送请求的句柄上。后来，当响应到达且线程完成原始请求时，它再次变为非绑定。

