

## 42.3.4 条件变量

条件变量用于管理**线程**之间的通信。一个**线程**可以在**condition_variable**上等待（阻塞），直到发生某个事件，例如达到特定时间或另一个**线程**完成。

| condition_variable (§iso.30.5) | lck 必须是 unique_lock<mutex> |
|---|---|
| condition_variable cv {}; | 默认构造函数：如果无法获取某些系统资源，则抛出 system_error |
| cv.~condition_variable() | 析构函数：不允许有线程在等待且未被通知 |
| cv.notify_one() | 解除阻塞一个等待的线程（如果有的话）；noexcept |
| cv.notify_all() | 解除阻塞所有等待的线程；noexcept |
| cv.wait(lck) | lck 必须由调用线程拥有；原子地调用 lck.unlock() 并阻塞；如果被通知或出现“虚假唤醒”，则解除阻塞；解除阻塞时调用 lck.lock() |
| cv.wait(lck,pred) | lck 必须由调用线程拥有；while (pred()) wait(lck); |
| x=cv.wait_until(lck,tp) | lck 必须由调用线程拥有；原子地调用 lck.unlock() 并阻塞；如果被通知或在 tp 处超时，则解除阻塞；解除阻塞时调用 lck.lock()；如果超时，x 为 timeout；否则 x==no_timeout |
| while (pred()) if (wait_until(lck,tp)==cv_status::timeout); b=pred() | |
| b=cv.wait_until(lck,tp,pred) | b=cv.wait_until(lck,steady_clock::now()+d,move(pred)) |
| x=cv.wait_for(lck,d) | x=cv.wait_until(lck,steady_clock::now()+d) |
| b=cv.wait_for(lck,d,pred) | b=cv.wait_until(lck,steady_clock::now()+d,move(pred)) |
| native_handle_type | 参见 §iso.30.2.3 |
| nh=cv.native_handle() | nh 是 cv 的系统句柄 |

condition_variable 可能（也可能不）依赖系统资源，因此构造函数可能因缺乏此类资源而失败。然而，与 mutex 类似，condition_variable 不能被复制或移动，因此最好将 condition_variable 视为一种资源本身，而不是句柄。

当 condition_variable 被销毁时，所有等待的线程（如果有）必须被通知（即，被告知唤醒），否则它们可能会永远等待。

wait_until() 和 wait_for() 返回的状态定义为：

```
enum cv_status { no_timeout, timeout };
```

condition_variable 的 unique_lock 被 wait 函数使用，以防止由于对 unique_lock 的等待线程列表的竞争而导致唤醒丢失。

“普通”的 wait(lck) 是一个低级操作，应格外小心使用，通常用于某些高级抽象的实现中。它可能会“虚假唤醒”。也就是说，即使没有其他线程通知它，系统也可能决定恢复 wait() 的线程！

显然，允许虚假唤醒简化了某些系统上 condition_variables 的实现。始终在循环中使用“普通”的 wait()。例如：

```
while (queue.empty()) wait(queue.lck);
```

使用此循环的另一个原因是，在调用无条件 wait() 的线程有机会运行之前，某个线程可能已经“悄悄”使条件（这里是 queue.empty()）失效。这样的循环基本上就是带条件的 wait 的实现，因此应优先使用它们，而不是无条件的 wait()。

线程可以等待一段时间：

```
void simple_timer(int delay)
{
    condition_variable timer;
    mutex mtx;                    // mutex protecting timer
    auto t0 = steady_clock::now();
    unique_lock<mutex> lck(mtx);  // acquire mtx
    timer.wait_for(lck,milliseconds(delay));  // release and reacquire mtx
    auto t1 = steady_clock::now();
    cout << "milliseconds passed\n";
} // implicitly release mtx
```

这基本上展示了 this_thread::wait_for() 的实现。mutex 保护 wait_for() 免受数据竞争。wait_for() 在进入睡眠时释放其 mutex，并在其线程被解除阻塞时重新获取它。最后，lck（隐式地）在其作用域结束时释放 mutex。

condition_variable 的另一个简单用途是控制生产者到消费者的消息流：

```
template<typename T>
class Sync_queue {
public:
    void put(const T& val);
    void put(T&& val);
    void get(T& val);
private:
    mutex mtx;
    condition_variable cond;
    list<T> q;
};
```

其理念是 put() 和 get() 不会互相干扰。执行 get() 的线程会休眠，除非队列中有可供获取的值。

```
template<typename T>
void Sync_queue::put(const T& val)
{
    lock_guard<mutex> lck(mtx);
    q.push_back(val);
    cond.notify_one();
}
```

也就是说，生产者的 put() 获取队列的 mutex，在队列末尾添加一个值，调用 notify_one() 来唤醒可能被阻塞的消费者，并隐式释放 mutex。我提供了一个 put() 的右值版本，以便我们可以传输具有移动但没有复制操作的类型的对象，例如 unique_ptr (§5.2.1, §34.3.1) 和 packaged_task (§42.4.3)。

我使用 notify_one() 而不是 notify_all()，因为我只添加了一个元素，并且希望保持简单。多个消费者的可能性以及消费者落后于生产者的可能性可能会让我重新考虑。

get() 稍微复杂一些，因为它只有在 mutex 阻止访问或队列为空时才应该阻塞其线程：

```
template<typename T>
void Sync_queue::get(T& val)
{
    unique_lock<mutex> lck(mtx);
    cond.wait(lck, [this]{ return !q.empty(); });
    val=q.front();
    q.pop_front();
}
```

get() 的调用者将保持阻塞，直到 Sync_queue 非空。

我使用 unique_lock 而不是普通的 lock_guard，因为 lock_guard 针对简单性进行了优化，并不提供解锁和重新锁定 mutex 所需的操作。

我使用 this 以使 lambda 能够访问 Sync_queue 对象 (§11.4.3.3)。

我通过引用参数而不是返回值来从 get() 返回值，以确保具有可能抛出异常的复制构造函数的元素类型不会引起麻烦。这是常规技术（例如，STL 栈适配器提供 pop()，容器提供 front()）。编写直接返回值的通用 get() 是可能的，但出乎意料地棘手。有关示例，请参见 future<>::get() (§42.4.4)。

一个简单的生产者-消费者对可以非常简单：

```
Sync_queue<Message> mq;

void producer()
{
    while (true) {
        Message m;
        // ... fill m ...
        mq.put(m);
    }
}

void consumer()
{
    while (true) {
        Message m;
        mq.get(m);
        // ... use m ...
    }
}

thread t1 (producer);
thread t2 (consumer);
```

使用 condition_variable 使消费者免于显式处理没有工作可做的情况。如果我们只是使用 mutex 来控制对 Sync_queue 的访问，消费者将不得不反复唤醒，在队列中查找工作，并在发现队列为空时决定该做什么。

我将值复制到用于保存队列元素的列表中，并从该列表复制出值。元素类型的复制可能会抛出异常，但如果发生这种情况，Sync_queue 将保持不变，而 put() 或 get() 只是失败。

Sync_queue 本身不是共享数据结构，因此我们不为它使用单独的 mutex；只有 put() 和 get()（更新队列的头和尾，它们可能是同一个元素）需要受到数据竞争的保护。

对于某些应用程序，简单的 Sync_queue 有一个致命缺陷：如果生产者停止添加值，消费者会永远等待吗？如果消费者有其他事情要做，无法长时间等待怎么办？通常有答案，但一种常见的技术是为 get() 添加超时，即指定最大等待时间：

```
void consumer()
{
    while (true) {
        Message m;
        mq.get(m,milliseconds(200));
        // ... use m ...
    }
}
```

为了使其工作，我们需要向 Sync_queue 添加第二个 get()：

```
template<typename T>
void Sync_queue::get(T& val, steady_clock::duration d)
{
    unique_lock<mutex> lck(mtx);
    bool not_empty = cond.wait_for(lck,d,[this]{ return q.empty(); });
    if (!not_empty) {
        val=q.front();
        q.pop_front();
    }
    else
        throw system_error("Sync_queue: get() timeout");
}
```

使用超时时，我们需要考虑等待后该做什么：我们是获取了数据，还是只是超时了？实际上，我们并不真正关心超时，而只关心谓词（由 lambda 表达）是真还是假，因此 wait_for() 返回的就是这个。我选择通过抛出异常来报告带超时的 get() 失败。如果我认为超时是一种常见的“非异常”事件，我本会返回一个 bool 而不是这样。

