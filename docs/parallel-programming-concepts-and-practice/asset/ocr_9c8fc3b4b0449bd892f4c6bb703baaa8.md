This 4% improvement in runtime is rather marginal for n = 128. However, for higher values of n we gain reasonable improvements as shown in [1]. Moreover, this optimization is basically free since it depends only on minor modifications of the source code: technically one does not even need to remove the pointer to Subject since it is defined anyway.

An even more powerful caching strategy can be pursued if we employ so-called constant memory. CUDA-enabled GPUs provide the possibility to store up to 48 KB of heavily cached read-only storage in global memory. Because of its small size we may only store a limited amount of information which can be accessed during the execution of a kernel across the whole device. Typical use cases include the distribution of runtime constants which specify the characteristics of an algorithm such as exponents of the Lp-norm or gap penalties in elastic matching algorithms. Actually, CUDA uses constant memory to broadcast the kernel arguments to all thread blocks. In our experiments, we will cache the query of length n = 128 since it is frequently accessed by each of the thread blocks.

Similarly to texture memory, constant memory has to be declared globally at compile time and can be altered at runtime. In our example, we declare the memory directly after the include section of our program:

```
__constant__ float cQuery[12*1024];
```

Unfortunately, we have to know the size at compile time and thus we decide to take the maximum value. If we are sure that we do not want to process longer queries, we could have hard-coded the size to n = 128. Subsequently we have to copy the query which here corresponds to the first time series in the subject database from the device array float * Data to cQuery in the main function:

```
cudaMemcpyToSymbol(cQuery, Data, sizeof(value_t)*num_features);
```

The final modification in the original wavefront kernel is straightforward: we simply substitute the access to Query[j - 1] with cQuery[j - 1]. Note that similarly to texture memory we do not have to pass cQuery as kernel argument since it is visible across the whole device

```
template <
    typename index_t,
    typename value_t,> __global__
void DTWwavefront_const_kernel(
    value_t * Subject,        // pointer to the subject
    value_t * Query,          // pointer to the distance
    index_t num_entries,      // number of time series (n)
    index_t num_features) {   // number of time ticks (n)
    // basically the wavefront kernel with the exception
    // that we substitute the expression in Line 58
    // Query[j]-1 with cQuery[j]-1
}
```

Listing 7.31: Wavefront DTW kernel utilizing constant memory.

The kernel call is identical to the non-optimized wavefront kernel except the missing argument Query. The corresponding runtime of the kernel is only 510 ms in contrast to the 940 ms of the non-optimized variant resulting in almost double the performance with only minor modifications of the source code.