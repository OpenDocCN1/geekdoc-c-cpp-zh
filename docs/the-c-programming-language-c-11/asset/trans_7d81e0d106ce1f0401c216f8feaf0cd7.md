

```cpp
cout_mutex.lock();
cout << "From thread " << name << ": " << a1 << a2 << a3;
cout_mutex.unlock();
}
```

如果所有线程都使用 write()，我们应该能得到来自不同线程的输出并被正确分隔。问题是每个线程都必须按预期使用互斥量。互斥量与其资源之间的对应关系是隐式的。在 cout_mutex 示例中，直接使用 cout（绕过 cout_mutex）的线程可能会损坏输出。标准保证 cout 变量受到损坏保护，但没有保护防止来自不同线程的输出交错。

请注意，我仅为需要加锁的那条语句锁定了互斥量。为了尽量减少竞争和线程阻塞的可能性，我们尽量缩短持有锁的时间，仅在必要时才加锁。由锁保护的一段代码称为临界区。为了保持代码运行快速且避免与锁相关的问题，我们尽量缩小临界区的大小。

标准库互斥量提供独占所有权语义。也就是说，同一时间由单个线程独占访问资源。还有其他类型的互斥量。例如，多读单写互斥量很流行，但标准库目前（尚未）提供一种。如果你需要不同类型的互斥量，请使用特定系统提供的互斥量或自行编写。

## 42.3.1.1 mutex 和 recursive_mutex

类 mutex 提供一组简单的操作：

| 操作 | 描述 |
| --- | --- |
| mutex (§iso.30.4.1.2.1) | |
| mutex m {}; | 默认构造函数：m 未被任何线程拥有；constexpr；noexcept |
| m.lock() | 获取 m；阻塞直到获得所有权 |
| m.try_lock() | 尝试获取 m；获取是否成功？ |
| m.unlock() | 释放 m |
| native_handle_type | 实现定义的系统互斥量类型 |
| nh.native_handle() | nh 是互斥量 m 的系统句柄 |

互斥量不能被复制或移动。应将互斥量视为一种资源，而非资源的句柄。事实上，互斥量通常被实现为指向系统资源的句柄，但由于该系统资源不能被共享、泄漏、复制或移动，因此将它们视为分离的实体通常是一种多余的复杂化。

互斥量的基本用法非常简单。例如：

```cpp
void hello()
{
  cout_mutex.lock();
  cout << "Hello, ";
  cout_mutex.unlock();
}
```

```cpp
void world()
{
    cout_mutex.lock();
    cout << "World!";
    cout_mutex.unlock();
}
```

```cpp
int main()
{
    thread t1 (hello);
    thread t2 (world);
    t1.join();
    t2.join();
}
```

鉴于此，我们将得到输出

Hello, World!

或

World! Hello,

我们不会得到损坏的 cout 或混乱的输出字符。

当我们有其他有用的工作可以做，而其他线程正在使用资源时，会使用 try_lock() 操作。例如，考虑一个工作生成器，它为其他任务组合工作请求并将其放入工作队列：

```cpp
extern mutex wqm;
extern list<Work> wq;
```

```cpp
void composer()
{
    list<Work> requests;
    while (true) {
        for (int i = 0; i != 10; ++i) {
            Work w;
            // ... compose work request ...
            requests.push_back(w);
        }
        if (wqm.try_lock()) {
            wq.splice(requests); // splice() requests into the list (§31.4.2)
            wqm.unlock();
        }
    }
}
```

当某个服务器线程正在检查 wq 时，composer() 只是生成更多工作，而不是等待。

使用锁时，我们必须警惕死锁。也就是说，我们不得等待一个永远不会被释放的锁。最简单的死锁形式只需要一个锁和一个线程。考虑线程安全输出操作的一个变体：

```cpp
template<typename Arg, typename... Args>
void write(Arg a, Args tail...)
{
    cout_mutex.lock();
    cout << a;
    write(tail...);
    cout_mutex.unlock();
}
```

现在，如果一个线程调用 write("Hello, ", "World!")，当它尝试对 tail 进行递归调用时，会与自身发生死锁。

递归和互相递归调用足够常见，以至于标准库提供了一个解决方案。recursive_mutex 与普通互斥量非常相似，区别在于单个线程可以多次获取它。例如：

```cpp
recursive_mutex cout_mutex; // changed to recursive_mutex to avoid deadlock

template<typename Arg, typename... Args>
void write(Arg a, Args... tail)
{
    cout_mutex.lock();
    cout << a;
    write(tail...);
    cout_mutex.unlock();
}
```

现在 write() 的递归调用由 cout_mutex 正确处理。

## 42.3.1.2 mutex 错误

操作互斥量可能会失败。如果发生这种情况，互斥量操作会抛出 system_error。一些可能的错误反映了底层系统的条件：

| 条件 | 描述 |
| --- | --- |
| 互斥量错误条件 (iso.30.4.1.2) | |
| resource_deadlock_would_occur | 会发生死锁 |
| resource_unavailable_try_again | 某些原生句柄不可用 |
| operation_not_permitted | 线程不允许执行该操作 |
| device_or_resource_busy | 某些原生句柄已被锁定 |
| invalid_argument | 构造函数原生句柄参数无效 |

例如：

```cpp
mutex mtx;
try {
    mtx.lock();
    mtx.lock(); // try to lock a second time
}
catch (system_error& e) {
    mtx.unlock();
    cout << e.what() << '\n';
    cout << e.code() << '\n';
}
```

我得到了输出

```
device or resource busy
generic: 16
```

这看起来是使用 lock_guard 或 unique_lock（§42.3.1.4）的一个好理由。

## 42.3.1.3 timed_mutex 和 recursive_timed_mutex

简单的 mtx.lock() 是无条件的。如果我们不想阻塞，可以使用 mtx.try_lock()，但当我们无法获取 mtx 时，通常希望在再次尝试前等待一段时间。timed_mutex 和 recursive_timed_mutex 提供了对此的支持：

| 操作 | 描述 |
| --- | --- |
| timed_mutex (§iso.30.4.1.3.1) | |
| `timed_mutex m {};` | 默认构造函数；m 未被拥有；constexpr；noexcept |
| `m.~timed_mutex();` | 析构函数：如果被拥有则行为未定义 |
| `m.lock()` | 获取 m；阻塞直到获得所有权 |
| `m.try_lock()` | 尝试获取 m；获取是否成功？ |
| `m.try_lock_for(d)` | 尝试在最长持续时间 d 内获取 m；获取是否成功？ |
| `m.try_lock_until(tp)` | 尝试在时间点 tp 之前获取 m；获取是否成功？ |
| `m.unlock()` | 释放 m |
| `native_handle_type` | 实现定义的系统互斥量类型 |
| `nh=m.native_handle()` | nh 是互斥量的系统句柄 |

recursive_timed_mutex 接口与 timed_mutex 接口相同（正如 recursive_mutex 接口与 mutex 接口相同）。

对于 this_thread，我们可以 sleep_until(tp) 一个 time_point 和 sleep_for(d) 一个持续时间（§42.2.6）。更一般地，对于 timed_mutex m，我们可以使用 m.try_lock_until(tp) 或 m.try_lock_for(d)。如果 tp 在当前时间点之前，或者 d 小于或等于零，则该操作等同于“普通” try_lock()。

例如，考虑使用新图像更新输出缓冲区（例如，在视频游戏或可视化中）：

```cpp
extern timed_mutex mtx;
extern Image buf;
```

```cpp
void next()
{
  while (true) {
    Image next_image;
    // ... compute ...
    if (mtx.try_lock(milliseconds(100))) {
      buf = next_image;
      mtx.unlock();
    }
  }
}
```

这里的假设是，如果图像无法以合理速度更新（这里为 100 毫秒），用户会更喜欢较新版本的图像。此外，假设在一系列更新的图像中丢失一帧很少被注意到，因此不需要更复杂的解决方案。

## 42.3.1.4 lock_guard 和 unique_lock

锁是一种资源，因此我们不得忘记释放它。也就是说，每个 m.lock() 操作都必须由一个 m.unlock() 操作匹配。常见的错误机会依然存在；例如：

```cpp
void use(mutex& mtx, Vector<string>& vs, int i)
{
  mtx.lock();
  if (i<0) return;
  string s = vs[i];
  // ...
  mtx.unlock();
}
```

mtx.unlock() 存在，但如果 i<0 或 i 超出 vs 的范围且 vs 进行范围检查，执行线程永远不会到达 mtx.unlock()，mtx 可能会被永久锁定。

标准库提供了两个 RAII 类，lock_guard 和 unique_lock，来处理此类问题。

“普通” lock_guard 是最简单、最小、最快的守护类。作为增加功能的交换，unique_lock 带来微小开销，这在给定机器上的给定应用中可能重要也可能不重要。

| 操作 | 描述 |
| --- | --- |
| lock_guard<Mb> (iso.30.4.2) m 是可锁定对象 | |
| lock_guard lck (m); | lck 获取 m；explicit |
| lock_guard lck (m,adopt_lock_t); | lck 持有 m；假设当前线程已获取 m；noexcept |
| ~lock_guard() | 析构函数：为持有的互斥量调用 unlock() |

例如：

