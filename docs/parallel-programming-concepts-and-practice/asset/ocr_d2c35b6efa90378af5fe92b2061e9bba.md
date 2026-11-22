```
48 | const value.t s_value = Sub[base+col-1];
49 | const value.t residue = q.value - s.value;
50 | 
51 | penalty[target.row*lane+col] = residue + residue
52 | + min(diag,
53 | min(abve, left));
54 | }
55 | }
56 | 
57 | const index.t last_row = num_features & 1;
58 | Dist[thid] = penalty[last.row*lane*num_features];
59 | }
60 | }
```

# Listing 7.27: Naive DTW kernel utilizing shared memory.

The corresponding kernel call specifies the size of the reserved shared memory in bytes with a third parameter in triple angle brackets:

```cpp
uint64_t threads = 32;
uint64_t sh_mem = 2*(num_features+1)*threads+sizeof(float);
DTW_shared_kernel<<uint64_t, float>>
<<<SDIV(num_entries, threads), threads, sh_mem>>>
(Data, Data, Dist, num_entries, num_features);
```

This kernel terminates after approximately 630 ms when executed on a Pascal-based Titan X resulting in a speedup of roughly four over the local memory implementation. Unfortunately, the use of shared memory imposes a major limitation. We cannot use this approach when processing significantly longer time series. The size of sh_mem is 2 · (n + 1) · blockDim.x · sizeof(float) = 2 · (128 + 1) · 32 · 4 ≈ 32.25 KB in our example, i.e., it fits within the 48 KB limitation of allowed shared memory per block, however, for n = 192 we exceed this value.

To overcome this limitation, a distinct parallelization technique can be employed – the so-called waveform relaxation scheme. The naive approach either using global, local, or shared memory employs a coarse-grained parallelization scheme processing one DTW score per thread. By contrast, waveform relaxation is based on a fine-grained parallelization strategy where one CUDA thread block computes one DTW score. As a consequence, we have significantly more shared memory left per block allowing for the computation of longer time series. Moreover, we can utilize more than one warp within a thread block. A disadvantage is that we can neither control nor deduce the execution order of threads within a block in order to respect cell dependencies in the graph structure. Wavefront relaxation reorders the cell updates in such a manner that all threads simultaneously work on independent entries of the score matrix. A close look at Fig. 7.15 reveals that we can concurrently relax all nodes which are located in the same minor diagonal (lower left to upper right) of the penalty matrix without breaking dependencies. The 2 · n - 1 minor diagonals can be updated one by another since an entry only depends on three entries stored in the two previous diagonal lanes. Fig. 7.18 visualizes the described access scheme. Unfortunately, the memory and compute footprint of wavefront relaxation is slightly higher than the traditional approach. We have to store three lanes of length (n + 1) instead of two and moreover the number of (2 · n + 1) · (n + 1) = 2 · n^2 + 3 · n + 1 relaxed cells is almost two times higher than the naive scheme which updates only (n + 1)^2 = n^2 + 2 · n + 1 cells. Nevertheless, we will observe that the described strategy is highly competitive to the naive approach.