

```c
#define MALLOC_SIZE 1
#define ARRAY_SIZE 10000000
#include "tbb/scalable_allocator.h"

char * array[ARRAY_SIZE];

int main(int argc, char* argv[])
{
    clock_t start, stop;

    // get the start time
    start = clock();

    // load balance scalable malloc between available workers
    cilk_for(int i = 0; i < ARRAY_SIZE; i++)
    {
        array[i] = (char*)scalable_malloc(MALLOC_SIZE);
    }

    // free the blocks of memory
    cilk_for(int i = 0; i < ARRAY_SIZE; i++)
    {
        scalable_free(array[i]);
    }

    // get the stop time
    stop = clock();

    // display the time taken
    printf("The time was %f seconds\n", (double)(stop - start)/1000.0);

    return 0;
}
```

代码片段 ChapterN-1.cpp

在双核 PC（Intel Mobile Core 2 Duo T7300）上使用可扩展内存分配器，代码完成耗时 1.8 秒。当使用普通的 malloc 和 free 内存分配函数时，代码完成耗时 12.6 秒。这种加速是通过将 Cilk Plus 并行性与 TBB 可扩展分配器相结合实现的。普通 malloc 函数通过在其部分内部代码周围加锁来确保线程安全。锁使代码线程安全，但也会减慢代码速度。scalable_malloc 函数没有锁，这意味着并行代码运行速度快得多。

## Cilk 关键字和数组表示法

清单 1-2 展示了使用 Cilk Plus 不同功能的示例。代码利用了 CPU 核心和向量单元提供的并行性。在第 2 行和第 3 行声明的函数将两个参数 x 和 y 相加并返回新值。__declspec(vector) 关键字导致编译器为函数 ef_add 生成短向量版本。然后将此元素函数应用于第 12 行、第 18 行和第 24 行中的数组的每个元素。

## 清单 1-2：使用 Cilk 关键字和数组表示法的示例

```
1: #include <cilk/cilk.h>
2: __declspec (vector) double ef_add (double x, double y) (
3: return x + y;
4: }
5: int main ()
6: {
7: double a[5];
8: double b[] = {1,2,3,4,5};
9: double c[] = {6,7,8,9,10};
10:
11: // apply function to whole array
12: a[:] = ef_add(b[:], c[:]);
13:
14: a[:] = 0;
15: int n = 2;
16: int s = 1;
17: // apply function to a sub range
18: a[0:n:s] = ef_add(b[0:n:s], c[0:n:s]);
19:
20: a[:] = 0;
21: // apply function in parallel
22: cilk_for (int j = 0; j < n; ++j)
23: {
24: a[j] = ef_add(b[j], c[j]);
25: }
26: }
```

代码片段 Chapter1/v1-2.cpp

三个数组（a、b 和 c），在该代码片段之外声明，都是 double 类型的数组。ef_add 函数以三种不同的方式应用于数组 a：

- 对整个数组 — 第 12 行是将函数 ef_add 应用于完整数组的示例。数组 b 的每个元素与数组 c 的每个元素相加，结果写入数组 a 的每个元素。
  ```
  a[:] = ef_add(b[:], c[:]);
  ```

- 对数组的一部分 — 第 18 行是将函数 ef_add 应用于数组一部分的示例。计算应用于数组的子范围，其中 n 为操作长度，s 为步长值：
  ```
  a[0:n:s] = ef_add(b[0:n:s], c[0:n:s]);
  ```

- 并行 — 第 22 行到第 25 行展示了基于循环的并行性示例。cilk_for 构造在可用的工作线程之间负载平衡循环迭代。第 14 行和第 20 行将数组 a 中的所有值设置为零。
  ```
  cilk_for (int j = 0; j < n; ++j)
  {
  a[j] = ef_add(b[j], c[j]);
  }
  ```

第 12 行和第 18 行的代码会导致编译器生成调用向量函数的串行代码。第 22 行到第 25 行的示例会生成调用向量函数的并行代码。

> 有关数组表示法语法的更多详细信息，请参见第 2 章，“Parallel Studio XE 概述”，和第 4 章，“生成优化代码。”

## 并行编程错误

向代码添加并行性会使开发人员面临新类别的编程错误。某些错误可以通过代码检查或通过将代码运行过静态分析工具（例如 lint）来发现。其他错误则难以发现得多，只能在运行时使用动态分析工具检测。以下线程问题是最常见的。

### 数据竞赛

当两个或多个并行运行的线程访问同一内存位置，并且至少有一个线程尝试在不使用任何同步机制的情况下写入该内存位置时，就会发生数据竞赛。

您可以通过以下方式避免数据竞赛：

- 将全局数据设为每个任务或线程的局部数据。
- 通过使用栈变量或自动变量来降低变量的作用域。
- 使用原子操作。
- 作为最后手段，使用锁和互斥量来保护共享资源。锁和互斥量是低级同步原语，可有效地将对共享资源的访问串行化。

检测数据竞赛的最简单方法是使用正确性工具，例如 Intel Parallel Inspector XE（参见第 8 章，“检查错误”）。

### 确定性竞赛

当程序仅在并行部分按特定顺序执行时才能产生正确结果时，就会发生确定性竞赛。

假设您有一个监控燃气炉温度上升的程序：

1. 它获取当前温度。
2. 它等待四秒。
3. 它获取新温度。
4. 如果新温度比第一个温度高 10 度或更多，程序会减少气体流量。

每个步骤都必须按正确顺序执行；否则，程序的逻辑将被破坏。让步骤 1–3 并行运行将是一个错误，因为无法保证哪个步骤会先运行。

### 死锁

当两个线程无休止地互相等待，都无法完成时，就会发生死锁。请考虑以下两个代码示例。乍看之下它们似乎相同；事实上，它们本应相同。然而，仔细检查后，您会发现关键区域 l1 和 l2 在两个代码片段中的使用顺序不同。关键区域使用 Win32 同步对象来控制对代码行的访问，并充当守门人。

Win32 API 调用 EnterCriticalSection 和 LeaveCriticalSection 充当封闭代码的守门人。这些调用之间的代码只能在一个线程上执行。

逐行查看两组代码可以发现问题。假设一个线程正在执行以下代码：

```
DWORD WINAPI threadA(LPVOID arg)
{
    EnterCriticalSection(&l1);
    EnterCriticalSection(&l2);
    processA(data1, data2);
    LeaveCriticalSection(&l2);
    LeaveCriticalSection(&l1);
    return(0);
}
```

同时，第二个线程正在执行以下代码：

```
DWORD WINAPI threadB(LPVOID arg)
{
    EnterCriticalSection(&l2);
    EnterCriticalSection(&l1);
    processB(data2, data1);
    LeaveCriticalSection(&l1);
    LeaveCriticalSection(&l2);
    return(0);
}
```

当第一个线程遇到 EnterCriticalSection(&l1) 行时，它会为自己独占该代码的使用权，受关键区域对象 l1 的保护。

同时，当第二个线程遇到 EnterCriticalSection(&l2) 行时，它会为自己独占该代码的使用权，受关键区域对象 l2 的保护。

现在回到第一个线程。它尝试执行下一行 EnterCriticalSection(&l2)，但必须等待，因为关键区域对象 l2 已被第二个线程使用。

同样，第二个线程无法执行下一行 EnterCriticalSection(&l1)，因为关键区域 l1 已被第一个线程使用。

因此，我们发生了死锁——第一个线程在等待第二个线程释放 l2，而第二个线程在等待第一个线程释放 l1。

大多数死锁可以通过使用一致的锁获取顺序来避免。与数据竞赛一样，检测死锁的最简单方法是使用正确性工具，例如 Intel Parallel Inspector XE。

