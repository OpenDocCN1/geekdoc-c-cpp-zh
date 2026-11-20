

- 由 async 函数创建的 future（即 future 和 shared_future）对象的行为与通过其他方式创建的 future 对象略有不同

- 对于由 async 函数创建的 future 对象：如果该 future 对象是引用其共享状态的*最后*一个 future 对象，则 future 对象的析构函数将*阻塞*，直到与 future 对象关联的结果就绪

```cpp
#include <future>
#include <iostream>

double computeValue() {
    return 42.0;
}

int main() {
    // invoke computeValue function asynchronously in
    // separate thread
    auto f = std::async(std::launch::async, computeValue);
    std::cout << f.get() << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <future>
#include <stdexcept>

double squareRoot(double x) {
    if (x < 0.0) {
        throw std::domain_error(
            "square root of negative number");
    }

    return std::sqrt(x);
}

int main() {
    std::vector<double> values{1.0, 2.0, -1.0};
    std::vector<std::future<double>> results;
    for (auto x : values) {
        results.push_back(std::async(squareRoot, x));
    }

    for (auto& x : results) {
        try {
            std::cout << x.get() << '\n';
        } catch (const std::domain_error&) {
            std::cout << "error\n";
        }
    }
}
```

std::packaged_task 模板类为可调用实体（例如，函数或仿函数）提供包装器，使其返回值可通过 future 获取

声明：

```
template <class R, class... Args>
class packaged_task<R(Args...)>;
```

模板参数 R 和 Args 指定可调用实体的返回类型和参数

与 std::function 类似，但包装函数的返回值可通过 future 获取

packaged task 常用作线程函数

可移动但*不可复制*

get_future 成员获取与 packaged task 关联的 future

get_future 只能调用*一次*

### 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| operator= | 移动赋值 |

### 其他函数

| 名称 | 描述 |
|---|---|
| valid | 检查任务对象当前是否与共享状态关联 |
| swap | 交换两个任务对象 |
| get_future | 获取与承诺结果关联的 future |
| operator() | 调用函数 |
| make_ready_at_thread_exit | 调用函数，确保结果仅在当前线程退出时才就绪 |
| reset | 重置共享状态，放弃任何先前存储的结果 |

```cpp
#include <iostream>
#include <thread>
#include <future>
#include <utility>
#include <chrono>

int getMeaningOfLife() {
    // Let the suspense build before providing the answer.
    std::this_thread::sleep_for(std::chrono::milliseconds(
        1000));
    // Return the answer.
    return 42;
}

int main() {
    std::packaged_task<int()> pt(getMeaningOfLife);
    // Save the future.
    auto f = pt.get_future();
    // Start a thread running the task and detach the thread.
    std::thread t(std::move(pt));
    t.detach();
    // Get the result via the future.
    int result = f.get();
    std::cout << "The meaning of life is " << result << '\n';
}
```

```cpp
#include <iostream>
#include <cmath>
#include <thread>
#include <future>

double power(double x, double y) {
    return std::pow(x, y);
}

int main() {
    // invoke task in main thread
    std::packaged_task<double(double, double)> task(power);
    task(0.5, 2.0);
    std::cout << task.get_future().get() << '\n';
    // reset shared state
    task.reset();
    // invoke task in new thread
    auto f = task.get_future();
    std::thread t(std::move(task), 2.0, 0.5);
    t.detach();
    std::cout << f.get() << '\n';
}
```

## 第 3.5.9 节

### 原子操作

- 为了避免在线程间共享数据时发生数据竞争，通常需要采用*同步*（例如，通过使用互斥量）。

- 原子类型是提供对数据同步访问的另一种机制。

- 不可分割的操作称为*原子*操作（即，任何其他操作的任何部分都不能与原子操作的任何部分交错）。

- 大多数处理器通过特殊机器指令支持原子内存操作。

- 原子内存操作不会导致撕裂读或撕裂写。

- 标准库提供了以下类型以支持原子内存操作：
  - `std::atomic_flag`
  - `std::atomic`

- 这些类型为访问底层硬件的原子内存操作提供了统一接口。

- 原子类型提供以下方面的保证：
  1. 原子性；以及
  2. 顺序。

- 顺序保证指定内存操作对线程可见的方式。

- 原子类型支持多种内存顺序方案。

- 默认内存顺序为顺序一致（`std::memory_order_seq_cst`）。

- 初始时，仅考虑此默认值。

`std::atomic_flag` 提供具有基本原子操作的标志

标志可以处于两种状态之一：设置（即 true）或清除（即 false）

标志的两个操作：

测试并设置：将状态设置为 true 并查询先前状态

清除：将状态设置为 false

默认构造函数将标志初始化为*未指定*状态

*不可移动*且*不可复制*

实现定义的宏 `ATOMIC_FLAG_INIT` 可用于在（静态或自动）初始化中将标志设置为清除状态，语句形式为 "std::atomic_flag f = ATOMIC_FLAG_INIT;"

保证*无锁*

旨在作为更高级别同步原语（例如自旋锁互斥量）的构建块

### 成员函数

| 成员名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| clear | 原子地将标志设置为 false |
| test_and_set | 原子地将标志设置为 true 并获取其先前值 |

### 示例：次优自旋锁互斥量

```cpp
#include <iostream>
#include <thread>
#include <atomic>
#include <mutex>

class SpinLockMutex {
public:
    SpinLockMutex() {f_.clear();}
    void lock() {while (f_.test_and_set()) {}}
    void unlock() {f_.clear();}
private:
    std::atomic_flag f_; // true if thread holds mutex
};

SpinLockMutex m;
unsigned long long counter = 0;

void doWork() {
    for (unsigned long long i = 0; i < 100000ULL; ++i)
        {std::lock_guard lock(m); ++counter;}
}

int main() {
    std::thread t1(doWork), t2(doWork);
    t1.join(); t2.join();
    std::cout << counter << '\n';
}
```

默认内存顺序是次优的（稍后将重新讨论）

### 示例：一次性等待

```cpp
#include <iostream>
#include <atomic>
#include <thread>
#include <chrono>

// notReady flag initially not set
std::atomic_flag notReady = ATOMIC_FLAG_INIT;
int result = 0;

int main() {
    notReady.test_and_set(); // indicate result not ready
    std::thread producer([]() {
        std::this_thread::sleep_for(std::chrono::seconds(1));
        result = -42;
        notReady.clear(); // indicate result ready
    });
    std::thread consumer([]() {
        // loop until result ready
        while (notReady.test_and_set()) {}
        std::cout << result << '\n';
    });
    producer.join();
    consumer.join();
}
```

这*不是* atomic_flag 的特别好的用法。

### std::atomic 模板类

- std::atomic 类为类型提供原子操作

- 声明：

```
template <class T> struct atomic;
```

- 为类型 T 的对象提供原子操作

- 对整型和指针类型有偏特化

- 对所有基本类型有全特化

- 为了将类类型用作 T，T 必须是平凡可复制的且按位可相等比较的

- 不要求无锁

- 在大多数流行平台上，当 T 为内置类型时 atomic 是无锁的

- 不可移动构造且不可复制构造

- 可赋值，但赋值运算符返回值而非引用

- 大多数操作都有内存顺序参数

- 默认内存顺序为 SC（std::memory_order_seq_cst）

