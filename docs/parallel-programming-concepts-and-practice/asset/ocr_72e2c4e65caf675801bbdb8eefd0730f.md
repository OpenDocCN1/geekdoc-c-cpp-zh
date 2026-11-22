+   4. Let uint32.t * Data be an array of length n = 2^40 storing numbers from the set S = {0, ..., 9} and uint32.t * Counts be an array of length m = 10 storing the number of occurrences for each element in S.

+   (i) Increment a histogram kernel where each thread reads an entry from Data and atomically increments the corresponding slot in Counts.

+   (ii) Improve that kernel by computing local histograms per CUDA thread block in shared memory and subsequently merging the partial histograms using atomic operations.

+   (iii) Provide a register-only variant where each thread independently increments m = 10 registers. Subsequently the counts stored in registers have to be accumulated using warp intrinsics. Finally, the block-local histograms are written atomically to Counts.

Measure the execution times. Which approach performs best?

+   5. Revisit the shared memory-based kernel for the efficient computation of the covariance matrix in Listing 7.13

```
$$C_{j,j'} = \frac{1}{m} \sum_{i=0}^{m-1} \vec{v}_j^{(i)} \cdot \vec{v}_{j'}^{(i)} \text{ for all } j, j' \in \{0, \dots, n-1\}$$
```

Obviously, the sum can be calculated incrementally over the index i since addition is associative. Thus, one could determine C on half of the indices and later add the contributions of the other half.

+   (i) Implement a multi-GPU variant that computes partial covariance matrices on distinct devices and subsequently merges the partial results.

+   (ii) The same approach is applicable to CUDA streams. Make it so.

+   (iii) Provide a streamed multi-GPU variant in order to max out the compute capability of your GPUs.

+   (iv) Write a heterogeneous implementation that additionally harnesses the cores of your CPU to further improve performance.

# REFERENCES

+   [1] NVIDIA Corporation. Optimized filtering with warp-aggregated atomics. https://devblogs.nvidia.com/parallelforall/cuda-pro-tip-optimized-filtering-warp-aggregated-atomics/. 2014 (visited on 01/20/2017).
+   [2] Duanne Merril. NVIDIA Corporation. CUDA unbound. https://github.com/NVlabs/cub. 2017 (visited on 01/20/2017).
+   [3] NVIDIA Corporation. cuBLAS Library. http://developer.nvidia.com/cublas. 2017 (visited on 01/20/2017).
+   [4] NVIDIA Corporation. CUDA programming guide version 8.0. http://docs.nvidia.com/cuda/cuda-c-programming-guide/. 2016 (visited on 09/25/2016).
+   [5] NVIDIA Corporation. cuDNN library. https://developer.nvidia.com/cudnn. 2017 (visited on 01/20/2017).
+   [6] NVIDIA Corporation. cuFFT library. https://developer.nvidia.com/cufft. 2017 (visited on 01/20/2017).
+   [7] NVIDIA Corporation. cuRAND library. https://developer.nvidia.com/curand. 2017 (visited on 01/20/2017).
+   [8] NVIDIA Corporation. cuSOLVER library. https://developer.nvidia.com/cusolver. 2017 (visited on 01/20/2017).
+   [9] NVIDIA Corporation. Faster parallel reductions on Kepler (blog). https://devblogs.nvidia.com/parallelforall/faster-parallel-reductions-kepler/. 2016 (visited on 09/25/2016).
+   [10] NVIDIA Corporation. Thrust parallel algorithms and data structures library. http://developer.nvidia.com/thrust (visited on 01/12/2015).
+   [11] Juan Gomez-Luna, et al. In-place data sliding algorithms for many-core architectures. In: Parallel Processing (ICPP), 2015 44th International Conference on. 2015, pp. 210–219.