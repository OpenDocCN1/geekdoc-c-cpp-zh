right-hand side where we read global memory using global identifiers. Afterwards, we have to ensure that all threads in a block have finished loading with a call to __syncthreads() in Line 60. In our case we have spawned a 2D block of shape 8 x 8, i.e., both warps (2 x 32 threads) are potentially executed in parallel and thus have to be explicitly synchronized. This is crucial to prevent that one warp proceeds in its execution while the other is still loading data. Thread blocks consisting of only one warp are always synchronized rendering a call to __syncthreads() redundant. Note that this barrier only affects the threads within a thread block. Device-wide barriers across all threads of the GPU have to be enforced by terminating the whole kernel or using atomic based synchronization schemes (see Section 8.1).

```
```
// fill shared memory with tiles where thid.y
// enumerates image identifiers (entries) and
// thid.x denotes feature coordinates (pixels).
// cache.x corresponds to x and cache.y to y
// where (x,y) is the pixel coordinate in the
// covariance matrix.
cache.x[thid.y][thid.x] = valid_row_valid_col.x ? DataRowNum.features.col.x : 0;
cache.y[thid.y][thid.x] = valid_row_valid_col.y ? DataRowNum.features.col.y : 0;
// this is needed to ensure that all threads
// have finished writing to shared memory
__syncthreads();
```
```

Listing 17.6: Global to shared memory copies in the CUDA kernel performing efficient covariance matrix computation.

At this point we have stored both tiles in shared memory. The partial scalar products are now computed using a simple loop over the pixel dimension (see Line 66). Again, we can exploit symmetry and abandon entries above the diagonal in Lines 63 and 75. This affects only tiles on the diagonal of the covariance matrix (see gray crosses in Fig. 7.9). The second call to __syncthreads() in Line 71 enforces a block-wide barrier to prevent premature execution of the next iteration. Finally, the normalized result is written to the covariance matrix in Line 76 for both entries below and their symmetric counterpart above the diagonal.

```
```
// optional early exit
if (x >> y) {
  // here we actually evaluate the scalar product
  for (index_t k = 0; k < chunk_size; k++) {
    accum += cache.y[k][thid.x] * cache.x[k][thid.x];
    cache.x[k][thid.x];
  }
  // this is needed to ensure that shared memory can
  // safely be overwritten again in the next iteration
  __syncthreads();
} // end for-loop over chunk entries
// Since Cov[x,y] = Cov[y,x] we only compute one entry
```
```