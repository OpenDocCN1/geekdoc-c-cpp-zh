

- 从可编程性角度来看，SC极其理想，因为它允许人们轻松推理多线程程序的行为。
- 不幸的是，如前所述，SC排除了几乎所有有用的编译器优化和硬件优化。
- 事实证明，如果我们取消所有内存操作必须是原子的要求，并将程序限制为无数据竞争，则可以提供SC，同时仍允许大多数编译器和硬件优化。
- 这一观察是所谓SC-DRF内存模型的动机。
- 针对无数据竞争程序的顺序一致性（SC-DRF）模型仅为无数据竞争的程序提供SC。
- 无数据竞争约束并不过分沉重，因为数据竞争无论如何可能会导致错误。
- 几种编程语言已将SC-DRF作为其内存模型的基础，包括C++、C和Java。

- C++编程语言在其默认内存模型中采用*SC-DRF*模型。
- 同样，使用SC-DRF模型时，程序的行为就像其执行是顺序一致的，前提是程序是无数据竞争的。
- 还支持其他（更宽松的）内存模型。
- 对于某些内存访问，如果需要，可以覆盖默认（即SC-DRF）内存模型。
- 执行不是无数据竞争的程序会导致*未定义行为*。

## 第3.4.4节

### 线程管理

- `std::thread` 类提供创建新执行线程、等待线程完成以及执行其他操作来管理和查询线程状态的手段
- 线程对象可能与执行线程相关联，也可能不相关联
- 与线程相关联的线程对象称为可连接的
- 默认构造函数创建不可连接的线程对象
- 也可以通过提供可调用实体（例如函数或仿函数）及参数（如果有）来构造线程对象，从而导致新线程调用可调用实体
- 线程函数提供参数的副本，因此必须使用像 `std::reference_wrapper` 这样的引用包装器类来实现引用语义
- 线程类可移动但不可复制
- 每个线程对象都有ID
- 可连接线程对象的ID是唯一的
- 所有不可连接线程对象都有相同的ID，与每个可连接线程对象的ID不同

- join操作等待线程对象的线程完成执行，并导致对象变为不可连接
- detach操作将线程与线程对象分离（允许线程继续独立执行），并导致对象变为不可连接
- 将线程对象用于移动操作的源会导致对象变为不可连接
- 如果在调用析构函数时线程对象可连接，则抛出异常
- hardware_concurrency成员函数返回可以同时运行的硬件线程数量（如果未定义良好则返回零）
- 线程创建和join操作建立synchronizes-with关系（稍后讨论）

### 成员类型

| 成员名称 | 描述 |
|---|---|
| id | 线程ID类型 |
| native_handle_type | 底层线程实体的系统相关句柄类型 |

### 构造、析构和赋值

| 成员名称 | 描述 |
|---|---|
| constructor | 构造线程（重载） |
| destructor | 销毁线程 |
| operator= | 移动赋值线程 |

### 成员函数

| 成员名称 | 描述 |
|---|---|
| joinable | 检查线程是否可连接 |
| get_id | 获取线程ID |
| native_handle | 获取线程的原生句柄 |
| hardware_concurrency (static) | 获取硬件支持的并发线程数量 |
| join | 等待线程执行完毕 |
| detach | 允许线程独立执行 |
| swap | 交换线程 |

```cpp
#include <iostream>
#include <thread>

void hello()
{
    std::cout << "Hello World!\n";
}

int main()
{
    std::thread t(hello);
    t.join();
}
```

```cpp
#include <iostream>
#include <thread>

int main()
{
    std::thread t([](){
        std::cout << "Hello World!\n";
    });
    t.join();
}
```

```cpp
#include <iostream>
#include <thread>

void doWork(int i, int j)
{
    std::cout << i << ' ' << j << '\n';
}

int main()
{
    int i = 42;
    std::thread t1(doWork, i, 1);
    t1.join();
}
```

### 示例：线程函数参数传递（引用语义）

```cpp
#include <iostream>
#include <vector>
#include <functional>
#include <thread>

void doWork(const std::vector<int>& v)
{
    for (auto i : v) {
        std::cout << i << '\n';
    }
}

int main()
{
    std::vector<int> v{1, 2, 3, 4};

    // copy semantics
    std::thread t1(doWork, v);
    t1.join();

    // reference semantics
    std::thread t2(doWork, std::ref(v));
    t2.join();
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>
#include <thread>

void doWork(std::vector<int>&& v)
{
    for (auto i : v) {
        std::cout << i << '\n';
    }
}

int main()
{
    std::vector<int> v{1, 2, 3, 4};

    // move semantics
    std::thread t1(doWork, std::move(v));
    t1.join();
}
```

```cpp
#include <thread>
#include <iostream>
#include <utility>

// Return a thread that prints a greeting message.
std::thread makeThread() {
    return std::thread([](){
        std::cout << "Hello World!\n";
    });
}

// Return the same thread that was passed as an argument.
std::thread identity(std::thread t) {
    return t;
}

int main() {
    std::thread t1(makeThread());
    std::thread t2(std::move(t1));
    t1 = std::move(t2);
    t1 = identity(std::move(t1));
    t1.join();
}
```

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

| 名称 | 描述 |
| :--- | :--- |
| `get_id` | 获取当前线程的ID |
| `yield` | 建议重新调度当前线程以允许其他线程运行 |
| `sleep_for` | 阻塞当前线程执行至少指定的持续时间 |
| `sleep_until` | 阻塞当前线程执行直到达到指定时间 |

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
    std::thread t([](){
        // call func from secondary thread
        func();
    });
    // call func from main thread
    func();
    t.join();
}
```

### 线程本地存储

- 线程存储持续时间：对象在线程中首次使用前初始化，如果构造，则在线程退出时销毁
- 每个线程都有对象的自己的实例
- 只有声明为thread_local的对象才具有这种存储持续时间
- thread_local对块作用域变量隐含static
- thread_local可以与static或extern一起出现以调整链接
- 示例：

```cpp
thread_local int counter = 0;
static thread_local int x = 0;
thread_local int y;

void func() {
    thread_local int counter = 0;
    // equivalent to:
    // static thread_local int counter = 0;
}
```

