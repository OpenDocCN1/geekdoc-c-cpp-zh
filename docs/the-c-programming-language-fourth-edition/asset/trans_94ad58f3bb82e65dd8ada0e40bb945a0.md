
## 《C++ 之旅》：并发与实用工具

## 第 5 章

共享数据与*互斥量*之间简单的对应关系是约定俗成的：程序员只需知道哪个*互斥量*应该对应哪些数据。显然，这容易出错，同样显然的是，我们试图通过各种语言手段使这种对应关系清晰起来。

例如：

```
class Record {
public:
	mutex rm;
	// ...
};
```

不需要天才也能猜到，对于一个名为 rec 的 *Record*，rec.rm 是一个*互斥量*，你应该在访问 rec 的其他数据之前获取它，尽管注释或更好的名字或许能帮助读者。

需要同时访问多个资源来执行某个操作并不罕见。

这可能导致死锁。例如，如果 *thread1* 获取了 *mutex1*，然后试图获取 *mutex2*，而 *thread2* 获取了 *mutex2*，然后试图获取 *mutex1*，那么两个任务都无法继续推进。标准库提供了一种同时获取多个锁的操作来提供帮助：

```
void f()
{
// ...
unique_lock<mutex> lck1 {m1,defer_lock};
// defer_lock: don't try to acquire the mutex
unique_lock<mutex> lck2 {m2,defer_lock};
unique_lock<mutex> lck3 {m3,defer_lock};
// ...
lock(lck1,lck2,lck3); // acquire all three locks
// ... manipulate shared data ...
} // implicitly release all mutexes
```

这个 lock() 只有在获取了它的所有互斥量参数之后才会继续，并且永远不会在持有互斥量时阻塞（“进入睡眠”）。各个 unique_lock 的析构函数确保在线程离开作用域时释放互斥量。

通过共享数据进行通信是相当底层的。特别地，程序员必须设计一些方法，以了解各个任务已经做了什么、还没有做了什么。在这方面，使用共享数据不如调用和返回的概念。另一方面，有些人确信共享一定比复制参数和返回值更高效。当涉及大量数据时，确实可能如此，但加锁和解锁是相对昂贵的操作。另一方面，现代机器非常擅长复制数据，尤其是紧凑数据，例如 vector 元素。所以，不要不假思索地因为“效率”而选择共享数据进行通信，最好也不要未经测量就做出选择。

### 5.3.4.1 等待事件

有时，线程需要等待某种外部事件，例如另一个线程完成任务或经过了一定时间。最简单的“事件”就是时间流逝。

考虑：

```
using namespace std::chrono;
// see §35.2
auto t0 = high_resolution_clock::now();
this_thread::sleep_for(milliseconds{20});
auto t1 = high_resolution_clock::now();
cout << duration_cast<nanoseconds>(t1-t0).count() << " nanoseconds passed\n";
```

注意，我甚至不必启动线程；默认情况下，this_thread 指的是唯一的一个线程（§42.2.6）。

我使用 duration_cast 将时钟单位调整为我想要的纳秒。在尝试比这更复杂的时间操作之前，请参阅 §5.4.1 和 §35.2。时间设施位于

```
<chrono>
```

使用外部事件进行通信的基本支持由 `<condition_variable>` 中的 condition_variable 提供（§42.3.4）。condition_variable 是一种允许一个线程等待另一个线程的机制。特别地，它允许一个线程等待某个条件（通常称为事件）作为其他线程工作的结果而发生。

考虑两个**线程**通过**队列**传递消息进行通信的经典示例。为简单起见，我将**队列**以及避免该**队列**上竞态条件的机制声明为生产者与消费者全局可见：

```
class Message {
// object to be communicated
// ...
};
queue<Message> mqueue; // the queue of messages
condition_variable mcond;
// the variable communicating events
mutex mmutex; // the locking mechanism
```

queue、condition_variable 和 mutex 类型由标准库提供。

consumer() 读取并处理 Message：

```
void consumer()
{
while(true) {
unique_lock<mutex> lck{mmutex};
// acquire mmutex
while (mcond.wait(lck)) /* do nothing */; // release lck and wait;
// re-acquire lck upon wakeup
auto m = mqueue.front();
// get the message
mqueue.pop();
lck.unlock(); // release lck
// ... process m ...
}
}
```

这里，我显式地用一个互斥量上的 unique_lock 保护对队列和 condition_variable 的操作。在 condition_variable 上等待会释放其锁参数，直到等待结束（以便队列非空），然后重新获取它。

相应的生产者如下所示：

```
void producer()
{
while(true) {
Message m;
// ... fill the message ...
unique_lock<mutex> lck {mmutex};
// protect operations
mqueue.push(m);
mcond.notify_one(); // notify
}
// release lock (at end of scope)
}
```

使用 condition_variable 可以支持许多优雅而高效的共享形式，但可能相当棘手（§42.3.4）。

### 5.3.5 任务通信

标准库提供了几个设施，使程序员能够在任务（可能并发完成的工作）的概念层面进行操作，而不是直接在线程和锁的较低层面进行操作：

- [1] future 和 promise，用于从在单独线程上生成的任务返回一个值
- [2] packaged_task，用于帮助启动任务并连接返回结果的机制
- [3] async()，用于以非常类似于调用函数的方式启动任务。

这些设施位于 `<future>` 中。

### 5.3.5.1 future 与 promise

关于 **future** 和 **promise** 的重要一点是，它们能够在两个任务之间传递值，而无需显式使用锁；“系统”高效地实现这种传递。基本思想很简单：当一个任务想要向另一个任务传递值时，它把值放入一个 **promise**。实现会以某种方式让该值出现在相应的 **future** 中，然后可以从中读取（通常由任务的启动者读取）。我们可以用图形表示这一点：

```
task1:
task2:
set_value()
get()
future
promise
set_exception()
value
```

如果我们有一个名为 fx 的 **future<X>**，我们可以从它 **get()** 一个类型为 X 的值：**X v = fx.get(); // 如有必要，等待值被计算出来** 如果值还没有出现，我们的线程会被阻塞，直到它到达。如果无法计算出该值，**get()** 可能会抛出异常（来自系统，或从我们试图 **get()** 该值的任务传递而来）。

**promise** 的主要目的是提供简单的“put”操作（称为 set_value() 和 set_exception()），以匹配 future 的 get()。名称“future”和“promise”是历史遗留的；请不要责怪我。它们又是一个丰富的双关语来源。

如果你有一个 promise，并且需要将类型为 X 的结果发送给一个 future，你可以做两件事之一：传递一个值或传递一个异常。例如：

```
void f(promise<X>& px) // a task: place the result in px
{
// ...
try {
X res;
// ... compute a value for res ...
px.set_value(res);
} catch (...) {
// oops: couldn’t compute res
// pass the exception to the future’s thread:
px.set_exception(current_exception());
}
}
```

current_exception() 指的是捕获到的异常（§30.4.1.2）。

要处理通过 **future** 传递的异常，**get()** 的调用者必须准备好在某个地方捕获它。例如：

```
void g(future<X>& fx)
// a task: get the result from fx
{
// ...
try {
X v = fx.get(); // if necessary, wait for the value to get computed
// ... use v ...
} catch (...) {
// oops: someone couldn't compute v
// ... handle error ...
}
}
```

### 5.3.5.2 packaged_task

我们如何将 **future** 放入需要结果的任务中，并将相应的 **promise** 放入应该产生该结果的线程中？提供 **packaged_task** 类型是为了简化设置与 **futures** 和 **promises** 相连、将在 **threads** 上运行的任务。一个 **packaged_task** 提供包装代码，将任务的返回值或异常放入一个 **promise**（如以下代码所示
