

清单 7-1 展示了如何将 lambda 函数与标准模板库（STL）的 `for_each` 方法一起使用。该程序检查 `Message` 字符串中的每个字符，并统计其中有多少个空格。

```
LISTING 7-1: Using a lambda function

1: #include <iostream>
2: #include <algorithm>
3: using namespace std;
4: int main()
5: {
6:   int Spaces = 0;
7:   char Message[]="The Beauty of Lambda!";
8: 
9:   for_each(
10:   Message,
11:   Message + sizeof(Message), // end of string
12:   // The lambda function
13:   [&Spaces] (char c) { if (c == ' ') Spaces++; }
14:   ); // end of for_each
15: 
16:   cout << "<" << Message << ">" << " has " << Spaces << " spaces" << endl;
17: }

code snippet Chapter7/7-1.cpp
```

第 14 行包含 lambda 函数，它接受 `c` 参数并检查该字符是否为空格。如果是，该函数会递增 `Spaces` 变量，该变量已通过引用显式捕获到 lambda 函数中。你无需显式捕获变量，可以依赖编译器自动为你捕获。例如，你可以使用以下代码替换第 14 行：

```
[&] (char c) { if (c == ' ') Spaces++; }
```

在并行性的上下文中，lambda 函数的优势在于你可以将现有代码封装到 lambda 函数中，然后在并行策略中使用该封装函数。这在并行化代码时能减少代码更改，并可简化某些并行构造的使用。

> 请务必在编译器中启用 lambda 支持！在 Intel 编译器中，使用 `/Qstd=c++0x` 选项。

## 并行化循环

循环是添加并行性最自然的位置之一。在循环可以有效并行化之前，需要满足以下两个要求：

- 每个循环中必须有足够的工作量。任何被并行化的循环都应是热点。有关代码中热点的更多信息，请参见第 6 章“在哪里并行化”。

- 每个循环迭代必须彼此独立。例如，迭代 a 不能依赖于迭代 n-1 才能正确执行。

循环的执行顺序并不重要。

本章讨论了两种循环构造（for 循环和 while 循环）及其两种变体（嵌套 for 循环和归约 for 循环）。

### for 循环

你可以使用 Cilk Plus 的 `cilk_for`、OpenMP 的 `#pragma omp for` 和 TBB 的 `parallel_for` 来并行化 C/C++ for 循环。

### Cilk Plus cilk_for 循环

Cilk Plus 有其自身的串行 for 循环等价物。通过用 cilk_for 循环替换标准 for 循环，循环内的迭代会在可用的工作线程之间共享。以下代码展示了一个简单的 cilk_for 循环：

```
#include <cilk/cilk.h>
cilk_for (int i=0; i < 100;i++)
{
    work(i);
}
```

以下是使用 STL 向量和迭代器的 cilk_for 循环示例：

```
cilk_for (T::iterator i(vec.begin()); i != vec.end(); ++i)
{
    Work(i);
}
```

cilk_for 循环必须遵循以下准则：

- 循环变量可以在 C 中预先声明，但在 C++ 中不行。

- 必须只有一个循环控制变量。

- 循环控制变量不得在循环体中被修改。

> 循环启动后不得更改终止条件。
> 循环体中不允许使用 break 或 return 语句。
> 只要目标位于循环体内，即可使用 goto。
> 循环不能绕回。
> 不允许无限循环。

负载均衡由 Cilk Plus 运行时自动执行。`cilk_for` 循环采用分治策略。循环会被反复划分为多个块，直到达到最小大小（即 _粒度大小_）。随后，每个块会在可用的工作线程之间共享。

你可以通过更改粒度大小和工作线程数量来影响循环的性能。

### 粒度大小

粒度大小用于控制每个块最多可包含的循环次数。通常，你无需担心设置粒度大小的值；Cilk Plus 运行时会自动设置该值。你可以使用 `cilk_grainsize` pragma 指定粒度大小：

```
#pragma cilk_grainsize = 1
```

增大粒度大小可减少并行化开销，但可能导致并行性变差。

默认粒度大小的值在 8 到 512 之间，并使用以下公式计算：

Grain size = min (512, number-of-loops / (8 * number-of-workers))

### 工作线程数量

你可以使用环境变量 `CILK_NWORKERS` 或 Cilk Plus API 命令 `__cilkrts()` 来设置工作线程数量。该命令将工作线程数量设置为 20：

```
__cilkrts("nworkers", "20");
```

### 循环控制变量

你可以为循环控制变量使用不同的类型，包括你自己的自定义类型。无论使用哪种类型，它都必须具备：

> 确定循环范围大小的方法
> 计算两个此类变量之差的运算符
> 递增或递减变量的运算符

有关此主题的更多信息，请参阅 Intel Composer XE 在线帮助。

### OpenMP for 循环

`#pragma omp for` 语句是一种工作共享构造，它导致循环由线程池并行执行。在以下代码示例中，线程池由 `#pragma omp parallel` 语句创建。随后，for 语句的循环由不同线程并行执行。

```
#pragma omp parallel
{
  #pragma omp for
  for (int i=0; i < 100;i++)
  {
    work(i);
  }
} // end of parallel region
```

此代码中的两个 pragma 可以合并为一个 pragma，即 `#pragma omp parallel for`。

在循环结束处，存在一个隐式屏障，所有线程都会等待直到最后一个线程完成。如果向 `#pragma omp for` 语句添加 nowait 子句，则不会有屏障，线程可以自由继续执行下一部分代码。

### 影响调度

你可以使用 schedule 子句修改 for 循环的运行时行为。以下是三种最常用的子句：

- `#pragma omp for schedule (static, chunk_size)` — 线程数被划分为 chunk_size，并以轮询方式在线程池中调度。当未指定 chunk_size 时，块的数量与线程数量相同。

- `#pragma omp for schedule (dynamic, chunk_size)` — 块由线程请求。当线程空闲时，它会请求一个新块。当未指定 chunk_size 时，chunk_size 为 1。

- `#pragma omp for schedule (guided, chunk_size)` — 每个线程被分配一个大于 chunk_size 的工作块。当每个线程请求新块时，块的大小会递减，直到变为 chunk_size。当未指定 chunk_size 时，chunk_size 为 1。

### 线程数量

你可以使用环境变量 OMP_NUM_THREADS 或 API 调用 omp_set_num_threads(num) 来设置线程数量。如果你构建的应用程序包含以下代码，并将环境变量设置为 2（set OMP_NUM_THREADS=2），则第一个循环将在两个线程之间共享，第二个循环将在五个线程之间共享。

```
void do_work()
{
  #pragma omp parallel for
  for (int i=0; i < 100;i++)
  {
    work(i);
  }
}
```

```
omp_set_num_threads(5)
#pragma omp parallel for
for (int j=0; j < 100;j++)
{
    work(j);
}
} // end of parallel region
```

### 循环控制变量

循环控制变量可以是有符号/无符号整数、C++ 迭代器或指针类型。例如，以下代码使用指针作为控制变量：

```
#include <stdio.h>
int main()
{
    char mem[10] = { 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j' };
    #pragma omp parallel for
    for ( char * p = mem; p < &mem[10]; p++)
    {
        printf("%x%p:%c\n", p, *p);
    }
    return 0;
}
```

### TBB for 循环

以下示例使用 parallel_for 构造的紧凑版本，可对整数范围进行迭代。要执行的代码被封装在 lambda 函数中。

```
#include <tbb.h>
.
.
parallel_for( size_t(0), 100, [=](size_t i) {
    work(i);
} // end of lambda code
} // end of parallel_for
```

### 嵌套 for 循环

当你并行化嵌套循环时，通常只是并行化外层循环。但是，在某些情况下，你应考虑同时并行化内层循环，或者只并行化内层循环而非外层循环。例如，请考虑以下代码：

```
for(int i = 0; i<5;++i)
    for(int j = 0; j < 100; j++)
    {
        Work(i*100 + j);
    }
```

你可以看到

- 外层循环的迭代次数较少，远低于内层循环。

- 外层循环的迭代次数可能少于可支持的硬件线程数量。

