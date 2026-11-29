
```cpp
cout << e.what() << "\n";
cout << e.code() << "\n";
}
```

我得到了输出

设备或资源忙

通用：16

这看起来是使用 lock_guard 或 unique_lock（§42.3.1.4）的一个有力论据。

## 42.3.1.3 节 timed_mutex 和 recursive_timed_mutex

简单的 mtx.lock() 是无条件的。如果我们不想阻塞，可以使用 mtx.try_lock()，但当我们未能获取 mtx 时，我们通常希望等待一段时间再重试。timed_mutex 和 recursive_timed_mutex 提供了对此的支持：

### timed_mutex (§iso.30.4.1.3.1)

| 声明 / 操作 | 描述 |
|---|---|
| `timed_mutex m {};` | 默认构造函数；m 未被拥有；constexpr；noexcept |
| `m.~timed_mutex()` | 析构函数：如果 m 被拥有，行为未定义 |
| `m.lock()` | 获取 m；阻塞直到获取所有权 |
| `m.try_lock()` | 尝试获取 m；获取是否成功？ |
| `m.try_lock_for(d)` | 在最大时长 d 内尝试获取 m；获取是否成功？ |
| `m.try_lock_until(tp)` | 尝试获取 m，最迟到时间戳 tp；获取是否成功？ |
| `m.unlock()` | 释放 m |
| `native_handle_type` | 实现定义的系统互斥量类型 |
| `nh = m.native_handle()` | nh 是互斥量的系统句柄 |

recursive_timed_mutex 的接口与 timed_mutex 的接口完全相同（就像 recursive_mutex 的接口与 mutex 的接口完全相同一样）。

对于 this_thread，我们可以使用 sleep_until(tp) 睡眠至指定时间点，或使用 sleep_for(d) 睡眠指定时长（§42.2.6）。更一般地说，对于 timed_mutex m，我们可以使用 m.try_lock_until(tp) 或 m.try_lock_for(d)。如果 tp 早于当前时间点，或者 d 小于或等于零，该操作等同于普通的

```cpp
try_lock().
```

作为一个例子，考虑使用新图像更新输出缓冲区（例如，在视频游戏或可视化中）：

```cpp
extern timed_mutex imtx;
extern Image buf;
```

```cpp
void next()
{
    while (true) {
        Image next_image;
        // ... 计算 ...
        if (imtx.try_lock_for(milliseconds{100})) {
            buf = next_image;
            imtx.unlock();
        }
    }
}
```

这里的假设是，如果图像无法在合理时间内（此处为 100 毫秒）更新，用户更希望看到更新的版本。此外，假设在一系列更新图像中错过一帧很少会被注意到，因此不需要更复杂的解决方案。

## 42.3.1.4 节 lock_guard 和 unique_lock

锁是一种资源，所以我们不能忘记释放它。也就是说，每个 m.lock() 操作必须与一个 m.unlock() 操作相匹配。通常存在出错的机会；例如：

```cpp
void use(mutex& mtx, Vector<string>& vs, int i)
{
    mtx.lock();
    if (i < 0) return;
    string s = vs[i];
    // ...
    mtx.unlock();
}
```

mtx.unlock() 在那里，但如果 i < 0 或者 i 超出 vs 的范围且 vs 进行了范围检查，执行该操作的线程将永远不会到达 mtx.unlock()，mtx 可能会永远保持锁定状态。

标准库提供了两个 RAII 类，lock_guard 和 unique_lock，来处理此类问题。

“普通”的 lock_guard 是最简单、最小且最快的守卫。作为增加功能的交换，unique_lock 承担了一小部分成本，这是否重要取决于给定的应用程序和给定的机器。

### lock_guard<M> (§iso.30.4.2)

m 是一个可锁定对象

| 声明 / 操作 | 描述 |
|---|---|
| `lock_guard lck {m};` | lck 获取 m；explicit |
| `lock_guard lck {m, adopt_lock_t};` | lck 持有 m；假设当前线程已经获取了 m；noexcept |
| `lck.~lock_guard()` | 析构函数：对持有的互斥量调用 unlock() |

例如：

```cpp
void use(mutex& mtx, vector<string>& vs, int i)
{
    lock_guard<mutex> g {mtx};
    if (i < 0) return;
    string s = vs[i];
    // ...
}
```

lock_guard 的析构函数会对其参数执行必要的 unlock()。

通常，我们只应在最短时间内持有锁，因此 lock_guard 不应该成为在大作用域结束时仍持有锁的借口，如果我们只需要作用域的一小部分就足够使用锁的话。显然，检查 i 不需要加锁，所以我们可以在获取锁之前执行此操作：

```cpp
void use(mutex& mtx, vector<string>& vs, int i)
{
    if (i < 0) return;
    lock_guard<mutex> g {mtx};
    string s = vs[i];
    // ...
}
```

此外，假设我们只需要在读取 v[i] 时使用锁。那么，我们可以将 lock_guard 放在一个小作用域中：

```cpp
void use(mutex& mtx, vector<string>& vs, int i)
{
    if (i < 0) return;
    string s;
    {
        lock_guard<mutex> g {mtx};
        s = vs[i];
    }
    // ...
}
```

这种对代码的复杂化值得吗？在不查看“隐藏在 ... 中的代码”的情况下，我们无法判断，但我们绝对不应该因为不愿意考虑需要加锁的地方而使用 lock_guard。缩小临界区的大小通常是一件有益的事情。

如果没有其他原因，它强迫我们思考锁具体在哪里需要以及为什么。

所以，lock_guard（以及 unique_lock）是一个资源句柄（“守卫”），用于你可以锁定以获取所有权并解锁以释放的对象。

lock_guard

可锁定对象

这样的对象称为可锁定对象。明显的可锁定对象是标准库的互斥量类型，但用户可以定义自己的。

lock_guard 是一个非常简单、没有有趣操作的类。它所做的只是对互斥量进行 RAII。为了获得一个提供 RAII 和对包含的互斥量进行操作的物体，我们使用 unique_lock：

### unique_lock<M> (§iso.30.4.2)

m 是一个可锁定对象

| 声明 / 操作 | 描述 / 对应操作 |
|---|---|
| `unique_lock lck {};` | 默认构造函数：lck 不持有任何互斥量；noexcept |
| `unique_lock lck {m};` | lck 获取 m；explicit |
| `unique_lock lck {m, defer_lock_t};` | lck 持有 m 但不获取它 |
| `unique_lock lck {m, try_to_lock_t};` | lck 持有 m 并执行 m.try_lock()；如果尝试成功，lck 拥有 m；否则不拥有 |
| `unique_lock lck {m, adopt_lock_t};` | lck 持有 m；假设当前线程已经获取了 m |
| `unique_lock lck {m, tp};` | lck 持有 m 并调用 m.try_lock_until(tp)；如果尝试成功，lck 拥有 m；否则不拥有 |
| `unique_lock lck {m, d};` | lck 持有 m 并调用 m.try_lock_for(d)；如果尝试成功，lck 拥有 m；否则不拥有 |
| `unique_lock lck {lck2};` | 移动构造函数：lck 持有 lck2 持有的互斥量（如果有）；lck2 不持有任何互斥量 |
| `lck.~unique_lock()` | 析构函数：对持有的互斥量（如果有）调用 unlock() |
| `lck = move(lck2)` | 移动赋值：lck 持有 lck2 持有的互斥量（如果有）；lck2 不持有任何互斥量 |
| `lck.lock()` | m.lock() |
| `lck.try_lock()` | m.try_lock()；获取是否成功？ |
| `lck.try_lock_for(d)` | m.try_lock_for(d)；获取是否成功？ |
| `lck.try_lock_until(tp)` | m.try_lock_until(tp)；获取是否成功？ |
| `lck.unlock()` | m.unlock() |
| `lck.swap(lck2)` | 交换 lck 和 lck2 的可锁定对象；noexcept |
| `pm = lck.release()` | lck 不再拥有 *pm；noexcept |
| `lck.owns_lock()` | lck 是否拥有可锁定对象？noexcept |
| `bool b {lck};` | 转换为 bool；b == lck.owns_lock()；explicit；noexcept |
| `pm = lck.mutex()` | *pm 是拥有的可锁定对象（如果有）；否则 pm = nullptr；noexcept |
| `swap(lck, lck2)` | lck.swap(lck2)；noexcept |

显然，定时操作仅在被包含的互斥量是 timed_mutex 或 recursive_timed_mutex 时才允许。

例如：

```cpp
mutex mtx;
timed_mutex mtx2;

void use()
{
    unique_lock<defer_lock_t, mutex> lck {mtx};
    unique_lock<defer_lock_t, timed_mutex> lck2 {mtx2};

    lck.try_lock_for(milliseconds{2}); // 错误：mutex 没有成员 try_lock_for()
    lck2.try_lock_for(milliseconds{2}); // 正常

    lck2.try_lock_until(steady_clock::now() + milliseconds{2});
    // ...
}
```

如果你将 duration 或 time_point 作为 unique_lock 的第二个参数传入，构造函数将执行相应的 try 操作。owns_lock() 操作允许我们检查这种获取是否成功。例如：
