

```
}};
}
}
```

```
template<class F, class... Args>
auto enqueue(F&& f, Args&&... args)
    -> std::future<typename std::result_of<F(Args...)>::type> {
    using return_type = typename std::result_of<F(Args...)>::type;
    auto task = std::make_shared< std::packaged_task<return_type()> >(
        std::bind(std::forward<F>(f), std::forward<Args>(args)...)
    );
    std::future<return_type> res = task->get_future();
    {
        std::unique_lock<std::mutex> lock(queue_mutex);
        tasks.emplace([task]() { (*task)(); });
    }
    condition.notify_one();
    return res;
}
```

```
~ThreadPool() {
    {
        std::unique_lock<std::mutex> lock(queue_mutex);
        stop = true;
    }
    condition.notify_all();
    for (std::thread &worker : workers)
        worker.join();
}
```

```
private:
    std::vector<std::thread> workers;
    std::queue< std::function<void()> > tasks;

    std::mutex queue_mutex;
    std::condition_variable condition;
    std::atomic<bool> stop;
};
```

这个线程池封装了任务调度和工作线程管理，抽象了那些常常使应用程序逻辑变得臃肿的细节。高级技术可以在此模型基础上构建，通过加入工作窃取能力、基于系统负载的自适应线程缩放以及与任务依赖图的集成。

在实现任务并行模式时，迭代改进至关重要。高级程序员必须不断评估开销、测量性能指标，并根据架构和特定工作负载特性调整调度策略。任务粒度、动态调度和内存局部性之间的相互作用通常是非线性的，需要进行彻底的实证评估。当该模型经过认真优化时，它能在计算密集型应用中带来吞吐量和可扩展性的显著提升，使其成为现代并行算法设计的重要组成部分。

## 9.4 数据并行模式

数据并行侧重于将大型数据集分布到多个处理单元上，以并发执行相同的操作。该模式利用数据操作的固有一致性，通过确保每个处理元素对输入的不同子集执行相同的计算来提供可扩展性。在复杂系统中，要实现最佳性能，关键在于精细的数据分区、内存优化以及确保最小的同步开销。

实现数据并行的关键挑战在于将数据集分解为可并行处理的独立块，同时尽量减少处理器间通信。高级实践者通常使用循环展开、向量化和缓存优化等技术来最大化吞吐量。一种广泛采用的方法是，当数据操作本质上是独立时，使用OpenMP来并行化循环。请参考以下利用OpenMP指令并行化向量操作的C++示例：

```
#include <omp.h>
#include <vector>
#include <iostream>

int main() {
    const int size = 10000000;
    std::vector<double> data(size, 1.0);
    std::vector<double> results(size, 0.0);

    #pragma omp parallel for schedule(static)
    for (int i = 0; i < size; ++i) {
        results[i] = data[i] * 2.0; // Identical operation on each data element
    }

double sum = 0.0;
#pragma omp parallel for reduction(+:sum)
for (int i = 0; i < size; ++i) {
    sum += results[i];
}
std::cout << "Total Sum: " << sum << std::endl;
return 0;
}
```

在此示例中，对每个数据元素的操作是独立的，允许编译器和运行时将迭代调度到多个线程上。静态调度通过为每个线程分配连续的迭代块来最小化开销，从而优化缓存使用。此外，使用reduction确保了结果的高效累积，而无需依赖昂贵的互斥锁。

数据并行与底层内存层次结构密切交互。为了实现高性能，数据必须正确对齐和分区，以减少缓存竞争和伪共享。高级程序员可能会构建数据以保持空间局部性，确保每个处理元素在连续内存区域上操作。诸如填充数据结构以避免多个线程写入同一缓存行等技术是有益的。例如，考虑多个线程更新计数器数组的情况：

```
#include <vector>
#include <atomic>
#include <iostream>
#include <thread>

const int num_threads = std::thread::hardware_concurrency();
const int iterations = 1000000;

// Pad each counter to avoid false sharing.
struct alignas(64) PaddedCounter {
    std::atomic<int> counter;
};

int main() {
    std::vector<PaddedCounter> counters(num_threads);
    for (auto& ctr : counters)
        ctr.counter = 0;

    auto worker = [&](int id) {
        for (int i = 0; i < iterations; ++i) {
            counters[id].counter.fetch_add(1, std::memory_order_relaxed);
        }
    }

    std::vector<std::thread> threads;
    for (int i = 0; i < num_threads; ++i)
        threads.emplace_back(worker, i);

    for (auto& t : threads)
        t.join();

    int total = 0;
    for (const auto& ctr : counters)
        total += ctr.counter.load();
    std::cout << "Total Count: " << total << std::endl;
    return 0;
}
```

在此，通过alignas(64)指令进行正确的对齐，确保每个计数器位于单独的缓存行上，从而防止缓存行竞争并实现近线性加速。数据并行应用的性能对这种低级优化非常敏感，这些优化对于有效利用现代CPU架构至关重要。

并行系统中的数据分布还必须考虑涉及大量数值计算或需要高精度的场景。在这种情况下，实现可能会利用编译器内置函数使用SIMD（单指令多数据）指令。尽管现代编译器通常会自动向量化循环，但使用SIMD内置函数进行手动向量化在处理大型数据集时可以带来显著的性能提升。以下示例演示了使用SIMD内置函数进行简单向量加法：

```
#include <emmintrin.h> // SSE2 header.
#include <iostream>
#include <vector>

void simd_add(const float* a, const float* b, float* result, size_t n) {
    size_t i = 0;
    for (; i + 3 < n; i += 4) {
        __m128 vecA = _mm_loadu_ps(a + i);
        __m128 vecB = _mm_loadu_ps(b + i);
        __m128 vecResult = _mm_add_ps(vecA, vecB);
        _mm_storeu_ps(result + i, vecResult);
    }
// Fallback for remaining elements.
for (; i < n; ++i) {
    result[i] = a[i] + b[i];
}
}

int main() {
    const size_t n = 1024;
    std::vector<float> a(n, 1.0f), b(n, 2.0f), result(n, 0.0f);
    simd_add(a.data(), b.data(), result.data(), n);
    std::cout << "First element of result: " << result[0] << std::endl;
    return 0;
}
```

该代码说明了如何利用SIMD指令在单个CPU周期内并行执行多个加法操作。实现这些优化需要深入了解特定于硬件的约束，例如对齐要求和指令集限制。

除了向量化操作，分布式架构中的数据并行还需要将数据集分区到各个节点上，每个节点都有自己的本地内存。在这些场景中，消息传递接口（例如MPI）成为协调跨节点计算的前沿技术。数据分布必须在尽量减少通信开销的同时追求负载均衡，而通信开销通常成为分布式系统中的重大瓶颈。以下代码片段简要展示了MPI如何用于数据并行处理：

```
#include <mpi.h>
#include <vector>
#include <iostream>

int main(int argc, char** argv) {
    MPI_Init(&argc, &argv);

    int rank, size;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);

    const int total_elements = 1000000;
    int chunk_size = total_elements / size;
    std::vector<double> local_data(chunk_size, 1.0);
```

