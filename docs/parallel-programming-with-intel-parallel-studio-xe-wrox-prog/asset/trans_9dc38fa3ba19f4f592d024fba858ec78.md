

## 面试问题 5：如果重新做这个项目，你有什么会做得不同的地方吗？

我会先查看数据模型（从自然/合适的表示角度），并从那里开始表达算法。原始串行代码完全以面向对象的方式分解。并非说 OOP 与 ArBB 不搭，但原始分解代码由于分散的存储模型而相对复杂。花了很长时间才发现，这在数据并行性（局部访问、对齐等）方面通常并不理想。

## 实践项目

本节将引导你完成将串行版本的轨迹拟合代码更改为使用 ArBB 的步骤。两个模块，驱动程序 driver.cpp 和滤波器 serial_RF.cpp，将转换为使用 ArBB。这个例子走了一条重要的捷径：滤波器的 ArBB 版本是“现成”的。你仍然有机会经历添加 ArBB 的四个步骤，因为滤波器驱动程序代码必须进行“ArBB 化”。

## 活动

图 15-15 显示了要执行的步骤。你从串行版本的代码开始，逐步将程序转换为使用 ArBB。实践中最重要的部分在活动 15-3 到活动 15-6。你在这里采取的步骤是向任何项目添加 ArBB 时可以采取的典型步骤。

![](img/6cf231bd95f5ddb5207149d4a602ff55_473_0.png)

图 15-15：实践活动的步骤

## 项目

此案例研究提供了以下三个项目：

- serial_track_fit — 包含轨迹拟合软件的串行版本。这是你将要复制和修改的版本。
- ArBB_track_fit — 这是解决方案。完成实践活动后，你的版本应该类似于此。
- combined_track_fit — 此版本同时运行串行版本和并行版本，并相互检查其准确性并比较运行时间。此版本不用于实践，但提供出来以防你有兴趣了解如何验证结果。（图 15-10 显示了输出示例。）

## 构建和运行串行版本

图 15-16 显示了轨迹拟合软件串行版本中包含的文件：

- main.cpp — 包含程序的主函数。
- ReadFiles.cpp — 包含函数 readInput，该函数读取两个数据文件 Geo.dat 和 Tracks.dat。该函数创建动态数组并将信息放入其中。这些数组的地址存储在头文件 classes.h 中定义的三个类的指针数据中。
- driver.cpp — 包含串行卡尔曼滤波器的驱动函数 fitTracks。
- serial_KF.cpp — 包含卡尔曼滤波器的串行版本。
- classes.h — 包含三个类，分别用于磁场、站点和轨迹。它们的数据由指针组成，这些指针加载了在 ReadFiles.cpp 中创建和加载的动态分配数组的起始地址。
- fit_util.h — 包含一组常量值。

## 串行轨迹拟合代码

轨迹拟合代码首先将卡尔曼滤波器应用于所有 20,000 条轨迹，然后重复此过程 100 次，获得执行所需时间。然后重复五次，取五次结果中的最小值作为最终基准时间。

以下是 main.cpp 中主函数核心的主循环，它调用卡尔曼滤波器驱动程序 fitTracks 五次。每次迭代所用时间被测量并存储在 Elapsed 变量中。记录最小时间值的迭代被接受为基准计时。在 Windows 上，串行版本使用 timeGetTime() 记录时间戳。

```
for(i=0; i<NUM_RUNS;i++)
{
 // start time
 StartTime = timeGetTime();
 // call main serial track-fitting function
 fitTracks( TI, CI, nT, nS );
 // determine elapsed time
 Elapsed = (int) (timeGetTime() - StartTime);
// get minimum time so far
Timing = std::min(Timing, Elapsed);
}
```

图 15-16：串行基准程序的配置

TI 参数是指向保存轨迹信息的数组的指针；CI 参数指向协方差矩阵；nT 和 nS 参数分别用于存储轨迹数和站点数。

清单 15-6 显示了 driver.cpp 文件，该文件包含从 main() 调用的驱动函数 fitTracks。卡尔曼滤波器轨迹拟合器 fit( i, T[i], C[i] ) 依次应用于每条轨迹。然后重复 100 次以获得总体平均性能。完成此操作后，每条轨迹的状态和协方差数据矩阵将被外推回其起点。在此实践中，最重要的代码编辑将在 driver.cpp 中进行。

清单 15-6：driver.cpp 的串行版本

```
#include <math.h>
#include "fit_util.h" // set of constants
#include "classes.h" // Main Kalman filter classes
typedef float ftype; // set ftype to be single precision data
using namespace std;
extern FieldRegion magField;
extern Stations vStations;
extern Tracks vTracks;

// ------------ fitTrack ------------ Prototypes
void fit (int iFtrack, ftype T[6], ftype C[15] ) ;
void extrapolateALight ( ftype T[], ftype C[], const ftype zOut, ftype qp0,
    FieldRegion &F ) ;

// ***** Driver of Serial Version of Kalman Filter Track Fitter *****
void fitTracks ( ftype (*T)[6], ftype (*C)[15], int nf, int nS )
{
    // Repeat the Kalman filtering 100 times
    for ( int times=0; times<Ntimes; times++ )
    {
        // take each track in turn and process
        for ( unsigned int i=0; i<nf; i++ )
        {
            // apply Kalman filter to track
            fit ( i, T[i], C[i], nf, nS ) ;
        }
    } // extrapolate all tracks back to start
    for ( unsigned int i=0; i<nf; i++ )
        extrapolateALight ( T[i], C[i], vTracks.MC_z[i], T[i][4], magField ) ;
}
code snippet Chapter15\15-6.cpp
```

## 应用程序输出

图 15-17 显示了程序的输出。在显示涉及磁场以及站点和轨迹数量的一些设置信息后，会给出计时信息。在此示例中，显示的时间略低于三秒。不过，你需要耐心，因为这是五次尝试中的最佳结果；实际运行时间超过 15 秒。你可以在活动 15-1 中自行构建和运行程序的串行版本。

![](img/6cf231bd95f5ddb5207149d4a602ff55_476_0.png)

图 15-17：运行串行版本轨迹拟合软件的结果

所使用的机器配备双插槽主板，包含两个 Intel Xeon X5680 (3.33GHz) 处理器，12 GB 内存，运行 Microsoft Windows 7 (64 位)。每个 CPU 有 6 个核心，并支持超线程，总共可用 24 个硬件线程。请记住，你的计时可能会有所不同。

## 活动 15-1：构建和运行串行版本

在此活动中，你将构建和运行轨迹拟合程序的串行版本。

### 构建程序

- 1. 将 TrackFitter.zip 文件解压到你具有读写权限的目录。
- 2. 打开 Parallel Studio Composer 命令提示符，并导航到 serial_track_fit 文件夹。
- 3. 使用 nmake 清理然后构建 build_serial 解决方案：
  - nmake -f Makefile-WIN32 clean
  - nmake -f Makefile-WIN32

### 运行程序

- 4. 通过调用程序来运行它：
  - serial-intel64.exe

  请注意，如果你构建的是 32 位应用程序，名称将是 serial-ia32.exe。请记住，程序中的主循环运行五次，因此尽管程序可能报告最短耗时（例如五秒），但运行程序的时间至少是该时间的五倍。

### 其他活动

- 5. 检查 makefile Makefile-WIN32。构建程序使用了哪个编译器？（提示：查看变量 CPP。）
- 6. 替换 CPP 宏以使用 Microsoft 编译器：
  - CPP=cl
- 7. 重新构建并运行程序，然后比较时间。你会发现使用 Intel 编译器构建的程序更快。
- 8. 通过撤销步骤 6 中的编辑，切换回 Intel 编译器。

## 并行化轨迹拟合代码

如前所述，卡尔曼滤波器已为你提供完整的 ArBB 代码；然而，你仍然需要修改驱动程序代码。

## 配置 Array Building Blocks 构建环境

某些文件需要修改，其他文件需要替换。（你可以在活动 15-2 中自行尝试。）

