
![](img/060e94bd0995d0022741c9074160fafb_362_0.png)

FIGURE 9.23 Clustering on two data sets each consisting of two clusters with 100 data points each. k-Means computes the correct result on spherical Gaussians (upper left) but fails to predict the clusters on the nonlinearly separable circles (lower left). However, Kernel k means (plots on the right) predicts the correct clusters on both data sets using a radial basis function kernel matrix K(x, y) = exp(-0.5 * (x - y)^2). The circles can be untangled in higher dimensional feature space (simply move the inner circle out of the x - y plane).

Euclidean distance measure (see Fig. 9.23). This drawback can be fixed using a kernelized variant of the described algorithm. Assume we could map the data points x -> phi(x) by some function phi to a high (possibly infinite) dimensional space, then clusters might be separable by planes. The key idea of Kernel k-Means is to apply k-Means in feature space instead of the data domain. Substituting the feature map and the equation for the centers in the objective function

```
min_{C_i} sum_{k=0}^{k-1} sum_{x in C_k} (phi(x) - 1/|C_i| sum_{y in C_i} phi(y))^2
= min_{C_i} sum_{k=0}^{k-1} sum_{x in C_k} (phi(x)^2 - 2/|C_i| sum_{y in C_i} phi(x) * phi(y) + 1/|C_i|^2 sum_{y,z in C_i} phi(y) * phi(z))
```

the whole expression can be rewritten exclusively in terms of scalar products K(x, y) := phi(x) * phi(y) in feature space. Surprisingly, we do not even need to know the feature map phi if someone provides us a valid (symmetric and positive definite) kernel matrix K of shape n x n.4

4. Note, the choice phi(x) = x, K(x, y) = x * y is the special case of traditional k-Means.

- a. Analyze the time and memory requirements of Kernel k-Means.
- b. Can you lower the memory footprint if someone provides you a function to compute the entries of K on-the-fly, e.g. K(x, y) = exp(-(x - y)^2)? Implement this idea using multiple processes in MPI.
- c. The kernel matrix K may be huge depending on the number of points n. Design a communication pattern for distributed-memory architectures in order to efficiently compute the cluster assignments. Write an efficient implementation in MPI with minimal data redundancy by distributing K across several compute nodes. Note, you only know K, phi is unknown.

## REFERENCES

- [1] Tejaswi Agarawal, Michela Becchi, Design of a hybrid MPI-CUDA benchmark suite for CPU-GPU clusters, in: Procs. 25th Int. Conf. on Parallel Architectures and Compilation Techniques (PACT’ 14), Edmonton, Canada, 2014.
- [2] Ahmed BuHnaib, Mohamedin Siddal, Jalal Al-Jalali, Using the Intel MPI benchmarks (IMB) to evaluate MPI implementations on an Infiniband Nehalem Linux cluster, in: Procs. Spring Simulation Multiconference (SpringSim’ 10), Orlando, FL, USA, 2010.
- [3] Martin J. Choberka, David W. Walker, Performance analysis of an MPI/OpenMP application on multi-core clusters, International Journal of Computational Science 1 (5) (2010) 168–174.
- [4] IBM Platform Computing, IBM Platform MPI home page, http://www-03.ibm.com/systems/platformcomputing/products/mpi/ (visited on 08/20/2015).
- [5] Anthony Danalis, et al., Transformations to parallel codes for communication-computation overlap, in: Procs. ACM/IEEE Conf. on Supercomputing (SC’05), Seattle, WA, USA, 2005.
- [6] Hikmet Durasi, et al., A multilevel parallelization framework for high-order stencil computations, in: Procs. 15th Euro-Par Conf. (Euro-Par’09), Delft, The Netherlands, 2009.
- [7] Message Passing Interface Forum, MPI: A Message-Passing Interface Standard, report, University of Tennessee, Knoxville, Knoxville, TN, 1994. http://www.mpi-forum.org/docs/mpi-101/mpi.txt (visited on 08/20/2015).
- [8] Message Passing Interface Forum, MPI: A Message-Passing Interface Standard Version 3.1, report, University of Tennessee, Knoxville, Tennessee, June 2015. http://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf (visited on 08/20/2015).
- [9] Robert A. van de Geijn, Jerrell Watts, SUMMA: scalable universal matrix multiplication algorithm, Concurrency and Computation: Practice and Experience 9 (4) (1997) 255–274.
- [10] Haojing Jia, et al., High performance computing using MPI and OpenMP on multi-core parallel systems, Parallel Comput. 37 (7) (2011) 362–376.
- [11] H. T. Kung, Robert Shelton, Generalized Cannon’s algorithm for parallel matrix multiplication, in: Procs. 11th Intl. Conf. on Supercomputing, ICS ’97, Vienna, Austria, 1997.
- [12] G. Lu, T. Abdelrahman, Computation-communication overlap on network-of-workstation multiprocessor, in: Procs. Intl. Conf. on Parallel and Distributed Processing Techniques and Applications (PDPTA ’98), Las Vegas, NV, USA, 1998.
- [13] Yongchao Liu, Bertil Schmidt, Douglas L. Maskell, DecGPU: distributed error correction on massively parallel graphics processing units using CUDA and MPI, BMC Bioinformatics 12 (85) (2011).
- [14] Amith R. Mamidala, et al., MPI collectives on modern multicore clusters: performance optimizations and communication overheads, in: Procs. 8th Intl. Symp. on Cluster Computing and the Grid (CCGRID’08), Lyon, France, 2008.
- [15] PVM Project Members, Parallel Virtual Machine (PVM) home page, http://www.csm.ornl.gov/pvm/ (visited on 08/20/2015).
- [16] Saul B. Needleman, Christian D. Wunsch, A general method applicable to the search for similarities in the amino acid sequence of two proteins, Journal of Molecular Biology 48 (3) (1970) 443–453.
- [17] Hewlett Packard, MPI for HP ProLiant systems, https://h20392.www2.hp.com/portal/swdepot/displayProductInfo.do?productNumber=MPSW (visited on 08/20/2015).
- [18] Jonathan Peruso, Srinivasan Parthasarathy, Tuning GPUs to accelerate stencil-based computation kernels for the development of large scale weather models, in: Proceedings of International Joint Conferences on Comput. Procs. 17th ACM SIGPLAN Symp. on Principles and Practice of Parallel Programming (PPoPP’12), New Orleans, LA, USA, 2012.
- [19] MPICH Team, MPICH home page, https://www.mpich.org/ (visited on 08/20/2015).
- [20] OpenMPI Team, Open MPI: open source high performance computing home page. http://www.open-mpi.org/ (visited on 08/20/2015).
- [21] Rajeev Thakura, William Gropp, Test suite for evaluating performance of multithreaded MPI communication, Parallel Computing 35 (12) (2009) 608–617.
- [22] Bibo Tu, et al., Performance analysis and optimization of MPI collective operations on multi-core clusters, The Journal of Supercomputing 60 (1) (2012) 141–162.
- [23] Intel, Developer Zone, Intel MPI library home page. https://software.intel.com/en-us/intel-mpi-library/ (visited on 06/20/2015).

## UNIFIED PARALLEL C++

## 10

### Abstract

Although MPI is commonly used for parallel programming on distributed-memory systems, Partitioned Global Address Space (PGAS) approaches are gaining attention for programming modern multi-core CPU clusters. They feature a hybrid memory abstraction: distributed memory is viewed as a shared memory that is partitioned among nodes in order to simplify programming. In this chapter you will learn about Unified Parallel C++ (UPC++), a library-based extension of C++ that gathers the advantages of both PGAS and Object Oriented paradigms.
The examples included in this chapter will help you to understand the main features of PGAS languages and how they can simplify the task of programming parallel source code for clusters and supercomputers. In particular, we study UPC++ examples addressing the topics of memory affinity, privatization, remote memory accesses, asynchronous copies, and locks.

### Keywords

Partitioned global address space, PGAS, Distributed memory, Cluster computing, Unified parallel C++, UPC++, Memory affinity, Remote memory, Shared array, Pointer privatization, One-sided communication

### CONTENTS

- 10.1 Introduction to PGAS and UPC++ .................................................... 365
- 10.2 Basic Concepts (Hello World) ............................................................ 368
- 10.3 Memory Affinity and Privatization (Vector Update) ................................ 368
- 10.4 Global Pointers and Collectives (Letter Count) .................................... 375
- 10.5 Locks (Image Histogramming) ............................................................ 382
- 10.6 Remote Function Invocation (Mandelbrot Sets) ...................................... 387
- 10.7 Additional Exercises ........................................................................ 394
- References ............................................................................................ 397

### 10.1 INTRODUCTION TO PGAS AND UPC++

As explained in the previous chapter, in an attempt to improve performance on modern architectures that mix shared and distributed memory, several applications favor a hybrid MPI+OpenMP approach. The development of such hybrid parallel code can be challenging since programmers must be aware of the characteristics and performance issues of both approaches. An alternative approach to increase
