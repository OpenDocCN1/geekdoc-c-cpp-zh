

```cpp
count[localID] = val;
__syncthreads();
// reduction phase 2: sum up the warp leaders results
int step = 32;
int otherIdx = localID | step;
while ((otherIdx < blockDim.x) && ((localID & step) == 0))
{
    count[localID] += count[otherIdx];
    step <<= 1;
    otherIdx = localID | step;
    __syncthreads();
}
// add to global counter
if (localID == 0)
    atomicAdd(odds, count[0]);
```

在第一阶段（第 15-22 行），warp 中的所有线程（掩码在第 15 行设置为 0xFFFFFFFF）在偏移距离处执行成对交换和累加（第 19 行）。一旦第 17-20 行的循环完成，warp 局部结果就是 ID 为 0 的车道的“属性”，然后它将其保存到共享内存中（第 21-22 行）。

在第二阶段，存储在 0、32、64 等位置的部分结果被归约为单个块局部结果，起始于相隔 32 个位置的结果（第 27 行）。可以通过对部分结果重复执行“向下混洗”操作，将两个归约阶段合并为一个。这留给读者作为练习。

为了进一步说明“向下混洗”原语的工作原理，图 6.24 展示了 count 数组两种不同初始状态下第一阶段循环的执行情况。__shfl_down_sync 函数的签名如下：

```cpp
// Returns the value of "var" held by another lane, identified by
// adding the "delta" to the lane ID of the caller
T __shfl_down_sync(
    unsigned mask, // "mask" for participating threads (IN)
    T var, // Value contributed by each lane (IN)
    unsigned int delta, // Distance from "source" lane (IN)
    int width = warpSize) // If width is less than warpSize, warp is
// split into sections, with each section
// having lane IDs starting from 0 (IN)
```

应当注意的是，对于源车道超出宽度边界的车道（即 laneID + delta >= width），混洗操作返回同一车道的值。图 6.24 明确显示，这会导致“垃圾”在 warp 的高位车道中累积，尽管图 6.24(a) 的示例错误地暗示所有车道都获得相同的数据。这也是为什么在第 21 行我们将车道 0 隔离为拥有所需结果的车道的原因。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_517_0.png)

![](img/3bb2d26f75394d1c5a3c31f11b290faf_517_1.png)

### 图 6.24 跟踪清单 6.33 中第一个归约阶段循环以及 __shfl_down_sync 的操作，针对 (a) 所有初始值均为 1 的情况和 (b) 输入数据中包含 46 个奇数的情况。空心箭头表示没有源车道可获取数据的车道。

混洗也可以沿“向上”方向执行，使用 __shfl_up_sync，并且也可以选择单个车道作为数据源，使用 __shfl_sync：

```cpp
// Returns the value of "var" held by the source lane. Source lane ID is calculated as (srcLane % width) in case srcLane is outside
// the valid range [0,width-1]
T __shfl_sync(
    unsigned mask, // "mask" for participating threads (IN)
    T var, // Value contributed by each lane (IN)
    int srcLane, // Lane to broadcast "var" (IN)
    int width = warpSize) // If width is less than warpSize, warp is split into sections, with each section having lane IDs starting from 0 (IN)
```

如果不是因为没有源车道的问题会导致数据损坏（如我们在向下混洗示例中所示），向上混洗将允许编写扫描/前缀和操作（前缀和的示例见图 7.10）。

一个简单的修复方法是使用类似于以下的内核逻辑：

### 清单 6.34：使用 warp 原语计算求和扫描的内核。

```cpp
// File : warpScan.cu
__global__ void scan(int *d, int n, int *res)
{
    extern __shared__ int shm[];
    int *toadd; // what to add to each warp partial results
    toadd = shm + blockDim.x; // find beginning of toadd array
    int myID = threadIdx.x;
    int warpId = myID / 32;
    if (myID % 32 == 0)
        toadd[warpId] = 0;
    shm[myID] = 0;
    if (myID < n)
        shm[myID] = d[myID];
    __syncthreads();
    //
    // Scan phase 1: partial warp results
    unsigned mask = 0xffffffff;
    int val = shm[myID];
    for (int offset = 1; offset < 32; offset *= 2)
    {
        int tmp = __shfl_up_sync(mask, val, offset);
        if (myID % 32 >= offset) // source exists?
            val += tmp;
    }
    shm[myID] = val;
    __syncthreads();
    //
    // Scan phase 2: get lane 0 in each warp to find what to add to
    // each warp partial results
    if ((myID % 32 == 0))
    {
        for (int i = myID + 32; i < blockDim.x; i += 32)
            atomicAdd(&toadd[i / 32], shm[myID + 31]); // multiple warps may be running
    }
    __syncthreads();

    // Scan phase 3: complete calculation
    if (warpId > 0)
        shm[myID] += toadd[warpId];

    // Store in global memory
    if (myID < N)
        res[myID] = shm[myID];
}
scan <<< gridSize, blockSize, (blockSize + (blockSize / 32 + 1)) * sizeof(int) >>> (d, N, res);
...
```

扫描分为三个阶段：

- (1) warp 内计算，其中计算限于 32 个连续元素的部分结果。
- (2) 部分结果必须根据其前面的内容进行偏移，即每个 warp 中车道 0 之前元素存储的部分和。这些部分和由生成它们的 warp 的车道 0 在第 73-77 行控制下累加。由于我们无法控制何时或有多少个 warp 并发运行，第 76 行的原子加法是避免数据竞争所必需的。生成的偏移量存储在 toadd 数组中，其元素数量与块中的 warp 数量相同（参见第 90 行的执行配置）。
- (3) 最后，将偏移量添加到所有结果中，除了 warp 0 生成的结果（第 82 和 83 行）。

使向上混洗按预期工作的关键是根据源车道的存在有条件地更新车道的数据（第 65 行）。上述内核唯一的问题是它仅适用于单个块，因此我们的输入数据限于 1024 个元素（最大块大小）。幸运的是，大小不必是 warp 大小的倍数、2 的幂或任何其他数字。要在不使用多个内核的情况下超越单个块，我们需要块间协调，这将在第 6.10.2 节中探讨。

请注意，第 62-67 行的以下替代方案是错误的，因为 warp 原语是集体操作。除非掩码中识别的所有车道都调用它们，否则它们会阻塞：

```cpp
. . .
    for (int offset = 1; offset < 32; offset *= 2)
    {
        if (myID % 32 - offset >= 0)
            val += __shfl_up_sync(mask, val, offset);
    }
. . .
```

warp 原语家族的其他著名成员包括：

```cpp
// Returns a non-zero value if all the lanes have a non-zero
// predicate
int __all_sync(
    unsigned mask, // Mask identifying the participating lanes (IN)
    int predicate); // Value to compare (IN)

// Returns a mask with all the lanes that have "predicate" evaluate
// to non-zero
unsigned __ballot_sync(
    unsigned mask, // Mask identifying the participating lanes (IN)
    int predicate); // Value to check if it is zero or not (IN)

// Returns a mask with all the lanes that have a value matching the
// calling lane's provided value. This is available to CC 7.x
// devices and above
unsigned __match_any_sync(
    unsigned mask, // Mask identifying the participating lanes (IN)
    T value); // Value to match with other lanes (IN)

// Returns a mask corresponding to the lanes executing the function
unsigned int __activemask();
```

列出的最后一个可以帮助我们确定正在执行决策结构分支的线程。以下示例是计算奇数的另一种方式，内核为每个数据元素分配一个线程：

### 清单 6.35：使用 warp 原语计算奇数的替代内核。

```cpp
// File : odd_warpFunc2.cu
__global__ void countOdds(int *d, int n, int *odds)
{
    extern __shared__ int count[];
    int myID = blockIdx.x * blockDim.x + threadIdx.x;
    int localID = threadIdx.x;
    int warpID = localID / 32;
    count[localID] = 0;
    __syncthreads();
    // Phase 1: warp calculation
    if (myID < n)
```

