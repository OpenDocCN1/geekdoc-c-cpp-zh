

如果是 Turing 芯片（例如，RTX 2080），每个 SM 拥有 64k 寄存器，那么每个 SM 只能驻留两个块（需要 2 · 25,600 = 51,200 个寄存器），因为三个块将超过可用寄存器空间（3 · 25,600 = 76,800 > 65,536）。反过来，这意味着每个 SM 可以运行 2 · 256 = 512 个驻留线程，远低于该设备每个 SM 1024 个线程的最大限制。这凸显了 GPU 通过运行其他就绪 warps 来隐藏内存操作延迟的能力。

事实上，NVidia 将占用率定义为驻留 warps 与最大可能驻留 warps 的比率：

occupancy = \frac{resident\_warps}{maximum\_warps}. (6.1)

在我们的示例中，占用率等于 \(\frac{2 \cdot 256 \text{ threads}}{32 \text{ warps}} = \frac{16}{32} = 50\%\)。一般来说，接近 1 的占用率是可取的，尽管其他因素也会影响从 GPU 中可以“提取”的性能。为了提高我们示例中的占用率，我们可以通过重写内核代码来减少所需寄存器的数量。目前，获得拥有更大寄存器文件的 GPU 不是一种选择，因为唯一拥有更多寄存器（每个 SM 128k）的设备是计算能力 3.7 的设备。如果每个内核所需的寄存器降至 64，那么我们可以有四个驻留块（总共需要 \(4 \cdot 16,384 = 65,536\) 个寄存器），从而得到 \(\frac{4 \cdot 8}{32} = 50\%\) 的占用率，因为每个块由八个 warps 组成。

NVidia 提供了一个以 Excel 电子表格形式的占用率计算器工具 [12]，允许根据内核和目标设备的特性计算占用率。该工具不仅提供单点计算（例如，当前占用率是多少），还通过绘制对占用率的影响来提供关于如何修改内核和部署特性的指导。

## 6.6.2 共享内存

共享内存是一块在 SM 的核心之间共享的快速片上 RAM。每个 SM 都有自己的共享内存块，可以将其视为用户管理的 L1 缓存。共享内存和 L1 缓存实际上是同一片片上内存的一部分，可以以编程方式以不同方式进行分区。在计算能力 7.5 的设备中，每个 SM 配备 96 KiB RAM，可以分区为 32 KiB/64 KiB（32 KiB 用于共享，64 KiB 用于 L1）或 64 KiB/32 KiB 以承担这两种角色。在计算能力 8.0 的设备中，每个 SM 配备 192 KiB 内存，可选择将 164 KiB 专用于共享内存，其余部分用作 L1。对于那些无法买到 A100 的不太幸运的人来说，RTX 3000 系列 GPU（计算能力 8.6）的 SM 可以将 100 KiB 专用于共享内存。

程序员可以通过调用 cudaDeviceSetCacheConfig 函数来指定首选的设备范围布局。还可以使用 cudaFuncSetCacheConfig 函数设置首选的内核特定布局。这两个函数仅设置首选项。CUDA 运行时最终将根据内核的共享内存需求决定适当的配置。

共享内存可以用于以下用途：

- 作为非常频繁使用的数据的存放位置，否则这些数据将需要访问全局内存（读/写操作），例如，计数器。
- 作为驻留在全局内存中的数据的快速镜像，如果它们将被多次访问（用于读取访问），例如，查找表。
- 作为 SM 内核心之间共享数据的快速方式。

上述列表中的前两项通常会由 GPU 中的缓存内存自然处理。那么，为什么不让 GPU 缓存也处理这些呢？有两点考虑：首先，GPU 缓存内存大小有限且碎片化（每个 SM 都有自己的 L1）；其次，共享内存允许我们以编程方式选择哪些数据将留在片上以供进一步使用。这始终是关于榨取最大性能。

那么，如何指定某些数据的存放位置将是 SM 的共享内存，而不是设备的全局内存呢？

答案是：通过 __shared__ 限定符。共享内存可以静态或动态分配。如果所需数组的大小在编译时已知，则可以进行静态分配。如果共享内存需求只能在运行时计算，即在内核调用时，则需要动态分配。为了便于这种操作模式，执行配置有一种替代语法，带有一个第三个参数，用于保存要预留的共享内存大小（以字节为单位）。

例如，让我们考虑计算一组整数直方图的问题，即计算属于一组不相交类别或桶/容器中的每个类别的元素数量。直方图是图像处理中常用的工具，因此我们将在此背景下开发我们的示例。

如果我们要计算一个由 N 个像素组成的灰度图像的直方图，每个像素在数组（in）中占用一个字节，那么执行此任务的 CPU 代码可以采用以下函数的形式：

### 列表 6.6：CPU 直方图计算。

```c++
// File : histogram/histogram.cu

void CPU_histogram (unsigned char *in, int N, int *h, int bins)
{
    int i;
    // initialize histogram counts
    for (i = 0; i < bins; ++i)
        h[i] = 0;

    // accumulate counts
    for (i = 0; i < N; ++i)
        h[in[i]]++;
}
```

大小为 bins 的数组 h 保存计算结果。显然，每个像素一个字节限制了类别的数量：bins <= 256。

解决此问题的多线程方案将要求将图像数据分区为不相交的集，由每个线程计算部分直方图，最后将部分直方图合并为完整的直方图。

下面描述的 CUDA 解决方案或多或少遵循相同的准则，但存在一些关键差异，这些差异超出了主机和设备内存之间的显式数据移动：

- 数据分区是隐式的。所有生成的 CUDA 线程都可以访问所有图像数据，但使用不同的起始点和适当的步长遍历它们，这使得可以覆盖所有数据，同时合并内存访问（有关此主题的更多内容见第 6.7 节）。此差异在图 6.10 中突出显示。
- 为了加快局部计数的更新，在共享内存中设置了一个“局部”数组。由于多个线程可能随时访问其位置，必须使用原子加法操作来修改其内容。
- 因为线程以块的方式执行，每个块逐个 warp 执行，所以在内核的离散阶段之间必须进行线程的显式同步，例如，在初始化共享内存直方图数组和开始计算直方图之间，等等。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_440_0.png)

图 6.10 输入数据、用于直方图计算的带有 t 个线程的多线程 CPU 解决方案的访问模式以及 CUDA 解决方案的图示比较。使用的符号引用列表 6.7 中的变量。

全局直方图数组，即保存最终结果的数组，也由多个线程并发更新。必须使用原子加法操作，以便结果保持一致。

如果桶的数量事先已知，那么我们可以为每个块分配固定数量的本地内存，如下面的列表所示。GPU_histogram_static 内核假设其执行配置要求一个 1D 网格的 1D 块：

### 列表 6.7：使用静态共享内存分配的 CUDA 直方图计算内核。

```c++
// File : histogram/histogram.cu
.
.
static const int BINS = 256;
.
.
__global__ void GPU_histogram_static (int *in, int N, int *h)
{
    int gloID = blockIdx.x * blockDim.x + threadIdx.x;
    int locID = threadIdx.x;
    int GRIDSIZE = gridDim.x * blockDim.x; // total number of threads
    __shared__ int localH[BINS]; // shared allocation
    int i;

    // initialize the local, shared-memory bins
    for (i = locID; i < BINS; i += blockDim.x)
        localH[i] = 0;

    // wait for all warps to complete the previous step
    __syncthreads ();

    // start processing the image data
    for (i = gloID; i < N; i += GRIDSIZE)
    {
        int temp = in[i];
        atomicAdd(&localH[temp & 0xFF], 1);
        atomicAdd(&localH[(temp >> 8) & 0xFF], 1);
        atomicAdd(&localH[(temp >> 16) & 0xFF], 1);
        atomicAdd(&localH[(temp >> 24) & 0xFF], 1);
    }

    // wait for all warps to complete the local calculations, before
    __syncthreads ();

    // use atomic operations to add the local findings to the global memory bins
    for (i = locID; i < BINS; i += blockDim.x)
        atomicAdd(&h[i], localH[i]);
}
```

上面第 23 行声明为 __shared__ 的数组在块的所有线程之间共享。虽然它是自动变量，但不是线程特定的。因此，所有

