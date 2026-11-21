```
31 localH[bankID + (v << 5)]++;
32 v = (temp >> 24) & 0xFF;
33 localH[bankID + (v << 5)]++;
34 }
35 // wait for all warps to complete the local calculations , before <-
36 // updating the global counts
37 __syncthreads ();
38 // use atomic operations to add the local findings to the global <-
39 // memory bins
40 for (i = lockID; i < BINS/ALL; i += blockDim.x)
41 atomicAdd (h + (i >> 5), localH[i]); // Optimized version of <-
42 atomicAdd (h + (i /warpSize), localH[i]);
}
```

A side effect of eliminating the bank conflicts is that the atomicAdd operations become redundant (see lines 27, 29, 31, and 33 above), providing an additional improvement to the overall execution speed.

A close examination of lines 25-33 in Listing 6.23 reveals that there are dependencies between successive lines, which prevents ILP. A simple solution is to rearrange the computations and introduce a few local variables.

Before we show the resulting kernel, we have to address one more issue: all NVIDIA GPU architectures since Fermi support the concurrent execution of multiple warps in an SM. This means that for these devices and for thread blocks that exceed the warpSize, the kernel in Listing 6.23 is wrong. The failure stems from the race conditions created between threads belonging to different warps, through the sharing of the 32 local histograms. An easy fix is to limit the block size if the device has such capabilities, as seen below:

# Listing 6.24: Part of the main function that launches the kernel in Listing 6.23.

```
43 // File : histogram_noConflict/histogram_V1.cu
44
45 int main (int argc, char **argv)
46 {
47 ...
48 cudaDeviceProp pr;
49 cudaGetDeviceProperties (&pr, 0); // replace 0 with <-
appropriate ID in case of a multi-GPU system
50 int SM = pr.multiProcessorCount;
51 int blockSize = 32;
52 int gridSize = min (SM, (int)ceil ((1.0 * N / blockSize));
53 ...
54 histogram_V1 <<< gridSize, blockSize, 0 >>> (d_in, N, d_hist);
55 ...
}
```

Lines 48-50 query the device capabilities so as to launch as many blocks as the number of SMs, if possible. We cannot launch more than \(\lceil \frac{N}{blockSize} \rceil\) blocks, hence the minimum expression on line 52.