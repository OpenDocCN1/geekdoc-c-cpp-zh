

## 绑定 TracksArBB 和 StationsArBB

ReadFiles.cpp 中已存在旧 Tracks 类的一个实例，名为 vTracks。该类的成员项包含从数据文件加载的所有轨道信息。现在必须将这些成员项与新类 TracksArBB 中的容器绑定，例如：

```
TracksArBB<FTYPE> vTracksArBB; // create new instance of new class
// bind with existing information from
// instance of old class Tracks
bind(vTracksArBB.MC_x, vTracks.MC_x, nT );
bind(vTracksArBB.MC_y, vTracks.MC_y, nT );
... ... ... ... etc
```

同样，必须创建新类 StationsArBB 的一个实例，并将其与旧 Stations 类实例中的现有信息绑定：

```
StationsArBB<FTYPE> vStationsArBB; // create new instance of new class
// bind with existing information from
// instance of old class Stations
bind(vStationsArBB.z, vStations.z, nS ); //
bind(vStationsArBB.thick, vStations.thick, nS );
... ... ... etc
```

## 交换轨道顺序

原始轨道命中信息存储在成员 hitsX 和 hitsY 中。这些是二维数组，轨道编号在前，站号在后。为了 ArBB 并行化（旨在同时处理轨道），应按相反顺序存储此信息，轨道编号在后。为便于此操作，创建两个新数组 X2hits 和 Y2hits，将命中信息按正确顺序传输到其中。在以下示例代码中，nT 和 nS 分别是轨道数和站数。

```
ARBB_CPP_ALIGN(ftype * X2hits);
ARBB_CPP_ALIGN(ftype * Y2hits);
// reserve array space
X2hits = ( ftype * ) arbb::aligned_malloc( sizeof( ftype ) * nS * nT );
Y2hits = ( ftype * ) arbb::aligned_malloc( sizeof( ftype ) * nS * nT );
// load hit data in reverse order
for(int ix = 0; ix < nT; ix ++)
{
for(int jx = 0; jx < nS; jx ++)
{
X2hits[jx * nT + ix] = vTracks.hitsX[ix][jx];
Y2hits[jx * nT + ix] = vTracks.hitsY[ix][jx];
}
}
```

请注意 ArBB 对齐宏和函数的用法。可以将这些新数组绑定到新 TracksArBB 类实例 vTracksArBB 的成员，如下所示：

```
bind(vTracksArBB.hitsX, X2hits, nT, nS);
bind(vTracksArBB.hitsY, Y2hits, nT, nS);
```

## 交换状态矩阵和协方差矩阵的顺序

二维状态矩阵和协方差矩阵 T 和 C 的顺序也需要交换。
此时这些是空数组，因此无需传输实际数据。但是，应创建正确顺序的新矩阵并将其绑定到相应的 ArBB 容器。例如，T 状态矩阵有一个新矩阵 TBuf，它绑定到容器 vtT：

```
// define a state array of 6 pointers
ARBB_CPP_ALIGN(ftype *Tbuf[6]);
// reserve array space for each, size number of tracks
for(int i = 0; i < 6; i++ )
{
    Tbuf[i] = (ftype * )arbb::aligned_malloc( sizeof( ftype ) * nT );
}
// define array of 6 dense containers for state matrix
dense_array<FTYPE, 6> > vtT;
// bind to state matrix
bind(vtT, Tbuf[0], Tbuf[1], Tbuf[2], Tbuf[3], Tbuf[4], Tbuf[5]);
```

应对 15 分量的协方差矩阵 C 重复此操作，其中需要创建新矩阵 CBuf，并将其与新容器 vtC 绑定。

## 活动 15-4：分配和绑定

在此活动中，您将调整驱动程序代码以使用 ArBB。重要的是，您首先已完成活动 15-3。

- 1. 在 driver.cpp 文件中，将轨道和站变量与其 ArBB 等效项绑定，方法是将清单 15-7 的第 91 到 126 行复制到 fitTracksArBB 函数中。
- 2. 要交换协方差矩阵和状态矩阵的顺序，请将清单 15-7 的第 62 到 90 行复制到 fitTracksArBB 函数的开头。
- 3. 要交换轨道数据的顺序，请将清单 15-7 的第 40 到 61 行复制到 fitTracksArBB 函数的开头。
- 4. 生成项目：
  nmake -f Makefile-WIN32

不应有错误。您应该能够运行可执行文件，尽管它只会打印介绍性信息。

## 调用内核

内核通过调用操作调用。此新函数传递 ArBB 风格的数据容器，如下所示：

```cpp
// set number of tracks in ArBB data type
i32 vSize = nT;
// Invoke Kalman filter track fitter by call operator
call (fitTracksArBBEntry) (vSize, vTracksArBB, vStationsArBB, vtT, vtC);
```

此时，您可以通过调用操作调用内核函数，如活动 15-5 的步骤 3 所示。

在从 fitTracksArBB 函数返回之前，必须将矩阵 TBuf 和 CBuf 的内容存储到原先传递的矩阵 T 和 c 中，并释放它们的空间。还需要释放 X2hits 和 Y2hits 矩阵所用的空间。以下代码片段以 TBuf 为例：

```cpp
// Store TBuf data into T matrix in desired order
for ( int i = 0; i < nT; i ++ )
{
    for ( int j = 0; j < 6; j ++ )
    {
        T[i][j] = TBuf[j][i];
    }
}
// Release memory of TBuf matrix
for ( int i = 0; i < 6; i ++ )
{
    arbb::aligned_free( TBuf[i] );
}
```

## 活动 15-5：调用调用

在此活动中，您将调整驱动程序代码以使用 ArBB。重要的是，您首先已完成活动 15-4。

- 1. 在 driver.cpp 文件中，通过将清单 15-7 的第 127 到 133 行复制到 fitTracksArBB 函数末尾来调用驱动程序内核的调用。
- 2. 通过将清单 15-7 的第 134 到 132 行复制到 fitTracksArBB 函数末尾，将结果添加回协方差矩阵和状态矩阵。
- 3. 通过将清单 15-7 的第 153 到 167 行复制到 fitTracksArBB 函数末尾来释放动态分配的内存。
- 4. 生成项目：
   nmake -f Makefile-WIN32

不应有错误。您应该能够运行可执行文件，但它只会打印介绍性信息。

## 实现内核

将程序转换为使用 ArBB 的最后一步是实现 fitTracksArBBentry 内核函数的内容。

### 调用并行卡尔曼滤波器

新代码与原始串行代码具有相同的启发式方法，对 20,000 条轨迹应用卡尔曼滤波器，在循环 100 次的 for 循环中，然后外推轨迹的起点。

第一部分使用 ArBB 类型的 _for 循环：

```
_for( j = (usize)0, j < Ntimes, j ++ )
{
    fitArBB( vTracksArBB, vStationsArBB, magFieldArBB, vtT, vtC );
}_end_for;
```

其中 usize 是用于索引的 ArBB 数据类型。

最后，轨迹的外推要求您使用局部状态矩阵和协方差矩阵 T 和 c，必须用容器 vtT 和 vtC 中的当前值加载它们。以下示例使用 T 状态矩阵：

```
// define local matrices of dense containers
dense<FTYPE> T[6];
dense<FTYPE> C[15];

// load T with contents of vtT
T[0] = vtT.get<FTYPE, 0>();
T[1] = vtT.get<FTYPE, 1>();
T[2] = vtT.get<FTYPE, 2>();
T[3] = vtT.get<FTYPE, 3>();
T[4] = vtT.get<FTYPE, 4>();
T[5] = vtT.get<FTYPE, 5>();
```

然后调用外推函数的并行版本：

```
// Call extrapolation function
extrapolateLightArBB( T, C, vTracksArBB.MC_x, T[4], magFieldArBB );
```

### 将新值重新加载到 C 结构中

最后的操作是将新的 T 和 C 值分别重新加载到容器 vtT 和 vtC 中：

```
// Reload vtT with the new contents of T
vtT.set<0>(T[0]);
vtT.set<1>(T[1]);
vtT.set<2>(T[2]);
vtT.set<3>(T[3]);
vtT.set<4>(T[4]);
vtT.set<5>(T[5]);
```

## 活动 15-6：实现内核

在此活动中，您将调整驱动程序代码以使用 ArBB。重要的是，您首先已完成活动 15-5。请注意，您现在正在编辑 fitTracksArBBEntry 函数。

- 1. 在 driver.cpp 文件中，添加对卡尔曼滤波器的调用：
  > 删除 fitTracksArBBEntry 函数中的 #if 0 ... #endif 子句（及其内容）。
  > 将清单 15-7 的第 174 到 187 行复制到 fitTracksArBBEntry 函数末尾。
- 2. 通过将清单 15-7 的第 188 到 217 行复制到 fitTracksArBBEntry 函数末尾来外推轨迹起点。
- 3. 通过将清单 15-7 的第 218 到 244 行复制到 fitTracksArBBEntry 函数末尾，将新值重新加载到 C 结构中。
- 4. 生成项目：
   nmake -f Makefile-WIN32

不应有错误，一切都应该运行。恭喜！

您现在可以构建和运行应用程序，它应该生成图 15-20 所示的输出。

![](img/6cf231bd95f5ddb5207149d4a602ff55_488_0.png)

图 15-20：运行 ArBB 版本轨迹拟合软件的结果

与之前一样，在输出涉及磁场以及站数和轨迹数的一些设置信息后，虚线之间给出了计时信息。与串行计时相比（请参阅图 15-17），ArBB 版本快 42 倍。

