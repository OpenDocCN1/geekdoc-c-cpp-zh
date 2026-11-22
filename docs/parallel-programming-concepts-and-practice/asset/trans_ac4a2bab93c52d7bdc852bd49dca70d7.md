
## 展望

在本小节中，我们了解到数据布局及相关变换对于发挥 SIMD 处理的威力至关重要。进一步的示例包括栅格代码 [6] 和分子动力学模拟 [9]。我们还将一维 Jacobi 栅格的数据布局变换作为第 3.3 节的一个练习予以包含。

为了实现更高的性能，向量内建函数可以与多线程代码混合使用。我们将在第 6.5 节学习如何将 AVX 与 OpenMP 结合，以实现高效的 softmax 回归分类器。

除了使用内建函数之外，更多高级语言结构在 SIMD 编程中变得越来越流行。一个示例是 OpenMP 的 SIMD pragma，我们将在第 6.7 节了解它。此外，在第 8.1 节中学习的 CUDA 中的 warp 内建函数也基于 SIMD 概念。

## 3.3 附加练习

### 1. 卷积性能。

考虑一个主频为 2.5 GHz 的单核 CPU，每个时钟周期可执行八次单精度浮点运算。该 CPU 连接到一个峰值内存传输速率为 25.6 GB/s 的 DRAM 模块。它拥有一个大小为 256 KB、运行速度与寄存器相同的缓存。我们希望计算存储在主内存中的大小为 n x n 的二维图像 I 与大小为 (2k + 1) x (2k + 1) 的掩码 M 的卷积；即，我们希望计算一个大小为 n x n 的图像 C，使得

$C[x][y] = \sum_{i=-k}^k \sum_{j=-k}^k I[x+i][y+j] \times M[k-i][k-j] \text{ for all } 0 \le x, y \le n - 1.$

在上述方程中，如果 x + i < 0 或 x + i >= n 或 y + j < 0 或 y + j >= n，则设置 I[x + i][y + j] = 0。

- (i) 建立该系统计算大小为 256 x 256 的实值图像 I 与大小为 1 x 1 的掩码 M 的卷积时可实现性能的上界。

- (ii) 对于大小为 5 x 5 的掩码 M 执行相同操作。

- (iii) 如果 I 大得多于缓存，什么缓存策略比较好？

### 2. 缓存行与向量化。

考虑一个缓存行长度为 L = sizeof(float)*16 的 CPU，以及两个大小为 float^{N x N} 的方阵 A 和 B，每个矩阵的长度均为 N = 1024。在以下内容中，我们希望通过对所有 i, j ∈ {0, ..., N - 1} 的条目 C_ij = A_ij + B_ij 进行按索引处理来计算 C = A + B。

- (i) 计算函数 row_wise_add 中的总缓存未命中数：

```c
// row-major-order addition
void row_wise_add(float * A, float * B,
                  float * C, size_t N) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            C[i*N+j] = A[i*N+j] + B[i*N+j];
}
```

- (ii) 对函数 col_wise_add 做同样的操作，并将结果与 (i) 进行比较。你认为哪个函数运行更快，为什么？

```c
// col-major-order addition
void col_wise_add(float * A, float * B,
                 float * C, size_t N) {
    for (int j = 0; j < N; j++)
        for (int i = 0; i < N; i++)
            C[i+N*j] = A[i+N*j] + B[i+N*j];
}
```

- (iii) 使用内建函数 _mm256_load_ps，您可以一次从对齐数组中加载八个 float 值并将其存储在局部变量 __m256 tmp 中。等效函数 _mm256_store_ps 用于将 tmp 写回原始数组。找出两个 __m256 类型变量相加的适当命令。之后，实现 row_wise_add 的 AVX 向量化变体。

- (iv) 比较 (i)-(iii) 中获得的运行时间。它们是否符合您的预期？

### 3. 分块矩阵乘法。

我们再次考虑矩阵乘法 A = B = C，使用的矩阵维度分别为 m x l、l x n 和 m x n。我们在本章中了解到，直接实现由于缓存未命中而性能不佳：

```c
void mat_mult_naive(float * A, float * B, float * C,
                    size_t m, size_t l, size_t n) {
    for (uint64_t i = 0; i < m; i++)
        for (uint64_t j = 0; j < n; j++) {
            float accum = 0;
            for (uint64_t k = 0; k < l; k++)
                accum += A[i*l+k] * B[k*n+j];
            C[i*n+j] = accum;
        }
}
```

减少缓存未命中的一种方法是将矩阵 A 和 B 分割为小的矩形块。两个此类块的乘法可以在缓存中执行，从而利用数据复用和空间局部性。将 mat_mult_naive 函数修改为分块矩阵乘法的缓存友好型实现。

### 4. 伪共享、加速比与效率。

再次考虑两个方阵 C = A + B 的加法。我们希望并行利用 P 个处理器。了解第 4.1 节中介绍的 C++ 线程模型的基础知识。

- (i) false_sharing.cpp 中的函数 false_sharing_add 生成 P 个线程，并为每个线程调用方法 add_interleaved 来计算总和。详细解释为什么会发生伪共享。相关摘录如下：

```cpp
// adds entries (threadID, threadID+P, ...)
void add_interleaved(float * A, float * B, float * C,
                     size_t N, size_t P, size_t ID) {
    for (int i = 0; i < N; i++)
        for (int j = ID; j < N; j += P)
            C[i*N+j] = A[i*N+j] + B[i*N+j];
}
```

```cpp
// spawns P threads and calls add_interleaved
// for each threadID
```

```cpp
void false_sharing_add(float * A, float * B, float * C,
                       size_t N, size_t P) {
    std::thread threads[P];
    for (int i = 0; i < P; i++)
        threads[i] = std::thread(add_interleaved,
                                 A, B, C, N, P, i);
    for (int i = 0; i < P; i++)
        threads[i].join();
}
```

- (ii) 编写一个新函数 coalesced_mem_add，仅使用合并内存访问，以大小为 N/p 的批次计算和 C = A + B。

- (iii) 测量 p ∈ {1, ..., P} 的不同值下的执行时间。计算随使用处理器数量 p 变化的加速比和效率。如果将 + 假设为单次浮点运算，您能获得多少 GFlop/s？讨论结果。

- (iv) 此任务为可选：使用向量化来改进获得的运行时间。

### 5. 用于最大值归约的循环展开。

以下（顺序）函数计算给定浮点数数组的最大值：

```cpp
float plain_max(float * data,
                uint64_t length) {
    float max = -INFINITY;
    for (uint64_t i = 0; i < length; i++)
        max = std::max(max, data[i]);
    return max;
}
```

函数 plain_max_unroll_2 和 plain_max_unroll_4 执行相同的计算，但分别将循环展开 2 倍和 4 倍：

```cpp
float plain_max_unroll_2(float * data,
                         uint64_t length) {
    float max_0 = -INFINITY;
    float max_1 = -INFINITY;

    for (uint64_t i = 0; i < length; i += 2) {
        max_0 = std::max(max_0, data[i+0]);
        max_1 = std::max(max_1, data[i+1]);
    }

    return std::max(max_0, max_1);
}

float plain_max_unroll_4(float * data,
    uint64_t length) {
    float max_0 = -INFINITY;
    float max_1 = -INFINITY;
    float max_2 = -INFINITY;
    float max_3 = -INFINITY;

    for (uint64_t i = 0; i < length; i += 4) {
        max_0 = std::max(max_0, data[i+0]);
        max_1 = std::max(max_1, data[i+1]);
        max_2 = std::max(max_2, data[i+2]);
        max_3 = std::max(max_3, data[i+3]);
    }

    return std::max(max_0, std::max(max_1, std::max(max_2, max_3)));
}
```

在 Intel i7-6800K CPU 上使用大小为 2^28 的向量执行这些函数会产生以下运行时间：

```
# elapsed time (plain_max): 0.230299s
# elapsed time (plain_max_unroll_2): 0.116835s
# elapsed time (plain_max_unroll_4): 0.0856038s
```

解释为什么展开后的函数快得多。

### 6. SIMD 中的横向求和。

我们在清单 3.2 中的转置矩阵乘法实现包含函数调用 hsum_avx(x)，用于对存储在 256 位寄存器 x 中的所有八个向量元素求和。请使用（AVX 和 SSE 的组合）内建函数提供 hsum_avx(x) 的实现。

### 7. 内建函数命名规范。

内建函数的命名（例如 _mm256_set_pd 或 _mm512_sll_epi32）起初可能有点令人困惑。请以一种方式描述内建函数的命名规范，使得仅通过查看其名称就能轻松（大约）判断该内建函数的作用。

### 8. 向量化的一维 Jacobi 栅格。

Jacobi 迭代是一种具有多种应用的重要方法。简单的一维 Jacobi 3 点栅格可以通过以下代码片段实现：
