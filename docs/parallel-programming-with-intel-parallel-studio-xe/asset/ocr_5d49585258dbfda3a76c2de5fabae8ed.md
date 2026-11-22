# # A Quick Anatomy Class

One of the most daunting aspects of optimizing code is coming to grips with the internals of the CPU. Fortunately, Amplifier XE helps out by providing predefined analysis types along with helpful on-screen explanatory notes. Here’s an example of the explanatory note attached to the CPI ratio:

> "Cycles per instruction retired, or CPI, is a fundamental performance metric indicating approximately how much time each executed instruction took, in units of cycles. Modern superscalar processors issue up to four instructions per cycle, suggesting a theoretical best CPI of .25. But various effects (long latency memory, floating-point, or SIMD operations; nonretired instructions due to branch misprediction; and so on) tend to bring the observed CPI up. A CPI of 1 is generally considered acceptable for HPC applications but different application domains will have very different expected values. Nonetheless, CPI is an excellent metric for judging an overall potential for application performance tuning*"

# ## CPU Internals

Just as knowing what to call different parts of your anatomy is helpful when describing your aches and pains to the doctor, it is helpful to know a few terms to help describe bottlenecks.

Figure 12-13 shows a high-level view of a typical processor, split into two halves: the front-end and the back-end.

![](bbox=[0.15, 0.49, 0.75, 0.61])

**FIGURE 12-13:** The basic blocks of a CPU

The front-end is responsible for the following:

+   - Fetching instructions from memory.
+   - Decoding instructions into micro-operations, a format the CPU understands.
+   - Predicting the direction branch instructions will take and prefetching those instructions ahead of when they are actually needed.

The back-end is responsible for the following:

+   - Executing the micro-operations. Several execution engines can run in parallel, thus providing instruction-level parallelism. Some engines are dedicated to specific types of instructions.
+   - Retiring the instructions.
+   - Preserving the order layout of retired instructions. Some of the micro-operations will be executed out of order. The reorder mechanism makes sure that all retired instructions will be retired in the same order they appeared in the original source code.