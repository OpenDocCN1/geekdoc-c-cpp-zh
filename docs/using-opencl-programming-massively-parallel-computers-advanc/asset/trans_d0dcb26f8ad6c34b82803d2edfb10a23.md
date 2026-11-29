

```
cl_program program;
cl_kernel kernel;

program = clCreateProgramWithSource(context,
    1, (const char **)(&kernelSource),
    NULL, &ret);
if (ret != CL_SUCCESS) {
    printf("Error loading source!\n"); exit(-1);
}

ret = clBuildProgram(program, 0, NULL, NULL, NULL, NULL);
if (ret != CL_SUCCESS) {
    printf("Error: Failed to build program executable\n");
}

kernel = clCreateKernel(program, "saxpy", &ret);
if (ret != CL_SUCCESS) {
    printf("Error creating kernel!\n"); exit(-1);
}
```

清单 2.118：构建 OpenCL 程序。

```
// set parameters for kernel
ret = clSetKernelArg(kernel, 0, sizeof(cl_mem), &d_dev);
ret = clSetKernelArg(kernel, 1, sizeof(cl_float), &a);
ret = clSetKernelArg(kernel, 2, sizeof(cl_mem), &d_dev);
ret = clSetKernelArg(kernel, 3, sizeof(cl_mem), &d_dev);
ret = clSetKernelArg(kernel, 4, sizeof(int), &n);

// here we get the sizes of work groups and other such stuff
size_t global_work_size[1] = { 0 };
global_work_size[0] = n;

ret = clEnqueueNDRangeKernel(queue,
    kernel, 1, NULL,
    global_work_size, NULL, 0, NULL, NULL);
clFinish(queue);
```

清单 2.119：SAXPY 内核执行。

```
ret = clEnqueueReadBuffer(queue,
z_dev, CL_TRUE, 0,
n * sizeof(cl_float), z, 0, NULL, NULL);
clReleaseMemObject(x_dev);
clReleaseMemObject(y_dev);
clReleaseMemObject(z_dev);
clReleaseKernel(kernel);
clReleaseProgram(program);
```

清单 2.120：收集结果和清理。

## 2.15.6. 收集结果

最后一步是收集结果并释放任何已使用的资源。考虑清单 2.120 中可见的代码。函数 clEnqueueReadBuffer 命令 OpenCL 将缓冲区读取命令添加到队列中。该函数等待队列执行完成，因为参数 blocking_read 设置为 CL_TRUE。请注意，直到此函数调用之前，都不知道哪些命令已完成。函数 clFinish 可用于执行同步，但出于性能原因，建议尽可能少地进行同步。

清单 2.120 中可见代码的第 4–6 行中的函数使用 clReleaseMemObject 函数释放内存对象。接下来，使用 clReleaseKernel 函数释放内核。最后一步是使用 clReleaseProgram 函数释放程序。之后，结果存储在内存缓冲区 z 中。

请注意，此示例过于简单，无法显示与顺序代码相比的任何加速。这是因为将数据传输到 OpenCL 设备所需的时间比在 CPU 上进行计算更长。如果此程序只是某个更大应用程序的一部分，其中几乎所有数据都存储在计算设备上并在其上进行处理，那么加速将是显著的。

SAXPY 函数在 1.6 节讨论的 CGM 示例中使用，性能问题在 3.3 节中讨论。检查内核如何访问内存很重要。有时仅重写函数是不够的。这最常见于在 GPU 上执行的情况，其中内存访问取决于方法，可能比主机 CPU 快多倍或慢多倍。请注意，此处为 C 编程语言介绍的方法对于 C++ 版本也正确。性能考虑集中在本书第 3 章中。

整个并行程序可在随书附带的 CD-ROM 上找到。

## 2.16. 矩阵乘以向量示例

此处介绍的示例执行矩阵 × 向量运算。这是工程师和科学家面临的许多计算问题解决方案中存在的基本代数运算之一。假设向量 $b$ 和方阵 $A$。它们在方程 2.2 和 2.3 中定义。

3 这在任何多线程环境中都有效。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_153_0.png)

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_153_1.png)

结果向量在方程 2.4 中定义。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_153_2.png)

结果向量的每个元素按方程 2.5 所示的方式计算。

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_153_3.png)

### 2.16.1. 计算矩阵 × 向量的程序

计算此方程的顺序算法可以按清单 2.121 所示的方式实现。请注意，矩阵按行存储在一个连续的内存区域中，因此索引为 $(i, j)$ 的矩阵元素在内存中的索引为 $i \cdot n + j$。

此代码可以通过剥离最外层 **for** 循环轻松翻译为内核。每个工作项旨在计算一个结果向量元素。

示例主机代码是本部分中介绍的示例的混合体，因此无需在此显示完整代码。整个实验可在附带磁盘上找到。最重要的部分是内核。为了展示使用不同内存池对性能的影响，有两个内核。使用全局内存的内核可见于清单 2.122，而尽可能使用常量内存池的内核可见于清单 2.123。

一种简单的方法是删除最外层循环并改用 **get_global_id**。这是最直接的实现，可以

```
void referenceMatrixVector(size_t n, cl_float *A, cl_float *b, cl_float *c) {
size_t i, j;
for (i = 0; i < n; i++) { // wiersze macierzy
c[i] = 0;
for (j = 0; j < n; j++) {
c[i] += A[i * n + j] * b[j];
}
}
}
```

清单 2.121：计算矩阵 × 向量乘积的顺序算法

```
kernel void matrix_vector_mul_a(global float *A, global float *b,
global float *c) {
int j, i, n;
n = get_global_size(0);
i = get_global_id(0);
c[i] = 0;
for (j = 0; j < n; j++) {
c[i] += A[i * n + j] * b[j];
}
}
```

清单 2.122：使用全局内存执行矩阵向量乘法的简单内核版本

```
kernel void matrix_vector_mul_c(constant float *A, constant float *b,
global float *c) {
int j;
const int n = get_global_size(0);
const int i = get_global_id(0);
float t = 0;
for (j = 0; j < n; j++) {
t += A[i * n + j] * b[j];
}
c[i] = t;
}
```

清单 2.123：用于矩阵向量乘法输入参数的常量内存池内核代码

几乎可以立即创建。它不利用 OpenCL 中可用的任何其他功能，因此也是最慢的解决方案。

清单 2.123 中的优化在于常量内存应提供缓存功能。存储输入矩阵和向量的内核参数是常量的；这允许 OpenCL 实现正确处理从这些内存区域读取。全局内存池用作结果向量。另一个优化可见于 **for** 循环内的第 9 行。以前（参见清单 2.122）它将中间结果保存在全局结果向量中；现在它使用临时私有变量 t，仅在内核的最后一次将其复制到结果中。

### 2.16.2. 性能

考虑矩阵 × 向量乘积操作 c = Ab，其中 A 是大小为 n 的方阵。此操作的顺序执行时间与 n 的平方成正比。我们需要计算 c 的 n 个元素，每个元素都是 A 的一行与向量 b 的点积。在异构计算中，c 的元素并行计算。如果在增大矩阵 A 大小 n 的同时增加计算活跃核心的数量，每个核心将负责计算 c 的一个元素。这意味着并行计算时间将是线性的，与点积的计算复杂度（即 n）成正比。在这种情况下，大规模并行不仅减少了计算时间，还改善了顺序计算复杂度。对于需要解决包含多个矩阵 × 向量运算的大型问题（例如第 1 章讨论的 CGM）的用户来说，这是极好的消息。在上述场景中，问题大小（工作量）和机器大小都会扩展。

### 2.16.3. 实验

分析矩阵 × 向量算法时，可以注意到数据复制可能成为整个方法的瓶颈。矩阵×向量顺序算法在 O(n^2) 时间内计算，而使用 OpenCL 的并行算法在 O(n) 时间内计算，但必须通过非常慢的 PCI-Express 总线输入数据。此外，由于方阵，数据大小为 O(n^2)，因此情况如下：

对于顺序算法：数据传输时间为 0，因为数据在本地可用。计算时间为 O(n^2)。对于在离散 GPU 上运行的并行 OpenCL 算法：数据传输时间为 O(n^2)，因为矩阵，执行时间为 O(n)。

因此，两种算法都将以 O(n^2) 执行，仅有一些乘法常数的差异。这似乎是一个很大的缺点，但即使在这样不幸的场景中，OpenCL 设备上的计算也可以比顺序代码快得多。请注意，数据传输问题不影响将数据和结果存储在 OpenCL 设备上并相对较少读取结果的应用程序。

该实验旨在将不同类型的设备与顺序代码进行比较。它还应证明本节中提出的假设。示例应用程序已在以下设备上执行：

- CPU – AMD Phenom II 3.1GHz
- GPU – Tesla C2070 处理器
- 顺序 CPU – 在 Phenom 上作为参考运行

