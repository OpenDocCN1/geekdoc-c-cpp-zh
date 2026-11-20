
## 示例：std::shared_future

```
1 #include <iostream>
2 #include <vector>
3 #include <thread>
4 #include <future>
5
6 void consume(std::shared_future<int> f) {
7     std::cout << f.get() << '\n';
8 }
9
10 int main() {
11     std::promise<int> p;
12     std::shared_future<int> f = p.get_future().share();
13     std::vector<std::thread> consumers;
14     for (int i = 0; i < 16; ++i) {
15         consumers.emplace_back(consume, f);
16     }
17     p.set_value(42);
18     for (auto& i : consumers) {
19         i.join();
20     }
21 }
```

- std::async 模板函数用于异步启动可调用实体（例如，函数或仿函数）

- 声明（使用默认启动策略）：

```
template <class Func, class... Args>
future<typename result_of<typename decay<Func>::type(
    typename decay<Args>::type...)>::type>
async(Func&& f, Args&&... args);
```

- 声明（带启动策略参数）：

```
template <class Func, class... Args>
future<typename result_of<typename decay<Func>::type(
    typename decay<Args>::type...)>::type>
async(launch policy, Func&& f, Args&&... args);
```

- 通过位掩码 std::launch 支持众多启动策略

- 如果设置了 async 位，则在新线程上执行

- 如果设置了 deferred 位，则在需要结果时在调用线程上执行

- 如果设置了多个位，实现可以在它们之间自由选择

- 在异步执行情况下，本质上创建 promise 以保存结果并返回关联的 future；启动线程以执行函数/仿函数，并在函数/仿函数返回时设置 promise

- 由 `async` 函数创建的 future 对象（即 `future` 和 `shared_future`）的行为与以其他方式创建的 future 对象略有不同

- 对于由 `async` 函数创建的 future 对象：如果 future 对象是引用其共享状态的*最后一个* future 对象，则 future 对象的析构函数将*阻塞*，直到与 future 对象关联的结果就绪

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

## 示例：Futures 和异常

```
1 #include <iostream>
2 #include <vector>
3 #include <cmath>
4 #include <future>
5 #include <stdexcept>
6
7 double squareRoot(double x) {
8     if (x < 0.0) {
9         throw std::domain_error(
10            "square root of negative number");
11     }
12     return std::sqrt(x);
13 }
14
15 int main() {
16     std::vector<double> values{1.0, 2.0, -1.0};
17     std::vector<std::future<double>> results;
18     for (auto x : values) {
19         results.push_back(std::async(squareRoot, x));
20     }
21     for (auto& x : results) {
22         try {
23             std::cout << x.get() << '\n';
24         } catch (const std::domain_error&) {
25             std::cout << "error\n";
26         }
27     }
28 }
```

- std::packaged_task 模板类为可调用实体（例如，函数或仿函数）提供包装器，使其返回值可通过 future 获取

- 声明：

```
template <class R, class... Args>
class packaged_task<R(Args...)>;
```

- 模板参数 R 和 Args 指定可调用实体的返回类型和参数

- 与 std::function 类似，但包装函数的返回值可通过 future 获取

- packaged task 常用作线程函数

- 可移动但*不可复制*

- get_future 成员获取与 packaged task 关联的 future

- get_future 只能调用*一次*

## 构造、析构和赋值

| 名称 | 描述 |
| --- | --- |
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| operator= | 移动赋值 |

## 其他函数

| 名称 | 描述 |
| --- | --- |
| valid | 检查任务对象当前是否与共享状态关联 |
| swap | 交换两个任务对象 |
| get_future | 获取与承诺结果关联的 future |
| operator() | 调用函数 |
| make_ready_at_thread_exit | 调用函数，确保结果仅在当前线程退出后才就绪 |
| reset | 重置共享状态，放弃之前存储的任何结果 |

## 示例：packaged_task

```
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

```
1 #include <iostream>
2 #include <cmath>
3 #include <thread>
4 #include <future>
5
6 double power(double x, double y) {
7     return std::pow(x, y);
8 }
9
10 int main() {
11     // invoke task in main thread
12     std::packaged_task<double(double, double)> task(power);
13     task(0.5, 2.0);
14     std::cout << task.get_future().get() << '\n';
15     // reset shared state
16     task.reset();
17     // invoke task in new thread
18     auto f = task.get_future();
19     std::thread t(std::move(task), 2.0, 0.5);
20     t.detach();
21     std::cout << f.get() << '\n';
22 }
```

## 第 3.4.9 节

## 原子操作

- 为了避免在线程间共享数据时发生数据竞争，通常需要采用同步机制（例如，使用互斥量）。

- 原子类型是提供对数据同步访问的另一种机制。

- 一个不可分割的操作被称为原子操作（即，任何其他操作的任何部分都不能与原子操作的任何部分交错）。

- 大多数处理器通过特殊机器指令支持原子内存操作。

- 原子内存操作不会导致撕裂读或撕裂写。

- 标准库提供以下类型以支持原子内存操作：
  - std::atomic_flag
  - std::atomic

- 这些类型为访问底层硬件的原子内存操作提供统一接口。

- 原子类型提供以下方面的保证：
  - 1 原子性；以及
  - 2 排序。

- 排序保证指定内存操作对线程可见的方式。

- 原子类型支持多种内存排序方案。

- 默认内存顺序为顺序一致性（std::memory_order_seq_cst）。

- 最初，仅考虑此默认值。

## std::atomic_flag 类

- `std::atomic_flag` 提供具有基本原子操作的标志

- 标志可以处于两种状态之一：设置（即 true）或清除（即 false）

- 标志的两个操作：
  - test and set：将状态设置为 true 并查询之前的状态
  - clear：将状态设置为 false

- 默认构造函数将标志初始化为未指定状态

- 不可移动且不可复制

- 实现定义的宏 `ATOMIC_FLAG_INIT` 可用于在（静态或自动）初始化中将标志设置为清除状态，使用形式为 "std::atomic_flag f = ATOMIC_FLAG_INIT;" 的语句

- 保证无锁

- 旨在用作更高级同步原语（例如自旋锁互斥量）的构建块

## 成员函数

| 成员名称 | 描述 |
| --- | --- |
| 构造函数 | 构造对象 |
| clear | 原子地将标志设置为 false |
| test_and_set | 原子地将标志设置为 true 并获取其先前的值 |

## 示例：次优自旋锁互斥量

```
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
        {std::lock_guard<SpinLockMutex> lock(m); ++counter;}
}

int main() {
    std::thread t1(doWork), t2(doWork);
    t1.join(); t2.join();
    std::cout << counter << '\n';
}
```

默认内存顺序是次优的（稍后将重新讨论）
