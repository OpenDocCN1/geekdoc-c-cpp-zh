

```
extern __shared__ int count[];
int myId = blockIdx.x * blockDim.x + threadIdx.x;
int totalThr = blockDim.x * gridDim.x;
int localId = threadIdx.x;
count[localId] = 0;
for (int i = myId; i < N; i += totalThr)
    count[localId] += (d[i] % 2);
__syncthreads ();
for (int stride = blockDim.x / 2; stride > 0; stride >>= 1)
    if (localId < stride)
        count[localId] += count[localId + stride];
__syncthreads ();
// reduction phase: sum up the block
// ...
/*
int main (int argc, char **argv)
{
    ...
    cudaDeviceProp pr;
    cudaGetDeviceProperties (&pr, 0); // replace 0 with
    appropriate ID in case of a multi-GPU system
    int SM = pr.multiProcessorCount;
    int blockSize = 256;
    int blockPerSM, gridSize;
    cudaOccupancyMaxActiveBlocksPerMultiprocessor(&blockPerSM, (void *) countOdds, blockSize, sharedSize(blockSize));
    gridSize = min ( (int)ceil (1.0 * N / blockSize), blockPerSM * SM);
    countOdds <<< gridSize, blockSize, blockSize * sizeof (int) >>> (d, N, dres);
    ...
}
```

内核修改位于第 122 行和第 123 行，其中线程使用循环遍历输入数据。块大小在第 136 行固定，每个 SM 的最佳块数在第 138 行计算。

为了计算网格大小，我们需要可用的 SM 数量（在第 132–134 行检索）以及可用于处理给定问题的最大块数（⌈N/blockSize⌉）。利用这两个数字，我们可以在第 140 行计算网格大小。

总之，本节提供了通过自定义函数以及 Nvidia 为同一目的提供的库函数来解决执行配置问题的初步方法。两者都不完美。最佳执行配置只能通过实验确定，因为性能取决于许多因素，而不仅仅是占用率（例如，寄存器消耗）。因此，必须对各种配置和输入对应用程序进行测试。Nvidia 的 Visual Profiler 是这一过程中的不可或缺的工具（参见第 6.13 节）。

## 6.7.2 内核结构

内核的结构影响 SM 的利用效率。分支操作会导致不遵循特定分支的线程停滞，如图 6.4 所示。清单 6.17 是清单 6.4 中代码的微小变体，使每个线程完成的工作明确取决于其 ID：

```
Listing 6.17: An example of a kernel that causes half of the threads in a warp to stall.

__global__ void foo()
{
    int ID = threadIdx.y * blockDim.x + threadIdx.x;
    if (ID % 2 == 0)
    {
        doSmt( ID );
    }
    else
    {
        doSmtElse( ID );
    }
    doFinal( ID );
}
```

从 Volta 架构开始，Nvidia 引入了一种称为独立线程调度（Independent Thread Scheduling）的机制，该机制通过为 warp 中的每个线程提供单独的程序计数器和单独的调用栈，修改了分歧线程的调度方式。这与之前架构中每个 warp 只有一个程序计数器和栈的方式有很大不同。然而，分歧仍然是困扰较新 GPU 设计的性能问题，因此本节的讨论同样适用。新设计如何影响 warp 调度将在第 6.7.2.1 节中讨论。

解决停滞问题的一种方法是修改条件，使 warp 中的所有线程遵循相同的执行路径，但它们在 warp 或块之间分歧。可以为每个线程计算一个替代 ID（在以下代码示例中称为 IDprime），该 ID 在每个 warp 中交替为普遍偶数或普遍奇数。新 ID 可以使用以下公式计算：

\(ID' = (ID - warpSize \cdot \lceil \frac{warpID}{2} \rceil) \cdot 2 + (warpID \% 2), \quad (6.7)\)

其中 ID 是原始线程 ID，warpID 使用公式 \(warpID = \lfloor \frac{ID}{warpSize} \rfloor\) 枚举 warp。公式 (6.7) 可以分解并解释如下：

- 最后一项 (warpID%2) 强制 warp 中的所有线程在偶数或奇数 ID 之间交替，与 warpID 的偶数或奇数属性相匹配。
- 第一项的乘数 (2) 使线程形成 ID 相差 2 的组（实际上全是奇数或全是偶数）。
- 方程中第一项的偏移量（\(-warpSize \cdot \lceil \frac{warpID}{2} \rceil\)）调整每个新偶数（奇数）warp 的起始位置，使其与前一个偶数（奇数）warp 相距 warpSize。

公式 (6.7) 可以轻松计算为：

```
int warpID = ID / warpSize;
int IDprime = (ID - (warpID + 1) / 2 * warpSize)*2 + (warpID % 2);
```

或者，通过假设固定 warp 大小为 32 而牺牲一点可移植性，我们可以使用位运算符高效实现公式 (6.7) 的向上取整和向下取整函数，使计算速度大大加快：

```
const int offPow=5; // reflects a warp size of 32
...
int warpID = ID >> offPow;
int IDprime = ((ID - (((warpID + 1) >> 1) << offPow)) << 1) + (warpID & 1);
```

以下代码显示了尽管使用 if-else 块，但能够产生非停滞内核的完整修改：

Listing 6.18: An example of a kernel that would not cause intra-warp branching, while doing the same work as the one in Listing 6.17.

```
// File : WarpFix.cu
...
__global__ void foo ()
{
int ID = threadIdx.y * blockDim.x + threadIdx.x;
int warpID = ID >> offPow;
int IDprime = ((ID - (((warpID + 1) >> 1) << offPow)) << 1) + (warpID & 1);
if ((warpID & 1) == 0) // modulo-2 condition
{
doSmt(IDprime);
}
else
{
doSmtElse(IDprime);
}
doFinal(IDprime);
}
```

此解决方案仅在块大小是 warp 大小 2 倍的倍数时才有效，例如 64、128、192 等。例如，如果我们有一个大小为 B 的块，且

2 · k · warpSize ≤ B ≤ 2 · (k + 1) · warpSize，

那么由 ID 在 2 · k · warpSize − 1 和 B − 1 之间的线程组成的 warp 无法使用利用 IDprime 的程序逻辑。

如果内核涉及多路决策怎么办？例如，一个具有 N 种结果的 switch 语句。在这种情况下，仍然可以安排线程在遵循相同路径的 warp 中。唯一的注意事项是，块的大小必须是 N*warpSize 的倍数。然后我们可以使用以下 ID' 计算：

ID' = grpOff + 
(ID - grpOff - (warpID%N) * warpSize) * N + 
(warpID%N), (6.8)

其中

grpOff = \lfloor \frac{warpID}{N} \rfloor * warpSize * N.

公式 (6.8) 可以分解并解释如下：

- grpOff 表示连续的 N * warpSize 线程组的第一个线程 ID。从这个位置开始，公式 (6.8) 中的第二项调整线程以达到预期效果，即使连续线程获得相差 N 的 ID。
- 第二项的乘数 (N) 使线程形成 ID 相差 N 的组。从 ID 中减去的项（即 grpOff - (warpID%N) * warpSize）调整 ID'，使其从 grpOff 起始点开始。
- 最后一项 (warpID%N) 强制 warp 中的所有线程获得一个导致它们走向相同路径的 ID'。

清单 6.19 为三路决策控制结构实现了公式 (6.8)。

```
Listing 6.19: A solution to the stalling problem for a three-way decision structure.

// File : warpFixMultiway.cu

const int N = 3;

__global__ void foo ()
{
int ID = threadIdx.x;
int warpID = ID / warpSize;
int grpOff = (warpID / N) * warpSize * N;
int IDprime = grpOff + (ID - grpOff - (warpID % N) * warpSize) * N +
    (warpID % N);
printf ("Thread %d in warp", ID, IDprime); // just for illustration purposes

switch (warpID % N)
{
case 0:
    doSmt (IDprime);
    break;
case 1:
    doSmtElse (IDprime);
    break;
default:
    doSmtElse2 (IDprime);
}
doFinal (IDprime);
}
```

对于 192 线程块和 N = 3 生成的 ID, ID' 对显示在表 6.6 中。

不幸的是，如果决策基于输入数据属性（例如，数据是偶数还是奇数），则更改 ID 无法解决路径分歧问题。在这种情况下，一种可能的解决方案是重新排列输入数据，使导致某一路径的所有数据项被分组在一起。此解决方案的可行性，以及它是否能带来整体性能收益（由于主机上重新排列带来的额外开销），取决于具体问题。

清单 6.20 说明了数据重排的背后思路：将在设备上做出的决策（第 11 行）首先在主机上执行（第 43 行），并用于移动数据以便将它们分组在一起（第 41–56 行的循环）。origPos 数组用于跟踪位置变化，以便可以根据输入数据的原始位置对结果进行重新排序（第 68–69 行）。

Listing 6.20: An example of a solution to the path divergence problem for a two-way decision based on the input data.

```
// File : warpFix_dataRearr.cu
...
__device__ int doSmtElse ( int x ) { return x; }
__device__ int doSmtElse2 ( int x ) { return x; }
...
__global__ void foo ( int *d, int N, int *r)
{
    int myID = blockIdx.x * blockDim.x + threadIdx.x;
    if (myID < N)
    {
        if ((d[myID] % 2 == 0))
            r[myID] = doSmtElse (d[myID]);
        else
            r[myID] = doSmtElse2 (d[myID]);
    }
}
// main (int argc, char **argv)
{
    int N = atoi (argv[1]);
```

