violations (Line 12). Third, the j-th component of the Mean vector is written to the register value in Line 14. Fourth, we subtract the corresponding value from each vector in the loop body. Finally, the kernel is launched with the following call:

```
correction_kernel<<<SDIV(rows*cols, 32), 32>>>
(Data, Mean, imgs, rows*cols); CUERR
```

An orthogonal approach spawns one thread for each of the images and serializes the loop over the pixel indices. The corresponding source code is provided in Listing 7.10. Here, we compute again the global thread identifier and subsequently check its range. Finally, the loop is executed over pixel indices.

```
template <
typename index_t,
typename value_t> __global__
void correction_kernel_ortho(
    value_t * Data,
    const value_t * Mean,
    index_t num_entries,
    index_t num_features) {

    const auto thid = blockDim.x*blockIdx.x + threadIdx.x;

    if (thid < num_entries) {
        for (index_t feat = 0; feat < num_features; feat++)
            Data[thid*num_features+feat] -= Mean[feat];
    }

}
```

# Listing 7.10: CUDA kernel performing mean correction (image indices i).

The corresponding kernel call differs mainly in the number of spawned blocks and threads which now correspond to the number of images.

```
correction_kernel_ortho<<<SDIV(imgs, 32), 32>>>
(Data, Mean, imgs, rows*cols); CUERR
```

When executing both kernels on a Pascal based Titan X we measure roughly 60 ms for the first kernel and approximately 500 ms for the orthogonal approach. On first sight, this observation seems to be counterintuitive since the number of images exceed the number of pixels by far. Nevertheless, the second kernel cannot benefit from the increased level of parallelism due to its suboptimal memory access pattern. Let us have a look at the for-loop body of the orthogonal approach:

```
for (index_t feat = 0; feat < num_features; feat++)
Data[thid*num_features+feat] = some_value;
```

The entries of data are not accessed consecutively although the variable feat enumerates the inner loop and thus seems to address contiguous memory. Recall that 32 threads of a warp are executed simultaneously. Therefore the index thid is altered faster than the variable feat. As a result, we access 32 entries residing in the same column after each iteration of the loop. This causes excessive invalidation of cache lines. By contrast, the access pattern of the first kernel