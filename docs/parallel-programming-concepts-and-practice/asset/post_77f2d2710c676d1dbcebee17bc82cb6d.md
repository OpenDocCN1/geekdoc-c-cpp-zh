
![](img/060e94bd0995d0022741c9074160fafb_290_0.png)

FIGURE 8.1
An example of parallel reduction within a warp of size 8. In each of the log2(8) = 3 iterations k we combine two values with a stride of 8/2^(k+1). The final result is stored in the register of thread zero.

- 1. Each thread j within a warp loads its corresponding value $S_j^{(i)}$ into a register.
- 2. We perform an all-reduce on the registers to compute the average $\mu^{(i)}$.
- 3. Another all-reduction is performed in registers in order to calculate $\sigma^{(i)}$.
- 4. Finally, we normalize each entry in registers and write them back to global memory.

Steps 2 and 3 are accomplished using so-called warp intrinsics which allow for the efficient sharing of registers within a warp. Initially, we will implement the all-reduce primitive with a traditional scheme for parallel reduction and subsequently broadcast the result to all threads within a warp as shown in Fig. 8.1. Later we will use another approach which directly accumulates the result in all threads.

Up to CUDA 8 the strided access can be realized with a shuffle-down instruction __shfl_down() which was introduced by the Kepler generation. This CUDA 8 intrinsic operation takes three arguments: the first one corresponds to the used register, the second one denotes the stride, and the third one specifies the warp size up to a length of 32 (optional).

```
// CUDA 8 shuffle down
T __shfl_down(T var, unsigned int delta, int width=32)
```

Note that starting from CUDA 9 the intrinsic command __shfl_down() is deprecated and replaced by __shfl_down_sync() since threads in a warp are not implicitly synchronized anymore.

```
// CUDA 9 shuffle down
T __shfl_down_sync(unsigned int mask, // <- the mask is new
T var, unsigned int delta, int width=32)
```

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
    value_t mu = my_warp_shfl(x, 0)/num_features;
```

Listing 8.1: Initialization in Z-Normalization kernel.

The for-loop performs the parallel reduction by fetching the entries from above using my_warp_shfl_down(). In a second phase we broadcast the final sum back to the upper entries via my_warp_shfl() which reads the register of Thread 0. Now we can proceed with the computation of the variance. Here, we employ the same approach with the exception that we compute the sum of squared residues. Finally, we perform the normalization and write the result back to global memory.

```
// define the square residues
value_t y = (v-mu)*(v-mu);
// 3a. perform a warp reduction (sum stored in thread zero)
for (index_t offset = num_features/2; offset > 0; offset /= 2)
    y = my_warp_shfl_down(y, offset);
// 3b. perform the second broadcast
value_t var = my_warp_shfl(y, 0)/(num_features-1);
// 4. write result back
Subject[base+tid] = (v-mu)*cuda_rsqrt(var);
}
```

Listing 8.2: Main computation in the Z-Normalization kernel.

The call to cuda_rsqrt is mapped to either the single-precision or double-precision variant of rsqrt – an efficient instruction for the reverse square root. In general, you can define overloaded functions to allow for the mixing of C++ templates with C-signatures of some CUDA calls.

```
// __forceinline __device__
double cuda_rsqrt(const double& value) {
    return rsqrt(value);
}
// __forceinline __device__
float cuda_rsqrt(const float& value) {
    return rsqrtf(value);
}
```

Listing 8.3: Mapping C-style functions to templated C++.

Note that we can completely get rid of the broadcast phases 2b and 3b by using the CUDA 8/9 instruction __shfl_xor()/__shfl_xor_sync() instead of calling the aforementioned __shfl_down()/__shfl_down_sync() instructions as shown in [9]. Further optimization techniques can be applied when processing longer time series. An obvious approach is the stacking of several reduction per warp operating on distinct registers. Basically, we have pursued a similar technique by computing both the mean and variance in one warp. However, both reductions depend on each other in our experiment – the general case would interleave several independent reductions in order to benefit from instruction parallelism. Moreover, we could use several warps per block to increase the thread occupancy of the SMs. Unfortunately, we have to use shared memory in this case in order to communicate the partial results between distinct warps.

## GLOBAL PARALLEL REDUCTION

Sometimes one has to accumulate a huge array instead of independently reducing many short arrays. In this case, we can pursue a similar approach by initially computing the partial reductions in all thread blocks and afterwards merge the results. To achieve that, we have basically two options. On the one hand, one could store the partial results in an auxiliary array value_t * Aux residing in global memory and subsequently call the same kernel recursively on the auxiliary memory until we have accumulated all contributions in a single memory position. As an example, when reducing 32 blocks consisting of 32 threads, we would store the 32 partial results of the blocks in Aux and afterwards perform another parallel reduction using one thread block. On the other hand, one could concurrently write the partial contributions to a single memory location. Unfortunately, this introduces a race condition on the memory position storing the final result.

This issue can be fixed if we use atomic operations in order to guarantee correct results. The CUDA programming language provides an extensive set of atomic instructions such as AtomicAdd(), AtomicSub(), AtomicMin(), and AtomicMax() [4]. All aforementioned commands accept as first argument a pointer to global or shared memory and as second argument the corresponding value.

In the following, we will compute the sum of all entries in an array value_t * Input of size length and subsequently store the final result in value_t * Output using atomics. The workflow of the algorithm consists of three phases:

- 1. We load all entries of Input into registers.
- 2. Each block consisting of a single warp performs a warp reduction.
- 3. Finally, each warp atomically adds its partial result to Output.

The corresponding implementation is straightforward (see Listing 8.4).

```
template <
typename index_t,
typename value_t,
index_t warp_size=32> __global__
void global_reduction_kernel(
    value_t * Input, // pointer to the data
    value_t * Output, // pointer to the result
    index_t length) // number of entries
{
    // get thread and block identifiers
    const index_t thid = threadIdx.x;
    const index_t bid = blockIdx.x;
    const index_t base = blockDim.x;
    // store entries in registers
    value_t x = 0;
    if (base+thid < length)
        x = Input[base+thid];
    // do the Kepler shuffle
    for (index_t offset = warp_size/2; offset > 0; offset /= 2)
        x += my_warp_shfl_down(x, offset);
}
```
