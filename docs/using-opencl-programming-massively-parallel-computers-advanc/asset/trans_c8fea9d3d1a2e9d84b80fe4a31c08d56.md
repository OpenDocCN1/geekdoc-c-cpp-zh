

```
kernel void countFitness(global specimen* pop,
    const int size) {
    const int i = get_global_id(0);
    const specimen sp = pop[i]; // kopiujemy do lokalnej!
    pop[i].fitness = fitness(&sp);
}
```

清单 3.112：为给定种群中每个个体计算适应度函数的内核。

出于说明目的。遗传算法的实际用途更复杂，适应度计算可能占用大部分算法时间。

适应度函数由为每个个体计算适应度的内核调用。这很容易并行化，因为一个个体的适应度函数与其他个体的适应度函数独立。为所有个体计算适应度的内核源代码可见于清单 3.112。

## 适应度汇总

在遗传算法结束时，种群由代表次优解甚至最优解的个体组成。应用程序需要从当前种群中获取最佳个体并将其作为结果呈现。关于种群的另一重要信息是个体的适应度汇总。查找最佳个体并计算适应度汇总的内核可见于清单 3.113。

该内核设计为仅在一个工作组中工作。它可以处理任何大小的种群，但对于大小与工作组相同的种群效率最高。

该内核分为两个不同的阶段。在第一阶段（第 10...21 行），每个工作项为 n/g 或 n/g - 1 个元素计算部分结果，其中 n 是种群中的个体数量，g 是工作组的大小。每个工作项合并种群元素在索引 (l, l+1, g, l+2*g, ...) 处的值，其中 l 是工作项的局部 ID。此阶段允许使用单个内核调用对比工作组最大大小更大的种群进行计算。解释此部分的图像见图 3.20。此部分的结果是存储在 bestLocal[rank] 和 sumfitnessLocal[rank] 中的工作项的局部最佳和适应度汇总（参见第 22 和 23 行）。此阶段末尾有一个同步点，使用第 24 行的 barrier 函数实现。同步确保对本地内存的每个操作都已提交。

第二部分基于在第 2.11.7 节中描述的扫描算法。该算法用于从种群中收集统计信息的改编可见于清单 3.113 的第 26...35 行。它并行计算适应度汇总并查找最佳个体。此版本的扫描算法在索引上操作，而不是在个体对象上，因为此解决方案涉及更少的内存操作。第 26 行可见的 for 循环设置连续步骤

```
kernel void countSummaryFitness(global specimen* pop, global specimen* best,
global float *sumfitness,
const int size,
local float *sumfitnesslocal,
int *best_local){
const int wgsize = get_local_size(0);
int j, bestindex = 0, currstep;
float bestfitness, sumFitnessPrv = 0, f;
// gathering values that are located at indexes beyond work-group size
if (rank < size) {
sumFitnessPrv = pop[rank].fitness;
bestindex = rank;
}
for (j = rank + wgsize; j < size; j += wgsize) {
f = pop[j].fitness;
sumFitnessPrv += f;
if (bestfitness < f) {
bestindex = j;
bestfitness = f;
}
}
bestlocal[rank] = bestindex;
sumfitnesslocal[rank] = sumFitnessPrv;
barrier(CLK_LOCAL_MEM_FENCE);
// the scan algorithm
for (currstep = 1; currstep < wgsize; currstep <<= 1) {
if ((currstep & rank) == 0) { // && (rank + currstep) < wgsize) {
sumfitnesslocal[rank] += sumfitnesslocal[rank + currstep];
if (pop[bestlocal[rank]].fitness <
pop[bestlocal[rank + currstep]].fitness) {
bestlocal[rank] = bestlocal[rank + currstep];
}
}
barrier(CLK_LOCAL_MEM_FENCE);
}
if (rank == 0) {
sumfitness[0] = sumfitnesslocal[0];
best[0] = pop[bestlocal[0]];
}
}
```

清单 3.113：并行计算适应度之和的函数。

为求和，这些步骤是 2 的幂。这是因为每个步骤中涉及的工作项始终对两个元素执行求和和比较——索引 rank 处的元素和索引 rank+currstep 处的元素。

注意清单 3.113 中第 25 行和第 34 行的屏障用法。特别是第二个值得一提，因为它在循环内部。OpenCL 程序员在循环内使用屏障时必须非常小心，因为工作组中的每个工作项都必须执行屏障函数。第 26...35 行的循环就是这样一个循环的示例。其迭代次数与工作项 ID 无关，因此每个工作项将执行屏障函数完全相同的次数

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_247_0.png)

图 3.20：计算适应度汇总和查找最佳个体的内核第一部分的图形解释。

次数（第 34 行）。不同工作项不同的操作在 for 循环内部。某些工作项最终将执行空循环，仅为了满足执行屏障的要求，具体取决于第 27 行的条件。

## 3.5.7. 主机代码中最重要的元素

示例遗传算法显示计算结果和一些基本性能统计信息。此示例计算 OneMax 问题的解。

代码的主要部分按算法 5 所示组织。实际源代码还包含从主机角度计算执行时间的函数。这些函数对于理解代码不是必需的。

```
Algorithm 5 The Main Function
1: parseCommandLine()
2: ga <- new GeneticAlgorithm object
3: ga.initializePopulation()
4: generation <- 0
5: while generation < iterations do
6:   ga.iterate()
7:   generation <- generation + 1
8: end while
9: ga.getResult()
10: printResults
11: printTimes
```

算法 5 第 1 行中的函数检查命令行选项。此函数非常简单，因此可以省略其详细描述。随附磁盘上的示例应用程序在使用 -h 或 -help 调用时将提供有关命令行选项的信息。

重要部分是 GA 对象的初始化。该对象封装了遗传算法初始化过程，并还初始化 OpenCL 对象。

```
GeneticAlgorithm ga = GeneticAlgorithm(config.popSize, config.vendorNum,
config.deviceNum);
ga.setRandomSeed(19881202);
```

清单 3.114：调用遗传算法的构造函数。

```
ga.initializePopulation();
```

清单 3.115：设置初始种群。

```
for (generation = 0; generation < config.iterations; generation++) {
ga.iterate();
}
```

清单 3.116：遗传算法的主循环。

实际初始化按清单 3.114 所示调用。还要注意为某个固定值设置随机种子。随机数生成器的重要问题在 3.5.6 小节中讨论。GeneticAlgorithm 对象的构造函数获取平台索引和平台上设备的索引。它可以在不同平台上运行的事实允许对它们进行比较。popSize 定义在 GA 运行期间将演化的种群大小。有关初始化的详细信息将在后续小节中更详细地描述。

创建初始种群的调用在清单 3.115 中显示。请注意，清单 3.114 和 3.115 中的片段对应于遗传算法的第一步，如 3.5.3 小节中的算法所示。

GA 的主循环在清单 3.116 中显示。终止条件是固定的迭代次数。iterate 方法封装了新种群的创建和统计计数。

剩余元素因其简单性不需要任何额外描述。结果通过调用准备结果的内核获得；然后将其复制到主机内存并在控制台上显示。

## 遗传算法类

示例应用程序使用 C++ 编写。这允许使用类。遗传算法类的声明可见于清单 3.117。此处提供完整的声明清单，因为有必要引入后续小节中将使用的变量。

变量 random_seed 保存随机数生成器的当前种子。请注意，遗传算法需要某种伪随机数生成器，因为它是一种启发式算法，而 OpenCL 不提供任何此类函数。

