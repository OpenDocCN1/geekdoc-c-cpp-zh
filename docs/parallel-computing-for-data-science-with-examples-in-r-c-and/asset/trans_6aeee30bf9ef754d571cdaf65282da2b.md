
case。此外，如前所述，全局内存的长延迟可能通过拥有大量硬件可以分时共享的线程来解决，以隐藏该延迟；当一个 warp 正在从内存获取数据时，另一个 warp 可以执行，因此不会因长获取延迟而浪费时间。出于这些原因，CUDA 程序员通常使用大量线程，每个线程只执行少量工作——这与 OpenMP 之类的东西形成了鲜明对比。

## 6.4.2.5 网格配置选择

在选择块数量和每块线程数量时，人们通常知道想要的线程数量（回顾，这可能远多于设备一次能物理运行的数量，这是出于改善内存延迟问题的考虑），因此配置主要归结为选择块大小。这是一门微妙的艺术，同样超出了本书的范围，但以下是注意事项的概述：

- 设备对块大小、每个 SM 上的线程数量等会有限制。（参见下文 6.4.2.9 节。）
- 由于调度是以 warp 为基础进行的，块大小应为 warp 大小的倍数，目前为 32。
- 希望利用所有 SM。如果块大小设置得太大，则并非所有 SM 都会被使用，因为一个块不能跨 SM 拆分。
- 如前所述，屏障同步只能在块级别有效进行。块越大，屏障延迟越多，因此可能希望使用较小的块。
- 另一方面，如果使用共享内存，这只能在块级别进行，高效使用可能表明应使用较大的块。
- 如果两个线程在做不相关的工作，或者做相同的工作但包含许多 if/else，如果它们在同一个块中，会导致大量线程分歧。在某些情况下，可能预先知道哪些线程会执行“if”，哪些会执行“else”，在这种情况下，如果可能，应将它们放在不同的块中。
- 一个常被引用的经验法则是每块线程数在 128 到 256 之间。

## 6.4.2.6 GPU 中的延迟隐藏

在 6.4.1 节的代码示例中，我们为矩阵的每一行分配一个线程。这种细粒度并行程度可能会让习惯于经典共享内存编程的人感到惊讶。2.7 节确实指出，由于缓存效应等原因，拥有比核心更多的线程可能有好处，但在多核环境下，这仅仅意味着多出 *少数* 线程。相比之下，在 GPU 世界中，鼓励拥有大量线程，⁴ 以绕过 GPU 中的内存延迟问题：如果 GPU 操作系统感知到给定线程所需的内存访问可能会有相当大的延迟，则该线程会被挂起，并找到另一个线程来运行；通过拥有大量线程，我们确保操作系统能成功找到一个新线程来处理此事。这里我们使用了 *延迟隐藏*（2.5 节）。

还要注意，虽然上一段提到操作系统感知到 *某个* 线程面临内存延迟，但这是一种过度简化。由于线程是以 warp 为单位调度的，如果只有一个线程面临内存延迟，那么整个 warp 必须等待。

另一方面，这实际上是一个优点，具体如下。GPU 中的全局内存使用 *低位交错*，这意味着连续的内存地址在物理上存储在可同时访问的位置。此外，内存支持 *突发模式*，这意味着可以一次请求访问多个连续位置。

这意味着，如果我们能设计代码，使得连续线程访问内存中的连续位置，就能获得巨大的好处。在这种情况下，你可以明白为什么 NVIDIA 设计师明智地选择以 warp 组为单位安排线程执行，从而为我们提供了出色的延迟隐藏。

⁴ 不过，也有限制，设置过多线程的请求可能会失败。

## 6.4.2.7 共享内存

如前所述，GPU 拥有少量的 *共享内存*，术语 *共享* 的意思是块中的线程共享该存储。与访问全局内存（位于芯片外）相比，访问共享内存既低延迟又高带宽。如前所述，其大小较小，因此程序员必须预测在任何给定时间，代码可能会反复访问哪些数据（如果有）。如果数据存在，代码可以将其从全局内存复制到共享内存，并访问后者，从而获得性能提升。本质上，共享内存是程序员管理的缓存。

共享内存在内核启动时作为第三个配置参数分配，例如：

```
sieve <<<dimGrid, dimBlock, psize>>>(dprimes, n, nth);
```

它需要在内核中声明，例如：

```
extern __shared__ int sprimes[];
```

## 6.4.2.8 更多硬件细节

共享内存的使用细节超出了本书的范围。事实上，这里有太多内容，无法舒适地全部包含在内。

这一切都说明了为什么我们在 6.2 节中的讨论建议大多数用户要么（a）满足于编写“相当快但简单”的 CUDA 代码，要么（b）主要依赖于预优化 CUDA 代码库或与高质量 CUDA 代码交互的 R 代码库。

## 6.4.2.9 资源限制

任何 CUDA 设备对块数量、每块线程数等都有限制。出于安全考虑，对 cudaMalloc() 的调用应伴随错误检查，例如：

```
if (cudaSuccess != cudaMalloc(...)) {...}
```

以下是打印一些选定资源限制的代码：

```
#include <cuda.h>
#include <stdio.h>

int main()
{
    cudaDeviceProp Props;
    cudaGetDeviceProperties(&Props, 0);
    printf("shared mem: %d\n", Props.sharedMemPerBlock);
    printf("max threads/block: %d\n", Props.maxThreadsPerBlock);
    printf("max blocks: %d\n", Props.maxGridSize[0]);
    printf("total Const mem: %d\n", Props.totalConstMem);
}
```

我在我的机器上编译并运行了该程序：

```
% nvcc -o cudaprops CUDAProperties.cu
% cudaprops
shared mem: 49152
max threads/block: 1024
max blocks: 65535
total Const mem: 65536
```

查阅 cudaGetDeviceProperties() 的文档以确定其他资源限制。

## 6.5 示例：相互入链问题

再次，我们的示例涉及我们的相互 Web 出链问题，最初在 1.4 节中介绍。以下是 GPU 上计算的一种方法，但与 5.9.1 节中所做的更改相同：我们现在查看入站链接。因此，我们正在寻找邻接矩阵列对之间 1 的匹配，而不是出链示例中的行。（或者等效地，假设我们对出链感兴趣，但以转置形式存储矩阵。）

做此更改的原因是，该示例将说明 6.4.2.6 节中讨论的 GPU 延迟隐藏原理。例如，考虑线程 3 和 4。在下面代码中的 "i"（即最外层）循环中，这两个线程将处理矩阵的连续列。由于 GPU 以同步方式运行这两个线程，并且存储是行主序的，线程 4 将始终访问与线程 3 相同行中的矩阵元素，但这两次访问是相邻元素。因此，我们可以真正利用内存芯片中的突发模式。

### 6.5.1 代码

```
// MutIn.cu: finds mean number of mutual inlinks,
// among all pairs of Web sites in our set; in
// checking (i,j) pairs, thread k will handle all i
// such that i mod toth = k, where toth is
// the number of threads
//
// usage:
//    mutin numvertices numblocks

#include <cuda.h>
#include <stdio.h>
#include <stdlib.h>

// block size is hard coded as 192
#define BLOCKSIZE 192

// kernel: processes all pairs assigned to
// a given thread
__global__ void procpairs(int *m, int *tot, int n)
{
    // total number of threads =
    // number of blocks * block size
    int toth = gridDim.x * BLOCKSIZE,
        // my thread number
        me = blockIdx.x * blockDim.x + threadIdx.x;
    int i, j, k, sum = 0;
    // various columns i
    for (i = me; i < n; i += toth) {
        for (j = i + 1; j < n; j++) { // all columns j > i
            for (k = 0; k < n; k++)
                sum += m[n * k + i] * m[n * k + j];
        }
    }
    atomicAdd(tot, sum);
}

int main(int argc, char **argv)
{
    int n = atoi(argv[1]),    // number of vertices
        nblk = atoi(argv[2]); // number of blocks
    // the usual initializations
    int *hm,    // host matrix
        *dm,    // device matrix
        htot,   // host grand total
        *dtot;  // device grand total
    int msize = n * n * sizeof(int);
```
