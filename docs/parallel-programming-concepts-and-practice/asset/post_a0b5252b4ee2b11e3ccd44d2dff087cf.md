
| | 0 | 1 | 2 | ... | c-1 |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 2 | ... | c-1 |
| 0 | 1 | 2 | ... | c-1 |
| 0 | 1 | 2 | ... | c-1 |
| ... | ... | ... | ... | ... |
| 0 | 1 | 2 | ... | c-1 |

| | 0 | 0 | 0 | ... | 0 |
|---|---|---|---|---|---|
| 0 | 0 | 0 | ... | 0 |
| 1 | 1 | 1 | ... | 1 |
| 2 | 2 | 2 | ... | 2 |
| ... | ... | ... | ... | ... |
| c-1 | c-1 | c-1 | ... | c-1 |

FIGURE 7.17
Memory layouts of the score matrices for the naive chunk based approach using the auxiliary array Cache residing in global memory (left) and the interleaved variant employed by local memory (right). The latter guarantees coalesced access during relaxation of the c = 2 · (n + 1) cells (two lanes). The gray shaded cells are simultaneously accessed by all threads of a warp.

```
auto iota = [&] (const index_t&, index_t)
    {return index.num_entries*thid;};

if (thid < num_entries) {
    // set penalty to Cache without offset
    value_t * penalty = Cache;

    // fill in initialization and relaxation from
    // DTW_naive_kernel (Lines 22-57) and substitute
    // penalty(i) with penalty(iota(i))

    }
}
}
```

Listing 7.26: Naive DTW kernel utilizing interleaved global memory.

This kernel performs at the same speed as the static kernel which employs local memory. Concluding, our take-home message is that local memory coincides for long arrays with device memory using interleaved addressing. Hence, it has the same high latency and low memory bandwidth as global memory. (See Fig. 7.17)

## WAVEFRONT RELAXATION IN SHARED MEMORY

Shared memory can be employed to drastically speed up the computation of memory-bound algorithms as we have already seen in Section 7.7.7. Shared memory is block-local memory in contrast to local memory which is thread-local. Thus we have to slightly modify the indexing scheme since all threads within a CUDA thread block share the same memory. Listing 7.27 shows the implementation of the corresponding kernel. The allocation of the memory in Line 17 differs slightly from our previous approach in Section 7.7. The extern qualifier allows for the specification of the array size during kernel launch which relieves us from the burden to pass a constant integer via a template parameter. Furthermore, we adjust the offset of the score matrix penalty using the local thread identifier threadIdx.x instead of the global thread identifier tid (see Line 22).

```
template <
    typename index_t,
    typename value_t> __global__
void DTW_shared_kernel(
    value_t * Query,    // pointer to the query
    value_t * Database, // pointer to the database
    value_t * Dist,     // pointer to the distance
    index_t num_entries, // number of time series (n)
    index_t num_features, // number of time ticks (n)
) {
    // compute global thread identifier, lane length and offset
    const index_t tid = blockIdx.x*blockDim.x+threadIdx.x;
    const index_t lane = num_features+1;
    const index_t base = tid*num_features;
    // define array in shared memory with externally defined size
    extern __shared__ value_t cache[];
    if (tid < num_entries) {
        // set penalty to the correct position in memory
        value_t * penalty = cache + threadIdx.x*(2*lane);
        // init penalty matrix
        penalty[0] = 0;
        for (index_t index = 0; index < lane; index++)
            penalty[index+1] = INFINITY;
        // relax graph in topologically sorted order
        for (index_t row = 1; row < lane; row++) {
            const value_t q_value = Query[row-1];
            const index_t target_row = row & 1;
            const index_t source_row = target_row;
            if (row == 2)
                penalty[target_row*lane] = INFINITY;
            for (index_t col = 1; col < lane; col++) {
                const index_t src_off = source_row*lane;
                const index_t trg_off = target_row*lane;
                const value_t diag = penalty[src_off+col-1];
                const value_t above = penalty[src_off+col-0];
                const value_t left = penalty[trg_off+col-1];
                const value_t s_value = Sub[base+col-1];
                const value_t residue = q_value - s_value;
                penalty[target_row*lane+col] = residue + min(diag,
                    min(above, left));
            }
        }
        const index_t last_row = num_features & 1;
        Dist[tid] = penalty[last_row*lane*num_features];
    }
}
```

Listing 7.27: Naive DTW kernel utilizing shared memory.

The corresponding kernel call specifies the size of the reserved shared memory in bytes with a third parameter in triple angle brackets:

```cpp
uint64_t threads = 32;
uint64_t sh_mem = 2*(num_features+1)*threads+sizeof(float);
DTW_shared_kernel<uint64_t, float><<<SDIV(num_entries, threads), threads, sh_mem>>>
(Data, Data, Dist, num_entries, num_features);
```

This kernel terminates after approximately 630 ms when executed on a Pascal-based Titan X resulting in a speedup of roughly four over the local memory implementation. Unfortunately, the use of shared memory imposes a major limitation. We cannot use this approach when processing significantly longer time series. The size of sh_mem is 2 · (n + 1) · blockDim.x · sizeof(float) = 2 · (128 + 1) · 32 · 4 ≈ 32.25 KB in our example, i.e., it fits within the 48 KB limitation of allowed shared memory per block, however, for n = 192 we exceed this value.

To overcome this limitation, a distinct parallelization technique can be employed – the so-called waveform relaxation scheme. The naive approach either using global, local, or shared memory employs a coarse-grained parallelization scheme processing one DTW score per thread. By contrast, waveform relaxation is based on a fine-grained parallelization strategy where one CUDA thread block computes one DTW score. As a consequence, we have significantly more shared memory left per block allowing for the computation of longer time series. Moreover, we can utilize more than one warp within a thread block. A disadvantage is that we can neither control nor deduce the execution order of threads within a block in order to respect cell dependencies in the graph structure. Wavefront relaxation reorders the cell updates in such a manner that all threads simultaneously work on independent entries of the score matrix. A close look at Fig. 7.15 reveals that we can concurrently relax all nodes which are located in the same minor diagonal (lower left to upper right) of the penalty matrix without breaking dependencies. The 2 · n - 1 minor diagonals can be updated one by another since an entry only depends on three entries stored in the two previous diagonal lanes. Fig. 7.18 visualizes the described access scheme. Unfortunately, the memory and compute footprint of wavefront relaxation is slightly higher than the traditional approach. We have to store three lanes of length (n + 1) instead of two and moreover the number of (2 · n + 1) · (n + 1) = 2 · n^2 + 3 · n + 1 relaxed cells is almost two times higher than the naive scheme which updates only (n + 1)^2 = n^2 + 2 · n + 1 cells. Nevertheless, we will observe that the described strategy is highly competitive to the naive approach.

![](img/060e94bd0995d0022741c9074160fafb_276_0.png)

FIGURE 7.18 An example for wavefront relaxation of a (n + 1) x (n + 1) = 4 x 4 score matrix. Cells on minor diagonals (lower left to upper right) can be updated concurrently without violating dependencies in the graph structure. To achieve that, the traditional index scheme enumerating rows and columns (j, j') has to be rewritten to address the 2 * n + 1 minor diagonals by the index k. The n entries in each minor diagonal are processed by distinct threads q. The described scheme can be realized in linear memory by accessing three consecutive minor diagonals in cyclic order.

Let us start coding. Listing 7.28 shows the kernel signature and the initialization phase of the DTW algorithm. First, we define the block identifier blid which enumerates the subject sequences (one DTW score per block) and the local thread identifier tid which is used to address the cells on a diagonal in Lines 12-13. Second, the constant lane is defined for convenient indexing and the offset base is adjusted to use the block identifier instead of the global thread identifier (see Lines 16-17). Third, we reserve three lanes of shared memory using the extern and __shared__ keywords (see Line 20). The size of shared memory will be later specified as kernel launch parameter. Subsequently, the lanes are initialized with infinity except for the first entry (upper left cell) which is set to zero (see Lines 20-31). Finally, we synchronize all threads within a thread block using a block-wide barrier in Line 34. This step is crucial since we want to ensure that all threads have finished initialization before proceeding with the relaxation of the score matrix. Note that the call to __syncthreads() is redundant when utilizing 32 or less threads since all threads within a warp are always synchronized up to CUDA 8. Starting from CUDA 9 and its novel cooperative group paradigm, this is not guaranteed anymore. As a consequence, we strongly advise to always synchronize threads explicitly in future code!

```
template <
typename Index_t,
typename value_t> __global__
```
