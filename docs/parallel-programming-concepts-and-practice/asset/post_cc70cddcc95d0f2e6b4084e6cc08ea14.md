
The optimal accumulated value is stored in M[n, c]. Our goal is to write an efficient CUDA parallelization using multiple thread blocks.

- (i) Discuss the dependencies between the individual entries of the matrix M. Which cells can be updated independently? Are there global barriers? If yes, how can we enforce global synchronization on CUDA-enabled GPUs?
- (ii) Implement your proposed method. Is the use of shared, constant or texture memory beneficial? Benchmark several implementations and create appropriate plots.
- (iii) The asymptotic time complexity and the memory consumption of the aforementioned algorithm are in O(N · C). Using your considerations from (i), provide a linear memory algorithm that only uses O(C) cells to compute the result. Implement your approach.

## REFERENCES

- [1] Donald J. Berndt, James Clifford, Using dynamic time warping to find patterns in time series, in: KDD Workshop, 1994, pp. 359–370.
- [2] Thomas H. Cormen, et al., Introduction to Algorithms, 3rd edition, The MIT Press, 2009.
- [3] NVIDIA Corporation, CUDA, parallel programming and computing platform, https://developer.nvidia.com/cuda-zone (visited on 10/12/2015).
- [4] NVIDIA Corporation, CUDA programming guide version 8.0, http://docs.nvidia.com/cuda/cuda-c-programming-guide/, 2016 (visited on 09/25/2016).
- [5] NVIDIA Corporation, GeForce 256, the world’s first GPU, http://www.nvidia.com/page/geforce256.html (visited on 10/12/2015).
- [6] NVIDIA Corporation, NVLink high-speed interconnect: application performance (whitepaper), http://www.nvidia.com/object/nvlink.html, 2014 (visited on 09/25/2016).
- [7] NVIDIA Corporation, Thrust parallel algorithms and data structures library, https://developer.nvidia.com/thrust (visited on 10/12/2015).
- [8] Richard O. Duda, Peter E. Hart, David G. Stork, Pattern Classification, 2nd edition, Wiley-Interscience, ISBN 0471056693, 2000.
- [9] Khronos Group, OpenCL, the open standard for parallel programming of heterogeneous systems, https://www.khronos.org/opencl/ (visited on 10/12/2015).
- [10] Translational Imaging Group, NiftyReg: medical image registration using CUDA, http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftyReg (visited on 10/12/2015).
- [11] C. Hundt, B. Schmidt, E. Schömer, CUDA-accelerated alignment of subsequences in streamed time series data, in: 2014 43rd International Conference on Parallel Processing, 2014, pp. 10–19.
- [12] Mohammed Waleed Kadous, Learning comprehensible descriptions of multivariate time series, in: Ivan Bratko, Saso Dzeroski (Eds.), Proceedings of the 16th International Conference of Machine Learning (ICML-99), Morgan Kaufmann, 1999, pp. 454–463.
- [13] David B. Kirk, Wen-mei W. Hwu, Programming Massively Parallel Processors: A Hands-on Approach, 2nd edition, Morgan Kaufmann Publishers Inc., San Francisco, CA, USA, 2013.
- [14] Jeff Larkin, James Bayer, Comparing OpenACC 2.5 and OpenMP 4.5, in: NVIDIA GPU Technology Conference, 2016, http://on-demand.gputechconf.com/gtc/2016/presentation/s6101-jeff-larkin-bayer-comparing-open-acc-openmp.pdf (visited on 10/12/2016).
- [15] Yongchao Liu, Bertil Schmidt, CUSHAW2-GPU: empowering faster gapped short-read alignment using GPU computing, IEEE Design & Test 31 (1) (2014) 31–39, http://dx.doi.org/10.1109/MDAT.2013.2284198.
- [16] Ziwei Liu, et al., Deep learning face attributes in the wild, in: Proceedings of International Conference on Computer Vision (ICCV), 2015, http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html (visited on 09/25/2016).
- [17] OpenACC Organisation, OpenACC, directives for accelerators, http://www.openacc.org/ (visited on 10/12/2015).
- [18] Oxford Learner's Dictionaries: entry for the word 'exact', http://www.oxfordlearnersdictionaries.com/definition/english/exact_1 (visited on 10/12/2015).
- [19] H. Sakoe, S. Chiba, Dynamic programming algorithm optimization for spoken word recognition, Acoustics, Speech and Signal Processing. IEEE Transactions on 26 (1) (1978) 43–49, http://dx.doi.org/10.1109/TASSP.1978.1163053.
- [20] Christian Szegedy, et al., Going deeper with convolutions, in: Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2015, pp. 1–9.

## ADVANCED CUDA PROGRAMMING 8

## Abstract

In the recent past, CUDA has become the major framework for the programming of massively parallel accelerators. NVIDIA estimates the number of CUDA installations in the year 2016 to exceed one million. Moreover, with the rise of Deep Learning this number is expected to grow at an exponential rate in the foreseeable future. Hence, extensive CUDA knowledge is a fundamental pursuit for every programmer in the field of High Performance Computing. The previous chapter focused on the basic programming model and the memory hierarchy of modern GPUs. We have seen that proper memory utilization is key to obtain efficient code. While our examples from the previous chapter focused on thread-level implementations, we investigate now warp-level parallelization and the efficient use of atomic functions. Both techniques in combination enable further code optimization. Moreover, we discuss overlapping of communication and computation in single-GPU and multi-GPU scenarios using streams. We conclude the chapter with a brief discussion of CUDA 9 and its novel features.

## Keywords

CUDA, GPU, Warp intrinsics, Atomic operations, Z-normalization, Compare and swap loop, Parallel prefix scan, Multiple GPUs, CUDA streams, Asynchronous memory transfer, Dynamic parallelism, CUDA-aware MPI

## CONTENTS

- 8.1 Warp Intrinsics and Atomic Operations (Parallel Reduction) ........................ 288
- Segmented Parallel Reduction .................................................................... 288
- Global Parallel Reduction ........................................................................... 292
- Arbitrary Atomic Operations ........................................................................ 294
- Outlook ..................................................................................................... 295
- 8.2 Utilizing Multiple GPUs and Streams (Newton Iteration) ............................ 296
- Newton's Iteration ...................................................................................... 296
- Harnessing Multiple GPUs ............................................................................ 299
- Interleaving Communication and Computation ................................................ 302
- Streamed Computation on Multiple GPUs ........................................................ 305
- 8.3 Outlook ................................................................................................ 307
- Unified Memory ............................................................................................ 307
- Dynamic Parallelism ..................................................................................... 308
- Cooperative Groups ...................................................................................... 308
- Tensor Cores ................................................................................................ 309
- Distributed Computation on GPU Clusters ........................................................ 309
- 8.4 Additional Exercises .................................................... 309
- References .................................................................... 312

### 8.1 WARP INTRINSICS AND ATOMIC OPERATIONS (PARALLEL REDUCTION)

Up to this point, we have used registers to exclusively store state variables such as indices or intermediate values. This section shows you how to use the enormous amount of registers per SM as data storage. Historically, registers have been designed as thread-local memory that can exclusively be manipulated in the scope of a single thread. Since 32 threads within a warp are concurrently executed in lock-step manner, one might want to share information between them. The traditional approach would employ shared memory for inter-thread communication. Starting from the Kepler generation, CUDA introduced so-called warp intrinsics to achieve the same. They offer two advantages: firstly, they communicate more efficiently and secondly we can save valuable space in shared memory which can be now used to cache other quantities. Another important technique allowing for the concurrent access of memory without race-conditions is the use of atomic operations. Throughout the rest of this section we will demonstrate both techniques in detail.

### SEGMENTED PARALLEL REDUCTION

In the following, we develop a simple algorithm for parallel reduction based on warp intrinsics. Assume you want to process a data matrix \( D_{ij} = S_j^{(i)} \) storing \( m \) one-dimensional time series of fixed length \( n \). The index \( i \) enumerates the time series and \( j \) denotes the time ticks. A popular preprocessing technique in the field of time series data mining is \( z \)-normalization which adjusts the mean and variance of each sequence

\( z(S_j^{(i)}) = \frac{S_j^{(i)} - \mu^{(i)}}{\sigma^{(i)}} \) . (8.1)

where \( \mu^{(i)} \) and \( \sigma^{(i)} \) are the individual means and standard deviations of each of the \( m \) time series. Note that a similar technique is applied during batch normalization of deep neural networks [12]. Afterwards, each time series has vanishing mean and unit variance. Z-normalization is usually applied to remove offsets and variability in amplitudes in order to allow robust classification in a subsequent phase. A traditional fine-grained parallelization approach would process one time series per thread block. The corresponding sums could be evaluated in shared memory using parallel reduction

\( \mu^{(i)} = \frac{1}{n} \sum_{j=0}^{n-1} S_j^{(i)} \text{ and } \sigma^{(i)} = \sqrt{\frac{1}{n-1} \sum_{j=0}^{n-1} (S_j^{(i)} - \mu^{(i)})^2} \) . (8.2)

Note that a coarse-grained parallelization scheme where each thread processes one time series is also conceivable. However, you would have to transpose the data matrix to guarantee coalesced memory accesses. Here, we can achieve the same without transposition. For the sake of simplicity, assume that \( n = 32 \) such that we can process all time ticks within a single warp. Our to be implemented algorithm can be split into four phases:
