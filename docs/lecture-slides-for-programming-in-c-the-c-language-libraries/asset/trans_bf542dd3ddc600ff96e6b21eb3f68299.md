

## 示例：放宽模型

```cpp
#include <atomic>
#include <thread>
#include <cassert>

std::atomic<int> x, y, c;

void w_x() { x.store(1, std::memory_order_relaxed); }

void w_y() { y.store(1, std::memory_order_relaxed); }

void r_xy() {
    while (!x.load(std::memory_order_relaxed)) {}
    if (y.load(std::memory_order_relaxed)) {++c;}
}

void r_yx() {
    while (!y.load(std::memory_order_relaxed)) {}
    if (x.load(std::memory_order_relaxed)) {++c;}
}

int main() {
    x = 0; y = 0; c = 0;
    std::thread t1(w_x), t2(w_y), t3(r_xy), t4(r_yx);
    t1.join(); t2.join(); t3.join(); t4.join();
    assert(c != 0); // assertion can fail
}
```

断言可能失败：一个线程看到 x 或 y 非零并不意味着另一个线程也看到相同的值

## 示例：盲事件计数器

```cpp
#include <vector>
#include <iostream>
#include <thread>
#include <atomic>

std::atomic<unsigned long long> counter(0);

void doWork() {
    for (long i = 0; i < 100'000L; ++i) {
        counter.fetch_add(1, std::memory_order_relaxed);
    }
}

int main() {
    std::vector<std::thread> workers;
    for (int i = 0; i < 10; ++i) {
        workers.emplace_back(doWork);
    }
    for (auto& t : workers) {
        t.join();
    }
    std::cout << "counter " << counter << '\n';
}
```

- fetch_add 可以使用 *放宽* 顺序，因为只是*盲目*地递增计数器（即，不基于计数器的值采取行动）
- 线程 join 操作提供同步，以确保输出时读取计数器的期望值

```cpp
#include <vector>
#include <thread>
#include <atomic>
#include <chrono>

std::atomic<bool> done;

void doWork() {
    while (!done.load(std::memory_order_relaxed)) {
        // do something here
    }
}

int main() {
    std::vector<std::thread> workers;
    done.store(false, std::memory_order_relaxed); // I hope? ;)
    for (int i = 0; i < 16; ++i) {
        workers.emplace_back(doWork);
    }

    std::this_thread::sleep_for(std::chrono::seconds(5));
    done = true; // not relaxed

    for (auto& t : workers) {
        t.join();
    }
}
```

- done.store 可以是放宽的，因为来自线程创建的同步
- done.load 可以是放宽的，因为顺序不重要；不同的顺序就好像其他线程以不同速度运行
- 对 done 的赋值必须是顺序一致的，以防止赋值浮过 join。（由于单线程优化）

- shared_ptr 的拷贝构造函数（递增引用计数）大致如下：

```cpp
// ...
controlBlockPtr = other->controlBlockPtr;
controlBlockPtr->refCount.fetch_add(1,
std::memory_order_relaxed);
// ...
```

- shared_ptr 的析构函数（递减引用计数）大致如下：

```cpp
// ...
if (!controlBlockPtr->refCount.fetch_sub(1,
std::memory_order_acq_rel)) {
    delete controlBlockPtr;
}
// ...
```

- 递增操作可以使用放宽顺序，因为没有基于引用计数值采取任何操作。
- 递减操作需要使用获取-释放顺序，以便递减不能浮动，并且执行删除的线程看到数据的正确视图（所有递减形成同步链）。

## 内存操作的释放语义

- 释放语义是一种只能应用于写入内存的操作的属性（即，读-修改-写操作或普通写入）。
- 具有释放语义的写操作称为写释放。
- 写释放操作 W 不能与程序顺序中位于 W 之前的任何读或写操作重新排序（即，内存操作不能从 W 之前移动到 W 之后）。
- 释放语义一词源自互斥锁。
- 在互斥锁的上下文中，互斥锁释放操作之前的操作（即临界区中的操作）不得移动到互斥锁释放操作之后，因为互斥锁释放操作之后的操作不受互斥锁保护。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1097_0.png)

- 获取语义是一种只能应用于*从内存读取*的操作的属性（即，读-修改-写操作或普通读取）。
- 具有获取语义的读操作称为*读获取*。
- 读获取操作 R 不能与程序顺序中位于 R *之后*的任何读或写操作重新排序（即，内存操作不能从 R 之后移动到 R 之前）。
- 获取语义一词源自互斥锁。
- 在互斥锁的上下文中，互斥锁获取操作之后的操作（即临界区中的操作）不得移动到互斥锁获取操作之前，因为互斥锁获取操作之前的操作不受互斥锁保护。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1098_0.png)

- 对原子对象 M 由释放操作 A 牵头的释放序列是 M 的修改顺序中副作用的最长连续子序列，其中第一个操作是 A，且每个后续操作
  - 由执行 A 的同一线程执行，或
  - 是原子读-修改-写操作。

## 释放序列示例

```cpp
1 #include <thread>
2 #include <atomic>
3 #include <cassert>
4
5 int x = 0;
6 std::atomic<int> y(0);
7
8 int main() {
9   std::thread t1([]() {
10    x = 42;
11    y.store(1, std::memory_order_release); // A
12    y.store(2, std::memory_order_relaxed); // B
13  });
14  std::thread t2([]() {
15    int r;
16    while ((r = y.load(std::memory_order_acquire)) // C
17     < 2) {}
18    assert(x == 42);
19  });
20  t1.join();
21  t2.join();
22 }
```

- A 和 B 中对 y 的存储构成由 A 中的存储牵头的释放序列
- 当 while 循环终止时，C 中的加载将读取由 B 中的存储写入的值（而不是 A 中的存储）
- A 与 C 同步，因为 C 读取由 A 牵头的释放序列中的值
- 断言不会失败，因为 A 在 C 之前发生

## 内存栅栏

- 一个**内存栅栏**（也称为**内存屏障**）是一个操作，它导致处理器和编译器对栅栏操作之前和之后发出的内存操作强制执行*顺序约束*。
- 栅栏之前的某些类型的内存操作保证不会与栅栏之后的某些类型的内存操作重新排序。
- 栅栏在某些情况下还可能引入*同步与*关系。
- 一个**获取栅栏**防止栅栏之后（按程序顺序）的任何*读或写*操作与栅栏之前（按程序顺序）的任何*读*操作重新排序。（也就是说，栅栏后的内存操作不能移动到栅栏前的任何读操作之前。）
- 一个**释放栅栏**防止栅栏之前（按程序顺序）的任何*读或写*操作与栅栏之后（按程序顺序）的任何*写*操作重新排序。（也就是说，栅栏前的内存操作不能移动到栅栏后的任何写操作之后。）
- 栅栏*不是*释放或获取操作，因为它不读取/写入内存。

- 内存栅栏可以通过函数插入
  - std::atomic_thread_fence
- 声明：
  ```cpp
  void atomic_thread_fence(std::memory_order order)
  noexcept;
  ```
- 如果 order 是 std::memory_order_relaxed，则无效
- 如果 order 是 std::memory_order_acquire 或
  std::memory_order_consume，则为获取栅栏
- 如果 order 是 std::memory_order_release，则为释放栅栏
- 如果 order 是
  std::memory_order_acq_rel，则既是获取栅栏也是释放栅栏
- 如果 order 是
  std::memory_order_seq_cst，则为顺序一致的获取和释放栅栏

- **释放栅栏和获取栅栏。** 释放栅栏 A 与获取栅栏 B 同步，如果存在原子操作 X 和 Y，两者都对某个原子对象 M 操作，使得 A 在 X 之前排序，X 修改 M，Y 在 B 之前排序，并且 Y 读取 X 写入的值或 X 如果是释放操作将牵头的假设释放序列中任何副作用写入的值。

- **释放栅栏和获取操作。** 释放栅栏 A 与对原子对象 M 执行获取操作的原子操作 B 同步，如果存在原子操作 X，使得 A 在 X 之前排序，X 修改 M，并且 B 读取 X 写入的值或 X 如果是释放操作将牵头的假设释放序列中任何副作用写入的值。

- **释放操作和获取栅栏。** 对原子对象 M 执行释放操作的原子操作 A 与获取栅栏 B 同步，如果存在 M 上的某个原子操作 X，使得 X 在 B 之前排序并读取 A 写入的值或 A 牵头的释放序列中任何副作用写入的值。

