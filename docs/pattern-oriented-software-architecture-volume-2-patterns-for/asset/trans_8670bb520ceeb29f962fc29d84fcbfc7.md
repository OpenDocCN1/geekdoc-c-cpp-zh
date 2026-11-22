
监视器条件。在独立线程中运行的多个同步方法可以通过相互等待和通知与其监视器对象关联的监视器条件，来协作安排其执行顺序。同步方法使用其监视器锁结合其监视器条件来确定其应暂停或恢复处理的情形。

| 类 | 协作者 | 类 | 协作者 |
| :--- | :--- | :--- | :--- |
| 监视器锁 | | 监视器条件 | 监视器锁 |
| 职责 确保在任何给定时间点，监视器对象中只有一个同步方法可以执行 | | 职责 允许同步方法确定其应暂停或恢复处理的情形 | |

在网关应用中，POSIX 互斥量 [IEEE96] 可用于实现消息队列的监视器锁。一对 POSIX 条件变量可用于实现消息队列的非空和非满监视器条件：

- 当消费者处理程序线程尝试从空消息队列中出队一条路由消息时，队列的 get() 方法必须原子地释放监视器锁并在非空监视器条件上挂起自身。它将保持挂起状态，直到队列不再为空，这发生在供应商处理程序线程向队列中插入一条消息时。

- 当供应商处理程序线程尝试将消息入队到已满队列时，队列的 put() 方法必须原子地释放监视器锁并在非满监视器条件上挂起自身。它将保持挂起状态，直到队列不再已满，这发生在消费者处理程序从消息队列中移除一条消息时。

请注意，非空和非满监视器条件共享同一个监视器锁。

监视器对象模式的结构在以下类图中说明：

![](img/684ff3675353cc8b1d0fe86cb788627a_436_0.png)

## 动态

监视器对象模式中参与者之间的协作分为四个阶段：

- 同步方法调用与序列化。当客户端线程 T1 在监视器对象上调用同步方法时，该方法必须首先获取对象的监视器锁。只要线程 T2 中的另一个同步方法正在监视器对象内执行，就无法获取监视器锁。在这种情况下，客户端线程 T1 将阻塞，直到同步方法获取锁。一旦 T1 调用的同步方法执行完毕，监视器锁即被释放，以便其他线程调用的其他同步方法可以访问监视器对象。

- 同步方法线程挂起。如果同步方法必须阻塞或无法以其他方式立即取得进展，它可以在其监视器条件之一上等待。这会导致它暂时“离开”监视器对象 [Hoare74]。监视器对象实现负责确保在切换到另一个线程之前处于稳定状态。当同步方法离开监视器对象时，客户端线程在该监视器条件上被挂起，监视器锁由操作系统的线程调度器原子地释放。现在，另一个线程中的另一个同步方法可以在监视器对象内执行。

- 监视器条件通知。同步方法可以通知一个监视器条件。此操作会唤醒先前在该监视器条件上挂起自身的同步方法的线程。同步方法还可以通知先前在监视器条件上挂起其线程的所有其他同步方法。在这种情况下，所有线程都会被唤醒，并且一次只有一个线程可以获取监视器锁并在监视器对象内运行。

- 同步方法线程恢复。一旦挂起的同步方法线程被通知，其执行可以在等待监视器条件的点处恢复。操作系统线程调度器隐式执行此恢复。在通知的线程“重新进入”监视器对象并在同步方法中恢复执行之前，监视器锁会被原子地重新获取。

![](img/684ff3675353cc8b1d0fe86cb788627a_437_0.png)

## 实现

四项活动说明了如何实现监视器对象模式。

- 1 定义监视器对象的接口方法。监视器对象的接口向客户端导出一组方法。接口方法通常是同步的，即同一时间只有一个方法可以由特定监视器对象内的线程执行。

在我们的网关示例中，每个消费者处理程序包含一个消息队列和一个 TCP 连接。消息队列可以实现为监视器对象，用于缓冲其从供应商处理程序线程接收的消息。这种缓冲有助于防止整个网关进程在消费者处理程序线程遇到与其远程消费者的 TCP 连接上的流量控制时阻塞。以下 C++ 类定义了我们消息队列监视器对象的接口：

```
class Message_Queue {
public:
  enum { MAX_MESSAGES = /* ... */ };
  // The constructor defines the maximum number
  // of messages in the queue. This determines
  // when the queue is 'full.'
  Message_Queue (size_t max_messages = MAX_MESSAGES);
  // Put the <Message> at the tail of the queue.
  // If the queue is full, block until the queue
  // is not full.
  /* synchronized */ void put (const Message &msg);
  // Get the <Message> from the head of the queue
  // and remove it. If the queue is empty,
  // block until the queue is not empty.
  /* synchronized */ Message get ();
  // True if the queue is empty, else false.
  /* synchronized */ bool empty () const;
  // True if the queue is full, else false.
  /* synchronized */ bool full () const;
private:
  // ... described later ...
};
```

Message_Queue 监视器对象接口导出四个同步方法。empty() 和 full() 方法是谓词，客户端可以使用它们来区分三个内部队列状态：空、满、以及既非空也非满。put() 和 get() 方法分别将消息入队和出队，如果队列已满或为空，则会阻塞。

- 2 定义监视器对象的实现方法。监视器对象通常包含内部实现方法，同步接口方法使用这些方法来执行对象的功能。这种设计有助于将监视器对象的核心功能与其同步和调度逻辑解耦。它还有助于避免对象内死锁和不必要的锁定开销。

基于线程安全接口模式 (345) 的两个约定可用于构建监视器对象中接口方法与实现方法之间的关注点分离：

  - 接口方法仅获取和释放监视器锁，并等待或通知某些监视器条件。否则，它们将控制权转发给执行监视器对象功能的实现方法。

  - 实现方法仅在被接口方法调用时执行工作。它们不获取和释放监视器锁，也不显式等待或通知监视器条件。

同样，根据线程安全接口模式，实现方法不应调用类接口中定义的任何同步方法。此限制有助于避免对象内方法死锁或不必要的同步开销。

在我们的网关中，Message_Queue 类定义了四个实现方法：put_i()、get_i()、empty_i() 和 full_i()：

```
class Message_Queue {
public:
// ... See above ...
private:
// Put the <Message> at the tail of the queue, and
// get the <Message> at its head, respectively.
void put_i (const Message &msg);
Message get_i ();
// True if the queue is empty, else false.
bool empty_i () const;
// True if the queue is full, else false.
bool full_i () const;
};
```
