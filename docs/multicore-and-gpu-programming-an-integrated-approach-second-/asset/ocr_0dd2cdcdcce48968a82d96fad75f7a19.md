![](bbox=[0.156, 0.112, 0.842, 0.405])

FIGURE 6.23 Examples of masks and corresponding lane IDs. The threads with no lane ID do not participate in a warp primitive.

lations without the use of shared memory, only through registers. This feature makes warp functions a very effective tool in the optimization process of a kernel.

In the context of the warp primitives, the threads that comprise a warp are called lanes. Each lane has a unique ID in the range [0, 31]. Most of the warp primitives receive a so-called mask parameter, which identifies which of the lanes that will participate in the corresponding operation by assigning a bit to each of the lanes. So, if we would like to have all the lanes participating, the value of the mask should be 0xFFFFFFFF or 2^32 - 1.

The influence of the mask on the lane IDs is explained with the examples in Fig. 6.23.

Warp functions are categorized as:

+   - vote functions to collectively query all lanes,
+   - shuffle functions for data exchange,
+   - match function for broadcasting and comparing a value across all selected lanes, and
+   - matrix functions that use the tensor cores introduced in Volta/Fermi to accelerate matrix operations.

As an example, let us consider the odd-counting kernel of Listing 6.16, which performs a manual reduction of the results, shown for clarity below:

```
Listing 6.32: A kernel for counting odd numbers, repeated from Listing 6.15.
// File : odd-maxActive.cu
__global__ void countOdds ( int *d, int n, int *odds )
```