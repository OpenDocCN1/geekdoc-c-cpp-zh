# OUTLOOK

In this subsection we have learned that data layout and associated transformations can be crucial to enable the power of SIMD processing. Some further examples are stencil codes [6] and molecular dynamics simulations [9]. We have also included data layout transformation for a 1D Jacobi stencil as an exercise in Section 3.3.

To achieve even higher performance vector intrinsics can be mixed with multi-threaded code. We will study how AVX can be combined with OpenMP to implement a highly efficient softmax regression classifier in Section 6.5.

Besides the usage of intrinsics, more higher-level language constructs are becoming increasingly popular for SIMD programming. One example is the SIMD pragma of OpenMP which we will learn about in Section 6.7. Furthermore, warp intrinsics in CUDA studied in Section 8.1 are based on the SIMD concept.

# 3.3 ADDITIONAL EXERCISES

+   1. Performance of Convolution. Consider a CPU with a single core operating at 2.5 GHz that can perform eight single-precision floating-point operations per clock cycle. The CPU is connected to a DRAM module with a peak memory transfer rate of 25.6 GB/s. It has a cache of size 256 KB operating at the same speed as a register. We want to compute the convolution of a 2D image I of size n x n stored in main memory with a mask M of size (2k + 1) x (2k + 1); i.e., we want to compute an image C of size n x n with

$C[x][y] = \sum_{i=-k}^k \sum_{j=-k}^k I[x+i][y+j] \times M[k-i][k-j] \text{ for all } 0 \le x, y \le n - 1.$

In the above equation, we set I[x + i][y + j] = 0 if x + i < 0 or x + i >= n or y + j < 0 or y + j >= n.

+   (i) Establish an upper bound on the achievable performance of this system to compute a convolution of a real-valued image I of size 256 x 256 with a mask M of size 1 x 1.

+   (ii) Do the same for a mask M of size 5 x 5.

+   (iii) What would be a good caching strategy if I is many times bigger than the cache?

+   2. Cache Lines and Vectorization. Consider a CPU with a cache line of length L = sizeof(float)*16 and two square matrices A, B in float^{N x N}, each of length N = 1024. In the following we want to calculate C = A + B by the index-wise processing of the entries C_ij = A_ij + B_ij for all i, j in {0, ..., N - 1}.

+   (i) Calculate the number of total cache misses in the function row_wise_add:

```
// row-major-order addition
void row_wise_add(float * A, float * B,
                  float * C, size_t N) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            C[i*N+j] = A[i*N+j] + B[i*N+j];
}
```