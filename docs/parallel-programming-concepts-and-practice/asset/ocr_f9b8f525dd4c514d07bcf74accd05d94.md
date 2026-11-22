The new parameter unsigned int mask encodes the participating threads within a warp in binary representation (0xFFFFFFFF for all threads). This allows for the utilization of arbitrary subsets of a warp in contrast to CUDA 8 which is limited to width consecutive threads where width ∈ {1, 2, 4, 8, 16, 32}. The following wrapper is compatible to both CUDA 8 and CUDA 9:

```
template <typename T>
__my_warp_shfl_down(T var, unsigned int delta) {
    #if defined(CUDART_VERSION) && CUDART_VERSION >= 9000
    return __shfl_down_sync(0xFFFFFFFF, var, delta, 32);
    #else
    return __shfl_down(var, delta, 32);
    #endif
}
```

Another shuffle intrinsic can be used to read the value of a certain thread srcLane:

```
template <typename T>
__my_warp_shfl(T var, int srcLane) {
    #if defined(CUDART_VERSION) && CUDART_VERSION >= 9000
    return __shfl_sync(0xFFFFFFFF, var, srcLane, 32);
    #else
    return __shfl(var, srcLane, 32);
    #endif
}
```

Assume we have already provided a device-sided pointer to the data matrix Data which is filled with instances of the CBF data set of length n = 32 using generate_cbf() as shown in the main function of Listing 7.22. Then we can compute the sum for the mean μ<sup>(i)</sup> as follows:

```
template <
typename index_t,
typename value_t> __global__
void znorm_kernel(
    value_t * Subject, // pointer to the subject
    index_t num_entries, // number of time series (n)
    index_t num_features) { // number of time ticks (n)
    // get thread and block identifiers
    const index_t bid = blockIdx.x;
    const index_t tid = threadIdx.x;
    const index_t base = bid*num_features;
    // 1. coalesced load of entries
    value_t v = Subject[base+tid];
    value_t x = v; // copy for later usage
    // 2a. perform a warp reduction (sum stored in thread zero)
    for (index_t offset = num_features/2; offset > 0; offset /= 2)
        x = __my_warp_shfl_down(x, offset);
    // 2b. perform the first broadcast
    value.t mu = my.warp_shfl(x, 0)/num_features;
```

Listing 8.1: Initialization in Z-Normalization kernel.