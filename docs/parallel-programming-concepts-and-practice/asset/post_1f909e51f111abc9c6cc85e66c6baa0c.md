
```cpp
void DTW_wavefront_kernel(
    value_t * Query, // pointer to the query
    value_t * Subject, // pointer to the database
    value_t * Dist, // pointer to the distance
    index_t num_entries, // number of time series (m)
    index_t num_features) // number of time ticks (n)
{
    // compute block and local thread identifier
    const index_t blid = blockIdx.x;
    const index_t thid = threadIdx.x;

    // calculate lane length and time series offset
    const index_t lane = num_features;
    const index_t base = blid * num_features;

    // define score matrix in shared memory
    extern __shared__ value_t cache[];
    value_t * penalty = cache;

    // initialization score matrix with infinity
    for (index_t l = thid; l < lane; l += blockDim.x) {
        penalty[0 * lane + l] = INFINITY;
        penalty[1 * lane + l] = INFINITY;
        penalty[2 * lane + l] = INFINITY;
    }

    // upper left corner set to zero
    penalty[0 * lane + 0] = 0;

    // force all threads within a block to synchronize
    __syncthreads();
}
```

Listing 7.28: Initialization of the wavefront DTW kernel utilizing shared memory.

At this point, we can start relaxing the score matrix. The 2*(n + 1) – 1 diagonal lanes are enumerated with the index k. Next, the cyclic lane indices have to be computed: the current lane k%3 is denoted as target_row, the row before (k – 1)%3 as source_row, and the row before that row (k – 2)%3 as before_row. The use of the ternary conditional statement ( ? )( : ) is advisable since it reduces the number of modulo operations and can be easily optimized by the compiler. The number of expensive modulo operations could be reduced further by moving the initialization of target_row outside of the outer loop. The inner loop in Line 47 enumerates the cells with the index l using a block-cyclic distribution of length blockDim.x. The loop body consists of four steps. First, we compute the traditional indices (j, j') in Lines 50–51 in order to access the time series entries in a later stage. Second, we determine if the index combination (k, l) corresponds to a valid position (j, j') in the score matrix (see Line 54). Third, the residual value for the index combination (j, j') is determined if the cell is located inside the score matrix. In the opposite case it is set to infinity. Fourth, cells within a diagonal are updated concurrently using the access pattern shown in Fig. 7.18. The block-wide barrier in Line 73 ensures that all cells within a lane have been updated before proceeding with the next diagonal. Finally, we write down the result stored in the lower right cell of the score matrix (see Line 77).

```cpp
// relax diagonals
for (index_t k = 2; k < 2 * lane - 1; k++) {
  // compute cyclic lane indices
  const index_t target_row = k % 3;
  const index_t before_row = target_row == 2 ? 0 :
                             target_row + 1;
  const index_t source_row = before_row == 2 ? 0 :
                             before_row + 1;

  // each thread updates one cell
  for (index_t l = thid; l < lane; l += blockDim.x) {
    // compute traditional indices (j, j') from (k, l)
    const index_t j = k - l;
    const index_t jp = l;

    // determine if indices are outside of score matrix
    const bool outside = k < l || j == 0 || j >= lane;

    // compute the residue Q(.,l-1) - S'((i,l)) - j'(-1)
    const value_t residue = outside ? INFINITY :
                            Query[j - 1] - Subject[base + j - 1];

    // concurrently relax the cell
    const index_t bfr_off = before_row * lane;
    const index_t src_off = source_row * lane;
    const index_t trg_off = target_row * lane;

    penalty[trg_off + l] = outside ? INFINITY :
                           residue + min(penalty[bfr_off + l - 1],
                                         min(penalty[src_off + l - 1],
                                               penalty[src_off + l]));
  }

  // force all threads within a block to synchronize
  __syncthreads();
}

const index_t last_diag = (2 * num_features) % 3;
dist[blid] = penalty[last_diag * lane + num_features - 1];
}
```

Listing 7.29: Main computation in the wavefront DTW kernel utilizing shared memory.

The kernel call has to be modified to spawn one thread block for each database entry. Furthermore, we have to adjust the shared memory size.

```cpp
uint64_t threads = 32;
uint64_t sh_mem = 3 * (num_features + 1) * sizeof(float);
DTW_wavefront_kernel<<<num_entries, threads, sh_mem>>>
    (Data, Data, Dist, num_entries, num_features);
```

The execution time of 940 ms is higher than the 630 ms for the naive kernel due to the increased number of relaxed cells. However, the kernel can now process time series up to a length of n = 4095 in comparison to the naive kernel which is limited to a maximum length of n = 191.

## CONCURRENT SCHEDULING AND BANK CONFLICTS

Before we proceed with further optimization of the wavefront kernel let us briefly analyze the measured execution times. The wavefront kernel is only 1.5 times slower than the naive kernel employing shared memory despite fact it updates the double amount of cells. Usually, it is hard to pinpoint one explicit reason which causes deviations in estimated runtime since modern GPUs are complex dynamic systems which cannot be described by simple performance models. However, we can make educated guesses based on frequent observations.

As an example, we know that the block scheduler may assign several thread blocks onto the same SM if it provides sufficient resources for execution. The naive kernel needs roughly 33 KB of shared memory to store two lanes of length 129 for each of the 32 processed time series. Thus an SM with less than 66 KB of shared memory cannot simultaneously process two blocks. The Pascal generation features only 64 KB of shared memory per SM in contrast to some Maxwell GPUs (e.g. GM200) providing up to 96 KB. As a consequence, we may encounter a performance loss of roughly two if exceeding half the size of physically provided memory. This theoretical model can be validated as follows. Starting from a kernel that uses no shared memory at all we define an array of shared memory within the kernel via extern __shared__ dummy[]. Now we can measure the execution time of the kernel for different shared memory sizes. The performance of the kernel will monotonically decrease if we increase the amount of scratchpad memory. The wavefront kernel occupies less than 2 KB of shared memory allowing for the concurrent execution of up to 24 blocks on the same SM. Due to this increased level of parallelism we expect a decrease in runtime.

Proper memory access patterns are another aspect of shared memory performance. Since the release of the Fermi generation, scratchpad is organized in 32 memory banks which are assigned to its entries in a block-cyclic fashion, i.e., reads and writes to a four-byte word stored at position k are handled by the memory bank k%32. Thus memory accesses are serialized if two or more threads within a warp access the same bank resulting in performance degradation. An exception is the case where all threads in a warp address the same shared memory address, which is handled efficiently via a broadcast. As an example, consider the case where we process eight-byte words stored in shared memory (such as int64_t or double) using a memory bank width of four. Thread 0 loads the lower four bytes from memory bank zero and the upper portion from memory bank one. Analogously, Thread 1 loads from memory bank two and three and so forth. In the same warp, Thread 16 also uses the memory banks zero and one resulting in a so-called bank conflict. Fortunately, starting from the Kepler generation we can reconfigure the width of the memory banks to be either four or eight via cudaDeviceSetSharedMemConfig() on the whole device or on a per-kernel basis via cudaFuncSetSharedMemConfig() using the arguments

- cudaSharedMemBankSizeDefault (use the device default)
- cudaSharedMemBankSizeFourByte (4 B)
- cudaSharedMemBankSizeEightByte (8 B)
