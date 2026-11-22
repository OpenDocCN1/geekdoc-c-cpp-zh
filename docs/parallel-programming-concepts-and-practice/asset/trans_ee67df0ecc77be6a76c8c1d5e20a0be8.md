
让我们总结一下所学内容。OpenMP 支持归约操作，以便通过结合律和交换律的二元运算，实现值的并发且无竞态条件的累加。尽管如此，并行化的粒度必须谨慎选择。否则，即使使用多个线程，我们仍可能遇到性能下降。作为经验法则，我们建议首先针对算法的外层循环进行粗粒度并行化。线程的创建和合并带来的显著开销可能会使细粒度方案在计算上变得不可行，正如我们的示例所示。请注意，对于使用 CUDA 编程语言的 GPU 并行化，情况正好相反，我们将在下一章中看到。

## 6.4 不平衡循环的调度（内积）

测试集和训练集中对象之间的全对距离计算，类似于两个矩阵 A 和 B 的稠密矩阵乘法 C = A . B。有时，人们对单个矩阵 A 的内积 C = A . A^T 感兴趣。得到的乘积 C 是一个具有非负特征值的对称正定矩阵。这种形式的矩阵在自然科学中无处不在，例如经典力学中的惯性张量、微分几何中的格拉米矩阵、随机过程中的协方差矩阵，以及机器学习中非线性支持向量机和其他谱方法（核机器、谱聚类等）的构建。

### 对称性引起的负载不平衡

你可能会认为 C = A . A^T 只是 C = A . B（当 B = A^T 时）的一个特例；然而，得到的矩阵 C 在其元素 C_ij 中表现出对称性，因为 C^T = (A . A^T)^T = A . A^T = C。因此，表达式 C_ij 的下标可以互换而不改变其实际值。结果，只需计算对角线下方或上方（分别对应 i <= j 或 i >= j）的贡献即可。不幸的是，当对外层循环使用简单的 #pragma omp parallel for 指令进行并行化时，这会引入负载不平衡问题。由于 C 的三角结构，有些线程必须计算比其他线程更多的元素。

我们在 4.3 节和 4.4 节中已经讨论过允许平衡严重偏斜工作分布的技术：for 循环的静态和动态调度。具体来说，我们将结果矩阵 C = A . A^T 的 m 行划分为固定块大小 1 <= s <= ceil[m/p] 的批次，随后使用固定数量的线程 p 依次处理 [m/c] 个批次。在静态情况下，预定数量的批次被分配给 p 个线程中的每一个。请注意，静态情况 c = 1 称为循环分配，特例 c = ceil[m/p] 称为块分布。相比之下，动态调度会为未处理的批次连续选择下一个空闲线程。

相应的静态或动态块循环分布方案的实际实现可能既繁琐又容易出错，因为 (i) 一般来说可能不是 p 的倍数，以及 (ii) 在动态调度的情况下需要全局互斥锁或原子变量。结果，你最终会得到使用非平凡索引的嵌套循环（参见清单 4.16），这会大幅降低代码可读性。

好消息是，OpenMP 对静态和动态块循环分布以及一种名为 "guided" 的进一步调度模式提供了开箱即用的支持。此外，你可以选择自动调度 "auto" 或运行时环境的调度 "runtime"。调度模式可简要总结如下：

- static: 所有迭代被分为大约 m/c 个块，每个块执行总共 m 个索引中的 c 个连续迭代。这些块大小为 c 的批次随后以轮询方式（块循环分布）分配给团队中的线程。如果某个线程完成了其分配块的计算，它将处于空闲状态，直到其余线程完成工作。如果未定义，块大小 c 默认为 c ≈ m/p（纯块分布）。

- dynamic: 所有迭代再次被分为大小相等的块，并在有线程等待工作时逐一分发给执行线程。因此，只有当每个线程都在执行其最后一个批次时，才会出现空闲。如果未指定，块大小默认为 1（纯循环分布）。

- guided: 所有迭代被分为大小递减的块（直到用户定义的最小块大小），批次像动态调度一样逐一分发。如果未指定块大小，它默认为 m/p。

- auto: 上述模式之一的调度决策由编译器和/或运行时系统做出。

- runtime: 上述类型之一的调度决策由运行时系统根据环境变量 OMP_SCHEDULE 决定。

静态和动态调度通常足以满足日常使用。带有严重偏斜工作分布的应用中很少使用 guided 模式。最后两种模式在某种程度上违背了显式指定工作分布模式的初衷，因为我们将控制权交给了操作系统或设置环境变量的第三方。因此，我们在示例中专注于前两种调度。OpenMP 中计划循环的语法简单如下

```
#pragma omp for schedule(mode,chunk_size)
```

其中 mode 是上述选项之一，chunk_size 控制批次大小 c。

### 内积计算的实现

让我们开始编写代码。清单 6.8 显示了由头部部分和内积计算函数组成的初始代码片段。

```
#include <iostream> // std::cout
#include <vector> // std::vector

// hpc.helpers contains the TIMERSTART and TIMERSTOP macros
#include "../include/hpc.helpers.hpp"

// binary.10 contains the load_binary function to load
// and store binary data from and to a file
#include "../include/binary.10.hpp>

// we will change this mode later
#define MODE static
template <typename value_t,
typename index_t>
void inner_product(value_t * data,
value_t * delta,
index_t num_entries,
index_t num_features,
bool parallel)
#pragma omp parallel for schedule(MODE) if(parallel)
for (index_t i = 0; i < num_entries; i++)
for (index_t j = 0; j < num_entries; j++) {
value_t accum = value_t(0);
for (index_t k = 0; k < num_features; k++)
accum += data[i*num_features+k] *
data[j*num_features+k];
delta[i*num_entries+j] =
delta[j*num_entries+i] = accum;
}
```

### 清单 6.8：OpenMP 内积：初始代码片段。

为清晰起见，我们在第 11 行定义了调度参数的占位符 MODE。第 21 行中的相应编译器指令触发了内积计算外层循环的并行化。同样，我们使用 if(parallel) 子句在顺序执行和并行执行之间切换。请注意，前一节中的 collapse(2) 子句不能在此处应用，因为 j 上的内层循环范围现在取决于索引 i。最内层 k 循环的累加计算存储在 float* data 中的输入矩阵的第 i 行和第 j 行的标量积。剩余的 main 函数显示在清单 6.9 中。

```
int main(int argc, char* argv[]) {
// run parallelized when any command line argument given
const bool parallel = argc > 1;
std::cout << "running "
<< (parallel ? "in parallel" : "sequentially")
<< std::endl;
// the shape of the data matrix
const uint64_t num_features = 28*28;
const uint64_t num_entries = 60000;
TIMERSTART(alloc)
// memory for the data matrix and inner product matrix
std::vector<float> input(num_entries*num_features);
std::vector<float> delta(num_entries*num_entries);
TIMERSTOP(alloc)
TIMERSTART(read_data)
// get the images from disk
load_binary(input.data(), input.size(), "./data/X.bin");
TIMERSTOP(read_data)
```
