

或者，使用一些常用的常量和变量：

```
dim3 grid(size_x/TILE_DIM, size_y/TILE_DIM);
dim3 block(TILE_DIM, BLOCK_ROWS);
```

内核运行的配置可以通过添加两个额外参数（共享内存大小和流执行编号）来扩展，但这里不予解释。建议阅读材料见 [4] 和 [30]。下面展示了一个使用 1024 字节共享内存（在 CUDA 术语中称为共享内存；在 OpenCL 中称为本地内存）的内核启动示例：

```
dim3 gridsize( n/TILE, 1, 1);
dim3 blocksize( TILE, 1, 1);
saxpy <<< gridsize, blocksize, 1024 >>>(. . .);
```

使用这种调用方法，会分配额外的共享内存，并可作为与每个块关联的独立内存来访问。线程可以使用这块内存相互通信。

相似的架构和不同的名称可能导致混淆。OpenCL 和 CUDA 的术语对比收录在表 A.3 [4] 中。

## 表 A.3：CUDA 和 OpenCL 术语对比。

| CUDA 名称 | OpenCL 名称 |
| :--- | :--- |
| 全局内存 | 全局内存 |
| 常量内存 | 常量内存 |
| 共享内存 | 本地内存 |
| 本地内存 | 私有内存 |
| 内核 | 内核 |
| 主机程序 | 主机程序 |
| 网格 | NDRange（索引空间） |
| 块 | 工作组 |
| 线程 | 工作项 |

CUDA 内核必须正确定义。首先，它不能返回任何类型，因此是 **void** 函数。参数列表只能包含按值传递的数据或指向 GPU 分配内存的指针。内核函数只能调用使用 `__device__` 前缀定义的函数。它不能进行递归或远程函数调用。这使得调试稍微困难一些，因为无法调用标准 C 库中的任何函数。

网格和块的形状对后续计算有显著影响。它们不仅决定了要解决的任务形状，还可能需要额外的计算。例如，如果有一个大向量需要计算且必须以单行方式处理，那么在一个块内可能运行的线程数量将不够。使用多个块将需要特殊的寻址指令，如下一部分的完整示例内核所示。

在清单 A.1 所示的示例中，内核函数很简单（另请参阅清单 A.2 的版本，其中添加了范围控制）：

| 变量 | 描述 |
| :--- | :--- |
| threadIdx | 块内三维线程索引。 |
| blockDim | 块的三维大小 |
| blockIdx | 网格内三维块索引 |
| gridDim | 网格的三维大小 |

```
__global__ void saxpy(float *dev, float *a, float *devx, float *devy){
int i = threadIdx.x;
dev[i] = a * devx[i] + devy[i];
}
```

最显著的 C 扩展是前面在本节中提到的 __global__。另一个是 threadIdx 变量，在此作用域中是预定义的。它包含每个特定线程的索引编号。在向量大小为 8 的情况下，第一个线程 ID 编号为 0，最后一个编号为 7。线程索引可以使用 dim3 类型进行，因此整个索引是三维的，字段为 {x,y,z}。这些字段中的每一个都表示块中一个维度的线程索引。用于计算的块的最大尺寸存储在 blockDim 中（也是 dim3 类型）。

除了 threadIdx 变量外，还有其他一些预定义变量，它们存在于内核函数的作用域中。它们收录在表 A.4 中。尽管网格由三维变量描述，但设备限制导致网格的大小最多为二维。最后一个字段 z 的值仅为 1。

数据索引计算很简单，如清单 A.1 第 20 行所示。每个向量元素在其自己的线程中处理，线程索引编号与相应的向量元素索引相同。对于更大的问题，这不够。不同块内的线程也必须使用其他预定义变量，因为 threadIdx 的编号对每个块都相同且始终从 0 开始。因此，正确的数据索引是根据通用公式计算的：

dataindex = threadIdx + blockIdx * blockDim (A.1)

在一维数据沿 x 轴布置的情况下（这通常是默认值），应使用 x 字段，公式变为：threadIdx.x + blockIdx.x * blockDim.x。这在将长向量拆分为多个块后，为每个元素提供了精确的索引编号。对于其他运行时配置，应使用其他公式；请参见第 A.2.2 节。

用于 SAXPY 计算的内核函数有一个严重缺陷。它过于简单，无法在无错误的情况下运行。这里的简单性是一件坏事，因为没有对数据限制进行控制。在某些情况下，此函数可能会使用过大的索引值写入超出允许范围的数据。因此，有效函数必须检查索引值是否不超过由 n 存储和传入的允许范围：

```
// cuda kernel with index limited to n
__global__ void saxpy(float *z, float a, float *x, float *y, int n) {
    int i = threadIdx.x;
    if(i < n) // check for allowed index range
        z[i] = a * x[i] + y[i];
}
```

### 清单 A.2：带范围检查的修复版 SAXPY 内核

清单 A.2 所示内核中添加的限制检查非常重要，因为如果没有此检查，该内核可能会导致非常难以查找甚至随机运行时错误的数据错误。对于更复杂的情况，可以从定义在其他地方的专用设备函数启动测试。

## A.2.2. 块和线程索引公式

根据网格和块的不同形状，有许多公式用于计算数据的真实唯一索引。

有一组有限的一维或二维网格与一维、二维或三维线程块的组合。在下面的公式中，引入了其他变量。Bindex 是唯一块索引，Tindex 是真实唯一数据索引。这两个变量与整数兼容。此外，1D、2D 或 3D 符号表示空间形状（1D - 向量，2D - 矩阵，3D - 立方体矩阵）。如果给定的值为 1，则表示使用精确的 1 元素数组。假设在 1D 形状的情况下使用 x 轴。因此，公式如下：

- 1. 网格中只有一个块，且只有一个线程（1:1）。这是最简单的可能情况，完全没有并行性。

```
Bindex = 1;
Tindex = 1;
```

- 2. 网格中只有一个块，线程组织为一维数组（1:1D）。此情况仅在线程数量不超过 GPU 限制时有效。

```
Bindex = 1;
Tindex = threadIdx.x;
```

- 3. 网格中只有一个块，二维线程数组（1:2D）。GPU 限制导致线程被限制在面积不超过最大可能线程数的矩形内。对于方形块，此数为 sqrt(GPU 限制)，通常为 (int)sqrt(512) 或 (int)sqrt(1024)，分别给出 22 和 32 等较小的数字。

```
Bindex = 1;
Tindex = blockDim.x * threadIdx.y + threadIdx.x;
```

- 4. 网格中只有一个块，三维线程集合（1:3D）。此情况更受限于单个块中可能运行的线程总数（对于立方体形状，Tesla C1060 为 8，Tesla C2070 为 10）。

```
Bindex = 1;
Index = blockDim.x * blockDim.y * threadIdx.z + blockDim.x * threadIdx.y + threadIdx.x;
```

- 5. 一维块数组，每个块一个线程（1D:1）。此配置通常允许运行多达 65535 个线程，因此是可处理的最大数据大小。

```
Bindex = blockIdx.x;
Index = Bindex;
```

- 6. 一维块数组，一维线程数组（1D:1D）。此设置非常常用。它能够处理 65535 个块 x 512（或 1024）个线程，即 33553920（或 67107840）个简单数据元素。

```
Bindex = blockIdx.x;
Index = Bindex * blockDim.x + threadIdx.x;
```

- 7. 一维块数组，二维线程数组（1D:2D）。

```
Bindex = blockIdx.x;
Index = Bindex * threadIdx.y + threadIdx.x;
```

- 8. 一维块数组，三维线程数组（1D:3D）。

```
Bindex = blockIdx.x;
Index = blockIdx.x * blockDim.x * blockDim.y * blockDim.z + threadIdx.z * blockDim.y * blockDim.x + threadIdx.y * blockDim.x + threadIdx.x;
```

- 9. 二维块数组，每个块一个线程（2D:1）。

```
Bindex = gridDim.x * blockIdx.y + blockIdx.x;
Index = Bindex;
```

- 10. 二维块数组，一维线程数组（2D:1D）。

```
Bindex = blockIdx.y * gridDim.x + blockIdx.x;
Index = Bindex * blockDim.x + threadIdx.x;
```

