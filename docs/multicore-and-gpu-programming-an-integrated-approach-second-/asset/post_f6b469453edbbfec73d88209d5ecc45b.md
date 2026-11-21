
receiving work items and one for sending back results. What are the benefits and drawbacks of this arrangement?

## 21. Conway's Game of Life

is played on a rectangular grid of cells that may or may not contain an organism. The state of the cells is updated at each time step by applying the following set of rules:

- Every organism with 2–3 neighbors survives.
- Every organism with 4 or more neighbors dies from overpopulation.
- Every organism with 0–1 neighbors dies from isolation.
- Every empty cell adjacent to 3 organisms gives birth to a new one.

Create an MPI program that evolves a board of arbitrary size (dimensions could be specified at the command-line). The board could be randomly generated or read from a file.

Try applying the geometric decomposition pattern to partition the work among your processes. One example could be to evenly split the board row-wise. It is clear that each process can update its part of the board only by knowing the state of the bottom board row resident in the previous process and the state of the top board row resident in the next process (the boundary processes being an exception).

## 22. Radix sort

is a linear complexity non-comparison based sorting algorithm that is suitable for concurrent execution. Radix sorts data by separating them into groups based on their digits (for integers) or characters (for strings). The data must be of fixed range, i.e., the number of bits or characters used must be known a priori.

Radix sort comes in two forms: Least-Significant Digit radix sort (LSD) or Most-Significant Digit radix sort (MSD). The latter is suitable for parallel execution as data which are partitioned in groups can be operated independently in subsequent phases of the algorithm. The MSD algorithm, which is very close to bucket sort, can be implemented recursively as shown in the following pseudocode for binary data. An extension for data with non-binary digits (strings) is straightforward. The use of auxiliary array B allows the sorting to be stable.

```
1 // Input: array A, with N elements , each D bits long.
2 // Output: A holds sorted data
3 radix_sort(A, n)
4 allocate memory B equal in size to A
5 tmp <= radix_aux(A, n, B, 0–1)
6 if tmp <> A // if sorted data end up in B array
7 copy B to A
8
9 // Auxiliary recursive function
10 // Use of temporary array B for a stable sort
// Returns location of sorted data
radix_aux( A, N, k )
    if k == 1 Or N<2        // base case for termination
        return A
    else
        let r be the number of items in A, with k-th bit set to 0
        resetIdx <- 0
        setIdx <- r
        for i <- 0 to N-1        // separate data in two bins
            if k-th bit of A[i] is set
                store A[i] in B[ setIdx ]
                setIdx <- setIdx + 1
            else
                store A[i] in B[ resetIdx ]
                resetIdx <- resetIdx + 1
        tmpl <- radix_aux(B, r, A, k-1)    // sort bin with a 0<-
        k-th bit, using the (k-1)-th bit
        tmp2 <- radix_aux(B+r, N-r, A+r, k-1)    // sort bin with a 1<-
        k-th bit, using the (k-1)-th bit
        if tmpl < tmp2        // pointer comparison
            if copy N-r elements // make the smallest copy
                copy N-r elements from tmp2 to tmpl
                return tmpl
            else
                copy r elements from tmpl to tmp2-r
                return tmp2-r
        else
            return tmpl
```

The major difference between radix sort and bucket sort lies in how the keys are examined: piecewise in radix sort and as a whole in bucket sort. In the latter, an arbitrary number of buckets can be prescribed.

Use divide & conquer composition as your decomposition pattern (see Section 2.3.2) to design and implement an MPI radix sort.

## GPU programming: CUDA

In this chapter you will:

- Understand the memory hierarchy of GPUs and how the different memories can be utilized.
- Learn how computations are mapped to threads in CUDA using grids and blocks.
- Learn how to use streams and zero-copy memory to maximize the utilization of a GPU.
- Synchronize threads across blocks, grids, and devices using cooperative groups.
- Reduce the cost of intrawarp communications using warp primitives and cooperative groups.
- Accelerate the launch of complex workflows using CUDA graphs.
- Combine CUDA and MPI to handle big workloads over a cluster of GPU-equipped machines.
- Learn to use a step-by-step approach in the development of CUDA programs via two case studies.

### 6.1 Introduction

GPUs devote a big portion of their silicon real estate to compute logic, whereas conventional CPUs devote large portions of it to on-chip cache memory. This results in having hundreds or thousands (!) of cores in contemporary GPUs, as already shown in Section 1.3.2.

But if the GPU hardware is so powerful, why are we not seeing all the software being ported and run on them? In order to put all this computational power to use, one has to create at least one separate thread for each core. Even more are needed so that computation can be overlapped with memory transfers. This obviously mandates a shift in the programming paradigm used. Going from a handful of threads to thousands requires a different way of partitioning and processing loads. Also, not all computations can benefit from multiple threads. There are many tasks which are inherently sequential and GPU cores are a poor match for these type of tasks. This means that CPUs and GPUs have to coexist for building a system that can excel in all possible scenarios.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_411_0.png)

FIGURE 6.1 Existing architectures for CPU-GPU systems: (a) and (b) represent discrete GPU solutions, with a CPU-integrated memory controller in (b). Diagram (c) corresponds to integrated CPU-GPU solutions, as AMD's Accelerated Processing Unit (APU) chips.

GPU program deployment has a characteristic which can be considered a major obstacle: GPU and host memories are typically disjoint, requiring explicit (or implicit, depending on the development platform) data transfer between the two. Only some low-cost, entry-level systems violate this rule by having a portion of the main memory allocated for display and GPU purposes, at the expense of performance, as CPU and GPU compete for memory access.

The existing architectures are shown in Fig. 6.1. 6.1(a) represents a typical arrangement for discrete GPU solutions. AMD's Athlon 64 and later Intel's Nehalem architectures reduced the latency associated with main memory access by integrating the memory controller in the CPU die (as seen in Fig. 6.1(b)). AMD's Accelerated Processing Unit (APU) chips integrate CPU and GPU in a single chip (as seen in Fig. 6.1(c)). This is a breakthrough with great potential, especially with the introduction of the heterogeneous Unified Memory Access (hUMA) technology that unifies the memory spaces of CPU and GPU and even maintains cache coherence between them.

However, at present, the wafer real estate compromises that these chips have to endure (sharing the same chip limits the amount of functionality that can be incorporated for both CPU and GPU alike), along with their coupling with slow memory subsystems, delegates them to low-cost market segments. The situation may change in the near future with the use of chiplet technology, which “glues” together many smaller components into a package. Chiplet-based products were made commercially available for the first time in 2017 with AMD's Epyc CPUs. The first chiplet-based CPU-GPU combo came in the form of Intel's i7-8809G CPU that combined a quad-core CPU with a Radeon RX Vega M GPU.

Having disjoint memories means that data must be explicitly transferred between the two, whenever data need to be processed by the GPU or results collected by the CPU. Considering that memory access is a serious bottleneck in GPU utilization (despite phenomenal speeds like a maximum theoretical memory bandwidth of 616 GiB/s for Nvidia's RTX 2080 Ti and 1024 GiB/s for AMD's Radeon VII),
