+   - OpenMP: The Open Multi-Processing standard was originally developed for shared-memory parallel CPU programming. Since the OpenMP 4.0 specification published in 2013, it can also target GPUs. OpenMP is covered in Chapter 8.
+   - OpenACC: An open specification for an API that allows the use of compiler directives (e.g., #pragma acc, in a similar fashion to OpenMP) to automatically map computations to GPUs or multicore chips, according to a programmer’s hints.
+   - Thrust: A C++ template library that accelerates GPU software development by utilizing a set of container classes and a set of algorithms to automatically map computations to GPU threads. Thrust used to rely solely on a CUDA back-end, but since version 1.6 it can target multiple device back-ends, including CPUs. Thrust has been incorporated in the CUDA SDK distribution since CUDA 4.1. It is covered in detail in Chapter 10.
+   - ArrayFire: A comprehensive GPU function library that covers mathematics, signal and image processing, statistics, and other scientific domains. ArrayFire functions operate on arrays of data, in a similar fashion to Thrust. ArrayFire relies on a CUDA back-end also. A “for” construct is provided that allows the parallel execution of a loop’s iterations on the GPU.

In the following sections we explore CUDA. The Thrust platform which contributes in a big way towards the elimination of much of the logistical overhead (i.e., memory allocation and transfers) involved in GPU programming is covered in Chapter 10. Appendix E addresses issues related to CUDA installation.

# ## 6.2 CUDA's programming model: threads, blocks, and grids

The CUDA programming model follows the Globally Sequential Locally Parallel pattern (see section 2.4). As GPUs are essentially co-processors that can be used to accelerate parts of a program, a CUDA program executes as shown in Fig. 6.2.

In order to properly utilize a GPU, the program must be decomposed into a large number of threads that can run concurrently. GPU schedulers can execute these with minimum switching overhead and under a variety of configurations based on the available device capabilities. However, there are two challenges that need to be overcome:

+   - (i) How do we spawn the hundreds or thousands of threads required? CUDA’s answer to this is to spawn all the threads as a group, running the same function with a set of parameters that apply to all.
+   - (ii) How do we initialize the individual threads so that each one does a different part of the work?