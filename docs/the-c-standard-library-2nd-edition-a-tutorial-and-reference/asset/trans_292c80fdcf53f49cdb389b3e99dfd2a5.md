

当我们引入一个可能调用其他公共成员函数的公共成员函数时，情况可能会变得复杂：

```
void createTableAndInsertData (...)
{
    std::lock_guard<std::mutex> lg(dbMutex);
    ...
    createTable(...); // ERROR: deadlock because dbMutex is locked again
}
```

调用 createTableAndInsertData() 会导致死锁，因为在锁定 dbMutex 之后，对 createTable() 的调用会尝试再次锁定 dbMutex，这将阻塞直到 dbMutex 的锁可用，而这永远不会发生，因为 createTableAndInsertData() 会阻塞直到 createTable() 完成。

如果平台检测到这种死锁，C++ 标准库允许第二次尝试抛出 std::system_error（参见第 4.3.1 节，第 43 页），错误代码为 resource_deadlock_would_occur（参见第 4.3.2 节，第 45 页）。但这不是强制要求，而且通常情况并非如此。

使用 recursive_mutex，这种行为不再是问题。这个互斥量允许同一线程多次加锁，并在最后一次对应的 unlock() 调用时释放锁：

```
class DatabaseAccess
{
private:
    std::recursive_mutex dbMutex;
    // state of database access
public:
    void insertData (...)
    {
        std::lock_guard<std::recursive_mutex> lg(dbMutex);
        ...
    }
    void insertData (...)
    {
        std::lock_guard<std::recursive_mutex> lg(dbMutex);
        ...
    }
    void createTableAndInsertData (...)
    {
        std::lock_guard<std::recursive_mutex> lg(dbMutex);
        ...
        createTable(...); // OK: no deadlock
    }
    ...
};
```

## 尝试锁和定时锁

有时程序想要获取锁，但如果无法获取，则不希望（永久）阻塞。针对这种情况，互斥量提供了一个 `try_lock()` 成员函数，它会 *尝试* 获取锁。如果成功，返回 true；否则返回 false。

为了仍能使用 `lock_guard` 以便在离开当前作用域时解锁互斥量，可以向其构造函数传递额外参数 `adopt_lock`：

```
std::mutex m;

// try to acquire a lock and do other stuff while this isn't possible
while (m.try_lock() == false) {
    doSomeOtherStuff();
}
std::lock_guard<std::mutex> lg(m, std::adopt_lock);
...
```

请注意，`try_lock()` 可能会偶发失败。也就是说，即使锁未被占用，它也可能失败（返回 false）。20

若要仅等待特定时间，可以使用定时互斥量。特殊的互斥量类 `std::timed_mutex` 和 `std::recursive_timed_mutex` 还允许调用 `try_lock_for()` 或 `try_lock_until()`，以等待最多指定的时间段，或直到指定的时间点到达。例如，如果你有实时要求或希望避免可能的死锁情况，这可能会有所帮助。例如：

```
std::timed_mutex m;

// try for one second to acquire a lock
if (m.try_lock_for(std::chrono::seconds(1))) {
    std::lock_guard<std::timed_mutex> lg(m, std::adopt_lock);
    ...
} else {
    couldNotGetTheLock();
}
```

请注意，在处理系统时间调整时，`try_lock_for()` 和 `try_lock_until()` 通常会有所不同（详情见第 5.7.5 节，第 160 页）。

## 处理多个锁

通常，一个线程一次只应锁定一个互斥量。但是，有时有必要锁定多个互斥量（例如，在一个受保护资源与另一个受保护资源之间传输数据）。在这种情况下，处理迄今为止介绍的锁机制可能会变得复杂且有风险。你可能会获得第一个锁但得不到第二个锁，或者如果以不同顺序锁定相同的锁，可能会发生死锁情况。

因此，C++ 标准库提供了便捷函数来尝试锁定多个互斥量。例如：

```
std::mutex m1;
std::mutex m2;
...
{
    std::lock(m1, m2); // lock both mutexes (or none if not possible)
    std::lock_guard<std::mutex> lockM1(m1, std::adopt_lock);
    std::lock_guard<std::mutex> lockM2(m2, std::adopt_lock);
    ...
} // automatically unlock all mutexes
```

全局 std::lock() 锁定作为参数传递的所有互斥量，阻塞直到所有互斥量都被锁定或抛出异常。在后一种情况下，它会解锁已成功锁定的互斥量。和往常一样，成功锁定后，你可以并且应该使用以 adopt_lock 作为第二个参数初始化的锁守卫，以确保在离开作用域时无论如何都会解锁互斥量。请注意，这个 lock() 提供了死锁避免机制，但这也意味着多个锁内部的锁定顺序是未定义的。

同样，如果并非所有锁都可用，你可以尝试在不阻塞的情况下获取多个锁。全局 std::try_lock() 如果所有锁都成功，则返回 -1。否则，返回值为第一个失败锁的基于零的索引。在这种情况下，所有已成功的锁都会再次解锁。例如：

```
std::mutex m1;
std::mutex m2;

int idx = std::try_lock(m1, m2); // try to lock both mutexes
if (idx < 0) { // both locks succeeded
    std::lock_guard<std::mutex> lockM1(m1, std::adopt_lock);
    std::lock_guard<std::mutex> lockM2(m2, std::adopt_lock);
    ...
} // automatically unlock all mutexes
else { // idx has zero-based index of first failed lock
    std::cerr << "could not lock mutex " << idx+1 << std::endl;
}
```

请注意，这个 try_lock() 不提供死锁避免机制。相反，它保证按传递参数的顺序尝试锁定。

还要注意，调用 try_lock() 或 try_lock() 而不通过守卫采用锁通常不是本意。尽管代码看起来会创建在离开作用域时自动释放的锁，但事实并非如此。互斥量将保持锁定：

```
std::mutex m1;
std::mutex m2;
...
{
std::lock(m1, m2); // lock both mutexes (or none if possible)
// no lock adopted
...
}
... // OOPS: mutexes are still locked !!!
```

20 这种行为是出于内存排序原因提供的，但并不广为人知。感谢 Hans Boehm 和 Bartosz Milewski 指出这一点。

## 类 unique_lock

除了 lock_guard<> 类之外，C++ 标准库还提供了 unique_lock<> 类，在处理互斥量锁时更加灵活。unique_lock<> 类提供了与 lock_guard<> 类相同的接口，此外还能够显式编程何时以及如何锁定或解锁其互斥量。因此，这个锁对象可能持有互斥量锁（也称为拥有互斥量），也可能不持有。这与 lock_guard<> 不同，后者在其整个生命周期内始终持有一个对象锁。21 此外，对于独占锁，可以通过调用 owns_lock() 或 operator bool() 来查询互斥量当前是否被锁定。

这种类样式的主要优势在于，在销毁时如果互斥量被锁定，析构函数会自动为其调用 unlock()。如果没有互斥量被锁定，析构函数不执行任何操作。

与 lock_guard 类相比，unique_lock 类提供了以下补充构造函数：

- 可以传递 try_to_lock 以尝试非阻塞方式锁定互斥量：
    std::unique_lock<std::mutex> lock(mutex, std::try_to_lock);
    ...
    if (lock) { // if lock was successful
      ...
    }

- 可以向构造函数传递一个持续时间或时间点，以尝试锁定特定时间段：
    std::unique_lock<std::timed_mutex> lock(mutex,
      std::chrono::seconds(1));
    ...

- 可以传递 defer_lock 以初始化锁而不（立即）锁定互斥量：
    std::unique_lock<std::mutex> lock(mutex, std::defer_lock);
    ...
    lock.lock(); // or (timed) try_lock()
    ...

21 独占锁这个名称解释了这种行为的来源。与独占指针一样（参见第 5.2.5 节，第 98 页），你可以在作用域之间移动锁，但保证同一时间只有一个锁拥有互斥量。

## 18.5 互斥量和锁

例如，defer_lock 标志可以用于创建一个或多个锁，并在以后锁定它们：

```cpp
std::mutex m1;
std::mutex m2;

std::unique_lock<std::mutex> lockM1(m1, std::defer_lock);
std::unique_lock<std::mutex> lockM2(m2, std::defer_lock);

...

std::lock(m1, m2); // lock both mutexes (or none if not possible)
```

此外，unique_lock 类提供了 release() 其互斥量或将互斥量所有权转移给另一个锁的功能。详情见第 18.5.2 节，第 1000 页。

有了 lock_guard 和 unique_lock，我们现在可以实现一个天真的示例，其中一个线程通过轮询就绪标志来等待另一个线程：

```cpp
#include <mutex>

bool readyFlag;
std::mutex readyFlagMutex;

void thread1()
{
    // do something thread2 needs as preparation
    ...

    std::lock_guard<std::mutex> lg(readyFlagMutex);
    readyFlag = true;
}

void thread2()
{
    // wait until readyFlag is true (thread1 is done)
    {
        std::unique_lock<std::mutex> ul(readyFlagMutex);
        while (!readyFlag) {
            ul.unlock();
            std::this_thread::yield(); // hint to reschedule to the next thread
            std::this_thread::sleep_for(std::chrono::milliseconds(100));
            ul.lock();
        }
    } // release lock

    // do whatever shall happen after thread1 has prepared things
    ...
}
```

