

## 共享锁定函数

| 名称 | 描述 |
| :--- | :--- |
| lock_shared | 获取互斥量的共享所有权，如果不可用则阻塞 |
| try_lock_shared | 尝试获取互斥量的共享所有权，不阻塞 |
| unlock_shared | 释放互斥量的共享所有权 |

## 其他函数

| 名称 | 描述 |
| :--- | :--- |
| native_handle | 获取底层互斥量实体的句柄 |

## std::shared_lock 模板类

- std::shared_lock 是用于共享互斥量的 RAII 类

- 声明:

```
template <class T> class shared_lock;
```

- 模板参数 T 指定互斥量的类型（例如，std::shared_mutex 或 std::shared_timed_mutex）

- 接口与 std::unique_lock 类似，但使用共享锁定

- 构造函数可选择性地获取互斥量

- 在对象生命周期内可以多次获取和释放互斥量

- 如果持有互斥量，析构函数会释放它

- 所有操作都映射到共享锁定原语（例如，lock 映射到 lock_shared，unlock 映射到 unlock_shared）

- 对于共享互斥量的独占锁定，可以使用 std::unique_lock 和 std::lock_guard

## 示例: std::shared_mutex

```
1 #include <thread>
2 #include <mutex>
3 #include <iostream>
4 #include <vector>
5 #include <shared_mutex>
6 
7 std::mutex coutMutex;
8 int counter = 0;
9 std::shared_mutex counterMutex;
10 
11 void writer() {
12     for (int i = 0; i < 10; ++i) {
13     {
14         std::lock_guard lock(counterMutex);
15         ++counter;
16     }
17     std::this_thread::sleep_for(std::chrono::milliseconds(100));
18     }
19 }
20 
21 void reader() {
22     for (int i = 0; i < 100; ++i) {
23     int c;
24     {
25         std::shared_lock lock(counterMutex);
26         c = counter;
27     }
28     {
29         std::lock_guard lock(coutMutex);
30         std::cout << std::this_thread::get_id() << ' ' << c << '\n';
31     }
32     std::this_thread::sleep_for(std::chrono::milliseconds(10));
33     }
34 }
35 
36 int main() {
37     std::vector<std::thread> threads;
38     threads.emplace_back(writer);
39     for (int i = 0; i < 16; ++i) threads.emplace_back(reader);
40     for (auto& t : threads) t.join();
41 }
```

## std::shared_timed_mutex 类

- std::shared_timed_mutex 类提供共享互斥量

- shared_timed_mutex 接口与 shared_mutex 类似，但允许获取互斥量时设置超时

- 添加 try_lock_for 和 try_lock_until 成员函数，以尝试在超时前获取互斥量的独占所有权

- 添加 try_lock_shared_for 和 try_lock_shared_until 成员函数，以尝试在超时前获取互斥量的共享所有权

```
#include <thread>
#include <mutex>
#include <iostream>
#include <vector>
#include <shared_mutex>

std::mutex coutMutex;
int counter = 0;
std::shared_timed_mutex counterMutex;

void writer() {
    for (int i = 0; i < 10; ++i) {
        std::lock_guard lock(counterMutex);
        ++counter;
    }
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
}

void reader() {
    for (int i = 0; i < 100; ++i) {
        int c;
        {
            std::shared_lock lock(counterMutex);
            c = counter;
        }
        {
            std::lock_guard lock(coutMutex);
            std::cout << std::this_thread::get_id() << ' ' << c << '\n';
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
}

int main() {
    std::vector<std::thread> threads;
    threads.emplace_back(writer);
    for (int i = 0; i < 16; ++i) threads.emplace_back(reader);
    for (auto& t : threads) t.join();
}
```

- 有时可能希望在多线程执行的代码中仅执行一次某个操作

- 可以通过使用 std::once_flag 类型配合 std::call_once 模板函数来实现

- std::once_flag 类表示用于跟踪操作是否已执行的标志

- std::call_once 的声明:

```
template <class Callable, class... Args>
void call_once(std::once_flag& flag, Callable&& f,
               Args&&... args);
```

- std::call_once 根据标志对象的值仅调用 f 一次

- f 的第一次调用保证在任何线程从 call_once 返回之前完成

- 对于动态生成对象的一次性初始化很有用

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <mutex>

std::once_flag flag;

void worker(int id) {
    std::call_once(flag, [id]() {
       // This code will be invoked only once.
       std::cout << "first: " << id << '\n';
    });
}

int main() {
    std::vector<std::thread> threads;
    for (int i = 0; i < 16; ++i) {
        threads.emplace_back(worker, i);
    }
    for (auto& t : threads) {
        t.join();
    }
}
```

## 示例: 一次性初始化

```
#include <vector>
#include <thread>
#include <mutex>
#include <cassert>
#include <memory>

std::unique_ptr<int> value;
std::once_flag initFlag;

void initValue() {value = std::make_unique<int>(42);}

const int& getValue() {
    std::call_once(initFlag, initValue);
    return *value.get();
}

void doWork() {
    const int& v = getValue();
    assert(v == 42);
    // ...
}

int main() {
    std::vector<std::thread> threads;
    for (int i = 0; i < 4; ++i)
        {threads.emplace_back(doWork);}
    for (auto& t : threads) {t.join();}
}
```

- 静态局部对象的初始化是线程安全的

- 对象在控制首次通过其声明时进行初始化

- 初始化完成后，对象被视为已初始化

- 如果在对象正在初始化时，控制并发进入其声明，则并发执行将等待初始化完成

- 如下代码是线程安全的:

```cpp
const std::string& meaningOfLife() {
    static const std::string x("42");
    return x;
}
```

## 第 3.5.7 节

## 条件变量

- 在并发程序中，线程常常需要 *等待特定事件发生*（例如，I/O 已完成或数据可用）。

- 让线程 *反复检查* 事件是否发生可能 *效率低下*（即，可能浪费处理器资源）。

- 通常更好的做法是让线程阻塞，并在感兴趣的事件发生后才恢复执行。

- *条件变量* 是一种同步原语，允许线程 *通过阻塞等待*，直到特定条件发生。

- 条件变量对应于某个感兴趣的事件。

- 想要等待事件的线程，在条件变量上执行 *等待操作*。

- 想要通知一个或多个等待线程事件的线程，在条件变量上执行 *信号操作*。

- 然而，当被信号的线程恢复时，被信号的条件不一定为真（必须重新检查），因为另一个线程可能导致条件发生变化。

## std::condition_variable 类

- `std::condition_variable` 类提供条件变量

- *不可移动* 且 *不可复制*

- `wait`、`wait_for` 和 `wait_until` 成员函数用于等待条件

- `notify_one` 和 `notify_all` 用于向等待的线程发送条件信号

- 从等待中唤醒时必须重新检查条件，因为：

- 允许虚假唤醒

- 在线程被信号与其唤醒并锁定互斥量之间，另一个线程可能导致条件发生变化

- `notify_one`、`notify_all`、`wait`、`wait_for` 和 `wait_until` 允许并发调用

- `wait`、`wait_for` 和 `wait_until` 各自会原子性地释放互斥量并阻塞

- `notify_one` 和 `notify_all` 是原子性的

## 成员类型

| 名称 | 描述 |
| --- | --- |
| `native_handle_type` | 底层条件变量实体的系统相关句柄类型 |

## 构造、析构和赋值

| 名称 | 描述 |
| --- | --- |
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| `operator= [deleted]` | 不可移动或不可复制 |

