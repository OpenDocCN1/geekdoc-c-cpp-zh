

如果在 24 核 PC 上运行代码，通过并行化外层循环所能获得的最大加速比仅为 5，尽管硬件可支持高达 24 的加速比。

此示例的一种变体是，如果内层循环和外层循环的迭代次数都较低：

```c
for(int i = 0; i<5;i++)
    for(int j = 0; j < 5; j++)
    {
        Work(i*5) + j;
    }
```

要更好地并行化这类嵌套循环，应执行以下操作之一：

- 并行化内层循环而非外层循环。
- 并行化内层循环和外层循环。
- 重写循环以交换内层循环和外层循环，然后并行化新的外层循环。

在 OpenMP 中，可以使用 COLLAPSE 子句将循环合并在一起。在以下代码示例中，外层两个 `for` 语句被合并在一起：

```c
#pragma omp parallel for collapse(2)
for (int i=0; i < 2;i++)
    for (int j=0; j < 10;j++)
        for (int k=0; k < 100;k++)
        {
            Work(k);
        }
```

只要内层循环执行的工作量足够，在 Cilk Plus 和 TBB 中使用嵌套并行性不应造成问题。各自调度程序执行的工作窃取操作会自动对工作进行负载均衡。

在 OpenMP 中，情况稍微复杂一些。如果启用了嵌套并行性，则为每个并行区域创建一个新的线程池。嵌套并行性可能导致超额订阅，即运行的线程数超过硬件可支持的线程数。

默认情况下，嵌套并行性处于禁用状态。如果需要，可以使用 `omp_set_nested()` API 命令或环境变量 `OMP_NESTED` 启用嵌套并行性。同样，可以使用 `omp_get_nested()` API 命令检查是否启用了嵌套并行性。

有关此功能和其他 OpenMP 特性的更多信息，请参阅 OpenMP 标准，可从 www.openmp.org 下载。

## 带归约的 for 循环

在某些情况下，您需要合并多个并行计算的结果——这种技术称为 *归约*。在循环归约中，每个并行线程操作自己的归约变量，并在并行区域结束时将它们合并。

例如，请参阅图 7-3 中的循环。这里将循环拆分为三个块并并行执行。当每个并行线程完成后，每个 `r` 的值会使用加法运算符合并在一起。您可以使用除加法运算符以外的不同运算符执行归约。Cilk Plus、OpenMP 和 TBB 均支持归约。

![](img/95510668a15e5b51abb9eb70491c7c24_223_0.png)

## Cilk Plus 归约

Cilk Plus 提供名为 *归约器* 的特殊对象来支持归约。您可以在第 2 章（表 2-3）中找到归约器列表，以及清单 2-2“使用 Cilk Plus 归约器的示例”中的代码示例。

## OpenMP 归约

以下代码展示了归约示例：

```c
int r = 0;
#pragma omp parallel for reduction(+:r)
for (i=0; i < 29; i++)
{
    r++;
}
```

reduction 子句会导致每个线程拥有 `r` 变量的私有副本。每个私有副本的值会在 `for` 循环结束时使用 `+` 运算符合并在一起。您可以将以下运算符与 `reduction` 子句一起使用：`+`、`-`、`*`、`&`、`|`、`^`、`&&`、`||`、max 和 min。

## TBB 归约

TBB 提供 parallel_reduce 模板来支持归约。清单 7-2 展示了如何将其与 lambda 函数一起使用。您必须提供两个 lambda 函数：一个用于要在循环中执行的代码，另一个用于提供归约运算符。

## 清单 7-2：使用 TBB 进行并行归约

```c
#include "tbb/parallel_reduce.h"
#include "tbb/blocked_range.h"
using namespace tbb;
float ParallelSum( float array[], size_t n )
{
    return parallel_reduce(
        // range
        blocked_range<float*>( array, array+n ),
        0.f,
        identity
        // lambda function
        //( const blocked_range<float*>& r, float init )->float
        {
            for( float* a=r.begin(); a!=r.end(); ++a )
                init += *a;
            return init;
        },
        //( lambda function providing the reduction operator
        //( float x, float y )->float
        {
            return x+y;
        }
    );
}
```
代码片段 Chapter7\2.cpp

## while 循环

您可以使用 Cilk Plus 的 cilk_spawn、OpenMP 的 #pragma omp task 和 TBB 的 parallel_do 来并行化 C/C++ while 循环。

## Cilk Plus

使 while 循环并行化的最简单方法是在每次迭代中使用 cilk_spawn 关键字。但是，如果循环中完成的工作量较低，您可能会发现程序运行速度比原始串行版本更慢。在以下代码中，Prime 函数被 cilk_spawn 了 100 次：

```c
int j = 0;
while ( j < 100)
{
    cilk_spawn Prime(Pr1);
    j++;
}
```

如果 while 循环具有可预计算的迭代次数（如上例所示），可以考虑将其转换为 cilk_for 循环，后者采用分治工作窃取算法。

在某些情况下，由于循环依赖关系，while 循环的部分需要保持串行，只有部分 while 循环可以并行运行。在以下示例中，链表遍历必须是串行的，但在遍历每个链接时，可以使用 cilk_spawn 并行化对 Work() 的调用：

```c
#include <cilk/cilk.h>
// linked list iteration
void RunThroughLinkedList()
{
    node *pHead = Head;
    while(pHead != NULL)
    {
        cilk_spawn Work(pHead);
        pHead = pHead->next;
    }
}
```

## OpenMP

在 OpenMP 3.0 之前，while 循环很难并行化，程序员需要将循环转换为标准 for 循环或编写一些手工制作的代码。以下代码使用在 OpenMP 3.0 中引入的 OpenMP 任务。粗体行显示了为使 while 循环并行而添加的额外代码位置。

- #pragma omp parallel 形成一个线程团队并启动并行执行。
- 在并行区域内，标记为 #pragma omp single 的代码仅在一个线程上运行。
- 在 while 循环的每次迭代中（在一个线程上运行），#pragma omp task 语句会导致创建一个 OpenMP 任务。任务一创建即可开始执行。每个任务都有自己的计数器变量的初始化副本。
- 当单线程完成创建所有任务后，该线程即可供 OpenMP 运行时使用。这仅是因为 nowait 子句。
- 并行区域末尾存在隐式屏障。所有线程完成后，代码执行可以继续超出并行区域的末尾。

```c
#pragma omp parallel
{
#pragma omp single nowait
{
    int counter = 0;
    while(counter < 10)
    {
        counter++;
#pragma omp task firstprivate(counter)
{
    work(counter);
    }
}
} // implicit barrier
```

也可以使用相同的技术使 do-while 循环并行化。

## TBB

您可以使用 `parallel_do` 模板执行 TBB 手册中描述的“持续处理直到完成”算法。当您不知道需要处理多少数据时，可以使用此方法。`parallel_do` 从列表中创建 TBB 任务，并在列表为空且所有任务均已完成执行时结束。

清单 7-3 展示了 `parallel_do` 如何遍历向量 `s` 中的项目并调用 `Work()` 函数。`parallel_do` 的前两个参数是描述向量起始和结束的 STL 迭代器。第三个参数是在循环中执行的代码——在此示例中，是一个 lambda 函数。

![](img/95510668a15e5b51abb9eb70491c7c24_226_0.png)

## 清单 7-3：TBB parallel_do

```c
#include <tbb.h>
#include <vector>
.
void Work(int Val) { // do some work here {
}
Func()
{
    std::vector<int> s;
    s.push_back(0);
    s.push_back(1);
    s.push_back(2);
    s.push_back(3);
    tbb::parallel_do(s.begin(), s.end(),
        [s](int Val) { Work(Val);});
}
```
代码片段 Chapter7\\7.3.cpp

## 并行化代码段和函数

您可以使用 Cilk Plus、OpenMP 或 TBB 并行化代码段或一系列函数调用。只要每个块满足以下条件，代码序列即可并行化：

- 与任何其他块独立
- 执行足够的工作量

