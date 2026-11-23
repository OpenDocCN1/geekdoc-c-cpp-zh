

![](img/54b594caaf7430c479dc1b5dd490a4e6_830_0.png)

图 22-1

当然，并非总是可以将问题拆分为可以相互独立并行执行的部分。但通常至少可以部分并行化，从而带来性能提升。

多线程编程中一个困难的部分是并行化你的算法，这高度依赖于你的算法类型。其他困难的部分是防止竞态条件和死锁。这些将在下一节中讨论。

## 竞态条件和死锁

当多个线程想要读取/写入共享内存位置时，可能会发生竞态条件。例如，假设你有一个共享变量，一个线程递增该值，而另一个线程递减它。递增和递减值意味着需要从内存中检索当前值，对其递增或递减，然后将其存回内存。在旧架构上，例如 PDP-11 和 VAX，这曾使用原子的 INC 处理器指令实现。在多核 x86 处理器上，INC 指令不再是原子的，这意味着 CPU 可能在该操作过程中执行其他指令，这可能导致代码检索到错误的值。

下表显示当递增在递减开始之前执行完成时的结果，并假设初始值为 1：

| 线程 1（递增） | 线程 2（递减） |
| :--- | :--- |
| 加载值（value = 1） | |
| 递增值（value = 2） | |
| 存储值（value = 2） | |
| | 加载值（value = 2） |
| | 递减值（value = 1） |
| | 存储值（value = 1） |

最终存储在内存中的值是 1。当递减线程在递增线程开始之前完成时，最终值也是 1，如下表所示：

| 线程 1（递增） | 线程 2（递减） |
|---|---|
| | 加载值（value = 1） |
| | 递减值（value = 0） |
| | 存储值（value = 0） |
| 加载值（value = 0） | |
| 递增值（value = 1） | |
| 存储值（value = 1） | |

然而，当指令在 CPU 上交错时，结果不同：

| 线程 1（递增） | 线程 2（递减） |
|---|---|
| 加载值（value = 1） | |
| 递增值（value = 2） | |
| | 加载值（value = 1） |
| | 递减值（value = 0） |
| 存储值（value = 2） | |
| | 存储值（value = 0） |

在这种情况下，最终结果是 0。换句话说，递增操作的效果丢失了。这就是竞态条件。

> 为防止竞态条件，请尝试设计你的程序，使多个线程不需要读取或写入共享内存位置。你也可以使用本章后面互斥部分中描述的同步方法，或者如果可能，使用下一节中描述的原子操作。

如果你选择使用同步方法（例如互斥）来解决竞态条件，你可能会遇到多线程编程中的另一个常见问题：死锁。死锁是线程无限期阻塞，因为它们正在等待获取当前被其他阻塞线程锁定的资源的访问权限。

例如，假设你有两个线程和两个资源，A 和 B。两个线程都需要对两个资源加锁，但它们获取锁的顺序不同。下表以伪代码显示了这种情况：

| 线程 1 | 线程 2 |
|---|---|
| 锁定 A | 锁定 B |
| 锁定 B | 锁定 A |
| // ... 计算 | // ... 计算 |
| 释放 B | 释放 A |
| 释放 A | 释放 B |

现在，想象两个线程中的代码按以下顺序执行：

- 线程 1：锁定 A
- 线程 2：锁定 B
- 线程 1：锁定 B（等待，因为锁被线程 2 持有）
- 线程 2：锁定 A（等待，因为锁被线程 1 持有）

两个线程现在都在无限期等待，出现死锁情况。图 22-2 以图形方式展示了这种死锁情况。线程 1 持有资源 A 的锁，并正在等待获取资源 B 的锁。线程 2 持有资源 B 的锁，并正在等待获取资源 A 的锁。

在此图形表示中，你看到一个描绘死锁情况的循环。两个线程都将无限期等待，除非你在程序中包含机制来打破这种死锁。一种可能的解决方案是尝试在一定时间内获取资源的锁。如果在一定时间间隔内无法获得锁，线程停止等待并可能释放它当前持有的其他锁。然后线程可能会休眠一小段时间，稍后再次尝试获取它需要的所有资源。这种方法可能会给其他线程提供获取必要锁并继续执行的机会。这种方法是否有效，很大程度上取决于你的特定死锁情况。

![](img/54b594caaf7430c479dc1b5dd490a4e6_832_0.png)

与使用前一段中描述的变通方法相比，你应该尝试完全避免任何可能的死锁情况。如果你需要获取多个锁，推荐的方法是使用本节后面互斥部分中描述的标准 `std::lock()` 或 `std::try_lock()` 方法。这些方法将获取或尝试获取多个资源的锁，并尽力防止死锁。

## 原子操作库

C++11 引入了可以对其应用原子操作的原子类型。这些允许原子访问，这意味着允许在没有额外同步的情况下进行并发读取和写入。读取永远不会导致未定义行为。

上一节中给出的递增竞态条件示例可以通过使用原子类型来解决。例如，以下代码不是线程安全的，并可能显示如前面解释的竞态条件行为：

```cpp
int counter = 0; // Global variable
...
++counter; // Executed in multiple threads
```

要在不显式使用任何锁的情况下使其线程安全，请使用原子类型：

```cpp
atomic<int> counter(0); // Global variable
...
++counter; // Executed in multiple threads
```

你需要包含 `<atomic>` 头文件才能使用这些原子类型。标准定义了以下命名整数原子类型：

| 命名原子类型 | 等效原子类型 | 整数类型 |
|---|---|---|
| atomic_char | atomic<char> | char |
| atomic_schar | atomic<signed char> | signed char |
| atomic_uchar | atomic<unsigned char> | unsigned char |
| atomic_short | atomic<short> | short |
| atomic_ushort | atomic<unsigned short> | unsigned short |
| atomic_int | atomic<int> | int |
| atomic_uint | atomic<unsigned int> | unsigned int |
| atomic_long | atomic<long> | long |
| atomic_ulong | atomic<unsigned long> | unsigned long |
| atomic_llong | atomic<long long> | long long |
| atomic_ullong | atomic<unsigned long long> | unsigned long long |
| atomic_char16_t | atomic<char16_t> | char16_t |
| atomic_char32_t | atomic<char32_t> | char32_t |
| atomic_wchar_t | atomic<wchar_t> | wchar_t |

## 原子类型示例

本节解释了为什么你应该使用原子类型。假设你有一个名为 `func()` 的函数，它在循环中递增作为引用参数给定的整数：

```cpp
void func(int& counter)
{
    for (int i = 0; i < 10000; ++i) {
        ++counter;
    }
}
```

代码片段来自 atomic/inc_func_non_atomic.cpp

现在，你希望并行运行多个线程，全部执行这个 `func()` 函数。如果不使用原子类型而天真地实现这一点，你会引入竞态条件。以下 `main()` 函数使用在 `<thread>` 头文件中定义的 `std::thread` 类启动多个线程。线程类的构造函数需要一个指向在新线程中执行的函数的指针，以及函数的参数。在启动 10 个线程后，`main()` 函数通过对每个线程调用 `join()` 等待所有线程完成。此时如何使用 `std::thread` 和 `join()` 的细节并不重要，本章后面将讨论。

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <functional>
int main()
{
    int counter = 0;
    std::vector<std::thread> threads;
    for (int i = 0; i < 10; ++i) {
        threads.push_back(std::thread(func, std::ref(counter)));
    }
    for (auto& t : threads) {
        t.join();
    }
    std::cout << "Result = " << counter << std::endl;
    return 0;
}
```

代码片段来自 atomic/inc_func_non_atomic.cpp

由于 `func()` 将整数递增 10,000 次，而 `main()` 启动 10 个后台线程，每个线程都执行 `func()`，预期结果是 100,000。如果你多次执行此程序，可能会得到以下输出：

```
Result = 86044
Result = 100000
Result = 99726
Result = 90780
Result = 100000
```

