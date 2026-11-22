

## 采用简单方法

本章使用的三种编程模型——Cilk Plus、OpenMP 和 TBB——都支持不同的复杂度和抽象级别。本章的意图是尽可能保持较高的抽象级别，方法如下：

- 以任务而非线程思考。所有编程示例都专注于需要完成什么工作，而不关心线程。重点在于工作共享和依赖自动调度。不会提出“我有多少个线程？”这个问题。

- 使用 lambda 函数而非主体对象（TBB 特有）。TBB 最初发布时，并行代码片段必须嵌入到新的 C++ 类中，进而用于创建主体对象。自 C++11 标准引入以来，现在可以对许多 TBB 模板使用 lambda 函数来代替。这减少了需要编写的样板代码量，从而产生更简单的代码。

- 保持简单。本章不尝试描述复杂的解决方案。所有示例都使用高级抽象，避免任何复杂的内容。如果您的并行编程需要精细控制，或者需要使用不同类型的调度，示例中使用的高级并行抽象可能不适合您的需求。

- 代码示例类似于 ANSI C，而非完整的 C++。如果您热衷于编写优秀的 C++ 程序，这无疑会让您恼火。这样做的原因是让代码对非 C++ 程序员也可访问。此处的代码示例相当容易分类（如同编写 C++ 代码）。

本章不打算教您关于 Cilk Plus、OpenMP 或 TBB 的所有内容。您可以在第 8 章“检查错误”中了解更多关于如何处理数据竞争的内容，以及在第 9 章“调优并行应用程序”中了解更多关于调度和调优的内容。

## Lambda 函数的优雅之处

Lambda 函数包含在 C++11 标准中（以前称为 C++0x），并提供一种就地声明函数主体的方法。它们有时被称为匿名函数或函子。

图 7-2 显示了 lambda 函数的语法。在函数体内，您可以引用外部变量；capture_mode 选项定义这些变量如何获取其值。

```
[capture_mode](formal_parameters) => return_type (body)
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_216_0.png)

图 7-2：Lambda 函数的语法

清单 7-1 展示了将 lambda 函数与标准模板库（STL）for_each 方法结合使用的示例。该程序检查 Message 字符串中的每个字符，并计算有多少个空格。

### 清单 7-1：使用 lambda 函数

```
#include <iostream>
#include <algorithm>
using namespace std;
int main()
{
    int Spaces = 0;
    char Message[]="The Beauty of Lambda!";
    for_each
    (
        Message,
        Message + sizeof(Message), // end of string
        // The lambda function
        [&Spaces] (char c) { if (c == ' ') Spaces++;} // end of for_each
    );
    cout << "<" << Message << ">" << " has " << Spaces << " spaces" << endl;
}
```

第 14 行包含 lambda 函数，它接受 c 参数并检查它是否为空格。如果是，该函数会递增 Spaces 变量，该变量已通过引用显式捕获到 lambda 函数中。您不必显式捕获变量；可以依赖编译器自动为您捕获它们。例如，您可以使用以下代码替换第 14 行：

```
[&] (char c) { if (c == ' ') Spaces++; }
```

在并行性上下文中，lambda 函数的优雅之处在于，您可以将现有代码包装在 lambda 函数中，然后在并行策略中使用包装后的函数。这在并行化代码时会减少代码更改，并可以简化某些并行构造的使用。

> 请务必在编译器中启用 lambda 支持！在 Intel 编译器中，使用 /Qstd=c++0x 选项。

## 并行化循环

循环是添加并行性最自然的位置之一。在循环可以有效并行化之前，需要满足以下两个要求：

- 每个循环中必须有足够的工作量。任何被并行化的循环都应该是热点。请参阅第 6 章“在哪里并行化”，以了解有关代码中热点的更多信息。

- 每个循环迭代必须独立于任何其他迭代。例如，迭代 n 不能依赖于迭代 n-1 才能正确执行。

循环执行的顺序并不重要。

本章考虑了两种循环构造：for 循环和 while 循环，以及两种变体：嵌套 for 循环和归约 for 循环。

### for 循环

您可以使用 Cilk Plus 的 cilk_for、OpenMP 的 #pragma omp for 和 TBB 的 parallel_for 来并行化 C/C++ for 循环。

### Cilk Plus cilk_for 循环

Cilk Plus 有其自身的串行 for 循环等价物。通过用 cilk_for 循环替换标准 for 循环，循环内的迭代会在可用的工作线程之间共享。以下代码显示了一个简单的 cilk_for 循环：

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

- 循环控制不得在循环体中修改。

- 循环开始后，不应更改终止条件。

- 循环体中不允许使用 break 或 return 语句。

- 您可以使用 goto，只要目标在循环体内。

- 循环不能环绕。

- 不允许无限循环。

负载平衡由 Cilk Plus 运行时自动执行。`cilk_for` 循环使用分治策略。循环会被反复分割成块，直到达到最小大小，称为 _粒度_。然后将每个块在可用的工作线程之间共享。

您可以通过更改粒度和工作线程数量来影响循环的性能。

#### 粒度

粒度用于控制每个块可以包含的最大循环数。通常，您不需要担心设置粒度值；Cilk Plus 运行时会自动设置该值。您可以使用 `cilk_grainsize` pragma 指定粒度：

```
#pragma cilk_grainsize = 1
```

增大粒度会减少并行化开销，但可能导致并行性变差。

默认粒度值在 8 到 512 之间，并使用以下公式计算：

Grain size = min (512, number-of-loops / (8 * number-of-workers))

#### 工作线程数量

您可以使用环境变量 `CILK_NWORKERS` 或使用 Cilk Plus API 命令 `__cilkrts()` 来设置工作线程数量。此命令将工作线程数量设置为 20：

```
__cilkrts("nworkers", "20");
```

#### 循环控制变量

您可以使用不同的类型（包括您自己的自定义类型）作为循环控制变量。无论使用哪种类型，它都必须具有：

- 确定循环范围大小的方法

- 用于计算两个此类变量之间差值的运算符

- 用于递增或递减变量的运算符

有关此主题的更多信息，请参阅 Intel Composer XE 在线帮助。

### OpenMP for 循环

#pragma omp for 语句是一个工作共享构造，它导致循环由线程池并行执行。在以下代码示例中，线程池由 #pragma omp parallel 语句创建。然后，for 语句的循环由不同的线程并行执行。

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

此代码中的两个 pragma 可以合并为一个 pragma，#pragma omp parallel for。

在循环结束处，有一个隐式屏障，所有线程都会等待直到最后一个线程完成。如果向 #pragma omp for 语句添加 nowait 子句，则不会有屏障，线程将可以自由继续执行下一部分代码。

#### 影响调度

您可以使用 schedule 子句修改 for 循环的运行时行为。以下是三种最常用的子句：

- #pragma omp for schedule (static, chunk_size) — 线程数量被分成 chunk_size，并在线程池中以轮询方式调度。当未指定 chunk_size 时，块数与线程数量相同。

- #pragma omp for schedule (dynamic, chunk_size) — 块由线程请求。当线程空闲时，它会请求一个新块。当未指定 chunk_size 时，chunk_size 为 1。

- #pragma omp for schedule (guided, chunk_size) — 每个线程被分配一个大于 chunk_size 的工作块。当每个线程请求新块时，块的大小会减小，直到变为 chunk_size。当未指定 chunk_size 时，chunk_size 为 1。

#### 线程数量

您可以使用环境变量 OMP_NUM_THREADS 或 API 调用 omp_set_num_threads(num) 来设置线程数量。如果构建包含以下代码的应用程序，然后将环境变量设置为两个（set OMP_NUM_THREADS=2），则第一个循环将在两个线程之间共享，第二个循环将在五个线程之间共享。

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

