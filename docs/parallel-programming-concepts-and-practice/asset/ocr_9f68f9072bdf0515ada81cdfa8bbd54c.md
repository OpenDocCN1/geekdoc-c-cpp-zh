```
// try unrolling the loop with
// # pragma unroll 32
// for some additional performance
for (index_t entry = 0; entry < num_entries; entry++)
    accu += Data[entry.num_features+thid];
// write the register once to global memory
Mean[thid] = accu/num.entries;
}
}
```

# Listing 7.8: CUDA kernel implementing the mean face computation.

The code can be compiled with the following command:

```
nvcc -O2 -std=c++11 -arch=sm_61 -o mean_computation
```

We need to set the -std=c++11 flag which activates support for the C++11 standard since our code uses the auto keyword. Moreover, -arch=sm_61 specifies the compute capability of the Pascal generation. Please refer to the CUDA programming guide [4] for an extensive overview of configurable compute capabilities. When executing the program on a Pascal-based Titan X we observe the following output of execution times:

+   TIMING: 13294.3 ms (read_data_from_disk)
+   TIMING: 170.136 ms (data_H2D)
+   TIMING: 8.82074 ms (compute_mean_kernel)
+   TIMING: 0.03174 ms (mean_D2H)
+   TIMING: 155.921 ms (write_mean_image_to_disk)

It takes roughly 13 seconds to read 1.86 GB of image data from spinning disk ( ≈ 150 MB/s). The memory transfer from host to device over the PCIe bus is accomplished in roughly 170 ms ( ≈ 11 GB/s). During the execution of the CUDA kernel we access each pixel of the dataset exactly once and apply one addition. Thus the 9 ms correspond to an effective global memory bandwidth of approximately 208 GB/s and a compute performance of about 52 GFlop/s. The time for transferring the average image ( ≈ 9.5 KB) back to the host is negligible.

Despite the impressive performance of the kernel we utilize merely half of the 480 GB/s theoretical peak bandwidth of the global memory and only 0.5% of the 11 TFlop/s peak performance. Moreover, the amount of n = 2475 spawned threads is significantly smaller than the number of 3584 available cores (see Table 7.1). A better approach would spawn tens of thousands of threads. The situation gets even worse if we include the reasonably slower memory transfers over PCIe or the time needed for reading the data from disk. As a result, the described algorithm considered as standalone application is not well suited for the GPU since the 52 GFlop/s compute performance can easily be beaten by state-of-the-art multi-core CPUs. Nevertheless, the kernel can be used as subroutine in high-level algorithms which stack several CUDA kernels. Concluding, raw compute performance is meaningless when having too few data to process.

Finally, let us make an important statement about synchronization. You may have noticed the missing cudaDeviceSynchronize() command after calling the kernel in line 46. The following memory transfer using cudaMemcpy implicitly synchronizes the device rendering an explicit synchronization