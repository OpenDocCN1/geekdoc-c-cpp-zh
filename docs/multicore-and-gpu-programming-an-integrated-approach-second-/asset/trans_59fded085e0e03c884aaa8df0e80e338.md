

cudaFreeHost (h_data);
cudaFree (d_data);
cudaDeviceReset ();
...

清单 6.28 的程序执行一系列不同数据大小的内存拷贝操作，将数据从主机拷贝到设备。该程序需要两个命令行参数（在第 7 行和第 8 行读取），分别用于对每个数据大小的结果进行平均的迭代次数，以及从数据大小 0 迭代到 MAXDATASIZE 的步长。第 25 行和第 30 行是测量代码的关键部分，囊括了所有入队到所使用流中的命令。第 31 行等待结束事件发生，这实际上相当于特定数据大小的一组测试完成。

上述代码可以通过将 str 参数（在第 25、28 和 30 行）替换为“0”来稍作简化，从而强制使用默认流。

与同步相关的另一种机制是回调。回调是一种主机函数，在检测到事件时被调用。从表达性来看，回调是一种比事件更通用（但代价更高）的机制。作为回调调用的函数必须具有以下签名：

```
void callback(cudaStream_t stream, // Stream calling the function (← IN)
cudaError_t status, // Error condition (IN)
void *userData); // Pointer to arbitrary data (IN)
```

可以通过 cudaStreamAddCallback() 函数注册一个函数，在流中所有先前的命令完成后调用该函数：

```
cudaError_t cudaStreamAddCallback(
cudaStream_t stream, // Stream that will ← trigger
cudaStreamCallback_t callback, // the function (IN)
void *userData, // Data to be supplied to the callback (IN)
unsigned int flags); // Should be zero (← reserved
// for future use)
```

回调之后的流操作将等待回调函数返回。

下面展示了使用回调函数的清单 6.28 的变体：

清单 6.29：清单 6.28 的变体，说明回调函数的使用。

```
// File : memcpyTestCallback.cu
const int MAXDATASIZE = 1024 * 1024;
// myCallBack (cudaStream_t stream, cudaError_t status, void *userData)
{
    float *t = (float *) userData;
    clock_t x = clock();
    *t = x*1.0/CLOCKS_PER_SEC;
}
// main (int argc, char **argv)
{
    int iter = atoi (argv[1]);
    int step = atoi (argv[2]);
    cudaStream_t str;
    int *h_data, *d_data;
    int i, dataSize;
    cudaStreamCreate(&str);
    cudaMallocHost ((void **) &h_data, sizeof (int) * MAXDATASIZE);
    cudaMalloc ((void **) &d_data, sizeof (int) * MAXDATASIZE);
    for (i = 0; i < MAXDATASIZE; i++)
        h_data[i] = i;
    float t1, t2;
    cudaStreamAddCallback (str, myCallBack, (void *) &t1, 0);
    for (dataSize = 0; dataSize <= MAXDATASIZE; dataSize += step)
    {
        for (i = 0; i < iter; i++)
        {
            cudaMemcpyAsync (d_data, h_data, sizeof (int) * dataSize, cudaMemcpyHostToDevice, str);
        }
        cudaStreamAddCallback (str, myCallBack, (void *) &t2, 0);
        cudaStreamSynchronize(str);
        printf ("%9.6f\n", (int) (dataSize * sizeof (int)), (t2 - t1) / iter);
    }
    cudaStreamDestroy (str);
    cudaFreeHost (h_data);
    cudaFree (d_data);
    cudaDeviceReset ();
}
```

第 5–10 行的 myCallBack() 函数使用指向 float 的指针来返回其被调用的时间点。第 27 行和第 34 行指定了两个不同的指针作为回调参数，使我们能够在第 36 行测量并输出时间差。诚然，第 8 行使用 clock() 函数限制了结果的准确性，但应强调回调函数应避免使用 CUDA 函数。20

## 6.8 图

CUDA 图是提交工作到 GPU 的一种新方式，它通过图的形式描述需要执行的操作，包括内存传输和内核启动。图节点对应操作，边对应它们的依赖关系。使用 CUDA 图的好处在于，一旦图被定义，CUDA 就能启用一些否则无法实现的优化。CUDA 图可以最大限度地减少在 GPU 上执行一系列计算所需的设置时间，同时通过重叠非竞争或依赖操作来最大化并发性。对于重复性操作，这是一种值得考虑的优化策略。

使用 CUDA 图需要三个步骤：

- 1. **定义**：描述节点及其连接的边。
- 2. **实例化**：执行与启动图相关的设置工作。此步骤的结果是一个 *可执行图*。
- 3. **执行**：可执行图可以像任何其他常规操作一样启动到流中。

在定义阶段，可以分别（先节点后边）或共同声明节点及其依赖关系。支持的节点类型有：

- 内核，
- 主机函数调用，
- 内存拷贝，
- 内存初始化（例如，cudaMemset），
- 子图（图可以嵌套），
- 空节点（用于建立依赖关系的占位符）。

创建图有两种方式：

- **(a)** 使用图 API 或
- **(b)** 捕获流。

第一种方法是两种中最强大、最具表现力的，但也需要程序员投入大量精力。第二种方法用最少的代码提供了大部分图的优势，但由于图是隐式生成的，通常是次优的。

### 6.8.1 使用 CUDA 图 API 创建图

可以通过调用 cudaGraphCreate 函数来构造图对象：

```
cudaError_t cudaGraphCreate (
 cudaGraph_t *pGraph, // Graph object to be initialized (IN/OUT)
 flags); // Creation flags. Must be 0
```

随后可以通过一组与节点类型对应的函数（如上所述）添加节点和依赖关系。例如，添加内核节点可以通过以下方式完成：

```
// Creates a kernel node and adds it to a graph.
cudaError_t cudaGraphAddKernelNode(
 cudaGraphNode_t *pGraphNode, // Address of node object to be
 // created (IN/OUT)
 cudaGraph_t graph, // Graph object to add the node
 // to (IN)
 const cudaGraphNode_t *pDepend, // Array of pointers to other node
 // objects that correspond to
 // operations that precede this
 // node (IN)
 size_t numDependencies, // Size of pDepend array (IN)
 const cudaKernelNodeParams *params); // Pointer to a structure
 // that specifies how the launch
 // will take place (IN)
```

最后一个函数中最复杂的参数是：cudaKernelNodeParams 结构体封装了内核启动所需的所有信息，包括执行配置和参数列表：

```
struct cudaKernelNodeParams
{
 void* func; // Pointer to kernel function (IN)
 dim3 gridDim; // Grid size (IN)
 dim3 blockDim; // Block size (IN)
 unsigned int sharedMemBytes; // Dynamically allocated shared
 // memory in bytes (IN)
 void **kernelParams; // Pointer to array of pointers. (IN)
 // Each pointer points to one kernel
 // parameter (IN)
 void **extra; // Used in parameter specification.
 // Can be set to NULL (IN)
};
```

对于需要 N 个参数的内核，kernelParams 指向一个包含 N 个指针的数组。每个指针都指向一个内存位置，可以从中检索相应的内核参数。存储在那里的数据的大小和类型由 CUDA 从内核的镜像中检索。

同样，添加内存传输节点可以通过以下方式完成：

```
cudaError_t cudaGraphAddMemcpyNode(
 cudaGraphNode_t *pGraphNode,    // Address of node object to be
                                 // created (IN/OUT)
 cudaGraph_t graph,              // Graph object to add the node
                                 // to (IN)
 const cudaGraphNode_t *pDepend, // Array of pointers to other
                                 // node objects that correspond
                                 // to operations that preceded
                                 // this node (IN)
 size_t numDependencies,         // Size of pDepend array (IN)
 const cudaMemcpy3DParms *pParams, // Pointer to a structure that
                                   // specifies how the transfer will
                                   // take place (IN)
```

前四个参数的语义与 cudaGraphAddKernelNode 中的相同。最后一个参数以 cudaMemcpy3DParms 实例的指针形式，指定传输详情：

```
struct cudaMemcpy3DParms {
 cudaArray_t srcArray;    // Source address
 struct cudaPos srcPos;   // Starting position
 struct cudaPitchedPtr srcPtr; // Source address alternative
 cudaArray_t dstArray;    // Destination address
 struct cudaPos dstPos;   // Starting position in destination
 struct cudaPitchedPtr dstPtr; // Destination address alternative
 size_t width;            // Size of memory to transfer
 enum cudaMemcpyKind kind; // Direction of copy
};
```

传输源可以通过 srcArray 或 srcPtr 指定。目标也适用相同规则。鉴于 cudaArray 的用途是提供对纹理数据的访问，我们可以只使用 *Ptr 参数。

cudaMemcpy3DParms 拥有大量结构体字段，使用起来很繁琐。为了避免过度复杂化，CUDA 提供了一组 make_* 函数来创建所需的结构体实例：

```
// Returns a cudaPitchedPtr structure, initialized according to
// passed parameters
static __inline__ __host__
struct cudaPitchedPtr make_cudaPitchedPtr(
 void *ptr,               // Pointer to memory (IN)
 size_t p,                // Pitch of allocated memory in bytes (IN)
 size_t xsz,              // Logical width of allocation in elements (IN)
 size_t ysz);             // Logical height of allocation in elements (IN)
//********************************************************************************
// Returns a cudaPos instance for specifying a location offset in 1D, 2D and 3D arrays
static __inline__ __host__
struct cudaPos make_cudaPos(
 size_t x,                // Offsets in the x, y and z dimensions (IN)
 size_t y,

