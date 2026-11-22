+   - Cache Coherence .................................................... 55
+   - False Sharing ........................................................ 57
+   - Simultaneous Multi-threading and Prefetching .................... 57
+   - Outlook .............................................................. 58
+   - 3.2 Levels of Parallelism .......................................... 58
+   - Flynn's Taxonomy .................................................... 58
+   - SIMD Concept ........................................................ 60
+   - Vectorization on Common Microprocessors ........................... 61
+   - AoS and SoA .......................................................... 64
+   - Outlook .............................................................. 71
+   - 3.3 Additional Exercises ........................................... 71
+   - References ........................................................... 75

# # 3.1 MEMORY HIERARCHY

# ## VON NEUMANN BOTTLENECK

In the classical von Neumann architecture a processor (CPU) is connected to main memory through a bus as shown in Fig. 3.1. In early computer systems timings for accessing main memory and for computation were reasonably well balanced. However, during the past few decades speed grew at a much faster rate compared to main memory access speed resulting in a significant performance gap. This discrepancy between CPU compute speed and main memory (DRAM) speed is commonly known as the **von Neumann bottleneck**.

Let us demonstrate that with an example. Consider a CPU with eight cores and a clock frequency of 3 GHz. Moreover, assume that 16 double-precision floating-point operations (Flop) can be performed per core in each clock cycle. This results in a peak compute performance of 3 GHz x 8 x 16 = 384 GFlop/s. The CPU is connected to a DRAM module with a peak memory transfer rate of 51.2 GB/s. We want to establish an upper bound on the performance of this system for calculating the dot product of two vectors u and v containing n double-precision numbers stored in main memory:

```
double dotp = 0.0;
for (int i = 0; i < n; i++)
    dotp += u[i] * v[i];
```

We further assume that the length of both vectors n = 2^20 is sufficiently large. Since two operations (one multiplication and one addition) are performed within each iteration of the loop, we have a total of 2 * n = 2^21 Flops to compute. Furthermore, the two vectors have to be transferred from main memory to the CPU. Thus, a total volume of 2^31 x 8 B = 16 GB of data has to be transferred. Based on our system specification, we can determine the minimum amount of time required for computation and data transfer as follows:

+   - **Computation:** t_comp = 2^21 GFlop/s / 384 GFlop/s = 5.2 ms
+   - **Data transfer:** t_mem = 16 GB / 51.2 GB/s = 312.5 ms

If we overlap computation and data transfer, a lower bound on the total execution time can be derived:
t_exec >= max(t_comp, t_mem) = max(5.2 ms, 312.5 ms) = 312.5 ms. (3.1)