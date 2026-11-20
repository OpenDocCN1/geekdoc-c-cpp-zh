

## 示例：生存期错误

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <chrono>
#include <thread>
#include <numeric>

void threadFunc(const std::vector<int>* v) {
    std::cout << std::accumulate(v->begin(), v->end(), 0)
        << '\n';
}

void startThread() {
    std::vector<int> v(1000000, 1);
    std::thread t(threadFunc, &v);
    t.detach();
    // v is destroyed here but detached thread
    // may still be using v
}

int main() {
    startThread();
    // Give the thread started by startThread
    // sufficient time to complete its work.
    std::this_thread::sleep_for(std::chrono::seconds(5));
}
```

## std::this_thread 命名空间

| 名称 | 描述 |
|---|---|
| `get_id` | 获取当前线程的 ID |
| `yield` | 建议重新调度当前线程，以允许其他线程运行 |
| `sleep_for` | 阻塞当前线程执行至少指定的持续时间 |
| `sleep_until` | 阻塞当前线程执行直到达到指定时间 |

## 示例：识别线程

```cpp
#include <thread>
#include <iostream>

// main thread ID
std::thread::id mainThread;

void func() {
    if (std::this_thread::get_id() == mainThread) {
        std::cout << "called by main thread\n";
    } else {
        std::cout << "called by secondary thread\n";
    }
}

int main() {
    mainThread = std::this_thread::get_id();
    std::thread t([]() {
        // call func from secondary thread
        func();
    });
    // call func from main thread
    func();
    t.join();
}
```

- 线程存储持续时间：对象在线程中首次使用前初始化，若已构造，则在线程退出时销毁

- 每个线程都有对象的自己的实例

- 只有声明为 thread_local 的对象才具有这种存储持续时间

- thread_local 对于块作用域变量隐含 static

- thread_local 可以与 static 或 extern 一起出现以调整链接属性

- 示例：

```
thread_local int counter = 0;
static thread_local int x = 0;
thread_local int y;

void func() {
    thread_local int counter = 0;
    // equivalent to:
    // static thread_local int counter = 0;
}
```

## 示例：线程本地存储

```cpp
#include <iostream>
#include <vector>
#include <thread>

thread_local int counter = 0;

void doWork(int id) {
    static const char letters[] = "abcd";
    for (int i = 0; i < 10; ++i) {
        std::cout << letters[id] << counter << '\n';
        ++counter;
    }
}

int main() {
    std::vector<std::thread> workers;
    for (int i = 1; i <= 3; ++i) {
        // invoke doWork in new thread
        workers.emplace_back(doWork, i);
    }
    // invoke doWork in main thread
    doWork(0);
    for (auto& t : workers) {t.join();}
}
```

- 敏锐的读者会注意到，这些幻灯片（无论是前面还是后面）中直接使用 `std::thread` 的大多数代码示例都不是异常安全的。

- 这些示例中的一些异常安全问题可以通过使用 RAII 类来包装 `std::thread` 对象来消除。

- 不幸的是，标准库不提供这样的 RAII 类。

- 在最基本的层面上，可以提供一个线程包装器类，其功能与 `std::thread` 类似，但其析构函数会在销毁时如果底层线程仍可 join 则自动与其 join。（参见下一张幻灯片。）

- 虽然这种方法在某些情况下可行（例如这些幻灯片中许多简单代码示例的情况），但在更复杂的代码中可能导致死锁和其他问题。

- 更通用的解决方案是提供一个类，允许在线程销毁前执行任意代码，以执行适当的（应用程序相关的）“清理”操作。（例如，参见 Boost Threads 库中的 `boost::scoped_thread`。）

## std::thread 类与异常安全（续）

```cpp
#include <thread>

// A minimalist inheritance-based replacement for std::thread
// that joins automatically in the destructor.
// (One must be careful not to use this type polymorphically
// since the destructor is not virtual.)
class scoped_thread : public std::thread {
public:
    using std::thread::thread;
    scoped_thread(scoped_thread&&) = default;
    scoped_thread& operator=(scoped_thread&&) = default;
    scoped_thread(const scoped_thread&) = delete;
    scoped_thread& operator=(const scoped_thread&) = delete;
    ~scoped_thread() {
        if (joinable()) {
            join();
        }
    }
};
```

## 第 3.5.5 节

### 线程间共享数据

## 共享数据

- 在多线程程序中，通常需要在线程之间共享资源。

- 共享资源可能包括变量、内存、文件、设备等。

- 然而，当多个线程同时想要访问同一资源时，资源共享可能导致各种问题。

- 最常共享的资源是变量。

- 当变量在线程之间共享时，存在一种可能性：一个线程可能试图访问一个变量，而另一个线程正在修改同一个变量。

- 对变量的此类冲突访问可能导致数据损坏和其他问题。

- 更一般地说，当任何资源被共享时，问题的潜在可能性就存在。

- 因此，需要机制来确保共享资源可以安全访问。

- **竞态条件**是一种行为，其结果取决于两个或多个线程上操作执行的相对顺序。

- 有时，竞态条件可能是良性的（即，不会引起任何问题）。

- 通常，“竞态条件”一词用于指非良性竞态条件（即，破坏不变量或导致未定义行为）。

- 数据竞争是一种特别恶劣的竞态条件类型。

- **死锁**是一种情况，其中两个或多个线程由于*阻塞*等待彼此持有的资源而无法取得进展。

- **活锁**是一种情况，其中两个或多个线程*未阻塞*，但由于需要彼此持有的资源而无法取得进展。

- 通常，竞态条件可能导致死锁、活锁、崩溃和其他不可预测的行为。

## 临界区

- 临界区是一段访问共享资源（例如数据结构）的代码，该资源不得同时被多个线程访问。

- 在临界区的入口和出口处需要同步机制。

- 该机制需要提供互斥（即，防止多个线程中的临界区同时执行）。

- 示例（FIFO 队列）：

- 一个线程正在向队列添加元素，而另一个线程正在从同一队列中移除元素。

- 由于两个线程同时修改队列，它们可能会损坏队列数据结构。

- 必须采用同步，以便添加和移除元素的代码部分以互斥方式执行（即，不能同时运行）。

## 数据竞争示例

```
Shared (Global) Data

double balance = 100.00; // bank account balance
double credit = 50.00; // amount to deposit
double debit = 10.00; // amount to withdraw
```

```
Thread 1 Code

// double tmp = balance;
// tmp = tmp + credit;
// balance = tmp;
balance += credit;
```

```
Thread 2 Code

// double tmp = balance;
// tmp = tmp - debit;
// balance = tmp;
balance -= debit;
```

上述代码在 balance 对象上存在数据竞争（即，多个线程可能同时访问 balance，且至少有一个线程在写入）

```cpp
#include <iostream>
#include <thread>

unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        ++counter;
    }
}

int main() {
    std::thread t1(func);
    std::thread t2(func);
    t1.join();
    t2.join();
    std::cout << counter << '\n';
}
```

