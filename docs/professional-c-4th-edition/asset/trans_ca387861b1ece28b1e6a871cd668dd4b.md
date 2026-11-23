

```
for (auto& t : threads) {
    t.join();
}
cout << "Result = " << counter << endl;
}
```

因为 increment() 会将其给定的整数递增 100 次，并且启动了十个线程，每个线程都在同一个共享计数器上执行 increment()，因此预期结果是 1,000。如果多次执行此程序，您可能会得到以下输出，但值不同：

```
Result = 982
Result = 977
Result = 984
```

这段代码明显显示了一个数据竞争。在此示例中，您可以使用原子类型来修复代码。以下代码突出了所需的更改：

```
#include <atomic>

void increment(atomic<int>& counter)
{
    for (int i = 0; i < 100; ++i) {
        ++counter;
        this_thread::sleep_for(1ms);
    }
}

int main()
{
    atomic<int> counter{0};
    vector<thread> threads;
    for (int i = 0; i < 10; ++i) {
        threads.push_back(thread(increment, ref(counter)));
    }
    for (auto& t : threads) {
        t.join();
    }
    cout << "Result = " << counter << endl;
}
```

这些更改添加了 <atomic> 头文件，并将共享计数器的类型更改为 std::atomic<int> 而不是 int。当您运行此修改后的版本时，您始终会得到 1,000 作为结果：

```
Result = 1000
Result = 1000
Result = 1000
```

在没有显式向代码添加任何同步机制的情况下，它现在是线程安全且无数据竞争的，因为原子类型上的 ++counter 操作在一个原子事务中加载、递增并存储值，该事务不可中断。但是，此修改后的代码存在一个新问题：性能问题。您应该尽量减少同步的数量，无论是原子同步还是显式同步，因为它会降低性能。对于这个简单的示例，最佳且推荐的解决方案是让 increment() 在局部变量中计算其结果，并且仅在循环结束后，将其添加到计数器引用。请注意，仍然需要使用原子类型，因为您仍然从多个线程向 counter 写入。

```
void increment(atomic<int>& counter)
{
    int result = 0;
    for (int i = 0; i < 100; ++i) {
        ++result;
        this_thread::sleep_for(1ms);
    }
    counter += result;
}
```

## 原子操作

C++ 标准定义了许多原子操作。本节描述了其中的一些操作。有关完整列表，请查阅标准库参考，参见附录 B。

原子操作的第一个示例如下：

```
bool atomic<T>::compare_exchange_strong(T& expected, T desired);
```

此操作以原子方式实现的逻辑如下，以伪代码表示：

```
if (*this == expected) {
    this = desired;
    return true;
} else
    expected = *this;
    return false;
}
```

虽然这种逻辑乍一看可能相当奇怪，但此操作是编写无锁并发数据结构的关键构建块。无锁并发数据结构允许在其数据上进行操作而无需任何同步机制。但是，实现此类数据结构是一个高级主题，超出了本书的范围。

第二个示例是 atomic<T>::fetch_add()，它适用于整型原子类型。它获取原子类型的当前值，将给定的增量添加到原子值，并返回原始未递增的值。以下是一个示例：

```
atomic<int> value(10);
cout << "Value = " << value << endl;
int fetched = value.fetch_add(4);
cout << "Fetched = " << fetched << endl;
cout << "Value = " << value << endl;
```

如果没有其他线程正在访问 fetched 和 value 变量的内容，输出如下：

```
Value = 10
Fetched = 10
Value = 14
```

原子整型类型支持以下原子操作：`fetch_add()`、`fetch_sub()`、`fetch_and()`、`fetch_or()`、`fetch_xor()`、`++`、`--`、`+=`、`-=`、`&=`、`^=` 和 `|=`。原子指针类型支持 `fetch_add()`、`fetch_sub()`、`++`、`--`、`+=` 和 `-=`。

大多数原子操作可以接受一个额外参数，用于指定您希望的内存顺序。以下是一个示例：

```
T atomic<T>::fetch_add(T value, memory_order = memory_order_seq_cst);
```

您可以更改默认的 `memory_order`。C++ 标准提供了 `memory_order_relaxed`、`memory_order_consume`、`memory_order_acquire`、`memory_order_release`、`memory_order_acq_rel` 和 `memory_order_seq_cst`，它们都定义在 `std` 命名空间中。但是，您很少希望使用它们来代替默认值。虽然另一种内存顺序可能根据某些指标表现优于默认值，但如果您以稍微不正确的方式使用它们，您将再次引入数据竞争或其他难以追踪的线程相关问题。如果您确实想了解更多有关内存顺序的信息，请查阅附录 B 中的多线程参考之一。

## 互斥

如果您正在编写多线程应用程序，必须对操作的顺序保持敏感。如果您的线程读取和写入共享数据，这可能会成为问题。有许多方法可以避免此问题，例如永远不在线程之间实际共享数据。但是，如果您无法避免共享数据，则必须提供同步，以便一次只有一个线程可以更改数据。

如前所述，布尔值和整数等标量通常可以通过原子操作正确同步；但是，当您的数据更复杂，并且需要从多个线程使用该数据时，您必须提供显式同步。

标准库以 `mutex` 和 `lock` 类的形式提供互斥支持。这些可以用于实现线程之间的同步，并在以下部分中讨论。

## 互斥类

互斥代表 _mutual_ 排除。使用互斥的基本机制如下：

- 想要使用（读取/写入）与其他线程共享的内存的线程尝试锁定一个互斥对象。如果另一个线程当前持有此锁，则想要获取访问权限的新线程会阻塞，直到锁被释放，或直到超时间隔到期。
- 一旦线程获得了锁，它就可以自由使用共享内存。当然，这假设所有想要使用共享数据的线程都正确地对互斥锁获取了锁。
- 线程读取/写入共享内存完成后，它会释放锁，以便给其他线程提供获取共享内存锁的机会。如果有两个或多个线程正在等待锁，则无法保证哪个线程会获得锁并因此被允许继续。

C++ 标准提供了 _非定时互斥_ 和 _定时互斥_ 类。

## 非定时互斥类

标准库有三个非定时互斥类：std::mutex、recursive_mutex 和 shared_mutex（自 C++17 起）。前两个类定义在 <mutex> 中，最后一个定义在 <shared_mutex> 中。每个互斥锁支持以下方法。

- lock()：调用线程尝试获取锁并阻塞，直到获取锁为止。它会无限期阻塞。如果希望限制线程阻塞的时间，应使用下一节讨论的定时互斥锁。
- try_lock()：调用线程尝试获取锁。如果锁当前由另一个线程持有，则调用立即返回。如果已获取锁，try_lock() 返回 true；否则，返回 false。
- unlock()：调用线程释放其当前持有的锁，使其可供另一个线程使用。

std::mutex 是一个具有独占所有权语义的标准互斥排除类。只能有一个线程拥有互斥锁。如果另一个线程想要获取此互斥锁的所有权，则在使用 lock() 时会阻塞，或在使用 try_lock() 时失败。已经拥有互斥锁所有权的线程不允许再次对该互斥锁调用 lock() 或 try_lock()。这可能导致死锁！

std::recursive_mutex 的行为与 mutex 几乎相同，只是已经拥有递归互斥锁所有权的线程被允许在同一递归互斥锁上再次调用 lock() 或 try_lock()。调用线程应调用 unlock() 方法的次数与其对递归互斥锁获取锁的次数相同。

shared_mutex 类支持共享锁所有权的概念，也称为读写锁。线程可以获取锁的独占所有权或共享所有权。独占所有权（也称为写锁）只有在没有其他线程拥有独占或共享所有权时才能获取。共享所有权（也称为读锁）可以在没有其他线程拥有独占所有权时获取，但允许其他线程已获取共享所有权。shared_mutex 类支持 lock()、try_lock() 和 unlock()。这些方法获取和释放独占锁。此外，它们还有以下与共享所有权相关的方法：lock_shared()、try_lock_shared() 和 unlock_shared()。这些方法的工作方式与另一组方法类似，但尝试获取或释放共享所有权。

已经持有 shared_mutex 锁的线程不允许尝试在该互斥锁上获取第二个锁。这可能导致死锁！

## 定时互斥类

标准库提供三个定时互斥类：std::timed_mutex、recursive_timed_mutex 和 shared_timed_mutex。前两个类定义在 <mutex> 中，最后一个定义在 <shared_mutex> 中。它们都支持 lock()、try_lock() 和 unlock() 方法；shared_timed_mutex 还支持 lock_shared()、try_lock_shared() 和 unlock_shared()。所有这些方法的行为与上一节描述的相同。此外，它们还支持以下方法。

