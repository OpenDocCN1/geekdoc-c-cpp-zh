

表 6.8 100 次运行中不同直方图计算内核的平均执行时间和标准差。输入数据为一张 3264 × 2448、8 位、灰度图像。报告的时间不包括与 GPU 之间的数据传输。

| 内核 (清单 #) | 启动配置 (grid, block) | 执行时间 (msec) |
|---|---|---|
| GPU_histogram_V1 (6.23) | 34, 32 | 0.9003 ± 0.0035 |
| GPU_histogram_V2 (6.25) | 123, 256 | 4.40 ± 0.21 |
| GPU_histogram_atomic (6.26) | 34, 256 | 0.2539 ± 0.0037 |

内存，起始地址为此大小的倍数。仿佛内存被分段，任何时刻只能访问其中一个段。

当 warp 执行涉及访问全局内存的指令时，GPU 会将单个线程请求合并/分组为涉及这些块的操作。这带来了两个挑战：

- (a) Warp 线程最好访问同一内存块中的项目。否则，它们将被迫分成与所访问块数量相同的组来执行。

- (b) 数据应在内存中排列/对齐，以便尽可能不跨越两个连续的内存块。此外，为了最大化能以“合并”方式访问集合中项目的线程数量，该集合应从块的起始点开始。

但要设计满足第一个挑战的内核，块的大小究竟是多少？当前一代 GPU 通过生成 128 字节请求来访问内存。这些请求如何得到满足取决于执行它们的内存子系统：L1 缓存、L2 缓存或全局内存。L1 缓存是 SM 局部的，因为它是共享内存的一部分，而 L2 是 GPU 范围的。

适用于计算能力 3.x 及更高设备，并在 warp 执行上下文中的规则如下：

- 如果 warp 线程请求的数据存在于 L1 缓存中，则执行单个 128 字节宽的访问操作。L1 缓存组织为映射到全局内存段的 128 字节段。否则，数据通过 32 字节操作经过 L2 缓存。这种缓存行大小的减小旨在通过避免过度预取来提高 L2 内存的利用率。显然，在缓存命中的情况下，访问以相应缓存的速度执行。否则，访问以全局内存的速度执行。L2 用于缓存全局内存，而 L1 用于缓存局部内存或在内核生命周期内为只读的全局数据。L1 的精确行为取决于设备的计算能力。17 通过将 L1 缓存设为只读，SM 共享的 L2 起到了使所有 SM 保持数据修改同步的目的。编译器会通过发出从全局内存获取数据的不同指令，自动选择哪些数据项将缓存在 L1 缓存中。程序员可以通过使用 const 关键字修饰变量和使用 __restrict__ 关键字修饰指针，为编译器提供 L1 使用提示。__restrict__ 限定符声明相应的指针是访问引用数据的唯一方式，即不存在指针别名，或两个指针指向重叠的内存区域。例如：

```
__global__ void foo(const int * __restrict__ data, int n) {
    ...
}
```

- 数据可以在 32 字节（未缓存或缓存在 L2 中）或 128 字节（缓存在 L1 中）块的范围内以任何顺序访问。这包括多个线程对同一内存位置的请求。

- 如果数据的总大小超过块大小（例如，每个项目的大小超过 4 字节），则请求将拆分为单独的 32 字节或 128 字节操作，同样取决于缓存驻留情况。

图 6.17 通过多种场景说明了合并内存访问的效果。

满足第二个挑战的关键在于正确对齐和/或填充数据结构。为此，可以使用 __align__ 限定符，以便编译器自动执行对齐/填充。__align__ 限定符期望一个参数，对应为结构保留的内存大小（字节）。示例见清单 6.27。

清单 6.27：填充并对齐的数据结构示例。它在内存中占用 16 字节，因此在数组中使用时，所有数组元素都从 16 的倍数地址开始。

```
struct __align__(16) point {
    int x, y;
    unsigned char color[3];
};
point *d_p;
cudaMalloc((void **)&d_p, sizeof(point) * DATASIZE);
```

上述示例将保留如图 6.18 所示的全局内存块，cudaMalloc 返回适合合并访问的块。

当需要二维数组时，事情变得更“有趣”了。为了使内存请求合并，必须同时满足线程块大小和矩阵宽度，它们

![](img/3bb2d26f75394d1c5a3c31f11b290faf_486_0.png)

| 情况 | L1 缓存中的数据 | L2 缓存或全局内存中的数据 |
|---|---|---|
| (a) | 1 个 128 字节，地址 128 | 4 个 32 字节，地址 128、160、192 和 224 |
| (b) | 2 个 128 字节，地址 128 和 256 | 5 个 32 字节，地址 128、160、192、224 和 256 |
| (c) | 1 个 128 字节，地址 128 | 4 个 32 字节，地址 128、160、192 和 224 |

**图 6.17** 针对计算能力 3.x 及更高设备，根据缓存驻留情况，不同全局内存访问模式的服务示例。假设每个线程都在尝试访问一个 4 字节数据项。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_486_1.png)

**图 6.18** 由清单 6.27 中“对齐”数据结构的分配产生的内存布局。

必须是 warp 大小的倍数。为确保第二个要求，可以使用 cudaMallocPitch() 函数：

```
cudaError_t cudaMallocPitch(
    void **devPtr,    // Address of allocated memory (OUT)
    size_t *pitch,    // Actual size of row in bytes (OUT)
    size_t width,     // Requested table width in bytes (IN)
    size_t height);   // Requested table height in rows (IN)
```

pitch 参数在成功分配时返回，可用于计算单个矩阵元素的偏移量。例如，如果在主机上执行以下代码段：

```
int *d_mat, pitch;
cudaMallocPitch((void **)&d_mat, &pitch, 200, 100);
```

那么分配的设备内存总量将为 pitch * 100 字节。尝试访问 d_p 元素的内核应接收额外的 pitch 值参数，并使用以下两种替代方案之一计算矩阵元素 (i, j) 的地址：

```
// (a) Start by getting how many elements are in one row
// Assuming int is the type of each element:
pitch /= sizeof(int); // works only if there is no remainder
...
int *p = d_mat + (i * pitch + j);
// (b) Or without a division that changes the value of pitch by
// casting to a type char:
int *p = (int *)((char *)d_mat + (j*pitch + i*sizeof(int)));
```

然而，就数据结构的合并访问而言，事情还没有结束。定义结构数组（AoS）并将其作为参数传递给内核并没有问题，直到需要访问其成员时。对齐和填充可能没问题，但当将以下内核应用于清单 6.27 中定义的 point 结构数组时：

```
// Euclidean distance calculation
__global__ void distance( point *data, float *dist, int N)
{
    int myId = blockIdx.x * blockDim.x + threadIdx.x; // assuming a 1-D grid of blocks
    if (myId >= N) return;
    dist[myId] = sqrt( data[myId].x * data[myId].x + data[myId].y * data[myId].y );
}
```

那么在访问 data[myId].x 时，warp 的线程将触发 16 次连续的全局内存操作（假设 warpSize 为 32），因为只有两个结构能放入 32 字节块中。y 部分的公式也是如此。

