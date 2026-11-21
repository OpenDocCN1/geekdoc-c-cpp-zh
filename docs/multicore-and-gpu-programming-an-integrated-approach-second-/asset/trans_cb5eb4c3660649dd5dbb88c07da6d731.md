

## 时间测量

### C.1 简介

高分辨率时间测量是计算性能和跟踪系统中事件的关键能力。这既可用于性能分析，也可用于调试。毕竟，底线是通过在应用程序中引入线程、GPU 计算等可以节省多少时间。

时间测量可分为绝对时间或相对时间。绝对时间或普遍时间的概念可以追溯到艾萨克·牛顿，许多人会争论说在广义相对论时代之后不存在绝对时间！在我们的语境中，绝对时间也没有立足之地，因为我们关注的是时间跨度。

后续各节中常用的一种模式是相减时间戳。各种库提供的时间函数通常从某个固定时间点开始测量时间，例如程序执行开始、系统启动时间，或距某个固定时间点的距离（通常是 1970 年 1 月 1 日 00:00）。

应当注意，系统时钟可能会被操作系统执行的时间调整所修改。许多系统运行守护进程，通过 NTP 协议定期将系统时间与互联网时间服务器同步。实时时钟调整通常每天执行一次，但它们可能会产生巨大的时间差异，例如，测得的持续时间可能非常大，甚至为负数！在这种情况下，应将结果视为无效并丢弃，并重复实验。

### C.2 POSIX 高分辨率定时

可移植操作系统接口（POSIX）是 IEEE 标准，定义了一组 API。POSIX 的设计旨在在源代码级别提供跨平台兼容性。使用 POSIX 函数编写的程序可以在任何提供 POSIX 兼容性的系统上重新编译并执行。

POSIX 定义了一组用于高分辨率定时的函数：

```
int clock_getres(clockid_t clk_id, struct timespec *res); // return
the clock resolution of the specified clock
int clock_gettime(clockid_t clk_id, struct timespec *tp); // return
the time according to the specified clock
```

这些函数定义在头文件 time.h 中，程序链接过程中必须使用 -lrt 开关。

两个函数成功时返回 0，失败时返回 -1，它们操作的一对参数类型如下：

- clockid_t：标识要查询的时钟的整数。可以支持多种时钟，可以是系统范围、特定于进程，甚至特定于线程。最重要的几种由符号常量表示，如下：
  - CLOCK_REALTIME：系统范围的实时时钟。
  - CLOCK_MONOTONIC：表示从某个未指定的起点开始的时间。
  - CLOCK_PROCESS_CPUTIME_ID：特定于进程的计时器。
- struct timespec：包含两个整数字段，分别表示秒和纳秒：

```
struct timespec {
    time_t  tv_sec;         /* seconds  */
    long    tv_nsec;        /* nanoseconds */
};
```

给定 struct timespec 的实例 ts，时间为 ts.tv_sec + ts.tv_nsec/1000000000.0

有了上述函数，我们可以编写一组函数，方便地测量程序执行中从指定时刻开始的时间。时间可以表示为整数的纳秒，也可以表示为浮点数的秒，如清单 C.1 所示。

清单 C.1：利用 POSIX 高分辨率定时函数测量执行时间的示例。hrclock_sec（hrclock_nsec）函数返回自 time0_nsec 变量初始化以来的时间（以秒（纳秒）为单位）。

```
// File: clock_example.cpp
...
#include <time.h>
long time0_nsec = 0;
double time0_sec = 0;
...
//********** hrclock_sec () **********
{
    timespec ts;
    clock_gettime (CLOCK_REALTIME, &ts);
    double aux = ts.tv_sec + ts.tv_nsec / 1000000000.0;
    return aux - time0_sec;
}
...
long hrclock_nsec ()
{
    timespec ts;
    clock_gettime (CLOCK_REALTIME, &ts);
    long aux = ts.tv_sec * 1000000000 + ts.tv_nsec;
    return aux;
}
//****************************************************
int main ()
{
    time_nsec = hrclock_nsec ();
    time_nsec = hrclock_nsec ();
    sleep (1);
    cout << hrclock_nsec () << endl;
    cout << hrclock_nsec () << endl;
    return 0;
};
```

### C.3 C++11 中的定时

在过去十年中，C++ 飞速发展，引入了新的语言特性和标准库功能。C++20 以 chrono 库的扩展形式引入了更多功能，主要集中在日历和时区功能上。本节讨论成为 C++11 标准一部分的 chrono 库。

<chrono> 头文件提供了 high_resolution_clock 类，我们可以通过调用其 now() 静态方法将其用于定时目的。后者返回一个 std::chrono::time_point 实例，表示时钟的当前值。

两个 time_point 对象之间的差值是一个 duration 对象，可以通过使用 duration_cast 模板函数将其转换为不同的时间单位：

```
#include <chrono>
using namespace std::chrono;
...
auto t1 = high_resolution_clock::now();
// do something
auto t2 = high_resolution_clock::now();
auto dur = t2-t1;
cout << duration_cast<milliseconds>(dur).count() << endl;
```

duration 类重载了所有基本算术和关系运算符，从而方便地操作时间跨度。上述语句中的 milliseconds 符号常量是 chrono 库提供的一组用于控制转换结果的常量的一部分。该组包括：

- std::chrono::nanoseconds
- std::chrono::microseconds
- std::chrono::milliseconds
- std::chrono::seconds
- std::chrono::minutes
- std::chrono::hours

count() 方法以指定的时间单位返回持续时间。

### C.4 Qt 中的定时

Qt 提供了一个用于定时事件的便捷类：QTime。支持的最有用方法如下：

```
void QTime::start(); // Set the time in the QTime object to the current time.
int QTime::elapsed(); // Returns the number of milliseconds passed since the previous call to start() or restart().
int QTime::restart(); // Set the time in the QTime object to the current time, and returns the elapsed time in milliseconds since the previous call to start() or restart().
```

使用 QTime 进行定时非常简单，如以下示例所示：

```
...
QTime t;
t.start();
do_something();
printf("Time elapsed %i (ms)\n", t.elapsed());
```

### C.5 OpenMP 中的定时

OpenMP 提供了一种形式的定时函数：

```
double omp_get_wtime( void );
```

该函数返回从“过去某个时间”以来经过的时间。

所用计时器的分辨率由以下函数报告：

```
double omp_get_wtick( void );
```

程序某部分的持续时间可以通过减去两次 omp_get_wtime() 函数的读数来估计，如以下示例所示：

```
```cpp
double timeStart, timeEnd;
timeStart = omp_get_wtime();
// do something
timeEnd = omp_get_wtime();
cout << "Total time spent : " << timeEnd - timeStart << endl;
```
```

### C.6 MPI 中的定时

就定时而言，MPI 提供了两个函数：MPI_Wtime（墙钟时间）和 MPI_Wtick。前者读取系统时钟，后者以每个刻度的秒数返回时钟的分辨率。它们的语法如下：

```
```cpp
double MPI_Wtime( void );
double MPI_Wtick( void );
```
```

MPI_Wtime 返回从过去某个未指定时间以来的时间。因此，单个返回值没有意义，但通过减去两次该函数的读数，我们可以测量一个时间跨度。

```
```cpp
double timeStart, timeEnd;
timeStart = MPI_Wtime();
// do something
timeEnd = MPI_Wtime();
cout << "Total time spent : " << timeEnd - timeStart << endl;
```
```

### C.7 CUDA 中的定时

CUDA 中的定时与事件和流的使用本质上相关，如第 6.7.5.1 节所述。CUDA 内核启动是异步的，即主机立即返回而不等待 GPU 完成其任务。主机可以通过在流中插入 cudaEvent_t 对象来测量 GPU 上事件的定时。

清单 C.2 提供了如何使用事件来插桩 CUDA 程序的示例。

清单 C.2：使用事件插桩 CUDA 程序的示例。

```
```cpp
1 cudaStream_t str;
2 cudaEvent_t startT, endT;
3
4 float duration;
5

```
```

