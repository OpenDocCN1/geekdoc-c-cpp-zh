

- 主函数应调用新的并行驱动程序 fitTracksArBB。

- 用于动态内存分配和释放的 ArBB 对齐函数已添加到文件 classes.h 和 ReadFiles.cpp 中。

将 C 结构体绑定到 ArBB 容器时，如果 C 结构体已对齐，则可获得性能提升。ArBB 容器会自动对齐。

在串行代码中，多个 C 构造使用 malloc 进行动态分配。通过使用 ArBB 函数 arbb::aligned_malloc，可实现所需的对齐。以下代码片段展示了如何动态分配然后释放对齐结构体的示例：

```cpp
int nNHits = 100;
int *Lista = (int*)arbb::aligned_malloc(nNHits*sizeof(int));
// some code to use
// Lista
// ...
// now free the dynamic structure
arbb::aligned_free( Lista );
```

- 新的并行卡尔曼滤波器 parallel_KF 取代了串行版本 serial_KF.cpp。

新滤波器已预先构建提供。其开发采用与驱动程序相同的方法论——即，识别内核、绑定和分配、添加调用、实现内核。

图 15-18 显示了并行版本的新配置。新文件周围有双线；需要编辑的原始文件周围有虚线框；原始文件周围有单线框。

![](img/6cf231bd95f5ddb5207149d4a602ff55_478_0.png)

图 15-18：并行基准程序的配置

## ACTIVITY 15-2：准备 ARBB 环境

在本活动中，您将准备轨迹拟合程序的并行版本。

请确保已在计算机上安装 ArBB。撰写本文时，ArBB 作为单独产品提供，可从 www.intel.com/go/arbb/ 下载。

### 复制文件和修改 Makefile

- 1. 将 serial_track_fit 的内容复制到新文件夹中。

- 2. 将 arbb_classes.h 和 parallel_KF.cpp 文件从 ArBB_track_fit 文件夹复制到新文件夹中。

- 3. 编辑 Makefile-WIN32（在您的新文件夹中）：

- 将以下行添加到文件顶部，确保路径 ARBB_ROOT 指向您安装 ArBB 的位置：

```
ARBB_ROOT = c:\PROGRA~2\Intel\arbb\Beta5-1
ARBB_INCS= "$(ARBB_ROOT)\include"
ARBB_LIBS= "$(ARBB_ROOT)\lib\$(TARGET_ARCH)"
```

- 更改以下行：

```
EXE=serial-$(TARGET_ARCH).exe
serial_build: driver.obj main.obj ReadFiles.obj serial_KF.obj
$(CPP) /o $(EXE) $** winmm.lib
to:
EXE=parallel-$(TARGET_ARCH).exe
build: driver.obj main.obj ReadFiles.obj parallel_KF.obj
$(CPP) /o $(EXE) $** lib /link /LIBPATH:$(ARBB_LIBS) arbb.lib
```

- 保存您的更改。

### 修改 main.cpp

驱动程序函数名应修改为 fitTracksArBB。scoped_timer 函数用于测量其作用域内的时间持续时间——因此需要额外的大括号。这消除了一对包含，但需要新的 ArBB 库包含。

- 4. 编辑 main.cpp：

- 添加一个额外的包含：

```
#include <limits> // for data limits
#include "arbb.hpp" // to access the ArBB libraries
#include "fit_util.h" // a set of constants
```

- 注释掉以下包含：

```
// #include <mmsystem.h> // for timeGetTime() function
```

- 将原型 fitTracks 的名称更改为 fitTracksArBB：

```cpp
void fitTracksArBB( ftype (*T)[6], ftype (*C)[15], int mT, int nS );
```

- 注释掉 main 开头处的 StartTime 声明：

```cpp
int main(int /*argc*/, char **argv) {
```

- 将 main 中的循环替换为如下形式：

```cpp
for (i= 0; i<NUM_RUNS;i++) {
    // create time variable
    double time;
    {
    // start ArBB scoped timer which will measure
    // time within its scoped lifetime
    const arbb::scoped_timer timer(time);
    // call main parallel track-fitting function
    fitTracksArBB( T1, C1, nT, nS );
    }
    // scoped time ends here, var time holds its value
    // reset timing to minimum time so far
    Timing = std::min(Timing, time);
}
```

- 保存您的更改。

### 修改 ReadFiles.cpp 和 classes.h

您需要修改 ReadFiles.cpp 和 classes.h 中对 malloc 和 free 的调用，以使用对齐的 ARBB 调用。

- 5. 在 ReadFiles.cpp 和 classes.h 中：

- 将所有 malloc 调用替换为 arbb::aligned_malloc。

- 将所有 free 调用替换为 arbb::aligned_free。

- 在文件顶部包含头文件 arbb.hpp：

```cpp
#include <arbb.hpp>
```

- 保存您的更改。

### 编辑 driver.cpp

- 6. 在 driver.cpp 中：

- 将 fitTracks 函数的名称更改为 fitTracksArBB：

```cpp
void fitTracksArBB( ftype (*T)[6], ftype (*C)[15], int mT, int nS )
```

继续

- 将 extrapolateALight 函数的名称更改为 extrapolateALightArBB：

```
extrapolateALightArBB
```

- 保存您的更改。

### 构建文件

- 7. 构建新文件：

```
nmake -f Makefile-WIN32
```

您将收到两个关于未解析外部符号的链接器错误。您将在活动 15-3 中处理这些错误。

### 编写并行驱动程序

图 15-19 显示了原始代码和新并行版本的调用序列。为了进行参数封送，您应在并行序列中添加一个额外的 fitTracksArBBEntry 函数。

![](img/6cf231bd95f5ddb5207149d4a602ff55_481_0.png)

图 15-19：添加 ArBB 前后的调用序列

并行版本的底部框包含卡尔曼滤波器，并已提供已实现的 ArBB 代码。您将在活动 15-3 至 15-6 中添加所有前面的块。

如前所述（请参阅图 15-8 和相关文本），您应分四步应用 ArBB：

- 1. 在驱动程序中识别内核。

- 2. 分配新的 ArBB 容器并将其绑定到现有数据结构。

- 3. 调用内核。

- 4. 实现内核。

> 如果在尝试这四个步骤时感到困惑，您可以随时查看串行版本和并行版本的源代码，它们分别在清单 15-6 和 15-7 中。

### 在驱动程序中识别内核

由调用运算符调用的内核包含串行驱动程序的全部内容。

### 新原型

内核原型有五个参数，前三个基于原始 C 代码，后两个是新引入的 ArBB 容器 vtT 和 vtC 的地址：

```
void fitTracksArBBEntry( i32 vSize, TracksArBB<FTYPE>& vTracksArBB,
                             StationsArBB<FTYPE> vStationsArBB,
                             dense< array<FTYPE, 6> >& vtT,
                             dense< array<FTYPE, 15> >& vtC
                           )
```

### 新类

classes.h 中定义的磁场、站点和轨迹类需要替换为 ArBB 等效类。两个新类 StationsArBB 和 TracksArBB 以及一个结构体 FieldRegionArBB 已在 classes_arbb.h 中为您提供，并与原始类具有相同的成员项。但是，它们不是指针，而是 ArBB 容器。例如，原始类 Tracks 具有公共成员：

```
class Tracks
{
public:
    float *MC_x, *MC_y, *MC_z, *MC_px, *MC_py, *MC_pz, *MC_q;
    int *nHits, *NDF;
    float **hitsX, **hitsY;
    float **hitsX2, **hitsY2;
    int **hitsLista;

    Tracks() { };
}
```

新类 TracksArBB 将这些成员反映为容器：

```
class TracksArBB
{
public:
    dense<f32> MC_x, MC_y, MC_z, MC_px, MC_py, MC_pz, MC_q;
    dense<i32> nHits, NDF;
    dense<f32, 2> hitsX, hitsY;
    dense<f32, 2> hitsX2, hitsY2;
    dense<i32, 2> hitsLista;

    TracksArBB() { };
}
```

请注意，在所有项目文件中，已使用以下类型定义：

```
typedef float ftype; // set ftype to be single precision data
typedef f32 FTYPE; // set FTYPE to be ArBB single precision data
```

## ACTIVITY 15-3：识别内核

在本活动中，您将调整驱动程序代码以使用 ArBB。首先完成活动 15-2 非常重要。

- 1. 打开 driver.cpp 文件。

- 2. 将 fitTracks 重命名为 fitTracksArBB。

- 3. 使用 #if 0 禁用新 fitTracksArBB 函数的内容：

```
void fitTracksArBBEntry(...)
{
... #if 0
...
#endif
}
```

- 4. 创建新的 fitTracksArBBEntry 函数：

```
void fitTracksArBBEntry( i32 vSize, TracksArBB<FTYPE> vTracksArBB,
StationsArBB<FTYPE> vStationsArBB,
dense< array<FTYPE, 6> > vtT,
dense< array<FTYPE, 15> > vtC )
{ }
```

- 5. 将 driver.cpp 中的函数原型替换为清单 15-7 第 10–29 行中的函数原型。

- 6. 将 fitTracksArBB 的内容移动到 fitTracksArBBEntry（即步骤 2 中禁用的所有内容，包括 #if 0 ... #endif 语句）。

- 7. 添加两个新头文件：

```
#include "classes.h" // Main Kalman filter classes
#include "arbb_classes.h" // Added classes for parallel driver
#include "arbb.hpp" // Added for ArBB namespace data
```

- 8. 构建项目：

```
nmake -f Makefile-WIN32
```

不应有错误。您应该能够运行可执行文件，但它将只打印介绍性信息。

### 分配和绑定

现在需要实例化每个新的 ArBB 类，并将原始数据绑定到此新实例。此绑定在 driver.cpp 的 fitTracksArBB 函数中执行。您可以在活动 15-4 中自行尝试分配和绑定。

