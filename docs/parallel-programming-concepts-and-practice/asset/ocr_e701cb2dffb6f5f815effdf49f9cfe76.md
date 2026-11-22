```
// write down result
if (thid == 0)
    atomicAdd(Output, x);
}
```

Listing 8.4: Global reduction kernel.

This kernel has the disadvantage that we only utilize 32 threads per block and further have to spawn quite a high number of SDIV (length, 32) many blocks. A solution that works with an arbitrary number of blocks and warps per block could be implemented as follows:

+   1. We spawn a fixed number of blocks with a fixed number of warps.
+   2. All warps read their values from Input into registers. If we run out of warps, we simply read several values in a round robin fashion and add them up until we exhaust length.
+   3. Each warp performs a parallel reduction and subsequently accumulates the final result atomically in Output.

The corresponding source code is shown in Listing 8.5.

```
template <
typename index_t,
typename value_t,
index_t warp_size=32> __global__
void static_reduction_kernel(
value_t * Input, // pointer to the data
value_t * Output, // pointer to the result
index_t length) // number of entries (n)
)
// get global thread identifier

const index_t thid = blockDim.x*blockIdx.x+threadIdx.x;

// here we store the result
value_t accum = value_t(0);

// block-cyclic summation over all spawned blocks
for (index_t i = thid; i < length; i += blockDim.x*gridDim.x)
accum += Input[i];

// reduce all values within a warp
for (index_t offset = warp_size/2; offset > 0; offset /= 2)
accum += my_warp.shfl_down(accum, offset, warp_size);

// first thread of every warp writes result
if (thid % 32 == 0)
atomicAdd(Output, accum);
}
```

Listing 8.5: Global reduction kernel using more than one warp.

Note that the presented implementations have to be taken with a grain of salt. If we choose the template parameter value.t to be an integral data type such as int32_t or uint32_t, then the result stored in