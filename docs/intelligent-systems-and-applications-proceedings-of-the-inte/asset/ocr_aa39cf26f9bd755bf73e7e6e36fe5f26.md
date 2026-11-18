configurations to generate the final code by filling the configurations to the code template.

# ## 3 Auto-tuning using Performance and Energy Model

In this section, we first give an overview of Compute Unified Device Architecture (CUDA) and the preliminaries in this paper. Then, we introduce the performance and energy model (PEM). Final, we introduce our auto-tuning framework which orchestrates the model and optimization algorithm.

# ### 3.1 Compute Unified Device Architecture

CUDA is a GPGPU programming model developed by NVIDIA [CUDA]. To transform a sequential code section which is data-parallel to CUDA code, a programmer specify a kernel as a series of instructions and a data set. Then, the kernel is executed in parallel by thread blocks, each of which consists bunch of threads. A configuration $Cfg$ is a tuple of programming parameters $(thread.x, thread.y, thread.z)$ where $thread.x, thread.y,$ and $thread.z$ are the x-dimension, y-dimension, and z-dimension of a block in terms of elements, respectively. As to $block$, they are the dimensions of a grid in terms of number of thread blocks and will be determined when the configuration is chosen.

Table 1. Parameters for Performance and Energy Model.

| Programming Layer | Parameter | Description |
|---|---|---|
| | $N_{pb}$ | Number of threads per block |
| | $N_{bpg}$ | Number of blocks per grid |
| Device Layer | $N_{tpu}$ | Number of threads per warp |
| | $N_{sp}$ | Number of streaming processors in a SM |
| | $N_{sm}$ | Number of SMs in a GPU device |
| | $GPU\_Clock$ | Clock rate of SP in a GPU device |

Table 1 lists the parameters which are used for formulating the performance and energy model in next section.

# ### 3.2 Performance and Energy Model Design

Given a GPU $G = (N_{pw}, N_{sp}, N_{SM}, GPU\_Clock)$ and a kernel $K = (N_{pb}, N_{tpb}, N_{bpg})$, the execution time $T(G, K)$ of a kernel as estimated by our performance estimation model is shown in Eq. (1). The first term $ExecTimePerThread$ is the average execution time of each thread as calculated by Eq. (2). In Eq. (2), $CyclePerThread$ represents the number of cycles per thread executing instructions and $GPU\_Clock$ is the clock rate of the given GPU device. In general, each thread block is divided into one or more warps denoted by $N_{wpb}$ and each warp