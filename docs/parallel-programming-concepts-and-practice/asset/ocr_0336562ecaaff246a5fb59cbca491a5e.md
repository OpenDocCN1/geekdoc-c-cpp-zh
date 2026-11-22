![](bbox=[0.32, 0.11, 0.65, 0.24])

**FIGURE 7.1** Schematic overview of the processors (CPU and GPU) and memory components for host and device. Memory transfers are executed over the PCIe v3 bus providing up to 16 GB/s bandwidth. Conceptually, the host and the device can be treated as independent compute platforms which communicate over an interconnection network.

of a Thrust device vector in a host-sided for-loop results in the excessive spamming of tiny memory transfers. A similar though less harsh statement can be made about NVIDIA's unified memory layer that treats the address spaces of the RAM and VRAM as one. Consequently, we will pursue the traditional distinction between both memory spaces. This transparent approach will help you to pinpoint performance bottlenecks of your applications without having to guess the internal details of unified memory addressing.

# VIDEO MEMORY AND PEAK BANDWIDTH

Conceptually, the graphics card can be treated as an independent compute platform with its own compute unit and memory. In contrast to the memory attached to a typical mainboard (at the time of writing, DDR4 DRAM) the video memory of a graphics cards is significantly faster. As an example, the Pascal-based Titan X features 12 GB of GDDR5X DRAM modules providing up to 480 GB/s bandwidth compared to the memory bandwidth of current Xeon workstations of less than 100 GB/s. Accelerator cards from the professional Tesla series such as the Tesla P100 or Tesla V100 feature even faster HBM2 stacked memory with up to 720 GB/s or 900 GB/s bandwidth, respectively.

Despite the fact that we can access the global memory with almost one TB/s, we still have to care about the underlying memory hierarchy. As an example, assume you want to increment single-precision floating point (FP32) values residing in VRAM (global memory). First, each of the 32-bit values is loaded into a register. Second, the register is incremented by one which accounts for a single floating point operation (Flop). Finally, the incremented value is written back to global memory. Fig. 7.2 visualizes the described scheme. This corresponds to a compute-to-global-memory-access (CGMA) ratio of 1 Flop/8 B (four bytes for reading and four bytes for writing after incrementation) resulting in an overall compute performance of 125 GFlop/s for a memory bandwidth of 1 TB/s. This is merely 1% of the 11 TFlop/s FP32 peak performance of a Tesla P100 card. Therefore proper memory access patterns and the efficient use of fast caches will be one of our main concerns.

# ORGANIZATION OF COMPUTATIONAL RESOURCES

The enormous compute capability of modern GPUs can be explained by the sheer number of processing units which usually exceeds a few thousand cores. In contrast to multi-core CPUs with a few tens