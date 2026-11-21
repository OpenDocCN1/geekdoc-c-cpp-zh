

存储是非确定性的，因为这是一个数据竞争。但是，如果写入操作针对的是同一个 32 位字的不同部分，则没有冲突，也没有数据竞争。例如，下面的 testShared 内核在对第 16-21 行进行检查时不会报告错误：

```
// File : sharedMemoryTest.cu
__global__ void testShared () // assuming 256-thread ID block
{
    __shared__ unsigned char count[256]; // one byte per element
    int myID = threadIdx.x;
    count[myID]=0; // shared memory initialization
    __syncthreads ();

    for(int i=0;i<100;i++)
        count[myID]++; // four threads write to different parts of the 32-bit word
    __syncthreads ();

    // check for discrepancies
    if (myID==0)
    {
        for(int i=0;i<256;i++)
        if(count[i]!=100)
        printf ( "Error at %i\n", myID);
    }
}
//
__global__ void testShared2 () // assuming 256-thread ID block
{
    __shared__ int count[64]; // 32-bits per element
    int myID = threadIdx.x;
    if (myID<64) count[myID]=0;
    __syncthreads ();
    for(int i=0;i<100;i++)
        count[myID / 4]++; // four threads write to the same 32-bit word
    __syncthreads ();
    if (myID==0)
    {
        for(int i=0;i<64;i++)
        if(count[i]!=400)
        printf ( "Error 2 at %i (%i)\n" , i, count[i]);
    }
}
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_476_0.png)

### 图 6.15 32 线程 warp 的四种不同共享内存访问模式及其对体冲突的影响。线程按其访问的体着色。(a) 每个线程访问 data[2*10] 元素，导致两路体冲突。(b) 所有线程都尝试访问元素 data[7]（无冲突）。(c) 每个线程访问 data[tid & 7] 元素，导致两路体冲突。(d) 所有线程访问不同的体，两组分别访问 data[13] 和 data[15]。例如，如果线程 12 访问 data[35]，则会存在冲突。

相比之下，testShared2 内核（第 25 行）有多个线程向同一个 32 位字写入，将对 count 数组的所有位置报告错误，因为所有元素的值都将是 100，而不是预期的 400。

图 6.15 探讨了四种不同的访问模式及其对体冲突的影响。

接下来，我们将探讨如何将无体冲突设计应用于第 6.6.2 节中介绍的直方图计算示例。

清单 6.7 中的内核设计未考虑共享内存划分为体的组织，因此可能发生体冲突。输入数据的随机性带来了挑战，因为我们无法预测每个线程在任何时刻会访问哪个体。防止冲突发生的唯一方法是强制每个线程使用不同的体，这反过来意味着我们需要为活跃 warp 中的每个线程提供一个单独的直方图计数数组。这将使共享内存需求增加 warpSize 倍！取决于输入图像的最大灰度级数，我们得到表 6.7 中列出的需求。

### 表 6.7 在图像直方图计算期间，为每个 SM 提供无冲突访问所需的共享内存估算（假设每个计数器为 32 位整数）。

| 最大灰度级数 | 计算能力 | 共享内存体数 | 共享内存容量 | 内存需求 | 无冲突解决方案可行 |
|---|---|---|---|---|---|
| 256 | 3.x, 5.x | 32 | 48KiB | 32768 | √ |
| 512 | | | | 65536 | X |
| 768 | | | | 98304 | X |
| 1024 | | | | 131072 | X |
| 256 | 7.0 | 32 | 96KiB | 32768 | √ |
| 512 | | | | 65536 | √ |
| 768 | | | | 98304 | √ |
| 1024 | | | | 131072 | X |
| 256 | 7.5 | 32 | 64KiB | 32768 | √ |
| 512 | | | | 65536 | √ |
| 768 | | | | 98304 | X |
| 1024 | | | | 131072 | X |
| 256 | 8.0 | 32 | 163KiB | 32768 | √ |
| 512 | | | | 65536 | √ |
| 768 | | | | 98304 | √ |
| 1024 | | | | 131072 | √ |
| 256 | 8.6 | 32 | 99KiB | 32768 | √ |
| 512 | | | | 65536 | √ |
| 768 | | | | 98304 | √ |
| 1024 | | | | 131072 | X |

表 6.7 中的内存需求计算基于以下公式

```
sharedMemReq = numBanks * sizeof(int) * grayLevels.
```

无冲突解决方案要求为每个线程进行错位数组分配，方式类似于从全局内存获取输入数据（参见图 6.10），以保证每个线程独占使用一个体。这种安排如图 6.16 所示。

将每个线程限制在 localHist 数组的其自身部分的“诀窍”是，将像素灰度级提供的偏移量乘以 warpSize（对于 warpSize=32，则左移 5 位）。

生成的内核如清单 6.23 所示。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_478_0.png)

### 清单 6.23：无冲突共享内存访问的直方图计算内核，warp 中的每个线程使用 localHist 数组的私有部分。代码假设固定的 warp 大小为 32。

```
// File : histogram_noConflict/histogram_V1.cu
..
const int BINS4ALL = BINS * 32;
..
**********************************************************************
__global__ void GPU_histogram_V1 (int *in, int N, int *h)
{
    int glob_id = blockIdx.x * blockDim.x + threadIdx.x;
    int locId = threadIdx.x;
    int GRIDSIZE = gridDim.x * blockDim.x;
    __shared__ int localHist[BINS4ALL];
    int bankId = locId & 0x1f; // Optimized version of locId % warpSize;
    int i;
    // initialize the local, shared-memory bins
    for (i = locId; i < BINS4ALL; i += blockDim.x)
        localHist[i] = 0;
    // wait for all warps to complete the previous step
    __syncthreads ();
    // start processing the image data
    for (i = globId; i < N; i += GRIDSIZE)
    {
        int temp = in[i];
        int v = temp & 0xFF;
        localHist[bankId + (v << 5)]++; // Optimized version of localHist[bankId * 32 + v]++;
        v = (temp >> 8) & 0xFF;
        localHist[bankId + (v << 5)]++;
        v = (temp >> 16) & 0xFF;
        localHist[bankId + (v << 5)]++;
        v = (temp >> 24) & 0xFF;
        localHist[bankId + (v << 5)]++;
    }
    // wait for all warps to complete the local calculations, before
    // updating the global counts
    __syncthreads ();
    // use atomic operations to add the local findings to the global
    // memory bins
    for (i = locId; i < BINS4ALL; i += blockDim.x)
        atomicAdd (h + (i >> 5), localHist[i]); // Optimized version of atomicAdd (h + (i / warpSize), localHist[i]);
}
```

消除体冲突的一个副作用是 atomicAdd 操作变得多余（参见上述第 27、29、31 和 33 行），从而进一步提高了整体执行速度。

仔细检查清单 6.23 中的第 25-33 行会发现，连续行之间存在依赖关系，这阻止了 ILP。一个简单的解决方案是重新排列计算并引入几个局部变量。

在展示生成的内核之前，我们还需要解决一个问题：自 Fermi 以来的所有 NVIDIA GPU 架构都支持在 SM 中并发执行多个 warp。这意味着对于这些设备以及超过 warpSize 的线程块，清单 6.23 中的内核是错误的。故障源于通过共享 32 个局部直方图，在属于不同 warp 的线程之间产生的竞争条件。一个简单的修复方法是，如果设备具有此类功能，则限制块大小，如下所示：

### 清单 6.24：启动清单 6.23 中内核的 main 函数部分。

```
// File : histogram_noConflict/histogram_V1.cu

int main (int argc, char **argv)
{
    ...
    cudaDeviceProp pr;
    cudaGetDeviceProperties (&pr, 0); // replace 0 with appropriate ID in case of a multi-GPU system
    int SM = pr.multiProcessorCount;
    int blockSize = 32;
    int gridSize = min (SM, (int)ceil ((1.0 * N / blockSize));
    ...
    histogram_V1 <<< gridSize, blockSize, 0 >>> (d_in, N, d_hist);
    ...
}
```

第 48-50 行查询设备功能，以便尽可能启动与 SM 数量相同数量的块。我们无法启动超过 \(\lceil \frac{N}{blockSize} \rceil\) 个块，因此第 52 行使用最小表达式。

