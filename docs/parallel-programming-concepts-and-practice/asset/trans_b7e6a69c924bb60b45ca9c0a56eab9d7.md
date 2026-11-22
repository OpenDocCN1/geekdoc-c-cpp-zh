

在以下内容中，我们将改进用于计算全对矩阵 $\Delta$ 的静态块循环方法，以动态选择行块，直至耗尽所有行列表。这是通过全局可访问的变量 `global_lower` 实现的，它表示当前正在处理的块的第一行。每当一个线程没有工作可做时，它会读取 `global_lower` 的值，随后将其增加块大小 $c$，最后处理该块的相应行。如果 `global_lower` 大于或等于待处理行数 $m$，则所有线程终止。但是，我们必须意识到全局变量在所有线程之间共享，这可能导致在按 $c$ 增加时出现竞态条件。因此，我们必须确保对 `global_lower` 的访问是互斥的，以保证结果正确。

C++11 提供了一种机制，以互斥方式将临界区的执行限制在某个线程中：即所谓的 **互斥量**。互斥量可以由特定线程锁定，即后续代码片段只能由发出请求的线程执行，直到互斥量被释放。在被锁定期间，互斥量不能被其他线程锁定或解锁，其他线程必须等待其释放，从而导致线程的隐式同步。通俗地说，互斥量用于在并行上下文中将某些代码部分串行化，以确保对共享信息的安全操作。互斥量在 mutex 头文件中定义。基本上，你所要做的就是定义一个全局可访问的互斥量并在线程中使用它：

```cpp
#include <mutex>
std::mutex mutex;

// to be called by threads
void some_function(...) {
    mutex.lock();
    // this region is only processed by one thread at a time
    mutex.unlock();
} // this region is processed in parallel
```

请注意，你应始终解锁已锁定的互斥量以避免死锁。C++11 提供了一个方便的包装器 `std::lock_guard`，它锁定特定作用域并在离开时自动处理释放：

```cpp
#include <mutex>
std::mutex mutex;

// to be called by threads
void some_function(...) {
    {
    // here we acquire the lock
    std::lock_guard<std::mutex> lock_guard(mutex);
    // this region is locked by the mutex
    } // <- here we release the lock
} // this region is processed in parallel
```

清单 4.16 展示了如何为块实现动态分配策略。我们从第 15–16 行中互斥量和共享全局计数器 `global_lower` 的声明开始。在此处定义两者至关重要，以便能够在第 18 行由闭包 `dynamic_block_cyclic` 捕获它们。在 lambda 内部，我们在 while 循环（第 24 行）中迭代探测值 `lower`（它编码了待处理块的第一个索引），直到不再有块为止。`lower` 的实际值从全局计数器 `global_lower`（第 29 行）逐步读取，随后在锁定作用域（第 27–32 行）内按 $c$ 增加（第 30 行）。闭包的其余部分与前一小节中的静态变体几乎相同。唯一的例外是闭包 `dynamic_block_cyclic` 的参数中缺少线程标识符 `id`，它不再需要（第 18 行和第 60 行）。

```cpp
#include <mutex> // std::mutex, std::lock_guard

template <
    typename index_t,
    typename value_t>
void dynamic_block_cyclic(
    std::vector<value_t>& mnist,
    std::vector<value_t>& all_pair,
    index_t rows,
    index_t num_threads=64,
    index_t chunk_size=64/sizeof(value_t)) {
    // declare mutex and current lower index
    std::mutex mutex;
    index_t global_lower = 0;

    auto dynamic_block_cyclic = [&] () -> void {
        // assume we have not done anything
        index_t lower = 0;

        // while there are still rows to compute
        while (lower < rows) {
            // update lower row with global lower row
            {
                std::lock_guard<std::mutex> lock_guard(mutex);
                lower = global_lower;
                global_lower += chunk_size;
            } // here we release the lock

            // compute the upper border of the block (exclusive)
            const index_t upper = std::min(lower+chunk_size, rows);

            // for all entries below the diagonal (i>j)
            for (index_t i = lower; i < upper; i++) {
                for (index_t j = 0; j < i; j++) {
                    // compute squared Euclidean distance
                    value_t accum = 0;
                    for (index_t k = 0; k < cols; k++) {
                        value_t residue = mnist[i*cols+k] - mnist[j*cols+k];
                        accum += residue * residue;
                    }
                    // write Delta[i][j] = Delta[j][i]
                    all_pair[i*rows+j] = all_pair[j*rows+i] = accum;
                }
            }
        };
    // business as usual
    std::vector<std::thread> threads;
    for (index_t id = 0; id < num_threads; id++)
        threads.emplace_back(dynamic_block_cyclic);
    for (auto& thread : threads)
        thread.join();
}
```

清单 4.16：使用动态块循环分布的全对矩阵模板。

在双路至强 Xeon E5-2683 v4 CPU（2 x 16 物理核心 + 超线程）上使用 64 个软件线程执行时，我们根据块大小 $c$ 获得了以下执行时间和加速比（10 次运行的平均值）。前一小节中的顺序基线实现计算结果耗时 30 分钟。静态块循环分布的结果取自前一小节。

| 模式 | 块大小 c | 1 | 4 | 16 | 64 | 256 | 1024 |
|---|---|---|---|---|---|---|---|
| 静态 | 时间（秒） | 44.6 | 45.0 | 45.6 | 49.9 | 57.0 | 78.5 |
| | 加速比 | 40.5 | 40.0 | 39.5 | 36.1 | 31.6 | 22.9 |
| 动态 | 时间（秒） | 43.6 | 43.6 | 43.9 | 46.3 | 53.8 | 77.6 |
| | 加速比 | 41.3 | 41.3 | 41.0 | 38.9 | 33.5 | 23.2 |

显然，将块动态分配给线程对所有块大小配置都有利。此外，我们再次观察到，在处理负载分布严重偏斜的任务时，小块大小更有利。

## 4.5 使用条件变量对线程进行信号传递（乒乓）

到目前为止，我们采用了竞速到休眠策略，该策略充分利用所有生成的线程，直到它们各自的任务完成。竞速到休眠方法通常被认为在能耗方面是最高效的计算模式，因为理论上终止的线程不消耗任何能量。尽管如此，有时由于线程间依赖，有必要让已经生成的线程休眠。例如，考虑一系列相互依赖的任务，它们无法继续计算，直到某个任务完成其工作。前一节中的动态调度是一个典型用例，线程必须等待全局计数器变量的增加。然而，所展示的动态调度在等待互斥量期间让所有线程保持忙碌。在实践中，浪费宝贵的计算资源在一个除了等待其他线程之外什么也不做的线程上是不可取的。因此，我们对一种机制感兴趣，该机制允许以简单的方式让线程休眠，随后向其发送信号以唤醒。C++11 提供了一种简单的机制来实现这一点：即所谓的条件变量。

### 建模一个休眠的学生

在继续实际实现条件变量之前，让我们先做一个初步说明。条件变量这个名称在某种程度上具有误导性，因为它暗示条件变量始终处于明确定义的状态。实际上，我们将看到，仅靠条件变量无法用于传达程序的状态，因为可能会发生线程的虚假唤醒。让我们用一个现实世界的例子来演示这种行为。假设你有一个真正烦人的闹钟，设置在早上 7 点。你可以肯定，如果它响了，你就会醒来，因此可以开始吃早餐。然而，你有可能在早上 6 点意外地太早醒来。因此，醒来并不能保证已经过了早上 7 点。区分你是准时醒来还是太早醒来的唯一方法是查看时钟的显示屏，它告诉你正确的时间。换句话说，你需要另一种状态中编码的独立信息来排除虚假唤醒。在发生虚假唤醒的情况下，你会重新入睡并重复上述程序，直到确定是吃早餐的时间。这正是条件变量的工作方式：它们可以被视为一种远程信号机制，保证线程在收到信号时准备好工作。检查是否真的到了工作时间，必须借助独立状态（通常是另一个共享变量）来完成。你可能会问，为什么虚假唤醒被允许，而没有从编程语言中排除。在实践中，一些架构出于性能原因实现了虚假行为，而另一些则没有。因此，我们必须考虑到这种可能性，以便编写跨平台可移植的正确代码。

信号线程的典型工作流程如下：

- 信号线程必须使用 `mutex.lock()` 或通过 `std::lock_guard` 或 `std::unique_lock` 等作用域包装器来获取互斥量。
- 在持有锁期间，修改共享状态并执行进一步的固有顺序工作（例如向命令行打印）。
- 锁要么通过 `mutex.unlock()` 显式释放，要么通过离开 `std::lock_guard` 或 `std::unique_lock` 的作用域隐式释放。
- 实际的信号传递通过条件变量 `cv` 使用 `cv.notify_one()` 为单个线程，或使用 `cv.notify_all()` 为所有线程执行。

等待接收信号的线程的工作流程如下：

