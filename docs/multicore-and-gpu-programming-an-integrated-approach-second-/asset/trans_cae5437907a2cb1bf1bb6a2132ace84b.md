

```cpp
int pitch = 0;
unsigned int *h_res;
unsigned int *d_res;
////////////////////////////////////////////////
extern "C" void CUDAMemCleanup ()
{
    CUDA_CHECK_RETURN (cudaFreeHost (h_res));
    CUDA_CHECK_RETURN (cudaFree (d_res));
}
////////////////////////////////////////////////
extern "C" unsigned int *CUDAMemSetup (int maxResX, int maxResY)
{
    CUDA_CHECK_RETURN (cudaMallocPitch ((void **) &d_res, (size_t *) &
pitch, maxResX * sizeof (unsigned), maxResY));
    CUDA_CHECK_RETURN (cudaHostAlloc (&h_res, maxResY * pitch,
    cudaHostAllocMapped));
    return h_res;
}
////////////////////////////////////////////////
// Host front-end function that allocates the memory and launches
// the GPU kernel
extern "C" void hostFE (double upperX, double upperY, double lowerX,
    double lowerY, int *resX, int *resY, unsigned int **pixels, int *
    currpitch, int MAXITER)
{
    int blockX, blockY;
    blocksX = (int) ceil (resX * 1.0/ BLOCK_SIDE);
    blocksY = (int) ceil (resY * 1.0/ BLOCK_SIDE);
    dim3 block (BLOCK_SIDE, BLOCK_SIDE);
    dim3 grid (blocksX, blocksY);
    int ptc = 32;
    while (ptc < resX * sizeof (unsigned))
        ptc *= 32;
    double stepX = (lowerX - upperX) / resX;
    double stepY = (upperY - lowerY) / resY;
    // launch GPU kernel
    mandelKernel <<< grid, block >>> (d_res, upperX, upperY, stepX,
        stepY, resX, resY, ptc, MAXITER);
    // get the results
    CUDA_CHECK_RETURN (cudaMemcpy (h_res, d_res, resY * ptc,
        cudaMemcpyDeviceToHost));
    *pixels = h_res;
    *currpitch = ptc;
}
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_943_0.png)

图 11.15 计算 100 帧全高清分辨率序列的平均执行时间（柱状图），适用于多种线程配置。折线和数字标签表示相对于仅 GPU 执行时间的时间百分比。

我们的程序在 Linux 平台上进行了测试，该平台配备了 AMD Ryzen 3900X 12 核心 24 线程 CPU 和 RTX 2060 Super GPU 卡。图 11.15 展示了在 HD 分辨率（1920 × 1080）下生成 100 帧的 10 次运行的平均计时结果。起始帧的最大迭代限制设置为 100，结束帧的最大迭代限制设置为 10,000。

图 11.15 清晰地说明，对于手头的问题，所使用的 CPU 和 GPU 大致相当。因此，将两者结合起来将任一设备单独能实现的执行时间减半，这也不足为奇。

总之，上述用于曼德勃罗集混合计算的配置是许多可能设计之一。例如，任务队列/元组空间可以是主动的而非被动的，即它可以检测/选取适合某种机器的任务并“推”送它们，与上述描述的“拉”设置形成对比。虽然我们的设计不是元组空间方法，但它确实说明了这种范式的潜力，并希望能激发关于改进混合/异构计算设计的想法。

此外，还可以将多项改进纳入这种初步方法中。例如，对 MandelRegion 对象进行预分配和显式内存管理将消除大部分主机内存分配开销。然而，这和其他潜在改进都超出了本应用程序的范围，该程序旨在作为概念说明工具。

## 11.5.2 分布式分组密码加密：静态负载均衡案例研究

在 GPU 节点集群上使用 AES 算法加密大量数据的问题已在第 6.15.2 节中探讨。在那个案例研究中，采用了涉及主节点和工作节点之间握手的动态负载均衡方法，但结果平平。在本节中，我们将通过静态平衡负载来扩展这项工作。该分析足够通用，可应用于任何分组密码，而不仅仅是 AES。

在第 5.24 节中，我们研究了在尝试解密 DES 加密密文时，对 $2^{56}$ 大小的密钥空间进行静态分区的问题。DES 暴力破解案例研究采用了一种分区方案，该方案将密钥空间的等份分配给每个计算节点，而不考虑其相对性能。这是一个明显的缺陷，可能会影响性能。

在此，我们将使用可分割负载分析来解决负载平衡问题。如第 11.3 节所述，第一步是建立与输入大小和执行时间相关的成本模型参数。这归结为加密不同大小的明文并确定相应的执行时间。结果（平均超过 100 次运行）如图 11.16 所示。执行平台（无论是硬件还是软件）与第 6.15.2 节中使用的平台相同。因此，我们每个 CUDA 块使用了 512 个线程，因为这已被证明是最佳选择（参见图 6.44）。

很明显，线性或仿射模型都不适合 CPU 或 GPU 曲线的整体。有趣的是，对于小到中等大小的消息，GPU 比 CPU 慢得多，这是因为需要通过 PCIe 总线传输数据。直到输入开始超过 100 MiB 标记时，GPU 才开始提供切实的优势。

这些曲线可以被视为分段线性，因为对于 CPU 的 [64 kiB, 256 MiB] 范围和 GPU 的 [16, 256] MiB 范围，一条直线是合理的近似，其为

$t_{CPU} = 3.975 \cdot 10^{-9} \frac{sec}{Byte} L + 8.788 \cdot 10^{-5} \text{ sec}$ (11.43)

和

$t_{GPU} = 9.133 \cdot 10^{-10} \frac{sec}{Byte} L + 0.25 \text{ sec}$, (11.44)

其中 $L$ 是明文大小。

这些范围适合我们的分析，因为我们将把输入分成比第 6.15.2 节中使用的更大的块。此外，这些仿射方程与 Eq. (11.5) 的计算模型相匹配，即 $t_{comp} = p_i(part_i L + \epsilon_i)$，如果我们使用

$p_{CPU} = 3.975 \cdot 10^{-9} \frac{sec}{B}$ 和 $e_{CPU} = \frac{8.788 \cdot 10^{-5} s}{3.975 \cdot 10^{-9} s/B} = 22107 B$, (11.45)

![](img/3bb2d26f75394d1c5a3c31f11b290faf_945_0.png)

图 11.16 单个 CPU 核心和 GPU 相对于明文大小的平均执行时间对数-对数图。消息大小从 $2^{10}$ 到 $2^{28}$ 字节，以指数步骤变化。误差栏对应相关实验集的标准偏差。

$p_{GPU} = 9.133 \cdot 10^{-10} \frac{s}{B} \text{ 和 } e_{GPU} = \frac{0.25 s}{9.133 \cdot 10^{-10} s/B} = 273919467 B.$ (11.46)

类似的程序（通过乒乓程序，参见第 5 章练习 4）可以产生通信模型参数。对于在同一台 Ryzen 9 3900X 主机上运行的两个 MPI 进程，我们得到一条最小二乘直线：$y = 9.899 \cdot 10^{-11} \cdot x - 5.071 \cdot 10^{-6}$。这个线性方程转化为以下通信参数：$l = 9.899 \cdot 10^{-11} s/B$ 和 $b = d = -51231 B$。负截距是回归近似的结果，因为 CPU 缓存层次结构导致分段线性通信成本（较长的消息获得较慢的通信速度）。

如果选择了 1 端口、单次分发和块类型计算（例如，通过使用 MPI_Ssend 调用来分发工作负载），并且由于 $b$ 和 $d$ 足够小可以忽略，那么问题设置将适合第 G.1.3 节中识别的具有已知 DLT 解决方案的“图像处理”类问题。在这种情况下，我们可以使用附录 G 中描述的方法作为 DLTlib 的一部分来计算分区。

在本节中，我们遵循一条替代路线，即为所有工作节点使用并行 I/O 操作，使通信配置成为 N 端口、单次分发、块类型计算。第 6.15.2 节案例研究中的程序在将片段以先到先得的方式分发给工作节点之前，先将整个输入文件读入主节点的本地内存。在本节中，我们使用 DLT 分析计算每个工作节点单片段的输入部分，并仅向工作节点通信其任务的起始索引和长度，即仅描述它们应该处理的输入部分。然后，每个工作节点继续并行执行 I/O。通信任务描述的成本是

