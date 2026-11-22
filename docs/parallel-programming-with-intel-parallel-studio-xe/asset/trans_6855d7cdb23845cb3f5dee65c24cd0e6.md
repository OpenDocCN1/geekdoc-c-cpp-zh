

## LISTING 3-3: Cilk Plus 并行化程序的最终版本

线程可以访问其自身的变量私有副本，即 _视图_，并且仅操作此副本。当并行线程结束时，它们对变量的视图结果会异步合并到单个共享变量中。这消除了数据竞争的可能性，而无需耗时的锁。

Cilk Plus 归约器在普通非局部共享变量定义的位置进行定义。请记住，这里的 _非局部_ 是指自动变量和静态函数变量以及程序全局变量。Cilk Plus 归约器必须在其将要使用的并行代码段作用域之外定义。

要将 Cilk Plus 归约器添加到代码中，请执行以下步骤：

- 1. 添加额外的头文件声明：
  ```
  #include <cilk/reducer_opadd.h>
  ```

- 2. 删除程序顶部中 `sum` 和 `total` 的声明。

- 3. 将变量 `sum` 和 `total` 重新声明为 Cilk Plus 归约器。归约器隐式地将变量重置为 0，但明确说明你想要什么始终是个好主意。这能让你拥有更多控制权。
  ```
  cilk::reducer_opadd<long int> sum(0);
  cilk::reducer_opadd<double> total(0.0);
  ```
  将这些放在外层循环中，替换以下语句：
  ```
  sum = 0;
  total = 0.0;
  ```
  这样可确保在外层循环的每次迭代中，`sum` 和 `total` 都会被重置为零。

- 4. 将 `printf` 语句更改为使用归约器函数 `get_value()`，它可提供归约器变量的合并值：
  ```
  printf("Time Elapsed %10d mSecs Total=%lf Check Sum = %ld\n",
         (int)elapsedtime, total.get_value(), sum.get_value() );
  ```

- 5. 生成并重新运行程序，以确保结果正确。

Listing 3-3 给出了最终的 Cilk Plus 程序。

```
// Example Chapter 3 Cilk Plus Program
#include <stdio.h>
#include <windows.h>
#include <cmsystem.h>
#include <math.h>
#include <cilk/cilk.h>
#include <cilk/reducer_opadd.h>
const long int VERYBIG = 100000;
//****************************************************************
int main( void )
{
    int i;
    DWORD starttime, elapsedtime;
//----------------------------------------------------------
    // Output a start message
    printf( "Cilk Plus Parallel Timings \n\n" );
    // repeat experiment several times
    for( i=0; i<6; i++ )
    {
        // get starting time
        starttime = timeGetTime();
        // define check sum and total as reduction variables
        cilk::reducer_opadd<long int> sum(0);
        cilk::reducer_opadd<double> total(0.0);
        // Work Loop, do some work by looping VERYBIG times
        cilk_for( int j=0; j<VERYBIG; j++ )
        {
            // define loop local variables
            long int k;
            double sumx, sumy;
            // increment check sum
            sum += 1;
            sumx = 0.0;
            for( k=0; k<j; k++ )
                sumx = sumx + (double)k;
            sumy = 0.0;
            for( k=j; k>0; k-- )
                sumy = sumy + (double)k;
            if( sumx > 0.0 ) total = total + 1.0 / sqrt( sumx );
            if( sumy > 0.0 ) total = total + 1.0 / sqrt( sumy );
        }
        // get ending time and use it to determine elapsed time
        elapsedtime = timeGetTime() - starttime;
        // report elapsed time
        printf("Time Elapsed %10d mSecs Total=%lf Check Sum = %ld\n",
               (int)elapsedtime, total.get_value(), sum.get_value() );
    }
    // return integer as required by function header
    return 0;
}
//****************************************************************
```

## 运行修正后的应用程序

在修复所有错误并重新生成新的 Release 版本后，图 3-19 显示了该应用程序在 4 核机器上的新计时。同样，这些计时是在 4 核计算机系统上生成的，可能与你的计时不同，具体取决于你运行的系统。

![](img/95510668a15e5b51abb9eb70491c7c24_104_0.png)

FIGURE 3-19: 添加归约器后的 Cilk Plus 并行化程序计时

与图 3-6 所示的速度相比，实现了约 3.74 的加速比。Check Sum 和 Total 值现在是正确的，与程序的串行版本相同。再次运行 Intel Parallel Inspector 显示，数据竞争问题已得到解决。

需要注意的是，使用带有 Cilk Plus 并行化的 Intel C++ 编译器使进程速度大约比图 3-5 中显示的默认 Microsoft C++ 编译器获得的计时快了 13 倍。

## 步骤 4：调整 Cilk Plus 程序

Cilk Plus 通过允许各个并行线程动态地在彼此之间分配工作来工作。在大多数情况下，这会导致一个平衡良好的解决方案；也就是说，每个线程总体上都在做等量的工作。要使用 Intel Parallel Amplifier XE 检查此并发性和效率，请执行以下步骤：

- 1. 如以前一样，从 Parallel Studio 菜单栏启动新分析。

- 2. 从分析类型列表中选择 Concurrency。

- 3. 单击其 Start 按钮运行 Amplifier 进行并发性分析。Amplifier 将运行你的程序并生成新的结果输出。

- 4. 单击下拉按钮（图 3-20）以获取显示信息的替代方式列表，并选择 /Thread/Function/Call Stack。图 3-21 显示了结果。你的实际结果可能与所示不同，具体取决于你的机器有多少个核心。

图 3-21 的顶部窗格按使用顺序显示线程及其利用率。高亮显示的线程 mainCRTStartup 是管理线程，它执行程序的串行部分并创建四个 Cilk Plus 工作线程（适用于 4 核机器）。这些线程在并行执行期间在 4 个核心上并发运行。另外两个线程由操作系统创建，不是 Cilk Plus 工作线程；它们不执行任何工作，可以忽略。

“按利用率划分的 CPU 时间”列通过条形图显示每个线程的使用情况。条形图采用颜色编码，以指示其时间利用率的效率；目标是尽可能大部分显示为 Ideal。所有线程在大部分时间都显示为理想利用。还要注意，条形的长度指示每个线程被使用的时间长度；它们几乎相同，显示执行平衡良好。与以前一样，请注意，显示的时间在你的计算机系统上可能不同。

![](img/95510668a15e5b51abb9eb70491c7c24_105_0.png)

FIGURE 3-20: 按线程并发性选择以查看并发信息

![](img/95510668a15e5b51abb9eb70491c7c24_105_1.png)

FIGURE 3-21: Amplifier 对 Cilk Plus 程序的并发性分析

图 3-21 的底部窗格显示执行期间这些线程的使用情况。它显示线程的分析时间线。你可能需要移动上下窗格之间的边界，并移动显示的各个部分以获得相同的视图，或者只需使用滚动按钮进行查看。

前五条时间线显示主（串行）线程 mainCRTStartup 和四个 Cilk Plus 工作线程的活动。请注意，主线程进行六次工作突发，对应于程序外层循环的迭代，执行一些工作，然后进入并行区域。尝试将外层循环的迭代次数更改为 4 并查看会发生什么。

下一条时间线 CPU Usage 显示使用率几乎始终为 100%。最后一条时间线 Thread Concurrency 显示近 100% 的线程并发使用率。确实，当并发使用率百分比下降时，它与主线程执行串行工作同时发生。

- 5. 目前最后，选择 Amplifier 顶部的 Summary 选项卡以获取摘要信息。向下滚动直到看到图 3-22 所示的视图。这显示了 0、1、2、3 和 4 个线程并发运行时所花费的时间。大部分时间，四个线程都在并发运行，这导致总体平均并发度为 3.74——即通过并行化串行程序实现的加速比。

![](img/95510668a15e5b51abb9eb70491c7c24_106_0.png)

FIGURE 3-22: 显示 Cilk Plus 程序线程并发性的 Amplifier 信息

所有这些 Amplifier 信息都表明 Cilk Plus 程序高效且并发。因此，不需要进一步调整。

## 示例 2：使用 OpenMP

以下各部分假设你使用的是 Intel C++ 编译器。但是，请注意，Microsoft Visual C++ 编译器也支持 OpenMP，以防你想使用它。

