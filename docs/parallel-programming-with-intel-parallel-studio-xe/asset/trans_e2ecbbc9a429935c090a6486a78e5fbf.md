

## 结构体数组 (AoS)

```
// class definition
class whatever_udt {
public:
private:
use m_index;
f32 m_value;
}
// object instantiation - AoS
dense<whatever_udt> data;
```

| m_index | data [0] |
|---------|----------|
| m_value | |
| m_index | data [1] |
| m_value | |
| m_index | data [2] |
| m_value | |

## 数组结构体 (SoA)

```
class whatever {
public:
...
private:
dense<use> m_indices;
dense<f32> m_values;
};
// object instantiation - SoA
whatever data;
```

| m_indices[0] | data.m_indices |
|--------------|----------------|
| m_indices[1] | |
| m_indices[2] | |
| m_values[0] | data.m_values |
| m_values[1] | |
| m_values[2] | |

图 15-9：使用 SoA 有助于保持内存访问连续

> **面试 Q4：您认为在项目中使用 ArBB（相较于，比如说，OpenMP）的最大优势是什么？**
> 
> 在项目中使用 ArBB 只是为了评估一种更具算子风格（函数式）的表述形式的初步尝试。我们的主要重点是应用源于物理领域研究的算法改进。使用 ArBB 为我们提供了一种更具可移植性和前瞻性扩展的编程语言，这应能保护我们工作的价值。

## 结果

为了使并行版本的轨道拟合软件的结果有任何用处，程序必须产生正确的结果并且快速产生它们。让我们考虑以下几个方面：

- 正确性
- 加速比和可扩展性
- 并行性和并发性

### 正确性

编写了一个特殊版本的轨道拟合软件，用于比较串行版本和并行版本。该版本首先运行串行代码，获取五次尝试中的最短时间，与之前一样。然后运行并行版本，同样获取五次尝试中的最短时间。将并行运行的结果与串行运行的结果进行比较，以确保不存在错误。

图 15-10 显示了运行特殊版本的结果，显示没有错误，加速比超过 43 倍。所使用的机器拥有双插槽主板，包含两个 Intel Xeon X5680（3.33GHz）处理器，12 GB 内存，运行 Microsoft Windows 7（64 位）。每个 CPU 有 6 个核心并支持超线程，总共可用 24 个硬件线程。请记住，您的计时结果可能不同。

![](img/95510668a15e5b51abb9eb70491c7c24_468_0.png)

图 15-10：结果显示在无错误的情况下实现了巨大的加速比

图 15-11 显示了残差和拉普的图表。残差显示模拟值与估计值之间的偏差。拉普是误差传播正确性的度量。图表中的 reco 和 mc 标签分别指重建值和真实蒙特卡洛值。

这些结果与串行版本相同（未显示），证明 ArBB 版本和原始版本具有相同的轨道质量。

### 加速比和可扩展性

图 15-12 显示了并行程序对不同数量硬件线程的响应情况。如您所见，使用所有 24 个可用硬件线程时，加速比接近 11 倍，相当可观。加速比的基准是程序运行一个线程时所花费的时间（不要与串行版本混淆）。加速比计算如下：

speedup = parallel speed / speed with one thread

![](img/95510668a15e5b51abb9eb70491c7c24_469_0.png)
![](img/95510668a15e5b51abb9eb70491c7c24_469_1.png)
![](img/95510668a15e5b51abb9eb70491c7c24_469_2.png)
![](img/95510668a15e5b51abb9eb70491c7c24_469_3.png)
![](img/95510668a15e5b51abb9eb70491c7c24_469_4.png)
![](img/95510668a15e5b51abb9eb70491c7c24_469_5.png)

图 15-11：并行结果显示估计轨道参数的残差和拉普

![](img/95510668a15e5b51abb9eb70491c7c24_470_0.png)

图 15-12：ArBB 版本的可扩展性和效率

使用较少数量的线程时，并行程序运行效率最高；随着线程数量增加，效率下降。图表中的两条虚线分别标记了 ArBB 线程数等于物理核心数和逻辑核心数（即硬件线程数）的点。每个 12 个物理核心支持超线程，总共提供 24 个逻辑核心。

一旦 ArBB 线程数超过测试机器可支持的硬件线程数，加速比就会开始下降——这很可能是由于操作系统必须执行的额外上下文切换造成的。

图 15-12 中的效率数值衡量 CPU 资源的利用情况。如果程序使用了所有可用的 CPU 周期，则被认为是 100% 高效。效率计算如下：

```
efficiency = (total CPU time / (duration * num cores)) * 100
```

使用的周期数是通过 Amplifier XE 的 Lightweight Hotspots 分析测量的。为了测量程序的可扩展性和效率，对程序进行了两处修改：

- Amplifier XE 的 Frame API 用于在代码的测量点开始和结束处插入标记：

```
#include "itknotify.h" // to use Amplifier XE API
__itt_domain* p = __itt_domain_create( "TrackFitter" );
pd->flags = 1; // enable domain
for(i=0; i<NUM_RUNS; i++)
{
  // create time variable
double time;
  {
    // start ArBB scoped timer which will measure
    // time within its scoped lifetime
    // start a frame for vtune
    __itt_frame_begin_v3(pd, NULL);
const arbb::scoped_timer timer(time);
// call main parallel track-fitting function
fitTracksArBB( T1, CI, nF, nS );
}
// scoped time ends here, var time holds its value
// reset Timing to minimum time so far
Timing = std::min(Timing, time);
//_it_frame_end_v3(PD, NULL);
```

ArBB API 用于控制 ArBB 内核可使用的 ArBB 线程最大数量：

```
#include "arbb.hpp" // to access the ArBB libraries
...
int main(int argc, char* argv[])
{
    ...
    int num_threads = 0;
    if(argc==2)
    {
        num_threads=atoi(argv[1]);
        arbb::num_threads(num_threads);
        printf("WARNING: Max threads set to: %d\n",num_threads);
    }
    ...
}
```

### 并行性和并发性

图 15-13 显示了 Amplifier XE 并发性分析的屏幕截图。屏幕下半部分的时间线视图显示了两个线程、一条 CPU 使用率线、一条线程并发性线和一条帧率线。

![](img/95510668a15e5b51abb9eb70491c7c24_471_0.png)

图 15-13：应用程序的 ArBB 版本高度并行

请注意以下几点：

- 在程序的大部分时间里，似乎只有一个线程在运行。这是因为程序的早期部分用于读取数据文件和进行 JIT 编译。
- 在程序结束时有一小段活动高峰。线程并发性条和 CPU 使用率条都显示存在显著的并行活动。这就是进行主轨道拟合的时候。

放大活动密集区域可以更好地查看正在发生的情况（参见图 15-14）。时间线显示了五个不同的活动周期——因此，CPU 使用率条上出现了凸起。

![](img/95510668a15e5b51abb9eb70491c7c24_472_0.png)

图 15-14：CPU 使用率条证实所有 24 个硬件线程都在使用

在每个活动周期开始处有一个垂直条。这个条是线程切换/同步点。当您将鼠标悬停在某条切换线上时，灰色框会弹出并显示关于同步对象的信息。它是 Threading Building Blocks (TBB) 调度器中的临界区。ARBB 依赖于其并行性实现，在底层使用 TBB。

在屏幕截图的上半部分是一个条，指示程序这一部分的并行程度——即并发性：

- 条的第一十分之一是红色的。（抱歉，您在图表的印刷版本中看不到颜色。）这意味着有 10% 的时间并发性较差。
- 接下来的十分之七是橙色，意味着有 70% 的时间并行性尚可。
- 最后的十分之二是绿色，意味着有 20% 的时间并发性完美，运行的线程数等于系统可支持的硬件线程数。

