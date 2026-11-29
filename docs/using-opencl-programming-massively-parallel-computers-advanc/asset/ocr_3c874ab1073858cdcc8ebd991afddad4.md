![](bbox=[0.26, 0.08, 0.73, 0.28])

Figure 1.10: The task parallel approach for OpenMP.

In the tiling technique applied to the matrix/matrix product operation, matrices are partitioned into tiles small enough so that the data for dot products can be placed in local (in the NVIDIA terminology, shared) memories. This way, slow access to global memory is avoided and smaller, but faster, local memories are used.

The tiling technique is one of the most effective ways for enhancing performance of heterogeneous computing. In the matrix/matrix multiplication problem, the NVIDIA GPU Tesla C1060 processor was used as a massively parallel acceleration device.

In general: the most important heterogeneous computing strategy for achieving efficient applications is optimizing memory use. This includes avoiding CPU-GPU data transfers and using fast local memory. Finally, a serious limitation of many current (2011) generation GPUs has to be mentioned. Some of them are not capable of running in parallel multiple kernels. They run only one kernel at a time in data parallel fashion. This eliminates the possibility of a task parallel program structure requiring multiple kernels. Using such GPUs, the only possibility of running multiple kernels would be to have multiple devices, each one executing a single kernel, but the host would be a single processor. The context for managing two OpenCL devices is shown in Fig. 2.3 in section 2.1.

# 1.3. History and Goals of OpenCL

# 1.3.1. Origins of Using GPU in General Purpose Computing

Initially, massively parallel processors called GPUs (Graphics Processor Units) were built for applications in graphics and gaming.

Soon the scientific and engineering communities realized that data parallel computation is so common in the majority of scientific/engineering numerical algorithms that GPUs can also be used for compute intensive parts of large numerical algorithms solving scientific and engineering problems. This idea contributed to creating a new computing discipline under the name General Purpose GPU or GPGPU. Several nu-