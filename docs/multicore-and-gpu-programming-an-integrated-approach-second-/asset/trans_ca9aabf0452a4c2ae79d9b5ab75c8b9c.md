

```cuda
cudaError_t cudaStreamEndCapture(
cudaStream_t stream, // Stream that is being captured (IN)
cudaGraph_t *pGraph); // Pointer to graph object to receive the captured graph (IN/OUT)
```

流捕获适用于除默认（NULL）流之外的所有流。一旦图被捕获，实例化和执行阶段与前一节详细说明的相同。

诚然，显式创建图是暴露所有潜在并发性的最佳方式。捕获流不提供这种灵活性。为了弥补这一缺陷，允许捕获覆盖多个流。此外，为了能够建立跨流依赖关系，允许使用以下函数使一个流等待另一个流中的事件：

```cuda
cudaError_t cudaStreamWaitEvent(
cudaStream_t stream, // Stream to wait for an event (IN)
cudaEvent_t event, // Event to wait for (IN)
unsigned int flags); // Operation parameters (should be zero) (IN)
```

显然，为了使此功能生效，事件必须在另一个流中触发。

流捕获必须在一个流上启动（称为 _源流_）。在正在被捕获的流上创建/记录事件会创建一个 _捕获事件_。另一个（未被捕获）流如果被设置为等待捕获事件，也会被置于捕获模式，提交给它的操作将成为捕获图的一部分。

源流是应该触发所有计算启动，并且应该最后完成（即等待所有其他流完成）的流。

例如，考虑图 6.22(a) 中的图。理想情况下，我们希望在两个不同的流中运行六个内核。

放置在流中的操作按其放置顺序执行。因此，如果 A 和 C 放置在同一流中，则无需让 C 显式等待 A。但是，为了让 C 等待 B，如果 B 放置在另一个流中，则必须在 B 执行完成后生成/记录一个事件，并且在 C 开始之前必须预期到该事件。

为了实现这种编排，使用了四个事件：

- startEvent: 在源流中记录并在第二个流中等待，同时也将后者置于捕获模式。该事件还用于初始化第二个流操作的执行。
- finishEvent: 在第二个流中记录并在源流中等待，有效地标志图执行的结束。
- eventC2D: 在源流中记录并在第二个流中等待，触发 D 内核的执行。
- eventB2C: 在第二个流中记录并在源流中等待，触发 C 内核的执行。

实现图捕获的代码如下：

![](img/3bb2d26f75394d1c5a3c31f11b290faf_512_0.png)

图 6.22 (a) 带有六个内核及其依赖关系的示例图。(b) 在两个流 str1 和 str2 中执行图，带有强制执行依赖关系的事件记录和事件等待节点。str1 是源流。符号引用清单 6.31 的代码。

## 清单 6.31: 图 6.22 中图的 CUDA 流捕获代码。

```cuda
// File : graphCaptureExample.cu

//... __global__ void A() { // Just for demo purposes
    printf("A\n");
}

int main ()
{
    cudaStream_t str1, str2, execStream;

    cudaStreamCreate(&str1);
    cudaStreamCreate(&str2);
    cudaStreamCreate(&execStream);
    cudaGraph_t gr;
    cudaEvent_t eventB2C, eventC2D, startEvent, finishEvent;
    cudaEventCreate(&eventB2C);
    cudaEventCreate(&eventC2D);
    cudaEventCreate(&startEvent);
    cudaEventCreate(&finishEvent);

    // origin stream
    cudaStreamBeginCapture(str1, cudaStreamCaptureModeGlobal);
    cudaEventRecord(startEvent, str1);
    A<<<1,1,0,str1>>>;
    cudaStreamWaitEvent(str1, eventB2C, 0);
    C<<<1,1,0,str1>>>;
    cudaEventRecord(eventC2D, str1);
    E<<<1,1,0,str1>>>;
    // second captured stream
    cudaStreamWaitEvent(str2, startEvent, 0);
    B<<<1,1,0,str2>>>;
    cudaEventRecord(eventB2C, str2);
    cudaStreamWaitEvent(str2, eventC2D, 0);
    D<<<1,1,0,str2>>>;
    F<<<1,1,0,str2>>>;
    cudaEventRecord(finishEvent, str2);
    cudaStreamWaitEvent(str1, finishEvent, 0);
    cudaStreamEndCapture(str1, &gr);
    // Instantiation phase
    cudaGraphExec_t instance;
    cudaGraphInstantiate(&instance, gr, NULL, NULL, 0);
    // Execution phase
    cudaGraphLaunch(instance, execStream);
    cudaStreamSynchronize(execStream);
    . .
}
```

上述代码的关键点如下：

- 第 22 行将 `str1` 流置于捕获模式，使其成为源流。当第二个流（`str2`）被设置为等待 `startEvent` 事件时（第 31 行），它将进入捕获模式。
- 捕获在第 40 行结束，随之创建 CUDA 图。
- 最后一个被捕获的操作是等待 `finishEvent`（第 39 行），它实际上成为图中的最后一个节点。该事件在第二个流中的操作终止时生成（第 37 行）。
- 图的实例化和执行阶段与前一节讨论的相同。唯一的区别在于第 45 行，未收集诊断信息（未提供日志缓冲区或节点地址）。

## 6.9 线程束函数

线程束函数（也称为线程束内置函数或线程束原语）是允许线程束中的线程相互通信/交换数据并执行简单计算的函数，无需使用共享内存，仅通过寄存器。此特性使得线程束函数在内核优化过程中是一种非常有效的工具。

在线程束原语的上下文中，构成线程束的线程称为车道。每个车道在 [0, 31] 范围内都有一个唯一 ID。大多数线程束原语接收一个所谓的掩码参数，通过为每个车道分配一位来识别哪些车道将参与相应的操作。因此，如果我们希望所有车道都参与，掩码的值应为 0xFFFFFFFF 或 2^32 - 1。

掩码对车道 ID 的影响通过图 6.23 中的示例进行说明。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_514_0.png)

图 6.23 掩码及其对应车道 ID 的示例。没有车道 ID 的线程不参与线程束原语。

线程束函数分为：

- 投票函数，用于集体查询所有车道，
- 洗牌函数，用于数据交换，
- 匹配函数，用于在所有选定车道中广播和比较值，以及
- 矩阵函数，使用 Volta/Fermi 引入的张量核心加速矩阵操作。

作为示例，让我们考虑清单 6.16 中的奇数计数内核，它手动执行结果归约，为清晰起见如下所示：

## 清单 6.32: 奇数计数内核，来自清单 6.15 的重复。

```cuda
// File : odd-maxActive.cu
__global__ void countOdds ( int *d, int n, int *odds )
{
extern __shared__ int count[];
int myID = blockIdx.x * blockDim.x + threadIdx.x;
int localID = threadIdx.x;
count[localID] = 0;
if (myID < N)
    count[localID] = d[myID] % 2;
__syncthreads ();
// reduction phase: sum up the block
int step = 1;
int otherId = localID + step;
while ((otherId < blockDim.x) && ((localID & step) == 0) )
{
    count[localID] += count[otherId];
    step <<= 1;
    otherId = localID | step;
    __syncthreads ();
}
// add to global counter
if (localID == 0)
    atomicAdd(odds, count[0]);
}
```

归约阶段可以通过利用 “下移洗牌” __shfl_down_sync 函数来完成，分两个阶段执行归约：一个用于在线程束内收集结果，另一个用于累积部分线程束结果：

## 清单 6.33: 使用线程束原语的奇数计数内核。

```cuda
// File : odd_warpPrim.cu
__global__ void countOdds (int *d, int N, int *odds)
{
extern __shared__ int count[];
int myID = blockIdx.x * blockDim.x + threadIdx.x;
int totalThr = blockDim.x * gridDim.x;
int localID = threadIdx.x;
count[localID] = 0;
for(int i = myID; i < N; i+= totalThr)
    count[localID] += d[i] % 2;
__syncthreads ();
// reduction phase 1: sum up the warp results
unsigned mask = 0xffffffff;
int val = count[localID];
for(int offset=16; offset>0; offset/=2)
{
    val += __shfl_down_sync(mask, val, offset);
    if(localID % 32 ==0) // lane 0 in all warps
```

