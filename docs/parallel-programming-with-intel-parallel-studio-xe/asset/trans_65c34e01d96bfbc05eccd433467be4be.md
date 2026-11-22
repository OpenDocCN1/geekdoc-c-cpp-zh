

这种并行性不可扩展——也就是说，一旦将核心数与并行线程数匹配，程序的性能将不再提升。它仍然值得考虑，尤其是当你有两个或多个消耗大量时间的代码块时。在本节中，一系列简短的函数调用以两种不同的方式并行化，如图 7-4 所示。

图 7-4 (a) 显示了串行程序的布局，以及两种并行模式。在图 7-4 (b) 中，所有三个函数并行运行。图 7-4 (c) 假设 Work1() 和 Work2() 存在依赖关系，因此必须通过在同一并行线程中运行它们来保持执行顺序。

每种方案的潜在加速比受程序中并行线程数量的限制。例如，图 7-4 (c) 只有两个并行线程，其最大潜在加速比在 2 核 CPU 上实现。如果在 3 核 CPU 上运行代码，运行速度不会更快。同样，图 7-4 (b) 的最大加速比将在 3 核 CPU 上实现。

在并行化部分的末尾，有一个屏障，只有在所有线程都完成各自线程的执行后才能跨越。

![](img/95510668a15e5b51abb9eb70491c7c24_227_0.png)

图 7-4：功能并行性

## 串行版本

清单 7-4 包含代码的串行版本，包含三个函数：Work1()、Work2() 和 Work3()。每个函数在入口和退出处打印一条消息。Delay() 函数通过遍历大循环来减慢执行时间。

如果您决定构建本节中的任何示例，请使用 /Od (Windows) 或 -O0 (Linux) 编译器标志进行未优化构建；否则，编译器会“优化掉”大部分代码。

```cpp
#include <stdio.h>
void Delay() {for (int i=0; i < 100000000; i++);}
void Work1() {printf("Start 1\n");Delay();printf("End 1\n");}
void Work2() {printf("Start 2\n");Delay();printf("End 2\n");}
void Work3() {printf("Start 3\n");Delay();printf("End 3\n");}

int main()
{
    Work1();
    Work2();
    Work3();
}
```

## Cilk Plus

您可以使用 `cilk_spawn` 关键字来并行化代码段。清单 7-5 和 7-6 分别显示了两个版本 (b) 和 (c)。在两个示例的末尾，使用 `cilk_sync` 关键字放置一个屏障，如图 7-4 所示。在这个特定示例中，`cilk_sync` 实际上并不需要，因为编译器会在每个包含 `cilk_spawn` 的函数末尾自动插入一个隐式 `cilk_sync`。

在第一个示例中，所有三个函数并行执行，前提是有足够的工作线程可用。

在第二个示例中，您可以看到 lambda 函数在将 `Work1()` 和 `Work2()` 包装在一起以便在同一线程内串行执行方面有多么有用，而该线程又与 `Work3()` 并行执行。

```cpp
#include <cilk/cilk.h>
.
.
int main()
{
    cilk_spawn Work1();
    cilk_spawn Work2();
    Work3();
    cilk_sync; // not really needed, because there is an implicit sync here
}
```

## 清单 7-6：Cilk Plus 功能并行性版本 (c)

```cpp
#include <cilk/cilk.h>
.
.
.
int main()
{
    cilk_spawn {
        Work1();
        Work2();
    }
    Work3();
    cilk_sync; // not really needed, because there is an implicit sync here
}
```
代码片段 Chapter7/7-6.cpp

## OpenMP

在 OpenMP 中，您可以使用 sections 构造来划分和执行代码块，如清单 7-7 和 7-8 所示。sections 构造必须位于并行区域中。在以下示例中，parallel 和 section 构造被连接在一起形成单个语句。

在第一个示例中，Work1()、Work2() 和 Work3() 并行执行。在第二个示例中，包含 Work1() 和 Work2() 的第一个代码块与 Work3() 并行运行。

## 清单 7-7：OpenMP 功能并行性版本 (b)

```cpp
int main()
{
    #pragma omp parallel sections
    {
        #pragma omp section
        Work1();
        #pragma omp section
        Work2();
        #pragma omp section
        Work3();
    }
}
```
代码片段 Chapter7/7-7.cpp

## 清单 7-8：OpenMP 功能并行性版本 (c)

```cpp
int main()
{
    #pragma omp parallel sections
    {
        #pragma omp section
        Work1();
        Work2();
        #pragma omp section
        Work3();
    }
}
```

## TBB

清单 7-9 和 7-10 展示了如何使用 TBB parallel_invoke 模板并行运行三个函数。在撰写本文时，您可以传递给 parallel_invoke 的最大参数数量为十。

## 清单 7-9：TBB 功能并行性版本 (b)

```cpp
#include <tbb/tbb.h>
.
.
.
int main()
{
    tbb::parallel_invoke(
        []{ Work1(); },
        []{ Work2(); },
        []{ Work3(); }
    );
}
```

## 清单 7-10：TBB 功能并行性版本 (c)

```cpp
#include <tbb/tbb.h>
.
.
.
int main()
{
    tbb::parallel_invoke(
        []
        {
            Work1();
            Work2();
        },
        []{ Work3(); }
    );
}
```

同样，您可以看到 lambda 函数在简化 parallel_invoke 调用方面有多么有用。

## 并行化递归函数

递归是许多程序中非常常见的模式，并且相对容易并行化。图 7-5 显示了一个递归函数 Work()。

![](img/95510668a15e5b51abb9eb70491c7c24_231_0.png)

图 7-5：递归构造

递归函数具有三个特征：

- 函数调用自身。
- 最终会达到一个退出条件。
- 与任何 C 函数一样，每个被调用的函数都有自己的堆栈，保存其自身的变量和参数。

与任何要进行多线程处理的代码一样，您的递归函数主体应该执行相当数量的工作；否则，您可能最终只是减慢代码速度。如果您的递归函数主体工作量不大，您可能会发现将递归代码转换为面向循环的代码，然后使用已经讨论过的一种并行循环结构会更好。

### 串行版本

清单 7-11 显示了一个递归函数 Work()。首次调用函数时，会传递已初始化为零的 i 参数。每次 Work() 调用自身时，都会传入 i + 1 的值。

进入函数时，会检查退出条件 if (i>4)。如果测试满足，函数返回；否则，它将继续进行递归调用。Work() 在递归调用前后打印一条消息。

在此示例中，递归将嵌套四层深后再返回，并在通过递归调用返回时展开其堆栈。

## 清单 7-11：串行递归函数

```cpp
#include <stdio.h>
void Delay() { for (int i=0; i < 100000000; i++); }
void Work(int i)
{
    if(i > 4)
        return;
    printf("%d\n", i);
    Work(i + 1);
    Delay();
    printf("%d\n", i);
}
int main()
{
    int i = 0;
    Work(i);
}
```

## Cilk Plus

您可以使用 cilk_spawn 关键字来并行化递归函数。在清单 7-12 中，对串行版本的唯一修改是在递归调用 Work() 前添加 cilk_spawn。

## 清单 7-12：Cilk Plus 递归函数

```cpp
#include <cilk/cilk.h>
void Delay() { for (int i=0; i < 100000000; i++); }
void Work(int i)
{
    if(i > 4)
        return;
    printf("%d\n", i);
    cilk_spawn Work(i + 1);
    Delay();
    printf("%d\n", i);
}
int main()
{
    int i = 0;
    Work(i);
}
```

## OpenMP

清单 7-13 中的递归 OpenMP 示例使用任务。在 `main()` 函数中，声明了一个包含单线程大括号的并行区域。在并行任务中调用 `Work()` 函数。

`Work()` 内部的递归调用被封装在一个 OpenMP 任务中。任务创建的那一刻，它就可以开始执行。每个递归调用都会创建一个新任务，该新任务随后可以与任何现有任务并行运行。

## 清单 7-13：OpenMP 递归函数

```cpp
void Work(int i)
{
    if(i > 4)
        return;
    #pragma omp task firstprivate(i)
    {
        printf("%d\n",i);
        Work(i + 1);
        Delay();
        printf("%d\n",i);
    }
}

int main()
{
    int i = 0;
    #pragma omp parallel
    #pragma omp single
    {
        Work(i);
    }
}
```

## TBB

清单 7-14 中的递归程序使用 TBB 任务。代码分三步并行化：

- 通过声明 `task_group` 变量 `g`。
- 将 `Work()` 函数的主体包装在 lambda 函数中，然后使用 `g.run()` 方法将其生成为新任务。
- 在 `main()` 中调用 `Work()` 后添加一个 `g.wait()` 屏障。

## 清单 7-14：TBB 递归函数

```cpp
#include <tbb/tbb.h>
#include <tbb/tbb.h>
void Delay() {for (int i=0; i < 100000000; i++);}
tbb::task_group g;
```

