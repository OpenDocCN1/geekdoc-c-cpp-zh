

唯一的修改是将共享计数器的类型改为 `std::atomic<int>` 而不是 `int`。当你运行这个修改后的版本时，结果始终为 1,000：

```
Result = 1000
Result = 1000
Result = 1000
```

在代码中未显式添加任何同步机制的情况下，它现在是线程安全且无数据竞争的，因为对原子类型的 `++counter` 操作在一个原子事务中加载、递增并存储值，该事务不可中断。

使用 `atomic_ref`，你可以按如下方式解决数据竞争：

```
void increment(int& counter)
{
    atomic_ref<int> atomicCounter { counter };
    for (int i { 0 }; i < 100; ++i) {
        ++atomicCounter;
        this_thread::sleep_for(1ms);
    }
}

int main()
{
    int counter { 0 };
    vector<jthread> threads;
    for (int i { 0 }; i < 100; ++i) {
        threads.emplace_back(increment, ref(counter));
    }
    for (auto& t : threads) { t.join(); }
    println("Result = {}", counter);
}
```

然而，这两种修改后的实现都存在一个新问题：性能问题。你应尽量减少同步的数量，无论是原子同步还是显式同步，因为这会降低性能。对于这个简单示例，最佳且推荐的解决方案是让 `increment()` 在局部变量中计算其结果，仅在循环结束后将其添加到计数器引用中。即便如此，仍然需要使用原子或 `atomic_ref` 类型，因为你仍在从多个线程向 `counter` 写入。

```
void increment(atomic<int>& counter)
{
    int result { 0 };
    for (int i { 0 }; i < 100; ++i) {
        ++result;
        this_thread::sleep_for(1ms);
    }
    counter += result;
}
```

## 等待原子变量

以下等待相关的成员函数可用于 `std::atomic` 和 `atomic_ref`，以高效地等待直到原子变量被修改：

| 成员函数 | 描述 |
|---|---|
| wait(oldValue) | 阻塞线程，直到另一个线程调用 `notify_one()` 或 `notify_all()`，且原子变量的值已更改，即不再等于 `oldValue`。如果当前值已不等于 `oldValue`，则该函数根本不会阻塞。 |
| notify_one() | 唤醒一个正在 `wait()` 调用上阻塞的线程。 |
| notify_all() | 唤醒所有正在 `wait()` 调用上阻塞的线程。 |

示例如下：

```
atomic<int> value { 0 };

jthread job { [value] {
    println("Thread starts waiting.");
    value.wait(0);
    println("Thread wakes up, value = {}", value.load());
} };

this_thread::sleep_for(2s);

println("Main thread is going to change value to 1.");
value = 1;
value.notify_all();
```

输出如下：

```
Thread starts waiting.
Main thread is going to change value to 1.
Thread wakes up, value = 1
```

## 互斥

如果你正在编写多线程应用程序，必须对操作的顺序保持敏感。如果你的线程读写共享数据，这可能会成为一个问题。有许多方法可以避免这个问题，例如在线程之间从不实际共享数据。但是，如果你无法避免共享数据，就必须提供同步，以便一次只有一个线程可以更改数据。

如前所述，标量（如布尔值和整数）通常可以通过原子操作正确同步；但是，当你的数据更复杂且需要从多个线程使用该数据时，可以提供显式同步。

标准库以 `mutex` 和 `lock` 类的形式提供互斥支持。这些可用于实现线程间的同步，并在以下各节中讨论。

### 互斥类

互斥（Mutex）代表互斥。使用互斥的基本机制如下：

- 想要访问（读取或写入）与其他线程共享的内存的线程会尝试锁定互斥对象。如果另一个线程当前持有此锁，则想要获得访问权限的新线程会阻塞，直到锁被释放或超时间隔到期。
- 一旦线程获得了锁，它就可以自由使用共享内存。当然，这假设所有想要使用共享数据的线程都参与互斥锁定方案。
- 线程读写完共享内存后，会释放其锁，以便给其他线程提供获取互斥锁的机会。如果有两个或多个线程正在等待锁，则无法保证哪个线程会被授予锁并因此被允许继续。

C++ 标准库提供非定时和定时互斥类，既有递归型也有非递归型。在讨论所有这些选项之前，我们先来看一下一个称为自旋锁的概念。

### 自旋锁

自旋锁是一种同步机制，其中线程使用忙循环（自旋）来尝试获取锁，执行其工作，然后释放锁。在自旋期间，线程保持活动状态但不执行任何有用工作。另一方面，互斥锁如果无法立即获取锁，可能会阻塞线程。阻塞线程是一项昂贵的操作，而自旋锁避免了这种操作。当你知道锁只会被持有很短时间时，自旋锁很有用。自旋锁可以完全在你自己的代码中实现。如以下代码片段所示，自旋锁可以使用单个原子类型 `atomic_flag` 实现。与自旋锁相关的代码已高亮显示。

```
static constexpr unsigned NumberOfThreads { 50 };
static constexpr unsigned LoopsPerThread { 100 };

void dowork(unsigned threadNumber, vector<unsigned>& data, atomic_flag& spinlock)
{
    for (unsigned i { 0 }; i < LoopsPerThread; ++i) {
        while (spinlock.test_and_set()) {} // Spins until lock is acquired.
        // Safe to handle shared data...
        data.push_back(threadNumber);
        spinlock.clear(); // Releases the acquired lock.
    }
}
```

```
int main()
{
    vector<unsigned> data;
    atomic_flag dataSpinlock;
    vector<jthread> threads;
    for (unsigned i { 0 }; i < NumberOfThreads; ++i) {
        threads.emplace_back(dowork, i, ref(data), ref(dataSpinlock));
    }
    for (auto& t : threads) { t.join(); }
    printf("data contains {} elements, expected {}, ", data.size(), NumberOfThreads * LoopsPerThread);
}
```

在这段代码中，每个线程通过反复在 `atomic_flag` 上调用 `test_and_set()` 来尝试获取锁，直到成功为止。这就是忙循环。

> **警告** 由于自旋锁使用忙等待循环，只有在确定线程只会在非常短的时间内锁定自旋锁时，才应将其作为一种选择。

现在让我们来看看标准库提供哪些互斥类。

### 非定时互斥类

标准库有三个非定时互斥类：`std::mutex`、`recursive_mutex` 和 `shared_mutex`。前两个类定义在 `<mutex>` 中，最后一个定义在 `<shared_mutex>` 中。每个互斥类都支持以下成员函数：

- `lock()`：调用线程尝试获取锁，并阻塞直到锁被获取。它会无限期阻塞。如果希望限制线程阻塞的时间，应使用下一节讨论的定时互斥锁。
- `try_lock()`：调用线程尝试获取锁。如果锁当前由另一个线程持有，则调用立即返回。如果已获取锁，`try_lock()` 返回 `true`；否则，返回 `false`。
- `unlock()`：调用线程释放其当前持有的锁，使其可供另一个线程使用。

`std::mutex` 是一个具有独占所有权语义的标准互斥类。只能有一个线程拥有互斥锁。如果另一个线程想要获取此互斥锁的所有权，则在使用 `lock()` 时会阻塞，或在使用 `try_lock()` 时失败。已经拥有互斥锁所有权的线程不允许再次在该互斥锁上调用 `lock()` 或 `try_lock()`。这可能导致死锁！

`std::recursive_mutex` 的行为与 `mutex` 几乎相同，区别在于已经拥有递归互斥锁所有权的线程被允许在同一递归互斥锁上再次调用 `lock()` 或 `try_lock()`。调用线程应调用 `unlock()` 成员函数的次数与其在递归互斥锁上获取锁的次数相同。

`shared_mutex` 类支持共享锁所有权的概念，也称为读写锁。线程可以获取锁的独占所有权或共享所有权。独占所有权（也称为写锁）只有在没有其他线程拥有独占或共享所有权时才能获取。共享所有权（也称为读锁）可以在没有其他线程拥有独占所有权时获取，即使其他线程已经获取了自己的共享所有权。`shared_mutex` 类支持 `lock()`、`try_lock()` 和 `unlock()`。这些

