

## `std::condition_variable` 类

- `std::condition_variable` 类提供条件变量
- *不可移动* 和 *不可复制*
- `wait`、`wait_for` 和 `wait_until` 成员函数用于等待条件
- `notify_one` 和 `notify_all` 用于通知等待中的线程的条件
- 从 `wait` 唤醒时必须重新检查条件，因为：
  - 允许虚假唤醒
  - 在线程被通知到它唤醒并锁定 `mutex` 之间，另一个线程可能导致条件发生变化
- `notify_one`、`notify_all`、`wait`、`wait_for` 和 `wait_until` 允许并发调用
- `wait`、`wait_for` 和 `wait_until` 各自原子性地释放 `mutex` 并阻塞
- `notify_one` 和 `notify_all` 是原子的

## 成员类型

| 名称 | 描述 |
|---|---|
| `native_handle_type` | 底层条件变量实体的系统相关句柄类型 |

## 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| `operator= [deleted]` | 不可移动或复制 |

## 通知和等待成员函数

| 名称 | 描述 |
|---|---|
| notify_one | 通知一个等待线程 |
| notify_all | 通知所有等待线程 |
| wait | 阻塞当前线程直到被通知 |
| wait_for | 阻塞当前线程直到被通知或指定时长过去 |
| wait_until | 阻塞当前线程直到被通知或指定时间点到达 |

## 原生句柄成员函数

| 名称 | 描述 |
|---|---|
| native_handle | 获取与条件变量关联的原生句柄 |

## 示例：条件变量（IntStack）

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <mutex>
#include <condition_variable>

class IntStack {
public:
    IntStack() {};
    IntStack(const IntStack&) = delete;
    IntStack operator=(const IntStack&) = delete;
    int pop() {
        std::unique_lock<std::mutex> lock(m_);
        c_.wait(lock, [this]() { return !v_.empty(); });
        int x = v_.back();
        v_.pop_back();
        return x;
    }

    void push(int x) {
        std::lock_guard<std::mutex> lock(m_);
        v_.push_back(x);
        c_.notify_one();
    }

private:
    std::vector<int> v_;
    mutable std::mutex m_;
    mutable std::condition_variable c_; // not empty
};

constexpr int numIters = 1000;
IntStack s;

int main() {
    std::thread t1([]() {
        for (int i = 0; i < numIters; ++i) s.push(2 * i + 1);
    });
    std::thread t2([]() {
        for (int i = 0; i < numIters; ++i) std::cout << s.pop() << '\n';
    });
    t1.join(); t2.join();
}
```

- 使用 `std::condition_variable` 类时，等待操作必须使用 `std::unique_lock<std::mutex>` 类
- `std::condition_variable_any` 类允许使用任何互斥量类型（满足某些基本要求）
- `std::condition_variable_any` 类的接口与 `std::condition_variable` 类的接口相似
- 优先使用 `condition_variable` 而非 `condition_variable_any`，因为前者可能更高效

## 第 3.4.8 节

## Promise 和 Future

## Promise 和 Future

- promise 和 future 共同形成 *一次性* 通信通道，用于将计算结果（即值或异常）从一个线程传递到同一线程或另一个线程
- **承诺**：与将要产生的结果（即值或异常）关联的对象
- **未来**：通过该对象稍后可获取承诺结果
- **共享状态**：保存承诺结果以供通过未来对象访问（由承诺对象和相应的未来对象共享）
- 结果的生产者使用承诺对象将结果存储在共享状态中
- 消费者使用未来对象（对应承诺）从共享状态中检索结果

![](img/c86dde5803a22b036ed54d757bc4f205_804_0.png)

- promise 和 future 在单线程和多线程程序中都很有用
- 在单线程程序中，可能用于将异常传播到程序的另一部分
- 在多线程程序中，经常需要异步执行一些计算，然后在结果准备好时稍后获取结果
- 需要生产和消费结果的线程之间进行同步
- 消费结果的线程必须等待直到结果可用
- 访问线程间共享的结果时必须避免数据竞争
- 这种同步可以通过 promise 和 future 实现

## `std::promise` 模板类

- `std::promise` 提供对 promise-future 共享状态的访问，用于写入结果
- 声明：
  - `template <class T> class promise;`
- T 是与 promise 关联的结果类型（可以是 void）
- 可移动但 *不可复制*
- `set_value` 成员函数将结果设置为特定值
- `set_exception` 成员函数将结果设置为异常
- 结果只能设置 *一次*
- `get_future` 成员函数检索与 promise 关联的 future
- `get_future` 只能调用 *一次*
- 如果在设置关联结果之前销毁 promise 对象，则尝试从相应的 `future` 对象检索结果时会抛出 `std::future_error` 异常

## 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| operator= | 移动赋值 |

## 其他函数

| 名称 | 描述 |
|---|---|
| swap | 交换两个 promise 对象 |
| get_future | 获取与承诺结果关联的 future |
| set_value | 将结果设置为指定值 |
| set_value_at_thread_exit | 将结果设置为指定值，但仅在线程退出时传递通知 |
| set_exception | 将结果设置为指定异常 |
| set_exception_at_thread_exit | 将结果设置为指定异常，但仅在线程退出时传递通知 |

- `std::future` 提供对 promise-future 共享状态的访问，用于读取结果
- 声明：
  ```
  template <class T> class future;
  ```
- T 是与 future 关联的结果类型（可以是 `void`）
- 可移动但 *不可复制*
- `get` 成员函数检索结果，如果结果尚未可用则阻塞
- `get` 只能调用 *一次*
- `wait` 成员函数等待结果可用，但不实际检索结果

## 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| operator= | 移动赋值 |

## 其他函数

| 名称 | 描述 |
|---|---|
| share | 将共享状态转移到 shared_future 对象 |
| get | 获取结果 |
| valid | 检查 future 对象是否引用共享状态 |
| wait | 等待结果可用 |
| wait_for | 等待结果可用或时长过期 |
| wait_until | 等待结果可用或时间点到达 |

```cpp
#include <future>
#include <thread>
#include <iostream>
#include <utility>

double computeValue() {
    return 42.0;
}

void produce(std::promise<double> p) {
    // write result to promise
    p.set_value(computeValue());
}

int main() {
    std::promise<double> p;
    auto f = p.get_future(); // save future before move
    std::thread producer(produce, std::move(p));
    std::cout << f.get() << '\n';
    producer.join();
}
```

- `std::shared_future` 与 future 类似，但对象可以复制
- 可以通过使用 future 类的 share 成员函数将 future 对象的内容转移到 shared_future 对象来获取 shared_future 对象
- shared_future 是 *可复制* 的（与 future 不同）
- 允许多个线程等待相同的结果（与 shared_future 对象关联）
- get 成员可以调用多次

