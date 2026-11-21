

- 同一PCIe总线上的GPU之间的点对点传输，无需经过主机内存。
- 点对点内存访问：一个GPU可以使用NUMA风格访问访问另一个GPU的内存。此项与前一项的区别在于涉及的数据量：前一项涉及cudaMemcpy()调用，以传输内存区域而非单个项目。
- 远程DMA（RDMA）：GPU缓冲区可以直接通过网络复制到远程GPU。

为澄清UVA和GPUDirect Direct之间的区别，UVA通过允许指针值指定数据所在的内存空间，从而简化源代码。CUDA和第三方库函数都可以使用此信息在后台暂存适当的内存复制操作。另一方面，GPUDirect是一项对应用程序程序员完全透明（但对设备驱动程序或库开发人员不透明）的技术，它能够在无需中间缓冲区的情况下实现设备数据的快速访问或通信。

图6.34展示并对比了涉及设备缓冲区的单个发送-接收命令对，由标准MPI实现生成的流量与由CUDA感知、RDMA辅助的MPI实现生成的流量。由非CPU控制器（例如，PCIe南桥、以太网控制器、InfiniBand等）通过DMA传输的数据需要驻留在不可交换（即固定）内存中。这导致图6.34(a)所示操作在数据到达目的地之前需要不少于六次（！）内存复制。在图6.34(b)中，RDMA通过允许直接访问源缓冲区和目标缓冲区来绕过所有这些开销。

即使使用非CUDA感知的MPI实现，如果主机内存是固定的，如图6.34(c)所示，我们只需进行两次内存复制即可，尽管需要显式调用cudaMemcpy()。

## 6.15 案例研究

在本节中，我们将通过若干易于理解的应用程序来探索CUDA的潜力。目标是展示如何使用CUDA加速计算，同时锻炼CUDA SDK提供的工具。

在以下各节中，我们将回归到第6.6节所述的预处理器宏可提供的原始但方便的CUDA错误检查。这目前是捕捉GPU上早期错误的最安全选择。虽然我们之前故意省略了错误检查，但这是为了清晰起见，显然不推荐这样做。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_561_0.png)

图6.34 设备到设备通信生成的流量，由（a）标准MPI实现，（b）使用GPUDirect RDMA机制的CUDA感知MPI实现，以及（c）利用固定主机内存的MPI实现生成。网络结构缓冲区是由以太网或InfiniBand等网络控制器使用的缓冲区。

### 6.15.1 分形集计算

在本节中，我们将介绍曼德布罗特分形集生成器的设计。该特定应用在本书中已广泛讨论（参见第3.12节和第5.25.1节），因此我们将直接进行简要说明。

曼德布罗特集是复平面上的一组点 c = x + i · y，当应用递归公式 zn+1 = zn^2 + c（其中 z0 = c）时，会产生一组有界数列 z0, z1, z2, ...，即 |zn| = √(xn^2 + yn^2) < ∞ 对所有n成立。为了生成曼德布罗特集的图形描述，我们必须对复平面上对应图像像素的每个点应用递归公式，直到 |zn+1| 发散（|zn| > 2）或 n 超过预设阈值。

我们将探索和评估三种可被视为演进序列的设计方法：

- 1. 每个像素使用一个CUDA线程，采用常规主机和设备内存分配。
- 2. 每个像素使用一个CUDA线程，采用带步长的设备内存分配和固定主机内存。
- 3. 每个像素块使用一个CUDA线程，采用带步长的设备内存分配和固定主机内存。

#### 6.15.1.1 版本 #1：每个像素一个线程

递归公式的应用表明集中每个点的计算成本不均，但迁移到CUDA解决方案的简单方法就是为每个点/像素生成一个线程。这种方法在清单6.45中所示。

清单6.45：用于曼德布罗特集计算的CUDA每像素一个线程解决方案。

```
// File : mandelCUDA_v1/kernel.cu
#include <QImage>
#include <QImage>

static const int MAXITER = 1024;

/*******************************************************************
// Checks to see how many iterations takes for (cx, cy) to diverge
__device__ int diverge (double cx, double cy)
{
    int iter = 0;
    double vx = 0, vy = cy, tx, ty;
    while (iter < MAXITER && (vx * vx + vy * vy) < 4)
    {
        tx = vx * vx - vy * vy + cx;
        ty = 2 * vx * vy + cy;
        vx = tx;
        vy = ty;
        iter++;
    }
    return iter;
}
/*******************************************************************
// Each CUDA thread calculates the result for one point. The pitch parameter is identical to resX in this solution
__global__ void mandelKernel (unsigned char *d_res, double upperX, double upperY, double stepX, double stepY, int resX, int resY, int pitch)
{
    int myX, myY;
    myX = blockIdx.x * blockDim.x + threadIdx.x; // get the thread's grid coordinates
    myY = blockIdx.y * blockDim.y + threadIdx.y;
    if (myX >= resX || myY >= resY)
        return;

    double tempx, tempy;
    tempx = upperX + myX * stepX; // translate the thread's ID into a point in the complex plane
    tempy = upperY - myY * stepY;
    int color = diverge(tempx, tempy);
    d_res[myY * pitch + myX] = color % 256;
}

//********************************************************************************
// Host front-end function that allocates the memory and launches the GPU kernel
double hostFE (double upperX, double upperY, double lowerX, double lowerY, QImage *img, int resX, int resY)
{
    int blocksX, blocksY;
    blocksX = (int) ceil (resX / 16);
    blocksY = (int) ceil (resY / 16);
    dim3 block (16, 16);
    dim3 grid (blocksX, blocksY);
    int pitch;

    unique_ptr<unsigned char[]> h_res;
    unsigned char *d_res;

    pitch = resX;
    auto t1 = high_resolution_clock::now();

    CUDA_CHECK_RETURN(cudaMalloc((void **)&d_res, resX * resY));
    h_res = make_unique<unsigned char[]>(resY * pitch);

    double stepX = (lowerX - upperX) / resX;
    double stepY = (upperY - lowerY) / resY;

    // launch GPU kernel
    mandelKernel <<< grid, block >>> (d_res, upperX, upperY, stepX, stepY, resX, resY, pitch);

    // get the results
    CUDA_CHECK_RETURN(cudaMemcpy (h_res.get(), d_res, resY * pitch, cudaMemcpyDeviceToHost()));
    auto t2 = high_resolution_clock::now();
    auto dur = t2-t1;

    // copy results into QImage object
    for (int j = 0; j < resY; j++)
    for (int i = 0; i < resX; i++)
    {
    int color = h_res[j * pitch + i];
    img->setPixel(i, j, qRgb (256 - color, 256 - color, 256 - color));
    }

// clean up allocated memory
CUDA_CHECK_RETURN (cudaFree (d_res));
return duration_cast<milliseconds>(dur).count();
}
```

清单6.45的代码包含三个函数：

- hostFE()函数（从第43行开始）由主机的main()函数调用以运行GPU代码。它负责分配内存、生成CUDA线程、设置请求的图像（第73–78行）并清理内存。执行配置使用16×16线程块的特定排列，构成一个2D网格。网格维度根据图像分辨率计算（第46和47行）。hostFE()返回GPU操作所需的时间，不包括释放内存。
- diverge()函数（第9行）与第3章和第5章示例中使用的相同。它只是由__device__限定符“装饰”，这意味着它只能从设备代码调用。
- mandelKernel()函数（第26行）首先定位线程在整个网格中的位置，然后将此位置映射到复平面（第35和36行）并调用diverge()。在点发散之前所需的迭代次数（如果不发散则为MAXITER）存储在全局数组中（第38行）。由于这些数据仅被访问一次，未涉及共享内存的相关措施。mandelKernel()函数签名在所有三种实现中保持一致。

清单6.46展示了使用统一内存的hostFE()函数的变体。

清单6.46：清单6.45中代码的统一内存变体。

```
// File : mandelCUDA_v1_unified/kernel.cu
..
double hostFE (double upperX, double upperY, double lowerX, double lowerY, QImage *img, int resX, int resY)
{
    int blocksX, blocksY;
    blocksX = (int) ceil (resX / 16);
    blocksY = (int) ceil (resY / 16);
    dim3 block (16, 16);
    dim3 grid (blocksX, blocksY);
    int pitch;
    // single pointer to results array
    unsigned char *res;
    pitch = resX;
    auto t1 = high_resolution_clock::now();
    CUDA_CHECK_RETURN (cudaMallocManaged ((void **)&res, resX * resY));
    double stepX = (lowerX - upperX) / resX;
```

