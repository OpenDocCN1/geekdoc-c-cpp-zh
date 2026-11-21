| L1 Instruction cache |
| :--- |
| Way Scheduler 32-way/bank | Dispatch Unit 32-way/bank |
| NT0 NT1 ... NT31 | NT0 NT1 ... NT31 |
| FP32 FP32 ... FP32 | FP32 FP32 ... FP32 |
| ... | ... |
| Way Scheduler 32-way/bank | Dispatch Unit 32-way/bank |
| NT0 NT1 ... NT31 | NT0 NT1 ... NT31 |
| FP32 FP32 ... FP32 | FP32 FP32 ... FP32 |
| ... | ... |
| 1024 KB L1 / Shared Memory | |
| 64: INT32 - integer arithmetic units | 32: LD/ST - load/store units |
| 64: FP32 - single-precision floating point units | 4: SFU - Special Function Units |
| 32: FP64 - double-precision floating point units | 4: Tensor cores |
| 32: FP16 - half-precision floating point units | |

FIGURE 1.5 Block diagram of Amerpe's Streaming Multiprocessor building block. An A100 GPU has 108 SMs enabled.

look at architectural features that make this and other GPUs a formidable computing machine.

The cores in an Ampere GPU are arranged in groups called Streaming Multiprocessors (SMs). Each Ampere SM contains 64 cores that execute in an SIMD fashion, i.e., they run the same sequence of instructions but on different data. Each SM can run its own program though. The total number of SM blocks is the – primary – differentiating factor between different chips of the same family. Currently, the most powerful chip in the Ampere family is the A100 GPU that comes with a total of 108 SMs enabled out of a maximum possible of 128, in order to improve production yields. This means that each A100 GPU comes with a total of 108 · 64 = 6912 cores! These are rated at a peak performance of 9.7 TFlops for double-precision arithmetic, boosted to 19.5 TFlops when tensor cores are employed [43]. A tensor core is a specialized unit designed to perform multiply-and-accumulate operations fast, as required by artificial intelligence (AI) applications. Tensor cores were introduced for the first time in Nvidia's Volta architecture. Fig. 1.5 shows the block diagram of an Ampere SM.

The details of how such a "beast" can be programmed are covered in Chapter 6.

As a short introduction to the topic, a GPU is used as a co-processor, assigned work items from the main CPU. The CPU is referred to, in this context, as the host. It would be awkward to have code spawning a separate thread for each of those 6912 cores. Instead, the GPU programming environment allows the launch of special functions called kernels, that run with distinct, intrinsic/built-in variables. In fact, the number of threads that can be generated with a single statement/kernel launch comes to tens of thousands or even millions. Each thread will take its turn running on a GPU core.

The sequence can be summarized to the host (a) sending data to the GPU, (b) launching a kernel, and (c) waiting to collect the results.