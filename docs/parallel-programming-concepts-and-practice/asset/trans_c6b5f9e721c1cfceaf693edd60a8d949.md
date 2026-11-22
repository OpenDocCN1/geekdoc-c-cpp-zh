
在命令行上执行它

```
./hello_world
Hello world from thread 1 of 4
Hello world from thread 0 of 4
Hello world from thread 2 of 4
Hello world from thread 3 of 4
```

如预期，线程以任意顺序执行。因此，你很可能会观察到乱序或杂乱的输出。请注意，由于本示例中的代码明确需要omp.h头文件中定义的OpenMP库函数，因此在没有OpenMP支持的情况下无法轻松编译。但是，你可以始终使用预处理器宏来掩盖代码中明确依赖OpenMP的部分

```
#if defined(_OPENMP)
#include <omp.h>
#endif

#if defined(_OPENMP)
// code explicitly depending on omp.h
//else
// refactored code not depending on omp.h
#endif
```

因为在激活-fopenmp编译器标志时，宏_OPENMP会自动定义。

## 6.2 parallel for指令（基本线性代数）

工作共享最常见的并发方法之一是循环并行化。使用OpenMP，可以轻松地并行执行没有数据依赖的for循环。在大多数情况下，会使用parallel for指令的复合语句：

```
#pragma omp parallel for
for (...) {
    ...
}
```

但请记住，这只是更显式形式的简写表示法：

```
#pragma omp parallel
{
    #pragma omp for
    for (...) {
        ...
    }
}
```

让我们更详细地讨论上述代码片段。for循环前面的编译器指令#pragma omp for至关重要：如果省略它，每个执行的线程都会独立处理整个for循环。因此，计算将变得冗余，导致没有运行时间改善，甚至性能下降。指令#pragma omp for充当拆分运行时，将n个索引的集合划分为大小约为n/p的块，其中p是使用的线程数。

因此，你在脑海中应该将#pragma omp for视为#pragma omp split_for。这对for循环的语法有重要影响：编译器必须在编译时将总迭代次数确定为封闭数学表达式。因此，我们不允许在for循环体中操作迭代器索引或其边界。由此直接产生进一步限制：

- 1. 循环迭代变量在OpenMP 2.0版本之前必须是整数。从3.0版本开始支持无符号整数。
- 2. 所有线程的循环控制参数必须相同。
- 3. 不允许从循环中分支（goto）退出。这包括使用break的提前退出。

好消息是，如果你的for循环违反上述约束之一，编译器会告诉你。但是，严重依赖for循环内提前退出的算法必须完全重写，以符合并发计算要求。第6.6节介绍了另一种不受这些限制约束的工作共享结构。

最后，我们想要做一个重要说明：OpenMP不会神奇地将你的顺序for循环转换为正确的并行代码。你必须通过理论考虑来确保计算结果不依赖于循环迭代的执行顺序。如果线程之间没有数据依赖，这显然是成立的。总而言之，#pragma omp parallel for执行两个步骤：(i)将for循环索引均匀地拆分为块，以及(ii)随后独立处理每个块，无论结果从顺序角度来看是否正确。请注意，由于OpenMP是一个在共享内存架构上运行的框架，每个线程都可以访问并行作用域之外声明的任何变量或数组。因此，你必须保证你的代码没有竞态条件。

### 向量加法

让我们用向量加法的示例来说明上一小节中的理论考虑。我们计算两个整数值向量z = x + y的和，其中x, y, z ∈ N₀ⁿ，采用坐标表示：

z[i] = x[i] + y[i] for all i ∈ {0, ..., n - 1} . (6.1)

向量x和y用任意值初始化。这里我们选择x[i] = i和y[i] = n - i，使得对于所有i ∈ {0, ..., n - 1}，z[i] = n。此外，我们将三个向量中的每一个都存储在std::vector<uint64_t>容器中。对应的源代码如清单6.3所示。

```
#include <iostream>
#include <cstdint>
#include <vector>
//
// hpc_helpers contains the TIMERSTART and TIMERSTOP macros
// and the no_init template that disables implicit type
// initialization
//
#include "../include/hpc_helpers.hpp"

int main() {
// memory allocation for the three vectors x, y, and z using
// the no_init template as a wrapper for the actual type
TIMERSTART(alloc)
const uint64_t num_entries = 1UL << 30;
std::vector<no_init<uint64_t>> x(num_entries);
std::vector<no_init<uint64_t>> y(num_entries);
std::vector<no_init<uint64_t>> z(num_entries);
TIMERSTOP(alloc)

// manually initialize the input vectors x and y
TIMERSTART(init)
#pragma omp parallel for
for (uint64_t i = 0; i < num_entries; i++) {
x[i] = i;
y[i] = num_entries - i;
}
TIMERSTOP(init)

// compute x + y = z sequentially
TIMERSTART(add_seq)
for (uint64_t i = 0; i < num_entries; i++)
z[i] = x[i] + y[i];
TIMERSTOP(add_seq)

// compute x + y = z in parallel
TIMERSTART(add)
#pragma omp parallel for
for (uint64_t i = 0; i < num_entries; i++)
z[i] = x[i] + y[i];
TIMERSTOP(add)

// check if summation is correct
TIMERSTART(check)
#pragma omp parallel for
for (uint64_t i = 0; i < num_entries; i++)
if (z[i] != i)
std::cout << "error at position "
<< i << " error " << std::endl;
TIMERSTOP(check)
}
```

清单6.3：OpenMP向量加法。

在第8行，我们包含随本书发布的hpc_helpers.hpp头文件。它包含no_init包装器类型，用于禁用std::vector对老式数据类型的隐式变量初始化，如前一章清单4.9所示。这避免了在声明期间对向量进行冗余初始化，以及在我们手工制作的初始化步骤（第23–26行，现在并行执行）期间第二次初始化。宏TIMERSTART和TIMERSTOP也在头文件中定义，方便进行时间测量。

所有三个阶段（初始化（第23–26行）、实际加法计算（第38–39行）和最终检查（第45–48行））都是尴尬地并行的，因为向量的槽之间没有数据依赖。我们在第31–32行中包含了向量和的额外顺序计算。当我们在双路32核心Intel Xeon CPU E5-2683 v4 @ 2.10GHz机器上使用八个线程执行程序时，我们获得以下运行时间：

```
OMP_NUM_THREADS=8 /vector_add
# elapsed time (alloc): 2.4933e-05s
# elapsed time (init): 0.882366s
# elapsed time (add): 0.417046s
# elapsed time (add): 0.681605s
# elapsed time (check): 0.256372s
```

使用八个线程，我们观察到大约5倍的加速比。不幸的是，该程序受内存限制，因为除了单次加法外几乎不执行任何计算。因此，使用更多核心时，我们不能期望显著更高的加速比。64个线程的并行运行时间约为0.45秒，对应大约15%的灾难性并行化效率。一般来说，不建议在大量核心上并行化具有轻量级计算的线性时间算法。但是，我们在本章中也讨论了具有更好计算与内存访问比率的示例。

### 隐式同步

上述代码有一个小缺点：我们在每个#pragma omp parallel for指令开始时生成线程，并在之后将其连接。只需生成一次线程，并在各个阶段之间同步线程即可。许多OpenMP指令（如#pragma omp for）支持隐式同步，即空闲线程在循环体结束时阻塞执行直到完成。

```
#pragma omp parallel
{ /* <-- spawning of threads
#pragma omp for
for (uint64_t i = 0; i < num_entries; i++) {
x[i] = i;
y[i] = num_entries - i;
}
} /* <-- implicit barrier
#pragma omp for
for (uint64_t i = 0; i < num_entries; i++)
z[i] = x[i] + y[i];
} /* <-- another implicit barrier
#pragma omp for
for (uint64_t i = 0; i < num_entries; i++)
if (z[i] != num_entries)
std::cout << "error at position "
<< i << std::endl;
```
