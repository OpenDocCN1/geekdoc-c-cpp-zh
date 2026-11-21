
![](img/3bb2d26f75394d1c5a3c31f11b290faf_597_0.png)

**FIGURE 6.43** Average AES encryption times on a Ryzen 3900X and an RTX 2060 Super. Bars are colored according to the data block size per grid (1 MiB, 16 MiB, or 32MiB) and the number of streams used (1 or 2).

![](img/3bb2d26f75394d1c5a3c31f11b290faf_597_1.png)

**FIGURE 6.44** Speedup of the AES GPU-based encryption compared to the CPU-based one.

The average encryption-only execution times (averaged over 100 runs) are shown in Fig. 6.43. The software setup included GCC 7.4, CUDA 10.2, and OpenMPI 4.0.2. Optimization was turned on using the “-O2” switch.

As the times are difficult to quantify in relative terms, Fig. 6.44 shows the corresponding speedup achieved.

The results suggest that the best configuration consists of processing the data in batches of 16 MiB or 32 MiB, based on the size of the input, and by grids of 512-thread blocks. Additionally, Figs. 6.43 and 6.44 reveal a noticeable boost in performance by the use of the dual streams. The relative reduction in execution time compared with the single-stream case ranges between 6.5% and nearly 30%.

Fig. 6.45 reveals why this gain is possible and why it is not bigger. One may be tempted to think that two streams could reduce the time in half, but this would be a naive misconception.

While the roughly 2.5x speedup offered by the CUDA solution is not negligible, one could argue that we were using only one of the available CPU cores. A multi-threaded version of the CPU version would most certainly be faster than the GPU one, without even considering using the AES-NI instruction set. The AES-NI set provides hardware support for the AES standard, speeding up the encryption/decryption process as much as sixfold [29].

However, the proper point of view is that a GPU is just another computational resource at our disposal, one that should be used in tandem and not in isolation with whatever is available in a system. In that respect, the MPI version of the AES encoder that tries to integrate all available computational resources is a step in the right direction.

The performance potential of the cluster solution was tested on the same single-machine environment used for generating the results of the GPU-only solutions (the explanation for not testing on an actual cluster is given shortly). The outcome averaged over 100 runs is shown in Fig. 6.46. As can be observed, performance is only marginally better than that of the stand-alone GPU solution, and this is only feasible if the size of the work item is relatively small to the size of the overall load to allow load balancing to take place.

A seemingly odd observation in Fig. 6.46 is that the MPI implementation is inferior to the stand-alone GPU one when identical hardware resources are involved, i.e., when only one GPU worker is used. The reason for this behavior comes down to the way MPI programs are made up: as message exchanging processes. In the MPI implementation the host-device-host overhead is augmented with the master-worker exchange costs, bogging down the execution.

Only when multiple CPU workers are involved and the grain of the work item is fine enough to allow them to get an appropriate slice of the workload does the MPI solution start to offer a small advantage. Clearly, the increased communication overhead, even for processes sharing memory (), evaporates any potential performance gains from adding more computational resources. This is the reason why in the absence of a very fast communication medium such as Infiniband, we chose not to test over a cluster.

## Exercises

- 1. An array of type float elements is to be processed in a one-element-per-thread fashion by a GPU. Suggest an execution configuration for the following scenarios:
  - a. The array is 1D and of size N. The target GPU has 8 SMs, each with 16 SPs.
  - b. The array is 2D and of size N x N. The target GPU has 5 SMs, each with 48 SPs.

For each of the above scenarios, calculate what is the minimum size that N should satisfy to make the GPU computation a desirable alternative to CPU computation.

- 2. A reduction is an operation frequently encountered in many algorithms: summing up the elements of an array, finding the minimum, maximum, etc. One possible solution to a CUDA kernel that calculates the sum of an array would be:

```
__global__ void sum(float *in, float *out)
{
    __shared__ float localStore[]; // to speed up data access
    int globalId = threadIdx.x + blockIdx.x * blockDim.x;
    int localID = threadIdx.x;
    localStore[localID] = in[globalID]; // copy to shared memory
    for (int i = 1; i < blockDim.x; i *= 2)
    {
        if (localID % (2 * i) == 0)
            localStore[localID] += localStore[localID + i];
        __syncthreads();
    }
    if (localID == 0)
        out[blockIdx.x] = localStore[0];
}
```

The above needs to be called multiple times, each time reducing the size of the data by the number of threads in a block. Data at each kernel launch should be multiples of the block size.

Analyze the above code in relation to the following criteria and how they reflect on the execution speed: thread divergence, memory coalescing, and use of SMs within a warp. Suggest modifications that would improve performance.

- 3. The reduction operation discussed in the previous exercise is a special case of the “scan” or prefix-sum operation that can be applied to the elements of a vector or list. In general, the operator applied can be any of summation, minimum, maximum, etc. Implement a CUDA kernel capable of performing a prefix-sum operation. The “Prefix-Sums and Their Applications” paper by Guy Blelloch, available at http://www.cs.cmu.edu/~guyb/papers/Ble93.pdf, is a wonderful resource for learning more on the topic.

- 4. Create CUDA implementations of the `gsl_stats_mean()` and `gsl_stats_variance()` functions offered by the GNU Scientific Library that produce the mean and variance statistics of an array of type double data. Their signatures are:

```
double gsl_stats_mean(const double DATA[], // Pointer to input data
    size_t STRIDE, // Step used to read the input. Normally this should be set to 1.
    size_t N); // Size of DATA array
double gsl_stats_variance(const double DATA[], // Same as above
    size_t STRIDE,
    size_t N);
```

Assuming that the STRIDE is 1, create a memory access pattern that utilizes coalescing. Suggest ways to deal with the problem if the STRIDE is not 1.

- 5. Design and implement a CUDA program for calculating the histogram of a 24-bit color image. In this case, three separate histograms will be produced, one for each color component of the image.

- 6. Create a variation of the program in Listing 6.28 to discover and plot the memory copy speed for host-to-device and device-to-host operations and for all the available types of host memory allocations: pageable, pinned, and mapped. In order to test the last type of allocation, you will have to call a kernel that will try to access the memory, triggering the transfer. Compare your results with the ones returned by the $CUDA/samples/1_Utilities/bandwidthTest sample program.

- 7. The Mandelbrot set calculators of Section 6.15.1 is limited to a maximum of 1024 iterations per pixel. However, the beauty of the Mandelbrot set is revealed for thousands or millions of iterations. Modify one or more of the solutions of Section 6.15.1 so that up to 2^16 - 1 iterations can be performed for each pixel. Profile your program and analyze its performance. What is the grid/block arrangement that yields the best performance?

- 8. Examine the following modifications for improving the stand-alone CUDA AES implementations of Section 6.15.2:
  - a. Move the tables from constant to shared memory: The constant memory cache is faster than global memory, but it is still slower than shared memory. Will the speed improvement offset the need to copy the tables to constant memory for every block of threads?
  - b. Process multiple 16-byte blocks per thread: Turning rijndaelGPUEncrypt() into a __device__ function and introducing another __global__ function as a front-end to it, to be called by rijndaelEncryptFE(), should require the smallest possible effort.

Modify the source code of the Version #2 program in order to introduce your chosen changes and measure the performance improvement obtained. Which change offers the biggest - if any - performance improvement?

- 9. The MPI cluster AES implementations of Section 6.15.2 do not provide overlapping communication and computation. This issue could be addressed if a new “work item” was downloaded by the worker nodes while the GPU was processing an already downloaded part. Modify the MPI solution to provide this functionality. Do you expect any problems with the load balancing of the modified solution?

- 10. Modify the MPI cluster AES implementations of Section 6.15.2 so that only two types of messages are needed for data exchange, instead of the current three. How can this be combined with the modification of the previous exercise?

- 11. The whole point of the multicore “adventure” is to accelerate our programs. This should be our sole focus, beyond any mis- or preconceptions. The evaluation of the different AES parallel implementations conducted in Section 6.15.2.4 considered only the encryption process, disregarding any I/O costs incurred. Perform your own experiment where the overall execution time is considered and not just the encryption time. Make sure that the file cache provided by the operating system is not utilized by:
  - either calling the following from the command-line (root permissions are required):

```
$ sync ; echo 3 > /proc/sys/vm/drop_caches
```
