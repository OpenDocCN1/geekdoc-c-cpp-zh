

} catch (...) {
    cout << "Thread caught exception, returning exception..." << endl;
    err = current_exception();
}

以下 doWorkInThread() 函数在主线程中被调用。它的职责是创建一个新线程，并在其中开始执行前面的 threadFunc() 函数。一个类型为 exception_ptr 的对象的引用作为参数传递给 threadFunc()。一旦线程被创建，doWorkInThread() 函数就会使用 join() 方法等待线程结束，随后检查错误对象。由于 exception_ptr 是 NullablePointer 类型，你可以使用 if (error) 轻松检查它。如果它是非空值，异常会在当前线程中重新抛出，在本示例中当前线程即为主线程。通过在主线程中重新抛出异常，异常已从一个线程传递到另一个线程。

```
void doWorkInThread() throw(runtime_error)
{
    exception_ptr error;

    // Launch background thread
    thread t(threadFunc, ref(error));

    // Wait for thread to finish
    t.join();

    // See if thread has thrown any exception
    if (error)
    {
        cout << "Main thread received exception, rethrowing it..." << endl;
        rethrow_exception(error);
    }
    else
        cout << "Main thread did not receive any exception." << endl;
}
```

main() 函数非常简单直接。它调用 doWorkInThread()，并将调用包装在 try/catch 块中，以捕获 doWorkInThread() 产生的任何线程抛出的异常：

```
int main()
{
    cout.sync_with_stdio(true); // Make sure cout is thread-safe

    try
    {
        doWorkInThread();
    }
    catch (const exception& e)
    {
        cout << "Main function caught: " << e.what() << endl;
    }

    return 0;
}
```

输出如下：

```
0
1
2
3
4
Thread throwing a runtime_error exception...
Thread caught exception, returning exception...
Main thread received exception, rethrowing it...
Main function caught: 'Exception from thread'
```

为了使本示例保持简洁且易于理解，`doWorkInThread()` 函数使用 `join()` 阻塞并等待线程结束。当然，在实际应用中，你不希望阻塞主线程。例如，在 GUI 应用程序中，你可以让 `threadFunc()` 将 `current_exception()` 结果的副本作为参数发送一条消息给 UI 线程。

## 互斥

如果你正在编写多线程应用程序，必须对操作的顺序保持敏感。如果你的线程读写共享数据，这可能会成为一个问题。有许多方法可以避免这个问题，例如在线程之间绝不实际共享数据。但是，如果你无法避免共享数据，就必须提供同步机制，以确保同一时间只有一个线程可以更改数据。

当存在两个或多个数据单元（硬件级单元）需要作为单个原子操作进行更改时，真正的问题就会出现。对简单标量变量的简单赋值通常不需要同步。例如，在 x86 上，32 位对齐的值在硬件级别被原子处理，单个事务不需要显式同步。例如，将布尔变量设置为 `false` 以停止线程不需要同步，但像 `++`、`--`、`op=`（对于任何给定的 `op`）这样的操作需要同步。标量通常可以通过使用本章前面描述的 `fetch_xyz()` 操作来正确同步，但当你的数据更复杂，并且需要从多个线程使用该数据时，你必须提供同步。

C++11 以 `mutex` 和 `lock` 类的形式支持互斥。这些类可用于实现线程间的同步，并在下一节中讨论。

### 互斥量类

互斥量类都定义在 `<mutex>` 头文件中，并位于 `std` 命名空间中。使用互斥量的基本机制如下：

- 想要读写与其他线程共享的内存的线程会尝试锁定一个互斥量对象。如果另一个线程当前持有此锁，想要获得访问权限的新线程将阻塞，直到锁被释放，或超时间隔到期。
- 一旦线程获得了锁，它就可以自由地读写与其他线程共享的内存，因为此时它基于这样的假设：没有其他线程试图读写相同的数据。
- 线程读写完共享内存后，会释放锁，以便其他线程有机会获得共享内存的锁。如果有两个或多个线程在等待锁，则无法保证哪个线程会获得锁并因此被允许继续执行。

标准提供了 *非定时互斥量类* 和 *定时互斥量类*，将在以下各节中讨论。

#### 非定时互斥量类

库中有两个非定时互斥量类：`std::mutex` 和 `std::recursive_mutex`。每个类都支持以下方法：

- **`lock()`**: 调用线程将尝试获取锁，并阻塞直到锁被获取。它会无限期阻塞。如果希望限制线程阻塞的时间量，应使用定时互斥量，将在下一节中讨论。
- **`try_lock()`**: 调用线程将尝试获取锁。如果锁当前由另一个线程持有，调用将立即返回。如果已获取锁，`try_lock()` 返回 true，否则返回 false。
- **`unlock()`**: 释放调用线程持有的锁，使其可供另一个线程使用。

`std::mutex` 是一个具有独占所有权语义的标准互斥量类。只能有一个线程拥有互斥量。如果另一个线程想要获取此互斥量的所有权，使用 `lock()` 时会阻塞，或使用 `try_lock()` 时会失败。已经拥有互斥量所有权的线程不允许在该互斥量上再次调用 `lock()` 或 `try_lock()`。这可能导致死锁！

`std::recursive_mutex` 的行为与 `std::mutex` 几乎完全相同，区别在于，已经拥有递归互斥量所有权的线程可以在同一个互斥量上再次调用 `lock()` 或 `try_lock()`。调用线程应调用 `unlock()` 方法的次数，应与其在递归互斥量上获取锁的次数相同。

#### 定时互斥量类

库提供了 `std::timed_mutex` 和 `std::recursive_timed_mutex`，两者都是定时互斥量类，支持常规的 `lock()`、`try_lock()` 和 `unlock()` 方法。此外，它们还支持：

- **`try_lock_for(rel_time)`**: 调用线程将尝试在一定的相对时间内获取锁。如果在给定超时后无法获取锁，调用失败并返回 `false`。如果在超时内获取了锁，调用成功并返回 `true`。
- **`try_lock_until(abs_time)`**: 调用线程将尝试获取锁，直到系统时间等于或超过指定的绝对时间。如果在此时间之前获取了锁，调用返回 `true`。如果系统时间超过给定的绝对时间，函数将停止尝试获取锁并返回 `false`。

已经拥有 timed_mutex 所有权的线程不允许在该互斥量上再次调用之前的任何锁定调用。这可能导致死锁！

`recursive_timed_mutex` 的行为与 `timed_mutex` 几乎完全相同，区别在于，已经拥有递归互斥量所有权的线程可以在同一个互斥量上再次调用之前的任何锁定调用。调用线程应调用 `unlock()` 方法的次数，应与其在递归互斥量上获取锁的次数相同。

### 锁

锁类是一个包装类，使获取和释放互斥量上的锁更加容易；锁类的析构函数将自动释放关联的互斥量。标准定义了两种锁：简单锁 std::lock_guard，其构造函数始终获取互斥量并阻塞直到获取锁；以及更复杂的 std::unique_lock，它允许你推迟锁获取，直到计算稍后的时间，远在声明之后。unique_lock 有多个构造函数：

- 接受互斥量引用的构造函数。该构造函数尝试在互斥量上获取锁，并阻塞直到获取锁。构造函数的 explicit 关键字在第 7 章中讨论。

```
explicit unique_lock(mutex_type& m);
```

- 接受互斥量引用和 std::defer_lock_t 结构体实例的构造函数。unique_lock 存储对互斥量的引用，但不会立即尝试获取锁。稍后可以获取锁。

```
unique_lock(mutex_type& m, defer_lock_t) noexcept;
```

- 接受互斥量引用和 std::try_to_lock_t 结构体实例的构造函数。锁尝试获取引用互斥量的锁，但如果失败则不会阻塞。

```
unique_lock(mutex_type& m, try_to_lock_t);
```

- 接受互斥量引用和 std::adopt_lock_t 结构体实例的构造函数。锁假设调用线程已经获取了引用互斥量的锁，并将管理此锁。

```
unique_lock(mutex_type& m, adopt_lock_t);
```

- 接受互斥量引用和绝对时间的构造函数。构造函数尝试获取锁，直到系统时间超过给定的绝对时间。Chrono 库在第 16 章中讨论。

```
template <class Clock, class Duration>
unique_lock(mutex_type& m, const chrono::time_point<Clock, Duration>& abs_time);
```

