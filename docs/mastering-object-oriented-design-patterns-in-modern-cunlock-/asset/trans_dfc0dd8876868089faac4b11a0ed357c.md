

按契约设计也可以是一种有效的策略。通过在接口契约中显式声明不变式和前置条件，并发模块即使在高竞争下也能强制执行强正确性保证。可以使用静态分析工具和形式化验证框架来验证这些契约在并发执行期间是否成立，从而补充运行时检查并提高系统鲁棒性。

在利用并发模式时，高级程序员还必须权衡复杂性与性能之间的权衡。如果不小心实现，改善吞吐量或响应能力的模式可能会引入微妙的错误。整体架构应支持可组合性：较小的、模块化的模式可以组合成更广泛的框架，而不会牺牲清晰度或可维护性。

在现代 C++ 中最优地使用并发构造，不仅需要熟悉语言的同步原语，还需要深入理解解决常见并行性挑战的设计模式。通过将线程池、生产者-消费者队列、分叉-合并并行和响应式设计等模式与一套强大的最佳实践（RAII、不可变性、精确的错误处理和取消支持）相结合，开发者可以构建能够有效扩展并在不断变化的需求面前保持可维护性的并发系统。

## 7.8 C++17 中的并行算法

C++17 通过向标准库添加并行算法引入了范式转变，使开发者能够对现有代码进行最小更改即可利用多核架构。并行算法由执行策略赋能，这些策略决定算法的执行是顺序的、并行的还是向量化的。高级程序员必须理解这些策略与算法保证之间的相互作用，以便编写高效、健壮且可移植的代码。

三种主要的执行策略是 std::execution::seq、std::execution::par 和 std::execution::par_unseq。顺序策略按传统顺序执行，而并行策略允许独立执行子任务，使其能够在多个线程上并发运行。并行无序策略进一步允许向量化，暴露出 SIMD 优化的机会。高级用户应对其应用程序进行性能分析，因为这些策略可能会引入非确定性顺序，并需要仔细考虑算法中的数据依赖关系。

使用并行算法可以显著减轻程序员在管理线程生命周期、同步和负载均衡方面的负担。在数据并行性固有的应用程序中，用其并行对应物替换标准算法可以带来显著的性能提升。例如，与其在大型数据集上使用简单的 std::for_each，不如调用带有执行策略的同一算法：

```cpp
#include <algorithm>
#include <execution>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> data(1000000, 1);
    std::for_each(std::execution::par, data.begin(), data.end(), [](int &n) {
        n += 1;
    });
    std::cout << "Parallel modification complete." << std::endl;
    return 0;
}
```

上述代码利用 `std::execution::par` 可能会并发执行迭代。高级程序员必须验证传递给算法的 lambda 表达式没有数据竞争和副作用，因为算法将以未指定的顺序执行迭代，并且多个迭代可能会并发运行。

数值算法，特别是归约和变换，从并行执行中获益匪浅。算法 `std::reduce` 旨在并行运行，鉴于其结合运算规范。必须确保归约中使用的运算是结合的，并且理想情况下是交换的，以确保并行执行中的结果一致：

```cpp
#include <numeric>
#include <execution>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> data(1000000, 1);
    // Use std::reduce for parallel summation.
    int sum = std::reduce(std::execution::par, data.begin(), data.end(), 0);
    std::cout << "Sum: " << sum << std::endl;
    return 0;
}
```

高级开发者必须注意，单独使用 `std::accumulate` 不支持并行性，因此切换到 `std::reduce` 不仅在语义上合适，而且对于大型数据集的性能也是必要的。

C++17 的另一项显著改进是，在使用顺序执行策略时提供确定性顺序，而与并行上下文中可能的非确定性顺序形成对比。例如，排序算法如 std::sort 在顺序操作中已被充分理解，但带有执行策略的并行版本 std::sort 必须仔细考虑比较的顺序。使用并行排序的示例如下所示：

```cpp
#include <algorithm>
#include <execution>
#include <vector>
#include <random>
#include <iostream>

int main() {
    std::vector<int> data(1000000);
    std::random_device rd;
    std::mt19937 gen(rd());
    std::generate(data.begin(), data.end(), gen);
    std::sort(std::execution::par, data.begin(), data.end());
    // Verify sorted order (for small output, avoid printing million elements)
    std::cout << "Sorted first 10 elements: ";
    for (int i = 0; i < 10; ++i)
        std::cout << data[i] << " ";
    std::cout << std::endl;
    return 0;
}
```

在使用并行排序时，开发者必须了解底层算法保证。标准通常规定，如果比较是一致的且数据结构不包含歧义元素，并行排序将生成与其顺序对应物相同的输出。但是，如果比较器具有副作用或数据元素被并发修改，可能会出现微妙的错误。

此外，高级并发代码必须考虑内存分配和竞争的影响。并行算法可能会放大源于内存分配的问题，特别是当大量线程并发请求内存时。在大型数据集上执行并行算法时，对内存分配器进行性能分析和调优，或为特定工作负载设计自定义分配器，可能会带来显著的性能改进。

高级编程的一个关键技巧是分析并行开销与单个迭代的计算时间之间的成本。对于每个迭代执行最小工作量的工作负载，任务拆分和线程管理所带来的开销可能会掩盖收益。在这种情况下，建议使用顺序执行策略或重新考虑算法设计。性能分析工具结合处理器性能计数器可以指导关于并行算法适当粒度的决策。

将并行算法与 C++ 并发的其他方面相结合是另一个高级主题。例如，将并行算法与 future 和 promise 相结合可以实现异步批处理，其中主线程启动多个并行计算，然后稍后同步它们的结果。这种组合可能涉及如下启动并行变换：

```cpp
#include <algorithm>
#include <execution>
#include <vector>
#include <future>
#include <iostream>

std::vector<int> parallelTransform(const std::vector<int>& input) {
    std::vector<int> output(input.size());
    std::transform(std::execution::par, input.begin(), input.end(), output.begin(),
                   [](int x) { return x * x; });
    return output;
}

int main() {
    std::vector<int> data(1000000, 2);
    std::future<std::vector<int>> fut = std::async(std::launch::async, parallelTransform, data);
    auto result = fut.get();
    std::cout << "Computed square of first element: " << result[0] << std::endl;
    return 0;
}
```

此示例表明，并行算法不必孤立存在；它们的输出可以作为进一步异步计算的输入，从而促进一种可扩展且非阻塞的设计。

并行算法中的错误处理值得特别关注。在并行算法中抛出的异常必须被仔细处理并传播回调用者。标准规定，如果在并行执行期间发生异常，实现将

