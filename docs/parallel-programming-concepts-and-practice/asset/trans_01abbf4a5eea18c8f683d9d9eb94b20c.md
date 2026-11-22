

```
// wait until breakfast is finished
my_thread.join();
}
```

## 清单 4.19：清晨唤醒一名沉睡学生的信号

所述方法仅适用于一个线程向另一个线程发送信号的情况，因为 future 只能读取一次。幸运的是，我们可以采用变通方法，以便一次性向多个线程发送信号。所谓的 _共享 future_ 可用于将某个值广播给多个线程。从概念上讲，共享 future 在首次访问时被视作传统 future。后续访问仅返回首次访问得到的原始值，即从这一点开始，共享 future 表现得像一个常量。在实践中，所有参与的线程都尝试并发访问共享 future，谁在完成 promise 后首先成功，谁就触发同步。唤醒多名学生就像下面这样简单：

```
#include <iostream> // std::cout
#include <thread> // std::thread
#include <future> // std::future
#include <chrono> // std::this_thread::sleep_for

// convenient time formats (C++14 required)
using namespace std::chrono_literals;

int main() {
// create pair (future, promise)
std::promise<void> promise;
auto shared_future = promise.get_future().share();

// to be called by one or more threads
auto students = [&]() -> void {
// blocks until fulfilling promise
shared_future.get();
std::cout << "Time to make coffee!" << std::endl;
};

// create the waiting thread and wait for 2s
std::thread my_thread(students);
std::thread my_thread(students);
std::this_thread::sleep_for(2s);
std::this_thread::sleep_for(2s);

// get up lazy folks!
promise.set_value();

// wait until breakfast is finished
my_thread.join();
my_thread.join();
}
```

## 清单 4.20：清晨唤醒多名沉睡学生的信号

## 4.6 对隐式可枚举集进行并行化（线程池）

我们已在第 4.4 节中讨论了如何应对负载不平衡。相应的设置假设待处理任务存储在线性数据结构中。我们还表明，动态调度通常优于静态调度，且单体式纯块方法可能导致严重偏斜的负载分布。迄今所介绍实现的一个局限性是假设待处理任务的数量事先已知。

### 隐式可枚举集

某些算法会遍历非线性拓扑，其任务数量可能事先未知。例如，考虑一个事先未知的有向无环图（DAG），它用于建模任务之间的依赖关系。如果整个图能装入内存，我们可以通过确定 DAG 的合适拓扑排序，将顶点（任务）集重写为可迭代处理的作业列表。请注意，如 [1] 所示，这可以通过基于广度优先搜索的算法在顶点数量 $|V|$ 和边数 $|E|$ 的线性时间（$O(|V| + |E|)$）内完成。尽管如此，由于两个主要局限性，此预处理步骤并不总是适用：

- 1. DAG 无法装入工作站的 RAM，且从磁盘分批增量加载它在实际中不可行。
- 2. 我们没有任何显式枚举与任务关联的顶点的封闭式数学表达式。

后者这一局限性乍看之下颇具理论意味，但实际上在现实生活中很容易找到具有代表性的例子。让我们来玩一局流行的 Boggle 游戏。任务是在 4×4 的 A 到 Z 字母网格中找出所有位于连通路径上的英文单词。路径可从 16 个网格单元中的任意一个开始，并可在水平、垂直和对角线方向延伸，且不重复访问任何单元。图 4.8 展示了一个示例性的 Boggle 配置及其一种有效解“THREAD”。其他解还包括“JOB”、“READ”和“HAT”。假设有人向我们提供了一个二元判定标准，用于判断某个字符串是否为英文单词，并要求我们找出所有可能的解。有人可能会认为这个任务很简单：你只需将所有可实现的路径及其关联字符串通过上述判定函数映射到二元集合 {0, 1} 上即可。

此问题的难点在于确定符合 Boggle 规则的所有可实现路径的集合。解决此问题的一个可行方法是通过递归生成解候选项来隐式枚举状态空间。假设我们从第一行第三个单元格（“T”）开始搜索，并生成五个有效扩展（“TB”、“TA”、“TO”、“TZ”和“TH”），而一般情况下共有八个潜在扩展。请注意，向上的三个扩展是不可能的，因为单元格“T”位于边界。因此，我们可以递归地扩展这五个候选解，直到找不到更多扩展为止。每条有效路径都必须检查其是否对应一个有效的英文单词。有效路径的总数只有在遍历完所有可能性后才能确定。因此，事先确定调度是困难的。

另一个现实世界的例子是 Web 服务器。任何时候都可能请求任意数量的网页。此外，回答查询所需的时间可能会根据请求的操作而大幅变化。

![](img/060e94bd0995d0022741c9074160fafb_127_0.png)

图 4.8
一个带有一个有效解的示例性 Boggle 网格。

同样，在程序启动时无法对待处理任务数量提供合理的事先估计。为解决此问题，一种天真的方法是为每个传入请求生成一个新线程，这会导致线程过度超额订阅，从而显著损害性能。在最坏情况下，用户可能通过提交大量无用请求，故意发起拒绝服务（DOS）攻击来使我们的工作站停滞。一种实用的变通方法是使用线程池，它维护固定数量的线程来增量处理任务列表。请注意，可以通过为任务添加时间戳来避免 DOS 攻击：在预定义的时间跨度内未被处理的请求将被简单丢弃。

### 线程池的用例

在本节中，我们实现一个线程池，用于维护带有任意返回值和参数的任务列表，理由有二。首先，C++11 和 C++14 均未提供开箱即用的线程池，因此无论如何都需要在前述示例中重新实现它。其次，一个正常工作的线程池具有非平凡的同步和信号机制，非常适合在教育环境中演示条件变量以及 future 和 promise 的优势。所提实现深受 Jakob Progsch 和 Václav Zeman 的线程池库 [5] 启发，并经过重写，侧重于可读性和教育清晰度。一个典型用例是在线性拓扑的数据结构中增量提交任务（参见清单 4.21）。在这里，我们使用 for 循环遍历线性数据结构。在每次迭代中，通过 .enqueue(square, task) 将任务提交给线程池 TP（参见第 19 行）。相应的 future 会立即存储在全局可访问的数组 futures 中（参见第 15 行），随后在最后的 for 循环（第 24-25 行）中访问。图 4.9 可视化了所述工作流。请注意，线性拓扑也可以使用前几节讨论的动态调度技术来处理。

```
1 #include <iostream>
2 #include "threadpool.hpp" // the to be written pool
3
4 ThreadPool TP(8); // 8 threads in a pool
```

![](img/060e94bd0995d0022741c9074160fafb_128_0.png)

图 4.9
一个示例性线程池正在执行八个线程，其中线程 T3 处于空闲状态。随后，T3 从任务队列中移除一个新任务并执行它。相关 future 在任务终止后通过完成相应的 promise 来同步。

```
int main() {
    // function to be processed by threads
    auto square = [](const uint64_t x) {
        return x*x;
    };

    // more tasks than threads in the pool
    const uint64_t num_tasks = 32;
    std::vector<std::future<uint64_t>> futures;
    std::vector<std::thread> threads;

    // enqueue the tasks in a linear fashion
    for (uint64_t task = 0; task < num_tasks; task++) {
        auto future = TP.enqueue(square, task);
        futures.emplace_back(std::move(future));
    }

    // wait for the results
    for (auto& future : futures) {
        std::cout << future.get() << std::endl;
    }
}
```

## 清单 4.21：线程池：在线性拓扑上运行的示例用法

一个使用树拓扑的更复杂示例在清单 4.22 中给出。在这里，我们使用先序枚举递归遍历一棵完全二叉树（参见图 4.10）。第 18 行中的闭包 traverse 会为左子节点和右子节点递归调用自身，直到满足某个终止条件（参见第 19 行）。在第 22 行，为每个隐式枚举的节点向线程池提交一个作业。最后，在主函数末尾的第 35–36 行访问 future。请注意，这种递归遍历可用于确定 Boggle 游戏的所有解。唯一的区别在于一个更复杂的遍历闭包，它用于生成路径的可能扩展。

```
#include <iostream>
#include "threadpool.hpp" // the to be written pool

ThreadPool TP(8); // 8 threads in a pool
```

